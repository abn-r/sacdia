# Configuración del sistema (`system_config`)

**Estado**: IMPLEMENTADO
**Verificado contra código**: 2026-12-18 (rama `development`; Configuración V2: sacdia-backend #760, sacdia-admin #372)

## Descripcion de dominio

`system_config` es una tabla clave-valor para parámetros operativos y *feature flags* que se cambian sin desplegar: activar crons, días de vencimiento, topes de puntaje, visibilidad de rankings. Los módulos la leen directamente con Prisma o con `SystemConfigService.get(key)`. Desde el admin solo se editan valores de claves que ya existen y que están en el catálogo tipado (`src/system-config/system-config.catalog.ts`).

> [!NOTE]
> Las banderas de perfiles familiares (`FAMILY_TEEN_LOGIN_ENABLED`, `FAMILY_LINKED_DEVICE_ENABLED`, `FAMILY_DIRECTOR_CREATE_MINOR_ENABLED` y, desde la Fase 4, `FAMILY_MAJORITY_RELEASE_ENABLED` y `FAMILY_MAJORITY_RELEASE_DRY_RUN`) **no** viven en `system_config`: son variables de entorno que el servidor lee al arrancar, así que cambiarlas exige reiniciar. Ver `docs/features/family-profiles.md` y `docs/deployment/DEPLOYMENT-GUIDE.md`, §0.6.

## Que existe (verificado contra codigo)

### Backend (`src/system-config/`)

Controller con `JwtAuthGuard` + `GlobalRolesGuard` y `@SkipPermissions` (no usa permisos RBAC).

| Método | Ruta (`/api/v1`) | Rol global |
|---|---|---|
| GET | `/system-config` | `admin`, `super-admin` |
| GET | `/system-config/:key` | `admin`, `super-admin` |
| GET | `/system-config/:key/history` | `admin`, `super-admin` |
| PATCH | `/system-config/:key` | `admin`, `super-admin` |

`admin` admite también `assistant-admin` por alias del guard.

Reglas verificadas:

- `PATCH` solo actualiza `config_value` (texto no vacío, máximo 500 caracteres). No crea claves: si no existe responde `SYSTEM_CONFIG_NOT_FOUND`.
- **Catálogo tipado** (`system-config.catalog.ts`, Configuración V2): una entrada por clave que el código lee, con `type` (`boolean`, `integer`, `enum`, `field_list`, `json`, `string`), `min`/`max`/`unit`, `options`, `topic` (`investiture`, `reports`, `ranking`, `membership`, `finance`, `notifications`), `impact` (`high` o `normal`) y `readers` (`cron`, `panel`, `app`). Los rangos salen de cómo cada lector usa el valor; donde el lector no pone tope, el tope es un límite razonable de producto.
- **`GET /system-config`** devuelve cada fila con `meta` (la entrada del catálogo, `null` si la clave no está) y `last_change` (`{ at, actor_user_id, actor_name }` del último cambio auditado, o `null`) y `change_count` (cuántos cambios auditados tiene la clave; `0` si ninguno), todo en una sola consulta. El tipo de la fila viaja como `config_type`.
- **`PATCH` valida** antes de escribir y guarda el valor canónico: `boolean` solo `true`/`false`; `integer` entero dentro de `min`..`max`; `enum` una de las `options`; `json` JSON válido; `field_list` (`field_payment_orders_v1`) ids de Campos locales activos, separados por coma o como arreglo JSON, guardados como arreglo JSON ordenado y sin duplicados. Errores: 400 `SYSTEM_CONFIG_INVALID_VALUE` (con `type`, `reason`, `min`, `max`, `options`), 400 `SYSTEM_CONFIG_UNKNOWN_KEY` (clave fuera del catálogo: un error de dedo en el panel ya no es un cambio silencioso) y 409 `SYSTEM_CONFIG_MANAGED_ELSEWHERE` (`notifications.category_settings` se edita en Notificaciones › Avisos y su `PATCH` aquí se rechaza).
- **Auditoría**: cada cambio escribe una fila `audit_logs` (`entity_type` `system_config`, acción `SYSTEM_CONFIG_UPDATED`, `changes { before, after }`, fuente `service`) en la misma transacción que el `UPDATE`; si la auditoría falla, el cambio se revierte. La fila de servicio evita una segunda fila del interceptor HTTP sin valores. La categoría de auditoría es «Sistema».
- **`GET /system-config/:key/history`**: los 20 cambios más recientes de la clave (`[{ at, actor_user_id, actor_name, before, after }]`, el más nuevo primero); 404 `SYSTEM_CONFIG_NOT_FOUND` si la clave no existe.
- `config_value` siempre es texto; cada consumidor lo interpreta (`'true'`, número, JSON). `config_type` en la fila es descriptivo; la validación sale del catálogo, no de esa columna.
- `SystemConfigService.get(key)` devuelve `null` si la clave no existe; los consumidores aplican su propio valor por defecto.
- No hay caché: cada lectura va a la base de datos.

### Claves leídas por el código

| Clave | Consumidor | Uso |
|---|---|---|
| `reports.auto_generate_enabled`, `reports.auto_generate_day` | `monthly-reports` | cron de generación del informe mensual |
| `reports.reminders_enabled` | `monthly-reports` | recordatorios de informe mensual |
| `reports.quarterly_auto_generate_enabled`, `reports.annual_auto_generate_enabled` | crons de informes trimestral y anual | `'true'` vía la migración `20261112120000_periodic_reports_from_monthly` (aplicada en `development`, `staging` y `production` el 2026-11-12); ver [informes-trimestrales-anuales.md](informes-trimestrales-anuales.md) |
| `reports.periodic_freeze_grace_days` | crons de informes trimestral y anual | Días tras el fin del trimestre o año eclesiástico antes de congelar el informe (`finalized`); entero >= 0, por defecto `15` (valor inválido cae a 15). La migración no pisa un valor ya ajustado |
| `ranking.recalculation_enabled`, `ranking.activities_registered_target` | `annual-folders` (rankings y calculadores de puntaje) | clasificación de clubes |
| `member_ranking.recalculation_enabled`, `member_ranking.member_visibility`, `member_ranking.top_n` | `member-rankings` | ranking de miembros |
| `scoring.category_max_points_cap` (defecto 20) | `scoring-categories` | tope de puntos por categoría |
| `field_payment_orders_v1` (JSON con `local_field_id`), `field_payment_orders.expiry_days` (defecto 15) | `field-payment-orders` | ver [ordenes-de-pago.md](ordenes-de-pago.md) |
| `camporee_orders.expiry_days` | `camporee-orders` | vencimiento de pedidos |
| `notifications.category_settings` | `notifications` | ajustes por categoría de notificación |
| `membership.pending_timeout_days` | `membership-requests` | vencimiento de solicitudes |
| `activity_reminder_minutes_before` | `activities` | recordatorio de actividad |
| `investiture.min_approval_percentage` | `validation` | umbral de requisitos aprobados |

Las claves `investiture.min_monthly_reports` y `ranking.finance_closing_deadline_day` ya no existen: ningún proceso las leía y la migración `20261218160000_system_config_v2` las borra (aplicada en Neon `development`, `staging` y `production` el 2026-12-18).

Origen de las filas: `prisma/seeds/system-config.seed.sql` y migraciones (`20260324021443_add_club_enrollments_and_config`, `20260427120000_quarterly_annual_reports`, `20260428000200_ranking_system_config`, `20260429000002_enrollment_rankings_seeds`, `20260601090000_scoring_category_cap`, `20260812220000_field_payment_orders`, `20261112120000_periodic_reports_from_monthly`, `20261218160000_system_config_v2`). El seed (`system-config.seed.sql`) solo refresca `description` y `config_type`: ya no pisa `config_value`, así que volver a correrlo conserva lo que un admin cambió desde el panel.

### Admin

Configuración V2 (sacdia-admin #372). `/dashboard/configuration` deja de redirigir y pasa a ser «Resumen»: una línea por área que el usuario puede abrir (Ventana y pastores: estado de la ventana por Campo, distritos sin pastor y pastores cuya cuenta perdió el rol; Logros: cuántos prendidos y apagados y el más obtenido; Variables: total y último cambio) y enlaces a Plantillas de carpeta, Categorías de puntaje y Requisitos por rol. El riel queda: Resumen, Investidura (Ventana y pastores, Plantillas), Evaluación (Logros, Categorías de puntaje, Requisitos por rol) y Sistema (Variables).

- `/dashboard/configuration/variables`: lista las claves y edita su valor (`src/lib/api/system-config.ts`).
  - El panel leía `value_type` mientras la API envía `config_type`, así que toda variable se dibujaba como texto; ahora el control sale de `meta.type` (interruptor, número con rango y unidad, opciones, lista de Campos o JSON).
  - Cada variable muestra una frase del efecto que sigue al borrador, chips de quién la lee (proceso programado, panel, app), el último cambio y una hoja de historial con «antes → después» (`GET /system-config/:key/history`).
  - Cada variable se guarda por separado, tras un AlertDialog con «antes → después»; las de impacto alto (`meta.impact = high`) agregan una advertencia.
  - `notifications.category_settings` no se edita aquí: solo enlaza a Notificaciones › Avisos.

### App móvil

- Sin consumo.

### Base de datos

- `system_config`: `config_key` (PK), `config_value`, `description`, `config_type` (por defecto `string`), `updated_at`.

## Gaps y pendientes

Cerrados por Configuración V2 (sacdia-backend #760, sacdia-admin #372):

- Quién cambió un valor y el valor anterior: ahora quedan en `audit_logs` (`SYSTEM_CONFIG_UPDATED`, `before`/`after`) y se leen con `GET /system-config/:key/history`.
- Validación por tipo: el catálogo valida tipo, rango y opciones en el `PATCH`; un valor inválido ya no se guarda.
- `investiture.min_monthly_reports` y `ranking.finance_closing_deadline_day` (ningún código las leía) se borraron.
- Las cinco claves que el código leía sin fila (`reports.reminders_enabled`, `activity_reminder_minutes_before`, `membership.pending_timeout_days`, `camporee_orders.expiry_days`, `ranking.activities_registered_target`) tienen fila desde la migración `20261218160000_system_config_v2` (`ON CONFLICT DO NOTHING`), con el valor por defecto del código, y por eso aparecen en el panel. `notifications.category_settings` la crea su propio servicio al guardar ajustes.
- La descripción de `field_payment_orders_v1` decía otra cosa; la migración la corrige («Lista JSON de ids de campos locales que cobran los camporees con órdenes de pago territoriales»).
