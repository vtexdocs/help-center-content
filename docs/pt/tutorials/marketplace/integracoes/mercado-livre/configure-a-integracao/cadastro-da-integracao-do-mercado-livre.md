---
title: 'Cadastro do conector Mercado Livre'
id: 4YvYdgICMosaEgISOYogsi
status: PUBLISHED
createdAt: 2018-08-13T12:33:55.818Z
updatedAt: 2026-12-10T12:00:00.000Z
publishedAt: 2023-07-06T20:21:00.334Z
firstPublishedAt: 2018-08-13T14:28:06.574Z
contentType: trackArticle
productTeam: Channels
slugEN: register-mercado-livre-integration
locale: pt
trackId: 2YfvI3Jxe0CGIKoWIGQEIq
trackSlugEN: configurar-integracao-do-mercado-livre
order: 7
---

> ℹ️ O **Agente de Ativação de Canais** está em open beta para integrar sua loja ao Mercado Livre e começar a vender mais rápido, com um passo a passo guiado e respostas para todas as suas dúvidas. Saiba mais no [anúncio](https://help.vtex.com/pt/announcements/2026-12-08-channel-activation-agent-for-mercado-libre-in-open-beta).

Este artigo explica como cadastrar ou editar o conector do Mercado Livre no Admin VTEX, em **Marketplace > Conexões**. Os conectores **Mercado Livre Classic** e **Mercado Livre Premium** possuem os mesmos campos de configuração, mas devem ser cadastrados e gerenciados separadamente.

> ℹ️ Cada conta VTEX deve estar vinculada a apenas uma conta no Mercado Livre, mesmo quando os dois conectores (Classic e Premium) são utilizados. Não é possível autenticar duas contas do Mercado Livre simultaneamente.

## Antes de começar

Antes de cadastrar o conector, certifique-se de já ter definido:

- Os [tipos de anúncio](/pt/docs/tutorials/tipos-de-anuncio-classico-e-premium) (Classic e/ou Premium) que serão usados. Cada tipo de anúncio exige uma política comercial própria.
- A [política comercial](/pt/docs/tutorials/configurar-politica-comercial-para-o-mercado-livre) que será usada na integração.
- A [regra de Divergência de valores](/pt/docs/tutorials/configurar-regra-de-divergencia-de-valores-mercado-livre), recomendada antes da integração para evitar pedidos retidos por diferença de preço.

## Ativar um conector

1. No Admin VTEX, acesse **Marketplace > Conexões > Marketplaces e integrações**, ou digite **Marketplaces e integrações** na barra de busca no topo da página.
2. Na lista de marketplaces, localize a linha **Mercado Livre Classic** ou **Mercado Livre Premium**.
3. Clique no botão `Conectar` para fazer a primeira configuração ou `Editar` quando o conector já estiver configurado.
4. [Preencha os campos do formulário](#preencher-campos-do-conector). Os campos marcados com `*` são obrigatórios.
5. Clique em `Salvar`.
6. [Autorize a integração](/pt/docs/tutorials/autorizar-integracao-do-mercado-livre-no-painel-da-vtex) usando o usuário titular da conta no Mercado Livre.

Após a autorização, o card **Configurar** no topo da página do conector exibirá o status `Você está autenticado`.

## Editar um conector

1. No Admin VTEX vá em **Marketplace > Conexões > Marketplaces e integrações**, ou digite **Marketplaces e integrações** na barra de busca.
2. Na lista de marketplaces, localize a linha **Mercado Livre Classic** ou **Mercado Livre Premium**.
3. Clique no botão `Editar`.
2. Na página do conector, no card **Configurações**, clique em `Editar`.
3. Ajuste os campos desejados.
4. Clique em `Salvar` para aplicar as alterações, ou em `Cancelar` para descartá-las.

## Preencher campos do cnoector

Veja a seguir como preencher cada campo do conector e o que acontece se não preencher:

| Campo | O que preencher | Se ficar vazio ou desligado |
| --- | --- | --- |
| **Integração*** | Selecione `Ativada` para que a integração comece a operar. | Não pode ficar vazio. Se você selecionar `Desativada`, toda a configuração, incluindo a autenticação e o afiliado, será excluída. |
| **ID do afiliado*** | Código identificador para criação de um [afiliado](/pt/docs/tutorials/o-que-e-afiliado) ainda não cadastrado na sua loja. Deve conter exatamente três consoantes (repetidas ou não; vogais não são aceitas). Sugestões: `MLC` (Classic) ou `MLP` (Premium). O afiliado é criado automaticamente ao salvar. | Campo obrigatório. Não é possível salvar a configuração. |
| **ID da política comercial*** | ID da [política comercial](/pt/docs/tutorials/como-funciona-uma-politica-comercial) utilizada na integração. Apenas os produtos vinculados a essa política comercial são enviados ao Mercado Livre. | Campo obrigatório. Não é possível salvar a configuração. |
| **Formato do título do anúncio*** | Regra de formação do título publicado no Mercado Livre, combinando **Nome do produto**, **Marca** e **Nome do SKU** (limite de 60 caracteres). Para personalizar o título de um produto específico, crie um [campo de produto](/pt/docs/tutorials/cadastrar-especificacoes-ou-campos-de-produto) chamado `meli_title`, do tipo `Texto Grande`, com a opção `Exibe Especificação` desativada. | Campo obrigatório. Não é possível salvar a configuração. |
| **Atualizar descrição do anúncio*** | Selecione `Sim` para atualizar automaticamente a descrição no Mercado Livre sempre que a descrição do produto for alterada na VTEX, ou `Não` para manter a descrição original. | Campo obrigatório (`Sim` ou `Não`). Com `Não`, alterações na descrição na VTEX não são replicadas para o anúncio no Mercado Livre. |
| **Ativar BuyBox*** | Selecione `Sim` para habilitar a BuyBox na integração ou `Não` para mantê-la desativada. Veja a seção [BuyBox](#buybox). | Campo obrigatório (`Sim` ou `Não`). Com `Não`, a integração não ativa a BuyBox para os anúncios. |
| **Estratégia de envio de estoque** | Selecione `Total dos estoques` ou `Estoque máximo`. Válida apenas quando a configuração de estoque e cotação para contas franquias estiver ativa. Veja a seção [Estratégias de estoque e frete](#estrategias-de-estoque-e-frete). | Campo opcional. A configuração é salva normalmente com o campo vazio, e nenhuma estratégia de priorização de estoque de contas franquias é definida. |
| **Estratégia de envio para cotação de frete** | Selecione `Mais barato` ou `Mais rápido`. Válida apenas quando a configuração de estoque e cotação para contas franquias estiver ativa. Veja a seção [Estratégias de estoque e frete](#estrategias-de-estoque-e-frete). | Campo opcional. A configuração é salva normalmente com o campo vazio, e nenhuma estratégia de priorização de frete de contas franquias é definida. |
| **ID da Loja Oficial no Mercado Livre** | Identificador numérico fornecido pelo Mercado Livre no contrato comercial quando a loja possui status de [Loja Oficial](https://www.mercadolivre.com.br/lojas-oficiais/catalogo). | Campo opcional. Deixe vazio se sua loja não for Loja Oficial. Se for Loja Oficial e o campo ficar vazio, a integração não funcionará corretamente com esse status. |
| **Estoque limite para pausa de anúncio*** | Quantidade mínima de estoque de segurança. Quando o estoque de um produto fica abaixo desse valor, o anúncio é pausado para evitar vendas sem estoque durante a atualização entre VTEX e Mercado Livre. | Campo obrigatório. Não é possível salvar a configuração. |
| **Formato do arquivo da etiqueta de remessas*** | Selecione `PDF` ou `JSON` (compatível com impressoras Zebra) para impressão das etiquetas de envio. | Campo obrigatório. Não é possível salvar a configuração. |
| **Atributos omitidos no template do produto** | Atributos cadastrados na VTEX que você não deseja enviar ao Mercado Livre. | Campo opcional. Se ficar vazio, nenhum atributo é omitido do template enviado ao marketplace. |
| **Armazém Mercado Full** | ID do estoque exclusivo utilizado para o modelo de envio [Mercado Envios Full](/pt/docs/tutorials/configurar-logistica-para-o-mercado-livre#mercado-envios-full). | Campo opcional. Se ficar vazio, a integração não vincula um estoque exclusivo ao Mercado Envios Full. |
| **Estoque multi-origem ativado** | Indica se a funcionalidade de [Alocação de estoque no Mercado Livre](/pt/docs/tutorials/alocacao-de-estoque-no-mercado-livre) está habilitada (`Sim` ou `Não`). | Com `Não`, a alocação de estoque multi-origem permanece desativada. |

## Outros cards da página do conector

Além do card **Configurações**, a página do conector exibe atalhos para outras etapas da integração:

- **Configurar:** indica se a conta está autenticada no Mercado Livre. Para autenticar, siga o passo a passo de [Autorizar integração do Mercado Livre no painel da VTEX](/pt/docs/tutorials/autorizar-integracao-do-mercado-livre-no-painel-da-vtex).
- **Mapeamento de categorias:** botão `Realizar mapeamento`, descrito em [Mapear categorias e atributos dos produtos para o Mercado Livre](/pt/docs/tutorials/mapear-categorias-e-atributos-dos-produtos-para-o-mercado-livre-mapper).
- **Migração para Família de Produtos:** botão `Enviar planilha`, para migrar anúncios existentes ao novo modelo de anúncios do Mercado Livre. Para o passo a passo, consulte o anúncio [Novo modelo de anúncios no Mercado Livre](/pt/announcements/2025-06-30-novo-modelo-de-anuncios-no-mercado-livre).
