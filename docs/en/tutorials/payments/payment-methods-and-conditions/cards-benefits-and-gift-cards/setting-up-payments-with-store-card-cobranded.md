---
title: 'Configuring payments with co-branded store cards'
createdAt: 2018-06-25T15:48:13.031Z
updatedAt: 2026-11-27T00:00:00.000Z
contentType: tutorial
productTeam: Financial
slugEN: setting-up-payments-with-store-card-cobranded
locale: en
hidden: false
---

On VTEX, your store can accept payments by **co-branded store card**, a store card linked to a card network such as Visa or Mastercard. Before you start, [add a payment provider](/en/docs/tutorials/registering-gateway-affiliations) that can process this payment method. To find out whether a provider processes co-branded store cards, see its setup tutorial in the [List of Payment Providers by Country](/en/docs/tutorials/list-of-payment-providers-by-country).

Once the provider is added, setup has two steps:

- [Configure the co-branded store card](#configuring-the-co-branded-store-card): Create the custom payment with the card details.
- [Configure the payment condition](#configuring-the-payment-condition): Activate the card as a payment option and choose the provider to process it.

## Configuring the co-branded store card

In this step, you create the **co-branded store card** custom payment. Each [custom payment](/en/docs/tutorials/how-to-configure-custom-payments) category supports up to 20 configurations, with a separate form for each one.

1. In the VTEX Admin, go to **Store Settings > Payment > Settings**, or type **Settings** in the search bar at the top of the page.
2. On the main screen, go to the **Custom Payments** tab.
3. In the **co-branded store cards** section, click one of the configuration cards.
4. In **Name**, enter a name for the card.
5. In **Description**, enter a description with more details about the payment condition.
6. In **Card brand**, choose the card network your store card is linked to. The available card networks are American Express, Cabal, Diners, Elo, Mastercard, and Visa.
7. In **BIN ranges (optional)**, you can enter one BIN range, with the first and last codes separated by a hyphen, or several ranges separated by commas and no spaces.

   > ⚠️ When the customer enters a card whose BIN is outside the ranges in this field, the checkout displays the message "Check your card number. We couldn't confirm that the number you entered is correct". If the number is correct, the customer can click `Yes, the number is correct` to continue with checkout.

8. In **Acquirer payment code (optional)**, enter the code that your acquirer will receive and process.
9. In **Split payment**, choose whether amounts are split between the sellers and the marketplace in sales involving marketplace stores.
10. Click `Save`.

## Configuring the payment condition

After you click `Save`, the Admin opens the payment condition setup page.

1. Activate the condition in the **Status** field.
2. In **Process with provider**, choose the provider to process co-branded store card payments (one of the providers you added before you started).
3. If you want to use an anti-fraud solution, select the **Use anti-fraud solution** option.
4. You can also set up [special payment conditions](/en/docs/tutorials/special-conditions).
5. Click `Save`.

Once you complete these steps, the **co-branded store card** appears as a payment option in your store checkout. To confirm, place a test order using a card from the network you chose in the first step (and, if you entered BIN ranges, with a BIN within them). If the store card doesn't appear among the payment options, check that the payment condition is active in `Status`.
