---
title: 'Setting up payments with Addi'
id: 7FhMbT3hN2i5je74lqx6QI
status: PUBLISHED
createdAt: 2022-02-14T12:22:11.957Z
updatedAt: 2024-01-23T18:29:23.380Z
publishedAt: 2024-01-23T18:29:23.380Z
firstPublishedAt: 2022-02-14T15:04:37.219Z
contentType: tutorial
productTeam: Financial
author: 6DODK49lJPk3yvcoe6GB6g
slugEN: setting-up-payments-with-addi
legacySlug: setting-up-payments-with-addi
locale: en
subcategoryId: 3tDGibM2tqMyqIyukqmmMw
---

At VTEX, it is possible to integrate with the Addi payment provider. With this provider, your store can make installment sales without a credit card.

To configure Addi, follow the steps below:

1. In the VTEX Admin, go to __Store Settings > Payment > Providers__, or type __Providers__ in the search bar at the top of the page.
2. On the providers screen, click the `New Provider` button.
3. Type the name __Addi__ in the search bar and click on the name of the provider.
4. Fill in the __Application Key__ and __Application Token__ fields with data provided by Addi.
5. In the __Country of Operation__ field, select the country where the connector will operate.
6. If you want to use [payment split](/en/docs/tutorials/split-payment) in your store, select the option __Enable payout split and send payment recipients__ and indicate the __Accountable for payment processing charges__ and __Accountable for chargebacks__ (marketplace, sellers or marketplaces and sellers).
7. Click on __Save__.

## Setting up the payment condition

1. In the VTEX Admin, go to **Store Settings** > **Payment** > **Settings**, or type **Settings** in the search bar at the top of the page.
2. In the __Payment Conditions__ tab, click on the __+__ button.
3. Choose the payment condition __Addi__.
4. Fill the __Rule Name__ field with a name of your choice for identification.
5. Activate the condition in the __Status__ field.
6. If you want to use an anti-fraud system, select the option __Use anti-fraud__.
7. If you want, you can also [configure special payment conditions](/en/docs/tutorials/special-conditions?&utm_source=autocomplete#).
8. Click on __Save__.

After following the indicated steps, Addi connector may take up to 10 minutes to appear at your store's checkout as a payment option.
