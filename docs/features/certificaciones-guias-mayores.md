# Certificaciones de Guías Mayores

**Estado**: MOTOR VERSIONADO, IMPLEMENTADO en `development` (migración `20260811180000_configurable_certifications_engine`; backend, admin y app)

## Descripción de dominio

Las certificaciones de Guías Mayores son programas formativos avanzados para miembros investidos. A diferencia de las clases progresivas (secuenciales por edad), son electivas y se configuran como **definiciones versionadas**: cada inscripción queda fijada a una versión `PUBLISHED` inmutable.

Estructura: certificación → versión → módulos → secciones (requisitos) → componentes tipados. El progreso ya no es un toggle booleano por sección; cada requisito sigue estados `DRAFT` → `SUBMITTED` → `APPROVED` | `CHANGES_REQUESTED`, con revisión institucional requisito a requisito y cierre final con comprobante de junta.

## Qué existe (verificado contra código de `development`, 2026-10-04)

### Backend (`CertificationsModule`)

**Controladores:**

| Controlador | Endpoints | Rol |
| --- | ---: | --- |
| `CertificationsController` / `UserCertificationsController` | 8 | Catálogo, inscripción, elegibilidad, progreso, legacy |
| `UserCertificationRequirementsController` | 7 | Borrador, envío, evidencias y actividades asistidas por requisito (`activity-options` pendiente de merge, PR #668 de sacdia-backend) |
| `CertificationCloseoutController` | 7 | Cierre participante + bandeja/certificación final |
| `CertificationReviewController` | 4 | Bandeja y decisión por requisito |
| `AdminCertificationsController` | 8 | Configuración y publicación de versiones |

Referencia canónica: `docs/api/ENDPOINTS-LIVE-REFERENCE.md` §certifications y §Admin - Certifications.

**Servicios principales:** `CertificationsService`, `CertificationEligibilityService`, `CertificationRequirementsService`, `CertificationEvidenceService`, `CertificationReviewService`, `CertificationCloseoutService`, `CertificationDefinitionsService`.

**Dominio puro:** `certification-definition.types.ts`, `certification-state-machine.ts` (transiciones y bloqueos).

**Permisos runtime:**

- Participante/delegado: `user_certifications:read`, `user_certifications:manage`
- Seguimiento en el panel (Certificaciones V2): `user_certifications:read` abre «Inscritos» con filtro territorial; `user_certifications:manage` (retirar) lo conservan `director-lf`, `assistant-lf`, `admin` y `super-admin`. Unión (`director-union`, `assistant-union`), división (`director-dia`, `assistant-dia`) y `assistant-admin` quedan en solo lectura: la migración `20261215100000_certifications_manage_read_only_roles` y el seed les quitan `manage`, así que tampoco inscriben ni redactan o envían requisitos a nombre de otra persona
- Configuración: `certifications:configure`, `certifications:publish`
- Revisión: `certifications:review`, `certifications:certify`

**Legacy (deprecado 2026-08-11):** `PATCH .../progress` responde `410 CERT_LEGACY_ENDPOINT_DEPRECATED` para inscripciones con `certification_version_id`.

### Admin (`sacdia-admin`)

- Configuración de certificaciones en `/dashboard/catalogs/certifications` y `/dashboard/catalogs/certifications/[certificationId]` (cliente `src/lib/api/certifications.ts`).
- Revisión en `/dashboard/certifications/reviews`.
- **Certificaciones V2 «Seguimiento por situación»** (en `development`: sacdia-backend #737, sacdia-admin #352). Pantalla `certifications-list` del catálogo de pantallas (`investiture.ts`): `viewAny` = `user_certifications:read`; la capacidad `withdraw` (`user_certifications:manage`) reemplaza a `manage`, que colgaba de un `PATCH .../progress` que no existe. `/dashboard/certifications` y `/dashboard/certifications/[id]` validan `canViewScreen(user, "certifications-list")`.
  - `/dashboard/certifications`: con una sola certificación activa redirige a su detalle; con varias muestra una lista compacta (nombre, versión, duración, módulos y requisitos).
  - `/dashboard/certifications/[id]`: seguimiento por situación. Cabecera con nombre, «Versión N», duración y conteo de módulos y requisitos, y accesos a «Ver programa», a la bandeja (si puede abrir `certifications-reviews`) y a «Configurar en Catálogos» (con `certifications:configure`). Barra con selector de campo (solo si `scope.local_fields` trae más de uno) y búsqueda por nombre, club o sección. Cinco cifras que filtran: esperan revisión, esperan al participante, sin movimiento 30+ días, listos para cierre (`READY_FOR_CLOSEOUT`) y certificados (`CERTIFIED`). Lista agrupada por situación (`revision`, `participante`, `parado`, `avanzando`; «Cerrados» plegado) con persona, «Ahora» (siguiente paso), avance («12 de 19» y enviados), espera en días (marcada desde 10 días en revisión) y estado. Hoja lateral de la persona, con navegación j/k, que lista «Por atender» (requisitos enviados y con cambios) y el resto por módulo, solo lectura; sus datos salen de `GET .../progress`.
  - **Retirar**: AlertDialog con motivo obligatorio (3 a 500 caracteres) que llama a `POST .../withdraw`. Sin la capacidad `withdraw`, o con un estado que no lo permite (solo `ENROLLED`, `IN_PROGRESS`, `READY_FOR_CLOSEOUT` y `CHANGES_REQUESTED`), el botón queda deshabilitado con el motivo visible. Tras retirar, toast y recarga.
  - `/dashboard/certifications/[id]/program`: «Ver programa», tablero por módulo (completos, con enviados, con cambios y el requisito que más se atora) con `requirement-stats`, y los requisitos de la versión publicada con «Obligatorio».
  - **Edición manual del avance retirada**: se borraron `UserProgressSheet` (casillas y Guardar), el cliente del `PATCH` de progreso, `enrolled-users-panel` y `certifications-browser`. La hoja de la persona no edita nada.

### App (`sacdia-app`)

- Flujo por requisito en `lib/features/certifications`: `requirement_detail_view.dart` (borrador, envío, presign/confirm de evidencias) y `certification_closeout_view.dart` (cierre).
- Entradas de navegación (2026-08-12): chip "Certificaciones" en el tab Clases del bottom nav (`classes_list_view.dart` → `/home/certifications`) y sección "Mis Certificaciones" en el perfil (`profile_certifications_section.dart`, grid 3 columnas espejo de "Mis Clases", tap → `CertificationProgressView`). Antes el módulo solo era alcanzable por deep link de push.
- Elegibilidad en detalle (2026-08-12): la vista de detalle consume `GET .../eligibility` (`certificationEligibilityProvider`) y muestra la sección "Requisitos de inscripción" con cada regla evaluada (✓/✗ + motivo por `reason_code`); el CTA de inscripción se deshabilita si `eligible=false` o si la versión no tiene reglas configuradas. `CERT_ELIGIBILITY_REQUIRED` y `CERT_ALREADY_ENROLLED` se mapean a mensajes localizados como respaldo.

#### Rediseño con la estructura de Mis clases (2026-11-21)

Pendiente de merge (PR #277 de sacdia-app; depende del PR #668 de sacdia-backend). Cuando se integre reemplaza las entradas de arriba:

- **Acceso:** grupo "Certificaciones" en Mis clases y fila en Explorar, visibles solo para quien es elegible o ya está inscrito (`certificationsAccessProvider`, `keepAlive` registrado en `profile_scope_registry.dart`). El chip, `MyCertificationsView`, `CertificationDetailView` y `CertificationProgressView` se eliminan.
- **Pantallas:** catálogo (`certifications_list_view.dart`, como "Clases por club"); certificación (`certification_view.dart`, `/certification/:id`: resumen de requisitos requeridos, "Por atender", módulos y Cierre bloqueado hasta tener todo aprobado); módulo (`certification_module_view.dart`, `/certification/:id/module/:moduleId`) con requisitos agrupados por estado. `/certification/:id/progress/:enrollmentId` redirige a la certificación.
- **Requisito:** panel de estado (`SacStatePanel`) con la nota del campo local una sola vez; las evidencias subidas se listan con su URL firmada; la actividad vinculada se elige de las asistidas (`activity-options`); un solo botón, y tras enviar la pantalla pasa a «Enviado» sin cerrarse. El envío usa el `lock_version` que devuelve el GET del requisito.
- **Estados:** `completion_status` puede llegar como booleano o como texto (`completionStatusFromJson`). Las fechas de actividad (`activity_date`, columna `date`) se leen como día de calendario para no mostrarse un día antes al oeste de UTC.

#### Certificaciones V2: contrato del backend (sacdia-backend #737)

- `GET /certifications/certifications/:id/enrollments` pasa de `certifications:configure` a `user_certifications:read` con filtro territorial en el servicio (`CertificationEnrollmentsService`, usa `ActorScope` y `MemberTerritoryScopeService`): una fila por persona con `situation`, `waiting_since`, resumen de requisitos obligatorios, fechas, `counts` y `scope`. Detalle y reglas de `situation` en `docs/api/ENDPOINTS-LIVE-REFERENCE.md`.
- `GET .../enrollments/requirement-stats` (nuevo) alimenta el tablero «Ver programa».
- El catálogo público (`GET /certifications/certifications` y `/:id`) solo cuenta y muestra la versión `PUBLISHED` vigente, y agrega `version`, `requirements_count`, `required` y `sort_order`; no quita campos, así que la app Flutter no cambia.
- `POST .../withdraw` (nuevo) con motivo; el `DELETE` del participante ahora también registra al actor en el evento `WITHDRAWN`.
- Migración `20261215100000_certifications_manage_read_only_roles` (solo DML, idempotente) y el mismo `DELETE` al final del bloque de permisos del seed `role-permissions.seed.sql`: quitan `user_certifications:manage` a `director-union`, `assistant-union`, `director-dia`, `assistant-dia` y `assistant-admin`.

### Base de datos

Modelos nuevos/ampliados (ver `docs/database/SCHEMA-REFERENCE.md`):

- Definición: `certification_versions`, `certification_eligibility_rules`, `certification_requirement_components`
- Ejecución: `users_certifications` (+ `certification_version_id`, `status`, `lock_version`), `certification_section_progress` (+ `status`, `enrollment_id`), `certification_component_responses`, `certification_evidences`, `certification_review_events`, `certification_closeout_evidences`
- Proyección legacy retirada: `certification_module_progress`. El `PATCH .../progress` legacy se quitó en el PR #687 de sacdia-backend, y la migración `20261127090000_drop_certification_module_progress` (PR #688 de sacdia-backend) borra la tabla. Está aplicada en las tres ramas de Neon (2026-11-29). El progreso del usuario y el listado de inscritos del admin cuentan secciones requeridas aprobadas de la versión de cada inscripción. Certificaciones V2 no agrega tablas ni columnas.

## Requisitos funcionales (motor versionado)

1. Elegibilidad configurable por versión (`MIN_AGE`, `BAPTIZED`, `INVESTED_CLASS`, `ACTIVE_CLUB_TYPE`, `ACTIVE_ROLE`); evaluada al inscribir y expuesta en endpoint de elegibilidad.
2. Una inscripción activa por usuario/certificación; fijada a versión publicada vigente. No se puede reinscribir sobre una certificación ya otorgada o en revisión final, aunque la fila esté inactiva (ver «Mutabilidad de la inscripción»).
3. Requisitos editables solo en `DRAFT` o `CHANGES_REQUESTED`, y solo mientras la inscripción esté en `ENROLLED`, `IN_PROGRESS`, `CHANGES_REQUESTED` o `READY_FOR_CLOSEOUT`.
4. Evidencias privadas en R2 con presign/confirm; MIME allow-list y máximo 10 MiB.
5. Revisión institucional por requisito con bandeja propia (no `evidence-review`).
6. Cierre: todos los requisitos obligatorios `APPROVED` + comprobante de junta confirmado → `submit-final` → revisión final → `certify`.
7. Historial append-only en `certification_review_events`.

## Mutabilidad de la inscripción (2026-10-12, backend #477)

| Operación | Regla |
|---|---|
| Abandonar (`DELETE /certifications/users/:userId/certifications/:certificationId`) | 409 `CERT_ENROLLMENT_NOT_ABANDONABLE` en `CERTIFIED`, `APPROVED` y `SUBMITTED_FOR_FINAL_REVIEW`. En `ENROLLED`, `IN_PROGRESS`, `READY_FOR_CLOSEOUT` y `CHANGES_REQUESTED` la inscripción pasa a `WITHDRAWN` con `active=false` y un evento `WITHDRAWN`. `EXPIRED` se conserva y solo se desactiva. Un `WITHDRAWN` activo (fila inconsistente) solo se desactiva. La escritura se condiciona al estado leído: si un revisor movió la inscripción en medio, 409 `CERT_CONCURRENT_UPDATE` |
| Inscribir (`enrollUser`) | 409 `CERT_ALREADY_ENROLLED` si hay inscripción activa **o** una fila histórica inactiva en `CERTIFIED`, `APPROVED` o `SUBMITTED_FOR_FINAL_REVIEW` (abandonos anteriores al guard). Las filas inactivas `WITHDRAWN` y `EXPIRED` sí permiten reinscribir |
| Borrador, envío y evidencias de requisitos | `assertEnrollmentEditable`: la inscripción debe estar en `ENROLLED`, `IN_PROGRESS`, `CHANGES_REQUESTED` o `READY_FOR_CLOSEOUT`; si no, 409 `CERT_REQUIREMENT_LOCKED` con `details.entity = 'enrollment'`. `READY_FOR_CLOSEOUT` se permite a propósito para los requisitos opcionales |
| Componente `FILE_EVIDENCE` | Cuenta como completo solo con al menos una evidencia `CONFIRMED` y activa. Una respuesta vacía creada por `presign` ya no basta |
| Revisión (`approve`, `request-changes`) | Exige inscripción activa: sobre una abandonada responde 404 `RECORD_NOT_FOUND`. Detalle y descarga de evidencia siguen leyendo filas históricas dentro de scope |

## Decisiones de diseño

- **Versiones inmutables:** solo `DRAFT` es editable; publicar retira la versión anterior.
- **Paths de participante:** `/users/:userId/certification-enrollments/:enrollmentId/requirements/:requirementId/...` (contrato del plan base; ownership validado sobre la inscripción activa).
- **Bandeja propia:** estados `APPROVED`/`CHANGES_REQUESTED`, distintos de clases/honores (`VALIDATED`/`REJECTED`). Ver ADR #8 en `docs/api/ARCHITECTURE-DECISIONS.md`.
- **Browse vs progresión:** `certifications:read` (catálogo) separado de `user_certifications:*`. Ver `docs/canon/runtime-user-certifications.md`.

## Flujo operativo

Detalle paso a paso: [`certificaciones-guias-mayores-revision-workflow.md`](certificaciones-guias-mayores-revision-workflow.md).

## Gaps y pendientes

- Reportes administrativos por club/campo local.

## Prioridad y siguiente acción

- **Media:** reportes administrativos por club/campo local.
- **Siguiente acción concreta:** reportes administrativos por club/campo local.
