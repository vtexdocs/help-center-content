---
title: 'Configuración de la cuenta de Amazon'
id: 43L0dpbjLBz6tcim1BbTzf
status: PUBLISHED
createdAt: 2019-02-28T23:01:18.628Z
updatedAt: 2026-12-04T18:30:00.000Z
publishedAt: 2023-03-08T20:38:03.932Z
firstPublishedAt: 2019-02-28T23:02:20.905Z
contentType: trackArticle
productTeam: Channels
slugEN: amazon-account-settings
locale: es
trackId: 6sgd4Pagy3wNsWKBvmIFrP
trackSlugEN: integracion-de-amazon
order: 3
---


## Crear una cuenta de seller en Amazon

El primer paso para integrar su tienda VTEX con Amazon es [crear](https://services.amazon.com.mx/ref=asmx_nav_aslogo) y configurar una cuenta de seller en el entorno de Amazon.

Para cada región donde vaya a vender sus productos, es necesario crear una nueva cuenta con un dominio diferente. Por ejemplo, si ya vende en Brasil, pero quiere vender en Estados Unidos, necesita abrir una cuenta de seller en Amazon Estados Unidos. 

## Autorizar VTEX en el panel de Amazon

Tras crear tu cuenta de seller, deberás autorizar a VTEX en tu cuenta de Amazon Seller Central. La integración utiliza la API de vendedores de Amazon (SP-API), por lo que la autorización se realiza mediante una redirección: no necesitas copiar el ID del vendedor ni un token de autorización. Sigue las siguientes instrucciones:

1. En el Admin de VTEX, ve a **Marketplace > Conexiones > Marketplaces e integraciones**.
2. En la fila de **Amazon**, haz clic en `Conectar`. Si la integración ya está conectada, el botón que se muestra es `Editar`.

![Lista de marketplaces e integraciones con Amazon](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/es/tracks/canales-de-venta/marketplace/integracion-de-amazon/configuracion-de-la-cuenta-amazon_1.png)

3. En la página de Amazon, haz clic en **Autorización**. Serás redirigido a la pantalla de Amazon Seller Central.
4. En Seller Central, haz clic en la casilla que confirma que estás de acuerdo con los términos mostrados.
5. Haz clic en **Confirmar**.

Tras realizar la autorización, serás redirigido al Admin de VTEX. En la página de Amazon, el estado **Estás autenticado** indica que este paso de la integración está completo.

![Página de Amazon en el Admin con el estado Estás autenticado](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/es/tracks/canales-de-venta/marketplace/integracion-de-amazon/configuracion-de-la-cuenta-amazon_2.png)

> ℹ️ Si tiene alguna duda sobre este paso, consulte la [documentación de Seller Central Amazon.](https://sellercentral.amazon.com/learn/courses?ref_=su_course_accordion&moduleId=1f61fcd3[…]-ed90359ff166&modLanguage=Portuguese&videoPlayer=youtube)
