---
title: 'Sending products to Amazon'
id: 5xklf2wSdeztQh4iy5kJvD
status: PUBLISHED
createdAt: 2019-02-28T23:12:40.204Z
updatedAt: 2026-12-04T18:30:00.000Z
publishedAt: 2025-04-29T20:20:12.544Z
firstPublishedAt: 2019-02-28T23:13:35.624Z
contentType: trackArticle
productTeam: Channels
slugEN: sending-products-to-amazon
locale: en
trackId: 6sgd4Pagy3wNsWKBvmIFrP
trackSlugEN: amazon-integration
order: 7
---

Once the initial integration settings have been configured, you must send your products to the Amazon catalog. To enable the product cataloging process and make them available for sale on Amazon, add products in the VTEX Admin using [Amazon Product Publishing](/en/docs/tutorials/amazon-product-publishing).

> ℹ️ All products must have a [Warehouse](/en/docs/tutorials/warehouse) and a [Price](/en/docs/tracks/prices-101) configured before being sent to the marketplace.

To add your store products, you must configure the [EAN field](/en/docs/tutorials/adding-or-editing-products) for the products you want to send to Amazon.  

## EAN

The Amazon catalog requires that products sent have an EAN, so that they can group products from all sellers. Therefore, make sure your products have valid EANs before setting up the integration.  

However, there are situations where [Amazon exempts the merchant from sending the EAN](https://sellercentral.amazon.com/help/hub/reference/external/G200426310). In this case, the exemption must be configured directly on Amazon.

## Updating price and inventory

After products are published on Amazon, price and inventory are updated through the standard VTEX flows. You do not need to send the products again: changes made in the flows below are synchronized with Amazon by the integration.

- **Price:** [Changing a SKU's price](/en/docs/tutorials/sku-price-change) or [Exporting and importing via a price spreadsheet](/en/docs/tracks/exporting-and-importing-via-a-price-spreadsheet).
- **Inventory:** [Updating the quantity of items in inventory](/en/docs/tutorials/updating-the-quantity-of-items-in-inventory) or [Importing and exporting an inventory spreadsheet](/en/docs/tutorials/importing-and-exporting-an-inventory-spreadsheet).

> ⚠️ Amazon receives only what is linked to the [sales channel](/en/docs/tutorials/how-trade-policies-work) configured in the integration. Prices and inventory changed in other sales channels are not synchronized with Amazon.

### Connector specifics

- **Minimum inventory:** if the SKU balance is equal to or lower than the value defined in the **Minimum inventory** field of the [integration settings](/en/docs/tracks/configuring-the-amazon-integration), VTEX sends a balance of 0 to Amazon and the listing is blocked. Learn more in [Minimum stock control for integrations](/en/docs/tutorials/minimum-stock-control-for-integrations).
- **Send price to Amazon:** when this settings field is `OFF`, the integration does not send VTEX prices and Amazon uses the prices defined in its own system. With `ON`, VTEX prices are sent and overwrite the prices on Amazon.

### Tracking updates

To track price and inventory submissions, go to **Marketplace > Connections > Price** or **Marketplace > Connections > Inventory** in the VTEX Admin. Each row in the list shows the request ID, the affiliate, the status, and the processing date. When you expand a row, you see the details of what was sent, such as the price and the processing result.

![List of price updates in the VTEX Admin](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/en/tracks/commerce-channels/marketplace/amazon-integration/sending-products-to-amazon_1.png)

![List of inventory updates in the VTEX Admin](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/en/tracks/commerce-channels/marketplace/amazon-integration/sending-products-to-amazon_2.png)

### Reprocessing an update with an error

If a request appears with the **Processed with error** status, expand the row, click `Actions`, and then `Reprocess` to send the update again. If the error persists, see [Product integration errors with Amazon](/en/docs/tracks/product-integration-errors-with-amazon).
