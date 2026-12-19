# Decisiones Pendientes para el Desarrollador

Generado: 2026-03-14
Fuente: Reality Matrix + Canon verification
**Estado: SIN DECISIONES RBAC ABIERTAS** (las de 2026-11-04 y 2026-11-05 se cerraron el 2026-11-05). La condición de lanzamiento de perfiles familiares ya se cumple en `development` (la Fase 3 está integrada; ver «Perfiles familiares: restricción de lanzamiento», 2026-10-19). El bucket privado de R2 ya existe (2026-11-13); falta solo fijar su variable en Render antes del deploy. Desde 2026-12-09 hay seguimientos abiertos de seguridad y producto de Progreso anual e Inicio (H2, H5, H6, H7), en la sección «Inicio y Progreso anual V2: seguimientos (2026-12-09)». El seguimiento de Actividades (A1) se cerró el 2026-12-11 (sacdia-backend #726). Desde 2026-12-11 hay un seguimiento abierto de Seguros (S1), en la sección «Seguros V2: seguimientos (2026-12-11)». La decisión de Constancias de consejería (C1, vigencia del curso) se cerró el 2026-12-17. La pregunta de producto de Sistema (SY1: reintentar, ejecutar y resolver) se cerró el 2026-12-18: solo `super-admin`, por ahora.

---

## Sistema V2: ¿quién reintenta, ejecuta y resuelve? (2026-12-17)

**Estado: CERRADA (2026-12-18). En `development` (sacdia-backend #755, sacdia-admin #368).** Por decisión de producto, solo `super-admin` reintenta, ejecuta y resuelve, por ahora; `admin` y `assistant-admin` solo leen.

Pregunta de producto: **¿Administrador y asistente de administración deben poder reintentar trabajos, ejecutar tareas a mano o marcar avisos de tareas como atendidos?**

- **Hoy.** `admin` y `assistant-admin` leen todo en Sistema (colas, tareas con horario y próxima ejecución, avisos, salud de servicios e historial; `GET /admin/cron-jobs` es de lectura abierta a `admin` desde sacdia-backend #755), pero no pueden reintentar un trabajo fallido (`POST /admin/analytics/jobs/:queue/:jobId/retry`), ejecutar una tarea (`POST /admin/cron-jobs/:jobName/run`) ni resolver un aviso (`POST /admin/cron-alerts/:id/resolve`). Esas tres acciones son solo de `super-admin`; en el panel, las capacidades `run`, `retry` y `resolve_alert` de `admin-system-jobs` van con `system.jobs.run`.
- **Decisión (2026-12-18): se mantiene la regla.** Si se reabre, cambiarla toca los guards del backend (`@GlobalRoles` de esas tres rutas y la capacidad `system.jobs.run` en `capabilities.ts`) y el catálogo de pantallas del panel.
- **D9.** El panel ya no muestra la cifra `completed` de cada cola: es lo que Redis conserva según las opciones de cada job, no un total diario (sacdia-admin #368).

| # | Seguimiento | Estado en el código | Qué falta |
| --- | --- | --- | --- |
| SY1 | Reintentar, ejecutar y resolver para `admin` y `assistant-admin` | **Cerrado (2026-12-18).** Solo `super-admin`, por ahora, en backend y panel | — |

---

## Constancias de consejería V2: vigencia del curso (2026-12-17)

**Estado: CERRADA (2026-12-17). En `development` (sacdia-backend #753, sacdia-admin #366, sacdia-app #337).** La constancia vale el año eclesiástico vigente, porque los consejeros toman el curso cada año.

| # | Seguimiento | Estado en el código | Qué falta |
| --- | --- | --- | --- |
| C1 | Vigencia de la constancia de consejería (`expires_at` al aprobar) | **Cerrado.** Al aprobar, `expires_at` es el último día del año eclesiástico vigente, sin importar la fecha del curso; el revisor ya no la elige y el `expires_at` del body se ignora. La migración `20261217140000_service_credentials_yearly_expiry` dio a las aprobadas sin vencimiento el cierre del año en que se aprobaron | — |

---

## Reportes, Miembro del mes y Cierre de año V2: seguimientos (2026-12-14)

**Estado: CERRADA (2026-12-15). En `development` (sacdia-backend #733, sacdia-admin #349, sacdia-app #332).** El cambio quita el cierre manual del año, entrega el informe del mes de cierre el día E+1 y lleva los trimestres al año eclesiástico. Sus seguimientos, todos cerrados:

| # | Seguimiento | Estado en el código | Qué falta |
|---|---|---|---|
| R1 | Puntaje de evidencia de carpetas (`evidence-score.ts`, `rankings.service.ts`) | **Cerrado (sacdia-backend #734).** Lee `annual_folder_section_evaluations` de las carpetas anuales del club en el año: `VALIDATED / (VALIDATED + REJECTED)`; `PENDING`, `SUBMITTED` y `PREAPPROVED_LF` cuentan como pendientes y `CLOSED_YEAR` queda fuera | — |
| R2 | Evaluación manual de Miembro del mes (`POST /clubs/:clubId/sections/:sectionId/member-of-month/evaluate`) | **Cerrado (sacdia-backend #738).** La disparan el director y el subdirector (`deputy-director`) activos de la sección, solo si la sección opera el mes (`409 MOM_SECTION_NOT_OPERATING`, sacdia-backend #734). La semilla y la migración `20261215120000_mom_evaluate_section_directors_only` dejan `mom:evaluate` a esos dos roles de club y a admin, asistente de admin y super-admin | — |
| R3 | `sacdia-api-spec.json` | **Cerrado (sacdia-backend #736).** Regenerado desde `development`: 763 rutas, con las nuevas y sin las retiradas (`POST /year-end/:yearId/close`, `GET /year-end/:yearId/preview`) | — |
| R4 | `quarter_to_freeze` de `GET /year-end/overview` | **Cerrado sin cambios (decisión del 2026-12-15).** El trimestre 4 siempre es el último: los trimestres cuentan desde el inicio del año eclesiástico, que tiene 12 meses. El desglose por unión ya muestra en cada grupo la cifra en la que se puede actuar (secciones activas, inscripciones, carpetas sin evaluar); los informes anual y trimestral por congelar quedan como total del territorio | — |
| R5 | Cumplimiento (`GET /reports/compliance`) | **Cerrado (sacdia-backend #742).** La regla de «qué meses debe una sección» vive solo en `owedMonthsOf` (`operating-sections.ts`). La usan `loadOwedMonths` (cumplimiento, informes trimestral y anual) y las filas trimestrales y anuales de la pantalla de entrega (`loadPeriodicRows`), que ya no tiene copia propia. Los conteos mensuales del cumplimiento recorren las inscripciones del año, pero solo cuentan los meses que la sección debe (sacdia-backend #733) | — |
| R6 | Chip «Sin evaluar» de Miembro del mes | **Cerrado (sacdia-admin #356).** Textos confirmados: «Sin evaluar», «{count} sin evaluar», «Sin evaluación registrada» y «Este mes no se evaluó a tiempo.». La bandera `SHOW_NOT_EVALUATED` se quitó | — |
| R7 | Migraciones `20261214121000`, `20261214122000`, `20261214123000` y `20261214130000` | **Cerrado.** Aplicadas a mano con `psql` en las tres ramas de Neon (development, staging y production) | — |
| R8 | Primer cierre en producción | Con 2026 activo y 2027 creado, el primer cierre corre a las 00:00 del 1 de enero de 2027 (México); los avisos previos caen alrededor del 1 y el 24 de diciembre | **Cerrado.** Al 2026-12-15, las tres ramas de Neon tienen 2026 activo y 2027 creado |

---

## Inicio y Progreso anual V2: seguimientos (2026-12-09)

**Estado: ABIERTA. En `development` (sacdia-backend #725, sacdia-admin #344).** El cambio cierra H1, H3 y H4 (lista de presupuestos recortada, lectura de unión y división en el desglose del club, recalcular solo para administración) y deja H8 sin efecto porque Inicio ya no lee `summary.queues`. Lo siguiente no entra en este cambio:

| # | Seguimiento | Estado en el código | Qué falta |
|---|---|---|---|
| H2 | `GET /annual-folders/rankings/club/:enrollmentId` y `GET /annual-folders/rankings/:enrollmentId/breakdown` (`src/annual-folders/rankings.controller.ts`) | Ni el admin ni la app llaman a esas dos rutas (el admin usa `GET /annual-rankings` y `GET /club-sections/:sectionId/annual-ranking-progress`). El estudio de la matriz señala que no revisan alcance: cualquiera con `rankings:read` leería el desglose de cualquier club | PR propio de seguridad, con tests de alcance |
| H5 | `PATCH /ranking-tiers/:id` (`@ExactGlobalRoles(admin, assistant-admin)`; `super-admin` pasa siempre) | Los reconocimientos son globales: quien edita lo hace para todo el país, aunque su ancla territorial sea una sola unión, y el controlador no deja evento de auditoría | Decisión de producto: ¿solo `super-admin`? Y registrar la auditoría |
| H6 | Lectura del leaderboard `GET /annual-rankings` por un rol de club | `assertCanReadLocalField` deja leer la tabla completa del campo a quien tenga ese campo en su asignación activa o su perfil | Revisar los flujos de la app antes de cerrarlo a los roles de club |
| H7 | `DELETE /annual-ranking-configs/:id` y alta de una configuración de unión | Eliminar un presupuesto no revisa carpetas existentes, y crear uno de unión desactiva sin aviso los de sus campos (`deactivateLocalFieldOverridesUnderUnion`). El diálogo de eliminar del admin dice cuántos campos lo usan, calculado en el cliente | La guarda de carpetas y el aviso al crear una configuración de unión, en el backend |

Otros seguimientos de Inicio y Progreso anual:

- **Grupo «Operación» fuera de Inicio.** Pagos, pedidos de camporee, materiales, seguros e informes vencidos no tienen conteo por rol; Inicio muestra solo las 14 bandejas de `GET /review-queues/counts`. Falta decidir el conteo por rol de ese grupo.
- **Conteos de bandeja por hijo.** La columna «Por atender» por territorio y por club se quitó: `children[].queues` del dashboard operativo solo trae cinco colas territoriales de las 14 y daría una cifra distinta de la de Inicio. Hace falta un conteo por hijo con la misma regla de `GET /review-queues/counts`. Mientras tanto `summary.queues` sigue en la API sin lector en Inicio; borrarlo queda como seguimiento.
- **Sin bind de división.** No existe un bind `division` y la lista de excepciones del inventario de tenant binding está congelada, así que `GET /annual-rankings/territory-summary` y `GET /section-rankings` no aceptan `division_id`. El `super-admin` baja a una división con `scope=all`; en «Secciones», con «Todo» o una división, el panel pide bajar a una unión. Un bind de división lo quitaría.
- **Recalcular sin capability del backend.** `POST /annual-folders/rankings/recalculate` exige `@GlobalRoles(admin, super-admin)` y el backend no publica una capability para esa ruta; el admin replica la compuerta en la capability de pantalla `recalculate` (`roles: ["admin"]`). Si el rol cambia en el backend, hay que cambiar también el catálogo del admin.
- **Documento del admin.** `sacdia-admin/CLAUDE.md` todavía dice que `/dashboard/v2` solo redirige al dashboard de operaciones; esa ruta y la capability `v2` ya no existen. No se tocó en este cambio.
- **Lectura de `scope=all`.** `GET /annual-rankings/territory-summary?scope=all` lee todas las fotos del año; es aceptable a la escala actual (una fila por sección inscrita) y, si crece, se pasa a `groupBy` en SQL.

---

## Seguros V2: seguimientos (2026-12-11)

**Estado: CERRADA (2026-12-14). En `development` (sacdia-backend #727, sacdia-admin #346; S1: sacdia-app #330, sacdia-admin #348).** Decisiones de producto de esta fecha, ya aplicadas: el historial de reasignaciones vive en el detalle de club de Seguros; unión, división, `admin` sin Campo y `assistant-admin` leen el precio de cada Campo; los coordinadores de zona y generales no entran a Seguros (pierden `insurance:read`); el panel nunca reasigna; las instrucciones de pago pasan a Órdenes de pago. Lo siguiente no entra en este cambio:

| # | Seguimiento | Estado en el código | Qué falta |
|---|---|---|---|
| S1 | Capacidades `create`, `update` y `delete` de `insurance-by-section` | Quitadas del catálogo de pantallas del panel y de la app y del fixture compartido (sacdia-app #330, sacdia-admin #348): sus endpoints están retirados (409 `FIELD_PAYMENT_ORDER_LEGACY_DISABLED`). `insurance-by-section` queda sin capabilities; la vista sigue con `insurance:read` | Nada |

---

## Actividades V2: desactivar con solo `activities:update` (2026-12-11)

**Estado: CERRADA (2026-12-11). En `development` (sacdia-backend #726).** Hallado al cerrar el acceso de solo lectura de unión y división (sacdia-backend #724).

| # | Seguimiento | Estado en el código | Qué falta |
|---|---|---|---|
| A1 | `PATCH /activities/:id { active }` (`src/activities/activities.controller.ts`) | `UpdateActivityDto` ya no tiene `active`: el PATCH responde 400 si llega. Desactivar queda en `DELETE /activities/:id` y en `POST /activity-series/:seriesId/cancel-future`, que exigen `activities:delete` | Nada. No existe ruta para reactivar una actividad; se añade si el producto la pide |

---

## Seguros: modelo anual y reasignación directa (2026-11-17)

**Estado: RESUELTA (2026-11-17) por el product owner. Implementada en `development` (sacdia-backend PR #664, sacdia-app PR #260, sacdia-admin PR #307).**

Contexto: el modelo de cupos por compra (plan `2026-07-23-insurance-capacity-redesign-design.md`) no reflejaba la operación real.

- **Decisión 1**: el seguro es anual por año eclesiástico, uno por persona (miembros y directiva); el Campo Local fija el precio por año; la cobertura dura hasta el `end_date` del año eclesiástico; nadie puede estar cubierto dos veces en el año ni en dos órdenes vivas o pagadas.
- **Decisión 2**: la reasignación es directa. La directiva de la sección mueve la cobertura de un titular que ya salió del club a alguien sin seguro, sin aprobación del Campo Local; queda registro de auditoría.
- **Consecuencia**: alta manual y compras por cantidad retiradas (409 `FIELD_PAYMENT_ORDER_LEGACY_DISABLED`); la emisión de órdenes de seguro ya no depende de `field_payment_orders_v1`.

Detalle en [gestion-seguros.md](../features/gestion-seguros.md).

---

## RBAC: alias `assistant-admin` en capabilities de usuarios y consejeros en `scoring_categories.manage` (2026-11-05)

**Estado: RESUELTA (2026-11-05) — punto 1 opción (a); punto 2 opción (a). Sin cambio de código.**

Contexto: la fase 7 de la remediación RBAC (backend #617 y #618, admin #290; mergeados) publica `capabilities` en `GET /auth/me`. Al calcularlas quedaron dos diferencias de alcance que conviene decidir:

1. **`assistant-admin` y la gestión de usuarios.** Las capabilities `users.*` y `rbac.view_user_roles` del backend aplican el alias `assistant-admin` igual que `GlobalRolesGuard`. El screen catalog del admin (`USER_MANAGEMENT_ROLES` en `_helpers.ts`) no incluía ese alias ya antes de la fase 7.
   - Opciones: (a) assistant-admin gestiona usuarios: se mantiene la capability tal como está; (b) no los gestiona: la capability y el guard pasan a `@ExactGlobalRoles` o a una lista sin alias.
   - Impacto: con (a) se acepta que la publicación del backend y el catálogo anterior del admin discrepaban en este rol; con (b) cambia el runtime del backend para un rol existente. Es la misma pregunta de fondo que «alias amplio de roles globales en mutaciones» (2026-11-04).
   - **Decisión (2026-11-05): (a). `assistant-admin` gestiona usuarios.** Las capabilities `users.*` y `rbac.view_user_roles` y los guards quedan como están; el admin ya sigue a `capabilities`, así que no hay cambio de código. La decisión sobre el alias amplio en el resto de mutaciones se cerró el mismo día (ver «RBAC: alias amplio de roles globales en mutaciones», 2026-11-04).
2. **`scoring_categories.manage` y los consejeros de club de la unión.** La capability se reporta a consejeros de club de la unión. Es un sobre-reporte aceptado: el servicio sigue siendo la autoridad y responde 403 fuera de su unión. Es coherente con la decisión de producto ya conservada en la fase 5 (un consejero de club puede crear categorías de puntuación de su unión).
   - Opciones: (a) mantener el sobre-reporte; (b) restringir la capability a quien el servicio acepta.
   - Impacto: con (a) el panel puede mostrar la acción a quien recibirá 403 en un objetivo ajeno; con (b) hay que reproducir en `capabilities.ts` la regla de unión del servicio.
   - **Decisión (2026-11-05): (a). Se mantiene el sobre-reporte.** Toda capability significa «puede intentarlo sobre al menos un objetivo»; el servicio sigue siendo la autoridad y responde 403 fuera de su unión. Hacer exacta solo esta capability rompería la uniformidad y reproduciría reglas de servicio en los predicados. Sin cambio de código.

Detalle en [rbac.md](../features/rbac.md), «Capabilities y clientes (fase 7)», y en el plan `docs/history/plans/2026-11-03-rbac-policy-engine-remediation.md`, «Fase 7, lo que se hizo y lo que queda».

---

## RBAC: alias amplio de roles globales en mutaciones (2026-11-04)

**Estado: RESUELTA (2026-11-05) — alias `admin ↔ assistant-admin` aceptado; escrituras territoriales exactas al campo local. Implementada en sacdia-backend PR #631 y sacdia-admin PR #291 (mergeados el 2026-11-05).**

Contexto: la fase 6 de la remediación RBAC (backend PR #614, mergeado) introdujo `@ExactGlobalRoles` (sin expansión de alias) y lo aplicó solo donde el servicio ya comparaba roles de forma literal (`admin/certificate-bulk-imports` y `admin/honor-instructor-proposals`). Quedaron mutaciones que siguen con `@GlobalRoles`, es decir, con los alias de `GlobalRolesGuard` (`admin ↔ assistant-admin`; por ejemplo, un rol de unión satisface `@GlobalRoles('director-lf')`), y hay que decidir si ese alcance amplio es el deseado o deben pasar a `@ExactGlobalRoles`:

- `PATCH local-fields/:id/investiture-windows/:yearId`;
- las mutaciones de `district-investiture-pastors`;
- las mutaciones de `admin/coordination`;
- toda ruta `@GlobalRoles(admin, super-admin)`, que admite también `assistant-admin`.

**Decisión (2026-11-05), en dos partes:**

1. **Alias `admin ↔ assistant-admin`: aceptado en todo («de momento sí»).** Toda ruta `@GlobalRoles(admin, super-admin)` sigue admitiendo `assistant-admin`; donde se usa `@ExactGlobalRoles`, `assistant-admin` se lista explícitamente.
2. **Escrituras territoriales: «escribir en la configuración de un campo local es trabajo del campo local».** Unión y división dejan de escribir en las tres rutas y conservan la lectura:
   - `local-fields/:id/investiture-windows/:year`: `PATCH` exacto (super-admin, admin, assistant-admin, director-lf, assistant-lf). Sin cambio de comportamiento: el servicio ya negaba a la unión.
   - `district-investiture-pastors`: `POST`, `DELETE` y `GET investiture-pastor-candidates` exactos (super-admin, director-lf, assistant-lf); `PATCH investiture-pastor-quota` solo super-admin. Cambio: la unión ya no asigna pastores ni busca candidatos (conserva la lectura). Ajuste posterior (Configuración V2, sacdia-backend #760): `super-admin` también salió de esos tres guards (el servicio ya lo rechazaba) y `can_assign` solo es true para el director o asistente del Campo del distrito.
   - `admin/coordination`: las 7 escrituras exactas (admin, assistant-admin, super-admin, director-lf, assistant-lf). Cambio: unión y división ya no escriben; las lecturas no cambian.

Implementada en sacdia-backend PR #631 (`feat/authz-exact-local-field-writes`) y sacdia-admin PR #291 (oculta los controles de escritura de coordinación tras la capability `coordination.manage`), ambas mergeadas el 2026-11-05. Detalle en [rbac.md](../features/rbac.md), «Literales de rol y `@ExactGlobalRoles`», y en [RBAC-ENFORCEMENT-MATRIX.md](../features/auth/RBAC-ENFORCEMENT-MATRIX.md), «Decisiones de producto (alias amplio en mutaciones)».

---

## Perfiles familiares: `verification_method` cuando verifica un coordinador (2026-10-21)

**Estado: RESUELTA — `coordinator_paper_form`; implementada en la rama `feat/coordinator-pending-consents` (backend y panel), mergeada en `development` (PR #534 de sacdia-backend y PR #246 de sacdia-admin, 2026-10-21).**

Pregunta: la verificación de un coordinador guardaba `director_paper_form` (la QA en vivo del 2026-10-21 lo mostró), así que el dato no distinguía quién revisó la ficha. Decisión: `guardianships.verification_method` admite el valor `coordinator_paper_form`, que se guarda cuando quien verifica llegó por la vía del coordinador (rol global de coordinador con `consent:verify` y una `coordinator_assignment` vigente que cubre la sección). Director y roles de club con solo `consent:verify` siguen con `director_paper_form`; `guardian_invite` no cambia; las filas ya verificadas no se tocan. Precondición: un coordinador que además tiene autoridad de club (director o secretario) en esa misma sección pasa por la vía de club, `coordinatorSectionGrant` queda en `false` y se guarda `director_paper_form`. El valor va también a la respuesta de `verify-consent` y a `changes.verification_method` del evento `consent_verified`. El CHECK `guardianships_verification_method_ck` se amplía con la migración `20261024120000_allow_coordinator_paper_form` (commit `74f5412c` de la rama): **aplicada en `development` y `staging`** (2026-10-21), pendiente en `production`, y hay que aplicarla antes de desplegar el backend. El panel muestra «Ficha en papel (coordinador)» (commit `33b5bbe` de sacdia-admin). Validada el 2026-10-21 contra Postgres real en la rama temporal de Neon `qa-coord-20261021`. Detalle en [family-profiles.md](../features/family-profiles.md) y [SCHEMA-REFERENCE.md](../database/SCHEMA-REFERENCE.md).

---

## Perfiles familiares: restricción de lanzamiento (2026-10-19)

**Estado: RESUELTA — condición cumplida 2026-11-13.** La Fase 3 (3a, 3b y 3c) está en `development` (sacdia-backend #531, sacdia-app #179, sacdia-admin #244) y sus migraciones están aplicadas en Neon `development`, `staging` y `production` (verificado el 2026-11-12). Cada hueco de abajo lo cierra la Fase 3. La regla que sigue vigente es de promoción: las Fases 2 y 3 llegan juntas a producción, con el bucket privado de R2 creado antes.

La Fase 2 (tutorías, actuar en nombre del menor, verificación del director) **no debe llegar a producción sin la Fase 3** (inicio de sesión supervisado de 13 a 17 años y dispositivo vinculado). Huecos originales de la Fase 2 (todos cerrados por la Fase 3):

- Un adolescente de 13 a 17 años que se registra solo no tiene tutor ni representante legal: las rutas de escritura del representante se retiraron y aún no hay vínculo supervisado.
- Un dependiente que cumple 13 años sigue gestionado por su tutor hasta la mayoría de edad (actuar se corta por mayoría de edad, no a los 13).
- Una cuenta social de un menor de 13 años puede existir hasta que guarde su fecha de nacimiento (aceptado en A4/A5; se endurece en la Fase 3).
- No hay flujo para que el director cree menores; los códigos de reclamo solo reintegran un menor que ya está bajo custodia del club.

Detalle y fases: [family-profiles.md](../features/family-profiles.md), sección «Fases y restricción de lanzamiento».

---

## Perfiles familiares: bucket privado de R2 (prerrequisito de despliegue, 2026-10-16)

**Estado: RESUELTA — bucket creado por el usuario (confirmado 2026-11-13).** Antes del deploy de cada entorno, `R2_BUCKET_GUARDIANSHIP_EVIDENCE` debe apuntar a ese bucket en el servicio de Render correspondiente.

Las fichas de consentimiento firmadas viven en un bucket **privado** de R2 (alias `GUARDIANSHIP_EVIDENCE`). Antes del deploy, el usuario debe crear el bucket y fijar `R2_BUCKET_GUARDIANSHIP_EVIDENCE` en Render. `R2_PUBLIC_URL_GUARDIANSHIP_EVIDENCE` y `R2_KEY_PREFIX_GUARDIANSHIP_EVIDENCE` son opcionales (el bucket no tiene URL pública; el prefijo por defecto es `guardianships/consent`).

En desarrollo y QA la variable puede apuntar a un bucket privado que ya exista: los objetos quedan aislados bajo el prefijo `guardianships/consent`, solo se sirven con URL firmada de 900 s y la purga borra únicamente las claves registradas. El bucket no debe tener dominio personalizado ni `r2.dev` (el código no lo comprueba). Detalle en [family-profiles.md](../features/family-profiles.md), «Prerrequisitos de despliegue».

Mientras la variable falte, la app arranca y el resto de la API funciona, pero **todas** las operaciones de ficha (subir, leer, verificar con ficha) responden 503 `GUARDIANSHIP_EVIDENCE_UNAVAILABLE`: se cierra por defecto, no se degrada. Relacionado: la Fase 2 retira las rutas de escritura del representante legal, por lo que backend y app de la Fase 2 deben desplegarse juntos.

---

## Perfiles familiares: custodia verificada por otra persona (A14, 2026-10-16)

**Estado: RESUELTA — cuatro ojos obligatorios en custodia de club.**

Pregunta: cuando un menor queda bajo custodia del club (el tutor se fue y el menor tiene membresía), ¿quién puede verificar esa custodia?

| Opción | Resolución |
|--------|------------|
| El director custodio puede verificar su propia custodia | Rechazada |
| Otra persona autorizada del club (subdirector, secretario, secretario tesorero, otro director con `club_members:approve`) o un administrador | **Adoptada** |

La custodia pertenece al club (`guardian_user_id` NULL), así que «el custodio» no tiene identidad persistida. El servidor prohíbe verificar a: (a) quien subió la ficha vigente, (b) quien creó al menor (`dependent_profiles.created_by_user_id`) y (c) el último tutor que dejó al menor en custodia (`guardian_left` o `guardian_account_closed`). Respuesta 403 `GUARDIANSHIP_CUSTODIAN_SELF_VERIFY`. La regla solo aplica cuando la fila que se verifica es de custodia. Contrato: [ENDPOINTS-LIVE-REFERENCE.md](../api/ENDPOINTS-LIVE-REFERENCE.md), sección `membership-requests`.

---

## Perfiles familiares: purga de menores, 90 días (A9, 2026-10-16)

**Estado: RESUELTA — «borrar» es anonimizar la fila `users` y borrar los datos personales; aceptada por el usuario.**

Pregunta: cuando un tutor se va y el menor queda congelado sin club, ¿qué significa «se elimina a los 90 días»?

| Opción | Resolución |
|--------|------------|
| Solo anonimizar la fila `users` (como la eliminación de cuenta) | Rechazada |
| Anonimizar la fila `users` **y** borrar físicamente sus datos personales | **Adoptada** |

Alcance de la purga, tras la verificación de la 2a (hallazgo S7) y la regla de IP y user agent:

- Se anonimiza `users` (`active = false`; correo, nombre, apellidos, fecha de nacimiento, sangre, género, bautismo, imagen y geografía en NULL).
- Se borran alergias, enfermedades, medicinas, contactos de emergencia, las fichas de consentimiento (filas **y** objetos de R2), la foto de perfil, los archivos de evidencia de clases y especialidades (R2 y filas), la bandeja de notificaciones y el teléfono del tutor externo (su nombre pasa a `'Tutor'`); se vacían las columnas de archivos de sus especialidades.
- Se anulan la IP y el user agent de sus `legal_acceptances`. Cuando un **tutor** elimina su cuenta, también los de las aceptaciones que hizo en nombre de sus dependientes (`accepted_by_user_id`).
- Se conservan la fila `users` anonimizada, las tutorías (quién lo tuvo a cargo) y el progreso de clases y especialidades, sin archivos.
- Los objetos de R2 se borran después de confirmar la transacción, con mejor esfuerzo: si R2 falla, la purga no se revierte ni se reintenta y los huérfanos se limpian a mano desde el registro `dependent_purge_storage_cleanup_failed` (commit `9533895d`; antes se borraba R2 primero y se reintentaba al día siguiente). El nombre del titular externo queda como `'Tutor'` (el CHECK `guardianships_holder_ck` impide anularlo).

El esquema conserva `guardianship_consent_evidences.purged_at`, pero la purga borra las filas en vez de marcarlas. Detalle: [family-profiles.md](../features/family-profiles.md); tablas: [SCHEMA-REFERENCE.md](../database/SCHEMA-REFERENCE.md).

---

## D02 salto formativo AV→CQ / CQ→GM (2026-09-16)

**Estado: RESUELTA — salto cerrado; GM multianual resuelto 2026-11-13 (backend #661).** Regla GM: Guía Mayor es la clase tope; dentro de los 3 años se conserva la misma inscripción; investido no genera otra; vencido sin investidura abre un proceso nuevo. Detalle en [clases-progresivas.md](../features/clases-progresivas.md). Spec [2026-09-16-p0-d02-cierre-design.md](../history/superpowers/specs/2026-09-16-p0-d02-cierre-design.md). R13–R14: cursar la última clase del tipo origen basta; edad al inicio del año destino; inscripción automática en year-cut y manual en `annual-continuations`. R05 exceptuado solo para ese salto. R04 (directivo que vuelve a GM) no es este camino. D01 sigue 403.

---

## ¿Crear/Eliminar ideales, tipos de club y años eclesiásticos queda en super-admin? (2026-09-15)

**Estado: RESUELTA — sí, solo super-admin.** POST/DELETE de ideales y tipos ya exigían `@GlobalRoles('super-admin')`. Años eclesiásticos ahora igual (POST/DELETE). PATCH/update sigue en admin. El catálogo de pantallas oculta Crear/Eliminar a `admin`.

---

## ¿Sembrar `investiture:mark_invested` a coordinadores? (2026-09-15)

**Estado: RESUELTA — sí.** Seed + migración `20260915210000_grant_investiture_mark_invested_coordinators` para `coordinator` / `zone-coordinator` / `general-coordinator`. El botón sigue exigiendo el permiso; sin grant no aparece. *Histórico (2026-10-13): la fase 8 retiró ese botón y el permiso `investiture:mark_invested` se eliminó con la migración `20261013110000_remove_retired_investiture_permissions`.*

---

## ¿director-lf / assistant-lf hacen todo lo de coordinator? (2026-09-15)

**Estado: RESUELTA — sí.** `GLOBAL_ROLE_ALIASES.coordinator` incluye `director-lf` y `assistant-lf` (no union/dia). Gates `@GlobalRoles('admin','coordinator')` (investidura, SLA, tickets, vencimientos) los dejan pasar. Recorte: campo local (`local_field` / secciones del campo), no asignaciones de coordinador ni vista global de admin.

---

## ¿Catálogo de pantallas de la app: JSON generado o registro Dart hermano? (2026-09-15)

**Estado: RESUELTA — opción B (registro Dart hermano).** Primer corte del bloque 4.

La app no comparte el módulo TS. Opción A (export JSON en el build admin → `assets/screen-catalog.json`) añade un paso cross-repo. Opción B duplica `evaluateAccess` + alias + las pantallas `surfaces` incluye `app`, con fixture `sacdia-app/test/fixtures/screen-catalog.snapshot.json` que debe coincidir con `dumpAppCatalog()` del admin. Pasar a A solo si la lista de pantallas compartidas crece.

---

## ¿Formalizar en backend la regla LF-only de sucesión anual? (2026-09-15)

**Estado: RESUELTA — alinear UI al API.** Roles: `super-admin`, `admin`, `director-lf`, `assistant-lf`. No entra subdirector de club (`deputy-director`).

El servicio ya comparaba esa lista literal (`clubs.service.ts:1694-1700`) más `canManageClub`. El panel ahora usa `canCapability(..., "clubs", "succeed_director")`: `club_roles:assign` + `club_roles:revoke` (`requireAll`) + `exactRoles` sobre la misma lista. El API no cambió.

---

## Pedidos de camporee — elegibilidad de beneficiarios (2026-08-24)

**Estado: RESUELTA (2026-08-24) — solo inscritos.**

Pregunta: ¿cualquier miembro activo de la sección puede figurar en un pedido de artículos del camporee, o solo quienes están inscritos en ese evento?

| Opción | Resolución |
|--------|------------|
| Cualquier miembro activo de la sección | Rechazada |
| Solo `camporee_members` activos `registered` \| `approved` del mismo camporee y sección | **Adoptada** |

El cliente no envía `user_id` libre como autoridad; cada línea referencia `camporee_member_id`. Miembros `pending_approval`, rechazados, inactivos, de otra sección o de otro camporee no son elegibles.

Referencia: ADR [#9](../api/ARCHITECTURE-DECISIONS.md#9-bounded-context-camporee-orders-independiente-de-materials-y-fieldpaymentorders); plan [`docs/history/plans/2026-08-24-pedidos-camporees-consolidado-codex.md`](../history/plans/2026-08-24-pedidos-camporees-consolidado-codex.md); feature [`docs/features/camporee-orders.md`](../features/camporee-orders.md).

La decisión de quién cobra en camporees de unión (campo local) no se reabre; aplica también a estos pedidos.

---

## Consolidación club_sections (2026-03-17)

| Item | Detalle | Resolucion |
|---|---|---|
| 3 tablas idénticas → 1 | `club_adventurers`, `club_pathfinders`, `club_master_guilds` → `club_sections` | RESUELTO: consolidado en tabla única con `club_type_id` como discriminador. Decisión 10 en `decisiones-clave.md`. |
| 3 FK nullables → 1 FK directa | `club_adv_id`/`club_pathf_id`/`club_mg_id` → `club_section_id` en 10 tablas dependientes | RESUELTO: implementado en DB, backend, admin y app. |
| Naming convergencia | `instance` → `section` en URLs y código | RESUELTO: `/clubs/:id/sections/:sectionId`. Permisos: `club_sections:*`. |

---

## Canon aspiracional — mantener como objetivo?

| Claim canon | Archivo | Detalle | Resolucion |
|---|---|---|---|
| Validacion de investiduras como acto institucional | `decisiones-clave.md` (decision 6), `dominio-sacdia.md` | Tablas existen (`investiture_validation_history`, `investiture_config`, `investiture_status_enum` en enrollments) pero no hay modulo backend, endpoints, pages ni screens. Es FANTASMA. | RESUELTO: se mantiene como aspiracional. Ya marcado ASPIRACIONAL en decisiones-clave.md. |
| Supabase Storage | `runtime-sacdia.md` seccion 9 (CORREGIDO) | Ya corregido a Cloudflare R2 en esta actualizacion. No requiere decision adicional. | RESUELTO: corregido a R2 en actualizacion previa. |

---

## Codigo sin canon — agregar al negocio?

### Modulos sin canon
| Modulo | Estado | Detalle | Resolucion |
|---|---|---|---|
| gestion-seguros (insurance) | PARCIAL | App tiene 3 screens completas + datasource. Tabla `member_insurances` existe. No hay backend module dedicado ni endpoints. | RESUELTO: seguros ES canon — parte de la trayectoria institucional del miembro. Agregado a dominio-sacdia.md como "seguro institucional". Backend implementado en `sacdia-backend/src/insurance/` (endpoints verificados 2026-05-11; ver tabla de endpoints fantasma). |
| infrastructure (health, logging) | NO CANON | Backend CommonModule + Sentry configurado. No mencionado en canon como dominio. | RESUELTO: NO es canon de negocio. Es infraestructura operativa. Documentado por referencia en runtime-sacdia.md seccion 9.1. |

### Endpoints admin de catalogos sin canon (16+ endpoints)
| Endpoints | Resolucion |
|---|---|
| `/admin/allergies` (CRUD completo) | RESUELTO: son catalogos de trayectoria — ES canon. Documentados en runtime-sacdia.md seccion 6.5. Acceso controlado via RBAC, no endpoints separados. |
| `/admin/diseases` (CRUD completo) | Idem |
| `/admin/relationship-types` (CRUD completo) | Idem |
| `/admin/ecclesiastical-years` (CRUD completo) | Idem |
| `/admin/medicines` (CRUD completo, SIN DOCS en ENDPOINTS-LIVE-REFERENCE) | Idem |

### Catalogos publicos sin canon
| Endpoints | Resolucion |
|---|---|
| `GET /catalogs/relationship-types` | RESUELTO: catalogos de trayectoria — ES canon. Soportan la trayectoria institucional del miembro. |
| `GET /catalogs/club-ideals` | Idem |
| `GET /catalogs/allergies` | Idem |
| `GET /catalogs/diseases` | Idem |

### Modelos de datos sin canon (41 de 72)
| Resolucion |
|---|
| RESUELTO: los 72 modelos han sido categorizados en runtime-sacdia.md seccion 8.3 como: core de trayectoria, catalogos de trayectoria, operativos, infraestructura, RBAC y organizacion. |

---

## Drift detectado — cual es la verdad?

| Item | Documentacion decia | Codigo dice | Resolucion |
|---|---|---|---|
| Storage provider | Supabase Storage | Cloudflare R2 (R2FileStorageService) | RESUELTO: canon actualizado a R2 |
| `users.id` vs `users.user_id` | SCHEMA-REFERENCE usaba `id UUID` | schema.prisma usa `user_id` | RESUELTO: SCHEMA-REFERENCE actualizado |
| `users.birthdate` vs `birthday` | SCHEMA-REFERENCE usaba `birthdate` | schema.prisma usa `birthday` | RESUELTO: SCHEMA-REFERENCE actualizado |
| `users.avatar` vs `user_image` | SCHEMA-REFERENCE usaba `avatar` | schema.prisma usa `user_image` | RESUELTO: SCHEMA-REFERENCE actualizado |
| `users_pr` PK | SCHEMA-REFERENCE mostraba `user_id` como PK | schema.prisma tiene `user_pr_id` INT como PK | RESUELTO: SCHEMA-REFERENCE actualizado |
| `users_pr.active_club_assignment_id` | No existia en SCHEMA-REFERENCE | Existe en backend schema.prisma | RESUELTO: agregado a SCHEMA-REFERENCE |
| `club_master_guild` naming | SCHEMA-REFERENCE decia singular | schema.prisma usa `club_master_guilds` (plural) | RESUELTO: SCHEMA-REFERENCE actualizado |
| SCHEMA-REFERENCE cobertura | Cubria ~25 tablas | schema.prisma tiene 72 modelos | RESUELTO: fuera de scope para SCHEMA-REFERENCE. Modelos categorizados en runtime-sacdia.md seccion 8.3 |
| Roles globales en canon | runtime-sacdia.md lista: super_admin, admin, coordinator, user | SCHEMA-REFERENCE lista: super_admin, admin, assistant_admin, coordinator, user | RESUELTO: `assistant_admin` agregado a runtime-sacdia.md seccion 7.2 |

---

## Endpoints FANTASMA detectados — todos IMPLEMENTADOS (resincronizado 2026-05-11)

> Nota historica: en Wave 0 estos endpoints eran consumidos por admin/app pero no existian en backend. Wave 1-2 (2026-03-18 a 2026-03-20) los implemento. La resincronizacion 2026-05-11 verifico cada uno contra `sacdia-backend/src` y confirmo que TODOS estan implementados. Ver tambien `REALITY-MATRIX.md` seccion "Endpoints FANTASMA (resueltos al 2026-03-20)".

### Consumidos por admin panel
| Endpoint | Nota | Resolucion |
|---|---|---|
| `PATCH /admin/users/:userId/approval` | Usado en admin para aprobar usuarios | RESUELTO: implementado en `sacdia-backend/src/admin/admin-users.controller.ts:136` (controller prefix `admin`) — verified 2026-05-11 |
| `PATCH /admin/users/:userId` | Fallback de approval en admin | RESUELTO: implementado en `sacdia-backend/src/admin/admin-users.controller.ts:147` — verified 2026-05-11 |
| `GET /admin/honor-categories` | CRUD completo en admin (5 endpoints) | RESUELTO: implementado en `sacdia-backend/src/admin/admin-reference.controller.ts:414` — verified 2026-05-11 |
| `POST /admin/honor-categories` | Idem | RESUELTO: implementado en `sacdia-backend/src/admin/admin-reference.controller.ts:422` — verified 2026-05-11 |
| `GET /admin/honor-categories/:id` | Idem | RESUELTO: implementado en `sacdia-backend/src/admin/admin-reference.controller.ts:436` — verified 2026-05-11 |
| `PATCH /admin/honor-categories/:id` | Idem | RESUELTO: implementado en `sacdia-backend/src/admin/admin-reference.controller.ts:444` — verified 2026-05-11 |
| `DELETE /admin/honor-categories/:id` | Idem | RESUELTO: implementado en `sacdia-backend/src/admin/admin-reference.controller.ts:460` — verified 2026-05-11 |
| `GET /admin/club-ideals` | Read-only en admin | RESUELTO: implementado en `sacdia-backend/src/admin/admin-reference.controller.ts:298` (ademas POST:306, PATCH:321, DELETE:339) — verified 2026-05-11 |

### Consumidos por app movil
| Endpoint | Nota | Resolucion |
|---|---|---|
| `POST /auth/update-password` | Llamado por app pero no existe en backend | RESUELTO: implementado en `sacdia-backend/src/auth/auth.controller.ts:236` (controller prefix `auth`) — verified 2026-05-11 |
| `GET /club-sections/:sectionId/evidence-folder` | Evidence folder feature sin backend | RESUELTO: implementado en `sacdia-backend/src/folders/evidence-folder.controller.ts:46` (controller prefix `club-sections/:sectionId/evidence-folder`) — verified 2026-05-11. Nota: el path canonico en backend es `/club-sections/:sectionId/evidence-folder`, no `/clubs/:clubId/sections/:sectionId/evidence-folder` como la app usa historicamente; revisar contrato. |
| `POST /club-sections/:sectionId/evidence-folder/sections/:efSectionId/submit` | Idem | RESUELTO: `sacdia-backend/src/folders/evidence-folder.controller.ts:65` — verified 2026-05-11 |
| `POST /club-sections/:sectionId/evidence-folder/sections/:efSectionId/files` | Idem | RESUELTO: `sacdia-backend/src/folders/evidence-folder.controller.ts:91` — verified 2026-05-11 |
| `DELETE /club-sections/:sectionId/evidence-folder/sections/:efSectionId/files/:fileId` | Idem | RESUELTO: `sacdia-backend/src/folders/evidence-folder.controller.ts:137` — verified 2026-05-11 |
| `GET /clubs/:clubId/sections/:sectionId/members/insurance` | Insurance listing sin backend | RESUELTO: implementado en `sacdia-backend/src/insurance/insurance.controller.ts:58` (controller sin prefix, ruta absoluta) — verified 2026-05-11 |
| `GET /users/:memberId/insurance` | Insurance detail sin backend | RESUELTO: `sacdia-backend/src/insurance/insurance.controller.ts:123` — verified 2026-05-11 |
| `POST /users/:memberId/insurance` | Create insurance sin backend | RESUELTO: `sacdia-backend/src/insurance/insurance.controller.ts:134` — verified 2026-05-11 |
| `PATCH /insurance/:insuranceId` | Update insurance sin backend | RESUELTO: `sacdia-backend/src/insurance/insurance.controller.ts:177` — verified 2026-05-11 |

**Nota historica**: Estos endpoints fueron implementados durante Wave 1-2 (2026-03-18 a 2026-03-20) en commits 68af077, 8ceaf74, a90e910, f651b3f, 7eed6c8. REALITY-MATRIX.md ya los muestra como ALINEADO desde Wave 2; este documento estaba desactualizado hasta la resincronizacion del 2026-05-11.

---

## Gaps de implementacion — Wave 2 (2026-03-20)

Descubiertos durante auditoría Wave 2. Fuente: docs de features bajo `docs/features/` y la matriz de completitud del canon, hoy retirada (ver historial git).

### GAP-W2-01: Validacion de Investiduras — RESUELTO

| Item | Detalle |
|---|---|
| Infraestructura DB | Completa: `investiture_validation_history`, `investiture_config`, 3 enums, campos de investidura en `enrollments` |
| Runtime backend | IMPLEMENTADO: InvestitureModule con 5 endpoints, 23 tests. |
| Runtime frontend - Admin | IMPLEMENTADO: Tabla de validaciones, dialogs de accion (aprobar/rechazar/investido), historial timeline, filtros por estado/año, entry en sidebar nav. 9 archivos. |
| Runtime frontend - App | IMPLEMENTADO: 3 screens principales (pending list, submit view, history timeline), data layer completa (entities, models, datasource, repository, providers), status badge widget, GoRouter integration. 16 archivos. |
| Severidad | Gap funcional completamente resuelto |
| Estado | RESUELTO 2026-03-20: UI implementada en Flutter (16 archivos, 3 screens) y admin (9 archivos, pending table + history + dialogs). Commits 2f4ac49 + 7199ab0. |
| Descubierto | Wave 2 (2026-03-20) |

### GAP-W2-02: Actividades — hardcoded clubId=1 — RESUELTO

| Item | Detalle |
|---|---|
| Problema | El controller/service de actividades tiene `clubId=1` hardcodeado en vez de usar el contexto real del club |
| Tipo | Bug directo |
| Estado | RESUELTO 2026-03-20: Fix aplicado: ActivitiesListView resuelve clubId desde clubContextProvider. Commit dbb14eb. |
| Descubierto | Wave 2 (2026-03-20) |

### GAP-W2-03: Finanzas — campos de auditoria faltantes — RESUELTO

| Item | Detalle |
|---|---|
| Problema | Los registros financieros carecen de campos `created_by`/`modified_by` que otros modulos si tienen |
| Tipo | Gap de consistencia / auditoria |
| Estado | RESUELTO 2026-03-20: modified_by_id agregado a finances (migration + schema + service). Commit 69b4b3e. |
| Descubierto | Wave 2 (2026-03-20) |

### GAP-W2-04: Inventario — typo en PK de DB — RESUELTO

| Item | Detalle |
|---|---|
| Problema | La tabla `inventory_categories` tiene un typo en su columna PK: `inventory_categoty_id` en vez de `inventory_category_id` |
| Impacto | Prisma lo mapea correctamente, pero el nombre subyacente en la columna es incorrecto |
| Estado | RESUELTO 2026-03-20: Migration creada para rename. Commit d690a57. Pendiente: prisma migrate deploy. |
| Descubierto | Wave 2 (2026-03-20) |

### GAP-W2-05: Certificaciones Guias Mayores — cero UI cliente — RESUELTO

| Item | Detalle |
|---|---|
| Backend | Completamente implementado: 7 endpoints verificados y funcionales |
| Admin panel | UI implementada: list + detail + progress |
| App movil | UI implementada: 4 screens en Flutter |
| Estado | RESUELTO 2026-03-20: UI implementada en Flutter (4 screens) y admin (list + detail + progress). Commits 69cb026 + 37e5929. |
| Descubierto | Wave 2 (2026-03-20) |

---

## Wave 3 — Spike Findings (W3-000) — 2026-03-22

### W3-000: Better Auth Token Format Spike — COMPLETADO

Spike ejecutado el 2026-03-22. Script en `sacdia-backend/scripts/spike-better-auth.ts`.
Fuente: análisis del código fuente de better-auth@1.5.6.

#### Q1 — Tipo de token: OPAQUE SESSION TOKEN (no JWT)

| Item | Detalle |
|---|---|
| Tipo | Token opaco — string random de 32 bytes (`generateId(32)`) |
| Fuente | `better-auth/dist/db/internal-adapter.mjs:156` |
| Respuesta signInEmail | `{ token: session.token, user: {...} }` |
| Conclusion | El token devuelto por `signInEmail` NO es un JWT. Es un identificador opaco almacenado en la tabla `session`. No tiene estructura header.payload.signature. |

#### Q2 — Algoritmo: N/A para token primario

| Item | Detalle |
|---|---|
| Token primario | No aplica — es un string opaco, no JWT |
| JWT plugin (opt-in) | EdDSA (Ed25519) por defecto. Tambien soporta ES256, ES512, RSA256, PS256, ECDH-ES |
| HS256 | NO soportado por el JWT plugin de better-auth |
| Fuente | `better-auth/dist/plugins/jwt/sign.mjs` |

#### Q3 — Claims JWT (solo si se usa el JWT plugin)

| Claim | Valor |
|---|---|
| `sub` | `user.id` = `users.user_id` (UUID, despues del field mapping) |
| `iat` | Timestamp actual |
| `exp` | `iat + expirationTime` (default: 15 minutos) |
| `iss` | `baseURL` |
| `aud` | `baseURL` |
| Payload adicional | Objeto usuario completo (name, email, emailVerified, image) |
| Fuente | `better-auth/dist/plugins/jwt/sign.mjs` (funcion `getJwtToken`) |

#### Q4 — Alcance de `usePlural: true`

| Item | Detalle |
|---|---|
| Tablas afectadas | TODAS las cuatro tablas core: user→users, session→sessions, account→accounts, verification→verifications |
| Fuente | `@better-auth/core/dist/db/adapter/get-model-name.mjs` |
| Recomendacion | Usar `modelName` por tabla en vez de `usePlural: true` para control preciso |
| Config recomendada | `user: { modelName: "users" }` — las otras tres quedan como `session`, `account`, `verification` |

#### Q5 — Columnas SACDIA extras (additionalFields)

| Item | Detalle |
|---|---|
| Comportamiento | BA ignora completamente columnas desconocidas |
| Mecanismo | `transformInput()` itera solo `schema[model].fields` — construye `transformedData` exclusivamente de campos BA conocidos |
| Fuente | `@better-auth/core/dist/db/adapter/factory.mjs:102-144` |
| Conclusion | NO se necesita declarar `additionalFields` para columnas SACDIA (paternal_last_name, gender, blood, birthday, approval_status, etc.). BA nunca las lee ni las escribe. |

#### Q6 — Server API sin HTTP handler

| Item | Detalle |
|---|---|
| auth.api disponible | Si — BA endpoints son funciones, no solo HTTP routes |
| Llamadas server-side | `auth.api.signInEmail({ body: { email, password } })` funciona directo |
| HTTP handler requerido | Solo para callbacks OAuth (redirect flow a `/auth/callback/*`) |
| Fuente | Documentacion BA + verificado en spike (auth.api disponible post-init) |

---

### IMPLICACION CRITICA: Redesign de W3-009 requerido

**El diseño actual de W3-009 (JwtStrategy HS256 con BETTER_AUTH_SECRET) es INVALIDO.**

Better Auth NO emite HS256 JWTs. El token primario es opaco. El JWT plugin usa EdDSA/JWKS.

El `JwtStrategy` actual de NestJS (`passport-jwt` + `secretOrKey: BETTER_AUTH_SECRET`) NO funcionará con Better Auth sin cambios fundamentales.

#### Opciones de validación (para decidir antes de W3-009):

| Opción | Descripción | Pros | Contras |
|---|---|---|---|
| **A — Session validation (recomendada)** | Guard NestJS que llama `auth.api.getSession({ headers })` en cada request | Idiomático BA, revocación nativa, sin key management | DB lookup por request (cacheable con Redis) |
| **B — JWT plugin + JWKS** | Usar plugin `jwt()`, cliente llama `GET /auth/token` para obtener JWT EdDSA, JwtStrategy valida contra JWKS | Stateless, similar al patrón actual Supabase ES256 | Requiere tabla `jwk`, JWT expira en 15 min por defecto, más complejidad |
| **C — Custom HS256 signing** | BetterAuthService firma manualmente un JWT HS256 con `@nestjs/jwt` después del login, sin usar el JWT plugin de BA | Mantiene JwtStrategy actual prácticamente sin cambios | No idiomático BA, manual de manejar refresh/revocación |

**Recomendación**: Opción A. Reemplazar PassportStrategy con un NestJS Guard que valide via `auth.api.getSession()`. Cachear el resultado en Redis con TTL = min(session.expiresAt, 5min).

**Impacto en el plan de tareas**:
- W3-009 debe ser rediseñado antes de implementarse
- W3-007 y W3-008 permanecen válidos (BetterAuthService interface es correcta)
- El token que se devuelve al cliente es el opaque session token, no un JWT
- `buildAuthTokenResponse()` debe actualizarse — ya no hay `access_token` JWT

| Estado | Detalle |
|---|---|
| Spike completado | 2026-03-22 |
| Script | `sacdia-backend/scripts/spike-better-auth.ts` |
| better-auth instalado | `package.json` + `pnpm-lock.yaml` actualizados |
| Preguntas 1-6 | Todas respondidas con evidencia de código fuente |
| Accion requerida | Equipo debe decidir Opcion A/B/C antes de iniciar W3-009 |

---

## DEUDA TÉCNICA — Legacy Column Naming: `districts.districlub_type_id` (2026-04-12)

### Contexto

La tabla `districts` en `sacdia-backend/prisma/schema.prisma` tiene una PK con nombre heredado confuso: `districlub_type_id` en vez de `district_id`. El nombre mezcla "district" y "club_type", aparentemente un typo histórico o naming accidental que quedó consolidado.

La tabla `churches` propaga este error: usa `districlub_type_id` como FK hacia `districts`, multiplicando el impacto del nombre legacy por toda la relación.

### Impacto

**En la BD y Prisma:**
- Columna subyacente: `districlub_type_id` (incorrecto, confuso)
- Propagación: FK en `churches`, y por referencia indirecta en cualquier service que cargue relaciones (ej: `admin-geography.service.ts`, `clubs.service.ts`)
- Riesgo: future developers confunden el nombre con club_type

**Antes de la mitigación (commits 2026-04-12):**
- API público exponía nombre legacy: `{ "districlub_type_id": 123 }`
- Clientes (admin, app) consumían directamente el nombre confuso

### Mitigación Actual

**Commits 2026-04-12:**
- `d082d9e` (sacdia-backend): mappers en `catalogs.service.ts` (`mapDistrict`, `mapChurch`) aliasean la columna como `district_id` en responses
- `62786ee` (sacdia-admin): UI consume el alias público `district_id`
- `036ee2d` (sacdia-app): Flutter datasources mapean hacia `district_id`

**Resultado:**
- Contrato API público ya expone el nombre correcto: `{ "district_id": 123 }`
- Clientes aislados del nombre legacy
- Costo: cero migraciones complejas, mitigación pura en mappers

### Por qué NO migramos la BD

1. **Rename de columna complicado**: requiere `ALTER TABLE districts RENAME COLUMN` seguido de actualizar todas las FKs (`churches.districlub_type_id`, y cualquier otra tabla que lo use como FK)
2. **Locking en vivo**: en una BD con datos de producción, el rename genera locks que pueden afectar operaciones
3. **Propagación de cambios**: Prisma schema, migrations, y todas las queries directas que leen `districlub_type_id` necesitarían actualización (riesgo de inconsistencias transitorias)
4. **Bajo ROI**: el alias en la API ya expone el nombre correcto externamente. El beneficio cosmético no justifica el riesgo operativo

### Cuándo revisitar

- **Major schema refactor**: cuando se planee reestructuración más amplia (ej: consolidación de tablas de geografía, índices, particionamiento)
- **Window de mantenimiento**: si se abre una ventana de downtime programado para cambios grandes
- **Contexto adicional**: si emergen FKs nuevas o cambios en `club_type` que hagan el nombre aún más confuso

### Referencia de commits

- **Backend mitigación**: `d082d9e` — mappers con alias `district_id` en CatalogsService
- **Admin mitigación**: `62786ee` — UI actualizada a consumir alias
- **App mitigación**: `036ee2d` — Flutter datasources mapean alias

---

## Sync de realidad 2026-05-11

Resincronizacion ejecutada por agente `docs/audit-sync-reality-2026-05-11`. Cada claim "FANTASMA" o "pendiente" fue reverificado contra `sacdia-backend/src` con `rg`. Resultado: TODOS los endpoints listados como pendientes en este documento estan implementados en backend desde Wave 1-2 (2026-03-18 a 2026-03-20). Este documento estaba desincronizado por ~2 meses.

### Tabla resumen — verificaciones 2026-05-11

| Claim original | Estado real 2026-05-11 | Evidencia (archivo:linea) |
|---|---|---|
| Supabase Auth como identity provider | OBSOLETO — Better Auth self-hosted | `sacdia-backend/src/auth/auth.module.ts:22-27`, `src/better-auth/`, `src/auth/strategies/jwt.strategy.ts:41` (HS256 con `BETTER_AUTH_SECRET`) |
| `POST /auth/update-password` FANTASMA | IMPLEMENTADO | `src/auth/auth.controller.ts:236` |
| `PATCH /admin/users/:userId/approval` FANTASMA | IMPLEMENTADO | `src/admin/admin-users.controller.ts:136` |
| `PATCH /admin/users/:userId` FANTASMA | IMPLEMENTADO | `src/admin/admin-users.controller.ts:147` |
| `GET /admin/honor-categories` FANTASMA | IMPLEMENTADO | `src/admin/admin-reference.controller.ts:414` |
| `POST /admin/honor-categories` FANTASMA | IMPLEMENTADO | `src/admin/admin-reference.controller.ts:422` |
| `GET /admin/honor-categories/:id` FANTASMA | IMPLEMENTADO | `src/admin/admin-reference.controller.ts:436` |
| `PATCH /admin/honor-categories/:id` FANTASMA | IMPLEMENTADO | `src/admin/admin-reference.controller.ts:444` |
| `DELETE /admin/honor-categories/:id` FANTASMA | IMPLEMENTADO | `src/admin/admin-reference.controller.ts:460` |
| `GET /admin/club-ideals` FANTASMA | IMPLEMENTADO (+ POST/PATCH/DELETE) | `src/admin/admin-reference.controller.ts:298,306,321,339` |
| `GET /clubs/:clubId/sections/:sectionId/evidence-folder` FANTASMA | IMPLEMENTADO bajo prefix `club-sections/:sectionId/evidence-folder` | `src/folders/evidence-folder.controller.ts:42,46` |
| `POST .../evidence-folder/sections/:efSectionId/submit` FANTASMA | IMPLEMENTADO | `src/folders/evidence-folder.controller.ts:65` |
| `POST .../evidence-folder/sections/:efSectionId/files` FANTASMA | IMPLEMENTADO | `src/folders/evidence-folder.controller.ts:91` |
| `DELETE .../evidence-folder/sections/:efSectionId/files/:fileId` FANTASMA | IMPLEMENTADO | `src/folders/evidence-folder.controller.ts:137` |
| `GET /clubs/:clubId/sections/:sectionId/members/insurance` FANTASMA | IMPLEMENTADO | `src/insurance/insurance.controller.ts:58` |
| `GET /users/:memberId/insurance` FANTASMA | IMPLEMENTADO | `src/insurance/insurance.controller.ts:123` |
| `POST /users/:memberId/insurance` FANTASMA | IMPLEMENTADO | `src/insurance/insurance.controller.ts:134` |
| `PATCH /insurance/:insuranceId` FANTASMA | IMPLEMENTADO | `src/insurance/insurance.controller.ts:177` |

### Observaciones

- 17 endpoints listados como "pendientes de implementacion" estaban ya implementados. Movidos a "RESUELTO: implementado" con file:line.
- Auth stack completo migrado de Supabase a Better Auth — `EXTERNAL-SERVICES-AUDIT.md` actualizado.
- Hay un mismatch de path entre app (que llama `/clubs/:clubId/sections/:sectionId/evidence-folder`) y backend (que expone `/club-sections/:sectionId/evidence-folder`). Documentado en la fila correspondiente — requiere revision de contrato.
- `REALITY-MATRIX.md` ya estaba sincronizado desde Wave 2 (mostraba estos endpoints como ALINEADO). Solo `DECISIONS-PENDING.md` y `EXTERNAL-SERVICES-AUDIT.md` estaban desincronizados.

---

## Órdenes de pago para camporees de unión (v1.1) — 2026-08-12

**Estado: RESUELTO (2026-08-13) — opción A, implementada.**

Decisión de negocio (2026-08-13): **el campo local cobra** la inscripción y reporta internamente a la unión cuánto pagó; el traslado del dinero LF → Unión es físico, fuera del sistema. La unión ve a los miembros registrados/pagados vía `camporee_members` (creados por el approve de la orden).

Implementación (branches `feat/payment-orders-union-camporees` en los 3 repos):
- Backend: columna `field_payment_orders.union_camporee_id` (migración `20260813130000`), endpoint `POST /union-camporees/:camporeeId/payment-orders`, fulfillment valida `union_camporee_local_fields` y crea members con `camporee_type: 'union'`; el register legacy de unión queda bloqueado cuando el LF del club del miembro tiene el flag activo.
- App: emisión vía ruta `/camporee/:id/payment-orders/issue?type=union`.
- Admin: tab "Órdenes de pago" habilitado también en camporees de unión (filtro `union_camporee_id`).

Respuestas a las preguntas abiertas: el costo es el de `union_camporees.registration_cost` (uniforme para todos los campos); el maker-checker de comprobantes lo opera cada campo local (mismos revisores `director-lf`/`assistant-lf`).

Contexto: el flujo de órdenes de pago territoriales (v1) cubre seguros y camporees **locales**. Los camporees de unión quedaron explícitamente fuera de alcance (plan `2026-08-12-ordenes-pago-territoriales-plan-ejecucion.md` §fuera-de-alcance). El kernel es agnóstico del propósito (puertos de fulfillment), así que la extensión técnica es acotada — pero hay una bifurcación de negocio que la condiciona.

**Decisión de negocio abierta: ¿quién cobra la inscripción de un camporee de unión?**

| Opción | Flujo de dinero | Impacto técnico | Estimación |
|---|---|---|---|
| A. El campo local cobra (y remite a la unión por fuera del sistema) | Club → caja/banco de su campo local, igual que hoy | Bajo: reutiliza folios, instrucciones de pago, revisores y scope territorial existentes. Cambios: DTO acepta `camporee_type`, fulfillment consulta `union_camporees` + valida `union_camporee_local_fields`, register con `camporee_type: 'union'`, UI app/admin muestran camporees de unión | ~2–4 días |
| B. La unión cobra directo | Club → banco de la unión | Alto: el modelo territorial del kernel asume campo local como emisor/receptor (folios `ORD{año}{LF}`, `field_payment_order_configs` por LF, revisores `director-lf`/`assistant-lf`). Requiere nueva dimensión de scope (unión), instrucciones de pago de unión, folios de unión y revisores `director-union`/`assistant-union` | ~1–2 semanas |

Datos ya disponibles: `union_camporees.registration_cost` existe (mismo costo para todos los campos); el acoplamiento actual del fulfillment a `local_camporees` está en 2 queries (`camporee-fulfillment.service.ts`).

Preguntas adicionales tras decidir A/B: ¿el costo puede variar por campo local participante? ¿el drain/maker-checker de comprobantes lo opera la unión o cada campo?

## Migración `audit_http_operations` huérfana en staging/prod — 2026-08-17

**Estado: RESUELTO (2026-08-17).**

Código mergeado en `development` vía [PR #402](https://github.com/abn-r/sacdia-backend/pull/402). `prisma migrate deploy` en Neon development: schema up to date — columnas `audit_logs.source` / `request_context` presentes y `20260812190000_audit_http_operations` registrada (`finished_at` 2026-08-12). Staging/prod ya la tenían; no se reaplicó.
