---
title: 'Configurar recorrência em condições de pagamento'
createdAt: 2017-06-29T20:56:04.718Z
updatedAt: 2026-12-07T21:19:00.000Z
contentType: tutorial
productTeam: Financial
slugEN: how-to-set-up-recurrence-in-payment-conditions
locale: pt
hidden: false
---

A recorrência faz parte da [condição especial](/pt/docs/tutorials/condicoes-especiais) **Data de vencimento** e permite limitar uma condição de pagamento a dias da semana e horários específicos, com ou sem um período de validade. Com ela, você pode, por exemplo, oferecer parcelamento em 12x sem juros apenas aos sábados e domingos.

## Como configurar

Antes de começar, crie a [condição de pagamento](/pt/docs/tutorials/condicoes-de-pagamento) que receberá a recorrência. Para configurar a recorrência, siga os passos abaixo:

1. No Admin VTEX, acesse **Configurações da loja** > **Pagamentos** > **Configurações**, ou digite **Configurações** na barra de busca no topo da página.
2. Clique na aba **Condições de pagamento**.
3. Clique na condição de pagamento que deseja configurar.
4. Clique em **Adicionar condição especial**.
5. Selecione **Data de vencimento**.
6. Se quiser limitar a condição a um período de validade, preencha em **Apenas para o período** as datas e os horários de início e fim nos campos **De** e **até**, conforme descrito em [Configurar condições especiais de pagamento](/pt/docs/tutorials/condicoes-especiais#periodo).
7. Em **Recorrência**, mantenha a opção **Todos os dias** marcada ou desmarque-a e selecione os dias da semana desejados.
8. Preencha os campos **Horário de início** e **Horário de término**.
9. Em **Fuso horário**, selecione o fuso horário em que os horários da recorrência devem ser considerados.
10. Para adicionar outra recorrência, clique no botão `+` e repita os passos 7 a 9.
11. Clique em **Salvar**.

> ⚠️ Os horários definidos nos campos **De** e **até** são gravados no padrão UTC. Considere a diferença em relação ao fuso horário da sua loja ao preenchê-los.

Depois que você salvar, a condição de pagamento passa a ser oferecida no checkout somente nos dias e horários configurados. Como as mudanças nas condições de pagamento podem levar até 10 minutos para serem aplicadas no checkout, aguarde esse prazo e simule uma compra dentro e outra fora desses dias e horários para confirmar que a condição aparece apenas na primeira.

