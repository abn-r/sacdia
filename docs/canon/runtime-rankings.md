# Runtime — Rankings institucionales y categorías de premio

**Estado**: ACTIVE
**Autoridad rectora**: `docs/canon/source-of-truth.md`
**Tipo de documento**: runtime canonizado, documented-as-built
**Ámbito**: clasificación anual de clubes por ejes institucionales configurables, Carpeta Anual de Evidencias, categorías de premio y pipeline automático de cálculo

<!-- VERIFICADO contra código 2026-04-22: schema Prisma, rankings.service.ts, controllers de rankings/award-categories y admin UI cruzados con implementación real. -->
<!-- VERIFICADO 8.4-C 2026-04-28: schema Prisma con columnas de componentes + composite, rankings.service.ts extendido con score-calculators, controllers de rankings/award-categories/ranking-weights y admin UI. 8.4-C shipped. -->
<!-- VERIFICADO 8.4-A 2026-04-29: modelos enrollment_rankings, section_rankings, enrollment_ranking_weights — field names, indexes y awarded_category_id confirmados contra schema.prisma y migrations 20260429000000–20260429000003. -->
<!-- VERIFICADO 2026-07-06: camporee_score_pct ya no usa asistencia/registro. Se calcula desde resultados oficiales de camporee_event_section_results sobre camporee_events.max_points en score-calculators/camporee-score.ts y member-rankings/services/camporee-score.service.ts. -->

---

## 1. Propósito

Canoniza el subsistema de **clasificación institucional de clubes** basado en ejes configurables. La Carpeta Anual de Evidencias es un componente central del ranking, pero no agota el ranking anual.

Este sistema es distinto del sistema de tiers de achievements (`docs/canon/runtime-achievements.md`). Los rankings operan a nivel club y año eclesiástico, no a nivel miembro.

---

## 2. Alcance canonizado

Dentro del canon:
- modelos `club_annual_rankings`, `award_categories`, `annual_folder_section_evaluations`;
- pipeline automático (cron) y recálculo manual;
- política de dense ranking y desempates;
- relación club_type ↔ award_category;
- interacción con carpetas cerradas y reopen.

Fuera del canon:
- visualización admin (iconografía, Trophy/Medal);
- comunicación pública de resultados (premiaciones, ceremonias).

---

## 3. Modelo de puntaje

Fuente primaria: `annual_folder_section_evaluations` (`schema.prisma:1953-1980`).

- `earned_points` (int, default 0) — puntos obtenidos por sección evaluada;
- `max_points` (int, default 0) — tope posible de la sección;
- `status` (enum `annual_folder_section_status_enum`, default `PENDING`): `PENDING | SUBMITTED | PREAPPROVED_LF | VALIDATED | REJECTED` (`schema.prisma:1688-1694`);
- `union_decision` (enum): `APPROVED | REJECTED_OVERRIDE`.

Regla de acumulación: sólo evaluaciones `VALIDATED` aportan `earned_points` al total de la carpeta anual. Las evaluaciones `REJECTED` cierran flujo, pero aportan 0 puntos; en un override de Unión se fuerza `earned_points = 0`.

Fuente agregada: `club_annual_rankings` (`schema.prisma:2026-2051`).

| Campo | Tipo | Nota |
|-------|------|------|
| `ranking_id` | `uuid` | PK, `gen_random_uuid()` |
| `club_enrollment_id` | `uuid` | FK a `club_enrollments` |
| `club_type_id` | `int` | FK a `club_types` |
| `ecclesiastical_year_id` | `int` | FK a `ecclesiastical_years` |
| `award_category_id` | `uuid` | FK a `award_categories`, default sentinel (ver §7) |
| `total_earned_points` | `int` | suma sobre secciones |
| `total_max_points` | `int` | |
| `progress_percentage` | `float` | |
| `rank_position` | `int?` | asignado en dense ranking sobre `composite_score_pct DESC` (ver §6) |
| `calculated_at` | `timestamptz` | |
| `folder_score_pct` | `float` | DEFAULT 0; porcentaje de puntaje de carpeta (0-100) |
| `finance_score_pct` | `float` | DEFAULT 0; porcentaje de meses con movimientos registrados antes del cierre mensual (0-100) |
| `camporee_score_pct` | `float` | DEFAULT 0; porcentaje de resultados oficiales de eventos de camporee puntuables (0-100) |
| `evidence_score_pct` | `float` | DEFAULT 0; porcentaje de evidencias validadas (0-100) |
| `composite_score_pct` | `float` | DEFAULT 0; promedio ponderado de los 4 componentes (0-100) |
| `composite_calculated_at` | `timestamptz?` | timestamp de la última actualización del composite |

Índice de soporte: `idx_rankings_composite` sobre `(ecclesiastical_year_id, club_type_id, composite_score_pct DESC)`.

Uniqueness: `(club_enrollment_id, ecclesiastical_year_id, award_category_id)`.

---

## 4. Categorías de premio (`award_categories`)

Modelo en `schema.prisma:2006-2024`:

- `award_category_id` (uuid, PK);
- `name` (varchar 200);
- `club_type_id` (int, nullable): `null` significa "aplica a todos los tipos";
- `min_points` (int, default 0) — umbral inferior para calificar;
- `max_points` (int, nullable) — `null` significa sin tope superior;
- `active` (boolean, default true) — soft delete;
- `order` (int) para orden visual.

Filtrado canonizado (`rankings.service.ts:207-209`):
- `club_type_id IS NULL` ⇒ categoría aplica a todos los tipos;
- `club_type_id = X` ⇒ categoría aplica solo al tipo X.

Un club califica para una categoría cuando `total_earned_points ∈ [min_points, max_points]` (con `max_points = null` ⇒ unbounded).

---

## 5. Pipeline automático

Servicio: `sacdia-backend/src/annual-folders/rankings.service.ts`.

- Cron `@Cron('0 2 * * *')` (línea 66) ejecuta `handleRankingsRecalculation()` diariamente a las 02:00 UTC;
- recálculo manual vía endpoint `POST /annual-folders/rankings/recalculate?year_id=...`. Encola job `rankings.recalculate` en `background-jobs` y responde 202. Rate limit: 1 vez cada 5 minutos. Sin Redis corre inline. En `development` (sacdia-backend #725): además del permiso `rankings:recalculate`, el endpoint exige rol global `admin` (que admite `assistant-admin` por alias) o `super-admin` (`@GlobalRoles`); la semilla de permisos sigue dándolo a los roles de campo, unión y división, pero el rol los frena con 403;
- lock distribuido de 10 minutos por año eclesiástico (evita concurrencia entre cron y manual).
- Kill-switch: `system_config[ranking.recalculation_enabled]` (default `true`) cortocircuita tanto el cron como el punto de entrada manual; cuando está en `false`, el pipeline retorna sin ejecutar ningún cálculo.
- El cron ahora calcula los puntajes de componente (folder / finance / camporee / evidence) y el composite mediante los servicios `score-calculators/*` antes del upsert.
- El recálculo por enrollment ejecuta los cuatro calculadores + `WeightsResolver` en `Promise.all` fuera de la transacción, para minimizar el tiempo de lock.
- Cada recálculo por enrollment emite una línea `logger.debug` estructurada con `{enrollment_id, year_id, scores, composite, weights_source}` para trazabilidad operativa.

Pasos del cálculo (`recalculateRankings`, líneas 123-264):

1. verificar `system_config[ranking.recalculation_enabled]`; si es `false`, salir sin error;
2. resolver año eclesiástico (default: año activo);
3. adquirir lock distribuido por `year_id`;
4. listar carpetas con `status ∈ {'evaluated', 'closed'}` (línea 126);
5. para cada carpeta, calcular los 4 component scores + composite (via calculadores + WeightsResolver) en paralelo;
6. upsert del ranking general (sentinel, ver §7) con todos los campos de score;
7. para cada categoría aplicable al `club_type_id` de la carpeta, upsert del ranking por categoría cuando `earned_points ∈ [min_points, max_points]` y `composite_score_pct ∈ [min_composite_pct, max_composite_pct]` según aplique;
8. asignar `rank_position` con dense ranking sobre `composite_score_pct DESC` (ver §6).

---

## 6. Política de desempate — dense ranking

Algoritmo en `rankings.service.ts:456-475`:

- agrupar por `(local_field_id, club_type_id, ecclesiastical_year_id, award_category_id)` cuando existe snapshot de jerarquía; las filas históricas sin `hierarchy_context_id` quedan en un grupo `unscoped`;
- ordenar descendente por `composite_score_pct` (desde 8.4-C; antes se ordenaba por `total_earned_points`);
- asignar rank con semántica densa: empates comparten rank; el siguiente grupo obtiene `prevRank + 1`.

Ejemplo: `[90.0, 90.0, 70.5, 70.5, 50.0] → [1, 1, 2, 2, 3]`.

No existe campo de tiebreaker adicional. Empates perfectos en `composite_score_pct` mantienen rank compartido por diseño.

---

## 7. Sentinel UUID para ranking general

Constante: `GENERAL_CATEGORY_ID = '00000000-0000-0000-0000-000000000000'` (`rankings.service.ts:21`).

Justificación: PostgreSQL trata `NULL <> NULL` para constraints únicos. Usar `null` en `award_category_id` rompería la unicidad `(club_enrollment_id, ecclesiastical_year_id, award_category_id)`. El sentinel permite representar "ranking general sin categoría específica" preservando la constraint y habilitando `upsert` de Prisma.

Política: el sentinel no puede aparecer en `award_categories` como categoría real; es un token de ausencia.

Desde 8.4-C, las filas sentinel también llevan los cuatro component scores (`folder_score_pct`, `finance_score_pct`, `camporee_score_pct`, `evidence_score_pct`) y el `composite_score_pct`, habilitando el mismo drill-down que las filas por categoría.

---

## 8. Interacción con carpetas cerradas

- `closeFolder()` (`annual-folders.service.ts:1382`) transiciona `status → 'closed'` desde `'submitted'` o `'evaluated'`;
- carpetas `closed` **sí participan** en ranking (la query incluye ambos estados, `rankings.service.ts:126`);
- carpetas `closed` **no admiten reopen** de secciones (`evaluation.service.ts:462-468`).

Implicación canónica: el cierre fija el resultado institucional del club para ese periodo operativo; el ranking puede recalcularse en posteriores ejecuciones del cron sin afectar la fuente de verdad.

---

## 9. Alcance institucional

- rankings cubren cualquier `club_type_id` con folder template activo para el año eclesiástico y folders evaluadas o cerradas;
- categorías con `club_type_id = null` aplican universalmente;
- categorías con `club_type_id = X` aplican solo a ese tipo.

No hay lista de clubes excluidos. El criterio de inclusión es operativo (tener folder evaluada/cerrada), no administrativo.

---

## 10. Superficie API canonizada

Rankings (permiso `rankings:read` | `rankings:recalculate`):

- `GET /club-sections/:sectionId/annual-ranking-progress?year_id` — scorecard móvil de una sola sección/club. Desde 2026-11-04 (backend PR #615) el guard ata `:sectionId` con `bind: club_section_membership`. Devuelve progreso anual propio (`current_points`, `max_points`, tier actual/siguiente, componentes y pendientes). No expone lista competitiva de otros clubes; esa visibilidad queda para administración. En `development` (sacdia-backend #725): la respuesta suma `territory` (campo local, unión y división, con id y nombre; los de unión y división pueden ser `null`) y los actores de unión y de división con `rankings:read` en un rol global leen las secciones de su territorio (misma comprobación jerárquica que la rama de admin; antes recibían 403); fuera de su territorio, o sin ese permiso global, el 403 sigue igual;
- `GET /annual-rankings?local_field_id&club_type_id&year_id` — leaderboard administrativo por campo local, tipo de club y año. Calcula puntos con la configuración anual (`annual_ranking_configs`), asigna posición densa por puntos y deriva el tier actual/siguiente con `ranking_tiers`. Requiere `rankings:read`; los roles de campo local leen solo su campo, y unión y división cualquier campo de su territorio (`assertLocalFieldInActorScope`). `read_global` ya no abre todo para `admin` / `assistant-admin` (2026-12-04): leen los campos de su ancla; solo `super-admin` es nacional. En `development` (sacdia-backend #725): la respuesta suma `without_evaluated_folder` (hermana de `data` y `total`): las secciones activas de ese campo (y del tipo, si se envía) sin fila general en `club_annual_rankings` para el año, por nombre de club, con `club_section_id`, `club_enrollment_id` (`null` sin inscripción del año) y `folder_status` (estado de la carpeta anual, `null` sin carpeta). «Evaluada» es la regla de esa fila general, compartida con `territory-summary`;
- `GET /annual-ranking-configs?union_id&local_field_id&club_type_id&year_id` — lista configuraciones anuales de puntaje y budgets por componente. La resolución efectiva para un Campo Local prefiere la configuración activa de su Unión y luego la configuración local. Permiso `ranking_weights:read`. En `development` (sacdia-backend #725): la lista se recorta al territorio del actor con el mismo predicado jerárquico de lectura que usan las escrituras, y un actor de campo local ve además la configuración de su unión (la que su campo hereda); un actor sin nivel territorial recibe `[]` y un rol territorial sin territorio asignado, 403 `ADMIN_USER_SCOPE_MISSING`. `total` cuenta las filas visibles. Antes la lista era la de todas las configuraciones activas;
- `POST /annual-ranking-configs` — crea la configuración anual por Unión o Campo Local/año/tipo de club. El body debe incluir exactamente uno entre `union_id` y `local_field_id`; Unión tiene precedencia. Permiso `ranking_weights:write`; la Unión o el Campo Local de la configuración debe estar en el territorio del actor (403 `ANNUAL_RANKING_CONFIG_TERRITORY_DENIED`, desde 2026-12-04); valida suma de ejes/componentes = `max_points` y exige componente `annual_evidence_folder`;
- `PATCH /annual-ranking-configs/:id` — actualiza máximo anual y reemplaza budgets de ejes/componentes. Permiso `ranking_weights:write`; mismo control de territorio sobre la configuración (también en `DELETE`, que la desactiva); no permite cambiar `annual_evidence_folder.max_points` si ya existen carpetas creadas para ese scope/año/tipo;
- `GET /ranking-tiers` — lista rangos globales activos (`ranking_tiers`) usados para derivar Diamante/Oro/etc. Permiso `ranking_weights:read`;
- `PATCH /ranking-tiers/:id` — actualiza un rango global; `band_percentage` debe ser positivo. Permiso `ranking_weights:write`;
- `GET /annual-folders/rankings?club_type_id&year_id[&category_id][&local_field_id]` — cada fila incluye IDs de navegación (`club_enrollment_id`, `ecclesiastical_year_id`, `local_field_id`) y los 6 campos nuevos: `folder_score_pct`, `finance_score_pct`, `camporee_score_pct`, `evidence_score_pct`, `composite_score_pct`, `composite_calculated_at`. Acepta `rankings:read` desde rol global o desde la asignación activa de club. Si `local_field_id` se omite, el backend usa primero el campo local de la asignación activa y luego el campo local efectivo/perfil del usuario; si se envía explícito, valida acceso jerárquico histórico o coincidencia con la asignación activa antes de consultar;
- `GET /annual-folders/rankings/club/:enrollmentId?year_id` — ídem;
- `GET /annual-folders/rankings/:enrollmentId/breakdown?year_id` — drill-down por enrollment: devuelve composite + pesos aplicados + detalle de cada componente. Permiso `rankings:read`. El admin ya no lo usa: el desglose oficial es el del modelo de puntos (§13);
- `POST /annual-folders/rankings/recalculate?year_id` — encola recálculo de club y responde 202; poll GET rankings. En `development` (sacdia-backend #725): exige además rol global `admin` / `assistant-admin` / `super-admin` (ver §5);
- `GET /annual-rankings/territory-summary` — resumen por territorio hijo del progreso anual. En `development` (sacdia-backend #725): query nueva `local_field_id`, `club_type_id` y `scope=all` (solo `super-admin`); cada fila y el bloque `parent` suman campos, secciones, evaluadas, `without_evaluated_folder_count` y `by_tier`, y `parent` suma `close_to_next`. Sin `division_id`: no existe bind de división. Contrato completo en `docs/api/ENDPOINTS-LIVE-REFERENCE.md`; el consumo de la app, en `docs/features/supervision-territorial.md`;
- `GET /section-rankings` — progreso por sección (permisos `section_rankings:read_*`, §14.7). En `development` (sacdia-backend #725): filtros `local_field_id`, `union_id` y `club_type_id` (se combinan con Y con el alcance del actor), `sort=rank|progress_asc`, columnas de club, campo local, tipo y `composition`, y `summary` con las bandas de porcentaje del conjunto filtrado;

Award categories (permisos `award_categories:*`):

- `POST /award-categories`;
- `GET /award-categories?club_type_id&active` — filtra `is_legacy = false` por defecto; `?include_legacy=true` para histórico;
- `GET /award-categories/:categoryId`;
- `PATCH /award-categories/:categoryId`;
- `DELETE /award-categories/:categoryId` (soft delete).

### Ranking weights (permisos `ranking_weights:read` | `ranking_weights:write`)

Pesos del composite ponderado (modelo anterior). Desde 2026-10-29 el admin no tiene pantalla para editarlos: el ranking oficial es el modelo de puntos (§13). Los endpoints siguen en el backend y los permisos `ranking_weights:*` siguen protegiendo los rangos globales (`/ranking-tiers`). Desde 2026-12-04 `PATCH /ranking-tiers/:id` y `POST` / `PATCH` / `DELETE /ranking-weights` son nacionales: `@ExactGlobalRoles(admin, assistant-admin)` (`super-admin` siempre pasa) además de `ranking_weights:write`; los roles de Unión y Campo local no los editan y configuran sus presupuestos con `/annual-ranking-configs`. Capability `annual_progress.configure_national`.

- `GET /ranking-weights` — lista configuraciones (default global + overrides por club_type);
- `GET /ranking-weights/:id` — detalle de una configuración;
- `POST /ranking-weights` — crear override por `club_type_id`; body requiere los 4 pesos; valida que sumen 100 (HTTP 400) y que no haya duplicado de `club_type_id` (HTTP 409);
- `PATCH /ranking-weights/:id` — actualización parcial; re-valida suma = 100;
- `DELETE /ranking-weights/:id` — eliminar override; la fila con `club_type_id = NULL` (global default) no puede eliminarse (HTTP 400).

Evaluations:

- `POST /annual-folders/:folderId/sections/:templateSectionId/evaluate`;
- `POST /annual-folders/:folderId/sections/:templateSectionId/reopen`;
- `POST /annual-folders/:folderId/sections/:templateSectionId/confirm-union`;
- `GET /annual-folders/:folderId/evaluations`.

El parámetro `:templateSectionId` (id de la sección de plantilla) se llamaba `:sectionId`; el renombre es documental, la URL no cambia (backend PR #615, 2026-11-04).

Contrato exacto en `docs/features/annual-folders-scoring.md` y `docs/api/ENDPOINTS-LIVE-REFERENCE.md`.

---

## 11. Relación con otros canones

- `docs/canon/runtime-sacdia.md` — Carpeta Anual de Evidencias como fuente de verdad operativa de evaluaciones.
- `docs/canon/runtime-achievements.md` — sistema de tiers de miembro (no confundir).
- `docs/canon/dominio-sacdia.md` — club raíz, sección operativa.
- `docs/canon/decisiones-clave.md` — decisión 12 (canonización de rankings y award categories).

---

## 12. Invariantes

- ningún ranking puede existir sin carpeta evaluada o cerrada que lo respalde;
- el sentinel UUID nunca puede usarse como `award_category_id` real en `award_categories`;
- dense ranking es la única semántica de ranking permitida;
- recálculo manual y cron no pueden ejecutarse concurrentemente para el mismo año (lock distribuido);
- los 4 pesos de una configuración `ranking_weight_configs` deben sumar exactamente 100 (enforced por DB CHECK + API);
- `ranking.recalculation_enabled = false` inhibe todo recálculo; no debe bypass en ninguna ruta.

---

## 13. Ranking anual por ejes configurables

**Vigente desde**: 2026-05-31

La superficie nueva de ranking anual (`/club-sections/:sectionId/annual-ranking-progress`, `/annual-rankings`, `/annual-ranking-configs`) calcula puntos desde `annual_ranking_configs` y `annual_ranking_axis_configs`.

**Modelo oficial** (decisión 2026-10-29): el ranking anual de clubes se muestra con este modelo de puntos. En el admin, la lista (`/dashboard/annual-folders/rankings`) usa `GET /annual-rankings` y cada fila trae `club_section_id`; "Ver desglose" abre `/dashboard/annual-folders/rankings/:sectionId/breakdown?year_id=N`, que lee `GET /club-sections/:sectionId/annual-ranking-progress` (puntos, rango y siguiente rango, ejes con sus componentes y secciones pendientes de la carpeta anual). Ambos endpoints usan la misma configuración y el mismo cálculo, así que lista y desglose coinciden. El admin ya no muestra el desglose del composite ponderado (`/annual-folders/rankings/:enrollmentId/breakdown`); el endpoint sigue en el backend.

**Panel admin, «Progreso anual» V2 (en `development`, sacdia-admin #344)**: una sola pantalla, `/dashboard/annual-folders/rankings`, con tres pestañas por `?tab=`: `clubs` (por defecto), `sections` y `config`. «Clubes» siempre; «Secciones» y «Configuración» solo si el actor puede ver las pantallas `section-rankings` y `annual-folders-ranking-config` del catálogo. El sidebar tiene un solo ítem, «Progreso anual». Desde un territorio agregado la pantalla lee `GET /annual-rankings/territory-summary` (siempre con `club_type_id`); desde un campo local, `GET /annual-rankings` (en vivo, con `without_evaluated_folder`); «Secciones» lee `GET /section-rankings` (`sort=progress_asc`) y, para pedir una unión, necesita bajar al menos a ella. Los niveles agregados se rotulan «Al cierre del {fecha}» (foto nocturna) y campo y club, «En vivo». La página del club es `/dashboard/annual-folders/rankings/:sectionId?year_id=N` y lee `GET /club-sections/:sectionId/annual-ranking-progress`; el 403 de ese endpoint (unión o división fuera de su territorio) se pinta con el estado de error de la página. El botón de recalcular solo aparece con la capability `recalculate` de la pantalla `annual-folders-rankings` (permiso `rankings:recalculate` y rol `admin`; el backend no tiene capability para esta ruta, el admin replica la compuerta del `@GlobalRoles`). Rutas que ahora solo redirigen: `/dashboard/annual-folders/rankings/:sectionId/breakdown` (a la página del club, conservando `year_id`), `/dashboard/annual-folders/ranking-config` y `/dashboard/annual-folders/categories` (a `?tab=config`), `/dashboard/section-rankings` (a `?tab=sections`, conservando `year_id`, `club_type_id`, `union_id` y `local_field_id`, y descartando `club_id`) y `/dashboard/section-rankings/:sectionId/members` (a `?tab=sections`). La ruta `/dashboard/member-rankings/:enrollmentId/breakdown` se borró.

### Ejes canónicos

| Eje | Componentes |
|-----|-------------|
| `administrative` — Cumplimiento Administrativo | `annual_evidence_folder`, `monthly_reports_timeliness`, `finance_compliance`, `institutional_data_completeness` |
| `operational` — Vida Operativa del Club | `activities_registered`, `attendance_participation`, `camporee_events`, `class_investiture_progress`, `sacdia_operational_usage` |

Los presupuestos de puntos son configurables por scope jerárquico (`union_id` o `local_field_id`) + año + tipo de club. Unión tiene precedencia: si existe configuración activa de Unión para el año/tipo, los Campos Locales debajo no pueden publicar una configuración divergente. El default recomendado sigue siendo 50/50 entre ejes, pero el sistema valida que:

```text
SUM(active axes.max_points) = annual_ranking_configs.max_points
SUM(active components.max_points by axis) = axis.max_points
annual_evidence_folder.max_points = SUM(active folder_template_sections.max_points) para cualquier plantilla activa efectiva
```

### Fórmulas runtime

Cada componente devuelve `score_pct` en rango `0–100`. Por default, los puntos se calculan como:

```text
component_points = ROUND(score_pct / 100 * component.max_points)
```

Excepción canónica: `annual_evidence_folder` usa los puntos reales snapshot de la Carpeta Anual (`total_earned_points / total_max_points`) y expone esos valores como `earned_points/max_points`. No se reescala contra un presupuesto paralelo; el presupuesto de la carpeta nace de `annual_evidence_folder.max_points` y la plantilla activa debe distribuir exactamente ese total.

| Component key | Fuente runtime | Fórmula inicial |
|---|---|---|
| `annual_evidence_folder` | `annual_folders` | `total_earned_points / total_max_points` reales de la Carpeta Anual de Evidencias; `progress_percentage` solo normaliza el porcentaje |
| `monthly_reports_timeliness` | `monthly_reports` + `ecclesiastical_years` | informes `submitted` entregados antes del día `ranking.monthly_report_deadline_day` (default 5) / meses esperados del año eclesiástico |
| `finance_compliance` | `finance_period_closings` + `finances` + `club_sections` | meses del año calendario con cierre (`closed_at` no nulo) y al menos un movimiento activo del club registrado antes del cierre (`created_at <= closed_at`) / 12. El cierre es automático (día 1, 00:00 UTC), por eso no mide la fecha del cierre sino si el club registró movimientos antes. Ya no usa `ranking.finance_closing_deadline_day`. |
| `institutional_data_completeness` | `club_enrollments` + `club_sections` | campos institucionales completos / 10 campos esperados: dirección, horario, director, secretaría, tesorería, nombre, teléfono, email, coordenadas y meta de almas |
| `activities_registered` | `activity_instances` + `activities` | actividades activas de la sección en el año / `ranking.activities_registered_target` (default 12), con tope 100 |
| `attendance_participation` | `weekly_records` + `unit_members` | promedio de `weekly_records.attendance` de miembros activos de la sección en los años calendario cubiertos por el año eclesiástico |
| `camporee_events` | `camporee_events` + `camporee_event_section_results` | puntos oficiales activos otorgados a la sección / puntos máximos de eventos puntuables locales/unión en alcance |
| `class_investiture_progress` | `enrollments` | clases activas con `investiture_status IN ('APPROVED', 'INVESTIDO')` / clases activas de miembros de la sección |
| `sacdia_operational_usage` | registros operativos útiles | usuarios activos de la sección con actividad operativa útil / usuarios activos de la sección; no usa logins/sesiones como métrica de vanidad |

`sacdia_operational_usage` considera acciones útiles como registros semanales, matrículas de clases, progreso de clase, informes mensuales enviados y actividades creadas dentro del año eclesiástico.

## 14. Criterios institucionales ampliados legacy (8.4-C)

**Vigente desde**: 2026-04-28

El composite ranking combina cuatro criterios institucionales en un único índice por club por año eclesiástico:

| Criterio | Campo | Descripción |
|----------|-------|-------------|
| **Carpeta Anual de Evidencias** | `folder_score_pct` | Porcentaje de puntos obtenidos sobre el total de la Carpeta Anual de Evidencias evaluada |
| **Finanzas** | `finance_score_pct` | Proporción de meses (sobre 12) en los que el club registró al menos un movimiento antes del cierre automático del mes. Los movimientos creados después del cierre no cuentan. |
| **Camporee** | `camporee_score_pct` | Porcentaje de puntos oficiales obtenidos por la sección en eventos de camporee puntuables activos: `sum(camporee_event_section_results.total_awarded_points) / sum(camporee_events.max_points)` |
| **Evidencias** | `evidence_score_pct` | Proporción de secciones de la carpeta anual en `VALIDATED` sobre las decididas (`VALIDATED` + `REJECTED`), contando todas las carpetas del club en el año (`annual_folder_section_evaluations`, sacdia-backend #734). `PENDING`, `SUBMITTED` y `PREAPPROVED_LF` quedan fuera como pendientes; `CLOSED_YEAR` también queda fuera |

### Pesos

Los pesos globales por defecto son `60 / 15 / 15 / 10` (folder / finance / camporee / evidence). Pueden sobreescribirse por `club_type_id` en `ranking_weight_configs`. La suma siempre debe ser exactamente 100 (CHECK constraint + API validation).

### Auditoría de alineación anual

Para verificar que la configuración anual sigue alineada con ejes, componentes canónicos y la Carpeta Anual de Evidencias:

```bash
cd /Users/abner/Documents/development/sacdia/sacdia-backend
pnpm exec tsx scripts/audit-annual-ranking-alignment.ts --dry-run
```

El modo `--dry-run` imprime los checks sin conectarse a base de datos. Sin `--dry-run`, el script usa `ANNUAL_RANKING_AUDIT_DATABASE_URL` o `DATABASE_URL` y ejecuta solo consultas `SELECT` dentro de una transacción `READ ONLY`.

### Semántica temporal

Los rankings históricos (antes de 2026-04-28) retienen `0` en los 5 campos nuevos vía `DEFAULT 0`; no se ejecuta recomputación retroactiva. El composite solo es significativo desde el año eclesiástico en que se ejecute el primer recálculo post-8.4-C.

### Categorías legacy

Las filas de `award_categories` creadas antes de 2026-04-28 están marcadas con `is_legacy = true` y no participan en el composite ranking. Solo las categorías con `is_legacy = false` y `min_composite_pct`/`max_composite_pct` configurados evalúan el composite. El GET de `award_categories` excluye legacy por defecto (`?include_legacy=true` para histórico).

### Referencias

- Spec: `docs/history/superpowers/specs/2026-04-28-clasificacion-criterios-ampliados-design.md` (histórico)
- Plan: `2026-04-28-clasificacion-criterios-ampliados.md` (plan eliminado; git conserva el historial)

---

## 15. Clasificación de miembros y secciones (8.4-A)

**Estado**: shipped 2026-04-29
**Spec**: `docs/history/superpowers/specs/2026-04-29-clasificacion-seccion-miembro-design.md` (histórico)
**Audit**: `2026-04-29-section-member-schema-audit.md` (auditoría eliminada; git conserva el historial) (commit `643b694`)
**Canon de decisión**: `docs/canon/decisiones-clave.md` §22

Este subsistema extiende el pipeline existente de clasificación institucional de clubes hacia un nivel más granular: enrollment (miembro activo) y sección de club. Funciona de forma independiente con dark-launch propio (kill-switches separados) y no altera el pipeline club-level §5.

---

### 14.1 Modelos de persistencia

Tres tablas nuevas creadas por la migración `20260429000000_enrollment_rankings_schema`:

**`enrollment_rankings`** — registro por (enrollment_id, ecclesiastical_year_id):

| Campo | Tipo | Nota |
|-------|------|------|
| `id` | `uuid` PK | `gen_random_uuid()` |
| `enrollment_id` | `integer` NOT NULL | FK → `enrollments(enrollment_id)` ON DELETE CASCADE |
| `user_id` | `uuid` NOT NULL | FK → `users(user_id)` |
| `club_id` | `integer` NOT NULL | FK → `clubs(club_id)` |
| `club_section_id` | `integer` | FK → `club_sections(club_section_id)`, nullable |
| `ecclesiastical_year_id` | `integer` NOT NULL | FK → `ecclesiastical_years(year_id)` |
| `class_score_pct` | `NUMERIC(5,2)` | señal clases, NULL si sin progreso |
| `investiture_score_pct` | `NUMERIC(5,2)` | señal investidura binaria, NULL si sin enrollment |
| `camporee_score_pct` | `NUMERIC(5,2)` | señal de resultados oficiales de eventos camporee, NULL si no hay eventos puntuables del año |
| `composite_score_pct` | `NUMERIC(5,2)` | puntaje compuesto final ∈ [0, 100] |
| `rank_position` | `integer?` | asignado vía DENSE_RANK, NULLS LAST |
| `awarded_category_id` | `uuid?` | FK → `award_categories`, nullable |
| `composite_calculated_at` | `timestamptz` | timestamp del último cálculo |

Uniqueness: `UNIQUE(enrollment_id, ecclesiastical_year_id)`.
Índices: `(club_id, ecclesiastical_year_id)`, `(club_section_id, ecclesiastical_year_id)`, `(club_id, ecclesiastical_year_id, composite_score_pct DESC)`, `(user_id)`, `(awarded_category_id)`.
CHECK constraints: cada señal ∈ [0, 100] o NULL; composite ∈ [0, 100] o NULL.

**`section_rankings`** — agregado puro por (club_section_id, ecclesiastical_year_id):

| Campo | Tipo | Nota |
|-------|------|------|
| `id` | `uuid` PK | |
| `club_section_id` | `integer` NOT NULL | FK → `club_sections` |
| `ecclesiastical_year_id` | `integer` NOT NULL | FK → `ecclesiastical_years` |
| `club_id` | `integer` NOT NULL | FK → `clubs` |
| `composite_score_pct` | `NUMERIC(5,2)` | AVG de enrollment_rankings.composite WHERE NOT NULL |
| `active_enrollment_count` | `integer` | enrollments activos en la sección (default 0) |
| `rank_position` | `integer?` | DENSE_RANK NULLS LAST |
| `awarded_category_id` | `uuid?` | FK → `award_categories`, nullable |
| `calculated_at` | `timestamptz` | |

Uniqueness: `UNIQUE(club_section_id, ecclesiastical_year_id)`.
Índices: `(club_id, ecclesiastical_year_id)`, `(composite_score_pct)`.

**`enrollment_ranking_weights`** — pesos por (club_type_id, ecclesiastical_year_id):

| Campo | Tipo | Nota |
|-------|------|------|
| `id` | `uuid` PK | |
| `club_type_id` | `integer?` | FK → `club_types`, NULL = fila global por defecto |
| `ecclesiastical_year_id` | `integer?` | FK → `ecclesiastical_years`, NULL = fila global |
| `class_pct` | `DECIMAL(5,2)` | peso señal clases |
| `investiture_pct` | `DECIMAL(5,2)` | peso señal investidura |
| `camporee_pct` | `DECIMAL(5,2)` | peso señal de resultados oficiales de eventos camporee |
| `is_default` | `boolean` | true solo en la fila global única |

Uniqueness: `UNIQUE(club_type_id, ecclesiastical_year_id)`.
Constraint sum=100: aplicada en servicio con tolerancia IEEE `Math.abs(sum − 100) ≤ 0.01`. No existe constraint DB equivalente (Decimal precision no garantiza comparación exacta).
Seeded en migración `20260429000002_enrollment_rankings_seeds`: fila global `is_default=true` con pesos 50/30/20.

---

### 14.2 Pipeline de cálculo

Orquestador: `MemberRankingsRecalculateService.recalculateAll(yearId?)` en `sacdia-backend/src/rankings/member-rankings/services/`.

**Calculadores por enrollment** (3 señales, Fase 1):

- `ClassScoreService` — lee `class_module_progress` filtrando por `enrollment.ecclesiastical_year_id`. Score = (módulos activos con score IS NOT NULL / total módulos activos) × 100. NULL si sin progreso.
- `InvestitureScoreService` — lee `enrollments.investiture_status`. `INVESTIDO` → 100; `IN_PROGRESS` → 0; sin enrollment → NULL.
- `CamporeeScoreService` — resuelve la sección del enrollment y su jerarquía institucional; luego lee eventos puntuables activos de camporees locales/unión del año y sus resultados en `camporee_event_section_results`. Score = `sum(total_awarded_points) / sum(camporee_events.max_points) × 100`. NULL si no existen eventos puntuables del año. Las filas de asistencia/registro (`camporee_members`, `camporee_clubs`) no otorgan puntos de ranking.

**Composite y sección**:

- `MemberCompositeScoreService` — combina las 3 señales con pesos resueltos por `WeightsResolverService` (busca override de `(club_type_id, year_id)`, fallback a fila `is_default=true`). NULL redistribution proporcional: si una señal es NULL su peso se distribuye entre las señales presentes. Si todas NULL → composite NULL.
- `EnrollmentClubResolverService` — resuelve `club_id` y `club_section_id` desde el enrollment (necesario porque `enrollments` → `club_sections` → `clubs`).
- `SectionAggregationService` — calcula `section_rankings` como AVG de `enrollment_rankings.composite_score_pct WHERE NOT NULL` agrupado por `(club_section_id, ecclesiastical_year_id)`.

Rutas de archivo:
- `sacdia-backend/src/rankings/member-rankings/services/`
- `sacdia-backend/src/rankings/section-rankings/services/`
- `sacdia-backend/src/annual-folders/rankings.service.ts` — orquestador cron (integra club + enrollment + section secuencialmente). El barrido de miembros solo incluye inscripciones `record_kind = OPERATIONAL`. Si una inscripción ya pasó a certificado histórico, el recálculo borra su fila de `enrollment_rankings`. El listado, el desglose y el promedio de sección tampoco la cuentan.

---

### 14.3 Pesos (weights)

Resolución:
1. Buscar fila en `enrollment_ranking_weights` WHERE `club_type_id = X AND ecclesiastical_year_id = Y`.
2. Si no existe, usar fila `is_default = true` (única fila global).
3. Los tres pesos deben sumar 100 ± 0.01 (validado en `MemberRankingWeightsService` en CREATE y PATCH).

Errores canónicos:
- `WEIGHTS_SUM_INVALID` — suma fuera del rango de tolerancia.
- `WEIGHTS_CONFLICT` — ya existe un override para ese (club_type_id, ecclesiastical_year_id).
- `DEFAULT_WEIGHTS_NOT_DELETABLE` — intento de eliminar la fila `is_default=true`.

---

### 14.4 Cron y recálculo

- Cron: mismo job `0 2 * * *` UTC extendido. Secuencia: club → enrollment → section.
- Orquestador de recálculo: `recalculateAll(yearId?)` — sin `yearId` usa año eclesiástico activo.
- BullMQ jobId dedup: cada ejecución usa `jobId` único por año para evitar duplicados en cola.
- Kill-switches duales en `system_config`:
  - `ranking.recalculation_enabled` (boolean) — controla el pipeline club-level existente.
  - `member_ranking.recalculation_enabled` (boolean) — controla exclusivamente el pipeline 8.4-A (enrollment + section). Validado en `POST /api/v1/member-rankings/recalculate` antes de encolar; responde `400 RECALCULATION_DISABLED` si está deshabilitado. El endpoint encola `recalculateAll` y no espera el cálculo.
- Rate limit manual: 5 minutos entre disparos de `POST /api/v1/member-rankings/recalculate`.

---

### 14.5 Asignación de posición de ranking

**Enrollment rankings** (`enrollment_rankings.rank_position`):
- `DENSE_RANK() OVER (PARTITION BY (club_id, club_section_id, ecclesiastical_year_id) ORDER BY composite_score_pct DESC NULLS LAST)`.
- Cada sección ordena a sus propios miembros desde el puesto 1 (los miembros se listan por sección). Enrollments sin sección (`club_section_id` NULL) se ordenan juntos dentro de su club.
- Empates comparten rank; el grupo siguiente obtiene `prevRank + 1`.
- Enrollments sin composite (NULL) también reciben puesto: quedan al final de su sección (`NULLS LAST`).

**Section rankings** (`section_rankings.rank_position`):
- `DENSE_RANK() OVER (PARTITION BY (club_id, ecclesiastical_year_id) ORDER BY composite_score_pct DESC NULLS LAST)`: las secciones de un club se ordenan entre sí.
- Secciones sin miembros con composite reciben composite NULL y quedan al final del club (`NULLS LAST`).

Invariante: `rank_position ∈ ℕ⁺` cuando NOT NULL; NULL es semánticamente "sin posición asignada" (no es cero ni último).

---

### 14.6 Redistribución NULL en composite

Cuando una o más señales son NULL (ej. primer mes sin clases abiertas → `class_score_pct = NULL`), `MemberCompositeScoreService` redistribuye el peso de las señales ausentes de forma proporcional entre las señales presentes:

```
peso_redistribuido_i = peso_i + (peso_nulls × peso_i / sum(pesos_presentes))
```

Si **todas** las señales son NULL → `composite_score_pct = NULL`.

Esto evita penalizar a miembros cuya falta de señal se debe a datos no disponibles (sin eventos camporee puntuables del año, sin clases abiertas) en lugar de inactividad real.

Para el algoritmo exacto, ver `MemberCompositeScoreService` en `sacdia-backend/src/rankings/member-rankings/services/`.

---

### 14.7 Visibilidad / RBAC

**Perfiles de autorización**: `ResolvedAuthorizationProfile` (patrón existente del sistema RBAC).

**Waterfall para member-rankings** (`GET /api/v1/member-rankings` y `GET /:enrollmentId/breakdown`):

1. `member_rankings:read_global` — admin/super-admin: ve todos los enrollments sin filtro de club.
2. `member_rankings:read_division` — director/asistente de división: clubes cuya unión pertenece a su división.
3. `member_rankings:read_union` — director/asistente de unión: clubes cuyo campo local pertenece a su unión.
4. `member_rankings:read_lf` — coordinador de campo local: ve enrollments de clubes en su campo.
5. `member_rankings:read_club` — director de club: ve enrollments de su club.
6. `member_rankings:read_section` — director de sección: ve enrollments de su sección.
7. `member_rankings:read_self` — miembro: solo su propio ranking (endpoint `/me`).

La división o unión sale del scope del rol global (`effective.scope.global`); sin ella la lista sale vacía y una fila individual responde 403.

Sin ninguno de estos permisos → acceso denegado (403).

**Waterfall para section-rankings** (`GET /api/v1/section-rankings` y `GET /:sectionId/members`):

1. `section_rankings:read_global` — admin/super-admin.
2. `section_rankings:read_division` — director/asistente de división.
3. `section_rankings:read_union` — director/asistente de unión.
4. `section_rankings:read_lf` — coordinador campo local.
5. `section_rankings:read_club` — director de club.

En el admin, la pantalla de clasificación de secciones y el desglose de un miembro (`/dashboard/member-rankings/:enrollmentId/breakdown`) aceptan los mismos permisos. Antes el desglose no tenía entrada en el catálogo de pantallas y solo lo abría super-admin (corregido en el PR #279 de sacdia-admin). En `development` (sacdia-admin #344): el admin ya no tiene la ruta del desglose de miembro ni la entrada `member_breakdown` del catálogo; la pestaña «Secciones» de «Progreso anual» acepta los mismos permisos `section_rankings:read_*`. Los endpoints `GET /section-rankings/:sectionId/members` y `GET /member-rankings/:enrollmentId/breakdown` siguen en el backend (los usa la app).

**Kill-switch de visibilidad**: `member_ranking.recalculation_enabled=false` no bloquea lecturas. La visibilidad de `/me` se valida en el servicio contra el perfil RBAC del llamante.

**Respuesta**: cada fila trae `member_name` con el nombre completo (`name` + apellido paterno + materno; `/me` y el top-N siguen anonimizados como `Miembro #N`). En `development` (sacdia-admin #344): el admin ya no lista miembros de una sección ni abre su desglose; el avance de los miembros vive en los puntos de Unidades. Un componente sin datos (`null`) se muestra como "no cuenta en el puntaje global" (ver §14.6).

---

### 14.8 MEMENTO — Naming híbrido (Audit A11, lock permanente)

Este sistema usa una convención de naming híbrido que NO debe revertirse post-implementación (decisión §22).

| Capa | Nombre usado | Ejemplo |
|------|-------------|---------|
| Schema DB (tablas físicas) | `enrollment_*` | `enrollment_rankings`, `enrollment_ranking_weights` |
| Prisma model | `EnrollmentRanking`, `EnrollmentRankingWeight` | — |
| FK en DB | `enrollment_id` (INTEGER) | campo en `enrollment_rankings` |
| API REST (rutas externas) | `member-*` | `/api/v1/member-rankings`, `/api/v1/member-ranking-weights` |
| Permisos RBAC | `member_rankings:*`, `member_ranking_weights:*` | `member_rankings:read_club` |
| DTOs (capa API) | `MemberRanking*` | `MemberRankingResponseDto`, `MemberBreakdownDto` |
| system_config keys | `member_ranking.*` | `member_ranking.recalculation_enabled` |
| UI / strings user-facing | `member` / `miembro` | — |

**Razón del híbrido**: La entidad real en DB es `enrollment` (una inscripción puede tener múltiples miembros históricos en teoría). El término user-facing es "miembro" (más claro para directores y padres). El audit A11 verificó que la dualidad es intencional y que ambos naming están correctamente aislados en sus respectivas capas.

**Audit lock**: las tablas `enrollment_rankings` y `enrollment_ranking_weights` **NO se renombran** post-implementación. Las rutas `/api/v1/member-rankings` y `/api/v1/member-ranking-weights` **NO se cambian**. Cualquier propuesta de unificación requiere una nueva decisión de arquitectura con migración explícita.

---

### 14.9 Invariantes 8.4-A

- `composite_score_pct ∈ [0, 100]` cuando NOT NULL (CHECK constraint en DB + validación de servicio).
- `rank_position ∈ ℕ⁺` cuando NOT NULL; NULL es semánticamente "sin posición asignada".
- `sum(class_pct, investiture_pct, camporee_pct) = 100 ± 0.01` (validado en servicio en CREATE/PATCH de weights).
- El filtrado RBAC de scope (club_id / section_id / field_id) se aplica **antes** de devolver datos; ningún endpoint expone datos fuera del scope autorizado.
- La fila `is_default=true` en `enrollment_ranking_weights` no puede eliminarse (`DEFAULT_WEIGHTS_NOT_DELETABLE`).
- El pipeline enrollment + section corre **después** del pipeline club en el mismo cron (secuencia garantizada por diseño del orquestador).
