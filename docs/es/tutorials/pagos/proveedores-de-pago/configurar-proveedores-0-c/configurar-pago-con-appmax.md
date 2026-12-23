---
title: 'Configurar pago con Appmax'
id: 6IIo8dyXKtdmXykBOhYmi0
status: PUBLISHED
createdAt: 2023-12-18T14:21:48.704Z
updatedAt: 2024-01-23T18:26:05.083Z
publishedAt: 2024-01-23T18:26:05.083Z
firstPublishedAt: 2023-12-18T14:32:23.030Z
contentType: tutorial
productTeam: Financial
author: 6DODK49lJPk3yvcoe6GB6g
slugEN: setting-up-payments-with-appmax
legacySlug: configurar-pago-con-appmax
locale: es
subcategoryId: 3tDGibM2tqMyqIyukqmmMw
---

En VTEX es posible la integración con el proveedor de pagos Appmax. Con este proveedor, tu tienda puede realizar ventas a través de tarjetas de crédito, boleto bancario y Pix (método de pago brasileño).

Para configurar Appmax, siga los pasos a continuación:

1. En el Admin VTEX, accede a __Configuración de la tienda > Pago > Proveedores__, o escribe __Proveedores__ en la barra de búsqueda en la parte superior de la página.
2. En la pantalla de proveedores, haga clic en el botón `Nuevo proveedor`.
3. Escriba el nombre __Appmax__ en la barra de búsqueda y haga clic en el nombre del proveedor.
4. En __Click to authorize VTEX to make payments__, haga clic en __Autorizar__. En este momento, será redirigido a la página de Appmax, donde deberá acceder a sua cuenta, y autorizar la conexión de VTEX en su cuenta de Appmax.
5. Después de autorizar, regresará automáticamente al Admin VTEX, y los campos __Application Key__, __Application Token__ y __Application Id__ fya estarán completados.
6. Si desea utilizar [split de pagos](/es/docs/tutorials/split-de-pagos) en su tienda, seleccione la opción __Activar split de cobros y enviar destinatarios de pago__ e indique el __Responsable de cargos de procesamiento de pagos__ y el __Responsable de contracargos__ (marketplace, sellers o marketplace y sellers).
7. Haga clic en `Guardar`.

Para configurar los métodos de pago a procesar por Appmax, acceda al [Configurar Condiciones de Pago](/es/tutorial/condiciones-de-pago--tutorials_455#).

Para establecer condiciones especiales en los métodos de pago, acceda al [Configurar condiciones especiales de Pago](/es/tutorial/condiciones-especiales--tutorials_456#).

Después de seguir los pasos indicados, Appmax puede tardar hasta 10 minutos en aparecer en el checkout de tu tienda como una opción de pago.
