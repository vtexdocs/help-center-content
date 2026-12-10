---
title: 'Bid Monitor (competitividade de lances)'
createdAt: 2026-11-25T00:00:00.000Z
updatedAt: 2026-12-09T17:39:11.525Z
contentType: tutorial
productTeam: Others
slugEN: bid-monitor-bid-competitiveness
locale: pt
---

**Bid Monitor** é o indicador de competitividade do [VTEX Ads](https://help.vtex.com/pt/docs/tracks/vtex-ads-primeiros-passos) que mostra, no painel Admin do **VTEX Ads**, se o lance de um anúncio está bem posicionado em relação à concorrência. O indicador é um anel exibido ao lado do valor do CPC (custo por clique) ou do CPM (custo por mil impressões). Quando o lance pode ficar mais competitivo, o **Bid Monitor** também exibe uma sugestão de valor, que o anunciante aplica dentro da campanha, conforme descrito em [Passo a passo](#passo-a-passo).

O **Bid Monitor** está disponível tanto em campanhas 1:1 quanto em campanhas de Network.

O indicador está disponível para os dois perfis que operam campanhas no **VTEX Ads**:

- **Anunciante:** vê o anel e a sugestão de valor, e pode aplicar a sugestão dentro da campanha.
- **Publisher:** vê o mesmo anel e a mesma sugestão nos anúncios que publica, tanto em campanhas 1:1 quanto em campanhas de Network, em modo somente leitura, sem a opção `Aplicar`.

## Onde o indicador aparece

Para ver o indicador, faça login no painel Admin do **VTEX Ads** e clique na aba **Anúncios**. O anel aparece ao lado do valor na coluna **CPC** ou **CPM** em dois lugares:

- **Lista de anúncios:** na aba **Anúncios**, a sugestão de valor aparece abaixo do lance, mas é apenas informativa. Ao passar o mouse sobre ela, um texto indica que é preciso acessar a campanha para alterar o lance.
- **Tabela de anúncios da campanha:** ao clicar em `Ver campanha`, a sugestão aparece abaixo do lance e pode ser clicada para alterar o valor.

> ⚠️ **Lacuna de conteúdo:** se, em campanhas de Network, o anel e a sugestão aparecem exatamente nesses mesmos locais (Lista de anúncios e tabela de anúncios da campanha). Fonte esperada: doc de produto com detalhamento de telas para campanhas de Network, ou especificação de UI. Indisponível porque: o doc de produto afirma apenas que a experiência é a mesma, sem detalhar as telas por tipo de campanha.

## Como funciona

Para cada anúncio, o **VTEX Ads** compara o CPC ou o CPM atual com o que outros anunciantes pagam por posições parecidas, ou seja: mesma categoria de produto e mesmo tipo de anúncio. Em campanhas 1:1, a comparação também considera o mesmo publisher. Dessa comparação resultam dois elementos:

- **Nível de competitividade:** anel com cor e preenchimento que mostra o quão competitivo o lance está naquele momento.
- **Sugestão de valor:** exibida quando o lance atual pode ficar mais competitivo. Na **Lista de anúncios**, a sugestão é apenas informativa. O anunciante aplica a sugestão na tela da campanha.

A comparação usa a categoria do produto anunciado, não a da campanha, e considera o nível mais específico da hierarquia de categorias que tenha dados suficientes. Quando não há concorrência suficiente em uma categoria mais específica, a comparação passa a usar a categoria acima dela.

Em campanhas de Network, a comparação considera apenas os publishers da rede em que a campanha está veiculando: se a campanha roda em dois publishers, somente esses dois entram na comparação. Publishers com mais leilões disputados têm mais peso no resultado, porque é onde a campanha mais compete na prática, e publishers com volume muito baixo de leilões não entram no cálculo, para que não distorçam a sugestão. O resultado é um único indicador e uma única sugestão para a campanha, calculados com base nos leilões dos quais ela participou nos últimos 14 dias.

Por isso, o nível de um anúncio pode mudar sem que você altere o lance: se os concorrentes ajustarem os lances deles, ou se o volume de concorrência da categoria mudar, a posição relativa do seu anúncio também muda. O indicador é sempre uma fotografia do momento.

> ℹ️ O indicador é uma referência de mercado, não uma garantia. Ele reflete a posição do lance em relação à concorrência, mas o resultado do leilão de anúncios também depende da qualidade e da relevância do anúncio, não só do valor do lance.

## Níveis de competitividade

O **Bid Monitor** classifica o lance em quatro níveis, indicados pela cor e pelo preenchimento do anel:

| Nível                 | Indicador        | O que significa                                                                                                 |
| :-------------------- | :--------------- | :-------------------------------------------------------------------------------------------------------------- |
| **Lance forte**       | Verde (completo) | O lance já está entre os mais competitivos da categoria. Nenhuma sugestão é exibida.                            |
| **Lance razoável**    | Verde (parcial)  | O lance está acima da média da categoria. Há espaço para melhorar, mas a situação não é crítica.                |
| **Lance fraco**       | Laranja          | O lance está abaixo da maioria dos concorrentes da categoria. Uma sugestão de valor mais competitivo é exibida. |
| **Lance muito fraco** | Vermelho         | O lance está bem abaixo do mercado. Uma sugestão de valor mais competitivo é exibida.                           |

## Quando o indicador não aparece

O anel não é exibido nos seguintes casos:

- **Campanha com estratégia automática por objetivo:** quando o sistema controla o CPC ou CPM automaticamente, a célula exibe um traço no lugar do indicador, porque uma sugestão de valor fixo não se aplica a um lance dinâmico.
- **Dados insuficientes para comparação:** a regra vale tanto para campanhas 1:1 quanto para campanhas de Network. Em campanhas 1:1, quando há concorrência insuficiente no mesmo publisher, na mesma categoria de produto e no mesmo tipo de anúncio, apenas o valor do lance é exibido. Em campanhas de Network, a mesma regra se aplica considerando os publishers da campanha: se, entre eles, não houver base de comparação suficiente, o Bid Monitor não exibe sugestão. Em ambos os casos, o anel passa a aparecer conforme a concorrência aumenta.

  > ⚠️ **Lacuna de conteúdo:** o limite exato de concorrência necessário para calcular o indicador. A versão anterior deste artigo falava em menos de duas campanhas concorrentes, e o doc de produto fala em menos de dois anunciantes. Fonte esperada: especificação técnica de produto que resolva a divergência entre os dois critérios. Indisponível porque: a fonte consolidada lista essa divergência como pergunta em aberto, sem indicar qual critério prevalece.

- **Funcionalidade ainda não habilitada para o publisher:**

  > ⚠️ **Lacuna de conteúdo:** se, no lançamento da expansão para campanhas de Network, o Bid Monitor fica disponível de uma vez para todas as campanhas de Network ou é ativado aos poucos, publisher por publisher. Fonte esperada: plano de rollout de engenharia ou confirmação de produto. Indisponível porque: a fonte consolidada cita uma tarefa de engenharia aberta sobre rollout gradual com flag, sem resolver essa definição.

- **Anúncio pausado ou em rascunho:** o indicador não é exibido para anúncios que não estão ativos.

  > ⚠️ **Lacuna de conteúdo:** se essa regra continua válida depois da expansão do Bid Monitor para campanhas de Network. Fonte esperada: confirmação de produto sobre o comportamento do indicador para anúncios pausados ou em rascunho em campanhas de Network. Indisponível porque: a fonte consolidada não traz essa confirmação e lista o ponto como pergunta em aberto.

## Passo a passo

O anunciante aplica a sugestão de valor dentro da campanha, pelo editor de lance. Para isso, siga os passos abaixo:

1. Faça login no painel Admin do **VTEX Ads**.
2. Clique na aba **Anúncios**.
3. Na **Lista de anúncios**, localize o anúncio com uma sugestão de valor abaixo do CPC ou CPM.
4. Clique no nome da campanha.
5. Na tabela de anúncios da campanha, clique na sugestão abaixo do valor do lance.
6. No editor de lance, que abre com o valor sugerido preenchido, confira o valor ou edite-o, se necessário.
7. Clique em `Aplicar`.

O CPC ou CPM do anúncio é atualizado com o valor confirmado. Para fechar o editor sem alterar o lance, clique em `Cancelar`.

> ℹ️ O CPC ou CPM é atualizado na hora, mas o anel de competitividade só é recalculado na próxima vez que a lista de anúncios é carregada.

Publishers veem a sugestão de valor, mas não têm a opção `Aplicar`.

## Desfazer uma sugestão aplicada

O **Bid Monitor** não tem um botão para desfazer uma sugestão aplicada. Para voltar ao lance anterior, clique no ícone de lápis ao lado do valor do CPC ou CPM na tabela de anúncios da campanha e edite o lance manualmente.

## Bid Monitor e **percentual de impressões**

O **Bid Monitor** e as métricas de **[percentual de impressões](https://help.vtex.com/pt/docs/tutorials/metricas-e-atribuicao-do-vtex-ads#metricas-de-percentual-de-impressoes)** medem coisas diferentes e, juntos, ajudam a decidir o que ajustar em um anúncio:

- **Bid Monitor:** mostra como o lance está em relação à referência da categoria e sugere um lance mais competitivo. É uma ferramenta para melhorar a posição do anúncio na sua categoria.
- **Percentual de impressões:** mede quanto do total de oportunidades de leilão o anúncio capturou, e quanto foi perdido por classificação ou por orçamento. Considera todas as categorias em que o anúncio disputa e fatores além do lance.

A classificação no leilão depende do lance e da qualidade do anúncio. Por isso, a leitura combinada dos dois indicadores aponta para ações diferentes:

| Cenário                                                                                                                                                                                                                    | O que está acontecendo                                                                                                                                                                                                        | O que fazer                                                                                                                                     |
| :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------- |
| **Lance forte** ou **Lance razoável** e **[percentual de impressões perdidas (por classificação)](https://help.vtex.com/pt/docs/tutorials/metricas-e-atribuicao-do-vtex-ads#metricas-de-percentual-de-impressoes)** baixo. | O lance está competitivo na categoria e o anúncio ganha a maioria dos leilões que disputa.                                                                                                                                    | Manter o lance. Se o nível mudar para **Lance fraco** ou **Lance muito fraco**, aplique a nova sugestão para acompanhar as mudanças do mercado. |
| **Lance fraco** ou **Lance muito fraco** e **percentual de impressões perdidas (por classificação)** alto.                                                                                                                | O lance está abaixo da maioria dos concorrentes da categoria. O anúncio disputa muitos leilões, mas perde para concorrentes com lances maiores.                                                                               | Aplicar a sugestão do **Bid Monitor**. Um lance mais competitivo ajuda a ganhar parte dos leilões perdidos.                                     |
| **Lance forte** e **percentual de impressões perdidas (por classificação)** alto                                                                                                                                           | O lance está entre os mais competitivos da categoria, mas o anúncio perde muitos leilões. A classificação do leilão também considera a qualidade e a relevância do anúncio, como taxa de cliques, taxa de conversão e imagem. | Melhorar a qualidade do anúncio (imagem, descrição, categoria e precificação). Aumentar o lance não resolve quando o problema é relevância.     |

> ℹ️ Para saber como as métricas de **percentual de impressões** são calculadas e onde encontrá-las, consulte **[Métricas de percentual de impressões](https://help.vtex.com/pt/docs/tutorials/metricas-e-atribuicao-do-vtex-ads#metricas-de-percentual-de-impressoes)**.
