# Cierre de año eclesiástico (year-end y year-cut)

**Estado**: IMPLEMENTADO
**Verificado contra código**: 2026-12-14 (rama `development`; sacdia-backend #733, sacdia-admin #349, sacdia-app #332)

## Descripcion de dominio

El cambio de año eclesiástico tiene dos procesos independientes:

- **Cierre automático (`year-end`)**: el año se cierra solo a las 00:00 del día siguiente a su `end_date` (E+1) en hora de `America/Mexico_City`. Entrega los informes mensuales del mes de cierre, congela los informes trimestrales y anuales, cierra las finanzas del mes y resuelve los pendientes del año. **No hay cierre manual**: nadie cierra el año desde el panel.
- **Corte anual de membresía (`year-cut`)**: job diario que, al iniciar el año vigente, termina cargos vencidos, activa planes de sucesión de director y deja a los miembros que regresan como "no inscritos". Está documentado en [cron-automation.md](cron-automation.md) §11. Mientras haya un cierre vencido sin completar, el corte espera (`year_end_closing_pending`) para no correr sobre un año a medias.

`YearCutService` no llama al cierre; son flujos separados. Tras cerrar un año, el cron de cierre invoca `applyCut(now)` en la misma corrida.

Convenciones: **E** es el `end_date` del año eclesiástico. El **mes de cierre** es el mes que contiene E. La zona horaria es `ECCLESIASTICAL_YEAR_TIMEZONE` (`America/Mexico_City`).

## Que existe (verificado contra codigo)

### Backend: cron de cierre (`src/year-end/`)

- Job `ecclesiastical-year-close`: `0 0 * * *` en la zona eclesiástica. Lock Redis `cron:ecclesiastical-year-close` (TTL 23 h), registro en `cron_run_log` y arranque en `onModuleInit` (no bloqueante) para recuperar un cierre perdido. Está en `cron-job.registry.ts`: un super-admin puede forzarlo con `POST /admin/cron-jobs/ecclesiastical-year-close/run` (ver [cron-automation.md](cron-automation.md)).
- Cada corrida hace, en orden:
  1. **Avisos previos** (`sendAdvanceNotices`).
  2. **Cierres vencidos** (`runDueClosings`): años con `end_date < hoy` (día de la zona eclesiástica) y sin fila `completed` en `year_end_closures`. No filtra por `active`: un año desactivado a mano también se cierra.
  3. **Reintentos** (`retryLeftovers`): reintenta por referencia lo que falló, durante 30 días tras el cierre.
  4. Si cerró algún año, `YearCutService.applyCut(now)`.
- Cada cierre es un recorrido de pasos guardados en `year_end_closures.steps` (JSONB). Cada paso tiene hasta 3 intentos por corrida; si uno falla, la siguiente corrida retoma desde el primer paso sin completar. Los pasos son idempotentes.

### Pasos del cierre (`YEAR_END_STEP_KEYS`)

| # | Paso | Qué cierra | Conteos |
|---|---|---|---|
| 1 | `member_of_month` | Evalúa el mes de cierre de cada sección que opera (`findSectionsToEvaluate`, `runEvaluation(..., { source: 'year_end' })`). | `evaluated`, `with_winners` |
| 2 | `monthly_reports` | Inscripciones **activas**: crea el borrador del mes de cierre si falta, genera y entrega (`deliverAutomatically(..., 'year_end')`) todos los borradores y generados del año. Inscripciones que no están `active` ni `closed` (pendiente, rechazada, inactiva): sus meses pasan a `closed_undelivered`. | `created`, `generated`, `delivered`, `closed_undelivered` |
| 3 | `periodic_reports` | Congela los informes anuales (`freezeYearReports`) y los trimestrales (`freezeYearQuarters`) de las secciones que los deben: los cuatro trimestres y cualquier otro borrador del año. | `annual_frozen`, `quarterly_frozen` |
| 4 | `finance_period` | `closeMonthForClub` del mes de cierre de cada club activo. | `closed`, `already_closed` |
| 5 | `commit` | Una sola transacción (`year-end-commit.ts`) que marca su propio paso como hecho. Ver abajo. | por tipo |
| 6 | `notices` | Avisos de resultado, cada uno una sola vez. Ver abajo. | por aviso |

Los pasos 1 a 4 corren fuera de la transacción final; el paso 5 es atómico.

### Paso 5 (`commit`): qué cierra cada cosa

- **Autorizaciones de investidura** pendientes: `CLOSED_YEAR`.
- **Carpetas anuales** no cerradas: `closed`, con instantánea de la jerarquía institucional (decisión D1: se cierran en la fecha, sin tiempo extra). Las evaluaciones de sección de carpeta abiertas (`PENDING`, `SUBMITTED`, `PREAPPROVED_LF`) pasan al valor nuevo `CLOSED_YEAR` del enum `annual_folder_section_status_enum`.
- **Inscripciones** del año: `closed`.
- **Solicitudes de membresía** pendientes: `expired`.
- **Asignaciones de rol**: las `inactive` pasan a `ended` con la razón «Cerrado por cierre de año: no inscrito»; las `designated` pasan a `cancelled` (D5).
- **Solicitudes** de rol y de traslado pendientes creadas antes del cierre: rechazadas.
- **Validaciones de clase** en cadena (`SUBMITTED_FOR_VALIDATION`, `CLUB_APPROVED`, `COORDINATOR_APPROVED`, `FIELD_APPROVED`): vuelven a `IN_PROGRESS` con la nota «Devuelta por cierre de año» y conservan el progreso (D2); el progreso de sección `SUBMITTED` vuelve a `PENDING`.
- **Solicitudes de certificado institucional** `PENDING_REVIEW`: `REJECTED`, con evento.
- **Seguros**:
  - órdenes vencidas: `EXPIRED`;
  - `ISSUED` y `PROOF_REJECTED`: `CANCELLED` con `cancel_reason = 'year_end'`;
  - `PROOF_SUBMITTED`: `CANCELLED` con `cancel_reason = 'year_end_unreviewed_proof'`, el comprobante se conserva (D3);
  - compras y asignaciones `PENDING_CONFIRMATION`: `REJECTED`;
  - asignaciones `ACTIVE` con `valid_until <= E`: `EXPIRED`;
  - reasignaciones `PENDING`: `REJECTED`.
- **Planes de sucesión de director** `scheduled` o `blocked`: `cancelled` (D5).
- **Año**: `active = false` y `activateYearCovering(E+1)` activa el año que cubre el día siguiente, si existe.
- **Auditoría**: evento `YEAR_END_CLOSED` con `event_key = year_end:{id}:closed`.
- D4: el modelo legado `folders` / `folders_section_records` se ignora.

### Paso 6 (`notices`)

Cada aviso se envía una sola vez (clave `audit_logs.event_key = year_end:{id}:notice:{key}`):

- `closing_delivered`: a la directiva de las secciones cuyo informe del mes de cierre se entregó.
- Comprobantes de seguro cancelados: a los roles de campo local (`director-lf`, `assistant-lf`).
- Sucesiones canceladas: al campo local y a la directiva del club.
- `closed_summary`: a `super-admin` y `admin`.

Los textos viven en `notifications.year_end.*` (es, en, fr, pt-BR); se envían en español.

### Avisos previos (30 y 7 días)

30 y 7 días antes de E el cron avisa a los roles de campo local con conteos de lo que quedará pendiente: inscripciones por validar, carpetas sin evaluar, comprobantes de seguro sin revisar e investiduras sin resolver. La ventana (`d30`, `d7`) se reclama una vez por campo local (`lf{id}`). No hay aviso al club.

Si ningún año cubre E+1 se avisa una vez al `super-admin` (`missing_next_year`).

### Prerrequisito: el año siguiente

El cierre no depende de que exista el año siguiente, pero la operación sí: sin él, tras el cierre no hay año activo. Por eso:

- El catálogo valida cada año (`admin-reference.service.ts`): inicia el día 1 de un mes (`ADMIN_ECCLESIASTICAL_YEAR_MONTH_BOUNDS`), termina el último día de un mes, dura 12 meses (`ADMIN_ECCLESIASTICAL_YEAR_LENGTH`) y no deja hueco con el año vecino (`ADMIN_ECCLESIASTICAL_YEAR_GAP`, con el id del vecino).
- Cambiar las fechas de un año cuyo cierre está `running` o `completed` responde 409 `ADMIN_ECCLESIASTICAL_YEAR_CLOSED_LOCKED`.
- Crear un año después del cierre (`createEcclesiasticalYear` llama a `activateIfClosingWaits`): si el año anterior tiene un cierre `completed` con `next_year_id` nulo y el nuevo cubre hoy, el nuevo se activa y se rellenan `next_year_id` y `next_year_activated_at`.

### API de lectura (`year-end.controller.ts`)

Solo lectura. `@GlobalRoles(ADMIN, SUPER_ADMIN)` (`assistant-admin` entra por alias de rol), `ecclesiastical_years:read` y recurso `global`.

| Método | Ruta (`/api/v1`) | Uso |
|---|---|---|
| GET | `/year-end/overview?ecclesiastical_year_id=` | Estado del cierre de un año: `state` (`open`, `closing`, `closed`, `no_year`), `closes_at` (00:00 de E+1; el panel muestra 23:59 de E), `days_left`, año siguiente, alcance, `preview` con los conteos de lo que se cierra, `breakdown` por unión y campo local, `blockers` y `closure` (pasos, fechas, `late_left`). Sin parámetro elige: el año terminado y activo; si no, el que cubre hoy; si no, el último terminado. |
| GET | `/year-end/closures` | Historial: `{ year_id, label, closed_at, actor_kind, totals { enrollments, folders, reports_delivered, undelivered }, status }`. |

`POST /year-end/:yearId/close` y `GET /year-end/:yearId/preview` **se retiraron**, igual que el código `YEAR_END_YEAR_CLOSED`. `preview` y `breakdown` del `overview` se calculan con la visibilidad del actor (`resolveReportVisibilityScopeForActor`); el cierre en sí es de todo el sistema.

### Admin

`/dashboard/year-end`: pantalla de solo lectura (`viewOnlyScreen("year-end")` con `ecclesiastical_years:read`; antes pedía `:update`). La ven `admin`, `super-admin` y `assistant-admin`; el coordinador no. Muestra el estado del año, la cuenta regresiva, lo que se cerrará, los bloqueos y el historial. No tiene botón de cierre.

### App móvil

Sin pantalla propia. La app refleja el resultado en el estado de inscripción anual (ver [gestion-clubs.md](gestion-clubs.md), "Plantilla anual de miembros") y muestra el informe mensual cerrado sin entregar como «Cerrado sin entregar» (ver [monthly-reports.md](monthly-reports.md)).

### Backend: corte anual (`src/year-cut/`)

- `YearCutCronService`: `@Cron('5 6 * * *', timeZone: 'UTC')` y también en `onModuleInit`. Lock Redis `cron:ecclesiastical-year-cut` (TTL ~23 h) y `cron_run_log` con `job_name = ecclesiastical-year-cut`. Espera mientras haya un cierre vencido pendiente.
- `YearCutService.applyCut`: procesa por club, con `pg_advisory_xact_lock(club_id, year_id)` y ledger `club_year_transitions`. Termina cargos vencidos, activa `director_succession_plans` programados, inscribe a quienes pasan de tipo de club y deja a los demás como `member` inactivo del año vigente.
- Tras cada club invalida la caché de autorización de los usuarios afectados.
- Resumen: `{ ended, activated, returnedNotEnrolled, typeGraduatesEnrolled, usersInvalidated }`. Sin endpoint HTTP.

### Base de datos

- `year_end_closures`: PK `year_id` (FK), `status` (`running`, `completed`, `failed`), `actor_kind` (`system`, `user`), `started_at`, `finished_at`, `steps` JSONB, `totals` JSONB, `next_year_id`, `next_year_activated_at`. Los años ya cerrados a mano se rellenaron con `actor_kind = 'user'`.
- `ecclesiastical_years.active`, `club_enrollments.status` / `closed_at`, `annual_folders.status` / `closed_at` / `hierarchy_context_id`.
- `monthly_reports.status` (valor `closed_undelivered`) y `delivered_via`.
- `field_payment_orders.cancel_reason`, `annual_folder_section_status_enum` con `CLOSED_YEAR`.
- `club_role_assignments`, `director_succession_plans`, `class_counselor_assignments`, `club_year_transitions` (corte anual).
- Migración `20261214130000_year_end_closures` (ver [SCHEMA-REFERENCE.md](../database/SCHEMA-REFERENCE.md)).

## Gaps y pendientes

- La evidencia de carpeta que cuenta para el puntaje aún lee las tablas legadas `folders_section_records`; en un año nuevo da 0 (ver [DECISIONS-PENDING.md](../audit/DECISIONS-PENDING.md)).
- `quarter_to_freeze` del `overview` está fijo en el trimestre 4; el desglose no trae totales de carpetas ni informes por unión.
- Cierre automático y despliegue: con 2026 activo y 2027 creado, el primer cierre ocurre a las 00:00 del 1 de enero de 2027 (México); los avisos previos caen alrededor del 1 y el 24 de diciembre.
