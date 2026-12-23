---
title: 'Adding a seller'
id: tutorials_392
status: PUBLISHED
createdAt: 2017-04-27T22:07:15.357Z
updatedAt: 2025-01-06T15:48:19.897Z
publishedAt: 2025-01-06T15:48:19.897Z
firstPublishedAt: 2017-04-27T23:03:22.826Z
contentType: tutorial
productTeam: Channels
author: 2p7evLfTcDrhc5qtrzbLWD
slugEN: adding-a-seller
legacySlug: configuring-the-seller
locale: en
subcategoryId: 2xWRgEIlR2ookieEmm4KQu
---

*Seller management* is the module where marketplace operators can manage sellers and invite them to connect to the marketplace and sell their products. In this module, it is possible to invite different types of sellers, as follows:

- VTEX Store [Seller Management](/en/docs/tutorials/seller-management) is the page where marketplace operators add sellers, enter their information, and manage their status. This article will guide you through the steps needed to add a new seller. Information entered when creating a seller is not visible on the marketplace storefront and is only viewed by marketplace users at their VTEX Admin at **Marketplace > Management**.

To add an unidentifiable seller, aka [white label seller](/en/docs/tutorials/white-label-seller), this model must be covered by your contract with VTEX. With an active franchise account contract, create the accounts directly in the VTEX Admin under **Marketplace > Seller Management**. See the step-by-step guide in [Create franchise accounts from Admin](/en/docs/tutorials/create-franchise-accounts-from-admin). Every franchise account is created as a white label seller. It is not possible to change the seller type after its creation. 

> ℹ️ If you want to find new partners to sell in your marketplace, use the **Find sellers,** which facilitates the identification and the communication between marketplaces and sellers operating in the VTEX ecosystem, as well as certified partners.

1. In your VTEX Admin, go to **Marketplace > Management.**    
2. Click `Add Seller`.      
3. Choose an integration type between the **VTEX Seller** and the **External Seller**.    
4. Complete the fields, as described below.     
5. Click `Save`.     

**Integration**
- **VTEX seller’s account**: Enter the [account name](/en/docs/tutorials/what-is-an-account-name) of the seller.  
- **Affiliate ID**: Enter the identification code of the [affiliate](/en/docs/tutorials/configuring-affiliates), defined by the seller when adding their marketplace. It always consists of three consonants, whether they are repeated or not. Vowels are not accepted.  
- **Pause seller after creation**: Select the checkbox so that the seller is created as `Paused`. By selecting this box, you can add the seller, catalog their offers and run all the necessary tests before making them available on your storefront to take orders.  

**Exclusive fields for the integration of external sellers**
- **Fulfillment URL**: URL of the API responsible for fulfilling the seller's orders. It must be informed by the seller to the marketplace.  
- **User**: Username, if you are using a hub to integrate with the external seller.   
- **Password**: User password, if you are using a hub to integrate with the external seller.  

**Basic seller information**
- **Seller name**: Name of the store that will sell in your marketplace.  
- **Seller ID**: Code for internal identification of the seller. The seller can create whatever ID is best for them, but the code will not be editable afterwards. Rules for creating the code:    
    - Do not insert spaces or special characters.  
    - Preferably, use only lowercase letters, as the field is case-sensitive.
    - Use up to 50 characters.  
    - Avoid using only the word “list” as your ID.  
    - For white label sellers, the ID has to start with the [account name](/en/docs/tutorials/what-is-an-account-name) of the marketplace, followed by the code of your choice. E.g., marketplaceseller1.  
- **Seller groups**: Keyword that identifies the group the seller belongs to, to be filtered in the sellers list. Define a new keyword to create a new group or repeat one already used to link the seller to one or more existing groups. You can create groups for comprehensive sellers, franchise accounts, third party sellers, premium partners, or any other category that applies to your business. Know more in [Seller Management](/en/docs/tutorials/seller-management).

**Trade agreements**
- **Marketplace sales channels**: Select the [sales channels](/en/docs/tutorials/how-trade-policies-work) that are valid for the seller to link your products and sales conditions to different contexts. For example, a sales channel used on the website and a sales channel used in an app.    
- **Product commissioning**: Define the commissioning percentage that applies to the seller's products.  
- **Shipping commissioning**: Define the commissioning percentage that applies to the shipping cost of the seller's orders.  
- **Add commissioning by category**: When checking this option, select the categories from your catalog that will have specific commissioning percentages associated with the seller. You can define the commissioning percentage by product and/or shipping for the selected category.   
- **Enable seller share in purchases with shopping vouchers**: Field that allows the use of marketplace shopping vouchers on seller products, when sellers process payments. It identifies purchases made with a gift card so that only the final price (with the due discounts applied) is paid to the seller. When payments are only processed by the marketplace, this field is not applicable.   

**Additional information**

- **Add logo**: Upload the image of the seller's logo in PNG, JPG, or JPEG format. The acceptable size is up to 500kb.  
- **CNPJ (Company registration number):** Company registration number of the seller.   
- **Email**: Email address of the manager in charge.  
- **Description:** Text that identifies the seller. It must be written with a commercial tone, as the content can appear in the marketplace window display when customizing the CMS.  
- **Delivery policy**: Text describing the delivery policy previously agreed upon by the marketplace and the seller.  
- **Exchanges and returns**: Text describing the exchange and return policy previously agreed upon by the marketplace and the seller.  
- **Privacy and security policy**: Text describing the security policy previously agreed upon by the marketplace and the seller.  

> ℹ️ In the new version of the page, released on 2022, we have removed the Catalog Endpoint field from the screen, as it is no longer needed for integration with new sellers. If necessary, it is still possible to manage the fields via API.

Once you have filled out the form and clicked **Save**, your seller will be added to the marketplace. To complete your store's configuration as a marketplace, you must also [map brands, categories, and specifications from the seller's catalog](/en/docs/tutorials/mapping-categories-and-brands-for-the-marketplace) and [approve the ads added](/en/docs/tutorials/manual-sku-cataloging).

## Learn more

- [Creating a sales channel](/en/docs/tutorials/creating-a-trade-policy)  
- [Seller management](/en/docs/tutorials/seller-management)
- [Configuring a VTEX marketplace](/en/docs/tutorials/configuring-vtex-marketplace)  
- [Actions for a VTEX marketplace operation](/en/docs/tutorials/actions-for-vtex-marketplace-operation) 

