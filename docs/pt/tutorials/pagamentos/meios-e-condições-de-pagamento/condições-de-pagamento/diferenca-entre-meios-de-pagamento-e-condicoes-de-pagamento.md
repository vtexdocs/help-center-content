---
title: 'Diferença entre meios de pagamento e condições de pagamento'
createdAt: 2018-02-23T12:28:37.517Z
updatedAt: 2026-12-07T00:00:00.000Z
contentType: tutorial
productTeam: Financial
slugEN: difference-between-payment-methods-and-payment-conditions
locale: pt
hidden: false
---

Meios de pagamento e condições de pagamento são conceitos diferentes que você usa ao configurar os pagamentos da sua loja VTEX. Entender essa diferença é necessário para começar a vender, porque um meio de pagamento só fica disponível para o cliente depois que você cria uma condição de pagamento para ele.

Os __meios de pagamento__ são as formas que o cliente usa para pagar a compra. A VTEX dá suporte a vários meios de pagamento, como cartões de crédito e de débito, boletos bancários, carteiras digitais e vales, entre outros.

Já as __condições de pagamento__ são as regras com que cada meio de pagamento é oferecido na sua loja, e são elas que aparecem para o cliente como opções de pagamento na finalização da compra. Em cada condição de pagamento, você define:

- O meio de pagamento e o provedor que vai processá-lo.
- Se o pagamento é à vista ou parcelado e, no caso de parcelamento, o número de parcelas, o valor da parcela mínima e os juros.
- Se a transação passa por uma solução antifraude.
- [Condições especiais](/pt/docs/tutorials/condicoes-especiais), opcionais, que restringem a condição a critérios como banco emissor, política comercial ou período de validade.

Por exemplo, para oferecer o meio de pagamento cartão de crédito Visa, você pode criar uma condição de pagamento que permite parcelar a compra em até 3x sem juros. Também é possível criar mais de uma condição para o mesmo meio de pagamento, como uma de até 3x sem juros e outra de até 12x com juros.

Para configurar uma condição de pagamento no Admin VTEX, primeiro [cadastre o provedor de pagamento](/pt/docs/tutorials/afiliacoes-de-gateway) que vai processá-la em __Configurações da loja > Pagamentos > Provedores__ e, depois, crie a condição em __Configurações da loja > Pagamentos > Configurações__, na aba __Condições de Pagamentos__, como descrito em [Configurar condições de pagamento](/pt/docs/tutorials/condicoes-de-pagamento).

## Artigos relacionados

- [Como funciona o módulo de Pagamentos](/pt/docs/tracks/como-funciona-o-modulo-de-pagamentos)
- [Configurar condições de pagamento](/pt/docs/tutorials/condicoes-de-pagamento)
- [Cadastrar provedores de pagamento e antifraude](/pt/docs/tutorials/afiliacoes-de-gateway)
