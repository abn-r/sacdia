# Informes trimestrales y anuales por sección

Estado: implementado (2026-12-07) en sacdia-backend #716 y sacdia-admin #335, mergeados en `development`. La migración `20261207120000_periodic_reports_per_section` no está aplicada en ninguna rama de Neon todavía.

## Problema

Hoy `quarterly_reports` y `annual_reports` tienen una fila por club (`@@unique([club_id, year, quarter])` y `@@unique([club_id, ecclesiastical_year_id])`). `PeriodicReportDataService.compute(clubId, period)` suma las tres secciones. Las cifras consolidadas no sirven: cada sección tiene sus propias finanzas, directiva, reuniones y blanco de almas.

Decisión de producto: un informe trimestral y uno anual **por sección**. El PDF no lleva firmas. Mockups: `mockups/panel-redesign/club-detalle/{club.html#reports, informe.html, informe-pdf.html}`.

## Lo que ya está por sección

Casi todas las fuentes ya filtran por `club_section_id`, y `compute` ya recibe un arreglo `sectionIds` (`periodic-report-data.service.ts:81`):

| Dato | Fuente | Por sección |
|---|---|---|
| Miembros, directiva | `club_role_assignments.club_section_id` | Sí |
| Actividades | `activities.club_section_id` | Sí |
| Finanzas | `finances.club_section_id` (nullable) | Sí; las filas sin sección no cuentan |
| Reuniones, blanco, bautizados, textos | `monthly_reports` vía `club_enrollments.club_section_id` | Sí |
| Camporees | `camporee_clubs.club_section_id` | Sí |
| Especialidades, destacados | `users_honors` de los miembros | Sí, por la lista de miembros |

El cálculo no cambia: se pasa `[sectionId]` en vez de las secciones del club. Lo que cambia es la **llave** de las filas y todo lo que la usa.

## Esquema

Ambas tablas reciben `club_section_id` y cambian su llave única. `club_id` se queda como columna derivada (la sección nunca cambia de club) para no tocar los filtros de lista, visibilidad y cumplimiento que ya trabajan por club.

```prisma
model quarterly_reports {
  quarterly_report_id Int    @id @default(autoincrement())
  club_id             Int    // derivado de club_sections.main_club_id
  club_section_id     Int
  year                Int
  quarter             Int
  // ...resto igual
  club         clubs         @relation(...)
  club_section club_sections @relation(fields: [club_section_id], references: [club_section_id], onDelete: NoAction, onUpdate: NoAction)

  @@unique([club_section_id, year, quarter])
  @@index([club_id, year, quarter], map: "idx_quarterly_reports_club_period")
  @@index([year, quarter], map: "idx_quarterly_reports_year_quarter")
  @@index([status], map: "idx_quarterly_reports_status")
}

model annual_reports {
  // igual: club_id derivado + club_section_id
  @@unique([club_section_id, ecclesiastical_year_id])
  @@index([club_id, ecclesiastical_year_id], map: "idx_annual_reports_club_year")
}
```

Por qué `club_section_id` y no `club_enrollment_id` en el anual: el trimestral cruza años eclesiásticos (enero pertenece al año anterior), así que no puede colgar de una inscripción. Se usa la misma llave en las dos tablas para mantener un solo modelo.

`manual_data` y `pdf_url` no se usan en ningún lado (`pdf_url` nunca se escribe). Se dejan como están; quitarlas es otro cambio.

## Migración

SQL escrito a mano e idempotente, como las demás (`prisma/migrations/2026121xxxxxxx_periodic_reports_per_section/migration.sql`). Se aplica manualmente en cada rama de Neon.

El producto no está en producción y no hay manera fiel de repartir un `computed_data` consolidado entre secciones. Por eso se **borran** las filas actuales y se vuelven a generar por sección:

```sql
DELETE FROM quarterly_reports;
DELETE FROM annual_reports;

ALTER TABLE quarterly_reports ADD COLUMN IF NOT EXISTS club_section_id INT NOT NULL
  REFERENCES club_sections(club_section_id);
DROP INDEX IF EXISTS quarterly_reports_club_id_year_quarter_key;
CREATE UNIQUE INDEX IF NOT EXISTS quarterly_reports_club_section_id_year_quarter_key
  ON quarterly_reports (club_section_id, year, quarter);
CREATE INDEX IF NOT EXISTS idx_quarterly_reports_club_period
  ON quarterly_reports (club_id, year, quarter);

-- annual_reports: lo mismo con (club_section_id, ecclesiastical_year_id)
```

Después, un script único (`scripts/regenerate-periodic-reports.ts`) crea y calcula los informes de cada sección para cada periodo que tenga informes mensuales entregados, y congela los que ya pasaron su plazo de gracia. Usa los mismos métodos del servicio (`getOrCreateDraft` + `refreshDraft` + `freezeReport`). Los informes congelados se recalculan con los datos de hoy; como no hay producción, se acepta.

Alternativa descartada: repartir las filas existentes por sección con `computed_data` en NULL y recalcular con `regenerate`. Da el mismo resultado con más pasos.

## Backend

**Cálculo**
- `compute(sectionId, period)` en lugar de `compute(clubId, period)`. Se queda la firma interna con `sectionIds[]` para que la prueba de acuerdo de finanzas siga igual.
- `computed_data` agrega `section: { club_section_id, club_type_id, name }` y `finances.opening_balance` (saldo al cierre menos el neto del periodo). El PDF muestra el saldo inicial.
- `months_applicable`: los meses del periodo que le corresponden a la sección. Los demás se muestran como «No aplica» (Guías Mayores habilitada el 3 sep cubre solo septiembre). Un mes aplica si la sección tiene informe mensual de ese mes o si el mes es igual o posterior al mes de `club_sections.created_at`. Es la misma regla que ya usa la banda mensual del admin (`sacdia-admin/src/lib/clubs/monthly-band.ts:117`), así que las dos pantallas coinciden. No hace falta columna nueva.

**Ciclo de vida**
- `getOrCreateDraft(sectionId, year, quarter)` y su par anual buscan por la llave nueva. Al crear, `club_id` se toma de la sección.
- Los cron recorren **secciones** en vez de clubes. El conjunto de hechos usa `club_section_id:year:quarter`. Una sección tiene informe del periodo si tuvo algún mes que aplica (regla de arriba) y, además, está activa o tiene informes mensuales en el periodo. Así una sección deshabilitada hoy conserva sus informes pasados.
- Congelar, `regenerate` y la gracia de 15 días no cambian.

**Rutas**
- `POST admin/quarterly-reports/generate`: cuerpo `{ club_section_id, year, quarter }` (antes `club_id`). Lo mismo en el anual con `ecclesiastical_year_id`. Se actualiza `tenant-body-allowlist.ts` y el DTO int4.
- `GET admin/quarterly-reports` y el anual: agregan el filtro `clubSectionId` y devuelven `club_section { club_section_id, club_type { name } }` en cada fila.
- `GET clubs/:clubId/quarterly-reports?year=&sectionId=`: devuelve una fila por sección. `assertReportBelongsToClub` sigue funcionando con `club_id`.
- PDF: uno por sección. El nombre del archivo y el título usan el tipo de la sección.

**Visibilidad**
- Los roles territoriales, el pastor de distrito y los administradores ven todas las secciones, como hoy.
- Los coordinadores siguen sin ver informes periódicos.
- Los roles de club ven solo los informes de las secciones donde tienen una asignación vigente (decisión del 2026-12-07). En las rutas `clubs/:clubId/*`, la lista se filtra por esas secciones. El detalle y el PDF de otra sección del mismo club responden 404, igual que un informe fuera del alcance.

**Cumplimiento**
- `reports-compliance.service.ts` compara `${club_section_id}:${year}-${quarter}` y espera un informe por sección activa. El comentario de la clase (líneas 142-148) cambia.

**Pruebas y trinquetes**
- Specs de servicio, cron, PDF, `periodic-report-data`, cumplimiento, acceso y `fake-report-store.testing.ts`.
- `int4-report-dtos.spec.ts`.
- `club-assignment-effectivity.inventory.ts`: rehacer el digest si cambia `periodic-report-people.ts`.
- `finance-aggregation.agreement.spec.ts`: ahora compara por sección.

## Admin

- `src/lib/api/reports.ts`: tipos con `club_section_id` y `club_section`; generar con `club_section_id`.
- Pestaña Informes del club (`reports-tab.tsx`, `report-calendar.ts`): cada trimestre y el anual muestran un solo estado del periodo y una fila por sección que lleva a su informe, como en el mockup.
- Detalle (`periodic-reports/*`, `report-document.tsx`): selector de sección; «Lo que contó la sección»; «Solo movimientos de …» en finanzas; meses «No aplica».
- Listas de `dashboard/reports`: columna de sección y filtro.
- Diálogo de generar: elegir sección.
- La app móvil no consume estas rutas; no cambia.

## Documentación

- `docs/features/informes-trimestrales-anuales.md`
- `docs/database/SCHEMA-REFERENCE.md`
- `docs/api/ENDPOINTS-LIVE-REFERENCE.md`
- `docs/features/cron-automation.md`
- `docs/features/supervision-territorial.md`
- `docs/canon/runtime-sacdia.md`
- `docs/features/rbac.md` (los roles de club ven solo sus secciones)

## Entrega

Un PR por repositorio, en orden: backend (esquema, migración, script, servicios, pruebas), luego admin, luego docs. El cambio del cuerpo de `generate` rompe al admin anterior: se integran seguidos.

## Preguntas abiertas

1. ~~Visibilidad para roles de club.~~ Resuelta: cada rol de club ve solo sus secciones.
2. ~~Desde cuándo existe una sección.~~ Resuelta: misma regla que la banda mensual (informe mensual del mes o mes desde `created_at`). Límite conocido, compartido con la banda: si una sección se deshabilita y se vuelve a habilitar, los meses intermedios cuentan como esperados. `clubs.service.ts` ya registra `SECTION_ENABLED` y `SECTION_DISABLED` en `audit_logs`, pero lo hace sin esperar el resultado (best-effort). No sirve como fuente para un cálculo. Si algún día importa, se agrega un historial de periodos activos para las dos pantallas a la vez.
3. ~~Movimientos sin sección.~~ Resuelta: `SELECT count(*) FROM finances WHERE club_section_id IS NULL` dio 0 (2026-12-07). Las finanzas por sección no pierden movimientos. Queda fuera de este cambio volver la columna `NOT NULL`.
