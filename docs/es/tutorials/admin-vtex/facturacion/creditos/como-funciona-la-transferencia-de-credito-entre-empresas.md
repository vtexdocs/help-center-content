---
title: 'Cómo funciona la transferencia de crédito entre empresas'
createdAt: '2026-12-02T00:00:00.000Z'
updatedAt: '2026-12-02T00:00:00.000Z'
contentType: tutorial
productTeam: Billing
slugEN: how-credit-transfer-between-companies-works
locale: es
subcategoryId: credit-wallet
seeAlso:
  - "/es/docs/tutorials/transferir-credito-entre-empresas-del-mismo-grupo-economico"
  - "/es/docs/tutorials/cartera-de-creditos"
  - "/es/docs/tutorials/consultar-cartera-de-creditos"
---

La transferencia de crédito permite que una empresa envíe parte del saldo de su [cartera de créditos](/es/docs/tutorials/cartera-de-creditos) a otra empresa del mismo grupo económico. Así, el grupo aprovecha mejor el crédito disponible.

Cada empresa genera y usa su propio crédito de la cartera, que se descuenta del cobro de [Master Data](/es/docs/tutorials/master-data-es) de esa misma empresa. En muchos grupos económicos, algunas empresas generan crédito excedente y otras consumen más Master Data que el crédito disponible. La transferencia resuelve este desequilibrio.

Consulta en este artículo cuándo es posible la transferencia, qué reglas se aplican, cómo afecta la factura y cómo se muestra en el estado de cuenta. Para hacer una transferencia consulta [Transferir créditos entre empresas del mismo grupo económico](/es/docs/tutorials/transferir-creditos-entre-empresas-del-mismo-grupo-economico).

## Reglas de la transferencia

El crédito de la cartera pertenece a la empresa, y no a la cuenta. Por eso, la transferencia siempre ocurre entre empresas. Para entender cómo se relacionan cuenta, empresa y grupo económico consulta [Estructura de facturación](/es/docs/tutorials/cartera-de-creditos#estructura-de-facturacion).

Tú eliges el valor y no necesitas aprobación. Sin embargo, solo pueden transferirse créditos entre empresas del mismo grupo económico. Además, las transferencias no se pueden revertir. La siguiente tabla presenta las reglas que se aplican a toda transferencia de créditos:

| Tema                              | Cómo funciona                                                                                                                                                                                                                                                                                        |
| --------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Empresas permitidas               | Solo entre empresas del mismo grupo económico. No se puede transferir entre grupos diferentes.                                                                                                                                                                                                       |
| Grupo con una única empresa       | No existe empresa de destino, por lo que no puedes transferir créditos.                                                                                                                                                                                                                              |
| Origen y destino                  | La **empresa de origen** envía el crédito y pierde ese valor de su saldo. Es la empresa a la que pertenece la cuenta a la que estás accediendo en el Admin VTEX. La **empresa de destino** es la que recibe los créditos.                                                                            |
| Destino de la transferencia       | Siempre una empresa, nunca una cuenta. El nombre de una cuenta sirve solo para buscar la empresa a la que pertenece.                                                                                                                                                                                 |
| Quién inicia                      | Solo la empresa de origen. La empresa de destino no puede retirar crédito de otra empresa.                                                                                                                                                                                                           |
| Visibilidad del saldo             | La empresa de origen no ve el saldo de la empresa de destino, y viceversa.                                                                                                                                                                                                                           |
| Saldo                             | Tú decides cuánto transferir. Puede ser cualquier valor mayor que cero, hasta el saldo disponible de la empresa de origen.                                                                                                                                                                           |
| Aprobación                        | No hay flujo de aprobación. La transferencia se completa cuando la confirmas.                                                                                                                                                                                                                        |
| Reembolso                         | No hay reembolso. Para recuperar el saldo, la empresa de destino debe hacer una nueva transferencia.                                                                                                                                                                                                 |
| Retransferencias                  | Permitidas. Por ejemplo, la empresa A transfiere a la B, y la B transfiere a la C.                                                                                                                                                                                                                   |
| Vencimiento del crédito recibido  | Se rige por la política de vencimiento de la empresa de destino. Cada empresa configura su propia política, no cada crédito.                                                                                                                                                                         |
| Efecto sobre el crédito del grupo | La transferencia no crea un conjunto de crédito compartido del grupo económico. Tampoco cambia cómo se genera el crédito ni cómo VTEX lo aplica al cobro de Master Data. Para saber cómo el sistema calcula y usa el crédito consulta [Cartera de créditos](/es/docs/tutorials/cartera-de-creditos). |

> ⚠️ La transferencia no se puede deshacer.

## Plazo para aplicar el crédito a la factura

El crédito se muestra en la página **Créditos** conforme la empresa paga las facturas de VTEX a lo largo del mes. Puedes transferirlo en cuanto se muestra.

VTEX genera la factura el primer día del mes siguiente, y el crédito que la empresa tiene en ese momento se descuenta del cobro de Master Data. Por eso:

- Una transferencia solo se descuenta de la factura si el crédito llega a la empresa de destino antes de que VTEX genere la factura.
- Una transferencia posterior no modifica la factura que VTEX ya generó. Se aplica a partir de la factura siguiente.

> ℹ️ Cuando la empresa paga las facturas de VTEX en los últimos días del mes, es posible que no tengas tiempo suficiente para transferir el crédito antes de que VTEX genere la factura.

## Cómo se muestra la transferencia en el estado de cuenta

Cada transferencia genera dos movimientos en el **Estado de cuenta de créditos**, uno en cada empresa:

- **Empresa de origen:** muestra la transferencia enviada a la empresa de destino, con valor, fecha y quién la realizó.
- **Empresa de destino:** muestra la transferencia recibida de la empresa de origen con el valor, la fecha y quién la realizó. Cuando una integración realiza la transferencia, el estado de cuenta muestra la clave de aplicación (`appKey`) en lugar del email.

Cada empresa ve solo su propio movimiento. Para saber cómo ver el estado de cuenta accede a [Consultar cartera de créditos](/es/docs/tutorials/consultar-cartera-de-creditos).
