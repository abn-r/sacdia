# Informes trimestrales y anuales de club

**Estado**: IMPLEMENTADO PARCIAL
**Verificado contra código**: 2026-12-14 (`development`; rediseño de backend #653, admin #304 y app #256; la migración `20261112120000_periodic_reports_from_monthly` está aplicada en `development`, `staging` y `production` el 2026-11-12). Desde 2026-12-07 los informes son **uno por sección de club** (backend #716 y admin #335, mergeados). Los trimestres son **del año eclesiástico** y los informes se congelan al cierre del año (sacdia-backend #733, sacdia-admin #349 y sacdia-app #332). Diseño: [informes-periodicos-por-seccion.md](../plans/informes-periodicos-por-seccion.md). La migración `20261207120000_periodic_reports_per_section` está aplicada en las tres ramas de Neon (2026-12-08).
**Dominio relacionado**: [monthly-reports.md](monthly-reports.md)

## Descripcion de dominio

Además del informe mensual por inscripción, el backend genera dos informes por **sección de club** (no por club): uno trimestral (año eclesiástico + trimestre, con T1 desde el `start_date` del año) y uno anual (año eclesiástico). Un club con tres secciones tiene tres informes trimestrales por trimestre y tres anuales por año eclesiástico; cada sección ve sus propias finanzas, directiva, reuniones y blanco de almas. Nadie captura datos en ellos. Conservan su estructura, pero las cifras que antes se escribían a mano se calculan a partir de los informes mensuales de la sección con estado `submitted` dentro del periodo (`monthly_report_manual_data`), junto con el resto de los datos calculados (`computed_data`). El estado es `draft` (en curso) o `finalized` (cerrado y congelado) y el PDF se genera al descargar.

## Que existe (verificado contra codigo)

> Esta sección describe el comportamiento vigente en `development` (backend #653 y #716, app #256; admin #304 y #335).

### Origen de los datos

Cada informe calcula todas sus cifras sobre **una sola sección** (`PeriodicReportDataService.compute` recibe `[club_section_id]`; las mismas fuentes que `FinanceAggregationService`). Todos los rangos de fecha son semiabiertos (inicio incluido, fin excluido). Código: `src/reports/periodic-report-data.service.ts` y `src/reports/periodic-monthly-data.ts`.

| Campo del informe | Fuente |
|---|---|
| `planning_meetings`, `parent_meetings`, `youth_council_attendance`, `church_board_attendance` | Suma de los informes mensuales `submitted` del periodo |
| `soul_target` | Valor del último mes enviado con datos (si ese mes tiene varias secciones, se suman) |
| `total_baptized` (anual) | Igual que `soul_target`: último mes enviado |
| `baptized_this_quarter` / `baptized_this_year` (y `missionary.*`) | Suma de `baptized_this_month` de los meses enviados |
| `club_participation_description`, `community_service_description` | Una entrada por mes enviado con texto (`{ year, month, text }`), del más antiguo al más reciente |
| `certificates_delivered` | `true` si algún mes enviado lo marca; `false` si ninguno; `null` sin meses enviados |
| `camporees_attended` | Camporees distintos (locales y de unión, activos) cuya fecha de inicio cae en el periodo y donde la sección tiene inscripción activa en `camporee_clubs` con estado `registered` o `approved` (rechazadas y canceladas no cuentan). No sale del informe mensual |
| `annual_achievements_description`, `all_investitures_completed` (anual) | Siguen en la estructura pero **siempre `null`**: no hay fuente mensual |
| `months_submitted`, `months_covered` | Meses distintos del periodo con al menos un informe mensual enviado |
| `months_reported` (anual) | Meses distintos con un informe mensual que no sea borrador (generado o enviado), máximo 12 |
| `section` | `{ club_section_id, club_type_id, name }` de la sección del informe |
| `months_applicable` | Meses del periodo que le corresponden a la sección, como `{ year, month }`. Un mes aplica si la sección tiene un informe mensual de ese mes o si el mes es igual o posterior al mes de `club_sections.created_at` (`America/Mexico_City`); es la misma regla que la banda mensual del admin. Los demás meses se muestran como «No aplica». Límite conocido: si una sección se deshabilita y se vuelve a habilitar, los meses intermedios cuentan como esperados |
| `member_count` | Personas distintas con una asignación en la sección que se cruza con el periodo |
| `directiva` | Asignaciones de directiva que se cruzan con el periodo, aunque ya hayan terminado; cada una trae `gender` (`users.gender`) para el título del cargo en el PDF |
| `staff` | `{ counselors, instructors }`: personas distintas con rol de consejero o instructor en la sección durante el periodo (misma regla de cruce que la directiva) |
| `honors` | Especialidades iniciadas y completadas en el periodo (`users_honors` activas de los miembros del periodo) |
| `activities` | `items`: actividades activas con `activity_date` dentro del periodo, las propias de la sección más las conjuntas (`is_joint`) en las que participa (dueña o instancia activa), por fecha y nombre; cada una con `activity_id`, `date` (`YYYY-MM-DD`), `name`, `club_wide` (= `is_joint`) y `attendees` (`null` sin lista). Una conjunta cuenta, en cada sección, solo a los miembros de esa sección, la dueña incluida (ver «Actividades en el informe» más abajo). `total` = `items.length`. Antes se contaban por `created_at` sin filtrar `active` |
| `finances` | `opening_balance` = saldo al inicio del periodo, `income`, `expenses`, `balance` = neto del periodo, `total_balance` = saldo de cierre (acumulado de toda la historia al fin del periodo), `transactions`, `months` (uno por mes del periodo: `{ year, month, applicable, income, expenses, net, transactions }`, cifras en `null` en los meses que no aplican; `FinanceAggregationService.aggregateMonthTotals`, una consulta); vía `FinanceAggregationService` por sección (mismas cifras que el resumen del club y el informe mensual). Los movimientos sin sección no cuentan en ningún informe |
| `top_achievers` (anual) | Miembros con más especialidades del año |

Sin ningún informe mensual enviado en el periodo, los campos que salen de ellos quedan en `null` (nunca `0`) y el PDF y el admin muestran "—". `camporees_attended` siempre es un número. El campo `ranking_percentile` del informe anual **se eliminó**.

### Trimestres del año eclesiástico

Los trimestres se cuentan desde el `start_date` del año eclesiástico: T1 son sus tres primeros meses (`ecclesiasticalQuarterPeriod`, `ecclesiasticalQuarters`, `ecclesiasticalQuarterOf` en `src/reports/periodic-report-period.ts`). Un año que va de octubre a septiembre tiene T1 oct–dic, T2 ene–mar, T3 abr–jun y T4 jul–sep. Las funciones `quarterPeriod` y `quarterOf` (trimestre de calendario) se retiraron. La etiqueta es «T1 2026 · ene – mar» o «T1 2026–2027 · oct – dic» (`Q1` en inglés). La clave de un informe trimestral es `ecclesiastical_year_id + quarter`; `year` queda solo para mostrar. El cumplimiento (`GET /reports/compliance`) usa los mismos trimestres: el que contiene E vence en E+1.

### Ciclo de vida

- `draft` (en curso): el periodo está abierto o dentro del periodo de gracia. Los datos se mantienen al día con un cron nocturno de refresco; el `GET` del detalle y el PDF **ya no recalculan**: leen lo guardado (`computedDataForPdf`).
- `finalized` (cerrado): congelado por el cron diario cuando pasan `reports.periodic_freeze_grace_days` días (por defecto 15) desde el fin del periodo, para que el último informe mensual aún pueda enviarse, **o por el cierre de año** (paso `periodic_reports`): al llegar E+1 se congelan los cuatro trimestres y el anual de las secciones que los deben, sin esperar la gracia (el panel lo rotula «Congelado al cierre del año»). `finalized_at` se guarda y `finalized_by` queda `null` (automático). Un informe finalizado no cambia nunca por las vías normales.
- No hay edición manual ni finalización manual: se **retiraron** `PATCH /admin/{quarterly,annual}-reports/:id` y `POST /admin/{quarterly,annual}-reports/:id/finalize`, junto con los DTO `update-manual-data`.
- `generate` crea el informe de la sección si no existe; si el periodo ya pasó la gracia lo crea **ya congelado**, y si no, lo deja en `draft` recalculado. Uno finalizado se devuelve sin tocarlo.
- `regenerate` es la salida de soporte: recalcula también un informe finalizado y conserva su estado, y sella `recalculated_at` y `recalculated_by` con el actor. Solo para `super-admin` y `admin` globales (`ExactGlobalRoles`); cualquier otro rol recibe `403 GUARD_PERMISSION_DENIED`.
- **Quién debe un informe** (`operating-sections.ts`, `owesPeriod`): una sección debe el informe de un periodo cuando **debe al menos uno de sus meses**, es decir, tiene en ese mes una inscripción del año eclesiástico `active` o `closed`, o ya tiene un informe mensual de ese mes en cualquier estado, y el mes es igual o posterior a la creación de la sección. Es la misma regla del informe mensual, de Miembro del mes, del cumplimiento y de los crons; corrige la regla anterior («activa o tiene informes mensuales»), que se retiró junto con `sectionOwesPeriodicReport`. Una sección deshabilitada que operó conserva sus informes y no genera nuevos.

### Backend (`src/quarterly-reports/`, `src/annual-reports/`, `src/reports/`)

Ambos controllers usan `JwtAuthGuard` + `PermissionsGuard`; cada ruta declara `@AuthorizationResource` (`active_assignment` en las `admin/*`, `club` en las `clubs/:clubId/*`). Rutas espejo (`{tipo}` = `quarterly-reports` o `annual-reports`):

| Método | Ruta (`/api/v1`) | Permiso |
|---|---|---|
| GET | `/admin/{tipo}` | `reports:read` + `AuthorizationResource({ type: 'active_assignment' })` |
| GET | `/admin/{tipo}/:id` | `reports:read` |
| POST | `/admin/{tipo}/generate` (bajo demanda) | `reports:update` |
| POST | `/admin/{tipo}/:id/regenerate` | `reports:update` + rol global `super-admin` o `admin` |
| GET | `/admin/{tipo}/:id/pdf` | `reports:download` |
| GET | `/clubs/:clubId/{tipo}` | `reports:read` (una fila por sección; filtro opcional `sectionId`, y `ecclesiasticalYearId` en el trimestral) |
| GET | `/clubs/:clubId/{tipo}/:id` | `reports:read` |
| GET | `/clubs/:clubId/{tipo}/:id/pdf` | `reports:download` |

Reglas verificadas:

- **Alcance de División** (desde 2026-11-25, backend #683): `director-dia` y `assistant-dia` quedan limitados a su división en los listados admin, en la lectura por id (fuera de la división: 404) y en las lecturas por club (club fuera de la división: 403 `GUARD_PERMISSION_DENIED`); los filtros solo reducen dentro de ella y sin `division_id` derivable responde 403 `ADMIN_USER_SCOPE_MISSING`. Antes se trataban como alcance global. Cambia lo que División ve en el panel. Ver [supervision-territorial.md](supervision-territorial.md).
- **Listado admin**: filtra por división, unión, campo local, club, sección (`clubSectionId`), año eclesiástico (`ecclesiasticalYearId`; en el trimestral reemplaza a `year`), estado (`draft` o `finalized`) y, en el trimestral, trimestre; limitado al ámbito jerárquico del actor (`resolvePeriodicReportVisibilityScopeForActor`). El `status` solo acepta `draft|finalized` y un parámetro de query desconocido responde `400` (DTO `ListQuarterlyReportsQueryDto` / `ListAnnualReportsQueryDto`). Cada fila (y el detalle) trae `club_section: { club_section_id, club_type: { name } }` además de `club_id`.
- **Visibilidad por sección** (desde 2026-12-07, backend #716): quien llega por un rol de club ve solo las secciones donde tiene una asignación operativa vigente (`grantedReportSectionIds`, `src/common/authorization/periodic-reports-access.ts`). En `clubs/:clubId/{tipo}` la lista se filtra a esas secciones; el detalle y el PDF de otra sección del mismo club responden `404`. Generar el informe de una sección que no tiene responde `403 GUARD_PERMISSION_DENIED`. Los roles territoriales, el pastor de distrito y `admin` / `super-admin` ven todas las secciones dentro de su ámbito; los coordinadores siguen sin acceso (`403 PERIODIC_REPORTS_FORBIDDEN`).
- **Coordinadores sin acceso**: quien llega a los informes solo por la rama de coordinador (`coordinator`, `zone-coordinator` o `general-coordinator` sin otro rol territorial ni sección de club propia) recibe `403 PERIODIC_REPORTS_FORBIDDEN` en **todas** las rutas trimestrales y anuales, `admin/*` y `clubs/:clubId/*`. Conservan `reports:read` y `reports:download` porque los informes mensuales y el cumplimiento (`/reports/compliance`) no cambian. Código: `src/common/authorization/periodic-reports-access.ts` (`isCoordinatorOnlyForPeriodicReports`).
- **Capacidad `reports.view_periodic`**: la tiene quien posee `reports:read` y resuelve a un ámbito territorial (administración, División, unión o campo local) o a una sección de club propia; nunca un coordinador sin otro rol. Los clientes la usan para ocultar las pantallas.
- **Generación bajo demanda**: `POST /admin/quarterly-reports/generate` recibe `{ club_section_id, ecclesiastical_year_id, quarter (1–4) }` (DTO `GenerateQuarterlyReportDto`; `year` ya no se acepta) y `POST /admin/annual-reports/generate` recibe `{ club_section_id, ecclesiastical_year_id }` (`club_id` ya no se acepta; el club se toma de la sección). Responden `200` con el mismo cuerpo que `GET /admin/{tipo}/:id`. Para generar varias secciones a la vez, ver `POST /reports/periodic/generate-missing` en [ENDPOINTS-LIVE-REFERENCE.md](../api/ENDPOINTS-LIVE-REFERENCE.md).
  - Dos peticiones simultáneas para el mismo periodo no fallan: la segunda lee la fila que creó la primera.
  - La sección debe existir y estar activa (`404 QUARTERLY_REPORT_SECTION_NOT_FOUND` / `ANNUAL_REPORT_SECTION_NOT_FOUND`) y estar dentro del ámbito del actor (`403 GUARD_PERMISSION_DENIED`; para un rol de club, solo las secciones que tiene). Los códigos `*_CLUB_NOT_FOUND` quedan en el catálogo.
  - El periodo debe haber empezado según el día de `America/Mexico_City`: el trimestre en curso se permite, uno futuro responde `400 REPORT_PERIOD_IN_FUTURE`. Lo mismo para el año eclesiástico (por `start_date`).
- **Unicidad**: `quarterly_reports (club_section_id, ecclesiastical_year_id, quarter)` y `annual_reports (club_section_id, ecclesiastical_year_id)`.
- **Cron** (ver [cron-automation.md](cron-automation.md)): ambos corren **a diario** y congelan lo que ya pasó la gracia; no generan "el periodo recién cerrado".
  - Trimestral: `0 3 * * *` UTC (`quarterly-reports-auto-generate`). Anual: `30 3 * * *` UTC (`annual-reports-auto-generate`).
  - Cada corrida es un catch-up idempotente desde el inicio del año eclesiástico **anterior** al vigente hasta el último periodo ya fuera de gracia; fechas en `America/Mexico_City`; recorre **las secciones que deben un informe** del periodo (regla del Ciclo de vida) una por una (en serie), omite los ya finalizados y las secciones sin ningún mes aplicable. El trimestral además **refresca los borradores abiertos** (`refreshOpenDrafts`), porque los `GET` ya no recalculan; el log del cron informa «drafts refreshed». El cierre de año congela todo lo que queda en borrador (ver Ciclo de vida).
  - Requieren `system_config.reports.quarterly_auto_generate_enabled` / `reports.annual_auto_generate_enabled` en `'true'`. La migración `20261112120000_periodic_reports_from_monthly` las deja en `'true'` y crea `reports.periodic_freeze_grace_days = '15'` (no pisa un valor ya ajustado; un valor que no sea entero >= 0 cae a 15). Aplicada en `development`, `staging` y `production` el 2026-11-12.
  - Cumplimiento (`GET /reports/compliance`): espera un informe trimestral por sección y periodo (llave `club_section_id:año-trimestre`) y uno anual por sección, solo para las secciones que lo deben; los conteos por club suman sus secciones.
  - Usan lock Redis y registran en `cron_run_log`.
- **Actividades en el informe** (en `development`, sacdia-backend #724): el bloque lo calcula la misma función que usa el panel de actividades (`src/reports/periodic-report-activities.ts`; ver [actividades.md](actividades.md), «Actividades V2»), así que el informe y la pantalla dan la misma cifra para la misma actividad, sección y periodo. Una actividad cuenta en el periodo por su `activity_date` (fecha de inicio). Una sección **lista** una conjunta («Con todo el club») solo si participa en ella: la posee o tiene una instancia activa. Una actividad no conjunta cuenta todos los ids de `attendees`. Una conjunta cuenta, para **cada** sección y también para la dueña, solo los ids que son miembros de esa sección en el periodo; antes la dueña contaba a todos los asistentes y se listaban las conjuntas de cualquier sección del club. `null` significa que nunca se pasó lista; `[]`, que se pasó y no vino nadie (0). Un informe finalizado conserva su `computed_data` tal como se calculó; los borradores y los informes que se congelen después usan la regla nueva (un finalizado solo la toma con **Recalcular**).
- **Datos calculados**: `member_count` cuenta personas distintas (una persona con dos asignaciones cuenta una vez). Trimestre válido: 1 a 4 (`QUARTERLY_REPORT_INVALID_QUARTER`). El informe anual usa el mismo cálculo sobre todo el año eclesiástico, más `months_reported` y `top_achievers`.
- **PDF** (desde 2026-12-08, backend #722): lo generan `QuarterlyReportsPdfService` y `AnnualReportsPdfService` al descargar (un borrador se recalcula antes); no se guarda en R2 (los nombres de archivo están en [monthly-reports.md](monthly-reports.md)). **Un documento por sección y sin firmas**, tamaño carta, con el diseño aprobado en `mockups/panel-redesign/club-detalle/informe-pdf.html`. Ambos servicios solo arman el modelo; el dibujo es compartido (`src/reports/periodic-report-pdf.renderer.ts`, PDFKit, fuente Geist embebida en `src/common/pdf/assets/fonts/`, logos de sección en `src/common/pdf/assets/section-*.png`).
  - Página 1: membrete (logo IASD y SACDIA), logo y nombre de la sección con el periodo y el sello «Cerrado» o «En curso»; datos del club (club, iglesia, distrito, campo local, director o directora de la sección); resumen (miembros, actividades, bautizados contra el blanco de almas, especialidades completadas de iniciadas, saldo al cierre) y una celda por mes del periodo (entregado, sin enviar, mes en curso, por venir o «No aplica», con nota si la sección se habilitó a mitad del periodo); finanzas mes a mes con el total del periodo y el saldo inicial, resultado y saldo al cierre; directiva con títulos por género y el número de consejeros (instructores en Guías Mayores); reuniones y participación (Guías Mayores muestra «No aplica» en reuniones con padres).
  - El trimestral ocupa dos páginas como la maqueta: las actividades empiezan la segunda. El anual usa el mismo diseño con 12 meses (resumen en cuatro columnas, tabla de finanzas más compacta) y sigue de corrido; con datos normales también ocupa dos páginas.
  - Después del resumen: actividades del periodo con fecha, etiqueta «Con todo el club» en las conjuntas y asistentes de la sección; en el anual, quienes más especialidades completaron; y «Lo que hizo la sección» con los textos mes a mes (trimestral: participación y servicio comunitario; anual: logros y servicio comunitario).
  - Ya no hay bloque «Director/a del club» ni fila de capellán (no existe ese rol). Los informes calculados antes de este cambio no traen `finances.months`, `activities.items` ni `staff`: el PDF imprime solo los totales y avisa que la lista de actividades no se guardó hasta regenerarlos.
  - Las etiquetas están localizadas en es, en, fr y pt-BR (`src/i18n/*/periodic_report_pdf.json`).
  - Paginación: las tablas de finanzas y actividades siguen en otra página con su encabezado si no caben; el pie «Generado con SACDIA el … · Página X de Y» va en todas las páginas.
  - El año eclesiástico se muestra como "2026" si empieza y termina el mismo año, o "2025-2026" si cruza años.

### Admin

- Pantallas `/dashboard/reports/quarterly` (`?period=<yearId>-t<1..4>`) y `/dashboard/reports/annual` (`?period=<yearId>`), con el mismo tablero de entrega que el mensual (sacdia-backend #733, sacdia-admin #349 y sacdia-app #332): resumen por territorio con `GET /reports/delivery/summary` (`kind=quarterly|annual`), filas por sección, y diálogo **Generar** (`reports:update`). La ficha de la sección está en `/dashboard/reports/sections/[sectionId]/[kind]/[period]`; las rutas `quarterly/[id]` y `annual/[id]` solo redirigen a ella. Se muestran solo con la capacidad `reports.view_periodic` (`reportsPeriodicScreen` en `src/lib/auth/screen-catalog/screens/clubs.ts`). Estados: «En curso», «Cerrado», «Congelado al cierre del año» y «Sin generar». Los coordinadores no ven estas pantallas.
- El detalle es solo lectura: muestra los datos calculados y los bloques de datos tomados de los informes mensuales. No hay formulario de datos manuales ni botón Finalizar. El estado se muestra como "En curso" (`draft`) o "Cerrado" (`finalized`).
- **Recalcular** aparece solo sobre un informe cerrado y solo para `super-admin` y `admin` globales con `reports:update` (capacidad de servidor `reports.regenerate_periodic` en la capacidad `regenerate` de la pantalla), con diálogo de confirmación; `assistant-admin` ve la nota «Recalcular un informe cerrado es solo de administración». La descarga del PDF aparece con la capacidad `download` en cualquier estado. La directiva muestra el rol traducido.
- La pestaña de informes del detalle de club muestra trimestrales y anuales solo con la capacidad `reports.view_periodic`, enlaza cada fila con su detalle y muestra un error si una de las dos llamadas falla.
- Procedencia: admin #304.
- **Por sección** (admin #335):
  - La pestaña Informes del club muestra un solo estado por periodo y una fila por sección que lleva a su informe («Sin informe» si falta; «—» si la sección no existía en ese periodo).
  - El detalle trae un selector de sección, los meses «No aplica» y el saldo inicial.
  - Las listas de `dashboard/reports` suman la columna Sección.
  - Filtro y ajustes de la revisión (admin #340):
    - Las listas suman el filtro Sección, activo al elegir un club (`club_section_id` en la URL, `clubSectionId` al backend); cambiar o quitar el club limpia la sección en el mismo paso.
    - En la pestaña Informes del club, una sección sin informe muestra el ícono «Sin informe» de la leyenda en lugar del texto, para que el nombre no se corte.
    - El detalle dice «Lo que contó la sección» y la tarjeta Finanzas aclara «Solo movimientos de {sección}».
  - Los diálogos de generar piden la sección.

### App móvil

- La app deja de consumir los informes trimestrales y anuales. La pantalla de informes del coordinador (`lib/features/coordinator/presentation/views/coordinator_reports_view.dart`) queda solo con el cumplimiento de informes mensuales ("Cumplimiento de informes mensuales"): chips de mes, totales del mes y una tarjeta por club con su estado y los PDF mensuales. El data source ya no llama a `admin/quarterly-reports` ni `admin/annual-reports`. Sigue sin generar, editar ni finalizar nada.

### Base de datos

- `quarterly_reports` y `annual_reports`: `club_section_id` (INTEGER NOT NULL, FK `fk_quarterly_reports_club_section` / `fk_annual_reports_club_section` a `club_sections`), `club_id` (derivado: `club_sections.main_club_id`; se conserva para listas y visibilidad por club), `status`, `auto_generated_at`, `finalized_at`, `finalized_by`, `manual_data` (JSONB, ya sin uso: nadie lo escribe), `computed_data` (JSONB) y `pdf_url` (sin uso: el PDF se genera al vuelo).
- Llaves únicas: `(club_section_id, ecclesiastical_year_id, quarter)` y `(club_section_id, ecclesiastical_year_id)`. Índices por club: `idx_quarterly_reports_club_eyear_quarter` e `idx_annual_reports_club_year (club_id, ecclesiastical_year_id)`.
- La migración `20261112120000_periodic_reports_from_monthly` solo toca `system_config` (las dos banderas y la gracia); no cambia el esquema.
- La migración `20261207120000_periodic_reports_per_section` agrega `club_section_id`, mueve las llaves y **borra todas las filas existentes** (eran por club y no se pueden repartir por sección) solo en su primera corrida; es idempotente. Aplicada en las tres ramas de Neon (staging y producción el 2026-12-08).
- La migración `20261214123000_quarterly_reports_ecclesiastical_quarter` (sacdia-backend #733, sacdia-admin #349 y sacdia-app #332): agrega `quarterly_reports.ecclesiastical_year_id` (NOT NULL, FK), renumera `quarter` para que T1 empiece en `start_date` del año (solo cambia en años que no empiezan en enero), cambia la llave única a `(club_section_id, ecclesiastical_year_id, quarter)` y reemplaza los índices por `idx_quarterly_reports_eyear_quarter` y `idx_quarterly_reports_club_eyear_quarter`. `year` se conserva solo para mostrar. Su precondición son cuatro comprobaciones SQL que deben dar cero filas (año eclesiástico resoluble para cada informe, sin colisiones al renumerar). Se aplica a mano con `psql`.
- `quarterly_reports` y `annual_reports` ganan `recalculated_at` y `recalculated_by` (quién recalculó un informe cerrado).
- `computed_data` agrega `section`, `months_applicable` y `finances.opening_balance` (ver Origen de los datos). Los informes calculados antes del cambio no traen esos campos; el PDF lo tolera.
- Con el PDF nuevo (backend #722), `computed_data` agrega `finances.months`, `activities.items`, `staff` y `directiva[].gender`. Los borradores los toman solos al recalcularse; un informe finalizado antes del cambio los obtiene solo con **Recalcular** (`POST /admin/{tipo}/:id/regenerate`), porque `pnpm reports:regenerate-periodic` deja intactos los finalizados. Al 2026-12-08: en Neon development ya están todos al día; en staging y production el script no encuentra periodos con informes mensuales enviados, así que no hay nada que regenerar.
- Script de regeneración: `pnpm reports:regenerate-periodic` (`scripts/regenerate-periodic-reports.ts`). Tras la migración crea y calcula el informe de cada sección en cada periodo con informes mensuales enviados y congela los que pasaron la gracia. Por defecto es una corrida en seco; `--apply` escribe y `--section N` limita a una sección. Desde backend #720, si el arranque falla (variables de entorno inválidas, proveedor faltante), el script imprime el error y sale con código 1; antes salía con código 1 sin mensaje. Lo mismo en `backfill-monthly-report-pdfs.ts` y `family-profiles/majority-release-dry-run.ts`.

## Gaps y pendientes

- Aplicar la migración `20261214123000_quarterly_reports_ecclesiastical_quarter` en cada rama de Neon antes de desplegar el backend (renumera los trimestres de los años que no empiezan en enero; ver Base de datos).
- `annual_achievements_description` y `all_investitures_completed` del informe anual quedan siempre vacíos hasta que exista una fuente mensual.
- `quarter_to_freeze` del resumen del cierre de año está fijo en el trimestre 4.
- `manual_data` y `pdf_url` quedan como columnas sin uso.
