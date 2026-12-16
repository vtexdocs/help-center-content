---
title: 'Configurar pagamento com Koin-Payments'
id: 5nTQFgTLGkPcJrqi7PKlO1
status: PUBLISHED
createdAt: 2022-08-18T12:40:14.512Z
updatedAt: 2024-03-11T17:58:22.260Z
publishedAt: 2024-03-11T17:58:22.260Z
firstPublishedAt: 2022-08-18T12:56:36.170Z
contentType: tutorial
productTeam: Financial
author: 6DODK49lJPk3yvcoe6GB6g
slugEN: setting-up-payments-with-koin-payments
legacySlug: configurar-pagamento-com-koin-payments
locale: pt
subcategoryId: 3tDGibM2tqMyqIyukqmmMw
---

Na VTEX, é possível realizar a integração com o provedor de pagamento Koin-Payments. Por meio deste provedor, sua loja pode realizar vendas por meio do cartões de crédito, débito, PIX e BoletoParceladoKoin.

Para configurar a Koin-Payments, siga os passos abaixo:

1. No Admin VTEX, acesse __Configurações da loja > Pagamentos > Provedores__, ou digite __Provedores__ na barra de busca no topo da página.
2. Na tela de provedores, clique no botão `Novo provedor`.
3. Digite o nome __Koin-Payments__ na barra de busca e clique sobre o nome do provedor.
4. Em __Autorização do provedor__, preencha os campos __Chave de aplicação__ e __Token de aplicação__ com as informações da sua conta Koin-Payments.
5. Caso deseje modificar o nome de identificação a ser exibido para o provedor Koin-Payments na tela do Admin VTEX, insira a informação no campo __Nome__ em __Informações básicas__.
6. Em __Controle de pagamento__, selecione se deseja ativar o provedor em ambiente de teste clicando em __Ativar modo de teste__.
7. Caso deseje utilizar o [split de pagamento](/pt/docs/tutorials/split-de-pagamento) em sua loja, selecione a opção __Ativar split de recebíveis e enviar recebedores de pagamento__ e indique o __Responsável pelas tarifas de processamento de pagamentos__ e __Responsável pelos estornos__ (marketplace, sellers ou marketplaces e sellers).
8. Clique em `Salvar`.

Para configurar os métodos de pagamento a serem processados pela Koin-Payments, acesse [Condições de Pagamento](/pt/docs/tutorials/condicoes-de-pagamento).

Para definir condições especiais sobre os métodos de pagamento, acesse [Configurar condições especiais de Pagamento](/pt/tutorial/condicoes-especiais--tutorials_456#).

Depois de seguir os passos indicados, Koin-Payments pode demorar até 10 minutos para aparecer no checkout da sua loja como uma opção de pagamento. 
