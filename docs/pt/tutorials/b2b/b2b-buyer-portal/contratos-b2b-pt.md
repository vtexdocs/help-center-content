---
title: 'Contratos B2B'
createdAt: '2025-02-12T10:00:00.000Z'
updatedAt: '2025-02-12T10:00:00.000Z'
contentType: tutorial
productTeam: B2B
slugEN: b2b-contracts
locale: pt
---

Um contrato estabelece as condições comerciais entre um cliente B2B e sua loja. Ele centraliza o gerenciamento de acordos de compra, definindo quais produtos os compradores podem acessar, quais preços se aplicam a eles e quais meios de pagamento podem usar.

> ⚠️ Esta funcionalidade está disponível apenas para lojas que usam o **[B2B Buyer Portal](https://help.vtex.com/pt/docs/tutorials/b2b-buyer-portal-pt)**, atualmente disponível para contas selecionadas.

Os contratos são armazenados na entidade de dados `CL` do **[Master Data v1](https://help.vtex.com/pt/docs/tutorials/master-data-pt)**. Esta é a mesma entidade que armazena dados de compradores em cenários B2C, mas, para contratos B2B, ela segue a estrutura de campos definida na [API de Contratos B2B](https://developers.vtex.com/docs/api-reference/b2b-contracts-api), que habilita a funcionalidade do **[B2B Buyer Portal](https://help.vtex.com/pt/docs/tutorials/b2b-buyer-portal-pt)**.

## Dados

O contrato contém as informações básicas sobre o comprador B2B, incluindo informações de contato (email e números de telefone) e informações corporativas (nome fantasia e documento corporativo, entre outras). Também contém especificações de condições comerciais.

### Condições comerciais

O contrato define as condições comerciais que se aplicam ao comprador B2B. Você pode configurar:

* **Tabelas de preço:** associe uma ou mais [tabelas de preço](https://help.vtex.com/pt/docs/tracks/tabelas-de-preco-definicao-de-conceito) ao contrato.
* **Coleções de produtos:** selecione quais [coleções de produtos](https://help.vtex.com/pt/docs/tracks/colecoes-definicao-de-conceito) o contrato tem acesso, limitando quais produtos os compradores podem visualizar e comprar.
* **Meios de pagamento:** especifique quais meios de pagamento os compradores podem usar para transações.
* **Cartões de crédito:** defina quais cartões de crédito os compradores têm permissão para usar durante o checkout.

## Contratos e organizações compradoras

Cada contrato é associado à [unidade raiz](https://help.vtex.com/pt/docs/tutorials/unidades-organizacionais#estrutura-hierarquica-de-unidades-organizacionais) de uma organização compradora, que representa a organização como um todo.

### Unidades com mais de um contrato

> ⚠️ Esta funcionalidade está disponível apenas para contas selecionadas entre as lojas que usam o **[B2B Buyer Portal](https://help.vtex.com/pt/docs/tutorials/b2b-buyer-portal-pt)**.

Com **[Multi-Entity Purchasing](https://help.vtex.com/pt/docs/tutorials/unidades-organizacionais#unidades-com-mais-de-um-contrato)**, qualquer unidade organizacional, raiz ou filha, pode ser associada a até 20 contratos. Uma unidade filha só pode receber contratos que já estejam associados à unidade raiz.

Quando a unidade tem mais de um contrato, o comprador escolhe o contrato ativo em cada sessão, e cada pedido usa um único contrato. Para trocar de contrato, definir o contrato padrão e adicionar ou remover contratos de unidades filhas, consulte [Gerenciar contratos da unidade organizacional](https://help.vtex.com/pt/docs/tutorials/gerenciar-contratos-da-unidade-organizacional).

## Gerenciamento de contratos

Operadores de lojas B2B podem criar, editar e excluir contratos por meio da [API de Contratos B2B](https://developers.vtex.com/docs/api-reference/b2b-contracts-api). Cada contrato é identificado por um ID de contrato único que é gerado automaticamente pela VTEX quando o contrato é criado.

Depois de criar um contrato, os operadores da loja o associam à unidade raiz da organização compradora. Essa associação é uma etapa separada da criação do contrato, feita via API.

<!-- TODO (Q3b): add a link to the supported API for associating contracts with the root unit once product confirms which API it is. -->

> ⚠️ Ao criar ou atualizar contratos, você deve enviar cada campo no formato definido na referência da [API de Contratos B2B](https://developers.vtex.com/docs/api-reference/b2b-contracts-api). Caso contrário, o módulo **Checkout** não conseguirá preencher automaticamente os dados durante o fluxo de compra. Saiba mais sobre [Preenchimento automático de dados do cliente](https://help.vtex.com/pt/docs/tutorials/smartcheckout-preenchimento-automatico-de-dados-do-cliente).

> ℹ️ Membros da organização compradora podem gerenciar algumas informações de contrato (como email e número de telefone) por meio da interface **[Conta da Organização](https://help.vtex.com/pt/docs/tutorials/conta-da-organizacao)**.
