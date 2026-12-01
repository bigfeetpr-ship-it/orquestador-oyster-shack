# Conector Clover MCP · `OYSTER_SHACK_CLOVER`

- **Código:** repo `bigfeetpr-ship-it/Oyster-shack-clover-mcp.zip` (se renombró con "O" mayúscula; si Vercel deja de desplegar, revisar la conexión del repo ahí).
- **Despliegue:** Vercel (auto-deploy desde `main`).
- **Clon para Casa Lucca:** `bigfeetpr-ship-it/csa-lucca-clover-mcp` (conector `Casa_Lucca_MCP`). Aplicarle los mismos arreglos.
- El código del conector **no se copia aquí** para no romper el despliegue de Vercel; este repo solo lo documenta.

## Herramientas
| Lectura | Escritura (solo con confirmación de Joseph) |
|---|---|
| `sales_by_item`, `daily_sales_tips`, `daily_closeout` (cierre por tender, marcas de tarjeta, cash esperado, IVU, batch), `cash_log` (Cash Log: cash removido/añadido, aperturas sin venta, por empleado y nota), `removed_items` (platos removidos: voids con quién quitó, quién aprobó, razón y mesa + refunds de línea), `search_orders`, `get_order`, `menu_audit`, `search_items`, `get_item`, `list_categories`, `list_modifier_groups`, `list_tax_rates`, `list_devices` | `create_item`, `update_item`, `set_items_hidden`, `delete_hidden_items`, `set_item_categories`, `set_item_modifier_groups`, `create_category`, `update_category`, `delete_category`, `create_modifier_group`, `update_modifier_group`, `delete_modifier_group`, `add_modifiers_to_groups`, `remove_modifier_from_groups`, `update_modifier`, `set_modifier_availability` |

## Arreglos hechos (11–12 nov 2026)
1. **Órdenes abiertas:** el conector confiaba en `paymentState`, que se queda en OPEN aunque la orden esté pagada (decía 49 abiertas; había 1). Ahora compara cada orden con sus pagos (un pago después de medianoche cuenta). Separa: sin pagar · pago parcial con balance · vacías en $0, con hora, empleado y mesa.
2. **Historial >90 días:** Clover deja de *listar* órdenes de más de ~90 días aunque pidas un solo día; los pagos sí siguen. `sales_by_item`, `search_orders` y `menu_audit` ahora recuperan las órdenes viejas desde sus pagos y las piden una por una.
   - Solo recupera órdenes **cobradas**.
   - Más lento: un día fuerte puede necesitar 2 llamadas (`next_offset`).
   - Máximo 85 días por llamada.

## Cambios
- 17 nov 2026: nueva herramienta `daily_closeout` para el cierre diario; el reporte diario la usa en la sección 4.
- 18 nov 2026: nueva herramienta `cash_log` (endpoint `/cash_events`). Cuadre de caja: `daily_closeout.cash.expected_in_drawer` − `cash_log.cash_removed` + `cash_log.cash_added`. Si da 401/403, al token le falta permiso de lectura de cash/pagos.
- 1 dic 2026: nueva herramienta `removed_items` (endpoint `/voided_line_items`, filtro `deletedTime`; intenta `deleteType=ALL` y cae a sin filtro/expand si Clover da 400). Junta voids y refunds de línea por día, plato, empleado y razón. La usa la pestaña Removidos de TOS Stats. Montos = precio × cantidad, sin modificadores, IVU ni propina. Probado 1 dic 2026: refunds OK; voids NO — `/voided_line_items` devuelve 400 "Account not found" con el API token de merchant (Clover no soporta ese endpoint con merchant tokens; funciona con token OAuth de una app). Para ver voids hace falta una app de Clover con OAuth. Mientras tanto la herramienta devuelve los refunds y `voids_error`.

## Trampas conocidas
- `open_unpaid` de `daily_sales_tips` sigue dando un conteo incorrecto: no usar; las abiertas salen de `search_orders`.
- Respuestas paginadas: si `complete=false`, repetir con `offset=next_offset`.
