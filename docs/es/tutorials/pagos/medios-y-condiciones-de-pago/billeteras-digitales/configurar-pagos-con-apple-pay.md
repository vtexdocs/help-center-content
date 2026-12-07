---
title: 'Configurar pagos con Apple Pay'
id: 5L3NWMgvdKswWQa6eIc008
status: PUBLISHED
createdAt: 2018-04-12T20:38:42.521Z
updatedAt: 2026-11-11T00:00:00.000Z
publishedAt: 2024-06-25T21:20:56.252Z
firstPublishedAt: 2018-05-23T19:26:11.000Z
contentType: tutorial
productTeam: Financial
author: 245tA425AIeioKAk2eaiwS
slugEN: setting-up-payments-with-apple-pay
legacySlug: configurar-pagos-con-apple-pay
locale: es
subcategoryId: 3tDGibM2tqMyqIyukqmmMw
---

Tus clientes pueden comprar con Apple Pay, la [cartera digital](https://help.vtex.com/es/docs/tutorials/que-es-una-cartera-digital) de Apple. Debes cumplir algunos requisitos:

- Tener cuenta en `developer.apple.com`.
- Tener contrato con un gateway que procese pagos con Apple Pay.

> ⚠️ Apple Pay funciona actualmente solo en los sistemas operativos macOS e iOS y en el navegador Safari. Para más información, consulta [Dispositivos compatibles con Apple Pay](https://support.apple.com/es-mx/102896).

Si cumples los requisitos sigue los pasos a continuación para ofrecer esta condición de pago en tu tienda:

## Configurar el proveedor de pago

Primero debes configurar un proveedor en el Admin de tu tienda que procese transacciones con Apple Pay, como [Adyen](https://developers.vtex.com/docs/apps/adyen.payment-provider-v3) o [Stripe](https://help.vtex.com/es/docs/tutorials/configurar-la-afiliacion-stripe).

Las opciones de proveedores disponibles para este medio de pago se muestran en el campo Procesar con proveedor, en el paso 5 de la sección [Configurar Apple Pay](#configurar-apple-pay).

> ⚠️ Antes de iniciar la configuración del proveedor es necesario [registrar el Merchant ID en Apple Pay](https://developer.apple.com/help/account/capabilities/configure-apple-pay#create-a-merchant-identifier).

## Configurar Apple Pay

1. En el Admin VTEX accede a **Configuración de la tienda** > **Pago** > **Configuración**, o ingresa **Configuración** en la barra de búsqueda en la parte superior de la página.
2. Haz clic en la pestaña **Condiciones de pago** y luego en el botón **+**.
3. Selecciona el medio de pago **Apple Pay**.
4. Haz clic en el botón de alternancia `Status` para activar esta condición de pago.
5. En el campo **Procesar con proveedor**, selecciona el proveedor que se va a utilizar para procesar los pagos.
6. Si hay un antifraude configurado en tu tienda, puedes activarlo marcando la casilla **Utilizar antifraude**.
7. Elige si deseas que los pagos se realicen al contado o en cuotas.
8. Si lo deseas, también puedes optar por una [condición especial de pago](https://help.vtex.com/es/docs/tutorials/condiciones-especiales).
9. Haz clic en `Guardar`.

Tras seguir los pasos indicados, Apple Pay puede demorar hasta 10 minutos en mostrarse en el checkout de tu tienda como opción de pago.

### Artículos relacionados

- [Setting up Merchant ID in Apple Pay](https://developers.vtex.com/vtex-rest-api/docs/setting-up-merchant-id-in-apple-pay)
- [Configurar condiciones especiales de pago](https://help.vtex.com/es/docs/tutorials/condiciones-especiales)
- [¿Qué es una cartera digital (ewallet)?](https://help.vtex.com/es/docs/tutorials/que-es-una-cartera-digital)
