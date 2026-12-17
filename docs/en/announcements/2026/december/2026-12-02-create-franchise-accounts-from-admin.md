---
title: 'Franchise account creation directly in VTEX Admin'
status: PUBLISHED
createdAt: 2026-12-02T00:00:00.000Z
updatedAt: 2026-12-15T12:00:00.000Z
publishedAt: 2026-12-15T12:00:00.000Z
contentType: updates
productTeam: Channels
slugEN: 2026-12-02-create-franchise-accounts-from-admin
locale: en
announcementSynopsisEN: 'You can now create franchise accounts directly in the VTEX Admin, without opening a support ticket.'
tags:
  - New feature
  - Admin
  - Marketplace
---

You can now create franchise accounts directly in the **VTEX Admin**, without opening a ticket with Support. A franchise account is a VTEX account linked to your brand's main account, used to register physical stores, franchisees, or representatives of your network.

## What has changed?

Franchise accounts are now created on the **Seller management** page. Go to **Marketplace > Management**, click **VTEX Franchise**, and fill in the data for up to five accounts at a time. After submission, the creation process takes up to five minutes.

We made this change so merchants can create franchise accounts autonomously, without depending on Support.

## What needs to be done?

Before creating the accounts, check the main account's requirements:

- Have a contract eligible for creating VTEX Franchises.
- Be active and have no outstanding invoices.
- Make the request from the main account, since a franchise account can't create other franchise accounts.
- Have the "Create Franchise Account" and "Save Seller" resources at the same time to add sellers in the Admin.

We created a new resource called **Create Franchise Account**, a [License Manager resource](https://help.vtex.com/en/docs/tutorials/license-manager-resources), which is already enabled by default for users with the **Owner (Admin Super)** role.

The **Create Franchise Account** resource belongs to the **Billing** product (**Franchise Account** category), and the **Save Seller** resource belongs to the **Seller Register** product (**Seller Administration** category).

If you want to grant these permissions to a non-Super Admin user, include the **Create Franchise Account** and **Save Seller** resources in a [role](https://help.vtex.com/en/docs/tutorials/roles) for that user. See how to do this in [Creating a role](https://help.vtex.com/en/docs/tutorials/creating-a-role#creating-a-custom-role).

> ⚠️ Each franchise account created is added to your contract and may generate charges. If you haven't agreed on a franchise account price in your contract, open a ticket with support and select **Commercial**.

To learn about the full feature and how to create your franchise accounts, read the tutorial [Creating franchise accounts through the Admin](https://help.vtex.com/en/docs/tutorials/creating-franchise-accounts-through-the-admin).