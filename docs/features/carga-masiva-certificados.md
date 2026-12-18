# Carga masiva por certificados OCR

**Estado**: IMPLEMENTADO (en `development`). La variante de OCR con ADC y la validación de PDF con `pdf-lib` entraron con la PR #448 de sacdia-backend (2026-10-07); el proxy keyless (`OCR_MODE=remote`) está aprobado en local y no desplegado.

Superficies en `development`: backend `src/certificate-bulk-imports` (26 rutas) y `src/instructors`, admin `/dashboard/certificate-bulk-imports*`, `/dashboard/institutional-certificate-requests*` y `/dashboard/honor-instructor-proposals`, app `lib/features/certificate_import`.

**Rediseño (2026-10-12, implementado):** catálogos de especialidades y clases con nombres en las filas, instructor opcional, rango de fechas 1960-01-01..hoy, estado de lectura (`ocr_state`), archivo y página de origen de cada fila, borrado de borradores y revisión de Campo Local con instructor y conflicto. Backend #473 a #476 y #478, admin #227 a #229, app #161 a #170. Ver «Rediseño: instructor, catálogos, fechas, lectura y páginas». Plan y estado por slice: `docs/plans/2026-10-09-certificate-import-instructor-data-model.md`.

## Descripcion de dominio

La carga masiva por certificados permite que un miembro suba comprobantes o certificados desde `sacdia-app` para registrar varias especialidades/honores y clases en una sola operacion. El OCR solo propone datos: el miembro confirma/corrige las filas y el Campo Local aprueba desde `sacdia-admin` antes de aplicar los registros.

El flujo soporta certificados variados y mixtos: un mismo comprobante puede contener varias especialidades y una o mas clases. Cuando OCR no detecta todos los datos necesarios, la app precarga lo encontrado y solicita al usuario completar tipo, elemento de catalogo y fecha de completado/certificacion.

## Regla principal

OCR propone, el miembro confirma y Campo Local valida. La aprobacion aplica a las tablas existentes del dominio; las tablas de importacion son staging/auditoria, no una fuente paralela.

## Backend

### Modulo

- `CertificateBulkImportsModule`
- Controlador miembro: `CertificateBulkImportsController`
- Controlador admin: `AdminCertificateBulkImportsController`
- Servicio workflow: `CertificateBulkImportsService`
- Servicio aplicacion: `CertificateBulkImportApplicationService`
- OCR seam: `CertificateOcrProvider`, con dos proveedores elegidos por `OCR_MODE`: `GoogleVisionCertificateOcrProvider` (modo `direct`, cliente oficial con ADC local) y `CloudRunCertificateOcrProvider` (modo `remote`, HTTPS firmado con HMAC hacia el proxy `sacdia-ocr-proxy`). Estado: ambos aprobados en local; el proxy **no está desplegado**.

### Endpoints miembro

| Metodo | Path | Descripcion |
|---|---|---|
| GET | `/api/v1/certificate-bulk-imports` | Listar expedientes propios para retomarlos |
| POST | `/api/v1/certificate-bulk-imports` | Crear borrador con archivos/comprobantes |
| POST | `/api/v1/certificate-bulk-imports/:batchId/process-ocr` | Encolar la lectura. Sin Redis responde `CERTIFICATE_IMPORT_OCR_UNAVAILABLE` y no marca el lote como leído |
| GET | `/api/v1/certificate-bulk-imports/catalog/classes?clubTypeId=` | Clases elegibles (incluye retiradas e institucionales con `institutional: true`) |
| GET | `/api/v1/certificate-bulk-imports/:batchId` | Consultar lote propio (con `ocr_state`, `ocr_error_code`, páginas e instructor) |
| DELETE | `/api/v1/certificate-bulk-imports/:batchId` | Descartar un borrador propio (solo `DRAFT`) |
| PATCH | `/api/v1/certificate-bulk-imports/:batchId/items/:itemId` | Corregir fila OCR |
| POST | `/api/v1/certificate-bulk-imports/:batchId/submit` | Enviar a revision de Campo Local |
| POST | `/api/v1/certificate-bulk-imports/:batchId/items/:itemId/resubmit` | Corregir y reenviar fila rechazada |

El alta, el `PATCH` y el borrado de filas (`POST`/`DELETE .../items`), y los archivos (`files/presign`, `files/:fileId/confirm`, `files/:fileId/download`, `DELETE files/:fileId`) están en `docs/api/ENDPOINTS-LIVE-REFERENCE.md`. Instructores: `GET /api/v1/instructor-candidates?q=` (módulo `src/instructors`, compartido con «Mis especialidades»).

Desde backend #696 el teléfono vinculado de un menor de 13 años también usa estas rutas (y `GET /certificate-import-institutional-requests`): todas llevan `@ActingScope('certificates:import')`, que también tienen el tutor con consentimiento verificado y el adolescente activo (ver abajo). En la app, la carga por certificado se abre desde el teléfono con la lista blanca de `device_route_policy.dart`. El envío de una carga desde un teléfono vinculado no se ha probado en vivo.

Desde backend #699, `certificates:import` también está en `GUARDIAN_VERIFIED_SCOPES` y `TEEN_SCOPES`: el tutor con consentimiento verificado y el adolescente activo usan la carga por certificado. El tutor pendiente, el adolescente pendiente y la edad desconocida siguen sin él. Un miembro normal no necesita permiso: el controlador es `@SkipPermissions` y todo se resuelve con `req.user.sub`; al actuar, es la cuenta del menor.

### Endpoints admin

| Metodo | Path | Descripcion |
|---|---|---|
| GET | `/api/v1/admin/certificate-bulk-imports` | Cola por pestaña (`tab`: `decide`, `member` o `done`; `search`, `local_field_id` solo para revisores globales, `club_type_id`, `page`, `limit`) con conteos en `meta` |
| GET | `/api/v1/admin/certificate-bulk-imports/:batchId` | Detalle de lote para revisión |
| POST | `/api/v1/admin/certificate-bulk-imports/:batchId/items/:itemId/approve` | Aprobar una fila |
| POST | `/api/v1/admin/certificate-bulk-imports/:batchId/items/:itemId/reject` | Rechazar una fila con motivo |

Cargas por certificado V2 (backend #750, admin #363, app #336) reemplazó `GET .../pending` por el listado con pestañas y retiró `POST .../:batchId/approve` y `.../reject` (solo rechazaban: cada fila se decide sola). Contrato campo por campo en `docs/api/ENDPOINTS-LIVE-REFERENCE.md` §«admin-certificate-bulk-imports».

La cola de propuestas de instructor sobre especialidades ya aprobadas (`/api/v1/admin/honor-instructor-proposals`) tiene el mismo revisor y alcance; ver [honores](honores.md).

## Base de datos

Tablas de workflow/auditoria:

- `certificate_bulk_import_batches`
- `certificate_bulk_import_items`
- `certificate_bulk_import_files`
- `certificate_bulk_import_item_events`

Columnas añadidas por el rediseño (migraciones M1 y M2; detalle en `docs/database/SCHEMA-REFERENCE.md`):

- `certificate_bulk_import_items.instructor_user_id` / `instructor_name` (solo filas HONOR; como máximo uno), `source_file_id` (FK a `certificate_bulk_import_files`, `ON DELETE SET NULL`) y `source_page`.
- `certificate_bulk_import_files.page_count`.
- Al aprobar una fila HONOR, el instructor y `completed_at` se copian a `users_honors` (`instructor_*`, `completed_at`).

Tablas finales existentes:

- HONOR aprobado → `users_honors` + `evidence_files.user_honor_id`
- CLASS aprobada → `enrollments` + `investiture_validation_history`

## Estados

### Batch

- `DRAFT`
- `READY_TO_SUBMIT`
- `SUBMITTED`
- `PARTIALLY_APPROVED`
- `APPROVED`
- `REJECTED`
- `NEEDS_CORRECTION`

### Item

- `NEEDS_REVIEW`
- `READY`
- `SUBMITTED`
- `APPROVED`
- `REJECTED`
- `RESUBMITTED`

### Lectura OCR (`ocr_state`, derivado)

No es columna: se deriva de los eventos `OCR_QUEUED`, `OCR_PROCESSED` y `OCR_FAILED` del lote y del job de BullMQ.

| Valor | Significado |
|---|---|
| `null` | Nunca se pidió la lectura |
| `pending` | En cola (incluye la espera entre dos intentos) |
| `running` | El worker está leyendo |
| `done` | Terminó y propuso al menos una fila |
| `empty` | Terminó sin filas: captura manual |
| `failed` | Falló; `ocr_error_code` trae la causa si el worker la registró (lista blanca) |

## UX mobile

Vigente en `development` desde 2026-11-22 (sacdia-app#278 y sacdia-backend#669).

- **Inicio.** Explica qué hace y qué admite, lista «Tus envíos» con su estado y tiene una sola acción, «Agregar comprobante». Primero van los envíos con filas por corregir: un envío aún en revisión con alguna fila rechazada ya cuenta como «por corregir», porque el lote sigue `SUBMITTED` hasta decidir todas sus filas. Los envíos aprobados salen de la lista. El comprobante elegido se ve en miniatura («Foto · 157 KB»), nunca con el nombre técnico del archivo.
- **Subir y leer.** Un solo panel de estado que pasa de «Subiendo N %» (con reintento que conserva el lote y el archivo) a «Leyendo tu comprobante», con filas esqueleto y sin barra de pasos. La app sondea `ocr_state` cada 2 s, avisa que sigue leyendo a los 8 s y deja de esperar a los 60 s; si el estado es `empty` o `failed` abre la revisión con captura manual y reintento. Cancelar o abandonar durante la subida borra el borrador (`DELETE`), sin bloquear al usuario.
- **Especialidad sugerida.** Al guardar las filas del OCR, una fila HONOR cuyo nombre coincide exacto con una sola especialidad activa recibe `honor_id` y `field_confidence.honor_auto_match = 1`. La comparación ignora mayúsculas, tildes y espacios. Si la fecha se leyó con confianza ≥ 0.8, la fila nace `READY`; si no, sigue `NEEDS_REVIEW` hasta que el miembro confirme la fecha. Las clases no se eligen solas. La respuesta agrega `honor_suggested` (deja de ser `true` en cuanto el miembro edita la fila) y `honor` trae `honor_image`. Un reproceso descarta las filas sugeridas que nadie tocó.
- **Revisión.** Usa filas, no tabla, porque puede haber pocos o muchos registros y el usuario corrige desde el teléfono. Caja «Filas listas N de M», el comprobante como fila y dos grupos, «Por completar» y «Listas». Cada fila lleva la insignia o el logo de la clase, el nombre detectado y el elegido, y un chip «Falta» o «Lista». Una fila cuenta como lista solo si está completa, su fecha no está en duda (confianza ≥ 0.8) y, si la eligió el backend, el servidor ya la marcó `READY`. El botón es «Completar N filas» mientras falte alguna y luego «Enviar a revisión». La confirmación de envío es una hoja.
- **Corregir una fila.** Hoja con lo leído y «Ver pág. N» (abre el comprobante en `source_file_id` y `source_page`; si faltan, en el primer archivo, página 1), tipo «Especialidad | Clase», selector de especialidad (`GET /honors?search=`) con insignia y «Sugerida», selector de clase por club (`catalog/classes`) con logos, fecha entre 1960-01-01 y hoy, instructor opcional (usuario de tu Campo Local o nombre libre; no cuenta para dejar la fila lista), «Guardar» y «Quitar de la lista» (con confirmación en hoja).
- **Estado del envío.** Panel con el estado (En revisión, Hay N filas por corregir, Aprobado en parte, Aprobado) y su hoja de estados. Debajo, todas las filas agrupadas en «Por corregir» (con el motivo), «En revisión» y «Aprobadas». Una fila rechazada se corrige y se reenvía desde aquí. Atrás vuelve a «Carga por certificado», no a la revisión ya enviada. Inicio y estado se recargan deslizando hacia abajo, para ver las decisiones del revisor sin salir de la pantalla.
- **Error de envío.** `CERTIFICATE_IMPORT_ITEMS_INCOMPLETE` muestra «Faltan filas por revisar» en lugar del aviso genérico de conexión.

## UX admin

Vigente en `development` desde 2026-12-17 (Cargas por certificado V2: backend #750, admin #363, app #336). Diseño V1 «Pestañas y detalle».

### Cola

- Título y una frase con lo que espera (`meta.open_items` certificados por decidir y la carga más antigua, `meta.oldest_submitted_at`). Sin tiles de cifras.
- Tres pestañas con su conteo (`meta.counts`): **Por decidir** (`decide`), **Con el miembro** (`member`) y **Terminadas** (`done`). Cada carga está en una sola, según sus filas visibles (activas y no institucionales `GM-02`/`GM-03`); el estado del lote no decide la pestaña:
  - `decide`: alguna fila visible `SUBMITTED` o `RESUBMITTED`. Orden: la más antigua primero (`submitted_at`).
  - `member`: nada por decidir y alguna fila `REJECTED`; espera la corrección del miembro. Orden: `reviewed_at` descendente.
  - `done`: nada por decidir ni rechazado y alguna fila `APPROVED`. Orden: `reviewed_at` descendente.
- Búsqueda (`?q=`, hasta 100 caracteres), selector de Campo Local solo si `meta.scope.global` (con `meta.fields`) y selector de tipo de club (`club_type_id`). Los conteos de las pestañas respetan búsqueda y filtros.
- Tabla con logo de la sección en columna propia (tooltip con el nombre), miembro y club (más el Campo Local para revisores globales), hasta cinco insignias de certificados con «+N» y un resumen («2 especialidades y 1 clase»), el avance de la pestaña y la fecha de «Enviada», «Devuelta» o «Terminada» con su antigüedad; una carga con 7 días o más de espera se marca tardía. Lista en móvil, estados vacíos por pestaña, error y carga.
- `member_club` es la sección de club actual del miembro: la asignación activa (`active` y `status = 'active'`) y, si hay varias, la de `users_pr.active_club_assignment_id` o la más reciente. `null` si no tiene.

### Detalle

- Migas, nombre del miembro, datos (logo de sección, club, «Enviada el …», «N archivos») y el chip «N certificados por decidir de M». El botón «Historial» abre una hoja con los eventos: autor (`performed_by`), acción en palabras, fecha y comentario.
- Dos columnas: tarjetas por certificado (primero «Por decidir», luego «Decididos») y a su lado el visor del comprobante fijo (tira de archivos con miniaturas, paginador de PDF y diálogo de zoom). Bajo 1100 px el comprobante va primero.
- Cada tarjeta lleva la insignia de la especialidad (`honor_image`, nunca achatada) o el logo de la clase, el título y un chip de estado. Compara «Dice el certificado» (texto leído y enlace a la página, que mueve el visor) con «Se registrará al aprobar» (especialidad o clase, fecha e instructor). Los avisos van en palabras: edad, autorización de investidura (con enlace a Investiduras), año eclesiástico no encontrado, fecha fuera de rango, reconciliación de inscripción, `GM-01`, conflicto de instructor y la corrección del miembro («antes …», de `last_correction`).
- Acciones por tarjeta: **Aprobar** (deshabilitado con el motivo en palabras si hay bloqueos de aprobación), **Devolver al miembro** (motivo en línea de 5 a 500 caracteres con contador y cuatro motivos rápidos) y un comentario opcional de hasta 1000 caracteres. Al decidir, el foco pasa a la siguiente tarjeta abierta o al aviso de terminado con «Siguiente carga». Sin diálogos de aprobar o rechazar el lote.
- Si `institutional_item_count > 0`, una nota indica que las filas de Guía Mayor Avanzado e Instructor no se ven aquí: van a Validación GM.
- El detalle conserva el estado de lectura (`ocr_state`), el instructor de cada especialidad (sin correo ni foto), `instructor_conflict` y el archivo y página de cada fila. Textos en es, en, fr y pt-BR.
- Rechazo siempre requiere motivo visible para el miembro.

### Avisos al miembro

Tras decidir una fila visible, el backend avisa al miembro con `NotificationsService.notifySafe` (nunca rompe la decisión). Fuente `certificate-imports:reviewed`, categoría `approvals` (`notification-source-map.constants.ts`). Datos: `{ type: 'certificate_import', entity_id: <batchId>, action: 'batch_reviewed' | 'item_rejected', route: '/certificate-import/<batchId>/status' }`.

- Si el lote no tiene ninguna fila activa por decidir (cuentan también las institucionales): un resumen «Revisamos tus certificados» con «{n} aprobados y {m} para corregir.» (se omite la parte en cero).
- Si quedan filas abiertas y la decisión fue devolver: «Un certificado necesita corrección», con «{título}: {motivo}».
- Si quedan filas abiertas y la decisión fue aprobar: ningún aviso.

La lógica vive en `CertificateImportReviewNotifier.afterDecision(batchId, decision, item?)`, exportado por `CertificateBulkImportsModule` para que otras bandejas que decidan filas de una carga (Validación GM) lo llamen después de decidir. La app permite la ruta `/certificate-import/<uuid>/status` en la lista blanca de rutas de las notificaciones push (`_allowedParametricRoutePatterns` de `push_notification_service.dart`).

### Historial de correcciones

El evento `ITEM_RESUBMITTED` guarda `changed_fields` y `previous` (`honor_name`, `class_name`, `completed_at`, `instructor_name` de antes, solo de los campos cambiados). Los eventos anteriores no traen `previous`: el detalle los muestra sin el «antes».

## Invariantes

1. El miembro solo opera sus propios lotes.
2. El revisor de Campo Local solo revisa lotes de su `local_field_id`, salvo roles globales.
3. Una fila aprobada es idempotente: no duplica `users_honors` ni `enrollments`. Dos aprobaciones simultáneas reclaman la fila con `revision`; la segunda no crea otro hecho. Un rechazo simultáneo tampoco pisa una fila ya reclamada.
4. El OCR no valida; solo prellena datos.
5. Las pantallas de registros importados deben mostrar vista simplificada basada en comprobante, no el checklist/progreso normal.
6. El instructor es opcional, solo de filas HONOR, y nunca bloquea dejar la fila lista ni enviar. Un usuario del sistema debe ser del mismo Campo Local que el dueño del lote, activo, aprobado y mayor de edad; el nombre libre no entra a la auditoría.
7. `completed_at` (especialidad) y fecha de investidura (clase) van entre 1960-01-01 y hoy. Una fecha del OCR fuera de rango no se guarda como `completed_at`: queda en `detected_date`.
8. Solo se borra un borrador `DRAFT` propio y sin solicitudes institucionales, y nunca con una lectura OCR en cola o en curso.

## Reglas confirmadas el 2026-09-21

La aprobación de una fila CLASS ya acredita el hecho histórico. La subida nueva pide una URL firmada, confirma los bytes y guarda la clave sellada. La lectura automática usa Google Cloud Vision con **Application Default Credentials (ADC)** sobre JPEG, PNG, WebP y PDF completos de **1 a 5 páginas**, con máximo binario de **10 MiB** por documento. `GOOGLE_VISION_API_KEY` ya no autentica este proveedor. El SDK oficial usa gRPC con bytes, no REST/base64, GCS ni una URL pública. ADC es el modo `direct`, solo para la Mac del desarrollador.

La petición del miembro encola el trabajo en `certificate-import-ocr` (concurrencia 1, dos intentos); no comparte el worker de finanzas ni rankings. Aceptar la cola **no** significa que OCR terminó. Sin Redis la petición responde `CERTIFICATE_IMPORT_OCR_UNAVAILABLE`. ADC ausente/inválido, cuota, deadline o fallo de lectura se detectan en el worker; no se registra `OCR_PROCESSED` ante fallo o respuesta PDF incompleta. La app espera brevemente tras encolar y abre la revisión incluso cuando falla la lectura: el miembro puede agregar/corregir filas a mano si conserva evidencia confirmada válida. El OCR no verifica autenticidad, no aprueba ni acredita el certificado.

En confirmación, el backend analiza el PDF real con `pdf-lib` dentro de un proceso hijo descartable (uno a la vez, con heap propio acotado y tope de descompresión): rechaza cifrado, corrupto/truncado, sin páginas o con más de cinco páginas antes de sellar/confirmar. Si no obtiene turno de validación, `confirm` responde HTTP 429 `CERTIFICATE_IMPORT_PDF_BUSY` y el archivo no queda confirmado. Sella **el mismo Buffer validado** en una clave exclusiva por intento (`batches/{batchId}/sealed/{fileId}-{attemptUuid}.pdf`), no una copia posterior del staging mutable. Antes de OCR se vuelve a validar el PDF, incluidos comprobantes antiguos. La verificación de cierre/xref es mínima, no una certificación completa ISO; la contención de memoria y descompresión (TaskR) está aprobada en local y no se midió en Render. La app informa el máximo de páginas sin duplicar el parser. Desde sacdia-backend #757 la validación corre en un proceso hijo (`child_process.fork`), no en un `worker_thread`: en Node 24 cualquier flag de heap del proceso padre (el `--max-old-space-size=320` del arranque de Render o un `NODE_OPTIONS`) anulaba los `resourceLimits` del worker, que pasaba de 72 MiB a 326 MiB, y un PDF con xref de 20 millones de entradas sumaba unos 340 MiB. El hijo arranca con sus propios topes (`--max-old-space-size=48`, `--max-semi-space-size=5`, 72 MiB de heap), recibe solo `PATH`, `NODE_ENV`, `TZ`, `LANG` y `LC_ALL` del entorno (ni `NODE_OPTIONS` ni secretos) y, si al arrancar su heap supera 128 MiB, no lee el archivo: la validación falla como error de servicio y queda en el log `PDF validation child heap limit is not capped`. Medido con los flags de Render y el worker compilado, el peor caso suma 112 MiB (padre más hijo), dentro del presupuesto de 128 MiB. [Operación, identidad y limitaciones](../guides/google-vision-certificate-ocr.md).

El comprobante se abre con la descarga firmada, no con `file_url`. La bandeja institucional mantiene contrato, persistencia y panel exclusivo del superadministrador.

Un expediente admite un documento activo. El dueño descarga su comprobante sellado. Campo Local descarga los de su campo. Una evidencia `INSTITUTIONAL` solo la descargan el dueño y el superadministrador. No hay fallback a URL pública. El bucket `R2_BUCKET_CERTIFICATE_IMPORTS` es opcional al arrancar; sin esa configuración la subida responde `CERTIFICATE_IMPORT_STORAGE_UNAVAILABLE`.

Enviar el expediente exige al menos una fila completa y un archivo `CONFIRMED` con `object_key`. Una fecha futura, un catálogo inexistente o una `expected_revision` vieja no pisan el borrador. Las filas de Guía Mayor Avanzado (`GM-02`) e Instructor (`GM-03`) ya no se excluyen del envío: deben estar `READY` o `RESUBMITTED` como las demás (si no, `CERTIFICATE_IMPORT_ITEMS_INCOMPLETE`) y un lote compuesto solo por ellas se envía sin error. Aprobar esa solicitud no crea `enrollments`.

### Validación GM V2 (sacdia-backend#752, sacdia-admin#365)

- **Creación al enviar (D1).** Al enviar la carga, el backend crea la solicitud institucional de cada fila `GM-02` / `GM-03` lista, en la misma transacción. Aplica la misma revisión de edad y autorización que `InstitutionalCertificateRequestsService.submit` (edad mínima al inicio del año, nacimiento, año, autorización vigente del mismo año) y deja la fila en `SUBMITTED`. La solicitud toma `user_id` del dueño del lote, `batch_id`, `item_id`, `file_id` (`source_file_id` de la fila o, si falta, el primer archivo `CONFIRMED` del lote) y `source` (`OCR` si la fila vino de la lectura automática, si no `MANUAL`). Escribe el evento `REQUEST_SUBMITTED`. Ya no hace falta enviar la solicitud aparte por `POST /certificate-import-institutional-requests`, que sigue vigente.
- **Vínculo fila ↔ solicitud.** `institutional_certificate_requests.item_id` (nullable, FK a `certificate_bulk_import_items`, `ON DELETE SET NULL`, índice `idx_institutional_certificate_requests_item`; migración `20261217120000_institutional_requests_item_link`).
- **Decisión sincroniza fila y lote.** Aprobar o rechazar la solicitud actualiza, en la misma transacción, la fila vinculada: aprobar la pasa a `APPROVED` (`reviewed_by_id`, `reviewed_at`, sin `rejection_reason` ni `applied_entity`); rechazar la pasa a `REJECTED` con el motivo. Escribe el evento de fila `ITEM_APPROVED` / `ITEM_REJECTED` con `{ institutional_request_id }` y recalcula el estado del lote con `resolveBatchStatus`. Después de la transacción llama a `CertificateImportReviewNotifier.afterDecision` (sacdia-backend #750, ver «Avisos al miembro»): aprobar avisa `afterDecision(batch_id, 'approved')` y rechazar `afterDecision(batch_id, 'rejected', { title: nombre de la clase, reason })`, con la misma fuente `certificate-imports:reviewed`. Un reintento idempotente no avisa de nuevo y una solicitud sin `batch_id` no avisa.
- **Reenvío.** `resubmitItem` de una fila institucional rechazada crea una solicitud nueva con `predecessor_request_id` apuntando a la última rechazada de esa fila y deja la fila en `SUBMITTED`; el evento `ITEM_RESUBMITTED` lleva `changed_fields` y `previous`, igual que en las filas de Campo Local. El panel muestra el número de intento (1 + largo de la cadena de predecesoras).
- **Jurisdicción del archivo.** El archivo pasa a `INSTITUTIONAL` solo si todas las filas activas del lote son institucionales; si el lote mezcla clases, queda en `CAMPO_LOCAL` para que Campo Local siga viendo el archivo de sus filas. El superadministrador lee cualquier archivo.
- **Bandeja del Campo.** Un lote con solo filas GM pendientes no sale en la cola de Campo Local (ver «Cola»: `decide` cuenta solo filas visibles, no institucionales). Decidir una fila institucional desde esa bandeja sigue prohibido.
- **Sin autorrevisión (D7).** Si quien decide es el dueño de la solicitud (`reviewerId === user_id`), aprobar y rechazar responden 403 `CERTIFICATE_IMPORT_INSTITUTIONAL_SELF_REVIEW`. En lectura, `can_decide` es `false` con `cannot_decide_reason` `SELF_REVIEW` o `DECIDED`.
- **Panel «Validación GM» (rediseñada).** `/dashboard/institutional-certificate-requests`, capacidad `institutional_certificates.review`, solo superadministrador.
  - Lista: pestañas Por validar / Validadas / Rechazadas / Todas con su cifra (`counts`), barra con búsqueda, Clase, Campo, orden (más antiguas primero por defecto en Por validar) y total; tabla con insignia, persona (club y campo), clase, «Certificado del», edad ese año, intento, estado (solo en Todas) y fecha de envío o decisión; en teléfono, lista apilada.
  - Detalle (además de lo anterior suma `file.uploaded_at` y `uploaded_at` en el archivo del intento anterior): migas y cabecera con las acciones Rechazar y Validar (ocultas si no está pendiente; si es `SELF_REVIEW`, se muestra el motivo). Visor del archivo a la izquierda; a la derecha Estado (con historial en hoja), Cotejo (Nombre, Clase, Fecha, Firmas y sello con Coincide / No; un «No» cambia la acción principal a «Rechazar con este motivo» con el motivo escrito), «Lo que SACDIA ya revisó» (nacimiento, edad contra el mínimo, año y línea de Guía Mayor), Intento anterior (con hoja para ver su archivo), Solicitud y «Al validar». Tras decidir, la barra «Abrir la siguiente».
  - Rechazo: motivos rápidos y texto de 5 a 500 caracteres; validar admite comentario opcional de hasta 1000. Cada error de validación (`CERTIFICATE_IMPORT_BIRTHDAY_REQUIRED`, `..._DATE_REQUIRED`, `..._CLASS_MINIMUM_AGE_REQUIRED`, `..._AGE_BELOW_MINIMUM`, `..._YEAR_NOT_FOUND`, `..._YEAR_AMBIGUOUS`, `..._AUTHORIZATION_PENDING`, `..._REVISION_CONFLICT`, `..._DECISION_IMMUTABLE`, `..._INSTITUTIONAL_SELF_REVIEW`) se traduce a su frase con salida.
- **App.** Sin cambios: ya avisa que las filas GM-02 / GM-03 van a revisión institucional y no bloquea el envío.
- **Migración.** `20261217120000` aplicada en las 3 ramas de Neon.

Tres vías distintas:

- Cursado y validación anual: requisitos, duración, ceremonia y estados hasta `INVESTIDO` por el flujo normal de investidura.
- Acreditación histórica de Campo Local: el comprobante prueba un hecho ya ocurrido. No exige clase en curso, clase anterior, orden ni posición en la escala. Una clase aprobada queda `INVESTIDO` con la fecha del certificado.
- Guía Mayor (`GM-01`): el comprobante aprobado sustituye la inscripción actual de esa clase. Queda una sola fila, `INVESTIDO`, en el periodo de la fecha del certificado. No se conservan dos inscripciones. Guía Mayor es, por ahora, la última clase del recorrido: el año siguiente la persona sigue como miembro y no recibe otra clase ni otra fila GM.
- Guía Mayor Avanzado e Instructor: no las acredita Campo Local y no crean `enrollments` al aprobar la solicitud. Van a una bandeja exclusiva del superadministrador.

## Rediseño: instructor, catálogos, fechas, lectura y páginas

Vigente en `development` desde 2026-10-12. Contrato campo por campo y códigos de error: `docs/api/ENDPOINTS-LIVE-REFERENCE.md` §«Estado de lectura, instructor y páginas» y el contrato canónico de `docs/api/API-SPECIFICATION.md`.

- **Catálogos.** `GET /honors?search=` (2 a 60 caracteres) y `GET /certificate-bulk-imports/catalog/classes` (con retiradas e institucionales). Las respuestas de lote traen `honor {name, category}` y `class {name, asset_code, club_type}` con nombres traducidos, para no resolver ids en el cliente. `club_type_id` en el cuerpo de una fila CLASS es solo una verificación de coherencia (`CERTIFICATE_IMPORT_CLASS_CLUB_TYPE_MISMATCH`).
- **Instructor.** Bloque `instructor` `{ kind: USER | EXTERNAL, user_id?, display_name, photo_url? }`. Buscador `GET /instructor-candidates?q=` (JWT, 30/min, mismo Campo Local, sin correo, máximo 10). Escritura `instructor_user_id` o `instructor_name`, como máximo uno. En una fila CLASS se rechaza (`CERTIFICATE_IMPORT_HONOR_INSTRUCTOR_NOT_ALLOWED`). Al crear el lote, un instructor inválido no rompe el alta: la fila nace `NEEDS_REVIEW` con el código en `rejection_reason`.
- **Aprobación e instructor (D7).** Sin fila previa de `users_honors`: se copia el instructor del ítem. Fila aún no `APPROVED`: el instructor del ítem, si trae, reemplaza al declarado; si no trae, se conserva el existente (nunca se borra por omisión). Fila ya `APPROVED` (misma fecha): se completa si no tenía; si tenía **otro**, se conserva el existente y se marca `instructor_conflict` en la respuesta, el detalle admin y el evento `ITEM_APPROVED`. La fecha se compara contra `completed_at ?? date` de la especialidad aprobada.
- **Fechas.** `completed_at` entre 1960-01-01 y hoy (`CERTIFICATE_IMPORT_DATE_TOO_OLD`, `_IN_FUTURE`, `_INVALID`). `PATCH`/`resubmit` responden 400; al crear sin `mark_as_ready` la fila nace `NEEDS_REVIEW`; con `mark_as_ready: true` la creación responde 400.
- **Lectura.** `ocr_state` y `ocr_error_code` en las respuestas del lote. `OCR_QUEUED` se registra antes de encolar. Una lectura en cola o en curso no se duplica; tras un fallo, `process-ocr` de nuevo reintenta. Un reproceso solo descarta filas que el miembro no tocó (sin catálogo, instructor ni ediciones).
- **Páginas y archivo.** El OCR trabaja por archivo y por página (tope de 5 páginas por documento). Cada fila guarda `source_file_id` y `source_page`; cada archivo, `page_count`.
- **Borrar borrador.** `DELETE /certificate-bulk-imports/:batchId`: 404 si no es del usuario, 409 `CERTIFICATE_IMPORT_BATCH_NOT_DELETABLE` (ya no es `DRAFT` o tiene solicitudes institucionales) y 409 `CERTIFICATE_IMPORT_OCR_IN_PROGRESS`. Borra filas, archivos y eventos en cascada y, después del commit, los objetos de R2 (mejor esfuerzo); no queda traza en base, solo en el log.
- **Migraciones.** M1 `20261010120000_certificate_import_honor_instructor` y M2 `20261010130000_certificate_import_ocr_pages`. Estado por rama de Neon y procedimiento: `docs/deployment/DEPLOYMENT-GUIDE.md` §0.5.

## Despliegue

El orden es schema aditivo, backend con la cola apagada si no hay Redis, y después los clientes. Sin Redis o sin una vía de lectura disponible no hay lectura exitosa y el expediente válido puede completarse a mano. Nunca subir ADC personal a Render ni generar claves de cuenta de servicio o API keys: la organización bloquea las claves y el diseño es keyless.

Estado del OCR automático (2026-10-07), distinguiendo local de desplegado:

- **Aprobado en local** (`PASS_LOCAL_SLICE`): contrato HMAC v1, ledger Firestore y cuota (probado con emulador), contención PDF en Render, handler del proxy con Vision simulado y adaptador `remote` del backend.
- **No desplegado**: no existen Cloud Run, Firestore, Secret Manager ni el modo `remote` en Render. Los servicios de Render están en plan Free (512 MB, 0,1 CPU). El entrypoint de producción del proxy sigue en implementación. El humo con Vision real no se ejecutó.
- `OCR_MODE` elige el proveedor: `direct` (ADC en la Mac) o `remote` (proxy). Es obligatorio con `NODE_ENV=production`; un `remote` incompleto impide el arranque y no cae a ADC.

Flujo `remote`: Render lee el comprobante sellado, valida y cuenta las páginas del PDF y envía el Buffer firmado al proxy; el proxy reserva hasta 400 páginas por día UTC y por entorno (compartidas entre usuarios), confirma `CALLING` en Firestore y hace una sola llamada a Vision. Una incertidumbre (crash, plazo, red, respuesta perdida) pasa a revisión manual sin segunda llamada; no hay exactly-once. El texto OCR nunca se guarda en el ledger. Ver [runbook](../guides/google-vision-certificate-ocr.md), [infraestructura de preproducción](../guides/ocr-proxy-preprod-infra.md) y [ADR 11](../api/ARCHITECTURE-DECISIONS.md). Ante una falla, se dejan de aceptar cargas y aprobaciones nuevas; la lectura y la auditoría se conservan. No se borran hechos ya acreditados ni se restauran índices viejos. `scripts/audit-certificate-imports.ts` solo informa y rechaza `--apply`. No usa `DATABASE_URL`.

### Estados de la bandeja institucional

Vigentes en `institutional_certificate_requests`. Solo el superadministrador decide. En HTTP, Campo Local, admin genérico y Unión reciben `GUARD_PERMISSION_DENIED` en el guard de la bandeja. Si la petición llega al servicio, responde `CERTIFICATE_IMPORT_INSTITUTIONAL_FORBIDDEN`. Unión pasa el alias de Campo Local en la bandeja común y el servicio responde `CERTIFICATE_IMPORT_REVIEWER_SCOPE_REQUIRED`.

| Estado | Significado |
|---|---|
| `PENDING_REVIEW` | Solicitud enviada, con comprobante confirmado. Un periodo faltante bloquea la aprobación y no rechaza el documento. |
| `APPROVED` | El superadministrador validó el expediente. No significa que la clase quedó inscrita. |
| `REJECTED` | Rechazo con motivo visible para el solicitante. La decisión queda inmutable. |

### Errores públicos

Ya usados por el runtime, como `BadRequestException` con mensaje estable:

- `CERTIFICATE_IMPORT_DATE_TOO_OLD`, `CERTIFICATE_IMPORT_DATE_IN_FUTURE`, `CERTIFICATE_IMPORT_DATE_INVALID`: `completed_at` fuera de 1960-01-01..hoy o no es una fecha real.
- `CERTIFICATE_IMPORT_HONOR_INSTRUCTOR_NOT_ALLOWED`: instructor en una fila CLASS.
- `CERTIFICATE_IMPORT_CLASS_CLUB_TYPE_MISMATCH`: `club_type_id` no coincide con el de la clase.
- `CERTIFICATE_IMPORT_BATCH_NOT_DELETABLE` (409) y `CERTIFICATE_IMPORT_OCR_IN_PROGRESS` (409): borrado de borrador.
- `HONOR_INSTRUCTOR_AMBIGUOUS`, `HONOR_INSTRUCTOR_INVALID`, `HONOR_INSTRUCTOR_SELF` (400): comparten código con «Mis especialidades».
- `CERTIFICATE_IMPORT_YEAR_NOT_FOUND`
- `CERTIFICATE_IMPORT_YEAR_AMBIGUOUS`
- `CERTIFICATE_IMPORT_ITEM_MISSING_CLASS`
- `CERTIFICATE_IMPORT_ITEM_MISSING_DATE`
- `CERTIFICATE_IMPORT_FILE_REQUIRED`
- `CERTIFICATE_IMPORT_INSTITUTIONAL_REVIEW_REQUIRED`: Guía Mayor Avanzado (`GM-02`) o Instructor (`GM-03`). Campo Local no crea `enrollments`. Ya no lo lanza el envío del lote (Validación GM V2); queda para quien intente decidir una fila institucional desde la bandeja de Campo Local.
- `CERTIFICATE_IMPORT_FINAL_DATE_CONFLICT`: ya existe un hecho final aprobado con otra fecha civil.
- `CERTIFICATE_IMPORT_ENROLLMENT_RECONCILIATION_REQUIRED`: hay un cursado ordinario del mismo periodo y la aprobación no identifica esa inscripción, o hay más de una fila de Guía Mayor.
- `CERTIFICATE_IMPORT_ENROLLMENT_MISMATCH`: el identificador enviado no es la inscripción de ese usuario, clase y periodo.
- `CERTIFICATE_IMPORT_ENROLLMENT_VERSION_CONFLICT`: `modified_at` de esa inscripción cambió. Hay que volver a leer el detalle.
- `CERTIFICATE_IMPORT_INSTITUTIONAL_FORBIDDEN`: la bandeja institucional no es de Campo Local, admin genérico ni Unión. En HTTP el guard responde antes con `GUARD_PERMISSION_DENIED`.
- `CERTIFICATE_IMPORT_REVIEWER_SCOPE_REQUIRED`: el rol pasó el alias de Campo Local, pero no tiene ámbito sobre el expediente. Unión y división caen aquí en la bandeja común; por eso el admin les oculta la pantalla (gate `exactRoles`, decisión del 2026-10-30).
- `CERTIFICATE_IMPORT_DECISION_IMMUTABLE`: la solicitud ya tiene la decisión contraria.
- HTTP 403 `CERTIFICATE_IMPORT_INSTITUTIONAL_SELF_REVIEW`: el superadministrador intentó decidir su propia solicitud (aprobar o rechazar).
- HTTP 400 `CERTIFICATE_IMPORT_INSTITUTIONAL_DUPLICATE`: al enviar el lote, ya existe una solicitud abierta o aprobada para la misma persona, clase, archivo y fecha.
- `CERTIFICATE_IMPORT_CLASS_NOT_INSTITUTIONAL`: la clase no es Guía Mayor Avanzado ni Instructor.
- `CERTIFICATE_IMPORT_REQUEST_NOT_FOUND`
- `CERTIFICATE_IMPORT_STATUS_INVALID`
- `CERTIFICATE_IMPORT_OCR_UNAVAILABLE`: Redis ausente al encolar, credenciales ADC/autorización no disponibles (`direct`), o proxy no disponible (`remote`): 401/403/503, redirect, plazo de 40 s, o cualquier 429/5xx/504 de plataforma sin sobre v1 válido. Evidencia válida confirmada permite captura manual. No es la cola de validación PDF de `confirm`.
- `CERTIFICATE_IMPORT_OCR_UNSUPPORTED_TYPE`: el comprobante no es JPEG, PNG, WebP ni PDF.
- `CERTIFICATE_IMPORT_OCR_QUOTA`: Vision rechazó la lectura por cuota, o el proxy agotó las 400 páginas diarias del entorno (solo con un sobre v1 `QUOTA` válido). Un 429 de plataforma sin sobre no es cuota.
- `CERTIFICATE_IMPORT_OCR_FILE_TOO_LARGE`: el archivo supera 10 MiB, el tope binario del comprobante.
- `CERTIFICATE_IMPORT_OCR_FAILED`: fallo/deadline, páginas faltantes/duplicadas/extra o con error, ausencia de texto usable, ejecución incierta, conflicto de operación o lease vigente en el ledger (`remote`). Va a revisión manual sin repetir Vision. El archivo sellado válido permanece.
- HTTP 400 `CERTIFICATE_IMPORT_PDF_TOO_MANY_PAGES`: dividir o extraer hasta cinco páginas y volver a subir.
- HTTP 400 `CERTIFICATE_IMPORT_PDF_ENCRYPTED`: quitar contraseña/protección y volver a subir.
- HTTP 400 `CERTIFICATE_IMPORT_PDF_INVALID`: volver a exportar el PDF y subirlo; nunca se muestran detalles internos del parser.
- HTTP 429 `CERTIFICATE_IMPORT_PDF_BUSY`: hay otros archivos en validación. Reintentar el mismo `confirm` en unos segundos. No borrar el staging. Distinto de `CERTIFICATE_IMPORT_OCR_UNAVAILABLE`.

La aprobación de `GM-01` es la confirmación de sustitución: reutiliza la fila existente, la pasa a `HISTORICAL_CERTIFICATE` / `INVESTIDO` y conserva el mismo `enrollment_id`. `investiture_date` es la fecha del certificado. `enrollment_date` de un alta nueva es la fecha técnica del registro, no el inicio del cursado. Un hecho final idéntico solo vincula el comprobante. Cada fila se decide sola. El lote sigue `SUBMITTED` mientras quede alguna fila sin decidir. Pasa a `APPROVED` cuando todas quedaron aprobadas y a `NEEDS_CORRECTION` cuando todas quedaron decididas y al menos una fue rechazada. `PARTIALLY_APPROVED` permanece en el enum y en el filtro de la bandeja para expedientes anteriores; una decisión nueva no lo asigna. Una fila institucional no se decide en esta bandeja: la decide la solicitud institucional y esa decisión actualiza la fila y el lote (ver Validación GM V2).

Si la clase y el periodo ya tienen una inscripción operativa no investida, y no es Guía Mayor, la aprobación debe enviar `reconcile_enrollment_id` y `expected_modified_at`. Eso inviste esa fila, conserva el identificador, `record_kind`, el progreso y `enrollment_date`, y escribe el historial. Sin esos datos la aprobación no cambia la inscripción. El detalle del lote incluye `operational_reconciliation` para esa confirmación. La ficha del usuario enlaza el comprobante sellado del logro y, si la fila es histórica, muestra el progreso archivado sin abrirlo como checklist.
