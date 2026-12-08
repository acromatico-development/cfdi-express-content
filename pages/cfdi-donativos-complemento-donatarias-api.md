---
title: "CFDI de donativos: Complemento Donatarias 1.1 por API"
description: "Emite el CFDI 4.0 de un donativo con Complemento Donatarias 1.1 por API: oficio, leyenda, usos D04, G03 o S01, y solo método PUE."
image: "https://videos.acromatico.dev/api/images/assets/3a564f1f-70fb-41d1-910a-4f17a0b41331.png"
author: "Rafael González"
date: "2026-12-06"
keywords: "complemento donatarias 1.1, CFDI de donativos, cómo emitir CFDI de donativos, complemento donatarias CFDI 4.0, factura de donativo CFDI 4.0, recibo de donativo CFDI 4.0, cómo facturar donativos, uso CFDI D04, leyenda donatarias, factura global de donativos S01, complemento donatarias API, timbrar CFDI de donativos por API"
---

# Cómo emitir CFDI de donativos con Complemento Donatarias 1.1 por API

![Hero 1600×900 del blog de CFDI Express «Cómo emitir CFDI de donativos con Complemento Donatarias 1.1 por API». Sobre fondo teal oscuro, el titular «CFDI de donativos» en blanco y «Complemento Donatarias 1.1» en dorado, con el subtítulo «por API». Dos tarjetas: el request de POST /v1/invoices con el objeto donatarias (noAutorizacion y fechaAutorizacion) y el bloque «Donatarias» del PDF con el número y la fecha del oficio de autorización y la leyenda. A la derecha, una asesora 3D de cabello rizado, lentes y hoodie teal señala hacia las tarjetas. Pie: cfdi.express.](https://videos.acromatico.dev/api/images/assets/aeca3224-0aee-44ec-90a2-23d652b89f33.png?format=webp)

El **Complemento Donatarias 1.1** es el nodo que el SAT pide en el CFDI 4.0 de un donativo deducible: el número y la fecha del oficio de autorización, y una leyenda que declara que el comprobante ampara un donativo. Sin ese nodo, el recibo no cubre los requisitos de los donativos deducibles. Desde la versión **1.64** de la [API de CFDI Express](https://cfdi.express/api), el campo opcional `donatarias` está en [`POST /v1/invoices`](https://cfdi.express/docs/api/timbrar-factura#donatarias), en la [vista previa](https://cfdi.express/docs/api/vista-previa-factura) (JSON y [PDF](https://cfdi.express/docs/api/vista-previa-factura-pdf)) y en las herramientas MCP `create_invoice` y `preview_invoice`. Este post cubre qué debe llevar el CFDI y cómo mandarlo por API. La [guía para facturar donativos](https://cfdi.express/docs/facturar-donativos-donatarias) y la [referencia de donatarias](https://cfdi.express/docs/api/timbrar-factura#donatarias) ya están publicadas.

## Qué es el Complemento Donatarias 1.1 y quién debe usarlo

**Respuesta corta:** es el nodo `donat:Donatarias` del CFDI 4.0. Lo usan las organizaciones civiles y los fideicomisos autorizados por el SAT para recibir donativos deducibles, cuando emiten el recibo de ese donativo.

El Artículo 29-A, fracción V, inciso b), del CFF pide que el comprobante de un donativo deducible señale expresamente esa situación y lleve el número y la fecha del oficio de autorización o de su renovación. El Complemento Donatarias 1.1 es el lugar de esos datos, junto con la leyenda. Solo corresponde si la donataria tiene autorización **vigente** para recibir donativos deducibles. Si no la tiene, este nodo no aplica.

La API de CFDI Express lo emite con **versión 1.1**, que es el valor fijo del esquema oficial del SAT [`donat11.xsd`](https://www.sat.gob.mx/sitio_internet/cfd/donat/donat11.xsd) (`version` required, `fixed="1.1"`).

El Complemento Donatarias lleva tres datos:

- **Número del oficio** (`noAutorizacion`): el del oficio con el que el SAT informó la autorización o su renovación, tal cual aparece en el documento.
- **Fecha del oficio** (`fechaAutorizacion`): la fecha de ese mismo oficio, en `YYYY-MM-DD`.
- **Leyenda** (`leyenda`): el señalamiento de que el comprobante se deriva de un donativo. Si omites el campo, la API pone el texto de los ejemplos 2026 del SAT (más abajo, en un bloque aparte).

Fuentes del SAT: la [FAQ de emisión de CFDI para donatarias](https://www.sat.gob.mx/minisitio/DonatariasAutorizadas/documentos/preguntasfrecuentes/CFDI.pdf) y la [Guía de llenado 2026](https://www.sat.gob.mx/minisitio/DonatariasAutorizadas/documentos/CFDI_Donatarias2026.pdf).

## Qué tiene que llevar el CFDI de un donativo

**Respuesta corta:** es un CFDI de ingreso, siempre con método PUE y con ObjetoImp 01 (no objeto de impuesto) en cada concepto. El uso de CFDI, la forma de pago y las claves cambian según si el donante está identificado o va en factura global, y según si el donativo es en dinero o en especie.

La Guía de llenado 2026 del SAT describe cuatro escenarios. En los cuatro el tipo de comprobante es ingreso, el método es PUE y el impuesto del concepto es «01» (no objeto de impuesto). El Complemento Donatarias 1.1 va en los cuatro.

| Escenario | Receptor | Uso de CFDI | Forma de pago | Clave y unidad | Qué más pide el SAT |
| --- | --- | --- | --- | --- | --- |
| Dinero, donante identificado | RFC y datos fiscales del donante | D04 (persona física; S01 si es RESICO 626) o G03 (persona moral) | La forma real con la que se recibió (catálogo de forma de pago) | 84101600 (Financiación de ayudas) y M4 (Valor monetario), cantidad 1 | Valor unitario: el monto del donativo. Descripción: el propósito del donativo. |
| Especie, donante identificado | RFC y datos fiscales del donante | D04 (persona física; S01 si es RESICO 626) o G03 (persona moral) | 12 (Dación en pago) | La clave y la unidad del bien donado; cantidad: el número de bienes de esa especie | Si la mercancía perdió valor, el SAT pide registrar $0.01 (un centavo) como valor. |
| Global, dinero (público en general) | `XAXX010101000`, nombre `PUBLICO EN GENERAL`, régimen 616 | S01 | La forma de pago del donativo de mayor monto | 01010101 y ACT, cantidad 1 | Lleva `informacionGlobal`. También lleva el Complemento Donatarias 1.1. |
| Global, especie (público en general) | `XAXX010101000`, nombre `PUBLICO EN GENERAL`, régimen 616 | S01 | 12 (Dación en pago) | La clave y la unidad del bien donado | Lleva `informacionGlobal`. También lleva el Complemento Donatarias 1.1. |

La clave 84101600 se busca en el [buscador de códigos SAT](https://cfdi.express/buscador-de-codigos-sat-productos-servicios). Las claves de producto y unidad, y la forma de pago 12 en especie, son **recomendaciones** de la Guía de llenado: la API de CFDI Express **no** las valida. Lo que sí valida, si mandas `donatarias`, está en la [guía para facturar donativos](https://cfdi.express/docs/facturar-donativos-donatarias) y en la [referencia del campo](https://cfdi.express/docs/api/timbrar-factura#donatarias).

### Uso de CFDI D04, G03, S01 y RESICO

**Respuesta corta:** para un donante identificado, el SAT pide D04 si es persona física y G03 si es persona moral. En factura global pide S01. Si el donante es persona física del régimen 626 (RESICO), se factura con **S01**. Ese CFDI no es deducible.

Eso lo dice la [FAQ del SAT](https://www.sat.gob.mx/minisitio/DonatariasAutorizadas/documentos/preguntasfrecuentes/CFDI.pdf) (pregunta 13): la clave D04 no aplica al régimen 626, así que debe usarse S01 («Sin efectos fiscales»), porque quien tributa en RESICO presenta su anual sin aplicar deducciones. El donativo, en ese caso, no es deducible del ISR. Aunque el donante no sea RESICO, la deducibilidad tiene topes y condiciones en la LISR: el CFDI bien emitido no garantiza por sí solo que el donante pueda deducir el monto completo.

**Qué acepta la API de CFDI Express** (si el request lleva `donatarias`), alineado con esa regla del SAT:

- Persona física identificada (RFC de 13 caracteres, que no sea `XAXX010101000` ni `XEXX010101000`): **D04** cuando su régimen lo admite (605, 606, 607, 608, 611, 612, 614, 615 y 625). Si tributa en RESICO (**626**), va con **S01**. Desde la v1.64.2 la API acepta ese S01; si mandas D04 con 626, responde 400 con CFDI40161.
- Persona moral identificada: solo **G03**.
- Factura global (`XAXX010101000` + `PUBLICO EN GENERAL` + `informacionGlobal`): solo **S01**.
- Un RFC genérico que no es factura global (por ejemplo, `XAXX010101000` con un nombre propio, o un extranjero `XEXX010101000`) conserva **S01**, que ya exigen las reglas del receptor.

El detalle está en la [guía para facturar donativos](https://cfdi.express/docs/facturar-donativos-donatarias) y en la [referencia de donatarias](https://cfdi.express/docs/api/timbrar-factura#donatarias). Consulta también el [catálogo de usos de CFDI](https://cfdi.express/docs/api/catalogo-usos-cfdi).

### Qué no lleva el Complemento Donatarias

**Respuesta corta:** las cuotas de recuperación no lo llevan. En las notas de crédito, desde la v1.64.1 la API rechaza `donatarias` con 400.

**Regla del SAT.** Las cuotas de recuperación son un CFDI de ingreso distinto del donativo: no se les incorpora el Complemento Donatarias. El SAT pide indicar en la descripción que se trata de una cuota de recuperación, y desglosar IVA con tipo factor exento (sin `TasaOCuota` ni `Importe`), porque esas enajenaciones y servicios de las donatarias autorizadas están exentos del IVA.

**Comportamiento de la API.** Para una cuota de recuperación no envíes `donatarias`. El IVA exento se manda con `ivaExempt: true` (ObjetoImp 02 y un traslado exento), no con `taxable: false`. Desde la v1.64.1, [`POST /v1/credit_notes`](https://cfdi.express/docs/api/crear-nota-de-credito) y su vista previa rechazan el campo `donatarias` con 400 `validation_error`. El Complemento Donatarias solo va en facturas de ingreso. Si necesitas corregir un recibo de donativo, el camino es el de siempre de una nota de crédito o una cancelación, según el caso, no reenviar este nodo en un egreso.

## Plazos y método de pago

**Respuesta corta:** el CFDI de un donativo se emite dentro de las 24 horas **después** de recibirlo, nunca antes. El método es siempre PUE: el PPD no aplica.

Lo dice el artículo 39 del Reglamento del CFF y lo reiteran la FAQ y la Guía 2026 del SAT. No se puede emitir el comprobante antes de la entrega efectiva del donativo. En los donativos no resulta aplicable el pago en parcialidades o diferido, así que el método es PUE.

Si aun así se hubiera emitido el CFDI antes de recibir el donativo y este no llega dentro del mes de calendario en que se expedió, el SAT pide **cancelar** ese comprobante.

Estas reglas de plazo son del SAT. La API no calcula las 24 horas ni cancela sola un recibo anticipado: revisa el método PUE cuando va `donatarias`, y deja la fecha y la cancelación en tu flujo.

## Cómo emitirlo por la API

**Respuesta corta:** en `POST /v1/invoices` (y en la vista previa) mandas el objeto opcional `donatarias` con el oficio. Si omites `leyenda`, CFDI Express pone la leyenda de los ejemplos 2026 del SAT. Antes de timbrar valida PUE, ObjetoImp 01 en todos los conceptos y el uso de CFDI. El PDF trae un bloque «Donatarias».

El contrato está en la [referencia del campo donatarias](https://cfdi.express/docs/api/timbrar-factura#donatarias) y el paso a paso en la [guía para facturar donativos](https://cfdi.express/docs/facturar-donativos-donatarias). El campo está también en el [servidor MCP](https://cfdi.express/docs/api/mcp), en `create_invoice` y `preview_invoice`. Conviene revisar el XML o el PDF en la [vista previa antes de timbrar](https://cfdi.express/docs/vista-previa-factura-antes-de-timbrar). El contexto general de la API está en el [lanzamiento](https://cfdi.express/blog/lanzamiento-cfdi-express-api) y en la [referencia](https://cfdi.express/docs/api).

Objeto `donatarias`:

- `noAutorizacion` (requerido): string de 1 a 100 caracteres, sin `|`.
- `fechaAutorizacion` (requerido): fecha de calendario `YYYY-MM-DD`.
- `leyenda` (opcional): si viene, debe ser un string no vacío (después de recortar espacios). Se colapsan los espacios en blanco, como pide el XSD. Tampoco admite `|`.

**Leyenda que pone la API cuando omites el campo:**

> Este comprobante ampara un donativo, el cual será destinado por la donataria a los fines propios de su objeto social. En el caso de que los bienes donados hayan sido deducidos previamente para los efectos del impuesto sobre la renta, este donativo no es deducible. La reproducción no autorizada de este comprobante constituye un delito en los términos de las disposiciones fiscales.

Ese es el texto de los ejemplos 2026 del SAT que la API usa por default. La FAQ del SAT (un documento más corto, con fundamento en la RMF 2024) publica una leyenda igual en las dos primeras oraciones, **sin** la frase final sobre la reproducción no autorizada. Si necesitas exactamente el texto de la FAQ, mándalo en `leyenda`.

**Validaciones previas** (solo si va `donatarias`): las reglas propias del Complemento Donatarias responden 400 `validation_error`, con `errors[{ path, message }]`, sin subcódigo y sin llegar al PAC:

1. `metodoPago` distinto de PUE.
2. Algún concepto que no sea ObjetoImp 01. En esta API, ObjetoImp 01 («no objeto de impuesto») se obtiene con `taxable: false` en cada concepto, sin `ivaExempt`, sin `ivaRate` y sin `iepsRate`. Si omites `taxable` o mandas IVA, el request se rechaza. `shipping` también se rechaza, porque siempre genera un concepto gravado.
3. El uso de CFDI, con las reglas del apartado anterior.

Esas reglas corren **antes** que las del receptor, para devolver el mensaje específico de donatarias (por ejemplo, una persona moral con D04) y no el genérico CFDI40161. El caso de un donante persona física en RESICO (626) con D04 no lo rechazan esas reglas: para persona física aceptan D04 o S01. Lo rechaza después la validación del receptor, con 400, `subcode` `invalid_receiver` y `satCode` CFDI40161.

En el PDF aparece un bloque titulado **«Donatarias»**, con el número de oficio, la fecha del oficio y la leyenda.

### Ejemplo de request

Donativo en dinero a una persona física identificada, régimen 605 (Sueldos y Salarios), forma de pago 03 (transferencia), uso D04. Los valores entre `<…>` son huecos: no uses un RFC ni un oficio de ejemplo como si fueran reales. La llave es de sandbox.

```bash
curl https://api.cfdi.express/v1/invoices \
  -H "Authorization: Bearer sk_test_..." \
  -H "Idempotency-Key: donativo-<tu-referencia>" \
  -H "Content-Type: application/json" \
  -d '{
    "merchantId": "mer_...",
    "metodoPago": "PUE",
    "formaPago": "03",
    "usoCfdi": "D04",
    "receiver": {
      "rfc": "<RFC_DEL_DONANTE>",
      "name": "<NOMBRE_DEL_DONANTE>",
      "zip": "<CP_DEL_DONANTE>",
      "regimenFiscal": "605"
    },
    "items": [{
      "productCode": "84101600",
      "unitCode": "M4",
      "description": "<PROPOSITO_DEL_DONATIVO>",
      "quantity": 1,
      "unitPrice": 5000,
      "taxable": false
    }],
    "donatarias": {
      "noAutorizacion": "<NUMERO_DE_OFICIO>",
      "fechaAutorizacion": "YYYY-MM-DD"
    }
  }'
```

`taxable: false` es obligatorio en este flujo: sin él la API no emite ObjetoImp 01 y responde 400. No uses `ivaExempt` en un donativo.

Factura global de donativos en dinero (escenario C), más corta. El código postal del receptor debe ser el del emisor. `periodicidad` `04` es mensual; `meses` y `anio` son el periodo que estás globalizando, no un ejemplo para copiar a ciegas.

```json
{
  "merchantId": "mer_...",
  "metodoPago": "PUE",
  "formaPago": "03",
  "usoCfdi": "S01",
  "receiver": {
    "rfc": "XAXX010101000",
    "name": "PUBLICO EN GENERAL",
    "zip": "<CP_DEL_EMISOR>",
    "regimenFiscal": "616"
  },
  "informacionGlobal": {
    "periodicidad": "04",
    "meses": "MM",
    "anio": 2026
  },
  "items": [{
    "productCode": "01010101",
    "unitCode": "ACT",
    "description": "<PROPOSITO_DEL_DONATIVO>",
    "quantity": 1,
    "unitPrice": 5000,
    "taxable": false
  }],
  "donatarias": {
    "noAutorizacion": "<NUMERO_DE_OFICIO>",
    "fechaAutorizacion": "YYYY-MM-DD"
  }
}
```

El mismo cuerpo sirve en [`POST /v1/invoices/preview`](https://cfdi.express/docs/api/vista-previa-factura) (sin `Idempotency-Key`) y en [`POST /v1/invoices/preview/pdf`](https://cfdi.express/docs/api/vista-previa-factura-pdf). En el MCP, `preview_invoice` y `create_invoice` reciben el mismo objeto `donatarias`.

## Preguntas frecuentes

**¿Qué es el Complemento Donatarias 1.1?**

Es el nodo del CFDI 4.0 en el que una donataria autorizada declara el número y la fecha de su oficio de autorización y una leyenda de que el comprobante ampara un donativo. El SAT lo pide en los CFDI que amparan donativos deducibles. La versión vigente del esquema es la 1.1 (`donat11.xsd`).

**¿Qué leyenda pone la API si no mando una?**

Este comprobante ampara un donativo, el cual será destinado por la donataria a los fines propios de su objeto social. En el caso de que los bienes donados hayan sido deducidos previamente para los efectos del impuesto sobre la renta, este donativo no es deducible. La reproducción no autorizada de este comprobante constituye un delito en los términos de las disposiciones fiscales.

**¿Qué uso de CFDI lleva un CFDI de donativos?**

D04 si el donante es persona física y su régimen lo admite, G03 si es persona moral, y S01 en la factura global. Si el donante es persona física del régimen 626 (RESICO), se factura con S01: lo pide la [pregunta 13 de la FAQ del SAT](https://www.sat.gob.mx/minisitio/DonatariasAutorizadas/documentos/preguntasfrecuentes/CFDI.pdf) y, desde la v1.64.2, lo acepta la API. Un RFC genérico que no es factura global también lleva S01. D04 con régimen 626 responde 400 (CFDI40161).

**¿Se puede emitir un donativo con método PPD?**

No. El SAT no admite PPD en los CFDI que amparan donativos. Si mandas `donatarias` con un método distinto de PUE, la API responde 400 y no timbra.

**¿Cuándo debo emitir el CFDI de un donativo?**

Dentro de las 24 horas siguientes a que recibiste el donativo, nunca antes. Si se emitió antes y el donativo no llega en ese mes de calendario, el SAT pide cancelar el comprobante.

**¿Las cuotas de recuperación llevan el Complemento Donatarias?**

No. Son un CFDI de ingreso distinto, con IVA exento y sin este nodo. En la API no envíes `donatarias` y usa `ivaExempt: true` para el traslado exento.

**¿El donativo lleva IVA?**

El SAT pide ObjetoImp 01, «no objeto de impuesto», en el concepto del donativo. En CFDI Express eso se logra con `taxable: false` en cada concepto, no con un IVA a tasa cero ni con `ivaExempt`.

**¿Cómo se manda el Complemento Donatarias 1.1 en CFDI Express?**

Con el objeto opcional `donatarias` (`noAutorizacion`, `fechaAutorizacion` y, si quieres, `leyenda`) en `POST /v1/invoices`, en la vista previa y en el MCP (`create_invoice` / `preview_invoice`). El detalle está en la [guía para facturar donativos](https://cfdi.express/docs/facturar-donativos-donatarias) y en la [referencia de la API](https://cfdi.express/docs/api/timbrar-factura#donatarias).

**¿Una nota de crédito puede llevar el Complemento Donatarias?**

No. Desde la v1.64.1, `POST /v1/credit_notes` rechaza el campo `donatarias` con 400. El Complemento Donatarias solo va en facturas de ingreso.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "¿Qué es el Complemento Donatarias 1.1?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Es el nodo del CFDI 4.0 en el que una donataria autorizada declara el número y la fecha de su oficio de autorización y una leyenda de que el comprobante ampara un donativo. El SAT lo pide en los CFDI que amparan donativos deducibles. La versión vigente del esquema es la 1.1 (donat11.xsd)."
      }
    },
    {
      "@type": "Question",
      "name": "¿Qué leyenda pone la API si no mando una?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Este comprobante ampara un donativo, el cual será destinado por la donataria a los fines propios de su objeto social. En el caso de que los bienes donados hayan sido deducidos previamente para los efectos del impuesto sobre la renta, este donativo no es deducible. La reproducción no autorizada de este comprobante constituye un delito en los términos de las disposiciones fiscales."
      }
    },
    {
      "@type": "Question",
      "name": "¿Qué uso de CFDI lleva un CFDI de donativos?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "D04 si el donante es persona física y su régimen lo admite, G03 si es persona moral, y S01 en la factura global. Si el donante es persona física del régimen 626 (RESICO), se factura con S01: lo pide la pregunta 13 de la FAQ del SAT y, desde la v1.64.2, lo acepta la API. Un RFC genérico que no es factura global también lleva S01. D04 con régimen 626 responde 400 (CFDI40161)."
      }
    },
    {
      "@type": "Question",
      "name": "¿Se puede emitir un donativo con método PPD?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. El SAT no admite PPD en los CFDI que amparan donativos. Si mandas donatarias con un método distinto de PUE, la API responde 400 y no timbra."
      }
    },
    {
      "@type": "Question",
      "name": "¿Cuándo debo emitir el CFDI de un donativo?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Dentro de las 24 horas siguientes a que recibiste el donativo, nunca antes. Si se emitió antes y el donativo no llega en ese mes de calendario, el SAT pide cancelar el comprobante."
      }
    },
    {
      "@type": "Question",
      "name": "¿Las cuotas de recuperación llevan el Complemento Donatarias?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. Son un CFDI de ingreso distinto, con IVA exento y sin este nodo. En la API no envíes donatarias y usa ivaExempt: true para el traslado exento."
      }
    },
    {
      "@type": "Question",
      "name": "¿El donativo lleva IVA?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "El SAT pide ObjetoImp 01, no objeto de impuesto, en el concepto del donativo. En CFDI Express eso se logra con taxable: false en cada concepto, no con un IVA a tasa cero ni con ivaExempt."
      }
    },
    {
      "@type": "Question",
      "name": "¿Cómo se manda el Complemento Donatarias 1.1 en CFDI Express?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Con el objeto opcional donatarias (noAutorizacion, fechaAutorizacion y, si quieres, leyenda) en POST /v1/invoices, en la vista previa y en el MCP (create_invoice / preview_invoice). El detalle está en la guía para facturar donativos y en la referencia de la API (timbrar factura, sección donatarias)."
      }
    },
    {
      "@type": "Question",
      "name": "¿Una nota de crédito puede llevar el Complemento Donatarias?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. Desde la v1.64.1, POST /v1/credit_notes rechaza el campo donatarias con 400. El Complemento Donatarias solo va en facturas de ingreso."
      }
    }
  ]
}
</script>

## Empieza por la API

1. Sigue la [guía para facturar donativos](https://cfdi.express/docs/facturar-donativos-donatarias) y el contrato de [`POST /v1/invoices`](https://cfdi.express/docs/api/timbrar-factura#donatarias). Prueba primero la [vista previa](https://cfdi.express/docs/api/vista-previa-factura) o el [PDF de vista previa](https://cfdi.express/docs/api/vista-previa-factura-pdf), con `sk_test_`.
2. Arma el objeto `donatarias` con el oficio real de tu donataria. Si no mandas `leyenda`, se usa la del bloque de arriba.
3. El precio publicado en la [landing de la API](https://cfdi.express/api) sigue siendo **$1 MXN por timbre, sin suscripción** (IVA incluido; también hay paquetes de volumen). El sandbox con `sk_test_` no cobra.

El contexto está en [Lanzamos CFDI Express API](https://cfdi.express/blog/lanzamiento-cfdi-express-api) y en la [referencia](https://cfdi.express/docs/api). ¿Dudas de integración? [Agenda una demo](https://cal.com/team/acromatico-development/cfdi-express) o escribe a [hola@cfdi.express](mailto:hola@cfdi.express).
