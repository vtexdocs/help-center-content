---
title: 'Intelligent Search - Visão geral'
id: 3qgT47zY08biLP3d5os3DG
status: PUBLISHED
createdAt: 2020-03-05T14:47:05.068Z
updatedAt: 2024-09-06T20:31:00.380Z
publishedAt: 2024-09-06T20:31:00.380Z
firstPublishedAt: 2020-03-05T19:53:38.701Z
contentType: trackArticle
productTeam: Marketing & Merchandising
slugEN: overview-intelligent-search
locale: pt
trackId: 19wrbB7nEQcmwzDPl1l4Cb
trackSlugEN: vtex-intelligent-search
order: 1
---

O Intelligent Search é uma ferramenta de busca inteligente nativa da VTEX, projetada para melhorar a experiência de compra no comércio digital. Ele apoia os clientes durante toda a jornada de compra, independentemente do canal utilizado (website, aplicativo móvel, conversacional, entre outros).

De forma simples e intuitiva, ele apresenta resultados relevantes desde a primeira interação do usuário com a loja, seja através da barra de busca, navegando pelas categorias, ou através das vitrines de produtos.

Nesta trilha, apresentamos as etapas necessárias para configurar e começar a utilizar o Intelligent Search em sua loja VTEX.

> ℹ️ Conheça todas as funcionalidades disponíveis e saiba mais sobre o comportamento da ferramenta em [Intelligent Search - Visão geral](/pt/docs/tutorials/intelligent-search-visao-geral).

## Requisitos

Antes de começar a utilizar o Intelligent Search, confira se sua loja atende aos requisitos a seguir:

* A loja precisa ter sido desenvolvida utilizando [Store Framework](https://developers.vtex.com/docs/guides/store-framework) ou [FastStore](https://developers.vtex.com/docs/guides/faststore), ou seja, é necessário utilizar uma versão do [Edition App](https://developers.vtex.com/docs/guides/vtex-io-documentation-edition-app) vtex.edition-store@3.x ou mais recente.

  > ℹ️ O requisito acima não se aplica a cenários de implementação headless, em que a tecnologia de frontend não é oferecida pela VTEX. Nesses casos, as impressões e cliques de busca precisam ser rastreados manualmente usando o Activity Flow. Para detalhes de implementação, consulte [Tracking search analytics events in headless web stores](https://developers.vtex.com/docs/guides/tracking-search-analytics-events-in-headless-web-stores) e [Tracking search analytics events in mobile apps](https://developers.vtex.com/docs/guides/tracking-search-analytics-events-in-mobile-apps).

  > ℹ️ A nova página de [Analytics](https://help.vtex.com/pt/docs/tutorials/analytics-da-busca) não é ativada automaticamente. Para ativá-la, abra um ticket com o [VTEX Support](https://help.vtex.com/pt/support). Os eventos rastreados via Activity Flow aparecem apenas nessa página.

* A loja deve ter [produtos e SKUs cadastrados no Catálogo](/pt/docs/tracks/cadastrar-produto) e ativos.

