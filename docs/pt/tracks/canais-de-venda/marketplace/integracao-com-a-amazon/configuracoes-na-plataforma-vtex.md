---
title: 'Configurações na plataforma VTEX'
id: 37hdzaRUhJqRfXH1bIRXAa
status: PUBLISHED
createdAt: 2019-02-28T23:02:24.211Z
updatedAt: 2026-12-04T18:30:00.000Z
publishedAt: 2025-01-09T15:52:41.921Z
firstPublishedAt: 2019-02-28T23:11:20.994Z
contentType: trackArticle
productTeam: Channels
slugEN: vtex-platform-settings
locale: pt
trackId: 6sgd4Pagy3wNsWKBvmIFrP
trackSlugEN: integracao-com-a-amazon
order: 4
---

Feita as configurações na plataforma da Amazon, iremos começar as configurações na plataforma da VTEX.

Antes de seguir, confirme que você já [autorizou a VTEX na sua conta Amazon](/pt/docs/tracks/configuracoes-na-conta-amazon#autorizacao-da-vtex-no-painel-da-amazon). Com a autorização concluída, o Admin VTEX exibe o status **Você está autenticado** na página da Amazon.

## Definição da política comercial na Amazon

Na VTEX, uma [política comercial](/pt/docs/tutorials/como-funciona-uma-politica-comercial) é o que determina o sortimento de produtos, preços e estratégia de envio em um canal de venda. Ou seja, é por meio da política comercial que você define as configurações que serão aplicadas aos seus produtos na Amazon.

Se as mesmas configurações de catálogo, preço e estratégia de envio da sua loja VTEX forem utilizadas na Amazon, não é preciso [criar uma política comercial](/pt/docs/tutorials/criar-uma-politica-comercial) nova, porque uma mesma política comercial pode ser usada para diferentes canais de venda.

Só será necessário [configurar uma política comercial para marketplace](/pt/docs/tutorials/configurando-a-politica-comercial-para-marketplace) específica, se você tiver algum dos seguintes objetivos:

- Oferecer na Amazon uma seleção diferente de produtos.
- Disponibilizar uma quantidade de estoque diferente.
- Enviar preços diferentes para a Amazon.
- Enviar promoções diferentes para a Amazon
- Configurar outras condições de pagamento.
- Definir uma estratégia de envio diferente.

Para consultar as políticas comerciais da sua conta, acesse **Configurações da loja > Políticas comerciais** no Admin VTEX.

![Lista de políticas comerciais no Admin VTEX](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tracks/canais-de-venda/marketplace/integracao-com-a-amazon/configuracoes-na-plataforma-vtex_1.png)

Para [contratar políticas comerciais adicionais](/pt/docs/tutorials/contratacao-de-politica-comercial-adicional), basta preencher o [Formulário de Liberação de Política Comercial](https://docs.google.com/forms/d/e/1FAIpQLSe9qCGB_KM_xsV5e9uNe06JE8tMZrWcv6EuHUOmqTiM8oRW7w/viewform). Em caso de dúvidas, entre em contato com o nosso time de Growth Operations em [*Suporte*](https://supporticket.vtex.com/support) selecionando a opção **Comercial** e o tipo de solicitação `Criação de Política Comercial`.

Para cada política comercial adicional, é cobrado um valor mensal, seja ela utilizada para integração com marketplaces certificados, parceiros, externos ou VTEX. 

## Definição da Estratégia de Envio

Para vender seus produtos na Amazon é preciso determinar uma Estratégia de Envio, ou seja, informar qual será a logística de entrega dos seus produtos. A Estratégia de Envio é composta de três etapas logísticas: [Política de Envio](/pt/docs/tutorials/politica-de-envio), [Estoque](/pt/docs/tutorials/estoque) e [Doca](/pt/docs/tutorials/gerenciar-doca).

A Política de Envio estabelece o conjunto de regras das condições de frete, ou seja, informações de custo, transporte e tempo de entrega. Além disso, é também por meio Política de Envio que é feita a associação de qual será o local de armazenamento dos seus produtos (Estoque), e qual será o espaço de escoamento desses produtos (Doca).

Para configurar a estratégia de envio, acesse **Envio > Estratégia de envio** no Admin VTEX, onde estão as abas **Políticas de envio**, **Docas** e **Estoques**.

Se for do seu interesse utilizar a mesma Estratégia de Envio definida para sua loja VTEX na integração com a Amazon, não é necessário criar novas configurações de logística. Se, no entanto, você deseja criar uma Estratégia de Envio específica para o marketplace, é necessário realizar os seguintes passos:

1. [Cadastrar Política de envio](/pt/docs/tutorials/politica-de-envio#cadastrar-uma-politica-de-envio), associada à política comercial usada na integração.
2. [Cadastrar Doca](/pt/docs/tutorials/gerenciar-doca), associada à política comercial usada na integração.
3. [Cadastrar Estoque](/pt/docs/tutorials/gerenciar-estoque), associado à Doca criada no passo anterior.

Caso você queira conferir se as configurações foram realizadas corretamente, você pode fazer uma [simulação de envio](/pt/docs/tutorials/simulador-de-envio). O Simulador de envio é uma ferramenta que possibilita checar as condições de entrega do produto sem de fato abrir um pedido.

> ℹ️ A Amazon seleciona o frete conforme a [planilha](/pt/docs/tutorials/planilha-de-frete) exportada pelo lojista. Por isso, é importante que os dados da planilha [exportada](/pt/docs/tutorials/importando-e-exportando-planilha-de-estoque) correspondam aos da planilha cadastrada na VTEX, para reduzir a chance de erros de divergência.

### Tempo de custo

Na Amazon existe o campo *"fulfillment latency"*, que é usado para configurar o tempo de preparo da entrega de determinado produto. Para utilizá-lo na configuração com a Amazon, é necessário preencher o campo **Tempo de Custo** no [cadastro da doca](/pt/docs/tutorials/gerenciar-doca) associada à [política comercial](#definicao-da-politica-comercial-na-amazon) usada para a Amazon. Caso esse campo não esteja preenchido, a Amazon usará o valor padrão deles (2 dias).

> ⚠️ O preenchimento desse campo é fundamental, porque caso sua loja esteja atrasando na entrega do pedido, sua conta pode ser bloqueada.
