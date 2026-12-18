---
title: 'Como é feito o cálculo do parcelado com juros compostos?'
createdAt: 2019-01-24T20:46:01.816Z
updatedAt: 2026-12-04T17:31:00.000Z
contentType: tutorial
productTeam: Financial
slugEN: how-do-you-calculate-payments-in-installments-with-compound-interest
locale: pt
hidden: false
---

Em uma [condição de pagamento parcelado com juros](/pt/docs/tutorials/condicoes-de-pagamento#parcelado-com-juros) que usa juros compostos, o valor da parcela depende da data de cobrança selecionada no campo **Faturas** da condição de pagamento. Para entender a diferença entre juros simples e compostos e saber como alterar o tipo de juros, veja [Como escolher o tipo de juros de uma condição de pagamento](/pt/docs/tutorials/como-escolher-o-tipo-de-juros-de-uma-condicao-de-pagamento).

O campo **Faturas** oferece duas opções:

- **Início do período:** o cálculo considera que a primeira parcela é cobrada no momento da compra, sem juros sobre esse primeiro período, o que resulta em parcelas menores que as da cobrança no fim do período.
- **Fim do período:** o cálculo considera que a primeira parcela é cobrada um período depois da compra, de modo que o saldo acumula juros desde o início.

As fórmulas das duas opções usam as seguintes variáveis:

- `i`: taxa de juros por período, ou seja, por parcela, informada no campo **Juros(%)** da condição de pagamento e usada na fórmula em forma decimal (1% = 0,01).
- `n`: número de parcelas.
- `PV`: valor presente, ou seja, o valor total da compra sem juros.

## Fim do período

Na cobrança no fim do período, o valor da parcela é calculado da seguinte forma:

```
Parcela = PV × i / [1 − 1 / (1 + i)^n]
```

## Início do período

Na cobrança no início do período, o valor da parcela é o da cobrança no fim do período dividido por `(1 + i)`, já que o primeiro período não tem juros:

```
Parcela = parcela no fim do período / (1 + i)
```

## Exemplos

Os exemplos abaixo usam taxa de juros de 1% por parcela (`i = 0,01`), 12 parcelas (`n = 12`) e valor presente de R$ 1.000 (`PV = 1.000`).

### Fim do período

```
Parcela = 1.000 × 0,01 / [1 − 1 / (1 + 0,01)^12] = 88,84
```

### Início do período

```
Parcela = 88,84 / (1 + 0,01) = 87,96
```

### Comparação entre as opções

Com os mesmos valores de compra, taxa e número de parcelas, a cobrança no início do período resulta em parcelas e juros totais menores:

| | Início do período | Fim do período |
|---|---|---|
| Parcela | R$ 87,96 | R$ 88,84 |
| Total pago (12 parcelas) | R$ 1.055,52 | R$ 1.066,08 |
| Juros totais | R$ 55,52 | R$ 66,08 |
