# Finanzas

**Estado**: IMPLEMENTADO
**Fase 2 (2026-12-10)**: en `development` (sacdia-backend #723, sacdia-app #329, sacdia-admin #342). Historial tras el cierre, mover un movimiento de mes, nuevos filtros y campos de lectura y permiso de eliminar para `assistant-admin`. Ver «Fase 2: historial tras el cierre y mover de mes». Verificado contra el código; la base de Neon no se consultó.

## Descripcion de dominio

El modulo de finanzas gestiona los movimientos economicos de cada club de Conquistadores, Aventureros o Guias Mayores. Los clubes manejan fondos provenientes de cuotas de miembros, ventas de alimentos, donaciones, patrocinios y actividades de recaudacion. Estos ingresos se utilizan para cubrir uniformes, materiales, campamentos, camporees, transporte y actividades formativas.

Cada club tiene su propia contabilidad independiente, con registro de ingresos y egresos categorizados. El sistema ofrece un resumen financiero por club que permite a la directiva (particularmente al tesorero) tener visibilidad del balance general. Los movimientos financieros son filtrables por ano y mes, lo que facilita el cierre contable por periodo eclesiastico.

El campo `balance` del resumen es el **saldo acumulado de toda la historia** del club (o de la seccion) hasta el fin del periodo pedido: el dinero en caja no se reinicia cada ano eclesiastico. Los ingresos y egresos se informan aparte, por periodo (mes, ano o todo). Todo se calcula en tiempo real con los movimientos activos; las fotos de cierre (`finance_period_closings`) ya no se usan para sumar. Decision 2026-11-11.

Las categorias financieras son un catalogo compartido que permite clasificar los movimientos de forma estandar entre clubes. Esto posibilita eventuales reportes consolidados a nivel de campo local o union.

## Que existe (verificado contra codigo)

### Backend (FinancesModule)
- **Controller**: `src/finances/finances.controller.ts`
- **Service**: `src/finances/finances.service.ts`
- **Guards**: JwtAuthGuard, PermissionsGuard, ClubRolesGuard
- **Servicios**: `FinancesService` (movimientos, categorias, resumen), `FinanceAggregationService` (unica fuente de totales), `FinanceReportsService` (por categoria, Excel, vista consolidada), `FinancePeriodService` (cierre mensual y reglas de mes cerrado), `FinanceReminderService` (recordatorio de fin de mes)
- **14 endpoints** (antes la lista decía 12 pero enumeraba 13; el nuevo `GET /finances/:financeId/post-closing-changes` ya está en `development` (sacdia-backend #723, sacdia-app #329, sacdia-admin #342)):
  - `GET /api/v1/finances/categories` — Listar categorias financieras
  - `GET /api/v1/clubs/:clubId/finances/transactions` — Listado paginado de transacciones con `page`, `limit`, `type`, `search`, `startDate`, `endDate`, `sortBy`, `sortOrder`
  - `GET /api/v1/clubs/:clubId/finances` — Listar movimientos financieros del club, paginado (`page`, `limit` hasta 100), con filtros `year`, `month`, `clubTypeId`, `categoryId` y `club_section_id` (seccion exacta; un miembro con alcance de seccion que pide otra recibe 403, una seccion de otro club devuelve lista vacia). En `development` (sacdia-backend #723, sacdia-app #329, sacdia-admin #342): filtros nuevos `type`, `search` y `post_closing`, campos nuevos por fila y `meta.viewer`; la query ya se valida con un DTO y rechaza parametros desconocidos (400)
  - `GET /api/v1/clubs/:clubId/finances/summary` — Resumen financiero del club (ver «Contrato del resumen»)
  - `GET /api/v1/clubs/:clubId/finances/by-category` — Totales por categoria
  - `GET /api/v1/clubs/:clubId/finances/monthly` — Serie mensual de ingresos, egresos y saldo
  - `GET /api/v1/clubs/:clubId/finances/export` — Descarga Excel o PDF
  - `GET /api/v1/finances/overview` — Vista consolidada por club para campo local, union y division
  - `POST /api/v1/clubs/:clubId/finances` — Crear movimiento financiero (roles: director, deputy_director, treasurer, secretary_treasurer; `ClubRoles` de `finances.controller.ts`)
  - `GET /api/v1/finances/:financeId` — Obtener movimiento por ID (en `development` (sacdia-backend #723, sacdia-app #329, sacdia-admin #342): trae `deleted`)
  - `GET /api/v1/finances/:financeId/post-closing-changes` — Historial de cambios del movimiento tras el cierre (en `development` (sacdia-backend #723, sacdia-app #329, sacdia-admin #342))
  - `POST /api/v1/finances/:financeId/evidences` — Subir foto de evidencia del ingreso/egreso (maximo 3 fotos activas por movimiento)
  - `PATCH /api/v1/finances/:financeId` — Actualizar movimiento (en `development` (sacdia-backend #723, sacdia-app #329, sacdia-admin #342): una fecha en otro mes lo mueve a ese mes)
  - `DELETE /api/v1/finances/:financeId` — Desactivar movimiento (borrado logico; permiso `finances:delete`, que tienen `admin` y, en `development` (sacdia-backend #723, sacdia-app #329, sacdia-admin #342), `assistant-admin`)

### Admin
- **Dashboard completo**: Tarjetas resumen (ingresos/egresos/balance), tabla de transacciones con filtros por ano/mes, dialog de creacion/edicion, confirmacion de eliminacion
- Cliente API en `src/lib/api/finances.ts`
- **Consumo verificado**: usa `GET /api/v1/clubs/:clubId/finances`, `GET /summary`, `GET /finances/categories`, `POST /clubs/:clubId/finances`, `GET /finances/:financeId`, `POST /finances/:financeId/evidences`, `PATCH /finances/:financeId`, `DELETE /finances/:financeId`
- El dialog de creacion/edicion permite adjuntar evidencias fotograficas del comprobante, respetando el limite de 3 fotos por movimiento.
- **Filtro actual admin**: el dashboard trabaja sobre la superficie mensual/anual de `GET /api/v1/clubs/:clubId/finances`; no usa hoy el endpoint paginado `/transactions`
- **Rediseno «Libro del club» — en `development` (sacdia-backend #723, sacdia-app #329, sacdia-admin #342)** (2026-12-10):
  - `/dashboard/finances` sin `?club=` y con rol de territorio abre la **tabla de clubes** (`FinancesOverview` + `FinancesClubsTable`, consume `GET /finances/overview`): un renglon de controles (campo local, periodo, busqueda), secciones del club en columna propia con un logo por seccion y su nombre al pasar el cursor, saldo, neto, movimientos y estado del mes. No recuerda el ultimo club visitado. `/dashboard/finances/overview` redirige aqui.
  - El hallazgo del encabezado cuenta los clubes **sin capturar** en el mes abierto (`period_closed === false` y 0 movimientos), porque `missed_months` del backend solo lista meses cerrados.
  - Con `?club=<id>` abre el **libro del club** (`FinancesDashboard`): nombre del club como titulo, secciones en control segmentado, periodo con su estado («abierto» / «cerrado el…»), cinco cifras (saldo inicial, ingresos, egresos, neto, saldo acumulado), tabla de movimientos con filtros de tipo, categoria y busqueda, suma al pie y desglose por categoria.
  - Tocar un movimiento abre su **hoja** (`MovementSheet`, 520 px): datos, quien capturo y modifico, «Cambios tras el cierre» (`GET /finances/:financeId/post-closing-changes`) y evidencias.
  - **Mes cerrado**: un Campo Local lo ve en solo lectura y puede agregar fotos; `admin`, `assistant-admin` y `super-admin` (`viewer.can_write_closed_period`) corrigen o eliminan con una «Nota de cierre» obligatoria de 5 a 500 caracteres. El formulario dice en que mes se guarda el movimiento y avisa cuando la fecha lo mueve de mes.
  - Crear y editar siguen siendo modal sobre el listado (rutas interceptadas); eliminar pide confirmacion.

### App Movil
- **Superficies principales**: `FinancesView`, `AddTransactionSheet`, `TransactionDetailView`, `AllTransactionsView`
- Consume el listado mensual (`GET /clubs/:clubId/finances`), resumen (`GET /summary`), CRUD, categorias y el listado paginado `GET /clubs/:clubId/finances/transactions`
- Soporta filtros por ano/mes en la vista principal
- El monto se escribe en pesos enteros: un importe con centavos se rechaza, no se recorta (sacdia-app #342)
- El PDF que se exporta desde la app nombra la sección exportada; «Todas las secciones» solo aparece cuando no se filtró por sección (sacdia-backend #766, sacdia-app #342)
- En `development` (sacdia-backend #723, sacdia-app #329, sacdia-admin #342): al editar un movimiento, cambiar la fecha a otro mes avisa antes de guardar (`TransactionMonthMoveNotice`) y la fecha ahora SI se envia al guardar, solo cuando cambio respecto a la guardada (antes la edicion nunca la enviaba y se perdia). Tras guardar se invalidan todos los meses en cache
- Soporta busqueda, filtro por tipo, rango de fechas, orden y paginacion infinita en la vista completa de transacciones
- Muestra resumen financiero (balance, total ingresos, total egresos)
- CRUD completo de transacciones desde la app, incluyendo eliminacion con confirmacion via AlertDialog en la vista de detalle
- Permite adjuntar hasta 3 fotos de evidencia por ingreso o egreso desde el formulario y visualizarlas en el detalle con visor interno.

### Base de datos
- `finances` — Movimientos financieros (ingresos/egresos por club). `active` ahora es `true` por defecto (migracion `20261111140000_finances_active_default_true`); antes era `false` y solo el servicio lo corregia al crear
- `finance_period_closings` — Foto historica de cada mes cerrado por club (la escribe el cron del dia 1). Ya no se usa para calcular totales; sigue sirviendo para saber si un mes esta cerrado y para el puntaje del ranking
- `finance_evidence_files` — Fotos de evidencia asociadas a movimientos financieros
- `finance_post_closing_changes` — Historial de solo insercion de altas, correcciones y eliminaciones hechas con un mes cerrado implicado (migracion `20261210120000_finance_post_closing_changes`; en `development` (sacdia-backend #723, sacdia-app #329, sacdia-admin #342)). Ver «Fase 2»
- `finances_categories` — Catalogo de categorias de movimientos financieros

## Requisitos funcionales

1. Solo roles de tesorero, secretario-tesorero, director o `deputy_director` deben poder crear movimientos financieros
2. Cada movimiento debe registrar: monto, tipo (ingreso/egreso), categoria, descripcion, fecha
3. El sistema debe calcular y exponer un resumen financiero por club (balance, total ingresos, total egresos)
4. Los movimientos deben ser filtrables por ano y mes
5. Los movimientos deben poder desactivarse (soft delete) sin perder datos historicos
6. Las categorias financieras deben ser un catalogo compartido entre clubes
7. El panel admin debe permitir gestion y supervision financiera de los clubes
8. El resumen financiero debe actualizarse en tiempo real conforme se registran movimientos
9. Cada ingreso o egreso puede tener hasta 3 fotos de evidencia; las fotos no modifican saldos ni reabren periodos cerrados

## Decisiones de diseno

- **Autorizacion por rol de club**: La creacion de movimientos esta restringida a `director`, `deputy_director`, `treasurer` y `secretary_treasurer` mediante `ClubRolesGuard`
- **Soft delete**: Los movimientos se desactivan; esto implica que el resumen financiero debe considerar solo registros activos
- **Evidencias separadas por dominio**: Las fotos de soporte financiero viven en `finance_evidence_files`, con FK a `finances` y al usuario que sube el archivo. Se almacenan en R2 bajo el alias `EVIDENCE_FILES` y se sirven con URLs firmadas de corta duracion.
- **Categorias compartidas**: Las categorias financieras son globales, no por club, permitiendo estandarizacion
- **Resumen con saldo acumulado de toda la historia**: reemplaza al saldo arrastrado del ano eclesiastico (ver F1 y F2 abajo)
- **Doble superficie de lectura**: `GET /clubs/:clubId/finances` resuelve la vista mensual/anual del dashboard y `GET /clubs/:clubId/finances/transactions` cubre busqueda, filtros avanzados y paginacion server-side
- **Filtrado temporal**: Los filtros por ano/mes se aplican a nivel de query, no como entidades separadas
- **Ranking anual mide movimientos antes del cierre**: el cierre mensual es automático (cron día 1, 00:00 `America/Mexico_City`; el mes de cierre del año lo cierra el cierre de año), así que `finance_compliance` ya no puntúa la fecha del cierre. Un mes suma si el club tiene cierre y al menos un movimiento activo, de una sección del club, creado antes de `closed_at`. Puntaje = meses que suman / 12. Los movimientos creados después del cierre (solo admin) no cuentan. El desglose del ranking expone `months_with_movements`, `months_total` y `missed_months` (meses cerrados sin movimiento previo); `deadline_day` desaparece y `ranking.finance_closing_deadline_day` ya no se usa.

## Decisiones 2026-11-11

- **F1 Saldo = acumulado de toda la historia.** El dinero en caja no se reinicia con el ano eclesiastico. `balance` = suma de todos los ingresos menos todos los egresos activos hasta el fin del periodo. Los ingresos y egresos del periodo se informan por separado.
- **F2 Una sola agregacion.** `FinanceAggregationService` calcula en vivo, desde movimientos activos, `income`, `expenses`, `net`, `movements` y `balance` para un club completo o una seccion. Lo usan el resumen del club, el informe mensual, el trimestral y el anual (estos dos por seccion desde 2026-12-07), asi que siempre coinciden. Las fotos de cierre ya no entran en los totales. Informes: `finances.balance` sigue siendo el neto del periodo y se agrego `finances.total_balance` (saldo acumulado al fin del periodo) en trimestral y anual; el mensual ya lo tenia.
- **F3 Mes cerrado exige motivo.** Crear, editar o eliminar un movimiento de un mes cerrado solo lo puede hacer super-admin, admin o assistant-admin (este actúa como admin, decisión 2026-11-05; `FinancePolicy` ya los mantiene en su territorio), y debe llevar `post_closing_note` (5 a 500 caracteres, sin espacios al inicio y al final). Sin nota: `400 FINANCE_CLOSED_PERIOD_NOTE_REQUIRED`; sin rol: `403 FINANCE_PERIOD_CLOSED`. Eliminar recibe la nota en el body `{ "reason": "..." }` o en `?reason=` (el body gana). Los movimientos viejos sin seccion (la FK pasa a `NULL` si se borra la seccion) no se pueden ligar a un club: `FinancePolicy` responde `403 GUARD_CLUB_SCOPE_REQUIRED` a cualquiera, super-admin incluido, al leerlos, editarlos o eliminarlos. El resumen del mes pedido y cada movimiento (listado y detalle) traen `period_closed`.
- **F4 Sin historial de cierres.** No se reabre un mes. Cada modificacion posterior al cierre guarda su nota en el propio movimiento (`post_closing_note`, solo la ultima); el borrado es logico (`active = false`). Hasta 2026-12-09 no habia historial dedicado; el historial por movimiento (`finance_post_closing_changes`) ya está en `development` (sacdia-backend #723, sacdia-app #329, sacdia-admin #342), ver «Fase 2». Decision de producto (2026-12-10): un movimiento que sale de un mes cerrado no deja rastro en la vista de ese mes; su historial viaja con el y se consulta en el movimiento, en su mes nuevo.
- **F5 Exportar a Excel o PDF.** `GET /clubs/:clubId/finances/export?year=&month=&club_section_id=&format=xlsx|pdf`; sin `month` exporta el ano completo; `format` es opcional (por defecto `xlsx`, otro valor responde 400). Archivo `finanzas-<club>-<periodo>.xlsx|pdf` (nombre ASCII). Con `format=pdf` el PDF carta («Reporte de finanzas») sigue el diseno aprobado: encabezado de marca (logos de SACDIA y de la IASD), periodo con su rango de fechas, recuadro con club, seccion o «Todas las secciones», Campo local y fecha de generacion (hora de Ciudad de Mexico), etiqueta «Mes cerrado el <fecha>» si aplica, resumen (saldo acumulado al fin del periodo, ingresos, egresos, neto y saldo anterior), «Por categoria» en dos columnas con barras y porcentaje, tabla «Movimientos» (empieza en la primera pagina, repite encabezado con «Continuacion» y muestra la nota de cierre bajo la descripcion), «Responsables» (director(a) y todos los tesoreros vigentes por seccion, uno por linea; si no hay, los secretarios-tesoreros; «—» si esta vacante; sacdia-backend #766), nota «Reporte generado por <nombre> (<rol>)» al pie de la ultima pagina y pie con logo y «Pagina X de Y»; si falta un logo se genera sin el; ambos formatos salen de la misma consulta. Hoja «Movimientos» (Fecha, Seccion, Tipo, Categoria, Descripcion, Monto, Registro, Evidencias, Nota de cierre) y hoja «Resumen» (ingresos, egresos, neto, saldo acumulado, movimientos). Maximo 20 000 filas. Mismo permiso y alcance que el listado. Cada usuario puede pedir 12 exportaciones por minuto (despues, 429) y cada proceso de la API genera una a la vez: las demas esperan su turno, para que el pico de memoria no se multiplique (sacdia-backend #770).
- **F6 Por categoria.** `GET /clubs/:clubId/finances/by-category?year=&month=&club_section_id=` devuelve ingresos y egresos por categoria, de mayor a menor, con el nombre traducido al idioma de la peticion.
- **F6b Serie mensual.** `GET /clubs/:clubId/finances/monthly?from=YYYY-MM&to=YYYY-MM&club_section_id=` devuelve `{ club_id, club_section_id, from, to, items }` con un item por mes `{ year, month, income, expenses, net, balance }` (pesos enteros; `balance` = saldo acumulado de todos los tiempos al cierre del mes; los meses sin movimientos van en cero para que la grafica sea continua). `to` por defecto es el mes actual; sin `from` arranca en el mes del primer movimiento activo (sin movimientos: `items: []`, `from`/`to` nulos). Maximo 120 meses y `from <= to`, si no `400 VALIDATION_FAILED`. Misma resolucion de club/seccion y mismo permiso que `by-category`; una sola consulta SQL (`FinanceAggregationService.aggregateMonthlySeries`) mas otra para el primer movimiento. Lo usa la grafica de la app para 3M, 6M, 1A y Todo.
- **F7 Vista consolidada.** `GET /finances/overview?local_field_id=&year=&month=&page=&limit=`. Permiso `finances:read` sobre recurso `global`; el servicio exige un rol global (no el rol base) que lleve `finances:read` y filtra los clubes por el territorio del rol (campo local, union, division; admin segun su territorio; super-admin ve todo). Un tesorero de club no tiene rol global y recibe 403. `local_field_id` se valida contra el territorio. Por club: ingresos, egresos, neto, saldo acumulado, movimientos, meses sin movimientos (meses cerrados del ano sin movimiento previo al cierre, misma regla del ranking via `FinanceScoreService.getMonthsStatus`) y fecha del ultimo movimiento. Los totales cubren todos los clubes del territorio; la lista pagina de 100 en 100.
- **F8 Pagos aislados de finanzas.** Los pagos de cuota anual, camporee y seguros siguen en sus propios modulos y no generan movimientos en finanzas del club. Si el club quiere reflejarlos, el tesorero los registra a mano.
- **F9 Sin presupuesto.** No se agrega presupuesto por categoria ni por ano en esta revision.
- **F10 Recordatorio de fin de mes.** El dia 25 a las 10:00 (America/Mexico_City) el job `finance-month-end-reminder` avisa (push y bandeja, fuente `finances:reminder`, categoria recordatorios) al tesorero, secretario-tesorero y director de cada seccion activa sin movimientos activos del mes en curso. Titulo «Registra tus movimientos del mes»; cuerpo «{Club} ({seccion}) aun no tiene movimientos de {mes}. Se cierra automaticamente el dia 1.». Datos de la notificacion: `{ type: 'finances_reminder', club_section_id, year, month }` (todos texto). No repite: si la seccion ya recibio el aviso este mes (registro en `notification_logs`), se omite. Respeta las preferencias de notificacion del usuario. En la app, tocar el push o el aviso abre Finanzas de la seccion del aviso: si es otra seccion en la que la persona tiene una asignacion activa, la app cambia primero a esa seccion, igual que con las solicitudes de ingreso (sacdia-app #333); sin esa asignacion abre la seccion activa. Ver `docs/features/cron-automation.md`.

### Contrato del resumen (`GET /clubs/:clubId/finances/summary`)

Query: `year`, `month`, `club_section_id` (opcional; un miembro de seccion solo puede pedir la suya, otra da 403; una seccion de otro club da 404).

| Campo | Significado |
|---|---|
| `total_income`, `total_expense`, `net`, `movement_count` | Solo el periodo pedido: el mes si hay `year`+`month`, el ano si hay solo `year`, todo si no hay nada. **Cambio**: con `year`+`month` antes eran acumulados del ano eclesiastico |
| `balance` | Saldo acumulado de toda la historia hasta el fin del periodo. **Cambio**: antes era el acumulado del ano eclesiastico |
| `year_income`, `year_expenses` | Acumulado del ano eclesiastico hasta el mes pedido (lo que antes eran `total_*`). Sin `year`+`month` igualan a los totales del periodo |
| `period_closed` | `true` si el mes pedido esta cerrado; `null` si no se pidio un mes |
| `period_closed_at` | En `development` (sacdia-backend #723, sacdia-app #329, sacdia-admin #342). ISO de cuando se cerro el mes pedido; `null` si esta abierto o no se pidio mes |
| `ecclesiastical_year` | En `development` (sacdia-backend #723, sacdia-app #329, sacdia-admin #342). `{ year_id, name, start_date, end_date }` del ano eclesiastico que contiene el mes pedido (el que usa `year_income`/`year_expenses`); `null` sin `year`+`month` o si no existe. `name` sale de `ecclesiasticalYearName()` |
| `viewer.can_write_closed_period` | En `development` (sacdia-backend #723, sacdia-app #329, sacdia-admin #342). `true` si quien consulta es `admin`, `assistant-admin` o `super-admin` (los unicos que escriben en mes cerrado); permite al cliente saberlo antes de intentar |

## Fase 2: historial tras el cierre y mover de mes

**En `development` (sacdia-backend #723, sacdia-app #329, sacdia-admin #342)**: sacdia-backend (migraciones `20261210120000`, `20261210121000` y `20261210122000`; la tercera es de ordenes de pago) y sacdia-app. Decisiones de producto 2026-12-10. Verificado contra el codigo: `finances.service.ts`, `finance-period.service.ts`, `finance-post-closing-history.ts`, `finance-reports.service.ts`.

- **G1 Eliminar movimientos.** `admin` ya tenia `finances:delete` (bloque «Admin deletes held by territorial roles» del seed y migraciones `20261030140000` y `20261102130000`); `assistant-admin` lo recibe con `20261210121000_finance_delete_and_order_readers` (idempotente; el seed lo repite en un bloque final «Finance delete and payment order readers»). En mes cerrado escribir (crear, corregir, eliminar) sigue siendo solo de `admin`, `assistant-admin` y `super-admin`, con nota de 5 a 500 caracteres reales (cuenta code points, no unidades UTF-16). Eliminar un movimiento ya eliminado, o editarlo, responde `404 FINANCE_TRANSACTION_NOT_FOUND`.
- **G2 Historial.** Tabla `finance_post_closing_changes`, solo insercion: una fila por alta (`create`), correccion (`update`) o eliminacion (`delete`) hecha con al menos un mes cerrado implicado. Guarda movimiento, club, seccion (foto, sin FK), periodo antes y despues (`from_*`, `to_*`), `closed_periods` (`[{year, month, closed_at}]`), nota (CHECK de 5 a 500 caracteres), `changes` (`{campo: {from, to}}` de `amount`, `description`, `finance_category_id`, `finance_date`, `year`, `month`; en `delete` `{active: {from: true, to: false}}`; en `create` el valor inicial con `from: null`) y quien lo hizo. Las ediciones en mes abierto no se registran, y una correccion sin cambio real de valores tampoco. `post_closing_note` se sigue escribiendo igual (la app lo lee como `notes`).
- **G3 Ruta del historial.** `GET /finances/:financeId/post-closing-changes` (`finances:read`, recurso `finance`, misma `FinancePolicy`), mas reciente primero; funciona tambien con movimientos eliminados. Cada elemento: `id` (texto), `action`, `created_at`, `actor { user_id, name }`, `note`, `from_period`, `to_period`, `closed_periods`, `changes`.
- **G4 Eliminados tras el cierre.** `GET /clubs/:clubId/finances?post_closing=deleted` lista los movimientos con `active = false` que tienen una fila `delete`; `post_closing=changed` lista los activos con al menos una fila de historial; sin el parametro solo salen los activos. Los eliminados no entran en ninguna cifra (resumen, consolidado, informes, exportacion ni puntaje filtran por movimientos activos). Un eliminado con el mes abierto no deja historial y no se lista.
- **G5 Mover de mes.** En `PATCH /finances/:financeId`, si `finance_date` cae en otro mes calendario que la fecha guardada, `year` y `month` pasan a los de la fecha nueva. Se valida el cierre del periodo de origen y del de destino; si cualquiera esta cerrado aplica la regla de G1 y queda una fila `update`. Si la fecha cambia dentro del mismo mes (o no llega) el periodo no cambia, aunque `create` permita a proposito un `year`/`month` distinto de la fecha. La respuesta trae `period_closed` del periodo final.
- **G6 Concurrencia.** Cada escritura (crear, corregir, eliminar) toma un candado de transaccion por periodo, `pg_advisory_xact_lock(hashtext('finance-period:<club>:<year>:<month>'))`, en orden ascendente de periodo para que dos movimientos en sentido contrario no se bloqueen entre si. El cierre mensual (`closeMonthForClub`) toma el mismo candado: una escritura validada como abierta termina antes de la foto de cierre o espera y ve el cierre.
- **G7 Lecturas.** `GET /clubs/:clubId/finances` suma por fila `created_by_name`, `modified_by_name`, `evidence_count`, `period_closed_at`, `post_closing_change_count`, `deleted` y `deletion { deleted_at, deleted_by_name, note }` (solo con `post_closing=deleted`), y `meta.viewer.can_write_closed_period`. Filtros nuevos `type` (`income|expense`), `search` (descripcion o nombre de categoria, hasta 200 caracteres) y `post_closing`. La query pasa por `FinanceListQueryDto` y, como la validacion global usa `forbidNonWhitelisted`, un parametro desconocido responde 400. `GET /summary` suma `period_closed_at`, `ecclesiastical_year` y `viewer` (ver «Contrato del resumen»). `GET /finances/overview` suma por club `sections` (`club_section_id`, `club_type_id`, `club_type_name`, `active`), `period_closed` (solo con `month`; `null` sin mes), `period_closed_at` y `closed_months` (meses cerrados del ano). `GET /finances/:financeId` suma `deleted`.

### Riesgos conocidos fuera de esta fase

- El cierre mensual corre a las 00:00 del dia 1 en `America/Mexico_City` (`@Cron('0 0 1 * *')` con la zona eclesiástica) y cierra el mes anterior calculado en esa zona: un movimiento capturado el ultimo dia del mes en Mexico todavia entra en el mes que se cierra. Antes corria en UTC y cerraba la tarde del ultimo dia. El mes de cierre del año eclesiástico no lo cierra este cron: lo cierra el paso `finance_period` del cierre de año (ver [cierre-anual.md](cierre-anual.md)).
- Mover movimientos entre meses cerrados puede cambiar el puntaje anual de finanzas (el puntaje cuenta meses con cierre y al menos un movimiento creado antes de `closed_at`). Pendiente de resolver; no se documenta solucion.

## Gaps y pendientes

- **Sin cierre manual**: el cierre mensual es solo automático (decisión 2026-11-11); no hay endpoint para que el club cierre un mes
- **Sin tendencias ni comparativas entre periodos** (la exportacion a Excel y PDF y el desglose por categoria ya existen)
- **Vista consolidada sin cache**: `GET /finances/overview` calcula en cada llamada (una consulta agrupada y una consulta por club de la pagina para los meses sin movimientos)
- **Movimientos sin seccion**: los viejos sin `club_section_id` no entran en ningun total de club; hay que ligarlos a una seccion con un script de datos (hoy solo admin los puede tocar, con nota)
- **Recordatorio sin interruptor**: el aviso del dia 25 no tiene un parametro de sistema para apagarlo; solo las preferencias de cada usuario
- **Auditoría limitada**: los movimientos registran `created_by` (UUID, NOT NULL) y `modified_by_id` (UUID, nullable, FK a users). En `development` (sacdia-backend #723, sacdia-app #329, sacdia-admin #342): las altas, correcciones y eliminaciones en mes cerrado quedan en `finance_post_closing_changes`; las ediciones en mes abierto siguen sin historial y no se usa `audit_logs`
- **Sin presupuesto**: no hay modelo para definir presupuestos anuales por categoría y comparar ejecución vs presupuesto

## Estado de implementacion

- **Prioridad**: Funcional — backend, admin y app implementados; los gaps abiertos están en la sección anterior
