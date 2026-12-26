# Server-Integration

> 🌐 Diese Seite auf: [English](ServerIntegration) · [Português](ServerIntegration-pt-BR) · [Español](ServerIntegration-es) · [Français](ServerIntegration-fr) · **Deutsch**

eQuantic.UI fügt sich über eine fluente API in ASP.NET Core ein, für die Registrierung von Diensten, die Konfiguration von Middleware und die Anpassung der HTML-Shell.

## Schnellstart

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddUI(options =>
{
    options.ScanAssembly(typeof(Program).Assembly)
           .UseTheme(PhotonTheme.Instance)  // Write-once-Theme
           .UseChartJs()               // Diagramme
           .UseApexCharts()            // Diagramme
           .ConfigureHtmlShell(shell =>
           {
               shell.Title = "My App";
               shell.HtmlClass = "dark";
               shell.AddHeadTag(HtmlTag.Meta("theme-color", "#3b82f6"));
           });
});

var app = builder.Build();

app.UseStaticFiles();
app.MapUI();                           // SPA-Routing und Paket-Endpunkte

app.Run();
```

## AddUI

`AddUI()` ist der Haupteinstiegspunkt, der alle Kerndienste registriert:

```csharp
builder.Services.AddUI(options => { ... });
```

**Was es registriert:**

- `UIOptions` (Singleton) - Die Konfiguration
- `IServerActionRegistry` - Durchsucht Assemblys nach `[ServerAction]`-Methoden
- `IServerActionAuthorizationService` - Autorisierung für die Server Actions
- `IAppTheme` - Das gewählte Write-once-Theme (`UseTheme(...)`; PhotonTheme als Vorgabe, siehe [DesignSystem](DesignSystem-de))
- `IComponentAssetProvider<T>` - Automatisch aus den Assemblys gescannt (siehe [Assets](Assets-de))
- `IThemeController` - Die Hand für hell/dunkel während des SSR (`UseInitialThemeMode(...)`); die des Browsers übernimmt bei der Hydration
- `IServerEvents` - Eine Fähigkeit, die sich nie verbindet, während der Server rendert; `UseServerEvents(...)` fügt die Endpunkte hinzu, die die Verbindung einer Seite nutzt (siehe [Server-Ereignisse](ServerEvents-de))

### AddUI darf mehrfach aufgerufen werden

*Seit **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="RunServiceRegistrations" src="src/eQuantic.UI.Server" -->

Eine Bibliothek darf `AddUI` mit einer eigenen Lambda aufrufen (etwa um ihre eigenen Assemblies zu scannen), und die App ebenso. Jeder Aufruf findet das `UIOptions`, das ein früherer Aufruf registriert hat, und führt seine Lambda auf diesem einen Objekt aus, sodass die Seiten der App und jeder Bibliothek, die Topics, die Origins und die Einstellungen EINE Konfiguration sind. Ein zweiter Aufruf registriert keine zweite Registry, keinen zweiten Header-Filter, keine zweite Richtlinie und keinen zweiten Decorator, und die einmal registrierten Dienste lesen die Konfiguration, wenn sie zum ersten Mal aufgelöst werden, nie wenn der Aufruf lief, der sie registriert hat.

Die eigene Registrierung der App gewinnt: eine vor `AddUI` bleibt bestehen, und eine danach ersetzt die des SDK.

```csharp
builder.Services.AddUI(options => options.ScanAssembly(typeof(Program).Assembly));
builder.Services.AddPartnerPages();   // eine Bibliothek, die AddUI(o => o.ScanAssembly(ihre eigene Assembly)) aufruft
```

## UIOptions

Fluente Konfigurations-API für das UI-Framework.

### Wie jede Option geschrieben wird

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class UISwitches" src="src/eQuantic.UI.Server" -->

Die Form einer Option sagt, was sie ist, also steht eine, die du noch nicht kennst, dort, wo du sie suchen würdest:

| Was du sagst | Wie es geschrieben wird |
| --- | --- |
| an oder aus | eine Eigenschaft: `options.PoweredByHeader = false` |
| eine Funktion, und wie sie sich verhält | `Use…`: `options.UseTheme(…)`, `options.UseUploads(…)` |
| eins mehr in einer Liste | `Add…`, oder `Allow…` für eine Erlaubnis: `options.AllowServerActionOrigins(…)` |
| die Einstellungen einer Sache | `Configure…`: `options.ConfigureHtmlShell(shell => …)` |

Das sind die Schalter:

| Schalter | Vorgabe | Was er einschaltet |
| --- | --- | --- |
| `ServerRendering` | `true` | der Server rendert jede Seite, bevor er sie sendet |
| `HotReload` | ohne Wert | das Speichern einer Datei baut die Seite im Browser neu; ohne Wert ist es in Development und unter `dotnet watch` an |
| `PoweredByHeader` | `true` | der Header `x-powered-by` |
| `LinkedShellStylesheet` | `false` | das Stylesheet ist nach der ersten Seite ein Link |

Was je Umgebung wechselt, braucht keinen Code. Jeder Schalter wird aus dem Abschnitt `Eq:UI` der Konfiguration gelesen,
also sagt ihn ein Deployment in seinen `appsettings`, oder in einer Umgebungsvariable (`Eq__UI__PoweredByHeader=false`):

```json
"Eq": {
  "UI": {
    "PoweredByHeader": false,
    "LinkedShellStylesheet": true
  }
}
```

Was `Program.cs` sagt, gilt vor der Konfiguration. Das Cookie des Themes (`Eq:ThemeCookie`), Google Tag Manager
([`Eq:Gtm`](Analytics-de#einstellungen-je-umgebung)) und der Bildoptimierer
([`Eq:Images`](Image-de#einstellungen-je-umgebung)) haben je einen Abschnitt, und ein Wert, den eine Einstellung nicht
annehmen kann, hält die App beim Start an, mit einem Fehler, der ihren Schlüssel nennt.

### ScanAssembly

Durchsucht eine Assembly nach `[Page]`-Komponenten, `[ServerAction]`-Methoden und Implementierungen von `IComponentAssetProvider<T>`.

```csharp
options.ScanAssembly(typeof(Program).Assembly);
```

Es können mehrere Assemblys durchsucht werden:

```csharp
options.ScanAssembly(typeof(Program).Assembly)
       .ScanAssembly(typeof(SharedComponents).Assembly);
```

### Das Rendern auf dem Server

*Seit **0.2.0-preview.1***  <!-- eq:since 0.2.0-preview.1 symbol="WithSsr" -->

Der Server rendert jede Seite, bevor er sie sendet, also erhalten ein Besucher und eine Suchmaschine den Text und das
Markup der Seite selbst, und der Browser übernimmt von dort.

#### Eine Seite dem Browser überlassen

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="bool ServerRendering" src="src/eQuantic.UI.Server" -->

Eine Seite, oder die ganze App, kann dem Browser überlassen werden:

```csharp
[Page("/interactive", ServerRendering = false)]   // diese Seite
public class InteractivePage : StatefulComponent { }
```

```csharp
options.ServerRendering = false;                  // jede Seite
```

Bis ihr Modul eingehängt ist, zeigt eine solche Seite den Ladehinweis des SDK, vom Stylesheet des
Themes zentriert, und antwortet mit 200: die `/500`-Seite der App antwortet nur für eine Seite,
deren Server-Rendering gescheitert ist.

### UseInitialThemeMode

*Seit **0.2.0-preview.11***  <!-- eq:since 0.2.0-preview.11 symbol="ThemeCookie.Resolve" -->

Der helle oder dunkle Modus, in dem eine Seite ausgeliefert wird, und das ist, was der Browser malt,
bevor irgendein JavaScript läuft. Ohne ihn zu setzen, folgt die Seite dem System der Person.

```csharp
options.UseInitialThemeMode(ThemeMode.Dark);
```

Es ist eine VORGABE, kein fester Wert: ein Besucher, der das Theme umgeschaltet hat, trägt ein Cookie
(`eq-theme`), und das gewinnt. Der eigene Controller des Browsers schreibt es aus `document.cookie`,
was nichts kostet und je Umschaltung keinen Umweg braucht, und der Server liest es, was der ganze
Grund ist, warum es ein Cookie und nicht `localStorage` ist: die Anforderung ist nicht „sich erinnern“,
sondern **es dem Server sagen**. Sich in `localStorage` zu erinnern funktioniert einwandfrei und der
Server sieht kein Wort davon, also käme die Seite im Vorgabemodus an und würde bei der Hydration
korrigiert, und das ist das Aufblitzen, das dies entfernt.

Ein nicht erkannter Cookie-Wert wird ignoriert statt geglaubt: er ist vom Nutzer gelieferter Text.

### Ein Modus je Anfrage

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="UseInitialThemeMode(Func<" src="src/eQuantic.UI.Server" -->

Eine App, die den Modus an einem eigenen Ort hält, im Profil der angemeldeten Person oder in einem
Header, beantwortet ihn je Anfrage, und null folgt dem System:

```csharp
options.UseInitialThemeMode(http => http.User.FindFirst("theme")?.Value switch
{
    "dark" => ThemeMode.Dark,
    "light" => ThemeMode.Light,
    _ => null,
});
```

Die Farben der Seite und ihre Komponenten lesen diese eine Antwort: Eine Komponente, die
[den Modus zeigt](DesignSystem-de#eine-komponente-zeigt-den-modus), liest sie als `context.AppMode`.

Ein Besucher, der den Modus an sein System zurückgibt (`Apply(null)`), wird im Cookie als `system` gemerkt, und das
gewinnt gegen diese Antwort, wie es ein gewählter Modus tut.

**Einen Modus auf dem Server anzuwenden tut nichts.** Eine Komponente, die einen Umschalter anbietet,
nimmt `IThemeController` über ihren Konstruktor und bekommt auch auf dem Server einen, wo `Apply`
wirkungslos ist: Es gibt keine Seite auf einem Bildschirm, die umzuschalten wäre, und der Controller ist
ein **Singleton**, also ginge ein darin gehaltener Modus an den nächsten Besucher. Der Modus einer Anfrage
hat eine einzige Quelle, das Cookie des Besuchers und danach `UseInitialThemeMode`, und eine Komponente
liest ihn aus ihrem Kontext. Im Browser setzt der Controller das `color-scheme` der Seite, schreibt das
Cookie, und der Umschalter wird neu gebaut, wo immer er steht.

### Das Theme-Cookie ist konfigurierbar, auch aus

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="ConfigureThemeCookie(" src="src/eQuantic.UI.Server" -->

```csharp
options.ConfigureThemeCookie(cookie =>
{
    cookie.Name = "acme-theme";   // umbenennen
    cookie.Days = 30;             // verkürzen
});

options.ConfigureThemeCookie(cookie => cookie.Enabled = false);   // niemals eines schreiben
```

Dieselben drei, `Enabled`, `Name` und `Days`, werden aus `Eq:ThemeCookie` gelesen.

Es ist EINE Einstellung, weil beide Hälften übereinstimmen müssen: der Controller des Browsers
schreibt dieses Cookie und der Server liest es. Konfiguriere sie getrennt und sie laufen auseinander,
woraufhin der Server einen Namen liest, den niemand schreibt: die Persistenz hört auf zu funktionieren,
während jeder Teil davon weiterhin richtig aussieht. Die Einstellung geht genau deswegen in der eigenen
Konfiguration der Seite zum Browser hinüber.

Lohnt sich umzubenennen, wenn zwei eQuantic-Apps eine Domain teilen und nicht das Theme der anderen
erben sollen, oder wenn eine Website schon eine Cookie-Konvention hat.

**Aus, und die Einwilligung.** Ob ein Präferenz-Cookie unter der DSGVO oder der LGPD
eine Einwilligung braucht, hängt von deiner Rechtsordnung und deiner eigenen Einschätzung ab. Das
Framework entscheidet das nicht für dich, es gibt dir den Schalter. Mit ihm aus wird nichts geschrieben
und die Umschaltung funktioniert weiterhin: der Modus gilt für die Seite vor dem Besucher, er überlebt
sie nur nicht, also beginnt jeder Besuch bei `UseInitialThemeMode` oder beim Betriebssystem.

Beachte die Grenze: der Schalter gehört der **App**, nicht dem Besucher. Eine App, die in dem Moment zu speichern
beginnen will, in dem ein Besucher ein Banner annimmt, braucht ihre eigene Hand am Schreiben: das
Framework bietet noch keinen Einwilligungs-Haken zur Laufzeit.

### AddAssetProvider\<T\>

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="AddAssetProvider<" src="src/eQuantic.UI.Server" -->

Registriert ausdrücklich eine Implementierung von `IComponentAssetProvider<T>`. Nützlich für Anbieter aus externen Assemblys, die `ScanAssembly` nicht abdeckt.

```csharp
options.AddAssetProvider<ChartJsAssetProvider>();
```

Siehe [Assets](Assets-de) für die Einzelheiten des Asset-Anbieter-Systems.

### ConfigureHtmlShell

Konfiguriert die HTML-Vorlage, die alle Seiten umhüllt. Das Aussehen des Dokuments steht nicht hier:
es gehört dem Theme (siehe [DesignSystem](DesignSystem-de#das-dokument-gehört-dem-theme)), und den
Viewport und die Icons der App schreiben die Vorlage und das SDK selbst.

```csharp
options.ConfigureHtmlShell(shell =>
{
    shell.Title = "My App";
    shell.ConfigureMetadata(seo => seo.Description("Was die App ist, für eine Suchmaschine und einen geteilten Link"));
});
```

#### Mit den Diensten der App

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="Action<IServiceProvider, HtmlShellOptions" src="src/eQuantic.UI.Server" -->

Die Shell wird konfiguriert, sobald die Dienste der App bestehen. Was nur ein Dienst weiß, wird aus ihnen gelesen, die
zuerst übergeben werden:

```csharp
options.ConfigureHtmlShell((services, shell) =>
    shell.Title = services.GetRequiredService<IOptions<Brand>>().Value.Name);
```

### UseLayout: ein Rahmen um jede Seite

*Seit **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="UseLayout" src="src/eQuantic.UI.Server" -->

Der Rahmen einer App (eine Seitenleiste, eine Werkzeugleiste) wird EINMAL deklariert, als Layout, in
dem jede Seite gerendert wird. Es bleibt montiert, während der Leser von Seite zu Seite wechselt: Das
Layout behält seine Instanz und seinen Zustand, und nur die Seite wird darunter ersetzt, wobei die
alte geht, bevor die neue ankommt. Eine auf einer Seite geöffnete Seitenleiste ist auf der nächsten
noch offen.

```csharp
builder.Services.AddUI(options => options
    .ScanAssembly(typeof(Program).Assembly)
    .UseLayout<ConsoleLayout>());

public sealed class ConsoleLayout(VisualNode body) : StatefulComponent
{
    private bool _navOpen;

    public override VisualNode Build(ComponentContext context) =>
        Column(children: [
            Button(_navOpen ? "Close menu" : "Menu", Variant.Secondary,
                onPressed: () => SetState(() => _navOpen = !_navOpen)),
            Text($"You are at {Navigator.Of(context).Location}", TypeRole.Label),
            body,
        ]);
}
```

Ein Layout ist eine Komponente mit einem öffentlichen Konstruktor, der die Seite erhält,
`VisualNode body`, und sie dort platziert, wo sie hingehört. `UseLayout` lehnt einen Typ ohne diesen
Konstruktor beim Aufruf ab und nennt ihn. `Navigator.Of(context).Location` ist der Pfad der angezeigten
Seite, so wie die App ihn schreibt (`/charts`, nie `/pt-BR/charts`), und so markiert das Layout sein
aktives Ziel, indem es ihn mit den hrefs vergleicht, die es geschrieben hat. Der Server rendert jede
Seite im selben Layout, sodass der erste Ladevorgang vollständig ankommt. *Wie löst Flutter das?*
go_routers `ShellRoute`, und in .NET Blazors `DefaultLayout`.

### Der Herkunfts-Header

*Seit **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="class PoweredByHeader" src="src/eQuantic.UI.Server" -->

Jede Antwort, die die App sendet (Seiten, Server Actions, statische Bundles, selbst die 404), trägt
`x-powered-by: eQuantic.UI`. Es installiert sich selbst: `AddUI` registriert einen Startfilter, also
erwähnt es keine Program.cs. Der Wert ist der Name allein (eine Version in einem Antwort-Header ist ein
Geschenk an Schwachstellenscanner), und er überschreibt nie ein `x-powered-by`, das etwas anderes schon
gesetzt hat.

#### Ihn ausschalten

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="bool PoweredByHeader" src="src/eQuantic.UI.Server" -->

Eine App, deren Härtungsliste jedes `x-powered-by` überhaupt beanstandet, schaltet ihn aus, hier oder in `Eq:UI`:

```csharp
options.PoweredByHeader = false;
```

### UseContentSecurityPolicy

```csharp
options.UseContentSecurityPolicy(csp => csp
    .AllowConnectionsTo("https://api.example.com")      // die API Ihres Codes auf einer anderen Domain
    .AllowFramingBy("https://partner.example.com"));    // eine Website, die Ihre Seiten einbetten darf
```

Schaltet auf jeder Seite eine strikte Content-Security-Policy ein. Scripts werden über die Nonce der
Anfrage zugelassen, die die Shell auf jedes Script stempelt, das sie schreibt, und über
`'strict-dynamic'`, das zulässt, was diese Scripts laden: Sie listen nie einen Script-Host. Plugins und
eine geänderte Basis-URL werden abgelehnt, und nur Ihr eigener Ursprung darf eine Seite einbetten.
Verbindungen gehen zu Ihrem eigenen Ursprung, zu dem, was Ihre Integrationen brauchen (`UseGtm`
deklariert die Google-Hosts selbst), und zu dem, was Sie hier angeben. Keine Methode nimmt einen
Policy-String.

Was je Umgebung variiert, wird aus der Konfiguration gelesen:

```json
"Eq": {
  "ContentSecurityPolicy": {
    "ReportOnly": true,
    "ReportUri": "/csp-reports",
    "ConnectSources": [ "wss://*.live.example.com" ]
  }
}
```

`ReportOnly` schreibt `Content-Security-Policy-Report-Only`, das meldet, was die Policy ablehnen würde,
und nichts ablehnt: der Weg, sie an einer laufenden App zu erproben. Eine Quelle, die nicht
`scheme://host[:port][/path]` ist (ein Host darf mit `*.` beginnen), verhindert den Start der App.
Unter `dotnet watch`, dessen eigenes Script keine Nonce zulässt, wird die Policy als Report-Only
geschrieben, und das Startprotokoll nennt die Policy, die sie schreibt. Sie bringt
`X-Content-Type-Options: nosniff` und `Referrer-Policy: strict-origin-when-cross-origin` auf jede
Antwort. Styles werden über dieselbe Nonce zugelassen, auf den Style-Elementen und Stylesheet-Links der Shell
und auf denen, die die Runtime erzeugt, und ein `style`-Attribut über `style-src-attr`, da es keine
Nonce tragen und kein Script ausführen kann.

### ConfigureCompression

*Seit **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="ConfigureCompression(" src="src/eQuantic.UI.Server" -->

Antworten gehen komprimiert hinaus, mit Brotli oder Gzip, je nachdem, was der Browser akzeptiert, ohne eine Zeile in
`Program.cs`, außer einer Antwort, die ein Geheimnis des Besuchers enthalten kann:

- was jeder Besucher gleich erhält (die Runtime, die Module, die Styles, SVG, wasm), wird immer komprimiert;
- was einem Besucher antwortet (das HTML einer Seite, das JSON einer Action, XML, reiner Text), wird komprimiert, wenn
  die Anfrage keine Anmeldedaten trägt, und geht sonst unverändert hinaus.

Eine Anfrage trägt Anmeldedaten, wenn sie einen `Authorization`-Header, ein Client-Zertifikat, einen angemeldeten
Benutzer oder ein Cookie hat, von dem das SDK nicht weiß, dass es kein Geheimnis enthält. Das ist, was ein Browser von
sich aus anhängt, also alles, was die Seite einer anderen Website den Browser eines Besuchers senden lassen kann und
selbst nicht senden könnte. Eine komprimierte Antwort, die ein Geheimnis neben einem Text enthält, den diese Website
gewählt hat, verrät das Geheimnis über ihre Länge (BREACH). Die Antwort auf eine Anfrage ohne Anmeldedaten ist, was
jeder bekäme, also verrät ihre Länge nichts. Ein Crawler und ein nicht angemeldeter Besucher erhalten jede Seite
komprimiert, und ein angemeldeter Besucher erhält sie wie bisher.

Die Cookies, von denen bekannt ist, dass sie kein Geheimnis enthalten, sind die des SDK selbst (das Theme, die Dichte,
die Einwilligung, das Stylesheet der Shell, die Kultur, die `CultureSwitcher` schreibt, und das Einwilligungs-Cookie von
ASP.NET Core) und die von Google, die `UseGtm` deklariert. Ein eigenes Cookie, das kein Geheimnis enthält, etwa die
Variante eines A/B-Tests oder die Id eines anderen Analytics-Tags, wird in einer Zeile deklariert:

```csharp
builder.Services.AddUI(options => options
    .ConfigureCompression(compression => compression.AllowCookies("ab-variant", "_hj*")));
```

Ein Name, der auf `*` endet, deckt jedes Cookie ab, das mit dem Rest des Namens beginnt. Ein Name, der Anmeldedaten
abdecken könnte (das Authentifizierungs-Cookie, die Session, Antiforgery oder eine Familie so breit wie `*`, etwa `_*` oder `__Host-*`), wird beim Start abgelehnt.
Ein Cookie, das niemand deklariert hat, zählt als Anmeldedaten, also kostet eine fehlende Deklaration Bytes, nie ein
Geheimnis.

Eine App, die Besucher nach ihrer Netzwerkadresse zulässt, etwa ein Intranet ohne Anmeldung, antwortet nach etwas, das
keine Anfrage zeigt, und lässt deshalb jede Antwort unverändert:

```csharp
builder.Services.AddUI(options => options.ConfigureCompression(compression => compression.AssetsOnly()));
```

Die Regel gilt, was auch immer die App sonst mit der Kompression von ASP.NET Core macht: `AddResponseCompression` vor
oder nach `AddUI`, erweiterte `ResponseCompressionOptions.MimeTypes` oder ein eigener Provider komprimieren nie die
Antwort eines angemeldeten Besuchers. Sie liest die Anfrage, nie ihr Schema, also ist sie hinter einem Proxy, der TLS beendet, dieselbe.

## HtmlShellOptions

| Mitglied | Beschreibung |
| --- | --- |
| `Title` | Der `<title>` der Seite |
| `HtmlClass` | Klasse am `<html>`-Element |
| `ConfigureMetadata(seo => …)` | Was jede Seite von sich sagt, solange sie nichts anderes sagt, ihre Beschreibung eingeschlossen |
| `AddStyles(string)` | Eigenes CSS der App, nach dem Stylesheet des Themes (Notausgang) |
| `AddHeadTag(HtmlTag)` | Ein Head-Element, als Daten |

### Was der `<head>` enthält

*Seit **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="AddStyles(string css)" src="src/eQuantic.UI.Server" -->

Der `<head>` einer Seite enthält, in dieser Reihenfolge:

1. **Das Stylesheet der Shell**, in das Dokument geschrieben (siehe unten), das enthält:
   - **die Invarianten des Frameworks**, strukturell: `#app` ist ein bestimmter Rahmen (`height: 100dvh;
     display: grid`, sein Kind mit `min-height: 100%`), das Web-Spiegelbild des nativen Fensters. Eine
     APP-Seite (Wurzel mit `Height = Fill`) bekommt genau einen Viewport und scrollt innen; eine
     DOKUMENT-Seite (Wurzel mit automatischer Höhe) läuft über den Rahmen hinaus und der Body scrollt,
     wie er es immer tat;
   - **das Stylesheet des Themes**: seine Tokens, die Klassen, die die Komponenten nennen, und das
     Dokument, das es zeichnet (Fläche, Text, Schriften, Auswahl, Platzhalter, Scrollleisten). Jede
     Seite wird von ihm gezeichnet, dem von Photon, wenn die App kein Theme gewählt hat.
2. **Das eigene CSS der App**, aus `AddStyles`, in der Reihenfolge, in der es hinzugefügt wurde.
3. **Die Head-Tags der App.**

Wenn die App die Richtlinie einschaltet (`UseContentSecurityPolicy`), trägt jedes `<script>` und jedes
`<style>`, das die Shell schreibt, im Head und unter der Seite, die Nonce der Anfrage: 128 zufällige
Bits, einmal pro Anfrage erzeugt, damit die Richtlinie die Elemente des SDK selbst zulässt und sonst
nichts. Deshalb ist ein Head-Tag ein `HtmlTag` und nie Markup: Die Shell rendert es für jede Anfrage
und stempelt es, wenn es ein Script oder ein Style ist. Ohne Richtlinie liest niemand eine Nonce, und
es wird keine geschrieben.

`AddStyles` ist der Notausgang für das, was ein Theme noch nicht sagen kann. Jeder Aufruf hängt an, und
das CSS kommt nach dem des SDK. Eine Regel der App gewinnt also jeden Gleichstand und kann die des SDK
nie aus Versehen wegwischen. Nichts ersetzt den Block des SDK: die Regeln des Dokuments gehören dem
Theme, für eine App bleibt also nichts zu ersetzen.

### Die Daten eines Themes sind eine eigene Datei

*Seit **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class ShellResources" src="src/eQuantic.UI.Server" -->

Die Daten eines Themes, das die Runtime nicht schon mitbringt, werden nicht in jedes Dokument
geschrieben. Sie sind eine Datei, die nach dem Hash ihres Textes benannt ist,
`/_equantic/shell/<hash>.js`: Der Browser lädt sie einmal, komprimiert, und behält sie für jede Seite,
die er besucht, da sie sich unter diesem Namen nie ändert. Das Theme von Photon, das die Runtime
mitbringt, überträgt keine Daten, ob die App es gewählt hat oder nicht. Das Dokument selbst antwortet
einem Besucher und geht nur für eine Anfrage komprimiert hinaus, die keine Anmeldedaten trägt
([ConfigureCompression](#configurecompression)), also bleibt darin, was nur die Seite hat (ihr Markup, ihre
atomaren Klassen, ihr Zustand und ihre Texte), und das Stylesheet der Shell. Ein verlinktes
Stylesheet würde das erste Zeichnen aufhalten, bis es ankommt, einen Roundtrip nach dem des
Dokuments, also trägt jede Seite es und zeichnet, ohne auf etwas zu warten.

### Das Stylesheet als Link, nach der ersten Seite

*Seit **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="UseLinkedShellStylesheet()" src="src/eQuantic.UI.Server" -->

Eine App, deren Besucher viele Dokumente öffnen, kann das Stylesheet stattdessen auf jeder Seite nach
der ersten verlinken.

Die erste Seite, die ein Browser öffnet, trägt das Stylesheet weiterhin. Ist diese Seite gelesen,
lädt er die Datei des Stylesheets, `/_equantic/shell/<hash>.css`, ohne auf sie zu warten, und behält
ein Cookie `eq-shell`, das sie benennt. Jede spätere Seite verlinkt die Datei, und der Cache des
Browsers beantwortet sie. Was das bringt und was es kostet:

- es spart die Bytes des Stylesheets, etwa 15 KB mit dem Theme von Photon, in jedem Dokument nach
  dem ersten;
- es setzt ein funktionales Cookie, das die Datei benennt und nichts über den Besucher, und das eine
  App womöglich in ihrer Datenschutzerklärung angeben muss. Unter einer Cookie-Einwilligungsrichtlinie
  (`UseCookiePolicy`) ohne erteilte Einwilligung wird nichts geschrieben, und jede Seite trägt das
  Stylesheet;
- das Dokument variiert mit diesem Cookie, also muss ein CDN, das Dokumente zwischenspeichert, sie
  danach variieren.

#### Es einschalten

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="bool LinkedShellStylesheet" src="src/eQuantic.UI.Server" -->

Es ist ein Schalter, hier oder in `Eq:UI`:

```csharp
builder.Services.AddUI(options => options.LinkedShellStylesheet = true);
```

## MapPage: eine Route, neben jedem anderen Endpunkt deklariert

*Seit **0.2.0-preview.13***  <!-- eq:since 0.2.0-preview.13 symbol="public static IEndpointRouteBuilder MapPage<TPage>" -->

```csharp
app.MapPage<HomePage>("/");
app.MapPage<DocPage>("/docs/{slug}", title: "Docs");
```

Das Attribut `[Page("/route")]` bleibt, und für eine Seite, deren Route Teil davon ist, was sie IST
(eine 404, ein Login), bleibt es die bessere Antwort. `MapPage<T>` ist für den Rest: Routen, die eine
App an einer Stelle lesen will, Routen, die sich zwischen Hosts unterscheiden, eine Seite, die an einem
Pfad hängt, den ihre eigene Datei nicht zu kennen braucht. Es ist außerdem der **einzige** Weg, eine
Seite aus einer Assembly zu routen, die dir nicht gehört.

Deklariere sie dort, wo jeder andere Endpunkt deklariert wird, vor `app.Run()`. Die Route registriert
sich an allen drei Stellen, an denen eine Route existieren muss (der Endpunkttabelle, dem Seitenindex
des SSR und der Tabelle des Clients für die SPA-Navigation), sodass nichts weiter unten die zwei Wege
unterscheiden kann, eine Route zu deklarieren. Eine Route, die sich nur halb registriert, ist schlimmer
als keine: die Seite liefert, und dann lädt der erste clientseitige Link auf sie das ganze Dokument
ohne sichtbaren Grund neu.

Ein Typ, der keine Komponente ist, wirft beim Start und benennt sich selbst, statt bei der ersten
Anfrage an eine Route, die niemand bedienen kann.

### Zwei Seiten mit einem Namen

*Seit **0.2.0-preview.60***  <!-- eq:since 0.2.0-preview.60 symbol="Task<ServerRenderResult> RenderPageAsync(Type pageType" src="src/eQuantic.UI.Server" -->

Eine Route rendert ihre Seite über den TYP der Seite, wie die Route auch deklariert wurde, also
antworten zwei Seiten eines Namens in zwei Namensräumen jede an ihrer eigenen Route: das `Dashboard`
der App und eines, das eine Bibliothek routet, etwa. Der Server hielt seine Seiten unter ihrem
einfachen Namen, und die zuletzt registrierte Seite antwortete an beiden Routen, ohne Fehler.
Innerhalb eines Projekts lehnt der Build weiterhin zwei Typen eines Namens ab (EQ1005), da jeder zu
einem nach ihm benannten Modul wird.

## Eine Seite antwortet auf HEAD, wie sie auf GET antwortet

*Seit **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="MapGetAndHead" src="src/eQuantic.UI.Server" -->

Jede Seitenroute, ein `[Page]` oder ein `MapPage<T>`, und die Module unter `/_equantic/` antworten auf
ein HEAD, wie sie auf ein GET antworten: derselbe Status und dieselben Header, und kein Körper
(RFC 9110, Abschnitt 9.3.2), also liest ein Verfügbarkeitsmonitor, ein Linkprüfer oder ein Crawler,
der mit HEAD fragt, eine Seite so, wie sie ist.

## Eine Seite wird aus den Diensten der ANFRAGE gebaut

*Seit **0.2.0-preview.13***  <!-- eq:since 0.2.0-preview.13 symbol="CreateComponentInstance(Type componentType, IServiceProvider services)" -->

```csharp
builder.Services.AddScoped<IOrders, Orders>();   // ein DbContext, eine Arbeitseinheit, der aktuelle Tenant

public sealed class OrdersPage(IOrders orders) : StatelessComponent { … }
```

Seiten und Server Actions werden aus `context.RequestServices` konstruiert, nie aus dem
Wurzelcontainer der Anwendung: .NET weigert sich von Entwurf wegen, einen Scoped-Dienst aus der Wurzel
herauszugeben, weil ein dort aufgelöster Scoped-Dienst die Anfrage überlebt und danach von jeder
späteren geteilt wird.

Am meisten zählt das auf dem Weg der Server Actions, denn genau dort leben die Scoped-Dinge.

> Unsichtbar, bis der Container zum Prüfen aufgefordert wird: ein mit den Vorgabeoptionen gebauter
> Container gibt Scoped-Dienste völlig vergnügt aus der Wurzel heraus, und ASP.NET Core validiert nur
> in Development.

Eine Seite, deren eigener Konstruktor wirft, sagt es, mit der Ausnahme, die es erklärt.

## Middleware

### Der Endpunkt der Server Actions

*Seit **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class ServerActionsEndpoint" src="src/eQuantic.UI.Server" -->

`MapUI` mappt den Endpunkt der Server Actions, `POST /api/_equantic/actions`, der die RPC-Aufrufe aus dem Browser beantwortet. Die App schreibt keinen weiteren Aufruf dafür.

```csharp
app.MapUI();
```

- **Anonym für die Autorisierungs-Middleware, entschieden von der Regel des SDK.** Der Endpunkt trägt `AllowAnonymous`, daher entscheidet das `UseAuthorization` von ASP.NET Core nie über eine Action. Das SDK entscheidet, für jede einzelne, mit derselben Regel wie zuvor: das `[Authorize]` einer Methode schließt das `[AllowAnonymous]` ihrer Komponente, und die Fallback-Policy der App gilt für eine Action, die keine Anforderung nennt.
- **Er läuft nach der gesamten Pipeline der App.** `UseAuthentication`, `UseAuthorization`, `UseRequestLocalization` und jede andere Middleware der App laufen vor einer Action, wo immer sie stehen, vor oder nach `MapUI`: der Endpoint läuft nach der gesamten Pipeline.
- **Ein `GET` auf die Adresse** beantwortet der Fallback-Endpunkt, da der Endpunkt nur `POST` annimmt.

Server Actions sind mit `[ServerAction]` markierte Methoden, die auf der Serverseite laufen und Ergebnisse an den Client zurückgeben:

```csharp
[ServerAction]
public async Task<List<Todo>> LoadTodos()
{
    using var db = new AppDbContext();
    return await db.Todos.ToListAsync();
}
```

#### Validierung, bevor eine Action läuft

Bevor die Action läuft, validiert der Endpunkt jedes Argument, das er deserialisiert hat, mit den DataAnnotations von .NET: die Attribute des Parameters selbst, jedes Attribut und `IValidatableObject` eines Modells und, rekursiv, jede Eigenschaft, die ein Modell hält, und jedes Element einer Sammlung. Ein Modell ist ein Typ der Assemblies, aus denen eine Action eines erhalten darf (die gescannten Assemblies und [denen, die die App nennt](#ein-typ-aus-einer-anderen-assembly)), und ein Zyklus im Graphen beendet den Durchlauf.

```csharp
public sealed class Patient
{
    [Required] public string Name { get; set; } = "";
    public Address Address { get; set; } = new();
}

public sealed class Address
{
    [Required, RegularExpression(@"^\d{5}$")] public string PostalCode { get; set; } = "";
}

[ServerAction]
public Task Save(Patient patient, [Range(1, 100)] int page) => _patients.Save(patient);
```

Ein Fehler wird durch seinen Pfad ab dem Argument geschlüsselt, wie `Microsoft.Extensions.Validation` sie schlüsselt: `Name`, `Address.PostalCode`, `Items[0].Name`. Ein skalares oder ein Sammlungsargument wird durch den Namen des Parameters geschlüsselt (`page`, `items[0].Name`), und ein `IValidatableObject`-Ergebnis, das kein Mitglied nennt, durch den Pfad des Objekts, an der Wurzel leer.

Eine Ablehnung ist `400` mit `application/problem+json`, dem `HttpValidationProblemDetails` von .NET selbst, und die Action läuft nicht. Ein gültiger Aufruf wird wie bisher beantwortet:

```json
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "One or more validation errors occurred.",
  "status": 400,
  "errors": {
    "Name": ["The Name field is required."],
    "Address.PostalCode": ["The field PostalCode must match the regular expression '^\\d{5}$'."],
    "page": ["The field page must be between 1 and 100."]
  }
}
```

- **Kultur.** Eine Meldung wird in der Kultur der Anfrage geschrieben, die die der Seite ist: die Runtime nennt sie bei jedem Aufruf. .NET liefert seine eigenen DataAnnotations-Meldungen nur auf Englisch. `ErrorMessageResourceType` und `ErrorMessageResourceName` eines Attributs, die resx der App, lösen in der Kultur der Seite auf.
- **Im Browser** wirft der Aufruf `ServerValidationException` (Namespace `eQuantic.UI.Primitives`): `Message` ist der Titel des Problems und `Errors` eine `IReadOnlyList<FieldError>`, ein Eintrag je Meldung. Ein C#-`catch` um den Aufruf fängt sie, und jeder andere Fehler wirft wie bisher. Ein Formular zeigt die Ablehnung von selbst auf seinen Feldern: siehe [Forms](Forms-de).
- **Es gibt kein Abschalten.** Eine Action, die ein ungültiges Modell annehmen muss, einen halb ausgefüllten Entwurf, nimmt einen Typ ohne die Attribute.

```csharp
try { await Save(patient, page); }
catch (ServerValidationException refusal)
{
    foreach (var error in refusal.Errors) Console.WriteLine($"{error.Field}: {error.Message}");
}
```

#### Ein Typ aus einer anderen Assembly

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="AllowServerActionTypesFrom(" src="src/eQuantic.UI.Server" -->

Eine Action nimmt die Typen der Assemblys an, die die App durchsucht. Die Assembly jedes anderen Typs, den eine Action
annimmt, wird genannt:

```csharp
options.AllowServerActionTypesFrom(typeof(OrderLine).Assembly);
```

### MapUI

Bildet das SPA-Routing ab: jede `[Page]`-Route bekommt einen Endpunkt, und ein Rückfall liefert die
HTML-Shell für alles andere.

```csharp
app.MapUI();
```

Auf dem Client ist die Navigation ein vollständiger SPA-Router: Navigation ohne Neuladen, typisierte
Routenparameter, bleibendes Layout durch Abgleich bei der Navigation, Wächter, Prefetch und
Wiederherstellung der Scrollposition, von Ende zu Ende durch die Playwright-Suite geprüft.

Der Rückfall antwortet auf eine unbekannte Route mit einem **echten HTTP 404**, nie mit einer 200, die
nur so aussieht, sodass Crawler und Monitore die Wahrheit erfahren. Was mit diesem Status rendert:

- **Die eigene 404-Seite der App, wenn eine deklariert ist.** Route eine gewöhnliche
  Write-once-Seite auf `"/404"` und sie wird die Nicht-gefunden-Seite: per SSR gerendert und für jede
  unbekannte URL auf dem Client montiert, mit dem Theme der App, in das eigene Bundle der App
  transpiliert wie jede Seite:

  ```csharp
  [Page("/404", Title = "Not found | My App")]
  public sealed class NotFoundScreen : StatelessComponent
  {
      public override VisualNode Build(ComponentContext context) => /* jede beliebige Seite */;
  }
  ```

  Eine auf `"/500"` geroutete Seite registriert sich genauso: in der Produktion rendert diese Seite
  mit Status 500, wenn das SSR der angefragten Seite scheitert. Eine dem Browser überlassene Seite
  ist nicht gescheitert und wird nie durch sie ersetzt.

- **Sonst eine gestaltete eingebaute.** Die Laufzeit malt eine minimale, Theme-bewusste
  Nicht-gefunden-Seite (Tokens über `var(--eq-color-*)`, Rückfall auf hell/dunkel des Betriebssystems,
  wenn die App kein Theme gewählt hat). Derselbe gemeinsame Renderer trägt die Startfehlerseite und den
  Willkommensbildschirm ohne Seiten, und keine davon hängt davon ab, dass irgendein Stylesheet
  existiert.

Direkt zu `/404` zu gehen trifft eine abgebildete Seite und antwortet 200; nur der Rückfall spricht
404.

### RegisterServices / RegisterEndpoints

Die Nahtstelle, über die ein PAKET die App erweitert, und so sind `UseChartJs()` und Verwandte gebaut,
nicht etwas, das eine App normalerweise aufruft:

```csharp
options.RegisterServices(services => services.AddSingleton<IMyThing, MyThing>());
options.RegisterEndpoints(endpoints => endpoints.MapGet("/_mine/thing.js", …));
```

Das erste läuft innerhalb von `AddUI()`, das zweite innerhalb von `MapUI()`, also liefert ein Paket
eine Erweiterungsmethode und eine App gewinnt aus einer einzigen Zeile sowohl seine Dienste als auch
seine Routen.

### Styling und Icons brauchen keine Registrierung

Es gibt kein `UseTailwind()` und kein `UseLucideIcons()`, und den Grund lohnt es zu kennen statt zu
erraten:

- **Styling** ist eine Engine: typisiertes C#, auf dedupliziert atomare Klassen gesenkt,
  beschrieben in [Styling](Styling-de). Nichts wird registriert und kein Utility-Stylesheet wird
  geholt. Welches externe CSS du mitbringst, ist die Sache deines eigenen Builds.
- **Icons** sind Kataloge, keine Anbieter: du benennst die Glyphe (`Icon(LucideIcons.Search)`) und der
  Compiler bindet genau diese ein. Es gibt kein Register, dem etwas hinzuzufügen wäre, und keinen
  Namen, der zur Laufzeit aufzulösen wäre. Siehe [Icons](Icons-de).

### UseServerEvents

*Seit **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="UseServerEvents" src="src/eQuantic.UI.Server" -->

Lässt eine Komponente hören, was der Server auf ein typisiertes Topic veröffentlicht, über eine
Verbindung je Seite, und sagt, wer welches Topic hören darf. `MapUI()` bildet die Endpunkte ab. Siehe
[Server-Ereignisse](ServerEvents-de).

```csharp
builder.Services.AddUI(options =>
{
    options.UseServerEvents(events => events
        .Topic("prices", rule => rule.AllowAnonymous())
        .Topic("room:{roomId}", rule => rule.RequireAuthorization("RoomMember")));
});
```

### UseChartJs / UseApexCharts

Schaltet die Dienste und die CDN-Skript-Endpunkte für die Diagrammbibliotheken ein.

```csharp
builder.Services.AddUI(options =>
{
    options.UseChartJs()
           .UseApexCharts();
});
```

## Hot Reload (Web)

An in Development, und unter `dotnet watch` in jeder Umgebung außer Production; `options.HotReload` auf
`true` oder `false` gesetzt entscheidet stattdessen. Ein Lauf unter `dotnet watch` ohne Startprofil ist
ein Lauf in Production, und Production überträgt Neuübersetzungen nur, wenn die App `HotReload = true`
sagt: so mit `ASPNETCORE_ENVIRONMENT=Development` starten, oder es sagen. Der Server beobachtet die `*.cs`
der App, übergibt jedes Speichern einem eqc, das er laufen lässt, und sagt jedem verbundenen Browser, er
solle über SSE aktualisieren
(`/_equantic/hmr`). Eine Seite hört genau dann, wenn ihr Server streamt: der Server sagt es in der
Konfiguration der Seite. Die Zeit vom Speichern bis zum Frame, der die Änderung zeichnet, wird in
jedem Pull Request gemessen (`scripts/measure-edit-to-view.cs`).

Der Stream ist die einzige Quelle für das Neuladen der Seite, und jedes Speichern lädt die Seite einmal
neu. `dotnet watch` injiziert in jede Seite, die es ausliefert, ein eigenes Refresh-Skript, das die
Seite neu laden würde, sobald der Server die Änderung bekäme, mit den Modulen von davor: solange der Stream
läuft, sagt die Seite diesem Skript, dass sie schon vergeben ist, und das Skript verbindet sich nicht.

Verhalten, die den Kreis verlässlich machen:

- Ein durch Hot Reload ausgelöstes Neuladen **HYDRIERT** das Markup des Servers, wenn der Server die
  Änderung hat, was `dotnet watch` zum gewöhnlichen Fall macht: es wendet jedes Speichern auf den
  laufenden Server an, und der Rebuild meldet sich, sobald diese Änderung angekommen ist, bis zu fünf
  Sekunden nach dem Speichern. Wenn keine Änderung den Server erreicht (außerhalb von `dotnet watch`,
  oder ein Speichern, das nichts ändert, was .NET kompiliert), **MONTIERT** die Seite stattdessen und
  rendert auf der Clientseite mit dem neuen Code, denn das Übernehmen des Markups von vor der Änderung
  würde die alten Pixel zeigen.
- Die Seite behält ihren Zustand: die Felder, die ihr C# deklariert, gehen über das Neuladen hinüber
  und erreichen die neue Seite, nachdem sie hydriert hat, als eine Änderung, die ihr nächstes Rendern
  zeichnet, oder bevor sie baut, wenn sie montiert, jedes genau als der Typ, der es in jeder Tiefe war (ein
  `long` in einer Liste, die Schlüssel und Werte eines Wörterbuchs, ein `Point`, die eigenen Speicher
  eines Records), so wiederaufgebaut, wie der Zustand des Servers es wird, und nur in ein Feld, das die
  neue Seite noch gleich typisiert. Die Nutzlast des Servers für die Seite schreibt nie über ein Feld,
  das das Neuladen entschieden hat. Ein Feld, das die Änderung entfernt hat, bleibt zurück, und eines,
  das sie hinzugefügt hat, behält seinen Initialisierer. Ebenso ein Feld, das das Neuladen nicht genau
  zurückgeben kann: eines, das ein NaN oder eine negative Null hält, ein Controller oder ein Dienst,
  ein sortiertes Wörterbuch, eine Liste eigener Records der App, oder ein Typ, den die Änderung
  geändert hat. Eine Seite, die vorlädt, deklariert dem Browser die Typen ihrer Felder; auf jeder
  anderen Seite geht ein `long`, ein Datum, ein Wörterbuch oder ein Record nur dort in ein Feld
  hinüber, dessen Initialisierer leer oder null ist, wo die Seite es deklariert, da nichts anderes
  sagt, dass der geänderte Code es noch erwartet.
- Der Stream nennt bei jeder Verbindung den Lauf des Servers, und eine Seite, die sich mit einem
  anderen Lauf neu verbindet, lädt neu: ein Neustart, den `dotnet watch` nach einer Änderung macht, die
  Hot Reload nicht anwenden kann, erreicht jeden offenen Tab.
- Ein Rebuild, der nicht kompiliert, sendet seine Fehler, die das Entwicklungs-Overlay über der Seite
  zeigt. Die Seite führt weiter den Code aus, den sie hat, und das nächste Speichern, das kompiliert,
  lädt sie neu.
- Eine Änderung an einer Datei im eigenen `wwwroot` der App lädt die Seite ebenfalls neu, die sie
  hydriert, wie es das Skript von `dotnet watch` täte. Die Ausgabe von eqc meldet der Rebuild, der sie schrieb.
- Der SSE-Kanal sendet alle 20 s einen `: ping`-Kommentar, damit Proxys, die bei Untätigkeit kappen,
  und Kestrel die geparkte Anfrage am Leben halten; die eigene Wiederverbindung des `EventSource` des
  Browsers kümmert sich um vorübergehende Abbrüche.
- Für ein Speichern läuft kein MSBuild. Der Server fragt das MSBuild des Projekts einmal, während die
  App startet, wie eqc zu starten ist, mit der Antwortdatei, die der Build schreibt, und lässt dieses
  eqc laufen: jedes Speichern ist eine Kompilierung, die es in einer Zeile beantwortet, aus der
  Kompilierung des Projekts, die es zwischen den Speicherungen behält, mit den Dateien, die ein
  Speichern geändert hat, darin ersetzt. Eine hinzugefügte oder entfernte Datei oder eine geänderte
  Referenz lädt die Kompilierung neu. Ein Speichern, das nur Code innerhalb von Methodenrümpfen ändert,
  kompiliert nur die geänderten Dateien neu und die Dateien, deren Kompilierung sie gelesen hat, und
  übernimmt jede andere Datei so, wie es sie kompiliert hat: die Änderung eines Bildschirms kompiliert
  diesen Bildschirm. Ein Speichern, das eine Deklaration ändert (eine Signatur, eine Konstante, ein
  Attribut), kompiliert jede Datei. Der Server besitzt den Prozess:
  eqc endet mit dem Server, eine Kompilierung über ihrem Limit beendet es, und das nächste Speichern
  startet es neu, wie nachdem eqc gestorben ist. Ein Speichern, das nicht kompiliert, zeigt seine
  Fehler im Overlay, und das nächste kompiliert erneut, ohne dass etwas neu startet. Die Projektdatei
  gehört nicht zu dem, was ein Speichern ändert: `dotnet watch` startet die App neu, wenn sie sich
  ändert.
- Der Neubau protokolliert seine Dauer.
- eqc schreibt seine Ausgabe an Ort und Stelle, ein Modul, eine Map oder einen Katalog nur, wenn sich
  sein Text geändert hat, und entfernt selbst, was es nicht mehr erzeugt, erst nachdem es den Rest
  geschrieben hat und nach dem, was die Kompilierung erzeugt hat, nie nach der Zeit einer Datei, und `wwwroot/_equantic` ist als Build-Ausgabe deklariert
  (`DefaultItemExcludes`), was `dotnet watch` ignoriert: ein Neubau lässt die Seite weder ohne ihre
  Module, noch fügt er eine Datei hinzu, an der `dotnet watch` stehen bliebe.
- Die App zu stoppen stoppt einen noch laufenden Neubau und beendet jeden Stream, also lässt ein
  Neustart (der, den `dotnet watch` nach einer Änderung macht, die Hot Reload nicht anwenden kann)
  eqc weder neben dem nächsten Build schreibend zurück, noch wartet er auf einen offenen Tab.

Reichweite: diese Kette aktualisiert den CLIENT, während das eigene C# des Servers (Server Actions,
SSR-Körper) die geladene Assembly ausführt. Für Änderungen auf der Serverseite laufe unter
`dotnet watch run`: das Hot Reload von .NET flickt den laufenden Server im Prozess, und diese Kette
behandelt weiterhin die Client-Hälfte.

## Die Fehlerüberlagerung: ein C#-Stapel, weil der Entwickler C# geschrieben hat

Ein nicht gefangener Fehler in der Entwicklung öffnet das Fenster im Stil von Next.js (Meldung,
Coderahmen, Aufrufstapel), nur ist der Stapel, den es zeigt, **C#**: `Screens/PaymentsPage.cs:441`,
mit den fehlerhaften Zeilen der C#-Datei gerendert und hervorgehoben. Ein minifizierter JS-Stapel ist
Lärm aus einer Maschine, die der Entwickler nie kennenlernen wollte.

Wie es funktioniert: die eigene `.js.map` des Bundles, die ein Debug-Build schreibt, landet im C#:
Datei, Zeile und der Quelltext selbst, in die Karte eingebettet. Bun bildet das JavaScript nur bis zum
TS-Zwischenstand ab, also setzt eqc diese Karte mit seiner eigenen `.ts.map` (TypeScript zu C#)
zusammen, während es baut, in C#, ohne dass etwas installiert ist. Eine Karte, die eqc nicht
zusammensetzen konnte, bleibt so, wie bun sie geschrieben hat, und führt zum Zwischenstand, und eqc
meldet sie im Build-Protokoll; für diesen Fall macht der Browser einen zweiten Sprung über die
`.ts.map` neben dem Zwischenstand, in der Entwicklung unter `/_equantic/src-map/{name}` ausgeliefert
und in der Produktion mit 404. Ein Rahmen, der nirgendwohin abbildet, bleibt als `(js)` beschriftet,
und einer, der nur den Zwischenstand erreicht, behält seine TypeScript-Antwort, denn eine wahre Aussage
darüber, wo das Abbilden aufhörte, ist besser als eine geratene C#-Zeile.

Die Genauigkeit ist auf ANWEISUNGS-Ebene: der Rahmen landet auf der C#-Anweisung, die geworfen oder
aufgerufen hat, der Block einer Lambda eingeschlossen (siehe [Debugging](Debug-de) für das, was noch
auf die umgebende Anweisung abbildet).

## Rendern auf der Serverseite (SSR)

*Seit **0.2.0-preview.1***  <!-- eq:since 0.2.0-preview.1 symbol="interface IServerPrefetch" -->

Wenn SSR eingeschaltet ist, tut das Framework Folgendes:

1. Findet die zur Route passende `[Page]`-Komponente
2. Erzeugt die Instanz der Komponente (mit Unterstützung der Abhängigkeitsinjektion)
3. Sammelt die Asset-Abhängigkeiten (siehe [Assets](Assets-de))
4. Sammelt die SEO-Metadaten (siehe unten)
5. Rendert den Komponentenbaum zu HTML
6. Serialisiert den Zustand für die Hydration auf der Clientseite
7. Liefert die vollständige HTML-Seite

### Serverdaten beim ersten Rendern (`IServerPrefetch`)

Eine Seite deklariert die Daten, die sie braucht, die SSR-Kette **wartet darauf, bevor sie den Baum
baut**, und die Werte reisen zum Browser, damit die Hydration genau das sieht, was der Server gerendert
hat. Das Markup trägt echte Zahlen für Crawler, und der Client lässt nie einen leeren Zustand in einen
gefüllten aufblitzen.

```csharp
public sealed class HomePage : StatelessComponent, IServerPrefetch
{
    private PackageStats _stats = PackageStats.Empty;

    [ServerOnly]
    public async Task PrefetchAsync(IServiceProvider services, CancellationToken cancellationToken)
        => _stats = await services.GetRequiredService<IPackageStats>().LoadAsync(cancellationToken);

    public override VisualNode Build(ComponentContext context) => new HeroSection(_stats);
}
```

Drei Dinge entscheiden, ob das funktioniert:

- **`[ServerOnly]`** hält die Implementierung aus dem Client-Bundle, welcher Typ die Methode auch
  deklariert, sie darf also die ganze Fläche des Servers verwenden: `HttpClient`, EF, die eigenen Dienste
  der Anfrage.
  Client-Code, der eine solche Methode über das Schnittstellenmitglied erreicht, das sie implementiert,
  oder über die Methode, die sie überschreibt, wird abgelehnt (`EQ2010`): der Browser würde ein Mitglied
  aufrufen, das der Zwilling nicht hat. `PrefetchAsync` erfüllt `IServerPrefetch`, das nur der Server
  aufruft, also kompiliert es.
  An einer **Klasse** sagt es dasselbe über den ganzen Typ, einen Roslyn-Kompilierungsdienst, ein
  gehostetes Aufwärmen, ein Repository, das im Webprojekt lebt: es wird kein Modul dafür ausgegeben,
  also werden seine nur-Server-Aufrufe nie als Client-Code gelesen (0.2.0-preview.46). Eine Komponente
  gelangt in den Browser, wie auch immer sie markiert ist, und eine Klasse, die der Code des Clients
  benennt, darf es nicht tragen: Der Build lehnt diesen Code ab (`EQ2010`), für die Klasse der App selbst
  wie für die eines referenzierten Projekts.
  Eine Klasse, ein Record oder eine statische Klasse, die keine Komponente nennt, braucht gar keine
  Markierung: Der Build schreibt ein Modul nur für das, was eine Komponente über ihre Importe erreicht,
  also ist eine Middleware, ein Endpunkt oder ein Konfigurationsleser Servercode durch Schlussfolgerung,
  und ebenso ein `[GeneratedRegex]`, den der Regex-Generator daneben implementiert. Eine
  Komponente gelangt in den Browser, wie auch immer sie markiert ist, und was von ihr nur auf dem Server
  läuft, ist ein `[ServerOnly]`-Member oder eine Server Action.
- **Halte ein Ergebnis dort, wo die Seite es liest.** Ein Feld, eine automatische Eigenschaft und ein
  Parameter eines primären Konstruktors, den der Prefetch neu schreibt, gehen alle hinüber, jedes unter
  dem Namen, unter dem der Code des Browsers es liest (unten).
- Es läuft **einmal je Anfrage, vor dem ersten Build**, und das unterscheidet es vom Laden in einem
  Handler und einem Aufruf von `SetState`.
- **Ein Stateful-Abschnitt wird mit dem gezeichnet, was seine Seite geladen hat.** Die Seite wird gebaut,
  bevor ihr Prefetch läuft, und danach noch einmal, und eine Position behält eine `StatefulComponent` von
  einem Build zum nächsten. Während der Server die Daten einer Seite lädt, behält er nur eine Komponente,
  die selbst Daten lädt: Jede andere Stateful-Komponente, die die Seite baut, `new HeroSection(_stats)`
  als `StatefulComponent` geschrieben, wird mit dem neu gebaut, was die Seite nach dem Laden hält, so wie
  der Browser sie baut.

Native Hosts rendern lokal und laden nichts vor: eine Photon-Shell lädt dieselben Daten, bevor sie den
Baum konstruiert, als ausdrücklichen Aufruf.

#### Eine Liste, die die Seite ändert

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="takeServerData" src="src/eQuantic.UI.Runtime" -->

Was der Server geladen hat, bleibt bei der Komponente, für die es geladen wurde. Wenn die Seite
Komponenten, die ihre eigenen Daten laden, hinzufügt, entfernt oder umordnet, gib jeder einen `Key`:

```csharp
public sealed class StockRow(string item) : StatelessComponent, IServerPrefetch
{
    private int _inStock;

    [ServerOnly]
    public async Task PrefetchAsync(IServiceProvider services, CancellationToken cancellationToken)
        => _inStock = await services.GetRequiredService<IStock>().CountAsync(item, cancellationToken);

    public override VisualNode Build(ComponentContext context) => Text($"{item}: {_inStock} in stock");
}

public sealed class StockList : StatefulComponent
{
    private List<string> _items = ["Bolts", "Nuts", "Washers"];

    public override VisualNode Build(ComponentContext context) =>
        Column(gap: Space.S3, children: [
            Button("Remove the first", onPressed: () => SetState(() => _items = [.. _items.Skip(1)])),
            .. _items.Select(item => StockRow(item, key: item)),
        ]);
}
```

- **Ein Key nimmt die Daten mit seiner Komponente mit.** Kehre die Liste um, und jede Zeile behält ihre
  eigene Zahl. Entferne die erste Zeile, und ihre Zahl geht mit ihr.
- **Ohne Key wird eine Stateless-Komponente an ihren Argumenten erkannt.** Die Zeilen oben zeigten
  weiterhin ihre eigenen Zahlen, aber eine Zeile, die der Server nie gesehen hat, zeigte die Zahl, die ihr
  Platz hielt. Eine Stateful-Komponente bleibt mit dem, was sie geladen hat, an ihrem Platz, wie ein
  `State` in Flutter.
- **Gib dem einen Key, was ein Layout für die Seite in der Adresse zeichnet.** Eine Navigation ändert
  zuerst die Adresse und bringt danach die Daten der nächsten Seite. Mit `key: item` zeigt die Leiste des
  nächsten Eintrags ihre Standardwerte, bis ihre eigenen Daten da sind. Ohne Key zeigt eine
  Stateless-Leiste bis dahin die Daten des letzten Eintrags neben dem nächsten.
- **Ein Argument gehört immer dem Elternteil.** Übergibt die Seite einer Komponente einen neuen Wert,
  zeigt sie ihn und behält den Rest dessen, was sie geladen hat.
- **Eine Komponente mit einem Key, den der Server nie gesehen hat, zeigt ihre Standardwerte**, weil der Browser
  ihren Prefetch nicht ausführen kann. Lade ihre Daten mit einer Server Action und übergib sie als
  Argument.
- **Eine Komponente, die geht und zurückkommt**, mit demselben Key und denselben Argumenten, zeigt, was
  der Server für sie geladen hat.

#### Wem die Liste gehört

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="ownCopy" src="src/eQuantic.UI.Runtime" -->

Eine Liste, ein Dictionary oder ein Record, den eine Komponente hält, hat im Browser einen Besitzer, wie in .NET:

```csharp
public sealed class Crate(List<string> packed, Action onPacked) : StatefulComponent, IServerPrefetch
{
    private string _destination = "";

    [ServerOnly]
    public async Task PrefetchAsync(IServiceProvider services, CancellationToken cancellationToken)
        => _destination = await services.GetRequiredService<IStock>().DestinationAsync(cancellationToken);

    public override VisualNode Build(ComponentContext context) =>
        Button($"Pack nuts for {_destination}", onPressed: () =>
        {
            packed.Add("Nuts");
            onPacked();
        });
}
```

- **Was die Seite einer Komponente übergibt, ist das eigene Objekt der Seite.** Das `packed` oben ist die Liste,
  die die Seite angelegt hat. Was die Komponente hinzufügt, steht also auch in der Liste der Seite, und
  `onPacked` lässt die Seite neu bauen.
- **Was der Server geladen hat, gehört der Komponente selbst.** Jede Instanz, die es bekommt, erhält eine neue
  Kopie. Ein Eintrag, der in der einen gestrichen wurde, steht in der nächsten mit denselben Daten noch da.
- **Ein Prefetch, der in ein Argument schreibt, gibt der Komponente ein eigenes Objekt.** Die Komponente zeigt,
  was der Prefetch daraus gemacht hat, und das der Seite bleibt, wie die Seite es angelegt hat, weil der Browser
  nie einen Prefetch ausführt. Lade in ein Feld der Komponente, dann bleibt das Argument geteilt.

#### Was hinübergeht, und unter welchem Namen

*Seit **0.2.0-preview.60***  <!-- eq:since 0.2.0-preview.60 symbol="HydratedMemberAttribute" src="src/eQuantic.UI.Primitives" -->

Der Build notiert, was eine vorladende Komponente zum Browser trägt. Ein Quellgenerator, den das SDK
jeder App hinzufügt, liest jede Komponente so, wie C# sie deklariert, und schreibt ein
**Hydrations-Manifest** in die eigene Assembly der App: einen Eintrag je Wert, der das Mitglied so
benennt, wie C# es deklariert. Der Server schreibt die Nutzlast allein aus diesen Einträgen, und eqc
schreibt die Übernahme des Zwillings aus denselben, sodass jeder Wert unter dem Namen hinübergeht,
unter dem der Zwilling ihn deklariert, und die beiden Hälften nicht uneinig sein können.

```csharp
public sealed class StatsPage : StatelessComponent, IServerPrefetch
{
    public long Downloads { get; private set; }

    [ServerOnly]
    public async Task PrefetchAsync(IServiceProvider services, CancellationToken cancellationToken)
        => Downloads = await services.GetRequiredService<IPackageStats>().CountAsync(cancellationToken);

    public override VisualNode Build(ComponentContext context) =>
        Column(children: [Text($"{Downloads} downloads"), Quote("acme")]);
}

public sealed class Quote(string symbol) : StatelessComponent, IServerPrefetch
{
    [ServerOnly]
    public Task PrefetchAsync(IServiceProvider services, CancellationToken cancellationToken)
    {
        symbol = symbol.ToUpperInvariant();
        return Task.CompletedTask;
    }

    public override VisualNode Build(ComponentContext context) => Text(symbol);
}
```

`Downloads` geht als `downloads` hinüber und `symbol` als `symbol`, in ein `Quote`, das der Browser mit
`"acme"` genau so baut, wie der Server es tat: was es nach der Hydration zeichnet, ist `ACME`, der
Wert, den der Prefetch hinterlassen hat. Ein Delegat geht nicht hinüber, und eine Abhängigkeit, die der
Browser selbst auflöst, auch nicht (siehe unten). Eine Eigenschaft mit eigenem Körper speichert nichts,
also berechnet der Browser sie erneut aus den Werten, die hinübergingen.

#### Ein Member heißt wie sein Zwilling

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class MemberNames" src="src/eQuantic.UI.Server" -->

Jeder Member eines Wertes, der den Browser erreicht, im Zustand einer Seite, in der Antwort einer Server Action oder auf einem
Topic, geht unter dem Namen hinüber, unter dem der Code des Browsers ihn liest: der C#-Name mit kleinem ersten Buchstaben, was
auch immer danach kommt.

```csharp
using System.Text.Json.Serialization;

public sealed record Product(long ID, string SKU, [property: JsonPropertyName("unit_price")] decimal Price);
```

Ein `Product` geht als `{"iD":"1","sKU":"tea","price":"2.5"}` hinüber, und sein `ID`, sein `SKU` und sein `Price` antworten im
Browser, was sie auf dem Server antworten. `[JsonPropertyName]` benennt einen Member im JSON einer eigenen API, die weiterhin
`unit_price` sagt. Ein mit `[JsonExtensionData]` markiertes Dictionary geht ganz hinüber, als eigener Member, und kommt als
Dictionary zurück.

#### Was ein Wert berechnet, bleibt zurück

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="TwinWire" src="src/eQuantic.UI.Server" -->

Ein Record oder ein Struct der App geht mit den Mitgliedern hinüber, die er bekommen hat, und ohne die, die er berechnet.
Der Browser baut den Wert auf demselben Typ wieder auf, dessen Eigenschaft sie erneut berechnet:

```csharp
public record OrderLine(string Name, int Quantity, decimal Price)
{
    public decimal Total => Quantity * Price;
}
```

Eine Seite, die eine `List<OrderLine>` hält, schreibt Name, Menge und Preis jeder Zeile in ihr HTML, und keine Summe:
`line.Total` antwortet im Browser, was es auf dem Server antwortet. Was eine Server Action antwortet und was ein Topic
veröffentlicht, wird genauso geschrieben.

- **Was der Wert bekommen hat, geht immer hinüber:** ein Positionsparameter, eine Eigenschaft mit `set` oder `init`, eine,
  die der Typ beim Bauen setzt (`public int Made { get; } = 7;`), und eine, deren Accessoren sich ein `field` teilen.
- **Überall sonst geht jedes Mitglied hinüber:** ein als `object` gehaltener Wert, einer
  in einer Klasse, einer von einem Typ, den ein Paket mitbringt, und einer, den eine generische Komponente mit ihrem eigenen
  Typparameter deklariert (die `List<T>` eines `Feed<T>`).
- **Ein eigenes Programm, das eine Server Action aufruft oder den Stream eines Topics liest, bekommt die berechneten Mitglieder
  nicht.** Geben Sie ihm mit `app.MapGet` einen eigenen Endpunkt, der jede öffentliche Eigenschaft schreibt, wie es
  ASP.NET Core tut.

Ein Record, der von einem anderen ableitet, kommt vollständig an: ein `long`, ein `decimal`, ein Datum oder ein Record,
den seine Basis deklariert, wird als dieser Typ zurückgelesen, wie die Mitglieder des abgeleiteten Records selbst.

#### Eine Basis in einer Klassenbibliothek

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class BundleHydration" src="src/eQuantic.UI.Server" -->

Eine Komponente trägt, was eine Basis von ihr geladen hat, wo immer diese Basis deklariert ist, in der App oder in einer
Klassenbibliothek, die die App referenziert, und der Build schreibt Letzteres neben das Bundle, weil die Bibliothek ein
anderes Assembly ist ([Was eine Basis von ihr lädt](BuildFlow-de#was-eine-basis-von-ihr-lädt)).

#### Jedes Feld ist öffentlich

*Seit **0.2.0-preview.43***  <!-- eq:since 0.2.0-preview.43 symbol="IsDependency" src="src/eQuantic.UI.Server" -->

Die Nutzlast wird in das ausgelieferte HTML geschrieben. Ein Wert, den ein Prefetch speichert, ist von
jedem lesbar, der den Quelltext der Seite ansieht: er hört auf, „Serverdaten“ zu sein, sobald er in
einem Feld landet.

Lade, was die Seite **zeigt**, und nichts anderes. Das Zugriffstoken, mit dem geholt wurde, die
Verbindungszeichenfolge hinter der Abfrage, die interne id, die du nur während des Ladens brauchtest:
keines davon gehört in ein Feld.

Ein Geheimnis gehört an keinen der beiden Orte. Ein `[ServerAction]` läuft auf dem Server und darf eines
**verwenden**, ein Token lesen, eine Verbindung öffnen, eine API damit aufrufen, aber sein Rückgabewert
wird genau wie ein Feld zum Browser serialisiert, gib also die **Antwort** zurück und nie das
Geheimnis, das sie erzeugt hat. Die Regel ist auf beiden Seiten dieselbe: was hinübergeht, ist das, was
die Seite zeigen darf.

Was **nicht** reist, ist eine **Abhängigkeit**: ein Feld, dessen Typ eine Schnittstelle von außerhalb
`System` ist, die der Client selbst auflöst, dieselbe Regel, die der Compiler anwendet, wenn er
entscheidet, dass ein Konstruktorparameter eine Fähigkeit und kein Wert ist. Die Ausnahme für `System`
ist Absicht und keine Nebensache: `IReadOnlyList<T>` ist, wie eine Komponente ihre Elemente *empfängt*,
also würde jede Schnittstelle zu überspringen Zustand löschen, statt irgendetwas zu schützen.

Alles andere, was **geschrieben werden kann**, reist, einschließlich einer `string`, die niemand
veröffentlichen wollte, außer einem Dienst, den der Container einer Seite übergibt und der als das
hinübergeht, was die Seite von ihm liest (unten). Ein Delegat und ein Wert, der sich nicht serialisieren
lässt, bleiben draußen, aber lies das als das, was es ist, eine Robustheitsregel, damit ein schlechtes
Feld nicht die ganze Nutzlast leeren kann. Es ist **kein** Schutz: verlasse dich nie darauf, dass ein
Wert nicht serialisierbar ist, um ihn von der Seite zu halten.

#### Ein Dienst geht als das hinüber, was die Seite von ihm liest

*Seit **0.2.0-preview.60***  <!-- eq:since 0.2.0-preview.60 symbol="ServerValueEscapes" src="src/eQuantic.UI.Generators" -->

Eine Seite wird aus den Diensten der Anfrage gebaut, und der Browser baut sie ohne jeden: der Router
konstruiert eine Seite ohne Argumente. Ein Dienst, den der Container einer Seite als **Klasse**
übergibt, geht also nie ganz hinüber. Er geht als das hinüber, was der browserseitige Code der Seite von
ihm liest: ob er null ist, und die Mitglieder, die er liest, hinunter zu einem Skalar (einer Zahl, einer
Zeichenkette, einem Datum, einem Enum, einem GUID) oder zu einer Liste, einem Wörterbuch, einer Menge,
einer sortierten Menge, einer Warteschlange, einem Stapel oder einer verketteten Liste von Skalaren,
die ganz hinübergehen und als die eigenen Sammlungen des Browsers ankommen. Ein Struct und ein Paar
werden ebenfalls Mitglied für Mitglied gelesen, denn was der Serialisierer des Servers von einem
schreibt, ist nicht, was der Code des Browsers liest. Eine sortierte kommt in der Ordnung ihres
Elementtyps an, wie .NETs Standardvergleicher sie ordnet: eine Zeichenkette in der aktuellen Kultur, ein
decimal oder ein Datum nach seinem Wert. Und eine Menge oder ein Wörterbuch, auf das die Kopie des
Browsers anders antworten würde, geht nicht hinüber: eines mit einem eigenen Vergleicher (eine Menge
ohne Rücksicht auf Groß- und Kleinschreibung, auch über ein `ReadOnlyDictionary` oder aus einem
`ImmutableHashSet` gelesen), eine sortierte, die nach irgendeinem Vergleicher außer dem Standard ihres
Elementtyps geordnet ist, und eine Menge einer eigenen Klasse von dir, deren Gleichheit nichts lesen
kann. Der Server lässt dieses Lesen weg, behält den Rest des Wertes und protokolliert es.

```csharp
[Page("/login")]
public sealed class LoginPage(SiteIdentity? identity) : StatelessComponent
{
    public override VisualNode Build(ComponentContext context) =>
        Link(identity is null ? "/signin" : "/account",
            Text(identity is null ? "Sign in" : $"Signed in as {identity.DisplayName}"));
}
```

`identity` geht als `{ "displayName": "Ada" }` hinüber, oder als `null`: der Browser zeichnet den Zweig,
den der Server zeichnete, und die `Authority` der Identität, die die Seite nie liest, ist nirgends im
HTML. Der Build folgt dem Wert durch einen Null-Test, ein Mitgliedslesen, ein Muster, eine lokale
Variable, ein Feld, in dem die Seite ihn hält, ein Mitglied, das ihn zurückgibt, und eine Komponente
oder eine Methode der App, die ihn empfängt, deren Lesevorgänge sich denen der Seite anschließen. Er
liest nur die Mitglieder, die der Browser ausführt, also geht ein Wert, den allein `PrefetchAsync` oder
ein anderes `[ServerOnly]`-Mitglied liest, überhaupt nicht hinüber.

Jede andere Verwendung bricht den Build mit [EQ2114](Diagnostics-de) und benennt die Seite, den Wert und
den Ausdruck: eine darauf aufgerufene Methode, der Wert dorthin übergeben, wo der Build keine Quelle
hat, in Text umgewandelt, verglichen, aufgezählt, in einer Sammlung gespeichert, über ein Mitglied
gelesen, das ein .NET-Typ auf einem Wert deklariert, der nicht ganz hinübergeht (das `Count` einer Liste
oder einer Menge von Objekten, das `Value` eines Paares, das der Browser aus seiner eigenen Form des
Typs beantwortet), über einen Typ gelesen, dessen Mitglied dieses Namens der eigene Typ des Wertes
verdeckt (`new`), oder gelesen, während die Seite konstruiert wird, bevor der Browser ihn hat.
Entscheide auf dem Server, in `PrefetchAsync` oder einem `[ServerOnly]`-Mitglied, und halte das Ergebnis
in einem Feld; oder rufe ein `[ServerAction]` auf, wenn der Zustand des Browsers eine Eingabe ist.

Der Container hat ebenfalls das letzte Wort. Ein ganz geschriebener Wert, den er als Dienst herausgibt,
als eigener Typ oder als Schnittstelle oder Basistyp registriert, von dem der Typ des Wertes abgeleitet
ist, wird aus der Seite ausgelassen, und das Protokoll benennt das Mitglied, das ihn hielt, und den
Dienst, als der er registriert ist: ein als `object` typisiertes Feld ist die eine Stelle, an der der
Build nicht sehen kann, was ein Wert ist.

#### Ein Objekt, das jede Seite selbst erzeugt, bleibt bei ihr

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="HostHandRule" src="src/Shared" -->

Manches, was eine Seite in einem Feld hält, sind keine Daten. Der Navigator bewegt die Seite, in der er steht, der
Controller eines Editors oder eines Formulars hält, was hier eingegeben wird, und ein Knoten ist das, was die Seite baut.
Das Objekt des Servers sagt dem Browser nichts, denn der hat sein eigenes. Ein solches Feld geht deshalb nicht hinüber,
und der Browser beginnt mit dem, das sein eigener Code erzeugt:

```csharp
[Page("/profile")]
public sealed class ProfilePage : StatefulComponent, IServerPrefetch
{
    private readonly FormController _form = new();
    private Navigator? _navigator;
    private string? _name;

    [ServerOnly]
    public async Task PrefetchAsync(IServiceProvider services, CancellationToken cancellationToken)
        => _name = await services.GetRequiredService<IProfiles>().NameAsync(cancellationToken);

    public override VisualNode Build(ComponentContext context)
    {
        _navigator = Navigator.Of(context);
        if (_name is not null && _form.Fields.Count == 0) _form.Add("name", _name);
        return Column(children: [
            new FormInput(_form, "name", "Name"),
            Button("Startseite", onPressed: () => _navigator.Go("/")),
        ]);
    }
}
```

`_name` geht hinüber. `_form` und `_navigator` nicht, und die Schaltfläche navigiert. Der Server führt `Build` auch vor
dem Prefetch aus, wenn `_name` noch null ist, also erhält das Formular sein Feld, sobald es einen Namen gibt.

Die Regel liest, was der Typ ist, und verlangt kein Attribut: Eine Klasse des SDK, die sich aus dem, was sie öffentlich
beantwortet, nicht wieder herstellen lässt, bleibt, ebenso eine eigene Klasse, die von einer solchen erbt, eine Liste, ein
Array oder ein Tupel davon, und ein eigenes Record oder eine eigene Klasse, die immer eines erhält, wie
`record Entry(string Title, VisualNode Icon)`. Als `VisualNode?` deklariert darf das Icon fehlen, und das Record geht
hinüber. Auch eines, das es berechnet, geht hinüber, etwa eine Eigenschaft `Badge`, die `new Text(Name)` antwortet: Der
Browser berechnet sie erneut. Jedes andere eigene Record, Struct und jede andere eigene Klasse sind Daten und gehen hinüber.

Was der Server in ein solches Objekt schreiben würde, erreicht den Browser nie. Ein `PrefetchAsync` oder ein
`[ServerOnly]`-Mitglied, das eines füllt, lässt den Build deshalb mit [`EQ2117`](Diagnostics-de) fehlschlagen. Behalten
Sie das Geladene in einem eigenen Feld, wie `_name` oben, und geben Sie es dem Objekt in `Build`. Eines etwas zu fragen
ist erlaubt, wie `_navigator?.Location`, außer mit einer Methode des SDK, die etwas erhält: `Insert(text)` antwortet, ob es
eingefügt hat, also gilt eine Methode mit einem Argument als Füllen. Der Build folgt dem Objekt über die Namen, die der Code
ihm gibt, eine lokale Variable, ein Muster, eine Schleife oder der Parameter eines Lambdas, in eine Liste oder ein Objekt,
das es hält (`_editor.KeyBindings`), und in die privaten Methoden, die nur der Code des Servers aufruft. Er folgt nicht dem,
was eine Methode der Seite zurückgibt, nicht dem, was Sie in eine eigene Liste oder ein eigenes Objekt legen und wieder
herauslesen, keiner lokalen Variablen, die auch ein anderes Objekt erhält, keiner Methode, der Sie die Seite selbst geben,
und keiner Methode, die auch der Code des Browsers aufruft: Sie füllt dort das eigene Objekt des Browsers.

#### Eine eigene Klasse kommt zurück, wie sie war

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class ClassTwin" src="src/eQuantic.UI.Compiler" -->

Eine eigene Klasse in einem Feld sind Daten, und was der Browser dort hält, ist ein Objekt dieser Klasse. Das Objekt,
das der Code der Seite erzeugt hat, bleibt und erhält, was die Klasse zeigt. Wo das Feld leer beginnt, wird eines über
den Konstruktor der Klasse erzeugt, wie System.Text.Json es tut. In beiden Fällen hat es seine Methoden, und eine Liste
hinter einer schreibgeschützten Eigenschaft kommt zurück in die Liste, sodass zu dem, was der Server geladen hat,
hinzukommt, was die Seite hinzufügt:

```csharp
public sealed class Basket
{
    private readonly List<string> _lines = new();
    public IReadOnlyList<string> Lines => _lines;
    public void Add(string line) => _lines.Add(line);
}

[Page("/basket")]
public sealed class BasketPage : StatefulComponent, IServerPrefetch
{
    private Basket? _basket;

    [ServerOnly]
    public async Task PrefetchAsync(IServiceProvider services, CancellationToken cancellationToken)
        => _basket = await services.GetRequiredService<IBaskets>().OfTodayAsync(cancellationToken);

    public override VisualNode Build(ComponentContext context) => Column(children: [
        Text($"{_basket?.Lines.Count ?? 0} Artikel"),
        Button("Milch hinzufügen", onPressed: () => SetState(() => _basket?.Add("Milch"))),
    ]);
}
```

Was eine Klasse für sich behält, wird nicht gesendet: ein Zähler, den keine öffentliche Eigenschaft beantwortet, ein
Listener, ein Parameter, den nur ihre Methoden lesen. Das Objekt des Browsers hat, was sein eigener Konstruktor ihm
gegeben hat. Wo `PrefetchAsync` so etwas geändert hat und der Code des Browsers es liest, schlägt der Build mit
[`EQ2021`](Diagnostics-de) an dieser Zeile fehl und nennt das Feld und die Methode, die es liest. Zeigen Sie es mit
einer öffentlichen Eigenschaft, oder behalten Sie das Geladene in einem Feld, und erzeugen Sie das Objekt daraus in
`Build`. Eine Entität mit einer privaten Versionsnummer für ihr Repository baut auf einer Seite, die zeichnet, was die
Entität zeigt. Eine Server Action, die mit einem eigenen Objekt antwortet, folgt derselben Regel. Wo `PrefetchAsync` die
Seite selbst an Code übergibt, den der Build nicht lesen kann, das `loader.Fill(this)` eines Pakets, ist `EQ2021` eine
Warnung an dem Member, den er geändert haben kann.

Ein Objekt, das das Prefetch dort erzeugt, wo es zugewiesen wird, `_counter = new Counter { Title = "a" }`, ist auf beiden
Seiten so, wie sein Konstruktor es lässt; ein Zähler, den nur ein Klick erhöht, baut also. Ein Setter, der das Objekt
markiert und nicht nur seinen Wert behält, mit `_dirty = true`, ist `EQ2021`, wo der Browser die Markierung liest, denn über
diesen Setter gibt der Browser dem Objekt seinen Wert. Ein Member, den `[JsonIgnore(Condition = …)]` weglässt, weil er null
oder der Standardwert ist, wird trotzdem übertragen, sonst behielte das Objekt des Browsers, was sein Konstruktor ihm gab.

Nichts Gesendetes sagt, von welcher Klasse ein Objekt ist. Ein Member, der als eigenes Interface deklariert ist, beginnt
im Browser so, wie der Code der Seite ihn lässt, und einer, den das Prefetch füllt und der Browser liest, ist ebenfalls
`EQ2021`, ebenso einer, der als Klasse deklariert ist, von der andere ableiten, wo davon abhängt, was der Browser tut.
Deklarieren Sie die Klasse.

#### Ein Service, den eine Komponente über ein Interface erhält

Eine Komponente, die einen eigenen Service der App über ihren Konstruktor als Interface erhält, bekommt
ihn auf jedem Ziel aus einer Registrierung in `Program.cs`:

```csharp
// Program.cs
builder.Services.AddSingleton<IWalletLedger, WalletLedger>();

// The component
public sealed class WalletApp(IWalletLedger ledger) : StatefulComponent { … }
```

Der Server und Photon lösen ihn aus dem Container auf. Der Build schreibt dieselbe Registrierung in den
Browser: Wo immer Browser-Code `IWalletLedger` auflöst, baut er `WalletLedger` so, wie der Container es
tut, über seinen breitesten öffentlichen Konstruktor, jeden Service, den er erhält, auf dieselbe Weise
aufgelöst, und hält für ein Singleton eine Instanz (ein Scoped-Service lebt genauso lange, da eine
Browser-Sitzung ein Scope ist). So gelangt `WalletLedger` in den Browser wie jeder Typ, den eine Seite
erreicht, und eine Klasse, die der Browser nicht ausführen kann, lässt den Build an der Client-Grenze
scheitern, nie bei der Hydration. Eine Registrierung gelangt nur dorthin, wo der Browser ihren Service
auflöst, sodass ein Service, den nur der Server nutzt, nie für den Browser kompiliert wird.

Der Build lehnt mit `EQ2116` eine Komponente ab, die ohne einen Service nicht arbeiten kann, den der
Browser nicht bauen kann: einen, den `Program.cs` nicht registriert, nur als Factory oder Instanz
registriert oder mehr als einmal registriert. Deklarieren Sie den Parameter als `IWalletLedger?`, wenn die
Komponente ohne ihn arbeiten kann.

### …und bei einer Client-NAVIGATION

*Seit **0.2.0-preview.21***  <!-- eq:since 0.2.0-preview.21 symbol="NavigationHeader" src="src/eQuantic.UI.Server" -->

Ein Link innerhalb einer gestarteten App lädt kein neues Dokument, doch die Seite, die er öffnet,
braucht die Daten, die ihr Prefetch lädt, sonst rendert sie den leeren Zustand, den sie zeigen soll,
während Daten laden, mit nichts, das sie lädt. Auch ihr Head braucht seinen eigenen Titel und sein
eigenes Canonical: ein Head, der die des vorherigen Dokuments behielte, wäre für einen Crawler eine
Seite, die behauptet, zwei URLs seien dasselbe Dokument.

Deshalb fragt der Router die **Zielroute selbst** nach den Daten der Seite und trägt dabei einen Header:

```
GET /docs/Photon        X-EQ-Navigate: 1
→ { "title": "Photon | …", "head": "<link rel=canonical …>", "state": { … } }
```

Zur Route zu gehen statt zu einem eigenen Endpunkt ist der tragende Teil: die Routenparameter, die
Abfrage und die Auflösung der Seite sind die, die ein vollständiges Laden gehabt hätte, weil es DIESELBE
Route IST. Ein eigener Endpunkt, der einen Pfad nimmt, hätte alle drei nachbauen müssen.

Der Zustand kommt durch dieselbe Tür, die die SSR-Nutzlast nutzt, also sind die Werte, die ein
`IServerPrefetch` geladen hat, vor dem ersten Build an ihrem Platz. Der Head wird **nach Identität**
geflickt, am Attribut, das ein Tag benennt (`name`, `property`, `rel`), nie durch Anhängen, sonst würde
das Canonical der vorherigen Seite neben dem neuen überleben. Ein Fehlschlag ist nicht fatal: die Seite
rendert dann genau das, was sie renderte, bevor dies existierte.

**Es zeichnet nicht.** `PreparePageAsync` führt denselben Code aus, den die Shell ausführt, minus das
Markup: eine Client-Navigation hat die Komponente schon und baut den Baum selbst, hier gerendertes HTML
wäre also weggeworfenes HTML. Einmal je Navigation tragbar, und überhaupt nicht einmal je überfahrenem
Link, worum es im nächsten Abschnitt geht.

### Router und Server wählen dieselbe Seite

*Seit **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="routerDisagrees" src="src/eQuantic.UI.Runtime" -->

Der Server zeichnet die Seite, die sein Routing für eine Anfrage auflöst, nachdem die Middleware der App damit getan hat, was sie tut; der Router des Browsers löst eine URL allein aus der Routentabelle auf. Wählen die beiden verschieden, zeigt eine Navigation, die der Router beantwortet, seine Seite mit den Daten, die der Server für die andere lädt: Eine Site, die `/` auf dem Server auf ihren Katalog umschrieb, sah ihre Startseite nach einem Sprachwechsel leere Texte zeichnen, und nichts sagte, warum.

Deshalb vergleicht der Browser beide, beim Laden (die Seite, die laut Dokument der Server gezeichnet hat) und nach jeder Client-Navigation (der Payload nennt die Seite des Servers, `"page": "CataloguePage"`). In der Entwicklung ist eine abweichende Seite ein Fehler in der Konsole:

```
[eQuantic.UI] the server drew CataloguePage, the router chose HomePage for /. …
```

Die Produktion sagt nichts. `HydrationAssert` schlägt dabei in beiden Umgebungen fehl (siehe [Testing](Testing-de)).

Um eine Seite unter dem Pfad einer anderen auszuliefern, deklarieren Sie sie dort, statt die Anfrage umzuschreiben: Geben Sie der Seite die Route (`[Page("/")]`, oder `MapPage`), oder lassen Sie die Seite, die die Route deklariert, zeichnen, was dieser Host zeigen soll. Ein Umschreiben verbirgt den Pfad vor der Routentabelle, die der Browser liest.

### Ein überfahrener Link kommt warm an

*Seit **0.2.0-preview.23***  <!-- eq:since 0.2.0-preview.23 symbol="data-prefetch" src="src/eQuantic.UI.Web" -->

Auf einen App-Link zu zeigen wärmt beide Hälften der Navigation, die er vorschlägt: das Bundle der
Seite und die Nutzlast von oben. Der Klick, der folgt, macht **überhaupt keine Anfrage**.

Auf der eigenen Website dieses Wikis gemessen, an einem großen Dokument: **172 ms → 28 ms** bis zum
ersten DOM-Flicken.

Drei Dinge müssen wahr sein:

- **Ein Link muss dazu einladen.** Der Router wärmt eine Route beim Überfahren, wenn ihr Link
  `data-prefetch` trägt, und das Framework markiert jedes App-interne Ziel damit; eine absolute URL ist
  der Server von jemand anderem und trägt es nicht.
- **Die gewärmte Antwort muss GEFUNDEN werden.** Das Überfahren legt die Nutzlast unter genau dem
  Schlüssel ab, mit dem der Klick sie sucht. Ein Cache, den niemand trifft, ist schlimmer als kein
  Cache, denn er kostet die Anfrage, die er einsparen sollte, und er sieht aus, als funktioniere er.
- **Der Router fragt einmal je Link** und verschluckt Fehlschläge, der schlimmste Fall ist also
  Arbeit, die der Klick sowieso gleich getan hätte, nur etwas früher getan.

Was bleibt, ist der eigene Build der Seite. An einem großen Dokument ist das die meiste Zeit, und kein
Hebel des Frameworks verkürzt ihn: der Inhalt entscheidet.

### Eine Seite, die nichts gefunden hat (`IHandleStatus`)

*Seit **0.2.0-preview.13***  <!-- eq:since 0.2.0-preview.13 symbol="interface IHandleStatus" -->

Eine Route wie `/docs/{slug}` passt auf jeden Slug, auch auf die, die kein Dokument benennen. Die Seite
rendert „nicht gefunden“, und ohne dies antwortet der Server weiterhin **200 OK**, also sieht der Leser
das Richtige, während jeder Maschine das Falsche gesagt wird. Ein Crawler indexiert die leere Seite, ein
Linkprüfer nennt die Website gesund, und eine Verfügbarkeitssonde bemerkt es nie. Der Fehlschlag ist
genau für die Dinge unsichtbar, deren Aufgabe das Bemerken ist.

```csharp
public sealed class DocPage : StatelessComponent, IServerPrefetch, IHandleStatus
{
    private Doc? _doc;

    [ServerOnly]
    public async Task PrefetchAsync(IServiceProvider services, CancellationToken cancellationToken)
        => _doc = await services.GetRequiredService<IDocs>().FindAsync(Slug, cancellationToken);

    public int StatusCode => _doc is null ? 404 : 200;
}
```

**Nach** dem Prefetch gelesen, denn „existiert das“ ist etwas, das eine Seite üblicherweise durch Laden
erfährt. Eine Seite, die es nicht implementiert, antwortet 200, also ändert sich nichts, was vorher
geschrieben wurde. Native Hosts haben keinen Status, mit dem sie antworten könnten, und ignorieren es;
der Baum ist in beiden Fällen derselbe.

### SEO und Metadaten

*Seit **0.2.0-preview.1***  <!-- eq:since 0.2.0-preview.1 symbol="interface IHandleMetadata" -->

Komponenten implementieren `IHandleMetadata` für dynamisches SEO:

```csharp
public class BlogPost : StatelessComponent, IHandleMetadata
{
    public void ConfigureMetadata(SeoBuilder seo)
    {
        seo.Title("Blog Post Title")
           .Description("A summary of the post...")
           .Canonical("https://example.com/blog/post")
           .OpenGraph("type", "article")
           .Twitter("card", "summary_large_image");
    }
}
```

**Methoden von SeoBuilder:**

| Methode                     | Beschreibung            |
| --------------------------- | ----------------------- |
| `Title(string)`             | Titel der Seite         |
| `Description(string)`       | Meta-Beschreibung       |
| `Canonical(string)`         | Kanonische URL          |
| `Alternate(string, string)` | Die URL einer Sprache in der Übersetzungsgruppe (`hreflang`). Dieselbe Sprache zweimal zu schreiben ERSETZT sie, eine Seite überschreibt also die Richtlinie der ganzen App für diese Sprache allein |
| `AlternateDefault(string)`  | Die `x-default`-URL: wo ein Besucher landet, dessen Sprache auf nichts passte |
| `Image(string, string?)`    | Das Teilen-Bild. Schreibt `og:image` UND `twitter:image`, dazu beide `:alt`-Varianten, wenn du eine übergibst. Die Twitter-Hälfte zu vergessen ist der Grund, warum eine Karte an der Hälfte der Stellen leer erscheint, an denen sie eingefügt wird |
| `Keywords(string)`          | Meta-Schlüsselwörter    |
| `Robots(bool, bool)`        | Direktiven für Index und Folgen |
| `OpenGraph(string, string)` | OG-Eigenschaft          |
| `Twitter(string, string)`   | Eigenschaft der Twitter-Karte |

#### Was nur der Server aufruft, bleibt auf dem Server

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class ServerContract" src="src/Shared/ServerContract.cs" -->

`ConfigureMetadata`, `ConfigureAssets` und `PrefetchAsync` brauchen keine Markierung: Die Schnittstelle sagt, dass nur der
Server sie aufruft, also bekommt der Browser nichts von ihrem Code. Eine eigene Methode, die den Builder entgegennimmt, sagt
es mit `[ServerOnly]`:

```csharp
public class BlogPost(Post post) : StatelessComponent, IHandleMetadata
{
    public void ConfigureMetadata(SeoBuilder seo) => Share(seo.Title(post.Title));

    [ServerOnly]
    private static void Share(SeoBuilder seo) => seo.Twitter("card", "summary_large_image");
}
```

Eine eigene Schnittstelle sagt dasselbe von jedem, der sie implementiert: Markiere ihre Methode mit `[ServerOnly]`.

#### App-weite Vorgaben, und eine Seite, die sie überschreibt

Die Shell sagt, was jede Seite sagen soll, sofern sie nicht anderes sagt; das eigene
`ConfigureMetadata` einer Seite überschreibt es **nach Schlüssel**, die beiden erscheinen also nie
zusammen.

```csharp
builder.Services.AddUI(options => options
    .ConfigureHtmlShell(shell =>
    {
        shell.Title = "Acme";
        shell.ConfigureMetadata(seo => seo
            .Image("https://acme.test/og-default.png", "Acme")
            .Twitter("card", "summary_large_image"));
    }));
```

Eine Seite nennt dann nur noch, was abweicht, und der Kartentyp und das Rückfallbild von oben überleben
unberührt:

```csharp
public void ConfigureMetadata(SeoBuilder seo) =>
    seo.Title("Playground")
       .Description("Write a component in C#, press Run…")
       .Canonical("https://acme.test/playground")
       .Image("https://acme.test/og-playground.png");
```

Die Metadaten der Shell säen dieselbe Sammlung, in die die Seite schreibt, also liefern eine App mit
einer globalen Beschreibung und eine Seite mit ihrer eigenen **ein** `<meta name="description">`, das
der Seite.

`AddHeadTag` bleibt der Notausgang für wirklich rohes Markup (ein `<link rel="icon">`, ein JSON-LD-
Block). Alles mit einem Metadatenschlüssel gehört in `ConfigureMetadata`, sonst kann es nicht
überschrieben werden.

#### Titel und Beschreibung einer Route

Eine Route nennt Titel und Beschreibung ihres Dokuments dort, wo sie deklariert ist, und eine Seite, die
es besser weiß, sagt es in `ConfigureMetadata`. Die Reihenfolge ist: die eigenen Worte der Seite, dann
die ihrer Route, dann die der App, gleich bei einem vollständigen Laden und bei einer Client-Navigation
(*Seit 0.2.0-preview.60*):

```csharp
[Page("/orders", Title = "Orders | Acme", Description = "Every order, newest first")]
[Page("/orders/archive", Title = "Archive | Acme")]
public sealed class OrdersPage : StatelessComponent { … }

app.MapPage<ReportPage>("/report", title: "Report | Acme");
```

Jede Route gibt ihren eigenen Titel, eine Seite, die an zwei Routen deklariert ist, wird also von der
betitelt, über die sie erreicht wurde.

Eine Client-Navigation ersetzt die Metadaten des Heads als Satz: jedes Tag, das die Metadaten schreiben,
wird markiert, und der Satz der nächsten Seite nimmt den Platz des vorherigen ein, ihre
Übersetzungsgruppe eingeschlossen, also bleibt eine Beschreibung oder ein Canonical, das die nächste
Seite nicht hat, nicht zurück. Eine Seite, die der Server nicht rendert, antwortet bei einer Navigation
dennoch mit Titel und Beschreibung ihrer Route, und ebenso eine Seite, die mit einem eigenen Status
antwortet (einer 404 über `IHandleStatus` für Inhalt, der nicht existiert).

#### hreflang: eine Richtlinie, jede Seite

*Seit **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="UseAlternateLinks" src="src/eQuantic.UI.Server" -->

Eine lokalisierte Website, die nie sagt, welche URL welche Sprache ist, ist eine Website, die ein Crawler
als Dubletten voneinander indexiert, und er beschwert sich nie: die Seiten ranken gegeneinander und die
Übersetzung, nach der niemand gefragt hat, ist die, die auftaucht. Die Lösung ist
`rel="alternate" hreflang`, und das ist eine APP-WEITE Tatsache, keine je Seite, also deklariert die App
die URL-Richtlinie einmal:

```csharp
builder.Services.AddUI(options => options
    .UseAlternateLinks(AlternateUrls.PathPrefix(), "en", "pt-BR", "es"));
```

Jede Seite trägt dann die ganze Gruppe:

```html
<link rel="alternate" hreflang="en" href="https://acme.test/en/pricing">
<link rel="alternate" hreflang="pt-BR" href="https://acme.test/pt-BR/pricing">
<link rel="alternate" hreflang="es" href="https://acme.test/es/pricing">
<link rel="alternate" hreflang="x-default" href="https://acme.test/en/pricing">
```

Die drei Regeln, die der Standard auferlegt, werden hier erzwungen statt der App überlassen, denn jede
scheitert still, wenn sie gebrochen ist:

- **Der Satz enthält die Seite SELBST.** Eine Gruppe, die die aktuelle Seite auslässt, wird ganz
  verworfen, eine Seite bewirbt also immer auch ihre eigene Sprache, und jede Übersetzung trägt den
  identischen Satz.
- **Jede URL ist absolut.** Ein relatives `hreflang` sieht im Markup richtig aus und wird von jedem
  Crawler verworfen, eine Richtlinie, die `/es/pricing` antwortet, bekommt also Schema und Host der
  Anfrage.
- **`x-default` benennt, wo ein Besucher landet, der auf nichts passte.** Es folgt der eigenen
  Standardkultur der App, wenn die Middleware eine geteilt hat, und sonst der ersten benannten Sprache.

Zwei URL-Formen kommen fertig mit, und jede kann gegen eine Lambda getauscht werden, wenn eine Website
es auf ihre eigene Weise schreibt (eine Subdomain, oder ein Slug, der einfach eine andere Seite ist):

| Richtlinie                          | Form                         |
| ----------------------------------- | ---------------------------- |
| `AlternateUrls.PathPrefix()`        | `/pt-BR/pricing`, die Form, die Google empfiehlt; ein Segment, das schon eine Kultur benennt, wird ERSETZT, nicht gestapelt |
| `AlternateUrls.QueryString()`       | `/pricing?culture=pt-BR`, der Rest der Abfrage überlebt, nur der Kulturschlüssel wird ersetzt |
| `r => …`                            | Alles, aus `r.Culture` und `r.Request`; eine relative Antwort wird dennoch absolut gemacht |

```csharp
options.UseAlternateLinks(r => $"https://{r.Culture.ToLowerInvariant()}.acme.test{r.Request.Path}");
```

**Benenne die Sprachen**, sofern die App ihre Lokalisierungsoptionen nicht über die
Abhängigkeitsinjektion teilt. Die Überladung, die fast jede App verwendet,
`app.UseRequestLocalization(o => …)`, baut ihre Optionen inline und registriert nichts, also antwortet
eine Frage an den Container mit der invarianten Vorgabe und der Head kommt leer heraus. Eine App, die
`services.Configure<RequestLocalizationOptions>(…)` und dann das argumentlose
`app.UseRequestLocalization()` aufruft, hält eine Liste und darf die Namen weglassen.

Eine Seite darf eine Sprache weiterhin selbst überschreiben: `seo.Alternate("pt-BR", "…/precos")`
ersetzt die Antwort der App für diese Sprache und lässt den Rest der Gruppe unberührt, und das macht
eine app-weite Richtlinie für eine Website mit einer Handvoll übersetzter Slugs sicher einschaltbar.

Nichts wird ausgegeben, wenn die App keine Richtlinie deklariert hat oder wenn sie eine einzige Sprache
hat: eine Übersetzungsgruppe von einem behauptet, die Seite existiere in keiner anderen Sprache, und das
ist eine Behauptung, keine Abwesenheit.

Der empfohlene Weg, UI-Funktionen zu registrieren, ist innerhalb des fluenten `AddUI`-Blocks:

```csharp
builder.Services.AddUI(options =>
{
    options
        .UseChartJs()
        .UseApexCharts()
        .ScanAssembly(typeof(Program).Assembly);
});
```

Reihenfolge der Middleware:

```csharp
app.UseStaticFiles();
app.UseRouting();
app.MapUI();               // SPA-Rückfall + Paket-Endpunkte (zuletzt)
```
