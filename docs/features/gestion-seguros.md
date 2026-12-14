# Gestion de Seguros (Insurance)

**Estado**: IMPLEMENTADO (modelo anual en `development` desde sacdia-backend PR #664, sacdia-app PR #260 y sacdia-admin PR #307)
**Seguros V2 «Cobertura por club» (2026-12-11)**: en `development` (sacdia-backend #727, sacdia-admin #346). Lecturas territoriales de cobertura, configuración anual por Campo Local y panel reorganizado. Ver «Seguros V2: cobertura por club»

## Descripcion de dominio

El seguro institucional cubre a las personas de una sección de club (miembros y directiva) en actividades de riesgo: campamentos, caminatas, orden cerrado y camporees. Desde la decisión de producto del 2026-11-17 el seguro es **anual por año eclesiástico y uno por persona**: lo cobra el Campo Local, el Campo Local fija el precio de cada año (`insurance_cycle_configs`) y la cobertura dura hasta el `ecclesiastical_years.end_date` del ciclo (no 12 meses desde el pago). La cobertura pertenece al club: si el titular se va, la directiva de la sección la reasigna directamente.

## Modelo anual

### Reglas

- **Pago**: el director emite una orden de pago (`POST /insurance/payment-orders`) que nombra beneficiarios (miembros **y** directiva de la sección), paga al Campo Local (caja, pastor de distrito o transferencia), sube el comprobante y el Campo Local aprueba (maker-checker). Detalle de la orden en [ordenes-de-pago.md](ordenes-de-pago.md).
- **Vigencia**: `valid_until` = `end_date` del año eclesiástico del ciclo. Emitir sobre un ciclo cuyo año ya terminó responde 400 `FIELD_PAYMENT_ORDER_CYCLE_INVALID` (`cycle_year_ended`).
- **Una cobertura por persona y año**: nadie puede estar cubierto dos veces en el mismo año eclesiástico (en cualquier sección, club o Campo Local), ni figurar en dos órdenes vivas o pagadas del año (`ISSUED`, `PROOF_SUBMITTED`, `PROOF_REJECTED`, `APPROVED`). Las líneas de orden de seguro guardan `purpose_ref_id` = id del año eclesiástico para sostener la regla. Si se viola: 409 `FIELD_PAYMENT_ORDER_DUPLICATE_BENEFICIARY` con `data.conflicts[]` (`user_id`, `name`, `reason` = `already_covered` | `in_live_order`, `section_name`, `club_name`, `folio`, y `valid_until` u `order_status` según el caso). Una orden `APPROVED` cuya cobertura se reasignó ya no cuenta: la reasignación libera el `active_guard` de la línea del titular anterior (en `development`, sacdia-backend #730).
- **Sin flag para seguros**: la emisión de órdenes de seguro ya no depende de `field_payment_orders_v1` (el flag solo rige camporees).
- **Cobertura** siempre significa una `insurance_assignments` `ACTIVE`; `member_insurances` es solo el puente que usa camporees (se hace upsert al aprobar y se mueve al reasignar).

### Reasignación directa

`POST /insurance/reassignments` (permiso `insurance:create`) la ejecuta de inmediato la directiva de la sección; no pasa por el Campo Local. La fila de `insurance_reassignment_requests` se guarda `APPROVED` (revisor = actor) solo como auditoría. Condiciones (400 `INSURANCE_REASSIGNMENT_INVALID` con `reason`): cobertura `ACTIVE` de un miembro y vigente (`assignment_not_active_member`, `assignment_expired`, `assignment_not_current_year`), titular distinto del destino (`same_user`), **el titular ya salió del club** (`holder_still_in_club`), destino activo en la misma sección (`destination_not_in_section`) y sin cobertura ni orden viva del año (409 `DUPLICATE_BENEFICIARY`). Mueve el assignment, registra el movimiento `REASSIGNED`, mueve el puente `member_insurances` y libera el `active_guard` de la línea pagada (`APPROVED`) del titular anterior en ese año: si vuelve a la sección, se le puede emitir otra orden de seguro (decisión del 2026-12-14, sacdia-backend #730). La orden original sigue `APPROVED`. `approve` y `reject` quedan solo para filas `PENDING` heredadas. `GET /insurance/reassignments` ahora incluye `from_user_name`, `to_user_name`, `requested_by_name` y `reviewed_by_name`.

### Endpoints nuevos (`insurance-coverage.controller.ts`)

Ambos con `insurance:read` sobre `club_section`.

- `GET /club-sections/:sectionId/insurance/overview` -> `data`: `year` (`ecclesiastical_year_id`, `label`, `start_date`, `end_date`) o `null`; `cycle` (`insurance_cycle_config_id`, `unit_cost`, `purchase_deadline`, `currency`) o `null`; `counts` (`total`, `covered`, `in_process`, `uninsured`); `free_coverages_count`; `people[]` con `user_id`, `name`, `picture`, `role_label`, `is_staff`, `status` (`covered` | `in_order` | `in_review` | `proof_rejected` | `uninsured`), `coverage` (`source` = `paid_here` | `paid_elsewhere` | `reassigned`, sección/club de pago, folio, `approved_at`, `valid_until`, datos de reasignación) y `active_order` (`order_id`, `folio`, `status`, `expires_at`).
- `GET /club-sections/:sectionId/insurance/free-coverages` -> `data: { count, items[] }`; cada item trae `insurance_assignment_id`, `holder`, `valid_until`, `order_id`, `order_folio` y `left_at`: coberturas vigentes cuyo titular ya no está en el club (reasignables).

### Seguros V2: cobertura por club

**En `development` (sacdia-backend #727, sacdia-admin #346).** Decisiones de producto 2026-12-11. Contrato de cada ruta en [ENDPOINTS-LIVE-REFERENCE.md](../api/ENDPOINTS-LIVE-REFERENCE.md); verificado contra `insurance-coverage.controller.ts`, `insurance-coverage-territory.service.ts`, `insurance-coverage-scope.ts`, `insurance-annual-config.controller.ts` y `insurance-annual-config.service.ts`.

- **Lecturas territoriales** (`insurance:read`): `GET /insurance/coverage` (portada: `viewer`, `year`, `totals`, `local_fields[]` con precios, fecha límite y si tiene instrucciones de pago, y `clubs[]` con sus secciones y conteos), `GET /insurance/coverage/people?search=` (búsqueda de personas del territorio: nombre sin distinguir acentos ni mayúsculas, de 2 a 100 caracteres, máximo 20 resultados, una fila por persona) y `GET /clubs/:clubId/insurance/overview` (detalle de un club: una entrada por sección con su gente, los seguros libres del club y las reasignaciones ejecutadas del año vigente, de la más reciente a la más antigua). Solo el año eclesiástico vigente; sin año, los conteos van en cero.
- **Alcance de las tres lecturas.** Misma escalera que la cola de órdenes: acceso global (super-admin sin Campo Local) ve todo; revisor con Campo Local, su Campo; lector territorial de nivel `local_field`, `union` o `division`, su territorio; territorio `unconfigured` responde 403 `ADMIN_USER_SCOPE_MISSING`; cualquier otro (pastor, coordinadores y roles de club) responde 403 `INSURANCE_COVERAGE_SCOPE_FORBIDDEN`. `local_field_id` solo recorta dentro del territorio. Solo cuentan Campos Locales y clubes activos.
- **Un solo clasificador de personas.** El estado de cada persona (`covered` | `in_order` | `in_review` | `proof_rejected` | `uninsured`) sale del mismo clasificador (`InsuranceCoverageService`) en la sección, el club y el agregado, así que no pueden discrepar. `GET /club-sections/:sectionId/insurance/overview` suma, de forma aditiva, `active_order.proof_submitted_at` y `coverage.classification` (`ORDINARY` | `EXTRAORDINARY`, de la compra confirmada; `null` en cobertura heredada).
- **Configuración anual por Campo Local** (`insurance:configure`): `GET|PUT /insurance/annual-config`. El producto de seguro queda oculto: un producto `GENERAL` + `FIXED_MONTHS` por Campo Local (el activo de menor id; si no existe, el `PUT` crea «Seguro anual» de 12 meses). El `PUT` recibe `purchase_deadline` y `prices[]` (`club_type_id`, `unit_cost`), hace upsert del ciclo anual de cada tipo de club enviado y aplica la misma fecha límite a todos los ciclos del Campo en el año; los tipos no enviados no se tocan. Todo en una transacción. Si algún ciclo del Campo ya tiene una compra `CONFIRMED` y la fecha cambia, responde 409 `INSURANCE_CYCLE_DEADLINE_LOCKED` y no escribe nada; sin año eclesiástico vigente, 409 `INSURANCE_ANNUAL_CONFIG_NO_YEAR`. El precio sigue editable con pagos aprobados y solo aplica a órdenes nuevas. La respuesta trae `deadline_locked`, `paid_people_count` por tipo de club (personas cubiertas por órdenes aprobadas de ese ciclo), `has_payment_instructions` y `multiple_products` (más de un ciclo activo para el mismo año y tipo de club: cuenta el de menor id, como el resumen). Quién configura sale de la misma regla que `InsuranceConfigScopeResolver`, sin lanzar error, y llega en `viewer.can_configure` de `GET /insurance/coverage`.
- **Los endpoints de productos y ciclos siguen**, pero el panel ya no los llama.
- **Coordinadores fuera.** `zone-coordinator` y `general-coordinator` pierden `insurance:read` (bloque del seed `role-permissions.seed.sql` y migración `20261211120000_remove_coordinator_insurance_read`, solo DML e idempotente; aplicada en las ramas `development` y `staging` de Neon el 2026-12-13 y en `production` el 2026-12-14). Nada en la API ni en la app dependía de ese permiso para esos roles: `GET /insurance/expiring` usa un guard de roles, no el permiso.
- **Códigos de error nuevos**: 403 `INSURANCE_COVERAGE_SCOPE_FORBIDDEN`, 409 `INSURANCE_ANNUAL_CONFIG_NO_YEAR`.
- **Lo que el panel nunca hace desde Seguros**: emitir órdenes, subir o mostrar comprobantes, aprobar o rechazar, ni reasignar. Eso vive en Órdenes de pago y en la app.

### Pendientes del dashboard

`GET /dashboard/pending` agrega, solo para quien tiene `field-payment-orders:create` y si el Campo Local tiene ciclo activo: `uninsured_members` (`count`, `due_date` = `purchase_deadline`, `days_left`; `warning` hasta el plazo inclusive, `urgent` después) y `free_insurance` (`count`, `info`).

### Avisos de plazo

Desde el 2026-12-14 (sacdia-backend #732, sacdia-app #331), el job `insurance-deadline-reminder` avisa por push y bandeja (categoría «Recordatorios», sin correo) de la fecha límite de compra (`purchase_deadline`) de cada ciclo del año eclesiástico vigente. Corre cada hora y envía a las 10:00 en la zona horaria del ciclo.

- **A la sección**: director, secretario, tesorero y secretario-tesorero de cada sección activa del Campo Local y tipo de club del ciclo que tiene miembros sin seguro. Los que están en una orden en proceso no cuentan. Cuatro momentos: 30 días antes, 7 días antes, el día del plazo y el día siguiente (uno solo; después no hay más).
  - Títulos: «Seguros: faltan 30 días», «Seguros: faltan 7 días», «Seguros: hoy vence el plazo», «Seguros: venció el plazo».
  - Texto: «Club Orión · Conquistadores tiene 6 miembros sin seguro.» más la fecha límite (30 y 7 días), las coberturas libres para reasignar (solo a 7 días y si hay), «Desde mañana, las compras serán extraordinarias.» (el día) o «Las compras ahora son extraordinarias.» (el día siguiente).
  - Fuente `insurance:deadline_reminder:d30|d7|d0|after`; datos `{ type: 'insurance_deadline_reminder', club_section_id, year, moment }`. En la app abre Seguros de la sección del aviso (push y bandeja), salvo actuando por un menor o con cuenta limitada. Si el aviso es de otra sección en la que la persona tiene una asignación activa, la app cambia primero a esa sección, igual que con las solicitudes de ingreso (sacdia-app #333); sin esa asignación abre la sección activa.
- **Al Campo Local**: a 7 días, un resumen a cada `director-lf` y `assistant-lf` de ese campo: «Seguros del campo: faltan 7 días» con secciones y miembros sin seguro. Fuente `insurance:deadline_summary`; datos `{ type: 'insurance_deadline_summary', local_field_id, year }`. En la app abre el detalle del aviso; el desglose por club está en el panel (Seguros › Cobertura por club).
- **Sin repetir**: se omite la sección o persona que ya tiene un `notification_logs` de la misma fuente desde 40 días antes del plazo.
- Todas las coberturas vencen juntas al cerrar el año eclesiástico, así que no hay aviso de vencimiento por cobertura.
- Detalle del job en [cron-automation.md](cron-automation.md).

### Retirado

- `POST /users/:memberId/insurance` y `PATCH /insurance/:insuranceId` responden siempre 409 `FIELD_PAYMENT_ORDER_LEGACY_DISABLED`. Ya no hay alta manual (póliza, aseguradora y fechas libres).
- Compras por cantidad: las 7 rutas (`/club-sections/:sectionId/insurance/purchases` (`POST` y `GET`) y `/insurance/purchases/:purchaseId` con `/proof`, `/confirm`, `/reject` y `/reverse`) se quitaron con su controlador y su servicio (sacdia-backend #731, 2026-12-14) y responden 404. No quedaba ninguna compra por cantidad en las tres ramas de Neon. Las tablas `insurance_purchases` e `insurance_coverage_slots` se conservan: la aprobación de cada orden de seguro escribe en ellas.
- Admin: la página «Por vencer» y el formulario/diálogo de alta, edición y borrado de seguros.
- App: el registro manual de seguros.
- Las lecturas `GET .../members/insurance`, `GET /users/:memberId/insurance` y `GET /insurance/expiring` siguen en backend.

### Superficies

- **Admin** (Seguros V2, en `development` (sacdia-backend #727, sacdia-admin #346)): el menú Seguros tiene «Cobertura» y «Configuración». Todo es de solo lectura salvo el precio y la fecha límite.
  - **Cobertura** (`/dashboard/insurance`, pantalla `insurance-by-section`, `insurance:read`) reemplaza a «Por sección»: portada por club y por Campo Local, búsqueda de personas del territorio y detalle de club en `/dashboard/insurance/clubs/[clubId]` (un grupo por sección, seguros libres e historial de reasignaciones; `?person=<user_id>` abre la hoja de esa persona). Los enlaces viejos `?club=&section=` redirigen al detalle del club.
  - **Seguro {año}** (`/dashboard/insurance/config`, pantalla `insurance-config`, `insurance:read` para entrar): quien configura (`viewer.can_configure`: `director-lf`, `assistant-lf`, `admin` con Campo Local anclado y `super-admin`) fija el precio por tipo de club y una fecha límite de su Campo; el super-admin sin Campo propio elige el Campo en la tabla «Precio por campo». Unión, división, `admin` sin Campo y `assistant-admin` ven «Precio por campo» en solo lectura (precio, fecha límite y si el Campo tiene instrucciones de pago; no muestran datos bancarios). La hoja avisa «N personas pagaron $X; el nuevo precio aplica a órdenes nuevas» y, antes de guardar, que la fecha límite deja de moverse con el primer pago aprobado. Pasada la fecha, el pago sigue permitido y cuenta como fuera de plazo. La capability `configure` (tab) de `insurance-config` está declarada pero la página no la consulta: el panel decide con `viewer.can_configure`, nunca con el permiso solo (un `admin` anclado a una unión tiene `insurance:configure` y recibe 403).
  - **Instrucciones de pago** ya no se editan en Seguros: son una acción del encabezado de Órdenes de pago (capability `configure_payment_instructions` de la pantalla `payment-orders`, permiso `field-payment-orders:configure`). Seguros solo marca «Sin instrucciones de pago» y enlaza a Órdenes de pago a quien puede guardarlas (actor anclado a un Campo Local o `super-admin` sin Campo; ver [ordenes-de-pago.md](ordenes-de-pago.md)).
  - **Reasignaciones**: la pestaña salió de Órdenes de pago; el historial vive en el detalle de club de Seguros, con club, sección y año.
  - `insurance-by-section` no declara capabilities: `create`, `update` y `delete` salieron del catálogo de pantallas del panel y de la app porque sus endpoints están retirados (sacdia-app #330, sacdia-admin #348).
- **App**: un solo flujo en `lib/features/insurance/`: resumen en inicio y «Por atender», lista de miembros y directiva, «Asegurar» (emisión de orden), detalle de orden que muestra solo el estado actual con una hoja con todos los estados, lista de órdenes, cobertura por persona y «Reasignar».
- Idempotency-Key de emisión debe ser UUID (400 `VALIDATION_FAILED`, `idempotency_key_not_uuid`); los ids de beneficiario y destino aceptan cualquier versión de UUID.

## Base del módulo

### Backend (InsuranceModule)
- **Controller**: `src/insurance/insurance.controller.ts`; service `src/insurance/insurance.service.ts`; DTOs en `src/insurance/dto/`.
- **Guards**: `JwtAuthGuard` + `PermissionsGuard`; `GET /api/v1/insurance/expiring` agrega `GlobalRolesGuard`.
- Alta y edición legacy y compras por cantidad: ver «Retirado».
- Config por Campo Local (`insurance:configure`): `GET|POST /insurance/products`, `PATCH /insurance/products/:id`, `GET|POST /insurance/cycles`, `PATCH /insurance/cycles/:id` y, desde Seguros V2, `GET|PUT /insurance/annual-config` (`insurance-annual-config.controller.ts`; el panel solo usa esta última). Director y asistente de campo local y `admin` con Campo Local configuran su propio campo (otro -> 403 `INSURANCE_CONFIG_LOCAL_FIELD_SCOPE_REQUIRED`; en `annual-config`, pedir otro Campo con `?local_field_id=` lo corta antes el guard con 403 `GUARD_CLUB_SCOPE_REQUIRED`); solo `super-admin` sin Campo propio elige con `?local_field_id=`; un `admin` sin Campo recibe 403 y `assistant-admin` no configura (`INSURANCE_CONFIG_ROLE_FORBIDDEN`).
- El flag `field_payment_orders_v1` ya solo rige camporees; el alta legacy de seguros está bloqueada siempre.

### Órdenes de pago territoriales

Módulo `src/field-payment-orders/`: emisión con beneficiarios nombrados, PDF con instrucciones de pago, comprobante, revisión LF con maker-checker y materialización (compra `CONFIRMED` + slot + assignment `ACTIVE` + upsert bridge a `member_insurances`), expiración perezosa (`field_payment_orders.expiry_days`, 15 por defecto) y eventos `field_payment_order.*`. Ver [ordenes-de-pago.md](ordenes-de-pago.md).

### Runbook piloto por Campo Local (operación humana)

1. Fijar el precio por tipo de club y la fecha límite del año vigente del Campo Local (admin > Seguros > Configuración, `insurance:configure`); el panel crea el producto oculto y los `insurance_cycle_configs`.
2. Capturar `field_payment_order_configs` (banco y/o caja) desde Órdenes de pago > «Instrucciones de pago». Sin config activa el PDF falla con `FIELD_PAYMENT_ORDER_CONFIG_NOT_FOUND`.
3. Verificar el seed de `field-payment-orders:*` (`prisma/seeds/permissions.seed.sql` + `role-permissions.seed.sql`).
4. Solo para camporees: agregar el `local_field_id` a `system_config.field_payment_orders_v1`.
5. Antes de desplegar el backend en cada entorno: normalizar `field_payment_order_lines.purpose_ref_id` de las líneas de seguro al id del año eclesiástico (SQL en sacdia-backend PR #664). Aplicado el 2026-11-17 en development (10 filas), staging y producción (0 filas: aún no había órdenes de seguro).

### Base de datos

Modelo anual (esquema en [SCHEMA-REFERENCE.md](../database/SCHEMA-REFERENCE.md); Seguros V2 no cambió el esquema):

- `insurance_products` — un producto por Campo Local; el panel solo maneja uno oculto (`GENERAL` + `FIXED_MONTHS`, «Seguro anual», 12 meses).
- `insurance_cycle_configs` — precio (`unit_cost`) y `purchase_deadline` por (producto, Campo Local, año eclesiástico, tipo de club). Es lo que escribe `PUT /insurance/annual-config`.
- `insurance_purchases` — compra confirmada al aprobar una orden (`CONFIRMED`, con `classification` `ORDINARY` | `EXTRAORDINARY` según la fecha límite); no queda ninguna compra por cantidad en las tres ramas de Neon (revisado el 2026-12-14).
- `insurance_coverage_slots` e `insurance_assignments` — el cupo materializado y la cobertura de cada persona (`ACTIVE`, `valid_until` = fin del año); `insurance_slot_movements` guarda el journal (`REASSIGNED`, etc.).
- `field_payment_orders`, `field_payment_order_lines`, `field_payment_order_proofs`, `field_payment_order_configs` — la orden, sus beneficiarios, comprobantes e instrucciones de pago (ver [ordenes-de-pago.md](ordenes-de-pago.md)).
- `insurance_reassignment_requests` — auditoría de reasignaciones (`APPROVED` al ejecutarse directo). No guarda club, sección ni año: el historial por club se reconstruye uniendo por asignación → cupo → sección actual.
- `member_insurances` — puente que usa camporees (y registros legacy) con campos:
  - `insurance_id` (PK INT), `user_id` (FK UUID), `insurance_type` (ENUM), `policy_number`, `provider`, `start_date`, `end_date`, `coverage_amount` (DECIMAL), `active`, `evidence_file_url`, `evidence_file_name`
  - Auditoria: `created_by_id` (FK UUID), `modified_by_id` (FK UUID)
- Relacion con `camporee_members` via `insurance_id`

### Storage
- Evidencia de seguros se almacena en Cloudflare R2, bucket `INSURANCE_EVIDENCE`

## Requisitos funcionales

1. Un seguro por persona (miembro o directiva) y año eclesiástico, con vigencia hasta el fin de ese año
2. El precio lo fija el Campo Local por año y tipo de club
3. Se paga con una orden que nombra beneficiarios y el Campo Local aprueba el comprobante
4. La cobertura pertenece al club y se reasigna directamente cuando el titular se va
5. La sección ve su estado anual (cubiertos, en proceso, sin seguro) y recibe avisos de plazo; unión, división, Campo Local y administración ven la cobertura por club y por Campo (Seguros V2)
6. Camporees sigue validando la cobertura vía `member_insurances` (puente)

## Decisiones de diseno

- **Modelo anual (2026-11-17)**: reemplaza el alta manual y las compras por cantidad; ver [DECISIONS-PENDING](../audit/DECISIONS-PENDING.md).
- **Cobertura = assignment `ACTIVE`**; `member_insurances` queda como puente para camporees.
- **Reasignación directa** sin aprobación del Campo Local; la auditoría queda en `insurance_reassignment_requests`. El panel nunca reasigna: es una acción de la app.
- **Quien pierde su seguro por reasignación puede asegurarse otra vez el mismo año (2026-12-14)**: la regla es una cobertura por persona y año, no una compra. La reasignación libera el `active_guard` de su línea pagada y `findLiveOrderLines` solo cuenta líneas que conservan el guard (sacdia-backend #730; migración `20261214110000_release_reassigned_insurance_guards` para las reasignaciones anteriores).
- **Seguros V2 (2026-12-11)**: el historial de reasignaciones vive en el detalle de club de Seguros; unión, división, `admin` sin Campo y `assistant-admin` leen el precio de cada Campo (solo lectura); los coordinadores de zona y generales no entran a Seguros; el producto desaparece de la interfaz; las instrucciones de pago pasan a Órdenes de pago; sin exportación en esta versión.
- **Evidencia en R2** (bucket `INSURANCE_EVIDENCE`) solo aplica a los registros legacy existentes.

## Gaps y pendientes

- El plan [2026-07-23-insurance-capacity-redesign-design.md](../plans/2026-07-23-insurance-capacity-redesign-design.md) queda superado por el modelo anual donde difiera (cupos libres entre secciones, compras por cantidad, componente de ranking `insurance_purchase_timeliness` sin implementar).
