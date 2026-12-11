# Usuarios de prueba — rama de desarrollo

**Estado**: ACTIVE
**Actualizado**: 2026-12-02
**Fuente**: `sacdia-backend/prisma/seeds/test-users.seed.ts`

Un usuario por rol administrativo para probar flujos RBAC. Solo para la base de desarrollo de Neon: no ejecutar el seed contra `preproduction` ni producción.

## Cómo se crean

```bash
cd sacdia-backend
pnpm exec tsx prisma/seeds/test-users.seed.ts
```

Para sembrar también la cuenta `super-admin-test@sacdia.com` (opt-in, solo rama de desarrollo):

```bash
SEED_SUPER_ADMIN=true pnpm exec tsx prisma/seeds/test-users.seed.ts
```

- Idempotente: se puede volver a ejecutar; refresca el hash de la contraseña y reactiva usuarios y asignaciones.
- Requiere que los roles existan (`prisma/seed.ts`) y que `role-permissions.seed.sql` se haya aplicado; si un rol no existe, el seed falla.
- Todos los usuarios, además de su rol propio, reciben el rol global base `user` en `users_roles` (ver «Rol base `user`»).
- Todos los usuarios quedan con `email_verified`, `approval_status = approved`, acceso a la app y post-registro completo (no pasan por el onboarding).

## Credenciales

Todos comparten la misma contraseña, definida en la constante `PASSWORD` del seed. No se replica en documentación versionada; consúltala en el seed o pídela por el canal privado del equipo. Si se ha compartido fuera del equipo, cámbiala en el seed y vuelve a ejecutarlo.

## Rol base `user`

Una cuenta real recibe el rol global `user` al registrarse (`auth.service`, inicio de sesión social y tutelas). El seed lo replica: `ensureBaseUserRole` hace un `upsert` en `users_roles` con el rol `user` (GLOBAL) para cada usuario sembrado, de forma idempotente.

Por qué importa: las rutas con `@AuthorizationResource({ type: 'global' })` (por ejemplo `GET /resource-categories` y `GET /resources`) solo cuentan permisos GLOBAL en `PermissionsGuard` (`hasRequiredPermissions`, `src/common/authorization/permission-requirements.ts`). Los permisos que llegan por un rol de club no cuentan ahí. Sin el rol base, un usuario sembrado como `director-club@sacdia.com` recibía 403 en rutas donde un usuario real no.

El contexto de autorización se guarda en caché 5 minutos (`auth:context:v9:{userId}`, `AUTH_CONTEXT_TTL_MS = 300_000`). Tras aplicar el rol o volver a ejecutar el seed, el cambio puede tardar hasta 5 minutos en verse, salvo que se invalide la clave de ese usuario.

## Usuarios con rol global

Asignados en `users_roles`. Todos tienen acceso al panel (`access_panel = true`) y pertenecen a la unión `20` (IOMU, Unión Mexicana Interoceánica), salvo `super-admin-test`, que no tiene unión ni campo local.

| Email | Rol | Alcance |
|---|---|---|
| `director-lf@sacdia.com` | `director-lf` | Campo local `4` (ACV, Asociación Centro de Veracruz) |
| `assistant-lf@sacdia.com` | `assistant-lf` | Campo local `4` |
| `director-union@sacdia.com` | `director-union` | Unión `20` |
| `assistant-union@sacdia.com` | `assistant-union` | Unión `20` |
| `admin-test@sacdia.com` | `admin` | Ancla en la unión `20` (solo `super-admin` es global) |
| `assistant-admin-test@sacdia.com` | `assistant-admin` | Ancla en la unión `20`, como `admin-test` |
| `super-admin-test@sacdia.com` | `super-admin` | Global: sin unión ni campo local. Opt-in: solo se siembra con `SEED_SUPER_ADMIN=true` |
| `director-dia@sacdia.com` | `director-dia` | División de la unión `20` |
| `assistant-dia@sacdia.com` | `assistant-dia` | División de la unión `20` |
| `general-coordinator@sacdia.com` | `general-coordinator` | Campo local `4`; el seed le crea una asignación GENERAL sobre el campo local |
| `zone-coordinator@sacdia.com` | `zone-coordinator` | Campo local `4`; el seed le crea la zona "Zona Test" con los distritos que tienen clubes activos y una asignación ZONE de Conquistadores |
| `coordinator@sacdia.com` | `coordinator` | Campo local `4`; sus secciones se asignan en Coordinación |
| `coordinator-unassigned@sacdia.com` | `coordinator` | Campo local `4`; sin secciones, a propósito. No le asignes secciones en Coordinación |
| `pastor@sacdia.com` | `pastor` | Campo local `4`; su distrito se asigna en Pastores por distrito |

Un coordinador sin secciones asignadas no ve datos (el backend responde `ADMIN_USER_SCOPE_MISSING`). Para probar ese caso usa `coordinator-unassigned@sacdia.com` y no le asignes secciones en Coordinación; si lo haces, deja de servir para esa prueba. Un `admin` u otro rol territorial sin unión, campo ni división ve una página de bloqueo en el panel.

## Usuarios con rol de club

Asignados en `club_role_assignments` en el año eclesiástico `year_id = 1`. Solo usan la app (`access_panel = false`); campo local `4` y unión `20`.

| Email | Rol | Sección |
|---|---|---|
| `director-club@sacdia.com` | `director` | Primera sección activa del campo local `4` sin director ese año. El seed la busca al ejecutarse; en la rama de desarrollo hoy es `163` (club Estella, Aventureros). Una asignación de director ya terminada no se reutiliza: el seed crea una nueva en la sección vacante. |
| `secretary-club@sacdia.com` | `secretary` | `club_section_id = 1` (Club 1, Guías Mayores) |
| `treasurer-club@sacdia.com` | `treasurer` | `club_section_id = 1` |
| `counselor@sacdia.com` | `counselor` | `club_section_id = 1` |

`director-club` no va a la sección `1` porque ahí ya está `director@sacdia.com` del seed core. La base admite un solo director activo por sección y año (trigger `enforce_club_role_slot_limits` e índice `uniq_cra_director_status_section_year`, migración `20260908180000_director_year_slots`). Si `director-club` ya tiene una asignación de director ese año, el seed la reutiliza.

Si el cupo de un rol ya está ocupado, el seed no se detiene: avisa con `⚠ … skipped` y sigue con el siguiente usuario. El usuario y su contraseña sí se crean o se refrescan; esa asignación no se crea ni se reactiva. Pasa hoy en la sección `1` con `secretary-club` y `treasurer-club`, porque el seed core ya asignó secretario, tesorero y secretario-tesorero.

## Notas

- Los IDs (`LOCAL_FIELD_ID = 4`, `UNION_ID = 20`, `CLUB_SECTION_ID = 1`, `YEAR_ID = 1`) son constantes del seed y dependen de los datos de la base de desarrollo. La sección de `director-club` es la única que se calcula al ejecutar el seed.
- `super-admin-test@sacdia.com` es opt-in: solo se crea con `SEED_SUPER_ADMIN=true`. Sin la variable, el seed la omite por completo (no crea ni modifica una cuenta existente) y lo avisa en consola. Motivo: la contraseña es compartida y está en el repositorio, así que una cuenta global solo debe existir en la rama de desarrollo.
- El seed no crea usuarios para `deputy-director`, `secretary-treasurer`, `instructor` ni `member`. Para esos roles, usa los datos de `prisma/seeds/core.ts` (`pnpm prisma:seed:core`, solo rama de desarrollo) o crea la asignación a mano.
- Los permisos de cada rol vienen de `prisma/seeds/role-permissions.seed.sql`.
- `assistant-admin` es alias de `admin` en los guards de roles (`global-role-aliases.ts`), pero no en todas las capabilities: `users.manage_in_scope` y `users.update_admin_fields` no se le conceden. `assistant-admin-test@sacdia.com` sirve para comprobar esas diferencias.

Para comprobarlos en la base:

```sql
SELECT email, active, local_field_id, union_id
FROM users
WHERE email LIKE '%@sacdia.com'
ORDER BY email;
```
