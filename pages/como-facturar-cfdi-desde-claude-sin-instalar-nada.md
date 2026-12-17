---
title: "Cómo facturar CFDI 4.0 desde Claude sin instalar nada"
description: "Conecta CFDI Express desde el directorio de conectores de Claude con tu cuenta. Pide «Timbra esta venta» y revisa la vista previa antes de timbrar."
image: "https://videos.acromatico.dev/api/images/assets/7bc17402-3763-4bab-b704-fa249f34508e.png"
author: "Rafael González"
date: "2026-12-13"
keywords: "cómo facturar desde Claude, facturar CFDI 4.0 desde Claude, directorio de conectores de Claude, conector MCP CFDI Express, facturar con agente de IA, timbrar factura con IA, CFDI Express Claude"
---
# Cómo facturar CFDI 4.0 desde Claude sin instalar nada

![Hero del blog de CFDI Express sobre facturar CFDI 4.0 con el conector MCP sin instalar nada: conversación pidiendo «Timbra esta venta», vista previa y archivos factura.pdf y factura.xml.](https://videos.acromatico.dev/api/images/assets/823b8be0-c39e-4350-a74c-fd5c9e8109b9.png)

**Respuesta corta:** para facturar CFDI 4.0 desde Claude sin instalar nada, conecta CFDI Express desde el [directorio de conectores de Claude](https://claude.ai/directory/cfdi-express) e inicia sesión con tu cuenta del dashboard de CFDI Express. Luego pídele en español «Timbra esta venta» con los datos del cliente y de la venta: tu agente prepara la factura, te muestra la vista previa y, cuando la autorizas, la timbra ante el SAT y te entrega el PDF y el XML.

CFDI Express ya está disponible en el directorio de conectores de Claude. Antes había que agregar el servidor MCP como conector personalizado y pegar su URL; ahora lo encuentras en el directorio y lo conectas desde ahí.

## Qué necesitas antes de empezar

- **Una cuenta de CFDI Express.** La creas en [dash.cfdi.express](https://dash.cfdi.express/sign-up?utm_source=cfdi.express&utm_medium=blog&utm_campaign=como-facturar-cfdi-desde-claude-sin-instalar-nada&utm_content=requisitos).
- **Un CSD vigente** (Certificado de Sello Digital) en el emisor con el que vas a facturar.
- **Saldo de timbres** para timbrar o cancelar. Las vistas previas no timbran y no consumen timbres.
- **Una cuenta de Claude** donde puedas usar conectores.

Los certificados solo se suben y validan desde el dashboard o por la API; el agente no puede arreglar un CSD vencido.

## Cómo conectar CFDI Express desde el directorio de conectores de Claude

1. Abre la página de CFDI Express en el [directorio de conectores de Claude](https://claude.ai/directory/cfdi-express).
2. Conecta CFDI Express desde esa página.
3. Cuando Claude te pida iniciar sesión, entra con tu cuenta del dashboard de CFDI Express. La conexión usa OAuth 2.1, así que no tienes que copiar ni pegar llaves.
4. Listo: ya puedes pedirle facturas a Claude en la misma conversación.

Si todavía no quieres timbrar facturas reales, puedes practicar primero en modo de pruebas (más abajo). Los detalles técnicos del servidor MCP, como los endpoints y la autenticación, están en la [documentación del servidor MCP de CFDI Express](https://cfdi.express/docs/api/mcp).

## Tu primer pedido: «Timbra esta venta»

Háblale como le hablarías a tu contador, con los datos del cliente y de la venta. Por ejemplo:

> Timbra esta venta: 2 teclados mecánicos de $1,740 cada uno para XENON INDUSTRIAL ARTICLES, RFC XIA190128J61, código postal 01160, régimen 601. Pagaron por transferencia, uso G03. Mándame el PDF.

Con eso, el agente:

- Identifica el emisor con el que vas a facturar y, si tienes varios, te pregunta cuál usar.
- Busca la clave de producto y la clave de unidad en los catálogos del SAT.
- Calcula impuestos y totales.
- Te muestra la vista previa antes de timbrar.
- Cuando la autorizas, timbra el CFDI 4.0 y te devuelve la liga del PDF y del XML.

Si falta un dato del cliente, por ejemplo el régimen fiscal, te lo pregunta en vez de inventarlo.

## Revisa antes de timbrar

Antes de timbrar, el agente te muestra la vista previa de la factura: receptor, conceptos, impuestos y total. La vista previa no va al SAT, no consume timbre ni saldo y no aparta folio, así que puedes pedir cambios en el mismo chat las veces que necesites, por ejemplo: «ponle 50,000 más IVA y que sea PPD».

Cuando todo está bien, lo autorizas en la conversación y el agente timbra. Si le confirmas dos veces, se timbra una sola factura. La vista previa es la opción por omisión, pero si ya revisaste los datos puedes pedirle que timbre directo.

Este flujo aplica a facturas, notas de crédito, complementos de pago y recibos de nómina. Las retenciones todavía no tienen vista previa. Lo explicamos a detalle en [Factura desde ChatGPT o Claude: revisa antes de timbrar](https://cfdi.express/blog/factura-chatgpt-claude-revisa-antes-de-timbrar).

## Qué más le puedes pedir

- **Facturas de ingreso:** PUE, PPD o factura global a «Público en general».
- **Notas de crédito** por una devolución, reembolso o descuento.
- **Complementos de pago (REP 2.0)** contra facturas PPD.
- **Recibos de nómina (Nómina 1.2).**
- **Constancias de retenciones** de plataformas tecnológicas.
- **Cancelaciones** de CFDI timbrados con los motivos 01 a 04 del SAT.
- **Consultas a los catálogos del SAT:** claves de producto, unidades, usos de CFDI, regímenes fiscales y formas de pago.
- **Revisar los datos fiscales de un cliente** antes de facturarle: detecta errores de formato y de reglas de CFDI 4.0, sin gastar timbres.
- **Consultar y descargar** tus facturas, pagos, nóminas y retenciones, con ligas temporales al XML y al PDF.

## Practica en modo de pruebas

Si quieres probar el flujo sin gastar timbres, conecta el modo de pruebas con la URL `https://api.cfdi.express/mcp/test` como conector personalizado en Claude. Timbra contra el sandbox del SAT: es gratis, ilimitado y no toca tu saldo de producción. Los CFDI de prueba son iguales a los reales, salvo por su validez fiscal.

## Precio

$1 MXN por timbre, sin suscripción. CFDI 4.0 válido ante el SAT y soporte en español.

## Preguntas frecuentes

### ¿Necesito instalar algo para facturar desde Claude?

No. Conectas CFDI Express desde el directorio de conectores de Claude e inicias sesión con tu cuenta del dashboard de CFDI Express. No hay instalaciones locales ni llaves que copiar.

### ¿Qué necesito para empezar?

Una cuenta de CFDI Express, un CSD vigente en el emisor y saldo de timbres para timbrar o cancelar. Las vistas previas no consumen timbres.

### ¿El agente timbra sin preguntarme?

Antes de timbrar, el agente te muestra la vista previa de la factura y espera tu autorización. Si ya revisaste los datos, puedes pedirle que timbre directo.

### ¿Puedo probar antes de timbrar facturas reales?

Sí. El modo de pruebas, con la URL `https://api.cfdi.express/mcp/test`, timbra contra el sandbox del SAT, es gratis e ilimitado y no toca tu saldo de producción.

### ¿Cuánto cuesta?

$1 MXN por timbre, sin suscripción. CFDI 4.0 válido ante el SAT y soporte en español.

### ¿Qué puedo hacer además de timbrar facturas?

Puedes pedir notas de crédito, complementos de pago (REP 2.0), recibos de nómina, constancias de retenciones de plataformas tecnológicas, cancelaciones con los motivos 01 a 04 del SAT, consultas a los catálogos del SAT y la descarga del XML y el PDF de tus documentos.

## Sigue leyendo

- [Factura CFDI desde tu agente de IA](https://cfdi.express/agente)
- [Servidor MCP de CFDI Express](https://cfdi.express/docs/api/mcp)
- [Factura desde ChatGPT o Claude: revisa antes de timbrar](https://cfdi.express/blog/factura-chatgpt-claude-revisa-antes-de-timbrar)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "¿Necesito instalar algo para facturar desde Claude?",
      "acceptedAnswer": {"@type": "Answer", "text": "No. Conectas CFDI Express desde el directorio de conectores de Claude e inicias sesión con tu cuenta del dashboard de CFDI Express. No hay instalaciones locales ni llaves que copiar."}
    },
    {
      "@type": "Question",
      "name": "¿Qué necesito para empezar?",
      "acceptedAnswer": {"@type": "Answer", "text": "Una cuenta de CFDI Express, un CSD vigente en el emisor y saldo de timbres para timbrar o cancelar. Las vistas previas no consumen timbres."}
    },
    {
      "@type": "Question",
      "name": "¿El agente timbra sin preguntarme?",
      "acceptedAnswer": {"@type": "Answer", "text": "Antes de timbrar, el agente te muestra la vista previa de la factura y espera tu autorización. Si ya revisaste los datos, puedes pedirle que timbre directo."}
    },
    {
      "@type": "Question",
      "name": "¿Puedo probar antes de timbrar facturas reales?",
      "acceptedAnswer": {"@type": "Answer", "text": "Sí. El modo de pruebas, con la URL `https://api.cfdi.express/mcp/test`, timbra contra el sandbox del SAT, es gratis e ilimitado y no toca tu saldo de producción."}
    },
    {
      "@type": "Question",
      "name": "¿Cuánto cuesta?",
      "acceptedAnswer": {"@type": "Answer", "text": "$1 MXN por timbre, sin suscripción. CFDI 4.0 válido ante el SAT y soporte en español."}
    },
    {
      "@type": "Question",
      "name": "¿Qué puedo hacer además de timbrar facturas?",
      "acceptedAnswer": {"@type": "Answer", "text": "Puedes pedir notas de crédito, complementos de pago (REP 2.0), recibos de nómina, constancias de retenciones de plataformas tecnológicas, cancelaciones con los motivos 01 a 04 del SAT, consultas a los catálogos del SAT y la descarga del XML y el PDF de tus documentos."}
    }
  ]
}
</script>
