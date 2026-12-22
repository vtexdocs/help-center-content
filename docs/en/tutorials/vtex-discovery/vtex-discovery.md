---
title: 'VTEX Discovery'
createdAt: 2026-12-03T19:45:08.000Z
updatedAt: 2026-12-17T12:20:26.000Z
contentType: tutorial
productTeam: Intelligent Search
slugEN: vtex-discovery
locale: en
hidden: true
---

VTEX Discovery is the set of VTEX solutions that helps your customers find products in your store. It brings together features from [**Intelligent Search**](https://help.vtex.com/en/docs/tutorials/intelligent-search-overview), [**Product recommendations**](https://help.vtex.com/en/docs/tutorials/product-recommendations-beta), and [**Ads**](https://help.vtex.com/en/docs/tracks/vtex-ads-first-steps), and is available in two plans: **Discovery Pro** and **Discovery Max**.

In this article, you'll find what each plan includes and links to the documentation for each feature.

> ⚠️ VTEX Discovery is available only for selected accounts. Additional fees apply. If you're interested in subscribing, visit the [VTEX Discovery page](https://www.vtex.com/en-us/products/discovery).

## Discovery Pro

Discovery Pro includes the following features:

| Feature | Description | Learn more |
| :-- | :-- | :-- |
| Semantic search | Search that considers the meaning of the customer's query, not just the words typed. | [Semantic search](https://help.vtex.com/en/docs/tutorials/intelligent-search-semantic-search) |
| Purchase Signal Reranking | Reranks semantic search results based on purchase signals. | [Purchase Signal Reranking](https://help.vtex.com/en/docs/tutorials/intelligent-search-semantic-search#purchase-signal-reranking) |
| Search Monitoring Agent | Agent that monitors the store's search performance and generates insights on improvement opportunities. | [Search Monitoring Agent](https://help.vtex.com/en/docs/tutorials/search-agents#search-monitoring-agent) |
| Search Delivery Filters | Delivery filters in search results. | [Delivery Promise](https://developers.vtex.com/docs/guides/delivery-promise), [Search Delivery Filters](https://developers.vtex.com/docs/guides/search-delivery-filters), [Search Delivery Filters headless](https://developers.vtex.com/docs/guides/search-delivery-filters-headless) |
| VTEX Ads | Monetize your discovery journey. Adding it does not cost extra on the Discovery plan, but VTEX Ads is billed separately. | [VTEX Ads](https://help.vtex.com/en/docs/tracks/vtex-ads-first-steps) |

## Discovery Max

Discovery Max includes everything in Discovery Pro plus the following features:

| Feature                 | Description                                                                                                           | Learn more                                                                                                                                                                                                                                                              |
| :---------------------- | :-------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Search Optimizer Agent  | Agent that helps optimize store search settings and rules, improving the relevance of the results shown to customers. | [Search Optimizer Agent](https://help.vtex.com/en/docs/tutorials/search-agents#search-optimizer-agent)                                                                                                                                                                  |
| Product recommendations | Personalized product shelves for each customer.                                                                       | [Product recommendations](https://help.vtex.com/en/docs/tutorials/product-recommendations-beta), [Recommendation Shelf (FastStore)](https://developers.vtex.com/docs/guides/faststore/storefront-features-displaying-product-recommendations-with-recommendation-shelf) |

## Subscribe to VTEX Discovery

To purchase VTEX Discovery, access the VTEX Admin and go to **Storefront > VTEX Discovery > Subscription**.

![VTEX Discovery home page in the Admin](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/en/tutorials/vtex-discovery/vtex-discovery_1.png)

Click each card to see a brief explanation of the feature. Then, click `View plans` to open the subscription page.

On the subscription page, follow these steps:

1. Choose the plan that fits your store: **Discovery Pro** or **Discovery Max**.
2. Enter your monthly search and session volumes, in millions. Based on this data, the page displays the plan price.
3. (Optional) Select **Add VTEX Ads** to generate revenue with ads in search and shelves. Selecting it adds no cost to the Discovery plan, but VTEX Ads is billed separately, per click (CPC), per thousand impressions (CPM), or per day, depending on the model you choose. Values vary by retailer, category, positioning, and demand. Learn more in the [VTEX Ads: First steps](https://help.vtex.com/en/docs/tracks/vtex-ads-first-steps) track.
4. Click `Review and subscribe`.
5. Click `Subscribe to Discovery Pro` or `Subscribe to Discovery Max`, depending on the plan you chose, to confirm the purchase.
6. Answer the quick questions about your store. Questions marked with * are required: where you heard about VTEX Discovery, your store's architecture (Store Framework, FastStore, or Headless), and whether Activity Flow is configured. The other questions are optional.
7. Click `Continue`.

![VTEX Discovery subscription page with the plans and onboarding](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/en/tutorials/vtex-discovery/vtex-discovery_2.png)

![VTEX Discovery review screen with the plan, volumes, and contract](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/en/tutorials/vtex-discovery/vtex-discovery_3.png)

To ask questions before subscribing, click **Contact Sales** in the top-right corner of the subscription page.

### Onboarding

After you subscribe, onboarding follows three phases:

- **Today:** You subscribe to the plan and receive a confirmation email with the first steps. The configuration checklist is available on the VTEX Discovery page. The VTEX team contacts you to set up your products.
- **First 60 days:** The plan has no charges. You use the plan with support from the VTEX team. To cancel during this period, submit a request on the VTEX Discovery page. Nothing is charged.
- **After 60 days:** The plan starts, with an annual contract. Pricing conditions follow the selected plan.

Billing, cancellation, and renewal details are available in the VTEX Terms and Conditions, in the footer of the subscription page.

### Configure VTEX Discovery

After you subscribe, open the configuration checklist on the VTEX Discovery page. First, choose your store's architecture: [Store Framework](https://developers.vtex.com/docs/guides/store-framework), [FastStore](https://developers.vtex.com/docs/guides/faststore), or [Headless](https://developers.vtex.com/docs/guides/store-architecture). Then complete the steps in each track (Search, Delivery filters, and Personalization) and mark each one as done. Some steps are done by VTEX, and others by your team.

#### Search

| Action | Description | Owner | Learn more |
| :-- | :-- | :-- | :-- |
| **Activate AI semantic search** | VTEX enables semantic search for part of your traffic and expands it after reviewing the results with you. | VTEX | [Semantic search](https://help.vtex.com/en/docs/tutorials/intelligent-search-semantic-search) |
| **Record search impressions and clicks** | Check that your store's search components are on the latest version. If they are customized, send these events. | Your team | [How to track search events](https://developers.vtex.com/docs/guides/tracking-search-analytics-events-in-headless-web-stores) |
| **Set relevance rules** | In **Storefront > Intelligent Search**, define how much discounts, new arrivals, best sellers, popularity, and promotions weigh in the ranking. | Your team | [Relevance rules](https://help.vtex.com/en/docs/tutorials/relevance-rules) |

#### Delivery filters

| Action | Description | Owner | Learn more |
| :-- | :-- | :-- | :-- |
| **Activate Delivery Promise** | If your store doesn't have it yet, activate it in **Storefront > Delivery Promise** and set it up in your storefront. If it's already in production, just mark this step as done. | Your team | [Activating Delivery Promise](https://help.vtex.com/en/docs/tutorials/activate-delivery-promise), [Delivery Promise components](https://developers.vtex.com/docs/guides/setting-up-delivery-promise-components) |
| **Filter block in your theme** | Add the `filter-navigator.v3` block to the search layouts and enable `showDeliveryPromiseFacets`. Before that, create your Delivery Options in **Storefront > Intelligent Search**. | Your team | [Delivery Options](https://help.vtex.com/en/docs/tutorials/delivery-options), [Search delivery filters](https://developers.vtex.com/docs/guides/search-delivery-filters) |

#### Personalization

Available only on Discovery Max.

| Action | Description | Owner | Learn more |
| :-- | :-- | :-- | :-- |
| **Model training** | VTEX prepares your account's recommendations environment, syncs your catalog, and trains the models once shopper data starts coming in. | VTEX | — |
| **Recommendation lists** | In **Storefront > Recommendations**, create a list for each place where a shelf will appear. Choose the strategy, set filters, boosts, and A/B tests, and copy each list's ID. | Your team | [Creating recommendation lists](https://help.vtex.com/en/docs/tutorials/creating-recommendation-lists), [Product recommendations](https://help.vtex.com/en/docs/tutorials/product-recommendations-beta) |
| **Recommendation Shelf** | Add the app to your theme and place the block on the home page, product list, product page, and minicart, each with your list's ID. | Your team | [Recommendation Shelf app](https://developers.vtex.com/docs/apps/vtex.recommendation-shelf) |

### Manage subscription

On the VTEX Discovery page, the **Your plan** section shows your current subscription details:

- The plan name.
- The date when billing starts and the monthly price, with an estimate based on your search volumes.
- The grace period, during which nothing is charged.
- The contract type, the signing date, and a link to the Terms and Conditions.
- The features included in the plan and whether VTEX Ads is included.

#### Upgrade your plan

To change to another plan, follow the steps below.

1. Click `Update plan`.
2. Review the information and click `Switch to` the plan you want, for example, `Switch to Discovery Max`.

The new plan takes effect from the moment you confirm. Billing starts on the date shown on the screen, at the new plan's price.

#### Cancel your subscription

To end your subscription, follow the steps below.

1. Click `Cancel subscription`.
2. Fill in the requested information. The reason and comments are optional.
3. Click **Contact Sales**. The sales team will contact you to end your subscription.
