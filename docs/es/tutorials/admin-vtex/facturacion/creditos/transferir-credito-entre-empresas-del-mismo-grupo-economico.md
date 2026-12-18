---
title: 'Transferir créditos entre empresas del mismo grupo económico'
createdAt: '2026-12-02T00:00:00.000Z'
updatedAt: '2026-12-18T00:00:00.000Z'
contentType: tutorial
productTeam: Billing
slugEN: transferring-credit-between-companies-in-the-same-economic-group
locale: es
subcategoryId: credit-wallet
seeAlso:
  - "/es/docs/tutorials/como-funciona-la-transferencia-de-creditos-entre-empresas"
  - "/es/docs/tutorials/cartera-de-creditos"
  - "/es/docs/tutorials/consultar-cartera-de-creditos"
---

Puedes transferir parte del saldo de la [cartera de créditos](/es/docs/tutorials/cartera-de-creditos) de una empresa a otra del mismo grupo económico desde la página **Créditos** del Admin VTEX. Esto es útil cuando algunas empresas del grupo tienen crédito excedente y otras consumen más [Master Data](/es/docs/tutorials/master-data-es) que el crédito disponible. Para entender la diferencia entre cuenta, empresa y grupo económico consulta [Estructura de facturación](/es/docs/tutorials/cartera-de-creditos#estructura-de-facturacion).

Este artículo explica cómo transferir créditos entre empresas, incluso buscando la empresa de destino por el nombre de la cuenta. Para entender las reglas de la transferencia y el plazo para aplicar el crédito a la factura, consulta [Cómo funciona la transferencia de créditos entre empresas](/es/docs/tutorials/como-funciona-la-transferencia-de-creditos-entre-empresas).

## Antes de comenzar

Antes de iniciar la transferencia verifica que cumples los siguientes requisitos:

- **Acceso a la página Créditos:** debes tener el rol [Finance](/es/docs/tutorials/roles-de-usuario-predefinidos#finance), el rol [Finance - Full access](/es/docs/tutorials/roles-de-usuario-predefinidos#finance-full-access) o el recurso `View Credits` de [Billing](/es/docs/tutorials/roles-de-usuario-predefinidos#billing) vinculado a tu rol.
- **Permiso para transferir:** debes tener el recurso `Transfer Credits` de Billing vinculado a tu rol y activo en la empresa de origen. Este requisito se aplica a usuarios (email) y a claves de aplicación (`appKey`).

## Instrucciones

Para transferir créditos de la empresa de origen a otra empresa del grupo económico, sigue los pasos a continuación:

1. En el Admin VTEX haz clic en tu avatar, identificado por la inicial de tu email, en la esquina superior derecha de la pantalla.
2. Haz clic en **Facturación > Créditos**.
3. Haz clic en `Transferir crédito`.
4. En el modal que se abre, el campo **Desde** muestra la empresa de origen y el saldo disponible. No puedes modificar este campo.
5. Define la empresa de destino de una de las siguientes formas:
   - En el campo **Para**, haz clic en **Selecciona una empresa** y elige la empresa que recibirá el crédito. La lista muestra solo empresas del mismo grupo económico, con el nombre guardado en Billing, y no incluye la empresa de origen. Si dos empresas tienen el mismo nombre, el identificador (ID) se muestra junto al nombre.
   - Si no sabes el nombre de la empresa, pero conoces el nombre de una de sus cuentas, ingresa el nombre de la cuenta en el campo **O busca la empresa por el nombre de la cuenta**. La pantalla muestra a qué empresa pertenece la cuenta, y esa empresa pasa a ser el destino de la transferencia.

   > ℹ️ Si la cuenta pertenece a la empresa de origen, la pantalla muestra un mensaje que indica que es la misma empresa y no te deja continuar. Si ninguna cuenta del grupo económico coincide con la búsqueda, la pantalla muestra un mensaje que indica que no hay resultados.

6. En el campo **Valor**, ingresa el valor que deseas transferir. El valor debe ser mayor que cero y no superar el saldo disponible de la empresa de origen.
7. Haz clic en `Continuar`.
8. Revisa el resumen de la transferencia, que muestra el origen, el destino, el valor y el nuevo saldo de la empresa de origen.

   > ⚠️ No puedes deshacer la transferencia después de confirmarla. Antes de confirmar, verifica la empresa de destino y el valor.

9. Haz clic en `Sí, transferir {valor}` para confirmar la transferencia. Por ejemplo, si ingresaste **500 USD** en el campo **Valor**, el botón muestra `Sí, transferir 500 USD`.

La transferencia solo se envía después de que la confirmes. Al concluir la transferencia, el modal muestra el identificador de la transferencia, la empresa de destino y el valor transferido. Al cerrar el modal, el sistema actualiza el estado de cuenta y el saldo de la empresa de origen.

> ℹ️ El crédito transferido solo se descuenta de la factura si llega a la empresa de destino antes de que VTEX genere la factura, el primer día del mes siguiente. Más información en [Plazo para aplicar el crédito a la factura](/es/docs/tutorials/como-funciona-la-transferencia-de-creditos-entre-empresas#plazo-para-aplicar-el-credito-a-la-factura).

## Errores comunes

Si el sistema no completa la transferencia, la pantalla muestra un mensaje con el motivo. Estos son los casos posibles:

- **Saldo insuficiente:** el valor es mayor que el saldo disponible de la empresa de origen. Ingresa un valor menor.
- **Empresa de destino fuera del grupo económico o no existe:** selecciona otra empresa en la lista del campo **Destino**.
- **Valor no válido:** ingresa un valor mayor que cero.
- **Falta de permiso:** verifica que tu rol tenga el recurso `Transfer Credits` activo en la empresa de origen.
- **Transferencia duplicada:** el mensaje describe la transferencia ya realizada. Consulta el **Estado de cuenta de créditos** antes de intentarlo de nuevo.
