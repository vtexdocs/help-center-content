---
title: 'Breaking change: Changes to Checkout payment templates may affect store customizations'
slug: '2026-12-02-breaking-change-changes-to-checkout-payment-templates-may-affect-store-customizations'
hidden: true
createdAt: 2026-12-02T12:00:00.000Z
updatedAt: 2026-12-02T12:00:00.000Z
contentType: updates
productTeam: Checkout
slugEN: 2026-12-02-breaking-change-changes-to-checkout-payment-templates-may-affect-store-customizations
locale: en
announcementSynopsisEN: 'Starting on [DATE], Checkout payment method templates will be migrated in waves to a new format. CSS and JavaScript customizations applied to the content of these templates will need to be adapted.'
tags:
  - Breaking change
  - Checkout
---

Starting on [DATE], Checkout payment method templates will be loaded in a new format, which is faster and safer. The change will be gradual, in waves, by groups of payment methods. Payment methods will keep working normally, but stores that customize the content of payment templates with CSS or JavaScript will need to update these customizations.

## What is changing?

Payment method templates, which display the content of options such as Pix, bank invoice, and others in the payment step of Checkout, will be loaded inside an isolated area of the page (iframe). With this change:

- Only the payment methods accepted by your store will be loaded, improving Checkout performance.
- Template updates will be published faster, without requiring support tickets.

The list of payment methods displayed in Checkout doesn't change.

## When does the change happen?

The migration will happen in five waves. Pix will be the first payment method migrated, in wave 1, scheduled for [DATE]. During an adaptation period, templates will be available in both formats (the current one and the new one), so stores can adjust their customizations without interruptions.

To check which payment methods are part of each wave and their dates, see the [Checkout: Change in payment templates may impact CSS and JavaScript customizations](https://developers.vtex.com/updates/release-notes/2026-XX-XX-checkout-change-in-payment-templates-may-impact-css-and-javascript-customizations) release note.

## How does this affect my store?

Customizations applied to the content of payment templates will stop working when the corresponding payment method is migrated. This includes, for example:

- Changing colors, fonts, or backgrounds of the content of a payment method.
- Hiding the content of a payment method or part of it.
- Adding warnings or messages inside the content of a payment method.

Customizations that only change the list of payment methods, such as the order of the options or their icons, will keep working. Payments themselves won't be affected, and orders will continue to be processed normally.

If your store doesn't customize payment templates, no action is required.

## What needs to be done?

If your store has custom CSS or JavaScript in Checkout, ask the team or agency responsible for your store's development to:

1. Review the existing customizations and identify those applied to payment templates.
2. Check in the [release note](https://developers.vtex.com/updates/release-notes/2026-XX-XX-checkout-change-in-payment-templates-may-impact-css-and-javascript-customizations) in which wave each customized payment method will be migrated.
3. Adapt the customizations by following the [Migrating CSS and JavaScript customizations to the new payment template model](https://developers.vtex.com/docs/guides/migrating-customizations-to-the-new-payment-template-model) guide before the migration date of each payment method.
4. Test the changes in a test account with the new format enabled. To enable it, open a ticket with [VTEX Support](https://supporticket.vtex.com/support).

If you have any questions, contact [VTEX Support](https://supporticket.vtex.com/support).
