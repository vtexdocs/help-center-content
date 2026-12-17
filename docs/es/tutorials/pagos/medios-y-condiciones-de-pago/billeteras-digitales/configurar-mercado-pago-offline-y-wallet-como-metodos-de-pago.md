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

Mercado Pago ofrece dos medios de pago exclusivos que puedes configurar en VTEX:

- **Mercado Pago Offline**: permite el uso de [pagos offline disponibles en América Latina (LATAM)](/es/docs/tutorials/lista-de-proveedores-de-pago-por-pais).
- **Mercado Pago Wallet**: cartera digital que permite al cliente pagar con los créditos de su cuenta de Mercado Pago.

Cada uno de ellos se configura como una condición de pago, con los campos comunes descritos en [Configurar condiciones de pago](/es/docs/tutorials/condiciones-de-pago).

## Antes de comenzar

- Abre un ticket al [Soporte VTEX](https://supporticket.vtex.com/support) y solicita la instalación de la aplicación **Mercado Pago Payment App** en tu tienda. Sin esta aplicación, el cliente no verá la ventana emergente de Mercado Pago para completar la compra al final de la transacción.
- Registra el proveedor [MercadoPagoV2](/es/docs/tutorials/configurar-el-subadquirente-mercadopagov2), que procesa ambos medios de pago. Si tu tienda aún utiliza MercadoPagoV1, migra a MercadoPagoV2, que reemplaza este conector legado, como se describe en el anuncio [Descontinuación de conectores de pago legados](/es/announcements/2024-03-15-descontinuacion-de-conectores-de-pago-legados).

## Configurar Mercado Pago Offline

Para configurar Mercado Pago Offline, sigue estos pasos:

1. En el Admin VTEX, accede a **Configuración de la tienda** > **Pago** > **Configuración**, o ingresa **Configuración** en la barra de búsqueda en la parte superior de la página.
2. En la pestaña **Condiciones de pago**, haz clic en `+`.
3. Busca y haz clic en **MercadoPagoOff**.
4. En la parte superior de la página, ingresa un nombre de tu preferencia en el campo **Nombre de la condición** para identificarla.
5. Haz clic en **Status** para activar la condición.
6. Si deseas utilizar un sistema antifraude, selecciona la opción **Utilizar antifraude**.
7. Si lo deseas, también puedes [configurar condiciones especiales de pago](/es/docs/tutorials/condiciones-especiales).
8. Haz clic en **Guardar**.

> ℹ️ No es necesario completar el campo **Procesar con proveedor**, ya que MercadoPagoV2 ya está configurado como proveedor predeterminado de MercadoPagoOff.

## Configurar Mercado Pago Wallet

Para configurar Mercado Pago Wallet, sigue estos pasos:

1. En el Admin VTEX, accede a **Configuración de la tienda** > **Pago** > **Configuración**, o ingresa **Configuración** en la barra de búsqueda en la parte superior de la página.
2. En la pestaña **Condiciones de pago**, haz clic en `+`.
3. Busca y haz clic en **MercadoPagoWallet**.
4. En la parte superior de la página, ingresa un nombre de tu preferencia en el campo **Nombre de la condición** para identificarla.
5. Haz clic en **Status** para activar la condición.
6. En **Procesar con proveedor**, selecciona **MercadoPagoV2**.
7. Si deseas utilizar un sistema antifraude, selecciona la opción **Utilizar antifraude**.
8. Si lo deseas, también puedes [configurar condiciones especiales de pago](/es/docs/tutorials/condiciones-especiales).
9. Haz clic en **Guardar**.

Después de guardar, Mercado Pago Offline o Mercado Pago Wallet puede tardar hasta 10 minutos en aparecer como opción de pago en el checkout de tu tienda.
