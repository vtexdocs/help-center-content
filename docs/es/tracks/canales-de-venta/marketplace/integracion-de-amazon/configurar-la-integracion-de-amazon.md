---
title: 'Configurar la integración de Amazon'
id: 5J9CWPIbYQdAegJJWGsxan
status: PUBLISHED
createdAt: 2019-02-28T23:11:28.346Z
updatedAt: 2026-12-04T18:30:00.000Z
publishedAt: 2023-09-22T20:17:01.064Z
firstPublishedAt: 2019-02-28T23:12:37.347Z
contentType: trackArticle
productTeam: Channels
slugEN: configuring-the-amazon-integration
locale: es
trackId: 6sgd4Pagy3wNsWKBvmIFrP
trackSlugEN: integracion-de-amazon
order: 6
---

Una vez que hayas preparado tu tienda en VTEX y en Amazon, debes configurar la integración entre ambas. La integración se configura en el Admin de VTEX.

> ℹ️ La integración utiliza la API de vendedores de Amazon (SP-API). Por eso, los campos de configuración no solicitan el ID del vendedor ni un token de autorización. La autorización de VTEX se realiza mediante una redirección a Seller Central, como se describe en [Configuración de la cuenta de Amazon](/es/docs/tracks/configuracion-de-la-cuenta-amazon).

## Antes de empezar

Completa los pasos anteriores de la ruta:

- [Crear la cuenta de seller y autorizar VTEX en Amazon](/es/docs/tracks/configuracion-de-la-cuenta-amazon).
- [Definir la política comercial y la estrategia de envío en VTEX](/es/docs/tracks/configuracion-de-la-plataforma-vtex).
- Recomendado: [configurar la regla de Divergencia de precios](/es/docs/tracks/configurar-regla-de-divergencia-de-precios-amazon).

## Configurar el conector

1. En el Admin de VTEX, ve a **Marketplace > Conexiones > Marketplaces e integraciones**.
2. En la fila de Amazon, haz clic en `Conectar`. Si la integración ya está conectada, el botón que se muestra es `Editar`.

![Lista de marketplaces e integraciones con Amazon](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/es/tracks/canales-de-venta/marketplace/integracion-de-amazon/configurar-la-integracion-de-amazon_1.png)

3. En la página de Amazon, comprueba que se muestre el estado **Estás autenticado**. Si no aparece, completa primero la [autorización de VTEX en Amazon](/es/docs/tracks/configuracion-de-la-cuenta-amazon#autorizar-vtex-en-el-panel-de-amazon).

![Página de configuración de Amazon con el estado Estás autenticado](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/es/tracks/canales-de-venta/marketplace/integracion-de-amazon/configurar-la-integracion-de-amazon_2.png)

4. En la sección **Configuración**, haz clic en `Editar`.
5. Completa los campos que se describen en la siguiente sección (los marcados con * son obligatorios) y haz clic en `Guardar`.

![Formulario de configuración de Amazon, parte 1](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/es/tracks/canales-de-venta/marketplace/integracion-de-amazon/configurar-la-integracion-de-amazon_3.png)

![Formulario de configuración de Amazon, parte 2](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/es/tracks/canales-de-venta/marketplace/integracion-de-amazon/configurar-la-integracion-de-amazon_4.png)

Después de guardar, la sección **Configuración** muestra los valores definidos.

![Configuración de Amazon guardada](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/es/tracks/canales-de-venta/marketplace/integracion-de-amazon/configurar-la-integracion-de-amazon_5.png)

## Campos de configuración

- **Integración\*:** define si la integración está `Activada` o `Desactivada`. Al desactivar la integración, se eliminan todas las configuraciones, incluida la autenticación y el afiliado.
- **ID del afiliado\*:** código identificador para crear un [afiliado](/es/docs/tutorials/que-es-afiliado) que aún no esté registrado en tu sistema. El código debe estar compuesto por tres consonantes, repetidas o no. No se aceptan vocales. Sugerencia: MZN. La configuración del conector crea el afiliado automáticamente.
- **ID del Canal de ventas\*:** identificador de la [política comercial](/es/docs/tracks/configuracion-de-la-plataforma-vtex#definir-la-politica-comercial-en-amazon) que define el surtido del catálogo y los precios de los ítems enviados a Amazon.
- **Email del afiliado\*:** email del representante comercial de Amazon para el afiliado que se está creando.
- **Inventario mínimo\*:** valor mínimo de stock de seguridad. Si el saldo del SKU es igual o inferior al valor configurado, VTEX envía saldo 0 a Amazon y el anuncio se bloquea, lo que evita ventas sin stock durante el tiempo de actualización. El valor se aplica a todos los productos, así que verifica si alguno dejaría de anunciarse por su stock actual. Para más detalles, consulta [Control de stock mínimo para integraciones](/es/docs/tutorials/control-de-stock-minimo-para-integraciones).
- **Nombre para el tipo de carga:** nombre del tipo de entrega registrado en la plataforma de Amazon. Este nombre se encuentra en `Configuración de envío`, en la pestaña **Plantillas de envío**, debajo del cuadro *Plantilla predeterminada de Amazon*.
- **Código postal predeterminado:** código postal que elijas para activar la función de reserva de stock y de SLAs de los pedidos pendientes. Con ella, los pedidos de Amazon con estado `Pendiente` reservan stock en VTEX para evitar la falta de stock cuando el pedido se apruebe en Amazon. Si el pedido se cancela en Amazon, la reserva en VTEX se deshace.
- **Enviar variación (tamaño/color):** actualmente no es posible enviar SKUs consolidados a Amazon. Esta opción debe usarse solo en tiendas del sector Office, que deben seleccionar `ON`.
- **Enviar precio a Amazon:** con `ON`, la integración envía a Amazon los precios de VTEX. Con `OFF`, los precios no se envían y pueden gestionarse en el sistema de Amazon. Si los precios se envían mediante la integración, sobrescriben los precios definidos en Amazon.
- **Enviar Kit\*:** con `OFF`, los SKUs [registrados como kit](/es/docs/tutorials/registrar-kit) no se envían a Amazon. Con `ON`, se envían todos los ítems de la política comercial, incluidos los kits. Puedes cambiar esta configuración en cualquier momento sin afectar a los SKUs ya enviados. Por ejemplo, cambiar de `ON` a `OFF` no elimina ni modifica los SKUs enviados anteriormente.

> ℹ️ Con la opción `OFF`, los intentos de enviar SKUs registrados como kit generan el aviso "el conector está configurado para no enviar SKUs de tipo Kit". Puedes ver este mensaje en el Admin de VTEX, en **Marketplace > Conexiones > Productos**, al hacer clic en el SKU.

- **Notificar por email si se produce un error en un pedido:** email del responsable técnico. Si se produce un error en la integración de un pedido, se envía un mensaje a esta dirección.
- **¿Qué información de seguimiento debo enviar a Amazon?:** define si VTEX envía a Amazon el `El número de rastreo` o la `URL de seguimiento` de los pedidos.
- **Importar pedidos FBA Classic / FBA Onsite / DBA:** definen si los pedidos de cada modalidad (Fulfillment by Amazon Classic, Fulfillment by Amazon Onsite y Delivery By Amazon) se importan a VTEX.
- **ID del muelle** y **Formato de la etiqueta de DBA:** campos complementarios de las modalidades anteriores. El formato de la etiqueta puede ser `PDF` o `ZPL`.
- **Tiempo de procesamiento predeterminado (Días Hábiles)\*:** plazo predeterminado, en días hábiles, que utiliza la integración.
- **Habilitar Smart Connect** e **ID del nodo de Smart Connect:** campos para habilitar e identificar Smart Connect en la integración.

> ℹ️ Si la configuración se realiza correctamente, el código del SKU integrado aparecerá en el Admin de VTEX con la letra "p" al final, según el estándar de Amazon. Ejemplo: SKU 13737p.
> Esto ocurre porque la letra "p" funciona como identificador del envío de un producto. El SKU solo se integra si el producto también lo está. Este es un comportamiento esperado en el proceso de integración con Amazon.
