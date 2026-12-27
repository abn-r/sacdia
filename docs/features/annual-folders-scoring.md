# Calificacion de Carpeta Anual de Evidencias (Annual Folders Scoring)

**Estado**: IMPLEMENTADO

## Descripcion de dominio

Sistema de calificacion para la Carpeta Anual de Evidencias. Permite al campo local evaluar las secciones de evidencia de cada club, asignar puntos, y generar rankings por tipo de club con categorias de premios configurables para la premiacion de fin de ano.

La Carpeta Anual de Evidencias conserva su propio flujo de carga de archivos e imagenes. No forma parte de la cola generica `EvidenceReview` (reservada para clases y honores); se carga, envia, evalúa y confirma dentro del módulo `annual-folders`.

## Que existe (verificado contra codigo)

### Backend (NestJS)

- **EvaluationModule**: evaluar secciones (`POST /:folderId/sections/:templateSectionId/evaluate`; el parámetro se llamaba `:sectionId`, la URL no cambia; backend PR #615, 2026-11-04), confirmar union (`POST .../confirm-union`), reabrir secciones (`POST .../reopen`), listar evaluaciones (`GET /:folderId/evaluations`), nota de revisor por evidencia (`PATCH evidences/:evidenceId/reviewer-note`). Recalculo de totales en transaccion. En `development` (sacdia-backend #747): `evaluate` también rechaza (`decision: REJECTED` con `reason`), cada acción del flujo escribe un evento en el historial del apartado (`annual_folder_section_reviews`), los totales cuentan los puntos desde que el campo valida y `close` sigue la regla de cierre de «Carpetas de evidencias V1» (más abajo).
- **AwardCategoriesModule**: CRUD completo en `/award-categories`. Catalogo reutilizable sin FK de ano. Soft-delete.
- **RankingsModule**: `GET /annual-folders/rankings` (con filtros club_type, year, category), `GET .../club/:enrollmentId`, `POST .../recalculate`. Cron nocturno a las 2 AM. Dense ranking idempotente en transaccion.
- **Schema**: 3 modelos nuevos (`annual_folder_section_evaluations`, `award_categories`, `club_annual_rankings`) + campos de scoring en `folder_template_sections`, `folder_templates`, `annual_folders` + lifecycle explícito de plantillas (`folder_template_status_enum`).
- **11 permisos RBAC**: `annual_folder_templates:*`, `annual_folders:evaluate`, `award_categories:*`, `rankings:read/recalculate`; con Carpetas de evidencias V1 se suma `annual_folders:read` (solo consulta), en `development` (sacdia-backend #747)
- **72 tests unitarios** (evaluation 27 + award-categories 23 + rankings 22)

### Admin (Next.js)

- La entrada principal del módulo es la cola de revisión `/dashboard/clubs/evidence-folders` (en `development`: sacdia-admin #359, «Carpetas de evidencias V1», versión «Pestañas y bandeja»). Cinco pestañas exclusivas por situación de la carpeta (`por_evaluar`, `en_union`, `con_el_club`, `lista_para_cerrar`, `cerrada`) con los conteos del servidor en una sola llamada; filtros de búsqueda y tipo de club (campo y unión solo si el rol ve varios); columnas de sección (logo propio), carpeta, apartados, puntos, antigüedad del envío y plazo. Las rutas `/dashboard/annual-folders` y `/dashboard/annual-folders/evaluate` solo redirigen a esa cola. Detalle en «Carpetas de evidencias V1».
- Template forms alineados con ranking anual: la plantilla muestra el presupuesto efectivo de `annual_evidence_folder.max_points`, no expone puntos manuales de plantilla, y cada seccion configura solo los puntos asignados que deben sumar exactamente el total requerido antes de publicar.
- Plantillas con lifecycle: `DRAFT` se puede editar/eliminar; publicar cambia a `PUBLISHED`, la bloquea y la habilita para generar carpetas; `PUBLISHED`/`ARCHIVED` se reutilizan con "copiar como borrador" para el siguiente año.
- El panel ya no sube evidencias, no envía apartados ni la carpeta, ni crea carpetas (sacdia-admin #359): esas acciones viven en la app del club. Se eliminó la ruta `[folderId]/view` («Ver como club») con `FolderClientPage`, el diálogo de carga de evidencias y el botón de crear carpeta por sección. La carpeta de una sección se crea y se llena desde la app (`GET/POST /club-sections/:sectionId/annual-folder`, `POST /annual-folders/:folderId/sections/:sectionId/submit` y `POST /annual-folders/:folderId/submit`) sin pedir UUIDs.
- Revisión de una carpeta (`/dashboard/clubs/evidence-folders/:folderId`, `SplitInbox`): cabecera con puntos, apartados, mínimo, plazo y «Cerrar carpeta»; lista de apartados con chip de estado (Sin enviar, Por evaluar, En unión, Evaluado, Rechazado, Sin evaluar al cierre), puntos y número de evidencias; panel con vista grande de la evidencia (miniaturas y ←/→, j/k cambian de apartado), nota del revisor por evidencia (`PATCH evidences/:evidenceId/reviewer-note`), formulario por rol y estado (el campo guarda puntos y nota, o rechaza con motivo; la unión confirma o rechaza en `PREAPPROVED_LF`; un apartado decidido se puede reabrir con confirmación) e «Historial del apartado». Las evidencias solo se ven: el visor no tiene «Descargar» ni «Abrir original». Un botón que el rol no puede usar se ve desactivado, sin texto de motivo. Debajo de 1024 px se ve la lista y el panel ocupa el ancho completo, con «Volver». La carpeta se abre por `?folder=` solo como navegación interna.
- Pagina de rankings: leaderboard con filtros, medallas top 3, recalculo manual
- «Progreso anual» V2 (en `development`, sacdia-admin #344): la página `/dashboard/annual-folders/rankings` pasa a ser una sola pantalla con tres pestañas (`?tab=clubs|sections|config`): Clubes (resumen por territorio con `GET /annual-rankings/territory-summary`; en un campo local, la tabla en vivo de `GET /annual-rankings` y las secciones sin carpeta evaluada), Secciones (`GET /section-rankings`, de menos a más avance) y Configuración (presupuestos y porcentajes de reconocimiento). El sidebar tiene un solo ítem, «Progreso anual», en lugar del grupo con «Clubes» y «Configuración» y de la entrada «Progreso por sección». Cada club abre su propia página, `/dashboard/annual-folders/rankings/:sectionId?year_id=N`; `.../breakdown`, `/dashboard/annual-folders/ranking-config`, `/dashboard/section-rankings` y `/dashboard/annual-folders/categories` redirigen a la pestaña o a esa página. El admin ya no tiene la tabla de miembros de una sección ni el desglose por miembro. Detalle y rutas en `docs/canon/runtime-rankings.md` §13.
- El recálculo manual lo ve solo quien tenga la capability `recalculate` de la pantalla `annual-folders-rankings` (permiso `rankings:recalculate` y rol `admin`; en `development` (sacdia-backend #725, sacdia-admin #344)). El backend lo exige en `POST /annual-folders/rankings/recalculate` con `@GlobalRoles(admin, super-admin)`; el admin replica esa compuerta porque el backend no tiene capability para esta ruta.
- La configuración de reconocimientos/premios operativos vive en `ranking_tiers` dentro de Configuración de ranking. La ruta legacy `/dashboard/annual-folders/categories` redirige a esa configuración para no mantener dos flujos de premios.
- El estado de cada apartado y la situación de la carpeta se muestran con los chips de la revisión de carpeta; `FolderStatusBadge` se eliminó (sacdia-admin #359).
- Navegacion en sidebar bajo "Carpeta Anual de Evidencias"

### App (Flutter)

- Entidades y modelos actualizados con campos de scoring (`earned_points`, evaluation status)
- Banners de evaluacion y bajo evaluacion
- Cards de seccion con puntos del evaluador y notas
- Apartado de la carpeta (`EvidenceSectionDetailView`): panel en tarjeta `SacStatePanel` con el estado actual (incluye el paso de unión solo si la carpeta lo requiere) y hoja con todos los estados, en lugar de la ruta de pasos; casilla «Agregar» y un solo botón de envío como en los requisitos de clase (sacdia-app #270). Tras enviar, la pantalla se cierra.
- Solo lectura — sin UI de evaluacion

#### Progreso anual (pantalla de la app)

**Actualizado**: 2026-11-19 (`development`; rediseño en sacdia-app #266 y ajuste en #267). La pantalla se llama «Progreso anual» en toda la interfaz (no «ranking»). Código en `lib/features/rankings/` (`ClubRankingsScreen`); ruta `/home/club-rankings` (`RouteNames.homeClubRankings`, acceso rápido del inicio).

- **Datos**: `GET /club-sections/:sectionId/annual-ranking-progress?year_id=` de la sección activa del usuario y del año eclesiástico vigente (contrato en `docs/canon/runtime-rankings.md` §13). Solo muestra el progreso propio, sin lista de otros clubes. Se ve con permiso para clasificaciones de club o de sección (`canViewClubRankings || canViewSectionRankings`); sin él, o sin contexto de club, muestra el estado de sin autorización. Estados: esqueleto, sin año vigente, error de red con reintento, y «no configurado» cuando el backend responde `ANNUAL_RANKING_CONFIG_NOT_FOUND`. *Pull-to-refresh*.
- **Medalla que se llena** (`annual_progress_hero.dart`): encabezado «club · tipo · año», la siguiente medalla dibujada en gris y la misma medalla en color llenándose desde abajo según `puntos actuales / puntos de inicio de la siguiente medalla` (entre 0 y 1; sin siguiente medalla, está llena), con una línea punteada y una píldora con los puntos. «Ver los rangos» abre la hoja de rangos (`annual_tiers_sheet.dart`) con cada medalla que reporta la API, «Desde N pts» y la marca de alcanzada o actual. Cubre los casos de medalla más alta (mensaje de felicitación) y de ninguna medalla configurada (solo el número). Grupo «Este año» con los puntos del año («N de M») y la medalla actual. Los números usan el idioma de la app (1,439 / 10,000).
- **Mapa de bloques** (`annual_points_map.dart`): una columna por eje (con leyenda de colores) y un bloque por componente con puntos máximos mayores a 0. La altura del bloque es proporcional a su `maxPoints` (mínimo 68 de alto, mapa de 380) y se llena con lo ganado, con animación. Los bloques ocupan todo el ancho de su columna (#267). El componente con más puntos por ganar lleva la marca «+N por ganar». Tocar un bloque abre una hoja con los puntos del componente y «Cómo se gana». Los nueve componentes que puede puntuar el backend (`annual_evidence_folder`, `monthly_reports_timeliness`, `finance_compliance`, `institutional_data_completeness`, `activities_registered`, `attendance_participation`, `camporee_events`, `class_investiture_progress` y `sacdia_operational_usage`) tienen una explicación en lenguaje llano tomada de los cálculos del backend; los demás usan un texto genérico.
- **Proyección y pendientes** (`annual_pending_section.dart`): tarjeta «Si entregas la carpeta anual» con los puntos que alcanzarías (puntos actuales más lo que falta del componente de la carpeta), la medalla que alcanzarías o cuántos puntos faltarían para la siguiente; solo aparece si la carpeta cuenta en el puntaje y aún tiene puntos por ganar. Debajo, «Por entregar» con las secciones pendientes de la carpeta anual: pendiente de entrega (ámbar, con fecha límite; en rojo si venció), en validación, validación de unión y en revisión (azul). Tocar una fila abre la carpeta anual (`/home/evidences`); el ítem no trae el id de la sección, así que no hay enlace más fino. Pie fijo «Abrir la carpeta anual», solo si el usuario puede ver la lista de carpetas de evidencias (`clubs-evidence-folders-list`); sin ese permiso las filas son informativas.
- El detalle de miembros y secciones (`MyRankingScreen`, `SectionRankingScreen`, `MemberBreakdownScreen`) es otro flujo y no forma parte de «Progreso anual».

### Base de datos

- `annual_folder_section_evaluations` — UUID PK, FK a `annual_folders` (cascade) y `folder_template_sections`, `earned_points`, `max_points`, `notes`, columnas de auditoria LF (`lf_approved_by`, `lf_approved_at`) y union (`union_approved_by`, `union_approved_at`, `union_decision`), columna `status` (enum `annual_folder_section_status_enum`, default `PENDING`) como fuente unica de verdad del estado de la seccion, unique(`folder_id`, `section_id`)
- `award_categories` — UUID PK, `name`, `description`, `club_type_id` (nullable = todos), `min_points`, `max_points`, `icon`, `order`, `active` (soft-delete)
- `club_annual_rankings` — UUID PK, `club_enrollment_id`, `club_type_id`, `ecclesiastical_year_id`, `award_category_id` (sentinel UUID para general), `total_earned_points`, `total_max_points`, `progress_percentage`, `rank_position`, unique(`enrollment`, `year`, `category`)
- `folder_template_sections` — +`max_points`, +`minimum_points`
- `folder_templates` — +`minimum_points`, +`closing_date`, +`status folder_template_status_enum` (`DRAFT`, `PUBLISHED`, `ARCHIVED`)
- `annual_folders` — +`total_earned_points`, +`total_max_points`, +`progress_percentage`, +`evaluated_at`, +`local_camporee_id`, +`union_camporee_id`, +`requires_union_confirmation` (Boolean, default false)


## Roles y permisos vigentes

- `evidence_folders:read/update` habilita la lectura/carga operativa de evidencias de la carpeta anual. Lo tienen dirección/secretaría del club: `secretary`, `secretary-treasurer`, `deputy-director`, `director`.
- `member`, `counselor`, `instructor` y `treasurer` no tienen `evidence_folders:read/update`; no cargan ni leen esta carpeta desde el flujo anual.
- `annual_folders:submit` envía la carpeta completa a revisión. Lo ejecuta `director`, `secretary` o `secretary-treasurer`; los usuarios operativos envían secciones, no la carpeta completa.
- `annual_folders:evaluate` evalúa (valida, rechaza, reabre, escribe notas de revisor, cierra) y entra a la cola. Lo tienen `super-admin`, `admin`, `assistant-admin`, `director-lf`, `assistant-lf`, `director-union` y `assistant-union`; no envían la carpeta completa en nombre del club. `annual_folders:read` abre la cola y la carpeta **solo para consultar**: lo reciben todos los roles que tienen `evaluate` (para no perder la pantalla) y además `director-dia` y `assistant-dia`, que dejan de tener `evaluate` (copiaban los permisos de `assistant-lf`). Los coordinadores no tienen ni uno ni otro: ya no ven la pantalla. Migración `20261215160000_annual_folders_read_permission` (backend #747).
- Los permisos de club valen para la carpeta de la **sección** donde el usuario tiene el cargo, no para todo el club: un cargo en otra sección del mismo club responde 403 `ANNUAL_FOLDER_FOLDER_ACCESS_DENIED`.
- Cerrar la carpeta (`POST /annual-folders/:folderId/close`) es acción del campo (decisión del 2026-11-02): exige `annual_folders:evaluate` y que el campo local de la carpeta esté en el territorio del actor, la misma regla que evaluar apartados. Los roles de club no cierran su carpeta. Desde Carpetas de evidencias V1 la condición de estado es la regla de cierre (ver «Cierre de la carpeta»), no los estados `submitted` o `evaluated`. División, que solo tiene `annual_folders:read`, no cierra.

## Requisitos funcionales

1. El campo local puede evaluar cada seccion de evidencia asignando puntos (0 a max_points)
2. El campo local puede reabrir secciones evaluadas para que el club ajuste y se re-evalue
3. Los totales del folder se recalculan automaticamente al evaluar/reabrir secciones
4. Una inscripción anual de sección queda primero en `pending_validation` y Campo Local la aprueba desde el panel administrativo. Al aprobar (`pending_validation -> active`) se intenta crear automaticamente su Carpeta Anual de Evidencias cuando existe template vigente; si no existe template, la inscripción queda activa y la carpeta puede crearse manualmente por flujo interno con `POST /annual-folders/enrollments/:enrollmentId` o desde la UX de club con `POST /club-sections/:sectionId/annual-folder` sin exponer UUIDs al usuario.
5. El envío de sección y de carpeta completa respeta `folder_templates.closing_date`; la evaluación institucional sigue permitida después del cierre.
6. La carpeta completa solo puede enviarla dirección/secretaría del club cuando todas las secciones requeridas tienen submission y evidencia vigente.
4. Las categorias de premios son configurables y reutilizables entre anos
5. Los rankings se pre-calculan con un cron nocturno (dense ranking)
6. Los rankings se filtran por tipo de club, ano eclesiastico, categoria y campo local (`local_field_id`) cuando se necesita comparar clubes dentro de una asociación/campo. El backend valida el alcance jerárquico del usuario y puede inferir el campo local desde la asignación activa de club o el perfil efectivo cuando el filtro no viene explícito.
7. La app muestra un scorecard de progreso anual de su propia sección (`/club-sections/:sectionId/annual-ranking-progress`): puntos actuales, máximo anual, reconocimiento, ejes (`axes`), componentes y pendientes; no muestra el leaderboard de otros clubes.
8. El panel administrativo puede consultar el leaderboard por campo local/año/tipo de club vía `/annual-rankings`, con puntos derivados por eje desde `annual_ranking_configs` y rangos de `ranking_tiers`. En `development` (sacdia-backend #725): la respuesta suma `without_evaluated_folder`, las secciones activas del campo sin fila general en `club_annual_rankings` para el año («evaluada» es esa fila, la misma regla del resumen territorial), con su `folder_status`.
9. El panel administrativo no expone buscadores manuales por UUID para carpetas anuales. Los roles de club entran por su contexto activo de sección; los roles institucionales entran por la cola/listado de carpetas.
10. El panel administrativo configura los rangos globales vía `/ranking-tiers` y los presupuestos anuales por Unión o Campo Local/año/tipo de club vía `/annual-ranking-configs`. Los rangos son globales del sistema; los puntos máximos se dividen en ejes configurables `administrative` y `operational` (50/50 recomendado inicialmente), y cada eje contiene componentes canónicos soportados por backend: `annual_evidence_folder`, `monthly_reports_timeliness`, `finance_compliance`, `institutional_data_completeness`, `activities_registered`, `attendance_participation`, `camporee_events`, `class_investiture_progress` y `sacdia_operational_usage`.
   - **Verbos de la pantalla `annual-folders-ranking-config` (2026-12-04)**: `manage_budgets` (crear, editar y borrar presupuestos; permiso `ranking_weights:write`, y el backend exige además que la Unión o el Campo local estén en el territorio del actor: 403 `ANNUAL_RANKING_CONFIG_TERRITORY_DENIED`) y `edit_recognitions` (editar los rangos nacionales; capability `annual_progress.configure_national` + `ranking_weights:write`: `super-admin`, `admin`, `assistant-admin`). Sin `edit_recognitions` el panel de rangos es de solo lectura; sin `manage_budgets` el listado de presupuestos también y las páginas de alta y edición muestran el aviso de acceso denegado. En `development` (sacdia-backend #725): `GET /annual-ranking-configs` devuelve solo las configuraciones del territorio del actor (y, para un campo local, la de su unión), así que la pestaña Configuración nunca muestra presupuestos ajenos; `[]` para un actor sin nivel territorial.
11. La configuración de ranking anual es histórica por alcance lógico: existe una fila activa por `union_id + ecclesiastical_year_id + club_type_id` o por `local_field_id + ecclesiastical_year_id + club_type_id`. Para un Campo Local, la configuración efectiva se resuelve como Unión primero y Campo Local después. Para 2027 se debe crear una configuración nueva de ese año; el sistema no clona automáticamente 2026. Editar una configuración existente modifica esa fila de año/scope y reemplaza ejes/componentes, por lo que todavía no hay versionado inmutable de cambios intra-año.
12. El componente `annual_evidence_folder.max_points` del ranking anual es la fuente de verdad para el máximo de la Carpeta Anual de Evidencias. Una plantilla `PUBLISHED` debe distribuir exactamente ese total entre sus secciones; plantillas `DRAFT` pueden tener suma parcial, pero no generan carpetas hasta publicarse válidamente.
13. El folder transiciona a nivel carpeta completa como `open → submitted → under_evaluation → evaluated → closed`; sin embargo, una sección ya enviada (`annual_folder_section_evaluations.status = SUBMITTED`) puede evaluarse mientras la carpeta sigue `open`, porque otras secciones pueden continuar en carga/envío incremental.
14. Las plantillas `PUBLISHED` o `ARCHIVED` no se editan ni eliminan para preservar auditoría. Si se necesita reutilizar una estructura, el admin crea una copia `DRAFT`; si sigue siendo borrador y no tiene carpetas generadas, puede eliminarse.
15. La revisión de carpetas del panel (`annual_folders:evaluate` o `annual_folders:read`) trabaja por situación de la carpeta, con conteos por pestaña del servidor; los coordinadores no entran. División solo consulta: todo botón de escritura se ve desactivado.
16. El campo puede validar (puntos y nota opcional) o rechazar (motivo de 5 a 500 caracteres) cualquier apartado `SUBMITTED`; el rechazo deja el apartado en 0 puntos y vuelve al club.
17. Cada apartado conserva un historial de quién envió, validó, confirmó, rechazó o reabrió, con nivel, puntos, motivo y fecha.
18. La carpeta se cierra según la regla de «Cierre de la carpeta»; si no se cumple, 409 `ANNUAL_FOLDER_NOT_CLOSABLE`.
19. El panel no sube, envía ni descarga evidencias: solo las ve.

## Alcance de la cola y la lectura

Escribir plantillas (crear, copiar, actualizar, borrar, y las secciones: alta, edición y baja) comprueba al dueño de la plantilla, Unión o Campo local, contra el territorio del actor (`current-write`): una plantilla de Unión la escriben los roles de esa Unión o la División por encima; una de Campo local, también los de ese Campo. Al actualizar se comprueban el dueño actual y el nuevo; al copiar, el dueño del borrador nuevo. Fuera de alcance: 403 `ANNUAL_FOLDER_TEMPLATE_TERRITORY_DENIED` (2026-12-04).

La cola de evaluación (`GET /annual-folders/evaluation/queue`; permiso `annual_folders:evaluate` **o** `annual_folders:read`, modo `any`), la lectura de carpeta y la nota de revisor resuelven al actor por la jerarquía institucional (campo local → unión → división) y no por `users.union_id` ni `users.local_field_id`. Un rol de División ve las carpetas de su división (solo lectura; la nota de revisor y las demás escrituras siguen pidiendo `annual_folders:evaluate`); fuera de ella: 403 `ANNUAL_FOLDER_FOLDER_ACCESS_DENIED` (carpeta) o `ANNUAL_FOLDER_EVIDENCE_TERRITORY_DENIED` (evidencia y nota). Un rol territorial sin id de territorio recibe 403 `ADMIN_USER_SCOPE_MISSING` en la cola. La app móvil lo consume desde la supervisión territorial; ver [supervision-territorial.md](supervision-territorial.md). La capability `folders.evaluate` exige ahora además el permiso `annual_folders:evaluate`, así que División pierde las acciones de evaluar; ve las carpetas en la supervisión de la app solo para consultar, con la capability `folders.view`.

## Carpetas de evidencias V1

En `development` (sacdia-backend #747, sacdia-app #335, sacdia-admin #359, documentación #334). Rediseño de la revisión de carpetas del panel y de las reglas de puntos, rechazo y cierre; la app solo ajusta quién ve «Carpetas» en la supervisión (ver «Supervisión de División»).  En esta sección y en el panel, «apartado» es cada parte de la plantilla de la carpeta; «sección» queda para Aventureros, Conquistadores y Guías Mayores. El flujo del club en la app no cambia: el motivo de un rechazo sigue llegando en `notes` y el club reenvía el apartado desde la app.

### Situación de la carpeta

Cada carpeta está en una sola situación, calculada en el servidor (`src/annual-folders/folder-situation.ts`, `computeFolderSituation`). Precedencia, de mayor a menor:

| Situación | Cuándo |
|---|---|
| `cerrada` | `annual_folders.status = closed` |
| `por_evaluar` | algún apartado está `SUBMITTED` |
| `en_union` | algún apartado está `PREAPPROVED_LF` (y ninguno `SUBMITTED`) |
| `con_el_club` | algún apartado requerido está `PENDING`, o algún apartado está `REJECTED`: el club tiene algo que hacer |
| `lista_para_cerrar` | todo lo demás: los requeridos están `VALIDATED` y no queda nada `SUBMITTED`, `PREAPPROVED_LF` ni `REJECTED`; los opcionales pueden seguir `PENDING` |

Una carpeta sin nada enviado cae en `con_el_club`, porque sus apartados requeridos están `PENDING` (las filas de evaluación se crean al crear la carpeta).

### Cola de evaluación

`GET /annual-folders/evaluation/queue` (permiso `annual_folders:evaluate` o `annual_folders:read`).

- **Parámetro `situation`**: `por_evaluar`, `en_union`, `con_el_club`, `lista_para_cerrar` o `cerrada`. Sin `situation` y sin `status`, se usa `por_evaluar`. Un valor desconocido responde 400 `ANNUAL_FOLDER_QUEUE_SITUATION_INVALID`. El parámetro viejo `status` (`needs_review`, `submitted`, `preapproved`, `evaluated`, `all`) sigue funcionando, pero solo cuando no llega `situation`. Siguen igual `search`, `club_type_id`, `union_id`, `local_field_id`, `year_id`, `folder_status`, `page` y `limit`. Con `status=needs_review` (la cola de la app) las carpetas van de la que más lleva esperando a la más reciente, contando desde su último envío; las demás consultas van por última modificación.
- **Respuesta**: `{ data, total, page, limit, counts }`. `counts` es `{ por_evaluar, en_union, con_el_club, lista_para_cerrar, cerrada }`; respeta el alcance del actor y todos los filtros salvo `situation`, y se calcula en la misma llamada con cinco `count` (no trae las carpetas a memoria).
- **Campos nuevos de cada ítem**: `situation`, `closable`, `closing_date` (ISO o `null`), `minimum_points`, `total_earned_points`, `total_max_points`, `decided_sections_count` (`VALIDATED` + `PREAPPROVED_LF` + `REJECTED`), `requires_union_confirmation`, `oldest_submitted_at` (fecha del envío más antiguo entre los apartados `SUBMITTED` y `PREAPPROVED_LF`, es decir, los que esperan a un revisor; `null` si no hay), `missing_required_sections_count` (apartados requeridos de la plantilla sin enviar: sin fila de evaluación o `PENDING`) y `closed_at` (fecha de cierre; `null` si la carpeta no está cerrada). El ítem ya traía `submitted_sections_count`.

### Carpeta

`GET /annual-folders/:folderId` (permiso `evidence_folders:read`, sin cambio) agrega `situation`, `closable`, `closing_date` y `minimum_points`; ya devolvía `requires_union_confirmation`. Cada apartado trae `history`: lista ordenada de más antigua a más reciente de `{ event, level, actor: { user_id, name } | null, earned_points, reason, created_at }`. Ningún campo que la app lea cambia. `history` solo viene en este endpoint.

### Puntos

El total de la carpeta (`total_earned_points`, `progress_percentage`) suma `earned_points` de los apartados `VALIDATED` y `PREAPPROVED_LF`: los puntos cuentan desde que el campo valida, aunque la unión no haya confirmado. Si la unión rechaza, el apartado queda `REJECTED` con 0 puntos y se resta. Una fila que el cierre de año pasó de `PREAPPROVED_LF` a `CLOSED_YEAR` conserva sus puntos: cuenta toda fila `CLOSED_YEAR` con `lf_approved_at` no nulo. La interfaz muestra un solo total («310 de 500»), sin «+N en unión».

La misma regla aplica en `recalcAnnualFolderTotals` (`src/annual-folders/folder-totals.ts`, compartida por evaluación, rankings y cierre de año), en el componente de evidencia del progreso anual (`evidence-score.ts`: un apartado validado por el campo cuenta como validado aunque siga en unión) y en el cálculo de `rankings.service.ts`. El cierre de año recalcula el total de las carpetas con apartados `PREAPPROVED_LF` después de pasarlos a `CLOSED_YEAR`.

### Rechazo del campo

`POST /annual-folders/:folderId/sections/:templateSectionId/evaluate` acepta `decision?: 'APPROVED' | 'REJECTED'` (por defecto `APPROVED`).

- `APPROVED`: `earned_points` obligatorio (0 hasta el máximo del apartado); `notes` opcional. Con `requires_union_confirmation` el apartado queda `PREAPPROVED_LF`; sin ella, `VALIDATED`.
- `REJECTED`: `reason` obligatorio (5 a 500 caracteres recortados); solo desde `SUBMITTED`. Un apartado `PREAPPROVED_LF` no lo rechaza el campo (400 `ANNUAL_FOLDER_SECTION_TERMINAL`): lo rechaza solo la unión. El apartado pasa a `REJECTED` con `earned_points = 0` y `notes = reason` (la app del club muestra `notes` como motivo, igual que el rechazo de la unión). No escribe `lf_approved_*`: nadie aprobó el apartado. No pasa por la unión.
- **Validar de nuevo**: desde `SUBMITTED` el campo valida o rechaza; desde `PREAPPROVED_LF` puede validar otra vez (la app ofrece «evaluar de nuevo»; cambia los puntos y el apartado sigue en `PREAPPROVED_LF`), pero no rechazar. Desde `VALIDATED`, `REJECTED` o `PENDING` responde 400 (`ANNUAL_FOLDER_SECTION_TERMINAL` o `ANNUAL_FOLDER_SECTION_PENDING`); para cambiarlo hay que reabrir.
- **Estado de la carpeta**: cualquier rechazo (del campo o de la unión) deja la carpeta en `open`, salvo que esté `closed`, y limpia `evaluated_at`, para que el club corrija y reenvíe el apartado desde la app (`REJECTED` pasa a `SUBMITTED`). Una carpeta pasa a `evaluated` solo cuando **todos** los apartados de la plantilla están `VALIDATED`: un apartado `REJECTED`, `PENDING`, `SUBMITTED` o `PREAPPROVED_LF` lo impide. Una carpeta `submitted` pasa a `under_evaluation` con la primera validación.

### Unión

En `PREAPPROVED_LF`, `POST .../confirm-union` (solo `director-union` y `assistant-union`, sin bypass de super-admin): `APPROVED` pasa a `VALIDATED`; `REJECTED_OVERRIDE` con `notes` de 5 a 500 caracteres pasa a `REJECTED` con 0 puntos, y el total baja. La unión también puede validar o rechazar como el campo dentro de su territorio.

### Historial del apartado

Tabla `annual_folder_section_reviews`, una fila por evento de un apartado de una carpeta: `event` (`submitted`, `validated`, `rejected`, `confirmed`, `reopened`), `level` (`club`, `local_field`, `union`), `actor_user_id`, `earned_points`, `reason` (hasta 500) y `created_at`. Se escribe en la misma transacción que el cambio de estado (`recordSectionReview`, `src/annual-folders/section-review-history.ts`):

| Acción | Evento y nivel |
|---|---|
| `submitSection` | `submitted` / `club`, solo cuando hay una transición real (`PENDING` o `REJECTED` a `SUBMITTED`); reenviar lo que ya está en revisión no escribe nada |
| `evaluateSection` aprobado | `validated` / `local_field`, o `union` si quien evalúa tiene rol de unión y ningún rol de campo ni de administración, con puntos |
| `evaluateSection` rechazado | `rejected` / mismo nivel, con puntos 0 y el motivo |
| `confirmUnion` | `confirmed` / `union` con los puntos, o `rejected` / `union` con 0 puntos y el motivo |
| `reopenSection` | `reopened` / `local_field` o `union` según quien reabre |

La migración rellena el historial con lo que ya existía: `annual_folder_section_submissions` da los `submitted`; `lf_approved_by/at` da los `validated` (con puntos `NULL` si la unión rechazó después, porque esos puntos se pusieron en 0); `union_approved_by/at` con `union_decision` da `confirmed` o `rejected` (el motivo sale de `notes`). Las filas de unión que solo espejan al actor del campo (carpetas sin unión) no se rellenan. El panel lo muestra como una lista simple, no como línea de tiempo.

### Cierre de la carpeta

`POST /annual-folders/:folderId/close` (`annual_folders:evaluate` más territorio) reemplaza la regla de estados `submitted` o `evaluated`. Se puede cerrar si la carpeta no está cerrada, no tiene ningún apartado `SUBMITTED` ni `PREAPPROVED_LF`, y además su situación es `lista_para_cerrar` **o** `folder_templates.closing_date` ya pasó (ahora > `closing_date`). Lo no enviado o rechazado queda en 0 puntos. Si no se cumple, 409 `ANNUAL_FOLDER_NOT_CLOSABLE`. El servidor publica `closable` en la cola y en la carpeta con la misma regla (`isFolderClosable`); el panel usa ese valor para dejar «Cerrar carpeta» desactivado, y la confirmación avisa que lo no enviado o rechazado queda en 0.

### Supervisión de División

`folders.view` (capability nueva; hoy 66 en el catálogo) abre la lectura de las carpetas bajo supervisión: niveles territoriales `all`, `division`, `union` y `local_field`, más el permiso `annual_folders:read` **o** `annual_folders:evaluate` (el mismo criterio que `GET /annual-folders/evaluation/queue`). `folders.evaluate` exige además `annual_folders:evaluate`, así que División (`director-dia`, `assistant-dia`) tiene `folders.view` y no `folders.evaluate`: conserva «Carpetas» en el centro de supervisión de la app (pantalla `supervision-folders` y su espejo del panel, ahora con `folders.view`) **en solo lectura**; validar, rechazar, reabrir y cerrar siguen pidiendo `folders.evaluate`, y confirmar en unión, `folders.confirm_union`. `GET /supervision/pending-counts` devuelve `annual_folders: null` para División (sin globo de conteo) y la insignia de la barra lateral del panel (`evidence_folders` en `src/supervision/review-queue-counts.service.ts`, condicionada a `annual_folders:evaluate`) cuenta solo para quien evalúa. Detalle en [supervision-territorial.md](supervision-territorial.md).

### Paridad de la revisión en el panel

La lista de apartados lleva el encabezado «Apartados N · x de y evaluados». Una carpeta fuera del territorio del actor muestra «Esta carpeta está fuera de tu territorio» (403) y una carpeta sin plantilla, el estado vacío con «Ver plantillas». La nota de revisor queda desactivada en una carpeta cerrada, y una carpeta cerrada muestra su fecha de cierre. En la cola, la columna «Con el club» muestra «nada enviado» o «faltan N requeridos» (`missing_required_sections_count`).

### Migraciones

- `20261215160000_annual_folders_read_permission` (solo DML, idempotente): crea `annual_folders:read`, se lo da a todo rol con `annual_folders:evaluate` y a `director-dia` y `assistant-dia`, y quita `annual_folders:evaluate` a esos dos. Mismas filas en `prisma/seeds/permissions.seed.sql` y `role-permissions.seed.sql`; la clave entra en `common/authorization/generated/permission-keys.ts` y en su espejo del admin.
- `20261215161000_annual_folder_section_reviews`: crea la tabla del historial, la rellena y recalcula `total_earned_points` y `progress_percentage` de las carpetas con apartados `PREAPPROVED_LF` o `CLOSED_YEAR` con `lf_approved_at`.

Estado de aplicación: ambas migraciones están aplicadas en Neon **development**; **staging y producción siguen pendientes** (se aplican a mano con `psql` y producción pide pausa y confirmación aparte).

Plantillas, premios y el recálculo de Progreso anual no cambian.

## Flujo de revision en dos niveles

La evaluacion de una seccion puede atravesar hasta dos niveles de aprobacion, controlados por el flag `requires_union_confirmation` que el folder hereda de su carpeta de camporee al momento de creacion.

- **Camino con union (`requires_union_confirmation = true`)**:
  1. El club sube evidencias y ejecuta `submitSection` por cada seccion lista para revision.
  2. Un actor de campo local (LF) califica con `POST .../sections/:templateSectionId/evaluate`. La carpeta puede seguir `open`; la precondición real es que la fila de sección esté `SUBMITTED`. La seccion pasa a `PREAPPROVED_LF` y se graba `lf_approved_by` / `lf_approved_at`.
  3. Un actor de union ejecuta `POST .../sections/:templateSectionId/confirm-union` con decision `APPROVED` o `REJECTED_OVERRIDE`. La seccion transiciona a `VALIDATED` o `REJECTED` respectivamente. Las columnas LF se preservan intactas para auditoria. Los puntos ya contaban desde el paso 2; un rechazo de unión los pone en 0.
  4. Si antes de la confirmación de Unión se requiere corregir la evaluación LF, el backend aún permite re-evaluar una fila `PREAPPROVED_LF`; la UX principal del panel prioriza `confirm-union` para evitar confundir esa corrección con la decisión final de Unión.

- **Atajo sin union (`requires_union_confirmation = false`)**:
  1. El club ejecuta `submitSection`.
  2. El actor LF evalua con `POST .../evaluate`. La carpeta puede seguir `open`; la precondición real es que la fila de sección esté `SUBMITTED`. Como el folder no requiere union, la seccion transiciona directamente de `SUBMITTED` a `VALIDATED`. Para mantener simetria de auditoria, el servicio espeja las columnas de union con el mismo actor LF (`union_approved_by`, `union_approved_at`, `union_decision = APPROVED`).

Suman puntos las filas `VALIDATED` y `PREAPPROVED_LF` (desde que el campo valida), y las `CLOSED_YEAR` que conservaron la validación del campo (`lf_approved_at`). Las filas `REJECTED` son terminales para el flujo pero aportan 0 puntos y no cuentan para `evaluated`: el folder pasa a `evaluated` solo con todos los apartados `VALIDATED`, y un rechazo lo devuelve a `open`. Filas en `PENDING` o `SUBMITTED` no contribuyen al calculo. El campo también puede rechazar un apartado `SUBMITTED` (ver «Carpetas de evidencias V1»).

## Maquina de estados de la seccion

La columna `annual_folder_section_evaluations.status` (enum `annual_folder_section_status_enum`) es la unica fuente de verdad del estado de cada seccion. Ningun consumidor debe derivar el estado a partir de timestamps o de la presencia de columnas de aprobacion. Los estados y sus transiciones permitidas son:

- `PENDING` — estado inicial. Las filas se crean eagerly al momento de resolver el template del folder, una por seccion del template.
- `SUBMITTED` — el club ejecuto `submitSection` para esa seccion. Requisito: al menos una evidencia cargada.
- `PREAPPROVED_LF` — el actor LF valido el apartado y el folder requiere confirmacion de union. Estado no terminal; sus puntos ya cuentan en el total.
- `VALIDATED` — estado terminal. Se alcanza desde `PREAPPROVED_LF` (decision `APPROVED` de union) o desde `SUBMITTED` en el atajo sin union.
- `REJECTED` — estado terminal. Se alcanza desde `PREAPPROVED_LF` cuando la union ejecuta `REJECTED_OVERRIDE`, o desde `SUBMITTED` cuando el campo rechaza con motivo. Siempre con 0 puntos.
- `CLOSED_YEAR` — lo asigna el cierre de año a las evaluaciones abiertas. Si tiene `lf_approved_at` (venia de `PREAPPROVED_LF`), conserva sus puntos en el total.

La reapertura por LF o union desde un estado terminal (`VALIDATED`, `REJECTED`) o desde `PREAPPROVED_LF` vuelve la fila a `SUBMITTED`, limpia columnas LF/union y pone `earned_points = 0`. Desde ahi la fila vuelve a ingresar al flujo de evaluacion normal.

```
PENDING ──submitSection──> SUBMITTED
                              │
                              │ evaluate (LF)
                              │
                 ┌────────────┴────────────┐
                 │                         │
    requires_union = true        requires_union = false
                 │                         │
                 ▼                         ▼
          PREAPPROVED_LF               VALIDATED (terminal)
                 │
      ┌──────────┴──────────┐
      │                     │
  confirm-union         confirm-union
   APPROVED          REJECTED_OVERRIDE
      │                     │
      ▼                     ▼
  VALIDATED             REJECTED
  (terminal)            (terminal)

Reopen (LF o union): VALIDATED | REJECTED | PREAPPROVED_LF ──> SUBMITTED   (escribe `reopened` en el historial)
Rechazo del campo: SUBMITTED ──evaluate (decision REJECTED)──> REJECTED (0 puntos, sin pasar por la union)
Validar de nuevo (campo): PREAPPROVED_LF ──evaluate (APPROVED)──> PREAPPROVED_LF (puntos nuevos); el campo no rechaza desde aqui
Cualquier rechazo: la carpeta vuelve a `open` (si no estaba `closed`)
```

## Endpoint de confirmacion de union

`POST /annual-folders/:folderId/sections/:templateSectionId/confirm-union`

- **DTO**: `{ decision: 'APPROVED' | 'REJECTED_OVERRIDE', notes?: string }`; con `REJECTED_OVERRIDE`, `notes` es obligatorio (5 a 500 caracteres recortados)
- **Permiso**: `annual_folders:evaluate` con `type: 'global'`; la regla de servicio limita la confirmación a `director-union` y `assistant-union`
- **Precondiciones**:
  - `annual_folders.requires_union_confirmation === true`
  - La fila de evaluacion debe estar en `PREAPPROVED_LF`
  - Las columnas `lf_approved_by` y `lf_approved_at` deben estar populadas
- **Efectos**:
  - Escribe `union_approved_by`, `union_approved_at`, `union_decision` con el actor y decision recibidos
  - Transiciona `status` a `VALIDATED` (si `APPROVED`) o `REJECTED` (si `REJECTED_OVERRIDE`)
  - No modifica las columnas LF existentes
  - Escribe `confirmed` o `rejected` (nivel `union`) en el historial del apartado. Recalcula totales del folder (un rechazo resta los puntos que ya contaban) y, si todos los apartados del template estan `VALIDATED`, transiciona el folder a `evaluated`; un rechazo de union lo deja en `open` (el club reenvia desde la app)

## Flag `requires_union_confirmation`

- Vive en `annual_folders` como columna persistida al momento de crear el folder.
- Se calcula desde la carpeta de camporee asociada: si `union_camporee_id` es no nulo, el valor es `true`; en caso contrario `false`.
- Es historicamente inmutable para la vida del folder: una vez fijado, el flujo de revision queda comprometido a ese modelo para no invalidar auditoria previa.

## Decisiones de diseno

- **Sentinel UUID** (`00000000-...`) para rankings generales (sin categoria) evitando nullable en unique constraint
- **Evaluacion en transaccion**: upsert de evaluacion + recalculo de totales atomico
- **Rankings idempotentes**: recalcular multiples veces produce el mismo resultado
- **Dense ranking**: empates obtienen el mismo numero (1,1,2,3) no competition (1,1,3,4)
- **Premios operativos en ranking config**: el panel usa `ranking_tiers` como fuente de verdad visual para rangos de reconocimiento. El CRUD backend de `award_categories` permanece disponible como catálogo legacy/API, pero no se expone como flujo principal del módulo.
- **closing_date bloquea submissions pero NO evaluacion**: el campo puede evaluar despues del cierre. Pasado el plazo, ademas, la carpeta se puede cerrar aunque el club deba apartados (regla en «Cierre de la carpeta»)
- **Flutter backward-compatible**: campos nullable con fallbacks para backends sin actualizar
- **Separacion de colas**: `EvidenceReview` no revisa la Carpeta Anual de Evidencias; el módulo `annual-folders` usa endpoints propios por folder/seccion (`POST /annual-folders/:folderId/sections/:sectionId/evidences`, `submit`, `evaluate`, `confirm-union`)
- **Nombre visible de evidencias**: Los adjuntos del módulo `annual-folders` se etiquetan como `Evidencia 01`, `Evidencia 02`, etc. El nombre original del archivo y la clave técnica de R2 no deben presentarse como título visible; uploader, fecha y sección quedan como metadata.
- **Ranking anual no es solo carpeta**: la app y el panel calculan componentes configurables mediante el registry de score. La Carpeta Anual de Evidencias es un componente, no el ranking completo.
- **Ranking manda el máximo de carpeta**: `annual_evidence_folder.max_points` define el total obligatorio que las secciones de la plantilla activa deben sumar. Config Unión tiene precedencia sobre Campo Local.
- **Lifecycle de plantillas**: `active` indica capacidad runtime de generar carpetas; `status` explica el ciclo administrativo (`DRAFT`, `PUBLISHED`, `ARCHIVED`). La UX no debe permitir editar una publicada; debe copiarla para una nueva iteración.
- **Componentes de ranking registrados**: la UI puede reorganizar y agregar/quitar componentes soportados por el registry backend, pero no inventar claves arbitrarias sin implementar su fórmula de scoring.
- **Uso operativo sin vanity metrics**: `sacdia_operational_usage` mide acciones útiles registradas en SACDIA (asistencia semanal, clases/progreso, informes, actividades), no sesiones ni logins.

## Formulas actuales del ranking anual por ejes

| Componente | Formula |
|---|---|
| `annual_evidence_folder` | puntos reales de Carpeta Anual (`total_earned_points / total_max_points`, con la regla de puntos de Carpetas de evidencias V1: cuentan los apartados validados por el campo aunque la unión no confirme); el máximo debe coincidir con `annual_evidence_folder.max_points` del ranking efectivo |
| `monthly_reports_timeliness` | meses cuya captura del club (`monthly_report_manual_data.created_at`) empezó dentro del mes o antes del día límite del mes siguiente / meses del año eclesiástico ya vencidos; día límite configurable en `ranking.monthly_report_deadline_day` (default 5). No depende del envío: el sistema entrega todos los informes al cerrar el mes |
| `finance_compliance` | meses con cierre y al menos un movimiento activo del club registrado antes del cierre automático / 12; los movimientos creados después del cierre no cuentan; ya no usa `ranking.finance_closing_deadline_day`. |
| `institutional_data_completeness` | 10 campos institucionales completos: dirección, horario, director, secretaría, tesorería, nombre, teléfono, email, coordenadas y meta de almas |
| `activities_registered` | actividades activas de la sección durante el año / `ranking.activities_registered_target` (default 12) |
| `attendance_participation` | promedio de `weekly_records.attendance` para miembros activos de la sección |
| `camporee_events` | resultados oficiales activos de eventos puntuables: `sum(camporee_event_section_results.total_awarded_points) / sum(camporee_events.max_points)` por sección; inscripciones/asistencia no otorgan puntos |
| `class_investiture_progress` | clases activas investidas/aprobadas / clases activas de miembros de la sección |
| `sacdia_operational_usage` | usuarios activos de la sección con acciones operativas útiles / usuarios activos de la sección. Acciones: asistencia semanal, inscripción del año, progreso de clase, actividades creadas y, en informes mensuales, haber capturado datos: eventos `monthly_report` / `MANUAL_DATA_CAPTURED` de `audit_logs` más las filas HTTP antiguas de `PATCH .../manual-data`, en informes de la matrícula y dentro del año (en `development` (PRs sacdia-backend #711, sacdia-app #324 y sacdia-admin #331, mergeados)). Los envíos manuales antiguos (`submitted_by`) siguen contando; con la entrega automática `submitted_by` queda vacío |

## Gaps y pendientes

- E2E smoke test pendiente (crear template → folder → evidencia → submit → evaluar → rankings)
- No hay notificaciones push cuando el campo evalua un folder
- No hay vista de evaluacion en la app (solo admin)
- Auto-close por `closing_date` no implementado (solo manual)
- No hay versionado inmutable intra-año de configuraciones de ranking; se conserva una fila activa por año/scope/tipo de club.

## Reglas de scoring de carpeta anual

- El revisor LF asigna `earned_points` entre 0 y `max_points` al validar un apartado.
- Los apartados `VALIDATED` y `PREAPPROVED_LF` aportan puntos al total de carpeta desde que el campo valida; `CLOSED_YEAR` con `lf_approved_at` los conserva.
- Los apartados `REJECTED` (por el campo o por la unión) son terminales para el flujo, pero aportan 0 puntos.
- Cuando el campo rechaza o la Unión aplica `REJECTED_OVERRIDE`, el servicio fuerza `earned_points = 0` antes de recalcular totales; el total baja si el apartado ya contaba.
