---
title: "Facturación desde la página de Estado de Orden | CFDI Express"
---
# Facturación desde la página de Estado de Orden de Shopify

Además de la [Thank You Page](/docs/facturacion-checkout-thank-you-page), CFDI Express puede aparecer en la **Order Status Page** (la página de estado de orden) del Checkout de Shopify. Esta superficie es útil para que el cliente solicite su factura **después** de haber salido del checkout, por ejemplo, al revisar el estado de su orden desde el historial de su cuenta. Para activar este formulario, sigue los siguientes pasos:

1. Después de haber instalado CFDI Express, ve a las configuraciones generales de tu tienda. Da click en "Checkout". Ahí te aparecerá una ventana con los diferentes checkouts que tienes disponibles para configurar.

2. En tu check out, que esté publicado, da click en "Customize" o "Personalizar".
[Personalización de Checkout](https://cdn.shopify.com/s/files/1/0804/5540/1763/files/Acr_2025-09-22_at_16.17.05.png?v=1758579434)

3. Dentro del personalizador de Checkouts, da clic en el menú que se encuentra arriba en el centro de la página donde dice Checkout. Se desplegará una lista de pantallas, entre ellas la **Order Status Page**. Da clic en la Order Status Page.
[Lista de páginas para editar](https://cdn.shopify.com/s/files/1/0804/5540/1763/files/Acr_2025-09-22_at_16.17.45.png?v=1758579537)

4. Dentro de la Order Status Page, en la barra de navegación izquierda, da click en "Secciones" y, en la sección "Main", da click en "Agregar block". Ahí aparecerá el formulario de facturación de CFDI Express.
[Bloque de Formulario de Order Status Page](https://cdn.shopify.com/s/files/1/0804/5540/1763/files/Acr_2025-09-22_at_16.20.15.png?v=1758579662)

5. Arrastre el formulario a la posición que desees para colocarlo.
![Posicionamiento de formulario](https://cdn.shopify.com/s/files/1/0804/5540/1763/files/Acr_2025-09-22_at_16.22.08.png?v=1758579760)

El **Formulario de autofacturación** no pide el número de pedimento. Si el producto o la variante ya lo tienen, la factura lo incluye. Guía: [Pedimentos de importación](/docs/pedimentos-de-importacion).

> Diferencia con la Thank You Page: la Thank You Page aparece una sola vez, justo tras pagar. La Order Status Page queda disponible cuando el cliente regresa a consultar el estado de su orden, por lo que es ideal para los clientes que no facturaron de inmediato. Ambas respetan las [reglas de periodo de facturación](/docs/configuraciones) que configuraste.

## Órdenes en dólares

Desde la versión **3.29.0**, el formulario también aparece en las órdenes cobradas en **dólares (USD)**, en la página de estado de orden y en la [Thank You Page](/docs/facturacion-checkout-thank-you-page). La factura sale en USD cuando tu tienda factura en dólares: la moneda de la tienda es el dólar, o activaste **Facturar en dólares (USD) las órdenes cobradas en dólares** en [Configuraciones](/docs/configuraciones). Si no, sale en pesos.

Si la moneda de la orden no se puede facturar, el cliente ve un aviso con el motivo y la indicación de contactar a la tienda.

- Embed:
  <iframe width="100%" style="aspect-ratio:16/9;" src="https://www.youtube.com/embed/iKweIA7HyHI?si=SG-PAU9U4-CwvAZM&amp;start=254" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
- Link:
  https://youtu.be/iKweIA7HyHI?si=psdb9qSMODcNfRrs
