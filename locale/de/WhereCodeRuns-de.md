# Wo Ihr Code läuft

> 🌐 Diese Seite auf: [English](WhereCodeRuns) · [Português](WhereCodeRuns-pt-BR) · [Español](WhereCodeRuns-es) · [Français](WhereCodeRuns-fr) · **Deutsch**

Eine Seite ist eine C#-Klasse, und sie läuft an zwei Orten. Der Server führt sie aus, um das erste
HTML zu schreiben, und der Browser führt sie von da an aus, als JavaScript, das der Build aus Ihrem C#
kompiliert hat. Das meiste von dem, was Sie schreiben, läuft im Browser, und darum braucht ein Druck
auf einen Button keinen Roundtrip. Was auf dem Server bleiben muss (eine Datenbank, eine Datei, ein
Geheimnis, ein Aufruf eines anderen Dienstes), gehört in eine Methode, die Sie markieren, und der
Build prüft die Grenze zwischen beiden für Sie.

Diese Seite sagt, was wo läuft, was der Browser nicht ausführen kann und wie der Browser den Server
erreicht. Das [Glossar](#glossar) am Ende definiert die Wörter, die der Rest der Dokumentation dafür
verwendet.

## Die zwei Hälften einer Seite

```mermaid
sequenceDiagram
  participant B as Browser
  participant S as Server
  B->>S: GET /notes
  S->>S: rendert die Seite
  S-->>B: HTML und Zustand
  B->>B: hydriert
  B->>B: führt die Seite aus
  B->>S: eine Server Action
  S-->>B: ihr Ergebnis
```

1. **Der Server rendert.** Bei der ersten Anfrage baut der Server die Seite und schreibt sie als
   HTML. Die Seite steht auf dem Bildschirm, bevor irgendein Skript lädt, und eine Suchmaschine liest
   sie so, wie sie ist.
2. **Der Browser hydriert.** Das JavaScript der Seite baut denselben Baum aus demselben Zustand und
   hängt die Handler an das HTML, das schon da ist. Nichts wird zweimal gezeichnet.
3. **Der Browser führt die Seite aus.** Von da an läuft ein Handler im Browser, `SetState` baut die
   Seite dort erneut, und der Router wechselt dort zwischen den Seiten. Der Server hört von der Seite
   nur, wenn die Seite eine Server Action aufruft.

## Was der Browser ausführt

Der größte Teil von C# läuft im Browser: Klassen, Records, Structs, Generics, Pattern Matching, LINQ,
`async`/`await`, Collections, String-Interpolation, Datumswerte und `decimal`, exakt.
[Unterstützte C#-Features](SupportedFeatures-de) führt es Konstrukt für Konstrukt auf.

Was nicht läuft, ist das, wofür ein Browser keine Entsprechung hat. Der Build hält an der Zeile an,
die es verwendet, mit einer Diagnose, die den Code nennt:

| Im Code, der im Browser läuft | Der Build meldet | Stattdessen |
|---|---|---|
| `File`, `Directory` (`System.IO`) | `EQ2112` | die Datei in einer Server Action lesen |
| `HttpClient` (`System.Net.Http`) | `EQ2103` | den anderen Dienst aus einer Server Action aufrufen |
| Entity Framework, `System.Data` | `EQ2102` | in einer Server Action abfragen |
| `Thread`, `Monitor`, `Mutex` | `EQ2104` | einen `Task` mit `await` abwarten |
| `.Result` oder `.Wait()` auf einem Task | `EQ2004` | ihn mit `await` abwarten |
| `typeof(Note).Name` und andere Reflection | `EQ2004` | `nameof(Note)`, oder es auf dem Server tun |

Ein Klick-Handler, der eine Datei liest:

```csharp
private void Open() => SetState(() => _text = File.ReadAllText("draft.txt"));
```

hält den Build hier an:

```text
Pages/DraftPage.cs(9,51): error EQ2112: 'System.IO.File' (file-system access) is not available in a client component. Move this to a [ServerAction].
```

Die Prüfung gehört zum Build, also zeigt sich der Fehler auf Ihrem Rechner, mit einer Zeilennummer,
statt auf dem Bildschirm eines Besuchers. [Diagnose](Diagnostics-de) erklärt jeden Code.

## Servercode: `[ServerAction]`

Eine mit `[ServerAction]` markierte Methode läuft auf dem Server, und die Seite ruft sie wie jede
andere Methode auf:

```csharp
[Page("/notes")]
public sealed class NotesPage(NoteStore store) : StatefulComponent
{
    private List<Note> _notes = [];

    // Läuft auf dem Server. Der Browser bekommt einen Aufruf, nie den Rumpf.
    [ServerAction]
    public Task<List<Note>> LoadNotes() => store.ListAsync();

    private async Task Reload()
    {
        var notes = await LoadNotes();
        SetState(() => _notes = notes);
    }

    public override VisualNode Build(ComponentContext context) =>
        Column(gap: Space.S2, children: [
            Button("Reload", onPressed: () => _ = Reload()),
            .. _notes.Select(note => Text(note.Title)),
        ]);
}
```

- **Der Aufruf ist eine Anfrage.** Im Browser ersetzt der Build den Rumpf der Methode durch eine
  Anfrage an den Server, der die echte Methode ausführt und das Ergebnis als JSON zurückschickt. Was
  eine Action nimmt und zurückgibt, müssen also Daten sein: Records, Listen, Strings, Zahlen,
  Datumswerte.
- **Der Rumpf erreicht nie den Browser**, also darf er ganz .NET verwenden: eine Datenbank, Dateien,
  `HttpClient`, Konfiguration, Geheimnisse.
- **Nur was Sie markieren, kann aufgerufen werden.** Der Server beantwortet eine mit `[ServerAction]`
  markierte Methode und sonst nichts, und ein `[Authorize]` an der Action oder an ihrer Seite wird
  geprüft, bevor sie läuft ([Sicherheit](Security-de)). `app.MapUI()` in `Program.cs` beantwortet die Aufrufe, und die Vorlage hat dafür keine weitere Zeile.
- **Jeder Aufruf ist ein Roundtrip**, also ist eine Action für das da, was den Server braucht. Eine
  Liste zu sortieren, die die Seite schon hat, oder zu prüfen, ob ein Feld ausgefüllt ist, gehört in
  den Browser.

### Wenn eine Action fehlschlägt

Eine Action, die wirft oder die der Server ablehnt, weil der Besucher sie nicht aufrufen darf, wirft
in der Seite, am `await`. Fangen Sie den Fehler dort ab und zeigen Sie etwas Eigenes:

```csharp
private string? _error;

private async Task Reload()
{
    try
    {
        var notes = await LoadNotes();
        SetState(() => { _notes = notes; _error = null; });
    }
    catch (Exception)
    {
        SetState(() => _error = "The notes could not be loaded. Try again.");
    }
}
```

Die eigene Meldung der Ausnahme bleibt im Protokoll des Servers. Außerhalb der Umgebung
`Development` erfährt der Browser nur, dass die Anfrage fehlgeschlagen ist, sodass ein Stacktrace nie
einen Besucher erreicht.

### Eine Action anhalten

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="cancellationTokens" src="src/eQuantic.UI.Compiler" -->

Eine Action, die ein `CancellationToken` nimmt, bekommt das der Anfrage, wie ein Controller oder eine Minimal API. Brechen
Sie das ab, das die Seite übergibt, endet der Aufruf im Browser und die Arbeit auf dem Server hält an. Eine Suche, die
bei jedem Tastendruck fragt, hält die Frage davor an:

```csharp
private CancellationTokenSource? _asking;

[ServerAction]
public Task<List<Customer>> Find(string name, CancellationToken cancellationToken) =>
    _customers.FindAsync(name, cancellationToken);

private async Task Search(string name)
{
    _asking?.Cancel();
    var asking = _asking = new CancellationTokenSource();
    try
    {
        var found = await Find(name, asking.Token);
        SetState(() => _found = found);
    }
    catch (OperationCanceledException)
    {
        // Eine neuere Suche ist an die Stelle dieser getreten.
    }
}
```

- Das `await` wirft eine `OperationCanceledException`, wie ein abgebrochener Aufruf in .NET. Fangen Sie sie also vor jeder
  anderen Ausnahme ab.
- Der Server bricht das Token der Action auch ab, wenn der Besucher die Seite schließt oder neu lädt, oder der Browser
  nicht länger wartet ([Wie lange der Browser wartet](Security-de#wie-lange-der-browser-wartet)). Reichen Sie das Token an das weiter, was die Action aufruft:
  Eine Abfrage, die es nie sieht, läuft bis zum Ende.
- Eine Action, die so mit einer `OperationCanceledException` endet, wird nicht als Fehler protokolliert, ebenso wenig eine,
  deren Lesen oder Schreiben auf der geschlossenen Verbindung eine `IOException` wirft. Eine, die etwas anderes wirft,
  schon.

### Dienste in einer Action

Eine Seite wird auf dem Server aus den Diensten der Anfrage gebaut, so wie ein Controller. Ein
Dienst, den der Browser nie sehen darf, etwa einer, der eine Datenbank hält oder Dateien liest,
erreicht eine Action auf einem von zwei Wegen:

```csharp
// Program.cs
builder.Services.AddScoped<NoteStore>();

// Die Seite nimmt die Klasse über ihren Konstruktor, und nur ihre Actions verwenden sie.
public sealed class NotesPage(NoteStore store) : StatefulComponent
{
    [ServerAction]
    public Task<List<Note>> LoadNotes() => store.ListAsync();

    public override VisualNode Build(ComponentContext context) => Text("Notes");
}
```

```csharp
// Oder die Action fragt dort nach ihm, wo sie ihn braucht, über seine Klasse oder Schnittstelle.
[ServerAction]
public Task<List<Note>> LoadNotes() => GetService<INoteStore>()!.ListAsync();
```

Im Browser wird die Seite ohne die Argumente ihres Konstruktors gebaut, also ist `store` nur für die
Actions und für `PrefetchAsync` (unten) da. `store` aus einem Handler oder aus `Build` aufzurufen,
lässt den Build mit `EQ2114` scheitern, das sagt, was stattdessen zu tun ist.

Vermeiden Sie es, einen serverseitigen Dienst **als Schnittstelle** über den Konstruktor zu nehmen.
Eine Komponente, die eine Schnittstelle nimmt, bekommt sie auf jedem Ziel, den Browser eingeschlossen:
So erreicht eine [Fähigkeit](Capabilities-de), oder ein eigener Dienst, der für den Browser
geschrieben ist, eine Seite. Der Build kompiliert dann auch die Implementierung der Schnittstelle für
den Browser, und ein Store, der Dateien liest, lässt den Build mit `EQ2112` scheitern, in der Datei
des Stores statt in der der Seite.

## Daten beim ersten Rendern: `IServerPrefetch`

Eine Seite, die Daten zeigt, sobald sie sich öffnet, lädt sie auf dem Server, vor dem ersten Rendern:

```csharp
[Page("/notes")]
public sealed class NotesPage(NoteStore store) : StatefulComponent, IServerPrefetch
{
    private List<Note> _notes = [];

    [ServerOnly]
    public async Task PrefetchAsync(IServiceProvider services, CancellationToken cancellationToken)
        => _notes = await store.ListAsync();

    public override VisualNode Build(ComponentContext context) =>
        Column(gap: Space.S2, children: [.. _notes.Select(note => Text(note.Title))]);
}
```

Der Server wartet auf `PrefetchAsync`, schreibt das HTML mit den Notizen darin und schickt `_notes`
mit der Seite mit. Der Browser beginnt mit derselben Liste: kein leerer Zustand, kein Spinner, keine
zweite Anfrage.

Was hinübergeht, ist das, was der Prefetch in die Felder und Eigenschaften der Seite geschrieben hat,
jedes unter seinem Namen. Halten Sie den Zustand einer Seite in Feldern: Ein Wert, der in `Build`
ermittelt wird, wird im Browser erneut ermittelt, aus den Feldern.
[Server-Integration](ServerIntegration-de#serverdaten-beim-ersten-rendern-iserverprefetch) hat die
Details, einschließlich dessen, was von einem Dienst hinübergeht, den die Seite hält.

## Code, den nur der Server aufruft: `[ServerOnly]`

`PrefetchAsync` oben ist mit `[ServerOnly]` markiert. Der Build lässt es aus dem JavaScript des
Browsers weg, also darf es alles verwenden, was .NET bietet. Die Faustregel:

- die **Seite** ruft es auf: `[ServerAction]`;
- der **Server** ruft es auf (ein Prefetch, Arbeit, die erledigt wird, während die Anfrage gerendert
  wird): `[ServerOnly]`.

Ein `[ServerOnly]`-Mitglied, das aus dem eigenen Code der Seite aufgerufen wird, lässt den Build mit
`EQ2010` scheitern, da der Browser keine Kopie davon hat. An einer Klasse sagt `[ServerOnly]` dasselbe
über den ganzen Typ. Eine Klasse, die keine Seite verwendet, braucht gar keine Markierung: Der Build
kompiliert für den Browser nur, was eine Seite erreicht.

## Glossar

Die Wörter, die die Dokumentation für all das verwendet:

- **Komponente**: eine C#-Klasse, die von `StatelessComponent` oder `StatefulComponent` ableitet und
  aus `Build` zurückgibt, was sie zeigt.
- **Seite**: eine Komponente mit einer Route, `[Page("/notes")]`.
- **Client-Code**, **Client-Komponente**: Code, der im Browser läuft. Die Diagnosen sagen „client
  component“.
- **Server Action**: eine mit `[ServerAction]` markierte Methode, die auf dem Server läuft und aus dem
  Browser aufgerufen wird.
- **`[ServerOnly]`**: ein Mitglied oder eine Klasse, die der Build aus dem Browser heraushält.
- **SSR**, Rendern auf der Serverseite: der Server, der das erste HTML einer Seite schreibt.
- **Hydration**: der Browser, der dieses HTML übernimmt: Er baut denselben Baum aus demselben Zustand
  und hängt die Handler an, ohne es erneut zu zeichnen.
- **Prefetch**: die Daten, die eine Seite vor ihrem ersten Rendern auf dem Server lädt
  (`IServerPrefetch`).
- **Twin** (Zwilling): das JavaScript, das der Build für eine Ihrer C#-Klassen schreibt. Der Zwilling der
  Seite ist die Seite, wie der Browser sie ausführt.
- **eqc**: der Compiler, der die Zwillinge schreibt. Er liest Ihr C# mit Roslyn, der Engine des
  C#-Compilers selbst, schreibt TypeScript, und das SDK bündelt das während `dotnet build` zu
  JavaScript. Die `EQ`-Diagnosen sind seine.
- **Vokabular**: die Knoten, Styles und Tokens, aus denen jede Komponente gebaut ist (`Box`, `Row`,
  `Text`, `BoxStyle`, `Space`), auf jedem Ziel dieselben.
- **Realizer** (Realisierer): das, was den Baum einer Komponente in das verwandelt, was ein Ziel
  zeigt. Der Web-Realisierer schreibt HTML und CSS, der von [Photon](Photon-de) zeichnet Pixel, und der
  Realisierer für [E-Mail](EmailRealizer-de) schreibt eine E-Mail.
- **Lowering** (Absenken): der Schritt des Realisierers, der einen Knoten des Baums, eine `Box` oder einen
  `Text`, in das Gegenstück des Ziels verwandelt: ein HTML-Element und seine CSS-Klassen, im Web.
- **Atomares CSS**: das CSS, das der Web-Realisierer schreibt, eine kleine Klasse je Style-Wert, geteilt
  von jedem Element, das ihn verwendet.
- **Fähigkeit**: eine Gerätefunktion (die Kamera, der Standort, das Netzwerk) als Schnittstelle, die
  eine Komponente über ihren Konstruktor nimmt. Jeder Host beantwortet sie oder antwortet `null`
  ([Fähigkeiten](Capabilities-de)).
- **Photon**: die experimentelle Engine, die dieselben Komponenten als native Anwendung zeichnet.
- **Shell**: der Host von Photon auf einer Plattform (macOS, iOS, Android, Windows): das Fenster, die
  Eingabe, Text und Barrierefreiheit.
- **Hot Reload**: `dotnet watch`, das eine Änderung auf die laufende App anwendet, ohne sie neu zu
  starten ([Debugging](Debug-de)).
