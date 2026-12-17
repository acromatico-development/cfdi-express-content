---
title: "Configuraciones | CFDI Express"
---
# Configuraciones

La página de **Configuraciones** del app de CFDI Express concentra todos los datos de tu negocio y las opciones de comportamiento de facturación. Para abrirla, entra al app desde el Admin de Shopify y selecciona **Configuraciones** en la navegación.

## Datos fiscales del emisor

- **Razón Social**
- **RFC** (validado con el patrón del SAT)
- **Régimen Fiscal** (catálogo del SAT; debe coincidir con tu Constancia de Situación Fiscal). Está en su propia fila, no junto a la contraseña del CSD.
- **Código Postal** (el de tu CSF)
- **Correo del contador o equipo responsable de CFDI Express (opcional)**: un correo que recibe copia de los avisos de la tienda (vencimiento del CSD, errores y cancelaciones de la factura global, actualización masiva de productos y cambios en tu facturación). Puedes dejarlo vacío, agregarlo después o borrarlo. Ver [Correo del responsable fiscal](/docs/correo-del-responsable-fiscal).

El logo no está en este bloque: va en su propia sección, debajo del CSD.

![Configuraciones de CFDI Express en Modo PAC, con los datos fiscales del emisor: razón social, RFC, código postal, régimen fiscal y el correo del responsable](https://videos.acromatico.dev/api/images/assets/f35150cc-a226-4aea-be53-29c8156c6f17.png?w=1600&format=webp)

## Dirección fiscal completa (opcional)

Activa el toggle **"Enable full address"** (`enableFullAddress`) para capturar los campos de dirección que aparecerán como dirección del emisor en el CFDI:

- Calle, Número Exterior, Número Interior, Colonia, Ciudad, Municipio, Estado

Si está apagado, el CFDI se emite sólo con el código postal del emisor.

## Certificado de Sello Digital (CSD) — solo Modo PAC

En [Modo PAC](/docs/modo-flow-cfdi-express-para-usar-tu-propio-pac-de-facturacion) el CSD se captura en un solo bloque, **Certificado de Sello Digital**, con estas tres cosas juntas:

- **Contraseña del Certificado**
- Archivo **`.key`** (Llave)
- Archivo **`.cer`** (Certificado)

Ahí verás esta nota: «Asegúrate de subir la llave y certificado del CSD y no de la FIEL». El certificado y su contraseña no se envían al navegador. Si ya hay un CSD cargado, las cajas muestran **Llave del CSD actual cargada** y **Certificado del CSD actual cargado**. Solo vuelve a subir los archivos cuando lo vayas a cambiar. Si no vas a cambiar la llave, puedes dejar la contraseña vacía: la app conserva la del CSD actual (la ayuda del campo dice «Déjala vacía para conservar la del CSD actual»).

Estos se registran o se cambian ante el PAC al guardar.

En [Modo Flow](/docs/modo-flow-cfdi-express-para-usar-tu-propio-pac-de-facturacion) no se muestran la contraseña, las cajas del CSD ni la fecha de vencimiento.

### Fecha de vencimiento

Si ya tienes un CSD cargado, en ese mismo bloque aparece la vigencia, leída del certificado, en calendario de la Ciudad de México:

- Si aún no vence: **Vence el DD/MM/AAAA (en N días)**. Si falta un día: **(en 1 día)**. Si vence hoy y todavía no llega la hora exacta: **(hoy)**.
- Si ya venció: **Venció el DD/MM/AAAA**.
- El color es el mismo del banner de la app: texto normal si le quedan más de 30 días; **ámbar** si faltan 30 días o menos y todavía está vigente; **rojo** si ya venció.
- Si no hay CSD cargado, no se muestra fecha.
- Si hay un CSD pero no se puede leer el `.cer`: «No se pudo leer la vigencia del certificado.»

Cuando a tu CSD le quedan 30 días o menos, o ya venció, la app además muestra un banner en todas las pantallas con el botón **Actualizar CSD**, que te trae a esta sección. También te mandamos recordatorios por correo antes y después del vencimiento: al [correo del responsable fiscal](/docs/correo-del-responsable-fiscal), si lo guardaste, y al correo de tu tienda en Shopify; sin responsable, solo al de la tienda. Con el CSD vencido no se puede timbrar.

El banner se quita cuando subes aquí un CSD vigente al que le quedan más de 30 días. Al guardar un CSD nuevo, la fecha de este bloque se actualiza enseguida. El calendario de los correos y qué dicen está en [Avisos de CSD por caducar](/docs/avisos-de-csd-por-caducar).

![Bloque Certificado de Sello Digital en Configuraciones, con la contraseña, la llave y el certificado juntos, la fecha «Vence el 18/05/2027 (en 172 días)» y la sección Logo debajo](https://videos.acromatico.dev/api/images/assets/d22b24cb-7068-4cdf-8597-10396b946c06.png?w=1600&format=webp)

## Logo

El **logo** (archivo `.png`) se muestra en el CFDI y en los correos al cliente. Está en su propia sección, **Logo**, justo debajo del bloque del CSD. No forma parte del certificado.

![Sección Logo en Configuraciones, debajo de la llave, el certificado y la fecha de vencimiento del CSD, seguida de los códigos del SAT predeterminados](https://videos.acromatico.dev/api/images/assets/6dd77e0e-3387-4bdb-b3e0-911ee8919c5e.png?w=1600&format=webp)

## Selección de modo: PAC o Flow

El toggle **"¿Ya tienes un PAC de facturación?"** controla el modo:

- **Apagado = Modo PAC:** CFDI Express timbra con tu CSD a través de su PAC. Se requiere CSD.
- **Encendido = Modo Flow:** No se requiere CSD. Los datos fiscales se envían a tu propio PAC a través de Shopify Flow. Ver [Modo Flow](/docs/modo-flow-cfdi-express-para-usar-tu-propio-pac-de-facturacion).

El selector aparece al inicio de Configuraciones; se ve en la captura de [datos fiscales del emisor](#datos-fiscales-del-emisor).

## Códigos del SAT predeterminados

Puedes definir los códigos que se usarán cuando un producto no tenga código asignado:

- **Código de producto** predeterminado (por defecto `53101600`)
- **Código de unidad** predeterminado (por defecto `H87`)
- **Código de envío** predeterminado (por defecto `78102200`)
- **Código de unidad de envío** predeterminado (por defecto `E48`)

Cada uno cuenta con autocompletado desde los catálogos del SAT. Para sobreescribirlos por producto individual, ver [Códigos del SAT por producto](/docs/codigos-sat-producto).

## Reglas de periodo de facturación

Estas reglas controlan **cuándo** tus clientes pueden auto-facturarse desde la Thank You Page o la página de estado de orden:

- **Sin límite (`no_limit`)** — el cliente puede facturar en cualquier momento.
- **Fin del mes de compra (`end_of_month`)** — el cliente puede facturar hasta el último día del mes en que se hizo la compra.
- **Días después de la compra (`days_after_purchase`)** — defines un número de días (por defecto 30) dentro de los cuales el cliente puede facturar. Pasado ese tiempo, el formulario se desactiva.

> Si el periodo vence, el cliente debe solicitar la factura por otra vía y tú puedes facturar manualmente desde el [admin](/docs/facturacion-desde-admin-shopify) o automatizarlo con [Shopify Flow](/docs/uso-shopify-flow-automatizaciones-cfdi-express).

<!-- TODO: captura — reglas de periodo de facturación (no_limit / end_of_month / days_after_purchase) -->
![TODO: Reglas de periodo de facturación](TODO-screenshot)
<!-- ENDTODO -->

## Notificaciones

- **`skipCfdiEmail`** — si lo activas, CFDI Express **no** envía el correo al cliente con el CFDI adjunto. Útil cuando tú reenvías la factura desde tu propio sistema.
- **`skipCfdiWhatsApp`** (**Omitir envío de WhatsApp con CFDI**) — si lo activas, CFDI Express **no** envía el WhatsApp con el CFDI al cliente y oculta el campo de teléfono en los formularios. Ver [Enviar la factura por WhatsApp](/docs/facturacion-desde-admin-shopify#enviar-la-factura-por-whatsapp).

Para el detalle de los correos que se envían, ver [Notificaciones por correo](/docs/notificaciones-por-correo). Para que tu contador reciba copia de los avisos de la tienda, llena el [correo del responsable fiscal](/docs/correo-del-responsable-fiscal) en los datos fiscales.

## Solicitud de Constancia de Situación Fiscal (CSF)

El toggle **`enableCsfUpload`** agrega un campo de carga de archivo (CSF) a los formularios de facturación públicos (Thank You Page, página de estado de orden, formulario de tema). La CSF subida se guarda y su URL se incluye en el disparador `cfdi-flow-mode` y el evento `cfdi-created`.

## Facturar en dólares (USD)

Desde la versión **3.28.0** puedes facturar en dólares las órdenes que Shopify cobró en dólares. La opción se llama **"Facturar en dólares (USD) las órdenes cobradas en dólares"**.

- Viene **apagada**. Hasta que la actives, esas órdenes se siguen facturando como antes.
- Si la **moneda de la tienda** ya es el dólar, las facturas salen en dólares sin prender la opción. Antes de la 3.28.0 esas ventas se timbraban como si fueran pesos.
- El tipo de cambio que propone la app es el **FIX de Banxico del día**. En la página del pedido puedes capturar otro y ver la vista previa con ese valor antes de timbrar.
- Si la factura es en dólares, su [nota de crédito](/docs/notas-de-credito) y su [complemento de pago](/docs/complementos-de-pago) también salen en dólares, cada uno con el tipo de cambio de su fecha.
- El total del CFDI es el que cobró Shopify. Un producto de $674.00 se factura en $674.00, no en $673.99, aunque haya descuentos o envío. La nota de crédito cuadra igual.

El paso a paso está en [Cómo facturar en dólares desde Shopify](/blog/facturar-en-dolares-shopify). Lo que pide el SAT está en [Facturación al extranjero: moneda extranjera](/docs/facturacion-al-extranjero#moneda-extranjera).

## Gestión del plan

Desde Configuraciones también puedes ver tu **plan actual** y, si corresponde, cambiarte de plan (Standard, Plus, Pro, Enterprise). Para tarifas y límites, ver [Planes y Precios](/docs/planes-y-precios).

## Guardar cambios

- Los **datos fiscales, CSD, logo, dirección y modo** se guardan al pulsar guardar (vía `/api/csd` en Modo PAC o `/api/csd/flow` en Modo Flow).
- Las **reglas de periodo y notificaciones** se guardan en automático vía `/api/invoicing-settings`.

<!-- TODO: grabar tutorial de Configuraciones -->

### Video Tutorial

- Embed:
  <iframe width="100%" style="aspect-ratio:16/9;" src="https://www.youtube.com/embed/TODO_VIDEO_ID?si=TODO" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
- Link:
  https://www.youtube.com/watch?v=TODO_VIDEO_ID
<!-- ENDTODO -->