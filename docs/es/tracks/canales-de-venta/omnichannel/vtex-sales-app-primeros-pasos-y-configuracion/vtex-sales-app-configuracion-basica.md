---
title: 'VTEX Sales App - Configuración básica'
createdAt: 2020-06-28T13:51:53.895Z
updatedAt: 2026-12-15T16:50:00.000Z
contentType: trackArticle
productTeam: Shopping
slugEN: vtex-sales-app-basic-settings
locale: es
trackSlugEN: vtex-sales-app-getting-started-and-setting-up
order: 5
---

Después de la [instalación](/es/docs/tracks/vtex-sales-app-primeros-pasos-y-configuracion/instalar-vtex-sales-app), realiza la configuración básica según se describe a continuación:

1. En el Admin VTEX, accede a **Apps > Hub de extensiones > Gestión de aplicaciones**, o escribe **Gestión de aplicaciones** en la barra de búsqueda en la parte superior de la página.
2. En la pestaña `Instaladas`, busca **VTEX Sales App** y haz clic en <i class="fa-solid fa-gear"></i> `Configuración`.
3. Haz clic en `Avanzado`.
4. [Registra la dirección de la tienda](#registrar-la-direccion-de-la-tienda).
5. [Registra el vendedor](#registrar-vendedor).
6. [Configura los medios de pago](#configurar-los-medios-de-pago).
7. [Vincula el catálogo de productos a una vitrina de tienda](#vincular-el-catalogo-de-productos-a-una-vitrina-de-tienda).
8. [Configura la logística](#configurar-logistica).

## Registrar la dirección de la tienda

En la pantalla **Registro tienda**, ingresa el nombre de la primera tienda física donde se utilizará **VTEX Sales App** y su dirección completa. Después de rellenar todos los campos, haz clic en `Continuar`.

Después puedes agregar otras tiendas si lo deseas.

## Registrar vendedor

En esta sección, debes definir un email y un nombre que se utilizarán como credenciales de inicio de sesión del vendedor. Si lo deseas, puedes incluir un código de identificación. Luego, haz clic en `Continuar`.

> ⚠️ El email registrado en esta página no puede ser un email que ya esté en uso en el Admin VTEX.

En esta etapa, debes registrar solo a uno de tus vendedores. Después de realizar la configuración básica, puedes [añadir otros vendedores](https://help.vtex.com/es/docs/tracks/gestionar-vendedores-en-vtex-sales-app#registrar-vendedor). Para que el vendedor obtenga acceso a **Sales App**, consulta la sección [Primer acceso del vendedor](https://help.vtex.com/es/docs/tracks/gestionar-vendedores-en-vtex-sales-app#primer-acceso-del-vendedor).

## Configurar los medios de pago

El siguiente paso es configurar los medios de pago que aceptarás en **VTEX Sales App**. Activa las opciones deseadas utilizando el botón <i class="fas fa-toggle-on"></i>.

Hay dos opciones:

* **Efectivo:** activa esta opción si deseas aceptar pagos en efectivo.
* **Social selling:** activa esta opción para que todos los medios de pago configurados en el checkout de tu tienda online sean válidos en **VTEX Sales App** al utilizar el [carrito compartido (Social Selling)](https://help.vtex.com/es/docs/tracks/compartir-el-carrito-utilizando-vtex-sales-app-social-selling).

Después de seleccionar las opciones deseadas, haz clic en `Continuar`.

### Configurar condiciones de pago

Después de realizar la configuración básica descrita en los pasos anteriores, debes configurar las condiciones de pago para **VTEX Sales App** en el módulo de **Pagos**. Para configurarlas, consulta la guía [Configuración de métodos de pago VTEX Sales App](https://help.vtex.com/es/docs/tracks/configuracion-de-metodos-de-pago-vtex-sales-app).

## Vincular el catálogo de productos a una vitrina de tienda

Para que el catálogo de la tienda física se refleje en **VTEX Sales App**, debes configurar el [binding](/es/docs/tutorials/que-es-binding) en el CMS (Layout - [CMS Portal (Legado)](/es/docs/tracks/cms-portal-legado)). Esta configuración vincula la [política comercial](/es/docs/tutorials/como-funciona-una-politica-comercial) al storefront correspondiente, garantizando que los productos se muestren correctamente en la vitrina.

Para configurar el binding y garantizar que el catálogo de la tienda se muestre en **VTEX Sales App**, sigue los pasos a continuación:

1. En el Admin VTEX, accede a **Storefront > Layout** o escribe **Layout** en la barra de búsqueda en la parte superior de la página.
2. Haz clic en CMS y selecciona **Sites and channels**.
3. Selecciona el website deseado en la lista.
4. En la sección **Links**, haz clic en la fila correspondiente al binding y luego haz clic en `Update`.
5. En la sección **Available sales channels**, marca la política comercial que deseas vincular al binding.
6. Haz clic en `Save Binding` para guardar.

> ⚠️ Asegúrate de que la política comercial esté configurada correctamente en tu Admin VTEX antes de vincularla al binding. Esta configuración es esencial para garantizar que el catálogo de la tienda se muestre correctamente en **VTEX Sales App**.

## Configurar logística

Para empezar a utilizar **VTEX Sales App** también debes realizar las configuraciones logísticas según las estrategias que desees implementar.

Si la tienda ofrece recogida en **VTEX Sales App**, activa la opción **Almacén VTEX Sales App** en cada almacén que funcionará como punto de recogida y selecciona los puntos de recogida vinculados a ese almacén.

1. En el Admin VTEX, ve a **Envío > Estrategia de envío > Almacenes**, o ingresa **Estrategia de envío** en la barra de búsqueda de la parte superior de la página.
2. Abre el almacén que deseas usar como punto de recogida.
3. Activa la opción **Almacén de Sales App** utilizando el botón <i class="fas fa-toggle-on"></i>.
4. Selecciona los puntos de recogida que van a utilizar este almacén.
5. Haz clic en `Guardar cambios`.

> ℹ️ Para que los puntos de recogida estén disponibles para selección es necesario registrarlos previamente. Más información en [Registro de puntos de recogida](/es/docs/tutorials/registro-de-puntos-de-recogida).

Para las demás configuraciones logísticas consulta [Tiendas físicas como puntos de recogida](/es/docs/tracks/configurar-tiendas-fisicas-como-puntos-de-recogida), [Omnichannel](/es/docs/tracks/comercio-unificado-101) y [Logística](/es/docs/tracks/logistica-101).
