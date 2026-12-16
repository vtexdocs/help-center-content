---
title: 'Como retirar produtos do Magazine Luiza'
id: Ks8Lw3qRtZ2vB9nXe4mYpA
status: PUBLISHED
createdAt: 2026-12-16T15:12:00.000Z
updatedAt: 2026-12-16T15:12:00.000Z
contentType: trackArticle
productTeam: Channels
slugEN: removing-products-from-magazine-luiza
locale: pt
trackId: 5Yx5IrNa7Y48c6aSC8wu2Y
trackSlugEN: configurar-integracao-com-o-magazine-luiza
order: 8
---

Inativar um produto ou SKU no Admin VTEX **não** o retira do Magazine Luiza. A inativação acontece somente na VTEX, e o produto pode continuar anunciado e recebendo pedidos no marketplace. Pedidos de produtos inativos ou sem estoque geram erros de integração e podem resultar em cancelamentos e, no limite, em advertências ou suspensão da conta no marketplace.

> ⚠️ Antes de retirar um produto, verifique se ele tem pedidos em andamento no Magazine Luiza.

## Como retirar um produto do Magazine Luiza

1. No Admin VTEX, acesse **Marketplace > Conexões > Marketplaces e integrações** e clique em **Magazine Luiza**.
2. Confira a **Política Comercial** configurada na integração. Todos os produtos vinculados a essa política são enviados ao marketplace.
3. Retire o SKU da política comercial da integração. Para entender o vínculo entre SKU e política, consulte [Associação de SKU à política comercial](/pt/docs/tutorials/associacao-de-sku-a-politica-comercial).
4. Desative o produto também diretamente no portal do [Magazine Luiza Marketplace](https://marketplace-vendamais.magazineluiza.com.br/), já que a inativação feita na VTEX não é replicada no marketplace.
5. Em **Marketplace > Conexões > Central de sincronização**, na aba **Produtos**, confirme se o SKU foi atualizado.

## Falta temporária de estoque

Se o produto ficou sem estoque apenas por um período, não é necessário retirá-lo. Configure o **Estoque Mínimo** da integração. Quando o saldo do SKU ficar igual ou abaixo desse valor, a VTEX envia saldo 0 ao Magazine Luiza, e o produto deixa de ser vendido sem estoque. Veja [Controle de estoque mínimo para integrações](/pt/docs/tutorials/controle-de-estoque-minimo-para-integracoes).
