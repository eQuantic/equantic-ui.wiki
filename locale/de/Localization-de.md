# Lokalisierung

> 🌐 Diese Seite auf: [English](Localization) · [Português](Localization-pt-BR) · [Español](Localization-es) · [Français](Localization-fr) · **Deutsch**

Mehrsprachigkeit in eQuantic.UI folgt einem Gesetz: Wer entwickelt, lokalisiert mit **dem, was .NET
selbst anbietet**: `.resx`, dem stark typisierten Accessor, `CultureInfo`. Es sieht nie einen
JavaScript-Katalog oder eine DSL des Frameworks. Der vollständige Entwurf (Track L: wie `eqc`
`ResourceManager` in den Browser brückt, Kataloge je Kultur, die Formatierungs-Teilmenge, die
ehrlichen Zäune) lebt im Repository unter `docs/I18N-PLAN.md`. Diese Seite dokumentiert, was **heute
ausgeliefert** ist und was noch Entwurf ist.

## Ausgeliefert

### Die eigenen Strings des SDK leben hinter einer Naht

*Seit **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol="class SdkStrings" src="src/eQuantic.UI.Components" -->

Komponenten verdrahten nie einen an den Nutzer gerichteten String fest. Jedes eingebaute Label (die
Umschaltankündigungen, die ein Screenreader hört ("Checked", "On"), die Verwerfen-Affordanzen, der
Suchplatzhalter, die Suchleiste des Code-Editors) liest `SdkStrings`, eine statische Klasse aus
Eigenschaften (nie Konstanten: Eine Konstante überquert Assemblys per WERT, und inlinete
Aufrufstellen würden nach dem Lernen der Kulturen weiter die Sprache der Build-Maschine ankündigen).
Diese Naht ist heute resx-gestützt: Jede Eigenschaft liest `SdkResources`, einen gewöhnlichen
Designer-Accessor. Im Web schreibt `eqc` den Accessor in eine Suche im Kulturkatalog um, den die
Shell inlinet, sodass dieselbe Eigenschaft auf dem Server aus einem Satellitenassembly und im
Browser aus JSON antwortet.

Eine Anwendung mit **null** eigenen resx ist dadurch schon lokalisiert: Die Schlüssel des SDK treten
dem Katalog jeder Kultur bei, die die Anwendung ausgibt, sodass ein Screenreader "Marcado" auf einer
pt-BR-Seite hört, die niemand übersetzt hat.

**Welche Sprachen ausgeliefert werden, und wie man weniger ausliefert.** Die Strings des SDK sind
heute nach `es`, `pt-BR` und `pt` übersetzt, wobei `pt` europäisches Portugiesisch ist, auf das
jede portugiesische Kultur außer der brasilianischen zurückfällt (`pt-PT`, `pt-AO`, `pt-MZ`…), so wie
.NET eine Kultur zu ihrer übergeordneten geht (*seit 0.2.0-preview.67*). Sie reisen IM Paket als Satellitenassemblys
(`lib/net10.0/<culture>/eQuantic.UI.Components.resources.dll`, je etwa 8 KB): ein Paket, das seine
Sprachen trägt, wie Roslyn und die Testplattform die ihren ausliefern, statt ein Paket je Sprache.
Eine Anwendung, die nur einige davon will, braucht kein anderes Paket, weil .NET diese Entscheidung
schon besitzt:

```xml
<SatelliteResourceLanguages>en</SatelliteResourceLanguages>
```

Gemessen an einem Konsumenten des veröffentlichten Pakets: Ohne sie trägt die Ausgabe der Anwendung
`es/` und `pt-BR/`, ab 0.2.0-preview.67 auch `pt/`; mit ihr keines davon. Die eine Stelle, an der sie nicht gilt, ist eine
PROJEKT-Referenz: Die eigenen Beispiele dieses Repositorys behalten die Satelliten in beiden Fällen,
weil die Eigenschaft filtert, was über ein Paket ankommt.

### Photon-Fenster übernehmen beim Start die Locale der Maschine

*Seit **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol="class PhotonCultureController" src="src/eQuantic.UI.Native.Hosting" -->

Ein aus dem Finder gestarteter GUI-Prozess trägt kein `LANG`/`LC_*`, also startet .NET invariant,
selbst auf einer pt-BR-Maschine. Die Shells lösen die Locale-Wahrheit der Plattform vor dem ersten
Frame auf: `NSLocale.preferredLanguages[0]` als UI-Kultur und `currentLocale` als Formatkultur bei
Apple (dieselbe Trennung, die .NET als `CurrentUICulture` gegen `CurrentCulture` modelliert),
`Locale.getDefault()`, das auf Android beide versorgt, und `PhotonCultureController` kopiert das Paar
auf die Prozess-Statics und malt bei einem späteren `Apply` genau so neu, wie der Theme-Controller bei
einem Moduswechsel neu malt. Weil Photon echtes .NET ohne Transpilation ausführt, funktionieren
`ResourceManager` und Satellitenassemblys dort schon: Eine native Anwendung lokalisiert heute mit
gewöhnlichem resx.

### Der Build schreibt die Accessoren

*Seit **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="EQuanticResourceAccessors" src="src/eQuantic.UI.Sdk" -->

Eine `Strings.resx` ist alles, was eine App schreibt: Der Build schreibt `Strings.Hero_Title` und ihre
Geschwister, die Klasse, die der Designer von Visual Studio schreiben würde, also wird keine
`Strings.Designer.cs` gepflegt, committet oder in der CI verglichen. Es ist der Generator von MSBuild
selbst, im Root-Namespace gefolgt vom Ordner der Datei (`MyApp.Resources.Strings`), mit einer
Eigenschaft je Schlüssel: In einem Schlüssel, der kein Bezeichner ist, wird, was er nicht enthalten
kann, zu `_` (`Hero.Title` wird zu `Hero_Title`). Die Datei einer Kultur (`Strings.pt-BR.resx`)
trägt keine eigenen Schlüssel und bekommt nichts. Der Browser liest dieselben Kataloge, ob die Klasse
vom Build geschrieben oder von Hand gepflegt wurde, also ändert das Löschen eines Designers keine
Seite. Eine `.resx` mit einer `Strings.Designer.cs` daneben behält sie, ebenso ein Projekt auf einem
der beiden SDKs, Web oder nativ.

### Eine Seite trägt nur die Strings, die sie liest

*Seit **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="PageIndexFile" src="src/eQuantic.UI.Compiler" -->

Das Dokument einer Seite bettet die Strings ein, die ihre eigenen Module lesen, und die ihres Layouts, nicht den
ganzen Katalog: die Seiten des Shops tragen keines der Wörter des Back Office, und ein Test kann sagen, dass
ein Wort auf einer Seite fehlt. eqc schreibt neben die Kataloge, welche Strings jede Seite über die Module liest,
die sie erreicht (`page-strings.json`), und die Nutzlast einer Navigation im Client bringt die der nächsten
Seite mit. Ein Katalog enthält nur, was Code liest, den der Browser ausführt, also wird ein String, den nur
Servercode liest (der Betreff einer E-Mail), nie ausgeliefert. Der Katalog des SDK selbst reist vollständig mit
jeder Seite, weil die Komponenten, die die Runtime trägt, ihn lesen. An dem, was eine App schreibt, ändert sich
nichts: eine Seite, die der Build nicht indiziert hat, bekommt den ganzen Katalog, und ein Schlüssel, den der
Browser nicht bekommen hat, wird mit dem Rest seines Katalogs nachgeladen, bevor er als fehlend gemeldet wird.

### Eine Seite spricht resx im Web, Ende zu Ende

*Seit **0.2.0-preview.26***  <!-- eq:since 0.2.0-preview.26 symbol="ResourceAccessorStrategy" -->

Das M0 von Track L: Eine Anwendung schreibt Lokalisierung genau so, wie jede .NET-Anwendung es tut:
ein `Resources/Strings.resx` plus `Strings.pt-BR.resx`, die gewöhnlichen Accessoren (die der Build schreibt),
`string.Format(Strings.Greeting, name)`, und die Seite antwortet in der Kultur der Anfrage auf BEIDEN
Hälften des Web-Ziels.

```mermaid
sequenceDiagram
  participant B as Browser
  participant S as Server
  participant R as Runtime
  B->>S: GET /page + Accept-Language
  S->>S: wählt den Katalog (exakt, Eltern, neutral)
  S-->>B: Shell + window.__EQ_CULTURE__
  B->>R: der Boot installiert die Kultur
  R->>R: hydriert mit DENSELBEN Strings
```

Die Teile, die Form der Theme-Brücke Zug für Zug spiegelnd:

- **`eqc` schreibt Accessoren um, es inlinet sie nie.** `Strings.Hero_Title` kompiliert zu
  `$eq.str("Strings", "Hero.Title")`, denn Inlinen würde die Kultur der Build-Maschine ins Bundle
  einbacken. Die Erkennung geschieht nach FORM (die statischen `ResourceManager`- und
  `Culture`-Eigenschaften des Designers), also funktioniert jedes resx an jeder Stelle des Projekts,
  wie auch immer wer entwickelt es benannt hat.
- **Der Build gibt Kataloge aus den Schlüsseln aus, die die Anwendung wirklich nutzt.**
  `wwwroot/_equantic/strings/neutral.json` plus eine `{culture}.json` je geschriebener Variante, jede
  zur Ausgabezeit gegen die Rückfallkette von .NET FLACHGEKLOPFT: Der Server wählt eine Datei, er
  verschmilzt nie.
- **Der Server inlinet die Antwort.** `UseRequestLocalization` (die ANWENDUNG verdrahtet die
  Verhandlung, das SDK liest nur, was die Middleware gesetzt hat) treibt `<html lang>` und einen
  Shell-Platz `window.__EQ_CULTURE__ = { name, formatName, format, strings }`; der Boot installiert
  ihn VOR der Hydration, sodass der Client genau die Strings auflöst, die der Server gerendert hat.
  `format` sind die eigenen `NumberFormatInfo` und `DateTimeFormatInfo` der Formatkultur, auf jeder
  Seite aus .NET geschrieben, ob die Anwendung einen String zu übersetzen hat oder nicht: Der Browser
  schreibt jede Zahl und jedes Datum und benennt jeden Monat eines Kalenders daraus
  (*Seit 0.2.0-preview.61*). Das `format` einer benannten Kultur steht nicht im Dokument: Es reist in einer
  Datei, die die Shell verlinkt, `/_equantic/shell/culture.<name>.<hash>.js`, für jede Seite in dieser Kultur
  dieselbe, sodass der Browser sie einmal lädt und zwischenspeichert (*Seit 0.3.0-preview.2*). Es trägt den Kalender, in dem die Zahlen eines Datums gezählt werden, an
  .NETs eigenem gemessen, sodass th-TH die thailändisch-buddhistischen Jahre, fa-IR die des persischen
  Kalenders und ar-SA die des Umm-al-Qura-Kalenders schreibt und liest, wie .NET es tut
  (*Seit 0.2.0-preview.69*). Auch das Monatsraster zählt in diesem
  Kalender: `Calendar` und `DatePicker` zeigen, betiteln und blättern den Monat des Kalenders der Kultur,
  und `CultureCalendar` liefert Jahr, Monat und Tag eines Datums darin (*Seit 0.2.0-preview.73*). Die Spalte eines Tages trägt als Kopf die KURZEN Tagesnamen der Kultur, die kurze Breite von CLDR aus der Tabelle, die das SDK mitführt („dom." in pt-PT, „Su" in en-US, „So." in de-DE), auf jedem Host gleich, Windows eingeschlossen (*Seit 0.2.0-preview.80*), die auch die Formatdaten mitführen: Die abgekürzten sind in pt-PT ganze Wörter und passen nicht (*Seit 0.2.0-preview.75*). `Intl` kennt keine kurze Breite, daher überschreibt eine im Browser gewechselte Kultur, deren Daten nicht geholt werden konnten (kein Netz, ein Server ausgefallen), die Spalten mit den abgekürzten Namen von `Intl`, bis die nächste Anfrage die Daten mitbringt.
- **`string.Format` über einem Accessor wird beim Build validiert.** EQ2100 weist Argumente ab, die
  keine Strings sind, dazu Formatspezifizierer und Abweichungen in der Stelligkeit gegen das neutrale
  resx, die M0-Teilmenge von D7 des Plans.

### Eine Seite auf Arabisch oder Hebräisch liest sich von rechts nach links

*Seit **0.2.0-preview.73***  <!-- eq:since 0.2.0-preview.73 symbol="class Directionality" src="src/eQuantic.UI.Primitives" -->

Das Layout-Vokabular spricht schon von Anfang und Ende, nie von links und rechts: `EdgeInsets(Start, Top, End,
Bottom)`, `Positioned.Start`, `TextAlignment.End`, `MainAlign.Start`. So liest sich derselbe Bildschirm in einer
Sprache, die von rechts nach links läuft, richtig, ohne etwas zu schreiben. Der Server schreibt `dir` neben `lang`
aus der UI-Kultur der Anfrage, von der .NET sagt, ob sie von rechts nach links läuft, und ein Kulturwechsel im
Browser setzt es neu, ohne Neuladen. Das Web schreibt jeden Anfang und jedes Ende als logisches CSS, also spiegeln
Padding, Positionen und Ausrichtung mit diesem einen Attribut.

```csharp
// The page reads the way its culture does: nothing to write. A subtree that must read the other way:
Directionality(TextDirection.LeftToRight, new CodeBlock(snippet, "csharp"));

// A back link draws the glyph as it points in English: it turns where the page reads right to left.
var back = Icons.ChevronLeft;

// A glyph of the app's own that points somewhere says so, and turns the same way:
var own = new IconGlyph("back", "M15 6l-6 6 6 6", IconGlyphStyle.Stroke, MatchTextDirection: true);
```

Ein Glyph, der `MatchTextDirection` setzt (Flutters `IconData.matchTextDirection`), wird im Web gespiegelt gezeichnet, wo sein Element von rechts nach links liest. `Icons.ChevronLeft` und `Icons.ChevronRight` setzen es, also zeichnet ein Zurück-Link `ChevronLeft` und er dreht sich, ohne dass die Komponente die Richtung prüft. Innerhalb einer Oberfläche von links nach rechts (Code, eine Tabellenkalkulation, eine Tabelle) bleibt er wie gezeichnet, und Photon zeichnet ihn ungespiegelt. Ein Glyph aus einem Icon-Paket setzt es noch nicht (#1875): die App markiert ihren eigenen mit `MatchTextDirection: true`.

Gesten und Tasten folgen der Richtung auf dieselbe Weise, im Web ohne etwas zu schreiben. Eine horizontale Ziehgeste (ein `Switch`, ein `SwipeableRow`, ein `Slider`, der Größenänderungsrand einer Spalte) und eine horizontale sortierbare Liste zählen „zum Ende hin“. Die Pfeiltasten Links und Rechts von `Tabs`, `RadioGroup`, `SegmentedControl`, `Slider`, `Calendar` und `TreeView` bedeuten vorheriges und nächstes in Leserichtung. Der Offset eines horizontalen `ScrollView` zählt vom Anfang. Eine Komponente wählt nie einen Glyph oder ein Vorzeichen aus `context.TextDirection`: das Web bindet die Richtung dort, wo das Element sitzt.

`Directionality` setzt die Richtung eines Teilbaums, und `context.TextDirection` liest sie: das nächste
`Directionality` oder die der Kultur, wenn es keines gibt. Der Code-Editor, der Codeblock, Diagramme und
Tabellenkalkulationen lesen sich in jeder Sprache von links nach rechts, und eine Tabelle behält ihre Spalten
vorerst von links nach rechts. Photon liest die Richtung und ordnet von links nach rechts an: Text von rechts nach
links auf der nativen Spur kommt nach 1.0.

### Die Sprache zu wechseln rendert neu, es lädt nie neu

*Seit **0.2.0-preview.27***  <!-- eq:since 0.2.0-preview.27 symbol="ICultureController" -->

`ICultureController` ist die Hand der Anwendung an der SPRACHE, in der Form von `IThemeController`,
nach Schnittstellenname aufgelöst, sodass eine Komponente, die einen Umschalter anbietet, nie
erfährt, welches Ziel geantwortet hat. Sie spricht BCP-47-**Namen**, nie `CultureInfo`: Der Kontrakt
überquert in einen Browser, in dem es diesen Typ nicht gibt, und ein Name ist die eine Währung, die
.NET, das Web und beide Mobilplattformen teilen.

- **Web**: `setCulture` holt den Katalog der Kultur nur dann, wenn er nicht schon im Speicher ist, und
  wählt die Datei so, wie der SERVER sie wählt (exakt → Eltern → neutral; die Kette wurde beim Build
  flachgeklopft, die Suche bleibt also flach), und die Daten der Formatkultur aus
  `/_equantic/culture/{name}.json` (*Seit 0.2.0-preview.61*), tauscht sie und rendert über denselben
  Scheduler neu, den `SetState` nutzt. Der Zustand überlebt; nur geänderter Text wird angefasst. Der
  Wechsel überdauert auch die Seite: Der Controller schreibt ASP.NETs **eigenen** Kultur-Cookie, in
  ASP.NETs eigenem Format, sodass die nächste Anfrage schon übersetzt ankommt.
- **Kataloge**: Die Seite nennt die Kataloge, die der Build geschrieben hat, also geht ein Wechsel zu
  einer Sprache ohne eigenen Katalog direkt zu ihrem Elternteil oder zu `neutral.json`, ohne eine Anfrage, die nicht gelingen könnte.
- **Server Actions**: Jeder Aufruf nennt die Kultur seiner Seite, in den Query-Schlüsseln `culture` und
  `ui-culture`, die der `QueryStringRequestCultureProvider` von ASP.NET selbst liest, vor dem Cookie und
  `Accept-Language`. So antwortet ein Handler einer Seite unter `/pt-BR/pricing` auf Portugiesisch, was
  auch immer der Browser bevorzugt, das `UseRequestLocalization` der App wendet sie an, und eine Kultur,
  die die App nicht unterstützt, wird dort abgelehnt wie jede andere.
- **Native**: `PhotonCultureController` realisiert dieselbe Schnittstelle: Die Prozess-Statics ändern
  sich und das Fenster malt neu.
- **`CultureSwitcher`** ist die eingebaute Fläche: ein Segmented Control für zwei oder drei Sprachen,
  darüber hinaus ein Menü, das die aktive Option nach exaktem Namen und dann nach dem Sprachteil
  hervorhebt (eine als `pt-BR` ausgelieferte Seite muss einen `pt`-Eintrag hervorheben).

```csharp
new CultureSwitcher([
    new("en", "English"),
    new("pt-BR", "Português"),
    new("es", "Español"),
])
```

### Ein Formatspezifizierer übersteht die Reise

*Seit **0.2.0-preview.27***  <!-- eq:since 0.2.0-preview.27 symbol="FormatSubset" -->

`{0:C2}`, einmal in C# geschrieben, druckt **R$ 1.234,50** auf einer pt-BR-Seite und **1234,50 €** auf
einer es-Seite, wobei SSR und Client Zeichen für Zeichen übereinstimmen, und ein Kulturwechsel
formatiert live mit den Strings neu. Die D7-Teilmenge: `N`/`F`/`P`/`C`/`D`/`E` mit Präzision, die
Standardbuchstaben für Datum und Zeit, eigene Ziffern- und Datumsschablonen und das nackte `{0}` (das
in .NET NICHT invariant ist, und auch im Browser nicht).

Der Beweis ist die Methode: Die gepinnte Fixture wird **aus echtem .NET generiert**
(`value.ToString(spec, culture)`, sieben Kulturen, gewählt, um sich zu widersprechen) und die
transpilierte Runtime muss sie Byte für Byte reproduzieren, ein geschütztes Leerzeichen
eingeschlossen. Diese Richtung fängt jede Abweichung zur Build-Zeit. `Intl` und .NET lesen
verschiedene ICU-Builds und legen eine Zahl nach verschiedenen Tabellen aus: `Intl` schreibt die
eigenen Ziffern von ar-EG, wo .NET ASCII-Ziffern schreibt, ein geschütztes Leerzeichen, wo das
Währungsmuster von .NET ein normales hat, und zwei Stellen für `N`, wo .NET auf ICU drei liest. Also
zeichnet der Browser jede Zahl und jedes Datum aus den eigenen `NumberFormatInfo` und
`DateTimeFormatInfo` der Kultur, die der Server mit der Seite sendet, und `Intl` legt nur eine Kultur
aus, zu der ohne Server zum Fragen gewechselt wurde (*Seit 0.2.0-preview.61*).

Was sich nicht einigen kann, wird beim Build abgelehnt, nie angenähert: **EQ2100** weist Ausrichtung
und Spezifizierer außerhalb der Teilmenge in einer resx-Schablone ab; **EQ2101** hält die Platzhalter
jeder Übersetzung gegen das neutrale resx, sodass ein pt-BR-String, der `{2}` verlangt, wo neutral
`{0}`/`{1}` hat, den Build scheitern lässt, statt nur für brasilianische Leserinnen zu werfen.

Der Umfang, klar gesagt: Das Versprechen exakter Übereinstimmung für STRINGS gilt für die Kulturen,
die die Anwendung ausliefert, und eine zur Laufzeit verhandelte Kultur ohne geschriebenen Katalog
fällt auf die neutralen Strings zurück. Ihre FORMATE sind die der Kultur der Anfrage, welche Kataloge
auch existieren, aus den Daten geschrieben, die der Server sendet, deterministisch und nie
browserabhängig; eine Seite ohne installierte Kultur formatiert in der invarianten Kultur
(*Seit 0.2.0-preview.61*).

### Zwei Kulturen in einem Fenster

*Seit **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="class WindowCultureTests" src="tests/eQuantic.UI.Native.Engine.Tests" -->

Die Web-Hälfte dieser Geschichte ist eine Anfrage: eine Kultur hinein, SSR und Hydration stimmen
überein. Ein Fenster hat keine Anfrage, ein Wechsel dort hat also drei Gelenke, die das Web nie hat:
Die Plattform entscheidet die Anfangs-Locale, jemand kopiert sie auf die Statics von .NET, und der
Baum muss NEU BAUEN, damit die Änderung die Pixel erreicht.

Eine Komponente sagt nichts davon. Der Abschnitt Language des Studio-Beispiels ist ein gewöhnlicher
`CultureSwitcher`, der `ICultureController` aus dem Kontext auflöst und keine Plattform nennt... die
gleiche Klasse, die der Browser rendert. Eine Kultur anzuwenden schreibt beide Statics (das Paar aus
D13: Ressourcen und Formate sind getrennte Entscheidungen) und malt das Fenster neu, der Wechsel landet
also im nächsten Frame, mit jedem Bit Seitenzustand unversehrt.

Der Screenshot-Pfad rendert es auf beide Weisen, und das hat den Meilenstein geschlossen: ohne
Argument zeigt das Fenster das Paar der MASCHINE (eine englische Oberfläche mit portugiesischen
Formaten, auf einem so eingestellten Mac), und mit `--culture pt-BR` zeigt es Marcado, Ativado,
Planilha neben R$ 1.234,50.

> Das Beispiel zu schreiben fand den Fehler, den die Tests nicht finden konnten: Der Host registrierte
> nur den konkreten Controller, also löste eine Komponente, die die SCHNITTSTELLE verlangte, null auf,
> und der Umschalter schaltete nichts um. Zwei Registrierungen, eine Instanz. Eine Fähigkeit, die
> niemand in einem echten Fenster auflöst, ist eine Fähigkeit, die nicht funktioniert.

### Eine neue Anwendung wird lokalisiert geboren

*Seit **0.2.0-preview.28***  <!-- eq:since 0.2.0-preview.28 symbol="CountedTimes" src="src/eQuantic.UI.Templates" -->

`dotnet new equantic-app` erzeugt, was diese Seite predigt: ein `Resources/Strings.resx` mit
seinem `pt-BR`-Satelliten und dem gewöhnlichen Designer-Accessor, einen `CultureSwitcher` auf der
Startseite und die ganze Geschichte in einer Zeile,
`string.Format(Strings.CountedTimes, _count)`. Das erste Projekt einer Entwicklerin antwortet in zwei
Sprachen, bevor sie Code geschrieben hat, und das ist der günstigste Moment zu lernen, dass
UI-Strings nie festverdrahtet werden. Siehe [Erste Schritte](GettingStarted-de) für das vollständige
Scaffold.

### Einem Crawler wird gesagt, welche URL welche Sprache ist

*Seit **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="UseAlternateLinks" src="src/eQuantic.UI.Server" -->

Eine Website zu übersetzen und die Übersetzungsgruppe nie zu deklarieren, so rankt eine lokalisierte
Website stillschweigend gegen sich selbst. Eine anwendungsweite Richtlinie,
`options.UseAlternateLinks(AlternateUrls.PathPrefix(), "en", "pt-BR", "es")`, setzt den ganzen
`rel="alternate" hreflang`-Satz plus `x-default` in den Head jeder Seite, mit erzwungenen Regeln für
Gegenseitigkeit und absolute URLs, statt sie der Anwendung zu überlassen. Siehe
[Server-Integration](ServerIntegration-de#hreflang-eine-richtlinie-jede-seite).

### Die Sprache reitet auf der URL

*Seit **0.2.0-preview.36***  <!-- eq:since 0.2.0-preview.36 symbol="UseCultureRoutes" src="src/eQuantic.UI.Server" -->

Eine öffentliche Website will jede Übersetzung an ihrer eigenen Adresse (`/pt-BR/pricing`), weil das
die einzige Form ist, die ein Crawler als Übersetzung indexiert und die eine Leserin teilen kann.
Eine Deklaration tut es:

```csharp
builder.Services.AddUI(options => options
    .ScanAssembly(typeof(Program).Assembly)
    .UseCultureRoutes("en", "pt-BR", "es"));   // die erste wird ohne Präfix ausgeliefert
…
app.UseRequestLocalization();                  // ASP.NETs eigene Middleware, schon konfiguriert
app.MapUI();
```

Nichts darin ist eigene Maschinerie des SDK. `UseCultureRoutes` füllt die
`RequestLocalizationOptions` der Plattform aus dieser Liste (Standardkultur, unterstützte Kulturen
und der `RouteDataRequestCultureProvider` von ASP.NET zuerst gesetzt) und registriert eine
`culture`-Routen-Einschränkung, sodass jede Seite (eine `[Page]` oder ein `MapPage<T>`) auch unter
`/{culture:culture}/…` gemappt wird. Von dort:

- **`/pt-BR/pricing` rendert in pt-BR**, und das Segment gewinnt über den Cookie und
  `Accept-Language`: Eine URL, die eine Sprache nennt, ist ein Versprechen darüber, was die Seite
  sagt.
- **Jede anwendungsinterne href trägt die Sprache**: Die Autorin schreibt `/about` einmal, und Server
  und Browser geben beide `/pt-BR/about` aus, während die Leserin auf Portugiesisch liest. Ein `Link`,
  ein `TextRun`, der verlinkt, und ein Markdown-Link ebenso (ein Run und ein Markdown-Link *seit
  0.2.0-preview.60*: Sie behielten das Ziel wie geschrieben), und jeder interne wird beim Hover
  vorgewärmt. Absolute URLs, protokollrelative (`//cdn…`), Anker und `mailto:` werden in Ruhe
  gelassen.
- **`/fr/pricing` ist ein 404**, nicht Englisch unter einer französischen Adresse: Die Einschränkung
  lässt genau die Präfixe zu, die Sie genannt haben.
- **Ein nacktes `/pricing`, auf Portugiesisch verlangt** (der Cookie, den `CultureSwitcher` schreibt,
  oder `Accept-Language`), wird (302) nach `/pt-BR/pricing` umgeleitet, sodass das, was gesehen,
  geteilt und als Lesezeichen gesetzt wird, immer seine Sprache nennt. Die Standardkultur behält ihre
  nackten URLs.
- **Die Sprache zu wechseln ist eine Navigation**: `CultureSwitcher` geht zur gleichen Seite an ihrer
  anderen Adresse, über den Router, ohne Neuladen.
- **`hreflang` und `x-default`** kommen aus derselben Karte ohne zweite Deklaration, und ein
  `canonical`, das eine Seite von Hand geschrieben hat, wird auf dem Weg hinaus lokalisiert, sodass
  es einen Crawler nie auf die falsche Übersetzung zeigt.

Eine Anwendung, die die Middleware mit der Lambda-Überladung konfiguriert
(`app.UseRequestLocalization(o => …)`), baut ihre Optionen inline und sieht nichts aus der DI, geben
Sie ihr dort also dieselbe Liste mit `o.UseCultureRoutes("en", "pt-BR", "es")`.

## Noch Entwurf (Track L, `docs/I18N-PLAN.md`)

Satelliten unter NativeAOT sind geklärt: Ein ausführbares Gestell
(`scripts/verify-aot-satellites.sh`) veröffentlicht ein natives Binary gegen die
Komponentenbibliothek und weigert sich zu bestehen, solange nicht en, pt-BR und es alle mit der
ÜBERSETZUNG antworten, denn ein verlorener Satellit stürzt nicht ab, er antwortet stillschweigend auf
Englisch, also vergleicht die Prüfung gegen die erwarteten Übersetzungen.

Noch vor uns: das Aufteilen der Kataloge je Seite, Pluralformen jenseits von zwei und ein
`IHandleMetadata`, das bei einem Kulturwechsel erneut läuft. RTL und die Schriftabdeckung je
Schriftsystem sind ausdrücklich andere Spuren.
