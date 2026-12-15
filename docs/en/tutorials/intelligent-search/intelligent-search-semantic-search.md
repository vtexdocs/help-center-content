---
title: 'Intelligent Search: Semantic search'
id: 366JCdaoDVz8V3FFZZ2fUD
status: PUBLISHED
createdAt: 2025-06-13T14:11:56.694Z
updatedAt: 2026-11-30T14:58:39.000Z
publishedAt: 2025-10-29T21:46:04.706Z
firstPublishedAt: 2025-06-13T14:15:17.126Z
contentType: tutorial
productTeam: Marketing & Merchandising
author: 1malnhMX0vPThsaJaZMYm2
slugEN: intelligent-search-semantic-search
legacySlug: intelligent-search-hybrid-search-beta
locale: en
subcategoryId: 23WdCYqmn2V2Z7SDlc14DF
---

> ℹ️ This feature is in early access, which means only selected customers have access to it at this time. If you're a VTEX client and want to adopt Semantic search for your business, contact [Commercial Support](https://help.vtex.com/en/docs/tracks/commercial-support). Additional fees may apply. If you're not a VTEX client but are interested in this solution, complete our [contact form](https://vtex.com/en-us/contact/).

Intelligent Search combines the precision of lexical techniques with the intelligence of Semantic search models to provide a relevant and seamless experience that aligns with user intent.

This strategy improves product discovery, increases conversions, and reduces friction in interactions, especially in large, varied catalogs.

## Key concepts

Intelligent Search combines two key concepts:

* **Lexical search**: Based on direct keyword matching.
* **Semantic search**: Focused on interpreting the meaning and intent behind the query.

Learn more about each one below.

### Lexical search

The lexical layer of search works by directly matching the query terms against the data indexed in the catalog, such as product name, description, technical attributes, and others. This approach works well when customers use exact keywords or search by product codes.

**Example:**

* **Query:** `Nike Air Max 90 sneakers`

  * Lexical search returns exactly the products with that name in the catalog.

### Semantic search

The semantic layer, based on **Natural Language Processing (NLP)** and **machine learning models**, interprets the meaning of words and the context in which they are used. It recognizes synonyms, relates similar terms, and identifies the customer's intent even when the query doesn't mention exact words found in the catalog.

**Example:**

* **Query**: `running shoes for a marathon`

  * Semantic search understands that the user is looking for shoes focused on long-distance performance, and prioritizes products designed for endurance running, even if they don't use "marathon" in the description.

* **Query**: `workout clothes for cold weather`

  * **Lexical**: May not find a direct match for "workout clothes for cold weather".
  * **Semantic**: Understands that the user is looking for sportswear with thermal protection, and prioritizes items such as thermal pants and long-sleeve tops.

## Intelligent Search approach

Intelligent Search dynamically combines these two strategies. The platform uses semantic models trained for the retail context and complements this interpretation with the consolidated lexical structure of Intelligent Search.

This model considers:

* Structured catalog fields (lexical)
* Relationships between terms and synonyms (semantic)
* Search context and user behavior
* Statistical relevance and machine learning

The result is a search system that delivers results better aligned with what consumers actually want to find, even when they use natural or ambiguous language.

Example: an electronics ecommerce store receives both specific searches for "SSD A400 480GB" (a case where lexical search is ideal) and queries such as "best storage for games" (a case where semantic search is better). Intelligent Search handles both queries efficiently.

In practice, if a customer types "16GB memory", for example, the lexical part identifies the exact capacity (16GB), while the semantic component understands that "memory" can refer to both RAM and memory cards, presenting both categories with priority given to the most relevant products based on the user's previous behavior.

### Purchase Signal Reranking (PSR)

Semantic Search benefits from the store's purchase history. Purchase Signal Reranking (PSR) identifies, for each product, the search terms that most generated orders, and builds a base of terms associated with that product from them.

This base is used as input for the Semantic Search model and directly affects its score: a product that is usually purchased after a certain search tends to have a higher score for that search.

PSR is standard in all stores with Semantic Search, requires no activation or configuration, and does not compete with standard [relevance rules](https://help.vtex.com/en/docs/tutorials/relevance-rules).

#### Requirements

To feed this base, the store must send search events to [Activity Flow](https://developers.vtex.com/docs/guides/activity-flow). The required actions depend on the storefront technology used:

| Situation | What to do |
| :---- | :---- |
| Store with [Store Framework](https://help.vtex.com/en/docs/tracks/frontend#store-framework) and native components | Nothing. The events are already sent automatically. To implement search components in Store Framework stores, see [Implementing search on the storefront](https://help.vtex.com/en/docs/tracks/implementing-the-search-in-your-store-frontend). |
| Store with [FastStore](https://help.vtex.com/en/docs/tracks/frontend#faststore) version 3.90.0 or later | Nothing. The events are already sent automatically. To implement search components in FastStore stores, see [Implementing search features](https://developers.vtex.com/docs/guides/faststore/storefront-features-implementing-search-features). |
| Store with [FastStore](https://help.vtex.com/en/docs/tracks/frontend#faststore) version earlier than 3.90.0 | Update the store to version 3.90.0 or later. |
| Headless store | [Install Activity Flow in headless stores](https://developers.vtex.com/docs/guides/installing-activity-flow-in-headless-stores) and send the search events. New integrations must use [Intelligent Search API v1](https://developers.vtex.com/docs/api-reference/intelligent-search-api-v1). Confirm the installation and that search events are working by following the validation step in the [Installing Activity Flow in headless stores](https://developers.vtex.com/docs/guides/installing-activity-flow-in-headless-stores) guide. |
| Mobile app | [Install Activity Flow in mobile apps](https://developers.vtex.com/docs/guides/installing-activity-flow-in-mobile-apps) and send the search events. |

## Advantages

The main advantages of this solution for the customer experience and store performance are:

* **Increased conversion:** Delivering more relevant results reduces the time it takes to find a product, which can speed up purchase decisions.
* **Natural language understanding:** Customers can search the way they speak: with full questions, vague terms, or informal language. For example, a customer can search `what is the best trail running shoe?`, and the search understands they're looking for shoes with specific features, such as a lugged sole and water resistance.
* **Support for complex discovery cases:** Ideal for catalogs with products that have more subjective descriptions (for example: fashion, beauty, home decor), where the exact attribute may not be explicitly present, but the user's intent can be inferred.

## How to test Semantic search

Before applying Semantic search to all customers in the store, you can test it to compare results with and without this feature. The testing method depends on the store's architecture.

For PSR to influence results during testing, the store must be sending search events to Activity Flow. See the PSR [requirements](#requirements).

### Store Framework stores

For stores that use [Store Framework](https://help.vtex.com/en/docs/tracks/frontend#store-framework), VTEX can create a test workspace and, if necessary, set up an A/B test with VTEX's internal solution to compare results with and without Semantic search. To do so, contact [Support](https://help.vtex.com/en/docs/tutorials/how-does-vtex-support-work).

### Headless or FastStore stores

For Headless stores or those that use [FastStore](https://help.vtex.com/en/docs/tracks/frontend#faststore), Semantic search can be tested by adding a parameter to the URL of the call made to the [Intelligent Search API](https://developers.vtex.com/docs/api-reference/intelligent-search-api-v1#get-/product-search/-facets-), without changing any store configuration.

A *query string* is the part that appears after the `?` symbol at the end of a URL. It's used to send additional information to the server without changing the rest of the address, in the format `parameter=value`. When there is more than one parameter, they are separated by the `&` symbol.

To test Semantic search in a specific call, add the `semanticRatio` parameter to the *query string* of the search URL, in the format `?semanticRatio={weightValue}`. This parameter accepts values between `0` and `1`, which define how the search works:

* `0`: Uses only lexical search. This is also the default behavior when the parameter isn't provided.
* `1`: Uses only Semantic search.
* `0.5`: Combines both models. Any value between `0` and `1` behaves like `0.5`.

**Example:**

* Without Semantic search: `https://{accountName}.vtexcommercestable.com/api/intelligent-search/v1/product-search?query=baby%20formula`
* With Semantic search: `https://{accountName}.vtexcommercestable.com/api/intelligent-search/v1/product-search?query=baby%20formula&semanticRatio=0.5`

Because the parameter is added only to the URL of the test call, it doesn't change the store's configuration or affect other calls. This lets you compare both versions side by side or use this URL in your own A/B testing tool to direct part of the traffic to the version with Semantic search.

### Direct activation in production

You can also activate Semantic search directly for all calls made to the API, without including the `semanticRatio` parameter in each request. This activation must be requested from [Support](https://help.vtex.com/en/docs/tutorials/how-does-vtex-support-work), and since it applies the change to all customers in the production store, it isn't recommended for testing.
