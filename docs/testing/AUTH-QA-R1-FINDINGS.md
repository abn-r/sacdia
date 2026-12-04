# Ronda 1 (a ciegas) — hallazgos de autenticación, app móvil

**Fecha**: 2026-12-03 · **Build**: sacdia-app `development` @ `942f6003` (debug, simulador iPhone 17 Pro iOS 26.3) · **Backend**: local `development`, 4 banderas `FAMILY_*` encendidas
**Método**: uso de la app como usuario; solo se consultó la API para confirmar un síntoma visto en pantalla.

| # | Escenario | Severidad | Hallazgo | Evidencia |
|---|---|---|---|---|
| R1-01 | A1 | Alta (privacidad) | Tras desinstalar y reinstalar la app, abre directo con la sesión anterior (director-club), sin carrusel ni login. Los tokens sobreviven en el Keychain de iOS. En un teléfono compartido o vendido, quien reinstala entra a la cuenta del dueño anterior. | Primera apertura tras `simctl uninstall` + launch → inicio «¡Buenos días, Director!» |
| R1-02 | C6 | Alta | El login distingue mayúsculas en el correo: `Director-Club@SACDIA.com` → «Correo, usuario o contraseña incorrectos». iOS pone mayúscula inicial por defecto en muchos teclados, así que usuarios reales fallan con la contraseña correcta. Los espacios al inicio/fin sí se recortan. | API: `AUTH_INVALID_CREDENTIALS` con mayúsculas; `success` en minúsculas |
| R1-03 | B4/C | Media | Correo mal formado (p. ej. dos `@`) muestra «Error de conexión. Comprueba tu red». El servidor responde 400 `VALIDATION_FAILED` (campo email); la app lo trata como fallo de red. | API: 400 `VALIDATION_FAILED`, `constraint: isEmail` |
| R1-04 | C7 | Observación | La pantalla de login solo ofrece «Continuar con Apple»; no hay botón de Google. Confirmar si es intencional. | Captura del login |
| R1-05 | F4 | Media-Alta | «Cerrar las otras sesiones» revoca el refresh token de esas sesiones, pero su access token sigue funcionando hasta que expira (hasta 8 h). Un teléfono perdido conserva acceso tras cerrarle la sesión desde otro dispositivo. | API: refresh revocado → 401 `AUTH_REFRESH_TOKEN_INVALID`; access JWT de esa sesión → `/auth/me` 200 |
| R1-06 | G2/G3 | Media | La pantalla «SACDIA protegida» solo ofrece «Autenticar». Si la biometría falla o se cancela, no hay «Entrar con contraseña» ni «Cerrar sesión»; el texto menciona «bloqueo del dispositivo», pero un teléfono sin código queda atascado. | Cara no reconocida → Cancelar → solo botón «Autenticar» |
| R1-07 | G1 | Baja | Si el usuario configura Face ID con la app abierta, Seguridad sigue diciendo «No hay biometría configurada en el dispositivo» hasta reiniciar la app. | Enrolar Face ID → reentrar a Seguridad: sin cambio; tras relanzar, interruptor disponible |
| R1-08 | B (13–17) | Baja (copy) | Al crear la cuenta, el aviso dice «Cuenta creada. Ya puedes iniciar sesión.», pero la app ya entró con la sesión iniciada. | Registro teen → toast + pantalla «Completar perfil» |
| R1-09 | B1/H | Observación | La verificación de correo no bloquea nada: el registro entra directo y solo aparece un aviso «Verifica tu correo / Enviar enlace» en Perfil. Un tutor con correo sin verificar puede canjear códigos y vincular menores. Confirmar si es intencional. | Perfil del tutor qa.tutor.1103 con aviso; vinculó a Sofía |
| R1-10 | B (<13) | Observación | La compuerta de edad depende de lo que declare el usuario: tras el bloqueo, «Volver» limpia el formulario y se puede repetir con otra fecha. | <13 → bloqueo → Volver → formulario vacío |
| R1-11 | H | Baja | Tras canjear el código, el aviso dice «Ya puedes gestionar el perfil de Sofía», pero la lista de Mi familia sigue mostrando 1 menor hasta jalar para refrescar. | Canje DDRV-NTV6 → lista sin Sofía; tras refrescar, 2 menores |
| R1-12 | H | Media | Al volver de «Viendo como Mateo» al perfil del tutor, la pestaña Inicio quedó en blanco (solo la barra inferior). Se arregla al cambiar de pestaña. Reproducir en R2. | Ver como menor → Perfil/ajustes → volver → Inicio vacío |
| R1-13 | H (director) | ~~Media~~ Corregido | ~~Sin forma de rechazar la ficha.~~ Corrección: «Rechazar» sí existe, en la hoja inferior de la solicitud. No es hallazgo. | Hoja de la solicitud de Ximena Salazar |
| R1-14 | H (teen) | Observación | Sofía pidió Estella · Conquistadores; director-club dirige Estella · Aventureros y no ve su solicitud (alcance correcto). Falta confirmar en R2 que la sección de Conquistadores tenga quien verifique; si no, la cuenta queda en espera hasta 90 días. | Solicitudes de director-club: solo Ximena y Tadeo |
| R1-15 | B1 | Media | En «Crear cuenta», el apellido materno es obligatorio pero no lo indica: con todo lo demás lleno y términos aceptados, «Crear Cuenta» sigue deshabilitado sin ningún mensaje. Mucha gente tiene un solo apellido. | Formulario lleno sin materno → botón gris; al escribir materno se habilita |
| R1-16 | B2 | Baja | Tras «No pudimos crear la cuenta con este correo…», el aviso rojo sigue visible después de cambiar el correo, hasta volver a enviar. | Correo duplicado → corregir correo → aviso persiste |
| R1-17 | F5 | Baja | Cambiar contraseña con la contraseña actual incorrecta muestra «Error al actualizar contraseña», sin decir que la actual no coincide. | Seguridad → Contraseña → actual errónea |
| R1-18 | F5 | Baja | Tras cambiar la contraseña, la app sale al login sin aviso de que la contraseña cambió y que debe entrar de nuevo. | Cambio correcto → login vacío, sin mensaje |
| R1-19 | H (director) | Media | «Perfil del solicitante» muestra «Inscrito» mientras la solicitud sigue pendiente. | Solicitud pendiente de un menor |
| R1-20 | H (director) | Media | Las secciones médicas del solicitante muestran «Error al cargar» incluso tras reintentar. | Perfil del solicitante → secciones médicas |
| R1-21 | K1 | Baja (copy) | Aviso «Valeria quedó registrado»: masculino para una menor. | Director registra a Valeria |
| R1-22 | H / H13 | Observación | Tutor sin club ve «Mi credencial», «Cambiar de club» y la pestaña «Clases». Confirmar en R2 qué muestran. | Cuenta nueva con «Solo soy tutor de menores» |
| R1-23 | H4 | Observación | Actuando como menor siguen visibles «Cambiar de club», «Mi credencial» y «Cerrar sesión». Confirmar si es intencional. | Viendo como Mateo → Ajustes |
| R1-24 | J1 | Baja (UX) | «¿Es el teléfono de un niño? Vincúlalo aquí» y «Reclama tu cuenta» quedan bajo el pliegue del login; hay que desplazar para verlos. | Login en iPhone 17 Pro |
| R1-25 | M2 | Observación | El consejero ve «Escanear credencial». Confirmar en R2 si su cargo lo permite. | counselor@sacdia.com → Ajustes |

## Resultados por escenario

| ID | R1 | Nota |
|---|---|---|
| A1 | ❌ | Ver R1-01. Tras cerrar sesión sí aparece el carrusel (primera vez) y «Omitir» lleva al login |
| A3 | ✅ | Matar y relanzar conserva la sesión |
| B4 | ✅ | Campo vacío: «Ingresa tu correo o tu usuario» |
| C1 | ✅ | Entra al inicio del director |
| C2 | ✅ | Mensaje genérico, limpia la contraseña |
| C3 | ✅ | Mismo mensaje genérico que C2 |
| C6 | ❌ | Ver R1-02 |
| F4 | ⚠️ | UI correcta («Se cerraron 5 sesiones», lista queda en 1). Ver R1-05 |
| F6 | ✅ | Confirmación «¿Estás seguro…?» → sale al carrusel/login |
| G1 | ✅ | Activar pide Face ID y muestra «Protección biométrica activada». Ver R1-07 |
| G2 | ✅ | Relanzar → «SACDIA protegida»; cara no reconocida → «Reintentar»; cara correcta → inicio |
| G3 | ⚠️ | Cancelar deja la pantalla de bloqueo sin alternativa. Ver R1-06 |
| G4 | ⚠️ | Volver de segundo plano (~5 s y ~20 s) no vuelve a pedir biometría; solo la pide al arrancar en frío. Confirmar periodo de gracia en R2 |
| B (<13) | ✅ | «Aún no puedes crear una cuenta. Pide a tu tutor que te registre desde Mi familia.»; no se crea cuenta. Ver R1-10 |
| B (13–17) | ✅ | Aviso de modo supervisado al elegir fecha; medidor de contraseña; «Las contraseñas no coinciden». Ver R1-08, R1-09 |
| E (teen) | ✅ | Foto obligatoria; fecha bloqueada («Solo tu tutor puede corregir tu fecha de nacimiento»); ≥1 contacto de emergencia; clase progresiva asignada por edad (Viajero) |
| H (teen sin tutor) | ✅ | Al finalizar: «Falta tu tutor», modo restringido, 90 días para vincular, código de tutor de 72 h que se muestra una vez, solo perfil/contraseña/cerrar sesión |
| H (código de tutor) | ✅ | Código inválido → «El código no es válido o ya no está disponible.»; el real en minúsculas y sin guion se acepta; reusarlo se rechaza (un solo uso). Pide parentesco y declaración bajo protesta. Ver R1-11 |
| H (ficha) | ✅ | Tutor sube foto de galería → «Ficha en revisión, paso 2 de 3»; Sofía no aparece en «Cambiar de perfil» hasta que se verifique |
| H (ver como menor) | ⚠️ | «Viendo como Mateo · Volver a mi perfil» visible en todo momento. Ver R1-12 |
| H (director verifica) | ⚠️ | «Confirmar y aprobar» deshabilitado hasta marcar «Verifiqué la ficha firmada». Ver R1-13, R1-14 |
| F6 (teen restringido) | ⚠️ | «Cerrar sesión» desde «Falta tu tutor» sale sin confirmación; desde Ajustes sí pide confirmar. Inconsistencia menor |
| B1 (adulto) | ⚠️ | Cuenta creada y entra a «Completar perfil» (foto → datos → club). Ver R1-08, R1-15 |
| B2 | ✅ | Mensaje neutral «No pudimos crear la cuenta con este correo. Si ya tienes una cuenta, inicia sesión o recupera tu contraseña.». Ver R1-16 |
| B3 | ✅ | Regla de 12 caracteres en vivo y medidor Débil/Fuerte |
| B8 | ✅ | «Crear Cuenta» deshabilitado hasta aceptar términos |
| D1 / D2 | ✅ | Mismo «Enlace enviado…» para correo existente e inexistente; vacío → «El email es requerido». D3/D4 → R2 (sin buzón) |
| E6 | ✅ | Confirmación «¿Terminar tu registro como tutor?» → Mi familia; inicio «Tu cuenta está lista» |
| F5 | ⚠️ | Checklist de 4 reglas en vivo; la vieja ya no entra y la nueva sí. Ver R1-17, R1-18 |
| F7 | ✅ | Tutor tras director: sin rastro del director |
| H4 | ✅ | Actuando se ocultan Mi familia, Mis datos, contraseña y sesiones. Ver R1-23 |
| H6 | ✅ | Matar la app actuando → vuelve como tutor |
| H9 | ⚠️ | Código reusado → «El código no es válido o ya no está disponible.». «Ya tutor» y «propio» → R2 |
| J1 | ⚠️ | QR de 10 min generado; el escaneo no es posible en simulador → R2. Ver R1-24 |
| K1 / K2 | ✅ | Director registra al menor y queda pendiente; el mismo director no puede verificar. «Tutor principal» muestra el nombre del club (revisar en R2). Ver R1-21 |
| K4 | ✅ | Código YTZG-C8K5 (7 días, Copiar/Compartir); el tutor lo canjea y la lista se refresca sola |
| M1 | ✅ | Director ve «Directiva → Escanear credencial» |
| M2 | ✅ | Consejero sin Solicitudes ni alta en Miembros; pasó por la compuerta de Términos. Ver R1-25 |
| N1 | ✅ | Hoja de consecuencias + «Descargar mis datos» → escribir ELIMINAR + contraseña → «Tu cuenta fue eliminada correctamente.» → login |
| N2 | ✅ | Mensaje genérico de credenciales |
| N3 | ✅ | Mismo correo se puede registrar de nuevo; empieza limpio (sin foto ni datos previos) |
