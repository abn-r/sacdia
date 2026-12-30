# CDN para los archivos públicos del catálogo

> **Estado real (revisado 2026-12-29)**: código en `development` (backend #780, panel #385) y Cloudflare configurado; falta desplegar el panel, cambiar las variables y actualizar las URL guardadas. Pasos en `docs/runbooks/r2-catalog-cdn.md`.

## Objetivo

Servir especialidades, maestrías, clases e insignias desde la caché de Cloudflare. Hoy salen de `r2.dev`, que Cloudflare limita y reserva para desarrollo, y que no ofrece caché.

## Decisiones

| Tema | Decisión | Motivo |
|---|---|---|
| Dominio | `cdn.sacdia.com` | La versión anterior usaba `sacdia.app`, que no tiene DNS activo. `sacdia.com` ya usa los DNS de Cloudflare |
| Cantidad de dominios | Uno | El catálogo de desarrollo y staging vive en un solo bucket |
| Fotos de miembros | Fuera | Datos personales, también de menores; una foto borrada seguiría en caché |
| Archivos con nombre único | `public, max-age=31536000, immutable` | El nombre nunca se reutiliza |
| Insignias | `public, max-age=3600` | Se sobrescriben con el mismo nombre; como inmutables, la anterior se vería durante un año |
| URL guardadas | Se actualizan con `scripts/migrate-storage-urls-to-r2.ts` | Evita reescribirlas en cada servicio que las devuelve |

## Cambios de código

- **Backend**: `R2FileStorageService.upload()` envía `Cache-Control` solo en `HONORS_IMAGES`, `HONORS_PDF`, `CLASSES_DOCUMENTS` y `ACHIEVEMENTS_BADGES`. El script de URL cubre también `master_honors.master_image`. La limpieza de huérfanos compara por nombre de archivo, para no tomar por huérfano un archivo en uso guardado con otro dominio.
- **Panel**: `cdn.sacdia.com` permitido en la CSP y en el optimizador de imágenes. `r2.dev` se mantiene.
- **Insignia por defecto**: el backend y la app la piden a `cdn.sacdia.com`. La app no necesita más cambios.

## Fuera de alcance

Caché de la API, Redis, Cloudflare Images y fusión de buckets.
