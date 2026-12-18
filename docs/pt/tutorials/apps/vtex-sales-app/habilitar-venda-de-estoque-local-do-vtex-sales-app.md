---
title: 'Habilitar Venda de estoque local do VTEX Sales App'
id: 54eQN4rOH5yBYPGG2w8v9q
status: PUBLISHED
createdAt: 2023-05-19T17:30:02.393Z
updatedAt: 2026-09-24T21:09:14.115Z
publishedAt: 2024-11-04T21:09:14.115Z
firstPublishedAt: 2023-05-22T23:31:37.597Z
contentType: tutorial
productTeam: Shopping
author: 2o8pvz6z9hvxvhSoKAiZzg
slugEN: enabling-local-stock-sale-in-vtex-sales-app
legacySlug: habilitar-venda-em-maos-do-vtex-sales-app
locale: pt
subcategoryId: 4T6qfa6gNO6g4sAUIa6s2G
---

A Venda de estoque local permite o vendedor de uma loja física realizar vendas a partir do aplicativo VTEX Sales App utilizando um smartphone ou um tablet, sem a necessidade de realizar o checkout em um caixa. Para habilitar a Venda de estoque local na sua loja, é necessário configurar as seguintes etapas:

1. [Criar uma conta franquia](#criar-uma-conta-franquia)
2. [Criar um seller](#criar-um-seller)
3. [Configurar o ponto de retirada](#configurar-o-ponto-de-retirada)
4. [Criar estoque](#criar-estoque)
5. [Atualizar inventário](#atualizar-inventario)
6. [Conectar conta franquia a loja física](#conectar-conta-franquia-a-loja-fisica)
7. [Integração de ponto de venda](#integracao-de-ponto-de-venda)

> ℹ️ A Venda de estoque local só pode ser configurada em lojas que já utilizam o VTEX Sales App. Saiba como contratar e configurar na nossa track [VTEX Sales App - Primeiros passos e configurações](https://help.vtex.com/pt/docs/tracks/vtex-sales-app-primeiros-passos-e-configuracoes).

## Criar uma conta franquia

O primeiro passo é [criar uma conta franquia pelo Admin](/pt/docs/tutorials/criar-contas-franquia-pelo-admin) para a sua loja física. A [conta franquia](/pt/docs/tutorials/o-que-e-conta-franquia) será associada à conta principal da sua loja e herdará o catálogo dela. Caso você já tenha uma conta franquia, passe para a próxima etapa.

## Criar um seller

Após criar uma conta franquia, é necessário [criar um seller](/pt/docs/tutorials/adicionar-seller) para que ele represente a loja física na conta principal associada à conta franquia. Para verificar se sua loja já utiliza a retirada em loja ou sellers para representar suas lojas físicas, acesse a página [Gerenciamento de Sellers](/pt/docs/tutorials/gerenciamento-de-sellers) em seu Admin VTEX e busque pelo nome da loja física.

## Configurar o ponto de retirada

Após a criação da conta franquia, é preciso cadastrar o seu endereço de loja física como um [ponto de retirada](/pt/docs/tutorials/pontos-de-retirada) disponível. Para isso, siga o passo a passo descrito no artigo [Como configurar pontos de retirada](/pt/docs/tutorials/pontos-de-retirada#como-configurar-pontos-de-retirada).

O ponto de retirada criado receberá um ID e ele será necessário na etapa [Criar estoque](#criar-estoque). Caso você perca essa identificação, você pode visualizá-lo na tela **Pontos de retirada** do seu Admin VTEX, na coluna **ID**.

## Criar estoque

Com o ponto de retirada cadastrado, é preciso informar o [estoque](/pt/docs/tutorials/estoque) disponível para a sua loja física em cada seller. Você pode compartilhar um estoque existente no seu ecommerce com a operação do físico, ou criar um estoque exclusivo para o uso das vendas das lojas físicas. Para habilitar que um estoque esteja disponível para o VTEX Sales App, siga os passos a seguir:

1. No Admin VTEX, acesse **Envio > Estratégias de Envio > Estoques**, ou digite **Estratégias de Envio** na barra de busca no topo da página.
2. Clique em `+ Criar Estoque`.
3. Preencha os [campos do formulário](/pt/docs/tutorials/gerenciar-estoque#campos-de-cadastro), selecionando o ponto de retirada criado no passo anterior.
4. Marque <i class="fas fa-toggle-on"></i> para `Ativo` para vincular o estoque da loja física com o VTEX Sales App.
5. Clique em `Salvar`.

## Atualizar inventário

Após habilitar o estoque e o ponto de retirada, é uma boa prática verificar os itens disponíveis no [inventário](/pt/docs/tutorials/gerenciar-itens-em-estoque) e atualizá-lo. É possível verificar o inventário da sua loja de duas formas:

- **Manualmente**: pela página **[Gerenciamento de inventário](/pt/docs/tutorials/gerenciar-itens-em-estoque)** no Admin VTEX da conta franquia.
- **Integração ERP**: pela [integração via ERP](https://developers.vtex.com/docs/guides/erp-integration-guide), adicionando as contas franquias em sua integração para que o [estoque seja atualizado automaticamente](https://developers.vtex.com/docs/guides/erp-integration-import-inventory#update-sku-inventory) pelo ERP.

Caso todos os seus produtos estejam listados sem quantidade, será necessário adicionar manualmente ou via API valores que você tem no inventário desta loja.

Você pode [habilitar venda de item sem estoque](#habilitar-venda-de-item-sem-estoque-opcional), caso você queira garantir que o item em mãos estará sempre disponível para o cliente em loja.

> ℹ️ Caso você tenha criado dois estoques diferentes - um para o ecommerce e outro para o VTEX Sales App -, fique atento para gerenciar corretamente a quantidade de peças para cada um dos estoques.

## Conectar conta franquia a loja física

Conectar a conta franquia à loja física significa informar, no cadastro da loja física no VTEX Sales App, o **nome da conta franquia** e o **ID do ponto de retirada**. Essa associação garante que os vendedores tenham acesso ao estoque da loja em que trabalham.

Para fazer isso, crie ou edite um [registro de loja física](https://help.vtex.com/pt/docs/tracks/gerenciar-lojas-fisicas-no-vtex-sales-app) no VTEX Sales App e preencha os campos em **Informações técnicas**:

- **Conta franquia:** nome da [conta franquia](/pt/docs/tutorials/o-que-e-conta-franquia) criada na etapa [Criar uma conta franquia](#criar-uma-conta-franquia).
- **Ponto de retirada:** ID do [ponto de retirada](/pt/docs/tutorials/pontos-de-retirada) cadastrado na etapa [Configurar o ponto de retirada](#configurar-o-ponto-de-retirada).

Depois de conectar a conta franquia à loja física, escolha um vendedor cadastrado na loja em que deseja testar a Venda de estoque local e siga os passos descritos abaixo.

1. Com [o registro do vendedor escolhido](https://help.vtex.com/pt/docs/tracks/gerenciar-vendedores-no-vtex-sales-app), acesse a aplicação do VTEX Sales App e faça o login.
   ![instore-login-pt](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/apps/vtex-sales-app/habilitar-venda-de-estoque-local-do-vtex-sales-app_1.png)
2. Busque por um item que existe no estoque da conta franquia cadastrado. Este item deverá estar exibindo a quantidade disponível correspondente ao inventário do seller.
   ![instore-pdp-pt](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/apps/vtex-sales-app/habilitar-venda-de-estoque-local-do-vtex-sales-app_2.png)

> ℹ️ Caso você tenha habilitado estoque infinito, o número exibido será uma quantidade acima de 1 milhão de itens e não será alterado ao realizar uma venda.

### Habilitar venda de item sem estoque (opcional)

Você também pode configurar para que a Vendas em Mãos ignore a quantidade do estoque forçando a disponibilidade do item, não precisando assim habilitar o estoque infinito. Para isso é preciso:

1. Acesse as configurações técnicas do VTEX Sales App pela URL abaixo, substituindo `conta_principal` pelo nome da conta principal da sua loja no Admin VTEX:
   ```
   https://{conta_principal}.myvtex.com/admin/portal/#/sites
   ```
2. Clique no botão <i class="fas fa-cog"></i> engrenagem para editar.
3. Selecione a aba **Código**.
4. Selecione na aba lateral o arquivo `checkout-instore-custom-js`.
   ![instore-custom-js-pt](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/apps/vtex-sales-app/habilitar-venda-de-estoque-local-do-vtex-sales-app_3.png)
5. Na chave `window.INSTORE_CONFIG`, adicione a flag `sellWithoutStockInHands: true`.
   ![sellWithoutStockInHands-pt](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/apps/vtex-sales-app/habilitar-venda-de-estoque-local-do-vtex-sales-app_4.png)
6. Clique em <i class="fas fa-save"></i> `Salvar`.

### Habilitar venda de carrinhos mistos (opcional)

A venda de carrinhos mistos é uma venda que contém itens que o cliente vai retirar da loja na hora da compra e itens que serão entregues na casa do cliente. Essa funcionalidade é configurada por padrão nas lojas VTEX. Para saber mais sobre a funcionalidade, leia nosso artigo [Divisão de pedidos e divisão de entregas](/pt/docs/tutorials/divisao-de-pedidos-e-divisao-de-entregas).

## Integração de ponto de venda

Por fim, para encerrar uma venda em mãos é preciso que um comprovante fiscal seja emitido. O vendedor também pode querer atualizar o inventário local do seu ponto de venda com as informações desta venda. Para resolver esses pontos será necessário realizar uma integração com seu ponto de venda, para isso você pode utilizar nosso artigo [Integração da Venda de estoque local](https://developers.vtex.com/docs/guides/integration-vtex-sales-app-local-stock-sale).
