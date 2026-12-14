# Erste Schritte

> 🌐 Diese Seite auf: [English](GettingStarted) · [Português](GettingStarted-pt-BR) · [Español](GettingStarted-es) · [Français](GettingStarted-fr) · **Deutsch**

> Noch nichts installieren? **[Probieren Sie es im Playground](https://ui.equantic.tech/playground)**,
> derselbe Compiler, in Ihrem Browser.

Drei Befehle, kein Node, keine Bundler, kein JavaScript:

```bash
dotnet new install eQuantic.UI.Templates
```

```bash
dotnet new equantic-app -n MeineApp
```

```bash
cd MeineApp && dotnet run
```

Öffnen Sie die ausgegebene URL: eine mit Theme gestaltete, serverseitig gerenderte Seite mit einem
Zähler. Drücken Sie **Count**, und die Zahl steigt ohne eine Anfrage an den Server: Der Build hat die
Seite für Sie nach JavaScript kompiliert, mit einer Toolchain, die im SDK mitgeliefert wird.

## Der Code, den Sie gerade ausgeführt haben

Die Seite ist `Pages/HomePage.cs`. Hier ist ihr Kern; die vollständige Datei zeichnet außerdem einen
Titel, eine Hintergrundbox, den Sprachumschalter und eine Zeile, die die Klicks zählt:

```csharp
[Page("/", Title = "MeineApp")]
public sealed class HomePage : StatefulComponent
{
    private int _count;

    public override VisualNode Build(ComponentContext context)
    {
        var theme = context.Theme;

        return Column(gap: Space.S4, children: [
            Text(Strings.Tagline, TypeRole.BodyM, theme.TextSecondary),
            Row(gap: Space.S3, children: [
                StatTile("Count", $"{_count}"),
                StatTile("Doubled", $"{_count * 2}"),
            ]),
            Row(gap: Space.S3, children: [
                Button("Count", onPressed: () => SetState(() => _count++)),
                Button("Reset", Variant.Outline, onPressed: () => SetState(() => _count = 0)),
            ]),
        ]);
    }
}
```

Jeder Teil davon ist etwas, das Sie wieder schreiben werden:

- **`[Page("/")]`** macht die Klasse zu einer Seite unter dieser Route. Eine andere Klasse mit
  `[Page("/about")]` ist eine weitere Seite, und der Router wechselt zwischen ihnen, ohne neu zu
  laden.
- **`StatefulComponent`**, weil die Seite Zustand hält: das Feld `_count`. Eine Komponente ohne
  eigenen Zustand leitet stattdessen von `StatelessComponent` ab.
- **`Build`** gibt zurück, was die Seite zeigt, als Baum von Knoten. `Column`, `Row`, `Text` und
  `Button` sind Factories, die in jeder Datei in Reichweite sind, ohne `new` und ohne `using`
  ([Deklarative Oberfläche](DeclarativeSurface-de)).
- **`SetState(() => _count++)`** ändert den Zustand und baut die Seite erneut. Nur was sich geändert
  hat, wird im Browser aktualisiert.
- **`context.Theme`** ist die Quelle der Farben und der Typografie. Das Theme wird einmal gewählt, in
  `Program.cs`.

`StatTile` gehört nicht zum Framework. Es ist die eigene Komponente der Vorlage, in
`Components/StatTile.cs`:

```csharp
public sealed class StatTile : StatelessComponent
{
    public StatTile(string label, string value)
    {
        Label = label;
        Value = value;
    }

    public string Label { get; init; }
    public string Value { get; init; }

    public override VisualNode Build(ComponentContext context)
    {
        var theme = context.Theme;

        return Box(new BoxStyle
        {
            Padding = EdgeInsets.All(Space.S4),
            Background = theme.Surface,
            CornerRadius = new CornerRadii(theme.Shape(ShapeScale.Medium)),
        },
        Column(gap: Space.S1, children: [
            Text(Label, TypeRole.Caption, theme.TextMuted, maxLines: 1),
            Text(Value, TypeRole.Title, theme.TextPrimary, maxLines: 1),
        ]));
    }
}
```

Weil es eine Komponente ist, generiert der Build aus ihrem Konstruktor eine `StatTile(...)`-Factory,
und die Seite komponiert sie genau so, wie sie `Button` komponiert. Schreiben Sie eine Komponente,
und sie tritt dem Vokabular bei.

## Wo Ihr Code läuft

Die Seite läuft an zwei Orten. Der Server rendert sie für die erste Anfrage zu HTML, sodass die Seite
auf dem Bildschirm steht, bevor irgendein Skript lädt. Dann übernimmt der Browser: `_count`, `Build`
und die Handler laufen dort, kompiliert aus Ihrem C#, und darum ruft ein Klick auf **Count** nie den
Server auf.

Code, der auf dem Server laufen muss (eine Datenbank, eine Datei, ein Geheimnis), gehört in eine mit
`[ServerAction]` markierte Methode. Die Seite ruft sie mit `await` auf, wie jede andere Methode, und
der Build macht aus dem Aufruf eine Anfrage:

```csharp
private DateTime? _serverTime;

[ServerAction]
public Task<DateTime> ServerTime() => Task.FromResult(DateTime.UtcNow);

private async Task ShowServerTime()
{
    var time = await ServerTime();
    SetState(() => _serverTime = time);
}

// In Build: Button("What time is it on the server?", onPressed: () => _ = ShowServerTime())
```

Der Rumpf einer Server Action erreicht nie den Browser, also darf er alles verwenden, was .NET bietet.
Der Rest der Seite ist auf das beschränkt, was der Browser ausführen kann: Eine Datei zu lesen
(`System.IO`), `HttpClient` direkt aufzurufen oder auf `.Wait()` zu blockieren, lässt dort den
**Build** scheitern, mit einer Diagnose, die die Zeile nennt, nie die Seite eines Besuchers.
[Server-Integration](ServerIntegration-de) behandelt Actions ausführlich, [Sicherheit](Security-de),
wer sie aufrufen darf, und [Unterstützte C#-Features](SupportedFeatures-de) und
[Diagnose](Diagnostics-de), was der Browser ausführt und was jeder Build-Fehler bedeutet.

[Wo Ihr Code läuft](WhereCodeRuns-de) erzählt das Ganze, mit einem Glossar der Begriffe, die die
Dokumentation dafür verwendet.

## Was die Vorlage Ihnen mitgibt

```
MeineApp/
├─ MeineApp.csproj     # <Project Sdk="eQuantic.UI.Sdk">, diese Zeile IST die Build-Pipeline
├─ global.json         # fixiert die SDK-Version (von der Vorlage eingestempelt)
├─ Program.cs          # AddUI → UseTheme → MapUI, UseRequestLocalization für die Kulturen
├─ Components/
│  └─ StatTile.cs      # Ihre erste Komponente; ihre Factory wird aus ihr generiert
├─ Pages/
│  └─ HomePage.cs      # [Page("/")], eine Write-once-StatefulComponent
└─ Resources/
   ├─ Strings.resx     # Ihre Strings: gewöhnliches .NET-resx, das einzige Lokalisierungsartefakt
   └─ Strings.pt-BR.resx   # seine Accessoren (Strings.Tagline) schreibt der Build
```

- **Seiten**: SSR, Hydration, clientseitige Navigation und ein echter 404 für unbekannte Routen sind
  verdrahtet. Deklarieren Sie `[Page("/404")]`, um dem 404 Ihre Marke zu geben.
- **Zwei Sprachen von Geburt an.** Die Seite liest `Strings.Tagline` aus dem resx und rendert einen
  `CultureSwitcher`: Klicken Sie auf Português, und die Seite rendert an ihrem Platz neu. Eine dritte
  Sprache liefern Sie aus, indem Sie `Strings.fr.resx` anlegen und `fr` in `UseRequestLocalization`
  aufführen. Siehe [Lokalisierung](Localization-de).
- **Theming** ist eine Zeile: Tauschen Sie `PhotonTheme.Instance` gegen
  `MaterialTheme.FromSeed(color)` in `Program.cs`, und jede Komponente trägt die neue Marke, auf
  Server und Client.
- **Hot Reload**: Starten Sie mit `dotnet watch`, speichern Sie eine Datei, und der Browser
  aktualisiert sich mit Ihrer Seite, ihr Zustand bleibt erhalten.
- Derselbe Komponenten-Quellcode kann auch als native Anwendung auf der experimentellen
  Photon-Engine laufen. Siehe [Photon](Photon-de).

## Mit einer Form anfangen statt mit einer leeren Seite

*Seit **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="AppShell" src="src/eQuantic.UI.Templates" -->

Das Layout oben ist `--shell blank`, die Voreinstellung. Beide Vorlagen nehmen den Parameter, und
jede Form passt sich ohne Code von Ihnen an das Fenster an:

```bash
dotnet new equantic-app -n MeineApp --shell dashboard
```

```bash
dotnet new equantic-native -n MeineApp --shell tabs
```

| `equantic-app` | Was Sie bekommen |
| --- | --- |
| `blank` | Eine Seite und ein Zähler. |
| `topnav` | Ein Header mit Links und eine zweite Route, die den Router belegt. |
| `dashboard` | Eine Seitenleiste ab 840dp, darunter dieselben Abschnitte unter den Header umgebrochen. |

| `equantic-native` | Was Sie bekommen |
| --- | --- |
| `blank` | Ein Bildschirm und ein Zähler. |
| `tabs` | Ziele in einer unteren Leiste, die sich ab 600dp zu einer Navigationsschiene aufrichten. |
| `drawer` | Ein ausfahrendes Panel auf dem Telefon, ab 840dp neben dem Inhalt angedockt. |
| `list-detail` | Auf dem Telefon ein Bereich auf einmal, auf dem Tablet zwei nebeneinander. |

Die Form lebt in einer Datei, `AppShell`, also ändern Sie sie später in dieser einen Datei und nie
im Einstiegspunkt. Wie eine Shell sich anpasst und wie ein Screen seinen Zustand behält, wenn er
wandert, steht in [Write-once-Komponenten](WriteOnceComponents-de#adaptive-shells).

## Lokale und Preview-Feeds

Solange die Pakete nicht auf nuget.org liegen, richten Sie eine `nuget.config` auf den Feed, der sie
trägt:

```xml
<configuration>
  <packageSources>
    <add key="equantic" value="PATH-OR-URL-TO-FEED" />
  </packageSources>
</configuration>
```

## Nächste Schritte

Lesen Sie in dieser Reihenfolge weiter. Jede Seite baut auf der vorherigen auf:

1. [Deklarative Oberfläche](DeclarativeSurface-de): wie ein Bildschirm geschrieben wird und wie Ihre
   Komponenten dazukommen.
2. [Komponenten](Components-de): die Komponentenbibliothek, von Buttons bis zu Listen und Dialogen.
3. [Design System](DesignSystem-de) und [Styling](Styling-de): der Anwendung ein Theme geben und eine
   Box stylen.
4. [Formulare](Forms-de): Felder, Validierung und Absenden.
5. [Wo Ihr Code läuft](WhereCodeRuns-de): was im Browser läuft, was auf dem Server, und die Begriffe
   für beides.
6. [Server-Integration](ServerIntegration-de): Routen, Daten vom Server, Konfiguration.

Lieber zuerst eine ganze Anwendung bauen? Das [Tutorial](Tutorial-de) schreibt eine Aufgabenliste mit
Anmeldung, Schritt für Schritt.
