---
title: 'How are boleto payments approved?'
createdAt: 2019-01-24T20:45:53.873Z
updatedAt: 2026-11-19T00:00:00.000Z
contentType: tutorial
productTeam: Financial
slugEN: how-are-the-payments-made-through-boletos-approved
locale: en
hidden: false
---

Boleto is a payment method used in Brazil. You can set it up in two ways: with bank details registered directly in the **Payments** module, or through a payment gateway. [See our boleto setup guide](/en/docs/tutorials/how-to-configure-a-boleto).

In both cases, the order remains in the **Payment Pending** status until VTEX is notified of the payment and it's approved. Only then does the order continue its normal flow. If the boleto isn't paid, the order is canceled after the time frames described in [How long does it take to cancel an order with an unpaid boleto?](/en/docs/tutorials/how-long-does-it-take-to-cancel-an-order-with-an-unpaid-boleto).

The approval method depends on the setup type:

## Directly through VTEX

In this setup, the store or another system must notify VTEX that the payment was made. This notification can be sent via [bank reconciliation](/en/docs/tutorials/bank-reconciliations/), [API](https://developers.vtex.com/docs/api-reference/orders-api#post-/api/oms/pvt/orders/-orderId-/payments/-paymentId-/payment-notification), or manually in **Orders > Transactions**, as described in [Approving boleto payments](/en/docs/tutorials/approving-payment-of-the-bank-payment-slip/).

> ⚠️ When you approve the payment manually, the order moves forward even if the boleto hasn't been paid, so confirm you've received the amount before each approval. Manual approval requires a [role](/en/docs/tutorials/roles) with the `Notify payment` resource in License Manager.

## Through an external gateway

In this case, the registered gateway must notify VTEX of the payment, as it does for credit card payments, for example. If the boleto has already been paid and the order is still in the **Payment Pending** status, check the transaction logs for a communication failure with the gateway, as explained in [Checking errors or problems in a transaction](/en/docs/tutorials/checking-for-errors-or-problems-in-a-transaction), and contact the gateway to resolve it.

You can also approve the payment manually in **Orders > Transactions**, as described in [Approving boleto payments](/en/docs/tutorials/approving-payment-of-the-bank-payment-slip/). In this case, the warning and permission described in [Directly through VTEX](#directly-through-vtex) also apply.
