---
title: 'Configuring private label card payments'
createdAt: 2018-06-28T21:20:09.875Z
updatedAt: 2026-11-27T00:00:00.000Z
contentType: tutorial
productTeam: Financial
slugEN: setting-up-private-label-payments
locale: en
hidden: false
---

On VTEX, your store can accept payments with a **store card (private label)**. Before you start, [add a payment provider](/en/docs/tutorials/registering-gateway-affiliations) that can process this payment method. To find out whether a provider processes private label cards, see its setup tutorial in the [List of Payment Providers by Country](/en/docs/tutorials/list-of-payment-providers-by-country).

Once the provider is added, setup has two steps:

- [Configuring the private label card](#configuring-the-private-label-card): Create the custom payment with the card details.
- [Configuring the payment condition](#configuring-the-payment-condition): Activate the card as a payment option and choose the provider to process it.

## Configuring the private label card

In this step, you create the **private label card** custom payment. Each [custom payment](/en/docs/tutorials/how-to-configure-custom-payments) category supports up to 20 configurations, with a separate form for each one.

1. In the VTEX Admin, go to **Store Settings > Payment > Settings**, or type **Settings** in the search bar at the top of the page.
2. On the main screen, go to the **Custom Payments** tab.
3. In the **private label cards** section, click one of the configuration cards.
4. In **Name**, enter a name for the card, such as "My Store Card".
5. In **Description**, enter a description with more details about the payment condition.
6. In **BIN ranges**, enter the BIN ranges used to validate the card, with a hyphen between the minimum and maximum values of each range, as in `100000-999999`. To add more ranges, separate them with commas and no spaces.

   > ⚠️ When the customer enters a card whose BIN is outside the ranges in this field, the checkout displays the message "Check your card number. We couldn't confirm that the number you entered is correct". If the number is correct, the customer can click `Yes, the number is correct` to continue with checkout.

7. In **Acquirer payment code (optional)**, enter the code that your acquirer will receive and process.
8. In **Use cardholder name**, choose **Yes** if the customer doesn't need to enter the cardholder name at checkout.
9. In **Number of CVV digits**, choose how many CVV digits the customer needs to enter at checkout (in Brazil, 3-digit codes are the most common). You can also choose not to request this information.
10. In **Use card expiration date?**, set whether the customer needs to enter the card expiration date at checkout (format: MM/YY).
11. In **Use billing address?**, set whether the customer needs to enter a billing address at checkout.
12. In **Card mask**, use the digit 9 and spaces to define how the 16 card digits are displayed at checkout, as in `9999 9999 9999 9999`.
13. In **Payment expiration date**, enter the maximum number of days the customer has to make the payment. If the payment isn't made within this period, the order is canceled.
14. In **Automatic authorization**, choose whether payments are authorized automatically. This option only applies when the integrator is Default.
15. In **Split payment**, choose whether to use the [split payment](/en/docs/tutorials/split-payment) solution. If the provider supports this feature and you activate it, private label card receivables are split between the sellers and the marketplace when the sale involves marketplace stores.
16. Click `Save`.

## Configuring the payment condition

After you click `Save`, the Admin opens the payment condition setup page.

1. Activate the condition in the **Status** field.
2. In **Process with provider**, choose the provider to process private label card payments (one of the providers you added before you started).
3. If you want to use an anti-fraud solution, select the **Use anti-fraud solution** option.
4. You can also set up [special payment conditions](/en/docs/tutorials/special-conditions).
5. Click `Save`.

Once you complete these steps, the **private label card** appears as a payment option in your store checkout. To confirm, place a test order with a card whose BIN is within the ranges you entered in the first step. If the private label card doesn't appear among the payment options, check that the payment condition is active in `Status`. When the card BIN is outside these ranges, the checkout shows the customer a warning but doesn't block the card.
