---
title: 'Pontos de retirada: Raio máximo ampliado para 1.000 km'
createdAt: '2026-09-30T00:00:00.000Z'
updatedAt: '2026-09-30T00:00:00.000Z'
contentType: updates
productTeam: Post-purchase
slugEN: 2026-09-30-maximum-pickup-point-radius-extended-to-1000-km
locale: pt
announcementSynopsisPT: 'O limite de raio entre o ponto de retirada e o endereço do cliente passou de 50 km para até 1.000 km, e agora pode ser configurado diretamente no Admin ou via API, sem necessidade de abrir um ticket.'
tags:
  - Melhoria
  - Logística
---

O limite máximo do raio de busca de pontos de retirada foi ampliado de 50 km para 1.000 km. Com essa mudança, a própria loja pode ajustar o raio diretamente no Admin VTEX ou via API, sem precisar abrir um ticket para o Suporte VTEX.

## O que mudou?

Antes, o raio máximo entre o ponto de retirada e o endereço do cliente era limitado a 50 km. Para usar um valor diferente, era necessário abrir um ticket para avaliação do time de Suporte VTEX.

Agora, o raio pode ser configurado com valores de até 1.000 km diretamente na interface de configurações de envio da loja ou via API.

Além disso, o raio padrão passou de 50 km para 100 km. Lojas que nunca alteraram essa configuração passam a usar o novo padrão automaticamente, o que pode fazer com que pontos de retirada entre 50 km e 100 km do endereço do cliente comecem a ser exibidos no checkout. Lojas que já configuraram um valor próprio não são afetadas.

Independentemente do raio configurado, o ponto de retirada só é exibido ao cliente se o endereço dele estiver dentro das faixas de CEP cadastradas na política de envio associada ao ponto.

## O que precisa ser feito?

Não é necessário abrir um ticket. Para alterar o raio de pontos de retirada, siga os passos abaixo:

1. No Admin VTEX, acesse **Configurações da loja > Envio > Configurações**, ou digite **Configurações** na barra de busca no topo da página. Também é possível acessar diretamente pela URL `https://{accountName}.myvtex.com/admin/logistics#/config`, substituindo `{accountName}` pelo nome da sua conta.
2. Defina o valor desejado para o raio de pontos de retirada, até o limite de 1.000 km. Valores acima de 1.000 km não são aplicados, mesmo que a interface permita inseri-los.
    >ℹ️ Recomendamos configurar o menor raio que cobre a área atendida pela sua operação e ampliá-lo apenas se houver necessidade. Raios maiores aumentam o tempo de busca de pontos de retirada, o que pode impactar o tempo de resposta do checkout.
3. Salve as alterações.

Também é possível alterar o raio via API, com o endpoint [Update pickup point search radius](https://developers.vtex.com/docs/api-reference/logistics-api#put-/api/logistics/pvt/configuration/pickup-points/radius).

>⚠️ Essa configuração é feita no nível da **conta**. Se você possui contas franquias, é necessário alterar a configuração em cada uma delas.

## Saiba mais

- [Pontos de retirada](https://help.vtex.com/pt/docs/tutorials/pontos-de-retirada)
