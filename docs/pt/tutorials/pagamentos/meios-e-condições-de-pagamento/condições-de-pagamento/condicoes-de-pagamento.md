---
title: 'Configurar condições de pagamento'
createdAt: 2017-04-27T22:04:07.105Z
updatedAt: 2026-12-02T00:00:00.000Z
contentType: tutorial
productTeam: Financial
slugEN: how-to-configure-payment-conditions
locale: pt
hidden: false
---

Condições de pagamento são as opções de pagamento exibidas no checkout da loja. Cada condição define como um meio de pagamento é oferecido: à vista, parcelado com ou sem juros, com parcelamento automático ou com [condições especiais de pagamento](/pt/docs/tutorials/condicoes-especiais).

## Antes de começar

- Cadastre a [integração de pagamento](/pt/docs/tutorials/afiliacoes-de-gateway) com o provedor que vai processar a condição.
- Confirme com o gateway ou adquirente se a bandeira ou o meio de pagamento está disponível no sistema deles. Faça essa verificação antes de criar a condição, que é ativada durante a configuração.

## Criar uma condição de pagamento

Os passos a seguir são comuns a todas as condições de pagamento e usam o cartão de crédito como exemplo. No passo 3, você também pode escolher outros meios de pagamento, como cartões de débito, cobranded e private label, promissórias, boletos e Pix, entre outros.

1. No Admin VTEX, acesse **Configurações da loja > Pagamentos > Configurações**, ou digite **Configurações** na barra de busca no topo da página.
2. Na aba **Condições de pagamento**, clique em `+`.
3. Escolha o meio de pagamento, que neste exemplo é uma bandeira de cartão de crédito.
4. Preencha o campo [Nome da condição](#nome-da-condicao) com um nome que identifique a condição.
5. Em **Status**, ative a condição.
6. No campo **Processar com o provedor**, escolha o provedor que você cadastrou.
7. (Opcional) Para usar um [sistema antifraude](/pt/docs/tutorials/como-configurar-antifraude), selecione **Usar solução antifraude**.
8. Siga as instruções do tipo de condição que deseja criar: [À vista](#a-vista), [Parcelado sem juros](#parcelado-sem-juros), [Parcelado com juros](#parcelado-com-juros) ou [Parcelamento automático](#parcelamento-automatico).

> ⚠️ Alterações nas condições de pagamento podem levar até 10 minutos para aparecer no checkout da loja.

### À vista

![pagamento-a-vista pt](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/pagamentos/meios-e-condições-de-pagamento/condições-de-pagamento/condicoes-de-pagamento_1.png)

1. Em **À vista ou parcelado?**, selecione **À vista**.
2. Clique em `Salvar`.

### Parcelado sem juros

![parcelamento-sem-juros pt](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/pagamentos/meios-e-condições-de-pagamento/condições-de-pagamento/condicoes-de-pagamento_2.png)

1. Em **À vista ou parcelado?**, selecione **Parcelado**.
2. No campo [Total de parcelas](#total-de-parcelas), informe as parcelas em sequência (ex.: `1-10`) ou individuais (ex.: `1,3,6`).
3. No campo [Parcela mínima](#parcela-minima), informe o valor mínimo de cada parcela.
4. Em [Faturas](#faturas), selecione qualquer uma das opções. O campo é obrigatório, mas não altera o valor das parcelas sem juros.
5. Clique em `Salvar`.

### Parcelado com juros

![parcelamento-com-juros pt](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/pagamentos/meios-e-condições-de-pagamento/condições-de-pagamento/condicoes-de-pagamento_3.png)

1. Em **À vista ou parcelado?**, selecione **Parcelado**.
2. No campo [Total de parcelas](#total-de-parcelas), informe as parcelas em sequência (ex.: `1-10`) ou individuais (ex.: `1,3,6`).
3. No campo [Parcela mínima](#parcela-minima), informe o valor mínimo de cada parcela.
4. Em [Faturas](#faturas), selecione se a cobrança ocorre no início ou no fim do período.
5. Clique em `Adicionar juros`.
6. Em **Juros(%)**, informe a taxa de juros de cada quantidade de parcelas. O campo aceita valores com até 2 casas decimais, por exemplo, `1,25` ou `10,89`.
7. (Opcional) Para escolher entre juros compostos e simples, clique em `Alterar`, ao lado de **Juros composto aplicado**, e selecione a opção no campo **Tipo de juros**.
8. Clique em `Salvar`.

![Juros - pt](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/pagamentos/meios-e-condições-de-pagamento/condições-de-pagamento/condicoes-de-pagamento_4.png)

### Parcelamento automático

No parcelamento automático, as regras de parcelamento são configuradas diretamente no provedor de pagamento, fora do ambiente VTEX. Para usar essa opção, selecione **Sim** no campo **Usa parcelamento externo** na [configuração do provedor](/pt/docs/tutorials/afiliacoes-de-gateway). Depois, conclua os [passos comuns](#criar-uma-condicao-de-pagamento) e siga estas instruções:

1. Em **À vista ou parcelado?**, selecione **Automático**.
2. Clique em `Salvar`.

## Campos de parcelamento e juros

### Nome da condição

Identificador interno da condição de pagamento no Admin. Você pode criar várias condições para o mesmo meio de pagamento (ex.: "Visa 10x sem juros" e "Visa 12x com juros"), desde que diferenciadas por bandeira, parcelamento ou [condições especiais](/pt/docs/tutorials/condicoes-especiais).

### Total de parcelas

Define quantas opções de parcelamento estarão disponíveis:

- **Sequencial:** `1-10` cria opções de 1x até 10x.
- **Individual:** `1,3,6` cria apenas 1x, 3x e 6x.

### Parcela mínima

O campo **Parcela mínima** define o valor mínimo de cada prestação. Parcelas cujo valor calculado fique abaixo desse limite não são exibidas no checkout. Por exemplo, com parcela mínima de R$ 50 e pedido de R$ 200, no máximo 4x será oferecido (R$ 50 por parcela), mesmo que tenham sido configuradas até 10x.

### Faturas

O campo **Faturas** define se a cobrança é calculada no início ou no fim de cada período, o que altera o valor final da parcela. Ele só é considerado em parcelamentos com juros. Veja as fórmulas em [Como é feito o cálculo do parcelado com juros compostos?](/pt/docs/tutorials/como-e-feito-o-calculo-do-parcelado-com-juros-compostos).

### Juros por parcela

Ao clicar em `Adicionar juros`, uma lista com campos de juros é exibida para cada quantidade de parcelas. É possível definir taxas diferentes por opção (ex.: 1,99% em 6x e 2,49% em 12x). Para mais detalhes sobre juros simples e compostos, consulte [Como escolher o tipo de juros de uma condição de pagamento](/pt/docs/tutorials/como-escolher-o-tipo-de-juros-de-uma-condicao-de-pagamento).

### Exibição de parcelas no checkout

O objetivo do parcelamento é reduzir o montante pago a cada mês. Se, ao aumentar o número de prestações, o valor da parcela não diminui em relação a uma opção com menos parcelas, a plataforma não exibe essas opções no checkout, pois não representam vantagem para o cliente. Isso pode ocorrer, por exemplo, quando o arredondamento resulta no mesmo valor de parcela para quantidades diferentes de prestações.

> ℹ️ Se você configurou mais parcelas do que as exibidas no checkout, verifique a **Parcela mínima**, o valor do pedido e as taxas de juros configuradas para cada quantidade de parcelas.

## Remover condição de pagamento

Para deixar de oferecer uma condição de pagamento sem perder a configuração, desative-a no campo **Status** e clique em `Salvar`. Para remover a condição, siga estas instruções:

1. No Admin VTEX, acesse **Configurações da loja > Pagamentos > Configurações**, ou digite **Configurações** na barra de busca no topo da página.
2. Na aba **Condições de pagamento**, clique na condição de pagamento que deseja remover.
3. Clique no ícone de lixeira 🗑.

![Remover condição de pagamento](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/pagamentos/meios-e-condições-de-pagamento/condições-de-pagamento/condicoes-de-pagamento_5.png)

## Saiba mais

- [Configurar condições especiais de pagamento](https://help.vtex.com/pt/docs/tutorials/condicoes-especiais)
- [Como escolher o tipo de juros de uma condição de pagamento](https://help.vtex.com/pt/docs/tutorials/como-escolher-o-tipo-de-juros-de-uma-condicao-de-pagamento)
- [Como é feito o cálculo do parcelado com juros compostos?](https://help.vtex.com/pt/docs/tutorials/como-e-feito-o-calculo-do-parcelado-com-juros-compostos)
