---
title: "Sharing referenced content across stores and accounts"
createdAt: 2026-12-09T12:00:00.000Z
updatedAt: 2026-12-09T15:40:00.000Z
contentType: tutorial
productTeam: CMS
slugEN: sharing-referenced-content-across-stores-and-accounts
locale: en
categoryCover: true
---

Content sharing allows an entry in one store to reference content owned by another store. For example, a global store can own a legal disclaimer that regional stores add to their pages.

In this guide, the store you share is the **source store**. After sharing is active, it appears under **Connected stores** for the stores that can use its content. Sharing is directional: sharing from store A to store B doesn't make store B's content available to store A.

![sharing-source-and-connected-stores](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/en/tutorials/storefront/cms/reusing-content-with-references/sharing-source-and-connected-stores.png)

This guide explains how Content Administrators configure and stop sharing. To learn how editors add a reference after sharing is active, see [Reusing content with references](/en/docs/tutorials/reusing-content-with-references).

## Before you begin

The following permissions apply:

- **Content Administrator:** Can share a store, connect or deny a sharing request, cancel a pending request, and stop sharing.
- **Any role with access to the content editor:** Can add, change, or remove references and search for available entries after sharing is active.

For more information, see [CMS roles and permissions](/en/docs/tutorials/cms-roles-and-permissions).

Also make sure that:

- A developer has configured compatible reference fields and content types in the store that will use the shared content. For schema instructions, including accepted content types, see [Reusing content with references](https://developers.vtex.com/docs/guides/cms-content-referencing) in the Developer Portal.
- The content to be shared is published to `main` in the source store.
- The store using the content defines the referenced content type with the same ID as the source store.
- The shared content is available in the required locales or fallback chain.

The source and receiving stores should have compatible content type structures. The CMS checks matching IDs, but it doesn't compare the complete field structure. An incompatible structure may result in missing content on the storefront.

## Sharing content within the same account

To share content with other stores in the same account:

1. In the VTEX Admin, go to **Storefront > Content > Stores**.
2. Open the source store.
3. Open **Content Sharing**.
4. Click `Share store`.
5. Select **Within this account**.
6. Click `Share`.

![content-sharing-within-account](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/en/tutorials/storefront/cms/reusing-content-with-references/content-sharing-within-account.gif)

The connection becomes active immediately. It shares the source store's content with every store in the account, including stores created after sharing is activated.

The modal describes this as **Shares this Store's content with your existing Stores**, but the connection also applies to stores created later.

## Sharing content with another account

Sharing between accounts requires action from a Content Administrator in each account: the source account sends a sharing request, and the receiving account connects the shared store.

### Step 1: Send the sharing request

In the source account:

1. Go to **Storefront > Content > Stores**.
2. Open the source store and then **Content Sharing**.
3. Click `Share store`.
4. Select **External account**.
5. In the **Account** field, type the account name.
6. Click `Share`.

The Admin displays **Notification sent to {account}**, and the request remains with the **Pending** status. Nothing resolves from the source store until a Content Administrator in the receiving account connects it.

> ⚠️ Double-check the account name spelling prior to sharing to ensure sharing with the correct account. If you make a mistake, you can always revoke the sharing later.

To withdraw a pending request, open its actions menu and select **Cancel**.

### Step 2: Connect or deny the shared store

In the receiving account:

1. Go to **Storefront > Content > Stores**.
2. Open the pending sharing request and select **Connect**.
3. In the **Connect external store** modal, review the source account, stores, content types, and locales.
4. Confirm the connection.

![content-sharing-across-accounts](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/en/tutorials/storefront/cms/reusing-content-with-references/content-sharing-across-accounts.gif)

> ℹ️ The modal may display the **{count} locales are missing in the provider stores** warning. It doesn't block the connection because the receiving store's fallback chain may cover the missing locales. See [Languages and fallback](#languages-and-fallback).

To reject the request instead, select **Deny**. The request then displays the **Invitation denied** status.

After connecting, the source store appears under **Connected stores**, and its entries become available as read-only content. For entries from another account, **Edit entry** is disabled in the reference preview.

> ⚠️ By connecting, the receiving account accepts that updates published by the source account become available on its storefronts without an additional review or approval step.

## Using shared content

After sharing is active, you can:

- Open an entry in a branch.
- Select its reference field or reference section.
- Search for an entry from **Connected stores**.
- Select the entry and confirm.
- Review and publish the change through the usual branch workflow.

The picker only includes entries allowed by the sharing connection and the reference field's accepted content types.

If the picker prevents you from selecting an entry, check whether:

- The entry is available in the All Content view
- The entry belongs to another store that hasn't been shared with the current store.
- The entry has been deleted on the current branch.
- The reference field only accepts other content types.
- The reference would create a circular chain.
- The reference would exceed the maximum nesting depth of five entries.

The CMS checks circular references and nesting depth both in the picker and when saving.

If entries from a shared store are missing, verify that sharing is active and isn't **Pending**, denied, canceled, or stopped. Also confirm that the source entry is published to `main` and its content type is accepted by the reference field.

## Version and branch rules for referenced content

The CMS follows these rules to decide which version of a referenced entry appears in storefronts and previews:

- Storefronts always display the referenced entry's latest version published to `main`.  
- Within the same account, the editor preview can display changes to the referenced entry from the same branch.

## Languages and fallback

For referenced content, each entry follows its Locale fallback rules according to its parent Stores’ configuration, regardless of which account the content originates from.

### Use case

Suppose you have a page with content referenced from (3) stores, all with different locale fallback rules. The content renders based on the authoring store’s rules, to ensure the original intent of the content is kept.

- Store A:
  - English (default)  
  - Spanish (falls back to English)  
  - Portuguese (falls back to English)  
- Store B:  
  - Spanish (default)  
  - English (falls back to Spanish)  
  - French (falls back to Spanish)  
- Store C:  
  - Portuguese (default)  
  - English (falls back to Portuguese)  
  - Spanish (falls back to Portuguese)

Store A serves pages to Shoppers, while Store B and C share content (source) with Store A (receiving).  
Scenarios:

- A shopper shopping in English  
  - Content referenced from Store B, could fallback to Spanish if no content is available in English  
  - Content referenced from Store C, could fallback to Portuguese if no content is available in English  
- A shopper shopping in Spanish  
  - Content referenced from Store B, no risk  
  - Content referenced from Store C, could fallback to Portuguese if no content is available in Spanish  
- A shopping shopping in Portuguese  
  - Content referenced from Store B, sees no content since Portuguese isn’t available  
  - Content reference from Store C, no risk  
- Shoppers cannot shop in French, since it’s not available in Store A, despite content being available for Store B

As described in [Connect or deny the shared store](/en/docs/tutorials/reusing-content-with-references), a locale warning doesn't block the connection because the receiving store's fallback chain may cover the missing locales.

Before connecting, compare the receiving store's requested locales and fallback chain with the content available in the source stores. Add missing translations or adjust the fallback configuration when needed.

For more information, see [Configuring locales](/en/docs/tutorials/configuring-locales) and [Understanding locale fallback rules](/en/docs/tutorials/understanding-locale-fallback-rules).

## Stopping sharing

For an active connection, open the actions menu in **Content Sharing** and select **Stop sharing**. Either account can stop cross-account sharing.

When sharing stops:

- Changes propagate with a delay due to cache.  
- Affected references are omitted from responses, but the rest of each page continues to load.  
- Reference pointers remain saved in the receiving entries but do not render.  
- If sharing is activated again, the same references resolve without editing the entries.