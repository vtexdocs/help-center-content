---
title: 'Configurar pago con el conector NuPay'
createdAt: 2026-12-14T00:00:00.000Z
updatedAt: 2026-12-14T00:00:00.000Z
contentType: tutorial
productTeam: Financial
slugEN: setting-up-payments-with-nupay-connector
locale: es
hidden: false
---

En VTEX es posible la integración con el conector NuPay, la nueva versión del conector de pagos de Nubank. Con este proveedor, su tienda puede ofrecer el medio de pago Nubank en el checkout.

> ⚠️ Si su tienda utiliza el conector [Nubank (NuPay)](/es/docs/tutorials/configurar-pago-con-nupay), desactívelo antes de configurar el conector NuPay.

Antes de comenzar, acceda al Panel del Cliente de NuPay for Business y copie las credenciales disponibles en la sección **Credenciales**.

Para configurar NuPay, siga los pasos a continuación:

1. En el Admin VTEX, accede a **Configuración de la tienda > Pago > Proveedores**, o escribe **Proveedores** en la barra de búsqueda en la parte superior de la página.
2. En la pantalla de proveedores, haga clic en el botón `Nuevo proveedor`.
3. Escriba el nombre **NuPay** en la barra de búsqueda y haga clic en el nombre del proveedor.
4. Si se le solicita instalar la app **NuPay Payment Connector**, haga clic en `Instalar app` y siga las instrucciones de instalación.
5. En **Autorización del proveedor**, no es necesario rellenar los campos **Clave de aplicación** y **Token de aplicación**.
6. En **Información general**, mantenga el nombre **NuPay** en el campo **Nombre**.
7. En **Control de pago**, desmarque la opción **Activar modo de prueba** y marque la opción **Requires document**.
8. En **Campos del proveedor**, rellene los campos a continuación:
    - **NuAppKey** y **NuAppToken**: credenciales disponibles en la sección **Credenciales** del Panel del Cliente de NuPay for Business.
    - **enablePaymentConditions**: seleccione **Habilitado**.
    - **enableV2Flow**: seleccione **Deshabilitado**.
    - **Acquirer** (opcional): rellene solo si NuPay lo indica.
    - **marketingTagDebit**, **marketingTagCredit** y **marketingTagAdditionalLimit** (opcionales): campos relacionados con las opciones de pago de NuPay con débito (saldo de la cuenta), crédito y crédito con límite adicional, respectivamente. Rellene solo si NuPay lo indica.
9. Haga clic en `Guardar`.

## Configurar la condición de pago

1. En el Admin VTEX, accede a **Configuración de la tienda > Pago > Configuración**, o escribe **Configuración** en la barra de búsqueda en la parte superior de la página.
2. En la pestaña **Condiciones de pago**, haga clic en el botón `+`.
3. Haga clic en **Nubank**.
4. Rellene el campo **Nombre de la regla** con un nombre de su preferencia para identificación, por ejemplo, **NuPay**.
5. Active la condición en el campo **Status**.
6. En **Procesar con proveedor**, seleccione **NuPay**.
7. Si lo desea, también puede [configurar condiciones especiales de pago](/es/docs/tutorials/condiciones-especiales).
8. Haga clic en `Guardar`.

Después de seguir los pasos indicados, NuPay puede tardar hasta 10 minutos en aparecer en el checkout de su tienda como una opción de pago.
