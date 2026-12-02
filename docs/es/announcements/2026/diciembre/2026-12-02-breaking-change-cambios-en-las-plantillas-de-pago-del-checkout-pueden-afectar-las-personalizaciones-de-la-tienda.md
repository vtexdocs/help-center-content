---
title: 'Breaking change: Cambios en las plantillas de pago del Checkout pueden afectar las personalizaciones de la tienda'
slug: '2026-12-02-breaking-change-cambios-en-las-plantillas-de-pago-del-checkout-pueden-afectar-las-personalizaciones-de-la-tienda'
hidden: true
createdAt: 2026-12-02T12:00:00.000Z
updatedAt: 2026-12-02T12:00:00.000Z
contentType: updates
productTeam: Checkout
slugEN: 2026-12-02-breaking-change-changes-to-checkout-payment-templates-may-affect-store-customizations
locale: es
announcementSynopsisES: 'A partir del [FECHA], las plantillas de medios de pago del Checkout se migrarán por etapas a un nuevo formato. Las personalizaciones de CSS y JavaScript aplicadas al contenido de estas plantillas deberán adaptarse.'
tags:
  - Breaking change
  - Checkout
---

A partir del [FECHA], las plantillas de medios de pago del Checkout se cargarán en un nuevo formato, más rápido y seguro. El cambio será gradual, por etapas, según grupos de medios de pago. Los medios de pago seguirán funcionando normalmente, pero las tiendas que personalizan el contenido de las plantillas de pago con CSS o JavaScript deberán actualizar estas personalizaciones.

## ¿Qué está cambiando?

Las plantillas de medios de pago, que muestran el contenido de opciones como Pix, boleto bancario y otras en la etapa de pago del Checkout, se cargarán dentro de un área aislada de la página (iframe). Con este cambio:

- Solo se cargarán los medios de pago que acepta tu tienda, lo que mejora el rendimiento del Checkout.
- Las actualizaciones de las plantillas se publicarán más rápido, sin necesidad de abrir tickets de soporte.

La lista de medios de pago que se muestra en el Checkout no cambia.

## ¿Cuándo ocurre el cambio?

La migración se realizará en cinco etapas. Pix será el primer medio de pago migrado, en la etapa 1, prevista para el [FECHA]. Durante un período de adaptación, las plantillas estarán disponibles en ambos formatos (el actual y el nuevo), para que las tiendas puedan ajustar sus personalizaciones sin interrupciones.

Para consultar qué medios de pago forman parte de cada etapa y sus fechas, consulta la release note [Checkout: Change in payment templates may impact CSS and JavaScript customizations](https://developers.vtex.com/updates/release-notes/2026-XX-XX-checkout-change-in-payment-templates-may-impact-css-and-javascript-customizations) (en inglés).

## ¿Cómo afecta esto a mi tienda?

Las personalizaciones aplicadas al contenido de las plantillas de pago dejarán de funcionar cuando se migre el medio de pago correspondiente. Esto incluye, por ejemplo:

- Cambiar colores, fuentes o fondos del contenido de un medio de pago.
- Ocultar el contenido de un medio de pago o parte de él.
- Agregar avisos o mensajes dentro del contenido de un medio de pago.

Las personalizaciones que solo modifican la lista de medios de pago, como el orden de las opciones o sus íconos, seguirán funcionando. Los pagos no se verán afectados y los pedidos se seguirán procesando normalmente.

Si tu tienda no personaliza las plantillas de pago, no es necesario realizar ninguna acción.

## ¿Qué se debe hacer?

Si tu tienda tiene CSS o JavaScript personalizado en el Checkout, solicita al equipo o agencia responsable del desarrollo de la tienda que:

1. Revise las personalizaciones existentes e identifique las que se aplican a las plantillas de pago.
2. Consulte en la [release note](https://developers.vtex.com/updates/release-notes/2026-XX-XX-checkout-change-in-payment-templates-may-impact-css-and-javascript-customizations) en qué etapa se migrará cada medio de pago personalizado.
3. Adapte las personalizaciones siguiendo la guía [Migrating CSS and JavaScript customizations to the new payment template model](https://developers.vtex.com/docs/guides/migrating-customizations-to-the-new-payment-template-model) (en inglés), antes de la fecha de migración de cada medio de pago.
4. Pruebe los cambios en una cuenta de prueba con el nuevo formato activado. Para activarlo, abre un ticket con el [Soporte VTEX](https://supporticket.vtex.com/support).

Si tienes alguna pregunta, ponte en contacto con el [Soporte VTEX](https://supporticket.vtex.com/support).
