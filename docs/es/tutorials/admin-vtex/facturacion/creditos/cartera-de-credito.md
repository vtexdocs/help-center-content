---
title: 'Cartera de crédito'
createdAt: '2026-10-08T00:00:00.000Z'
updatedAt: '2026-12-02T00:00:00.000Z'
contentType: tutorial
productTeam: Billing
slugEN: credit-wallet
locale: es
subcategoryId: credit-wallet
seeAlso:
  - "/es/docs/tutorials/vision-general-facturacion"
  - "/es/docs/tutorials/consultar-el-uso-de-master-data-en-el-admin-vtex"
  - "/es/docs/tutorials/transferir-credito-entre-empresas-del-mismo-grupo-economico"
---

La **cartera de crédito** es un crédito de facturación que se otorga automáticamente a tu empresa y se usa para descontar el cobro de [Master Data](/es/docs/tutorials/master-data-es).

En este artículo se explica cómo se calcula el crédito de la cartera de crédito, cómo se aplica al cobro de Master Data y qué pasa con el saldo que no se usa.

> ℹ️ Para saber más sobre tu cartera de crédito, accede a [Consultar cartera de crédito](/es/docs/tutorials/consultar-cartera-de-credito).

## Estructura de facturación

La estructura de facturación de VTEX sigue esta jerarquía: **cuenta → empresa → grupo económico**.

- **Cuenta:** una tienda o entorno VTEX. Cada cuenta pertenece a una sola empresa. El crédito no se mantiene en la cuenta, sino en la empresa a la que esta pertenece.
- **Empresa:** unidad que posee la cartera de créditos, el estado de cuenta de créditos y la factura consolidada. Agrupa una o más cuentas y tiene su propia política de vencimiento del crédito.
- **Grupo económico:** conjunto de empresas que pertenecen al mismo cliente.

## Cómo se calcula el crédito

Cuando una empresa opera con más de una cuenta en VTEX (por ejemplo, [cuentas franquicia](/es/docs/tutorials/que-es-una-cuenta-franquicia) o entornos adicionales), todas se agrupan en una misma empresa para fines de facturación. Esa empresa recibe una factura consolidada, y el crédito de la cartera de crédito se calcula y se aplica en ese nivel, y no por cuenta individual.

Por cada factura pagada por la empresa, considerando todas las cuentas a ella vinculadas, VTEX registra un crédito equivalente al 2% del valor pagado. El crédito se acumula a lo largo del mes (del primer al último día) y el total acumulado puede usarse en la factura del mes siguiente.

> ⚠️ Los pagos de Ads, Professional Services y consultoría en general no se incluyen en esta base de cálculo.

## Cómo se utiliza el crédito

El crédito de la cartera de crédito se aplica exclusivamente para descontar el cobro de Master Data en la factura del mes siguiente.

El [consumo de Master Data](/es/docs/tutorials/consultar-el-uso-de-master-data-en-el-admin-vtex) ocurre en cada cuenta, pero VTEX suma el consumo de todas las cuentas de una empresa para calcular el costo total. El crédito se descuenta de este total consolidado.

Si el valor del crédito es mayor que el cobro de Master Data del periodo, el saldo restante permanece disponible para su uso en meses futuros. El crédito no utilizado se acumula.

> ℹ️ El crédito acumulado en la cartera de crédito es válido hasta el fin del ciclo contractual vigente. No continúa acumulándose indefinidamente.

## Transferir crédito entre empresas del mismo grupo económico

Si tu grupo económico tiene más de una empresa puedes transferir parte del saldo de la cartera de créditos a otra empresa del grupo. Si el grupo tiene solo una empresa, no es posible realizar transferencias. Más información en [Transferir crédito entre empresas del mismo grupo económico](/es/docs/tutorials/transferir-credito-entre-empresas-del-mismo-grupo-economico).
