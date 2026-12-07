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
| F8 | Cambio de contexto de club o sección | ✅ | Ver «Escenarios pendientes» |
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

## Escenarios pendientes (2026-12-04)

| ID | Resultado | Nota |
|---|---|---|
| E11 | ✅ | Lucas (`qa.r4.b1@sacdia.test`) completó el post-registro: foto, «Masculino», contacto de emergencia y ACV · Guías Mayores · Guía Mayor. La app mostró «Solicitud enviada». La directiva aprobó y, al volver, el inicio dice «¡Buenos días, Lucas!» con ACV · Guías Mayores, «Mi clase Guía Mayor» y 4 pestañas |
| M3 | ✅ | Lucas, miembro: el perfil dice «Rol: Miembro»; «Para ti» solo trae Credencial, Especialidades y Recursos; Actividades sin botón de crear. Por API: una sola capacidad y `GET /club-sections/1/membership-requests` responde 403 |
| H8 | ✅ | El tutor emitió «Invitar a otro tutor» para Mateo (hoja «Código de vinculación», vence el 7 dic 2026). Lucas: Ajustes → Mi familia → «Tengo un código», parentesco «Tío», declaración y «Vincular» → «Ya puedes gestionar el perfil de Mateo.» Mi familia lista a Mateo. Por API Mateo tiene 2 tutorías (principal y secundaria). Reusar el código: 400 `GUARDIANSHIP_LINK_CODE_INVALID` (un solo uso) |
| F8 | ✅ | `counselor@sacdia.com` (consejero en ACV Conquistadores y ACV Guías Mayores): el selector junto al club abre «Seleccionar sección»; elegir Conquistadores cambia el encabezado y muestra «Club cambiado correctamente». Tras matar y relanzar la app sigue en Conquistadores |
| E7 | ✅ tras R5-01 | Ver R5-01. Con el fix, `admin@sacdia.com` (`club_exempt`, sin club) hizo «Completar perfil · 1 de 2»: foto de la galería, «Masculino», 15/3/1985 y contacto ficticio «Elena Herrera Ruiz» (Esposa). «Finalizar» lleva al inicio de Coordinación («¡Buenos días, Admin!», «Aún no tienes secciones asignadas») con pestañas Coordinación y Perfil, y el aviso «¿Tienes menores a tu cargo?». Sin bucle |
| C12 | ❌ | Ver R5-02 |
| M4 | ⚠️ parcial | Mismo caso que F8: el cambio de sección funciona, pero la cuenta tiene el mismo cargo en las dos secciones y no se pudo ver que los permisos cambien. Falta una cuenta con cargos distintos por sección |
| F9 | ✅ al volver al frente | Lucas con cargo de consejero; la directiva lo revoca (`DELETE /club-roles/:id`). Al volver al frente la app relee `/auth/me` y quita las acciones del cargo sin cerrar sesión. En primer plano la pantalla queda vieja hasta volver al frente o el push silencioso (que no llega en el simulador). Ver R5-03 |
| E12 | ✅ tras R5-04 | Rechazo verificado en vivo; vencimiento solo por tests. Ver R5-04 |
| C13 | ❌ | Ver R5-05 |
| C15 | ✅ | Corregido (integrado en `development` el 2026-12-07: sacdia-app#325) y verificado en vivo; ver R5-06 |
| E8, E9, E10 | ⏸️ no alcanzable | Con los roles globales actuales nadie cae en `panel_only`: todo rol global distinto de `user` concede `app.clubless_surface`, que gana (modo `club_exempt`). La pantalla de solo panel y su compuerta existen pero ninguna cuenta llega. Decidir si se quita o qué rol debería dar `panel_only` |
| D5, D6 | ⏸️ bloqueado | El token de invitación solo viaja por correo (`/reset-password?token=…&mode=invitation`) y en local no hay correo ni lectura de la base. Repetir en un entorno con correo |
| C14 | ⏸️ | No se borra ninguna cuenta en esta ronda |

Notas:
- En el paso 2 de E11, pegar texto en el nombre del contacto de emergencia no funcionó en el simulador (ni `text` ni mantener y pegar). En E7 sí funcionó: el aviso «Permitir pegar» de iOS a veces aparece tarde y hay que aceptarlo antes de seguir. El contacto ficticio «Elena Herrera» se creó por API (`POST /users/:id/emergency-contacts`) y la lista de la app se refrescó. Revisar en dispositivo si el campo acepta pegar.
- Aprobar por API la solicitud de un adulto exige `{"declared_age_confirmed": true}`; sin eso responde 409 `MR_DECLARED_AGE_CONFIRMATION_REQUIRED`.
- E7: los textos del post-registro hablan del club («Sube una foto para que te reconozcan en tu club», «Esta información ayuda a tu club a cuidarte mejor») aunque la cuenta `club_exempt` no tiene club. Cosmético.
- En la sección Conquistadores, el consejero sigue viendo «Mi Clase Actual: Guía Mayor». Es su clase personal, no de la sección; sin bug, pero puede confundir.

## Hallazgos

### R5-01 — cuenta `club_exempt` sin club con post-registro pendiente queda en «No encontramos esta pantalla» (Alta)
- Cuenta: `admin@sacdia.com` (`onboarding_mode = club_exempt`, `post_register_complete = false`, sin club, con `supervision.app_view`). Tras aceptar términos aparece «No encontramos esta pantalla»; «Ir al inicio» y un arranque en frío vuelven a la misma pantalla. No hay salida.
- Causa: en el redirect global (`app/lib/core/config/router.dart:493-509`) el post-registro manda a `/post-registration`, y justo después `clubLessRouteRedirect` (`app/lib/core/config/coordinator_route_access.dart:73`) la devuelve a `/home/dashboard` porque `/post-registration` no está en ninguna lista blanca (supervisión, coordinación, pastor). En `/home/dashboard` el post-registro manda otra vez a `/post-registration`: bucle de redirects, go_router lo corta y muestra el `errorBuilder`. El botón va a splash, que resuelve igual.
- Alcance: todo supervisor, coordinador o pastor sin club con el post-registro de 2 pasos pendiente (E7). No depende del territorio.
- Fix propuesto: que `clubLessRouteRedirect` deje pasar `/post-registration` (o no llamarlo mientras `needsPostRegistration`), con test de router para un supervisor `club_exempt` sin post-registro.
- **Fix** (integrado en `development` el 2026-12-07: sacdia-app#325): `app/lib/core/config/router.dart` solo llama a `clubLessRouteRedirect` si `!needsPostRegistration`. Test nuevo `app/test/core/config/router_club_less_post_registration_test.dart` (supervisor, coordinador y pastor sin club, con y sin post-registro); falla sin el fix. Verificado en el simulador: `admin@sacdia.com` entra a «Completar perfil · 1 de 2».

### R5-02 — una cuenta desactivada por un admin sigue entrando (Alta, backend)
- Pasos (API): `PATCH /admin/users/:id {"active": false}` sobre `qa.r4.b1@sacdia.test` → `GET /admin/users/:id` confirma `active: false`. El token anterior sigue respondiendo 200 en `/auth/me` y un login nuevo con la contraseña responde `success`. Se reactivó después.
- Causa: ni el login (`be/src/better-auth/better-auth.service.ts:~530-575`) ni `be/src/auth/strategies/jwt.strategy.ts` miran `users.active`. Solo lo miran la invitación y el canje de invitación (`better-auth.service.ts:1116`, `:1205`). Borrar la cuenta sí bloquea porque además anonimiza el correo y borra las sesiones (`be/src/auth/account-deletion.service.ts:233-250`); desactivar solo cambia la bandera.
- Fix propuesto: rechazar el login con `active = false` (después de verificar la contraseña, con un código propio o el 401 genérico, a decidir), revocar las sesiones al desactivar y que la estrategia JWT rechace tokens de una cuenta inactiva (con el caché de autorización).
- **Fix** (integrado en `development` el 2026-12-07: sacdia-backend#712 y sacdia-app#325): nuevo `403 AUTH_ACCOUNT_DISABLED`, que solo se devuelve después de verificar la contraseña (con contraseña mala sigue el 401 genérico). Cubre el login por correo o usuario y Google/Apple. El refresh rechaza a la cuenta inactiva (401 `AUTH_SESSION_EXPIRED`). `PATCH /admin/users/:id` con `active: false` (y aprobación `false`) borra las sesiones, pone en lista negra los JWT emitidos hasta ese segundo (8 h) e invalida el caché de autorización. La app muestra «Esta cuenta está desactivada…» en los 4 idiomas. Tests: 472 del backend y los del login de la app pasan.
- Verificado en vivo (backend reiniciado): al desactivar, el token anterior recibe 401 `GUARD_JWT_UNAUTHORIZED`; login con contraseña correcta, 403 `AUTH_ACCOUNT_DISABLED` («Esta cuenta fue desactivada»); con contraseña mala, 401 `AUTH_INVALID_CREDENTIALS`. Al reactivar, el login vuelve a entrar y el token viejo sigue muerto. En la app, el login de Lucas desactivado muestra «Esta cuenta está desactivada. Si crees que es un error, contacta a la directiva de tu club.» Lucas quedó reactivado.


### R5-03 — la lista de miembros muestra «Sin miembros» cuando el servidor responde 403 u otro error (Media)
- Pasos: Lucas con cargo de consejero abre Miembros; la directiva le quita el cargo y él tira para refrescar sin salir de la app. `GET /club-sections/1/members` responde 403 y la pantalla dice «Sin miembros», sin error.
- Causa: `app/lib/features/members/presentation/providers/members_providers.dart` arma `MembersData` con `membersResult.fold((_) => [], ...)`: cualquier `Failure` se vuelve una lista vacía. Un 403 genérico tampoco refresca la autorización (solo `PRINCIPAL_SCOPE_DENIED` lo hace).
- Efecto: el usuario cree que el club no tiene miembros. Lo mismo pasa con un error de red.
- Fix propuesto: propagar el fallo de la lista de miembros (`isForbiddenFailure` → `ForbiddenView`, otro error → estado de error con reintento) y, ante un 403 en una pantalla de club, pedir `refreshAuthorization()`.
- **Fix** (integrado en `development` el 2026-12-07: sacdia-app#325): `MembersNotifier.build` lanza el `Failure` de la lista de miembros (`AsyncError`) en vez de una lista vacía; la de solicitudes sigue opcional. La vista muestra `ForbiddenView` ante un 403 y `SacErrorState` con «Reintentar» ante otro error; «Sin miembros» solo con éxito y cero miembros. Un 403 pide `refreshAuthorization(minInterval: Duration.zero)` una vez por fallo. Test nuevo `app/test/features/members/presentation/views/members_view_load_failure_test.dart`. Otras pantallas que miran `membersNotifierProvider` con `.when` (asignar consejeros, inscripción) ahora muestran su estado de error en vez de una lista vacía.

### R5-04 — tras un rechazo, la solicitud queda sin estado ni forma de volver a solicitar (Alta)
- Pasos: `qa.r3.post@sacdia.test` pide entrar a ACV Guías Mayores; la directiva rechaza con motivo «Prueba QA: club equivocado» (`POST /club-sections/1/membership-requests/:id/reject`). Al iniciar sesión, el inicio dice «No se pudo cargar el dashboard» con «Reintentar» (que repite el error). Perfil no menciona el rechazo ni el motivo. Ajustes → «Cambiar de club» tiene el botón deshabilitado: «Necesitas una membresía activa para solicitar cambio de club».
- Estado del servidor: `post_register_complete = true`, una sola asignación `member` con `status = rejected`, `pending_club_membership = null`. La app no tiene estado para `rejected`: no es pendiente ni activa, así que cae al error genérico del dashboard.
- El backend no impide volver a llamar `POST /users/:id/post-registration/step-3/complete` (no hay guarda de «ya completo»), pero la app no ofrece ese camino.
- Efecto: la persona rechazada queda atrapada; solo puede cerrar sesión.
- Fix propuesto: con una asignación `rejected` y sin otra activa ni pendiente, mostrar en el inicio «Tu solicitud fue rechazada» con el motivo y «Elegir otro club» (paso 3). Decidir en backend si el rechazo debe dejar `post_register_complete = false` (como cancelar) para que el router lo lleve solo al paso 3.
- **Fix** (integrado en `development` el 2026-12-07: sacdia-backend#712 y sacdia-app#325):
  - Backend: al rechazar (`MembershipRequestsService.reject`) o vencer (`expireStaleRequests`, salvo el menor de custodia que se congela), si la persona no tiene otra asignación activa ni pendiente, se reabre la selección de club como al cancelar (`club_selection_complete = false`, `complete = false`; una cuenta `club_exempt` conserva `complete`), se invalida el caché de autorización y se hace `bump` de acting-for. Es posterior al commit, idempotente y nunca deshace el rechazo. `/auth/me` trae `last_club_membership_outcome` (`status` rejected|expired, club, tipo, motivo solo en rechazos, `decided_at`) cuando la última solicitud terminó así; nulo en cualquier otro caso y para dispositivos y liberados.
  - App: `UserEntity.lastClubMembershipOutcome`; el paso 3 («Encuentra tu club») muestra un aviso (`MembershipOutcomeNotice`, `SacNotice` de advertencia) con el club y el motivo, en los 4 idiomas. `authorizationChanged` también compara `postRegisterComplete`, así que al volver al frente tras un rechazo el router lleva solo al paso 3.
  - Tests: backend (`membership-requests.service.spec.ts`, `auth.service.spec.ts`; inventario de consultas a asignaciones actualizado: 180 hallazgos, allowlist 60) y app (`membership_outcome_notice_test.dart`, `auth_notifier_authorization_refresh_test.dart`).
  - Datos ya rechazados antes del fix (como `qa.r3.post`) siguen con `post_register_complete = true`: necesitan un arreglo de datos aparte o volver a pasar por un rechazo.
  - Verificado en vivo (backend recompilado y app relanzada): `qa.r3.post` volvió a pedir ACV · Guías Mayores por API y la directiva rechazó con «Prueba QA: elige la sección correcta». `/auth/me` responde `post_register_complete: false` y `last_club_membership_outcome` con club y motivo. Al arrancar, la app abre «Completar perfil · 3 de 3 · Encuentra tu club» con el aviso «La solicitud a ACV (Guías Mayores) no fue aceptada. Elige un club para volver a solicitar. Motivo: Prueba QA: elige la sección correcta». El camino al volver al frente y el vencimiento solo están cubiertos por tests.

### R5-05 — `access_app = false` no impide entrar a la app (Alta, backend)
- Pasos (API): `PATCH /admin/users/:id {"access_app": false}` sobre `qa.r4.b1@sacdia.test`. El login responde 200 con tokens y `/auth/me` responde normal; la app entra al inicio. Se restauró `access_app: true`.
- Causa: ni el login (`be/src/better-auth/better-auth.service.ts`) ni `be/src/auth/strategies/jwt.strategy.ts` ni `/auth/me` leen `users.access_app`. Solo se escribe (`be/src/admin/admin-users.service.ts:1088`) y se devuelve en listados. El panel ofrece el interruptor como control de acceso por superficie, así que el admin cree que bloqueó la app.
- Fix propuesto: decidir la semántica primero. Si es control de acceso, el backend debe rechazar las sesiones de la app (cliente identificado de forma fiable, no por un encabezado que el cliente elige) con un código propio, y la app mostrar un aviso como el de cuenta desactivada. Si no lo es, quitar o renombrar el interruptor en el panel.
- Decisión (2026-12-07): quitarlo. El backend no distingue la app del panel de forma fiable y `onboarding_mode = panel_only` ya cubre las cuentas que solo usan el panel. El panel deja de mostrar el interruptor «App móvil» y la fila «Acceso a la app» de la ficha. Integrado en `development` el 2026-12-07 (sacdia-admin#332).
- Relacionado: `access_panel` tampoco controla la entrada al panel (lo decide `admin_panel.access`, un rol global distinto de `user`). Decisión (2026-12-07): una sola compuerta para panel web y admin iOS; se retira también el interruptor «Panel administrativo». Integrado en `development` el 2026-12-07 (sacdia-admin#333).

### R5-06 — la app no tiene flujo de MFA: una cuenta con TOTP no puede entrar (Alta)
- Pasos: Lucas activó TOTP por API (`POST /auth/mfa/enroll` + verificación). En la app, login con contraseña correcta → «Iniciaste sesión, pero no pudimos cargar tu cuenta. Inténtalo de nuevo.» Reintentar repite lo mismo. No pide código ni explica por qué.
- Causa: el login entrega un token `aal1` con `mfa_pending`; `be/src/common/guards/jwt-auth.guard.ts:105-107` responde 403 `GUARD_MFA_REQUIRED` a `/auth/me`, y la app no conoce ese código ni tiene pantalla para `POST /auth/mfa/verify` (en `app/lib` solo aparece `/mfa` en `supervised_route_policy.dart`).
- Alcance: cualquier adulto que active MFA desde el panel queda fuera de la app.
- Fix propuesto: pantalla de código tras el login cuando `/auth/me` responda `GUARD_MFA_REQUIRED` (TOTP o código de respaldo, `POST /auth/mfa/verify`, guardar el token `aal2` que devuelve), con «Cerrar sesión» como salida. Mínimo: mensaje claro que diga que la cuenta tiene verificación en dos pasos.
- Estado: MFA de Lucas desactivado después de la prueba (`DELETE /auth/mfa/disable` con token `aal2`); `mfa/status` responde `enabled: false`.
- **Fix** (integrado en `development` el 2026-12-07: sacdia-app#325; el backend no cambia):
  - Datos: ante 403 `GUARD_MFA_REQUIRED`, `/auth/me` ya no borra los tokens. Lanza el código, y `verifyMfa` (`POST /auth/mfa/verify`) guarda el token completo que devuelve el servidor. El refresh token no cambia: el servidor marca la sesión como verificada, así que los refresh siguientes ya salen completos.
  - `AuthNotifier`:
    - Al iniciar sesión (con correo, Google o Apple) o al arrancar con una sesión restringida, levanta `mfaChallengeProvider` sin cerrar la sesión.
    - `verifyMfaCode` termina el login como siempre.
    - `cancelMfaChallenge` («Usar otra cuenta») cierra la sesión restringida.
    - Un 401 del servidor (sesión vencida o verificación desactivada mientras tanto) vuelve al login con «Tu inicio de sesión venció».
  - Router: mientras hay desafío, la única ruta que abre es `/login/two-step`. Sin desafío, esa ruta manda al login.
  - Pantalla `MfaChallengeView`:
    - Un solo campo numérico con autocompletado de código (`oneTimeCode`, también el gestor de contraseñas de iOS), que acepta pegar.
    - Envía solo el código al completar los 6 dígitos.
    - Error bajo el campo, que se vacía para reintentar. El bloqueo (`AUTH_MFA_LOCKED`) y el límite de 5 intentos por minuto tienen mensaje propio.
    - Ayuda «pide a un administrador del panel que desactive la verificación» (existe `DELETE /admin/users/:id/mfa`) y «Usar otra cuenta».
    - Textos en los 4 idiomas.
  - Límite: `POST /auth/mfa/verify` solo acepta el TOTP de 6 dígitos. Los códigos de respaldo del enrolamiento no sirven para iniciar sesión (ni en la app ni por API).
  - Tests: `app/test/features/auth/data/mfa_data_source_test.dart` (7) y `app/test/features/auth/presentation/views/mfa_challenge_flow_test.dart` (7, router y vistas reales: login → código incorrecto → código correcto, «Usar otra cuenta», sesión vencida, bloqueo, arranque en frío y ruta sin desafío).
- **Verificado en vivo** (simulador iPhone 17 Pro contra la API local, 2026-12-06, cuenta QA `qa.r6.mfa@sacdia.test` con TOTP activado):
  - Login con contraseña → «Verificación en dos pasos». Sin «no pudimos cargar tu cuenta».
  - `000000` → «Código incorrecto…» bajo el campo, campo vacío.
  - Código correcto → `POST /auth/mfa/verify` 200 y pasa al post-registro («1 de 3»).
  - Hallazgo y arreglo: tras el error el campo no recuperaba el foco (`requestFocus` corría mientras el campo seguía desactivado por el envío), así que el siguiente código no entraba sin tocar el campo. Ahora pide el foco después del frame; el test de flujo comprueba el foco (falla sin el arreglo).
  - Después: MFA desactivado en la cuenta QA (`DELETE /auth/mfa/disable` 200; `/auth/me` responde 200 sin segundo paso).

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
