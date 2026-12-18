---
title: 'Cartera de créditos: transfiere créditos entre empresas del mismo grupo económico'
createdAt: 2026-12-02T00:00:00.000Z
updatedAt: 2026-12-18T00:00:00.000Z
contentType: updates
productTeam: Billing
slugEN: 2026-12-02-credit-wallet-transfer-credit-between-companies-in-the-same-economic-group
locale: es
announcementSynopsisES: 'Ahora puedes transferir parte del saldo de la cartera de créditos de una empresa a otra del mismo grupo económico desde la página Créditos del Admin VTEX.'
tags:
  - Nueva funcionalidad
  - Facturación
---

En el Admin VTEX ahora puedes transferir parte del saldo de tu [cartera de créditos](/es/docs/tutorials/cartera-de-creditos) (el crédito que VTEX otorga a tu empresa para descontar Master Data) a otra empresa del mismo grupo económico (empresas de una misma organización) accediendo a la página **Créditos**, en **Información de facturación**. Así optimizas el uso del crédito disponible entre las empresas del grupo.

## ¿Qué cambió?

Antes, solo la empresa que generaba el saldo de la cartera de créditos podía usarlo. Ahora en la página **Créditos** del Admin VTEX el nuevo botón `Transferir crédito` te permite mover parte del saldo actual de la empresa a otra empresa del mismo grupo económico. Eliges la empresa de destino, ingresas el valor (mayor que cero y hasta el saldo disponible) y confirmas la transferencia después de revisar el resumen.

Cada transferencia genera un movimiento en el **Estado de cuenta de crédito** de la empresa de origen y otro en el de la empresa de destino. El crédito recibido se rige por la política de vencimiento de la empresa de destino.

Deben considerarse las siguientes reglas:

- Solo pueden transferirse créditos entre empresas del mismo grupo económico.
- La transferencia es parcial, no tiene flujo de aprobación y no se puede deshacer.
- Solo la empresa de origen puede iniciar la transferencia.
- Para que la transferencia se descuente de la factura, el crédito debe llegar a la empresa de destino antes de que VTEX genere la factura el primer día del mes siguiente.
- Una transferencia realizada después de esta fecha aplica a partir de la siguiente factura.

## ¿Por qué realizamos este cambio?

Cada empresa genera y utiliza el crédito de su cartera de créditos en su propio nivel, y ese crédito se descuenta del cobro de Master Data de esa misma empresa. En grupos económicos con gestión financiera centralizada, algunas empresas presentan un alto consumo de Master Data y generan poco crédito, y otras generan crédito excedente. Con la transferencia puede utilizarse el crédito disponible en el grupo donde sea necesario.

## ¿Qué se necesita hacer?

Para transferir créditos necesitas tener el permiso `Transfer Credits` en la empresa de origen. Esta regla se aplica a usuarios y a claves de aplicación (`appKey`).

Para más información, consulta [Transferir créditos entre empresas del mismo grupo económico](/es/docs/tutorials/transferir-creditos-entre-empresas-del-mismo-grupo-economico).
