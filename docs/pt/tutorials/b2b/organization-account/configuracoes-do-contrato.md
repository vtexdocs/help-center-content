---
title: 'Configurações do contrato'
createdAt: '2026-03-14T10:00:00.000Z'
updatedAt: '2026-12-18T00:00:00.000Z'
contentType: tutorial
productTeam: B2B
slugEN: contract-settings
locale: pt
---

> ⚠️ Esta funcionalidade está disponível apenas para lojas que usam **[B2B Buyer Portal](https://help.vtex.com/pt/docs/tutorials/b2b-buyer-portal-pt)**, atualmente disponível para contas selecionadas.

As configurações do contrato definem como uma organização compradora opera em uma loja **[B2B Buyer Portal](https://help.vtex.com/pt/docs/tutorials/b2b-buyer-portal-pt)**. Essas configurações pertencem ao contrato aberto a partir da página **Contracts** de uma unidade organizacional, na **[Conta da Organização](https://help.vtex.com/pt/docs/tutorials/conta-da-organizacao)**, e aparecem na barra lateral do contrato. Nela, você pode ver as informações básicas do contrato, gerenciar endereços, configurar meios de pagamento e cartões de crédito, selecionar sortimentos de produtos e gerenciar [campos contábeis](https://help.vtex.com/pt/docs/tutorials/campos-contabeis). Nas seções a seguir, "unidade organizacional" se refere à unidade em que você abriu o contrato.

A barra lateral do contrato, chamada de visão do contrato, está disponível nas contas com **[Multi-Entity Purchasing](https://help.vtex.com/pt/docs/tutorials/gerenciar-contratos-da-unidade-organizacional)**, funcionalidade que permite associar mais de um contrato a uma unidade organizacional. Os passos deste artigo descrevem essa visão, que inclui a página **Basic information** e as demais páginas de configuração do contrato. Quando a unidade organizacional tem mais de um contrato, abra na página **Contracts** o contrato que deseja configurar.

> ⚠️ A funcionalidade **Multi-Entity Purchasing** está disponível apenas para contas selecionadas entre as lojas que usam o **[B2B Buyer Portal](https://help.vtex.com/pt/docs/tutorials/b2b-buyer-portal-pt)**.

Para saber como a página **Contracts** exibe os contratos em contas com ou sem **Multi-Entity Purchasing**, consulte [Página Contracts](https://help.vtex.com/pt/docs/tutorials/conta-da-organizacao#pagina-contracts).

<!-- TODO: confirmar no ambiente de teste se, em unidades com mais de um contrato, cada contrato tem configurações próprias (escopo por contrato ou por unidade). Se confirmado, adicionar: "Cada contrato tem suas próprias configurações." -->

Este artigo aborda:

- [Visualizar informações básicas](#visualizar-informações-básicas)
- [Gerenciar endereços](#gerenciar-endereços)
  - [Adicionar um endereço](#adicionar-um-endereço)
  - [Editar um endereço](#editar-um-endereço)
  - [Excluir um endereço](#excluir-um-endereço)
- [Gerenciar meios de pagamento](#gerenciar-meios-de-pagamento)
  - [Configurar a promissória compatível](#configurar-a-promissória-compatível)
  - [Adicionar um meio de pagamento](#adicionar-um-meio-de-pagamento)
  - [Remover um meio de pagamento](#remover-um-meio-de-pagamento)
- [Gerenciar cartões de crédito](#gerenciar-cartões-de-crédito)
  - [Adicionar um cartão de crédito](#adicionar-um-cartão-de-crédito)
  - [Editar um cartão de crédito](#editar-um-cartão-de-crédito)
  - [Excluir um cartão de crédito](#excluir-um-cartão-de-crédito)
- [Selecionar um sortimento de produtos](#selecionar-um-sortimento-de-produtos)
- [Campos contábeis](#campos-contábeis)
- [Saiba mais](#saiba-mais)

## Visualizar informações básicas

A página **Basic information** exibe informações básicas sobre o contrato, incluindo nome, email e data de criação. Essas informações não podem ser editadas.

<!-- TODO: verificar no ambiente de teste o que uma conta com um único contrato (fora do beta fechado) vê no lugar de **Basic information** e descrever esse caso se o rótulo ou o acesso forem diferentes. -->

1. Na página **Contracts** da **[Conta da Organização](https://help.vtex.com/pt/docs/tutorials/conta-da-organizacao#acessando-a-conta-da-organizacao)**, abra o contrato e clique em **Basic information** na barra lateral.
2. Veja os detalhes na seção **Details**.

## Gerenciar endereços

A página **Addresses** lista todos os endereços disponíveis para a unidade organizacional. Cada endereço mostra o nome e o tipo. Você pode pesquisar, adicionar, editar e excluir endereços nessa página.

Além dos dados de logradouro, você pode associar locations e recipients a um endereço.

Uma location é um ponto específico de entrega dentro de um local, como doca, departamento ou área interna. Por exemplo, o pedido é enviado ao endereço da empresa, mas a entrega é na Doca-3456.

Recipients são pessoas cadastradas na organização compradora para receber pedidos naquele endereço.

### Adicionar um endereço

1. Na página **Contracts** da **[Conta da Organização](https://help.vtex.com/pt/docs/tutorials/conta-da-organizacao#acessando-a-conta-da-organizacao)**, abra o contrato e clique em **Addresses** na barra lateral.
2. Na página **Addresses**, clique no ícone de adição `+`.
3. No painel **Add address**, você pode escolher um endereço entre os já cadastrados para sua organização. Se ainda não houver endereço cadastrado ou quiser salvar um novo, preencha as informações nas abas a seguir:
    - Na aba **Details**, preencha os campos de endereço:
        - **Country:** selecione o país.
        - **Address Name:** informe um nome para identificar o endereço.
        - **Street Address:** informe o logradouro.
        - **Apt, Suite, Building (optional):** informe complementos, se necessário.
        - **City:** informe a cidade.
        - **State:** selecione o estado.
        - **Postal Code:** informe o CEP ou código postal.
        - **Address Type:** selecione o tipo de endereço.
    - Na aba **Locations**, opcionalmente adicione locations associadas a este endereço. Clique em `Add Location` para incluir mais locations.
    - Na aba **Recipients**, opcionalmente adicione recipients para este endereço. Clique em `Add recipient` para incluir mais recipients, cada um com **Name** e **Phone Number**.
4. Clique em `Add`.

### Editar um endereço

1. Na página **Contracts** da **[Conta da Organização](https://help.vtex.com/pt/docs/tutorials/conta-da-organizacao#acessando-a-conta-da-organizacao)**, abra o contrato e clique em **Addresses** na barra lateral.
2. Na página **Addresses**, na linha correspondente, clique no ícone de menu <i class="fas fa-ellipsis-v" aria-hidden="true"></i> > `Edit details`.
3. Faça as alterações desejadas nas informações do endereço.
4. Clique em `Save`.

O menu de cada endereço também oferece as ações a seguir:

- `Open`: ver os detalhes do endereço.
- `Add Locations`: adicionar locations ao endereço.
- `Add Recipients`: adicionar recipients ao endereço.
- `Set as default`: definir o endereço como padrão da unidade.
- `Remove from Unit`: remover o endereço da unidade organizacional atual sem excluí-lo.

### Excluir um endereço

> ❗ Excluir um endereço é permanente e não pode ser desfeito. O endereço pode ser usado por várias unidades organizacionais. Ao excluir, o endereço e todos os seus dados são removidos de todas as unidades associadas. O histórico de uso é mantido para auditoria.

1. Na página **Contracts** da **[Conta da Organização](https://help.vtex.com/pt/docs/tutorials/conta-da-organizacao#acessando-a-conta-da-organizacao)**, abra o contrato e clique em **Addresses** na barra lateral.
2. Na página **Addresses**, na linha correspondente, clique no ícone de menu <i class="fas fa-ellipsis-v" aria-hidden="true"></i> > `Delete`.
3. No modal de confirmação, digite o nome do endereço para confirmar.
4. Clique em `Remove`.

## Gerenciar meios de pagamento

A página **Payment methods** lista os meios de pagamento atualmente disponíveis para a unidade organizacional. Você pode adicionar meios dentre as opções disponíveis para a unidade ou remover os existentes.

### Configurar a promissória compatível

Ao configurar meios de pagamento na sua loja, existem diferentes opções de pagamento com promissória, diferenciadas por códigos numéricos.

Para pagamentos com promissória, o **B2B Buyer Portal** é compatível apenas com a promissória do meio de pagamento `207`. Configure essa promissória no **Admin** antes de adicioná-la aos meios de pagamento do contrato.

Para abrir a promissória compatível, acesse a URL `https://{accountName}.myvtex.com/admin/pci-gateway#/custom-payments/promissories/207`, substituindo `accountName` pelo [account name](https://help.vtex.com/pt/docs/tutorials/o-que-e-account-name) da loja.

Não use a busca por promissórias do **Admin** para localizar a promissória compatível.

O primeiro resultado da busca pode ser uma promissória incompatível com o **B2B Buyer Portal**.

Para preencher os demais campos da promissória, consulte [Configurar pagamentos com Promissória](https://help.vtex.com/pt/docs/tutorials/configurar-pagamentos-com-promissoria).

### Adicionar um meio de pagamento

1. Na página **Contracts** da **[Conta da Organização](https://help.vtex.com/pt/docs/tutorials/conta-da-organizacao#acessando-a-conta-da-organizacao)**, abra o contrato e clique em **Payment methods** na barra lateral.
2. Na página **Payment methods**, clique no ícone de adição `+`.
3. No painel **Add payment methods**, selecione os meios de pagamento a adicionar marcando as caixas correspondentes.
4. Clique em `Add`.

Os meios selecionados aparecerão na página **Payment methods** e ficarão disponíveis aos usuários desta unidade no checkout.

### Remover um meio de pagamento

1. Na página **Contracts** da **[Conta da Organização](https://help.vtex.com/pt/docs/tutorials/conta-da-organizacao#acessando-a-conta-da-organizacao)**, abra o contrato e clique em **Payment methods** na barra lateral.
2. Na página **Payment methods**, clique no ícone de remoção `−` correspondente ao meio de pagamento a remover.
3. No modal de confirmação, clique em `Remove`.

> ⚠️ Remover um meio de pagamento impede que usuários desta unidade organizacional o utilizem no checkout.

## Gerenciar cartões de crédito

A página **Credit Cards** exibe todos os cartões disponíveis para a unidade organizacional. Cada cartão mostra o apelido e uma opção para ativar ou desativar. Você pode adicionar novos cartões, editar dados de cartões existentes e remover cartões.

Cartões de crédito associados ao contrato são compartilhados com a unidade organizacional, mas podem ser restritos com [scopes](https://help.vtex.com/pt/docs/tutorials/visao-geral-de-scopes). No checkout, os compradores selecionam um cartão pelo apelido dentre os cartões vinculados ao contrato e disponíveis para aquela unidade.

### Adicionar um cartão de crédito

1. Na página **Contracts** da **[Conta da Organização](https://help.vtex.com/pt/docs/tutorials/conta-da-organizacao#acessando-a-conta-da-organizacao)**, abra o contrato e clique em **Credit cards** na barra lateral.
2. Na página **Credit Cards**, clique no ícone de adição `+`.
3. No painel **Add Credit Card**, preencha os campos a seguir:
    - **Card nickname:** informe um nome para identificar o cartão.
    - Em **Card details:**
        - **Card number:** informe o número do cartão.
        - **Exp MM/YY:** informe a data de validade.
        - **CVV:** informe o código de segurança.
        - **Cardholder name:** informe o nome impresso no cartão.
    - Em **Billing address:**
        - **Address line 1:** informe o endereço de cobrança.
        - **Address line 2 (optional):** informe complementos, se necessário.
        - **City:** informe a cidade.
        - **State:** selecione o estado.
4. Clique em `Add`.

### Editar um cartão de crédito

Depois de adicionar um cartão de crédito, só é possível editar o apelido.

1. Na página **Contracts** da **[Conta da Organização](https://help.vtex.com/pt/docs/tutorials/conta-da-organizacao#acessando-a-conta-da-organizacao)**, abra o contrato e clique em **Credit cards** na barra lateral.
2. Na página **Credit Cards**, na linha correspondente, clique no ícone de menu <i class="fas fa-ellipsis-v" aria-hidden="true"></i> > `Edit`.
3. No painel **Edit Credit Card**, atualize o apelido do cartão.
4. Clique em `Save`.

### Excluir um cartão de crédito

> ❗ Excluir um cartão de crédito é permanente e não pode ser desfeito.

1. Na página **Contracts** da **[Conta da Organização](https://help.vtex.com/pt/docs/tutorials/conta-da-organizacao#acessando-a-conta-da-organizacao)**, abra o contrato e clique em **Credit cards** na barra lateral.
2. Na página **Credit Cards**, na linha correspondente, clique no ícone de menu <i class="fas fa-ellipsis-v" aria-hidden="true"></i> > `Delete`.
3. No modal de confirmação, clique em `Delete`.

## Selecionar um sortimento de produtos

Um sortimento de produtos é o conjunto de produtos disponíveis aos compradores de uma unidade organizacional. Na barra lateral do contrato, os sortimentos de produtos ficam na página **Assortments**, onde você escolhe qual sortimento de produtos os usuários da unidade organizacional podem acessar. Cada unidade organizacional pode ter um sortimento ativo por vez. Unidades diferentes podem usar sortimentos distintos quando as regras do negócio exigem catálogos ou seleções separados.

<!-- TODO: confirmar na UI os rótulos **Assortments** no item da barra lateral e no título da página (antes eram **Product assortment** e **Product assortments**). -->

1. Na página **Contracts** da **[Conta da Organização](https://help.vtex.com/pt/docs/tutorials/conta-da-organizacao#acessando-a-conta-da-organizacao)**, abra o contrato e clique em **Assortments** na barra lateral.
2. Na página **Assortments**, selecione o sortimento desejado na lista clicando no botão de opção correspondente.

A seleção é salva automaticamente.

## Campos contábeis

[Campos contábeis](https://help.vtex.com/pt/docs/tutorials/campos-contabeis) configurados pela organização compradora aparecem como itens individuais de menu na barra lateral do contrato. Esses campos coletam informações adicionais durante o checkout, como centros de custo, números de pedido de compra (PO) ou códigos de departamento.

Para saber como adicionar ou gerenciar esses campos, consulte [Adicionar ou editar campos contábeis](https://help.vtex.com/pt/docs/tutorials/adicionar-ou-editar-campos-contabeis).

## Saiba mais

- [Gerenciar contratos da unidade organizacional](https://help.vtex.com/pt/docs/tutorials/gerenciar-contratos-da-unidade-organizacional)

