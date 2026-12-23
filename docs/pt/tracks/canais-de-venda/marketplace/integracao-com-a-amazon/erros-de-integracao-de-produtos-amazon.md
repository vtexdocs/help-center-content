---
title: 'Erros de integração de produtos Amazon'
id: 4HsdzgoYxgQNtCBCRttKDA
status: PUBLISHED
createdAt: 2023-06-29T19:08:38.476Z
updatedAt: 2026-12-14T16:37:00.000Z
publishedAt: 2023-09-26T15:02:03.011Z
firstPublishedAt: 2023-06-29T22:27:35.313Z
contentType: trackArticle
productTeam: Channels
slugEN: product-integration-errors-with-amazon
locale: pt
trackId: 6sgd4Pagy3wNsWKBvmIFrP
trackSlugEN: erros-de-integracao-de-produtos-amazon
order: 8
---

Há diversas razões pelas quais um produto entre a sua loja VTEX e a Amazon pode falhar ao ser publicado ou atualizado. No fluxo atual de [Publicação de produtos Amazon](/pt/docs/tutorials/publicacao-de-produtos-amazon), você pode consultar os erros em dois locais no Admin VTEX:

- **Status na Publicação de produtos:** acesse **Marketplace > Amazon > Publicação de produtos**. Nas abas **Prontos para vincular** e **Prontos para criar e enviar**, os SKUs com falha aparecem com o status **Devolvido com erro** (ou **Retornado com erro**). SKUs bloqueados pela Amazon aparecem com o status **Restrito**.
- **Produtos das Conexões (visão completa):** acesse **Marketplace > Conexões > Produtos** (veja mais em [Status de integrações](/pt/docs/tutorials/verificando-integracao-no-bridge)). Nessa página, filtre pela origem **Amazon** e pelo status:
  - **Erro:** o envio falhou. Clique no SKU para ver a mensagem completa do erro.
  - **Aviso:** o envio foi processado, mas a Amazon sinalizou um ponto de atenção que não impede a publicação. Os avisos mais comuns estão descritos abaixo.
  - **Sucesso:** o envio foi processado sem problemas.

Após corrigir a causa do problema, reprocesse o registro na mesma página, clicando em **Ações > Reprocessar** na linha do SKU. A opção **Ações** aparece somente nas linhas com status **Erro**.

Neste artigo, listamos os principais cenários de erro e de aviso:

- [Erros na publicação e vínculo de anúncios](#erros-na-publicacao-e-vinculo-de-anuncios)
- [Avisos de publicação](#avisos-de-publicacao)
- [Erros de divergência entre catálogos VTEX e Amazon](#erros-de-divergencia-entre-catalogos-vtex-e-amazon)
- [Erros de Token e permissão da Amazon](#erros-de-token-e-permissao-da-amazon)
- [Erros de configuração na integração da Amazon](#erros-de-configuracao-na-integracao-da-amazon)
- [Aviso de SKU inativo](#aviso-de-sku-inativo)

## Erros na publicação e vínculo de anúncios

### Atributos obrigatórios ausentes ou inválidos

- **`SKU XXXXX, Atributos Ausentes` ou erro de valor inválido de atributo**

  Esse erro ocorre quando um SKU enviado na aba **Prontos para criar e enviar** não possui todos os atributos obrigatórios preenchidos para a categoria Amazon selecionada, ou quando algum valor preenchido não é aceito pelo marketplace.

  **Como resolver:** acesse **Marketplace > Amazon > Publicação de produtos**, filtre pelo status **Devolvido com erro**, abra o SKU, revise a categoria aplicada e corrija os atributos obrigatórios destacados no formulário. Em seguida, clique em `Salvar e enviar`.

### EAN/GTIN inválido ou ausente

- **O SKU não corresponde a nenhum ASIN ou o identificador padrão (EAN/GTIN/UPC/ISBN) é inválido**

  A Amazon utiliza o EAN/GTIN cadastrado na VTEX para localizar anúncios existentes ou criar novos anúncios. Quando o código está ausente ou em formato inválido, o envio é rejeitado.

  **Como resolver:** verifique se o [campo EAN](/pt/docs/tutorials/adicionar-ou-editar-produto) do SKU está preenchido com um código válido no catálogo VTEX (ou se a loja possui isenção de EAN configurada na Amazon). Após ajustar o cadastro, reprocesse o registro em **Marketplace > Conexões > Produtos**, clicando em **Ações > Reprocessar** na linha do SKU com status **Erro**.

### Imagens insuficientes

- **Anúncio sem a quantidade mínima de imagens exigida pela Amazon**

  A Amazon exige ao menos quatro imagens para vincular ou criar um anúncio. Quando o SKU não atende a esse requisito, a publicação fica bloqueada na página **Detalhes da sugestão**.

  **Como resolver:** adicione as imagens faltantes no [catálogo VTEX](/pt/docs/tutorials/adicionar-ou-editar-produto) e retome o envio na **Publicação de produtos**.

### Restrições de publicação (status Restrito)

- **Restrição que exige autorização ou ASIN não elegível**

  A Amazon pode restringir a publicação de determinados ASINs por categoria, marca ou histórico de performance da conta.

  **Como resolver:** abra o SKU com status **Restrito** em **Prontos para vincular** para ver o motivo. Se a restrição exigir aprovação, clique em `Solicitar autorização` para liberar o produto no Amazon Seller Central. Caso o ASIN seja marcado como não elegível, não é possível publicá-lo diretamente pela VTEX.

## Avisos de publicação

Os avisos aparecem com o status **Aviso** (*Processado com aviso*) em **Marketplace > Conexões > Produtos**. Diferente dos erros, eles não impedem a publicação, mas indicam pontos que podem melhorar o anúncio.

- **`Tip: To improve your ad, insert at least 3 images.`**

  A Amazon recomenda ao menos três imagens para melhorar o anúncio. Esse aviso é uma recomendação e não bloqueia a publicação. Para o mínimo exigido para vincular ou criar um anúncio, consulte a seção [Imagens insuficientes](/pt/docs/tutorials/publicacao-de-produtos-amazon).

- **`SKU not actived`**

  O SKU está inativo na VTEX. Veja a seção [Aviso de SKU inativo](#aviso-de-sku-inativo) para saber como resolver.

## Erros de divergência entre catálogos VTEX e Amazon

- **SKU já existe no catálogo da Amazon, mas o valor de um atributo na VTEX diverge do valor cadastrado na Amazon**

  Esse erro ocorre durante o vínculo de um SKU com um anúncio já existente na Amazon quando há divergência entre as informações cadastradas na VTEX e na Amazon (por exemplo, marca, cor ou tamanho).

  **Como resolver:** ajuste o valor do atributo no [cadastro do SKU](/pt/docs/tracks/cadastrar-sku) na VTEX para que fique equivalente ao valor cadastrado na Amazon e reprocesse o registro em **Marketplace > Conexões > Produtos**, clicando em **Ações > Reprocessar** na linha do SKU com status **Erro**.

## Erros de Token e permissão da Amazon

- **O token preenchido na configuração da Amazon na VTEX está expirado ou sem permissão**

  Esse erro ocorre quando a autorização da conta na Amazon expirou ou perdeu permissão para integrar produtos.

  **Como resolver:** verifique as permissões da sua conta no [Amazon Seller Central](https://sellercentral.amazon.com.br/) e refaça a [configuração da integração da Amazon](/pt/docs/tracks/configurar-a-integracao-da-amazon) na VTEX.

## Erros de configuração na integração da Amazon

- **O valor do campo "Nome para o tipo de frete" na VTEX não é igual ao cadastrado no Seller Central da Amazon**

  Esse erro ocorre quando não há equivalência entre o valor configurado em **Nome para o tipo de frete** na etapa [Configurar a integração da Amazon](/pt/docs/tracks/configurar-a-integracao-da-amazon) na VTEX e o valor cadastrado no Amazon Seller Central.

  **Como resolver:** confirme o nome exato do tipo de frete no Seller Central da Amazon e atualize o campo na configuração da integração na VTEX.

- **O valor do campo "SELLER ID" na VTEX não é igual ao cadastrado no Seller Central da Amazon**

  Esse erro ocorre quando o **Seller ID** informado na [configuração da integração da Amazon](/pt/docs/tracks/configurar-a-integracao-da-amazon) não corresponde ao identificador da conta na Amazon.

  **Como resolver:** consulte seu Seller ID no [Amazon Seller Central](https://sellercentral.amazon.com.br/sw/AccountInfo/MerchantToken/step/MerchantToken?ref_=macs_aimertok_cont_acinfohm&) e atualize o campo na VTEX.

## Aviso de SKU inativo

- **O SKU que você tentou enviar se encontra inativo na VTEX**

  Somente [SKUs](/pt/docs/tracks/sku-definicao-de-conceito) ativos são integrados à Amazon. Em alguns casos, esse aviso é gerado por [coleções](/pt/docs/tutorials/como-deletar-colecao) vinculadas à política comercial da Amazon que contêm SKUs inativos.

  **Como resolver:** verifique o status do SKU no Admin VTEX em **Catálogo > Produtos e SKUs** e, se desejar integrá-lo, [ative o SKU](/pt/docs/tutorials/ativar-skus-em-massa).
