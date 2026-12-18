---
title: 'Configurar pago con Addi'
id: 7FhMbT3hN2i5je74lqx6QI
status: PUBLISHED
createdAt: 2022-02-14T12:22:11.957Z
updatedAt: 2024-01-23T18:29:23.380Z
publishedAt: 2024-01-23T18:29:23.380Z
firstPublishedAt: 2022-02-14T15:04:37.219Z
contentType: tutorial
productTeam: Financial
author: 6DODK49lJPk3yvcoe6GB6g
slugEN: setting-up-payments-with-addi
legacySlug: configurar-pago-con-addi
locale: es
subcategoryId: 3tDGibM2tqMyqIyukqmmMw
---

En VTEX es posible la integración con el proveedor de pagos Addi. Con este proveedor, tu tienda puede realizar ventas a plazos sin tarjeta de crédito.

Para configurar Addi, siga los pasos a continuación:

1. En el Admin VTEX, accede a __Configuración de la tienda > Pago > Proveedores__, o escribe __Proveedores__ en la barra de búsqueda en la parte superior de la página.
2. En la pantalla de proveedores, haga clic en el botón `Nuevo proveedor`.
3. Escriba el nombre __Addi__ en la barra de búsqueda y haga clic en el nombre del proveedor.
4. Rellene los campos de registro __Application Key__ y __Application Token__ con los datos proporcionados por Addi.
5. En __Country of Operation__, seleccione el país donde operará el conector.
6. Si desea utilizar [split de pagos](/es/docs/tutorials/split-de-pagos) en su tienda, seleccione la opción __Activar split de cobros y enviar destinatarios de pago__ e indique el __Responsable de cargos de procesamiento de pagos__ y el __Responsable de contracargos__ (marketplace, sellers o marketplace y sellers).
7. Haga clic en __Guardar__.

## Configurar condición de pago
1. En el Admin VTEX, accede a **Configuración de la tienda** > **Pago** > **Configuración**, o escribe **Configuración** en la barra de búsqueda en la parte superior de la página.
2. En la pestana __Condiciones de pago__, haga clic en el botón __+__.
3. Elige la condición de pago __Addi__.
4. Rellene el campo __Nombre de la regla__ con un nombre de su elección para su identificación.
5. Active la condición en el campo __Status__.
6. Si desea utilizar un sistema antifraude, seleccione la opción __Utilizar antifraude__.
7. Si desea, puede [configurar condiciones especiales de pago](/es/tutorial/condiciones-especiales--tutorials_456?&utm_source=autocomplete#).
8. Haga clic en __Guardar__.

Después de seguir los pasos indicados, Addi puede tardar hasta 10 minutos en aparecer en el checkout de tu tienda como una opción de pago.
