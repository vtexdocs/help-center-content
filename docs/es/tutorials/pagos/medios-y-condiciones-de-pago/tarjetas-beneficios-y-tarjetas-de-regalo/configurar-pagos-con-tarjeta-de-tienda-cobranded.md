---
title: 'Configurar pagos con tarjetas de tienda de marca compartida'
createdAt: 2018-06-25T15:48:13.031Z
updatedAt: 2023-09-22T21:25:38.666Z
contentType: tutorial
productTeam: Financial
slugEN: setting-up-payments-with-store-card-cobranded
locale: es
hidden: false
---

En VTEX tu tienda puede recibir pagos mediante una **tarjeta de tienda de marca compartida (co-branded)**, que es una tarjeta de tienda vinculada a una red de tarjeta, como Visa o Mastercard. Antes de comenzar, [registra un proveedor de pago](https://help.vtex.com/es/docs/tutorials/afiliaciones-de-gateway) capaz de procesar este medio de pago. Para saber si un proveedor procesa tarjetas de tienda de marca compartida consulta su tutorial de configuración en la [Lista de proveedores de pago por país](https://help.vtex.com/es/docs/tutorials/lista-de-proveedores-de-pago-por-pais).

Con el proveedor registrado la configuración tiene dos etapas:

- [Configurar tarjeta de tienda de marca compartida](#configurar-tarjeta-de-tienda-de-marca-compartida) crear el pago personalizado con los datos de la tarjeta.
- [Configurar condición de pago](#configurar-condicion-de-pago): activar la tarjeta como opción de pago y elegir el proveedor que la va a procesar.

## Configurar tarjeta de tienda de marca compartida

En esta etapa creas el pago personalizado **tarjeta de tienda de marca compartida**. Cada categoría de [pago personalizado](https://help.vtex.com/es/docs/tutorials/como-configurar-pagamento-personalizado) admite hasta 20 configuraciones, y cada una se completa en un formulario propio.

1. En el Admin VTEX accede a **Configuración de la tienda > Pago > Configuración**, o escribe **Configuración** en la barra de búsqueda en la parte superior de la página.
2. En la pantalla principal accede a la pestaña **Pagos personalizados**.
3. En el área reservada para las **tarjetas de tienda (co-branded)** haz clic en una de las tarjetas de configuración.
4. En **Nombre** escribe el nombre de la tarjeta.
5. En **Descripción** escribe el texto que dará más detalles sobre la condición de pago.
6. En **Red de la tarjeta** elige la red a la que está vinculada la tarjeta de tu tienda. Las redes disponibles son: American Express, Cabal, Diners, Elo, Mastercard y Visa.
7. En **Rangos de BIN (opcional)**, puedes ingresar un rango de BIN (ingresando el primer y último código de la secuencia, separados por un guion) o varios (separando cada rango por una coma y sin espacios).

   > ⚠️ Cuando el cliente ingresa una tarjeta con un BIN fuera de los rangos informados en este campo, el checkout muestra el mensaje "Revisa el número de tu tarjeta. No pudimos confirmar si el número de la tarjeta es correcto". Si el número es correcto el cliente puede hacer clic en `Sí, el número es correcto` para continuar con la finalización del pedido.

8. En el campo **Código de pago del adquirente (opcional)** indica el código que se enviará y procesará por el adquirente que contrataste.
9. En **Activar split de pago**, si eliges usar esta opción, cuando la venta se produzca en tiendas del marketplace los valores se dividirán entre los sellers y el marketplace.
10. Haz clic en `Guardar`.

## Configurar condición de pago

Después de hacer clic en `Guardar` el Admin abre la página de configuración de la condición de pago.

1. Activa la condición en el campo **Status**.
2. En **Procesar con proveedor** elige el proveedor que va a procesar los pagos con la tarjeta de tienda (uno de los proveedores que registraste antes de comenzar).
3. Si deseas utilizar un sistema antifraude, selecciona la opción **Utilizar antifraude**.
4. Si deseas, también puedes agregar [condiciones especiales de pago](https://help.vtex.com/es/docs/tutorials/condiciones-especiales).
5. Haz clic en `Guardar`.

Después de seguir los pasos indicados la **tarjeta de tienda de marca compartida** se mostrará en el checkout de tu tienda como una opción de pago. Para confirmar haz una compra de prueba con una tarjeta de la red elegida en la primera etapa y, si ingresaste rangos de BIN, usa un BIN que esté en uno de esos rangos. Si la tarjeta de tienda no se muestra entre las opciones de pago verifica que la condición de pago esté activa en `Status`.
