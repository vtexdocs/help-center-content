---
title: 'Formatos de anuncio de VTEX Ads'
createdAt: 2026-12-17T00:00:00.000Z
updatedAt: 2026-12-17T00:00:00.000Z
contentType: tutorial
productTeam: Ads
slugEN: vtex-ads-ad-formats
locale: es
---

Un formato de anuncio define lo que ve el cliente y lo que el anunciante debe proporcionar para crear la campaña. Los formatos de anuncio de **[VTEX Ads](/es/docs/tracks/retail-media)**, también llamados tipos de anuncio, se agrupan por canal.

Este artículo compara los formatos de anuncio de los canales onsite y offsite. Ayuda a los anunciantes a elegir el formato de cada campaña y a los publicadores a decidir qué formatos ofrecer.

> ℹ️ Para la definición de los roles de anunciante y publicador mencionados en este artículo, consulta [Roles en retail media](/es/docs/tracks/roles-en-retail-media).

## Canales y formatos de anuncio

Para la definición de cada canal, consulta [Estrategias de retail media](/es/docs/tracks/retail-media#estrategias-de-retail-media). Cada formato de anuncio pertenece a uno de los siguientes canales:

- **Onsite:** canales digitales del publicador, como el sitio web y la aplicación. Incluye **Productos patrocinados**, **Banner**, **Video**, **Marcas patrocinadas - Imagen**, **Marcas patrocinadas - Video** y **Story**.
- **Offsite:** sitios web y aplicaciones fuera de la tienda que recibe el tráfico. Incluye **Banner offsite**.

## Comparación de los formatos de anuncio

La siguiente tabla compara los formatos de anuncio y usa, en la columna **Cobro**, las siglas **CPC** (costo por clic) y **CPM** (costo por mil impresiones):

| Formato de anuncio | Creatividad | Cobro | Dónde aparece | Segmentación | Aprobación | Atribución (clic / vista) | Disponibilidad |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| **Productos patrocinados** | Sin creatividad. El anuncio usa los datos del producto en el catálogo. | **CPC** | Página de inicio, búsqueda, categoría, página de producto y página de marca | Por el contexto de navegación del cliente | No requiere aprobación del publicador | 7 días / 1 día | Disponible |
| **Banner** | Imagen JPG o PNG en un tamaño aceptado por el publicador, URL de destino y productos vinculados | **CPM** | Página de inicio, búsqueda, categoría, página de producto y página de marca | Palabras clave o categorías | Aprobación del publicador | 14 días / 14 días | Disponible |
| **Video** (banner en video) | Video MP4 en un tamaño aceptado por el publicador y productos vinculados | **CPM** | Los mismos lugares que el **Banner** | Palabras clave o categorías | Aprobación del publicador | 14 días / 14 días | Disponible |
| **Marcas patrocinadas - Imagen** | Logo, título, descripción, llamada a la acción, imagen, productos y URL de destino | **CPM** y **CPC** | Página de inicio, búsqueda, categoría y página de marca | Palabras clave o categorías | Aprobación del publicador | 14 días / 14 días | Disponible en [campañas 1:1](/es/docs/tutorials/modelos-de-campana-y-roles-en-vtex-ads) |
| **Marcas patrocinadas - Video** | Los mismos elementos que **Marcas patrocinadas - Imagen**, con video en lugar de imagen | **CPM** y **CPC** | Página de inicio, búsqueda, categoría y página de marca | Palabras clave o categorías | Aprobación del publicador | 14 días / 14 días | Disponible en campañas 1:1 |
| **Story** | Video vertical 9:16 e imagen de portada, con especificaciones fijas | **CPM** | Carrusel de **Story** en la tienda del publicador | Sin segmentación por contexto | Aprobación del publicador | 14 días / 14 días | Early Access (beta abierta), en Brasil y en los demás países de América Latina |
| **Banner offsite** | Banners para canales de medios externos | **CPM** | Sitios web y aplicaciones de socios, fuera de la tienda que recibe el tráfico | Definida por el equipo de **VTEX Ads** al crear la campaña | Creación y aprobación a cargo del equipo de **VTEX Ads** | Depende de la recopilación de datos en el retailer de destino | Operado por el equipo de **VTEX Ads** |

Al leer la tabla, ten en cuenta los siguientes puntos:

- **Dónde aparece:** la columna indica las páginas en las que puede mostrarse el formato de anuncio. Los espacios de cada página que muestran anuncios son los placements definidos por el publicador. Consulta [Dónde aparecen los anuncios](#donde-aparecen-los-anuncios).
- **Aprobación:** en las campañas 1:1, todos los formatos de anuncio, excepto **Productos patrocinados**, pasan por la [aprobación del publicador](/es/docs/tutorials/aprobacion-de-campanas-y-creativos-en-vtex-ads) antes de publicarse. Las campañas de **Banner offsite** las crea y aprueba el equipo de **VTEX Ads**, como se describe en [Campañas offsite en **VTEX Ads**](/es/docs/tutorials/campanas-offsite-en-vtex-ads#como-se-crea-la-campana). Para saber quién aprueba las creatividades en cada modelo de campaña, consulta la [matriz de roles por modelo de campaña](/es/docs/tutorials/modelos-de-campana-y-roles-en-vtex-ads#matriz-de-roles-por-modelo-de-campana).
- **Atribución:** los valores indican las ventanas de atribución por clic y por vista. Para entender cómo funcionan, consulta [Ventana de atribución](/es/docs/tutorials/metricas-y-atribucion-de-vtex-ads#ventana-de-atribucion).
- **Disponibilidad:** la disponibilidad de un formato de anuncio también depende de la configuración del publicador. Consulta [Formatos de anuncio disponibles en cada cuenta](#formatos-de-anuncio-disponibles-en-cada-cuenta).

## Onsite

### Productos patrocinados

En **Productos patrocinados**, el anunciante elige los productos del catálogo que quiere anunciar y no envía creatividades. Cada anuncio corresponde a un SKU, y **VTEX Ads** solo muestra productos con stock disponible.

La ventana de atribución por clic de **Productos patrocinados** es de siete días.

### Banner

En el **Banner**, el anunciante envía una imagen JPG o PNG en uno de los [tamaños aceptados por el publicador](#tamanos-de-medios), define la URL de destino y segmenta la campaña por palabras clave o por categorías:

- **Palabras clave:** en la búsqueda, el anuncio solo se muestra cuando el término buscado es igual a la palabra clave registrada.
- **Categorías:** una campaña segmentada por categoría también se muestra en las subcategorías.

Los productos vinculados al anuncio definen qué ventas se le atribuyen. Consulta [Mapeo de productos](/es/docs/tutorials/metricas-y-atribucion-de-vtex-ads#mapeo-de-productos).

### Video

El **Video** sigue las mismas reglas que el **Banner**, con un video MP4 en lugar de la imagen. De forma predeterminada, la reproducción es automática y comienza sin sonido.

### Marcas patrocinadas

El anuncio de **Marcas patrocinadas** combina una creatividad de la marca, el logo y una vitrina de productos. La creatividad es una imagen en **Marcas patrocinadas - Imagen** y un video en **Marcas patrocinadas - Video**. En ambos formatos, el anunciante también define el título, la descripción, la llamada a la acción y la URL de destino.

Las **Marcas patrocinadas** se cobran por mil impresiones (**CPM**) de la creatividad y por clic (**CPC**) en los productos mostrados en el anuncio. Ambos formatos están disponibles en campañas 1:1.

### Story

El **Story** tiene especificaciones fijas de video y de portada y no usa segmentación por contexto. El formato está disponible en Early Access (beta abierta), y el publicador solicita la activación al **Soporte VTEX**.

Para conocer las especificaciones, la activación y la creación de campañas, consulta [Anuncios **Story** en **VTEX Ads**](/es/docs/tutorials/anuncios-story-en-vtex-ads).

## Offsite

### Banner offsite

En el **Banner offsite**, los banners se muestran en sitios web y aplicaciones de socios, fuera de la tienda que recibe el tráfico. El equipo de **VTEX Ads** crea la campaña, define el publicador de medios y el [retailer de destino](/es/docs/tutorials/retail-de-destino) y aprueba la campaña. Para solicitar una campaña, el anunciante se pone en contacto con el equipo de **VTEX Ads**.

La atribución de las ventas depende de la recopilación de datos en el retailer de destino. Para entender el recorrido desde el clic hasta el pedido y el rol de cada parte, consulta [Campañas offsite en **VTEX Ads**](/es/docs/tutorials/campanas-offsite-en-vtex-ads).

## Dónde aparecen los anuncios

Los anuncios onsite se muestran en placements, los espacios de la tienda reservados para anuncios, como un banner en la parte superior de la búsqueda o una vitrina en la página de inicio. Cada publicador registra sus propios placements en **Configuración > Placements** y define para cada uno:

- **Contexto:** la página en la que se muestra el placement, como la página de inicio, la búsqueda, la categoría, la página de producto o la página de marca.
- **Tipos de anuncio:** los formatos de anuncio que acepta el placement. Un placement puede aceptar más de un formato.
- **Tamaño de los medios:** los tamaños de imagen o de video aceptados en el placement.
- **Cantidad de anuncios:** el número de anuncios que muestra el placement.

Los formatos de anuncio no tienen placements predefinidos. Un anuncio puede mostrarse en cualquier placement que acepte su formato y su tamaño, siempre que la segmentación de la campaña corresponda al contexto de la página:

- **Palabras clave:** el anuncio es elegible en la búsqueda.
- **Categorías:** el anuncio es elegible en la página de inicio y en las páginas de categoría, de producto y de marca. Los anuncios de **Marcas patrocinadas** no se muestran en la página de producto.
- **Productos patrocinados:** los anuncios no usan palabras clave ni categorías y se seleccionan según el contexto de navegación del cliente.

Al crear la campaña, la opción **Publicación predeterminada** muestra los anuncios en todos los placements compatibles. Si el publicador lo permite, las campañas de **Banner** también pueden usar la opción **Restringir placements** para seleccionar los placements manualmente. Esta opción puede reducir la entrega de la campaña.

El **Story** se muestra en el carrusel de **Story** que el publicador integra en la tienda, y todos los placements de **Story** reciben los mismos anuncios. Consulta [Integrar el carrusel en la tienda](/es/docs/tutorials/anuncios-story-en-vtex-ads#integrar-el-carrusel-en-la-tienda).

> ℹ️ El nombre de cada placement registrado en **VTEX Ads** debe ser igual al nombre usado en las solicitudes de anuncios de la tienda. Para conocer el estándar de nombres, el equipo de desarrollo de la tienda puede consultar [Placement naming conventions](https://developers.vtex.com/docs/guides/placement-naming-conventions).

## Tamaños de medios

**VTEX Ads** no tiene una tabla única de tamaños de medios. Cada publicador define, en sus propios placements, los tamaños que acepta para **Banner**, **Video** y **Marcas patrocinadas**. Al preparar los archivos de la campaña, ten en cuenta los siguientes puntos:

- El archivo enviado debe tener exactamente las dimensiones de uno de los tamaños aceptados por el publicador.
- El formulario de creación de campaña muestra los tamaños aceptados por los placements compatibles con la segmentación de la campaña. En el formulario de **Banner**, consulta la **Guía de tamaños de medios**.
- El **Story** es la excepción. Las especificaciones fijas del video y de la portada están en [Crear una campaña de **Story**](/es/docs/tutorials/anuncios-story-en-vtex-ads#crear-una-campana-de-story).

> ℹ️ Los valores mínimos de presupuesto diario, de **CPC** y de **CPM** también los define cada publicador.

## Formatos de anuncio disponibles en cada cuenta

Un formato de anuncio aparece al crear una campaña cuando el publicador ofrece ese formato y no lo ha restringido para el anunciante. Algunos formatos, como el **Story**, deben ser activados por VTEX antes de que el publicador pueda ofrecerlos.

Si un formato de anuncio no aparece al crear la campaña, sigue las indicaciones para tu rol:

- **Anunciante:** consulta con el publicador si ofrece el formato de anuncio y si lo autorizó para tu cuenta.
- **Publicador:** revisa los formatos seleccionados en **Configuración > Tipos de anuncio** y los formatos de cada anunciante en **Configuración > Anunciantes**. Para el **Story**, solicita primero la activación al **Soporte VTEX**, como se describe en [Activar el formato y autorizar anunciantes](/es/docs/tutorials/anuncios-story-en-vtex-ads#activar-el-formato-y-autorizar-anunciantes).

## Saber más

- [Modelos de campaña y roles en **VTEX Ads**](/es/docs/tutorials/modelos-de-campana-y-roles-en-vtex-ads)
- [Aprobación de campañas y creatividades en **VTEX Ads**](/es/docs/tutorials/aprobacion-de-campanas-y-creativos-en-vtex-ads)
- [Métricas y atribución de **VTEX Ads**](/es/docs/tutorials/metricas-y-atribucion-de-vtex-ads)
- [Anuncios **Story** en **VTEX Ads**](/es/docs/tutorials/anuncios-story-en-vtex-ads)
- [Campañas offsite en **VTEX Ads**](/es/docs/tutorials/campanas-offsite-en-vtex-ads)
- [Retail de destino](/es/docs/tutorials/retail-de-destino)

Para el equipo de desarrollo de la tienda, consulta en el **Developer Portal**:

- [Retrieving ads](https://developers.vtex.com/docs/guides/retrieving-ads)
- [Placement naming conventions](https://developers.vtex.com/docs/guides/placement-naming-conventions)
- [Aplicación **VTEX Ads** para **VTEX IO**](https://developers.vtex.com/docs/apps/vtex.vtex-ads)
