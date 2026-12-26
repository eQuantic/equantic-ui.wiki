# Komponententests

> 🌐 Diese Seite auf: [English](Testing) · [Português](Testing-pt-BR) · [Español](Testing-es) · [Français](Testing-fr) · **Deutsch**

*Seit **0.2.0-preview.68***  <!-- eq:since 0.2.0-preview.68 symbol="class ComponentTester" src="src/eQuantic.UI.Testing" -->

`eQuantic.UI.Testing` zeichnet eine Komponente so, wie ein Browser sie empfängt, ohne Browser, damit
Ihre Tests sie steuern und lesen können, was sie zeigt. Es funktioniert in einem gewöhnlichen xUnit-,
NUnit- oder MSTest-Projekt: Es gibt kein Fixture zu kopieren, und es hängt von keinem Test-Framework
ab, also prüfen Sie mit Ihrem eigenen.

Ein Test findet ein Steuerelement über den **Namen, den ein Screenreader ansagt**, so wie ein Mensch
es findet, der die Seite nicht sieht, und nie über eine Klasse oder eine Position im Markup. Ein so
geschriebener Test besteht weiter, wenn sich das Layout ändert, und schlägt fehl, wenn sich die
Beschriftung ändert.

## Einrichten

Ein Testprojekt referenziert Ihre App und das Paket:

```bash
dotnet new xunit -n MyApp.Tests
dotnet add MyApp.Tests package eQuantic.UI.Testing
dotnet add MyApp.Tests reference MyApp
```

## Eine zustandslose Karte

Die Komponente, in Ihrer App:

```csharp
public sealed class ProfileCard(string name, string role) : StatelessComponent
{
    public override VisualNode Build(ComponentContext context) => Card(Column(gap: Space.S2, children:
    [
        Text(name, TypeRole.Title, headingLevel: 2),
        Text(role, TypeRole.BodyM),
    ]));
}
```

Der Test:

```csharp
[Fact]
public void AStatelessCard()
{
    using var tester = new ComponentTester();

    tester.Pump(new ProfileCard("Ana Lima", "Engineer"));

    var name = tester.Find("Ana Lima");
    Assert.Equal(SemanticRole.StaticText, name.Role);
    Assert.Equal(2, name.HeadingLevel);
    Assert.Equal(["Ana Lima", "Engineer"], tester.Semantics.Select(stop => stop.Name));
}
```

## Ein Formular mit Zustand

```csharp
public sealed class SignupForm : StatefulComponent
{
    private string _email = "";
    private string? _welcome;

    public override VisualNode Build(ComponentContext context) => Column(gap: Space.S3, children:
    [
        TextInput(_email, email => SetState(() => _email = email), title: "Email"),
        Button("Sign up", onPressed: () => SetState(() => _welcome = $"Welcome, {_email}")),
        Text(_welcome ?? ""),
    ]);
}
```

```csharp
[Fact]
public void AStatefulForm()
{
    using var tester = new ComponentTester();
    tester.Pump(new SignupForm());

    tester.EnterText("Email", "ana@example.com");
    tester.Tap("Sign up");
    tester.Pump();

    Assert.Equal("ana@example.com", tester.Find(SemanticRole.TextField, "Email").Value);
    Assert.Equal(SemanticRole.StaticText, tester.Find("Welcome, ana@example.com").Role);
}
```

`Tap` und `EnterText` zeichnen nichts: Wie ein Browser zeichnet der Tester den nächsten Frame, wenn
Sie ihn darum bitten, mit `Pump()`. `HasScheduledFrame` sagt Ihnen, ob ein `SetState` einen
angefordert hat.

## Eine Seite, die Serverdaten lädt

```csharp
public interface IDownloads
{
    Task<long> CountAsync(CancellationToken cancellationToken);
}

[Page("/downloads")]
public sealed class DownloadsPage : StatelessComponent, IServerPrefetch
{
    private long _downloads;

    [ServerOnly]
    public async Task PrefetchAsync(IServiceProvider services, CancellationToken cancellationToken) =>
        _downloads = await services.GetRequiredService<IDownloads>().CountAsync(cancellationToken);

    public override VisualNode Build(ComponentContext context) => Text($"Downloads: {_downloads:N0}");
}
```

```csharp
private sealed class FakeDownloads(long count) : IDownloads
{
    public Task<long> CountAsync(CancellationToken cancellationToken) => Task.FromResult(count);
}

[Fact]
public async Task APageThatLoadsServerData()
{
    var services = new ServiceCollection()
        .AddSingleton<IDownloads>(new FakeDownloads(675_617))
        .BuildServiceProvider();
    using var tester = new ComponentTester(culture: new CultureInfo("pt-BR"), services: services);

    await tester.PumpPageAsync(new DownloadsPage());

    Assert.Equal(SemanticRole.StaticText, tester.Find("Downloads: 675.617").Role);
}
```

`PumpPageAsync` fragt jede `IServerPrefetch`-Komponente, die die Seite erreicht, nach ihren Daten,
eine nach der anderen und mit den Diensten, die Sie übergeben haben, bevor es zeichnet, und ebenso
eine Komponente, die die Daten mitbringen (eine Karte pro Zeile einer Liste, die die Seite geladen
hat). Eine Seite, die nach fünf Runden noch Daten anfordert, lässt den Test fehlschlagen und nennt,
wer sie angefordert hat: Der Server hätte die Standardwerte gezeichnet.

### Ein Tippen ändert die Seite

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class LoadedData" src="src/eQuantic.UI.Web" -->

Was eine Seite geladen hat, bleibt in den folgenden Bildern bei ihr, wie im Browser, und ein Test macht von dort aus
weiter:

```csharp
await tester.PumpPageAsync(new CatalogPage());

tester.Tap("Neueste zuerst");
tester.Pump();

Assert.Equal(SemanticRole.StaticText, tester.Find("beta: 20").Role);
```

Eine Komponente, die lädt, behält ihre Daten, solange die Seite ihr dieselben Argumente übergibt, wohin ihr `Key` sie
auch bewegt. Ohne `Key` zeigt eine, die erhält, womit eine andere der Seite geladen wurde, die Daten dieser anderen.
Ein Argument, das die Seite ändert, gehört der Seite.

Der Browser kann kein Prefetch ausführen, also wird für eine Komponente, die ein Tippen hinzufügt, nichts geladen. Mit
einem eigenen `Key` zeichnet sie ihre Standardwerte, und das ist der Fall zum Testen. Ohne `Key` zeigt sie die Daten der
Komponente, deren Platz sie einnimmt.

Eine Komponente, die Ihr Testprojekt deklariert, ein Stellvertreter, wird nicht vom SDK gebaut. Nichts sagt also, welche
ihrer Member die Seite ihr übergibt, und alle zählen. Erzeugt ein Stellvertreter für sich selbst eine Uhrzeit oder eine
Id, sieht jede neue Instanz wie eine andere Komponente aus, und er behält seine Daten nur an seinem eigenen Platz: Geben
Sie ihm einen `Key`, damit sein Platz ihm folgt.

## Was ein Tester beantwortet

| Member | Was es ist |
|---|---|
| `Pump(root)` | Bindet eine Komponente ein und zeichnet ihren ersten Frame. |
| `Pump()` | Zeichnet den nächsten Frame: baut, was ein `SetState` markiert hat. |
| `PumpPageAsync(page)` | Lädt die Serverdaten einer Seite und zeichnet dann ihren ersten Frame. |
| `Tap(name)`, `Tap(role, name)` | Tippt das Steuerelement an, das unter diesem Namen angesagt wird. |
| `EnterText(name, text)` | Tippt in das Textfeld, das unter diesem Namen angesagt wird, und ersetzt seinen Text. |
| `Find(name)`, `Find(role, name)` | Das eine `Announcement` mit diesem Namen. |
| `Semantics` | Alles, was ein Screenreader ansagt, in Lesereihenfolge. |
| `Html` | Das Markup des aktuellen Frames, so wie der Server es schreibt. |
| `Css` | Das atomare Stylesheet, mit dem das Markup des Frames geschrieben ist: die Regel jeder Klasse, die es nennt, damit ein Test liest, wie eine Komponente aussieht. Seit 0.2.0-preview.69. |
| `HasScheduledFrame` | Ob ein `SetState` einen noch nicht gezeichneten Frame angefordert hat. |
| `Dispose()` | Baut den Baum ab, damit jedes `OnUnmount` läuft. |

Ein `Announcement` spricht in den Worten des Vokabulars: eine `SemanticRole`, ein Name, ein Wert, und
ob es deaktiviert, angehakt, ausgewählt, aufgeklappt oder aktuell ist, und seine Überschriftenebene.
Es nennt nie ein ARIA-Attribut, also liest Ihr Test dasselbe, was auch immer das Web dafür schreibt.

Wenn nichts einen Namen ansagt oder mehr als ein Halt ihn ansagt, schlägt der Aufruf fehl und listet
alles auf, was angesagt **wird**: Das ist der Name, den Sie schreiben.

Ein Tester wird mit dem gebaut, was variiert, jedes optional:

```csharp
new ComponentTester(
    theme: MaterialTheme.FromSeed(Color.FromRgb(0x67, 0x50, 0xA4)),  // eQuantic.UI.Material; the SDK's theme when omitted
    culture: new CultureInfo("pt-BR"),                   // the invariant culture when omitted
    width: 400,                                          // dp; 1280 when omitted
    density: Density.Compact,
    services: services);                                 // what a page's prefetch resolves
```

Ohne Kultur liest ein Test auf jeder Maschine dasselbe.

### Die Einstellungen, die eine Komponente liest

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="ThemeMode mode = ThemeMode.Light" src="src/eQuantic.UI.Testing/ComponentTester.cs" -->

Eine Komponente, die die Einstellungen der Person oder den Modus der App aus ihrem Kontext liest, wird in jeder davon getestet:

```csharp
new ComponentTester(
    reducedMotion: true,      // context.ReducedMotion; false, wenn ausgelassen
    mode: ThemeMode.Dark);    // context.AppMode; hell, wenn ausgelassen
```

### Ob ein Button eingeschaltet ist

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="aria-pressed" src="src/eQuantic.UI.Testing" -->

Ein Button, der umschaltet, ein Filter-Chip oder ein `Pressable`, dessen `selected` Sie angeben, sagt es
mit demselben `Selected`, das ein Tab oder eine Option hat: `true`, wenn er eingeschaltet ist, `false`,
wenn er ausgeschaltet ist, und `null` bei einem Button, der nichts umschaltet, also liest ein Test auf
einem gewöhnlichen Button nie „aus“.

```csharp
public sealed class Filters : StatefulComponent
{
    private bool _income = true;

    public override VisualNode Build(ComponentContext context) => Row(gap: Space.S2, children:
    [
        Pressable(Text("Income"), () => SetState(() => _income = !_income), selected: _income),
        Button("Apply", onPressed: () => { }),
    ]);
}

[Fact]
public void AFilterThatIsOn()
{
    using var tester = new ComponentTester();
    tester.Pump(new Filters());
    Assert.True(tester.Find("Income").Selected);

    tester.Tap("Income");
    tester.Pump();

    Assert.False(tester.Find("Income").Selected);
    Assert.Null(tester.Find("Apply").Selected);
}
```

## Wie er zeichnet

Jeder Frame wird gezeichnet, wie eine laufende App einen zeichnet. Der Tester hält den Baum im
`BuildOwner` des Vokabulars selbst, also behält eine zustandsbehaftete Komponente in einer Seite ihren
Zustand von einem Frame zum nächsten, `OnMount` läuft einmal, wenn der erste Frame endet, und ein
Frame baut nur, was ein `SetState` markiert hat. Der Frame wird vom selben Web-Realisierer abgesenkt,
den der Server verwendet, also ist `Html` das Markup, das ein Browser empfängt, und `Semantics` wird
aus den Barrierefreiheitsattributen darin gelesen, so wie der Screenreader des Browsers sie liest.
Was die Seite verbirgt, wird nicht angesagt: ein als verborgen markierter Teilbaum und der Arm eines
`AdaptiveNode`, den die Breite des Viewports nicht zeigt.

## Was Photon anordnet

*Seit **0.2.0-preview.68***  <!-- eq:since 0.2.0-preview.68 symbol="class PhotonTester" src="src/eQuantic.UI.Native.Testing" -->

Wenn deine App auch über Photon ausgeliefert wird, beantwortet `eQuantic.UI.Native.Testing` die andere
Frage, die eine Komponente zweimal beantwortet: wo jeder Knoten landet und wie sein Text umbricht, so wie
eine native Shell ihn anordnet, ohne Fenster und ohne GPU. Es ist ein eigenes Paket, damit das
Testprojekt einer reinen Web-App die native Engine nie wiederherstellt.

```bash
dotnet add MyApp.Tests package eQuantic.UI.Native.Testing
```

Das Paket ist experimentell, wie [die native Spur](Photon-de#die-native-spur-ist-in-10-experimentell)
es ist, also sagt das Testprojekt in seiner eigenen Projektdatei, dass es das Paket nutzen will:

```xml
<NoWarn>$(NoWarn);EQX0001</NoWarn>
```

Dieselbe Karte, gemessen in der Breite eines Desktops und in der eines Telefons:

```csharp
[Theory]
[InlineData(1280f, 1)]
[InlineData(360f, 2)]
public void ACardOnPhoton(float width, int lines)
{
    using var tester = new PhotonTester(width: width, height: 640);

    tester.Pump(new ProfileCard("Ana Lima", "Principal Engineer, Platform Reliability and Developer Experience"));

    var role = tester.Find("Principal Engineer, Platform Reliability and Developer Experience");
    Assert.Equal(lines, role.Text!.Lines.Count);
    Assert.True(role.Bounds.Right <= tester.Root.Bounds.Right);
}
```

`Find` nimmt den Namen, den ein Screenreader ansagt, denselben, unter dem `ComponentTester` das
Steuerelement im Web findet, und antwortet mit einem `MeasuredNode`: dem angeordneten Knoten, seinen
`Bounds` in dp von der oberen linken Ecke des Viewports aus, den `Lines` seines `Text`, wenn er Text ist,
und seinen `Children`. `Root` ist die ganze Seite und `Layers` jeder offene Dialog, jedes Menü und jedes
Blatt. Eine Messung, die du behältst, bleibt nach dem nächsten `Pump()` das, was ihr Frame gemessen hat.

Ein `PhotonTester` nimmt das Theme, die Kultur, `width` und `height` in dp, die Dichte, den Modus des
Themes und die Textskalierung, jedes optional. Text wird mit den Ersatzmetriken der Engine selbst
gemessen und als ein Balken pro Zeile gezeichnet, so wie Flutters Tests jedes Glyph als Kasten zeichnen,
also ist ein Kasten, den du auf einem Mac festhältst, der Kasten, den die CI unter Linux misst.
`ReadPixelsSrgb()` malt den Frame auf der CPU, über das Referenz-Backend, an dem die Goldens des SDK
selbst gemessen werden.

Ein `PhotonTester` nennt auch, was die Person ihrem System gesagt hat: `contrast` (ein `ContrastLevel`: `Standard`, wenn ausgelassen, oder `Medium` oder `More`, um das Paar eines Tokens für diese Stufe zu zeichnen) und `reducedMotion` (false, wenn ausgelassen) neben `mode` und `typeScale`, jedes mit einer Eigenschaft gleichen Namens, und eine getestete Komponente liest das letzte als `context.ReducedMotion`. Ein `ComponentTester` nimmt ebenfalls `reducedMotion`, und das Markup, das er zeichnet, ist das, was die Seite des Servers für diese Antwort trüge.

Photon hat einen UI-Thread pro Prozess, wie eine App, also führe die Tests, die darauf messen,
einzeln aus. In xUnit ist das eine Zeile im Testprojekt:

```csharp
[assembly: CollectionBehavior(DisableTestParallelization = true)]
```

Ein Tester, der von einem zweiten Thread gepumpt wird, während ein anderer eingehängt ist, schlägt fehl
und sagt, warum.

### Eine Textgröße, die die Plattform mit ihrer eigenen Funktion setzt

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="platformTypeSize" src="src/eQuantic.UI.Native.Testing" -->

```csharp
// Android's answers at a font scale of 1.3, for Material's 14 and 45.
var tester = new PhotonTester(MaterialTheme.Instance, typeScale: 1.3f,
    platformTypeSize: size => size switch { 14 => 18.8f, 45 => 45, _ => size * 1.3f });
```

`typeScale` allein lässt jede Größe um diesen Faktor wachsen. `platformTypeSize` nennt die Größe, die die Plattform selbst einem Text gegebener Größe gibt, sodass ein Test die Kurve einer Plattform auf jeder Maschine ausführt: ein Stil, der nach `TypeScaling.Platform` wächst, wird auf diese Antwort gesetzt, und ein `Linear`- oder `Stops`-Stil liest den Faktor. Die Eigenschaft `TypeScale` des Testers ist der aus beiden gebaute `TypeScale`.

### Was Photon ansagt

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="IReadOnlyList<SemanticNode> Semantics" src="src/eQuantic.UI.Native.Testing" -->

`Semantics` listet, was eine Photon-Shell VoiceOver, TalkBack oder Narrator im letzten Frame übergibt, in
Lesereihenfolge. Jeder Halt ist ein `SemanticNode`: seine Rolle, sein Name in `Label`, sein Wert und
dieselben Zustände, die ein `Announcement` hat, also ist die Frage, die Sie dem Web stellen, die, die Sie
hier stellen.

```csharp
using var tester = new PhotonTester(width: 360, height: 640);
tester.Pump(new Filters());

Assert.True(tester.Semantics.Single(stop => stop.Label == "Income").Selected);
```

## Eine Seite, die hydriert

*Seit **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="class HydrationAssert" src="src/eQuantic.UI.Testing" -->

```csharp
public sealed class SiteFactory : WebApplicationFactory<Program>;

public class CataloguePageTests(SiteFactory site) : IClassFixture<SiteFactory>
{
    [Fact]
    public Task TheCatalogueHydratesAsTheServerDrewIt() => HydrationAssert.PageAsync(site, "/catalogue");
}
```

Der Tester oben zeichnet eine Komponente so, wie der Server sie zeichnet. Eine Seite muss auch überstehen, dass der Browser sie übernimmt, und dort sind die Seiten einer echten Site kaputtgegangen, während jeder Test des Server-HTML bestand: eine Beschriftung, die der Browser leer zeichnete, eine Symbolgröße, die der Browser ablehnte, ein Text, den ein statisches Feld in der Sprache der ersten Anfrage behielt, ein Pfad, den der Server auf eine andere Seite umschrieb als die, die der Router des Browsers wählte.
`HydrationAssert.PageAsync` stellt die App auf einem Port der Maschine bereit, lädt die Seite wie ein Browser, führt ihre eigenen Skripte gegen das Markup des Servers aus und wirft eine `HydrationException`, die nennt, das Aufschlussreichste zuerst:

- einen Fehler, den die Seite gemeldet hat (eine Komponente, die im Browser geworfen hat, eine Symbolgröße, die er ablehnte);
- den Router des Browsers, der für den Pfad eine andere Seite wählt als die, die der Server gezeichnet hat;
- eine Seite, die der Browser überzeichnet statt übernommen hat, und warum;
- einen Text, den die Seite gelesen hat und den kein Katalog enthält;
- jeden Text, jedes Attribut und jedes Element, das der Browser anders gezeichnet hat als der Server, mit der Stelle und beiden Werten: `the text of div#app > section > p was 'Our cakes' on the server and '' in the browser`.

Eine Seite, die so hydriert, wie der Server sie gezeichnet hat, gibt ihren `HydrationReport` zurück. Die Seite läuft in happy-dom, dem DOM, in dem die Tests der Runtime selbst laufen, unter dem eingebetteten bun, mit dem die App gebaut wurde: Das Testprojekt referenziert das Projekt der App und `eQuantic.UI.Testing` und installiert nichts sonst, kein Node, kein npm, keinen Browser. Der Build des Pakets findet den bun anhand der App, die das Testprojekt referenziert.

- **Die Factory wird von Kestrel bedient**, da die Skripte einer Seite über einen Socket geholt werden. Übergeben Sie sie an `HydrationAssert`, bevor etwas sie im Speicher startet (ein Client, den sie erzeugt hat), oder rufen Sie vorher `UseKestrel()` darauf auf, wie es die Factory oben in ihrem Konstruktor tun kann.
- **Das Fenster ist 1280 Pixel breit**, sofern `HydrationOptions.Width` nichts anderes sagt, was den Zweig jedes adaptiven Knotens bestimmt, und die Seite hat dreißig Sekunden zum Laden (`HydrationOptions.Timeout`).
- **Klassen in anderer Reihenfolge und die `data-eq-*`-Marker der Runtime selbst sind kein Unterschied.**
- **Ein Frame bleibt leer.** Ein `WebFrame`, den die Seite zeichnet, hat ein Fenster an seiner Adresse, wie in
  einem Browser, mit einem leeren Dokument: Von der Adresse wird nichts abgerufen, und was die Seite ihm schickt,
  erreicht ein Dokument, das nichts hört. Der Frame selbst wird wie jedes andere Element verglichen, seine Adresse
  und seine Größe eingeschlossen.
- **Der Browser kann Cookies halten.** `HydrationOptions.Cookies` nennt die Cookies, die der Browser für den Ursprung
  der Seite hält, bevor er sie anfordert: Sie gehen mit ihrer Anfrage und mit jeder Anfrage, die die Seite stellt,
  sobald sie gezeichnet ist, ihre Server Actions eingeschlossen. Eine Weiterleitung unterwegs wird verfolgt, wie ein
  Browser sie verfolgt, und ein Cookie, den sie setzt, erreicht die Seite, zu der sie führt, mit seinem `HttpOnly`,
  sodass kein Skript der Seite ihn liest: Eine Seite, die für einen Editor hinter einem Vorschaulink gezeichnet wird,
  wird über diesen Link getestet. Ein Secure-Cookie erreicht die Seite unter der Adresse der Maschine selbst, wo der
  Test sie ausliefert und ein Browser ihn ebenfalls sendet. Ein Name, der kein Cookie-Name ist, oder ein Wert mit einem
  Leerzeichen, einem Komma, einem Semikolon, einem Backslash oder einem Steuerzeichen, ob für sich oder in
  Anführungszeichen, wird abgelehnt, bevor etwas ausgeliefert wird.

Die Fälle stehen in `tests/eQuantic.UI.Testing.Tests/HydrationAssertTests.cs`, über den Seiten von `tests/HydrationSite`.

### Die Einstellungen des Browsers selbst

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="SystemMode" src="src/eQuantic.UI.Testing/HydrationOptions.cs" -->

- **Der Browser kann um weniger Bewegung bitten.** `HydrationOptions.ReducedMotion` ist das, was der Browser zur Einstellung der Person meldet, false, wenn nichts gesagt wird. Die Seite hydriert mit der Bewegung, wie der Server sie geschrieben hat, da der Server sie nicht kennen kann, und stellt sich gleich danach auf das ein, was der Browser meldet; `HydrationReport.Html` ist der Body der Seite, sobald sie sich eingestellt hat, sodass ein Test liest, was die Person sieht.
- **Das System des Browsers kann dunkel sein.** `HydrationOptions.SystemMode` ist der Modus, den der Browser vom System der Person meldet, hell, wenn nichts gesagt wird. Eine Seite, für die niemand einen Modus gewählt hat, wird hell ausgeliefert, hydriert, wie sie ausgeliefert wurde, und stellt sich ein: Was [den Modus zeigt](DesignSystem-de#eine-komponente-zeigt-den-modus), sagt in `HydrationReport.Html` dunkel.

## Noch nicht

- Arbeit, die eine Komponente in `OnMount` beginnt und nach einem `await` beendet, setzt ihren Zustand
  auf dem Thread, auf dem das `await` fortsetzt. Die Serverdaten einer Seite kommen über
  `PumpPageAsync`, das der Tester zu Ende führt.
- Der Tester navigiert nicht: Einem Link ohne eigenen Tipp-Handler folgt der Browser, also schlägt
  `Tap` darauf fehl und sagt, dass nichts den Tipp behandelt.

Die Beispiele auf dieser Seite sind die Tests in `tests/eQuantic.UI.Testing.Tests/DocumentedShapesTests.cs`
und `tests/eQuantic.UI.Native.Testing.Tests/DocumentedMeasurementTests.cs`, die bei jedem Build laufen:
Die Seite ist von ihnen kopiert.
