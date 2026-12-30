# Runbook: fotos de miembros privadas (`USER_PROFILES`)

> **Estado**: código en `development` (backend #779, panel #384); acceso público del bucket desactivado el 2026-12-29, antes de desplegar. Un entorno que use este bucket con el código anterior muestra iniciales hasta que se complete el paso 1
> **Actualizado**: 2026-12-29

Las fotos de miembros incluyen a menores. Dejan de abrirse con un enlace permanente: la API entrega un enlace firmado que vence a los 15 minutos. Sustituye la decisión del 2026-04-17, descrita en `docs/runbooks/r2-user-profiles-public-flip.md`.

## Cómo funciona

- `USER_PROFILES` tiene `isPublic: false`. Toda respuesta con foto pasa por `src/common/services/member-photo.ts` (`signMemberPhoto`, `withSignedPhoto`).
- `users.user_image` conserva el valor que ya tenía (URL `r2.dev`, URL del endpoint o clave). Solo sirve para encontrar el objeto; no hay que migrar filas ni cambiar variables.
- Las fotos de Google se entregan sin cambios: no están en nuestro bucket.
- Si la firma falla, la API devuelve `null` y los clientes muestran las iniciales.
- `member-photo.coverage.spec.ts` falla cuando un archivo del backend usa `user_image` sin pasar por el firmador.
- La app guarda la foto por su ruta, sin la firma, así que un enlace nuevo no la descarga otra vez. El panel no la pasa por el optimizador de imágenes.

## Orden de activación

El código firma aunque el bucket siga abierto. El orden inverso deja a los usuarios sin fotos.

1. Despliega el backend en **todos** los entornos que usan el bucket. El 2026-12-29 la cuenta tiene un solo bucket `user-profiles`: comprueba el valor de `R2_BUCKET_USER_PROFILES` en desarrollo, QA y producción antes de seguir.
2. Despliega el panel.
3. En cada entorno, abre una lista de miembros y revisa la respuesta: las fotos deben venir de `*.r2.cloudflarestorage.com` con `X-Amz-Signature`. Ninguna debe venir de `r2.dev`.
4. Cloudflare → R2 → `user-profiles` → **Settings → Public Development URL → Disable**. Comprueba también que **Custom Domains** esté vacío.
5. Copia la URL `r2.dev` de una foto guardada en la base y ábrela sin sesión. Debe fallar:

   ```bash
   curl -s -o /dev/null -w '%{http_code}\n' 'https://pub-<hash>.r2.dev/user-profiles/<archivo>'
   ```

6. Abre la app y el panel y confirma que las fotos se ven.

Cuando el acceso público esté cerrado, el host `pub-c0e79f5fa4634581867fab5b0fed605c.r2.dev` se puede quitar de `next.config.ts` y de `optimizable-image.ts` en el panel.

## Volver atrás

Activa otra vez **Public Development URL** en el bucket. No hace falta revertir el código: los enlaces firmados funcionan con el bucket abierto o cerrado.

## Límites

- Un enlace firmado funciona para quien lo tenga hasta que vence. Una foto ya descargada no se puede retirar.
- Los enlaces `r2.dev` copiados antes del paso 4 funcionan hasta ese momento.
- La exportación de datos personales incluye la referencia guardada de la foto, no el archivo ni un enlace utilizable.
