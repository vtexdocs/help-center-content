---
title: 'Mapear produtos e marcas no catálogo do VTEX Ads'
createdAt: 2026-09-10T00:00:00.000Z
updatedAt: 2026-12-09T00:00:00.000Z
contentType: tutorial
productTeam: Ads
slugEN: map-products-and-brands-in-vtex-ads-catalog
locale: pt
---

No [**VTEX Ads**](/pt/docs/tracks/retail-media), o **Catálogo de produtos** é onde a conta de anunciante informa quais SKUs dos publishers pertencem a cada uma das suas marcas. Esse mapeamento é feito uma única vez e é o que permite à plataforma calcular as [métricas de novos compradores da marca (NCM)](/pt/docs/tutorials/metricas-de-novos-compradores-da-marca-no-vtex-ads).

Este artigo explica como adicionar seus produtos à tela **Meus produtos**, criar marcas na seção **Marcas** e vincular os produtos a elas, manualmente ou por planilha.

> ℹ️ O mapeamento de produtos e marcas e as métricas de NCM estão em beta aberto, disponíveis apenas para contas de anunciante. Para habilitá-los na sua conta, entre em contato com o time do **VTEX Ads**.



## Por que o mapeamento é necessário

O campo de marca no catálogo é preenchido livremente por cada publisher, sem padronização. Na prática, o mesmo produto pode aparecer como `Aurivita`, `Indústrias Nortebela` ou `sabonete líquido` dependendo do publisher, o que torna impossível identificar automaticamente e com confiabilidade quais produtos pertencem a qual marca.

Por isso, você, como anunciante, precisa fazer esse mapeamento: só você conhece seu portfólio e sabe quais SKUs são de cada marca, independentemente de como cada publisher cadastrou o produto. A partir do mapeamento, a plataforma sabe exatamente quais produtos considerar no histórico de compras de cada comprador e consegue calcular o NCM com precisão.

O esforço é pontual. Depois de feito, o catálogo fica salvo e o cálculo passa a rodar automaticamente.

## Antes de começar

Para mapear produtos e marcas, é necessário:

- Ter acesso ao **VTEX Ads** em uma conta de anunciante com o **Catálogo de produtos** habilitado. Sem a habilitação, o **Catálogo de produtos** não aparece no menu lateral. Para habilitá-lo na sua conta, entre em contato com o time do **VTEX Ads**.
- Ter em mãos a lista dos seus produtos e das suas marcas, de preferência com o EAN de cada produto, principalmente se você pretende usar a importação de lista ou a planilha.

## Adicionar produtos em Meus produtos

A tela **Meus produtos** reúne a lista de produtos da sua conta de anunciante. Os produtos são adicionados a ela a partir do catálogo dos publishers. Para adicionar produtos, siga estes passos:

1. No **VTEX Ads**, acesse **Catálogo de produtos** no menu lateral.
2. Abra a tela **Meus produtos**.
3. Clique em `Adicionar produtos`.
4. Busque os produtos por nome, EAN ou SKU. Prefira o EAN: ele identifica o produto em todos os publishers.
5. Selecione os produtos que pertencem às suas marcas.
6. Confirme a adição dos produtos.

Para adicionar vários produtos de uma vez, clique em `Adicionar produtos` e use a opção **Importar lista**. Nela, você pode colar os códigos dos produtos ou enviar um arquivo CSV, TSV ou de texto simples. Cada busca aceita até 500 EANs e 500 SKUs. Esse limite vale para cada busca, e não para o total de produtos em **Meus produtos**.

Os produtos adicionados passam a formar o catálogo da conta de anunciante e ficam disponíveis para serem vinculados a marcas na etapa seguinte.

## Criar uma marca

Depois de adicionar os produtos, crie as marcas do seu portfólio. Uma marca precisa de pelo menos um produto. Para criar uma marca, siga estes passos:

1. No **VTEX Ads**, acesse **Catálogo de produtos** no menu lateral.
2. Abra a seção **Marcas**.
3. Crie uma nova marca.
4. Informe o nome da marca, por exemplo `Aurivita`.
5. Localize os produtos da marca buscando por nome, EAN ou SKU, ou importando uma lista.
6. Selecione pelo menos um produto.
7. Salve a marca.

Repita o processo para cada marca do seu portfólio. O NCM é calculado por marca, então cada marca que você quer acompanhar separadamente precisa ser criada na seção **Marcas**.

## Vincular produtos a uma marca

Os primeiros produtos são vinculados na criação da marca. Para vincular mais produtos a uma marca que já existe, siga estes passos:

1. Em **Marcas**, selecione a marca à qual você quer vincular produtos.
2. Busque os produtos pelo nome, EAN ou SKU.
3. Selecione os produtos que pertencem à marca.
4. Vincule os produtos selecionados à marca.

Cada produto pode ter no máximo uma marca. Ao vincular um produto a outra marca, o vínculo anterior é substituído.

### Revisar as sugestões da plataforma

Além da busca manual, a plataforma sugere marcas para os produtos. Você pode aplicar uma sugestão, o que vincula o produto à marca, ou ignorá-la e seguir com o mapeamento manual.

### Vincular marcas por planilha

Para vincular vários produtos a marcas de uma vez, na tela **Meus produtos**, acesse **Mais ações** > **Vincular marcas por planilha** e envie a planilha. Ela deve atender a estes requisitos:

- **Colunas:** apenas `EAN` e `Marca`. O vínculo é feito pelo EAN.
- **Linhas:** até 5.000.
- **Formato:** arquivo CSV ou TSV, ou conteúdo colado na tela. Arquivos XLSX não são aceitos.

Você pode baixar um modelo de planilha na própria tela.

## O que acontece depois

No dashboard do **VTEX Ads**, as métricas de NCM aparecem nas abas **Publishers**, **Campanhas** e **Anúncios**, em cards e nas linhas das tabelas. Para saber o que cada aba exibe, consulte [Disponibilidade por aba do dashboard](/pt/docs/tutorials/metricas-de-novos-compradores-da-marca-no-vtex-ads#disponibilidade-por-aba-do-dashboard).

Nas linhas de campanhas e de anúncios e nos valores **Via campanhas**, que consideram apenas as compras atribuídas aos anúncios, produtos mapeados só geram métricas de NCM enquanto estiverem em campanhas ativas.

Alterações em marcas e produtos passam a valer no cálculo diário seguinte. Compras de produtos sem marca vinculada não são reconhecidas como compras da marca, o que pode aumentar o NCM. Por isso, vincule a cada marca todos os produtos que pertencem a ela.

Para entender o que cada métrica mede, como funciona a janela de lookback e por que o NCM pode ser maior que as **Conversões**, consulte [Métricas de Novos Compradores da Marca (NCM) no VTEX Ads](/pt/docs/tutorials/metricas-de-novos-compradores-da-marca-no-vtex-ads).

## Saiba mais

- [Métricas de Novos Compradores da Marca (NCM) no VTEX Ads](/pt/docs/tutorials/metricas-de-novos-compradores-da-marca-no-vtex-ads)
- [Métricas e atribuição do VTEX Ads](/pt/docs/tutorials/metricas-e-atribuicao-do-vtex-ads)
- [Glossário de Retail Media](/pt/docs/tracks/glossario-de-retail-media)

