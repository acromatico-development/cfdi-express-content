---
title: "Facturar donativos con el Complemento Donatarias 1.1 (API y MCP)"
description: "Timbra el comprobante de un donativo deducible con el Complemento Donatarias 1.1 desde la API o el MCP de CFDI Express: oficio de autorización, uso D04, G03 o S01 (S01 para un donante en RESICO 626), PUE y ObjetoImp 01."
keywords: "complemento donatarias 1.1, donatarias autorizadas, factura de donativo, recibo deducible, cfdi donativo, oficio de autorización SAT, uso D04, donativos G03, factura global donativos S01, donativo RESICO 626 S01, CFDI40161, ObjetoImp 01, 84101600, M4, donat:Donatarias, cuotas de recuperación, CFDI Express API, MCP"
---
# Cómo facturar donativos con el Complemento Donatarias 1.1

URL de esta página: https://cfdi.express/docs/facturar-donativos-donatarias

Disponible a partir de la versión **v1.64.0** de la API.

Una **donataria autorizada** (una organización que el SAT autorizó para recibir donativos deducibles) tiene que entregar a cada donante un CFDI de ingreso con el **Complemento Donatarias 1.1**. Ese complemento lleva el número y la fecha del oficio con el que el SAT la autorizó, y una leyenda que dice que el comprobante ampara un donativo. Con él, el donante puede deducir el donativo.

En CFDI Express se timbra con el mismo `POST /v1/invoices` de cualquier factura, más el campo opcional `donatarias`. La API arma el nodo `donat:Donatarias` del XML (namespace `http://www.sat.gob.mx/donat`), lo imprime en el PDF y revisa las reglas del SAT antes de timbrar.

La referencia oficial es la [guía de llenado del CFDI para donatarias 2026 del SAT](https://www.sat.gob.mx/minisitio/DonatariasAutorizadas/documentos/CFDI_Donatarias2026.pdf).

## Para quién es

- **Donatarias autorizadas** que facturan sus donativos **por API** desde su propio sistema (CRM, plataforma de donaciones, ERP).
- Donatarias que facturan con un **agente de IA** conectado al [servidor MCP](/docs/api/mcp) (Claude, ChatGPT o un agente propio).

Por ahora no está en el portal ni en la app de Shopify. Más abajo está [lo que todavía no hace](#lo-que-todavia-no-hace).

## Paso a paso

Las llamadas piden `Authorization: Bearer sk_test_…` o `sk_live_…`. En un workspace, el header `x-account-id` indica la cuenta.

### 1. Ten a la mano el oficio de autorización

Necesitas dos datos del oficio con el que el SAT autorizó a la organización a recibir donativos deducibles (o del oficio de su renovación):

- El **número del oficio**, tal cual viene escrito. Por ejemplo, `600-01-06-00-00-2023-1234`.
- La **fecha del oficio**, en formato `AAAA-MM-DD`. Por ejemplo, `2023-09-15`.

La API no guarda el oficio por comercio: se manda en cada factura.

### 2. Revisa la factura con la vista previa

> `POST https://api.cfdi.express/v1/invoices/preview`

Manda el cuerpo completo de la factura, con `donatarias`. La [vista previa](/docs/vista-previa-factura-antes-de-timbrar) corre las mismas validaciones que el timbrado, no timbra ni cobra, y devuelve `donatarias` con la leyenda ya resuelta y el `html` con el bloque «Donatarias». `POST /v1/invoices/preview/pdf` devuelve lo mismo en PDF, con la marca de agua PREVIEW.

### 3. Timbra

> `POST https://api.cfdi.express/v1/invoices`

Manda el mismo cuerpo con un `Idempotency-Key` (1 a 255 caracteres). Si la llamada se repite con la misma llave, no se timbra dos veces. El cuerpo es el de [Timbrar una factura](/docs/api/timbrar-factura). Cada factura consume un timbre.

## El campo `donatarias`

| Campo | Tipo | Requerido | Descripción |
|---|---|---|---|
| `donatarias.noAutorizacion` | string | sí | Número del oficio de autorización del SAT, tal cual viene en el oficio. Hasta 100 caracteres, sin `\|`. |
| `donatarias.fechaAutorizacion` | string | sí | Fecha de ese oficio (o de su renovación), `AAAA-MM-DD`. Tiene que ser una fecha de calendario válida. |
| `donatarias.leyenda` | string | no | Texto que dice que el comprobante ampara un donativo. Hasta 2000 caracteres, sin `\|`. Si lo mandas, no puede ir vacío ni solo con espacios. Si lo omites, se usa la leyenda oficial del SAT. |

Se acepta en `POST /v1/invoices`, `POST /v1/invoices/preview` y `POST /v1/invoices/preview/pdf`, y en las herramientas MCP `create_invoice` y `preview_invoice`.

## Reglas del SAT que valida la API

Si la factura lleva `donatarias`, la API revisa estas reglas antes de timbrar. Si alguna no se cumple, responde **400** `validation_error` y no timbra ni consume timbre.

| Regla | Qué mandar |
|---|---|
| Solo factura de ingreso | `POST /v1/invoices`. Las notas de crédito no aceptan `donatarias` (ver [Errores](#errores)). |
| Pago en una sola exhibición | `metodoPago` `"PUE"`. |
| No objeto de impuesto (ObjetoImp `01`) en todos los conceptos | `taxable: false` en cada elemento de `items`, sin `ivaExempt`, `ivaRate` ni `iepsRate`. Sin `shipping`: el envío siempre causa impuesto. |
| Uso de CFDI según el donante | `"D04"` (Donativos) o `"S01"` si el donante es persona física (RFC de 13 caracteres): `D04` cuando su régimen lo admite y `S01` cuando tributa en RESICO (`626`). `"G03"` si es persona moral (RFC de 12). `"S01"` en una factura global a público en general (`XAXX010101000`, «PUBLICO EN GENERAL» e `informacionGlobal`). |

Para una persona física, `D04` es el uso recomendado siempre que su régimen lo admita. El catálogo del SAT no admite `D04` con el régimen `626` (Régimen Simplificado de Confianza): a un donante en RESICO, la factura va con `"regimenFiscal": "626"` y `"usoCfdi": "S01"`. Si mandas `D04` con `626`, la API responde 400 `invalid_receiver` con CFDI40161 (ver [Errores](#errores)). Es el criterio de la [pregunta 13 de las preguntas frecuentes del SAT sobre el CFDI de donatarias](https://www.sat.gob.mx/minisitio/DonatariasAutorizadas/documentos/preguntasfrecuentes/CFDI.pdf). Disponible desde la **v1.64.2**.

Un RFC genérico fuera de una factura global (`XAXX010101000` nominativo o `XEXX010101000` para un donante extranjero) conserva el uso `S01`, como cualquier factura con RFC genérico.

### Recomendaciones de la guía del SAT (no se validan)

La [guía del SAT 2026](https://www.sat.gob.mx/minisitio/DonatariasAutorizadas/documentos/CFDI_Donatarias2026.pdf) recomienda estas claves. La API no las exige, así que revisa que tu factura las siga:

| Tipo de donativo | Recomendación |
|---|---|
| En dinero, a un donante identificado | `productCode` `"84101600"`, `unitCode` `"M4"` (Valor monetario), `quantity` `1` y, como `description`, la finalidad del donativo. |
| Global en efectivo (público en general) | `productCode` `"01010101"`, `unitCode` `"ACT"`, `quantity` `1`. |
| En especie | `formaPago` `"12"` (Dación en pago), con la clave de producto y la unidad de cada bien donado. |

## La leyenda

Si no mandas `donatarias.leyenda`, la factura lleva la leyenda oficial del SAT:

> Este comprobante ampara un donativo, el cual será destinado por la donataria a los fines propios de su objeto social. En el caso de que los bienes donados hayan sido deducidos previamente para los efectos del impuesto sobre la renta, este donativo no es deducible. La reproducción no autorizada de este comprobante constituye un delito en los términos de las disposiciones fiscales.

Para usar otro texto, mándalo en `donatarias.leyenda`. Los espacios repetidos se juntan en uno y se quitan los del principio y el final, como en el XML timbrado.

## Ejemplos

`merchantId`, receptores, montos y el número de oficio son de ejemplo: sirven para ver la forma del JSON.

### Donativo de una persona física (uso D04)

Donativo en dinero de $6,000.00 por transferencia, con la leyenda oficial por omisión:

```bash
curl -X POST https://api.cfdi.express/v1/invoices \
  -H "Authorization: Bearer sk_test_..." \
  -H "Idempotency-Key: donativo_1001" \
  -H "Content-Type: application/json" \
  -d '{
    "merchantId": "mkq2f8v3x1t7p9d4n6c0b5rz",
    "metodoPago": "PUE",
    "formaPago": "03",
    "usoCfdi": "D04",
    "receiver": {
      "rfc": "GADP801005Q25",
      "name": "PERLA GARNICA DUARTE",
      "zip": "23300",
      "regimenFiscal": "605"
    },
    "items": [
      {
        "productCode": "84101600",
        "unitCode": "M4",
        "unit": "Valor monetario",
        "description": "Donativo para el cuidado del medio ambiente",
        "quantity": 1,
        "unitPrice": 6000,
        "taxable": false
      }
    ],
    "donatarias": {
      "noAutorizacion": "600-01-06-00-00-2023-1234",
      "fechaAutorizacion": "2023-09-15"
    }
  }'
```

Si el donante es **persona moral**, el cuerpo es igual con `"usoCfdi": "G03"` y el RFC (12 caracteres), la razón social, el código postal y el régimen de la empresa (por ejemplo, `601`).

### Factura global de donativos a público en general (uso S01)

Donativos en efectivo de público en general del mes de marzo, con una leyenda propia. Como en cualquier factura global, el código postal del receptor es el del emisor (aquí, `42501`):

```bash
curl -X POST https://api.cfdi.express/v1/invoices \
  -H "Authorization: Bearer sk_test_..." \
  -H "Idempotency-Key: donativos_global_2026_03" \
  -H "Content-Type: application/json" \
  -d '{
    "merchantId": "mkq2f8v3x1t7p9d4n6c0b5rz",
    "metodoPago": "PUE",
    "formaPago": "01",
    "usoCfdi": "S01",
    "receiver": {
      "rfc": "XAXX010101000",
      "name": "PUBLICO EN GENERAL",
      "zip": "42501",
      "regimenFiscal": "616"
    },
    "informacionGlobal": {
      "periodicidad": "04",
      "meses": "03",
      "anio": 2026
    },
    "items": [
      {
        "productCode": "01010101",
        "unitCode": "ACT",
        "unit": "Actividad",
        "description": "Donativo para la prevención del abuso sexual infantil",
        "quantity": 1,
        "unitPrice": 7000,
        "taxable": false
      }
    ],
    "donatarias": {
      "noAutorizacion": "600-01-06-00-00-2023-1234",
      "fechaAutorizacion": "2023-10-23",
      "leyenda": "Este comprobante ampara un donativo recibido en efectivo de público en general, destinado a los fines propios de nuestro objeto social."
    }
  }'
```

## Lo que regresa la API

La factura timbrada (201), [`GET /v1/invoices/{id}`](/docs/api/obtener-factura) y la vista previa traen el campo `donatarias` con la leyenda ya resuelta. Si la factura no lleva el complemento, el campo no aparece.

```json
{
  "id": "inv7k3q9x2m4v1t8p6d0n5cb",
  "status": "stamped",
  "donatarias": {
    "noAutorizacion": "600-01-06-00-00-2023-1234",
    "fechaAutorizacion": "2023-09-15",
    "leyenda": "Este comprobante ampara un donativo, el cual será destinado por la donataria a los fines propios de su objeto social. En el caso de que los bienes donados hayan sido deducidos previamente para los efectos del impuesto sobre la renta, este donativo no es deducible. La reproducción no autorizada de este comprobante constituye un delito en los términos de las disposiciones fiscales."
  },
  "...": "recortado"
}
```

### En el XML

Los conceptos van con `ObjetoImp="01"` y el complemento queda dentro de `cfdi:Complemento`:

```xml
<cfdi:Complemento>
  <donat:Donatarias
    xmlns:donat="http://www.sat.gob.mx/donat"
    xsi:schemaLocation="http://www.sat.gob.mx/donat http://www.sat.gob.mx/sitio_internet/cfd/donat/donat11.xsd"
    version="1.1"
    noAutorizacion="600-01-06-00-00-2023-1234"
    fechaAutorizacion="2023-09-15"
    leyenda="Este comprobante ampara un donativo, el cual será destinado por la donataria a los fines propios de su objeto social. …" />
  <tfd:TimbreFiscalDigital … />
</cfdi:Complemento>
```

### En el PDF

El PDF timbrado, y el HTML y el PDF de la vista previa, muestran un bloque **Donatarias** con:

- **No. de oficio de autorización**
- **Fecha del oficio de autorización**
- **Leyenda**

<h2 id="errores">Errores</h2>

Todos son **400** con `Content-Type: application/problem+json` (RFC 7807) y `code` `validation_error`. Se responden antes de timbrar, así que no se consume timbre. `errors[]` trae un elemento por cada regla que falla, con `path` (el campo a corregir) y `message`. Los textos de las reglas de Donatarias vienen en inglés, como el resto de la API. El de RESICO con `D04` sale de la validación del receptor: trae `subcode` `invalid_receiver` y `satCode`, y su mensaje viene en español.

| Caso | `message` | `path` |
|---|---|---|
| Falta `noAutorizacion` o va vacío. | `donatarias.noAutorizacion must be a non-empty string` | `donatarias.noAutorizacion` |
| `fechaAutorizacion` no tiene formato `AAAA-MM-DD`, o no es una fecha que exista (por ejemplo, `2023-02-30`). | `fechaAutorizacion must be a date YYYY-MM-DD` o `fechaAutorizacion must be a valid calendar date YYYY-MM-DD` | `donatarias.fechaAutorizacion` |
| `leyenda` vacía o solo con espacios. | `donatarias.leyenda must be a non-empty string when provided` | `donatarias.leyenda` |
| `metodoPago` distinto de `PUE`. | `Donatarias invoices must be PUE (SAT rule)` | `metodoPago` |
| Algún concepto no es ObjetoImp `01` (sin `taxable: false`, o con `ivaExempt`, `ivaRate` o `iepsRate`). | `Donatarias invoices require ObjetoImp 01 (no objeto de impuesto) on every concepto — use taxable: false; do not send ivaExempt` | `items` |
| La factura lleva `shipping`. | `Donatarias invoices require ObjetoImp 01 (no objeto de impuesto) on every concepto — shipping is always taxed; drop shipping` | `shipping` |
| Donante persona física con uso distinto de `D04` y `S01`. | `Donatarias invoices to a persona física require usoCfdi D04 (Donativos) or S01 (Sin efectos fiscales, for a régimen that does not admit D04 such as RESICO 626)` | `usoCfdi` |
| Donante persona física en RESICO (`regimenFiscal` `626`) con uso `D04`. Usa `S01`. | `subcode` `invalid_receiver`, `satCode` `CFDI40161`: el mensaje viene en español y empieza con `CFDI40161:`, como el resto de las [validaciones del receptor](/docs/validar-datos-del-receptor). | `usoCfdi` |
| Donante persona moral con uso distinto de `G03`. | `Donatarias invoices to a persona moral require usoCfdi G03` | `usoCfdi` |
| Factura global con uso distinto de `S01`. | `Donatarias global invoices require usoCfdi S01` | `usoCfdi` |
| `donatarias` en una nota de crédito (desde la v1.64.1). | `donatarias only applies to income invoices (TipoDeComprobante I) — a credit note (egreso) cannot carry the Complemento Donatarias; issue the donation receipt with POST /v1/invoices` | `donatarias` |

Por ejemplo, una factura a persona física con `PPD` y `G03`:

```json
{
  "type": "https://api.cfdi.express/docs/errors/validation_error",
  "title": "Validation error",
  "status": 400,
  "code": "validation_error",
  "detail": "Donatarias invoices must be PUE (SAT rule). Donatarias invoices to a persona física require usoCfdi D04 (Donativos) or S01 (Sin efectos fiscales, for a régimen that does not admit D04 such as RESICO 626)",
  "errors": [
    { "path": "metodoPago", "message": "Donatarias invoices must be PUE (SAT rule)" },
    { "path": "usoCfdi", "message": "Donatarias invoices to a persona física require usoCfdi D04 (Donativos) or S01 (Sin efectos fiscales, for a régimen that does not admit D04 such as RESICO 626)" }
  ]
}
```

### Notas de crédito

Desde la **v1.64.1**, [`POST /v1/credit_notes`](/docs/api/crear-nota-de-credito) y `POST /v1/credit_notes/preview` (y `create_credit_note` y `preview_credit_note` por MCP) rechazan el campo `donatarias` con el 400 de la última fila de la tabla. El Complemento Donatarias solo va en facturas de ingreso: el comprobante del donativo se emite con `POST /v1/invoices`.

## Con un agente de IA (MCP)

En el [servidor MCP](/docs/api/mcp), `create_invoice` y `preview_invoice` reciben el mismo `donatarias` que la API. Las instrucciones de las herramientas le piden al agente:

- **Pedirte el número y la fecha del oficio** de autorización, sin inventarlos.
- Omitir la leyenda para usar la oficial del SAT, salvo que le des otra.
- Usar `PUE`, `taxable: false` en cada concepto, sin envío, y el uso `D04`, `G03` o `S01` según el donante (`S01` para una persona física en RESICO `626`).
- Tener en cuenta las claves que recomienda la guía del SAT (`84101600` / `M4` para dinero, `01010101` / `ACT` para la global en efectivo, forma `12` para especie).

El resumen de `preview_invoice` incluye una línea con el complemento: oficio, fecha y leyenda. Los errores son los mismos que en la API REST, así que el agente corrige y reintenta.

Por ejemplo, en Claude o ChatGPT:

> Haz el recibo de donativo de Perla Garnica Duarte, RFC GADP801005Q25, CP 23300, régimen 605: donó $6,000 por transferencia para el cuidado del medio ambiente. Somos donataria autorizada, oficio 600-01-06-00-00-2023-1234 del 15 de septiembre de 2023.

El agente arma la factura con uso `D04` (el régimen 605 lo admite; con RESICO 626 sería `S01`), `84101600` / `M4` y el complemento, te muestra la vista previa y timbra cuando la apruebas. Si no le das el oficio, te lo pide.

## Cuotas de recuperación

Las cuotas de recuperación (lo que una donataria cobra por un bien o servicio, por ejemplo una consulta o un curso) **no son donativos** y no llevan este complemento. Se facturan como un CFDI normal, sin el campo `donatarias`, con el IVA que corresponda (normalmente exento: `ivaExempt` en el concepto). Consulta con tu contador el tratamiento de cada cuota.

<h2 id="lo-que-todavia-no-hace">Lo que todavía no hace</h2>

- **Portal y app de Shopify.** El complemento solo se emite por API y por MCP.
- **Guardar el oficio por comercio.** El número y la fecha del oficio se mandan en cada factura.
- **Importar CFDIs con Donatarias** timbrados en otro sistema.

## Preguntas frecuentes

**¿Qué uso de CFDI lleva un recibo de donativo?**
Si el donante es persona física, D04 (Donativos) cuando su régimen lo admite, o S01 si tributa en RESICO (régimen 626): D04 con 626 responde 400 con CFDI40161. G03 si es persona moral y S01 en una factura global a público en general. Con otro uso, la API responde 400.

**¿Tengo que escribir la leyenda?**
No. Si omites donatarias.leyenda, la factura lleva la leyenda oficial del SAT. Si mandas tu propio texto, no puede ir vacío.

**¿Un donativo puede llevar IVA?**
No. Todos los conceptos van como no objeto de impuesto (ObjetoImp 01): taxable: false, sin ivaExempt, ivaRate ni iepsRate, y sin envío.

**¿Puedo facturar un donativo en PPD?**
No. El SAT pide PUE en los comprobantes de donativos. Con PPD, la API responde 400.

**¿Puedo emitir una nota de crédito con el Complemento Donatarias?**
No. Desde la v1.64.1, las notas de crédito rechazan el campo donatarias con 400: el complemento solo va en facturas de ingreso.

**¿Funciona con un agente de IA?**
Sí. El servidor MCP acepta donatarias en create_invoice y preview_invoice, con las mismas validaciones, y el agente te pide el número y la fecha del oficio.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {"@type": "Question", "name": "¿Qué uso de CFDI lleva un recibo de donativo?", "acceptedAnswer": {"@type": "Answer", "text": "Si el donante es persona física, D04 (Donativos) cuando su régimen lo admite, o S01 si tributa en RESICO (régimen 626): D04 con 626 responde 400 con CFDI40161. G03 si es persona moral y S01 en una factura global a público en general. Con otro uso, la API responde 400."}},
    {"@type": "Question", "name": "¿Tengo que escribir la leyenda?", "acceptedAnswer": {"@type": "Answer", "text": "No. Si omites donatarias.leyenda, la factura lleva la leyenda oficial del SAT. Si mandas tu propio texto, no puede ir vacío."}},
    {"@type": "Question", "name": "¿Un donativo puede llevar IVA?", "acceptedAnswer": {"@type": "Answer", "text": "No. Todos los conceptos van como no objeto de impuesto (ObjetoImp 01): taxable: false, sin ivaExempt, ivaRate ni iepsRate, y sin envío."}},
    {"@type": "Question", "name": "¿Puedo facturar un donativo en PPD?", "acceptedAnswer": {"@type": "Answer", "text": "No. El SAT pide PUE en los comprobantes de donativos. Con PPD, la API responde 400."}},
    {"@type": "Question", "name": "¿Puedo emitir una nota de crédito con el Complemento Donatarias?", "acceptedAnswer": {"@type": "Answer", "text": "No. Desde la v1.64.1, las notas de crédito rechazan el campo donatarias con 400: el complemento solo va en facturas de ingreso."}},
    {"@type": "Question", "name": "¿Funciona con un agente de IA?", "acceptedAnswer": {"@type": "Answer", "text": "Sí. El servidor MCP acepta donatarias en create_invoice y preview_invoice, con las mismas validaciones, y el agente te pide el número y la fecha del oficio."}}
  ]
}
</script>

## Relacionados

- [Timbrar una factura](/docs/api/timbrar-factura): `POST /v1/invoices`
- [Crear una nota de crédito](/docs/api/crear-nota-de-credito): `POST /v1/credit_notes` (rechaza `donatarias`)
- [Vista previa de la factura antes de timbrar](/docs/vista-previa-factura-antes-de-timbrar)
- [Validar los datos fiscales del receptor](/docs/validar-datos-del-receptor)
- [Servidor MCP](/docs/api/mcp)
- [Guía de llenado del CFDI para donatarias 2026 (SAT)](https://www.sat.gob.mx/minisitio/DonatariasAutorizadas/documentos/CFDI_Donatarias2026.pdf)

---

Referencia completa: https://cfdi.express/docs/api · OpenAPI: https://api.cfdi.express/openapi.json · Llaves: https://dash.cfdi.express
