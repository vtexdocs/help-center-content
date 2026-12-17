---
title: 'Creación de cuentas franquicia directamente en el Admin de VTEX'
status: PUBLISHED
createdAt: 2026-12-16T00:00:00.000Z
updatedAt: 2026-12-16T12:00:00.000Z
publishedAt: 2026-12-16T12:00:00.000Z
contentType: updates
productTeam: Channels
slugEN: 2026-12-16-create-franchise-accounts-from-admin
locale: es
announcementSynopsisES: 'Ahora es posible crear cuentas franquicia directamente en el Admin VTEX, sin necesidad de abrir un ticket con Soporte.'
tags:
  - Nueva funcionalidad
  - Admin
  - Marketplace
---

Ahora es posible crear cuentas franquicia directamente en el **Admin VTEX**, sin necesidad de abrir un ticket con Soporte. Una cuenta franquicia es una cuenta VTEX vinculada a la cuenta principal de tu marca, utilizada para registrar tiendas físicas, franquiciados o representantes de tu red.

## ¿Qué cambió?

La creación de cuentas franquicia ahora se realiza en la página **Gestión de sellers**. Accede a **Marketplace > Gestión**, haz clic en **Franquicia VTEX** y completa los datos de hasta cinco cuentas a la vez. Después del envío, la creación se realiza en hasta cinco minutos.

Hicimos este cambio para que el retailer pueda crear cuentas franquicia de forma autónoma, sin depender de Soporte.

## ¿Qué se necesita hacer?

Antes de crear las cuentas, revisa los requisitos de la cuenta principal:

- Tener un contrato elegible para la creación de Franquicias VTEX.
- Estar activa y sin facturas pendientes.
- Hacer la solicitud desde la cuenta principal, ya que una cuenta franquicia no puede crear otras cuentas franquicia.
- Tener los recursos "Create Franchise Account" y "Save Seller" al mismo tiempo para agregar sellers en el Admin.

Creamos un nuevo recurso llamado **Create Franchise Account**, un [recurso de License Manager](https://help.vtex.com/es/docs/tutorials/recursos-del-license-manager), que ya está habilitado de forma predeterminada para usuarios con el rol **Owner (Admin Super)**.

El recurso **Create Franchise Account** pertenece al producto **Billing** (categoría **Franchise Account**), y el recurso **Save Seller** pertenece al producto **Seller Register** (categoría **Seller Administration**).

Si deseas otorgar estos permisos a un usuario que no sea Super Admin, incluye los recursos **Create Franchise Account** y **Save Seller** en un [rol](https://help.vtex.com/es/docs/tutorials/roles) de ese usuario. Consulta cómo hacerlo en [Crear un rol](https://help.vtex.com/es/docs/tutorials/crear-rol#crear-rol-personalizado).

> ⚠️ Cada cuenta franquicia creada se agrega a tu contrato y puede generar cobros. Si no has acordado en el contrato el valor de una cuenta franquicia, abre un ticket con soporte y selecciona **Comercial**.

Para conocer la funcionalidad completa y cómo crear tus cuentas franquicia, lee el tutorial [Crear cuentas franquicia desde el Admin](https://help.vtex.com/es/docs/tutorials/crear-cuentas-franquicia-desde-el-admin).