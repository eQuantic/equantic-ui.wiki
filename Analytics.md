# Analytics & Google Tag Manager

> 🌐 This page in: **English** · [Português](Analytics-pt-BR) · [Español](Analytics-es) · [Français](Analytics-fr) · [Deutsch](Analytics-de)

Analytics in eQuantic.UI is a **capability**, not a script you paste: a page asks for `IAnalytics`
the way it asks for a camera, and never learns who is listening. The `eQuantic.UI.Gtm` package is
an INSTALLER: one call wires a Google Tag Manager container to that capability, end to end.

*Since **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="interface IAnalytics" src="src/eQuantic.UI.Primitives" -->

---

## Install

```csharp
using eQuantic.UI.Gtm;

builder.Services.AddUI(options => options
    .ScanAssembly(typeof(Program).Assembly)
    .UseGtm("GTM-XXXXXXX"));
```

That one call installs three things into the HTML shell:

1. **The official container snippet**: the same bytes Google documents, parameterized only where
   GTM itself templates them.
2. **The installer declaration** (`window.__EQ_ANALYTICS__`): what arms the runtime's `IAnalytics`
   realization. Without an installer, tracking is a silent no-op by design.
3. **SPA page views**: the client router announces every committed navigation
   (`eq:navigate`), and the shell turns it into `page_view` pushes carrying `page_path` and
   `page_title`, GA4's own field names. The container sees the initial load by itself; these are
   the navigations it cannot see.

The container itself loads once the visitor consents, unless the app says otherwise: see the consent
section below.

The container id is validated **at startup**: a typo'd id installs a container that silently
collects nothing, and that is discovered in next month's empty report, so refusing early is the
kinder failure.

## Tracking from a page

```csharp
public override VisualNode Build(ComponentContext context)
{
    _analytics = context.GetService<IAnalytics>();
    // …
}

private async Task Submit()
{
    // …after the server said yes:
    _analytics?.Track("sign_up");
    _analytics?.Track("purchase", new Dictionary<string, object?>
    {
        ["value"] = 42,
        ["currency"] = "EUR",
    });
}
```

`Track` is fire-and-forget by contract, because analytics must never make a page wait. Event names are
YOUR vocabulary (`sign_up`, `begin_checkout`); the framework never invents or prefixes any. On the
server the same call is a no-op: SSR is not a user, and a page that tracked during rendering would
count its own crawlers.

## One container per app, on purpose

A GTM container loads into the DOCUMENT and never unloads, so in a SPA a "per-page container"
cannot exist. Per-route variation is what the container's **own triggers** are for: the automatic
`page_view` carries `page_path` precisely so marketing can fire tags per route without the app
changing, which is the entire point of a tag manager.

What does exist is the agency-plus-client case: call `UseGtm` once per container. The second call
adds only its snippet; both ride the **same dataLayer** (GTM's own multi-container rule, enforced
at startup).

## Options

```csharp
.UseGtm("GTM-XXXXXXX", gtm =>
{
    gtm.DataLayerName = "eqData";         // when another script already owns `dataLayer`
    gtm.TrackSpaPageViews = false;        // container uses GA4's history trigger instead
    gtm.EnvironmentAuth = "auth…";        // GTM environments (gtm_auth / gtm_preview)
    gtm.EnvironmentPreview = "env-9";
    gtm.RequireConsent = false;           // load the container without asking first (consent is the default)
})
```

Turn `TrackSpaPageViews` off when the container tracks history changes itself, or the same
navigation counts twice.

### Settings per environment

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class GtmOptionsValidator" src="src/eQuantic.UI.Gtm" -->

Every setting is read from the configuration too, so a staging deployment loads its own GTM environment with the
same build:

```json
"Eq": {
  "Gtm": {
    "EnvironmentAuth": "auth…",
    "EnvironmentPreview": "env-9"
  }
}
```

`Eq:Gtm` speaks of every container, and `Eq:Gtm:Containers:GTM-XXXXXXX` of that one. What `UseGtm` says stands over both.
Half of an environment, a data layer with no name, or one environment said of two containers stops the app at start,
with an error that names the setting.

## Consent (GDPR / LGPD)

> **Status: shipped in 0.2.0-preview.46.**

<!-- eq:since-pending symbol="public bool RequireConsent" src="src/eQuantic.UI.Gtm", add the Since
     mark when the release containing consent gating is tagged -->

Both regulations say the same thing about analytics cookies: **nothing is set until the visitor
says yes**, and a "no" is remembered. Three pieces make that true without the app writing a line
of JavaScript:

- **`IConsent`**: a capability like any other (`context.GetService<IConsent>()`): `State` is
  `Unknown`, `Granted` or `Denied`; `Grant()` / `Deny()` store the answer. On the web it lives in
  ONE cookie, `eq-consent`, for a year, and a change is announced on the document as `eq:consent`.
  On the server the same cookie is READ from the request, so a returning visitor's first paint has
  no banner in it, and the SSR pass knows the answer the browser holds.
- **`CookieConsent(policyHref)`**: the card that asks. Drawn only while the answer is unknown,
  gone the moment it is given; two buttons (accept / decline) and the privacy-policy link, all
  localized (EN, pt-BR, es) and each overridable with a node of your own. It is a card, not a layer: put it where the shell
  wants it (a `Pinned` at the bottom of the page is the usual home).
- **`UseGtm(id)`**: the installer gates the container on the answer.
  The head declares Google Consent Mode defaults of `denied`, and the container script is fetched
  only when the cookie says `granted`, or the moment `eq:consent` says so. A visitor who declines
  or never answers downloads **no tag manager at all**. `Track()` calls made in the meantime sit in
  the dataLayer array, which the container replays if consent arrives later.

```csharp
builder.Services.AddUI(o => o.ScanAssembly(typeof(Program).Assembly)
    .UseGtm("GTM-XXXXXXX"));

// somewhere every page renders, at the bottom of its shell:
Pinned(CookieConsent("/privacy"))
```

On by default: a plain `UseGtm` waits for the answer, every signal `denied` until then, so the card
and a policy page behind the link belong with it, because a consent card without a policy behind it is
a promise the site cannot keep. An app whose visitors no consent rule covers says so with
`gtm.RequireConsent = false`.

Over HTTPS the answer is kept in `__Host-eq-consent`, a cookie only the page's own host can write;
a page served over HTTP, as in development, keeps it in `eq-consent`. A decline after an accept turns
every Consent Mode signal back to `denied` on the page. An accept turns on `analytics_storage` alone; an
app whose card asks for advertising too names those signals:
`gtm.ConsentGrants = GtmConsentSignals.All`.

### The card's texts are nodes

*Since **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="VisualNode? Reject" src="src/eQuantic.UI.Components" -->

The card's five texts (`title`, `content`, `accept`, `reject` and `policy`) are constructor parameters, each a node.
Left null, each is still the SDK's localized default, so the card with no arguments says what it always said. A node of
the app's own can carry a link in the card's text.

```csharp
Pinned(CookieConsent("/privacy", content: Row(children: ["We use cookies. ", Link("/terms", "Terms")])))
Pinned(CookieConsent("/privacy", accept: "Allow all", reject: "Only essential"))
```

## What is deliberately absent

- **The `<noscript>` iframe** from Google's install instructions. It measures users whose browsers
  run no JavaScript, and such a user gets no app at all here: there is nothing to measure.
- **A native realization.** `IAnalytics` resolves to a no-op in a Photon window today; the mobile
  analytics bridges join with the native track.

---

## Related

- [Server Integration](ServerIntegration): `AddUI`, the shell, and where `UseGtm` hangs.
- [Capabilities](Capabilities): the ask-by-interface pattern `IAnalytics` follows.
