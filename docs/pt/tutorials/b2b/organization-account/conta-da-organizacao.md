---
title: 'Conta da Organização'
createdAt: '2025-03-09T10:00:00.000Z'
updatedAt: '2026-12-18T16:49:00.000Z'
contentType: tutorial
productTeam: B2B
slugEN: organization-account
locale: pt
---

> ⚠️ Esta funcionalidade está disponível apenas para lojas que usam **[B2B Buyer Portal](https://help.vtex.com/pt/docs/tutorials/b2b-buyer-portal-pt)**, atualmente disponível para contas selecionadas.

A **Conta da Organização** é a interface onde administradores de organizações compradoras gerenciam a estrutura e as configurações de compra utilizadas em uma dada loja B2B.

Nessa área, você pode configurar elementos que controlam como os usuários da sua organização realizam compras, incluindo:

- **[Contratos](https://help.vtex.com/pt/docs/tutorials/contratos-b2b-pt)**
- **[Usuários da organização](https://help.vtex.com/pt/docs/tutorials/adicionar-usuarios-a-organizacao-compradora)**
- **[Unidades organizacionais](https://help.vtex.com/pt/docs/tutorials/unidades-organizacionais)**
- **[Endereços e métodos de pagamento](https://help.vtex.com/pt/docs/tutorials/configuracoes-do-contrato)**
- **[Campos contábeis](https://help.vtex.com/pt/docs/tutorials/campos-contabeis)**
- **[Budgets](https://help.vtex.com/pt/docs/tutorials/visao-geral-de-budgets)**
- **[Políticas de compras](https://help.vtex.com/pt/docs/tutorials/politicas-de-compras)**

Essas configurações ajudam empresas a estabelecer governança e regras internas para compras realizadas em lojas utilizando **[B2B Buyer Portal](https://help.vtex.com/pt/docs/tutorials/b2b-buyer-portal-pt)**.

Endereços, métodos de pagamento e campos contábeis são configurações do contrato, descritas em [Visão do contrato](#visao-do-contrato).

<!-- TODO: confirmar no ambiente de teste onde contas sem Multi-Entity Purchasing acessam endereços, métodos de pagamento e campos contábeis, e descrever esse caminho na introdução e em Visão do contrato. -->

Este artigo aborda:

- [Acessando a Conta da Organização](#acessando-a-conta-da-organizacao)
- [Estrutura da Conta da Organização](#estrutura-da-conta-da-organizacao)
  - [Página Contracts](#pagina-contracts)
  - [Visão da unidade organizacional](#visao-da-unidade-organizacional)
  - [Visão do contrato](#visao-do-contrato)
  - [Voltar para a loja](#voltar-para-a-loja)
- [Tarefas na Conta da Organização](#tarefas-na-conta-da-organizacao)

## Acessando a Conta da Organização

1. Faça login na loja.
2. No canto superior direito, clique em `Company`.
3. A barra lateral será exibida com informações da conta e da **Organizational Unit**.
4. Clique em `Manage`.

<!-- TODO: verificar os passos no drawer atual da loja, que também exibe Change contract. -->

Após isso, você será direcionado para a página **Contracts** da sua unidade organizacional, descrita em [Página Contracts](#pagina-contracts).

## Estrutura da Conta da Organização

A página inicial da **Conta da Organização** e o link de cada unidade organizacional abrem a página **Contracts** da unidade. A barra lateral muda conforme o nível em que você está:

- **Unidade organizacional:** a barra lateral exibe as páginas da unidade, descritas em [Visão da unidade organizacional](#visao-da-unidade-organizacional).
- **Contrato:** nas contas com **[Multi-Entity Purchasing](https://help.vtex.com/pt/docs/tutorials/gerenciar-contratos-da-unidade-organizacional)**, funcionalidade que permite associar mais de um contrato a uma unidade organizacional, você pode abrir um contrato. Nesse caso, a barra lateral exibe as configurações desse contrato, descritas em [Visão do contrato](#visao-do-contrato).

### Página Contracts

A página **Contracts** lista os [contratos](https://help.vtex.com/pt/docs/tutorials/contratos-b2b-pt) da [unidade organizacional](https://help.vtex.com/pt/docs/tutorials/unidades-organizacionais). A exibição depende da quantidade de contratos:

- **Um contrato:** o contrato aparece em um card, com o menu de opções do contrato.
- **Mais de um contrato:** os contratos aparecem em uma lista.

<!-- TODO: verificar na UI a ação que abre o contrato (card, menu ou linha da lista) e as opções do menu do card. -->
<!-- TODO: adicionar captura de tela da página Contracts (loja de teste, sem nomes de contas internas). -->

Com a funcionalidade **Multi-Entity Purchasing**, uma unidade pode ter mais de um contrato. Nesse caso, dois conceitos se aplicam aos contratos da unidade:

- **Contrato ativo:** em cada sessão, você compra sob um único contrato, chamado contrato ativo. Preços, endereços e condições seguem esse contrato. Você pode trocar o contrato ativo na página **Contracts** sem sair da unidade organizacional.
- **Contrato padrão:** um dos contratos da unidade é o contrato padrão, definido com a opção `Set as default`. O contrato padrão é marcado com uma estrela e aparece em primeiro lugar na lista.

Com essa funcionalidade, você também pode abrir um contrato na página **Contracts** para acessar as configurações dele, descritas em [Visão do contrato](#visao-do-contrato).

Para saber como trocar de contrato e definir o contrato padrão, veja [Gerenciar contratos da unidade organizacional](https://help.vtex.com/pt/docs/tutorials/gerenciar-contratos-da-unidade-organizacional).

> ⚠️ Esta funcionalidade está disponível apenas para contas selecionadas entre as lojas que usam o [B2B Buyer Portal](https://help.vtex.com/pt/docs/tutorials/b2b-buyer-portal-pt).

### Visão da unidade organizacional

Na página **Contracts** e nas demais páginas da unidade, a barra lateral exibe:

- **Contracts:** contratos da unidade organizacional.
- **Users:** gerenciamento dos [usuários da organização](https://help.vtex.com/pt/docs/tutorials/adicionar-usuarios-a-organizacao-compradora).
- **Roles:** definição de permissões e funções por meio de [perfis de acesso](https://help.vtex.com/pt/docs/tutorials/perfis-de-acesso-e-permissoes-de-storefront-personalizados).
- **Organizational units:** criação e gerenciamento de [unidades organizacionais](https://help.vtex.com/pt/docs/tutorials/adicionar-ou-editar-unidades-organizacionais).
- **Budgets:** definição de **[Budgets](https://help.vtex.com/pt/docs/tutorials/visao-geral-de-budgets)**.
- **Buying policies:** **[Políticas de compras](https://help.vtex.com/pt/docs/tutorials/politicas-de-compras)**, regras que controlam aprovação, negação ou revisão de pedidos.

### Visão do contrato

Nas contas com **Multi-Entity Purchasing**, ao abrir um contrato na página **Contracts**, a barra lateral exibe as configurações desse contrato:

- **Basic information:** informações básicas do contrato.
- **Addresses:** endereços cadastrados.
- **Payment methods:** métodos de pagamento disponíveis.
- **Credit cards:** cartões cadastrados para compras.
- **Assortments:** sortimentos de produtos disponíveis para a unidade.
- **Accounting fields:** **[campos contábeis](https://help.vtex.com/pt/docs/tutorials/campos-contabeis)** configurados pela organização, como "PO Numbers" ou "Cost Centers".

Para saber como usar cada uma dessas páginas, veja [Configurações do contrato](https://help.vtex.com/pt/docs/tutorials/configuracoes-do-contrato).

> ⚠️ A visão do contrato, incluindo a página **Basic information**, está disponível apenas para contas selecionadas entre as lojas que usam o [B2B Buyer Portal](https://help.vtex.com/pt/docs/tutorials/b2b-buyer-portal-pt).

<!-- TODO: verificar na UI os rótulos e a ordem das duas visões da barra lateral, e o que uma conta com um único contrato, fora do beta fechado, vê no lugar de Basic information. -->

Para saber como realizar as tarefas de cada página, veja os artigos listados em [Tarefas na Conta da Organização](#tarefas-na-conta-da-organizacao).

<!-- TODO: verificar na UI onde fica cada ação do antigo menu + (Rename, Add address, Add credit card, Add user, Add organization unit, Add budget, Add buying policy). -->

### Voltar para a loja

No canto superior direito da página existe a opção `Start shopping`. Ao clicar nela, você será redirecionado para a storefront da loja, onde pode navegar no catálogo e realizar pedidos.

## Tarefas na Conta da Organização

Confira nos artigos abaixo mais detalhes sobre as diversas tarefas que podem ser realizadas na interface da **Conta da Organização**.

- [Gerenciar contratos da unidade organizacional](https://help.vtex.com/pt/docs/tutorials/gerenciar-contratos-da-unidade-organizacional)
- [Configurações do contrato](https://help.vtex.com/pt/docs/tutorials/configuracoes-do-contrato)
- [Adicionar usuários à organização compradora](https://help.vtex.com/pt/docs/tutorials/adicionar-usuarios-a-organizacao-compradora)
- [Adicionar ou editar unidades organizacionais](https://help.vtex.com/pt/docs/tutorials/adicionar-ou-editar-unidades-organizacionais)
- [Adicionar ou editar budgets](https://help.vtex.com/pt/docs/tutorials/adicionar-ou-editar-budgets)
- [Adicionar ou editar Políticas de compras](https://help.vtex.com/pt/docs/tutorials/adicionar-ou-editar-politicas-de-compras)
- [Adicionar ou editar campos contábeis](https://help.vtex.com/pt/docs/tutorials/adicionar-ou-editar-campos-contabeis)
- [Configurar métodos de autenticação por unidade organizacional](https://help.vtex.com/pt/docs/tutorials/configurar-metodos-de-autenticacao-por-unidade-organizacional)
- [Habilitar login na organização via provedor de identidade (IdP) externo](https://help.vtex.com/pt/docs/tutorials/habilitar-login-na-organizacao-via-provedor-de-identidade-idp-externo)
