---
title: 'Uso de Desk Copilot para apoyar a los representantes en Live Desk'
createdAt: 2026-11-17T12:00:00.000Z
updatedAt: 2026-11-17T12:00:00.000Z
contentType: tutorial
productTeam: VTEX CX Platform
slugEN: using-desk-copilot-to-support-agents-in-live-desk
locale: es
---

**Desk Copilot** ofrece sugerencias de respuestas y acciones para apoyar a los representantes humanos durante las conversaciones con clientes en [Live Desk](https://help.vtex.com/es/docs/tutorials/informacion-general-de-live-desk). En este artículo aprenderás a configurar los agentes de **Desk Copilot** y a utilizar sus sugerencias durante el soporte.

## Permitir que agentes de IA transfieran conversaciones a soporte humano

1. Accede a **Configuración** > **Live Desk** > **General**.
2. Activa la opción **Permitir que agentes de IA transfieran conversaciones a soporte humano**.
3. En el campo Escenarios o criterios que exigen soporte humano describe cuándo debe ocurrir la transferencia. Por ejemplo: "Siempre que el agente de IA no encuentre un producto o no tenga conocimiento sobre un tema, transfiere la solicitud al soporte humano".
4. Haz clic en `Guardar`.

> ℹ️ Puedes cambiar los criterios de transferencia en cualquier momento haciendo clic en el ícono de edición <i class="fa-regular fa-pen-to-square" aria-hidden="true"></i>.

## Agregar agentes a Desk Copilot

Puedes asignar agentes al proyecto de **Desk Copilot** para que sus funcionalidades estén disponibles durante el soporte.

1. En el proyecto de Desk Copilot accede a **Mis agentes**.
2. Haz clic en `Asignar nuevos agentes`.
3. Selecciona los agentes que deseas poner a disposición de **Desk Copilot**.
4. Configura cada agente.

> ℹ️ Para saber más sobre los agentes accede al artículo [Mis agentes](https://help.vtex.com/es/docs/tutorials/asignar-y-probar-agentes).

## Usar Desk Copilot durante el soporte

1. En Live Desk, selecciona la conversación transferida y asígnate el chat soporte. El panel de **Desk Copilot** se mostrará junto al chat, con dos pestañas:
   - **Desk Copilot:** resumen de la conversación y sugerencias.
   - **Información:** información de contacto y del chat de soporte.
2. Lee el resumen de la conversación y las sugerencias. Pueden ser:
   - **Respuesta lista:** texto en el tono adecuado, con los botones **Copiar** y **Enviar**.
   - **Búsqueda de productos:** resultados con tarjetas de producto, precio e imagen.
   - **Carrito montado:** ítems reunidos para el cliente.
   - **Consulta de pedido:** información de un pedido del cliente.
   - **Link de pago:** un link para que el cliente finalice la compra.
3. Para solicitar algo específico escribe en el campo **Pregunta al asistente**.
4. Para utilizar una sugerencia de respuesta elige una de las opciones:
   - **Copiar:** inserta la sugerencia en el campo de mensaje, permitiéndote revisar o editar el texto antes de enviarlo.
   - **Enviar:** envía la respuesta sugerida directamente al cliente, sin cambios.

Desk Copilot actualiza el resumen y las sugerencias conforme el cliente envía nuevos mensajes durante el soporte.

> ℹ️ **Desk Copilot** no envía mensajes automáticamente. El representante decide qué sugerencias utilizar y cuándo enviar las respuestas.

## Diferencia entre Desk Copilot y Mejorar respuesta con IA

| Recurso                      | Qué hace                                                                                                                               | Cuándo usarlo                                                                                                          |
| ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| **Desk Copilot**             | Propone la siguiente acción con base en la conversación, incluyendo resumen, respuestas, productos, carritos, pedidos y links de pago. | Cuando el representante necesita sugerencias para responder al cliente o realizar acciones durante el chat de soporte. |
| **Mejorar respuesta con IA** | Revisa un texto que el representante ya escribió, corrigiendo la gramática, ajustando el tono o reescribiéndolo.                       | Cuando el representante ya escribió una respuesta y desea refinarla.                                                   |
