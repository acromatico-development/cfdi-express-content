---
title: "CFDI facturas 4.0: los datos que el SAT exige al timbrar"
description: "CFDI facturas 4.0 es la única válida desde abril de 2023. El SAT cruza RFC, nombre, régimen y CP del receptor. Lleva esos datos fiscales y omite el PDF."
image: "https://assets.acromatico.dev/marketing/diego/blog/hero-cfdi-facturas-4.0.png"
author: "Rafael González"
date: "2026-08-31"
keywords: "cfdi facturas 4.0, factura 4.0, cfdi 4.0, facturas 4.0, facturación 4.0, factura electrónica 4.0, datos fiscales SAT"
---
# CFDI facturas 4.0: la única válida desde 2023 (datos que el SAT valida)

**CFDI facturas 4.0** (factura 4.0 o CFDI 4.0) es la única versión que el SAT acepta desde el **1 de abril de 2023**. Si el RFC, el nombre, el régimen o el CP del receptor no coinciden con el padrón, el timbrado se rechaza.

No pidas el PDF de la Constancia: basta con los datos fiscales. Aquí va qué es, qué cambió vs 3.3, qué campos validan y cómo cancelar con los motivos oficiales.

<div class="ctaBox">
<p>¿Emites facturas desde tu sistema o tu tienda? CFDI Express timbra CFDI 4.0 válidos ante el SAT. Desde tu software, usa la API a $1 MXN por timbre, sin mensualidad. Si vendes en Shopify, la factura sale de la orden.</p>
<p class="ctaActions"><a class="ctaButton" href="https://dash.cfdi.express/sign-up?utm_source=cfdi.express&utm_medium=blog&utm_campaign=cfdi-facturas-4-0&utm_content=cfdi40_intro_api" data-cta-id="cfdi40_intro_api" data-cta-destination="api">Crear cuenta API</a> <a class="ctaButton ctaButtonSecondary" href="https://apps.shopify.com/cfdi-express" data-cta-id="cfdi40_intro_app" data-cta-destination="app">Ver app de Shopify</a></p>
</div>

<iframe width="100%" height="400" src="https://www.youtube.com/embed/M7ImVfrJuH8" title="Qué es CFDI facturas 4.0" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

## ¿Qué es la factura 4.0 (CFDI 4.0)?

**Respuesta corta:** es el formato actual de factura electrónica en México. Toda venta, servicio o ingreso que debas comprobar ante el SAT se documenta con un CFDI 4.0: un XML timbrado, con sello digital, que el receptor puede descargar y validar.

El SAT publica las reglas técnicas en el [Anexo 20, versión 4.0](http://omawww.sat.gob.mx/tramitesyservicios/Paginas/anexo_20.htm). Esa versión empezó a existir el 1 de enero de 2022 (convivió un tiempo con la 3.3) y, desde abril de 2023, es **la única válida**.

No es un “tipo extra” de factura ni un trámite aparte. Es la misma factura de siempre, con validaciones más estrictas: el SAT cruza los datos del receptor contra su padrón antes de dejar que el PAC timbre.

Si compras, vendes, das servicios o necesitas deducir, las facturas que pides y las que emites son CFDI 4.0.

## ¿Desde cuándo es obligatoria la factura 4.0?

**Respuesta corta:** desde el **1 de abril de 2023**. A partir de esa fecha la versión 3.3 dejó de ser válida.

El SAT lo dice así en su documentación del Anexo 20: la versión se actualizó a 4.0 el 1 de enero de 2022 y **desde el 1 de abril de 2023 es la única válida**.

Aplica a personas físicas, personas morales, comercios, freelancers y plataformas digitales. Si alguien todavía intenta emitir en 3.3, ese comprobante no es válido.

## ¿Qué cambió en CFDI 4.0 respecto a la 3.3?

**Respuesta corta:** el SAT se puso más estricto con la identidad del receptor y con la cancelación. Los tipos de CFDI (ingreso, egreso, traslado, nómina, pago) no cambiaron; cambió **cómo se llenan** y **cuándo el timbrado los acepta**.

### Datos del receptor que ahora se validan

En 4.0 el nombre, el régimen fiscal y el código postal del domicilio fiscal del receptor son **obligatorios** y deben coincidir con el padrón del SAT. Un dígito mal en el CP, un uso de CFDI incompatible con el régimen o un nombre abreviado suelen terminar en rechazo al timbrar.

### Cancelación con motivo oficial

Desde el esquema de cancelación vigente (alineado con la 4.0), ya no basta con “borrar” el comprobante. Tienes que elegir uno de cuatro motivos del SAT (claves 01 a 04). En muchos casos el receptor debe aceptar la solicitud en su Buzón Tributario.

### Otros campos que trajo el Anexo 20 versión 4.0

El SAT también incorporó, entre otros:

- **Exportación:** hay que indicar si la operación es de exportación o no aplica.
- **Información global** (periodicidad, meses y año) cuando facturas al público en general.
- **Objeto del impuesto** en los conceptos.

Lo operativo del día a día, para la mayoría de las ventas, sigue siendo: datos del receptor exactos + catálogos SAT vigentes (producto, unidad, forma de pago, uso de CFDI).

## ¿Qué datos del receptor son obligatorios en la factura 4.0?

**Respuesta corta:** RFC, nombre o razón social, régimen fiscal, código postal del domicilio fiscal y uso del CFDI. Pídele esos datos al cliente: puede dictártelos, llenarlos en un formulario o, si quiere, compartir su cédula de datos fiscales. No está obligado a enviarte el PDF de la Constancia de Situación Fiscal.

El SAT exige que estos datos coincidan con su padrón (la lista de RFC inscritos no cancelados):

- **RFC completo y activo.** Un dígito de más o de menos tumba el timbrado.
- **Nombre o razón social.** Tal como está en el padrón: nombres, apellidos, espacios y signos. Si el SAT tiene `JUAN CARLOS`, no pongas `JUAN C.`. Para personas morales, el artículo 29-A del CFF indica tomar el nombre de la constancia **sin incorporar el régimen de capital** (por ejemplo, sin `S.A. DE C.V.`).
- **Régimen fiscal.** El que el SAT tiene registrado, no “el que siempre usamos”. Tiene que ser compatible con el tipo de persona (física o moral) y con el uso de CFDI.
- **Código postal del domicilio fiscal.** El que el SAT tiene registrado, no el de la sucursal, el de entrega ni el “domicilio actual” si no se actualizó ante el SAT.
- **Uso del CFDI.** Lo elige el receptor (gastos, compras, inversiones, etc.) y debe ser una clave del catálogo `c_UsoCFDI` compatible con su régimen. Si no lo es, el PAC rechaza el timbrado.

Con esos campos debes poder intentar el timbrado. El SAT [aclara que la Constancia no es requisito](https://www.gob.mx/sat/prensa/aclara-sat-que-constancia-de-situacion-fiscal-no-es-requisito-para-emitir-factura-04-2026) para emitir el CFDI: el cliente no está obligado a mandarte el archivo. Si el SAT rechaza, los campos no coinciden con el padrón; confirma RFC, nombre, régimen y CP, no le pidas el PDF.

<div class="ctaBox">
<p>Evita rechazos por RFC, régimen o CP mal capturado: prueba en sandbox con la API de CFDI Express antes de timbrar en producción.</p>
<p class="ctaActions"><a class="ctaButton" href="https://dash.cfdi.express/sign-up?utm_source=cfdi.express&utm_medium=blog&utm_campaign=cfdi-facturas-4-0&utm_content=cfdi40_receptor_api" data-cta-id="cfdi40_receptor_api" data-cta-destination="api">Probar la API gratis en sandbox</a></p>
</div>

## ¿Qué errores impiden emitir una factura 4.0?

**Respuesta corta:** cualquier diferencia entre lo que capturas y lo que el SAT tiene en su base. El comprobante no se emite; no “sale mal y luego se cancela”.

Los rechazos más comunes:

- Nombre o razón social distinto al del padrón (abreviaturas, régimen de capital de más, un acento o un espacio que el SAT no tiene registrado).
- RFC, régimen o código postal incorrectos, o un CP que el cliente ya cambió en la vida real pero no ante el SAT.
- Uso de CFDI que no aplica al régimen del receptor.
- RFC inactivo o cancelado.
- Catálogos desactualizados (clave de producto, unidad, forma o método de pago que el SAT ya no admite).

Si el cliente te da datos “actuales” que todavía no están en el SAT, la factura 4.0 no pasa. Primero tiene que actualizar su situación fiscal.

## ¿Cómo se cancelan las facturas 4.0?

**Respuesta corta:** eliges un motivo oficial (01–04), envías la solicitud por el portal del SAT o por tu PAC, y en varios casos el receptor debe aceptar. El silencio de 3 días hábiles cuenta como aceptación.

El SAT publica el proceso en su [minisitio de cancelación](https://www.sat.gob.mx/minisitio/Factura/cancela_procesocancelacion.htm). Los motivos son estos (nombres oficiales):

| Clave | Motivo |
| --- | --- |
| 01 | Comprobantes emitidos con errores con relación |
| 02 | Comprobantes emitidos con errores sin relación |
| 03 | No se llevó a cabo la operación |
| 04 | Operación nominativa relacionada en una factura global |

Con el motivo **01** primero emites el CFDI que sustituye (relación tipo 04, “Sustitución de CFDI previos”) y al cancelar indicas el folio (UUID) del nuevo comprobante.

Cuando la cancelación **requiere aceptación**, el receptor recibe un aviso en su Buzón Tributario y tiene **tres días hábiles** para aceptar o rechazar. Si no responde, el SAT la tiene por aceptada y la factura se cancela.

### ¿Cuándo no se pide aceptación del receptor?

El SAT lista supuestos en los que la cancelación es inmediata. Entre los más usados en un comercio:

- CFDI con valor total de **$1,000.00**
- Nómina, egreso o traslado
- Operaciones con **público en general**
- Receptor residente en el extranjero
- Cancelación **dentro del día hábil siguiente** a la expedición

Hay más casos (RIF, retenciones, sector primario, etc.) en la misma página del SAT. El **motivo no decide** si se pide aceptación: lo decide el tipo de comprobante, el monto y la fecha.

El SAT también limita **hasta cuándo** puedes cancelar un CFDI (el CFF lo ata al ejercicio de emisión y a la declaración anual). Confirma el plazo vigente en el portal del SAT o con tu contador antes de dejar comprobantes “para después”.

## ¿Qué tipos de CFDI existen en facturación 4.0?

**Respuesta corta:** los mismos de siempre. La 4.0 no inventó tipos nuevos; cambió las reglas de llenado.

- **Ingreso (I):** la factura típica cuando vendes o prestas un servicio. Puede ser PUE (pago en una sola exhibición) o PPD (parcialidades o diferido).
- **Egreso (E):** devoluciones, descuentos o notas de crédito.
- **Traslado (T):** mueves mercancía sin que haya venta.
- **Pago (P):** complemento de recepción de pagos (REP), cuando la factura original fue PPD o no se liquidó al emitir.
- **Nómina (N):** la que recibe el trabajador por su sueldo.

Para ventas al público en general se usa el RFC genérico `XAXX010101000` y los campos de información global. Para residentes en el extranjero, el RFC genérico `XEXX010101000`.

## Cómo emitir CFDI 4.0 en Shopify (sin hacerlo a mano)

Cuando ya sabes **qué** pide el SAT, el cuello de botella suele ser el proceso: pedir los datos fiscales, capturar sin typos, timbrar, mandar XML/PDF y, si hace falta, cancelar con motivo.

Si vendes en Shopify, [CFDI Express](https://cfdi.express) timbra CFDI 4.0 desde el mismo flujo de la venta:

- **Thank You Page** del checkout: el cliente captura sus datos fiscales al terminar de pagar. Guía: [facturación en la Thank You Page](https://cfdi.express/docs/facturacion-checkout-thank-you-page).
- **POS:** el cajero factura en la confirmación de la venta en tienda. Guía: [facturación en Shopify POS](https://cfdi.express/docs/facturacion-pos-punto-de-venta-shopify).
- **Shopify Flow:** automatizas timbrado, cancelación (motivos 01–04) y factura global al público en general. Guía: [automatizaciones con Flow](https://cfdi.express/docs/uso-shopify-flow-automatizaciones-cfdi-express).
- **Portal de auto-facturación:** el cliente entra con su correo y se factura solo, aunque la venta haya sido en otro canal. Tutorial: [portal en 5 minutos](https://cfdi.express/blog/crea-un-portal-de-auto-facturacion-cfdi-en-5-minutos).

También puedes [instalar la app en Shopify](https://apps.shopify.com/cfdi-express), [agendar una demo](https://cal.com/team/acromatico-development/cfdi-express) o escribir a [hola@cfdi.express](mailto:hola@cfdi.express).

## Preguntas frecuentes

### ¿Qué es CFDI facturas 4.0?

Es la **factura electrónica vigente** en México: el CFDI versión 4.0 del SAT, el mismo documento que “factura 4.0”. Desde el 1 de abril de 2023 es la única válida para emitir; la 3.3 ya no se timbra.

### ¿Sigue existiendo la factura 3.3?

No para emitir. Desde el 1 de abril de 2023 el SAT solo acepta la versión 4.0. Los CFDI 3.3 que se timbraron cuando esa versión era válida siguen existiendo como historial; no puedes emitir unos nuevos.

### ¿Qué necesito para emitir una factura 4.0 sin que la rechacen?

Los datos fiscales del receptor (RFC, nombre, régimen y CP fiscal) y un uso de CFDI compatible con su régimen. El cliente puede dictarlos, llenar un formulario o compartir su cédula de datos fiscales; no está obligado a enviarte la Constancia. Captura esos datos tal cual están en el padrón del SAT.

### ¿Cómo cancelo un CFDI 4.0?

Ante el SAT eliges el motivo 01, 02, 03 o 04, envías la solicitud en el portal del SAT o en tu PAC y, si aplica, esperas la aceptación del receptor (3 días hábiles; el silencio acepta). El detalle está en la [guía de cancelación del SAT](https://www.sat.gob.mx/minisitio/Factura/cancela_procesocancelacion.htm). En la app de CFDI Express, por ahora se cancela con el motivo 02; elegir el motivo se está trabajando. El flujo está en [Cancelación y acuse](https://cfdi.express/docs/cancelacion-y-acuse).

### ¿Toda cancelación pide que el cliente acepte?

No. El SAT exceptúa, entre otros, montos de $1,000, público en general, nómina/egreso/traslado y la cancelación al día hábil siguiente. El resto, como regla general, sí pide aceptación.

### Llegué buscando “todo CFDI 4.0”. ¿Esto es lo que necesito?

Casi siempre esa búsqueda quiere el panorama completo de la **versión 4.0**: qué es, qué cambió y cómo facturar sin errores. Eso es esta guía. Comparar sistemas o PACs es otro artículo.

### ¿Puedo emitir CFDI 4.0 desde Shopify?

Sí. Con CFDI Express lo haces en checkout (Thank You Page), POS, admin, portal de auto-facturación o Flow, con validación de los datos que el SAT exige en 4.0.

<div class="ctaBox">
<h2 class="ctaTitle">Factura CFDI 4.0 sin pelearte con el SAT</h2>
<p class="ctaActions"><a class="ctaButton" href="https://dash.cfdi.express/sign-up?utm_source=cfdi.express&utm_medium=blog&utm_campaign=cfdi-facturas-4-0&utm_content=cfdi40_final_api" data-cta-id="cfdi40_final_api" data-cta-destination="api">Crear cuenta API</a> <a class="ctaButton ctaButtonSecondary" href="https://apps.shopify.com/cfdi-express" data-cta-id="cfdi40_final_app" data-cta-destination="app">Ver app de Shopify</a></p>
</div>

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "¿Qué es CFDI facturas 4.0?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "CFDI facturas 4.0 es la versión vigente del Comprobante Fiscal Digital por Internet del SAT. Es el mismo documento que factura 4.0 o CFDI 4.0: desde el 1 de abril de 2023 es la única versión válida para emitir facturas electrónicas en México."
      }
    },
    {
      "@type": "Question",
      "name": "¿Sigue existiendo la factura 3.3?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No para emitir. Desde el 1 de abril de 2023 el SAT solo acepta la versión 4.0. Los CFDI 3.3 timbrados cuando esa versión era válida siguen como historial; no puedes emitir unos nuevos."
      }
    },
    {
      "@type": "Question",
      "name": "¿Qué datos del receptor son obligatorios en la factura 4.0?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "RFC, nombre o razón social, régimen fiscal, código postal del domicilio fiscal y uso del CFDI. Deben coincidir con el padrón del SAT. El cliente puede dictarlos, llenar un formulario o compartir su cédula de datos fiscales; no está obligado a enviar la Constancia de Situación Fiscal. Si no coinciden, el SAT rechaza el timbrado."
      }
    },
    {
      "@type": "Question",
      "name": "¿Cómo se cancela un CFDI 4.0?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Ante el SAT debes elegir un motivo oficial (01 errores con relación, 02 errores sin relación, 03 no se llevó a cabo la operación, 04 operación nominativa en factura global) y enviar la solicitud por el portal del SAT o un PAC. En varios casos el receptor tiene 3 días hábiles para aceptar o rechazar; si no responde, se considera aceptada. En la app de CFDI Express, por ahora se cancela con el motivo 02; elegir el motivo se está trabajando."
      }
    },
    {
      "@type": "Question",
      "name": "¿Toda cancelación de factura 4.0 necesita aceptación del receptor?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. El SAT no pide aceptación, entre otros casos, cuando el CFDI es de 1,000 pesos, es de nómina, egreso o traslado, es al público en general, o se cancela dentro del día hábil siguiente a su expedición."
      }
    },
    {
      "@type": "Question",
      "name": "¿Puedo emitir CFDI 4.0 desde Shopify?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Sí. Con CFDI Express puedes timbrar CFDI 4.0 desde la Thank You Page del checkout, el POS, el admin, un portal de auto-facturación o Shopify Flow."
      }
    }
  ]
}
</script>
