---
title: 'Configurar regra de Divergência de valores'
id: 1ivH7sJoS771wZFMkaFdpt
status: PUBLISHED
createdAt: 2022-01-05T16:18:22.558Z
updatedAt: 2026-12-09T12:00:00.000Z
publishedAt: 2024-03-27T20:43:18.424Z
firstPublishedAt: 2022-01-05T16:22:48.459Z
contentType: trackArticle
productTeam: Channels
slugEN: configuring-price-divergence-rule-mercado-libre
locale: pt
trackId: 2YfvI3Jxe0CGIKoWIGQEIq
trackSlugEN: configurar-integracao-do-mercado-livre
order: 6
---

> ℹ️ O **Agente de Ativação de Canais** está em open beta para integrar sua loja ao Mercado Livre e começar a vender mais rápido, com um passo a passo guiado e respostas para todas as suas dúvidas. Saiba mais no [anúncio](https://help.vtex.com/pt/announcements/2026-12-08-channel-activation-agent-for-mercado-libre-in-open-beta).

Na integração com marketplaces como o Mercado Livre, por vezes há uma variação entre o preço definido pelo seller e aquele oferecido pelo marketplace, resultando em pedidos fechados com valores diferentes do esperado. Isso pode ocasionar pedidos com erro de divergência de preço.

No Admin VTEX, em **Configurações da loja > Pedidos > Autorização de pedidos**, a [regra de Divergência de valores](/pt/docs/tutorials/regra-de-divergencia-de-valores) permite o controle de pedidos com divergência de preço. Somente usuários com [perfil de acesso](/pt/docs/tutorials/perfis-de-acesso) Admin Super (_Owner_) ou OMS Full podem configurar essa funcionalidade, conforme o passo a passo descrito em [Configuração da regra de Divergência de valores](/pt/docs/tutorials/configuracao-da-regra-de-divergencia-de-valores).

A regra de Divergência de valores é composta de uma ou mais regras de autorização, sendo que cada uma delas corresponde a um intervalo percentual do preço do pedido. As regras de autorização podem ser configuradas para negar automaticamente, aprovar automaticamente, ou exigir autorização manual do pedido. 

> ⚠️ Uma vez que você configure a regra de Divergência de valores, ela passa a valer para todos os marketplaces nos quais você atue como seller. Podem ser marketplaces VTEX, marketplaces externos, [conectores certificados (parceiros)](/pt/docs/tutorials/estrategias-de-marketplace-na-vtex#integrado-a-conector-certificado-parceiro) ou outros [conectores nativos](/pt/docs/tutorials/estrategias-de-marketplace-na-vtex#integrado-a-conector-nativo-vtex) além do Mercado Livre.

É recomendável que a configuração da regra de Divergência de valores seja feita antes de você seguir para a próxima etapa da configuração da integração com o Mercado Livre. Descumprir esta recomendação não impede que a integração seja concluída, mas pedidos com divergência de preço ficarão retidos até a criação da regra de Divergência de valores. Será possível acompanhá-los no Admin VTEX, em **Marketplace > Conexões > Central de sincronização**, na aba **Pedidos**.
