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
        TextInput(_email, email => SetState(() => _email = email), label: "Email"),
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

Photon hat einen UI-Thread pro Prozess, wie eine App, also führe die Tests, die darauf messen,
einzeln aus. In xUnit ist das eine Zeile im Testprojekt:

```csharp
[assembly: CollectionBehavior(DisableTestParallelization = true)]
```

Ein Tester, der von einem zweiten Thread gepumpt wird, während ein anderer eingehängt ist, schlägt fehl
und sagt, warum.

## Noch nicht

- Arbeit, die eine Komponente in `OnMount` beginnt und nach einem `await` beendet, setzt ihren Zustand
  auf dem Thread, auf dem das `await` fortsetzt. Die Serverdaten einer Seite kommen über
  `PumpPageAsync`, das der Tester zu Ende führt.
- Der Tester navigiert nicht: Einem Link ohne eigenen Tipp-Handler folgt der Browser, also schlägt
  `Tap` darauf fehl und sagt, dass nichts den Tipp behandelt.

Die Beispiele auf dieser Seite sind die Tests in `tests/eQuantic.UI.Testing.Tests/DocumentedShapesTests.cs`
und `tests/eQuantic.UI.Native.Testing.Tests/DocumentedMeasurementTests.cs`, die bei jedem Build laufen:
Die Seite ist von ihnen kopiert.
