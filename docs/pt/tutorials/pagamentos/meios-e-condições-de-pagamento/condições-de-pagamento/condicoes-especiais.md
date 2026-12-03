---
title: 'Configurar condições especiais de pagamento'
createdAt: 2017-04-27T22:03:58.783Z
updatedAt: 2026-12-03T00:00:00.000Z
contentType: tutorial
productTeam: Financial
slugEN: special-conditions
locale: pt
hidden: false
---

As condições especiais são regras que você adiciona a uma condição de pagamento para customizá-la. Você pode adicionar quantas regras forem necessárias e, dependendo do meio de pagamento que deseja aceitar, usar as seguintes condições especiais:

- [Condição comercial](#condição-comercial): aplica a condição de pagamento de acordo com os SKUs do carrinho.
- [Política comercial](#política-comercial): disponibiliza a condição de pagamento apenas em políticas comerciais específicas.
- [Banco emissor](#banco-emissor): restringe a condição de pagamento a cartões emitidos por bancos específicos.
- [Período](#período): define as datas em que a condição de pagamento é válida.

Para conferir quais delas estão disponíveis para um meio de pagamento, abra a condição de pagamento correspondente e clique em `Adicionar condição especial`, como mostra a imagem a seguir.

![condições especiais de pagamento](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/pagamentos/meios-e-condições-de-pagamento/condições-de-pagamento/condicoes-especiais_1.png)

## Antes de começar

Todos os procedimentos desta página partem de uma condição de pagamento já criada. Para criar ou abrir uma condição de pagamento, no Admin VTEX, acesse **Configurações da loja > Pagamentos > Configurações** e clique na aba **Condições de Pagamentos**. Para mais detalhes, veja [Configurar condições de pagamento](/pt/docs/tutorials/condicoes-de-pagamento).

## Condição comercial

Possibilita definir uma regra de pagamento para cada agrupamento de SKUs, considerando o impacto desses itens no valor total do carrinho. Para que funcione corretamente, é necessário criar condições comerciais diferentes do padrão do sistema e garantir que os SKUs que deverão obedecer a essa regra estejam devidamente associados à condição comercial. Saiba como cadastrar uma condição comercial e associá-la a um SKU em [Cadastrar condição comercial](/pt/docs/tutorials/como-cadastrar-condicao-comercial).

### Como funciona o arrasto

Por padrão, uma condição de pagamento configurada com uma condição comercial é aplicada sempre que pelo menos um SKU associado a essa condição comercial estiver no carrinho. Assim, se houver duas condições de pagamento para o mesmo meio de pagamento, cuja única diferença é a condição comercial, e o carrinho tiver SKUs associados a cada uma delas, as duas se aplicam ao carrinho e prevalece a que oferecer o menor preço final para o cliente.

O arrasto troca a regra de pelo menos um SKU por um percentual: no campo **Quando o percentual de SKUs dessa condição for maior que:**, você define quanto do valor total do carrinho os itens associados à condição comercial precisam superar para que a condição de pagamento seja aplicada.

> ⚠️ O cálculo considera o valor total dos itens (preço × quantidade) associados à condição comercial em relação ao valor total do carrinho, e não apenas a quantidade de SKUs.

### Configurar a condição comercial

![condicao-comercial pt](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/pagamentos/meios-e-condições-de-pagamento/condições-de-pagamento/condicoes-especiais_2.png)

1. Dentro da condição de pagamento, clique em `Adicionar condição especial`.
2. Em seguida, clique em `Condição Comercial`.
3. Selecione a condição desejada na lista.
4. (Opcional) No campo **Quando o percentual de SKUs dessa condição for maior que:**, informe o percentual do [arrasto](#como-funciona-o-arrasto).
5. Salve as alterações.

### Exemplos

#### Condição comercial sem arrasto

Considere a seguinte configuração:

- SKU A associado à condição comercial personalizada.
- SKU B associado à condição comercial padrão.
- Condição de pagamento de 10x com juros de 2,5% em todas as parcelas, configurada com a condição comercial personalizada.
- Condição de pagamento de 10x **sem juros**, configurada com a condição comercial padrão.

**Carrinho 1**
Somente com SKU A, será apresentada a possibilidade de pagar em até 10x com juros de 2,5%.

**Carrinho 2**
Somente com SKU B, será apresentada a possibilidade de pagar em até 10x sem juros.

**Carrinho 3**
Com os SKUs A e B, as duas condições de pagamento se aplicam e prevalece a de menor preço final, ou seja, será apresentada a possibilidade de pagar em até 10x sem juros.

Para aplicar ou não os juros de acordo com a representatividade do SKU A no valor total do carrinho, configure o [arrasto](#como-funciona-o-arrasto).

#### Condição comercial com arrasto

Imagine que você precise oferecer parcelamento em 24x sem juros apenas quando as televisões da sua loja representarem mais de 70% do valor do carrinho e, em qualquer outro cenário, apenas parcelamento em 10x sem juros.

Nesse cenário, considere que a condição comercial das televisões já foi cadastrada e associada aos SKUs correspondentes e que a loja tem duas condições de pagamento configuradas:

- Uma condição de pagamento de 24x sem juros, configurada com essa condição comercial e arrasto de 70%.
- Uma condição de pagamento de 10x sem juros, sem arrasto.

Confira como o checkout trata dois carrinhos diferentes:

**Carrinho 1**
1 televisão no valor de R$ 8.000.
2 videogames no valor de R$ 1.000 cada.

Nesse caso, o valor total do carrinho é de R$ 10.000, com a televisão representando 80% dele. Portanto, será apresentada a condição de pagamento de 24x sem juros, uma vez que foi superado o percentual de 70% configurado no arrasto da condição de pagamento.

**Carrinho 2**
2 televisões no valor de R$ 3.000 cada.
1 computador no valor de R$ 4.000.

Nesse caso, o valor total do carrinho é de R$ 10.000, com as televisões representando 60% do valor total do carrinho. Sendo assim, será apresentada ao cliente a condição de pagamento de 10x sem juros.

É possível configurar diversos outros cenários, de acordo com as necessidades da loja e com a forma como as condições de pagamento são combinadas com as condições comerciais.

## Política comercial

Permite disponibilizar uma condição de pagamento em uma ou mais políticas comerciais específicas. Se essa condição especial não for configurada, a condição de pagamento será apresentada em todas as políticas comerciais da loja.

### Configurar a política comercial

![politica-comercial pt](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/pagamentos/meios-e-condições-de-pagamento/condições-de-pagamento/condicoes-especiais_3.png)

1. Dentro da condição de pagamento, clique em `Adicionar condição especial`.
2. Em seguida, clique em `Política Comercial (Canal de Vendas)`.
3. Selecione as políticas desejadas.
4. Salve as alterações.

### Exemplo prático

Imagine que sua loja oferece pagamento com até 10x sem juros e 12x com juros no cartão de crédito Visa, mas também tem uma política comercial para vender produtos da marca Samsung em um hotsite próprio, com parcelamento em até 24x sem juros. Nesse caso, bastaria criar uma nova condição de pagamento com cartão de crédito Visa, com 24 parcelas sem cadastro de juros, e adicionar a política comercial definida para a venda dos produtos da Samsung.

## Banco emissor

Permite restringir uma condição de pagamento a cartões de crédito ou de débito emitidos por um banco específico, de acordo com o país.

### Configurar o banco emissor

> ⚠️ Por padrão, a informação de que um cartão tem co-brand não está cadastrada na base de dados da VTEX, e o campo **Co-brand** só aparece se sua loja tiver enviado a lista de cartões com co-brand à VTEX. Para segmentar uma condição de pagamento por cartões da loja, envie essa lista ao time de suporte da VTEX por meio de um ticket antes de seguir os passos.

Para restringir a condição de pagamento por banco emissor, siga estes passos:

1. Dentro da condição de pagamento, clique em `Adicionar condição especial`.
2. Em seguida, clique em `Banco Emissor`.
3. No campo **Quando o país for:**, selecione o país de origem do banco que emitiu o cartão.
4. No campo **Quando o banco emissor for:**, selecione o banco emissor.
5. (Opcional) Para segmentar por nível do cartão, selecione a opção desejada em **Nível do cartão:**.
6. (Opcional) Para segmentar por co-brand, selecione a opção desejada em **Co-brand**.
7. Salve as alterações.

![banco-emissor pt](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/pagamentos/meios-e-condições-de-pagamento/condições-de-pagamento/condicoes-especiais_4.png)

### Exemplos

#### Banco emissor

O Banco do Brasil oferece condições especiais de pagamento para todos os clientes que utilizam o seu cartão, o Ourocard, tanto na função de débito quanto na de crédito.

Para oferecer essa condição especial na sua loja, bastaria selecionar **Brasil** no campo **Quando o país for:** e **Banco do Brasil** no campo **Quando o banco emissor for:**.

#### Nível do cartão

Digamos que o banco Bradesco tenha um clube de vantagens exclusivo para os clientes que possuam cartão do nível **Standard**. Um dos benefícios poderia ser a possibilidade de parcelar qualquer compra em até 12 vezes, em vez de apenas 11 vezes, opção oferecida para os demais níveis de cartão.

Neste caso, a configuração tem uma etapa a mais que a do exemplo anterior: depois de selecionar **Brasil** e **Bradesco** nos campos **Quando o país for:** e **Quando o banco emissor for:**, respectivamente, você deve escolher a opção **standard** no campo **Nível do cartão:**.

#### Co-brand

Digamos que você deseje oferecer uma condição especial de pagamento para clientes que paguem com o cartão da sua loja. Nesse caso, selecione o banco emissor que é seu parceiro responsável por esse cartão e, em seguida, o nome da sua loja no campo **Co-brand**.

## Período

Permite definir o período de validade da condição de pagamento, que só é aplicada na sua loja entre a data e o horário de início e de término configurados.

### Configurar o período

![periodo pt](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/pagamentos/meios-e-condições-de-pagamento/condições-de-pagamento/condicoes-especiais_5.png)

1. Dentro da condição de pagamento, clique em `Adicionar condição especial`.
2. Em seguida, clique em `Período`.
3. Clique no campo **De** e selecione a data a partir do calendário que aparece.
4. No campo de horário da linha **De**, digite o horário em que a condição passará a valer.
5. Clique no campo **até** e selecione a data a partir do calendário que aparece.
6. No campo de horário da linha **até**, digite o horário em que a condição deixará de ser aplicada.
7. Salve as alterações.

> ⚠️ Os horários das linhas **De** e **até** são gravados no sistema seguindo o padrão UTC.

### Exemplo prático

Imagine que sua loja normalmente oferece parcelamento em até 6x sem juros, mas quer aproveitar as vendas de final de ano para oferecer parcelamento em até 12x sem juros. Nesse caso, bastaria criar uma condição de pagamento de 12x sem juros e configurar nela um período com a data de término em 1º de janeiro do ano seguinte, por exemplo.

> ⚠️ Como as condições de pagamento têm um cache de até 10 minutos no checkout, qualquer alteração nelas pode levar esse tempo para entrar em produção na loja.
