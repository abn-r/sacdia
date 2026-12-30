# Honores (Especialidades)

**Estado**: IMPLEMENTADO — workflow de validacion backend por modo, paquete de revision admin y maestrías configurables en rollout cross-repo. Desde 2026-10-12: instructor opcional, fecha de finalización (`completed_at`), propuesta de instructor sobre especialidades aprobadas y cierre de la reescritura de especialidades `APPROVED`/`PENDING_REVIEW` (backend #471, #472, #479 y #480; panel #227 y #229; app #169 y #170).

## Descripcion de dominio

Los honores (especialidades) son unidades formativas independientes que los miembros de clubes de Aventureros, Conquistadores y Guias Mayores pueden cursar para profundizar en areas de conocimiento especificas. Cada honor pertenece a una categoria tematica y puede estar asociado a un tipo de club.

El catalogo de especialidades sigue siendo unico: Aventureros, Conquistadores y Guias Mayores no tienen tablas separadas de honores. La disponibilidad por tipo de club se modela con `honor_club_types`, mientras que la relacion curricular con una clase especifica se modela con `class_honors`.

El ciclo funcional es:

1. Catalogo publico de consulta.
2. Inscripcion del usuario en un honor con modo inicial `UNDECIDED`.
3. Eleccion de modo de finalizacion: dentro de la app (`IN_APP`) o fuera de la app (`EXTERNAL`).
4. Si el modo es `IN_APP`, avance por requisitos, respuestas y evidencia puntual por requisito cuando aplique.
5. Si el modo es `EXTERNAL`, descarga del formato/material, carga del formato completado como `document` y carga de evidencias generales.
6. Envio a revision institucional segun reglas del modo elegido.
7. Aprobacion o rechazo por revisor autorizado.
8. Correccion y reenvio cuando corresponde.

## Fuente de verdad de estado

La fuente de verdad runtime para honores de usuario es `users_honors.validation_status`:

| Estado | Significado |
|---|---|
| `IN_PROGRESS` | Honor inscrito/en avance. Editable por el usuario. |
| `PENDING_REVIEW` | Enviado a revision institucional. No debe tratarse como editable libremente. |
| `APPROVED` | Honor aprobado institucionalmente. |
| `REJECTED` | Honor rechazado; el usuario puede corregir y reenviar si hay cambios nuevos. |

`users_honors.validate` se mantiene solo por compatibilidad con codigo legado. No debe usarse como fuente primaria de decision.

## Catalogo unificado y aplicabilidad

La fuente de verdad del catalogo es `honors`. El campo `honors.code` es el identificador estable para imports y sincronizaciones; el nombre visible ya no debe usarse como identidad global porque puede repetirse entre programas o niveles.

La elegibilidad/visibilidad por tipo de club vive en `honor_club_types`:

```text
honor_id + club_type_id + active
```

Por eso `clubTypeId` en el catalogo publico filtra por aplicabilidad activa, no por el campo legacy `honors.club_type_id`.

`honors.club_type_id` se conserva temporalmente por compatibilidad con pantallas y procesos legacy durante el rollout. No debe usarse como fuente nueva de elegibilidad.

La relacion entre una especialidad y una clase vive en `class_honors`:

```text
class_id + honor_id + relation_type + module_id? + active
```

Esto permite que una especialidad de Aventureros sea especifica de una clase sin mezclar niveles de clase con categorias tematicas. Las especialidades multinivel pueden existir sin enlace a una clase concreta. `module_id` ancla la especialidad a un módulo de la misma clase (`ON DELETE SET NULL`); las filas existentes quedan con `module_id` null (nivel de clase).

**Runtime activo:** `GET /api/v1/classes/:classId/honors` (Optional JWT; con usuario incluye `user_status` desde `users_honors.validation_status`; también `module_id`, `module_name`, `material_url`) y CRUD admin `GET/POST/PATCH/DELETE /api/v1/admin/classes/:classId/honors`. `PATCH` asigna o limpia el módulo (`module_id: null`). Los módulos de `GET /classes/:classId` y `GET /classes/:classId/modules` embeben `honors[]` (sin `user_status`). En esta fase las relaciones son informativas: no bloquean progreso de módulo ni investidura, incluso `REQUIRED`. La app muestra todas las especialidades de la clase en el carrusel de sugerencias (con o sin módulo) y las repite en el módulo anclado; abre el PDF público (`honors.material_url`) e inscribe por el flujo existente `POST /users/:userId/honors`.

## Modo de finalizacion

La fuente de verdad runtime para el camino de trabajo de una especialidad inscrita es `users_honors.completion_mode`:

| Modo | Significado |
|---|---|
| `UNDECIDED` | Honor inscrito sin camino elegido. No puede enviarse a revision. |
| `IN_APP` | El miembro completa requisitos, respuestas y evidencias puntuales dentro de la app. |
| `EXTERNAL` | El miembro completa el formato fuera de la app, lo sube como documento y adjunta evidencias generales. |

Nuevas inscripciones y reactivaciones arrancan en `UNDECIDED`. El modo puede seleccionarse desde `PATCH /api/v1/users/:userId/honors/:honorId` con `completionMode` mientras el honor sea mutable. La app debe pedir confirmacion antes de persistir la seleccion, actualizar todas las vistas del flujo con el modo confirmado y no volver a pedir camino al navegar entre detalle, requisitos o evidencias. Si el miembro cambia de camino despues, debe hacerlo mediante una accion explicita de cambio de modo. El backend es la fuente canonica: la app guia la UX, pero la elegibilidad final se decide en backend.

Los estados `PENDING_REVIEW` y `APPROVED` bloquean cambios libres de modo y de archivos. Un honor rechazado puede corregirse y reenviarse si hay cambios posteriores al rechazo.

### Mutabilidad (SEC-1 y SEC-2, 2026-10-12)

`HONOR_MUTATION_BLOCKED_STATUSES` = `PENDING_REVIEW` y `APPROVED`. Todas estas operaciones responden 400 `VALIDATION_HONOR_INVALID_STATUS` sobre una fila en esos estados y no escriben nada:

- `PATCH /users/:userId/honors/:honorId` y `POST .../:honorId/files`.
- `POST /users/:userId/honors` y `POST .../bulk` (SEC-1): antes reescribían los campos de la fila existente. En `bulk`, un ítem bloqueado falla todo el lote sin escrituras parciales.
- `DELETE /users/:userId/honors/:honorId` (SEC-2): abandonar.

`POST /users/:userId/honors/:honorId` (iniciar) sobre una fila **inactiva** `APPROVED` o `PENDING_REVIEW` (abandonada antes de SEC-2) solo restaura `active`: no resetea estado, validador, archivos ni fechas. Sobre otra fila inactiva reinicia en `IN_PROGRESS` y vacía también `instructor_*` y `completed_at`. La única escritura permitida sobre una especialidad aprobada es el instructor, por propuesta (abajo).

## Instructor y fecha de finalización

- **Fecha.** `users_honors.date` es la fecha de **inicio**; `users_honors.completed_at` (migración M5) es la de **finalización**, `yyyy-mm-dd` entre 1960-01-01 y hoy (`HONOR_DATE_TOO_OLD`, `HONOR_DATE_IN_FUTURE`). `PATCH`, `POST` y `bulk` aceptan `completedAt` (`null` la borra). **Al enviar a revisión es opcional por ahora**: `REQUIRE_HONOR_COMPLETED_AT_ON_SUBMIT` (`honor-validation-workflow.service.ts`) vale `false` porque las apps anteriores a S7 no la mandan. Si llega, se revalida el rango. Se activará cuando la app con selector de fecha sea la versión mínima; entonces faltar responderá 400 `VALIDATION_HONOR_COMPLETED_AT_REQUIRED`. La app actual la pide siempre antes de habilitar «Enviar a revisión».
- **Instructor opcional.** `instructorUserId` (usuario del mismo Campo Local que el dueño, activo, aprobado y mayor de edad) o `instructorName` (3 a 150 caracteres), como máximo uno; `null` lo borra. Se guarda con `PATCH` solo en `IN_PROGRESS` o `REJECTED`. Nunca bloquea el envío. El buscador es `GET /instructor-candidates?q=`. Errores: `HONOR_INSTRUCTOR_AMBIGUOUS`, `HONOR_INSTRUCTOR_INVALID`, `HONOR_INSTRUCTOR_SELF`.
- **Respuestas.** `GET /users/:userId/honors` trae `completed_at`, `instructor` (sin foto en el listado) e `instructor_proposal`. Las respuestas de una sola especialidad traen `instructor` con `photo_url`.
- **Carga por certificado.** Aprobar un ítem HONOR copia `completed_at` e instructor a `users_honors`; ver [carga-masiva-certificados.md](carga-masiva-certificados.md). El conteo de «especialidades enseñadas» de un instructor sale del índice parcial sobre `instructor_user_id` con `active` y `APPROVED`, y cubre ambos flujos.

### Propuesta de instructor sobre una especialidad aprobada (D11)

Una especialidad `APPROVED` y activa se congela, salvo el instructor: el miembro lo propone y el Campo Local decide.

| Paso | Endpoint | Regla |
|---|---|---|
| Proponer | `POST /users/:userId/honors/:honorId/instructor-proposal` (`user_honors:submit`, 10/min) | Solo el dueño (403 `HONOR_INSTRUCTOR_PROPOSAL_FORBIDDEN` para otro). Exactamente uno de `instructorUserId` o `instructorName`. 400 `HONOR_INSTRUCTOR_PROPOSAL_NOT_APPROVED` si la especialidad no está `APPROVED`/activa; 400 `HONOR_INSTRUCTOR_UNCHANGED` si ya es el instructor vigente. Crea `PENDING` (201); una pendiente anterior pasa a `WITHDRAWN`; dos solicitudes simultáneas: 409 `HONOR_INSTRUCTOR_PROPOSAL_NOT_PENDING` |
| Retirar | `DELETE .../instructor-proposal` | `PENDING` pasa a `WITHDRAWN`; 404 `HONOR_INSTRUCTOR_PROPOSAL_NOT_FOUND` si no hay |
| Cola | `GET /admin/honor-instructor-proposals?status=` | `PENDING` (defecto), `APPROVED`, `REJECTED`; la más antigua primero; sin correo ni foto |
| Aprobar | `POST /admin/honor-instructor-proposals/:proposalId/approve` | Revalida que la especialidad siga `APPROVED`/activa (409 `HONOR_INSTRUCTOR_PROPOSAL_NOT_APPROVED`) y que el instructor siga siendo elegible (400 `HONOR_INSTRUCTOR_INVALID`, la propuesta sigue `PENDING`). Escribe solo `instructor_*` y `modified_at`; `validated_by_id` y `validated_at` siguen diciendo quién aprobó la especialidad |
| Rechazar | `POST .../:proposalId/reject` con `reason` de 3 a 500 caracteres | No toca `users_honors`; el miembro ve el motivo hasta que haga otra propuesta |

Estados de la propuesta: `PENDING`, `APPROVED`, `REJECTED`, `WITHDRAWN` (tabla `honor_instructor_proposals`, migración M4). `instructor_proposal` en el listado del miembro solo muestra la última propuesta si está `PENDING` o `REJECTED`. Revisor y alcance: los mismos que la carga por certificado (Campo Local del dueño actual). Auditoría en `validation_logs`: `instructor_proposed`, `instructor_withdrawn`, `instructor_approved`, `instructor_rejected`.

Los honores aprobados legacy anteriores a `completion_mode` no deben seguir en `UNDECIDED` si tienen artefactos externos (`document`, `certificate`, `images` o `evidence_files`). Esos registros se backfillean como `EXTERNAL` para no mostrar un estado imposible en el historico.

## Notificaciones visibles

Las notificaciones generadas por validación y logros deben usar la nomenclatura visible **especialidad**:

- `validation:honor_submitted` muestra “Especialidad lista para revisar”. Quien la envió no recibe ese aviso aunque también revise la sección (`excludeUserId` en `sendToSectionRole`; sacdia-backend #766).
- `validation:honor_approved` muestra “¡Tu especialidad fue aprobada!”.
- `validation:honor_rejected` muestra “Tu especialidad necesita ajustes”.
- Los cuerpos nombran la especialidad (sacdia-backend #766): «{Nombre} completó la especialidad «X» y espera revisión», y «La especialidad «X» ya quedó validada» o «… necesita ajustes». En la app, el aviso de resultado abre las especialidades (sacdia-app #342).
- Los logros de especialidades deben evitar mostrar “Honor” en el cuerpo visible, aunque el evento interno siga siendo `honor.validated`.

Los contratos internos se mantienen como `entity_type = "honor"` y `validation:honor_*` para no romper API, datos históricos ni filtros existentes.

## Maestrías de especialidades

Las maestrías (`master_honors`) son parches/logros de banda derivados de especialidades aprobadas. No son un segundo flujo de revisión: se otorgan automáticamente porque solo cuentan especialidades previamente validadas.

### Fuente de verdad

La fuente de elegibilidad para una maestría es:

```text
users_honors.validation_status = APPROVED
users_honors.active = true
```

La fuente de estado de usuario es `users_master_honors.status`:

| Estado | Etiqueta app | Significado |
|---|---|---|
| `AWARDED` | `Vigente` | El usuario cumple los criterios actuales. |
| `REVOKED` | `No vigente` | El usuario obtuvo la maestría, pero ya no cumple los criterios vigentes. |
| `RETIRED` | `No vigente` | La maestría fue desactivada/retirada, pero se conserva el histórico. |

`REVOKED` y `RETIRED` no eliminan el registro del usuario. La banda digital y el perfil deben seguir mostrando la maestría con la leyenda **No vigente**.

### Reglas configurables

Las reglas viven en el subdominio de honores, no en `achievements`. Una maestría puede combinar:

- mínimos desde una lista explícita de especialidades;
- mínimos desde una categoría;
- grupos compuestos, donde todos los grupos activos deben cumplirse;
- opciones equivalentes configurables, donde varias especialidades pueden contar como una sola opción.

Las reglas son globales. La aplicabilidad puede ser para todas las divisiones o para divisiones específicas. En el primer otorgamiento se usa la división del club activo y se guarda `awarded_division_id` como contexto histórico; las reevaluaciones usan esa división histórica.

`honors.master_honors_id` no es fuente de verdad para requisitos. Puede servir como relación de catálogo legacy, pero la evaluación usa `master_honor_requirement_groups`, `master_honor_requirement_options` y `master_honor_requirement_option_honors`.

### Evaluación y recálculo

El backend reevalúa maestrías cuando:

- una especialidad del usuario se aprueba, deja de estar aprobada o se desactiva;
- se cambian reglas, divisiones aplicables o estado activo de una maestría;
- un admin ejecuta recálculo manual.

Cada cambio se registra en `master_honor_evaluation_history` con `evaluation_snapshot` para explicar por qué se otorgó, recuperó o marcó como **No vigente**.

### Admin

La configuración vive en el catálogo admin de maestrías:

```http
GET /api/v1/admin/master-honors
POST /api/v1/admin/master-honors
PATCH /api/v1/admin/master-honors/:id
DELETE /api/v1/admin/master-honors/:id
POST /api/v1/admin/master-honors/:id/recalculate
```

Solo admin y super-admin deben editar reglas en esta fase. Al guardar cambios, el backend persiste reglas y encola recálculo para usuarios afectados cuando la cola está disponible.

### App móvil

La app consume:

```http
GET /api/v1/users/:userId/master-honors
GET /api/v1/users/:userId/master-honors/roadmap
GET /api/v1/users/:userId/master-honors/:masterHonorId
```

La tarjeta virtual muestra maestrías vigentes y **No vigente** en la banda. El perfil muestra solo un resumen compacto, similar al resumen de logros: conteo, logos circulares de maestrías obtenidas y un acceso a la pantalla dedicada de maestrías. La pantalla dedicada (`/home/master-honors`) lista el roadmap completo en la cuadrícula de insignias que comparte con Logros (`SacBadgeGrid`/`SacBadgeCard`, sacdia-app #276): obtenida (parche a color y «Obtenida»), en progreso (parche atenuado, barra en el color de acento y «3 de 7»), **No vigente** (parche a color y la leyenda en color de advertencia) y sin avance (parche gris, sin línea de estado). El detalle es una hoja con el parche y su nombre completo, un solo panel de estado (`SacStatePanel`: obtenida, en progreso, no vigente o sin avance, con lo que falta) y los requisitos: con un solo grupo, una tarjeta con la categoría, «3 de 7 especialidades», la barra y las especialidades que ya cuentan; con varios, «Requisitos · 0 de 2» y una fila por grupo con su conteo. La barra pasa al color de advertencia solo si la maestría no está vigente. Para esto usa `roadmap` y no infiere reglas desde `honors.master_honors_id`. La app debe invalidar estos datos cuando recibe una notificación de cambio de maestría.

### Notificaciones y modal global

El backend emite notificaciones de cambio de maestría con `type = master_honor_changed`. La app agrupa varias maestrías en un solo modal global para evitar apilar diálogos.

Para validación de especialidades, el contrato técnico conserva `entity_type = "honor"` y fuentes `validation:honor_*`, pero el copy visible al usuario debe decir **especialidad**: "Especialidad lista para revisar", "¡Tu especialidad fue aprobada!" y "Tu especialidad necesita ajustes".

Casos que notifican:

- maestría obtenida;
- maestría recuperada;
- maestría marcada como **No vigente**.

El copy de producto debe usar español neutral, sin modismos regionales.

Ejemplo de copy para **No vigente**:

```text
La maestría {nombre} necesita ajustes para volver a estar vigente.
```

## Backend

### Catalogo publico

Controlador: `HonorsController`.

- `GET /honors` — listar honores con paginacion y filtros (`categoryId`, `clubTypeId`, `skillLevel`, `search`). `search` busca en el nombre y sus traducciones, de 2 a 60 caracteres tras recortar (si no, 400) y no se cachea.
- `GET /honors/categories` — listar categorias.
- `GET /honors/grouped-by-category` — agrupar honores por categoria.
- `GET /honors/:honorId` — detalle.
- `GET /honors/:honorId/requirements` — requisitos del honor.

### Honores de usuario

Controladores: `UserHonorsController` y `UserHonorRequirementsController`.

- `GET /users/:userId/honors`
- `GET /users/:userId/honors/stats`
- `POST /users/:userId/honors`
- `POST /users/:userId/honors/bulk`
- `POST /users/:userId/honors/:honorId`
- `POST /users/:userId/honors/:honorId/files`
- `PATCH /users/:userId/honors/:honorId`
- `DELETE /users/:userId/honors/:honorId`
- `POST /users/:userId/honors/:honorId/instructor-proposal`
- `DELETE /users/:userId/honors/:honorId/instructor-proposal`
- `GET /users/:userId/honors/:honorId/requirements/progress`
- `PATCH /users/:userId/honors/:honorId/requirements/:requirementId/progress`
- `PATCH /users/:userId/honors/:honorId/requirements/progress/batch`
- Endpoints de evidencia por requisito: upload/link/list/delete.

Acceso del teléfono vinculado (backend #696): el dispositivo de un menor de 13 años trabaja sus propias especialidades (`honors:write`: inscribirse, avance de requisitos y evidencia; los tutores verificados reciben `family:evidence_uploaded` al subir evidencia) y la envía a revisión (`evidence:submit`), igual que el tutor que ve su perfil (sacdia-backend #766, sacdia-app #342). La propuesta de instructor (`member:write`) sigue denegada y la app la oculta. Sobre usuarios ajenos, `PermissionsGuard` responde 403 `GUARD_PERMISSION_DENIED`.

### Workflow de validacion

Servicio canonico: `HonorValidationWorkflowService`.

Responsabilidades:

- Enviar honor a revision.
- Validar elegibilidad antes del submit.
- Aprobar honor.
- Rechazar honor.
- Sincronizar `validate` solo por compatibilidad.
- Registrar `validation_logs`.
- Emitir evento `honor.validated` al aprobar.

El submit se realiza con:

```http
POST /api/v1/validation/submit
```

Body:

```json
{ "entity_type": "honor", "entity_id": 123 }
```

`entity_id` es `users_honors.user_honor_id`, no `honors.honor_id`.

El backend bloquea el submit si:

- el honor no pertenece al usuario;
- el honor esta inactivo;
- ya esta aprobado;
- ya esta pendiente;
- el estado no permite submit;
- `completion_mode` esta en `UNDECIDED` o ausente para un honor editable;
- en modo `IN_APP`, faltan requisitos hoja obligatorios, no se cumple `choice_min` en grupos de opcion, o falta evidencia activa en requisitos marcados `requires_evidence`;
- en modo `EXTERNAL`, falta el formato completado en `document` o no existe al menos una evidencia general;
- fue rechazado y no hubo cambios posteriores al rechazo;
- `completed_at` viene fuera de 1960-01-01..hoy, o falta mientras `REQUIRE_HONOR_COMPLETED_AT_ON_SUBMIT` sea `true` (hoy `false`). El instructor nunca bloquea.

## Requisitos por especialidad

Cada honor puede tener requisitos en `honor_requirements`. El avance del usuario vive en `user_honor_requirement_progress`.

Los textos salen del PDF enlazado en `honors.material_url`. La primera importación leyó como requisitos los renglones de respuesta vacíos de esos PDF («1. 2. 3.»); la migración `20261226150000_honor_requirements_from_pdfs` (sacdia-backend #766) rehízo 443 especialidades desde el documento. Reglas del catálogo:

- numeración: requisito `n`, inciso `n*1000+k`, romano `n*1000+k*100+j`; `display_label` guarda «1», «a», «i»;
- un grupo «elige N» (`is_choice_group`, `choice_min`) solo existe si el texto lo pide y N es menor que sus incisos;
- las listas de términos van en `reference_text`, no como incisos;
- los incisos van solo como filas: el texto del requisito no los repite. La migración `20261226160000_honor_requirements_repeated_sub_items` (sacdia-backend #766) quitó la repetición de 301 requisitos importados antes y devolvió a su lugar el inciso «i» de 26 listas, que salía al final. Quedan 11 con el texto completo a propósito: dicen algo que sus incisos no recogen (especialidades 30, 41, 42, 158, 178, 180, 201, 391 y 489).

**Cuánto falta** se calcula igual al enviar, al revisar y en el avance (`summarizeHonorRequirements`, `src/honors/honor-requirement-progress.ts`): un grupo «elige 3 de 5» pesa 3, y un requisito con incisos se cumple por ellos, no por su propia fila. En `honor_review_packet.requirements` cada requisito va seguido de sus incisos, con `is_choice_group`, `choice_min` y `optional` (`true` = sin marcar y ya no hace falta). El panel los muestra «Sin marcar · no hace falta» y no los pide.

Sin requisitos porque su documento no existe o está vacío (13): Orientación (División del Pacífico Sur), Tradición de Montaña, Arboricultura, Asistencia a los refugiados, Desarrollo rural, Intervención en crisis, Ministerio de alimentación, Tutoría, Técnico de audio, Video - DNA, Video - Avanzado - DNA, Parche de rompecabezas y La Creación. Las 2 de «Seguridad en aguas públicas» enlazan el PDF de Socorrismo y llevan esos textos.

En modo `IN_APP`, la app muestra estos requisitos como checklist/arbol de trabajo. Cada requisito hoja muestra un campo de respuesta visible y no se puede marcar como completado sin texto. Las respuestas textuales viven en `user_honor_requirement_progress.text_response` y las evidencias puntuales viven en `requirement_evidence`. Cuando `validation_status` es `PENDING_REVIEW` o `APPROVED`, el checklist es de solo lectura: no se pueden editar respuestas, checks ni evidencia por requisito.

En modo `EXTERNAL`, el checklist no es requisito de elegibilidad para submit. Puede existir progreso legacy, pero el backend no lo usa como bloqueo del flujo externo.

La regla importante es esta: **la UI puede anticipar bloqueos, pero el backend decide si el honor puede enviarse a revision**.

Cuando el usuario cambia progreso o evidencia por requisito, el backend actualiza `users_honors.modified_at`. Esto permite bloquear reenvios de honores rechazados si el usuario no corrigio nada.

## Evidencias

Hay tres superficies historicas de evidencia:

- `users_honors.document` — formato completado en modo `EXTERNAL`.
- `users_honors.images` y `certificate` — evidencia general legacy/actual de la app.
- `evidence_files.user_honor_id` — evidencia normalizada, usada por carga masiva y revision.
- `requirement_evidence` — evidencia asociada a requisitos concretos.

El limite vigente para evidencia general es de 10 imagenes totales en `users_honors.images`; `document` no consume ese cupo. El backend valida el total existente + nuevo, no solo el tamaño del request.

En `PATCH /users/:userId/honors/:honorId`, `images`, `document` y `certificate` solo aceptan referencias de nuestro almacenamiento R2: la key del bucket, la URL pública del bucket, una URL firmada de nuestra cuenta o un valor que la fila ya guarda. Otro valor responde 400 `HONOR_FILE_REFERENCE_INVALID`.

El flujo vigente no migra todo a una sola tabla. En su lugar, `GET /evidence-review/honor/:id` agrega un `honor_review_packet` que unifica para revision:

- modo de finalizacion (`completion_mode`);
- formato completado (`completed_format_file`) cuando exista;
- progreso total del honor;
- requisitos completados/pendientes, incluyendo `text_response`;
- evidencia general legacy/normalizada;
- evidencia por requisito.

`files` en el detalle de revision tambien incluye la evidencia reviewable agregada para que el panel pueda mostrar todos los adjuntos sin conocer las tablas historicas.

## App movil

La app Flutter consume:

- catalogo publico;
- inscripcion/inicio del honor;
- progreso por requisitos;
- carga de evidencia;
- fecha de finalización e instructor opcional (tarjeta «Instructor o instructora» y selector de fecha en `HonorEvidenceView`, antes de «Enviar a revisión»); en una especialidad aprobada, la propuesta de instructor con sus estados (`PENDING`, `REJECTED`);
- `POST /validation/submit` para enviar a revision.
- detalle de evento de camporee en solo lectura: especialidades de preparación con PDF (`material_url`) vía `SacPdfViewer`. Ese vínculo no inscribe ni abre el flujo de cursar.

El catalogo movil se filtra por la seccion activa y no debe exponer un selector manual "Todas / Aventureros / Conquistadores-Guías" cuando ya existe contexto de seccion. La regla vigente es asimetrica: Aventureros ve `club_type_id = 1`; Conquistadores ve solo `club_type_id = 2`; Guias Mayores ve `club_type_id = 2` y `club_type_id = 3`, porque puede reutilizar especialidades de Conquistadores y ademas tener especialidades exclusivas de Guias Mayores. Si no existe contexto de seccion activa, la app puede mostrar el catalogo cargado completo como fallback defensivo.

El detalle de una especialidad **no inscrita** (tap desde el catalogo) usa la misma superficie quieta que los modos de trabajo: `SacTopBar` blanco (titulo = categoria), parche con `HonorBadgeImage` + `BoxFit.contain` sobre el fondo de pagina (sin mascara oval ni hero de color de categoria), chips pastel de nivel/aprobacion, hechos en `SacCard` (conteo de requisitos y material PDF via `SacPdfViewer`, no Safari) y una guia de 3 pasos "Como funciona" (inscribirse, elegir camino, enviar a revision). La CTA inferior `Inscribirme` pinta con el color de categoria. No hay `SliverAppBar` de color ni stepper numerado con circulos rellenos.

La app debe tratar `validation_status` como estado canonico de revision y `completion_mode` como estado canonico del camino de trabajo:

- `UNDECIDED`: mostrar selector de modo en una pantalla de trabajo (barra blanca, parche sobre el fondo) y no mezclar CTAs de checklist/formato. El miembro elige un camino y confirma con la CTA inferior.
- `IN_APP`: mostrar requisitos, respuestas y evidencia por requisito; no pedir formato completado como accion primaria.
- `EXTERNAL`: mostrar una pantalla de trabajo (barra blanca, identidad a la izquierda: parche 52px + nombre, sin subtitulo duplicado en el top bar). El color de categoria es acento en iconos y en la CTA inferior (`Formato y evidencias`). Formato, evidencias y material viven en **una** `SacCard` agrupada estilo lista (filas + divisores inset, chevron, sin labels de accion truncados). Material y formato completado se abren con `SacPdfViewer` (no Safari). Tocar formato vacio abre el selector de archivos (PDF). La barra inferior solo aparece para enviar a revision cuando el formato y al menos una evidencia general ya estan cargados.

El perfil y el catalogo usan el mismo destino al reabrir una especialidad ya inscrita: requisitos para `IN_APP`, evidencias/formato para `EXTERNAL`, y detalle con selector solo si sigue en `UNDECIDED`. Las especialidades `APPROVED` abren el detalle historico. Tras elegir camino al inscribirse, la app reemplaza el detalle por ese mismo destino: no deja un hub intermedio de stats/preview que el perfil no muestra. En la grilla de perfil, cada especialidad muestra el estado de validacion en texto (badge pastel bajo el nombre).

Despues de una seleccion exitosa, detalle, requisitos y evidencias deben resolver el mismo `completion_mode` efectivo. Si una respuesta o refetch llega desfasado temporalmente, la app puede conservar el modo confirmado por el usuario en el estado de sesion hasta que backend devuelva el mismo estado canonico.

Puede deshabilitar botones por UX, pero no debe asumir que un honor es enviable sin respuesta backend.

Cuando `validation_status = APPROVED`, la pantalla de detalle debe dejar de mostrar el bloqueo de cambio de modo como mensaje principal. En su lugar debe mostrar un historico de lectura: modo registrado, fechas de inscripcion/envio/validacion, nombre y rol del revisor (`validated_by_name`, `validated_by_role_name`, `validated_by_role_label`); el backend manda el rol desde sacdia-backend #781, antes solo el nombre, formato/evidencias generales para flujo externo y respuestas/evidencias por requisito para flujo dentro de la app. La UI no debe mostrar UUIDs de validador como texto principal de usuario.

## Panel administrativo

La revision institucional actual entra por:

```http
GET /api/v1/evidence-review/pending?type=honor
POST /api/v1/evidence-review/honor/:id/approve
POST /api/v1/evidence-review/honor/:id/reject
```

`EvidenceReviewService` delega las acciones de honor al `HonorValidationWorkflowService`, para evitar reglas duplicadas.

El detalle de un honor (`GET /evidence-review/honor/:id`) agrega `instructor` (sin foto ni correo) y `completed_at`, y el panel los muestra. La cola de propuestas de instructor es la pestaña «Instructores» de «Especialidades y clases» (`/dashboard/clubs/validations?tab=instructors`, capability `honors.review_instructor_proposals`: `super-admin`, `admin`, `assistant-admin`, `director-lf` y `assistant-lf`); `/dashboard/honor-instructor-proposals` solo redirige ahí. El panel decide las especialidades con `POST /evidence-review/honor/:id/approve|reject` (con sus archivos), ya no con `/validation/:entityType/:entityId/review`. En `development` (sacdia-backend #751 y sacdia-admin #364): `GET /admin/honor-instructor-proposals` acepta `q` y suma imagen, categoría y `approved_at` de la especialidad y club, tipo de club y campo local del miembro; el `honor_review_packet` suma `parent_id` y `full_label` por requisito. Ver `validacion-evidencias.md`.

El detalle de un honor pendiente expone `honor_review_packet` y el panel muestra el modo de finalizacion, formato completado si aplica, avance del honor, conteo de requisitos, porcentaje completado, respuestas textuales y evidencias asociadas a requisitos. Esto evita que el revisor apruebe/rechace mirando solo archivos generales.

Para catalogo, la superficie correcta es la que consume endpoints admin (`/admin/honors-catalog`, `/admin/master-honors`, `/admin/honor-categories`). La pantalla historica que muta `/honors` debe considerarse stale si intenta crear/editar contra endpoints publicos no implementados.

## Carga masiva por certificados OCR

Los honores aprobados desde carga masiva por certificado se aplican en `users_honors` (con `completed_at` e instructor) y adjuntan comprobante en `evidence_files.user_honor_id`. El flujo no crea una fuente paralela de especialidades: `certificate_bulk_import_*` conserva staging/auditoria y la verdad final sigue en `users_honors`.

## Gaps y pendientes

- Revisar/migrar pantallas admin stale que intentan mutar `/honors` en vez de endpoints `/admin/*`.
- Evaluar validacion cruzada entre tipo de club del usuario y `honors.club_type_id` al inscribirse.
- En una fase posterior, deprecar formalmente `users_honors.validate` como fuente de lectura.
