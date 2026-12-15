---
title: 'Configurar pagamento com FACv2'
createdAt: 2026-12-01T00:00:00.000Z
updatedAt: 2026-12-01T00:00:00.000Z
contentType: tutorial
productTeam: Financial
slugEN: setting-up-payments-with-facv2
locale: pt
hidden: false
---

Na VTEX, é possível realizar a integração com o provedor de pagamentos FACv2. Por meio deste provedor, sua loja pode oferecer diversos meios de pagamento, como Maestro, Points FAC, Promissories, 3DSFAC, Mastercard, Mastercard Debit, Visa Electron, Visa, American Express e Cobranded.

Para configurar FACv2, siga os passos abaixo:

1. No Admin VTEX, acesse **Configurações da loja > Pagamentos > Provedores**, ou digite **Provedores** na barra de busca no topo da página.
2. Na tela de provedores, clique no botão `Novo provedor`.
3. Digite o nome **FACv2** na barra de busca e clique sobre o nome do provedor.
4. Em **Autorização do provedor**, preencha os campos **Chave de aplicação** e **Token de aplicação** com as informações da sua conta FACv2.
5. Caso deseje modificar o nome de identificação a ser exibido para o provedor FACv2 na tela do Admin VTEX, insira a informação no campo **Nome** em **Informações básicas**.
6. Em **Controle de pagamento**, selecione se deseja ativar o provedor em ambiente de teste clicando em **Ativar modo de teste**.
7. Em **Campos do provedor**, preencha os campos **Delay to auto settle**, **18 Installments Data**, **6 Installments Data**, **24 Installments Data**, **12 Installments Data**, **36 Installments Data**, **3 Installments Data**, **Active 3DSecure**, **9 Installments Data**, **48 Installments Data**, **3 Installments PowertranzID**, **6 Installments PowertranzID**, **9 Installments PowertranzID**, **12 Installments PowertranzID**, **18 Installments PowertranzID**, **24 Installments PowertranzID**, **36 Installments PowertranzID**, **48 Installments PowertranzID**, **12 Installments Token**, **3 Installments Token**, **6 Installments Token**, **9 Installments Token**, **18 Installments Token**, **24 Installments Token**, **36 Installments Token**, **48 Installments Token** e **Validate PowerTranzID** conforme orientações do provedor.
8. Clique em `Salvar`.

Para configurar os métodos de pagamento a serem processados pela FACv2, acesse [Condições de Pagamento](/pt/docs/tutorials/condicoes-de-pagamento).

Para definir condições especiais sobre os métodos de pagamento, acesse [Configurar condições especiais de Pagamento](/pt/docs/tutorials/condicoes-especiais).

Depois de seguir os passos indicados, o provedor FACv2 pode demorar até 10 minutos para aparecer no checkout da sua loja como uma opção de pagamento.
