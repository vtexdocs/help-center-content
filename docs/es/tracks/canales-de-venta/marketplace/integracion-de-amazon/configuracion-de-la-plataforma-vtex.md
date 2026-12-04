---
title: 'Configuración de la plataforma VTEX'
id: 37hdzaRUhJqRfXH1bIRXAa
status: PUBLISHED
createdAt: 2019-02-28T23:02:24.211Z
updatedAt: 2026-12-04T18:30:00.000Z
publishedAt: 2025-01-09T15:52:41.921Z
firstPublishedAt: 2019-02-28T23:11:20.994Z
contentType: trackArticle
productTeam: Channels
slugEN: vtex-platform-settings
locale: es
trackId: 6sgd4Pagy3wNsWKBvmIFrP
trackSlugEN: integracion-de-amazon
order: 4
---

Una vez realizada la configuración en la plataforma de Amazon, iniciaremos la configuración en la plataforma VTEX.

Antes de continuar, confirma que ya [autorizaste a VTEX en tu cuenta de Amazon](/es/docs/tracks/configuracion-de-la-cuenta-amazon#autorizar-vtex-en-el-panel-de-amazon). Con la autorización completada, el Admin de VTEX muestra el estado **Estás autenticado** en la página de Amazon.

## Definir la política comercial en Amazon

En VTEX, la [política comercial](/es/docs/tutorials/como-funciona-una-politica-comercial) es lo que determina el surtido de productos, los precios y la estrategia de envío en un canal de venta. Es decir, a través de la política comercial se puede definir la configuración que se aplicará a sus productos en Amazon.

Si se utiliza la misma configuración de catálogo, precio y estrategia de envío de su tienda VTEX en Amazon, no es necesario [crear una nueva política comercial](/es/docs/tutorials/crear-una-politica-comercial). Se puede utilizar la misma política comercial para diferentes canales de venta.

Solo tendrá que [configurar una política comercial](/es/docs/tutorials/configurar-politica-comercial-para-marketplace) de marketplace específica si tiene alguno de los siguientes objetivos:

- Ofrecer una selección diferente de productos en Amazon.
- Proporcionar una cantidad de stock diferente.
- Enviar precios diferentes a Amazon.
- Enviar promociones diferentes a Amazon.
- Configurar otras condiciones de pago.
- Definir una estrategia de envío diferente.

Para consultar las políticas comerciales de tu cuenta, ve a **Configuración de la tienda > Políticas comerciales** en el Admin de VTEX.

![Lista de políticas comerciales en el Admin de VTEX](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/es/tracks/canales-de-venta/marketplace/integracion-de-amazon/configuracion-de-la-plataforma-vtex_1.png)

Para [contratar políticas comerciales adicionales](/es/docs/tutorials/contratacion-de-politicas-comerciales-adicionales), solo tiene que rellenar el [formulario de política comercial adicional](https://docs.google.com/forms/d/e/1FAIpQLSe9qCGB_KM_xsV5e9uNe06JE8tMZrWcv6EuHUOmqTiM8oRW7w/viewform). Si tiene alguna duda, póngase en contacto con nuestro equipo de Growth Operations en *[Soporte](https://supporticket.vtex.com/support)* seleccionando la opción **Comercial** y el tipo de solicitud `Creación de Política Comercial`.

Por cada política comercial adicional se cobra una tarifa mensual, ya sea que se utilice para integración con marketplaces certificados, socios, externos o VTEX.

## Definir la Estrategia de Envío

Para vender sus productos en Amazon necesita determinar una [Estrategia de Envío](/es/docs/tutorials/estrategia-de-envio), es decir, informar cuál será la logística de entrega de sus productos. La Estrategia de Envío se compone de tres etapas logísticas: [Política de Envío](/es/docs/tutorials/politica-de-envio), [Almacén](/es/docs/tutorials/almacen) y [Muelle](/es/docs/tutorials/muelles). 

La Política de Envío (transportadora) se asocia al Almacén de su tienda a través del Muelle. El muelle es el punto intermedio y donde se establecen las condiciones entre la transportadora y el almacenaje de su tienda.

Para configurar la estrategia de envío, ve a **Envío > Estrategia de envío** en el Admin de VTEX.

Si desea utilizar la misma Estrategia de Envío definida para su tienda VTEX en la integración con Amazon, no es necesario crear nuevas configuraciones logísticas. Sin embargo, si desea crear una Estrategia de Envío específica para el marketplace, deberá realizar los siguientes pasos:

1. [Registrar la Política de envío](/es/docs/tutorials/politica-de-envio#cadastrar-uma-politica-de-envio) asociada a la política comercial utilizada en la integración.
2. [Registrar el Muelle](/es/docs/tutorials/gestionar-el-muelle) asociado a la política comercial utilizada en la integración.
3. [Registrar el Almacén](/es/docs/tutorials/gestionar-almacenes) asociado al Muelle creado en el paso anterior.

Si desea comprobar si la configuración se ha realizado correctamente, puede realizar una [simulación de envío](/es/docs/tutorials/simulador-de-envio). El simulador de envío es una herramienta que permite consultar las condiciones de entrega del producto sin necesidad de crear un pedido.

> ℹ️ Amazon selecciona el tipo de envío a partir de la [plantilla](/es/docs/tutorials/plantilla-de-flete) que el administrador de la tienda [exporta](/es/docs/tutorials/importando-y-exportando-plantilla-de-stock). Por lo tanto, es importante que la plantilla que el administrador de la tienda exporta esté alineada con la plantilla registrada en VTEX, de modo que se reduzca la posibilidad de divergencias.

### Tiempo de procesamiento

En Amazon hay el campo *“fulfillment latency”*, que se utiliza para configurar el tiempo de preparación de la entrega de un determinado producto. Para utilizarlo en la configuración con Amazon, debe rellenar el campo **Tiempo de Procesamiento** en el [registro del muelle](/es/docs/tutorials/gestionar-el-muelle) asociado a la [política comercial](#definir-la-política-comercial-en-amazon) utilizada para Amazon. Si este campo no se rellena, Amazon utilizará su valor por defecto (2 días).

> ⚠️ Rellenar este campo es fundamental, porque si tu tienda retrasa la entrega de un pedido, tu cuenta puede ser bloqueada.
