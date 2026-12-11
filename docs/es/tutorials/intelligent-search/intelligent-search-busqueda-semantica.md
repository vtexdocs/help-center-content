---
title: 'Intelligent Search: Búsqueda semántica'
id: 366JCdaoDVz8V3FFZZ2fUD
status: PUBLISHED
createdAt: 2025-06-13T14:11:56.694Z
updatedAt: 2026-12-11T14:35:57.000Z
publishedAt: 2025-10-29T21:46:04.706Z
firstPublishedAt: 2025-06-13T14:15:17.126Z
contentType: tutorial
productTeam: Marketing & Merchandising
author: 1malnhMX0vPThsaJaZMYm2
slugEN: intelligent-search-semantic-search
legacySlug: intelligent-search-busca-hibrida-beta
locale: es
subcategoryId: 23WdCYqmn2V2Z7SDlc14DF
---

> ℹ️ Esta funcionalidad se encuentra en early access, lo que significa que, por el momento, solo algunos clientes seleccionados tienen acceso a ella. Si ya eres cliente de VTEX y deseas adoptar la Búsqueda semántica en tu empresa, ponte en contacto con nuestro equipo de [Soporte comercial](https://help.vtex.com/es/docs/tracks/soporte-comercial). Pueden aplicarse cargos adicionales. Si aún no eres cliente, pero te interesa esta solución, llena el [formulario de contacto](https://www.vtex.com/es-mx/empezar/).

Intelligent Search combina la precisión de las técnicas léxicas con la inteligencia de los modelos semánticos de búsqueda para ofrecer una experiencia relevante, fluida y adaptada a la intención del usuario.

Esta estrategia mejora el descubrimiento de productos, aumenta la conversión y reduce la fricción en las interacciones, especialmente en catálogos extensos y variados.

## Conceptos iniciales

Intelligent Search combina dos conceptos principales:

* **Búsqueda léxica**: se basa en la coincidencia directa de palabras clave.
* **Búsqueda semántica**: se enfoca en interpretar el significado y la intención detrás de la consulta.

Consulta a continuación en qué consiste cada una.

### Búsqueda léxica

La capa léxica de la búsqueda funciona comparando directamente los términos de la consulta con los datos indexados en el catálogo, como el nombre del producto, la descripción, los atributos técnicos y otros. Este enfoque funciona bien cuando el cliente usa palabras clave exactas o busca por códigos de producto.

**Ejemplo:**

* **Consulta:** `Tenis Nike Air Max 90`

  * La búsqueda léxica devuelve exactamente los productos con ese nombre en el catálogo.

### Búsqueda semántica

La capa semántica, basada en **Procesamiento de Lenguaje Natural (PLN)** y **modelos de machine learning**, interpreta el significado de las palabras y el contexto en el que se usan. Reconoce sinónimos, relaciona términos similares e identifica la intención del cliente incluso cuando la consulta no menciona palabras exactas que aparecen en el catálogo.

**Ejemplo:**

* **Consulta**: `tenis para correr maratón`

  * La búsqueda semántica entiende que el usuario busca tenis con enfoque en rendimiento de larga distancia, y prioriza productos orientados a carreras de resistencia, aunque no usen la palabra “maratón” en la descripción.

* **Consulta**: `ropa para entrenar con frío`

  * **Léxica**: puede no encontrar coincidencia directa con “entrenar con frío”.
  * **Semántica**: entiende que el usuario busca ropa deportiva con protección térmica, y prioriza prendas como pantalones térmicos y camisetas de manga larga.

## Enfoque de Intelligent Search

Intelligent Search combina estas dos estrategias de forma dinámica. La plataforma utiliza modelos semánticos entrenados para el contexto retail y complementa esa interpretación con la estructura léxica consolidada de Intelligent Search.

Este modelo considera:

* Campos estructurados del catálogo (léxica)
* Relaciones entre términos y sinónimos (semántica)
* Contexto de la búsqueda y comportamiento del usuario
* Relevancia estadística y machine learning

El resultado es un sistema de búsqueda que ofrece resultados más alineados con lo que los consumidores realmente quieren encontrar, incluso cuando usan lenguaje natural o ambiguo.

Ejemplo: una tienda online de informática recibe tanto búsquedas específicas de "SSD A400 480GB" (caso en el que la búsqueda léxica es ideal) como consultas más abiertas, como "mejor almacenamiento para juegos", donde la Búsqueda semántica ofrece mejores resultados. Intelligent Search gestiona ambas consultas de forma eficiente.

En la práctica, si un cliente escribe "memoria 16GB", por ejemplo, la parte léxica identifica la capacidad exacta (16 GB), mientras que el componente semántico entiende que "memoria" puede referirse tanto a RAM como a tarjetas de memoria, presentando ambas categorías con prioridad para los productos más relevantes según el comportamiento anterior del usuario.

### Purchase Signal Reranking (PSR)

Semantic Search se beneficia del historial de compras de la tienda. Purchase Signal Reranking (PSR) identifica, para cada producto, los términos de búsqueda que más generaron pedidos y, con ellos, crea una base de términos asociados a ese producto.

Esta base se usa como entrada del modelo de Semantic Search y afecta directamente su puntaje: un producto que suele comprarse después de determinada búsqueda tiende a tener un puntaje más alto para esa búsqueda.

PSR es estándar en todas las tiendas con Semantic Search, no requiere activación ni configuración, y no compite con las [reglas de relevancia](https://help.vtex.com/es/docs/tutorials/reglas-de-relevancia) estándar.

#### Requisitos

Para alimentar esta base, la tienda debe enviar eventos de búsqueda a [Activity Flow](https://developers.vtex.com/docs/guides/activity-flow). Las acciones necesarias dependen de la tecnología de storefront utilizada:

| Situación | Qué hacer |
| :---- | :---- |
| Tienda con [Store Framework](https://help.vtex.com/es/docs/tracks/frontend#store-framework) y componentes nativos | Nada. Los eventos ya se envían automáticamente. Para implementar los componentes de búsqueda en tiendas Store Framework, consulta [Implementar la búsqueda en el frontend de la tienda](https://help.vtex.com/es/docs/tracks/implementar-la-busqueda-en-el-frontend-de-la-tienda). |
| Tienda [FastStore](https://help.vtex.com/es/docs/tracks/frontend#faststore) en la versión 3.90.0 o superior | Nada. Los eventos ya se envían automáticamente. Para implementar los componentes de búsqueda en tiendas FastStore, consulta [Implementing search features](https://developers.vtex.com/docs/guides/faststore/storefront-features-implementing-search-features). |
| Tienda [FastStore](https://help.vtex.com/es/docs/tracks/frontend#faststore) en una versión anterior a 3.90.0 | Actualizar la tienda a la versión 3.90.0 o superior. |
| Tienda headless | [Instalar Activity Flow en tiendas headless](https://developers.vtex.com/docs/guides/installing-activity-flow-in-headless-stores) y enviar los eventos de búsqueda. Las integraciones nuevas deben usar [Intelligent Search API v1](https://developers.vtex.com/docs/api-reference/intelligent-search-api-v1). Confirma la instalación y el funcionamiento de los eventos de búsqueda siguiendo el paso de validación de la guía [Instalar Activity Flow en tiendas headless](https://developers.vtex.com/docs/guides/installing-activity-flow-in-headless-stores). |
| Aplicación móvil | [Instalar Activity Flow en aplicaciones móviles](https://developers.vtex.com/docs/guides/installing-activity-flow-in-mobile-apps) y enviar los eventos de búsqueda. |

## Beneficios

A continuación se destacan los principales beneficios de esta solución para la experiencia del consumidor y el desempeño de la tienda:

* **Aumento en la conversión:** ofrecer resultados más relevantes reduce el tiempo que toma encontrar un producto, lo que puede acelerar la decisión de compra.
* **Comprensión del lenguaje natural:** los clientes pueden buscar con el mismo lenguaje que usan en su día a día: preguntas completas, términos vagos o lenguaje informal. Por ejemplo, el cliente puede hacer la consulta `¿cuál es el mejor tenis para senderismo?`, y la búsqueda entiende que busca zapatos con características específicas, como impermeabilidad y suela de agarre reforzado.
* **Soporte para casos complejos de descubrimiento:** ideal para catálogos con productos que tienen descripciones más subjetivas (como moda, belleza o decoración), donde el atributo exacto puede no estar explícito, pero la intención del usuario puede inferirse.

## Cómo probar la Búsqueda semántica

Antes de aplicar la Búsqueda semántica a todos los clientes de la tienda, es posible probarla para comparar los resultados con y sin esta funcionalidad. El método de prueba depende de la arquitectura de la tienda.

Para que el PSR influya en los resultados durante la prueba, la tienda debe estar enviando eventos de búsqueda a Activity Flow. Consulta los [requisitos](#requisitos) del PSR.

### Tiendas Store Framework

Para tiendas que usan [Store Framework](https://help.vtex.com/es/docs/tracks/frontend#store-framework), VTEX puede crear un workspace de pruebas y, si es necesario, configurar una prueba A/B con la solución interna de VTEX para comparar los resultados con y sin Búsqueda semántica. Para solicitarlo, ponte en contacto con el [Soporte](https://help.vtex.com/es/docs/tutorials/como-funciona-el-soporte-de-vtex).

### Tiendas Headless o FastStore

Para tiendas Headless o que usan [FastStore](https://help.vtex.com/es/docs/tracks/frontend#faststore), la Búsqueda semántica puede probarse agregando un parámetro a la URL de la llamada a la [API de Intelligent Search](https://developers.vtex.com/docs/api-reference/intelligent-search-api-v1#get-/product-search/-facets-), sin necesidad de modificar ninguna configuración de la tienda.

Una *query string* es el fragmento que aparece después del símbolo `?` al final de una URL. Se usa para enviar información adicional al servidor sin alterar el resto de la dirección, en el formato `parámetro=valor`. Cuando hay más de un parámetro, se separan con el símbolo `&`.

Para probar la Búsqueda semántica en una llamada específica, agrega el parámetro `semanticRatio` a la *query string* de la URL de búsqueda, en el formato `?semanticRatio={valorPeso}`. Este parámetro acepta valores entre `0` y `1`, que definen cómo funciona la búsqueda:

* `0`: usa solo la búsqueda léxica. Este también es el comportamiento predeterminado cuando no se informa el parámetro.
* `1`: usa solo la Búsqueda semántica.
* `0.5`: combina los dos modelos. Cualquier valor entre `0` y `1` se comporta como `0.5`.

**Ejemplo:**

* Sin Búsqueda semántica: `https://{accountName}.vtexcommercestable.com/api/intelligent-search/v1/product-search?query=baby%20formula`
* Con Búsqueda semántica: `https://{accountName}.vtexcommercestable.com/api/intelligent-search/v1/product-search?query=baby%20formula&semanticRatio=0.5`

Como el parámetro se agrega solo en la URL de la llamada de prueba, no altera la configuración de la tienda ni afecta otras llamadas. Esto permite comparar las dos versiones lado a lado o usar esta URL en una herramienta propia de prueba A/B para dirigir parte del tráfico a la versión con Búsqueda semántica.

### Activación directa en producción

También es posible activar la Búsqueda semántica directamente para todas las llamadas hechas a la API, sin necesidad de incluir el parámetro `semanticRatio` en cada solicitud. Esta activación debe solicitarse al [Soporte](https://help.vtex.com/es/docs/tutorials/como-funciona-el-soporte-de-vtex) y, como aplica el cambio a todos los clientes de la tienda en producción, no se recomienda como forma de prueba.
