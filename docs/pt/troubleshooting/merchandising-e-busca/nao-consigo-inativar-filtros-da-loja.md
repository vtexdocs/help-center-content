---
title: 'Não consigo inativar filtros da loja'
createdAt: '2026-12-09T17:41:57.793Z'
updatedAt: '2026-12-09T17:41:57.793Z'
contentType: tutorial
productTeam: 'Catalog'
slugEN: cant-deactivate-store-filters
locale: pt
---

Este artigo explica como fazer um filtro de campo de produto ou de valor de campo deixar de aparecer na loja depois de ser inativado no Catálogo. Inativar o valor e [reindexar a base](https://help.vtex.com/pt/docs/tutorials/catalog/nao-consigo-indexar-um-produto-do-catalogo/), por si só, não remove o filtro: ele continua aparecendo enquanto houver produtos associados a ele, e o Admin não permite mais desfazer essa associação depois que o valor foi inativado. Para campos inativados, eles deixam de aparecer com atraso, sem necessidade do procedimento de API descrito neste artigo. O problema desta issue é específico dos valores.

## Antes de começar

- Acesso ao Admin VTEX, com permissão para editar categorias e campos de produto em [Catálogo](https://help.vtex.com/pt/docs/tracks/especificacoes-definicao-de-conceito).
- Um papel personalizado no License Manager com o recurso Catalog > Content > **Product management**, necessário para chamar a Catalog API que desfaz a associação do produto com o campo ou valor inativado. Não há papel predefinido para esse recurso.
- Conhecimento de como autenticar e chamar endpoints da [Catalog API](https://developers.vtex.com/docs/api-reference/catalog-api).

## Passo a passo

Siga as instruções a seguir para que um filtro de campo ou de valor de campo deixe de aparecer na loja depois de inativado:

1. No Admin VTEX, acesse **Catálogo > Categorias**, abra a categoria em que o campo foi criado e, em **Campo (Produto)**, inative o campo de produto ou, em **Valores**, inative o valor do campo que não deve mais aparecer como filtro.

   > ⚠️ Nunca inative um campo marcado como **Obrigatório** sem antes torná-lo não obrigatório. Inativar um campo obrigatório pode inativar os produtos associados a ele.

2. Use a Catalog API para consultar quais produtos ainda têm o campo ou valor associado. Faça uma requisição `GET` para o endpoint de especificações do produto, informando o ID do produto:

   ```
   GET https://{accountName}.vtexcommercestable.com.br/api/catalog_system/pvt/products/{productId}/specification
   ```

   > ⚠️ **Lacuna de conteúdo:** forma de identificar em massa todos os produtos afetados, quando há um grande volume de produtos (as fontes citam contas com mais de 10 mil produtos). Fonte esperada: documentação da Catalog API ou do time de Catálogo sobre consultas em lote. Indisponível porque: as fontes (issue e ticket) só mostram a consulta produto a produto e não indicam um método em massa.

3. Para cada produto encontrado, chame o endpoint de atualização de especificação do produto da [Catalog API](https://developers.vtex.com/docs/api-reference/catalog-api#post-/api/catalog_system/pvt/products/-productId-/specification), informando o ID ou o nome do campo, para desfazer a associação do produto com o campo ou valor inativado:

   ```
   POST https://{accountName}.vtexcommercestable.com.br/api/catalog_system/pvt/products/{productId}/specification
   ```

   > ⚠️ **Lacuna de conteúdo:** corpo exato da requisição (payload) que remove a associação do produto com o campo ou valor, por exemplo se um valor vazio limpa o campo. Fonte esperada: documentação da Catalog API ou confirmação do time de Catálogo. Indisponível porque: nem a issue, nem o ticket de suporte referenciado informam o payload usado.

4. Repita a consulta do passo dois e a remoção do passo três para todos os produtos identificados, até que nenhum produto ativo esteja mais associado ao campo ou valor inativado.

Depois de desfazer a associação de todos os produtos encontrados, o filtro deixa de aparecer na loja. Nas fontes consultadas, essa atualização foi observada no site poucos minutos depois da remoção via API.
