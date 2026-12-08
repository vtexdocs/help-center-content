---
title: 'Configurar regla de Divergencia de precios'
id: 1ivH7sJoS771wZFMkaFdpt
status: PUBLISHED
createdAt: 2022-01-05T16:18:22.558Z
updatedAt: 2024-03-27T20:43:18.424Z
publishedAt: 2024-03-27T20:43:18.424Z
firstPublishedAt: 2022-01-05T16:22:48.459Z
contentType: trackArticle
productTeam: Channels
slugEN: configuring-price-divergence-rule-mercado-libre
locale: es
trackId: 2YfvI3Jxe0CGIKoWIGQEIq
trackSlugEN: configurar-integracion-con-mercado-libre
order: 5
---

> ℹ️ El **Agente de Activación de Canales** está en open beta para integrar tu tienda a Mercado Libre y empezar a vender más rápido, con un paso a paso guiado y respuestas a todas tus dudas. Consulta el [anuncio](https://help.vtex.com/es/announcements/2026-12-08-channel-activation-agent-for-mercado-libre-in-open-beta).

Cuando se utiliza una integración con _marketplaces_ como Mercado Libre, a veces se produce una variación entre el precio fijado por el vendedor y el ofrecido por el _marketplace_, lo que resulta en pedidos con valores diferentes a los esperados. Esto puede resultar en pedidos con errores de divergencia de precios.

En el Admin VTEX, en **Configuración de la tienda > Pedidos > Autorización de pedidos**, la [regla de Divergencia de precios](/es/docs/tutorials/regla-de-divergencia-de-precios) permite controlar los pedidos con divergencia de valores. Solo usuarios con los [roles](/es/docs/tutorials/roles) Admin Super (_Owner_) o OMS Full pueden configurar esta funcionalidad, siguiendo las instrucciones descritas en [Configuración de regla de Divergencia de precios](/es/docs/tutorials/configuracion-de-regla-de-divergencia-de-valores).

La regla de Divergencia de precios se compone de una o varias reglas de autorización de pedidos, cada una de las cuales corresponde a un intervalo porcentual del precio del pedido. Las reglas de autorización se pueden configurar para negar automáticamente, autorizar automáticamente o exigir la autorización manual del pedido.

> ⚠️ Después de que hayas configurado la regla de Divergencia de valores, esta se aplicará a todos los marketplaces en los que actúes como seller. Estos pueden ser marketplaces VTEX, marketplaces externos, [conectores certificados (partners)](/es/docs/tutorials/estrategias-de-marketplace-en-vtex#integrado-con-un-conector-certificado-partner), o otros [conectores nativos](/es/docs/tutorials/estrategias-de-marketplace-en-vtex#integrado-con-un-conector-nativo-vtex) además de Mercado Libre. 

Se recomienda configurar la regla de Divergencia de precios antes de avanzar al siguiente paso de configuración de la integración con Mercado Libre. Si no se cumple esta recomendación la integración se realiza, pero los pedidos con divergencia de valores se retienen hasta que se crie la regla de Divergencia de precios. Puedes seguirlos en tu Admin VTEX, en **Marketplace > Conexiones > Pedidos**.
