---
title: 'Configurar pagamento com adyen-payment-provider-v3-v2'
createdAt: 2026-12-01T00:00:00.000Z
updatedAt: 2026-12-01T00:00:00.000Z
contentType: tutorial
productTeam: Financial
slugEN: setting-up-payments-with-adyen-payment-provider-v3-v2
locale: pt
hidden: false
---

Na VTEX, é possível realizar a integração com o provedor de pagamentos AdyenV3-v2. Por meio deste provedor, sua loja pode oferecer diversos meios de pagamento, como Google Pay, ApplePay, Samsung Pay, Klarna, Klarna Pay Later, Klarna Pay Now, Ideal, Ideal V3, MultiBanco, BankInvoice, Visa, American Express, Diners, Elo, Hipercard, Mastercard, Visa Electron, Maestro, Mastercard Debit, VirtualDebitElo, JCB, Discover, Pix, Privatelabels, Venda Direta Debito, Venda Direta Credito, Blik, Online Banking Poland, Bancontact, Bancontact Mobile, Cartes Bancaires (CB), PayPal, AdyenPayPal, AdyenAffirm e Pix POS.

Para configurar AdyenV3-v2, siga os passos abaixo:

1. No Admin VTEX, acesse **Configurações da loja > Pagamentos > Provedores**, ou digite **Provedores** na barra de busca no topo da página.
2. Na tela de provedores, clique no botão `Novo provedor`.
3. Digite o nome **adyen-payment-provider-v3-v2** na barra de busca e clique sobre o nome do provedor.
4. Em **Autorização do provedor**, preencha os campos **Chave de aplicação** e **Token de aplicação** com as informações da sua conta AdyenV3-v2.
5. Caso deseje modificar o nome de identificação a ser exibido para o provedor AdyenV3-v2 na tela do Admin VTEX, insira a informação no campo **Nome** em **Informações básicas**.
6. Em **Controle de pagamento**, selecione se deseja ativar o provedor em ambiente de teste clicando em **Ativar modo de teste**.
7. Em **Campos do provedor**, preencha os campos **Live URL prefix**, **Company account**, **Live POS URL**, **Client key**, **Auto Capture Settings**, **POS Auto Capture Settings**, **Boleto Expiration Days**, **QR code expiration time to PIX (in minutes) - min 10 / max 60**, **3DS Authentication Type** e **Origin URL** conforme orientações do provedor.
8. Clique em `Salvar`.

Para configurar os métodos de pagamento a serem processados pela AdyenV3-v2, acesse [Condições de Pagamento](/pt/docs/tutorials/condicoes-de-pagamento).

Para definir condições especiais sobre os métodos de pagamento, acesse [Configurar condições especiais de Pagamento](/pt/docs/tutorials/condicoes-especiais).

Depois de seguir os passos indicados, o provedor AdyenV3-v2 pode demorar até 10 minutos para aparecer no checkout da sua loja como uma opção de pagamento.
