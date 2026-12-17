---
title: 'Criação de contas franquia diretamente no Admin VTEX'
status: PUBLISHED
createdAt: 2026-12-02T00:00:00.000Z
updatedAt: 2026-12-15T12:00:00.000Z
publishedAt: 2026-12-15T12:00:00.000Z
contentType: updates
productTeam: Channels
slugEN: 2026-12-02-create-franchise-accounts-from-admin
locale: pt
announcementSynopsisPT: 'Agora é possível criar contas franquia diretamente no Admin VTEX, sem abrir um ticket com o Suporte.'
tags:
  - Nova funcionalidade
  - Admin
  - Marketplace
---

Agora é possível criar contas franquia diretamente no **Admin VTEX**, sem abrir um ticket com o Suporte. Uma conta franquia é uma conta VTEX vinculada à conta principal da sua marca, usada para cadastrar lojas físicas, franqueados ou representantes da sua rede.

## O que mudou?

A criação de contas franquia passa a ser feita na página **Gerenciamento de sellers**. Acesse **Marketplace > Gerenciamento**, clique em **Franquia VTEX** e preencha os dados de até cinco contas por vez. Depois do envio, a criação é feita em até cinco minutos.

Fizemos essa mudança para que o lojista possa criar contas franquia de forma autônoma, sem depender do Suporte.

## O que precisa ser feito?

Antes de criar as contas, confira os requisitos da conta principal:

- Ter um contrato elegível para criação de Franquias VTEX.
- Estar ativa e sem faturas em aberto.
- Fazer a solicitação a partir da conta principal, já que uma conta franquia não pode criar outras contas franquia.
- Ter os recursos “Create Franchise Account” e “Save Seller” ao mesmo tempo para adicionar sellers no Admin.

Criamos um novo recurso chamado **Create Franchise Account**, um [recurso do License Manager](https://help.vtex.com/pt/docs/tutorials/recursos-do-license-manager), que já vem habilitada por padrão para usuários com o perfil **Owner (Admin Super)**.

O recurso **Create Franchise Account** é do produto **Billing** (categoria **Franchise Account**), e o recurso **Save Seller** é do produto **Seller Register** (categoria **Seller Administration**).

Caso queira conceder essas permissões a um usuário que não seja Super Admin, inclua os recursos **Create Franchise Account** e **Save Seller** em um [perfil de acesso](https://help.vtex.com/pt/docs/tutorials/perfis-de-acesso) desse usuário. Veja como fazer em [Criar perfil de acesso](https://help.vtex.com/pt/docs/tutorials/criar-perfil-de-acesso#criar-perfil-de-acesso-personalizado).

> ⚠️ Cada conta franquia criada é adicionada ao seu contrato e pode gerar cobrança. Caso você não tenha acordado em contrato o valor de uma conta franquia, abra um ticket com o suporte e selecione **Comercial**.

Para conhecer a funcionalidade por completa e como criar suas contas franquia, leia o tutorial [Criar contas franquia pelo Admin](https://help.vtex.com/pt/docs/tutorials/criar-contas-franquia-pelo-admin).
