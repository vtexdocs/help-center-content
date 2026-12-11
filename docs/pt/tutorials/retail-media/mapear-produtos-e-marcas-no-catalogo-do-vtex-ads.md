---
title: 'Mapear produtos e marcas no catálogo do VTEX Ads'
createdAt: 2026-09-10T00:00:00.000Z
updatedAt: 2026-12-10T00:00:00.000Z
contentType: tutorial
productTeam: Ads
slugEN: map-products-and-brands-in-vtex-ads-catalog
locale: pt
---

No [**VTEX Ads**](/pt/docs/tracks/retail-media), o **Catálogo de produtos** é onde a conta de anunciante informa quais SKUs dos publishers pertencem a cada uma das suas marcas. Esse mapeamento é o que permite à plataforma calcular as [métricas de novos compradores da marca (NCM)](/pt/docs/tutorials/metricas-de-novos-compradores-da-marca-no-vtex-ads).

Este artigo explica como adicionar seus produtos à tela **Meus produtos**, criar marcas na tela **Marcas** e vincular os produtos a elas, manualmente, por sugestão da plataforma ou por planilha.

> ℹ️ O mapeamento de produtos e marcas e as métricas de NCM estão em beta aberto, disponíveis apenas para contas de anunciante. Para habilitá-los na sua conta, entre em contato com o time do **VTEX Ads**.



## Por que o mapeamento é necessário

O campo de marca no catálogo é preenchido livremente por cada publisher, sem padronização. Na prática, o mesmo produto pode aparecer como `Aurivita`, `Indústrias Nortebela` ou `sabonete líquido` dependendo do publisher, o que torna impossível identificar automaticamente e com confiabilidade quais produtos pertencem a qual marca.

Por isso, você, como anunciante, precisa fazer esse mapeamento: só você conhece seu portfólio e sabe quais SKUs são de cada marca, independentemente de como cada publisher cadastrou o produto. A partir do mapeamento, a plataforma sabe exatamente quais produtos considerar no histórico de compras de cada comprador e consegue calcular o NCM com precisão.

O mapeamento inicial é o maior esforço. Depois de feito, o catálogo fica salvo e o cálculo passa a rodar automaticamente. A partir daí, basta incluir os novos produtos à medida que forem lançados.

## Antes de começar

Para mapear produtos e marcas, é necessário:

- Ter acesso ao **VTEX Ads** em uma conta de anunciante com o **Catálogo de produtos** habilitado. Sem a habilitação, o **Catálogo de produtos** não aparece no menu lateral. Para habilitá-lo na sua conta, entre em contato com o time do **VTEX Ads**.
- Ter em mãos a lista dos seus produtos e das suas marcas, de preferência com o EAN de cada produto, principalmente se você pretende usar a importação de lista ou a planilha.

## Adicionar produtos em Meus produtos

A tela **Meus produtos** reúne a lista de produtos da sua conta de anunciante. Os produtos são adicionados a ela a partir do catálogo dos publishers. Para adicionar produtos, siga estes passos:

1. No **VTEX Ads**, acesse **Catálogo de produtos** > **Meus produtos** no menu lateral.
2. Clique em `+` no topo da tabela, ao lado da busca. Se a lista ainda estiver vazia, clique em `Adicionar produtos`. Você também pode usar o atalho `Shift` + `P`.
3. No modal **Adicionar produtos ao catálogo**, na aba **Buscar produtos**, busque os produtos por nome, EAN ou SKU. Prefira o EAN: ele identifica o produto em todos os publishers.
4. Selecione os produtos que pertencem às suas marcas.
5. Clique em `Adicionar (X)`, em que `X` é a quantidade de produtos selecionados.

Para adicionar vários produtos de uma vez, use a aba **Importar lista** do mesmo modal. Cole os códigos dos produtos (EAN ou SKU), um por linha ou separados por vírgula, ou clique em `Enviar CSV` para enviar um arquivo CSV, TSV ou de texto simples. Depois, clique em `Buscar`, selecione os produtos encontrados e clique em `Adicionar (X)`. Cada busca aceita até 500 EANs e 500 SKUs. Esse limite vale para cada busca, e não para o total de produtos em **Meus produtos**.

Os produtos adicionados passam a formar o catálogo da conta de anunciante e ficam disponíveis para serem vinculados a marcas na etapa seguinte.

## Criar uma marca

Depois de adicionar os produtos, crie as marcas do seu portfólio. Uma marca precisa de pelo menos um produto. Para criar uma marca, siga estes passos:

1. No **VTEX Ads**, acesse **Catálogo de produtos** > **Marcas** no menu lateral.
2. Clique em `+` no topo da tabela, ao lado da busca. Se ainda não houver marcas cadastradas, clique em `Nova marca`.
3. No modal **Nova marca**, preencha o campo **Nome** com o nome da marca, por exemplo `Aurivita`.
4. Localize os produtos da marca de uma destas formas:
   - **Aba Buscar produtos:** busque os produtos por nome, EAN ou SKU.
   - **Aba Importar lista:** cole os códigos dos produtos ou clique em `Enviar CSV` para enviar um arquivo. Depois, clique em `Buscar`.
5. Selecione pelo menos um produto.
6. Clique em `Criar marca (X)`, em que `X` é a quantidade de produtos selecionados.

Repita o processo para cada marca do seu portfólio. O NCM é calculado por marca, então cada marca que você quer acompanhar separadamente precisa ser criada na tela **Marcas**.

## Vincular produtos a uma marca

Os primeiros produtos são vinculados na criação da marca. Para vincular mais produtos a uma marca que já existe, use a tela **Meus produtos**. Na tela **Marcas**, o menu de cada marca só oferece as opções `Renomear` e `Apagar`.

Cada produto pode ter no máximo uma marca. Ao vincular um produto a outra marca, o vínculo anterior é substituído.

> ℹ️ Na tela **Marcas**, a coluna **Produtos** mostra quantos produtos estão vinculados a cada marca. Clique nessa quantidade, por exemplo `12 produtos`, para abrir a tela **Meus produtos** filtrada pela marca e conferir os vínculos.

### Vincular vários produtos de uma vez

Para vincular vários produtos à mesma marca, siga estes passos:

1. No **VTEX Ads**, acesse **Catálogo de produtos** > **Meus produtos** no menu lateral.
2. Marque a caixa de seleção de cada produto que você quer vincular. Se necessário, use a busca ou os filtros para localizar os produtos.
3. Na barra de ações que aparece na parte inferior da tela, clique em `Vincular a outra marca`.
4. No campo **Marca de destino**, selecione a marca.
5. Clique em `Vincular (X)`, em que `X` é a quantidade de produtos selecionados.

### Vincular um produto

Para vincular um único produto a uma marca, siga estes passos:

1. No **VTEX Ads**, acesse **Catálogo de produtos** > **Meus produtos** no menu lateral.
2. Clique na linha do produto.
3. No painel **Detalhe do produto**, selecione a marca no campo **Marca**.
4. Clique em `Salvar alteração`.

### Revisar as sugestões da plataforma

A plataforma sugere marcas para os produtos de **Meus produtos** que ainda não têm marca vinculada. Quando há produtos sem marca, um aviso no topo da tela **Meus produtos** informa quantos são. Para revisar as sugestões, siga estes passos:

1. No aviso, clique em `Sugerir marcas`.
2. No modal **Sugestões de marcas para produtos**, confira a marca sugerida para cada produto na coluna **Marca sugerida**. Se necessário, selecione outra marca.
3. Clique em `Aplicar marcas (X)`, em que `X` é a quantidade de produtos que serão vinculados.

Se preferir seguir com o mapeamento manual, clique em `Dispensar` no aviso.

### Vincular marcas por planilha

Para vincular vários produtos a marcas de uma vez usando uma planilha, siga estes passos:

1. No **VTEX Ads**, acesse **Catálogo de produtos** > **Meus produtos** no menu lateral.
2. Clique em `Mais ações` > `Vincular marcas por planilha`.
3. Se precisar de um modelo, clique em `Baixar modelo`.
4. Arraste o arquivo para a área indicada ou clique nela para selecioná-lo. Você também pode colar o conteúdo da planilha no campo **Ou cole o conteúdo**.
5. Clique em `Enviar`.
6. Na etapa de revisão, clique em `Aplicar (X)`, em que `X` é a quantidade de vínculos que serão criados.

A planilha deve atender a estes requisitos:

- **Colunas:** apenas `EAN` e `Marca`. O vínculo é feito pelo EAN.
- **Linhas:** até 5.000.
- **Formato:** arquivo CSV ou TSV, ou conteúdo colado na tela. Arquivos XLSX não são aceitos.
- **Produtos e marcas existentes:** cada EAN precisa já estar em **Meus produtos**, e cada valor da coluna `Marca` precisa corresponder a uma marca já criada na tela **Marcas**. A planilha não cria produtos nem marcas.

> ⚠️ Se o EAN ou a marca de uma linha não existir no catálogo, o vínculo dessa linha falha, e a plataforma não informa quais linhas falharam. Antes de enviar a planilha, confira se todos os produtos e marcas já estão cadastrados. Depois do envio, confira se os produtos ficaram vinculados às marcas esperadas.

## O que acontece depois

No dashboard do **VTEX Ads**, as métricas de NCM aparecem nas abas **Publishers**, **Campanhas** e **Anúncios**, em cards e nas linhas das tabelas. Para saber o que cada aba exibe, consulte [Disponibilidade por aba do dashboard](/pt/docs/tutorials/metricas-de-novos-compradores-da-marca-no-vtex-ads#disponibilidade-por-aba-do-dashboard).

Nas linhas de campanhas e de anúncios e nos valores **Via campanhas**, que consideram apenas as compras atribuídas aos anúncios, produtos mapeados só geram métricas de NCM enquanto estiverem em campanhas ativas.

Alterações em marcas e produtos passam a valer no cálculo diário seguinte. Compras de produtos sem marca vinculada não são reconhecidas como compras da marca, o que pode aumentar o NCM. Por isso, vincule a cada marca todos os produtos que pertencem a ela. Sempre que lançar um produto ou passar a vender um novo EAN, adicione-o a **Meus produtos** e vincule-o à marca correspondente.

Para entender o que cada métrica mede, como funciona a janela de lookback e por que o NCM pode ser maior que as **Conversões**, consulte [Métricas de novos compradores da marca (NCM) no VTEX Ads](/pt/docs/tutorials/metricas-de-novos-compradores-da-marca-no-vtex-ads).

## Saiba mais

- [Métricas de novos compradores da marca (NCM) no VTEX Ads](/pt/docs/tutorials/metricas-de-novos-compradores-da-marca-no-vtex-ads)
- [Métricas e atribuição do VTEX Ads](/pt/docs/tutorials/metricas-e-atribuicao-do-vtex-ads)
- [Glossário de Retail Media](/pt/docs/tracks/glossario-de-retail-media)

