# Páginas externas do funil

Você pode hospedar a página de vendas, os upsells, os downsells e o agradecimento no seu próprio site (WordPress, Elementor, Framer, HTML puro). A Bluew continua responsável pelo checkout, pela cobrança em um clique e pelas conexões do funil. A sua página só precisa de um script e de alguns atributos `data-hc-*`.

Nenhum dado de cartão e nenhuma chave de adquirente passam pela sua página.

## Sumário

- [Antes de começar](#antes-de-começar)
- [Página de vendas](#página-de-vendas)
- [Upsell e downsell](#upsell-e-downsell)
- [Página de agradecimento](#página-de-agradecimento)
- [Botão Sair](#botão-sair)
- [Referência dos atributos](#referência-dos-atributos)
- [Checklist de lançamento](#checklist-de-lançamento)
- [Problemas comuns](#problemas-comuns)

## Antes de começar

1. No painel, abra **Funis** e selecione o produto.
2. Monte o fluxo no canvas: página de vendas, checkout, upsells, downsells e agradecimentos, com as saídas **Aceitou** e **Recusou** de cada oferta conectadas.
3. Em cada nó que vai usar uma página sua, informe a URL externa.
4. Anote o **slug do produto** e o **ID de cada etapa** (abra o nó para ver). O menu do editor tem **Documentação para IA**, um texto pronto com os IDs e as conexões do seu funil para colar num assistente de IA ou entregar a quem vai montar as páginas.
5. **Publique o funil.** Rascunhos não valem para pedidos novos.

Divulgue `https://SEU-DOMINIO/f/<slug>` para entrar pela página de vendas. `https://SEU-DOMINIO/c/<slug>` abre o checkout direto.

## Página de vendas

```html
<head>
  <script src="https://SEU-DOMINIO/funil.js"
          data-hc-product="SLUG_DO_PRODUTO"
          data-hc-stage="sales" async></script>
</head>

<a href="https://SEU-DOMINIO/c/SLUG_DO_PRODUTO" data-hc-checkout>Comprar agora</a>
```

- Use um `<a>` de verdade com o `href` do checkout: ele funciona mesmo antes de o script carregar.
- O script leva para o checkout os parâmetros de origem da URL da página (`utm_*`, `src`, `sck`, `fbclid`, `gclid`, `ttclid`, `xcod`), que depois aparecem na venda e no campo `tracking` dos [webhooks de saída](./webhooks-de-saida.md).
- Cada clique no botão é registrado nos relatórios do funil.
- Se a mesma página for usada em mais de um endereço, cadastre as URLs adicionais no nó **Página de vendas**.

## Upsell e downsell

Depois da compra principal aprovada, a Bluew manda o comprador para a página da primeira oferta com um parâmetro `hc` na URL. Ele é assinado e identifica o pedido. **Preserve o `hc` em qualquer redirecionamento**: sem ele, os botões não funcionam.

Inclua `upsell.js` uma vez na página e escolha uma das duas opções.

### Opção 1: botões prontos

```html
<div data-hc-upsell="ID_DA_ETAPA"></div>
<script src="https://SEU-DOMINIO/upsell.js" async></script>
```

A Bluew desenha o botão de aceite e o link de recusa, com os textos no idioma do produto. Opcionais no `<div>`:

| Atributo | Efeito |
|---|---|
| `data-yes="Sim, eu quero"` | Texto do botão de aceite. |
| `data-no="Não, obrigado"` | Texto do link de recusa. |
| `data-color="#18181b"` | Cor do botão, em hexadecimal. |

### Opção 2: os seus botões

```html
<button type="button" data-hc-accept="ID_DA_ETAPA">
  Sim, quero por <span data-hc-price="ID_DA_ETAPA"></span>
</button>
<button type="button" data-hc-decline="ID_DA_ETAPA">Não, obrigado</button>
<div data-hc-msg="ID_DA_ETAPA"></div>

<script src="https://SEU-DOMINIO/upsell.js" async></script>
```

- `data-hc-price` recebe o preço da oferta já formatado na moeda certa. Mostre o preço na página: o comprador precisa ver quanto vai pagar.
- `data-hc-msg` mostra os avisos (processando, recusado, autenticação). Sem ele, o script cria um ao lado do botão.
- Durante a cobrança, os botões ficam desativados para evitar clique duplo.

### O que acontece no clique

- **Aceitar:** a Bluew cobra o meio de pagamento salvo na compra principal, sem o comprador digitar nada. Se o banco pedir autenticação (3DS), ela abre na própria página. Aprovado, o comprador segue para o destino de **Aceitou**.
- **Recusar:** segue para o destino de **Recusou**.
- **Cobrança recusada:** o comprador fica na página com o aviso e pode recusar para seguir.

Cada oferta aceita vira um pedido separado, ligado ao principal, que gera o seu próprio `order.paid` nos webhooks. A cobrança em um clique depende do adquirente e do meio de pagamento usados na compra principal. O order bump é configurado no checkout, não na página de upsell.

### Mostrar os botões depois de um tempo

Para revelar os botões só depois de um trecho do vídeo de vendas, configure o momento no nó da oferta (na hora, tempo na página ou tempo do vídeo). Para esconder um bloco qualquer por alguns segundos:

```html
<div data-hc-delay="90" hidden>…conteúdo que aparece após 90 segundos…</div>
```

## Página de agradecimento

1. Cadastre a URL padrão em **Produtos → Depois da compra**. Para destinos diferentes por ramo do funil, informe a URL em cada nó **Agradecimento**.
2. O comprador chega com `?order=<id do pedido>`. Compras em modo teste também recebem `mode=test`.

Esses parâmetros são só informativos: qualquer pessoa pode abrir a URL digitando-os. **Não libere acesso pela página de agradecimento.** Use o evento `order.paid` dos [webhooks de saída](./webhooks-de-saida.md), que é assinado.

## Botão Sair

O funil pode levar quem desiste para uma URL de saída (configurada no canvas, por etapa ou como padrão).

```html
<!-- Página de agradecimento ou outra etapa que não é oferta -->
<script src="https://SEU-DOMINIO/funil.js"
        data-hc-product="SLUG_DO_PRODUTO"
        data-hc-stage="ID_DO_AGRADECIMENTO" async></script>

<a data-hc-exit href="#" hidden>Sair</a>
```

Em páginas de upsell, basta o `<a data-hc-exit href="#" hidden>` junto com o `upsell.js`. O link aparece só quando a etapa tem uma saída configurada.

## Referência dos atributos

| Atributo | Onde | Função |
|---|---|---|
| `data-hc-product` | `<script src="…/funil.js">` | Slug do produto. |
| `data-hc-stage` | `<script src="…/funil.js">` | `sales` na página de vendas ou o ID da etapa. |
| `data-hc-checkout` | `<a>` | Link para o checkout, com as UTMs preservadas. |
| `data-hc-upsell` | qualquer elemento | Recebe os botões prontos da etapa. |
| `data-hc-accept` | botão ou link | Aceita a oferta da etapa. |
| `data-hc-decline` | botão ou link | Recusa a oferta da etapa. |
| `data-hc-price` | qualquer elemento | Recebe o preço formatado da oferta. |
| `data-hc-msg` | qualquer elemento | Recebe os avisos de processamento e erro. |
| `data-hc-delay` | qualquer elemento com `hidden` | Revela o elemento após N segundos. |
| `data-hc-exit` | `<a hidden>` | Link de saída do funil. |

## Checklist de lançamento

1. Publique as páginas no seu site e cadastre as URLs nos nós do canvas.
2. Use **Verificar agora** no nó para conferir se os scripts e atributos estão no HTML público.
3. Clique no botão da página de vendas publicada e confirme que o checkout abre com as UTMs.
4. Em modo teste, faça uma compra, aceite uma oferta; em outro pedido, recuse. Confira se cada ramo chega ao destino esperado.
5. Cadastre um [webhook de saída](./webhooks-de-saida.md) para liberar acesso.
6. Troque o produto para a conta de produção do adquirente e publique o funil.

## Problemas comuns

| Sintoma | Causa provável |
|---|---|
| "Oferta indisponível." no lugar dos botões | A URL perdeu o parâmetro `hc` (um redirecionamento do construtor de páginas, por exemplo), o `hc` é de outro funil, o ID da etapa está errado ou o produto da oferta está inativo. Abra a página a partir de uma compra real ou de teste. |
| A oferta aparece, mas a cobrança falha sempre | O adquirente ou o meio de pagamento da compra principal não permite cobrança em um clique, ou a moeda da oferta é diferente da compra principal. |
| UTMs não chegam à venda | O link do botão não tem `data-hc-checkout`, ou o `funil.js` não está na página. |
| Mudanças no canvas não valem | O funil está em rascunho. Clique em **Publicar funil**. |
