---
title: '¿Cómo se realiza el pago de boletos?'
createdAt: 2019-01-24T20:45:53.873Z
updatedAt: 2026-11-19T00:00:00.000Z
contentType: tutorial
productTeam: Financial
slugEN: how-are-the-payments-made-through-boletos-approved
locale: es
hidden: false
---

Existen dos posibilidades para configurar el pago con boleto (Brasil): o con la información bancaria registrada directamente en el módulo **Pago** o a través de un gateway de pagos. [Consulta nuestro manual para configurar boletos (Brasil)](https://help.vtex.com/es/docs/tutorials/como-configurar-boleto-bancario).

En ambos casos, el pedido queda con el status **Pago pendiente** hasta que el pago se notifique a VTEX y se apruebe, y solo entonces sigue su flujo normal. Si el boleto no se paga, el pedido se cancela después de los plazos explicados en [¿En cuánto tiempo un pedido de boleto sin pago se cancela?](https://help.vtex.com/es/docs/tutorials/en-cuanto-tiempo-un-pedido-de-boleto-sin-pago-se-cancela).

La forma de aprobación depende del tipo de configuración:

## Vía VTEX

En este tipo de configuración, la tienda o algún sistema necesita avisar a VTEX que el pago se realizó. Esa notificación puede hacerse vía [conciliación bancaria](https://help.vtex.com/es/docs/tutorials/conciliaciones-bancarias), [vía API](https://developers.vtex.com/docs/api-reference/orders-api#post-/api/oms/pvt/orders/-orderId-/payments/-paymentId-/payment-notification) o [manualmente en Aprobar pago de boleto](https://help.vtex.com/es/docs/tutorials/como-aprobar-un-pago).

> ⚠️ Al aprobar el pago manualmente el pedido avanza aunque el boleto no se haya pagado. Por eso debe confirmarse la recepción del valor antes de cada aprobación. La aprobación manual requiere un [rol](https://help.vtex.com/es/docs/tutorials/roles) con el recurso `Notify payment` de License Manager.

## Vía gateway externo

En este caso, el gateway registrado debe realizar la notificación de pago con VTEX de la misma manera que ocurre con una tarjeta de crédito, por ejemplo. Si el boleto ya se pagó y el pedido continúa con el status **Pago pendiente**, verifica en los logs de la transacción si hay una falla de notificación con el gateway, como se explica en [Comprobar errores o problemas en una transacción](https://help.vtex.com/es/docs/tutorials/comprobar-errores-o-problemas-en-una-transaccion), y ponte en contacto con el gateway para resolverlo.

También es posible aprobar el pago manualmente en **Pedidos > Transacciones**, como se describe en [Aprobar pago de boleto](https://help.vtex.com/es/docs/tutorials/como-aprobar-un-pago). En ese caso, aplican las pautas detalladas en [Vía VTEX](#via-vtex).
