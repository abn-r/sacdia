# Escenarios de autenticación — app móvil (QA final)

**Creado**: 2026-12-03 · **Superficie**: sacdia-app (iOS simulador) contra backend `development`
**Rondas**: R1 = a ciegas (como usuario, sin leer código) · R2 = con conocimiento (código, contrato, banderas) · R3 = simulador iOS y API (2026-12-03/04, incluye la re-verificación de fallos de R1/R2; detalle en `AUTH-QA-R3-FINDINGS.md`)
**Estado por celda**: ✅ pasa · ❌ falla · ⚠️ pasa con observación · ⏭️ no aplica / bloqueado · vacío = pendiente

Banderas que condicionan escenarios: `FAMILY_TEEN_LOGIN_ENABLED` (3a), `FAMILY_LINKED_DEVICE_ENABLED` (3b), `FAMILY_DIRECTOR_CREATE_MINOR_ENABLED` (3c), `FAMILY_MAJORITY_RELEASE_ENABLED` (4).

## Tipos de usuario cubiertos

| Código | Tipo | Cómo entra |
|---|---|---|
| ADU | Adulto miembro de club | Correo + contraseña (o Google/Apple) |
| NEW | Adulto nuevo sin club | Registro propio |
| DIR | Directiva de club (director, subdirector, secretario, consejero) | Correo + contraseña |
| TUT | Tutor de menores (con o sin club) | Correo + contraseña |
| DEP | Menor de 13 años (dependiente sin cuenta) | No entra: el tutor actúa por él |
| TEEN | Adolescente 13–17 supervisado | Correo o usuario generado + contraseña |
| AGEU | Cuenta de edad desconocida (sin fecha de nacimiento) | Social o registro incompleto |
| DEV | Teléfono vinculado del menor | QR del tutor |
| REL | Persona liberada a la mayoría de edad | Su cuenta o código `adult_claim` |
| CRD | Coordinador / roles de Unión o División (`club_exempt`) | Correo + contraseña |
| PNL | Admin / rol global sin superficie en la app (`panel_only`) | Correo + contraseña |
| INV | Cuenta creada desde el panel (invitación) | Enlace de invitación → login |
| DEL | Cuenta eliminada / desactivada | Intenta entrar |

---

## A. Primer arranque y pantallas públicas

| ID | Escenario | Esperado | R1 | R2 | R3 |
|---|---|---|---|---|---|
| A1 | Primera apertura en el dispositivo | Carrusel de bienvenida; «Omitir» y «Ya tengo cuenta» van al login; «Crear cuenta» abre registro y volver regresa al login | ❌ R1-01 | ❌ R1-01 (Keychain sin limpieza) | ✅ R2 (no repetido) |
| A2 | Segunda apertura sin sesión | Sin carrusel, directo al login | | | ✅ |
| A3 | Apertura con sesión vigente | Entra directo al inicio, sin pasar por login | ✅ | |  |
| A4 | Apertura con sesión vigente y sin red | Arranca con datos en caché, no saca al login | | |  |
| A5 | Cambio de idioma del sistema (es/en/fr/pt-BR) en pantallas de auth | Textos traducidos, sin claves crudas | | | ✅ |

## B. Registro propio

| ID | Escenario | Esperado | R1 | R2 | R3 |
|---|---|---|---|---|---|
| B1 | Registro adulto válido | Cuenta creada, entra al post-registro (paso 1 foto) | ⚠️ R1-15 | ❌ R1-15 | ✅ re-verif. |
| B2 | Correo ya registrado | Error claro, sin crear duplicado | ✅ | |  |
| B3 | Contraseña que no cumple reglas | Validación en vivo, no envía | ✅ | |  |
| B4 | Campos vacíos / correo mal formado | Validación por campo | ✅ | |  |
| B5 | Fecha de nacimiento < 13 años | Respuesta neutral «Pide a tu tutor que te registre desde Mi familia», solo «Volver», fecha deshabilitada | ✅ | |  |
| B6 | Reintento con el mismo correo < 13 años (dentro de 24 h) cambiando la fecha | Sigue bloqueado (servidor recuerda el correo) | | | ✅ |
| B7 | Fecha de nacimiento 13–17 | Cuenta supervisada en modo pendiente de tutor | ✅ | |  |
| B8 | Aceptación de Términos y Aviso de Privacidad | Obligatoria; sin aceptar no avanza | ✅ | |  |
| B9 | Registro sin red / corte a mitad | Error de conexión legible, sin cuenta a medias que bloquee el reintento | | |  |

## C. Inicio de sesión

| ID | Escenario | Esperado | R1 | R2 | R3 |
|---|---|---|---|---|---|
| C1 | Correo + contraseña correctos (ADU) | Entra al inicio con su club | ✅ | |  |
| C2 | Contraseña incorrecta | Mensaje genérico, sin revelar si el correo existe | ✅ | |  |
| C3 | Correo inexistente | Mismo mensaje que C2 | ✅ | |  |
| C4 | Varios intentos fallidos seguidos | Límite / bloqueo progresivo con mensaje legible | | | ✅ |
| C5 | Login sin red | Mensaje de conexión, no de credenciales | | |  |
| C6 | Correo con mayúsculas / espacios | Se normaliza y entra | ❌ R1-02 | ❌ R1-02 (backend y app sin minúsculas) | ✅ re-verif. |
| C7 | Google | Entra o crea cuenta y va al post-registro | ⚠️ R1-04 | ⚠️ oculto: build sin `--dart-define` de Google | ⏸️ sin client ID local |
| C8 | Apple | Ídem C7; maneja correo oculto de Apple | | |  |
| C9 | Cancelar el diálogo de Google/Apple | Vuelve al login sin error crudo | | | ⚠️ entorno |
| C10 | Cuenta social de un menor de 13 (fecha guardada en paso 2) | Bloqueada al guardar la fecha; no queda cuenta usable | | |  |
| C11 | Cuenta social sin fecha de nacimiento (AGEU) | Superficie restringida hasta guardar la fecha | | |  |
| C12 | Cuenta desactivada por admin (`active=false`) | No entra, mensaje claro | | | ❌ R5-02 → ✅ corregido (integrado en `development` el 2026-12-07: sacdia-backend#712 y sacdia-app#325) |
| C13 | Cuenta sin `access_app` | No entra a la app (acceso denegado), sin bucle | | | ❌ R5-05: entra igual; nadie en auth mira `access_app`. Decisión: el panel retira el interruptor (escenario descartado) |
| C14 | Cuenta eliminada (DEL) | No entra; credenciales antiguas no sirven | | |  |
| C15 | MFA activo en la cuenta | Pide código o se documenta que la app no lo soporta | | | ❌ R5-06: no pide código; «Iniciaste sesión, pero no pudimos cargar tu cuenta» → corregido (integrado en `development` el 2026-12-07: sacdia-app#325): pantalla de código tras el login. ✅ Verificado en vivo 2026-12-06: código incorrecto muestra error; correcto entra al post-registro |

## D. Recuperación de contraseña e invitación

| ID | Escenario | Esperado | R1 | R2 | R3 |
|---|---|---|---|---|---|
| D1 | «Olvidé mi contraseña» con correo existente | Confirmación neutral, llega correo | ✅ | |  |
| D2 | Correo inexistente | Misma confirmación neutral | ✅ | |  |
| D3 | Enlace de restablecimiento usado / vencido (1 h) | Rechazado con mensaje | R2 | ✅ código: 1 h, un uso; enlace al panel web |  |
| D4 | Login con contraseña nueva; la vieja ya no sirve | Correcto | R2 | ✅ código: cierra sesiones e invalida JWT |  |
| D5 | INV: aceptar invitación (enlace del panel), luego login en la app | Entra con la contraseña fijada | | | ⏸️ bloqueado: el token solo llega por correo |
| D6 | INV: enlace vencido (7 días) o reemitido | Rechazado | | | ⏸️ bloqueado: igual que D5 |

## E. Post-registro por modo de ingreso

| ID | Escenario | Esperado | R1 | R2 | R3 |
|---|---|---|---|---|---|
| E1 | `club`: foto → datos personales → club | Tres pasos; al final solicitud pendiente | ✅ | |  |
| E2 | Cerrar la app a mitad del post-registro y volver | Retoma en el paso pendiente | | | ✅ |
| E3 | Volver al paso 2 | Datos precargados (género, nacimiento, bautismo, sangre, «no tengo…») | | | ✅ |
| E4 | Paso 3: solicitud pendiente → cancelar y elegir otro club | Permite re-elegir | | | ✅ R3-01 corregido |
| E5 | Paso 3: solicitud duplicada (409) | Mensaje de conflicto, no avanza como éxito | | | ✅ API |
| E6 | Paso 3: «Solo soy tutor de menores» | Cierra post-registro y lleva a Mi familia | ✅ | |  |
| E7 | `club_exempt` (CRD sin club) | Solo 2 pasos; entra al hub de coordinación | | | ❌ R5-01 → ✅ corregido (integrado en `development` el 2026-12-07: sacdia-app#325); de punta a punta con `admin@sacdia.com` |
| E8 | `panel_only` (PNL) | Sin asistente; única pantalla de cuenta solo de panel con «Cerrar sesión» y «Comprobar de nuevo» | | | ⏸️ no alcanzable: ningún rol global da `panel_only` |
| E9 | `panel_only` tutor | Además ve «Mi familia» y navega `/family/**` | | | ⏸️ no alcanzable: ningún rol global da `panel_only` |
| E10 | `panel_only` sin dependientes | No puede dar de alta su primer menor (límite conocido) | | | ⏸️ no alcanzable: ningún rol global da `panel_only` |
| E11 | Solicitud aprobada por la directiva | Al volver / refrescar, entra con su club | | | ✅ |
| E12 | Solicitud rechazada o vencida | Estado visible y forma de volver a solicitar | | | ❌ R5-04: rechazada → «No se pudo cargar el dashboard», sin motivo ni forma de volver a solicitar (vencida no probada) → ✅ corregido (integrado en `development` el 2026-12-07: sacdia-backend#712 y sacdia-app#325): rechazada abre el paso 3 con club y motivo, verificado en vivo; vencida solo por tests |

## F. Sesión en curso

| ID | Escenario | Esperado | R1 | R2 | R3 |
|---|---|---|---|---|---|
| F1 | Token de acceso vencido (8 h) | Refresco silencioso, sin sacar al login | | |  |
| F2 | Refresh vencido (7 días inactivo / 30 absolutos) | Sale al login limpio | | |  |
| F3 | Sesión revocada desde otro dispositivo | Siguiente petición saca al login | | | ✅ |
| F4 | Seguridad → sesiones abiertas → cerrar una / «Cerrar las otras N» | Las otras caen; la actual sigue | ⚠️ R1-05 | ❌ R1-05 (JWT sin chequeo de `sid`) | ✅ re-verif. |
| F5 | Cambiar contraseña (Seguridad) | Reglas en vivo; con la vieja ya no entra | ⚠️ R1-17/18 | ⚠️ R1-17 / R1-18 | ✅ re-verif. |
| F6 | Cerrar sesión | Vuelve al login; caché, biometría y estado de actuar limpios | ✅ | |  |
| F7 | Cerrar sesión y entrar con otra cuenta en el mismo teléfono | No se filtra nada de la cuenta anterior (club, sección preferida, familia) | ✅ | |  |
| F8 | Cambio de contexto de club / sección (varias asignaciones) | Persiste tras reiniciar la app | | | ✅ |
| F9 | Rol de club retirado por la directiva en caliente | Pierde pestañas/acciones sin cerrar sesión | | | ✅ al volver al frente; en primer plano queda vieja (push silencioso) y Miembros dice «Sin miembros» (R5-03) |
| F10 | Miembro `inactive` del año vigente | Banner, sin pestañas operativas | | |  |

## G. Bloqueo biométrico

| ID | Escenario | Esperado | R1 | R2 | R3 |
|---|---|---|---|---|---|
| G1 | Activar desbloqueo biométrico y reabrir la app | Pide Face ID antes de mostrar contenido | ✅ R1-07 | |  |
| G2 | Fallar / cancelar Face ID | No entra; ofrece reintento o cerrar sesión | ⚠️ R1-06 | ⚠️ salida solo tras 3 fallos | ✅ re-verif. |
| G3 | Cerrar sesión con biometría activa | La preferencia se limpia; el login no pide Face ID | | | ✅ |
| G4 | Biometría mientras se actúa por un menor | Visible y funciona igual | | | ✅ R3-02 |

## H. Tutor y dependientes (< 13)

| ID | Escenario | Esperado | R1 | R2 | R3 |
|---|---|---|---|---|---|
| H1 | Añadir menor (paso 0) | Crea dependiente y cambia automáticamente a su perfil | | | ✅ |
| H2 | Post-registro del menor actuando | Textos en tercera persona («Elige el club de Ana») | | | ✅ |
| H3 | Selector de perfil «Tú · Ana · Luis» | Cambio limpio, banner «Viendo como…», sin datos cruzados | ⚠️ R1-12 | | ✅ re-verif. |
| H4 | Mientras actúa: contraseña, sesiones, exportar, eliminar cuenta, Mi familia | Ocultos | ✅ | |  |
| H5 | Volver a mi perfil | Regresa al tutor con su contexto | ⚠️ R1-12 | | ✅ R4-01 corregido (#321) |
| H6 | Matar la app mientras actúa y reabrir | Arranca como tutor, no como menor | ✅ | |  |
| H7 | Tutoría revocada desde otro dispositivo mientras actúa | Sale del modo actuar con aviso; tutor sigue con sesión | | | ✅ |
| H8 | Código de vinculación para segundo tutor (emitir y canjear) | Segundo tutor queda vinculado | | | ✅ |
| H9 | Canjear código inválido / vencido / propio / ya tutor | Mensajes correctos | ⚠️ parcial | ✅ código: propio 403, ya tutor 409, reusado 400 |  |
| H10 | Subir ficha firmada | Queda pendiente del director, no verifica sola | ✅ | |  |
| H11 | Menor sin consentimiento verificado | Acciones de clases/especialidades/evidencias bloqueadas | | | ✅ API |
| H12 | Push dirigido al menor | Pregunta «¿Cambiar a su perfil?»; nunca cambia solo | | |  |
| H13 | Tutor sin club | Inicio «Tu cuenta está lista» → Mi familia | ✅ | |  |
| H14 | Eliminar cuenta del tutor con menores | Aviso con el destino de cada menor antes de confirmar | | | ✅ R3-03 |

## I. Adolescente supervisado (13–17)

| ID | Escenario | Esperado | R1 | R2 | R3 |
|---|---|---|---|---|---|
| I1 | Registro propio 13–17 | Modo pendiente de tutor: sin datos de club ni credencial QR | ✅ | |  |
| I2 | Emitir código para vincular tutor; adulto lo canjea | Tutor queda `pending` sin poderes | ✅ R1-11 | |  |
| I3 | Director verifica al tutor | El adolescente gana acceso normal | | |  |
| I4 | 90 días sin tutor | Cuenta en pausa, pero puede entrar a ver estado / vincular / borrar | | |  |
| I5 | Tutor verificado habilita acceso propio por correo | Adolescente entra con su correo | | |  |
| I6 | Tutor habilita acceso por usuario generado | Adolescente entra con usuario + contraseña | | |  |
| I7 | Tutor desactiva / reactiva / restablece contraseña del adolescente | Efecto inmediato en el login del adolescente | | |  |
| I8 | Adolescente: sesiones, exportar, eliminar cuenta | Ocultos (`isLimitedAccount`) | | |  |
| I9 | Intentos fallidos repetidos del adolescente | Bloqueo progresivo; tutor recibe aviso de seguridad | | |  |

## J. Teléfono vinculado del menor

| ID | Escenario | Esperado | R1 | R2 | R3 |
|---|---|---|---|---|---|
| J1 | Tutor verificado genera QR; teléfono lo escanea | Teléfono entra con 4 pestañas acotadas | ⚠️ R2 | ✅ código: el servidor valida; modo `device` |  |
| J2 | QR vencido (10 min) o ya usado | Rechazado | | |  |
| J3 | Tercer dispositivo (límite 2) | Rechazado con mensaje | | |  |
| J4 | Rutas prohibidas (editar perfil, ficha médica, Coordinación) | No accesibles; vuelve al inicio | | |  |
| J5 | «Desvincular este teléfono» desde el propio teléfono | Vuelve a pantalla pública | | |  |
| J6 | Tutor desvincula desde su teléfono | El vinculado sale en la siguiente petición | | |  |
| J7 | Tutor no verificado intenta vincular | No permitido | | |  |

## K. Director registra menores (custodia del club)

| ID | Escenario | Esperado | R1 | R2 | R3 |
|---|---|---|---|---|---|
| K1 | Director registra menor en su sección | Solicitud pendiente «Menor · consentimiento pendiente» | ✅ | |  |
| K2 | El mismo director intenta verificar | Bloqueado (cuatro ojos) | ✅ | |  |
| K3 | Otra persona de la directiva verifica | Consentimiento verificado | R2 | ✅ código: cuatro ojos |  |
| K4 | Director genera código para la familia; padre lo canjea | Padre queda tutor `pending` | ✅ | |  |
| K5 | Coordinador verifica desde su cola | Verifica sin poder aprobar | R2 | ✅ código: verifica sin aprobar |  |

## L. Mayoría de edad (Fase 4)

| ID | Escenario | Esperado | R1 | R2 | R3 |
|---|---|---|---|---|---|
| L1 | Persona liberada con cuenta entra | Pantalla «Eres mayor de edad…»: correo si falta + aceptar términos | | |  |
| L2 | Completa correo y términos | Queda adulto normal; ex tutor ya no puede actuar | | |  |
| L3 | Liberada sin cuenta: canjea `adult_claim` | Crea acceso y sigue L1 | | |  |
| L4 | Congelada tras 30 días: entra y acepta | Se descongela | | |  |
| L5 | Ex tutor intenta actuar por ella | Denegado | | |  |

## M. Directiva y roles en la app

| ID | Escenario | Esperado | R1 | R2 | R3 |
|---|---|---|---|---|---|
| M1 | Director entra | Ve acciones de directiva (solicitudes, escanear credencial) | ✅ | |  |
| M2 | Consejero / secretario entra | Solo lo de su cargo | ✅ R1-25 | ✅ `qr:validate` es del consejero (API) |  |
| M3 | Miembro común | Sin acciones de directiva | | | ✅ |
| M4 | Usuario con cargos en varias secciones | Puede cambiar de sección; permisos cambian con ella | | | ⚠️ parcial |
| M5 | Coordinador con club propio | Ve su club y la coordinación | | |  |

## N. Eliminación de cuenta

| ID | Escenario | Esperado | R1 | R2 | R3 |
|---|---|---|---|---|---|
| N1 | Adulto elimina su cuenta | Hoja de consecuencias → confirmación → sale al login | ✅ | |  |
| N2 | Intentar login después | No entra | ✅ | |  |
| N3 | Registrarse de nuevo con el mismo correo | Permitido o mensaje claro (documentar comportamiento) | ✅ | |  |
