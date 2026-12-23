---
title: 'Configurar pagamento com Appmax'
id: 6IIo8dyXKtdmXykBOhYmi0
status: PUBLISHED
createdAt: 2023-12-18T14:21:48.704Z
updatedAt: 2024-01-23T18:26:05.083Z
publishedAt: 2024-01-23T18:26:05.083Z
firstPublishedAt: 2023-12-18T14:32:23.030Z
contentType: tutorial
productTeam: Financial
author: 6DODK49lJPk3yvcoe6GB6g
slugEN: setting-up-payments-with-appmax
legacySlug: configurar-pagamento-com-appmax
locale: pt
subcategoryId: 3tDGibM2tqMyqIyukqmmMw
---

Na VTEX, é possível realizar a integração com o provedor de pagamento Appmax. Por meio deste provedor, sua loja pode realizar vendas por meio de cartões de crédito, boleto e Pix.

Para configurar Appmax, siga os passos abaixo:

1. No Admin VTEX, acesse __Configurações da loja > Pagamentos > Provedores__, ou digite __Provedores__ na barra de busca no topo da página.
2. Na tela de provedores, clique no botão `Novo provedor`.
3. Digite o nome __Appmax__ na barra de busca e clique sobre o nome do provedor.
4. Em __Click to authorize VTEX to make payments__, clique em __Autorizar__. Neste momento, você será redirecionado para a página da Appmax, onde deverá acessar a sua conta, e autorizar a conexão da VTEX na sua conta do Appmax.
5. Após autorizar, você retornará automaticamente para o Admin VTEX, e os campos __Application Key__, __Application Token__, __Application Id__ já estarão preenchidos.
6. Caso deseje utilizar o [split de pagamento](/pt/docs/tutorials/split-de-pagamento) em sua loja, selecione a opção __Ativar split de recebíveis e enviar recebedores de pagamento__ e indique o __Responsável pelas tarifas de processamento de pagamentos__ e __Responsável pelos estornos__ (marketplace, sellers ou marketplaces e sellers).
7. Clique em `Salvar`.

Para configurar os métodos de pagamento a serem processados pela Appmax, acesse [Condições de Pagamento](/pt/docs/tutorials/condicoes-de-pagamento). 

Para definir condições especiais sobre os métodos de pagamento, acesse [Configurar condições especiais de Pagamento](/pt/tutorial/condicoes-especiais--tutorials_456#).

Depois de seguir os passos indicados, o conector Appmax pode demorar até 10 minutos para aparecer no checkout da sua loja como uma opção de pagamento. 
