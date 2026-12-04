---
title: 'Publicación de productos Amazon'
createdAt: 2026-07-24T18:40:00.000Z
updatedAt: 2026-12-04T17:40:00.000Z
contentType: tutorial
productTeam: Channels
slugEN: amazon-product-publishing
locale: es
---

La **Publicación de productos** es el punto único del Admin VTEX para poner a disposición los productos de tu catálogo en Amazon. Desde esta página, puedes vincular SKUs a anuncios que ya existen en Amazon o crear anuncios nuevos.

Al finalizar la [integración con Amazon](/es/docs/tracks/configurar-la-integracion-de-amazon), es necesario poner los productos de la tienda a disposición para que se anuncien en el marketplace. Todo SKU enviado a Amazon pasa primero por un proceso de vínculo: Amazon intenta unificar el anuncio con otros ya existentes del mismo producto a través del [EAN](https://sellercentral.amazon.com.br/learn/courses?ref_=su_course_accordion&moduleId=71d0b122-4e43-4547-a05a-04517e8f41a2&courseId=959bc7cb-2866-499c-b24a-8d3f6def1306&modLanguage=Portuguese&videoPlayer=youtube) o GTIN registrado en VTEX (equivalente al [ASIN](https://associados.amazon.com.br/resource-center/asin-amazon?ac-ms-src=rc-home-card) en Amazon). El resultado de este proceso determina en cuál de las dos pestañas aparece el SKU.

> ℹ️ Todos los productos deben tener [Almacén](/es/docs/tutorials/almacen) y [Precio](/es/docs/tracks/modulo-de-precios-vision-general) configurados antes de enviarse al marketplace. También es necesario configurar el [campo EAN](/es/docs/tutorials/agregar-o-editar-productos) de los productos que quieres enviar a Amazon. Para más detalles, consulta el tutorial [Envío de productos a Amazon](/es/docs/tracks/envio-de-productos-a-amazon).

La página **Publicación de productos** organiza los SKUs en dos pestañas, según el resultado de la búsqueda de Amazon en el catálogo del marketplace. Así, el seller identifica qué productos deben vincularse con un anuncio existente y cuáles deben registrarse como un anuncio nuevo.

Para acceder a ella, en el Admin VTEX, haz clic en **Marketplace > Amazon > Publicación de productos**, o ingresa **Publicación de productos** en la barra de búsqueda en la parte superior de la página.

Consulta a continuación el flujo de publicación en Amazon:

```mermaid
flowchart LR
    A[VTEX: SKU con EAN/GTIN]:::vtex --> B{Amazon: ¿encontró un<br/>anuncio correspondiente?}:::amazon

    B -->|Sí| C[Pestaña: Listos para vincular]:::vtex
    C --> D{Seller: ¿confirma<br/>el vínculo?}:::seller

    D -->|Sí| E[Status: Enviado<br/>SKU vinculado al ASIN]:::vtex
    E --> F[Amazon: procesa<br/>el vínculo]:::amazon

    D -->|No| G[El SKU sale de<br/>Listos para vincular]:::vtex
    G --> H{¿SKU elegible para<br/>anuncio propio?}:::amazon
    H -->|Sí| I[Pestaña: Listos para<br/>crear y enviar]:::vtex
    H -->|No| J[Seller: solicita una revisión<br/>en Seller Central, si lo desea]:::seller

    B -->|No| I
    I --> K[Seller: completa los atributos<br/>y hace clic en Guardar y enviar]:::seller
    K --> L[Status: Enviado<br/>anuncio nuevo creado]:::vtex
    L --> M{Amazon: ¿acepta<br/>el anuncio?}:::amazon
    M -->|Sí| N[Status: Publicado]:::amazon
    M -->|No| O[Status: Devuelto con error]:::amazon

    classDef vtex fill:#F71963,stroke:#F71963,color:#FFFFFF,stroke-width:2px
    classDef amazon fill:#001F3F,stroke:#001F3F,color:#FFFFFF,stroke-width:2px
    classDef seller fill:#727273,stroke:#727273,color:#FFFFFF,stroke-width:2px
```

Cada SKU aparece en una sola de las pestañas. Dónde aparece depende del resultado de la búsqueda del producto en el catálogo de Amazon. Después de confirmada la publicación, el SKU pasa a tener el status **Enviado** en la pestaña en la que estaba.

## Productos listos para vincular

En esta pestaña, el seller revisa y confirma o rechaza las sugerencias de vínculo entre los SKUs de VTEX y los anuncios que ya existen en Amazon. El contador junto al nombre de la pestaña muestra la cantidad de SKUs pendientes de revisión.

En el listado, puedes usar el campo **Buscar SKU o producto** para buscar por nombre del SKU o de la oferta en el catálogo de VTEX, y el filtro **Status** para filtrar por la situación actual de la sugerencia de vínculo.

![Pestaña Listos para vincular](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/en/tutorials/marketplace/integration-settings/amazon-product-publishing_1.png)

El EAN registrado en VTEX se usa para hacer la equivalencia con los ASINs correspondientes en Amazon. El seller debe confirmar la correspondencia entre EAN y ASIN para que los anuncios se vinculen correctamente.

### Presentación de los productos

Cada fila de la tabla compara el SKU de VTEX con la sugerencia de vínculo de Amazon e indica el status actual de la publicación. Conoce a continuación las columnas y los status posibles:

| Columna | Descripción |
| --- | --- |
| **SKUs VTEX** | Imagen, nombre e ID del SKU del producto registrado en VTEX. |
| **Sugerencia de vínculo del marketplace** | Imagen, nombre y ASIN sugerido por Amazon para vincular con el SKU. |
| **Status** | Situación actual de la sugerencia de vínculo. |

Los status posibles son:

- **Revisión pendiente:** la sugerencia de vínculo está pendiente de la revisión del seller.
- **Enviado:** el vínculo fue confirmado y enviado a Amazon.
- **Restringido:** Amazon aplicó una restricción de publicación a ese ASIN. Consulta la sección [Restricciones de publicación](#restricciones-de-publicacion).
- **Devuelto con error:** Amazon devolvió un error para ese envío.

### Detalles de la sugerencia

Al hacer clic en una fila de la tabla, accedes a la página **Detalles de la sugerencia**, que muestra la comparación lado a lado entre el SKU de VTEX y el anuncio sugerido por Amazon:

- **SKU VTEX:** tarjeta con imagen, nombre, ID del SKU y los atributos identificador (EAN) y marca del producto registrado en VTEX. El botón `Ver SKU en el catálogo` lleva a la página del producto en el catálogo de VTEX.
- **Producto a vincular:** tarjeta con imagen, nombre, ASIN y los atributos identificador y marca del anuncio sugerido. El botón `Ver producto` abre el anuncio correspondiente en el sitio de Amazon.
- **Otras sugerencias de vínculo:** panel lateral con otras sugerencias de ASIN para el mismo SKU, cuando existan.

Cuando Amazon no devuelve ninguna otra opción de anuncio para vincular al SKU, el panel **Otras sugerencias de vínculo** muestra el siguiente mensaje: *No hay otras sugerencias disponibles. Amazon no devolvió otras opciones para este SKU.*

![Detalles de la sugerencia con revisión pendiente](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/en/tutorials/marketplace/integration-settings/amazon-product-publishing_2.png)

![Detalles de una sugerencia ya enviada](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/marketplace/configurações-de-integrações/publicacao-de-produtos-amazon_3.png)

### Confirmar un vínculo

Para confirmar la sugerencia de vínculo mostrada, sigue los pasos a continuación:

1. Haz clic en el SKU deseado.
2. Revisa la información del SKU de VTEX y del producto sugerido por Amazon.
3. Haz clic en `Confirmar y publicar`, en la esquina superior derecha.
4. En la ventana modal de confirmación, haz clic en `Enviar` para confirmar o en `Cancelar` para volver sin enviar.

Después de la confirmación, el SKU pasa al status **Enviado**. Como el procesamiento en Amazon es asíncrono, el resultado de éxito o falla puede llegar más tarde. Consulta el resultado en el status del SKU y en [**Status de los anuncios**](/es/docs/tutorials/status-de-los-anuncios).

### Rechazar una sugerencia

Si la sugerencia de vínculo no es correcta, el seller puede rechazarla mediante el botón `Rechazar sugerencia`, en la esquina superior derecha. Al hacer clic, se muestran dos opciones:

- **Solo rechazar:** rechaza la sugerencia sin solicitar un nuevo análisis. El SKU se elimina del listado **Listos para vincular**.
- **Rechazar y solicitar revisión:** rechaza la sugerencia y orienta al seller a solicitar la revisión del vínculo directamente en Amazon Seller Central. El SKU se elimina del listado hasta que se haga la revisión en Amazon.

> ℹ️ Si el seller rechaza el vínculo sugerido, pero el SKU es elegible para convertirse en un anuncio propio, sale de la pestaña **Listos para vincular** y pasa a la fila de **Listos para crear y enviar**.

### Acciones en masa

En la pestaña **Listos para vincular**, también puedes confirmar varias sugerencias a la vez. Para ello, sigue los pasos a continuación:

1. Marca la casilla de selección junto a cada SKU deseado, o usa la casilla del encabezado de la tabla para marcar todos los ítems de la página.
2. Se muestra una barra fija en la parte inferior de la pantalla, con la cantidad de ítems seleccionados y el atajo para seleccionar todos los SKUs de la pestaña.
3. Haz clic en `Enviar` para continuar.
4. En la ventana modal de confirmación, haz clic en `Confirmar`.

Solo se procesarán los SKUs con status **Revisión pendiente** y, al finalizar, los SKUs procesados pasan al status **Enviado**.

### Restricciones de publicación

En algunos casos, Amazon aplica restricciones a la publicación de un anuncio. Esos SKUs aparecen en el listado con el status **Restringido** y, al abrirlos, muestran un aviso específico en la parte superior de la página **Detalles de la sugerencia**. Existen dos escenarios posibles:

![SKU con status Restringido en la pestaña Listos para vincular](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/en/tutorials/marketplace/integration-settings/amazon-product-publishing_3.png)

#### Restricción que requiere autorización

El seller puede publicar el anuncio, pero solo después de solicitar la aprobación de Amazon. En este caso, el aviso mostrado es: *Este producto tiene una restricción de publicación. Solicita autorización en Amazon Seller Central para continuar.*

El botón `Solicitar autorización`, a la derecha del aviso, lleva al seller a Amazon Seller Central para solicitar la liberación. Mientras no se conceda la autorización, el botón `Confirmar y publicar` permanece deshabilitado.

![Aviso de restricción de publicación con el botón Solicitar autorización](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/en/tutorials/marketplace/integration-settings/amazon-product-publishing_4.png)

#### ASIN no elegible

El seller no es elegible para listar ese ASIN. Esta falta de elegibilidad puede ocurrir por categoría, marca o historial de desempeño en Amazon, y no hay ninguna acción disponible para eludir la restricción directamente desde VTEX. En este caso, el aviso mostrado es: *Este anuncio no se puede publicar. Amazon marcó este ASIN como no elegible para publicación debido a restricciones de categoría, marca o desempeño.*

El link `Saber más`, a la derecha del aviso, dirige a más información sobre la elegibilidad de anuncios en Amazon, y el botón `Confirmar y publicar` permanece deshabilitado en este escenario.

![Aviso de ASIN no elegible para publicación](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/en/tutorials/marketplace/integration-settings/amazon-product-publishing_5.png)

#### Imágenes insuficientes

Amazon exige al menos cuatro imágenes para crear o vincular un anuncio. Cuando el anuncio sugerido no tiene imágenes suficientes, la página **Detalles de la sugerencia** muestra un aviso y el botón `Confirmar y publicar` permanece deshabilitado hasta que se agreguen las imágenes en el [catálogo de VTEX](/es/docs/tutorials/agregar-o-editar-productos).

![Aviso de imágenes insuficientes en el anuncio de Amazon](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/en/tutorials/marketplace/integration-settings/amazon-product-publishing_2.png)

## Productos listos para crear y enviar

En esta pestaña, el seller registra y envía SKUs que todavía no tienen correspondencia en Amazon, creando un anuncio nuevo. El contador junto al nombre de la pestaña muestra la cantidad de SKUs disponibles para registro.

En el listado, cada SKU muestra **nombre del SKU**, **SKU ID**, **Categoría Amazon** y **Status**. Puedes usar el campo **Buscar** para buscar por nombre del SKU o por SKU ID, y filtrar por **Categoría VTEX**, **Categoría Amazon**, **Marca** y **Status**. Los filtros pueden usarse de forma individual o combinada, según la estrategia de cada seller.

![Pestaña Listos para crear y enviar](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/marketplace/configurações-de-integrações/publicacao-de-produtos-amazon_4.png)

El registro de los productos presentados en esta pestaña se realiza manualmente, uno por uno, o utilizando [plantillas](#plantilla-de-registro-de-productos) creadas por el seller.

### Status del registro

Cada SKU tiene un status. Conoce a continuación cuáles son y qué representa cada uno:

- **Listo para registro:** el SKU está disponible para que el seller complete los atributos y lo envíe a Amazon.
- **Registro incompleto:** los atributos se completaron parcialmente.
- **Devuelto con error:** el SKU se envió a Amazon con alguna información incorrecta. En este caso, Amazon devuelve el error en el SKU, y el seller lo corrige y lo vuelve a enviar.
- **Enviado:** el SKU se completó correctamente y se envió a Amazon.
- **Publicado:** el SKU fue enviado por el seller y aceptado por Amazon. Estos ya están disponibles en el marketplace.

### Registrar un SKU

Para registrar un nuevo SKU, sigue los pasos a continuación:

1. En el Admin VTEX, accede a **Marketplace > Amazon > Publicación de productos** o ingresa **Publicación de productos** en la barra de búsqueda.
2. Selecciona la pestaña **Listos para crear y enviar**.
3. Selecciona el SKU que deseas registrar.
4. Completa los campos **Título**, **Descripción** y **Palabras clave**. Si lo deseas, usa las [sugerencias por IA](#sugerencias-por-ia) disponibles en cada campo.
5. Revisa la **Categoría** aplicada automáticamente y completa el [llenado de los atributos](#completar-atributos).
6. Haz clic en el botón `Guardar y enviar` para validar el registro y enviarlo a Amazon, o haz clic en el botón `Finalizar más tarde` para almacenar los datos ya registrados y finalizar después.

El botón `Guardar y enviar` permanece deshabilitado hasta que todos los atributos necesarios estén completos.

![Registro de SKU en la Publicación de productos](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/marketplace/configurações-de-integrações/publicacao-de-produtos-amazon_5.png)

Al finalizar el registro y enviar el SKU, este entra en una fila de procesamiento. El status cambia a **Enviado**, a la espera de que Amazon concluya el procesamiento. Cuando se acepta, el SKU cambia su status a **Publicado**; si se rechaza, el status cambia a **Devuelto con error** para que el seller lo corrija.

> ℹ️ El envío de los productos a Amazon es asíncrono. El resultado de éxito o falla se muestra solo cuando Amazon termina de procesar el vínculo o la creación del anuncio. El resultado se mostrará en el campo **Status** del SKU y también en [**Status de los anuncios**](/es/docs/tutorials/status-de-los-anuncios).

Al guardar y enviar, la información de la categoría de Amazon y de los atributos se replica a los SKUs de este producto que aún no se han enviado. Si lo prefieres, puedes desactivar esta replicación mediante el atajo `Desactivar replicación`, que se muestra en el banner informativo en la parte superior de la página de registro.

### Sugerencias por IA

En la pantalla de registro, el seller puede usar el botón `Sugerir` en los campos **Título**, **Descripción** y **Palabras clave** para generar sugerencias con la asistencia de Inteligencia Artificial.

- El título enviado a Amazon debe iniciar con el nombre de la marca. Puedes visualizar y editar el título en el campo correspondiente.
- Se deben registrar como mínimo tres palabras clave en el SKU.
- Las sugerencias de categoría se hacen con base en el título y la descripción. Recomendamos seleccionar una de las sugerencias de Amazon, pero puedes seleccionar una categoría diferente desde el árbol de categorías.

Al hacer clic en `Sugerir` en el campo **Descripción**, se muestra una tarjeta **Sugerencia de descripción** con el texto generado. El seller puede aplicar la sugerencia, regenerarla o cerrarla.

![Sugerencia de descripción por IA](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/marketplace/configurações-de-integrações/publicacao-de-produtos-amazon_6.png)

> ℹ️ Verifica la información generada antes de aplicarla.

### Completar atributos

Al abrir el formulario de registro, la IA sugiere y aplica automáticamente una categoría para el producto. En la parte inferior de la pantalla, aparecerá un aviso para confirmar que la categoría fue sugerida por IA. Si la sugerencia no tiene sentido, el seller puede deshacerla haciendo clic en el botón `Deshacer`.

Con la categoría aplicada, los atributos correspondientes se cargan automáticamente en el formulario. El seller debe completar todos los campos obligatorios. El botón `Cargar más atributos` solo se habilita cuando los campos mostrados están completos, y el botón `Guardar y enviar` queda disponible únicamente después de completar todos los atributos obligatorios.

![Cargar más atributos deshabilitado](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/marketplace/configurações-de-integrações/publicacao-de-produtos-amazon_10.png)

### Plantilla de registro de productos

Para optimizar el registro, el seller puede crear plantillas que se utilizarán para aplicar los valores de los atributos seleccionados a todos los SKUs de una misma categoría de Amazon.

#### Crear una plantilla

1. En el Admin VTEX, accede a **Marketplace > Amazon > Publicación de productos**, o ingresa **Publicación de productos** en la barra de búsqueda.
2. Selecciona la pestaña **Listos para crear y enviar**.
3. Haz clic en un producto con el status **Enviado** o **Publicado**.
4. Haz clic en el botón `Crear plantilla` y aparecerá una ventana modal en la pantalla.
5. Selecciona los atributos de esta categoría que deseas aplicar a otros SKUs de la misma categoría.
6. Haz clic en el botón `Confirmar`.

#### Gestionar plantillas

En la página de gestión de plantillas, es posible filtrar las plantillas por categoría de Amazon, eliminar una plantilla y editar una plantilla.

##### Editar plantilla

1. En el Admin VTEX, accede a **Marketplace > Amazon > Publicación de productos**, o ingresa **Publicación de productos** en la barra de búsqueda.
2. Selecciona la pestaña **Listos para crear y enviar**.
3. Haz clic en el botón `Gestionar plantillas`.
4. Selecciona la plantilla que deseas editar.
5. Realiza los cambios necesarios.
6. Haz clic en el botón `Guardar` para continuar con los cambios, o en `Descartar` para eliminar los cambios realizados.

Al editar una plantilla, es posible agregar nuevos atributos y eliminar atributos de la plantilla ya creada:

1. En la sección **Atributos**, haz clic en el botón <i class="fas fa-pencil-alt" aria-hidden="true"></i>.
2. Marca la casilla de los atributos que deseas incluir o eliminar.
3. Haz clic en el botón `Confirmar`.

Cuando se realiza alguna edición en la plantilla, se mostrará en el pie de la página la opción de visualizar los cambios, como en la siguiente imagen.

![Gestionar plantilla](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/marketplace/configurações-de-integrações/publicacao-de-produtos-amazon_7.jpg)

> ℹ️ Todos los cambios realizados en la plantilla se reflejarán en los SKUs de la categoría que aún no se han enviado.

##### Eliminar plantilla

Para eliminar una plantilla, sigue los pasos a continuación:

1. En el Admin VTEX, accede a **Marketplace > Amazon > Publicación de productos**, o ingresa **Publicación de productos** en la barra de búsqueda.
2. Selecciona la pestaña **Listos para crear y enviar**.
3. Haz clic en el botón `Gestionar plantillas`.
4. En la plantilla que deseas eliminar, haz clic en el botón <i class="far fa-trash-alt" aria-hidden="true"></i> `papelera`.
5. En la ventana modal que aparecerá en la pantalla, haz clic en el botón `Concluir`.
