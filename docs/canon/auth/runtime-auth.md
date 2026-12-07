# Runtime: Auth

## Estado
ACTIVE
<!-- VERIFICADO contra código 2026-04-13: runtime auth alineado con Better Auth, verify-email, OAuth callback POST y MFA aal1/aal2. Reverificado 2026-10-04: key de cache `v8`, `POST /auth/password/reset` y `DELETE /auth/me`. -->

## Propósito
Este documento define el comportamiento técnico vigente del dominio de autenticación y autorización.

Acá manda el runtime real del backend, no los walkthroughs viejos ni suposiciones de cliente.

## Precedencia
Orden de autoridad para auth dentro de la capa canónica activa:

1. `docs/canon/source-of-truth.md`
2. `docs/canon/runtime-sacdia.md`
3. `docs/canon/auth/modelo-autorizacion.md`
4. `docs/canon/auth/runtime-auth.md`

Si una fuente subordinada contradice una superior, gana la superior y el conflicto debe escalarse.

## Resumen operativo
El estado actual del runtime de auth es este:

- la autenticación base depende de Better Auth self-hosted;
- el backend expone endpoints propios bajo `/api/v1/auth/*`;
- `POST /auth/login` y `POST /auth/refresh` entregan tokens en camelCase;
- `GET /auth/me` es la fuente canónica del bloque `authorization`;
- el contexto activo de club se cambia con `PATCH /auth/me/context`;
- existen superficies activas para OAuth, MFA y gestión de sesiones;
- `refreshToken` representa el session token opaco de Better Auth y el backend firma el `accessToken` HS256.

## Componentes runtime

### Better Auth
Responsabilidades actuales:
- autenticar credenciales con email y password;
- crear y refrescar sesiones opacas;
- soportar OAuth con Google y Apple a través de su callback interno;
- servir de base para el flujo MFA/TOTP integrado por backend.

### Backend NestJS
Responsabilidades actuales:
- exponer endpoints canónicos de auth para clientes;
- emitir y validar el JWT HS256 de SACDIA para API;
- resolver perfil autenticado;
- resolver autorización efectiva por sesión;
- persistir y cambiar asignación activa de club;
- ofrecer superficies auxiliares de verify-email, MFA, OAuth y sesiones.

### Prisma / Postgres
Responsabilidades actuales:
- persistir usuario local en `users`;
- persistir tracking de post-registro y `active_club_assignment_id` en `users_pr`;
- persistir verificaciones y secretos TOTP en `verification`;
- persistir sesiones opacas de Better Auth en `session`/`sessions` según runtime efectivo;
- persistir roles, permisos y asignaciones de club;
- persistir cuentas conectadas OAuth en `account`.

### Cache / Redis
Responsabilidades actuales:
- blacklist de tokens;
- gestión operativa de sesiones concurrentes;
- TTL de sesiones administradas por backend.

## Endpoints canónicos vigentes
<!-- VERIFICADO contra código 2026-04-13: auth.controller.ts, oauth.controller.ts, mfa.controller.ts, auth.service.ts y better-auth.service.ts -->

### Sesión base
- `POST /api/v1/auth/register` <!-- VERIFICADO -->
- `POST /api/v1/auth/login` <!-- VERIFICADO -->
- `POST /api/v1/auth/refresh` <!-- VERIFICADO -->
- `POST /api/v1/auth/logout` <!-- VERIFICADO -->
- `POST /api/v1/auth/password/reset-request` <!-- VERIFICADO -->
- `POST /api/v1/auth/password/reset` <!-- VERIFICADO 2026-10-04: confirma el token de recuperación; no emite sesión ni JWT, el cliente debe iniciar sesión de nuevo -->
- `POST /api/v1/auth/verify-email/send` <!-- VERIFICADO -->
- `POST /api/v1/auth/verify-email/confirm` <!-- VERIFICADO -->
- `POST /api/v1/auth/update-password` <!-- VERIFICADO -->
- `GET /api/v1/auth/me` <!-- VERIFICADO -->
- `PATCH /api/v1/auth/me/context` <!-- VERIFICADO -->
- `GET /api/v1/auth/profile/completion-status` <!-- VERIFICADO -->
- `DELETE /api/v1/auth/me` <!-- VERIFICADO 2026-10-04: borrado de cuenta propia (AccountDeletionService); requiere contraseña actual, responde 204, límite 1/hora -->

### OAuth
- `POST /api/v1/auth/oauth/google` <!-- VERIFICADO -->
- `POST /api/v1/auth/oauth/apple` <!-- VERIFICADO -->
- `POST /api/v1/auth/oauth/callback` <!-- VERIFICADO -->
- `GET /api/v1/auth/oauth/providers` <!-- VERIFICADO -->
- `DELETE /api/v1/auth/oauth/:provider` <!-- VERIFICADO -->

### MFA
- `POST /api/v1/auth/mfa/enroll` <!-- VERIFICADO -->
- `POST /api/v1/auth/mfa/verify` <!-- VERIFICADO -->
- `GET /api/v1/auth/mfa/status` <!-- VERIFICADO -->
- `DELETE /api/v1/auth/mfa/disable` <!-- VERIFICADO -->

### Gestión de sesiones
- `GET /api/v1/auth/sessions` <!-- VERIFICADO -->
- `DELETE /api/v1/auth/sessions/:sessionId` <!-- VERIFICADO -->
- `DELETE /api/v1/auth/sessions` <!-- VERIFICADO -->

## Contratos vigentes de tokens

### Login
`POST /api/v1/auth/login` responde hoy:

```json
{
  "status": "success",
  "data": {
    "accessToken": "...",
    "refreshToken": "...",
    "expiresAt": 1900000000,
    "tokenType": "bearer",
    "user": {
      "id": "uuid",
      "email": "user@sacdia.app",
      "name": "Juan",
      "paternal_last_name": "Perez",
      "maternal_last_name": "Lopez",
      "avatar": null,
      "roles": ["user"]
    },
    "needsPostRegistration": false,
    "postRegistrationStatus": null
  }
}
```

Reglas vigentes:
- el login autentica y entrega tokens;
- el login NO entrega el bloque canónico `authorization`;
- después del login, el cliente debe llamar `GET /auth/me` para obtener autorización efectiva y contexto activo.

### Refresh
`POST /api/v1/auth/refresh` recibe como contrato vigente:

```json
{
  "refreshToken": "v1.abc..."
}
```

Y responde:

```json
{
  "status": "success",
  "data": {
    "accessToken": "...",
    "refreshToken": "...",
    "expiresAt": 1900000000,
    "tokenType": "bearer"
  }
}
```

Compatibilidad transicional:
- `refresh_token` existió como input legacy;
- hoy el contrato canónico es `refreshToken`;
- el backend ya contempla rechazo estricto del payload snake_case;
- el valor transportado es el session token opaco de Better Auth, no un refresh JWT separado.

Rotación y vigencia (`BetterAuthService.refreshSession`, `src/better-auth/better-auth.service.ts`):
- cada refresh **rota** el token: `data.refreshToken` trae uno nuevo que el cliente debe guardar, y el presentado pasa a `sessions.previous_token` (con `rotated_at`);
- el token anterior sigue valiendo 30 s (`REFRESH_REUSE_GRACE_MS`) y devuelve el token vigente sin rotar otra vez; así varios refrescos simultáneos con la misma cookie (pestañas del admin, carreras en la app) reciben el mismo token;
- usado después de esa ventana se trata como reuso de un token robado: la sesión se borra para ambos portadores, se registra `auth_refresh_token_reuse` (ids de sesión y usuario, nunca el token) y responde 401 `AUTH_REFRESH_TOKEN_INVALID`;
- una sesión de usuario desliza 7 días con cada refresh pero nunca pasa de `created_at` + 30 días (`SESSION_ABSOLUTE_MAX_MS`); después el refresh responde 401 `AUTH_SESSION_EXPIRED` y hay que volver a iniciar sesión;
- una sesión de dispositivo vinculado también rota, pero conserva su propio tope (`linked_devices.absolute_expires_at`, 180 días desde el emparejamiento).

### Logout
`POST /api/v1/auth/logout` es best effort:
- acepta bearer opcional;
- acepta `refreshToken` opcional en body;
- si recibe `refreshToken`, intenta revocar la sesión opaca en Better Auth (también con el token anterior a una rotación);
- si solo recibe `accessToken`, invalida el JWT en blacklist y deja expirar la sesión opaca por su ciclo natural;
- no bloquea UX si la revocación falla.

## Contrato canónico de autorización
La fuente oficial para autorización resuelta por sesión es `GET /api/v1/auth/me`.

Campos canónicos relevantes:
- `authorization.grants.global_roles`
- `authorization.grants.direct_permissions`
- `authorization.grants.club_assignments`
- `authorization.active_assignment`
- `authorization.effective.permissions`
- `authorization.effective.scope`

Reglas vigentes:
- backend resuelve autorización;
- clientes consumen autorización resuelta;
- `authorization.effective.permissions` es la fuente operativa para gating de UX;
- permisos de club salen solo de la asignación activa;
- `users_permissions` activos entran a `direct_permissions` y a `effective.permissions` (grant global);
- cache Redis `auth:context:v9:{userId}` (la versión 9 vino con la Fase 4 de perfiles familiares y purga `v2`–`v8`) (TTL ≤ 5 min, recortado al fin del año eclesiástico y a la próxima frontera `start_date`/`end_date`/`expires_at` de los cargos); mutar roles/permisos invalida la clave; también la invalidan las escrituras de perfil (`PATCH /users/:userId`, `POST` y `DELETE /users/:userId/profile-picture`; sacdia-backend #667). Al invalidar también se borran las claves heredadas (`v2`–`v7` y la clave sin versión) definidas en `authorization-context.service.ts`;
- los campos legacy `roles`, `permissions`, `club` y `club_context` siguen expuestos solo por compatibilidad temporal.

## Principales y scopes
Además del usuario adulto (`user`), el backend distingue otros principales (`PrincipalKind`, `src/auth/acting-for/auth-principal.ts`): `guardian_acting`, `supervised_user`, `linked_device`, `age_unknown_user` y `released_user`. Se resuelven en el servidor en cada petición, nunca por un claim. Una ruta es alcanzable por un principal que no sea `user` solo si declara `@ActingScope(...)` con un scope que ese principal tenga (denegado por defecto: 403 `PRINCIPAL_SCOPE_DENIED`). El scope es necesario, no suficiente: el RBAC y la propiedad del recurso se siguen aplicando. Catálogo de scopes y rutas: [ENDPOINTS-LIVE-REFERENCE.md](../../api/ENDPOINTS-LIVE-REFERENCE.md), «Scopes de la Fase 3a» y «`DEVICE_SCOPES` y superficie alcanzable».

Dispositivo vinculado (`linked_device`, teléfono de un menor de 13 años; audiencia JWT `sacdia:device`): `DEVICE_SCOPES` = `self:read`, `honors:write`, `evidence:upload`, `evidence:submit`, `achievements:read`, `certificates:import`, `push:register`, `agenda:read`, `credential:read` (`auth-principal.ts:172`; backend #696 añadió `honors:write`, `achievements:read` y `certificates:import`). `achievements:read` también lo tiene el adolescente activo; `certificates:import`, también el tutor con consentimiento verificado y el adolescente activo (backend #699). Regla de `PermissionsGuard` (`src/common/guards/permissions.guard.ts:207-216`): un `linked_device` recibe 403 `GUARD_PERMISSION_DENIED` en cualquier recurso de usuario con dueño que no sea el suyo, aunque el rol de club del menor conceda el permiso. La app lo trata como la misma app de los adultos con compuertas (`sacdia-app/lib/core/config/route_access.dart` y `device_route_policy.dart`).

## Contexto activo de club
El cambio de contexto activo ocurre únicamente por:

`PATCH /api/v1/auth/me/context`

Payload vigente:

```json
{
  "assignment_id": "uuid"
}
```

Semántica vigente:
- la asignación debe pertenecer al usuario;
- la asignación debe estar `active = true` y `status = active`;
- el backend persiste `active_club_assignment_id` en `users_pr`;
- la respuesta devuelve `authorization` recalculado;
- los clientes no deben inventar contexto activo localmente.

## OAuth vigente
Estado actual soportado:
- Google;
- Apple.

Flujo vigente resumido:
1. cliente llama `POST /auth/oauth/{provider}`;
2. backend devuelve una URL de Better Auth para redirigir el browser;
3. proveedor autentica al usuario;
4. Better Auth resuelve internamente `GET /api/auth/callback/{provider}` y crea/actualiza sesión;
5. cliente llama `POST /auth/oauth/callback` con `session_token`, `provider` y opcionalmente `redirect_uri`;
6. backend valida esa sesión opaca, provisiona filas SACDIA faltantes si aplica y firma el JWT HS256;
7. backend responde con `accessToken`, `sessionToken`, `user` y `needsPostRegistration`.

Notas vigentes:
- el callback público de SACDIA es `POST`, no `GET`;
- la fuente de verdad de providers conectados es la tabla `account` de Better Auth;
- `GET /auth/oauth/providers` retorna `string[]` y `DELETE /auth/oauth/:provider` desvincula la cuenta realmente.

## MFA vigente
Estado actual soportado:
- MFA con TOTP sobre JWT propio de SACDIA.

Superficies vigentes:
- enrolamiento de factor;
- verificación con elevación de sesión;
- consulta de estado;
- deshabilitación.

Notas vigentes:
- los endpoints MFA requieren JWT;
- `POST /auth/mfa/verify` admite token `aal1` (`mfa_pending: true`) y devuelve un nuevo `accessToken` `aal2` cuando verifica el código;
- `GET /auth/mfa/status` puede consultarse con token `aal1`;
- con token `aal1`, `GET /auth/me` responde 403 `GUARD_MFA_REQUIRED`: el cliente no debe borrar la sesión, sino pedir el código y llamar `POST /auth/mfa/verify` (la app móvil lo hace desde el 2026-12-07, sacdia-app #325). El refresh posterior ya sale `aal2` porque la sesión queda marcada como verificada;
- `POST /auth/mfa/verify` acepta solo el TOTP de 6 dígitos: los códigos de respaldo que devuelve el enrolamiento no inician sesión;
- la superficie MFA pública vigente se limita a enrolar, verificar, consultar estado y deshabilitar.

Límite importante del estado actual:
- el endpoint de login principal no publica hoy un handshake canónico de `requiresMfa` previo a sesión elevada;
- MFA existe como superficie operativa, pero el flujo exacto de challenge en login todavía necesita definirse de forma canónica en procesos.

## Gestión operativa de sesiones
Estado actual soportado:
- listado de sesiones activas;
- cierre de una sesión específica;
- cierre de todas las sesiones;
- blacklist global por usuario;
- límite de 5 sesiones concurrentes;
- almacenamiento en cache con TTL de 24 horas.

Reglas vigentes:
- las sesiones operativas del backend viven en cache, no en Prisma;
- el servicio de blacklist invalida tokens antes de expiración natural;
- `DELETE /auth/sessions` blacklistea tokens del usuario y limpia sesiones registradas.

Límite importante del estado actual:
- existe servicio de session management, pero su integración completa con `POST /auth/login` y `POST /auth/refresh` no está cerrada como contrato canónico en esta capa;
- por eso, la gestión de sesiones debe tratarse hoy como superficie disponible, pero con integración pendiente de consolidación total en el proceso de sesión.

## Registro y post-registro
Estado actual:
- `POST /api/v1/auth/register` crea usuario vía Better Auth y completa filas SACDIA en Prisma;
- también crea tracking granular en `users_pr`;
- asigna el rol global `user`;
- dispara el flujo de verify-email para cuentas nuevas;
- `GET /api/v1/auth/profile/completion-status` expone el estado del post-registro.

El login y OAuth devuelven `needsPostRegistration` para que el cliente decida continuidad UX.

## Campos y compatibilidad legacy
Campos legacy todavía expuestos por compatibilidad:
- `roles`
- `permissions`
- `club`
- `club_context`

Regla vigente:
- pueden seguir existiendo durante migración;
- no son contrato nuevo;
- cualquier cliente nuevo o refactorizado debe consumir `authorization`.

## Seguridad runtime vigente
- JWT autentica identidad;
- `GlobalJwtAuthGuard` es `APP_GUARD`: todo endpoint requiere JWT salvo `@Public()`;
- `PermissionsGuard` es `APP_GUARD` fail-closed: exige `@RequirePermissions` + `@AuthorizationResource`, o un opt-out explícito (`@SkipPermissions` / `@Public()`);
- `@SkipPermissions` queda reservado a self-service, pickers post-registro y superficies que solo hablan `@GlobalRoles`;
- frontend no actúa como barrera de seguridad;
- logout y cierre de sesiones deben asumirse como operaciones defensivas, no como única garantía;
- datos sensibles del usuario siguen reglas específicas de ownership o permiso global en recursos `user`.

## Gaps y pendientes explícitos
Estos puntos NO deben maquillarse como cerrados:

- el proceso canónico post-login debe explicitar la llamada a `GET /auth/me`;
- MFA existe, pero el handshake exacto de login con elevación a `aal2` no está consolidado como contrato canónico de proceso;
- session management existe, pero su wiring contractual completo con login/refresh todavía necesita cerrarse;
- los campos legacy siguen vivos y deben eliminarse gradualmente cuando admin y app migren por completo al bloque `authorization`.

## Regla para clientes

### `sacdia-admin`
- usa `authorization.effective.permissions` para gating de páginas, acciones y mutaciones;
- el layout del dashboard revalida el mismo screen catalog (`viewAny` por pantalla, rutas de capability para subrutas) que el sidebar; una URL directa sin permiso no carga la página;
- el `viewAny` de cada hoja del menú replica el `@RequirePermissions` / `@GlobalRoles` del GET o acción principal; no se OR-ean permisos de otro recurso;
- mutar catálogo o matriz RBAC queda en `super-admin` (UI y API);
- `assistant-admin` entra al panel (`ALLOWED_ADMIN_ROLES`); el backend aliasa `admin ↔ assistant-admin` y `coordinator` → zone/general + `director-lf`/`assistant-lf` (no union/dia);
- usa `authorization.grants` (roles globales y asignaciones) cuando el backend combina `@GlobalRoles` con `@RequirePermissions`; un permiso como `catalogs:read` no abre editores admin que además exigen rol `admin`/`super-admin`;
- usa `authorization.grants` para matrices, detalle de roles y selector de contexto;
- no reconstruye RBAC desde joins locales.

### `sacdia-app`
- usa `authorization.effective.permissions` para acciones habilitadas;
- usa `authorization.effective.scope.club` como contexto activo;
- usa `authorization.grants.club_assignments` para selector de contexto;
- no usa metadata legacy como fuente de autorización nueva.

## Referencias activas
- `docs/canon/source-of-truth.md`
- `docs/canon/runtime-sacdia.md`
- `docs/canon/auth/modelo-autorizacion.md`
- `docs/features/auth/AUTHORIZATION-CANONICAL-CONTRACT.md`
- `docs/features/auth/PERMISSIONS-SYSTEM.md`
- `docs/features/auth/RBAC-ENFORCEMENT-MATRIX.md`
- `docs/api/ENDPOINTS-LIVE-REFERENCE.md`
- `sacdia-backend/src/auth/auth.controller.ts`
- `sacdia-backend/src/auth/auth.service.ts`
- `sacdia-backend/src/auth/oauth.controller.ts`
- `sacdia-backend/src/auth/mfa.controller.ts`
- `sacdia-backend/src/auth/sessions.controller.ts`
- `sacdia-backend/src/common/services/authorization-context.service.ts`
