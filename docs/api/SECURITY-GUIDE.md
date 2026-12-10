# SACDIA Security Implementation Guide

**Estado**: ACTIVE

**Versión**: 1.0  
**Fecha**: 31 de enero de 2026  
**Actualizado**: 25 de agosto de 2026
**Status**: ✅ Implementado

---

## Autenticación global deny-by-default (`GlobalJwtAuthGuard`)

Desde 2026-08-12 la autenticación JWT es un `APP_GUARD` global
(`GlobalJwtAuthGuard` en `src/app.module.ts`): **todo endpoint requiere JWT
salvo que esté marcado con `@Public()`** (`src/common/decorators/public.decorator.ts`).
Un `@UseGuards(JwtAuthGuard)` olvidado ya no expone un endpoint.

Reglas:

- `@Public()` a nivel de ruta o clase exime **solo** del guard global.
- `JwtAuthGuard` local (route-level) ignora `@Public()` a propósito: dentro de
  un controller `@Public()` + `OptionalJwtAuthGuard` (catálogos, honors,
  classes, certifications), las rutas con `@UseGuards(JwtAuthGuard)` siguen
  exigiendo auth.
- Endpoints públicos canónicos (12): `GET /` (hello), `GET /health`,
  `POST /auth/{register,login,refresh,logout}`,
  `POST /auth/password/reset-request`, `POST /auth/verify-email/confirm`,
  `POST /auth/oauth/{google,apple,callback}`,
  `POST /admin/rbac/bootstrap-admin` (protegido por `x-bootstrap-secret`).
- Cualquier endpoint público nuevo debe declararse con `@Public()` y
  justificarse en esta guía.

## Autorización global fail-closed (`PermissionsGuard`)

Desde 2026-08-20 `PermissionsGuard` también es `APP_GUARD` (después de
`GlobalJwtAuthGuard`). JWT ya no basta: un handler autenticado sin metadata
responde `GUARD_RBAC_MISCONFIGURATION` (500), no un allow silencioso.

Nest `.overrideGuard(PermissionsGuard)` no rebinda este `APP_GUARD`. Los e2e
que ya mockeaban el guard llaman `useE2ePermissionsPassthrough()` (env
`E2E_PASSTHROUGH_PERMISSIONS=true` solo en ese suite). No usar en production
ni en unit tests.

Reglas:

- `@RequirePermissions` + `@AuthorizationResource` (o `@SensitiveUserSubresource`,
  que aplica ambos) es el camino normal.
- `@SkipPermissions` es el opt-out explícito cuando el lock es JWT, ownership
  o `@GlobalRoles` (self-service, picker post-registro, inbox, QR propio,
  dashboards admin que no hablan el catálogo).
- `GET /clubs` usa `@SkipPermissions` para el picker de post-registro, **no**
  para lista mundial de actores territoriales. Con JWT de `director-lf` /
  `assistant-lf`, `director-union` / `assistant-union` o `director-dia` /
  `assistant-dia` (y `admin`/`assistant-admin` con ancla), el listado se
  recorta rol-primero. Un `localFieldId` / `districtId` / `churchId` fuera
  de alcance responde `403 GUARD_PERMISSION_DENIED` (no revela existencia).
  Sin rol territorial, el listado sigue amplio, salvo con `scope=managed`
  (listado de gestión del panel): coordinadores, pastor y roles de club
  reciben solo los clubes que cubren con `clubs:read` (secciones asignadas,
  distritos, su club); sin cobertura, lista vacía. `GET /catalogs/{countries,divisions,unions,local-fields,districts,churches}` recorta al país del actor territorial; los roles de división, que abarcan varios países, se recortan a su división (`resolveActorCatalogRecorte`). Sin JWT o sin ese rol el directorio geográfico sigue completo. Un filtro fuera del recorte responde `403 GUARD_PERMISSION_DENIED`. El resto de `GET /catalogs/*` no se recorta.
- `@Public()` también salta el guard de permisos.
- No promover un lint que prohíba `@SkipPermissions`: es el opt-out documentado.
- Desde 2026-11-04 el guard no resuelve el scope por sí mismo: despacha cada `type` de `@AuthorizationResource` a una policy de `src/common/authorization/policies/` (registry tipado; un tipo sin policy no compila) y el `bind` de tenant a `TenantBindingEnforcer`. `@RequirePermissions` acepta solo `PermissionKey` del catálogo generado. Detalle en `docs/features/rbac.md`, «Motor de políticas».
- `PATCH /clubs/:clubId/sections/:sectionId` usa recurso `club_section`: la
  secretaría de la sección A no actualiza la sección B del mismo club.
- Detalle de club para coordinadores (backend #703): `GET /clubs/:clubId`,
  `/leadership` y `/sections/:sectionId/members` declaran `coordinatorSections`.
  Un coordinador entra solo si sus asignaciones cubren una sección activa del
  club (en miembros, esa sección), y la respuesta se recorta a las secciones
  cubiertas (`sections_scope: "covered"`). `overview`, `history` y las
  escrituras siguen en 403: el coordinador revisa, no administra el club.
- Detalle de club para el pastor: `GET /clubs/:clubId` y `/leadership` declaran
  además `pastorDistrict` (opción por ruta de `ClubPolicy`, solo recursos
  `club`). Cuando el resto de las vías refusa, un pastor pasa en solo lectura
  si el club es de un distrito que atiende (`district_investiture_pastors`
  activas y pastor elegible, `activePastorDistrictIds`); la petición lleva
  `pastorDistrictGrant = true`. Sin distrito servido o con un club de otro
  distrito sigue el 403 original. Nunca va en rutas que escriben ni en las que
  devuelven miembros, salud o contacto.
- Rol de club ligado a su sección: cuando la ruta trae un parámetro de sección
  (`idParam`, por ejemplo `.../sections/:sectionId/members/:userId/assignable-roles`),
  un rol de club entra solo con una asignación activa en ESA sección, no en
  cualquier sección del mismo club (`assertClubAccess`). Los actores
  territoriales conservan el club completo.

---

## Límites de tamaño en uploads (multipart)

Desde 2026-08-12 **todos** los `FileInterceptor` declaran límite de tamaño:

- Default: `DEFAULT_UPLOAD_OPTIONS` (`src/common/constants/upload-limits.constants.ts`),
  `fileSize: 10 MB`. Multer corta el stream a mitad de subida y responde `413`,
  a diferencia de la validación por pipe/DTO que solo corre con el archivo ya
  en memoria.
- Excepciones inline: `resources` (50 MB), `finances` e `inventory` (5 MB),
  `achievements` admin (2 MB).
- Coincide con el límite de body JSON de 10 MB en `main.ts` y el fallback de
  `MulterModule.register()` en `app.module.ts`.
- Todo endpoint de upload nuevo debe pasar `DEFAULT_UPLOAD_OPTIONS` (o un
  límite propio justificado) como segundo argumento de `FileInterceptor`.

---

## RBAC sensible por sub-recurso `user`

El runtime actual endurece sub-recursos sensibles de `user` con `JwtAuthGuard` + `PermissionsGuard` + metadata `@AuthorizationResource({ type: 'user', ownerParam: 'userId' })`.

### Familias incluidas

| Familia | Rutas directas cubiertas | Permisos finos | Fallback transicional |
| --- | --- | --- | --- |
| `health` | `GET/PUT /users/:userId/allergies`, `GET/PUT /users/:userId/diseases`, `GET/PUT /users/:userId/medicines`, `DELETE` item-level | `health:read`, `health:update` | `users:read_detail`, `users:update` |
| `emergency_contacts` | `GET/POST/PATCH/DELETE /users/:userId/emergency-contacts` | `emergency_contacts:read`, `emergency_contacts:update` | `users:read_detail`, `users:update` |
| `legal_representative` | `GET/POST/PATCH/DELETE /users/:userId/legal-representative` | `legal_representative:read`, `legal_representative:update` | `users:read_detail`, `users:update` |
| `post_registration` | `GET /users/:userId/post-registration/status` | `post_registration:read` | `users:read_detail` |
| `post_registration` | `POST /users/:userId/post-registration/step-{1,2,3}/complete` | `registration:complete` | _(sin fallback)_ |
| `post_registration` | `POST /users/:userId/post-registration/membership-request/cancel` | `registration:complete` | _(sin fallback)_ |

Reglas de seguridad:

- el owner del `userId` mantiene self-service aunque no tenga permisos globales explícitos;
- para terceros, cuentan permisos globales (fino o fallback legacy);
- excepción club-scoped de solo lectura: el permiso fino `family:read` en la asignación de club activa habilita la lectura del sub-recurso cuando el `userId` es miembro activo (no `pending`) de la sección activa del actor; sin fallback `users:read_detail` y nunca para `update`;
- fuera de esa excepción, permisos provenientes solo de `authorization.active_assignment` no habilitan acceso transversal a recursos `user`.

### Excepción mínima de terceros en `post_registration`

- `GET /users/:userId/post-registration/status` para terceros queda limitado a estado administrativo mínimo;
- `POST /users/:userId/post-registration/step-{1,2,3}/complete` para terceros queda limitado a completion administrativa mínima;
- `POST /users/:userId/post-registration/membership-request/cancel` para terceros queda limitado a cancelación administrativa mínima;
- respuestas y errores NO deben filtrar razones sensibles detalladas del usuario objetivo.

### Exclusiones fuera de scope

Estas rutas siguen bajo metadata legacy `users:*` y no forman parte del tiering fino de este change:

- `GET/PATCH /users/:userId`;
- `POST/DELETE /users/:userId/profile-picture`;
- `GET /users/:userId/age`;
- `GET /users/:userId/requires-legal-representative`.

### Pruning administrativo

`GET /api/v1/admin/users/:userId` poda bloques sensibles por familia:

- `health`;
- `emergency_contacts`;
- `legal_representative`;
- `post_registration`.

Cada bloque se expone solo si el actor tiene `family:read` o el fallback legacy `users:read_detail`.

### Alta de usuarios dentro del territorio

`POST /admin/users` y la carga masiva (`POST /admin/users/bulk`) pasan por
`AdminUsersService.assertCreateTerritory` (backend #705) antes de crear la
cuenta en Better Auth, después de comprobar el nivel del rol:

- país, Unión y Campo local deben existir y coincidir entre sí (400
  `USER_LOCAL_FIELD_INVALID`, `USER_UNION_INVALID`,
  `USER_LOCAL_FIELD_UNION_MISMATCH` o `USER_UNION_COUNTRY_MISMATCH`);
- el usuario nuevo debe quedar en el territorio que `resolveScope` da al actor,
  el mismo que recorta la lista de usuarios (403
  `ADMIN_USER_TERRITORY_OUT_OF_SCOPE` si no): División → una Unión de su
  División; Unión → su Unión; Campo local → su Campo exacto.

Solo `super-admin` crea en cualquier territorio o sin territorio. Sin esta
regla, un director de Unión podía dar de alta a un director de Campo en otra
Unión y entregarle poder sobre un Campo que no administra. En la carga masiva
las filas rechazadas llevan `error_code` `TERRITORY_OUT_OF_SCOPE` o
`TERRITORY_INVALID`.

### Cuenta de otro usuario (contraseña, MFA, invitación)

`POST /admin/users/:userId/password`, `DELETE /admin/users/:userId/mfa` y
`POST /admin/users/:userId/invitation` pasan por
`AdminUsersService.assertCanManageUserAccount` (backend #704):

- el destino debe estar en el territorio del actor (404 `ADMIN_USER_NOT_FOUND` si no);
- cada rol global activo del destino debe estar en
  `accountManageableRoles(actor)` (403 `GUARD_PERMISSION_DENIED` si no). Son los
  niveles de alta de usuarios; `assistant-admin` cuenta como `admin` y
  `super-admin` gestiona además a `assistant-admin`.

Ningún nivel gestiona su propio rol: un admin no toma la cuenta de otro admin ni
de un super-admin, y nadie restablece la suya por esta vía (para eso está
`POST /auth/update-password`). `GET /admin/users/:userId/mfa/status` aplica
solo el recorte territorial.

Desde sacdia-backend #717: la misma regla de nivel se extiende
a `DELETE /admin/users/:userId/sessions` (y `/sessions/:sessionId`),
`PATCH /admin/users/:userId` y `PATCH /admin/users/:userId/approval`
(`assertActorOutranksTarget` tras el recorte territorial). En las dos últimas,
nadie desactiva ni rechaza su propia cuenta: 403
`ADMIN_USER_CANNOT_DEACTIVATE_SELF`, también para `super-admin`. Sin fila
`credential`, `POST /admin/users/:userId/password` responde 409
`ADMIN_USER_PASSWORD_NOT_SET`. `GET /admin/users/:userId/sessions` sigue con
solo el recorte territorial.

### Territorio ancla de `admin` y `assistant-admin` (2026-12-04)

Solo `super-admin` es nacional. `admin` y `assistant-admin` quedan limitados al
territorio que tienen configurado, su **ancla**: la Unión si la tienen, si no
el Campo local, si no la División (`ActorScope.territorialTier()`, que se
traduce en `resolveActorTerritoryScope`). Sin ninguno de los tres el ancla es
`unconfigured` y el acceso falla cerrado: sin alcance, sin atajo «admin ve todo».
Antes, varios módulos trataban a `admin` como nacional, o como nacional cuando
no tenía Campo local. El país ya no cuenta como autoridad: se quitó el atajo
`canUseLegacyCountryFallback` de las validaciones de camporee.

Qué cambió por módulo (backend), en `development` (PRs sacdia-backend #708, sacdia-admin #328 y sacdia-app #322, mergeados):

| Módulo | Regla actual |
| --- | --- |
| Revisión territorial (`ReviewerScopeService`: credenciales de servicio y los demás revisores que lo usan) y `resolveReviewerAccess` (cargas por certificado, propuestas de instructor) | `super-admin` revisa en todas partes; `admin` / `assistant-admin` revisan los clubes de su ancla y nada sin ancla. En `resolveReviewerAccess`, `admin` / `assistant-admin` sin Campo local ya no ven todo: no alcanzan nada. |
| Cargas masivas por certificado y archivos de importación | Se quitó el atajo de `admin` / `assistant-admin` sin Campo local: solo `super-admin` es global; el resto, su Campo. |
| Certificaciones (cierre y revisión), pedidos de seguro (`insurance-purchases`) y órdenes de pago | `globalAccess` solo para `super-admin` sin Campo local; `admin` actúa en su Campo anclado. |
| Configuración del seguro (`InsuranceConfigScopeResolver`) | `admin` configura el Campo local de su alcance global y nada sin él; solo `super-admin` indica `?local_field_id=`. |
| Seguro (alcance de miembros en `InsuranceService`) | `super-admin` sin filtro; `admin` / `assistant-admin`, usuarios de su ancla (`ADMIN_USER_SCOPE_MISSING` sin ancla; un `local_field_id` fuera del ancla, 403 `GUARD_PERMISSION_DENIED`). |
| Órdenes de pago de Campo (`field_payment_orders.review`) | Revisan `super-admin` (nacional) y, con un Campo local en su alcance global o en su asignación de club activa, los roles de Campo local y `admin`. |
| Coordinación (secciones a supervisar) | `super-admin` sin filtro; `admin` / `assistant-admin`, las secciones de los clubes activos de su ancla (403 `ADMIN_USER_SCOPE_MISSING` sin ancla). |
| Progreso de clases (`ClassProgressScopeService`) | `super-admin` alcanza cualquier club; `admin` / `assistant-admin`, los clubes que `canManageClub` les reconoce. |
| QR de actividades | `super-admin` gestiona toda actividad; `admin` / `assistant-admin` la gestionan si alguno de sus clubes cae en su ancla; si no, cae a las comprobaciones de coordinador y club. |
| Mutación de roles de sección (`SectionRoleMutationPolicy`) | `admin` / `assistant-admin` como el director de su nivel ancla; sin ancla, sin alcance. |
| Plantillas de eventos de camporee | `admin` / `assistant-admin` listan y mutan las plantillas de su ancla (Unión, Campo local o División), no todas. |
| Informes periódicos (`reports.view_periodic`, listados de informes) | `PLATFORM_REPORTS_ROLES` queda en `super-admin`; `admin` / `assistant-admin` pasan a `ADMIN_REPORTS_ROLES` y ven el territorio de su ancla (`ADMIN_USER_SCOPE_MISSING` sin ancla). `assistant-admin` deja de contarse como rol de Campo local en informes. |
| Soporte (alcance de reportes por reportero) | `super-admin` sin filtro; `admin` / `assistant-admin`, los reporteros de su ancla (`ADMIN_USER_SCOPE_MISSING` sin ancla). |
| `GET /notifications/user/:userId` (`OwnerOrAdminGuard`) | El dueño pasa; un rol administrativo pasa solo si el usuario consultado está en su alcance (`isTargetUserInActorScope`): `super-admin` a cualquiera, `admin` / `assistant-admin` a miembros de su ancla. |
| Progreso anual por sección, ranking anual por Campo, rankings de miembros y de secciones | `read_global` solo vale para `super-admin`. `admin` / `assistant-admin` leen al nivel de su ancla (Unión, Campo local o División) y reciben 403 `ADMIN_USER_SCOPE_MISSING` (sin ancla) o `GUARD_PERMISSION_DENIED` (fuera de él). |
| Listado de miembro del mes | Todos filtran por territorio salvo `super-admin` y coordinadores; ver [member-of-month.md](../features/member-of-month.md). |
| Sedes de camporee | Listado y detalle filtrados por la visibilidad del actor; una sede fuera de alcance responde 404. Ver [camporee-venues.md](../features/camporee-venues.md). |

Capabilities alineadas: `reports.view_all` es solo `super-admin` (antes también
`admin`); `field_payment_orders.review` deja de ser nacional para `admin` (exige Campo local); `investiture.assign_district_pastors` suma
`super-admin`, como ya permitía la ruta; `annual_progress.configure_national`
(`super-admin`, `admin`, `assistant-admin`) gobierna tiers y pesos de ranking.

### Configuración del progreso anual: territorio y nivel nacional

- `POST /annual-ranking-configs`, `PATCH /annual-ranking-configs/:id` y
  `DELETE /annual-ranking-configs/:id` (desactivar) siguen pidiendo
  `ranking_weights:write` y además comprueban que la Unión o el Campo local de
  la configuración esté dentro del territorio del actor (`current-write`, la
  misma escalera que acota las listas): una config de Unión la escriben los roles
  de esa Unión o la División por encima; una de Campo local, también los roles
  de ese Campo. Fuera de alcance: 403 `ANNUAL_RANKING_CONFIG_TERRITORY_DENIED`.
- `PATCH /ranking-tiers/:id` y `POST` / `PATCH` / `DELETE /ranking-weights`
  son **nacionales**: un solo juego para todas las Uniones. Llevan
  `@ExactGlobalRoles(admin, assistant-admin)` (`super-admin` siempre pasa el
  guard), además de `ranking_weights:write`. Los roles de Unión y Campo local
  ya no los editan; configuran sus presupuestos con `annual-ranking-configs`.

### Plantillas de carpeta anual: dueño dentro del territorio

Crear, copiar, actualizar y borrar una plantilla, y escribir sus secciones
(`POST` / `PATCH` / `DELETE`), comprueban al dueño de la plantilla (Unión o
Campo local, `owner_union_id` / `owner_local_field_id`) contra el territorio del
actor con `current-write`. Una plantilla de Unión la escriben los roles de esa
Unión (o la División por encima); una de Campo, también los de ese Campo. Al
actualizar se comprueban el dueño actual y el nuevo si cambia; al copiar, el
dueño del borrador nuevo (cualquiera puede ser copiado). Fuera de alcance: 403
`ANNUAL_FOLDER_TEMPLATE_TERRITORY_DENIED`. Un dueño que no existe se rechaza.

### Alcance del pastor sobre usuarios

El alcance del pastor sobre un usuario destino (`isTargetUserInActorScope`) y
el listado `GET /admin/users` son los **clubes de los distritos que atiende**
(`district_investiture_pastors` activas mientras puede autorizar), no su Campo
local de origen: el destino debe tener una asignación activa en un club de esos
distritos. Si no atiende ninguno, el listado responde 403
`ADMIN_USER_SCOPE_MISSING`. Es la misma regla del detalle de club en solo lectura y de las
solicitudes de investidura.

### IDs de tenant que ya no se aceptan del cliente

El listado de miembro del mes, las sedes de camporee y los rankings de
miembros y de secciones dejaron de confiar en `local_field_id` / `club_id` del
query para ampliar alcance: esos filtros solo estrechan lo que el actor ya ve.

---

---

## RBAC de progreso de clases

Los endpoints de progreso/evidencias de clases combinan self-service y delegación:

- si `:userId` coincide con el usuario autenticado, las escrituras owner-aware (`PATCH progress`, `POST submit`, `POST files`, `DELETE files`) pueden pasar el guard sin exigir `classes:submit_progress`;
- si el actor trabaja sobre otro miembro, debe tener `classes:submit_progress` desde su asignación activa o permisos globales efectivos;
- en todos los casos, `ClassProgressAccessService` resuelve el enrollment anual y valida el acceso fino al progreso objetivo.

Esto evita dar `classes:submit_progress` al rol `member` de forma amplia y conserva mínimo privilegio para cargas delegadas.

## RBAC de notificaciones

El módulo `notifications` usa permisos finos y scopes explícitos:

| Superficie | Permiso | Scope efectivo | Roles seed |
| --- | --- | --- | --- |
| `POST /notifications/send` | `notifications:send` | global | `admin`, `super-admin` por wildcard |
| `POST /notifications/broadcast` | `notifications:broadcast` | global | `admin`, `super-admin` por wildcard |
| `POST /notifications/club/:instanceType/:instanceId` | `notifications:club` | `active_assignment` exacto | `secretary`, `secretary-treasurer`, `deputy-director`, `director`; `admin`/`super-admin` por wildcard pero sin bypass del target activo |
| `GET /notifications/targets/club` | `notifications:club` | `active_assignment` exacto | mismos roles de envío por club |
| `GET /notifications/history` | JWT | inbox propia o auditoría admin filtrada por servicio | sin permiso de envío requerido |

El envío por club falla cerrado: además del scope exacto, el backend valida que el `instanceType` de la URL coincida con el tipo real de la sección (`NOTIF_TARGET_TYPE_MISMATCH` en mismatch).

---

## RBAC de reportes institucionales

Los listados administrativos de reportes resuelven el contexto con `AuthorizationContextService` y aplican scope jerárquico en el servidor; los filtros del cliente nunca amplían el alcance real del actor.

| Actor | Alcance efectivo |
| --- | --- |
| `super-admin`, `admin`, `director-dia`, `assistant-dia` | Todos los reportes; pueden filtrar por `division_id`, `union_id`, `local_field_id` |
| `director-union`, `assistant-union` | Solo clubes/campos de su unión; pueden reducir por `local_field_id` |
| `director-lf`, `assistant-lf`, `assistant-admin` | Solo clubes de su campo local |
| `coordinator`, `zone-coordinator`, `general-coordinator` | Solo clubes/secciones de `coordinator_assignments` (`club_section_ids`) |
| Director/secretario con asignación activa de club | Solo reportes de su sección activa |

La regla se centraliza en `src/reports/report-visibility-scope.ts` y se aplica a listados mensuales, trimestrales y anuales.

---

## RBAC del motor de certificaciones configurables

El dominio separa **browse de catálogo**, **progresión del participante**, **configuración editorial** y **revisión institucional**. No reutilizar permisos de `evidence-review` (clases/honores).

### Matriz de permisos

| Permiso | Scope | Uso runtime | Roles seed (GLOBAL) |
| --- | --- | --- | --- |
| `user_certifications:read` | owner `userId` o grant explícito | Listar inscripciones, elegibilidad, progreso y leer requisitos | Liderazgo de club + `assistant-lf` + admin |
| `user_certifications:manage` | owner `userId` o grant explícito | Inscribir, borrador/envío de requisitos, evidencias, cierre y abandono | Subconjunto de liderazgo + `assistant-lf` + admin |
| `certifications:configure` | global | CRUD de definiciones, versiones `DRAFT`, reglas y árbol | `director-lf`, `assistant-lf`, `admin`, `super-admin` |
| `certifications:publish` | global | Publicar o retirar versiones | `director-lf`, `assistant-lf`, `admin`, `super-admin` |
| `certifications:review` | global + alcance institucional | Bandejas y decisiones sobre requisitos y cierre | `director-lf`, `assistant-lf`, `admin`, `assistant-admin` (migración `20261207120000_assistant_admin_certifications`), `super-admin` |
| `certifications:certify` | global + alcance institucional | Marcar inscripción como `CERTIFIED` | `director-lf`, `assistant-lf`, `admin`, `assistant-admin` (migración `20261207120000_assistant_admin_certifications`), `super-admin` |

`certifications:read` (browse de tipos de certificación) permanece distinto de `user_certifications:*`; ver `docs/canon/runtime-user-certifications.md`.

### Ownership de evidencias y URLs firmadas

- **Subida (participante):** `presign` + `confirm` exigen `user_certifications:manage` y `@AuthorizationResource({ type: 'user', ownerParam: 'userId' })`. El servidor genera la clave de objeto en R2 (`StorageBucketAlias.CERTIFICATION_EVIDENCE`); el cliente no elige rutas arbitrarias.
- **Validación:** en `confirm`, el backend hace HEAD al objeto, valida MIME contra allow-list (`image/jpeg`, `image/png`, `image/webp`, `application/pdf`) y tamaño máximo **10 MiB** con tolerancia del 1 %.
- **TTL:** URL de subida **15 min**; URL de descarga para revisión **1 h** (`certification-evidence.constants.ts`).
- **Eliminación:** solo mientras el requisito esté editable (`DRAFT` / `CHANGES_REQUESTED`); soft-delete en DB.
- **Revisión:** el revisor accede a evidencias vía detalle de bandeja; el servicio verifica scope antes de emitir URL firmada de lectura.

### Scope de revisión institucional

`CertificationReviewService` y `CertificationCloseoutService` resuelven el actor desde el JWT + perfil de autorización:

- **Acceso global:** roles `admin` o `super-admin` **sin** `local_field_id` efectivo en scope global.
- **Acceso territorial:** revisor con `local_field_id` debe coincidir con el `local_field_id` del participante.
- **Auto-revisión prohibida:** el participante no puede aprobar/devolver/certificar su propio expediente → `403 CERT_REVIEW_SCOPE_FORBIDDEN`.
- Fuera de scope → `403 CERT_REVIEW_SCOPE_FORBIDDEN` (sin filtrar existencia del registro).

### Mutabilidad de inscripciones (2026-10-12, backend #477)

- **Abandonar:** `DELETE /certifications/users/:userId/certifications/:certificationId` responde `409 CERT_ENROLLMENT_NOT_ABANDONABLE` en `CERTIFIED`, `APPROVED` y `SUBMITTED_FOR_FINAL_REVIEW`. Antes se podía esconder una certificación otorgada o en revisión final. En los demás estados abandonables la inscripción pasa a `WITHDRAWN` con `active=false` y deja evento `WITHDRAWN`. La escritura va condicionada al estado leído (`409 CERT_CONCURRENT_UPDATE` si un revisor la movió en medio).
- **Reinscribir:** `enrollUser` rechaza (`409 CERT_ALREADY_ENROLLED`) cualquier fila histórica, aun inactiva, en esos tres estados; no se puede reinscribir sobre una certificación otorgada. `WITHDRAWN`/`EXPIRED` sí permiten reinscripción.
- **Editar:** crear, editar o enviar requisitos y evidencias exige inscripción en `ENROLLED`, `IN_PROGRESS`, `CHANGES_REQUESTED` o `READY_FOR_CLOSEOUT` (`409 CERT_REQUIREMENT_LOCKED`, `details.entity = 'enrollment'`).
- **Evidencia:** un componente `FILE_EVIDENCE` solo cuenta con una evidencia `CONFIRMED` y activa; una respuesta vacía creada por `presign` ya no basta.
- **Revisión:** aprobar o devolver un requisito exige inscripción activa; sobre una abandonada responde `404 RECORD_NOT_FOUND`. Detalle y descarga siguen leyendo filas históricas dentro de scope.

---

## Especialidades de usuario, instructores y borrador de carga por certificado

Desde 2026-10-12 (backend #471 a #480). Complementa el modelo de [honores](../features/honores.md) y de [carga masiva por certificados](../features/carga-masiva-certificados.md).

### Cierre de SEC-1 y SEC-2: una especialidad `APPROVED` o `PENDING_REVIEW` no se reescribe

- **SEC-1 (#471):** `POST /users/:userId/honors` y `POST /users/:userId/honors/bulk` reescribían los campos de una fila existente aunque estuviera `APPROVED` o `PENDING_REVIEW`. Ahora aplican `assertHonorIsMutable` antes de escribir: `400 VALIDATION_HONOR_INVALID_STATUS`. En `bulk`, un solo ítem bloqueado falla todo el lote sin escrituras parciales.
- **SEC-2 (#472):** `DELETE /users/:userId/honors/:honorId` (abandonar) no tenía el guard, y reiniciar después con `POST .../:honorId` devolvía la especialidad a `IN_PROGRESS` y vaciaba validador, fechas y archivos. Ahora el abandono bloquea `APPROVED` y `PENDING_REVIEW` (mismo 400). `startHonor` sobre una fila inactiva en esos estados **solo restaura `active`**: no reinicia estado, validador, fechas, archivos ni instructor. Otras filas inactivas se reinician y borran `instructor_*` y `completed_at`.
- La única escritura permitida sobre una especialidad aprobada es `users_honors.instructor_*` + `modified_at` al aprobar una propuesta de instructor (abajo).
- La subida de archivos y el `PATCH` ya aplicaban el mismo guard.

### Buscador de instructores acotado por Campo Local, sin correo

`GET /instructor-candidates?q=` (`JwtAuthGuard` + `@SkipPermissions`, `@Throttle` 30 por minuto):

- Devuelve solo usuarios `active`, `approval_status = 'approved'`, **mayores de 18 años** y con el **mismo `local_field_id` que quien consulta**, excluyendo a quien consulta. Quien no tiene Campo Local, o una consulta de menos de 3 caracteres (o con una palabra de menos de 2), recibe `[]`.
- Busca solo por nombre y apellidos; nunca por correo. Máximo 10 resultados con `{ user_id, display_name, photo_url }`: sin correo, teléfono, fecha de nacimiento ni roles. `photo_url` es una URL firmada de 10 minutos.
- La elegibilidad se evalúa otra vez al **guardar** (`InstructorsService.assertEligible`), contra el **dueño** de la especialidad o del lote, no contra quien llama, con la misma función que usa el buscador. Un solo código público (`HONOR_INSTRUCTOR_INVALID`) para usuario inexistente o fuera de alcance, para no revelar si existe. Una cuenta anonimizada pierde `active`, `birthday` y `local_field_id`, así que deja de ser elegible y se muestra como «Usuario eliminado».
- El instructor externo es texto libre (3 a 150 caracteres, sin caracteres de control, espacios normalizados). El nombre libre no se copia a la auditoría: `validation_logs` y los eventos del lote guardan solo el tipo y, si es usuario, su id.
- Los paneles de revisión (carga por certificado, evidencias, cola de propuestas) reciben el bloque `instructor` sin correo ni foto firmada.

### Propuesta de instructor sobre una especialidad aprobada

- Solo el dueño propone o retira (`403 HONOR_INSTRUCTOR_PROPOSAL_FORBIDDEN` para cualquier otro, aunque tenga permiso sobre el usuario): es una declaración personal. `@Throttle` 10 por minuto en el `POST`. Una sola propuesta `PENDING` por especialidad, garantizada por un índice único parcial: dos solicitudes simultáneas dejan una y la otra recibe `409 HONOR_INSTRUCTOR_PROPOSAL_NOT_PENDING`.
- La decide el revisor del Campo Local (`@GlobalRoles('super-admin','admin','assistant-admin','director-lf','assistant-lf')` + `@SkipPermissions`, helper compartido `src/common/reviewer-scope`). `super-admin` y `admin`/`assistant-admin` sin Campo Local ven todo; quien tiene Campo Local ve solo propuestas cuyo **dueño actual** tiene ese `local_field_id`; fuera de él, `403 HONOR_INSTRUCTOR_PROPOSAL_FORBIDDEN`. La tabla no guarda un `local_field_id` propio para que el alcance siga al Campo vigente del miembro.
- Al aprobar se revalida que la especialidad siga activa y `APPROVED` (`409 HONOR_INSTRUCTOR_PROPOSAL_NOT_APPROVED`) y que el instructor siga siendo elegible (`400 HONOR_INSTRUCTOR_INVALID`). La escritura sobre `users_honors` es `updateMany` condicionado a `active` y `APPROVED`, y solo toca `instructor_*` y `modified_at`.
- Auditoría en `validation_logs`: `instructor_proposed`, `instructor_withdrawn`, `instructor_approved`, `instructor_rejected`. Restricciones en base: exactamente un instructor (usuario XOR nombre), revisor y fecha coherentes con el estado, motivo de rechazo no nulo de 3 a 500 caracteres.

### Borrar un borrador de carga por certificado

`DELETE /certificate-bulk-imports/:batchId` (`JwtAuthGuard` + `@SkipPermissions`):

- Solo el dueño y solo un lote en `DRAFT`. Un lote ajeno o inexistente responde `404 CERTIFICATE_IMPORT_BATCH_NOT_FOUND` antes de revelar nada (ni siquiera si tiene un job de OCR vivo).
- `409 CERTIFICATE_IMPORT_OCR_IN_PROGRESS` si hay lectura en cola o en curso (borrar debajo del worker lo haría fallar y gastaría cuota de Vision); `409 CERTIFICATE_IMPORT_BATCH_NOT_DELETABLE` si ya no es `DRAFT` o tiene solicitudes institucionales (son evidencia del trámite). El borrado es un `deleteMany` condicionado por dueño y `DRAFT`: si `submit` gana la carrera, no se borra nada.
- Las filas, archivos y eventos del lote se borran en cascada, así que **no queda traza en base** de quién borró y cuándo; solo en el log estructurado. Los objetos de R2 (staging y sellados) se borran después del commit, con mejor esfuerzo.

### Estado de OCR sin filtrar texto del documento

`ocr_state` se deriva de eventos y del job, sin tabla. `ocr_error_code` solo publica códigos de una lista blanca (`OCR_PUBLIC_ERROR_CODES`); cualquier otro se publica como `CERTIFICATE_IMPORT_OCR_FAILED`. El evento `OCR_FAILED` guarda únicamente ese código: ni mensaje, ni texto OCR, ni URLs.

### Endpoints públicos de catálogo

`/honors*`, `/classes*` (catálogo) y `/catalogs/*` son `@Public()` + `OptionalJwtAuthGuard` desde la autenticación global del 2026-08-12. La referencia live los marcaba `JWT`; se corrigió el 2026-10-13. `GET /certificate-bulk-imports/catalog/classes` **no** es público: exige JWT.

---

## RBAC de órdenes de pago territoriales (field-payment-orders)

El dominio separa **emisión** (directiva de club), **revisión** (liderazgo del Campo Local) y **configuración** (instrucciones de pago del LF).

### Matriz de permisos

| Permiso | Scope | Uso runtime | Roles seed |
| --- | --- | --- | --- |
| `field-payment-orders:read` | secciones activas del actor; LF completo para revisores; Pendiente de merge (sacdia-backend #723, sacdia-app #329, sacdia-admin #342): unión y división leen las órdenes de su territorio por `GET /payment-orders/queue`, sin revisarlas | Listar/leer órdenes, PDF, comprobante, contexto | Directiva de club (CLUB) + liderazgo LF + admin (GLOBAL); Pendiente de merge (sacdia-backend #723, sacdia-app #329, sacdia-admin #342): `director-union`, `assistant-union`, `director-dia`, `assistant-dia` (GLOBAL, migración `20261210121000`) |
| `field-payment-orders:create` | sección activa | Emitir órdenes de seguro/camporee, solicitar reasignaciones | secretary, treasurer, secretary-treasurer, director (CLUB) |
| `field-payment-orders:upload-proof` | sección activa | Subir comprobante de pago | Directiva de club |
| `field-payment-orders:cancel` | sección activa | Cancelar orden ISSUED/PROOF_REJECTED | Directiva de club |
| `field-payment-orders:review` | `local_field_id` del actor (global solo para `super-admin`; `admin` actúa en su Campo local, 2026-12-04) | Bandeja, aprobar/rechazar comprobantes y reasignaciones | `director-lf`, `assistant-lf`, `admin`, `super-admin` |
| `field-payment-orders:configure` | LF propio; admin global puede indicar `local_field_id` | Instrucciones de pago (banco/caja) | `director-lf`, `assistant-lf`, `admin`, `super-admin` |

### Controles clave

- **Maker-checker en approve:** quien subió el comprobante no puede aprobarlo → `403 FIELD_PAYMENT_ORDER_MAKER_CHECKER`. La aprobación re-lee la orden dentro de la transacción con filtro de status para serializar aprobaciones concurrentes (perder la carrera → `409 FIELD_PAYMENT_ORDER_INVALID_TRANSITION`).
- **Ownership de comprobantes:** archivos en R2 con clave generada por el servidor; descarga solo vía URL firmada con TTL 15 min emitida tras verificar scope (sección propia, o revisor del mismo LF). Upload valida MIME allow-list (`application/pdf`, `image/jpeg`, `image/png`), magic bytes y ≤10 MB.
- **Scope territorial:** los revisores solo ven/mutan órdenes de su `local_field_id`; fuera de scope → `403 FIELD_PAYMENT_ORDER_FORBIDDEN` sin filtrar existencia. Aplica igual a órdenes de camporees de unión (v1.1, opción A): el LF emisor cobra y revisa; la emisión valida además que el LF participe en el camporee (`union_camporee_local_fields`).
- **Gating legacy de unión:** `POST /camporees/union/:id/register` se bloquea (`409 FIELD_PAYMENT_ORDER_LEGACY_DISABLED`) cuando el LF del club del miembro tiene el flag activo, cerrando el doble camino orden/register.
- **Idempotencia de emisión:** header de idempotencia por emisor (`idempotency_key` unique) y unique parcial `active_guard` que impide dos órdenes activas del mismo beneficiario para el mismo propósito.
- **Feature flag fail-closed:** con `field_payment_orders_v1` OFF para el LF, la emisión responde `403 FIELD_PAYMENT_ORDER_FLAG_DISABLED`; con flag ON, los flujos legacy (alta directa de seguros, purchases qty, register directo de camporee) responden `403 FIELD_PAYMENT_ORDER_LEGACY_DISABLED`.

---

## RBAC de pedidos de mercancía de camporee (camporee-orders)

Familia propia `camporee-orders:*` (`src/camporee-orders/permissions.ts`; seeds en `prisma/seeds/permissions.seed.sql` y `role-permissions.seed.sql`). No reutiliza `field-payment-orders:*` ni `materiales:*`.

### Matriz de permisos

| Permiso | Scope | Uso runtime | Roles seed |
| --- | --- | --- | --- |
| `camporee-orders:read` | sección activa; territorio para liderazgo | Catálogo visible, órdenes, PDF, proof | Directiva de club (sin consejero) + LF/unión/división + admin |
| `camporee-orders:catalog-manage` | owner territorial exacto | CRUD biblioteca (producto + opciones) | `director-lf`/`assistant-lf`, unión, división, admin (GLOBAL) |
| `camporee-orders:offering-configure` | camporee del territorio organizador | Settings y ofertas | Liderazgo del territorio + admin |
| `camporee-orders:create` | sección activa (`ISSUER_CLUB_ROLES`) | Emitir/cancelar pedido propio | director, deputy-director, secretary, secretary-treasurer, treasurer |
| `camporee-orders:upload-proof` | sección activa | Subir comprobante | Mismos emisores |
| `camporee-orders:review` | `local_field_id` cobrador | Bandeja, approve/reject | `director-lf`, `assistant-lf`, `admin`, `super-admin` |
| `camporee-orders:authorize-without-proof` | mismo LF | Excepción de caja; motivo obligatorio | Mismos revisores LF |
| `camporee-orders:deliver` | mismo LF | `PAID` → `DELIVERED` (LF → sección) | Mismos revisores LF |
| `camporee-orders:distribute` | director activo de la sección emisora | Marcar línea entregada al miembro | Solo `director` de club |

`GET /payment-obligations/pending` exige **cualquiera** de `camporee-orders:read`, `camporee-supplies:read`, `field-payment-orders:read` o `materiales:read`.

### Controles clave

- **Elegibilidad:** cada línea exige `camporee_member_id` activo `registered|approved` del mismo camporee y sección. `user_id` del cliente no es autoridad.
- **Precio en servidor:** el body de emisión solo acepta `lines[]` (`camporee_member_id`, `offering_id`, `option_id?`, `qty` 1–99).
- **Maker-checker:** quien subió el proof no puede aprobarlo → `403 CAMPOREE_ORDER_MAKER_CHECKER`.
- **Proof privado:** clave R2 generada por el servidor (`EVIDENCE_FILES`); descarga con URL firmada TTL 900 s tras scope. Upload: JPEG/PNG/WebP/PDF, magic bytes, ≤10 MB → `CAMPOREE_ORDER_PROOF_INVALID_FILE`.
- **Scope territorial:** fuera de alcance → `403 CAMPOREE_ORDER_FORBIDDEN` sin filtrar existencia. En camporee de unión el LF emisor cobra y revisa; la emisión exige participación activa en `union_camporee_local_fields`.
- **Distribución:** solo el director de la sección emisora y solo si la orden está `DELIVERED` → `CAMPOREE_ORDER_DISTRIBUTION_FORBIDDEN` / `CAMPOREE_ORDER_NOT_DELIVERED_TO_SECTION`. Admin no impersona esta mutación.
- **Idempotencia:** `Idempotency-Key` UUID unique por emisor. No hay unique que impida pedidos suplementarios de la misma sección.
- **Ventana fail-closed:** `orders_enabled=false` → `CAMPOREE_ORDERS_DISABLED`. Fuera de `orders_opens_at`/`orders_deadline` → `CAMPOREE_ORDERS_NOT_OPEN` / `CAMPOREE_ORDERS_CLOSED`.
- **Aislamiento:** ninguna mutación de pedido escribe `field_payment_orders`, `material_orders` ni `camporee_payments`.

---

## RBAC de insumos de camporee (camporee-supplies)

Familia propia `camporee-supplies:*` (`src/camporee-supplies/permissions.ts`; seeds en `prisma/seeds/permissions.seed.sql` y `role-permissions.seed.sql`). No reutiliza `camporee-orders:*`, `field-payment-orders:*` ni `materiales:*`.

### Matriz de permisos

| Permiso | Scope | Uso runtime | Roles seed |
| --- | --- | --- | --- |
| `camporee-supplies:read` | sección activa; territorio LF/unión/admin | Catálogo, planes, reportes cocina/caja | Emisores club + LF/unión + admin |
| `camporee-supplies:plan` | sección activa (`SUPPLY_ISSUER_CLUB_ROLES`) | DRAFT, submit PRINCIPAL, adjust días abiertos | `director`, `secretary`, `secretary-treasurer` |
| `camporee-supplies:configure` | organizador del camporee (LF; unión si aplica) | Slots, productos, corte | `director-lf`/`assistant-lf`, unión, admin |
| `camporee-supplies:review-pay` | LF cobrador / admin | Mark-paid, bypass freeze con motivo | `director-lf`, `assistant-lf`, `admin`, `super-admin` |
| `camporee-supplies:deliver` | mismo que review-pay | Entrega parcial a la sección | Mismos de review-pay |

`GET /payment-obligations/pending` también admite `camporee-supplies:read` en modo `any`.

### Controles clave

- **Elegibilidad:** un plan por sección inscrita `registered|approved`. El cliente no envía `club_id` / `local_field_id` como autoridad.
- **Precio en servidor:** qty decimal; `line_total_centavos` half-up `qty × unit_cost`. PATCH de costo → `CAMPOREE_SUPPLIES_PRICE_LOCKED` si hay plan SUBMITTED.
- **Freeze:** TZ del camporee; corte `supply_edit_cutoff_local_time` default 21:00. Club en día congelado → `403 CAMPOREE_SUPPLIES_DAY_LOCKED`. Bypass LF/unión/admin exige `bypass_reason` → `CAMPOREE_SUPPLIES_BYPASS_REASON_REQUIRED`.
- **Folio:** `INS{yyyy}{####}` en contador propio. PRINCIPAL inmutable; CHARGE/REFUND hijos. No usa el contador PED.
- **Entrega:** parcial a la sección; no exige PRINCIPAL PAID; no hay entrega a miembro. Exceso → `CAMPOREE_SUPPLIES_OVER_DELIVERY`.
- **Admin:** no impersona `POST …/supply-plan/submit`.
- **Aislamiento:** ninguna mutación de insumos escribe `camporee_orders`, `field_payment_orders` ni `material_orders`.

---

## RBAC y scope del dashboard operativo

`GET /api/v1/admin/analytics/operations-dashboard` usa `JwtAuthGuard` y `GlobalRolesGuard`, pero el guard de rol solo habilita la superficie. `OperationsDashboardScopeService` vuelve a resolver el perfil de autorización y fuerza el alcance territorial antes de consultar métricas.

### Matriz de alcance máximo

| Actor | Alcance máximo efectivo | Reducción permitida |
| --- | --- | --- |
| `super-admin` | Global (`all`) | División, Unión o Campo local válidos |
| `admin`, `assistant-admin` | Scope configurado; Unión tiene precedencia, luego Campo local y finalmente División | Solo el territorio configurado y sus descendientes |
| `director-dia`, `assistant-dia` | Su División efectiva | Unión o Campo local descendiente |
| `director-union`, `assistant-union` | Su Unión efectiva | Campo local descendiente |
| `director-lf`, `assistant-lf` | Su Campo local efectivo | No puede ampliar; permanece en ese Campo local |

El controller declara `admin`, `super-admin` y los seis roles territoriales. `assistant-admin` entra por el alias simétrico `admin ↔ assistant-admin` de `GlobalRolesGuard`; no obtiene alcance global por ese alias. Coordinadores, pastores y actores con roles solo de club no están admitidos.

### Reglas de filtros territoriales

- `division_id`, `union_id` y `local_field_id` son filtros de reducción, nunca autoridad.
- Cuando se envían varios niveles, deben representar una misma cadena territorial.
- El backend carga la geografía objetivo, valida que esté contenida en el scope base del actor y después valida la consistencia de la cadena solicitada.
- Un actor scoped no puede convertir su scope en global omitiendo filtros.
- Un rol que requiere territorio y no tiene un ID efectivo numérico recibe `403 ADMIN_USER_SCOPE_MISSING`.

### Respuestas que evitan enumeración territorial

| Situación | Respuesta |
| --- | --- |
| Destino existente fuera del scope de un actor territorial | `403 GUARD_PERMISSION_DENIED` |
| ID geográfico inexistente solicitado por un actor territorial | El mismo `403 GUARD_PERMISSION_DENIED` |
| Cadena internamente inconsistente dentro de un scope consultable | `400 ANALYTICS_SCOPE_CHAIN_INVALID` |
| División, Unión o Campo local inexistente consultado por `super-admin` global | `404 ADMIN_DIVISION_NOT_FOUND`, `ADMIN_UNION_NOT_FOUND` o `ADMIN_LOCAL_FIELD_NOT_FOUND` |

El `404` geográfico se reserva al actor global. Para actores con scope, existencia y no pertenencia producen el mismo `403`; así la respuesta no revela territorios ajenos. La comprobación de contención precede al error de cadena, por lo que una combinación que apunta fuera del scope también responde `403`.

---

## 📋 Resumen de Características de Seguridad

### Fase 1-3: Seguridad Básica

| Característica   | Archivo                    | Descripción                                     |
| ---------------- | -------------------------- | ----------------------------------------------- |
| Helmet           | `main.ts`                  | Security headers (CSP, HSTS, X-Frame-Options)   |
| Rate Limiting    | `config/throttler.config.ts` | 3 tiers: 3/seg, 20/10seg, 100/min (en `development`: 30/s, 200/10s, 1000/min); storage Redis distribuido |
| Compression      | `main.ts`                  | gzip para responses                             |
| CORS             | `main.ts`                  | Whitelist configurable                          |
| XSS Sanitization | `sanitize.pipe.ts`         | Remueve HTML de inputs                          |
| Audit Logging    | `audit-logs/http-audit.interceptor.ts` | Auditoría durable de operaciones HTTP (`audit-logs/`) |
| Error Handling   | `http-exception.filter.ts` | Oculta detalles en producción                   |
| Password Policy  | `register.dto.ts`          | Requiere mayúscula, minúscula, número, especial |

### Fase 4: Seguridad Avanzada

| Característica  | Archivo                         | Descripción                                |
| --------------- | ------------------------------- | ------------------------------------------ |
| 2FA (TOTP)      | `mfa.service.ts`                | TOTP propio sobre Better Auth + tabla `verifications` |
| Token Blacklist | `token-blacklist.service.ts`    | Revocación de JWT SACDIA                   |
| Session Limits  | `session-management.service.ts` | Máximo 5 sesiones por usuario (`MAX_SESSIONS`) |

---

## 🔐 Endpoints de Seguridad

### 2FA (MFA) Endpoints

```typescript
// Iniciar enrolamiento - genera URI TOTP + backup codes
POST /v1/auth/mfa/enroll
// Body: { password: string }
// Response: { totpURI, backupCodes }

// Verificar código TOTP durante login MFA
POST /v1/auth/mfa/verify
// Auth: JWT aal1 permitido por @SkipMfaCheck()
// Body: { code: string }
// Response: { verified: boolean, accessToken?: string }

// Verificar estado de 2FA
GET /v1/auth/mfa/status
// Response: { enabled: boolean }

// Deshabilitar 2FA
DELETE /v1/auth/mfa/disable
// Body: { password: string }
```

### Modelo vigente: Better Auth + JWT SACDIA + TOTP assurance

- Better Auth mantiene sesiones opacas en `sessions`; SACDIA firma JWT HS256 propios con `BETTER_AUTH_SECRET`.
- Login con usuario que tiene TOTP activo emite JWT `aal1` con `mfa_pending: true`.
- `JwtAuthGuard` es el perímetro real: rechaza `mfa_pending: true` en rutas protegidas salvo `@SkipMfaCheck()`.
- `POST /auth/mfa/verify` puede ejecutarse con `aal1`; si el código es válido, emite JWT `aal2` y, cuando el JWT tiene `sid`, guarda assurance en `verifications` como `mfa-session:{sessionId}` hasta `sessions.expires_at`.
- `POST /auth/refresh` revisa esa assurance para usuarios con TOTP: si existe y no expiró, emite `aal2`; si falta, vuelve a emitir `aal1` con `mfa_pending: true`.
- `POST /auth/update-password` requiere `{ currentPassword, password }`, JWT `aal2` para usuarios MFA, revoca todas las sesiones BA del usuario y blacklistea JWTs por 8h.

### Sesión administrativa nativa (implementación privada en rama)

> **Actualización 2026-12-07:** la elegibilidad pasa a ser `active === true` más la capacidad `admin_panel.access`, la misma compuerta del panel web; `access_panel` deja de contar (integrado en `development` el 2026-12-07, sacdia-admin#333). La rama citada abajo ya no existe en el remoto.

La rama backend `codex/sacdia-admin-ios-auth`, hasta `ee84d2d`, implementa servicios privados para una sesión administrativa stateful sobre Better Auth:

- `validateCredentials` comprueba email y contraseña sin crear sesión ni JWT y conserva una comparación bcrypt también en caminos inválidos para reducir diferencias de timing.
- `AdminEligibilityService` consulta `users` de forma fresca y solo admite `active === true && access_panel === true`; cualquier otro estado se deniega con `AUTH_PANEL_ACCESS_DENIED`.
- Ese gate solo habilita la superficie: no concede roles ni grants. Cada operación administrativa sigue resolviendo RBAC y scope en backend.
- `AdminSessionService` crea metadata 1:1 en `admin_auth_sessions` y emite un JWT HS256 de acceso por 15 minutos con `iss='https://api.sacdia.app'`, `aud='sacdia-admin-api'`, `surface='admin'`, `client_type='ios'`, `sid`, `jti`, `sub`, `aal`, `amr` y `mfa_pending=false`. No incluye email. `aal1` exige exactamente `amr=['pwd']`; `aal2`, `amr=['pwd','otp']`. `iat`, `exp` y `accessTokenExpiresAt` derivan del mismo segundo epoch. La sesión interna dura 7 días y tiene una expiración absoluta de 30 días.
- Cada request admin valida en base de datos el vínculo entre sesión y sujeto/usuario, además de assurance, revocación y expiraciones. No hace join de `active`/`access_panel` por request: esos cambios requieren revocar las sesiones desde la mutación administrativa, integración pendiente de A5. La revocación de una sesión o de todas las sesiones del usuario es inmediata; este JWT NO es stateless.
- `JwtStrategy` mantiene intacta la compatibilidad con JWT legacy cuando `surface` está ausente. Cuando está presente, valida manualmente y solo acepta `surface='admin'` con el contrato completo; reutiliza el parser Bearer de Passport tanto para autenticación como para blacklist y falla cerrado con HTTP 503 (`AUTH_SESSION_AUTHORITY_UNAVAILABLE`) si la autoridad de sesión no está disponible, en vez de convertir la caída en credenciales válidas o en un 401 ambiguo.
- `AdminMfaChallengeService` emite un JWT pre-auth HS256 por 5 minutos con `iss='https://api.sacdia.app'`, `aud='sacdia-admin-mfa'`, `surface='admin'`, `client_type='ios'`, `purpose='mfa'`, `mfa_pending=true`, `aal='aal1'` y `amr=['pwd']`. En `admin_mfa_challenges` se persiste únicamente el SHA-256 del token; el token crudo solo se entrega al llamador privado.
- `AdminMfaCompletionService` finaliza el challenge dentro de la misma transacción que la elegibilidad, el replay TOTP y la creación de sesión AAL2; los outcomes se mapean a códigos canónicos internos sin exponer tokens pre-auth en logs ni excepciones.
- Los servicios y repositorios de eligibility, sesión y challenge MFA, incluido `AdminMfaCompletionService`, están registrados como providers internos de `AuthModule`: no se exportan ni están conectados a un controller.

### Persistencia de refresh administrativo nativo (D1 implementado en rama)

Desde `c09a600` hasta `ee84d2d`, inclusive, la rama contiene únicamente el schema Prisma, la migración SQL y sus pruebas estáticas para soportar la futura rotación. No contiene writer, servicio de refresh, cifrado en ejecución ni emisión de refresh:

- El schema reserva un único digest SHA-256 hexadecimal vigente por `session_id + family_id`, historial hash-only y una estructura de recibos con `key_id`, `nonce` de 12 bytes, `ciphertext`, `auth_tag` de 16 bytes, `plaintext_version=1` y TTL exacto de 60 segundos.
- La migración agrega `idle_expires_at`, acotado por `absolute_expires_at`, y marca la sesión Better Auth asociada con el sentinel `admin-disabled:<session_id>` después de comprobar colisiones.
- El contrato futuro D1c emitirá refresh opacos aleatorios de 256 bits solo para sesiones AAL2 posteriores al challenge MFA; persistirá únicamente hashes, incrementará `generation`, conservará historial hasta la expiración absoluta, aceptará `Idempotency-Key` UUID y cifrará recibos con AES-256-GCM usando un keyring separado.
- El contrato futuro de reuse detection revocará la familia y el `sid` vinculados cuando reaparezca un refresh histórico. Ninguna de esas acciones de rotación o revocación está implementada en runtime todavía.
- Antes de aplicar la migración o publicar la fachada, D2 debe excluir las sesiones y tokens administrativos de los endpoints legacy de Better Auth y nunca aceptar credenciales legacy en el flujo admin. El sentinel por sí solo no es un control suficiente.

> [!IMPORTANT]
> No existe endpoint `/api/v1/auth/admin/*`, la migración no está desplegada ni verificada y ningún controller nuevo está publicado. La finalización MFA existe como servicio privado; para refresh solo existe la persistencia D1, no writer ni rotación runtime. El contrato legacy y la referencia de endpoints vigente no se modifican.

### Sessions Endpoints

```typescript
// Listar sesiones activas
GET /v1/auth/sessions
// Response: { activeSessions, maxSessions, sessions }

// Cerrar sesión específica
DELETE /v1/auth/sessions/:sessionId

// Cerrar todas las sesiones (logout de todos los dispositivos)
DELETE /v1/auth/sessions
```

---

## 📝 Ejemplos de Uso

### Token Blacklist Service

```typescript
import { TokenBlacklistService } from "./common/services/token-blacklist.service";

// Revocar token individual
await tokenBlacklistService.blacklistToken(token, expiresInSeconds);

// Revocar todos los tokens de un usuario
await tokenBlacklistService.blacklistAllUserTokens(userId);

// Verificar si token está revocado
const isRevoked = await tokenBlacklistService.isBlacklisted(token);

// Verificar si usuario tiene tokens bloqueados
const isUserBlocked = await tokenBlacklistService.isUserBlacklisted(
  userId,
  tokenIssuedAt,
);
```

### Session Management Service

```typescript
import { SessionManagementService } from "./common/services/session-management.service";

// Crear nueva sesión (elimina la más antigua si excede límite)
const result = await sessionService.createSession(
  userId,
  sessionId,
  deviceInfo,
  ipAddress,
);
// Si removedSession está presente, se eliminó una sesión antigua

// Obtener todas las sesiones activas
const sessions = await sessionService.getUserSessions(userId);

// Actualizar última actividad
await sessionService.updateSessionActivity(userId, sessionId);

// Verificar si sesión es válida
const isValid = await sessionService.isValidSession(userId, sessionId);

// Cerrar sesión específica
await sessionService.removeSession(userId, sessionId);

// Cerrar todas las sesiones (logout de todos los dispositivos)
const count = await sessionService.removeAllSessions(userId);

// Obtener estadísticas de sesiones
const stats = await sessionService.getSessionStats(userId);
// { activeSessions: 3, maxSessions: 5, sessions: [...] }
```

### MFA Service

```typescript
import { MfaService } from "./common/services/mfa.service";

// Iniciar enrolamiento de 2FA
const enrollment = await mfaService.enrollMfa(userId, currentPassword);
// { totpURI, backupCodes }

// Verificar código durante login MFA.
// Si sessionId existe, se persiste assurance server-side para refresh.
const verified = await mfaService.verifyMfa(userId, email, code, sessionId);
// { verified: true, accessToken } | { verified: false }

// Verificar si usuario tiene MFA habilitado
const status = await mfaService.getMfaStatus(userId);
// { enabled: boolean }

// Deshabilitar 2FA
await mfaService.disableMfa(userId, currentPassword);
```

---

## 🔧 Configuración de Variables de Entorno

```env
# ===========================================
# SEGURIDAD - Fase 1-3
# ===========================================
NODE_ENV=production
ALLOWED_ORIGINS=https://sacdia.app,https://admin.sacdia.app

# ===========================================
# SEGURIDAD - Fase 4
# ===========================================
# Redis: caché, throttler distribuido, blacklist JWT y BullMQ.
# Obligatoria en producción (la app falla al iniciar si falta o no conecta).
# En development/test hay fallback in-memory para caché.
REDIS_URL=redis://localhost:6379
```

---

## 📦 Dependencias de Seguridad

```json
{
  "dependencies": {
    "@nestjs/throttler": "^6.5.0",
    "@nestjs/cache-manager": "^3.1.0",
    "helmet": "^8.1.0",
    "compression": "^1.8.1",
    "sanitize-html": "^2.17.0",
    "cache-manager": "^7.2.8",
    "redis": "^5.10.0"
  },
  "devDependencies": {
    "@types/sanitize-html": "^2.16.0"
  }
}
```

---

## 📂 Estructura de Archivos de Seguridad

```
src/
├── common/
│   ├── guards/
│   │   ├── global-jwt-auth.guard.ts    # APP_GUARD: JWT por defecto salvo @Public()
│   │   ├── permissions.guard.ts        # APP_GUARD fail-closed; despacha scope a policies
│   │   └── tenant-binding-allowlist.ts # rutas sin bind, congeladas por spec
│   ├── authorization/
│   │   ├── generated/                  # catálogo de permisos, roles y alias (pnpm authz:generate)
│   │   ├── policies/                   # una policy por tipo de recurso
│   │   ├── roles.ts                    # GlobalRole / ClubRole
│   │   └── tenant-binding.enforcer.ts  # bind de tenant por ruta
│   ├── filters/
│   │   ├── http-exception.filter.ts    # Errores HTTP seguros
│   │   └── all-exceptions.filter.ts    # Catch-all
│   ├── pipes/
│   │   └── sanitize.pipe.ts            # XSS sanitization
│   └── services/
│       ├── token-blacklist.service.ts  # Revocación de tokens y revocación user-wide
│       ├── session-management.service.ts # Límite de sesiones
│       └── mfa.service.ts              # TOTP + assurance por sesión BA
├── audit-logs/
│   └── http-audit.interceptor.ts       # Auditoría HTTP durable
├── auth/
│   ├── mfa.controller.ts               # Endpoints de 2FA
│   ├── sessions.controller.ts          # Endpoints de sesiones
│   └── dto/
│       └── mfa.dto.ts                  # DTOs de MFA
└── main.ts                             # Helmet, Compression, CORS
```

---

**Generado**: 31 de enero de 2026
# Captura oficial de puntaje de camporee

- `POST /api/v1/camporee-events/:eventId/sections/:clubSectionId/scores` autoriza `judge_primary` sólo por asignación exacta. La carga manual se limita a `assistant-lf`, `director-lf`, `assistant-union` y `director-union` dentro de scope; `admin_override` se reserva a `admin`, `assistant-admin` y `super-admin`. `camporee_events:update` no es autorización suficiente y `dto.source` nunca es autoridad.
- Cuando existe `Idempotency-Key`, el backend toma primero `pg_advisory_xact_lock(bigint)` sobre `hashtextextended(prefijo estable + actor + clave, 0)` y después `pg_advisory_xact_lock(eventId::integer, clubSectionId::integer)`. Los casts son explícitos porque Prisma enlaza números JavaScript como `INT8`; así PostgreSQL selecciona el overload `(integer, integer)`. Los overloads separan keyspaces y el orden reduce riesgo de deadlock; el hash de 64 bits mantiene una colisión teórica que sólo puede sobre-serializar requests.
- Un replay de misma clave/hash no muta. La defensa P2002 relee la fila tras rollback y devuelve replay o `409 IDEMPOTENCY_KEY_REUSED`, nunca expone el error de unicidad como 500. Un receipt persistido sin resultado asociado falla de forma controlada con `CAMPOREE_SCORING_RECEIPT_INCOMPLETE`.
- Todo override de un resultado activo exige `expected_active_result_id` coincidente y motivo `notes.trim()` no vacío. El motivo queda auditado en la submission; el primer score manual sin resultado activo no lo requiere.
