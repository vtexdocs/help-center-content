---
title: '¿Por qué la tabla de precios no aparece para el cliente?'
excerpt: "El SKU debe estar activo y el registro del cliente en Master Data debe contener el ID de la tabla de precios. Si no, el checkout usa los precios predeterminados."
id: 2F1RtrQzy9J4fUKxu2X57e
status: PUBLISHED
createdAt: 2019-02-25T22:12:13.228Z
updatedAt: 2026-11-27T00:00:00.000Z
publishedAt: 2021-04-09T18:29:32.683Z
firstPublishedAt: 2019-02-25T22:13:55.736Z
contentType: frequentlyAskedQuestion
productTeam: Catalog
author: 5mp4SUVpZYa02A8QOqYySu
slugEN: why-isnt-the-price-table-displayed-to-the-customer
locale: es
legacySlug: por-que-la-price-table-no-aparece-para-el-cliente
---

Es posible que en algunos casos el cliente configure la tabla de precio y ella no se muestre a los clientes.

Compruebe a continuación el paso a paso:
1. Acceda al __Catálogo__.
2. Haga clic en __Productos y SKUs__.
3. Verifique que el producto en cuestión está __Activo__ y configurado para que se muestre en el sitio web.

Después de esta verificación inicial, proceda de la siguiente manera:
1. Haga clic en __Master Data__, en la _sidebar_ del Admin.
3. Haga clic para ver la lista de registros __Clientes__ en la aplicación __Profile System__.
4. Busque el __cliente__ en cuestión.
5. Compruebe si el campo __Price Table__ en el registro se llena con el valor de la Price Table deseada.

Finalmente, regrese al panel inicial.
1. Acceda a __Precios__.
2. Haga clic en __Lista de Precios__.
3. Haga clic en __Editar filtro__.
4. En Política Comercial, seleccione la __tabla de precio__ apropiada.
5. Busque el __SKU__ deseado.
6. Confirme que la __Price Table__ tiene el precio registrado.

Para saber más sobre este tema, leia o artigo [Configuración de Tablas de Precios para usuarios específicos](/es/docs/tutorials/configuracion-de-tablas-de-precios-para-usuarios-especificos).

> ℹ️ [VTEX Copilot](/es/docs/tutorials/vtex-copilot-en-el-admin-de-vtex) realiza estas verificaciones en el Admin VTEX: usando el ID del SKU y el email del cliente Copilot valida si el producto está activo, si el registro del cliente está asociado a la tabla de precios y si el SKU tiene un precio en la tabla.
