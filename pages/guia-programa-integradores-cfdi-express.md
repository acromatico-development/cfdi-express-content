---
title: "Guía del programa de integradores de CFDI Express"
description: "Aprende a solicitar tu entrada al Programa de Integradores de CFDI Express, conectar a tus clientes con OAuth, compartir tu link de referidos y cobrar comisiones."
image: "https://videos.acromatico.dev/api/images/assets/f02637eb-5bd0-4392-834b-f973bda55d12.png"
author: "Rafael González"
date: "2026-12-29"
updated: "2026-12-29"
keywords: "programa de integradores CFDI Express, integradores API CFDI, referidos CFDI Express, OAuth CFDI Express, OAuth PKCE facturación, conectar CFDI Express, comisiones por referidos CFDI, integrar API CFDI"
---
# Guía del programa de integradores de CFDI Express

![guía del Programa de Integradores para conectar a tus clientes y ganar comisiones](https://videos.acromatico.dev/api/images/assets/273dd943-dec3-40e8-a7a9-a311ddbbf491.png)

**Respuesta corta:** para entrar al Programa de Integradores, el dueño de tu espacio de trabajo envía una solicitud en [dash.cfdi.express/integradores](https://dash.cfdi.express/integradores). Cuando la aprobemos, puedes conectar tu producto con OAuth, compartir tu link de referidos o hacer las dos cosas, y ganar una comisión por las compras de saldo de las cuentas nuevas que lleguen contigo.

Si desarrollas software para otras empresas o les recomiendas herramientas de facturación, la idea es sencilla: **tus clientes facturan, tú ganas**. En esta guía te explicamos, paso a paso, cómo empezar y cómo consultar tus comisiones.

Si todavía estás evaluando el programa, consulta los beneficios y las comisiones del [Programa de Integradores de CFDI Express](https://cfdi.express/integradores).

## Qué es el Programa de Integradores

Es el programa para quien lleva la [API de CFDI Express](https://cfdi.express/docs/api) a otras empresas. Con la API de CFDI Express, tus clientes obtienen CFDI 4.0 válido ante el SAT y soporte en español. Así funciona:

1. Envías tu solicitud.
2. La revisamos y te avisamos por correo.
3. Conectas tu producto con OAuth, compartes tu link de referidos o combinas ambas opciones.
4. Cuando una cuenta referida compra saldo, se registra tu comisión.
5. Recibes un pago mensual en MXN, contra el CFDI que nos emites.

## Para quién es

- **Plataformas y SaaS que conectan a sus clientes.** Por ejemplo, si tu sistema de cobranza factura para varias empresas, cada cliente puede conectar su propia cuenta de CFDI Express a tu producto con OAuth, sin compartirte su contraseña ni sus llaves de API.
- **Agencias y consultores que recomiendan la API.** No necesitas programar para participar: con compartir tu link de referidos basta. En ese caso, puedes pasar del paso 1 al paso 3.

Si solo vas a facturar con tu propia cuenta, no necesitas OAuth: usa una llave de la API de CFDI Express.

## Requisitos

- Una cuenta de CFDI Express. Si no tienes una, [créala gratis](https://dash.cfdi.express/sign-up?utm_source=cfdi.express&utm_medium=blog&utm_campaign=guia-programa-integradores-cfdi-express&utm_content=requisitos); al verificar tu correo recibes **500 timbres de prueba gratis**.
- Ser el **dueño del espacio de trabajo**, porque solo esa persona puede enviar la solicitud. Para administrar las apps OAuth, el dueño necesita tener su correo verificado.
- Tener a la mano los seis datos de la solicitud, que son obligatorios: razón social o nombre comercial; RFC mexicano de persona física o moral, con el que facturarás tus comisiones; URL de tu producto o sitio; caso de uso principal; timbres que proyectas al mes; y persona de contacto, con su correo.
- Para cobrar tus comisiones, emitir un CFDI por ellas.
- Si vas a integrar tu producto, contar con un servidor donde guardar las credenciales de tu app.

En la solicitud también puedes elegir, de forma opcional, el **emisor de comisiones**: un emisor activo de tu cuenta con el que nos facturas tus comisiones desde el panel; puedes seleccionarlo después en la pestaña **Cobro**.

## Paso 1. Solicita tu entrada al programa

1. Entra a [https://dash.cfdi.express/integradores](https://dash.cfdi.express/integradores) con la cuenta del dueño del espacio de trabajo.
2. Completa la solicitud. En el caso de uso principal, explica qué hace tu producto y cómo usarían la facturación tus clientes.
3. Acepta los [Términos del Programa de Integradores](https://cfdi.express/terminos/integradores) y envía la solicitud. Aceptarlos es obligatorio. Si ya habías entrado al programa con una versión anterior, se te pedirá aceptar la versión vigente.
4. Espera nuestra respuesta, que te llegará por correo.

| Estado | Qué significa |
| --- | --- |
| Pendiente | Estamos revisando tu solicitud. |
| Aprobada | Ya puedes crear apps, usar tu link y generar comisiones. |
| Rechazada | Puedes corregir la solicitud y enviarla de nuevo. |

Antes de la aprobación no tienes apps, link ni comisiones, y las cuentas creadas antes no cuentan como referidas. Espera a que te aprobemos para invitar a tus clientes.

## Paso 2. Crea tus apps OAuth

1. En [Integradores](https://dash.cfdi.express/integradores), crea una app OAuth. Puedes tener hasta **5 apps por espacio de trabajo**, y las desactivadas también cuentan. El dueño las administra; los miembros pueden verlas.
2. Guarda el `client_id` y el `client_secret`. El secreto se muestra una sola vez: guárdalo en tu servidor, nunca en el navegador ni en una app móvil.
3. Registra tus URLs de retorno (`redirect_uri`), por ejemplo `https://tuproducto.com/oauth/callback`. Deben usar `https`; `http` solo se acepta en `localhost` y `127.0.0.1`. Tienen que coincidir exactamente con las que envía tu producto.
4. Pon el nombre y el logo de tu app, que es lo que ven tus clientes al autorizarla.

Si pierdes el secreto o se expone, genera otro: el anterior deja de funcionar de inmediato, así que actualiza tu servidor en ese momento.

### Cómo funciona la conexión con OAuth y PKCE

La conexión usa el flujo de código de autorización de OAuth con **PKCE S256**. PKCE protege el intercambio del código: tu producto genera un valor secreto en cada intento y lo comprueba al pedir los tokens.

1. Tu cliente presiona el botón «Conectar con CFDI Express» en tu producto. En cada intento, genera un `state` y un `code_verifier` nuevos, guárdalos en la sesión y manda a la persona a CFDI Express con el `code_challenge`.
2. En CFDI Express, tu cliente inicia sesión o crea su cuenta, elige su espacio de trabajo y autoriza a tu app. También decide si te da acceso de «Lectura y escritura» o de «Solo lectura».
3. Tu cliente regresa a tu producto con un código de un solo uso, que vence en 10 minutos. Si la respuesta trae un error, no conectes nada; si trae el código, compara `state` con el que guardaste antes de continuar.
4. Tu servidor intercambia ese código y el `code_verifier` por un access token y un refresh token. Recibes el refresh token si pediste `offline_access`. Guarda los tokens cifrados.
5. Con el access token, tu servidor usa la API de CFDI Express en nombre de tu cliente para registrar emisores, timbrar, consultar o cancelar. Los timbres salen del saldo de la cuenta conectada.

Tu cliente puede quitarte el acceso cuando quiera desde [sus conexiones](https://dash.cfdi.express/connections).

### Prueba con mode:test antes de pasar a producción

La misma app sirve para pruebas y para producción. En cada conexión pide exactamente uno de estos alcances:

- `mode:test`: modo de prueba. Timbra en el sandbox del SAT, sin costo y sin validez fiscal.
- `mode:live`: modo de producción. Emite CFDI reales y consume el saldo de la cuenta conectada.

Por ejemplo, para empezar en modo de prueba usa:

```text
scope=openid email offline_access mode:test
```

1. Conecta una cuenta nueva: créala dentro del flujo y verifica su correo para recibir los 500 timbres de prueba.
2. Registra el emisor de pruebas con uno de los CSD de pruebas del SAT y timbra una factura.
3. Repite la conexión con una cuenta que ya existía, y prueba también «Solo lectura», negar el acceso y desconectar.
4. Cuando todo funcione, cambia `mode:test` por `mode:live` y pide a tus clientes que conecten su cuenta.

Una conexión de prueba no se convierte en una de producción. Cada modo tiene sus propios emisores, documentos y saldo. Los endpoints, los parámetros y un ejemplo completo de servidor están en la [documentación de OAuth de CFDI Express](https://cfdi.express/docs/api/oauth).

## Paso 3. Comparte tu link de referidos

Cuando te aprobemos, comparte tu link de referidos con tus clientes por correo, en tu sitio o por mensaje directo. Tiene este formato:

```text
https://dash.cfdi.express/sign-up?ref=TUCODIGO
```

El parámetro `?ref=` funciona en cualquier página de `dash.cfdi.express`, no solo en la de registro.

Una cuenta **nueva** queda ligada a ti de dos formas:

- **Con tu link de referidos:** la persona lo abre y crea su cuenta en los siguientes **90 días**, en el mismo navegador.
- **Con tu app OAuth:** la persona crea su cuenta dentro del flujo para conectar tu app.

Toma en cuenta estas reglas:

- Si la persona abrió varios links, cuenta el primero que sea válido.
- Si hay link y app OAuth, gana el link. Sin link, cuenta la app dentro de cuyo flujo se creó la cuenta.
- Solo cuentan cuentas nuevas. Si una cuenta que ya existía conecta tu app, la conexión funciona, pero no queda ligada a ti.
- La relación es permanente y no se puede agregar después.
- No hay autorreferidos: tus cuentas y las de tu equipo no cuentan.

## Paso 4. Revisa y cobra tus comisiones

Ganas un porcentaje de lo que la cuenta referida paga por su saldo, calculado **sobre el monto sin IVA** y en pesos mexicanos.

| Compra | Comisión | Ejemplo pagado | Sin IVA | Ganas |
| --- | --- | --- | --- | --- |
| Recarga libre o automática | 10 % | $100.00 | $86.21 | **$8.62** |
| Paquete de 1,000 timbres | 5 % | $800.00 | $689.66 | **$34.48** |
| Paquete de 5,000 timbres | 5 % | $4,000.00 | $3,448.28 | **$172.41** |
| Paquete de 10,000 timbres | 5 % | $8,000.00 | $6,896.55 | **$344.83** |
| Paquete de 20,000 timbres | 3 % | $14,000.00 | $12,068.97 | **$362.07** |
| Paquete de 50,000 timbres | 3 % | $35,000.00 | $30,172.41 | **$905.17** |
| Paquete de 100,000 timbres | 0 % | $65,000.00 | $56,034.48 | **$0.00** |

Por ejemplo, si tu referido hace una recarga de $100, la base sin IVA es de $86.21 y tu comisión del 10 % es de $8.62. La recarga libre se calcula igual con cualquier monto. Consulta los [precios vigentes de la API](https://cfdi.express/docs/api#precio).

- La comisión aplica a **todas** las compras de saldo de la cuenta mientras siga ligada a ti, sin límite de tiempo.
- El paquete de 100,000 timbres no genera comisión.
- Los regalos, bonos y transferencias de saldo no generan comisión.
- Los planes de la app de CFDI Express para Shopify tampoco.

### Del registro de la comisión al pago

1. Cada comisión queda **en espera** durante los primeros 30 días después de la compra.
2. A los 30 días, si la compra sigue en pie, la comisión se aprueba, pasa a **por pagar** y entra al siguiente pago.
3. Acumula al menos **$1,000 MXN** por pagar. Si no llegas a ese mínimo, el saldo se conserva para el mes siguiente.
4. Emite un CFDI por tus comisiones para cobrarlas.
5. Recibes un **pago mensual en MXN**.

El dueño del espacio de trabajo consulta el detalle por mes en **Integradores → Comisiones**.

| Estado | Qué significa |
| --- | --- |
| En espera | Los primeros 30 días después de la compra. |
| Por pagar | Pasaron los 30 días y la compra sigue en pie. Entra al siguiente pago. |
| Pagada | Ya te la pagamos. |
| Cancelada | La compra se reembolsó. Si la comisión ya estaba pagada, se descuenta del siguiente pago. |

### Cómo cobras tus comisiones

1. El dueño del espacio de trabajo registra en la pestaña **Cobro** de Integradores su CLABE, banco, titular y RFC.
2. Hacemos el corte el **día 1 de cada mes** y pagamos en MXN por **SPEI**. El mínimo para pagar es de **$1,000 MXN**; si tu saldo es menor, pasa al mes siguiente.
3. Para facturar tus comisiones, genera la factura desde el panel, con vista previa y retenciones según tu régimen, o sube el XML que generaste en otro sistema. Si tu régimen es el **625**, sube el XML para que nuestro equipo lo revise. Ninguna de estas opciones gasta timbres ni saldo.

El cobro de comisiones se rige por los [Términos del Programa de Integradores](https://cfdi.express/terminos/integradores). Aceptarlos es obligatorio.

## Preguntas frecuentes

### ¿Necesito programar para participar?

No. Con el link de referidos basta. Usa OAuth solo si quieres que tus clientes conecten su cuenta de CFDI Express a tu producto.

### ¿Qué pasa si mi cliente ya tiene cuenta en CFDI Express?

Puede conectarla a tu app y la conexión funciona, pero esa cuenta no queda ligada a ti como referida. Solo cuentan las cuentas nuevas.

### ¿Ser referido me da acceso a la cuenta de mi cliente?

No. De cada cuenta referida ves su nombre, fecha de alta, origen y totales, pero no su correo, su RFC ni sus facturas. Para operar en su nombre, el dueño de la cuenta tiene que conectarla a tu app.

### ¿Cuánto les cuesta la API de CFDI Express a mis clientes?

Con la recarga libre, la API de CFDI Express cuesta $1 MXN por timbre, sin suscripción; también hay paquetes de timbres. Tus clientes obtienen CFDI 4.0 válido ante el SAT y soporte en español.

### ¿Puedo participar también en el programa de Partners de Shopify?

Sí. Son programas independientes y puedes participar en ambos. Integradores es para quien conecta o recomienda la API de CFDI Express; Partners es para quien recomienda la app de CFDI Express para Shopify, y tiene su propio registro y sus propias comisiones.

## Empieza como integrador

Conecta tu producto con OAuth o comparte tu link de referidos. En cualquiera de los dos casos, ganas una comisión por las compras de saldo de las cuentas nuevas que lleguen contigo.

[**Solicita entrar al programa**](https://dash.cfdi.express/integradores)

¿Tienes dudas? Escríbenos a [hola@cfdi.express](mailto:hola@cfdi.express).

## Sigue leyendo

- [Programa de Integradores de CFDI Express](https://cfdi.express/integradores)
- [Documentación del Programa de Integradores](https://cfdi.express/docs/api/integradores)
- [Conectar con CFDI Express: documentación de OAuth](https://cfdi.express/docs/api/oauth)
- [Referencia de la API de CFDI Express](https://cfdi.express/docs/api)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "¿Necesito programar para participar?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. Con el link de referidos basta. Usa OAuth solo si quieres que tus clientes conecten su cuenta de CFDI Express a tu producto."
      }
    },
    {
      "@type": "Question",
      "name": "¿Qué pasa si mi cliente ya tiene cuenta en CFDI Express?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Puede conectarla a tu app y la conexión funciona, pero esa cuenta no queda ligada a ti como referida. Solo cuentan las cuentas nuevas."
      }
    },
    {
      "@type": "Question",
      "name": "¿Ser referido me da acceso a la cuenta de mi cliente?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. De cada cuenta referida ves su nombre, fecha de alta, origen y totales, pero no su correo, su RFC ni sus facturas. Para operar en su nombre, el dueño de la cuenta tiene que conectarla a tu app."
      }
    },
    {
      "@type": "Question",
      "name": "¿Cuánto les cuesta la API de CFDI Express a mis clientes?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Con la recarga libre, la API de CFDI Express cuesta $1 MXN por timbre, sin suscripción; también hay paquetes de timbres. Tus clientes obtienen CFDI 4.0 válido ante el SAT y soporte en español."
      }
    },
    {
      "@type": "Question",
      "name": "¿Puedo participar también en el programa de Partners de Shopify?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Sí. Son programas independientes y puedes participar en ambos. Integradores es para quien conecta o recomienda la API de CFDI Express; Partners es para quien recomienda la app de CFDI Express para Shopify, y tiene su propio registro y sus propias comisiones."
      }
    }
  ]
}
</script>
