---
title: 'Agente de Catálogo'
createdAt: 2026-11-25T00:00:00.000Z
updatedAt: 2026-11-25T00:00:00.000Z
contentType: tutorial
productTeam: Catalog
slugEN: catalog-agent
locale: es
subcategoryId: catalog-beta
seeAlso:
  - /es/docs/tutorials/ai-workspace-vision-general
  - /es/docs/tutorials/lista-agentes
  - /es/docs/tutorials/agente-de-colecciones
---

> ℹ️ El **Agente de Catálogo** está en fase beta cerrada, lo que significa que estamos trabajando para mejorarlo. Actualmente la disponibilidad es solo para cuentas seleccionadas. Si tienes alguna duda, ponte en contacto con [nuestro Soporte](https://supporticket.vtex.com/support).

El **Agente de Catálogo** es un agente de inteligencia artificial en [AI Workspace](https://help.vtex.com/es/docs/tutorials/ai-workspace-vision-general) que ayuda a los equipos de catálogo a mejorar el contenido de varios productos a la vez. Esto te permite corregir textos y agregar información más completa sin editar cada producto por separado en el Admin VTEX.

El agente está disponible en [AI Workspace](https://help.vtex.com/es/docs/tutorials/ai-workspace-vision-general) y está destinado a operadores de contenido y responsables de catálogo. Puedes recibir sugerencias en [iniciativas](https://help.vtex.com/es/docs/tutorials/ai-workspace-iniciativas) creadas por el agente o solicitar cambios mediante el chat. En ambos casos, tu equipo revisa las sugerencias antes de aplicar cualquier cambio al catálogo.

## Cómo funciona Agente de Catálogo

El agente sugiere cambios en cuatro campos:

- **Nombre del producto:** nombre que se muestra a los clientes en la página del producto y en otras áreas de la tienda.
- **Descripción:** texto principal que presenta las características y los beneficios del producto.
- **Título SEO:** título que puede aparecer como enlace a la página del producto en buscadores como Google.
- **Metadescripción SEO:** resumen que puede aparecer debajo de ese enlace en los resultados de los buscadores.

> ℹ️ SEO significa search engine optimization (optimización para motores de búsqueda) e incluye prácticas que ayudan a que las páginas aparezcan en los resultados de búsqueda.

Cada sugerencia puede seguir las [pautas de contenido de tu tienda](#configuracion-de-las-pautas-de-contenido), incluidas las reglas de escritura, el tono de voz y las restricciones. Como el texto se genera con inteligencia artificial, revisa cada sugerencia antes de aprobarla.

> ⚠️ El agente no crea ni elimina elementos del catálogo y no modifica datos como precios, stock o imágenes.

## Antes de comenzar

Antes de trabajar con **Agente de Catálogo**, verifica los siguientes requisitos:

- Tu cuenta debe tener acceso a la fase beta cerrada de [AI Workspace](https://help.vtex.com/es/docs/tutorials/ai-workspace-vision-general).
- Para crear o modificar pautas de contenido, tu usuario debe tener el permiso de gestión de pautas. Sin este permiso, solo puedes visualizar las pautas. Para solicitar este permiso, ponte en contacto con el [Soporte VTEX](https://supporticket.vtex.com/support).
- Para solicitar mejoras basadas en las reglas de escritura de tu tienda, crea las pautas de contenido antes de iniciar la solicitud.

> ℹ️ Para saber cómo funcionan las iniciativas, las tareas y los chats, consulta [AI Workspace - Iniciativas](https://help.vtex.com/es/docs/tutorials/ai-workspace-iniciativas), [AI Workspace - Tareas](https://help.vtex.com/es/docs/tutorials/ai-workspace-tareas) y [AI Workspace - Chat](https://help.vtex.com/es/docs/tutorials/ai-workspace-chat).

## Configuración de las pautas de contenido

Las pautas de contenido son las reglas de escritura de tu tienda. Se almacenan a nivel de cuenta, son compartidas por todos los usuarios y pueden incluir:

- **Reglas de contenido:** por ejemplo, usar el formato "nombre del producto + marca" en el título.
- **Tono de voz:** por ejemplo, usar un tono amigable y párrafos cortos.
- **Restricciones:** por ejemplo, nunca mencionar precios ni promociones.

> ❗ Actualizar las pautas reemplaza la versión anterior, que no se puede recuperar.

Para crear o actualizar las pautas, sigue estos pasos:

1. En AI Workspace, accede a la página **Mi asistente**.
2. En el **Caja de mensaje**, usa **Selección de agente** para seleccionar **Agente de Catálogo**.
3. Envía las reglas que el agente debe seguir.

    Ejemplos de solicitudes:

    - "Crea las pautas de contenido de la tienda con base en este texto", seguido de las reglas.
    - "Actualiza las pautas de contenido con base en este texto", seguido de las nuevas reglas.

4. Revisa las pautas en el panel lateral, llamado [canvas](https://help.vtex.com/es/docs/tutorials/ai-workspace-chat#canvas).
5. Confirma para guardar.

Las pautas confirmadas se aplican a las sugerencias generadas posteriormente para todos los usuarios de la cuenta.

### Ejemplo de pautas de contenido

El siguiente ejemplo organiza las reglas por campo e incluye restricciones generales:

- **Nombre del producto:** usa el formato tipo de producto + marca + modelo + característica principal. No escribas palabras completas en mayúsculas.
- **Descripción:** usa un tono amigable y párrafos cortos. Comienza con el beneficio principal y, luego, enumera las características.
- **Título SEO:** usa el formato nombre del producto + marca.
- **Metadescripción SEO:** escribe una o dos frases que expliquen qué es el producto y para quién se recomienda.
- **Restricciones generales:** nunca menciones precios, promociones ni plazos de entrega. No uses información que no esté en el registro del producto.

Al redactar las pautas:

- Organiza las reglas por campo.
- Define el formato, el orden de la información y los términos prohibidos.
- Registra las restricciones de forma explícita.
- Conserva una copia fuera de AI Workspace, ya que no hay historial de versiones.

## Iniciativa de Agente de Catálogo

En AI Workspace, una [iniciativa](https://help.vtex.com/es/docs/tutorials/ai-workspace-iniciativas) agrupa [tareas](https://help.vtex.com/es/docs/tutorials/ai-workspace-tareas) que trabajan hacia un objetivo. **Agente de Catálogo** opera dentro del alcance de una iniciativa específica de páginas de producto de baja calidad que están afectando la conversión de productos con alto tráfico.

Todas las tareas que ejecuta el agente se basan en esta iniciativa y tienen como objetivo mejorar la conversión de productos con alto tráfico corrigiendo sus páginas de producto.

Dentro de esta iniciativa, el agente crea tareas para mejorar:

- Títulos SEO débiles
- Metadescripciones SEO débiles
- Nombres de productos de baja calidad
- Descripciones de baja calidad

Para identificar contenido que necesita mejoras, el agente considera criterios como la claridad, la cantidad de información, la especificidad y la coherencia con los datos registrados del producto.

Para priorizar productos, el agente analiza los productos en stock responsables de la mayor parte de los ingresos recientes de la tienda. Luego, prioriza los productos con mayores ingresos entre aquellos cuyo contenido necesita mejoras. Cada iniciativa incluye hasta 300 productos.

Cada tarea abarca un solo campo y presenta sugerencias para los productos de la iniciativa. Cuando una tarea está esperando tu acción, abre la revisión y sigue las instrucciones en [Revisión y aplicación de sugerencias](#revision-y-aplicacion-de-sugerencias).

## Solicitar cambios mediante el chat

A través del [chat](https://help.vtex.com/es/docs/tutorials/ai-workspace-chat), envías una lista de productos, especificas los campos que deseas cambiar y seleccionas una de las siguientes formas de generar sugerencias:

- **Corrección específica:** describe exactamente qué deseas cambiar.
- **Mejora basada en pautas:** especifica los campos para que el agente sugiera textos de acuerdo con las reglas de tu tienda.

Para solicitar cambios, sigue estos pasos:

1. En AI Workspace, accede a la página **Mi asistente**.
2. En el **Caja de mensajes**, usa **Selección de agente** para seleccionar **Agente de Catálogo**.
3. Envía la lista de productos, los campos y, en el caso de una corrección específica, el cambio deseado.

    > ℹ️ Si no especificas los campos, el agente te preguntará si deseas cambiar el nombre del producto, la descripción, el título SEO o la metadescripción SEO. No se genera ninguna sugerencia antes de que respondas.

4. Revisa las sugerencias que se muestran en el canvas.

> ℹ️ Las solicitudes a continuación son ejemplos ilustrativos. Puedes escribir las instrucciones de otras formas.

En los ejemplos, el ID es el código numérico que identifica el producto en el catálogo.

| Método | Ejemplo de solicitud | Resultado esperado |
| :--- | :--- | :--- |
| Corrección específica | "Elimina el término 'Nuevo' de los nombres de los productos con ID 1021, 1022 y 1035." | El agente presenta una sugerencia de nombre sin el término para cada producto. |
| Mejora basada en pautas | "Mejora el título SEO y la metadescripción SEO de los productos con ID 2040, 2041, 2042 y 2043." | El agente presenta sugerencias para ambos campos de cada producto de acuerdo con las pautas. |

El agente no genera una sugerencia cuando el texto ya sigue las pautas o no necesita la corrección solicitada. Si ningún campo necesita un cambio, el agente informa el resultado en el chat.

Cuando una sugerencia entra en conflicto con las pautas, el agente informa el conflicto. En ese caso, actualiza las pautas o confirma que deseas aplicar el cambio de todos modos.

## Revisión y aplicación de sugerencias

El canvas de revisión muestra el valor **Actual** y la **Sugerencia** para cada campo. Toda sugerencia comienza como pendiente, y no se aplica ningún cambio al catálogo sin tu aprobación. Se usa la misma revisión tanto para las tareas de iniciativas como para las solicitudes hechas mediante el chat.

### Aprobar sugerencias

Puedes aprobar todas las sugerencias pendientes o solo una selección:

- **Todas las sugerencias pendientes:** haz clic en `Aprobar todo`. El botón muestra cuántas sugerencias se aprobarán.
- **Una selección:** selecciona las sugerencias deseadas y haz clic en `Aprobar` en la barra de selección. La acción solo afecta a las sugerencias seleccionadas.

Antes de aplicar los cambios, una confirmación indica cuántas sugerencias se aplicarán al catálogo y cuántas permanecerán pendientes.

Después de la confirmación, el campo muestra **Aplicando...** y la opción `Deshacer`. Mientras esta opción esté disponible, haz clic en `Deshacer` para devolver la sugerencia al estado pendiente sin modificar el catálogo. Después de hacer clic en `Aprobar todo`, una sola acción `Deshacer` revoca todas las aprobaciones de esa acción.

Cuando el cambio se aplica al catálogo, el campo muestra **Aprobado**. Si el cambio falla, el campo muestra **Error** y conserva el valor actual. Haz clic en `Intentar de nuevo` para repetir la acción. Un error en un campo no impide que se apliquen las demás sugerencias aprobadas.

### Ignorar sugerencias

Para ignorar varias sugerencias, selecciónalas y haz clic en `Ignorar` en la barra de selección. Para ignorar una sugerencia, haz clic en `Ignorar` en su menú de acciones.

Una sugerencia ignorada no modifica el catálogo. El campo muestra **Ignorado** y la opción `Deshacer`, disponible hasta que la tarea finalice.

### Solicitar un ajuste o una explicación

Para cada sugerencia, puedes:

- **Solicitar un ajuste:** haz clic en `Ajustar sugerencia`, describe el cambio y envíalo. El agente genera una nueva versión, que reemplaza la anterior y permanece pendiente. Por ejemplo: "Haz el título más corto y mantén la marca al principio."
- **Solicitar una explicación:** en el menú de acciones, haz clic en `Explicar`. El agente explica en el chat por qué hizo la sugerencia. Por ejemplo: "¿Por qué sugeriste este título para el producto con ID 1021?"

### Finalizar la tarea

Cuando se aprueban todas las sugerencias, la tarea finaliza automáticamente. Si todas las sugerencias se revisaron y al menos una se ignoró, AI Workspace te pide que confirmes que deseas finalizar la tarea. También puedes finalizar la tarea mientras haya sugerencias pendientes.

> ❗ Finalizar una tarea no se puede deshacer. Las sugerencias pendientes se registran como ignoradas y no modifican el catálogo.

Para finalizar la tarea manualmente:

1. En el canvas de revisión, haz clic en `Finalizar`.
2. Revisa qué sugerencias no se aplicarán.
3. Confirma que deseas finalizar la tarea.

Después de finalizar la tarea, el canvas muestra **Tarea finalizada** y pasa a ser de solo lectura. Las sugerencias aprobadas permanecen aplicadas, mientras que las sugerencias ignoradas y no revisadas conservan el valor actual del campo. El chat sigue disponible para consultas, como solicitar una lista de los productos modificados.

## Limitaciones de la fase beta cerrada

Durante la fase beta cerrada, el agente tiene las siguientes limitaciones:

- El agente solo modifica el nombre del producto, la descripción, el título SEO y la metadescripción SEO.
- Cada solicitud acepta un número limitado de productos. Si la lista supera este límite, el agente no procesa la solicitud. Divide los productos en listas más pequeñas y envía una solicitud por cada lista.
- Una vez definidos los productos y los campos de una tarea, no puedes agregar otros elementos. Inicia un nuevo chat para trabajar con otros productos o campos.
- Las pautas solo se pueden crear y actualizar mediante el chat. No puedes cargar un archivo ni recuperar versiones anteriores.
- El agente no garantiza una redacción exacta. Revisa las sugerencias y solicita ajustes cuando sea necesario.

## Preguntas frecuentes

### ¿Por qué no se incluyó mi producto?

En las iniciativas, es posible que el producto no cumpla con los criterios de stock, ingresos o priorización. Cada iniciativa incluye hasta 300 productos. En las solicitudes hechas mediante el chat, el producto no aparece en la revisión cuando ninguno de los campos solicitados necesita un cambio.

### ¿Por qué el agente no sugirió un cambio para un campo?

El agente no genera sugerencias cuando el texto ya sigue las pautas o no necesita la corrección solicitada. Tampoco modifica campos distintos del nombre del producto, la descripción, el título SEO y la metadescripción SEO.

### ¿Por qué no se procesó mi solicitud?

Es posible que la lista haya superado el límite de productos o que el agente no pueda realizar la acción solicitada. Para listas largas, divide los productos en grupos más pequeños. Para crear productos o modificar precios, stock e imágenes, usa el Admin VTEX.

### ¿Puedo agregar productos a una tarea completada?

No. Para trabajar con otros productos o campos, inicia un nuevo chat.
