---
title: 'Enabling Local stock sale in VTEX Sales App'
id: 54eQN4rOH5yBYPGG2w8v9q
status: PUBLISHED
createdAt: 2023-05-19T17:30:02.393Z
updatedAt: 2026-09-24T21:09:14.115Z
publishedAt: 2024-11-04T21:09:14.115Z
firstPublishedAt: 2023-05-22T23:31:37.597Z
contentType: tutorial
productTeam: Shopping
author: 2o8pvz6z9hvxvhSoKAiZzg
slugEN: enabling-local-stock-sale-in-vtex-sales-app
legacySlug: enabling-on-hands-in-vtex-sales-app
locale: en
subcategoryId: 4T6qfa6gNO6g4sAUIa6s2G
---

Local stock sale allows the sales associate in a physical store to complete sales through Sales App using a smartphone or a tablet without having to check out the customer at the register. To enable Local stock sale in your store, you need to:

1. [Create a franchise account](#creating-a-franchise-account)
2. [Create a seller](#creating-a-seller)
3. [Set up a pickup point](#setting-up-a-pickup-point)
4. [Create a warehouse](#creating-a-warehouse)
5. [Update the inventory](#updating-the-inventory)
6. [Link the franchise account to the physical store](#linking-the-franchise-account-to-the-physical-store)
7. [Integrate the point of sale](#integrating-the-point-of-sale)

> ℹ️ Local stock sale can only be set up for stores that use Sales App. Learn how to request and configure Sales App in our [Sales App - Getting started and setting up](https://help.vtex.com/en/docs/tracks/vtex-sales-app-getting-started-and-setting-up) documentation.

## Creating a franchise account

The first step is to [create a franchise account from the Admin](/en/docs/tutorials/create-franchise-accounts-from-admin) for your physical store. The [franchise account](/en/docs/tutorials/what-is-a-franchise-account) will be linked to the main account of your store and will inherit its catalog. If you already have a franchise account, go to the next step.

## Creating a seller

After creating a franchise account, you need to [create a seller](/en/docs/tutorials/adding-a-seller) to represent the physical store in the main account linked to the franchise account. To check whether your store uses store pickup or sellers to represent physical stores, go to the **[Seller Management](/en/docs/tutorials/seller-management)** page of your Admin and search for the physical store's name.

## Setting up a pickup point

After creating the franchise account, you need to add the address of the physical store as an available [pickup point](/en/docs/tutorials/pickup-points). To do this, follow the instructions in [How to set up pickup points](https://help.vtex.com/en/docs/tutorials/pickup-points#how-to-setup-pickup-points).

The created pickup point will be assigned an ID that you will need when [Creating a warehouse](#creating-a-warehouse). If you lose the ID, you can view it in the **Pickup Points** screen of the VTEX Admin, under the **ID** column.

## Creating a warehouse

After you have the pickup point, you need to indicate which [warehouse](/en/docs/tutorials/warehouse) is available for your physical store in each seller. You can share an available warehouse between the ecommerce website and the physical operation, or you can create a separate warehouse for physical store sales. To enable a warehouse for Sales App, follow the steps below:

1. In the VTEX Admin, go to **Shipping > Shipping Strategy > Warehouses**, or type **Shipping Strategy** in the search bar at the top of the page.
2. Click `+ Create Warehouse`.
3. Complete the [form fields](/en/docs/tutorials/managing-warehouses#filling-in-warehouse-fields) and select the pickup point configured in the previous step.
4. Toggle the switch <i class="fas fa-toggle-on"></i> to `Active` to link the warehouse of the physical store to Sales App.
5. Click `Save`.

## Updating the inventory

It is a good practice to check the items available in the [inventory](/en/docs/tutorials/managing-stock-items) and update it after activating the warehouse and pickup point. You can check the store inventory in two ways:

- **Manually**: Through the **[Inventory management](/en/docs/tutorials/managing-stock-items)** page in the VTEX Admin of the franchise account.
- **ERP integration**: Through the [ERP integration](https://developers.vtex.com/docs/guides/erp-integration-guide) by adding the franchise accounts to your integration so the [warehouse is automatically updated](https://developers.vtex.com/docs/guides/erp-integration-import-inventory#update-sku-inventory) by the ERP.

If all your products are listed without quantity, you will need to add the quantities of this store manually or via API.

You need to [enabling selling an out-of-stock item](#enabling-selling-an-out-of-stock-item-optional) if you want to ensure the item on hand will always be available for customers in the store.

> ℹ️ If you created two different warehouses, one for the ecommerce website and one for Sales App, it is important to manage stock quantity correctly for each.

## Linking the franchise account to the physical store

Linking the franchise account to the physical store means entering the **franchise account name** and the **pickup point ID** in the physical store record in VTEX Sales App. This association ensures that sales associates have access to the inventory of the store where they work.

To do this, create or edit a [physical store record](https://help.vtex.com/en/docs/tracks/managing-physical-stores-in-vtex-sales-app) in VTEX Sales App and fill in the fields under **Technical information**:

- **Franchise account:** name of the [franchise account](/en/docs/tutorials/what-is-a-franchise-account) created in the [Creating a franchise account](#creating-a-franchise-account) step.
- **Pickup point:** ID of the [pickup point](/en/docs/tutorials/pickup-points) registered in the [Setting up a pickup point](#setting-up-a-pickup-point) step.

After linking the franchise account to the physical store, select a sales associate registered in the store where you want to test Local stock sale and follow the steps below.

1. With a [sales associate selected](https://help.vtex.com/en/docs/tracks/vtex-sales-app-getting-started-and-setting-up), open Sales App and log in.
2. Search for an item that exists in the franchise account warehouse. The item should display the available quantity that corresponds to the seller inventory.

![instore-pdp-en](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/en/tutorials/apps/vtex-sales-app/enabling-local-stock-sale-in-vtex-sales-app_1.png)

> ℹ️ If you enabled Unlimited inventory, the item quantity will display as a number greater than one million, which can't be changed when a sale is completed.

## Enabling selling an out-of-stock item (optional)

You can also enable On Hands to ignore stock quantity and force item availability without having to enable unlimited inventory. To do this, follow the instructions below:

1. Go to the Sales App technical settings using the URL below. Substitute `main_account` with the name of the main account of your store in the VTEX Admin:
   ```
   https://{main_account}.myvtex.com/admin/portal/#/sites
   ```
2. Click the gear <i class="fas fa-cog"></i> button to edit.
3. Select the **Code** tab.
4. In the side tab, select the `checkout-instore-custom-js` file.
   ![instore-custom-js-en](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/en/tutorials/apps/vtex-sales-app/enabling-local-stock-sale-in-vtex-sales-app_2.png)
5. In the `window.INSTORE_CONFIG` key, add the `sellWithoutStockInHands: true` flag.
   ![sellWithoutStockInHands-en](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/en/tutorials/apps/vtex-sales-app/enabling-local-stock-sale-in-vtex-sales-app_3.png)
6. Click <i class="fas fa-save"></i> `Save`.

## Enabling mixed cart sales (optional)

A mixed cart sale is a sale that contains items that the customer is going to pick up at the store when shopping and items that will be delivered to their home. This functionality is configured by default in VTEX stores. To learn more about this feature, read [Order split and delivery split](/en/docs/tutorials/order-split-and-delivery-split).

## Integrating the point of sale

Lastly, to complete the sale of an on-hand item, a tax receipt must be issued. The sales associate might want to update the local inventory of the point of sale with the information from this sale. To solve this, you need to integrate your point of sales. You can learn more in our [Integrating Local stock sale](https://developers.vtex.com/docs/guides/integration-vtex-sales-app-local-stock-sale) article.
