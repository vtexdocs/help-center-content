---
title: 'Por que os produtos não foram enviados para o marketplace?'
excerpt: "O envio de produtos depende das Integrações e da catalogação no marketplace. Confira o status na Central de sincronização e a configuração antes de tentar de novo."
id: frequentlyAskedQuestions_727
status: PUBLISHED
createdAt: 2017-04-27T22:27:52.318Z
updatedAt: 2026-12-09T12:00:00.000Z
publishedAt: 2019-12-31T14:24:53.255Z
firstPublishedAt: 2017-04-27T23:02:34.481Z
contentType: frequentlyAskedQuestion
productTeam: Marketplace
author: authors_3
slugEN: why-were-products-not-sent-to-the-marketplace
locale: pt
legacySlug: por-que-os-produtos-nao-foram-enviados-para-o-marketplace
---

O envio de produtos para o marketplace passa por dois grandes processos: o processo de integração em si, que pode ser acompanhado na Central de sincronização e o processo de catalogação, que é realizado pelo marketplace. Veja mais detalhes sobre cada um desses processos abaixo.

> ℹ️ Para descartar as causas mais comuns do lado da VTEX, peça ao [VTEX Copilot](/pt/docs/tutorials/vtex-copilot-no-admin-vtex), no Admin VTEX: com o ID do SKU, ele verifica se o produto está ativo e na política comercial do marketplace e se tem preço e estoque.

## Verifique a Central de sincronização

A **Central de sincronização** é o primeiro local que deve ser considerado para entender o cenário. [Acesse a aba **Produtos** e verifique o status de integração de cada produto](/pt/docs/tutorials/verificando-integracao-no-bridge).

Caso não tenha nenhum registro, pode significar que as configurações não foram realizadas corretamente, portanto [revalide as configurações de marketplace](/pt/docs/tutorials/estrategias-de-marketplace-na-vtex).

Nos registros da Integração, os cenários mais comuns são:
- Produto inativo.
- SKU sem estoque para a política comercial do marketplace.
- SKU sem preço válido.
- SKU sem logística que atenda a política comercial do marketplace.
- Produto não está com a "Flag Loja" ativa para a política comercial do marketplace.
- SKU não faz parte da coleção enviada ao marketplace.

Para corrigir, basta ajustar o item incorreto e aguardar a indexação do produto, sempre acompanhando o processo pela Central de sincronização.

## Entenda o processo de catalogação

A catalogação é o ajuste de todos os produtos integrados com as categorias e marcas do marketplace. Esse processo é feito exclusivamente pelo marketplace e a VTEX não possui meios de interferir sobre ele.

Normalmente, este processo é manual e varia de marketplace para marketplace. Para saber se seu produto está passando por este processo, entre em contato com seu marketplace.

## Como resolver

Para todos os cenários, a solução recomendada é a de [reprocessar o produto no menu Integrações](/pt/docs/tutorials/verificando-integracao-no-bridge).
