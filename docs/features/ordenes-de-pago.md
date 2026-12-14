# Órdenes de pago territoriales y obligaciones de pago

**Estado**: IMPLEMENTADO
**Modelo anual de seguros**: en `development` (sacdia-backend PR #664, sacdia-app PR #260, sacdia-admin PR #307); decisión de producto 2026-11-17, ver [gestion-seguros.md](gestion-seguros.md)
**Verificado contra código**: 2026-10-04 (rama `development`); secciones «App móvil», «Admin» y detalle de orden actualizadas el 2026-11-09
**Fase 2 (2026-12-10)**: en `development` (sacdia-backend #723, sacdia-app #329, sacdia-admin #342). Cola territorial `GET /payment-orders/queue`, lectura de unión y división, vencimiento de la orden rechazada. Ver «Fase 2: lectura territorial y vencimiento de rechazadas»
**Seguros V2 (2026-12-11)**: en `development` (sacdia-backend #727, sacdia-admin #346). La pestaña «Reasignaciones» sale de la pantalla (el historial vive en el detalle de club de Seguros) y las instrucciones de pago se editan desde su encabezado. Ver «Admin»
**Materiales V2 (2026-12-12)**: en `development` (sacdia-backend #728, sacdia-admin #347). Materiales **lee** la parte bancaria de las instrucciones de pago del Campo Local (`field_payment_order_configs`: banco, titular y una CLABE de 18 dígitos, solo lectura con Prisma) como su cuenta de cobro; no escribe esa tabla y sin cuenta usable no se aprueban pedidos. El override opcional vive en `material_config` (`use_own_account` y sus tres datos bancarios) y se edita en «Materiales › Cobro y entrega». Ver [materials.md](materials.md), «Una cuenta de cobro por campo»
**Dominios relacionados**: [gestion-seguros.md](gestion-seguros.md) (seguros, reasignaciones, runbook de piloto), [camporees.md](camporees.md), [camporee-orders.md](camporee-orders.md), [camporee-supplies.md](camporee-supplies.md), [materials.md](materials.md)

## Descripcion de dominio

Una **orden de pago territorial** (`field_payment_orders`) es el cobro que un club hace al Campo Local por una lista de beneficiarios con nombre: seguro anual o inscripción a un camporee. La sección emite la orden, descarga el PDF con las instrucciones de pago, sube el comprobante y el Campo Local lo aprueba. Al aprobar, el backend materializa el resultado (cobertura de seguro o inscripción al camporee) en la misma transacción.

Las **obligaciones de pago** (`payment-obligations`) son una vista de solo lectura que junta todo lo que una sección o un Campo Local tiene pendiente de pagar o revisar: órdenes de pago, pedidos de camporee, pedidos de materiales y documentos de cobro de insumos de camporee.

## Que existe (verificado contra codigo)

### Backend: órdenes de pago (`src/field-payment-orders/`)

Controller con `JwtAuthGuard` + `PermissionsGuard`.

| Método | Ruta (`/api/v1`) | Permiso | Recurso |
|---|---|---|---|
| POST | `/insurance/payment-orders` | `field-payment-orders:create` | `active_assignment` |
| POST | `/camporees/:camporeeId/payment-orders` | `field-payment-orders:create` | `active_assignment` |
| POST | `/union-camporees/:camporeeId/payment-orders` | `field-payment-orders:create` | `active_assignment` |
| GET | `/payment-orders` | `field-payment-orders:read` | `active_assignment` |
| GET | `/payment-orders/context` | `field-payment-orders:read` | `active_assignment` |
| GET | `/payment-orders/review-queue` | `field-payment-orders:review` | `global` |
| GET | `/payment-orders/queue` (en `development` (sacdia-backend #723, sacdia-app #329, sacdia-admin #342)) | `field-payment-orders:read` | `active_assignment` (con `club_id` y `local_field_id` de la query ligados como `club` y `local_field`) |
| GET / POST | `/payment-orders/config` | `field-payment-orders:configure` | `global` |
| GET | `/payment-orders/:orderId` | `field-payment-orders:read` | `active_assignment` |
| GET | `/payment-orders/:orderId/document` (PDF) | `field-payment-orders:read` | `active_assignment` |
| GET | `/payment-orders/:orderId/proof` | `field-payment-orders:read` | `active_assignment` |
| POST | `/payment-orders/:orderId/proof` (multipart) | `field-payment-orders:upload-proof` | `active_assignment` |
| POST | `/payment-orders/:orderId/cancel` | `field-payment-orders:cancel` | `active_assignment` |
| POST | `/payment-orders/:orderId/approve` | `field-payment-orders:review` | `global` |
| POST | `/payment-orders/:orderId/reject` | `field-payment-orders:review` | `global` |

Las reasignaciones de cobertura de seguro (`/insurance/reassignments`, 4 rutas) viven en el mismo módulo. Con el modelo anual `POST` las ejecuta de inmediato la directiva de la sección (desde la app, nunca desde el panel) y `approve`/`reject` solo atienden filas `PENDING` heredadas. El panel ya no las lista: el historial por club sale de `GET /clubs/:clubId/insurance/overview` (Seguros). Detalle en [gestion-seguros.md](gestion-seguros.md).

Reglas verificadas en `field-payment-orders.service.ts`, `state-machine.ts` y `fulfillment/`:

- **Propósitos**: `INSURANCE` (referencia `insurance_cycle_config_id`) y `CAMPOREE` (referencia `local_camporee_id` o `union_camporee_id`). En un camporee de unión cobra igualmente el Campo Local; el traspaso a la unión ocurre fuera del sistema.
- **Estados**: `ISSUED → PROOF_SUBMITTED | CANCELLED | EXPIRED`; `PROOF_SUBMITTED → APPROVED | PROOF_REJECTED`; `PROOF_REJECTED → PROOF_SUBMITTED | CANCELLED` (en `development` (sacdia-backend #723, sacdia-app #329, sacdia-admin #342): `| EXPIRED`). `APPROVED`, `CANCELLED` y `EXPIRED` son terminales. Transición inválida: 422 `FIELD_PAYMENT_ORDER_INVALID_TRANSITION`.
- **Seguro anual**: la emisión de seguro ya no exige `field_payment_orders_v1` (solo camporee). Los beneficiarios pueden ser miembros o directiva de la sección. Cada línea guarda `purpose_ref_id` = id del año eclesiástico y una persona no puede estar cubierta ni en otra orden `ISSUED`/`PROOF_SUBMITTED`/`PROOF_REJECTED`/`APPROVED` del mismo año: 409 `FIELD_PAYMENT_ORDER_DUPLICATE_BENEFICIARY` con `data.conflicts[]` (`user_id`, `name`, `reason` `already_covered` | `in_live_order`, `section_name`, `club_name`, `folio`; el filtro de errores HTTP ahora devuelve el campo opcional `data`). Una orden `APPROVED` cuya cobertura se reasignó ya no cuenta: la reasignación libera el `active_guard` de la línea del titular anterior (en `development`, sacdia-backend #730). Un ciclo con año terminado da 400 `FIELD_PAYMENT_ORDER_CYCLE_INVALID`. La vigencia llega al `end_date` del año. Las órdenes de lista y detalle traen `beneficiary_name` e `is_staff` por línea.
- **Idempotency-Key**: debe ser UUID; si no, 400 `VALIDATION_FAILED` (`idempotency_key_not_uuid`). Los ids de beneficiario aceptan cualquier versión de UUID.
- **Emisión**: la de camporee exige el flag `field_payment_orders_v1` activo para el Campo Local (`FIELD_PAYMENT_ORDER_FLAG_DISABLED`); la de seguro no depende del flag. En ambas: al menos un beneficiario y costo unitario mayor que cero (`FIELD_PAYMENT_ORDER_COST_NOT_CONFIGURED`). Total = costo unitario × beneficiarios. Un beneficiario con otra orden activa produce 409 `FIELD_PAYMENT_ORDER_DUPLICATE_BENEFICIARY`.
- **Idempotencia**: el header `Idempotency-Key` hace que una segunda petición del mismo emisor con la misma clave devuelva la orden existente.
- **Folio**: `ORD{año}{0001}`, contador por Campo Local y año en `field_payment_folio_counters`.
- **Vencimiento**: `expires_at` = emisión + `field_payment_orders.expiry_days` (por defecto 15). Las órdenes `ISSUED` vencidas pasan a `EXPIRED` de forma perezosa: en bloque al llamar a `GET /payment-orders` o `GET /payment-orders/review-queue`, y una a una al leer el detalle, cancelar o subir comprobante (subir comprobante a una orden vencida responde `FIELD_PAYMENT_ORDER_EXPIRED`). No hay cron. En `development` (sacdia-backend #723, sacdia-app #329, sacdia-admin #342): la perezosa también cubre `PROOF_REJECTED` (ver «Fase 2»), y `GET /payment-orders/queue` también la dispara.
- **Aprobación**: requiere un comprobante `SUBMITTED`; quien lo subió no puede aprobar (`FIELD_PAYMENT_ORDER_MAKER_CHECKER`). Rechazar exige motivo (`FIELD_PAYMENT_ORDER_REJECT_REASON_REQUIRED`).
- **Materialización de camporee**: en la transacción de aprobación revalida que la sección siga inscrita, la membresía activa y un seguro vigente por beneficiario, y crea un `camporee_members` aprobado y un `camporee_payments` de inscripción aprobado por línea. Un fallo revierte todo. "Ningún camporee es gratis": `registration_cost` nulo o 0 bloquea la orden.
- **Materialización de seguro**: ver [gestion-seguros.md](gestion-seguros.md) ("Órdenes de pago territoriales").
- **Detalle**: `GET /payment-orders/:orderId` agrega `club_name`, `section_name`, `camporee_name` (`null` en seguro) y `local_field_name`. Los resuelve el mismo helper que el PDF (`resolveOrderNames`), con los mismos textos de respaldo (`Club N`, `Sección N`).
- **Detalle (en `development` (sacdia-backend #723, sacdia-app #329, sacdia-admin #342))**: `GET /payment-orders/:orderId` agrega `viewer { can_review, can_approve }` y devuelve `proofs[]` del más reciente al más antiguo (antes sin orden). `can_approve` es `true` solo si la orden está en `PROOF_SUBMITTED`, el actor revisa en su Campo Local (o es global) y el comprobante vigente no lo subió él. Cada elemento de `proofs[]` suma `uploaded_by_name` (`string | null`; nombre completo de quien subió el comprobante, `null` si el usuario no existe), resuelto en lote con una consulta de `users` por los ids distintos.
- **Eventos**: logs estructurados `field_payment_order.*` (`issued`, `proof_submitted`, `approved`, `rejected`, `cancelled`, `expired`, `fulfill_fail`).

### Backend: obligaciones de pago (`src/payment-obligations/`)

| Método | Ruta (`/api/v1`) | Permiso |
|---|---|---|
| GET | `/payment-obligations/pending` | cualquiera de `camporee-orders:read`, `camporee-supplies:read`, `field-payment-orders:read`, `materiales:read` (`mode: 'any'`), recurso `active_assignment` |

Reglas verificadas en `payment-obligations.service.ts`:

- **Ámbito**: acceso global → todo; revisor con Campo Local → su Campo Local; si no, la sección activa del actor; sin ninguno, lista vacía.
- **Fuentes**:
  - `FIELD_PAYMENT_ORDER` y `CAMPOREE_ORDER` en `ISSUED`, `PROOF_SUBMITTED` o `PROOF_REJECTED`;
  - `MATERIAL_ORDER` en `en_revision` (`ORDER_REVIEW`) o `aprobada` (`PAYMENT_DUE`);
  - `CAMPOREE_SUPPLY_CHARGE` / `CAMPOREE_SUPPLY_REFUND` para documentos de insumos `ISSUED`.
- Cada fila trae `status` (`PAYMENT_DUE`, `UNDER_REVIEW`, `PROOF_REJECTED`, `ORDER_REVIEW`) y `action_required` (`UPLOAD_PROOF`, `WAIT_REVIEW`, `RESUBMIT_PROOF`, `WAIT_APPROVAL`, `PAY_AT_CAMP`, `PROCESS_REFUND`).
- Con filtro de camporee (`camporee_id` o `union_camporee_id`) se omiten los pedidos de materiales. Orden: fecha descendente, luego fuente y folio.

### Admin

- `/dashboard/payment-orders` (`PaymentOrdersClient`): la bandeja de órdenes (`PaymentOrdersQueue`, ver el rediseño de la cola más abajo). En el sidebar va junto a «Finanzas de clubes» (grupo Operación).
- **Seguros V2 — en `development` (sacdia-backend #727, sacdia-admin #346)** (2026-12-11):
  - **Sin pestaña «Reasignaciones»** (se borró `ReassignmentsTray`): el historial vive en el detalle de club de Seguros, con club, sección y año.
  - **«Instrucciones de pago»** es una acción del encabezado de la página (`PaymentInstructionsSheet`, hoja lateral con el formulario de `GET|POST /payment-orders/config`). La gobierna la capability `configure_payment_instructions` de la pantalla `payment-orders` (permiso `field-payment-orders:configure`), que antes colgaba de Seguros › Configuración, más el territorio del actor (`resolvePaymentInstructionsAccess`, `src/lib/payment-orders/instructions-access.ts`): solo la ve quien la API deja guardar (`FieldPaymentOrderConfigsService.resolveTargetLocalField`), es decir un actor anclado a un Campo Local (edita el suyo) o un `super-admin` sin Campo (elige el Campo en el formulario). Un `admin` anclado a unión o división tiene el permiso pero no ve la acción, porque la API le responde 403 `FIELD_PAYMENT_ORDER_FORBIDDEN`. Si el Campo del actor no tiene instrucciones (`GET /payment-orders/config` responde 404) se muestra un aviso con el mismo botón.
  - **`viewAny` de `payment-orders`** pasa a `field-payment-orders:review` o `field-payment-orders:read`: ya no incluye `insurance:read`. El único tab que queda es `orders`.
- **Rediseño de la cola — en `development` (sacdia-backend #723, sacdia-app #329, sacdia-admin #342)** (2026-12-10). Sustituye la estructura anterior de pestañas:
  - Pestañas «Por revisar», «Esperan pago», «Rechazadas» y «Todas» (`PaymentOrdersQueue`, consume `GET /payment-orders/queue`); cada una lleva su conteo. Ya no hay pestaña de pendientes con `PaymentObligationsClient`.
  - Filtros en un renglón, sin etiqueta visible: propósito, club (`data.clubs` de la cola; se oculta con 0 o 1 club) y búsqueda por folio o club.
  - «Por revisar» ordena por la espera más antigua y marca las que llevan 7 días o más (`LONG_WAIT_DAYS`). «Rechazadas» muestra la fecha límite para volver a subir el comprobante.
  - Quien solo tiene lectura (`viewer.can_review === false`, por ejemplo la Unión) ve la frase «Las revisa el Campo local que cobra cada orden» y ningún botón de aprobar o rechazar.
  - La hoja de la orden (`PaymentOrderReviewSheet`, 520 px) muestra el comprobante con su pie «archivo · quién lo subió, fecha y hora» (`proofs[].uploaded_by_name`; sin nombre queda «archivo · fecha y hora»).
- Desde sacdia-admin PR #300 (2026-11-09):
  - `?orderId=<id>` abre la pestaña de órdenes y el panel de esa orden, también desde «Revisar inscripción» en pendientes sin recargar.
  - Una orden con comprobante enviado dice «Comprobante enviado» en las dos pestañas (antes la de pendientes decía «En revisión»).
  - «Aprobar» pide confirmación con folio y total.
  - El panel de revisión muestra club, sección, camporee y Campo Local (campos de `GET /payment-orders/:orderId`).
  - La columna de acciones queda fija a la derecha; a menos de 1280 px se ocultan beneficiarios y fecha de emisión.
- `GET /insurance/reassignments` sigue devolviendo los nombres (`from_user_name`, `to_user_name`, `requested_by_name`, `reviewed_by_name`), pero el panel ya no lo consume.
- Precio y fecha límite del seguro se configuran en `/dashboard/insurance/config` (Seguros), no aquí.

### App móvil

- `lib/features/payment_orders/`: `PaymentOrdersView`, `IssuePaymentOrderView` (emisión con selección de beneficiarios) y `PaymentOrderDetailView` (PDF, comprobante, estado).
- Emisión de inscripción a camporee (sacdia-app PR #249, 2026-11-08):
  - Los miembros que ya están en una orden de ese camporee que no esté cancelada ni vencida (incluye aprobadas) no se pueden seleccionar; aparecen en el grupo «Ya en una orden» con el folio. Así se evita el 409 `FIELD_PAYMENT_ORDER_DUPLICATE_BENEFICIARY`. La lista sale de `GET /payment-orders?purpose=CAMPOREE` filtrado por camporee.
  - Muestra el total (`registration_cost` del camporee × miembros) y pide confirmación antes de emitir. El error de emisión aparece junto al botón.
  - Tras emitir abre el detalle de la orden; volver regresa al camporee.
- Comprobante: se elige cámara, fotos o archivo, con vista previa antes de enviar. Las fotos se suben como `comprobante.<ext>`. La fila del comprobante abre la imagen o el PDF con la URL firmada de `GET /payment-orders/:orderId/proof`.
- El flujo de seguros vive en `lib/features/insurance/` (resumen, «Por atender», «Asegurar», detalle de orden con solo el estado actual y hoja con todos los estados); `payment_orders` muestra los conflictos de beneficiarios devueltos por el 409.
- `lib/features/camporee_orders/` consume `GET /payment-obligations/pending`.

### Base de datos

- `field_payment_orders` (propósito, Campo Local, club, sección, folio, referencias, costos en centavos, `expires_at`, `idempotency_key`, `issued_by_id`; en `development` (sacdia-backend #723, sacdia-app #329, sacdia-admin #342): `proof_submitted_at` y `rejected_at`).
- `field_payment_order_lines` (un beneficiario por línea), `field_payment_order_proofs` (`SUBMITTED`, `APPROVED`, `REJECTED`), `field_payment_folio_counters`, `field_payment_order_configs` (datos bancarios y de caja por Campo Local, único por `local_field_id`), `insurance_reassignment_requests`.
- Enums: `field_payment_order_purpose_enum`, `field_payment_order_status_enum`, `field_payment_order_proof_status_enum`, `insurance_reassignment_request_status_enum`.

## Fase 2: lectura territorial y vencimiento de rechazadas

**En `development` (sacdia-backend #723, sacdia-app #329, sacdia-admin #342)**: sacdia-backend (migraciones `20261210121000_finance_delete_and_order_readers` y `20261210122000_field_payment_orders_rejected_expiry`) y sacdia-app. Decisiones de producto 2026-12-10. Verificado contra el código: `field-payment-orders.service.ts` (`queue`, `buildReadScopeWhere`, `assertCanAccess`, `reject`, `releaseDueOrdersForBeneficiaries`), `order-actor.ts`, `state-machine.ts`, `field-payment-order-proof.service.ts`, `insurance-coverage.service.ts` y `payment-obligations.service.ts`.

- **O1 Permisos.** Unión y división (`director-union`, `assistant-union`, `director-dia`, `assistant-dia`) reciben `field-payment-orders:read`, sin `review`. Migración idempotente y bloque final del seed. `assistant-admin` y `admin` ya lo tenían por sus bloques generales.
- **O2 Cola del panel.** `GET /payment-orders/queue`, paginada. Query: `tab` (`to_review` por defecto, `awaiting_payment`, `rejected`, `all`), `status` (solo con `tab=all`), `purpose`, `club_id`, `local_field_id`, `search` (folio o nombre de club, hasta 100 caracteres), `page`, `limit` (hasta 100, por defecto 20). Los filtros solo recortan el alcance, nunca lo amplían. Respuesta `{ status, data: { viewer, counts, clubs, data[], meta } }`:
  - `clubs[]` (`{ club_id, name }`, ordenado por nombre): los clubes con al menos una orden dentro del alcance de lectura del actor, sin aplicar `tab`, `status`, `purpose`, `club_id`, `local_field_id` ni `search` (alimenta el selector «Todos los clubes» sin vaciarse al filtrar). Sale de una sola consulta de alcance, compartida con la búsqueda por nombre de club, más una de `clubs` por ids.
  - `counts` (`to_review`, `awaiting_payment`, `rejected`, `all`) ignora `tab` y `status`, pero respeta alcance y filtros.
  - Orden: `to_review` por `proof_submitted_at` ascendente; `awaiting_payment` por emisión ascendente; `rejected` por `rejected_at` descendente; `all` por emisión descendente.
  - Cada fila trae `club`, `section` (`club_type_name`), `local_field`, `origin` (`insurance_cycle`, `local_camporee` o `union_camporee` con nombre), `beneficiary_count`, `total_centavos`, `currency`, fechas (`created_at`, `expires_at`, `proof_submitted_at`), `last_rejection { rejected_at, reason }`, `rejected_expires_at`, `waiting_since`, `waiting_days` y `viewer_can_approve`. Los nombres se resuelven por lote (consultas fijas por página).
  - `viewer`: `access` (`review` si el actor revisa, si no `read`), `can_review` y `scope { level: all | local_field | union | division | sections, id }`.
- **O3 Alcance de lectura.** Primera regla que aplica: global (super-admin sin Campo Local) ve todo; revisor con Campo Local ve el suyo; lector territorial (nivel `local_field`, `union` o `division` de `ActorScope.territorialTier()`) ve los Campos Locales de su territorio (el territorio gana sobre sus propias secciones); territorio `unconfigured` responde `403 ADMIN_USER_SCOPE_MISSING`; cualquier otro (roles de club) ve sus secciones. `GET /payment-orders` y `GET /payment-orders/review-queue` **no cambian de alcance**: la app sigue recibiendo solo lo de sus secciones.
- **O4 Detalle.** `assertCanAccess` suma al lector territorial en solo lectura: acceso al detalle, PDF y comprobante de las órdenes de los Campos Locales de su territorio (si no, `403 FIELD_PAYMENT_ORDER_FORBIDDEN`). Un revisor sigue limitado a su propio Campo Local.
- **O5 Revisar no cambia.** Aprobar y rechazar siguen siendo de `director-lf`, `assistant-lf`, `admin` y `super-admin` (`REVIEW_ROLES`) con Campo Local (o acceso global), con `field-payment-orders:review`; maker-checker intacto (`FIELD_PAYMENT_ORDER_MAKER_CHECKER`). La lectura territorial nunca otorga revisión.
- **O6 Rechazada vence.** Al rechazar, `reject` guarda `rejected_at = ahora` y `expires_at = ahora + expiry_days` (el mismo parámetro de sistema, por defecto 15). `PROOF_REJECTED → EXPIRED` entra en la máquina de estados. El vencimiento perezoso (lista, detalle, cola, cancelar, subir comprobante) cubre `ISSUED` y `PROOF_REJECTED` con una sola condición (`dueOrdersWhere` / `isOrderDue`). `PROOF_SUBMITTED` nunca vence. Al vencer se libera el `active_guard` de las líneas.
- **O7 Liberar beneficiarios.** Al emitir una orden, `releaseDueOrdersForBeneficiaries` vence dentro de la misma transacción las órdenes `ISSUED` o `PROOF_REJECTED` ya vencidas que retengan a esos beneficiarios en el mismo propósito y referencia, para que el índice único parcial no los rechace (antes solo el seguro liberaba, y solo `ISSUED`). `InsuranceCoverageService` aplica la misma condición y ya no trata una rechazada vencida como viva en el estado de cobertura. `GET /payment-obligations/pending` excluye las órdenes `ISSUED` o `PROOF_REJECTED` pasadas de `expires_at`.
- **O8 Subir comprobante.** El `update` de la orden a `PROOF_SUBMITTED` exige en la misma transacción estado `ISSUED` o `PROOF_REJECTED` y `expires_at` no vencido, y guarda `proof_submitted_at`. Si no cumple responde `FIELD_PAYMENT_ORDER_EXPIRED` (vencida) o la transición inválida, y se borra el archivo ya subido.
- **O9 Columnas y migración.** `field_payment_orders.proof_submitted_at` y `rejected_at` (nulas), con relleno desde `field_payment_order_proofs`. Las órdenes que ya estaban rechazadas reciben `rejected_at` y `expires_at = mayor de (rechazo + N días, ahora + N días)`: su plazo cuenta desde que se aplica la migración, como mínimo; la compuerta `rejected_at IS NULL` la hace idempotente. Índices `idx_field_payment_orders_status_expires` (parcial, solo en SQL) e `idx_field_payment_orders_club_status`.
- **App.** La orden rechazada muestra hasta cuándo se puede reenviar el comprobante (`rejectedReuploadDeadline`: solo si `expires_at` es futuro; una fecha pasada nunca se muestra como plazo) en el estado, el paso «rechazado» y la fila de la lista.

### Riesgos conocidos fuera de esta fase

- No hay cron de vencimiento: sigue siendo perezoso, así que una orden vencida sin lecturas puede quedar en `ISSUED` o `PROOF_REJECTED` y seguir reteniendo a sus beneficiarios hasta la siguiente lectura o emisión que la alcance.
- El módulo antiguo `camporee-orders` no vence sus rechazadas: su `expireDueOrders` solo procesa `ISSUED`.

## Gaps y pendientes

- La expiración es perezosa (ahora de `ISSUED` y, en `development` (sacdia-backend #723, sacdia-app #329, sacdia-admin #342), de `PROOF_REJECTED`); no hay job que venza órdenes sin actividad.
- Los eventos son solo logs: no hay notificación push ni correo al aprobar o rechazar.
- El rollout por Campo Local depende de editar el JSON de `field_payment_orders_v1` en [system-config.md](system-config.md).
