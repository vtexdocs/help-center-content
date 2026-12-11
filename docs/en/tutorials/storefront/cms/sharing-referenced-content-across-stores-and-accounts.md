---
title: "Sharing referenced content across stores and accounts"
createdAt: 2026-12-09T12:00:00.000Z
updatedAt: 2026-12-09T15:40:00.000Z
contentType: tutorial
productTeam: CMS
slugEN: sharing-referenced-content-across-stores-and-accounts
locale: en
---

Content sharing allows an entry in one store to reference content owned by another store. For example, a global store can own a legal disclaimer that regional stores add to their product pages.

In this guide, the store you share is the **source store**. After sharing is active, it appears under **Connected stores** for the stores that can use its content. Sharing is directional: sharing from store A to store B doesn't make store B's content available to store A.

![sharing-source-and-connected-stores](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/en/tutorials/storefront/cms/sharing-source-and-connected-stores.png)

This guide explains how Content Administrators configure and stop sharing. To learn how editors add a reference after sharing is active, see [Reusing content with references](/en/docs/tutorials/reusing-content-with-references).

## Before you begin

The following permissions apply:

* **Content Administrator:** Can share a store, connect or deny a sharing request, cancel a pending request, and stop sharing.
* **Any role with access to the content editor:** Can add, change, or remove references and search for available entries after sharing is active.

For more information, see [CMS roles and permissions](/en/docs/tutorials/cms-roles-and-permissions).

Also make sure that:

* A developer has configured compatible reference fields and content types in the store that will use the shared content. For schema instructions, including accepted content types, see [Reusing content with references](https://developers.vtex.com/docs/guides/cms-content-referencing) in the Developer Portal.
* The content to be shared is published to `main` in the source store.
* The store using the content defines the referenced content type with the same ID as the source store.
* The shared content is available in the required locales or fallback chain.

The source and receiving stores should have compatible content type structures. The CMS checks matching IDs, but it doesn't compare the complete field structure. An incompatible structure may result in missing content on the storefront.

## Sharing content within the same account

To share content with other stores in the same account:

1. In the VTEX Admin, go to **Storefront > Content > Stores**.
2. Open the source store.
3. Open **Content Sharing**.
4. Click `Share store`.
5. Select **Within this account**.
6. Click `Share`.

![content-sharing-within-account](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/en/tutorials/storefront/cms/content-sharing-within-account.gif)

The connection becomes active immediately. It shares the source store's content with every store in the account, including stores created after sharing is activated.

The modal describes this as **Shares this Store's content with your existing Stores**, but the connection also applies to stores created later.

The current interface doesn't allow selecting individual stores or content types. This configuration is only available through the API.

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

> ⚠️ The account name isn't validated against existing accounts during this step. Check the spelling before sending the request.

To withdraw a pending request, open its actions menu and select **Cancel**.

### Step 2: Connect or deny the shared store

In the receiving account:

1. Go to **Storefront > Content > Stores**.
2. Open the pending sharing request and select **Connect**.
3. In the **Connect external store** modal, review the source account, stores, content types, and locales.
4. Confirm the connection.

![content-sharing-across-accounts](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/en/tutorials/storefront/cms/content-sharing-across-accounts.gif)

> ℹ️ The modal may display the **{count} locales are missing in the provider stores** warning. It doesn't block the connection because the receiving store's fallback chain may cover the missing locales. See [Languages and fallback](#languages-and-fallback).

To reject the request instead, select **Deny**. The request then displays the **Invitation denied** status.

After connecting, the source store appears under **Connected stores**, and its entries become available as read-only content. For entries from another account, **Edit entry** is disabled in the reference preview.

> ⚠️ By connecting, the receiving account accepts that updates published by the source account become available on its storefronts without an additional review or approval step.

## Using shared content

After sharing is active, you can:

* Open an entry in a branch.
* Select its reference field or reference section.
* Search for an entry from **Connected stores**.
* Select the entry and confirm.
* Review and publish the change through the usual branch workflow.

The picker only includes entries allowed by the sharing connection and the reference field's accepted content types.

If the picker prevents you from selecting an entry, check whether:

* The entry belongs to a different store that isn't available through **Content Sharing**.
* The entry isn't available on the current branch.
* The reference field only accepts other content types.
* The reference would create a circular chain.
* The reference would exceed the maximum nesting depth of five entries.

The CMS checks circular references and nesting depth both in the picker and when saving.

If entries from a shared store are missing, verify that sharing is active and isn't **Pending**, denied, canceled, or stopped. Also confirm that the source entry is published to `main` and its content type is accepted by the reference field.

Cross-store validation may briefly wait while another reference is being updated. If the CMS displays a retryable **reference graph busy** error, wait a moment and save again.

## How references resolve

References follow these publishing and branch rules:

* Storefronts always display the referenced entry's latest version published to `main`.
* Within the same account, the editor preview can display changes to the referenced entry from the same branch.
* A receiving account's branch preview never uses branches from the source account.
* References can't be pinned to a specific version.

For content shared by another account, apply the same output encoding and sanitization used for your own content, especially for rich text, HTML, and URL fields.

## Languages and fallback

The receiving store controls the requested locale and fallback chain:

1. The CMS looks for shared content in the locale requested by the page.
2. If no content is available, it tries each locale in the receiving store's fallback chain, in order.
3. It displays the first available locale.
4. If none of the locales contain content, it omits the entire reference. The rest of the page continues to load.

As described in [Connect or deny the shared store](#step-2-connect-or-deny-the-shared-store), a locale warning doesn't block the connection because the receiving store's fallback chain may cover the missing locales.

Before connecting, compare the receiving store's requested locales and fallback chain with the content available in the source stores. Add missing translations or adjust the fallback configuration when needed.

For more information, see [Configuring locales](/en/docs/tutorials/configuring-locales) and [Understanding locale fallback rules](/en/docs/tutorials/understanding-locale-fallback-rules).

## Checking where shared content is used

For stores in the same account, the source entry's **Referenced by** panel lists the entries and stores that reference it.

![content-sharing-across-accounts](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/en/tutorials/storefront/cms/referenced-by-shared-content.gif)

For references from other accounts, the source account sees only the number of external entries that use the content. Entry names and IDs from the receiving account aren't displayed.

When you delete a referenced entry, the CMS warns how many entries reference it and explains that they will display an empty field. Deletion is still allowed. Storefronts render the affected field blank while the rest of each page continues to load.

## Stopping sharing

For an active connection, open the actions menu in **Content Sharing** and select **Stop sharing**. Either account can stop cross-account sharing.

When sharing stops:

* Changes propagate with a delay.
* Content already served isn't rolled back.
* Affected references are omitted from later responses, but the rest of each page continues to load.
* Reference pointers remain saved in the receiving entries.
* If sharing is activated again, the same references resolve without editing the entries.

Don't rely on stopping sharing to remove previously delivered or cached content immediately.

## Use case: Sharing a legal disclaimer

Suppose regional product pages must display a legal disclaimer owned by a global store:

1. A Content Administrator shares the source store with the regional stores.
2. An editor references the disclaimer from each product page.
3. The receiving store requests `pt-BR` and falls back to `en-US`, where the source entry has content.
4. The source store publishes an updated disclaimer to `main`.
5. Every page displays the update without being republished.

If sharing later stops, the disclaimer is omitted while the rest of each page continues to load. Sharing again makes the saved references resolve without editing them.
