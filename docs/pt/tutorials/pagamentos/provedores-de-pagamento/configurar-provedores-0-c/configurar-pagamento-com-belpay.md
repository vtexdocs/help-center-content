---
title: 'Configurar pagamento com Belpay'
createdAt: 2026-12-01T00:00:00.000Z
updatedAt: 2026-12-01T00:00:00.000Z
contentType: tutorial
productTeam: Financial
slugEN: setting-up-payments-with-belpay
locale: pt
hidden: false
---

Na VTEX, é possível realizar a integração com o provedor de pagamentos Belpay. Por meio deste provedor, sua loja pode oferecer pagamentos com Boleto Bancário (BankInvoice).

Para configurar Belpay, siga os passos abaixo:

1. No Admin VTEX, acesse **Configurações da loja > Pagamentos > Provedores**, ou digite **Provedores** na barra de busca no topo da página.
2. Na tela de provedores, clique no botão `Novo provedor`.
3. Digite o nome **Belpay** na barra de busca e clique sobre o nome do provedor.
4. Em **Autorização do provedor**, preencha os campos **Chave de aplicação** e **Token de aplicação** com as informações da sua conta Belpay.
5. Caso deseje modificar o nome de identificação a ser exibido para o provedor Belpay na tela do Admin VTEX, insira a informação no campo **Nome** em **Informações básicas**.
6. Em **Controle de pagamento**, selecione se deseja ativar o provedor em ambiente de teste clicando em **Ativar modo de teste**.
7. Clique em `Salvar`.

## Configurar condição de pagamento

1. No Admin VTEX, acesse **Configurações da loja > Pagamentos > Configurações**, ou digite **Configurações** na barra de busca no topo da página.
2. Na aba **Condições de Pagamentos**, clique no botão `+`.
3. Em **Boleto**, selecione a opção **Boleto Bancário**.
4. Ative a condição no campo **Status**.
5. Em **Processar com o provedor**, selecione o provedor Belpay configurado anteriormente.
6. Se desejar, você também pode [configurar condições especiais de pagamento](/pt/docs/tutorials/condicoes-especiais).
7. Clique em `Salvar`.

Depois de seguir os passos indicados, o provedor Belpay pode demorar até 10 minutos para aparecer no checkout da sua loja como uma opção de pagamento.
