# Analytics und Google Tag Manager

> 🌐 Diese Seite auf: [English](Analytics) · [Português](Analytics-pt-BR) · [Español](Analytics-es) · [Français](Analytics-fr) · **Deutsch**

Analytics in eQuantic.UI ist eine **Fähigkeit**, kein Skript, das man einklebt: Eine Seite verlangt
`IAnalytics`, so wie sie eine Kamera verlangt, und erfährt nie, wer zuhört. Das Paket
`eQuantic.UI.Gtm` ist ein INSTALLER: Ein Aufruf verdrahtet einen Google-Tag-Manager-Container mit
dieser Fähigkeit, Ende zu Ende.

*Seit **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="interface IAnalytics" src="src/eQuantic.UI.Primitives" -->

---

## Installation

```csharp
using eQuantic.UI.Gtm;

builder.Services.AddUI(options => options
    .ScanAssembly(typeof(Program).Assembly)
    .UseGtm("GTM-XXXXXXX"));
```

Dieser eine Aufruf installiert drei Dinge in die HTML-Shell:

1. **Das offizielle Container-Snippet**: dieselben Bytes, die Google dokumentiert, nur dort
   parametrisiert, wo GTM sie selbst als Schablone behandelt.
2. **Die Installer-Deklaration** (`window.__EQ_ANALYTICS__`): das, was die `IAnalytics`-Realisierung
   der Runtime armiert. Ohne Installer ist das Tracking von Bauart eine stille Nulloperation.
3. **SPA-Seitenaufrufe**: Der Client-Router kündigt jede bestätigte Navigation an (`eq:navigate`),
   und die Shell macht daraus `page_view`-Pushes, die `page_path` und `page_title` tragen, die
   eigenen Feldnamen von GA4. Den ersten Laden sieht der Container selbst; dies sind die
   Navigationen, die er nicht sehen kann.

Der Container selbst lädt, sobald der Besucher zustimmt, es sei denn, die App sagt etwas anderes:
siehe den Abschnitt zur Zustimmung weiter unten.

Die Container-Id wird **beim Start** validiert: Eine vertippte Id installiert einen Container, der
stillschweigend nichts sammelt, und das entdeckt man im leeren Bericht des nächsten Monats, früh zu
verweigern ist also das freundlichere Scheitern.

## Aus einer Seite tracken

```csharp
public override VisualNode Build(ComponentContext context)
{
    _analytics = context.GetService<IAnalytics>();
    // …
}

private async Task Submit()
{
    // …nachdem der Server ja gesagt hat:
    _analytics?.Track("sign_up");
    _analytics?.Track("purchase", new Dictionary<string, object?>
    {
        ["value"] = 42,
        ["currency"] = "EUR",
    });
}
```

`Track` ist per Kontrakt Fire-and-forget, denn Analytics darf eine Seite nie warten lassen.
Ereignisnamen sind IHR Vokabular (`sign_up`, `begin_checkout`); das Framework erfindet keinen und
stellt keinem ein Präfix voran. Auf dem Server ist derselbe Aufruf eine Nulloperation: SSR ist kein
Nutzer, und eine Seite, die beim Rendern trackte, würde ihre eigenen Crawler zählen.

## Ein Container je Anwendung, mit Absicht

Ein GTM-Container lädt in das DOKUMENT und entlädt sich nie, in einer SPA kann es also keinen
"Container je Seite" geben. Für Variation je Route sind die **eigenen Trigger** des Containers da:
Der automatische `page_view` trägt `page_path` genau dafür, dass das Marketing Tags je Route auslösen
kann, ohne dass die Anwendung sich ändert, und das ist der ganze Sinn eines Tag-Managers.

Was es gibt, ist der Fall Agentur plus Kunde: Rufen Sie `UseGtm` einmal je Container auf. Der zweite
Aufruf fügt nur sein Snippet hinzu; beide reiten auf **demselben dataLayer** (GTMs eigene Regel für
mehrere Container, beim Start erzwungen).

## Optionen

```csharp
.UseGtm("GTM-XXXXXXX", gtm =>
{
    gtm.DataLayerName = "eqData";         // wenn ein anderes Skript `dataLayer` schon besitzt
    gtm.TrackSpaPageViews = false;        // der Container nutzt stattdessen GA4s History-Trigger
    gtm.EnvironmentAuth = "auth…";        // GTM-Umgebungen (gtm_auth / gtm_preview)
    gtm.EnvironmentPreview = "env-9";
    gtm.RequireConsent = false;           // lädt den Container, ohne vorher zu fragen (Zustimmung ist die Vorgabe)
})
```

Schalten Sie `TrackSpaPageViews` aus, wenn der Container History-Änderungen selbst verfolgt, sonst
wird dieselbe Navigation zweimal gezählt.

### Einstellungen je Umgebung

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class GtmOptionsValidator" src="src/eQuantic.UI.Gtm" -->

Jede Einstellung wird auch aus der Konfiguration gelesen, also lädt ein Staging-Deployment mit demselben Build seine eigene
GTM-Umgebung:

```json
"Eq": {
  "Gtm": {
    "EnvironmentAuth": "auth…",
    "EnvironmentPreview": "env-9"
  }
}
```

`Eq:Gtm` spricht von jedem Container, und `Eq:Gtm:Containers:GTM-XXXXXXX` von diesem einen. Was `UseGtm` sagt, gilt vor
beiden. Eine halbe Umgebung, ein Data Layer ohne Namen, oder eine Umgebung, die von zwei Containern gesagt wird, hält die App
beim Start an, mit einem Fehler, der die Einstellung nennt.

## Zustimmung (DSGVO / LGPD)

> **Status: ausgeliefert in 0.2.0-preview.46.**

<!-- eq:since-pending symbol="public bool RequireConsent" src="src/eQuantic.UI.Gtm", die
     Since-Marke hinzufügen, wenn die Version mit dem Zustimmungs-Gating getaggt ist -->

Beide Regelwerke sagen dasselbe über Analytics-Cookies: **nichts wird gesetzt, bevor die Besucherin
ja sagt**, und ein "nein" wird erinnert. Drei Teile machen das wahr, ohne dass die Anwendung eine
Zeile JavaScript schreibt:

- **`IConsent`**: eine Fähigkeit wie jede andere (`context.GetService<IConsent>()`): `State` ist
  `Unknown`, `Granted` oder `Denied`; `Grant()` / `Deny()` speichern die Antwort. Im Web lebt sie in
  EINEM Cookie, `eq-consent`, ein Jahr lang, und eine Änderung wird auf dem Dokument als
  `eq:consent` angekündigt. Auf dem Server wird derselbe Cookie aus der Anfrage GELESEN, sodass das
  erste Paint einer wiederkehrenden Besucherin kein Banner enthält, und der SSR-Durchgang die Antwort
  kennt, die der Browser hält.
- **`CookieConsent(policyHref)`**: die Karte, die fragt. Nur gezeichnet, solange die Antwort
  unbekannt ist, und in dem Moment verschwunden, in dem sie gegeben wird; zwei Buttons (annehmen /
  ablehnen) und der Link zur Datenschutzerklärung, alles lokalisiert (EN, pt-BR, es) und jedes
  durch einen Knoten der App selbst überschreibbar. Es ist eine Karte, keine Ebene: Setzen Sie sie dorthin, wo die Shell sie will (ein
  `Pinned` am Fuß der Seite ist ihr üblicher Ort).
- **`UseGtm(id)`**: Der Installer bindet den Container an die Antwort. Der
  Head deklariert die `denied`-Voreinstellungen von Googles Consent Mode, und das Skript des
  Containers wird nur geholt, wenn der Cookie `granted` sagt, oder in dem Moment, in dem
  `eq:consent` es sagt. Eine Besucherin, die ablehnt oder nie antwortet, lädt **überhaupt keinen
  Tag-Manager** herunter. `Track()`-Aufrufe, die zwischenzeitlich erfolgen, liegen im dataLayer-Array,
  das der Container nachspielt, wenn die Zustimmung später kommt.

```csharp
builder.Services.AddUI(o => o.ScanAssembly(typeof(Program).Assembly)
    .UseGtm("GTM-XXXXXXX"));

// irgendwo, das jede Seite rendert, am Fuß ihrer Shell:
Pinned(CookieConsent("/privacy"))
```

Standardmäßig an: Ein einfaches `UseGtm` wartet auf die Antwort, alle Signale bis dahin `denied`, also
gehören die Karte und eine Datenschutzseite hinter dem Link dazu, denn eine Zustimmungskarte ohne
Richtlinie dahinter ist ein Versprechen, das die Seite nicht halten kann. Eine App, deren Besucher keine
Zustimmungsregel betrifft, sagt das mit `gtm.RequireConsent = false`.

Unter HTTPS liegt die Antwort in `__Host-eq-consent`, einem Cookie, das nur der eigene Host der
Seite schreiben kann; eine über HTTP ausgelieferte Seite, wie in der Entwicklung, hält sie in
`eq-consent`. Eine Ablehnung nach einer Zustimmung setzt alle Consent-Mode-Signale auf der Seite
wieder auf `denied`. Eine Zustimmung schaltet nur `analytics_storage` ein; eine App, deren Karte auch
nach Werbung fragt, nennt diese Signale: `gtm.ConsentGrants = GtmConsentSignals.All`.

### Die Texte der Karte sind Knoten

*Seit **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="VisualNode? Reject" src="src/eQuantic.UI.Components" -->

Die fünf Texte der Karte (`title`, `content`, `accept`, `reject` und `policy`) sind Parameter des Konstruktors, jeder
ein Knoten. Bleibt einer null, ist er weiter der lokalisierte Standard des SDK, die Karte ohne Argumente sagt also, was
sie immer sagte. Ein Knoten der App selbst kann einen Link im Text der Karte tragen.

```csharp
Pinned(CookieConsent("/privacy", content: Row(children: ["We use cookies. ", Link("/terms", "Terms")])))
Pinned(CookieConsent("/privacy", accept: "Allow all", reject: "Only essential"))
```

## Was absichtlich fehlt

- **Das `<noscript>`-iframe** aus Googles Installationsanweisungen. Es misst Nutzer, deren Browser
  kein JavaScript ausführen, und so ein Nutzer bekommt hier überhaupt keine Anwendung: Es gibt nichts
  zu messen.
- **Eine native Realisierung.** `IAnalytics` löst heute in einem Photon-Fenster zu einer
  Nulloperation auf; die mobilen Analytics-Brücken kommen mit der nativen Spur.

---

## Verwandt

- [Server-Integration](ServerIntegration-de): `AddUI`, die Shell, und wo `UseGtm` hängt.
- [Fähigkeiten](Capabilities-de): das Muster des Verlangens-per-Schnittstelle, dem `IAnalytics` folgt.
