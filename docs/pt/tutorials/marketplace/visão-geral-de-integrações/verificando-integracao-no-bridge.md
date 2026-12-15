---
title: 'Central de sincronização'
id: tutorials_422
status: PUBLISHED
createdAt: 2017-04-27T22:05:50.596Z
updatedAt: 2026-12-09T12:00:00.000Z
publishedAt: 2025-06-10T18:20:24.338Z
firstPublishedAt: 2017-04-27T23:03:24.679Z
contentType: tutorial
productTeam: Channels
author: 2p7evLfTcDrhc5qtrzbLWD
slugEN: checking-integrations-in-bridge
legacySlug: verificando-integracao-no-bridge
locale: pt
subcategoryId: 6riYYNZCpO8wyksi8Ksgyq
---

A **Central de sincronização** reúne os logs das integrações entre a sua loja VTEX e os marketplaces. Nela, você acompanha o que foi enviado ou recebido em cada canal, identifica o que falhou e reprocessa os registros com problema.
Para acessar a página, no Admin VTEX, clique em **Marketplace > Conexões > Central de sincronização**, ou digite **Central de sincronização** na barra de busca no topo da página.

Nesse artigo você pode explorar os seguintes tópicos:

- [**Estrutura da página**](#estrutura-da-pagina)
- [**Abas**](#abas)
- [**Status dos registros**](#status-dos-registros)
- [**Buscar e filtrar registros**](#buscar-e-filtrar-registros)
- [**Ver os detalhes de um registro**](#ver-os-detalhes-de-um-registro)
- [**Reprocessar um registro**](#reprocessar-um-registro)
- [**Exportar registros**](#exportar-registros)

## Estrutura da página

A página é dividida em abas, uma para cada tipo de integração. Em todas elas, os registros aparecem em uma tabela, e o número ao lado do nome de cada aba indica a quantidade de registros disponíveis.

![Central de sincronização](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/marketplace/visão-geral-de-integrações/verificando-integracao-no-bridge_1.png)

A tabela é composta pelas seguintes informações, dispostas em colunas:

- **ID:** identificador do registro. Nas abas **Pedidos** e **Rastreamento**, é o número do pedido. Nas abas **Produtos**, **Preço** e **Inventário**, é o ID do SKU no catálogo VTEX.
- **Canal:** marketplace ou integração a que o registro pertence, como **Amazon**, **Mercado Livre Classic** ou **Mercado Livre Premium**.
- **Status:** resultado do último processamento do registro, que pode ser **Sucesso**, **Atenção** ou **Erro**. Saiba mais em [Status dos registros](#status-dos-registros).
- **Data de processamento:** última vez que a plataforma VTEX processou o registro.

> ℹ️ Alguns registros gerados por funcionalidades específicas das integrações têm um sufixo no ID, como `123-experiencia`. O sufixo faz parte do identificador.

## Abas

A Central de sincronização tem uma aba para cada tipo de integração. Veja na tabela o que cada uma exibe.

| Aba | O que exibe |
| :--- | :--- |
| Pedidos | Logs dos pedidos realizados nos marketplaces e integrados à sua loja. Em caso de erro, o registro mostra o motivo. Para solucionar, consulte a seção [Troubleshooting](/pt/subcategory/integracoes--2LcLWCYaEm5qPmOuYUiKIS) do Help Center. |
| Produtos | Logs do envio dos SKUs do catálogo VTEX para os marketplaces. Em caso de erro, o registro mostra o motivo. Após corrigi-lo, [reprocesse o registro](#reprocessar-um-registro). |
| Preço | Logs do envio dos preços dos SKUs para os marketplaces. Em caso de erro, corrija o preço no catálogo e [reprocesse o registro](#reprocessar-um-registro). |
| Inventário | Logs do envio do estoque dos SKUs para os marketplaces. Em caso de erro, faça as correções indicadas na mensagem e [reprocesse o registro](#reprocessar-um-registro). |
| Rastreamento | Logs do envio dos dados de faturamento e entrega dos pedidos para os marketplaces. Em caso de erro, corrija a causa e [reprocesse o registro](#reprocessar-um-registro). |

O número ao lado do nome de cada aba indica a quantidade de registros disponíveis.

## Status dos registros

Cada registro tem um dos status a seguir, destacado por cor:

- **Sucesso:** o registro foi processado e sincronizado com o canal.
- **Atenção:** o registro foi processado, mas há um aviso que pode exigir uma ação sua.
- **Erro:** o registro não foi sincronizado. É necessário corrigir a causa e [reprocessar o registro](#reprocessar-um-registro).

## Buscar e filtrar registros

Para encontrar um registro específico, digite o ID do pedido ou do SKU na barra de busca da aba.

> ℹ️ A busca e os filtros valem para a aba aberta.

Também é possível filtrar a tabela por **Status** e por **Canal**. Cada filtro mostra a quantidade de registros de cada opção, o que ajuda a identificar onde estão os erros antes mesmo de abrir os registros e é possível combinar busca e filtros. Para filtrar a tabela, siga os passos abaixo:

1. Clique em **Status** ou em **Canal**.
2. Selecione a opção desejada. Cada filtro aceita uma opção por vez.
3. Clique em `Aplicar`. Para remover o filtro, clique em `Limpar`.

Os registros apresentados em cada aba pode ser exportada. Para baixar os registros da aba aberta, clique em `Exportar`.

![Filtros da Central de sincronização](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/marketplace/visão-geral-de-integrações/verificando-integracao-no-bridge_2.png)

## Ver os detalhes de um registro

É possível ver os detalhes de processamento de cada registro, como o motivo de um erro ou quais dados foram enviados ao canal de vendas. Para ver esses detaalhes, é possível fazer um a um clicando no registro desejado ou abrir todos os registros da página de uma vez, clique em `Expandir todos`.

> ⚠️ As mensagens são exibidas como foram recebidas da integração. Por isso, algumas podem aparecer em inglês.

Para entender uma mensagem de erro e saber como corrigi-la, consulte a seção [Troubleshooting](/pt/subcategory/integracoes--2LcLWCYaEm5qPmOuYUiKIS) do Help Center, que traz as soluções organizadas por marketplace.

## Reprocessar um registro

Depois de corrigir a causa de um erro ou aviso, reprocesse o registro para que a sincronização seja refeita seguindo os passos abaixo:

1. No Admin VTEX vá em **Marketplace > Conexões > Central de sincronização** ou digite **Central de sincronização** na barra de busca.
2. Na linha do registro desejado, clique no menu de ações <i class="fas fa-ellipsis-v" aria-hidden="true"></i>.
3. Clique no botão `Reprocessar`.

![Menu de ações do registro](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/marketplace/visão-geral-de-integrações/verificando-integracao-no-bridge_3.png)

Na aba **Pedidos**, o menu também traz a opção **Ignorar divergência e reprocessar**. Use essa opção para integrar um pedido que foi fechado no marketplace com um valor diferente do calculado pela VTEX. Saiba mais em [Meu pedido foi fechado com o preço errado](/pt/docs/tutorials/meu-pedido-foi-fechado-com-o-preco-errado). 