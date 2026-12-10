---
title: 'Migrar anúncios para o modelo de Família de Produtos no Mercado Livre'
createdAt: 2026-12-10T15:42:00.000Z
updatedAt: 2026-12-10T15:42:00.000Z
contentType: tutorial
productTeam: Channels
slugEN: migrating-offers-to-product-family-model-mercado-libre
locale: pt
subcategoryId: products-and-offers
---

O modelo de **Família de Produtos** do Mercado Livre permite configurar condições de venda individuais para cada SKU de um mesmo produto como preço, origem do estoque, tipo de frete e desconto. Nesse modelo, os anúncios são criados a partir do envio de SKUs, e o Mercado Livre agrupa automaticamente os SKUs com características semelhantes em uma **Família**.

> ℹ️ Este guia é para lojas já integradas à VTEX que desejam migrar anúncios existentes para o modelo de **Família de Produtos**. Se você já vendia no Mercado Livre antes de integrar com a VTEX e precisa fazer o de/para entre anúncios e SKUs por planilha e chamado de suporte, consulte [Migrar anúncios no Mercado Livre](/pt/docs/tutorials/migrar-anuncios-no-mercado-livre).

## Antes de começar

* A [integração com o Mercado Livre](/pt/docs/tutorials/mercado-livre) está disponível para Argentina, Brasil, Chile, Colômbia, Equador, México, Peru, Uruguai e Venezuela.
* Anúncios criados após a migração da conta já ficam disponíveis no novo modelo e não precisam ser incluídos na planilha.

## Enviar planilha de migração pelo card do conector

Para migrar anúncios já existentes para o modelo de Família de Produtos, siga os passos abaixo:

1. No Admin VTEX, acesse **Marketplace > Conexões > Marketplaces e integrações**.
2. Clique no card da integração do **Mercado Livre**.
3. Clique no botão `Enviar planilha`.
4. Clique no link `Baixe o template` para fazer o download do arquivo modelo.
5. Preencha a planilha com os IDs dos anúncios do Mercado Livre que você deseja migrar.
6. Faça o upload da planilha preenchida no card da integração.

## O que conferir depois do envio

Após o envio da planilha, todos os anúncios listados passam pela avaliação do Mercado Livre:

* **Anúncios elegíveis:** são migrados para o modelo de Família de Produtos. Os SKUs passam a ser agrupados automaticamente em uma Família de acordo com seus atributos (como tamanho e cor), permitindo condições de venda individuais por variação.
* **Anúncios não elegíveis:** são recusados na migração, mas continuam ativos e recebendo manutenção normalmente no modelo anterior.
* **Acompanhamento:** confira no painel do Mercado Livre e em **Marketplace > Mercado Livre > Gerenciamento de anúncios** no Admin VTEX se os anúncios elegíveis foram atualizados conforme esperado.

## Saiba mais

* [Novo modelo de anúncios no Mercado Livre](/pt/announcements/2025-06-30-novo-modelo-de-anuncios-no-mercado-livre)
* [Migrar anúncios no Mercado Livre](/pt/docs/tutorials/migrar-anuncios-no-mercado-livre)
* [Gerenciamento de Anúncios: moderação e qualidade dos anúncios do Mercado Livre](/pt/docs/tutorials/gerenciamento-de-anuncios-moderacao-e-qualidade-dos-anuncios-do-mercado)
