# Guía de Integración Frontend - SACDIA API v3.0

**Estado**: ACTIVE

**Versión**: 3.0.0
**Fecha**: 6 de julio de 2026
**Audiencia**: Desarrolladores Frontend (Admin Panel & Mobile App)
**Estado**: ACTIVE

> [!IMPORTANT]
> Esta guía es operativa y subordinada a `docs/README.md`, `docs/steering/*` y `docs/api/ENDPOINTS-LIVE-REFERENCE.md`.
> Los endpoints y contratos runtime se validan contra la referencia live; los ejemplos de esta guía no reemplazan esa fuente de verdad.

---

## 📋 Tabla de Contenidos

1. [Introducción](#introducción)
2. [Setup Inicial](#setup-inicial)
3. [Autenticación](#autenticación)
4. [Consumo de Endpoints](#consumo-de-endpoints)
5. [Manejo de Errores](#manejo-de-errores)
6. [Ejemplos por Módulo](#ejemplos-por-módulo)
7. [Best Practices](#best-practices)
8. [Testing](#testing)

---

## Introducción

Esta guía proporciona ejemplos prácticos de cómo consumir la API REST de SACDIA desde aplicaciones frontend (Next.js Admin Panel y Flutter Mobile App).

### URLs Base

Definí la base URL por entorno en variables de entorno del módulo frontend correspondiente. No tomes dominios o puertos hardcodeados de esta guía como contrato global.

```typescript
const API_BASE_URL = process.env.NEXT_PUBLIC_API_URL;
```

### Endpoints Totales

- Verificar cobertura y disponibilidad actual en `docs/api/ENDPOINTS-LIVE-REFERENCE.md`
- **Versionado**: `/api/v1/` (URI-based)
- **Formato**: JSON
- **Autenticación**: Better Auth self-hosted + JWT HS256 emitido/validado por backend

---

## Actualizacion 2026-12-29 (Fotos de miembros con enlace temporal)

En `development` (backend #779, panel #384). Los nombres de los campos no cambian.

- **El enlace vence a los 15 minutos.** Toda foto de miembro (`user_image`, `photo_url`, `picture`, `avatar`, `image`, `imageUrl`) llega como URL firmada o `null`. No la guardes ni la compartas: pide de nuevo el recurso para renovarla.
- **Caché.** La firma cambia en cada respuesta. Usa la ruta sin la query como clave de caché, como hace la app con `stableImageCacheKey`.
- **Sin foto.** Con `null`, o si el enlace ya venció, muestra las iniciales. Un enlace nuevo debe volver a cargar la foto.
- **Fotos de Google.** Llegan sin firma, con su URL original.

## Actualizacion 2026-11-22 (Modo de ingreso, invitación y alta de pastores)

Todos los campos nuevos son aditivos; un cliente que no los conoce se comporta como antes. Contratos y códigos: `docs/api/ENDPOINTS-LIVE-REFERENCE.md` (secciones `auth`, `admin-users`, «Modo de ingreso (`onboarding_mode`)» e «Invitación de cuentas creadas desde el panel»). Reglas de dominio en `docs/features/auth.md`.

- **`onboarding_mode` (app y panel).** `club`, `club_exempt` o `panel_only`, calculado por el backend en cada lectura. Llega en `data.onboarding_mode` de `POST /auth/login`, `POST /auth/oauth/:provider/token`, `GET /auth/me` y `GET /users/:userId/post-registration/status`. El cliente lo lee y **no lo infiere** de roles ni de clubes; ausente o desconocido se trata como `club`.
  - `club`: tres pasos (foto, datos personales, club).
  - `club_exempt` (pastor o coordinación sin club): dos pasos. Tras `POST .../step-2/complete` relee `GET /auth/me`; si `post_register_complete` ya es `true` entra al inicio, y si no, avisa y se queda. No hay que llamar a ningún endpoint para «completar» el post-registro.
  - `panel_only`: sin pasos; `needsPostRegistration` es `false`. La app solo ofrece la pantalla de solo panel (cerrar sesión, comprobar de nuevo y, para un tutor, «Mi familia»).
  - `post_register_complete` es siempre el valor real de `users_pr.complete`; el modo no lo falsea.
- **Invitación de cuentas creadas desde el panel (panel).** El correo de invitación abre `/reset-password?token=…&mode=invitation`. Con `mode=invitation` el formulario publica en `POST /auth/invitation/accept` con `{ token, password }` (y no en `POST /auth/password/reset`); no devuelve sesión: el formulario solo muestra la confirmación y la persona inicia sesión después. `AUTH_INVITATION_TOKEN_INVALID` y `AUTH_INVITATION_TOKEN_EXPIRED` se tratan como enlace inválido. Vigencia del token: 7 días.
- **Reenviar invitación (panel).** `GET /admin/users/:userId` trae `invitation_pending`; con `true` y el permiso `users:create`, la ficha ofrece `POST /admin/users/:userId/invitation`. Respuestas a mostrar: 409 `ADMIN_USER_INVITATION_ALREADY_ACCEPTED`, 429 (`ADMIN_USER_INVITATION_COOLDOWN` o límite por hora), 503 `ADMIN_USER_INVITATION_UNAVAILABLE`; 400 `ADMIN_USER_INVITATION_NOT_APPLICABLE` (cuenta inactiva o sin correo).
- **Alta de pastores (panel).** `POST /admin/users` y la carga masiva exigen `local_field_id` para los roles de `GET /auth/me` → `authorization.local_field_required_roles` (hoy `pastor`). El formulario valida contra esa lista y **no compara nombres de rol**. Errores: 400 `ADMIN_USER_LOCAL_FIELD_REQUIRED` y, por fila en la carga masiva, `error_code: LOCAL_FIELD_REQUIRED` (la hoja «Roles permitidos» de la plantilla trae `requiere_campo_local`).

## Actualizacion 2026-11-17 (Clase agrupada, investidura y unidades)

Mergeado en `development` (backend #663, app #259). Todos los cambios de API son aditivos.

- **Progreso por clase.** `GET /clubs/:clubId/sections/:sectionId/classes/progress-scope` agrega a cada clase `members_count`, `avg_progress` (0–100), `status_counts` (`validated`, `submitted`, `rejected`, `pending`) y `counselor` / `assistant` (`{ user_id, name }` o `null`). `GET .../classes/:classId/members-progress` agrega `status_counts` por miembro y, arriba, `summary { avg_progress, status_counts }`, `counselor` y `assistant`.
- **Evidencia de requisitos.** Las secciones de `GET /users/:userId/classes/:classId/progress` traen `max_files` (10). `POST .../sections/:moduleSectionId/files` con 10 archivos activos responde 400 `CLASS_EVIDENCE_MAX_FILES_REACHED`.
- **Consejeros por clase.** Por clase, sección y año hay a lo sumo un `primary` (409 `CLASS_COUNSELOR_PRIMARY_EXISTS`) y un `assistant`, el subconsejero (409 `CLASS_COUNSELOR_ASSISTANT_EXISTS`).
- **Investidura (directiva).** `presentation-context` agrega `authorizers [{ user_id, name }]` (pastores elegibles del distrito de la sección; `[]` si no hay) y, en cada candidato, `missing_requirements_count` (`null` si es elegible). Las vistas de solicitud traen `created_by { user_id, name } | null`; el historial propio y el de sección, `resolved_by_name` («Sistema» en rechazos del sistema) y `resolved_at`. Cada candidato trae además `last_rejection { reason, rejected_at }` o `null`, el último rechazo del año (sacdia-backend #766).
- **Investidura (autorizador).** `GET /investiture-requests?include_resolved=true` suma las solicitudes ya resueltas; todos los items traen `invested_count` y `rejected_count`. Resolver solo a parte de las personas pendientes sigue siendo válido: el resto queda `PENDING`. Desde Investiduras V4 (backend #746, admin #358) las solicitudes suman, sin quitar nada, `window`, `authorizers`, `district_id`, `local_field_id`, `local_field_name`, `last_resolved_at`, `created_by.club_role` y, por persona, `resolved_at` y `resolved_by_kind`; el listado acepta `local_field_id`. `can_authorize` de cada persona, en las lecturas del autorizador, es `true` solo si está `PENDING`, la ventana está abierta y quien consulta autoriza esa sección.
- **Unidades.** Son participantes de puntaje los miembros activos, el capitán y el secretario de la unidad; nunca el consejero ni el consejero suplente. Rige en los registros semanales (alta, bulk, edición y listado) y en los candidatos de miembro del mes. `GET /clubs/:clubId/units/:unitId` agrega `scoring_members [{ user_id, name, paternal_last_name, maternal_last_name, user_image, unit_role }]` con `unit_role` `captain`, `secretary` o `member`.
- **App.** Pantallas nuevas de Clase agrupada (rutas `/home/grouped-class*`) e Investiduras; detalle en `docs/features/clases-progresivas.md`, `docs/features/validacion-investiduras.md` y `docs/features/units.md`.

## Actualizacion 2026-10-13 (Carga por certificado rediseñada, instructor y fecha de finalización)

Mergeado en `development` (backend #471 a #480, panel #227 a #229, app #161 a #170). Todos los campos nuevos son aditivos. Contratos y códigos: `docs/api/ENDPOINTS-LIVE-REFERENCE.md` (secciones `certificate-bulk-imports`, `instructors`, `admin-honor-instructor-proposals`, `user-honors`) y el contrato canónico de `docs/api/API-SPECIFICATION.md`. Flujo completo en `docs/features/carga-masiva-certificados.md`.

**Carga por certificado (app y panel)**

- **Estado de lectura.** Tras `POST .../process-ocr` el cliente consulta `GET .../:batchId` y lee `ocr_state` (`null`, `pending`, `running`, `done`, `empty`, `failed`) y `ocr_error_code`. La app sondea cada 2 s, avisa «sigue leyendo» a los 8 s y deja de esperar a los 60 s; `empty` y `failed` abren la revisión con captura manual. Si las claves faltan, es «sin dato» (no es `null`). Reintentar tras `failed` es volver a llamar `process-ocr`; una lectura en curso no se duplica.
- **Catálogos.** Especialidades: `GET /honors?search=` (2 a 60 caracteres; más corto o largo es 400). Clases: `GET /certificate-bulk-imports/catalog/classes?clubTypeId=` (incluye clases retiradas e institucionales con `institutional: true`; no usar `GET /classes` para esto). Las filas del lote ya traen `honor {name, category}` y `class {name, asset_code, club_type}`: no hace falta resolver ids.
- **Instructor opcional (solo filas HONOR).** Buscar con `GET /instructor-candidates?q=` (JWT, 30/min; mínimo 3 caracteres y 2 por palabra, si no `[]`; solo personas activas, aprobadas y mayores de edad de **tu mismo Campo Local**, sin correo y sin ti). Guardar `instructor_user_id` o, para alguien de otro Campo o sin cuenta, `instructor_name` (3 a 150 caracteres): uno solo. Respuestas: bloque `instructor` (`USER` con `photo_url` en las respuestas del miembro, o `EXTERNAL`).
- **Fechas.** `completed_at` entre 1960-01-01 y hoy. Errores `CERTIFICATE_IMPORT_DATE_TOO_OLD`, `CERTIFICATE_IMPORT_DATE_IN_FUTURE`, `CERTIFICATE_IMPORT_DATE_INVALID` (el código llega en `message`). `PATCH` y `resubmit` responden 400; al crear una fila sin `mark_as_ready` nace `NEEDS_REVIEW` con el código en `rejection_reason`; con `mark_as_ready: true` la creación responde 400. Un `1925` mal leído por el OCR no llega en `completed_at`: queda en `detected_date` y la fila pide revisar la fecha.
- **Archivo y página.** `files[].page_count` y `items[].source_file_id` / `source_page` permiten abrir el visor en la página de la fila; si falta `source_file_id`, abrir el primer archivo en la página 1.
- **Cancelar.** Descartar o abandonar un borrador llama `DELETE /certificate-bulk-imports/:batchId` (solo dueño y `DRAFT`). 409 `CERTIFICATE_IMPORT_OCR_IN_PROGRESS`: reintentar en unos segundos; 409 `CERTIFICATE_IMPORT_BATCH_NOT_DELETABLE`: ya no es borrador. La app lo hace sin bloquear al usuario.
- **Panel de Campo Local.** El detalle (`GET /admin/certificate-bulk-imports/:batchId`) agrega `ocr_state`, `files[].page_count`, `items[].instructor`, `source_page` e `instructor_conflict` (la especialidad ya estaba aprobada con otro instructor y se conservó). El panel no recibe `photo_url` ni correo del instructor. Desde Cargas por certificado V2 (backend #750, admin #363, app #336) la cola es `GET /admin/certificate-bulk-imports?tab=decide|member|done` (reemplaza a `.../pending`; sin `approve`/`reject` por lote) y el miembro recibe un aviso push al decidirse sus filas, con ruta `/certificate-import/<batchId>/status`.
- **Errores de instructor y clase:** `HONOR_INSTRUCTOR_AMBIGUOUS`, `HONOR_INSTRUCTOR_INVALID`, `HONOR_INSTRUCTOR_SELF`, `CERTIFICATE_IMPORT_HONOR_INSTRUCTOR_NOT_ALLOWED` (instructor en una fila de clase) y `CERTIFICATE_IMPORT_CLASS_CLUB_TYPE_MISMATCH` (`club_type_id` no coincide con la clase).

**Mis especialidades (app) y revisión (panel)**

- `PATCH`, `POST` y bulk de `/users/:userId/honors` aceptan `completedAt`, `instructorUserId` e `instructorName` (como máximo uno de los dos instructores; `null` borra). Solo se editan en `IN_PROGRESS` o `REJECTED`; en `PENDING_REVIEW` o `APPROVED` el backend responde 400 `VALIDATION_HONOR_INVALID_STATUS` (también al abandonar, subir archivos o repetir el alta). Fechas fuera de rango: `HONOR_DATE_TOO_OLD` / `HONOR_DATE_IN_FUTURE`.
- **`completed_at` al enviar a revisión es opcional por ahora.** Mientras `REQUIRE_HONOR_COMPLETED_AT_ON_SUBMIT` sea `false` en el backend, `POST /validation/submit` no falla si falta. Los clientes nuevos deben pedirla siempre (la app lo hace); cuando el backend active la constante, su ausencia será 400 `VALIDATION_HONOR_COMPLETED_AT_REQUIRED`. No depender de que el backend la exija todavía.
- `GET /users/:userId/honors` trae `completed_at`, `instructor` (sin foto) e `instructor_proposal`.
- **Instructor de una especialidad ya aprobada.** `POST /users/:userId/honors/:honorId/instructor-proposal` (10/min, solo el dueño) con `instructorUserId` o `instructorName`; `DELETE` la retira. La app muestra el estado desde `instructor_proposal` (`PENDING` o `REJECTED` con `rejection_reason`); si la clave no existe en la respuesta, ocultar la acción. Estados de la propuesta: `PENDING`, `APPROVED`, `REJECTED`, `WITHDRAWN` (no existe `CANCELLED`). Errores: 400 `HONOR_INSTRUCTOR_PROPOSAL_NOT_APPROVED`, `HONOR_INSTRUCTOR_REQUIRED`, `HONOR_INSTRUCTOR_UNCHANGED`; 403 `HONOR_INSTRUCTOR_PROPOSAL_FORBIDDEN`; 409 `HONOR_INSTRUCTOR_PROPOSAL_NOT_PENDING` (volver a leer).
- **Panel.** `/dashboard/honor-instructor-proposals` consume `GET /admin/honor-instructor-proposals` (`status` = `PENDING` por defecto), `.../:proposalId/approve` y `.../:proposalId/reject` (`reason` de 3 a 500 caracteres). Visible para `super-admin`, `admin`, `assistant-admin`, `director-lf` y `assistant-lf`; el alcance de Campo Local lo aplica el backend. Aprobar con la especialidad ya no aprobada responde 409 `HONOR_INSTRUCTOR_PROPOSAL_NOT_APPROVED`; con un instructor que dejó de ser elegible, 400 `HONOR_INSTRUCTOR_INVALID` y la propuesta sigue pendiente. El detalle de `evidence-review` de una especialidad (`GET /evidence-review/honor/:id`) trae `instructor` y `completed_at`.

**Autenticación de catálogos.** `GET /honors*`, `GET /classes*` (salvo las rutas `users/:userId/classes`) y `GET /catalogs/*` son públicos con JWT opcional (`@Public` + OptionalJwt) desde la autenticación global del 2026-08-12; antes estaban documentados como JWT. Un cliente puede llamarlos sin sesión.

**Certificaciones.** Abandonar una certificación otorgada o en revisión final responde 409 `CERT_ENROLLMENT_NOT_ABANDONABLE`; inscribir sobre una fila histórica otorgada responde 409 `CERT_ALREADY_ENROLLED`. Editar o enviar requisitos y evidencias con la inscripción en un estado no editable responde 409 `CERT_REQUIREMENT_LOCKED`.

## Actualizacion 2026-10-09 (Apagado de la vía anterior de investidura, fase 8)

Mergeado en `development` (backend #468 y #469, panel #226, app #160) y desplegado en el backend vivo. Las migraciones `20261008120000_district_pastor_field_change` y `20261009120000_investiture_legacy_lock_release_action` están aplicadas en las tres ramas de Neon (2026-10-13). El `dry_run` del desbloqueo en `development` dio 0 candidatos; no se corrió `dry_run: false` en ningún entorno.

- **410 estable.** Las 17 rutas de la vía club → coordinación → campo (envío, `club-approve`, `coordinator-approve`, `field-approve`, `invest`, `reject`, `bulk-approve`, `bulk-reject`, los tres alias de `enrollments/:id/...` y la configuración `admin/investiture/config*`) responden HTTP 410 con `code` `INVESTITURE_LEGACY_PIPELINE_RETIRED`. No hay que reintentar: se muestra el `message` y se deja de llamar. El panel y la app nuevos ya no llaman esas rutas.
- **Las lecturas también.** `GET /investiture/pending` y `GET /admin/investiture/config*` responden 410. No existe reemplazo en esas rutas: la cola de autorización es `GET /api/v1/investiture-requests`.
- **Sin 403 que tape el 410.** Esas rutas no exigen permisos ni roles, solo el JWT. Una petición sin cuerpo válido tampoco recibe 400.
- **Idioma del `message`.** Llega en el idioma de `Accept-Language`. Una app o un panel viejos no lo mandan, así que lo reciben en español. Está documentado y no se corrigió.
- **`ValidationModule`.** `POST /validation/submit` y `POST /validation/:entityType/:entityId/review` conservan `validation:submit` y `validation:review`: sin esos permisos la respuesta es 403 antes que el 410 de `entity_type` `class`. Con permiso, `class` responde 410 y `honor` no cambia. `GET /validation/pending` devuelve `classes: []`.
- **Historial.** `GET /investiture/enrollments/:enrollmentId/history` y `GET /enrollments/:enrollmentId/investiture-history` siguen leyendo. Después del desbloqueo pueden traer `action` `LEGACY_LOCK_RELEASED`; una app vieja lo muestra como «Enviado para validación».
- **Desbloqueo.** `POST /admin/investiture/legacy-locks/release` es solo para `super-admin` exacto y no es una pantalla de la app ni del panel. `dry_run` es `true` por defecto. Detalle en `docs/api/ENDPOINTS-LIVE-REFERENCE.md`, sección «investiture».
- **Qué quitaron los clientes.** Panel: `/dashboard/investiture`, `/dashboard/investiture/pipeline`, `/dashboard/investiture/config`, `/dashboard/enrollments` y la pestaña «Módulos» (clases) de `/dashboard/clubs/validations`. App: la feature de investidura vieja (pendientes, historial, envío), sus rutas, la tarjeta del hub de coordinación, la entrada del push y la tarjeta de estado del detalle de clase, que ahora muestra una insignia «Investido» cuando corresponde.
- **Presentar tras el desbloqueo.** Con la vía apagada, `enrollmentOnLegacyInvestiturePipeline` mira solo `locked_for_validation`. Un enrollment con `CLUB_APPROVED` y sin bloqueo se puede presentar por la solicitud nueva; uno con el bloqueo responde `INVESTITURE_REQUEST_LEGACY_PIPELINE_ACTIVE`.
- **Contadores.** `investidos_year` del resumen del club cuenta `APPROVED` o `INVESTIDO` operativos. `APPROVED` sigue contando como clase completada.

## Actualizacion 2026-10-06 (Elegibilidad de cargos por Guía Mayor)

- Solo quien es elegible GM (`GM-01` en `INVESTIDO`/`APPROVED`, o inscripción activa en `IN_PROGRESS`..`FIELD_APPROVED`; `REJECTED`/`EXPIRED` no) puede tener cargos distintos de `member`. Un elegible GM no puede ser `member` de una sección AV/CQ. Errores 403: `CLUB_ROLE_GUIDE_MAJOR_REQUIRED` y `CLUB_ROLE_MEMBER_REQUIRES_GUIDE_MAJOR_SECTION`.
- Los selectores de cargo deben usar `GET /api/v1/clubs/:clubId/sections/:sectionId/members/:userId/assignable-roles`: devuelve todos los roles con `allowed` y `violation_code`; deshabilitar los no permitidos y mostrar el motivo. No replicar la regla en el cliente.
- `GET .../members` agrega `guide_major_eligible` y `guide_major_basis`; `class_counselor_eligible` queda como alias.
- Inscripción anual: un miembro no elegible para la sección destino sale `blocked` con el código; el resto del lote continúa. Aprobar una transferencia con un cargo que viole la regla en la sección destino responde 403 y no mueve nada.
- Fuera de alcance: no se reevalúan cargos cuando la inscripción cambia después.

## Actualizacion 2026-09-30 (Edad histórica del certificado)

No hay endpoints nuevos. Estas respuestas salen de las rutas de carga por certificado y de la bandeja institucional.

- `CERTIFICATE_IMPORT_BIRTHDAY_REQUIRED`: la persona no tiene fecha de nacimiento.
- `CERTIFICATE_IMPORT_CLASS_MINIMUM_AGE_REQUIRED`: la clase no tiene `minimum_age`.
- `CERTIFICATE_IMPORT_AGE_BELOW_MINIMUM`: la edad al inicio del año eclesiástico de `completed_at` es menor que el mínimo. `namedArgs` trae `age` y `minimumAge`.
- Siguen vigentes `CERTIFICATE_IMPORT_DATE_REQUIRED`, `CERTIFICATE_IMPORT_YEAR_NOT_FOUND` y `CERTIFICATE_IMPORT_YEAR_AMBIGUOUS`.
- Alta que quedaría lista, envío, reenvío y aprobación de fila o de solicitud institucional rechazan con esos códigos y no acreditan la clase.
- `PATCH .../items/:itemId` con `mark_as_ready: true` y edad inválida no guarda la fila.
- El mismo `PATCH` sobre una fila de clase que ya está `READY`, omitiendo `mark_as_ready` o enviándolo en `false`, guarda la corrección y deja la fila en `NEEDS_REVIEW` si la edad ya no alcanza.
- Un requisito de clase cuenta como completo solo si un revisor lo validó (`VALIDATED`). El Campo ya no tiene porcentaje configurable: el que se describía aquí (`local_field_class_thresholds.minimum_percent`, PR #448 de sacdia-backend) dejó de aplicarse el 2026-11-02 y sus rutas se retiran. El detalle y el listado colectivo usan el mismo criterio.

## Actualizacion 2026-10-07 (Certificado frente a solicitud viva)

No hay endpoints nuevos. HTTP 400.

- `CERTIFICATE_IMPORT_AUTHORIZATION_PENDING`: la persona tiene una solicitud de investidura `PENDING` de esa clase cuyo año es el del certificado. Ese año es el de la solicitud, no el de inicio del enrollment. La autorización tiene prioridad. Sale al marcar lista, enviar, reenviar y aprobar una fila de clase, al sustituir Guía Mayor y al crear o aprobar una solicitud institucional. No acredita la clase.
- Si el año de esa solicitud ya terminó (inactivo, o el día local del Campo de la solicitud ya pasó `end_date`; la zona es la del Campo y, si falta, `America/Mexico_City`) y el certificado es de un año posterior, la persona queda `CLOSED_YEAR` y el certificado se acredita. No queda `PENDING`. No usa el texto de falta de requisitos ni la nota del certificado del mismo año.
- Si el certificado es de ese mismo año ya terminado, la persona queda o sigue `CLOSED_YEAR` y `system_reason` es «Investidura acreditada posteriormente mediante certificado validado». La lectura de la sección, la del autorizador y el historial muestran esa nota: en el historial de la persona va en `person_text`; en el de la sección, en `system_reason`. Lo aprueba `director-lf` o `assistant-lf` del Campo de la solicitud, o `admin`, `assistant-admin` o `super-admin` en su alcance. Otro Campo, un `director-lf` o `assistant-lf` sin Campo, o un actor sin esos roles recibe HTTP 403 `CERTIFICATE_IMPORT_ENDED_YEAR_FIELD_FORBIDDEN` (código traducible) y no hay efectos. Si el lote quedó en un Campo distinto al de la solicitud, solo un admin global o `super-admin` acredita. El lote sigue exigiendo el Campo del lote.
- Presentar o agregar `GM-02` o `GM-03` responde 400 `INVESTITURE_REQUEST_CLASS_NOT_ELIGIBLE`. Un `PENDING` previo de esas clases, al resolver, queda `REMOVED` con `resolution_code` `CLASS_NOT_ELIGIBLE`, sin investidura y sin el texto de falta de requisitos; el resto de la resolución se confirma. Esos registros no salen en los recordatorios. Esas clases se acreditan solo por la solicitud institucional de certificados.
- Sin ese `PENDING`, un certificado del mismo año sigue la reconciliación que ya existía.
- Un certificado anterior al año de esa solicitud acredita y deja a esa persona en `REMOVED`. `resolution_code` es `HISTORICAL_CERTIFICATE_APPLIED`. `system_reason` es «Investidura aplicada por certificado de un año anterior». No es un rechazo y no usa «Falta de requisitos para investidura». Si hay varias solicitudes informativas, la sección ve la de menor `request_id`.
- La lectura de la solicitud, la de la sección y la del autorizador muestran ese motivo. No hay correo ni aviso nuevo en la bandeja. Los recordatorios dejan de incluirla porque ya no está `PENDING`.
- La persona de la solicitud ahora incluye `resolution_code`.
- Si el Campo rechaza el certificado y el año cierra, la clase de ese año no queda investida: el cierre solo pasa el `PENDING` a `CLOSED_YEAR` y no escribe el enrollment.

## Actualizacion 2026-10-01 (Porcentaje de clase del Campo) — retirada

`GET` y `PATCH /api/v1/local-fields/:localFieldId/class-thresholds/:ecclesiasticalYearId` se retiran. No hay reemplazo: desde el 2026-11-02 solo `VALIDATED` completa un requisito, así que el porcentaje del Campo ya no decide nada.

- Las rutas desaparecen y con ellas los códigos `CLASS_THRESHOLD_EDIT_CLOSED`, `CLASS_THRESHOLD_FIELD_NOT_FOUND`, `CLASS_THRESHOLD_YEAR_NOT_FOUND` y `CLASS_THRESHOLD_PERCENT_INVALID`.
- La respuesta de elegibilidad de clase ya no trae `passing_score`. Los clientes no deben leerlo ni mostrarlo. El panel admin ya no lo muestra (PR #285 de sacdia-admin, mergeado).
- La tabla `local_field_class_thresholds` sigue en el esquema, sin uso.

## Actualizacion 2026-10-01 (Ventana de investidura del Campo)

`GET` y `PATCH /api/v1/local-fields/:localFieldId/investiture-windows/:ecclesiasticalYearId`.

- Sin fila y con intersección, `start_date` y `end_date` son el 1 de octubre y el 20 de diciembre recortados al año eclesiástico. `configured` es false, `operational` es true y la lectura no crea la fila.
- Sin fila y sin intersección, `start_date` y `end_date` son `null`, `configured` es false y `operational` es false. Esa es la ausencia de ventana: no se inventan fechas ni se abre el año completo. `can_edit` puede seguir en true para quien puede guardar un rango válido.
- `operational` dice si existe un rango. No dice si el día local de hoy cae dentro. Presentar y agregar personas usan ese predicado en las rutas de solicitud. Autorizar todavía no tiene ruta.
- Una fila guardada fuera del año, con inicio posterior al fin o con un día imposible no abre la ventana. La lectura no la reescribe ni la borra.
- Consultan sus Campos: director y asistente del Campo, admin, assistant-admin, unión, división y super-admin. No leen un Campo fuera de su alcance.
- Guardan, mientras el año está activo y el día local cae dentro de ese año: director y asistente solo en su Campo, admin y assistant-admin en su alcance, super-admin en cualquiera. Unión y división reciben `GUARD_PERMISSION_DENIED` al guardar. Fuera de ese año, o con el año inactivo, `INVESTITURE_WINDOW_EDIT_CLOSED`.
- El cuerpo es `{ "start_date": "2026-10-01", "end_date": "2026-12-20" }`. Los dos días son inclusivos en la zona del Campo. Deben quedar dentro del año y el inicio no puede ser posterior al fin: `INVESTITURE_WINDOW_OUTSIDE_YEAR`, `INVESTITURE_WINDOW_START_AFTER_END`. Un día imposible (`2026-02-31`) es `INVESTITURE_WINDOW_DATE_INVALID`. Si el texto no tiene forma `YYYY-MM-DD`, el `I18nValidationPipe` responde HTTP 400 con `statusCode`, `message` y `error`, sin `code`.
- `can_edit` no significa permiso para autorizar. Las rutas del pipeline anterior responden 410 (fase 8) y no consultan esta ventana.
- Presentar y agregar personas usan el mismo predicado: abierto desde el primer día local hasta el último, inclusive. Autorizar todavía no tiene ruta. Esta ventana no inviste.

## Actualizacion 2026-10-01 (Pastores del distrito)

`GET` y `PATCH /api/v1/investiture-pastor-quota`. `GET` y `POST /api/v1/districts/:districtId/investiture-pastors`. `DELETE` de esa asignación por `userId`. `GET /api/v1/clubs/:clubId/investiture-authorizers`. `GET /api/v1/investiture-pastor-candidates?q=`.

- Sin fila, `slots` es 2 y `configured` es false. La lectura no crea la fila. `can_edit` es true solo para `super-admin`.
- Solo `super-admin` cambia el entero. El mismo tope vale para todos los distritos. No puede bajar de los pastores ya activos en algún distrito: `INVESTITURE_PASTOR_QUOTA_BELOW_ASSIGNMENTS`. Ese cambio y las altas o reactivaciones se coordinan en la misma transacción, también cuando todavía no hay fila de cupo. La lectura no toma ese candado ni inserta la fila.
- Asignan, dentro de su alcance, director y asistente del Campo y de la unión. `super-admin`, admin y división no asignan por esos roles. Un director de Campo no asigna el distrito de otro Campo. La unión sí asigna los distritos de sus Campos.
- Cada pastor de `investiture-pastors` e `investiture-authorizers` (y la respuesta de alta y baja) trae `user_name` y `email`: el panel no necesita otra consulta para mostrar quién es. `GET /api/v1/investiture-pastor-candidates?q=` busca a quién asignar para los roles que asignan (director y asistente de Campo o de unión; el listado `admin/users?role=` es solo de admin). `q` mínimo 3 caracteres y cada palabra de al menos 2 (si no, 400; `a b` es 400), sin distinguir mayúsculas, sobre nombre, apellidos y correo. Devuelve hasta 20 `{ user_id, user_name, email }` de cuentas activas con el rol global `pastor` **del territorio de quien busca**: director o asistente de Campo ven solo pastores de su Campo; de unión, los de los Campos de su unión. Un pastor sin Campo en su perfil no aparece. El alta sigue validando todo.
- El usuario asignado necesita el rol global `pastor`. Los dos cupos activos quedan con `can_authorize: true`. Un tercero recibe `INVESTITURE_PASTOR_QUOTA_FULL`. Quitar libera el cupo y deja `can_authorize` en false. Si después se le quita el rol global, la asignación sigue activa y sigue ocupando cupo. El listado la muestra con `can_authorize: false` y `role_missing: true`. Si su cuenta se elimina, la asignación también sigue activa y ocupando cupo, y el listado la muestra con `can_authorize: false` y `account_inactive: true`. En ambos casos no aparece en `investiture-authorizers`, no puede autorizar y no recibe correos de presentación ni recordatorios.
- Quién autoriza por un club se resuelve con la iglesia del club, no con `clubs.districlub_type_id` ni con un dato del usuario. `resolved_from` es `church`.
- Esta asignación no inviste, no rechaza y no pasa por `submit`, `club-approve`, `coordinator-approve`, `field-approve` ni `invest`.

## Actualizacion 2026-10-01 (Solicitud de investidura por autorización)

`POST /api/v1/club-sections/:sectionId/investiture-requests`. `GET` de esa ruta con `ecclesiastical_year_id`. `GET /api/v1/club-sections/:sectionId/investiture-requests/presentation-context?ecclesiastical_year_id=` (solo informativa: candidatos con `eligible`, `blocked_code`, `overall_progress` y `pending_person_id`, la ventana con `open_today` y `time_zone_invalid` (si es `true`, `open_today` viene en `false` porque la zona horaria del Campo es inválida y `present` la rechazará), `year_open` y `open_request_id`; las clases institucionales GM-02 y GM-03 no aparecen como candidatas; `present` vuelve a comprobar todo bajo candados). `POST /api/v1/investiture-requests/:requestId/people`. `DELETE .../people/:personId`. `PATCH .../dates`. Para autorizar: `GET /api/v1/investiture-requests?ecclesiastical_year_id=`, `GET /api/v1/investiture-requests/:requestId` y `POST .../resolutions`. Historial: `GET /api/v1/investiture-history` y `GET /api/v1/club-sections/:sectionId/investiture-history`. Anuario: `GET /api/v1/club-sections/:sectionId/investiture-yearbook`.

- La presentan el director, el secretario o el secretario-tesorero de esa sección y año. El subdirector recibe 403 `INVESTITURE_REQUEST_FORBIDDEN` también al leer, agregar, quitar y cambiar la fecha. `super-admin` lee una solicitud por id, con los `person_id` y los nombres, en la forma del autorizador (`rejection_reason` siempre `null`, sin el motivo humano), y puede cambiar la fecha. La lectura del autorizador y la de `super-admin` no dependen de que la zona horaria del Campo sea válida; presentar y resolver sí la rechazan con `INVESTITURE_REQUEST_TIME_ZONE_INVALID`. No presenta ni agrega. Como autorizador, lista (`GET /investiture-requests`, sin límite de territorio) y resuelve (`POST .../resolutions`) cualquier solicitud; `admin` y `assistant-admin` siguen con 403 `INVESTITURE_REQUEST_FORBIDDEN`. El motivo de cada rechazo (`reject[].reason`) va de 5 a 500 caracteres recortados; la misma regla vale en todas las colas de revisión (400 `errors.VALIDATION.reject_reason_length`).
- El día local fuera de la ventana impide presentar y agregar, aunque la fecha de investidura sea válida. Corregir la fecha de quienes ya están pendientes sí se puede con el día local fuera de la ventana, si el año sigue abierto y la fecha nueva entra en la ventana y en el año.
- Agregar con otra fecha no reescribe a quienes ya estaban. Cambiar fecha aplica una sola fecha a los pendientes seleccionados. Si uno ya no está pendiente, no cambia a ninguno.
- Aventureros y Conquistadores: una solicitud activa por persona. Guía Mayor, incluido quien ya está investido de GM y cursa otra clase, puede tener una activa por clase distinta. La clase cruzada se presenta en la sección del mismo club cuyo tipo coincide con la clase. La membresía puede seguir en la sección de Guía Mayor de ese club. La sección de GM no presenta la clase de Conquistadores, y un club distinto tampoco. Quien ya está `INVESTIDO` en esa clase, en este enrollment o en otro de la misma persona y clase y de cualquier `record_kind`, no entra: 409 `INVESTITURE_REQUEST_ALREADY_INVESTED`. El pendiente anterior de esa persona y clase queda `REMOVED` con `resolution_code` `ALREADY_INVESTED`. El alta de clase no cubre ese caso salvo Guía Mayor investida y la clase destino también investida. Un enrollment con `locked_for_validation` o en `SUBMITTED_FOR_VALIDATION`, `CLUB_APPROVED`, `COORDINATOR_APPROVED`, `FIELD_APPROVED` o `APPROVED` no se presenta ni se agrega: 409 `INVESTITURE_REQUEST_LEGACY_PIPELINE_ACTIVE`. `can_authorize` es false.
- Una clase de varios años conserva el enrollment del año de inicio. La duración se cuenta desde ese inicio hasta el año de la solicitud. El primer año no entra si falta la mínima. Si ya pasó la máxima, o el estado es `EXPIRED`, responde `INVESTITURE_DURATION_EXPIRED` y no reescribe el enrollment.
- Dos personas distintas presentadas a la vez quedan en una sola solicitud de esa sección y año. La lectura incluye a ambas. Agregar a una solicitud anterior, cuando ya hay otra con pendientes, responde `INVESTITURE_REQUEST_STALE`. Hay que volver a cargar el listado. No se mueven personas en silencio.
- Quitar deja `REMOVED` y libera solo el bloqueo de progreso de ese enrollment. Mientras sigue pendiente, puntaje, archivo, envío, aprobación y rechazo de ese enrollment responden `INVESTITURE_REQUEST_PROGRESS_LOCKED`. Otra clase de la misma persona no.
- Autorizan el pastor asignado al distrito de la iglesia del club, o `director-lf` y `assistant-lf` de ese Campo. `admin`, `super-admin`, unión, división y el directivo de sección no autorizan por esos cargos. Otro territorio recibe 403.
- `POST .../resolutions` acepta `invest` y `reject` en la misma llamada. El comentario puede ir vacío. El rechazo humano exige motivo. Quien dejó de cumplir queda rechazado por el sistema con el texto largo; los demás pueden quedar `INVESTIDO`. El resto de la solicitud sigue pendiente. Si ya hay otro `INVESTIDO` de esa persona y clase, la persona queda `REMOVED` con `ALREADY_INVESTED`, sin evento y sin el texto de falta de requisitos. Si el enrollment conserva `locked_for_validation` en true y no está en `FIELD_APPROVED`, queda `REMOVED` con `LEGACY_PIPELINE_ACTIVE`, tampoco con ese texto. Un `FIELD_APPROVED` que ya está en la solicitud lo escribe esta resolución, aunque el bloqueo siga activo: es el único escritor frente a `invest`. Si el estado del enrollment cambió dentro de la transacción, esa persona queda `REMOVED` y el resto de la llamada se confirma. `resolution_code` es `ALREADY_INVESTED` si el enrollment ya está `INVESTIDO`, `LEGACY_PIPELINE_ACTIVE` si sigue en la vía anterior, o `CONCURRENT_STATUS` en otro desajuste. No se escribe ese enrollment, no se emite su evento y no se usa el texto de falta de requisitos. La confirmación que sí coincide deja `locked_for_validation` en false.
- Se autoriza mientras el día local esté dentro de la ventana, hasta el último día. Una fecha del 1 de noviembre se puede autorizar el 10 de diciembre si ese día entra en la ventana. No hay plazo de siete días. Ampliar la ventana dentro del año reabre la resolución. Cambiar solo la fecha no. Con el año cerrado, o después de `end_date`, no autoriza.
- Si la decisión ya quedó confirmada, la siguiente recibe `INVESTITURE_REQUEST_ALREADY_RESOLVED`. Hay que volver a cargar la solicitud. Si la investidura quedó confirmada y faltó `class.completed`, el reintento lo recupera una sola vez mientras el calendario sigue abierto, y después responde el mismo 409. Si el año o la ventana ya cerraron, ese POST no lo entrega: lo hace una reconciliación que no vuelve a autorizar.
- El año, la ventana y la asignación del pastor se vuelven a comprobar dentro de la transacción, con el instante leído después de los candados. Si cambiaron mientras la llamada esperaba, no se confirma la investidura.
- El logro `class.completed` sale solo después de confirmar `INVESTIDO`, con una intención guardada en esa misma escritura. El identificador de la cola no es esa clave. Si la evaluación agota sus intentos, la reconciliación reintenta ese mismo trabajo; no abre otra fila. El panel de autorización todavía no está integrado. La app tampoco tiene la pantalla de presentar ni la del anuario. El cierre de año y esas lecturas están en el backend; la fase 7 quedó aceptada en local para continuar, no para desplegar. La vía club → coordinación → campo está apagada en el código de la rama `feat/investiture-legacy-shutdown` (fase 8, sin desplegar): sus rutas responden 410. Ver «Actualizacion 2026-10-09» arriba y `docs/features/validacion-investiduras.md`.
- `GET /api/v1/investiture-history` incluye el pendiente. La persona ve «En espera de autorización.», y si ya fue investida ve la fecha, la clase y el comentario. Un rechazo, venga de una persona o del sistema, sale como `REJECTED` y solo «Falta de requisitos para investidura». Esa respuesta no trae `rejection_reason`, `system_reason` ni el tipo de rechazo. La directiva sí ve el motivo humano y el texto largo. La lectura de la solicitud trae el nombre de la persona, la clase, la sección y quien decidió. En un rechazo del sistema ese nombre es «Sistema». Un pendiente cerrado por fin de año queda `CLOSED_YEAR`. El historial trae la clase y el año, sin «Falta de requisitos para investidura». No se abre otra solicitud en el año siguiente. Una alta que todavía espera el candado queda dentro de ese cierre, o se rechaza si el año ya está inactivo. Si la espera cruza la medianoche y termina la ventana o el año, tampoco queda `PENDING`. El corte también cierra pendientes de un club cuya transición ya terminó. El anuario lista la clase en la sección de su tipo, dentro del mismo club: una clase de Conquistadores no aparece en el anuario de Guías Mayores. No avisa y no inscribe solo.
- Al confirmar la presentación o un agregado, el backend guarda la intención del correo en esa transacción y prepara un correo por destinatario y por rol. La misma cuenta que es pastor y director del Campo recibe dos. Agregar lista solo a los nuevos. Quitar no manda correo. Volver a presentar los mismos enrollments abre otra operación. Recuperar no cambia la identidad de quien ya recibió el correo. Encolar no es entregar. El enlace del panel es `{ADMIN_PANEL_URL}/investiture-requests/{requestId}`. La pantalla del panel tiene que existir exactamente en `/investiture-requests/[requestId]`. Esta entrega no la crea. No hay que activar el correo de investidura en un entorno hasta que esa ruta exista. `INVESTITURE_EMAIL_ENABLED` sale apagado. `ADMIN_PANEL_URL` es obligatorio solo cuando ese interruptor está encendido, y tiene que ser un origen `http` o `https`. `EMAIL_ENABLED=true` no lo exige. El correo de presentación y de recordatorio solo sale si `INVESTITURE_EMAIL_ENABLED` y `EMAIL_ENABLED` están en `true`. Si falta uno, la fila queda `skipped` con `last_error` `investiture_email_disabled` y no sale al encender después el otro interruptor. Un job ya encolado se consulta otra vez antes de llamar al proveedor: si el correo ya no está habilitado, no se envía y la fila queda `skipped` con esa causa. La bandeja de resultados no depende de esos interruptores. Cada aparición de `/investiture-requests/` tiene que llevar origen absoluto; si falta, el envío falla antes de llamar al proveedor. Un Campo que falle al armar el recordatorio no cancela a los demás ni la entrega pendiente.
- La notificación de resultado va a la bandeja de la app, no por correo. La directiva de esa sección recibe como máximo dos: una de investidos y una de rechazados. La de rechazados junta el rechazo humano y el del sistema, nombra a cada persona y dice quién decidió, sin el motivo humano. La persona investida ve el texto alegre y, en su historial, el comentario. La rechazada ve solo «Falta de requisitos para investidura». El subdirector no recibe el aviso. Una clave única evita una segunda entrada si el acuse falla. Quien apaga `approvals` no la recibe. El push del resultado trae `data.type = "investiture_result"` para que la app navegue: `data.audience` es `person` (abre la clase `data.classId` de la persona) o `board` (abre la sección `data.sectionId` de la directiva); además `data.requestId` y `data.sectionId`. Todos los valores son cadenas. La bandeja no cambia: se enruta por `source` (`investiture:invested` o `investiture:rejected`).
- El recordatorio es correo el día programado, desde las 10:00 hasta las 23:59 en la zona del Campo. Si no hubo corrida a las 10:00, sale en la primera de ese mismo día, una sola vez, y no al día siguiente. Si la corrida de las 10:00 sí ocurrió, no hay envío tardío para quien se incorpora después. Un fallo se reintenta solo ese día local, con tope de 5 intentos de entrega, y el sexto no sale. Pastor: lunes, miércoles y viernes. Director y asistente del Campo: solo lunes. Un pastor sin el rol global no lo recibe. `admin` y `super-admin` no lo reciben por esos cargos. Con la ventana cerrada sigue y pide ampliarla. Sin fila de ventana, el primer envío y el reintento usan el mismo rango por defecto. Sin pendientes o con el año cerrado, no sale. Antes de cada llamada al proveedor se vuelve a leer el alcance, también si el contenido ya está congelado. Si el destinatario, el año o los pendientes ya no corresponden, o si solo queda autorizada una parte del contenido congelado, no se envía y no se cambia el cuerpo ni la clave. Ese cuerpo, su destino y su alcance salen de la misma instantánea con la que se armó el correo. Reintentar la misma ejecución no duplica el correo. Si el proveedor aceptó, el acuse local se pierde y el envío sigue permitido, el reintento usa el mismo contenido durante 24 horas. Después el aviso queda incierto y no se reenvía solo.

## Actualizacion 2026-09-21 (Bandeja institucional de certificados)

Guía Mayor Avanzado (`GM-02`) e Instructor (`GM-03`) no entran a la cola de Campo Local.

- El dueño envía `POST /api/v1/certificate-import-institutional-requests` con `class_id`, `file_id` de un archivo `CONFIRMED` y `completed_at` (`YYYY-MM-DD`).
- Consulta `GET /api/v1/certificate-import-institutional-requests` y el detalle por `requestId`. `APPROVED` significa validación institucional, no clase inscrita. `enrollment_created` viene siempre en `false`. El detalle incluye `batch_id` para pedir la URL firmada del comprobante.
- La bandeja admin es `GET/POST /api/v1/admin/certificate-import-institutional-requests`. Solo `super-admin`. Campo Local, admin genérico y Unión no deben mostrar esas acciones.
- Aprobar exige `expected_revision`. Si falta el periodo eclesiástico, la respuesta es `CERTIFICATE_IMPORT_YEAR_NOT_FOUND` y el documento no se rechaza por eso. Rechazar exige `reason`.
- El comprobante se ve con `GET /api/v1/certificate-bulk-imports/:batchId/files/:fileId/download` (`download_url`, vence en 15 minutos). No usar `file_url` como vista pública.
- El detalle de Campo Local incluye `class.asset_code`, `approval_blockers` y, cuando aplica, `operational_reconciliation` (`enrollment_id`, `modified_at`). Aprobar esa fila envía `reconcile_enrollment_id` y `expected_modified_at`. Sin ellos la respuesta es `CERTIFICATE_IMPORT_ENROLLMENT_RECONCILIATION_REQUIRED`. Un identificador ajeno es `CERTIFICATE_IMPORT_ENROLLMENT_MISMATCH`. Una versión vieja es `CERTIFICATE_IMPORT_ENROLLMENT_VERSION_CONFLICT`. La inscripción sigue operativa: se actualizan la investidura y su historial.
- `GM-01` sustituye la inscripción actual; no se conservan dos filas. Esa sustitución no usa `operational_reconciliation`.
- `GET /api/v1/users/:userId/classes` incluye `record_kind`, `course_open`, `certificate_proof` (`batch_id`, `file_id`) y `progress_archive`. Un certificado histórico llega con `course_open: false` y no calcula el checklist. El progreso previo va en `progress_archive`. La ficha no muestra `enrollment_date` como inicio de cursado. El comprobante se abre en el expediente del lote.
- Cada fila se decide sola. El lote no pasa a `PARTIALLY_APPROVED` por una decisión nueva. Ese estado queda para expedientes anteriores.
- `POST /certificate-bulk-imports/:batchId/process-ocr` encola la lectura de Google Vision (ADC local o proxy keyless, según `OCR_MODE`) para JPEG/PNG/WebP y PDF de **1–5 páginas**, máximo **10 MiB**. La app no lleva credenciales Vision ni parser PDF, y no cambia con el proxy: no hay endpoints públicos nuevos. `GOOGLE_VISION_API_KEY` ya no autentica el proveedor.
- Subida: crear borrador → presign → PUT R2 privado **sin Authorization ni redirects** → confirm → consultar lote. Mostrar el límite PDF antes de seleccionar/subir; backend valida el documento completo. Confirm rechaza HTTP400 con `message` exacto `CERTIFICATE_IMPORT_PDF_TOO_MANY_PAGES`, `CERTIFICATE_IMPORT_PDF_ENCRYPTED` o `CERTIFICATE_IMPORT_PDF_INVALID` (BadRequest legacy; no asumir `code`). Si la validación no obtiene turno (cola llena o espera de 2 s vencida) responde HTTP429 `CERTIFICATE_IMPORT_PDF_BUSY`: el archivo no quedó confirmado y se puede reintentar el mismo confirm, sin reintento automático del POST. Ese 429 no es `CERTIFICATE_IMPORT_OCR_UNAVAILABLE` (ese código queda para encolar OCR o para el worker BullMQ). Localizar esos cuatro códigos en la app: dividir/extraer ≤5 páginas, quitar protección, re-exportar PDF, o esperar unos segundos y reintentar. Si un backend entrega `code`, los mismos tres códigos se reconocen; conservar otros mensajes amigables. No pintar detalles del parser, rutas internas ni la representación de Dio/Exception.
- Encolar no significa lectura terminada. Sin Redis se recibe `CERTIFICATE_IMPORT_OCR_UNAVAILABLE` al llamar; ADC/auth, cuota y fallos/deadline/resultados PDF incompletos fallan **después en el worker**, sin `OCR_PROCESSED`. Desde 2026-10-12 el lote expone `ocr_state` y `ocr_error_code` (ver «Actualizacion 2026-10-13»); antes no existía un contrato público de estado de job. La app espera brevemente y abre revisión aunque OCR falle, permitiendo agregar/corregir filas con evidencia confirmada válida. Luego el miembro envía y el revisor autorizado decide: OCR no aprueba ni verifica autenticidad.
- Proxy OCR keyless: **aprobado en local, no desplegado** (no existe Cloud Run, Firestore ni el modo `remote` en Render). Con él, la app ve los mismos códigos de siempre. Un 429/5xx de plataforma sin sobre válido llega como `CERTIFICATE_IMPORT_OCR_UNAVAILABLE`, no como cuota; `CERTIFICATE_IMPORT_OCR_QUOTA` solo significa que se agotó la cuota diaria (400 páginas por entorno) o que Vision rechazó por cuota. Si un reintento coincide con una lectura aún vigente, o la ejecución queda incierta, llega `CERTIFICATE_IMPORT_OCR_FAILED` y se pasa a captura manual: no se debe reintentar la lectura desde la app. `CERTIFICATE_IMPORT_PDF_BUSY` (HTTP 429, solo `confirm`) se trata como "reintentar el mismo confirm", nunca como cuota OCR.
- [Runbook de lectura OCR, modos y rotación](../guides/google-vision-certificate-ocr.md) · [infraestructura de preproducción](../guides/ocr-proxy-preprod-infra.md).

---

## Actualizacion 2026-09-16 (Lista admin de usuarios: orden A–Z del conjunto)

`GET /api/v1/admin/users` ordena el conjunto filtrado **antes** de paginar.

- Query: `sortBy` (`name` \| `created_at`, default `name`) y `sortOrder` (`asc` \| `desc`, default `asc`). Valor fuera de enum → 400.
- Default: `name`, `paternal_last_name`, `maternal_last_name` (nulls last) + `user_id` asc. El panel debe enviar `sortBy=name&sortOrder=asc` y **no** reordenar solo la página actual.
- Comportamiento previo: `sortBy=created_at&sortOrder=desc`.
- Filtros existentes (`search`, `role`, `active`, `unionId`, `localFieldId`) no cambian. `role` sigue siendo OR entre rol global y rol de club.
- El Select de rol en `/dashboard/users` no lista todo el catálogo para cargos territoriales. Canon (`AdminUsersService.ROLE_HIERARCHY` + `role_category` CLUB): `admin`/`super-admin`/`assistant-admin` ven todos los roles; división ve unión hacia abajo; unión ve campo local hacia abajo (LF + T5 + club); campo local ve solo roles CLUB. `Todos los roles` omite `role` (listado territorial completo), no “todos los roles del sistema” como opciones. `meta.scope.type` se traduce (`LOCAL_FIELD` → Campo local / Local field / Champ local / Campo local); no se pinta el enum crudo.
- Columna Roles del listado: un badge por cargo (`Director`, `Secretario`, `Consejero`, `Miembro`), sin sección. El mismo cargo en varias secciones se colapsa a uno. `GET /admin/users` sigue enviando `club_assignments` (con sección) y `roles[]` aplanado; el panel no pinta la sección por ahora.

---

## Actualizacion 2026-09-09 (Inscripción anual por directiva)

La renovación anual **no** es autoinscripción del miembro. La directiva de la sección destino completa el trámite.

- `GET /api/v1/club-sections/:sectionId/annual-continuations` — no inscritos del año eclesiástico vigente (`page`, `limit`, `search`). Cada ítem: `{ user_id, name, base_section_id, ecclesiastical_year_id, annual_status, current_role, eligibility, blocked_reason, suggested_class }`. No es el roster exclusivo del año pasado. No usar `originYearId` ni `already_continued`.
- `POST` la misma ruta, body `{ user_ids }` (1–100 distintos). Respuesta `{ results: [{ user_id, outcome, club_section_id, ecclesiastical_year_id, enrollment_id, error_code }] }` con `enrolled|path_complete|already_enrolled|blocked|failed`. `enrollment_id` llega en `enrolled`. `path_complete` deja la membresía y no trae inscripción nueva: Guía Mayor ya es la última clase. En `already_enrolled` puede venir `null`; el cliente debe tratar el outcome, no exigir el id. Un cargo de director en otra sección no cuenta como inscrito aquí.
- Copy del banner de no inscrito: **«No inscrito este año. La directiva realiza tu inscripción»**. No hay CTA «Inscribirme».
- `POST /api/v1/users/:userId/membership/annual-enroll` está bloqueado mientras D01 esté pendiente: **403** `ANNUAL_ENROLL_REQUIRES_DIRECTIVE`, sin efectos. No convertirlo en `pending` de post-registro.
- D02 salto formativo AV→CQ / CQ→GM **cerrado** (R13–R14, spec 2026-09-16): la lista y el POST de continuaciones incluyen esos candidatos cuando hay edad, última clase cursada y sección destino activa. `ANNUAL_CLASS_POLICY_UNRESOLVED` queda para catálogo incompleto, edad insuficiente o sin sección destino. La última Guía Mayor no usa ese código. Guía Mayor multianual: dentro de los 3 años el POST conserva la misma inscripción (`enrolled` con el `enrollment_id` existente); investido responde `path_complete`; vencido sin investidura abre una inscripción nueva.
- Preelección de director N+1: `POST/GET/PATCH/DELETE /api/v1/clubs/:clubId/sections/:sectionId/director-designation`. POST exige `Idempotency-Key`. Reemplazo es **PATCH** `{ succession_id, version, successor_user_id }` (no PUT). Año de preelección no futuro → 400 `CLUB_DIRECTOR_PLAN_YEAR_INVALID`. Assignment/succession/update del año vigente siguen usando `CLUB_DIRECTOR_DESIGNATION_YEAR_INVALID`. Fila CRA `designated` legado no reconciliada: 409 `CLUB_DIRECTOR_DESIGNATED_UNRECONCILED`. Contrato canónico: `docs/api/ENDPOINTS-LIVE-REFERENCE.md`.

## Actualizacion 2026-09-03 (Cursado cruzado de Guía Mayor investido)

Un Guía Mayor ya investido (`GM-01`) puede inscribirse en **una** clase de Aventureros o Conquistadores que aún no tenga investida, en el mismo año eclesiástico:

- Usar `POST /api/v1/users/:userId/classes/enroll` (la app ya lo usa desde el sheet de inscripción).
- El backend marca `cross_type_enrollment = true` y no aplica el filtro de edad de post-registro.
- Sigue valiendo el tope de una clase Aventureros/Conquistadores activa (`CLASS_MAX_AVENTU_CONQUIS_ACTIVE`).
- Si no está investido y ya tiene otra clase activa: `403 CLASS_CROSS_TYPE_GM_REQUIRED`.
- Si esa clase ya está investida en su historial: `409 CLASS_ALREADY_INVESTED`.
- Admin: `GET /api/v1/admin/users/:userId` expone `current_operational_enrollment` (clase regular) y `current_cross_type_enrollment` (clase cruzada). Un par 1+1 no es conflicto.

## Actualizacion 2026-05-21 (Clases legacy y duración)

El contrato frontend para clases progresivas incorpora clases legacy y duración configurable:

- Admin debe enviar y leer en `/api/v1/admin/classes`: `available_from_year_id`, `available_until_year_id`, `min_duration_years`, `max_duration_years`.
- `available_until_year_id = null` significa sin expiración para nuevas inscripciones. No usar años sentinel.
- Mobile/Admin deben tratar `investiture_status = EXPIRED` como trayectoria histórica: mostrar progreso/registros, pero bloquear edición, subida de evidencias y envío a investidura.
- El proceso manual usa `POST /api/v1/admin/classes/enrollments/expire-overdue`; ejecutar primero con `{ dry_run: true }` y pedir confirmación antes de `{ dry_run: false }`.

## Actualizacion 2026-07-01 (Requisitos básico/avanzado/extra)

El contrato de clases separa requisitos evaluables por track:

- `classes.advanced_enabled` habilita la via avanzada de la clase; si esta en `false`, el frontend no debe exigir ni destacar requisitos `ADVANCED`.
- `class_sections.requirement_track` puede ser `BASIC`, `ADVANCED` o `EXTRA`.
- `GET /api/v1/users/:userId/classes` y `GET /api/v1/users/:userId/classes/:classId/progress` exponen `basic_progress`, `advanced_progress`, `extra_progress`, `investiture_eligibility` y `advanced_eligibility`.
- `overall_progress` y `percentage` representan progreso de investidura: requisitos `BASIC` obligatorios + `EXTRA` aplicables al contexto institucional del miembro. `ADVANCED` se muestra como avance/badge separado.
- En el detalle de progreso, `modules[].sections[]` ya llega filtrado a secciones aplicables para el enrollment resuelto e incluye `requirement_track`, `required_for_investiture` y `display_order`.
- Admin puede configurar secciones `EXTRA` con exactamente un owner institucional (`division_id`, `union_id` o `local_field_id`) y ventana opcional `available_from_year_id` / `available_until_year_id`.

## Actualizacion 2026-10-01 (Camporees vigentes e histórico)

La app pide `GET /api/v1/camporees?active=true&club_type_id=&limit=100`. El alcance de campo o unión sigue en el API. La pantalla principal muestra solo camporees con `end_date` de hoy en adelante. Los cerrados van a Histórico y el detalle se abre en consulta: asistentes, órdenes, eventos y puntajes, sin inscribir sección, altas, bajas, pedidos ni suministros.

## Actualizacion 2026-09-01 (Lista de camporees por tipo de sección)

La app móvil no debe mostrar camporees de otro ciclo JA cuando hay sección activa:

- `GET /api/v1/camporees?active=true&club_type_id=` con el `club_type_id` del grant activo (`1` Aventureros, `2` Conquistadores, `3` Guías Mayores).
- El backend recorta por `includes_adventurers` / `includes_pathfinders` / `includes_master_guides`. Un camporee con varios flags sigue saliendo para cada tipo incluido.
- Sin `club_type_id` (admin, o actor sin sección) el listado territorial no cambia.
- La app vuelve a filtrar en cliente con los mismos flags por si el API aún no recorta.

## Actualizacion 2026-07-02 (Camporee scoring móvil)

El flujo móvil de jueces de camporee consume scoring oficial por rúbricas:

- `GET /api/v1/camporee-judges/me/assignments` lista asignaciones del usuario autenticado e incluye `event_title`, `club_name` y `section_name` para pintar el club (no el id de sección). La app muestra para captura sólo las asignaciones activas donde `judge_role='primary'` y `can_submit_score=true`. Acceso rápido pinta el tile **Evaluar camporee** sólo si hay al menos una de esas asignaciones; loading/error ocultan el atajo.
- `GET /api/v1/local-camporees/:camporeeId/leaderboard` y `GET /api/v1/union-camporees/:camporeeId/leaderboard` (permiso `camporee_events:read`) alimentan la clasificación en el detalle del camporee, con la misma visibilidad que eventos. Scope por defecto: local. No hay un segundo tile de ranking en Acceso rápido (choca con ranking anual).
- `GET /api/v1/camporee-events/:eventId/rubrics` entrega criterios activos en `data`, el piso del evento en `min_points` y `scoring_opens_at` (`null` si el puntaje ya está abierto; con fecha futura la app muestra los criterios sin captura). La pantalla de captura muestra ese mínimo y, si es mayor que cero y la suma queda debajo, pinta el total oficial ya elevado. El POST sigue enviando exactamente un ítem por rúbrica con los puntos capturados.
- `POST /api/v1/camporee-events/:eventId/sections/:clubSectionId/scores` puede enviar `source` como intención de UI, pero el backend siempre deriva la fuente efectiva desde asignación, rol y scope. Un juez principal sin override explícito queda `judge_primary`; gestores LF/Unión quedan `manual_lf`; sólo admins globales permitidos quedan `admin_override`. El total se calcula desde `items[].awarded_points`. Para "club no se presentó", enviar `{ no_show: true, items: [], notes? }`.
- Para tolerar reintentos de red, la app debe generar un UUID por intento lógico y enviarlo como header `Idempotency-Key`; reutilizarlo sólo para reintentar exactamente el mismo target/payload. Sin header el endpoint sigue siendo compatible, pero no hay replay idempotente.
- El receipt devuelve `camporee_event_score_submission_id`, resultado oficial, `raw_awarded_points`, `minimum_adjustment_points`, totales oficiales, actor/timestamps, notas e ítems. `active=true` describe el estado al emitirse y permanece estable en replays aunque luego exista un override; no usarlo como consulta del estado actual. Mostrar el total oficial y conservar el detalle crudo como auditoría, no como campo editable.
- Antes de enviar una corrección manual contra un resultado existente, admin debe leer `active_result_id` en `GET /camporee-events/:eventId/scoring-targets`, enviarlo como `expected_active_result_id` y exigir un `notes.trim()` no vacío como motivo. Ante `400 CAMPOREE_SCORING_OVERRIDE_REASON_REQUIRED`, mantener el formulario; ante `409 CAMPOREE_SCORING_RESULT_STALE`, refrescar targets antes de volver a decidir.
- El backend ajusta automáticamente al `min_points` del evento cuando el total queda por debajo del mínimo configurado; si no hay mínimo, conserva el total enviado. Nunca permite superar el máximo por rúbrica/evento.
- `GET /api/v1/camporee-events/:eventId/sections/:clubSectionId/score` devuelve el resultado oficial activo o `data: null`. Si hay resultado, la app muestra los puntos por criterio, el total y `evaluator_name`, y no ofrece enviar otro puntaje.
- Una vez creado un resultado activo, el juez principal no puede reenviar ni editar; sólo gestores LF/Unión dentro de scope o admins globales autorizados pueden corregir. `camporee_events:update` sin esos roles no habilita la acción.
- Jueces `assistant` no ven acción de envío en app; quedan como apoyo/auditoría.
- El admin debe poblar el selector de roster con `GET /api/v1/local-camporees/:camporeeId/judge-candidates` o `GET /api/v1/union-camporees/:camporeeId/judge-candidates`, no con captura manual de UUID. El backend sólo acepta jueces 18+, pastores o Guías Mayores investidos.

## Actualizacion 2026-07-07 (Camporee staff, agenda y cierre de clubes)

El flujo administrativo de camporee separa personal operativo, agenda y scoring:

- Cargar personal del camporee:
  - `GET /api/v1/local-camporees/:camporeeId/staff`
  - `GET /api/v1/local-camporees/:camporeeId/staff-candidates`
  - `POST /api/v1/local-camporees/:camporeeId/staff`
  - equivalentes `union-camporees`.
- `staff-candidates` requiere `camporee_events:update` porque devuelve usuarios elegibles para una mutación.
- Editar/desactivar personal:
  - `PATCH /api/v1/camporee-staff/:staffMemberId`
  - `DELETE /api/v1/camporee-staff/:staffMemberId`
- Asignar personas a una actividad/agenda:
  - `GET /api/v1/camporee-events/:eventId/staff-assignments`
  - `PUT /api/v1/camporee-events/:eventId/staff-assignments`
  - roles válidos: `responsible`, `assistant`, `evaluator`, `support`.
- Para publicar un evento debe existir al menos un `responsible` activo. No se deben forzar roles de cocina/admin/apoyo en todos los eventos.
- Cerrar/reabrir inscripción de clubes:
  - `POST /api/v1/camporees/:camporeeId/club-registration/close|reopen`
  - `POST /api/v1/union-camporees/:camporeeId/club-registration/close|reopen`
- El admin expone esas acciones en el detalle (`/dashboard/campamentos/:id` y `/dashboard/campamentos/union/:id`) con permiso `camporee_events:update`. Close exige al menos una sección `registered`/`approved`. Reopen queda bloqueado si hay puntajes o asignaciones de jueces.
- El cierre congela secciones para scoring; las mutaciones de rúbricas, asignación de jueces y captura de puntaje oficial deben mostrar el gate si `club_registration_closed_at` está vacío.
- La inscripción de miembros sigue dependiendo de `member_registration_deadline`; no bloquear UI de miembros por cierre de clubes.

## Actualizacion 2026-07-10 (Lifecycle y timezone de camporees)

- En formularios de creación/edición, enviar `start_date`/`end_date` como `YYYY-MM-DD`; nunca convertirlas a medianoche ni enviar timestamp.
- `lat`/`long` son un par opcional. El admin los fija con el mapa (Google Maps, mismo `LocationPicker` que clubes); si no hay pin, omitir ambos. Sin coordenadas, la app no muestra preview de mapa.
- Para pintar esas fechas en UI, usar el prefijo de calendario `YYYY-MM-DD` (no `new Date("2026-08-21")` + TZ local, ni `DateTime.parse` + `toLocal()` en Flutter): Node y el browser discrepan y Next muestra overlay de hidratación; en México el 21 se vuelve 20.
- El formulario admin de camporee local carga campos con `GET /catalogs/local-fields` (vía `listLocalFieldsForTerritory`), no `GET /admin/local-fields` (ese endpoint es Global admin/super-admin). Un director-lf queda con su campo bloqueado. Un 403 de permiso no debe redirigir a `/login`.
- Ranking/puntajes: formatear con decimal ASCII y sin grouping ICU (espacio estrecho vs espacio). No usar `Intl.NumberFormat("es-MX")` en HTML SSR.
- Para apertura y deadlines enviar un ISO-8601 con `Z` u offset explícito. La apertura ausente significa que clubes pueden inscribirse inmediatamente.
- Capturar una zona IANA explícita (por ejemplo `America/Mexico_City`) cuando se confirme la sede: el backend la audita con el actor. Un PATCH sin `timezone` no borra esa verificación.
- La UI de clubes debe distinguir `not_open_yet`, `open`, `late_approval_required` y `manually_frozen`. Al estar `not_open_yet`, no ofrecer inscripción ni flujo de aprobación tardía; el deadline es inclusivo.

## Actualizacion 2026-08-12 (Órdenes de pago territoriales)

Contrato para admin y app. Rutas completas: `docs/api/ENDPOINTS-LIVE-REFERENCE.md` §field-payment-orders.

### Decidir qué flujo mostrar (app)

`GET /payment-orders/context` → `{ enabled, local_field_id, club_section_id, insurance_cycles[] }`. Con `enabled: false`, mostrar los flujos legacy (alta directa de seguro, register directo de camporee). Con `enabled: true`, la emisión de órdenes es la única vía; los endpoints legacy responden `403 FIELD_PAYMENT_ORDER_LEGACY_DISABLED`.

Mientras el contexto carga o falla, **no** mostrar el flujo legacy: el primer paint con `enabled: false` por default provoca un flash de “Seleccionar miembros” y un POST que el backend rechaza si el flag está ON. Loading → spinner; error → retry. Solo `enabled: true` redirige a emitir orden.

En la emisión de camporee, la lista de beneficiarios omite miembros ya inscritos (`registered` / `pending_approval` / `approved`). No pintar la lista hasta que esos IDs hayan cargado.

### Ciclo de vida de la orden

`ISSUED → PROOF_SUBMITTED → APPROVED` | `PROOF_REJECTED` (permite re-subir o cancelar) | `CANCELLED` | `EXPIRED` (lazy, default 15 días).

1. Emitir: `POST /insurance/payment-orders` (`insurance_cycle_config_id` + `beneficiary_user_ids[]`), `POST /camporees/:id/payment-orders` (camporee local) o `POST /union-camporees/:id/payment-orders` (camporee de unión, v1.1 — cobra el Campo Local del emisor; requiere que el LF participe en el camporee). Body en ambos casos de camporee: `beneficiary_user_ids[]`. Filtros de lista: `camporee_id` (local) / `union_camporee_id` (unión).
2. PDF: `GET /payment-orders/:id/document` (binario `application/pdf`; el Bearer va en el header, nunca en la URL).
3. Comprobante: `POST /payment-orders/:id/proof` multipart campo `file` (PDF/JPG/PNG ≤10 MB).
4. Revisión (admin): `GET /payment-orders/review-queue` → `POST /payment-orders/:id/approve|reject` (reject requiere `reason`). Approve materializa cobertura/inscripciones automáticamente. En camporee, el approve también escribe un `camporee_payments` de inscripción `approved` por beneficiario; la pestaña Pagos del admin debe mostrar ese cobro (y las órdenes `APPROVED` / `PROOF_SUBMITTED` del camporee) en el badge y en movimientos, sin doble conteo.

### Montos

`unit_cost_centavos` y `total_centavos` son enteros en centavos MXN. Los ciclos de seguro (`insurance_cycles[].unit_cost`) llegan como decimal en pesos (string) — convertir a centavos en cliente.

### Errores de dominio

Envelope estándar con `code` `FIELD_PAYMENT_ORDER_*` (i18n en los 4 locales de app/admin). Claves frecuentes: `FLAG_DISABLED`, `LEGACY_DISABLED`, `DUPLICATE_BENEFICIARY`, `ELIGIBILITY_FAILED`, `COST_NOT_CONFIGURED`, `EXPIRED`, `MAKER_CHECKER`, `INVALID_TRANSITION`.

## Actualizacion 2026-08-25 (Pedidos de mercancía de camporee)

Contrato para admin y app. Rutas: `docs/api/ENDPOINTS-LIVE-REFERENCE.md` §camporee orders. Feature: `docs/features/camporee-orders.md`.

Integrado en `development` (`src/camporee-orders`, migración `20260824190000_camporee_orders`). Distinguir siempre de `/payment-orders` (inscripción/seguro).

### Settings (no hay GET dedicado)

- Lectura: `GET /camporees/:id` o `GET /camporees/union/:id` (`orders_enabled`, `orders_opens_at`, `orders_deadline`) y `GET /camporees/:id/order-offerings` / `GET /union-camporees/:id/order-offerings` (`settings` + `items`).
- Escritura de ventana: `PATCH .../orders-settings`. `orders_enabled` default `false` oculta CTA y rechaza emisión (`CAMPOREE_ORDERS_DISABLED`).
- Ofertas: `PUT .../order-offerings` con `{ items: [{ product_id, price_centavos, sort_order? }] }`.

### Emisión (app; no impersonar desde admin)

Cuerpo: `{ "lines": [{ "camporee_member_id", "offering_id", "option_id?", "qty" }] }`. El cliente **no** envía precio, total, `club_id`, `club_section_id` ni `local_field_id`. Header opcional `Idempotency-Key` (UUID). Solo inscritos `registered|approved` de la misma sección.

### Ciclo del pedido

`ISSUED → PROOF_SUBMITTED → PAID → DELIVERED`, con `PROOF_REJECTED`, `CANCELLED`, `EXPIRED` y excepción `POST .../authorize-without-proof` (motivo obligatorio; roles LF). Proof: multipart `file`, JPG/PNG/WebP/PDF ≤10 MB. Maker-checker en approve. `DELIVERED` es LF → sección; el director marca `POST .../lines/:lineId/deliver-to-member`. Admin visualiza `distribution_status`; no llama esa ruta.

### Pagos pendientes

`GET /payment-obligations/pending?camporee_id=` o `union_camporee_id=` (mutuamente exclusivos). Tres fuentes, filas separadas: `FIELD_PAYMENT_ORDER`, `MATERIAL_ORDER`, `CAMPOREE_ORDER`. No fusionar folios.

### Montos y errores

`total_centavos` / `unit_price_centavos` / `line_total_centavos` son enteros MXN. Códigos `CAMPOREE_ORDER_*` / `CAMPOREE_ORDERS_*`. El i18n backend `errors.json` puede no tener las claves; admin/app llevan copy local.

## Actualizacion 2026-08-11 (Motor de certificaciones configurables)

Contrato mínimo para admin y app móvil. Fuente de verdad de rutas: `docs/api/ENDPOINTS-LIVE-REFERENCE.md` §certifications.

### Identificación de inscripción en paths

- **Participante (inscripción y progreso):** `/users/:userId/certifications/:certificationId/...`.
- **Participante (requisitos, evidencias y cierre):** `/users/:userId/certification-enrollments/:enrollmentId/...`.
- **Revisión final:** la bandeja y acciones de cierre usan `:enrollmentId` porque operan sobre filas de `users_certifications`.

### Envelope de respuesta

```json
{ "status": "success", "data": { /* payload */ } }
```

Listados paginados del catálogo añaden `meta`. Errores de dominio incluyen `code` (`CERT_*`) traducible vía i18n.

### Tipos de componente (`certification_component_type_enum`)

| Tipo | Campo en borrador | Notas |
| --- | --- | --- |
| `TEXT_RESPONSE` | `text_value` | Texto libre |
| `FILE_EVIDENCE` | presign → confirm | JPEG/PNG/WebP/PDF, máx. 10 MiB |
| `LINKED_HONOR` | `linked_user_honor_id` | Debe pertenecer al usuario |
| `LINKED_ACTIVITY` | `linked_activity_id` | Actividad del usuario |
| `ATTESTATION` | `attestation_confirmed: boolean` | Confirmación explícita |
| `AUTO_VALIDATION` | — | Evaluado en servidor al enviar |

### Flujo de evidencia (participante)

1. `POST .../evidences/presign` con `component_id`, `file_name`, `mime_type`, `file_size` → `{ upload_url, evidence_id, object_key, expires_in }`.
2. Subir bytes a `upload_url` (PUT directo a R2).
3. `POST .../evidences/confirm` con `evidence_id` → estado `CONFIRMED`.

Comprobante de junta repite el mismo patrón en `/closeout-evidence/presign|confirm`.

### Concurrencia

`submit`, `approve` y `request-changes` envían `lock_version` (entero de `users_certifications`). Ante `409 CERT_CONCURRENT_UPDATE`, refrescar progreso y reintentar.

### Deprecación legacy

`PATCH /certifications/users/:userId/certifications/:certificationId/progress` sigue disponible solo para inscripciones **sin** `certification_version_id`. Inscripciones del motor versionado reciben `410 CERT_LEGACY_ENDPOINT_DEPRECATED`.

## Actualizacion 2026-02-17 (Admin Panel)

Se agrego validacion operativa para frontend admin mediante smoke E2E en `sacdia-admin/scripts/e2e-smoke.mjs`.

Comandos de referencia:

```bash
# Smoke autenticado
set -a; source .env.e2e.local; set +a; pnpm test:e2e:smoke

# Smoke con create/edit opcional
set -a; source .env.e2e.local; set +a; E2E_ENABLE_WRITE=1 pnpm test:e2e:smoke
```

Notas operativas:
- El runner maneja fallback de conectividad `localhost -> 127.0.0.1` para entornos IPv4/IPv6.
- Si un endpoint no esta publicado o hay rate-limit (429), reporta degradacion sin bloquear toda la corrida.

## Setup Inicial

### Next.js Admin Panel

**Instalar dependencias**:

```bash
pnpm add axios @tanstack/react-query
```

> No usar SDKs externos de autenticación en el frontend. El admin consume la API SACDIA; la sesión vive en cookies HTTP-only gestionadas por rutas same-origin de Next.js y el backend valida JWT con `JwtAuthGuard`.

**Cliente API vigente**:

```typescript
// src/lib/api/client.ts
import axios from 'axios';

export const API_BASE_URL = process.env.NEXT_PUBLIC_API_URL?.trim()
  ?? 'http://localhost:3000/api/v1';

const apiClient = axios.create({
  baseURL: API_BASE_URL,
  withCredentials: true,
  headers: { Accept: 'application/json' },
});

async function getClientAuthToken() {
  const res = await fetch('/api/auth/token', { credentials: 'include' });
  if (!res.ok) return null;
  const body = await res.json();
  return typeof body.token === 'string' ? body.token : null;
}

apiClient.interceptors.request.use(async (config) => {
  const token = await getClientAuthToken();
  if (token && !config.headers.Authorization) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

apiClient.interceptors.response.use(undefined, async (error) => {
  if (error.response?.status === 401) {
    const refresh = await fetch('/api/auth/refresh', {
      method: 'POST',
      credentials: 'include',
      headers: { Accept: 'application/json' },
    });
    if (refresh.ok) {
      const body = await refresh.json();
      error.config.headers.Authorization = `Bearer ${body.token}`;
      return apiClient.request(error.config);
    }
  }
  throw error;
});

export { apiClient };
```

---

### Flutter Mobile App

**Dependencias** (`pubspec.yaml`):

```yaml
dependencies:
  dio: ^5.4.0
  flutter_secure_storage: ^9.0.0
  url_launcher: ^6.2.0
```

**Cliente API vigente**:

```dart
// lib/core/network/dio_client.dart
final dio = Dio(BaseOptions(
  baseUrl: AppConstants.baseUrl, // incluye /api/v1
  headers: {
    'Content-Type': 'application/json',
    'Accept': 'application/json',
  },
));

dio.interceptors.addAll([
  LoggerInterceptor(),
  AuthInterceptor(dio: dio), // adjunta Bearer y refresca en 401
  ErrorInterceptor(),
]);
```

El token se lee desde `FlutterSecureStorage` (`AppConstants.tokenKey`) y se envía como `Authorization: Bearer <token>`. El refresh reactivo usa `POST /auth/refresh` y reintenta la request original una sola vez.

---

## Autenticación

### 1. Login con Email/Password

**Next.js**:

```typescript
// src/lib/auth/actions.ts
'use server';

import { apiRequest } from '@/lib/api/client';
import { setAuthCookies } from '@/lib/auth/session';

export async function loginAction(email: string, password: string) {
  const response = await apiRequest('/auth/login', {
    method: 'POST',
    body: { email, password },
  });

  await setAuthCookies(response.data);
  return response.data.user;
}
```

**Flutter**:

```dart
Future<UserModel> login(String email, String password) async {
  final response = await dio.post('/auth/login', data: {
    'email': email,
    'password': password,
  });

  final data = response.data['data'] as Map<String, dynamic>;
  await secureStorage.write(AppConstants.tokenKey, data['accessToken']);
  await secureStorage.write(AppConstants.refreshTokenKey, data['refreshToken']);

  return UserModel.fromJson(data['user'] as Map<String, dynamic>);
}
```

---

### 2. OAuth con Google/Apple

El proveedor lo inicia el backend sobre Better Auth. El frontend no llama SDKs de autenticación externos.

**Flujo móvil**:

1. `GET /auth/oauth/{provider}` devuelve una URL de autorización.
2. La app abre esa URL con `url_launcher`.
3. Better Auth redirige al deep link `io.sacdia.app://auth/callback?session_token=...&provider=...`.
4. La app llama `POST /auth/oauth/callback` con `{ session_token, provider }`.
5. El backend devuelve el JWT interno de SACDIA y la app lo persiste en secure storage.

```dart
final urlResponse = await dio.get('/auth/oauth/google');
await launchUrl(Uri.parse(urlResponse.data['data']?['url'] ?? urlResponse.data['url']));

final callback = await dio.post('/auth/oauth/callback', data: {
  'session_token': sessionToken,
  'provider': 'google',
});

final data = callback.data['data'] as Map<String, dynamic>;
await secureStorage.write(AppConstants.tokenKey, data['accessToken']);
```

---

### 3. Verificar Autenticación

**Next.js**:

- Server components y server actions deben leer cookies HTTP-only con helpers de `src/lib/auth/session.ts`.
- Client components consumen `/api/auth/me` y `/api/auth/token` same-origin; no deben acceder directamente a cookies sensibles.
- Las rutas protegidas deben redirigir a `/login` cuando no hay sesión válida o el usuario no tiene rol admin.

**Flutter**:

- `AuthNotifier` valida el estado inicial con `/auth/me`.
- `AuthInterceptor` adjunta Bearer en cada request autenticada.
- Un 401 fuera de endpoints públicos dispara refresh; si falla, limpia tokens y expira la sesión local.

---

## Consumo de Endpoints

### Pattern Recomendado: API Service Layer

**Next.js** (con TanStack Query):

```typescript
// Ejemplo ilustrativo (no existe en sacdia-admin; ver src/lib/api/*.ts)
import { useMutation, useQuery, useQueryClient } from '@tanstack/react-query';
import { apiClient } from '../client';

export interface Club {
  club_id: number;
  name: string;
  local_field_id: number;
  club_types?: { club_type_id: number; name: string };
  active: boolean;
}

async function fetchClubs() {
  const response = await apiClient.get('/clubs');
  return response.data.data as Club[];
}

export function useClubs() {
  return useQuery({
    queryKey: ['clubs'],
    queryFn: fetchClubs,
  });
}

export async function createClub(clubData: Partial<Club>) {
  const response = await apiClient.post('/clubs', clubData);
  return response.data;
}

export function useCreateClub() {
  const queryClient = useQueryClient();
  return useMutation({
    mutationFn: createClub,
    onSuccess: () => queryClient.invalidateQueries({ queryKey: ['clubs'] }),
  });
}

export async function updateClub(clubId: number, clubData: Partial<Club>) {
  const response = await apiClient.patch(`/clubs/${clubId}`, clubData);
  return response.data;
}

export async function deleteClub(clubId: number) {
  const response = await apiClient.delete(`/clubs/${clubId}`);
  return response.data;
}
```

**Uso en componente**:

```typescript
// app/dashboard/clubs/page.tsx
'use client';

import { useClubs, createClub } from '@/lib/api/services/clubs.service';
import { useState } from 'react';

export default function ClubsPage() {
  const { clubs, isLoading, isError, mutate } = useClubs();
  const [isCreating, setIsCreating] = useState(false);

  const handleCreate = async (data: any) => {
    setIsCreating(true);
    try {
      await createClub(data);
      mutate(); // Revalidar lista
      toast.success('Club creado exitosamente');
    } catch (error) {
      toast.error('Error al crear club');
    } finally {
      setIsCreating(false);
    }
  };

  if (isLoading) return <Spinner />;
  if (isError) return <ErrorMessage />;

  return (
    <div>
      <h1>Clubs</h1>
      <ClubList clubs={clubs} />
      <CreateClubForm onSubmit={handleCreate} isLoading={isCreating} />
    </div>
  );
}
```

---

**Flutter** (con Dio + Riverpod):

```dart
// lib/features/clubs/data/datasources/clubs_remote_datasource.dart
class ClubsRemoteDataSource {
  final Dio dio;

  Future<List<ClubModel>> getClubs() async {
    try {
      final response = await dio.get('/clubs');
      final data = response.data['data'] as List;
      return data.map((json) => ClubModel.fromJson(json)).toList();
    } on DioException catch (e) {
      throw ServerException(e.message ?? 'Error fetching clubs');
    }
  }

  Future<ClubModel> createClub(ClubModel club) async {
    try {
      final response = await dio.post('/clubs', data: club.toJson());
      return ClubModel.fromJson(response.data['data']);
    } on DioException catch (e) {
      throw ServerException(e.message ?? 'Error creating club');
    }
  }
}

// lib/features/clubs/domain/usecases/get_clubs.dart
class GetClubs {
  final ClubsRepository repository;

  Future<Either<Failure, List<Club>>> call() async {
    return await repository.getClubs();
  }
}

// lib/features/clubs/presentation/providers/clubs_provider.dart
final clubsProvider = FutureProvider<List<Club>>((ref) async {
  final useCase = ref.read(getClubsUseCaseProvider);
  final result = await useCase();

  return result.fold(
    (failure) => throw Exception(failure.message),
    (clubs) => clubs,
  );
});
```

**Uso en widget**:

```dart
// lib/features/clubs/presentation/pages/clubs_page.dart
class ClubsPage extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final clubsAsync = ref.watch(clubsProvider);

    return Scaffold(
      appBar: AppBar(title: Text('Clubs')),
      body: clubsAsync.when(
        data: (clubs) => ClubsList(clubs: clubs),
        loading: () => CircularProgressIndicator(),
        error: (error, stack) => ErrorWidget(error.toString()),
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: () => Navigator.pushNamed(context, '/clubs/create'),
        child: Icon(Icons.add),
      ),
    );
  }
}
```

---

## Manejo de Errores

### Estructura de Errores de la API

```typescript
// Error Response Format
interface ApiError {
  status: 'error';
  statusCode: number;
  message: string;
  error?: string;
  details?: any;
}
```

### Códigos HTTP Comunes

| Código | Significado | Acción Recomendada |
|--------|-------------|-------------------|
| 200 | OK | Procesar respuesta exitosa |
| 201 | Created | Recurso creado exitosamente |
| 400 | Bad Request | Validar datos de entrada |
| 401 | Unauthorized | Refrescar token o redirigir a login |
| 403 | Forbidden | Usuario sin permisos. En `sacdia-admin`, no ofrecer la entrada de UI (sidebar/paleta) ni disparar el API; mostrar estado de sin permiso en la ruta si llega por URL directa. El cliente Axios no redirige a `/login` ni limpia el token en 403: eso es permiso denegado, no sesión caducada. |
| 404 | Not Found | Recurso no existe, manejar caso |
| 409 | Conflict | Duplicado, mostrar mensaje específico |
| 422 | Validation Error | Mostrar errores de validación |
| 429 | Too Many Requests | Rate limit, esperar y reintentar |
| 500 | Server Error | Error de servidor, reintentar o contactar soporte |

---

### Next.js Error Handler

```typescript
// lib/api/error-handler.ts
import { AxiosError } from 'axios';
import { toast } from 'sonner';

export function handleApiError(error: unknown) {
  if (error instanceof AxiosError) {
    const statusCode = error.response?.status;
    const message = error.response?.data?.message || error.message;

    switch (statusCode) {
      case 400:
        toast.error(`Datos inválidos: ${message}`);
        break;
      case 401:
        toast.error('Sesión expirada. Por favor inicia sesión nuevamente.');
        window.location.href = '/login';
        break;
      case 403:
        toast.error('No tienes permisos para realizar esta acción.');
        break;
      case 404:
        toast.error('Recurso no encontrado.');
        break;
      case 409:
        toast.error(`Conflicto: ${message}`);
        break;
      case 422:
        // Errores de validación específicos
        const details = error.response?.data?.details;
        if (details && Array.isArray(details)) {
          details.forEach((err: any) => {
            toast.error(`${err.field}: ${err.message}`);
          });
        } else {
          toast.error(message);
        }
        break;
      case 429:
        toast.error('Demasiadas peticiones. Por favor espera un momento.');
        break;
      case 500:
      default:
        toast.error('Error del servidor. Por favor intenta nuevamente.');
        break;
    }
  } else {
    toast.error('Error inesperado. Por favor intenta nuevamente.');
  }
}

// Uso
try {
  await createClub(data);
} catch (error) {
  handleApiError(error);
}
```

---

### Flutter Error Handler

```dart
// lib/core/errors/error_handler.dart
class ErrorHandler {
  static String getMessage(dynamic error) {
    if (error is DioException) {
      switch (error.response?.statusCode) {
        case 400:
          return error.response?.data['message'] ?? 'Datos inválidos';
        case 401:
          return 'Sesión expirada. Por favor inicia sesión nuevamente.';
        case 403:
          return 'No tienes permisos para realizar esta acción.';
        case 404:
          return 'Recurso no encontrado.';
        case 409:
          return error.response?.data['message'] ?? 'Conflicto';
        case 422:
          // Mostrar errores de validación
          final details = error.response?.data['details'];
          if (details is List) {
            return details.map((e) => e['message']).join('\n');
          }
          return error.response?.data['message'] ?? 'Error de validación';
        case 429:
          return 'Demasiadas peticiones. Por favor espera un momento.';
        case 500:
        default:
          return 'Error del servidor. Por favor intenta nuevamente.';
      }
    }
    return 'Error inesperado. Por favor intenta nuevamente.';
  }

  static void show(BuildContext context, dynamic error) {
    ScaffoldMessenger.of(context).showSnackBar(
      SnackBar(
        content: Text(getMessage(error)),
        backgroundColor: Colors.red,
      ),
    );
  }
}

// Uso
try {
  await createClub(club);
} catch (error) {
  ErrorHandler.show(context, error);
}
```

---

## Ejemplos por Módulo

### Módulo: Perfil de Salud (baseline activo)

El baseline health activo para frontend queda limitado a `allergies` + `diseases` + `medicines` como sub-recursos sensibles de `user`.

Rutas canónicas verificadas:

```http
GET /api/v1/users/:userId/allergies
GET /api/v1/users/:userId/diseases
GET /api/v1/users/:userId/medicines
PUT /api/v1/users/:userId/allergies
PUT /api/v1/users/:userId/diseases
PUT /api/v1/users/:userId/medicines
DELETE /api/v1/users/:userId/allergies/:allergyId
DELETE /api/v1/users/:userId/diseases/:diseaseId
DELETE /api/v1/users/:userId/medicines/:medicineId
```

Contrato de integración:

- Son rutas `user` sensibles con modelo owner-or-global.
- `GET` requiere JWT y `users:read_detail`; `PUT` y `DELETE` por item requieren `users:update`.
- Self-service depende de ownership sobre `userId`; para terceros solo cuenta permiso global suficiente resuelto por backend.
- Clientes no deben derivar acceso a health de terceros desde contexto de club o `active_assignment`.
- La respuesta exitosa siempre usa envelope `{ status: 'success', data: [...] }`.
- En `GET`, `data` llega como lista plana:
  - alergias: `{ allergy_id, name, other_text, severity }`
  - enfermedades: `{ disease_id, name, since_year }`
  - medicamentos: `{ medicine_id, name, other_text, dose }`
- Entrada «Otra» / «Otro» (`is_other: true` en `GET /catalogs/allergies|medicines`; una por catálogo, al final de la lista; sacdia-backend #766): la persona escribe lo que falta en el catálogo. En el `PUT` esa entrada lleva `other_text` (hasta 120 caracteres; varias van separadas por comas) y en el `GET` ese texto llega como `name`. Sin texto responde 400 `USER_HEALTH_OTHER_TEXT_REQUIRED`; un cliente que manda solo el `id` de una entrada ya activa conserva el texto guardado. En las demás entradas `other_text` se ignora.
- Si el usuario existe pero no tiene selecciones activas, backend responde `200` con `data: []`.
- Frontend NO debe convertir `404` en lista vacía: `404` significa que el usuario no existe y debe tratarse como error real.
- `PUT` reemplaza el conjunto activo completo.
- `DELETE` por item desactiva logicamente una seleccion puntual ya activa.

Ejemplo Flutter:

```dart
final response = await dio.get('/users/$userId/allergies');
final items = (response.data['data'] as List<dynamic>)
    .map((json) => AllergyModel.fromJson(json as Map<String, dynamic>))
    .toList();
```

### Módulo: Rutas sensibles de usuario

Para `/api/v1/users/:userId/...` en superficies sensibles verificadas (`allergies`, `diseases`, `emergency-contacts`, `legal-representative`, `profile-picture`, `post-registration`, `age`, `requires-legal-representative`):

- frontend no debe interpretar estas rutas como mero "JWT-only";
- self-service depende de ownership sobre `userId`;
- `PATCH /users/:userId` y `POST`/`DELETE /users/:userId/profile-picture` invalidan el caché de autorización del usuario (sacdia-backend #667): el siguiente `GET /auth/me` ya devuelve el nombre, las fechas y la foto nuevos. La app llama a `DELETE .../profile-picture` desde la hoja de foto de Editar perfil y, tras guardar, refresca al usuario con `refreshCurrentUser` en vez de invalidarlo;
- acceso sobre terceros requiere permiso global resuelto (`users:read_detail` o `users:update_profile`, o el permiso fino de familia). Sunset del OR `users:*`: `2027-03-31`;
- no introducir gating fino por salud/legal/contactos porque el backend todavía no expone permisos separados para esas categorías.

Límites transitorios que deben quedar explícitos:

- GAP FORMAL: no existe tier RBAC separado para datos médicos, legales o de emergencia;
- politica cliente opcion C cerrada:
  - admin puede reflejar `process-state` / `administrative completion` de terceros con autorizacion global resuelta explicita;
  - `GET /post-registration/status` de terceros debe tratarse como estado administrativo mínimo, sin feedback guiado extra como `nextStep`;
  - `POST /post-registration/step-{1,2,3}/complete` de terceros debe esperar respuesta administrativa mínima del backend, sin razones sensibles detalladas;
  - mobile y admin no deben exponer ni editar datos sensibles enviados por usuario de terceros solo por `users:update` genérico;
  - clientes deben seguir la autorizacion resuelta del backend y no inventar permisos implicitos desde contexto de club o roles legacy.

### Validacion transversal final (Batch 3)

Checklist final de consistencia para frontend:

- el alcance territorial operativo es rol-primero (`authorization.grants.global_roles` antes de `effective.scope.global.local_field`); un director de unión con campo de casa no se bloquea a un solo campo. El panel usa `listLocalFieldsForTerritory` y no `GET /admin/local-fields` para filtros de clubes, inventario de materiales, pagos y entrega. `GET /clubs` recorta si el JWT es territorial. `GET /catalogs` geográfico (países, uniones, campos, distritos, iglesias) recorta al país del actor territorial; sin rol territorial (post-registro) el directorio sigue completo. Listar clubs de un campo de otro territorio sigue 403. `GET /materials/config/all` recorta al territorio;
- `sacdia-admin` debe seguir usando `authorization.effective.permissions` para gating operativo y `authorization.grants` para contexto y detalle;
- el layout del dashboard revalida el screen catalog (`sacdia-admin/src/lib/auth/screen-catalog/`); una URL directa sin permiso no debe cargar la pagina;
- el `viewAny` de cada hoja del sidebar es el permiso (y `@GlobalRoles` si aplica) del GET o acción principal de esa pantalla, no un OR de claves parientes; hojas sin mapa se ocultan;
- URL de dashboard no mapeada (ni sidebar ni aliases de `require-page-access`) se deniega; aliases cubren materials/request, materials/config, rbac/user-permissions, coming-soon, v2 y hubs de configuration/annual-folders;
- mutar catalogo o matriz RBAC queda en `super-admin`; en catálogos, `admin` / `assistant-admin` crean y editan, pero desactivar y reactivar (por `DELETE` o por `PATCH { active }`) exige el permiso de borrar del recurso: 403 `ADMIN_CATALOG_STATUS_FORBIDDEN` si falta. Los 409 de uso traen `data.count` y los de reactivación bajo padre inactivo `ADMIN_CATALOG_PARENT_INACTIVE`; el panel los muestra en un diálogo bloqueado (sacdia-backend #759, sacdia-admin #371);
- si un endpoint admin combina `@GlobalRoles('admin', 'super-admin')` con un permiso amplio (`catalogs:read`, `users:read`, `countries:read`), el panel no debe mostrar esa pantalla ni llamar al API solo porque el permiso existe; el rol global también tiene que coincidir (`assistant-admin` entra al panel por `ALLOWED_ADMIN_ROLES` y el alias `admin ↔ assistant-admin` de `GlobalRolesGuard`);
- `sacdia-app` pinta la ficha del club con `clubs:update` (director, deputy-director, secretary, secretary-treasurer) y unidades con `units:create` / `units:update` / `units:delete`;
- `sacdia-app` debe separar `administrative completion` de acceso a datos sensibles: `users:update` no alcanza por si solo para salud/contactos/legal de terceros;
- ni admin ni mobile deben crear permisos frontend nuevos para cerrar el `GAP FORMAL`;
- la UX sobre terceros debe limitarse a la política mínima documentada y degradar el resto, aun cuando el actor tenga `users:update`.

### Módulo: Actividades

**Listar actividades del club**:

```typescript
// Next.js
export function useClubActivities(clubId: number, filters?: {
  clubTypeId?: number;
  active?: boolean;
  activityType?: string;
  seriesId?: number;
}) {
  const query = new URLSearchParams(filters as any).toString();
  const url = `/clubs/${clubId}/activities${query ? `?${query}` : ''}`;

  return useQuery({
    queryKey: ['club-activities', clubId, filters],
    queryFn: async () => (await apiClient.get(url)).data,
  });
}

// Uso
const { data, isLoading } = useClubActivities(5, {
  clubTypeId: 2,
  active: true,
  activityType: 'meeting'
});
```

```dart
// Flutter
Future<List<Activity>> getClubActivities(
  int clubId, {
  int? clubTypeId,
  bool? active,
  String? activityType,
}) async {
  final queryParams = <String, dynamic>{
    if (clubTypeId != null) 'clubTypeId': clubTypeId,
    if (active != null) 'active': active,
    if (activityType != null) 'activityType': activityType,
  };

  final response = await dio.get(
    '/clubs/$clubId/activities',
    queryParameters: queryParams,
  );

  return (response.data['data'] as List)
      .map((json) => Activity.fromJson(json))
      .toList();
}
```

**Registrar asistencia**:

```typescript
// Next.js
export async function registerAttendance(
  activityId: number,
  userId: string
) {
  const response = await apiClient.post(
    `/activities/${activityId}/attendance`,
    { user_id: userId }
  );
  return response.data;
}
```

```dart
// Flutter
Future<Attendance> registerAttendance(int activityId, String userId) async {
  final response = await dio.post(
    '/activities/$activityId/attendance',
    data: {'user_id': userId},
  );
  return Attendance.fromJson(response.data['data']);
}
```

**Actividad virtual** (`platform = 1`): no usar QR para asistencia.

- `GET /activities/:activityId/rsvp` — `{ status: "going" | "not_going" | null, eligible }`.
- `PUT /activities/:activityId/rsvp` body `{ status }`. Intención del miembro. No escribe `attendees` ni emite `activity.attended`.
- `GET /activities/:activityId/attendance-roster` — todos los miembros activos de las secciones, con `rsvp` y `confirmed`. Funciona en cualquier modalidad: la app lo usa también para marcar a mano en presencial e híbrido. `rsvp` solo trae valor en virtual.
- La confirmación real sigue en `POST /activities/:activityId/attendance` con `{ user_ids }` (UUID de cualquier versión). El body reemplaza la lista completa: envía todos los presentes, no solo los nuevos. En virtual cada id debe ser miembro de la sección. El QR de una actividad virtual responde `QR_ACTIVITY_VIRTUAL_NO_SCAN`.

**Series recurrentes** (`activity_series`):

- Crear una sola actividad sigue siendo `POST /clubs/:clubId/activities`.
- `audience`: `all` (toda la sección, default), `board` (directiva de las secciones) o `classes` con `classes: number[]`. Las clases deben pertenecer al tipo de club de las secciones elegidas.
- El listado y el detalle incluyen `audience` y, si es `classes`, `audience_classes`: `{ class_id, name, asset_code, club_type_id }[]`.
- Interruptor “Repetir” apagado por defecto. Encendido: `POST /clubs/:clubId/activity-series/preview` y luego `POST /clubs/:clubId/activity-series` con el mismo body mas `recurrence` (`kind`: `weekly` | `interval`, `weekdays` de longitud 1 o `interval_days`, `until` opcional).
- `GET /activity-series/:seriesId` — receta y conteos. No embebe todas las ocurrencias.
- Listado: cada actividad trae `activity_series_id`. Query `seriesId` filtra la serie.
- En `development` (sacdia-backend #724): toda actividad (lista y detalle) suma `club_id`, `club_name` y `series` (`{ activity_series_id, kind, interval_days, weekdays, until_date }` o `null`). `GET /activity-series/:seriesId` suma `sessions[]` (`activity_id`, `activity_date`, `activity_time`, `active`).
- En `development` (sacdia-backend #724): `GET /clubs/:clubId/activities` acepta `from`, `to` (`YYYY-MM-DD`; con ellas el orden es por fecha y hora ascendente), `sectionId` e `include=section_attendance` (exige `from` y `to`): cada actividad trae `section_attendance[{ club_section_id, present, expected }]` y la respuesta `section_members[{ club_section_id, members }]`. `GET /activities/:activityId?include=section_attendance` devuelve la misma `section_attendance`. Errores 400: `ACTIVITY_DATE_RANGE_INVALID`, `ACTIVITY_INCLUDE_INVALID`, `ACTIVITY_SECTION_ATTENDANCE_RANGE_REQUIRED`. Un dispositivo vinculado no recibe `section_attendance` ni `section_members`.
- En `development` (sacdia-backend #724): `GET /activities/:activityId/attendance-roster` suma por miembro `club_section_id`, `club_section_ids` y `sections[{ club_section_id, role_name, class_name }]`. Pasar lista (`POST .../attendance`) o leer el roster por territorio exige además `activities:update`; sin él, 403 `ACTIVITY_TERRITORY_READ_ONLY`. Coordinadores y pastores leen las actividades de su alcance (lista, detalle, `attendance`, `rsvp GET`, serie) pero no escriben ni ven el roster. Detalle en [actividades.md](../features/actividades.md).
- `POST /activity-series/:seriesId/cancel-future` — soft-delete de sesiones con fecha ≥ hoy.
- `POST /activity-series/:seriesId/extend` body `{ until }` — no resucita canceladas; plantilla = cabecera.
- Zona de calendario: `America/Mexico_City`. Max 366 sesiones. Permisos iguales a crear/borrar actividad.

---

### Módulo: Finanzas

**Obtener resumen financiero**:

```typescript
// Next.js
export function useFinancialSummary(
  clubId: number,
  year: number,
  month?: number
) {
  const params = new URLSearchParams({
    year: year.toString(),
    ...(month && { month: month.toString() }),
    clubTypeId: '2', // Conquistadores
  });

  return useQuery({
    queryKey: ['financial-summary', clubId, year, month],
    queryFn: async () => {
      const response = await apiClient.get(
        `/clubs/${clubId}/finances/summary?${params}`,
      );
      return response.data;
    },
  });
}

// Uso en componente
const { data } = useFinancialSummary(5, 2026, 2);
const summary = data?.data?.summary;

// summary.total_income
// summary.total_expenses
// summary.balance
// Si se envía year + month, balance es el saldo acumulado del año eclesiástico
// hasta ese mes; los ingresos/egresos mensuales deben salir del listado mensual.
```

```dart
// Flutter
Future<FinancialSummary> getFinancialSummary(
  int clubId,
  int year, {
  int? month,
}) async {
  final response = await dio.get(
    '/clubs/$clubId/finances/summary',
    queryParameters: {
      'year': year,
      if (month != null) 'month': month,
      'clubTypeId': 2,
    },
  );
  return FinancialSummary.fromJson(response.data['data']);
}
```

**Subir evidencia de ingreso/egreso**:

```typescript
// Next.js / navegador
export async function uploadFinanceEvidence(financeId: number, file: File) {
  const formData = new FormData();
  formData.append('file', file);

  return apiRequestFromClient(`/finances/${financeId}/evidences`, {
    method: 'POST',
    body: formData,
  });
}
```

```dart
// Flutter
Future<FinanceEvidence> uploadFinanceEvidence({
  required int financeId,
  required String filePath,
  required String fileName,
  required String mimeType,
}) async {
  final formData = FormData.fromMap({
    'file': await MultipartFile.fromFile(
      filePath,
      filename: fileName,
      contentType: DioMediaType.parse(mimeType),
    ),
  });

  final response = await dio.post(
    '/finances/$financeId/evidences',
    data: formData,
  );
  return FinanceEvidence.fromJson(response.data['data'] ?? response.data);
}
```

El backend acepta solo imagenes (`multipart/form-data`, campo `file`), 5MB por foto y maximo 3 evidencias activas por movimiento.

---

### Módulo: Honors (Especialidades)

**Inscribir miembro en especialidad**:

```typescript
// Next.js
export async function enrollInHonor(
  userId: string,
  honorId: number,
  instructorId: string
) {
  const response = await apiClient.post(
    `/users/${userId}/honors/enroll`,
    {
      honor_id: honorId,
      instructor_user_id: instructorId,
    }
  );
  return response.data;
}
```

```dart
// Flutter
Future<Enrollment> enrollInHonor({
  required String userId,
  required int honorId,
  required String instructorId,
}) async {
  final response = await dio.post(
    '/users/$userId/honors/enroll',
    data: {
      'honor_id': honorId,
      'instructor_user_id': instructorId,
    },
  );
  return Enrollment.fromJson(response.data['data']);
}
```

---

## Best Practices

### 0. Gating de UI en el admin (RBAC)

No ofrezcas una pantalla admin solo porque el usuario tiene un permiso amplio. Si el backend combina `@GlobalRoles('admin', 'super-admin')` con `@RequirePermissions` (p. ej. `GET /admin/finance-categories` + `catalogs:read`), el panel debe:

- ocultar el ítem en sidebar y paleta de comandos;
- no llamar al API admin cuando el rol global no coincide;
- mostrar un estado de sin permiso si la URL se abre de forma directa.
- denegar (fail-closed) cualquier ruta `/dashboard/*` que no este en el sidebar ni en aliases explicitos.
- usar como `viewAny` el permiso de la tarea principal de la página (lista `:read`, bandeja/config el verbo de esa acción). No OR de recursos distintos. Pestañas de un mismo hub se ocultan si el actor no puede cargar ese tab.

`catalogs:read` es permiso de referencia (dropdowns / catálogos públicos), no autorización del editor `/dashboard/catalogs/*`.

En `/dashboard/configuration/roles` (roles, comparación, catálogo) el panel debe mostrar la etiqueta localizada del permiso, no solo `permission_name` ni `description` de la DB. La clave técnica se mantiene visible como apoyo.

Copiar permisos entre roles (solo super-admin) reutiliza `PUT /api/v1/admin/rbac/roles/:id/permissions`: lee los `permission_id` activos del origen y sincroniza el destino. No hay endpoint de copia dedicado. `super-admin` queda fuera como origen y como destino; el `PUT` sobre `super-admin` responde 403 `RBAC_ROLE_PROTECTED` y un id inexistente o inactivo, 404 `RBAC_PERMISSIONS_NOT_FOUND` sin cambiar nada (sacdia-backend #756). El catálogo de permisos es de solo consulta.

### 1. Cache y Revalidación

**Next.js con TanStack Query**:

```typescript
const { data } = useQuery({
  queryKey: ['clubs'],
  queryFn: fetchClubs,
  refetchInterval: 300000,
  refetchOnWindowFocus: true,
  refetchOnReconnect: true,
});

await createClub(newClub);
queryClient.invalidateQueries({ queryKey: ['clubs'] });
```

**Flutter con Riverpod**:

```dart
// Auto-refresh provider
final clubsProvider = StreamProvider<List<Club>>((ref) {
  return Stream.periodic(Duration(minutes: 5), (_) async {
    final useCase = ref.read(getClubsUseCaseProvider);
    final result = await useCase();
    return result.fold(
      (failure) => throw Exception(failure.message),
      (clubs) => clubs,
    );
  }).asyncMap((future) => future);
});

// Invalidar manualmente
ref.invalidate(clubsProvider);
```

---

### 2. Optimistic Updates

**Next.js**:

```typescript
const deleteActivityMutation = useMutation({
  mutationFn: (activityId: number) => apiClient.delete(`/activities/${activityId}`),
  onMutate: async (activityId) => {
    await queryClient.cancelQueries({ queryKey: ['activities'] });
    const previous = queryClient.getQueryData(['activities']);
    queryClient.setQueryData(['activities'], (current: any) => ({
      ...current,
      data: current?.data?.filter((a: any) => a.activity_id !== activityId) ?? [],
    }));
    return { previous };
  },
  onError: (_error, _activityId, context) => {
    queryClient.setQueryData(['activities'], context?.previous);
  },
  onSettled: () => {
    queryClient.invalidateQueries({ queryKey: ['activities'] });
  },
});
```

---

### 3. Paginación

**Next.js**:

```typescript
export function useActivitiesPaginated(clubId: number, page = 1, limit = 20) {
  return useQuery({
    queryKey: ['club-activities', clubId, page, limit],
    queryFn: async () => {
      const response = await apiClient.get(
        `/clubs/${clubId}/activities?page=${page}&limit=${limit}`,
      );
      return response.data;
    },
  });
}

// Uso
const [page, setPage] = useState(1);
const { data } = useActivitiesPaginated(5, page, 20);
const activities = data?.data;
const meta = data?.meta;

// meta.total, meta.totalPages, meta.page, meta.limit
```

**Flutter**:

```dart
class ActivitiesPaginationNotifier extends StateNotifier<AsyncValue<PaginatedActivities>> {
  int currentPage = 1;
  final int limit = 20;

  Future<void> loadMore() async {
    currentPage++;
    final result = await getActivities(page: currentPage, limit: limit);
    // Agregar a lista existente
  }
}
```

---

### 4. Upload de Archivos

El baseline vigente es Cloudflare R2 mediado por backend. El frontend no debe subir a storage externo directo ni construir URLs públicas manualmente.

Patrones aceptados:

1. **Multipart directo al backend** cuando el endpoint del dominio lo define.
2. **Presigned PUT a R2** cuando el módulo expone un flujo de URL firmada, por ejemplo recursos:
   - `POST /resources/upload-url`
   - `PUT upload_url` directamente a R2
   - `POST /resources/from-uploaded` para registrar el recurso ya subido

**Next.js / navegador**:

```typescript
async function uploadResource(file: File) {
  const signed = await apiClient.post('/resources/upload-url', {
    resource_type: 'document',
    scope_level: 'system',
    file_name: file.name,
    mime_type: file.type,
    file_size: file.size,
  });

  const { upload_url, file_key } = signed.data.data ?? signed.data;

  await fetch(upload_url, {
    method: 'PUT',
    headers: { 'Content-Type': file.type },
    body: file,
  });

  return apiClient.post('/resources/from-uploaded', {
    resource_type: 'document',
    scope_level: 'system',
    title: file.name,
    file_name: file.name,
    mime_type: file.type,
    file_size: file.size,
    file_key,
  });
}
```

**Flutter**:

```dart
Future<void> uploadResource(File file) async {
  final signed = await dio.post('/resources/upload-url', data: {
    'resource_type': 'document',
    'scope_level': 'system',
    'file_name': path.basename(file.path),
    'mime_type': 'application/pdf',
    'file_size': await file.length(),
  });

  final data = signed.data['data'] ?? signed.data;
  await Dio().put(
    data['upload_url'] as String,
    data: file.openRead(),
    options: Options(headers: {'Content-Type': 'application/pdf'}),
  );

  await dio.post('/resources/from-uploaded', data: {
    'resource_type': 'document',
    'scope_level': 'system',
    'title': path.basename(file.path),
    'file_name': path.basename(file.path),
    'mime_type': 'application/pdf',
    'file_size': await file.length(),
    'file_key': data['file_key'],
  });
}
```

---

## Testing

### Next.js Tests (Vitest + React Testing Library)

```typescript
// Ejemplo ilustrativo (los tests reales viven junto a src/lib/api/*.ts)
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { renderHook, waitFor } from '@testing-library/react';
import { describe, expect, it, vi } from 'vitest';
import { apiClient } from '@/lib/api/client';
import { createClub, useClubs } from '@/lib/api/services/clubs.service';

vi.mock('@/lib/api/client');

describe('Clubs Service', () => {
  it('fetches clubs', async () => {
    const mockClubs = [{ club_id: 1, name: 'Test Club' }];
    vi.mocked(apiClient.get).mockResolvedValue({ data: { data: mockClubs } });

    const queryClient = new QueryClient();
    const wrapper = ({ children }: { children: React.ReactNode }) => (
      <QueryClientProvider client={queryClient}>{children}</QueryClientProvider>
    );

    const { result } = renderHook(() => useClubs(), { wrapper });

    await waitFor(() => expect(result.current.data).toEqual(mockClubs));
  });

  it('creates club', async () => {
    const newClub = { name: 'New Club', local_field_id: 1 };
    vi.mocked(apiClient.post).mockResolvedValue({
      data: { data: { club_id: 1, ...newClub } },
    });

    const result = await createClub(newClub);

    expect(result.data.name).toBe('New Club');
    expect(apiClient.post).toHaveBeenCalledWith('/clubs', newClub);
  });
});
```

---

### Flutter Tests (Mockito)

```dart
// test/features/clubs/data/datasources/clubs_remote_datasource_test.dart
@GenerateMocks([Dio])
void main() {
  late ClubsRemoteDataSource dataSource;
  late MockDio mockDio;

  setUp(() {
    mockDio = MockDio();
    dataSource = ClubsRemoteDataSource(mockDio);
  });

  group('getClubs', () {
    test('should return list of clubs when successful', () async {
      // Arrange
      when(mockDio.get('/clubs')).thenAnswer(
        (_) async => Response(
          data: {
            'status': 'success',
            'data': [
              {'club_id': 1, 'name': 'Test Club'}
            ]
          },
          statusCode: 200,
          requestOptions: RequestOptions(path: '/clubs'),
        ),
      );

      // Act
      final result = await dataSource.getClubs();

      // Assert
      expect(result, isA<List<ClubModel>>());
      expect(result.length, 1);
      expect(result.first.name, 'Test Club');
    });

    test('should throw ServerException when fails', () async {
      // Arrange
      when(mockDio.get('/clubs')).thenThrow(
        DioException(
          requestOptions: RequestOptions(path: '/clubs'),
          response: Response(
            statusCode: 500,
            requestOptions: RequestOptions(path: '/clubs'),
          ),
        ),
      );

      // Act & Assert
      expect(
        () => dataSource.getClubs(),
        throwsA(isA<ServerException>()),
      );
    });
  });
}
```

---

## Recursos Adicionales

### Documentación Completa

- **API Specification**: `/docs/api/API-SPECIFICATION.md`
- **Endpoints Reference**: `/docs/api/ENDPOINTS-LIVE-REFERENCE.md`
- **Walkthroughs**: `/docs/features/*`
- **Security Guide**: `/docs/api/SECURITY-GUIDE.md`

### Collections API

- **Postman**: Importar desde `/postman/sacdia-api-v3.0.json` cuando exista colección publicada.
- **Insomnia**: Importar desde `/insomnia/sacdia-api-v3.0.json` cuando exista colección publicada.

### Soporte

- **Issues**: https://github.com/abn-r/sacdia-backend/issues
- **Documentación**: https://docs.sacdia.app (próximamente)

---

**Generado**: 4 de febrero de 2026
**Revisión editorial**: 2026-07-06
**Versión**: 3.0.0
**Estado**: ACTIVE - validar runtime actual contra `docs/api/ENDPOINTS-LIVE-REFERENCE.md`
