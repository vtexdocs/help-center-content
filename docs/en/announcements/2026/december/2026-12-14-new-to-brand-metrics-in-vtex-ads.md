---
title: 'VTEX Ads: New to Brand (NTB) metrics'
createdAt: 2026-12-14T00:00:00.000Z
updatedAt: 2026-12-14T00:00:00.000Z
contentType: updates
productTeam: Ads
slugEN: 2026-12-14-new-to-brand-metrics-in-vtex-ads
locale: en
announcementSynopsisEN: 'VTEX Ads now displays, in open beta, four New to Brand (NTB) metrics that show how many buyers attributed to campaigns bought from the brand for the first time.'
tags:
  - New feature
  - VTEX Ads
---

**VTEX Ads** dashboards now display [**New to Brand (NTB)**](/en/docs/tutorials/vtex-ads-new-to-brand-metrics) metrics. The feature is in open beta and is exclusive to advertiser accounts.

## What has changed?

**NTB** metrics show how many of the buyers attributed to your campaigns bought products from your brand for the first time and how much revenue those buyers generated. With them, you can separate acquiring new buyers from repeat purchases by buyers who already knew the brand.

There are four new metrics:

- **Monthly NTB**
- **% Monthly NTB**
- **Monthly NTB Revenue**
- **% Monthly NTB Revenue**

The [lookback window](/en/docs/tutorials/vtex-ads-new-to-brand-metrics#lookback-window) is the purchase history period that the platform checks to decide whether a buyer is new to the brand. You can choose between three-, six-, or 12-month windows, depending on the purchase frequency of your category. The default window is 12 months.

**NTB** metrics appear as optional cards and as columns in the **Publishers**, **Campaigns**, and **Ads** tabs. In the **Publishers** tab, **NTB** cards appear in two versions: **All sources**, which considers all purchases of the brand, and **Via campaigns**, which considers only purchases attributed to ads. In the **Campaigns** and **Ads** tabs, the cards show only the **Via campaigns** version.

**NTB** metrics are updated once a day with the previous day's data.

## What needs to be done?

Unlike other **VTEX Ads** metrics, **NTB** doesn't display data before an initial setup.

To start tracking the metrics, follow these steps:

1. To enable them on your account, contact the **VTEX Ads** team.
2. Map your products and brands in the **Product catalog**, following the article [Map products and brands in the VTEX Ads catalog](/en/docs/tutorials/map-products-and-brands-in-vtex-ads-catalog).
3. Check the lookback window in use (12 months by default) in the `NTB Lookback` indicator and adjust it if necessary.

Changes to brands and products take effect in the next daily calculation. In campaign and ad rows and in **Via campaigns** values, mapped products only generate **NTB** metrics if they're in active campaigns.

> ℹ️ **NTB** metrics use a fixed 30-day measurement window up to the selected end date, regardless of the period filtered in the dashboard. Because of this, for periods shorter than 30 days, **Monthly NTB** may be higher than **Conversions**.

## Learn more

- [New to Brand (NTB) metrics in VTEX Ads](/en/docs/tutorials/vtex-ads-new-to-brand-metrics)
- [Map products and brands in the VTEX Ads catalog](/en/docs/tutorials/map-products-and-brands-in-vtex-ads-catalog)
- [VTEX Ads metrics and attribution](/en/docs/tutorials/vtex-ads-metrics-and-attribution)
