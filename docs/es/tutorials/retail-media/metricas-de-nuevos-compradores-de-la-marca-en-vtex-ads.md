---
title: 'Métricas de nuevos compradores de la marca (NTB) en VTEX Ads'
createdAt: 2026-09-10T00:00:00.000Z
updatedAt: 2026-12-10T00:00:00.000Z
contentType: tutorial
productTeam: Ads
slugEN: vtex-ads-new-to-brand-metrics
locale: es
---

Las métricas de nuevos compradores de la marca (NTB) muestran cuántos de los compradores atribuidos a tus campañas en [**VTEX Ads**](/es/docs/tracks/retail-media) compraron productos de tu marca por primera vez, y cuántos ingresos generaron esos compradores. Ayudan a separar la adquisición de nuevos compradores de la recompra de quienes ya conocían la marca.

Este artículo explica qué mide cada métrica de NTB, cómo funcionan la ventana de lookback y la ventana de medición de 30 días, en qué pestañas del dashboard aparecen las métricas y cómo interpretar los resultados.

> ⚠️ Las métricas de NTB están en beta abierta. Para habilitarlas en tu cuenta, ponte en contacto con el equipo de **VTEX Ads**. Las métricas quedan disponibles a partir de la fecha en que se habilitan en tu cuenta, y no hay datos de NTB para periodos anteriores a esa fecha. Las métricas de NTB son exclusivas de cuentas de anunciante. Las cuentas de publicador no tienen acceso a estas métricas.

> ℹ️ No existe ningún dato de NTB antes del mapeo entre productos y marcas. Antes de consultar las métricas, completa el proceso descrito en [Mapear productos y marcas en el catálogo de VTEX Ads](/es/docs/tutorials/mapear-productos-y-marcas-en-el-catalogo-de-vtex-ads).

## Qué es un nuevo comprador de la marca

Un comprador se clasifica como nuevo comprador de la marca (NTB) cuando no realizó ninguna compra de productos de esa marca dentro de la [ventana de lookback](#ventana-de-lookback) anterior a la compra. La ventana de lookback es el periodo del historial de compras consultado en esa clasificación.

La clasificación sigue estas reglas:

- **Cálculo por marca:** el mismo comprador puede ser nuevo para una marca y recurrente para otra.
- **Historial considerado:** en campañas con un único publicador, el historial considerado es el de ese publicador. En campañas de [**VTEX Ads Network**](/es/docs/tutorials/modelos-de-campana-y-roles-en-vtex-ads), es el de los publicadores en los que se publicó la campaña.
- **Atribución de último contacto:** la conversión considerada en la clasificación es la atribuida por [último contacto](/es/docs/tutorials/metricas-y-atribucion-de-vtex-ads#prioridad-de-atribucion-ultimo-contacto).
- **Actualización diaria:** las métricas no se calculan en tiempo real, sino que se actualizan una vez al día.

> ℹ️ En inglés y en español, la interfaz usa **New to Brand (NTB)**. En portugués, usa **NCM**. Ambos nombres se refieren al mismo concepto, y la etiqueta que se muestra depende del idioma configurado en tu cuenta.

## Las cuatro métricas de NTB

La siguiente tabla describe qué mide cada métrica de NTB y cómo se calcula:

| Métrica | Qué mide | Fórmula |
| --- | --- | --- |
| **NTB Mensual** | Número de compradores únicos atribuidos a la campaña que compraron productos de esa marca por primera vez. | - |
| **% NTB Mensual** | Proporción de nuevos compradores de la marca sobre el total de compradores atribuidos a la campaña. | `(NTB Mensual / Total de compradores atribuidos) × 100` |
| **Ingresos NTB Mensual** | Ingresos totales generados por los nuevos compradores de la marca atribuidos a la campaña. | - |
| **% Ingresos NTB Mensual** | Proporción de los ingresos atribuidos que provino de nuevos compradores de la marca. | `(Ingresos NTB Mensual / Ingresos totales atribuidos) × 100` |

En los nombres de las métricas, **Mensual** se refiere a la [ventana de medición de 30 días](#ventana-de-medicion-de-30-dias), y no al mes calendario.

## Ventana de lookback

La ventana de lookback es el periodo del historial de compras que la plataforma consulta para decidir si un comprador es nuevo para la marca. Si el comprador no compró esa marca en ningún momento dentro de la ventana, se contabiliza como NTB.

Puedes elegir entre tres ventanas, según la frecuencia de compra de tu categoría:

| Ventana de lookback | Recomendada para |
| --- | --- |
| 3 meses | Categorías de alta frecuencia de compra. |
| 6 meses | Categorías de frecuencia intermedia. |
| 12 meses | Categorías de baja frecuencia o estacionales. |

No existen ventanas de lookback menores a tres meses. La ventana predeterminada es la de 12 meses. La ventana seleccionada aplica a las pestañas **Publicadores**, **Campañas** y **Anuncios**.

Cuanto mayor es la ventana, más estricto es el criterio: una ventana de 12 meses exige un año sin compras de la marca para que el comprador se considere nuevo. Por eso, cuanto mayor es la ventana, menor es el **% NTB Mensual** para los mismos compradores. Compara porcentajes solo cuando usen la misma ventana de lookback.

### Cómo cambiar la ventana de lookback

En las tablas de las pestañas **Publicadores**, **Campañas** y **Anuncios**, el indicador `Lookback NTB` muestra la ventana en uso, por ejemplo `Lookback NTB: 12 meses`. Para cambiarla, sigue estos pasos:

1. En la tabla de una de esas pestañas, haz clic en el indicador `Lookback NTB`.
2. En la ventana modal que se abre, selecciona una de las tres opciones disponibles.

El cambio se puede realizar en cualquier momento.

## Ventana de medición de 30 días

Las cuatro métricas de NTB se calculan sobre una ventana fija de 30 días que termina en la fecha final seleccionada en el dashboard, independientemente de la fecha inicial.

Del selector de fechas, las métricas de NTB usan solo la fecha final. Cambiar la fecha inicial no modifica estas métricas. Cambiar la fecha final desplaza la ventana de 30 días y puede modificarlas.

Por eso, el **% NTB Mensual** no se calcula sobre el número de **Conversiones** que se muestra en la pantalla. Las métricas **Conversiones** y **NTB Mensual** usan bases de cálculo diferentes:

- **Conversiones:** conversiones atribuidas dentro del periodo filtrado en el dashboard. Si el filtro seleccionado es de siete días, las conversiones reflejan esos siete días. Los plazos de atribución de cada formato se describen en [Ventana de atribución](/es/docs/tutorials/metricas-y-atribucion-de-vtex-ads#ventana-de-atribucion).
- **NTB Mensual:** de los compradores con compra atribuida en la ventana de 30 días que termina en la fecha final seleccionada, cuántos no compraron la marca dentro de la ventana de lookback.

### Por qué el NTB Mensual puede ser mayor que las Conversiones

Como **NTB Mensual** puede abarcar una ventana mayor que el periodo filtrado, puede contabilizar compradores que convirtieron antes del inicio de ese periodo. Veamos un ejemplo con el periodo del 21/08 al 27/08 seleccionado en el dashboard, es decir, siete días. Supongamos que cada comprador realizó una única compra y que todas las conversiones del periodo provinieron de nuevos compradores de la marca:

| Métrica en la fila de la campaña | Valor mostrado | Periodo de cálculo |
| --- | --- | --- |
| **Conversiones** | 6 | 21/08 al 27/08 (filtro aplicado) |
| **NTB Mensual** | 12 | 29/07 al 27/08 (30 días fijos) |

En los 30 días que **NTB Mensual** considera, 12 compradores compraron la marca por primera vez, todos con una compra atribuida a la campaña. Seis de ellos compraron entre el 21/08 y el 27/08, y son esas seis compras las que aparecen en **Conversiones**. Los otros seis compraron entre el 29/07 y el 20/08, dentro de la ventana de 30 días de **NTB Mensual**, pero fuera del periodo filtrado.

Este comportamiento es esperado y no indica un error en los informes.

Además de la diferencia de ventana, las dos métricas cuentan cosas diferentes: **Conversiones** cuenta compras, y **NTB Mensual** cuenta compradores únicos. Por eso, **NTB Mensual** no es un subconjunto de **Conversiones**.

> ℹ️ **Recomendación de análisis:** para comparar **NTB Mensual** con el total de **Conversiones**, selecciona un periodo de 30 días en el dashboard. En ese caso, las bases de cálculo de ambas métricas se aproximan, los números son más comparables y **NTB Mensual**, en general, no supera a **Conversiones**. Como cada valor cubre 30 días, **NTB Mensual** es más útil para lecturas mensuales que para seguimiento diario.

## Disponibilidad por pestaña del dashboard

Las métricas de NTB aparecen en las pestañas **Publicadores**, **Campañas** y **Anuncios**, como tarjetas opcionales y como columnas de las tablas. Para mostrar las tarjetas, actívalas en el selector de tarjetas.

En la pestaña **Publicadores**, las tarjetas de NTB aparecen en dos versiones: **Todos los orígenes**, que considera todas las compras de la marca, y **Por campañas**, que considera solo las compras atribuidas a los anuncios. En las pestañas **Campañas** y **Anuncios**, las tarjetas muestran solo la versión **Por campañas**.

La siguiente tabla muestra lo que exhibe cada pestaña:

| Pestaña | Tarjetas de NTB | Filas de la tabla |
| --- | --- | --- |
| **Publicadores** | **Todos los orígenes** y **Por campañas** | Una fila por publicador y la fila de **VTEX Ads Network**. |
| **Campañas** | **Por campañas** | Una fila por campaña, incluidas las campañas de **VTEX Ads Network**. |
| **Anuncios** | **Por campañas** | Una fila por anuncio. |

La fila de un publicador considera las campañas publicadas directamente en ese publicador. Las campañas de **VTEX Ads Network** aparecen en la fila de **VTEX Ads Network**.

Al leer los valores, considera estos puntos:

- La versión **Todos los orígenes** incluye compras orgánicas y de campañas. Por eso, el valor puede ser mayor que el de la versión **Por campañas**.
- El valor de la tarjeta cuenta a cada comprador una única vez entre los publicadores y no es la suma de la lista de publicadores.
- Las filas de publicadores, campañas o anuncios no deben sumarse para obtener un total.

En las pestañas en las que están disponibles, las cuatro columnas que se muestran son **NTB Mensual**, **% NTB Mensual**, **Ingresos NTB Mensual** y **% Ingresos NTB Mensual**. El gráfico de serie temporal también ofrece **NTB Mensual** e **Ingresos NTB Mensual** como opciones en el selector de métricas, lo que permite seguir la variación de las métricas a lo largo del tiempo. Cada punto diario del gráfico muestra el valor de la ventana de 30 días que termina ese día, y no los compradores de ese día.

## Datos no disponibles en las columnas de NTB

En las columnas de métricas de NTB, un guion (-) indica dato no disponible, y no un error. El dashboard de **VTEX Ads** puede mostrar un guion en los siguientes casos:

- La campaña no tiene productos vinculados a una marca.
- La campaña no estuvo activa en la [ventana de medición de 30 días](#ventana-de-medicion-de-30-dias).
- El dato aún está en procesamiento.

En las tarjetas, el guion también aparece cuando hay una búsqueda activa por publicador, seller o tag.

Si la campaña tiene productos vinculados a una marca y estuvo activa en la ventana de medición de 30 días, el guion indica que el dato aún está en procesamiento. En ese caso, espera al próximo ciclo de actualización diaria.

## Campañas multimarca

Para una lectura más limpia de NTB por marca, crea campañas separadas por marca. No es necesario pausar lo que ya está en circulación: el cambio aplica para los próximos ciclos de campaña.

## Actualización de los datos

Las métricas de NTB se actualizan una vez al día, con los datos del día anterior. No se actualizan en tiempo real.

Los cambios en marcas y productos comienzan a aplicarse en el cálculo diario siguiente. En las filas de campañas y de anuncios y en los valores **Por campañas**, los cambios aparecen siempre que el producto esté en alguna campaña activa. En esas filas y en esos valores, los productos vinculados a una marca, pero fuera de campañas activas, no generan métricas de NTB.

## Saber más

- [Mapear productos y marcas en el catálogo de VTEX Ads](/es/docs/tutorials/mapear-productos-y-marcas-en-el-catalogo-de-vtex-ads)
- [Métricas y atribución de VTEX Ads](/es/docs/tutorials/metricas-y-atribucion-de-vtex-ads)
- [Glosario de Retail Media](/es/docs/tracks/glosario-de-retail-media)
