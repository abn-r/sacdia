# Peticiones y consultas repetidas (2026-12-28)

Tres cambios en sacdia-backend (sesión y coordinador, #768; datos de referencia, #771; seguros y finanzas, #774), uno en sacdia-admin (#382) y uno en sacdia-app (#343). Sin dependencias, migraciones ni variables nuevas.

## Backend: seguros y finanzas

349 respuestas comparadas contra el código anterior, todas idénticas. Consultas en total: 1 819 → **1 263**.

| Endpoint | Consultas antes | Después |
|---|---:|---:|
| Seguros de los miembros de una sección | 46 | **2** |
| `/finances/overview` | 15 | **5** |

Después de esa comparación se corrigieron dos errores: la lista de seguros de una sección devolvía `gender: null` siempre, y `/annual-folders/rankings` respondía 500 si faltaban `club_type_id` o `year_id` (ahora, 400).

## Panel: una causa central

Next junta los `GET` iguales de un mismo render **solo si `fetch` va sin `signal`**. El límite de tiempo del cambio 3 de la auditoría (sacdia-admin #381) usaba `AbortSignal.timeout`, y eso apagó la unión en todo el panel. Ahora las lecturas miden el tiempo por fuera de `fetch`. Las escrituras siguen con `signal`, y `fresh: true` pide de nuevo tras una escritura que cambia la respuesta.

Peticiones del servidor del panel a la API por página, con un usuario de unión:

| Página | Antes | Después |
|---|---:|---:|
| Ficha de club | 28 | **17** |
| Progreso anual | 13 | **10** |
| Ficha de clase | 11 | **9** |
| Inicio | 7 | **6** |
| Ficha de usuario | 6 | **4** |
| Ficha de certificación | 6 | **4** |

En las 42 páginas medidas con un usuario de unión: 286 → **222** peticiones, y ninguna repetida.

- La barra lateral toma el nombre del territorio de la sesión. Solo coordinadores y pastores siguen pidiendo el tablero, porque su sesión no trae nombre.
- En el navegador, los candidatos a inscripción de una sección se piden una vez al pasar del tablero del club a la sección, y los miembros de cada sección inscrita en un camporee, una vez cada 5 minutos en lugar de cada vez que se abre la pestaña.

## App

- Al abrir la app ya no sale un segundo `/auth/me`: el selector de sección observaba el perfil completo solo para saber el género.
- El primer regreso al frente justo después de arrancar no repite `/auth/me`, y en cuentas limitadas los dos refrescos comparten la petición. Un aviso push siempre pide una nueva.
- Parentescos, alergias, enfermedades y medicamentos se guardan 24 horas en el teléfono, como los distritos y las iglesias. «Forzar sincronización» los renueva.

Lo de la app está comprobado con pruebas automáticas, no en un teléfono.
