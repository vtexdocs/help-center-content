---
title: "Configurar SEO via CMS"
createdAt: "2026-11-26T17:08:52.219Z"
updatedAt: "2026-11-26T17:08:52.219Z"
contentType: tutorial
productTeam: CMS
slugEN: cms-configuring-seo
locale: pt
---

O SEO (Search Engine Optimization) ajuda sua loja a se posicionar melhor nos resultados de busca orgânica e a atrair visitantes mais qualificados. Em lojas FastStore que usam o [CMS](https://help.vtex.com/pt/docs/tutorials/cms-visao-geral), você pode configurar as opções de SEO, como título da página, meta descrição e URL canônica, diretamente no Admin VTEX, sem alterar o código da loja.

Os campos disponíveis dependem do tipo de conteúdo da página (página inicial, landing page, página de produto ou PLP). Este tutorial explica como acessar as configurações de SEO e descreve cada campo por tipo de conteúdo.

> ℹ️ Este tutorial é destinado a lojas que usam o [CMS](https://help.vtex.com/pt/docs/tutorials/cms-visao-geral). Para o Headless CMS (Legacy), consulte [Configurando SEO via Headless CMS (Legacy)](https://help.vtex.com/pt/docs/tutorials/configurando-seo-via-headless-cms) e, para o Store Framework, consulte [Configurando SEO em sua loja Store Framework](https://help.vtex.com/pt/docs/tutorials/configurando-seo-em-sua-loja).

## Antes de começar

Confira os requisitos abaixo para garantir que você consiga concluir a configuração:

- Verifique se sua loja FastStore já está configurada para usar o [CMS](https://help.vtex.com/pt/docs/tutorials/cms-visao-geral).
- Verifique se seu usuário tem o [perfil de acesso](https://help.vtex.com/pt/docs/tutorials/perfis-de-acesso-e-permissoes) **Content Editor** ou **Content Administrator** para publicar as alterações.

  > ⚠️ Um usuário com o perfil **Content Producer** pode editar os campos de SEO em uma branch, mas não pode publicá-los.

- Tenha em mãos o tipo de conteúdo e a entrada que você quer configurar (página inicial, landing page, página de produto ou PLP) ou esteja pronto para criar uma nova.
- Reúna as informações de SEO da página, como título, meta descrição e URL canônica.

## Passo a passo

1. No Admin VTEX, acesse **Storefront > Todos os conteúdos**.
2. Selecione o tipo de conteúdo da página que você quer configurar: página inicial, landing page, página de produto ou PLP.
3. Abra a entrada desejada ou crie uma nova.
4. Acesse a seção **SEO** e preencha os campos conforme necessário. Consulte [Campos de SEO por tipo de conteúdo](#campos-de-seo-por-tipo-de-conteudo) para mais informações sobre cada campo.
5. Salve e publique a entrada.

## Campos de SEO por tipo de conteúdo

Cada tipo de conteúdo tem seu próprio conjunto de campos de SEO. Use as seções abaixo para ver quais campos estão disponíveis para a página que você está configurando, a função de cada um e um exemplo de valor.

> ℹ️ Os campos abaixo são os que você preenche no CMS. Com base neles, a FastStore gera automaticamente os [dados estruturados](https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data) dessas páginas, então você não precisa editar o código da loja.

### Página inicial

A página inicial é o principal ponto de entrada da sua loja. Use os campos a seguir para definir como ela aparece nos resultados de busca:

| Campo            | Descrição                                                                                                                                       | Exemplo                                    |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------ |
| Caminho          | Caminho da URL para acessar a página. `/` é a página inicial principal. Outro caminho cria uma página adicional com o layout da página inicial. | `/`                                        |
| Título da página | Título exibido na aba do navegador e usado pelos buscadores.                                                                                    | Minha Loja                                 |
| Meta descrição   | Descrição resumida da página, exibida pelos buscadores nos resultados de busca.                                                                 | Confira as melhores ofertas em eletrônicos |
| URL canônica     | Versão principal da página, usada pelos buscadores para evitar conteúdo duplicado.                                                              | `https://www.mystore.com`                  |

#### Organização

A seção de SEO da página inicial também tem os campos de **Organização**, que descrevem sua empresa para os buscadores por meio dos [dados estruturados de Organization](https://developers.google.com/search/docs/appearance/structured-data/organization). Para preenchê-los, clique no elemento **Organização** na seção de SEO. Um painel lateral é aberto com os seguintes campos:

| Campo                                    | Descrição                                                                                                                    | Obrigatório | Exemplo                                 |
| ---------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- | ----------- | --------------------------------------- |
| Nome da organização                      | Nome da sua empresa.                                                                                                         | ✅           | Minha Loja                              |
| Razão social da organização              | Razão social da sua empresa.                                                                                                 | ❌           | Minha Loja Ltda.                        |
| ID da organização                        | Referência única da organização. Pode ser um valor descritivo ou uma URL completa.                                           | ❌           | `https://www.mystore.com/#organization` |
| URL da organização                       | URL do site da sua empresa.                                                                                                  | ✅           | `https://www.mystore.com`               |
| URLs da organização                      | Outras URLs que representam sua empresa, como perfis em redes sociais. Clique em **Adicionar item** para adicionar cada uma. | ❌           | `https://www.instagram.com/mystore`     |
| URL do logotipo da organização           | URL de um logotipo que representa sua empresa.                                                                               | ❌           | `https://www.mystore.com/logo.png`      |
| Objeto de imagem/logotipo da organização | Detalhes do logotipo como um objeto de imagem.                                                                               | ❌           | \-                                      |
| Email da organização                     | Endereço de email para contato com sua empresa.                                                                              | ❌           | `contact@mystore.com`                   |
| Telefone da organização                  | Telefone da empresa, incluindo o código do país e o DDD.                                                                     | ❌           | `+1 555 123 4567`                       |
| Endereço da organização                  | Endereço físico da sua empresa.                                                                                              | ❌           | \-                                      |

### Landing page

Landing pages são páginas personalizadas, como páginas de campanhas ou promoções, que você cria no CMS. Use os campos a seguir para definir a URL dessas páginas e como elas aparecem nos resultados de busca:

| Campo            | Descrição                                                                          | Obrigatório | Exemplo                                  |
| ---------------- | ---------------------------------------------------------------------------------- | ----------- | ---------------------------------------- |
| Slug             | Caminho da URL em que a landing page ficará acessível no site.                     | ✅           | `/summer-sale`                           |
| Título da página | Título exibido na aba do navegador e usado pelos buscadores.                       | ❌           | Liquidação de verão                      |
| Meta descrição   | Descrição resumida da página, exibida pelos buscadores nos resultados de busca.    | ❌           | Até 50% de desconto em produtos de verão |
| URL canônica     | Versão principal da página, usada pelos buscadores para evitar conteúdo duplicado. | ❌           | `https://www.mystore.com/summer-sale`    |

### Página de produto (PDP)

As URLs das páginas de produto são geradas a partir do Catálogo. O título da página e a meta descrição são definidos nas configurações do produto no Catálogo. Consulte [Configuring SEO for PLPs and PDPs](https://developers.vtex.com/docs/guides/faststore/seo-configuring-seo-for-plp-and-pdp).

| Campo | Descrição                                                                                                                                                                                | Exemplo           |
| ----- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------- |
| Slug  | Opcional. Deixe vazio para aplicar o layout padrão a todas as páginas de produto ou informe o caminho de um produto existente para aplicar um layout personalizado apenas a essa página. | `/product-name/p` |

### Página de lista de produtos (PLP)

As URLs das páginas de lista de produtos (PLPs), incluindo as Category Landing Pages (CLPs) e as Subcategory Landing Pages (SCLPs), são geradas a partir da árvore de categorias do Catálogo. O título da página e a meta descrição são definidos nas configurações da categoria no Catálogo. Consulte [Configuring SEO for PLPs and PDPs](https://developers.vtex.com/docs/guides/faststore/seo-configuring-seo-for-plp-and-pdp).

| Campo | Descrição                                                                                                                                                                                     | Exemplo                 |
| ----- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------- |
| Slug  | Opcional. Deixe vazio para aplicar o layout padrão a todas as páginas de categoria ou informe o caminho de uma categoria existente para aplicar um layout personalizado apenas a essa página. | `/category/subcategory` |

> ⚠️ Em PLPs e páginas de produto, o slug não cria uma URL. Ele deve corresponder a um caminho que já existe no Catálogo. Para saber como a FastStore seleciona os layouts, consulte [Multiple page templates](https://developers.vtex.com/docs/guides/faststore/headless-cms-multiple-page-template).

### Página de busca

A página de resultados de busca não tem campos de SEO no CMS. Por padrão, ela é configurada com `noindex` e `nofollow`, para que os buscadores não a indexem. O título da página e a meta descrição são gerados automaticamente a partir do termo buscado, por exemplo, "Products for: shoes".

#### URL canônica para PLPs filtradas

Quando os compradores aplicam filtros, a FastStore os adiciona à URL da PLP como parâmetros de consulta (query parameters), o que gera URLs longas e menos otimizadas para SEO. No entanto, a FastStore define a URL canônica apontando para a PLP sem filtros, Isso consolida o SEO na página principal da categoria e evita conteúdo com duplicidade.

Exemplo:

- **URL do navegador com filtros aplicados:** `https://www.mystore.com/category/subcategory?color=white&sort=price_asc&page=0`
- **URL canônica:** `https://www.mystore.com/category/subcategory`