---
title: "Facturación desde el POS de Shopify | CFDI Express"
---
# Facturación desde el POS (Punto de Venta) de Shopify

Una de las funcionalidades más poderosas y que diferencian a CFDI Express de otras herramientas de facturación en Shopify es la integración directa con el POS (Punto de Venta) de Shopify. Esto permite a los usuarios generar facturas electrónicas de forma automática y rápida desde el propio POS de Shopify, sin necesidad de salir de la plataforma.

El formulario de facturación del POS de Shopify aparece automáticamente cuando un cliente realiza una compra en tienda física, el vendedor o cajero termina la venta en el POS y este muestra la página de confirmación de la venta, la cual incluye un botón para generar el CFDI tomando los datos del cliente y la venta.

Si el cliente pide la factura al pagar, regresa días después o no la pide, los tres casos están en [cómo facturar en Shopify POS](/blog/facturar-shopify-pos).

## Configuración

> Antes de configurar la integración con el POS de Shopify, asegúrate de haber configurado correctamente el POS de Shopify en tu tienda, si requieres ayuda para implementar Shopify POS no dudes en contactarnos [aquí](https://cal.com/team/acromatico-development/exploration).

Para configurar la integración con el POS de Shopify, sigue estos pasos:

1. Inicia sesión en tu cuenta de Shopify.
2. Ve a la sección "Canales de Venta" y busca "Point of Sale".
   ![Point of Sale](https://videos.acromatico.dev/api/images/assets/edbb4ddc-3de4-47f1-9f1e-c1759f234023.png)
3. Haz clic en "Configuraciones" y busca "POS Apps".
   ![POS Apps](https://videos.acromatico.dev/api/images/assets/db13a736-414f-49aa-a4f0-e08846f4770a.png)
4. Busca CFDI Express en la lista de aplicaciones y haz clic en ella.
   ![CFDI Express POS App](https://videos.acromatico.dev/api/images/assets/76e66e77-5878-4fce-afbf-054d3e340058.png)
5. Haz clic en "Agregar", el estatus de la aplicación aparecerá como agregada.
   ![Agregar CFDI Express POS App](https://videos.acromatico.dev/api/images/assets/4e9d69fc-914b-40f2-b83d-1c03d2053e41.png)
   ![CFDI Express POS App agregada](https://videos.acromatico.dev/api/images/assets/58a15159-2cc2-4cd8-a7fa-403c2a0d1a11.png)

Eso es todo, ahora puedes generar facturas electrónicas desde el POS de Shopify. El recorrido de la factura en caja, de una orden ya cerrada y de la factura global está en [facturar ventas de Shopify POS con CFDI 4.0](/blog/facturar-shopify-pos).

**CFDI / Factura** (después de la venta) y **CFDI / Factura (Órdenes)** incluyen los pedimentos que ya están en el producto o en la variante. Esas pantallas no tienen un campo para editarlos. Guía: [Pedimentos de importación](/docs/pedimentos-de-importacion).

Desde la versión **3.27.0**, si el pedido ya está en una factura global y alguien intenta facturarlo en el POS, la app le explica que la compra ya está facturada y que la factura a nombre del cliente la emites tú desde la app. No timbra otra. La factura global es de **Plus**, **Pro** y **Enterprise**. En el plan **Básico** cada venta a público en general es un CFDI por pedido. El paso está en [Notas de crédito](/docs/notas-de-credito).

## Video Tutorial

- Embed:
  <iframe width="100%" style="aspect-ratio:16/9;" src="https://www.youtube.com/embed/UjpmQC0FTXA?si=jS2wxpUN7lLaFUc_" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
- Link:
  https://youtu.be/UjpmQC0FTXA?si=A4cMrCf6EnkhsVPV
