---
title: 'Criar contas franquia pelo Admin'
id: vfxwiyXDA31a1M7m-q5aPA
status: PUBLISHED
createdAt: 2026-12-02T16:30:00.000Z
updatedAt: 2026-12-15T12:00:00.000Z
publishedAt: 2026-12-15T12:00:00.000Z
contentType: tutorial
productTeam: Channels
slugEN: create-franchise-accounts-from-admin
locale: pt
subcategoryId: 3vhg10rO4MSmy06KeIYMIa
---

Uma conta franquia é uma conta VTEX vinculada à conta principal da sua marca, usada para cadastrar lojas físicas, franqueados ou representantes da sua rede. Ela herda o catálogo da conta principal e tem logística e gerenciamento de pedidos próprios, para entregar os produtos vendidos no ecommerce da marca e o lojista cria essas contas diretamente no Admin VTEX. Neste artigo, você verá os requisitos da conta principal, como preencher a solicitação e o que acontece depois do envio.

## Antes de começar

- A conta principal precisa ter um contrato elegível para criação de Franquias VTEX.
- A conta principal precisa estar ativa.
- A conta principal não pode ter faturas em aberto.
- Uma conta franquia não pode criar outras contas franquia. Use sempre a conta principal para fazer a solicitação.
- O seu usuário precisa ter, ao mesmo tempo, os recursos **Create Franchise Account** e **Save Seller**, [recursos do License Manager](/pt/docs/tutorials/recursos-do-license-manager), para adicionar sellers no Admin. O recurso **Create Franchise Account** já vem habilitado por padrão no perfil [Owner (Admin Super)](/pt/docs/tutorials/perfis-de-acesso). O recurso **Create Franchise Account** é do produto **Billing** (categoria **Franchise Account**), e o recurso **Save Seller** é do produto **Seller Register** (categoria **Seller Administration**). Para conceder essas permissões a um usuário que não seja Super Admin, inclua os recursos em um [perfil de acesso](/pt/docs/tutorials/perfis-de-acesso) desse usuário.

> ℹ️ Para incluir os recursos **Create Franchise Account** e **Save Seller** em um perfil de acesso, siga o passo a passo em [Criar perfil de acesso personalizado](/pt/docs/tutorials/criar-perfil-de-acesso#criar-perfil-de-acesso-personalizado). Para criar ou editar um perfil, o administrador precisa ter o perfil **User Administrator - RESTRICTED** e também um perfil com recursos do mesmo produto.

> ⚠️ Cada conta franquia criada é adicionada ao seu contrato e pode gerar cobrança.
> Caso você não tenha acordado em contrato o valor de uma conta franquia, abra um ticket com o suporte e selecione **Comercial**.

## Como criar contas franquia

É possível criar até cinco contas franquia por vez. Veja a seguir o passo a passo:

1. No Admin VTEX, acesse **Marketplace > Gerenciamento** ou digite  **Gerenciamento de seller** na barra de busca.
2. Na página **Gerenciamento de sellers**, clique em ``+ Adicionar``.
3. Clique no card **Franquia VTEX**.
4. Preencha as informações de cada conta. Veja abaixo como preencher os [campos do formulário](#campos-do-formulario) abaixo.
5. Clique em ``Continuar``.
6. Na janela de confirmação, revise as contas que serão criadas e clique em ``Criar contas``.

![Passo a passo para criar contas franquia pelo Admin: abrir Adicionar seller, escolher Franquia VTEX, preencher o formulário, confirmar a criação e acompanhar o aviso na lista de sellers](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/omnichannel/visão-geral-de-omnichannel/criar-contas-franquia-pelo-admin_passo-a-passo.gif)

Para incluir outra conta no mesmo envio, clique no botão ``Adicionar outra conta``; e para remover uma conta do formulário, clique no ícone de lixeira <i class="far fa-trash-alt" aria-hidden="true"></i> ao lado da conta a ser removida.

![Formulário com 5 contas, com o botão Adicionar outra conta desabilitado](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/omnichannel/visão-geral-de-omnichannel/criar-contas-franquia-pelo-admin_7.png)

### Campos do formulário

Para criar uma conta franquia é necessário preencher todos os campos do formulário. Veja abaixo como preenchê-lo corretamente:

>⚠️ Os campos são validados enquanto você preenche. Se algum valor estiver incorreto, a mensagem de erro aparece abaixo do campo.

| Campo | O que informar | Regras |
| --- | --- | --- |
| **Nome da conta** | Define a URL do Admin da conta franquia, no formato `{nomeDaConta}.myvtex.com/admin`. Esse nome não pode ser alterado depois da criação. | Conter apenas letras minúsculas e números.<br>Começar com uma letra.<br>Ter entre 3 e 50 caracteres.<br>Não ser o nome de uma conta que já existe. |
| **Nome do responsável** | Pessoa que receberá o acesso à conta. | Informar nome e sobrenome, sem números. |
| **Email do responsável** | Email que receberá as instruções de acesso e será o usuário master da conta franquia. | Informar um email válido. |

Depois de confirmar o envio, a criação é feita em até cinco minutos. Quando a solicitação é aceita, os responsáveis recebem um email com o acesso à conta franquia em até cinco minutos, e você é redirecionado para a lista de sellers, onde aparece o aviso **Criação de contas franquias em andamento**.

### Quando uma conta não pode ser criada

Se a conta principal não atender a algum requisito, a criação é recusada e o formulário é mantido, sem nenhuma conta criada. Nesse caso, aparece a janela **Não foi possível criar as contas**, com o motivo.

![Janela Não foi possível criar as contas, com o aviso de faturas em aberto](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/omnichannel/visão-geral-de-omnichannel/criar-contas-franquia-pelo-admin_9.png)

Se apenas algumas contas forem criadas, a janela **Parte das contas foi criada** mostra quais saíram do formulário. As contas que continuam no formulário não foram criadas: corrija os dados indicados e envie novamente.

![Lista de sellers com o aviso Criação de contas franquias em andamento](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/omnichannel/visão-geral-de-omnichannel/criar-contas-franquia-pelo-admin_8.png)

## Saiba mais

- [O que é conta franquia?](/pt/docs/tutorials/o-que-e-conta-franquia)
- [Seller white label](/pt/docs/tutorials/seller-white-label)
- [Gerenciamento de sellers](/pt/docs/tutorials/gerenciamento-de-sellers)
- [Adicionar seller](/pt/docs/tutorials/adicionar-seller)
- [Contas e arquitetura](/pt/docs/tracks/contas-e-arquitetura)
- [Perfis de acesso](/pt/docs/tutorials/perfis-de-acesso)
- [Recursos do License Manager](/pt/docs/tutorials/recursos-do-license-manager)
