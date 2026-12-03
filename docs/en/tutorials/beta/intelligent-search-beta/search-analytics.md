---
title: 'Search Analytics (Beta)'
createdAt:  2026-08-26T00:00:00.000Z
updatedAt:  2026-08-26T00:00:00.000Z
contentType:  tutorial
productTeam:  Marketing & Merchandising
slugEN:  search-analytics
locale:  en
subcategoryId: 23WdCYqmn2V2Z7SDlc14DF
---

> ℹ️ This article covers the new version of the Search Analytics page. For more information about the previous version, see [Intelligent Search - Analytics](https://help.vtex.com/en/docs/tutorials/intelligent-search-analytics).

> ℹ️ This feature is in closed beta and only available to selected clients. If you're interested in implementing it in the future, contact our [Support team](https://support.vtex.com/hc/en-us).

The **Search Analytics** page in VTEX Intelligent Search organizes your store's search data, providing visibility into search performance so you can make improvements, such as creating redirects or adding synonyms.

You can access it in the VTEX Admin, under _Storefront > Intelligent Search > Search Analytics_.

## What's new on the page

> ℹ️ The **Search Analytics** page has been redesigned. Some metrics are calculated differently from the previous version, so the numbers may not be comparable with those from periods before the change.

The differences between the versions are detailed below:

- **New data visualization experience:** New charts, filters, and ways to analyze data. Learn more in [General metrics](#general-metrics) and [Filtering information](#filtering-information).
- **Event collection:** Search events are now collected by [Activity Flow](https://developers.vtex.com/docs/guides/activity-flow). Headless stores and apps need to implement search event tracking via Activity Flow so that metrics reflect buyer behavior in those channels. See [Requirements](#requirements) for more details. Events on the `myvtex` domain aren't included in the metrics.

  > ⚠️ Implementing tracking via Activity Flow doesn't activate the new page automatically. Events collected via Activity Flow only appear on the new **Search Analytics** page, not on the [previous version](https://help.vtex.com/en/docs/tutorials/intelligent-search-analytics). To activate the new page, contact support.

  In stores running on the most recent versions of [Store Framework](https://developers.vtex.com/docs/guides/store-framework) or [FastStore](https://developers.vtex.com/docs/guides/faststore) that use native components, event collection happens automatically.

- **Click-through rate:** Now considers unique searches and clicks per session. Previously, each filter or sort change, or each pagination change, was counted as a new search for the same term.

## Requirements

To use the new **Search Analytics** page, you'll need to:

- Have [Intelligent Search](https://help.vtex.com/docs/tutorials/intelligent-search-overview) activated in the store.
- In headless stores or mobile apps (Flutter or React Native), have search event tracking configured via [Activity Flow](https://developers.vtex.com/docs/guides/activity-flow). See the guides [Tracking search analytics events in headless web stores](https://developers.vtex.com/docs/guides/tracking-search-analytics-events-in-headless-web-stores) and [Tracking search analytics events in mobile apps](https://developers.vtex.com/docs/guides/tracking-search-analytics-events-in-mobile-apps). Without this configuration, the displayed metrics may not account for buyer behavior across all channels.
- Ask [support](https://support.vtex.com/hc/en-us/) to activate the new page.

## General metrics

The top section of the page shows the aggregated performance of searches made in the store. Data varies according to the [period selected for analysis and comparison](#selecting-the-analysis-period) and the [defined filters](#filtering-information).

The continuous line represents the currently selected period, while the dotted line represents the comparison period.

![general-metrics-gif](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/beta/intelligent-search-beta/analytics-da-busca_1.gif)

Click each metric to view its corresponding chart. The chart shows the evolution of the selected metric over the period. Hover over a specific date on the chart to view the corresponding data.

To choose a different metric to display in the card and chart, hover over a metric and click **Change**, then select the metric you want to view. This selection also updates the columns displayed in the [searched terms table](#metrics-per-searched-term) below.

The information displayed is:

|          **Metric**          |                                                                                     **Description**                                                                                    |                                                                         **Includes**                                                                        |                                                                     **Doesn't include**                                                                     |
| :--------------------------: | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: | :---------------------------------------------------------------------------------------------------------------------------------------------------------: | :---------------------------------------------------------------------------------------------------------------------------------------------------------: |
|      **Conversion rate**     |                               Percentage of unique searches that resulted in a completed purchase. Calculated as (total orders ÷ unique searches) × 100.                               | Search for _sneakers_, followed by a click on "Mens sneakers" on the product listing page (PLP) and a completed purchase. Counts as **1** converted search. |                                           Purchase made through category browsing, without going through a search.                                          |
|  **Average click position**  |                           Average position of products clicked in the results list, weighted by the number of clicks (sum of click positions ÷ total clicks).                          |                  Search for _sneakers_ with a click on the product at position 1 and on the product at position 4. The average is **2.5**.                  |                                         Click on a campaign banner displayed above the results list. Not a position.                                        |
| **Click-through rate (CTR)** | Percentage of unique searches that resulted in at least one click on a product on the product listing page. Calculated as (unique searches with clicks ÷ total unique searches) × 100. |         Search for _sneakers_, apply a size filter, and click two products in the same session. Counts as **1** search and **1** search with click.         | Search for _sneakers_, apply the size filter, and sort by lowest price, without clicking any product. Counts as **1** search and **0** searches with click. |
|       **Total revenue**      |            Sum of the prices of products added to the cart from a click on a search result during the session. Each revenue entry is attributed to the initial search term.            |                  Search for _sneakers_, click on a product at 199 USD, and add it to the cart. Counts **199 USD** for the term _sneakers_.                  |                  Sock for 30 USD that was already in the cart before the search, with no click on a search result. Not included in revenue.                 |
|      **Total searches**      |                                                                     Count of unique search terms per buyer session.                                                                    |                            Search for _sneakers_ and, in the same session, search for _running sneakers_. Counts **2** searches.                            |                            Search for _sneakers_ followed by a size filter and sorting in the same session. Counts **1** search.                            |
|          **Clicks**          |                                                          Total number of clicks on products made on the product listing page.                                                          |                       Search for _sneakers_ with a click on product A and then on product B in the same session. Counts **2** clicks.                       |                                    Click on a campaign banner displayed on the product listing page. Not a product click.                                   |
|       **Unique clicks**      |      Count of unique searches that resulted in at least one click on a product on the product listing page. This is the numerator used in the **Click-through rate** calculation.      |                              Search for _sneakers_ with two clicks on products in the same session. Counts **1** unique click.                              |        Search for _sneakers_ with one click, followed by a search for _running sneakers_ with one click. Counts **2** unique clicks, one per search.        |
|          **Orders**          |                                             Count of unique orders that contain at least one item added from a search product listing page.                                            |                                      Order with two sneakers added from the search for _sneakers_. Counts **1** order.                                      |                                        Order placed with only items added through category browsing or the home page.                                       |

> ℹ️ When considering more than one day in the analysis period, the **Conversion rate**, the **Click-through rate**, and the **Average click position** are recalculated from the sum of the period values (orders, clicks, and searches), not from the simple average of daily values. When there aren't enough searches or clicks in the selected period, these metrics are displayed as _**-**_.

## Metrics per searched term

An order's value is attributed to the last term searched by the buyer. The table shows the individual performance of each term searched in the store. Data varies based on the [selected period](#selecting-the-analysis-period) and the [defined filters](#filtering-information).

![metrics-by-term](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/beta/intelligent-search-beta/analytics-da-busca_2.png)

The page displays the following information about each searched term in a table:

|                                                                  **Column**                                                                 |                                                                   **Description**                                                                   |
| :-----------------------------------------------------------------------------------------------------------------------------------------: | :-------------------------------------------------------------------------------------------------------------------------------------------------: |
|                                                                 Search term                                                                 |                                                             Term searched by the buyer.                                                             |
| Conversion rate, Average click position, Click-through rate, Total revenue, Total searches, Total clicks, Total unique clicks, Total orders | The same metrics as [General metrics](#general-metrics), displayed by searched term. The displayed columns follow the selection made in **Change**. |

By default, the table is sorted by **Total searches**, even when that column isn't being displayed. You can sort by any other displayed metric, with one sort criterion at a time. To do this, click the column name.

Use the search field to find a specific term. The search covers all pages in the table, not just the loaded rows. The table loads 30 rows at a time, and more rows are loaded automatically as you scroll down the page.

You can select and copy data from the table.

Hover over a trend indicator to view the exact dates for the current period and the comparison period.

## Selecting the analysis period

Data updates every hour. To set the analysis period for the page, follow the instructions below:

1. Click the period defined in the top right corner of the page.
2. Choose one of the available options:
    - **Today:** Considers the start at 00:00 of the current day, not the last 24 hours.
    - **Yesterday**
    - **Last 7 days**
    - **Last 28 days**
    - Custom dates in the **Current** and **Comparison** fields
3. Click `Apply`.

You can manually change the comparison period by entering a different date in the **Comparison** field. In this case, only the duration of the period needs to be the same. You can freely adjust the date range.

If not changed, the comparison period will automatically be set to the immediately preceding equivalent period. Example: When you select **Last 7 days**, the comparison will be made with the 7 days prior to the selected period if you don't specify another date range.

When the selected period is short enough, the chart's X axis displays hours instead of days.

![select-period](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/beta/intelligent-search-beta/analytics-da-busca_3.gif)

## Filtering information

You can filter the data displayed on the page by the following criteria:

|  **Filter** |             **Options**            |
| :---------: | :--------------------------------: |
|   **Type**  |  With results or Without results.  |
|  **Device** |     Mobile, Tablet, or Desktop.    |
| **Element** |       Search or Autocomplete.      |
|  **Locale** | Languages configured in the store. |

To apply filters to the page, follow the steps below:

1. Click `Filter` at the top right of the page.
2. Click the desired filter (**Type**, **Device**, **Element**, or **Locale**).
3. Select the desired option.
4. Click `Apply`.

You can combine the available filters.

To remove a filter, repeat steps 1 and 2 and click `Clear`.

![filter-information](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/beta/intelligent-search-beta/analytics-da-busca_4.gif)

## Troubleshooting

If the data doesn't appear or seems incorrect, check the scenarios below.

|                            **Scenario**                            |                                                                                              **What to do**                                                                                             |
| :----------------------------------------------------------------: | :-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: |
|        No data available for the selected period and filters       |       Check that event tracking via [Activity Flow](https://developers.vtex.com/docs/guides/activity-flow) is configured. For headless stores and apps, see the [tracking guides](#requirements).       |
|                     Some numbers seem outdated                     |                                             Data may be temporarily delayed. Normal behavior will be restored shortly. Wait and check the page again later.                                             |
| The data doesn't include a store channel, such as headless or apps | Metrics may not reflect buyer behavior in this channel. Check if the channel sends events to [Activity Flow](https://developers.vtex.com/docs/guides/activity-flow). See [Requirements](#requirements). |
|        I implemented Activity Flow, but I don't see the data       |               Check if the new page has been activated for your store. The previous version doesn't display [Activity Flow](https://developers.vtex.com/docs/guides/activity-flow) events.              |

## Learn more

- [Intelligent Search](https://help.vtex.com/docs/tutorials/intelligent-search-overview)
- [Tracking search analytics events in headless web stores](https://developers.vtex.com/docs/guides/tracking-search-analytics-events-in-headless-web-stores)
- [Tracking search analytics events in mobile apps](https://developers.vtex.com/docs/guides/tracking-search-analytics-events-in-mobile-apps)
