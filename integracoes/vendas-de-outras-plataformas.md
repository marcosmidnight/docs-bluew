# Vendas de outras plataformas

Se você também vende pela Cakto, Kirvano, Digistore24 ou por um sistema próprio, essas vendas podem entrar na Bluew. Cada evento recebido:

- entra no **faturamento** do painel (vendas, reembolsos e chargebacks);
- atualiza a página de **Assinaturas**, quando a plataforma informa o estado da assinatura;
- dispara os **funis de e-mail** ligados ao evento (carrinho abandonado, Pix gerado, compra aprovada…);
- aparece no **registro** da rota, com o corpo recebido e o resultado.

## Sumário

- [Rotas](#rotas)
- [Cakto](#cakto)
- [Kirvano](#kirvano)
- [Digistore24](#digistore24)
- [Webhook de vendas (qualquer sistema)](#webhook-de-vendas-qualquer-sistema)
- [Respostas](#respostas)
- [Estados de cada evento](#estados-de-cada-evento)
- [Problemas comuns](#problemas-comuns)

## Rotas

Uma **rota** é um endereço de webhook com token próprio. Crie uma rota por produto ou por operação: assim cada uma tem o seu registro, os seus produtos e as suas campanhas.

1. No painel, abra **Integrações** e escolha a plataforma.
2. Crie uma rota e preencha:
   - **Nome:** o produto ou a operação (até 120 caracteres).
   - **Token, chave ou passphrase:** depende da plataforma (veja abaixo).
   - **Link de acesso** (opcional): vai nos e-mails desta rota em `{{link_checkout}}` quando o evento não traz um link de pagamento ou de checkout.
3. Copie a **URL do webhook** da rota e cadastre na plataforma.

A URL de uma rota tem este formato, com 16 caracteres hexadecimais no fim:

```
https://SEU-DOMINIO/webhooks/<plataforma>/<rota>
```

A rota aprende sozinha os produtos e as ofertas dos eventos que recebe. Eles passam a aparecer na escolha de produtos das campanhas de e-mail.

## Cakto

**Onde cadastrar:** Cakto → Integrações → Webhooks.

1. Crie a rota na Bluew e copie a URL.
2. Na Cakto, crie o webhook com essa URL e marque os produtos e eventos que quer enviar.
3. A Cakto gera uma **chave secreta** para o webhook. Copie e cole no campo **Chave secreta do webhook** da rota na Bluew.

A Bluew confere a assinatura `X-Cakto-Signature` (HMAC-SHA256 de `"{X-Cakto-Timestamp}.{corpo}"`, com tolerância de 5 minutos). Sem os cabeçalhos, aceita o campo `secret` que a Cakto envia no corpo. O webhook V2, que traz todos os pedidos da cobrança (principal, bump e upsell), é suportado: o faturamento registra cada um, e a campanha de e-mail usa o principal.

**Eventos aceitos**

| Evento da Cakto | Significado |
|---|---|
| `purchase_approved` | Compra aprovada |
| `checkout_abandonment` | Carrinho abandonado |
| `purchase_refused` | Compra recusada |
| `pix_gerado`, `pix_expirado` | Pix gerado ou expirado |
| `boleto_gerado`, `picpay_gerado`, `openfinance_nubank_gerado` | Cobrança gerada no Brasil |
| `oxxo_gerado`, `spei_gerado`, `pse_gerado`, `nequi_gerado` | Cobrança gerada no México ou na Colômbia |
| `refund_requested`, `refund` | Reembolso solicitado ou feito |
| `chargeback` | Chargeback (também pré-chargeback e MED do Pix) |
| `dispute_defense_requested` | Disputa aberta para defesa |
| `purchase_email_failed` | E-mail da compra não entregue |
| `subscription_created`, `subscription_renewed`, `subscription_renewal_refused` | Assinatura criada, renovada ou com renovação recusada |
| `subscription_late`, `subscription_late_recovered` | Assinatura atrasada ou regularizada |
| `subscription_paused`, `subscription_resumed`, `subscription_canceled` | Assinatura pausada, retomada ou cancelada |

Nos eventos de boleto, PicPay, OXXO, SPEI, PSE e Nequi, o link do pagamento entra em `{{link_checkout}}`. Em Pix e carrinho abandonado, o link leva de volta ao checkout da Cakto.

## Kirvano

**Onde cadastrar:** Kirvano → Integrações → Webhooks.

1. Crie a rota na Bluew. Gere o **Token** no próprio campo (ou cole um seu) e copie a URL.
2. Na Kirvano, cole a URL, cole o mesmo token no campo **Token** e marque os produtos e eventos.

O token é aceito nos cabeçalhos `X-Kirvano-Token`, `X-Webhook-Token`, `X-Token`, `Token` e `Authorization`, ou no campo `token` do corpo. Quando o token não confere, o registro mostra os **nomes** dos cabeçalhos recebidos (nunca os valores), para você ver por onde a Kirvano mandou.

**Eventos aceitos**

| Evento da Kirvano | Significado |
|---|---|
| `sale_approved` | Compra aprovada (também a primeira cobrança de assinatura) |
| `sale_refused` | Compra recusada |
| `pix_generated`, `pix_expired` | Pix gerado ou expirado |
| `bank_slip_generated`, `bank_slip_expired` | Boleto gerado ou vencido |
| `abandoned_cart` | Carrinho abandonado |
| `sale_refunded` | Reembolso |
| `sale_chargeback` | Chargeback |
| `subscription_renewed`, `subscription_overdue`, `subscription_canceled` | Assinatura renovada, atrasada ou cancelada |

## Digistore24

**Onde cadastrar:** Digistore24 → Configurações → Integrações (IPN).

1. Crie a rota na Bluew. Gere a **Passphrase do IPN** no próprio campo e copie a URL.
2. Na Digistore24, crie o IPN com essa URL e a **mesma passphrase**.

A Bluew confere o `sha_sign` (SHA-512) com a passphrase. Se você cadastrar o IPN sem passphrase, a Digistore24 envia sem assinatura: nesse caso, acrescente o token no fim da URL, como `?key=<token>`. Uma assinatura presente e errada é sempre recusada, mesmo com a chave na URL. O botão de teste de conexão da Digistore24 é aceito e registrado como teste.

**Eventos aceitos:** `payment` (venda aprovada), `abandoned_cart`, `refund`, `chargeback`, `payment_missed` (recorrência não paga) e `rebill_cancelled` (assinatura cancelada). O prefixo `on_` é aceito.

## Webhook de vendas (qualquer sistema)

Para um sistema próprio, uma plataforma sem integração pronta ou uma automação (Make, n8n, Zapier), use **Integrações → Webhook de vendas**.

1. Crie a rota e gere o **Token**.
2. Envie um `POST` em JSON para a URL da rota, com o cabeçalho `Authorization: Bearer <token>`.

```bash
curl -X POST "https://SEU-DOMINIO/webhooks/vendas/<rota>" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "order": {
      "id": "PED-10293",
      "status": "paid",
      "amount": 197.00,
      "currency": "BRL",
      "fees": 9.85,
      "payment_method": "pix",
      "paid_at": "2026-12-13T14:05:11Z"
    },
    "customer": {
      "name": "Maria Souza",
      "email": "maria@exemplo.com",
      "phone": "+5511999999999",
      "country": "BR"
    },
    "product": {
      "id": "curso-completo",
      "name": "Curso completo",
      "image": "https://exemplo.com/capa.png"
    },
    "offer": { "id": "anual", "name": "Plano anual", "price": 197.00, "currency": "BRL" },
    "access": { "url": "https://membros.exemplo.com/login" }
  }'
```

| Campo | Obrigatório | Descrição |
|---|---|---|
| `order.id` | sim | Identificador da venda no seu sistema. Reenviar o mesmo `id` não duplica a venda. |
| `order.status` | sim | Só `paid`, `approved` ou `completed` são registrados. Outros valores são ignorados com `{"ignored": true}`. |
| `order.amount` | sim | Valor bruto na unidade da moeda (`197.00`, não centavos). Aceita número ou texto (`"197,00"`). |
| `order.currency` | não | Código ISO 4217. Padrão: `BRL`. |
| `order.fees` ou `order.fee` | não | Taxas da venda. Com elas, o líquido é calculado. |
| `order.net` | não | Valor líquido, se você já tiver. |
| `order.payment_method` | não | Texto livre (`pix`, `card`, `boleto`…). |
| `order.paid_at` | não | Data do pagamento em ISO 8601. Padrão: o momento do recebimento. |
| `order.country` / `customer.country` | não | País da venda. Sem ele, a Bluew deduz pelo telefone ou pela moeda. |
| `customer.email` | sim | E-mail do comprador. Os funis de e-mail são enviados para ele. |
| `customer.name`, `customer.phone` | não | Nome e telefone. |
| `product.id`, `product.name` | não | Produto vendido. Com `product.id`, a rota passa a conhecer o produto. |
| `product.image` | não | URL `http(s)` da capa. Também aceita `imageUrl`, `image_url`, `thumbnail`, `picture`, `cover` ou `photo`. |
| `offer` | não | `id`, `name`, `price` e `currency` da oferta. |
| `access.url` | não | Link de acesso para `{{link_checkout}}` nos e-mails. Sem ele, vale o link de acesso da rota. |

O corpo pode ter até **64 KB**.

## Respostas

| Código | Significado |
|---|---|
| `200` | Recebido. Plataformas JSON recebem `{"queued": true}`; a Digistore24 recebe `OK`. |
| `200` com `{"ignored": true}` | Webhook de vendas com `order.status` que não é pago. |
| `400` | Formato não reconhecido, ou evento sem e-mail válido ou sem identificador do pedido. |
| `401` | Token, chave secreta ou passphrase não confere com a rota. |
| `404` | Rota não encontrada: confira a URL cadastrada na plataforma. |
| `413` | Corpo maior que 64 KB. |
| `503` | Nenhuma rota criada para essa plataforma. |

## Estados de cada evento

Na página da plataforma, cada evento aparece com um estado:

| Estado | Significado |
|---|---|
| **Aguardando primeiro evento** | O formato é suportado, mas ainda não chegou nenhum evento real. |
| **Recebida** | Já chegou, ainda sem um processamento completo. |
| **Validada** | Recebida e processada com sucesso. |
| **Com falha** | Chegou e só teve falhas. Abra o registro para ver o motivo. |
| **Não reconhecida** | A plataforma enviou um evento fora da lista acima. Ele fica registrado, mas não dispara nada. |

## Problemas comuns

| Sintoma | Causa provável |
|---|---|
| `401` em todos os eventos da Cakto | A chave secreta colada na Bluew não é a do webhook que está enviando. Cada webhook da Cakto tem a sua. |
| `401` na Kirvano | O token da Kirvano é diferente do da rota. O registro mostra por quais cabeçalhos ele chegou. |
| `401` na Digistore24 | A passphrase do IPN é diferente da rota, ou o IPN está sem passphrase e a URL não tem `?key=`. |
| `404` | A URL cadastrada é de uma rota removida ou foi copiada incompleta. |
| Evento recebido, mas nenhum e-mail saiu | Não há campanha ativa para aquele evento e produto. O registro mostra "Nenhuma campanha ativa para este evento". |
| Comprador recebeu lembrete depois de pagar | A compra aprovada cancela os lembretes agendados de carrinho, recusa, Pix e boleto do mesmo e-mail e do mesmo nome de produto, na mesma plataforma. Confira se a plataforma enviou a compra aprovada (registro da rota) e se o nome do produto é igual nos dois eventos. |
