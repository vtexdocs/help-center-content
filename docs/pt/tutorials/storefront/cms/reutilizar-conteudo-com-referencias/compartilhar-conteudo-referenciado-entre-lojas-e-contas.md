---
title: "Compartilhar conteúdo referenciado entre lojas e contas"
createdAt: 2026-12-09T12:00:00.000Z
updatedAt: 2026-12-09T15:40:00.000Z
contentType: tutorial
productTeam: CMS
slugEN: sharing-referenced-content-across-stores-and-accounts
locale: pt
categoryCover: true
---

O compartilhamento de conteúdo permite que uma entrada de uma loja faça referência a conteúdo que pertence a outra loja. Por exemplo, uma loja global pode ser proprietária de um aviso legal que as lojas regionais adicionam às suas páginas.

Neste guia, a loja que você compartilha é a **loja de origem**. Depois que o compartilhamento está ativo, ela aparece em **Lojas conectadas** para as lojas que podem usar seu conteúdo. O compartilhamento é direcional: compartilhar da loja A para a loja B não torna o conteúdo da loja B disponível para a loja A.

![sharing-source-and-connected-stores](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/storefront/cms/reutilizar-conteudo-com-referencias/sharing-source-and-connected-stores.png)

Este guia explica como os Content Administrators configuram e interrompem o compartilhamento. Para saber como os editores adicionam uma referência depois que o compartilhamento está ativo, consulte [Reutilizar conteúdo com referências](/pt/docs/tutorials/reutilizar-conteudo-com-referencias).

## Antes de começar

As seguintes permissões se aplicam:

- **Content Administrator:** pode compartilhar uma loja, conectar ou recusar uma solicitação de compartilhamento, cancelar uma solicitação pendente e interromper o compartilhamento.
- **Qualquer perfil com acesso ao editor de conteúdo:** pode adicionar, alterar ou remover referências e pesquisar entradas disponíveis depois que o compartilhamento está ativo.

Para mais informações, consulte [Perfis de acesso e permissões do CMS](/pt/docs/tutorials/cms-perfis-de-acesso-e-permissoes).

Certifique-se também de que:

- Um desenvolvedor configurou campos de referência e tipos de conteúdo compatíveis na loja que usará o conteúdo compartilhado. Para ver as instruções do schema, incluindo os tipos de conteúdo aceitos, consulte [Reusing content with references](https://developers.vtex.com/docs/guides/cms-content-referencing) no Developer Portal.
- O conteúdo a ser compartilhado está publicado em `main` na loja de origem.
- A loja que usa o conteúdo define o tipo de conteúdo referenciado com o mesmo ID da loja de origem.
- O conteúdo compartilhado está disponível nas localidades necessárias ou na cadeia de fallback.

As lojas de origem e receptoras devem ter estruturas de tipos de conteúdo compatíveis. O CMS verifica se os IDs coincidem, mas não compara a estrutura completa dos campos. Uma estrutura incompatível pode fazer com que o conteúdo não apareça no storefront.

## Compartilhar conteúdo dentro da mesma conta

Para compartilhar conteúdo com outras lojas da mesma conta:

1. No Admin VTEX, acesse **Storefront > Conteúdo > Lojas**.
2. Abra a loja de origem.
3. Abra **Compartilhamento de conteúdo**.
4. Clique em `Compartilhar loja`.
5. Selecione **Nesta conta**.
6. Clique em `Compartilhar`.

![content-sharing-within-account](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/en/tutorials/storefront/cms/reusing-content-with-references/content-sharing-within-account.gif)

A conexão é ativada imediatamente. Ela compartilha o conteúdo da loja de origem com todas as lojas da conta, incluindo as lojas criadas depois que o compartilhamento é ativado.

O modal descreve isso como **Compartilha o conteúdo desta loja com suas lojas existentes**, mas a conexão também se aplica às lojas criadas posteriormente.

## Compartilhar conteúdo com outra conta

O compartilhamento entre contas exige uma ação de um Content Administrator em cada conta: a conta de origem envia uma solicitação de compartilhamento e a conta receptora conecta a loja compartilhada.

### Etapa 1: Enviar a solicitação de compartilhamento

Na conta de origem:

1. Acesse **Storefront > Conteúdo > Lojas**.
2. Abra a loja de origem e, em seguida, **Compartilhamento de conteúdo**.
3. Clique em `Compartilhar loja`.
4. Selecione **Conta externa**.
5. No campo **Conta**, digite o nome da conta.
6. Clique em `Compartilhar`.

O Admin exibe **Notificação enviada para {account}** e a solicitação permanece com o status **Pendente**. Nada é resolvido a partir da loja de origem até que um Content Administrator da conta receptora a conecte.

> ⚠️ Confira a grafia do nome da conta antes de compartilhar para garantir que você está compartilhando com a conta correta. Se cometer um erro, você sempre poderá revogar o compartilhamento depois.

Para retirar uma solicitação pendente, abra o menu de ações dela e selecione **Cancelar**.

### Etapa 2: Conectar ou recusar a loja compartilhada

Na conta receptora:

1. Acesse **Storefront > Conteúdo > Lojas**.
2. Abra a solicitação de compartilhamento pendente e selecione **Conectar**.
3. No modal **Conectar loja externa**, revise a conta de origem, as lojas, os tipos de conteúdo e as localidades.
4. Confirme a conexão.

![content-sharing-across-accounts](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/en/tutorials/storefront/cms/reusing-content-with-references/content-sharing-across-accounts.gif)

> ℹ️ O modal pode exibir o aviso **{count} localidades estão ausentes nas lojas provedoras**. Ele não bloqueia a conexão, pois a cadeia de fallback da loja receptora pode cobrir as localidades ausentes. Consulte [Idiomas e fallback](#idiomas-e-fallback).

Para rejeitar a solicitação, selecione **Recusar**. A solicitação passa a exibir o status **Convite recusado**.

Após a conexão, a loja de origem aparece em **Lojas conectadas** e suas entradas ficam disponíveis como conteúdo somente leitura. No caso de entradas de outra conta, **Editar entrada** fica desabilitado na visualização da referência.

> ⚠️ Ao se conectar, a conta receptora aceita que as atualizações publicadas pela conta de origem fiquem disponíveis em seus storefronts sem uma etapa adicional de revisão ou aprovação.

## Usar conteúdo compartilhado

Depois que o compartilhamento está ativo, você pode:

- Abrir uma entrada em uma branch.
- Selecionar o campo de referência ou a seção de referência.
- Pesquisar uma entrada em **Lojas conectadas**.
- Selecionar a entrada e confirmar.
- Revisar e publicar a alteração por meio do fluxo de trabalho habitual de branches.

O seletor inclui apenas as entradas permitidas pela conexão de compartilhamento e pelos tipos de conteúdo aceitos pelo campo de referência.

Se o seletor não permitir que você selecione uma entrada, verifique se:

- A entrada está disponível na visualização Todos os conteúdos.
- A entrada pertence a outra loja que não foi compartilhada com a loja atual.
- A entrada foi excluída na branch atual.
- O campo de referência aceita apenas outros tipos de conteúdo.
- A referência criaria uma cadeia circular.
- A referência excederia a profundidade máxima de aninhamento de cinco entradas.

O CMS verifica referências circulares e a profundidade de aninhamento tanto no seletor quanto ao salvar.

Se faltarem entradas de uma loja compartilhada, verifique se o compartilhamento está ativo e se não está **Pendente**, recusado, cancelado ou interrompido. Confirme também que a entrada de origem está publicada em `main` e que seu tipo de conteúdo é aceito pelo campo de referência.

## Regras de versões e branches para conteúdo referenciado

O CMS segue estas regras para decidir qual versão de uma entrada referenciada aparece nos storefronts e nas visualizações:

- Os storefronts sempre exibem a versão mais recente da entrada referenciada publicada em `main`.
- Dentro da mesma conta, a visualização do editor pode exibir as alterações da entrada referenciada feitas na mesma branch.

## Idiomas e fallback

Em conteúdo referenciado, cada entrada segue suas regras de fallback de localidade de acordo com a configuração da loja à qual pertence, independentemente da conta de origem do conteúdo.

### Caso de uso

Suponha que você tenha uma página com conteúdo referenciado de três lojas, todas com regras de fallback de localidade diferentes. O conteúdo é exibido de acordo com as regras da loja que o criou, para preservar a intenção original do conteúdo.

- Loja A:
  - Inglês (padrão)
  - Espanhol (usa inglês como fallback)
  - Português (usa inglês como fallback)
- Loja B:
  - Espanhol (padrão)
  - Inglês (usa espanhol como fallback)
  - Francês (usa espanhol como fallback)
- Loja C:
  - Português (padrão)
  - Inglês (usa português como fallback)
  - Espanhol (usa português como fallback)

A loja A atende às páginas dos compradores, enquanto as lojas B e C compartilham conteúdo (origem) com a loja A (receptora).

Cenários:

- Um comprador navegando em inglês:
  - O conteúdo referenciado da loja B pode usar o espanhol como fallback se não houver conteúdo disponível em inglês.
  - O conteúdo referenciado da loja C pode usar o português como fallback se não houver conteúdo disponível em inglês.
- Um comprador navegando em espanhol:
  - O conteúdo referenciado da loja B não apresenta risco.
  - O conteúdo referenciado da loja C pode usar o português como fallback se não houver conteúdo disponível em espanhol.
- Um comprador navegando em português:
  - O conteúdo referenciado da loja B não é exibido, pois o português não está disponível.
  - O conteúdo referenciado da loja C não apresenta risco.
- Os compradores não conseguem navegar em francês, pois ele não está disponível na loja A, embora haja conteúdo disponível na loja B.

Conforme descrito em [Conectar ou recusar a loja compartilhada](#etapa-2-conectar-ou-recusar-a-loja-compartilhada), um aviso de localidade não bloqueia a conexão, pois a cadeia de fallback da loja receptora pode cobrir as localidades ausentes.

Antes de conectar, compare as localidades solicitadas e a cadeia de fallback da loja receptora com o conteúdo disponível nas lojas de origem. Adicione as traduções ausentes ou ajuste a configuração de fallback quando necessário.

Para mais informações, consulte [Configurar localidades](/pt/docs/tutorials/configurar-localidades) e [Estratégias de fallback de localidade](/pt/docs/tutorials/entendendo-as-regras-de-fallback-de-localidade).

## Interromper o compartilhamento

Para uma conexão ativa, abra o menu de ações em **Compartilhamento de conteúdo** e selecione **Interromper compartilhamento**. Qualquer uma das contas pode interromper o compartilhamento entre contas.

Quando o compartilhamento é interrompido:

- As alterações são propagadas com atraso devido ao cache.
- As referências afetadas são omitidas das respostas, mas o restante de cada página continua carregando.
- Os ponteiros de referência permanecem salvos nas entradas receptoras, mas não são renderizados.
- Se o compartilhamento for ativado novamente, as mesmas referências são resolvidas sem a necessidade de editar as entradas.
