---
title: 'Story ads in VTEX Ads'
createdAt: 2026-12-17T00:00:00.000Z
updatedAt: 2026-12-17T00:00:00.000Z
contentType: tutorial
productTeam: Ads
slugEN: vtex-ads-story-ads
locale: en
---

**Story** ads in **[VTEX Ads](/en/docs/tracks/retail-media)** are vertical videos in 9:16 format that appear in a carousel in the publisher's store. Each video can take the customer to a product in the store or to an advertiser's link.

> ℹ️ The **Story** format is available in Early Access (Open Beta) in Brazil and other Latin American countries. The format is disabled by default.

In the default carousel, only the highlighted card plays the video. The other cards show the video covers.

![Storefront carousel with three vertical cards, a tablet video highlighted in the center, and arrows on the sides to navigate between ads.](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/retail-media/anuncios-story-no-vtex-ads_1.png)

When the customer selects the highlighted card on a large screen, a mini player opens, and the customer can expand it. On smaller screens, the video opens directly in the expanded player.

The [publisher and the advertiser](/en/docs/tutorials/vtex-ads-campaign-models-and-roles) take part in different stages. The publisher enables the format, authorizes advertisers, and integrates the carousel into the store. The advertiser creates the campaign and submits it for the publisher's review.

## Enabling the format and authorizing advertisers

If you're a publisher, follow these steps:

1. [Open a ticket with **VTEX Support**](/en/docs/tutorials/opening-tickets-to-vtex-support) and request that the **Story** format be enabled for your store. If you manage an ad network, submit a single request for the entire network.
2. After the format is enabled, go to the [**VTEX Ads** platform](https://app.ads.vtex.com/) and, in **Settings > Ad types**, select **Story**.
3. In **Settings > Advertisers**, add **Story** to the ad types of each advertiser you want to authorize.

## Integrating the carousel into the store

Enabling the format in **VTEX Ads** doesn't display the carousel in the store. To display it, ask your development team to [integrate the carousel into the storefront](#learn-more). Define the following with the team:

- **Display location:** Choose where the carousel will appear and give that space a name (placement) in the integration. [Registering the placement in **VTEX Ads**](https://app.ads.vtex.com/retail-media/placements) is optional and lets you track performance by display location. Currently, all **Story** placements in the store receive the same ads.
- **Number of ads:** Define in the integration how many **Stories** the carousel should request. If fewer **Stories** are available than the number requested, the carousel will display fewer ads.

## Creating a Story campaign

If you're an advertiser, confirm with the publisher that they've already authorized the format for your account. Each campaign includes a single **Story**. Prepare the following files:

| File | Requirements |
| :---- | :---- |
| **Video** | Vertical MP4, 9:16 aspect ratio, 1080 × 1920 pixel resolution, H.264 codec, and up to 60 seconds long, with or without sound. |
| **Cover** | JPG image of 1080 × 1920 pixels. The card displays the cover until playback starts. |

With the files ready, follow these steps:

1. In **VTEX Ads**, go to **Create campaign** and select **Story** in **Campaign type**.
2. In **Story media and destination**, upload the video and the cover.
3. Choose the ad destination:
   - **Product:** Select the product you want to advertise. The customer can go to the product page or add the product to the cart from the player if the store offers this option and the SKU is available.
   - **Destination link:** Enter the link and define the call-to-action text. This text appears on the card and player button. Without the text, the button doesn't appear. In **Products for attribution**, click `Add` and select the products whose sales **VTEX Ads** should attribute to the ad. This list is optional, but without it, the link ad doesn't generate conversions.
4. Submit the campaign for [publisher approval](/en/docs/tutorials/vtex-ads-campaign-and-creative-approval).

> ⚠️ Check the video, cover, destination, and products for attribution before submitting the campaign. After submission, you can't change these items.

In the following example, the `Shop now` button opens the link defined by the advertiser.

![Expanded player over the store, with the Shop now button at the bottom of the video and arrows to navigate between Stories.](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/retail-media/anuncios-story-no-vtex-ads_2.png)

## Reviewing the campaign

If you're a publisher, go to **Campaign review** in **VTEX Ads** and follow the procedure for [reviewing and approving campaigns and creatives](/en/docs/tutorials/vtex-ads-review-and-approve-campaigns-and-creatives). The **Story** campaign can only go live after your approval.

## Understanding metrics and billing

**VTEX Ads** charges **Story** ads by **CPM** (cost per mille). Only **impressions** are charged. The platform also records **views** and **clicks** at no additional cost. To learn when the platform records each event, see [**Story** ad metrics and billing](/en/docs/tutorials/vtex-ads-metrics-and-attribution#story-ad-metrics-and-billing).

**Conversions** come from the conversion tracking integration the store already uses. To understand how the platform attributes sales to ads, see the [**VTEX Ads** attribution model](/en/docs/tutorials/vtex-ads-metrics-and-attribution#attribution-model).

## Learn more

See the **Developer Portal** guide that fits your store's implementation:

- [**VTEX Ads Stories** package](https://developers.vtex.com/docs/guides/vtex-ads-stories-package-quickstart)
- [Custom integration with the **VTEX Ads** API](https://developers.vtex.com/docs/guides/integrating-story-ads)
- [Plugin for **FastStore**](https://developers.vtex.com/docs/guides/faststore/storefront-features-implementing-vtex-ads-stories-in-faststore)
- [App for **VTEX IO**](https://developers.vtex.com/docs/apps/vtex.vtex-ads)
