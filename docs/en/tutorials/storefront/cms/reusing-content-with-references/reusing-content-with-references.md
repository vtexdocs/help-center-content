---
title: "Managing content reuse with reference"
createdAt: 2026-12-09T12:00:00.000Z
updatedAt: 2026-12-09T15:15:00.000Z
contentType: tutorial
productTeam: CMS
slugEN: reusing-content-with-references
locale: en
categoryCover: true
---

A reference connects a field in one entry to content managed in another entry. For example, several pages can reference one legal disclaimer instead of storing separate copies of the same text.

The referenced entry remains independent from the pages that use it. When you update it and publish the change to `main`, every reference displays the latest approved content. You don't need to edit or republish each page.

## Use case: Reusing a legal disclaimer

Suppose several product pages must display the same legal disclaimer:

1. A content operator creates the legal disclaimer and publishes it to `main`.  
2. In a branch, the operator opens each product page and selects the disclaimer in its reference field.  
3. A Content Editor reviews and merges the branch.

Later, when the legal text changes, the operator edits only the disclaimer entry. After that update is merged into `main`, all product pages automatically display the new text.

![reference-overview](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/en/tutorials/storefront/cms/reusing-content-with-references/reference-overview-same-store.png)

This guide explains how to add and manage references within the same store. To reuse entries from another store or account, see [Sharing referenced content across stores and accounts](/en/docs/tutorials/sharing-referenced-content-across-stores-and-accounts).

## Before you begin

Make sure that:

- A developer has configured a reference field for the relevant content type. For schema instructions, including accepted content types, see [Reusing content with references](https://developers.vtex.com/docs/guides/cms-content-referencing) in the Developer Portal.  
- The entry you want to reference exists and is published to `main`.  
- You have a [CMS role](/en/docs/tutorials/cms-roles-and-permissions) with access to the content editor. Any such role can add, change, or remove references and search for entries. Publishing requires the Content Editor or Content Administrator role/permissions.

## Adding a reference

To add a reference:

1. In the VTEX Admin, go to **Storefront > Content > All Content**.
2. Open an existing or create a new entry where you want to reuse content.  
3. Add the reference in one of the following ways:  

   - For a field, select the reference field configured by your development team.  
   - For a list of sections, open the section picker and select the reference option.

4. Search for the entry you want to reference. The picker only lists entries whose content type is accepted by the field.  
5. Select the entry and confirm.  
6. Review the page and save it to a branch. For more information, see [Versions and branches](/en/docs/tutorials/managing-versions-and-branches).  
7. When the change is ready, merge the branch into `main`.

The referenced content appears in its configured position on the page.

If the picker prevents you from finding or selecting an entry, check whether:

- The entry is available in the All Content view.  
- The entry has been deleted on the current branch.
- The reference field only accepts other content types.
- The reference would create a circular chain.
- The reference would exceed the maximum nesting depth of five entries.

The CMS checks circular references and nesting depth both when you select an entry and when you save.

## Previewing and editing referenced content

The CMS displays the referenced content inside the entry you're editing. This preview is read-only.

To change the content, open the referenced entry directly, edit it in a branch, and merge the change into `main`. Every page that references the entry then displays the update without being republished.

> ⚠️ Before publishing an update to a widely reused entry, check where it is referenced. The change can affect several pages at once.

## Branch behavior within the same store

When you preview an entry in a branch, the CMS determines which version of its referenced entry to display:

![reference-branch-preview-behavior](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/en/tutorials/storefront/cms/reusing-content-with-references/reference-branch-preview-behavior.png)

- If the referenced entry was changed in the current branch, the preview shows the branch version.
- If it wasn't changed in the current branch, the preview shows its `main` version.
- If it was deleted in the current branch, the preview displays no referenced content.

The live storefront always displays the latest version published to `main`.

## Languages and fallback

The referenced entry is requested in the same locale as the page. Each entry applies its own locale fallback rules. The page keeps its fallback configuration, while the referenced entry uses its own localized values.

Before reusing an entry, make sure it supports the locales used by the pages that reference it. For more information, see [Understanding locale fallback rules](/en/docs/tutorials/understanding-locale-fallback-rules).

## Checking where content is used

When you open an entry referenced by other entries, the **Referenced by** panel shows where it is used. Check this list before changing or deleting shared content.

![referenced-by-entry](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/en/tutorials/storefront/cms/reusing-content-with-references/referenced-by-entry.gif)

For references from other accounts, the source account sees only the number of external entries that use the content. Entry names and IDs from the receiving account aren't displayed.

When you delete a referenced entry, the CMS warns how many entries reference it and explains that they will display an empty field. Deletion is still allowed. Storefronts render the affected field blank while the rest of each page continues to load.

## Deleting referenced content

The CMS warns you when you try to delete an entry that is still referenced. The warning shows how many entries reference it and identifies the affected entries, but it doesn't prevent deletion.

If you continue:

- The referenced area displays no content.  
- The rest of each page continues to load.  
- The reference remains saved in the entry that uses it.

To restore the content, restore the deleted entry or replace the reference with another entry.

If a referenced field is empty without a recent deletion, verify that the referenced entry is published to `main` and available in the requested locale.
