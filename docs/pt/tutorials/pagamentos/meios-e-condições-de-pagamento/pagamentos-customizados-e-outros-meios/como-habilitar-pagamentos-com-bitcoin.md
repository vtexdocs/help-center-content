---
title: 'Habilitar pagamentos com bitcoin'
createdAt: 2018-05-02T20:16:19.114Z
updatedAt: 2026-12-17T00:00:00.000Z
contentType: tutorial
productTeam: Financial
slugEN: enabling-payments-with-bitcoin
locale: pt
hidden: false
---

Sua loja pode receber pagamentos em bitcoin, uma moeda digital, desde que você tenha [cadastrado um provedor de pagamento](/pt/docs/tutorials/afiliacoes-de-gateway) capaz de processar esse meio de pagamento. Entre os provedores integrados à VTEX, a [Tuna](/pt/docs/tutorials/configurar-a-afiliacao-de-gateway-tuna) processa pagamentos com bitcoin. Para saber se outro provedor também processa esse meio de pagamento, consulte o tutorial de configuração dele na [Lista de provedores de pagamento por país](/pt/docs/tutorials/lista-de-provedores-de-pagamento-por-pais).

## Configurar condição de pagamento bitcoin

Com o provedor cadastrado, crie uma condição de pagamento para o bitcoin. Os passos abaixo são os de [Configurar condições de pagamento](/pt/docs/tutorials/condicoes-de-pagamento), aplicados a esse meio de pagamento.

1. No Admin VTEX, acesse **Configurações da loja** > **Pagamentos** > **Configurações**, ou digite **Configurações** na barra de busca no topo da página.
2. Na aba __Condições de pagamento__, clique em `+`.
3. Selecione o meio de pagamento __Bitcoin__.
4. Para ativar a condição de pagamento, clique em `Status`.
5. Em __Processar com o provedor__, escolha o provedor que vai processar os pagamentos com bitcoin. Somente os provedores que suportam esse meio de pagamento ficam disponíveis para seleção.

   > ⚠️ Caso o provedor que você quer usar ainda não esteja cadastrado na sua loja, a mensagem “(Configurar)” aparece após o nome dele. Nesse caso, escolha outro provedor disponível ou cadastre-o seguindo o tutorial [Cadastrar provedores de pagamento e antifraude](/pt/docs/tutorials/afiliacoes-de-gateway).

6. Se houver um antifraude configurado na sua loja, você pode ativá-lo marcando a caixa __Usar solução antifraude__.
7. (Opcional) Configure [condições especiais de pagamento](/pt/docs/tutorials/condicoes-especiais).
8. Clique em `Salvar`.

Depois que você salvar a condição, o bitcoin pode demorar até 10 minutos para aparecer no checkout da sua loja como uma opção de pagamento. Se a opção não aparecer depois desse prazo, verifique se a condição está ativa em `Status` e se o provedor escolhido no passo 5 está cadastrado na sua loja.
