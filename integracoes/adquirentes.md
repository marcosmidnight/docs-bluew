# Adquirentes

O adquirente é quem cobra o comprador. Você conecta a sua própria conta em cada um e escolhe, por produto, a ordem de uso e as regras por país. Se o cartão for recusado no primeiro, o checkout pode tentar o próximo da lista.

O número do cartão é digitado nos campos seguros de cada adquirente e nunca passa pelos servidores da Bluew.

## Sumário

- [Conectar uma conta](#conectar-uma-conta)
- [Stripe](#stripe)
- [Mercado Pago](#mercado-pago)
- [SyncPay](#syncpay)
- [Pagou](#pagou)
- [XPag](#xpag)
- [O que cada um permite](#o-que-cada-um-permite)
- [Como a Bluew confirma um pagamento](#como-a-bluew-confirma-um-pagamento)
- [Problemas comuns](#problemas-comuns)

## Conectar uma conta

1. No painel, abra **Adquirentes**, escolha o adquirente e clique em **Conectar conta**.
2. **Identificador da conta:** letras minúsculas, números e hífens (por exemplo `principal` ou `reserva`). Ele entra na URL do webhook e não pode ser trocado depois. Use identificadores diferentes para contas diferentes do mesmo adquirente.
3. **Nome da conta:** como ela aparece no painel e nos produtos.
4. Cole as credenciais pedidas (abaixo) e salve. As chaves secretas ficam criptografadas e nunca voltam para a tela: para trocar, preencha o campo de novo.
5. Em **Produtos**, escolha as contas que cada produto usa.

A URL de webhook de cada conta segue o formato:

```
https://SEU-DOMINIO/api/webhooks/<adquirente>-<identificador>
```

Por exemplo, `https://SEU-DOMINIO/api/webhooks/stripe-principal`. O painel mostra a URL pronta para copiar.

## Stripe

**Credenciais:** chave pública (`pk_live_…` ou `pk_test_…`), chave secreta (`sk_live_…` ou `sk_test_…`) e segredo do webhook (`whsec_…`).

1. Digite o identificador da conta. A Bluew mostra a **URL para cadastrar na Stripe**.
2. Na Stripe, abra **Developers → Webhooks**, crie um endpoint com essa URL e marque os eventos:

   ```
   payment_intent.succeeded
   payment_intent.payment_failed
   charge.refunded
   charge.dispute.created
   checkout.session.completed
   checkout.session.async_payment_succeeded
   customer.subscription.created
   customer.subscription.updated
   customer.subscription.deleted
   invoice.payment_succeeded
   invoice.payment_failed
   ```

3. Copie o **Signing secret** (`whsec_…`) do endpoint e cole em **Segredo do webhook** na Bluew.
4. Cole as chaves e salve.

Use chaves `test` para testar e `live` para vender. Cada modo tem o seu endpoint e o seu `whsec_` na Stripe.

## Mercado Pago

**Credenciais:** Public Key (`APP_USR-…`) e Access Token, em **Suas integrações → Credenciais** no Mercado Pago. Marque **Credenciais de teste** se forem de teste. A moeda vem do país da conta.

A Bluew informa a URL de notificação em cada pagamento, então não é preciso cadastrar o webhook manualmente. Para que a Bluew confira a assinatura das notificações, copie a **assinatura secreta** em **Suas integrações → Webhooks** e cole em **Assinatura secreta do webhook** (opcional, recomendado).

Aceita cartão (com 3DS) e Pix.

## SyncPay

**Credenciais:** Client ID e Client Secret. Opcional: chave pública do cartão (`pk_live_…`).

- Ao salvar, a Bluew testa as credenciais e **cadastra o webhook na SyncPay sozinha**. Se aparecer o aviso de que o webhook não foi cadastrado, salve de novo.
- Sem a chave pública, a conta recebe só Pix.
- Para cartão, peça à SyncPay o iFrame de pagamento e cadastre o domínio da sua Bluew em **Developer API → Chave pública**.

Recebe em BRL.

## Pagou

**Credenciais:** chave pública (`pk_live_…`), chave secreta da API e as moedas habilitadas na conta. Opcional: **Security Token do webhook**.

A Bluew informa a URL de notificação em cada transação. Com o Security Token preenchido, a assinatura `X-Pagou-Signature` de cada notificação é conferida. Chaves de sandbox usam o ambiente de testes da Pagou.

## XPag

**Credenciais:** Client ID e Client Secret. Opcional: segredo de assinatura alternativo, se a XPag assinar os webhooks com um segredo diferente do Client Secret.

A Bluew informa a URL de webhook em cada cobrança e confere a assinatura `X-Webhook-Signature`. As moedas disponíveis vêm do saldo da conta. Atende meios locais da América Latina, como SPEI e OXXO no México.

## O que cada um permite

| Adquirente | Upsell em um clique | Observação |
|---|---|---|
| Stripe | sim | 3DS resolvido no navegador quando o banco pede. Assinaturas. |
| Pagou | sim | |
| Mercado Pago | não | Cobrar de novo um cartão salvo exige o CVV. |
| SyncPay | não | O token do cartão é de uso único. |
| XPag | não | Meios locais sem cartão salvo. |

Num funil com upsell, use na compra principal um adquirente com upsell em um clique. Com os outros, as ofertas aparecem, mas o aceite não consegue cobrar.

## Como a Bluew confirma um pagamento

1. O checkout cria o pedido com o valor calculado no servidor (o navegador não define o preço).
2. O adquirente cobra.
3. A Bluew confirma de duas formas, e vale a que chegar primeiro: consultando o adquirente direto, logo após a cobrança, e pelo webhook do adquirente.
4. Todo webhook é conferido: assinatura, valor, moeda, ambiente (teste ou produção) e referência do pagamento. Eventos repetidos são ignorados.
5. Aprovado, o pedido vira `paid` e a Bluew dispara os [webhooks de saída](./webhooks-de-saida.md), os e-mails e o funil.

Reembolsos e chargebacks feitos no painel do adquirente chegam pelo webhook e viram `order.refunded` e `order.chargeback`.

## Problemas comuns

| Sintoma | Causa provável |
|---|---|
| Pagamento aprovado na Stripe, pedido pendente na Bluew | Endpoint não cadastrado, evento `payment_intent.succeeded` não marcado, ou `whsec_` de outro endpoint (ou do outro modo, test/live). |
| Reembolso feito no adquirente não aparece | Na Stripe, falta o evento `charge.refunded`. Nos demais, confira se a conta conectada é a mesma que reembolsou. |
| Webhook do Mercado Pago recusado | A assinatura secreta colada não é a da aplicação que gerou as credenciais. Remova-a ou cole a correta. |
| SyncPay só oferece Pix | Falta a chave pública do cartão, ou o domínio não está cadastrado na SyncPay. |
| Resposta `payment mismatch` no registro de webhooks do adquirente | O pagamento recebido não confere com o pedido (valor, moeda ou ambiente). É uma proteção: a cobrança não é aceita para aquele pedido. |
