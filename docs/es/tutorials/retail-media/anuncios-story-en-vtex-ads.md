---
title: 'Anuncios Story en VTEX Ads'
createdAt: 2026-12-17T00:00:00.000Z
updatedAt: 2026-12-17T00:00:00.000Z
contentType: tutorial
productTeam: Ads
slugEN: vtex-ads-story-ads
locale: es
---

Los anuncios **Story** de **[VTEX Ads](/es/docs/tracks/retail-media)** son videos verticales en formato 9:16 que aparecen en un carrusel en la tienda del publicador. Cada video puede llevar al cliente a un producto de la tienda o a un link del anunciante.

> ℹ️ El formato **Story** está disponible en Early Access (beta abierta) en Brasil y en los demás países de América Latina. De forma predeterminada, el formato está desactivado.

En el carrusel predeterminado, solo la tarjeta destacada reproduce el video. Las demás muestran las portadas de los videos.

![Carrusel en la tienda con tres tarjetas verticales, el video de una crema facial destacado en el centro y flechas a los lados para navegar entre los anuncios.](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/es/tutorials/retail-media/anuncios-story-en-vtex-ads_1.png)

Al seleccionar la tarjeta destacada en una pantalla grande, el cliente abre un minirreproductor que puede ampliarse. En pantallas más pequeñas, el video se abre directamente en el reproductor ampliado.

El [publicador y el anunciante](/es/docs/tutorials/modelos-de-campana-y-roles-en-vtex-ads) participan en etapas diferentes. El publicador activa el formato, autoriza a los anunciantes e integra el carrusel en la tienda. El anunciante crea la campaña y la envía para que el publicador la revise.

## Activar el formato y autorizar anunciantes

Si eres publicador, sigue estos pasos:

1. [Abre un ticket con el **Soporte VTEX**](/es/docs/tutorials/abrir-tickets-para-el-soporte-vtex) y solicita la activación del formato **Story** para tu tienda. Si administras una red de anuncios, haz una única solicitud para toda la red.
2. Después de la activación, accede a la [plataforma **VTEX Ads**](https://app.ads.vtex.com/) y, en **Configuración > Tipos de anuncio**, selecciona **Story**.
3. En **Configuración > Anunciantes**, agrega **Story** a los tipos de anuncio de cada anunciante que quieras autorizar.

## Integrar el carrusel en la tienda

La activación en **VTEX Ads** no muestra el carrusel en la tienda. Para ello, pide al equipo de desarrollo que [integre el carrusel en la vitrina de la tienda](#saber-mas). Define con el equipo:

- **Lugar de exhibición:** elige dónde aparecerá el carrusel y asigna un nombre a ese espacio (placement) en la integración. El [registro del placement en **VTEX Ads**](https://app.ads.vtex.com/retail-media/placements) es opcional y permite seguir el rendimiento por lugar de exhibición. Actualmente, todos los placements de **Story** de la tienda reciben los mismos anuncios.
- **Cantidad de anuncios:** define en la integración cuántos **Stories** debe solicitar el carrusel. Si hay menos **Stories** disponibles que la cantidad solicitada, el carrusel mostrará menos anuncios.

## Crear una campaña de Story

Si eres anunciante, confirma con el publicador si ya autorizó el formato para tu cuenta. Cada campaña incluye un único **Story**. Prepara los siguientes archivos:

| Archivo | Requisitos |
| :---- | :---- |
| **Video** | MP4 vertical, relación de aspecto 9:16, resolución de 1080 × 1920 píxeles, códec H.264 y duración de hasta 60 segundos, con o sin sonido. |
| **Portada** | Imagen JPG de 1080 × 1920 píxeles. La tarjeta muestra la portada hasta que comienza la reproducción. |

Con los archivos listos, sigue estos pasos:

1. En **VTEX Ads**, accede a **Crear campaña** y selecciona **Story** en **Tipo de campaña**.
2. En **Medios del Story y destino**, carga el video y la portada.
3. Elige el destino del anuncio:
   - **Producto:** selecciona el producto que quieres anunciar. El cliente puede acceder a la página del producto o agregarlo al carrito desde el reproductor, si la tienda ofrece esa opción y el SKU está disponible.
   - **Link de destino:** ingresa el link y define el texto de la llamada a la acción. Ese texto aparece en el botón de la tarjeta y del reproductor. Sin el texto, el botón no aparece. En **Productos para atribución**, haz clic en `Agregar` y selecciona los productos cuyas ventas **VTEX Ads** debe atribuir al anuncio. Esta lista es opcional, pero, sin ella, el anuncio con link no genera conversiones.
4. Envía la campaña para la [aprobación del publicador](/es/docs/tutorials/aprobacion-de-campanas-y-creativos-en-vtex-ads).

> ⚠️ Revisa el video, la portada, el destino y los productos para atribución antes de enviar la campaña. Después del envío, no es posible modificar estos elementos.

En el siguiente ejemplo, el botón `Descúbrelo` abre el link definido por el anunciante.

![Reproductor ampliado sobre la tienda, con el botón Descúbrelo en la parte inferior del video y flechas para navegar entre los Stories.](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/es/tutorials/retail-media/anuncios-story-en-vtex-ads_2.png)

## Revisar la campaña

Si eres publicador, accede a **Revisión de campañas** en **VTEX Ads** y sigue el procedimiento de [revisión y aprobación de campañas y creatividades](/es/docs/tutorials/como-revisar-y-aprobar-campanas-y-creativos-en-vtex-ads). La campaña de **Story** solo puede publicarse después de tu aprobación.

## Entender las métricas y el cobro

**VTEX Ads** cobra los anuncios **Story** por **CPM** (costo por mil impresiones). Solo las **impresiones** generan cobro. La plataforma también registra **vistas** y **clics**, sin costo adicional. Para saber cuándo la plataforma registra cada evento, consulta [Métricas y cobro de anuncios **Story**](/es/docs/tutorials/metricas-y-atribucion-de-vtex-ads#metricas-y-cobro-de-anuncios-story).

Las **conversiones** provienen de la integración de conversiones que la tienda ya utiliza. Para entender cómo la plataforma atribuye las ventas a los anuncios, consulta el [modelo de atribución de **VTEX Ads**](/es/docs/tutorials/metricas-y-atribucion-de-vtex-ads#modelo-de-atribucion).

## Saber más

Consulta en el **Developer Portal** la guía adecuada para la implementación de la tienda:

- [Paquete **VTEX Ads Stories**](https://developers.vtex.com/docs/guides/vtex-ads-stories-package-quickstart)
- [Integración personalizada mediante la API de **VTEX Ads**](https://developers.vtex.com/docs/guides/integrating-story-ads)
- [Plugin para **FastStore**](https://developers.vtex.com/docs/guides/faststore/storefront-features-implementing-vtex-ads-stories-in-faststore)
- [Aplicación para **VTEX IO**](https://developers.vtex.com/docs/apps/vtex.vtex-ads)
