---
title: 'Precificação inteligente do Mercado Livre'
id: 3J8t9EFFaaxmOloOqzU5Hz
status: PUBLISHED
createdAt: 2025-09-29T19:04:19.374Z
updatedAt: 2026-12-09T18:39:00.000Z
publishedAt: 2025-10-17T20:20:24.067Z
firstPublishedAt: 2025-09-29T19:25:29.346Z
contentType: tutorial
productTeam: Channels
author: 2p7evLfTcDrhc5qtrzbLWD
slugEN: smart-pricing-mercado-libre
legacySlug: precificacao-inteligente-mercado-livre
locale: pt
subcategoryId: 4uqMnZjwBO04uWgCom8QiA
---

A **Precificação inteligente** na [integração do Mercado Livre](/pt/docs/tutorials/mercado-livre) disponibiliza duas funcionalidades, a **Sugestões de preços** e o **Ajuste automático de preços.** Veja a seguir o que é cada uma dessas funcionalidades e como utilizá-las.

Ambas as funcionalidades estão disponíveis apenas para clientes que utilizam a integração **Mercado Livre Premium.**

## Sugestões de preços

A funcionalidade **Sugestões de preços** envia alertas para o seller com sugestões de ajustes de valor em seus anúncios publicados. Essas sugestões são realizadas com base em uma análise de produtos semelhantes de outros sellers.

Para ativar as **Sugestões de preços**, siga os passos abaixo:

1. No Admin VTEX, acesse **Marketplace > Mercado Livre > Preferências > Precificação inteligente**, ou digite **Precificação inteligente** na barra de busca no topo da página.
2. Na seção **Sugestões de preço**, clique no botão <i class="ph ph-play-circle"></i>. Um pop-up de confirmação será exibido.
3. Clique no botão `Confirmar`.

Após ativar a funcionalidade, o seller deve acompanhar as sugestões geradas, no [módulo de preços](/pt/tracks/precos-101--6f8pwCns3PJHqMvQSugNfP) que pode ser acessado no Admin VTEX clicando em **Marketplace > Conexões > Central de sincronização**, na aba **Preço**.

Todas as sugestões de preços podem ser identificadas na aba **Preço** da Central de sincronização através do **ID** que segue a seguinte estrutura, `186-Automation`, conforme imagem abaixo:

![Precificação inteligente do Mercado Livre](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/marketplace/integracoes/mercado-livre/estoque-preco-e-frete/precificacao-inteligente-mercado-livre_1.png)

## Ajuste automático de preços

O **Ajuste automático de preços** permite que o seller configure regras para que os preços dos anúncios publicados sejam atualizados de forma dinâmica, sempre em relação ao menor valor encontrado em anúncios similares no Mercado Livre e em outros sites.

Para ativar o **Ajuste automático de preços**, siga os passos abaixo:

1. No Admin VTEX, acesse **Marketplace > Mercado Livre > Preferências > Precificação inteligente**, ou digite **Precificação inteligente** na barra de busca no topo da página.
2. Na seção **Ajuste automático de preços**, clique no botão `<i class="ph ph-plus"></i> Criar regra`. Um painel lateral será aberto na etapa **1. Configurações da regra**.
3. Em **Informações gerais**, defina o nome da regra.
4. Em **Comparar com preços**, escolha o escopo de comparação:
   - **Entre anúncios semelhantes no Mercado Livre e em outros sites** (opção selecionada por padrão).
   - **Entre anúncios semelhantes apenas no Mercado Livre**.
   
   > ⚠️ **Regra de precificação:** no momento, não é possível editar as regras de precificação do Mercado Livre. O campo **Ação automática** permanece fixo em **Ajustar ao menor preço**. Para controlar os limites de variação de cada item, utilize os valores de preço mínimo e preço máximo na planilha de SKUs na etapa seguinte.
5. Clique no botão `Próximo` para avançar para a etapa **2. Seleção em massa de SKUs**.
6. Em **Aplicar à categoria**, selecione a categoria à qual deseja associar a regra.
7. Clique no botão `<i class="ph ph-arrow-line-down"></i> Baixar SKUs para configuração` e preencha os campos de **preço mínimo** e **preço máximo** para cada SKU. Se não quiser aplicar a regra a todos os SKUs listados, remova-os da planilha antes de enviar ou marque-os como inativos.
8. Faça upload da planilha (arquivo `XLSX` ou `XLS`, até 50 MB).
9. Clique no botão `Confirmar`.
10. Clique no botão `Ativar regra` para criar e aplicar a nova regra.

### Gerenciar regras

As regras existentes podem ter os preços dos SKUs **alterados** via planilha, além de poderem ser **pausadas** e **excluídas**. A ação automática da regra (**Ajustar ao menor preço**) não pode ser editada.

#### Alterar preços dos SKUs na regra

Para atualizar os preços mínimo e máximo dos SKUs de uma regra existente, siga os passos abaixo:

1. Na regra desejada, clique no botão <i class="ph ph-pencil-simple"></i>.  
2. Clique no botão <i class="ph ph-arrow-line-down"></i> para baixar a planilha.  
3. Altere os preços desejados na planilha.  
4. Faça upload da planilha alterada.  
5. Clique em `Confirmar alterações`. 

#### Pausar regra

Para pausar uma regra, siga os passos abaixo:

1. Na regra desejada, clique no botão <i class="ph ph-pencil-simple"></i>.
2. Clique no botão<i class="ph ph-pause-circle"></i>.
3. Clique no botão `Desativar`. 

#### Excluir regra

Para excluir uma regra, siga os passos abaixo:

1. Na regra desejada, clique no botão <i class="ph ph-pencil-simple"></i>.    
2. Clique no botão <i class="ph ph-trash"></i>.    
3. Clique no botão `Excluir`. 

