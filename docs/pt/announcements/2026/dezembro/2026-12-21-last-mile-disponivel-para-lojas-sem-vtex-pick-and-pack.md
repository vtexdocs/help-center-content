---
title: 'Last Mile disponível para lojas sem VTEX Pick and Pack'
createdAt: 2026-12-21T00:00:00.000Z
updatedAt: 2026-12-21T00:00:00.000Z
contentType: updates
productTeam: Pick and Pack
slugEN: 2026-12-21-last-mile-available-for-stores-without-vtex-pick-and-pack
locale: pt
announcementSynopsisPT: 'Lojas que não usam o VTEX Pick and Pack agora podem criar entregas e retiradas de pedidos do OMS com as transportadoras do Last Mile por meio da nova Pick and Pack Headless Shipment API.'
tags:
  - Nova funcionalidade
  - Pick and Pack
---

O [Last Mile](/pt/docs/tutorials/vtex-pick-and-pack-last-mile), módulo do VTEX Pick and Pack que envia pedidos às transportadoras e acompanha as entregas até o cliente, agora está disponível para lojas que não têm o Pick and Pack instalado. A integração é feita pela nova [Pick and Pack Headless Shipment API](https://developers.vtex.com/docs/api-reference/pick-and-pack-headless-shipment-api), que permite conectar o Last Mile ao seu próprio processo de fulfillment.

## O que mudou?

Antes, só lojas com o Pick and Pack instalado podiam usar o Last Mile. Agora, lojas que fazem a separação e o empacotamento em um sistema próprio, como um ERP ou um WMS, podem integrá-lo ao Last Mile e enviar pedidos com as transportadoras configuradas na loja. O seu sistema decide quando o pedido está pronto, e o Last Mile monta o envio com os dados do pedido no OMS e as configurações da loja.

Com a nova API, você pode:

- Criar **entregas**, com a transportadora que escolher, ou **retiradas** na loja, para pedidos com o canal de entrega `PICKUP_IN_STORE`.
- Cotar transportadoras do tipo broker, que repassam o pedido a uma de suas subtransportadoras, antes de criar a entrega.
- Sobrescrever dados do pedido no envio, como o endereço de entrega, os dados de contato do cliente e os pacotes.
- Criar envios para [contas franquia](/pt/docs/tutorials/o-que-e-conta-franquia) com uma única chave de API da conta principal.
- Acompanhar os envios no Admin VTEX, na página do Last Mile, ou via API.

>ℹ️ A Pick and Pack Headless Shipment API funciona apenas em lojas que não têm o Pick and Pack instalado. Lojas que usam o Pick and Pack continuam usando o Last Mile incluído no módulo e a [Pick and Pack API](https://developers.vtex.com/docs/api-reference/pick-and-pack-api) para integrações.

## Por que fizemos essa mudança?

Muitas lojas já têm um processo próprio de separação e empacotamento e precisam apenas enviar os pedidos com transportadoras integradas. Com essa mudança, essas lojas podem usar o Last Mile para criar e acompanhar envios sem precisar adotar o Pick and Pack.

## O que precisa ser feito?

Para usar o Last Mile sem o Pick and Pack, siga os passos abaixo:

1. Integre ao menos uma transportadora ao Last Mile e ative-a. Saiba como em [Integrações](/pt/docs/tutorials/vtex-pick-and-pack-last-mile#integracoes).
2. Verifique se as configurações do Last Mile estão completas, incluindo os dados da loja usados como remetente dos envios.
3. Implemente a integração seguindo os passos disponíveis no guia [Implementing Last Mile without VTEX Pick and Pack](https://developers.vtex.com/docs/guides/implementing-last-mile-without-vtex-pick-and-pack).

>⚠️ Nunca exponha a chave de API em navegadores, aplicativos móveis ou repositórios de código públicos. Envie as requisições à API apenas a partir do backend.
