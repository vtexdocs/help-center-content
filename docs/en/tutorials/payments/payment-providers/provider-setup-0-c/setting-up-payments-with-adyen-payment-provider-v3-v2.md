---
title: 'Setting up payments with adyen-payment-provider-v3-v2'
createdAt: 2026-12-01T00:00:00.000Z
updatedAt: 2026-12-01T00:00:00.000Z
contentType: tutorial
productTeam: Financial
slugEN: setting-up-payments-with-adyen-payment-provider-v3-v2
locale: en
hidden: false
---

At VTEX, it is possible to integrate with the AdyenV3-v2 payment provider. Through this provider, your store can make sales using different payment methods, such as Google Pay, ApplePay, Samsung Pay, Klarna, Klarna Pay Later, Klarna Pay Now, Ideal, Ideal V3, MultiBanco, BankInvoice, Visa, American Express, Diners, Elo, Hipercard, Mastercard, Visa Electron, Maestro, Mastercard Debit, VirtualDebitElo, JCB, Discover, Pix, Privatelabels, Venda Direta Debito, Venda Direta Credito, Blik, Online Banking Poland, Bancontact, Bancontact Mobile, Cartes Bancaires (CB), PayPal, AdyenPayPal, AdyenAffirm, and Pix POS.

To configure AdyenV3-v2, follow the steps below:

1. In the VTEX Admin, go to **Store Settings > Payment > Providers**, or type **Providers** in the search bar at the top of the page.
2. On the providers screen, click the `New Provider` button.
3. Type the name **adyen-payment-provider-v3-v2** in the search bar and click on the name of the provider.
4. In **Provider Authorization**, fill in the **App Key** and **App Token** fields with data provided by your AdyenV3-v2 account.
5. If you wish to modify the identification name to be displayed for the AdyenV3-v2 provider on the VTEX Admin screen, enter the information in the **Name** field in **Basic Information**.
6. In **Payment Control**, select whether you want to activate the provider in a test environment by clicking **Enable test mode**.
7. In **Provider Fields**, fill in the **Live URL prefix**, **Company account**, **Live POS URL**, **Client key**, **Auto Capture Settings**, **POS Auto Capture Settings**, **Boleto Expiration Days**, **QR code expiration time to PIX (in minutes) - min 10 / max 60**, **3DS Authentication Type**, and **Origin URL** fields according to the provider's instructions.
8. Click `Save`.

To configure the payment methods to be processed by AdyenV3-v2, access [Configuring Payment Conditions](/en/docs/tutorials/how-to-configure-payment-conditions).

To set special conditions on payment methods, go to [Configuring payment special conditions](/en/docs/tutorials/special-conditions).

After following the indicated steps, AdyenV3-v2 may take up to 10 minutes to appear at your store's checkout as a payment option.
