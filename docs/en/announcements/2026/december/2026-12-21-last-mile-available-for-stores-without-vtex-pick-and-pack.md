---
title: 'Last Mile available for stores without VTEX Pick and Pack'
createdAt: 2026-12-21T00:00:00.000Z
updatedAt: 2026-12-21T00:00:00.000Z
contentType: updates
productTeam: Pick and Pack
slugEN: 2026-12-21-last-mile-available-for-stores-without-vtex-pick-and-pack
locale: en
announcementSynopsisEN: 'Stores that do not use VTEX Pick and Pack can now create deliveries and pickups for OMS orders with Last Mile carriers using the new Pick and Pack Headless Shipment API.'
tags:
  - New feature
  - Pick and Pack
---

[Last Mile](/en/docs/tutorials/vtex-pick-and-pack-last-mile), the VTEX Pick and Pack module that sends orders to carriers and tracks deliveries to the customer, is now available for stores that don't have Pick and Pack installed. The integration is done through the new [Pick and Pack Headless Shipment API](https://developers.vtex.com/docs/api-reference/pick-and-pack-headless-shipment-api), which allows you to connect Last Mile to your own fulfillment process.

## What has changed?

Previously, only stores with Pick and Pack installed could use Last Mile. Now, stores that handle picking and packing in their own system, such as an ERP or a WMS, can integrate it with Last Mile and ship orders with the carriers configured in the store. Your system decides when the order is ready, and Last Mile builds the shipment using the order data in the OMS and the store settings.

With the new API, you can:

- Create **deliveries** with the carrier of your choice, or in-store **pickups** for orders with the `PICKUP_IN_STORE` delivery channel.
- Get quotes from broker carriers, which forward the order to one of their subcarriers, before creating the delivery.
- Override order data in the shipment, such as the delivery address, customer contact details, and packages.
- Create shipments for [franchise accounts](/en/docs/tutorials/what-is-a-franchise-account) with a single API key from the main account.
- Track shipments in the VTEX Admin, on the Last Mile page, or via API.

>ℹ️ The Pick and Pack Headless Shipment API only works in stores that don't have Pick and Pack installed. Stores that use Pick and Pack continue to use the Last Mile included in the module and the [Pick and Pack API](https://developers.vtex.com/docs/api-reference/pick-and-pack-api) for integrations.

## Why did we make this change?

Many stores already have their own picking and packing process and only need to ship orders with integrated carriers. With this change, these stores can use Last Mile to create and track shipments without having to adopt Pick and Pack.

## What needs to be done?

To use Last Mile without Pick and Pack, follow the steps below:

1. Integrate at least one carrier with Last Mile and activate it. Learn how in [Integrations](/en/docs/tutorials/vtex-pick-and-pack-last-mile#integrations).
2. Check that the Last Mile settings are complete, including the store data used as the shipment sender.
3. Implement the integration by following the steps in the [Implementing Last Mile without VTEX Pick and Pack](https://developers.vtex.com/docs/guides/implementing-last-mile-without-vtex-pick-and-pack) guide.

>⚠️ Never expose the API key in browsers, mobile apps, or public code repositories. Send API requests only from the backend.
