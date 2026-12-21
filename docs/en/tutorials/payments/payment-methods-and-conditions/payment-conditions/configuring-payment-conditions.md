---
title: 'Configuring payment conditions'
createdAt: 2017-04-27T22:04:07.105Z
updatedAt: 2026-12-02T00:00:00.000Z
contentType: tutorial
productTeam: Financial
slugEN: configuring-payment-conditions
locale: en
hidden: false
---

Payment conditions are the payment options displayed on the store checkout. Each condition defines how a payment method is offered: in full, in installments with or without interest, with automatic installments, or with [special payment conditions](https://help.vtex.com/en/docs/tutorials/special-conditions).

## Before you begin

- Set up the [payment integration](https://help.vtex.com/en/docs/tutorials/registering-gateway-affiliations) with the provider that will process the condition.
- Check with the gateway or acquirer whether the card network or payment method is available in their system. Run this check before you create the condition, which is activated during configuration.

## Creating a payment condition

The following steps are common to all payment conditions and use a credit card as an example. In step 3, you can also choose other payment methods, such as debit, co-branded, and private label cards, and notes payable, among others.

1. In the VTEX Admin, go to **Store Settings > Payment > Settings**, or type **Settings** in the search bar at the top of the page.
2. In the **Payment Conditions** tab, click the **+** button.
3. Choose the payment method, which in this example is a credit card network.
4. Complete the [Condition name](#condition-name) field with a name that identifies the condition.
5. Activate the condition in the **Status** field.
6. In the **Process with provider** field, select the provider you configured.
7. (Optional) To use an [anti-fraud solution](https://help.vtex.com/en/docs/tutorials/how-to-configure-the-anti-fraud), check **Use anti-fraud solution**.
8. Follow the instructions for the type of condition you want to create: [In full](#in-full), [Installments with no interest](#installments-with-no-interest), [Installments with interest](#installments-with-interest), or [Automatic installments](#automatic-installments).

> ⚠️ Changes to payment conditions may take up to 10 minutes to reflect on the store checkout.

### In full

![payment in full pt](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/pagamentos/meios-e-condições-de-pagamento/condições-de-pagamento/condicoes-de-pagamento_1.png)

1. In the **In full or in installments?**, select **In full**.
2. Click **Save**.

### Installments with no interest

![installments with no interest pt](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/pagamentos/meios-e-condições-de-pagamento/condições-de-pagamento/condicoes-de-pagamento_2.png)

1. In the **In full or in installments?**, select **In installments**.
2. In the [Total number of installments](#total-number-of-installments) field, enter the installments as a range (example: `1-10`) or individually (example: `1,3,6`).
3. In the [Minimum installment](#minimum-installment) field, enter the minimum amount of each installment.
4. In [Billing](#billing), select any of the options. The field is required, but it doesn't change the amount of installments with no interest.
5. Click `Save`.

### Installments with interest

![installment with interest pt](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/pagamentos/meios-e-condições-de-pagamento/condições-de-pagamento/condicoes-de-pagamento_3.png)

1. In the **In full or in installments?**, select **In installments**.
2. In the [Total number of installments](#total-number-of-installments) field, enter the installments as a range (example: `1-10`) or individually (example: `1,3,6`).
3. In the [Minimum installment](#minimum-installment) field, enter the minimum amount of each installment.
4. In [Billing](#billing), select whether billing occurs at the beginning or end of the period.
5. Click `Set installment interest rate`.
6. In **Interest (%)**, configure the interest rate for each number of installments. The field accepts values with up to 2 decimal places, for example, `1.25` or `10.89`.
7. (Optional) To choose between compound and simple interest, click `Change` next to **Compound interest applied**, and select the option in the **Interest type** field.
8. Click **Save**.

![Interest - pt](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/pagamentos/meios-e-condições-de-pagamento/condições-de-pagamento/condicoes-de-pagamento_4.png)

### Automatic installments

With automatic installments, the installment rules are configured directly with the payment provider outside the VTEX environment. To use this option, select **Yes** in the **Uses external installments** field in the [provider configuration](https://help.vtex.com/en/docs/tutorials/registering-gateway-affiliations). Then complete the [regular steps](#creating-a-payment-condition) and follow these instructions:

1. In the **In full or in installments?**, select **Automatic**.
2. Click **Save**.

## Installment and interest fields

### Condition name

Internal identifier of the payment condition in the VTEX Admin. You can create multiple conditions for the same payment method (example: "Visa 10 installments no interest" and "Visa 12 installments with interest"), as long as they are differentiated by card network, installments, or [special conditions](https://help.vtex.com/en/docs/tutorials/special-conditions).

### Total number of installments

Defines how many installment options will be available:

- **Interval:** `1-10` creates options from 1 to 10 installments.
- **Individual:** `1,3,6` creates only the 1, 3, and 6 installment options.

### Minimum installment

The **Minimum installment** field defines the minimum amount for each installment. If the calculated amount of an installment falls below this threshold, it won't be displayed at checkout. For example, with a minimum installment of $50 and an order of $200, no more than 4 installments will be offered ($50 per installment), even if up to 10 installments have been configured.

### Billing

The **Billing** field defines whether the charge is calculated at the beginning or end of each period, which affects the final installment amount. Applies only to installments with interest. See the formulas in [How do you calculate payments in installments with compound interest?](https://help.vtex.com/en/docs/tutorials/how-do-you-calculate-payments-in-installments-with-compound-interest).

### Interest per installment

When you click **Set installment interest rate**, a list with interest fields is displayed for each installment option. You can define different rates per option (example: 1.99% for 6 installments and 2.49% for 12 installments). For more details about simple and compound interest, see [How to choose the type of interest for a payment condition](https://help.vtex.com/en/docs/tutorials/how-to-choose-the-type-of-interest-for-a-payment-condition).

### Displaying installments at checkout

The purpose of installments is to reduce the amount paid each month. If increasing the number of installments doesn't lower the installment amount compared with an option with fewer installments, the platform doesn't display that option at checkout because it doesn't offer an advantage to the customer. This can happen, for example, when rounding results in the same installment amount for different numbers of installments.

> ℹ️ If you configured more installments than what is being displayed at checkout, check the **Minimum installment**, the order amount, and the interest rates configured for each number of installments.

## Removing a payment condition

To stop offering a payment condition without losing its configuration, deactivate the **Status** field and click `Save`. To remove the condition, follow these steps:

1. In the VTEX Admin, go to **Store Settings > Payment > Settings**, or type **Settings** in the search bar at the top of the page.
2. In the **Payment Conditions** tab, click the payment condition you want to remove.
3. Click the trash icon 🗑.

![Remove payment condition](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/pagamentos/meios-e-condições-de-pagamento/condições-de-pagamento/condicoes-de-pagamento_5.png)

## Learn more

- [Configuring special payment conditions](https://help.vtex.com/en/docs/tutorials/special-conditions)
- [How to choose the type of interest for a payment condition](https://help.vtex.com/en/docs/tutorials/how-to-choose-the-type-of-interest-for-a-payment-condition)
- [How do you calculate payments in installments with compound interest?](https://help.vtex.com/en/docs/tutorials/how-do-you-calculate-payments-in-installments-with-compound-interest)
