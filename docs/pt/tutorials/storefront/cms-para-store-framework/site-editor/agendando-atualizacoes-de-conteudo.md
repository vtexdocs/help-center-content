---
title: 'Agendar atualizações de conteúdo'
id: 5L93gED3wgSRoWpFJlJ2ns
status: PUBLISHED
createdAt: 2021-10-28T18:52:57.668Z
updatedAt: 2026-12-02T19:17:00.000Z
publishedAt: 2023-03-27T13:53:54.461Z
firstPublishedAt: 2021-12-16T17:04:14.266Z
contentType: tutorial
productTeam: VTEX IO
author: 1DedyaVUPp5wLAvjY7wKKv
slugEN: scheduling-content-updates
legacySlug: agendando-atualizacoes-de-conteudo
locale: pt
subcategoryId: 9Arh3cJIOYlfSD1MUC2h3
---

Depois de [criar uma nova versão de conteúdo](/pt/docs/tutorials/gerenciando-versoes-de-conteudo), você pode agendar a publicação dela na sua loja por meio do recurso **Visibilidade**.

O recurso **Visibilidade** permite ativar a nova versão do conteúdo imediatamente, programar a publicação ou programar a desativação. Você também pode escolher onde aplicar a nova versão: em uma rota (**esta URL**) ou em rotas que compartilham o mesmo template (**este template**).

> ⚠️ A atualização agendada pode demorar até 30 minutos para ser efetivada e aparecer na sua loja.

Para ativar uma nova versão de conteúdo na sua loja, siga os passos a seguir. Neste exemplo, usamos o bloco [`Slider-Layout`](https://developers.vtex.com/vtex-developer-docs/docs/vtex-slider-layout):

1. No Admin VTEX, acesse **Storefront > Site Editor**.
2. Clique no bloco desejado (por exemplo, `Slider-Layout`).
3. Clique em **VERSÕES**.
4. Clique no conteúdo que deseja publicar.
5. Na seção **Visibilidade**, selecione quando o conteúdo será ativado:

    - **Ative agora:** o conteúdo será ativado imediatamente.
    - **Definir uma data de início:** programe a data e a hora para ativar o conteúdo.
    - **Definir uma data de fim:** programe a data e a hora para desativar o conteúdo. Assim que o conteúdo for desativado, o bloco volta ao conteúdo padrão definido no seu tema.

    > ⚠️ Se você não selecionar nenhuma opção da seção **Visibilidade**, a nova versão fica apenas salva e não é publicada na sua loja.

6. Depois de selecionar quando o conteúdo estará disponível, escolha onde deseja aplicá-lo:

    - **Esta URL:** o conteúdo está disponível apenas para uma rota de sua escolha.
    - **Este template:** o conteúdo está disponível para todas as rotas com o mesmo template.

7. Depois de configurar a seção **Visibilidade**, clique em `Salvar`.
