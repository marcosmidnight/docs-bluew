# Integrações da Bluew

Guias para ligar a Bluew aos seus sistemas: receber eventos de vendas, trazer vendas de outras plataformas, montar páginas de funil no seu próprio site e conectar adquirentes.

Em todos os exemplos, `https://SEU-DOMINIO` é o endereço da sua Bluew. As URLs exatas, com tokens e identificadores, aparecem prontas para copiar no painel.

## Guias

| Guia | Para quê |
|---|---|
| [Webhooks de saída](./webhooks-de-saida.md) | A Bluew avisa o seu sistema quando um pedido é criado, aprovado, recusado, reembolsado ou contestado, e quando uma assinatura muda. Use para liberar acesso, alimentar um CRM ou uma planilha. |
| [Vendas de outras plataformas](./vendas-de-outras-plataformas.md) | Cakto, Kirvano, Digistore24 ou qualquer sistema enviam as vendas para a Bluew. Elas entram no faturamento, nas assinaturas e disparam os funis de e-mail. |
| [Páginas externas do funil](./paginas-externas-do-funil.md) | Página de vendas, upsell, downsell e agradecimento hospedados no seu site, com compra em um clique. |
| [Adquirentes](./adquirentes.md) | Stripe, Mercado Pago, SyncPay, Pagou e XPag: credenciais e URL de webhook de cada um. |

## Conceitos

**Conta.** Tudo o que você configura (produtos, adquirentes, webhooks, rotas) pertence à sua conta. Eventos de outra conta nunca chegam aos seus destinos.

**Modo teste.** Pedidos feitos em modo teste (sandbox) aparecem no painel, mas **não** são enviados aos webhooks de saída. Para testar um destino, use o botão **Testar** dele.

**Assinatura dos eventos.** Todo evento que a Bluew envia leva o cabeçalho `X-Checkout-Signature`, um HMAC-SHA256 do corpo com o segredo que você escolheu. Todo evento que a Bluew recebe é conferido pelo token, chave ou assinatura da rota. Nada é aceito sem autenticação.

**Valores.** Os campos `*_cents` estão na menor unidade da moeda (centavos para BRL, USD e EUR). O campo `amount` traz o mesmo valor na unidade da moeda, como número (`97.9`).

## Suporte

Se um evento não chegou, abra o destino ou a rota no painel: o registro mostra cada entrega, o código HTTP, o tempo de resposta e o corpo enviado. A seção de problemas comuns no fim de cada guia cobre os casos mais frequentes.
