---
title: 'Configuring the Amazon integration'
id: 5J9CWPIbYQdAegJJWGsxan
status: PUBLISHED
createdAt: 2019-02-28T23:11:28.346Z
updatedAt: 2026-12-04T18:30:00.000Z
publishedAt: 2023-09-22T20:17:01.064Z
firstPublishedAt: 2019-02-28T23:12:37.347Z
contentType: trackArticle
productTeam: Channels
slugEN: configuring-the-amazon-integration
locale: en
trackId: 6sgd4Pagy3wNsWKBvmIFrP
trackSlugEN: amazon-integration
order: 6
---

Once you have configured your VTEX store and your Amazon account, you must configure the integration between them. The integration is configured in the VTEX Admin.

> ℹ️ The integration uses the Amazon Selling Partner API (SP-API). For this reason, the configuration fields do not ask for a seller ID or an authorization token. VTEX is authorized through a redirect to Seller Central, as described in [Amazon account settings](/en/docs/tracks/amazon-account-settings).

## Before you start

Complete the previous steps of the track:

- [Create your seller account and authorize VTEX on Amazon](/en/docs/tracks/amazon-account-settings).
- [Define the sales channel and the shipping strategy on VTEX](/en/docs/tracks/vtex-platform-settings).
- Recommended: [configure the Price Divergence rule](/en/docs/tracks/configuring-price-divergence-rule-amazon).

## Configuring the connector

1. In the VTEX Admin, go to **Marketplace > Connections > Marketplaces and integrations**.
2. In the Amazon row, click `Connect`. If the integration is already connected, the button displayed is `Edit`.

![List of marketplaces and integrations with Amazon](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/en/tracks/commerce-channels/marketplace/amazon-integration/configuring-the-amazon-integration_1.png)

3. On the Amazon page, check that the **You are authenticated** status is displayed. If it is not, first complete the [VTEX authorization on Amazon](/en/docs/tracks/amazon-account-settings#authorizing-vtex-in-the-amazon-dashboard).

![Amazon configuration page with the You are authenticated status](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/en/tracks/commerce-channels/marketplace/amazon-integration/configuring-the-amazon-integration_2.png)

4. In the **Settings** section, click `Edit`.
5. Fill in the fields described in the section below (fields marked with an asterisk are mandatory) and click `Save`.

![Amazon settings form, part 1](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/en/tracks/commerce-channels/marketplace/amazon-integration/configuring-the-amazon-integration_3.png)

![Amazon settings form, part 2](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/en/tracks/commerce-channels/marketplace/amazon-integration/configuring-the-amazon-integration_4.png)

After you save, the **Settings** section displays the values you defined.

![Saved Amazon settings](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/en/tracks/commerce-channels/marketplace/amazon-integration/configuring-the-amazon-integration_5.png)

## Configuration fields

- **Integration\*:** defines whether the integration is `Activated` or `Disabled`. When you disable the integration, all settings are removed, including authentication and the affiliate.
- **Affiliate Id\*:** identification code for creating an [affiliate](/en/docs/tutorials/what-is-an-affiliate) that is not yet registered in your system. The code must consist of three consonants, repeated or not. Vowels are not accepted. Suggestion: MZN. The connector configuration creates the affiliate automatically.
- **Sales channel ID\*:** identifier of the [sales channel](/en/docs/tracks/vtex-platform-settings#defining-the-trade-policy-in-amazon) that defines the catalog assortment and the prices of the items sent to Amazon.
- **Affiliate email\*:** email address of the Amazon commercial representative for the affiliate being created.
- **Minimum inventory\*:** minimum safety stock value. If the SKU balance is equal to or lower than the configured value, VTEX sends a balance of 0 to Amazon and the listing is blocked, which prevents sales without stock during the update time. The value applies to all products, so check whether any of them would stop being listed because of their current stock. For more details, see [Minimum stock control for integrations](/en/docs/tutorials/minimum-stock-control-for-integrations).
- **Name for the type of freight:** name of the delivery type registered on the Amazon platform. This name is in `Shipping settings`, on the **Shipping templates** tab, below the *Amazon default template* box.
- **Default Zip Code:** ZIP code of your choice to enable the stock and SLA reservation feature for pending orders. With it, Amazon orders with `Pending` status reserve stock on VTEX to prevent stockouts when the order is approved on Amazon. If the order is canceled on Amazon, the reservation on VTEX is released.
- **Send variation theme (size/color):** currently, it is not possible to send consolidated SKUs to Amazon. Use this option only for Office stores, which must select `ON`.
- **Send price to Amazon:** with `ON`, the integration sends VTEX prices to Amazon. With `OFF`, prices are not sent and can be managed in the Amazon system. If prices are sent through the integration, they overwrite the prices defined on Amazon.
- **Send Kit\*:** with `OFF`, SKUs [registered as bundles](/en/docs/tutorials/bundle-registration) are not sent to Amazon. With `ON`, all items in the sales channel are sent, including bundles. You can change this setting at any time without affecting SKUs already sent. For example, changing from `ON` to `OFF` does not remove or change SKUs previously sent.

> ℹ️ With `OFF`, attempts to send SKUs registered as bundles result in the warning "the connector is configured not to send Bundle-type SKUs". You can see this message in the VTEX Admin, in **Marketplace > Connections > Products**, by clicking the SKU.

- **Notify by email if an error occurs in an order:** email address of the technical contact. If an order integration error occurs, a message is sent to this address.
- **What tracking information should I send to Amazon?** defines whether VTEX sends Amazon the `Tracking number` or the `Tracking URL` of orders.
- **Import FBA Classic / FBA Onsite / DBA orders:** define whether orders of each modality (Fulfillment by Amazon Classic, Fulfillment by Amazon Onsite, and Delivery By Amazon) are imported into VTEX.
- **Dock ID** and **DBA label format:** complementary fields for the modalities above. The label format can be `PDF` or `ZPL`.
- **Default lead time (Business Days)\*:** default lead time, in business days, used by the integration.
- **Enable Smart Connect** and **Smart Connect node ID:** fields used to enable and identify Smart Connect in the integration.

> ℹ️ If the configuration is successful, the integrated SKU code appears in the VTEX Admin with the letter "p" at the end, following Amazon's standard. Example: SKU 13737p.
> This happens because the letter "p" works as the identifier of a product submission. The SKU is only integrated if the product is also integrated. This is expected behavior in the Amazon integration process.
