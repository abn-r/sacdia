# Member of Month (miembro del mes)

**Estado**: IMPLEMENTADO
**Actualizado**: 2026-12-14 (Miembro del mes V2: evaluaciones registradas, cobertura territorial, hora de México, cierre de año; sacdia-backend #733, sacdia-admin #349 y sacdia-app #332)

## Descripcion de dominio

Miembro del Mes reconoce al integrante con mayor puntaje semanal acumulado dentro de una seccion para un mes y ano determinados. El ranking se calcula sobre `weekly_record_scores` asociados a participantes de puntaje de unidades activas de esa seccion (miembros activos, capitán y secretario de la unidad; nunca el consejero ni el consejero suplente) y admite empates. Las semanas de scoring son domingo–sábado (hora México); una semana cuenta para el mes del sábado que la cierra. Cuando existen registros con `weekly_records.unit_id`, la evaluacion usa esa unidad; los registros legacy sin unidad se usan solo como fallback para no perder historico.

La feature combina consulta del ganador vigente, historial paginado, evaluacion manual protegida e evaluacion automatica por cron para el mes anterior. Tambien dispara notificaciones hacia ganadores y directores de la seccion.

## Que existe (verificado contra codigo)

### Backend (MemberOfMonthModule)
- **Controller**: `src/member-of-month/member-of-month.controller.ts`
- **Service**: `src/member-of-month/member-of-month.service.ts`
- **Cron**: `src/member-of-month/member-of-month-cron.service.ts`
- **Endpoints**:
  - `GET /api/v1/clubs/:clubId/sections/:sectionId/member-of-month` - obtener ganador(es) del mes actual
  - `GET /api/v1/clubs/:clubId/sections/:sectionId/member-of-month/history` - historial paginado por periodo
  - `POST /api/v1/clubs/:clubId/sections/:sectionId/member-of-month/evaluate` - disparar evaluacion manual de un mes/anio; solo si la seccion opera ese mes, si no `409 MOM_SECTION_NOT_OPERATING` (sacdia-backend #734)
  - `GET /api/v1/member-of-month/admin/list` - **supervision multi-seccion para admin/coordinator** (agregado 2026-04-22). Query params: `club_type_id`, `local_field_id`, `club_id`, `section_id`, `year`, `month`, `notified`, `page`, `limit`. Scope: `super-admin` ve todo y puede filtrar por `local_field_id`; todos los demás salvo coordinadores se recortan a su territorio (desde 2026-12-04: `admin` / `assistant-admin` a su ancla, y sin territorio 403 `ADMIN_USER_SCOPE_MISSING`), y `local_field_id` / `club_id` solo estrechan lo que ya ven; `coordinator`/`zone-coordinator`/`general-coordinator` quedan forzados a `club_section_ids` de `coordinator_assignments` (el query `local_field_id` se ignora; sin asignaciones → 403). Roles territoriales de campo, Unión y División siguen forzados a su nivel. Response paginada con user_name, section_name, club_type, club_name, local_field, total_points, notified.
  - `GET /api/v1/member-of-month/admin/coverage` (`mom:supervise`) - cobertura por territorio. Query: `year`, `month`, `scope` (`division:|union:|local_field:|club:` + id), `club_type_id`. Responde `{ period { year, month, evaluated, evaluates_at, evaluated_at, at_year_close }, scope, totals { sections, evaluated, winner, tie, none, unnotified, pending, not_evaluated }, children }`
  - `GET /api/v1/member-of-month/admin/sections` (`mom:supervise`) - filas por sección; añade `view=all|attention`, `page` y `limit`. Cada fila trae `kind` (`winner`, `tie`, `none`, `pending`, `not_evaluated`), `points`, `notified`, `winners[]` y `evaluation { evaluated_at, source, evaluated_by_name }`. `view=attention` ordena `not_evaluated`, `none`, sin notificar
  - `GET /api/v1/member-of-month/admin/sections/:sectionId/history?limit=` (`mom:supervise`, recurso `club_section` con `coordinatorSections`) - historial de la sección, por defecto 12 meses y máximo 36, del mes actual hacia atrás hasta el mes de creación de la sección; omite los meses en que la sección no operó y no tuvo ganadores
- **Permisos y reglas** (migrados a dominio propio 2026-04-22):
  - lectura por seccion requiere `mom:read`
  - supervision multi-seccion (endpoint admin/list) requiere `mom:supervise`
  - evaluacion manual requiere `mom:evaluate`, throttle de `5` requests por minuto y validacion adicional de director o subdirector (`deputy-director`) activo en la seccion (sacdia-backend #738); registra la fila con `source = 'manual'` y solo corre en secciones que operan el mes (`409 MOM_SECTION_NOT_OPERATING`, sacdia-backend #734)
  - la evaluacion es idempotente: borra e inserta de nuevo el periodo antes de persistir ganadores; si la reevaluacion no encuentra scores, tambien borra ganadores previos del periodo
  - la agregacion suma solo `weekly_record_scores.points`; columnas legacy como `attendance` y `punctuality` no participan en el total
  - si coexisten registros legacy `unit_id = null` y registros nuevos con unidad para el mismo usuario/semana/anio, se prefiere el registro con `unit_id` para evitar doble conteo
  - el historial pagina por periodos distintos `(year, month)` y limita `limit` a `100`
- **Cron operativo**:
  - corre los días `1` a `3` de cada mes a las `00:05` en la zona eclesiástica (`5 0 1-3 * *`, `America/Mexico_City`); retomable: cada día evalúa solo lo que aún no tiene evaluación
  - evalúa el mes anterior, calculado en esa zona (`previousMonthInTimeZone`), para las secciones que operaron ese mes y no tienen fila en `member_of_month_evaluations` (`findSectionsToEvaluate`), en lotes de `10`
  - **no hace nada** si el mes anterior es el mes de cierre de un año (`findYearClosingInMonth`): ese mes lo evalúa el paso 1 del cierre de año el día E+1 (ver [cierre-anual.md](cierre-anual.md))
  - corta la corrida si supera `5` minutos y deja log de timeout
  - «el mes actual» de las lecturas también usa la zona eclesiástica, no UTC
- **Universo de secciones** (`operating-sections.ts`): la sección debe operar el mes (inscripción del año `active` o `closed`, o informe mensual de ese mes) y tener club principal activo (`main_club_id`). Es el mismo universo que usan los informes mensual, trimestral y anual y el cumplimiento.
- **Evaluaciones registradas** (`member_of_month_evaluations`): cada evaluación, con o sin ganadores, deja una fila única por `(club_section_id, year, month)` en la misma transacción (`runEvaluation(sectionId, month, year, { source, evaluatedBy })`, `source` = `auto`, `manual` o `year_end`). Así «sin ganador» se distingue de «no se evaluó».
- **Clasificación de una fila** (`kind`): más de un ganador = `tie`; uno = `winner`; sin ganadores pero con fila = `none` («Sin puntos»); sin ganadores ni fila y aún no vence = `pending`; sin ganadores ni fila y ya venció = `not_evaluated` («Sin evaluar»). Un ganador cuenta como prueba de evaluación aunque sea anterior a la tabla; no se infiere `none` para meses sin datos. `evaluates_at` es el inicio del mes siguiente en México más 5 minutos; en el mes de cierre, E+1 a las 00:00.
- **Notificaciones**:
  - al ganador: tipo `member_of_month`
  - a directores de la seccion: tipo `member_of_month_director`
  - body al director con 2+ ganadores: resumen (`N miembros destacaron en {seccion} con {puntos} puntos.`) + un nombre por linea. Un solo ganador sigue en una frase.
  - la tabla persiste `notified=true` solo para ganadores notificados exitosamente

### Admin
- **Pantalla `/dashboard/member-of-month`** (`mom:supervise`): tablero por territorio con los conteos de cobertura (ganador, empate, sin puntos, pendiente, sin evaluar, sin notificar), filas por sección y hoja con el historial de la sección. Chips: «Ganador», «Empate», «Sin puntos», «Pendiente» y «Sin evaluar» (este último es provisional, detrás de `SHOW_NOT_EVALUATED` en `delivery-model.ts`). Los coordinadores la ven como «Tus secciones».
- El panel no ofrece «Volver a evaluar». Se retiraron los componentes y las claves de i18n de la pantalla anterior (`GET /member-of-month/admin/list` sigue en el backend, pero el panel ya no lo usa).
- **Lectura por sección**: `MemberOfMonthCard` dentro de `ClubSectionsPanel` muestra ganador actual e historial. El diálogo de evaluación manual sigue montándose con `isDirector={false}`: el admin está en modo lectura.

### App Movil
- **Surface verificada en Units**:
  - `UnitsListView` muestra una card destacada cuando existe ganador actual
  - Quien tiene `mom:read` ve en la lista de unidades un acceso al historial, aunque el mes en curso aún no tenga ganador. El detalle de unidad no muestra ese acceso; el historial también se abre desde la notificación al director
  - `MemberOfMonthHistoryView` expone historial con scroll infinito
  - `PushNotificationService` deep-linkea `member_of_month` y `member_of_month_director` al historial de la sección cuando el payload trae `club_id` y `section_id`
- No se verifico consumo movil del endpoint manual de evaluacion

### Base de datos
- `member_of_month` - persistencia de ganadores por seccion/mes/anio con `total_points` y `notified`
- `member_of_month_evaluations` - una fila por `(club_section_id, year, month)` con `evaluated_at`, `source` (`auto`, `manual`, `year_end`), `evaluated_by` (UUID), `winners_count` y `top_points` (migración `20261214121000_member_of_month_evaluations`)
- `weekly_records` y `weekly_record_scores` - fuente del puntaje agregado
- `unit_members`, `units`, `club_sections`, `club_role_assignments` - relaciones usadas para resolver miembros elegibles y directores a notificar

## Requisitos funcionales

1. Debe ser posible consultar el ganador actual por seccion
2. Debe existir historial paginado por mes/anio
3. La evaluacion debe permitir empates cuando varios miembros comparten el maximo puntaje
4. Solo directores de la seccion pueden disparar evaluacion manual
5. La evaluacion automatica mensual debe cubrir todas las secciones que operaron el mes, y el mes de cierre del año lo cubre el cierre de año
6. Ganadores y directores deben recibir notificaciones relacionadas al resultado

## Decisiones de diseno

- **Fuente unica de verdad: weekly scores** - no se guarda un ranking manual paralelo; el resultado se deriva de `weekly_record_scores`
- **Unidad primero, legacy como fallback** - `weekly_records.unit_id` define la unidad real del score; `unit_id = null` solo cubre historico previo a la atribucion por unidad
- **Persistencia idempotente por periodo** - revaluar un mes reemplaza el resultado previo del mismo periodo
- **Sin ganadores stale** - revaluar un periodo sin puntajes deja el periodo sin ganadores persistidos
- **Empate nativo** - la tabla permite multiples filas por periodo y seccion porque la unicidad incluye `user_id`
- **Read model directo para clientes** - la API devuelve `members: null` si el mes actual aun no tiene evaluacion, evitando inventar un ganador vacio

## Gaps y pendientes

- **UI admin de evaluacion no conectada**: el backend soporta evaluacion manual, pero la integracion admin verificada hoy la deja fuera de alcance visible
- **Sin arbitraje de periodos fuera de rango**: el DTO limita anos `2020-2100`, pero no se verifico una politica de negocio mas fina sobre meses cerrados
- **Sin pantalla movil para evaluar**: la app consume lectura e historial, no la mutacion manual

- **Evaluación manual fuera del universo**: el director puede evaluar una sección que no opera ese mes (ver [DECISIONS-PENDING.md](../audit/DECISIONS-PENDING.md)).
- **Puntaje de evidencia**: lee tablas legadas `folders_section_records`; en años nuevos probablemente da 0 (ver DECISIONS-PENDING).

## Prioridad y siguiente accion

- **Prioridad**: Media - feature real en backend, con lectura en admin/app y automatizacion mensual activa
- **Siguiente accion**: decidir si el admin debe exponer explicitamente la evaluacion manual o mantenerse como proceso principalmente automatico
