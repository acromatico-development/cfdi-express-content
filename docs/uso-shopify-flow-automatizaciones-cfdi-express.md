---
title: "Uso de Flow para automatizaciones | CFDI Express"
---
# Uso de Flow para automatizaciones con CFDI Express

Shopify Flow es la herramienta de Shopify que permite construir flujos de trabajo automatizados a partir de **disparadores** (triggers) y **acciones**. CFDI Express se integra con Shopify Flow para que puedas automatizar el timbrado, la cancelación, la facturación al público en general y los reportes, todo sin código.

## Disparadores (triggers) que emite CFDI Express

Estos eventos los dispara el app. Los usas como punto de partida de tus automatizaciones:

- **`cfdi-created`** — se dispara cuando un CFDI es timbrado con éxito (en Modo PAC). Incluye RFC receptor, razón social, régimen, código postal, método/tipo de pago, uso CFDI, correo, UUID, URL de descarga del ZIP, URL de la CSF y dirección completa si se capturó.
- **`cfdi-deleted`** — se dispara cuando un CFDI es cancelado. Incluye la referencia de la orden.
- **`cfdi-flow-mode`** — se dispara cuando llega una solicitud de facturación en [Modo Flow](/docs/modo-flow-cfdi-express-para-usar-tu-propio-pac-de-facturacion). Lleva los datos fiscales del cliente para que tu automatización los reenvíe a tu PAC.
- **`report-generated`** — se dispara cuando un [reporte](/docs/reportes) de CFDIs/complementos termina de generarse. Si el reporte falla, este disparador no se dispara. Incluye `startdate` y `enddate` (en formato es-MX con hora de México, por ejemplo `1 oct 2026, 00:00:00`, no en ISO), `reporturl` (solo la liga del CSV; el Excel se descarga en CFDI Express › Reportes), `recordcount`, `title`, `reportid` y `origen` (`flow` o `manual`).
- **Facturación global terminada** — se dispara cuando termina una corrida de [facturación global mensual](/docs/facturacion-global-mensual), con éxito o con error. Incluye `corridaid`, `estado` (`completada` o `error`), `fechainicio`, `fechafin`, `cfdistimbrados`, `ordenesincluidas`, `ordenessaltadas` y `error`. Desde la versión **3.30.0** también trae `facturas.cfdis` con `uuid`, `folio` (serie y folio juntos), `total`, `ordenes` y `url` (ZIP con el PDF y el XML); `facturas.listaCompleta` indica si la lista trae todas las facturas o se recortó (~45 KB por el límite de Flow). Si la corrida falla, la app también manda un correo de aviso. Cómo mandarle las facturas al contador está en [Cómo mandarle a tu contador las facturas globales con Shopify Flow](/docs/enviar-facturas-globales-al-contador-shopify-flow).

## Acciones (actions) que CFDI Express recibe

 Estas acciones aparecen dentro de tus flujos de Flow como pasos que ejecuta CFDI Express:

- **"Crear CFDI"** (`cfdi-create-action`) — timbra un CFDI a partir de una referencia de orden y los datos fiscales que proporciones (RFC, razón social, régimen, código postal, método de pago, uso CFDI, correo y dirección opcional). Devuelve la `download_url` del ZIP. Si el producto o la variante tienen [pedimentos de importación](/docs/pedimentos-de-importacion), esta acción los incluye. No tiene un campo para editarlos.
- **"Eliminar CFDI"** (`cfdi-delete-action`) — cancela un CFDI dado su `order_reference`. Se usa con el motivo **02** «Comprobante emitido con errores sin relación». El campo de motivo también deja pasar el **03** «No se llevó a cabo la operación» y el **04** «Operación nominativa relacionada en una factura global». El motivo **01** «Comprobante emitido con errores con relación» no se puede usar en Flow porque pide el folio de sustitución; se hace por API, con `folioSustitucion` (el UUID del CFDI que lo sustituye). El detalle está en [Cancelar una factura](/docs/api/cancelar-factura).
- **"Crear Nota de Crédito"** — emite la nota de un pedido. Desde la versión **3.27.0** también funciona si ese pedido ya está en una [factura global](/docs/facturacion-global-mensual) (Plus, Pro y Enterprise). Puede ser por el pedido completo o por una parte, y acredita IVA al 0%, 8% y 16%, e IEPS, cada uno con su tasa. La global sigue válida para los demás pedidos. No incluye pedimentos. El detalle está en [Notas de crédito](/docs/notas-de-credito).
- **"Facturación global"** — agrupa en facturas globales de hasta 1,000 órdenes las ventas pagadas que no tienen factura. Entran las de pesos. Las cobradas en dólares entran cuando la tienda factura en USD (moneda de la tienda en dólares, o la opción de [Configuraciones](/docs/configuraciones)), y esa factura global sale en USD. Una orden en otra moneda no entra. Está en Plus, Pro y Enterprise. No es la acción "Crear CFDI": esa timbra un CFDI por orden. La guía está en [Facturación global mensual](/docs/facturacion-global-mensual).
- **"Generar reporte"** (`cfdi-report-action`) — desde la versión **3.31.0**, genera el mismo reporte de CFDIs y complementos de pago de la sección [Reportes](/docs/reportes) (CSV y Excel) para un rango de fechas. Está en Plus, Pro y Enterprise. Al terminar, se dispara el disparador **Report Generated**. Cómo mandárselo al contador está en [Mandar el reporte mensual al contador con Shopify Flow](/docs/reporte-mensual-contador-shopify-flow).

## Cómo crear una automatización con Flow

1. Entra a tu Admin de Shopify → **Apps** → **Flow**.
2. Crea un nuevo workflow o importa una de nuestras [plantillas](#plantillas-de-shopify-flow).
3. Selecciona un **disparador** (por ejemplo, el disparador nativo de recurrencia/cron de Flow para ejecutar cada cierto tiempo).
4. Agrega una **acción de búsqueda** de órdenes de Shopify (por ejemplo, "Get order data" o un query de órdenes pagadas y no facturadas).
5. Agrega una **condición** para filtrar las órdenes que quieres timbrar (por ejemplo, que el campo `$app.facturado` sea falso).
6. Agrega una **acción** de CFDI Express ("Crear CFDI") para timbrar las órdenes que cumplan la condición.
7. (Opcional) Encadena un envío de correo, una etiqueta u otra acción de Shopify.

<!-- TODO: captura — editor de Shopify Flow mostrando un workflow con trigger + query + condición + acción "Crear CFDI" -->
![TODO: Workflow de Shopify Flow con acción Crear CFDI](TODO-screenshot)
<!-- ENDTODO -->

## Facturación automática al Público en General

La automatización más común combina el **disparador de recurrencia** con la **acción "Crear CFDI"** usando los datos del Público en General (`XAXX010101000`), para timbrar de forma periódica las órdenes que no fueron facturadas. Esto se detalla junto con los campos a usar y las plantillas en [Facturación al Público en General](/docs/facturacion-al-publico-en-general-manual-y-automatica).

Para juntar esas ventas en facturas globales de hasta 1,000 órdenes, en Plus, Pro y Enterprise, usa la acción **Facturación global** con el mismo disparador de horario. Al terminar se dispara **Facturación global terminada**. Desde la versión **3.28.0** la plantilla de factura global diaria hace esa corrida cada noche: agrega las ventas de ayer y las del mes que se pagaron después, y el día 1 cierra el mes anterior completo. En el plan Básico esa plantilla no está: ahí se sigue un CFDI por orden. La guía está en [Facturación global mensual](/docs/facturacion-global-mensual).

## Plantillas de Shopify Flow

Hemos prediseñado plantillas `.flow` que puedes importar y usar como base:

- [Plantilla de auto facturación al final del día](https://assets.acromatico.dev/assets/5d6eebfc-9304-4860-8017-2145b2150e43.flow)
- [Plantilla de auto facturación despues de 3 días](https://assets.acromatico.dev/assets/4b95bd41-4ba3-451d-babd-40b632821148.flow)
- [Plantilla de auto facturación despues de 10 días](https://assets.acromatico.dev/assets/a4e4ea57-6d0a-42ad-be1e-b4eeec33d7dc.flow)
- [Plantilla de auto facturación al final del mes](https://assets.acromatico.dev/assets/3ef1789f-05c1-489e-9b12-a0acbfe437f6.flow)

Esas cuatro plantillas timbran **un CFDI por orden** con la acción **Crear CFDI**.

Desde la versión **3.28.0** hay otra plantilla, de **factura global diaria**. Usa la acción **Facturación global**. Cada noche agrega a la factura global a público en general las ventas de ayer y las del mes que se pagaron después. El día 1 cierra el mes anterior completo. Actívala en Flow. Está en Plus, Pro y Enterprise. En el plan Básico se sigue facturando al público en general un CFDI por orden, con las plantillas de arriba. La guía está en [Facturación global mensual](/docs/facturacion-global-mensual).

### Cómo importar una plantilla

1. Descarga el archivo `.flow` del enlace de arriba.
2. Entra a Shopify Flow → selecciona tu tienda.
3. Haz clic en **"Importar"** (o arrastra el archivo al editor de workflows).
4. Flow abrirá el workflow en modo edición; ajusta los parámetros del query de búsqueda de órdenes si quieres cambiar el periodo de espera.
5. Activa el workflow.

<!-- TODO: captura — botón "Importar" de Shopify Flow y workflow abierto en modo edición tras importar una plantilla -->
![TODO: Importar plantilla .flow en Shopify Flow](TODO-screenshot)
<!-- ENDTODO -->

> Las cuatro plantillas de **Crear CFDI** están diseñadas para facturar las órdenes **pagadas y no facturadas** generadas durante el día, hace más de 3 días, hace más de 10 días y al final del mes. Para expandir el tiempo de espera, edita los parámetros del query de búsqueda de órdenes en el editor de Flow. Si la tienda factura en dólares, esas órdenes salen en USD con el tipo de cambio del día. La plantilla de factura global diaria es la otra: agrupa, no timbra un CFDI por orden. Si requieres una automatización más avanzada o que se integre con otras apps o acciones de Shopify Flow, contáctanos a través de [Acromático Development](https://acromatico.dev).

## Modo Flow: pasar los datos a tu propio PAC

En [Modo Flow](/docs/modo-flow-cfdi-express-para-usar-tu-propio-pac-de-facturacion) usas el disparador `cfdi-flow-mode` como punto de partida. Tu workflow entonces ejecuta una acción HTTP o un conector que reenvía los datos fiscales a la API de tu PAC para que éste timbre el CFDI. CFDI Express se encarga de la recolección; tu PAC del timbrado.

## Cancelación automática

Usa la acción "Eliminar CFDI" con el motivo **02** «Comprobante emitido con errores sin relación». El campo de motivo también deja pasar el **03** «No se llevó a cabo la operación» y el **04** «Operación nominativa relacionada en una factura global».

El motivo **01** «Comprobante emitido con errores con relación» no se puede usar en Flow porque pide el folio de sustitución. Se hace por API, con `folioSustitucion` (el UUID del CFDI que lo sustituye). El detalle está en [Cancelar una factura](/docs/api/cancelar-factura).

<!-- TODO: grabar tutorial de Shopify Flow con CFDI Express (triggers, acciones, plantillas) -->

### Video Tutorial

- Embed:
  <iframe width="100%" style="aspect-ratio:16/9;" src="https://www.youtube.com/embed/TODO_VIDEO_ID?si=TODO" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
- Link:
  https://www.youtube.com/watch?v=TODO_VIDEO_ID
<!-- ENDTODO -->