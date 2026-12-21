---
title: 'Configurar pagamentos com promissória'
createdAt: 2018-06-21T20:20:24.484Z
updatedAt: 2026-12-08T00:00:00.000Z
contentType: tutorial
productTeam: Financial
slugEN: setting-up-payments-with-notes-payable
locale: pt
hidden: false
---

Promissória é uma promessa de pagamento entre o lojista e o cliente que precisa ser aprovada pelo lojista para que a transação seja concluída. No checkout, o cliente escolhe a promissória pelo nome que a loja definiu, como "Crédito", e o pagamento é cobrado fora da VTEX, por exemplo, por boletos ou faturamento controlados pelo lojista.

Na VTEX, sua loja pode oferecer promissórias customizadas, com regras próprias de validade, aprovação e faturamento. Para isso, siga estas etapas:

- [Configurar provedor de pagamento](#configurar-provedor-de-pagamento)
- [Configurar promissória](#configurar-promissoria)
- [Configurar condição de pagamento](#configurar-condicao-de-pagamento)

> ⚠️ As informações deste artigo não se referem às condições de pagamento **Promissory** ou **CardPromissory** disponíveis no Admin em **Configurações da loja > Pagamentos > Configurações > Condições de pagamento**.

> ⚠️ Lojas que usam o [**B2B Buyer Portal**](https://help.vtex.com/pt/docs/tutorials/b2b-buyer-portal-pt) precisam da promissória compatível com esse produto. O cartão no Admin não exibe o número do meio de pagamento. O endereço de acesso direto está em [Configurações do contrato](https://help.vtex.com/pt/docs/tutorials/configuracoes-do-contrato).

## Configurar provedor de pagamento

O provedor que processa a promissória precisa suportar esse meio de pagamento. Você pode usar o conector **Promissory** ou outro provedor com suporte a promissórias, cadastrado conforme o tutorial específico dele na [Lista de provedores de pagamento por país](/pt/docs/tutorials/lista-de-provedores-de-pagamento-por-pais). Para saber mais sobre o cadastro de provedores, acesse [Cadastrar provedores de pagamento e antifraude](/pt/docs/tutorials/afiliacoes-de-gateway).

Para cadastrar o conector Promissory, siga estes passos:

1. No Admin VTEX, acesse **Configurações da loja > Pagamentos > Provedores**, ou digite **Provedores** na barra de busca no topo da página.
2. Clique em `Novo provedor`.
3. Digite **Promissory** na barra de busca e clique no nome do conector.
4. Em **Validade da promissória em dias (máx. de 180)**, defina o número de dias que o pagamento pode ficar pendente antes de perder a validade. Esse prazo só se aplica quando **Autorizar automaticamente** está como **não**.
5. Em **Autorizar automaticamente**, selecione **sim** para aprovar o pagamento de imediato ou **não** para [aprová-lo manualmente](#aprovar-pagamentos-manualmente).
6. Clique em `Salvar`.

> ⚠️ Os campos **Validade da promissória** e **Autorizar automaticamente** aparecem em dois formulários: no cadastro do provedor Promissory, em **Provedores**, e em cada promissória customizada, em **Pagamentos customizados**. Para evitar comportamentos inesperados, use os mesmos valores nos dois lugares.

## Configurar promissória

Após cadastrar o provedor de pagamento, siga estes passos:

1. No Admin VTEX, acesse **Configurações da loja > Pagamentos > Configurações**, ou digite **Configurações** na barra de busca no topo da página.
2. Clique na aba **Pagamentos customizados**.
3. Em **Promissórias**, clique em uma das caixas disponíveis de configuração (Configurar).
4. Preencha os seguintes campos:

   - **Nome:** nome que será usado para identificar o pagamento.
   - **Descrição:** detalhes sobre a condição de pagamento.
   - **Validade da promissória:** número de dias que o pagamento pode ficar pendente antes de perder a validade. Esse prazo só se aplica quando **Autorizar automaticamente** está como **No**.
   - **Autorizar automaticamente:** define se os pagamentos serão aprovados automaticamente (**Yes**) ou [manualmente](#aprovar-pagamentos-manualmente) (**No**).
   - **Modificar margem:** margem percentual permitida para alteração no valor de um pagamento feito com promissória. Preencha esse campo se sua loja precisar permitir [alterações em pedidos](https://help.vtex.com/pt/docs/tutorials/como-funciona-a-alterar-pedido) pagos com promissória.
   - **Ativar divisão de pagamento:** define se a promissória usará o [split de pagamento](/pt/docs/tutorials/split-de-pagamento). Com essa opção ativada, quando a venda envolver lojas do marketplace, a promissória é dividida entre os sellers e o marketplace.
   - **Faturamento automático:** número de dias, de 1 a 30, entre a autorização do pagamento e o faturamento automático da promissória. O valor padrão é 15 dias.

   > ⚠️ Recomendamos a aprovação automática (**Yes** na promissória customizada e **sim** no provedor) somente quando o pagamento for feito na entrega ou na retirada do pedido na loja. Com essa opção, o pedido passa automaticamente para o status **Preparando entrega**, sem nenhuma verificação de pagamento.

5. Clique em `Salvar`.

> ⚠️ O Admin VTEX permite configurar até 20 promissórias customizadas por padrão. Para ampliar esse limite (máximo de 100 por conta), abra um ticket no [Suporte VTEX](https://supporticket.vtex.com/support).

## Configurar condição de pagamento

A promissória customizada só aparece no checkout depois que você a associa a uma condição de pagamento. Na condição, selecione no campo **Processar com o provedor** o provedor que você cadastrou em [Configurar provedor de pagamento](#configurar-provedor-de-pagamento). Para criar a condição, siga as instruções de [Configurar condições de pagamento](/pt/docs/tutorials/condicoes-de-pagamento).

## Aprovar pagamentos manualmente

Quando **Autorizar automaticamente** está como **No**, o pedido fica no status **Pagamento pendente** até que o pagamento seja aprovado. Para aprová-lo, clique em `Aprovar pagamento` na [página de detalhes do pedido](/pt/docs/tutorials/pagina-de-detalhes-do-pedido) ou use o endpoint [Send payment notification](https://developers.vtex.com/docs/api-reference/orders-api#post-/api/oms/pvt/orders/-orderId-/payments/-paymentId-/payment-notification) da Orders API.

> ℹ️ Para aprovar pagamentos, você precisa ter um [perfil de acesso](/pt/docs/tutorials/perfis-de-acesso) com o [recurso do License Manager](/pt/docs/tutorials/recursos-do-license-manager) `Notify payment`, na categoria `OMS access` do produto **OMS**.
