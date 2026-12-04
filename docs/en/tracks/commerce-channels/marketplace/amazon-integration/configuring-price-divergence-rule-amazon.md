---
title: 'Configuring Price Divergence rule'
id: 4iQ0d6wkLzCqhMXBKFWgI7
status: PUBLISHED
createdAt: 2022-01-04T19:43:43.162Z
updatedAt: 2026-12-04T18:30:00.000Z
publishedAt: 2022-01-05T15:47:12.676Z
firstPublishedAt: 2022-01-04T20:33:45.370Z
contentType: trackArticle
productTeam: Channels
slugEN: configuring-price-divergence-rule-amazon
locale: en
trackId: 6sgd4Pagy3wNsWKBvmIFrP
trackSlugEN: amazon-integration-setup
order: 5
---

When using integrations with marketplaces such as Amazon, sometimes there may be a difference between the price set by the seller and the one offered by the marketplace, resulting in orders with prices that are different than expected. This can result in orders with price divergence errors.

In the VTEX Admin, in **Store Settings > Orders > Order Authorization**, you can configure the [Price Divergence rule](/en/docs/tutorials/price-divergence-rule) to manage orders with price divergence. Only users with the Super Admin (Owner) or OMS Full [role](/en/docs/tutorials/roles) can configure this feature, by following the instructions outlined in [Configuring Price Divergence rule](/en/docs/tutorials/configuring-price-divergence-rule).

The Price Divergence rule is composed of one or more authorization rules, each corresponding to a percentage range of the order price. Authorization rules can be configured to automatically deny, automatically approve, or require manual approval of the order.

> ⚠️ Once the price divergence rule is created, it is applied to all marketplaces where you act as a seller. These can be VTEX marketplaces, external marketplaces, [certified connectors (partners)](/en/docs/tutorials/marketplace-strategies-at-vtex#integrating-with-a-certified-connector-partner), and other [native connectors](/en/docs/tutorials/marketplace-strategies-at-vtex#integrating-with-a-native-connector-vtex) besides Amazon.

We recommend that you configure the Price Divergence rule before proceeding to the next step of configuring the Amazon integration. Not following this recommendation does not prevent the integration from being configured; however, orders with divergent prices are held until the Price Divergence rule is created. You can track them in the VTEX Admin by clicking on **Marketplace > Connections > Orders**.

![Order authorization page in the VTEX Admin](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/en/tracks/commerce-channels/marketplace/amazon-integration/configuring-price-divergence-rule-amazon_1.png)

On the **Order authorization** page, use the **Price divergence** card to create the rule. If the rule does not exist yet, the card displays the option to create rules. If it already exists, you can edit or delete it.
