---
title: 'Breaking change: Changes to Checkout payment templates may affect store customizations'
slug: '2026-12-18-breaking-change-changes-to-checkout-payment-templates-may-affect-store-customizations'
hidden: true
createdAt: 2026-12-18T12:00:00.000Z
updatedAt: 2026-12-18T12:00:00.000Z
contentType: updates
productTeam: Checkout
slugEN: 2026-12-18-breaking-change-changes-to-checkout-payment-templates-may-affect-store-customizations
locale: en
announcementSynopsisEN: 'On February 15, 2027, Checkout payment method templates will start loading in a new format. CSS and JavaScript customizations applied to the content of these templates will have to be adapted before that date.'
tags:
  - Breaking change
  - Checkout
---

Starting February 15, 2027, Checkout payment method templates will be loaded using a new, faster, and more secure format. The migration will happen in phases, with each group of payment methods migrated during a separate period. Payment methods will continue to work normally, but stores that customize payment template content with CSS or JavaScript will need to update those customizations.

## What's changing?

Payment method templates, which display content for payment options such as the Brazilian payment methods Pix and boleto during the payment step in Checkout, will be loaded within an isolated area of the page (iframe). With this change:

- Only the payment methods accepted by your store will be loaded, improving Checkout performance.
- Template updates will be published faster, without having to open support tickets.

The list of payment methods displayed in Checkout won't change.

## When does the change happen?

The new format will be activated on February 15, 2027. Stores that customize payment template content must adapt their customizations by this date.

For more information, see the release note [Checkout: Change in payment templates may impact CSS and JavaScript customizations](https://developers.vtex.com/updates/release-notes/2026-12-18-checkout-change-in-payment-templates-may-impact-css-and-javascript-customizations).

## How does this affect my store?

Starting February 15, 2027, customizations applied to the content of payment templates will stop working. This includes, for example:

- Changing the colors or backgrounds of payment method content.
- Hiding all or part of the payment method content.
- Adding notices or messages within payment method content.

Customizations that only affect the payment method list, such as the order of payment options or their icons, will continue to work. Payments themselves won't be affected, and orders will continue to be processed normally.

If your store doesn't customize payment templates, no action is required.

## What needs to be done?

If your store has custom CSS or JavaScript in Checkout, ask the team or agency developing the store to:

1. Review existing customizations and identify those applied to payment templates.
2. Adapt your customizations by February 15, 2027, following the [Migrating CSS and JavaScript customizations to the new payment template model](https://developers.vtex.com/docs/guides/migrating-customizations-to-the-new-payment-template-model) guide.
3. Test the changes on a test account with the new format activated. To activate it, open a ticket with [Support](https://supporticket.vtex.com/support).

If you have any questions, contact [Support](https://supporticket.vtex.com/support).