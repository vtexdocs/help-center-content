---
title: 'Métricas e atribuição do VTEX Ads'
createdAt: '2026-07-01T10:00:00.000Z'
updatedAt: '2026-12-17T00:00:00.000Z'
contentType: tutorial
productTeam: Others
slugEN: vtex-ads-metrics-and-attribution
locale: pt
---

O [VTEX Ads](/pt/docs/tracks/retail-media) oferece um conjunto de métricas para ajudar anunciantes, publishers e agências de marketing a medir o desempenho das campanhas e o retorno sobre o investimento em publicidade. As métricas estão disponíveis em todos os dashboards do VTEX Ads como **cards de métricas** no topo de cada tela e como **colunas** nas tabelas correspondentes.

Este artigo descreve as métricas disponíveis e o modelo de atribuição que determina como a plataforma credita conversões aos anúncios.

> ℹ️ Para terminologia mais ampla de retail media, consulte o [Glossário de Retail Media](/pt/docs/tracks/glossario-de-retail-media).

## Métricas de desempenho

As métricas a seguir descrevem o volume, a eficiência e o resultado direto das campanhas.

### Métricas base


| Métrica                            | O que mede                                                                                                                                                                                | Fórmula                      |
| ---------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------- |
| **Impressões**                     | Número de vezes que o anúncio foi exibido na tela do usuário, independentemente de *viewability*.                                                                                         | -                            |
| **Cliques**                        | Número de cliques no anúncio.                                                                                                                                                             | -                            |
| **Visualizações**                  | Número de visualizações efetivas do anúncio (impressões que atenderam aos critérios de *viewability*).                                                                                    | -                            |
| **CTR** (Click-through rate)       | Taxa de cliques. Mede o engajamento do anúncio em relação ao volume de exibições.                                                                                                         | (Cliques / Impressões) × 100 |
| **Custo**                          | Investimento total em anúncios no período. Rótulo exibido para o público de anunciantes. O publisher vê o mesmo valor como **Receita com anúncios**.                                      | -                            |
| **Receita com anúncios**           | Valor total recebido pelo publisher com a veiculação de anúncios no período. Rótulo exibido para o público de publishers. Refere-se ao mesmo valor que o **Custo** visto pelo anunciante. | -                            |
| **CPM** (Custo por mil impressões) | Custo médio por 1.000 impressões.                                                                                                                                                         | (Custo / Impressões) × 1.000 |

> ℹ️ Em campanhas de formatos cobrados por **CPM** (banner, banner em vídeo, marcas patrocinadas e Story), o total reportado de **Visualizações** pode superar o de **Impressões** ao atingir o **teto diário de orçamento**. Esse comportamento é esperado e não indica erro nos relatórios.
>
> A definição de **Visualizações** na tabela acima continua válida: são impressões que atenderam aos critérios de *viewability*. Em condições normais, representam um subconjunto das impressões.
>
> Sob cobrança por CPM, a contagem de **Impressões** é validada em relação ao orçamento, pois impacta diretamente o gasto da campanha, e é interrompida ao atingir o teto diário. A contagem de **Visualizações** não passa pela mesma validação e pode continuar sendo registrada mesmo após essa interrupção. Quanto mais próxima a campanha estiver do teto, maior tende a ser a diferença entre as métricas. Esse comportamento não se aplica a **produtos patrocinados**, que usam outro modelo de cobrança.

### Métricas e cobrança de anúncios Story

Nos **anúncios Story**, o **VTEX Ads** cobra apenas pelas **impressões**, com base no **CPM** (custo por mil impressões). A plataforma registra **visualizações** e **cliques**, mas não cobra por eles.

As regras a seguir definem como a plataforma contabiliza cada métrica nesse formato:

- **Impressões:** cada card do carrossel gera uma impressão quando pelo menos 30% da sua área fica visível na tela. Carregar o carrossel não gera impressões para todos os cards. Na mesma sessão, o **VTEX Ads** contabiliza apenas uma impressão por anúncio em um intervalo de cinco minutos.
- **Visualizações:** o vídeo deve ser reproduzido no card ou no player por dois segundos contínuos, com pelo menos 50% do vídeo visível na tela e a página em primeiro plano durante todo o período. A capa estática e o vídeo pausado não contam como visualização.
- **Cliques:** apenas a primeira interação com o conteúdo do **Story** conta como clique. Isso inclui selecionar o card, o produto, o botão de chamada para ação, o vídeo, o botão de reprodução ou o de som. Os controles para voltar ao **Story** anterior, avançar para o próximo, expandir ou fechar o player não contam como clique. A métrica não distingue os tipos de interação.

A integração de conversões que a loja já utiliza continua enviando as **conversões** ao **VTEX Ads**.

### Conversões e receita


| Métrica                              | O que mede                                                                                                                                                        | Fórmula                 |
| ------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------- |
| **Conversões**                       | Número total de conversões atribuídas ao anúncio (clique + visualização), aplicando a prioridade Clique > Visualização. Cada conversão é atribuída uma única vez. | -                       |
| **Conversões (clique)**              | Número de conversões atribuídas exclusivamente por clique.                                                                                                        | -                       |
| **Vendas**                           | Valor monetário total das vendas atribuídas ao anúncio.                                                                                                           | -                       |
| **Receita**                          | Receita total atribuída diretamente ao anúncio. Considera as vendas dos produtos anunciados, sem incluir vendas assistidas.                                             | -                       |
| **ACOS** (Advertising Cost of Sales) | Proporção da receita gasta com publicidade. Quanto menor o ACOS, mais eficiente a campanha.                                                                       | (Custo / Receita) × 100 |


### Taxa de conversão


| Métrica                          | O que mede                                                                                                                                      | Fórmula                                 |
| -------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------- |
| **Taxa de conversão**            | Eficiência de conversão do anúncio. Usa visualizações como denominador para todos os formatos, mantendo consistência entre os tipos de anúncio. | (Conversões / Visualizações) × 100      |
| **Taxa de conversão por clique** | Eficiência de conversão sobre as interações de clique. Disponível para todos os formatos como métrica complementar.                             | (Conversões por clique / Cliques) × 100 |


> ℹ️ Métricas que reportam uma contagem ou um total monetário (impressões, cliques, visualizações, conversões, vendas, receita e custo) são medidas diretas e não possuem fórmula derivada.

## Modelo de atribuição

A **atribuição** é o processo de associar uma venda a uma ou mais interações do usuário com o anúncio. O VTEX Ads atribui uma conversão a um anúncio quando o usuário interage com ele e, posteriormente, faz uma compra que atende às regras de atribuição da plataforma. As regras a seguir determinam qual interação recebe o crédito e em que prazo.

### Janela de atribuição

A janela de atribuição define o período máximo em que uma compra pode ser atribuída a uma interação elegível com o anúncio. Após esse período, a conversão não é contabilizada como resultado do anúncio. Cada formato usa janelas próprias:


| Formato                                    | Janela de clique | Janela de visualização |
| ------------------------------------------ | ---------------- | ---------------------- |
| Produtos patrocinados (Sponsored Products) | 7 dias           | 1 dia (24 horas)       |
| Banner                                     | 14 dias          | 14 dias                |
| Banner em vídeo                            | 14 dias          | 14 dias                |
| Marcas patrocinadas (Sponsored Brands)     | 14 dias          | 14 dias                |
| Story                                      | 14 dias          | 14 dias                |


Por exemplo, se um usuário clicar em um anúncio de produto patrocinado hoje, uma compra do produto anunciado realizada nos próximos sete dias pode ser creditada a esse anúncio. Se o usuário apenas visualizar o anúncio, a compra precisa ocorrer em até um dia (24 horas) para ser creditada à visualização.

### Atribuição consolidada

O VTEX Ads usa um modelo de **atribuição consolidada**, que considera tanto o clique quanto a visualização como interações elegíveis, dentro das respectivas janelas:

- **Atribuição por clique:** conversão atribuída a um usuário que clicou no anúncio dentro da janela de atribuição.
- **Atribuição por visualização:** conversão atribuída a um usuário que visualizou o anúncio sem clicar, dentro da janela de atribuição.

Todos os formatos são atribuídos por clique e por visualização. Para produtos patrocinados, a atribuição por visualização usa janela de um dia. Para banner, banner em vídeo, marcas patrocinadas e Story, a janela de visualização é de 14 dias.

> ℹ️ A atribuição por visualização depende do **evento de *view***, um sinal técnico enviado pelo publisher à plataforma que registra que o usuário visualizou o anúncio. Publishers que não enviam o evento de* view* não geram conversões atribuídas por visualização.

### Prioridade de atribuição (Last Touch)

O VTEX Ads usa o modelo **Last Touch**, que credita a conversão à interação mais recente do usuário antes da compra. Quando há clique e visualização do mesmo anúncio dentro da janela de atribuição, o **clique tem prioridade** (Clique > Visualização). Assim, cada conversão é atribuída uma única vez, sem dupla contagem.


| Cenário                                                            | Atribuição   |
| ------------------------------------------------------------------ | ------------ |
| Usuário vê o anúncio, depois clica e compra                        | Clique       |
| Usuário clica no anúncio, depois vê de novo e compra               | Clique       |
| Usuário apenas vê o anúncio (sem clicar) e compra dentro da janela | Visualização |
| Usuário apenas clica e compra dentro da janela                     | Clique       |


> ℹ️ A interação (clique ou visualização) deve ocorrer antes da efetivação do pedido para que a conversão seja válida. Cada conversão é atribuída a um único anúncio e a uma única interação, sem divisão proporcional de crédito.

### Conversão direta e vendas assistidas

A interação do usuário pode gerar dois tipos de venda:

- **Conversão direta:** venda do próprio produto anunciado, atribuída ao anúncio por clique ou por visualização.
- **Venda assistida:** venda de **outro produto não anunciado**, comprado no mesmo pedido influenciado pelo anúncio. É a receita gerada por itens que não eram o produto anunciado, mas foram adquiridos junto por influência do anúncio.

Por exemplo, um anúncio de tênis leva o cliente a comprar o tênis (conversão direta) e, no mesmo pedido, uma meia (venda assistida).

### Mapeamento de produtos

Uma campanha só pode ser creditada por produtos explicitamente associados a ela.

- **Produtos patrocinados (mapeamento 1:1):** cada anúncio representa um único produto. Uma interação com o anúncio do produto A só pode gerar conversão direta para o produto A.
- **Banner, vídeo e marcas patrocinadas (mapeamento N:1):** um criativo está associado a uma lista de SKUs. Uma interação com o criativo pode atribuir a qualquer produto dessa lista.
- **Story (mapeamento conforme o destino):** quando o destino é um produto, o anúncio representa esse único produto e só pode gerar conversão direta para ele (mapeamento 1:1). Quando o destino é um link, o anunciante pode associar uma lista de produtos ao anúncio em **Produtos para atribuição**, e uma interação pode atribuir a qualquer produto dessa lista (mapeamento N:1). Sem essa lista, o anúncio com link não gera conversões.

> ℹ️ Dentro de uma campanha, cada criativo individual reporta o desempenho de forma independente, permitindo comparar diferentes peças de anúncio na mesma campanha.

## Métricas de ROAS

O **ROAS** (Return on Ad Spend) mede o retorno sobre o investimento em publicidade. As variantes de ROAS diferem em qual receita é incluída no numerador. Todas compartilham o mesmo denominador (custo total de publicidade), portanto são diretamente comparáveis.

Os termos de receita a seguir usados nas fórmulas distinguem a receita em duas dimensões.

Por **origem da atribuição** (clique, visualização ou ambos):

- **Receita atribuída:** receita das conversões diretas do produto anunciado, combinando atribuição por clique e por visualização.
- **Receita atribuída a cliques:** parcela da receita atribuída proveniente apenas das conversões creditadas a cliques.

Por **tipo de venda** (produto anunciado ou produtos influenciados):

- **Receita direta:** receita das conversões diretas do produto anunciado. Usada em contraposição à receita assistida.
- **Receita assistida:** receita gerada por vendas assistidas, ou seja, de outros produtos não anunciados comprados no mesmo pedido influenciado pelo anúncio.


| Métrica             | O que mede                                                                                                                                                    | Fórmula                                 |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------- |
| **ROAS**            | Retorno sobre o investimento a partir das conversões atribuídas (clique e visualização combinados).                                                           | Receita atribuída / Custo               |
| **ROAS por clique** | Retorno gerado por usuários que clicaram no anúncio. Disponível como métrica complementar para comparação por canal de atribuição.                            | Receita atribuída a cliques / Custo     |
| **ROAS assistido**  | Retorno sobre a receita assistida: receita de outros produtos do pedido que não eram o anunciado, mas foram influenciados pelo anúncio, dividida pelo investimento. | Receita assistida / Custo                    |
| **ROAS total**      | ROAS total: soma a receita direta (produto anunciado) e a receita assistida (outros produtos do mesmo pedido). Mede o impacto total da campanha no pedido inteiro. | (Receita direta + Receita assistida) / Custo |


> ℹ️ A receita atribuída por visualização é incluída no cálculo do **ROAS** consolidado, mas não é exibida como métrica isolada nos dashboards ou nas tabelas.

Comparar o ROAS consolidado com o **ROAS por clique** ajuda a identificar quais campanhas geram retorno principalmente por cliques ou por visualizações. Isso é útil ao avaliar produtos patrocinados em comparação com banners ou marcas patrocinadas.

> ⚠️ O **ROAS por clique** está disponível apenas para usuários com permissões de super administrador (superAdmin) no VTEX Ads. Usuários padrão não verão essa métrica nos dashboards ou nas tabelas.

## Métricas de vendas assistidas

As métricas de vendas assistidas medem o impacto indireto do anúncio em vendas de outros produtos não anunciados comprados no mesmo pedido influenciado pelo anúncio.


| Métrica               | O que mede                                                                              | Fórmula |
| --------------------- | --------------------------------------------------------------------------------------- | ------- |
| **Pedidos assistidos** | Número de pedidos com pelo menos um item assistido.                                     | -       |
| **Receita assistida**  | Receita de produtos não anunciados comprados no mesmo pedido influenciado pelo anúncio. | -       |
| **Itens assistidos**   | Quantidade de itens assistidos vendidos.                                                | -       |

## Métricas de percentual de impressões

O conjunto de métricas de **percentual de impressões** mostra quanto do volume total de oportunidades de leilão elegíveis o anúncio efetivamente capturou, e quanto foi perdido por classificação ou por orçamento insuficiente. As três métricas compartilham o mesmo denominador e, juntas, somam aproximadamente 100% do total de oportunidades.

O denominador comum, chamado **Total de oportunidades**, corresponde à soma dos leilões elegíveis com orçamento disponível e dos leilões perdidos por falta de orçamento. Esse valor é uma estimativa, projetada a partir do histórico de distribuição de impressões e do tempo em que a campanha ficou inativa por orçamento insuficiente, e não corresponde a uma contagem exata de leilões.


| Métrica                                                       | O que mede                                                                                                                                                                    | Fórmula                                                            |
| ------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------- |
| **Percentual de impressões**                                  | De todo o volume de oportunidades elegíveis, quanto o anúncio efetivamente recebeu de impressões.                                                                             | (Leilões vencidos / Total de oportunidades) × 100                  |
| **Percentual de impressões perdidas (por classificação)**     | De todo o volume de oportunidades elegíveis, quanto foi perdido porque o anúncio ficou abaixo da concorrência na classificação do leilão.                                    | (Leilões perdidos por classificação / Total de oportunidades) × 100 |
| **Percentual de impressões perdidas (por orçamento)**         | De todo o volume de oportunidades elegíveis, quanto foi perdido por falta de orçamento disponível para competir. Valor estimado.                                              | (Leilões perdidos por orçamento / Total de oportunidades) × 100    |


A **classificação** é a posição do anúncio no ranking do leilão. Ela considera o lance (CPC) e outros fatores de relevância avaliados pelo ad server, e não apenas o valor do lance.

A soma das três métricas corresponde a aproximadamente 100% do Total de oportunidades, permitindo identificar se a limitação de uma campanha vem de classificação, de orçamento ou de ambos.

> ℹ️ Quando não há leilões elegíveis no período ou os dados ainda não foram coletados, as três métricas exibem "-".
>
> Um valor de 0% em **Percentual de impressões perdidas (por classificação)** ou em **Percentual de impressões perdidas (por orçamento)** indica que não houve perda daquele tipo no período.
>
> Um valor de 0% em **Percentual de impressões** indica que o anúncio não recebeu nenhuma impressão no período.

### Como interpretar as métricas

O percentual de impressões, isolado, mostra o tamanho da oportunidade capturada, mas não a causa da perda. As duas métricas de impressões perdidas indicam qual limitação atuou no período e, portanto, qual ajuste tende a ampliar a participação da campanha.


| Métrica                                                   | Como interpretar                                                                                                                                                       | Ação recomendada                                                                                       |
| --------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| **Percentual de impressões**                              | Quanto maior, melhor: indica a fatia do inventário disputável que o anúncio de fato capturou. Um valor baixo não revela a causa por si só.                             | Consultar as duas métricas de impressões perdidas para identificar a limitação.                        |
| **Percentual de impressões perdidas (por classificação)** | Quanto maior, pior: o anúncio disputou o leilão, mas não alcançou classificação suficiente para vencer. Um valor alto e constante ao longo do dia indica pouca competitividade. | Revisar o lance (CPC) da campanha, principal fator de classificação sob controle do anunciante.        |
| **Percentual de impressões perdidas (por orçamento)**     | Quanto maior, pior: a campanha ficou sem saldo e deixou de disputar leilões em algum momento do período.                                                                | Aumentar o orçamento da campanha ou redistribuir o orçamento diário ao longo do período.               |


Por exemplo, uma campanha com **58%** de percentual de impressões, **20%** de impressões perdidas por classificação e **22%** de impressões perdidas por orçamento capturou pouco mais da metade das oportunidades em que poderia ter aparecido. As perdas se dividem quase igualmente entre as duas causas: em 20% das oportunidades o anúncio disputou o leilão e não venceu, e em 22% a campanha não tinha saldo para disputar. Nesse cenário, apenas aumentar o orçamento resolveria cerca de metade da perda.

### Onde encontrar as métricas

As três métricas estão disponíveis como card opcional e como coluna opcional nas seguintes abas:

- **Visão anunciante:** abas **publishers**, **campanhas** e **anúncios**.
- **Visão publisher:** abas **anunciantes**, **campanhas** e **anúncios**.

Também estão disponíveis nos seguintes relatórios:

- **Relatório de anúncios (anunciante e publisher):** nova coluna.
- **Relatório gerencial (publisher):** novo card na aba **Custo de oportunidade** e na seção **Campanhas** da aba **Anunciantes**.

> ℹ️ Nos cards e nas colunas, os nomes das métricas aparecem abreviados como **% de impressões ganhas**, **% de imp. perdidas (por classificação)** e **% de imp. perdidas (por orçamento)**.

## Métricas de novos compradores da marca (NCM)

As métricas de **novos compradores da marca (NCM)**, em beta aberto, mostram quantos dos compradores atribuídos à campanha compraram produtos daquela marca pela primeira vez e quanta receita esses compradores geraram.


| Métrica                  | O que mede                                                                                                 | Fórmula                                              |
| ------------------------ | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| **NCM Mensal**           | Número de compradores únicos atribuídos à campanha que compraram produtos daquela marca pela primeira vez. | -                                                    |
| **% NCM Mensal**         | Proporção de novos compradores da marca sobre o total de compradores atribuídos à campanha.                | (NCM Mensal / Total de compradores atribuídos) × 100 |
| **Receita NCM Mensal**   | Receita total gerada pelos novos compradores da marca atribuídos à campanha.                               | -                                                    |
| **% Receita NCM Mensal** | Proporção da receita atribuída que veio de novos compradores da marca.                                     | (Receita NCM Mensal / Receita total atribuída) × 100 |


Para a definição de novo comprador da marca, as janelas de lookback disponíveis e a interpretação dos resultados, consulte [Métricas de novos compradores da marca (NCM) no VTEX Ads](/pt/docs/tutorials/metricas-de-novos-compradores-da-marca-no-vtex-ads).

> ℹ️ As métricas de **NCM** dependem do vínculo entre produtos e marcas no catálogo do **VTEX Ads**, que é diferente do [mapeamento de produtos](#mapeamento-de-produtos) de cada campanha. Para configurar esse vínculo, consulte [Mapear produtos e marcas no catálogo do VTEX Ads](/pt/docs/tutorials/mapear-produtos-e-marcas-no-catalogo-do-vtex-ads).

### Janela de medição das métricas de NCM

As quatro métricas de **NCM** são calculadas sobre uma janela fixa de 30 dias que termina na data final selecionada no dashboard, independentemente da data inicial. Já as **Conversões** refletem apenas o período filtrado.

Por isso, em períodos menores que 30 dias, o **NCM Mensal** pode ser maior que as **Conversões**. Esse comportamento é esperado e não indica erro nos relatórios. Veja o exemplo detalhado em [Métricas de novos compradores da marca (NCM) no VTEX Ads](/pt/docs/tutorials/metricas-de-novos-compradores-da-marca-no-vtex-ads).

> ℹ️ **Recomendação de análise:** para comparar o **NCM Mensal** com o total de **Conversões**, selecione um período de 30 dias no dashboard. Nesse caso, as bases de cálculo das duas métricas se aproximam e os números se tornam comparáveis.

## Comportamento em janelas de data mistas

A metodologia de atribuição dos produtos patrocinados (Sponsored Products) mudou em 1º de julho de 2026 e passou a incluir conversões por visualização, além das conversões por clique. Além disso, para todos os formatos, a taxa de conversão passou a usar as **visualizações** no denominador, em vez dos cliques usados anteriormente.

Por isso, métricas como ROAS, taxa de conversão, conversões e receita atribuída são calculadas de forma diferente antes e depois dessa data.

Quando o período selecionado cruza 1º de julho de 2026, o cálculo consolidado adota a nova metodologia em todo o intervalo. Nesses casos, o gráfico exibe um aviso visual na data da mudança.

Para obter resultados consistentes, selecione o período de análise de acordo com a metodologia desejada:

- **Desempenho histórico:** selecione períodos inteiramente anteriores a 1º de julho de 2026.
- **Nova metodologia:** selecione períodos inteiramente a partir de 1º de julho de 2026.

> ⚠️ Em janelas de análise que contêm 1º de julho de 2026, a taxa de conversão é calculada com a nova metodologia em todo o intervalo. As métricas com quebra por clique (**Conversões (clique)**, **Taxa de conversão por clique** e **ROAS por clique**) estão disponíveis apenas a partir de 1º de julho de 2026.

## Disponibilidade e acesso aos dados

- As métricas base e de conversão estão disponíveis historicamente, sem restrição de data.
- O **ROAS por clique** não exibe dados anteriores a 25 de março de 2026.
- A customização de cards e colunas é persistida entre sessões. Publisher e anunciante têm configurações independentes.
- Os cards e colunas opcionais das métricas de **percentual de impressões** seguem a mesma persistência de customização entre sessões.
- Quando não há dados para uma métrica, o campo exibe zero.
- As métricas de **NCM** são exclusivas de contas de anunciante. Contas de publisher não têm acesso a essas métricas. As métricas estão em beta aberto. Para habilitá-las na sua conta, entre em contato com o time do **VTEX Ads**.
- As métricas de **NCM** estão disponíveis como cards opcionais e como colunas nas abas **Publishers**, **Campanhas** e **Anúncios**. Para saber o que cada aba exibe, consulte [Disponibilidade por aba do dashboard](/pt/docs/tutorials/metricas-de-novos-compradores-da-marca-no-vtex-ads#disponibilidade-por-aba-do-dashboard).
- As colunas de **NCM** exibem um traço (-), e não zero, quando o dado não está disponível.

