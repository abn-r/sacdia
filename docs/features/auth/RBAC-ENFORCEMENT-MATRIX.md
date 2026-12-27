# Matriz de Enforcement RBAC

**Status**: ACTIVE
**Fecha**: 2026-03-10 (actualizada 2026-11-05: decisiones de alias amplio en mutaciones, policies por recurso, `@ExactGlobalRoles`, kinds de `bind`, allowlist de tenant a cero y consumo de capabilities por los clientes)
**Ambito**: backend enforced permissions

## Proposito

Esta matriz define como se traduce un permiso en enforcement real de backend y como deben consumirlo `sacdia-admin` y `sacdia-app`.

La regla principal es:

- JWT autentica;
- `PermissionsGuard` autoriza;
- el frontend nunca es barrera de seguridad.

## Tipos de Recurso

| Tipo | Descripcion | Resolucion |
|------|-------------|------------|
| `global` | Recurso administrativo o territorial | Permisos globales + scope territorial |
| `club` | Recurso de club padre | Permiso efectivo + bypass global o contexto club activo |
| `club_section` | Recurso de una seccion concreta | Permiso efectivo + asignacion activa de esa `sectionId` (no basta el club padre) |
| `club_instance` | Recurso de instancia exacta | Permiso efectivo + asignacion activa exacta |
| `active_assignment` | Recurso ligado al contexto operativo activo del actor | Permiso efectivo + asignacion activa exacta |
| `club_assignment` | Recurso de asignacion | Permiso efectivo + relacion con `assignment_id` |
| `user` | Recurso del propio usuario | Permiso global o fallback de ownership |

Autoridad exacta sobre cargos de club (`src/common/authorization/section-role-mutation.policy.ts`), aplicada a asignar, actualizar y revocar cargos, `director-assignment`, `director-succession` y `director-designation`: `super-admin` y `admin` (cualquier sección); `director-lf` y `assistant-lf` del mismo campo local que el club; `director` vigente de la misma sección, salvo sobre sí mismo o sobre el cargo `director`. El rol destino `member` está exento (lo rigen los flujos de membresía). Unión, DIA y `assistant-admin` no mutan cargos. Los nombres de rol se comparan literalmente, sin alias ni herencia. Rechazo: 403 `CLUB_ROLE_MUTATION_FORBIDDEN`.

Nota de implementacion:

- En codigo existen recursos derivados (`activity`, `finance`, `inventory_item`, `inventory_instance`) que resuelven finalmente a validacion de `club_instance`.
- Desde la fase 4 (backend PR #613, 2026-11-04) `PermissionsGuard` no resuelve el scope por sí mismo: despacha cada `type` a una policy de `src/common/authorization/policies/` (`ResourcePolicy.resolve(ctx)`); el registry es un tipo mapeado sobre `AuthorizationResourceType`, así que un tipo sin policy no compila. Policies: `global`, `user`, `active_assignment`; `club`, `club_section`, `activity`, `activity_series`, `finance`, `inventory_instance`, `inventory_item`, `club_assignment`, `class_counselor_assignment`, `investiture_enrollment`, `monthly_report`, `insurance_member`, `insurance_record`; `camporee`, `union_camporee`, `camporee_event`, `camporee_venue`, `camporee_payment`. Detalle en `docs/features/rbac.md`, «Policies por recurso y `ActorScope`».

### Principal `linked_device` (backend #696)

El teléfono vinculado de un menor de 13 años no es un rol RBAC: es un principal con scopes (`DEVICE_SCOPES`: `self:read`, `honors:write`, `evidence:upload`, `evidence:submit`, `achievements:read`, `certificates:import`, `push:register`, `agenda:read`, `credential:read`; `src/auth/acting-for/auth-principal.ts:172`). El scope se evalúa antes del RBAC y no lo sustituye. Además, `PermissionsGuard` (`src/common/guards/permissions.guard.ts:207-216`) niega con 403 `GUARD_PERMISSION_DENIED` a un `linked_device` en todo recurso con dueño (`isOwnerAwareResource`) que no sea el suyo (sin bypass de dueño), aunque el rol de club del menor conceda el permiso. Las rutas de especialidades (`honors:write`) son alcanzables solo sobre el propio menor; la propuesta de instructor (`member:write`) sigue denegada. Las rutas de `/certificate-bulk-imports*` (`certificates:import`) y las de logros `GET /achievements/me|categories` y `GET /achievements` (`achievements:read`) no cambian su guard RBAC; solo se les abrió el scope. Ver [runtime-auth.md](../../canon/auth/runtime-auth.md), «Principales y scopes».

### Tenant binding (`bind`)

Además del `type`, `@AuthorizationResource` puede declarar `bind` para atar la request a un tenant del path. `TenantBindingEnforcer` (`src/common/authorization/tenant-binding.enforcer.ts`) lo verifica antes del scope. `src/common/guards/tenant-binding-allowlist.ts` está vacía desde la fase 5 (backend PR #615, 2026-11-04) y su spec exige que siga vacía: toda ruta con tenant en el path declara `bind`.

| Kind | Qué exige | Estado |
|------|-----------|--------|
| `club` | el club del path está en el alcance del actor | `development` (antes de la fase 5) |
| `club_section` | la sección del path está en el alcance del actor | `development` (antes de la fase 5) |
| `local_field` | el campo local del path está en el territorio del actor | `development` (antes de la fase 5) |
| `union` | la unión del path está en el territorio del actor | `development` (antes de la fase 5) |
| `camporee` | el camporee local del path está en el ámbito del actor; en escritura (`access: 'write'`) solo el campo local dueño y los roles admin, la dirección de unión o división sin rol admin es de solo lectura (403 `CAMPOREE_LOCAL_FIELD_ACCESS_DENIED`; sacdia-backend #719) | `development` (antes de la fase 5) |
| `union_camporee` | solo la unión dueña del camporee de unión | `development` (antes de la fase 5) |
| `club_enrollment_territory` | la inscripción anual del path pertenece al territorio del actor | `development` (antes de la fase 5) |
| `union_camporee_participant` | unión dueña, o campo participante con fila activa en `union_camporee_local_fields`, o club con campo activo | `development` (fase 5, 2026-11-04) |
| `club_section_membership` | jerarquía o cualquier asignación de club operativa del actor en esa sección | `development` (fase 5, 2026-11-04) |
| `union_membership` | jerarquía o cualquier asignación de club operativa del actor en esa unión | `development` (fase 5, 2026-11-04) |
| `local_field_membership` | jerarquía o cualquier asignación de club operativa del actor en ese campo local | `development` (fase 5, 2026-11-04) |

El tenant que llega en body o query sin `bind` queda inventariado en `tenant-body-allowlist.ts` (55 rutas `global` / `user` / `active_assignment`, con ratchet propio; solo inventario).

## Reglas de Evaluacion

1. Para recursos globales, solo cuentan grants globales y `direct_permissions`.
2. Para recursos de club, puede entrar:
   - un permiso global suficiente dentro del territorio (incluye grant directo);
   - o la asignacion activa exacta del usuario.
3. Los permisos de club salen solo de `active_assignment`.
4. No se unen todas las asignaciones del usuario para una request.
5. JWT-only solo es aceptable con `@SkipPermissions` o `@Public`, y solo en self-service estricto, pickers post-registro o superficies `GlobalRoles` que no hablan el catalogo de permisos. Un handler JWT nuevo sin metadata falla cerrado.

## Matriz Operativa

| Permiso | Accion | Recurso | Enforcement backend | Cliente esperado |
|---------|--------|---------|---------------------|------------------|
| `users:read` | Listar usuarios | `global` | permiso global | Admin |
| `users:read_detail` | Ver detalle de usuario | `global` o `user` | permiso global o ownership segun ruta | Admin y self-service |
| `users:update` | Editar usuario | `global` o `user` | permiso global o guard de ownership | Admin y self-service |
| `club_roles:read` | Roles asignables a un miembro (`GET .../members/:userId/assignable-roles`) | `club` | permiso + seccion perteneciente al club | Admin y App |
| `club_roles:assign` | Asignar/actualizar cargo de club | `club` | permiso + regla de elegibilidad GM (403 `CLUB_ROLE_GUIDE_MAJOR_REQUIRED` / `CLUB_ROLE_MEMBER_REQUIRES_GUIDE_MAJOR_SECTION`) dentro de la transaccion | Admin y App |
| `clubs:read` | Ver club | `club` | permiso global territorial o contexto club | Admin y App |
| `clubs:create` | Crear club | `global` | permiso global; sin bypass de rol. Seed: admin, super-admin, assistant-admin. No director-lf/assistant-lf | Admin: `/dashboard/clubs/new` e import (`canCreateClubs` / `clubs.create`) |
| `clubs:update` | Editar club | `club` | permiso + ClubRoles director/deputy/secretary/secretary-treasurer o bypass territorial | Admin y App |
| `club_sections:update` | Editar seccion | `club` | permiso + ClubRoles director/deputy/secretary/secretary-treasurer o bypass territorial | Admin y App |
| `clubs:delete` | Desactivar (`DELETE`) y reactivar (`POST /clubs/:clubId/reactivate`) club | `club` | permiso global territorial: solo `super-admin`, `director-lf` y `assistant-lf` (el Campo local en su territorio); ningún rol de club lo tiene (2026-12-04) | Admin |
| `club_instances:read` | Ver instancias | `club` | permiso global territorial o contexto club | Admin y App |
| `club_instances:create` | Crear instancia | `club` | permiso global territorial o active assignment compatible | Admin |
| `club_instances:update` | Editar instancia | `club_instance` | permiso efectivo + asignacion activa exacta o bypass global | Admin y App |
| `club_roles:read` | Ver miembros y asignaciones | `club` | permiso global territorial o contexto club. Consejeros de clase (`GET .../sections/:sectionId/class-counselor-assignments`, sacdia-backend #748): también coordinadores (`coordinatorSections`: su alcance cubre la sección) y pastores (`pastorDistrict`: club de un distrito que atienden, sin `users.email`); solo lectura | Admin y App |
| `club_members:approve` | Listar no inscritos del año vigente (`GET /club-sections/:sectionId/annual-continuations`) | `club_section` | permiso + `@AuthorizationResource` club_section (idParam: sectionId) | Admin |
| `club_members:approve` | Inscribir no inscritos (`POST /club-sections/:sectionId/annual-continuations`) | `club_section` | permiso + `@AuthorizationResource` club_section (idParam: sectionId). Owner del perfil **no** autoriza. | Admin |
| `registration:complete` | Autoinscripción anual (`POST /users/:userId/membership/annual-enroll`) | `user` | Guard: permiso + owner bypass. Servicio: **403** `ANNUAL_ENROLL_REQUIRES_DIRECTIVE` (D01). Sin efectos. | App |
| `club_roles:assign` | Crear asignacion (`POST /clubs/:clubId/sections/:sectionId/roles`) | `club` | permiso + `@AuthorizationResource` club (`clubIdParam`) + `SectionRoleMutationPolicy` (autoridad exacta, abajo) + reglas complementarias en `ClubsService.assignRole`; `club_section_id` del body debe coincidir con `sectionId`; evento crítico `CLUB_ROLE_ASSIGNED` en la misma transacción | Admin y App |
| `club_roles:assign` | Preelegir / reemplazar / cancelar director N+1 (`POST`/`PATCH`/`DELETE /clubs/:clubId/sections/:sectionId/director-designation`) | `club` | permiso + `@AuthorizationResource` club + `SectionRoleMutationPolicy` (`super-admin`, `admin`, `director-lf`/`assistant-lf` del mismo campo local; 403 `CLUB_ROLE_MUTATION_FORBIDDEN`) + rol global `super-admin`/`admin`/`director-lf`/`assistant-lf` en el POST; sección ∈ club de la URL; solo año siguiente, ventana 1 oct–31 dic por fecha de negocio del campo | Admin |
| `club_roles:assign` | Leer programación de director (`GET /clubs/:clubId/sections/:sectionId/director-designation`) | `club` | mismos actores que POST (el permiso solo no basta; GET también pasa por `SectionRoleMutationPolicy` con el cargo `director`, por lo que un director de sección es rechazado) | Admin |
| `club_roles:assign` | Actualizar asignacion (`PATCH /club-roles/:assignmentId`) | `club_assignment` | permiso efectivo + active assignment o bypass global + `SectionRoleMutationPolicy` sobre el rol actual y el nuevo; evento crítico `CLUB_ROLE_UPDATED` | Admin y App |
| `club_roles:revoke` | Revocar asignacion (`DELETE /club-roles/:assignmentId`) | `club_assignment` | permiso efectivo + active assignment o bypass global + `SectionRoleMutationPolicy`; evento crítico `CLUB_ROLE_REVOKED` | Admin |
| `activities:read` | Ver actividades | `club` | permiso global territorial o contexto club. En `development` (sacdia-backend #724): también coordinadores (`coordinatorSections`: su alcance cubre una sección participante, dueña o instancia activa) y pastores (`pastorDistrict`: club de un distrito que atienden) en la lista, el detalle, `GET .../attendance`, `GET .../rsvp` y `GET /activity-series/:id`; solo lectura | Admin y App |
| `activities:create` | Crear actividad | `club` | permiso + ClubRoles director/deputy/secretary/secretary-treasurer/counselor o bypass territorial. En `development` (sacdia-backend #724): unión y división (`director-union`, `assistant-union`, `director-dia`, `assistant-dia`) ya no lo tienen (semilla y migración `20261210130000_revoke_union_division_activity_writes`, aplicada en Neon development, staging y producción el 2026-12-11) | Admin y App |
| `activities:update` | Editar actividad | `club_instance` | permiso efectivo + instancia exacta o bypass global. En `development` (sacdia-backend #724): unión y división lo pierden; además, `POST /activities/:id/attendance` y `GET .../attendance-roster` (`attendance:manage`) declaran `territoryAlsoRequires: ['activities:update']`: por territorio exigen también este permiso (403 `ACTIVITY_TERRITORY_READ_ONLY`); el personal con asignación activa en la sección no lo necesita | Admin y App |
| `activities:delete` | Eliminar actividad | `club_instance` | permiso efectivo + instancia exacta o bypass global. En `development` (sacdia-backend #724): unión y división lo pierden; `admin` lo conserva (bloque «Admin deletes held by territorial roles»); `assistant-admin` no lo tiene. Pendiente de decisión: `PATCH /activities/:id { active }` desactiva con solo `activities:update` | Admin |
| `attendance:read` | Ver asistencia | `club_instance` | permiso efectivo + instancia exacta o bypass global | Admin y App |
| `attendance:manage` | Pasar asistencia | `club_instance` | permiso efectivo + instancia exacta o bypass global | Admin y App |
| `qr:issue_self` | Ver credencial QR propia | `global` | permiso global dedicado de self-service | Admin y App |
| `qr:validate` | Validar QR de un miembro | `active_assignment` | permiso efectivo + asignacion activa exacta o bypass global | Admin y App |
| `finances:read` | Ver finanzas | `club` | permiso global territorial o contexto club | Admin y App |
| `finances:create` | Crear movimiento | `club` | permiso + ClubRoles director/deputy/treasurer/secretary-treasurer o bypass territorial | Admin y App |
| `finances:update` | Editar movimiento | `club_instance` | permiso efectivo + instancia exacta o bypass global | Admin y App |
| `finances:delete` | Eliminar movimiento | `club_instance` | permiso efectivo + instancia exacta o bypass global. En `development` (sacdia-backend #723, sacdia-app #329, sacdia-admin sacdia-app #342) (migración `20261210121000_finance_delete_and_order_readers`, bloque final del seed): `assistant-admin` recibe el permiso (`admin` ya lo tenía por «Admin deletes held by territorial roles»); en mes cerrado `FinancePeriodService` sigue exigiendo admin, assistant-admin o super-admin y nota de 5 a 500 caracteres | Admin |
| `inventory:read` | Ver inventario | `club` | permiso global territorial o contexto club. En `development` (sacdia-backend #728): además `GET /inventory/summary` (recurso `global`, `bind: local_field` opcional) y `GET /inventory/clubs/:clubId/overview` (recurso `club`), que responden 403 `INVENTORY_TERRITORY_REQUIRED` a un cargo de club | Admin y App |
| `inventory:create` | Crear item | `club_instance` | permiso efectivo + asignacion activa exacta o bypass global. En `development` (sacdia-backend #728): `territoryAlsoRequires: ['inventory:create']`; la rama de territorio exige el permiso global y los seis roles territoriales ya no lo tienen (migración `20261211130000_materials_inventory_supervision_grants`), así que reciben 403 `INVENTORY_TERRITORY_READ_ONLY` | Admin y App |
| `inventory:update` | Editar item (`PATCH /inventory/inventory/:id`, `POST …/:id/evidences`) | `club_instance` | permiso efectivo + asignacion activa exacta o bypass global. En `development` (sacdia-backend #728): `territoryAlsoRequires: ['inventory:update']`, mismo 403 `INVENTORY_TERRITORY_READ_ONLY` para un rol territorial | Admin y App |
| `inventory:delete` | Eliminar item | `club_instance` | permiso efectivo + asignacion activa exacta o bypass global. En `development` (sacdia-backend #728): `territoryAlsoRequires: ['inventory:delete']`; `admin` lo conserva por un `INSERT` explícito del seed (antes le llegaba solo por el bloque «Admin deletes held by territorial roles»), `assistant-admin` no lo tiene | Admin |
| `notifications:send` | Enviar notificacion directa | `global` | permiso global explicito. En `development` (sacdia-backend #739): `POST /admin/notifications/sends/user`, `GET /admin/notifications/people`; la persona debe estar activa y en el territorio de quien envía (403 `NOTIF_TARGET_OUT_OF_SCOPE`, 422 `NOTIF_RECIPIENT_INACTIVE`) | Admin |
| `notifications:broadcast` | Enviar notificacion masiva | `global` | permiso global explicito. En `development` (sacdia-backend #739): `POST /admin/notifications/sends/territory` y `/sends/all`, `GET /admin/notifications/audience` y `/destinations`; «Todos» se corta al territorio del emisor (`super-admin` = sistema; sin ancla 403 `ADMIN_USER_SCOPE_MISSING`) | Admin |
| `notifications:read_history` | Historial, resumen, hoja, destinatarios y grupos automáticos del panel (`GET /admin/notifications/sends*`, `/auto/:day/:source`, `/stats`) | `global` | permiso global explicito + `@GlobalRoles('admin', 'super-admin')` (`assistant-admin` por alias). En `development` (sacdia-backend #739) deja de ser una clave concedida sin uso: toda lectura la exige y el contenido se limita al territorio de quien mira | Admin |
| `notifications:club` | Enviar notificacion a club (`POST /notifications/club/:instanceType/:instanceId`) | `active_assignment` | permiso efectivo + asignacion activa exacta. Desde la fase 5 (2026-11-04) `bind: club_section` sobre `:instanceId` | Admin |
| `resources:create` / `resources:update` / `resources:delete` | Crear, editar, eliminar y restaurar recursos (`POST /resources*`, `PATCH`/`DELETE /resources/:id`, `POST /resources/:id/restore`, `GET /resources/trash` con `delete`) | `global` | permiso + regla del ancla en servicio (`src/resources/resource-access.ts`): el alcance del recurso debe coincidir con el ancla de quien llama; `super-admin` en cualquier nivel; `assistant-admin` sin `delete`; coordinadores solo leen. En `development` (sacdia-backend #739) | Admin |
| `resource_categories:read` | Listar y ver categorías de recursos | `global` | permiso global; también los seis roles territoriales y coordinadores | Admin y App |
| `resource_categories:create` / `resource_categories:update` | Crear, editar y desactivar categorías de recursos | `global` | permiso global. En `development` (sacdia-backend #739, migración `20261215121000_resource_categories_system_only`): solo `super-admin`, `admin` y `assistant-admin`; los seis roles territoriales los pierden (lista global, decisión S3) | Admin |
| `resource_categories:delete` | Eliminar categoría de recursos (borrado definitivo; 400 `RESOURCE_CATEGORY_IN_USE` con recursos activos) | `global` | permiso global. Solo `super-admin` y `admin` (el seed da `admin` un `INSERT` explícito; antes le llegaba por el bloque de deletes territoriales); `assistant-admin` nunca | Admin |
| `permissions:read` | Ver el catálogo de permisos (`GET /admin/rbac/permissions[/:id]`, solo consulta desde sacdia-backend #756: se retiraron `POST`/`PATCH`/`DELETE`) | `global` | permiso global | Admin |
| `permissions:read` | Listar todos los permisos sueltos (`GET /admin/rbac/user-permissions`; sacdia-backend #756) | `global` | permiso + `@GlobalRoles('super-admin')` | Admin: pestaña «Permisos sueltos» de `/dashboard/configuration/roles`, con `rbac.manage` |
| `permissions:assign` | Cambiar permisos de un rol (`POST`/`PUT`/`DELETE /admin/rbac/roles/:id/permissions[/:permissionId]`) y permisos sueltos de una persona | `global` | permiso + `@GlobalRoles('super-admin')`. Sobre el rol `super-admin` los tres de rol responden 403 `RBAC_ROLE_PROTECTED` antes de escribir; `PUT` es atómico (404 `RBAC_PERMISSIONS_NOT_FOUND` sin cambios). `super-admin` recibe todo permiso activo por la migración `20261218100000_super_admin_all_permissions` y el trigger `trg_permissions_grant_super_admin_insert`/`_update` (sacdia-backend #756) | Admin: `rbac.manage` (solo `super-admin`) abre la edición en `/dashboard/configuration/roles`; `admin` y `assistant-admin` ven la pantalla en solo lectura |
| `permissions:assign` | Asignar / revocar rol global (`POST`/`DELETE /admin/rbac/users/:userId/roles[/:roleId]`) | `global` | permiso + `@GlobalRoles('super-admin')` + `GlobalUserRoleWriteService` (`ExactSuperAdminWritePolicy`: fila activa `users_roles` `super-admin` GLOBAL, si no 403 `SUPER_ADMIN_WRITE_REQUIRED`; locks, `Idempotency-Key`, evento crítico `RBAC_GLOBAL_ROLE_ASSIGNED`/`REVOKED`) | Admin |
| `roles:read` | Ver roles globales de un usuario (`GET /admin/rbac/users/:userId/roles`) | `global` | permiso + `@GlobalRoles('admin', 'super-admin')` | Admin |
| `roles:read` | Ver roles, sus personas y su historial (`GET /admin/rbac/roles`, `.../roles/:id`, `.../usage`, `.../holders`, `.../history`; los dos últimos desde sacdia-backend #756) | `global` | permiso global | Admin: pestaña «Roles» de `/dashboard/configuration/roles` (paneles Permisos, Personas y Cambios) |
| `user_honors:create` | Alta de especialidad (`POST /users/:userId/honors`, `/bulk`) | `user` | permiso + ownership (`ownerParam: userId`). Servicio: una fila `APPROVED` o `PENDING_REVIEW` responde 400 `VALIDATION_HONOR_INVALID_STATUS` sin escribir (SEC-1) | App |
| `user_honors:delete` | Abandonar especialidad (`DELETE /users/:userId/honors/:honorId`) | `user` | permiso + ownership. Servicio: `APPROVED` y `PENDING_REVIEW` bloqueadas (SEC-2) | App |
| `user_honors:submit` | Proponer o retirar el instructor de una especialidad aprobada (`POST`/`DELETE /users/:userId/honors/:honorId/instructor-proposal`) | `user` | permiso + ownership en el guard. Servicio: solo el dueño (`req.user.sub === :userId`; si no, 403 `HONOR_INSTRUCTOR_PROPOSAL_FORBIDDEN`: el permiso sobre el usuario no basta). `POST` con throttle de 10 por minuto | App |
| `-` (`@SkipPermissions`, JWT) | Buscar instructores (`GET /instructor-candidates?q=`) | `global` | solo JWT. El alcance lo aplica el servicio: mismo `local_field_id` que quien consulta, activos, aprobados, mayores de edad, sin incluirlo y sin correo. Throttle de 30 por minuto | App |
| `-` (`@SkipPermissions`, JWT) | Catálogo de clases de la carga por certificado y borrado de borrador (`GET catalog/classes`, `DELETE /certificate-bulk-imports/:batchId`) | `user` | solo JWT. Servicio: el borrado exige dueño y lote `DRAFT` (si no, 404 o 409) | App |
| `-` (`@ExactGlobalRoles` + `@SkipPermissions`) | Revisar la carga por certificado (`/admin/certificate-bulk-imports/*`) | `global` | `super-admin`, `admin`, `assistant-admin`, `director-lf`, `assistant-lf`, **sin expansión de alias** (desde la fase 6, backend PR #614; antes `@GlobalRoles`, con el mismo resultado porque `reviewer-scope.ts` ya comparaba de forma exacta). Alcance por Campo Local del lote (`src/common/reviewer-scope`): quien tiene Campo Local solo ve el suyo | Admin |
| `-` (`@ExactGlobalRoles` + `@SkipPermissions`) | Cola de propuestas de instructor (`/admin/honor-instructor-proposals`: listar, `approve`, `reject`) | `global` | mismos cinco roles que la fila anterior, sin expansión de alias. Alcance por el Campo Local **actual del dueño** de la especialidad; fuera de él, 403 `HONOR_INSTRUCTOR_PROPOSAL_FORBIDDEN` | Admin |
| `validation:review` | Cola de evidencias (`GET /evidence-review/pending`, `summary` y `resolved`, detalle, `approve`, `reject` y masivos) y conteos `honors` y `evidence` de `GET /review-queues/counts` | `global` | permiso + `@GlobalRoles(admin, super-admin, coordinator)` con alias; los coordinadores quedan recortados a las secciones de sus asignaciones. En `development` (sacdia-backend #751): `summary` y `resolved` nuevos con el mismo guard; `honors` de `/review-queues/counts` deja de pedir `validation:read` y exige lo mismo que `evidence`; en `resolved` las propuestas de instructor solo salen para revisores de Campo Local | admin: `/dashboard/clubs/validations` (pantalla `validations-investitures`, capability `coordination.hub_view`, sacdia-admin #364); app: cola de evidencias |
| `camporee-orders:*`, `camporee-supplies:*`, `field-payment-orders:*`, `camporees:read` | 39 rutas de camporee: orders, offerings, payment-orders, configuración y planes de supplies, y `GET /camporees/union/:camporeeId` | `global` o `active_assignment` según la ruta (ver `ENDPOINTS-LIVE-REFERENCE.md`) | Fase 5 (backend PR #615, 2026-11-04): las rutas `global` conservan tipo y ganan `bind` (`camporee` o `union_camporee_participant`); las `active_assignment` pasan a tipo `camporee` / `union_camporee` con `idParam: 'camporeeId'`. Cambio de comportamiento: `GET .../order-offerings`, `GET .../supply-catalog`, `GET .../supply-plans`, `GET .../supply-reports/{kitchen,cash}`, `PATCH .../supply-plan/lines` (local y unión) y `GET /camporees/union/:camporeeId` responden 403 `GUARD_CLUB_SCOPE_REQUIRED` fuera del ámbito del camporee (404 `CAMPOREE_NOT_FOUND` / `CAMPOREE_UNION_CAMPOREE_NOT_FOUND` si no existe); los directores de una unión que no organiza pierden el bypass en planes de insumos; los códigos del guard preceden a `CAMPOREE_ORDER_*` / `CAMPOREE_SUPPLIES_*` en casos cross-tenant. `PATCH .../supply-plan/lines` (local y unión) es de tipo `camporee` / `union_camporee`: con `global` la directiva de club recibía 403 (backend #766) | Admin y App |
| `field-payment-orders:read` (+ `bind: club` y `local_field` opcionales) | Cola territorial del panel (`GET /payment-orders/queue`) | `active_assignment` | permiso. En `development` (sacdia-backend #723, sacdia-app #329, sacdia-admin sacdia-app #342): `director-union`, `assistant-union`, `director-dia` y `assistant-dia` reciben `field-payment-orders:read` (migración `20261210121000_finance_delete_and_order_readers`, bloque final del seed), sin `review`; el servicio resuelve el alcance de lectura por el territorio del actor (`ActorScope.territorialTier()`) y el detalle `GET /payment-orders/:orderId` lo acepta para ese lector. Revisar sigue siendo `field-payment-orders:review` + `director-lf`, `assistant-lf`, `admin` o `super-admin` con Campo Local (`REVIEW_ROLES`). `GET /payment-orders` y `GET /payment-orders/review-queue` no cambian de alcance | Admin |
| `insurance:read` (+ `bind: local_field` opcional) | Cobertura anual del territorio y búsqueda de personas (`GET /insurance/coverage`, `GET /insurance/coverage/people`) | `global` | permiso. En `development` (sacdia-backend #727): el servicio resuelve el territorio del actor (acceso global, revisor con Campo Local, o nivel `local_field`, `union` o `division`); pastor, coordinadores y roles de club responden 403 `INSURANCE_COVERAGE_SCOPE_FORBIDDEN`, y sin ancla 403 `ADMIN_USER_SCOPE_MISSING`. `local_field_id` solo recorta. `zone-coordinator` y `general-coordinator` pierden el permiso (migración `20261211120000_remove_coordinator_insurance_read`, aplicada en las ramas `development` y `staging` de Neon el 2026-12-13 y en `production` el 2026-12-14) | Admin |
| `insurance:read` | Resumen anual de un club para la vista territorial (`GET /clubs/:clubId/insurance/overview`) | `club` | permiso + policy de club; además el servicio exige que el Campo Local del club esté activo y dentro del territorio del actor (mismo 403). En `development` (sacdia-backend #727) | Admin |
| `insurance:configure` (+ `bind: local_field` opcional) | Seguro anual del Campo Local (`GET` y `PUT /insurance/annual-config`) | `global` | permiso + `InsuranceConfigScopeResolver` (`director-lf`, `assistant-lf`, `admin` con Campo propio y `super-admin`; solo el super-admin sin Campo propio elige con `?local_field_id=`). Si no resuelve, 403 `INSURANCE_CONFIG_ROLE_FORBIDDEN` o `INSURANCE_CONFIG_LOCAL_FIELD_SCOPE_REQUIRED`. `GET /insurance/coverage` publica el mismo resultado en `viewer.can_configure`. En `development` (sacdia-backend #727, sacdia-admin #346) | Admin |
| `camporee-orders:offering-configure` | Ventana y ofertas del camporee de unión (`PATCH /union-camporees/:camporeeId/orders-settings`, `PUT /union-camporees/:camporeeId/order-offerings`) | `global` | permiso global. Desde la fase 5 (2026-11-04) `bind: union_camporee` (solo la unión dueña) | Admin |
| `coordination:manage` + `@GlobalRoles` | Zonas, asignaciones y backfill de un campo (`GET` y `POST /admin/coordination/local-fields/:localFieldId/{zones,assignments,backfill}`) y, desde Coordinación V2 (sacdia-backend #735), las lecturas `GET .../local-fields/:localFieldId/{coverage,candidates}` (con `bind: local_field`) y `GET /admin/coordination/coverage` | sin cambio de `type` | permiso + rol global (lecturas: admin, campo, unión y división; escrituras `@ExactGlobalRoles`: admin, assistant-admin, super-admin y campo, PR #631 de sacdia-backend, mergeado el 2026-11-05; ver `ENDPOINTS-LIVE-REFERENCE.md`). Desde la fase 5 (2026-11-04) `bind: local_field` sobre `:localFieldId` | Admin |
| `materiales:configure` | Config de materiales de un campo (`PATCH /materials/config/:localFieldId`) | sin cambio de `type` | permiso. Desde la fase 5 (2026-11-04) `bind: local_field` sobre `:localFieldId` | Admin |
| `materiales:read` / `approve` / `validate-receipt` / `deliver` / `manage-inventory` / `configure` + resolver de servicio | Pedidos, comprobantes, catálogo, categorías y cobro de Materiales (`/materials/orders*`, `/materials/receipts*`, `/materials/inventory*`, `/materials/categories*`, `/materials/config*`, `/materials/collection`) | `active_assignment` | permiso + `resolveMaterialsActor` (`src/materials/shared/materials-actor.ts`). En `development` (sacdia-backend #728, sacdia-admin #347): el permiso **no basta**. El servicio toma `ActorScope.territorialTier()` y deriva `operate` (nivel `all` o `local_field`), `supervise` (`union` o `division`, también para `admin` y `assistant-admin` anclados a ellas, que conservan los permisos por comodín) o `club` (`open`). Escribir como `supervise`: 403 `MATERIALS_SUPERVISE_ONLY`; pedido o producto de otro campo o fuera del alcance: 404; lectura exclusiva del panel desde un cargo de club: 403 `MATERIALS_PANEL_SCOPE_REQUIRED`; sin ancla: 403 `ADMIN_USER_SCOPE_MISSING`. El seed y la migración `20261211130000_materials_inventory_supervision_grants` dejan a unión y división solo con `materiales:read`. `GET /materials/inventory` y `GET /materials/categories` pasan de `manage-inventory` a `materiales:read` | Admin y App |
| `materiales:read` (+ `bind: local_field` opcional) | Contadores de colas (`GET /materials/orders/counts`) y «Cobro y entrega» (`GET /materials/collection`) | `active_assignment` | permiso. En `development` (sacdia-backend #728): la query `local_field_id` es opcional y lleva `bind: local_field`, así que un campo fuera del territorio lo rechaza el guard antes del servicio (`tenant-body-allowlist.ts` solo puede encogerse, así que las rutas nuevas declaran el `bind`) | Admin |
| `user_certifications:read` (+ `bind: local_field` opcional) | Seguimiento de inscritos de una certificación (`GET /certifications/certifications/:id/enrollments` y `.../enrollments/requirement-stats`) | `global` | permiso + filtro territorial en `CertificationEnrollmentsService` (`ActorScope.territorialTier()` y `MemberTerritoryScopeService`, mismo alcance que el guard `user`): campo local, unión o división ven la suya; `admin` y `assistant-admin` su ancla; `super-admin` todo; sin ancla, lista vacía (`scope.type = NONE`). `local_field_id` fuera del alcance: 403 `GUARD_PERMISSION_DENIED`. En `development` (sacdia-backend #737, sacdia-admin #352); antes `certifications:configure` | Admin |
| `user_certifications:manage` | Retirar a una persona desde el panel (`POST /certifications/users/:userId/certifications/:certificationId/withdraw`) | `user` | permiso + territorio por el guard `user`. Servicio: solo desde `ENROLLED`, `IN_PROGRESS`, `READY_FOR_CLOSEOUT` o `CHANGES_REQUESTED` (si no, 409 `CERT_ENROLLMENT_NOT_ABANDONABLE`); motivo de 3 a 500 caracteres. En `development` (sacdia-backend #737): la migración `20261215100000_certifications_manage_read_only_roles` y el seed quitan `user_certifications:manage` a `director-union`, `assistant-union`, `director-dia`, `assistant-dia` y `assistant-admin`; la conservan `director-lf`, `assistant-lf`, `admin` y `super-admin` (y el participante sobre sí mismo) | Admin |
| `rankings:*` / `section_rankings:*` (any) | Progreso anual de una sección (`GET /club-sections/:sectionId/annual-ranking-progress`) y miembros de un ranking de sección (`GET /section-rankings/:sectionId/members`) | sin cambio de `type` | permiso (any, ver `ENDPOINTS-LIVE-REFERENCE.md`). Desde la fase 5 (2026-11-04) `bind: club_section_membership` sobre `:sectionId`. En `development` (sacdia-backend #725): en el progreso anual de una sección, `assertCanReadSection` suma una rama para actores de unión y de división con `rankings:read` en un **rol global** (no basta un permiso de club), que leen las secciones de su territorio con la misma comprobación jerárquica de la rama de admin (`actorCanAccessHierarchyScope`); fuera de su territorio, o sin ese permiso global, el 403 sigue igual. El guard no cambia: `club_section_membership` ya deja pasar a unión y división para clubes de su territorio | Admin y App |
| `rankings:read` (+ `bind: local_field`) | Resumen territorial del progreso anual (`GET /annual-rankings/territory-summary`) | sin cambio de `type` | permiso. En `development` (sacdia-backend #725): gana `bind: local_field` sobre la query `local_field_id` (opcional), junto al `union` que ya tenía; no hay bind de división, así que no existe `division_id`. `scope=all` lo exige el servicio: solo `super-admin` (el resto, 403 `GUARD_PERMISSION_DENIED`) | Admin |
| `section_rankings:*` (any) (+ `bind: local_field` y `union`) | Progreso por sección (`GET /section-rankings`) | `active_assignment` | permiso (any). En `development` (sacdia-backend #725): gana `bind: local_field` sobre `local_field_id` y `bind: union` sobre `union_id` (ambos opcionales); los filtros nuevos se combinan con Y con el alcance del actor, nunca lo amplían | Admin y App |
| `rankings:recalculate` + `@GlobalRoles` | Recalcular el progreso anual de todos los clubes (`POST /annual-folders/rankings/recalculate`) | sin cambio de `type` | permiso + `@GlobalRoles(admin, super-admin)` (`admin` admite `assistant-admin` por alias). En `development` (sacdia-backend #725): el rol global es nuevo. La semilla de permisos sigue dando `rankings:recalculate` a los roles de campo, unión y división (`prisma/seeds/role-permissions.seed.sql`), pero el rol los frena con 403; no se migraron permisos. No hay capability en el catálogo del backend para esta ruta: el admin replica la compuerta en la capability `recalculate` de la pantalla `annual-folders-rankings` (`permissions: [rankings:recalculate]`, `roles: [admin]`) | Admin |
| `ranking_weights:read` (lista recortada) | Presupuestos anuales (`GET /annual-ranking-configs`) | sin cambio de `type` | permiso. En `development` (sacdia-backend #725): el servicio recorta la lista al territorio del actor con `canAccessHierarchyScope(..., 'historical-read')`, el mismo predicado de las escrituras, y suma la configuración de unión que hereda un campo local; sin nivel territorial, `[]`; territorial sin territorio, 403 `ADMIN_USER_SCOPE_MISSING` | Admin |
| `scoring_categories:read` / `manage` | Categorías de puntuación de unión (`/unions/:unionId/scoring-categories*`) y de campo (`/local-fields/:fieldId/scoring-categories*`) | sin cambio de `type` | permiso. Desde la fase 5 (2026-11-04) `bind: union_membership` sobre `:unionId` y `local_field_membership` sobre `:fieldId`. Decisión de producto conservada: un consejero de club puede crear categorías de puntuación de su unión | Admin |
| `ecclesiastical_years:read` + `@GlobalRoles(ADMIN, SUPER_ADMIN)` | Lectura del cierre de año (`GET /year-end/overview`, `GET /year-end/closures`) | `global` | permiso + rol global; `assistant-admin` entra por el alias. `POST /year-end/:yearId/close` y `GET /year-end/:yearId/preview` se retiraron: el año se cierra solo (cierre automático, sacdia-backend #733, sacdia-admin #349 y sacdia-app #332). Antes pedía `ecclesiastical_years:update` | admin: pantalla `year-end` de solo lectura (`ecclesiastical_years:read` y rol de administración) |
| `reports:read` (`active_assignment`) | Tablero de entrega (`GET /reports/delivery/summary`, `/sections`) | `active_assignment` | permiso; el alcance sale de `resolveReportVisibilityScopeForActor`; fuera de él `REPORTS_SCOPE_FORBIDDEN` | admin: `/dashboard/reports` |
| `reports:read` (`club_section`, `coordinatorSections`) | Ficha de una sección (`GET /monthly-reports/sections/:sectionId/:year/:month`, `GET /reports/periodic/sections/:sectionId`) | `club_section` con `idParam sectionId` | permiso; el coordinador pasa solo con sección en su alcance; el periódico no es para coordinadores (`PERIODIC_REPORTS_FORBIDDEN`) | admin: `/dashboard/reports/sections/...` |
| `reports:read` (`club`, `pastorDistrict`) | Pestaña Informes del club (`GET /reports/delivery/club/:clubId`) | `club` | permiso; un rol de club ve solo sus secciones; el pastor, todas; un coordinador sin otro rol recibe `PERIODIC_REPORTS_FORBIDDEN` | admin: pestaña Informes del club |
| `reports:update` (`club_section`) | Entregar un informe atrasado (`POST /monthly-reports/sections/:sectionId/:year/:month/deliver`) | `club_section` | permiso y solo roles territoriales: un rol de club recibe `GUARD_PERMISSION_DENIED`. Capacidad de pantalla `deliver_late` en `reports-list` (admin) | admin: verbo `deliver_late` de `reports-list` |
| `reports:update` (`active_assignment`) | Generar los informes periódicos que faltan (`POST /reports/periodic/generate-missing`) | `active_assignment` | permiso; máximo 500 secciones por llamada (`REPORTS_GENERATE_TOO_MANY`) | admin: «Generar los que faltan» |
| `mom:evaluate` | Evaluación manual de Miembro del mes (`POST /clubs/:clubId/sections/:sectionId/member-of-month/evaluate`) | `club` | permiso + cargo activo de `director` o `deputy-director` en la sección (`403 MOM_FORBIDDEN`) y sección que opera el mes (`409 MOM_SECTION_NOT_OPERATING`). Solo esos dos roles de club tienen el permiso (sacdia-backend #738) | sin pantalla |
| `mom:supervise` | Cobertura de Miembro del mes (`GET /member-of-month/admin/coverage`, `/sections`, `/sections/:sectionId/history`) | `active_assignment`; el historial `club_section` con `coordinatorSections` | permiso; el coordinador queda en sus secciones | admin: `/dashboard/member-of-month` |
| `annual_folders:evaluate` \| `annual_folders:read` (any) | Cola de revisión de carpetas (`GET /annual-folders/evaluation/queue`) | `global` | permiso en modo `any`; el servicio resuelve el alcance por jerarquía (campo local, unión, división) y un rol territorial sin territorio recibe 403 `ADMIN_USER_SCOPE_MISSING`. En `development` (sacdia-backend #747): `annual_folders:read` es nuevo y solo consulta; lo tienen los roles que evalúan y `director-dia` y `assistant-dia`; los coordinadores no tienen ninguno | admin: `/dashboard/clubs/evidence-folders`; app: supervisión de carpetas (`supervision-folders`, `folders.view`, solo lectura para División) |
| `annual_folders:evaluate` | Validar o rechazar un apartado (`POST /annual-folders/:folderId/sections/:templateSectionId/evaluate`, con `decision` `APPROVED` o `REJECTED`), reabrir (`POST .../reopen`), nota de revisor por evidencia (`PATCH /annual-folders/evidences/:evidenceId/reviewer-note`) y cerrar la carpeta (`POST /annual-folders/:folderId/close`) | `global` | permiso + territorio del campo local de la carpeta. En `development` (sacdia-backend #747): `director-dia` y `assistant-dia` pierden este permiso (migración `20261215160000_annual_folders_read_permission`); `close` responde 409 `ANNUAL_FOLDER_NOT_CLOSABLE` si no se cumple la regla de cierre. Capability `folders.evaluate` = nivel territorial (sin división) + este permiso; la capability `folders.view` (nivel territorial incluida división + `annual_folders:read` o `annual_folders:evaluate`) da la lectura de la supervisión de carpetas en la app (sacdia-app #335) | admin: revisión de carpeta; app: supervisión de carpetas |
| `annual_folders:evaluate` + regla de servicio | Confirmar o rechazar en unión (`POST .../confirm-union`) | `global` | permiso + `director-union`/`assistant-union` sin bypass de super-admin. Capability `folders.confirm_union` | admin: revisión de carpeta; app: supervisión de carpetas |

## Decisiones de producto (alias amplio en mutaciones)

Detectadas al cerrar la fase 6 (`@ExactGlobalRoles`) y decididas el 2026-11-05 (registro en `docs/audit/DECISIONS-PENDING.md`). El alias `admin ↔ assistant-admin` se acepta en todo: toda ruta `@GlobalRoles(admin, super-admin)` admite también `assistant-admin`, y donde se usa `@ExactGlobalRoles` se lista explícitamente. Escribir en la configuración de un campo local es trabajo del campo local: unión y división dejan de escribir y conservan la lectura. **Mergeados el 2026-11-05 (PR #631 de sacdia-backend; PR #291 de sacdia-admin para la pantalla).**

| Ruta | Lectura | Escritura |
| --- | --- | --- |
| `local-fields/:id/investiture-windows/:year` | `GET` exacto: super-admin, admin, assistant-admin, director-lf, assistant-lf, director-union, assistant-union, director-dia, assistant-dia | `PATCH` exacto: super-admin, admin, assistant-admin, director-lf, assistant-lf. Sin cambio de comportamiento: el servicio ya negaba a unión |
| `district-investiture-pastors` | exacta: super-admin, director-lf, assistant-lf, director-union, assistant-union | `POST`, `DELETE` y `GET investiture-pastor-candidates` exactos: director-lf y assistant-lf; `super-admin` salió de los tres guards en Configuración V2 (backend #760; antes pasaba el guard y el servicio lo rechazaba). `can_assign` del listado es true solo para el director o asistente del Campo del distrito. `PATCH investiture-pastor-quota`: solo super-admin. Cambio: unión ya no asigna ni busca candidatos. Capability `investiture.assign_district_pastors` = super-admin y roles de campo local, como la ruta (2026-12-04). El fixture del admin y su prueba de catálogo de pantallas se alinearon con eso (admin #358): la unión ya no figura como asignadora de pastores. Las lecturas de `investiture-requests` no cambian de acceso; `can_authorize` ahora responde por quien mira y por la ventana (backend #746) |
| `admin/coordination` | sin cambio (alias amplio de clase): `GET zones`, `GET assignments`, `GET coverage` (ambas), `GET candidates`, `me/scope`, `me/consent-pending` | las 10 escrituras exactas (las 7 anteriores más `PUT zones/:zoneId/districts`, `POST assignments/:assignmentId/end` y `POST assignments/:assignmentId/replace`, sacdia-backend #735): admin, assistant-admin, super-admin, director-lf, assistant-lf; el servicio exige esos roles antes del chequeo de jerarquía. Cambio: unión y división ya no escriben. Capability `coordination.manage` = admin scope + campo local (por rol, no por nivel territorial; se publica también sin territorio configurado) |

El punto 2 de la decisión de capabilities (`scoring_categories.manage` y consejeros de club de la unión) se decidió el mismo día: se mantiene el sobre-reporte; el servicio sigue siendo la autoridad.

## Cobertura y Limites de Stage 1

- Esta matriz refleja enforcement activo de rutas sensibles priorizadas.
- El catalogo completo de permisos vive en `PERMISSIONS-SYSTEM.md`.
- No todo permiso del catalogo implica que su modulo ya este endurecido al 100% con metadata de recurso en esta etapa.

## Recursos `user` sensibles verificados

| Superficie | Rutas verificadas | Permiso runtime | Enforcement backend | Estado |
|------------|-------------------|-----------------|---------------------|--------|
| Perfil y derivados (fuera de scope) | `GET/PATCH /users/:userId`, `GET /age`, `GET /requires-legal-representative`, `POST/DELETE /profile-picture` | `users:read_detail` o `users:update_profile` | ownership o permiso global; metadata legacy `users:*` | Verificado |
| Salud | `GET/PUT /allergies`, `GET/PUT /diseases`, `GET/PUT /medicines`, `DELETE /allergies/:allergyId`, `DELETE /diseases/:diseaseId`, `DELETE /medicines/:medicineId` | `health:read` / `health:update` OR fallback `users:read_detail` / `users:update_profile` | ownership, permiso global, o lectura club-scoped (`health:read` y `users:read_detail` del club activo + miembro activo de la sección); baseline activo limitado a `allergies` + `diseases` + `medicines` | Verificado |
| Contactos de emergencia | `GET/POST/PATCH/DELETE /emergency-contacts` | `emergency_contacts:read` / `emergency_contacts:update` OR fallback `users:read_detail` / `users:update_profile` | ownership, permiso global, o lectura club-scoped (permiso fino y `users:read_detail` del club activo + miembro activo de la sección) | Verificado |
| Tutorías (familia `guardianship`, antes representante legal; rutas `/legal-representative` retiradas en la Fase 4) | `GET /admin/users/:userId/guardianships/:guardianshipId/consent-evidence` y las acciones `POST /admin/users/:userId/supervised-login/disable` y `.../linked-devices/:deviceId/revoke` | `guardianship:read` / `guardianship:update` OR fallback `users:read_detail` / `users:update_profile` | ownership, permiso global, o lectura club-scoped (permiso fino y `users:read_detail` del club activo + miembro activo de la sección) | Verificado |
| Post-registro (lectura) | `GET /post-registration/status` | `post_registration:read` OR fallback `users:read_detail` | ownership, permiso global, o lectura club-scoped (permiso fino y `users:read_detail` del club activo + miembro activo de la sección) | Verificado runtime |
| Post-registro (completar) | `POST /step-1/complete`, `POST /step-2/complete`, `POST /step-3/complete` | `registration:complete` _(sin fallback)_ | ownership o permiso global dedicado; terceros quedan en modo administrativo minimo | Verificado runtime |

Notas:

- `PermissionsGuard` permite owner fallback antes de resolver permisos explicitos en recursos `user`.
- Para actores no owner, solo cuentan permisos globales; un `active_assignment` con permisos de club no abre acceso a datos `user` de terceros.
- OR transicional vigente en backend: permiso fino de familia o fallback legacy de la familia `users:*` (`users:read_detail` para lectura, `users:update_profile` para escritura). Excepcion: `registration:complete` no tiene fallback legacy.
- Sunset del OR: `USERS_LEGACY_OR_SUNSET_DATE = 2027-03-31` en `sensitive-user-subresource-policy.ts`. Hasta esa fecha el fallback sigue canonico; no se apaga el OR en runtime. Despues, terceros necesitan el permiso fino de familia. El self-service del owner no cambia.
- `registration:complete` es un permiso global dedicado asignado a roles de campo (super_admin, admin, assistant-lf, director-lf y equivalentes union/dia por herencia). El owner siempre puede completar su propio registro sin este permiso.
- Baseline health activo verificado: `allergies` + `diseases` + `medicines`.
- Catálogos admin (Catálogos V2, sacdia-backend #759): cambiar `active` por `PATCH` exige el permiso `*:delete` del recurso (más `super-admin` en tipos de club, ideales de club y años eclesiásticos), resuelto desde el snapshot de autorización que deja `PermissionsGuard` (`catalog-status.policy.ts`; sin snapshot, falla cerrado). `POST /admin/districts` exige `local_fields:create`. Detalle en `docs/features/catalogos.md`.
- `medicines` se limita a catalogo + relacion sensible `user -> medicines`; no existe vinculo runtime `medicine <-> disease` en esta fase.
- Excepcion minima vigente: `post_registration` de terceros mantiene lectura administrativa minima y completion con `registration:complete`, sin feedback sensible detallado.
- Exclusiones fuera de scope del change: perfil base, foto de perfil y derivados de edad/representante legal siguen en metadata legacy `users:*`.

## Validacion Transversal Final (Batch 3)

| Capa | Evidencia verificada | Resultado |
|------|----------------------|-----------|
| Docs auth | `AUTHORIZATION-CANONICAL-CONTRACT.md` y esta matriz usan las mismas familias finas, fallback legacy y exclusiones fuera de scope | Alineado |
| Backend | `PermissionsGuard` mantiene ownership o permiso global para recurso `user`; permisos de club solo alcanzan terceros en lectura de perfil de sección y en `family:read` sensible, junto con `users:read_detail`, sobre miembros activos de la sección activa (ninguno basta solo, nunca `update`) | Alineado |
| Admin | consumo canonico desde `authorization.effective.permissions` y `authorization.grants` | Alineado |
| Mobile | helpers separan `administrative completion` de acceso a datos sensibles y no tratan `users:update` como permiso sensible de lectura | Alineado |

## Endpoints que no deben quedar en JWT-only

Las siguientes categorias no deben confiar solo en autenticacion:

- administracion de usuarios;
- geografia y catalogos sensibles;
- clubes e instancias;
- miembros y asignaciones de rol;
- actividades;
- finanzas;
- inventario;
- notificaciones;
- cualquier mutacion compartida.

## Endpoints que si pueden vivir con ownership

JWT-only o ownership guard dedicado sigue siendo valido solo si:

- el recurso es exclusivamente del usuario autenticado;
- no altera datos compartidos del club;
- no eleva privilegios;
- no actua sobre informacion de terceros.

## Consumo por Cliente

### `sacdia-admin`

- Usa `authorization.effective.permissions` para pagina, accion y visibilidad operativa.
- Desde la fase 7 (admin #290, 2026-11-04/05) las decisiones que dependen de rol o territorio leen `authorization.capabilities` (gates `capabilityAccess`, slot `@modal`, Server Actions con `requireCapability`) y `authorization.territory`; ya no se derivan de listas de roles. `authorization.assignable_global_roles` alimenta los selectores de rol al crear usuarios.
- Puede usar `authorization.grants` para matrices, explicaciones y detalle.

### `sacdia-app`

- Usa `authorization.effective.permissions` para habilitar acciones.
- Desde la fase 7 (app #234, #236 y #238) usa `authorization.capabilities` (`hasCapability`) para lo que el backend ya calcula y el guard de ruta (`routeScreenIds` → `canViewScreen` → `/access-denied`). Un snapshot restaurado sin red queda stale y bloquea mutaciones (403 sintético `AUTHORIZATION_STALE`) hasta releer `/auth/me`. Quedan gates por nombre de rol en la app; ver `docs/features/rbac.md`, «Capabilities y clientes (fase 7)».
- Usa `authorization.effective.scope.club` para el club/instancia actual.
- Usa `authorization.grants.club_assignments` para selector de contexto.

## Referencias Relacionadas

- `docs/features/auth/AUTHORIZATION-CANONICAL-CONTRACT.md`
- `docs/features/auth/PERMISSIONS-SYSTEM.md`
- `docs/history/implementation/IMPLEMENTATION-SESSION-2026-03-07-rbac-hardening-stage-1.md`
