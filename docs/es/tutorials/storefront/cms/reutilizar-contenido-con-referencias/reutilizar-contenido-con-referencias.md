---
title: "Reutilizar contenido con referencias"
createdAt: 2026-12-09T12:00:00.000Z
updatedAt: 2026-12-09T15:15:00.000Z
contentType: tutorial
productTeam: CMS
slugEN: reusing-content-with-references
locale: es
categoryCover: true
---

Una referencia conecta un campo de una entrada con contenido gestionado en otra entrada. Por ejemplo, varias páginas pueden hacer referencia a un único aviso legal en lugar de almacenar copias separadas del mismo texto.

La entrada referenciada permanece independiente de las páginas que la utilizan. Cuando la actualizas y publicas el cambio en `main`, todas las referencias muestran el contenido aprobado más reciente. No es necesario editar ni volver a publicar cada página.

## Caso de uso: Reutilizar un aviso legal

Supongamos que varias páginas de producto deben mostrar el mismo aviso legal:

1. Un operador de contenido crea el aviso legal y lo publica en `main`.
2. En una rama, el operador abre cada página de producto y selecciona el aviso en su campo de referencia.
3. Un Content Editor revisa la rama y hace merge.

Más adelante, cuando el texto legal cambia, el operador edita únicamente la entrada del aviso. Después de que esa actualización se integre en `main`, todas las páginas de producto muestran automáticamente el nuevo texto.

![reference-overview](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/es/tutorials/storefront/cms/reutilizar-contenido-con-referencias/reference-overview-same-store.png)

Esta guía explica cómo agregar y gestionar referencias dentro de la misma tienda. Para reutilizar entradas de otra tienda o cuenta, consulta [Compartir contenido referenciado entre tiendas y cuentas](/es/docs/tutorials/compartir-contenido-referenciado-entre-tiendas-y-cuentas).

## Antes de empezar

Asegúrate de que:

- Un desarrollador haya configurado un campo de referencia para el tipo de contenido correspondiente. Para ver las instrucciones del esquema, incluidos los tipos de contenido aceptados, consulta [Reusing content with references](https://developers.vtex.com/docs/guides/cms-content-referencing) en el Developer Portal.
- La entrada que deseas referenciar exista y esté publicada en `main`.
- Tengas un [rol del CMS](/es/docs/tutorials/cms-roles-y-permisos) con acceso al editor de contenido. Cualquiera de estos roles puede agregar, cambiar o eliminar referencias y buscar entradas. Para publicar, se requiere el rol o los permisos de Content Editor o Content Administrator.

## Agregar una referencia

Para agregar una referencia:

1. En el Admin VTEX, accede a **Storefront > Contenido > Todo el contenido**.
2. Abre una entrada existente o crea una nueva donde quieras reutilizar contenido.
3. Agrega la referencia de una de las siguientes maneras:

   - Para un campo, selecciona el campo de referencia configurado por tu equipo de desarrollo.
   - Para una lista de secciones, abre el selector de secciones y elige la opción de referencia.

4. Busca la entrada que deseas referenciar. El selector solo muestra las entradas cuyo tipo de contenido es aceptado por el campo.
5. Selecciona la entrada y confirma.
6. Revisa la página y guárdala en una rama. Para más información, consulta [Versiones y ramas](/es/docs/tutorials/gestionando-versiones-y-branches).
7. Cuando el cambio esté listo, haz merge de la rama en `main`.

El contenido referenciado aparece en la posición configurada de la página.

Si el selector no te permite encontrar o seleccionar una entrada, verifica si:

- La entrada está disponible en la vista Todo el contenido.
- La entrada fue eliminada en la rama actual.
- El campo de referencia solo acepta otros tipos de contenido.
- La referencia crearía una cadena circular.
- La referencia superaría la profundidad máxima de anidamiento de cinco entradas.

El CMS verifica las referencias circulares y la profundidad de anidamiento tanto al seleccionar una entrada como al guardar.

## Previsualizar y editar contenido referenciado

El CMS muestra el contenido referenciado dentro de la entrada que estás editando. Esta vista previa es de solo lectura.

Para cambiar el contenido, abre directamente la entrada referenciada, edítala en una rama y haz merge del cambio en `main`. Todas las páginas que hacen referencia a la entrada muestran entonces la actualización sin necesidad de volver a publicarse.

> ⚠️ Antes de publicar una actualización en una entrada muy reutilizada, verifica dónde se hace referencia a ella. El cambio puede afectar a varias páginas al mismo tiempo.

## Comportamiento de las ramas dentro de la misma tienda

Cuando previsualizas una entrada en una rama, el CMS determina qué versión de la entrada referenciada mostrar:

![reference-branch-preview-behavior](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/es/tutorials/storefront/cms/reutilizar-contenido-con-referencias/reference-branch-preview-behavior.png)

- Si la entrada referenciada se modificó en la rama actual, la vista previa muestra la versión de la rama.
- Si no se modificó en la rama actual, la vista previa muestra su versión de `main`.
- Si se eliminó en la rama actual, la vista previa no muestra contenido referenciado.

El storefront en producción siempre muestra la última versión publicada en `main`.

## Idiomas y resguardo

La entrada referenciada se solicita en la misma configuración regional que la página. Cada entrada aplica sus propias reglas de resguardo de configuración regional. La página conserva su configuración de resguardo, mientras que la entrada referenciada usa sus propios valores localizados.

Antes de reutilizar una entrada, asegúrate de que admita las configuraciones regionales utilizadas por las páginas que la referencian. Para más información, consulta [Estrategias de configuración regional de resguardo](/es/docs/tutorials/estrategias-de-configuracion-regional-de-resguardo).

## Verificar dónde se usa el contenido

Cuando abres una entrada referenciada por otras entradas, el panel **Referenciado por** muestra dónde se utiliza. Revisa esta lista antes de modificar o eliminar contenido compartido.

![referenced-by-entry](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/en/tutorials/storefront/cms/reusing-content-with-references/referenced-by-entry.gif)

En el caso de las referencias de otras cuentas, la cuenta de origen solo ve el número de entradas externas que utilizan el contenido. No se muestran los nombres ni los IDs de las entradas de la cuenta receptora.

Cuando eliminas una entrada referenciada, el CMS advierte cuántas entradas hacen referencia a ella y explica que mostrarán un campo vacío. La eliminación sigue siendo posible. Los storefronts muestran el campo afectado en blanco, mientras que el resto de cada página continúa cargándose.

## Eliminar contenido referenciado

El CMS te advierte cuando intentas eliminar una entrada que todavía está referenciada. La advertencia muestra cuántas entradas hacen referencia a ella e identifica las entradas afectadas, pero no impide la eliminación.

Si continúas:

- El área referenciada no muestra contenido.
- El resto de cada página continúa cargándose.
- La referencia permanece guardada en la entrada que la utiliza.

Para restaurar el contenido, restaura la entrada eliminada o reemplaza la referencia por otra entrada.

Si un campo referenciado está vacío sin que se haya producido una eliminación reciente, verifica que la entrada referenciada esté publicada en `main` y disponible en la configuración regional solicitada.
