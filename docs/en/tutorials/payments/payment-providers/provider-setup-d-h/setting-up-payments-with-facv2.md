---
title: 'Setting up payments with FACv2'
createdAt: 2026-12-01T00:00:00.000Z
updatedAt: 2026-12-01T00:00:00.000Z
contentType: tutorial
productTeam: Financial
slugEN: setting-up-payments-with-facv2
locale: en
hidden: false
---

At VTEX, it is possible to integrate with the FACv2 payment provider. Through this provider, your store can make sales using different payment methods, such as Maestro, Points FAC, Promissories, 3DSFAC, Mastercard, Mastercard Debit, Visa Electron, Visa, American Express, and Cobranded.

To configure FACv2, follow the steps below:

1. In the VTEX Admin, go to **Store Settings > Payment > Providers**, or type **Providers** in the search bar at the top of the page.
2. On the providers screen, click the `New Provider` button.
3. Type the name **FACv2** in the search bar and click on the name of the provider.
4. In **Provider Authorization**, fill in the **App Key** and **App Token** fields with data provided by your FACv2 account.
5. If you wish to modify the identification name to be displayed for the FACv2 provider on the VTEX Admin screen, enter the information in the **Name** field in **Basic Information**.
6. In **Payment Control**, select whether you want to activate the provider in a test environment by clicking **Enable test mode**.
7. In **Provider Fields**, fill in the **Delay to auto settle**, **18 Installments Data**, **6 Installments Data**, **24 Installments Data**, **12 Installments Data**, **36 Installments Data**, **3 Installments Data**, **Active 3DSecure**, **9 Installments Data**, **48 Installments Data**, **3 Installments PowertranzID**, **6 Installments PowertranzID**, **9 Installments PowertranzID**, **12 Installments PowertranzID**, **18 Installments PowertranzID**, **24 Installments PowertranzID**, **36 Installments PowertranzID**, **48 Installments PowertranzID**, **12 Installments Token**, **3 Installments Token**, **6 Installments Token**, **9 Installments Token**, **18 Installments Token**, **24 Installments Token**, **36 Installments Token**, **48 Installments Token**, and **Validate PowerTranzID** fields according to the provider's instructions.
8. Click `Save`.

To configure the payment methods to be processed by FACv2, access [Configuring Payment Conditions](/en/docs/tutorials/how-to-configure-payment-conditions).

To set special conditions on payment methods, go to [Configuring payment special conditions](/en/docs/tutorials/special-conditions).

After following the indicated steps, FACv2 may take up to 10 minutes to appear at your store's checkout as a payment option.
