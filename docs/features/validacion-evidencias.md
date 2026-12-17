# Validacion de Evidencias

**Estado**: IMPLEMENTADO

## Descripcion de dominio

La validacion de evidencias es el proceso mediante el cual un coordinador o administrador revisa las evidencias subidas por miembros para el cumplimiento de requisitos de clases progresivas y honores. Las carpetas anuales no pasan por esta cola generica: mantienen carga de archivos e imagenes y se revisan dentro del flujo propio de Annual Folders.

Las evidencias pueden ser archivos (fotos, PDFs, documentos) que demuestran la realizacion de actividades, competencias evaluadas o logros alcanzados. El flujo de validacion incluye: (1) el miembro o consejero sube evidencias, (2) las evidencias quedan pendientes de revision, (3) el validador revisa el archivo y aprueba o rechaza con motivo, (4) se genera un audit trail de cada accion de validacion.

## Que existe (verificado contra codigo)

### Backend (EvidenceReviewModule)
- **Modulo nuevo**: `src/evidence-review/`
- **9 endpoints**:
  - `GET /api/v1/evidence-review/pending` — Listar evidencias pendientes, la más antigua primero (filtros: `type=class|honor`, `q`, `local_field_id`, `club_id`, `club_type_id`, `page`, `limit`; un parámetro desconocido responde 400). Cada ítem trae `due_at`, `is_late`, club, tipo de club y campo local; la respuesta suma `late_total`
  - `GET /api/v1/evidence-review/summary` — Conteos por pestaña (`honor`, `class`: `pending`, `late`, `oldest_submitted_at`), pendientes de propuestas de instructor (`null` si quien llama no las revisa) y opciones de filtro
  - `GET /api/v1/evidence-review/resolved` — Decisiones de los últimos 30 días (`type=honor|class|proposal`, mismos filtros), la más reciente primero
  - `GET /api/v1/evidence-review/:type/:id` — Detalle de evidencia con archivos
  - `POST /api/v1/evidence-review/:type/:id/approve` — Aprobar evidencia
  - `POST /api/v1/evidence-review/:type/:id/reject` — Rechazar evidencia (reason required)
  - `POST /api/v1/evidence-review/bulk-approve` — Aprobacion masiva (mismo tipo)
  - `POST /api/v1/evidence-review/bulk-reject` — Rechazo masivo (mismo tipo)
  - `GET /api/v1/evidence-review/:type/:id/history` — Historial de validacion
- Guards: JwtAuthGuard, GlobalRolesGuard (admin, super-admin, coordinator, con sus alias) y `validation:review`
- **Un solo plazo**: `EVIDENCE_REVIEW_OVERDUE_DAYS` (7 días, `src/evidence-review/evidence-review-sla.ts`) fija `due_at` (`submitted_at` + 7 días), `is_late`, `late_total`, `late` del resumen y los conteos de `/review-queues/counts`. Las propuestas de instructor no tienen plazo: el panel solo muestra su antigüedad.
- **Búsqueda**: `q` busca por miembro, especialidad, clase o módulo sin distinguir mayúsculas ni tildes (máx. 100 caracteres). `local_field_id`, `club_id` y `club_type_id` filtran por la asignación activa del miembro dentro del alcance de quien llama; todo se resuelve en la base de datos.
- **Resueltas**: salen de la fila que registró la decisión (`validated_by_id` / `validated_at`; en propuestas, `reviewed_by_id` / `reviewed_at`). Las especialidades aprobadas por carga de certificado se excluyen con `validated_at > submitted_at`, porque se aprueban en el mismo instante en que se envían. Las propuestas solo aparecen para revisores de Campo Local.
- **Conteos de bandejas**: `/review-queues/counts` mide `honors` (cola de especialidades) y `evidence` (solo requisitos de clase) con el mismo alcance y regla que `summary`; ninguna evidencia se cuenta dos veces.
- **Paquete de especialidad**: `GET /evidence-review/honor/:id` suma `parent_id` y `full_label` a cada requisito del `honor_review_packet`.
- **Decisión desde el panel**: las especialidades se deciden por `POST /evidence-review/honor/:id/approve|reject`, no por `/validation/:entityType/:entityId/review` (cuyo DTO ahora acepta `approved` y `rejected` en cualquier combinación de mayúsculas).

### Admin (sacdia-admin)
- **Pagina**: `/dashboard/clubs/validations`, «Especialidades y clases» (Especialidades y clases V2, en `development`: sacdia-backend #751 y sacdia-admin #364). Pestañas `?tab=honors` (Especialidades, la predeterminada), `classes` (Requisitos de clase), `instructors` (Instructores, solo con la capability `honors.review_instructor_proposals`) y `resolved` (Resueltas, últimos 30 días). Los valores viejos de `?tab=` se mapean: `pending` a `honors`, `evidence`, `sections` y `modules` a `classes`, `history` a `resolved`; `certificates` sigue yendo a `/dashboard/certificate-bulk-imports`. Ya no existe la ruta `/dashboard/evidence-review`.
- **Acceso**: pantalla `validations-investitures` del catálogo de pantallas, con la capability existente `coordination.hub_view` (super-admin, admin, assistant-admin, coordinadores y Campo Local, el mismo conjunto de roles que el guard de `/evidence-review`). Unión y División la pierden. No hay capability nueva ni cambio en las variables `SACDIA_*_CONTRACT_REF`.
- **Componentes**: `src/components/clubs/validations/` (`validations-client`, `queue-table`, `queue-filters`, `review-sheet`, `review-bodies`, `evidence-files`, `queue-model`, `queue-decisions`)
- **Lista por pestaña**: cada fila muestra la insignia de la especialidad (o de la clase), categoría, club con el logo de la sección del tipo de club en columna propia y el plazo (`due_at` / `is_late`); la pestaña Instructores solo muestra antigüedad.
- **Búsqueda y filtros en el servidor**: texto, campo local, club y tipo de club viajan en la URL (`q`, `local_field_id`, `club_id`, `club_type_id`, `page`, `limit`) y se resuelven en el backend con paginación.
- **Hoja de revisión única**: las especialidades, los requisitos de clase y las propuestas de instructor se revisan en la misma hoja de 672 px. «Aprobar y seguir» decide y abre el siguiente de la pestaña; `j` y `k` recorren las filas.
- **Redirección**: `/dashboard/honor-instructor-proposals` ya no es una pantalla; redirige a `/dashboard/clubs/validations?tab=instructors`.
- **File gallery preview**: Visualizacion de archivos con preview de imagenes y PDFs
- **URLs firmadas**: El detalle de revision devuelve URLs firmadas de corta duracion para archivos privados de clases y honores; el admin no debe consumir rutas R2 privadas crudas.
- **Visor PDF local**: La hoja de revisión pide el detalle al backend (`GET /evidence-review/:type/:id`), que firma cada archivo por 5 minutos. Mientras la hoja está abierta, el admin vuelve a pedir el detalle cada 4 minutos para que las URLs no venzan. Al abrir un PDF, el navegador descarga la URL firmada directo desde R2 y la muestra como `blob:` dentro del panel; no pasa por funciones de Vercel ni por una ruta del admin. Requiere una regla CORS en los buckets de R2 para el origen del admin. Si una imagen no carga, la miniatura y el visor muestran la tarjeta del archivo con su nombre (admin #364).
- **Zoom de imagenes**: El visor de imagenes agranda el tamano real del elemento, no usa `transform: scale`, para que el contenedor scrollable permita recorrer toda la imagen ampliada.
- **Modo de trabajo de honores**: En evidencias de honores, el panel muestra si la especialidad fue trabajada dentro de la app (`IN_APP`) o fuera de la app (`EXTERNAL`) antes de revisar archivos/requisitos.
- **Bulk operations**: Aprobar varios solo existe en «Requisitos de clase» (`POST /evidence-review/bulk-approve`, `type=class`). Rechazar es siempre de uno en uno, con motivo de 5 a 500 caracteres. Las especialidades y las propuestas se deciden una por una.
- **Audit trail**: Timeline de acciones de validacion por evidencia

### Base de datos
- **Nuevo campo**: `folders_section_records.rejection_reason` — VARCHAR para motivos de rechazo
- **Nuevo FK**: `evidence_files.user_honor_id` — FK a `users_honors(user_honor_id)` para evidencias de honores
- Reutiliza tablas existentes: `class_section_progress`, `users_honors`, `evidence_files`

## Requisitos funcionales

1. Coordinadores deben poder ver las evidencias pendientes de especialidades y de requisitos de clase, cada una en su pestaña
2. Las evidencias deben poder filtrarse por tipo (`class` u `honor`), texto, campo local, club y tipo de club, y debe poder consultarse lo decidido en los últimos 30 días
3. Cada evidencia debe poder visualizarse con preview de archivos antes de validar
4. La aprobacion requiere solo confirmacion; el rechazo requiere motivo obligatorio
5. Debe soportar aprobacion masiva de requisitos de clase (el rechazo es siempre individual)
6. Cada accion de validacion debe quedar registrada en un audit trail
7. El historial de validacion debe ser consultable por evidencia

## Decisiones de diseno

- **Modulo independiente**: EvidenceReviewModule separado de Annual Folders y HonorsModule para mantener responsabilidad unica
- **Vista unificada limitada**: Un solo punto de entrada para clases y honores evita mezclar la cola generica con el scoring anual de carpetas
- **Carpetas anuales con cola propia**: La Carpeta Anual de Evidencias no se busca por UUID en el panel. `/dashboard/clubs/evidence-folders` (la ruta vieja `/dashboard/annual-folders/evaluate` solo redirige) consume `GET /annual-folders/evaluation/queue` para listar carpetas por club, sección, campo, unión, plantilla y año, y la agrupa por situación de la carpeta (pestañas con conteos del servidor). Las evidencias de una carpeta anual solo se ven en el panel: sin «Descargar» ni «Abrir original». Ver `annual-folders-scoring.md`, «Carpetas de evidencias V1».
- **Bulk por tipo**: Las operaciones masivas solo permiten evidencias del mismo tipo para evitar inconsistencias de flujo. El panel solo ofrece aprobar varios en requisitos de clase; una especialidad necesita revisar sus archivos y requisitos uno a uno.
- **File gallery**: Preview inline evita la necesidad de descargar archivos para validar
- **Nombre visible normalizado**: Las evidencias subidas por usuarios se muestran como `Evidencia 01`, `Evidencia 02`, etc. El contexto (usuario, fecha, sección/requisito) queda como metadata; las claves técnicas de storage siguen siendo únicas y no se usan como nombre visible.
- **No exponer storage privado**: La cola de revision debe resolver archivos mediante URLs firmadas generadas por backend. Mostrar `file_url` crudo de R2 en `<img>`, `<iframe>` o links rompe previews y expone errores XML de autorización.
- **Sin proxy de PDF**: El admin no tiene una ruta server-side para PDF; el visor descarga la URL firmada desde el navegador. La seguridad depende de que el backend solo firme archivos del detalle que el revisor puede ver y de la vigencia corta de la firma.

## Gaps y pendientes

- Sin metricas de tiempos promedio de validacion por tipo de evidencia
- Sin notificaciones push al miembro cuando su evidencia es validada/rechazada
- Sin exportacion de reportes de validacion

## Estado de implementacion

- Backend: EvidenceReviewModule con 9 endpoints (suma `summary` y `resolved`), sin migración
- Admin: «Especialidades y clases» V2 con cuatro pestañas, hoja de revisión única, gallery preview, aprobación masiva de requisitos de clase y audit trail
