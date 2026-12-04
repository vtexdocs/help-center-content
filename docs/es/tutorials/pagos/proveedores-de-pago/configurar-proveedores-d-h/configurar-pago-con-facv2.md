---
title: 'Configurar pago con FACv2'
createdAt: 2026-12-01T00:00:00.000Z
updatedAt: 2026-12-01T00:00:00.000Z
contentType: tutorial
productTeam: Financial
slugEN: setting-up-payments-with-facv2
locale: es
hidden: false
---

En VTEX es posible la integración con el proveedor de pagos FACv2. Con este proveedor, su tienda puede realizar ventas a través de diversos métodos de pago, como Maestro, Points FAC, Promissories, 3DSFAC, Mastercard, Mastercard Debit, Visa Electron, Visa, American Express y Cobranded.

Para configurar FACv2, siga los pasos a continuación:

1. En el Admin VTEX, accede a **Configuración de la tienda > Pago > Proveedores**, o escribe **Proveedores** en la barra de búsqueda en la parte superior de la página.
2. En la pantalla de proveedores, haga clic en el botón `Nuevo proveedor`.
3. Escriba el nombre **FACv2** en la barra de búsqueda y haga clic en el nombre del proveedor.
4. En **Autorización del proveedor**, rellene los campos **Clave de aplicación** y **Token de aplicación** con los datos proporcionados por su cuenta FACv2.
5. Si desea modificar el nombre de identificación que se mostrará para el proveedor FACv2 en la pantalla VTEX Admin, ingrese la información en el campo **Nombre** en **Información general**.
6. En **Control de pago**, seleccione si desea activar el proveedor en un entorno de prueba haciendo clic en **Activar modo de prueba**.
7. En **Campos del Proveedor**, rellene los campos **Delay to auto settle**, **18 Installments Data**, **6 Installments Data**, **24 Installments Data**, **12 Installments Data**, **36 Installments Data**, **3 Installments Data**, **Active 3DSecure**, **9 Installments Data**, **48 Installments Data**, **3 Installments PowertranzID**, **6 Installments PowertranzID**, **9 Installments PowertranzID**, **12 Installments PowertranzID**, **18 Installments PowertranzID**, **24 Installments PowertranzID**, **36 Installments PowertranzID**, **48 Installments PowertranzID**, **12 Installments Token**, **3 Installments Token**, **6 Installments Token**, **9 Installments Token**, **18 Installments Token**, **24 Installments Token**, **36 Installments Token**, **48 Installments Token** y **Validate PowerTranzID** según las instrucciones del proveedor.
8. Haga clic en `Guardar`.

Para configurar los métodos de pago a procesar por FACv2, acceda al [Configurar Condiciones de Pago](/es/docs/tutorials/condiciones-de-pago).

Para establecer condiciones especiales en los métodos de pago, acceda al [Configurar condiciones especiales de Pago](/es/docs/tutorials/condiciones-especiales).

Después de seguir los pasos indicados, FACv2 puede tardar hasta 10 minutos en aparecer en el checkout de tu tienda como una opción de pago.
