---
title: "Reutilizar conteúdo com referências"
createdAt: 2026-12-09T12:00:00.000Z
updatedAt: 2026-12-09T15:15:00.000Z
contentType: tutorial
productTeam: CMS
slugEN: reusing-content-with-references
locale: pt
---

Uma referência conecta um campo de uma entrada a um conteúdo gerenciado em outra entrada. Por exemplo, várias páginas podem fazer referência a um único aviso legal, em vez de armazenar cópias separadas do mesmo texto.

A entrada referenciada continua independente das páginas que a utilizam. Quando você a atualiza e publica a alteração em `main`, todas as referências exibem o conteúdo aprovado mais recente. Não é necessário editar nem publicar novamente cada página.

## Caso de uso: Reutilizar um aviso legal

Suponha que várias páginas de produto precisem exibir o mesmo aviso legal:

1. Um operador de conteúdo cria o aviso legal e o publica em `main`.
2. Em uma branch, o operador abre cada página de produto e seleciona o aviso no campo de referência.
3. Um Content Editor revisa a branch e faz merge.

Mais tarde, quando o texto legal mudar, o operador edita apenas a entrada do aviso. Depois que essa atualização passar por merge em `main`, todas as páginas de produto exibem automaticamente o novo texto.

![reference-overview](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/en/tutorials/storefront/cms/reusing-content-with-references/reference-overview-same-store.png)

Este guia explica como adicionar e gerenciar referências dentro da mesma loja. Para reutilizar entradas de outra loja ou conta, consulte [Compartilhar conteúdo referenciado entre lojas e contas](/pt/docs/tutorials/compartilhar-conteudo-referenciado-entre-lojas-e-contas).

## Antes de começar

Certifique-se de que:

- Um desenvolvedor configurou um campo de referência para o tipo de conteúdo relevante. Para ver as instruções do schema, incluindo os tipos de conteúdo aceitos, consulte [Reusing content with references](https://developers.vtex.com/docs/guides/cms-content-referencing) no Developer Portal.
- A entrada que você deseja referenciar existe e está publicada em `main`.
- Você tem um [perfil de acesso do CMS](/pt/docs/tutorials/cms-perfis-de-acesso-e-permissoes) com acesso ao editor de conteúdo. Qualquer um desses perfis pode adicionar, alterar ou remover referências e pesquisar entradas. Para publicar, é necessário ter o perfil ou as permissões de Content Editor ou Content Administrator.

## Adicionar uma referência

Para adicionar uma referência:

1. No Admin VTEX, acesse **Storefront > Conteúdo > Todos os conteúdos**.
2. Abra uma entrada existente ou crie uma nova em que você deseja reutilizar conteúdo.
3. Adicione a referência de uma das seguintes formas:

   - Para um campo, selecione o campo de referência configurado pela sua equipe de desenvolvimento.
   - Para uma lista de seções, abra o seletor de seções e escolha a opção de referência.

4. Pesquise a entrada que você deseja referenciar. O seletor lista apenas as entradas cujo tipo de conteúdo é aceito pelo campo.
5. Selecione a entrada e confirme.
6. Revise a página e salve-a em uma branch. Para mais informações, consulte [Versões e branches](/pt/docs/tutorials/gerenciando-versoes-e-branches).
7. Quando a alteração estiver pronta, faça merge da branch em `main`.

O conteúdo referenciado aparece na posição configurada da página.

Se o seletor não permitir que você encontre ou selecione uma entrada, verifique se:

- A entrada está disponível na visualização Todos os conteúdos.
- A entrada foi excluída na branch atual.
- O campo de referência aceita apenas outros tipos de conteúdo.
- A referência criaria uma cadeia circular.
- A referência excederia a profundidade máxima de aninhamento de cinco entradas.

O CMS verifica referências circulares e a profundidade de aninhamento tanto ao selecionar uma entrada quanto ao salvar.

## Visualizar e editar conteúdo referenciado

O CMS exibe o conteúdo referenciado dentro da entrada que você está editando. Essa visualização é somente leitura.

Para alterar o conteúdo, abra diretamente a entrada referenciada, edite-a em uma branch e faça merge da alteração em `main`. Todas as páginas que fazem referência à entrada passam a exibir a atualização sem precisar ser publicadas novamente.

> ⚠️ Antes de publicar uma atualização em uma entrada muito reutilizada, verifique onde ela é referenciada. A alteração pode afetar várias páginas ao mesmo tempo.

## Comportamento das branches dentro da mesma loja

Ao visualizar uma entrada em uma branch, o CMS determina qual versão da entrada referenciada exibir:

![reference-branch-preview-behavior](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/en/tutorials/storefront/cms/reusing-content-with-references/reference-branch-preview-behavior.png)

- Se a entrada referenciada foi alterada na branch atual, a visualização mostra a versão da branch.
- Se ela não foi alterada na branch atual, a visualização mostra a versão de `main`.
- Se ela foi excluída na branch atual, a visualização não exibe conteúdo referenciado.

O storefront em produção sempre exibe a versão mais recente publicada em `main`.

## Idiomas e fallback

A entrada referenciada é solicitada na mesma localidade da página. Cada entrada aplica suas próprias regras de fallback de localidade. A página mantém sua configuração de fallback, enquanto a entrada referenciada usa seus próprios valores localizados.

Antes de reutilizar uma entrada, verifique se ela oferece suporte às localidades usadas pelas páginas que a referenciam. Para mais informações, consulte [Estratégias de fallback de localidade](/pt/docs/tutorials/entendendo-as-regras-de-fallback-de-localidade).

## Verificar onde o conteúdo é usado

Ao abrir uma entrada referenciada por outras entradas, o painel **Referenciado por** mostra onde ela é usada. Consulte essa lista antes de alterar ou excluir conteúdo compartilhado.

![referenced-by-entry](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/en/tutorials/storefront/cms/reusing-content-with-references/referenced-by-entry.gif)

No caso de referências de outras contas, a conta de origem vê apenas o número de entradas externas que usam o conteúdo. Os nomes e IDs das entradas da conta receptora não são exibidos.

Ao excluir uma entrada referenciada, o CMS avisa quantas entradas fazem referência a ela e explica que elas exibirão um campo vazio. A exclusão ainda é permitida. Os storefronts exibem o campo afetado em branco, enquanto o restante de cada página continua carregando.

## Excluir conteúdo referenciado

O CMS avisa quando você tenta excluir uma entrada que ainda está referenciada. O aviso mostra quantas entradas fazem referência a ela e identifica as entradas afetadas, mas não impede a exclusão.

Se você continuar:

- A área referenciada não exibe conteúdo.
- O restante de cada página continua carregando.
- A referência permanece salva na entrada que a utiliza.

Para restaurar o conteúdo, restaure a entrada excluída ou substitua a referência por outra entrada.

Se um campo referenciado estiver vazio sem que tenha ocorrido uma exclusão recente, verifique se a entrada referenciada está publicada em `main` e disponível na localidade solicitada.
