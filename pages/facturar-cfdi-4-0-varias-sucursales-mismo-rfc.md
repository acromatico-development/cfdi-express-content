---
title: "Cómo facturar CFDI 4.0 desde varias sucursales con un mismo RFC"
description: "Registra un RFC una sola vez y timbra CFDI 4.0 desde cada sucursal con su código postal y su serie, usando el campo branch en la API de CFDI Express o en su MCP."
image: "https://videos.acromatico.dev/api/images/assets/PENDIENTE-facturar-cfdi-4-0-varias-sucursales-mismo-rfc.png?w=1600"
author: "Rafael González"
date: "2027-01-01"
updated: "2027-01-01"
keywords: "facturar varias sucursales mismo RFC, sucursales CFDI 4.0, LugarExpedicion sucursal, serie por sucursal CFDI, API CFDI Express sucursales, facturación multi sucursal, MCP CFDI Express"
---
# Cómo facturar CFDI 4.0 desde varias sucursales con un mismo RFC

<!-- TODO: hero pendiente. Diego hará la imagen 16:9 con el PDF real de staging (/workspace/ejemplos-marketing-v178-v179/factura_sucursal.pdf). Subirla a videos.acromatico.dev, sustituir la URL del frontmatter e insertar aquí la imagen ![Un RFC, muchas sucursales: factura CFDI 4.0 desde cada local con CFDI Express](URL). -->
<!-- ENDTODO -->

**Respuesta corta:** desde la v1.78.0 de la [API de CFDI Express](https://cfdi.express/api), das de alta un RFC una sola vez, creas sus sucursales con `POST /v1/merchants/{id}/branches` y mandas el `id` de la sucursal en el campo opcional `branch` al timbrar. Cada sucursal tiene su código postal, que va en `LugarExpedicion`, y puede tener su propia serie.

Si desarrollas para restaurantes, franquicias o cadenas, conoces el detalle: el CFDI lleva en `LugarExpedicion` el código postal del lugar donde se expide. Con sucursales, cada local factura con el suyo y tú guardas un solo emisor en tu sistema.

## Qué toma cada CFDI de la sucursal

La sucursal de la que emites define:

- El `LugarExpedicion`, que es su código postal.
- La zona horaria de la `Fecha` del CFDI.
- El código postal del receptor cuando usa un RFC genérico.
- La serie de las facturas nominativas y globales.
- El CSD con el que se sella el comprobante.

Puedes crear todas las sucursales que necesites, sin costo adicional y sin contratar otro plan.

## Paso 1. Crea la sucursal

Manda el nombre y el código postal a `POST /v1/merchants/{id}/branches`, donde `{id}` es el emisor. La serie es opcional.

Este ejemplo es de pruebas, con el emisor de prueba del SAT:

```bash
curl -X POST https://api.cfdi.express/v1/merchants/<merchantId>/branches \
  -H "Authorization: Bearer sk_test_..." \
  -H "Content-Type: application/json" \
  -d '{
  "name": "Sucursal E2E Monterrey",
  "zip": "64000",
  "serie": "SUC"
}'
```

- `name` sirve para identificar la sucursal en tu sistema. No se timbra.
- `zip` es el código postal de la sucursal y tiene que existir en el catálogo `c_CodigoPostal` del SAT.
- `serie` es la serie de sus facturas nominativas y globales cuando la solicitud no trae `serie`. Si omites este campo o mandas `null`, la sucursal usa la serie del emisor.

Guarda el `id` que te devuelve la API junto al local en tu sistema:

```json
{
  "id": "op2n7vtnumqry0jlgz78hcbr",
  "object": "branch",
  "name": "Sucursal E2E Monterrey",
  "zip": "64000",
  "serie": "SUC",
  "isDefault": false
}
```

Después puedes consultar las sucursales con `GET /v1/merchants/{id}/branches`, cambiar su nombre, código postal o serie con `PATCH`, o eliminar una con `DELETE`. Los documentos que ya timbraste no cambian.

## Paso 2. Timbra la factura con branch

Agrega el `id` de la sucursal en `branch`. Esta factura de prueba salió de la sucursal de Monterrey:

```bash
curl -X POST https://api.cfdi.express/v1/invoices \
  -H "Authorization: Bearer sk_test_..." \
  -H "Content-Type: application/json" \
  -d '{
  "merchantId": "<merchantId>",
  "branch": "op2n7vtnumqry0jlgz78hcbr",
  "receiver": {
    "rfc": "URE180429TM6",
    "name": "UNIVERSIDAD ROBOTICA ESPAÑOLA",
    "zip": "86991",
    "regimenFiscal": "601"
  },
  "usoCfdi": "G03",
  "metodoPago": "PUE",
  "formaPago": "03",
  "items": [
    {
      "productCode": "81112100",
      "unitCode": "E48",
      "quantity": 1,
      "unitPrice": 100,
      "description": "Servicio prueba sucursales E2E"
    }
  ]
}'
```

La factura no manda `serie`, así que tomó la de la sucursal. Este es un fragmento de la respuesta:

```json
{
  "status": "stamped",
  "serie": "SUC",
  "folio": 3,
  "branchId": "op2n7vtnumqry0jlgz78hcbr",
  "lugarExpedicion": "64000",
  "noCertificado": "30001000000500003433"
}
```

El código postal queda fijo cuando la API acepta el documento. Si después cambias el código postal de la sucursal, ese documento conserva el suyo.

### En qué documentos funciona branch

Además de las facturas, puedes mandar `branch` en:

- Facturas globales, con `POST /v1/invoices`.
- Notas de crédito, con `POST /v1/credit_notes`.
- Complementos de pago (REP), con `POST /v1/payments` o `POST /v1/invoices/{id}/payments`.
- Las vistas previas de facturas, notas de crédito y complementos de pago.

La serie propia de la sucursal aplica solo a facturas. Las notas de crédito siguen con la serie `NC` y los complementos de pago con `CP`. El folio interno es uno por emisor y se comparte entre todas sus sucursales. Si cada local necesita numeración corrida, manda tu propio `folio`.

### Facturas globales y RFC genérico

Cuando el receptor usa un RFC genérico (`XAXX010101000` o `XEXX010101000`), `receiver.zip` es el código postal de la sucursal que emite, no el de la predeterminada. En una factura global de la sucursal del ejemplo, ese código postal sería `64000`.

## Qué pasa si no mandas branch

Nada se rompe. Todo emisor tiene una sucursal predeterminada. En los emisores que ya existían se llama «Principal» y conserva su código postal y su CSD de siempre.

- Si timbras una factura o una factura global sin `branch`, sale de la sucursal predeterminada.
- Si timbras una nota de crédito o un complemento de pago sin `branch`, normalmente sale de la misma sucursal que su factura. Un complemento de pago de varias facturas toma la sucursal de la primera de `documents`.
- Si la factura es importada, si la nota usa un `relatedUuid` que no está en tu cuenta o si la sucursal ya se eliminó, la nota o el complemento sale de la predeterminada.

Si quieres cambiar la sucursal predeterminada, manda `PATCH /v1/merchants/{id}/branches/{branchId}` con `{"isDefault": true}`. El código postal del emisor pasa a ser el de la nueva predeterminada. La predeterminada no se puede eliminar.

## CSD y cancelaciones

Al crear una sucursal, esta timbra con el CSD del emisor, así que no necesitas subir otro certificado para empezar. El emisor debe tener su CSD cargado: las cancelaciones siempre se firman con el CSD del emisor, sin importar qué sucursal emitió el CFDI.

<!-- TODO: sección pendiente hasta que se timbre una factura real con un segundo CSD, distinto al del emisor. No publicar antes.
## CSD por sucursal (opcional)

Si el SAT te emitió un certificado para un local, súbelo con `POST /v1/merchants/{id}/branches/{branchId}/csd`. El cuerpo lleva `cer`, `key` y `password`, igual que al subir el CSD del emisor. El certificado debe ser del mismo RFC; si es de otro, la API responde 400 con `csd_rfc_mismatch`.

Sube primero el CSD del emisor y después el de la sucursal. Puedes reemplazar el certificado de la sucursal con `PUT`, consultar sus datos públicos con `GET` o eliminarlo con `DELETE`; si lo eliminas, la sucursal vuelve a timbrar con el CSD del emisor. El CSD de una sucursal se sube por la API REST, no por MCP.

Si al timbrar no se puede usar el CSD guardado de la sucursal, el documento queda en `stamp_failed` con `failure.code` `branch_csd_unusable` y el timbre se devuelve. Vuelve a subir el certificado y timbra de nuevo con otra `Idempotency-Key`.
-->
<!-- ENDTODO -->

## Avisos de vencimiento del CSD

Los webhooks `csd.expiring` y `csd.expired` salen por certificado. Desde la v1.78.0 incluyen el campo `branches`, con el `id` y el `name` de las sucursales que tienen ese CSD. Así sabes de inmediato qué locales usan el certificado que está por vencer o que ya venció.

Los avisos previos salen 30, 15, 7, 3 y 1 día antes del vencimiento. Para recibirlos, tu cuenta necesita un endpoint habilitado y suscrito a esos eventos. Consulta los campos en la [documentación para consultar el CSD](https://cfdi.express/docs/api/obtener-csd).

## Administra sucursales por MCP

El [servidor MCP de CFDI Express](https://cfdi.express/docs/api/mcp) ahora suma 45 herramientas: 36 que usa el modelo y 9 que solo usa la tarjeta de vista previa. Entre ellas están cinco para sucursales:

| Herramienta | Para qué sirve |
| --- | --- |
| `list_branches` | Listar las sucursales. |
| `get_branch` | Consultar una sucursal. |
| `create_branch` | Crear una sucursal. |
| `update_branch` | Actualizar una sucursal. |
| `delete_branch` | Eliminar una sucursal. |

Las herramientas que timbran o muestran la vista previa de facturas, notas de crédito y complementos de pago también aceptan `branch`, igual que `validate_receiver`. El CSD no se sube por MCP; eso se hace por la API REST. Si trabajas con un agente de código, también tienes la [skill de CFDI Express](https://cfdi.express/skill).

## Antes de llevarlo a tu integración

- Todas las sucursales de un emisor tienen el mismo RFC, la misma razón social y el mismo régimen fiscal.
- Si mandas una sucursal que no existe, que se eliminó o que pertenece a otro emisor, la API responde 404 con `branch_not_found`.
- Los documentos anteriores a la v1.78.0 y las facturas importadas tienen `branchId` en `null`.
- La app de CFDI Express para Shopify no cambia.

## Preguntas frecuentes

### ¿Cuántas sucursales puedo crear y cuánto cuestan?

No hay límite de sucursales, no tienen costo adicional y no necesitas otro plan. La API de CFDI Express cuesta $1 MXN por timbre, sin suscripción.

### ¿Tengo que cambiar mi integración actual?

No. El campo branch es opcional. Si no lo mandas, tus facturas, incluidas las globales, salen de la sucursal predeterminada, y las notas de crédito y los complementos de pago toman la sucursal de su factura.

### ¿Puedo usar sucursales para empresas con distinto RFC?

No. Todas las sucursales de un emisor comparten RFC, razón social y régimen fiscal. Una franquicia que factura con su propio RFC se registra como otro emisor.

### ¿Las nóminas aceptan branch?

No. Las nóminas y las retenciones no aceptan branch: salen siempre de la sucursal predeterminada.

### ¿La app de CFDI Express para Shopify cambia con esta función?

No. Las sucursales están disponibles en la API de CFDI Express y en su servidor MCP. La app de CFDI Express para Shopify no cambia.

## Haz tu primera prueba con una sucursal

Crea una sucursal con tu llave de prueba y timbra una factura con `branch`. La API de CFDI Express cuesta $1 MXN por timbre, sin suscripción.

[**Ver la guía de Sucursales**](https://cfdi.express/docs/api/sucursales)

¿Tu plataforma factura por cuenta de otras empresas? Conoce el [Programa de Integradores](https://cfdi.express/integradores). Si tienes dudas, escríbenos a [hola@cfdi.express](mailto:hola@cfdi.express).

## Sigue leyendo

- [Sucursales de un emisor: documentación de la API](https://cfdi.express/docs/api/sucursales)
- [Servidor MCP de CFDI Express](https://cfdi.express/docs/api/mcp)
- [API de CFDI Express](https://cfdi.express/api)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "¿Cuántas sucursales puedo crear y cuánto cuestan?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No hay límite de sucursales, no tienen costo adicional y no necesitas otro plan. La API de CFDI Express cuesta $1 MXN por timbre, sin suscripción."
      }
    },
    {
      "@type": "Question",
      "name": "¿Tengo que cambiar mi integración actual?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. El campo branch es opcional. Si no lo mandas, tus facturas, incluidas las globales, salen de la sucursal predeterminada, y las notas de crédito y los complementos de pago toman la sucursal de su factura."
      }
    },
    {
      "@type": "Question",
      "name": "¿Puedo usar sucursales para empresas con distinto RFC?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. Todas las sucursales de un emisor comparten RFC, razón social y régimen fiscal. Una franquicia que factura con su propio RFC se registra como otro emisor."
      }
    },
    {
      "@type": "Question",
      "name": "¿Las nóminas aceptan branch?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. Las nóminas y las retenciones no aceptan branch: salen siempre de la sucursal predeterminada."
      }
    },
    {
      "@type": "Question",
      "name": "¿La app de CFDI Express para Shopify cambia con esta función?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. Las sucursales están disponibles en la API de CFDI Express y en su servidor MCP. La app de CFDI Express para Shopify no cambia."
      }
    }
  ]
}
</script>
