---
title: 'Qual modelo de envio escolher no Mercado Livre'
id: 7kQm2VdR9sXc4PbN1WtLhe
status: DRAFT
createdAt: 2026-12-10T12:00:00.000Z
updatedAt: 2026-12-10T16:45:00.000Z
contentType: tutorial
productTeam: Channels
slugEN: choosing-a-mercado-livre-shipping-model
locale: pt
subcategoryId: 4uqMnZjwBO04uWgCom8QiA
---

Este artigo compara os modelos de envio dos pedidos do Mercado Livre integrados à VTEX. Use a tabela para entender quem faz a entrega, quem calcula o frete e em qual tela cada modelo é configurado. Depois, siga o link do artigo de configuração do modelo escolhido.

Antes de escolher, confirme com seu consultor do Mercado Livre qual modelo a sua conta pode usar. Também é necessário ter a [estratégia de envio](/pt/docs/tutorials/definicao-da-estrategia-de-envio) configurada, política de envio, doca e estoque, que vale para todos os modelos.

## Comparação entre os modelos

| Modelo | Quem faz a entrega | Quem calcula o frete | Onde se configura | Artigo para configurar |
| ---------- | ---------- | ---------- | ---------- | ---------- |
| Mercado Envios 1 | Seller, com a logística própria | Seller, por frete dinâmico ou planilha de frete | Campo de produto `meli_shipping_mode` (`me1`) e envio do frete ao consultor do Mercado Livre | [Mercado Envios 1 (ME1)](/pt/docs/tutorials/configurar-logistica-para-o-mercado-livre#mercado-envios-1-me1) |
| Mercado Envios 2 (Drop Off) | Mercado Livre | Mercado Livre | Campo de produto `meli_shipping_mode` (`me2`) e plataforma do Mercado Livre | [Drop Off](/pt/docs/tutorials/configurar-logistica-para-o-mercado-livre#drop-off) |
| Mercado Envios 2 (Coleta) | Mercado Livre | Mercado Livre | Campo de produto `meli_shipping_mode` (`me2`) e plataforma do Mercado Livre | [Crossdocking (Coletas)](/pt/docs/tutorials/configurar-logistica-para-o-mercado-livre#crossdocking-coletas) |
| Mercado Envios 2 (Places) | Mercado Livre | Mercado Livre | Campo de produto `meli_shipping_mode` (`me2`) e plataforma do Mercado Livre | [Places](/pt/docs/tutorials/configurar-logistica-para-o-mercado-livre#places) |
| Mercado Envios 2 (Flex) | Mercado Livre, com motoboy contratado pelo seller | Mercado Livre | Campo de produto `meli_shipping_mode` (`me2`) e **Preferências > Logística** | [Mercado Livre Envios](/pt/docs/tutorials/mercado-livre-envios) |
| Mercado Envios Full | Mercado Livre | Mercado Livre | Campo de produto `meli_shipping_mode` (`me2`), estoque exclusivo e campo **Armazém Mercado Full** no conector | [Mercado Envios Full](/pt/docs/tutorials/configurar-logistica-para-o-mercado-livre#mercado-envios-full) |
| Combinar o envio com o vendedor | Combinado entre seller e comprador | Combinado entre seller e comprador | Não há configuração na VTEX | Veja o aviso abaixo |

> ⚠️ Pedidos de produtos com envio na modalidade **Combinar o envio com o vendedor** chegam à VTEX com os dados de envio como `null` e não integram à plataforma.
