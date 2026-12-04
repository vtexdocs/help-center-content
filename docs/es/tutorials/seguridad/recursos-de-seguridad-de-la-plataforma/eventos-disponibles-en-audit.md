---
title: 'Eventos disponibles en Audit'
createdAt: 2022-06-22T16:05:16.214Z
updatedAt: 2026-12-04T00:00:00.000Z
contentType: tutorial
productTeam: Master Data
author: 1malnhMX0vPThsaJaZMYm2
slugEN: events-available-in-audit
locale: es
---

A continuación, verás la lista de posibles eventos disponibles en [Audit](/es/docs/tutorials/audit) para cada aplicación.

* [OMS](#oms)
* [Pedidos](#pedidos)
* [Autorización del pedido](#autorizacion-del-pedido)
* [Inventario y envio](#inventario-y-envio)
* [Catálogo (Admin)](#catalogo-admin)
* [Catálogo (API)](#catalogo-api)
* [Catálogo (Control Plane)](#catalogo-control-plane)
* [Precios](#precios)
* [Promociones](#promociones)
* [Suscripciones](#suscripciones)
* [Carteras](#carteras)
* [Tarjeta de regalo](#tarjeta-de-regalo)
* [Checkout](#checkout)
* [Portal CMS](#portal-cms)
* [Profile System](#profile-system)
* [License Manager](#license-manager)
* [VTEX ID](#vtex-id)
* [Master Data](#master-data)
* [Headless CMS (Legacy)](#headless-cms)
* [CMS](#cms)
* [Gestión de sellers](#gestion-de-sellers)
* [Site Editor](#site-editor)
* [Ad Network](#ad-network)
* [Tokens de tarjeta](#tokens-de-tarjeta)
* [Unidades organizativas](#unidades-organizativas)
* [Opciones de envío](#opciones-de-envio)
* [Agente de Optimización de Búsqueda](#agente-de-optimizacion-de-busqueda)
* [Autenticador](#autenticador)
* [Gestión de Contratos](#gestion-de-contratos)

> ℹ️ Si, en Audit, ves algún evento no incluido en esta lista, por favor, envíanos más información a través de la [página de feedback sobre documentación](https://docs.google.com/forms/d/e/1FAIpQLSfmnotPvPjw-SjiE7lt2Nt3RQgNUe10ixXZmuO2v9enOJReoQ/viewform).

> ⚠️ En el módulo Audit, al hacer clic en los filtros de auditoría puedes encontrar **Profile System** y **Billing**, además de otras aplicaciones citadas a continuación. Estas opciónes se refieren a recursos internos o funcionalidades en beta cerrada, por lo que la mayoría de las cuentas no tendrán eventos asociados.

## OMS

| Acción | Descripción del evento | Detalles del evento |
|---|---|---|
| Start Handling | Acción que le indica a VTEX que la tienda comenzó a preparar determinado pedido. Esto desencadena la continuidad del flujo de dicho pedido. | ID del pedido. |
| Change Status | Cambio en el status de un pedido. | ID del pedido. |
| Shipping Notification  | Notificación de envío de un pedido determinado.  | ID del pedido.  |
| Payment Notification | Envío de notificación de pago de un pedido determinado. | ID del pedido. |
| Save Configuration | Cambio en la configuración del módulo de pedidos. | Breve descripción del cambio. |
| Resend Last Email | Reenvío del último email relacionado con el pedido en el Centro de mensajes. | ID del pedido. |

## Pedidos

| Acción | Descripción del evento | Detalles del evento |
|---|---|---|
| Change State | Cambio en el status de un pedido. | ID del pedido. |
| Order Cancellation | Cancelación de un pedido. | ID del pedido. |
| Start Handling  | Acción que le indica a VTEX que la tienda comenzó a preparar determinado pedido. Esto desencadena la continuidad del flujo de dicho pedido.  | ID del pedido.  |
| Notify Payment | Envío de notificación de pago de un pedido determinado. | ID del pedido. |
| GetUnmaskedPersonalInformation | Lectura de información personal expuesta de determinado pedido. | ID del pedido. |
| UpdatePersonalInformation | Actualizar la información personal de determinado pedido. | ID del pedido. |

## Autorización del pedido

| Acción | Descripción del evento  | Detalles del evento  |
|---|---|---|
| Create Rule | Creación de una regla de divergencia de valores.  | ID de la regla. |
| New Dimension | Creación de dimensiones para la aprobación de pedidos, como el intervalo de valor del pedido, lista de correos electrónicos autorizados a realizar la aprobación de pedidos, entre otros.  | ID de la dimensión. |
| Delete Dimension | Exclusión de dimensiones para la aprobación de pedidos, como el intervalo de valor del pedido, lista de correos electrónicos autorizados a realizar la aprobación de pedidos, entre otros.  | ID de la dimensión. |
| Update Dimension | Actualización de dimensiones para la aprobación de pedidos, como el intervalo de valor del pedido, lista de correos electrónicos autorizados a realizar la aprobación de pedidos, entre otros.  | ID de la dimensión. |
| Update Rule | Edición de una regla de divergencia de valores.  | ID de la regla. |
| Delete Rule | Exclusión de una regla de divergencia de valores.  | ID de la regla. |

## Inventario y envio

| Acción | Descripción del evento | Detalles del evento |
|---|---|---|
| Carrier Create | Creación de transportadora. | ID de la transportadora. |
| Carrier Update | Actualización de transportadora. | ID de la transportadora. |
| Carrier Delete | Eliminación de transportadora. | ID de la transportadora. |
| Carrier Activate | Activación de transportadora. | ID de la transportadora. |
| Carrier Deactivate | Desactivación de transportadora. | ID de la transportadora. |
| Dock Create | Creación de muelle de carga. | ID del muelle de carga. |
| Dock Update | Actualización de muelle de carga. | ID del muelle de carga. |
| Dock Delete | Eliminación de muelle de carga. | ID del muelle de carga. |
| Dock Activate | Activación de muelle de carga. | ID del muelle de carga. |
| Dock Deactivate | Desactivación de muelle de carga. | ID del muelle de carga. |
| Warehouse Create | Creación de stock. | ID del stock. |
| Warehouse Update | Actualización de stock. | ID del stock. |
| Warehouse Delete | Eliminación de stock. | ID del stock. |
| warehouse deactivate | Desactivación de stock. | ID del stock. |
| Warehouse Activate | Activación de stock. | ID del stock. |
| Warehouse Deactivate | Desactivación de stock. | ID del stock. |
| warehouse deactivate | Desactivación de stock. | ID del stock. |
| Pickup Point Save | Creación o modificación del punto de recogida. | ID del punto de recogida. |
| UPDATE-ITEM-AVAILABILITY | Actualización de disponibilidad del artículo. | Cantidad anterior y nueva del artículo, ID del SKU y ID del stock. Ejemplo: `The quantity of 17_andreia-estoque-sp was updated from 30.0 to 200.0.` |
| item-availability-delete | Eliminación de la disponibilidad del artículo. | ID del SKU y ID del stock. Ejemplo: `112233_andreia-estoque-sp was deleted.` |
| Item Availability Update | Actualización de disponibilidad del artículo. | Cantidad anterior y nueva del artículo, ID del SKU y ID del stock. Ejemplo: `The quantity of 17_andreia-estoque-sp was updated from 30.0 to 200.0.` |
| Pickup Point Delete | Eliminación del punto de recogida. | ID del punto de recogida. |
| Carrier New Freight Values | Actualización de tabla de fletes. | ID de la política de envío. |
| Holiday Update | Actualización de feriado. | ID del feriado. |
| Polygon Create | Creación de polígono. | ID del polígono. |
| Polygon Delete | Eliminación de polígono. | ID del polígono. |
| Polygon Activate | Activación de polígono. | ID del polígono. |
| Polygon Deactivate | Desactivación de polígono. | ID del polígono. |
| Holiday Create | Creación de feriado. | ID del feriado. |
| Holiday Delete | Eliminación de feriado. | ID del feriado. |
| Reservation Create | Creación de reserva de SKU. | Cantidad del artículo, ID del SKU y ID del stock. Ejemplo: `A quantity of 1.0 from 1_1_1 was reserved.` |
| Reservation Cancel | Cancelación de reserva de SKU. | Cantidad del artículo, ID del SKU y ID del stock. Ejemplo: `The reservation of 1.0 from 2000534_1_1 was canceled.` |

## Catálogo (Admin)

| Acción | Descripción del evento | Detalles del evento |
|---|---|---|
| Product Activation | Activación del producto. Este evento se registra únicamente cuando se realizan cambios en el Admin. Los cambios realizados en plantillas no se registran en este evento. | ID del producto. |
| Product Commercial Condition Change | Cambios en las condiciones comerciales de un producto. | ID del producto y lista de las condiciones modificadas. |
| SKU Attachment Association | Asociación de un adjunto a un SKU. | ID del SKU, nombre e ID del adjunto. |
| Archive Upload | Envío de archivo. | Nombre de archivo. |
| Field Activation | Activación de campo de catálogo. | Nombre, ID y status del campo. |
| SKU Seller Binding | Conexión de un SKU con un seller. | ID del seller, ID del SKU en el catálogo del seller e ID del SKU en el catálogo del marketplace. |
| SKU Seller Unbinding | Eliminación de la conexión entre un SKU y un seller. | ID del seller, ID del SKU en el catálogo del seller e ID del SKU en el catálogo del marketplace. |
| SKU Seller Removal | Eliminación del SKU del seller. | ID del SKU en el catálogo del seller. |

## Catálogo (API)

| Acción | Descripción | Detalles del evento |
|---|---|---|
|  SKU Seller Binding Removal | Eliminación de enlace de SKU. | ID del SKU en seller y ID del seller. |
| Seller Update | Actualización de seller. | ID del seller. |
| Seller Creation | Creación de seller. | ID del seller. |
| SKU Seller Binding Activation | Activación de vinculación de SKU. | ID del SKU en seller y ID del seller. |
| SKU Seller Binding Inactivation | Inactivación de vinculación de SKU. |  ID del SKU en seller y ID del seller. |
| GiftCard Create | Creación de una tarjeta de regalo nativa. | ID de la tarjeta de regalo e ID del autor de la acción. |
| GiftCard List All Paged | Consulta del listado de tarjetas de regalo. | ID del autor de la acción y los IDs de las tarjetas de regalo. |
| Create Sales Channel | Creación de canal de ventas. | ID del canal de ventas. |
| Update Sales Channel | Actualización de canal de ventas. | ID del canal de ventas. |

## Catálogo (Control Plane)

| Acción | Descripción del evento | Detalles del evento |
|---|---|---|
| Product Activation | Activación de producto. | ID del producto. |
| Product Deactivation | Desactivación de producto. | ID del producto. |
| Admin Product Import | Importación de producto vía Admin. | Nombre del archivo de importación. |
| Admin Image Import | Importación de imagen vía Admin. | Nombre del archivo de importación. |
| Admin SkuSpecification Import | Importación de especificación de SKU vía Admin. | Nombre del archivo de importación. |
| Admin ProductSpecification Import | Importación de especificación de producto vía Admin. | Nombre del archivo de importación. |
| Create Brand | Creación de marca. | ID de la marca. |
| Update Brand | Actualización de marca. | ID de la marca. |
| Create Category | Creación de categoría. | ID de la categoría. |
| Update Category | Actualización de categoría. | ID de la categoría. |
| Create Attachment | Creación de adjunto. | ID del adjunto. |
| Update Attachment | Actualización de adjunto. | ID del adjunto. |
| Delete Attachment | Eliminación de adjunto. | ID del adjunto. |
| Create Field | Creación de campo de catálogo. | ID del campo. |
| Update Field | Actualización de campo de catálogo. | ID del campo. |
| Create Field Group | Creación de grupo de campos. | ID del grupo de campos. |
| Update Field Group | Actualización de grupo de campos. | ID del grupo de campos. |
| Create Field Value | Creación de valor de campo. | ID del valor del campo. |
| Update Field Value | Actualización de valor de campo. | ID del valor del campo. |
| Delete Non Structured Field | Eliminación de campo no estructurado. | ID del campo. |
| Create Product | Creación de producto. | ID del producto. |
| Update Product | Actualización de producto. | ID del producto. |
| Create Sales Policy | Creación de política comercial. | ID de la política comercial. |
| Delete Sales Policy | Eliminación de política comercial. | ID de la política comercial. |
| Create Similar Category | Creación de categoría similar. | ID de la categoría similar. |
| Delete Similar Category | Eliminación de categoría similar. | ID de la categoría similar. |
| Create Product Specification | Creación de especificación de producto. | ID de la especificación del producto. |
| Upsert Product Specification | Creación o actualización de especificación de producto. | ID de la especificación del producto. |
| Delete Product Specification | Eliminación de especificación de producto. | ID de la especificación del producto. |
| Delete All Product Specifications | Eliminación de todas las especificaciones de producto. | ID del producto. |
| Create Sku Kit | Creación de kit de SKU. | ID del kit de SKU. |
| Delete Sku Kit | Eliminación de kit de SKU. | ID del kit de SKU. |
| Create Sku Service | Creación de servicio de SKU. | ID del servicio de SKU. |
| Update Sku Service | Actualización de servicio de SKU. | ID del servicio de SKU. |
| Delete Sku Service | Eliminación de servicio de SKU. | ID del servicio de SKU. |
| Create Sku Service Type | Creación de tipo de servicio de SKU. | ID del tipo de servicio de SKU. |
| Update Sku Service Type | Actualización de tipo de servicio de SKU. | ID del tipo de servicio de SKU. |
| Delete Sku Service Type | Eliminación de tipo de servicio de SKU. | ID del tipo de servicio de SKU. |
| Create Sku Service Value | Creación de valor de servicio de SKU. | ID del valor de servicio de SKU. |
| Update Sku Service Value | Actualización de valor de servicio de SKU. | ID del valor de servicio de SKU. |
| Delete Sku Service Value | Eliminación de valor de servicio de SKU. | ID del valor de servicio de SKU. |
| Create Sku Service Type Attachment | Creación de adjunto de tipo de servicio de SKU. | ID del adjunto de tipo de servicio de SKU. |
| Delete Sku Service Type Attachment | Eliminación de adjunto de tipo de servicio de SKU. | ID del adjunto de tipo de servicio de SKU. |
| Create Sku Attachment | Creación de adjunto de SKU. | ID del adjunto de SKU. |
| Delete Sku Attachment | Eliminación de adjunto de SKU. | ID del adjunto de SKU. |
| Create Sku Complement | Creación de complemento de SKU. | ID del complemento de SKU. |
| Delete Sku Complement | Eliminación de complemento de SKU. | ID del complemento de SKU. |
| Create Supplier | Creación de proveedor. | ID del proveedor. |
| Update Supplier | Actualización de proveedor. | ID del proveedor. |
| Delete Supplier | Eliminación de proveedor. | ID del proveedor. |
| Update Report Status | Actualización de estado de reporte. | ID del reporte. |
| Create Sku | Creación de SKU. | ID del SKU. |
| Update Sku | Actualización de SKU. | ID del SKU. |
| Create Sub Collection | Creación de subcolección. | ID de la subcolección. |
| Update Sub Collection | Actualización de subcolección. | ID de la subcolección. |
| Delete Sub Collection | Eliminación de subcolección. | ID de la subcolección. |
| Create Brand Sub Collection | Creación de subcolección de marca. | ID de la subcolección de marca. |
| Delete Brand Sub Collection | Eliminación de subcolección de marca. | ID de la subcolección de marca. |
| Create Category Sub Collection | Creación de subcolección de categoría. | ID de la subcolección de categoría. |
| Delete Category Sub Collection | Eliminación de subcolección de categoría. | ID de la subcolección de categoría. |
| Create Field Value Sub Collection | Creación de subcolección de valor de campo. | ID de la subcolección de valor de campo. |
| Delete Field Value Sub Collection | Eliminación de subcolección de valor de campo. | ID de la subcolección de valor de campo. |
| Create Sku Sub Collection | Creación de subcolección de SKU. | ID de la subcolección de SKU. |
| Delete Sku Sub Collection | Eliminación de subcolección de SKU. | ID de la subcolección de SKU. |
| Create Collection | Creación de colección. | ID de la colección. |
| Update Collection | Actualización de colección. | ID de la colección. |
| Delete Collection | Eliminación de colección. | ID de la colección. |
| Bulk Sku Collection | Actualización masiva de colección de SKUs. | ID de la colección e IDs de los SKUs. |
| Import Insert Sku In Collection | Importación para insertar SKUs en una colección. | ID de la colección y nombre del archivo de importación. |
| Import Delete Sku In Collection | Importación para eliminar SKUs de una colección. | ID de la colección y nombre del archivo de importación. |
| Create Sku Ean | Creación de EAN de SKU. | ID del SKU y EAN. |
| Delete Sku Ean | Eliminación de EAN de SKU. | ID del SKU y EAN. |
| Create Sku Specification | Creación de especificación de SKU. | ID de la especificación del SKU. |
| Upsert Sku Specification Value | Creación o actualización de valor de especificación de SKU. | ID del valor de la especificación del SKU. |
| Update Sku Specification | Actualización de especificación de SKU. | ID de la especificación del SKU. |
| Delete Sku Specification | Eliminación de especificación de SKU. | ID de la especificación del SKU. |
| Delete All Sku Specifications | Eliminación de todas las especificaciones de SKU. | ID del SKU. |
| Create Sku Attribute | Creación de atributo de SKU. | ID del atributo de SKU. |
| Update Sku Attribute | Actualización de atributo de SKU. | ID del atributo de SKU. |
| Delete Sku Attribute | Eliminación de atributo de SKU. | ID del atributo de SKU. |
| Delete All Sku Attributes | Eliminación de todos los atributos de SKU. | ID del SKU. |
| Create Sku File | Creación de archivo de SKU. | ID del archivo de SKU. |
| Update Sku File | Actualización de archivo de SKU. | ID del archivo de SKU. |
| Delete Sku File | Eliminación de archivo de SKU. | ID del archivo de SKU. |
| Delete All Sku Files | Eliminación de todos los archivos de SKU. | ID del SKU. |
| Associate Sku File | Asociación de archivo de SKU. | ID del SKU e ID del archivo de SKU. |
| Disassociate Sku File | Desasociación de archivo de SKU. | ID del SKU e ID del archivo de SKU. |
| Reorder Sku Files | Reordenamiento de archivos de SKU. | ID del SKU. |
| Copy Sku Files | Copia de archivos de SKU. | IDs de los SKUs de origen y destino. |
| Create Product Form | Creación de formulario de producto. | ID del formulario de producto. |
| Update Product Form | Actualización de formulario de producto. | ID del formulario de producto. |
| Move Skus To Product | Movimiento de SKUs a otro producto. | IDs de los SKUs e ID del producto de destino. |
| Enqueue Translation | Encolado de traducción. | ID de la traducción. |
| Enqueue Product Translation | Encolado de traducción de producto. | ID del producto. |
| Create Assortment | Creación de surtido. | ID del surtido. |
| Update Assortment | Actualización de surtido. | ID del surtido. |
| Delete Assortment | Eliminación de surtido. | ID del surtido. |
| Add Included Collection Assortment | Colección incluida agregada al surtido. | ID del surtido e ID de la colección. |
| Remove Included Collection Assortment | Colección incluida eliminada del surtido. | ID del surtido e ID de la colección. |
| Add Excluded Collection Assortment | Colección excluida agregada al surtido. | ID del surtido e ID de la colección. |
| Remove Excluded Collection Assortment | Colección excluida eliminada del surtido. | ID del surtido e ID de la colección. |
| Brand Activation | Activación de marca. | ID de la marca. |
| Brand Deactivation | Desactivación de marca. | ID de la marca. |
| Category Activation | Activación de categoría. | ID de la categoría. |
| Category Deactivation | Desactivación de categoría. | ID de la categoría. |

## Precios

| Acción | Descripción | Detalles del evento |
|---|---|---|
| Put Price | Creación o modificación del precio de un SKU determinado. | ID del SKU. |
| Save Price Table | Creación o modificación de la tabla de precios. | Identificación de la tabla creada o modificada. |
| Save Price Tables | Creación o modificación de varias tablas de precios. | Identificación de las tablas creadas o modificadas. |
| Price Deleted | Eliminación del precio de un SKU determinado. | ID del SKU. |
| Save Config | Creación o modificación de la configuración del precio. | Identificación de la configuración creada o modificada. |
| Fixed Price Modified | Modificación del precio fijo. | Identificación del precio fijo modificado. |
| Put Catalog Step | Creación o modificación de una regla de precio. | Regla de precio creada o modificada. |
| Deleted Fixed Prices From Table | Eliminación del precio fijo de la lista de precios correspondiente. | Identificación de la lista y del precio eliminado. |
| Compatibility Post Prices | Modificación del precio utilizando la API de compatibilidad con el contrato de PricingV1. | Identificación del precio modificado. |
| Change Rnb Config  | Cambio en la configuración de precios para nuevas cuentas.  | Nombre de la cuenta que ha realizado el cambio. |

## Promociones

| Acción | Descripción del evento | Detalles del evento |
|---|---|---|
| Archive Coupon | Archivar un cupón. | Código del cupón. |
| Unarchive Coupon | Desarchivar un cupón. | Código del cupón. |
| Change Rate Configuration | Modificación de la configuración de la tasa. | ID de la configuración de la tasa. |
| Change Promotion Configuration | Modificación de la configuración de la promoción. | ID de la configuración de la promoción. |
| Change Coupon Configuration | Cambio en el cupón. | Código de cupón. |
| Unarchived Calculator | Desarchivar promoción o tasa. | ID de la configuración de la promoción o tasa. |
| Archived Calculator | Archivar promoción o tasa. | ID de la configuración de la promoción o tasa. |

## Suscripciones

| Acción | Descripción del evento | Detalles del evento |
|---|---|---|
| SubscriptionGroup Update | Actualización de un grupo de suscripción. | ID de grupo de suscripción. |
| Subscription Create | Creación de una suscripción. | ID de suscripción. |
| SubscriptionGroup Place Order | Creación de un pedido de suscripción dentro de un grupo de suscripción. | ID de grupo de suscripción. |
| SubscriptionGroup Retry | Ejecución de un intento de generar un ciclo de suscripción. | ID de grupo de suscripción. |
| Subscription Delete | Eliminación de una suscripción. | ID de suscripción. |
| Plan Create | Creación de un plan de suscripción en el que las tiendas pueden asociar diferentes artículos y SKU. | ID de plan de suscripción. |
| Plan Update | Actualización de un plan de suscripción, donde las tiendas pueden asociar diferentes artículos y SKUs. | ID de plan de suscripción. |
| Subscriber Fetch By Email | Auditoría de quién ha buscado los datos de perfil de un cliente de una tienda que se ha suscrito, a partir del correo electrónico del cliente. | ID del usuario que ha realizado la búsqueda. |
| SubscriptionGroup Create For Order | Creación de un grupo de suscripción para un pedido existente. | ID de grupo de suscripción. |
| Plan Delete | Eliminación de un plan de suscripción. | ID de plan de suscripción. |
| Store Payments Update | Actualización de los métodos de pago aceptados por la tienda para las suscripciones. | Nombre de la cuenta. |

## Carteras

| Acción | Descripción del evento | Detalles del evento |
|---|---|---|
| TOGGLE_WALLET | Activar o desactivar una cartera digital. | toggle-wallet-action |

## Tarjeta de regalo

| Acción | Descripción | Detalles del evento |
|---|---|---|
| LIST_GIFT_CARD | Consultar la lista de tarjetas de regalo. | list-gift-card |
| EXPORT_GIFT_CARD | Exportar tarjetas de regalo. | export-gift-card |
| EDIT_GIFT_CARD | Editar el valor de la tarjeta de regalo. | add-gift-card-value |
| CREATE_GIFT_CARD | Crear tarjeta de regalo. | create-multiple-gift-cards |
| LIST_CARDS_FROM_API | Buscar tarjetas de regalo nativas. | list-gift-card-api |
| LIST_GIFT_CARD_TRANSACTIONS | Ver las transacciones de las tarjetas de regalo. | ID de la tarjeta de regalo. |
| VIEW_GIFT_CARD_CONDITIONS | Ver las condiciones de las tarjetas de regalo. | ID de la tarjeta de regalo. |
| CREATE_GIFT_CARD_CONDITIONS | Crear condiciones de las tarjetas de regalo. | ID de la tarjeta de regalo. |
| EDIT_GIFT_CARD_CONDITIONS | Editar las condiciones de las tarjetas de regalo. | ID de la tarjeta de regalo. |
| EDIT_GIFT_CARD_CONFIGURATION | Editar la configuración de las tarjetas de regalo. | ID de la tarjeta de regalo. |
| CREATE_GIFT_CARD_CANCELLATION | Registrar la cancelación de las tarjetas de regalo. | ID de la tarjeta de regalo. |
| CREATE_GIFT_CARD_SETTLEMENT | Registrar la liquidación de las tarjeta de regalo. | ID de la tarjeta de regalo. |
| INSERT_GIFT_CARD_CREDITS | Insertar créditos en tarjeta de regalo. | ID de la tarjeta de regalo. |
| GET_UNMASKED_PII | Visualización de información de identificación personal (PII) sin enmascarar. | ID de la tarjeta de regalo. |

## Checkout

| Acción | Descripción del evento | Detalles del evento |
|---|---|---|
| SaveOrderFormConfiguration | Cambio de la configuración de OrderForm, que se encarga del funcionamiento del checkout de la tienda. | Descripción de la acción (”configurated OrderForm”) |

## Portal CMS

| Acción | Descripción del evento |  Detalles del evento |
|---|---|---|
| File Update | Actualización del archivo del portal. | Nombre e ID del archivo cambiados. |
| File Upload | Carga de archivo del portal. | Nombre de fichero cambiado. |
| File Deleted |  Eliminación de fichero. | Nombre e ID del fichero cambiados. |

## Profile System

| Acción | Descripción del evento | Detalles del evento |
|---|---|---|
| EmailRectification | Modificación de dirección de correo electrónico existente. | ID del usuario cuyo email fue rectificado. |

## License Manager

| Acción | Descripción del evento | Detalles del evento |
|---|---|---|
| Block AppToken | Bloqueo de clave de aplicación. | Clave de aplicación bloqueada. |
| Accept Sponsor Invite | Aceptación de invitaciones para ser usuario titular. | ID del usuario que aceptó la invitación. |
| Save User | Creación de nuevo usuario o modificar sus datos. | ID de usuario. |
| Save Account | Creación de cuenta o modificar la información de la misma. | Cuenta creada o modificada. |
| Change Role | Editar rol. | Rol editado. |
| Delete Role | Eliminar rol. | Rol eliminado. |
| Unblock AppToken | Bloqueo de clave de aplicación. | Clave de aplicación bloqueada. |
| Resource Access Allowed | Acceso al recurso permitido. | Clave del recurso e ID del usuario al que se le ha dado acceso. |
| Cancel Sponsor Invite | Cancelación de invitación para usuario titular. | ID de usuario invitado. |
| Delete User | Eliminar usuario. | ID del usuario eliminado. |
| Update Binding | Actualización de binding. | Binding actualizado. |
| Resource Access Denied | Acceso al recurso denegado. | Clave del recurso e ID del usuario al que se le denegó. |
| Create New AppToken | Creación de clave de aplicación. | Clave de aplicación creada. |
| Create Sponsor Invite | Crear invitación para usuario titular. | ID del usuario que recibirá la invitación. |
| Create Storefront Custom Resource | Creación de recurso personalizado de frente de tienda. | Recurso personalizado de frente de tienda creado. |
| Delete Storefront Custom Resource | Eliminación de recurso personalizado de frente de tienda. | Recurso personalizado de frente de tienda eliminado. |
| Create Storefront Custom Role | Creación de role personalizado de frente de tienda. | Role personalizado de frente de tienda creado. |
| Delete Storefront Custom Role | Eliminación de role personalizado de frente de tienda. | Role personalizado de frente de tienda eliminado. |
| Update Storefront Custom Role | Actualización de role personalizado de frente de tienda. | Role personalizado de frente de tienda actualizado. |
| DeleteApiKey | Eliminación de una clave de API. | ID de la clave de API y roles eliminados. |
| Change Account Status | Cambio del estado de la cuenta. | Nombre de la cuenta, estado anterior y nuevo estado. |
| Go Live | Transición de la cuenta al estado de producción (en operación). | Nombre de la cuenta e ID de usuario. |
| Admin Roles Report | Generación de un informe de roles administrativos de todos los tenants de la cuenta principal. | Nombre de la cuenta principal e ID de usuario. |

## VTEX ID

| Acción | Descripción del evento | Detalles del evento |
|---|---|---|
| PasswordCreated | El usuario registra una contraseña por primera vez en la tienda o en el Admin VTEX. | ID de usuario. |
| PasswordUpdated | El usuario cambia su contraseña de la tienda o del Admin VTEX. | ID de usuario. |
| UserLogin | Inicio de sesión del usuario en el Admin VTEX. | ID de usuario, login de usuario, dirección IP, audience, si el usuario es administrador, proveedor de identidad, si se utilizó MFA, host, encabezado X-Forwarded-For, agente de usuario y referer. |
| UserLogout | Cierre de sesión del usuario en el Admin VTEX. | ID de usuario, login de usuario, audience, si el usuario es administrador, host, encabezado X-Forwarded-For, agente de usuario y referer. |
| IdentityProviderChanged | Cambios en la configuración del proveedor de identidad. Por ejemplo, cuando se crea una integración OAuth personalizada, o se modifica la información de una configuración OAuth existente. | Proveedor de identidad. |
| DeleteApiToken | Eliminación de un token de API o de su enlace de acceso único. | Nombre de la clave de API, ID de usuario de la clave de API, autor, dirección IP, host e indicación de si se eliminó el token o el enlace de acceso único. |
| RenewApiToken | Renovación de un token de API, generando un nuevo token para la clave de API. | Nombre de la clave de API, autor, dirección IP y host. |
| DeleteOldApiToken | Eliminación del token de API anterior tras completar la renovación de un token de API. | Nombre de la clave de API, autor, dirección IP y host. |
| RollbackApiTokenRenewal | Reversión de la renovación de un token de API, descartando el nuevo token y manteniendo el anterior. | Nombre de la clave de API, autor, dirección IP y host. |
| Visit API token view link | Acceso al enlace de acceso único para visualizar un token de API. | ID de usuario de la clave de API, encabezado Referer, agente de usuario, encabezado X-Forwarded-For y encabezado X-Real-IP. |
| AddUserToOrganizationUnit | Adición de un usuario a una unidad organizativa. | ID de usuario, ID de la unidad organizativa y autor. |
| ApiTokenExpirationChanged | Cambio del período de recordatorio de expiración de tokens de API de la cuenta. | Período anterior, nuevo período y autor. |

## Master Data

| Acción  | Descripción  | Detalles del evento |
|---|---|---|
| ReadPersonalInformation | Lectura de información personal. Aplicable solo a las interacciones con las entidades de datos CL y AD en la interfaz del CRM. | ID del documento. |
| CreatePersonalInformation | Creación de información personal. Aplicable solo a las interacciones con las entidades de datos CL y AD en la interfaz del CRM. | ID del documento. |
| UpdatePersonalInformation | Actualización de información personal. Aplicable solo a las interacciones con las entidades de datos CL y AD en la interfaz del CRM. | ID del documento. |
| DeleteDocument | Eliminación de un documento. | ID del documento. |
| DeletePersonalInformation | Eliminación de información personal. | ID del documento. |
| SearchPersonalInformation | Búsqueda de información personal. Aplicable solo a las interacciones con las entidades de datos CL y AD en la interfaz del CRM. | Detalles de la consulta de búsqueda. |
| UpdateSchema | Creación o edición de schema en Master Data v2. | Nombre del schema. |
| DeleteSchema | Eliminación de schema en Master Data v2. | Nombre del schema. |

## Headless CMS (Legacy)

| Acción | Descripción | Detalles del evento |
|---|---|---|
| TRY_PUBLISHING | Intento de publicar una página. | ID del evento. |
| TRY_PUBLISH_IN_RELEASE | Intento de publicar un release. | ID del evento. |
| TRY_UNPUBLISHING | Intento de despublicar una página. | ID del evento. |
| RESTORE_CONTENT | Restauración de contenido. | ID del evento. |
| TRY_UPDATING_DRAFT | Intento de actualizar un borrador. | ID del evento. |
| TRY_UNPUBLISHING_AND_OVERWRITING | Intento de despublicar y sobrescribir una página. | ID del evento. |
| done.invoke.deleteContent | Eliminación de contenido. | ID del evento. |
| done.invoke.deleteContentVariant | Eliminación de una versión del contenido. | ID del evento. |
| Create new media | Creación de archivo multimedia. | ID del evento. |
| Delete media | Eliminación de archivo multimedia. | ID del evento. |

En la columna **Acción**, todos los eventos de Headless CMS (Legacy) también muestran la siguiente información:

* **CONTENT_ID:** código identificador único de contenido.
* **VARIANT_ID:** código identificador único de la versión del contenido.
* **WORKSPACE**: workspace en el que se realizó el cambio.

## CMS

| Acción | Descripción del evento | Detalles del evento |
|---|---|---|
| entry.delete | Eliminación de una entry en Content Platform. | ID de la entry. |
| branch.create | Creación de un branch en Content Platform. | ID del branch. |
| branch.update | Actualización de un branch en Content Platform. | ID del branch. |
| branch.delete | Eliminación de un branch en Content Platform. | ID del branch. |
| branch.merge | Merge de un branch en Content Platform. | ID del branch. |
| branch.merge_scheduled | Programación del merge de un branch en Content Platform. | ID del branch. |
| branch.merge_unscheduled | Cancelación del merge programado de un branch en Content Platform. | ID del branch. |
| store.create | Creación de una store en Content Platform. | ID de la store. |
| store.update | Actualización de una store en Content Platform. | ID de la store. |
| store.default_locale_change | Cambio del locale predeterminado de una store en Content Platform. | ID de la store y locale. |
| store.locale.create | Creación de un locale en una store de Content Platform. | ID de la store y locale. |
| store.locale.update | Actualización de un locale en una store de Content Platform. | ID de la store y locale. |
| store.locale.activate | Activación de un locale en una store de Content Platform. | ID de la store y locale. |
| store.locale.deactivate | Desactivación de un locale en una store de Content Platform. | ID de la store y locale. |
| media.upload | Carga de un archivo multimedia en Content Platform. | ID del archivo multimedia. |
| media.create | Creación de un asset multimedia en Content Platform. | ID del archivo multimedia. |
| media.delete | Eliminación de un asset multimedia en Content Platform. | ID del archivo multimedia. |
| schema.publish | Publicación de un schema en el Schema Registry de Content Platform. | ID del schema. |

## Gestión de sellers

| Acción | Descripción | Detalles del evento |
|---|---|---|
| Update Seller | Edición de seller. | Seller ID. |
| Save Seller | Creación de seller. | Seller ID. |

## Site Editor

| Acción | Descripción del evento | Detalle del evento |
|---|---|---|
| Schedule change | Programa la edición de contenido. | ID de entidad modificado. |
| Edit content block | Edita el bloque de contenido. | ID de entidad modificado. |
| Create content block | Creación de bloco de conteúdo. | ID de entidad modificado. |
| Activate content block version | Activa la versión del bloque de contenido. | ID de entidad modificado. |
| Reset content block version | Restablece la versión del bloque de contenido. | ID de entidad modificado. |
| Delete content block version | Elimina la versión del bloque de contenido. | ID de entidad modificado. |
| Edit style | Edita el estilo. | ID de entidad modificado. |
| Create new style | Crea un nuevo estilo. | ID de entidad modificado. |
| Select main style | Selecciona el estilo principal. | ID de entidad modificado. |
| Delete style | Elimina el estilo. | ID de entidad modificado. |
| Copy binding content | Copia el contenido vinculado. | ID de entidad modificado. |

## Ad Network

| Acción | Descripción del evento | Detalles del evento |
|---|---|---|
| Create ads | Creación de un nuevo anuncio. | ID del anuncio. |
| Create campaign | Creación de una nueva campaña. | ID de la campaña. |
| Update ads | Actualización de un anuncio. | ID del anuncio. |
| Update campaign | Actualización de una campaña. | ID de la campaña. |

## Tokens de tarjeta

| Acción | Descripción del evento | Detalles del evento |
|---|---|---|
| CreateToken | Creación de un nuevo token de tarjeta. | ID del token de tarjeta, perfil del cliente asociado al token y acción realizada. |
| GetToken | Lectura de un token de tarjeta. | ID del token de tarjeta, perfil del cliente asociado al token y acción realizada. |
| UpdateToken | Actualización de un token de tarjeta. | ID del token de tarjeta, perfil del cliente asociado al token y acción realizada. |
| DeleteToken | Eliminación de un token de tarjeta. | ID del token de tarjeta, perfil del cliente asociado al token y acción realizada. |

## Unidades organizativas

| Acción | Descripción del evento | Detalles del evento |
|---|---|---|
| RemoveValueFromScope | Eliminación de valores de un alcance de una unidad organizacional. | ID del alcance. |
| DeleteOrganizationScope | Eliminación de un alcance de una unidad organizacional. | ID del alcance e ID de la unidad organizacional. |
| DeleteOrganizationScopes | Eliminación de todos los alcances de una unidad organizacional. | ID de la unidad organizacional. |
| SaveOrganizationUnitScope | Creación de un alcance para una unidad organizacional. | ID del alcance creado e ID de la unidad organizacional. |
| UpdateOrganizationUnitScope | Actualización de un alcance de una unidad organizacional. | ID del alcance actualizado e ID de la unidad organizacional. |
| DeleteOrganizationUnit | Eliminación de una unidad organizacional. | ID de la unidad organizacional. |
| SaveOrganizationUnit | Creación de una unidad organizacional. | ID de la unidad organizacional. |
| UpdateOrganizationUnit | Actualización del nombre de una unidad organizacional. | ID de la unidad organizacional. |
| MoveOrganizationUnit | Creación de una jerarquía entre unidades organizacionales. | ID de la unidad organizacional superior e ID de la unidad organizacional inferior. |

## Opciones de envío

> ℹ️ [Opciones de envío](/es/docs/tutorials/opciones-de-envio) está en fase de open beta. Estos eventos solo se registran en cuentas que usan Opciones de envío. En las demás cuentas, la búsqueda por esta aplicación no devuelve resultados.

| Acción | Descripción del evento | Detalles del evento |
|---|---|---|
| DELIVERY_OPTION_CREATE | Creación manual de una opción de envío. No hay estado anterior de la opción de envío. | ID de la opción de envío. |
| DELIVERY_OPTION_UPDATE | Actualización de una opción de envío existente, ya sea por la edición de campos o por su activación o desactivación. La activación y la desactivación solo se registran cuando el estado cambia efectivamente. | ID de la opción de envío. |
| DELIVERY_OPTION_DELETE | Eliminación de una opción de envío. El evento registra el estado de la opción de envío inmediatamente antes de la eliminación. | ID de la opción de envío. |
| DELIVERY_OPTION_UPDATE_ACCOUNT_CONFIG | Actualización de la configuración de cuenta de Opciones de envío, como el filtro en la página de listado de productos y las preferencias de visualización en la vitrina. La entidad auditada es la configuración de la cuenta, no una opción de envío individual. | Nombre de la cuenta. |
| DELIVERY_OPTION_CHANGED_FILTER | Cambio en las opciones de envío usadas como filtro en la vitrina. | ID de la opción de envío. |
| DELIVERY_OPTION_AUTOGENERATE_CREATE | Creación de una opción de envío mediante el flujo de generación automática, a partir de una sugerencia. Las opciones de envío generadas automáticamente siempre se crean como inactivas, a la espera de revisión manual. | ID de la opción de envío. |
| DELIVERY_OPTION_AUTOGENERATE_UPDATE | Edición manual de una opción de envío generada automáticamente en un campo distinto del estado, que deja de tratarse como generada por la plataforma. Cambiar solo el estado no genera este evento. | ID de la opción de envío. |

## Agente de Optimización de Búsqueda

| Acción | Descripción del evento | Detalles del evento |
|---|---|---|
| CreateSynonymRule | Creación de una regla de sinónimo unidireccional. | ID de la regla, términos (izquierda y derecha), locales y si la regla está activa. |
| CreateBidirectionalSynonymRule | Creación de una regla de sinónimo bidireccional. | ID de la regla, términos (izquierda y derecha), locales y si la regla está activa. |
| DeleteSynonymRule | Eliminación de una regla de sinónimo. | ID de la regla. |
| ActivateSynonymRule | Activación de una regla de sinónimo. | ID de la regla. |
| DeactivateSynonymRule | Desactivación de una regla de sinónimo. | ID de la regla. |
| CreateRedirect | Creación de una regla de redireccionamiento de búsqueda. | ID del redireccionamiento, términos de origen, ruta de destino, conjunción, modo de coincidencia, locales y si el redireccionamiento está activo. |
| CreateMerchandisingRule | Creación de una regla de merchandising. | ID de la regla, nombre de la regla, condiciones, acciones, período, locales y si la regla está activa. |
| DeactivateMerchandisingRule | Desactivación de una regla de merchandising. | ID de la regla, nombre de la regla, términos de activación, período, locales y si la regla está activa. |

## Autenticador

| Acción | Descripción del evento | Detalles del evento |
|---|---|---|
| DelegationCreated | Creación de una delegación que otorga a un usuario permiso para actuar en nombre de otro usuario de la misma unidad organizativa, durante un período determinado. | ID de la delegación, ID de la unidad organizativa, ID del usuario original, ID del usuario delegado y período. |
| DelegationUpdated | Actualización del período de una delegación. | ID de la delegación y período. |
| DelegationRevoked | Revocación de una delegación antes de la fecha de finalización. | ID de la delegación. |
| ImpersonationSuccess | Suplantación exitosa de un usuario mediante un intercambio de token on-behalf-of (OBO). | ID del usuario original, ID del usuario delegado, tipo de suplantación, ID de la delegación e ID de la unidad organizativa. |
| ImpersonationFailed | Intento fallido de suplantación de un usuario mediante un intercambio de token on-behalf-of (OBO). | ID del usuario original, ID del usuario delegado, tipo de suplantación, ID de la delegación, ID de la unidad organizativa y motivo del fallo. |

## Gestión de Contratos

> ℹ️ Estos eventos cubren creaciones, actualizaciones y eliminaciones de un contrato y de los registros asociados a él. Las mismas acciones incluyen cambios hechos en Gestión de Contratos y cambios confirmados por el Agente de gestión de contratos. `DENIED_ATTEMPT` registra una escritura rechazada por falta de permiso. El evento no significa que el registro haya cambiado y no incluye los valores de los campos.

| Acción | Descripción del evento | Detalles del evento |
|---|---|---|
| CREATE_CONTRACT | Creación de un contrato. | ID del contrato y los campos guardados en el contrato. |
| UPDATE_CONTRACT | Actualización de un contrato. | ID del contrato y cada campo modificado, con el valor antes y después del cambio. |
| DELETE_CONTRACT | Eliminación de un contrato. | ID del contrato y los valores de los campos inmediatamente antes de la eliminación. |
| CREATE_ADDRESS | Creación de una dirección en un contrato. | ID del contrato y los campos guardados en la dirección. |
| UPDATE_ADDRESS | Actualización de una dirección de un contrato. | ID del contrato, ID de la dirección y cada campo modificado, con el valor antes y después del cambio. |
| DELETE_ADDRESS | Eliminación de una dirección de un contrato. | ID del contrato, ID de la dirección y los valores de los campos inmediatamente antes de la eliminación. |
| CREATE_LOCATION | Creación de una ubicación de entrega en una dirección de contrato. | ID del contrato y los campos guardados en la ubicación. |
| UPDATE_LOCATION | Actualización de una ubicación de entrega de una dirección de contrato. | ID del contrato, ID de la ubicación y cada campo modificado, con el valor antes y después del cambio. |
| DELETE_LOCATION | Eliminación de una ubicación de entrega de una dirección de contrato. | ID del contrato, ID de la ubicación y los valores de los campos inmediatamente antes de la eliminación. |
| CREATE_RECIPIENT | Creación de un destinatario en un contrato. | ID del contrato y los campos guardados en el destinatario. |
| UPDATE_RECIPIENT | Actualización de un destinatario de un contrato. | ID del contrato, ID del destinatario y cada campo modificado, con el valor antes y después del cambio. |
| DELETE_RECIPIENT | Eliminación de un destinatario de un contrato. | ID del contrato, ID del destinatario y los valores de los campos inmediatamente antes de la eliminación. |
| CREATE_PAYMENT_METHOD | Creación de un medio de pago o de un grupo de pago en un contrato. | ID del contrato y los campos guardados en el registro. |
| UPDATE_PAYMENT_METHOD | Actualización de un medio de pago o de un grupo de pago de un contrato. | ID del contrato, ID del registro y cada campo modificado, con el valor antes y después del cambio. |
| DELETE_PAYMENT_METHOD | Eliminación de un medio de pago o de un grupo de pago de un contrato. | ID del contrato, ID del registro y los valores de los campos inmediatamente antes de la eliminación. |
| CREATE_ASSORTMENT | Creación de un surtido o de una colección en un contrato. | ID del contrato y los campos guardados en el registro. |
| UPDATE_ASSORTMENT | Actualización de un surtido o de una colección de un contrato. | ID del contrato, ID del registro y cada campo modificado, con el valor antes y después del cambio. |
| DELETE_ASSORTMENT | Eliminación de un surtido o de una colección de un contrato. | ID del contrato, ID del registro y los valores de los campos inmediatamente antes de la eliminación. |
| CREATE_PRICE_TABLE | Creación de una tabla de precios en un contrato. | ID del contrato y los campos guardados en la tabla de precios. |
| UPDATE_PRICE_TABLE | Actualización de una tabla de precios de un contrato. | ID del contrato, ID de la tabla de precios y cada campo modificado, con el valor antes y después del cambio. |
| DELETE_PRICE_TABLE | Eliminación de una tabla de precios de un contrato. | ID del contrato, ID de la tabla de precios y los valores de los campos inmediatamente antes de la eliminación. |
| DENIED_ATTEMPT | Intento de crear, actualizar o eliminar un registro de Gestión de Contratos rechazado por falta de permiso. | ID del contrato, la operación intentada, el motivo del rechazo y los nombres de los campos enviados en la solicitud. Los valores de los campos no se registran. |

