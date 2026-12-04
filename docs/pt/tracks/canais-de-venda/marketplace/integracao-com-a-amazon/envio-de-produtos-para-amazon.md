---
title: 'Envio de produtos à Amazon'
id: 5xklf2wSdeztQh4iy5kJvD
status: PUBLISHED
createdAt: 2019-02-28T23:12:40.204Z
updatedAt: 2026-12-04T18:30:00.000Z
publishedAt: 2025-04-29T20:20:12.544Z
firstPublishedAt: 2019-02-28T23:13:35.624Z
contentType: trackArticle
productTeam: Channels
slugEN: sending-products-to-amazon
locale: pt
trackId: 6sgd4Pagy3wNsWKBvmIFrP
trackSlugEN: integracao-com-a-amazon
order: 7
---

Feitas as configurações iniciais da integração, é necessário enviar os produtos para o catálogo da Amazon. Para habilitar o processo de catalogação dos produtos na Amazon, permitindo que os mesmos fiquem disponíveis para venda, o seller precisará cadastrar  os produtos da sua loja VTEX utilizando a [Publicação de produtos Amazon](/pt/docs/tutorials/publicacao-de-produtos-amazon).

> ℹ️ Todos os produtos precisam ter [Estoque](/pt/docs/tutorials/estoque) e [Preço](/pt/docs/tracks/modulo-de-precos-visao-geral) configurados antes de serem enviados ao marketplace.

Para cadastrar os produtos da sua loja, é necessário configurar o [campo](/pt/docs/tutorials/adicionar-ou-editar-produto) EAN dos produtos que você deseja enviar para a Amazon.  

## EAN

O catálogo da Amazon exige que os produtos enviados tenham o [EAN](https://sellercentral.amazon.com.br/learn/courses?ref_=su_course_accordion&moduleId=71d0b122-4e43-4547-a05a-04517e8f41a2&courseId=959bc7cb-2866-499c-b24a-8d3f6def1306&modLanguage=Portuguese&videoPlayer=youtube), para que eles possam juntar os produtos de todos os sellers. Portanto, certifique-se que seus produtos estão com EANs válidos cadastrados antes de configurar a integração.  

No entanto, há situações em que a [Amazon isenta o lojista de enviar o EAN](https://sellercentral.amazon.com.br/gp/help/200426310). Neste caso, a isenção deve ser configurada na Amazon.

## Atualização de preço e estoque

Depois que os produtos são publicados na Amazon, a atualização de preço e estoque é feita pelos fluxos padrão da VTEX. Você não precisa reenviar os produtos: as alterações feitas nos fluxos abaixo são sincronizadas com a Amazon pela integração.

- **Preço:** [Alterar preço de SKU](/pt/docs/tutorials/alteracao-de-preco-de-sku) ou [Exportação e importação via planilha de preços](/pt/docs/tracks/exportacao-e-importacao-via-planilha-de-precos).
- **Estoque:** [Atualização da quantidade de itens em estoque](/pt/docs/tutorials/atualizacao-da-quantidade-de-itens-em-estoque) ou [Importar e exportar planilha de estoque](/pt/docs/tutorials/importando-e-exportando-planilha-de-estoque).

> ⚠️ A Amazon recebe apenas o que está vinculado à [política comercial](/pt/docs/tutorials/como-funciona-uma-politica-comercial) (canal de vendas) configurada na integração. Preços e estoques alterados em outras políticas comerciais não são sincronizados com a Amazon.

### Particularidades do conector

- **Estoque mínimo:** se o saldo do SKU for igual ou menor que o valor definido no campo **Estoque mínimo** da [configuração da integração](/pt/docs/tracks/configurar-a-integracao-da-amazon), a VTEX envia saldo 0 para a Amazon e o anúncio é bloqueado. Saiba mais em [Controle de estoque mínimo para integrações](/pt/docs/tutorials/controle-de-estoque-minimo-para-integracoes).
- **Enviar preço para a Amazon:** quando esse campo da configuração está em `OFF`, a integração não envia os preços da VTEX e a Amazon passa a usar os preços definidos no sistema dela. Com `ON`, os preços da VTEX são enviados e sobrescrevem os preços da Amazon.

### Acompanhar as atualizações

Para acompanhar o envio de preço e estoque, acesse **Marketplace > Conexões > Preço** ou **Marketplace > Conexões > Inventário** no Admin VTEX. Cada linha da lista mostra o ID da solicitação, o afiliado, o status e a data de processamento. Ao expandir uma linha, você vê os detalhes do que foi enviado, como o preço e o resultado do processamento.

![Lista de atualizações de preço no Admin VTEX](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tracks/canais-de-venda/marketplace/integracao-com-a-amazon/envio-de-produtos-para-amazon_1.png)

![Lista de atualizações de estoque no Admin VTEX](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tracks/canais-de-venda/marketplace/integracao-com-a-amazon/envio-de-produtos-para-amazon_2.png)

### Reprocessar uma atualização com erro

Se uma solicitação aparecer com o status **Processado com erro**, expanda a linha, clique em `Ações` e depois em `Reprocessar` para enviar a atualização novamente. Caso o erro persista, consulte [Erros de integração de produtos Amazon](/pt/docs/tracks/erros-de-integracao-de-produtos-amazon).
