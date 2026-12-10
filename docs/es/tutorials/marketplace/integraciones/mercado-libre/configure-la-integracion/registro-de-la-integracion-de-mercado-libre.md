---
title: 'Registro del conector de Mercado Libre'
id: 4YvYdgICMosaEgISOYogsi
status: PUBLISHED
createdAt: 2018-08-13T12:33:55.818Z
updatedAt: 2026-12-10T12:00:00.000Z
publishedAt: 2023-07-06T20:21:00.334Z
firstPublishedAt: 2018-08-13T14:28:06.574Z
contentType: trackArticle
productTeam: Channels
slugEN: register-mercado-livre-integration
locale: es
trackId: 2YfvI3Jxe0CGIKoWIGQEIq
trackSlugEN: configurar-integracion-con-mercado-libre
order: 6
---

> ℹ️ El **Agente de Activación de Canales** está en open beta para integrar tu tienda a Mercado Libre y empezar a vender más rápido, con un paso a paso guiado y respuestas a todas tus dudas. Consulta el [anuncio](https://help.vtex.com/es/announcements/2026-12-08-channel-activation-agent-for-mercado-libre-en-open-beta).

Este artículo explica cómo registrar o editar el conector de Mercado Libre en el Admin de VTEX, en **Marketplace > Conexiones**. Los conectores **Mercado Libre Classic** y **Mercado Libre Premium** tienen los mismos campos de configuración, pero deben registrarse y gestionarse por separado.

> ℹ️ Cada cuenta de VTEX debe estar vinculada a una sola cuenta de Mercado Libre, incluso cuando se usan los dos conectores (Classic y Premium). No es posible autenticar dos cuentas de Mercado Libre al mismo tiempo.

## Antes de comenzar

Antes de registrar el conector, asegúrate de haber definido:

- Los [tipos de anuncio](/es/docs/tutorials/tipos-de-anuncios-clasico-y-premium) (Classic y/o Premium) que vas a usar. Cada tipo de anuncio requiere su propia política comercial.
- La [política comercial](/es/docs/tutorials/configurar-politica-comercial-para-mercado-libre) que se usará en la integración.
- La [regla de Divergencia de precios](/es/docs/tutorials/configurar-regla-de-divergencia-de-precios-mercado-libre), recomendada antes de la integración para evitar pedidos retenidos por diferencias de precio.

## Acceder a los conectores de Mercado Libre

1. En el Admin de VTEX, ve a **Marketplace > Conexiones > Marketplaces e integraciones**, o escribe *Marketplaces e integraciones* en la barra de búsqueda de la parte superior de la página.
2. En la lista de marketplaces, busca las filas **Mercado Libre Classic** y **Mercado Libre Premium**.

En la columna de acciones de cada fila:

- Haz clic en `Conectar` cuando el conector todavía no esté configurado.
- Haz clic en `Editar` cuando el conector ya esté conectado.

## Activar un conector

Sigue estos pasos para configurar por primera vez el **Mercado Libre Classic** o el **Mercado Libre Premium**:

1. En la fila del conector que quieres configurar, haz clic en `Conectar`.
2. En la página del conector, en la tarjeta **Configuración**, selecciona `Activada` en el campo **Integración**.
3. Completa los demás campos obligatorios (marcados con `*`) y los opcionales que apliquen a tu operación.
4. Haz clic en `Guardar`.
5. Luego, [autoriza la integración](/es/docs/tutorials/autorizar-la-integracion-de-mercado-libre-en-el-panel-de-vtex) con el usuario titular de la cuenta en Mercado Libre.

Después de la autorización, la tarjeta **Configurar** en la parte superior de la página del conector mostrará el estado `Estás autenticado`.

## Editar un conector

1. En el Admin de VTEX, ve a **Marketplace > Conexiones > Marketplaces e integraciones**.
2. En la lista de marketplaces, localiza la fila **Mercado Libre Classic** o **Mercado Libre Premium** y haz clic en `Editar`.
3. En la página del conector, en la tarjeta **Configuración**, haz clic en `Editar`.
4. Ajusta los campos que necesites.
5. Haz clic en `Guardar` para aplicar los cambios, o en `Cancelar` para descartarlos.

## Otras tarjetas de la página del conector

Además de la tarjeta **Configuración**, la página del conector muestra accesos a otras etapas de la integración:

- **Configurar:** indica si la cuenta está autenticada en Mercado Libre. Para autenticarla, sigue el paso a paso de [Autorizar la integración de Mercado Libre en el panel de VTEX](/es/docs/tutorials/autorizar-la-integracion-de-mercado-libre-en-el-panel-de-vtex).
- **Mapeo de categorías:** botón `Realizar mapeo`, descrito en [Mapear categorías y atributos de los productos para Mercado Libre](/es/docs/tutorials/mapear-categorias-y-atributos-de-los-productos-para-mercado-libre-mapper).
- **Migración a Familia de Productos:** botón `Enviar plantilla`, para migrar anuncios existentes al nuevo modelo de anuncios de Mercado Libre. Para ver el paso a paso, consulta el anuncio [Nuevo modelo de anuncios en Mercado Libre](/es/announcements/2025-06-30-nuevo-modelo-de-anuncios-en-mercado-libre).

## Campos de la tarjeta Configuración

Los campos marcados con asterisco (`*`) son obligatorios: mientras alguno de ellos esté vacío, el botón `Guardar` permanece deshabilitado.

| Campo | Qué completar | Si queda vacío o desactivado |
| --- | --- | --- |
| **Integración*** | Selecciona `Activada` para que la integración comience a operar. | No puede quedar vacío. Si seleccionas `Desactivada`, toda la configuración, incluidas la autenticación y la afiliación, se eliminará. |
| **ID del afiliado*** | Código identificador para crear un [afiliado](/es/docs/tutorials/que-es-afiliado) que todavía no esté registrado en tu tienda. Debe contener exactamente tres consonantes (repetidas o no; no se aceptan vocales). Sugerencias: `MLC` (Classic) o `MLP` (Premium). El afiliado se crea automáticamente al guardar. | Campo obligatorio. No es posible guardar la configuración. |
| **ID de la política comercial*** | ID de la [política comercial](/es/docs/tutorials/como-funciona-una-politica-comercial) utilizada en la integración. Solo se envían a Mercado Libre los productos vinculados a esta política comercial. | Campo obligatorio. No es posible guardar la configuración. |
| **Formato del título del anuncio*** | Regla de formación del título publicado en Mercado Libre, combinando **Nombre del producto**, **Marca** y **Nombre del SKU** (límite de 60 caracteres). Para personalizar el título de un producto específico, crea un [campo de producto](/es/docs/tutorials/registrar-especificaciones-o-campos-de-producto) llamado `meli_title`, de tipo `Texto Grande`, con la opción `Mostrar Especificación` desactivada. | Campo obligatorio. No es posible guardar la configuración. |
| **Actualizar descripción del anuncio*** | Selecciona `Sí` para actualizar automáticamente la descripción en Mercado Libre cada vez que se modifique la descripción del producto en VTEX, o `No` para mantener la descripción original. | Campo obligatorio (`Sí` o `No`). Con `No`, los cambios de descripción en VTEX no se replican en el anuncio de Mercado Libre. |
| **Activar BuyBox*** | Selecciona `Sí` para habilitar la BuyBox en la integración o `No` para mantenerla desactivada. Consulta la sección [BuyBox](#buybox). | Campo obligatorio (`Sí` o `No`). Con `No`, la integración no activa la BuyBox para los anuncios. |
| **Estrategia de envío de stock** | Selecciona `Total de los stocks` o `Stock máximo`. Solo es válida cuando la configuración de stock y cotización para cuentas franquicia está activa. Consulta la sección [Estrategias de stock y envío](#estrategias-de-stock-y-envio). | Campo opcional. La configuración se guarda normalmente con el campo vacío, y no se define ninguna estrategia de priorización de stock de cuentas franquicia. |
| **Estrategia de envío para cotización de flete** | Selecciona `Más barato` o `Más rápido`. Solo es válida cuando la configuración de stock y cotización para cuentas franquicia está activa. Consulta la sección [Estrategias de stock y envío](#estrategias-de-stock-y-envio). | Campo opcional. La configuración se guarda normalmente con el campo vacío, y no se define ninguna estrategia de priorización de flete de cuentas franquicia. |
| **ID de la tienda oficial en Mercado Libre** | Identificador numérico que Mercado Libre entrega en el contrato comercial cuando la tienda tiene el estatus de [Tienda Oficial](https://www.mercadolibre.com.ar/tiendas-oficiales). | Campo opcional. Déjalo vacío si tu tienda no es Tienda Oficial. Si lo es y el campo queda vacío, la integración no funcionará correctamente con ese estatus. |
| **Inventario mínimo*** | Cantidad mínima de stock de seguridad. Si el saldo de un SKU es igual o inferior al valor definido, se envía saldo 0 al marketplace y el anuncio se bloquea, para evitar ventas sin stock durante la actualización de Mercado Libre por parte de VTEX. | Campo obligatorio. No es posible guardar la configuración. |
| **Formato de archivo de etiqueta de envío*** | Selecciona `PDF` o `JSON` (compatible con impresoras Zebra) para imprimir las etiquetas de envío. | Campo obligatorio. No es posible guardar la configuración. |
| **Atributos omitidos en la plantilla del producto** | Atributos registrados en VTEX que no quieres enviar a Mercado Libre. | Campo opcional. Si queda vacío, no se omite ningún atributo de la plantilla enviada al marketplace. |
| **Almacén Mercado Full** | ID del stock exclusivo utilizado para el modelo de envío [Mercado Envíos Full](/es/docs/tutorials/configurar-la-logistica-para-mercado-libre#mercado-envios-full). | Campo opcional. Si queda vacío, la integración no vincula un stock exclusivo a Mercado Envíos Full. |
| **Stock multi-orígen activado** | Indica si la funcionalidad de [Asignación de stock en Mercado Libre](/es/docs/tutorials/asignacion-de-almacen-en-mercado-libre) está habilitada (`Sí` o `No`). | Con `No`, la asignación de stock multiorigen permanece desactivada. |

### BuyBox

El campo **Activar BuyBox*** define si la integración habilita la BuyBox para tus anuncios en Mercado Libre. Está disponible tanto en el conector Classic como en el Premium.

Para gestionar las oportunidades y vínculos de anuncios con el catálogo de Mercado Libre, consulta [Match de anuncios de Mercado Libre](/es/docs/tutorials/match-de-anuncios-de-mercado-libre).

### Familia de Productos

En la página del conector, la tarjeta **Migración a Familia de Productos** (botón `Enviar plantilla`) permite migrar anuncios ya existentes al nuevo modelo de anuncios de Mercado Libre, en el que los SKU de un producto se agrupan en una **Familia**.

Si no envías la plantilla, los anuncios existentes seguirán en el modelo anterior. Para ver el paso a paso completo de la migración, lee el anuncio [Nuevo modelo de anuncios en Mercado Libre](/es/announcements/2025-06-30-nuevo-modelo-de-anuncios-en-mercado-libre).

### Estrategias de stock y envío

Los campos **Estrategia de envío de stock** y **Estrategia de envío para cotización de flete** determinan cómo VTEX selecciona el stock para atender un pedido cuando la configuración de stock y cotización para cuentas franquicia está activa. Si esa configuración no está activa, las opciones seleccionadas en estos campos no se aplican.

**Estrategia de envío de stock**

- `Total de los stocks`: considera la suma del stock de la tienda principal con los stocks de las cuentas franquicia para atender el pedido.
- `Stock máximo`: utiliza solo el mayor stock disponible entre las cuentas franquicia para atender el pedido.

**Estrategia de envío para cotización de flete**

- `Más barato`: prioriza el stock con menor costo de flete, aunque el plazo de entrega sea mayor.
- `Más rápido`: prioriza el stock con menor plazo de entrega, aunque el costo de envío sea mayor.

## Próximos pasos

Con el conector guardado, continúa la configuración en los siguientes artículos de la trilla:

- [Autorizar la integración de Mercado Libre en el panel de VTEX](/es/docs/tutorials/autorizar-la-integracion-de-mercado-libre-en-el-panel-de-vtex)
- [Configurar política comercial para Mercado Libre](/es/docs/tutorials/configurar-politica-comercial-para-mercado-libre)
- [Configurar la logística para Mercado Libre](/es/docs/tutorials/configurar-la-logistica-para-mercado-libre)
