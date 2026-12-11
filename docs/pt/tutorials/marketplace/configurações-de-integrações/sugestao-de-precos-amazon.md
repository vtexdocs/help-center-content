---
title: 'Sugestão de preços na integração com a Amazon'
id: 5cJ7w2kLQ9mNx3bR8pVzYd
status: PUBLISHED
createdAt: 2026-03-06T18:30:00.000Z
updatedAt: 2026-12-09T12:00:00.000Z
publishedAt: 2026-03-06T18:30:00.000Z
firstPublishedAt: 2026-03-06T18:30:00.000Z
contentType: tutorial
productTeam: Channels
author: 2p7evLfTcDrhc5qtrzbLWD
slugEN: amazon-price-suggestion
legacySlug: sugestao-de-precos-amazon
locale: pt
subcategoryId: 4uqMnZjwBO04uWgCom8QiA
---

A funcionalidade **Sugestão de preços** analisa informações de competitividade do SKU na Amazon, como preço atual, custo de frete e o preço do seller que está ganhando a buybox.

Com base nesses dados, o sistema gera uma sugestão de preço competitivo que pode ajudar o seller a avaliar se o SKU está bem posicionado em relação aos concorrentes.

ℹ️ A sugestão de preço é apenas uma referência de competitividade e não altera automaticamente o preço do SKU.

Com ela, o seller consegue visualizar, por SKU, o preço atual, a situação da buybox e uma referência de preço competitivo para apoiar ajustes.

## Acessando as sugestões

1. No Admin VTEX, acesse **Marketplace > Conexões > Central de sincronização**, na aba **Preço**.
2. Digite **suggestions** na barra de busca para filtrar os logs, ou filtre por **SKU ID**.
3. Clique no log desejado para visualizar os detalhes da sugestão.

Ao abrir um log de sugestão, o seller encontra as seguintes informações:

- **Preço atual:** preço atual do SKU, com indicação de se está ganhando ou perdendo a buybox.
- **Frete atual:** valor de frete considerado na análise.
- **Preço do ganhador da buybox:** valor de referência do concorrente.
- **Preço competitivo:** sugestão de preço para aumentar competitividade.

> ⚠️ O dado **Preço do ganhador da buybox** é exibido apenas quando você está perdendo a buybox.

Veja o exemplo na imagem abaixo:

![Exemplo de leitura de sugestão de preços Amazon](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/marketplace/configurações-de-integrações/sugestao-de-precos-amazon_1.png)
