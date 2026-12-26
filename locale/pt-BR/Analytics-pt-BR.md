# Analytics e Google Tag Manager

> 🌐 Esta página em: [English](Analytics) · **Português** · [Español](Analytics-es) · [Français](Analytics-fr) · [Deutsch](Analytics-de)

Analytics no eQuantic.UI é uma **capacidade**, não um script colado: a página pede `IAnalytics`
como pede uma câmera, e nunca fica sabendo quem está ouvindo. O pacote `eQuantic.UI.Gtm` é um
INSTALADOR: uma chamada liga um contêiner do Google Tag Manager a essa capacidade, de ponta a
ponta.

*Desde **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="interface IAnalytics" src="src/eQuantic.UI.Primitives" -->

---

## Instalar

```csharp
using eQuantic.UI.Gtm;

builder.Services.AddUI(options => options
    .ScanAssembly(typeof(Program).Assembly)
    .UseGtm("GTM-XXXXXXX"));
```

Essa chamada instala três coisas no shell HTML:

1. **O snippet oficial do contêiner**: os mesmos bytes que o Google documenta, parametrizados só
   onde o próprio GTM os parametriza.
2. **A declaração do instalador** (`window.__EQ_ANALYTICS__`): o que arma a realização de
   `IAnalytics` do runtime. Sem instalador, rastrear é um no-op silencioso, de propósito.
3. **Page views de SPA**: o router do cliente anuncia toda navegação consumada (`eq:navigate`), e
   o shell transforma isso em pushes de `page_view` com `page_path` e `page_title`, os nomes de
   campo do próprio GA4. O contêiner vê o load inicial sozinho; estas são as navegações que ele
   não consegue ver.

O contêiner em si carrega quando o visitante consente, a não ser que o app diga outra coisa: veja a
seção de consentimento abaixo.

O id do contêiner é validado **na inicialização**: um id com erro de digitação instala um contêiner
que coleta nada em silêncio, e isso se descobre no relatório vazio do mês seguinte... recusar cedo
é a falha mais gentil.

## Rastrear de uma página

```csharp
public override VisualNode Build(ComponentContext context)
{
    _analytics = context.GetService<IAnalytics>();
    // …
}

private async Task Submit()
{
    // …depois que o servidor disse sim:
    _analytics?.Track("sign_up");
    _analytics?.Track("purchase", new Dictionary<string, object?>
    {
        ["value"] = 42,
        ["currency"] = "EUR",
    });
}
```

`Track` é dispara-e-esquece por contrato: analytics nunca pode fazer uma página esperar. Os nomes
de evento são o SEU vocabulário (`sign_up`, `begin_checkout`); o framework nunca inventa nem
prefixa nenhum. No servidor a mesma chamada é no-op: SSR não é um usuário, e uma página que
rastreasse durante a renderização contaria os próprios crawlers.

## Um contêiner por app, de propósito

Um contêiner GTM carrega no DOCUMENTO e nunca descarrega, e num SPA "contêiner por página" não tem
como existir. Variação por rota é para o que os **triggers do próprio contêiner** servem: o
`page_view` automático carrega `page_path` exatamente para o marketing disparar tags por rota sem
o app mudar... que é o ponto inteiro de um tag manager.

O que existe é o caso agência-mais-cliente: chame `UseGtm` uma vez por contêiner. A segunda chamada
adiciona só o snippet dela; os dois andam no **mesmo dataLayer** (a regra multi-contêiner do
próprio GTM, imposta na inicialização).

## Opções

```csharp
.UseGtm("GTM-XXXXXXX", gtm =>
{
    gtm.DataLayerName = "eqData";         // quando outro script já é dono de `dataLayer`
    gtm.TrackSpaPageViews = false;        // o contêiner usa o trigger de histórico do GA4
    gtm.EnvironmentAuth = "auth…";        // ambientes GTM (gtm_auth / gtm_preview)
    gtm.EnvironmentPreview = "env-9";
    gtm.RequireConsent = false;           // carrega o contêiner sem perguntar antes (o consentimento é o padrão)
})
```

Desligue `TrackSpaPageViews` quando o contêiner rastreia mudanças de histórico sozinho, senão a
mesma navegação conta duas vezes.

### Configurações por ambiente

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class GtmOptionsValidator" src="src/eQuantic.UI.Gtm" -->

Cada configuração também é lida da configuração do app, então uma implantação de staging carrega o seu próprio
ambiente do GTM com o mesmo build:

```json
"Eq": {
  "Gtm": {
    "EnvironmentAuth": "auth…",
    "EnvironmentPreview": "env-9"
  }
}
```

`Eq:Gtm` fala de todos os contêineres, e `Eq:Gtm:Containers:GTM-XXXXXXX` daquele. O que o `UseGtm` diz vale sobre os
dois. Metade de um ambiente, um data layer sem nome, ou um ambiente dito de dois contêineres para o app na partida, com
um erro que nomeia a configuração.

## Consentimento (GDPR / LGPD)

> **Estado: saiu na 0.2.0-preview.46.**

<!-- eq:since-pending symbol="public bool RequireConsent" src="src/eQuantic.UI.Gtm", adicionar a
     marca Since quando a release com o gate de consentimento for tagueada -->

As duas regulações dizem a mesma coisa sobre cookies de analytics: **nada é gravado até o visitante
dizer sim**, e um "não" é lembrado. Três peças tornam isso verdade sem o app escrever uma linha de
JavaScript:

- **`IConsent`**: uma capacidade como qualquer outra (`context.GetService<IConsent>()`): `State` é
  `Unknown`, `Granted` ou `Denied`; `Grant()` / `Deny()` guardam a resposta. Na web vive num ÚNICO
  cookie, `eq-consent`, por um ano, e uma mudança é anunciada no documento como `eq:consent`. No
  servidor o mesmo cookie é LIDO do request, então a primeira pintura de quem já respondeu não tem
  banner nenhum, e o SSR sabe a resposta que o navegador guarda.
- **`CookieConsent(policyHref)`**: o cartão que pergunta. Desenhado só enquanto a resposta é
  desconhecida, some no momento em que ela é dada; dois botões (aceitar / recusar) e o link da
  política de privacidade, tudo localizado (EN, pt-BR, es) e cada peça substituível por um nó do próprio app. É um cartão,
  não uma camada: coloque onde o shell quiser (um `Pinned` no fim da página é o lugar usual).
- **`UseGtm(id)`**: o instalador condiciona o contêiner à resposta. O
  head declara os padrões do Google Consent Mode como `denied`, e o script do contêiner só é
  baixado quando o cookie diz `granted`, ou no instante em que o `eq:consent` disser. Quem recusa ou
  nunca responde **não baixa tag manager nenhum**. Chamadas `Track()` feitas nesse meio-tempo ficam
  no array do dataLayer, que o contêiner reproduz se o consentimento chegar depois.

```csharp
builder.Services.AddUI(o => o.ScanAssembly(typeof(Program).Assembly)
    .UseGtm("GTM-XXXXXXX"));

// em algum lugar que toda página renderiza, no fim do shell:
Pinned(CookieConsent("/privacy"))
```

Ligado por padrão: um `UseGtm` simples espera a resposta, com todos os sinais `denied` até lá, então o
card e uma página de política por trás do link vêm junto, porque um card de consentimento sem política
por trás é uma promessa que o site não consegue cumprir. Um app cujos visitantes nenhuma regra de
consentimento cobre diz isso com `gtm.RequireConsent = false`.

Em HTTPS a resposta fica em `__Host-eq-consent`, um cookie que só o host da própria página consegue
escrever; uma página servida em HTTP, como no desenvolvimento, a guarda em `eq-consent`. Uma recusa
depois de um aceite devolve todos os sinais do Consent Mode a `denied` na página. Um aceite liga só o
`analytics_storage`; um app cujo card pede publicidade também nomeia esses sinais:
`gtm.ConsentGrants = GtmConsentSignals.All`.

### Os textos do cartão são nós

*Desde **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="VisualNode? Reject" src="src/eQuantic.UI.Components" -->

Os cinco textos do cartão (`title`, `content`, `accept`, `reject` e `policy`) são parâmetros do construtor, cada um um
nó. Deixado nulo, cada um continua sendo o padrão localizado do SDK, então o cartão sem argumentos diz o que sempre
disse. Um nó do próprio app pode levar um link no texto do cartão.

```csharp
Pinned(CookieConsent("/privacy", content: Row(children: ["We use cookies. ", Link("/terms", "Terms")])))
Pinned(CookieConsent("/privacy", accept: "Allow all", reject: "Only essential"))
```

## O que está ausente de propósito

- **O iframe `<noscript>`** das instruções do Google. Ele mede usuários cujo browser não roda
  JavaScript, e esse usuário aqui não recebe app nenhum: não há nada para medir.
- **Realização nativa.** `IAnalytics` resolve para no-op numa janela Photon hoje; os bridges de
  analytics móveis entram com a trilha nativa.

---

## Relacionados

- [Integração com o servidor](ServerIntegration-pt-BR): `AddUI`, o shell, e onde o `UseGtm` se
  pendura.
- [Capacidades](Capabilities-pt-BR): o padrão pedir-por-interface que `IAnalytics` segue.
