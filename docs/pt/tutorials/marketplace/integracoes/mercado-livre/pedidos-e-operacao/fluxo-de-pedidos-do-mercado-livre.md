---
title: 'Fluxo de pedidos do Mercado Livre'
status: PUBLISHED
createdAt: 2026-12-10T17:00:00.000Z
updatedAt: 2026-12-10T17:00:00.000Z
publishedAt: 2026-12-10T17:00:00.000Z
firstPublishedAt: 2026-12-10T17:00:00.000Z
contentType: tutorial
productTeam: Channels
slugEN: mercado-libre-order-flow
locale: pt
subcategoryId: orders-and-operations
---

Quando um comprador finaliza uma compra da sua loja no Mercado Livre, o pedido é integrado à VTEX e passa a ser gerenciado no Admin, no módulo de pedidos. O pagamento é recebido pelo Mercado Livre, e a integração só importa o pedido depois que o pagamento é confirmado no marketplace.

A partir daí, o pedido segue o fluxo de um seller: a sua operação precisa confirmar o início do manuseio e faturar o pedido antes de enviá-lo ao cliente. Cada etapa tem um status próprio na VTEX, e a ação esperada do seller muda conforme o pedido avança.

> ℹ️ Para realizar ações no fluxo de pedidos no Admin VTEX, você precisa ter um [perfil de acesso](/pt/docs/tutorials/perfis-de-acesso) com permissão de gerenciamento de pedidos, como *OMS - Full Access*.

## Como o pedido chega na VTEX

Os pedidos feitos no Mercado Livre só são integrados na VTEX quando o pagamento é confirmado no marketplace (status `Paid` no Mercado Livre). Antes dessa confirmação, o pedido não aparece no Admin VTEX.

Caso um pedido pago no Mercado Livre não apareça na VTEX, consulte [Erros de integração de pedidos do Mercado Livre](/pt/troubleshooting/erros-de-integracao-de-pedidos-do-mercado-livre).

## Como identificar o pedido no Admin VTEX

Depois de integrado, o pedido fica disponível no Admin VTEX em **Pedidos > Todos os pedidos**. Para facilitar a busca, você pode filtrar por canal de venda ou afiliado configurado para o Mercado Livre. Saiba mais em [Visualizando pedidos de marketplace em Todos os pedidos](/pt/docs/tutorials/visualizando-pedidos-de-marketplace-em-todos-os-pedidos).

O ID do pedido exibido no Mercado Livre é diferente do ID gerado na VTEX:

- Em pedidos com múltiplos itens no carrinho, a integração utiliza o código de entrega (`shipment_id`) do Mercado Livre para agrupar os itens em um único pedido na VTEX.
- Você pode consultar a correspondência entre os IDs nos detalhes do pedido ou no relatório de pedidos da integração. Para entender essa regra em detalhes, leia [Como funciona o carrinho com múltiplos itens no Mercado Livre?](/pt/docs/tutorials/como-funciona-o-carrinho-com-multiplos-itens-no-mercado-livre).

## Etapas do pedido

Ao entrar na VTEX, o pedido segue o [fluxo de pedidos do seller](/pt/docs/tutorials/fluxo-e-status-de-pedidos#fluxo-do-seller). Veja o que acontece em cada etapa antes da emissão da nota fiscal e o que você precisa fazer:

### 1. Recebimento do pedido na VTEX

Assim que o Mercado Livre confirma o pagamento (`Paid`), o pedido é criado na VTEX e passa automaticamente pelos status iniciais (`Pedido aceito` e `Aguardando autorização para despachar`) até a liberação do marketplace. Nenhuma ação manual é necessária nesta etapa.

> ⚠️ Evite avançar manualmente um pedido que esteja em **Aguardando autorização para despachar** sem confirmar que o marketplace liberou o pedido, pois isso pode gerar divergência de informações entre a VTEX e o Mercado Livre.

### 2. Carência para cancelamento

Com o pedido autorizado, ele entra no status **Carência para cancelamento** (`window-to-cancel`). Esse é o período em que o cliente pode cancelar a compra automaticamente, sem precisar de aprovação da loja.

O tempo padrão dessa janela de cancelamento é de 30 minutos após a aprovação do pagamento, mas pode ser configurada pelo seller nas [Configurações gerais](/pt/docs/tutorials/configuracoes-gerais) do módulo de Pedidos.

### 3. Pronto para manuseio

Quando a janela de carência termina sem cancelamento, o pedido avança para **Pronto para manuseio** (`ready-for-handling`). Esse status indica que o pedido está liberado para separação, preparo e futura emissão da nota fiscal. O início do manuseio deve ser confirmado para o pedido seguir no fluxo após essa confirmação, que pode ser feita de duas formas:

  - **Via ERP:** pela integração com o [ERP](https://developers.vtex.com/vtex-rest-api/docs/erp-integration-guide), usando o endpoint [Start handling order](https://developers.vtex.com/docs/api-reference/orders-api#post-/api/oms/pvt/orders/-orderId-/start-handling).
  - **Manualmente no Admin VTEX:** em **Pedidos > Todos os pedidos**, abra o pedido e clique em **Iniciar manuseio**.

> ❗ Ao confirmar o início do manuseio, a loja assume a responsabilidade pela reserva dos itens do pedido no estoque. Atualize o inventário dos SKUs apenas após o faturamento para evitar divergências de estoque.

### 4. Preparando entrega (pronto para faturar)

Após confirmar o início do manuseio, o pedido passa para **Preparando entrega** (`handling`). Os itens estão reservados e o pedido está pronto para receber o faturamento da nota fiscal. Nesse momento o seller deve seguir com o faturamento do pedido conforme a [modalidade logística configurada para o Mercado Livre](/pt/docs/tutorials/configurar-logistica-para-o-mercado-livre).

## Tabela de status: VTEX e Mercado Livre

A tabela abaixo resume a correspondência entre os status do pedido na VTEX e no Mercado Livre ao longo do fluxo. Para consultar todos os status gerais da plataforma, veja [Fluxo e status de pedidos](/pt/docs/tutorials/fluxo-e-status-de-pedidos).

| Status na VTEX | Status / resposta no Mercado Livre | Descrição | Ação do seller |
| --- | --- | --- | --- |
| Carência para cancelamento | `window-to-cancel` | Período após a aprovação do pagamento (padrão de 30 minutos) em que o cliente pode cancelar o pedido automaticamente. | Aguardar o término da janela. |
| Pronto para manuseio | `ready-for-handling` | Pedido liberado para iniciar a separação e preparar a nota fiscal. O pedido permanece neste status até a confirmação do início do manuseio. | Confirmar o início do manuseio via ERP ou manualmente no Admin VTEX. |
| Preparando entrega | `handling` | Itens reservados e pedido em manuseio, aguardando o envio das informações da nota fiscal (faturamento). | Faturar o pedido conforme a modalidade logística configurada. |
| Faturado | `invoiced` | Nota fiscal registrada e pedido faturado na VTEX. | Concluir o envio conforme a modalidade logística. |
| Enviado | `shipped` | Pedido despachado para entrega. | Acompanhar o rastreamento da entrega. |
| Entregue | `delivered` | Pedido entregue ao destinatário final. | Nenhuma ação necessária. |
| Cancelado | `cancelled` | Pedido cancelado. | Nenhuma ação necessária. |

## Saiba mais

- [Fluxo e status de pedidos](/pt/docs/tutorials/fluxo-e-status-de-pedidos)
- [Como funciona o carrinho com múltiplos itens no Mercado Livre?](/pt/docs/tutorials/como-funciona-o-carrinho-com-multiplos-itens-no-mercado-livre)
- [Notas fiscais do Mercado Livre](/pt/docs/tutorials/notas-fiscais-do-mercado-livre)
- [Configurar logística para o Mercado Livre](/pt/docs/tutorials/configurar-logistica-para-o-mercado-livre)
