---
title: 'Configurar pagamento com Addi'
id: 7FhMbT3hN2i5je74lqx6QI
status: PUBLISHED
createdAt: 2022-02-14T12:22:11.957Z
updatedAt: 2024-01-23T18:29:23.380Z
publishedAt: 2024-01-23T18:29:23.380Z
firstPublishedAt: 2022-02-14T15:04:37.219Z
contentType: tutorial
productTeam: Financial
author: 6DODK49lJPk3yvcoe6GB6g
slugEN: setting-up-payments-with-addi
legacySlug: configurar-pagamento-com-a-addi
locale: pt
subcategoryId: 3tDGibM2tqMyqIyukqmmMw
---

Na VTEX, é possível realizar a integração com o provedor de pagamentos Addi. Por meio deste provedor, sua loja pode realizar vendas a prazo sem cartão de crédito.

Para configurar Addi, siga os passos abaixo:

1. No Admin VTEX, acesse __Configurações da loja > Pagamentos > Provedores__, ou digite __Provedores__ na barra de busca no topo da página.
2. Na tela de provedores, clique no botão `Novo provedor`.
3. Digite o nome __Addi__ na barra de busca e clique sobre o nome do provedor.
4. Preencha os campos __Application Key__ e __Application Token__ com as informações da sua conta Addi.
5. Em __Country of Operation__, selecione o país onde o conector irá operar.
6. Caso deseje utilizar o [split de pagamento](/pt/docs/tutorials/split-de-pagamento) em sua loja, selecione a opção __Ativar split de recebíveis e enviar recebedores de pagamento__ e indique o __Responsável pelas tarifas de processamento de pagamentos__ e __Responsável pelos estornos__ (marketplace, sellers ou marketplaces e sellers).
7. Clique em __Salvar__.

## Configurar condição de pagamento

1. No Admin VTEX, acesse **Configurações da loja** > **Pagamentos** > **Configurações**, ou digite **Configurações** na barra de busca no topo da página.
2. Na aba __Condições de Pagamentos__, clique no botão __+__.
3. Selecione a condição de pagamento __Addi__.
4. Preencha o campo __Nome da regra__ com um nome de sua preferência para identificação.
5. Ative a condição no campo __Status__.
6. Se desejar utilizar um sistema antifraude, selecione a opção __Usar antifraude__.
7. Se desejar, você também pode [configurar condições especiais de pagamento](/pt/docs/tutorials/condicoes-especiais?&utm_source=autocomplete#).
8. Clique em __Salvar__.

Depois de seguir os passos indicados, o conector Addi pode demorar até 10 minutos para aparecer no checkout da sua loja como uma opção de pagamento. 
