---
title: 'Métricas de novos compradores da marca (NCM) no VTEX Ads'
createdAt: 2026-09-10T00:00:00.000Z
updatedAt: 2026-12-10T00:00:00.000Z
contentType: tutorial
productTeam: Ads
slugEN: vtex-ads-new-to-brand-metrics
locale: pt
---

As métricas de novos compradores da marca (NCM) mostram quantos dos compradores atribuídos às suas campanhas no [**VTEX Ads**](/pt/docs/tracks/retail-media) compraram produtos da sua marca pela primeira vez, e quanta receita esses compradores geraram. Elas ajudam a separar o que é aquisição de novos compradores do que é recompra de quem já conhecia a marca.

Este artigo explica o que cada métrica de NCM mede, como funcionam a janela de lookback e a janela de medição de 30 dias, em quais abas do dashboard as métricas aparecem e como interpretar os resultados.

> ⚠️ As métricas de NCM estão em beta aberto. Para habilitá-las na sua conta, entre em contato com o time do **VTEX Ads**. As métricas ficam disponíveis a partir da data em que são habilitadas na sua conta, e não há dados de NCM para períodos anteriores a essa data. As métricas de NCM são exclusivas de contas de anunciante. Contas de publisher não têm acesso a essas métricas.

> ℹ️ Nenhum dado de NCM existe antes do mapeamento entre produtos e marcas. Antes de consultar as métricas, conclua o processo descrito em [Mapear produtos e marcas no catálogo do VTEX Ads](/pt/docs/tutorials/mapear-produtos-e-marcas-no-catalogo-do-vtex-ads).



## O que é um novo comprador da marca

Um comprador é classificado como novo comprador da marca (NCM) quando não realizou nenhuma compra de produtos daquela marca dentro da [janela de lookback](#janela-de-lookback) anterior à compra. A janela de lookback é o período de histórico de compras consultado nessa classificação.

A classificação segue estas regras:

- **Cálculo por marca:** o mesmo comprador pode ser novo para uma marca e recorrente para outra.
- **Histórico considerado:** em campanhas com um único publisher, o histórico considerado é o desse publisher. Em campanhas da [**VTEX Ads Network**](/pt/docs/tutorials/modelos-de-campanha-e-papeis-no-vtex-ads), é o dos publishers em que a campanha rodou.
- **Atribuição last touch:** a conversão considerada na classificação é a atribuída por [last touch](/pt/docs/tutorials/metricas-e-atribuicao-do-vtex-ads#prioridade-de-atribuicao-last-touch).
- **Atualização diária:** as métricas não são calculadas em tempo real, mas atualizadas uma vez por dia.

> ℹ️ Em inglês e em espanhol, a interface usa **New to Brand (NTB)**. Em português, usa **NCM**. Os dois nomes se referem ao mesmo conceito, e o rótulo exibido depende do idioma configurado na sua conta.



## As quatro métricas de NCM

A tabela a seguir descreve o que cada métrica de NCM mede e como é calculada:


| Métrica                  | O que mede                                                                                                 | Fórmula                                                |
| ------------------------ | ---------------------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| **NCM Mensal**           | Número de compradores únicos atribuídos à campanha que compraram produtos daquela marca pela primeira vez. | -                                                      |
| **% NCM Mensal**         | Proporção de novos compradores da marca sobre o total de compradores atribuídos à campanha.                | `(NCM Mensal / Total de compradores atribuídos) × 100` |
| **Receita NCM Mensal**   | Receita total gerada pelos novos compradores da marca atribuídos à campanha.                               | -                                                      |
| **% Receita NCM Mensal** | Proporção da receita atribuída que veio de novos compradores da marca.                                     | `(Receita NCM Mensal / Receita total atribuída) × 100` |

Nos nomes das métricas, **Mensal** se refere à [janela de medição de 30 dias](#janela-de-medicao-de-30-dias), e não ao mês do calendário.




## Janela de lookback

A janela de lookback é o período de histórico de compras que a plataforma consulta para decidir se um comprador é novo para a marca. Se o comprador não comprou aquela marca em nenhum momento dentro da janela, ele é contado como NCM.

Você pode escolher entre três janelas, de acordo com a frequência de compra da sua categoria:


| Janela de lookback | Recomendada para                            |
| ------------------ | ------------------------------------------- |
| 3 meses            | Categorias de alta frequência de compra.    |
| 6 meses            | Categorias de frequência intermediária.     |
| 12 meses           | Categorias de baixa frequência ou sazonais. |


Não existem janelas de lookback menores que três meses. A janela padrão é a de 12 meses. A janela selecionada vale para as abas **Publishers**, **Campanhas** e **Anúncios**.

Quanto maior a janela, mais rigoroso é o critério: uma janela de 12 meses exige um ano sem compras da marca para que o comprador seja considerado novo. Por isso, quanto maior a janela, menor o **% NCM Mensal** para os mesmos compradores. Compare percentuais apenas quando eles usam a mesma janela de lookback.

### Como alterar a janela de lookback

Nas tabelas das abas **Publishers**, **Campanhas** e **Anúncios**, o indicador `Lookback NCM` mostra a janela em uso, por exemplo `Lookback NCM: 12 meses`. Para alterá-la, siga estes passos:

1. Na tabela de uma dessas abas, clique no indicador `Lookback NCM`.
2. No modal que se abre, selecione uma das três opções disponíveis.

A alteração pode ser feita a qualquer momento.

## Janela de medição de 30 dias

As quatro métricas de NCM são calculadas sobre uma janela fixa de 30 dias que termina na data final selecionada no dashboard, independentemente da data inicial.

Do seletor de datas, as métricas de NCM usam apenas a data final. Alterar a data inicial não muda essas métricas. Alterar a data final desloca a janela de 30 dias e pode mudá-las.

Por isso, o **% NCM Mensal** não é calculado sobre o número de **Conversões** exibido na tela. As métricas **Conversões** e **NCM Mensal** usam bases de cálculo diferentes:

- **Conversões:** conversões atribuídas dentro do período filtrado no dashboard. Se o filtro selecionado é de sete dias, as conversões refletem esses sete dias. Os prazos de atribuição de cada formato estão descritos em [Janela de atribuição](/pt/docs/tutorials/metricas-e-atribuicao-do-vtex-ads#janela-de-atribuicao).
- **NCM Mensal:** dos compradores com compra atribuída na janela de 30 dias que termina na data final selecionada, quantos não compraram a marca dentro da janela de lookback.

### Por que o NCM Mensal pode ser maior que as Conversões

Como o **NCM Mensal** pode enxergar uma janela maior que o período filtrado, ele pode contar compradores que converteram antes do início desse período. Veja um exemplo com o período 21/08 a 27/08 selecionado no dashboard, ou seja, sete dias. Suponha que cada comprador fez uma única compra e que todas as conversões do período vieram de novos compradores da marca:


| Métrica na linha da campanha | Valor exibido | Período de cálculo              |
| ---------------------------- | ------------- | ------------------------------- |
| **Conversões**               | 6             | 21/08 a 27/08 (filtro aplicado) |
| **NCM Mensal**               | 12            | 29/07 a 27/08 (30 dias fixos)   |


Nos 30 dias que o **NCM Mensal** considera, 12 compradores compraram a marca pela primeira vez, todos com uma compra atribuída à campanha. Seis deles compraram entre 21/08 e 27/08, e são essas seis compras que aparecem em **Conversões**. Os outros seis compraram entre 29/07 e 20/08, dentro da janela de 30 dias do **NCM Mensal**, mas fora do período filtrado.

Esse comportamento é esperado e não indica erro nos relatórios.

Além da diferença de janela, as duas métricas contam coisas diferentes: **Conversões** conta compras, e o **NCM Mensal** conta compradores únicos. Por isso, o **NCM Mensal** não é um subconjunto das **Conversões**.

> ℹ️ **Recomendação de análise:** para comparar o **NCM Mensal** com o total de **Conversões**, selecione um período de 30 dias no dashboard. Nesse caso, as bases de cálculo das duas métricas se aproximam, os números ficam mais comparáveis e o **NCM Mensal**, em geral, não supera as **Conversões**. Como cada valor cobre 30 dias, o **NCM Mensal** é mais útil para leituras mensais do que para acompanhamento diário.



## Disponibilidade por aba do dashboard

As métricas de NCM aparecem nas abas **Publishers**, **Campanhas** e **Anúncios**, como cards opcionais e como colunas das tabelas. Para exibir os cards, ative-os no seletor de cards.

Na aba **Publishers**, os cards de NCM aparecem em duas versões: **Todas as origens**, que considera todas as compras da marca, e **Via campanhas**, que considera apenas as compras atribuídas aos anúncios. Nas abas **Campanhas** e **Anúncios**, os cards mostram apenas a versão **Via campanhas**.

A tabela a seguir mostra o que cada aba exibe:


| Aba            | Cards de NCM                             | Linhas da tabela                                                        |
| -------------- | ---------------------------------------- | ----------------------------------------------------------------------- |
| **Publishers** | **Todas as origens** e **Via campanhas** | Uma linha por publisher e a linha da **VTEX Ads Network**.              |
| **Campanhas**  | **Via campanhas**                        | Uma linha por campanha, incluindo as campanhas da **VTEX Ads Network**. |
| **Anúncios**   | **Via campanhas**                        | Uma linha por anúncio.                                                  |


A linha de um publisher considera as campanhas veiculadas diretamente nesse publisher. As campanhas da **VTEX Ads Network** ficam na linha da **VTEX Ads Network**.

Ao ler os valores, considere estes pontos:

- A versão **Todas as origens** inclui compras orgânicas e de campanhas. Por isso, o valor pode ser maior que o da versão **Via campanhas**.
- O valor do card conta cada comprador uma única vez entre os publishers e não é a soma da lista de publishers.
- As linhas de publishers, campanhas ou anúncios não devem ser somadas para obter um total.

Nas abas em que estão disponíveis, as quatro colunas exibidas são **NCM Mensal**, **% NCM Mensal**, **Receita NCM Mensal** e **% Receita NCM Mensal**. O gráfico de série temporal também oferece **NCM Mensal** e **Receita NCM Mensal** como opções no seletor de métricas, o que permite acompanhar a variação das métricas ao longo do tempo. Cada ponto diário do gráfico mostra o valor da janela de 30 dias que termina naquele dia, e não os compradores daquele dia.

## Dados indisponíveis nas colunas de NCM

Nas colunas de métricas de NCM, um traço (-) indica dado indisponível, e não erro. O dashboard do **VTEX Ads** pode exibir um traço nos seguintes casos:

- A campanha não tem produtos vinculados a uma marca.
- A campanha não estava ativa na [janela de medição de 30 dias](#janela-de-medicao-de-30-dias).
- O dado ainda está em processamento.

Nos cards, o traço também aparece quando há uma busca ativa por publisher, seller ou tag.

Se a campanha tem produtos vinculados a uma marca e estava ativa na janela de medição de 30 dias, o traço indica que o dado ainda está em processamento. Nesse caso, aguarde o próximo ciclo de atualização diária.

## Campanhas multimarca

Para uma leitura mais limpa do NCM por marca, crie campanhas separadas por marca. Não é necessário pausar o que já está em veiculação: a mudança vale para os próximos ciclos de campanha.

## Atualização dos dados

As métricas de NCM são atualizadas uma vez por dia, com os dados do dia anterior. Elas não são atualizadas em tempo real.

Alterações em marcas e produtos passam a valer no cálculo diário seguinte. Nas linhas de campanhas e de anúncios e nos valores **Via campanhas**, as alterações aparecem desde que o produto esteja em alguma campanha ativa. Nessas linhas e nesses valores, produtos vinculados a uma marca, mas fora de campanhas ativas, não geram métricas de NCM.

## Saiba mais

- [Mapear produtos e marcas no catálogo do VTEX Ads](/pt/docs/tutorials/mapear-produtos-e-marcas-no-catalogo-do-vtex-ads)
- [Métricas e atribuição do VTEX Ads](/pt/docs/tutorials/metricas-e-atribuicao-do-vtex-ads)
- [Glossário de Retail Media](/pt/docs/tracks/glossario-de-retail-media)

