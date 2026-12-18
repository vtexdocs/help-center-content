---
title: 'Como utilizar Subtemplates'
id: tutorials_577
status: PUBLISHED
createdAt: 2017-04-27T21:59:46.725Z
updatedAt: 2026-12-04T17:00:00.000Z
publishedAt: 2023-03-29T15:25:52.828Z
firstPublishedAt: 2017-04-27T23:03:40.959Z
contentType: tutorial
productTeam: Marketing & Merchandising
author: authors_84
slugEN: subtemplates
legacySlug: subtemplates
locale: pt
subcategoryId: 2g6LxtasS4iSeGEqeYUuGW
---

> ⚠️ Tutorial válido apenas para lojas CMS Portal (Legado).

Subtemplates são blocos de HTML reutilizáveis. Você cria o bloco uma vez e o chama em quantos templates de página precisar, em vez de copiar o mesmo código em cada um. Ao editar o subtemplate, a alteração vale para todos os templates de página que o utilizam.

Por exemplo, você pode criar um subtemplate para o rodapé da loja e inseri-lo em todos os templates de página.

Para criar um subtemplate, siga estas instruções:

1. No Admin VTEX, acesse **Storefront > Layout > CMS** e clique na pasta **HTML Templates > Subtemplates**.
2. Clique em **new subtemplate** (novo subtemplate).
3. Preencha o campo **Template Name** (nome do template).
4. Cole seu código no campo **Template XHTML** (XHTML do template).
5. Clique em `Save Template` (salvar template).

Para referenciar um subtemplate dentro de um template de página, utilize a sintaxe a seguir:

`<vtex:template id="nome-do-id" />`

Preencha o atributo `id` com o nome dado ao subtemplate.
