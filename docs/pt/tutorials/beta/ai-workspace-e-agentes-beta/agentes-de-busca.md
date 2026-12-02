---
title: 'Agentes de Busca'
createdAt: 2026-12-02T12:00:00.000Z
updatedAt: 2026-12-02T12:00:00.000Z
contentType: tutorial
productTeam: Intelligent Search
slugEN: search-agents
locale: pt
---

> ℹ️ Os **Agentes de Busca** estão em fase beta fechada, o que significa que estamos trabalhando para aprimorá-los. Atualmente, a disponibilidade é somente para contas selecionadas que utilizam o [AI Workspace](https://help.vtex.com/pt/docs/tutorials/ai-workspace-visao-geral). Em caso de dúvidas, entre em contato com o [Suporte Comercial](https://help.vtex.com/pt/docs/tracks/suporte-comercial).

Os **Agentes de Busca** são agentes de inteligência artificial que ajudam você a melhorar a busca da sua loja com o [Intelligent Search](https://help.vtex.com/pt/docs/tutorials/intelligent-search-visao-geral). Eles analisam como seus clientes buscam, diagnosticam problemas e recomendam como corrigir. Você decide quais recomendações aplicar.

Os agentes trabalham de duas formas:

- **Iniciativas:** os agentes encontram problemas na busca por conta própria e organizam o que precisa ser feito.
- **Conversa:** você pergunta sobre a busca da sua loja e pede análises ou ajustes.

Para começar, acesse o AI Workspace, o ambiente da VTEX onde você trabalha com agentes de IA. Para ver as iniciativas, acesse a aba **Iniciativas**. Para conversar, acesse a aba **Meu assistente** e, no chat, selecione o **Agente de Otimização de Busca**. A página do agente é composta por uma janela de conversa e por sugestões de perguntas para iniciar uma análise.

<!-- TODO: GIF aqui (navegação até as abas Iniciativas e Meu assistente no AI Workspace) -->

## Pré-requisitos

Para utilizar os agentes, é necessário cumprir os requisitos abaixo:

- Você precisa ter acesso ao [AI Workspace](https://help.vtex.com/pt/docs/tutorials/ai-workspace-visao-geral).
- A sua loja precisa ter o [Intelligent Search](https://help.vtex.com/pt/docs/tutorials/intelligent-search-visao-geral) ativo.
- O [Activity Flow](https://developers.vtex.com/docs/guides/activity-flow) precisa estar instalado na sua loja e coletando eventos de busca. Lojas com FastStore, Store Framework ou Legacy CMS Portal não exigem configuração. Para lojas headless e apps mobile, consulte a instalação ([headless](https://developers.vtex.com/docs/guides/installing-activity-flow-in-headless-stores), [mobile](https://developers.vtex.com/docs/guides/installing-activity-flow-in-mobile-apps)) e o rastreamento de eventos de busca ([headless](https://developers.vtex.com/docs/guides/tracking-search-analytics-events-in-headless-web-stores), [mobile](https://developers.vtex.com/docs/guides/tracking-search-analytics-events-in-mobile-apps)).

## Conceitos

O trabalho no AI Workspace é organizado em três conceitos:

- **Iniciativa:** um problema encontrado na busca da sua loja.
- **Tarefa:** o que precisa ser feito para resolver o problema. Uma iniciativa pode ter várias tarefas.
- **Responsável:** quem executa cada tarefa. Algumas são resolvidas pelo próprio agente e outras dependem de alguém do seu time. Nada muda na sua loja sem a sua aprovação.

> ℹ️ Saiba mais em [AI Workspace e Agentes - Glossário](https://help.vtex.com/pt/docs/tutorials/ai-workspace-glossario).

## Iniciativas

As iniciativas passam por dois agentes: o primeiro encontra o problema e o segundo descobre a causa e recomenda o que fazer.

### Agente de Monitoramento de Busca

O **Agente de Monitoramento de Busca** analisa semanalmente os dados de busca da sua loja e abre uma iniciativa quando encontra um problema. Nesse momento, ele mostra o que está acontecendo e quais termos de busca são afetados, mas ainda não explica o motivo.

![Tela de uma iniciativa no AI Workspace, com diagnóstico, principais descobertas, tarefas e atividade](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/beta/ai-workspace-e-agentes-beta/agentes-de-busca_1.png)

As iniciativas que ele pode abrir são:

| Iniciativa | Descrição | Frequência |
| :---- | :---- | :---- |
| Termos sem resultado | Buscas que não retornam nenhum produto e compõem a Taxa de Resultados Zero (ZRR). A iniciativa é aberta quando a ZRR da loja ultrapassa 8% nos últimos 28 dias. Ao revisar as tarefas de termos sem resultado, considere que alguns termos podem refletir produtos que a loja intencionalmente não comercializa. | Semanal |
| Buscas populares não estão sendo clicadas | Termos com alto volume de buscas e baixa taxa de cliques (CTR). | Semanal |
| Compradores estão se interessando por produtos, mas não fecham o pedido | Termos com boa taxa de cliques (CTR), mas baixa conversão. | Semanal |
| Regras de sinônimo estão prejudicando os resultados de busca | Sinônimos que estão prejudicando os resultados ou que não têm nenhum resultado prático. | Mensal |

> ℹ️ Antes de incluir um termo em uma iniciativa, o agente verifica se ele tem um volume de buscas relevante. Casos pontuais não aparecem na iniciativa.

Os agentes pedem a sua confirmação antes de aplicar qualquer ação. Mesmo depois que a tarefa é executada, é possível abrir uma conversa sobre a iniciativa.

### Agente de Otimização de Busca

O **Agente de Otimização de Busca** analisa cada termo da iniciativa para descobrir por que o problema acontece, já que o mesmo problema pode ter causas diferentes. Por exemplo, uma busca popular pode não estar sendo clicada porque:

- Uma regra de merchandising esconde o produto mais relevante.
- Os produtos que aparecem estão inativos no catálogo.
- Os produtos estão sem estoque.

Para cada causa, o agente cria uma tarefa com a ação recomendada e o responsável. Depois da sua aprovação, o agente cria ou remove sinônimos, desativa regras de merchandising e cria redirecionamentos.

Se for recomendado alterar outras configurações, o agente explica a causa e recomenda o que fazer. O seu time é responsável por fazer os ajustes de catálogo, estoque, sortimento, frete e pagamento.

> ℹ️ Se você descartar uma tarefa, o agente não volta a sugerir a mesma ação.

![Tela de uma tarefa no AI Workspace, atribuída ao Agente de Otimização de Busca, com a lista de termos sem resultados](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/beta/ai-workspace-e-agentes-beta/agentes-de-busca_2.png)

## Conversar com o Agente de Otimização de Busca

Além das iniciativas, você pode conversar com o **Agente de Otimização de Busca** no AI Workspace para tirar dúvidas sobre a busca da sua loja, pedir uma análise ou fazer ajustes. Também é possível abrir a conversa a partir de uma tarefa para entender melhor uma recomendação.

<!-- TODO: imagem da conversa com o Agente de Otimização de Busca (arquivo ainda não enviado) -->

<!-- TODO: GIF aqui (conversa com o Agente de Otimização de Busca no chat) -->

O agente recebe mensagens em linguagem natural e responde no idioma da mensagem. As ações a seguir estão organizadas por tema.

> ⚠️ Os exemplos de instruções apresentados são apenas ilustrativos e não são a única forma de interagir com o agente.

### Diagnóstico de buscas

| Ação | Descrição | Exemplo de instrução |
| :---- | :---- | :---- |
| **Explorar uma busca** | Executa uma consulta como o comprador a vê: total de resultados, redirecionamento, [regras de merchandising](https://help.vtex.com/pt/docs/tutorials/regras-de-merchandising) ativas e sinais de ranking, inclusive por CEP em lojas regionalizadas. | "Mostre como fica a busca por 'sapato social' para o CEP 01310-100." |
| **Explicar a posição de um produto** | Mostra por que um produto está em determinada posição ou não aparece em uma busca, considerando correspondência de palavras, busca semântica, regras de merchandising, estoque e visibilidade no catálogo. | "Por que o produto 'Tênis Runner Pro' não aparece na busca por 'tênis de corrida'?" |
| **Mostrar os filtros de uma busca** | Exibe os filtros que o comprador recebe, com a contagem de produtos por valor, e explica por que um filtro está oculto ou ausente. | "Quais filtros aparecem para a busca 'jaqueta'?" |
| **Comparar configurações** | Compara o topo dos resultados com e sem busca semântica, redirecionamentos, regras de merchandising, sinais de ranking ou correspondência por palavras-chave, sem alterar a loja. | "Compare os resultados de 'vestido' com e sem busca semântica." |
| **Diagnosticar termos sem resultado** | Analisa individualmente termos sem resultado, explica por que não retornam produtos e propõe sinônimos ou redirecionamentos para a sua confirmação. A análise em lote dos termos sem resultado é feita nas iniciativas. | "Por que a busca por 'casaco' não retorna resultados?" |

### Configuração da busca

| Ação | Descrição | Exemplo de instrução |
| :---- | :---- | :---- |
| **Consultar a configuração da loja** | Resume como a busca está configurada (correspondência de consultas, sinais de ranking, busca semântica, filtros, ordenação, autocomplete e regionalização) e quantos sinônimos, redirecionamentos e regras de merchandising existem. | "Como está configurada a busca da minha loja?" |
| **Ver o que afeta uma busca** | Lista as regras de merchandising, os redirecionamentos e os sinônimos que afetam uma consulta ou categoria, separando o que está aplicado do que está inativo e informando o motivo. | "O que está afetando a busca por 'tênis'?" |
| **Listar regras de merchandising** | Mostra todas as regras da loja ou filtra por status: aplicadas agora, ativas com período vencido, agendadas ou desativadas. | "Quais regras de merchandising estão ativas agora?" |

### Sinônimos

| Ação | Descrição | Exemplo de instrução |
| :---- | :---- | :---- |
| **Criar sinônimos** | Cria sinônimos unidirecionais (a busca por A também retorna B, mas não o contrário) ou bidirecionais (todos os termos se encontram). O agente também sugere sinônimos para os termos sem resultado. | "Crie um sinônimo para que 'tênis' também retorne resultados para 'calçado esportivo'." "Adicione um sinônimo bidirecional entre 'notebook' e 'laptop'." |
| **Gerenciar sinônimos** | Localiza as regras cadastradas e as ativa ou desativa individualmente, em lote ou todas as inativas de uma vez. Pelo chat, as regras nunca são excluídas. | "Desative o sinônimo entre 'blazer' e 'paletó'." |
| **Exportar sinônimos** | Gera um arquivo .csv com as regras ativas da loja e um link temporário para download. | "Exporte os sinônimos ativos da loja em CSV." |

> ℹ️ Saiba mais em [Sinônimos](https://help.vtex.com/pt/docs/tutorials/sinonimos).

### Redirecionamentos e regras de merchandising

| Ação | Descrição | Exemplo de instrução |
| :---- | :---- | :---- |
| **Criar redirecionamentos** | Envia o comprador para uma URL de destino quando a busca corresponde aos termos configurados. O agente também sugere [redirecionamentos](https://help.vtex.com/pt/docs/tutorials/redirecionamentos) para termos que se beneficiariam de uma página específica. | "Redirecione as buscas por 'Black Friday' para a nossa página de promoções." |
| **Criar regras de merchandising** | Promove, rebaixa, insere ou remove produtos nos resultados de uma busca, de uma categoria ou de todas as buscas, com período opcional. Antes de salvar, mostra uma prévia dos primeiros resultados e pede a sua confirmação. | "Promova os produtos da categoria 'Verão' nas buscas por 'biquíni' durante o mês de dezembro." |
| **Desativar regras de merchandising** | Desativa regras existentes encontradas pelo nome. | "Desative a regra de merchandising 'Promoção de verão'." |

> ℹ️ Saiba mais em [Redirecionamentos](https://help.vtex.com/pt/docs/tutorials/redirecionamentos) e [Regras de merchandising](https://help.vtex.com/pt/docs/tutorials/regras-de-merchandising).

### Relatórios de impacto

| Ação | Descrição | Exemplo de instrução |
| :---- | :---- | :---- |
| **Gerar relatórios** | Gera um relatório em PDF do impacto das ações do agente em um período, comparando cada termo afetado antes e depois, pelo mesmo número de dias. O link de download é temporário. | "Gere um relatório em PDF do impacto das suas ações no último mês." |
| **Listar relatórios** | Lista os relatórios já gerados, com data e link de download atualizado. | "Quais relatórios de impacto já foram gerados?" |
| **Analisar um relatório** | Explica o resultado geral (CTR, buscas sem resultado, pedidos e receita), os maiores ganhos e quedas por termo e os próximos passos. As regras de merchandising também entram na medição. | "Mostre o impacto dos sinônimos que criamos na semana passada." |

> ℹ️ Um termo só é marcado como melhor ou pior com pelo menos 30 buscas e variação de CTR de 5 p.p. ou mais, e o relatório fica final após 31 dias.

### Histórico de ações

| Ação | Descrição | Exemplo de instrução |
| :---- | :---- | :---- |
| **Consultar ações realizadas** | Mostra o histórico de alterações do agente (sinônimos, redirecionamentos e regras de merchandising), com data, quem executou e os termos envolvidos, mesmo depois de a tarefa terminar. | "O que você alterou na minha loja nas últimas semanas?" |
| **Entender a remoção de um sinônimo** | Explica por que uma regra foi recomendada para remoção. As sugestões são agrupadas por impacto e protegem regras cujos produtos tiveram pedidos ou cliques. | "Quais sinônimos você recomenda remover e por quê?" |

> ℹ️ Para consultar o registro de alterações em sinônimos e redirecionamentos, acesse o [Audit](https://help.vtex.com/pt/docs/tutorials/audit) no Admin VTEX. Os eventos podem levar cerca de uma hora para aparecer. As regras de merchandising e os relatórios não são registrados no Audit.

### Dúvidas e suporte

| Ação | Descrição | Exemplo de instrução |
| :---- | :---- | :---- |
| **Tirar dúvidas** | Responde perguntas e ajuda a resolver problemas do Intelligent Search com base em tickets de suporte. | "Por que o autocomplete não mostra sugestões?" |

## Escopo dos agentes

Considere as questões a seguir ao utilizar os **Agentes de Busca**:

| Tema | Limitação |
| :---- | :---- |
| **Dados fora da busca** | Quando a causa está no catálogo, no estoque, no sortimento, no frete ou no pagamento, o agente explica e recomenda o que fazer, mas não executa a mudança. Ele não altera dados de catálogo nem outras áreas do Admin VTEX fora do Intelligent Search. |
| **Aprovação** | Nas iniciativas, você aprova as tarefas no AI Workspace. Nas alterações feitas pelo chat, o agente mostra o que vai fazer e pede a sua confirmação antes de executar. |
| **Alterações pelo chat** | Cria, ativa e desativa sinônimos e apenas cria redirecionamentos, sem editar nem excluir regras existentes. A remoção de sinônimos só acontece nas iniciativas, após a sua aprovação. |
| **Importação e exportação** | Não há importação em massa de sinônimos e redirecionamentos por arquivo. Só é possível exportar sinônimos ativos, em .csv, por link temporário. |
| **Tipo de consulta** | Apenas consultas em texto. O agente não processa imagens ou voz. |

## Casos de uso

Veja alguns cenários em que os **Agentes de Busca** podem ajudar:

- **Reduzir termos sem resultado com sinônimos:** quando compradores buscam termos diferentes dos do catálogo (por exemplo, "casaco" em vez de "jaqueta"), você pode pedir ao Agente de Otimização de Busca que explique por que o termo não retorna resultados e crie um sinônimo para que a busca também mostre os produtos equivalentes.
- **Reduzir a ZRR da loja:** o Agente de Monitoramento de Busca abre uma iniciativa quando encontra buscas sem resultado, e o Agente de Otimização de Busca descobre a causa de cada termo e cria tarefas com sinônimos ou redirecionamentos para você revisar e aprovar. Depois, você pode pedir um relatório de impacto.
- **Preparar campanhas sazonais:** peça ao agente que redirecione buscas como "Black Friday" para a página de promoções e crie regras de merchandising para promover produtos de uma categoria durante o período da campanha.
- **Entender por que um produto não aparece:** peça ao agente que explique a posição de um produto em uma busca e compare os resultados com e sem busca semântica, sem alterar a loja.
- **Acompanhar o impacto das mudanças:** peça ao agente um relatório em PDF dos resultados das ações ou consulte o histórico do que foi alterado na loja.

## Validar os resultados

Depois que o Agente de Otimização de Busca aplicar um sinônimo ou redirecionamento, você pode validar a alteração seguindo estes passos:

1. No Admin VTEX, acesse **Storefront > Intelligent Search > Sinônimos** ou **Redirecionamentos** e confirme que a configuração está correta.
2. Faça uma busca de teste na sua loja pelo termo afetado e verifique se os resultados são retornados conforme o esperado.
3. Consulte o **relatório de impacto** gerado pelo agente para confirmar a melhora na ZRR.

> ℹ️ Se uma alteração não produzir o resultado esperado, peça ao agente para desfazê-la e crie uma configuração alternativa.

## Saiba mais

- [Lista de Agentes da VTEX](https://help.vtex.com/pt/docs/tutorials/lista-agentes)
- [AI Workspace e Agentes - Visão geral](https://help.vtex.com/pt/docs/tutorials/ai-workspace-visao-geral)
- [AI Workspace - Chat](https://help.vtex.com/pt/docs/tutorials/ai-workspace-chat)
- [AI Workspace e Agentes - Glossário](https://help.vtex.com/pt/docs/tutorials/ai-workspace-glossario)
- [Intelligent Search](https://help.vtex.com/pt/docs/tutorials/intelligent-search-visao-geral)
- [Sinônimos](https://help.vtex.com/pt/docs/tutorials/sinonimos)
- [Redirecionamentos](https://help.vtex.com/pt/docs/tutorials/redirecionamentos)
- [Regras de merchandising](https://help.vtex.com/pt/docs/tutorials/regras-de-merchandising)
- [Audit](https://help.vtex.com/pt/docs/tutorials/audit)
