---
title: 'Unidades organizacionais'
createdAt: '2026-03-05T10:00:00.000Z'
updatedAt: '2026-12-18T00:00:00.000Z'
contentType: tutorial
productTeam: B2B
slugEN: organizational-units
locale: pt
---

> ⚠️ Esta funcionalidade está disponível apenas para lojas que usam [B2B Buyer Portal](https://help.vtex.com/pt/docs/tutorials/b2b-buyer-portal-pt), atualmente disponível para contas selecionadas.

Em operações B2B, o comprador é uma empresa e não um consumidor individual. Cada empresa é representada por uma organização compradora que mantém relacionamento comercial com a loja.

Empresas geralmente possuem múltiplas filiais, departamentos, centros de custo e fluxos internos de aprovação. Cada uma dessas áreas pode ter autonomia de compra, orçamento próprio ou regras financeiras específicas. As unidades organizacionais permitem representar essa estrutura dentro de uma loja VTEX com operação B2B.

## Estrutura de organizações compradoras

Uma loja VTEX com operação B2B pode conter múltiplas organizações compradoras. Cada organização:

* Possui um ou mais contratos B2B
* Opera de forma independente das demais organizações
* Pode ter múltiplas subdivisões internas (unidades organizacionais)

As unidades organizacionais são utilizadas para modelar a estrutura interna de uma única organização compradora.

A hierarquia da operação segue o seguinte modelo:

```mermaid
flowchart TB
    L["Loja"]

    L --> A["Organização compradora A"]
    L --> B["Organização compradora B"]

    A --> A1["Unidade organizacional A1"]
    A --> A2["Unidade organizacional A2"]

    B --> B1["Unidade organizacional B1"]
    B --> B2["Unidade organizacional B2"]
```

Uma unidade organizacional é uma subdivisão hierárquica dentro de uma organização compradora específica. Essa estrutura define como regras comerciais e acessos são aplicados.

Em vez de criar múltiplas contas ou múltiplas organizações compradoras para representar áreas internas da mesma empresa, é possível organizar sua hierarquia internamente por meio de unidades organizacionais e aplicar regras distintas para cada área, mantendo uma única organização compradora.

## Estrutura hierárquica de unidades organizacionais

A estrutura de unidades organizacionais segue um modelo em árvore. Toda organização compradora possui uma **unidade raiz**, que representa a organização como um todo. A partir dela, podem ser criadas **unidades filhas**, que representam subdivisões como filiais, departamentos ou centros de custo.

```mermaid
flowchart TB
  R[Unidade raiz]
  R --> C1[Unidade filha]
  R --> C2[Unidade filha]
  R --> C3[Unidade filha]
  C2 --> G1[Unidade filha]
  C2 --> G2[Unidade filha]
  G2 --> GG1[Unidade filha]
```

A unidade raiz é o nível mais alto da hierarquia. As unidades filhas podem existir em múltiplos níveis, refletindo a estrutura real da empresa. Existem regras gerais definidas no [contrato](#contrato), mas cada unidade pode possuir [regras específicas](#configuracoes-por-unidade-organizacional), respeitando sua posição na hierarquia.

## Contrato

Os contratos B2B de uma organização compradora são associados à unidade raiz pelo lojista, via API. Uma unidade organizacional pode ter até 20 contratos, como descrito em [Unidades com mais de um contrato](#unidades-com-mais-de-um-contrato).

As condições comerciais definidas nos contratos da unidade raiz são herdadas pelas unidades filhas. Isso significa que preços, políticas e acordos comerciais negociados com a empresa são aplicados a toda a estrutura. Em unidades com mais de um contrato, o usuário opera sob um único contrato ativo em cada sessão, e as condições aplicadas seguem esse contrato, como descrito em [Usuários de unidades organizacionais](#usuarios-de-unidades-organizacionais). Além disso, é possível definir [configurações por unidade](#configuracoes-por-unidade-organizacional), permitindo segmentação interna sem necessidade de criar contas ou organizações compradoras separadas.

Para entender como contratos são configurados e gerenciados, consulte:

* [Contratos B2B](https://help.vtex.com/pt/docs/tutorials/contratos-b2b-pt)

### Unidades com mais de um contrato

Com **[Multi-Entity Purchasing](https://help.vtex.com/pt/docs/tutorials/gerenciar-contratos-da-unidade-organizacional)**, uma unidade organizacional pode operar com mais de um contrato, até o limite de 20 contratos.

> ⚠️ Esta funcionalidade está disponível apenas para contas selecionadas entre as lojas que usam o [B2B Buyer Portal](https://help.vtex.com/pt/docs/tutorials/b2b-buyer-portal-pt).

Nesse modelo, valem as seguintes regras:

* **Contratos da unidade raiz:** são associados pelo lojista via API. Não é possível adicionar ou remover contratos da unidade raiz pela [Conta da Organização](https://help.vtex.com/pt/docs/tutorials/conta-da-organizacao).
* **Contratos das unidades filhas:** uma unidade filha só pode receber contratos da unidade raiz, e não da unidade à qual está subordinada. Também é possível remover contratos de uma unidade filha, desde que pelo menos um contrato permaneça associado a ela.
* **Contrato padrão:** um dos contratos da unidade é o padrão. Ele aparece primeiro na lista de contratos e no seletor de contratos da loja.

**Multi-Entity Purchasing** atende usuários de uma organização compradora que compram sob diferentes contratos na mesma loja. Representantes de vendas e agentes de atendimento que compram em nome de uma empresa devem usar a personificação de usuários. **Multi-Entity Purchasing** também é diferente das funcionalidades **Order on Behalf** e **Remote Buyer Support**.

Para adicionar ou remover contratos e definir o contrato padrão, consulte [Gerenciar contratos da unidade organizacional](https://help.vtex.com/pt/docs/tutorials/gerenciar-contratos-da-unidade-organizacional).

## Configurações por unidade organizacional

Além das condições definidas nos contratos, cada unidade pode operar com regras próprias. Entre as configurações que podem variar por unidade organizacional estão:

* Sortimento de produtos visíveis
* Métodos e condições de pagamento
* Endereços de entrega e faturamento
* Campos customizáveis no checkout
* Regras de aprovação de pedidos

Essa segmentação permite alinhar a operação da loja às políticas internas da empresa compradora.

Saiba mais na documentação a seguir:

* [Políticas de compras](https://help.vtex.com/pt/docs/tutorials/politicas-de-compras)
* [Visão geral de Budgets](https://help.vtex.com/pt/docs/tutorials/visao-geral-de-budgets)
* [Campos customizáveis no checkout](https://help.vtex.com/pt/docs/tutorials/campos-contabeis)

## Usuários de unidades organizacionais

A unidade à qual o usuário está vinculado define sua operação dentro da plataforma. Cada usuário pertence a uma única unidade organizacional. No momento do login na loja, a plataforma identifica a unidade organizacional do usuário e aplica automaticamente as regras configuradas para aquela unidade.

Quando a unidade tem [mais de um contrato](#unidades-com-mais-de-um-contrato), o usuário opera sob um único contrato ativo em cada sessão e pode trocá-lo sem sair da unidade organizacional. Cada carrinho e cada pedido usam um único contrato.

## Perfis de acesso e permissões do storefront

O escopo de atuação do usuário membro de uma unidade organizacional em uma loja B2B é definido pela combinação de dois elementos:

* **Unidades organizacionais**, que determinam o grupo em que o usuário está contido.
* **Perfis de acesso do storefront**, que definem o papel do usuário na organização reunindo determinadas permissões para realizar ações na frente de loja.

Saiba mais em [Adicionar usuários à organização compradora](https://help.vtex.com/pt/docs/tutorials/adicionar-usuarios-a-organizacao-compradora).

## Experiência de compra

As unidades organizacionais garantem que a experiência de navegação reflita a estrutura organizacional da empresa compradora.

Cada área da empresa opera com:

* Regras comerciais adequadas
* Permissões compatíveis com seu papel
* Governança e autonomia

Dessa forma, a plataforma permite que uma única empresa B2B opere com múltiplas estruturas internas, mantendo as condições comerciais negociadas com a empresa e o controle operacional.
