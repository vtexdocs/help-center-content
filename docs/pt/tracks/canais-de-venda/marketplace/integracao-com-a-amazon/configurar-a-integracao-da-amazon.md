---
title: 'Configurar a integração da Amazon'
id: 5J9CWPIbYQdAegJJWGsxan
status: PUBLISHED
createdAt: 2019-02-28T23:11:28.346Z
updatedAt: 2026-12-04T18:30:00.000Z
publishedAt: 2023-09-22T20:17:01.064Z
firstPublishedAt: 2019-02-28T23:12:37.347Z
contentType: trackArticle
productTeam: Channels
slugEN: configuring-the-amazon-integration
locale: pt
trackId: 6sgd4Pagy3wNsWKBvmIFrP
trackSlugEN: integracao-com-a-amazon
order: 6
---

Uma vez terminadas as etapas de preparo da sua loja na VTEX e na Amazon, é necessário configurar de fato a integração entre ambas. A configuração da integração é feita no Admin da VTEX.

> ℹ️ A integração usa a API de vendedores da Amazon (SP-API). Por isso, os campos de configuração não pedem ID do vendedor nem token de autorização. A autorização da VTEX é feita por redirecionamento ao Seller Central, conforme descrito em [Configurações de conta na Amazon](/pt/docs/tracks/configuracoes-na-conta-amazon).

## Antes de começar

Conclua as etapas anteriores da trilha:

- [Criar a conta de seller e autorizar a VTEX na Amazon](/pt/docs/tracks/configuracoes-na-conta-amazon).
- [Definir a política comercial e a estratégia de envio na VTEX](/pt/docs/tracks/configuracoes-na-plataforma-vtex).
- Recomendado: [configurar a regra de Divergência de valores](/pt/docs/tracks/configurar-regra-de-divergencia-de-valores-amazon).

## Configurar o conector

1. No Admin VTEX, acesse **Marketplace > Conexões > Marketplaces e integrações**.
2. Na linha da Amazon, clique em `Conectar`. Se a integração já estiver conectada, o botão exibido é `Editar`.

![Lista de marketplaces e integrações com a Amazon](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tracks/canais-de-venda/marketplace/integracao-com-a-amazon/configurar-a-integracao-da-amazon_1.png)

3. Na página da Amazon, confira se o status **Você está autenticado** é exibido. Caso ele não apareça, conclua antes a [autorização da VTEX na Amazon](/pt/docs/tracks/configuracoes-na-conta-amazon#autorizacao-da-vtex-no-painel-da-amazon).

![Página de configuração da Amazon com o status Você está autenticado](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tracks/canais-de-venda/marketplace/integracao-com-a-amazon/configurar-a-integracao-da-amazon_2.png)

4. Na seção **Configurações**, clique em `Editar`.
5. Preencha os campos descritos na seção abaixo (os marcados com * são obrigatórios) e clique em `Salvar`.

![Formulário de configurações da Amazon, parte 1](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tracks/canais-de-venda/marketplace/integracao-com-a-amazon/configurar-a-integracao-da-amazon_3.png)

![Formulário de configurações da Amazon, parte 2](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tracks/canais-de-venda/marketplace/integracao-com-a-amazon/configurar-a-integracao-da-amazon_4.png)

Depois de salvar, a seção **Configurações** passa a exibir os valores definidos.

![Configurações da Amazon salvas](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tracks/canais-de-venda/marketplace/integracao-com-a-amazon/configurar-a-integracao-da-amazon_5.png)

## Campos de configuração

- **Integração*:** define se a integração está `Ativada` ou `Desativada`. Ao desativar a integração, todas as configurações são removidas, incluindo a autenticação e o afiliado.
- **ID do Afiliado*:** código identificador para criação de um [afiliado](/pt/docs/tutorials/o-que-e-afiliado) que ainda não esteja cadastrado no seu sistema. O código deve ser composto de três consoantes, sejam elas repetidas ou não. Vogais não são aceitas. Sugestão: MZN. A configuração do conector cria automaticamente o afiliado.
- **ID do Canal de vendas (Política comercial)*:** identificador da [política comercial](/pt/docs/tracks/configuracoes-na-plataforma-vtex#definicao-da-politica-comercial-na-amazon) que definirá o sortimento de catálogo e os valores dos itens enviados para a Amazon.
- **Email do afiliado*:** e-mail do representante comercial da Amazon para o afiliado que está sendo criado.
- **Estoque mínimo*:** valor mínimo de estoque de segurança. Se o saldo do SKU for igual ou menor que o valor configurado, a VTEX envia saldo 0 para a Amazon e o anúncio é bloqueado, evitando vendas sem estoque durante o tempo de atualização. O valor é aplicado a todos os produtos, portanto verifique se algum deles deixaria de ser anunciado por causa do estoque atual. Para mais detalhes, veja [Controle de estoque mínimo para integrações](/pt/docs/tutorials/controle-de-estoque-minimo-para-integracoes).
- **Nome para o tipo de frete:** nome do tipo de entrega cadastrado na plataforma da Amazon. Esse nome está em `Configurações de envio`, na aba **Modelos de envio**, abaixo da caixa *Modelo padrão da Amazon*.
- **CEP padrão:** CEP de sua escolha para ativar a funcionalidade de reserva de estoque e SLAs dos pedidos pendentes. Com ela, pedidos da Amazon com status `Pendente` reservam o estoque na VTEX para evitar falta de estoque quando o pedido for aprovado na Amazon. Se o pedido for cancelado na Amazon, a reserva na VTEX é desfeita.
- **Enviar variações (tamanho/cor):** atualmente não é possível enviar SKUs consolidados para a Amazon. Essa opção deve ser usada somente por lojas do setor Office, que devem selecionar `ON`.
- **Enviar preço para a Amazon:** com `ON`, a integração envia à Amazon os preços da VTEX. Com `OFF`, os preços não são enviados e podem ser gerenciados no sistema da Amazon. Se os preços forem enviados pela integração, eles sobrescrevem os preços definidos na Amazon.
- **Enviar Kit*:** com `OFF`, SKUs [cadastrados como kit](/pt/docs/tutorials/cadastrar-kit) não são enviados para a Amazon. Com `ON`, todos os itens da política comercial são enviados, inclusive os kits. Você pode alterar essa configuração a qualquer momento sem afetar SKUs já enviados. Por exemplo, mudar de `ON` para `OFF` não remove nem altera SKUs enviados anteriormente.

> ℹ️ Com a opção `OFF`, tentativas de envio de SKUs cadastrados como kit resultam no aviso “o conector está configurado para não enviar SKUs do tipo Kit”. Você pode ver essa mensagem no Admin VTEX, em **Marketplace > Conexões > Produtos**, ao clicar no SKU.

- **Notificar por e-mail se ocorrer um erro em um pedido:** e-mail do responsável técnico. Se houver erro na integração de um pedido, uma mensagem é enviada para esse endereço.
- **Quais informações de rastreamento devo enviar para a Amazon?:** define se a VTEX envia à Amazon o `Número de rastreamento` ou a `URL de rastreamento` dos pedidos.
- **Importar pedidos FBA Classic / FBA Onsite / DBA:** definem se os pedidos de cada modalidade (Fulfillment by Amazon Classic, Fulfillment by Amazon Onsite e Delivery By Amazon) são importados para a VTEX.
- **ID da Doca** e **Formato da etiqueta do DBA:** campos complementares das modalidades acima. O formato da etiqueta pode ser `PDF` ou `ZPL`.
- **Lead time padrão (Dias úteis)*:** prazo padrão, em dias úteis, usado pela integração.
- **Habilitar Smart Connect** e **ID do node de Smart Connect:** campos usados para habilitar e identificar o Smart Connect na integração.

> ℹ️ Se a configuração for bem-sucedida, o código do SKU integrado aparecerá no Admin VTEX com a letra “p” no final, por padrão da Amazon. Exemplo: SKU 13737p.
> Isso ocorre porque a letra “p” funciona como o identificador do envio de um produto. O SKU só é integrado se o produto também for. Este é um comportamento esperado no processo de integração com a Amazon.
