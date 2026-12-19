---
title: 'Visão geral de Escopos'
createdAt: '2026-03-10T10:00:00.000Z'
updatedAt: '2026-03-10T10:00:00.000Z'
contentType: tutorial
productTeam: B2B
slugEN: scopes-overview
locale: pt
---

> ⚠️ Esta funcionalidade é exclusiva para lojas que usam [**B2B Buyer Portal**](https://help.vtex.com/pt/docs/tutorials/b2b-buyer-portal-pt), atualmente disponível para contas selecionadas.

**Escopos** são a funcionalidade da [**Conta da organização**](https://help.vtex.com/pt/docs/tutorials/conta-da-organizacao) que permite às organizações compradoras restringirem os atributos de [**Unidades organizacionais**](https://help.vtex.com/pt/docs/tutorials/unidades-organizacionais). Isso permite às empresas controlarem quais informações os compradores de cada unidade organizacional podem ver e usar, limitando o acesso dos usuários ao necessário para suas funções.

Esses atributos são agrupados em dimensões, como contratos, meios e condições de pagamento e endereços. Cada dimensão pode ser restringida no escopo de uma unidade organizacional. Veja a lista completa em [Restrições de dimensões](#restricoes-de-dimensoes).

Cada unidade organizacional possui um escopo próprio, que não é herdado da unidade organizacional à qual está subordinada e sim configurado individualmente. A exceção é a dimensão de [contratos](#contratos): uma unidade filha só pode usar contratos da [unidade raiz](https://help.vtex.com/pt/docs/tutorials/unidades-organizacionais#estrutura-hierarquica-de-unidades-organizacionais), que representa a organização como um todo. Isso vale mesmo quando a unidade filha está subordinada a outra unidade filha.

Veja um exemplo na imagem a seguir, que representa a totalidade de dimensões da **Conta da organização** pelo conjunto ABC e mostra três unidades filhas:

![scopes-overview_1_PT](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/b2b/b2b-buyer-portal/scopes-overview_1_PT.png)

Os cenários apresentados são:

- **Unidade organizacional 1:** não tem um escopo configurado e, portanto, dispõe de todas as dimensões da **Conta da organização**.
- **Unidade organizacional 2:** tem um escopo configurado e dispõe somente da dimensão A.
- **Unidade organizacional 3:** tem um escopo configurado e dispõe somente das dimensões B e C.

## Restrições de dimensões

As restrições que podem ser impostas a **Unidades organizacionais** estão relacionadas a:

- Contratos
- [Meios e condições de pagamento](https://help.vtex.com/pt/docs/tutorials/diferenca-entre-meios-de-pagamento-e-condicoes-de-pagamento)
- Cartões de crédito
- [Coleções](https://help.vtex.com/pt/docs/tutorials/tipos-de-colecao)
- Endereços
- Campos contábeis

> ℹ️ O gerenciamento de **Escopos** via API é feito pela [Organization Units API](https://developers.vtex.com/docs/api-reference/organization-units-api#overview).

### Contratos

A dimensão de contratos define sob quais contratos uma unidade organizacional pode operar. Cada unidade pode ter até 20 contratos. Operar com mais de um contrato por unidade organizacional está disponível apenas para contas selecionadas entre as lojas que usam o **B2B Buyer Portal**.

- **Unidade raiz:** os contratos são associados pelo lojista via API. Não é possível adicionar ou remover contratos da unidade raiz na **Conta da organização**.
- **Unidades filhas:** só podem usar contratos da unidade raiz, e não da unidade à qual estão subordinadas. Na página **Contracts** da unidade, é possível adicionar contratos com `Add contracts` e removê-los, mantendo pelo menos um contrato. Para mais informações, veja o artigo [Gerenciar contratos da unidade organizacional](https://help.vtex.com/pt/docs/tutorials/gerenciar-contratos-da-unidade-organizacional).

## Perfis de acesso de storefront

Para visualizar e gerenciar o escopo de uma unidade organizacional, o perfil de [**Storefront Roles**](https://developers.vtex.com/docs/guides/storefront-roles) do usuário deve ter os recursos `View_Organization_Unit` e `Edit_Organization_Unit`.

> ℹ️ Para mais informações, veja o artigo [Adicionar usuários à organização compradora](https://help.vtex.com/pt/docs/tutorials/adicionar-usuarios-a-organizacao-compradora).
