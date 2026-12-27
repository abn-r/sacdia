# Monthly Reports (informes mensuales)

**Estado**: IMPLEMENTADO
**Actualizado**: 2026-12-14 (Reportes V2: estados visibles, entrega tardía, vencimiento, cierre de año)

## Descripcion de dominio

`monthly-reports` consolida el informe mensual operativo de una matricula anual de club (`club_enrollments`) para un mes y ano dados. El runtime actual mezcla datos auto-calculados en vivo, captura manual complementaria, congelamiento de snapshot, generacion de PDF y entrega automatica al campo local cuando cierra el mes.

La feature esta implementada en backend con IDs UUID y estados `draft -> generated -> submitted`.

**Entrega automatica (2026-12-05).** en `development` (PRs sacdia-backend #711, sacdia-app #324 y sacdia-admin #331, mergeados). Ningun club envia el informe a mano: llena sus datos durante el mes y, al pasar el dia de cierre, el sistema genera el informe y lo entrega en la misma corrida (`submitted`, `submitted_by = null`, `submitted_at = generated_at`), con campos en blanco donde el club no capturo nada. `submitted` significa «entregado»; quien capturo los datos sale de la bitacora de auditoria (ver «Señal de uso»). La app y el admin quitan el boton «Enviar al campo local». El admin tiene una superficie cliente con drift respecto del contrato real del backend, que se deja documentado abajo; la app móvil usa UUID y los campos reales del backend (ver «App Movil»).

**Entrega V2 y cierre de año (sacdia-backend #733, sacdia-admin #349 y sacdia-app #332).** El informe del mes de cierre del año (el que contiene E) no se entrega el día 5 sino en E+1, dentro del cierre automático del año. El panel muestra cada informe con un estado visible y permite entregar uno atrasado a mano. Ver «Estados visibles y entrega», «Tablero de entrega» y [cierre-anual.md](cierre-anual.md).

## Que existe (verificado contra codigo)

### Backend (MonthlyReportsModule)

- **Controller**: `src/monthly-reports/monthly-reports.controller.ts`
- **Service**: `src/monthly-reports/monthly-reports.service.ts`
- **PDF**: `src/monthly-reports/monthly-reports-pdf.service.ts`
- **Cron**: `src/monthly-reports/monthly-reports-cron.service.ts`
- **9 endpoints directos**:
  - `GET /api/v1/monthly-reports/preview/:enrollmentId` - preview en vivo para una matricula y periodo
  - `POST /api/v1/monthly-reports/:enrollmentId` - obtener o crear borrador unico por `(club_enrollment_id, month, year)`; responde 201 si crea el borrador y 200 si ya existia (antes siempre 201)
  - `PATCH /api/v1/monthly-reports/:reportId/manual-data` - guardar datos manuales solo si el informe esta en `draft`
  - `POST /api/v1/monthly-reports/:reportId/generate` - encola congelar `snapshot_data` + PDF; responde 202; poll GET hasta `generated`
  - `POST /api/v1/monthly-reports/:reportId/submit` - pasar de `generated` a `submitted`. Sigue en el backend, pero con la entrega automatica ningun cliente lo llama
  - `GET /api/v1/monthly-reports/enrollment/:enrollmentId` - listar informes por matricula, con filtro opcional `status`
  - `GET /api/v1/monthly-reports/admin/list` - **supervision multi-club jerárquica**. Query params: `division_id`, `union_id`, `local_field_id`, `club_type_id`, `year` (2020 a 2100), `month`, `status` (`draft`, `generated` o `submitted`), `page`, `limit` (máx. 100); una entrada inválida responde 400 (`ListMonthlyReportsAdminQueryDto`). Scope: `super-admin` ve todo y puede filtrar; `admin`/`assistant-admin` quedan forzados a su territorio ancla (Unión, si no Campo local, si no División; sin ancla: 403 `ADMIN_USER_SCOPE_MISSING`; desde 2026-12-04) y los filtros solo reducen dentro de él; `director-dia`/`assistant-dia` quedan forzados a su división y los filtros `union_id` y `local_field_id` solo reducen dentro de ella (sin `division_id` derivable: 403 `ADMIN_USER_SCOPE_MISSING`; antes veían todo; desde 2026-11-25, backend #683); `director-union`/`assistant-union` quedan forzados a su unión; `director-lf`/`assistant-lf` quedan forzados a su campo; `coordinator`/`zone-coordinator`/`general-coordinator` quedan forzados a `club_section_ids` de `coordinator_assignments`; director/secretario de club queda limitado a su sección activa. Response paginada con `club_id`, `club_name`, `club_type`, `local_field`, `submitter_name`, `member_count`, `club_section_id`, `ecclesiastical_year_id`, `has_club_data` y `delivered_via` por item. `club_id` es el club de la sección del informe (`null` si la sección no tiene club; desde 2026-11-26, backend #684): los clientes agrupan los informes por ese id, porque el nombre del club no es único.
  - `GET /api/v1/monthly-reports/:reportId/pdf` - descargar PDF solo para `generated|submitted`
  - `GET /api/v1/monthly-reports/:reportId` - obtener detalle completo con `manual_data`, `snapshot_data`, matricula y submitter
- **Rutas por club** (detalle de club del admin; en `development` (PRs sacdia-backend #711, sacdia-app #324 y sacdia-admin #331, mergeados); `src/monthly-reports/club-monthly-reports.controller.ts`):
  - `GET /api/v1/clubs/:clubId/monthly-reports` (`reports:read`) - `{ sections, reports }`: las secciones del club (`club_section_id`, `active`, `created_at`) y los informes de todas ellas sin snapshot, del mas reciente al mas antiguo, cada uno con `monthly_report_id`, `club_section_id`, `month`, `year`, `status`, `generated_at`, `submitted_at` y `has_club_data` (existe la fila de `monthly_report_manual_data`, o sea el club guardo datos al menos una vez)
  - `GET /api/v1/clubs/:clubId/monthly-reports/:reportId/pdf` (`reports:download`) - igual que el PDF por id, pero el informe debe ser de una seccion del club (si no, 404 `MONTHLY_REPORT_NOT_FOUND`); solo `generated|submitted`
  - recurso `club` con `pastorDistrict`: el pastor del distrito pasa; los actores que solo son coordinadores reciben 403 `PERIODIC_REPORTS_FORBIDDEN`, igual que en las rutas trimestrales del club
- **Permisos verificados**:
  - lectura (`preview`, listado por matrícula, `admin/list`, detalle) requiere `reports:read`
  - borrador, datos manuales, generar y enviar requieren `reports:submit` (desde 2026-10-22; antes `reports:read`)
  - descarga PDF requiere `reports:download`; `regenerate` requiere `reports:write`
  - tesorero: solo `reports:read` + `reports:download` (ve y descarga). No crea, edita, genera, envía ni regenera el informe; eso es de la directiva (director, subdirector, secretario, secretario-tesorero). Decisión del 2026-11-02, migración `20261102140000_treasurer_monthly_report_read_only`.
  - pastor: solo `reports:read` + `reports:download` (lee y descarga los informes de su alcance). Pierde `reports:submit` y `reports:write` el 2026-12-03 (migración `20261203130000_pastor_drop_monthly_report_writes`): toda mutación de informe mensual exige un club en alcance que el pastor no tiene, así que esos permisos solo respondían 403 `GUARD_CLUB_SCOPE_REQUIRED`.
  - coordinadores: `reports:read` + `reports:download`, nunca `reports:submit`; detalle, PDF y listado por matrícula declaran `coordinatorSections` (pasa solo si `coordinator_assignments` cubre la sección). Cumplimiento agregado: `GET /api/v1/reports/compliance`
  - el controller usa `JwtAuthGuard`, `PermissionsGuard` y `@AuthorizationResource({ type: 'active_assignment' })`
- **Estados reales verificados**:
  - `draft`
  - `generated`
  - `submitted`
- **IDs reales verificados**:
  - `monthly_report_id`: UUID
  - `club_enrollment_id`: UUID
  - `submitted_by`: UUID nullable a `users.user_id`. Con la entrega automatica queda `null` (entrego el sistema); solo los envios manuales antiguos lo tienen
- **Preview auto-calculado real**:
  - `member_count`
  - `directiva`: asignaciones activas de la sección con rol `director`, `deputy-director`, `secretary`, `secretary-treasurer` o `treasurer`, en ese orden (`CLUB_DIRECTIVA_ROLES`). Los informes trimestral y anual usan la misma lista.
  - `honors` (`started`, `completed`, `details`)
  - `activities` (`total`, `list`)
  - `finances` (`income`, `expenses`, `balance`, `total_balance`, `transactions`)
    - Los cinco números salen de `FinanceAggregationService` (movimientos activos en vivo): `balance` es el neto del mes y `total_balance` el saldo acumulado de toda la historia de la seccion hasta el fin del mes. Son los mismos que muestra el resumen del club (decisión 2026-11-11).
  - `meeting_days`
- **Datos manuales reales**:
  - administracion: `planning_meetings`, `parent_meetings`, `youth_council_attendance`, `church_board_attendance`
  - actividad misionera: `soul_target`, `unbaptized_members`, `bible_studies_receiving`, `has_weekly_bible_instruction`, `bible_studies_given`, `literature_distributed`, `baptized_this_month`, `total_baptized`
  - texto/seguimiento: `club_participation_description`, `community_service_description`, `certificates_delivered`, `members_have_booklet`, `booklet_requirements_signed`

### Automatizacion backend

- **Cron operativo**: corre todos los dias a las `23:00` del servidor
- Lee `system_config`:
  - `reports.auto_generate_enabled`
  - `reports.auto_generate_day`
- Reconcilia cada periodo vencido de las matriculas activas: un mes vence el dia configurado (`reports.auto_generate_day`, 1 a 28, default 5) del mes siguiente a las 23:00 UTC; el mes de cierre del año vence al empezar E+1 en la zona eclesiástica y no lo toca este cron. Crea el informe si falta, genera los `draft` y entrega los `generated` (`MonthlyReportsService.deliverAutomatically`, que solo pasa de `generated` a `submitted` con un `updateMany` condicionado y es idempotente). Los `generated` que existian antes de este cambio se entregan en la primera corrida con la generacion automatica activa
- Usa lock distribuido `cron:monthly-reports-auto-generate`
- **Cron de recordatorios**: corre todos los dias a las `09:00` en `America/Mexico_City` y solo emite notificaciones en dias programados
  - calendario (`resolveReminderSchedule(date, years)`), meses normales: día 27 (`capture_reminder`) y días 1, 4, 5 y 6 del mes siguiente (`five_days_left`, `one_day_left`, `closed`, `generated`; el del día 6 solo si el informe existe en `generated` o `submitted`)
  - mes de cierre del año (el que contiene E): `closing_five_days_left` en E-4 y `closing_last_day` en E; los días 27, 1, 4, 5 y 6 se suprimen para ese mes. `closing_delivered` (E+1) no lo manda este cron: lo envía el paso 6 del cierre de año (`sendClosingDeliveredNotice`)
  - textos en `notifications.monthly_reports_reminder.*` (es, en, fr, pt-BR); se envían en español
  - usa `reports.reminders_enabled`; si la config no existe, los recordatorios quedan habilitados por defecto
  - fuente de notificacion: `monthly_reports:reminder`, categoria movil `reminders`
  - destinatarios: roles de club `director`, `secretary` y `secretary-treasurer`; no incluye subdirector
- El cierre de año (`ecclesiastical-year-close`, ver [cierre-anual.md](cierre-anual.md)) genera y entrega los informes del año el día E+1, incluido el del mes de cierre. `runAutoGeneration` **omite el mes de cierre** del año (`lastCutMonth`): ese mes lo entrega el cierre, no el corte del día 5.

### Estados visibles y entrega (Reportes V2)

El `status` guardado sigue siendo `draft`, `generated`, `submitted` y ahora también `closed_undelivered` (cadena sin CHECK). Lo que ve el panel lo resuelve `resolveMonthlyState` (`monthly-delivery-state.ts`):

| Estado visible | Cuándo |
|---|---|
| En captura (`capture`) | Antes del corte. `capture_kind`: `with_data`, `empty`, `not_opened` (sin borrador) o `generated` (generado antes de tiempo). |
| Entregado (`delivered`) | `submitted` con datos del club (`has_club_data`). |
| Entregado sin datos del club (`empty`) | `submitted` sin captura manual. |
| Atrasado (`late`) | Pasó el corte y no se entregó. `days_late` y `late_reason` (`enrollment_pending` o `year_closed`). |
| Cerrado sin entregar (`closed_undelivered`) | El año se cerró con la inscripción sin validar (ni `active` ni `closed`); el informe no se generó ni se entregó y no cuenta como esperado ni atrasado. |

- **`delivered_via`** (columna nueva de `monthly_reports`): `cut` (corte del día de cierre), `year_end` (cierre de año), `manual` (entrega tardía desde el panel) o `user` (envío antiguo de un usuario).
- **Corte** (`monthlyCutAt`): meses normales, el día `reports.auto_generate_day` del mes siguiente a las 23:00 UTC; mes de cierre, el inicio de E+1 en `America/Mexico_City`.
- **Vencimiento**: `GET /monthly-reports/enrollment/:id` y `GET /monthly-reports/:reportId` devuelven `due_at` (instante ISO) y `due_date` (`YYYY-MM-DD`, fecha de calendario). `due_date` es `end_date` del año en el mes de cierre y el día de corte del mes siguiente en los demás. La app lee solo `due_date`. En Pendientes del dashboard, el mes de cierre toma `due_date = E` (`applyClosingMonthDue`).
- **Universo de secciones**: una sección debe el informe de un mes si tiene una inscripción de ese año `active` o `closed`, o ya tiene un informe de ese mes en cualquier estado (`operating-sections.ts`, compartido con los informes trimestral y anual, Miembro del mes y cumplimiento). `loadOwedMonths` descarta los meses anteriores a la creación de la sección. La regla vive en `owedMonthsOf`, que también usan las filas trimestrales y anuales de la pantalla de entrega (sacdia-backend #742).
- **Totales mensuales: solo secciones inscritas** (sacdia-backend #766, sacdia-admin #380): el resumen de entrega, sus hijos, «Por atender» y el cumplimiento mensual cuentan solo secciones con inscripción `active` o `closed` (`countsInMonthlyTotals`), igual que Inicio. El informe de una sección con la inscripción pendiente o rechazada sigue en la lista «Todas» con `counts_in_totals: false`; el panel lo marca «Sin inscripción activa: no suma al total». Los trimestrales y anuales no cambian: ahí una sección cuenta si debe algún mes del periodo, aunque sea solo por tener un informe.
- **Entregar ahora** (`POST /monthly-reports/sections/:sectionId/:year/:month/deliver`, `reports:update`, recurso `club_section`): solo roles territoriales (un rol de club recibe `GUARD_PERMISSION_DENIED`; fuera de su alcance, `REPORTS_SCOPE_FORBIDDEN`). Crea el borrador si falta, genera y deja `submitted` con `submitted_by` = quien entrega y `delivered_via = 'manual'`; auditoría `monthly_report/DELIVERED_LATE`. Errores: 409 `MONTHLY_REPORT_ALREADY_DELIVERED`, 409 `MONTHLY_REPORT_YEAR_CLOSED`, 400 `MONTHLY_REPORT_PERIOD_OPEN` (el mes aún no cierra), `MONTHLY_REPORT_ENROLLMENT_NOT_FOUND`. En el panel es el verbo `deliver_late` de `reports-list` («Generar y entregar ahora»).

### Tablero de entrega (`src/reports/reports-delivery.controller.ts`)

Rutas bajo `/reports`; detalle y permisos en [ENDPOINTS-LIVE-REFERENCE.md](../api/ENDPOINTS-LIVE-REFERENCE.md). El panel las usa en `/dashboard/reports` (`?period=2026-11&scope=union:3&view=attention&open=<sectionId>`):

- `GET /reports/delivery/summary` (`kind=monthly`): conteos `expected`, `delivered_with_data`, `delivered_empty`, `late`, `capture_with_data`, `capture_empty`, `not_opened`, `generated_early` y `closed_undelivered`, con el desglose por hijo del territorio.
- `GET /reports/delivery/sections`: filas por sección; `view=attention` ordena: atrasadas (más días primero), entregadas vacías, sin abrir y borrador vacío.
- `GET /monthly-reports/sections/:sectionId/:year/:month`: ficha de solo lectura de la sección (fila, datos del sistema, datos del club y hermanas), sin dirección, coordenadas ni cuotas de la inscripción.
- `GET /reports/delivery/club/:clubId`: pestaña Informes del detalle de club.

Los coordinadores ven Reportes como «Tus secciones» y no tienen informes trimestral ni anual.

### PDF real

- El PDF se genera en backend con `pdfkit` y se guarda en R2; `POST generate`/`regenerate` encolan el render (202). GET pdf repara el artefacto si el worker aún no terminó.
- La clave en R2 sigue siendo `{prefijo}/{año}/{mes}/{club_enrollment_id}/{monthly_report_id}.pdf`. El nombre que ve el usuario al descargar o compartir es `informe-mensual-{club}-{tipo}-{mes}-{año}.pdf` (ejemplo: `informe-mensual-Senderos-del-Rey-Conquistadores-agosto-2026.pdf`). Club y tipo salen de la matrícula, sin acentos ni caracteres fuera de letras, números y guiones. El mes va en español. `Content-Disposition` lo fija el backend; el admin lo lee (CORS expone ese header) y la app guarda el temporal con ese nombre para compartir.
- La misma estructura aplica al trimestral (`informe-trimestral-{club}-{tipo}-{trimestre}-{año}.pdf`, por ejemplo `1er-trimestre-2026`) y al anual (`informe-anual-{club}-{tipo}-{año}.pdf`, con el rango del año eclesiástico, por ejemplo `2025-2026`). Esos dos informes son de la sección, no de una matrícula ni del club (desde 2026-12-07, backend #716): el nombre lleva el tipo de la sección. Antes eran del club y los tipos de todas sus secciones iban juntos y ordenados. El PDF se genera al descargar; no hay artefacto en R2.
- HTTP JSON serializa `pdf_size_bytes` como `number` (Prisma `BigInt` no es JSON-safe; list/get/generate/submit lo convierten).
- Solo se habilita si el informe tiene `snapshot_data` y estado `generated` o `submitted`
- Usa formato carta y arma al menos estas secciones:
  - `1. ADMINISTRACIÓN`
  - `2. ENSEÑANZAS`
  - `3. ACTIVIDADES DEL CLUB`
  - `4. FINANZAS` (incluye balance del mes y saldo total acumulado del club)
  - `5. ACTIVIDAD MISIONERA`
  - `6. SERVICIO`
- Toma metadatos reales de club, distrito, iglesia, tipo de club, mes/anio y submitter
- Las filas que no caben en una tabla se resumen como «…y N más»; las fechas de actividad se escriben con mes abreviado («2 sep 2026»); un dato con etiqueta sin valor se muestra como «—». Al final quedan las líneas de firma del secretario/a y del director/a.
- Versión de plantilla: `monthly-report-v3-three-page` (`MONTHLY_REPORT_PDF_TEMPLATE_VERSION`). Al subirla, el GET vuelve a generar los artefactos guardados con una versión anterior.
- Todos los PDF del backend usan las fuentes estándar de pdfkit (WinAnsi). `loadPdfKit()` limpia el texto antes de medirlo o dibujarlo: quita códigos de control y ANSI y caracteres que esas fuentes no tienen (emoji).

### Admin Web

- **Surface verificada**:
  - `src/lib/api/monthly-reports.ts`
  - `src/components/reports/*`
  - `src/app/(dashboard)/dashboard/reports/` (tablero, ficha de sección en `sections/[sectionId]/[kind]/[period]`; `[reportId]`, `quarterly/[id]` y `annual/[id]` solo redirigen a la ficha)
- **Contrato reconciliado parcialmente**:
  - el adaptador admin desempaqueta `{ status, data }` y normaliza `monthly_report_id`/`club_enrollment_id` del backend hacia el contrato local `report_id`/`enrollment_id`; crear, listar, detalle, generar y descargar PDF usan UUID válidos. El listado y el detalle ya no tienen accion de enviar; los estados se leen «En captura», «Entregado», «Entregado sin datos del club» y «Atrasado» (en `development` (PRs sacdia-backend #711, sacdia-app #324 y sacdia-admin #331, mergeados))
- **Drift explicito pendiente**:
  - `POST generate` ahora responde 202 con `{ queued: true, status: 'draft' }` hasta que el worker congela el snapshot; el admin/app que esperaban 200 + `generated` en la misma request deben poll `GET :reportId`
  - `MonthlyReportManualData` del admin usa campos legacy como `weekly_meetings_held`, `leadership_meetings`, `souls_won`, `service_hours_total`, que NO coinciden con `UpdateManualDataDto` del backend
  - `MonthlyReportAutoData` del admin espera shape legacy (`activities_count`, `members_total`, `attendance_rate`, etc.) que no coincide con el `preview`/`snapshot_data` real actual
- **Conclusión factual**: la navegación y acciones por ID ya consumen el contrato UUID del backend; los payloads manuales y la presentación de datos auto-calculados siguen pendientes de reconciliación
- **Detalle de club, pestaña Informes** (sacdia-backend #733, sacdia-admin #349 y sacdia-app #332): lee `GET /reports/delivery/club/:clubId` (ver «Tablero de entrega»). Bajo cada año eclesiástico con inscripción del club, un cuadro por mes y por sección con el estado de entrega (`status`, `has_club_data`, `capture_kind`, `late_reason`); cada mes abre la ficha de la sección. El pastor del distrito ve todas las secciones; un rol de club, solo las suyas; un coordinador sin otro rol recibe 403 `PERIODIC_REPORTS_FORBIDDEN`. `listClubMonthlyReports` salió de la librería del admin; la ruta `GET /clubs/:clubId/monthly-reports` del backend se conserva.
- **Plantilla imprimible `/reports/monthly-preview`**: se **retiró** (decisión P3 del rediseño de Reportes). Se borraron la ruta, `components/reports/monthly-report/` y `report-auto-data.ts`; el informe real se ve en la ficha de la sección y se descarga en PDF (sacdia-backend #733, sacdia-admin #349 y sacdia-app #332).

### App Movil

**Actualizado**: 2026-11-19 (`development`; rediseño en sacdia-app #265, ajustes en #267). Código en `lib/features/monthly_reports/`.

**Rutas** (`route_names.dart`)

| Ruta | Pantalla |
|---|---|
| `/home/reports` | `MonthlyReportsVisibleListView`: inicio de «Reportes» (acceso desde el inicio) |
| `/monthly-reports/:enrollmentId` | `MonthlyReportsListView`: historial de una inscripción (se abre desde Finanzas) y reutiliza el mismo historial por año |
| `/monthly-report/:reportId` | `MonthlyReportDetailView`: detalle (también se abre con `Navigator.push` desde el historial) |

**Inicio de «Reportes»**
- Con contexto de club (director, secretario, etc.) el historial sale de `GET /monthly-reports/enrollment/:enrollmentId` de la inscripción de la sección activa. Sin contexto de club (coordinador o admin) usa `GET /monthly-reports/admin/list`, que es multi-club; se evita para quien tiene club porque a un director que además coordina le traería informes de otras secciones.
- «Por atender» muestra solo el informe del mes en curso cuando está en `draft`, o la invitación a empezarlo si todavía no existe (solo con contexto de club). El mes que se prepara es el mes actual (`MonthlyReportPeriod.forPreparation`); el sistema lo genera el día de cierre del mes siguiente. «Empezar» crea o recupera el borrador (`POST /monthly-reports/:enrollmentId`) y abre el detalle. El subtítulo indica cuántas secciones manuales faltan por llenar.
- Si el informe del mes anterior sigue en `draft` después de su corte, aparece junto al del mes en curso (antes el Inicio lo reclamaba y «Reportes» no lo ofrecía). Un borrador vencido dice cuándo venció y que se entregará solo (sacdia-app #342).
- Debajo, el historial agrupado por año (etiqueta con conteo y una tarjeta por año), una línea corta por fila («Entregado el 6 nov»; antes «Enviado») y el chip de estado. Estados de esqueleto, vacío y error con reintento; *pull-to-refresh*.

**Detalle**
- Arriba, `SacStatePanel` con «Paso N de 4» y, al tocarlo, la hoja con los estados: Borrador, Generado, Enviado y Aprobado (con Rechazado en lugar de Enviado cuando aplica). La fecha de entrega sale de `due_date` (`YYYY-MM-DD`, fecha de calendario sin zona que la app muestra tal cual, `monthlyReportDueDate`): el `end_date` del año en el mes de cierre y el día de corte del mes siguiente en los demás. Sin `due_date` cae al día de corte de los pendientes del inicio (`GET /dashboard/pending`) y, sin esa fila, al día 5 (`kMonthlyReportDefaultDueDay`). La app lee `due_date`, no `due_at` (ver sacdia-backend #733, sacdia-admin #349 y sacdia-app #332).
- Con el informe en `draft`: grupo «Lo llenas tú» con las cuatro secciones manuales (reuniones, actividad misionera, servicio y materiales), cada una con «Listo» o «Falta llenar» (tocarla abre esa sección del formulario), y grupo «Se llena solo» con lo que el sistema calcula, a partir de `GET /monthly-reports/preview/:enrollmentId`. El preview ahora lee `auto_calculated`.
- Con el informe generado o posterior: caja 2×2 con miembros, actividades, ingresos y balance del mes (una cifra que falta se escribe en gris «Sin dato») y grupos etiqueta-valor por sección. Con `rejected` se cita el comentario del revisor (`review_comment`) y se vuelve a mostrar el índice de secciones manuales.
- Una sola acción fija abajo según el estado: `draft` → «Llenar lo que falta» (o «Revisar lo que llenaste» si no falta nada); `generated`, `submitted` o `approved` → «Ver PDF» (la app ya no envía: el panel de `generated` dice «Se entrega solo al campo local» y el de `submitted` «Entregado el {fecha} al campo local»; en `development` (PRs sacdia-backend #711, sacdia-app #324 y sacdia-admin #331, mergeados)); `rejected` → «Corregir y reenviar». Cuando la acción principal no es «Ver PDF» y el PDF se puede descargar, hay un icono de PDF en la barra superior. El PDF se descarga con el JWT en el header (nunca en la URL) y se abre en el visor interno.
- La app no genera el informe (`canGenerate` es siempre falso): la generación es del cron o del sistema.

**Datos manuales (`MonthlyReportManualDataFormView`)**: una sección por hoja (reuniones: planeación, padres, consejo de jóvenes, junta de iglesia; actividad misionera: meta de almas, no bautizados, estudios bíblicos, instrucción bíblica semanal, estudios dados, literatura, bautizados del mes y total; servicio: participación del club y servicio a la comunidad; materiales: certificados, folletos y requisitos firmados), con contadores, interruptores y campos de texto.
- **Autoguardado** con 700 ms de espera (`kMonthlyReportAutosaveDelay`) y estados «guardando», «guardado» y «error» (`PATCH /monthly-reports/:reportId/manual-data`). «Listo» y cerrar esperan a que termine el guardado pendiente; si falla, no se cierra sin avisar, y cerrar con cambios sin guardar pide confirmación de descarte. El autoguardado no invalida el detalle ni las listas; eso se hace una sola vez al cerrar.
- Los contadores muestran en gris el valor del mes anterior como pista con el nombre del mes y el valor («{mes}: {valor}»), tomado de la lista por inscripción (`monthlyReportPreviousManualDataProvider`), sin pedir nada nuevo al servidor; sin esa lista no se muestra.
- Campos numéricos vacíos se envían como `0`; campos de texto vacíos como `null`.

**Presentación**: un solo chip y estilo de estado para todos los informes (`MonthlyReportStatusChip`). Los nombres de mes van en minúscula a mitad de frase en es, fr y pt-BR (#267). Fechas y «asistentes» se traducen y formatean con la configuración regional.

**Supervisión territorial** (app #286): Unión y División ven el cumplimiento por club y el PDF de los informes de su territorio desde `/supervision/reports`, con `GET /reports/compliance` y `GET /monthly-reports/admin/list`, en una porción de datos propia. Ver [supervision-territorial.md](supervision-territorial.md).

**Desfase con el backend**: la app modela los estados `approved` y `rejected` (cuatro pasos en el panel), pero el backend solo emite `draft`, `generated`, `submitted` y `closed_undelivered`; `approved` y `rejected` no ocurren hoy. `closed_undelivered` se muestra con el chip «Cerrado sin entregar», sin «Paso N de 4», y el mensaje «Cerrado sin entregar: la inscripción no se validó antes de cerrar el año. Este informe no se generó ni se entregó.» (es, en, fr y pt-BR).

### Señal de uso

Cada vez que un club guarda datos de un mensual (`PATCH /monthly-reports/:reportId/manual-data`), el servicio registra en `audit_logs` el evento `entity_type = 'monthly_report'`, `action = 'MANUAL_DATA_CAPTURED'`, `entity_id` = el informe y `actor_user_id` = quien capturo, despues de guardar (si la captura se rechaza no se registra). Ese evento sustituye al registro HTTP generico de la misma peticion. El puntaje de uso operativo de la carpeta anual lo lee (ver [annual-folders-scoring.md](annual-folders-scoring.md)). En `development` (PRs sacdia-backend #711, sacdia-app #324 y sacdia-admin #331, mergeados).

### Base de datos

- `monthly_reports` - cabecera del informe mensual por matricula + mes + ano
- `monthly_report_manual_data` - bloque one-to-one de datos manuales asociado por `monthly_report_id`
- Relaciones de soporte con `club_enrollments`, `users`, `club_sections`, `clubs`, `club_types`, `churches`, `districts`, `activities`, `finances`, `club_role_assignments` y `users_honors`

## Requisitos funcionales

1. Debe existir a lo sumo un informe por matricula, mes y ano
2. Debe poder verse un preview en vivo antes de congelar el snapshot
3. Solo informes en `draft` deben aceptar actualizacion manual o generacion
4. Solo informes en `generated` pasan a `submitted`; lo hace el sistema al cerrar el mes, no el club
5. El PDF debe generarse desde el snapshot congelado, no desde datos en vivo
6. Debe existir automatizacion para generar informes del mes anterior y durante cierre anual; la captura manual del club ocurre durante el mes actual
7. El informe del mes de cierre del año se entrega en E+1 por el cierre automático; los de inscripciones sin validar quedan `closed_undelivered`
8. Un informe atrasado puede entregarse a mano solo por un rol territorial, con auditoría

## Decisiones de diseno

- **Owner del informe = matricula anual**: el agregado se ata a `club_enrollment_id`, no al club ni a la seccion aislados
- **Unicidad por periodo**: la tupla `(club_enrollment_id, month, year)` evita borradores duplicados
- **Snapshot separado de manual_data**: el auto-calculado congelado vive en `snapshot_data`, mientras la captura humana queda normalizada en `monthly_report_manual_data`. Los campos declarativos de reuniones, actividad misionera y servicio NO deben guardarse como `activities` salvo que correspondan a eventos reales del calendario del club.
- **PDF server-side**: el documento se genera bajo demanda desde backend y no requiere que el cliente componga el reporte

## Gaps y pendientes

- **Drift fuerte en admin**: routing, IDs y payload manual/auto no coinciden con el contrato backend actual
- **App movil**: usa UUID y `snapshot_data`/`manual_data`, captura y edita `draft` y deja la generacion y la entrega al sistema; queda pendiente limpieza de consumers legacy de enrollment numerico (`EnrollmentModel` conserva `enrollmentUuid` junto al `id` entero)
- **Estado no arbitrado mas alla de submitted**: en backend no existen estados `approved` o `rejected` para monthly reports aunque algunos clientes los modelen

## Prioridad y siguiente accion

- **Prioridad**: Media - el backend esta lo bastante completo para documentar y operar, pero los clientes siguen en drift
- **Siguiente accion**: completar admin web y definir, si hace falta, una accion administrativa auditada para reabrir/regenerar reportes
