# Achievements / Gamification

**Estado**: ACTIVE
**Autoridad canónica**: `docs/canon/runtime-achievements.md`

> Feature operativa documentada con enfoque feature-first.
> El canon rector del sistema de tiers, eventos y evaluación vive en `docs/canon/runtime-achievements.md`. Este documento lista superficie operativa y contratos runtime.

## Descripcion de dominio

Achievements / gamification reconoce hitos de progresion y participacion a partir de eventos emitidos por el runtime. El backend expone catalogo, progreso del usuario, detalle protegido para logros secretos y una superficie administrativa para CRUD, estadisticas, carga de badge y evaluacion retroactiva.

La feature existe en backend, admin, app movil y base de datos. Los endpoints estan en `docs/api/ENDPOINTS-LIVE-REFERENCE.md` (secciones `Achievements` y `Admin - Achievements`) y los modelos en `docs/database/SCHEMA-REFERENCE.md`. Este documento fija la capa primaria de referencia operativa sin promover el dominio al canon.

## Que existe (verificado contra codigo)

### Backend
- **User controller**: `sacdia-backend/src/achievements/achievements.controller.ts`
- **Admin controller**: `sacdia-backend/src/achievements/admin/admin-achievements.controller.ts`
- **Service**: `sacdia-backend/src/achievements/achievements.service.ts`
- **Public user surface bajo JWT**:
  - `GET /api/v1/achievements` - catalogo agrupado por categoria, paginado, con masking de logros secretos no completados
  - `GET /api/v1/achievements/me` - resumen del usuario + logros agrupados con progreso por logro
  - `GET /api/v1/achievements/categories` - categorias activas ordenadas por `display_order`
  - `GET /api/v1/achievements/:achievementId` - detalle de un logro con progreso del usuario y masking de secretos si corresponde
  - Scopes de acting-for (backend #696): las tres primeras llevan `@ActingScope('achievements:read')` (adolescente activo y dispositivo vinculado; antes `member:read`); el detalle sigue con `member:read`. Ver `docs/api/ENDPOINTS-LIVE-REFERENCE.md`, «Scopes de la Fase 3a».
- **Admin surface bajo JWT + `GlobalRoles(admin|super_admin)` + permiso `achievements:manage`**:
  - `GET /api/v1/admin/achievements/stats`
  - `GET /api/v1/admin/achievements/events` - los 7 eventos que el sistema emite (Configuración V2, sacdia-backend #760)
  - `GET|POST /api/v1/admin/achievements/categories`
  - `PATCH|DELETE /api/v1/admin/achievements/categories/:categoryId`
  - `GET|POST /api/v1/admin/achievements` - el listado suma `earned_count` e `in_progress_count` por logro; crear o editar con un evento que el sistema no emite responde 400 `ACHIEVEMENT_EVENT_UNKNOWN`; un `criteria` que el manejador de su tipo no acepta responde 400 `ACHIEVEMENT_CRITERIA_INVALID` (antes se guardaba igual)
  - formas de `criteria` desde Configuración V2 (sacdia-backend #760): `MILESTONE` sin `field` ni `target` (`{"event":"member_of_month.awarded","operator":"eq"}`) se cumple con que ocurra el evento; con `field`, `target` puede ser texto, número o booleano. Una condición de `COMPOUND` acepta `operator: "streak"` con `streak_unit` (`day`, `week` o `month`) y `target` ≥ 1, contada con la misma regla de racha que `STREAK` (`handlers/streak-periods.ts`)
  - «Miembro del Mes» y «Leyenda Viviente» no se podían ganar: el primero pedía `payload.awarded`, que el evento no envía, y el segundo usaba una racha que `COMPOUND` no contaba. La migración `20261218170000_achievement_criteria_fix` reescribe el criterio de «Miembro del Mes» solo si sigue con el valor viejo (aplicada en Neon `development`, `staging` y `production` el 2026-12-18; en `staging` y `production` no existe «Miembro del Mes», así que no cambió filas). Quienes ya fueron Miembro del Mes reciben el logro con su siguiente evento, o con «Revisar quién ya lo cumple» en la hoja del logro (sacdia-admin #373), que lanza la evaluación retroactiva
  - `GET|PATCH|DELETE /api/v1/admin/achievements/:achievementId`
  - `POST /api/v1/admin/achievements/:achievementId/image` - multipart con campo `file`, maximo 2 MB, PNG/SVG/WebP
  - `POST /api/v1/admin/achievements/retroactive/:achievementId` - encola la evaluación de cada usuario activo que no tiene el logro completado (sin notificación) y responde `{ users_queued }`; sin Redis no encola nada y responde `users_queued: 0`. Crea una fila de progreso, aunque sea en 0, para cada usuario revisado; el conteo «en progreso» solo cuenta progreso mayor a 0. Un logro apagado responde 400 `ACHIEVEMENT_INACTIVE`
- **Notas runtime verificadas**:
  - el catalogo agrupa por categoria y devuelve `meta` paginada
  - `GET /me` devuelve `summary` con `total_completed`, `total_points` y `completion_percentage`
  - los logros secretos se enmascaran con `name = "???"`, `description = "???"` y `badge_image_key = null` hasta completarse
  - la evaluacion de eventos persiste primero en `achievement_event_log` y luego intenta encolar evaluacion en BullMQ; sin cola, deja el evento persistido pero no encola

### Base de datos
- **Enums activos**:
  - `achievement_type`: `THRESHOLD`, `STREAK`, `COMPOUND`, `MILESTONE`, `COLLECTION`
  - `achievement_scope`: `GLOBAL`, `CLUB_TYPE`, `ECCLESIASTICAL_YEAR`
  - `achievement_tier`: `BRONZE`, `SILVER`, `GOLD`, `PLATINUM`, `DIAMOND`
- **Modelos activos**:
  - `achievement_categories` - categoria editable con `display_order`, `icon`, `active` y unicidad por `name`
  - `achievements` - definicion del logro con `criteria` JSON, `scope`, `tier`, `secret`, `repeatable`, `max_repeats`, `club_type_id` opcional y prerequisito opcional por auto-relacion
  - `user_achievements` - progreso por `user_id + achievement_id + ecclesiastical_year_id`, con `progress_value`, `progress_target`, `completed`, `times_completed`, `notified` y `progress_metadata`
  - `achievement_event_log` - journal de eventos consumidos por el evaluador con payload JSON, flag `processed` e indices por usuario/tipo/fecha y por cola pendiente

### Superficie de usuario y consumo cliente
- **App movil**: `sacdia-app/lib/features/achievements/data/datasources/achievements_remote_data_source.dart`
  - consume catalogo, `me` y categorias
  - el contrato esperado para catalogo y `me` coincide con el grouping verificado en backend; cada item desenvuelve `achievement` y `user_achievement`
  - **Pantalla de Logros** (`/home/achievements`, `AchievementsView`), rediseñada en sacdia-app #276 sin cambiar totales ni resumen:
    - Cuadrícula compartida con Maestrías (`lib/core/widgets/badge_grid/`: `SacBadgeGrid`, `SacBadgeCard`, `SacBadgeTint`). Todas las tarjetas tienen el mismo aspecto y alto fijo por escala de texto; solo el arte y una línea de estado cambian. El arte de Logros es 20 % más grande que el de la cuadrícula base (`kAchievementGridArtHeight`).
    - Estados de la tarjeta: obtenido (insignia a color y palomita con la fecha), en progreso (insignia gris, barra en el color de acento y «N de M»), sin empezar (insignia gris, sin línea de estado) y secreto no obtenido (dibujo propio y «Logro secreto», nunca «???»).
  - **Detalle** (`achievement_detail_sheet.dart`): hoja del tamaño de su contenido (hasta 92 % de la pantalla), insignia de 252 pt, chip neutro del tier y chip «N puntos». Muestra un solo panel de estado: obtenido con su fecha; bloqueado («Bloqueado · Primero obtén «X».», con el nombre del prerrequisito); en progreso; o aún no obtenido (los logros de una sola vez ya no muestran «0 de 1»).
  - **Movimiento**: una insignia obtenida lleva en el detalle un resplandor del color de su tier (`AchievementHeroGlow`) y una pasada de luz cada 5 s; en la cuadrícula, las obtenidas reciben la pasada cada 10 s (`AchievementShine`). Entre pasadas no se anima nada (un `Timer`, no un controlador corriendo). «Reducir movimiento» apaga la luz y deja el resplandor.
- **Admin web**: `sacdia-admin/src/lib/api/achievements.ts`
  - opera CRUD, estadisticas, upload de badge y evaluacion retroactiva
  - usa `PATCH` para updates, `scope` `GLOBAL|CLUB_TYPE|ECCLESIASTICAL_YEAR` y el campo multipart `file`, alineados con runtime
  - **Configuración V2** (sacdia-admin #372, en `/dashboard/configuration`): una sola pantalla «Logros» con pestañas Prendidos y Apagados y secciones por categoría. La hoja de un logro muestra la regla en palabras, los conteos (obtenido y en progreso) y «Así lo ve un miembro». Crear y editar es un modal de 2 pasos que ofrece solo los 7 eventos reales (`GET /admin/achievements/events`). Apagar un logro abre un AlertDialog que explica que quienes lo tienen dejan de verlo en la app y que sus puntos dejan de contar. La hoja de categorías bloquea el borrado de una categoría con logros activos. Se quitaron del formulario los campos inertes de «alcance»: el criterio de evaluación no los usa, aunque la API conserva `scope` y `club_type_id`. Una condición de racha dentro de una regla compuesta se muestra como «N semanas seguidas» y se guarda igual. Elegir «Nada antes» quita el prerrequisito: el formulario envía `prerequisite_id: null` (antes no lo enviaba y el prerrequisito se quedaba). En la sección «Quién lo tiene» de un logro prendido, quien puede administrar logros ve «Revisar quién ya lo cumple» (sacdia-admin #373): tras un AlertDialog llama a la evaluación retroactiva y avisa cuántos miembros se revisan, o que el servidor no tiene la cola activa cuando responde 0.

### Eventos emitidos que alimentan achievements
- **Verificados en runtime**:
  - `honor.started` desde `sacdia-backend/src/honors/honors.service.ts`
  - `honor.validated` desde `sacdia-backend/src/evidence-review/evidence-review.service.ts`
  - `class.started` desde `sacdia-backend/src/classes/classes.service.ts`
  - `class.completed` desde `sacdia-backend/src/investiture/investiture.service.ts`
  - `activity.attended` desde `sacdia-backend/src/activities/activities.service.ts`
  - `camporee.participated` desde `sacdia-backend/src/camporees/camporees.service.ts`
- **Definidos pero no emitidos en la auditoria corta**:
  - `activity.completed`
  - `camporee.completed`
  - `ranking.calculated`
  - `member_of_month.awarded`

## Referencias subordinadas y exclusiones

- Todo comportamiento no verificado en runtime o Prisma queda fuera de esta documentacion o debe leerse como `Por verificar`.

## Prioridad y siguiente accion

- **Prioridad**: Media - la feature existe y tiene superficie real multi-cliente.
- **Siguiente accion**: emitir los eventos definidos que aun no se publican (`activity.completed`, `camporee.completed`, `ranking.calculated`, `member_of_month.awarded`) cuando se decida su alcance.
