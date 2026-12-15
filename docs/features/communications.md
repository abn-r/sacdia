# Communications (Notificaciones)

**Estado**: IMPLEMENTADO

## Descripcion de dominio

El modulo de comunicaciones gestiona notificaciones push, bandeja/historial y preferencias de recepcion para los miembros de SACDIA. En el contexto de clubes de Conquistadores, Aventureros y Guias Mayores, cubre tanto el envio administrativo de mensajes como la bandeja personal que cada usuario consulta desde la app.

El sistema usa Firebase Cloud Messaging (FCM) como transporte push, pero ya no es solo fire-and-forget: el backend persiste `notification_logs` para auditoria y `notification_deliveries` para la bandeja por usuario. Cada dispositivo registra su token FCM al autenticarse, puede desregistrarlo al cerrar sesion y mantiene multiples tokens activos por usuario/dispositivo.

El envio soporta tres destinos desde el panel (una persona, «Por territorio y rol» y «Todos») y, desde la app, el envio a miembros de una instancia de club. «Todos» llega solo al territorio al que está anclado quien envía (decisión S1); el panel ya no manda a todo el sistema salvo `super-admin`. Ademas, cada usuario puede consultar historial, conteo de no leidas, marcar entregas como leidas y configurar preferencias por categoria.

Notificaciones y Recursos V2 «Lista y hoja» está en `development` (sacdia-backend #739, sacdia-admin #354, sacdia-app #334). Toda cifra del panel cuenta PERSONAS (una fila de `notification_deliveries` por destinatario), nunca dispositivos ni tokens.

## Que existe (verificado contra codigo)

### Backend (NotificationsModule)
- **Controllers**: `src/notifications/notifications.controller.ts` (notificaciones + bandeja) y `FcmTokensController` en el mismo archivo; `src/notifications/user-notification-preferences.controller.ts` (`/users/me/*`); `src/admin/admin-notifications.controller.ts` (`/admin/notifications/*`)
- **Services**: `src/notifications/notifications.service.ts`, `src/notifications/fcm-tokens.service.ts`, `src/notifications/notification-preferences.service.ts`, `src/notifications/notification-category-settings.service.ts`; processor BullMQ `src/notifications/notifications.processor.ts` (cola `notifications`)
- **Module**: `src/notifications/notifications.module.ts`
- **Integracion**: FirebaseAdminModule (FCM) + persistencia en `notification_logs`, `notification_deliveries` y `notification_preferences`
- **Servicios V2**: `src/notifications/audience/notification-audience.service.ts` (resuelve destinatarios y vista previa), `src/notifications/history/notification-history.service.ts` (lista por día, resumen, hoja, destinatarios, grupo automático), `src/notifications/sends/admin-notification-sends.service.ts` (envíos del panel), `src/notifications/notification-chunk-delivery.service.ts` (cuerpo del trabajo `broadcast-chunk`, reutilizado también sin cola fuera de producción). Los predicados sobre `club_role_assignments` viven en `src/common/authorization/notification-audience-scope.ts` (regla de localidad de decisiones de acceso)
- **Endpoints**:
  - Notificaciones y bandeja:
    - `POST /api/v1/notifications/send` — Enviar notificacion directa (`notifications:send`, body `{ userId, title, body, data? }`)
    - `POST /api/v1/notifications/broadcast` — Enviar broadcast global (`notifications:broadcast`)
    - `POST /api/v1/notifications/club/:instanceType/:instanceId` — Enviar a miembros de club con enforcement por `active_assignment` y validación de tipo de sección (`notifications:club`; mismatch responde `NOTIF_TARGET_TYPE_MISMATCH`)
    - `GET /api/v1/notifications/targets/club` — Listar targets autorizados del actor para envio a club (`notifications:club`, scope por `active_assignment`)
    - `GET /api/v1/notifications/history` — Historial paginado; admin ve auditoria, usuario regular ve su bandeja autenticada
    - `GET /api/v1/notifications/unread-count` — Conteo de no leidas del usuario autenticado
    - `PATCH /api/v1/notifications/read-all` — Marcar todas como leidas
    - `PATCH /api/v1/notifications/:deliveryId/read` — Marcar una entrega como leida
    - `GET /api/v1/notifications/preferences` — Obtener preferencias por categoria
    - `PUT /api/v1/notifications/preferences/:category` — Actualizar preferencia por categoria
  - Preferencias de la app (`/users/me`, `@SkipPermissions`, solo JWT):
    - `GET /api/v1/users/me/notification-preferences` — 5 toggles de categoria (`activities`, `achievements`, `approvals`, `invitations`, `reminders`) + flag `master`; sin fila, `true` (modelo opt-out)
    - `PATCH /api/v1/users/me/notification-preferences` — Actualizacion parcial de esos toggles
  - Admin (`GlobalRoles` `admin`/`super-admin`; `assistant-admin` entra por el alias de `admin`). Las lecturas exigen `notifications:read_history` (antes concedido pero sin ninguna ruta que lo exigiera), el envío a una persona `notifications:send`, y «Por territorio y rol», «Todos», la vista previa y el selector de destinos `notifications:broadcast`. Los interruptores de categoría solo llevan la compuerta de rol global. Detalle de DTOs y respuestas en `docs/api/ENDPOINTS-LIVE-REFERENCE.md` (sección admin-notifications):
    - `GET /api/v1/admin/notifications/sends`, `/sends/summary`, `/sends/:logId`, `/sends/:logId/recipients`, `/auto/:day/:source` — historial por día, campo «Últimos 30 días», hoja de un envío manual, destinatarios y hoja de un grupo automático
    - `GET /api/v1/admin/notifications/audience`, `/destinations`, `/people` — vista previa de personas, selector de nodos y buscador «Nombre, correo o club»
    - `POST /api/v1/admin/notifications/sends/user`, `/sends/territory`, `/sends/all` — envíos del panel (log síncrono, reparto en trozos de 500)
    - `GET /api/v1/admin/notifications/categories`, `/categories/:category/impact`, `/categories/:category/history` y `PATCH /categories` — avisos automáticos con alcance, impacto e historial auditado
    - `GET /api/v1/admin/notifications/stats` — Tokens FCM activos/inactivos y tasa de entrega diaria (legado: el panel V2 ya no lo llama; sigue por una ronda, ahora con `notifications:read_history`)
  - FCM tokens:
    - `POST /api/v1/fcm-tokens` — Registrar token FCM legacy
    - `POST /api/v1/users/me/fcm-tokens` — Registrar token FCM propio desde la app
    - `DELETE /api/v1/fcm-tokens/by-token` — Desregistrar token por valor (body)
    - `DELETE /api/v1/fcm-tokens/:id` — Desregistrar token por ID de registro
    - `DELETE /api/v1/users/me/fcm-tokens/:tokenId` — Desregistrar token propio por ID desde la app
    - `GET /api/v1/fcm-tokens` — Obtener tokens propios activos
    - `GET /api/v1/fcm-tokens/user/:userId` — Obtener tokens por `userId` (owner/admin)

### Admin
- **Pantalla `/dashboard/notifications`** (lista + hoja lateral, solo `super-admin`, `admin` y `assistant-admin`; screen catalog `notifications-hub`, `notifications-history`, `notifications-categories`):
  - **Pestaña «Envíos»** (`?tab=sent`, por defecto): campo «Últimos 30 días» (personas alcanzadas, barra Leídas / Sin leer / En cola, «Por tipo de destino»), segmentado «Manuales» / «Todo» / «Automáticos» (abre en «Manuales», decisión S5: `source` que empieza con `admin:` es manual), filtros Destino / Fecha / «Título o mensaje», lista agrupada por día con «Mostrar {n} días más». Las filas automáticas se agrupan por día y `source` («Automático», «{n} avisos»).
  - **Hoja de un envío manual** (`?send=<logId>`): personas, leídas, sin leer, «Con la app» (el resto «solo en la bandeja»), estado «En cola» mientras falten entregas, mensaje, «A quién», «Lecturas por territorio» (un nivel por debajo; se oculta si «Sin territorio» supera el 30 % de las personas del envío), destinatarios paginados con búsqueda y filtro Todas / Leídas / Sin leer, y «Duplicar como nueva» (`?from=<logId>`).
  - **Hoja de un grupo automático** (`?auto=<día>|<source>`): personas, leídas, sin leer, qué lo envía, cómo se ve en la app, desglose por territorio y enlace «Configurar este aviso».
  - **«Nueva notificación»** (`/dashboard/notifications/new`, ruta interceptada como hoja; carga directa = lista con la hoja abierta): UNA hoja, sin asistente. «Para»: «Una persona» (buscador «Nombre, correo o club»), «Por territorio y rol» o «Todos», cada uno solo con su permiso. Confirma con «¿Enviar a {n} personas?» y manda un `client_request_id` por hoja abierta contra el doble clic. Al enviar abre la hoja del envío.
  - **«Por territorio y rol»** (decisión S2, reemplaza «Club o sección» en el redactor): un nodo (división → unión → campo local → club → sección, con tipo de club opcional) más a quién: «Toda la membresía», «Directivas», «Consejeros» o «Padres o tutores». El panel muestra la cuenta de personas por opción antes de enviar y deshabilita la que quede en 0.
  - **Corte por territorio (S1)**: «Todos» llega a todo el territorio del emisor. `super-admin` = todo el sistema; `admin` y `assistant-admin` siguen `ActorScope.territorialTier()` (unión, si no campo local, si no división). Sin ancla responden 403 `ADMIN_USER_SCOPE_MISSING` y el panel muestra `TerritoryUnconfigured`. El historial y las cifras también se limitan al territorio de quien mira.
  - **Pestaña «Avisos automáticos»** (`?tab=notices`; `?tab=categories` es alias; hoja `?notice=<categoría>`): interruptores globales por categoría con «Reciben hoy», último cambio y «Llega a la app»; grupo «De versiones anteriores» (`investiture`, `validation`, `requests`, `camporees`: ya no se envían y llegan en otra categoría, sin interruptor). Apagar «Llega a la app» pide confirmación con las personas que dejan de recibir (`/impact`), y todo cambio (decisión S4) queda auditado en `audit_logs` con quién, cuándo y qué (`entity_type` `notification_category_settings`, `changes.before/after/affected_people`) y visible en el «Historial de cambios» de la hoja. `defaultEnabled` también cambia a las cuentas sin fila de preferencia y el texto lo dice con la cifra real.
- **Rutas retiradas**: `/dashboard/configuration/notifications`, `/history` y `/send` se eliminaron (no estaban en el screen catalog y fallaban cerradas para todos salvo `super-admin`). Solo `/dashboard/configuration/notifications/categories` queda, como redirección a `/dashboard/notifications?tab=notices`. `/dashboard/notifications/history` redirige a `/dashboard/notifications`.
- **Cobertura verificada**:
  - el panel ya no llama a `POST /notifications/send`, `POST /notifications/broadcast`, `GET /notifications/targets/club` ni `GET /admin/notifications/stats`; esas rutas siguen en el backend por una ronda (retiro pendiente de seguimiento)
  - el panel no lee `GET /api/v1/notifications/history` (la bandeja de la app sí; el seguimiento H6 pendiente es quitar la rama de auditoría para administradores)
  - el envío por club desde la app consume la ruta canónica `POST /api/v1/notifications/club/:instanceType/:instanceId`

- **Invalidacion realtime**: `NotificationsService.sendSilentToSection({ sectionId, resource, action, entityId, actorId })` encola el job `realtime.invalidate` (fire-and-forget; sin Redis se descarta y no crea `notification_logs` ni `notification_deliveries`); el processor envia un FCM data-only (`type: 'cache_invalidate'`) a la seccion, excluyendo al actor. Recursos que se invalidan hoy: `activities` (`ActivitiesService`) y `members` (`ClubsService`, `UnitsService`, `MembershipRequestsService`). En la app lo consume `lib/core/realtime/` detras de `RealtimeFeatureFlags.realtimeInvalidationEnabled`

### App Movil
- **Tiene bandeja funcional**: `NotificationsInboxView` con paginacion, pull-to-refresh y carga incremental
- La bandeja ignora requests de historial cancelados por recargas/navegacion para no mostrar errores falsos, y tocar una notificacion abre un modal de detalle con accion `Aceptar` mientras conserva el marcado como leida.
- El dashboard movil muestra badge con conteo de notificaciones no leidas sobre la campana.
- Firebase Messaging integrado para recepcion de push notifications
- Registro automatico de token con `POST /api/v1/users/me/fcm-tokens` y desregistro con `DELETE /api/v1/users/me/fcm-tokens/:tokenId`; fallback legacy por valor en `DELETE /api/v1/fcm-tokens/by-token`
- Navegacion desde taps de notificaciones y snackbar en foreground via `PushNotificationService`

### Base de datos
- `user_fcm_tokens` — Tokens FCM por usuario/dispositivo
- `notification_logs` — auditoria de envios; desde V2 los envíos manuales (`admin:*`) guardan además destino y alcance (`dest_level`, `dest_path`, `audience`, `dest_club_type_id`, `recipient_count`; migración `20261215103000_notifications_v2_send_destination`) y dos índices parciales (`20261215104000_notifications_v2_history_indexes`)
- `notification_deliveries` — bandeja por destinatario + estado de lectura
- `notification_preferences` — opt-out por categoria

## Requisitos funcionales

1. El envio directo requiere `notifications:send` y que la persona esté activa y dentro del territorio de quien envía (403 `NOTIF_TARGET_OUT_OF_SCOPE`, 422 `NOTIF_RECIPIENT_INACTIVE`)
2. «Todos» y «Por territorio y rol» requieren `notifications:broadcast`; «Todos» se corta al territorio del emisor; un destino vacío responde 422 `NOTIF_AUDIENCE_EMPTY` y no crea log
3. El envio a club requiere `notifications:club`, enforcement por `active_assignment` y coherencia entre `instanceType` y el tipo real de la sección
4. Los tokens FCM deben registrarse automaticamente al autenticarse en la app
5. Los tokens deben poder desregistrarse al cerrar sesion
6. Un usuario puede tener multiples tokens activos (multiples dispositivos)
7. Las notificaciones deben incluir titulo, cuerpo y datos opcionales
8. Cada usuario debe poder consultar historial, contar no leidas y marcar entregas como leidas
9. Cada usuario debe poder configurar preferencias por categoria
10. El admin debe ofrecer UI para envio, historial por día, lecturas por personas y configuracion auditada por categoria

## Decisiones de diseno

- **Firebase FCM como transporte push**: No hay fallback por SMS o email
- **Tokens gestionados por backend**: El registro/desregistro se hace via API, no directo contra Firebase desde el cliente
- **Persistencia dual**: `notification_logs` guarda auditoria de envios y `notification_deliveries` alimenta la bandeja por usuario
- **Preferencias opt-out por categoria**: Si falta fila en `notification_preferences`, el backend asume `enabled=true`
- **Modo mixto de envio**: con Redis/BullMQ usa cola; sin Redis cae a envio sincrono
- **Inbox-first**: si FCM no esta configurado o el usuario no tiene tokens, igual se crean `notification_logs` y `notification_deliveries`; solo se omite el push.
- **Segmentacion por club**: la superficie publica de envio por club hoy se resuelve sobre la instancia activa autorizada del actor (`active_assignment`)
- **Descubrimiento de targets seguro**: `GET /api/v1/notifications/targets/club` expone solo la instancia activa autorizada y evita listar clubes/secciones fuera de scope.
- **Envíos del panel**: crean el `notification_logs` de forma síncrona (para abrir su hoja) y encolan trozos de 500 con el trabajo `broadcast-chunk` ya existente. Sin cola, en producción responde 503 `NOTIF_BROADCAST_QUEUE_UNAVAILABLE`; fuera de producción el trozo corre en línea. Las fuentes `admin:*` son obligatorias: las preferencias no las filtran. El cuerpo es texto simple, sin `data`. Los destinatarios pasan por `ClubDataRecipientsService.filterClubDataRecipients` igual que el envío a club.
- **«Consejeros»** = rol de club `counselor` solamente (no `instructor`); «Directivas» = director, subdirector, secretario, tesorero y secretario-tesorero; «Padres o tutores» = tutores con vínculo activo de los dependientes de la membresía.
- **Categorías**: las categorías de recursos y las de avisos son listas globales distintas; los interruptores de aviso valen para todo el sistema y se aplican al momento.
- **RBAC efectivo**: `notifications:send` y `notifications:broadcast` quedan en roles globales admin/assistant-admin/super-admin por wildcard del seed y `notifications:read_history` ya se exige en todas las lecturas de `/admin/notifications/*`; `notifications:club` se otorga a liderazgo de sección (`secretary`, `secretary-treasurer`, `deputy-director`, `director`) y se vuelve exacto por `active_assignment`.
- **Historial sin permiso de envío**: `GET /notifications/history` solo requiere JWT; usuario regular ve su bandeja y admin ve auditoría según scope.

## Matriz envio -> destinatarios

| Escenario | Destinatarios | Gate |
|-----------|---------------|------|
| Directo admin | `userId` explícito | `notifications:send` global |
| Broadcast admin | usuarios activos | `notifications:broadcast` global |
| Club admin | miembros activos de la sección seleccionada | `notifications:club` + `active_assignment` exacto + tipo de sección consistente |
| Actividades | miembros de la sección de la actividad | emisor interno `activities:*` |
| Requests/validación/camporees/investiduras | roles/ámbitos calculados por servicio | helpers internos por sección o rol global |
| Achievements/member of month/alertas cron | usuario específico | `notifySafe` |

## Investidura por autorización

El resultado de una autorización entra en esta bandeja con origen `investiture:invested` o `investiture:rejected`. Ambos quedan en la categoría `approvals`. El destinatario es la persona y cada directivo activo de esa sección: director, secretario y secretario-tesorero. El subdirector no. Una misma resolución con investidos y rechazados deja un aviso por resultado. El texto de la persona rechazada es fijo. El motivo humano no se copia al cuerpo. Quien apaga `approvals` no recibe ese aviso. La fila de bandeja lleva `notification_logs.idempotency_key`. Si esa escritura falla, el aviso no queda entregado. El push no crea ni confirma la bandeja.

El correo de presentación y el recordatorio no pasan por esta bandeja. Salen por la cola `emails`, trabajo `email.investiture-notice`. Aceptar el trabajo lo deja `queued`. `sent` llega con el acuse del proveedor. Cada presentación tiene su propia identidad y recuperarla no cambia el envío ya atendido. Si el acuse se pierde y el envío sigue permitido, el reintento usa el contenido guardado durante 24 horas y después queda `uncertain`, sin reenviar solo. Antes de cada llamada al proveedor, también con ese contenido congelado, se vuelven a leer destinatario, rol, territorio, año y pendientes. Si ya no corresponde, o si solo queda autorizada una parte del contenido congelado, no se envía y no se cambia el cuerpo ni la clave. Ese cuerpo, su destino y su alcance salen de la misma instantánea con la que se armó el correo. El recordatorio lo dispara el cron de la sección 13 de `cron-automation.md`. No hay avisos periódicos de investidura en el panel.

## Gaps y pendientes

- **Scope admin resuelto en historial**: `GET /notifications/history` filtra auditoria administrativa por territorio/scope del caller; `super_admin` conserva la vista completa
- **Sin programacion**: No hay scheduling de notificaciones futuras
- **Seguimientos abiertos**: retirar `POST /notifications/send|broadcast`, `GET /notifications/targets/club` y `GET /admin/notifications/stats` cuando ningún cliente los llame; quitar la rama de auditoría de `GET /notifications/history` para administradores (cada usuario ve su propia bandeja)
- **Sin UI expuesta para preferencias/unread en admin**: esas superficies hoy se consumen principalmente desde la app/self-service
- **Targeting por rol**: resuelto para el panel con «Por territorio y rol» (cuatro audiencias fijas); no hay audiencias a medida

## Prioridad y siguiente accion

- **Prioridad**: Media — dominio funcional y con bandeja operativa; panel V2 integrado.
- **Siguiente accion**: Smoke real con FCM/dispositivo cuando haya entorno disponible; retirar las rutas legadas del panel (ver seguimientos).

## App móvil: efecto de V2

- Un envío «Por territorio y rol» llega a la bandeja con `target_type = 'territory_role'`; la app lo mapea a `broadcast` (insignia megáfono «Anuncio») en `NotificationTargetType.fromString` (`lib/features/notifications/domain/entities/notification_item.dart`, sacdia-app #334). No hay enum ni cadena nueva.
