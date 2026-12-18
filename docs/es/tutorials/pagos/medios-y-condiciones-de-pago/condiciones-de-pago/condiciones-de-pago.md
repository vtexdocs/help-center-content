---
title: 'Configurar condiciones de pago'
createdAt: 2017-04-27T22:04:07.105Z
updatedAt: 2026-12-02T00:00:00.000Z
contentType: tutorial
productTeam: Financial
slugEN: how-to-configure-payment-conditions
locale: es
hidden: false
---

Las condiciones de pago son las opciones de pago que se muestran en el checkout de la tienda. Cada condición define cómo se ofrece un medio de pago: al contado, en cuotas con o sin interés, con cuotas automáticas o con [condiciones especiales de pago](/es/docs/tutorials/condiciones-especiales).

## Antes de comenzar

- Registra la [integración de pago](https://help.vtex.com/es/docs/tutorials/afiliaciones-de-gateway) con el proveedor que procesará la condición.
- Confirma con el gateway o adquirente si la red de la tarjeta o el medio de pago está disponible en su sistema. Realiza esta verificación antes de crear la condición, que se activa durante la configuración.

## Crear una condición de pago

Los pasos a continuación son los mismos para todas las condiciones de pago y usan la tarjeta de crédito como ejemplo. En el paso 3 también puedes elegir otros medios de pago, como tarjetas de débito, de marca compartida y de marca privada, pagarés, entre otros.

1. En el Admin VTEX, accede a **Configuración de la tienda > Pago > Configuración**, o ingresa **Configuración** en la barra de búsqueda en la parte superior de la página.
2. En la pestaña **Condiciones de pago**, haz clic en `+`.
3. Elige el medio de pago, que en este ejemplo es una red de tarjeta de crédito.
4. Completa el campo [Nombre de la condición](#nombre-de-la-condicion) con un nombre que identifique la condición.
5. Activa la condición en el campo **Status**.
6. En el campo **Procesar con proveedor**, elige el proveedor que configuraste.
7. (Opcional) Para utilizar un [sistema antifraude](https://help.vtex.com/es/docs/tutorials/como-configurar-antifraude), selecciona **Utilizar antifraude**.
8. Sigue las instrucciones para el tipo de condición que deseas crear: [al contado](#al-contado), [cuotas sin interés](#cuotas-sin-interes), [cuotas con interés](#cuotas-con-interes) o [cuotas automáticas](#cuotas-automaticas).

> ⚠️ Cualquier cambio en las condiciones de pago puede tardar hasta 10 minutos en mostrarse en el checkout de la tienda.

### Al contado

![pago-al-contado es](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/pagamentos/meios-e-condições-de-pagamento/condições-de-pagamento/condicoes-de-pagamento_1.png)

1. En **¿Pago al contado o en cuotas?**, selecciona **Al contado**.
2. Haz clic en **Guardar**.

### Cuotas sin interés

![cuotas-sin-interés es](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/pagamentos/meios-e-condições-de-pagamento/condições-de-pagamento/condicoes-de-pagamento_2.png)

1. En el campo **¿Pago al contado o en cuotas?**, selecciona **En cuotas**.
2. En el campo [Número total de cuotas](#numero-total-de-cuotas), ingresa las cuotas en intervalo (ej.: `1-10`) o únicas (ej.: `1,3,6`).
3. En el campo [Cuota mínima](#cuota-minima) ingresa el valor mínimo de cada cuota.
4. En [Facturación](#facturacion) selecciona cualquiera de las opciones. El campo es obligatorio, pero no altera el valor de las cuotas sin interés.
5. Haz clic en `Guardar`.

### Cuotas con interés

![cuotas-con-interés es](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/pagamentos/meios-e-condições-de-pagamento/condições-de-pagamento/condicoes-de-pagamento_3.png)

1. En **¿Pago al contado o en cuotas?**, selecciona **En cuotas**.
2. En el campo [Número total de cuotas](#numero-total-de-cuotas), ingresa las cuotas en intervalo (ej.: `1-10`) o únicas (ej.: `1,3,6`).
3. En el campo [Cuota mínima](#cuota-minima) ingresa el valor mínimo de cada cuota.
4. En [Facturación](#facturacion) selecciona si el cobro ocurre al inicio o al final del periodo.
5. Haz clic en `Establecer tasa de interés`.
6. En **Interés(%)**, configura la tasa de interés para cada cantidad de cuotas. El campo acepta valores con hasta 2 decimales, por ejemplo, `1.25` o `10.89`.
7. (Opcional) Para elegir entre interés compuesto y simple, haz clic en `Cambiar`, junto a **Se aplicó el interés compuesto**, y selecciona la opción en el campo **Tipo de interés**.
8. Haz clic en **Guardar**.

![Interés - es](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/pagamentos/meios-e-condições-de-pagamento/condições-de-pagamento/condicoes-de-pagamento_4.png)

### Cuotas automáticas

En las cuotas automáticas las reglas de pago en cuotas se configuran directamente en el proveedor de pago, fuera del entorno VTEX. Para usar esta opción selecciona **Sí** en el campo **Usa cuotas externas** en la [configuración del proveedor](https://help.vtex.com/es/docs/tutorials/afiliaciones-de-gateway). Después, completa los [pasos comunes](#crear-una-condicion-de-pago) y sigue las instrucciones a continuación:

1. En **¿Pago al contado o en cuotas?**, selecciona **Automático**.
2. Haz clic en **Guardar**.

## Campos de cuotas e interés

### Nombre de la condición

Identificador interno de la condición de pago en el Admin VTEX. Puedes crear varias condiciones para el mismo medio de pago (ej.: "Visa 10 cuotas sin interés" y "Visa 12 cuotas con interés"), siempre que se diferencien por red de tarjeta, cantidad de cuotas o [condiciones especiales](https://help.vtex.com/es/docs/tutorials/condiciones-especiales).

### Número total de cuotas

Define cuántas opciones de pago en cuotas estarán disponibles:

- **Intervalo:** `1-10` crea opciones de 1 a 10 cuotas.
- **Únicas:** `1,3,6` crea únicamente 1, 3 y 6 cuotas.

### Cuota mínima

El campo **Cuota mínima** define el valor mínimo de cada cuota. Las cuotas cuyo valor calculado quede por debajo de ese límite no se muestran en el checkout. Por ejemplo, con una cuota mínima de 50.00 USD y un pedido de 200.00 USD, se ofrecerá un máximo de 4 cuotas (50.00 USD por cuota), aunque se hayan configurado hasta 10 cuotas.

### Facturación

El campo **Facturación** define si el cobro se calcula al inicio o al final de cada periodo, lo que afecta el valor final de la cuota. Solo se considera en los pagos en cuotas con interés. Consulta las fórmulas en [¿Cómo se hace el cálculo del pago en plazos con interés compuesto?](https://help.vtex.com/es/docs/tutorials/como-se-hace-el-calculo-del-pago-en-plazos-con-intereses-compuesto).

### Interés por cuota

Al hacer clic en **Establecer tasa de interés** se muestra una lista con campos de interés para cada cantidad de cuotas. Puedes definir tasas diferentes por opción (por ejemplo: 1.99% en 6 cuotas y 2.49% en 12 cuotas). Para más detalles sobre las diferencias entre interés simple y compuesto, consulta [Cómo elegir el tipo de interés de una condición de pago](https://help.vtex.com/es/docs/tutorials/como-elegir-el-tipo-de-interes-de-una-condicion-de-pago).

### Visualización de cuotas en el checkout

El objetivo del pago en cuotas es reducir el valor que se paga cada mes. Cuando aumentar el número de cuotas no reduce el valor de cada cuota frente a una opción con menos cuotas, la plataforma no muestra esas opciones en el checkout porque no representan una ventaja para el cliente. Esto puede ocurrir, por ejemplo, cuando el redondeo resulta en el mismo valor de cuota para diferentes cantidades de cuotas.

> ℹ️ Si configuraste más cuotas de las que se muestran en el checkout, verifica la **Cuota mínima**, el valor del pedido y las tasas de interés configuradas para cada cantidad de cuotas.

## Remover condición de pago

Para dejar de ofrecer una condición de pago sin perder la configuración, desactívala en el campo **Status** y haz clic en `Guardar`. Para remover la condición sigue estas instrucciones:

1. En el Admin VTEX, accede a **Configuración de la tienda > Pago > Configuración**, o ingresa **Configuración** en la barra de búsqueda en la parte superior de la página.
2. En la pestaña **Condiciones de pago**, haz clic en la condición de pago que deseas remover.
3. Haz clic en el ícono de papelera 🗑.

![Eliminar condición de pago](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/pagamentos/meios-e-condições-de-pagamento/condições-de-pagamento/condicoes-de-pagamento_5.png)

## Más información

- [Configurar condiciones especiales de pago](https://help.vtex.com/es/docs/tutorials/condiciones-especiales)
- [Cómo elegir el tipo de interés de una condición de pago](https://help.vtex.com/es/docs/tutorials/como-elegir-el-tipo-de-interes-de-una-condicion-de-pago)
- [¿Cómo se hace el cálculo del pago en plazos con interés compuesto?](https://help.vtex.com/es/docs/tutorials/como-se-hace-el-calculo-del-pago-en-plazos-con-intereses-compuesto)
