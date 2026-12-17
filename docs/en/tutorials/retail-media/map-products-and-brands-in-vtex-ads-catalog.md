---
title: 'Mapping products and brands in the VTEX Ads catalog'
createdAt: 2026-09-10T00:00:00.000Z
updatedAt: 2026-12-11T00:00:00.000Z
contentType: tutorial
productTeam: Ads
slugEN: map-products-and-brands-in-vtex-ads-catalog
locale: en
---

In [**VTEX Ads**](/en/docs/tracks/retail-media), the **Product catalog** is where the advertiser account specifies which publisher SKUs belong to each of its brands. This mapping allows the platform to calculate [New to Brand (NTB) metrics](/en/docs/tutorials/vtex-ads-new-to-brand-metrics).

This article explains how to add your products to the **My products** screen, create brands on the **Brands** screen, and link products to them manually, using platform suggestions, or via spreadsheet.

> ℹ️ Product and brand mapping and NTB metrics are in open beta and are available only for advertiser accounts. To enable them for your account, contact the **VTEX Ads** team.

## Why mapping is necessary

The brand field in the catalog is filled in freely by each publisher, with no standardization. In practice, the same product can appear as `Aurivita`, `Indústrias Nortebela`, or `liquid soap` depending on the publisher, making it impossible to automatically and reliably identify which products belong to which brand.

For this reason, you, as the advertiser, need to perform this mapping: only you know your portfolio and which SKUs belong to each brand, regardless of how each publisher registered the product. Based on this mapping, the platform knows exactly which products to consider in each buyer's purchase history and can calculate NTB accurately.

The initial mapping requires the most effort. Once completed, the catalog is saved and the calculation runs automatically. From then on, you only need to add new products as they are launched.

## Before you begin

To map products and brands, you need:

- Access to **VTEX Ads** in an advertiser account with **Product catalog** enabled. Without this enabled, **Product catalog** does not appear in the side menu. To enable it for your account, contact the **VTEX Ads** team.
- A list of your products and brands on hand, preferably including each product's EAN, especially if you plan to use list import or the spreadsheet.

## Adding products to My products

The **My products** screen gathers the list of products for your advertiser account. Products are added to it from the publishers' catalog. To add products, follow these steps:

1. In **VTEX Ads**, go to **Product catalog** > **My products** in the side menu.
2. Click `+` at the top of the table, next to the search bar. If the list is still empty, click `Add products`. You can also use the `Shift` + `P` shortcut.
3. In the **Add products to catalog** modal, on the **Search products** tab, search for products by name, EAN, or SKU. Prefer EAN: it identifies the product across all publishers.
4. Select the products that belong to your brands.
5. Click `Add (X)`, where `X` is the number of selected products.

To add multiple products at once, use the **Import list** tab in the same modal. Paste the product codes (EAN or SKU), one per line or separated by commas, or click `Upload CSV` to upload a CSV, TSV, or plain text file. Then click `Search`, select the matching products, and click `Add (X)`. Each search accepts up to 500 EANs and 500 SKUs. This limit applies per search, not to the total number of products in **My products**.

The added products become part of the advertiser account's catalog and are available to be linked to brands in the next step.

## Creating a brand

After adding your products, create the brands in your portfolio. A brand requires at least one product. To create a brand, follow these steps:

1. In **VTEX Ads**, go to **Product catalog** > **Brands** in the side menu.
2. Click `+` at the top of the table, next to the search bar. If no brands have been registered yet, click `New brand`.
3. In the **New brand** modal, fill in the **Name** field with the brand name, for example, `Aurivita`.
4. Locate the brand's products in one of the following ways:
   - **Search products tab:** Search for products by name, EAN, or SKU.
   - **Import list tab:** Paste the product codes or click `Upload CSV` to upload a file. Then click `Search`.
5. Select at least one product.
6. Click `Create brand (X)`, where `X` is the number of selected products.

Repeat the process for each brand in your portfolio. NTB is calculated per brand, so each brand you want to track separately must be created on the **Brands** screen.

## Linking products to a brand

The first products are linked when you create the brand. To link more products to an existing brand, use the **My products** screen. On the **Brands** screen, each brand's menu only offers the `Rename` and `Delete` options.

Each product can have at most one brand. When you link a product to another brand, the previous link is replaced.

> ℹ️ On the **Brands** screen, the **Products** column shows how many products are linked to each brand. Click that number, for example, `12 products`, to open the **My products** screen filtered by that brand and review the links.

### Linking multiple products to the same brand

To link multiple products to the same brand, follow these steps:

1. In **VTEX Ads**, go to **Product catalog** > **My products** in the side menu.
2. Check the checkbox for each product you want to link. If needed, use the search bar or filters to locate the products.
3. In the action bar that appears at the bottom of the screen, click `Link to another brand`.
4. In the **Target brand** field, select the brand.
5. Click `Link (X)`, where `X` is the number of selected products.

### Linking a single product

To link a single product to a brand, follow these steps:

1. In **VTEX Ads**, go to **Product catalog** > **My products** in the side menu.
2. Click the product row.
3. In the **Product details** panel, select the brand in the **Brand** field.
4. Click `Save change`.

### Reviewing platform suggestions

The platform suggests brands for products in **My products** that do not yet have a linked brand. When there are unlinked products, a banner at the top of the **My products** screen shows how many there are. To review the suggestions, follow these steps:

1. In the banner, click `Suggest brands`.
2. In the **Brand suggestions for products** modal, check the suggested brand for each product in the **Suggested brand** column. If needed, select another brand.
3. Click `Apply brands (X)`, where `X` is the number of products that will be linked.

If there are many products without a brand, suggestions appear in batches. After applying a batch, click `Suggest brands` again to review the next one.

If you prefer to continue with manual mapping, click `Dismiss` in the banner.

### Linking brands via spreadsheet

To link products to different brands at once, use a spreadsheet. Follow these steps:

1. In **VTEX Ads**, go to **Product catalog** > **My products** in the side menu.
2. Click `More actions` > `Link brands via spreadsheet`.
3. If you need a template, click `Download template`.
4. Drag the file to the indicated area or click it to select the file. You can also paste the spreadsheet content into the **Or paste the content** field.
5. Click `Submit`.
6. In the review step, check the **Status** column for each row. Rows with errors, such as `EAN not in catalog` or `Invalid EAN`, are not linked. To fix them, adjust the spreadsheet, click `Back`, and upload the file again.
7. Click `Apply (X)`, where `X` is the number of links that will be created. If there are rows with errors, only the valid rows are linked.

The spreadsheet must meet these requirements:

- **Columns:** Only `EAN` and `Brand`. Linking is done by EAN.
- **Rows:** Up to 5,000.
- **Format:** CSV or TSV file, or content pasted on the screen. XLSX files are not accepted.
- **EAN:** The product must exist in the catalog of at least one publisher. If it is not yet in **My products**, it is added when the spreadsheet is applied.
- **Brand:** Each value in the `Brand` column must match a brand already created on the **Brands** screen. The spreadsheet does not create brands.

> ⚠️ If a row's brand does not exist on the **Brands** screen, linking fails for that row. After applying the spreadsheet, a notification informs how many links were created and how many rows were skipped. If the review step shows rows as `Not verified`, the platform could not verify the spreadsheet before submission. In that case, after applying, check the **My products** screen to confirm that the products are linked to the expected brands.

## What happens next

In the **VTEX Ads** dashboard, NTB metrics appear in the **Publishers**, **Campaigns**, and **Ads** tabs, in cards and table rows. To see what each tab displays, see [Availability by dashboard tab](/en/docs/tutorials/vtex-ads-new-to-brand-metrics#availability-by-dashboard-tab).

In campaign and ad rows and in **Via campaigns** values, which consider only purchases attributed to ads, mapped products generate NTB metrics only while they are in active campaigns.

Changes to brands and products take effect in the next daily calculation. Purchases of products without a linked brand are not recognized as brand purchases, which can increase NTB. Therefore, link every product that belongs to a brand to that brand. Whenever you launch a product or start selling a new EAN, add it to **My products** and link it to the corresponding brand.

To understand what each metric measures, how the lookback window works, and why NTB can be higher than **Conversions**, see [New to Brand (NTB) metrics in VTEX Ads](/en/docs/tutorials/vtex-ads-new-to-brand-metrics).

## Learn more

- [New to Brand (NTB) metrics in VTEX Ads](/en/docs/tutorials/vtex-ads-new-to-brand-metrics)
- [VTEX Ads metrics and attribution](/en/docs/tutorials/vtex-ads-metrics-and-attribution)
- [Retail media glossary](/en/docs/tracks/retail-media-glossary)
