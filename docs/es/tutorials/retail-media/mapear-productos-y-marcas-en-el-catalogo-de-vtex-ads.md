---
title: 'Mapear productos y marcas en el catálogo de VTEX Ads'
createdAt: 2026-09-10T00:00:00.000Z
updatedAt: 2026-12-11T00:00:00.000Z
contentType: tutorial
productTeam: Ads
slugEN: map-products-and-brands-in-vtex-ads-catalog
locale: es
---

En [**VTEX Ads**](/es/docs/tracks/retail-media), el **Catálogo de productos** es donde la cuenta de anunciante informa qué SKU de los publicadores pertenecen a cada una de sus marcas. Este mapeo es lo que permite a la plataforma calcular las [métricas de nuevos compradores de la marca (NTB)](/es/docs/tutorials/metricas-de-nuevos-compradores-de-la-marca-en-vtex-ads).

Este artículo explica cómo agregar tus productos a la pantalla **Mis productos**, crear marcas en la pantalla **Marcas** y vincular los productos a ellas, de forma manual, por sugerencia de la plataforma o mediante plantilla.

> ℹ️ El mapeo de productos y marcas y las métricas de NTB están en beta abierta, disponibles solo para cuentas de anunciante. Para habilitarlos en tu cuenta, ponte en contacto con el equipo de **VTEX Ads**.

## Por qué es necesario el mapeo

El campo de marca en el catálogo es completado libremente por cada publicador, sin estandarización. En la práctica, el mismo producto puede aparecer como `Aurivita`, `Indústrias Nortebela` o `jabón líquido` según el publicador, lo que impide identificar automáticamente y con confiabilidad qué productos pertenecen a cada marca.

Por eso, tú, como anunciante, debes realizar este mapeo: solo tú conoces tu portafolio y sabes qué SKU corresponden a cada marca, independientemente de cómo cada publicador registró el producto. A partir del mapeo, la plataforma sabe exactamente qué productos considerar en el historial de compras de cada comprador y puede calcular el NTB con precisión.

El mapeo inicial representa el mayor esfuerzo. Una vez realizado, el catálogo queda guardado y el cálculo se ejecuta automáticamente. A partir de ese momento, basta con incluir los nuevos productos a medida que se lancen.

## Antes de comenzar

Para mapear productos y marcas, es necesario:

- Tener acceso a **VTEX Ads** en una cuenta de anunciante con el **Catálogo de productos** habilitado. Sin la habilitación, el **Catálogo de productos** no aparece en el menú lateral. Para habilitarlo en tu cuenta, ponte en contacto con el equipo de **VTEX Ads**.
- Tener a mano la lista de tus productos y de tus marcas, preferiblemente con el EAN de cada producto, sobre todo si planeas usar la importación de lista o la plantilla.

## Agregar productos en Mis productos

La pantalla **Mis productos** reúne la lista de productos de tu cuenta de anunciante. Los productos se agregan a ella a partir del catálogo de los publicadores. Para agregar productos, sigue estos pasos:

1. En **VTEX Ads**, accede a **Catálogo de productos** > **Mis productos** en el menú lateral.
2. Haz clic en `+` en la parte superior de la tabla, junto a la búsqueda. Si la lista aún está vacía, haz clic en `Agregar productos`. También puedes usar el atajo `Shift` + `P`.
3. En la ventana modal **Agregar productos al catálogo**, en la pestaña **Buscar productos**, busca los productos por nombre, EAN o SKU. Prefiere el EAN: identifica el producto en todos los publicadores.
4. Selecciona los productos que pertenecen a tus marcas.
5. Haz clic en `Agregar (X)`, donde `X` es la cantidad de productos seleccionados.

Para agregar varios productos a la vez, usa la pestaña **Importar lista** de la misma ventana modal. Pega los códigos de los productos (EAN o SKU), uno por fila o separados por coma, o haz clic en `Cargar CSV` para cargar un archivo CSV, TSV o de texto plano. Luego, haz clic en `Buscar`, selecciona los productos encontrados y haz clic en `Agregar (X)`. Cada búsqueda admite hasta 500 EAN y 500 SKU. Este límite aplica a cada búsqueda, y no al total de productos en **Mis productos**.

Los productos agregados pasan a formar el catálogo de la cuenta de anunciante y quedan disponibles para vincularse a marcas en la etapa siguiente.

## Crear una marca

Después de agregar los productos, crea las marcas de tu portafolio. Una marca requiere al menos un producto. Para crear una marca, sigue estos pasos:

1. En **VTEX Ads**, accede a **Catálogo de productos** > **Marcas** en el menú lateral.
2. Haz clic en `+` en la parte superior de la tabla, junto a la búsqueda. Si aún no hay marcas registradas, haz clic en `Nueva marca`.
3. En la ventana modal **Nueva marca**, completa el campo **Nombre** con el nombre de la marca, por ejemplo `Aurivita`.
4. Localiza los productos de la marca de una de estas formas:
   - **Pestaña Buscar productos:** busca los productos por nombre, EAN o SKU.
   - **Pestaña Importar lista:** pega los códigos de los productos o haz clic en `Cargar CSV` para cargar un archivo. Luego, haz clic en `Buscar`.
5. Selecciona al menos un producto.
6. Haz clic en `Crear marca (X)`, donde `X` es la cantidad de productos seleccionados.

Repite el proceso para cada marca de tu portafolio. El NTB se calcula por marca, por lo que cada marca que quieras monitorear por separado debe crearse en la pantalla **Marcas**.

## Vincular productos a una marca

Los primeros productos se vinculan al crear la marca. Para vincular más productos a una marca que ya existe, usa la pantalla **Mis productos**. En la pantalla **Marcas**, el menú de cada marca solo ofrece las opciones `Renombrar` y `Eliminar`.

Cada producto puede tener como máximo una marca. Al vincular un producto a otra marca, el vínculo anterior se reemplaza.

> ℹ️ En la pantalla **Marcas**, la columna **Productos** muestra cuántos productos están vinculados a cada marca. Haz clic en esa cantidad, por ejemplo `12 productos`, para abrir la pantalla **Mis productos** filtrada por la marca y verificar los vínculos.

### Vincular varios productos a la misma marca

Para vincular varios productos a la misma marca, sigue estos pasos:

1. En **VTEX Ads**, accede a **Catálogo de productos** > **Mis productos** en el menú lateral.
2. Marca la casilla de selección de cada producto que quieras vincular. Si es necesario, usa la búsqueda o los filtros para localizar los productos.
3. En la barra de acciones que aparece en la parte inferior de la pantalla, haz clic en `Vincular a otra marca`.
4. En el campo **Marca de destino**, selecciona la marca.
5. Haz clic en `Vincular (X)`, donde `X` es la cantidad de productos seleccionados.

### Vincular un producto

Para vincular un único producto a una marca, sigue estos pasos:

1. En **VTEX Ads**, accede a **Catálogo de productos** > **Mis productos** en el menú lateral.
2. Haz clic en la fila del producto.
3. En el panel **Detalle del producto**, selecciona la marca en el campo **Marca**.
4. Haz clic en `Guardar cambio`.

### Revisar las sugerencias de la plataforma

La plataforma sugiere marcas para los productos de **Mis productos** que aún no tienen una marca vinculada. Cuando hay productos sin marca, una notificación en la parte superior de la pantalla **Mis productos** informa cuántos son. Para revisar las sugerencias, sigue estos pasos:

1. En la notificación, haz clic en `Sugerir marcas`.
2. En la ventana modal **Sugerencias de marcas para productos**, revisa la marca sugerida para cada producto en la columna **Marca sugerida**. Si es necesario, selecciona otra marca.
3. Haz clic en `Aplicar marcas (X)`, donde `X` es la cantidad de productos que se vincularán.

Si hay muchos productos sin marca, las sugerencias aparecen en lotes. Después de aplicar un lote, haz clic en `Sugerir marcas` de nuevo para revisar el siguiente.

Si prefieres continuar con el mapeo manual, haz clic en `Ignorar` en la notificación.

### Vincular marcas por plantilla

Para vincular productos a marcas diferentes de una sola vez, usa una plantilla. Sigue estos pasos:

1. En **VTEX Ads**, accede a **Catálogo de productos** > **Mis productos** en el menú lateral.
2. Haz clic en `Más acciones` > `Vincular marcas por plantilla`.
3. Si necesitas un modelo, haz clic en `Descargar modelo`.
4. Arrastra el archivo al área indicada o haz clic en ella para seleccionarlo. También puedes pegar el contenido de la plantilla en el campo **O pega el contenido**.
5. Haz clic en `Enviar`.
6. En la etapa de revisión, verifica la columna **Status** de cada fila. Las filas con error, como `EAN fuera del catálogo` o `EAN no válido`, no se vinculan. Para corregirlas, ajusta la plantilla, haz clic en `Atrás` y carga el archivo de nuevo.
7. Haz clic en `Aplicar (X)`, donde `X` es la cantidad de vínculos que se crearán. Si hay filas con error, solo se vinculan las filas válidas.

La plantilla debe cumplir con estos requisitos:

- **Columnas:** solo `EAN` y `Marca`. El vínculo se realiza mediante el EAN.
- **Filas:** hasta 5,000.
- **Formato:** archivo CSV o TSV, o contenido pegado en la pantalla. No se aceptan archivos XLSX.
- **EAN:** el producto debe existir en el catálogo de al menos un publicador. Si aún no está en **Mis productos**, se agrega al aplicar la plantilla.
- **Marca:** cada valor de la columna `Marca` debe corresponder a una marca ya creada en la pantalla **Marcas**. La plantilla no crea marcas.

> ⚠️ Si la marca de una fila no existe en la pantalla **Marcas**, el vínculo de esa fila falla. Después de aplicar la plantilla, una notificación informa cuántos vínculos se crearon y cuántas filas se ignoraron. Si la etapa de revisión muestra las filas como `No verificado`, la plataforma no pudo verificar la plantilla antes del envío. En ese caso, después de aplicar, verifica en la pantalla **Mis productos** si los productos quedaron vinculados a las marcas esperadas.

## Qué sucede después

En el dashboard de **VTEX Ads**, las métricas de NTB aparecen en las pestañas **Publicadores**, **Campañas** y **Anuncios**, en tarjetas y en las filas de las tablas. Para saber qué muestra cada pestaña, consulta [Disponibilidad por pestaña del dashboard](/es/docs/tutorials/metricas-de-nuevos-compradores-de-la-marca-en-vtex-ads#disponibilidad-por-pestana-del-dashboard).

En las filas de campañas y de anuncios y en los valores **Por campañas**, que consideran solo las compras atribuidas a los anuncios, los productos mapeados solo generan métricas de NTB mientras estén en campañas activas.

Las modificaciones en marcas y productos entran en vigor en el siguiente cálculo diario. Las compras de productos sin marca vinculada no se reconocen como compras de la marca, lo que puede aumentar el NTB. Por eso, vincula a cada marca todos los productos que le pertenecen. Siempre que lances un producto o comiences a vender un nuevo EAN, agrégalo a **Mis productos** y vincúlalo a la marca correspondiente.

Para entender qué mide cada métrica, cómo funciona la ventana de lookback y por qué el NTB puede ser mayor que las **Conversiones**, consulta [Métricas de nuevos compradores de la marca (NTB) en VTEX Ads](/es/docs/tutorials/metricas-de-nuevos-compradores-de-la-marca-en-vtex-ads).

## Saber más

- [Métricas de nuevos compradores de la marca (NTB) en VTEX Ads](/es/docs/tutorials/metricas-de-nuevos-compradores-de-la-marca-en-vtex-ads)
- [Métricas y atribución de VTEX Ads](/es/docs/tutorials/metricas-y-atribucion-de-vtex-ads)
- [Glosario de Retail Media](/es/docs/tracks/glosario-de-retail-media)
