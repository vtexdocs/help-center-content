---
title: 'Cómo funciona Modificar pedido'
id: 56TO0bOFXsfmpc7YZ3wIUZ
status: PUBLISHED
createdAt: 2023-11-27T14:51:09.723Z
updatedAt: 2025-06-11T14:18:22.910Z
publishedAt: 2025-06-11T14:18:22.910Z
firstPublishedAt: 2023-11-27T22:39:50.675Z
contentType: tutorial
productTeam: Post-purchase
author: 5l9ZQjiivHzkEVjafL4O6v
slugEN: how-order-modification-works
legacySlug: como-funciona-modificar-pedido-beta
locale: es
subcategoryId: 2t00bBkcAwIkgSCGKsMOwY
---

La funcionalidad **Modificar pedido** brinda la posibilidad de editar un pedido de múltiples maneras, ya sea para atender las preferencias del cliente, abordar la falta de disponibilidad de productos u otras razones. Los principales tipos de modificaciones en el pedido son:

- **Agregar:** una cantidad de ítems o nuevos productos.
- **Remover:** una cantidad parcial o total de ítems.
- **Modificar peso:** posibilidad de modificar el peso de los ítems, aumentándolo o disminuyéndolo según necesidad.
- **Sustituir ítems:** permite reemplazar unos ítems por otros, incluyendo aquellos con precios basados en peso.
- **Modificar precio:** modificar el valor total del pedido.

En la siguiente guía puedes consultar las instrucciones sobre [Cómo modificar pedidos](/es/docs/tutorials/como-modificar-pedidos). Este artículo aborda otros aspectos sobre **Modificar pedido** y se organiza de la siguiente forma:

- [Modificación vía Admin VTEX](#modificacion-via-admin-vtex)
- [Modificación vía API](#modificacion-via-api)
- [Características generales](#caracteristicas-generales)
- [Cambios de precio](#cambios-de-precio)

## Modificaciones a través del Admin VTEX y API

Existen dos vías por las cuales se puede modificar un pedido:

- [Vía Admin VTEX](#modificacion-via-admin-vtex)
- [Vía API](#modificacion-via-api)

### Modificación vía Admin VTEX

> ⚠️ Solo los pedidos con status `preparando envío` pueden modificarse desde el Admin VTEX.

Esta modificación en el Admin VTEX se realiza desde la [página de detalles del pedido](https://help.vtex.com/es/docs/tutorials/pagina-de-detalles-del-pedido), a la que puedes acceder en **Pedidos > Todos los pedidos** seleccionando el pedido deseado.

También puedes acceder al pedido a través de la barra de búsqueda situada en la parte superior del Admin VTEX siguiendo los pasos a continuación:

1. Haz clic en la barra de búsqueda.
2. De entre las opciones, selecciona **Pedidos**.
3. Ingresa alguno de los siguientes criterios:
- ID del pedido
- Nombre del cliente
- Email del cliente
- Documento del cliente

Para más información consulta el artículo [Cómo modificar pedidos](https://help.vtex.com/es/docs/tutorials/como-modificar-pedidos).

### Modificación vía API

> ⚠️ Es posible modificar pedidos en cualquier status siempre que se respeten las restricciones de la funcionalidad Modificar pedidos. Para más información consulta las [características generales](#caracteristicas-generales) y la sección [Cambios de precio](#cambios-de-precio).

Para modificar pedidos, ver los cambios realizados o ajustar la configuración de modificación de pedidos por API puedes usar los siguientes endpoints.

- [Create order modifications](https://developers.vtex.com/docs/api-reference/orders-api#patch-/api/order-system/orders/-changeOrderId-/changes).
- [Preview order modifications](https://developers.vtex.com/docs/api-reference/orders-api#post-/api/order-system/orders/-changeOrderId-/changes/preview).
- [Get order modifications detail](https://developers.vtex.com/docs/api-reference/orders-api#get-/api/order-system/orders/-changeOrderId-/changes/-changeRequestId-).
- [Get order modifications history](https://developers.vtex.com/docs/api-reference/orders-api#get-/api/order-system/orders/-changeOrderId-/changes).
- [Retry order modifications](https://developers.vtex.com/docs/api-reference/orders-api#post-/api/order-system/orders/-changeOrderId-/changes/-changeRequestId-/retry).
- [Cancel order modifications](https://developers.vtex.com/docs/api-reference/orders-api#post-/api/order-system/orders/-changeOrderId-/changes/-changeRequestId-/cancel).
- [Get Order modifications settings](https://developers.vtex.com/docs/api-reference/orders-api#get-/api/order-system/orders/changes/settings).
- [Update Order modifications settings](https://developers.vtex.com/docs/api-reference/orders-api#put-/api/order-system/orders/changes/settings).

El historial de modificaciones en el pedido se registra en la [página de detalles](/es/docs/tutorials/pagina-de-detalles-del-pedido), en la sección **Historial de ítems modificados**. Para consultar esta información a través de la API, utiliza el endpoint [Get order modifications history](https://developers.vtex.com/docs/api-reference/orders-api#get-/api/order-system/orders/-changeOrderId-/changes).

## Características generales

La funcionalidad **Modificar pedidos** tiene características específicas, como se muestra en la tabla a continuación:

| Tema | Descripción |
|---|--- |
| Número de modificaciones en el pedido | No hay un límite específico respecto a la cantidad de veces que el pedido puede modificarse. |
| Pedidos incompletos | No es posible modificar [pedidos incompletos](/es/docs/tutorials/como-encontrar-un-pedido), es decir, aquellos que carecen de la información necesaria para su procesamiento en la plataforma VTEX. |
| Cuentas franquicia | Es posible modificar pedidos en los que el seller sea una cuenta franquicia. |
|  Marketplace VTEX, certificado, partner y externo | La funcionalidad Modificar pedidos se comporta de la misma forma en los distintos escenarios de marketplaces en VTEX:<ul><li>Es posible modificar pedidos de tiendas que operan tanto como [sellers VTEX](/es/docs/tutorials/estrategias-de-marketplace-en-vtex#como-seller-vtex) como [marketplaces VTEX](/es/docs/tutorials/estrategias-de-marketplace-en-vtex#ser-un-marketplace-vtex).</li><li>Es posible modificar pedidos de [Multilevel Omnichannel Inventory (MOI)](/es/docs/tutorials/multilevel-omnichannel-inventory) cuando se realizan en [marketplaces externos](https://developers.vtex.com/docs/guides/change-orders-multilevel-omnichannel-inventory-external-marketplaces).</li><li>Es posible modificar pedidos realizados en [marketplaces certificados](/es/docs/tutorials/estrategias-de-marketplace-en-vtex#integrado-con-un-marketplace-certificado) y [marketplaces partners](/es/docs/tutorials/estrategias-de-marketplace-en-vtex#integrado-con-un-marketplace-partner).</li></ul> |
| Reserva | La [reserva](/es/docs/tutorials/como-se-maneja-la-reserva) de ítems en escenarios de modificación de pedidos es automática. |
| Actualización de stock | Al modificar un pedido, el [stock de la tienda](/es/docs/tutorials/gestionar-items-en-inventario) no se actualiza automáticamente; esto debe hacerlo la tienda en el Admin VTEX en **Catálogo > Stock > Gestión del stock**, o a través de la API, utilizando el endpoint [Update inventory by SKU and warehouse](https://developers.vtex.com/docs/api-reference/logistics-api#put-/api/logistics/pvt/inventory/skus/-skuId-/warehouses/-warehouseId-). |
| Permiso en Licence Manager | Para que un usuario pueda modificar pedidos, su rol debe estar asociado con al menos uno de los siguientes [recursos de Licence Manager](/es/docs/tutorials/recursos-del-license-manager):<ul><li>`Orders Full Access`</li><li>`Change order`</li></ul> |

## Cambios de precio

Cuando la modificación de ítems en el pedido aumenta o disminuye el valor original de la compra, la comunicación del módulo **Pedidos** se envía automáticamente a **Pagos** y ocurre de la siguiente manera:

- **Precio inferior tras las modificaciones:** el comportamiento depende del status del pago en el [flujo de transacciones](/es/docs/tracks/flujo-de-una-transaccion).
    - Cuando el pago ya fue liquidado (status `settled`), se envía una notificación al [gateway](/es/tracks/payments--6GAS7ZzGAm7AGoEAwDbwJG/kdPbEIWf8Xq8tESQvViMB#gateway) de pago para reembolsar el valor que se debe devolver al cliente.
    - Si no se ha liquidado el pago, se envía una notificación al gateway para modificar el total del pedido.
- **Precio más alto tras las modificaciones:** se envía una notificación al gateway de pagos para pedir al cliente que pague el valor adicional.

Consulta la tabla siguiente para obtener más información sobre el pago y la facturación al modificar pedidos:

| Tema | Información |
|---|--- |
| Condiciones para aumentar el precio del pedido | Solo se puede aumentar el precio de un pedido cuando cumple los siguientes criterios:<ul><li>El pedido se hizo con tarjeta de crédito, [pagarés](/es/docs/tutorials/configurar-pagos-con-pagare) o [Customer Credit](/es/docs/tutorials/customer-credit-vision-general).</li><li>El [adquirente](/es/docs/tutorials/agentes-financieros-en-el-flujo-de-pago#adquirente) del pedido permite transacciones sin el código CVV.</li><li>El adquirente del pedido permite dos transacciones de cobro en el mismo pedido.</li></ul>Si el [conector](/es/docs/tutorials/que-es-el-conector) no permite cambios a valores mayores, se hará una transacción nueva con el valor excedente, y la transacción no quedará vinculada al pedido original. |
| Modificaciones en pedido liquidado | En el [flujo de la transacción](/es/docs/tracks/flujo-de-una-transaccion), el pedido puede cambiar de status `settled` (liquidado), siempre que cumpla las siguientes condiciones:<ul><li>El pedido se realizó con tarjeta de crédito.</li><li>La liquidación del pago tiene lugar antes de que el pedido sea [facturado](/es/docs/tutorials/como-facturar-manualmente-un-pedido).</li><li>El conector de pago está configurado para permitir reembolsos parciales. Actualmente, [Adyen](/es/tutorial/configuring-payment-with-adyenv3--7xAz67E2Eg63LWCQNjVdwv) es el único conector de pago que admite esa operación.</li></ul>Los pedidos en que la transacción se encuentra con el status `finished` (finalizado) no pueden modificarse. |
| Transacción compartida entre sellers y marketplace | Es posible realizar modificaciones en pedidos que involucren a más de un seller y cuyos pagos tengan lugar en el entorno del marketplace, es decir, escenarios con [split de pagos](/es/docs/tutorials/split-de-pagos). |
| Descuentos | No es posible modificar el pedido aplicando descuentos superiores o iguales al valor total del pedido original. |
| Factura | Con respecto a la [factura](https://help.vtex.com/es/docs/tracks/facturar-un-pedido), la modificación de pedidos se comporta de la siguiente manera:<ul><li>Los pedidos [facturados](https://help.vtex.com/es/docs/tutorials/como-facturar-manualmente-un-pedido) por completo no pueden modificarse.</li><li>Pueden modificarse pedidos aún no facturados o [parcialmente facturados](https://help.vtex.com/es/docs/tracks/facturas-parciales).</li><li>Es posible modificar ítems que aún no se han facturado. Por ejemplo, en un pedido con los ítems A y B en el que se facturó 1 unidad del ítem A, puedes modificar las demás unidades del ítem A y todas las unidades del ítem B.</li><li>El valor de las facturas parciales del pedido modificado debe ser igual o superior al valor de una factura ya emitida.</li><li>Si el valor total del pedido modificado es inferior al valor de una factura ya emitida, no podrá modificarse.</li></ul>En general es la facturación del pedido la que inicia la liquidación del pago. Este comportamiento es diferente para las tiendas que configuraron la [liquidación automática](https://help.vtex.com/es/docs/tutorials/configurar-tiempo-maximo-para-la-liquidacion-automatica). |

