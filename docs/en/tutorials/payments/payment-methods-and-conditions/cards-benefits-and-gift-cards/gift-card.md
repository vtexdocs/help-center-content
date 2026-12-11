---
title: 'Configuring gift cards'
createdAt: 2017-04-27T21:57:54.816Z
updatedAt: 2026-11-19T00:00:00.000Z
contentType: tutorial
productTeam: Financial
slugEN: configuring-gift-cards
locale: en
hidden: false
---

Gift cards are a feature of the Payments module and can work in two ways:

- Payment method for purchases
- Loyalty program that the merchant can connect to the VTEX system

This article covers using gift cards as a payment method. To use gift cards as a loyalty program, see [How to integrate an external gift card provider with VTEX](/en/docs/tutorials/how-to-integrate-an-external-gift-card-provider-with-vtex).

## Setting up gift cards as a payment method

For your customers to use gift cards at checkout, you need to set up a gift card provider, such as GiftCard HUB, and a **Vale** payment condition. We recommend completing this setup before you create gift cards:

1. In the VTEX Admin, go to **Store Settings > Payment > Providers**, or type **Providers** in the search bar at the top of the page.
2. On the providers screen, click the `New Provider` button.
3. Type **GiftCard HUB** in the search bar and click the provider name.
4. In **Refund method** and **Early settlement**, select the desired options.
5. Click `Save`.
6. Go to **Store Settings > Payment > Settings**, or type **Settings** in the search bar at the top of the page.
7. In the **Payment Conditions** tab, click `+`.
8. Click the **Vale** connector.
9. At the top of the page, enter a **name** for this payment condition.
10. Activate the condition in the **Status** field.
11. In **Process with provider**, select the gift card provider you want.
12. (Optional) To use an anti-fraud solution, select **Use anti-fraud solution**.
13. (Optional) [Set up special payment conditions](https://help.vtex.com/en/docs/tutorials/special-conditions).
14. Click `Save`.

After you create a gift card, you can confirm that the payment condition works by placing a test order in the store and entering the gift card code at checkout.

## Creating a gift card in the Admin

Each gift card has a fixed amount that the customer can use at checkout to cover part of an order. In addition to the Admin, you can create native VTEX gift cards via API, as described in the [Managing VTEX gift cards](https://developers.vtex.com/docs/guides/managing-vtex-gift-cards) guide. In this case, the gift card is created with no balance. You can add a balance later through a credit transaction in the API or in the Admin.

To create a new gift card in the Admin, follow these steps:

1. In the VTEX Admin, go to **Promotions > Gift Cards**, or type **Gift Cards** in the search bar at the top of the page.
2. Click `Create gift card`.
3. Complete the gift card fields. The gift card isn't saved unless the required fields are completed.
   - **Gift card**: The new gift card ID, generated automatically by VTEX. This is the code the customer enters at checkout to apply the gift card to the cart and reduce the amount to be paid for the order.
   - **Value** (required): Amount of the gift card.
   - **Currency code**: Currency of the gift card. The available options depend on the trade policies of each store.
   - **Expiration date** (required): Last date the gift card can be used.
   - **Customer ID**: Tax ID of the customer the gift card is intended for (CPF or CNPJ in Brazil).
   - **Collection**: Currently unavailable. This field should limit the gift card to products from a collection, but the restriction isn't applied at checkout, as described in the known issue [Collection functionality doesn't work on Giftcard](https://help.vtex.com/en/known-issues/collection-functionality-doesnt-work-on-giftcard).
4. (Optional) Select the configuration options you want:
   - **Restricted**: Only the customer whose tax ID (CPF or CNPJ in Brazil) is entered in **Customer ID** can use this gift card.
   - **Reloadable**: While this gift card is available, its balance can be changed.
   - **Reusable**: The gift card can be used for new purchases until its balance runs out.
5. Click `Save`.

## Creating a batch of gift cards in the Admin

To create more than one gift card at a time (a batch), follow these steps:

1. In the VTEX Admin, go to **Promotions > Gift Cards**, or type **Gift Cards** in the search bar at the top of the page.
2. Click `Create gift cards in bulk`.
3. Complete the batch fields. The gift cards aren't saved unless the required fields are completed.
   - **Number of gift cards** (required): Number of gift cards you want to create in the batch, up to 500 per batch.
   - **Value** (required): Amount of each gift card in the batch.
   - **Currency code**: Currency of the gift cards in the batch. The available options depend on the trade policies of each store.
   - **Expiration date** (required): Last date the gift cards in the batch can be used.
   - **Collection**: Currently unavailable, for the same reason described in the **Collection** field in [How to create a gift card in the Admin](#how-to-create-a-gift-card-in-the-admin).
4. (Optional) Select the configuration options you want:
   - **Reloadable**: While these gift cards are available, their balances can be changed.
   - **Reusable**: These gift cards can be used for new purchases until their balances run out.
5. Click `Save`. A new screen confirms the number of gift cards generated and shows their IDs.
6. Click `Back`.

> ℹ️ There's no limit to the number of gift cards you can create, but only 8,000 can be exported at a time.

## Managing gift cards

After you create a gift card, you can manage it in the Admin in the following ways:

- Add or remove balance, as long as the gift card is **Reloadable**
- View the statement
- Check which purchase the gift card was used for
- Cancel a gift card

Via API, you can also query gift card data, add or remove balance, and cancel transactions, as described in the [Managing VTEX gift cards](https://developers.vtex.com/docs/guides/managing-vtex-gift-cards) guide.
