# Runtime — Miembro del mes (Member of the Month)

**Estado**: ACTIVE
**Autoridad rectora**: `docs/canon/source-of-truth.md`
**Tipo de documento**: runtime canonizado, documented-as-built
**Ámbito**: reconocimiento institucional mensual del miembro con mayor puntaje dentro de una sección de club, evaluación automática por cron, evaluación manual por director y notificación a ganadores + liderazgo

<!-- VERIFICADO contra código 2026-12-14 (Miembro del mes V2: evaluaciones registradas, cobertura, zona eclesiástica y cierre de año) y 2026-04-22: member-of-month.controller.ts, member-of-month.service.ts, member-of-month-cron.service.ts, schema Prisma y superficie admin multi-sección cruzados con implementación real. -->

---

## 1. Propósito

Canoniza el subsistema de **Miembro del Mes** (MoM) como capa operativa vigente del runtime de SACDIA. Es un acto institucional recurrente que reconoce trayectoria dentro del periodo operativo, alimentado por el scoring semanal (`weekly_record_scores`) y articulado con comunicaciones (notificación al ganador + directores de la sección).

El subsistema es conceptualmente distinto de:
- **achievements** (`docs/canon/runtime-achievements.md`) — logros individuales evaluados por eventos, con tiers estáticos;
- **rankings institucionales** (`docs/canon/runtime-rankings.md`) — clasificación anual de clubes.

MoM es reconocimiento **mensual**, **por sección**, **del miembro**. Tres dimensiones ortogonales a los otros subsistemas.

---

## 2. Alcance canonizado

Dentro del canon:
- contrato de evaluación (automática vs manual);
- política de empates (todos los miembros con el puntaje máximo son ganadores del periodo);
- idempotencia del periodo (borrar e insertar);
- fuente del scoring (`weekly_record_scores`);
- permisos propios del dominio (ver §7);
- emisión de notificaciones a ganadores y directores.

Fuera del canon:
- UI específica (cards, diálogos);
- políticas de comunicación pública (ceremonias, premios físicos);
- integración con rankings de clubes.

---

## 3. Modelo de datos

Modelo `member_of_month` (`sacdia-backend/prisma/schema.prisma:1469-1484`):

| Campo | Tipo | Nota |
|-------|------|------|
| `member_of_month_id` | `int` (autoincrement, PK) | |
| `club_section_id` | `int` | FK a `club_sections` |
| `user_id` | `uuid` | FK a `users` |
| `month` | `int` | 1–12 |
| `year` | `int` | |
| `total_points` | `int` | agregado desde `weekly_record_scores` |
| `notified` | `boolean` | default `false` |
| `created_at` | `timestamptz` | |

Uniqueness: `(club_section_id, user_id, month, year)`. Índice: `(club_section_id, month, year)`.

`member_of_month` es **plano y minimalista**: no guarda autoría ni origen. Eso vive en la tabla `member_of_month_evaluations` (migración `20261214121000_member_of_month_evaluations`):

| Campo | Tipo | Nota |
|-------|------|------|
| `id` | `int` (PK) | |
| `club_section_id` | `int` | FK a `club_sections` |
| `year`, `month` | `int` | |
| `evaluated_at` | `timestamptz` | |
| `source` | `text` | `auto`, `manual` o `year_end` |
| `evaluated_by` | `uuid` | nulo en `auto` y `year_end` |
| `winners_count` | `int` | 0 si la sección se evaluó sin ganadores |
| `top_points` | `int` | |

Uniqueness: `(club_section_id, year, month)`. Cada evaluación hace upsert de esta fila en la misma transacción que escribe los ganadores, con o sin ganadores. Así «evaluada sin ganadores» (`none`, «Sin puntos») se distingue de «sin evaluar» (`not_evaluated`: venció el plazo y no hay fila ni ganadores). Un ganador cuenta como prueba de evaluación aunque sea anterior a la tabla; no se infiere `none` para meses sin datos. El plazo (`evaluates_at`) es el inicio del mes siguiente en México más 5 minutos (E+1 00:00 en el mes de cierre).

---

## 4. Política de empates

Un periodo `(club_section_id, month, year)` puede tener **múltiples ganadores** si varios miembros tienen el mismo `total_points` máximo. La constraint `@@unique([club_section_id, user_id, month, year])` permite múltiples filas por periodo siempre que sean usuarios distintos.

Regla canonizada: **todos los miembros con el máximo puntaje son ganadores del periodo**. No hay desempate adicional. La decisión es consciente — el reconocimiento institucional no penaliza empates.

---

## 5. Pipeline de evaluación

Servicio: `sacdia-backend/src/member-of-month/member-of-month.service.ts`.

### 5.1 Evaluación automática (cron)

- `member-of-month-cron.service.ts` — `@Cron('5 0 1-3 * *', { name: 'member-of-month-auto-evaluate', timeZone: 'America/Mexico_City' })` (zona eclesiástica; antes `5 0 1 * *` en UTC).
- Corre los días 1 a 3 de cada mes a las 00:05 hora de México y es retomable: solo toma las secciones sin fila en `member_of_month_evaluations` (`findSectionsToEvaluate`).
- El mes anterior se calcula en esa zona (`previousMonthInTimeZone`). Si ese mes es el mes de cierre de un año eclesiástico (`findYearClosingInMonth`), no hace nada: lo evalúa el paso 1 del cierre de año el día E+1 (`source = 'year_end'`; ver `docs/features/cierre-anual.md`).
- **Universo**: secciones con club principal activo que operaron ese mes (inscripción del año `active` o `closed`, o informe mensual del mes; `operating-sections.ts`, la misma regla de los informes y el cumplimiento).
- Llama `runEvaluation(sectionId, month, year, { source: 'auto' })` en lotes de 10, con timeout interno de 5 minutos por corrida (deja log y termina sin propagar error).

### 5.2 Evaluación manual

- Endpoint: `POST /api/v1/clubs/:clubId/sections/:sectionId/member-of-month/evaluate` (`member-of-month.controller.ts:77`).
- Body: `{ month, year }`.
- Guard: `JwtAuthGuard` + `PermissionsGuard` + `@AuthorizationResource({ type: 'club', clubIdParam: 'clubId' })`.
- Validación adicional: `assertIsDirector` — solo el director o el subdirector (`deputy-director`) con cargo activo en la sección pueden disparar; si no, `403 MOM_FORBIDDEN` (sacdia-backend #738). La misma lista decide qué directivos reciben el aviso de los ganadores.
- Rate limit: 5 requests por minuto.
- Mismo universo que la automática: si la sección no opera el mes (sin inscripción `active` o `closed` del año ni informe mensual del mes), responde `409 MOM_SECTION_NOT_OPERATING` y no escribe nada (sacdia-backend #734).
- Registra la evaluación con `source = 'manual'` y `evaluated_by`.

### 5.3 Idempotencia

Tanto la evaluación automática como la manual son **idempotentes**: antes de insertar ganadores, el servicio borra todas las filas existentes para `(club_section_id, month, year)` y reinserta. Esto permite re-ejecutar la evaluación cuando cambien datos de scoring sin estados intermedios.

---

## 6. Fuente del scoring

La agregación se hace sobre `weekly_record_scores` de miembros activos de unidades activas de la sección durante el periodo `(month, year)`. El cruce usa semanas de scoring domingo–sábado (`America/Mexico_City`) cuyo **sábado** cae en ese mes calendario (`getScoringWeekRangeForMonth` en `src/common/clock/scoring-week.ts`). Canon de calendario: `docs/canon/decisiones-clave.md` §25.

Referencia feature: `docs/features/weekly-records.md` + canon `runtime-sacdia.md` §unit operation. El scoring semanal es el eje; MoM es un agregado mensual derivado.

Invariante: cualquier cambio en la agregación de `weekly_record_scores` (fórmula, categorías, caps) impacta directamente el resultado de MoM. Cambios de scoring deben coordinarse con este canon.

---

## 7. Permisos canonizados

Permisos vigentes (dominio propio, migrados desde `units:*` en 2026-04-22):

- `mom:read` — consulta de ganadores vigentes e historial por sección;
- `mom:supervise` — supervisión multi-sección (admin y coordinadores por `club_section_ids`; roles territoriales de campo/unión/DIA);
- `mom:evaluate` — disparar evaluación manual (mantiene validación adicional de director o subdirector activo en la sección).

Distribución inicial tras migración:
- `mom:read` — todos los roles de club (member, counselor, secretary, treasurer, secretary-treasurer, deputy-director, director) + globales field-level+ (assistant-lf y copias JOIN) + admin/super-admin.
- `mom:evaluate` — desde sacdia-backend #738, solo `director` y `deputy-director` entre los roles de club, más admin, assistant-admin y super-admin (que tienen todos los permisos no destructivos). La migración `20261215120000_mom_evaluate_section_directors_only` se lo quitó a counselor, secretary, treasurer, secretary-treasurer, assistant-lf y sus copias (director-lf, director-union, assistant-union, director-dia, assistant-dia).
- `mom:supervise` — globales field-level+ (assistant-lf, director-lf, assistant-union, director-union, assistant-dia, director-dia) + admin/super-admin + `coordinator`/`zone-coordinator`/`general-coordinator` (alcance por `coordinator_assignments`, no por campo local).

El permiso anterior `units:read`/`units:update` ya no rige en los 4 handlers de MoM. La migración es cambio duro (sin compat window) porque el seed otorga `mom:*` a todos los roles que tenían `units:*` antes de que los handlers conmuten — garantizando continuidad de acceso sin ventana de deprecación necesaria.

---

## 8. Superficie API canonizada

| Path | Método | Scope | Permiso |
|------|--------|-------|---------|
| `/clubs/:clubId/sections/:sectionId/member-of-month` | GET | ganador vigente por sección | `mom:read` |
| `/clubs/:clubId/sections/:sectionId/member-of-month/history` | GET | historial paginado | `mom:read` |
| `/clubs/:clubId/sections/:sectionId/member-of-month/evaluate` | POST | evaluación manual | `mom:evaluate` |
| `/member-of-month/admin/list` | GET | supervisión multi-sección (admin/coordinator); el panel ya no la usa | `mom:supervise` |
| `/member-of-month/admin/coverage` | GET | cobertura por territorio y mes | `mom:supervise` |
| `/member-of-month/admin/sections` | GET | filas por sección y mes (`view=attention`) | `mom:supervise` |
| `/member-of-month/admin/sections/:sectionId/history` | GET | historial de una sección (12 por defecto, máx. 36) | `mom:supervise` |

Scope del endpoint admin: solo `super-admin` ve todo; coordinator queda forzado a `club_section_ids` de `getEffectiveCoordinatorSectionIds` (el query `local_field_id` se ignora). Desde 2026-12-04 todos los demás se recortan al territorio que resuelve `resolveActorTerritoryScope` (`admin` y `assistant-admin` a su ancla: Unión, si no Campo local, si no División; roles de Campo, Unión y División a su nivel); un actor sin territorio válido recibe 403 `ADMIN_USER_SCOPE_MISSING`. El query `local_field_id` ya no define el alcance de nadie: solo estrecha dentro de él.

---

## 9. Notificaciones canonizadas

Al completar una evaluación (automática o manual), el servicio emite dos comunicaciones visibles vía `NotificationsService` (ver `docs/canon/runtime-communications.md`):

1. notificación al usuario ganador — `notifySafe` o `sendToUser` con `source = 'member-of-month:winner'`;
2. notificación a directores/liderazgo de la sección — `sendToSectionRole` con `source = 'member-of-month:section'`.

Marca `member_of_month.notified = true` tras emitir.

Invariante: los empates emiten una notificación por ganador individual; los directores reciben una sola notificación agregada por sección-periodo.

---

## 10. Admin de supervisión por territorio

Página: `sacdia-admin/src/app/(dashboard)/dashboard/member-of-month/page.tsx` (rediseño V2, sacdia-backend #733, sacdia-admin #349 y sacdia-app #332).

- URL: `?period=YYYY-MM&scope=<nivel>:<id>&view=attention&open=<sectionId>`;
- resumen de cobertura por territorio (`GET /member-of-month/admin/coverage`), filas por sección (`GET /member-of-month/admin/sections`) y hoja con el historial (`GET /member-of-month/admin/sections/:sectionId/history`);
- chips «Ganador», «Empate», «Sin puntos» (`none`: evaluada, sin puntos), «Pendiente» y «Sin evaluar» (`not_evaluated`: venció sin fila; provisional detrás de `SHOW_NOT_EVALUATED`);
- no hay «Re-evaluar»: la pantalla anterior y su `EvaluateDialog` se retiraron. `GET /member-of-month/admin/list` queda en el backend sin uso en el panel;
- el coordinador la ve como «Tus secciones».

Navegación: entry en nav-config bajo "Solicitudes y Reportes" con icon `Trophy`.

---

## 11. Relación con otros canones

- `docs/canon/runtime-sacdia.md` — scoring semanal como eje operativo.
- `docs/canon/runtime-communications.md` — emisión de notificaciones con `source` trazable.
- `docs/canon/runtime-achievements.md` — sistema de tiers del miembro; distinto subsistema.
- `docs/canon/runtime-rankings.md` — clasificación anual de clubes; distinto subsistema.
- `docs/canon/decisiones-clave.md` — decisión 16 (canonización del dominio MoM).

---

## 12. Invariantes

- ninguna evaluación de MoM puede mutar datos de `weekly_record_scores`; es lector puro del scoring;
- un periodo `(club_section_id, month, year)` puede tener múltiples ganadores por empate — ninguna regla debe forzar desempate;
- la evaluación (auto, manual o de cierre de año) es idempotente: borra e inserta los ganadores y hace upsert de la fila de `member_of_month_evaluations` en la misma transacción; no rechaza re-evaluación;
- la notificación a ganador y liderazgo es obligatoria al completar evaluación; `notified=false` con ganadores presentes indica fallo previo, no un estado operativo válido;
- el `AuthorizationContextService` es la única fuente canónica para derivar scope del coordinador en el endpoint admin;
- los permisos vigentes son `mom:read`, `mom:supervise`, `mom:evaluate` (dominio propio canonizado). Reutilizar `units:*` en nuevos endpoints de MoM rompe la frontera de concerns — si hace falta otro permiso, agregar a `mom:*` o justificar con decisión explícita.
