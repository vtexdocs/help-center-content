---
title: 'Como configurar Mercado Pago Pro como meio de pagamento'
createdAt: 2020-11-17T17:45:31.552Z
updatedAt: 2026-12-18T00:00:00.000Z
contentType: tutorial
productTeam: Financial
slugEN: how-to-configure-mercado-pago-pro-as-a-payment-method
locale: pt
hidden: false
---

O Mercado Pago Pro é uma solução de pagamento da [carteira digital](https://help.vtex.com/pt/docs/tutorials/o-que-e-uma-carteira-digital-e-wallet) Mercado Pago. Para oferecê-lo no checkout da sua loja, instale o app Mercado Pago Pro e, em seguida, crie uma condição de pagamento processada pelo provedor MercadoPagoV2.

## Antes de começar

- Certifique-se de que o subadquirente [MercadoPagoV2](https://help.vtex.com/pt/docs/tutorials/configurar-o-subadquirente-mercadopagov2) já esteja cadastrado na sua loja.
- Instale o [VTEX IO CLI](https://developers.vtex.com/docs/guides/vtex-io-documentation-vtex-io-cli-install), usado para instalar o app Mercado Pago Pro.

## Instalar o app Mercado Pago Pro

Para instalar o app, execute os seguintes comandos no terminal:

1. Faça login na sua conta executando o comando `vtex login {accountName}`, em que `accountName` é o nome da sua conta VTEX.
2. Instale o app __Mercado Pago Pro__ executando o comando `vtex install mercadopago.mercadopago-app`.

## Criar a condição de pagamento

Os campos comuns a todas as condições de pagamento, como status, antifraude e condições especiais, são explicados em [Configurar condições de pagamento](https://help.vtex.com/pt/docs/tutorials/condicoes-de-pagamento). Com o app instalado, crie a condição do Mercado Pago Pro seguindo estes passos:

1. No Admin VTEX, acesse __Configurações da loja > Pagamentos > Configurações__, ou digite __Configurações__ na barra de busca no topo da página.
2. Na aba __Condições de Pagamentos__, clique no botão `+`.
3. Clique sobre a opção __MercadoPagoPro__, que identifica o Mercado Pago Pro entre os meios de pagamento.
4. Na tela de configuração, ative a condição clicando em __Status__.
5. Em __Processar com o provedor__, selecione __MercadoPagoV2__.
6. (Opcional) Para utilizar um sistema antifraude, selecione a opção __Usar solução antifraude__.
7. (Opcional) Configure [condições especiais de pagamento](https://help.vtex.com/pt/docs/tutorials/condicoes-especiais).
8. Clique em `Salvar`.

> ℹ️ Para processar pagamentos feitos com o Pix, basta [cadastrar uma chave Pix no Mercado Pago](https://www.mercadopago.com.br/ferramentas-para-vender/aceitar-pix) após concluir a configuração do meio de pagamento.

Depois de seguir os passos indicados, o Mercado Pago Pro pode demorar até 10 minutos para aparecer no checkout da sua loja como uma opção de pagamento.
