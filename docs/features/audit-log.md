# Audit Log Interno de Operaciones

**Estado**: PARCIAL

Registro persistente en `audit_logs` de toda mutación del sistema: quién, qué, cuándo y con qué resultado. Fase 1 implementada el 2026-08-12.

## Arquitectura: 3 niveles

| Nivel | Mecanismo | Cobertura | Garantía |
|-------|-----------|-----------|----------|
| 1. Automático | `HttpAuditInterceptor` (global, `APP_INTERCEPTOR` en `AuditLogsModule`) | Toda mutación HTTP (POST/PUT/PATCH/DELETE) | Best-effort |
| 2. Explícito | `AuditLogsService.recordEvent()` | Eventos de dominio con `summary`/`changes` ricos | Best-effort |
| 3. Crítico | `CriticalAuditWriterService.write()` | RBAC, denegaciones, operaciones sensibles | Durable, misma TX, idempotente vía `event_key` |

Una operación produce **una sola fila**: si un servicio escribe un evento explícito (nivel 2 o 3) durante el request, el interceptor omite su fila genérica (dedup vía flag en el contexto de request).

## Componentes (sacdia-backend)

| Archivo | Rol |
|---------|-----|
| `src/audit-logs/audit-request-context.ts` | Contexto por request (`AsyncLocalStorage`): `correlationId` + flag `explicitAuditRecorded`. Middleware registrado en `main.ts`. |
| `src/audit-logs/http-audit.interceptor.ts` | Interceptor global: log de aplicación para todo request + persistencia de mutaciones en `audit_logs` con `source='http'`. Reemplazó a `common/interceptors/audit.interceptor.ts`. |
| `src/common/decorators/audit.decorator.ts` | `@Audit({ skip })` excluye un endpoint; `@Audit({ entityType, action })` corrige la derivación automática. Aplica a handler o controller. |
| `src/audit-logs/audit-logs.service.ts` | `recordEvent` + `listByClub` + `listAdmin` + `countsAdmin` + `listActorsAdmin` + `getById` (con `pivots`). List admin no devuelve `changes` ni `request_context` (los lee solo para derivar campos). |
| `src/audit-logs/audit-log-classification.ts` | Derivaciones de lectura: `kind`, `category` (tema), `client` (desde dónde), `changes_count` y el enmascarado del identificador de login. |
| `src/audit-logs/admin-audit-logs.controller.ts` | `GET /admin/audit-logs`, `/counts`, `/actors` y `/:id`. `super-admin` + `audit:read`. `@Audit({ skip: true })`. `club_id` de la query con `bind` opcional. |
| `src/auth/auth-audit.service.ts` | Eventos explícitos de sesión: `LOGIN`, `LOGIN_FAILED` y `LOGOUT` (ver «Sesiones atribuidas»). |
| `prisma/migrations/20261217190000_audit_logs_append_only/` | Trigger que vuelve la tabla de solo agregar (ver «Candado»). |
| `src/audit-logs/critical-audit-writer.service.ts` | Sin cambios de datos; ahora marca el flag de dedup al escribir. |
| `prisma/migrations/20260812190000_audit_http_operations/` | Columnas `source`, `request_context` + índice `idx_audit_logs_created`. |

## Derivación automática (nivel 1)

Sobre el path sanitizado (query strings y segmentos tipo token eliminados), sin prefijo `api` ni versión `vN`:

- `entity_type`: primer segmento (`/api/v1/clubs/42/members` → `clubs`).
- `entity_id`: param `id`, o el param `*Id`/`*_id` más profundo de la ruta; `-` si no hay.
- `action`: `POST→CREATED`, `PUT/PATCH→UPDATED`, `DELETE→DELETED`.
- `club_id`: params `clubId`/`club_id` si son enteros positivos.
- `actor_user_id`: `request.user.user_id`; `actor_kind`: `user` o `anonymous`.
- `result`: `succeeded` / `failed` (status del error si es `HttpException`, 500 si no).
- `summary`: `"<METHOD> <path sanitizado>"`.
- `request_context`: `{ method, path, status_code, duration_ms, ip, user_agent }`.

Las rutas `auth/login` y `auth/logout` ya no dejan esta fila genérica anónima: escriben un evento explícito atribuido (ver «Sesiones atribuidas»).

**Nunca se persiste el body del request** — `changes` queda reservado para eventos explícitos. Evita filtrar credenciales o datos de salud.

## Exclusiones

- GET/HEAD/OPTIONS: nunca se persisten.
- Rutas: `health`, `auth/refresh` (constante `EXCLUDED_PATHS` en el interceptor).
- Endpoints con `@Audit({ skip: true })`.
- Requests que ya registraron un evento explícito (dedup).
- Escritura fire-and-forget: un fallo de audit jamás afecta la respuesta.

## Sesiones atribuidas

Desde Auditoría V2 (backend #754) `AuthAuditService` escribe, con `entity_type = 'auth'` y `source = 'http'`:

- `LOGIN` al entrar con contraseña (`POST /auth/login`, el que usa el panel) o con Google/Apple: actor y `target_user_id` = la persona, `entity_id` = su `user_id`, `actor_role_name` = su primer rol global activo distinto del rol base (solo con contraseña).
- `LOGIN_FAILED` ante un 401 por credenciales: `actor_kind = anonymous`, `entity_id = '-'`, `target_user_id` = la cuenta si existe (por correo o por usuario de cuenta supervisada) y `request_context.login_identifier` **enmascarado**: primeros 4 caracteres de la parte local (1 si tiene 4 o menos) + `•••` + dominio. Nunca se guarda el correo en claro ni la contraseña. La respuesta al cliente no cambia: no revela si la cuenta existe.
- `LOGOUT` con el dueño verificado de la sesión de refresh (o el `sub` de un access JWT auténtico); si no hay ninguno, queda la fila genérica.
- 403 tras contraseña correcta, 429 y 400 siguen como fila HTTP genérica. Escribir el evento nunca rompe ni retrasa el login.

## Candado

La migración `20261217190000_audit_logs_append_only` agrega `audit_logs_append_only_guard()` y el trigger `trg_audit_logs_append_only` (`BEFORE UPDATE OR DELETE FOR EACH ROW`): todo `DELETE` falla con `audit_logs is append-only`, y todo `UPDATE` también salvo el que hace la FK `club_id ... ON DELETE SET NULL` al borrar un club (solo `club_id` pasa de un valor a `NULL`). `TRUNCATE` no se bloquea (lo usan las pruebas de Postgres). `prisma/scripts/verify-audit-http-operations.sql` ya no borra su fila de prueba: la revierte dentro de un sub-bloque.

## Correlación

`auditContextMiddleware` (registrado en `main.ts` antes de los handlers) abre el contexto por request:

- `correlation_id`: header `x-request-id` si es UUID válido; si no, UUID generado.
- Los tres niveles comparten el mismo `correlation_id` automáticamente (niveles 1 y 2; nivel 3 lo recibe explícito por diseño de idempotencia).
- Consulta de una operación completa: `WHERE correlation_id = ?` (índice `idx_audit_logs_correlation_id`).

## Fases

- **Fase 1 (hecha)**: migración, contexto, interceptor, decorador, dedup, tests.
- **Fase 2 (hecha, 2026-08-23)**: `GET /admin/audit-logs` + `GET /admin/audit-logs/:id` + permiso `audit:read` solo en `super-admin`. `admin` no recibe el permiso (wildcard excluye `audit:read`). Sin recorte territorial. List no incluye `changes` ni `request_context`. `@Audit({ skip: true })` en el controller. Historial de club sigue en `GET /clubs/:clubId/history` (`clubs:read`).
- **Admin UI**: historial de club en tab Historial. Visor global en `/dashboard/configuration/audit` gated a `super-admin` (capacidad `audit.read_system`).
- **Auditoría V2 (hecha, 2026-12-17; backend #754, admin #367)**: pantalla «Bitácora y hoja»: pestañas Cambios (por defecto) / Fallidos / Sesiones / Todo con conteos; búsqueda, periodo, quién, tema y club; tabla agrupada por día; hoja lateral con qué cambió (antes/después por dato), quién, cuándo y desde dónde, y «Seguir el rastro» (lo que hizo la persona, lo que toca a la persona afectada, historia del registro, misma IP, misma solicitud); enlace `?event=<id>`. Sin editar, borrar ni exportar. Login atribuido y candado en la base (arriba). Sin cambios de retención.
- **Fase 3 (pendiente)**: cron de retención — exportar filas > 24 meses a R2 (NDJSON comprimido) y purgar; filas con `event_key` (críticas) se conservan más tiempo (definir con negocio). Desde la migración `20261217190000` el trigger de solo agregar rechaza `DELETE`: la purga tendrá que pasar por una vía explícita (por ejemplo, desactivar el trigger dentro de la transacción del job).

## Tests

- `src/audit-logs/http-audit.interceptor.spec.ts` — derivación, exclusiones, overrides, dedup, correlación, fallos.
- `src/audit-logs/audit-request-context.spec.ts` — contexto ALS y middleware.
- `src/audit-logs/audit-logs.service.spec.ts` — `recordEvent`, `listByClub`, `listAdmin`, `getById`.
- `src/audit-logs/admin-audit-logs.controller.spec.ts` — guards (`super-admin`, `audit:read`), skip de HTTP audit, orden de rutas y `bind` de `club_id`.
- `src/audit-logs/audit-log-classification.spec.ts` — `kind`, `category`, `client`, `changes_count`, enmascarado.
- `src/auth/auth-audit.service.spec.ts` — `LOGIN`, `LOGIN_FAILED` (con y sin cuenta), `LOGOUT` y fallo de escritura tragado.
- `src/audit-logs/audit-logs-append-only.migration.spec.ts` — trigger (SQL estático + prueba Postgres con gate).
- `src/audit-logs/audit-http-operations.migration.spec.ts` — migración (gated: `ALLOW_AUTHORIZATION_P0_INTEGRATION_DB=1` + `AUTHORIZATION_P0_INTEGRATION_DATABASE_URL`).
