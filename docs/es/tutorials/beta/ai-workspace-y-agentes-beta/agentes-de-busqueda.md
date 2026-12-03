---
title: 'Agentes de Búsqueda'
createdAt: 2026-12-02T12:00:00.000Z
updatedAt: 2026-12-02T12:00:00.000Z
contentType: tutorial
productTeam: Intelligent Search
slugEN: search-agents
locale: es
---

> ℹ️ Los **Agentes de Búsqueda** se encuentran actualmente en fase beta cerrada, lo que significa que estamos trabajando para mejorarlos. Actualmente, la disponibilidad es solo para cuentas seleccionadas que utilizan [AI Workspace](https://help.vtex.com/es/docs/tutorials/ai-workspace-vision-general). Si tienes dudas, ponte en contacto con el [Soporte Comercial](https://help.vtex.com/es/docs/tracks/soporte-comercial).

Los **Agentes de Búsqueda** son agentes de inteligencia artificial que te ayudan a mejorar la búsqueda de tu tienda con [Intelligent Search](https://help.vtex.com/es/docs/tutorials/intelligent-search-vision-general). Analizan cómo buscan tus clientes, diagnostican problemas y recomiendan cómo solucionarlos. Tú decides qué recomendaciones aplicar.

Los agentes trabajan de dos formas:

- **Iniciativas:** los agentes encuentran problemas en la búsqueda por su cuenta y organizan lo que debe hacerse.
- **Conversación:** le preguntas al agente sobre la búsqueda de tu tienda y le pides análisis o ajustes.

Para comenzar, accede a AI Workspace, el entorno de VTEX donde trabajas con agentes de IA. Para ver las iniciativas, accede a la pestaña **Iniciativas**. Para conversar, accede a la pestaña **Mi asistente** y, en el chat, selecciona el **Agente de Optimización de Búsqueda**. La página del agente está compuesta por una ventana de conversación y sugerencias de preguntas para iniciar un análisis.

## Prerrequisitos

Para utilizar los agentes, debes cumplir los siguientes requisitos:

- Debes tener acceso a [AI Workspace](https://help.vtex.com/es/docs/tutorials/ai-workspace-vision-general).
- Tu tienda debe tener [Intelligent Search](https://help.vtex.com/es/docs/tutorials/intelligent-search-vision-general) activo.
- [Activity Flow](https://developers.vtex.com/docs/guides/activity-flow) debe estar instalado en tu tienda y recopilando eventos de búsqueda. Las tiendas con FastStore, Store Framework o Legacy CMS Portal no requieren configuración. Para tiendas headless y apps móviles, consulta la instalación ([headless](https://developers.vtex.com/docs/guides/installing-activity-flow-in-headless-stores), [móvil](https://developers.vtex.com/docs/guides/installing-activity-flow-in-mobile-apps)) y el seguimiento de eventos de búsqueda ([headless](https://developers.vtex.com/docs/guides/tracking-search-analytics-events-in-headless-web-stores), [móvil](https://developers.vtex.com/docs/guides/tracking-search-analytics-events-in-mobile-apps)).

## Conceptos

El trabajo en AI Workspace se organiza en torno a tres conceptos:

- **Iniciativa:** un problema encontrado en la búsqueda de tu tienda.
- **Tarea:** lo que debe hacerse para resolver el problema. Una iniciativa puede tener varias tareas.
- **Responsable:** quién ejecuta cada tarea. Algunas tareas son resueltas por el propio agente y otras dependen de alguien de tu equipo. Nada cambia en tu tienda sin tu aprobación.

> ℹ️ Obtén más información en [AI Workspace y Agentes - Glosario](https://help.vtex.com/es/docs/tutorials/ai-workspace-glosario).

## Iniciativas

Las iniciativas pasan por dos agentes: el primero encuentra el problema y el segundo descubre la causa y recomienda qué hacer.

### Agente de Monitoreo de Búsqueda

El **Agente de Monitoreo de Búsqueda** analiza semanalmente los datos de búsqueda de tu tienda y abre una iniciativa cuando encuentra un problema. En ese momento, muestra qué está sucediendo y qué términos de búsqueda se ven afectados, pero todavía no explica el motivo.

![Pantalla de una iniciativa en AI Workspace, con diagnóstico, principales hallazgos, tareas y actividad](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/es/tutorials/beta/ai-workspace-y-agentes-beta/agentes-de-busqueda_1.png)

Las iniciativas que puede abrir son:

| Iniciativa | Descripción | Frecuencia |
| :---- | :---- | :---- |
| Términos sin resultados | Búsquedas que no devuelven ningún producto y que componen la Tasa de Resultados Cero (ZRR). La iniciativa se abre cuando la ZRR de la tienda supera el 8% en los últimos 28 días. Al revisar las tareas de términos sin resultados, considera que algunos términos pueden reflejar productos que la tienda no comercializa intencionalmente. | Semanal |
| Las búsquedas populares no están recibiendo clics | Términos con alto volumen de búsqueda y baja tasa de clics (CTR). | Semanal |
| Los compradores se interesan por productos, pero no completan el pedido | Términos con buena tasa de clics (CTR), pero baja conversión. | Semanal |
| Las reglas de sinónimos están perjudicando los resultados de búsqueda | Sinónimos que están perjudicando los resultados o que no tienen ningún resultado práctico. | Mensual |

> ℹ️ Antes de incluir un término en una iniciativa, el agente verifica si tiene un volumen de búsqueda relevante. Los casos puntuales no aparecen en la iniciativa.

Los agentes solicitan tu confirmación antes de aplicar cualquier acción. Incluso después de que se ejecuta la tarea, puedes abrir una conversación sobre la iniciativa.

### Agente de Optimización de Búsqueda

El **Agente de Optimización de Búsqueda** analiza cada término de la iniciativa para descubrir por qué ocurre el problema, ya que el mismo problema puede tener causas diferentes. Por ejemplo, una búsqueda popular puede no estar recibiendo clics porque:

- Una regla de merchandising oculta el producto más relevante.
- Los productos que aparecen están inactivos en el catálogo.
- Los productos están sin stock.

Para cada causa, el agente crea una tarea con la acción recomendada y el responsable. Después de tu aprobación, el agente crea o elimina sinónimos, desactiva reglas de merchandising y crea redirecciones.

Si se recomienda modificar otras configuraciones, el agente explica la causa y recomienda qué hacer. Tu equipo es responsable de realizar los ajustes de catálogo, stock, surtido, envío y pago.

> ℹ️ Si descartas una tarea, el agente no volverá a sugerir la misma acción.

![Pantalla de una tarea en AI Workspace, asignada al Agente de Optimización de Búsqueda, con la lista de términos sin resultados](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/es/tutorials/beta/ai-workspace-y-agentes-beta/agentes-de-busqueda_2.png)

## Conversar con el Agente de Optimización de Búsqueda

Además de las iniciativas, puedes conversar con el **Agente de Optimización de Búsqueda** en AI Workspace para resolver dudas sobre la búsqueda de tu tienda, solicitar un análisis o realizar ajustes. También puedes abrir la conversación desde una tarea para comprender mejor una recomendación.

![Apertura de la conversación con el Agente de Optimización de Búsqueda en el chat de AI Workspace](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/es/tutorials/beta/ai-workspace-y-agentes-beta/agentes-de-busqueda_3.gif)

El agente recibe mensajes en lenguaje natural y responde en el idioma del mensaje. Las siguientes acciones están organizadas por tema.

> ⚠️ Los ejemplos de instrucciones presentados a continuación son solo con fines ilustrativos y no son la única forma de interactuar con el agente.

### Diagnóstico de búsquedas

| Acción | Descripción | Ejemplo de instrucción |
| :---- | :---- | :---- |
| **Explorar una búsqueda** | Ejecuta una consulta como la ve el comprador: total de resultados, redirección, [reglas de merchandising](https://help.vtex.com/es/docs/tutorials/reglas-de-merchandising) activas y señales de ranking, incluso por código postal en tiendas regionalizadas. | "Muestra cómo queda la búsqueda de 'zapatos formales' para el código postal 01310-100." |
| **Explicar la posición de un producto** | Muestra por qué un producto está en determinada posición o no aparece en una búsqueda, considerando coincidencia de palabras, búsqueda semántica, reglas de merchandising, stock y visibilidad en el catálogo. | "¿Por qué el producto 'Tenis Runner Pro' no aparece en la búsqueda de 'tenis para correr'?" |
| **Mostrar los filtros de una búsqueda** | Muestra los filtros que recibe el comprador, con el recuento de productos por valor, y explica por qué un filtro está oculto o ausente. | "¿Qué filtros aparecen para la búsqueda 'chaqueta'?" |
| **Comparar configuraciones** | Compara los primeros resultados con y sin búsqueda semántica, redirecciones, reglas de merchandising, señales de ranking o coincidencia por palabras clave, sin modificar la tienda. | "Compara los resultados de 'vestido' con y sin búsqueda semántica." |
| **Diagnosticar términos sin resultados** | Analiza individualmente los términos sin resultados, explica por qué no devuelven productos y propone sinónimos o redirecciones para tu confirmación. El análisis masivo de términos sin resultados se realiza en las iniciativas. | "¿Por qué la búsqueda de 'abrigo' no devuelve resultados?" |

### Configuración de la búsqueda

| Acción | Descripción | Ejemplo de instrucción |
| :---- | :---- | :---- |
| **Consultar la configuración de la tienda** | Resume cómo está configurada la búsqueda (coincidencia de consultas, señales de ranking, búsqueda semántica, filtros, ordenamiento, autocompletado y regionalización) y cuántos sinónimos, redirecciones y reglas de merchandising existen. | "¿Cómo está configurada la búsqueda de mi tienda?" |
| **Ver qué afecta una búsqueda** | Enumera las reglas de merchandising, las redirecciones y los sinónimos que afectan una consulta o categoría, separando lo que está aplicado de lo que está inactivo e indicando el motivo. | "¿Qué está afectando la búsqueda de 'tenis'?" |
| **Enumerar reglas de merchandising** | Muestra todas las reglas de la tienda o filtra por status: aplicadas ahora, activas con periodo vencido, programadas o desactivadas. | "¿Qué reglas de merchandising están activas ahora?" |

### Sinónimos

| Acción | Descripción | Ejemplo de instrucción |
| :---- | :---- | :---- |
| **Crear sinónimos** | Crea sinónimos unidireccionales (la búsqueda de A también devuelve B, pero no al contrario) o bidireccionales (todos los términos coinciden entre sí). El agente también sugiere sinónimos para los términos sin resultados. | "Crea un sinónimo para que 'tenis' también devuelva resultados para 'calzado deportivo'." "Agrega un sinónimo bidireccional entre 'notebook' y 'laptop'." |
| **Administrar sinónimos** | Ubica las reglas registradas y las activa o desactiva individualmente, en masa o todas las inactivas a la vez. A través del chat, las reglas nunca se eliminan. | "Desactiva el sinónimo entre 'blazer' y 'saco'." |
| **Exportar sinónimos** | Genera un archivo .csv con las reglas activas de la tienda y un enlace temporal de descarga. | "Exporta los sinónimos activos de la tienda en CSV." |

> ℹ️ Obtén más información en [Sinónimos](https://help.vtex.com/es/docs/tutorials/sinonimos).

### Redirecciones y reglas de merchandising

| Acción | Descripción | Ejemplo de instrucción |
| :---- | :---- | :---- |
| **Crear redirecciones** | Envía al comprador a una URL de destino cuando la búsqueda coincide con los términos configurados. El agente también sugiere [redirecciones](https://help.vtex.com/es/docs/tutorials/redirecciones) para términos que se beneficiarían de una página específica. | "Redirige las búsquedas de 'Black Friday' a nuestra página de promociones." |
| **Crear reglas de merchandising** | Promueve, degrada, inserta o elimina productos en los resultados de una búsqueda, de una categoría o de todas las búsquedas, con un periodo opcional. Antes de guardar, muestra una vista previa de los primeros resultados y solicita tu confirmación. | "Promueve los productos de la categoría 'Verano' en las búsquedas de 'bikini' durante el mes de diciembre." |
| **Desactivar reglas de merchandising** | Desactiva reglas existentes encontradas por nombre. | "Desactiva la regla de merchandising 'Promoción de verano'." |

> ℹ️ Obtén más información en [Redirecciones](https://help.vtex.com/es/docs/tutorials/redirecciones) y [Reglas de merchandising](https://help.vtex.com/es/docs/tutorials/reglas-de-merchandising).

### Informes de impacto

| Acción | Descripción | Ejemplo de instrucción |
| :---- | :---- | :---- |
| **Generar informes** | Genera un informe en PDF del impacto de las acciones del agente durante un periodo, comparando cada término afectado antes y después, durante el mismo número de días. El enlace de descarga es temporal. | "Genera un informe en PDF del impacto de tus acciones durante el último mes." |
| **Enumerar informes** | Enumera los informes ya generados, con la fecha y un enlace de descarga actualizado. | "¿Qué informes de impacto ya se generaron?" |
| **Analizar un informe** | Explica el resultado general (CTR, búsquedas sin resultados, pedidos e ingresos), las mayores ganancias y caídas por término, y los próximos pasos. Las reglas de merchandising también se incluyen en la medición. | "Muestra el impacto de los sinónimos que creamos la semana pasada." |

> ℹ️ Un término solo se marca como mejor o peor con al menos 30 búsquedas y una variación de CTR de 5 p.p. o más, y el informe se vuelve definitivo después de 31 días.

### Historial de acciones

| Acción | Descripción | Ejemplo de instrucción |
| :---- | :---- | :---- |
| **Consultar acciones realizadas** | Muestra el historial de cambios del agente (sinónimos, redirecciones y reglas de merchandising), con la fecha, quién lo ejecutó y los términos involucrados, incluso después de que finalice la tarea. | "¿Qué cambiaste en mi tienda en las últimas semanas?" |
| **Entender la eliminación de un sinónimo** | Explica por qué se recomendó eliminar una regla. Las sugerencias se agrupan por impacto y protegen las reglas cuyos productos tuvieron pedidos o clics. | "¿Qué sinónimos recomiendas eliminar y por qué?" |

> ℹ️ Para consultar el registro de cambios en sinónimos y redirecciones, accede a [Audit](https://help.vtex.com/es/docs/tutorials/audit) en el Admin VTEX. Los eventos pueden tardar alrededor de una hora en aparecer. Las reglas de merchandising y los informes no se registran en Audit.

### Preguntas y soporte

| Acción | Descripción | Ejemplo de instrucción |
| :---- | :---- | :---- |
| **Resolver dudas** | Responde preguntas y ayuda a resolver problemas de Intelligent Search con base en tickets de soporte. | "¿Por qué el autocompletado no muestra sugerencias?" |

## Alcance de los agentes

Ten en cuenta los siguientes puntos al utilizar los **Agentes de Búsqueda**:

| Tema | Limitación |
| :---- | :---- |
| **Datos fuera de la búsqueda** | Cuando la causa está en el catálogo, el stock, el surtido, el envío o el pago, el agente explica y recomienda qué hacer, pero no ejecuta el cambio. No modifica datos de catálogo ni otras áreas del Admin VTEX fuera de Intelligent Search. |
| **Aprobación** | En las iniciativas, apruebas las tareas en AI Workspace. En los cambios realizados por chat, el agente muestra lo que va a hacer y solicita tu confirmación antes de ejecutarlo. |
| **Cambios por chat** | Crea, activa y desactiva sinónimos, y solo crea redirecciones, sin editar ni eliminar reglas existentes. La eliminación de sinónimos solo ocurre en las iniciativas, después de tu aprobación. |
| **Importación y exportación** | No existe importación masiva de sinónimos y redirecciones mediante archivo. Solo es posible exportar sinónimos activos, en .csv, mediante un enlace temporal. |
| **Tipo de consulta** | Solo consultas de texto. El agente no procesa imágenes ni voz. |

## Casos de uso

A continuación, algunos escenarios en los que los **Agentes de Búsqueda** pueden ayudar:

- **Reducir términos sin resultados con sinónimos:** cuando los compradores buscan términos diferentes de los del catálogo (por ejemplo, "abrigo" en lugar de "chaqueta"), puedes pedirle al Agente de Optimización de Búsqueda que explique por qué el término no devuelve resultados y que cree un sinónimo para que la búsqueda también muestre los productos equivalentes.
- **Reducir la ZRR de la tienda:** el Agente de Monitoreo de Búsqueda abre una iniciativa cuando encuentra búsquedas sin resultados, y el Agente de Optimización de Búsqueda descubre la causa de cada término y crea tareas con sinónimos o redirecciones para que las revises y apruebes. Después, puedes solicitar un informe de impacto.
- **Preparar campañas de temporada:** pídele al agente que redirija búsquedas como "Black Friday" a la página de promociones y que cree reglas de merchandising para promover productos de una categoría durante el periodo de la campaña.
- **Entender por qué no aparece un producto:** pídele al agente que explique la posición de un producto en una búsqueda y que compare los resultados con y sin búsqueda semántica, sin modificar la tienda.
- **Dar seguimiento al impacto de los cambios:** pídele al agente un informe en PDF de los resultados de sus acciones o consulta el historial de lo que se cambió en la tienda.

## Validar los resultados

Después de que el Agente de Optimización de Búsqueda aplique un sinónimo o redirección, puedes validar el cambio siguiendo estos pasos:

1. En el Admin VTEX, accede a **Storefront > Intelligent Search > Sinónimos** o **Redirecciones** y confirma que la configuración sea correcta.
2. Realiza una búsqueda de prueba en tu tienda con el término afectado y verifica si los resultados se devuelven según lo esperado.
3. Consulta el **informe de impacto** generado por el agente para confirmar la mejora en la ZRR.

> ℹ️ Si un cambio no produce el resultado esperado, pídele al agente que lo revierta y crea una configuración alternativa.

## Saber más

- [Lista de Agentes de VTEX](https://help.vtex.com/es/docs/tutorials/lista-agentes)
- [AI Workspace y Agentes - Visión general](https://help.vtex.com/es/docs/tutorials/ai-workspace-vision-general)
- [AI Workspace - Chat](https://help.vtex.com/es/docs/tutorials/ai-workspace-chat)
- [AI Workspace y Agentes - Glosario](https://help.vtex.com/es/docs/tutorials/ai-workspace-glosario)
- [Intelligent Search](https://help.vtex.com/es/docs/tutorials/intelligent-search-vision-general)
- [Sinónimos](https://help.vtex.com/es/docs/tutorials/sinonimos)
- [Redirecciones](https://help.vtex.com/es/docs/tutorials/redirecciones)
- [Reglas de merchandising](https://help.vtex.com/es/docs/tutorials/reglas-de-merchandising)
- [Audit](https://help.vtex.com/es/docs/tutorials/audit)
