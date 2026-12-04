---
title: 'Setting up payments with Mercado Pago Offline and Mercado Pago Wallet'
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
legacySlug: setting-up-mercado-pago-offline-and-wallet-as-payment-methods
locale: en
subcategoryId: 3tDGibM2tqMyqIyukqmmMw
---

Mercado Pago offers two exclusive payment methods that you can configure on VTEX:

- **Mercado Pago Offline**: Allows the use of [offline payments available in Latin America (LATAM)](/en/docs/tutorials/list-of-payment-providers-by-country).
- **Mercado Pago Wallet**: A digital wallet that allows customers to pay using credits from their Mercado Pago account.

Each of them is configured as a payment condition, with the common fields described in [Configuring payment conditions](/en/docs/tutorials/how-to-configure-payment-conditions).

## Before you begin

- Open a ticket with [VTEX Support](https://supporticket.vtex.com/support) and request the installation of the **Mercado Pago Payment App** in your store. Without this app, customers won't see the Mercado Pago pop-up to complete the purchase at the end of the transaction.
- Register the [MercadoPagoV2](/en/docs/tutorials/setting-up-mercadopagov2-sub-acquirer) provider, which processes both payment methods. If your store still uses MercadoPagoV1, migrate to MercadoPagoV2, which replaces this legacy connector as described in the announcement [Discontinuation of legacy payment connectors](/en/announcements/2024-03-15-discontinuation-of-legacy-payment-connectors).

## Configuring Mercado Pago Offline

To configure Mercado Pago Offline, follow these steps:

1. In the VTEX Admin, go to **Store Settings** > **Payments** > **Settings**, or type **Settings** in the search bar at the top of the page.
2. In the **Payment Conditions** tab, click `+`.
3. Search for and click **MercadoPagoOff**.
4. At the top of the page, enter a name of your choice in the **Rule Name** field to identify the rule.
5. Click **Status** to activate the rule.
6. If you want to use an anti-fraud solution, select the **Use anti-fraud solution** option.
7. You can also configure [special payment conditions](/en/docs/tutorials/special-conditions).
8. Click **Save**.

> ℹ️ You don't need to fill in the **Process with provider** field, since MercadoPagoV2 is already set as the default provider for MercadoPagoOff.

## Configuring Mercado Pago Wallet

To configure Mercado Pago Wallet, follow these steps:

1. In the VTEX Admin, go to **Store Settings** > **Payments** > **Settings**, or type **Settings** in the search bar at the top of the page.
2. In the **Payment Conditions** tab, click `+`.
3. Search for and click **MercadoPagoWallet**.
4. At the top of the page, enter a name of your choice in the **Rule Name** field to identify the rule.
5. Click **Status** to activate the rule.
6. In **Process with provider**, select **MercadoPagoV2**.
7. If you want to use an anti-fraud solution, select the **Use anti-fraud solution** option.
8. You can also configure [special payment conditions](/en/docs/tutorials/special-conditions).
9. Click **Save**.

After you save, Mercado Pago Offline or Mercado Pago Wallet may take up to 10 minutes to appear as a payment option in your store's checkout.
