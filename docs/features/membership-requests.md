# Membership Requests (solicitudes de membresia)

**Estado**: IMPLEMENTADO (el estado «consentimiento pendiente» de menores sin cuenta pertenece a la Fase 2 de perfiles familiares, en `feat/family-profiles`, Pendiente de merge (PR #530 de sacdia-backend, PR #178 de sacdia-app, PR #243 de sacdia-admin); ver [family-profiles.md](family-profiles.md))
**Verificado contra código**: 2026-10-19 (backend `feat/family-profiles` `422433c0`; admin `4a50314`; las secciones sin marca de perfiles familiares conservan su verificación anterior)

## Descripcion de dominio

Este dominio cubre la revision de solicitudes pendientes para ingresar o asumir un rol dentro de una seccion de club. En runtime, la solicitud inicial se crea desde el paso 3 de post-registro (`POST /api/v1/users/:userId/post-registration/step-3/complete`) sobre `club_role_assignments`; no hay una tabla paralela ni un endpoint separado de creacion. En ese paso `country_id`, `union_id` y `local_field_id` son opcionales: el pais, la union y el Campo del usuario se derivan de la seccion elegida; si vienen y no coinciden, 400 `POST_REG_CLUB_LOCATION_MISMATCH`, y si la seccion no tiene un club resoluble, `POST_REG_CLUB_NOT_FOUND`. El paso 3 rechaza a quien es mayor que el tipo de club elegido: 400 `POST_REG_AGE_ABOVE_CLUB_TYPE` (Aventureros 4-9, Conquistadores 10-15, Guías Mayores sin tope; el rango sale del catálogo de clases). Quien ya tiene un cargo activo en esa sección (directiva, consejería) no pasa por ese control ni crea solicitud; si cursa Guía Mayor conserva esa clase.

La solicitud vive sobre una asignacion anual de rol y reutiliza los mismos actores de gestion de miembros del club. Cuando una solicitud se aprueba, la asignacion pasa a estado activo (para un menor sin cuenta, solo si su consentimiento esta verificado, ver «Menores sin cuenta: consentimiento pendiente»); cuando se rechaza, conserva trazabilidad via `rejection_reason`; cuando vence por tiempo, pasa a `expired`.

La membresia activa es el gate operativo para funcionalidades de club/seccion. Un usuario puede existir, autenticarse y gestionar su perfil sin membresia activa, pero mientras su solicitud este `pending` debe ver el club/seccion como `Pendiente de aprobacion` y no debe acceder a operaciones internas del club.

## Que existe (verificado contra codigo)

### Backend (MembershipRequestsModule + PostRegistrationModule)
- **Controller**: `src/membership-requests/membership-requests.controller.ts`
- **Service**: `src/membership-requests/membership-requests.service.ts`
- **Cron**: `src/membership-requests/membership-requests-cron.service.ts`
- **Endpoints de revision**:
  - `GET /api/v1/club-sections/:clubSectionId/membership-requests` - listar solicitudes pendientes activas de una seccion
  - `POST /api/v1/club-sections/:clubSectionId/membership-requests/:assignmentId/approve` - aprobar solicitud pendiente
  - `POST /api/v1/club-sections/:clubSectionId/membership-requests/:assignmentId/reject` - rechazar solicitud pendiente con motivo obligatorio (5 a 500 caracteres recortados; antes opcional)
  - Perfiles familiares (rama `feat/family-profiles`): `POST` y `GET .../:assignmentId/consent-evidence` (subir y leer la ficha firmada del menor) y `POST .../:assignmentId/verify-consent` (el director verifica el consentimiento; con `approve: true` aprueba despues). Contrato en [ENDPOINTS-LIVE-REFERENCE.md](../api/ENDPOINTS-LIVE-REFERENCE.md), seccion `membership-requests` (`membership-requests.controller.ts:55,110,146,178,230,264`)
- **Endpoint self-service de cancelacion**:
  - `POST /api/v1/users/:userId/post-registration/membership-request/cancel` - cancelar la solicitud pendiente del usuario y reabrir seleccion de club/seccion
- **Permisos**:
  - toda la superficie usa `JwtAuthGuard` + `PermissionsGuard`
  - todos los endpoints de la superficie de revision (listar, aprobar, rechazar, subir y leer la ficha, verificar) requieren `club_members:approve`
  - la autorizacion contextual usa `@AuthorizationResource({ type: 'club', clubIdParam: 'clubSectionId' })`
- **Comportamiento operativo**:
  - el listado devuelve filas `active=true` y `status='pending'` más las `consent_only` (ver «Miembros con ficha por verificar»), y excluye a los menores congelados o purgados (`dependent_profiles.frozen_at` o `purged_at`; lo mismo vale para la cola de coordinador y el conteo `membership_requests` del dashboard; la purga además cancela sus solicitudes `pending` y termina sus asignaciones vivas); `approve`, `verify-consent` y la subida de la ficha sobre una solicitud de un menor congelado o purgado responden 404 `MR_NOT_FOUND`; cada item trae el bloque `consent` (`null` para adultos y adolescentes con cuenta; para un menor sin cuenta `{ required, dependent, guardianship_id, status: 'pending' | 'verified', evidence_uploaded, guardians[] }`, `consent-gate.service.ts:29-37`), `users.email` puede ser `null` y trae `consent_only` y `effective_expires_at`, el vencimiento real (ver «Caducidad distinta»; `membership-requests.service.ts:84-100`)
  - completar el paso 3 crea/reactiva una solicitud `pending`, impide una segunda solicitud pendiente activa del mismo usuario y notifica a `director`, `deputy-director`, `secretary` y `secretary-treasurer`. Un tutor puede completar el paso 3 actuando por el menor; para un menor con consentimiento pendiente la notificacion lleva el titulo «Menor · consentimiento pendiente» (`membership-requests.service.ts:350-362`)
  - aprobar cambia `status` a `active`, limpia `expires_at` e invalida cache de autorizacion del usuario afectado. El 409 de esta ruta tiene dos causas (`MR_CONSENT_NOT_VERIFIED` y `MR_ALREADY_PROCESSED`); el Swagger del controller ya las distingue (`membership-requests.controller.ts:128-132`). Si la solicitud ya no esta `pending` al entrar a la transaccion (otra revision, cancelacion o expiracion) no se activa nada: 409 `MR_ALREADY_PROCESSED`, o 404 `MR_NOT_FOUND` si es de otra seccion (`membership-requests.service.ts:135-143`, `:175-183`). Aprobar, rechazar, cancelar (post-registro) y verificar consentimiento sobre una solicitud ya procesada responden 409 `MR_ALREADY_PROCESSED`; `MR_ALREADY_PENDING` queda solo para «ya existe una solicitud pendiente». Antes todas respondian `MR_ALREADY_PENDING`; la app y el admin traducen el codigo nuevo
  - aprobar pasa por la compuerta de consentimiento: un menor sin cuenta sin tutoria verificada recibe 409 `MR_CONSENT_NOT_VERIFIED` (`membership-requests.service.ts:145`, `assignment-activation-gate.ts:53-60`). Es la misma compuerta que protege todos los demas caminos que activan un rol de club (asignar rol, `PATCH /club-roles`, sucesion de director, solicitudes de asignacion y transferencia, inscripcion anual, corte de año)
  - rechazar cambia `status` a `rejected`, limpia `expires_at`, persiste `rejection_reason` (obligatorio, 5 a 500 caracteres recortados) e invalida cache de autorizacion
  - cancelar por usuario cambia la solicitud a `cancelled`, la desactiva, limpia `expires_at` y reabre `users_pr.club_selection_complete=false` sin borrar perfil ni datos personales
  - rechazar o vencer (salvo el menor en custodia del club, que se congela) reabre la seleccion de club como cancelar cuando la persona no tiene otra asignacion activa ni pendiente: `club_selection_complete=false` y `complete=false` (un `club_exempt` conserva `complete`), invalida el cache de autorizacion y sube la generacion de acting-for. Corre despues del commit, es idempotente y nunca deshace el rechazo. `GET /auth/me` publica `last_club_membership_outcome` (estado, club, tipo, motivo solo en rechazos, fecha) y la app lo muestra en el paso 3 («La solicitud a … no fue aceptada. Elige un club para volver a solicitar.»). Desde el 2026-12-07 (sacdia-backend #712, sacdia-app #325). Las cuentas rechazadas antes de esa fecha siguen con `complete=true` hasta un nuevo rechazo o un arreglo de datos
  - un cron horario expira solicitudes viejas usando lock distribuido; toma `membership.pending_timeout_days` desde `system_config` y usa `8` dias por defecto. Para un menor sin cuenta rige otro plazo, ver abajo

### Menores sin cuenta: consentimiento pendiente (perfiles familiares, Fase 2)

Un menor sin cuenta (usuario con fila en `dependent_profiles`) lo registra su tutor, que actua por el con `X-Acting-For` y completa el paso 3 en su nombre. La solicitud nace `pending` como cualquier otra, pero tiene un segundo estado, el del consentimiento:

- **Consentimiento `pending`**: no se puede aprobar (409 `MR_CONSENT_NOT_VERIFIED`). El tutor sube la ficha firmada en papel (subirla no verifica nada) y el director la revisa y llama a `verify-consent`. Quien verifica no puede ser un tutor del menor (403 `GUARDIANSHIP_GUARDIAN_SELF_VERIFY`) y, en custodia del club, tampoco quien subio la ficha, creo al menor o lo cedio (403 `GUARDIANSHIP_CUSTODIAN_SELF_VERIFY`) (`consent-verification.service.ts:244-252`, `:312-368`).
- **Consentimiento `verified`**: la solicitud se puede aprobar (en la misma llamada con `approve: true`, o aparte). La ficha verificada queda bloqueada: subir otra responde 409 `GUARDIANSHIP_CONSENT_ALREADY_VERIFIED` (`guardian-evidence.service.ts:403-419`).
- **Caducidad distinta** (`expireStaleRequests`, `membership-requests.service.ts:414-476`, con la regla en `membership-request-expiry.ts:37-53`): con el consentimiento sin verificar la solicitud vive `max(membership.pending_timeout_days, 30)` dias desde `created_at`; al verificar, el plazo base (`membership.pending_timeout_days`, 8 por defecto) se **reinicia** y se cuenta desde `max(created_at, verified_at)`. El cron decide con esas fechas, no con la columna `expires_at` (que es solo el plazo base guardado al crear, creación + 8 días, `post-registration.service.ts:593-594`). Los adultos no cambian.
- **`effective_expires_at` en el listado**: cada solicitud pendiente trae el instante en que vence de verdad, calculado con la **misma función** que el cron (`effectiveMembershipExpiry`), así que el panel y la app muestran lo que el cron va a aplicar: adulto `created_at` + plazo base; menor con consentimiento sin verificar `created_at` + `max(plazo base, 30)` días; menor verificado `max(created_at, verified_at)` + plazo base. `expires_at` se devuelve igual, pero ya no es el dato que se muestra. Al extraer la función compartida cambiaron dos detalles: un `membership.pending_timeout_days` inválido cae a 8 (`membership-request-expiry.ts:14-20`) y los días se calculan en UTC (`:22-26`; antes el cron usaba la hora local del servidor).
- **Adultos con fecha de nacimiento** nunca se bloquean por esta regla. Una cuenta propia sin fecha de nacimiento se rechaza al activar con 409 `USER_BIRTHDAY_REQUIRED` (sacdia-backend #766).
- **Devolver la ficha**: si la ficha no sirve, el revisor la devuelve con un motivo (`POST .../:assignmentId/return-consent`); el tutor recibe el motivo y sube otra. Es la acción «Devolver ficha» de la pantalla de verificación de la app (sacdia-app #342) y de la hoja de la ficha en el panel (sacdia-admin #380).

### Miembros con ficha por verificar

Un menor que ya es miembro `active` y cuya ficha está subida sin verificar aparece en el listado, en la cola del coordinador y en los conteos con `consent_only: true` (sacdia-backend #766). No es una solicitud: no se aprueba ni se rechaza y no vence (`expires_at` y `effective_expires_at` en `null`). Al subirse la ficha se avisa a la directiva que verifica y a los coordinadores de la sección (`family:consent_form_uploaded`). En la app la fila dice que ya es miembro y solo ofrece verificar o devolver la ficha (sacdia-app #342).

Detalle completo, rutas y decisiones: [family-profiles.md](family-profiles.md).

### Edad declarada del solicitante adulto

> En `development` desde el 2026-11-29 (sacdia-backend #694, sacdia-app #300 y sacdia-admin #324). No promovido a `main`.

La edad con la que se registra un adulto es autodeclarada. El único control humano es quien aprueba la solicitud, y hasta ahora aprobaba sin ver esa edad.

- **Listado**: cada solicitud pendiente trae `declared_age` (años cumplidos; la fecha de nacimiento nunca se expone) y `age_confirmation_required` (`true` para un adulto con cuenta propia; `false` para dependientes, adolescentes y cuentas sin fecha).
- **Aprobar**: si la solicitud exige confirmación, `approve` necesita `declared_age_confirmed: true` en el body. Sin él responde 409 `MR_DECLARED_AGE_CONFIRMATION_REQUIRED` y no activa nada.
- **Auditoría**: la aprobación confirmada guarda `declared_age` y `declared_age_confirmed` en el evento `membership_request.approved`.
- **Admin**: la tabla muestra «Declara N años» bajo el correo; «Aprobar membresía» abre un `AlertDialog` con una casilla obligatoria («Confirmo que la edad declarada corresponde con esta persona») y «Aprobar» queda deshabilitado hasta marcarla (`membership-request-sheet.tsx`, `pending-members-table.tsx`).
- **App**: la fila, la tarjeta y la hoja de detalle muestran «Declara N años»; aprobar abre un diálogo con la misma casilla (`declared_age_confirm_dialog.dart`, `members_view.dart`).
- **Lista desactualizada**: ante el 409 los dos clientes muestran el mensaje, recargan la lista y no dan la solicitud por aprobada.
- Los menores no cambian: los cubre la compuerta de consentimiento.

Contrato en [ENDPOINTS-LIVE-REFERENCE.md](../api/ENDPOINTS-LIVE-REFERENCE.md), «Edad declarada». Contexto y límites en [family-profiles.md](family-profiles.md), «Edad autodeclarada».

### Admin
- **1 pagina funcional**: `/dashboard/requests/membership`
- Permite seleccionar seccion activa, listar pendientes, ver rol/fecha/expiracion y ejecutar aprobar o rechazar. La columna de vencimiento muestra `effective_expires_at` (con un icono de ayuda mientras el consentimiento de un menor esta pendiente) y la columna de acciones queda fija a la derecha (`pending-members-table.tsx:58-61`, `:267-281`, `:70-78`)
- Para menores sin cuenta (rama `feat/family-profiles`): insignia de consentimiento, aprobar deshabilitado mientras este pendiente y accion **Verificar** (`membership-consent-verify-dialog.tsx`) para ver o subir la ficha, confirmar y aprobar
- Si hay pendientes en otras secciones, la pantalla dice cuántos y deja abrirlas (sacdia-admin #380). Para quien solo verifica, el ítem del menú se llama «Fichas por verificar».
- La pagina obtiene secciones desde `GET /api/v1/clubs?scope=managed` (listado de gestión, solo como respaldo para quien aprueba con rol global). El selector de sección es buscable: consulta `GET /api/v1/clubs?scope=managed&search=` y ya no se limita a los primeros 20 clubes y luego consume la superficie especifica de membership requests

### App Movil
- **Feature verificada dentro de Members**: `MembersView` incluye tab de solicitudes de ingreso
- Carga solicitudes usando el contexto activo de club/seccion y muestra perfil basico del solicitante, filtros y badge de pendientes
- Directores pueden aprobar o rechazar desde la app; al hacerlo se invalida y recarga el estado del feature. Para un menor sin cuenta el boton de aprobar pasa a **Verificar consentimiento** mientras este pendiente (rama `feat/family-profiles`)
- Los actores con permiso `club_members:approve` en su seccion activa pueden abrir el perfil del solicitante mientras la solicitud este `pending`
- El usuario con solicitud pendiente debe conservar acceso a perfil, gestion de informacion personal y carga masiva/staging de especialidades y clases
- El usuario con solicitud pendiente no debe ver funcionalidades operativas de club hasta que su asignacion pase a `active`; la app oculta accesos rapidos y tabs operativos cuando detecta membresia `pending`, `rejected` o `expired`
- El club/seccion solicitado debe mostrarse como `Pendiente de aprobacion`; si no hay `active_assignment`, la app usa la solicitud no activa para mostrar el banner de estado
- La app permite cancelar la solicitud pendiente propia desde el banner y volver a seleccion de club/seccion en post-registro
- La app conserva un acceso visible a carga masiva de certificados desde el estado pendiente

### Base de datos
- `club_role_assignments` - almacena la solicitud y su transicion de `pending` a `active`, `rejected` o `expired`
- `guardianships` y `guardianship_consent_evidences` (perfiles familiares) - consentimiento del tutor y ficha firmada del menor; la compuerta de activacion las consulta (`consent_status = 'verified'` y `is_test_data = false`)
- `system_config` - soporta el timeout configurable `membership.pending_timeout_days`
- Relaciones con `users`, `roles`, `club_sections` y `ecclesiastical_years`

## Requisitos funcionales

1. Debe ser posible listar solicitudes pendientes por seccion
2. Solo actores con `club_members:approve` pueden revisarlas
3. Aprobar una solicitud debe activar la asignacion anual correspondiente; si el solicitante es un menor sin cuenta, solo con consentimiento verificado (409 `MR_CONSENT_NOT_VERIFIED` si no)
4. Rechazar una solicitud exige un motivo de 5 a 500 caracteres recortados; el panel y la app lo piden antes de enviar
5. Las solicitudes pendientes viejas deben expirar automaticamente por cron
6. Cambios de estado deben invalidar el cache de autorizacion del usuario afectado
7. Cada usuario debe tener una sola solicitud pendiente a la vez
8. El usuario pendiente puede cancelar su solicitud; al hacerlo vuelve a seleccion de club/seccion en post-registro
9. Una nueva solicitud debe notificar a director, subdirector, secretario y secretario tesorero del club/seccion destino
10. El usuario pendiente puede acceder a perfil, gestion de informacion personal y carga masiva/staging de especialidades y clases
11. La carga masiva/staging de especialidades y clases no desbloquea permisos operativos de club antes de la membresia activa
12. El usuario pendiente debe ver la membresia solicitada como `Pendiente de aprobacion`
13. Una solicitud de un menor sin cuenta con consentimiento sin verificar caduca a los `max(timeout, 30)` dias; al verificar, el plazo base se reinicia desde la verificacion
14. Aprobar no debe activar nada si la solicitud ya no esta `pending` al entrar a la transaccion

## Decisiones de diseno

- **Sin tabla separada**: la solicitud reutiliza `club_role_assignments` en lugar de duplicar un modelo paralelo
- **Revision contextual por seccion**: la ruta es section-scoped para que permisos y alcance se resuelvan sobre la seccion destino
- **Una solicitud pendiente por usuario**: evita estados ambiguos de club/seccion y simplifica el post-registro
- **Cancelacion como reinicio de seleccion**: cancelar una solicitud pendiente no borra perfil; devuelve al usuario al paso de seleccion de club/seccion
- **Pendiente como estado limitado**: `pending` permite autogestion personal, pero bloquea operaciones internas de club
- **Expiracion configurable**: el timeout no esta hardcodeado al negocio; se lee desde `system_config`. Los menores sin cuenta con consentimiento sin verificar tienen un piso de 30 dias porque la ficha firmada viaja por el tutor
- **Una sola compuerta de activacion**: el consentimiento no se comprueba solo en `approve` sino en toda escritura que active un rol de club (ver family-profiles.md). El SQL manual y los seeds no pasan por ella: [runbook](../runbooks/family-profiles-consent-gate-manual-sql.md)
- **Lock distribuido en cron**: evita expirar la misma ventana mas de una vez cuando hay multiples instancias del backend

## Gaps y pendientes

- **Creacion de la solicitud**: no hay endpoint propio; nace en `POST /api/v1/users/:userId/post-registration/step-3/complete` (`post-registration.controller.ts:150`)
- **Visibilidad de staging pendiente de arbitrar**: queda por definir si la carga masiva/staging de especialidades y clases del usuario pendiente sera visible para directores antes de aprobar membresia
- **Sin historial administrativo expuesto**: el endpoint listado devuelve solo pendientes, no una bandeja de aprobadas/rechazadas/expiradas
- **Sin UI admin para timeout**: el valor de expiracion existe en `system_config`, pero no se verifico una pantalla administrativa para editarlo

## Prioridad y siguiente accion

- **Prioridad**: Media - feature operativa y consumida por admin/app, con alcance acotado a revision de pendientes
- **Siguiente accion**: verificar end-to-end con backend real que cancelar reabra post-registro y que aprobar active permisos operativos en el siguiente refresh de autorizacion

## Fantasma (ghost) vs pending — distinción clave

`pending` y `inactive` son estados de `club_role_assignments` con semántica distinta:

| Estado | Cuándo | Permisos | Origen |
|---|---|---|---|
| `pending` | Primera vez: post-registro esperando aprobación | Perfil, especialidades, staging. Sin operaciones club | Post-registro paso 3 |
| `inactive` | Año anterior: usuario no continuó ni fue marcado | Igual que pending: perfil sin operaciones club. Banner «No inscrito este año. La directiva realiza tu inscripción» | Year-cut o nunca marcado en lista anual |

**`inactive` NO es un membership-request** — no aparece en la bandeja de aprobación. La inscripción anual la realiza la directiva vía `POST /club-sections/:sectionId/annual-continuations`. `POST /users/:userId/membership/annual-enroll` está bloqueado (D01): **403** `ANNUAL_ENROLL_REQUIRES_DIRECTIVE`.

`pending` sigue siendo **solo para primer ingreso**. La inscripción anual de miembros ya existentes nunca crea estado `pending`.
