---
title: 'Configurar tarjeta de regalo'
createdAt: 2017-04-27T21:57:54.816Z
updatedAt: 2026-11-19T00:00:00.000Z
contentType: tutorial
productTeam: Financial
slugEN: gift-card
locale: es
hidden: false
---

Una tarjeta de regalo o gift card es uno de los recursos del módulo Pago y puede funcionar de dos maneras:

- Medio de pago para compras.
- Programa de fidelidad que el retailer puede conectar con el sistema VTEX.

Este artículo trata sobre su uso como medio de pago. Para utilizar la tarjeta de regalo como programa de fidelidad, consulta [Cómo integrar un proveedor externo de tarjeta de regalo a VTEX](https://help.vtex.com/es/docs/tutorials/como-configurar-pago-con-gift-card).

## Cómo configurar una tarjeta de regalo como medio de pago

Para que tus clientes puedan usar tarjetas de regalo en el checkout la tienda necesita tener un proveedor de tarjetas de regalo, como GiftCard HUB, y una condición de pago **Vale** configurados. Por este motivo, recomendamos completar esta configuración antes de crear las tarjetas de regalo:

1. En el Admin VTEX, accede a **Configuración de la tienda > Pago > Proveedores**, o ingresa **Proveedores** en la barra de búsqueda en la parte superior de la página.
2. En la pantalla de proveedores haz clic en el botón `Nuevo proveedor`.
3. Ingresa el nombre **GiftCard HUB** en la barra de búsqueda y haz clic sobre el nombre del proveedor.
4. En **Tipo de reembolso** y **Liquidación anticipada**, selecciona las opciones deseadas.
5. Haz clic en `Guardar`.
6. Accede a **Configuración de la tienda > Pago > Configuración**, o ingresa **Configuración** en la barra de búsqueda en la parte superior de la página.
7. En la pestaña **Condiciones de pago** haz clic en el botón `+`.
8. Haz clic en el conector **Vale**.
9. En la parte superior de la página crea un **nombre** para esta condición de pago.
10. Activa la condición en el campo **Status**.
11. En **Procesar con proveedor** selecciona el proveedor de tarjeta de regalo deseado.
12. (Opcional) Para usar un sistema antifraude selecciona la opción **Utilizar antifraude**.
13. (Opcional) [Configura condiciones especiales de pago](https://help.vtex.com/es/docs/tutorials/condiciones-especiales).
14. Haz clic en `Guardar`.

Después de crear una tarjeta de regalo puedes confirmar que la condición de pago funciona haciendo un pedido de prueba en la tienda e ingresando el código de la tarjeta de regalo en el checkout.

## Cómo crear una tarjeta de regalo desde el Admin VTEX

Cada tarjeta de regalo tiene un valor nominal que el cliente puede usar al momento de la compra para descontar parte del valor de un pedido. Además del Admin, puedes crear tarjetas de regalo nativas de VTEX vía API, según se describe en la guía [Managing VTEX gift cards](https://developers.vtex.com/docs/guides/managing-vtex-gift-cards). En ese caso, la tarjeta de regalo se crea sin saldo, que puede agregarse después mediante una transacción de crédito en la API o desde el Admin.

Para crear una nueva tarjeta de regalo desde el Admin VTEX sigue las instrucciones a continuación:

1. En el Admin VTEX, accede a **Promociones > Tarjetas de regalo**, o ingresa **Tarjetas de regalo** en la barra de búsqueda en la parte superior de la página.
2. Haz clic en el botón azul **Nueva tarjeta de regalo**.
3. Completa los campos de la tarjeta de regalo. Sin los campos obligatorios, la tarjeta de regalo no se guarda.
   - **Tarjeta de regalo**: el sistema VTEX llena este campo automáticamente con el código ID de la nueva tarjeta. Es el código que el cliente ingresará en el checkout para aplicar la tarjeta de regalo al carrito y reducir el valor de pago del pedido.
   - **Valor**: valor nominal que se concederá para el uso de la tarjeta de regalo.
   - **Código de moneda**: moneda en la que se creará la tarjeta de regalo. Las opciones disponibles para selección se presentan de acuerdo con las políticas comerciales de cada tienda.
   - **Fecha de vencimiento** (obligatorio): es la fecha de vigencia de uso de la tarjeta de regalo.
   - **Doc. de identificación**: dato que identifica al cliente al que se destina la tarjeta de regalo.
   - **Colección**: no disponible en este momento. Este campo debería limitar la tarjeta de regalo a los productos de una colección, pero la restricción no se aplica en el checkout, según se describe en el problema conocido [Collection functionality doesn't work on Giftcard](https://help.vtex.com/es/known-issues/collection-functionality-doesnt-work-on-giftcard).
4. (Opcional) Marca las opciones de configuración deseadas:
   - **Restringido**: solo el cliente que ingrese el documento de identificación en el campo **Documento de identificación** podrá usar esta tarjeta de regalo.
   - **Recargable**: mientras esta tarjeta de regalo esté disponible su saldo puede ser modificado.
   - **Reutilizable**: permite realizar nuevas compras con esta tarjeta de regalo hasta que su valor sea utilizado por completo.
5. Haz clic en `Guardar`.

## Cómo crear en masa tarjetas de regalo desde el Admin VTEX

Para crear más de una tarjeta de regalo al mismo tiempo (en masa) sigue las instrucciones a continuación:

1. En el Admin VTEX, accede a **Promociones > Tarjetas de regalo**, o ingresa **Tarjetas de regalo** en la barra de búsqueda en la parte superior de la página.
2. Haz clic en `Nuevas tarjetas de regalo en masa`.
3. Completa los campos del lote. Sin los campos obligatorios, las tarjetas de regalo no se guardan.
   - **Cantidad de tarjetas de regalo** (obligatorio): este es el número de tarjetas de regalo que deseas crear en masa. Se puede crear un máximo de 500 por lote.
   - **Valor**: valor nominal que se concederá a todas las tarjetas de regalo creadas en masa.
   - **Código de moneda**: moneda en la que se crearán las tarjetas de regalo. Las opciones disponibles para la selección se presentan de acuerdo con las políticas comerciales de cada tienda.
   - **Fecha de vencimiento**: es la fecha de vigencia de uso de todas las tarjetas de regalo creadas.
   - **Colección**: no disponible en este momento, por el mismo problema conocido descrito en el campo **Colección** en [Cómo crear la tarjeta de regalo desde el Admin](#como-crear-la-tarjeta-de-regalo-desde-el-admin).
4. (Opcional) Selecciona las opciones de configuración que desees:
   - **Recargable**: mientras estas tarjetas de regalo estén disponibles su saldo puede modificado.
   - **Reutilizable**: permite realizar nuevas compras con esta tarjeta de regalo hasta que su valor sea utilizado por completo.
5. Haz clic en `Guardar`. Una nueva pantalla confirma el número de tarjetas de regalo generadas y muestra los códigos de identificación correspondientes.
6. Haz clic en `Atrás`.

> ℹ️ La creación de tarjetas de regalo no tiene límite; sin embargo, solo se pueden exportar 8000 a la vez.

## Cómo gestionar tarjetas de regalo

Después de crear la tarjeta de regalo puedes gestionarla desde el Admin VTEX de las siguientes formas:

- Agregar o remover valor, siempre que la tarjeta de regalo sea **Recargable**
- Ver el estado de cuenta
- Ver en qué compra se utilizó la tarjeta de regalo.
- Cancelar una tarjeta de regalo

También puedes consultar los datos de la tarjeta de regalo, agregar o remover saldo y cancelar transacciones mediante API, como se describe en la guía [Managing VTEX gift cards](https://developers.vtex.com/docs/guides/managing-vtex-gift-cards).
