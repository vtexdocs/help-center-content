---
title: 'Analytics de la búsqueda (beta)'
createdAt: 2026-08-26T00:00:00.000Z
updatedAt: 2026-08-26T00:00:00.000Z
contentType: tutorial
productTeam: Marketing & Merchandising
slugEN: search-analytics
locale: es
subcategoryId: 23WdCYqmn2V2Z7SDlc14DF
---

> ℹ️ Este artículo describe la nueva versión de la página **Analytics de la búsqueda**. Para más información sobre la versión anterior, consulta [Intelligent Search - Analytics](https://help.vtex.com/es/docs/tutorials/intelligent-search-analytics).

> ℹ️ Esta funcionalidad se encuentra en fase beta cerrada, lo que significa que por el momento solo tienen acceso a ella algunos clientes seleccionados. Si te interesa implementarla en el futuro, ponte en contacto con nuestro [Soporte](https://support.vtex.com/).

La página **Analytics de la búsqueda** de VTEX Intelligent Search organiza los datos de las búsquedas realizadas en la tienda y ofrece visibilidad sobre el desempeño de la búsqueda para que puedas realizar acciones de mejora, como crear redirecciones o registrar sinónimos.

Puedes acceder a la página en el Admin VTEX vía _Storefront > Intelligent Search > Analytics de la búsqueda_.

## Novedades de la página

> ℹ️ La página **Analytics de la búsqueda** ha sido rediseñada. Algunas métricas se calculan de forma diferente a la versión anterior, por lo que los números pueden no ser comparables con periodos previos al cambio.

Consulta a continuación los cambios respecto a la versión anterior de la página:

- **Nueva experiencia de vista:** nuevos gráficos, filtros y formas de analizar los datos. Más información en [Métricas generales](#metricas-generales) y [Filtrar información](#filtrar-informacion).
- **Recopilación de eventos:** los eventos de búsqueda ahora se recopilan vía [Activity Flow](https://developers.vtex.com/docs/guides/activity-flow). Las tiendas headless y las aplicaciones deben implementar el seguimiento de eventos de búsqueda mediante Activity Flow para que las métricas reflejen el comportamiento del comprador en esos canales. Consulta los [Requisitos](#requisitos) para más detalles. Los eventos en el dominio `myvtex` no se incluyen en las métricas.

  > ⚠️ Implementar el seguimiento vía Activity Flow no activa la nueva página automáticamente. Los eventos recopilados mediante Activity Flow aparecen solo en la nueva página **Analytics de la búsqueda**, y no en la [versión anterior](https://help.vtex.com/es/docs/tutorials/intelligent-search-analytics). Para activar la nueva página ponte en contacto con Soporte.

  En tiendas con las versiones más recientes de [Store Framework](https://developers.vtex.com/docs/guides/store-framework) o [FastStore](https://developers.vtex.com/docs/guides/faststore) que utilizan componentes nativos, la recopilación de eventos se realiza automáticamente.

- **Tasa de clics:** ahora se contabilizan búsquedas y clics únicos por sesión. Antes, cada filtro, cambio de orden o paginación se contaba como una nueva búsqueda para el mismo término.

## Requisitos

Para usar la nueva página de **Analytics de la búsqueda** es necesario:

- Tener [Intelligent Search](https://help.vtex.com/es/docs/tutorials/intelligent-search-vision-general) habilitado en la tienda.
- En tiendas headless o aplicaciones móviles (Flutter o React Native), tener el seguimiento de eventos de búsqueda configurado vía [Activity Flow](https://developers.vtex.com/docs/guides/activity-flow). Consulta las guías [Tracking search analytics events in headless web stores](https://developers.vtex.com/docs/guides/tracking-search-analytics-events-in-headless-web-stores) y [Tracking search analytics events in mobile apps](https://developers.vtex.com/docs/guides/tracking-search-analytics-events-in-mobile-apps). Si no realizas esta configuración, es posible que las métricas no incluyan el comportamiento de los compradores en todos los canales.
- Solicitar al [Soporte](https://support.vtex.com/) la activación de la nueva página.

## Métricas generales

La sección superior muestra el desempeño general de todas las búsquedas realizadas en la tienda. Los datos varían según el [periodo seleccionado para análisis y comparación](#seleccionar-periodo-de-analisis) y los [filtros definidos](#filtrar-informacion).

La línea continua representa el periodo actual seleccionado, mientras que la línea punteada representa el periodo de comparación.

![metricas-generales-gif](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/es/tutorials/beta/intelligent-search-beta/analytics-de-la-busqueda_1.gif)

Haz clic en cada métrica para ver el gráfico correspondiente. El gráfico muestra la evolución de la métrica seleccionada a lo largo del periodo. Al pasar el mouse sobre el gráfico en una fecha específica se muestran los datos de esa fecha.

Pasa el mouse sobre una de las métricas y haz clic en **Cambiar** para elegir otra que se muestre en la tarjeta y en el gráfico. Después, haz clic en la métrica que deseas ver. Esta selección también actualiza las columnas mostradas en la [tabla de términos buscados](#metricas-por-termino-buscado) a continuación.

La información presentada es:

|             **Métrica**            |                                                                                    **Descripción**                                                                                   |                                                                      **Considera**                                                                     |                                                                      **No considera**                                                                     |
| :--------------------------------: | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: | :----------------------------------------------------------------------------------------------------------------------------------------------------: | :-------------------------------------------------------------------------------------------------------------------------------------------------------: |
|       **Tasa de conversión**       |                         Porcentaje de búsquedas únicas que resultaron en una compra finalizada. Se calcula como (total de pedidos ÷ búsquedas únicas) × 100.                         | Búsqueda de _tenis_ con clic en "Tenis masculino" en la página de lista de productos (PLP) y compra finalizada. Cuenta como **1** búsqueda convertida. |                                             Compra realizada al navegar por categoría sin hacer una búsqueda.                                             |
| **Posición promedio de los clics** |       Posición promedio de los productos en los que se hizo clic en la lista de resultados, ponderada por el número de clics (suma de las posiciones de clic ÷ total de clics).      |                             Búsqueda de _tenis_ con clic en los productos de las posiciones 1 y 4. El promedio es **2.5**.                             |                      Clic en un banner de campaña que se muestra en la parte superior de la lista de resultados. No es una posición.                      |
|       **Tasa de clics (CTR)**      |      Porcentaje de búsquedas únicas que resultaron en al menos un clic en un producto de la PLP. Se calcula como (búsquedas únicas con clic ÷ total de búsquedas únicas) × 100.      |         Búsqueda de _tenis_, filtro de talla y dos clics en productos en la misma sesión. Cuenta como **1** búsqueda y **1** búsqueda con clic.        | Búsqueda de _tenis_, filtro de talla y ordenamiento por menor precio, sin ningún clic en producto. Cuenta como **1** búsqueda y **0** búsquedas con clic. |
|        **Ingresos totales**        | Suma del precio de los productos agregados al carrito a partir de un clic en un resultado de búsqueda durante la sesión. Cada ingreso se atribuye al término inicial de la búsqueda. |                 Búsqueda de _tenis_, clic en un producto de 199 USD y agregado al carrito. Cuenta **199 USD** para el término _tenis_.                 |     Compra de medias de 30 USD que ya estaban en el carrito antes de la búsqueda, sin clic en un resultado de búsqueda. No se incluye en los ingresos.    |
|       **Total de búsquedas**       |                                                           Recuento de términos de búsqueda únicos por sesión del comprador.                                                          |                        Búsqueda de _tenis_ y, en la misma sesión, búsqueda de _tenis para correr_. Cuenta como **2** búsquedas.                        |                       Búsqueda de _tenis_ seguida de filtro de talla y ordenamiento en la misma sesión. Cuenta como **1** búsqueda.                       |
|              **Clics**             |                                                                   Número total de clics en los productos de la PLP.                                                                  |                   Búsqueda de _tenis_ con clic en el producto A y luego en el producto B en la misma sesión. Cuenta como **2** clics.                  |                                  Haz clic en un banner de campaña que se muestra en la PLP. No es un clic en un producto.                                 |
|          **Clics únicos**          |              Recuento de búsquedas únicas que resultaron en al menos un clic en un producto en la PLP. Este es el numerador usado en el cálculo de la **tasa de clics**.             |                            Búsqueda por _tenis_ con dos clics en productos en la misma sesión. Cuenta como **1** clic único.                           |        Búsqueda por _tenis_ con un clic, seguida de búsqueda por _tenis para correr_ con un clic. Cuenta como **2** clics únicos, uno por búsqueda.       |
|             **Pedidos**            |                                             Recuento de pedidos únicos que contienen al menos un ítem agregado desde una PLP de búsqueda.                                            |                                 Pedido con dos tenis agregados desde la búsqueda por _tenis_. Cuenta como **1** pedido.                                |                            Pedido realizado solo con ítems agregados por la navegación por categoría o por la página de inicio.                           |

> ℹ️ Al considerar más de un día en el periodo de análisis, la **tasa de conversión**, la **tasa de clics** y la **posición promedio de los clics** se recalculan a partir de la suma de los valores del periodo (pedidos, clics y búsquedas), y no mediante el promedio simple de los valores diarios. Cuando no hay suficientes búsquedas o clics en el periodo seleccionado, estas métricas se muestran como _**-**_.

## Métricas por término buscado

El valor de un pedido se atribuye al último término buscado por el comprador. La tabla muestra el desempeño individual de cada término buscado en la tienda. Los datos varían según el [periodo seleccionado](#seleccionar-periodo-de-analisis) y los [filtros definidos](#filtrar-informacion).

![metricas-por-termino](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/es/tutorials/beta/intelligent-search-beta/analytics-de-la-busqueda_2.png)

La página muestra la siguiente información sobre cada término buscado en una tabla:

|                                                                            **Columna**                                                                           |                                                                          **Descripción**                                                                          |
| :--------------------------------------------------------------------------------------------------------------------------------------------------------------: | :---------------------------------------------------------------------------------------------------------------------------------------------------------------: |
|                                                                        Término de búsqueda                                                                       |                                                                 Término buscado por el comprador.                                                                 |
| Tasa de conversión, posición promedio de los clics, tasa de clics, ingresos totales, total de búsquedas, total de clics, total de clics únicos, total de pedidos | Las mismas métricas de [Métricas generales](#metricas-generales), mostradas por término buscado. Las columnas mostradas siguen la selección hecha en **Cambiar**. |

De forma predeterminada, la tabla se ordena por **Total de búsquedas**, incluso cuando esa columna no se muestra. Puedes ordenar por cualquier otra métrica mostrada, pero solo por un criterio a la vez. Para hacerlo haz clic en el nombre de la columna.

Utiliza el campo de búsqueda para encontrar un término específico. La búsqueda considera todas las páginas de la tabla, no solo las filas ya cargadas. La tabla carga 30 filas a la vez, y se cargan más filas automáticamente a medida que avanzas en la página.

Puedes seleccionar y copiar los datos de la tabla.

Pasa el mouse sobre un indicador de tendencia para ver las fechas exactas del periodo actual y del periodo de comparación.

## Seleccionar periodo de análisis

Los datos se actualizan cada hora. Para definir el periodo de análisis de la página sigue las instrucciones a continuación:

1. Haz clic en el periodo definido en la parte superior derecha de la página.
2. Elige una de las opciones disponibles:
    - **Hoy:** considera el inicio a las 12:00 a. m. del día actual, no las últimas 24 horas.
    - **Ayer**
    - **Últimos 7 días**
    - **Últimos 28 días**
    - Fechas personalizadas en los campos **Actual** y **Comparación**
3. Haz clic en `Aplicar`.

El periodo de comparación se puede cambiar manualmente al ingresar una fecha diferente en el campo **Comparación**. En este caso, solo la duración del periodo debe ser la misma, pero el rango de fechas en sí puede ajustarse libremente.

Si no se modifica, el periodo de comparación se definirá automáticamente como el periodo equivalente inmediatamente anterior. Ejemplo: al seleccionar **Últimos 7 días** la comparación se hará con los 7 días anteriores al periodo seleccionado si no especificas otro rango de fechas.

Cuando el periodo seleccionado es lo suficientemente corto, el eje X del gráfico pasa a mostrar horas en vez de días.

![seleccionar-periodo](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/es/tutorials/beta/intelligent-search-beta/analytics-de-la-busqueda_3.gif)

## Filtrar información

Puedes filtrar los datos mostrados en la página por los siguientes criterios:

|    **Filtro**   |            **Opciones**            |
| :-------------: | :--------------------------------: |
|     **Tipo**    |  Con resultados o sin resultados.  |
| **Dispositivo** |   Celular, tablet o computadora.   |
|   **Elemento**  |      Búsqueda o autocompletar.     |
|    **Idioma**   | Idiomas configurados en la tienda. |

Para aplicar filtros en la página sigue los pasos a continuación:

1. Haz clic en `Filtrar` en la parte superior derecha de la página.
2. Haz clic en el filtro deseado (**Tipo**, **Dispositivo**, **Elemento** o **Idioma**).
3. Marca la opción deseada.
4. Haz clic en `Aplicar`.

Puedes combinar los filtros disponibles.

Para remover un filtro repite los pasos 1 y 2 y haz clic en `Limpiar`.

![filtrar-informacion](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/es/tutorials/beta/intelligent-search-beta/analytics-de-la-busqueda_4.gif)

## Resolución de problemas

Si los datos no se muestran o parecen incorrectos verifica los siguientes escenarios.

|                               **Escenario**                               |                                                                                                            **Qué hacer**                                                                                                            |
| :-----------------------------------------------------------------------: | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: |
|    No hay datos para el periodo seleccionado con los filtros aplicados.   |      Verifica que el seguimiento de eventos vía [Activity Flow](https://developers.vtex.com/docs/guides/activity-flow) esté configurado. Para tiendas headless y aplicaciones consulta las [guías de seguimiento](#requisitos).     |
|                  Algunos números parecen desactualizados                  |                                       Los datos pueden estar temporalmente desactualizados. El comportamiento normal se restablecerá pronto. Espera y consulta la página nuevamente más tarde.                                      |
| Los datos no incluyen un canal de la tienda, como headless o aplicaciones | Las métricas pueden no reflejar el comportamiento del comprador en ese canal. Verifica que el canal envíe eventos a [Activity Flow](https://developers.vtex.com/docs/guides/activity-flow). Consulta los [Requisitos](#requisitos). |
|              Implementé Activity Flow, pero no veo los datos              |                          Verifica que la nueva página esté activada en tu tienda, ya que la versión anterior no muestra eventos de [Activity Flow](https://developers.vtex.com/docs/guides/activity-flow).                          |

## Más información

- [Intelligent Search](https://help.vtex.com/es/docs/tutorials/intelligent-search-vision-general)
- [Tracking search analytics events in headless web stores](https://developers.vtex.com/docs/guides/tracking-search-analytics-events-in-headless-web-stores)
- [Tracking search analytics events in mobile apps](https://developers.vtex.com/docs/guides/tracking-search-analytics-events-in-mobile-apps)
