---
title: 'Setting up payments with PicPay'
id: 5jd6wgPCaWm8IcguyCyaY2
status: PUBLISHED
createdAt: 2018-03-13T15:53:25.279Z
updatedAt: 2024-01-23T21:16:28.952Z
publishedAt: 2024-01-23T21:16:28.952Z
firstPublishedAt: 2018-03-13T19:36:37.769Z
contentType: tutorial
productTeam: Financial
author: 245tA425AIeioKAk2eaiwS
slugEN: setting-up-payments-with-picpay
legacySlug: setting-up-payments-with-picpay
locale: en
subcategoryId: 3tDGibM2tqMyqIyukqmmMw
---

PicPay is a [digital wallet](/en/docs/tutorials/what-is-an-e-wallet) that allows transfers between users, including merchants. Your customer chooses to pay with it and receives a code to scan using the smartphone application.

To configure PicPay, follow the steps below:

1. In the VTEX Admin, go to **Store Settings > Payment > Providers**, or type **Providers** in the search bar at the top of the page.
2. On the providers screen, click the `New Provider` button.
3. Type the name **PicPay** in the search bar and click on the name of the provider.
4. Fill in the **App key** and **App token** fields with your **PicPay** account information.
5. If you want to use [payment split](/en/docs/tutorials/split-payment) in your store, select the option **Enable payout split and send payment recipients** and indicate the **Accountable for payment processing charges** and **Accountable for chargebacks** (marketplace, sellers or marketplaces and sellers).
6. Click `Save`.

## Setting up the payment condition

1. Within Payments __Settings__, click on the __Payment Conditions__ tab.
2. Click the __+__ button.
3. Select __PicPay__ payment method.
4. Click the __Status__ button to enable this payment condition.
5. If there's an anti-fraud set up in your store, you can activate it for this payment condition by checking the __Use Anti-Fraud__ box.
6. Choose whether the payments will be cash or installments.
7. You can also set up [special payment terms](/en/docs/tutorials/special-conditions).
8. Click __Save__.

After following the steps indicated above, PicPay will appear at your store checkout as a payment option. After clicking __Finalize Purchase__, a code will be displayed for your customer to scan with the mobile application and make the payment.
