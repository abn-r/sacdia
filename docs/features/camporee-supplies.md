# Feature: Insumos de camporee

**Estado**: IMPLEMENTADO PARCIAL
**Fecha**: 2026-08-26 (estado verificado 2026-11-13; app actualizada 2026-11-09)
**Módulo backend**: `CamporeeSuppliesModule` (`src/camporee-supplies/`) + fuentes en `PaymentObligationsModule`
**ADR**: [#10 — Bounded context `camporee-supplies`](../api/ARCHITECTURE-DECISIONS.md#10-bounded-context-camporee-supplies-independiente-de-camporee-orders)

> Integrado en `development` en los tres repos: backend `src/camporee-supplies` (migración `20260826120000_camporee_supplies`, permisos en `prisma/seeds/permissions.seed.sql` y `role-permissions.seed.sql`), admin (tab Insumos en la ficha de camporee, `src/components/camporee-supplies`; sin nav global) y app `lib/features/camporee_supplies`.

---

## Descripción

Permite que una **sección inscrita** (`registered|approved`) planifique insumos de cocina (hielo, tortillas, garrafones) por **producto × horario de entrega**, pague un folio **PRINCIPAL** `INS{yyyy}{####}` y ajuste días no congelados con hijos **CHARGE** / **REFUND**. La unidad logística es la sección, no el miembro.

En la app, el plan abre con la **orden de pago** (estimado en borrador; neto y folios INS al enviar). Debajo, **Agregar insumo** (icono +, texto y chevron) abre el sheet de alta; el formulario no vive en la lista. Luego hay un bloque por cada día del camporee y, dentro, los insumos agrupados por horario de entrega.

Desde sacdia-app PR #249 (2026-11-08):

- Cada línea muestra su estado de entrega: «Por entregar», «Entregado: N» (parcial) o «Entregado».
- Las unidades se muestran legibles y en plural (pieza(s), bolsa(s), kg, L), no el código crudo (`UNIT`, `BAG`, `KG`).
- Deslizar hacia abajo recarga el plan (estado de pago y entregas).
- «Enviar plan» pide confirmación. El botón de borrador dice «Guardar».

No reutiliza tablas, folios PED ni permisos de mercancía (`camporee-orders`). Contraste: allá cada línea es un `camporee_member_id`; acá no hay “garrafón de Juan”.

### Superficies

| Superficie | Estado | Evidencia |
|------------|--------|-----------|
| Backend Nest (catálogo, plan, freeze, folio INS, entrega, reportes, PaymentObligations) | En `development` | `src/camporee-supplies` (29 rutas); Jest `src/camporee-supplies` + `src/payment-obligations` |
| Schema / migración | En `development` | `prisma/migrations/20260826120000_camporee_supplies/` |
| Admin (tab Insumos en ficha) | En `development` | `camporee-supplies-tab.tsx`: config, planes, caja, cocina, mark-paid, entrega parcial. **No** impersona submit del club. Desde sacdia-admin PR #300: tras «Entregar» la tabla usa el plan que devuelve el POST; tablas vacías con fila de estado; la unidad se reinicia al agregar producto; caben a 1024 px |
| App (plan en detalle de camporee) | En `development` | `CamporeeSupplyPlanView`: orden de pago; CTA Agregar insumo; insumos por día y horario; alta en sheet |

---

## Requisitos EARS (v1)

1. **WHEN** una sección inscrita abre el plan
   **THE SYSTEM SHALL** exponer un único plan DRAFT o SUBMITTED para esa sección y camporee (secciones del mismo club son independientes).

2. **WHEN** el club arma líneas
   **THE SYSTEM SHALL** exigir `date` + `slot_id` del catálogo del evento + `product_id` + `qty` decimal. El club no inventa horarios. Totales de día y de camporee son derivados.

3. **WHEN** el club envía el plan por primera vez
   **THE SYSTEM SHALL** emitir un único folio PRINCIPAL `INS{yyyy}{####}` (contador propio por LF/año, no PED) y no reescribirlo después.

4. **WHEN** el plan ya está SUBMITTED y cambia una cantidad
   **THE SYSTEM SHALL** crear un hijo CHARGE (aumento) o REFUND (reducción). Qty 0 elimina la línea si no hay entregas.

5. **WHILE** el plan está SUBMITTED
   **THE SYSTEM SHALL** congelar edición de días hoy/pasados; mañana solo si la hora local del camporee es menor que `supply_edit_cutoff_local_time` (default 21:00). DRAFT no congela.

6. **IF** el club intenta editar un día congelado
   **THEN THE SYSTEM SHALL** responder `CAMPOREE_SUPPLIES_DAY_LOCKED`. LF/unión/admin pueden bypasear con `bypass_reason` obligatorio y audit.

7. **WHEN** existe al menos un plan SUBMITTED en el camporee
   **THE SYSTEM SHALL** rechazar PATCH de `unit_cost_centavos` con `CAMPOREE_SUPPLIES_PRICE_LOCKED`.

8. **WHEN** caja registra entrega
   **THE SYSTEM SHALL** aceptar qty parcial a la sección. No exige PRINCIPAL PAID. No hay `delivered_to_member`.

9. **WHEN** un director consulta Pagos pendientes
   **THE SYSTEM SHALL** listar folios INS (CHARGE/PRINCIPAL ISSUED y REFUND) como filas distintas de PED, inscripción y materiales.

10. **IF** el cliente envía pesos, `club_id` o `local_field_id` como autoridad
    **THEN THE SYSTEM SHALL** ignorarlos; el servidor deriva territorio, snapshot de precio y `line_total_centavos` (half-up `qty × unit_cost`).

---

## Permisos

| Permiso | Quién | Uso |
|---------|-------|-----|
| `camporee-supplies:read` | Emisores club + LF (+ unión) + admin | Catálogo, planes, reportes |
| `camporee-supplies:plan` | `director`, `secretary`, `secretary-treasurer` | DRAFT, submit, adjust días abiertos |
| `camporee-supplies:configure` | LF organizador; unión si el evento es de unión; admin | Slots, productos, corte |
| `camporee-supplies:review-pay` | `director-lf`, `assistant-lf`, admin | Mark-paid, bypass freeze |
| `camporee-supplies:deliver` | Mismos de review-pay | Check-in parcial |

Emisores de club **no** incluyen deputy-director, treasurer ni counselor.

Desde 2026-11-04 (fase 5 de la remediación RBAC, backend PR #615): las rutas de insumos declaran `bind` de camporee en el guard (`camporee`, `union_camporee_participant`; las que eran `active_assignment` pasan a tipo `camporee` / `union_camporee`). `GET …/supply-catalog`, `GET …/supply-plans`, `GET …/supply-reports/{kitchen,cash}` y `PATCH …/supply-plan/lines` (local y unión) responden 403 `GUARD_CLUB_SCOPE_REQUIRED` fuera del ámbito del camporee (404 `CAMPOREE_NOT_FOUND` / `CAMPOREE_UNION_CAMPOREE_NOT_FOUND` si no existe); los directores de una unión que no organiza pierden el bypass en planes de insumos; el código del guard precede a `CAMPOREE_SUPPLIES_*` en casos cross-tenant.

El ajuste (`PATCH …/supply-plan/lines`) es de tipo `camporee` / `union_camporee`, no `global`: un guard `global` ignora los permisos del cargo de club y la directiva recibía 403 al ajustar su propio plan (sacdia-backend #766). El ámbito no cambia.

División (`director-dia`, `assistant-dia`) solo lee: con `camporee-supplies:read` ve planes y reportes de los camporees de su territorio; crear, editar o cerrar un plan responde 403 (sacdia-backend #766).

---

## HTTP (prefijo `/api/v1`)

Rutas duales `camporees/:id` y `union-camporees/:id` salvo mark-paid.

- `GET …/supply-catalog`
- `PATCH …/supply-settings`
- `POST|PATCH …/supply-slots`, `POST|PATCH …/supply-products`
- `GET|PUT …/supply-plan` (club, `active_assignment`)
- `POST …/supply-plan/submit`
- `PATCH …/supply-plan/lines` (club o LF; `bypass_reason` si freeze)
- `GET …/supply-plans`
- `POST …/supply-lines/:lineId/deliveries`
- `GET …/supply-reports/kitchen?date=`
- `GET …/supply-reports/cash`
- `POST /camporee-supply-payments/:paymentId/mark-paid`

Ver [`ENDPOINTS-LIVE-REFERENCE.md`](../api/ENDPOINTS-LIVE-REFERENCE.md) §camporee supplies.

---

## Plan de insumos en la app

- **Saldo**: con ajustes pendientes, la app suma los folios emitidos con su signo y rotula «A pagar» o «Por reembolsar»; sin pendientes dice «Pagado» (sacdia-app #342).
- **Producto repetido**: al elegir un producto y horario que ya está en el plan, la hoja muestra la cantidad actual y el botón dice «Actualizar cantidad».
- **Borrador**: salir con cambios sin guardar pide confirmación, y vaciar un borrador guardado no lo vuelve a llenar.
- **Sección visible**: los planes y reportes traen `club_type_name`, y el panel muestra de qué sección es cada plan (sacdia-backend #766, sacdia-admin #380).

---

## Supervisión territorial en la app

Unión configura la hora de corte, los horarios y los productos de insumos de un camporee de unión desde la app (`camporee_supplies.configure`). Los planes y reportes de insumos siguen en el panel. Ver [supervision-territorial.md](supervision-territorial.md).

## Fuera de v1

Paquete físico de notas junto a inscripción, venta de no reclamado, líneas nominadas a miembro, nav global “Insumos” en admin.

## Decisión abierta: cancelación de plan y reembolsos

No existe ruta para cancelar un plan de insumos (verificado 2026-11-13 en `src/camporee-supplies/{config,plans}.controller.ts`: solo `PUT/GET/submit` del plan, `PATCH …/supply-plan/lines`, entregas, reportes y `mark-paid`). Un plan enviado y pagado no se puede revertir por API. Hasta decidir la política de reembolsos, la cancelación y el reembolso quedan fuera de alcance.
