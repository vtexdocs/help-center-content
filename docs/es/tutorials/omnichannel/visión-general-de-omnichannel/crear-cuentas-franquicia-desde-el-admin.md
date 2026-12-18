---
title: 'Crear cuentas franquicia desde el Admin'
status: PUBLISHED
createdAt: 2026-12-02T16:30:00.000Z
updatedAt: 2026-12-15T12:00:00.000Z
publishedAt: 2026-12-15T12:00:00.000Z
contentType: tutorial
productTeam: Channels
slugEN: create-franchise-accounts-from-admin
locale: es
subcategoryId: 3vhg10rO4MSmy06KeIYMIa
---

Una cuenta franquicia es una cuenta VTEX vinculada a la cuenta principal de tu marca, utilizada para registrar tiendas físicas, franquiciados o representantes de tu red. Hereda el catálogo de la cuenta principal y cuenta con logística y gestión de pedidos propias para entregar los productos vendidos en el ecommerce de la marca, y el retailer crea estas cuentas directamente en el Admin VTEX. En este artículo, verás los requisitos de la cuenta principal, cómo completar la solicitud y qué sucede después del envío.

## Antes de comenzar

- La cuenta principal debe tener un contrato elegible para la creación de Franquicias VTEX.
- La cuenta principal debe estar activa.
- La cuenta principal no puede tener facturas pendientes.
- Una cuenta franquicia no puede crear otras cuentas franquicia. Usa siempre la cuenta principal para hacer la solicitud.
- Tu usuario debe tener, al mismo tiempo, los recursos **Create Franchise Account** y **Save Seller**, [recursos de License Manager](/es/docs/tutorials/recursos-del-license-manager), para agregar sellers en el Admin. El recurso **Create Franchise Account** ya está habilitado de forma predeterminada en el rol [Owner (Admin Super)](/es/docs/tutorials/roles). El recurso **Create Franchise Account** pertenece al producto **Billing** (categoría **Franchise Account**), y el recurso **Save Seller** pertenece al producto **Seller Register** (categoría **Seller Administration**). Para otorgar estos permisos a un usuario que no sea Super Admin, incluye los recursos en un [rol](/es/docs/tutorials/roles) de ese usuario.

> ℹ️ Para incluir los recursos **Create Franchise Account** y **Save Seller** en un rol, sigue los pasos en [Crear un rol personalizado](/es/docs/tutorials/crear-rol#crear-rol-personalizado). Para crear o editar un rol, el administrador debe tener el rol **User Administrator - RESTRICTED** y también un rol con recursos del mismo producto.

> ⚠️ Cada cuenta franquicia creada se agrega a tu contrato y puede generar cobros.
> Si no has acordado en el contrato el valor de una cuenta franquicia, abre un ticket con soporte y selecciona **Comercial**.

## Cómo crear cuentas franquicia

Puedes crear hasta cinco cuentas franquicia a la vez. Sigue las instrucciones a continuación:

1. En el Admin VTEX, ve a **Marketplace > Gestión** o escribe **Gestión de sellers** en la barra de búsqueda.
2. En la página **Gestión de sellers**, haz clic en `+ Agregar`.
3. Haz clic en la tarjeta **Franquicia VTEX**.
4. Completa la información de cada cuenta. Consulta a continuación cómo completar los [campos del formulario](#campos-del-formulario).
5. Haz clic en `Continuar`.
6. En la ventana de confirmación, revisa las cuentas que se crearán y haz clic en `Crear cuentas`.

![Pasos para crear cuentas franquicia desde el Admin: abrir Agregar seller, elegir Franquicia VTEX, completar el formulario, confirmar la creación y revisar el aviso en la lista de sellers](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/omnichannel/visão-geral-de-omnichannel/criar-contas-franquia-pelo-admin_passo-a-passo.gif)

Para incluir otra cuenta en el mismo envío, haz clic en el botón `Agregar otra cuenta`; y para eliminar una cuenta del formulario, haz clic en el ícono de papelera <i class="far fa-trash-alt" aria-hidden="true"></i> junto a la cuenta que deseas eliminar.

![Formulario con 5 cuentas, con el botón Agregar otra cuenta deshabilitado](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/omnichannel/visão-geral-de-omnichannel/criar-contas-franquia-pelo-admin_7.png)

### Campos del formulario

Para crear una cuenta franquicia, debes completar todos los campos del formulario. Consulta a continuación cómo completarlos correctamente:

> ⚠️ Los campos se validan mientras los completas. Si algún valor es incorrecto, el mensaje de error aparece debajo del campo.

| Campo | Qué ingresar | Reglas |
| --- | --- | --- |
| **Nombre de la cuenta** | Define la URL del Admin de la cuenta franquicia, en el formato `{nombreDeLaCuenta}.myvtex.com/admin`. Este nombre no se puede modificar después de la creación. | Contener solo letras minúsculas y números.<br>Comenzar con una letra.<br>Tener entre 3 y 50 caracteres.<br>No ser el nombre de una cuenta que ya existe. |
| **Nombre del responsable** | Persona que recibirá el acceso a la cuenta. | Ingresa el nombre y apellido, sin números. |
| **Email del responsable** | Email que recibirá las instrucciones de acceso y será el usuario master de la cuenta franquicia. | Ingresa un email válido. |

Después de confirmar el envío, la creación se realiza en hasta cinco minutos. Cuando la solicitud es aceptada, los responsables reciben un email con el acceso a la cuenta franquicia en hasta cinco minutos, y eres redirigido a la lista de sellers, donde aparece el aviso **Creación de cuentas franquicia en curso**.

### Cuándo una cuenta no puede ser creada

Si la cuenta principal no cumple con algún requisito, la creación se rechaza y el formulario se mantiene, sin que se cree ninguna cuenta. En ese caso, aparece la ventana **No fue posible crear las cuentas**, con el motivo.

![Ventana No fue posible crear las cuentas, con el aviso de facturas pendientes](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/omnichannel/visão-geral-de-omnichannel/criar-contas-franquia-pelo-admin_9.png)

Si solo algunas cuentas se crean, la ventana **Parte de las cuentas fueron creadas** muestra cuáles salieron del formulario. Las cuentas que permanecen en el formulario no fueron creadas: corrige los datos indicados y envía nuevamente.

![Lista de sellers con el aviso Creación de cuentas franquicia en curso](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/omnichannel/visão-geral-de-omnichannel/criar-contas-franquia-pelo-admin_8.png)

## Saber más

- [¿Qué es una cuenta franquicia?](/es/docs/tutorials/que-es-una-cuenta-franquicia)
- [Seller white label](/es/docs/tutorials/seller-white-label)
- [Gestión de sellers](/es/docs/tutorials/gestion-de-sellers)
- [Agregar seller](/es/docs/tutorials/agregar-seller)
- [Cuentas y arquitectura](/es/docs/tracks/cuentas-y-arquitectura)
- [Roles](/es/docs/tutorials/roles)
- [Recursos de License Manager](/es/docs/tutorials/recursos-del-license-manager)