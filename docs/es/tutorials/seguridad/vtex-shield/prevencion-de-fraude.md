---
title: 'Prevención de Fraude'
createdAt: 2026-03-27T00:00:00.000Z
updatedAt: 2026-12-17T15:56:00.000Z
contentType: tutorial
productTeam: Others
slugEN: fraud-prevention
locale: es
---

La **Prevención de fraude** es una funcionalidad de seguridad que forma parte de [VTEX Shield](https://help.vtex.com/es/docs/tutorials/vtex-shield) y está disponible para todas las cuentas. Protege tu tienda contra ataques de pruebas de tarjetas (card testing).

>ℹ️ Para conocer las demás funcionalidades de [VTEX Shield](https://help.vtex.com/es/docs/tutorials/vtex-shield), ponte en contacto con nuestro [Soporte comercial](https://help.vtex.com/es/docs/tracks/soporte-comercial). Pueden aplicarse cargos adicionales. Si aún no eres cliente VTEX, pero te interesa esta solución, llena el [formulario de contacto](https://www.vtex.com/es-mx/empezar/).

Los ataques de pruebas de tarjetas ocurren cuando los estafadores prueban diferentes combinaciones de tarjetas robadas en un corto periodo de tiempo para identificar las que están activas. Este tipo de práctica puede generar un alto volumen de intentos de pago fallidos, costos adicionales con adquirentes y herramientas antifraude, además de impactar la operación de la tienda.

En cada intento de pago realizado en el checkout, la solución realiza un análisis de riesgo de fraude en el pago y asigna una puntuación de fraude (0 a 1), que indica la probabilidad de que la transacción forme parte de un ataque de prueba de tarjetas.

Con base en esta puntuación el sistema recomienda acciones preventivas y cuando el bloqueo automático está habilitado puede bloquear intentos considerados sospechosos.

El objetivo de la funcionalidad es permitir acciones en el flujo de compra siempre que el riesgo de la transacción sea alto, reduciendo el impacto de ataques y protegiendo la operación del retailer.

Para acceder a la página sigue los pasos a continuación:

1. En el Admin VTEX, accede a **Configuración de la tienda**.
2. En **Shield**, haz clic en **Prevención de Fraude**.

![prevencion-de-fraude-es](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/es/tutorials/seguridad/vtex-shield/prevencion-de-fraude.png)

## Información general

La página contiene los siguientes indicadores:

* **Intentos de transacciones:** total de intentos de transacción procesados en el periodo seleccionado.
* **Intentos de transacciones sospechosas:** transacciones identificadas como potencialmente fraudulentas por el algoritmo.

### Historial de detecciones

La tabla **Historial de detecciones** muestra los detalles de los intentos analizados:

| Columna | Descripción |
| ---- | ---- |
| ID del intento de transacción | Identificador único del intento de pago generado por la plataforma. |
| Hora de inicio | Fecha y hora en que se inició el intento de transacción. |
| Valor | Valor total de la transacción. |
| Pago | Red de la tarjeta utilizada. |
| Acción del algoritmo | Acción ejecutada automáticamente con base en la puntuación de fraude (autorizar o bloquear la transacción). La acción ejecutada puede diferir de la acción sugerida si el bloqueo automático está desactivado en el momento del intento. |
| Acción sugerida | Acción recomendada por el mecanismo de análisis de fraude para ese intento de transacción, de acuerdo con el riesgo identificado. De forma predeterminada, a partir de una puntuación de 0.9 se recomienda bloquear la transacción, pero esta configuración puede modificarse al contratar el producto o contactando al [Soporte](https://help.vtex.com/es/docs/tutorials/abrir-tickets-para-el-soporte-vtex). |
| Puntuación de fraude | Puntuación de 0 a 1 que indica la probabilidad de fraude. Cuanto más cerca de 1, mayor es la probabilidad. |

## Activación y desactivación automática de las acciones

Prevención de Fraude analiza todos los intentos de pago, pero no bloquea toda transacción sospechosa. Las transacciones con una puntuación alta pueden aprobarse, especialmente al inicio de un ataque o cuando se trata de intentos aislados.

Las acciones de bloqueo se activan automáticamente, lo más rápido posible, cuando se identifica un patrón de ataque. Cuando el comportamiento vuelve a la normalidad, se desactivan para no afectar a los compradores legítimos.

El marcador junto al título del dashboard en el Admin muestra el estado actual:

* **Acciones activas:** el bloqueo está encendido y se aplica a los intentos sospechosos.
* **Acciones inactivas:** los intentos siguen siendo analizados y reciben puntuación, pero no se bloquean.

## Permisos requeridos

Para acceder a la funcionalidad de prevención de fraude, el usuario debe tener un [rol](https://help.vtex.com/es/docs/tutorials/roles) con el siguiente [recurso de License Manager](https://help.vtex.com/es/docs/tutorials/recursos-del-license-manager):

* **Producto:** Fraud Prevention
* **Categoría:** Transaction Attempts
* **Recurso:** View transaction attempts

## Filtrar intentos de transacción por periodo

De manera predeterminada, la página muestra los datos de los **últimos 7 días**.

Para cambiar el periodo, haz clic en el periodo actual y luego en la opción deseada:

* Hoy
* Últimos 7 días
* Últimos 30 días
* Personalizada: selecciona la fecha de inicio y la fecha de fin, luego haz clic en Aplicar.

El historial se actualizará automáticamente con los intentos de transacción en el periodo seleccionado.

## Más información

* [VTEX Shield](https://help.vtex.com/es/docs/tutorials/vtex-shield)
