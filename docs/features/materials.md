# Materiales (tienda del Campo Local)

**Estado**: IMPLEMENTADO
**Verificado contra código**: 2026-12-12 (rama `development`, Materiales V2: backend, pedidos del panel y esquema; sacdia-backend #728, sacdia-admin #347); sección de la app móvil, 2026-11-19

## Descripcion de dominio

Materiales permite que cada Campo Local publique un catálogo de productos (uniformes, insignias, material de clase) y que los directivos de sección hagan pedidos. El Campo Local revisa la disponibilidad de cada línea, aprueba el pedido, valida el comprobante de pago y marca la entrega. Todo el dinero se maneja en centavos enteros (`*_centavos`).

**Quién opera y quién supervisa (Materiales V2, 2026-12-12).** Solo el Campo Local opera los pedidos, el catálogo y el cobro de su campo, y `super-admin` cubre cualquier campo. Unión y División **supervisan**: leen todo lo de los campos de su territorio y no escriben nada. El panel lo decide por el nivel territorial del actor, no por el permiso (ver «Quién opera y quién supervisa»).

## Que existe (verificado contra codigo)

### Backend (`src/materials/`)

Submódulos: `catalog`, `categories`, `config`, `inventory`, `orders`, `receipts` y `shared`. Todos los controllers usan `JwtAuthGuard` + `PermissionsGuard` con `AuthorizationResource({ type: 'active_assignment' })`. Los códigos de permiso están en `src/materials/shared/permissions.ts` y usan el prefijo `materiales:`.

| Método | Ruta (`/api/v1`) | Permiso | Quién |
|---|---|---|---|
| GET | `/materials/catalog/categories` | `materiales:read` | App (club): sin cambios |
| GET | `/materials/catalog/programs` (tipos de club) | `materiales:read` | App (club): sin cambios |
| GET | `/materials/catalog` (paginado, acotado al Campo Local) | `materiales:read` | App (club): sin cambios |
| GET | `/materials/catalog/:id` | `materiales:read` | App (club): sin cambios |
| GET | `/materials/categories` | `materiales:read` | Panel (`used_by`, `can_edit`, `product_count`) |
| POST | `/materials/categories` | `materiales:manage-inventory` | Solo modo `operate` |
| PATCH / DELETE | `/materials/categories/:id` | `materiales:manage-inventory` | Solo modo `operate`; un rol de Campo Local solo si ningún otro campo usa la categoría |
| GET | `/materials/config` (cuenta efectiva, envío y recogida del actor) | `materiales:read` | Club y panel |
| GET | `/materials/config/all` | `materiales:configure` | Ya no lo usa el panel |
| PATCH | `/materials/config` y `/materials/config/:localFieldId` | `materiales:configure` | Solo modo `operate` |
| GET | `/materials/collection` («Cobro y entrega») | `materiales:read` | Panel; `bind: local_field` opcional |
| GET | `/materials/inventory` (filtros, `counts`, `viewer`) | `materiales:read` | Panel |
| GET | `/materials/inventory/:id` | `materiales:read` | Panel |
| POST | `/materials/inventory` | `materiales:manage-inventory` | Solo modo `operate` |
| PATCH / DELETE | `/materials/inventory/:id` (DELETE = `active=false`) | `materiales:manage-inventory` | Solo modo `operate` sobre el campo del producto |
| POST | `/materials/inventory/:id/stock` (sumar, restar o fijar existencias) | `materiales:manage-inventory` | Solo modo `operate` |
| PATCH | `/materials/inventory/:id/variants/:variantId` (stock por variante) | `materiales:manage-inventory` | Solo modo `operate`; el panel usa la ruta de `stock` |
| POST | `/materials/orders` | `materiales:create` | App (club); `bind: club_section`: solo para una sección de su club (sacdia-backend #766) |
| GET | `/materials/orders/history` (propios y de su sección) | `materiales:read` | App (club) |
| GET | `/materials/orders` (colas, filtros y orden) | `materiales:read` | Club (propios y de su sección) y panel (por alcance) |
| GET | `/materials/orders/counts` | `materiales:read` | Panel; `bind: local_field` opcional |
| GET | `/materials/orders/:folio` | `materiales:read` | Club (propio o de su sección) y panel (por alcance) |
| PATCH | `/materials/orders/:folio/lines` (en lote) y `/lines/:lineId` | `materiales:approve` | Solo modo `operate` |
| POST | `/materials/orders/:folio/approve` | `materiales:approve` | Solo modo `operate` |
| POST | `/materials/orders/:folio/cancel` | `materiales:read` (el servicio decide, ver reglas) | Club (quien lo creó, `en_revision`) y modo `operate` |
| POST | `/materials/orders/:folio/deliver` | `materiales:deliver` | Solo modo `operate` |
| POST | `/materials/orders/:folio/refund-done` | `materiales:approve` | Solo modo `operate` |
| POST | `/materials/receipts/:folio` (multipart) | `materiales:upload-receipt` | App (club): quien creó el pedido, o la tesorería de su sección |
| POST | `/materials/receipts/:folio/approve` | `materiales:validate-receipt` | Solo modo `operate` |
| POST | `/materials/receipts/:folio/reject` | `materiales:validate-receipt` | Solo modo `operate` |
| GET | `/materials/receipts/:folio` (URLs firmadas) | `materiales:read` | Club (propio o de su sección) y panel (por alcance) |

Contrato completo de parámetros, respuestas y códigos de error en [ENDPOINTS-LIVE-REFERENCE.md](../api/ENDPOINTS-LIVE-REFERENCE.md).

`:folio` acepta el UUID del pedido (el que usa el panel) o el folio `SOL…`. Un folio se busca dentro del alcance del actor (el club, solo entre sus pedidos): sin coincidencias, 404 `order_not_found`; con coincidencias en más de un campo (dos campos pueden tener el mismo folio), 409 `MATERIALS_ORDER_FOLIO_AMBIGUOUS`. Un club que pide el UUID del pedido de otro club recibe 404.

### Reglas verificadas

- **Máquina de estados** (`orders/state-machine.ts`): `en_revision → aprobada | cancelada`, `aprobada → pagada | cancelada`, `pagada → entregada | cancelada`; `entregada` y `cancelada` son terminales. Una transición inválida responde 422 `state_machine_violation`.
- **Creación**: al menos una línea; productos activos del Campo Local de la sección (`club_sections → clubs.local_field_id`). El precio se toma del producto (la variante no tiene precio). Las líneas nacen con `disponibilidad = pendiente`.
- **Folio**: se asigna al crear el pedido (`FolioService.allocate` dentro de la transacción de `createOrder`). Formato `SOL{año}{0001}`, contador por `(local_field_id, year)` en `material_folio_counters` con `SELECT … FOR UPDATE`; el año se calcula en `America/Mexico_City`. Dos Campos Locales pueden tener el mismo folio.
- **Revisión de líneas**: solo en `en_revision` (si no, 422 `lines_frozen`). `disponible` fija `qty_disponible = qty`; `agotado` fija 0; `parcial` exige `qty_disponible` entre 1 y `qty`. El total de la línea se recalcula con `qty_disponible`.
- **Aprobación**: falla con 422 `unresolved_lines` si queda alguna línea `pendiente` y con 422 `MATERIALS_COLLECTION_ACCOUNT_MISSING` si el campo no tiene una cuenta de cobro usable (nada se escribe; ver «Una cuenta de cobro por campo»). En una transacción descuenta stock (409 `insufficient_stock` si no alcanza; con variantes se comprueba también el stock de la opción), conserva el envío fijado al crear el pedido y copia en el pedido la cuenta efectiva y la dirección de recogida (snapshot).
- **Cancelación**: en `en_revision` puede cancelar el club que lo creó o un operador del campo; en `aprobada` o `pagada` solo un operador (el club recibe 403 `cancel_forbidden`; quien supervisa, 403 `MATERIALS_SUPERVISE_ONLY`). Un operador debe escribir un motivo de al menos 10 caracteres recortados (400 `MATERIALS_CANCEL_REASON_TOO_SHORT`); el club envía cualquier motivo no vacío, como hace la app. Si el pedido ya había descontado stock, se restaura. Cancelar un pedido `pagada` marca `refund_pending = true` (ver «Devoluciones»). Un comprobante pendiente de un pedido cancelado queda como está.
- **Comprobante**: solo se sube con el pedido en `aprobada`. PDF, JPEG o PNG, máximo 10 MB, con validación de *magic bytes* (`receipt-file-validation.pipe.ts`); se guarda en R2. Aprobar exige comprobante `pendiente` y que no exista otro `aprobado` (409 `already_approved_comprobante`); pasa el pedido a `pagada`. Rechazar exige el pedido en `aprobada` (si no, 422 `state_machine_violation`) y un motivo de 5 a 500 caracteres recortados; deja el pedido en `aprobada`.
- **Entrega**: solo desde `pagada`.
- **Configuración**: `bank_account_clabe` (override) debe tener 18 dígitos; `envio_centavos_default >= 0`. `use_own_account = true` exige banco, titular y CLABE de 18 dígitos tras la actualización (400 `override_account_incomplete`).
- **Envío fijado al crear (D10)**: `POST /materials/orders` fija `envio_centavos` en ese momento, solo si la entrega es `envio` (con `recoger` vale 0), y ni la aprobación ni un cambio posterior de la configuración lo recalculan. Lo que el club vio en la app es lo que paga. Los pedidos de recogida creados antes de V2 que ya tenían envío no se corrigieron.
- **Eventos**: `EventsPublisher` solo escribe logs estructurados (`order.created`, `order.approved`, `order.cancelled`, `order.paid`, `order.refund_done`, `comprobante.validated`…); no envía notificaciones. Ni el backend ni el panel avisan al club (D11): el club ve el cambio al abrir su pedido, y el panel ya no promete avisos en ninguna pantalla.
- **Alcance territorial**: lo resuelve `resolveMaterialsActor` (`shared/materials-actor.ts`) con el nivel del actor; sin ámbito configurado responde `ADMIN_USER_SCOPE_MISSING`. Ver la sección siguiente.
- **Paso del pedido (`step_since`)**: `material_orders.step_since` guarda cuándo entró el pedido a su paso actual y ordena las colas. El paso (`stage`, `orders/order-stage.ts`) sale del estado: `review` = `en_revision`; `receipt` = `aprobada` con al menos un comprobante `pendiente`; `waiting_club` = `aprobada` sin ninguno; `deliver` = `pagada`; `closed` = `entregada` o `cancelada`. «Atrasado» = más de 7 días en un paso que le toca al Campo (`MATERIALS_LATE_DAYS`).

### Quién opera y quién supervisa (D1)

`resolveMaterialsActor` toma el nivel territorial de `ActorScope.territorialTier()` (el guard ya lo dejó en `request.authorizationProfile`) y deriva un modo:

| Nivel del actor | Quién | Modo |
|---|---|---|
| `all` | `super-admin` | `operate`, cualquier campo (respaldo) |
| `local_field` | `director-lf`, `assistant-lf`; `admin` y `assistant-admin` anclados a un Campo y no a una unión | `operate`, solo ese campo |
| `union` | `director-union`, `assistant-union`; `admin` y `assistant-admin` anclados a una unión | `supervise`: lee los campos de la unión |
| `division` | `director-dia`, `assistant-dia`; `admin` y `assistant-admin` anclados solo a una división | `supervise`: lee los campos de la división |
| `unconfigured` | `admin` o `assistant-admin` sin ancla | 403 `ADMIN_USER_SCOPE_MISSING` en todas las rutas |
| `open` | Cargos de club (la app) | `club`: solo sus pedidos; toda lectura exclusiva del panel responde 403 `MATERIALS_PANEL_SCOPE_REQUIRED` |

El permiso sigue siendo necesario (lo exige el guard), pero **no basta**: `admin` y `assistant-admin` conservan los ocho permisos `materiales:*` por comodín y, si están anclados a una unión o división, el resolver los deja en lectura. Por eso el panel nunca deduce «puede operar» del permiso: usa `viewer.can_operate` de la API (`GET /materials/orders/counts`, `GET /materials/orders/:folio`, `GET /materials/inventory`) y `viewer.can_configure` de `GET /materials/collection`. Las reglas de acceso (`assertCanRead`, `assertCanOperate`):

- **La directiva ve los pedidos de su sección** (sacdia-backend #766, sacdia-app #342): en modo `club`, además de los propios, se leen los de la sección de la asignación activa cuando ese mismo cargo concede `materiales:read` (`materialsSectionOf`). Un permiso que venga de otro lado (rol global o concesión directa) no abre los pedidos de una sección donde la persona es solo miembro. Cancelar sigue siendo solo de quien creó el pedido (403 `order_access_denied`).
- **La tesorería paga los pedidos de su sección** (sacdia-backend #766, sacdia-app #342): `treasurer` y `secretary-treasurer` suben el comprobante de cualquier pedido de la sección de su asignación activa (`materialsPayableSectionOf`, `SECTION_TREASURY_ROLES`); el resto de la directiva, solo el de los suyos (403 `order_access_denied`). La app lo lee como la capacidad `materials.pay_section_orders`. La migración `20261226120000_materials_treasurer_payments` da a `treasurer` `materiales:read` y `materiales:upload-receipt`; no `materiales:create`: no hace pedidos.
- Leer un pedido fuera del alcance responde 404 `order_not_found` (nunca se revela que existe).
- Escribir como `supervise` responde 403 `MATERIALS_SUPERVISE_ONLY`; escribir sobre el pedido de otro campo siendo `operate`, 404.
- `PATCH /materials/config` sin campo resoluble de quien supervisa responde 400 `local_field_id_required` antes del 403.
- Esta regla **no** reutiliza la de Órdenes de pago (`resolveOrderActor`): allí un `admin` anclado a una unión que además tiene un Campo puede revisar y `assistant-admin` no; aquí manda el nivel (decisión aceptada, la alineación de Órdenes de pago queda fuera de este cambio).

Permisos del seed y la migración `20261211130000_materials_inventory_supervision_grants`: `director-union`, `assistant-union`, `director-dia` y `assistant-dia` conservan solo `materiales:read`; los roles de Campo Local, `admin` y `assistant-admin` conservan los ocho. Detalle en [rbac.md](rbac.md).

### Cola de pedidos, devoluciones y triaje

- **Una sola cola** (`GET /materials/orders?queue=`): `todo` (revisar, confirmar comprobante y entregar; ordenada por el paso actual, el que más lleva esperando primero, `step_since` ascendente), `waiting` (aprobados que esperan que el club pague y suba el comprobante), `refunds` y `closed` (`-step_since`). `step` acota `todo` a `review`, `receipt` o `deliver`; `closed` acota los cerrados a `entregada` o `cancelada`. Los contadores y el pedido más antiguo salen de `GET /materials/orders/counts`, con las mismas reglas de alcance.
- **Señales de triaje por fila**: `has_payment_data` (falso mientras el pedido está `en_revision`; después, verdadero cuando están congeladas la CLABE y el banco), `receipts.mismatch` (el último comprobante pendiente declara un monto distinto del total; D7: se muestra, nunca bloquea) y `shortage` (solo `en_revision`: alguna línea no marcada «agotado» pide más de las existencias de hoy, producto u opción de variante; es la misma regla del 409 `insufficient_stock` de aprobar). Las filas del listado no cargan con una consulta por pedido: son cuatro consultas por página.
- **Monto declarado frente al total (D7)**: el panel muestra el monto declarado del comprobante, el total del pedido y la diferencia («Cuadra» o «No cuadra»), y nunca impide aprobar el pago.
- **Devoluciones (D5)**: cancelar un pedido `pagada` deja `refund_pending = true`; la devolución se hace fuera del sistema. `POST /materials/orders/:folio/refund-done` (modo `operate`) la marca hecha: exige `cancelada` con devolución pendiente (si no, 422 `MATERIALS_REFUND_NOT_PENDING`) y guarda `refund_done_at` y `refund_done_by`, con `refund_pending = false`. La cola `refunds` lista los pedidos cancelados tras el pago con su espera; un pedido cuya devolución ya se hizo sale de ella y queda en `closed`.

### Una cuenta de cobro por campo (D6, D9)

La cuenta a la que paga el club es **una por Campo Local** y la comparten Seguros, Camporees y Materiales: son las instrucciones de pago del campo en `field_payment_order_configs` (ver [ordenes-de-pago.md](ordenes-de-pago.md)). Materiales las **lee** (`shared/collection-account.ts`, solo lectura con Prisma) como cuenta por defecto, y `material_config` guarda un override opcional («Usar otra cuenta para materiales», `use_own_account`) más el envío por defecto y la dirección de recogida. Cuenta efectiva: 1) el override, si está activo y completo (CLABE de 18 dígitos), fuente `materials`; 2) si no, la fila del campo con `active = true`, banco y titular no vacíos y CLABE de 18 dígitos (sin espacios ni guiones), fuente `field`; 3) si no, no hay cuenta. Solo cuentan los datos bancarios: un campo con instrucciones solo de efectivo no tiene cuenta para Materiales (el pago es por transferencia). Si la CLABE registrada en Órdenes de pago no tiene 18 dígitos, `field_account.usable` es falso y el campo figura sin cuenta.

- **Aprobar exige cuenta (D9)**: sin cuenta usable, 422 `MATERIALS_COLLECTION_ACCOUNT_MISSING` y no se escribe nada. En la página del pedido, el panel deja «Aprobar pedido» deshabilitado con el motivo debajo y un enlace «Ir a Cobro y entrega», y avisa en la lista de pedidos.
- **El pedido congela la cuenta al aprobar**: banco, titular y CLABE se copian al pedido; el club ve esos datos en la app.
- `GET /materials/config` (club y panel) devuelve la cuenta efectiva en los campos bancarios, más `account_source` y `use_own_account`; la app solo lee el envío y las opciones de entrega.
- `GET /materials/collection` devuelve una fila por Campo Local del alcance (también los que no tienen fila en `material_config`; sin cuenta primero) con `account_status`, `account`, `field_account`, `materials_account` (solo con `viewer.can_configure`), `orders_in_review` (pedidos del campo en `en_revision`, los que copiarán la cuenta al aprobarse), el envío, la recogida y `viewer.can_configure`. Quien no puede configurar ve la CLABE enmascarada (`•••• 1234`) en `account`; `field_account` trae siempre `clabe_masked` y, solo con `viewer.can_configure`, también `clabe` completa (solo dígitos), que es nula para los demás.
- La cuenta del campo la edita quien tiene `field-payment-orders:configure` (`director-lf`, `assistant-lf`, `admin`, `super-admin`) en Órdenes de pago › «Instrucciones de pago». Un `assistant-admin` anclado a un campo opera Materiales pero solo edita el override.

### Catálogo y existencias

- **Categorías compartidas por todos los campos.** Crea una categoría cualquier actor en modo `operate`. Editar o desactivar: `super-admin` y `admin`/`assistant-admin` anclados a un Campo, cualquier categoría; un rol de Campo Local, solo las categorías que no usa ningún producto de otro campo (si no, 403 `MATERIALS_CATEGORY_SHARED`); quien supervisa no escribe (403 `MATERIALS_SUPERVISE_ONLY`). `GET /materials/categories` trae por categoría `used_by` (los campos que la usan, sin recortar por alcance), `can_edit` y `product_count`; `products_in_my_field` solo si el alcance es un único campo. Desactivar con `PATCH` (`active = false`) falla con 409 `category_in_use` si tiene productos activos; `DELETE` (que también solo desactiva) falla con el mismo código si tiene cualquier producto, activo o no.
- **Existencias sin historial (D3)**: `POST /materials/inventory/:id/stock` con `mode` `add`, `subtract` o `set`. No guarda movimientos ni quién ajustó; el panel lo dice. No puede dejar el stock por debajo de 0 (422 `MATERIALS_STOCK_NEGATIVE`). Con variantes se ajusta una opción (`variant_option_id` obligatorio, 422 `MATERIALS_VARIANT_REQUIRED`) y el stock del producto pasa a ser la suma de sus opciones. Lo apartado en pedidos aprobados ya está descontado.
- **Sin variantes nuevas desde el panel (D4)**: el formulario de producto no crea variantes; el panel solo ajusta el stock de las opciones que ya existen.
- **Umbral de «pocas»**: 0 es agotado y de 1 a 5 son pocas existencias (`MATERIALS_LOW_STOCK_MAX = 5`, la misma regla que la tarjeta de producto de la app). `GET /materials/inventory` trae `stock_state` por producto y `counts` por categoría.
- Escribir productos, categorías y stock exige el modo `operate` y que el producto sea del campo del actor (404 si es de otro). Desactivar un producto (`PATCH` con `active = false` o `DELETE`) con partidas en pedidos abiertos (`en_revision`, `aprobada` o `pagada`) responde 409 `has_open_orders`.
- `viewer.multi_field` de `GET /materials/inventory` se calcula sobre el alcance ya acotado por `local_field_id`: con un campo elegido llega en `false` aunque el actor lea varios.

### Admin (`sacdia-admin/src/app/(dashboard)/dashboard/materials/`)

Menú **Materiales** con tres entradas: «Pedidos» (`materials-inbox`), «Catálogo» (`materials-inventory`) y «Cobro y entrega» (`materials-collection`). Todas aparecen con `materiales:read`; lo que cada actor puede hacer lo dicen los `viewer` de la API (arriba).

| Ruta | Qué es |
|---|---|
| `/dashboard/materials` | Redirige a `/dashboard/materials/orders` |
| `/dashboard/materials/orders?tab=todo\|waiting\|refunds\|closed&step=&field=&club=&entrega=&q=&closed=&page=&pageSize=` | «Pedidos de materiales»: la cola única |
| `/dashboard/materials/orders/[orderId]` | Página del pedido; `orderId` es siempre el UUID (si no es UUID, 404) |
| `/dashboard/materials/inbox`, `/request/[folio]`, `/receipts`, `/receipts/[folio]` | Redirigen a las rutas nuevas (`inbox` convierte su `tab` (`review`, `receipts`, `deliver`, `closed`) en pestaña y paso y conserva `q`; `/receipts` abre «Te toca» en «Confirmar comprobante»; en `/request/[folio]` y `/receipts/[folio]` un UUID abre el pedido y un folio se busca dentro del alcance: abre el pedido si hay exactamente uno y, si no, la pestaña «Cerrados» con esa búsqueda) |
| `/dashboard/materials/inventory`, `/dashboard/materials/categories` | Redirigen a `/dashboard/materials/catalog` (el primero conserva `q`, `cat`, `page` y `local_field_id` como `field`; el segundo abre `?tab=categories`) |
| `/dashboard/materials/catalog?tab=products\|categories&field=&cat=&program=&stock=&active=&q=` | «Catálogo» (pestañas «Existencias» y «Categorías») |
| `/dashboard/materials/catalog/new`, `/catalog/[id]/edit`, `/catalog/categories/new`, `/catalog/categories/[id]/edit` | Productos y categorías en modal interceptado (`@modal`) con página de respaldo; la edición carga `GET /materials/inventory/:id` |
| `/dashboard/materials/collection?field=` | «Cobro y entrega» |
| `/dashboard/materials/config`, `/dashboard/configuration/local-field/payment-methods` y `/delivery` | Redirigen a `/dashboard/materials/collection` (conservan el campo); «Métodos de pago» deja de ser una entrada de Configuración (D8) |

**Pedidos.** Una sola lista, ordenada por la espera más larga en el paso actual. Cuatro pestañas: «Te toca» (quien supervisa la ve como «Esperan al Campo»), «Esperan al club», «Devoluciones pendientes» y «Cerrados»; dentro de la primera, el filtro «Qué toca» (Todo, Revisar, Confirmar comprobante, Entregar). La frase de arriba resume cuántos pedidos tocan, cuántos están atrasados y el más antiguo. Filtros: campo local (solo con más de un campo en el alcance), club, entrega (solo en «Te toca»), «Mostrar» (Entregados y cancelados, solo en «Cerrados») y búsqueda por folio, club o director; el tamaño de página es 20, 50 o 100. Si algún campo del alcance no tiene cuenta de cobro, un aviso lo dice con un enlace a «Cobro y entrega» («No puedes aprobar pedidos hasta registrarla»; con varios campos, quien supervisa lee que cada Campo debe registrarla). El actor que supervisa ve la nota «Solo lectura» (en «Te toca» y en «Devoluciones pendientes») y la acción «Ver» en lugar de «Revisar», «Confirmar» o «Entregar». Las filas muestran las señales de triaje: «Faltan existencias» (`shortage`), «· no cuadra» junto al comprobante (`receipts.mismatch`) y, en «Esperan al club», la columna «Datos de pago» con «En el pedido» o «Sin datos de pago» (`has_payment_data`). El estado se muestra como una etiqueta del estado actual, sin barras de pasos.

**Pedido.** Página de dos columnas con un riel fijo: estado actual con «desde el {fecha}» y los días, y un «Ver estados» (hoja con cada paso fechado y quién lo hizo, de `actors`). Partidas con disponibilidad (Disponible, Parcial, Agotado), las existencias de hoy y «Marcar N disponibles» en lote; totales con monto declarado, diferencia y «Cuadra» o «No cuadra»; comprobantes (los PDF se ven dentro de la página); la tarjeta de pago muestra la cuenta congelada, o la que se congelará al aprobar. Acciones: «Aprobar pedido», «Aprobar pago» y «Rechazar…» (motivo de 5 a 500), «Marcar entregado», «Cancelar pedido…» (motivo de 10 a 500) y, en un cancelado con devolución pendiente, «Marcar devolución hecha». Tras actuar, ofrece el siguiente pedido que espera el mismo paso. Un actor que supervisa lee «Lo atiende el {campo}» en lugar de los botones. La pantalla ya no promete avisos al club (D11).

**Catálogo.** «Existencias» agrupa los productos por categoría con los conteos de agotados y pocas existencias; con varios campos en el alcance pide elegir uno. Filtros: campo (solo con varios campos), programa, existencias (Todas, Agotados, Pocas, con conteos), estado (Activos por defecto, Inactivos o Todos) y búsqueda por nombre o SKU; no hay selector de categoría: el filtro `cat` solo funciona si viene en la URL. Tocar un producto abre una hoja con sus cifras, el ajuste de existencias, sus datos y «Editar» y «Desactivar»; no lista los pedidos abiertos que lo incluyen. El ajuste de existencias (Sumar, Restar, Fijar) llama a `POST /materials/inventory/:id/stock` y una nota bajo la tabla avisa que «Un ajuste no deja registro de movimientos»; las variantes se muestran como subfilas con su propio ajuste. «Categorías» dice que son de todos los campos, muestra «La usan» (de `used_by`) y ofrece «Editar» solo donde `can_edit` es verdadero; si no, «La usan otros campos. Pide a Administración que la cambie.». Quien supervisa lee la nota «Solo lectura»: sin «Nuevo producto», sin menú de fila y con las existencias como texto.

**Cobro y entrega.** Un campo: estado «Lista para cobrar» o «Falta la cuenta», la cuenta efectiva con su origen («Cuenta del Campo» o el override), el interruptor «Usar otra cuenta para materiales» y el bloque «Entrega» (envío por defecto y dirección de recogida, con la nota de que cada pedido fija su envío al crearse; «Editar entrega» abre un modal con el costo de envío y la dirección de recogida, de 10 caracteres o más si se da). La cuenta del Campo se lee aquí y se edita en Órdenes de pago › Instrucciones de pago. Varios campos: tabla con los que no tienen cuenta primero y la CLABE siempre enmascarada. Con `viewer.can_configure`, la página del campo muestra la CLABE completa (la del Campo y la de la cuenta para materiales); los demás la leen enmascarada. Sin `viewer.can_configure` la pantalla es de solo lectura.

### Admin: inventario de clubes

El panel de inventario (`/dashboard/inventory`) deja de ser un selector de club con tabla y pasa a dos pantallas territoriales, alimentadas por `GET /inventory/summary` y `GET /inventory/clubs/:clubId/overview` (ver [inventario.md](inventario.md)). Es una entrada del menú, no de Materiales.

### App móvil (`sacdia-app/lib/features/materials/`)

**Verificado contra código**: 2026-11-19 (`development`; rediseño en sacdia-app #263, ajustes en #267, #268 y #269, y el panel de estado compartido de #261). La app solo cubre al club que pide: no revisa líneas, no aprueba, no valida comprobantes ni entrega (eso es del admin).

**Rutas** (`lib/core/config/route_names.dart`, `router.dart`)

| Ruta | Pantalla |
|---|---|
| `/home/materials` | `OrderHistoryView`: «Pedidos» (entrada del módulo desde el inicio) |
| `/home/materials/catalog` | `CatalogView`: «Nuevo pedido» (push fuera del shell) |
| `/home/materials/cart` | `CartView`: «Tu pedido» (carrito y confirmación en una pantalla) |
| `/home/materials/order/:folio` | `OrderReviewView`: detalle del pedido por folio o UUID |
| `/home/materials/order/:folio/receipt` | `UploadReceiptView`: subir comprobante |
| `/home/materials/product/:id` | enlace antiguo: abre el catálogo con la hoja de ese producto |
| `/home/materials/order/:folio/payment` | enlace antiguo: abre el detalle del pedido con la hoja de pago (solo si el pedido está `aprobada`) |
| `/home/materials/summary` | redirige a `/home/materials/cart` |
| `/home/materials/history` | redirige a `/home/materials` |

**Pedidos (`OrderHistoryView`)**: `GET /materials/orders/history` (hasta 100): los propios y los de la sección activa. Los pedidos se agrupan (`groupOrders`, más nuevo primero en cada grupo) en «Por atender», «En curso», «Entregados» y «Cancelados»; un grupo vacío no se dibuja.
- Un pedido que hizo otra persona dice «Lo pidió {nombre}», no entra en «Por atender» (salvo para la tesorería, que lo paga) y su estado se lee sin pedir una acción («Aprobado: falta pagar», no «Pagar $total»). La app compara `created_by` con el usuario de la sesión (`Order.isMadeBy`) (sacdia-app #342).
- «Por atender»: pedidos propios `aprobada` a los que hay que responder: sin comprobante (pagar) o con el último comprobante `rechazado` (subir otro).
- «En curso»: `en_revision`, `pagada`, y `aprobada` con comprobante pendiente o aprobado (esperando al campo local).
- Cada fila muestra miniaturas apiladas, icono y texto de estado, el folio completo en monoespaciada y el monto. Pie fijo «Nuevo pedido» (`SacFrostedFooter`), solo con `materiales:create` (pantalla `app-materials-new`: catálogo y carrito). Estados de esqueleto, vacío y error con reintento; *pull-to-refresh*.

**Catálogo (`CatalogView`)**: búsqueda, filtro por programa (tipo de club), filtro por categoría, paginación con «Cargar más» e icono de carrito. Tocar un producto abre `ProductSizesSheet`:
- Productos con variante: un paso de cantidad por talla o color. Muestra «Quedan N» (en color de advertencia con 3 o menos, `kLowStockThreshold = 3`) y «Agotada» sin selector cuando el stock es 0. Productos sin variante: un solo selector de piezas.
- El botón «Agregar N · $total» agrega todas las opciones elegidas de una vez y muestra un aviso «Se agregó … · Ver carrito».
- El carrito vive en memoria (`cartProvider`); cada línea guarda el precio del momento y la opción de variante.

**Tu pedido (`CartView`)**: productos, dos tarjetas de entrega (recoger en el campo local, o envío al club con su costo), notas opcionales, totales y botón fijo «Confirmar pedido · $total». Las opciones de entrega salen de `GET /materials/config` (`deliveryOptions`); sin configuración muestra recoger y envío. Con envío gratis el texto es «Sin costo» y no «$0.00». Al confirmar (`POST /materials/orders`) vacía el carrito, vuelve a la lista y muestra «Pedido {folio} enviado · Ver pedido». Al abrir esta pantalla se descarta el aviso «Ver carrito» del catálogo (#268).

**Detalle del pedido (`OrderReviewView`)**
- Arriba, `SacStatePanel` con el estado actual y «Paso N de 4». Al tocarlo se abre `showSacStatesSheet` con los 4 pasos: En revisión, Aprobado: falta pagar, Pagado: lo preparan y Entregado. Un pedido cancelado no tiene número de paso.
- Si el último comprobante fue rechazado, el panel pasa a «Comprobante rechazado» y se cita el `reject_reason` del revisor bajo el título «Motivo del campo local».
- Secciones: productos (cantidad × precio), totales (productos, entrega con «Sin costo» si es 0, total) y comprobantes, cuando hay.
- Una sola acción fija abajo según el estado: «Pagar $total» (pedido `aprobada` sin comprobante) o «Subir otro comprobante» (último comprobante rechazado), y solo para quien hizo el pedido o la tesorería de la sección. En los demás estados no hay acción. Al resto de la directiva el panel le dice quién tiene que pagar o subir el comprobante.
- El menú ⋯ ofrece copiar el folio y, solo a quien lo hizo y con el pedido `en_revision`, «Cancelar pedido» (último, en rojo), que pide un motivo obligatorio (`POST /materials/orders/:folio/cancel`). La app no ofrece cancelar `aprobada` ni `pagada`, aunque el backend lo permita a quien tiene `materiales:approve`.
- Los comprobantes ya guardados con un nombre generado (`image_picker_*`, `scaled_*`, un UUID suelto o vacío) se muestran como «Comprobante» o «Comprobante N» (`materials.receipts.default_name`, `receiptDisplayName`). Los nombres reales se muestran tal cual.

**Pago (`PaymentSheet`)**: hoja con el monto en grande, banco, CLABE, beneficiario y concepto (el folio), tomados del snapshot de datos bancarios que el backend copia al aprobar. Las filas de CLABE, beneficiario y concepto tienen botón de copiar de 44 pt; al copiar, el icono cambia a una marca durante 1.5 s dentro de la fila (sin animación con movimiento reducido) y los lectores de pantalla reciben «Copiado: …» como región viva. No se usa un *snackbar* porque quedaba detrás de la hoja (#269). «Ya pagué · subir comprobante» cierra la hoja y abre la pantalla de comprobante.

**Subir comprobante (`UploadReceiptView`)**: el monto llega prellenado con el total del pedido (editable; debe ser mayor a 0), la fecha es hoy (no admite futuras) y el concepto es el folio. El archivo se elige con una hoja Cámara, Galería o Archivo; PDF, JPG o PNG de hasta 10 MB (`_maxFileSizeBytes`). Muestra tarjeta de vista previa con «Cambiar archivo» y los errores junto al campo. Envía `monto_centavos`, `ref_bancaria_declarada` (el folio) y `fecha_pago`. Las fotos de cámara o galería se suben como `comprobante-<folio>.<ext>` (`friendlyReceiptUploadName`, sin caracteres fuera de letras, números, `_` y `-`); un archivo elegido con «Archivo» conserva su nombre.

**Flujo verificado de punta a punta** (iOS contra backend local, 2026-11-18/19): crear pedido; el admin resuelve la disponibilidad de cada línea (`PATCH /materials/orders/:folio/lines/:lineId`; sin eso `approve` responde `422 unresolved_lines`); `POST .../approve`; la app muestra «Pagar» y la hoja de pago; se sube el comprobante; el admin lo rechaza con motivo (la app lo muestra como «Motivo del campo local»); se sube otro; el admin lo aprueba; la app muestra «Pagado: lo preparan».

### Base de datos

`material_categories` (globales), `material_products` (por Campo Local, `UNIQUE (local_field_id, sku)`), `material_variants` (una por producto; `talla` o `color`), `material_variant_options` (stock por opción), `material_orders` (con `step_since`, `refund_done_at` y `refund_done_by` desde Materiales V2), `material_order_lines`, `material_comprobantes`, `material_folio_counters` y `material_config` (PK `local_field_id`; con `use_own_account`). Migración `20261211131000_materials_v2_queue_and_collection`; detalle en [SCHEMA-REFERENCE.md](../database/SCHEMA-REFERENCE.md). La cuenta de cobro por defecto sale de `field_payment_order_configs`, no de `material_config`. Enums: `MaterialOrderEstado`, `MaterialDisponibilidad`, `MaterialComprobanteStatus`, `MaterialVariantType`, `MaterialEntrega` (`recoger`, `envio`).

## Relacion con otros dominios

- `GET /api/v1/payment-obligations/pending` incluye pedidos de materiales; con el pedido `aprobada`, el último comprobante decide: ninguno `PAYMENT_DUE`, pendiente `UNDER_REVIEW`, rechazado `PROOF_REJECTED` (sacdia-backend #766) (ver [ordenes-de-pago.md](ordenes-de-pago.md)).
- La cuenta de cobro de Materiales es la de las instrucciones de pago del Campo Local de Órdenes de pago (ver «Una cuenta de cobro por campo»).
- El inventario de los clubes (territorio y panel) vive en [inventario.md](inventario.md); no tiene relación con las existencias de este catálogo.

## Gaps y pendientes

- La descripción Swagger de `POST /materials/orders/:folio/approve` dice que asigna el folio, pero el folio se asigna al crear el pedido.
- No hay notificaciones push ni correo en los cambios de estado; solo logs (decisión D11 de Materiales V2).
- La devolución se hace fuera del sistema: el panel solo registra quién la hizo y cuándo (`refund-done`); no mueve dinero ni avisa al club.
- La app solo permite cancelar pedidos `en_revision`; el backend admite cancelar también `aprobada` y `pagada` a un operador.
- Los comprobantes `pendiente` que quedan en un pedido ya pagado o cancelado siguen pendientes (las colas solo miran los de `aprobada`); queda como seguimiento.
- El ajuste de existencias no deja historial ni autor (D3).
- El modelo de estados de la app tiene 4 pasos (en revisión, aprobado, pagado, entregado), sin un paso aparte para el comprobante pendiente de validación: un pedido `aprobada` con comprobante pendiente se muestra como «Revisando tu pago» dentro del paso 2.
