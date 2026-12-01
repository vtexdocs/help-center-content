---
title: 'Configurar pago con Belpay'
createdAt: 2026-12-01T00:00:00.000Z
updatedAt: 2026-12-01T00:00:00.000Z
contentType: tutorial
productTeam: Financial
slugEN: setting-up-payments-with-belpay
locale: es
hidden: false
---

En VTEX es posible la integración con el proveedor de pagos Belpay. Con este proveedor, su tienda puede realizar ventas a través de Boleto Bancário (BankInvoice).

Para configurar Belpay, siga los pasos a continuación:

1. En el Admin VTEX, accede a **Configuración de la tienda > Pago > Proveedores**, o escribe **Proveedores** en la barra de búsqueda en la parte superior de la página.
2. En la pantalla de proveedores, haga clic en el botón `Nuevo proveedor`.
3. Escriba el nombre **Belpay** en la barra de búsqueda y haga clic en el nombre del proveedor.
4. En **Autorización del proveedor**, rellene los campos **Clave de aplicación** y **Token de aplicación** con los datos proporcionados por su cuenta Belpay.
5. Si desea modificar el nombre de identificación que se mostrará para el proveedor Belpay en la pantalla VTEX Admin, ingrese la información en el campo **Nombre** en **Información general**.
6. En **Control de pago**, seleccione si desea activar el proveedor en un entorno de prueba haciendo clic en **Activar modo de prueba**.
7. Haga clic en `Guardar`.

## Configurar condición de pago

1. En el Admin VTEX, acceda a **Configuración de la tienda > Pago > Configuración**, o escriba **Configuración** en la barra de búsqueda en la parte superior de la página.
2. En la pestaña **Condiciones de pago**, haga clic en el botón `+`.
3. En **Boleto**, seleccione la opción **Boleto Bancário**.
4. Active la condición en el campo **Status**.
5. En **Procesar con proveedor**, seleccione el proveedor Belpay configurado anteriormente.
6. Si desea, puede [configurar condiciones especiales de pago](/es/docs/tutorials/condiciones-especiales).
7. Haga clic en `Guardar`.

Después de seguir los pasos indicados, Belpay puede tardar hasta 10 minutos en aparecer en el checkout de tu tienda como una opción de pago.
