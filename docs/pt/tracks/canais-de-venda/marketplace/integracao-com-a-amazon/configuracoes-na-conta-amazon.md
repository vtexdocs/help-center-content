---
title: 'Configurações de conta na Amazon'
id: 43L0dpbjLBz6tcim1BbTzf
status: PUBLISHED
createdAt: 2019-02-28T23:01:18.628Z
updatedAt: 2026-12-04T18:30:00.000Z
publishedAt: 2023-03-08T20:38:03.932Z
firstPublishedAt: 2019-02-28T23:02:20.905Z
contentType: trackArticle
productTeam: Channels
slugEN: amazon-account-settings
locale: pt
trackId: 6sgd4Pagy3wNsWKBvmIFrP
trackSlugEN: integracao-com-a-amazon
order: 3
---

## Criação de uma conta de seller na Amazon

A primeira etapa para integrar sua loja VTEX à Amazon é [criar](https://venda.amazon.com.br/?ld=elbrsoa_savtexdirect_linkna) e [configurar](https://sellercentral.amazon.com.br/gp/help/external/help.html?itemID=201468450&language=pt_BR&ref=efph_201468450_cont_201468440) uma conta de seller no ambiente da Amazon. 

Para cada região que for vender seus produtos, é necessário criar uma nova conta com domínio diferente. Por exemplo, se você já vende no Brasil, mas deseja vender nos Estados Unidos é necessário abrir uma conta de seller na Amazon Estados Unidos.

## Autorização da VTEX no painel da Amazon

Após criar sua conta de seller, você deverá autorizar a VTEX na sua conta Amazon Seller Central. A integração usa a API de vendedores da Amazon (SP-API), então a autorização é feita por redirecionamento: você não precisa copiar ID do vendedor nem token de autorização. Siga as instruções abaixo:

1. No Admin VTEX, acesse **Marketplace > Conexões > Marketplaces e integrações**.
2. Na linha da **Amazon**, clique em `Conectar`. Se a integração já estiver conectada, o botão exibido é `Editar`.

![Lista de marketplaces e integrações com a Amazon](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tracks/canais-de-venda/marketplace/integracao-com-a-amazon/configuracoes-na-conta-amazon_1.png)

3. Na página da Amazon, clique em **Autorização**. Você será direcionado para a tela do Amazon Seller Central.
4. No Seller Central, clique na caixa de seleção confirmando que você está de acordo com os termos expostos.
5. Clique em **Autorizo**.

Após realizar a autorização, você será redirecionado para o Admin VTEX. Na página da Amazon, o status **Você está autenticado** indica que esta etapa da integração está concluída.

![Página da Amazon no Admin com o status Você está autenticado](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tracks/canais-de-venda/marketplace/integracao-com-a-amazon/configuracoes-na-conta-amazon_2.png)

> ℹ️ Caso alguma dúvida sobre essa etapa persista, [acesse a documentação do Seller Central da Amazon.](https://sellercentral.amazon.com/learn/courses?ref_=su_course_accordion&moduleId=1f61fcd3[…]-ed90359ff166&modLanguage=Portuguese&videoPlayer=youtube)
