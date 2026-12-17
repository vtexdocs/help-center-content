---
title: 'Intelligent Search: Busca semântica agora disponível para catálogos com mais de 200 mil SKUs'
createdAt: 2026-11-25T12:00:00.000Z
updatedAt: 2026-11-25T12:00:00.000Z
contentType: updates
productTeam: Intelligent Search
slugEN: 2026-11-25-intelligent-search-semantic-search-now-available-to-catalogs-over-200k-skus
locale: pt
announcementSynopsisPT: 'A Busca semântica do Intelligent Search agora dá suporte a catálogos com mais de 200 mil SKUs. Ela combina busca lexical com modelos semânticos para entender o que o comprador procura.'
tags:
  - Nova funcionalidade
  - Intelligent Search
---

# Intelligent Search: Busca semântica agora disponível para catálogos com mais de 200 mil SKUs

A [Busca semântica](https://help.vtex.com/pt/docs/tutorials/intelligent-search-busca-semantica) do [Intelligent Search](https://help.vtex.com/pt/docs/tutorials/intelligent-search-visao-geral) agora está disponível para todas as contas com catálogos com mais de 200 mil SKUs. Ela combina a busca lexical com modelos semânticos para entender a intenção do comprador, inclusive quando a consulta não usa os mesmos termos do catálogo.

Na prática, a loja passa a mostrar resultados mais relevantes para buscas em linguagem natural, perguntas completas ou termos genéricos. O efeito é mais visível em catálogos grandes e em produtos com descrições mais subjetivas.

## O que mudou?

A Busca semântica passou a oferecer suporte a catálogos com mais de 200 mil SKUs. Ela pode ser ativada em minutos mediante a contratação do [VTEX Discovery](https://www.vtex.com/en-us/products/discovery), no plano Discovery Pro ou acima.

Também introduzimos um novo recurso na Busca semântica: o [Purchase Signal Reranking (PSR)](https://help.vtex.com/pt/docs/tutorials/intelligent-search-busca-semantica) usa os termos de busca que mais geraram pedidos para cada produto e alimenta a Busca semântica com essa informação. Já está ativo em todas as lojas com Busca semântica, sem necessidade de configuração. Para o funcionamento do PSR, é necessário enviar os eventos de busca ao [Activity Flow](https://developers.vtex.com/docs/guides/activity-flow).

## O que precisa ser feito?

A ativação pode ser feita em minutos, como parte da configuração inicial do [VTEX Discovery](https://www.vtex.com/en-us/products/discovery). É necessário cumprir os requisitos a seguir:

* Usar o [Intelligent Search](https://help.vtex.com/pt/docs/tutorials/intelligent-search-visao-geral).
* Ter um catálogo com mais de 200 mil SKUs cadastrados.
* Enviar os eventos de busca ao [Activity Flow](https://developers.vtex.com/docs/guides/activity-flow). Sem isso, o PSR não influencia os resultados.
* Contratar o [VTEX Discovery](https://www.vtex.com/en-us/products/discovery), a partir do plano Discovery Pro. Taxas adicionais se aplicam.

### Como testar a Busca semântica

Antes de ativar, é possível comparar a busca semântica com a busca atual. O método depende da arquitetura da loja:

* **Lojas Store Framework:** abra um chamado para o [Suporte](https://help.vtex.com/pt/support) e solicite a criação de um workspace de testes e um teste A/B para comparar os resultados com e sem a Busca semântica.
* **Lojas Headless ou FastStore:** adicione o parâmetro `semanticRatio` à chamada da [API do Intelligent Search](https://developers.vtex.com/docs/api-reference/intelligent-search-api-v1#get-/product-search/-facets), sem alterar a configuração da loja. Os valores vão de `0` a `1`: `0` usa apenas a busca lexical (padrão) e `1` usa apenas a semântica.

É possível ativar a Busca semântica diretamente no ambiente de produção. Para isso, solicite ao [Suporte](https://help.vtex.com/pt/support) a ativação da Busca semântica para todas as chamadas da API. Essa mudança vale para todos os clientes da loja, então não é recomendada para testes.

Para mais detalhes, acesse [Busca semântica](https://help.vtex.com/pt/docs/tutorials/intelligent-search-busca-semantica).
