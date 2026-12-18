---
title: 'Logs do Bridge Data Pipeline'
id: 2RFVJZL19nsWBSB4IXA0Z
status: PUBLISHED
createdAt: 2024-09-13T16:45:05.348Z
updatedAt: 2026-12-09T12:00:00.000Z
publishedAt: 2025-03-07T11:30:01.974Z
firstPublishedAt: 2024-09-13T17:17:56.608Z
contentType: tutorial
productTeam: Channels
author: 2p7evLfTcDrhc5qtrzbLWD
slugEN: bridge-logs-data-pipeline
legacySlug: logs-do-bridge-data-pipeline
locale: pt
subcategoryId: oMrzcOMVbBpH0reeMFHFg
---

O conjunto de dados de Bridge inclui informações históricas sobre logs do Bridge. 

> ⚠️ Atualmente, o conjunto de dados fornece somente as informações de logs de rastreamento e de pedidos cancelados.  

Nesta seção você encontra as seguintes informações:  

- [Características dos dados de Bridge](#caracteristicas-dos-dados)  
- [Tabela order_status_change](#tabela-order-status-change)  
- [Análises com dados do Bridge](#analise-com-dados-do-bridge)  
- [Correlações com outros dados](#correlacoes-com-outros-dados)  

## Características dos dados

| Característica | Descrição |
|---|---|
| Fonte de dados | Obtido a partir das informações presentes nas abas **Pedidos** e **Rastreamento** da **Central de sincronização**, em **Marketplace > Conexões > Central de sincronização**. |
| Disponibilidade | VTEX Admin. |
| Histórico | Os dados são mantidos por dois anos, a partir de 2024 para clientes que já utilizam a plataforma VTEX. |
| Intervalo mínimo de atualização | Uma hora. |

## Tabela order_status_change

Conheça a seguir os campos que constituem a tabela:  

| Nome da coluna | Tipo da coluna | Descrição da coluna |
|---|---|---|
| main_account | character varying(100)	 | A conta principal da VTEX associada a esta conta. |
| account_name | character varying(100) | Nome da loja ou conta filha responsável pelo pedido. |
| marketplace | character varying(50) | O nome do marketplace de onde este pedido se originou. |
| bridge_order_id | character varying(300) | Identificador do pedido enviado pelo marketplace. |
| vtex_order_id | character varying(300) | O ID do pedido no OMS da VTEX. Normalmente é o ID do pedido do marketplace com um prefixo de ID afiliado. |
| marketplace_order_id | character varying(300) | O ID do pedido no marketplace externo. |
| bridge_log_type | character varying(25) | Indica se a atualização é de um evento de pedido (entrada ou aprovação do pedido) ou evento de rastreamento (fatura, status de entrega). |
| bridge_log_status | character varying(25) | Indica o status da entrada do log. Os status possíveis são, success, warning e error.|
| bridge_log_message | character varying(65535) | A mensagem visível para o comerciante no bridge. |
| update_timestamp | timestamp without time zone | O horário em que a integração processou a atualização. |
| batch_id | character(13) | O ID de cada lote de dados. Lembre-se de que esta tabela tem atualizações em suas linhas, o que faz com que o batch_id seja atualizado no momento da atualização. |

## Análises com dados do Bridge

Aqui estão algumas análises que você pode realizar usando a tabela Bridge:  

- **Análise de pedidos do marketplace:** compreenda os logs associados aos seus pedidos de marketplaces externos.  
- **Insights sobre logs de marketplaces externos:** realize análises em lote sobre mensagens de marketplaces externos relacionadas ao rastreamento e cancelamento de pedidos.  

## Correlações com outros dados

Os dados do Bridge estão relacionados aos dados de [pedidos](/pt/docs/tutorials/precos-data-pipeline-beta), proporcionando uma análise abrangente de compras e vendas. Abaixo está um exemplo:

**Análise abrangente de pedidos provenientes de marketplaces externos:** integrar este modelo de dados com os dados de [pedidos](/pt/docs/tutorials/precos-data-pipeline-beta) fornece uma visão completa dos pedidos vendidos via marketplace externo. Use o `order_id` para unir ambas as tabelas.

### Conheça outros Conjuntos de dados

- [Catálogo](/pt/docs/tutorials/catalogo-data-pipeline)
- [Inventário](/pt/docs/tutorials/inventario-data-pipeline-beta)
- [Navegação](/pt/docs/tutorials/navegacao-data-pipeline-beta)
- [Pagamentos](/pt/docs/tutorials/pagamentos-data-pipeline-beta)
- [Pedidos](/pt/docs/tutorials/pedidos-data-pipeline-beta)
- [Promoção](/pt/docs/tutorials/promocoes-data-pipeline-beta)
- [Vale-presente](/pt/docs/tutorials/vale-presente-data-pipeline)

