---
title: 'VTEX Ads ad formats'
createdAt: 2026-12-17T00:00:00.000Z
updatedAt: 2026-12-17T00:00:00.000Z
contentType: tutorial
productTeam: Ads
slugEN: vtex-ads-ad-formats
locale: en
---

An ad format defines what the customer sees and what the advertiser needs to provide to create the campaign. **[VTEX Ads](/en/docs/tracks/retail-media)** ad formats, also called ad types, are grouped by channel.

This article compares the ad formats of the onsite and offsite channels. It helps advertisers choose the format for each campaign and publishers decide which formats to offer.

> ℹ️ For the definition of the advertiser and publisher roles mentioned in this article, see [Retail media roles](/en/docs/tracks/retail-media-roles).

## Channels and ad formats

For the definition of each channel, see [Retail media strategies](/en/docs/tracks/retail-media#retail-media-strategies). Each ad format belongs to one of the following channels:

- **Onsite:** The publisher's digital channels, such as website and app. Includes **Sponsored products**, **Banner**, **Video**, **Sponsored brands - Image**, **Sponsored brands - Video**, and **Story**.
- **Offsite:** Websites and apps outside the store that receives the traffic. Includes **Offsite banner**.

## Ad format comparison

The following table compares the ad formats and uses the abbreviations **CPC** (cost per click) and **CPM** (cost per mille, or cost per thousand impressions) in the **Billing** column:

| Ad format | Creative | Billing | Where it appears | Targeting | Approval | Attribution (click / view) | Availability |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| **Sponsored products** | No creative. The ad uses the product data from the catalog. | **CPC** | Homepage, search, category, product page, and brand page | By the customer's browsing context | Doesn't require publisher approval | 7 days / 1 day | Available |
| **Banner** | JPG or PNG image in a size accepted by the publisher, destination URL, and linked products | **CPM** | Homepage, search, category, product page, and brand page | Keywords or categories | Publisher approval | 14 days / 14 days | Available |
| **Video** (video banner) | MP4 video in a size accepted by the publisher and linked products | **CPM** | Same locations as **Banner** | Keywords or categories | Publisher approval | 14 days / 14 days | Available |
| **Sponsored brands - Image** | Logo, title, description, call to action, image, products, and destination URL | **CPM** and **CPC** | Homepage, search, category, and brand page | Keywords or categories | Publisher approval | 14 days / 14 days | Available in [1:1 campaigns](/en/docs/tutorials/vtex-ads-campaign-models-and-roles) |
| **Sponsored brands - Video** | Same elements as **Sponsored brands - Image**, with a video instead of the image | **CPM** and **CPC** | Homepage, search, category, and brand page | Keywords or categories | Publisher approval | 14 days / 14 days | Available in 1:1 campaigns |
| **Story** | 9:16 vertical video and cover image, with fixed specifications | **CPM** | **Story** carousel in the publisher's store | No context-based targeting | Publisher approval | 14 days / 14 days | Early Access (Open Beta) in Brazil and other Latin American countries |
| **Offsite banner** | Banners for external media channels | **CPM** | Partner websites and apps, outside the store that receives the traffic | Defined by the **VTEX Ads** team when creating the campaign | Created and approved by the **VTEX Ads** team | Depends on data capture at the destination retailer | Operated by the **VTEX Ads** team |

When reading the table, consider the following points:

- **Where it appears:** The column indicates the pages where the ad format can be displayed. The spaces on each page that display ads are the placements defined by the publisher. See [Where ads appear](#where-ads-appear).
- **Approval:** In 1:1 campaigns, all ad formats except **Sponsored products** go through [publisher approval](/en/docs/tutorials/vtex-ads-campaign-and-creative-approval) before going live. **Offsite banner** campaigns are created and approved by the **VTEX Ads** team, as described in [**VTEX Ads** offsite campaigns](/en/docs/tutorials/vtex-ads-offsite-campaigns#how-the-campaign-is-created). To learn who approves creatives in each campaign model, see the [role matrix by campaign model](/en/docs/tutorials/vtex-ads-campaign-models-and-roles#role-matrix-by-campaign-model).
- **Attribution:** The values indicate the click and view attribution windows. To understand how they work, see [Attribution window](/en/docs/tutorials/vtex-ads-metrics-and-attribution#attribution-window).
- **Availability:** The availability of an ad format also depends on the publisher's settings. See [Ad formats available in each account](#ad-formats-available-in-each-account).

## Onsite

### Sponsored products

In **Sponsored products**, the advertiser chooses the catalog products they want to advertise and doesn't upload a creative. Each ad corresponds to one SKU, and **VTEX Ads** displays only products with available inventory.

The click attribution window for **Sponsored products** is seven days.

### Banner

In **Banner**, the advertiser uploads a JPG or PNG image in one of the [sizes accepted by the publisher](#media-sizes), sets the destination URL, and targets the campaign by keywords or by categories:

- **Keywords:** In search, the ad is only displayed when the search term exactly matches the registered keyword.
- **Categories:** A campaign targeted by category is also displayed in its subcategories.

The products linked to the ad define which sales are attributed to it. See [Product mapping](/en/docs/tutorials/vtex-ads-metrics-and-attribution#product-mapping).

### Video

**Video** follows the same rules as **Banner**, with an MP4 video instead of the image. By default, the video plays automatically and starts without sound.

### Sponsored brands

A **Sponsored brands** ad combines a brand creative, the logo, and a window display of products. The creative is an image in **Sponsored brands - Image** and a video in **Sponsored brands - Video**. In both formats, the advertiser also defines the title, description, call to action, and destination URL.

**Sponsored brands** ads are charged per thousand impressions (**CPM**) of the creative and per click (**CPC**) on the products displayed in the ad. Both formats are available in 1:1 campaigns.

### Story

**Story** has fixed video and cover specifications and doesn't use context-based targeting. The format is available in Early Access (Open Beta), and the publisher requests that **VTEX Support** enable it.

For specifications, enablement, and campaign creation, see [**Story** ads in **VTEX Ads**](/en/docs/tutorials/vtex-ads-story-ads).

## Offsite

### Offsite banner

In **Offsite banner**, banners are displayed on partner websites and apps, outside the store that receives the traffic. The **VTEX Ads** team creates the campaign, sets the media publisher and the [destination retailer](/en/docs/tutorials/destination-retail), and approves the campaign. To request a campaign, the advertiser contacts the **VTEX Ads** team.

Sales attribution depends on data capture at the destination retailer. To understand the journey from click to order and each party's role, see [**VTEX Ads** offsite campaigns](/en/docs/tutorials/vtex-ads-offsite-campaigns).

## Where ads appear

Onsite ads are displayed in placements, the store spaces reserved for ads, such as a banner at the top of search results or a window display on the homepage. Each publisher registers its own placements in **Settings > Placements** and defines the following for each one:

- **Context:** The page where the placement is displayed, such as homepage, search, category, product page, or brand page.
- **Ad types:** The ad formats that the placement accepts. A placement can accept more than one format.
- **Media size:** The image or video sizes accepted in the placement.
- **Number of ads:** The number of ads the placement displays.

Ad formats don't have predefined placements. An ad can be displayed in any placement that accepts its format and size, as long as the campaign targeting matches the page context:

- **Keywords:** The ad is eligible in search.
- **Categories:** The ad is eligible on the homepage and on category, product, and brand pages. **Sponsored brands** ads aren't displayed on the product page.
- **Sponsored products:** The ads don't use keywords or categories and are selected by the customer's browsing context.

When creating the campaign, the **Default delivery** option displays the ads in all compatible placements. If the publisher allows it, **Banner** campaigns can also use the **Restrict placements** option to select placements manually. This option can reduce campaign delivery.

**Story** is displayed in the **Story** carousel that the publisher integrates into the store, and all **Story** placements receive the same ads. See [Integrating the carousel into the store](/en/docs/tutorials/vtex-ads-story-ads#integrating-the-carousel-into-the-store).

> ℹ️ The name of each placement registered in **VTEX Ads** must match the name used in the store's ad requests. For the naming standard, the store's development team can see [Placement naming conventions](https://developers.vtex.com/docs/guides/placement-naming-conventions).

## Media sizes

**VTEX Ads** doesn't have a single media size table. Each publisher defines, in its own placements, the sizes it accepts for **Banner**, **Video**, and **Sponsored brands**. When preparing the campaign files, consider the following points:

- The uploaded file must have exactly the dimensions of one of the sizes accepted by the publisher.
- The campaign creation form shows the sizes accepted by the placements compatible with the campaign targeting. In the **Banner** form, see the **Media size guide**.
- **Story** is the exception. The fixed video and cover specifications are in [Creating a **Story** campaign](/en/docs/tutorials/vtex-ads-story-ads#creating-a-story-campaign).

> ℹ️ The minimum daily budget, **CPC**, and **CPM** values are also defined by each publisher.

## Ad formats available in each account

An ad format appears in campaign creation when the publisher offers that format and hasn't restricted it for the advertiser. Some formats, such as **Story**, must be enabled by VTEX before the publisher can offer them.

If an ad format doesn't appear in campaign creation, follow the guidance for your role:

- **Advertiser:** Check with the publisher whether they offer the ad format and have authorized it for your account.
- **Publisher:** Check the formats selected in **Settings > Ad types** and each advertiser's formats in **Settings > Advertisers**. For **Story**, first request enablement from **VTEX Support**, as described in [Enabling the format and authorizing advertisers](/en/docs/tutorials/vtex-ads-story-ads#enabling-the-format-and-authorizing-advertisers).

## Learn more

- [Campaign models and roles in **VTEX Ads**](/en/docs/tutorials/vtex-ads-campaign-models-and-roles)
- [Approving campaigns and creatives in **VTEX Ads**](/en/docs/tutorials/vtex-ads-campaign-and-creative-approval)
- [**VTEX Ads** metrics and attribution](/en/docs/tutorials/vtex-ads-metrics-and-attribution)
- [**Story** ads in **VTEX Ads**](/en/docs/tutorials/vtex-ads-story-ads)
- [**VTEX Ads** offsite campaigns](/en/docs/tutorials/vtex-ads-offsite-campaigns)
- [Destination retail](/en/docs/tutorials/destination-retail)

Store development teams can see the following guides in the **Developer Portal**:

- [Retrieving ads](https://developers.vtex.com/docs/guides/retrieving-ads)
- [Placement naming conventions](https://developers.vtex.com/docs/guides/placement-naming-conventions)
- [**VTEX Ads** app for **VTEX IO**](https://developers.vtex.com/docs/apps/vtex.vtex-ads)
