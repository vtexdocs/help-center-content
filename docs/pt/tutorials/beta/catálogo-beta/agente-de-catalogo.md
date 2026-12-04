---
title: 'Agente de Catálogo'
createdAt: 2026-12-04T00:00:00.000Z
updatedAt: 2026-12-04T00:00:00.000Z
contentType: tutorial
productTeam: Catalog
slugEN: catalog-agent
locale: pt
seeAlso:
  - /pt/docs/tutorials/ai-workspace-visao-geral
  - /pt/docs/tutorials/lista-agentes
  - /pt/docs/tutorials/agente-de-colecoes
---

> ℹ️ O **Agente de Catálogo** está em fase beta, o que significa que estamos trabalhando para aprimorá-lo. Atualmente, a disponibilidade é somente para contas selecionadas. Em caso de dúvidas, entre em contato com nosso [Suporte](https://help.vtex.com/pt/docs/tutorials/opening-tickets-to-vtex-support).

O **Agente de Catálogo** é um agente de inteligência artificial no [AI Workspace](https://help.vtex.com/pt/docs/tutorials/ai-workspace-overview) que ajuda as equipes de catálogo a melhorar o conteúdo de vários produtos ao mesmo tempo. Isso permite corrigir textos e adicionar informações mais completas sem editar cada produto separadamente no Admin VTEX.

O agente está disponível no [AI Workspace](https://help.vtex.com/docs/tutorials/ai-workspace-overview) e é destinado a operadores de conteúdo e líderes de catálogo. É possível receber sugestões em [iniciativas](https://help.vtex.com/docs/tutorials/ai-workspace-initiatives) criadas pelo agente ou solicitar alterações pelo chat. Em ambos os casos, sua equipe avalia as sugestões antes de qualquer alteração ser aplicada ao catálogo.

## Como o Agente de Catálogo funciona

O agente sugere alterações em quatro campos:

- **Nome do produto:** nome exibido aos clientes na página do produto e em outras áreas da loja.
- **Descrição:** texto principal que apresenta as características e os benefícios do produto.
- **Título de SEO:** título que pode aparecer como um link para a página do produto em mecanismos de busca como o Google.
- **Meta descrição de SEO:** resumo que pode aparecer abaixo desse link nos resultados de mecanismos de busca.

ℹ️ > SEO significa search engine optimization (otimização para mecanismos de busca) e inclui práticas que ajudam páginas a aparecer nos resultados de busca.

Cada sugestão pode seguir as [diretrizes de conteúdo da sua loja](#configurando-as-diretrizes-de-conteudo), incluindo regras de escrita, tom de voz e restrições. Como o texto é gerado por inteligência artificial, avalie cada sugestão antes de aprová-la.

> ⚠️ O agente não cria nem exclui itens do catálogo e não altera dados como preços, estoque ou imagens.

## Antes de começar

Antes de trabalhar com o **Agente de Catálogo**, verifique os seguintes requisitos:

- Sua conta precisa ter acesso à fase de beta fechada do [AI Workspace](https://help.vtex.com/docs/tutorials/ai-workspace-overview).
- Para criar ou alterar diretrizes de conteúdo, seu usuário precisa ter a permissão de gerenciamento de diretrizes. Sem essa permissão, você pode apenas visualizar as diretrizes. Para solicitar essa permissão, entre em contato com o [Suporte VTEX](https://supporticket.vtex.com/support).
- Para solicitar melhorias com base nas regras de escrita da sua loja, crie as diretrizes de conteúdo antes de iniciar a solicitação.

> ℹ️ Para saber como iniciativas, tarefas e chats funcionam, consulte [AI Workspace - Iniciativas](https://help.vtex.com/pt/docs/tutorials/ai-workspace-iniciativas), [AI Workspace - Tarefas](https://help.vtex.com/pt/docs/tutorials/ai-workspace-tarefas) e [AI Workspace - Chat](https://help.vtex.com/pt/docs/tutorials/ai-workspace-chat).

## Configurando as diretrizes de conteúdo

As diretrizes de conteúdo são as regras de escrita da sua loja. Elas são armazenadas no nível da conta, compartilhadas por todos os usuários e podem incluir:

- **Regras de conteúdo:** por exemplo, usar o formato "nome do produto + marca" no título.
- **Tom de voz:** por exemplo, usar um tom amigável e parágrafos curtos.
- **Restrições:** por exemplo, nunca mencionar preços ou promoções.

> ❗ Atualizar as diretrizes substitui a versão anterior, que não pode ser recuperada.

Para criar ou atualizar as diretrizes, siga estas etapas:

1. No AI Workspace, acesse a página **Meu assistente**.
2. Na **Caixa de mensagem**, use a **Seleção de agente** para selecionar **Agente de Catálogo**.
3. Envie as regras que o agente deve seguir.

    Exemplos de solicitações:

    - "Crie as diretrizes de conteúdo da loja com base neste texto:", seguido das regras.
    - "Atualize as diretrizes de conteúdo com base neste texto:", seguido das novas regras.

4. Avalie as diretrizes no painel lateral, chamado [canvas](https://help.vtex.com/pt/docs/tutorials/ai-workspace-chat#canvas).
5. Confirme para salvar.

As diretrizes confirmadas se aplicam às sugestões geradas posteriormente para todos os usuários da conta.

### Exemplo de diretrizes de conteúdo

O exemplo a seguir organiza as regras por campo e inclui restrições gerais:

- **Nome do produto:** use o formato tipo de produto + marca + modelo + principal característica. Não escreva palavras inteiras em letras maiúsculas.
- **Descrição:** use um tom amigável e parágrafos curtos. Comece com o principal benefício e, depois, liste as características.
- **Título de SEO:** use o formato nome do produto + marca.
- **Meta descrição de SEO:** escreva uma ou duas frases que expliquem o que é o produto e para quem ele é recomendado.
- **Restrições gerais:** nunca mencione preços, promoções ou prazos de entrega. Não use informações que não estejam no cadastro do produto.

Ao redigir as diretrizes:

- Organize as regras por campo.
- Defina o formato, a ordem das informações e os termos proibidos.
- Registre as restrições explicitamente.
- Mantenha uma cópia fora do AI Workspace, pois não há histórico de versões.

## Iniciativa do Agente de Catálogo

No AI Workspace, uma [iniciativa](https://help.vtex.com/pt/docs/tutorials/ai-workspace-iniciativas) agrupa [tarefas](https://help.vtex.com/pt/docs/tutorials/ai-workspace-tarefas) que trabalham em direção a um objetivo. O **Agente de Catálogo** opera no escopo de uma iniciativa específica de páginas de produto de baixa qualidade que estão afetando a conversão de produtos com alto tráfego.

Todas as tarefas que o agente executa são baseadas nessa iniciativa e têm como objetivo melhorar a conversão de produtos com alto tráfego, corrigindo suas páginas de produto.

Dentro dessa iniciativa, o agente cria tarefas para melhorar:

- Títulos de SEO fracos
- Meta descrições de SEO fracas
- Nomes de produtos de baixa qualidade
- Descrições de baixa qualidade

Para identificar conteúdo que precisa de melhorias, o agente considera critérios como clareza, quantidade de informações, especificidade e consistência com os dados cadastrados do produto.

Para priorizar produtos, o agente analisa os produtos em estoque responsáveis pela maior parte da receita recente da loja. Em seguida, ele prioriza os produtos de maior receita entre os que têm conteúdo que precisa de melhorias. Cada iniciativa inclui até 300 produtos.

Cada tarefa abrange um único campo e apresenta sugestões para os produtos da iniciativa. Quando uma tarefa está aguardando sua ação, abra a avaliação e siga as instruções em [Avaliando e aplicando sugestões](#avaliando-e-aplicando-sugestoes).

## Solicitando alterações pelo chat

Pelo [chat](https://help.vtex.com/pt/docs/tutorials/ai-workspace-chat), você envia uma lista de produtos, especifica os campos que deseja alterar e seleciona uma das seguintes formas de gerar sugestões:

- **Correção específica:** descreva exatamente o que deseja alterar.
- **Melhoria com base nas diretrizes:** especifique os campos para que o agente sugira textos de acordo com as regras da sua loja.

Para solicitar alterações, siga estas etapas:

1. No AI Workspace, acesse a página **Meu assistente**.
2. Na **Caixa de mensagem**, use a **Seleção de agente** para selecionar **Agente de Catálogo**.
3. Envie a lista de produtos, os campos e, no caso de uma correção específica, a alteração desejada.

    > ℹ️ Se você não especificar os campos, o agente perguntará se você deseja alterar o nome do produto, a descrição, o título de SEO ou a meta descrição de SEO. Nenhuma sugestão é gerada antes de você responder.

4. Avalie as sugestões exibidas no canvas.

> ℹ️ As solicitações abaixo são exemplos ilustrativos. Você pode escrever as instruções de outras formas.

Nos exemplos, o ID é o código numérico que identifica o produto no catálogo.

| Método | Exemplo de solicitação | Resultado esperado |
| :--- | :--- | :--- |
| Correção específica | "Remova o termo 'Novo' dos nomes dos produtos com IDs 1021, 1022 e 1035." | O agente apresenta uma sugestão de nome sem o termo para cada produto. |
| Melhoria com base nas diretrizes | "Melhore o título de SEO e a meta descrição de SEO dos produtos com IDs 2040, 2041, 2042 e 2043." | O agente apresenta sugestões para ambos os campos de cada produto de acordo com as diretrizes. |

O agente não gera uma sugestão quando o texto já segue as diretrizes ou não precisa da correção solicitada. Se nenhum campo precisar de alteração, o agente informa o resultado no chat.

Quando uma sugestão entra em conflito com as diretrizes, o agente informa o conflito. Nesse caso, atualize as diretrizes ou confirme que deseja aplicar a alteração mesmo assim.

## Avaliando e aplicando sugestões

O canvas de avaliação mostra o valor **Atual** e a **Sugestão** para cada campo. Toda sugestão começa como pendente, e nenhuma alteração é aplicada ao catálogo sem sua aprovação. A mesma avaliação é usada para tarefas de iniciativas e solicitações feitas pelo chat.

### Aprovando sugestões

Você pode aprovar todas as sugestões pendentes ou apenas uma seleção:

- **Todas as sugestões pendentes:** clique em `Aprovar tudo`. O botão mostra quantas sugestões serão aprovadas.
- **Uma seleção:** selecione as sugestões desejadas e clique em `Aprovar` na barra de seleção. A ação afeta apenas as sugestões selecionadas.

Antes de aplicar as alterações, uma confirmação informa quantas sugestões serão aplicadas ao catálogo e quantas permanecerão pendentes.

Após a confirmação, o campo mostra **Aplicando...** e a opção `Desfazer`. Enquanto essa opção estiver disponível, clique em `Desfazer` para retornar a sugestão ao estado pendente sem alterar o catálogo. Depois de clicar em `Aprovar tudo`, uma única ação `Desfazer` revés todas as aprovações feitas por essa ação.

Quando a alteração é aplicada ao catálogo, o campo mostra **Aprovado**. Se a alteração falhar, o campo mostra **Erro** e mantém o valor atual. Clique em `Tentar novamente` para repetir a ação. Uma falha em um campo não impede que as outras sugestões aprovadas sejam aplicadas.

### Ignorando sugestões

Para ignorar várias sugestões, selecione-as e clique em `Ignorar` na barra de seleção. Para ignorar uma sugestão, clique em `Ignorar` no menu de ações dela.

Uma sugestão ignorada não altera o catálogo. O campo mostra **Ignorado** e a opção `Desfazer`, que fica disponível até a tarefa ser finalizada.

### Solicitando um ajuste ou uma explicação

Para cada sugestão, você pode:

- **Solicitar um ajuste:** clique em `Ajustar sugestão`, descreva a alteração e envie. O agente gera uma nova versão, que substitui a anterior e permanece pendente. Por exemplo: "Deixe o título mais curto e mantenha a marca no início".
- **Solicitar uma explicação:** no menu de ações, clique em `Explicar`. O agente explica no chat por que fez a sugestão. Por exemplo: "Por que você sugeriu esse título para o produto com ID 1021?"

### Finalizando a tarefa

Quando todas as sugestões são aprovadas, a tarefa é finalizada automaticamente. Se todas as sugestões foram avaliadas e pelo menos uma foi ignorada, o AI Workspace solicita a confirmação de que você deseja finalizar a tarefa. Você também pode finalizar a tarefa enquanto houver sugestões pendentes.

> ❗ Finalizar uma tarefa não pode ser desfeito. As sugestões pendentes são registradas como ignoradas e não alteram o catálogo.

Para finalizar a tarefa manualmente:

1. No canvas de avaliação, clique em `Finalizar`.
2. Verifique quais sugestões não serão aplicadas.
3. Confirme que deseja finalizar a tarefa.

Depois que a tarefa é finalizada, o canvas mostra **Tarefa concluída** e passa a ser somente leitura. As sugestões aprovadas permanecem aplicadas, enquanto as sugestões ignoradas e não avaliadas mantêm o valor atual do campo. O chat continua disponível para dúvidas, como solicitar uma lista dos produtos alterados.

## Limitações da fase beta fechado

Durante a fase beta fechado, o agente tem as seguintes limitações:

- O agente altera apenas o nome do produto, a descrição, o título de SEO e a meta descrição de SEO.
- Cada solicitação aceita um número limitado de produtos. Se a lista exceder esse limite, o agente não processa a solicitação. Divida os produtos em listas menores e envie uma solicitação para cada lista.
- Depois que os produtos e os campos de uma tarefa são definidos, não é possível adicionar outros itens. Inicie um novo chat para trabalhar com outros produtos ou campos.
- As diretrizes só podem ser criadas e atualizadas pelo chat. Não é possível enviar um arquivo nem recuperar versões anteriores.
- O agente não garante a redação exata. Avalie as sugestões e solicite ajustes quando necessário.

## Perguntas frequentes

### Por que meu produto não foi incluído?

Em iniciativas, o produto pode não atender aos critérios de estoque, receita ou priorização. Cada iniciativa inclui até 300 produtos. Para solicitações feitas pelo chat, o produto não aparece na avaliação quando nenhum dos campos solicitados precisa de alteração.

### Por que o agente não sugeriu uma alteração para um campo?

O agente não gera sugestões quando o texto já segue as diretrizes ou não precisa da correção solicitada. O agente também não altera campos além do nome do produto, da descrição, do título de SEO e da meta descrição de SEO.

### Por que minha solicitação não foi processada?

A lista pode ter excedido o limite de produtos, ou o agente pode não executar a ação solicitada. Para listas longas, divida os produtos em grupos menores. Para criar produtos ou alterar preços, estoque e imagens, use o Admin VTEX.

### Posso adicionar produtos a uma tarefa concluída?

Não. Para trabalhar com outros produtos ou campos, inicie um novo chat.
