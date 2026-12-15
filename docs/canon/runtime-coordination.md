# Runtime Coordination

## Estado
ACTIVE

## Propósito

Canoniza el modelo de coordinación institucional de SACDIA: zonas creadas por
campo local, coordinador general, coordinadores por zona y asignaciones directas
por sección de club.

Este documento corrige el modelo anterior implícito donde `coordinator` era un
rol global con alcance derivado de `users.local_field_id`. Ese modelo es
insuficiente para la operación real porque SACDIA es multirol y la autoridad de
coordinación termina en secciones concretas de club.

## Jerarquía institucional vigente

La jerarquía de datos existente ya sostiene el recorrido operativo:

```text
local_fields
  -> districts
    -> churches
      -> clubs
        -> club_sections
```

La unidad final de autoridad para coordinación es `club_sections`.

## Conceptos canónicos

### Zona de coordinación

Una zona de coordinación pertenece a un campo local y agrupa distritos.

```text
coordination_zone
  local_field_id
  name
  active
```

Una zona no agrupa clubes directamente. Los clubes entran por la cadena:

```text
zone -> districts -> churches -> clubs -> club_sections
```

Una zona inactiva no posee distritos. Desactivarla apaga sus membresías en la
misma transacción y libera los distritos para otra zona; reactivarla la deja sin
distritos. No se pueden agregar distritos a una zona inactiva (409
`zone_inactive`). El nombre de la zona es único dentro del campo local (409
`zone_name_taken`). La migración `20261214140000_coordination_inactive_zone_frees_districts`
liberó los distritos de las zonas que ya estaban inactivas (en `development`,
sacdia-backend #735).

### Coordinador general

Un campo local puede tener máximo un coordinador general activo.

El coordinador general ve y opera sobre todas las secciones de club del campo
local, sujeto a permisos del dominio.

### Coordinador de zona por sección

Un coordinador de zona se asigna a una zona y a un tipo/sección de club.

Ejemplo:

```text
Usuario A -> Zona 1 -> Aventureros
Usuario B -> Zona 1 -> Conquistadores
```

Si Zona 1 contiene distritos con 16 clubes, el Usuario A gestiona las secciones
de Aventureros de esos clubes, y el Usuario B gestiona las secciones de
Conquistadores de esos mismos clubes.

### Asignación directa por sección

Los campos locales pueden operar sin zonas o tener excepciones finas. En esos
casos, el coordinador se asigna directamente a una `club_section`.

Esto permite combinaciones diversificadas:

```text
Usuario C -> Club 1 / Aventureros
Usuario C -> Club 2 / Guías Mayores
Usuario C -> Club 3 / Conquistadores
```

## Modelo de asignación

El contrato canónico recomendado es una tabla de asignaciones de coordinación
con tres variantes:

```text
coordinator_assignments
  assignment_id
  user_id
  local_field_id
  assignment_type: GENERAL | ZONE | SECTION
  zone_id?
  club_type_id?
  club_section_id?
  active
  start_date
  end_date
  created_by
  created_at
  updated_at
```

Reglas por variante:

| Variante | Campos requeridos | Scope resultante |
|---|---|---|
| `GENERAL` | `local_field_id` | Todas las `club_sections` del campo local |
| `ZONE` | `zone_id`, `club_type_id` | Secciones de ese tipo dentro de los distritos **activos** de la zona (ver «Territorio activo») |
| `SECTION` | `club_section_id` | Solo esa sección concreta |

`local_field_id` se mantiene en la asignación como columna de scope/indexación,
pero el backend debe validar que coincida con el campo local derivado de la zona
o de la sección.

Los roles globales compatibles para habilitar la superficie de coordinación son:

- `coordinator`
- `zone-coordinator`
- `general-coordinator`

El rol habilita acceso; la asignación define el alcance operativo real.

### Ciclo de vida de una asignación

El backend deriva el campo `status` de cada asignación (el día es el día UTC):

| `status` | Cuándo |
|---|---|
| `current` | activa, con `start_date` de hoy o anterior y `end_date` nula o de hoy en adelante |
| `scheduled` | activa y con `start_date` posterior a hoy |
| `ended` | `active = false`, o `end_date` anterior a hoy |

Una asignación no se borra: se termina y queda como historial.

- **Terminar** (`POST .../assignments/:assignmentId/end`): con `end_date` de hoy o
  anterior la cierra en esa fecha; con una fecha futura sigue vigente hasta
  entonces; una programada se cancela. Una ya terminada responde 409
  `assignment_already_ended`.
- **Reemplazar** (`POST .../assignments/:assignmentId/replace`): en una
  transacción termina la anterior con fecha de hoy y crea otra con el mismo
  alcance (tipo, zona, tipo de club, sección) para otra persona.
- **El cupo lo retiene solo una asignación vigente.** Al crear o reactivar, el
  backend apaga antes las filas activas del mismo cupo con `end_date` vencida.
  Si el cupo sigue ocupado: 409 con `reason` `general_slot_taken`,
  `zone_type_slot_taken` o `section_slot_taken`, y `holder_assignment_id` del
  titular.
- **Mismo campo**: la persona asignada debe tener `users.local_field_id` igual al
  campo de la asignación, salvo que quien asigna sea `super-admin` (400
  `user_local_field_mismatch`). Al editar una asignación solo se evalúa si
  cambia `user_id`.

### Cobertura por sección

La lectura de cobertura clasifica cada sección activa de un campo local según las
asignaciones `current`, con la misma regla de territorio activo de más abajo:

| `coverage` | Significado |
|---|---|
| `covered` | la cubre una asignación `ZONE` o `SECTION` vigente |
| `general_only` | no la cubre `ZONE` ni `SECTION`, pero el campo tiene un `GENERAL` vigente |
| `none` | ninguna asignación vigente la cubre |

El cálculo en memoria vive en `assignmentCoversSection()`
(`src/common/authorization/coordinator-section-scope.ts`), gemelo de
`resolveCoordinatorAssignmentSectionIds` y de `coordinatorScopeIncludesSection`
para los lectores que ya cargaron todas las secciones y vínculos zona-distrito
del campo. Quien llama le pasa solo secciones activas y vínculos de zonas
activas; las fechas las filtra con `activeCoordinatorAssignmentWhere`.

La administración de zonas y asignaciones no queda habilitada por esos roles de
coordinador runtime. El panel administrativo y los endpoints
`/api/v1/admin/coordination/*` requieren un rol institucional administrativo
del alcance correspondiente y el permiso efectivo `coordination:manage`.

## Scope efectivo

El backend debe resolver el alcance del usuario coordinador como:

```text
coordinator_scope(user_id) -> club_section_ids[]
```

El scope se calcula como la unión de:

1. secciones del campo local si tiene asignación `GENERAL`;
2. secciones por zona + `club_type_id` si tiene asignaciones `ZONE`;
3. secciones explícitas si tiene asignaciones `SECTION`.

Los consumidores no deben reconstruir este alcance por su cuenta. Los módulos
deben depender de un resolver común de scope.

### Territorio activo

Solo el territorio **activo** concede alcance. Una asignación vigente (activa y
dentro de `start_date`/`end_date`, comparando contra el día UTC) cubre una
sección según su variante:

| Variante | Cubre la sección solo si |
|---|---|
| `GENERAL` | la sección está activa y su club está activo y pertenece al campo local de la asignación. **No mira distritos ni zonas**: es todo el campo local, también los clubes de un distrito desactivado |
| `ZONE` | la zona está **activa**; el **distrito** del club está **activo** (`districts.active`) **y** vinculado de forma activa a la zona (`coordination_zone_districts.active`); el club está activo y es del campo local de la asignación; la sección está activa y es del `club_type_id` de la asignación |
| `SECTION` | la sección está activa y su club está activo |

Un distrito desactivado deja de dar cobertura `ZONE` aunque su vínculo con la
zona siga activo (decisión del 2026-10-21: un distrito desactivado no debe
conceder acceso a nadie, igual que una zona, un club o una sección inactivos).
Reactivar el distrito restablece la cobertura. `GENERAL` no cambia.

La comprobación puntual de una sección (`PermissionsGuard`) y la expansión de
`GET /api/v1/coordination/me/scope` construyen el filtro zona-distrito con la
misma función (`activeZoneDistrictWhere()` en
`src/common/authorization/coordinator-section-scope.ts`), de modo que no pueden
discrepar. Se verifican contra PostgreSQL real con
`coordinator-section-scope.postgres.spec.ts` (ver `docs/api/TESTING-GUIDE.md`).

Los consumidores que derivan de este alcance lo heredan, por ejemplo
`GET /api/v1/coordination/me/consent-pending` (cola de fichas de consentimiento
por verificar, ver `docs/api/ENDPOINTS-LIVE-REFERENCE.md`): una sección de un
distrito inactivo no aparece en ella.

La API pública para clientes autenticados es:

```text
GET /api/v1/coordination/me/scope
```

La respuesta debe incluir `club_section_ids` efectivos y metadatos suficientes
para que la app móvil muestre la superficie coordinador junto con otras
superficies del usuario multirol.

## Multirol e incompatibilidad director/coordinador

SACDIA es multirol: un usuario puede ser director y coordinador al mismo tiempo.
Los clientes deben mostrar todas las funcionalidades correspondientes a sus
roles y permisos efectivos.

Pero existe una incompatibilidad de conflicto de interés:

> Un usuario que es director activo de una `club_section` no puede ser
> coordinador activo de esa misma `club_section`.

Ejemplo:

- puede ser director de Aventureros en Club A;
- puede coordinar Guías Mayores en Club A;
- puede coordinar Aventureros en Club B;
- no puede coordinar Aventureros en Club A mientras sea director activo de esa
  misma sección.

La validación debe ocurrir al crear o activar asignaciones de coordinación y
debe revisar roles activos de club para la misma `club_section`.

## Superficie funcional del coordinador

La superficie coordinador debe centrarse en:

- SLA y métricas operacionales de su alcance;
- evidencias pendientes de clases y especialidades dentro de su alcance;
- investiduras pendientes dentro de su alcance;
- clubes y secciones bajo su gestión.

Las aprobaciones de camporee quedan fuera del alcance del coordinador móvil en
este modelo. Cualquier operación futura de camporee para coordinación requiere
decisión explícita separada.

## Invariantes

- El rol global abre la puerta, pero no define alcance operativo por sí solo.
- La asignación define autoridad real.
- La autoridad final siempre se expresa como `club_section_ids`.
- No se debe usar `union_id` como scope de coordinador.
- No se debe confiar en query params manipulables para ampliar scope.
- No puede existir más de un coordinador general activo por campo local.
- Un distrito inactivo no concede cobertura `ZONE` (ver «Territorio activo»); `GENERAL` cubre todo el campo
  local sin mirar distritos.
- Un distrito activo no debe pertenecer a más de una zona activa del mismo campo
  local.
- Una zona inactiva no tiene distritos activos.
- Solo una asignación vigente retiene un cupo; las vencidas no lo bloquean.
- La app móvil debe respetar multirol: si el usuario es director y coordinador,
  debe ver ambas superficies.

## Relación con documentos existentes

- `runtime-validation.md`: coordinadores revisan, no envían progreso.
- `runtime-sla-dashboard.md`: los coordinadores usan `coordinator_scope(user_id)` /
  `club_section_ids`; roles administrativos conservan vista global o por jerarquía.
- `docs/features/validacion-evidencias.md`: las colas de revisión quedan filtradas
  por `club_section_ids` efectivos para coordinadores.
- `docs/features/validacion-investiduras.md`: los pendientes de investidura quedan
  filtrados por `club_section_ids` efectivos para coordinadores.
