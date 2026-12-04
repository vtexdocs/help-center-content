---
title: 'Amazon account settings'
id: 43L0dpbjLBz6tcim1BbTzf
status: PUBLISHED
createdAt: 2019-02-28T23:01:18.628Z
updatedAt: 2026-12-04T18:30:00.000Z
publishedAt: 2023-03-08T20:38:03.932Z
firstPublishedAt: 2019-02-28T23:02:20.905Z
contentType: trackArticle
productTeam: Channels
slugEN: amazon-account-settings
locale: en
trackId: 6sgd4Pagy3wNsWKBvmIFrP
trackSlugEN: amazon-integration
order: 3
---

## Creating an Amazon seller account  

The first step in integrating your VTEX store with Amazon is to [create](https://sell.amazon.com/sell) and [configure](https://sellercentral.amazon.com.br/gp/help/external/201468450?language=en_US) a seller account.  

You must create a new account with a different domain for each different region in which you want to sell. For example, if you already sell in Brazil, but want to sell in the United States, you must create a seller account at Amazon United States.  

## Authorizing VTEX in the Amazon dashboard  

After creating your seller account, you will need to authorize VTEX in your Amazon Seller Central account. The integration uses the Amazon Selling Partner API (SP-API), so the authorization is done through a redirect: you do not need to copy a seller ID or an authorization token. Follow the instructions below:

1. In the VTEX Admin, go to **Marketplace > Connections > Marketplaces and integrations**.
2. In the **Amazon** row, click `Connect`. If the integration is already connected, the button displayed is `Edit`.

![List of marketplaces and integrations with Amazon](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/en/tracks/commerce-channels/marketplace/amazon-integration/amazon-account-settings_1.png)

3. On the Amazon page, click **Authorization**. You will be directed to the Amazon Seller Central screen.
4. In Seller Central, check the box to confirm that you agree with the displayed terms.
5. Click **Confirm**.

After completing the authorization, you will be redirected to the VTEX Admin. On the Amazon page, the **You are authenticated** status indicates that this integration step is completed.

![Amazon page in the Admin with the You are authenticated status](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/en/tracks/commerce-channels/marketplace/amazon-integration/amazon-account-settings_2.png)

> ℹ️ If you have questions about this, please [refer to Amazon Seller Central documentation.](https://sellercentral.amazon.com/learn/courses?ref_=su_course_accordion&moduleId=1f61fcd3[…]-ed90359ff166&modLanguage=Portuguese&videoPlayer=youtube)
