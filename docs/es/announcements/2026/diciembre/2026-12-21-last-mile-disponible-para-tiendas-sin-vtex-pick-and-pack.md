---
title: 'Last Mile disponible para tiendas sin VTEX Pick and Pack'
createdAt: 2026-12-21T00:00:00.000Z
updatedAt: 2026-12-21T00:00:00.000Z
contentType: updates
productTeam: Pick and Pack
slugEN: 2026-12-21-last-mile-available-for-stores-without-vtex-pick-and-pack
locale: es
announcementSynopsisES: 'Las tiendas que no usan VTEX Pick and Pack ahora pueden crear entregas y retiros de pedidos del OMS con las transportadoras de Last Mile mediante la nueva Pick and Pack Headless Shipment API.'
tags:
  - Nueva funcionalidad
  - Pick and Pack
---

[Last Mile](/es/docs/tutorials/vtex-pick-and-pack-last-mile), el módulo de VTEX Pick and Pack que envía pedidos a las transportadoras y realiza el seguimiento de las entregas hasta el cliente, ahora está disponible para tiendas que no tienen Pick and Pack instalado. La integración se realiza mediante la nueva [Pick and Pack Headless Shipment API](https://developers.vtex.com/docs/api-reference/pick-and-pack-headless-shipment-api), que te permite conectar Last Mile a tu propio proceso de fulfillment.

## ¿Qué cambió?

Antes, solo las tiendas con Pick and Pack instalado podían usar Last Mile. Ahora, las tiendas que realizan la preparación y el empacado en un sistema propio, como un ERP o un WMS, pueden integrarlo con Last Mile y enviar pedidos con las transportadoras configuradas en la tienda. Tu sistema decide cuándo el pedido está listo, y Last Mile arma el envío con los datos del pedido en el OMS y la configuración de la tienda.

Con la nueva API puedes:

- Crear **entregas** con la transportadora que elijas, o **retiros** en la tienda para pedidos con el canal de entrega `PICKUP_IN_STORE`.
- Cotizar transportadoras del tipo broker, que transfieren el pedido a una de sus subtransportadoras, antes de crear la entrega.
- Sobrescribir datos del pedido en el envío, como la dirección de entrega, los datos de contacto del cliente y los paquetes.
- Crear envíos para [cuentas franquicia](/es/docs/tutorials/que-es-una-cuenta-franquicia) con una única clave de API de la cuenta principal.
- Hacer seguimiento de los envíos en el Admin VTEX, en la página de Last Mile, o por API.

>ℹ️ La Pick and Pack Headless Shipment API funciona solo en tiendas que no tienen Pick and Pack instalado. Las tiendas que usan Pick and Pack siguen usando el Last Mile incluido en el módulo y la [Pick and Pack API](https://developers.vtex.com/docs/api-reference/pick-and-pack-api) para integraciones.

## ¿Por qué realizamos este cambio?

Muchas tiendas ya tienen un proceso propio de preparación y empacado, y solo necesitan enviar los pedidos con transportadoras integradas. Con este cambio, estas tiendas pueden usar Last Mile para crear envíos y hacer su seguimiento sin necesidad de adoptar Pick and Pack.

## ¿Qué se debe hacer?

Para usar Last Mile sin Pick and Pack, sigue estos pasos:

1. IIntegra al menos una transportadora a Last Mile y actívala. Aprende cómo hacerlo en [Integraciones](/es/docs/tutorials/vtex-pick-and-pack-last-mile#integraciones).
2. Verifica que la configuración de Last Mile esté completa, incluidos los datos de la tienda utilizados como remitente de los envíos.
3. Implementa la integración siguiendo los pasos de la guía [Implementing Last Mile without VTEX Pick and Pack](https://developers.vtex.com/docs/guides/implementing-last-mile-without-vtex-pick-and-pack).

>⚠️ Nunca expongas la clave de API en navegadores, aplicaciones móviles o repositorios de código públicos. Envía las solicitudes a la API solo desde el backend.
