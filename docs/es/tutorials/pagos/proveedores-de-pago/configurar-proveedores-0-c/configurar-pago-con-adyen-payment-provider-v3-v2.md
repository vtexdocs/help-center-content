---
title: 'Configurar pago con adyen-payment-provider-v3-v2'
createdAt: 2026-12-01T00:00:00.000Z
updatedAt: 2026-12-01T00:00:00.000Z
contentType: tutorial
productTeam: Financial
slugEN: setting-up-payments-with-adyen-payment-provider-v3-v2
locale: es
hidden: false
---

En VTEX es posible la integración con el proveedor de pagos AdyenV3-v2. Con este proveedor, su tienda puede realizar ventas a través de diversos métodos de pago, como Google Pay, ApplePay, Samsung Pay, Klarna, Klarna Pay Later, Klarna Pay Now, Ideal, Ideal V3, MultiBanco, BankInvoice, Visa, American Express, Diners, Elo, Hipercard, Mastercard, Visa Electron, Maestro, Mastercard Debit, VirtualDebitElo, JCB, Discover, Pix, Privatelabels, Venda Direta Debito, Venda Direta Credito, Blik, Online Banking Poland, Bancontact, Bancontact Mobile, Cartes Bancaires (CB), PayPal, AdyenPayPal, AdyenAffirm y Pix POS.

Para configurar AdyenV3-v2, siga los pasos a continuación:

1. En el Admin VTEX, accede a **Configuración de la tienda > Pago > Proveedores**, o escribe **Proveedores** en la barra de búsqueda en la parte superior de la página.
2. En la pantalla de proveedores, haga clic en el botón `Nuevo proveedor`.
3. Escriba el nombre **adyen-payment-provider-v3-v2** en la barra de búsqueda y haga clic en el nombre del proveedor.
4. En **Autorización del proveedor**, rellene los campos **Clave de aplicación** y **Token de aplicación** con los datos proporcionados por su cuenta AdyenV3-v2.
5. Si desea modificar el nombre de identificación que se mostrará para el proveedor AdyenV3-v2 en la pantalla VTEX Admin, ingrese la información en el campo **Nombre** en **Información general**.
6. En **Control de pago**, seleccione si desea activar el proveedor en un entorno de prueba haciendo clic en **Activar modo de prueba**.
7. En **Campos del Proveedor**, rellene los campos **Live URL prefix**, **Company account**, **Live POS URL**, **Client key**, **Auto Capture Settings**, **POS Auto Capture Settings**, **Boleto Expiration Days**, **QR code expiration time to PIX (in minutes) - min 10 / max 60**, **3DS Authentication Type** y **Origin URL** según las instrucciones del proveedor.
8. Haga clic en `Guardar`.

Para configurar los métodos de pago a procesar por AdyenV3-v2, acceda al [Configurar Condiciones de Pago](/es/docs/tutorials/condiciones-de-pago).

Para establecer condiciones especiales en los métodos de pago, acceda al [Configurar condiciones especiales de Pago](/es/docs/tutorials/condiciones-especiales).

Después de seguir los pasos indicados, AdyenV3-v2 puede tardar hasta 10 minutos en aparecer en el checkout de tu tienda como una opción de pago.
