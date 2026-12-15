---
title: 'Checklist antes de configurar a integração com o Mercado Livre'
id: sNzAkkPgBJbGepVDusxclt
status: PUBLISHED
createdAt: 2026-12-15T21:30:00.000Z
updatedAt: 2026-12-15T21:30:00.000Z
publishedAt: 2026-12-15T21:30:00.000Z
contentType: tutorial
productTeam: Channels
slugEN: checklist-before-setting-up-mercado-libre-integration
locale: pt
subcategoryId: 4uqMnZjwBO04uWgCom8QiA
---

Este tutorial é um checklist com as informações que são necessárias para integrar sua loja VTEX ao Mercado Livre. Ao concluir todos os itens da lista a seguir você pode iniciar a configuração com os passos da [trilha de integração](/pt/docs/tracks/configurar-integracao-do-mercado-livre).

## 1. Conta e permissões no Mercado Livre

É necessário ter uma conta de vendedor no Mercado Livre, criada pela [Central de Vendedores](https://vendedores.mercadolivre.com.br/), e acesso ao usuário titular dela, já que somente o titular pode autorizar a integração no Admin VTEX. Se você ainda não tem a conta criada, siga o [passo a passo do Mercado Livre](https://vendedores.mercadolivre.com.br/como-criar-uma-conta-no-mercado-livre/). Para entender o papel do titular, consulte [o que é o usuário titular](/pt/docs/tutorials/o-que-e-o-usuario-titular).

A conta do Mercado Livre precisa ser usada somente por esta loja VTEX e não pode estar configurada como loja guarda-chuva. Cada conta VTEX fica vinculada a apenas uma conta no Mercado Livre, mesmo que você use os conectores Clássico e Premium. Já a configuração de loja guarda-chuva, com várias lojas oficiais no mesmo usuário, impede a importação dos pedidos. Por isso, confira a [arquitetura da conta](/pt/docs/tutorials/erro-de-configuracao-de-lojas-guarda-chuva) antes de seguir.

Se a sua loja tem o status de Loja Oficial, você precisa ter em mãos o ID que o Mercado Livre forneceu no seu contrato comercial. Esse identificador numérico será informado no cadastro do conector. Se a sua loja não tem esse status, não há nenhuma ação a fazer.

## 2. Tipo de anúncio e política comercial

Defina primeiro quais tipos de anúncio você vai usar: Clássico, Premium ou os dois. Cada tipo é configurado separadamente. Se ainda tiver dúvidas sobre as diferenças, consulte [Tipos de anúncio: Clássico e Premium](/pt/docs/tutorials/tipos-de-anuncio-classico-e-premium).

Em seguida, defina a política comercial que vai atender o Mercado Livre. Cada tipo de anúncio precisa da sua própria política. Você pode usar uma política existente ou criar uma nova, mas precisa ter o ID dela em mãos. Uma política só precisa ser exclusiva para o Mercado Livre se for diferente da usada nos outros canais em pelo menos um destes pontos: seleção de produtos, quantidade de estoque, preços, promoções, condições de pagamento ou estratégia de envio. Se for igual, é possível reaproveitar a política que já existe. Para configurar, veja [Configurar política comercial para o Mercado Livre](/pt/docs/tutorials/configurar-politica-comercial-para-o-mercado-livre). Vale saber que cada política comercial adicional tem cobrança mensal, conforme o artigo [contratação de política comercial adicional](/pt/docs/tutorials/contratacao-de-politica-comercial-adicional).

## 3. Catálogo mínimo

Os produtos que você quer vender no Mercado Livre precisam estar cadastrados na VTEX, com produto, SKU, preço e estoque. Cada produto deve estar em uma [categoria](/pt/docs/tracks/categorias-definicao-de-conceito) do catálogo e ter SKUs cadastrados. A conexão dessa categoria com o Mercado Livre acontece em outra etapa da trilha, então não precisa se preocupar com isso agora.

Cada SKU precisa ter um [preço fixo](/pt/docs/tracks/preco-fixo-definicao-de-conceito) definido na política comercial do Mercado Livre, porque é esse preço que a integração envia. Também é preciso ter estoque cadastrado no [estoque](/pt/docs/tutorials/gerenciar-estoque) ligado à doca da estratégia de envio que será usada no Mercado Livre.

## 4. Decisões logísticas

A modalidade de envio no Mercado Livre, ME1 ou ME2, precisa estar decidida. Essa escolha é feita junto ao Mercado Livre, que define a modalidade de acordo com o acordo comercial, a localização e a experiência do vendedor. Os tipos de ME2 são Drop Off, Coletas, Places, Flex e Mercado Envios Full. No caso do ME1, a ativação passa pelo consultor do Mercado Livre. Se a decisão ainda não foi tomada, converse com o Mercado Livre e depois consulte [Configurar logística para o Mercado Livre](/pt/docs/tutorials/configurar-logistica-para-o-mercado-livre).

Também é preciso definir quem emite a nota fiscal dos pedidos, o faturador do Mercado Livre ou o seu ERP. No Mercado Envios Full, o faturador do Mercado Livre é obrigatório. Nas Coletas e nos Places, a nota pode ser emitida no Mercado Livre ou no ERP.

Por fim, a estratégia de envio precisa estar pronta na VTEX. A política comercial do Mercado Livre deve estar associada a uma única [doca](/pt/docs/tutorials/gerenciar-doca), porque com mais de uma os pedidos podem não integrar com a VTEX. A doca precisa ter política de envio e estoque. Se você usa a mesma estratégia da loja, não precisa criar nada novo; caso contrário, [defina a estratégia de envio](/pt/docs/tutorials/definicao-da-estrategia-de-envio) para o marketplace. Também é preciso ter um SLA configurado na VTEX, porque sem ele os pedidos do Mercado Livre não são integrados, independentemente da modalidade de envio. Se você vai usar o Mercado Envios Full, crie o estoque exclusivo para ele e guarde o ID, que será informado no cadastro do conector.

## O que a VTEX cria e o que você prepara

Para deixar claro o que é responsabilidade de cada lado:

| Etapa | Quem faz | Quando |
| --- | --- | --- |
| Conta no Mercado Livre e acesso ao usuário titular | Você | Antes de abrir o conector |
| Tipos de anúncio e política comercial, com o ID | Você decide e prepara | Antes de abrir o conector |
| Produtos, SKUs, preço e estoque | Você prepara | Antes de abrir o conector |
| Modalidade de envio, estratégia de envio e estoque do Mercado Envios Full | Você decide e prepara | Antes de abrir o conector |
| Afiliado do Mercado Livre | A VTEX cria automaticamente a partir do ID de afiliado informado | No cadastro do conector |
| Autorização da integração | Usuário titular, no Admin | Depois do cadastro do conector |

## Próximo passo

Quando todos os itens estiverem resolvidos, siga para a trilha [Configurar integração do Mercado Livre](/pt/docs/tracks/configurar-integracao-do-mercado-livre). Se algum item ainda estiver pendente, aguarde resolvê-lo antes de abrir o conector, o que evita retrabalho lá na frente.
