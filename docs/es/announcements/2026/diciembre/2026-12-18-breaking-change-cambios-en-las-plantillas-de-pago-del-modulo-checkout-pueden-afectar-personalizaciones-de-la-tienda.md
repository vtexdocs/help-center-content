---
title: 'Breaking change: cambios en las plantillas de pago del módulo Checkout pueden afectar personalizaciones de la tienda'
slug: '2026-12-18-breaking-change-cambios-en-las-plantillas-de-pago-del-modulo-checkout-pueden-afectar-personalizaciones-de-la-tienda'
hidden: true
createdAt: 2026-12-18T12:00:00.000Z
updatedAt: 2026-12-18T12:00:00.000Z
contentType: updates
productTeam: Checkout
slugEN: 2026-12-18-breaking-change-changes-to-checkout-payment-templates-may-affect-store-customizations
locale: es
announcementSynopsisES: 'El 15 de febrero de 2027 las plantillas de medios de pago del módulo Checkout comenzarán a cargarse en un nuevo formato. Las personalizaciones de CSS y JavaScript aplicadas al contenido de estas plantillas deberán adaptarse en o antes de esa fecha.'
tags:
  - Breaking change
  - Checkout
---

A partir del 15 de febrero de 2027 las plantillas de medios de pago en el módulo Checkout comenzarán a cargarse en un nuevo formato, más rápido y seguro. La modificación será gradual: cada grupo de medios de pago se migrará en un periodo diferente. Los medios de pago seguirán funcionando con normalidad, pero las tiendas que personalizan el contenido de las plantillas de pago con CSS o JavaScript deberán actualizar esas personalizaciones.

## ¿Qué va a cambiar?

Las plantillas de medios de pago que muestran el contenido de opciones como Pix (Brasil), boleto (Brasil) y otros en la etapa de pago en el checkout comenzarán a cargarse dentro de un área aislada de la página (iframe). Con este cambio:

- Solo se cargarán los medios de pago aceptados por tu tienda, lo que mejora el desempeño del checkout.
- Las actualizaciones de las plantillas se publicarán más rápido, sin necesidad de abrir tickets de soporte.

La lista de medios de pago que se muestra en el checkout no se modifica.

## ¿Cuándo ocurrirá el cambio?

El nuevo formato se activará el 15 de febrero de 2027. Las tiendas que personalizan el contenido de las plantillas de pago deben adaptar sus personalizaciones en o antes de esa fecha.

Para más información consulta la nota de release [Checkout: Change in payment templates may impact CSS and JavaScript customizations](https://developers.vtex.com/updates/release-notes/2026-12-18-checkout-change-in-payment-templates-may-impact-css-and-javascript-customizations) (en inglés).

## ¿Cómo afecta esto a mi tienda?

A partir del 15 de febrero de 2027 las personalizaciones aplicadas al contenido de las plantillas de pago dejarán de funcionar. Esto incluye, por ejemplo:

- Modificar colores o fondos del contenido de un medio de pago.
- Ocultar el contenido de un medio de pago o parte de él.
- Agregar avisos o mensajes dentro del contenido de un medio de pago.

Las personalizaciones que solo modifican la lista de medios de pago, como el orden de las opciones o los íconos, seguirán funcionando. Los pagos en sí no se verán afectados y los pedidos seguirán procesándose con normalidad.

Si tu tienda no personaliza plantillas de pago no es necesaria ninguna acción.

## ¿Qué se necesita hacer?

Si tu tienda tiene CSS o JavaScript personalizado en el módulo Checkout, pide al equipo o agencia responsable del desarrollo de la tienda que realice lo siguiente:

1. Revisar las personalizaciones existentes e identificar las aplicadas a las plantillas de pago.
2. Adaptar las personalizaciones en o antes del 15 de febrero de 2027, siguiendo la guía [Migrating CSS and JavaScript customizations to the new payment template model](https://developers.vtex.com/docs/guides/migrating-customizations-to-the-new-payment-template-model).
3. Probar las modificaciones en una cuenta de prueba con el nuevo formato activado. Para activarlo abre un ticket con [Soporte](https://supporticket.vtex.com/support).

En caso de dudas ponte en contacto con nuestro [Soporte](https://supporticket.vtex.com/support).