# Camporees

**Estado**: IMPLEMENTADO

## Descripcion de dominio

Los camporees son eventos institucionales centrales en la vida de los clubes de Conquistadores y Aventureros. Son campamentos competitivos organizados a nivel de campo local (camporees locales) o de union (camporees de union) donde los clubes participan en actividades de evaluacion: orden cerrado, nudos, primeros auxilios, cocina al aire libre, orientacion, campismo, conocimiento biblico y otras disciplinas. Los camporees representan la culminacion del trabajo formativo del club durante un periodo.

El modelo de datos contempla dos niveles de camporees: locales (`local_camporees`) organizados por el campo local, y de union (`union_camporees`) que agrupan clubes de todo el territorio de la union. Los camporees de union pueden referenciar campos locales participantes (`union_camporee_local_fields`). Cada camporee admite inscripcion de clubes (`camporee_clubs`), registro de miembros individuales (`camporee_members`), pagos (`camporee_payments`), fechas limite opcionales (`club_registration_deadline`, `member_registration_deadline`, `payment_deadline`), cierre explicito de inscripción de clubes (`club_registration_closed_at/by`), apertura configurable de clubes (`club_registration_opens_at`, nula para apertura inmediata), timezone IANA auditable, apertura configurable de agenda (`agenda_visible_from`) y ubicación con dirección textual más coordenadas opcionales (`lat`, `long`) para vista de mapa.

La fase operativa se resuelve por calendario local en la timezone del camporee: `preparation`, `registration_open`, `registration_closed`, `in_progress` y `finished`. Durante y después del evento prevalecen `in_progress`/`finished`; para inscripción de clubes se conserva la disposición independiente `not_open_yet | open | late_approval_required | manually_frozen`. El deadline es inclusivo, el cierre manual tiene prioridad y la aprobación tardía no se habilita antes de la apertura.

La inscripcion de miembros en camporees tiene implicaciones directas con el modulo de seguros: para participar en un camporee, los miembros generalmente requieren un seguro activo de tipo CAMPOREE o GENERAL_ACTIVITIES. Esta relacion esta modelada en la tabla `camporee_members` que referencia `member_insurances`.

## Que existe (verificado contra codigo)

### Backend (CamporeesModule)

- **Controller**: `src/camporees/camporees.controller.ts`
- **Service**: `src/camporees/camporees.service.ts`
- **Guards**: JwtAuthGuard, PermissionsGuard, ClubRolesGuard
- **Uploads**: `POST /camporees/:camporeeId/payments/:paymentId/voucher` exige JPG/PNG/WebP/PDF ≤10 MB y magic bytes alineados al MIME (`FileValidationPipe` + chequeo en servicio).
- **Endpoints principales**:
  - `GET /api/v1/camporees` — Listar camporees
  - `POST /api/v1/camporees` — Crear camporee local (`camporees:create`: solo el Campo local y por encima; los roles de club ya no escriben camporees, migración `20261203120000_club_roles_drop_camporee_writes`); body admite `local_camporee_place`, `lat?`, `long?`, `club_registration_deadline?`, `member_registration_deadline?`, `payment_deadline?`, `agenda_visible_from?`
  - `GET /api/v1/camporees/:camporeeId` — Obtener camporee por ID
  - `PATCH /api/v1/camporees/:camporeeId` — Actualizar camporee local; body admite `lat?`, `long?`, fechas limite opcionales y `agenda_visible_from?`
  - `DELETE /api/v1/camporees/:camporeeId` — Desactivar camporee (`camporees:delete`: Campo local y niveles superiores según la política de territorio; el director de club ya no, desde 2026-12-03)
  - `GET|POST /api/v1/camporees/union` — Listar/crear camporees de union; body admite fechas limite opcionales y `agenda_visible_from?`
  - `GET|PATCH|DELETE /api/v1/camporees/union/:camporeeId` — Obtener, actualizar o desactivar camporee de union
  - `POST /api/v1/camporees/:camporeeId/register` — Registrar miembro en camporee; el backend infiere `camporee_type='local'` desde el endpoint
  - `GET /api/v1/camporees/:camporeeId/members` — Listar miembros del camporee
  - `DELETE /api/v1/camporees/:camporeeId/members/:userId` — Remover miembro del camporee (roles: director, subdirector)
  - `POST /api/v1/camporees/:camporeeId/members/:memberId/payments` — Registrar pago. Body usa `paid_at` y `payment_type` en `inscription|materials|other`
  - `PATCH /api/v1/camporees/payments/:camporeePaymentId/approve|reject` — Aprobar o rechazar pago tardio; usa `camporee_payment_id` UUID
  - `POST /api/v1/camporees/:camporeeId/club-registration/close|reopen` — Cerrar o reabrir inscripción de clubes de camporee local
  - `POST /api/v1/union-camporees/:camporeeId/club-registration/close|reopen` — Cerrar o reabrir inscripción de clubes de camporee de unión
  - `GET|POST /api/v1/local-camporees/:camporeeId/staff` — Listar o agregar personal del camporee local
  - `GET /api/v1/local-camporees/:camporeeId/staff-candidates` — Listar candidatos de personal del camporee local
  - `GET|POST /api/v1/union-camporees/:camporeeId/staff` — Listar o agregar personal del camporee de unión
  - `GET /api/v1/union-camporees/:camporeeId/staff-candidates` — Listar candidatos de personal del camporee de unión
  - `PATCH|DELETE /api/v1/camporee-staff/:staffMemberId` — Editar o desactivar una persona del roster
  - `GET /api/v1/local-camporees/:camporeeId/events` — Listar eventos registrados del camporee local
  - `GET /api/v1/union-camporees/:camporeeId/events` — Listar eventos registrados del camporee de unión
  - Sedes reutilizables para la agenda: ver [camporee-venues.md](camporee-venues.md)

### Admin

- **CRUD completo**: Lista con creacion/eliminacion, pagina de detalle con tarjeta de info y tabs de información, miembros, clubes, pagos, órdenes de pago, pedidos, insumos, eventos, jueces, puntajes y ranking (incluida la pestaña «Personal» con el roster de personal, admin #306), dialog de creacion/edicion, registro de miembros con validacion de seguro, remocion de miembros
- Los formularios de camporee local y de unión capturan dirección textual, fechas limite opcionales y coordenadas opcionales (`lat`, `long`) como par obligatorio: se guardan ambas o ninguna. El admin fija el par con el mismo mapa de Google Maps que clubes (buscar / clic / arrastrar pin); sin `NEXT_PUBLIC_GOOGLE_MAPS_API_KEY` muestra el aviso de configuración.
- El create/edit local no usa `GET /admin/local-fields` (403 para director-lf y bounce a login). Carga `GET /catalogs/local-fields` filtrado por territorio; director-lf ve su campo bloqueado.
- El admin carga primero el roster operativo del camporee y luego asigna personas específicas a cada actividad/evento; no se fuerza que cada actividad tenga cocina/admin/apoyo/jueces.
- El cierre de inscripción de clubes congela las secciones que podrán recibir puntajes y asignaciones de jueces; la inscripción de miembros sigue controlada por `member_registration_deadline`.
- El detalle admin (`/dashboard/campamentos/[id]` y `/dashboard/campamentos/union/[id]`) expone cerrar/reabrir inscripción de clubes (`POST .../club-registration/close|reopen`, permiso `camporee_events:update`). Close exige secciones `registered`/`approved`. Reopen queda bloqueado si hay puntajes o asignaciones de jueces. Las pestañas Jueces y Puntajes muestran el gate mientras `club_registration_closed_at` esté vacío.
- Fechas de calendario (`start_date`/`end_date` como `YYYY-MM-DD`) se muestran por el prefijo ISO, no con `new Date(dateOnly)` en TZ local: evita overlay de hidratación y el desfase 21–23 → 20–22. Ranking y puntajes usan números tabulares ASCII (`formatTabularNumber`) sin agrupación ICU. El nav no cambia árbol colapsado/expandido hasta hidratar.
- Reutiliza el cliente API existente (`lib/api/camporees.ts`) y las server actions (`lib/camporees/actions.ts`)

### App Movil

- **4 screens**: lista de camporees, detalle con preview de miembros, selector/registro múltiple de miembros desde la sección activa, lista de miembros con opcion de remocion
- La lista móvil pide `GET /camporees?active=true&club_type_id=&limit=100` de la sección activa (1=Aventureros, 2=Conquistadores, 3=Guías Mayores) y vuelve a filtrar en cliente con `includes_adventurers` / `includes_pathfinders` / `includes_master_guides`. El alcance de campo local o unión lo aplica el API. Un camporee mixto sigue visible para cada tipo incluido. Sin sección activa no se envía `club_type_id` (catálogo territorial). El admin no envía el query.
- La pantalla principal muestra solo camporees cuyo `end_date` es hoy o posterior. Los ya cerrados quedan en Histórico, con el mismo alcance. Ahí el detalle es consulta: se ven asistentes, órdenes, eventos y puntajes, y se ocultan inscribir sección, agregar o quitar asistentes, pedidos y suministros.
- La lista móvil de camporees muestra directamente las tarjetas disponibles, sin hero/resumen decorativo superior, para ahorrar espacio útil.
- La UI móvil muestra las fechas como rango único y los montos con el símbolo de moneda antes de la cantidad (ej. `$450`) tanto en lista como en detalle. `start_date`/`end_date` se parsean por prefijo `YYYY-MM-DD` (`SacDateFormatter.parseCalendarDate`); no `DateTime.parse` + `toLocal()`, que en México convierte 21–23 ago en 20–22.
- El detalle usa canvas `surfaceVariant` para que las cards blancas se separen. Identidad (nombre + chips) arriba; fechas/costo/campo en una sola SacCard; ubicación con preview 16:9. No hay banner “Detalle del Camporí” que repita las fechas. La descripción se oculta si solo repite el nombre. Segmented **Detalle / Asistentes / Eventos / Agenda** bajo el AppBar (la tab bar de la app no se toca). Detalle: identidad, facts, ubicación, inscripción de sección. Asistentes: roster, inscribir participantes, insumos/pedidos. Eventos: solo actividades con puntuación oficial y clasificación. Agenda: programa cronológico de todos los tipos de evento (competencia, espiritual, recreativo, descanso, etc.). Al tocar ubicación abre mapas externos.
- Directores, subdirectores, secretarios, secretarios-tesoreros, tesoreros y consejeros pueden ver Eventos y Agenda, y la clasificación oficial (`GET /local-camporees/:id/leaderboard` o `GET /union-camporees/:id/leaderboard`) desde Eventos. La clasificación va debajo de los eventos puntuados.
- Acceso rápido muestra **Evaluar camporee** sólo si `GET /camporee-judges/me/assignments` trae al menos una asignación activa `primary` con `can_submit_score`. Loading/error no pintan el atajo (sin flash para no jueces).
- Un juez sin club (coordinación, pastor o supervisión) ve la misma entrada como tarjeta en su inicio, y sus rutas permitidas suman solo la bandeja de juez y la captura de puntaje (`judge_route_access.dart`; sacdia-app #342).
- En el detalle móvil, Detalle / Asistentes / Eventos / Agenda parten el contenido. Eventos y Agenda sólo para director, subdirector, secretario, tesorero, secretario-tesorero y consejero.
- La lista móvil de Eventos es mínima: icono, nombre y puntaje total, filtrada a `scoring_enabled` (o tipo `scoring` si el preview no manda el flag). Al entrar al evento se muestra el detalle completo con tipo, día/hora si la agenda está liberada, puntaje, lugar, descripción, personal asignado y horarios/bloques cuando existan.
- La pestaña Agenda lista todas las instancias (competencia, espiritual, recreativo, descanso y demás) en orden cronológico, día 1 → último día, por hora. Si un evento tiene bloques, cada bloque es una fila. Antes de `agenda_visible_from` no se muestran hora, día ni sede.
- Capa de datos completa: entidades, modelos, datasource, repositorio, providers
- Rutas configuradas en GoRouter

### Base de datos

- `local_camporees` — Camporees a nivel de campo local; incluye `local_camporee_place`, `lat`, `long`
- `union_camporees` — Camporees a nivel de union; incluye `union_camporee_place`, `lat`, `long`
- `union_camporee_local_fields` — Campos locales participantes en camporees de union
- `camporee_clubs` — Clubs inscritos en camporees
- `camporee_members` — Miembros inscritos en camporees (referencia `member_insurances`)
- `camporee_payments` — Pagos de miembros inscritos; PK runtime `camporee_payment_id` UUID, `paid_at` como fecha de pago y `payment_type` en `inscription|materials|other`
- `camporee_staff_members` — Roster operativo del camporee con categorías descriptivas (`judge`, `administrative`, `kitchen`, `support`, `spiritual`, `leadership`, `other`)
- `camporee_event_staff_assignments` — Asignaciones flexibles de personas a eventos/actividades (`responsible`, `assistant`, `evaluator`, `support`)

## Requisitos funcionales

1. Directores y subdirectores deben poder crear y gestionar camporees
2. Los camporees deben tener nombre, fechas, ubicacion, tipo (local/union) y descripcion
3. El sistema debe permitir inscribir miembros individualmente en un camporee
4. Debe ser posible listar los miembros inscritos en cada camporee
5. El registro de miembros debe validar requisitos (seguro activo, membresia vigente)
6. Los camporees deben poder desactivarse (soft delete) sin perder datos historicos
7. El panel admin debe permitir CRUD completo de camporees con gestion de miembros
8. La app movil permite ver camporees disponibles, inscribirse y gestionar miembros inscritos
9. El campo local o la unión debe poder cargar el personal operativo del camporee antes de configurar actividades.
10. Cada actividad/evento puede tener un responsable y apoyos/evaluadores sólo si aplica.
11. La configuración de scoring oficial se habilita sólo después de cerrar la inscripción de clubes.

## Decisiones de diseno

- **Dos niveles de camporees**: El modelo distingue camporees locales y de union con tablas separadas, permitiendo diferente estructura organizativa
- **Inscripcion individual**: Los miembros se registran individualmente, no como club completo, permitiendo control granular de participacion
- **Vinculacion con seguros**: `camporee_members` referencia `member_insurances`; un seguro activo `CAMPOREE` o `GENERAL_ACTIVITIES` es elegible para camporees. La app muestra el estado de seguro del miembro en el selector, pero no solicita capturar manualmente `insurance_id`
- **Inscripción sin puntaje anual**: `camporee_clubs` y `camporee_members` conservan asistencia/participación como registro operativo e histórico; ya no otorgan puntos al ranking anual.
- **Cierre explícito de clubes**: `club_registration_closed_at` no reemplaza `club_registration_deadline`; el cierre congela secciones competitivas para scoring, mientras `member_registration_deadline` controla participantes/personas.
- **Personal operativo separado de jueces de scoring**: `camporee_staff_members` describe capacidades generales del camporee; `camporee_event_staff_assignments` asigna personas a la agenda; `camporee_judges` y `camporee_event_judge_assignments` siguen siendo la autoridad de scoring por sección/evento.
- **Autorizacion estricta**: Solo director puede eliminar camporees; director y subdirector pueden crearlos y gestionarlos. La lectura de eventos en app se habilita para roles operativos de club: director, subdirector, secretario, secretario-tesorero, tesorero y consejero.
- **Apertura de agenda**: `agenda_visible_from` controla cuándo la app puede mostrar día/hora/sede/bloques de eventos. Si está vacío, la agenda completa se abre al iniciar el camporee (`start_date`). Antes de esa fecha, el endpoint preview sólo expone listado, tipo, descripción/requisitos y puntos.

## Fase, contadores y regla de escritura (En `development` (PRs sacdia-backend #719, sacdia-admin #338 y sacdia-app #328, mergeados))

- **Fase**: `GET /camporees`, `GET /camporees/:id`, `GET /camporees/union` y `GET /camporees/union/:camporeeId` devuelven `phase` ∈ `preparation`, `registration_open`, `registration_closed`, `in_progress`, `finished`, calculada por `CamporeeLifecyclePolicy.resolve` desde las fechas (incluida `club_registration_opens_at`, presente en listado y detalle).
- **Contadores (solo filas de listado, no el detalle)**: `enrolled_clubs_count` y `enrolled_people_count` (filas activas en estado `registered` o `approved`; distinto del default de `GET .../clubs`, que también incluye `rejected`), `pending_count` (clubes + miembros + pagos pendientes, el mismo conjunto que `/pending`) y, solo en filas de unión, `local_fields_count` (campos locales participantes activos).
- **Escritura de camporees locales**: la lectura sigue siendo territorial (campo local, unión, división). Escribir (PATCH/DELETE, eventos, sedes, pagos, aprobaciones y crear con `POST /camporees`) lo permiten el campo local dueño y los roles de ámbito admin (`super-admin`, `admin`, `assistant-admin`) dentro de su territorio, aunque lleven `union_id` o `division_id`. `director-union`, `assistant-union`, `director-dia` y `assistant-dia` sin rol admin son de solo lectura (para la División, también en camporees de unión; ver «División solo lee»): 403 `CAMPOREE_LOCAL_FIELD_ACCESS_DENIED`. Implementado en `validateTerritoryScope(..., access: 'read' | 'write')` y en `CamporeesService.assertCanManageLocalField` (creación); detalle en [rbac.md](rbac.md).
- **División solo lee** (sacdia-backend #766): en camporees locales y de unión, quien solo tiene rol territorial de División recibe 403 en crear, editar, desactivar, aprobar, abrir o cerrar inscripción y en las escrituras de eventos, plantillas, sedes, personal y preparación de la puntuación (rúbricas, jueces y sus asignaciones), la biblioteca y oferta de pedidos y la configuración de insumos. Con un cargo de club conserva inscribir o cancelar clubes, registrar o quitar miembros y participantes y registrar pagos con su comprobante. Quien esté asignado como juez puede enviar sus puntajes. El panel oculta esas acciones (sacdia-admin #380).
- **Fechas inválidas** (sacdia-backend #766): 400 con `CAMPOREE_DATE_RANGE_INVALID`, `CAMPOREE_REGISTRATION_WINDOW_INVALID` o `CAMPOREE_DEADLINE_AFTER_START` y el campo en `data.field`.
- **Camporees de unión**: las rutas de creación de eventos, sedes, personal y puntuación usan `organizerOnly`; solo escribe la unión organizadora (o un rol admin cuya unión sea la organizadora) y un campo local participante recibe 403.
- **Capability**: `camporees.manage_territory` en `GET /auth/me` (`data.authorization.capabilities`) es verdadera para `super-admin`, `admin` y `assistant-admin`; catálogo generado actualizado en backend, admin y app.
- **Admin**: el hub `/dashboard/campamentos` es un solo listado mixto (local + unión) agrupado por fase; `/campamentos/union` redirige a `?scope=union` y `/campamentos/jueces` redirige al detalle con `?tab=puntuacion`. El detalle usa `?tab=`: `ahora` (default), `inscripciones`, `programa`, `logistica`, `puntuacion`, `datos`, y sub-vistas `?view=` (inscripciones: `summary`, `pending`, `members`, `clubs`, `payments`; programa: `agenda`, `staff`; logística: `summary`, `merchandise`, `orders`). Los valores antiguos se mapean: `summary`→`ahora`, `registrations`→`inscripciones`, `money`→`inscripciones` con `view=payments`, `program`→`programa`, `scores`→`puntuacion`. La fase se muestra como un solo chip y todas las fases abren en una hoja. La dirección de unión y división ve los camporees locales en solo lectura (sin aprobar ni rechazar pendientes); los admin usan la capability `camporees.manage_territory`.

## Gaps y pendientes

- **Sin logística de inventario/compras**: El roster permite asignar responsables de cocina/apoyo/administración a actividades, pero no gestiona inventario, compras, transporte o alojamiento. Los pedidos de mercancía del camporee (playeras, gorras, materiales formativos) son un dominio aparte —no logística de cocina—: ver [camporee-orders.md](camporee-orders.md).

## Órdenes de pago territoriales (IMPLEMENTADO 2026-08-12)

La inscripción de miembros es payment-first mediante `field_payment_orders` grupales. Implementación en `sacdia-backend/src/field-payment-orders/` (migración `20260812220000_field_payment_orders`).

- **Ningún camporee es gratis**: clubes y personal de apoyo siempre pagan inscripción; `registration_cost` null/0 es error de configuración (`FIELD_PAYMENT_ORDER_COST_NOT_CONFIGURED`). Solo jueces (`camporee_judges`) y staff del Campo Local/Unión (`camporee_staff_members`) no pagan; sus flujos son independientes del register de miembros y no cambian.
- **Emisión**: `POST /camporees/:camporeeId/payment-orders` (permiso `field-payment-orders:create`). Valida camporee local activo, club/sección inscrita, membresía activa, seguro vigente por beneficiario y deadline de registro de miembros.
- **Fulfillment**: al aprobar el comprobante (bandeja LF, maker-checker) se crean los `camporee_members` con estado aprobado y un `camporee_payments` de inscripción `approved` por línea, en la misma transacción, enlazados a las líneas de la orden. No se materializan miembros ni pagos antes del approve.
- **Flag `field_payment_orders_v1`** (`system_config`, lista JSON de `local_field_id`): ON → `POST /camporees/:id/register` de miembros queda bloqueado (`FIELD_PAYMENT_ORDER_LEGACY_DISABLED`); la orden es la única vía. OFF → register directo legacy intacto (la app muestra el flujo legacy).
- **App**: con flag ON, Inscribir participantes abre directo la selección de beneficiarios (seguro vigente y aún no inscritos: `registered`/`pending_approval`/`approved`). El detalle del camporee, en Asistentes, lista las órdenes de inscripción ya emitidas para ese evento. Loading y error del contexto siguen fail-closed y no pintan el register legacy. El admin muestra pestaña "Órdenes de pago" en el detalle del camporee local.
- **Expiración de órdenes**: `field_payment_orders.expiry_days` (`system_config`), default 15 días; lazy expiry libera a los beneficiarios para una nueva orden.
- `camporee_payments` sigue existiendo como ledger de inscripción: el fulfill de órdenes lo escribe al aprobar. El admin (pestaña Pagos) une esos renglones con órdenes `APPROVED` / `PROOF_SUBMITTED` del mismo camporee y usa `max(legado, orden)` por miembro para no doble-contar. El badge de la pestaña y el listado de movimientos usan esa misma unión (la fila real de `camporee_payments` gana si ya existe). Con órdenes presentes, el botón legado "Registrar pago" se oculta.

### Camporees de unión (v1.1, IMPLEMENTADO 2026-08-13)

Decisión de negocio (opción A, `docs/audit/DECISIONS-PENDING.md`): **el campo local cobra** la inscripción del camporee de unión y reporta internamente a la unión; el traslado del dinero LF → Unión es físico, fuera del sistema. La unión ve el pago reflejado en los `camporee_members` creados por el approve.

- **Emisión**: `POST /union-camporees/:camporeeId/payment-orders`. Valida camporee de unión activo, que el LF del emisor esté en `union_camporee_local_fields` (activo), sección inscrita (`camporee_clubs.union_camporee_id`), seguro vigente y deadline. Costo: `union_camporees.registration_cost` (uniforme para todos los campos).
- **Modelo**: `field_payment_orders.union_camporee_id` (migración `20260813130000`); CHECK exige exactamente una referencia (`local_camporee_id` XOR `union_camporee_id`) para purpose CAMPOREE.
- **Fulfillment**: crea `camporee_members` con `camporee_type: 'union'` + `union_camporee_id`, mismo maker-checker y revisores del Campo Local.
- **Gating legacy**: `POST /camporees/union/:id/register` queda bloqueado (`FIELD_PAYMENT_ORDER_LEGACY_DISABLED`) cuando el LF del club del miembro tiene el flag activo.
- **Filtros**: `GET /payment-orders` y `/payment-orders/review-queue` aceptan `union_camporee_id`.
- **App**: ruta de emisión `/camporee/:id/payment-orders/issue?type=union`. **Admin**: pestaña "Órdenes de pago" también en el detalle de camporees de unión.

## Inscripción contextual de la sección activa

- `GET /camporees/:camporeeId/section-registration` (`camporees:read`) devuelve el estado de inscripción de la sección activa del actor.
- `POST /camporees/:camporeeId/section-registration` (`camporees:register_active_section`) inscribe la sección activa; no acepta un ID de sección del cliente.
- `POST /camporees/:camporeeId/participants` (`attendance:manage`) es el alias contextual para registrar participantes con la sección activa del director. Responde 422 `CAMPOREE_SECTION_REGISTRATION_REQUIRED` o `CAMPOREE_MEMBER_OUTSIDE_ACTIVE_SECTION`.

## Pedidos de artículos (IMPLEMENTADO PARCIAL)

Canon: [camporee-orders.md](camporee-orders.md). Bounded context independiente; no extiende `field_payment_orders`, Materials, `camporee_payments`, recursos ni inventario de club. ADR [#9](../api/ARCHITECTURE-DECISIONS.md#9-bounded-context-camporee-orders-independiente-de-materials-y-fieldpaymentorders).

Una sección inscrita puede emitir uno o más pedidos de artículos con líneas nominadas a miembros inscritos (`registered` \| `approved`). El pago es independiente de la inscripción. El campo local cobra (también en camporee de unión).

Integrado en `development` (migración `20260824190000_camporee_orders`; admin `/dashboard/campamentos/pedidos/*`; app `lib/features/camporee_orders`). Las 27 rutas están en `ENDPOINTS-LIVE-REFERENCE.md`. Los insumos de cocina por sección son otro dominio: ver [camporee-supplies.md](camporee-supplies.md). Settings: `orders_enabled` (default `false`), `orders_opens_at`, `orders_deadline` en `GET`/`PATCH` del camporee; no hay `GET` dedicado de orders-settings.

## Estado de implementacion

- **Prioridad**: Completo — backend, admin y app implementados con CRUD completo; el admin incluye detalle de camporee local y de unión, con eventos/agenda por scope; la app registra miembros desde una lista de la sección activa y el backend infiere el tipo de camporee
- ✅ Approval UI: Aprobacion/rechazo de inscripciones de clubes, miembros y pagos desde el admin panel (ver [aprobaciones-camporees](aprobaciones-camporees.md))


## Scoring oficial por rúbricas

El puntaje competitivo del camporee se registra por evento y sección de club. Un evento puntuable usa `camporee_events.scoring_enabled=true` y debe tener rúbricas activas en `camporee_event_rubrics`; la suma de `max_points` de las rúbricas debe igualar `camporee_events.max_points`. `PATCH` de evento con scoring activo rechaza un `max_points` distinto de esa suma (`CAMPOREE_SCORING_RUBRIC_SUM_MISMATCH`); si todavía no hay rúbricas activas, el chequeo se omite. Los templates reutilizables pueden definir rúbricas en `camporee_event_template_rubrics`; al clonar un template puntuable, esas rúbricas se copian al evento.

Reglas vigentes:

- La inscripción/asistencia no puntúa ranking anual; queda como operación e historia.
- El resultado oficial vive en `camporee_event_section_results` y se deriva de `camporee_event_score_submission_items`.
- Si hay varios jueces para la misma sección/evento, no se promedia: sólo el juez `primary` activo puede enviar puntaje oficial desde app.
- Jueces `assistant` quedan como apoyo/auditoría y no envían puntaje oficial.
- **Nadie es juez principal de su propia sección** (sacdia-backend #766, sacdia-admin #380): quien pertenece hoy a la sección, con cargo o como miembro, no puede ser su `primary`; sí su `assistant`. El servidor lo rechaza al asignar, ascender, reactivar y enviar el puntaje (409 `CAMPOREE_SCORING_JUDGE_OWN_SECTION`). El panel deshabilita a esa persona en la lista («es de esta sección») y avisa si un juez ya asignado quedó impedido y falta el puntaje; la app no le ofrece capturarlo. Al cambiar de juez, si el nuevo es rechazado, el panel devuelve al anterior.
- **El puntaje se abre cuando el evento comienza** (sacdia-backend #766, sacdia-app #342, sacdia-admin #380): antes de esa hora nadie registra puntaje ni «no se presentó», tampoco el campo local, la unión o un administrador (409 `CAMPOREE_SCORING_EVENT_NOT_STARTED`). La hora es el día del evento (`day_number`, 1 = primer día del camporee) a su `starts_at`, en la zona horaria del camporee; sin `starts_at`, las 00:00 de ese día. Pasar el evento a `en_curso` lo abre antes; `realizado` queda abierto. La app muestra «Se abre el …» en la bandeja del juez y deja leer los criterios sin capturar; el panel muestra la hora en lugar del formulario.
- En admin, el roster de jueces se carga seleccionando usuarios desde un buscador con foto, nombre, rol y cargo; no se debe pedir al operador capturar UUIDs manualmente.
- Sólo pueden agregarse al roster usuarios elegibles: mayores de 18 años, usuarios con rol global `pastor`, o usuarios con investidura activa en clase de Guías Mayores. La UI filtra candidatos y el backend vuelve a validar antes de crear el juez.
- Las mutaciones de rúbricas, asignaciones de jueces y captura de puntaje oficial requieren que la inscripción de clubes esté cerrada (`club_registration_closed_at`), porque las secciones competitivas ya deben estar congeladas.
- Reabrir inscripción de clubes sólo es válido si todavía no existen asignaciones de jueces ni resultados activos de scoring.
- La app móvil muestra la bandeja de evaluaciones sólo para asignaciones `primary` activas del juez autenticado y envía un ítem por rúbrica. El atajo vive en Acceso rápido y navega a `/judge-assignments` (no anidar bajo `/camporee/:camporeeId`; GoRouter lo interpretaría como id). La bandeja agrupa por evento: una card por prueba y filas tappable por club (sin CTA coral repetido). No muestra pendiente/cargado: el GET de asignaciones no trae estado de puntaje. La captura (`/camporee-events/:eventId/sections/:clubSectionId/score`) usa stepper +/−, total en barra inferior y no pinta el total en verde cuando el puntaje es 0. Cada criterio muestra su máximo. Si `min_points` del evento es mayor que cero, la barra lo muestra y el total visible sube a ese piso cuando la suma queda debajo; el POST sigue enviando los puntos capturados por criterio.
- `assistant-lf`, `director-lf`, `assistant-union` y `director-union` pueden registrar puntaje manual dentro de su scope; `admin`, `assistant-admin` y `super-admin` generan override administrativo auditado. El permiso genérico `camporee_events:update` no basta.
- `camporee_event_section_results` mantiene un único resultado activo por `camporee_event_id + club_section_id`; submissions anteriores quedan auditables.
- Si la sección ya tiene un resultado oficial, la captura de la app no abre el formulario: muestra los puntos por criterio, el total y quién evaluó. El juez principal sólo puede enviar una calificación oficial por evento/sección. `source` se deriva en servidor: una intención `admin_override` enviada por un gestor territorial queda `manual_lf`; sólo admins globales permitidos producen `admin_override`.
- Si la suma enviada queda bajo `camporee_events.min_points` y el mínimo es mayor que cero, el backend guarda el total ajustado al mínimo; si no hay mínimo, conserva el total enviado.
- El estado `no_show` marca "club no se presentó": se guarda `score_status='no_show'`, `is_no_show=true`, no requiere ítems de rúbrica y asigna el mínimo del evento; si no hay mínimo configurado, asigna `0`.
- La captura con `Idempotency-Key` usa un lock bigint basado en hash de 64 bits para actor+clave y luego `pg_advisory_xact_lock(eventId::integer, clubSectionId::integer)`. Los casts explícitos son necesarios porque Prisma enlaza números JavaScript como `INT8` y PostgreSQL debe resolver el overload `(integer, integer)`. Los keyspaces quedan separados; una colisión teórica del hash sólo sobre-serializa. Si aun así aparece P2002, el backend relee y devuelve replay o conflicto canónico.
- Cada submission conserva la suma cruda (`raw_awarded_points`), el ajuste del mínimo (`minimum_adjustment_points`) y el total oficial. Una clave usada con payload canónico diferente devuelve `IDEMPOTENCY_KEY_REUSED`.
- Una corrección manual contra un resultado existente debe comparar `expected_active_result_id` (leído de `active_result_id` en scoring-targets) y guardar motivo no vacío en `notes`; si falta devuelve `CAMPOREE_SCORING_OVERRIDE_REASON_REQUIRED`, y si cambió el resultado devuelve `CAMPOREE_SCORING_RESULT_STALE` sin desactivar nada.
- En un receipt, `active=true` es el snapshot de emisión y se mantiene en replays; el estado actual del resultado puede ser inactivo si luego fue reemplazado.
