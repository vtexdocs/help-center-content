---
title: 'Amazon Product Publishing'
createdAt: 2026-07-24T18:40:00.000Z
updatedAt: 2026-12-04T17:40:00.000Z
contentType: tutorial
productTeam: Channels
slugEN: amazon-product-publishing
locale: en
---

**Product publishing** is the single place in the VTEX Admin to make the products in your catalog available on Amazon. From this page, you can both link SKUs to listings that already exist on Amazon and create new listings.

After completing the [Amazon integration](/en/docs/tracks/configuring-the-amazon-integration), you need to make your store products available to be listed on the marketplace. Every SKU sent to Amazon goes through a linking process first: Amazon tries to match the listing with existing listings of the same product through the [EAN](https://sellercentral.amazon.com.br/learn/courses?ref_=su_course_accordion&moduleId=71d0b122-4e43-4547-a05a-04517e8f41a2&courseId=959bc7cb-2866-499c-b24a-8d3f6def1306&modLanguage=Portuguese&videoPlayer=youtube) or GTIN registered in VTEX (equivalent to the [ASIN](https://associados.amazon.com.br/resource-center/asin-amazon?ac-ms-src=rc-home-card) on Amazon). The result of this process determines in which of the two tabs the SKU appears.

> ℹ️ All products must have a [Warehouse](/en/docs/tutorials/warehouse) and a [Price](/en/docs/tracks/prices-module-overview) configured before being sent to the marketplace. You also need to configure the [EAN field](/en/docs/tutorials/adding-or-editing-products) for the products you want to send to Amazon. For more details, see the [Sending products to Amazon](/en/docs/tracks/sending-products-to-amazon) tutorial.

The **Product publishing** page organizes SKUs into two tabs, according to the result of Amazon's search in the marketplace catalog. This way, the seller can identify which products should be linked to an existing listing and which should be registered as a new listing.

To access it, in the VTEX Admin, click **Marketplace > Amazon > Product publishing**, or type **Product publishing** in the search bar at the top of the page.

See below the Amazon publishing flow:

```mermaid
flowchart LR
    A[VTEX: SKU with EAN/GTIN]:::vtex --> B{Amazon: found a<br/>matching listing?}:::amazon

    B -->|Yes| C[Tab: Ready to link]:::vtex
    C --> D{Seller: confirms<br/>the link?}:::seller

    D -->|Yes| E[Status: Sent<br/>SKU linked to the ASIN]:::vtex
    E --> F[Amazon: processes<br/>the link]:::amazon

    D -->|No| G[SKU leaves<br/>Ready to link]:::vtex
    G --> H{SKU eligible for<br/>its own listing?}:::amazon
    H -->|Yes| I[Tab: Ready to<br/>create and send]:::vtex
    H -->|No| J[Seller: requests a review<br/>in Seller Central, if desired]:::seller

    B -->|No| I
    I --> K[Seller: fills in attributes<br/>and clicks Save and send]:::seller
    K --> L[Status: Sent<br/>new listing created]:::vtex
    L --> M{Amazon: accepts<br/>the listing?}:::amazon
    M -->|Yes| N[Status: Published]:::amazon
    M -->|No| O[Status: Returned with error]:::amazon

    classDef vtex fill:#F71963,stroke:#F71963,color:#FFFFFF,stroke-width:2px
    classDef amazon fill:#001F3F,stroke:#001F3F,color:#FFFFFF,stroke-width:2px
    classDef seller fill:#727273,stroke:#727273,color:#FFFFFF,stroke-width:2px
```

Each SKU appears in only one of the tabs. Where it appears depends on the result of the product search in the Amazon catalog. After the publication is confirmed, the SKU gets the **Sent** status in the tab where it was.

## Products ready to link

In this tab, the seller reviews and confirms or rejects the link suggestions between VTEX SKUs and listings that already exist on Amazon. The counter next to the tab name shows the number of SKUs awaiting review.

In the list, you can use the **Search SKU or offer** field to search by SKU name or by listing name in the VTEX catalog, and the **Status** filter to refine by the current status of the link suggestion.

![Ready to link tab](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/en/tutorials/marketplace/integration-settings/amazon-product-publishing_1.png)

The EAN registered in VTEX is used to match the corresponding ASINs on Amazon. The seller must confirm the match between EAN and ASIN so that the listings are linked correctly.

### Product display

Each row of the table compares the VTEX SKU with Amazon's link suggestion and shows the current publication status. See below the columns and the possible statuses:

| Column | Description |
| --- | --- |
| **VTEX SKUs** | Image, name, and ID of the product SKU registered in VTEX. |
| **Marketplace link suggestion** | Image, name, and ASIN suggested by Amazon to be linked to the SKU. |
| **Status** | Current status of the link suggestion. |

The possible statuses are:

- **Pending review:** the link suggestion is awaiting the seller's review.
- **Sent:** the link was confirmed and sent to Amazon.
- **Restricted:** Amazon applied a publication restriction to this ASIN. See the [Publication restrictions](#publication-restrictions) section.
- **Returned with error:** Amazon returned an error for this submission.

### Suggestion details

When you click a row in the table, you are taken to the **Suggestion details** page, which displays a side-by-side comparison between the VTEX SKU and the listing suggested by Amazon:

- **VTEX SKU:** card with the image, name, SKU ID, and the identifier (EAN) and brand attributes of the product registered in VTEX. The `View SKU in catalog` button takes you to the product page in the VTEX catalog.
- **Offer to link:** card with the image, name, ASIN, and the identifier and brand attributes of the suggested listing. The `View offer` button opens the corresponding listing on the Amazon website.
- **Other link suggestions:** side panel with other ASIN suggestions for the same SKU, when they exist.

When Amazon doesn't return any other listing option to link to the SKU, the **Other link suggestions** panel displays the following message: *No other suggestions available. Amazon didn't return any other options for this SKU.*

![Suggestion details with pending review](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/en/tutorials/marketplace/integration-settings/amazon-product-publishing_2.png)

![Details of a suggestion already sent](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/marketplace/configurações-de-integrações/publicacao-de-produtos-amazon_3.png)

### Confirming a link

To confirm the displayed link suggestion, follow the steps below:

1. Click the desired SKU.
2. Check the information of the VTEX SKU and the product suggested by Amazon.
3. Click `Confirm and publish` in the upper right corner.
4. In the confirmation modal, click `Send` to confirm or `Cancel` to go back without sending.

After confirmation, the SKU gets the **Sent** status. Since processing on Amazon is asynchronous, the success or failure result may come later. Track the result in the SKU status and in [**Offer status**](/en/docs/tutorials/offer-status).

### Rejecting a suggestion

If the link suggestion is not correct, the seller can reject it using the `Reject suggestion` button in the upper right corner. When you click it, two options are displayed:

- **Only reject:** rejects the suggestion without requesting a new analysis. The SKU is removed from the **Ready to link** list.
- **Reject and request review:** rejects the suggestion and guides the seller to request a review of the link directly in Amazon Seller Central. The SKU is removed from the list until the review is done on Amazon.

> ℹ️ If the seller rejects the suggested link, but the SKU is eligible to become its own listing, it leaves the **Ready to link** tab and moves to the **Ready to create and send** queue.

### Bulk actions

In the **Ready to link** tab, you can also confirm several suggestions at once. To do so, follow the steps below:

1. Select the checkbox next to each desired SKU, or use the checkbox in the table header to select all items on the page.
2. A fixed bar is displayed at the bottom of the screen, showing how many items were selected and a shortcut to select all SKUs in the tab.
3. Click `Send` to proceed.
4. In the confirmation modal, click `Confirm`.

Only SKUs with the **Pending review** status will be processed. When it's done, the processed SKUs get the **Sent** status.

### Publication restrictions

In some cases, Amazon applies restrictions to the publication of a listing. These SKUs appear in the list with the **Restricted** status and, when opened, display a specific warning at the top of the **Suggestion details** page. There are two possible scenarios:

![SKU with Restricted status in the Ready to link tab](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/en/tutorials/marketplace/integration-settings/amazon-product-publishing_3.png)

#### Restriction that requires authorization

The seller can publish the listing, but only after requesting approval from Amazon. In this case, the warning displayed is: *This listing has a publication restriction. Request authorization in Amazon Seller Central to continue.*

The `Request authorization` button, to the right of the warning, takes the seller to Amazon Seller Central to request clearance. While authorization is not granted, the `Confirm and publish` button remains disabled.

![Publication restriction warning with the Request authorization button](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/en/tutorials/marketplace/integration-settings/amazon-product-publishing_4.png)

#### Ineligible ASIN

The seller is not eligible to list that ASIN. This ineligibility may occur due to category, brand, or performance history on Amazon, and there is no action available to work around the restriction directly through VTEX. In this case, the warning displayed is: *This listing can't be published. Amazon marked this ASIN as not eligible for listing due to category, brand, or performance restrictions.*

The `Learn more` link, to the right of the warning, directs you to more information about listing eligibility on Amazon, and the `Confirm and publish` button remains disabled in this scenario.

![Warning for an ASIN not eligible for publication](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/en/tutorials/marketplace/integration-settings/amazon-product-publishing_5.png)

#### Insufficient images

Amazon requires at least four images to create or link a listing. When the suggested listing doesn't have enough images, the **Suggestion details** page displays a warning, and the `Confirm and publish` button remains disabled until the images are added in the [VTEX catalog](/en/docs/tutorials/adding-or-editing-products).

![Warning for insufficient images in the Amazon listing](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/en/tutorials/marketplace/integration-settings/amazon-product-publishing_2.png)

## Products ready to create and send

In this tab, the seller registers and sends SKUs that don't have a match on Amazon yet, creating a new listing. The counter next to the tab name shows the number of SKUs available for registration.

In the list, each SKU shows its **SKU name**, **SKU ID**, **Amazon category**, and **Status**. You can use the **Search** field to search by SKU name or SKU ID, and filter by **VTEX category**, **Amazon category**, **Brand**, and **Status**. Filters can be used individually or combined, according to each seller's strategy.

![Ready to create and send tab](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/marketplace/configurações-de-integrações/publicacao-de-produtos-amazon_4.png)

Products shown in this tab are registered manually, one by one, or using [templates](#product-registration-template) created by the seller.

### Registration status

Each SKU has a status. See below what they are and what each one represents:

- **Ready to register:** the SKU is available for the seller to fill in the attributes and send to Amazon.
- **Incomplete registration:** the attributes were partially filled in.
- **Returned with error:** the SKU was sent to Amazon with incorrect information. In this case, Amazon returns the error on the SKU, and the seller fixes it and sends it again.
- **Sent:** the SKU was filled in correctly and sent to Amazon.
- **Published:** the SKU was sent by the seller and accepted by Amazon. These SKUs are already available on the marketplace.

### Registering a SKU

To register a new SKU, follow the steps below:

1. In the VTEX Admin, go to **Marketplace > Amazon > Product publishing** or type **Product publishing** in the search bar.
2. Select the **Ready to create and send** tab.
3. Select the SKU you want to register.
4. Fill in the **Title**, **Description**, and **Keywords** fields. If you want, use the [AI suggestions](#ai-suggestions) available in each field.
5. Check the **Category** applied automatically and complete the [attributes](#filling-in-attributes).
6. Click `Save and send` to validate the registration and send it to Amazon, or click `Finish later` to store the data already filled in and finish later.

The `Save and send` button remains disabled until all required attributes are filled in.

![SKU registration in Product publishing](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/marketplace/configurações-de-integrações/publicacao-de-produtos-amazon_5.png)

When you finish the registration and send the SKU, it enters a processing queue. The status changes to **Sent**, awaiting Amazon to finish processing. When accepted, the SKU status changes to **Published**; if rejected, the status changes to **Returned with error** so the seller can fix it.

> ℹ️ Sending products to Amazon is asynchronous. The success or failure result is shown only when Amazon finishes processing the link or the listing creation. The result will be shown in the SKU **Status** field and also in [**Offer status**](/en/docs/tutorials/offer-status).

When you save and send, the Amazon category and attribute information is replicated to the SKUs of this product that haven't been sent yet. If you prefer, you can turn off this replication using the `Deactivate replication` shortcut, displayed in the information banner at the top of the registration page.

### AI suggestions

On the registration screen, the seller can use the `Suggest` button in the **Title**, **Description**, and **Keywords** fields to generate suggestions with the help of Artificial Intelligence.

- The title sent to Amazon must start with the brand name. You can view and edit the title in the corresponding field.
- At least three keywords must be registered in the SKU.
- Category suggestions are based on the title and description. We recommend selecting one of Amazon's suggestions, but you can select a different category from the category tree.

When you click `Suggest` in the **Description** field, a **Description suggestion** card is displayed with the generated text. The seller can apply the suggestion, regenerate it, or close it.

![AI description suggestion](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/marketplace/configurações-de-integrações/publicacao-de-produtos-amazon_6.png)

> ℹ️ Check the generated information before applying it.

### Filling in attributes

When you open the registration form, AI suggests and automatically applies a category for the product. At the bottom of the screen, a notice appears confirming that the category was suggested by AI. If the suggestion doesn't make sense, the seller can undo it by clicking the `Undo` button.

With the category applied, the corresponding attributes are loaded automatically in the form. The seller must fill in all required fields. The `Load more attributes` button is only enabled when the displayed fields are complete, and the `Save and send` button becomes available only after all required attributes are filled in.

![Load more attributes disabled](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/marketplace/configurações-de-integrações/publicacao-de-produtos-amazon_10.png)

### Product registration template

To streamline registration, the seller can create templates that will be used to apply the values of the selected attributes to all SKUs of the same Amazon category.

#### Creating a template

1. In the VTEX Admin, go to **Marketplace > Amazon > Product publishing**, or type **Product publishing** in the search bar.
2. Select the **Ready to create and send** tab.
3. Click a product with the **Sent** or **Published** status.
4. Click the `Create template` button, and a modal will appear on the screen.
5. Select the attributes of this category that you want to apply to other SKUs of the same category.
6. Click the `Confirm` button.

#### Managing templates

On the template management page, you can filter templates by Amazon category, delete a template, and edit a template.

##### Editing a template

1. In the VTEX Admin, go to **Marketplace > Amazon > Product publishing**, or type **Product publishing** in the search bar.
2. Select the **Ready to create and send** tab.
3. Click the `Manage templates` button.
4. Select the template you want to edit.
5. Make the necessary changes.
6. Click the `Save` button to proceed with the changes, or `Discard` to delete the changes made.

When editing a template, you can add new attributes and remove attributes from the template already created:

1. In the **Attributes** section, click the <i class="fas fa-pencil-alt" aria-hidden="true"></i> button.
2. Select the checkbox of the attributes you want to include or remove.
3. Click the `Confirm` button.

When any edit is made to the template, the option to view the changes is displayed at the bottom of the page, as shown in the following image.

![Manage template](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/marketplace/configurações-de-integrações/publicacao-de-produtos-amazon_7.jpg)

> ℹ️ All changes made to the template will be reflected in the SKUs of the category that haven't been sent yet.

##### Deleting a template

To delete a template, follow the steps below:

1. In the VTEX Admin, go to **Marketplace > Amazon > Product publishing**, or type **Product publishing** in the search bar.
2. Select the **Ready to create and send** tab.
3. Click the `Manage templates` button.
4. On the template you want to delete, click the <i class="far fa-trash-alt" aria-hidden="true"></i> `trash` button.
5. In the modal that will appear on the screen, click the `Finish` button.
