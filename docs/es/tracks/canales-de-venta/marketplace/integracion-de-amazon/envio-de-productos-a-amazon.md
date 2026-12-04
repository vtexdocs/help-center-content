---
title: 'Envío de productos a Amazon'
id: 5xklf2wSdeztQh4iy5kJvD
status: PUBLISHED
createdAt: 2019-02-28T23:12:40.204Z
updatedAt: 2026-12-04T18:30:00.000Z
publishedAt: 2025-04-29T20:20:12.544Z
firstPublishedAt: 2019-02-28T23:13:35.624Z
contentType: trackArticle
productTeam: Channels
slugEN: sending-products-to-amazon
locale: es
trackId: 6sgd4Pagy3wNsWKBvmIFrP
trackSlugEN: integracion-de-amazon
order: 7
---

Una vez realizadas las configuraciones iniciales de la integración, es necesario enviar los productos al catálogo de Amazon. Para habilitar el proceso de catalogación y que los productos estén disponibles para la venta, el seller debe registrar los productos de su tienda VTEX mediante la [Publicación de productos Amazon](/es/docs/tutorials/publicacion-de-productos-amazon).

> ℹ️ Todos los productos deben tener [Almacén](/es/docs/tutorials/almacen) y [Precio](/es/docs/tracks/modulo-de-precios-vision-general) configurados antes de enviarse al marketplace.

Para registrar los productos de tu tienda, es necesario configurar el [campo](/es/docs/tutorials/agregar-o-editar-productos) EAN de los productos que quieras enviar a Amazon.

## EAN

El catálogo de Amazon exige que los productos enviados tengan [EAN](https://sellercentral.amazon.com.br/learn/courses?ref_=su_course_accordion&moduleId=71d0b122-4e43-4547-a05a-04517e8f41a2&courseId=959bc7cb-2866-499c-b24a-8d3f6def1306&modLanguage=Portuguese&videoPlayer=youtube) para poder agrupar los productos de todos los sellers. Por eso, asegúrate de que tus productos tengan EAN válidos registrados antes de configurar la integración.

Sin embargo, hay situaciones en las que [Amazon exime al comerciante de enviar el EAN](https://sellercentral.amazon.com.br/gp/help/200426310). En ese caso, la exención debe configurarse en Amazon.

## Actualización de precio y stock

Después de que los productos se publican en Amazon, el precio y el stock se actualizan mediante los flujos estándar de VTEX. No es necesario volver a enviar los productos: los cambios realizados en los flujos siguientes se sincronizan con Amazon mediante la integración.

- **Precio:** [Alterar precio de SKU](/es/docs/tutorials/alteracion-de-precio-de-sku) o [Exportación e importación mediante la plantilla de precios](/es/docs/tracks/exportacion-e-importacion-mediante-la-plantilla-de-precios).
- **Stock:** [Actualización de la cantidad de ítems en stock](/es/docs/tutorials/actualization-de-la-cantidad-de-items-en-stock) o [Importar y exportar plantilla de stock](/es/docs/tutorials/importando-y-exportando-plantilla-de-stock).

> ⚠️ Amazon recibe solo lo que está vinculado a la [política comercial](/es/docs/tutorials/como-funciona-una-politica-comercial) (canal de ventas) configurada en la integración. Los precios y el stock modificados en otras políticas comerciales no se sincronizan con Amazon.

### Particularidades del conector

- **Inventario mínimo:** si el saldo del SKU es igual o inferior al valor definido en el campo **Inventario mínimo** de la [configuración de la integración](/es/docs/tracks/configurar-la-integracion-de-amazon), VTEX envía saldo 0 a Amazon y el anuncio se bloquea. Más información en [Control de stock mínimo para integraciones](/es/docs/tutorials/control-de-stock-minimo-para-integraciones).
- **Enviar precio a Amazon:** cuando este campo de la configuración está en `OFF`, la integración no envía los precios de VTEX y Amazon usa los precios definidos en su propio sistema. Con `ON`, se envían los precios de VTEX y sobrescriben los precios de Amazon.

### Seguimiento de las actualizaciones

Para hacer seguimiento del envío de precio y stock, ve a **Marketplace > Conexiones > Precio** o **Marketplace > Conexiones > Stock** en el Admin de VTEX. Cada fila de la lista muestra el ID de la solicitud, el afiliado, el estado y la fecha de procesamiento. Al expandir una fila, ves los detalles de lo que se envió, como el precio y el resultado del procesamiento.

![Lista de actualizaciones de precio en el Admin de VTEX](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/es/tracks/canales-de-venta/marketplace/integracion-de-amazon/envio-de-productos-a-amazon_1.png)

![Lista de actualizaciones de stock en el Admin de VTEX](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/es/tracks/canales-de-venta/marketplace/integracion-de-amazon/envio-de-productos-a-amazon_2.png)

### Reprocesar una actualización con error

Si una solicitud aparece con el estado **Procesado con error**, expande la fila, haz clic en `Acciones` y luego en `Reprocesar` para enviar la actualización de nuevo. Si el error persiste, consulta [Errores de integración de productos Amazon](/es/docs/tracks/errores-de-integracion-de-productos-amazon).
