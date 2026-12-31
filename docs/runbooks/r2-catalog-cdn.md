# Runbook: CDN del catálogo (`cdn.sacdia.com`)

> **Estado**: terminado el 2026-12-31. El entorno en línea y las tres bases de Neon usan `cdn.sacdia.com`, y `r2.dev` está cerrada en `static-assets`. Los pasos quedan como referencia para otro entorno o para volver atrás
> **Actualizado**: 2026-12-31

Sirve los archivos públicos del catálogo (especialidades, maestrías, clases e insignias) por la caché de Cloudflare, con un dominio propio conectado a su bucket de R2.

## Alcance

| Incluye | Queda fuera |
|---|---|
| Imágenes y PDF de especialidades (`honors/`, `honors_pdf/`) | Fotos de miembros (`USER_PROFILES`): son datos personales, también de menores, y una foto borrada seguiría en caché |
| Imágenes de maestrías (`master-honors/`) | Evidencias, seguros, comprobantes, actividades y reportes: privados, con URL firmada |
| Documentos de clases (`classes/`) e insignias (`achievements/`) | La API |

Las bases `development`, `staging` y `production` guardan direcciones del **mismo bucket**, `static-assets` (comprobado el 2026-12-30), así que un dominio cubre a las tres. Si un entorno pasa a usar otro bucket, necesita su propio dominio, porque un nombre solo puede apuntar a un bucket, y ese nombre debe añadirse al panel.

## Antes de empezar

- La zona `sacdia.com` y el bucket deben estar en la **misma cuenta** de Cloudflare.
- El bucket solo debe contener archivos públicos. Revisa sus carpetas: todo lo que haya dentro queda accesible por el dominio.
- Los comprobantes de seguros (`INSURANCE_EVIDENCE`, prefijo `public-files/`) son privados y no deben ir en este bucket. En desarrollo usan `secure-documents` (2026-12-29); comprueba que `R2_BUCKET_INSURANCE_EVIDENCE` apunte a un bucket privado también en QA y producción. La carpeta `public-files/` de `static-assets` estaba vacía el 2026-12-28.
- El panel ya desplegado debe aceptar `cdn.sacdia.com` (`next.config.ts`). Sin eso, bloquea las imágenes.

## 1. Conectar el dominio

1. Cloudflare → R2 → el bucket del catálogo → **Settings → Custom Domains → Add**.
2. Escribe `cdn.sacdia.com`, elige **TLS 1.2** como versión mínima (Cloudflare propone 1.0) y confirma. Cloudflare crea el registro DNS y el certificado.
3. Espera a que el estado sea **Active**.
4. No desactives la URL `r2.dev` hasta el paso 6: antes la usan las direcciones guardadas y las versiones de la app con la insignia por defecto anterior.

## 2. Reglas de caché

Cloudflare → zona `sacdia.com` → **Caching → Cache Rules**. Los archivos existentes no tienen `Cache-Control`; esta regla los cubre.

| Regla | Condición | Edge TTL | Browser TTL |
|---|---|---|---|
| Catálogo | Hostname = `cdn.sacdia.com` y la ruta empieza por `/honors/`, `/honors_pdf/`, `/master-honors/` o `/classes/` | Ignorar la cabecera, 1 mes | 1 día |

Las insignias (`/achievements/`) quedan sin regla a propósito. Se reemplazan con el mismo nombre de archivo y el backend las sube con `max-age=3600`; una regla larga dejaría visible la insignia anterior.

Un mes no deja imágenes viejas al cambiar una especialidad desde el panel: cada subida crea un archivo con otro nombre y, por tanto, otra URL.

Las carpetas `clases/` y `ranges/` quedan sin regla: ni el código ni las bases de desarrollo y staging las usan (2026-12-28). El backend sube los documentos de clases a `classes/`.

Si subes, reemplazas o borras a mano un archivo, purga su URL en **Caching → Purge Cache**. La regla también guarda las respuestas `404`: si alguien abrió la URL antes de que existiera el archivo, seguiría dando `404` hasta purgarla. Las subidas desde el panel no tienen ese problema, porque su nombre es nuevo cada vez.

## 3. Comprobar

Si responde `403` con `cf-mitigated: challenge`, Cloudflare está pidiendo una verificación de navegador que ni la app ni las etiquetas de imagen pueden resolver. **No cambies las variables del backend hasta quitarla.** Busca la causa en **Security → Analytics → Events** (campo *Service*):

- **Security level** (lo que mostraba la zona el 2026-12-28): es el modo Under Attack. Crea una Configuration Rule con *Hostname* igual a `cdn.sacdia.com` e **I'm Under Attack** en *Off*. El resto de la zona no cambia.
- **Bot Fight Mode**: no admite excepciones por dominio; hay que apagarlo para toda la zona.

Ejecuta esto dos veces con un archivo real:

```bash
curl -s -o /dev/null -D - "https://cdn.sacdia.com/honors/adventurers/images/ADV-ABEJITA-INDUSTRIOSA-ARENA.png"
```

No uses `curl -I`: con ese tipo de petición Cloudflare respondió `DYNAMIC` aunque el archivo sí se guarda en caché.

La respuesta debe ser `200` y, la segunda vez, `cf-cache-status: HIT`. Con la regla del paso 2 activa, `cache-control` dice `max-age=86400` (1 día); `max-age=14400` (4 horas) es el valor general de la zona e indica que la regla no se está aplicando.

## 4. Cambiar las variables del backend

En estas cuatro, cambia **solo el host** y conserva la ruta que ya tengan:

- `R2_PUBLIC_URL_HONORS_IMAGES`
- `R2_PUBLIC_URL_HONORS_PDF`
- `R2_PUBLIC_URL_CLASSES_DOCUMENTS`
- `R2_PUBLIC_URL_ACHIEVEMENTS_BADGES`

Ejemplo: `https://pub-c8aa….r2.dev/honors` pasa a `https://cdn.sacdia.com/honors`. Si alguna apunta a otro host, es otro bucket: no la cambies.

Los valores en uso son `https://cdn.sacdia.com/honors`, `https://cdn.sacdia.com/honors_pdf`, `https://cdn.sacdia.com/classes` y, para las insignias, `https://cdn.sacdia.com`.

**No olvides `https://`.** En las tres primeras, el backend no arranca sin él y el servicio sigue con la versión anterior. La de insignias no se valida al arrancar: revísala a mano.

No toques `R2_PUBLIC_URL_USER_PROFILES` ni las variables `R2_KEY_PREFIX_*`.

Para comprobarlo, sube una imagen a una especialidad desde el panel y pulsa **Guardar**: la dirección guardada debe empezar por `https://cdn.sacdia.com/`.

## 5. Actualizar las URL guardadas

Las especialidades y maestrías guardan la URL completa en la base. Con las variables nuevas en el entorno, desde `sacdia-backend`:

```bash
npx tsx scripts/migrate-storage-urls-to-r2.ts --only honors,master_honors,classes
```

Es un simulacro. Revisa las muestras y los totales: solo debe cambiar el host. Después, añade `--apply`. Se ejecuta una vez por base de datos; en producción, con pausa y confirmación.

Usa siempre `--only`: sin él, el script también revisa fotos de miembros y evidencias.

Aplicado el 2026-12-30: 1,755 direcciones en `development` y 1,736 en `staging` y en `production`. Once PDF de especialidades responden `404`; ya faltaban antes del CDN y están por subir.

## 6. Cerrar `r2.dev`

No es urgente: los archivos del catálogo son públicos a propósito. Hazlo cuando se cumpla todo esto en cada entorno que usa el bucket:

- El backend, el panel y la app desplegados usan `cdn.sacdia.com`, también para la insignia por defecto (`ACHIEVEMENT_DEFAULT_BADGE_URL` en el backend y `kDefaultLockedAchievementBadgeUrl` en la app).
- El paso 5 está aplicado y, al repetir el simulacro, no propone cambios.
- Nadie usa una versión de la app con la insignia anterior.

Después: Cloudflare → R2 → el bucket del catálogo → **Settings → Public Development URL → Disable**. Comprueba el catálogo en la app y en el panel. Si algo falta, vuelve a activarla.

Cerrada el 2026-12-31. El panel ya no admite ningún host `r2.dev` (panel #388).

## Volver atrás

1. Activa la URL `r2.dev`, vuelve a admitir su host en el panel (`next.config.ts` y `optimizable-image.ts`), despliégalo y restaura ese host en las cuatro variables.
2. Repite el paso 5: el script devuelve las URL guardadas al host configurado.
3. La insignia por defecto no depende de las variables: su dirección está escrita en el backend (`ACHIEVEMENT_DEFAULT_BADGE_URL`) y en la app (`kDefaultLockedAchievementBadgeUrl`). Mientras el dominio funcione, no hay que tocarla.
4. Desconecta el dominio solo cuando ninguna URL guardada lo use, el backend desplegado ya no apunte a él y nadie use una versión de la app que lo pida. Como las apps instaladas tardan en actualizarse, lo normal es conservarlo.

## Limpieza de archivos huérfanos

`scripts/cleanup-orphan-honor-assets.ts` reconoce las referencias por nombre de archivo, sin importar el dominio. Aun así, solo mira **una** base de datos: mientras las tres compartan bucket, `--apply` puede borrar archivos que usa otro entorno.
