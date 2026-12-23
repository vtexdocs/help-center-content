---
title: 'Configurar Pix como meio de pagamento'
createdAt: 2020-11-10T19:51:24.848Z
updatedAt: 2026-12-18T00:00:00.000Z
contentType: tutorial
productTeam: Financial
slugEN: setting-up-pix-as-a-payment-method
locale: pt
hidden: false
---

O Pix é um meio de pagamento eletrônico específico do Brasil. Por meio dele, é possível o envio e o recebimento instantâneo de pagamentos entre diferentes bancos e instituições financeiras, 24h por dia, sete dias por semana.

> ⚠️ O Pix **não é** um meio de pagamento suportado por clientes marketplace que realizem split de transação.

Para mais informações sobre o Pix, acesse o [Pix: FAQ](/pt/docs/tutorials/pix-faq).

## Configurar o Pix

Para receber pagamentos via Pix na VTEX, você precisa ter cadastrado um provedor de pagamentos integrado à VTEX para esse meio de pagamento. Se o seu banco, adquirente ou gateway ainda não tem essa integração, o [Pix: FAQ](/pt/docs/tutorials/pix-faq#quais-sao-os-provedores-de-pagamento-ja-disponiveis) explica como solicitá-la. Com o provedor cadastrado, siga estes passos.

> ⚠️ Caso o provedor escolhido no passo 6 ainda não esteja cadastrado em sua loja, a mensagem “(Configurar)” será exibida após o nome dele. Nessa situação, escolha outro provedor disponível ou cadastre esse provedor, conforme descrito em [Cadastrar provedores de pagamento e antifraude](/pt/docs/tutorials/afiliacoes-de-gateway).

1. No Admin VTEX, acesse **Configurações da loja** > **Pagamentos** > **Configurações**, ou digite **Configurações** na barra de busca no topo da página.
2. Na aba __Condições de pagamento__, clique no botão `+`.
3. Em __Pagamento Instantâneo__, selecione a opção __Pix__.
4. Preencha o campo __Nome da regra__ com um nome de sua preferência para identificação.
5. Ative a condição no campo __Status__.
6. Em __Processar com o provedor__, escolha o provedor que vai processar os pagamentos via Pix. Somente os provedores que suportam esse meio de pagamento estarão disponíveis para seleção.
7. Se desejar, você também pode [configurar condições especiais de pagamento](/pt/docs/tutorials/condicoes-especiais?&utm_source=autocomplete#).
8. Clique em `Salvar`.

Depois de seguir esses passos, o Pix pode demorar até 10 minutos para aparecer no checkout da sua loja como uma opção de pagamento. Para confirmar, faça um pedido de teste, selecione o Pix no checkout e verifique se o QR Code do pagamento é gerado. Se o Pix não aparecer entre as opções de pagamento, verifique se a condição está ativa no campo __Status__ e se o provedor escolhido no passo 6 está cadastrado na sua loja.
