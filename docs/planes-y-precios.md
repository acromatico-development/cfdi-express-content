---
title: "Planes y precios de CFDI Express: app de Shopify y API/MCP"
description: "Conoce los planes y precios de CFDI Express: la app de Shopify con planes por volumen y la API/MCP con saldo prepagado, paquetes de timbres y sandbox gratis."
---
# Planes y Precios

CFDI Express tiene dos productos con cobro distinto. La [App de Shopify](#app-de-shopify) usa planes mensuales en USD que cobra Shopify. La [API y MCP](#api-y-mcp) usa saldo prepagado en MXN, sin mensualidad.

<h2 id="app-de-shopify">App de Shopify para tiendas</h2>

CFDI Express ofrece varios planes conforme al volumen de facturación de tu negocio. La facturación se gestiona a través del sistema de pagos de Shopify y aparece en tu estado de cuenta como una suscripción de app con un cargo recurrente más un cargo por uso (pay-as-you-go) cuando aplica.

## Resumen de planes

| Plan | Cargo mensual | CFDIs incluidos | Costo por CFDI adicional |
|---|---|---|---|
| **Standard** | $15 USD/mes + $0.10 USD por CFDI | — (pay-as-you-go) | $0.10 USD |
| **Plus** | $99 USD/mes | 1,500 | $0.08 USD |
| **Pro** | $250 USD/mes | 5,000 | $0.06 USD |
| **Enterprise** | $500 USD/mes | 13,000 | $0.04 USD |

> Todos los nuevos comercios disponen de una **prueba de 7 días** en el plan Standard. Existen también planes **Discounted** y **VIP** para tiendas convenidas con CFDI Express.

La **facturación global** (juntar ventas a público en general en facturas de hasta 1,000 órdenes, a mano, con la acción de Flow o con la plantilla diaria desde la app **3.28.0**) está en **Plus**, **Pro** y **Enterprise**. La guía está en [Facturación global mensual](/docs/facturacion-global-mensual). El plan **Standard** (Básico) sigue incluyendo la facturación al público en general orden por orden: un CFDI por orden, a mano o con la plantilla de Shopify Flow. Esa guía está en [Facturación al público en general](/docs/facturacion-al-publico-en-general-manual-y-automatica).

## ¿Cómo se cobra?

- **Standard / Discounted / VIP**: cada uso genera un cargo de **$0.10 USD** (pay-as-you-go) además de la suscripción mensual.
- **Plus / Pro / Enterprise**: los usos dentro de tu cupo incluido no generan cargo. Al rebasar el cupo, cada uso adicional se cobra a la tarifa de excedente correspondiente.

Un uso es cualquier movimiento de CFDI: timbrar, cancelar o generar un reporte. La lista completa está en [¿Qué cuenta como un CFDI?](#que-cuenta-como-un-cfdi). El registro del uso ocurre automáticamente en cada movimiento (no se factura a tiendas en modo desarrollo de Acromático). Si necesitas ver tu consumo, entra a las [Configuraciones](/docs/configuraciones) para revisar tu plan y el identificador de tu línea de uso.

## Cambiar de plan

1. Entra a **Configuraciones** dentro de CFDI Express y localiza la sección de tu plan.
2. Selecciona el plan de destino (Plus, Pro, Enterprise) o usa los atajos para regresar a Standard.
3. Se abrirá la confirmación de Shopify (suscripción recurrente + línea de uso). Acepta y quedarás en el nuevo plan.

<!-- TODO: captura — sección de plan en Configuraciones y pantalla de confirmación de cambio de plan de Shopify -->
![TODO: Cambio de plan en Shopify](TODO-screenshot)
<!-- ENDTODO -->

> Si tu tienda está en un plan **Discounted** o **VIP**, verás únicamente tu plan convenido y no podrás cambiar desde la app; contáctanos para ajustes.

<h2 id="que-cuenta-como-un-cfdi">¿Qué cuenta como un CFDI?</h2>

Cada uno de estos movimientos registra **un uso**:

- Cada **CFDI de ingreso** timbrado. Incluye la facturación al público en general y la [factura global](/docs/facturacion-global-mensual): cada CFDI global es un uso, sin importar cuántas órdenes agrupe.
- Cada **[Nota de Crédito](/docs/notas-de-credito)** timbrada.
- Cada **[Complemento de Pago](/docs/complementos-de-pago)** timbrado.
- Cada **[reporte](/docs/reportes)** generado, desde la pantalla de Reportes o con la acción de Shopify Flow «Generar reporte». Un reporte que falla, o uno de un periodo sin datos, no cuenta.
- Cada **cancelación** (de un CFDI de ingreso, una factura global, una nota de crédito o un complemento de pago). La cancelación es un uso adicional: **cancelar no devuelve el uso** del CFDI original.
- En [Modo Flow](/docs/modo-flow-cfdi-express-para-usar-tu-propio-pac-de-facturacion), cada envío de datos fiscales a tu flujo, aunque el timbrado lo haga tu PAC.

Por ejemplo, una factura que timbras y después cancelas son **dos usos**.

<h2 id="planes-en-modo-flow">Planes en Modo Flow</h2>

En [Modo Flow](/docs/modo-flow-cfdi-express-para-usar-tu-propio-pac-de-facturacion) solo aplica el plan **Standard**: $15 USD/mes + $0.10 USD por uso. Plus, Pro y Enterprise no aplican porque incluyen timbres, y en Modo Flow el timbre lo paga el comercio a su propio PAC.

Si tienes dudas o requieres un plan a la medida (grandes volúmenes o acuerdos corporativos), contáctanos a través de [Acromático Development](https://acromatico.dev).

<h2 id="api-y-mcp">API y MCP</h2>

La API y el servidor MCP se pagan con saldo prepagado, sin mensualidad ni cuota de módulo. Todos los precios son en MXN con IVA incluido y el saldo no vence. Cada timbre consume $1 MXN de saldo.

### Modo de pruebas gratis

La llave `sk_test_` timbra contra el sandbox sin costo y es ilimitada. La cuenta arranca con saldo de pruebas, así que no hace falta recargar para probar todo el flujo. La llave `sk_live_` emite CFDIs reales con validez fiscal. En MCP, `https://api.cfdi.express/mcp/test` también es gratis.

### Recarga libre

$1 MXN por timbre, IVA incluido, de $100 a $100,000 MXN por recarga, con tarjeta vía Stripe. La guía está en [Recargar saldo](https://cfdi.express/docs/api/recargar-saldo).

### Paquetes fijos

Cada paquete acredita su número de timbres × $1 de saldo. Solo se venden en estas cantidades: no hay cantidades intermedias ni descuentos automáticos por volumen.

| packageId | Timbres | Precio (MXN, IVA incluido) | Saldo acreditado |
|---|---|---|---|
| `timbres_1000` | 1,000 | $800 | $1,000 |
| `timbres_5000` | 5,000 | $4,000 | $5,000 |
| `timbres_10000` | 10,000 | $8,000 | $10,000 |
| `timbres_20000` | 20,000 | $14,000 | $20,000 |
| `timbres_50000` | 50,000 | $35,000 | $50,000 |
| `timbres_100000` | 100,000 | $65,000 | $100,000 |

La referencia está en [Paquetes de timbres](https://cfdi.express/docs/api/paquetes).

### ¿Qué consume saldo?

- Cada **timbre**: facturas, notas de crédito, complementos de pago, recibos de nómina y retenciones.
- Cada **cancelación**: cancelar también consume un timbre.

Si el SAT rechaza el CFDI o el timbrado falla, el reembolso del saldo es automático.

### Importar facturas de otro sistema

Desde la **v1.59.0**, importar una factura timbrada en otro sistema cuesta el 20% del precio por timbre de tu cuenta por cada XML importado: 20 centavos con el precio de lista. Los detalles están en [Importar CFDIs de otros sistemas](/docs/importar-cfdis-de-otros-sistemas).

### ¿Cómo se compra?

Compra saldo desde el [dashboard](https://dash.cfdi.express) o con `POST /v1/billing/checkout_sessions`. Solo el dueño del workspace puede comprar saldo; los demás miembros lo consultan en solo lectura.

Más información en la [sección Precio de la documentación de la API](https://cfdi.express/docs/api#precio) y en [cfdi.express/api](https://cfdi.express/api). Para volúmenes o tratos fuera de esta tabla, escríbenos a [hola@cfdi.express](mailto:hola@cfdi.express).
