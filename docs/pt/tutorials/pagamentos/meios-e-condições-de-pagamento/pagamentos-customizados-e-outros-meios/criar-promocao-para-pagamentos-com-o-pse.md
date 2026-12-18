---
title: 'Criar promoção para pagamentos com o PSE'
createdAt: 2024-09-30T13:01:24.631Z
updatedAt: 2026-12-17T00:00:00.000Z
contentType: tutorial
productTeam: Financial
slugEN: creating-promotions-for-pse-payments
locale: pt
hidden: false
---

O [PSE (Pagos Seguros en Línea)](/pt/docs/tutorials/configurar-pagamento-com-pse) é um meio de pagamento disponível nas lojas VTEX para transações na Colômbia. Caso você já utilize o PSE em sua loja e deseje oferecer uma condição especial de pagamento de acordo com o banco selecionado pelo cliente, é possível criar uma [promoção regular](/pt/docs/tutorials/promocao-regular-pt) válida apenas para pagamentos com esse banco.

Para configurar promoções por banco no PSE, é necessário:

- [Identificar o código do banco](#identificar-o-codigo-do-banco)
- [Criar a promoção para o PSE](#criar-promocao-para-o-pse)

## Antes de começar

Para identificar o código do banco, você precisa acessar o checkout da loja. Antes de seguir os passos, verifique se:

- O PSE está configurado e ativo na loja, com o aplicativo Banks for PSE instalado e a condição de pagamento PSE ativa, conforme descrito em [Configurar pagamento com PSE](/pt/docs/tutorials/configurar-pagamento-com-pse).
- Há pelo menos um produto no carrinho e o PSE aparece entre os meios de pagamento do checkout.

## Identificar o código do banco

Cada banco que realiza transações de pagamento associadas ao PSE possui um código específico de identificação. Para localizar o código do banco para o qual deseja criar a promoção, siga os passos abaixo:

1. Acesse o checkout da sua loja.
2. Na seção de pagamentos, clique sobre a opção __PSE__.
3. Abra a página __Web Developer Tools__ do seu navegador. Caso tenha alguma dúvida, veja abaixo como realizar este procedimento de acordo com o tipo de navegador:
   - [Google Chrome](https://developer.chrome.com/docs/devtools/open#inspect)
   - [Firefox](https://firefox-source-docs.mozilla.org/devtools-user/page_inspector/how_to/open_the_inspector/index.html)
   - [Safari](https://developer.apple.com/documentation/safari-developer-tools/web-inspector)

4. Clique sobre a aba __Rede__.
5. Atualize a página pressionando a tecla __F5__ ou o botão de atualizar do seu navegador.
6. Na barra de busca, digite __operationName=Banks__.
7. Clique sobre o resultado exibido na coluna __Nome__.
8. Clique na aba __Visualização__.
9. No componente __data__, selecione o componente __banks__.
10. Clique sobre o nome do banco para o qual deseja criar a promoção e anote o número com 4 dígitos descrito no campo __code__.

![PSE Dev Tool pt](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/pagamentos/meios-e-condições-de-pagamento/pagamentos-customizados-e-outros-meios/criar-promocao-para-pagamentos-com-o-pse_1.png)

## Criar promoção para o PSE

Após obter o código do banco, crie a promoção regular. Ela combina duas condições: o meio de pagamento PSE e a tag de marketing `pse-discount-for-bank-code-{bankCode}`, em que `bankCode` é o código de 4 dígitos que você anotou. Assim, o desconto só é aplicado aos pedidos pagos com o PSE que tenham a tag do banco configurado. Para criar a promoção, siga os passos abaixo:

1. No Admin VTEX, acesse **Promoções > Promoções**, ou digite **Promoções** na barra de busca no topo da página.
2. Clique em `Criar promoção`.
3. Selecione a opção **Regular**.
4. No campo **Nome**, preencha como você deseja identificar a promoção.
5. Em **Data de início e horário de início** e **Data e horário de término**, defina o período em que o desconto será aplicado aos clientes que pagarem com o PSE pelo banco configurado.
6. Na seção **Na compra de**, selecione **Aplicar a todos os itens da loja** para oferecer o desconto em todos os produtos ou **Aplicar aos itens que atendem a todas as restrições a seguir:** para limitá-lo a alguns produtos.
7. Se escolheu limitar a promoção, configure as restrições por SKUs, produtos, coleções, categorias ou marcas.
8. Em **O cliente ganha**, selecione **Desconto** e defina o tipo e o valor do desconto.

> ℹ️ O desconto **Percentual** é o mais comum em promoções realizadas com bancos.

9. Nas condições de aplicação da promoção, selecione a opção **Tags de marketing**.
10. Digite a tag `pse-discount-for-bank-code-{bankCode}`, substituindo `{bankCode}` pelo código do banco.
11. Selecione a opção **Meios de pagamento** e escolha **PSE**.
12. Se quiser que a promoção do PSE seja aplicada junto com as outras promoções ativas nos produtos, selecione a opção **Permitir acumular com outras promoções**.

> ⚠️ Sem a opção **Permitir acumular com outras promoções**, o checkout aplica apenas a promoção com o maior desconto nos produtos, que pode não ser a promoção do PSE.

13. Clique em `Salvar`.

Para confirmar que a promoção funciona, acesse o checkout com um produto incluído na promoção, selecione o PSE e o banco configurado e verifique se o desconto aparece no resumo da compra.
