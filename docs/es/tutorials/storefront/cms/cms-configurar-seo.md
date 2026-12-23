---
title: "Configurar SEO vía CMS"
createdAt: "2026-11-26T17:08:52.219Z"
updatedAt: "2026-11-26T17:08:52.219Z"
contentType: tutorial
productTeam: CMS
slugEN: cms-configuring-seo
locale: es
---

El SEO (Search Engine Optimization) ayuda a que tu tienda tenga un mejor ranking en los resultados de búsqueda orgánica y atraiga visitantes más calificados. En tiendas FastStore que usan el [CMS](https://help.vtex.com/es/docs/tutorials/cms-informacion-general) puedes definir la configuración de SEO, como el título de la página, la metadescripción y la URL canónica, directamente en el Admin VTEX, sin cambiar el código de tu tienda.

Los campos disponibles dependen del tipo de contenido de la página (página de inicio, landing page, página de producto o PLP). Este tutorial explica cómo acceder a la configuración de SEO y describe cada campo por tipo de contenido.

> ℹ️ Este tutorial es para tiendas que usan el [CMS](https://help.vtex.com/es/docs/tutorials/cms-informacion-general). Para Headless CMS (Legacy), consulta [Configurar SEO a través de Headless CMS (Legacy)](https://help.vtex.com/es/docs/tutorials/configurar-seo-a-traves-de-headless-cms) y para Store Framework, consulta [Configurar SEO en tu tienda Store Framework](https://help.vtex.com/es/docs/tutorials/configurar-seo-en-la-tienda).

## Antes de comenzar

Revisa los siguientes requisitos para asegurarte de que puedes completar la configuración:

- Asegúrate de que tu tienda FastStore ya esté configurada para usar el [CMS](https://help.vtex.com/es/docs/tutorials/cms-informacion-general).
- Asegúrate de que tu usuario tenga el [rol](https://help.vtex.com/es/docs/tutorials/cms-roles-y-permisos) de **Content Editor** o **Content Administrator** para publicar tus cambios.

  > ⚠️ Un **Content Producer** puede editar los campos de SEO en una rama, pero no puede publicarlos.

- Ten listo el tipo de contenido y la entrada que deseas configurar (página de inicio, landing page, página de producto o PLP), o prepárate para crear uno nuevo.
- Reúne la información de SEO de la página, como el título de la página, la metadescripción y la URL canónica.

## Instrucciones

1. En el Admin VTEX accede a **Storefront > Contenido > Todos los contenidos**.
2. Selecciona el tipo de contenido de la página que deseas configurar: página de inicio, landing page, página de producto o PLP.
3. Abre la entrada que deseas o crea una nueva.
4. Accede a la sección **SEO** y completa los campos según sea necesario. Consulta [Campos de SEO por tipo de contenido](#campos-de-seo-por-tipo-de-contenido) para más información sobre cada campo.
5. Guarda y publica la entrada.

## Campos de SEO por tipo de contenido

Cada tipo de contenido tiene su propio conjunto de campos de SEO. Usa las siguientes secciones para ver los campos disponibles en la página que estás configurando, qué hace cada uno y un valor de ejemplo.

> ℹ️ Los campos a continuación son los que completas en el CMS. FastStore los utiliza para generar automáticamente los [datos estructurados](https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data) de estas páginas, por lo que no necesitas editar el código de tu tienda.

### Página de inicio

La página de inicio es el punto de entrada principal de tu tienda. Usa los siguientes campos para definir cómo se muestra en los resultados de búsqueda:

| Campo               | Descripción                                                                                                                                    | Ejemplo                                     |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------- |
| Ruta                | Ruta URL para acceder a la página. `/` es la página de inicio principal. Otra ruta crea una página adicional con el layout de página de incio. | `/`                                         |
| Título de la página | Título que se muestra en la pestaña del navegador y que utilizan los buscadores.                                                               | Mi tienda                                   |
| Metadescripción     | Descripción resumida de la página que muestran los buscadores en los resultados de búsqueda.                                                   | Descubre las mejores ofertas en electrónica |
| URL canónica        | La versión principal de la página, utilizada por los buscadores para evitar contenido duplicado.                                               | `https://www.mitienda.com.mx`               |

#### Organización

La sección SEO de página de inicio también tiene los campos de **Organización**, que describen tu negocio a los buscadores mediante [Organization structured data](https://developers.google.com/search/docs/appearance/structured-data/organization). Para completarlos haz clic en el elemento **Organización** en la sección de SEO. Se abre un panel lateral con los siguientes campos:

| Campo                                    | Descripción                                                                                                          | Obligatorio | Ejemplo                                  |
| ---------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | ----------- | ---------------------------------------- |
| Nombre de la organización                | Nombre de tu negocio.                                                                                                | ✅           | Mi tienda                                |
| Razón social de la organización          | Razón social de tu negocio.                                                                                          | ❌           | Mi tienda S. A.                          |
| ID de la organización                    | Referencia única de la organización. Puede ser un valor descriptivo o una URL completa.                              | ❌           | `https://www.mitienda.com/#organizacion` |
| URL de la organización                   | URL del sitio web de tu negocio.                                                                                     | ✅           | `https://www.mitienda.com.mx`            |
| URLs de la organización                  | Otras URLs que representan tu negocio, como perfiles en redes sociales. Haz clic en **Agregar ítem** para añadirlas. | ❌           | `https://www.instagram.com/mitienda`     |
| URL del logo de la organización          | URL de un logo que represente a tu negocio.                                                                          | ❌           | `https://www.mitienda.com.mx/logo.png`   |
| Objeto de imagen/logo de la organización | Detalles del logotipo como objeto de imagen.                                                                         | ❌           | \-                                       |
| Email de la organización                 | Email para ponerse en contacto con tu negocio.                                                                       | ❌           | `contacto@mitienda.com`                  |
| Teléfono de la organización              | Número de teléfono comercial, incluyendo el código de país y de área.                                                | ❌           | `+52 55 1234 5678`                       |
| Dirección de la organización             | Dirección física de tu negocio.                                                                                      | ❌           | \-                                       |

### Landing page

Las landing pages son páginas personalizadas, como páginas de campaña o promocionales, que creas en el CMS. Usa los siguientes campos para definir su URL y cómo se muestran en los resultados de búsqueda:

| Campo               | Descripción                                                                                      | Obligatorio | Ejemplo                                             |
| ------------------- | ------------------------------------------------------------------------------------------------ | ----------- | --------------------------------------------------- |
| Slug                | Ruta de URL donde la landing page estará disponible en el sitio.                                 | ✅           | `/promociones-de-verano`                            |
| Título de la página | Título que se muestra en la pestaña del navegador y que utilizan los buscadores.                 | ❌           | Promociones de verano                               |
| Metadescripción     | Descripción resumida de la página que muestran los buscadores en los resultados de búsqueda.     | ❌           | Hasta 50% de descuento en productos de verano       |
| URL canónica        | La versión principal de la página, utilizada por los buscadores para evitar contenido duplicado. | ❌           | `https://www.mitienda.com.mx/promociones-de-verano` |

### Página de producto (PDP)

Las URLs de la página de producto se generan a partir del catálogo. El título de la página y la metadescripción se definen en la configuración de productos del catálogo. Consulta [Configuring SEO for PLPs and PDPs](https://developers.vtex.com/docs/guides/faststore/seo-configuring-seo-for-plp-and-pdp).

| Campo | Descripción                                                                                                                                                                                   | Ejemplo                  |
| ----- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------ |
| Slug  | Opcional. Déjalo vacío para aplicar el layout predeterminado a todas las páginas de producto o ingresa una ruta de producto existente para aplicar un layout personalizado solo a esa página. | `/nombre-del-producto/p` |

### Página de lista de productos (PLP)

Las URLs de la página de lista de productos (PLP), incluidas las páginas de categoría (CLPs) y las páginas de subcategoría (SCLPs), se generan a partir del árbol de categorías del catálogo. El título de la página y la metadescripción se definen en la configuración de categorías del catálogo. Consulta [Configuring SEO for PLPs and PDPs](https://developers.vtex.com/docs/guides/faststore/seo-configuring-seo-for-plp-and-pdp).

| Campo | Descripción                                                                                                                                                                                      | Ejemplo                   |
| ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------- |
| Slug  | Opcional. Déjalo vacío para aplicar el layout predeterminado a todas las páginas de categoría, o ingresa una ruta de categoría existente para aplicar un layout personalizado solo a esa página. | `/categoria/subcategoria` |

> ⚠️ En las PLPs y páginas de producto el slug no crea una URL. Debe coincidir con una ruta existente en el catálogo. Para saber cómo selecciona FastStore los layouts, consulta [Multiple page templates](https://developers.vtex.com/docs/guides/faststore/headless-cms-multiple-page-template).

### Página de búsqueda

La página de resultados de búsqueda no tiene campos de SEO en el CMS. De forma predeterminada está configurada con `noindex` y `nofollow`, por lo que los buscadores no la indexan. El título de la página y la metadescripción se generan automáticamente a partir del término de búsqueda, por ejemplo, "Productos para: zapatos".

#### URL canónica para PLPs filtradas

Cuando los compradores aplican filtros, FastStore los registra en la URL de la PLP como parámetros de consulta, lo que genera URLs largas y menos optimizadas para SEO. Sin embargo, FastStore define la URL canónica que apunta a la PLP sin filtros, lo que consolida el SEO en la página principal de la categoría y evita el contenido duplicado.

Ejemplo:

- **URL del navegador con filtros aplicados:** `https://www.mitienda.com.mx/categoria/subcategoria?color=blanco&orden=precio_ascendente&pagina=0`
- **URL canónica:** `https://www.mitienda.com.mx/categoria/subcategoria`