# Gestion de Clubs (clubes, secciones, cargos)

**Estado**: IMPLEMENTADO

## Descripcion de dominio

El club es la entidad organizacional raiz del sistema SACDIA. En la estructura de la Iglesia Adventista, cada iglesia local puede tener un club que opera una o mas secciones por tipo: Aventureros (ninos de 4-9 anos), Conquistadores (jovenes de 10-15 anos) y Guias Mayores (16+ anos). El club es la identidad institucional permanente; las secciones son las unidades operativas donde se ejecuta el programa formativo.

La jerarquia organizacional completa es: Pais > Union > Campo Local > Distrito > Iglesia > Club > Seccion de Club. Cada nivel tiene su propia entidad en la base de datos y la cadena determina la jurisdiccion administrativa. Los miembros pertenecen a secciones (no directamente al club) mediante asignaciones de rol (`club_role_assignments`) que son anuales (vinculadas a un ano eclesiastico).

Los roles de club (director, subdirector, secretario, tesorero, consejero, miembro) determinan las capacidades operativas de cada persona dentro de una seccion. Estos roles son diferentes de los roles globales del sistema (super_admin, admin, coordinator, user). Un usuario puede tener multiples roles en diferentes secciones y anos eclesiasticos simultaneamente.

Las unidades (`units`) son subdivisiones informales dentro de una seccion (tipicamente 6-8 miembros con un consejero), usadas para organizar actividades en grupos menores. Los enrollments registran la inscripcion anual operativa de cada miembro en una clase progresiva.

La asignacion de un consejero/secretario a una clase progresiva concreta vive en `class_counselor_assignments`: depende de un rol activo en la seccion, pero no forma parte del cargo operativo. Esto permite que un consejero tenga unidad y tambien clase a cargo sin mezclar permisos, cupos de roles y trayectoria pedagógica.

## Que existe (verificado contra codigo)

### Backend (ClubsModule)
- **Controllers**: `src/clubs/clubs.controller.ts` (ClubsController + ClubRolesController en mismo archivo)
- **Service**: `src/clubs/clubs.service.ts`
- **Guards**: JwtAuthGuard, PermissionsGuard, ClubRolesGuard
- **14 endpoints**:
  - `GET /api/v1/clubs` — Listar clubs. Sin `scope` es el directorio del post-registro (amplio para quien no tiene rol territorial). Con `scope=managed`, el listado de gestión que pide el panel: coordinadores, pastor y roles de club ven solo los clubes que cubren (secciones asignadas, distritos, su club); los roles territoriales reciben su recorte en ambos modos.
    - Con `include=signals` (solo con `scope=managed`) suma las señales de la fila y los conteos de las pestañas; `signal` elige la pestaña. Detalle en «Lista de clubes V2» más abajo y en `docs/api/ENDPOINTS-LIVE-REFERENCE.md`.
  - `POST /api/v1/clubs` — Crear club y, en la misma transaccion, una fila de `club_sections` por cada `club_types` activo. Aventureros y Conquistadores son opcionales via `enabled_club_type_ids`. Guías Mayores (detectada por name/slug/code del catalogo, nunca por `club_type_id` numerico) queda `active=true` siempre: si se omite, el backend la inyecta. Array vacio es valido si el catalogo tiene GM; si no hay fila GM → `400 CLUB_SECTION_TYPES_REQUIRED`. Catalogo vacio o id inexistente → `400 CLUB_TYPE_NOT_FOUND`. No se inventa un id GM. El resto de tipos no enviados se crea inactivo. El distrito debe pertenecer al campo local y la iglesia al distrito; si no → `400 CLUB_LOCATION_MISMATCH`.
  - `GET /api/v1/clubs/:clubId` — Obtener club por ID. Un coordinador entra en solo lectura si sus asignaciones cubren alguna sección activa del club; entonces `club_sections` trae solo esas secciones y `sections_scope` vale `covered` (`all` en otro caso)
  - `PATCH /api/v1/clubs/:clubId` — Actualizar ficha del club (roles: director, deputy-director, secretary, secretary-treasurer; permiso `clubs:update`)
  - `DELETE /api/v1/clubs/:clubId` — Desactivar club (`clubs:delete`: `super-admin`, `director-lf` y `assistant-lf`; el Campo local solo dentro de su territorio. Ya no exige el rol de club `director`, desde 2026-12-04)
  - `POST /api/v1/clubs/:clubId/reactivate` — Reactivar club (200; mismo permiso y actores que `DELETE`)
  - `GET /api/v1/clubs/:clubId/sections` — Listar secciones (por defecto solo `active=true`; `?includeInactive=true` para gestion de director/admin). Sin columna `name`; el tipo viene en `club_types`.
  - `GET /api/v1/clubs/:clubId/sections/:sectionId` — Obtener seccion por ID
  - `POST /api/v1/clubs/:clubId/sections` — Camino residual para clubs pre-migracion si falta el tipo; 409 si el tipo ya existe. No acepta nombre propio.
  - `PATCH /api/v1/clubs/:clubId/sections/:sectionId` — Actualizar seccion; `active` es el unico switch de “este club opera esa seccion” para Aventureros y Conquistadores (roles: director, deputy-director, secretary, secretary-treasurer). Guías Mayores no se puede apagar: `400 CLUB_SECTION_MASTER_GUIDES_REQUIRED`. `active=true` en una GM inactiva (legado) esta permitido. `fee`, `souls_target` y meeting no se bloquean. El admin tambien bloquea el toggle en UI.
  - `GET /api/v1/clubs/:clubId/sections/:sectionId/members` — Un coordinador solo en las secciones que cubre. Listar miembros de la seccion con rol y clase anual activa (`current_class`) resuelta desde `enrollments`; excluye a los menores dependientes congelados o purgados (`dependent_profiles.frozen_at` / `purged_at`), mientras que quienes no tienen perfil de dependiente (adultos y adolescentes con cuenta) siguen apareciendo; la purga termina sus asignaciones
  - `POST /api/v1/clubs/:clubId/sections/:sectionId/roles` — Asignar rol a miembro (roles: director, subdirector, secretary)
  - `POST /api/v1/clubs/:clubId/sections/:sectionId/director-assignment` — Asignación inicial de director operativo del año indicado
  - `POST /api/v1/clubs/:clubId/sections/:sectionId/director-designation` — Preelegir director de un año futuro (`director_succession_plans`); header `Idempotency-Key`; no crea CRA `designated`
  - `GET /api/v1/clubs/:clubId/sections/:sectionId/director-designation?yearId=` — Programación abierta del año pedido o `null`
  - `PATCH /api/v1/clubs/:clubId/sections/:sectionId/director-designation` — Reemplazar sucesor (`succession_id`, `version`, `successor_user_id`)
  - `DELETE /api/v1/clubs/:clubId/sections/:sectionId/director-designation` — Cancelar plan no activado (`successionId`, `version`)
  - `POST /api/v1/clubs/:clubId/sections/:sectionId/director-succession` — Destitucion del director en el **mismo** año que `current_assignment_id`
  - `GET /api/v1/clubs/:clubId/leadership` — Liderazgo operativo: solo `status=active` del año eclesiastico vigente. Para un coordinador, solo las secciones que cubre
  - `PATCH /api/v1/club-roles/:assignmentId` — Actualizar asignacion de rol
  - `DELETE /api/v1/club-roles/:assignmentId` — Remover rol de miembro
  - `GET /api/v1/clubs/:clubId/sections/:sectionId/class-counselor-assignments` — Listar responsables pedagógicos por clase. Un coordinador lo lee en solo lectura en las secciones que cubre (`coordinatorSections`) y un pastor, en los clubes de su distrito y sin correo (`pastorDistrict`, sacdia-backend #748)
  - `POST /api/v1/clubs/:clubId/sections/:sectionId/class-counselor-assignments` — Asignar consejero/secretario a clase
  - `PATCH /api/v1/class-counselor-assignments/:assignmentId` — Editar responsabilidad/excepción/fechas
  - `DELETE /api/v1/class-counselor-assignments/:assignmentId` — Revocar asignación pedagógica

### Admin
- **3 paginas funcionales**: clubs list (ver «Lista de clubes V2»), clubs/new, clubs/[id]
- CRUD completo de clubs
- Activar y desactivar (2026-12-04): el formulario de edición ya no tiene el interruptor «Activo» (el API rechaza `active` en `PATCH /clubs/:clubId`). El detalle del club ofrece **Desactivar club…** (o **Reactivar club…** si el club está inactivo) en el menú «…» de la cabecera, junto a «Editar datos del club», con diálogo de confirmación, solo con la capability `clubs.deactivate` (pantalla `clubs`, verbo `delete`: `super-admin`, `director-lf`, `assistant-lf`). Llama a `DELETE /clubs/:clubId` y `POST /clubs/:clubId/reactivate`; no borra nada y cada dirección se deshace con la otra.
- Alta manual (`/dashboard/clubs/new`) e import masivo (`/dashboard/clubs/import`): el panel exige `clubs:create` (`canCreateClubs` + capabilities `clubs.create` / `clubs.bulk_create`). Seed: `admin`, `super-admin` y `assistant-admin` (wildcard de no-delete). `director-lf` / `assistant-lf` listan y gestionan clubs de su territorio; no crean. El API `POST /clubs` no tiene bypass de rol.
- Import masivo (`.xlsx`/`.csv`): los CSV se leen como UTF-8 (con o sin BOM) y, si no lo son, como Windows-1252. Campo local, distrito e iglesia se buscan por nombre sin distinguir mayúsculas ni acentos; el distrito se busca dentro del campo local y la iglesia dentro del distrito. Tras importar, la vista previa se limpia para no reenviar las mismas filas.
- Creacion de club con seleccion encadenada Campo Local > Distrito > Iglesia y checkboxes para habilitar tipos. Aventureros y Conquistadores son opcionales. Guías Mayores llega marcada, bloqueada y se envia siempre en `enabled_club_type_ids` (checkbox deshabilitado + hidden; el payload también la inyecta por nombre/slug/code del catalogo, no por id numerico). GM sola cumple el minimo de una seccion. No hay input de nombre de seccion. Si el actor es `director-lf` / `assistant-lf` (territorio `local_field`) el campo local llega preseleccionado y bloqueado.
- Gestion de secciones desde el detalle del club: KPI y hero cuentan solo `club_sections.active=true`. La pestaña Secciones muestra los slots del catalogo (`GET /catalogs/club-types`, no `/admin/club-types`) con badge activo/inactivo. Aventureros y Conquistadores se pueden encender o apagar; Guías Mayores activa no se puede desactivar (switch bloqueado + la action admin rechaza `active=false`). Si el catalogo no llega, deriva los tipos de las filas existentes. No hay formulario de alta con nombre.
- **Secciones y miembros (V2, 2026-12-04)**. En `development` (PRs sacdia-backend #710, sacdia-app #323 y sacdia-admin #330, mergeados).
  - Una pestaña reúne secciones y miembros y abre por defecto. Las pestañas quedan así: «Secciones y miembros», «Datos del club», «Informes» e «Historial». Los enlaces viejos `?tab=roles` y `?tab=members` llevan ahí.
  - Cabecera: nombre, ubicación (campo local · distrito · iglesia) y un menú «…» con «Editar datos del club» y «Desactivar/Reactivar club…». Sin línea de cifras: viven en las tarjetas.
  - Arriba hay una tarjeta por sección y otra de «Todo el club». Cada tarjeta lleva el logo de la sección, el número de miembros (o de personas en «Todo el club»), el director (o las secciones activas) y cuántos con clase están listos para investidura (`FIELD_APPROVED` o `INVESTIDO`), también en «Todo el club». `?section=all|<id>` guarda la elección; con más de una sección se abre en «Todo el club».
  - «Todo el club» lleva título y, a la izquierda, «Directiva por sección»: una fila por sección con su director y cuántos quedan por inscribir el año siguiente (solo para quien puede inscribir); la fila abre la sección. A la derecha, la tabla de miembros con columna Sección.
  - La vista de una sección muestra el logo, «Cuota · Blanco de almas», «Directiva {año}» y Director del año siguiente en la columna izquierda y la tabla de miembros a la derecha. La cabecera lleva el botón «Inscripción anual {año} · n» (solo con la sección activa) y un menú con «Cambiar director ahora» y «Deshabilitar/Habilitar sección». Una sección deshabilitada muestra un aviso con «Habilitar sección».
  - La tabla busca por nombre y filtra por vista (Todos / Directiva / Miembros); los chips filtran por sección en «Todo el club» y por clase en una sección, con logo o insignia y conteo. Columnas: Persona (con la edad), Sección, Clase del año (con insignia), Investidura (solo el estado actual) y Cargo; la fila abre el perfil a quien puede verlo. Nunca muestra datos de contacto ni la fecha de nacimiento: el API manda `age`.
  - Realineo al mockup V2 aprobado (`mockups/panel-redesign/miembros/v2-por-seccion.html`): en `development` (PRs sacdia-backend #711, sacdia-app #324 y sacdia-admin #331, mergeados).
  - Matriz de acceso aprobada:

    | Rol | Qué hace en la pantalla |
    |---|---|
    | `super-admin` | Todo |
    | `admin` | Todo en su territorio, salvo desactivar el club |
    | `assistant-admin` | Edita el club, las secciones y la inscripción anual. No asigna ni quita cargos, ni designa o cambia director |
    | `director-lf`, `assistant-lf` | Asigna y quita cargos, designa director, cambia director, inscribe, desactiva o reactiva el club, habilita o deshabilita secciones. No edita los datos del club |
    | Unión y división | Solo lectura, más informes |
    | Coordinadores | Solo las secciones que cubren. Sin Informes, sin Historial, sin acciones y sin perfil |
    | Pastor | Clubes de sus distritos, solo lectura: secciones, miembros, historial e informes trimestrales y anuales (una fila por sección y periodo, cada fila descarga el PDF; no abre la pantalla del informe). Sin perfil |

  - Gates del panel:
    - `clubs.sections.update` usa `club_sections.manage`.
    - `clubs.manage_roles` y `clubs.revoke_roles` usan `club_roles.assign_section`.
    - `clubs.annual_enroll` usa `club_members.annual_continuations`. La pantalla `annual_continuations` del catálogo (panel y app) usa esa misma capability más `club_members:approve`, así que unión y división ya no la ven.
    - «Ver perfil» requiere `users.view_detail`.
    - El tab Informes usa `reports.view_club_periodic` (`clubs.reports`). Quien no abre las pantallas de informes (el pastor) descarga el PDF por la ruta del club (`clubs.reports_download`).
  - Acceso del pastor (2026-12-04, en `development` (PRs sacdia-backend #711, sacdia-app #324 y sacdia-admin #331, mergeados)):
    - Panel: un pastor sin otro rol abre `/dashboard/clubs` y `/dashboard/clubs/<id>` (`isPastorClubPath`), y ve «Clubes» en el menú. El listado usa `scope=managed`, que ya lo limita a sus distritos. El resto de `/dashboard/clubs/*` (actividades, carpetas, alta, edición) sigue cerrado.
    - App: el pastor sin club tiene la pestaña «Clubes» (`/pastor/clubs` y `/pastor/clubs/:clubId`), con la lista y el detalle de supervisión (cifras, secciones y directiva). Miembros, historial e informes quedan en el panel.
- Gestion de unidades por club/seccion, enviando `club_section_id` al backend
- Listado de miembros por seccion
- Perfil de miembro desde el listado de seccion: actores con lectura de miembros en su seccion activa pueden abrir el perfil basico, clases y honores si el usuario tiene asignacion activa o pendiente en esa misma seccion
- Asignacion y revocacion de roles de club
- Asignacion inicial de director por seccion cuando la seccion todavia no tiene director activo, visible para `super-admin`, `admin`, `director-lf` y `assistant-lf`
- Designacion de director del año siguiente (`DesignationBlock` en el tab de secciones, `sacdia-admin/src/components/clubs/detail/sections-tab.tsx`): un bloque aparte del director operativo, copy “Designar director del próximo año”. Visible para `super-admin`, `admin`, `director-lf` y `assistant-lf`. Si el último corte de año omitió el plan, el bloque muestra la causa (`block_code`, con texto localizado `designationBlock.<code>` o el código crudo) y la fecha del último intento (`last_attempt_at`)
- Destitucion del director **del año vigente** (`POST .../director-succession`): cierra esa asignacion y nombra otro director del **mismo** año. No usar este flujo para el nombramiento de diciembre / N+1

### Lista de clubes V2 «Pendientes en la fila»

En `development` (sacdia-backend #748 y sacdia-admin #360). La app no cambia: su lista de supervisión (`supervision_clubs_remote_data_source.dart`) pide `scope=managed` sin `include`, y esa respuesta queda igual. La pantalla es `/dashboard/clubs`; lee `GET /clubs?scope=managed&include=signals`.

**Qué muestra**
- Título «Clubes» y una frase de hallazgo en texto normal: cuántas secciones quedan sin director para el año siguiente y cuántos miembros hay por inscribir (`meta.finding`). Si no hay nada, no hay frase.
- Una línea de lugar: campo (o unión) · clubes activos · secciones activas · miembros, con los totales de todo el alcance (`meta.scope_totals`).
- Pestañas con subrayado y su conteo atenuado: Todos, Necesitan algo, Sin director, Sin director para {año siguiente}, Por inscribir, Cargos vacantes y Sin informe. Los conteos son de clubes en todo el alcance, no de la página. Se ven todo el año. Si el API no conoce el año siguiente, la pestaña «Sin director para {año}» se oculta. «Sin informe» sale cuando `meta.reports_visible` es `true`, aunque cuente 0 o `report_month` sea `null` (por ejemplo, un campo filtrado sin meses iniciados); para el coordinador (`false`) se oculta y un `?signal=late_report` vuelve a «Todos». La fila «Informe de {mes}» de la hoja necesita `report_month`. La pestaña va en la URL (`?signal=`).
- Búsqueda y filtro de distrito. El filtro de campo toma sus opciones de `meta.local_fields` y solo sale con dos o más; un `?localFieldId` o `?districtId` fuera del alcance (por ejemplo, un enlace compartido) se descarta: la API responde 403 y la pantalla repite la consulta sin esos filtros y los quita de la URL. La lista trae clubes activos; `?active=false` pide los inactivos.
- Tabla con cuatro columnas: Club (con distrito e iglesia), Secciones (un logo por sección en huecos fijos, en el orden Aventureros, Conquistadores, Guías Mayores, con tooltip; la inactiva va atenuada), Miembros y Siguiente paso (un chip con la señal más urgente, «y N más» si hay otras). Por debajo de 640 px cada fila ocupa dos líneas. Paginación de 20.
- En «Todos», la página se agrupa en «Necesitan algo» y «Listos» (este último plegado) y, si hay, «Inactivos». Los grupos son de la página. En las demás pestañas la lista va sin grupos.
- Si las señales no llegan, el bloque muestra un error con «Reintentar»; nunca se lee como «Listos». Cada pestaña vacía tiene su mensaje.

**Hoja del club.** Al pulsar una fila se abre una hoja a la derecha. Muestra, por sección activa: director, director del año siguiente (continúa, designado, sin designar o bloqueada), por inscribir e informe del mes. Con `j` y `k` pasa al club siguiente o anterior de las filas en vista. La acción directa lleva al detalle del club, a esa sección (`/dashboard/clubs/[id]?tab=sections&section=<id>`), donde ya viven asignar, designar e inscribir; la lista no duplica esos diálogos. «Abrir club» lleva al detalle. Un coordinador recibe solo las secciones que cubre (`sections_scope: covered`) y ve solo esas. La fila del informe se oculta cuando `meta.report_month` es `null`.

**«Crear club».** Es el botón principal y trae un menú con «Importar clubes»; los dos exigen `clubs:create`. Por rol:
- `super-admin`, `admin` y `assistant-admin`: ambos habilitados.
- `director-lf` y `assistant-lf` (territorio de Campo local): los ven deshabilitados con el motivo «Lo hace la administración».
- Unión, división, coordinadores y pastor: no los ven; la pantalla indica que es de solo lectura. La nota del coordinador sale de `meta.sections_scope = covered`, así que también la ve con la lista vacía.

El menú de fila «…» (Ver detalle, Editar) se mantiene.

**Reglas de las señales.** Cada sección activa puede tener varias; el paso de la sección es la más urgente y el del club, el peor de sus secciones. Orden de urgencia:
1. **Sin director**: la sección no tiene director activo este año.
2. **Sin director para {año siguiente}**: no hay plan abierto (`scheduled` o `activated`) en `director_succession_plans` para el año siguiente. Un plan `blocked` cuenta como pendiente y la hoja lo marca «bloqueada». Sin año siguiente en el sistema, la señal no se calcula.
3. **Por inscribir**: miembros de la sección con asignación `inactive` en el año eclesiástico **actual**, sin otra asignación activa de miembro ni ser director. Es la base de la lista de no inscritos; **no** suma los candidatos históricos ni los de cambio de tipo de las continuaciones. El número exacto está en la hoja de continuaciones del detalle y puede ser mayor.
4. **Cargos vacantes**: falta subdirector, secretaría o tesorería. El secretario-tesorero cubre secretaría y tesorería. Los consejeros no cuentan.
5. **Sin informe**: el último mes cuyo corte ya pasó está en estado `late`; se muestran los días de atraso. Un mes en captura o cerrado sin entregar no cuenta, ni una sección sin inscripción del periodo.

Un club sin señales es «Listo». Los miembros de una sección son los usuarios distintos con asignación activa en el año vigente (visibles: los menores congelados o purgados no cuentan); los del club suman los de sus secciones activas.

**Orden.** En «Todos», primero los que necesitan algo, por urgencia de su paso, y luego los listos, cada grupo por nombre. En una pestaña de señal, primero los clubes que la acumulan más (secciones sin director, personas por inscribir, cargos que faltan, días de atraso), luego por nombre. El orden se aplica antes de paginar.

**Quién ve qué.** El coordinador solo ve y cuenta las secciones que cubre. El informe lo ve quien tiene `reports.view_club_periodic`; el coordinador no, así que su `report` es `null` y «Sin informe» no le cuenta clubes. Un rol de club ve el informe solo de sus secciones; el pastor, el de los clubes de su distrito. La respuesta no lleva correos ni datos de menores; los nombres son del director y del sucesor designado.

**Detalle del club (mismo cambio).** La inscripción anual del detalle lleva el año actual, el mismo que usan `annual-continuations` y la lista. El conteo «N por inscribir» de cada sección suma los candidatos con `source = not_enrolled` de todas las páginas, así que coincide con la lista. La hoja de inscripción sigue mostrando a todos los candidatos y llega a todos aunque pasen de 100. El panel también lee bien el año vigente: `GET /catalogs/ecclesiastical-years/current` responde `ecclesiastical_year_id`, no `year_id`, y antes el detalle quedaba sin año. Con eso se apagaban en silencio el año de la directiva, asignar cargos y la sucesión de director, aunque el backend los permitiera. Un coordinador ya ve los consejeros de las secciones que cubre: la lectura de `class-counselor-assignments` le daba 403 y el detalle mostraba «No pudimos cargar a los consejeros». El pastor de distrito también los ve, sin el correo de cada consejero.

`GET /clubs` sin `scope` (el directorio del post-registro) no cambia.

### App Movil
- **3 features relacionados**:
  - Club: 1 screen (ClubView) — informacion general del club contenedor y tipo de seccion (`{club.name} · {club_types.name}`); no se edita nombre propio de seccion
  - Members: 3 screens (MembersView, MemberProfileView, RoleAssignmentView) — listado y gestion de miembros
  - Units: 2 screens (UnitsListView, UnitDetailView) — gestion de unidades con data layer propio, miembros, registros semanales y categorias de scoring
- Consume endpoints de clubs, sections, members, role assignments, units y scoring-categories

### Base de datos
- `clubs` — Clubs contenedores (uno por iglesia)
- `club_sections` — Slots tipados del club (una fila por `club_type` activo). Sin nombre propio; `active` habilita o deshabilita el tipo. Consolidado de las antiguas tablas `club_adventurers`, `club_pathfinders`, `club_master_guilds` (Decision 10, 2026-03-17)
- `club_types` — Catalogo de tipos de club (Aventureros, Conquistadores, Guias Mayores)
- `club_role_assignments` — Asignaciones de roles a usuarios en secciones (anual)
- `class_counselor_assignments` — Asignaciones pedagógicas por usuario + sección + clase + año, vinculadas opcionalmente al `club_role_assignment` activo
- `role_slot_limits` — Limites maximos de asignaciones activas por rol y seccion
- `units` — Unidades dentro de secciones
- `unit_members` — Miembros asignados a unidades
- `enrollments` — Inscripciones anuales operativas

### Contrato de miembros por sección

El listado de miembros no debe inferir "Sin clase" desde la ausencia de datos en el cliente. El backend expone `current_class` por cada asignación activa de rol tomando la inscripción activa del año eclesiástico vigente y filtrándola por el `club_type_id` de la sección consultada. Si un miembro está inscrito en "Guía" de Conquistadores, la app y el panel deben renderizar esa clase en el grupo/ficha correspondiente.

## Requisitos funcionales

1. Debe ser posible crear clubs asociados a una iglesia
2. Al crear un club se generan siempre las filas de `club_types` activos (hoy Aventureros, Conquistadores, Guias Mayores). Los checkboxes de Aventureros y Conquistadores marcan `club_sections.active`. Guías Mayores queda `active=true` aunque no tenga director y aunque el actor no la marque. Al menos un tipo debe quedar habilitado; GM sola basta.
3. La constraint unique `(main_club_id, club_type_id)` impide duplicar secciones del mismo tipo
4. Los miembros se vinculan a secciones mediante asignaciones de rol anuales
5. Los roles de club determinan los permisos operativos (quien puede crear actividades, gestionar finanzas, etc.)
6. Debe ser posible listar miembros de una seccion con sus roles activos
7. Debe ser posible abrir el perfil basico, clases y honores de miembros activos o solicitantes pendientes de la seccion activa sin exponer subrecursos sensibles por defecto
8. Las secciones deben registrar dias y horarios de reunion, cuota y meta de almas
9. El director del club es el unico que puede eliminar secciones. Desactivar y reactivar el club lo hacen solo `super-admin`, `director-lf` y `assistant-lf` (`clubs:delete`; el Campo local, en su territorio): la directiva del club edita la ficha pero no cambia `active`
10. Las asignaciones de rol deben estar vinculadas a un ano eclesiastico para mantener historico
11. Las unidades deben pertenecer a una seccion activa; sus miembros deben pertenecer a esa misma seccion
12. Una seccion no puede tener mas cargos activos que los definidos para la directiva: `director` 1, `deputy-director` 2, `secretary` 1, `treasurer` 1 y `secretary-treasurer` 1
13. `secretary-treasurer` es excluyente con `secretary` y `treasurer` separados dentro de la misma seccion
14. Una clase de la sección puede tener máximo 3 responsables pedagógicos activos por año: 1 principal y hasta 2 apoyos (a lo sumo un `assistant` o subconsejero y un `substitute`).
15. Una persona puede tener hasta 2 clases activas en la misma sección/año; la segunda requiere marca de excepción y justificación.
16. **Elegibilidad de cargos por Guía Mayor** (backend, `ClubRoleEligibilityService`): (1) quien solo cursa una clase de Aventureros o Conquistadores solo puede tener el cargo `member`; (2) quien es elegible GM puede tener cargos de servicio (`director`, `deputy-director`, `secretary`, `treasurer`, `secretary-treasurer`, `counselor`) en secciones AV/CQ y `member` en la sección GM; (3) un elegible GM no puede ser (ni volver a ser) `member` de una sección AV/CQ. Elegible GM = clase `GM-01` (por `asset_code`) en `INVESTIDO` o `APPROVED` (cualquier año), o inscripción activa en `IN_PROGRESS`, `SUBMITTED_FOR_VALIDATION`, `CLUB_APPROVED`, `COORDINATOR_APPROVED` o `FIELD_APPROVED`. `REJECTED` y `EXPIRED` no cuentan. GM prevalece sobre cualquier inscripción cruzada AV/CQ. Errores 403: `CLUB_ROLE_GUIDE_MAJOR_REQUIRED` (reglas 1/2) y `CLUB_ROLE_MEMBER_REQUIRES_GUIDE_MAJOR_SECTION` (regla 3). Tipo de sección no reconocible: solo regla 1 y warning en log.
17. **Cargos de servicio de un Guía Mayor en AV/CQ**: (D1) un cargo de servicio (`deputy-director`, `secretary`, `treasurer`, `secretary-treasurer`, `counselor`) en una sección AV/CQ solo se asigna a quien tiene fila `member` con estado `active` o `pending` en la sección GM del club en el año eclesiástico **vigente**; si no, 409 `CLUB_ROLE_GM_MEMBERSHIP_REQUIRED`. Aplica a `POST /clubs/:clubId/sections/:sectionId/roles`; el nombramiento de director queda fuera. (D4) se pueden tener cargos en secciones distintas, pero quien ya tiene un cargo de servicio activo en la misma sección y año no recibe otro (ni el mismo): 409 `CLUB_ROLE_ALREADY_HELD`. Para descubrir candidatos, `GET /clubs/:clubId/sections/:sectionId/role-candidates` (y `/:userId`) lista Guías Mayores del club con `group` (`available`, `with_role`, `not_enrolled`), cupos y `allowed_roles`; solo lo ve quien puede asignar en esa sección (`club_roles:assign`: director de la sección, admin, Campo Local) y nunca expone correo ni teléfono. Las etiquetas del `guide_major.basis` son de la app.
18. **Constancia de consejería (preparada, modo INFO)**: quien ocupe un cargo de servicio (`director`, `deputy-director`, `secretary`, `treasurer`, `secretary-treasurer`, `counselor`; no `instructor`) deberá subir una constancia de consejería (el curso de consejeros equivale a las 10 horas de consejería; hay un solo tipo de constancia). Hoy **no es obligatoria**: `role_requirements` queda sembrada en modo `INFO` y el detalle de candidato (`role-candidates/:userId`) solo la muestra (`requirements`, `credentials`). Activarla es un cambio de datos: pasar `mode` a `WARN` o `BLOCK` y fijar `effective_from`. Con `BLOCK` vigente, `POST` y `PATCH` de cargos (y la designación de director) responden 409 `CLUB_ROLE_REQUIREMENT_MISSING` si falta la constancia y el cargo sale de `allowed_roles`. Aplica a asignaciones nuevas desde `effective_from`; nadie pierde un cargo a mitad de año. Una certificación equivalente aprobada (`equivalent_certification_id`) también cuenta. Revisan Campo Local (`director-lf`, `assistant-lf`), coordinadores (`coordinator`, `zone-coordinator`, `general-coordinator`) y el pastor del distrito del club; basta una aprobación y se guarda quién aprobó y con qué rol. El director del club nunca revisa. Detalle en «Revisión de constancias».

## Revisión de constancias

Flujo de la constancia de consejería (ver requisito 18). La persona la sube desde su cuenta y la revisa alguien de su alcance. Endpoints en `docs/api/ENDPOINTS-LIVE-REFERENCE.md`, «service-credentials».

**Quién sube.** Solo la cuenta de un adulto (`/users/me/service-credentials`): un tutor actuando, un adolescente supervisado y un dispositivo vinculado quedan fuera. Indica solo la fecha de término (no futura) y el archivo (PDF, JPG o PNG de hasta 10 MB). El archivo va por URL firmada a un bucket R2 privado (`CERTIFICATION_EVIDENCE`) y se confirma con `confirm`; hasta entonces (`upload_status = PENDING_UPLOAD`) nadie más la ve. Solo puede haber una constancia confirmada en revisión por tipo. Puede retirarla mientras no esté aprobada.

**Quién revisa y a quién ve.** Permiso `service_credentials:review` (capacidad `service_credentials.review` en `GET /auth/me`). El alcance lo resuelve el servicio: la persona debe tener un cargo activo (cualquiera, año eclesiástico vigente) en un club dentro del alcance del revisor.

| Revisor | Ve a las personas de |
| --- | --- |
| `super-admin` | Todos, aunque no tengan club |
| `admin`, `assistant-admin` | Personas de los clubes de su territorio ancla (Unión, si no Campo Local, si no División); sin ancla, nadie (2026-12-04) |
| `director-lf`, `assistant-lf` | Clubes de su Campo Local |
| `coordinator`, `zone-coordinator`, `general-coordinator` | Secciones de sus asignaciones de coordinador activas (el territorio que ya usa la coordinación) |
| `pastor` | Clubes de los distritos que tiene asignados como pastor de distrito, mientras tenga cuenta activa y el rol `pastor` (misma regla que las autorizaciones de investidura) |

El director del club nunca revisa; los roles de unión y DIA tampoco tienen el permiso. `assistant-admin` lo recibe igual que `admin` (migración `20261207130000_assistant_admin_service_credentials`). Nadie revisa su propia constancia, ni siquiera un admin (403 `SERVICE_CREDENTIAL_SELF_REVIEW`; sus propias constancias tampoco aparecen en su bandeja). Una constancia fuera del alcance responde 404, igual que una inexistente.

**Estados.** `PENDING_REVIEW` (confirmada, esperando), `APPROVED` y `REJECTED`. Una aprobación basta: se guarda `reviewed_by_id`, `reviewed_at` y `reviewer_role`, el rol por el que se concedió el alcance (si el revisor tiene varios, gana el primero de: `super-admin`, `admin`, Campo Local, coordinador, `pastor`). La constancia vale el año eclesiástico vigente: al aprobar, `expires_at` es el último día del año eclesiástico en curso, sin importar la fecha del curso, y el revisor no la elige (backend #753). Lo aprobado en 2026 vence el 31 de diciembre de 2026. Vencida deja de contar. La migración `20261217140000_service_credentials_yearly_expiry` dio a las aprobadas sin vencimiento el cierre del año en que se aprobaron. Rechazar exige un motivo de 5 a 500 caracteres que ve el dueño. Decidida una vez, la constancia no se vuelve a decidir (409 `SERVICE_CREDENTIAL_NOT_PENDING`); si la rechazan, la persona sube una nueva. Cada decisión escribe un evento de auditoría crítico (`SERVICE_CREDENTIAL_APPROVED` o `SERVICE_CREDENTIAL_REJECTED`) en la misma transacción y avisa al dueño por notificación.

**Efecto en los cargos.** `RoleRequirementService` cuenta como cumplida la constancia aprobada y no vencida (o la certificación equivalente). Como «en revisión» solo cuenta la que tiene archivo confirmado: una en `PENDING_UPLOAD` no cuenta (backend #749). Mientras `role_requirements` siga en `INFO` solo se muestra. `GET /admin/role-requirements` y `PATCH /admin/role-requirements/:id` (`role_requirements:manage`, solo `admin` y `super-admin`) cambian `mode`, `effective_from` y la certificación equivalente con auditoría; cuándo pasar a `WARN` o `BLOCK` es una decisión de datos aparte.

**Pantalla del panel (V2).** `/dashboard/service-credentials` («Por atender › Certificados», admin #362, backend #749). Arriba, una frase: cuántas esperan revisión, de quién es la más antigua y desde cuándo, y cuántas llevan 10 días o más; en Aprobadas, cuántas vencieron y cuántas vencen en 60 días. Tres pestañas con su cuenta (Por revisar, Aprobadas, Rechazadas), búsqueda por nombre o club, selector de Campo Local si el revisor ve dos o más y, en Aprobadas, chips de vigencia (Todas, Vencen en 60 días, Vencidas). Columnas por pestaña: Por revisar muestra cuándo terminó el curso, el archivo, «Antes» (primera o reenvío tras un rechazo) y la espera; Aprobadas, quién aprobó y la vigencia; Rechazadas, quién rechazó, el motivo y «Después» (si la persona envió otra). La sección va en su columna con su logo. La hoja (672 px) dice el estado actual en una frase, muestra el documento con «Ver en grande» y «Descargar», los datos con el cargo de este año y «Sus otras constancias». Al aprobar, la hoja dice hasta cuándo vale: «Vencerá el 31 dic 2026, al cerrar el año eclesiástico 2026»; sin año vigente no deja aprobar (admin #366). En la app, la hoja de aprobar dice lo mismo y ya no pide fecha (app #337). Rechazar pide motivo con frases frecuentes y contador. Al decidir se abre la siguiente pendiente.

## Decisiones de diseno

- **Club como identidad, seccion como slot tipado**: El club (`clubs.name`) es la identidad visible. Las secciones no tienen nombre propio; la etiqueta canonica es `{clubs.name} · {club_types.name}` (ej. `Panteras · Conquistadores`). Unirse, post-registro, camporee y QR solo usan secciones `active=true`. Aventureros y Conquistadores se pueden apagar; Guías Mayores permanece activa en todo club.
- **Guías Mayores siempre activa**: Runtime: cada club opera una seccion GM `active=true` desde el alta (`POST /clubs` inyecta el tipo por name/slug/code si se omite). No se puede desactivar (`PATCH .../sections/:sectionId` con `active=false` → `400 CLUB_SECTION_MASTER_GUIDES_REQUIRED`). No exige director. Quien no se inscriba en GM simplemente no participa de las actividades de asociacion de ese tipo. Crecimiento: oficiales se autoinscriben por la app (post-registro 16+) en GM de ese club como `member pending` y despues reciben cargos de AV/CQ via `assignRole`. El admin identifica GM por nombre/slug/code del catalogo (`Guías Mayores`, `Guias Mayores`, `Master Guides`, `master_guides`, `master_guilds`), no por `club_type_id` numerico. El panel ya bloquea el checkbox/switch; el API es la fuente de verdad.
- **Consolidacion de secciones**: Las tres tablas originales (`club_adventurers`, `club_pathfinders`, `club_master_guilds`) se consolidaron en `club_sections` con un `club_type_id` discriminador (Decision 10)
- **Roles anuales**: Las asignaciones de rol tienen `ecclesiastical_year_id`, permitiendo que un miembro cambie de rol entre anos sin perder historico
- **Asignacion inicial de director**: para una seccion sin director operativo del año vigente, el Admin usa `POST /clubs/:clubId/sections/:sectionId/director-assignment`, que crea una asignacion `director` `status=active` para el usuario y **año eclesiástico vigente**. Un year distinto del vigente → 400 `CLUB_DIRECTOR_DESIGNATION_YEAR_INVALID`. Si ya existe director operativo de ese año, el backend rechaza el alta.
- **Preelección vs operativo**: se preelige al director del año **siguiente** con `POST /clubs/:clubId/sections/:sectionId/director-designation` (fila en `director_succession_plans`, no CRA `designated`). Quién puede: `SectionRoleMutationPolicy` (`super-admin`, `admin`, y `director-lf`/`assistant-lf` del mismo campo local); además el POST exige un rol global de esa lista, así que ni la unión ni la DIA designan y un director de sección tampoco. Solo se acepta el año siguiente (`EcclesiasticalYearService.getNextYear`); otro año → 400 `CLUB_DIRECTOR_PLAN_YEAR_INVALID`. Ventana: del 1 de octubre al 31 de diciembre según la **fecha de negocio del campo local** del club (`DIRECTOR_DESIGNATION_WINDOW`, meses 10–12); fuera → 403 `CLUB_DIRECTOR_PLAN_WINDOW_CLOSED`. La elegibilidad de Guía Mayor (`ClubRoleEligibilityService`) y el consentimiento del menor (409 `MR_CONSENT_NOT_VERIFIED`) se validan **al designar y al reemplazar** (PATCH), no solo en el corte. Auditoría crítica en la misma transacción: `DIRECTOR_SUCCESSION_SCHEDULED`, `DIRECTOR_SUCCESSION_REPLACED`, `DIRECTOR_SUCCESSION_CANCELLED`. El GET del plan expone también `attempt_count`, `last_attempt_at` y `block_code` (intentos y causa del último corte que lo omitió). Eso **no** destituye al director del año vigente ni aparece en `/auth/me` ni invalida la caché del sucesor. `GET /clubs/:clubId/leadership` solo lista `status=active` del año eclesiastico vigente. En UI hay un solo bloque de director operativo; la programación se consulta por el GET restringido.
- **Destitucion (año vigente)**: `POST /clubs/:clubId/sections/:sectionId/director-succession` cierra `current_assignment_id` (`active=false`, `status=ended`, `end_date`) y crea un director `active` del **año vigente**. El year del body y el de la asignación deben coincidir con `getCurrentYear()`; si no → 400 `CLUB_DIRECTOR_DESIGNATION_YEAR_INVALID`. **No** es la herramienta de diciembre para N+1: para el próximo año usar designation. La autoridad es la de `SectionRoleMutationPolicy` (unión/DIA no destituyen; 403 `CLUB_ROLE_MUTATION_FORBIDDEN`), la elegibilidad GM y el consentimiento se validan antes de terminar al saliente, y el evento crítico es `DIRECTOR_SUCCEEDED`. `assignRole` / `updateRoleAssignment` no pueden escribir `status=designated` ni mover un director a un año no vigente. Una fila `designated` legado no reconciliada rechaza cualquier mutación → 409 `CLUB_DIRECTOR_DESIGNATED_UNRECONCILED`.
- **Corte de año**: cron `5 6 * * *` UTC más `OnModuleInit` de recuperación, `job_name` `ecclesiastical-year-cut`. Unidad = club + año: lock `pg_advisory_xact_lock`, ledger `club_year_transitions`. Cierra cargos **vencidos por fecha** (`ecclesiastical_years.end_date < año vigente.start_date`) a `status=ended` con `end_date` = fin del periodo saliente (conserva un `end_date` anterior más temprano). Activa planes `scheduled` de `director_succession_plans` creando director `active`; **no** activa CRA `designated` legado. Si no puede activar un plan (sucesor no elegible, menor sin consentimiento verificado o la sección ya tiene director activo) lo omite: sigue `scheduled` y registra `attempt_count`, `last_attempt_at` y `block_code` (el GET de `director-designation` los expone). Detalle y avisos en `docs/features/cron-automation.md` (job 11). Junta AV/CQ **y `counselor`** (D6) retornan a GM como `member inactive` (política T1); `member` sigue no inscrito en **su** sección. No llama `closeYear`, no blacklistea JWT. Queda **un** director operativo visible por seccion. Ledger e índices anuales aplicados a Neon development (2026-09-11).
- **Enforcement de elegibilidad GM**: la validacion corre dentro de la transaccion de cada escritura, solo al crear, cambiar de rol o reactivar (terminar o editar campos no relacionados nunca se valida, para que un infractor legado pueda cerrarse). *Hard-fail 403*: `assignRole`, `updateRoleAssignment`, `director-assignment`, `director-succession`, solicitud y aprobacion de asignacion, aprobacion de solicitud de membresia, post-registro y aprobacion de transferencia (si algun cargo activo a mover viola la regla en la seccion destino, se rechaza con el codigo de la regla y no se mueve nada; el revisor puede rechazar la solicitud). *Soft-block*: la inscripcion anual por directiva responde `blocked` con el codigo y el lote continua (el salto de tipo por violacion responde `skipped`, solo con `logger.warn`, sin notificacion); el corte de año omite el plan `scheduled` del sucesor no elegible, deja el plan `scheduled`, registra `logger.warn` y notifica (ver `cron-automation.md`). Pasan sin bloqueo: retorno a GM de directivo AV/CQ y salto CQ→GM como `member` en la seccion GM. `GET /clubs/:clubId/sections/:sectionId/members/:userId/assignable-roles` alimenta los selectores de admin y app (los clientes no replican reglas). Fuera de alcance v1: reevaluar cargos cuando cambia la inscripcion despues (GM vencido, miembro que pasa a elegible). Infractores existentes se limpian con scripts auditados (no se toleran), con aprobacion previa por entorno.
- **Limites de directiva**: `role_slot_limits` define los cupos por seccion y el backend tambien conserva fallback canonico para cargos criticos aunque falte el seed. La regla se aplica al crear asignaciones directas, al actualizar un rol y al revisar solicitudes de asignacion.
- **Contexto activo**: `users_pr.active_club_assignment_id` persiste el contexto de club activo del usuario, usado por `ClubRolesGuard` para resolver autorizacion
- **Autorizacion por jerarquia de roles**: Director y subdirector cubren la mayoria de escrituras; secretary y secretary-treasurer tambien editan la ficha del club (`clubs:update`) y la seccion (`club_sections:update`)
- **Cargo vs responsabilidad pedagógica**: `club_role_assignments` define el cargo en la sección; `class_counselor_assignments` define qué clase acompaña ese actor durante el año.

## Gaps y pendientes

- **Vinculacion institucional incompleta**: Canon define estados de vinculacion (activo, cerrado, suspendido, pendiente) y tipos (formativa, liderazgo, apoyo) — el runtime solo tiene `club_role_assignments` sin esa granularidad
- **Sin trayectoria historica**: Canon define preservar transiciones entre secciones — no hay estructura dedicada para historico de secciones
- **Trazabilidad historica de unidades**: No hay auditoria dedicada para cambios de unidad o movimientos entre unidades
- **Sin invitaciones**: No hay flujo para invitar miembros a un club/seccion; la vinculacion es manual
- **Transferencias parciales**: existe flujo de solicitudes de transferencia entre secciones; al aprobar, mueve la asignacion activa a la seccion destino del mismo tipo de club y conserva la clase anual actual. Aun falta auditoria dedicada de trayectoria historica de secciones.

## Prioridad y siguiente accion

- **Prioridad**: Baja — feature funcional en las tres capas; quedan mejoras de trazabilidad y vinculacion institucional
- **Siguiente accion**: Considerar agregar estados de vinculacion al modelo de `club_role_assignments` y auditoria de movimientos de unidades para alinearse con el canon.

## Plantilla anual de miembros

- **Plantilla anual**: La directiva vigente con `club_members:approve` en la **sección destino** lista e inscribe no inscritos del año eclesiástico vigente (`GET`/`POST /club-sections/:sectionId/annual-continuations`). Fuente: pertenencia actual no inscrita (`member inactive` + política T1), no el roster exclusivo del año pasado. Solo cuentan filas con rol `member`: quien únicamente tuvo cargos de servicio (subdirector, secretario, tesorero, consejero…) en la sección no aparece, y esos cargos tampoco determinan la sección base. Cada fila trae `eligibility`/`blocked_reason`: `blocked` con `CLUB_ROLE_MEMBER_REQUIRES_GUIDE_MAJOR_SECTION` si la persona es elegible a Guía Mayor y la sección es AV/CQ, `ANNUAL_AGE_ABOVE_CLUB_TYPE` si su edad al inicio del año supera el rango del tipo de club de la sección, o el código de `suggested_class` cuando este queda `blocked`. Paginación `page`/`limit` y `search`. El dueño del perfil no autoriza el POST.
- **Activación**: POST activa la fila `member inactive` del año actual en esa sección y, en la misma transacción, matricula la clase resuelta (`enrollment_id` en outcome `enrolled`). Si el salto de tipo es aceptado y no hay CRA base en destino, crea `member` active ahí. Si ya hay `member active` ahí, `already_enrolled`. Un cargo de director en otra sección no cuenta como inscrito aquí. No se copian cargos. Catálogo incompleto, edad insuficiente o sin sección destino: `blocked` `ANNUAL_CLASS_POLICY_UNRESOLVED`. Una persona mayor que el tipo de club de la sección (rango de edad por catálogo de clases, misma regla que post-registro) o elegible a Guía Mayor en AV/CQ: `blocked` `ANNUAL_AGE_ABOVE_CLUB_TYPE` / `CLUB_ROLE_MEMBER_REQUIRES_GUIDE_MAJOR_SECTION`, sin escribir nada. Última Guía Mayor: `path_complete`, sin inscripción nueva. El salto formativo AV→CQ / CQ→GM (R13–R14) sí se habilita; el retorno de directivo AV/CQ a GM (R04) no. Guía Mayor multianual: dentro de los 3 años se conserva la misma inscripción; investido, `path_complete`; vencido sin investidura, inscripción nueva. Nunca resuelve hacia Avanzado o Instructor. Ver [clases-progresivas.md](clases-progresivas.md).
- **Fantasma (ghost)**: El corte no reescribe filas históricas a `inactive` para representar el año actual. Cargos vencidos quedan `ended`. La pertenencia actual no inscrita es una fila `member` `status=inactive` del año vigente (`AnnualMembershipPolicyService.ensureNotEnrolled`). Copy: "No inscrito este año. La directiva realiza tu inscripción".
- **Autoinscripción (D01 pendiente)**: `POST /users/:userId/membership/annual-enroll` responde **403** `ANNUAL_ENROLL_REQUIRES_DIRECTIVE` y no escribe nada. No convertir en `pending` de post-registro.
- **No se copian cargos**: La inscripción anual no sustituye un director operativo de la sección destino por `member`. El director del año siguiente se nombra vía designation (Campo Local) o succession (destitución año vigente).
