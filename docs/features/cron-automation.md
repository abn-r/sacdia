# Cron Automation (jobs programados del backend)

**Estado**: IMPLEMENTADO

<!-- Actualizado 2026-12-17: Sistema V2 (sacdia-backend #755, sacdia-admin #368): `fcm-tokens-stale-cleanup` ya registra su corrida; 22 de los 24 jobs persisten en `cron_run_log`; lectura de `GET /admin/cron-jobs` abierta a admin; `next_run_at`; 6 colas en `jobs-overview`. Actualizado 2026-12-14: totales recontados contra el código (24 jobs). Job 24 `ecclesiastical-year-close` (cierre automático del año, sacdia-backend #733); jobs 5 y 6 pasan a la zona eclesiástica. VERIFICADO contra código 2026-10-21 (rama feat/admin-run-cron-now de sacdia-backend): los 23 @Cron de src/ están listados en `src/admin/cron-jobs/cron-job.registry.ts` y en el inventario de abajo. ScheduleModule registrado en app.module.ts. El job 11 (year-cut) ya no activa CRA designated ni crea member active; ledger/SQL anual no declarado aplicado a Neon. La mayoría opera en UTC; monthly report reminders opera en America/Mexico_City por ser comunicación de calendario local; cron-alert-check y fcm-tokens-stale-cleanup no declaran zona horaria. -->

## Descripción de dominio

El backend SACDIA ejecuta jobs programados que automatizan flujos institucionales recurrentes: generación de reportes mensuales, recordatorios de reportes mensuales, cierre financiero, cálculo de rankings anuales, evaluación de miembro del mes, recordatorios de actividades, expiración de solicitudes, cleanup de tokens/sesiones y limpieza de exportes vencidos, informes trimestrales y anuales, corte y cierre del año eclesiástico, alertas por jobs fallidos, recordatorios de autorización de investidura, recordatorios del plazo de seguros, recordatorio de fin de mes de finanzas y los ciclos de edad y tutor de los perfiles familiares. En total son **24 jobs** `@Cron` (ver «Inventario de jobs»).

La mayoría de los jobs operan en **UTC** (ver «Política común canonizada»); los recordatorios de reportes mensuales, Miembro del mes, el cierre financiero mensual y el cierre de año operan en `America/Mexico_City` (la zona eclesiástica, `ECCLESIASTICAL_YEAR_TIMEZONE`) porque son hechos de calendario local. Dos jobs (`cron-alert-check` y `fcm-tokens-stale-cleanup`) no declaran zona horaria y usan la del proceso. Son **idempotentes por diseño** (usan locks distribuidos o verificaciones de estado previo; algunos solo dependen de la verificación de estado) y siguen un patrón **fire-and-forget** desde el scheduler — fallos dentro de un job no detienen el resto del pipeline ni propagan excepciones al caller original del endpoint que disparó el flujo.

Varios jobs están gobernados por `system_config` o feature flags (ver «Feature flags / system_config») para habilitar/deshabilitar por ambiente sin redeploy.

## Que existe (verificado contra código)

### Infraestructura

- **Módulo NestJS**: `ScheduleModule.forRoot()` registrado en `sacdia-backend/src/app.module.ts:75`.
- **Timezone**: UTC explícito (`timeZone: 'UTC'`) en 17 de los 24 jobs. Excepciones: `monthly-reports-reminders`, `finance-month-end-reminder`, `member-of-month-auto-evaluate`, `finance-period-closing` y `ecclesiastical-year-close` usan `{ timeZone: 'America/Mexico_City' }`; `cron-alert-check` y `fcm-tokens-stale-cleanup` no pasan `timeZone` y corren en la zona del proceso del servidor.
- **Locks distribuidos**: 11 jobs toman un lock en Redis (`DistributedLockService.tryAcquire`) para evitar ejecución concurrente entre múltiples instancias (ver cada job para clave y TTL). Siete jobs (4, 5, 9, 10, 12, 16 y 17) toman el candado de corrida compartido `cron-run:<job>` (sección «Candado de corrida compartido»). `rankings-recalculate` y `finance-period-closing` no tienen candado a nivel del `@Cron`: el primero usa un lock por año dentro del recálculo y el segundo depende de su idempotencia y de la cola BullMQ.
- **Logging**: estructurado vía `Logger` de NestJS; fallos por entidad se loguean y continúan con el siguiente elemento del batch.
- **Los `@Cron` corren dentro del proceso de la API.** `ScheduleModule` vive en el mismo proceso NestJS: si el servicio está dormido, **ningún cron corre**. El servicio `development` ("API Sacdia", plan Free de Render) se suspende tras unos 15 minutos sin tráfico y la primera petición paga un arranque en frío (en la observación del 2026-10-21, unos 24 s); todas las entradas de `cron_run_log` se detuvieron desde el 2026-10-20 20:30 UTC hasta que se despertó el servicio. Afecta a **todos** los jobs (purgas, recordatorios, vencimientos, barridos). Decisión del 2026-10-21: se deja así en desarrollo; **producción necesita un plan de pago siempre encendido** (ver `docs/deployment/DEPLOYMENT-GUIDE.md`, §0.6, punto 10). No confíes en la hora de un cron en `development`: consulta `cron_run_log` y, si necesitas que corra uno, usa «Ejecutar ahora» (ver «Observabilidad admin»). Alternativas descartadas por ahora, si algún día hiciera falta fiabilidad en desarrollo: un ping externo de keep-alive, o mover los crones a Render Cron Jobs o GitHub Actions que llamen a endpoints internos protegidos.

### Candado de corrida compartido

**Estado**: mergeado en `development` el 2026-10-21 (sacdia-backend PR #538).

`CronRunLock.runExclusive(jobName, ttlMs, fn)` (`sacdia-backend/src/common/services/cron-run-lock.service.ts`) ejecuta `fn` solo si toma el candado del job. El candado es atómico y tiene dueño: se toma con `SET NX PX` en Redis y se libera con comparación de dueño (compare-and-delete), así que una corrida no borra el candado de otra. Sin Redis usa un respaldo en memoria, que solo coordina dentro del mismo proceso.

- **Clave**: `cron-run:<job>`. La comparten la ejecución programada y la manual («Ejecutar ahora»).
- **Jobs con candado propio** (`cron:<job>`, columna «Candado» del inventario) no cambian de clave.
- **`rankings-recalculate` y `finance-period-closing`** no usan este candado.

**Solape**: si la clave ya está tomada, la corrida termina como `skipped`.

- Ejecución programada: en los jobs 4, 5, 9, 10 y 17 escribe una fila `skipped` con `reason: run_lock_held` en `cron_run_log`. En los jobs 12 y 16, que no registran corridas, solo deja un aviso (`warning`) en el log.
- Ejecución manual: siempre escribe una fila `skipped`, también en los jobs 12 y 16.

| Job | Clave | TTL |
|---|---|---|
| 4 `data-export-cleanup` | `cron-run:data-export-cleanup` | 30 min |
| 5 `member-of-month-auto-evaluate` | `cron-run:member-of-month-auto-evaluate` | 15 min |
| 9 `cleanup-expired-records` | `cron-run:cleanup-expired-records` | 10 min |
| 10 `fcm-tokens-cleanup` | `cron-run:fcm-tokens-cleanup` | 10 min |
| 12 `investiture-achievement-intent` (y su reconciliación al arrancar) | `cron-run:investiture-achievement-intent` | 4 min |
| 16 `cron-alert-check` | `cron-run:cron-alert-check` | 10 min |
| 17 `fcm-tokens-stale-cleanup` | `cron-run:fcm-tokens-stale-cleanup` | 10 min |

### Inventario de jobs

> [!NOTE]
> Recuento del 2026-12-14 contra `development`, más el job 25 (2026-12-18, sacdia-backend #758): 25 `@Cron`, uno por entrada de la allowlist. 17 corren en UTC, 6 en `America/Mexico_City` y 2 sin zona; 23 registran su corrida en `cron_run_log` (desde sacdia-backend #755 también el job 17), y 12 notifican. Los últimos en entrar son el job 22 `family-majority-release` (backend #654), el 23 `insurance-deadline-reminder` (backend #732, app #331) y el 24 `ecclesiastical-year-close` (backend #733).

Los 25 jobs coinciden con la allowlist `CRON_JOB_DEFINITIONS` de `src/admin/cron-jobs/cron-job.registry.ts` (un spec escanea las fuentes y falla si un `@Cron` aparece o desaparece sin entrada). La columna «Job» muestra el nombre de `cron_run_log.job_name` (`jobName` del registro). «Notifica» marca los jobs que envían **avisos reales** (push, bandeja o correo) a personas.

| # | Job (`job_name`) | Cron | Frecuencia efectiva | Módulo | Notifica | Candado (TTL) |
|---|------------------|------|---------------------|--------|----------|---------------|
| 1 | Monthly reports auto-generate (`monthly-reports-auto-generate`) | `0 23 * * *` | diario 23:00 UTC | `monthly-reports` | No | `cron:` · 23 h |
| 2 | Monthly reports reminders (`monthly-reports-reminders`) | `0 9 * * *` | diario 09:00 America/Mexico_City, emite solo dias 27/1/4/5/6 (mes normal) o E-4 y E (mes de cierre) | `monthly-reports` | Sí (push) | `cron:` · 23 h |
| 3 | Nightly rankings recalculation (`rankings-recalculate`) | `0 2 * * *` | diario 02:00 UTC | `annual-folders` | No | Por año, dentro del recálculo (10 min) |
| 4 | Data export cleanup (`data-export-cleanup`) | `0 4 * * *` | diario 04:00 UTC | `data-export` | No | `cron-run:` · 30 min |
| 5 | Member of the month auto-evaluate (`member-of-month-auto-evaluate`) | `5 0 1-3 * *` | días 1 a 3 del mes, 00:05 America/Mexico_City (retomable) | `member-of-month` | Sí (push/bandeja a ganadores y directores) | `cron-run:` · 15 min |
| 6 | Finance period closing (`finance-period-closing`) | `0 0 1 * *` | día 1 del mes, 00:00 America/Mexico_City | `finances` | No | Ninguno (verifica estado previo) |
| 7 | Activity reminders (`activities-reminder`) | `*/15 * * * *` | cada 15 minutos UTC; calcula la hora en la zona horaria del campo local | `activities` | Sí (push) | `cron:` · 14 min |
| 8 | Membership requests expiry (`membership-requests-expiry`) | `3 * * * *` | cada hora en el minuto :03 UTC | `membership-requests` | No | `cron:` · 55 min |
| 9 | Cleanup expired sessions/tokens (`cleanup-expired-records`) | `EVERY_6_HOURS` (`0 */6 * * *`) | cada 6 horas UTC | `common` | No | `cron-run:` · 10 min |
| 10 | Cleanup inactive FCM tokens >90d (`fcm-tokens-cleanup`) | `EVERY_DAY_AT_3AM` (`0 3 * * *`) | diario 03:00 UTC | `common` | No | `cron-run:` · 10 min |
| 11 | **Ecclesiastical year cut** (`ecclesiastical-year-cut`) | `5 6 * * *` | diario 06:05 UTC (~00:05 CST / ~23:05 CDT México) | `year-cut` | Sí, condicional (omite un plan de director: aviso a `super-admin`, `admin` y la dirección del campo local; lo activa: aviso al sucesor y al saliente) | `cron:` · ~23 h + `pg_advisory_xact_lock` |
| 12 | Investiture achievement intent (`investiture-achievement-intent`) | `*/5 * * * *` | cada 5 minutos UTC, y también al arrancar | `investiture-requests` | No | `cron-run:` · 4 min (solo aviso) |
| 13 | Investiture authorization reminders (`investiture-authorization-reminders`) | `*/15 * * * *` | cada 15 minutos UTC; envía a las 10:00 locales de cada Campo | `investiture-requests` | Sí (correo) | `cron:` · 14 min |
| 14 | Annual reports auto-generate (`annual-reports-auto-generate`) | `30 3 * * *` | diario, 03:30 UTC | `annual-reports` | No | `cron:` · 23 h |
| 15 | Quarterly reports auto-generate (`quarterly-reports-auto-generate`) | `0 3 * * *` | diario, 03:00 UTC | `quarterly-reports` | No | `cron:` · 23 h |
| 16 | Cron alert check (`cron-alert-check`) | `5,20,35,50 * * * *` | cada 15 minutos (minutos :05, :20, :35, :50), zona del proceso | `common` | Sí (correo + bandeja a super-admin) | `cron-run:` · 10 min (solo aviso) |
| 17 | Stale FCM tokens cleanup (`fcm-tokens-stale-cleanup`) | `0 3 * * 0` | domingos 03:00, zona del proceso | `notifications` | No | `cron-run:` · 10 min |
| 18 | Dependent profiles purge (`dependent-profiles-purge`) | `20 4 * * *` | diario 04:20 UTC | `guardianships` | No | `cron:` · 23 h |
| 19 | Pending teen guardian (`pending-teen-guardian`) | `40 4 * * *` | diario 04:40 UTC | `guardianships` | Sí (push + bandeja al adolescente) | `cron:` · 23 h |
| 20 | Family age transitions (`family-age-transitions`) | `0 14 * * *` | diario 14:00 UTC | `guardianships` | Sí (push + bandeja a tutores) | `cron:` · 23 h |
| 21 | Finance month-end reminder (`finance-month-end-reminder`) | `0 10 25 * *` | día 25 del mes, 10:00 America/Mexico_City | `finances` | Sí (push + bandeja a tesorería y dirección) | `cron:` · 23 h solo sin Redis |
| 22 | Family majority release (`family-majority-release`) | `30 9 * * *` | diario 09:30 UTC | `guardianships` | Sí (push + bandeja, correo si hay; a la persona, a tutores verificados y a directores de custodia) | `cron:family-majority-release` · 23 h |
| 23 | Insurance deadline reminder (`insurance-deadline-reminder`) | `0 * * * *` | cada hora UTC; envía a las 10:00 en la zona horaria de cada ciclo | `insurance` | Sí (push + bandeja a la directiva de la sección; resumen a director-lf y assistant-lf) | `cron:` · 55 min solo sin Redis |
| 24 | **Ecclesiastical year close** (`ecclesiastical-year-close`) | `0 0 * * *` | diario 00:00 America/Mexico_City y al arrancar | `year-end` | Sí, condicional (avisos a 30 y 7 días, resultado del cierre; ver su detalle) | `cron:ecclesiastical-year-close` · 23 h |
| 25 | Audit logs retention (`audit-logs-retention`) | `30 3 * * *` | diario 03:30 America/Mexico_City; no hace nada si `AUDIT_RETENTION_ENABLED` no es `true` | `audit-logs` | No | `cron:` · 23 h |

Notas del inventario:

- Los jobs 1, 3, 6 y 25 delegan el trabajo a una cola BullMQ cuando hay Redis (5 intentos, backoff exponencial desde 1 min); sin Redis corren en línea y sin reintento. El job 21 hace lo mismo con 3 intentos y un `jobId` por mes. Los otros 17 corren en el propio `@Cron`.
- `fcm-tokens-cleanup` era el nombre de `@Cron` de **dos** métodos: el job 10 (`CleanupService.cleanupInactiveFcmTokens`, inactivos >90 d, registra corrida) y el job 17 (`FcmTokensService.cleanupOldTokens`, `last_used` >90 d, registra corrida desde sacdia-backend #755). Con el nombre duplicado, solo uno de los dos se programaba. Corregido en la rama `feat/admin-run-cron-now` (sin hash todavía): el `@Cron` del job 17 pasa a llamarse `fcm-tokens-stale-cleanup`, igual que en el registro de crones.
- La columna «Candado» indica el candado de cada job, con su TTL entre paréntesis: `cron:<job>` es su candado Redis propio y `cron-run:<job>` el candado de corrida compartido (ver «Candado de corrida compartido»).
- No registran fila en `cron_run_log` dos jobs: `cron-alert-check` (16) e `investiture-achievement-intent` (12). Los otros 23 sí (el job 17 `fcm-tokens-stale-cleanup` pasó a registrarla en sacdia-backend #755).

## Detalle por job

### 1. Monthly reports auto-generate

- **Archivo**: `sacdia-backend/src/monthly-reports/monthly-reports-cron.service.ts`
- **Método**: `handleAutoGenerate()` (lógica en `MonthlyReportsService.runAutoGeneration()`)
- **Clase**: `MonthlyReportsCronService`
- **Propósito**: Cuando la feature flag `reports.auto_generate_enabled` está activa, **concilia a diario todos los periodos vencidos** de los enrollments activos: genera los informes mensuales que faltan y los borradores cuyo corte ya pasó. El corte de cada periodo es el día `reports.auto_generate_day` (entero 1–28, default 5; si el valor es inválido se usa 5) del mes siguiente a las 23:00 UTC. Ya no depende de que el cron corra justo ese día.
- **Mes de cierre del año**: `runAutoGeneration` lo omite (`lastCutMonth`); lo entrega el cierre de año (job 24) el día E+1.
- **Entidades mutadas**: `monthly_reports` (getOrCreateDraft → generate), snapshots asociados.
- **Side-effects**: con Redis encola un job BullMQ (`BackgroundJobName.MONTHLY_REPORTS_AUTO_GENERATE`, 5 intentos con backoff exponencial desde 1 min) y la fila de `cron_run_log` la escribe el worker; sin Redis ejecuta en línea y sin reintento. Logs por enrollment; procesamiento en batches.
- **Lock**: Redis `cron:monthly-reports-auto-generate`, TTL 23 h; se libera justo después de encolar (evita doble encolado entre instancias, no cubre la ejecución del worker).
- **Condiciones skip**:
  - lock distribuido no adquirido (otra instancia en curso);
  - `reports.auto_generate_enabled` ≠ `true`;
  - periodo cuyo corte aún no llegó;
  - informe del periodo ya en status distinto de `draft`.

### 2. Monthly reports reminders

- **Archivo**: `sacdia-backend/src/monthly-reports/monthly-reports-reminder-cron.service.ts`
- **Cron**: `0 9 * * *`, zona `America/Mexico_City`
- **Lock**: Redis `cron:monthly-reports-reminders`, TTL 23 h
- **Método**: `handleReminderNotifications()` (lógica en `MonthlyReportsService.runReminderNotifications()`)
- **Clase**: `MonthlyReportsReminderCronService`
- **Propósito**: Notificar a director y secretario de cada sección activa sobre la captura/cierre/disponibilidad del informe mensual.
- **Calendario funcional** (`resolveReminderSchedule(date, years)`):
  - meses normales: día 27 (`capture_reminder`: registrar avances) y días 1, 4, 5 y 6 del mes siguiente (`five_days_left`, `one_day_left`, `closed`, `generated`; el del día 6 solo si el informe existe en `generated` o `submitted`);
  - mes de cierre del año (el que contiene E): `closing_five_days_left` en E-4 y `closing_last_day` en E; los días 27/1/4/5/6 se suprimen para ese mes;
  - `closing_delivered` (E+1) lo envía el cierre de año, no este cron;
  - textos en `notifications.monthly_reports_reminder.*` (es, en, fr, pt-BR), enviados en español.
- **Destinatarios**: roles de club `director`, `secretary` y `secretary-treasurer`; no incluye subdirector.
- **Side-effects**: `NotificationsService.sendToSectionRole()` con source `monthly_reports:reminder` y categoría móvil `reminders`.
- **Condiciones skip**:
  - lock distribuido no adquirido;
  - `reports.reminders_enabled` = `false` (cualquier otro valor, o sin fila, deja los recordatorios activos);
  - día fuera del calendario programado;
  - sección sin director/secretario activo o usuarios con opt-out de `reminders`.

### 3. Nightly rankings recalculation

- **Archivo**: `sacdia-backend/src/annual-folders/rankings.service.ts`
- **Método**: `handleRankingsRecalculation()`
- **Clase**: `RankingsService`
- **Cron**: `0 2 * * *` UTC. El `@Cron` se llama `annual-folders-rankings-recalc`, pero la fila de `cron_run_log` usa `rankings-recalculate` (el nombre del registro de crones).
- **Cola**: con Redis encola un job BullMQ (5 intentos, backoff exponencial) y el worker registra la corrida; sin Redis recalcula en línea sin reintento. El cron nocturno recalcula solo rankings de **clubes**; los de miembros se piden por HTTP.
- **Propósito**: Recalcula rankings generales y por categoría de premio para todas las carpetas evaluadas o cerradas del año eclesiástico activo. Canon: `docs/canon/runtime-rankings.md`.
- **Entidades mutadas**: `club_annual_rankings` (upsert general + categorizadas, delete stales).
- **Side-effects**: lock distribuido (TTL 10 min) por año; logs de conteo.
- **Condiciones skip**:
  - `AppConflictException` (`ANNUAL_FOLDER_RANKINGS_LOCK_CONFLICT`) si otra ejecución tiene el lock;
  - kill-switch `ranking.recalculation_enabled` = `false` (devuelve `skipped`);
  - no-op si no hay carpetas evaluadas/cerradas.

### 4. Data export cleanup

- **Archivo**: `sacdia-backend/src/data-export/data-export.service.ts`
- **Método**: `cleanupExpiredExports()`
- **Clase**: `DataExportService`
- **Cron**: `0 4 * * *` UTC. **Candado**: `cron-run:data-export-cleanup` (TTL 30 min).
- **Propósito**: Marca exportes vencidos como `expired` y hace hard-delete de registros expirados + 6 meses. Limpia archivos correspondientes en Cloudflare R2.
- **Entidades mutadas**: `data_export_requests` (status, deleted_at); objetos en R2.
- **Side-effects**: R2 object deletion (fire-and-forget); logs estructurados JSON de métricas.
- **Condiciones skip**: no-op si no hay objetos expirados; advertencias si R2 falla (continúa ejecución).

### 5. Member of the month auto-evaluate

- **Archivo**: `sacdia-backend/src/member-of-month/member-of-month-cron.service.ts`
- **Método**: `handleAutoEvaluate()`
- **Clase**: `MemberOfMonthCronService`
- **Candado**: `cron-run:member-of-month-auto-evaluate` (TTL 15 min).
- **Propósito**: Evalúa el "miembro del mes" del mes anterior (calculado en la zona eclesiástica) para cada sección que operó ese mes y aún no tiene fila en `member_of_month_evaluations` (`findSectionsToEvaluate`). Corre `5 0 1-3 * *` en `America/Mexico_City`, así que es retomable los días 1 a 3. Procesa en lotes de 10 con timeout de 5 minutos. **No hace nada si el mes anterior es el mes de cierre de un año**: lo evalúa el cierre de año (`source = 'year_end'`).
- **Entidades mutadas**: `member_of_month`, `member_of_month_evaluations` y agregados de scoring (vía `memberOfMonthService.runEvaluation`).
- **Side-effects**: logs por sección (éxito/fallo); **notifica**: por cada sección evaluada, `MemberOfMonthService` avisa a cada ganador (fuente `units:member_of_month`) y a los directores, subdirectores y `directora` de la sección (fuente `units:member_of_month_director`), solo si son destinatarios de datos de club alcanzables; es no bloqueante (ver `docs/features/member-of-month.md`).
- **Condiciones skip**: no-op si no hay secciones por evaluar o si el mes anterior es un mes de cierre; timeout de 5 min por lote (continúa en siguiente ejecución mensual).
- **Re-ejecución del mes**: los ganadores ya notificados ese mes conservan `notified: true` y no se les notifica de nuevo; tampoco a los directores si ya se notificó a todos. Los eventos de logro se vuelven a emitir (su idempotencia no está verificada).

### 6. Finance period closing

- **Archivo**: `sacdia-backend/src/finances/finance-period.service.ts`
- **Método**: `handleMonthlyClosing()`
- **Clase**: `FinancePeriodService`
- **Propósito**: Cierra el período financiero del **mes anterior en la zona eclesiástica** para todos los clubs activos. El cron corre `0 0 1 * *` en `America/Mexico_City`, así que a las 00:00 del día 1 en México ya es el mes siguiente y un movimiento del último día queda dentro del mes cerrado. **Omite el mes de cierre del año**: lo cierra el paso `finance_period` del cierre de año (job 24). Crea o deja intacto `finance_period_closings` con breakdown por categoría y sección.
- **Entidades mutadas**: `finance_period_closings` (create por club). Solo lectura de `finances`, `club_sections`, `finances_categories`.
- **Side-effects**: con Redis encola un job BullMQ (5 intentos, backoff exponencial desde 1 min); sin Redis cierra en línea sin reintento. Logs por club; batch de 50 clubs por iteración. Sin lock a nivel del `@Cron`.
- **Condiciones skip**: skip si ya existe closing para `(club_id, year, month)`; errores por club se loguean y continúan batch.
- **Rebuild**: `tsx scripts/rebuild-finance-period-closings.ts --apply` regenera meses ya cerrados del año eclesiástico activo con `closed_at` = 00:00 del día 1 del mes siguiente (el instante en que el cron debió correr; los cierres anteriores a 2026-12-14 se hicieron en UTC).

### 21. Finance month-end reminder

- **Archivo**: `sacdia-backend/src/finances/finance-reminder.service.ts`
- **Método**: `handleMonthEndReminder()` (lógica en `runMonthEndReminders(year, month)`)
- **Clase**: `FinanceReminderService`
- **Cron**: `0 10 25 * *`, zona `America/Mexico_City` (el mes se toma en esa zona).
- **Propósito**: avisa al tesorero, secretario-tesorero y director de cada sección activa (de un club activo) que **no tiene ningún movimiento activo** en el mes en curso: «Registra tus movimientos del mes». Fuente `finances:reminder` (categoría recordatorios), con push y bandeja vía `NotificationsService.sendToSectionRole`.
- **Datos de la notificación**: `{ type: 'finances_reminder', club_section_id, year, month }`, todos texto.
- **Entidades mutadas**: ninguna propia; la notificación escribe `notification_logs` y `notification_deliveries`. Solo lee `club_sections` y `finances`.
- **Side-effects**: con Redis encola un job BullMQ (`finance-reminder.month-end`, 3 intentos, backoff desde 1 min, `jobId` `finance-reminder-<año>-<mes>` para que un doble disparo sea un solo job); sin Redis corre en línea bajo el lock `cron:finance-month-end-reminder` (TTL 23 h) y sin reintento.
- **Idempotencia**: se omite la sección que ya tiene un `notification_logs` con fuente `finances:reminder` y `target_id` = sección creado desde el día 1 del mes. Reintentos y una segunda corrida no duplican el aviso.
- **Condiciones skip**: la sección ya tiene movimientos activos del mes; ya recibió el aviso este mes; el usuario apagó la categoría de recordatorios (lo aplica `NotificationsService`).

### 7. Activity reminders

- **Archivo**: `sacdia-backend/src/activities/activities-reminder.service.ts`
- **Método**: `handleActivityReminders()`
- **Clase**: `ActivitiesReminderService`
- **Cron**: `*/15 * * * *` UTC (cada 15 minutos).
- **Lock**: Redis `cron:activities-reminder`, TTL 14 min.
- **Propósito**: Envía notificaciones FCM push a la audiencia de la actividad aproximadamente `N` minutos (`activity_reminder_minutes_before`, default 60) antes de que comience. La audiencia depende de `activities.audience`: directiva (`sendToSectionRole`), clases concretas, o todos los miembros de la sección (`sendToClubMembers`).
- **Zona horaria** (sacdia-backend #777): `activity_date` y `activity_time` son la fecha y la hora que escribió el club. Se leen en la zona del campo local (`local_fields.timezone`), con `America/Mexico_City` como respaldo si falta o no es válida, nunca en la del servidor. Por eso la consulta abarca el día UTC anterior y el siguiente, y el filtro final usa los minutos que faltan en hora local (`activity-reminder-time.ts`).
- **Entidades mutadas**: `activities.reminder_sent = true` por actividad notificada.
- **Side-effects**: push FCM vía `NotificationsService` (`sendToSectionRole` / `sendToClubMembers` / envío por clase) con `source: 'activities:reminder'` (ver `docs/canon/runtime-communications.md`).
- **Condiciones skip**:
  - lock no adquirido (otra instancia en curso);
  - sin candidatos dentro de la ventana de recordatorio;
  - actividades con parsing de tiempo inválido se loguean y se omiten.

### 8. Membership requests expiry

- **Archivo**: `sacdia-backend/src/membership-requests/membership-requests-cron.service.ts`
- **Método**: `handleExpiry()`
- **Clase**: `MembershipRequestsCronService`
- **Cron**: `3 * * * *` UTC (cada hora, en el minuto :03).
- **Propósito**: Expira solicitudes de membresía pendientes más antiguas que el timeout definido en `system_config` (default 8 días).
- **Entidades mutadas**: `membership_requests` (status → expired vía service).
- **Side-effects**: lock distribuido `cron:membership-requests-expiry` (TTL 55 min); logs de conteo.
- **Condiciones skip**: lock no adquirido; fallos del servicio se loguean sin throw.

### 9. Cleanup expired sessions/tokens

- **Archivo**: `sacdia-backend/src/common/services/cleanup.service.ts`
- **Método**: `cleanupExpiredRecords()`
- **Clase**: `CleanupService`
- **Cron**: `CronExpression.EVERY_6_HOURS` UTC. **Candado**: `cron-run:cleanup-expired-records` (TTL 10 min).
- **Propósito**: Elimina sesiones y tokens de verificación cuya `expiresAt < now`.
- **Entidades mutadas**: `session`, `verification` (`deleteMany`).
- **Side-effects**: logs de conteo eliminado. **Este job NO desactiva tokens FCM** — esa política vive en `notifications.processor.ts:822-843` durante el envío (ver `docs/canon/runtime-communications.md` §8).
- **Condiciones skip**: no-op si no hay registros vencidos; errores de query se capturan y loguean sin throw.

### 10. Cleanup inactive FCM tokens

- **Archivo**: `sacdia-backend/src/common/services/cleanup.service.ts`
- **Método**: `cleanupInactiveFcmTokens()`
- **Clase**: `CleanupService` (misma clase que el job 9)
- **Cron**: `CronExpression.EVERY_DAY_AT_3AM` UTC. **Candado**: `cron-run:fcm-tokens-cleanup` (TTL 10 min). No confundir con el job 17 (`fcm-tokens-stale-cleanup`), cuyo `@Cron` compartía el nombre `fcm-tokens-cleanup` hasta el renombrado de la rama `feat/admin-run-cron-now` (ver nota del inventario).
- **Propósito**: Purga filas de `user_fcm_tokens` con `active = false` y `modified_at < now() - 90 días`. Complementa la desactivación automática por error permanente FCM (`notifications.processor.ts:822-843`) evitando crecimiento indefinido de la tabla.
- **Entidades mutadas**: `user_fcm_tokens` (`deleteMany`).
- **Side-effects**: logs de inicio (con `cutoff` ISO) + fin (con `count`); `logger.error` con stack trace en caso de fallo, sin throw.
- **Condiciones skip**: no-op si no hay filas inactivas; errores capturados y loggeados.

### 11. Ecclesiastical year cut

- **Archivo**: `sacdia-backend/src/year-cut/year-cut-cron.service.ts`
- **Método**: `handleYearCut()`; también `onModuleInit()` (misma ruta, recuperación al arrancar)
- **Clase**: `YearCutCronService`
- **Servicio de lógica**: `YearCutService.applyCut()` (`src/year-cut/year-cut.service.ts`)
- **Propósito**: Transición anual **por club** al inicio del año eclesiástico vigente:
  1. Selecciona cargos `status=active` cuyo `ecclesiastical_years.end_date` es anterior a `currentYear.start_date`. No usa `ecclesiastical_year_id != vigente` (no cierra futuros). También incluye clubes con una solicitud de investidura `PENDING` de un año ya terminado, aunque no tengan cargos vencidos ni una transición incompleta.
  2. Termina esos cargos → `status=ended`, `active=false`, `end_date` = fin del periodo saliente (conserva un `end_date` anterior más temprano; no reescribe con `currentYear.start_date`). Cierra `class_counselor_assignments` vencidas; no crea autoridad pedagógica nueva.
  3. Activa planes `director_succession_plans` en `scheduled` con `effective_date <= currentYear.start_date` creando CRA director `status=active`. **No** activa filas CRA `designated`.
     - Si no puede activarlo, el plan se **omite**: la sección ya tiene director `active` del año (`DIRECTOR_ALREADY_ACTIVE`), el sucesor no es elegible para `director` en esa sección (regla de Guía Mayor; código de la violación) o es menor sin consentimiento verificado (`MR_CONSENT_NOT_VERIFIED`). El plan queda `scheduled`, se emite `logger.warn` (plan, usuario, código) y la misma transacción incrementa `attempt_count`, fija `last_attempt_at` y `block_code`, y escribe el evento crítico `DIRECTOR_SUCCESSION_SKIPPED` (actor sistema, `result: blocked`, clave por intento). Tras el commit del club se notifica (fire-and-forget, fuente `admin:year_cut_director_plan_skipped`, textos en `notifications.notifications.year_cut.*` de los 4 locales) a `super-admin`/`admin` y a `director-lf`/`assistant-lf` del campo local del club. Un fallo al notificar se loguea y no aborta el corte. El panel muestra la causa y el último intento en el bloque de designación (ver `gestion-clubs.md`).
     - Al activarlo: `status=activated`, `activated_assignment_id`, `activated_at`, `block_code=null`, `attempt_count` +1 y evento crítico `DIRECTOR_SUCCESSION_ACTIVATED`. Tras el commit se notifica al sucesor y, si había director saliente distinto, también a él (`sendToUser`, fuente `system:year_cut_director_plan_activated`, textos `notifications.notifications.year_cut.director_plan_activated_*` y `director_plan_activated_outgoing_*`).
  4. Egresados de tipo: si el resolvedor de siguiente clase indica que el miembro cruza de tipo de club (`crossed_type`), escribe su inscripción anual en la sección destino (`AnnualMembershipService.writeTypeJumpEnrollment`); esos usuarios no se devuelven a `not-enrolled`.
  5. Resuelve estado final: junta AV/CQ y `counselor` (D6) → `member inactive` en GM vía política anual; `member` en **esa** sección. Si ya hay director `active` en el destino, no crea member extra. No crea clases ni `member active`. Esa política no se sustituye por un alta automática.
  6. Antes de recorrer los clubes, toma el candado del año de cada año ya terminado y cierra sus `PENDING` como `CLOSED_YEAR`. Una alta que esperaba ese candado queda incluida. El recorrido del club vuelve a cerrar lo que siga `PENDING`. No toca `INVESTED`, no escribe el texto de falta de requisitos y no copia la solicitud al año siguiente. Si la transición del club ya está `completed`, no reinscribe ni activa cargos.
- **Cron**: `5 6 * * *` UTC (~00:05 CST en horario estándar México).
- **Lock**: Redis `cron:ecclesiastical-year-cut` (TTL ~23 horas) **y** `pg_advisory_xact_lock(club_id, year_id)` dentro de la transacción por club.
- **job_name**: `ecclesiastical-year-cut` (en `cron_run_log`).
- **Entidades mutadas**: `club_role_assignments`; `director_succession_plans` (`scheduled` → `activated`); `class_counselor_assignments`; `club_year_transitions`; `investiture_authorization_people` pendientes de años terminados de ese club.
- **Notifica**: sí, solo de forma condicional (paso 3, `src/year-cut/year-cut.service.ts`): al omitir un plan de sucesión de director, incluido el caso «ya hay director activo», avisa a `super-admin`/`admin` y a `director-lf`/`assistant-lf` del campo local (`notifySkippedDirectorPlans` → `sendToGlobalRole`); al activarlo, avisa al sucesor y al director saliente (`notifyActivatedDirectorPlans` → `sendToUser`). Sin planes omitidos ni activados no envía nada.
- **Side-effects**: `AuthorizationContextService.invalidateUserAuthorizationCache` por usuario afectado (post-commit, try/catch por usuario). El corte **ya no escribe** `authorization_context_versions` (se eliminó `bumpMany`, backend PR #607): la vigencia se resuelve por fecha de negocio y por el TTL del cache `auth:context:v8`; la tabla solo la toca el script de backfill de zonas horarias de campos locales. Fallo de caché/FCM **no** revierte ni duplica el corte. **NO llama** `YearEndService.closeYear`. **NO hace blacklist de JWT**.
- **Idempotencia**: ledger `club_year_transitions` único `(club_id, ecclesiastical_year_id)`. Si `status=completed`, no repite cargos ni `ensureNotEnrolled`, pero sí vuelve a cerrar pendientes de investidura que hayan quedado: el `updateMany` solo coincide con `PENDING`. Reintento con `in_progress`/fallo relee candidatos bajo lock y reutiliza `ensureNotEnrolled`.
- **Retorno**: `{ ended, activated, returnedNotEnrolled, typeGraduatesEnrolled, usersInvalidated, investiturePendingClosed }`. `itemsProcessed` del cron = ended + activated + returnedNotEnrolled + typeGraduatesEnrolled. Ya no existe `gmMembersCreated` ni `ghostsMarked`.
- **Condiciones skip**: lock Redis no adquirido (`trackSkipped`); ningún club candidato y ningún pendiente de investidura de un año terminado (log + return temprano). Si solo hay esos pendientes, el barrido los cierra y no recorre cargos. Una transición `completed` no repite la continuidad anual.
- **Migraciones**: `20260908180000_director_year_slots`, `20260909120000_annual_membership_cycle` (ledger + unique member) y `20260909130000_director_succession_open_unique` aplicadas a Neon development (2026-09-11).

### 12. Investiture achievement intent

- **Archivo**: `sacdia-backend/src/investiture-requests/investiture-achievement-intent.reconciler.ts`
- **Método**: `reconcile()` y `onModuleInit()`
- **Clase**: `InvestitureAchievementIntentReconciler`
- **Cron**: `*/5 * * * *`, zona `UTC`. **Candado**: `cron-run:investiture-achievement-intent` (TTL 4 min; la reconciliación al arrancar también va bajo este candado). **Sin fila en `cron_run_log`**: un solape solo deja aviso en el log. Los errores se capturan y no se propagan.
- **Propósito**: entregar `class.completed` de una investidura ya confirmada si el insert o la cola fallaron. También corre al arrancar. No autoriza de nuevo y no envía correo.
- **Condiciones**: solo filas `INVESTED` con `achievement_intent_key` cuyo evento no está `processed`. El año, la ventana y la asignación pueden estar cerrados.

### 13. Investiture authorization reminders

- **Archivo**: `sacdia-backend/src/investiture-requests/investiture-reminder.cron.ts`
- **Método**: `handle()` (despacha con `InvestitureCommunicationsService.dispatchReminders()` y reintenta con `deliverPending()`)
- **Clase**: `InvestitureReminderCron`
- **Cron**: `*/15 * * * *`, zona `UTC`
- **Notifica**: correo (Pastor y director/asistente del Campo). Está condicionado por `INVESTITURE_EMAIL_ENABLED`; apagado, `deliverPending` omite el correo y solo retoma los avisos de resultado (bandeja y push).
- **Lock**: `cron:investiture-authorization-reminders`, 14 minutos
- **Propósito**: correo de recordatorio cuando en `local_fields.timezone` son las 10:00 y el minuto es menor que 15. Pastor: lunes, miércoles y viernes, un correo por Campo con los distritos de esa persona. Director y asistente del Campo: solo lunes, un correo por rol. La corrida del día se registra por Campo y rol en `investiture_reminder_runs` aunque no haya pendientes; si la de las 10:00 no ocurrió, la primera ejecución disponible del mismo día la reclama una vez, y si ya ocurrió no hay envío tardío para destinatarios nuevos. Un Campo cuyo render falla (por ejemplo `ADMIN_PANEL_URL` vacío) libera su reclamo y no consume el día. Cada entrega de un recordatorio a la cola es un único intento ante el proveedor (`attempts: 1`). Después recupera intenciones pendientes, filas `failed`, claims `sending` con lease vencido y trabajos `queued` cuyo job falta o quedó `failed`. Un job `failed` se reactiva con el mismo id.
- **Condiciones**: el año eclesiástico del Campo tiene que estar activo y el día local dentro de `start_date` y `end_date`. Hace falta al menos un pendiente. Con la ventana cerrada el correo sigue y pide ampliarla. Sin fila de ventana se usa el mismo rango por defecto del primer envío. Esas condiciones se vuelven a leer antes de cada llamada al proveedor, también si el contenido ya está congelado. Si el destinatario, el año o los pendientes ya no corresponden, o si solo queda autorizada una parte del contenido congelado, no se envía y no se cambia el cuerpo ni la clave. Ese cuerpo, su destino y su alcance salen de la misma instantánea con la que se armó el correo. Un intento que sigue permitido y ya fue aceptado por el proveedor no se recompone: durante 24 horas se reintenta el contenido guardado y después queda `uncertain`, sin un segundo envío automático. No escribe en la bandeja del panel. No autoriza ni cierra solicitudes.

### 14. Annual reports auto-generate

- **Archivo**: `sacdia-backend/src/annual-reports/annual-reports-cron.service.ts`
- **Método**: `handleAutoGenerate()`
- **Clase**: `AnnualReportsCronService`
- **Cron**: `30 3 * * *`, zona `UTC` (diario, 03:30).
- **Lock**: Redis `cron:annual-reports-auto-generate`, TTL 23 h.
- **Propósito** congela (pasa a `finalized`, `finalized_by` `null`) los informes anuales de todos los años eclesiásticos que terminaron hace más de `reports.periodic_freeze_grace_days` días (15 por defecto), vía `AnnualReportsService.freezeDueReports()`. Es un catch-up diario idempotente: parte del inicio del año eclesiástico anterior al vigente, usa fechas de `America/Mexico_City`, recorre en serie las **secciones de club que deben un informe** (uno por sección desde 2026-12-07, backend #716: le aplica al menos un mes del año y está activa o tiene informes mensuales en él), omite los ya finalizados y las secciones creadas después del fin del año, y crea el borrador si falta. Antes generaba solo el último año terminado el 1 de enero.
- **Flag**: `reports.annual_auto_generate_enabled` debe ser `true` (la migración `20261112120000_periodic_reports_from_monthly` la deja en `true`, aplicada en `development`, `staging` y `production` el 2026-11-12); sin la fila o con otro valor termina con 0 items. La gracia sale de `reports.periodic_freeze_grace_days` (entero >= 0; si es inválido, 15).
- **Condiciones skip**: lock no adquirido; flag apagado; no hay año eclesiástico vigente o fuera de gracia. Los errores fatales se capturan y se loguean.
- **Notifica**: no.

### 15. Quarterly reports auto-generate

- **Archivo**: `sacdia-backend/src/quarterly-reports/quarterly-reports-cron.service.ts`
- **Método**: `handleAutoGenerate()`
- **Clase**: `QuarterlyReportsCronService`
- **Cron**: `0 3 * * *`, zona `UTC` (diario, 03:00).
- **Lock**: Redis `cron:quarterly-reports-auto-generate`, TTL 23 h.
- **Propósito** congela los informes trimestrales de todos los trimestres que terminaron hace más de `reports.periodic_freeze_grace_days` días (15 por defecto), vía `QuarterlyReportsService.freezeDueReports()`. Catch-up diario idempotente con el mismo alcance que el anual (desde el inicio del año eclesiástico anterior, `America/Mexico_City`, secciones que deben un informe en serie, omite finalizados). Genera y congela un informe por sección, no por club (backend #716, 2026-12-07). Antes generaba el trimestre recién terminado el día 1 de enero, abril, julio y octubre.
- **Refresco de borradores**: además de congelar, `QuarterlyReportsService.refreshOpenDrafts()` recalcula cada noche los borradores abiertos (los `GET` ya no recalculan); el log reporta «drafts refreshed».
- **Flag**: `reports.quarterly_auto_generate_enabled` debe ser `true` (la migración `20261112120000_periodic_reports_from_monthly` la deja en `true`, aplicada en `development`, `staging` y `production` el 2026-11-12).
- **Condiciones skip**: lock no adquirido; flag apagado. Los errores fatales se capturan y se loguean.
- **Notifica**: no.

### 16. Cron alert check

- **Archivo**: `sacdia-backend/src/common/services/cron-alert.service.ts`
- **Método**: `checkAndAlertFailures()`
- **Clase**: `CronAlertService`
- **Cron**: `5,20,35,50 * * * *`, **sin `timeZone`** (zona del proceso). **Candado**: `cron-run:cron-alert-check` (TTL 10 min; un solape solo deja aviso en el log). Sin fila en `cron_run_log` (no se vigila a sí mismo).
- **Propósito**: lee `cron_run_log` de los jobs con corridas en las últimas 24 h y dispara una alerta cuando se cumple alguna condición: `consecutive_failures` (3 o más fallos seguidos), `duration` (una corrida completada de la última hora tardó 5 min o más) o `failure_rate` (más del 50 % de fallos en 24 h). No hay umbrales por job (el mapa de overrides está vacío).
- **Entidades mutadas**: `cron_alerts_log` (ancla de deduplicación: la misma pareja `(job_name, condition)` no vuelve a alertar durante 6 h mientras `resolved_at` sea `NULL`).
- **Notifica**: sí, a todos los usuarios activos con rol global `super-admin`: correo (`EmailService.sendCronAlert`, locale `es`) y aviso en la bandeja/push (`NotificationsService.notifySafe`, fuente `system_alert:cron_failure`). Si no hay super-admin activos, solo loguea un warning.
- **Alcance real**: solo detecta fallos, lentitud y tasa de error de corridas **registradas**. No detecta un job que dejó de correr (sin filas nuevas no hay condición), así que un servicio dormido no genera alertas.

### 17. Stale FCM tokens cleanup

- **Archivo**: `sacdia-backend/src/notifications/fcm-tokens.service.ts`
- **Método**: `cleanupOldTokens()`
- **Clase**: `FcmTokensService`
- **Cron**: `0 3 * * 0`, **sin `timeZone`** (domingos 03:00, zona del proceso). Su `@Cron` se llamaba `fcm-tokens-cleanup`, igual que el del job 10 (con el nombre duplicado, solo uno de los dos se programaba); se renombra a `fcm-tokens-stale-cleanup` en la rama `feat/admin-run-cron-now` (sin hash todavía).
- **Propósito**: `deleteMany` de `user_fcm_tokens` con `last_used` anterior a 90 días (activos o no). Complementa al job 10, que borra los inactivos por `modified_at`.
- **Registro**: envuelve el borrado en `CronRunLogger.track` desde sacdia-backend #755, como los demás jobs: `items_processed` = tokens borrados, fila `failed` si el borrado falla (el `@Cron` captura y loguea el error, sin throw). **Candado**: `cron-run:fcm-tokens-stale-cleanup` (TTL 10 min; si está tomado, deja una fila `skipped`, también en la ejecución programada). Una ejecución manual devuelve `run_id`. El registro de crones ya lo nombra `fcm-tokens-stale-cleanup`.
- **Notifica**: no.

### 18. Dependent profiles purge

- **Archivo**: `sacdia-backend/src/guardianships/dependent-profiles-purge-cron.service.ts`
- **Método**: `handlePurge()` (lógica en `purgeDue()` / `purgeOne()`)
- **Clase**: `DependentProfilesPurgeCronService`
- **Cron**: `20 4 * * *`, zona `UTC`.
- **Lock**: Redis `cron:dependent-profiles-purge`, TTL 23 h.
- **Propósito**: purga los perfiles de dependientes **congelados** cuyo `purge_after` ya venció (90 días tras el congelamiento): anonimiza la fila de `users` (sin correo, `active=false`), borra datos de salud, contactos de emergencia, evidencias de consentimiento y de clases/honores, la bandeja de notificaciones y los tokens de emparejamiento, limpia los dispositivos vinculados (se conservan como auditoría) y marca `dependent_profiles.purged_at`. Tras el commit borra los objetos de R2 con mejor esfuerzo. La fila de `users` y las filas de tutela se conservan como historial legal.
- **Procesamiento**: lotes de 100; cada dependiente va en su propia transacción. Si alguno falla, el job termina en `failed` (para que `cron_run_log` y `cron-alert-check` lo reporten) y los pendientes se reintentan en la siguiente corrida.
- **Fase 4 (backend #654)**: la consulta de purga **nunca** toma una fila con `frozen_reason = 'majority_release'` (ruling R6: un adulto liberado y congelado no se borra solo; solo la propia persona puede pedir su eliminación). Es permanente e independiente de `FAMILY_MAJORITY_RELEASE_ENABLED`; el filtro usa un `OR` explícito (`frozen_reason` nulo o distinto) porque un `not` de Prisma descartaría también las filas con `NULL`. Los congelamientos antiguos (`frozen_reason` nulo) conservan los 90 días.
- **Notifica**: no.

### 19. Pending teen guardian

- **Archivo**: `sacdia-backend/src/guardianships/pending-teen-cron.service.ts`
- **Método**: `handleDaily()` (lógica en `run()`)
- **Clase**: `PendingTeenCronService`
- **Cron**: `40 4 * * *`, zona `UTC`.
- **Lock**: Redis `cron:pending-teen-guardian`, TTL 23 h.
- **Propósito**: pasada diaria sobre los adolescentes autorregistrados sin tutor vinculado:
  1. Inicia el reloj (`supervised_logins.pending_since = now`) de un menor sin fila, en la **primera** evaluación (las cuentas anteriores a la función no se congelan en la primera corrida).
  2. Envía recordatorios al **adolescente** (push + bandeja, nunca correo; fuente `family:teen_reminder`) a los días 7, 30 y 83 del reloj. Tras una caída solo se manda el último recordatorio vencido, una vez.
  3. Al día 90 congela la cuenta: marca el perfil dependiente como congelado (`purge_after = now + 90 días`), deshabilita el login supervisado (`unlinked_purged`) y borra las sesiones. Un vínculo pendiente cuenta como vinculado y detiene el reloj. El borrado duro lo hace el job 18.
- **Procesamiento**: lotes de 100. Si alguno falla, el job termina en `failed` y se reintenta en la siguiente corrida. No toca a quien alcanzó la mayoría de edad.
- **Notifica**: sí (push + bandeja al adolescente).

### 20. Family age transitions

- **Archivo**: `sacdia-backend/src/guardianships/family-age-transitions-cron.service.ts`
- **Método**: `handleDaily()` (lógica en `run()`)
- **Clase**: `FamilyAgeTransitionsCronService`
- **Cron**: `0 14 * * *`, zona `UTC`.
- **Lock**: Redis `cron:family-age-transitions`, TTL 23 h.
- **Propósito**: pasada diaria sobre los hitos de edad de los dependientes de perfiles familiares:
  1. **Aviso del cumpleaños 13**: a un dependiente activo, sin cuenta (o con login deshabilitado), no congelado ni purgado y con `teen_login_nudged_at IS NULL`, cuya edad en la política de su país está entre `minSelfLoginAge` y la mayoría de edad, cada tutor verificado no custodio recibe un push + bandeja («ya puede tener su propio login», nunca correo; fuente `family:age_nudge`, silenciable por el tutor). La marca se reclama primero con compare-and-set, así que dos instancias o un reintento no duplican el aviso. Solo corre con `FAMILY_TEEN_LOGIN_ENABLED` encendido; apagado no envía ni marca nada.
  2. **Barrido de dispositivos**: revoca los dispositivos vinculados cuyo menor alcanzó la mayoría de edad (`majority`) y los que pasaron el tope absoluto de 180 días (`expired`), vía `LinkedDevicesService`, que avisa a los tutores restantes una sola vez. No depende del flag (un kill switch no debe detener el mantenimiento).
- **Procesamiento**: lotes de 100. Si alguno falla, el job termina en `failed`; el aviso fallido devuelve su claim y la revocación se reintenta en el barrido siguiente.
- **Notifica**: sí (push + bandeja a tutores; avisos de revocación a tutores).

### 22. Family majority release

> [!NOTE]
> Fase 4 de perfiles familiares (backend #654, app #257, admin #305), integrada en `development`.

- **Archivo**: `sacdia-backend/src/guardianships/family-majority-release-cron.service.ts`
- **Método**: `handleDaily()` (lógica en `run(now, { dryRun, onlyDependentId })`)
- **Clase**: `FamilyMajorityReleaseCronService`
- **Cron**: `30 9 * * *`, zona `UTC`.
- **Lock**: Redis `cron:family-majority-release`, TTL 23 h (`DistributedLockService`); la corrida se registra con `CronRunLogger.track`.
- **Flags**: `FAMILY_MAJORITY_RELEASE_ENABLED` (apagada: registra la corrida como omitida, `flag_disabled`, y no hace nada) y `FAMILY_MAJORITY_RELEASE_DRY_RUN` (calcula y deja en el log un resumen, sin escribir ni enviar nada). Son variables de entorno, no `system_config`.
- **Propósito**: cinco pasos idempotentes, cada uno reclamado con compare-and-set:
  0. **Invariante**: inserta la fila de `dependent_profiles` que falte para todo dependiente de una tutoría o de un acceso supervisado (el mismo SQL de la migración `20261113140000`).
  1. **Aviso (30 días antes)**: a la persona (si tiene cuenta), a los tutores verificados y, solo si el menor está únicamente bajo custodia del club, a los directores. Marca `majority_notice_sent_at`; si todos los envíos fallan, devuelve el claim.
  2. **Liberación** (mayoría de edad según el país y su zona horaria; el 29 de febrero llega el 1 de marzo en años no bisiestos): una transacción por persona, bajo el candado del dependiente, revalida la edad, fija `released_at`, `release_deadline_at = ahora + 30 días` y `release_source` (`cron`, o `catchup` si la mayoría de edad fue hace más de un día o es el relleno de un adulto encontrado tarde), revoca **todas** las tutorías (`revoked_reason = 'released'`, incluidas custodia y pendientes; nadie es promovido), revoca los códigos de vinculación abiertos (nunca `adult_claim`), los dispositivos vinculados (`majority`) y reinicia el reloj de tutor pendiente; audita `family.majority.released` (o `family.majority.backfill_released`). Tras el commit sube el epoch de acting-for y avisa a la persona («ya eres independiente»), o, si no tiene cuenta, a sus ex tutores y a los directores de custodia con el aviso de entrega del código.
  3. **Recordatorios** al faltar 7 y 1 día del plazo (nivel 1 a partir de 23 días desde la liberación, nivel 2 a partir de 29; ruling R2). Una persona sin cuenta lo recibe vía sus ex tutores y directores.
  4. **Congelamiento** si pasó el plazo sin completar: `frozen_at` y `frozen_reason = 'majority_release'`, **nunca** `purge_after` (ruling R6); no toca las sesiones (la persona entra a aceptar, añadir correo, exportar o eliminar) ni revoca los códigos `adult_claim`; audita `family.majority.frozen`; avisa **solo a la persona** (ruling R3).
- **Procesamiento**: lotes de 100 por cursor; cuenta `noticed`, `released`, `reminded`, `frozen`, `skippedNoRecipient`, `skippedNoBirthday` y `failed`. Un fallo de envío nunca impide la liberación. Si `failed > 0` la corrida se marca `failed` (alerta de `cron-alert-check`) y mañana se reintenta; cada paso devolvió su claim. Se omiten los usuarios inactivos o sin fecha de nacimiento.
- **Notifica**: sí. Orígenes `family:majority:*`, obligatorios (no silenciables), y correo cuando hay dirección (`EMAIL_ENABLED=false` lo omite sin fallar).
- **Dry run**: `scripts/family-profiles/majority-release-dry-run.ts` arranca el contexto de Nest y corre el job con `dryRun` (cuenta por paso y por país, solo UUID; `--only <uuid>`, `--list`; se niega con `NODE_ENV=production` sin `--allow-production`). Ver DEPLOYMENT-GUIDE §0.6 para el flujo de la bandeja; se ejecuta con `pnpm family:majority-release-dry-run` (`ts-node`, no `tsx`).
- **Panel**: aparece en `/dashboard/system/jobs` con la etiqueta «Liberación por mayoría de edad»; se puede ejecutar ahora (con la confirmación habitual). **No es una simulación**: si la bandera está encendida y no hay dry run, libera y avisa de verdad.

### 23. Insurance deadline reminder

- **Archivo**: `sacdia-backend/src/insurance/insurance-deadline-reminder.service.ts`
- **Método**: `handleDeadlineReminders()` (lógica en `runDeadlineReminders(at)`)
- **Clase**: `InsuranceDeadlineReminderService`
- **Cron**: `0 * * * *`, UTC. Cada ciclo activo del año vigente (con producto activo; el primero por id de cada Campo Local y tipo de club, como el resumen de la sección) se evalúa a las 10:00 en su `timezone` (Ciudad de México si no es válida).
- **Propósito**: avisos de la fecha límite de compra de seguros a 30 y 7 días, el día del plazo y el día siguiente; ver [gestion-seguros.md](gestion-seguros.md#avisos-de-plazo).
- **Entidades mutadas**: ninguna propia; las notificaciones escriben `notification_logs` y `notification_deliveries`.
- **Side-effects**: con Redis encola un job BullMQ (`insurance-deadline-reminder.hourly`, 3 intentos, backoff desde 1 min, `jobId` `insurance-deadline-reminder-<hora UTC>`). El job lleva el instante del disparo, así que un reintento evalúa la misma hora. Sin Redis corre en línea bajo el lock `cron:insurance-deadline-reminder` (TTL 55 min) y sin reintento.
- **Idempotencia**: se omite la sección (o persona del Campo Local) que ya tiene un `notification_logs` de la misma fuente desde 40 días antes del plazo.
- **Condiciones skip**: no son las 10:00 locales del ciclo o no toca ningún momento; la sección no tiene miembros sin seguro; ya recibió ese aviso; el usuario apagó la categoría de recordatorios.
- **Ejecutar ahora** fuera de las 10:00 locales no envía nada.

### 24. Ecclesiastical year close

- **Archivo**: `sacdia-backend/src/year-end/year-end-cron.service.ts`
- **Cron**: `0 0 * * *`, zona `America/Mexico_City`; además corre en `onModuleInit` (no bloqueante) para recuperar un cierre perdido.
- **Lock**: Redis `cron:ecclesiastical-year-close`, TTL 23 h. `job_name = ecclesiastical-year-close` en `cron_run_log`; en el registro de «Ejecutar ahora».
- **Propósito**: avisos previos (30 y 7 días antes de E), cierre de todo año con `end_date < hoy` sin cierre `completed`, reintento 30 días de lo que falló y, si cerró algún año, `YearCutService.applyCut(now)`. Pasos, orden y qué cierra cada uno: [cierre-anual.md](cierre-anual.md).
- **Entidades mutadas**: `year_end_closures` y, por paso, informes mensuales, trimestrales y anuales, evaluaciones de Miembro del mes, cierres financieros, inscripciones, carpetas, solicitudes, validaciones de clase, seguros, planes de sucesión y el año eclesiástico.
- **Idempotencia**: cada paso guarda su estado en `year_end_closures.steps` y se retoma desde el primer paso sin completar; 3 intentos por paso y corrida; el paso `commit` es una sola transacción.
- **Notifica**: sí, una sola vez por aviso (`audit_logs.event_key = year_end:{id}:notice:{key}`): avisos previos a roles de campo local y `missing_next_year` al `super-admin`; al cerrar, `closing_delivered`, comprobantes de seguro cancelados, sucesiones canceladas y `closed_summary`.
- **Condiciones skip**: lock no adquirido; ningún año vencido.
- **Interacción**: `year-cut` (06:05 UTC) espera mientras haya un cierre vencido pendiente (`year_end_closing_pending`).


### 25. Audit logs retention

- **Archivo**: `sacdia-backend/src/audit-logs/audit-retention/audit-retention-cron.service.ts` (lógica en `audit-retention.service.ts`)
- **Método**: `handleRetention()`
- **Clase**: `AuditRetentionCronService`
- **Cron**: `30 3 * * *`, zona `America/Mexico_City`.
- **Lock**: Redis `cron:audit-logs-retention`, TTL 23 h. Con Redis encola `audit-logs.retention` en `background-jobs` (5 intentos, backoff exponencial); sin Redis corre en línea.
- **Propósito**: archiva en R2 (NDJSON con gzip) y luego borra los eventos de `audit_logs` sin `event_key` más viejos que `AUDIT_RETENTION_MONTHS` (24 por defecto). Los eventos con `event_key` no se borran nunca. Apagado salvo `AUDIT_RETENTION_ENABLED=true`. Detalle, variables y candado de la base en `audit-log.md`, sección «Retención» (sacdia-backend #758).
- **Registro**: `cron_run_log` con `items_processed` = filas borradas; un evento de auditoría por corrida que archiva algo o falla.
- **Notifica**: no.
## Política común canonizada

1. **Timezone**: los jobs operan en UTC, con estas excepciones en `America/Mexico_City`: `monthly-reports-reminders`, `finance-month-end-reminder`, `member-of-month-auto-evaluate`, `finance-period-closing` y `ecclesiastical-year-close`; y y `cron-alert-check` y `fcm-tokens-stale-cleanup` (sin `timeZone`, usan la zona del proceso). La conversión a hora local de lo que se muestra es responsabilidad del cliente; el job 13 convierte por Campo con `local_fields.timezone`.
2. **Idempotencia**: cada job debe ser seguro de re-ejecutar. Los mecanismos son lock distribuido en Redis (jobs 1, 2, 7, 8, 11, 13, 14, 15, 18, 19, 20), lock por año dentro del recálculo (job 3), candado de corrida compartido `cron-run:<job>` (jobs 4, 5, 9, 10, 12, 16, 17), verificación de estado previo (jobs 4, 5, 6, 12, 16), `deleteMany` con condición temporal (jobs 9, 10, 17) y ledger `club_year_transitions` + lock de transacción por club (job 11).
3. **Fire-and-forget**: fallos dentro de un job no deben propagarse fuera del job. Los errores se loguean con contexto suficiente para diagnóstico posterior. Los jobs 18, 19 y 20 marcan la corrida como `failed` si algún elemento falla, para que `cron_run_log` y `cron-alert-check` lo reporten, y reintentan en la siguiente corrida.
4. **Batching**: jobs con alcance masivo (jobs 1, 5, 6, 18, 19, 20) procesan en lotes con timeout propio o tamaño fijo. El batch siguiente se recupera en la próxima ejecución programada.
5. **Logging estructurado**: los jobs críticos (jobs 1, 2, 3, 4, 8) emiten logs con métricas contables (procesados, omitidos, fallidos). 22 de los 24 jobs persisten además cada corrida en `cron_run_log` (ver «Observabilidad admin»).

## Feature flags / system_config

| Job | Flag o config | Default |
|-----|---------------|---------|
| 1. monthly-reports-auto-generate | `reports.auto_generate_enabled` | `false` |
| 1. monthly-reports-auto-generate | `reports.auto_generate_day` (1–28) | `5` |
| 2. monthly-reports-reminders | `reports.reminders_enabled` | activo salvo valor `false` |
| 3. rankings-recalculate | `ranking.recalculation_enabled` (kill-switch) | activo salvo valor `false` |
| 7. activities-reminder | `activity_reminder_minutes_before` | `60` |
| 8. membership-requests-expiry | `membership.pending_timeout_days` | `8` |
| 13. investiture-authorization-reminders | variable de entorno `INVESTITURE_EMAIL_ENABLED` | ver `investitureEmailEnabled()` |
| 14. annual-reports-auto-generate | `reports.annual_auto_generate_enabled` | `true` tras la migración `20261112120000` (aplicada en `development`, `staging` y `production` el 2026-11-12; sin fila = apagado) |
| 14. annual-reports-auto-generate | `reports.periodic_freeze_grace_days` | `15` |
| 15. quarterly-reports-auto-generate | `reports.quarterly_auto_generate_enabled` | `true` tras la migración `20261112120000` (aplicada en `development`, `staging` y `production` el 2026-11-12; sin fila = apagado) |
| 15. quarterly-reports-auto-generate | `reports.periodic_freeze_grace_days` | `15` (la misma clave que el job 14) |
| 20. family-age-transitions | flag de familia `FAMILY_TEEN_LOGIN_ENABLED` (solo el aviso del cumpleaños 13; el barrido de dispositivos no depende de él) | ver `FamilyFeatureFlagsService` |
| 22. family-majority-release | variables de entorno `FAMILY_MAJORITY_RELEASE_ENABLED` (todo el job) y `FAMILY_MAJORITY_RELEASE_DRY_RUN` (solo calcula y registra); se leen al arrancar, así que cambiarlas exige reiniciar. No viven en `system_config` | ambas `false` |
| 24. ecclesiastical-year-close | ninguna: no hay flag; el job cierra todo año vencido | siempre activo |

El resto de jobs no tiene feature flag; están siempre activos una vez `ScheduleModule` arranca.

## Requisitos funcionales

1. Ningún job puede ejecutarse concurrentemente consigo mismo en múltiples instancias sin coordinar vía lock.
2. Los jobs deben respetar el timezone UTC consistentemente — tanto en la expresión cron como en la lógica interna que compara fechas.
3. Los jobs que mutan datos críticos (monthly-reports, rankings, finance-period, member-of-month, year-cut, purga de dependientes) deben ser idempotentes ante re-ejecución.
4. Los jobs que emiten avisos (los 9 marcados «Sí» en la columna «Notifica» del inventario, uno de ellos condicional) deben respetar las preferencias opt-out del usuario cuando la categoría lo permita (ver `docs/canon/runtime-communications.md` §7).
5. Los jobs gobernados por feature flag deben leer el flag en cada ejecución, no en el arranque del módulo.

## Relación con canon

- `docs/canon/runtime-sacdia.md` — topología general del runtime;
- `docs/canon/runtime-rankings.md` — política del cron de rankings (job 3);
- `docs/canon/runtime-communications.md` — política de emisión FCM (jobs 2, 5, 7, 16, 19 y 20);
- `docs/features/monthly-reports.md`, `docs/features/member-of-month.md`, `docs/features/annual-folders-scoring.md` — detalle funcional por dominio.

## Gaps y pendientes

- **Alerting sin cobertura de «job que no corrió»**: `cron-alert-check` (job 16) avisa de fallos, lentitud y tasa de error de corridas registradas, pero no detecta un job que dejó de ejecutarse (por ejemplo, con el servicio dormido). Dos jobs no registran corrida y quedan fuera de la vigilancia: `cron-alert-check` e `investiture-achievement-intent`.
- **`reports.auto_generate_enabled` default false**: la generación automática de reportes mensuales está en dark launch; en producción requiere activación manual por ambiente. `reports.annual_auto_generate_enabled` y `reports.quarterly_auto_generate_enabled` las pone en `true` la migración `20261112120000_periodic_reports_from_monthly` (aplicada en `development`, `staging` y `production` el 2026-11-12).
- **Dos limpiezas de tokens FCM que se solapan en intención** (jobs 10 y 17: inactivos por `modified_at` frente a sin uso por `last_used`). Pendiente decidir si se unifican. El nombre de `@Cron` duplicado `fcm-tokens-cleanup` (con el que solo uno de los dos se programaba) se corrigió en la rama `feat/admin-run-cron-now`, que renombra el del job 17 a `fcm-tokens-stale-cleanup` (sin hash todavía).
- **Zona del proceso en dos jobs**: `cron-alert-check` y `fcm-tokens-stale-cleanup` no declaran `timeZone`; si el proceso no corre en UTC, su hora efectiva cambia.

## Observabilidad admin

**Estado**: IMPLEMENTADO 2026-04-22.

El admin tiene dos superficies complementarias de observabilidad: BullMQ (colas) y cron_run_log (ejecuciones de `@Cron`).

### Colas BullMQ (lector transitorio)

- Endpoint: `GET /api/v1/admin/analytics/jobs-overview` (guards `JwtAuthGuard` + `GlobalRolesGuard` + `@GlobalRoles('admin', 'super_admin')`).
- Servicio: `sacdia-backend/src/analytics/jobs-overview.service.ts` con `@InjectQueue` de las 6 colas vigentes, en este orden: `notifications`, `emails`, `achievements`, `background-jobs`, `master-honors` y `certificate-import-ocr` (las dos últimas entran con sacdia-backend #755).
- Módulo: `AnalyticsModule` registra las 6 colas condicionalmente via `isRedisConfigured()` (patrón convencional del proyecto); si Redis no está configurado, el endpoint responde `503 ServiceUnavailableException` en lugar de crashear al boot.
- Response:
  ```
  { queues: [{ name, waiting, active, completed, failed, delayed, paused }], recent_failed: [{ job_id, queue, name, failed_reason, attempts, timestamp }] }
  ```
  `recent_failed` junta hasta 20 fallos por cola (`getFailed(0, 19)`), del más reciente al más antiguo, con tope global de 50 (antes 20), y `failed_reason` va saneado (sin rutas ni trazas). El panel ya no muestra la cifra `completed` de cada cola: es lo que Redis conserva según las opciones de cada job, no un total diario (sacdia-admin #368).
  BullMQ 6: `paused` en overview queda 0. Jobs de cola pausada viven en `waiting`. Health `GET .../queues/:queueName/health` sigue con `paused` booleano vía `queue.isPaused()`.
- Es lector puro del estado transitorio de BullMQ (no persiste, no muta).

### Cron runs (persistencia histórica)

- Tabla: `cron_run_log` (`sacdia-backend/prisma/schema.prisma`). Migración manual: `prisma/migrations/20260422000000_add_cron_run_log/migration.sql`.
- Helper reusable: `CronRunLogger` en `sacdia-backend/src/common/services/cron-run-logger.service.ts` con métodos `track(jobName, fn, meta?)` y `trackSkipped(jobName, reason?)`. Exportado desde `CommonModule` (global).
- Instrumentación: 23 de los 25 `@Cron` envuelven su lógica en `cronLogger.track(...)` retornando `{ itemsProcessed: number }` donde aplique (en los jobs 1, 3, 6, 21, 23 y 25 la llamada ocurre en el worker de BullMQ cuando hay Redis). No registran corrida `cron-alert-check` e `investiture-achievement-intent`. `fcm-tokens-stale-cleanup` la registra desde sacdia-backend #755 (`items_processed` = tokens borrados).
- Naming canónico de jobs (columna `job_name`):
  - `monthly-reports-auto-generate`
  - `monthly-reports-reminders`
  - `rankings-recalculate`
  - `data-export-cleanup`
  - `member-of-month-auto-evaluate`
  - `finance-period-closing`
  - `activities-reminder`
  - `membership-requests-expiry`
  - `cleanup-expired-records`
  - `fcm-tokens-cleanup`
  - `ecclesiastical-year-cut`
  - `ecclesiastical-year-close`
  - `investiture-authorization-reminders`
  - `annual-reports-auto-generate`
  - `quarterly-reports-auto-generate`
  - `dependent-profiles-purge`
  - `pending-teen-guardian`
  - `family-age-transitions`
  - `family-majority-release`
  - `fcm-tokens-stale-cleanup`
  - `audit-logs-retention`
  - (sin corrida registrada: `cron-alert-check`, `investiture-achievement-intent`; solo existen como nombre del registro de crones)
- Status valores: `running | completed | failed | skipped` (CHECK constraint en SQL).
- Endpoint: `GET /api/v1/admin/analytics/cron-runs` — retorna `{ recent[], stats[] }`. `recent` es última ejecución por job vía `DISTINCT ON (job_name)`. `stats` agrega `avg_duration_ms_30d`, `failure_rate_7d`, `last_success`, `last_failure`, `total_runs_7d`, `failures_7d` y `consecutive_failures` por job. `consecutive_failures` cuenta las corridas `failed` más nuevas que la última `completed` del job (30 días si nunca completó); `skipped` y `running` ni cuentan ni cortan la racha, y no tiene tope (el chequeo de `cron-alert-check` mira solo las últimas 8 corridas). Ambos campos llegan con sacdia-backend #755.
- Cada elemento de `recent[]` incluye `trigger` (`'manual' | 'scheduled'`) y `triggered_by` (`user_id` del super-admin de una ejecución manual, o `null`). Mergeado en `development` el 2026-10-21 (PR #535 de sacdia-backend; rama `feat/admin-run-cron-now`, ver «Ejecutar ahora»).
- Sin dependencia de Redis — siempre disponible.

### Página admin

**Sistema V2 «Lo que falla primero»** (sacdia-admin #368, sobre sacdia-backend #755). `/dashboard/system/jobs`, Server Component `revalidate=0` que pide en paralelo (`Promise.allSettled`) seis bloques: `jobs-overview`, `cron-runs`, `GET /admin/cron-jobs`, `GET /admin/cron-alerts?unresolved=true`, `GET /health/details` y `cron-runs/history`. Cada bloque tiene su propio estado de error; si uno falla, los demás se muestran.

- **Cabecera**: una frase de hallazgo («2 tareas fallan, 3 trabajos fallidos en colas y 1 aviso abierto») y la hora de la última actualización.
- **Necesita atención**, en este orden: tareas cuya última corrida falló (con la racha de `consecutive_failures` y la próxima corrida), avisos abiertos de `cron_alerts_log` agrupados por tarea y condición (tardó de más, fallos seguidos, más de la mitad de las corridas del último día fallidas), con el conteo y la fecha del más antiguo, porque `cron-alert-check` vuelve a avisar cada 6 h mientras la condición siga, y trabajos fallidos de las 6 colas agrupados por cola y motivo (los motivos que solo cambian en números cuentan como uno y se muestran recortados; la hoja trae el texto completo). Sin nada pendiente, una frase que lo dice y cuándo corrió la última revisión.
- **Tareas programadas**: las 25 del catálogo agrupadas por frecuencia (varias veces al día, diarias, semanales, mensuales, anuales), con el horario en palabras en hora de Ciudad de México, la última y la próxima corrida y los fallos de 7 días. Chips: Todas · Con fallos · Envían avisos · Borran datos. Si el catálogo no responde, se listan sin horario.
- **Columna lateral**: las 6 colas (en espera, en curso, fallidos, programados) y los servicios de `/health/details` en palabras (base de datos, caché, notificaciones push, Sentry), sin texto de error crudo. El panel ya no muestra la cifra `completed` de cada cola (D9).
- **Historial** al final: 10 corridas por página, filtros de tarea y estado en la URL. La ruta vieja `/dashboard/system/jobs/history` redirige aquí conservando los filtros.
- **Hojas laterales**: tarea (descripción, horario, últimas 8 corridas), trabajo fallido, grupo de trabajos y corrida (metadatos y error completo).
- **Tareas sin registro**: `cron-alert-check` e `investiture-achievement-intent` no escriben `cron_run_log`; la tabla y su hoja dicen «No registra corridas» en lugar de mostrarlas como tareas que nunca corrieron.
- **Acciones** (solo `super-admin`, capacidades `run`, `retry` y `resolve_alert` de `admin-system-jobs`): reintentar un trabajo fallido, ejecutar una tarea y marcar avisos como atendidos (en un grupo, «Marcar los N como atendidos» resuelve cada aviso con `POST /admin/cron-alerts/:id/resolve`, uno tras otro, y se detiene en el primer error). Ejecutar pide confirmación con `AlertDialog`: «Ejecutar y avisar» en las tareas que envían avisos, «Ejecutar y borrar» en rojo para `dependent-profiles-purge`, `data-export-cleanup` y `audit-logs-retention`, y un texto propio para la evaluación de miembro del mes. `admin` y `assistant-admin` ven todo sin esos botones.
- **Textos**: etiquetas en español de las 25 tareas y de los trabajos de cada cola, en los 4 idiomas del panel.

### Ejecutar ahora (jobs bajo demanda)

**Estado**: IMPLEMENTADO en las ramas `feat/admin-run-cron-now` de sacdia-backend (commits `2bacda55` y `bb57a925`) y sacdia-admin (commits `34d9e4e`, `ac40318`, `1c21151` y `5026a0a`), **mergeadas en `development` el 2026-10-21** (PR #535 de sacdia-backend y PR #247 de sacdia-admin). Contrato y errores completos en `docs/api/ENDPOINTS-LIVE-REFERENCE.md`, «Jobs programados bajo demanda».

- **Para qué.** Con el servicio de `development` dormido los crones no corren (ver «Infraestructura»). Un super-admin puede ejecutar un job a mano; es la forma de correrlos en desarrollo.
- **API**: `GET /api/v1/admin/cron-jobs` (`admin`, `assistant-admin` y `super-admin`; los 24 jobs de la allowlist con su cron de 5 campos, zona horaria, si son ejecutables y `next_run_at`, la próxima ejecución del scheduler en ISO 8601 UTC, `null` si no está programado) y, solo `super-admin` y 10 por minuto, `POST /api/v1/admin/cron-jobs/:jobName/run` (200; espera al job; 404 `CRON_JOB_NOT_FOUND` si no está en la lista). Ejecuta el mismo método que el scheduler, con el **mismo candado** (`cron-run:<job>` en los jobs de «Candado de corrida compartido»; `cron:<job>` en los que tienen candado propio) y la **misma fila** de `cron_run_log`, marcada `metadata.trigger = 'manual'` y `metadata.triggered_by`. Si el job ya corre (por el scheduler u otra ejecución manual), responde `skipped` y deja una fila `skipped`. Los jobs respaldados por BullMQ (`monthly-reports-auto-generate`, `rankings-recalculate`, `finance-period-closing`, `finance-month-end-reminder`, `insurance-deadline-reminder`) devuelven `enqueued: true` cuando hay Redis y terminan en el worker. Audita `admin.cron_job.run`.
- **Allowlist.** Los 24 `@Cron` del código, uno por uno (`src/admin/cron-jobs/cron-job.registry.ts`); un spec escanea las fuentes y falla si aparece o desaparece un `@Cron` sin entrada, así que añadir un job obliga a decidir si se expone. El inventario de arriba lista los mismos 24 jobs que la allowlist (antes listaba 12). `fcm-tokens-stale-cleanup` es el `cleanupOldTokens` de `FcmTokensService` (job 17), que compartía nombre de scheduler con `cleanup.service.ts` hasta el renombrado de la rama, y registra corrida desde sacdia-backend #755.
- **Pantalla**: Sistema V2 (sacdia-admin #368). En RBAC, `admin-system-jobs` tiene las capacidades `run` (ejecutar ahora), `retry` (reintentar un trabajo fallido de una cola) y `resolve_alert` (marcar un aviso de tarea como atendido), las tres con `system.jobs.run` (solo `super-admin`, igual que el backend). `admin` y `assistant-admin` leen todo en Sistema (colas, tareas con horario y próxima ejecución, avisos, salud de servicios e historial), pero no reintentan, ejecutan ni resuelven.
- **Panel**: en `/dashboard/system/jobs`, «Ejecutar ahora» en la hoja de cada tarea con un `AlertDialog` de confirmación, visible solo para un super-admin y en los 24 jobs del catálogo (todos son ejecutables, `runnable: true`). Muestra la insignia «Manual» y, si `enqueued` es `true`, el aviso «En cola». Si la petición se corta (408, 502 o 504) avisa que la ejecución sigue en el servidor y refresca el historial.
- **Cuidado: no es una simulación.** Corre la lógica real sobre los datos reales de la base. Los jobs que notifican a personas pueden enviar avisos reales; son los 10 marcados «Sí» en la columna «Notifica» del inventario: `monthly-reports-reminders`, `member-of-month-auto-evaluate`, `activities-reminder`, `investiture-authorization-reminders`, `cron-alert-check`, `pending-teen-guardian`, `family-age-transitions` y, solo si omite un plan de directiva, `ecclesiastical-year-cut`, y `ecclesiastical-year-close` (puede enviar los avisos de cierre; forzarlo cierra todo año vencido de verdad). Los más sensibles son `activities-reminder` (push a las secciones con actividades próximas) y `cron-alert-check` (correo y aviso a los super-admin). Antes de ejecutar un job que notifica, confirma que los destinatarios sean de prueba (lista completa en el contrato).
- **Jobs largos y tiempo de espera HTTP.** La petición dura lo que dure el job. El backend responde 408 a los 30 s por defecto (`REQUEST_TIMEOUT_MS`) y Render puede cortar antes (502/504), pero el trabajo **no se cancela**: sigue en el servidor, mantiene el candado hasta terminar y escribe su fila de `cron_run_log`. Ante un corte no reintentes: revisa el historial.

### Alerting Sentry

**Estado**: IMPLEMENTADO 2026-04-22.

Sentry `@sentry/node` ya estaba instalado e inicializado en `main.ts`. Integración agregada en 4 puntos guardados por `SENTRY_DSN` env var:
- `common/services/cron-run-logger.service.ts` — `track()` catch block: `Sentry.captureException(err, { tags: { job_name, cron: true }, extra: { duration_ms, metadata, run_id } })` antes del re-throw.
- 3 BullMQ processors (`notifications`, `achievements`, `data-export`) — `worker.on('failed', ...)` ahora emite `Sentry.captureException` con tags `{ bullmq, queue, job_name }` + extra `{ job_id, attempts, failed_reason }`.

Threshold alerting (failure_rate > umbral) se configura en la UI de Sentry via issue grouping rules — no requiere polling backend.

### Replay/retry BullMQ

**Estado**: IMPLEMENTADO 2026-04-22.

- Endpoint: `POST /api/v1/admin/analytics/jobs/:queue/:jobId/retry` (`@GlobalRoles('super_admin')` — más restrictivo que lectura). Acepta las 6 colas de `jobs-overview`.
- Servicio: `jobs-overview.service.ts` método `retryFailedJob(queueName, jobId)`:
  - `NotFoundException` si cola o job no existen.
  - `ConflictException` (409) si job está `active`.
  - `BadRequestException` (400) si job no está `failed`.
  - Llama `job.retry()` de BullMQ 5.x.
- UI: «Reintentar» en la hoja del trabajo fallido de Sistema (solo `super-admin`, capacidad `retry`), con `toast` de resultado y refresco de la página.

### Búsqueda/filtrado histórico cron runs

**Estado**: IMPLEMENTADO 2026-04-22.

- Endpoint: `GET /api/v1/admin/analytics/cron-runs/history?job_name&status&since&until&page&limit` (`@GlobalRoles('admin', 'super_admin')`).
- Servicio: `cron-runs.service.ts` método `getHistory(params)` con query Prisma paginada (`skip`/`take` + `orderBy started_at desc`), filtros dinámicos por job_name, status y rango de fechas.
- Response: `{ total, page, limit, items: CronHistoryItem[] }`. Max limit 100.
- Página admin: bloque «Historial» de `/dashboard/system/jobs` (sacdia-admin #368), 10 por página, filtros en la URL y hoja de detalle con metadatos y error completo; `/dashboard/system/jobs/history` redirige ahí.

## Prioridad y siguiente acción

- **Prioridad**: Baja — pipeline operativo estable. Observabilidad BullMQ + cron_run_log + Sentry + retry + history cerradas.
- **Siguiente acción**: auditar permisos reutilizados sin dominio propio (3 alta prioridad identificadas: scoring-categories, requests, certifications). Análogo al caso MoM — requiere confirmación humana para decisiones pendientes.
