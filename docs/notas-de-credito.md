# Notas de Crédito (Devoluciones)

Cuando un cliente devuelve mercancía o recibe un reembolso, el SAT requiere que lo ampasses con un **CFDI de egreso (Nota de Crédito)** relacionado a la factura original. CFDI Express te permite registrar una **Nota de Crédito** directamente desde la pantalla de facturación de la orden, **sin necesidad de cancelar la factura original**.

> Esto reemplaza el flujo anterior donde la única forma de reflejar una devolución era **cancelar** el CFDI de ingreso y re-facturar con un monto menor.

## Requisitos

- La orden debe tener un CFDI **activo** (timbrado) generado **por CFDI Express**.
- El proveedor de facturación debe ser **CFDI Express** (las facturas timbradas mediante Modo Flow no califican, ya que la Nota de Crédito se genera con el mismo emisor).
- El **monto total acreditado** (suma de Notas de Crédito activas) no puede exceder el total de la factura.

## Sección en la pantalla de facturación

Cuando los requisitos se cumplen, la pantalla de facturación de la orden muestra una sección **"Devoluciones (Notas de Crédito)"** con:

- Una **tabla** con las Notas de Crédito ya emitidas (folio, fecha, monto, estado: Activa/Cancelada, y acciones de Descarga y Cancelación).
- Un botón **"Devolución (Nota de Crédito)"** para abrir el formulario de nueva Nota.
- Si el total de la factura ya fue acreditado en su totalidad, el botón se reemplaza por un banner informativo: *"El total de la factura ya fue acreditado con notas de crédito."*

![Sección de Notas de Crédito](https://videos.acromatico.dev/api/images/assets/ca905a14-540e-4db5-bee3-8a7f4c6a7a30.png)

## Cómo generar una Nota de Crédito

1. Abre la orden deseada desde la [lista de órdenes](/docs/ordenes-estatus) o desde la [facturación del admin](/docs/facturacion-desde-admin-shopify).
2. En la sección **"Devoluciones (Notas de Crédito)"**, haz clic en **"Devolución (Nota de Crédito)"** para abrir el modal.
3. Completa los datos:
   - **Tipo de relación** (código del SAT):
     - `01` — Nota de crédito (reembolso o descuento)
     - `03` — Devolución de mercancía
   - **Forma de pago del reembolso** (catálogo del SAT, p. ej. `01` transferencia electrónica, `03` cheque, `15` condonación).
   - **Monto a acreditar (impuestos incluidos)**: el valor de la devolución. El campo muestra el **disponible por acreditar** (total de la factura menos el monto ya acreditado con Notas de Crédito activas).
   - **Descripción**: texto descriptivo de la devolución.
   - **Correo del receptor (opcional)**: si lo proporcionas, CFDI Express envía la Nota de Crédito por correo electrónico.
4. Haz clic en **"Generar Nota de Crédito"**. CFDI Express:
   - Timbra un **CFDI de egreso** (tipo de comprobante `E`) relacionado a la factura original, con tu CSD.
   - Genera el PDF + XML y los empaqueta en un ZIP almacenable y descargable.
   - Si indicaste un correo, envía la Nota de Crédito por email al receptor.
   - Registra la operación para efectos de [uso](/docs/planes-y-precios).

![Modal de nueva Nota de Crédito](https://videos.acromatico.dev/api/images/assets/fdb2de01-fdf9-4c32-9bd0-5a36e65cc246.png)

## Moneda

Si la factura es en dólares, la nota de crédito sale en dólares, con el tipo de cambio de la **fecha de la nota**. El monto que capturas va en esa moneda. Desde la app **3.28.0**. El total de la nota es el monto que acreditas, al centavo. El paso a paso está en [Cómo facturar en dólares desde Shopify](/blog/facturar-en-dolares-shopify).

## Monto máximo acreditado

- La suma de los montos de todas las Notas de Crédito **activas** no puede exceder el **total de la factura** original.
- Si intentas generar una Nota cuyo monto exceda el disponible, CFDI Express muestra un error con el monto disponible por acreditar.
- Puedes generar **múltiples Notas de Crédito** parciales sobre la misma factura, siempre que el acumulado no supere el total.

## Pedido incluido en una factura global

Desde la versión **3.27.0**, si el pedido ya está en una [factura global](/docs/facturacion-global-mensual), emites la nota de crédito desde la página de ese pedido, en la misma sección **Devoluciones (Notas de Crédito)**.

La factura global es de los planes **Plus**, **Pro** y **Enterprise**. En el plan **Básico** (Standard en [Planes y precios](/docs/planes-y-precios)) no hay factura global: cada venta a público en general es un CFDI por pedido.

- Puedes acreditar el **pedido completo** o **solo una parte**.
- Cada impuesto se acredita con su propia tasa: **IVA 0%**, **IVA 8%**, **IVA 16%** e **IEPS**.
- La nota acredita **solo ese pedido**. La factura global no se cancela: sigue válida para los demás.

La acción de Shopify Flow **Crear Nota de Crédito** también funciona con estos pedidos. Está en [Shopify Flow](/docs/uso-shopify-flow-automatizaciones-cfdi-express).

## El cliente pidió su factura después

Si el pedido ya quedó en la global y el cliente quiere la factura a su nombre:

1. Emite la nota de crédito por el **pedido completo** desde la página del pedido.
2. Desde esa misma página genera la factura con sus datos fiscales.

Esa factura nominativa la emites tú desde la app. El cliente no la timbra en la página de gracias, en el formulario de la tienda ni en el POS. Si lo intenta, la app le explica que su compra ya está facturada y que tú puedes emitirle la factura a su nombre.

## Cancelar una Nota de Crédito

1. En la sección **"Devoluciones (Notas de Crédito)"**, localiza la Nota a cancelar (estado **Activa**).
2. Haz clic en **"Cancelar"**.
3. CFDI Express cancela la Nota de Crédito ante el SAT y la marca con estado **Cancelada**.

> Al cancelar una Nota de Crédito, su monto vuelve a estar **disponible por acreditar**, por lo que puedes generar otra Nota de Crédito por ese monto. No aplica si la factura ya se reemplazó: esas notas ya no se pueden cancelar. Ver [Volver a facturar sin cancelar la original](#volver-a-facturar-sin-cancelar-la-original).

## Cancelación de la factura bloqueada

Una factura que tiene **Notas de Crédito activas** **no puede cancelarse**, igual que la restricción vigente para [Complementos de Pago](/docs/complementos-de-pago).

- En la pantalla de facturación aparece un banner de advertencia: *"No se puede cancelar esta factura porque tiene notas de crédito activas. Cancela primero las notas de crédito antes de cancelar la factura."*
- El botón **"Cancelar CFDI"** queda deshabilitado.

Para cancelar la factura, primero cancela todas sus Notas de Crédito activas y luego el CFDI original. Ver [Cancelación de CFDI y Acuse de Cancelación](/docs/cancelacion-y-acuse).

## Descarga de la Nota de Crédito

Cada Nota de Crédito emitida tiene disponible un botón **"Descargar"** que te entrega el **ZIP con el PDF y el XML** del CFDI de egreso. Puedes descargarlo en cualquier momento desde la sección de Notas de Crédito de la orden.

<!-- TODO: captura — tabla de notas de crédito con botón de descarga -->
![TODO: Descarga de Nota de Crédito](TODO-screenshot)
<!-- ENDTODO -->

## Pedimentos

La nota de crédito que generas en esta pantalla, y la acción de Shopify Flow **Crear Nota de Crédito**, no incluyen pedimentos. El CFDI de egreso va en un solo concepto genérico (clave `84111506`, unidad `ACT`). Quien timbra la nota por API usa otro contrato: ahí el concepto sí puede llevar pedimentos. Está en [Pedimentos de importación](/docs/pedimentos-de-importacion).

Los pedimentos de una factura de ingreso se configuran en el producto, la variante o la columna de esa factura. Esa guía está en [Pedimentos de importación](/docs/pedimentos-de-importacion).

## ¿Qué cuenta como un uso?

Cada **Nota de Crédito timbrada** registra un cargo de uso igual que cualquier otro CFDI, de acuerdo a tu [plan](/docs/planes-y-precios). La **cancelación** de una Nota de Crédito registra otro uso: cancelar no devuelve el uso de la nota, igual que con los CFDI de ingreso. El detalle está en [¿Qué cuenta como un CFDI?](/docs/planes-y-precios#que-cuenta-como-un-cfdi).

<h2 id="volver-a-facturar-sin-cancelar-la-original">Volver a facturar sin cancelar la original</h2>

Desde la app **v3.23** puedes generar otra factura de la misma orden sin cancelar la original. El caso típico es una factura al [público en general](/docs/facturacion-al-publico-en-general-manual-y-automatica): días después el cliente pide la factura a nombre de su empresa.

Desde la versión **3.27.0**, volver a facturar una factura ya acreditada al **100%** funciona desde la página del pedido. Ese es el paso que sigue cuando cubriste con nota de crédito un pedido que estaba en la factura global.

1. Emite **una o varias notas de crédito por el total** de la factura.
2. En cuanto quedan cubiertas, la página de factura permite capturar los datos fiscales correctos y generar una factura nueva de esa misma orden con el botón **"Volver a facturar"**. En Modo Flow el botón dice **"Volver a facturar (enviar a Flow)"**.
3. La acción solo la dispara la sesión de admin.

La factura original **sigue vigente ante el SAT**, compensada por sus notas de crédito. No tienes que esperar a que alguien acepte una cancelación. Al generar la nueva, la original pasa de estado `active` a `credited`.

En la misma página aparece la sección **"Facturas Acreditadas"**, donde puedes seguir descargando la factura original y sus notas de crédito.

Las notas de crédito se calculan por factura. La factura nueva empieza con su monto completo disponible para devoluciones.

Para evitar facturar dos veces el mismo ingreso, **ya no se pueden cancelar** las notas de crédito de una factura que ya se reemplazó.

> Este flujo no maneja una factura PPD con [complementos de pago](/docs/complementos-de-pago) activos.

## Diferencia vs. Cancelación de CFDI

| | Nota de Crédito | Cancelación de CFDI |
|---|---|---|
| **Cuándo usar** | Devolución parcial o total, reembolso, descuento, o cubrir el total para volver a facturar con otros datos | Operación errónea que debe cancelarse ante el SAT |
| **Efecto** | Genera un CFDI de egreso relacionado; la factura original sigue vigente ante el SAT. Si vuelves a facturar, pasa de `active` a `credited` | El CFDI de ingreso queda cancelado ante el SAT y la orden se re-factura |
| **Monto** | Cualquier importe ≤ total de la factura (parciales permitidas) | La factura completa se cancela |
| **Re-facturación** | Si las notas cubren el total, sí: botón **Volver a facturar**, sin cancelar la original | Sí: la orden queda libre para facturarse de nuevo |

<!-- TODO: grabar tutorial de Notas de Crédito -->

### Video Tutorial

- Embed:
  <iframe width="100%" style="aspect-ratio:16/9;" src="https://www.youtube.com/embed/TODO_VIDEO_ID?si=TODO" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
- Link:
  https://www.youtube.com/watch?v=TODO_VIDEO_ID
<!-- ENDTODO -->
