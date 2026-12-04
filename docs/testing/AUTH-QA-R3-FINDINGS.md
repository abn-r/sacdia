# Ronda 3 (simulador) — autenticación, app móvil

**Fecha**: 2026-12-03 · **Dispositivo**: iPhone 17 Pro (simulador iOS) · **Backend**: local (`localhost:3000`, rama `development`) · **Base**: `AUTH-SCENARIOS-QA.md`, `AUTH-QA-R1-FINDINGS.md`, `AUTH-QA-R2-FINDINGS.md`
**Método**: escenarios del bloque 1 (los que el simulador permite) ejecutados en la app; donde la UI no llega, verificación por API contra el backend local.

Rutas: `app/` = `sacdia-app/`, `be/` = `sacdia-backend/`.

Cuentas usadas (todas de prueba): `qa.r3.post@sacdia.test` (Mateo Herrera, adulto nuevo), `qa.b6.edad@sacdia.test` (registro rechazado por edad), `qa.c4.lock@sacdia.test` (bloqueo de login), `qa.tutor.1103@sacdia.com` (tutor sin club con Mateo, Sofía y Valeria; en H1 se creó el menor desechable «Tomas Herrera», revocado en H7 y hoy congelado).

## Resultados

| ID | Escenario | Resultado | Nota |
|---|---|---|---|
| A2 | Relanzar sin sesión | ✅ | Login directo, sin carrusel |
| A5 | Idiomas | ✅ | es, en, fr y pt-BR; alemán (no soportado) cae a español (`fallbackLocale: es`, `app/lib/main.dart:267`) |
| B6 | Registro con edad bajo el mínimo y reintento | ✅ | 422 `AUTH_REGISTRATION_AGE_BELOW_MINIMUM`; reintento con fecha adulta y mayúsculas distintas sigue en 422; la UI muestra el aviso con solo «Volver» |
| C4 | Bloqueo por intentos | ✅ | 1.er fallo: «Correo, usuario o contraseña incorrectos.»; throttle 429: «Demasiados intentos. Espera un momento…»; bloqueo `AUTH_LOGIN_LOCKED`: «…Inténtalo de nuevo en 14 min.» |
| C9 | Cancelar Apple | ⚠️ entorno | Simulador sin Apple ID: «Cerrar» devuelve error 1000, no `canceled`; la app muestra «No se pudo iniciar sesión con Apple. Intenta de nuevo.» El caso `canceled` → sin banner está en código (`app/lib/core/auth/social_auth_client.dart:137`). Repetir en dispositivo |
| E2 | Matar la app a mitad del post-registro | ✅ | Retoma en «2 de 3» con el paso 1 marcado |
| E3 | Volver al paso 2 | ✅ | Género, nacimiento, bautismo, fecha de bautismo y tipo de sangre precargados |
| E4 | Cancelar solicitud pendiente y elegir otro club | ❌ | Ver R3-01 |
| E5 | Solicitud duplicada (409) | ✅ API | Otro club del mismo tipo con solicitud pendiente: 409 `POST_REG_DUPLICATE_MEMBERSHIP`, «Ya tienes una membresía activa o pendiente en un club del mismo tipo». Mismo club: 200 idempotente (devuelve la asignación existente). La app muestra el mensaje del servidor (`post_registration_flow_providers.dart:139-147`). No alcanzable en la UI por R3-01 |
| F3 | Sesión revocada desde otro dispositivo | ✅ | `DELETE /auth/sessions` desde API; la siguiente petición de la app lleva al login. Confirma que R1-05 ya está corregido (lista negra por `sid`, `be/src/auth/strategies/jwt.strategy.ts:277-292`). Sin aviso de por qué se cerró la sesión |
| G3 | Cerrar sesión con biometría activa | ✅ | El login siguiente no pide Face ID y el interruptor «Desbloqueo con huella o rostro» queda apagado |
| G4 | Biometría actuando por un menor | ✅ con hallazgo | Seguridad muestra solo el interruptor biométrico (contraseña y sesiones ocultas). Tras más de 5 min en segundo plano, la app pide Face ID también actuando; un fallo deja la pantalla bloqueada. Ver R3-02 |
| H1 | Añadir menor (paso 0) | ✅ | Alta de «Tomas Herrera» (6 años, padre, declaración y términos). Cambia solo a su perfil y abre el post-registro con «Viendo como Tomas» |
| H2 | Post-registro del menor en tercera persona | ✅ | Paso 1 «Sube una foto de Tomas»; paso 2 «Cuéntanos sobre Tomas», «¿Está bautizado(a) Tomas?». Paso 3 y pantalla pendiente con variante `_acting` en código («Elige el club de {name}», `app/assets/translations/es.json:1413`) |
| H7 | Tutoría revocada mientras se actúa | ✅ | `POST /guardianships/:id/revoke` (`guardian_left`) → `consent_status: revoked`, menor `frozen`. La siguiente petición de la app sale de actuar, vuelve al inicio del tutor y avisa «Ya no tienes acceso a este perfil. Volviste a tu propio perfil.» |
| H11 | Menor sin consentimiento verificado | ✅ API | Valeria (consentimiento pendiente): el detalle muestra «Acceso propio» deshabilitado con explicación. Actuando, `POST /users/:id/honors` → 403 `ACTING_FOR_SCOPE_DENIED` (`GUARDIAN_PENDING_SCOPES` no incluye clases, especialidades ni evidencias, `be/src/auth/acting-for/auth-principal.ts:85`); la lectura sí responde. En la UI no llega a clases porque su post-registro sigue pendiente |
| H14 | Eliminar cuenta del tutor con menores | ✅ con hallazgo | Antes de pedir la contraseña muestra la hoja con el destino de cada menor (`club_custody` para los 3, según `GET /guardianships/me/deletion-impact`). No se confirmó. Ver R3-03 |
| F8 | Cambio de contexto de club o sección | ⏸️ | No probado: hace falta una cuenta con varias asignaciones |
| A4, B9, C5 | Sin red | ⏸️ | No probados: cortar la red exige detener el backend local (de otro proceso) o Network Link Conditioner |

## Estado de los fixes

Corregidos en `sacdia-app` (PR #320, integrado en `development` el 2026-12-04) y verificados en el simulador el 2026-12-03:

| Hallazgo | Verificación |
|---|---|
| R3-01 | Con solicitud pendiente, el inicio muestra «Cancelar solicitud» bajo «Ir a mi perfil»; confirmar lleva al paso 3 («Encuentra tu club») y `/auth/me` queda sin asignación y con `post_register_complete = false`. Oculto al actuar por un menor (test) |
| R3-02 | Actuando por Mateo, tras más de 5 min en segundo plano el bloqueo tapa toda la pantalla, sin banner, también tras un Face ID fallido. Al desbloquear sigue «Viendo como Mateo» |
| R3-03 | La hoja de borrar cuenta dice «El club se hará cargo de {nombre} mientras tanto.» para los 3 menores. No se confirmó |

## Re-verificación de fallos de R1 y R2 (2026-12-04)

Escenarios que fallaron antes, repetidos en el simulador con `development` tras los PR #315, #316, #318, #319 y #320.

| ID | Hallazgo | Resultado | Nota |
|---|---|---|---|
| A1 | R1-01 | ✅ (R2) | No repetido: reinstalar corta la sesión `flutter run`. Verificado en R2 tras #316 |
| B1 | R1-15 | ✅ | «Apellido materno (opcional)»; con el materno vacío solo falta «aceptar los términos»; «Cuenta creada.» y post-registro «1 de 3» (`qa.r4.b1@sacdia.test`, Lucas Navarro) |
| C6 | R1-02 | ✅ | Login con el correo en mayúsculas y minúsculas mezcladas entra |
| C7 | R1-04 | ⏸️ entorno | Sin client ID de Google en local (`ios/Runner/Info.plist` con `GIDClientID` de ejemplo). Repetir en dispositivo o con IDs reales |
| F4 | R1-05 | ✅ | «Cerrar las otras 20 sesiones» → «Se cerraron 20 sesiones»; el token de otra sesión recibe 401 `GUARD_JWT_UNAUTHORIZED`; la app sigue dentro |
| F5 | R1-17, R1-18 | ✅ | Contraseña actual mal: «La contraseña actual es incorrecta.» Cambio correcto: login con «Tu contraseña cambió. Inicia sesión de nuevo.»; por API la vieja da 401 y la nueva 200 |
| G2 | R1-06 | ✅ | «Iniciar sesión con contraseña» siempre visible (deshabilitado mientras autentica); tras un Face ID fallido y «Cancelar» lleva al login |
| H3 | — | ✅ | Cambiar a Mateo muestra «Viendo como Mateo» y su inicio completo |
| H5 | R1-12 | ❌ → ✅ corregido | Ver R4-01 |

### R4-01 — inicio del tutor en blanco al volver desde el Perfil del menor (Media)
- Pasos: actuar por Mateo → pestaña Perfil → «Volver a mi perfil». El inicio del tutor queda en blanco (solo la barra inferior); se arregla al cambiar de pestaña.
- Log: `Multiple widgets used the same GlobalKey` con `[LabeledGlobalKey<StatefulNavigationShellState>]` bajo dos `KeyedSubtree`.
- Causa probable: la cáscara pasa de 4 pestañas (miembro) a 2 (tutor sin club) y se vuelve a montar en el mismo frame (`app/lib/core/config/router.dart`, `_MainShell` ~l. 654; el comentario de ~l. 297-303 ya describe el choque de claves). R2 solo lo probó volviendo desde Inicio, donde no se reproduce.
- R1-12 estaba marcado «no reproducible» en R2 porque depende de tiempos: el test reproduce el fallo cuando `/auth/me` del tutor responde en menos de ~150 ms, y pasa cuando tarda más.
- Causa real: al salir de «actuar por» el auth queda en carga y el router manda a splash (`sharedAxisPage`, con animación). La cáscara saliente sigue montada debajo mientras splash entra. Si el tutor carga antes de que acabe esa animación, el router vuelve a la cáscara y las dos comparten la GlobalKey del `StatefulNavigationShell`.
- **Fix** (`sacdia-app` PR #321, integrado en `development` el 2026-12-04; el CI de `development` vuelve a verde, que estaba roto desde #320 por 3 tests con el texto de custodia anterior): splash con `NoTransitionPage` (`app/lib/core/config/router.dart`), así la cáscara saliente se desmonta sin esperar ninguna animación. Test `app/test/core/config/router_exit_acting_from_profile_test.dart` (router real; el tutor responde a los 0, 16, 50 y 150 ms). Falla sin el fix y pasa con él; los 322 tests de `test/core/config` pasan.
- Verificado en el simulador: actuar por Mateo → Perfil → «Volver a mi perfil», dos veces. El inicio del tutor se ve completo y el log no tiene errores.

### Notas de la re-verificación
- La contraseña del tutor `qa.tutor.1103@sacdia.com` cambió en F5 (la anterior no cumple el mínimo de 12). La nueva está en el scratchpad de la sesión, no en el repo.
- Tras F4, el detalle de la sesión «Actual» mostró «Último uso hace 15 horas · inicio 3 dic 17:11» justo después de un login nuevo. Puede ser otra fila o una marca de tiempo mal tomada. Sin investigar.

## Hallazgos

### R3-01 — la solicitud pendiente no se puede cancelar desde la app (Media)
- Tras «Finalizar» en el paso 3 el inicio muestra «Solicitud enviada» (`_PendingMembershipDashboardState`, `app/lib/features/dashboard/presentation/views/dashboard_view.dart:312`) con solo «Ir a mi perfil». Perfil tampoco ofrece cancelar.
- El botón «Cancelar solicitud» existe en `MembershipStatusBanner` (`app/lib/features/dashboard/presentation/widgets/membership_status_banner.dart:137`), pero ese banner solo se monta en las composiciones con dashboard (`dashboard_view.dart:209`). Con una solicitud nueva el dashboard es nulo y se usa la pantalla pendiente (`dashboard_view.dart:92-105`), que no lo incluye.
- Backend correcto: `POST /users/:id/post-registration/membership-request/cancel` → 200, borra la asignación y deja `post_register_complete = false`; al relanzar, la app abre el paso 3 («Encuentra tu club»).
- Efecto: quien eligió mal el club queda esperando al director; si intenta otro club del mismo tipo recibe 409 (E5).
- **Fix**: montar la acción «Cancelar solicitud» (misma lógica `_cancelPendingRequest`) en `_PendingMembershipDashboardState` cuando no se actúa por un menor y `routeAccess.canOpen(postRegistration)`.

### R3-02 — el banner «Viendo como …» queda encima de la pantalla de bloqueo (Baja)
- Con la app bloqueada (`AppLockView`) mientras se actúa por un menor, el banner «Viendo como Mateo · Volver a mi perfil» sigue visible y su enlace funciona sin autenticar: sale de «actuar por» y vuelve al tutor detrás del bloqueo.
- Causa: en `app/lib/main.dart:497` `ActingForBannerHost` envuelve a `BiometricGate`, que pinta el bloqueo como `Stack` sobre su hijo (`app/lib/features/biometric/presentation/widgets/biometric_gate.dart:36`).
- Efecto: muestra el nombre del menor a quien tenga el teléfono bloqueado y permite cambiar de perfil sin biometría. No abre datos (el bloqueo sigue) ni eleva permisos.
- **Fix**: subir `BiometricGate` por encima de `ActingForBannerHost` (y de `FamilyPromptHost` y `SupervisionInfoNoticeHost`, que también pueden pintar sobre el bloqueo), para que el bloqueo tape todo.

### R3-03 — el aviso de borrar cuenta invierte quién queda a cargo (Baja, texto)
- `family.outcome.club_custody` en español: «El club quedará a cargo de {name} mientras tanto.» (`app/assets/translations/es.json:7070`). Se lee como que el menor se hace cargo del club, al revés de lo que se quiere decir (el club se hace cargo del menor).
- en, fr y pt-BR lo dicen bien («The club will take charge of {name}…», «Le club prendra {name} en charge…», «O clube ficará responsável por {name}…»).
- **Fix**: «El club se hará cargo de {name} mientras tanto.» (un primer intento, «{name} quedará a cargo del club…», seguía siendo ambiguo en pantalla)

### Observaciones (sin bug)
- `xcrun simctl pbcopy` no conserva UTF-8 («Lucía» → «Luc√≠a»): artefacto de la herramienta, no de la app.
- Catálogo de clubes de prueba con dos «QA R8 Club Importado» (ids 18 y 19): datos de prueba duplicados.
- Tras F3 la app vuelve al login sin explicar que la sesión se cerró en otro dispositivo. Mejora opcional.
- La acción `text` del simulador no escribe en los campos de Flutter: pegar con pulsación larga.
- El tutor sin club ve la sección «MI CLUB» en Ajustes con solo «Mi familia». El título no encaja para quien no tiene club. Mejora opcional.
