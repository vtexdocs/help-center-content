---
title: 'Anúncios Story no VTEX Ads'
createdAt: 2026-12-17T00:00:00.000Z
updatedAt: 2026-12-17T00:00:00.000Z
contentType: tutorial
productTeam: Ads
slugEN: vtex-ads-story-ads
locale: pt
---

Os anúncios **Story** do **[VTEX Ads](/pt/docs/tracks/retail-media)** são vídeos verticais no formato 9:16 que aparecem em um carrossel na loja do publisher. Cada vídeo pode levar o cliente a um produto da loja ou a um link do anunciante.

> ℹ️ O formato **Story** está disponível em Early Access (Open Beta) no Brasil e nos demais países da América Latina. Por padrão, o formato vem desativado.

No carrossel padrão, apenas o card em destaque reproduz o vídeo. Os demais mostram as capas dos vídeos.

![Carrossel na loja com três cards verticais, o vídeo de um creme facial em destaque no centro e setas nas laterais para navegar entre os anúncios.](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/retail-media/anuncios-story-no-vtex-ads_1.png)

Ao selecionar o card em destaque em uma tela grande, o cliente abre um mini player que pode expandir. Em telas menores, o vídeo já abre no player expandido.

O [publisher e o anunciante](/pt/docs/tutorials/modelos-de-campanha-e-papeis-no-vtex-ads) participam de etapas diferentes. O publisher ativa o formato, autoriza os anunciantes e integra o carrossel à loja. O anunciante cria a campanha e a envia para revisão do publisher.

## Ativar o formato e autorizar anunciantes

Se você é publisher, siga estas etapas:

1. [Abra um chamado no **Suporte VTEX**](/pt/docs/tutorials/abrir-chamados-para-o-suporte-vtex) e solicite a ativação do formato **Story** para sua loja. Se você administra uma rede de anúncios, faça uma única solicitação para toda a rede.
2. Após a ativação, acesse a [plataforma **VTEX Ads**](https://app.ads.vtex.com/) e, em **Configurações > Tipos de anúncio**, selecione **Story**.
3. Em **Configurações > Anunciantes**, adicione **Story** aos tipos de anúncio de cada anunciante que você deseja autorizar.

## Integrar o carrossel à loja

A ativação no **VTEX Ads** não exibe o carrossel na loja. Para isso, peça à equipe de desenvolvimento que [integre o carrossel à vitrine da loja](#saiba-mais). Defina com a equipe:

- **Local de exibição:** escolha onde o carrossel vai aparecer e dê um nome a esse espaço (placement) na integração. O [cadastro do placement no **VTEX Ads**](https://app.ads.vtex.com/retail-media/placements) é opcional e permite acompanhar o desempenho por local de exibição. Atualmente, todos os placements de **Story** da loja recebem os mesmos anúncios.
- **Quantidade de anúncios:** defina na integração quantos **Stories** o carrossel deve solicitar. Se houver menos **Stories** disponíveis do que a quantidade solicitada, o carrossel exibirá menos anúncios.

## Criar uma campanha de Story

Se você é anunciante, confirme com o publisher se ele já autorizou o formato para sua conta. Cada campanha inclui um único **Story**. Prepare os seguintes arquivos:

| Arquivo | Requisitos |
| :---- | :---- |
| **Vídeo** | MP4 vertical, proporção 9:16, resolução de 1080 × 1920 pixels, codec H.264 e duração de até 60 segundos, com ou sem som. |
| **Capa** | Imagem JPG de 1080 × 1920 pixels. O card exibe a capa até o início da reprodução. |

Com os arquivos prontos, siga estas etapas:

1. No **VTEX Ads**, acesse **Criar campanha** e selecione **Story** em **Tipo de campanha**.
2. Em **Mídia do Story e destino**, envie o vídeo e a capa.
3. Escolha o destino do anúncio:
   - **Produto:** selecione o produto que deseja anunciar. O cliente pode acessar a página do produto ou adicioná-lo ao carrinho pelo player, se a loja oferecer essa opção e o SKU estiver disponível.
   - **Link de destino:** informe o link e defina o texto da chamada para ação. Esse texto aparece no botão do card e do player. Sem o texto, o botão não aparece. Em **Produtos para atribuição**, clique em `Adicionar` e selecione os produtos cujas vendas o **VTEX Ads** deve atribuir ao anúncio. Essa lista é opcional, mas, sem ela, o anúncio com link não gera conversões.
4. Envie a campanha para [aprovação do publisher](/pt/docs/tutorials/aprovacao-de-campanhas-e-criativos-no-vtex-ads).

> ⚠️ Confira o vídeo, a capa, o destino e os produtos para atribuição antes de enviar a campanha. Depois do envio, não é possível alterar esses itens.

No exemplo a seguir, o botão `Confira` abre o link definido pelo anunciante.

![Player expandido sobre a loja, com o botão Confira na parte inferior do vídeo e setas para navegar entre os Stories.](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/retail-media/anuncios-story-no-vtex-ads_2.png)

## Revisar a campanha

Se você é publisher, acesse **Revisão de campanhas** no **VTEX Ads** e siga o procedimento de [revisão e aprovação de campanhas e criativos](/pt/docs/tutorials/como-revisar-e-aprovar-campanhas-e-criativos-no-vtex-ads). A campanha de **Story** só pode entrar no ar após sua aprovação.

## Entender as métricas e a cobrança

O **VTEX Ads** cobra os anúncios **Story** por **CPM** (custo por mil impressões). Apenas as **impressões** geram cobrança. A plataforma também registra **visualizações** e **cliques**, sem custo adicional. Para saber quando a plataforma registra cada evento, consulte [Métricas e cobrança de anúncios **Story**](/pt/docs/tutorials/metricas-e-atribuicao-do-vtex-ads#metricas-e-cobranca-de-anuncios-story).

As **conversões** vêm da integração de conversões que a loja já utiliza. Para entender como a plataforma atribui as vendas aos anúncios, consulte o [modelo de atribuição do **VTEX Ads**](/pt/docs/tutorials/metricas-e-atribuicao-do-vtex-ads#modelo-de-atribuicao).

## Saiba mais

Consulte no **Developer Portal** o guia adequado à implementação da loja:

- [Pacote **VTEX Ads Stories**](https://developers.vtex.com/docs/guides/vtex-ads-stories-package-quickstart)
- [Integração personalizada pela API do **VTEX Ads**](https://developers.vtex.com/docs/guides/integrating-story-ads)
- [Plugin para **FastStore**](https://developers.vtex.com/docs/guides/faststore/storefront-features-implementing-vtex-ads-stories-in-faststore)
- [Aplicativo para **VTEX IO**](https://developers.vtex.com/docs/apps/vtex.vtex-ads)
