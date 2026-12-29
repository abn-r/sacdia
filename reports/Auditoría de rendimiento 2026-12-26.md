# Auditoría de rendimiento de SACDIA

> Los cambios aprobados y sus métricas están al final, en «FASE 2». El trabajo sobre peticiones y consultas repetidas está en [su propio informe](Peticiones%20y%20consultas%20repetidas%202026-12-28.md). Lo que sigue describe el estado del 2026-12-26.

## FASE 1

Fecha: 2026-12-26. Solo lectura: no se modificó código, no se ejecutaron migraciones y no se tocó producción.

## Datos del prompt, rellenados

| Campo | Valor detectado |
|---|---|
| Stack | API NestJS 12 + Prisma 7 (`@prisma/adapter-pg`), Node 24. Panel Next.js 16.2.4 + React 19. App Flutter + Riverpod |
| Base de datos | PostgreSQL en Neon, us-east-1, por PgBouncer (`-pooler`) |
| Caché y colas | Redis (Upstash, us-east-1 según notas del 2026-10-25) + BullMQ, 6 colas |
| Hosting | API en Render Free, **Oregon** (`sacdia-backend/render.yaml`). Panel en Vercel. Archivos en Cloudflare R2 |
| Pantallas lentas (medidas) | Pendientes del inicio, Miembros, Actividades, Recursos. En Render, todas las que llevan sesión |

## Conclusión

El servidor no se queda sin CPU: **espera a la red**. Con 70 peticiones por segundo, la API local respondió con p95 de 313 ms, 0 errores y CPU por debajo del 65 % de un núcleo.

En Render cambia una cosa: la API está en Oregon, y la base y Redis en Virginia. Cada petición con sesión hace de 11 a 14 viajes a Redis, uno detrás de otro. Con 65 ms por viaje, `/auth/me` pasa de 86 ms a 916 ms antes de contar nada más.

## Cómo se midió

- API actual (`dist` del 2026-12-26, con los cambios sin commit) en local, puerto aparte, contra Neon `development` (~72 ms por consulta desde aquí) y un Redis local vacío. Crons y workers apagados.
- La distancia a Redis se simuló con un proxy de 65 ms. **Es una simulación**, no una medida de Render con sesión.
- Render se sondeó con unas 12 peticiones públicas, sin carga.

### Latencia y viajes por endpoint (en caliente, local)

"Rondas" son las consultas SQL en serie: tiempo de SQL dividido entre 72 ms.

| Endpoint | p50 | Consultas | Rondas | Redis en serie |
|---|---:|---:|---:|---:|
| `/dashboard/pending` (director) | **935 ms** | 25 | **13** | 14 |
| `/resources` | **373 ms** | 6 | 5 | 12 |
| `/clubs/:id/sections/:id/members` | 302 ms | 6 | 4 | 12 |
| `/clubs/:id/activities` (consejero) | 299 ms | 8 | 4 | 12 |
| `/dashboard/summary` | 154 ms | 7 | 2 | 11 |
| `/users/:id/classes` | 150 ms | 6 | 2 | 11 |
| `/achievements` | 151 ms | 3 | 2 | 11 |
| `/auth/me` | 77 ms | 3 | 1 | 12 |
| `/classes`, `/honors` (en caché) | 3-7 ms | 0 | 0 | 10 |

### Los mismos endpoints con Redis a 65 ms (director)

| Endpoint | Redis local | Redis a 65 ms |
|---|---:|---:|
| `/catalogs/club-types` (con token) | 3 ms | **631 ms** |
| `/auth/me` | 86 ms | **916 ms** |
| `/dashboard/summary` | 149 ms | **925 ms** |
| `/dashboard/pending` | 935 ms | **1 771 ms** |

### Render, sin sesión

| Petición | Resultado |
|---|---|
| `/health` en frío | **85 s** |
| `/health` en caliente | ~190 ms |
| Catálogos en caché, en caliente | 395-460 ms (~200-270 ms más, solo por 4-5 viajes a Redis) |

### Memoria y login

- Memoria: 334-450 MB de RSS en macOS con el mismo límite de heap que Render (320 MB). Render Free da 512 MB. Margen estrecho; falta medirlo en Linux.
- Login: 285 ms de CPU por contraseña (`bcryptjs`, JavaScript puro, en el hilo principal). Un núcleo como el de esta Mac atiende unos 3 logins por segundo; Render Free tiene una fracción de eso.

## Hallazgos

### 1. Medición
Ya existen `scripts/benchmark-api.js` y métricas del pool (`src/prisma/prisma.service.ts`). Falta visibilidad en producción: el registro de consultas lentas está apagado con `NODE_ENV=production`.

### 2. Consultas
- **Pendientes del inicio**, `src/dashboard/dashboard-pending.service.ts:95-150`: 25 consultas en 13 rondas. Año eclesiástico, `system_config` e inscripción se leen dos o tres veces, y el resumen de seguros encadena 8 rondas.
- **Actividades**, `src/activities/activities.service.ts:1707-1712`: busca por clase en las actividades de **todos los clubes**, sin filtro de club ni índice, y devuelve los ids para un `IN`. Hoy cuesta una ronda; crece con el historial total.
- **Año eclesiástico sin su caché**: `activities.service.ts:583, 1688` y `classes.service.ts:216, 269, 283` consultan la tabla aunque `EcclesiasticalYearService` ya la guarda 30 s.
- **Recursos**, `src/resources/resources.service.ts:816-828`: `include` trae la columna de texto `content` en cada fila, y la transacción agrega 2 rondas (`BEGIN`, `COMMIT`).
- **Clases del usuario**, `src/classes/classes.service.ts:947-974`: un cálculo por inscripción (N+1, en paralelo). Existe la versión por lote `calculateForEnrollments`.
- **Registros semanales**, `src/units/units.service.ts:593-601`: todos los años, sin límite. Unas 52 filas por miembro al año.
- **Logros**, `src/achievements/achievements.service.ts:311-335`: catálogo completo en cada visita.
- **Índices**: 259 llaves foráneas sin índice, pero casi todas son columnas de auditoría. No se encontró ninguna consulta frecuente que las necesite, así que **no conviene crear índices en masa**. Solo uno es claro: uno parcial en `activities(activity_date)` para el recordatorio que corre cada 15 min (`activities-reminder.service.ts:34, 73`).

### 3. Conexiones y paginación
- Pool bien configurado: 60 conexiones, keepalive, precalentado, por PgBouncer (`src/prisma/prisma-pool.config.ts:8`).
- Auditoría ya usa cursor. Notificaciones usa OFFSET + `count` (`notifications.service.ts:659-669`), pero por usuario y con índice: el cursor puede esperar.
- Revisión de evidencias carga `skip + limit` filas y corta en memoria (`evidence-review.service.ts:932-971`). Solo afecta páginas profundas de coordinadores.

### 4. Renderizado
- Todo el panel es dinámico porque el idioma se lee de una cookie (`sacdia-admin/src/i18n/request.ts:45`). En un panel con sesión es correcto; solo sobra en login y recuperación de contraseña.
- No hay riesgo de regeneración masiva: no se generan páginas compartidas.
- La caché de catálogos ya evita cargas simultáneas repetidas (`catalog-cache.service.ts:193-231`).

### 5. Caché de datos
- Ya en Redis: catálogos, especialidades, listas de clases y permisos por usuario.
- Falta: detalle de clase (`classes.service.ts:413`), catálogo de logros y requisitos de especialidad (`honor-requirements.service.ts:84, 105`).
- Invalidación: usar la época por espacio de nombres que ya existe; el panel la incrementa al guardar.

### 6. Viajes a Redis por petición (el hallazgo principal)
- **Límite de peticiones**: 3 `EVAL` en serie, uno por nivel (`src/config/throttler.config.ts:23-39`).
- **Token revocado**: 3 `GET` en serie (`src/auth/strategies/jwt.strategy.ts:237-293`).
- **Se repite**: 124 de 135 controladores declaran `JwtAuthGuard` además del guard global, y la revocación se comprueba otra vez. Son 6 `GET`. `PermissionsGuard` ya evita esta repetición; `JwtStrategy` no.
- Después, 1 `GET` del perfil supervisado y 1 de permisos.
- **Cuota**: el runbook calcula ~6 comandos por petición y lo medido es 11-14. Si Upstash sigue en el plan gratis (500 000 al mes), alcanza para unas 38 000 peticiones **al mes**, sin contar los workers. Al agotarse, el límite de peticiones falla cerrado y la API responde 500.

### 7. Front
- **Traducciones**: cada carga completa del panel envía el catálogo entero, 689 KB (184 KB gzip) (`src/lib/i18n/client-messages.ts:42-50`). Se hizo a propósito: recortarlo por ruta rompía la navegación.
- Imágenes: `next/image` con AVIF y WebP, bien configurado. Queda el ícono de 130 KB servido sin reducir (`src/app/layout.tsx:29-33`).
- Brotli ya activo en Render. `xlsx` y los diálogos ya cargan bajo demanda.
- **El panel confunde saturación con sesión cerrada**: si `/auth/me` responde 429 o 5xx, `src/lib/auth/session.ts:361-367` devuelve "sin usuario" y redirige a renovar el token. En un pico, cada fallo genera más peticiones y puede sacar al usuario.
- **Sin tiempo máximo**: las llamadas del panel al backend no lo tienen (`src/lib/api/client.ts:366, 491`).

### 8. CDN y Cache-Control
- La API no envía `Cache-Control` en catálogos; Cloudflare responde `cf-cache-status: DYNAMIC`.
- Los archivos se suben a R2 sin `Cache-Control` (no aparece en `sacdia-backend/src`).
- Reglas propuestas, cuando el dominio propio pase por Cloudflare:

| Ruta | Regla |
|---|---|
| Subdominios `*.cdn.sacdia.app` (especialidades, clases, insignias, materiales) | Cache Everything, Edge TTL 30 días, Browser TTL 7 días |
| `/_next/static/*` | Respetar origen (`immutable`, 1 año) |
| `/api/v1/catalogs/*` **sin** cabecera `Authorization` | Edge TTL 5 min; clave con `Accept-Language` y `lang` |
| `/dashboard/*`, `/api/*` y toda petición con `Authorization` o cookie de sesión | Bypass |

### 9. Tareas pesadas
- Ya en cola: correo, push, logros, reportes mensuales, rankings, exportación de datos y OCR.
- Los 6 workers y los 27 crons corren en el proceso web y comparten su memoria. Ya existe `BULLMQ_WORKERS_ENABLED` para separarlos.
- **Exportación de finanzas**: hasta 20 000 filas a XLSX o PDF en memoria, dentro de la petición y sin límite propio (`finance-reports.service.ts:55`, `finances.controller.ts:382`).
- Subidas: hasta 10 MB en memoria por archivo, 50 MB en recursos.

### 10. Límite de peticiones
- Existe en toda la API, con Redis: 3/s, 20 cada 10 s y 100/min **por endpoint y usuario**. Login: 5/min **por IP**.
- **Riesgo en camporees**: muchos teléfonos detrás del mismo Wi-Fi comparten IP, así que solo podrían entrar 5 personas por minuto. Cambiarlo es una decisión de seguridad.
- La exportación de finanzas necesita un límite más estricto.

### 11. Cookies
Sin problema. Token de acceso de ~360 bytes, token de renovación opaco, idioma y preferencias pequeñas. `httpOnly`, `Secure` y `SameSite=Strict`.

## Plan priorizado

| # | Cambio | Impacto | Esfuerzo |
|---|---|---|---|
| 1 | Redis por petición: de 11-14 viajes en serie a unos 3 (niveles en paralelo, revocación en una lectura, sin repetirla) | Muy alto | M |
| 2 | **Manual**: API en Virginia, mismo plan | Muy alto | S |
| 3 | Panel: 429/5xx muestra "no disponible" en vez de cerrar sesión, y tiempo máximo en las llamadas | Alto | S |
| 4 | `/dashboard/pending`: compartir lecturas y paralelizar | Alto | M |
| 5 | Actividades: filtrar por sección en SQL y usar el año en caché | Medio-alto | S |
| 6 | Recursos: sin `content` y sin transacción | Medio | S |
| 7 | Caché de detalle de clase, logros y requisitos | Medio | S |
| 8 | Exportación de finanzas: límite estricto y una a la vez | Medio (evita caídas) | S |
| 9 | `Cache-Control` en catálogos públicos y en subidas a R2 | Medio | S |
| 10 | Clases del usuario por lote | Medio | S |
| 11 | bcrypt nativo (`@node-rs/bcrypt`, dependencia nueva, fuera del hilo principal) | Medio en picos de login | S |
| 12 | Índice parcial para el recordatorio de actividades | Bajo | S |

Bloque recomendado: **1, 3, 4, 5, 6 y 8**. No agrega dependencias ni migraciones.

### Para más adelante
- Traducciones del panel por segmento (M/L): 184 KB por carga, pero ya rompió la navegación una vez.
- Registros semanales por año: cambia el contrato con la app.
- Workers en proceso aparte y subidas directas a R2.
- Cursor en notificaciones y revisión de evidencias.

## Pasos manuales

1. **Render en Virginia.** La región se elige al crear el servicio: crear uno nuevo con el mismo plan y las mismas variables, probar `/api/v1/health`, cambiar la URL en la app y el panel, y apagar el anterior. Cambiar también `region` en `render.yaml`.
2. **Upstash.** Confirmar en su panel la región, el plan y los comandos usados este mes.
3. **Suspensión de Render Free.** Los 85 s en frío no se arreglan con código.

## Antes de la FASE 2

Los tres repos están en `fix/qa-critical-walkthrough` con trabajo sin commit (181 archivos en el backend). Se cruza con el plan en `activities.service.ts`, `session.ts` y `membership-requests.service.ts`. Los archivos del cambio 1 están limpios.

## Límites de esta auditoría

- La mejora esperada del cambio 1 en Render es estimada hasta medirla allí.
- La base de desarrollo tiene pocos datos: no muestra cómo crecerán las consultas sin límite.
- La carga usó 2 usuarios y 40 segundos.
- La medición creó sesiones de dos usuarios de prueba en Neon `development`.

# FASE 2 (2026-12-28)

Bloque aprobado: cambios 1, 3, 4, 5, 6 y 8. Sin dependencias nuevas ni migraciones. Nada se ejecutó contra producción.

| Repo | PR | Rama | Commits |
|---|---|---|---|
| `sacdia-backend` | #770 | `perf/round-trips-block-2` | `ad6eb620`, `90e72308`, `21c8ca4e`, `a0e57883`, `0664a147` |
| `sacdia-admin` | #381 | `perf/session-resilience` | `7180a185` |

El cambio 1 ya estaba en `development` (sacdia-backend #768, 2026-12-27); aquí solo se midió.

## Métricas

API local contra Neon `development`, en caliente, p50. Las respuestas se compararon con las del código anterior: idénticas en todos los casos.

| Cambio | Endpoint | Antes | Después | Consultas | Rondas |
|---|---|---:|---:|---:|---:|
| 4 | `/dashboard/pending` (director) | 957 ms | **307 ms** | 25 → 17 | 13 → 4 |
| 4 | `/dashboard/pending` (secretario) | 895 ms | **314 ms** | 24 → 17 | 12 → 4 |
| 5 | `/clubs/:id/activities` (director) | 237 ms | **162 ms** | 7 → 5 | 3 → 2 |
| 5 | `/clubs/:id/activities` (consejero) | 314 ms | **236 ms** | 8 → 6 | 4 → 3 |
| 6 | `/resources` | 380 ms | **165 ms** | 6 → 4 | 5 → 2 |

### Con Redis a 65 ms (simulado, director)

La mejora viene sobre todo del cambio 1; en pendientes se suma el 4.

| Endpoint | FASE 1 | Ahora |
|---|---:|---:|
| `/catalogs/club-types` | 631 ms | **348 ms** |
| `/auth/me` | 916 ms | **434 ms** |
| `/dashboard/summary` | 925 ms | **433 ms** |
| `/dashboard/pending` | 1 771 ms | **659 ms** |

### Panel con la API saturada (cambio 3, API simulada)

| Caso | Antes | Después |
|---|---|---|
| `/auth/me` y la renovación responden 429 | 3 peticiones y pantalla de login | 1 petición y «Reintentar» |
| `/auth/me` responde 429, la renovación funciona | **Bucle de redirecciones** (9 peticiones en los 8 saltos medidos) | 1 petición y «Reintentar» |
| `/auth/me` responde 503 | Mismo camino que con 429 (no medido) | 1 petición y «Reintentar» |

Las llamadas se cortan a los 90 s (lecturas) o 300 s (escrituras). El botón «Reintentar» de la pantalla de error vuelve a pedir la página al servidor; antes repetía el mismo error.

### Exportación de finanzas (cambio 8)

Cinco exportaciones a Excel de 20 000 filas a la vez, con datos sintéticos:

| | Antes | Después |
|---|---:|---:|
| Pico extra de memoria | ~335 MB | **~280 MB** |
| RSS máximo | ~620 MB | **~545 MB** |
| La última termina en | 1.6 s | 2.3 s |

La mejora es modesta: baja el pico cerca de 16 %. Lo que más protege es el límite de 12 por minuto y usuario (antes, 100). El turno es por proceso: con dos instancias de la API hay dos turnos.

## Diferencias con el plan

- **Recursos conserva `content` en la lista**: la app lo muestra en la tarjeta y en el detalle. Quitarlo exige cambiar la app primero.

## Pasos manuales pendientes

1. **Región de la API.** El hosting pasa a Railway. La configuración en preparación (`.railway/railway.ts`, sin commit) ya usa `us-east4-eqdc4a` (Virginia); al aplicarla, comprobar que API y Redis queden ahí. Reemplaza el paso «Render en Virginia».
2. **Redis.** Si se sigue usando Upstash, confirmar región, plan y comandos usados este mes.
3. **Login en camporees.** 5 por minuto y por IP: muchos teléfonos en el mismo Wi-Fi comparten la IP. Es una decisión de seguridad.

No hay variables de entorno nuevas.

## Para más adelante

En este orden: índice del recordatorio de actividades (12, migración). Después: traducciones del panel por segmento, `content` fuera de la lista de recursos (con cambio en la app) y workers en un proceso aparte.

## Pruebas

- Backend, suite completa: 14 832 pasan y 143 se omiten (necesitan PostgreSQL local). Hubo dos fallos en la corrida: el inventario de lecturas de cargos, ya actualizado, y un proceso de jest que se cayó (`SIGSEGV`). Ambas pasan al repetirlas; la corrida completa no se repitió.
- Panel, suite completa: 5 028 pasan. Tipos y lint limpios.

## Límites de estas medidas

- Son locales. Falta medir en el servidor real, ya en Virginia.
- La base de desarrollo tiene pocos datos.
- Las mediciones dejaron unas pocas sesiones de usuarios de prueba en Neon `development`.

# FASE 2, cambio 7 (2026-12-28)

Caché del detalle de clase y de los requisitos de especialidad. sacdia-backend #772, un commit por caché: `0cdb51ab`, `d944d241`. La de logros se probó y se descartó. Sin dependencias, migraciones ni variables nuevas.

## Métricas

API local contra Neon `development` (~72 ms por consulta), en caliente, p50, director de club. Las respuestas son idénticas a las del código anterior.

| Endpoint | Antes | Redis local | Consultas | Con Redis a 65 ms, antes → después |
|---|---:|---:|---:|---:|
| `/classes/:id` | 94 ms | **13 ms** | 1 → 0 | 441 → 427 ms |
| `/classes/:id/modules` | 88 ms | **13 ms** | 1 → 0 | no medido |
| `/honors/:id/requirements` | 153 ms | **12 ms** | 2 → 0 | 490 → 428 ms |
| `/users/:id/honors/:id/requirements/progress` | 221 ms | **156 ms** | 3 → 2 | 499 → 495 ms |
| `/achievements/me` (descartada) | 85 ms | 84 ms | 2 → 1 | 425 → 427 ms |

## Lectura de los números

- La caché cambia un viaje a la base por dos a Redis (epoch y valor). Solo ayuda si Redis está más cerca que la base, o si la consulta es cara.
- Aquí la base está a 72 ms y Redis a 0, así que la mejora local es el mejor caso. Con API, base y Redis en Virginia, la ganancia será de pocos milisegundos. Falta medirla en Railway.
- **La caché de logros se descartó** porque no mejora en ningún caso: su consulta ya corría a la vez que la del progreso, y en la base tarda 0.1 ms.

## Invalidación

- Secciones, especialidades de clase y prerrequisitos no invalidaban las clases. Ahora sí.
- Comprobado en vivo: tras editar un requisito y una sección con la API local, la siguiente lectura ya vino de la base.
- `catalog-cache.writers.spec.ts` falla si aparece una escritura nueva en esas tablas sin registrar.
- Los seeds y `scripts/import-adventurer-specialties.ts` no invalidan. Después de usarlos: `POST /api/v1/admin/catalogs/cache/invalidate`, o esperar 1 hora.
- La validación del progreso sigue leyendo la base.

## Pruebas

Backend, suite completa: 14 880 pasan, 143 se omiten (necesitan PostgreSQL o Redis reales) y ninguna falla.

# FASE 2, cambios 10 y 9 (2026-12-28)

## Cambio 10: clases por lote

sacdia-backend #773, commit `df6b4607`. Sin dependencias, migraciones ni variables nuevas.

El cálculo por lote ya existía, pero leía las secciones clase por clase, en fila. Ahora hace una consulta por tabla, todas a la vez, sin importar cuántas inscripciones reciba. También lo usan la lista de clases del usuario y el resumen que ve el tutor, que calculaban cada inscripción por separado.

API local contra Neon `development`, en caliente, p50. Las respuestas son idénticas.

| Endpoint | Antes | Después | Consultas | Rondas |
|---|---:|---:|---:|---:|
| Progreso por clase de una sección (director de club) | 836 ms | **356 ms** | 14 → 9 | 12 → 5 |
| Progreso por clase de una sección (director) | 493 ms | **394 ms** | 9 → 9 | 7 → 5 |
| `/users/:id/classes`, 2 clases | 144 ms | 147 ms | 9 → 6 | 2 → 2 |
| `/users/:id/classes`, 1 clase | 150 ms | 152 ms | 7 → 7 | 2 → 2 |

- **La lista de clases del usuario no baja de tiempo**: sus cálculos ya corrían a la vez. Baja la cantidad de consultas, que antes crecía con cada clase.
- El cálculo de una sola inscripción cuesta 2-3 ms más, porque la consulta trae también los años de vigencia.
- El resumen del tutor no se midió: en desarrollo no hay un tutor activo con clases.
- El cálculo anterior y el nuevo se compararon en las 165 inscripciones de desarrollo: iguales en todas (19 → 5 consultas, 1 923 → 711 ms). Ninguna sección de desarrollo tiene límite de años; esa regla la cubre una prueba.

## Cambio 9: `Cache-Control`

**Catálogos de la API: descartado.** La app y el panel mandan siempre `Authorization`, y varios catálogos cambian según el territorio de quien pregunta. Una caché compartida no puede guardar esas respuestas. Los endpoints también aceptan peticiones sin sesión, pero hoy ninguna pantalla de la app ni del panel los pide así: el registro los consulta con la sesión ya iniciada. Si aparece un formulario público que los use, conviene evaluarlo aparte. Una cabecera `private` con duración solo serviría en el navegador del panel, a cambio de mostrar datos viejos tras editarlos. La API ya responde `ETag` y 304.

**Archivos subidos:** forma parte del trabajo del CDN (`docs/plans/2026-09-07-r2-public-cdn-cache.md`), que lo aplica solo a los archivos públicos del catálogo.

## Pruebas

Backend, suite completa: 14 936 pasan y 143 se omiten (necesitan PostgreSQL o Redis reales). Un proceso de jest se cayó (`SIGSEGV`) en `auth-audit.service.spec.ts`, que pasa al repetirla.

# FASE 2, cambio 11: bcrypt nativo (2026-12-28)

sacdia-backend #775, commit `b9cecb07`. `@node-rs/bcrypt` reemplaza a `bcryptjs`. Sin migraciones ni variables nuevas.

`bcryptjs` calculaba en el hilo principal: mientras entraban varias personas a la vez, la API no respondía a nadie más. La versión nativa calcula en hilos aparte.

## Métricas

API local contra Neon `development`, con intentos de login fallidos (hacen la misma comprobación de contraseña que uno correcto).

| Medida | Antes | Después |
|---|---:|---:|
| Un login | 464-500 ms | **378-403 ms** |
| 12 logins a la vez, p50 | 4 446-4 563 ms | **704-743 ms** |
| Otra ruta durante ese pico, máximo | 4 264-4 395 ms | **11-12 ms** |
| Otra ruta con respuesta comprimida, máximo | 4 130 ms | **808 ms** |
| CPU por contraseña | ~300 ms | ~250 ms |

## Lectura de los números

- La mejora sale de usar varios núcleos. **Cada contraseña sigue costando casi la misma CPU**: en un servidor con una fracción de núcleo, los logins de un pico seguirán haciendo fila, aunque sin congelar el hilo principal. Falta medirlo en Railway.
- La compresión gzip comparte los 4 hilos de Node con bcrypt. Por eso, en un pico, una respuesta comprimida puede esperar. Si se nota en Railway, se sube `UV_THREADPOOL_SIZE`.

## Compatibilidad

- **Nadie cambia su contraseña.** El coste sigue en 12 y los hashes guardados sirven: los 198 de desarrollo son `$2b$12$`. Una prueba fija un hash creado por `bcryptjs`, y se comprobó un login real con una cuenta existente.
- Las dos librerías responden igual con acentos, emojis, contraseñas de más de 72 bytes y hashes dañados. La diferencia es una contraseña con Unicode inválido (medio emoji), que un teclado no produce.
- Volver atrás es revertir el commit: los hashes nuevos también sirven con `bcryptjs`.

## Por qué esta dependencia

`@node-rs/bcrypt` trae el binario ya compilado para Linux y macOS, y no ejecuta scripts al instalarse. `bcrypt` sí los ejecuta, y pnpm los bloquea si no se autorizan. Una librería sale y otra entra.

## Pruebas

Backend, suite completa: 14 939 pasan, 143 se omiten (necesitan PostgreSQL o Redis reales) y ninguna falla.
