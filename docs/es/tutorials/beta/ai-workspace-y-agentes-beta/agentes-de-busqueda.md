---
title: 'Agentes de búsqueda'
createdAt: 2026-12-02T12:00:00.000Z
updatedAt: 2026-12-02T12:00:00.000Z
contentType: tutorial
productTeam: Intelligent Search
slugEN: search-agents
locale: es
---

> ℹ️ Los **Agentes de búsqueda** se encuentran en beta cerrada, lo que significa que estamos trabajando para optimizarlos. Actualmente solo están disponibles para cuentas seleccionadas que usan [AI Workspace](https://help.vtex.com/en/docs/tutorials/ai-workspace-overview). Si tienes alguna duda ponte en contacto con nuestro [Soporte comercial](https://help.vtex.com/es/docs/tracks/soporte-comercial).

Los **Agentes de búsqueda** son agentes de inteligencia artificial que te ayudan a mejorar la búsqueda de tu tienda con [Intelligent Search](https://help.vtex.com/es/docs/tutorials/intelligent-search-vision-general). Analizan cómo buscan tus clientes, diagnostican problemas y hacen recomendaciones sobre cómo solucionarlos. Tú decides qué recomendaciones aplicar.

Los agentes funcionan de dos maneras:

- **Iniciativas:** los agentes detectan problemas de búsqueda por su cuenta y organizan las acciones que se deben realizar.
- **Conversación:** preguntas sobre la búsqueda de tu tienda y solicitas análisis o ajustes.

Para comenzar accede a AI Workspace, el entorno VTEX donde trabajas con agentes de IA. Para ver las iniciativas accede a la pestaña **Mis iniciativas**. Para conversar accede a la pestaña **Mi Asistente** y, en el chat, selecciona **Agente de Optimización de Búsqueda**. La página del agente consta de una ventana de conversación y preguntas sugeridas para iniciar un análisis.

## Prerrequisitos

Para usar los agentes debes cumplir con los siguientes requisitos:

- Debes tener acceso a [AI Workspace](https://help.vtex.com/es/docs/tutorials/ai-workspace-vision-general).
- Tu tienda debe tener [Intelligent Search](https://help.vtex.com/es/docs/tutorials/intelligent-search-vision-general) activo.
- [Activity Flow](https://developers.vtex.com/docs/guides/activity-flow) debe estar instalado en tu tienda y recopilar eventos de búsqueda. Las tiendas que usan FastStore, Store Framework o Legacy CMS Portal no requieren configuración. Para tiendas headless y aplicaciones móviles consulta las guías de instalación ([headless](https://developers.vtex.com/docs/guides/installing-activity-flow-in-headless-stores), [mobile](https://developers.vtex.com/docs/guides/installing-activity-flow-in-mobile-apps)) y de seguimiento de eventos de búsqueda ([headless](https://developers.vtex.com/docs/guides/tracking-search-analytics-events-in-headless-web-stores), [mobile](https://developers.vtex.com/docs/guides/tracking-search-analytics-events-in-mobile-apps)).

## Conceptos

El trabajo en AI Workspace se organiza en torno a tres conceptos:

- **Iniciativa:** un problema encontrado en la búsqueda de la tienda.
- **Tarea:** la acción se debe realizar para resolver el problema. Una iniciativa puede tener varias tareas.
- **Asignada a:** quién ejecuta cada tarea. Algunas las resuelve el propio agente y otras dependen de alguien de tu equipo. Nada cambia en tu tienda sin tu aprobación.

> ℹ️ Más información en [AI Workspace y agentes - Glosario](https://help.vtex.com/es/docs/tutorials/ai-workspace-glosario).

## Iniciativas

Las iniciativas pasan por dos agentes: el primero detecta el problema y el segundo descubre la causa y recomienda una acción.

### Agente de Monitoreo de Búsqueda

El **Agente de Monitoreo de Búsqueda** analiza semanalmente los datos de búsqueda de tu tienda y abre una iniciativa cuando detecta un problema. En este momento muestra lo que está ocurriendo y qué términos de búsqueda se ven afectados, pero aún no explica el motivo.

![Pantalla de iniciativa en AI Workspace, con diagnóstico, hallazgos clave, tareas y actividad](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/beta/ai-workspace-e-agentes-beta/agentes-de-busca_1.png)

Las iniciativas que el agente puede abrir son:

| Iniciativa                                                            | Descripción                                                                                                                                                                                                                                                                                                                                                               | Frecuencia |
| :-------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | :--------- |
| Términos sin resultados                                               | Búsquedas que no devuelven ningún producto y que conforman la tasa de búsquedas sin resultados (Zero Results Rate o ZRR). La iniciativa se abre cuando el ZRR de la tienda supera el 8% en los últimos 28 días. Al revisar las tareas de términos sin resultados considera que algunos términos pueden reflejar productos que la tienda intencionalmente no comercializa. | Semanal    |
| Búsquedas populares sin clics                                         | Términos con alto volumen de búsquedas y baja tasa de clics (CTR).                                                                                                                                                                                                                                                                                                        | Semanal    |
| Los compradores se interesan en productos pero no completan el pedido | Términos con buena tasa de clics (CTR) pero baja conversión.                                                                                                                                                                                                                                                                                                              | Semanal    |
| Las reglas de sinónimos están perjudicando los resultados de búsqueda | Sinónimos que están afectando los resultados o que no tienen ningún resultado práctico.                                                                                                                                                                                                                                                                                   | Mensual    |

> ℹ️ Antes de incluir un término en una iniciativa, el agente verifica si tiene un volumen de búsqueda relevante. Los casos puntuales no aparecen en la iniciativa.

Los agentes solicitan tu confirmación antes de aplicar cualquier acción. Incluso después de ejecutar la tarea puedes abrir una conversación sobre la iniciativa.

### Agente de Optimización de Búsqueda

El **Agente de Optimización de Búsqueda** analiza cada término de la iniciativa para descubrir por qué ocurre el problema, ya que un mismo problema puede tener causas diferentes. Por ejemplo, una búsqueda popular puede no recibir clics porque:

- Una regla de merchandising oculta el producto más relevante.
- Los productos que se muestran están inactivos en el catálogo.
- Los productos están sin stock.

Para cada causa, el agente crea una tarea con la acción recomendada y el responsable asignado. Después de tu aprobación, el agente crea o remueve sinónimos, desactiva reglas de merchandising y crea redirecciones.

Si lo recomendado es cambiar otras configuraciones, el agente explica la causa y sugiere una acción. Tu equipo es responsable de realizar ajustes de catálogo, stock, surtido, envío y pago.

> ℹ️ Si descartas una tarea, el agente no volverá a sugerir la misma acción.

![Pantalla de una tarea en AI Workspace, asignada al Agente de Optimización de Búsqueda, con la lista de términos sin resultados](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/beta/ai-workspace-e-agentes-beta/agentes-de-busca_2.png)

## Conversar con el Agente de Optimización de Búsqueda

Además de las iniciativas, puedes conversar con el **Agente de Optimización de Búsqueda** en AI Workspace para hacer preguntas sobre la búsqueda de la tienda, solicitar un análisis o realizar ajustes. También puedes abrir la conversación desde una tarea para comprender mejor una recomendación.

![Apertura de la conversación con el Agente de Optimización de Búsqueda en el chat de AI Workspace](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/beta/ai-workspace-e-agentes-beta/agentes-de-busca_3.gif)

El agente recibe mensajes en lenguaje natural y responde en el mismo idioma del mensaje. Las siguientes acciones están organizadas por tema.

> ⚠️ Los ejemplos de instrucciones mostrados son solo ilustrativos y no son la única forma de interactuar con el agente.

### Diagnósticos de búsqueda

| Acción                                   | Descripción                                                                                                                                                                                                                                                                         | Ejemplo de instrucción                                                                         |
| :--------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------- |
| **Explorar una búsqueda**                | Ejecuta una búsqueda como la vería un comprador: resultados totales, redirección, [reglas de merchandising](https://help.vtex.com/es/docs/tutorials/reglas-de-merchandising) activas y factores de ranking de resultados, incluso por código postal en tiendas con regionalización. | "Muéstrame cómo se ve la búsqueda de 'mocasines de charol' para el código postal 06600."       |
| **Explicar la posición de un producto**  | Muestra por qué un producto está en determinada posición o no se muestra en una búsqueda, considerando la coincidencia de palabras, la búsqueda semántica, las reglas de merchandising, el stock y la visibilidad del catálogo.                                                     | "¿Por qué el producto 'Tenis Runner Pro' no se muestra en la búsqueda de 'tenis para correr'?" |
| **Mostrar los filtros de una búsqueda**  | Muestra los filtros que recibe el comprador, con el recuento de productos por valor, y explica por qué un filtro está oculto o ausente.                                                                                                                                             | "¿Qué filtros aparecen para la búsqueda 'camiseta'?"                                           |
| **Comparar configuración**               | Compara los primeros resultados con y sin búsqueda semántica, redirecciones, reglas de merchandising, factores de ranking de resultados o coincidencia por palabras clave, sin cambiar la tienda.                                                                                   | "Compara los resultados de 'vestido' con y sin búsqueda semántica."                            |
| **Diagnosticar términos sin resultados** | Analiza individualmente los términos sin resultados, explica por qué no devuelven productos y propone sinónimos o redirecciones para tu confirmación. El análisis en masa de términos sin resultados se realiza en iniciativas.                                                     | "¿Por qué la búsqueda de 'diadema' no devuelve ningún resultado?"                              |

### Configuración de la búsqueda

| Acción                                             | Descripción                                                                                                                                                                                                                                         | Ejemplo de instrucción                              |
| :------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------- |
| **Consultar la configuración de la tienda**        | Resume cómo está configurada la búsqueda (coincidencia de consultas, factores de ranking de resultados, búsqueda semántica, filtros, orden, autocompletado y regionalización) y cuántos sinónimos, redirecciones y reglas de merchandising existen. | "¿Cómo está configurada la búsqueda de mi tienda?"  |
| **Ver la configuración que aplica a una búsqueda** | Enumera las reglas de merchandising, las redirecciones y los sinónimos que afectan a una consulta o a una categoría. Indica cuáles están activas y cuáles no, y explica el motivo.                                                                  | "¿Qué influye en los resultados al buscar 'tenis'?" |
| **Enumerar reglas de merchandising**               | Muestra todas las reglas de la tienda o filtra por status: aplicadas ahora, activas con periodo vencido, programadas o desactivadas.                                                                                                                | "¿Qué reglas de merchandising están activas ahora?" |

### Sinónimos

| Acción                  | Descripción                                                                                                                                                                                             | Ejemplo de instrucción                                                                                                                                    |
| :---------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | :-------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Crear sinónimos**     | Crea sinónimos unidireccionales (buscar A también devuelve B, pero no al revés) o bidireccionales (todos los términos se encuentran). El agente también sugiere sinónimos para términos sin resultados. | "Crea un sinónimo para que 'tenis' también devuelva resultados de 'calzado deportivo'." "Registra un sinónimo bidireccional entre 'notebook' y 'laptop'." |
| **Gestionar sinónimos** | Busca las reglas registradas y las activa o desactiva individualmente, en masa o todas las inactivas a la vez. Las reglas no pueden eliminarse a través del chat.                                       | "Desactiva el sinónimo entre 'blazer' y 'saco'."                                                                                                          |
| **Exportar sinónimos**  | Genera un archivo .csv con las reglas activas de la tienda y un link temporal para descarga.                                                                                                            | "Exporta los sinónimos activos de la tienda en CSV."                                                                                                      |

> ℹ️ Consulta [Sinónimos](https://help.vtex.com/es/docs/tutorials/sinonimos).

### Redirecciones y reglas de merchandising

| Acción                                 | Descripción                                                                                                                                                                                                                                                         | Ejemplo de instrucción                                                                               |
| :------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | :--------------------------------------------------------------------------------------------------- |
| **Crear redirecciones**                | Redirige al comprador a una URL de destino cuando la búsqueda coincide con los términos configurados. El agente también sugiere [redirecciones](https://help.vtex.com/es/docs/tutorials/redirecciones) para términos que se beneficiarían de una página específica. | "Redirige las búsquedas de 'Black Friday' a nuestra página de promociones."                          |
| **Crear reglas de merchandising**      | Promueve, degrada, inserta o remueve productos en los resultados de una búsqueda, una categoría o todas las búsquedas, con un periodo opcional. Antes de guardar, muestra una vista previa de los primeros resultados y solicita tu confirmación.                   | "Promueve productos de la categoría 'Verano' en las búsquedas de 'bikini' durante el mes de agosto." |
| **Desactivar reglas de merchandising** | Desactiva las reglas existentes encontradas por nombre.                                                                                                                                                                                                             | "Desactiva la regla de merchandising 'Promoción de verano'."                                         |

> ℹ️ Consulta [Redirecciones](https://help.vtex.com/es/docs/tutorials/redirecciones) y [Reglas de merchandising](https://help.vtex.com/es/docs/tutorials/reglas-de-merchandising).

### Informes de impacto

| Acción                  | Descripción                                                                                                                                                                                                                   | Ejemplo de instrucción                                                             |
| :---------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------- |
| **Generar informes**    | Genera un informe en PDF sobre el impacto de las acciones del agente durante un periodo, comparando cada término afectado antes y después durante el mismo número de días. El link de descarga es temporal.                   | "Genera un informe en PDF sobre el impacto de tus acciones durante el último mes." |
| **Listar informes**     | Lista los informes ya generados con fecha y link de descarga actualizado.                                                                                                                                                     | "¿Qué informes de impacto ya se generaron?"                                        |
| **Analizar un informe** | Explica el resultado general (tasa de clics, búsquedas sin resultados, pedidos e ingresos), las mayores ganancias y caídas por término, y los próximos pasos. Las reglas de merchandising también se incluyen en el análisis. | "Muéstrame el impacto de los sinónimos que creamos la semana pasada."              |

> ℹ️ Un término solo se marca como mejor o peor con al menos 30 búsquedas y una variación de la tasa de clics de 5 puntos porcentuales o más. El informe se cierra a los 31 días y ya no se actualiza.

### Historial de acciones

| Acción                                  | Descripción                                                                                                                                                                                                        | Ejemplo de instrucción                                      |
| :-------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------- |
| **Consultar acciones completadas**      | Muestra el historial de cambios del agente (sinónimos, redirecciones y reglas de merchandising), incluida la fecha, el autor de cada cambio y los términos afectados, incluso después de que la tarea se complete. | "¿Qué cambios hiciste en mi tienda en las últimas semanas?" |
| **Entender la remoción de un sinónimo** | Explica por qué se recomendó remover una regla. Las sugerencias se agrupan por impacto y protegen las reglas cuyos productos tuvieron pedidos o clics.                                                             | "¿Qué sinónimos recomiendas remover y por qué?"             |

> ℹ️ Para consultar el registro de cambios de sinónimos y redirecciones, accede a [Audit](https://help.vtex.com/es/docs/tutorials/audit) en el Admin VTEX. Los eventos pueden tardar alrededor de una hora en mostrarse. Las reglas de merchandising y los informes no se registran en Audit.

### Dudas y soporte

| Acción              | Descripción                                                                                           | Ejemplo de instrucción                               |
| :------------------ | :---------------------------------------------------------------------------------------------------- | :--------------------------------------------------- |
| **Hacer preguntas** | Responde preguntas y ayuda a resolver problemas de Intelligent Search con base en tickets de soporte. | "¿Por qué el autocompletado no muestra sugerencias?" |

## Alcance de los agentes

Ten en cuenta las siguientes consideraciones al usar los **Agentes de búsqueda**:

| Tema                                            | Limitación                                                                                                                                                                                                                                            |
| :---------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Datos que no tienen que ver con la búsqueda** | Cuando la causa está en el catálogo, el stock, el surtido, el envío o el pago, el agente la explica y recomienda una acción, pero no realiza el cambio. No modifica los datos del catálogo ni otras áreas del Admin VTEX fuera de Intelligent Search. |
| **Aprobación**                                  | En las iniciativas puedes aprobar tareas en AI Workspace. Para los cambios realizados a través del chat, el agente muestra lo que hará y pide tu confirmación antes de proceder.                                                                      |
| **Cambios a través del chat**                   | Crea, activa y desactiva sinónimos y solo crea redirecciones, sin editar ni eliminar reglas existentes. La remoción de sinónimos solo ocurre en las iniciativas, tras tu aprobación.                                                                  |
| **Importación y exportación**                   | No hay importación en masa de sinónimos y redirecciones por archivo. Solo puedes exportar sinónimos activos en formato .csv a través de un link temporal.                                                                                             |
| **Tipo de consulta**                            | Solo consultas de texto. El agente no procesa imágenes ni voz.                                                                                                                                                                                        |

## Casos de uso

Estos son algunos escenarios en los que los **Agentes de búsqueda** pueden ayudarte:

- **Reducir los términos sin resultados con sinónimos:** cuando los compradores buscan términos distintos a los del catálogo (por ejemplo, "blusa" en lugar de "camiseta"), puedes pedirle al Agente de Optimización de Búsqueda que explique por qué el término no devuelve resultados y que cree un sinónimo para que la búsqueda también muestre los productos equivalentes.
- **Reducir la tasa de búsquedas sin resultados (ZRR) en la tienda:** el Agente de Monitoreo de Búsqueda abre una iniciativa cuando encuentra búsquedas sin resultados y el Agente de Optimización de Búsqueda descubre la causa de cada término y crea tareas con sinónimos o redirecciones para que las revises y apruebes. Después, ya puedes solicitar un informe de impacto.
- **Preparar campañas estacionales:** pídele al agente que redirija búsquedas como "Black Friday" a la página de promociones y que cree reglas de merchandising para promover productos de una categoría durante el periodo de la campaña.
- **Entender por qué un producto no aparece:** pide al agente que explique la posición de un producto en una búsqueda y compara los resultados con y sin búsqueda semántica sin cambiar la tienda.
- **Hacer seguimiento del impacto de los cambios:** pide al agente un informe en PDF de los resultados de las acciones o consulta el historial de lo que se modificó en la tienda.

## Validar los resultados

Después de que el Agente de Optimización de Búsqueda aplique un sinónimo o una redirección, puedes validar el cambio siguiendo los pasos a continuación:

1. En el Admin VTEX accede a **Storefront > Intelligent Search > Sinónimos** o **Redirecciones** y confirma que la configuración es correcta.
2. Haz una búsqueda de prueba en tu tienda con el término afectado y verifica que los resultados se muestren como se espera.
3. Revisa el **informe de impacto** generado por el agente para confirmar la mejora en la tasa de búsquedas sin resultados.

> ℹ️ Si un cambio no produce el resultado esperado, pídele al agente que lo deshaga y cree una configuración alternativa.

## Más información

- [Lista de agentes VTEX](https://help.vtex.com/es/docs/tutorials/lista-agentes)
- [AI Workspace y Agentes - Información general](https://help.vtex.com/es/docs/tutorials/ai-workspace-vision-general)
- [AI Workspace - Chat](https://help.vtex.com/es/docs/tutorials/ai-workspace-chat)
- [AI Workspace y agentes - Glosario](https://help.vtex.com/es/docs/tutorials/ai-workspace-glosario)
- [Intelligent Search](https://help.vtex.com/es/docs/tutorials/intelligent-search-vision-general)
- [Sinónimos](https://help.vtex.com/es/docs/tutorials/sinonimos)
- [Redirecciones](https://help.vtex.com/es/docs/tutorials/redirecciones)
- [Reglas de merchandising](https://help.vtex.com/es/docs/tutorials/reglas-de-merchandising)
- [Audit](https://help.vtex.com/es/docs/tutorials/audit)
