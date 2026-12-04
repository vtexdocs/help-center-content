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

Mercado Pago has some exclusive payment methods, among which we can highlight:
- **Mercado Pago Offline**: Allows merchants to support [offline payments available in Latin America (LATAM)](/en/docs/tutorials/list-of-payment-providers-by-country).
- **Mercado Pago Wallet**: A digital wallet that allows customers to pay using credits from their Mercado Pago account.

To use Mercado Pago's solutions, contact VTEX and request the installation of the “Mercado Pago Payment APP” application. If the app isn't installed, your customer won't see the pop-up to complete the purchase at the end of the transaction.

Also, register the [MercadoPagoV2](/en/docs/tutorials/setting-up-mercadopagov2-sub-acquirer) provider, which processes both payment methods. If your store still uses MercadoPagoV1, migrate to MercadoPagoV2, which replaces this legacy connector as described in the announcement [Discontinuation of legacy payment connectors](/en/announcements/2024-03-15-discontinuation-of-legacy-payment-connectors).

## Configuring Mercado Pago Offline

To configure Mercado Pago Offline, follow these steps:
<ol>
  <li>Go to the VTEX **Admin**.</li><br>
  <li>Click **Payments**.</li><br>
  <li>Then, click **Settings**.</li><br>
  <li>In the **Payment Conditions** tab, click the **+** button.</li><br>
  <li>Search and click **MercadoPagoOff**.</li><br>
  <li>At the top of the page, enter a name in the **Rule Name** field to identify the rule.</li><br>
  <li>Below, click the **Status** button to activate the rule.</li><br>
> ℹ️ You don't need to select the **Process with provider** field, since the MercadoPagoV2 sub-acquirer is already set as the default affiliation for MercadoPagoOff.
<br>
  <li>If you choose to use an anti-fraud solution, activate the **Use anti-fraud solution** option and choose one of the available anti-fraud solutions.</li><br>
  <li>You can also [configure payment special conditions](/en/docs/tutorials/special-conditions).</li><br>
  <li>Click **Save**.</li>
</ol>
Once the configuration is complete, wait up to 10 minutes for the solutions to display in the checkout.

## Configuring Mercado Pago Wallet

To configure Mercado Pago Wallet, follow the instructions below:

1. In the VTEX Admin, go to **Store Settings** > **Payments** > **Settings**, or type **Settings** in the search bar at the top of the page.
2. In the Payment Conditions tab, click the **"+" button**.
3. Search for and click **MercadoPagoWallet**.
4. At the top of the page, complete the **Condition Name** field with a name of your choice for identification.
5. Below, click on the **Status** button to activate the rule.
6. In **Process with provider**, select **MercadoPagoV2**.
7. If you choose to use an anti-fraud solution, enable the **Use anti-fraud solution** option and choose one of the available anti-fraud solutions.
8. You can also configure [special payment conditions](/en/docs/tutorials/special-conditions).
9. Click **Save**.

Once the configuration is complete, wait up to 10 minutes for the solutions to display in the checkout.
