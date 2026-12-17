---
title: 'Create franchise accounts from Admin'
status: PUBLISHED
createdAt: 2026-12-02T16:30:00.000Z
updatedAt: 2026-12-15T12:00:00.000Z
publishedAt: 2026-12-15T12:00:00.000Z
contentType: tutorial
productTeam: Channels
slugEN: create-franchise-accounts-from-admin
locale: en
subcategoryId: 3vhg10rO4MSmy06KeIYMIa
---

A franchise account is a VTEX account linked to your brand's main account, used to register physical stores, franchisees, or representatives of your network. It inherits the catalog from the main account and has its own logistics and order management to deliver products sold in the brand's ecommerce, and the merchant creates these accounts directly in the VTEX Admin. This article covers the main account's requirements, how to fill out the request, and what happens after submission.

## Before you begin

- The main account must have a contract eligible for creating VTEX Franchises.
- The main account must be active.
- The main account can't have outstanding invoices.
- A franchise account can't create other franchise accounts. Always use the main account to make the request.
- Your user must have both the **Create Franchise Account** and **Save Seller** resources, [License Manager resources](/en/docs/tutorials/license-manager-resources), to add sellers in the Admin. The **Create Franchise Account** resource is enabled by default in the [Owner (Admin Super)](/en/docs/tutorials/roles) role. The **Create Franchise Account** resource belongs to the **Billing** product (**Franchise Account** category), and the **Save Seller** resource belongs to the **Seller Register** product (**Seller Administration** category). To grant these permissions to a non-Super Admin user, include the resources in a [role](/en/docs/tutorials/roles) for that user.

> ℹ️ To include the **Create Franchise Account** and **Save Seller** resources in a role, follow the instructions in [Creating a custom role](/en/docs/tutorials/creating-a-role#creating-a-custom-role). To create or edit a role, the administrator must have the **User Administrator - RESTRICTED** role and also a role with resources from the same product.

> ⚠️ Each franchise account created is added to your contract and may generate charges.
> If you haven't agreed on a franchise account price in your contract, open a ticket with support and select **Commercial**.

## How to create franchise accounts

You can create up to five franchise accounts at a time. Follow the instructions below:

1. In the VTEX Admin, go to **Marketplace > Management** or type **Seller management** in the search bar.
2. On the **Seller management** page, click `+ Add`.
3. Click the **VTEX Franchise** card.
4. Fill in the information for each account. See how to fill out the [form fields](#form-fields) below.
5. Click `Continue`.
6. In the confirmation window, review the accounts that will be created and click `Create accounts`.

![Step-by-step guide to creating franchise accounts in the Admin: opening Add seller, choosing VTEX Franchise, filling out the form, confirming the creation, and tracking the notice in the seller list](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/omnichannel/visão-geral-de-omnichannel/criar-contas-franquia-pelo-admin_passo-a-passo.gif)

To include another account in the same submission, click the `Add another account` button; to remove an account from the form, click the trash icon <i class="far fa-trash-alt" aria-hidden="true"></i> next to the account you want to remove.

![Form with 5 accounts, with the Add another account button disabled](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/omnichannel/visão-geral-de-omnichannel/criar-contas-franquia-pelo-admin_7.png)

### Form fields

To create a franchise account, you must fill out all the form fields. See how to fill them out correctly below:

> ⚠️ The fields are validated as you fill them out. If a value is incorrect, the error message appears below the field.

| Field | What to enter | Rules |
| --- | --- | --- |
| **Account name** | Defines the Admin URL of the franchise account, in the format `{accountName}.myvtex.com/admin`. This name can't be changed after creation. | Contain only lowercase letters and numbers.<br>Start with a letter.<br>Be between 3 and 50 characters long.<br>Not already be the name of an existing account. |
| **Responsible person's name** | Person who will receive access to the account. | Enter a first and last name, without numbers. |
| **Responsible person's email** | Email that will receive the access instructions and will be the master user of the franchise account. | Enter a valid email. |

After confirming the submission, the creation process takes up to five minutes. When the request is accepted, the responsible persons receive an email with access to the franchise account within five minutes, and you're redirected to the seller list, where the **Franchise account creation in progress** notification appears.

### When an account can't be created

If the main account doesn't meet a requirement, the creation is declined and the form is kept, with no account created. In this case, the **Accounts couldn't be created** window appears, with the reason.

![Accounts couldn't be created window, with the outstanding invoices notice](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/omnichannel/visão-geral-de-omnichannel/criar-contas-franquia-pelo-admin_9.png)

If only some accounts are created, the **Some accounts were created** window shows which ones were removed from the form. The accounts that remain in the form weren't created: correct the indicated data and submit again.

![Seller list with the Franchise account creation in progress notice](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/omnichannel/visão-geral-de-omnichannel/criar-contas-franquia-pelo-admin_8.png)

## Learn more

- [What is a franchise account?](/en/docs/tutorials/what-is-a-franchise-account)
- [White label seller](/en/docs/tutorials/white-label-seller)
- [Seller management](/en/docs/tutorials/seller-management)
- [Adding a seller](/en/docs/tutorials/adding-a-seller)
- [Accounts and architecture](/en/docs/tracks/accounts-and-architecture)
- [Roles](/en/docs/tutorials/roles)
- [License Manager resources](/en/docs/tutorials/license-manager-resources)