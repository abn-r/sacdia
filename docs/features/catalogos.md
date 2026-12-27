# Catalogos

**Estado**: IMPLEMENTADO

## Descripcion de dominio

Los catalogos son los datos de referencia del sistema SACDIA. Se dividen en dos grandes familias: catalogos geograficos (jerarquia organizacional de la iglesia) y catalogos de referencia (clasificadores de dominio). Ambas familias tienen dos niveles de acceso: lectura publica (sin autenticacion, para formularios de registro y consulta) y administracion CRUD (restringida a roles admin).

La jerarquia geografica sigue la estructura organizacional de la Iglesia Adventista: Pais > Union > Campo Local > Distrito > Iglesia. Esta cadena no es solo un catalogo de ubicaciones; es la estructura de autoridad institucional que determina jurisdiccion, supervision y alcance administrativo. Un coordinador de campo local, por ejemplo, tiene visibilidad sobre todos los clubs dentro de su campo local.

Los catalogos de referencia incluyen tipos de club (Aventureros, Conquistadores, Guias Mayores), tipos de actividad, tipos de relacion (para contactos de emergencia y representantes legales), alergias, enfermedades, medicamentos, anos eclesiasticos e ideales de club. Estos catalogos alimentan formularios en la app y el admin, estandarizando la informacion capturada entre todos los clubes.

Los anos eclesiasticos son un catalogo particularmente critico: definen los periodos operativos del club y son referenciados por enrollments, asignaciones de roles y progreso formativo. Desde el cierre automatico del año (sacdia-backend #733 y sacdia-admin #349) ya no son un dato libre: cada año debe encajar con el anterior y con el siguiente, y su cierre depende de sus fechas (ver «Año eclesiástico: validación y cierre»).

## Que existe (verificado contra codigo)

### Backend — CatalogsModule (lectura publica)
- **Controller**: `src/catalogs/catalogs.controller.ts`
- **16 endpoints publicos** (`@Public` + JWT opcional). Sin token o sin rol territorial el directorio geográfico es completo (registro / post-registro). Con JWT territorial (`director-lf` / `director-union` / `director-dia` y asistentes) países, uniones, campos, distritos e iglesias se recortan al **país** del actor. El resto de catálogos (tipos, salud, roles) no se recorta:
  - `GET /api/v1/catalogs/club-types` — Tipos de club
  - `GET /api/v1/catalogs/activity-types` — Tipos de actividad
  - `GET /api/v1/catalogs/relationship-types` — Tipos de relacion
  - `GET /api/v1/catalogs/countries` — Paises
  - `GET /api/v1/catalogs/divisions` — Divisiones
  - `GET /api/v1/catalogs/unions` — Uniones
  - `GET /api/v1/catalogs/local-fields` — Campos locales
  - `GET /api/v1/catalogs/districts` — Distritos
  - `GET /api/v1/catalogs/churches` — Iglesias
  - `GET /api/v1/catalogs/roles` — Roles disponibles
  - `GET /api/v1/catalogs/ecclesiastical-years` — Anos eclesiasticos
  - `GET /api/v1/catalogs/ecclesiastical-years/current` — Ano eclesiastico actual
  - `GET /api/v1/catalogs/club-ideals` — Ideales de club
  - `GET /api/v1/catalogs/allergies` — Catalogo de alergias
  - `GET /api/v1/catalogs/diseases` — Catalogo de enfermedades
  - `GET /api/v1/catalogs/medicines` — Catalogo de medicamentos

### Backend — AdminModule (CRUD admin)
- **Controllers**:
  - `src/admin/admin-reference.controller.ts` — AdminReferenceController
  - `src/admin/admin-geography.controller.ts` — AdminGeographyController
- **Guards**: JwtAuthGuard, GlobalRoles (super_admin, admin)
- **20 endpoints de referencia**:
  - Relationship types: CRUD (4 endpoints)
  - Allergies: CRUD (4 endpoints)
  - Diseases: CRUD (4 endpoints)
  - Medicines: CRUD (4 endpoints, SIN documentacion API)
  - Ecclesiastical years: CRUD (4 endpoints)
- **Resumen**: `GET /api/v1/admin/catalogs/summary` (`catalogs:read`) devuelve `data.items: [{ catalog, active, inactive }]`, un elemento por catálogo del panel (24 slugs). Alimenta los conteos del riel.
- **20 endpoints de geografia**:
  - Countries: CRUD (4 endpoints)
  - Unions: CRUD (4 endpoints)
  - Local fields: CRUD (4 endpoints)
  - Districts: CRUD (4 endpoints)
  - Churches: CRUD (4 endpoints)
- **Ideales y tipos de club**: listar, crear y editar; crear y desactivar quedan solo para `super-admin`.

### Admin Panel
- **Páginas de catálogo** bajo `/dashboard/catalogs/*`.
- El editor CRUD de catálogos (geografía, referencia, Phase E, honores, tipos de evento camporee) está restringido a roles globales `admin` / `assistant-admin` / `super-admin`, alineado con `@GlobalRoles('admin', 'super-admin')` del backend.
- `catalogs:read` no abre esas pantallas: es un permiso de referencia compartido por roles de campo y de club (dropdowns y catálogos públicos).
- El sidebar y la paleta de comandos ocultan los editores si el usuario no tiene esos roles. Una URL directa no llama al API admin: el layout muestra un estado de sin permiso.
- Excepción: `/dashboard/catalogs/certifications` no usa GlobalRoles de admin; se filtra por `certifications:configure` / `certifications:publish` y `director-lf` sí puede administrarlo.
- Geografia CRUD: divisions, countries y «Uniones a iglesias» (uniones, campos locales, distritos e iglesias en una sola pantalla)
- Referencia CRUD: allergies, diseases, medicines, relationship-types, ecclesiastical-years, club-types, club-ideals, activity-types
- Phase E: classes, class-modules, class-sections, finance-categories, inventory-categories
- Honor categories, honors y master-honors: CRUD admin; camporee-event-types

### Catálogos V2 (sacdia-backend #759, sacdia-admin #371)

**Navegación.** Riel lateral agrupado (Territorio, Clubes, Especialidades, Salud, Operación) con el conteo de filas activas por catálogo, tomado de `GET /admin/catalogs/summary`; si el resumen falla, el riel se muestra sin números. `/dashboard/catalogs` no tiene contenido propio: redirige a `/dashboard/catalogs/territory` si el usuario puede abrirlo, o al primer catálogo visible.

**Uniones a iglesias** (`/dashboard/catalogs/territory`). Columnas por nivel (uniones, campos locales, distritos, iglesias): cuatro cuando hay ancho, dos (el nivel elegido y sus hijos) en pantallas medianas. La selección vive en la URL: `?u=&lf=&d=&c=`. La fila elegida muestra una barra con Editar y, para `super-admin`, Desactivar… / Reactivar. Cada columna tiene `+` para crear con el padre ya puesto; los inactivos van al pie de su columna. En teléfono se muestra un nivel por pantalla, con regreso. Las rutas viejas `unions`, `local-fields`, `districts` y `churches` redirigen a esta pantalla y convierten `unionId`, `localFieldId` y `districtId` en la selección.

**Los demás catálogos.** Pestañas Activos / Inactivos con su número, búsqueda, tabla (lista de dos líneas en teléfono) y menú de fila: Editar, Ver hijos cuando el catálogo tiene uno (clases → módulos → secciones, categorías → especialidades, países y divisiones → territorio) y, para `super-admin`, Desactivar… / Reactivar. Si la fila está en uso, el diálogo de desactivar queda bloqueado y muestra cuántos dependientes activos tiene. Reactivar se hace desde Inactivos. Los formularios ya no tienen casilla «Activo»: el estado solo cambia desde el menú. Las traducciones se editan en una rejilla (en, pt-BR y fr a la vez, una fila por idioma). Países, uniones, campos locales, distritos, tipos de club e ideales de club no tenían traducciones en el panel y ahora las tienen.

**Quién hace qué.**

| Acción | admin / assistant-admin | super-admin |
|---|---|---|
| Ver y buscar | Sí | Sí |
| Crear y editar | Sí | Sí |
| Desactivar y reactivar | No | Sí |
| Crear tipos de club, ideales de club y años eclesiásticos | No | Sí |

**Reglas del servidor.**
- Cambiar `active` por `PATCH` exige el permiso de `DELETE` del recurso (p. ej. `catalogs:delete`, `unions:delete`, `honors:delete`); en tipos de club, ideales de club y años eclesiásticos además el rol `super-admin`. Sin él, 403 `ADMIN_CATALOG_STATUS_FORBIDDEN`. Enviar el mismo valor que ya está guardado (el formulario de edición lo hace) se ignora sin error.
- Desactivar por `PATCH { active: false }` ejecuta la misma guarda de uso que `DELETE`. Con dependientes activos responde 409 con el código propio del recurso y `data: { id, count }`.
- Reactivar un hijo de territorio bajo un padre inactivo responde 409 `ADMIN_CATALOG_PARENT_INACTIVE` (`data: { id, parent, parentId }`, con `parent` = `unions` | `local_fields` | `districts`).
- Una iglesia con clubes activos no se desactiva: 409 `ADMIN_CHURCH_HAS_ACTIVE_CLUBS`. Tampoco cambia de distrito: 409 `ADMIN_CHURCH_MOVE_HAS_ACTIVE_CLUBS` (sacdia-backend #766).
- Los listados `GET /api/v1/admin/...` de catálogos con nombre aceptan `?search=`, sin distinguir acentos ni mayúsculas; `ecclesiastical-years` no (no tiene nombre) (sacdia-backend #766).
- Las categorías de finanzas, las de inventario y las maestrías nacen activas si no se envía `active` (sacdia-backend #766).
- Un tipo de evento de camporee en uso responde 409 `ADMIN_CAMPOREE_EVENT_TYPE_IN_USE` (antes `ADMIN_CAMPOREE_EVENT_TYPE_NOT_FOUND`).
- `POST /admin/districts` exige `local_fields:create` (antes `local_fields:update`).
- Los listados admin de uniones y de años eclesiásticos incluyen inactivos (con `active`); los listados públicos no cambian. Las listas de territorio traen conteos de hijos activos (`active_local_fields_count`, `active_districts_count`, `active_churches_count`, `active_clubs_count`).
- Crear, editar y desactivar medicamentos invalida su caché pública (antes no lo hacía).
- Alergias y medicamentos están pensados para México (migración `20261226140000_health_catalogs_mexico`, sacdia-backend #766): nombres genéricos en español, comprobados contra el Cuadro Básico, y alergias locales (penicilina, sulfas, metamizol, alacrán, fresno, encino). Lo que no aplica quedó inactivo, no borrado, y lo que alguien ya tenía registrado sigue activo.
- Cada uno de esos dos catálogos tiene una fila `is_other` («Otra» / «Otro») cuyo texto escribe la persona (`users_allergies.other_text`, `users_medicines.other_text`). Un índice único parcial impide una segunda. Desactivarla quita la opción en la app y el panel.

**Fuera de la regla.** Certificaciones conserva su editor propio (`certifications:configure` / `certifications:publish`) y queda fuera de la regla de `PATCH` (sí cuenta en el resumen); el editor completo de especialidades y maestrías (formularios con material y recursos) también se conserva, sin casilla «Activo».

### App Movil
- Consume catalogos compartidos via `CatalogsRemoteDataSourceImpl`:
  - club-types, activity-types, districts, churches, roles, ecclesiastical-years
  - relationship-types, allergies, diseases (desde post-registration)

### Base de datos
- **Geografia**: `countries`, `unions`, `local_fields`, `districts`, `churches`
- **Referencia**: `club_types`, `club_ideals`, `relationship_types`, `allergies`, `diseases`, `medicines`, `ecclesiastical_years`, `activity_types`
- **Clasificacion**: `honors_categories`, `inventory_categories`, `finances_categories`

### Año eclesiástico: validación y cierre

`AdminReferenceService` valida cada alta y cambio de año eclesiástico (`POST` y `PATCH /admin/ecclesiastical-years`):

- `assertEcclesiasticalYearShape`: `start_date` en el día 1 de un mes (`ADMIN_ECCLESIASTICAL_YEAR_MONTH_BOUNDS`), `end_date` en el último día de un mes y duración exacta de 12 meses (`ADMIN_ECCLESIASTICAL_YEAR_LENGTH`).
- `assertNoEcclesiasticalYearGap`: no puede quedar hueco ni solape con el año vecino (`ADMIN_ECCLESIASTICAL_YEAR_GAP`; el error trae el id del vecino).
- `assertEcclesiasticalYearDatesEditable`: si el cierre del año está `running` o `completed`, cambiar sus fechas responde 409 `ADMIN_ECCLESIASTICAL_YEAR_CLOSED_LOCKED`.
- Crear el año siguiente después de un cierre ya completado lo activa solo si cubre hoy (`activateIfClosingWaits`).

El año se cierra solo a las 00:00 del día siguiente a su `end_date` en `America/Mexico_City`; no hay cierre manual. Detalle en [cierre-anual.md](cierre-anual.md).

## Requisitos funcionales

1. Los catalogos de lectura siguen disponibles sin JWT para formularios de registro. Un JWT territorial recorta solo la geografía al país del actor (a su división para `director-dia` / `assistant-dia`); no abre CRUD admin.
2. La administracion CRUD de catalogos debe estar restringida a super_admin y admin; solo super_admin desactiva y reactiva filas
3. El panel admin no debe ofrecer entradas de UI (sidebar, paleta, URL que dispara el API) a editores de catalogo si el actor no tiene esos roles globales
4. La jerarquia geografica debe mantener integridad referencial (no eliminar un pais con uniones activas, ni una iglesia con clubes activos, ni reactivar un hijo bajo un padre inactivo)
5. Las operaciones de eliminacion deben ser soft delete (campo `active = false`), por `DELETE` o por `PATCH { active }` con la misma guarda
6. Los anos eclesiasticos deben tener fechas de inicio y fin (inicio el dia 1 de un mes, fin el ultimo dia de un mes, 12 meses, sin huecos con el vecino), y el sistema debe poder resolver el ano actual
7. Los catalogos de salud (alergias, enfermedades, medicamentos) deben estar disponibles tanto en lectura publica como en CRUD admin
8. Los tipos de club los crea y desactiva solo super_admin; admin los edita
9. Los ideales de club los crea y desactiva solo super_admin; admin los edita

## Decisiones de diseno

- **Separacion publica/admin**: Dos controllers diferentes para la misma data; el publico sin guards, el admin con GlobalRoles
- **Soft delete estandar**: Todos los catalogos admin usan soft delete para preservar integridad referencial
- **Jerarquia con filtros cascada**: Los endpoints de geografia soportan filtros por parent (ej: uniones por pais, campos por union)
- **Ano eclesiastico como eje temporal**: Todas las operaciones anuales (enrollments, roles de club, progreso) referencian el ano eclesiastico, no el ano calendario
- **CatalogCrudPage en admin**: Patron generico reutilizable para las paginas CRUD de catalogos (pestañas Activos/Inactivos, menu de fila, dialogos de estado); territorio tiene su propia pantalla de columnas
- **Gating de UI alineado a GlobalRoles**: `catalogs:read` no autoriza el editor admin; el frontend combina permiso + rol `admin`/`super-admin` para nav y layout

## Gaps y pendientes

- **Sin versionado de catalogos**: Los cambios en catalogos no tienen historial; un rename de alergia se pierde
- **Sin importacion masiva**: No hay endpoint para carga masiva de datos geograficos o de referencia

## Prioridad y siguiente accion

- **Prioridad**: Baja — catalogos funcionales; `/admin/honor-categories`, `/admin/club-ideals` y `/admin/medicines` existen y estan en ENDPOINTS-LIVE-REFERENCE
- **Siguiente accion**: evaluar historial de cambios e importacion masiva de catalogos (gaps abiertos arriba).
