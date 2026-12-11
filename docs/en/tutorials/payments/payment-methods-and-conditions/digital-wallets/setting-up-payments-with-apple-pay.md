---
title: 'Setting up payments with Apple Pay'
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
legacySlug: setting-up-payments-with-apple-pay
locale: en
subcategoryId: 3tDGibM2tqMyqIyukqmmMw
---

Your customers can make purchases using Apple Pay, Apple's [digital wallet](/en/docs/tutorials/what-is-an-e-wallet). You need to meet some requirements:

- Have an account on `developer.apple.com`.
- Have a contract with a gateway that processes Apple Pay payments.

> ⚠️ Apple Pay currently only works on macOS and iOS operating systems and the Safari browser. For more information, go to [Devices compatible with Apple Pay](https://support.apple.com/en-us/102896).

If you meet the requirements, follow the steps below to provide this payment condition in your store:

## Configuring payment providers

First, you need to configure a provider in the store Admin to process Apple Pay transactions, such as [Adyen](https://developers.vtex.com/docs/apps/adyen.payment-provider-v3) or [Stripe](/en/docs/tutorials/configuring-stripe-gateway-affiliation).

To check all the provider options available for this payment method, access the list as described in Step 5 of the section [Configuring Apple Pay](#configuring-apple-pay).

> ⚠️ Before starting to configure the provider, you must [register your Merchant ID with Apple Pay](https://developer.apple.com/help/account/capabilities/configure-apple-pay#create-a-merchant-identifier).

## Configuring Apple Pay

1. In the VTEX Admin, go to **Store Settings** > **Payment** > **Settings**, or type **Settings** in the search bar at the top of the page.
2. Click the **Payment conditions** tab and then the **+** button.
3. Select the **Apple Pay** payment method.
4. Click the `Status` button to activate this payment condition.
5. In the **Process with provider** field, select the provider that will be used to process the payments.
6. If there is an anti-fraud solution set up in your store, you can activate it for this payment condition by checking the **Use anti-fraud solution** box.
7. Choose whether you want payments to be made in full or in installments.
8. If you want, you can also configure a [special payment condition](/en/docs/tutorials/special-conditions).
9. Click `Save`.

After following the steps above, Apple Pay can take up to 10 minutes to be displayed as a payment option at the store checkout.

### Related articles

- [Setting up Merchant ID in Apple Pay](https://developers.vtex.com/vtex-rest-api/docs/setting-up-merchant-id-in-apple-pay)
- [Configuring payment special conditions](/en/docs/tutorials/special-conditions)
- [What is an ewallet?](/en/docs/tutorials/what-is-an-e-wallet)
