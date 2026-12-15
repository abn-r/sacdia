# Feature: Recursos

**Estado**: IMPLEMENTADO
**Fecha**: 2026-03-26
**Actualizado**: 2026-12-15 (Recursos V2 «Lista y hoja»: ancla, Eliminados, categorías globales; en `development` con sacdia-backend #739, sacdia-admin #354, sacdia-app #334)
**Anterior**: 2026-11-19 (sección «App móvil» y limitaciones conocidas)
**Módulo backend**: `ResourcesModule` (`src/resources/`)

---

## Descripción

El módulo de Recursos permite gestionar y distribuir materiales digitales (documentos, audios, imágenes, enlaces de video y texto) a los usuarios de la plataforma, con control de visibilidad basado en scope organizacional (DIA, unión, campo local).

El módulo incluye:
- CRUD de categorías (`resource_categories`): una sola lista global; la editan `super-admin`, `admin` y `assistant-admin`.
- CRUD de recursos con subida de archivos a Cloudflare R2 (`resources`).
- Endpoints orientados a la app móvil con visibilidad filtrada por el scope del usuario.
- Permisos RBAC independientes para recursos y categorías.

---

## Endpoints

### Admin CRUD — Recursos (`resources.controller.ts`)

| Method | Path | Permiso | Descripción |
|--------|------|---------|-------------|
| POST | `/api/v1/resources` | `resources:create` | Crear recurso con archivo adjunto (multipart/form-data, max 50 MB) |
| POST | `/api/v1/resources/upload-url` · `/api/v1/resources/from-uploaded` | `resources:create` | Flujo prefirmado (mismas reglas de ancla que el POST normal) |
| GET | `/api/v1/resources` | `resources:read` | Listar recursos con paginación y filtros (`sort`, `no_club_type`); cada fila trae `can_edit`, `can_delete`, `scope_name`, `uploaded_by_user` |
| GET | `/api/v1/resources/summary` | `resources:read` | `published`, `published_by_my_territory`, `new_30d`, `by_type` y `deleted` (`null` sin `resources:delete`) |
| GET | `/api/v1/resources/trash` | `resources:delete` | «Eliminados» al nivel del ancla o por debajo; añade `deleted_at`, `deleted_by_user`, `can_restore` |
| GET | `/api/v1/resources/publish-targets` | `resources:create` | Dónde puede publicar quien llama (reemplaza escribir el ID de división) |
| GET | `/api/v1/resources/:id` | `resources:read` | Obtener recurso por UUID con URL firmada |
| GET | `/api/v1/resources/:id/overview` | `resources:read` | Hoja del panel: recurso, URL firmada, alcance (`reach`) y «Cómo lo ve un miembro» (`member_view`) |
| GET | `/api/v1/resources/:id/signed-url` | `resources:read` | Generar URL firmada fresca (TTL 1 hora) |
| PATCH | `/api/v1/resources/:id` | `resources:update` | Actualizar metadatos; `resource_category_id` y `club_type_id` aceptan `null` para quitarlos; `active`, `scope_level`, `scope_id` y `resource_type` ya no se aceptan (400); sobre uno eliminado responde 404 |
| DELETE | `/api/v1/resources/:id` | `resources:delete` | Mueve a «Eliminados» (soft delete: `active=false`, `deleted_at`, `deleted_by`); archivo en R2 no se elimina; ya eliminado → 404 `RESOURCE_NOT_FOUND` |
| POST | `/api/v1/resources/:id/restore` | `resources:delete` | Restaura (`active=true`, limpia `deleted_at`/`deleted_by`); no eliminado → 409 `RESOURCE_NOT_DELETED` |

### App — Recursos visibles (`resources-app.controller.ts`)

| Method | Path | Auth | Descripción |
|--------|------|------|-------------|
| GET | `/api/v1/resources/me` | JWT | Recursos visibles según scope y tipo de club del usuario |
| GET | `/api/v1/resources/me/:id` | JWT | Recurso individual visible con URL firmada |
| GET | `/api/v1/resources/me/:id/signed-url` | JWT | URL firmada fresca para descarga |

> Los endpoints `/me` no requieren permiso RBAC explícito; solo autenticación JWT. La visibilidad se resuelve dinámicamente desde el contexto del usuario (union_id, local_field_id).

### Admin CRUD — Categorías (`resource-categories.controller.ts`)

| Method | Path | Permiso | Descripción |
|--------|------|---------|-------------|
| POST | `/api/v1/resource-categories` | `resource_categories:create` | Crear categoría |
| GET | `/api/v1/resource-categories` | `resource_categories:read` | Listar categorías activas; `includeInactive` y `with_counts` (añade `resource_count` de recursos activos, sin caché) en `ResourceCategoryQueryDto` |
| GET | `/api/v1/resource-categories/:id` | `resource_categories:read` | Obtener categoría por ID |
| PATCH | `/api/v1/resource-categories/:id` | `resource_categories:update` | Actualizar categoría |
| DELETE | `/api/v1/resource-categories/:id` | `resource_categories:delete` | Borrado definitivo (falla con 400 `RESOURCE_CATEGORY_IN_USE` si tiene recursos activos; los eliminados quedan «Sin categoría» por `onDelete: SetNull`). «Desactivar» es `PATCH { active: false }` |

**Total: 21 endpoints** (13 admin recursos + 3 app + 5 categorías)

### Categorías: una lista global (decisión S3)

Las categorías son las mismas para todos los territorios. Solo `super-admin`, `admin` y `assistant-admin` las crean y editan (o desactivan); borran `super-admin` y `admin` (`assistant-admin` nunca borra). Los seis roles territoriales (`director-lf`, `assistant-lf`, `director-union`, `assistant-union`, `director-dia`, `assistant-dia`) conservan solo `resource_categories:read`: las usan al subir. Migración de datos `20261215120000_resource_categories_system_only` y el mismo cambio en `prisma/seeds/role-permissions.seed.sql`; las claves de permiso no cambian, así que no hay que subir las variables de contrato entre repos. El borrado es definitivo cuando no hay recursos activos y libera el nombre único.

---

## Tipos de Recurso

| Tipo | Descripción | Archivo requerido |
|------|-------------|-------------------|
| `document` | PDF, Word u otro documento | Si |
| `audio` | Archivo de audio (MP3, WAV, etc.) | Si |
| `image` | Imagen (JPG, PNG, etc.) | Si |
| `video_link` | Enlace externo a video (YouTube, Vimeo, etc.) | No (usa `external_url`) |
| `text` | Contenido de texto plano | No (usa `content`) |

---

## Scoping y Visibilidad

El campo `scope_level` controla quién puede ver el recurso:

| scope_level | Visible para | scope_id apunta a |
|-------------|-------------|-------------------|
| `system` | Todos los usuarios autenticados (DIA) | NULL |
| `division` | Usuarios de la división y de todo lo que hay bajo ella | `division_id` |
| `union` | Usuarios de la unión y campos locales bajo ella | `union_id` |
| `local_field` | Usuarios del campo local específico | `local_field_id` |

La visibilidad es **cascading**: un recurso de scope `union` lo ven todos los campos locales de esa unión.

### Regla del ancla (V2)

El **ancla** de quien llama es su nivel territorial (`ActorScope.territorialTier()` vía `resolveActorTerritoryScope`): `super-admin` = `all`; `admin`, `assistant-admin` y los roles de división, unión o campo local = ese nodo; coordinadores = `open`; cuenta sin territorio = `unconfigured`.

- **Crear, editar, eliminar y restaurar** solo donde el alcance del recurso coincide exactamente con el ancla (`super-admin`: en cualquier nivel, incluido `system`). Un administrador anclado a una unión publica en esa unión. `open` y `unconfigured` no gestionan (403; `unconfigured` con `ADMIN_USER_SCOPE_MISSING`). Se conservan los códigos `RESOURCE_SCOPE_ACCESS_DENIED_SYSTEM|DIVISION|UNION|LOCAL_FIELD` y `RESOURCE_SCOPE_LEVEL_INVALID`. `assistant-admin` nunca elimina ni restaura (no tiene `resources:delete`); los coordinadores solo leen.
- **Ver** (panel, `division|union|local_field`): `system`, cada ancestro, el ancla y cada descendiente, **sin** filtro de tipo de club (antes el panel lo aplicaba). `all` ve todo. `open` mantiene la regla anterior. `unconfigured` responde 403 `ADMIN_USER_SCOPE_MISSING`.
- **«Eliminados»** lista lo eliminado en el ancla o por debajo; las filas por debajo del ancla son de solo lectura (`can_restore=false`: «Lo publicó {nivel} {territorio}: lo restaura quien administra ese territorio.»). Quien puede eliminar puede restaurar.
- Los predicados sobre asignaciones de club del «Lo ven {clubs} clubes · {people} personas» viven en `src/common/authorization/resource-reach-scope.ts`.

El campo `club_type_id` restringe el recurso a un tipo de club específico. Cuando es `NULL`, el recurso aplica a todos los tipos de club.
En la app, ese filtro se compara contra el tipo de club de la asignación activa del usuario (`authorization.effective.scope.club.section.club_type_id`); si el usuario no tiene asignación activa, solo ve recursos sin restricción de tipo de club.

---

## Permisos RBAC

8 permisos registrados en el sistema (V2 no agrega claves):

| Permiso | Descripción |
|---------|-------------|
| `resources:create` | Crear recursos |
| `resources:read` | Ver recursos (admin) |
| `resources:update` | Actualizar metadatos de recursos |
| `resources:delete` | Eliminar y restaurar recursos (soft delete); ver «Eliminados» |
| `resource_categories:create` | Crear categorías (`super-admin`, `admin`, `assistant-admin`) |
| `resource_categories:read` | Ver categorías (también los seis roles territoriales y coordinadores) |
| `resource_categories:update` | Actualizar y desactivar categorías (`super-admin`, `admin`, `assistant-admin`) |
| `resource_categories:delete` | Eliminar categorías, definitivo (`super-admin`, `admin`; concesión explícita al `admin` en el seed) |

---

## Storage

- **Bucket**: `RESOURCES_FILES` en Cloudflare R2.
- **Subida admin**: el admin envía archivos como `multipart/form-data` a `POST /api/v1/resources`; el backend valida permisos/scope y sube el objeto a R2. El navegador no debe hacer PUT directo a R2 para crear recursos.
- **URLs firmadas**: TTL de 1 hora. Se generan on-demand en `GET /resources/:id` y en el endpoint `/signed-url`.
- **App móvil**: ver «App móvil» más abajo.
- **Soft delete**: el archivo en R2 **no se elimina** al eliminar un recurso. Se mantiene para auditoría y restauración desde «Eliminados». Desde V2 `resources` guarda `deleted_at` y `deleted_by`.
- **Limite de archivo**: 50 MB por upload.
- **Formatos aceptados** (el panel ofrece exactamente los del backend, `ALLOWED_RESOURCE_MIME_TYPES`): documentos `.pdf`, `.doc`, `.docx`, `.xls`, `.xlsx`; audio `.mp3`, `.wav`, `.ogg`; imágenes `.jpg`, `.jpeg`, `.png`, `.webp`.

---

## Decisiones de Diseño

### 1. Categorías configurables (no enum)
Las categorías se gestionan como tabla (`resource_categories`) en lugar de un enum fijo. Esto permite que administradores del sistema agreguen categorías nuevas sin deployar código. Son una lista global (S3): los roles territoriales solo las usan.

### 2. Visibilidad en cascada con scope_level
En lugar de una tabla de permisos por recurso, se usa un campo `scope_level` + `scope_id`. El servicio resuelve la visibilidad consultando el contexto del usuario (su `union_id`, `local_field_id`) y filtrando recursivamente. Esto simplifica las consultas y es suficiente para la jerarquía actual (DIA > Unión > Campo Local).

### 3. URLs firmadas con TTL corto
Los archivos en R2 no son públicos. Se generan URLs pre-firmadas con 1 hora de vigencia para cada acceso. Esto evita distribución no autorizada de materiales.

La creación de recursos con archivo es API-first: el cliente admin no solicita URLs prefirmadas de subida ni hace PUT directo a R2. Esto centraliza autorización, validación de alcance, límites de archivo y persistencia en el backend.

### 4. video_link como tipo nativo
En lugar de obligar a subir un archivo, el tipo `video_link` acepta una URL externa (`external_url`). Esto permite referenciar contenido en YouTube, Vimeo u otras plataformas sin duplicar el archivo.

### 5. Controladores separados admin vs app
`ResourcesController` (admin) requiere permisos RBAC explícitos. `ResourcesAppController` (app) solo requiere JWT y resuelve visibilidad por contexto. Se registra primero el controlador app para que `/resources/me` no sea capturado por el param `:id` del controlador admin.

---

## Tablas de Base de Datos

- `resource_categories` — Catálogo de categorías
- `resources` — Recursos con metadatos y referencia al archivo en R2

Ver definición completa en `docs/database/SCHEMA-REFERENCE.md` — Módulo: Resources.

---

## Panel (Recursos V2 «Lista y hoja»)

Código en `sacdia-admin`: `dashboard/resources` y `components/resources/`. Una lista y hojas laterales; mutaciones desde el cliente (multipart).

- **Lista** (`/dashboard/resources`): línea de contexto por nivel, hallazgo («{n} recursos publicados · {m} publicados por {ancla} · {k} nuevos en 30 días»), segmentado «Publicados» / «Eliminados» (`?view=deleted`, solo con `resources:delete`), búsqueda «Buscar por título» (envía solo `search`), chips de tipo con conteos, filtros Categoría, Alcance, «Tipo de club» (incluye «Todos los clubes», `no_club_type`) y «Orden» (Más recientes · Nombre A–Z · Más pesados). La hoja de un recurso vive en `?resource=<id>`.
- **Hoja del recurso**: vista previa; acciones Descargar / Abrir enlace / Copiar texto; «Reemplazar archivo» (mismo tipo); «Datos» editables en sitio (el tipo y el alcance no se cambian); «Alcance» con «Lo ven {clubs} clubes · {people} personas»; «Cómo lo ve un miembro» (cuántos otros recursos ve un miembro de ese nodo y muestra de hasta 5); «Registro» (quién subió, fecha, última modificación); para uno eliminado, «Lo eliminó {nombre} el {fecha}» (sin autor: «Eliminado · {fecha}»). Pie: Guardar cambios / Restaurar / Eliminar (AlertDialog «Puedes restaurarlo desde Eliminados»). Si no puede cambiarlo, la hoja dice por qué.
- **«Subir recurso»**: una hoja (`/dashboard/resources/new`, ruta interceptada); nivel y territorio salen de `publish-targets` (ya no se escribe un ID).
- **Categorías**: hoja «Categorías de recursos» (`?sheet=categories`; `/dashboard/resources/categories` redirige ahí) con alta, edición, Desactivar/Activar y Eliminar; con recursos activos no se puede eliminar y desactivar pide confirmación (siguen publicados y se ven en la app sin categoría). Los roles territoriales ven la lista en solo lectura.
- **Screen catalog**: `resources-list` gana la capacidad `restore` (`resources:delete`); `resources-categories` apunta a `/dashboard/resources`.

## App móvil

**Verificado contra código**: 2026-11-19 (`development`; rediseño en sacdia-app #264, ajustes en #267 y #269). Código en `lib/features/resources/`. Ruta `/home/resources` (`RouteNames.homeResources`); no hay pantalla de detalle propia: el detalle es una hoja.

**Biblioteca (`ResourcesView`)**
- Consume `GET /resources/me` con páginas de 20 (carga la siguiente al acercarse al final) y los filtros `resource_type`, `resource_category_id` y `search`. La búsqueda se envía con 350 ms de espera.
- Cuadrícula de 2 columnas. Cada tarjeta muestra el título (nunca el nombre del archivo) y una etiqueta de tipo con icono y texto sobre una píldora translúcida con desenfoque. Las imágenes y los videos de YouTube muestran su vista previa; el resto, un icono del tipo; el texto muestra su inicio.
- Fila de tipos (`ResourceFilterBar`) y, debajo, una fila de categorías (`ResourceCategoryBar`, `resource_category_bar.dart`) con chips discretos que se combinan con el tipo y la búsqueda; tocar la categoría activa la desmarca.
- **Las categorías se derivan de los recursos cargados** (`resourceCategoryOptionsProvider`, #267): `resourceFacetProvider` pide una sola página de hasta 100 recursos (el tope del backend) y toma de ahí el `resource_category_id` y el nombre de categoría de cada uno. `GET /resource-categories` solo se usa como enriquecimiento opcional: si responde, sus categorías van primero y en el orden del servidor; si falla, se ignora. Motivo: esa ruta pide `resource_categories:read` y un director recibía 403, con lo que la barra desaparecía.
- Los conteos por categoría solo se muestran cuando todos los resultados cupieron en esa página de 100 (`ResourceFacet.isComplete`); si hay más, los chips salen sin número. Las categorías se descubren únicamente entre los primeros 100 recursos de la biblioteca sin filtros.
- Estados: esqueleto con forma de cuadrícula; sin resultados, con el texto de la búsqueda o filtro y la opción «Ver en todos los tipos» cuando hay coincidencias en otros tipos; club sin recursos, con acción de actualizar; error con reintento; *pull-to-refresh*.

**Hoja de detalle (`ResourceDetailSheet`)** (V2: el alcance `division` muestra la etiqueta «División» con la clave `resources.scope.division`, en es, en, fr y pt-BR; sacdia-app #334): portada y título; una línea «TIPO · tamaño · fecha»; grupo etiqueta-valor con categoría, para qué club (con logo) y quién lo publicó (las filas sin dato se omiten); y un pie fijo con una acción principal y, al lado, «Descargar» y «Compartir».

| Tipo | Acción principal | Secundarias |
|---|---|---|
| `audio` | reproductor embebido (el botón grande de reproducir es la acción) | Descargar, Compartir |
| `image` | «Ver imagen» (visor a pantalla completa con zoom) | Descargar, Compartir |
| `document` PDF | «Abrir PDF» (visor interno) | Descargar, Compartir |
| `document` no PDF | «Descargar» | Compartir |
| `video_link` | «Abrir en YouTube» (o «Abrir enlace» si no es YouTube), con aviso de que sale de la app | ninguna |
| `text` | muestra el contenido en la hoja | ninguna |

**Reproductor de audio (`ResourceAudioPlayer`)**: control deslizante que se puede arrastrar (con semántica de *slider*), tiempo transcurrido y restante, botones de retroceder y adelantar 15 s (`skip = 15 s`) y reproducir/pausar grande. Buscar posición solo se habilita después de que el audio empezó y se conoce su duración. Al llegar al final, reproducir de nuevo vuelve al inicio. La búsqueda usa `seekTo` del puente nativo (`MethodChannel('sacdia/audio_player')`, `lib/core/media/sac_audio_player_controller.dart`), implementado en `ios/Runner/AppDelegate.swift` y `android/app/src/main/kotlin/com/sacdia/app/MainActivity.kt`. Verificado el 2026-11-19 en el simulador de iOS y en un emulador de Android 16: ±15 s y arrastre.

**Textos**: las cadenas `resources.*` están traducidas en es, en, fr y pt-BR (#269).

## Limitaciones conocidas

- **Imágenes sin miniatura**: las tarjetas de imagen cargan el archivo original completo mediante una URL firmada de R2 (`GET /resources/me/:id/signed-url`); el backend no genera miniaturas y `thumbnail_url` llega `null`. Una imagen de 2.5 MB tarda unos segundos en aparecer la primera vez. Es una limitación, no un fallo.
- **Primera carga lenta en Android**: en un emulador de Android 16 recién creado, la tarjeta de una imagen de 2.5 MB siguió mostrando el ícono unos segundos mientras descargaba el original. Al repetir la prueba el 2026-11-19 la imagen cargó bien; es la misma limitación de no tener miniaturas, no un fallo de Android.
- **Nombre de archivo con codificación rota**: se observó el 2026-11-19 un recurso cuyo `file_name` quedó guardado como `niÃ±a-levantate.png` en lugar de `niña-levantate.png`. El backend ya recupera el UTF-8 que multer decodifica como latin1 (`decodeMultipartFileName`, `src/common/utils/multipart-file-name.ts`, aplicado en `resources.service.ts`; commit `78656b95`, 2026-10-15), y ese commit no incluye migración de datos. El registro observado se subió el 2026-05-28, antes de esa corrección, así que es un dato heredado: los recursos subidos antes del 2026-10-15 con acentos o «ñ» en el nombre pueden seguir así hasta que se corrijan los datos. La app muestra el título, no `file_name`, así que el síntoma se ve en el nombre del archivo descargado o compartido y en datos de admin.
- **Categorías de la biblioteca**: ver arriba; solo salen de los primeros 100 recursos cuando `/resource-categories` no está disponible para el rol.
- Sin portadas por clase (la entidad `Resource` no trae datos de clase) ni «Avisarme cuando haya» (no hay backend).

## Implementación por Capa

| Capa | Estado | Detalle |
|------|--------|---------|
| Backend (NestJS) | IMPLEMENTADO | `ResourcesModule`, `ResourceCategoriesController`, `ResourcesController`, `ResourcesAppController`; `src/resources/resource-access.ts` (regla del ancla) |
| Admin (Next.js) | IMPLEMENTADO | Lista + hojas (recurso, subir, categorías), «Eliminados» (V2, sacdia-admin #354) |
| App (Flutter) | IMPLEMENTADO | `lib/features/resources/` (datos, dominio y presentación con Riverpod); rediseño de 2026-11 descrito en «App móvil» |
