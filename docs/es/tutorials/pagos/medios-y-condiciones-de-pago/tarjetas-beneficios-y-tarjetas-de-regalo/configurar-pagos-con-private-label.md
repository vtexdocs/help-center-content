---
title: 'Configurar pagos con tarjetas de tienda de marca privada'
createdAt: 2018-06-28T21:20:09.875Z
updatedAt: 2023-03-26T21:19:26.897Z
contentType: tutorial
productTeam: Financial
slugEN: setting-up-private-label-payments
locale: es
hidden: false
---

En VTEX tu tienda puede recibir pagos con **tarjeta de tienda de marca privada**, también conocida como private label o red propia. Antes de comenzar [registra un proveedor de pago](https://help.vtex.com/es/docs/tutorials/afiliaciones-de-gateway) capaz de procesar este medio de pago. Para saber si un proveedor procesa tarjetas de tienda de marca privada, consulta su tutorial de configuración en la [lista de proveedores de pago por país](https://help.vtex.com/es/docs/tutorials/lista-de-proveedores-de-pago-por-pais).

Con el proveedor registrado la configuración tiene dos etapas:

- [Configurar la tarjeta de tienda de marca privada](#configurar-tarjeta-de-tienda-de-marca-privada): crear el pago personalizado con los datos de la tarjeta.
- [Configurar condición de pago](#configurar-condicion-de-pago): activar la tarjeta como opción de pago y elegir el proveedor que la va a procesar.

## Configurar tarjeta de tienda de marca privada

En este paso creas el pago personalizado **tarjeta de tienda de marca privada**. Cada categoría de [pago personalizado](https://help.vtex.com/es/docs/tutorials/como-configurar-pagamento-personalizado) admite hasta 20 configuraciones, y cada una se completa en un formulario propio.

1. En el Admin VTEX accede a **Configuración de la tienda > Pago > Configuración**, o escribe **Configuración** en la barra de búsqueda en la parte superior de la página.
2. En la pantalla principal accede a la pestaña **Pagos personalizados**.
3. En el área reservada para las **tarjetas de tienda (marca privada)** haz clic en una de las cajas de configuración.
4. En **Nombre** llena el nombre de la tarjeta, como "Tarjeta Mi Tienda".
5. En **Descripción** escribe el texto que dará más detalles sobre la condición de pago.
6. En **Rangos de BIN** ingresa los rangos de BIN usados para validar la tarjeta, separando el valor mínimo y el máximo de cada rango con un guion, como por ejemplo `100000-999999`. Para agregar más rangos sepáralos con comas, sin espacios.

   > ⚠️ Cuando el cliente ingresa una tarjeta con un BIN fuera de los rangos informados en este campo, el checkout muestra el mensaje "Revisa el número de tu tarjeta. No pudimos confirmar si el número ingresado es correcto". Si el número es correcto el cliente puede hacer clic en `Sí, el número es correcto` para continuar con la finalización del pedido.

7. En **Código de pago del adquirente (Opcional)** indica el código que el adquirente que contrataste recibirá y procesará.
8. En **Utilizar nombre del titular de la tarjeta** elige **Sí** si el cliente no necesita llenar el nombre del titular de la tarjeta al momento de la compra.
9. En **Cantidad de dígitos del CVV** elige cuántos dígitos del CVV debe llenar el cliente al momento de la compra. También puedes elegir no solicitar esta información.
10. En **¿Utilizar la fecha de vencimiento de la tarjeta?** define si el cliente debe completar la fecha de vencimiento de la tarjeta en el momento de la compra (el formato es MM/AA).
11. En **¿Utilizar la dirección de facturación?** define si el cliente debe completar una dirección de facturación en el momento de la compra.
12. En **Máscara de la tarjeta** usa el número 9 y espacios para representar los 16 dígitos de la tarjeta al momento de la compra, como por ejemplo `9999 9999 9999 9999`.
13. En **Fecha de vencimiento del pago**, informa el plazo máximo (número de días) en que se puede realizar el pago. Pasado este tiempo, si no se realiza el pago el pedido se cancelará.
14. En **Autorización automática** define si deseas autorizar los pagos de forma automática. Esta opción solo se aplica cuando el integrador es Default.
15. En **Activar split de pago** indica si deseas usar el [split de pago](https://help.vtex.com/es/docs/tutorials/split-de-pagos). Si el proveedor admite esta función y la activas, los cobros de la tarjeta de tienda de marca privada se dividirán entre los sellers y el marketplace cuando la venta involucre tiendas del marketplace.
16. Haz clic en `Guardar`.

## Configurar condición de pago

Después de hacer clic en `Guardar` el Admin abre la página de configuración de las condiciones de pago.

1. Activa la condición en el campo **Status**.
2. En **Procesar con proveedor** elige el proveedor que va a procesar los pagos con la tarjeta de tienda de marca privada (uno de los proveedores que registraste antes de comenzar).
3. Si deseas utilizar un sistema antifraude, selecciona la opción **Utilizar antifraude**.
4. Si deseas, también puedes agregar [condiciones especiales de pago](https://help.vtex.com/es/docs/tutorials/condiciones-especiales).
5. Haz clic en `Guardar`.

Después de seguir los pasos indicados la **tarjeta de tienda de marca privada** se mostrará en el checkout de tu tienda como una opción de pago. Para confirmar realiza una compra de prueba con una tarjeta cuyo BIN esté dentro de los rangos que informaste en la primera etapa. Si la tarjeta de tienda no se muestra entre las opciones de pago verifica que la condición de pago esté activa en `Status`. Cuando el BIN de la tarjeta está fuera de estos rangos, el checkout muestra una notificación al cliente, pero no bloquea la tarjeta.
