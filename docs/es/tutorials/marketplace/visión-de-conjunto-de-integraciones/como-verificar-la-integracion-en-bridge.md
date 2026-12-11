---
title: 'Centro de sincronización'
id: tutorials_422
status: PUBLISHED
createdAt: 2017-04-27T22:05:50.596Z
updatedAt: 2026-12-09T12:00:00.000Z
publishedAt: 2025-06-10T18:20:24.338Z
firstPublishedAt: 2017-04-27T23:03:24.679Z
contentType: tutorial
productTeam: Channels
author: 2p7evLfTcDrhc5qtrzbLWD
slugEN: checking-integrations-in-bridge
legacySlug: como-verificar-la-integracion-en-bridge
locale: es
subcategoryId: 6riYYNZCpO8wyksi8Ksgyq
---

El **Centro de sincronización** reúne los registros de las integraciones entre tu tienda VTEX y los marketplaces. Allí puedes seguir lo que se envió o recibió en cada canal, identificar lo que falló y reprocesar los registros con problemas.
Para acceder a la página, en el Admin VTEX, haz clic en **Marketplace > Conexiones > Centro de sincronización**, o escribe **Centro de sincronización** en la barra de búsqueda en la parte superior de la página.

En este artículo puedes consultar los siguientes temas:

- [**Estructura de la página**](#estructura-de-la-pagina)
- [**Pestañas**](#pestanas)
- [**Estados de los registros**](#estados-de-los-registros)
- [**Buscar y filtrar registros**](#buscar-y-filtrar-registros)
- [**Ver los detalles de un registro**](#ver-los-detalles-de-un-registro)
- [**Reprocesar un registro**](#reprocesar-un-registro)
- [**Exportar registros**](#exportar-registros)

## Estructura de la página

La página se divide en pantallas, una para cada tipo de integración. En todas ellas, los registros aparecen en una tabla, y el número junto al nombre de cada pantalla indica la cantidad de registros disponibles.

![Centro de sincronización](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/marketplace/visão-geral-de-integrações/verificando-integracao-no-bridge_1.png)

La tabla está compuesta por la siguiente información, organizada en columnas:

- **ID:** identificador del registro. En las pantallas **Pedidos** y **Rastreo**, es el número del pedido. En las pantallas **Productos**, **Precio** e **Inventario**, es el ID del SKU en el catálogo VTEX.
- **Canal:** marketplace o integración a la que pertenece el registro, como **Amazon**, **Mercado Libre Classic** o **Mercado Libre Premium**.
- **Estado:** resultado del último procesamiento del registro, que puede ser **Éxito**, **Atención** o **Error**. Más información en [Estados de los registros](#estados-de-los-registros).
- **Fecha de procesamiento:** última vez que la plataforma VTEX procesó el registro.

> ℹ️ Algunos registros generados por funcionalidades específicas de las integraciones tienen un sufijo en el ID, como `123-experiencia`. El sufijo forma parte del identificador.

## Pestañas

El Centro de sincronización tiene una pantalla para cada tipo de integración. Consulta en la tabla qué muestra cada una.

| Pestaña | Qué muestra |
| :--- | :--- |
| Pedidos | Registros de los pedidos realizados en los marketplaces e integrados a tu tienda. En caso de error, el registro muestra el motivo. Para solucionarlo, consulta la sección [Resolución de problemas](/es/subcategory/integracoes--2LcLWCYaEm5qPmOuYUiKIS) del Help Center. |
| Productos | Registros del envío de los SKU del catálogo VTEX a los marketplaces. En caso de error, el registro muestra el motivo. Después de corregirlo, [reprocesa el registro](#reprocesar-un-registro). |
| Precio | Registros del envío de los precios de los SKU a los marketplaces. En caso de error, corrige el precio en el catálogo y [reprocesa el registro](#reprocesar-un-registro). |
| Inventario | Registros del envío del stock de los SKU a los marketplaces. En caso de error, realiza las correcciones indicadas en el mensaje y [reprocesa el registro](#reprocesar-un-registro). |
| Rastreo | Registros del envío de los datos de facturación y entrega de los pedidos a los marketplaces. En caso de error, corrige la causa y [reprocesa el registro](#reprocesar-un-registro). |

El número junto al nombre de cada pantalla indica la cantidad de registros disponibles.

## Estados de los registros

Cada registro tiene uno de los siguientes estados, destacado por color:

- **Éxito:** el registro se procesó y se sincronizó con el canal.
- **Atención:** el registro se procesó, pero hay una advertencia que puede requerir una acción de tu parte.
- **Error:** el registro no se sincronizó. Debes corregir la causa y [reprocesar el registro](#reprocesar-un-registro).

## Buscar y filtrar registros

Para encontrar un registro específico, escribe el ID del pedido o del SKU en la barra de búsqueda de la pantalla.

> ℹ️ La búsqueda y los filtros aplican a la pantalla abierta.

También puedes filtrar la tabla por **Estado** y por **Canal**. Cada filtro muestra la cantidad de registros de cada opción, lo que ayuda a identificar dónde están los errores incluso antes de abrir los registros, y puedes combinar búsqueda y filtros. Para filtrar la tabla, sigue los pasos a continuación:

1. Haz clic en **Estado** o en **Canal**.
2. Selecciona la opción deseada. Cada filtro acepta una opción a la vez.
3. Haz clic en `Aplicar`. Para quitar el filtro, haz clic en `Limpiar`.

Los registros que se muestran en cada pantalla se pueden exportar. Para descargar los registros de la pantalla abierta, haz clic en `Exportar`.

![Filtros del Centro de sincronización](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/marketplace/visão-geral-de-integrações/verificando-integracao-no-bridge_2.png)

## Ver los detalles de un registro

Puedes ver los detalles de procesamiento de cada registro, como el motivo de un error o qué datos se enviaron al canal de ventas. Para ver estos detalles, puedes hacerlo uno a uno haciendo clic en el registro deseado, o abrir todos los registros de la página a la vez haciendo clic en `Expandir todos`.

> ⚠️ Los mensajes se muestran tal como se recibieron de la integración. Por eso, algunos pueden aparecer en inglés.

Para entender un mensaje de error y saber cómo corregirlo, consulta la sección [Resolución de problemas](/es/subcategory/integracoes--2LcLWCYaEm5qPmOuYUiKIS) del Help Center, que organiza las soluciones por marketplace.

## Reprocesar un registro

Después de corregir la causa de un error o advertencia, reprocesa el registro para que la sincronización se vuelva a realizar siguiendo los pasos a continuación:

1. En el Admin VTEX, ve a **Marketplace > Conexiones > Centro de sincronización**, o escribe **Centro de sincronización** en la barra de búsqueda.
2. En la fila del registro deseado, haz clic en el menú de acciones <i class="fas fa-ellipsis-v" aria-hidden="true"></i>.
3. Haz clic en el botón `Reprocesar`.

![Menú de acciones del registro](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/marketplace/visão-geral-de-integrações/verificando-integracao-no-bridge_3.png)

En la pantalla **Pedidos**, el menú también ofrece la opción **Ignorar divergencia y reprocesar**. Usa esta opción para integrar un pedido que se cerró en el marketplace con un valor diferente al calculado por VTEX. Más información en [Mi pedido se cerró con el precio equivocado](/es/docs/tutorials/meu-pedido-foi-fechado-com-o-preco-errado).
