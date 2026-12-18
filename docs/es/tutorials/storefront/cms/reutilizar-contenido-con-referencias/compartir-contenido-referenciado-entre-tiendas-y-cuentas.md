---
title: "Compartir contenido referenciado entre tiendas y cuentas"
createdAt: 2026-12-09T12:00:00.000Z
updatedAt: 2026-12-09T15:40:00.000Z
contentType: tutorial
productTeam: CMS
slugEN: sharing-referenced-content-across-stores-and-accounts
locale: es
categoryCover: true
---

Compartir contenido permite que una entrada de una tienda haga referencia a contenido que pertenece a otra tienda. Por ejemplo, una tienda global puede ser propietaria de un aviso legal que las tiendas regionales agregan a sus páginas.

En esta guía, la tienda que compartes es la **tienda de origen**. Cuando el uso compartido está activo, aparece en **Tiendas conectadas** para las tiendas que pueden usar su contenido. El uso compartido es direccional: compartir de la tienda A a la tienda B no hace que el contenido de la tienda B esté disponible para la tienda A.

![sharing-source-and-connected-stores](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/es/tutorials/storefront/cms/reutilizar-contenido-con-referencias/sharing-source-and-connected-stores.png)

Esta guía explica cómo los Content Administrators configuran y detienen el uso compartido. Para saber cómo los editores agregan una referencia después de que el uso compartido está activo, consulta [Reutilizar contenido con referencias](/es/docs/tutorials/reutilizar-contenido-con-referencias).

## Antes de empezar

Se aplican los siguientes permisos:

- **Content Administrator:** puede compartir una tienda, conectar o rechazar una solicitud de uso compartido, cancelar una solicitud pendiente y dejar de compartir.
- **Cualquier rol con acceso al editor de contenido:** puede agregar, cambiar o eliminar referencias y buscar entradas disponibles después de que el uso compartido esté activo.

Para más información, consulta [CMS roles y permisos](/es/docs/tutorials/cms-roles-y-permisos).

Asegúrate también de que:

- Un desarrollador haya configurado campos de referencia y tipos de contenido compatibles en la tienda que utilizará el contenido compartido. Para ver las instrucciones del esquema, incluidos los tipos de contenido aceptados, consulta [Reusing content with references](https://developers.vtex.com/docs/guides/cms-content-referencing) en el Developer Portal.
- El contenido que se va a compartir esté publicado en `main` en la tienda de origen.
- La tienda que usa el contenido defina el tipo de contenido referenciado con el mismo ID que la tienda de origen.
- El contenido compartido esté disponible en las configuraciones regionales necesarias o en la cadena de resguardo.

La tienda de origen y las tiendas receptoras deben tener estructuras de tipos de contenido compatibles. El CMS verifica que los IDs coincidan, pero no compara la estructura completa de los campos. Una estructura incompatible puede provocar que falte contenido en el storefront.

## Compartir contenido dentro de la misma cuenta

Para compartir contenido con otras tiendas de la misma cuenta:

1. En el Admin VTEX, accede a **Storefront > Contenido > Tiendas**.
2. Abre la tienda de origen.
3. Abre **Compartir contenido**.
4. Haz clic en `Compartir tienda`.
5. Selecciona **En esta cuenta**.
6. Haz clic en `Compartir`.

![content-sharing-within-account](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/en/tutorials/storefront/cms/reusing-content-with-references/content-sharing-within-account.gif)

La conexión se activa de inmediato. Comparte el contenido de la tienda de origen con todas las tiendas de la cuenta, incluidas las que se creen después de activar el uso compartido.

El modal lo describe como **Comparte el contenido de esta tienda con tus tiendas existentes**, pero la conexión también se aplica a las tiendas creadas posteriormente.

## Compartir contenido con otra cuenta

Compartir entre cuentas requiere una acción de un Content Administrator en cada cuenta: la cuenta de origen envía una solicitud de uso compartido y la cuenta receptora conecta la tienda compartida.

### Paso 1: Enviar la solicitud de uso compartido

En la cuenta de origen:

1. Accede a **Storefront > Contenido > Tiendas**.
2. Abre la tienda de origen y luego **Compartir contenido**.
3. Haz clic en `Compartir tienda`.
4. Selecciona **Cuenta externa**.
5. En el campo **Cuenta**, escribe el nombre de la cuenta.
6. Haz clic en `Compartir`.

El Admin muestra **Notificación enviada a {account}** y la solicitud permanece con el estado **Pendiente**. Nada se resuelve desde la tienda de origen hasta que un Content Administrator de la cuenta receptora la conecte.

> ⚠️ Verifica que el nombre de la cuenta esté escrito correctamente antes de compartir, para asegurarte de compartir con la cuenta correcta. Si cometes un error, siempre puedes revocar el uso compartido más adelante.

Para retirar una solicitud pendiente, abre su menú de acciones y selecciona **Cancelar**.

### Paso 2: Conectar o rechazar la tienda compartida

En la cuenta receptora:

1. Accede a **Storefront > Contenido > Tiendas**.
2. Abre la solicitud de uso compartido pendiente y selecciona **Conectar**.
3. En el modal **Conectar tienda externa**, revisa la cuenta de origen, las tiendas, los tipos de contenido y las configuraciones regionales.
4. Confirma la conexión.

![content-sharing-across-accounts](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/en/tutorials/storefront/cms/reusing-content-with-references/content-sharing-across-accounts.gif)

> ℹ️ El modal puede mostrar la advertencia **Faltan {count} configuraciones regionales en las tiendas proveedoras**. No bloquea la conexión, ya que la cadena de resguardo de la tienda receptora puede cubrir las configuraciones regionales faltantes. Consulta [Idiomas y resguardo](#idiomas-y-resguardo).

Para rechazar la solicitud, selecciona **Rechazar**. La solicitud mostrará entonces el estado **Invitación rechazada**.

Después de la conexión, la tienda de origen aparece en **Tiendas conectadas** y sus entradas quedan disponibles como contenido de solo lectura. En el caso de entradas de otra cuenta, **Editar entrada** está deshabilitado en la vista previa de la referencia.

> ⚠️ Al conectar, la cuenta receptora acepta que las actualizaciones publicadas por la cuenta de origen estén disponibles en sus storefronts sin un paso adicional de revisión o aprobación.

## Usar contenido compartido

Después de que el uso compartido esté activo, puedes:

- Abrir una entrada en una rama.
- Seleccionar su campo de referencia o su sección de referencia.
- Buscar una entrada de **Tiendas conectadas**.
- Seleccionar la entrada y confirmar.
- Revisar y publicar el cambio mediante el flujo de trabajo habitual de ramas.

El selector solo incluye las entradas permitidas por la conexión de uso compartido y los tipos de contenido aceptados por el campo de referencia.

Si el selector no te permite seleccionar una entrada, verifica si:

- La entrada está disponible en la vista Todo el contenido.
- La entrada pertenece a otra tienda que no se ha compartido con la tienda actual.
- La entrada fue eliminada en la rama actual.
- El campo de referencia solo acepta otros tipos de contenido.
- La referencia crearía una cadena circular.
- La referencia superaría la profundidad máxima de anidamiento de cinco entradas.

El CMS verifica las referencias circulares y la profundidad de anidamiento tanto en el selector como al guardar.

Si faltan entradas de una tienda compartida, verifica que el uso compartido esté activo y que no esté **Pendiente**, rechazado, cancelado o detenido. Confirma también que la entrada de origen esté publicada en `main` y que su tipo de contenido sea aceptado por el campo de referencia.

## Reglas de versiones y ramas para contenido referenciado

El CMS sigue estas reglas para decidir qué versión de una entrada referenciada aparece en los storefronts y en las vistas previas:

- Los storefronts siempre muestran la última versión de la entrada referenciada publicada en `main`.
- Dentro de la misma cuenta, la vista previa del editor puede mostrar los cambios de la entrada referenciada realizados en la misma rama.

## Idiomas y resguardo

En el contenido referenciado, cada entrada sigue sus reglas de resguardo de configuración regional según la configuración de la tienda a la que pertenece, independientemente de la cuenta de origen del contenido.

### Caso de uso

Supongamos que tienes una página con contenido referenciado de tres tiendas, todas con reglas de resguardo de configuración regional diferentes. El contenido se muestra según las reglas de la tienda que lo creó, para conservar la intención original del contenido.

- Tienda A:
  - Inglés (predeterminado)
  - Español (usa inglés como resguardo)
  - Portugués (usa inglés como resguardo)
- Tienda B:
  - Español (predeterminado)
  - Inglés (usa español como resguardo)
  - Francés (usa español como resguardo)
- Tienda C:
  - Portugués (predeterminado)
  - Inglés (usa portugués como resguardo)
  - Español (usa portugués como resguardo)

La tienda A ofrece páginas a los compradores, mientras que las tiendas B y C comparten contenido (origen) con la tienda A (receptora).

Escenarios:

- Un comprador que navega en inglés:
  - El contenido referenciado de la tienda B podría usar español como resguardo si no hay contenido disponible en inglés.
  - El contenido referenciado de la tienda C podría usar portugués como resguardo si no hay contenido disponible en inglés.
- Un comprador que navega en español:
  - El contenido referenciado de la tienda B no presenta riesgo.
  - El contenido referenciado de la tienda C podría usar portugués como resguardo si no hay contenido disponible en español.
- Un comprador que navega en portugués:
  - El contenido referenciado de la tienda B no se muestra, ya que el portugués no está disponible.
  - El contenido referenciado de la tienda C no presenta riesgo.
- Los compradores no pueden navegar en francés, ya que no está disponible en la tienda A, aunque haya contenido disponible en la tienda B.

Como se describe en [Conectar o rechazar la tienda compartida](#paso-2-conectar-o-rechazar-la-tienda-compartida), una advertencia de configuración regional no bloquea la conexión, ya que la cadena de resguardo de la tienda receptora puede cubrir las configuraciones regionales faltantes.

Antes de conectar, compara las configuraciones regionales solicitadas y la cadena de resguardo de la tienda receptora con el contenido disponible en las tiendas de origen. Agrega las traducciones faltantes o ajusta la configuración de resguardo cuando sea necesario.

Para más información, consulta [Configurar configuraciones regionales](/es/docs/tutorials/configurar-configuraciones-regionales) y [Estrategias de configuración regional de resguardo](/es/docs/tutorials/estrategias-de-configuracion-regional-de-resguardo).

## Dejar de compartir

Para una conexión activa, abre el menú de acciones en **Compartir contenido** y selecciona **Dejar de compartir**. Cualquiera de las dos cuentas puede detener el uso compartido entre cuentas.

Cuando se deja de compartir:

- Los cambios se propagan con un retraso debido a la caché.
- Las referencias afectadas se omiten en las respuestas, pero el resto de cada página continúa cargándose.
- Los punteros de referencia permanecen guardados en las entradas receptoras, pero no se muestran.
- Si el uso compartido se vuelve a activar, las mismas referencias se resuelven sin necesidad de editar las entradas.
