---
title: 'Configurar pagamento com PicPay'
id: 5jd6wgPCaWm8IcguyCyaY2
status: PUBLISHED
createdAt: 2018-03-13T15:53:25.279Z
updatedAt: 2024-01-23T21:16:28.952Z
publishedAt: 2024-01-23T21:16:28.952Z
firstPublishedAt: 2018-03-13T19:36:37.769Z
contentType: tutorial
productTeam: Financial
author: 245tA425AIeioKAk2eaiwS
slugEN: setting-up-payments-with-picpay
legacySlug: configurar-pagamento-com-picpay
locale: pt
subcategoryId: 3tDGibM2tqMyqIyukqmmMw
---

O PicPay é uma [carteira digital](/pt/docs/tutorials/o-que-e-uma-carteira-digital-e-wallet) que permite a transferência de valores entre usuários, incluindo estabelecimentos comerciais. Seu cliente escolhe pagar com ela e recebe um código para escanear usando o aplicativo para smartphones.

Para configurar PicPay, siga os passos abaixo:

1. No Admin VTEX, acesse **Configurações da loja > Pagamentos > Provedores**, ou digite **Provedores** na barra de busca no topo da página.
2. Na tela de provedores, clique no botão `Novo provedor`.
3. Digite o nome **PicPay** na barra de busca e clique sobre o nome do provedor.
4. Preencha os campos **Chave de aplicação** e **Token de aplicação** com as informações da sua conta **PicPay**.
5. Caso deseje utilizar o [split de pagamento](/pt/docs/tutorials/split-de-pagamento) em sua loja, selecione a opção **Ativar split de recebíveis e enviar recebedores de pagamento** e indique o **Responsável pelas tarifas de processamento de pagamentos** e **Responsável pelos estornos** (marketplace, sellers ou marketplaces e sellers).
6. Clique em `Salvar`.

## Configurar condição de pagamento PicPay

1. Já dentro das __Configurações__ do módulo Pagamentos, clique na aba __Condições de pagamento__.
2. Clique no botão __+__.
3. Selecione o meio de pagamento __PicPay__.
4. Clique no botão __Status__ para ativar essa condição de pagamento.
5. Se houver um antifraude configurado na sua loja, você pode ativá-lo para essa condição de pagamento marcando a caixa __Usar Antifraude__.
6. Escolha se os pagamentos vão ser à vista ou parcelados.
7. Você também pode configurar [condições especiais de pagamento](/pt/docs/tutorials/condicoes-especiais).
8. Clique em __Salvar__.

Depois de seguir os passos indicados, a PicPay vai aparecer no checkout da sua loja como uma opção de pagamento. Depois de clicar em __Finalizar Compra__, um código será exibido para que seu cliente escaneie com o aplicativo de celular e efetue o pagamento.
