---
title: "Planes y precios de CFDI Express | Facturación electrónica"
description: "Planes de CFDI Express por volumen: Standard, Plus, Pro y Enterprise, con cargo mensual, CFDIs incluidos y costo por CFDI adicional. Prueba de 7 días."
---
# Planes y Precios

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

- **Standard / Discounted / VIP**: cada CFDI timbrado genera un cargo de uso de **$0.10 USD** (pay-as-you-go) además de la suscripción mensual.
- **Plus / Pro / Enterprise**: los CFDIs dentro de tu cupo incluido no generan cargo. Al rebasar el cupo, cada CFDI adicional se cobra a la tarifa de excedente correspondiente.

El registro del uso ocurre automáticamente cuando se timbra un CFDI (no se factura a tiendas en modo desarrollo de Acromático). Si necesitas ver tu consumo, entra a las [Configuraciones](/docs/configuraciones) para revisar tu plan y el identificador de tu línea de uso.

## Cambiar de plan

1. Entra a **Configuraciones** dentro de CFDI Express y localiza la sección de tu plan.
2. Selecciona el plan de destino (Plus, Pro, Enterprise) o usa los atajos para regresar a Standard.
3. Se abrirá la confirmación de Shopify (suscripción recurrente + línea de uso). Acepta y quedarás en el nuevo plan.

<!-- TODO: captura — sección de plan en Configuraciones y pantalla de confirmación de cambio de plan de Shopify -->
![TODO: Cambio de plan en Shopify](TODO-screenshot)
<!-- ENDTODO -->

> Si tu tienda está en un plan **Discounted** o **VIP**, verás únicamente tu plan convenido y no podrás cambiar desde la app; contáctanos para ajustes.

## ¿Qué cuenta como un CFDI?

- Cada **CFDI de ingreso** timbrado (incluye facturación al público en general).
- Cada **[Complemento de Pago](/docs/complementos-de-pago)** timbrado.
- En [Modo Flow](/docs/modo-flow-cfdi-express-para-usar-tu-propio-pac-de-facturacion), cada solicitud de facturación recibida también registra uso (aun cuando el timbrado lo hace tu PAC).
- Las **cancelaciones** registran un ajuste: el uso facturado por el CFDI cancelado se decrementa cuando el CFDI se cancela.

Si tienes dudas o requieres un plan a la medida (grandes volúmenes o acuerdos corporativos), contáctanos a través de [Acromático Development](https://acromatico.dev).