---
title: 'Configurar pagamento com o conector NuPay'
createdAt: 2026-12-14T00:00:00.000Z
updatedAt: 2026-12-14T00:00:00.000Z
contentType: tutorial
productTeam: Financial
slugEN: setting-up-payments-with-nupay-connector
locale: pt
hidden: false
---

Na VTEX, é possível realizar a integração com o conector NuPay, a nova versão do conector de pagamentos do Nubank. Por meio deste provedor, sua loja pode oferecer o meio de pagamento Nubank no checkout.

> ⚠️ Se a sua loja utiliza o conector [Nubank (NuPay)](/pt/docs/tutorials/configurar-pagamento-com-nupay), desative-o antes de configurar o conector NuPay.

Antes de começar, acesse o Painel do Cliente NuPay for Business e copie as credenciais disponíveis na seção **Credenciais**.

Para configurar o NuPay, siga os passos abaixo:

1. No Admin VTEX, acesse **Configurações da loja > Pagamentos > Provedores**, ou digite **Provedores** na barra de busca no topo da página.
2. Na tela de provedores, clique no botão `Novo provedor`.
3. Digite o nome **NuPay** na barra de busca e clique sobre o nome do provedor.
4. Caso seja solicitada a instalação do app **NuPay Payment Connector**, clique em `Instalar app` e siga as instruções de instalação.
5. Em **Autorização do provedor**, não é necessário preencher os campos **Chave de aplicação** e **Token de aplicação**.
6. Em **Informações básicas**, mantenha o nome **NuPay** preenchido no campo **Nome**.
7. Em **Controle de pagamento**, desmarque a opção **Ativar modo de teste** e marque a opção **Requires document**.
8. Em **Campos do provedor**, preencha os campos abaixo:
    - **NuAppKey** e **NuAppToken**: credenciais disponíveis na seção **Credenciais** do Painel do Cliente NuPay for Business.
    - **enablePaymentConditions**: selecione **Habilitado**.
    - **enableV2Flow**: selecione **Desabilitado**.
    - **Acquirer** (opcional): preencha somente se orientado pelo NuPay.
    - **marketingTagDebit**, **marketingTagCredit** e **marketingTagAdditionalLimit** (opcionais): campos relacionados às opções de pagamento do NuPay com débito (saldo da conta), crédito e crédito com limite adicional, respectivamente. Preencha somente se orientado pelo NuPay.
9. Clique em `Salvar`.

## Configurar condição de pagamento

1. No Admin VTEX, acesse **Configurações da loja > Pagamentos > Configurações**, ou digite **Configurações** na barra de busca no topo da página.
2. Na aba **Condições de Pagamentos**, clique no botão `+`.
3. Clique em **Nubank**.
4. Preencha o campo **Nome da regra** com um nome de sua preferência para identificação, por exemplo, **NuPay**.
5. Ative a condição no campo **Status**.
6. Em **Processar com provedor**, selecione **NuPay**.
7. Se desejar, você também pode [configurar condições especiais de pagamento](/pt/docs/tutorials/condicoes-especiais).
8. Clique em `Salvar`.

Depois de seguir os passos indicados, o NuPay pode demorar até 10 minutos para aparecer no checkout da sua loja como uma opção de pagamento.
