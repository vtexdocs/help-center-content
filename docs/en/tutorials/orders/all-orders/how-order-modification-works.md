---
title: 'How Order modifications works'
id: 56TO0bOFXsfmpc7YZ3wIUZ
status: PUBLISHED
createdAt: 2023-11-27T14:51:09.723Z
updatedAt: 2025-06-11T14:18:22.910Z
publishedAt: 2025-06-11T14:18:22.910Z
firstPublishedAt: 2023-11-27T22:39:50.675Z
contentType: tutorial
productTeam: Post-purchase
author: 5l9ZQjiivHzkEVjafL4O6v
slugEN: how-order-modification-works
legacySlug: how-change-order-works-beta
locale: en
subcategoryId: 2t00bBkcAwIkgSCGKsMOwY
---

The **Order modifications** feature allows you to edit an order in different ways, either due to customer requests, product unavailability, or other reasons. These are the main order modifications that can be made:

- **Add:** Increase the number of items or add new products.
- **Remove:** Remove the partial or total number of items.
- **Weight change:** Adjust the weight assigned to items.
- **Replace items:** Replace items, including those priced by weight.
- **Price change:** Change the order total amount.

For detailed instructions on each action, read the [How to modify orders](/en/docs/tutorials/how-to-modify-orders) documentation. This article covers other aspects of **Order modifications** and is structured as follows:

- [Modifications via the VTEX Admin](#modifications-via-the-vtex-admin)
- [Modifications via API](#modifications-via-api)
- [General characteristics](#general-characteristics)
- [Price changes](#price-changes)

## Modifications through the VTEX Admin and API

There are two ways to modify an order:

- [Via the VTEX Admin](#modifications-via-the-vtex-admin)
- [Via API](#modifications-via-api)

### Modifications via the VTEX Admin

> ⚠️ Only orders with the `Handling shipping` status can be modified via the VTEX Admin.

In the VTEX Admin, you can modify orders on the [order details page](/en/docs/tutorials/order-details-page), under **Orders > All orders**, by selecting the order you want.

You can also access the order using the search bar at the top of the VTEX Admin. To do this, follow the steps below:

1. Click the bar.
2. Select the **Orders** option.
3. In the search bar, enter one of the following criteria:
- Order ID
- Customer name
- Customer email
- Customer document

For more information, read the [How to modify orders](/en/docs/tutorials/how-to-modify-orders) article.

### Modifications via API

> ⚠️ You can modify orders in any status, as long as the restrictions of the Order modifications feature are met. For more information, see the [general characteristics](#general-characteristics) and the [Price changes](#price-changes) section.

To modify orders, view modifications made, or adjust order modification settings via API, you can use the following endpoints.

- [Create order modifications](https://developers.vtex.com/docs/api-reference/orders-api#patch-/api/order-system/orders/-changeOrderId-/changes).
- [Preview order modifications](https://developers.vtex.com/docs/api-reference/orders-api#post-/api/order-system/orders/-changeOrderId-/changes/preview).
- [Get order modifications detail](https://developers.vtex.com/docs/api-reference/orders-api#get-/api/order-system/orders/-changeOrderId-/changes/-changeRequestId-).
- [Get order modifications history](https://developers.vtex.com/docs/api-reference/orders-api#get-/api/order-system/orders/-changeOrderId-/changes).
- [Retry order modifications](https://developers.vtex.com/docs/api-reference/orders-api#post-/api/order-system/orders/-changeOrderId-/changes/-changeRequestId-/retry).
- [Cancel order modifications](https://developers.vtex.com/docs/api-reference/orders-api#post-/api/order-system/orders/-changeOrderId-/changes/-changeRequestId-/cancel).
- [Get Order modifications settings](https://developers.vtex.com/docs/api-reference/orders-api#get-/api/order-system/orders/changes/settings).
- [Update Order modifications settings](https://developers.vtex.com/docs/api-reference/orders-api#put-/api/order-system/orders/changes/settings).

The order's change history is recorded on its [details page](/en/docs/tutorials/order-details-page) in the **History of changed items section**. To view this information via API, use the [Get order modifications history](https://developers.vtex.com/docs/api-reference/orders-api#get-/api/order-system/orders/-changeOrderId-/changes) endpoint.
## General characteristics

**Order modifications** has specific characteristics, as shown in the table below:

| Characteristic | Description |
|---|--- |
| Number of order modifications | There is no limit to how many times an order can be modified. |
| Incomplete orders | You cannot modify [incomplete orders](/en/docs/tutorials/understanding-incomplete-orders) — those lacking necessary information to be processed by the VTEX platform. |
| Franchise accounts | You can modify orders where the seller is a franchise account. |
| VTEX marketplace, certified, partner and external marketplaces | Modifying orders works the same across various marketplace scenarios on VTEX:<ul><li>You can modify orders from stores that act as both a [VTEX seller](/en/docs/tutorials/marketplace-strategies-at-vtex#being-a-vtex-seller) and a [VTEX marketplace](/en/docs/tutorials/marketplace-strategies-at-vtex#being-a-vtex-marketplace).</li><li>You can modify [Multilevel Omnichannel Inventory (MOI)](/en/docs/tutorials/multilevel-omnichannel-inventory) orders placed on [external marketplaces](https://developers.vtex.com/docs/guides/change-orders-multilevel-omnichannel-inventory-external-marketplaces).</li><li>You can modify orders placed on [certified marketplaces](/en/docs/tutorials/marketplace-strategies-at-vtex#integrating-with-a-certified-marketplace) and [marketplaces partners](/en/docs/tutorials/marketplace-strategies-at-vtex#integrating-with-marketplaces-partners).</li></ul> |
| Reservation | In order modifications scenarios, item [reservation](/en/docs/tutorials/how-does-reservation-work) is automatic. |
| Inventory update | When you modify an order, the store's [inventory](/en/docs/tutorials/managing-stock-items) is not updated automatically. The store must update the inventory in the VTEX Admin under **Catalog > Inventory > Inventory Management** or via API, using the [Update inventory by SKU and warehouse](https://developers.vtex.com/docs/api-reference/logistics-api#put-/api/logistics/pvt/inventory/skus/-skuId-/warehouses/-warehouseId-) endpoint. |
| License Manager permission | For a user to be able to modify orders, their [role](/en/docs/tutorials/roles) must be associated with at least one of the following [Licence Manager resources](/en/docs/tutorials/license-manager-resources):<ul><li>`Orders Full Access`</li><li>`Change order`</li></ul> |

## Price changes

When a modification to an order item increases or decreases the original amount of the purchase, the **Orders** module automatically communicates with **Payments** as follows:

- **Lower price after a modification:** The behavior depends on the payment status in the [transaction flow](/en/docs/tracks/the-transaction-flow).
    - If the payment has already been settled (`settled` status), the payment [gateway](/en/tracks/payments--6GAS7ZzGAm7AGoEAwDbwJG/kdPbEIWf8Xq8tESQvViMB#gateway) is notified to reverse the amount that must be returned to the customer.
    - If the payment hasn't been settled yet, the gateway is notified to update the order total. 
- **Higher price after a modification:** A notification is sent to the payment gateway to request the customer to pay the additional amount.

See the table below for more information on payment and invoicing when modifying orders:

| Characteristic | Description |
|---|--- |
| Conditions for increasing the order amount | You can only increase the amount of an order when it meets the following criteria:<ul><li>The order was placed using credit card, [notes payable](/en/docs/tutorials/setting-up-payments-with-notes-payable) or [customer credit](/en/docs/tutorials/customer-credit-overview).</li><li>The order [acquirer](/en/docs/tutorials/financial-agents-in-the-payment-flow#acquirer) allows transactions without the CVV code.</li><li>The order acquirer allows two charges for the same order.</li></ul>If the [connector](/en/docs/tutorials/what-is-the-connector) doesn't allow changes for higher amounts, a new transaction will be processed for the excess amount, and the transaction won't be linked to the original order. |
| Modifications of settled order | In the [transaction flow](/en/docs/tracks/the-transaction-flow), the order can be modified to `settled`, provided it meets the following conditions:<ul><li>The order was placed using a credit card.</li><li>Payment is settled before the order is [invoiced](/en/docs/tutorials/how-to-manually-invoice-an-order).</li><li>The payment connector is configured to allow partial refunds. [Adyen](/en/docs/tutorials/configuring-payment-with-adyenv3-in-vtex-sales-app) is currently the only payment connector that supports this operation.</li></ul>Orders with the transaction status `finished` cannot be modified. |
| Shared transaction between sellers and marketplace | You can modify orders with more than one seller and payment in marketplaces, i.e., in [split payment](/en/docs/tutorials/split-payment) scenarios. |
| Discounts | You cannot modify an order by applying discounts greater than or equal to the total amount of the original order. |
| Invoice | For [invoices](/en/docs/tracks/invoicing-an-order), order modifications behave as follows:<ul><li>Orders that have been [invoiced](/en/docs/tutorials/how-to-manually-invoice-an-order) in full can't be modified.</li><li>You can modify orders that haven't been invoiced yet or are only [partially invoiced](/en/docs/tracks/partial-invoices).</li><li>You can modify items that haven't been invoiced yet. For example, in an order with items A and B where 1 unit of item A has been invoiced, you can modify the remaining units of item A and all of item B.</li><li>The partial invoice amounts for the modified order must be equal to or greater than the amount of an invoice that's already been issued.</li><li>If the total amount of the modified order is lower than the amount of an invoice that's already been issued, the order can't be modified.</li></ul>In general, invoicing the order is what triggers payment settlement. This behavior is different for stores that have configured [automatic settlement](/en/docs/tutorials/configuring-maximum-automatic-payment-settlement-time-frame). |

