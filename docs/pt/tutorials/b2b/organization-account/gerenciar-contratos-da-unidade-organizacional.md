---
title: 'Gerenciar contratos da unidade organizacional'
createdAt: 2026-12-18T00:00:00.000Z
updatedAt: 2026-12-18T00:00:00.000Z
contentType: tutorial
productTeam: B2B
slugEN: managing-organizational-unit-contracts
locale: pt
---

> ⚠️ Esta funcionalidade está disponível apenas para contas selecionadas entre as lojas que usam o [**B2B Buyer Portal**](https://help.vtex.com/pt/docs/tutorials/b2b-buyer-portal-pt).

Com **Multi-Entity Purchasing**, uma [unidade organizacional](https://help.vtex.com/pt/docs/tutorials/unidades-organizacionais) pode operar com até 20 contratos na mesma loja. Em cada sessão, o comprador usa um único contrato ativo e pode trocá-lo sem sair da sua unidade organizacional.

A funcionalidade é voltada para usuários de uma organização compradora que fazem compras sob mais de um contrato na mesma loja. Representantes de vendas e agentes de suporte que compram para outras empresas devem usar a personificação. **Multi-Entity Purchasing** também é diferente das funcionalidades **Order on Behalf** e **Remote Buyer Support**.

Este artigo explica como trocar de contrato na loja e na [**Conta da Organização**](https://help.vtex.com/pt/docs/tutorials/conta-da-organizacao#acessando-a-conta-da-organizacao), definir o contrato padrão e adicionar ou remover contratos de unidades filhas. Ele está dividido nas seguintes seções:

- [Regras dos contratos da unidade organizacional](#regras-dos-contratos-da-unidade-organizacional)
- [Antes de começar](#antes-de-comecar)
- [Trocar de contrato na loja](#trocar-de-contrato-na-loja)
- [Trocar de contrato na Conta da Organização](#trocar-de-contrato-na-conta-da-organizacao)
- [Definir contrato padrão](#definir-contrato-padrao)
- [Adicionar contratos a uma unidade filha](#adicionar-contratos-a-uma-unidade-filha)
- [Remover contratos de uma unidade filha](#remover-contratos-de-uma-unidade-filha)

<!-- TODO: verify every UI label in this article (Company, Change contract, Current session, Contracts, Set as default, Basic information, Add contracts, Organizational units, Remove) in the multi-contract test store before publishing. -->

## Regras dos contratos da unidade organizacional

- **Limite de contratos:** cada unidade organizacional pode ter até 20 contratos.
- **Contratos da unidade raiz:** o lojista associa os contratos à unidade raiz via API. Não é possível adicionar ou remover contratos da unidade raiz na **Conta da Organização**.
  <!-- TODO (Q3b): add a link to the supported API for associating contracts with the root unit once product confirms which API it is. -->
- **Contratos das unidades filhas:** uma unidade filha só pode receber contratos que já estejam associados à unidade raiz. Cada unidade filha deve manter pelo menos um contrato.
- **Contrato ativo:** em cada sessão, o comprador opera sob um único contrato ativo. Ao trocar de contrato, ele continua na mesma unidade organizacional, o carrinho é reiniciado, e preços, endereços e condições passam a seguir o novo contrato.
- **Contrato padrão:** o contrato padrão é marcado com uma estrela e aparece em primeiro lugar na página **Contracts** e na lista de contratos da loja.

Para entender como contratos e unidades organizacionais se relacionam, consulte [Unidades organizacionais](https://help.vtex.com/pt/docs/tutorials/unidades-organizacionais).

## Antes de começar

Para trocar de contrato, a unidade organizacional do comprador precisa ter mais de um contrato. Na loja, a opção `Change contract` está disponível para os compradores vinculados a uma unidade organizacional.

> ⚠️ Para adicionar ou remover contratos e definir o contrato padrão, o usuário precisa ter permissão para gerenciar contratos. Compradores sem essa permissão ainda podem trocar de contrato.

<!-- TODO (Q6): name the storefront role or Storefront Roles resource that allows adding, removing and setting the default contract, and confirm whether users without it can still switch contracts on the Contracts page. -->

## Trocar de contrato na loja

1. Faça login na loja.
2. No menu superior, clique em `Company`. O painel da organização será exibido.
3. Clique em `Change contract`. A lista de contratos disponíveis será exibida. O contrato padrão aparece em primeiro lugar, e o contrato em uso é indicado como **Current session**.
4. Selecione o contrato desejado.
   <!-- TODO: confirm in the test store whether selecting a contract switches immediately or requires a confirmation button, and add its label if so. -->

   <!-- TODO screenshot: Company drawer with the Change contract list, showing Current session and the default contract first. -->

> ⚠️ Ao trocar de contrato, o carrinho é reiniciado. Preços, endereços e condições passam a seguir o novo contrato.

> ℹ️ Se não for possível trocar de contrato, a loja exibirá uma mensagem de erro, e o contrato anterior continuará ativo.

## Trocar de contrato na Conta da Organização

1. [Acesse a **Conta da Organização**](https://help.vtex.com/pt/docs/tutorials/conta-da-organizacao#acessando-a-conta-da-organizacao). A página **Contracts** da sua unidade organizacional será exibida com a lista de contratos.
2. Na lista da página **Contracts**, clique no nome do contrato desejado. Essa ação troca o contrato ativo e abre a primeira seção do contrato à qual você tem acesso.

> ℹ️ Se não for possível abrir o contrato pelo nome, [troque de contrato na loja](#trocar-de-contrato-na-loja).

Assim como na loja, o carrinho é reiniciado após a troca.

## Definir contrato padrão

O contrato padrão é marcado com uma estrela e aparece em primeiro lugar na página **Contracts** e na lista de **Change contract** da loja. É possível definir o contrato padrão tanto na unidade raiz quanto nas unidades filhas.

Para definir o contrato padrão na página **Contracts**:

1. [Acesse a **Conta da Organização**](https://help.vtex.com/pt/docs/tutorials/conta-da-organizacao#acessando-a-conta-da-organizacao) e abra a página **Contracts** da unidade organizacional desejada.
2. No contrato desejado, clique em `Set as default`.
   <!-- TODO: verify in the test store where the Set as default action appears in the Contracts listing (for example, a row button or a menu item). -->

Para definir o contrato padrão na página do contrato:

1. Na página **Contracts**, clique no nome do contrato desejado e, se necessário, em `Basic information` na barra lateral do contrato.
2. Clique em `Set as default`.
   <!-- TODO: verify in the test store where the Set as default action appears on the Basic information page. -->

   <!-- TODO screenshot: Contracts list with several contracts, the default marked with a star and listed first. -->

Para saber mais sobre as configurações de cada contrato, consulte [Configurações do contrato](https://help.vtex.com/pt/docs/tutorials/configuracoes-do-contrato).

> ℹ️ Se o contrato padrão for removido de uma unidade filha, o próximo contrato da lista passará a ser o padrão.

## Adicionar contratos a uma unidade filha

1. Na **Conta da Organização**, clique em `Organizational units` na barra lateral e depois na unidade filha desejada. A página **Contracts** da unidade será exibida.
2. Clique em `Add contracts`. O painel **Add contracts** será exibido com os contratos da unidade raiz.
3. Use a busca para encontrar os contratos e selecione um ou mais contratos.
4. Confirme a adição dos contratos selecionados.
   <!-- TODO: verify in the test store the exact confirmation button label in the Add contracts drawer and add it to this step. -->

   <!-- TODO screenshot: Add contracts drawer with search and multiple contracts selected. -->

> ℹ️ Cada unidade organizacional pode ter até 20 contratos.

## Remover contratos de uma unidade filha

1. Na **Conta da Organização**, clique em `Organizational units` na barra lateral e depois na unidade filha desejada. A página **Contracts** da unidade será exibida.
2. Na linha do contrato desejado, clique no menu de três pontos e depois em `Remove`.
3. No painel de confirmação, confira a unidade organizacional e clique em `Remove` no rodapé.

> ⚠️ Uma unidade filha deve manter pelo menos um contrato. Se você tentar remover todos os contratos da unidade, a remoção será bloqueada.

> ℹ️ Não é possível remover contratos da unidade raiz na **Conta da Organização**.
