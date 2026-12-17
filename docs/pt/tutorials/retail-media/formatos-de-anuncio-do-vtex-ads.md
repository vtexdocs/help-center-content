---
title: 'Formatos de anúncio do VTEX Ads'
createdAt: 2026-12-17T00:00:00.000Z
updatedAt: 2026-12-17T00:00:00.000Z
contentType: tutorial
productTeam: Ads
slugEN: vtex-ads-ad-formats
locale: pt
---

Um formato de anúncio define o que o cliente vê e o que o anunciante precisa fornecer para criar a campanha. Os formatos de anúncio do **[VTEX Ads](/pt/docs/tracks/retail-media)**, também chamados de tipos de anúncio, são agrupados por canal.

Este artigo compara os formatos de anúncio dos canais onsite e offsite. Ele ajuda anunciantes a escolher o formato de cada campanha e publishers a decidir quais formatos oferecer.

> ℹ️ Para a definição dos papéis de anunciante e publisher citados neste artigo, consulte [Papéis e atribuições em Retail Media](/pt/docs/tracks/papeis-e-atribuicoes-em-retail-media).

## Canais e formatos de anúncio

Para a definição de cada canal, consulte [Estratégias de Retail Media](/pt/docs/tracks/retail-media#estrategias-de-retail-media). Cada formato de anúncio pertence a um dos seguintes canais:

- **Onsite:** canais digitais do publisher, como site e app. Inclui **Produtos patrocinados**, **Banner**, **Vídeo**, **Marcas patrocinadas - Imagem**, **Marcas patrocinadas - Vídeo** e **Story**.
- **Offsite:** sites e apps fora da loja que recebe o tráfego. Inclui **Banner offsite**.

## Comparação dos formatos de anúncio

A tabela a seguir compara os formatos de anúncio e usa, na coluna **Cobrança**, as siglas **CPC** (custo por clique) e **CPM** (custo por mil impressões):

| Formato de anúncio | Criativo | Cobrança | Onde aparece | Segmentação | Aprovação | Atribuição (clique / visualização) | Disponibilidade |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| **Produtos patrocinados** | Sem criativo. O anúncio usa os dados do produto no catálogo. | **CPC** | Página inicial, busca, categoria, página de produto e página de marca | Pelo contexto de navegação do cliente | Não exige aprovação do publisher | 7 dias / 1 dia | Disponível |
| **Banner** | Imagem JPG ou PNG em um tamanho aceito pelo publisher, URL de destino e produtos vinculados | **CPM** | Página inicial, busca, categoria, página de produto e página de marca | Palavras-chave ou categorias | Aprovação do publisher | 14 dias / 14 dias | Disponível |
| **Vídeo** (banner em vídeo) | Vídeo MP4 em um tamanho aceito pelo publisher e produtos vinculados | **CPM** | Os mesmos locais do **Banner** | Palavras-chave ou categorias | Aprovação do publisher | 14 dias / 14 dias | Disponível |
| **Marcas patrocinadas - Imagem** | Logo, título, descrição, chamada para ação, imagem, produtos e URL de destino | **CPM** e **CPC** | Página inicial, busca, categoria e página de marca | Palavras-chave ou categorias | Aprovação do publisher | 14 dias / 14 dias | Disponível em [campanhas 1:1](/pt/docs/tutorials/modelos-de-campanha-e-papeis-no-vtex-ads) |
| **Marcas patrocinadas - Vídeo** | Os mesmos elementos de **Marcas patrocinadas - Imagem**, com vídeo no lugar da imagem | **CPM** e **CPC** | Página inicial, busca, categoria e página de marca | Palavras-chave ou categorias | Aprovação do publisher | 14 dias / 14 dias | Disponível em campanhas 1:1 |
| **Story** | Vídeo vertical 9:16 e imagem de capa, com especificações fixas | **CPM** | Carrossel de **Story** na loja do publisher | Sem segmentação por contexto | Aprovação do publisher | 14 dias / 14 dias | Early Access (Open Beta), no Brasil e nos demais países da América Latina |
| **Banner offsite** | Banners para canais de mídia externos | **CPM** | Sites e apps parceiros, fora da loja que recebe o tráfego | Definida pela equipe do **VTEX Ads** na criação da campanha | Criação e aprovação pela equipe do **VTEX Ads** | Depende da coleta de dados no varejo de destino | Operado pela equipe do **VTEX Ads** |

Ao ler a tabela, considere os seguintes pontos:

- **Onde aparece:** a coluna indica as páginas em que o formato de anúncio pode ser exibido. Os espaços de cada página que exibem anúncios são os placements definidos pelo publisher. Consulte [Onde os anúncios aparecem](#onde-os-anuncios-aparecem).
- **Aprovação:** em campanhas 1:1, todos os formatos de anúncio, com exceção de **Produtos patrocinados**, passam pela [aprovação do publisher](/pt/docs/tutorials/aprovacao-de-campanhas-e-criativos-no-vtex-ads) antes de serem veiculados. As campanhas de **Banner offsite** são criadas e aprovadas pela equipe do **VTEX Ads**, como descrito em [Campanhas offsite no **VTEX Ads**](/pt/docs/tutorials/campanhas-offsite-no-vtex-ads#como-a-campanha-e-criada). Para saber quem aprova os criativos em cada modelo de campanha, consulte a [matriz de papéis por modelo de campanha](/pt/docs/tutorials/modelos-de-campanha-e-papeis-no-vtex-ads#matriz-de-papeis-por-modelo-de-campanha).
- **Atribuição:** os valores indicam as janelas de atribuição por clique e por visualização. Para entender como elas funcionam, consulte [Janela de atribuição](/pt/docs/tutorials/metricas-e-atribuicao-do-vtex-ads#janela-de-atribuicao).
- **Disponibilidade:** a disponibilidade de um formato de anúncio também depende das configurações do publisher. Consulte [Formatos de anúncio disponíveis em cada conta](#formatos-de-anuncio-disponiveis-em-cada-conta).

## Onsite

### Produtos patrocinados

Em **Produtos patrocinados**, o anunciante escolhe os produtos do catálogo que deseja anunciar e não envia criativo. Cada anúncio corresponde a um SKU, e o **VTEX Ads** exibe apenas produtos com estoque disponível.

A janela de atribuição por clique de **Produtos patrocinados** é de sete dias.

### Banner

No **Banner**, o anunciante envia uma imagem JPG ou PNG em um dos [tamanhos aceitos pelo publisher](#tamanhos-de-midia), define a URL de destino e segmenta a campanha por palavras-chave ou por categorias:

- **Palavras-chave:** na busca, o anúncio só é exibido quando o termo pesquisado é igual à palavra-chave cadastrada.
- **Categorias:** uma campanha segmentada por categoria também é exibida nas subcategorias.

Os produtos vinculados ao anúncio definem quais vendas são atribuídas a ele. Consulte [Mapeamento de produtos](/pt/docs/tutorials/metricas-e-atribuicao-do-vtex-ads#mapeamento-de-produtos).

### Vídeo

O **Vídeo** segue as mesmas regras do **Banner**, com um vídeo MP4 no lugar da imagem. Por padrão, a reprodução é automática e começa sem som.

### Marcas patrocinadas

O anúncio de **Marcas patrocinadas** combina um criativo da marca, o logo e uma vitrine de produtos. O criativo é uma imagem em **Marcas patrocinadas - Imagem** e um vídeo em **Marcas patrocinadas - Vídeo**. Nos dois formatos, o anunciante também define o título, a descrição, a chamada para ação e a URL de destino.

**Marcas patrocinadas** são cobradas por mil impressões (**CPM**) do criativo e por clique (**CPC**) nos produtos exibidos no anúncio. Os dois formatos estão disponíveis em campanhas 1:1.

### Story

O **Story** tem especificações fixas de vídeo e de capa e não usa segmentação por contexto. O formato está disponível em Early Access (Open Beta), e o publisher solicita a ativação ao **Suporte VTEX**.

Para conhecer as especificações, a ativação e a criação de campanhas, consulte [Anúncios **Story** no **VTEX Ads**](/pt/docs/tutorials/anuncios-story-no-vtex-ads).

## Offsite

### Banner offsite

No **Banner offsite**, os banners são exibidos em sites e apps parceiros, fora da loja que recebe o tráfego. A equipe do **VTEX Ads** cria a campanha, define o publisher de mídia e o [varejo de destino](/pt/docs/tutorials/varejo-de-destino) e aprova a campanha. Para solicitar uma campanha, o anunciante entra em contato com a equipe do **VTEX Ads**.

A atribuição das vendas depende da coleta de dados no varejo de destino. Para entender a jornada do clique até o pedido e o papel de cada parte, consulte [Campanhas offsite no **VTEX Ads**](/pt/docs/tutorials/campanhas-offsite-no-vtex-ads).

## Onde os anúncios aparecem

Os anúncios onsite são exibidos em placements, os espaços da loja reservados para anúncios, como um banner no topo da busca ou uma vitrine na página inicial. Cada publisher cadastra os próprios placements em **Configurações > Placements** e define para cada um:

- **Contexto:** a página em que o placement é exibido, como página inicial, busca, categoria, página de produto ou página de marca.
- **Tipos de anúncio:** os formatos de anúncio que o placement aceita. Um placement pode aceitar mais de um formato.
- **Tamanho das mídias:** os tamanhos de imagem ou de vídeo aceitos no placement.
- **Quantidade de anúncios:** o número de anúncios que o placement exibe.

Os formatos de anúncio não têm placements predefinidos. Um anúncio pode ser exibido em qualquer placement que aceite o seu formato e o seu tamanho, desde que a segmentação da campanha corresponda ao contexto da página:

- **Palavras-chave:** o anúncio é elegível na busca.
- **Categorias:** o anúncio é elegível na página inicial, nas páginas de categoria, de produto e de marca. Os anúncios de **Marcas patrocinadas** não são exibidos na página de produto.
- **Produtos patrocinados:** os anúncios não usam palavras-chave nem categorias e são selecionados pelo contexto de navegação do cliente.

Na criação da campanha, a opção **Veiculação padrão** exibe os anúncios em todos os placements compatíveis. Se o publisher permitir, campanhas de **Banner** também podem usar a opção **Restringir placements** para selecionar os placements manualmente. Essa opção pode reduzir a entrega da campanha.

O **Story** é exibido no carrossel de **Story** que o publisher integra à loja, e todos os placements de **Story** recebem os mesmos anúncios. Consulte [Integrar o carrossel à loja](/pt/docs/tutorials/anuncios-story-no-vtex-ads#integrar-o-carrossel-a-loja).

> ℹ️ O nome de cada placement cadastrado no **VTEX Ads** deve ser igual ao nome usado nas solicitações de anúncios da loja. Para o padrão de nomes, a equipe de desenvolvimento da loja pode consultar [Placement naming conventions](https://developers.vtex.com/docs/guides/placement-naming-conventions).

## Tamanhos de mídia

O **VTEX Ads** não tem uma tabela única de tamanhos de mídia. Cada publisher define, nos próprios placements, os tamanhos que aceita para **Banner**, **Vídeo** e **Marcas patrocinadas**. Ao preparar os arquivos da campanha, considere os seguintes pontos:

- O arquivo enviado deve ter exatamente as dimensões de um dos tamanhos aceitos pelo publisher.
- O formulário de criação de campanha mostra os tamanhos aceitos pelos placements compatíveis com a segmentação da campanha. No formulário de **Banner**, consulte o **Guia de tamanhos de mídia**.
- O **Story** é a exceção. As especificações fixas do vídeo e da capa estão em [Criar uma campanha de **Story**](/pt/docs/tutorials/anuncios-story-no-vtex-ads#criar-uma-campanha-de-story).

> ℹ️ Os valores mínimos de orçamento diário, de **CPC** e de **CPM** também são definidos por cada publisher.

## Formatos de anúncio disponíveis em cada conta

Um formato de anúncio aparece na criação de campanha quando o publisher oferece esse formato e não o restringiu para o anunciante. Alguns formatos, como o **Story**, precisam ser ativados pela VTEX antes que o publisher possa oferecê-los.

Se um formato de anúncio não aparece na criação de campanha, siga a orientação para o seu papel:

- **Anunciante:** consulte o publisher para confirmar se ele oferece o formato de anúncio e se o autorizou para a sua conta.
- **Publisher:** confira os formatos selecionados em **Configurações > Tipos de anúncio** e os formatos de cada anunciante em **Configurações > Anunciantes**. Para o **Story**, solicite antes a ativação ao **Suporte VTEX**, como descrito em [Ativar o formato e autorizar anunciantes](/pt/docs/tutorials/anuncios-story-no-vtex-ads#ativar-o-formato-e-autorizar-anunciantes).

## Saiba mais

- [Modelos de campanha e papéis no **VTEX Ads**](/pt/docs/tutorials/modelos-de-campanha-e-papeis-no-vtex-ads)
- [Aprovação de campanhas e criativos no **VTEX Ads**](/pt/docs/tutorials/aprovacao-de-campanhas-e-criativos-no-vtex-ads)
- [Métricas e atribuição do **VTEX Ads**](/pt/docs/tutorials/metricas-e-atribuicao-do-vtex-ads)
- [Anúncios **Story** no **VTEX Ads**](/pt/docs/tutorials/anuncios-story-no-vtex-ads)
- [Campanhas offsite no **VTEX Ads**](/pt/docs/tutorials/campanhas-offsite-no-vtex-ads)
- [Varejo de destino](/pt/docs/tutorials/varejo-de-destino)

Para a equipe de desenvolvimento da loja, consulte no **Developer Portal**:

- [Retrieving ads](https://developers.vtex.com/docs/guides/retrieving-ads)
- [Placement naming conventions](https://developers.vtex.com/docs/guides/placement-naming-conventions)
- [Aplicativo **VTEX Ads** para **VTEX IO**](https://developers.vtex.com/docs/apps/vtex.vtex-ads)
