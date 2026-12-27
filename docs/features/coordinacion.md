# Coordinación

**Estado**: IMPLEMENTADO (backend `admin/coordination` + `coordination/me/scope`, admin `/dashboard/coordination`, app `lib/features/coordinator`; pendientes menores en «Gaps y pendientes»)

**Coordinación V2, fase 2** (pantalla «Cobertura por zona», lecturas de cobertura y candidatos, terminar y reemplazar asignaciones, zona inactiva que libera distritos): en `development` (sacdia-backend #735 y sacdia-admin #351). La app no cambia: `GET /coordination/me/scope` y los tipos de asignación quedan igual.

## Descripción de dominio

La coordinación es el modelo institucional mediante el cual un campo local
supervisa la validación operativa de sus clubes por zonas, secciones o
asignaciones directas.

El modelo canónico vive en `docs/canon/runtime-coordination.md`.

## Modelo funcional

Un campo local puede:

1. crear zonas de coordinación;
2. asociar distritos a esas zonas;
3. asignar un único coordinador general activo;
4. asignar coordinadores por zona y tipo/sección de club;
5. asignar coordinadores directamente a secciones específicas cuando no opere
   por zonas o exista una excepción.

La unidad final de autoridad es `club_sections`.

## Requisitos funcionales

1. Un campo local puede crear y mantener sus zonas.
2. Una zona agrupa distritos del mismo campo local.
3. Un distrito activo no debe pertenecer a más de una zona activa del mismo
   campo local.
   Solo el territorio activo concede alcance: una asignación `ZONE` cubre un club
   únicamente si la zona, el vínculo zona-distrito, el **distrito**, el club y la
   sección están activos. Un distrito desactivado deja de dar cobertura `ZONE`
   (`GENERAL` no cambia: es todo el campo local). Ver `docs/canon/runtime-coordination.md`.
   Una zona inactiva no posee distritos: desactivarla libera los suyos en la
   misma transacción, reactivarla la deja sin distritos y no se pueden agregar
   distritos a una zona inactiva (409 `zone_inactive`). El nombre de una zona es
   único dentro del campo local (409 `zone_name_taken`).
4. Un campo local no puede tener más de un coordinador general activo.
5. Un coordinador de zona se asigna por zona + tipo/sección de club.
6. El sistema debe soportar asignaciones directas por `club_section`.
7. El sistema debe soportar usuarios multirol.
8. Si un usuario es director de una `club_section`, no puede coordinar esa misma
   `club_section`.
9. La app debe mostrar todas las funcionalidades que correspondan a los roles
   activos del usuario.
10. El alcance efectivo del coordinador debe resolverse en backend y expresarse
    como `club_section_ids`.
11. Una asignación no se borra: se **termina** con una fecha de fin y queda como
    historial. Terminar una programada la cancela; terminar con fecha futura la
    deja vigente hasta ese día.
12. **Reemplazar** a un coordinador termina su asignación hoy y crea otra, con el
    mismo alcance, para otra persona, en una sola transacción.
13. Solo una asignación vigente retiene un cupo (general del campo, zona + tipo de
    club, sección). Al crear o reactivar, las vencidas del mismo cupo se apagan
    antes. Si el cupo sigue ocupado: 409 con `reason` y el `holder_assignment_id`
    del titular.
14. La persona asignada debe ser del mismo campo local (`users.local_field_id`),
    salvo que quien asigna sea `super-admin` (400 `user_local_field_mismatch`).
15. **Estado de una asignación** (derivado en backend, campo `status`):
    `current` (activa, ya empezó y no ha terminado), `scheduled` (activa, empieza
    después de hoy) y `ended` (inactiva o con fin anterior a hoy). Hoy es la fecha
    UTC.
16. **Cobertura de una sección** (campo `coverage`, solo con asignaciones
    `current` y la regla de territorio activo): `covered` (la cubre una `ZONE` o
    una `SECTION`), `general_only` (solo la cubre el `GENERAL` del campo) y `none`.

## Superficie esperada

### Backend

- Módulo de coordinación para zonas y asignaciones: `CoordinationModule`.
- Coordinación V2, bajo `/api/v1/admin/coordination` y `coordination:manage` (sin
  permisos nuevos; detalle en `docs/api/ENDPOINTS-LIVE-REFERENCE.md`):
  - `GET local-fields/:localFieldId/coverage`: una llamada con todo lo que pinta la
    pantalla de un campo (resumen, zonas, distritos, secciones con su cobertura,
    asignaciones de todos los estados y personas sin asignar).
  - `GET coverage`: resumen entre los campos que el actor alcanza (sin parámetros)
    para unión, división y administración. Sin territorio devuelve `{ fields: [] }`. Los campos inactivos no salen (sacdia-backend #766).
  - `GET local-fields/:localFieldId/candidates`: personas con rol de coordinador;
    `q` busca por palabras sin distinguir mayúsculas ni acentos; tope 50;
    `all_fields` solo para `super-admin`.
  - `PUT zones/:zoneId/districts`: deja exactamente esos distritos en la zona.
  - `POST assignments/:assignmentId/end` y `POST assignments/:assignmentId/replace`.
  - `POST local-fields/:localFieldId/zones` acepta `district_ids`.
  - Los errores de coordinación llevan `reason` en `data` del error (antes no
    llegaba al cliente).
- El cálculo de cobertura en memoria usa `assignmentCoversSection()`, gemelo del
  resolver de alcance (`src/common/authorization/coordinator-section-scope.ts`).
- Resolver común `coordinator_scope(user_id)` expuesto como
  `GET /api/v1/coordination/me/scope`.
- Cola de fichas de consentimiento de menores: `GET /api/v1/coordination/me/consent-pending`
  (todas las secciones cubiertas en una sola llamada, para verificar o devolver
  la ficha, incluidos los menores que ya son miembros; ver
  `docs/features/family-profiles.md` y `docs/api/ENDPOINTS-LIVE-REFERENCE.md`).
- Backfill admin
  `POST /api/v1/admin/coordination/local-fields/:localFieldId/backfill`
  (`dry_run` default `true`) para migrar rol + `local_field_id` a `GENERAL`.
- Validaciones de integridad y conflicto director/coordinador en servicio.
- Filtros por scope en SLA, evidencias, investiduras, progreso de clases,
  reportes institucionales, QR de asistencia, soporte admin, seguros por vencer
  y miembro del mes (admin/list). `OwnerOrAdminGuard` ya no trata el rol como
  admin. Camporee no usa el rol como atajo de campo local. El scope expone
  secciones/clubes para la superficie de clubes.
- `AuthorizationContext.canAccessHierarchyScope` no trata el rol coordinador
  como actor de campo local. La autoridad real sigue en `club_section_ids`.

### Admin Web

- Pantalla `/dashboard/coordination` rediseñada como «Cobertura por zona» (V2,
  sacdia-admin #351). Responde qué secciones del campo tienen coordinador
  cercano y quién es.
- Entrada sin cambios: el menú usa `users.manage_in_scope` + `coordination:manage`;
  escribir pide la capacidad `coordination.manage` y, por campo, `can_manage`
  del API. Unión y división leen en solo lectura («Solo lectura. Lo configura el
  campo local.»). Los roles de coordinador no administran este panel.
- Campo local: campo de resumen «Cobertura de <campo>» (Con coordinador · Solo
  todo el campo · Sin coordinador, y quién coordina todo el campo); un grupo por
  zona activa con el tipo de club × persona y el hueco como «Asignar»; grupos
  «Sin zona», «Secciones con coordinador propio» y «Zonas inactivas». Pestaña
  «Personas»: vigentes y anteriores, y quién tiene el rol sin asignación.
- Unión, división, administración y super-admin empiezan en la tabla de campos
  (`GET /admin/coordination/coverage`) y bajan a un campo con migas.
- Asignar: el diálogo llega rellenado desde el cupo tocado, busca personas en el
  servidor (`candidates`, sin distinguir acentos), marca el cupo ocupado con
  quién lo tiene y ofrece «Reemplazar» (`replace`). «Terminar» pide hoy u otra
  fecha (`end`). «Editar fechas» puede quitar la fecha de fin (`end_date: null`).
- Zonas: se crean con sus distritos (multiselección; los ocupados salen
  deshabilitados con su zona), se editan con `PUT .../districts` y al
  desactivarse liberan sus distritos.
- Cada `reason` de error tiene texto propio. El backfill de coordinadores legacy
  (`POST .../backfill`, `dry_run` por defecto) solo aparece como sugerencia
  «Asignar todo el campo a…» cuando el campo no tiene a nadie para todo el campo
  y hay personas con el rol sin asignación.
- Un solo namespace i18n `coordination` (salen `coordinationAdmin` y
  `people.community.coordination`).

### App Móvil

- Hub de coordinación visible para usuarios con rol aplicable:
  `coordinator`, `zone-coordinator` o `general-coordinator`.
- Consume `GET /api/v1/coordination/me/scope` para mostrar secciones asignadas
  y derivar clubes bajo gestión.
- «Fichas por verificar» (verificación de consentimiento de menores) consume
  `GET /api/v1/coordination/me/consent-pending`: una llamada por página de 50,
  con total y resumen por sección (rama `feat/coordinator-pending-consents`,
  mergeada en `development` como PR #181 de sacdia-app y PR #534 de sacdia-backend). El panel tiene la misma cola como vista «Todas mis
  secciones» de las solicitudes de membresía.
- SLA, evidencias e investiduras usan el scope filtrado en backend.
- La superficie de coordinación no muestra aprobaciones de camporee.
- Multirol: si el usuario también es director, las funcionalidades de director
  siguen apareciendo en la app mediante sus permisos/roles existentes.

## Coordinador sin club propio (app)

**Estado**: IMPLEMENTADO en sacdia-app (PR #182, mergeado en `development` el 2026-10-21).

Un usuario con rol global de coordinación (`coordinator`, `zone-coordinator` o `general-coordinator`), sin asignaciones de club visibles (las `designated` no cuentan) y que no actúa en nombre de otra persona, es un **coordinador sin club**. La app lo detecta con `isCoordinatorWithoutClub(user)` (`lib/features/auth/domain/utils/authorization_utils.dart`).

- **Post-registro de dos pasos** (`onboarding_mode = club_exempt`), igual que el pastor sin club: foto y datos personales, sin selección de club. Ya no hay exención en la app: el backend deriva el modo (capability `app.clubless_surface` = `admin_panel.pastor_only` o `coordination.hub_view`) y marca `users_pr.complete = true` al terminar el paso 2 (reconciliación idempotente). La app solo lee `onboarding_mode` (`isCoordinatorWithoutClub` queda para el inicio y la navegación, no para decidir el post-registro). Cancelar una solicitud de membresía no revoca esa finalización. Una cuenta `profile_incomplete` (sin fecha de nacimiento) sigue pasando por el post-registro. Ver `auth.md`, «Modo de ingreso».
- **Inicio**: `CoordinatorHubView` (hub de coordinación), con campana de notificaciones visible solo para este usuario. La navegación tiene dos pestañas: Coordinación y Perfil.
- **Rutas permitidas** (`lib/core/config/coordinator_route_access.dart`): dashboard, perfil, información médica, bandeja de notificaciones, el subárbol `/coordinator` (clubes, revisión de evidencias, revisión de consentimientos, SLA, reportes y perfil de coordinador) `/family` y la cola de inscripciones de club (`/supervision/enrollments`), que el coordinador valida en sus secciones (sacdia-app #342).
- **Perfil sin club** (app #342): las entradas del perfil que llevan a una pantalla de miembro (agregar clase, especialidad o certificación, ver todos los logros o maestrías, carga por certificado) no se muestran si la cuenta no puede abrirla (`canReachRouteProvider`, `lib/core/config/route_reach.dart`). Antes devolvían al inicio sin explicación, y «Mis clases» abierta desde el perfil no tenía botón para volver.
- **Rutas bloqueadas** (redirigen al dashboard): `/coordinator/coord-activities`, honores, clases, club, miembros, actividades e investiduras propias. La misma regla aplica a las notificaciones push y a los deep links.

**Precedencia** cuando el usuario tiene más de un rol:

| Combinación | Inicio | Notas |
|---|---|---|
| Coordinador + tutor | Hub de coordinación | «Mi familia» se abre desde el perfil |
| Coordinador + pastor sin club | Hub de coordinación | Las rutas de autorización siguen accesibles, sin pestaña de navegación |
| Coordinación + supervisión territorial (`supervision.app_view`) sin club | Hub de supervisión | Coordinación queda como pestaña y conserva sus rutas; las de autorizaciones, solo con `investiture.authorize_requests`. Ver [supervision-territorial.md](supervision-territorial.md) |

## Decisiones de diseño

- **Scope por asignación, no por rol global**: el rol habilita acceso; la
  asignación define autoridad real.
- **`club_section` como unidad final**: permite cubrir clubes con varias
  secciones y coordinadores diferentes.
- **Zonas como agrupación de distritos**: respeta la organización real del campo
  local sin duplicar relación club/iglesia.
- **Asignación directa como fallback**: permite operar sin zonas o manejar
  excepciones finas.
- **Multirol explícito**: director y coordinador pueden coexistir salvo en la
  misma sección del mismo club.

## Gaps y pendientes

- Evaluar si en el futuro conviene agregar un endpoint específico de clubes bajo coordinación; por ahora la app deriva clubes desde `sections` en `coordination/me/scope`.
- El backfill solo crea `GENERAL`. Zonas y asignaciones `ZONE`/`SECTION` siguen siendo carga manual: no hay datos de zona/distrito confiables para inferirlas.
- El dashboard de campo local solo queda habilitado para coordinadores con asignación `GENERAL`.
