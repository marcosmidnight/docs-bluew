# Webhooks de saída

A Bluew envia um `POST` em JSON para a URL que você cadastrar sempre que um pedido ou uma assinatura muda. É o caminho certo para liberar acesso a um curso, criar o cliente num CRM ou registrar a venda numa planilha: o evento vem do servidor da Bluew, assinado, e é reenviado se o seu sistema estiver fora do ar.

## Sumário

- [Criar um destino](#criar-um-destino)
- [Eventos](#eventos)
- [Formato da requisição](#formato-da-requisição)
- [Conferir a assinatura](#conferir-a-assinatura)
- [Responder e reenvios](#responder-e-reenvios)
- [Idempotência](#idempotência)
- [Testar](#testar)
- [Problemas comuns](#problemas-comuns)

## Criar um destino

1. No painel, abra **Webhooks** e crie um destino.
2. Preencha:
   - **Nome:** só para você reconhecer o destino (até 80 caracteres).
   - **URL:** endereço `https://` público do seu sistema. Não são aceitos `http://`, porta explícita (`:8080`), endereço IP, `localhost` nem domínios que apontem para redes privadas.
   - **Segredo:** de 16 a 512 caracteres. A Bluew usa esse valor para assinar cada evento. Gere um valor aleatório e guarde-o no seu sistema. Exemplo: `openssl rand -hex 32`.
   - **Eventos:** os que este destino recebe. Sem escolha, o destino recebe `order.paid`, `order.refunded` e `order.chargeback`.
   - **Produtos:** **Todos os produtos** ou só os marcados. Um pedido conta para o destino se o produto principal ou qualquer item dele (order bump, upsell) estiver na lista.
   - **Incluir dados do comprador (nome, e-mail e UTMs):** marque se o seu sistema precisa saber quem comprou. Desmarcado, o evento não traz dados pessoais.
3. Deixe o destino **ativo** e salve.

Você pode ter vários destinos, cada um com os seus eventos e produtos.

> Um destino novo só recebe `order.paid` de pedidos pagos **depois** que ele foi criado. Vendas antigas não são reenviadas.

## Eventos

| Evento | Quando acontece |
|---|---|
| `order.created` | O comprador enviou o checkout e o pedido foi criado. Ainda não houve cobrança. |
| `order.awaiting_payment` | A cobrança foi aberta no adquirente: Pix ou SPEI gerado, ou cartão aguardando confirmação. |
| `order.paid` | Pagamento aprovado. **Use este evento para liberar acesso.** |
| `order.failed` | Pagamento recusado ou expirado. |
| `order.refunded` | Pedido reembolsado. Revogue o acesso, se for o caso. |
| `order.chargeback` | O comprador contestou a cobrança no banco. |
| `subscription.created` | Assinatura ativada no adquirente. |
| `subscription.renewed` | Renovação paga. O evento traz o pedido da renovação. |
| `subscription.failed` | A cobrança da renovação falhou. |
| `subscription.canceled` | Assinatura cancelada. |

Cada upsell aceito é um pedido próprio, com o seu `order.paid`. Ele traz `kind: "upsell"` e o `parent_order_id` do pedido principal.

## Formato da requisição

```http
POST /seu-endpoint HTTP/1.1
Content-Type: application/json
X-Checkout-Event: order.paid
X-Checkout-Signature: 5f2b9c…(hex)
Idempotency-Key: order.paid:7b3e1c52-0d6a-4c8e-9f0a-2a1b3c4d5e6f
```

```json
{
  "id": "order.paid:7b3e1c52-0d6a-4c8e-9f0a-2a1b3c4d5e6f",
  "event": "order.paid",
  "sent_at": "2026-12-13T14:05:12.481Z",
  "order": {
    "id": "7b3e1c52-0d6a-4c8e-9f0a-2a1b3c4d5e6f",
    "parent_order_id": null,
    "funnel_step_id": null,
    "kind": "main",
    "status": "paid",
    "amount_cents": 14490,
    "amount": 144.9,
    "currency": "BRL",
    "provider": "stripe-principal",
    "provider_tx": "pi_3QxY…",
    "paid_at": "2026-12-13T14:05:11.902Z",
    "product_id": "1f0c…",
    "items": [
      {
        "product_id": "1f0c…",
        "offer_id": "1f0c…",
        "name": "Curso completo",
        "amount_cents": 9700,
        "type": "main",
        "payment_method": "card",
        "installments": 3,
        "interest_cents": 790,
        "currency": "BRL",
        "event_id": "order.paid:7b3e1c52-0d6a-4c8e-9f0a-2a1b3c4d5e6f:0"
      },
      {
        "product_id": "a93d…",
        "offer_id": "a93d…",
        "name": "Bônus de planilhas",
        "amount_cents": 4000,
        "type": "bump",
        "currency": "BRL",
        "event_id": "order.paid:7b3e1c52-0d6a-4c8e-9f0a-2a1b3c4d5e6f:1"
      }
    ]
  },
  "customer": { "name": "Maria Souza", "email": "maria@exemplo.com" },
  "tracking": { "utm_source": "facebook", "utm_campaign": "black-friday", "fbclid": "IwAR…" },
  "matched_product_ids": ["1f0c…", "a93d…"]
}
```

`customer` e `tracking` só aparecem com **Incluir dados do comprador** marcado.

### Campos

| Campo | Descrição |
|---|---|
| `id` | Identificador do evento: `<evento>:<id do pedido>`. Igual ao cabeçalho `Idempotency-Key`. |
| `event` | Nome do evento. Igual ao cabeçalho `X-Checkout-Event`. |
| `sent_at` | Quando o evento foi gerado (ISO 8601, UTC). |
| `order.id` | Identificador do pedido na Bluew. |
| `order.parent_order_id` | Em um upsell, o pedido principal. `null` no pedido principal. |
| `order.funnel_step_id` | Em um upsell ou downsell, a etapa do funil que gerou o pedido. |
| `order.kind` | `main` (checkout) ou `upsell` (oferta pós-compra). |
| `order.status` | `pending`, `paid`, `failed`, `refunded` ou `chargeback`. |
| `order.amount_cents` / `order.amount` | Total cobrado, com order bumps, juros de parcelamento e descontos aplicados. |
| `order.currency` | Código ISO 4217 (`BRL`, `USD`, `MXN`…). |
| `order.provider` | Conta de adquirente que cobrou, como `stripe-principal` ou `mercadopago-loja`. |
| `order.provider_tx` | Identificador da transação no adquirente, útil para conciliar. |
| `order.paid_at` | Quando o pagamento foi aprovado. `null` se ainda não foi. |
| `order.product_id` | Produto principal do pedido. |
| `order.items[]` | Um item por produto cobrado: o principal, cada order bump ou o upsell. |
| `items[].type` | `main`, `bump` ou `upsell`. |
| `items[].offer_id` | A oferta (preço) escolhida do produto. Sem oferta, repete o `product_id`. |
| `items[].payment_method` | `card`, `pix`, `pix_auto`, `spei`, `oxxo` ou `local`, quando informado. |
| `items[].billing_interval` | Em assinaturas: `day`, `week`, `month` ou `year`. |
| `items[].coupon_code` / `items[].discount_cents` | Cupom usado e desconto dado, quando houver. |
| `items[].installments` / `items[].interest_cents` | Parcelas no cartão e juros cobrados do comprador. |
| `items[].event_id` | Identificador estável do item neste evento, para quem registra item a item. |
| `customer` | `name` e `email` do comprador. |
| `tracking` | Parâmetros de origem capturados na URL do checkout: `utm_source`, `utm_medium`, `utm_campaign`, `utm_content`, `utm_term`, `src`, `sck`, `fbclid`, `gclid`, `ttclid`, `xcod`. Só os que vieram. |
| `matched_product_ids` | Os produtos do pedido que fizeram este destino receber o evento. |

Campos novos podem ser acrescentados no futuro. Ignore os que o seu sistema não conhece em vez de rejeitar o evento.

## Conferir a assinatura

`X-Checkout-Signature` é o HMAC-SHA256 do **corpo bruto** da requisição, com o segredo do destino como chave, em hexadecimal minúsculo. Calcule sobre os bytes exatamente como chegaram, antes de qualquer `JSON.parse`, e compare em tempo constante. Recuse com `401` se não conferir.

### Node.js (Express)

```js
import crypto from "node:crypto";
import express from "express";

const app = express();
const SECRET = process.env.BLUEW_WEBHOOK_SECRET;

app.post("/webhooks/bluew", express.raw({ type: "application/json" }), (req, res) => {
  const expected = crypto.createHmac("sha256", SECRET).update(req.body).digest("hex");
  const received = req.get("X-Checkout-Signature") ?? "";
  const valid = received.length === expected.length &&
    crypto.timingSafeEqual(Buffer.from(received), Buffer.from(expected));
  if (!valid) return res.sendStatus(401);

  const event = JSON.parse(req.body.toString("utf8"));
  if (event.event === "order.paid") {
    // liberar acesso para event.customer?.email
  }
  res.sendStatus(200);
});

app.listen(3000);
```

### Next.js (App Router)

```ts
import crypto from "node:crypto";

export async function POST(request: Request) {
  const body = await request.text();
  const expected = crypto.createHmac("sha256", process.env.BLUEW_WEBHOOK_SECRET!).update(body).digest("hex");
  const received = request.headers.get("x-checkout-signature") ?? "";
  if (received.length !== expected.length ||
      !crypto.timingSafeEqual(Buffer.from(received), Buffer.from(expected))) {
    return new Response(null, { status: 401 });
  }
  const event = JSON.parse(body);
  // …
  return new Response(null, { status: 200 });
}
```

### PHP

```php
<?php
$secret = getenv('BLUEW_WEBHOOK_SECRET');
$body = file_get_contents('php://input');
$expected = hash_hmac('sha256', $body, $secret);
$received = $_SERVER['HTTP_X_CHECKOUT_SIGNATURE'] ?? '';

if (!hash_equals($expected, $received)) {
    http_response_code(401);
    exit;
}

$event = json_decode($body, true);
if ($event['event'] === 'order.paid') {
    // liberar acesso
}
http_response_code(200);
```

### Python (Flask)

```python
import hashlib, hmac, os
from flask import Flask, request, abort

app = Flask(__name__)
SECRET = os.environ["BLUEW_WEBHOOK_SECRET"].encode()

@app.post("/webhooks/bluew")
def bluew():
    body = request.get_data()
    expected = hmac.new(SECRET, body, hashlib.sha256).hexdigest()
    if not hmac.compare_digest(expected, request.headers.get("X-Checkout-Signature", "")):
        abort(401)
    event = request.get_json()
    if event["event"] == "order.paid":
        pass  # liberar acesso
    return "", 200
```

## Responder e reenvios

- Responda com qualquer código **2xx** em até **5 segundos**. Se o seu processamento for demorado, grave o evento numa fila, responda e processe depois.
- A Bluew tenta de novo quando a resposta é `408`, `429`, qualquer `5xx`, quando o tempo acaba ou quando a conexão falha. São até **5 tentativas**, com cerca de **5 minutos** entre elas, dentro de **3 dias**.
- Qualquer outro código (`400`, `401`, `404`…) encerra o envio na hora, sem novas tentativas. Use `401` só para assinatura inválida.
- Redirecionamentos (`301`, `302`) não são seguidos. Cadastre a URL final.

## Idempotência

O mesmo evento pode chegar mais de uma vez (por exemplo, quando o seu servidor processou mas a resposta se perdeu). Guarde o `id` (ou o `Idempotency-Key`) dos eventos já processados e ignore repetições respondendo `200`.

A ordem de chegada não é garantida entre eventos diferentes do mesmo pedido. Use `order.status` e o nome do evento para decidir, não a ordem.

## Testar

No destino, clique em **Testar**. A Bluew envia na hora, uma única vez:

```json
{ "id": "test:0c6f…", "event": "webhook.test", "sent_at": "2026-12-13T14:00:00.000Z", "test": true }
```

O teste é assinado do mesmo jeito. O painel mostra o código HTTP que o seu sistema respondeu.

O registro de cada destino lista os envios, as tentativas, o código HTTP, o tempo de resposta e o início da resposta do seu servidor (até 4 KB, sem o segredo).

## Problemas comuns

| Sintoma | Causa provável |
|---|---|
| A URL não é aceita ao salvar | Não é `https://`, tem porta, é um IP ou o domínio aponta para uma rede privada. |
| O teste chega, mas as vendas não | O evento não está marcado no destino, o produto não está na lista, o destino está inativo, ou a venda foi feita em modo teste. |
| `order.paid` de vendas antigas não chegou | Destinos só recebem vendas pagas depois de criados. |
| A assinatura nunca confere | O HMAC está sendo calculado sobre o JSON já convertido e reformatado. Use o corpo bruto. Confira também espaços ou quebra de linha no segredo. |
| O envio falhou com `timeout` | O seu endpoint demorou mais de 5 segundos. Responda antes e processe em segundo plano. |
| Eventos repetidos | Comportamento esperado em reenvios. Use o `id` para ignorar duplicatas. |
