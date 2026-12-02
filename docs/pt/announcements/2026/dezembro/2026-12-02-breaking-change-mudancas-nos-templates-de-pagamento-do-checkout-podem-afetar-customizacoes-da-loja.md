---
title: 'Breaking change: Mudanças nos templates de pagamento do Checkout podem afetar customizações da loja'
slug: '2026-12-02-breaking-change-mudancas-nos-templates-de-pagamento-do-checkout-podem-afetar-customizacoes-da-loja'
hidden: true
createdAt: 2026-12-02T12:00:00.000Z
updatedAt: 2026-12-02T12:00:00.000Z
contentType: updates
productTeam: Checkout
slugEN: 2026-12-02-breaking-change-changes-to-checkout-payment-templates-may-affect-store-customizations
locale: pt
announcementSynopsisPT: 'A partir de [DATA], os templates de meios de pagamento do Checkout serão migrados gradualmente para um novo formato. Customizações de CSS e JavaScript aplicadas ao conteúdo desses templates precisarão ser adaptadas.'
tags:
  - Breaking change
  - Checkout
---

A partir de [DATA], os templates de meios de pagamento do Checkout passarão a ser carregados em um novo formato, mais rápido e seguro. A mudança será gradual: cada grupo de meios de pagamento será migrado em um período diferente. Os meios de pagamento continuarão funcionando normalmente, mas lojas que customizam o conteúdo dos templates de pagamento com CSS ou JavaScript precisarão atualizar essas customizações.

## O que está mudando?

Os templates de meios de pagamento, que exibem o conteúdo de opções como Pix, boleto bancário e outras na etapa de pagamento do Checkout, passarão a ser carregados dentro de uma área isolada da página (iframe). Com essa mudança:

- Apenas os meios de pagamento aceitos pela sua loja serão carregados, melhorando a performance do Checkout.
- As atualizações dos templates serão publicadas mais rapidamente, sem necessidade de abrir tickets de suporte.

A lista de meios de pagamento exibida no Checkout não muda.

## Quando a mudança acontece?

A migração será feita em períodos diferentes para cada grupo de meios de pagamento. O Pix será o primeiro meio de pagamento migrado, a partir de [DATA]. Durante um período de adaptação, os templates ficarão disponíveis nos dois formatos (o atual e o novo), para que as lojas possam ajustar suas customizações sem interrupções.

Para conferir quando cada meio de pagamento será migrado, veja a release note [Checkout: Change in payment templates may impact CSS and JavaScript customizations](https://developers.vtex.com/updates/release-notes/2026-XX-XX-checkout-change-in-payment-templates-may-impact-css-and-javascript-customizations) (em inglês).

## Como isso afeta a minha loja?

Customizações aplicadas ao conteúdo dos templates de pagamento deixarão de funcionar quando o meio de pagamento correspondente for migrado. Isso inclui, por exemplo:

- Alterar cores, fontes ou fundos do conteúdo de um meio de pagamento.
- Ocultar o conteúdo de um meio de pagamento ou parte dele.
- Adicionar avisos ou mensagens dentro do conteúdo de um meio de pagamento.

Customizações que alteram apenas a lista de meios de pagamento, como a ordem das opções ou os ícones, continuarão funcionando. Os pagamentos em si não serão afetados, e os pedidos continuarão sendo processados normalmente.

Se a sua loja não customiza templates de pagamento, nenhuma ação é necessária.

## O que precisa ser feito?

Se a sua loja tem CSS ou JavaScript customizado no Checkout, peça à equipe ou agência responsável pelo desenvolvimento da loja para:

1. Revisar as customizações existentes e identificar aquelas aplicadas aos templates de pagamento.
2. Conferir na [release note](https://developers.vtex.com/updates/release-notes/2026-XX-XX-checkout-change-in-payment-templates-may-impact-css-and-javascript-customizations) quando cada meio de pagamento customizado será migrado.
3. Adaptar as customizações seguindo o guia [Migrating CSS and JavaScript customizations to the new payment template model](https://developers.vtex.com/docs/guides/migrating-customizations-to-the-new-payment-template-model) (em inglês), antes da data de migração de cada meio de pagamento.
4. Testar as alterações em uma conta de teste com o novo formato ativado. Para ativá-lo, abra um chamado com o [suporte](https://supporticket.vtex.com/support).

Em caso de dúvidas, entre em contato com o [suporte](https://supporticket.vtex.com/support).
