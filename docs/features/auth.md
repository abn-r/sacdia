# Auth

**Estado**: IMPLEMENTADO

**Actualizado**: 2026-12-08 (Usuarios V2 en el panel: listado, ficha con cuenta y seguridad, edición de perfil e historial; en `development`, PRs sacdia-backend #717 y sacdia-admin #336). Antes, 2026-11-19 (`development`; rediseño de perfil y ajustes en la app, sacdia-app #275, e invalidación del caché de autorización en las escrituras de perfil, sacdia-backend #667).

## Descripcion de dominio

El modulo de autenticacion es el punto de entrada al sistema SACDIA. Gestiona el ciclo de vida completo de la identidad del usuario: registro, login, refresh de sesion, logout, recuperacion de contrasena, autenticacion con proveedores externos (Google, Apple) y autenticacion multifactor (MFA/2FA). El runtime vigente usa Better Auth self-hosted para resolver identidad primaria y sesiones opacas, mientras el backend de SACDIA emite su JWT HS256 para consumo de API.

El registro de usuarios incluye un flujo de post-registro en tres pasos: (1) foto de perfil, (2) informacion personal completa, y (3) seleccion de club con alta anual en `enrollments`. Este flujo asegura que cada miembro tenga un perfil completo antes de acceder a las funcionalidades del club. El post-registro se trackea en la tabla `users_pr`. Los tres pasos aplican al modo `club`; el backend deriva en cada lectura un `onboarding_mode` (`club`, `club_exempt` o `panel_only`) que decide qué pasos corresponden a cada cuenta (ver «Modo de ingreso (`onboarding_mode`)»).

El sistema no debe depender de una aprobacion global manual para que cada usuario exista o acceda a SACDIA. La regla vigente de producto separa identidad, acceso por superficie y membresia operativa: al panel admin entra quien tiene un rol global distinto de `user` (capacidad `admin_panel.access`; `access_app` y `access_panel` siguen en la base pero no controlan la entrada, ver «Limitaciones»), una cuenta que solo usa el panel es `onboarding_mode = panel_only`, `active = false` bloquea todo, y la pertenencia real a club/seccion se resuelve por asignaciones activas. Los campos `approval_status` y `rejection_reason` quedan orientados a **revision administrativa por excepcion**, no a una cola masiva de aprobacion de todos los usuarios.

La gestion de sesiones permite listar sesiones activas y cerrar sesiones individuales o todas. El OAuth con Google y Apple esta integrado con flujos server-side que manejan callbacks de los proveedores.

## Que existe (verificado contra codigo)

### Backend (AuthModule)
- **Controllers**:
  - `src/auth/auth.controller.ts` — AuthController (register, login, refresh, logout, password reset, verify-email, me, context, completion-status, update-password)
  - `src/auth/sessions.controller.ts` — SessionsController (CRUD de sesiones)
  - `src/auth/oauth.controller.ts` — OAuthController (Google, Apple, callback, providers, disconnect)
  - `src/auth/mfa.controller.ts` — MfaController (enroll, verify, disable, status)
- **Services**: AuthService, OAuthService, MfaService (`src/common/services/mfa.service.ts`), SessionManagementService (`src/common/services/session-management.service.ts`), TokenBlacklistService (`src/common/services/token-blacklist.service.ts`)
- **24 endpoints**:
  - Auth core: `POST /auth/register`, `POST /auth/login`, `POST /auth/refresh`, `POST /auth/logout`, `POST /auth/password/reset-request`, `POST /auth/invitation/accept` (pública; ver «Invitación de cuentas creadas desde el panel»), `POST /auth/verify-email/send`, `POST /auth/verify-email/confirm`, `POST /auth/update-password`, `GET /auth/me`, `PATCH /auth/me/context`, `GET /auth/profile/completion-status`
  - Sesiones: `GET /auth/sessions`, `DELETE /auth/sessions/:sessionId`, `DELETE /auth/sessions`
  - OAuth: `POST /auth/oauth/google`, `POST /auth/oauth/apple`, `POST /auth/oauth/callback`, `GET /auth/oauth/providers`, `DELETE /auth/oauth/:provider`
  - MFA: `POST /auth/mfa/enroll`, `POST /auth/mfa/verify`, `DELETE /auth/mfa/disable`, `GET /auth/mfa/status`

### Post-Registration (PostRegistrationModule)
- **Controller**: `src/post-registration/post-registration.controller.ts`
- **4 endpoints**:
  - `GET /api/v1/users/:userId/post-registration/photo-status` — Indica si el usuario ya subió foto de perfil
  - `GET /api/v1/users/:userId/post-registration/status` — Estado del post-registro; incluye `onboarding_mode` (también en la respuesta de un tercero, sin `nextStep`)
  - `POST /api/v1/users/:userId/post-registration/step-1/complete` — Paso 1: foto de perfil
  - `POST /api/v1/users/:userId/post-registration/step-2/complete` — Paso 2: informacion personal
  - `POST /api/v1/users/:userId/post-registration/step-3/complete` — Paso 3: seleccion de club + alta anual en `enrollments`
  - `POST /api/v1/users/:userId/post-registration/membership-request/cancel` — Cancela la solicitud de membresía pendiente para volver a elegir club/sección (`registration:complete`)

### Admin
- **Login funcional**: `POST /auth/login`, `GET /auth/me`
- **Persistencia de sesion**: el panel guarda `accessToken` y `refreshToken` en cookies HTTP-only persistentes. El JWT de acceso dura hasta 8h; la sesion real se sostiene con el refresh token opaco de Better Auth, que desliza 7 dias con cada refresh sin pasar de 30 dias desde el login. Cada refresh rota ese token y el panel guarda el nuevo en la cookie (las rutas `src/app/api/auth/*` lo hacen; el anterior vale 30 s para pestañas que refrescan a la vez).
- **Refresh automatico**: si el panel navega a `/dashboard` sin access token pero con refresh token, redirige por `/api/auth/refresh` y vuelve al destino original. Las llamadas cliente que reciben 401 refrescan una vez y reintentan antes de mandar al login.
- **API saturada o caída** (429 o 5xx en `GET /auth/me`; sacdia-admin #381): el panel conserva la sesión y muestra «Hay muchas solicitudes en este momento» o «No pudimos cargar esta información» con «Reintentar»; no renueva el token ni manda al login. Las llamadas del cliente de API del panel se cortan a los 90 s (lecturas) o 300 s (escrituras) y cuentan como API caída. Las consultas del cliente no repiten un 4xx.
- **Logout**: `POST /auth/logout`
- **Proteccion per-page**: via `requireAdminUser()` que exige la capacidad `admin_panel.access` (rol global distinto de `user`); el login del panel aplica la misma regla
- **Dashboard birthday celebration**: el layout protegido lee `birthday` desde `GET /auth/me`; si coincide con el dia calendario local del usuario, muestra un modal celebratorio solo durante ese dia. La opcion "no volver a mostrar hoy" se persiste en `localStorage` por `user_id + anio + MM-DD`.
- **Gestion de usuarios (Usuarios V2, 2026-12-08)**. En `development` (PRs sacdia-backend #717 y sacdia-admin #336, mergeados). Rutas: `GET /admin/users`, `GET /admin/users/:userId`, `GET /admin/users/:userId/history`, `PATCH /admin/users/:userId` y las de cuenta (`/password`, `/mfa`, `/sessions`).
  - **Listado**: columnas Persona, Club (con el logo de su tipo), «Cargo o clase» (el cargo de club si tiene uno distinto de miembro; si no, la clase actual con su logo, de `current_class`), «Rol del sistema» (`global_roles` sin `user`) y fecha. Las columnas se ocultan por ancho del contenedor, así que la tabla nunca se desplaza de lado. En el teléfono cada fila muestra el cargo o, si no hay, los roles del sistema.
  - **Ficha**: cabecera, celdas de resumen y cuatro pestañas: «Perfil», «Club y formación», «Cuenta y seguridad» e «Historial». Los enlaces viejos `?tab=access`, `?tab=honors` y `?tab=health` llevan a cuenta, formación y perfil.
  - **Perfil**: datos personales y de salud. «Editar» abre un diálogo para datos personales (`PATCH /users/:userId`, permiso `users:update_profile`) y otro para salud (tipo de sangre, alergias, enfermedades y medicamentos, `PUT /users/:userId/allergies|diseases|medicines`, permiso `health:update` o el OR legado). Al guardar se conservan la severidad, el año y la dosis que ya había. Si se elige «Otra» / «Otro», pide escribir cuál (sacdia-admin #380). No hay campo de teléfono: `users` no tiene esa columna y `PATCH /users/:userId` ya no acepta `phone` (400).
  - **Historial**: eventos de dominio cuyo sujeto es la persona (roles globales, activación y aprobación, sesiones, MFA, contraseña, familia), paginados. Solo `super-admin`, `admin` y `assistant-admin`.
- **Ficha de usuario — Cuenta activa (`active`)**: el menú de la cabecera ofrece «Desactivar cuenta…» o «Reactivar cuenta…», con confirmación. Lo ven `admin`, `assistant-admin` y `super-admin` (capability `users.update_admin_fields` y permiso `users:update_admin`), nunca sobre su propia cuenta. En `development` (PRs sacdia-backend #717 y sacdia-admin #336, mergeados): el backend además exige que el actor supere el nivel del destino (403 `GUARD_PERMISSION_DENIED`) y rechaza desactivar o rechazar la propia cuenta (403 `ADMIN_USER_CANNOT_DEACTIVATE_SELF`, también para `super-admin`). Los interruptores de app y panel se retiraron porque no controlaban nada (R5-05; el del panel: integrado en `development` el 2026-12-07, sacdia-admin#333). Directores de campo local (`director-lf`), unión, división o club no lo ven ni lo mutan.
- **Cuenta desactivada (`active = false`)** (sacdia-backend #712, 2026-12-07): el login con correo, usuario, Google o Apple responde 403 `AUTH_ACCOUNT_DISABLED` (con contraseña, solo después de verificarla), el refresh la rechaza y `PATCH /admin/users/:userId` con `active: false` borra sus sesiones, pone en lista negra los JWT emitidos hasta ese momento e invalida su caché de autorización. La app muestra «Esta cuenta está desactivada. Si crees que es un error, contacta a la directiva de tu club.»
- **Ficha de usuario — Salud**: la pestaña Perfil muestra los datos médicos ocultos tras «Mostrar» si el actor tiene `health:read` (o el OR legado); quien no tiene el permiso ve «Sin acceso a datos de salud.». En `development` (PRs sacdia-backend #717 y sacdia-admin #336, mergeados).
- **Revision administrativa de cuenta**: el backend conserva `PATCH /admin/users/:userId/approval` y el campo `approval_status`; el panel admin **no** muestra ni muta ese estado. No confundir con post-registro ni con aprobacion de membresia de club (`club_members:approve`).
- **Cuenta y seguridad** (en `development`, PRs sacdia-backend #717 y sacdia-admin #336): filas de contraseña, verificación en dos pasos y sesiones abiertas.
  - **Contraseña**: «Restablecer…» abre un diálogo con «Generar» que sigue la política del backend (8 a 128 caracteres, con mayúscula, minúscula, número y un símbolo: cualquier carácter que no sea letra, número ni espacio; sacdia-backend #766, sacdia-app #342 y sacdia-admin #380; mínimo de 8 desde el 2027-01-01, antes 12: sacdia-backend #790, sacdia-app #349 y sacdia-admin #392) y luego ofrece cerrar las sesiones abiertas. Solo aparece si `sign_in_methods` incluye `password`. Una cuenta solo de Google o Apple dice con qué entra, y una sin forma de entrar registrada lo dice; ninguna de las dos tiene botón. El backend responde 409 `ADMIN_USER_PASSWORD_NOT_SET` si no hay fila `credential`.
  - **Verificación en dos pasos**: solo para quien entra al panel (`access_panel`). Muestra si está activa y permite reiniciarla con confirmación.
  - **Sesiones**: cuántos dispositivos tienen sesión y «Cerrar todas», con confirmación.
  - **Quién ve los controles** (espejo de `assertCanManageUserAccount`): el actor necesita `users:update_admin` y que todos los roles globales del destino estén en `authorization.assignable_global_roles`; `super-admin` además gestiona `assistant-admin`. Si el destino es un par o un superior, la propia cuenta, o el actor es un rol de territorio, se ve una sola fila que explica por qué. Un perfil familiar no tiene filas.
  - El reset de MFA, la contraseña y cerrar sesiones exigen, desde backend #704 (y #717 para las sesiones), que el destino esté en el territorio del actor y que el actor gestione todos sus roles globales. El estado de MFA y la lista de sesiones solo exigen territorio. Detalle en `docs/api/SECURITY-GUIDE.md`.
- **Sesiones propias**: self-service `GET/DELETE /auth/sessions` sigue fuera del panel.
- **Cuentas eliminadas/anónimas**: el panel usa `is_deleted` para mostrar una etiqueta traducida (`Cuenta eliminada`, `Deleted account`, etc.) sin usar el email técnico `deleted-{user_id}@sacdia.deleted` ni guardar textos de UI en campos de identidad.
- **Invitación y establecer contraseña**: `/reset-password` acepta `mode=invitation`; con él muestra el texto de invitación y publica en `POST /auth/invitation/accept` en vez de `/auth/password/reset`. Los códigos `AUTH_INVITATION_TOKEN_INVALID` y `AUTH_INVITATION_TOKEN_EXPIRED` cuentan como enlace inválido.
- **Ficha de usuario — post-registro y acceso a la cuenta**: la pestaña de post-registro muestra el modo de ingreso. Con un modo distinto de `club`, el paso 3 aparece como «No aplica» sin acción de forzar; en `panel_only` el estado global también dice «No aplica» y hay un aviso. Una tarjeta «Acceso a la cuenta» con «Reenviar invitación» aparece cuando `invitation_pending` es `true` y el actor tiene el permiso de crear usuarios (`users:create`).
- **Alta de usuarios**: el formulario y la carga masiva exigen Campo local para los roles que el backend publica en `authorization.local_field_required_roles` (hoy `pastor`); el panel no compara nombres de rol.
- No implementa UI de: registro, enrolamiento de MFA, OAuth.

### App Movil
- **6 screens de auth**: SplashView, WelcomeCarouselView, LoginView, RegisterView, ForgotPasswordView, AuthGate
- **Carrusel de bienvenida** (`WelcomeCarouselView`, sacdia-app PR #250, 2026-11-09): aparece solo la primera vez en el dispositivo, antes del login (`welcome_carousel_seen_v7` en `SharedPreferences`; con sesión iniciada las rutas públicas redirigen y no se muestra).
  - Seis escenas animadas, una por widget en `lib/features/auth/presentation/widgets/welcome/`: logo con destello; las 13 clases y el avance de Viajero validando módulos; panal de especialidades con buscador; mazo de funciones del club; línea de tiempo de servicio; todo converge en el logo.
  - Sigue el tema del sistema. Con movimiento reducido, cada escena muestra su estado final.
  - «Omitir» y «Ya tengo cuenta» llevan al login; el logo de la última escena vuela al del login (`Hero` con `AuthTokens.brandMarkHeroTag`). «Crear cuenta» abre el registro encima del login (`go(login)` y luego `push(register)`), así que volver del registro regresa al login.
  - Textos en es, en, fr y pt-BR bajo `welcome_carousel.*`.
- **Login, registro y recuperar contraseña**: el cielo superior (`AuthSkyWash`) baja de intensidad en modo oscuro y los enlaces de texto usan `context.sac.link`. Detalle de diseño en `sacdia-app/DESIGN-SYSTEM.md` §12.5.
- Consume 9+ endpoints incluyendo login, register, logout, password reset, completion-status, context switch
- **Proteccion biometrica local**: la app implementa biometria como app-lock post-login, no como metodo de inicio de sesion. El switch de «Seguridad» (Ajustes → Seguridad y privacidad) habilita un opt-in local y `BiometricGate` solo bloquea cuando existe una sesion autenticada vigente; si no hay sesion, login y rutas publicas no quedan cubiertas por el lock. Al cerrar sesion, expirar la sesion o eliminar la cuenta, la preferencia biometrica se limpia junto con la sesion local.
- **Dashboard birthday celebration**: `DashboardView` lee `UserEntity.birthday` desde `/auth/me`; si coincide con el dia calendario local, muestra un modal celebratorio y un banner festivo arriba de `ClubInfoCard`. El banner reabre el modal hasta que el usuario pulse "no volver a mostrar hoy"; esa decision se persiste en `SharedPreferences` por `user_id + anio + MM-DD`.
- **Post-registro paso 2**: la app precarga `gender`, `birthday`, `baptism`, `baptism_date` y `blood` desde `GET /users/:userId` al volver a datos personales. Las declaraciones explicitas "No tengo alergias/enfermedades/medicamentos" se conservan localmente en `SharedPreferences` por usuario y categoria, porque los endpoints actuales de salud exponen listas y una lista vacia no distingue "sin declarar" de "declarado como ninguno". Cada pantalla de salud guarda lo suyo con severidad, año y dosis; terminar el paso 2 ya no vuelve a enviar esas listas (antes las reenviaba solo con el id y dejaba toda alergia en «leve» y los medicamentos sin dosis; sacdia-app #342).
- **Verificación en dos pasos** (sacdia-app #325, 2026-12-07): si `/auth/me` responde 403 `GUARD_MFA_REQUIRED` tras el login (correo, Google o Apple) o al arrancar con una sesión guardada sin verificar, la app conserva los tokens, levanta `mfaChallengeProvider` y el router abre solo `/login/two-step` (`MfaChallengeView`). El código de 6 dígitos se envía solo al completarse (`POST /auth/mfa/verify`, autocompletado `oneTimeCode`); el token completo que devuelve reemplaza al restringido y la app termina el login. Mensajes propios para código incorrecto, límite de intentos, bloqueo (`AUTH_MFA_LOCKED`) y sesión vencida; «Usar otra cuenta» cierra la sesión restringida. Quien perdió su app de autenticación necesita que un administrador le quite el TOTP (`DELETE /admin/users/:userId/mfa`): los códigos de respaldo no sirven para iniciar sesión.
- **Solicitud rechazada o vencida** (sacdia-app #325): el paso 3 muestra `last_club_membership_outcome` de `/auth/me` (club y motivo). Un cambio de `post_register_complete` cuenta como cambio de autorización, así que al volver al frente tras un rechazo el router lleva al paso 3.
- **Modo de ingreso**: la app lee `onboarding_mode` de `/auth/me` y del login (`OnboardingMode`; un valor ausente o desconocido se lee como `club`) y no lo infiere. `userNeedsPostRegistration` es `true` con la cuenta `profile_incomplete`, o, si el modo no es `panel_only`, mientras `post_register_complete` sea `false`. En `club_exempt` el asistente tiene 2 pasos (foto y datos personales); tras el paso 2 la app relee al usuario y, si el servidor ya marcó el post-registro como completo, entra al inicio. En `panel_only` no hay asistente: la ruta `/account/panel-only` (`PanelOnlyAccountView`) es la única pantalla, con «Cerrar sesión», «Comprobar de nuevo» y, para un tutor, «Mi familia». Una compuerta de rutas (`panel_only_route_policy.dart`) solo deja pasar esa ruta, `/access-denied` y, para un tutor, `/family/**`; no aplica mientras se actúa por un dependiente. El modo se guarda en `SharedPreferences` (`cached_onboarding_mode`) para el arranque sin conexión. Una cuenta solo de panel sí registra el token de notificaciones push. Detalle de cliente en `sacdia-app/CLAUDE.md`, «Modo de ingreso (`onboarding_mode`)».
- **Profile update payload**: la pantalla de edicion de perfil (cada fila guarda por su cuenta, ver «Rediseño de perfil y ajustes») no envia `phone` ni `address` cuando estan vacios. `PATCH /users/:userId` valida `phone` si la propiedad existe; por eso `phone: ""` debe omitirse para representar "sin telefono".
- **Eliminar cuenta**: desde Ajustes → Mis datos, al final, la app muestra primero una hoja de consecuencias que lista a los dependientes y después pide confirmación localizada, llama `DELETE /auth/me`, limpia sesión/caché local y describe el efecto real como desactivación + anonimización de datos personales; no promete borrar historial/progreso inmediatamente.
- **Rediseño de perfil y ajustes** (sacdia-app #275, 2026-11-19, en `development`):
  - **Perfil** (`profile_view.dart`): ya no hay botón «Actualizar perfil»; la insignia del avatar es un lápiz y abre `EditProfileView`.
  - **Editar perfil** (`edit_profile_view.dart`, con `edit_profile_row.dart`, `edit_profile_avatar.dart`, `profile_edit_sheets.dart` y `profile_photo_sheet.dart`): filas agrupadas (Nombre, Datos personales, Iglesia); cada una guarda por su cuenta desde una hoja inferior, las fechas abren el selector de fecha y al encender el bautismo se pide la fecha. La hoja de foto ofrece tomar foto, elegir de la galería o quitarla (con confirmación; `DELETE /users/:userId/profile-picture`, endpoint ya existente). Anillo de progreso al subir y fundido al cambiar. Tras guardar, la app refresca al usuario de autenticación en sitio con `refreshCurrentUser` en lugar de invalidarlo (invalidarlo devolvía al usuario al inicio).
  - **Ajustes** (`profile/presentation/views/settings_view.dart`) es un índice corto: fila de identidad; MI CLUB (credencial, Mi familia, Cambiar de club); PREFERENCIAS (Apariencia, Notificaciones, Idioma); SEGURIDAD Y PRIVACIDAD (Seguridad, Mis datos); DIRECTIVA (Escanear credencial, solo con `attendance:manage` o la capability `club.operational_staff`); AYUDA (Ayuda y soporte, Acerca de SACDIA); Cerrar sesión.
  - **Pantallas nuevas**: `settings/presentation/views/appearance_view.dart` (tema, color de acento, tamaño de texto con muestra, alto contraste y reducir movimiento), `notification_settings_view.dart` (interruptor general, cinco tipos con descripción y, si el sistema negó el permiso, un panel con «Abrir ajustes del teléfono»), `about_view.dart` (versión, documentos legales, caché y sincronización), `profile/presentation/views/security_view.dart` (contraseña en hoja inferior con reglas en vivo de `Validators.validatePassword` y sin campo de confirmación; desbloqueo biométrico; sesiones abiertas con una hoja por sesión y «Cerrar las otras N sesiones» vía `revokeAllOtherSessions`) y `my_data_view.dart` (estado de la exportación de datos e historial; «Eliminar mi cuenta» al final).
  - **Eliminadas**: `AccessibilityView`, la hoja de selección de acento, `ActiveSessionsView`, `DataExportView` y el diálogo de tema.
  - **Visibilidad**: la contraseña se oculta mientras se actúa por un dependiente; sesiones, exportación de datos y eliminar cuenta se ocultan mientras se actúa y para adolescentes supervisados (`isLimitedAccount`); el desbloqueo biométrico se muestra siempre.
  - **Backend** (sacdia-backend #667): `UsersService.update`, `uploadProfilePicture` y `deleteProfilePicture` invalidan el caché de autorización del usuario después de escribir en la base, porque `GET /auth/me` arma el perfil desde ese contexto cacheado (ver `runtime-sacdia.md`).
- OAuth Google/Apple declarado pero lanza excepcion "no disponible aun"

### Base de datos
- `users` — Tabla principal con `approval_status` (pending/approved/rejected), `rejection_reason`, `access_app`, `access_panel`
- `users_pr` — Tracking de post-registro (3 pasos + estado completo + `active_club_assignment_id`). Una fila por usuario (`user_id` único). Register, login social y alta de dependientes la crean; pendiente de merge (PR sacdia-backend#583): para el resto (semillas, cuentas heredadas, creadas por admin) `PostRegistrationRowService.ensure()` (`src/common/services/post-registration-row.service.ts`) la crea de forma perezosa e idempotente (`INSERT ... ON CONFLICT DO NOTHING`, todo en `false`) en `completion-status`, `post-registration/status` y los pasos 1/2/3, `guardian-only` y cancelar solicitud. Un usuario con membresía/rol de club previo no se marca como completo: pasa por el post-registro como cualquier otro
- `users_roles` — Roles globales asignados
- `users_permissions` — Permisos directos
- `roles` — Catalogo de roles
- `permissions` — Catalogo de permisos
- `user_fcm_tokens` — Tokens FCM para push notifications
- `admin_auth_sessions` — Metadata 1:1 de sesión administrativa definida en la rama backend; no forma parte del runtime de referencia
- `admin_mfa_challenges` — Challenges administrativos MFA hash-only definidos en la rama backend; no forman parte del runtime de referencia

### Contrato de tokens
- Login y refresh responden en camelCase: `accessToken`, `refreshToken`, `expiresAt`, `tokenType`
- Refresh acepta `refreshToken` en body
- Logout es best-effort (no requiere JWT valido)
- El `refreshToken` corresponde al session token opaco de Better Auth
- MFA usa handshake `aal1` -> `POST /auth/mfa/verify` -> nuevo `accessToken` `aal2`

## Requisitos funcionales

1. Registro de usuarios con email y contrasena via Better Auth + backend SACDIA
2. Login con email/contrasena que devuelve JWT (access + refresh tokens)
3. Refresh de sesion automatico con refresh token
4. Logout con invalidacion de tokens (best effort)
5. Recuperacion de contrasena via email
6. Cambio de contrasena para usuarios autenticados
7. Post-registro obligatorio antes de acceso completo: 3 pasos en modo `club`, 2 en `club_exempt` y ninguno en `panel_only`
8. Paso 3 del post-registro debe crear enrollment anual en `enrollments`
9. OAuth con Google y Apple como metodos alternativos de login
10. MFA con enrolamiento TOTP, verificacion, consulta de estado y deshabilitacion
11. Gestion de sesiones (listar activas, cerrar individual, cerrar todas)
12. Contexto de club activo persistido y switcheable via `PATCH /auth/me/context`
13. Revision administrativa por excepcion para usuarios con banderas de riesgo
14. Flags de acceso diferenciados: `access_app` y `access_panel`
15. La membresia activa a club/seccion debe ser el gate operativo para funcionalidades de club

## Decisiones de diseno

- **Better Auth + JWT propio**: Better Auth resuelve identidad primaria y sesiones; SACDIA firma el JWT HS256 que consumen los clientes
- **JWT en camelCase**: Ruptura deliberada con snake_case de SQL; los tokens usan camelCase para consistencia con el frontend
- **Contexto activo persistido**: `active_club_assignment_id` en `users_pr` permite que el backend resuelva autorizacion de club sin requerir que el cliente envie el contexto en cada request. La app recuerda ademas la ultima seccion elegida por usuario en el dispositivo (`SharedPreferences`, clave `preferred_section.<user_id>`, `lib/core/auth/preferred_section_store.dart`) y, tras `/auth/me` en el arranque y en cada login, si difiere de la activa que devolvio el servidor y sigue siendo seleccionable, la reafirma con `PATCH /auth/me/context`; si ya no es valida queda la del servidor y se guarda esa. Nunca se lee ni escribe mientras se actua por un dependiente. Con una sola seccion utilizable la linea/tarjeta de club no es un boton
- **Post-registro con enrollment**: El paso 3 no solo selecciona club sino que crea la inscripcion anual operativa
- **Revision por excepcion**: no se aprueban manualmente todos los usuarios; solo se escalan casos con riesgo o inconsistencia
- **Membresia como gate operativo**: un usuario autenticado puede existir sin membresia activa, pero las funcionalidades de club/seccion requieren una asignacion activa
- **Permisos operativos de club**: solo asignaciones del año eclesiástico vigente (`EcclesiasticalYearService` por fechas en `America/Mexico_City`, no flag `active` ni `year_id` suelto) con `status=active` y transición del club `completed` o ausente. `designated` y planes de sucesión **no** aparecen en `/auth/me`. `member inactive` del año vigente sí aparece en `grants` con `operational: false` y `permissions: []` (banner, no tabs). `PATCH /auth/me/context` rechaza `inactive`/`ended`/año ajeno (`AUTH_ASSIGNMENT_YEAR_MISMATCH`) y corte pendiente (`503 CLUB_CYCLE_NOT_READY`). Años solapados → `409 ECCLESIASTICAL_YEAR_AMBIGUOUS`. El corte de año **no** blacklistea JWT; cache Redis `auth:context:v8:{userId}` con revisión de calendario en el envelope y TTL recortado al fin del periodo y a la próxima frontera temporal de los cargos. Un cargo solo es `operational` dentro de su ventana `start_date`/`end_date`/`expires_at`, evaluada con la fecha de negocio del Campo Local del club (`PATCH /auth/me/context` rechaza uno fuera de ventana con `AUTH_ASSIGNMENT_YEAR_MISMATCH`).
- **Inscripción anual**: la directiva con `club_members:approve` en la sección destino. `POST /users/:userId/membership/annual-enroll` responde 403 `ANNUAL_ENROLL_REQUIRES_DIRECTIVE` (D01) incluso si el guard deja pasar al dueño.
- **Logout best-effort**: El logout acepta bearer opcional y no falla si el token ya expiro
- **Token blacklist**: `TokenBlacklistService` invalida tokens revocados usando Redis/Upstash como cache
- **Eliminacion de cuenta por autoservicio**: `DELETE /auth/me` revoca sesiones, desactiva FCM, marca `users.active=false`, anonimiza PII en `users`, borra credenciales/vínculos en `accounts` y registra `account_deletion_log`. Los clientes deben derivar el texto visible desde `is_deleted`/`member_is_deleted`; no se guardan etiquetas como `Cuenta eliminada` en columnas de identidad.
- **Biometria movil como app-lock**: para la release actual, la biometria movil protege una sesion local ya autenticada. No restaura tokens, no reemplaza Better Auth/JWT ni crea un contrato backend nuevo. Un login biometrico real queda fuera de alcance y debe tratarse como feature futura con diseño propio de restauracion segura de sesion.

### Modo de ingreso (`onboarding_mode`)

El backend deriva el modo en cada lectura (`computeOnboardingMode`, `src/common/authorization/onboarding-mode.ts`); nunca se guarda y no hay cambio de esquema. Reglas, en orden (gana la primera):

1. Al menos una asignación de club visible (`authorization.grants.club_assignments`: activa, pendiente, inactiva o vencida; las `designated` no cuentan) → `club`.
2. Capability `app.clubless_surface` (`admin_panel.pastor_only`, `coordination.hub_view` o `supervision.app_view`: roles de Unión y División) → `club_exempt`. `admin_panel.pastor_only` es «tiene `pastor` y ningún otro rol global salvo el base `user`»: desde backend #707, un pastor que se registró en la app y luego recibió el rol (`pastor` + `user`) también es solo pastor; antes resolvía a `panel_only`. Ver [supervision-territorial.md](supervision-territorial.md).
3. Capability `admin_panel.access` (un rol global distinto de `user`) → `panel_only`.
4. Cualquier otro caso → `club`. Un miembro que se registra solo, con el rol `user`, sigue eligiendo club.

| Modo | Pasos | `nextStep` | `needsPostRegistration` |
|---|---|---|---|
| `club` | foto, datos personales, club | el siguiente pendiente | `!complete` |
| `club_exempt` | foto, datos personales | `profilePicture` → `personalInfo` → `null` | `!complete` tras reconciliar |
| `panel_only` | ninguno (la función vive en el panel web) | `null` | `false` |

- **Dónde se publica** (aditivo, snake_case): `data.onboarding_mode` en `GET /users/:userId/post-registration/status` (propietario y vista administrativa), en la respuesta de `POST /auth/login`, en la de `POST /auth/oauth/:provider/token` y en `GET /auth/me`. Una app anterior que lo ignora se comporta como antes.
- **`complete` honesto**: `post_register_complete` es siempre el valor de `users_pr.complete`. En `club_exempt` pasa a `true` por una reconciliación idempotente (`UPDATE ... WHERE complete = false AND profile_picture_complete AND personal_info_complete`) que corre al leer el estado, en el login y tras los pasos 1 y 2 (también tras una anulación administrativa). Cuando cambia, se invalida el caché de autorización y el de «actuar en nombre de». `complete` nunca se revoca: cancelar la solicitud de membresía de un `club_exempt` solo reinicia `club_selection_complete` y la asignación activa.
- **`panel_only`**: los pasos 1 y 2 no marcan `complete`. El paso 3 y «solo soy tutor» siguen permitidos: unirse a un club luego mueve la cuenta al modo `club`. Un tutor conserva `/family/**` («Mi familia»).
- La app no infiere el modo: lo lee del servidor (ver «App Movil»).

### Invitación de cuentas creadas desde el panel

- **Token**: identificador `admin-invitation:{userId}`, vigencia de 7 días (el restablecimiento de contraseña sigue en 1 hora). Reemitir invalida el anterior. Plantilla de correo propia en es, en, fr y pt-BR. Enlace: `{ADMIN_PANEL_URL}/reset-password?token=…&mode=invitation`. Sin `EMAIL_ENABLED=true` o sin `ADMIN_PANEL_URL` no se escribe nada y el alta responde igual con `invite_email_sent: false`.
- **Aceptar**: `POST /api/v1/auth/invitation/accept`, pública, cuerpo `{ token, password }` (`ResetPasswordDto`), throttle 5/min. En una transacción fija la contraseña, marca `email_verified` y borra el token; revoca las sesiones y no emite sesión ni JWT (el cliente inicia sesión). Token inválido → 400 `AUTH_INVITATION_TOKEN_INVALID`; vencido → 400 `AUTH_INVITATION_TOKEN_EXPIRED`. Una cuenta desactivada recibe `AUTH_INVITATION_TOKEN_INVALID` y no se escribe nada.
- **Reenviar**: `POST /api/v1/admin/users/:userId/invitation` (`USER_MANAGEMENT_ROLES` + `users:create`, throttle 10/hora por actor). Orden de errores: 404 → 403 → 400 `ADMIN_USER_INVITATION_NOT_APPLICABLE` (cuenta inactiva o sin correo) → 409 `ADMIN_USER_INVITATION_ALREADY_ACCEPTED` → 429 `ADMIN_USER_INVITATION_COOLDOWN` (60 s por usuario) → 503 `ADMIN_USER_INVITATION_UNAVAILABLE` (correo deshabilitado).
- **Cuenta activada** = `email_verified` o una fila `account` no credencial (social). `GET /admin/users/:userId` devuelve `invitation_pending`: `true` solo para una cuenta activa, con correo, no activada.
- **Territorio**: desde backend #705 el alta (formulario y carga masiva) solo coloca al usuario nuevo dentro del territorio de quien lo crea: rol de División, en una Unión de su División; rol de Unión, en su Unión; rol de Campo local, en su Campo. Fuera de eso, 403 `ADMIN_USER_TERRITORY_OUT_OF_SCOPE` (en la carga masiva, `TERRITORY_OUT_OF_SCOPE` por fila); país, Unión y Campo que no coinciden, 400 (`TERRITORY_INVALID` por fila). Solo `super-admin` crea sin territorio. Detalle en `docs/api/SECURITY-GUIDE.md`, «Alta de usuarios dentro del territorio».
- **Pastor**: el alta exige `local_field_id` (`ROLES_REQUIRING_LOCAL_FIELD = [pastor]`): 400 `ADMIN_USER_LOCAL_FIELD_REQUIRED`; en la carga masiva, `LOCAL_FIELD_REQUIRED` por fila (la plantilla trae la columna `requiere_campo_local`). El backend publica la lista en `GET /auth/me` → `authorization.local_field_required_roles`. La fila `users_pr` se crea dentro de la transacción de alta.
- **Alcance del pastor sobre usuarios** (2026-12-04): el pastor ya no ve ni gestiona a los usuarios de su Campo local de origen. Su alcance sobre un usuario destino y `GET /admin/users` son los clubes de los distritos que atiende (`district_investiture_pastors` activas, mientras puede autorizar): el destino debe tener una asignación activa en uno de esos clubes. Sin distritos servidos, 403 `ADMIN_USER_SCOPE_MISSING`. Es la misma regla del detalle de club en solo lectura.
- **`admin` y `assistant-admin`** (2026-12-04): quedan en su territorio ancla (Unión, si no Campo local, si no División) y fallan cerrado sin él; solo `super-admin` es nacional. `assistant-admin` comparte el nivel de `admin` en la asignación de roles (`assignable_global_roles`, capability `users.create_in_scope`): crea todo lo que está por debajo de `admin`, nunca `admin`. Ver [SECURITY-GUIDE.md](../api/SECURITY-GUIDE.md).

### Sacdia Admin nativo (contrato aprobado; aún no expuesto en runtime)

- La futura fachada `/api/v1/auth/admin/*` será aditiva; no modificará los contratos ni el comportamiento de `/auth/*` legacy.
- Antes de crear sesión, firmar JWT o consultar TOTP, `validateCredentials` valida las credenciales sin efectos laterales. Luego, `AdminEligibilityService` ejecuta una consulta fresca y fail-closed: solo una cuenta con `active === true` y la capacidad `admin_panel.access` (la misma compuerta del panel web) puede continuar; usuario ausente o cualquier otro estado niegan el acceso. Decisión 2026-12-07: una sola compuerta para panel web e iOS; reemplaza la de `access_panel === true` (integrado en `development` el 2026-12-07, sacdia-admin#333).
- El login no contará roles GLOBAL ni asignaciones de club para decidir acceso a la superficie. Después de autenticar, cada operación seguirá exigiendo permiso RBAC y scope backend.
- La denegación de eligibility usará `AUTH_PANEL_ACCESS_DENIED` con HTTP 403, sin revelar qué bandera falló. Los errores de base de datos se propagarán y nunca habilitarán acceso.
- En la rama backend `codex/sacdia-admin-ios-auth`, hasta `ee84d2d`, están implementados `validateCredentials`, eligibility, metadata/transacción de sesión, `AdminSessionService`, JWT admin HS256 de 15 minutos, validación stateful por request, finalización transaccional AAL2, mapeo privado de errores canónicos y emisión/persistencia hash-only del challenge MFA pre-auth.
- El access token canónico usa `iss='https://api.sacdia.app'`, `aud='sacdia-admin-api'`, `surface='admin'`, `client_type='ios'`, `sid`, `jti`, `aal`, `amr` y `mfa_pending=false`, sin email. `aal1` exige `amr=['pwd']`; `aal2`, `amr=['pwd','otp']`. `iat`, `exp` y la expiración pública derivan del mismo segundo epoch. La sesión interna usa ventana de 7 días y expiración absoluta de 30 días.
- El token pre-auth MFA usa `iss='https://api.sacdia.app'`, `aud='sacdia-admin-mfa'`, `purpose='mfa'`, `mfa_pending=true`, `aal='aal1'` y `amr=['pwd']`; dura 5 minutos y solo su hash SHA-256 queda persistido. Su emisión todavía es privada.
- En esa rama, la revocación se valida contra base de datos en cada request, el parser Bearer de Passport se comparte con la comprobación de blacklist y una caída de la autoridad de sesión falla segura con HTTP 503. `JwtStrategy` conserva intactos los tokens legacy sin `surface` y valida manualmente solo `surface='admin'`. Los providers administrativos permanecen privados en `AuthModule`.
- Desde `c09a600` hasta `ee84d2d`, inclusive, solo están implementados el schema, la migración y las pruebas estáticas de persistencia refresh D1: token vigente hash-only, historial, campos de recibo con TTL exacto de 60 segundos, alta/backfill de `idle_expires_at` acotado por `absolute_expires_at` y sentinel Better Auth `admin-disabled:<session_id>`. La política runtime diseñada de idle 7 días/absoluto 30 días es preexistente; D1c deberá adoptarla y escribirla. No existe writer, cifrado en ejecución ni servicio de rotación.
- D1c mantiene como contrato futuro refresh opacos de 256 bits solo después de completar MFA/AAL2, `generation` monotónica, historial hasta la expiración absoluta, reuse que revoca familia + `sid`, `Idempotency-Key` UUID y recibos AES-256-GCM con keyring separado. D2 debe excluir sesiones/tokens administrativos de endpoints legacy Better Auth y nunca aceptar credenciales legacy en el flujo admin; el sentinel aislado no alcanza.
- No existe endpoint `/api/v1/auth/admin/*`, la migración no está desplegada ni verificada y ningún controller nuevo está publicado. La finalización MFA es un servicio privado y refresh sigue sin runtime; el contrato de tokens legacy permanece intacto y la fachada no debe documentarse como live.

## Gaps y pendientes

- **OAuth en app desalineado**: la app inicia Google y Apple con `GET /auth/oauth/google` y `GET /auth/oauth/apple` (`sacdia-app/lib/features/auth/data/datasources/auth_remote_data_source.dart`), pero el backend expone esas rutas como `POST` (`src/auth/oauth.controller.ts`)
- **Admin sin UI MFA/OAuth/sesiones**: El panel admin implementa login/logout y refresh automatico, pero no tiene pantallas propias para MFA, OAuth ni gestion de sesiones.
- **Semantica legacy de approval**: `PATCH /admin/users/:userId/approval` existe en backend por compatibilidad; el panel admin ya no lo consume ni muestra «Revisión administrativa» en el detalle de usuario.
- **Admin approval endpoints**: `PATCH /admin/users/:userId/approval` y `PATCH /admin/users/:userId` estan verificados en ENDPOINTS-LIVE-REFERENCE (`src/admin/admin-users.controller.ts`). El panel solo usa el PATCH generico para flags de acceso/activo, y solo lo expone en Accesos a actores `admin` / `super-admin`.
- **Límites conocidos del modo de ingreso**: (a) una cuenta `panel_only` sin dependientes no puede dar de alta a su primer dependiente desde la app (solo un tutor existente conserva «Mi familia»); (b) las cuentas creadas desde el panel antes de este cambio que nunca verificaron el correo aparecen con `invitation_pending: true` y se pueden reinvitar.
- **`access_app` no es un control de acceso**: ni el login, ni la estrategia JWT, ni `/auth/me` leen `users.access_app`, y el backend no puede distinguir la app del panel de forma fiable. Decisión (2026-12-07, R5-05): el panel deja de ofrecer el interruptor y la fila «Acceso a la app»; la columna y el campo de `PATCH /admin/users/:userId` siguen sin efecto. Para sacar a alguien se usa `active = false`; para una cuenta que solo usa el panel, `onboarding_mode = panel_only`. Integrado en `development` el 2026-12-07 (sacdia-admin#332).
- **`access_panel` tampoco es un control de acceso**: el login del panel y `requireAdminUser()` piden `admin_panel.access` (rol global distinto de `user`); `users.access_panel` solo lo lee el resolvedor de cuentas sin fecha de nacimiento (ver «Edad desconocida» en `ENDPOINTS-LIVE-REFERENCE.md`). Decisión (2026-12-07): una sola compuerta para el panel web y el futuro admin iOS, y el panel deja de ofrecer el interruptor «Panel administrativo» y la fila «Acceso al panel». La columna se conserva. Integrado en `development` el 2026-12-07 (sacdia-admin#333).
- **Banderas de revision pendientes de formalizar**: menor sin tutor legal, nombre + fecha de nacimiento identicos a otro usuario, y nombres ofensivos.

## Prioridad y siguiente accion

- **Prioridad**: Alta para alinear UI/docs/backend con el modelo de revision por excepcion y membresia activa como gate operativo
- **Siguiente accion**: formalizar banderas de revision por excepcion y verificar end-to-end el flujo de membresia pendiente con backend + app.
