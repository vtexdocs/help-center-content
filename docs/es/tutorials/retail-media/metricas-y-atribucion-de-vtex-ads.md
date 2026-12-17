---
title: 'Métricas y atribución de VTEX Ads'
createdAt: '2026-05-04T10:00:00.000Z'
updatedAt: '2026-12-17T00:00:00.000Z'
contentType: tutorial
productTeam: Others
slugEN: vtex-ads-metrics-and-attribution
locale: es
---

[VTEX Ads](https://help.vtex.com/es/docs/tracks/retail-media) ofrece un conjunto de métricas para ayudar a anunciantes, publicadores y agencias de marketing a medir el rendimiento de las campañas y el retorno sobre la inversión en publicidad. Las métricas están disponibles en todos los dashboards de VTEX Ads como **tarjetas de métricas** en la parte superior de cada pantalla y como **columnas** en las tablas correspondientes.

Este artículo describe las métricas disponibles y el modelo de atribución que determina cómo la plataforma atribuye las conversiones a los anuncios.

> ℹ️ Para más información sobre la terminología de retail media, consulta el [Glosario de Retail Media](https://help.vtex.com/es/docs/tracks/glosario-de-retail-media).

## Métricas de desempeño

Las siguientes métricas describen el volumen, la eficiencia y el resultado directo de las campañas.

### Métricas base

| Métrica                                         | Definición                                                                                                                                                                                                                                                     | Fórmula                                         |
| ----------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------- |
| **Impresiones**                                 | Número de veces que el anuncio se mostró en la pantalla del usuario, independientemente de la visibilidad.                                                                                                                                     | -                                               |
| **Clics**                                       | Número de clics en el anuncio.                                                                                                                                                                                                                 | -                                               |
| **Vistas**                                      | Número de vistas efectivas del anuncio (impresiones que cumplieron los criterios de visibilidad).                                                                                                                           | -                                               |
| **CTR** (Click-through rate) | Tasa de clics. Mide el engagement del anuncio en relación con el volumen de impresiones.                                                                                                                                       | (Clics / Impresiones) × 100  |
| **Costo**                                       | Inversión total en anuncios en el periodo. Etiqueta que se muestra a los anunciantes. El publicador ve el mismo valor como **Ingresos de anuncios**.                                                           | -                                               |
| **Ingresos de anuncios**                        | Valor total recibido por el publicador de la publicación de anuncios en ese periodo. Etiqueta que se muestra a los publicadores. Se refiere al mismo valor de la etiqueta **Costo** vista por los anunciantes. | -                                               |
| **CPM** (Costo por mil)      | Costo promedio por 1000 impresiones.                                                                                                                                                                                                           | (Costo / Impresiones) × 1000 |

> ℹ️ En campañas de formatos cobrados por **CPM** (banner, banner en video, marcas patrocinadas y Story), el total informado de **Vistas** puede superar al de **Impresiones** al alcanzar el **límite diario de presupuesto**. Este comportamiento es esperado y no indica un error en los informes.
>
> La definición de **Vistas** en la tabla anterior sigue siendo válida: son impresiones que cumplieron los criterios de visibilidad. En condiciones normales, representan un subconjunto de las impresiones.
>
> Bajo cobro por CPM, el recuento de **Impresiones** se valida en relación con el presupuesto, ya que impacta directamente el gasto de la campaña, y se detiene al alcanzar el límite diario. El recuento de **Vistas** no pasa por la misma validación y puede seguir registrándose incluso después de esa interrupción. Cuanto más cerca esté la campaña del límite, mayor tiende a ser la diferencia entre las métricas. Este comportamiento no aplica a **productos patrocinados**, que usan otro modelo de cobro.

### Métricas y cobro de anuncios Story

En los **anuncios Story**, **VTEX Ads** cobra solo por las **impresiones** según el **CPM** (costo por mil). La plataforma registra las **vistas** y los **clics**, pero no cobra por ellos.

Las siguientes reglas definen cómo la plataforma contabiliza cada métrica en este formato:

- **Impresiones:** cada tarjeta del carrusel genera una impresión cuando al menos el 30% de su superficie está visible en pantalla. Cargar el carrusel no genera impresiones para todas las tarjetas. En una misma sesión, **VTEX Ads** contabiliza una sola impresión por anuncio en un intervalo de cinco minutos.
- **Vistas:** el video debe reproducirse en la tarjeta o en el reproductor durante dos segundos continuos. Durante todo ese tiempo, al menos el 50% del video debe estar visible en pantalla y la página debe permanecer en primer plano. Una portada estática o un video en pausa no cuentan como vista.
- **Clics:** solo la primera interacción con el contenido del **Story** cuenta como clic. Esto incluye seleccionar la tarjeta, el producto, el botón de llamada a la acción, el video, el botón de reproducción o el de sonido. Los controles para volver al **Story** anterior, avanzar al siguiente, ampliar o cerrar el reproductor no cuentan como clics. La métrica no distingue los tipos de interacción.

La integración de seguimiento de conversiones que ya utiliza la tienda sigue enviando las **conversiones** a **VTEX Ads**.

### Conversiones e ingresos

| Métrica                                                 | Definición                                                                                                                                                                                            | Fórmula                                     |
| ------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------- |
| **Conversiones**                                        | Número total de conversiones atribuidas al anuncio (clic + vista), aplicando la prioridad Clic > Vista. Cada conversión se atribuye una única vez. | -                                           |
| **Conversiones (clic)**              | Número de conversiones atribuidas exclusivamente por clic.                                                                                                                            | -                                           |
| **Ventas**                                              | Valor monetario total de las ventas atribuidas al anuncio.                                                                                                                            | -                                           |
| **Ingresos**                                            | Ingresos totales atribuidos directamente al anuncio. Considera las ventas de los productos anunciados, sin incluir ventas asistidas.                                       | -                                           |
| **ACOS** (Advertising Cost of Sales) | Proporción de los ingresos gastados en publicidad. Cuanto menor es el ACOS, más eficiente es la campaña.                                                              | (Costo / Ingresos) × 100 |

### Tasa de conversión

| Métrica                         | Definición                                                                                                                                                                           | Fórmula                                                  |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------- |
| **Tasa de conversión**          | Eficiencia de conversión del anuncio. Utiliza vistas como denominador para todos los formatos para mantener consistencia entre los tipos de anuncio. | (Conversiones / Vistas) × 100         |
| **Tasa de conversión por clic** | Eficiencia de conversión sobre las interacciones de clic. Disponible para todos los formatos como métrica complementaria.                            | (Conversiones por clic / Clics) × 100 |

> ℹ️ Las métricas que informan un recuento o un total monetario (impresiones, clics, vistas, conversiones, ventas, ingresos y costo) son medidas directas y no tienen fórmula derivada.

## Modelo de atribución

La **atribución** es el proceso de asociar una venta a una o más interacciones del usuario con el anuncio. VTEX Ads atribuye una conversión a un anuncio cuando el usuario interactúa con él y, posteriormente, realiza una compra que cumple con las reglas de atribución de la plataforma. Las siguientes reglas determinan qué interacción recibe la atribución y en qué plazo.

### Ventana de atribución

La ventana de atribución define el periodo máximo en el que una compra puede atribuirse a una interacción elegible con el anuncio. Después de ese periodo, la conversión no se contabiliza como resultado del anuncio. Cada formato usa sus propias ventanas:

| Formato                | Ventana de clic | Ventana de vista                    |
| ---------------------- | --------------- | ----------------------------------- |
| Productos patrocinados | 7 días          | 1 día (24 horas) |
| Banner                 | 14 días         | 14 días                             |
| Banner en video        | 14 días         | 14 días                             |
| Marcas patrocinadas    | 14 días         | 14 días                             |
| Story                  | 14 días         | 14 días                             |

Por ejemplo, si un usuario hace clic hoy en un anuncio de producto patrocinado, una compra del producto anunciado realizada en los siete días siguientes puede atribuirse a ese anuncio. Si el usuario solo ve el anuncio, la compra debe ocurrir en un plazo de un día (24 horas) para atribuirse a la vista.

### Atribución consolidada

VTEX Ads usa un modelo de **atribución consolidada**, que considera tanto el clic como la vista como interacciones elegibles, dentro de sus respectivas ventanas:

- **Atribución por clic:** conversión atribuida a un usuario que hizo clic en el anuncio dentro de la ventana de atribución.
- **Atribución por vista:** conversión atribuida a un usuario que vio el anuncio sin hacer clic dentro de la ventana de atribución.

Todos los formatos se atribuyen por clic y por vista. Para productos patrocinados, la atribución por vista usa una ventana de un día. Para banners, banners en video, marcas patrocinadas y anuncios Story, la ventana de vista es de 14 días.

> ℹ️ La atribución por vista depende del **evento de view**, una señal técnica enviada por el publicador a la plataforma que registra que el usuario vio el anuncio. Los publicadores que no envían el evento de view no generan conversiones atribuidas por vista.

### Prioridad de atribución (último contacto)

VTEX Ads usa el modelo de **último contacto**, que atribuye la conversión a la interacción más reciente del usuario antes de la compra. Cuando hay un clic y vista registrado del mismo anuncio dentro de la ventana de atribución, el **clic tiene prioridad** (Clic > Vista). Así, cada conversión se atribuye una única vez, sin doble recuento.

| Escenario                                                                                                        | Atribución |
| ---------------------------------------------------------------------------------------------------------------- | ---------- |
| El usuario ve el anuncio y después hace clic y compra.                                           | Clic       |
| El usuario hace clic en el anuncio, después lo ve de nuevo y compra.                             | Clic       |
| El usuario solo ve el anuncio (sin hacer clic) y compra dentro de la ventana. | Vista      |
| El usuario solo hace clic y compra dentro de la ventana.                                         | Clic       |

> ℹ️ La interacción (clic o vista) debe ocurrir antes de la confirmación del pedido para que la conversión sea válida. Cada conversión se atribuye a un único anuncio y a una única interacción, sin división proporcional del crédito.

### Conversión directa y ventas asistidas

La interacción del usuario puede generar dos tipos de venta:

- **Conversión directa:** venta del propio producto anunciado, atribuida al anuncio por clic o por vista.
- **Venta asistida:** venta de **otro producto no anunciado**, comprado en el mismo pedido influenciado por el anuncio. Son los ingresos generados por ítems distintos del producto anunciado que se compraron junto con este como resultado de la interacción con el anuncio.

Por ejemplo, un anuncio de tenis lleva al cliente a comprarlos (conversión directa) y, en el mismo pedido, también compra medias (venta asistida).

### Mapeo de productos

Una campaña solo puede acreditarse por productos explícitamente asociados a ella.

- **Productos patrocinados (mapeo 1:1):** cada anuncio representa un único producto. Una interacción con el anuncio del producto A solo puede generar conversión directa para el producto A.
- **Banner, video y marcas patrocinadas (mapeo N:1):** cada creatividad se asocia a una lista de SKUs. Una interacción con la creatividad puede atribuirse a cualquiera de los productos de esa lista.
- **Story (mapeo según el destino):** cuando el destino es un producto, el anuncio representa ese único producto y solo puede generar conversión directa para él (mapeo 1:1). Cuando el destino es un link, el anunciante puede asociar una lista de productos al anuncio en **Productos para atribución**, y una interacción puede atribuirse a cualquiera de los productos de esa lista (mapeo N:1). Sin esa lista, el anuncio con link no genera conversiones.

> ℹ️ Dentro de una campaña, el desempeño de cada creatividad se informa por separado, lo que permite comparar los distintos anuncios de una misma campaña.

## Métricas de ROAS

El **ROAS** (Return on Ad Spend) mide el retorno sobre la inversión en publicidad. Las variantes de ROAS difieren en cuanto a los ingresos que se incluyen en el numerador. Todas comparten el mismo denominador (costo total de publicidad), por lo tanto, son directamente comparables.

Los siguientes términos de ingresos usados en las fórmulas distinguen los ingresos en dos dimensiones.

Por **origen de la atribución** (clic, vista o ambos):

- **Ingresos atribuidos:** ingresos de las conversiones directas del producto anunciado. Combina atribución por clic y por vista.
- **Ingresos atribuidos a clics:** proporción de los ingresos generados por conversiones atribuidas a clics.

Por **tipo de venta** (producto anunciado o productos influenciados):

- **Ingresos directos:** ingresos de las conversiones directas del producto anunciado. Se usa en contraposición a los ingresos asistidos.
- **Ingresos asistidos:** ingresos generados por ventas asistidas, es decir, de otros productos no anunciados comprados en el mismo pedido influenciado por el anuncio.

| Métrica           | Definición                                                                                                                                                                                                                                                           | Fórmula                                                        |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| **ROAS**          | Retorno sobre la inversión a partir de las conversiones atribuidas (clic y vista combinados).                                                                                                                                     | Ingresos atribuidos / Costo                                    |
| **ROAS por clic** | Ingresos generados por usuarios que hicieron clic en el anuncio. Disponible como métrica complementaria para comparación por canal de atribución.                                                                                    | Ingresos atribuidos a clics / Costo                            |
| **ROAS asistido** | Retorno sobre los ingresos asistidos: ingresos de otros productos del pedido que no eran el anunciado, pero fueron influenciados por el anuncio, divididos entre la inversión.                                                                 | Ingresos asistidos / Costo                                     |
| **ROAS total**    | ROAS total: suma los ingresos directos (producto anunciado) y los ingresos asistidos (otros productos del mismo pedido). Mide el impacto total de la campaña en el pedido completo. | (Ingresos directos + Ingresos asistidos) / Costo |

> ℹ️ Los ingresos atribuidos por vista se incluyen en el cálculo del **ROAS** consolidado, pero no se muestran como métrica aislada en los dashboards ni en las tablas.

Comparar el ROAS consolidado con el **ROAS por clic** ayuda a identificar qué campañas generan retorno principalmente por clics o por vistas. Esto es útil al evaluar productos patrocinados en comparación con banners o marcas patrocinadas.

> ⚠️ El **ROAS por clic** está disponible solo para usuarios con permisos de superadministrador (superAdmin) en VTEX Ads. Los usuarios estándar no ven esta métrica en los dashboards ni en las tablas.

## Métricas de ventas asistidas

Las métricas de ventas asistidas miden el impacto indirecto de un anuncio en las ventas de otros productos no anunciados que se compraron en el mismo pedido gracias a su influencia.

| Métrica               | Definición                                                                                                    | Fórmula |
| --------------------- | ------------------------------------------------------------------------------------------------------------- | ------- |
| **Pedidos asistidos**  | Número de pedidos con al menos un ítem asistido.                                              | -       |
| **Ingresos asistidos** | Ingresos de productos no anunciados comprados en el mismo pedido influenciado por el anuncio. | -       |
| **Ítems asistidos**    | Cantidad de ítems asistidos vendidos.                                                         | -       |

## Métricas de porcentaje de impresiones

El conjunto de métricas de **porcentaje de impresiones** muestra cuánto del volumen total de oportunidades de subasta elegibles capturó efectivamente el anuncio, y cuánto se perdió por clasificación o por presupuesto insuficiente. Las tres métricas comparten el mismo denominador y, juntas, suman aproximadamente el 100% del total de oportunidades.

El denominador común, llamado **Total de oportunidades**, corresponde a la suma de las subastas elegibles con presupuesto disponible y de las subastas perdidas por falta de presupuesto. Ese valor es una estimación, proyectada a partir del historial de distribución de impresiones y del tiempo en que la campaña quedó inactiva por presupuesto insuficiente, y no corresponde a un recuento exacto de subastas.

| Métrica                                                    | Definición                                                                                                                                     | Fórmula                                                            |
| ---------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| **Porcentaje de impresiones**                              | De todo el volumen de oportunidades elegibles, cuántas impresiones recibió efectivamente el anuncio.                                            | (Subastas ganadas / Total de oportunidades) × 100  |
| **Porcentaje de impresiones perdidas (por clasificación)**  | De todo el volumen de oportunidades elegibles, cuánto se perdió porque el anuncio quedó por debajo de la competencia en la clasificación de la subasta. | (Subastas perdidas por clasificación / Total de oportunidades) × 100 |
| **Porcentaje de impresiones perdidas (por presupuesto)**    | De todo el volumen de oportunidades elegibles, cuánto se perdió por falta de presupuesto disponible para competir. Valor estimado.              | (Subastas perdidas por presupuesto / Total de oportunidades) × 100 |

La **clasificación** es la posición del anuncio en el ranking de la subasta. Considera la oferta (CPC) y otros factores de relevancia evaluados por el ad server, y no solo el valor de la oferta.

La suma de las tres métricas corresponde a aproximadamente el 100% del Total de oportunidades, lo que permite identificar si la limitación de una campaña proviene de la clasificación, del presupuesto o de ambos.

> ℹ️ Cuando no hay subastas elegibles en el periodo o los datos aún no se han recopilado, las tres métricas muestran "-".
>
> Un valor de 0% en **Porcentaje de impresiones perdidas (por clasificación)** o en **Porcentaje de impresiones perdidas (por presupuesto)** indica que no hubo pérdida de ese tipo en el periodo.
>
> Un valor de 0% en **Porcentaje de impresiones** indica que el anuncio no recibió ninguna impresión en el periodo.

### Cómo interpretar las métricas

El porcentaje de impresiones, de forma aislada, muestra el tamaño de la oportunidad capturada, pero no la causa de la pérdida. Las dos métricas de impresiones perdidas indican qué limitación actuó en el periodo y, por lo tanto, qué ajuste tiende a ampliar la participación de la campaña.

| Métrica                                                   | Cómo interpretar                                                                                                                                              | Acción recomendada                                                                                    |
| --------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| **Porcentaje de impresiones**                             | Cuanto mayor, mejor: indica la porción del inventario disputable que el anuncio capturó efectivamente. Un valor bajo no revela la causa por sí solo.           | Consultar las dos métricas de impresiones perdidas para identificar la limitación.                    |
| **Porcentaje de impresiones perdidas (por clasificación)** | Cuanto mayor, peor: el anuncio disputó la subasta, pero no alcanzó una clasificación suficiente para ganar. Un valor alto y constante a lo largo del día indica poca competitividad. | Revisar la oferta (CPC) de la campaña, el principal factor de clasificación bajo control del anunciante. |
| **Porcentaje de impresiones perdidas (por presupuesto)**   | Cuanto mayor, peor: la campaña se quedó sin saldo y dejó de disputar subastas en algún momento del periodo.                                                    | Aumentar el presupuesto de la campaña o redistribuir el presupuesto diario a lo largo del periodo.     |

Por ejemplo, una campaña con **58%** de porcentaje de impresiones, **20%** de impresiones perdidas por clasificación y **22%** de impresiones perdidas por presupuesto capturó poco más de la mitad de las oportunidades en las que podría haber aparecido. Las pérdidas se dividen casi por igual entre las dos causas: en el 20% de las oportunidades el anuncio disputó la subasta y no ganó, y en el 22% la campaña no tenía saldo para disputar. En ese escenario, aumentar solo el presupuesto resolvería cerca de la mitad de la pérdida.

### Dónde encontrar las métricas

Las tres métricas están disponibles como tarjeta opcional y como columna opcional en las siguientes pestañas:

- **Vista anunciante:** pestañas **Publicadores**, **Campañas** y **Anuncios**.
- **Vista publicador:** pestañas **Anunciantes**, **Campañas** y **Anuncios**.

También están disponibles en los siguientes informes:

- **Informe de anuncios (anunciante y publicador):** nueva columna.
- **Informe gerencial (publicador):** nueva tarjeta en la pestaña **Costo de oportunidad** y en la sección **Campañas** de la pestaña **Anunciantes**.

> ℹ️ En las tarjetas y en las columnas, los nombres de las métricas aparecen abreviados como **% de impresiones ganadas**, **% de imp. perdidas (por clasificación)** y **% de imp. perdidas (por presupuesto)**.

## Métricas de nuevos compradores de la marca (NTB)

Las métricas de **nuevos compradores de la marca (NTB)**, en beta abierta, muestran cuántos de los compradores atribuidos a la campaña compraron productos de esa marca por primera vez y cuántos ingresos generaron esos compradores.

| Métrica                    | Definición                                                                                                             | Fórmula                                                  |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| **NTB Mensual**            | Número de compradores únicos atribuidos a la campaña que compraron productos de esa marca por primera vez.             | -                                                        |
| **% NTB Mensual**          | Proporción de nuevos compradores de la marca sobre el total de compradores atribuidos a la campaña.                    | (NTB Mensual / Total de compradores atribuidos) × 100    |
| **Ingresos NTB Mensual**   | Ingresos totales generados por los nuevos compradores de la marca atribuidos a la campaña.                             | -                                                        |
| **% Ingresos NTB Mensual** | Proporción de los ingresos atribuidos que provino de nuevos compradores de la marca.                                   | (Ingresos NTB Mensual / Ingresos totales atribuidos) × 100 |

Para conocer la definición de nuevo comprador de la marca, las ventanas de lookback disponibles y la interpretación de los resultados, consulta [Métricas de nuevos compradores de la marca (NTB) en VTEX Ads](/es/docs/tutorials/metricas-de-nuevos-compradores-de-la-marca-en-vtex-ads).

> ℹ️ Las métricas de **NTB** dependen del vínculo entre productos y marcas en el catálogo de **VTEX Ads**, que es diferente del [mapeo de productos](#mapeo-de-productos) de cada campaña. Para configurar este vínculo, consulta [Mapear productos y marcas en el catálogo de VTEX Ads](/es/docs/tutorials/mapear-productos-y-marcas-en-el-catalogo-de-vtex-ads).

### Ventana de medición de las métricas de NTB

Las cuatro métricas de **NTB** se calculan sobre una ventana fija de 30 días que termina en la fecha final seleccionada en el dashboard, independientemente de la fecha inicial. En cambio, las **Conversiones** reflejan solo el periodo filtrado.

Por eso, en periodos menores a 30 días, el **NTB Mensual** puede ser mayor que las **Conversiones**. Este comportamiento es esperado y no indica un error en los informes. Consulta el ejemplo detallado en [Métricas de nuevos compradores de la marca (NTB) en VTEX Ads](/es/docs/tutorials/metricas-de-nuevos-compradores-de-la-marca-en-vtex-ads).

> ℹ️ **Recomendación de análisis:** para comparar el **NTB Mensual** con el total de **Conversiones**, selecciona un periodo de 30 días en el dashboard. En ese caso, las bases de cálculo de ambas métricas se aproximan y los números se vuelven comparables.

## Comportamiento en ventanas de fechas mixtas

La metodología de atribución de los productos patrocinados cambió el 1 de julio de 2026 y comenzó a incluir conversiones por vista, además de las conversiones por clic. Además, para todos los formatos, la tasa de conversión comenzó a usar **vistas** en el denominador, en lugar del valor de clics usado anteriormente.

Por eso, las métricas como ROAS, tasa de conversión, conversiones e ingresos atribuidos se calculan de forma diferente antes y después de esa fecha.

Cuando el periodo seleccionado cruza el 1 de julio de 2026, el cálculo consolidado adopta la nueva metodología en todo el intervalo. En esos casos, el gráfico muestra una notificación visual en la fecha del cambio.

Para obtener resultados consistentes, selecciona el periodo de análisis de acuerdo con la metodología deseada:

- **Desempeño histórico:** selecciona periodos completamente anteriores al 1 de julio de 2026.
- **Nueva metodología:** selecciona periodos completamente a partir del 1 de julio de 2026.

> ⚠️ En ventanas de análisis que contienen el 1 de julio de 2026, la tasa de conversión se calcula con la nueva metodología en todo el intervalo. Las métricas con desglose por clic (**Conversiones (clic)**, **Tasa de conversión por clic** y **ROAS por clic**) están disponibles solo a partir del 1 de julio de 2026.

## Disponibilidad y acceso a los datos

- Las métricas base y de conversión están disponibles con historial sin restricción de fecha.
- El **ROAS por clic** no muestra datos anteriores al 25 de marzo de 2026.
- La personalización de tarjetas y columnas se mantiene entre sesiones. Los publicadores y anunciantes tienen configuraciones independientes.
- Las tarjetas y columnas opcionales de las métricas de **porcentaje de impresiones** siguen la misma persistencia de personalización entre sesiones.
- Cuando no hay datos para una métrica, el campo muestra cero.
- Las métricas de **NTB** son exclusivas de cuentas de anunciante. Las cuentas de publicador no tienen acceso a estas métricas. Las métricas están en beta abierta. Para habilitarlas en tu cuenta, ponte en contacto con el equipo de **VTEX Ads**.
- Las métricas de **NTB** están disponibles como tarjetas opcionales y como columnas en las pestañas **Publicadores**, **Campañas** y **Anuncios**. Para saber qué muestra cada pestaña, consulta [Disponibilidad por pestaña del dashboard](/es/docs/tutorials/metricas-de-nuevos-compradores-de-la-marca-en-vtex-ads#disponibilidad-por-pestana-del-dashboard).
- Las columnas de **NTB** muestran un guion (-), y no cero, cuando el dato no está disponible.
