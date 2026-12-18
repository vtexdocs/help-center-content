---
title: 'Por que os preços dos produtos da minha loja não foram enviados ao
  marketplace?'
id: 7LMjXNoYJXsgPyKFkk6I25
status: PUBLISHED
createdAt: 2024-09-13T18:09:21.855Z
updatedAt: 2026-12-09T12:00:00.000Z
publishedAt: 2024-11-08T18:33:24.038Z
firstPublishedAt: 2024-09-13T18:21:24.321Z
contentType: tutorial
productTeam: Channels
author: 2p7evLfTcDrhc5qtrzbLWD
slugEN: why-havent-my-product-prices-been-sent-to-the-marketplace
legacySlug: precos-dos-produtos-nao-foram-enviados-ao-marketplace
locale: pt
subcategoryId: 2LcLWCYaEm5qPmOuYUiKIS
domainFilters:
  - Marketplace
  - Preços
  - Integrações
symptomFilters:
  - Erro de sincronização
  - Configuração incorreta
---

O preço de um produto é enviado para o marketplace após dois processos: a [configuração de preços na loja do seller](/pt/docs/tracks/modulo-de-precos-visao-geral) e a catalogação de produtos. Se um desses processos citados não for executado, o preço do produto do seller não será disponibilizado no marketplace.

> ℹ️ O [VTEX Copilot](/pt/docs/tutorials/vtex-copilot-no-admin-vtex), no Admin VTEX, verifica o preço do SKU na política comercial usada pela integração: envie o ID do SKU e ele mostra se há preço configurado e quanto ele custa em cada política comercial.

## Solução

Para resolver o problema primeiro é necessário identificar qual dos processos apresenta erro e aplicar a correção necessária.

### Configuração do módulo de Preços

A [configuração do módulo de Preços](/pt/docs/tracks/modulo-de-precos-visao-geral) é o local onde o seller cria, edita e armazena os dados de preços dos SKUs vendidos em sua loja.

As mensagens de erro de integração estão disponíveis na Central de sincronização do Admin. Para acessar, vá em **Marketplace > Conexões > Central de sincronização** e clique na aba **Preço**.

Veja na tabela abaixo quais são as possíveis mensagens de erro referente à configuração dos preços e qual a ação necessária para corrigi-lo.

|Mensagem de erro|Significado|Ação requerida|
|--|--|--|
|Sale price cannot be updated to 29,99. Can not offer more then 70% off.|O seller não pode oferecer mais de 70% de oferta sobre o [preço-base](/pt/docs/tracks/preco-base-definicao-de-conceito) de um produto.| Alterar o preço da oferta para um valor que esteja dentro da porcentagem exigida pelo marketplace.|
|Verifique se este SKU possui preço cadastrado para esta política ou se o preço não expirou.|O preço do SKU não foi cadastrado na [política comercial](/pt/docs/tutorials/como-funciona-uma-politica-comercial) utilizada na integração com o marketplace ou expirou.| Cadastrar preço para o SKU na política comercial utilizada para integrar a loja ao marketplace.|

### Catalogação dos produtos

A catalogação dos produtos é o processo de ajustar cada produto enviado pelo seller com as categorias e marcas do marketplace. Esse processo é manual e realizado exclusivamente pelo marketplace.
Para saber se seu produto está passando por este processo, entre em contato com o marketplace.

Caso os produtos já estejam catalogados, é necessário reprocessar o envio dos preços dos produtos seguindo os passos a seguir:

1. No Admin VTEX, clique em **Marketplace > Conexões > Central de sincronização**.
2. Clique na aba **Preço**.
3. Localize o registro com status **Erro**.
4. Na linha do registro, clique no menu de ações.
5. Clique em **Reprocessar**.

Repita o processo para cada registro com o status **Erro**. Caso o erro persista, entre em contato com o time de [suporte VTEX](https://supporticket.vtex.com/support).