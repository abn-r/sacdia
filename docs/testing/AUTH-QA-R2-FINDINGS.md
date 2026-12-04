# Ronda 2 (con código) — autenticación, app móvil

**Fecha**: 2026-12-03 · **Repos**: sacdia-app y sacdia-backend en `development` (lectura de código) · **Base**: hallazgos de `AUTH-QA-R1-FINDINGS.md`
**Método**: revisión de código con evidencia `file:line` y pruebas puntuales por API en el backend local. Sin acceso directo a la base, así que el enlace de recuperación (D3/D4) se revisó solo en código.

Rutas: `app/` = `sacdia-app/`, `be/` = `sacdia-backend/`.

## Resumen

| Veredicto | Hallazgos |
|---|---|
| Bug confirmado, alta | R1-01, R1-02, R1-05 |
| Bug confirmado, media | R1-06 (parcial), R1-15, R1-17, R1-19, R2-01 (reset con mayúsculas), R2-02 (sin rebloqueo) (reset con mayúsculas) |
| Bug confirmado, baja | R1-07, R1-08, R1-16, R1-18, R1-20 (mensaje), R1-21, R1-22, R1-23 (parcial) |
| Intencional / correcto | R1-04 (por configuración), R1-09, R1-14, R1-25, K1 «Tutor principal», N1 |
| Sin causa en código | R1-03, R1-11, R1-12 → reproducir con logs |

## Hallazgos R1 con causa

### R1-01 — sesión sobrevive a reinstalar (Alta) · Bug confirmado
- Tokens en Keychain con `first_unlock_this_device` (`app/lib/core/storage/secure_storage.dart:19-24`, `app/lib/core/auth/app_auth_service.dart:25-30`). El Keychain de iOS no se borra al desinstalar.
- No hay chequeo de primer arranque ni `deleteAll` de secure storage al arrancar (`deleteAll` existe en `secure_storage.dart:47`, sin uso en el arranque).
- **Fix**: bandera en SharedPreferences (se borra al desinstalar); si falta al arrancar → `secureStorage.deleteAll()` y escribir la bandera.

### R1-02 — login sensible a mayúsculas (Alta) · Bug confirmado en backend y app
**Estado**: integrado en `development` el 2026-12-03 (sacdia-backend PR #702, sacdia-app PR #315). Falta aplicar la migración en cada rama de Neon. Helper `normalizeEmail` en el backend (DTO de login, registro, recuperación, alta admin, login supervisado; servicios de BetterAuth, verificación, social, liberación y adult-claim) y en la app (datasources de login, registro, recuperación, liberación, adult-claim y login supervisado). Migración `prisma/migrations/20261203100000_normalize_user_emails` sin aplicar: aborta si dos cuentas chocan en minúsculas. Probado por API: `Director-Club@SACDIA.com` y `  COUNSELOR@sacdia.com ` → 200.
- Backend: `findUserForLogin` busca `findUnique({ email: trimmed })` sin `toLowerCase` (`be/src/better-auth/better-auth.service.ts:493`). El registro guarda el correo tal cual (`:437,451`; `RegisterDto` solo `@IsEmail`, `be/src/auth/dto/register.dto.ts:37`). El handle de menor sí se pasa a minúsculas (`:496`).
- App: solo `.trim()` (`app/lib/features/auth/presentation/views/login_view.dart:130`, `register_view.dart:221`).
- **R2-01 (Media, nuevo)**: mismo problema en recuperación. `resetPasswordForEmail` busca con `findUnique({ email })` (`better-auth.service.ts:964`): con mayúsculas responde 200 neutro y no envía correo. El usuario cree que se envió.
- **Fix**: normalizar `trim().toLowerCase()` en el backend (registro, login, reset) y migrar los correos guardados con mayúsculas antes (choque de `@unique` posible). La app puede normalizar también, solo si el valor lleva `@`.

### R1-05 — access token vive tras revocar sesión (Media-Alta) · Bug confirmado
- `revokeAllOtherSessions` solo borra filas de `session` (`be/src/auth/sessions.service.ts:218-230`); no pone nada en la lista negra.
- `JwtStrategy.validate` comprueba `sid` contra `session` solo para menores supervisados (`be/src/auth/strategies/jwt.strategy.ts:443-455`) y en modo degradado sin Redis. Un adulto conserva el JWT hasta su TTL de 8 h (`be/src/better-auth/better-auth.module.ts:49`).
- Contraste: el cambio y la recuperación de contraseña sí meten en lista negra todos los JWT del usuario (`be/src/auth/auth.service.ts:1059,1094-1100`, `:969-970`).
- **Fix**: comprobar `sid` contra `session` para todo principal (con caché corta), o meter el `sid` revocado en la lista negra al cerrar sesiones.

### R1-06 / G2 — pantalla de bloqueo sin salida (Media) · Bug parcial
- El fallback existe: «Iniciar sesión con contraseña» (hace `signOut`), pero solo tras 3 fallos (`_showPasswordFallback = _failedAttempts >= _maxAttempts`, `app/lib/features/biometric/presentation/views/app_lock_view.dart:59`). Con 1-2 intentos solo se ve «Autenticar».
- `biometricOnly: false` (`biometric_repository_impl.dart:96`): el código del dispositivo sirve como alternativa; un teléfono sin código depende del contador.
- **Fix**: mostrar siempre «Cerrar sesión» o «Entrar con contraseña» como acción secundaria.

### R2-02 — no vuelve a bloquear al regresar de segundo plano (Media) · Confirmado, diseño a decidir
- `unlocked` vive solo en memoria y únicamente se pone en falso en el arranque en frío (`biometric_provider.dart:31-46`); `didChangeAppLifecycleState` (`app/lib/main.dart:371-393`) no bloquea al reanudar. El docstring de `biometric_gate.dart:8-10` lo declara así.
- **Decisión de producto**: con «protección biométrica» activa, lo esperable es bloquear al volver tras un periodo de gracia (p. ej. 1-5 min). Hoy un teléfono desbloqueado y dejado abierto no pide nada.

### R1-07 — biometría nueva no se detecta (Baja) · Bug confirmado
- `biometricCapabilityProvider` es un `FutureProvider` sin `autoDispose` que nunca se invalida (`biometric_provider.dart:23`). **Fix**: `autoDispose` o `ref.invalidate` al reanudar / abrir Seguridad.

### R1-03 — «Error de conexión» con correo mal formado (Media) · Bug confirmado (simulador)
- Causa real (2026-12-03, simulador con `a@@b.com`): `ErrorInterceptor` asigna `responseData['message']` a un `String`; con `VALIDATION_FAILED` es una lista, así que lanza `TypeError` dentro de `onError`. Dio lo convierte en un `DioException` sin `response` y el datasource lo reporta como red caída. Afecta a todo 400 de validación en la app.
- Lectura anterior (sin causa): El 400 conserva `response`, así que el datasource lanza `AuthException` (`auth_remote_data_source.dart:549-566`), no `ConnectionException`. Como `message` de `VALIDATION_FAILED` es un arreglo, cae a `common.error_network` («Sin conexión con el servidor.»), y la pantalla usa `userErrorMessage`, que sin la clave `errors.validation_failed` devuelve «Error al iniciar sesión».
- No coincide con lo visto en R1. Reproducir con logs. Hueco real en cualquier caso: falta mapear `VALIDATION_FAILED` (`errors.validation_failed` no existe en `es.json`).

### R1-15 — apellido materno obligatorio en silencio (Media) · Bug confirmado
- `_isButtonEnabled` exige `_maternalController.text.isNotEmpty` (`app/lib/features/auth/presentation/views/register_view.dart:127-143`) y el validador es `validateRequired` (`:384-386`). El botón se deshabilita sin decir por qué.
- Agravantes: la regex del correo `^[\w\-.]+@([\w\-]+\.)+[\w\-]{2,4}$` rechaza TLD de más de 4 letras (`.services`, `.digital`) y se evalúa sin `trim`; un espacio final también apaga el botón en silencio.
- **Fix**: materno opcional (si el negocio lo permite), botón habilitado y validación al enviar con mensaje por campo, regex con TLD `{2,}` y `trim`.

### R1-16 — aviso de correo duplicado persiste (Baja) · Bug confirmado
- `_serverError` solo se limpia en `_signUp` (`register_view.dart:216`); los listeners solo llaman `_validateFields` (`:107-113`). **Fix**: limpiarlo al editar el correo.

### R1-17 — contraseña actual incorrecta sin mensaje claro (Baja) · Bug confirmado en ambos lados
- Backend: `verifyUserPassword` lanza 401 `AUTH_INVALID_CREDENTIALS` (`be/src/better-auth/better-auth.service.ts:1404-1411`), el mismo código que un login fallido. Existe `AUTH_INVALID_PASSWORD` pero solo lo usa el borrado de cuenta.
- App: `updatePassword` convierte todo `DioException` en `AuthException(message: e.message ?? 'errors.update_password')` y pierde `errorCode` (`auth_remote_data_source.dart:765-768`).
- **Riesgo**: `AuthInterceptor` solo exime de refresh/cierre a `AUTH_INVALID_PASSWORD` y `AUTH_INVALID_TOKEN` (`auth_interceptor.dart:459-462`). Un 401 `AUTH_INVALID_CREDENTIALS` en este endpoint puede disparar el refresh. Verificar que no saque al usuario.
- **Fix**: backend lanza `AUTH_INVALID_PASSWORD`; app propaga `errorCode` y lo traduce.

### R1-18 — sale al login sin aviso tras cambiar contraseña (Baja) · Causa probable
- El backend revoca todas las sesiones, incluida la actual, y mete los JWT en la lista negra (`be/src/auth/auth.service.ts:1058-1059`): es deliberado.
- La app, tras el éxito, llama `getCurrentUser()` con el token ya revocado (`auth_remote_data_source.dart:~758`) → 401 → refresh falla → `onAuthExpired` → login sin mensaje.
- **Fix**: tras el éxito, cerrar sesión local de forma explícita con un aviso «Tu contraseña cambió. Inicia sesión de nuevo.» (o que el backend devuelva una sesión nueva).

### R1-08 — «Ya puedes iniciar sesión» estando dentro (Baja) · Bug confirmado
- `auth.register_success` (`es.json:374`) se muestra en `register_view.dart:247-248`, pero `signUp` guarda los tokens y deja la sesión iniciada (`auth_remote_data_source.dart:612-637`). **Fix**: texto «Cuenta creada».

### R1-19 — «Inscrito» con solicitud pendiente (Media) · Bug confirmado
- `ClubMemberModel.fromJson` usa `is_enrolled ?? enrolled ?? true` (`app/lib/features/members/data/models/club_member_model.dart:107`). El detalle del solicitante no trae el campo y el valor por defecto pinta «Inscrito». **Fix**: por defecto `false`, o tomar el estado de la solicitud.

### R1-20 — salud del solicitante «Error al cargar» (Media → Baja) · Backend intencional, mensaje de la app es el bug
- El backend niega salud a quien no es miembro activo: `canReadSectionMemberSensitiveSubresource` exige estado `['active']` (`be/src/common/authorization/section-member-access.ts:121-150`) → 403. Es correcto por privacidad.
- La app muestra el genérico «Error al cargar» con «Reintentar» (`member_profile_view.dart:692-695`), que nunca funcionará. **Fix**: en 403 ocultar las secciones o decir «Disponible cuando se apruebe la solicitud».

### R1-21 — «quedó registrado» (Baja, copy) · Bug confirmado
- `members.create_minor.created_toast` (`es.json:3329`), usado en `create_minor_view.dart:145`. **Fix**: «Se registró a {name}…».

### R1-22 / R1-23 — opciones de Ajustes fuera de contexto (Baja) · Bug confirmado
- «Mi credencial» es incondicional (`app/lib/features/profile/presentation/views/settings_view.dart:191`).
- «Cambiar de club» solo mira `!teen && canUseAccountTools` (`:211`); no mira si actúa ni si tiene club.
- La pestaña «Clases» se muestra a un tutor sin club porque `canAccessClubOperationalSurface` devuelve `true` sin concesión (`authorization_utils.dart:201-205`).
- «Cerrar sesión» actuando: cierra la sesión del tutor. Decisión de producto; sugerencia: ocultarla y dejar solo «Volver a mi perfil».
- **Fix**: `!acting && hasClub` para Mi credencial y Cambiar de club; ocultar Clases a tutor sin club.

### R1-11 / R1-12 — refresco de Mi familia e Inicio en blanco · Sin causa en código
- Simulador (2026-12-03): **no se reproducen**. R1-11: tras canjear un código de segundo tutor la lista pasó de 3 a 4 al instante. R1-12: actuar como Mateo → Perfil → «Volver a mi perfil» deja el Inicio del tutor completo. Se cierran como no reproducibles.
- R1-11: `redeemLinkCode` sí invalida `dependentsProvider` (`family_providers.dart:189-195,305-312`). Reproducir; posible carrera con `refreshCurrentUser`.
- R1-12: no se aisló. Candidato: la rama del shell conserva el estado mientras auth está en carga al salir de actuar (`auth_providers.dart:320-351`, `dashboard_providers.dart:181-185`). Reproducir con logs.

## Confirmados como intencionales o correctos

| ID | Veredicto | Evidencia |
|---|---|---|
| R1-04 | Google solo aparece con `GOOGLE_SERVER_CLIENT_ID` y, en iOS, `GOOGLE_IOS_CLIENT_ID` por `--dart-define` (`app/lib/core/auth/social_auth_client.dart:44-48`). El build de QA no los pasa. Falta documentarlos en `CLAUDE.md` de la app | — |
| R1-09 | Ningún flujo exige `email_verified` (login, canje de tutela ni vínculo de menores). `createUser` guarda `false` (`be/.../better-auth.service.ts:453`). Decisión de producto pendiente | — |
| R1-14 | Verifican consentimiento `director`, `deputy-director`, `secretary`, `secretary-treasurer` de la sección, y `coordinator`/`zone-coordinator`/`general-coordinator` en sus secciones asignadas, solo verificar (`be/prisma/seeds/role-permissions.seed.sql:2345-2373`) | Una sección sin directiva tiene salida por coordinación |
| R1-25 | `counselor` tiene `attendance:manage` y `qr:validate` (`role-permissions.seed.sql:254-255`); la app muestra la opción con ese permiso (`settings_view.dart:145-148`) | — |
| K1 «Tutor principal» | Menor registrado por el director queda bajo custodia del club; el detalle devuelve `display_name = club` con `is_custodian: true` (`be/src/guardianships/guardianships.service.ts:445-452`). Sugerencia: que la app diga «Custodia del club» | — |
| N1 | Borrado lógico + anonimización, sesiones y FCM borrados, JWT a la lista negra (best effort; si Redis falla, el JWT vive hasta 8 h porque la estrategia no mira `users.active`, `be/src/auth/account-deletion.service.ts:302-315`) | Riesgo residual ligado a R1-05 |

## Casos diferidos (resueltos por código)

| ID | Resultado | Evidencia |
|---|---|---|
| D3 / D4 | Token de 1 h, de un solo uso (se borra en la misma transacción), solo vale el último pedido; vencido → 400 `AUTH_PASSWORD_RESET_TOKEN_EXPIRED`. Tras el reset se cierran todas las sesiones y se invalidan los JWT. Límite 3/min al pedir y 5/min al confirmar. **Ojo**: el enlace abre el panel web (`{ADMIN_PANEL_URL}/reset-password?token=`, `better-auth.service.ts:992`); la app no tiene pantalla propia. Validar en QA que el panel acepte a un usuario de app sin acceso al panel | `be/src/better-auth/better-auth.service.ts:964-1070` |
| H9 propio | Quien emitió el código y lo canjea → 403 `GUARDIANSHIP_LINK_CODE_SELF_REDEEM`; no cuenta como intento fallido y el código sigue vivo | `be/src/guardianships/link-codes.service.ts:434-439` |
| H9 ya tutor | 409 `GUARDIANSHIP_ALREADY_GUARDIAN`; la transacción se revierte y el código sobrevive | `link-codes.service.ts:544-546` |
| H9 vencido / reusado | 400 `GUARDIANSHIP_LINK_CODE_INVALID` uniforme; uso único atómico; normaliza mayúsculas, guiones y O→0, I/L→1 | `link-codes.service.ts:416-457`, `link-code.util.ts:29-35` |
| H9 menor canjea | 422 `GUARDIANSHIP_GUARDIAN_NOT_ADULT` | `guardianships.service.ts:136-141` |
| K3 / K5 | Cuatro ojos: no verifica el tutor vigente (`GUARDIANSHIP_GUARDIAN_SELF_VERIFY`) ni, en custodia, quien subió la ficha o creó al menor (`GUARDIANSHIP_CUSTODIAN_SELF_VERIFY`). Coordinación verifica pero no aprueba (`MR_APPROVE_PERMISSION_REQUIRED`) | `be/src/membership-requests/consent-four-eyes.ts`, `membership-requests.controller.ts:354-415` |
| Teen 90 días | Cron diario `40 4 * * *` UTC: avisos días 7, 30 y 83; día 90 se congela (`pending_guardian`) sin fecha de purga; login sigue | `be/src/guardianships/pending-teen-cron.service.ts:50-76` |
| Menor sin cuenta | Solicitud pendiente sin verificar expira a los 30 días; se congela con purga a 90 días | `membership-requests.service.ts:672-683` |
| J1 | QR `sacdia://pair?t=<token>`; el cliente solo filtra formato y el servidor decide validez (10 min, un uso). El teléfono queda en modo `device`; desvincular = cerrar sesión | `app/lib/core/config/device_pair_link.dart:3-31` |

## Logout (revisado)
- Borra una lista explícita de claves de secure storage y SharedPreferences, sin `deleteAll` (`auth_remote_data_source.dart:774-801`, `auth_providers.dart:1869-1888`). Riverpod se limpia con `profileScopedProviders` (`logout_cleanup.dart:57-96`). Sin fuga concreta encontrada; un `deleteAll` en logout cerraría la puerta a claves olvidadas (y también arreglaría parte de R1-01 si se combina con la bandera de instalación).

## Orden sugerido de corrección
1. R1-02 + R2-01 (normalizar correo; afecta login y recuperación de usuarios reales).
2. R1-05 (revocación efectiva de sesiones).
3. R1-01 (limpieza en primera instalación).
4. R1-15 (registro bloqueado en silencio).
5. R1-06 / R2-02 (bloqueo biométrico).
6. R1-17 / R1-18 / R1-19 / R1-20 y copys.

## Estado de las correcciones (2026-12-03)

| Hallazgo | Corrección | Rama | Verificación |
|---|---|---|---|
| R1-02 + R2-01 | Correo en minúsculas en backend y app + migración | Integrado (backend #702, app #315); migración aplicada en development, staging y production | API: mayúsculas → 200 |
| R1-05 | Al revocar una sesión (una, las demás o desde admin) su `sid` va a la lista negra 8 h; `JwtStrategy` rechaza un `sid` revocado para todo principal | Integrado (backend #706) | API: token de la sesión revocada 200 → 401 `GUARD_JWT_UNAUTHORIZED`; la actual sigue en 200 |
| R1-17 | Backend: `AUTH_INVALID_PASSWORD` en update-password. App: propaga `errorCode` y lo traduce | Integrado (backend #706, app #316) | API: 401 `AUTH_INVALID_PASSWORD`, sesión intacta |
| R1-15 | Apellido materno opcional (backend y app); aviso «Completa: …» bajo el botón deshabilitado; validación del correo con TLD largo | Integrado (backend #706, app #316) | Specs y tests de widget |
| R1-01 | Marca de instalación: si falta y SharedPreferences está vacío, se vacía el Keychain antes de leer tokens | Integrado (app #316) | Tests (5); simulador ✅ |
| R1-06 | «Iniciar sesión con contraseña» siempre visible en la pantalla de bloqueo | Integrado (app #316) | Revisión de código |
| R2-02 | Vuelve a pedir biometría al regresar tras 5 min en segundo plano (ignora el propio aviso del sistema) | Integrado (app #316) | Tests (7) |
| R1-07 | La capacidad biométrica se vuelve a leer al reanudar y al abrir Seguridad | Integrado (app #316) | Revisión de código |
| R1-16 | El aviso de correo duplicado se limpia al editar el correo | Integrado (app #316) | Test |
| R1-18 | Tras cambiar la contraseña: cierre de sesión deliberado y aviso «Tu contraseña cambió. Inicia sesión de nuevo.» | Integrado (app #316) | Tests |
| R1-08 | «Cuenta creada.» | Integrado (app #316) | Paridad de traducciones |
| R1-19 | `is_enrolled` por defecto `false`; el perfil usa el estado de la fila abierta | Integrado (app #316) | Tests |
| R1-20 | 403 en salud → «Disponible cuando se apruebe la solicitud», sin reintentar | Integrado (app #316) | Tests (4) |
| R1-21 | «Se registró a {name}…» | Integrado (app #316) | Test |
| R1-22 / R1-23 | «Mi credencial» y «Cambiar de club» ocultos al actuar y sin club; pestaña Clases solo con concesión de club | Integrado (app #316) | Tests de router y ajustes |
| R1-01 (simulador) | Reinstalar (`simctl uninstall` + instalar) abre el carrusel sin sesión; instalar encima conserva la sesión | — | Simulador ✅ |
| R1-03 | `ErrorInterceptor.messageFromResponse`: `message` en lista toma el primero, nunca lanza; nueva clave `errors.validation_failed` (4 idiomas) | Integrado (app #318) | Simulador: antes «Error de conexión»; con el fix «Revisa los datos que escribiste e inténtalo de nuevo.» ✅; tests (11) |
| R1-11, R1-12 | No reproducibles en simulador | — | Simulador |
| R2-03 | Login fallido y luego login correcto: «Error inesperado al verificar sesión» en splash mientras carga el segundo login. Causa: el login fallido deja auth en `AsyncError`; `AppBootstrapNotifier._validateAndRetry` espera `authNotifierProvider.future`, que relanza el error del login, y guarda `AppBootstrapError(unexpected_session_error)` aunque no hay sesión. En el segundo login auth pasa a `AsyncLoading`, el router manda a splash y `SplashView` pinta con `when()` (refresco = valor previo) ese error viejo. Al responder `/auth/me` entra solo; «Reintentar» funciona igual. Fix: el arranque valida el usuario que quede si auth ya resolvió con error (ninguno → «sin sesión»), también si el login falla mientras lo espera; `SplashView` usa `when(skipLoadingOnRefresh: false)` | Integrado (app #319) | Test de regresión (falla sin el fix); simulador: contraseña mala → buena entra directo, sin «Auth future threw» ✅ |
