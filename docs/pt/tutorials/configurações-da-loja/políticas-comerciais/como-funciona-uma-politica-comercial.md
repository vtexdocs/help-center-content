---
title: 'Políticas Comerciais'
id: 6Xef8PZiFm40kg2STrMkMV
status: PUBLISHED
createdAt: 2021-05-25T20:05:42.155Z
updatedAt: 2026-11-30T15:20:00.000Z
publishedAt: 2025-04-09T12:57:02.151Z
firstPublishedAt: 2021-05-25T20:17:12.408Z
contentType: tutorial
productTeam: Others
author: 0QBQws7rk0t5Mnu8fgfUv
slugEN: how-trade-policies-work
legacySlug: como-funciona-uma-politica-comercial
locale: pt
subcategoryId: 6J3wx7KM4oysymsWuUACyY
categoryCover: true
seeAlso:
    - "/pt/docs/tutorials/criar-uma-politica-comercial"
    - "/pt/docs/tutorials/configurando-a-politica-comercial-para-marketplace"
---

Na VTEX, políticas comerciais agrupam as configurações de catálogo, preços, promoções, logística, segmentação de clientes e pagamentos para diferentes estratégias de venda. É necessário [criar uma nova política comercial](/pt/docs/tutorials/criar-uma-politica-comercial) quando uma dessas configurações for diferente entre os canais de venda em que sua loja atua. O tempo de resposta (SLA) para criar uma política comercial é de três dias úteis (72 horas).

Políticas comerciais permitem diferenciar condições de venda para lojas que atuam como [marketplaces](/pt/docs/tutorials/configurando-a-politica-comercial-para-marketplace), para lojas que atuam como sellers, para lojas com ecommerce próprio, lojas físicas ou lojas B2B, por exemplo.

Políticas comerciais moldam a navegação do site de uma loja para o tipo de usuário que o acessa, segmentando condições de venda para cada público. Portanto, por mais que diferentes canais de venda possam compartilhar a mesma política comercial, nunca há mais de uma política comercial atuando ao mesmo tempo em um canal de vendas.

Confira como diferentes configurações da VTEX se relacionam com políticas comerciais:

- [Catálogo](#catalogo)    
- [Preços](#precos)    
- [Promoções](#promocoes)    
- [Estratégia de envio](#estrategia-de-envio)    
- [Pagamentos](#pagamentos)    
- [Master data](#master-data)  
- [Gerenciamento de conta](#gerenciamento-de-conta)  

Para adicionar uma nova política comercial, acesse o Admin VTEX. Usuários com o perfil Owner (admin) podem realizar essa ação diretamente pela interface. Para mais informações, consulte o artigo [Criar uma política comercial](https://help.vtex.com/pt/docs/tutorials/criar-uma-politica-comercial).

Cada cliente da plataforma VTEX tem um contrato que define os parâmetros para a contratação de políticas comerciais. Essas políticas são projetadas para oferecer benefícios específicos, complementando a política comercial nativa incluída automaticamente em cada conta. Para as políticas comerciais adicionais, estabelecemos as [regras de cobrança](#regras-de-cobranca).


## Catálogo
Ao [cadastrar produtos](/pt/docs/tutorials/adicionar-ou-editar-produto) no catálogo, é possível restringir sua disponibilidade para determinadas políticas comerciais. Dessa forma, o catálogo é segmentado de acordo com diferentes estratégias de negócio. Essas estratégias podem incluir a segmentação de produtos por região, para um marketplace, ou para tipos específicos de clientes, como funcionários, por exemplo. Saiba mais em [Catálogo](/pt/docs/tracks/catalogo-definicao-de-conceito).

## Preços
É possível definir preços diferentes para o mesmo SKU a partir da política comercial. Essa aplicação da política comercial não é equivalente a criar uma promoção, pois depende da estratégia de precificação do seu negócio. Pode ser usada para diferenciar preços entre clientes B2C e B2B, ou entre lojas físicas e venda em um marketplace. É possível aplicar [regras de preço](/pt/docs/tutorials/configurar-regra-de-preco-para-politica-comercial) e [preços fixos](/pt/docs/tracks/preco-fixo-definicao-de-conceito)  para diferenciar preços e markups entre produtos, categorias ou marcas específicas. Saiba mais [preços](/pt/docs/tracks/precos-101).

## Promoções
É possível restringir a disponibilidade de promoções para certas políticas comerciais. Ao criar uma promoção exclusiva para vendas por aplicativo, para loja física ou para marketplaces selecionados, a política comercial é o que determina quais produtos estarão inclusos na promoção. Saiba mais em [Promoções](/pt/docs/tracks/promocoes).

## Estratégia de envio
É possível definir [estratégias de envio](/pt/docs/tutorials/estrategia-de-envio) específicas para cada canal de venda, vinculando-as a diferentes políticas comerciais. As [docas](/pt/docs/tutorials/doca) e os [estoques](/pt/docs/tutorials/estoque) fazem a conexão entre uma [política de envio](/pt/docs/tutorials/politica-de-envio) e a política comercial em que ela será aplicada. É por meio dessa conexão que as diferentes funcionalidades do módulo Estoque e Entrega identificam quais produtos atendem. Além disso, o fuso horário (timezone) é uma configuração importante da política comercial, pois impacta diretamente na expedição de pedidos. Saiba mais em [Logística](/pt/docs/tracks/logistica-101)

## Pagamentos
Ao criar uma condição de pagamento, é possível restringir sua disponibilidade em certas políticas comerciais por meio de [condições especiais](/pt/docs/tutorials/condicoes-especiais). Isso possibilita determinar uma condição de parcelamento específica para funcionários, restringir a forma de pagamento para determinados sellers ou disponibilizar formas de pagamento específicas para adquirentes parceiros da sua loja.

Ao criar condições de pagamento diferentes sobre o mesmo produto, elas irão concorrer entre si e o sistema do checkout selecionará a opção mais benéfica, considerando o público em questão. Se nenhuma restrição é feita, a política comercial será aplicada em todos os canais de venda. Saiba mais em [Pagamentos](/pt/docs/tracks/pagamentos). 

## Master data
É possível limitar o acesso de uma loja para públicos específicos, como em um site B2B que só permite que empresas cadastradas naveguem, ou quando o site possui um ambiente para clientes exclusivos. Essa configuração  pode ser atendida por meio de um [cluster de clientes no Master Data](/pt/docs/tutorials/como-criar-um-cluster-de-clientes) e da política comercial utilizada na loja. Saiba mais sobre em [Master Data](/pt/docs/tutorials/master-data-pt). 

## Gerenciamento de conta

> ⚠️ Para clientes com muitas subcontas, ou com operação de loja física que possibilita retirada em loja ou com ship from store, criar múltiplas políticas comerciais não é a melhor solução. Sugerimos abrir novas [store names](/pt/docs/tutorials/o-que-e-store-name) para cada uma das lojas operando dentro de uma [account](/pt/docs/tutorials/o-que-e-account-name). 

O excesso de políticas comerciais em um ambiente VTEX faz com que o processo de indexação de produtos na vitrine da loja e a simulação de frete no checkout fiquem mais lentos, possivelmente afetando a conversão de pedidos. Ao segmentar o catálogo por múltiplas políticas comerciais em vez de criar store names com inventário próprio, a loja também pode perder oportunidades de venda e melhores condições de entrega, ao restringir a oferta de produtos. Saiba mais sobre [como criar um store name](/pt/tutorial/como-criar-um-store-name).

## Regras de cobrança
Cada cliente VTEX tem, em seu contrato, valores estabelecidos para a contratação de políticas comerciais adicionais, que têm custo.

Para cada política comercial adicional, é cobrado um valor mensal, seja ela utilizada para integração com marketplaces certificados, parceiros, externos ou VTEX. A cobrança começa a partir da criação da política, mesmo que não haja pedidos sendo realizados.

> ℹ️ Cada conta VTEX já tem uma política comercial nativa, que não se enquadra nestas regras de cobrança.
