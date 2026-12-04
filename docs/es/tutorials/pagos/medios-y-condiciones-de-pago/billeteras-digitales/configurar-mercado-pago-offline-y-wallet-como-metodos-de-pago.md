---
title: 'Configurar pagos con Mercado Pago Offline y Mercado Pago Wallet'
id: 1oXH6VnfhGcVHdE7RD6cpd
status: PUBLISHED
createdAt: 2021-11-30T22:49:18.953Z
updatedAt: 2026-11-11T00:00:00.000Z
publishedAt: 2023-03-23T15:44:05.324Z
firstPublishedAt: 2021-11-30T23:24:03.450Z
contentType: tutorial
productTeam: Financial
author: 6DODK49lJPk3yvcoe6GB6g
slugEN: setting-up-mercado-pago-offline-and-wallet-as-payment-methods
legacySlug: configurar-mercado-pago-offline-y-wallet-como-metodos-de-pago
locale: es
subcategoryId: 3tDGibM2tqMyqIyukqmmMw
---

Mercado Pago cuenta con algunos medios de pago exclusivos, entre los que podemos destacar:
- **Mercado Pago Offline**: permite el uso de [pagos offline disponibles en América Latina](/es/docs/tutorials/lista-de-proveedores-de-pago-por-pais).
- **Mercado Pago Wallet**: cartera digital que te permite pagar con los créditos de tu cuenta de Mercado Pago.

Para utilizar las soluciones de Mercado Pago ponte en contacto con VTEX y solicita la instalación de la aplicación "Mercado Pago Payment APP". Si la aplicación no está instalada, tu cliente no verá la ventana emergente para completar la compra al final de la transacción.

También debes registrar el proveedor [MercadoPagoV2](/es/docs/tutorials/configurar-el-subadquirente-mercadopagov2), que procesa ambos medios de pago. Si tu tienda aún utiliza MercadoPagoV1, migra a MercadoPagoV2, que reemplaza este conector legado, como se describe en el anuncio [Descontinuación de conectores de pago legados](/es/announcements/2024-03-15-descontinuacion-de-conectores-de-pago-legados).

## Configurar Mercado Pago Offline

Para configurar Mercado Pago Offline sigue las instrucciones a continuación:
<ol>
  <li>Accede al **Admin** VTEX.</li><br>
  <li>Haz clic en **Pago**.</li><br>
  <li>Después, haz clic en **Configuración**.</li><br>
  <li>En la pestaña Condiciones de pago, haz clic en el botón **+**.</li><br>
  <li>Busca y haz clic en **MercadoPagoOff**.</li><br>
  <li>En la parte superior de la página ingresa en el campo **Nombre de la condición** un nombre de tu preferencia para identificarla.</li><br>
  <li>A continuación haz clic en el botón de alternancia **Status** para activarla.</li><br>
> ℹ️ No es necesario seleccionar el campo **Procesar con proveedor**, ya que el subadquirente MercadoPagoV2 ya está configurado como proveedor predeterminado para MercadoPagoOff.
<br>
  <li>Si deseas usar el antifraude activa la opción **Utilizar antifraude** y selecciona una de las opciones antifraude disponibles.</li><br>
  <li>Si lo deseas, también puedes [configurar condiciones especiales de pago](/es/docs/tutorials/condiciones-especiales).</li><br>
  <li>Haz clic en **Guardar**.</li>
</ol>
Después de completar la configuración, espera hasta 10 minutos para que la opción se muestre en el checkout.

## Configurar Mercado Pago Wallet

Para configurar Mercado Pago Wallet sigue las instrucciones a continuación:

1. En el Admin VTEX, accede a **Configuración de la tienda** > **Pago** > **Configuración**, o ingresa **Configuración** en la barra de búsqueda en la parte superior de la página.
2. En la pestaña Condiciones de pago haz clic en el **botón "+"**.
3. Busca y haz clic en **MercadoPagoWallet**.
4. En la parte superior de la página, ingresa un nombre en el campo **Nombre de la condición** para identificarla.
5. A continuación haz clic en el botón de alternancia **Status** para activarla.
6. En **Procesar con proveedor**, selecciona **MercadoPagoV2**.
7. Si optas por utilizar el antifraude, activa la opción **Utilizar antifraude** y selecciona una de las opciones disponibles.
8. Si lo deseas, también puedes [configurar condiciones especiales de pago](/es/docs/tutorials/condiciones-especiales).
9. Haz clic en **Guardar**.

Después de completar la configuración, espera hasta 10 minutos para que la opción se muestre en el checkout.
