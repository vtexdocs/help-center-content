---
title: 'Setting up payments with the NuPay connector'
createdAt: 2026-12-14T00:00:00.000Z
updatedAt: 2026-12-14T00:00:00.000Z
contentType: tutorial
productTeam: Financial
slugEN: setting-up-payments-with-nupay-connector
locale: en
hidden: false
---

At VTEX, it is possible to integrate with the NuPay connector, the new version of the Nubank payment connector. Through this provider, your store can offer the Nubank payment method at checkout.

> ⚠️ If your store uses the [Nubank (NuPay)](/en/docs/tutorials/setting-up-payments-with-nupay) connector, deactivate it before setting up the NuPay connector.

Before you begin, go to the NuPay for Business Customer Panel and copy the credentials available in the **Credentials** section.

To configure NuPay, follow the steps below:

1. In the VTEX Admin, go to **Store Settings > Payment > Providers**, or type **Providers** in the search bar at the top of the page.
2. On the providers screen, click the `New Provider` button.
3. Type the name **NuPay** in the search bar and click on the name of the provider.
4. If you are asked to install the **NuPay Payment Connector** app, click `Install app` and follow the installation instructions.
5. In **Provider Authorization**, you don't need to fill in the **App Key** and **App Token** fields.
6. In **Basic Information**, keep the name **NuPay** in the **Name** field.
7. In **Payment Control**, clear the **Enable test mode** option and select the **Requires document** option.
8. In **Provider Fields**, fill in the fields below:
    - **NuAppKey** and **NuAppToken**: credentials available in the **Credentials** section of the NuPay for Business Customer Panel.
    - **enablePaymentConditions**: select **Enabled**.
    - **enableV2Flow**: select **Disabled**.
    - **Acquirer** (optional): fill in only if instructed by NuPay.
    - **marketingTagDebit**, **marketingTagCredit**, and **marketingTagAdditionalLimit** (optional): fields related to the NuPay debit (account balance), credit, and credit with additional limit payment options, respectively. Fill in only if instructed by NuPay.
9. Click `Save`.

## Setting up the payment condition

1. In the VTEX Admin, go to **Store Settings > Payment > Settings**, or type **Settings** in the search bar at the top of the page.
2. In the **Payment Conditions** tab, click the `+` button.
3. Click **Nubank**.
4. Fill in the **Rule name** field with a name of your choice for identification, for example, **NuPay**.
5. Activate the condition in the **Status** field.
6. In **Process with provider**, select **NuPay**.
7. If you wish, you can also [configure special payment conditions](/en/docs/tutorials/special-conditions).
8. Click `Save`.

After following the indicated steps, NuPay may take up to 10 minutes to appear at your store's checkout as a payment option.
