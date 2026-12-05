# Diagnosen

> 🌐 Diese Seite auf: [English](Diagnostics) · [Português](Diagnostics-pt-BR) · [Español](Diagnostics-es) · [Français](Diagnostics-fr) · **Deutsch**

Jeder Build-Fehler und jede Warnung, die eqc ausgeben kann, mit ihrer Bedeutung und dem, was zu tun
ist. Die Codes sind stabil: nach ihnen sucht man, und sie würde eine Unterdrückung benennen.

Diese Seite wird aus derselben Referenz erzeugt, die das Repository prüft: `docs/DIAGNOSTICS.md`,
gegen den Compiler gehalten von `DiagnosticsDocumentedTests`. Ein Code, den der Compiler erhebt,
oder den die MSBuild-Targets des SDK selbst erheben, ohne Zeile hier bricht den Build, ebenso wie
eine Zeile, die einen Code benennt, der nicht mehr existiert, und ebenso ein Code, der eine neue
Meldestelle gewinnt, was keine Stilregel ist: **EQ2101 waren einmal zwei unverwandte Fehler** (eine
Abweichung einer resx-Übersetzung und `System.IO` in einer Client-Komponente), jeder von seinem
eigenen grünen Test festgenagelt, weil die beiden sich nie in einer Kompilierung trafen.

Diagnosen werden in MSBuilds kanonischer Form ausgegeben, sodass die IDE und `dotnet build` sie
beide verlinken:

```text
Pages/Counter.cs(14,9): error EQ2002: C# 'goto' cannot be transpiled to JavaScript …
```

## Die, denen Sie zuerst begegnen

Die meisten Builds, die anhalten, halten bei einem von wenigen Codes an, und jeder hat dieselbe Art
von Lösung. Hier sind sie so, wie der Build sie ausgibt, jeder mit dem Code, der ihn ausgelöst hat,
und dem Code, der ihn behebt.

### Eine Datei, eine Datenbank oder ein anderer Dienst: `EQ2112`, `EQ2102`, `EQ2103`

```csharp
private void Open() => SetState(() => _text = File.ReadAllText("draft.txt"));
```

```text
Pages/DraftPage.cs(9,51): error EQ2112: 'System.IO.File' (file-system access) is not available in a client component. Move this to a [ServerAction].
```

Der Handler läuft im Browser, der kein Dateisystem hat. Lesen Sie die Datei in einer Server Action,
und übergeben Sie der Seite ihren Text:

```csharp
[ServerAction]
public Task<string> ReadDraft() => File.ReadAllTextAsync("draft.txt");

private async Task Open()
{
    var text = await ReadDraft();
    SetState(() => _text = text);
}
```

Eine Datenbank (`EQ2102`) und `HttpClient` (`EQ2103`) wandern auf dieselbe Weise in eine Server
Action. [Wo Ihr Code läuft](WhereCodeRuns-de#dienste-in-einer-action) zeigt, wie eine Action einen
Dienst erreicht.

### Ohne `await` auf einen Task warten: `EQ2004`

```csharp
private void Load() => SetState(() => _orders = LoadOrders().Result);
```

```text
Pages/OrdersPage.cs(19,53): error EQ2004: 'System.Threading.Tasks.Task<System.Collections.Generic.List<Todos.Pages.Order>>.Result' has no JavaScript translation …
```

Der Browser führt die Seite auf einem einzigen Thread aus, also kann er nicht anhalten und warten.
Warten Sie den Task stattdessen mit `await` ab:

```csharp
private async Task Load()
{
    var orders = await LoadOrders();
    SetState(() => _orders = orders);
}

// In Build:
Button("Load", onPressed: () => _ = Load())
```

`.Wait()` hält den Build auf dieselbe Weise an.

### Reflection: `EQ2004`

```csharp
Text($"{typeof(Order).Name} list", TypeRole.Title)
```

```text
Pages/OrdersPage.cs(29,21): error EQ2004: 'System.Reflection.MemberInfo.Name' has no JavaScript translation …
```

Der Browser bewahrt keine Beschreibung Ihrer Typen auf. Ein Name, den Sie kennen, während Sie den
Code schreiben, kommt aus `nameof`, das der Build beantwortet:

```csharp
Text($"{nameof(Order)} list", TypeRole.Title)
```

### Text nach der aktuellen Kultur vergleichen: `EQ1004`

```csharp
.. _orders.Where(o => o.Reference.StartsWith(_query)).Select(o => Text(o.Reference)),
```

```text
Pages/OrdersPage.cs(30,35): error EQ1004: 'o.Reference.StartsWith(_query)' matched the string.StartsWith with no StringComparison (.NET searches by the current culture here, which has no search in the browser: pass StringComparison.Ordinal or OrdinalIgnoreCase) …
```

Ohne `StringComparison` vergleicht .NET nach der aktuellen Kultur, was der Browser nicht auf
dieselbe Weise kann. Sagen Sie, wie verglichen werden soll:

```csharp
.. _orders.Where(o => o.Reference.StartsWith(_query, StringComparison.OrdinalIgnoreCase)).Select(o => Text(o.Reference)),
```

### Eine Methode, die nur der Server hat: `EQ2010`

```csharp
[ServerOnly]
public Task<decimal> SumOrders() => GetService<OrderStore>()!.SumAsync();

private async Task ShowSum()
{
    var sum = await SumOrders();
    SetState(() => _sum = sum);
}
```

```text
Pages/OrdersPage.cs(23,25): error EQ2010: 'Todos.Pages.OrdersPage.SumOrders' is HOST ONLY ([ServerOnly]) and the runtime ships no twin for it, so a client component naming it would fail at hydration rather than here. …
```

`[ServerOnly]` lässt die Methode aus dem Browser weg, also kann der eigene Code der Seite sie nicht
aufrufen. Eine Methode, die die Seite aufruft, ist eine Server Action:

```csharp
[ServerAction]
public Task<decimal> SumOrders() => GetService<OrderStore>()!.SumAsync();
```

### Ein Dienst, den die Seite auf dem Server bekommen hat: `EQ2114`

```csharp
public sealed class NotesPage(NoteStore store) : StatefulComponent
{
    private async Task Reload()
    {
        var notes = await store.ListAsync();
        SetState(() => _notes = notes);
    }
}
```

```text
Pages/NotesPage.cs(37,27): error EQ2114: 'NotesPage' uses 'store', which only the server has, at 'store.ListAsync()': a method is called on it. …
```

Der Server baut die Seite mit `store`, und der Browser baut sie ohne. Rufen Sie den Dienst aus einer
Server Action auf, und lassen Sie den Handler die Action aufrufen:

```csharp
[ServerAction]
public Task<List<Note>> LoadNotes() => store.ListAsync();

private async Task Reload()
{
    var notes = await LoadNotes();
    SetState(() => _notes = notes);
}
```

## EQ0xxx: der Build-Host

Der `eqc`-Prozess selbst, vor oder um eine Kompilierung herum.

| Code | Bedeutung | Was zu tun ist |
|---|---|---|
| `EQ0000` | Ein Kompilierungsfehler kam ohne eigenen Code an. | Lies die Meldung: der Code fehlt, nicht die Diagnose. |
| `EQ0001` | eqc ist abgestürzt. | Ein Fehler im Compiler. Die Meldung trägt die Ausnahme; bitte melde ihn mit der Quelle, die ihn ausgelöst hat. Ein Fall ist nicht der des Compilers: die Projekte, die die App referenziert, konnten nicht aus ihrer Quelle gelesen werden, weil die Liste, die das SDK für den Build geschrieben hat, nicht da ist oder kein Projekt enthält, oder weil eine Assembly oder ein Projekt, das sie benennt, nicht da ist. Die Meldung benennt, was nicht hielt, und der Build hört dort auf, denn weiterzugehen würde eine Seite schreiben, die Typen benennt, die nichts importiert (*Seit 0.2.0-preview.62*). Baue erneut, und melde es, wenn es bleibt. |
| `EQ0002` | Die MSBuild-Referenzliste ist leer, also würde das semantische Modell aus einer unvollständigen Kompilierung gebaut und benannte Argumente könnten in der falschen Reihenfolge ausgegeben werden. | Baue neu (`dotnet build`). Wenn es bleibt, lief `CompileEQuanticUI` ohne `FindReferenceAssembliesForReferences`. |

## EQ1xxx: es existiert noch keine Übersetzung

Eine Lücke im Compiler, nicht in deinem Code. Das Konstrukt ist legales C# und könnte übersetzt
werden; heute tut es nichts. Das sind die Codes, die schrumpfen, während der Compiler wächst.

| Code | Bedeutung | Was zu tun ist |
|---|---|---|
| `EQ1001` | Eine C#-**Ausdrucks**art hat keine Transpilierungsstrategie. | Schreibe sie in eine transpilierbare Form um, oder füge eine Konvertierungsstrategie für das Konstrukt hinzu. |
| `EQ1002` | Eine C#-**Anweisungs**art hat keine Transpilierungsstrategie. | Wie oben. |
| `EQ1003` | Ein C#-**Knoten** (weder Ausdruck noch Anweisung) hat keine Strategie. | Wie oben. |
| `EQ1004` | Eine Strategie **passte** auf das Konstrukt, aber genau diese Form hat keine Ausgabe: die Übersetzung wäre stillschweigend falsch, also hört es auf. | Schreibe die Form um, oder füge der Strategie den fehlenden Fall hinzu. |
| `EQ1005` | Zwei Typen teilen den Namen ihres Zwillings, den Namespaces nicht trennen. Zwei Typen der App oder der Projekte, die sie referenziert, mit demselben Namen oder mit Namen, die sich nur in der Groß- und Kleinschreibung unterscheiden (eine Datei unter Windows und macOS), in zwei Dateien oder in einer: Ihre Zwillinge wären EINE Datei und die zweite würde die erste überschreiben. Oder ein Modul nennt einen Typ der App und einen Typ des SDK unter einem Namen, den eigenen `Text`-Record der App neben dem `Text` des Vokabulars oder einen Record namens `Card` in einem Bildschirm, der die `Card` des SDK zeigt: Das Modul importiert den Namen einmal, also bekäme der Code, der den einen baute, im Browser den anderen (#1777). Was nur Servercode nennt (ein `[ServerOnly]`-Member, der Rumpf einer Server Action), ist kein Name des Moduls. | Benenne den Typ der App um. |
| `EQ1006` | *(Warnung)* Ein Typ ist an mehr als einer Stelle deklariert und eqc gibt ein Modul pro Deklaration aus, also enthält der Zwilling nur die Mitglieder der ersten Deklaration. | Fasse sie zu einer einzigen Deklaration zusammen, oder halte die Mitglieder, die eine Komponente gemeinsam nutzt, in einer. Harmlos, wenn die anderen Hälften nur auf dem Server leben, und darum hält es den Build nicht an. |
| `EQ1007` | Ein Methodenname zweimal in einem Typ deklariert: zwei Überladungen, oder zwei Namen, die sich auf einen senken (`Foo` und `foo`). C# unterscheidet Überladungen an ihren Parametern, und eine JavaScript-Klasse hat ein Mitglied pro Name, also würde der Zwilling eine davon behalten und jeder Aufruf würde sie erreichen: eine Klasse, ein Record oder eine statische Klasse behielt die LETZTE, eine Komponente die ERSTE, alles im Stillen. Eine statische und eine Instanzmethode dürfen einen Namen teilen, die zwei Hälften einer partiellen Methode sind eine Methode, ebenso die einer partiellen Eigenschaft, eines partiellen Indexers oder Ereignisses, geschrieben aus der Hälfte, die sie implementiert (*Seit 0.2.0-preview.69*), und eine explizite Schnittstellenimplementierung nimmt den Namen der Schnittstelle, den keine Umbenennung ändern kann, also lässt die Überladungsprüfung sie aus; neben einem Default einer anderen Schnittstelle nimmt sie den Namen ihres Mitglieds wie jedes Mitglied, und wird geprüft. Zwei Defaults, die eine Klasse aus verschiedenen Schnittstellen nimmt, oder ein Default und ein Mitglied, das die Klasse deklariert, landen auf dieselbe Weise auf einem Namen, und ebenso dieselben Paare entlang der Klassenkette: ein Mitglied, das eine abgeleitete Klasse auf dem Namen eines Defaults deklariert, den ihre Basis nimmt (es sei denn, sie implementiert das Schnittstellenmitglied dieses Defaults, indem die Klasse die Schnittstelle erneut aufführt), ein Default auf dem Namen eines Mitglieds, das eine Basis deklariert, und zwei Defaults verschiedener Schnittstellenmitglieder, eines von einer Basis und eines von der abgeleiteten Klasse genommen. Ein Indexer nimmt zwei Namen auf seinem Zwilling, `item` für seinen Getter und `setItem` für seinen Setter, also landet ein zweiter Indexer, oder jedes Mitglied, das der Zwilling unter diesen Namen hält (eine Methode, ein Feld, eine Eigenschaft, ein Ereignis, ein Parameter eines primären Konstruktors, den ein Mitglied liest, und jeder Parameter einer Komponente), auf demselben Mitglied, und die Meldung benennt, was umzubenennen ist. Eine explizite Implementierung des Indexers einer Schnittstelle hält `item` und `setItem`, die jeder Zugriff über die Schnittstelle erreicht, und der eigene Indexer des Typs daneben nimmt eigene Namen; was ein Zugriff über eine Schnittstelle nicht unterscheiden kann, zwei explizite Implementierungen oder eine neben einem Indexer oder einem Default, der einer anderen Schnittstelle antwortet, wird abgelehnt. Instanzmitglieder eines Records oder eines Structs, die auf einem Namen landen, werden ebenfalls abgelehnt: ihr Zwilling hält den Zustand jeder Instanz als eigene Eigenschaften und ihre Methoden und berechneten Eigenschaften auf ihrem Prototyp, also teilten zwei von ihnen einen Platz (`struct S(int x) { public int X { get; } = x * 2; }` antwortete `6|6` für `3|6`) oder der Konstruktor schrieb eines über das andere (`readonly struct Money(decimal amount) { public decimal Amount => amount; }` warf bei `new`). Ein Mitglied, das der Körper unter dem eigenen Namen eines Positionsparameters deklariert, ist die Eigenschaft dieses Parameters, und ein Parameter eines primären Konstruktors, den nur ein Initialisierer liest, wird von keiner Instanz gehalten (*Seit 0.2.0-preview.61*). Eine einfache Klasse hält einen Parameter eines primären Konstruktors, den ein Mitglied liest, auf dieselbe Weise, also wird einer abgelehnt, der auf dem Namen eines anderen Mitglieds landet: `class Greeter(string name) { public string Name => name.ToUpper(); }` würde für `Name` den Parameter antworten (*Seit 0.2.0-preview.61*). Ein Instanz-FELD einer einfachen Klasse, ein Fall abseits eines anderen Mitglieds, wird nicht abgelehnt: es zieht auf einen eigenen Platz, `value$` neben `Value`, jedes Lesen und Schreiben davon erreicht diesen Platz, und die Eigenschaft, die Methode oder das Ereignis behält ihren Namen (*Seit 0.2.0-preview.61*). Zwei Parameter eines primären Konstruktors, die auf einem Namen landen (`x` neben `X`), werden auf einer Klasse, einem Record und einem Struct gleichermaßen abgelehnt: der Konstruktor des Zwillings benennt sie in camelCase, und eine Funktion kann nicht zwei Parameter eines Namens nehmen (*Seit 0.2.0-preview.61*). Eine Methode, die ein geerbtes Mitglied VERDECKT, mit `new` oder mit derselben Signatur und ohne `override`, ist keine zweite Methode: ihr Zwilling hält sie unter einem eigenen Namen (`name$1`), und ein an das verdeckte Mitglied gebundener Aufruf erreicht es weiterhin, also wird sie nicht abgelehnt; eine, die ein Mitglied verdeckt und einer Schnittstelle antwortet, wird es, da ein Aufruf über die Schnittstelle den Namen des verdeckten Mitglieds erreicht (*Seit 0.2.0-preview.61*). Ebenso eine Methode neben einer expliziten Schnittstellenimplementierung ihres Namens, die diesen Namen hält: eine, die auch einer anderen Schnittstelle antwortet, wird abgelehnt, da ein Aufruf über diese Schnittstelle die explizite erreichen würde (*Seit 0.2.0-preview.61*). Eine explizite Implementierung, die zurückgibt, was das Mitglied antwortet, das ihren Namen hält (`string IBar.Run() => ((IFoo)this).Run();`, `string IFoo.Run() => Run();`, `int IVal.Value => Value;`, ihre Parameter so weitergereicht, wie sie kamen, über `this` und über kein Mitglied, das ein abgeleiteter Typ überschreiben kann, und der Wert so zurückgegeben, wie er war: eine zu `long` erweiterte Zahl, eine in eine Kopie geboxte Struktur, ein `as` oder eine Abwärtsumwandlung, ein `out` oder ein `ref`, ein an einen `params`-Parameter übergebenes Array und ein async-Rumpf sind keine Weitergabe, und der Stub einer Server Action oder ein auf dem Server gehaltenes Mitglied ist, wo eine endet), wird nicht geschrieben: dieses Mitglied beantwortet jeden Aufruf über jede Schnittstelle, also behält eine Methode, an die sie weiterreicht, ihren Namen und wird nicht abgelehnt, weil sie einer anderen Schnittstelle antwortet. Jede andere wird unter dem Namen ihres Mitglieds geschrieben, den ein Aufruf über die Schnittstelle erreicht, welcher Typ sie auch implementiert, also wird abgelehnt, was der Zwilling sonst entlang seiner Kette unter diesem Namen hielte, wo der Browser stillschweigend eines davon behielt (`IFoo.Run()` und `IBar.Run()` antworteten beide wie das von `IBar`, und eines, das an das andere weiterreichte und zuletzt geschrieben war, rief sich selbst auf, bis der Stapel überlief): zwei explizite Implementierungen eines Namens (Mitglieder zweier Schnittstellen, oder eine Schnittstelle über zwei Typargumente, auch statische), eine neben einer Eigenschaft, einem Ereignis oder einem Override des eigenen Typs (ein statisches Feld neben einer expliziten statischen seines Namens rückt auf einen eigenen Platz, *Seit 0.2.0-preview.69*), eine auf dem Namen eines Mitglieds, das eine im Quellcode deklarierte Basis hält (das einer abstrakten Methode eingeschlossen, das ihre Overrides füllen), außer es ist die explizite Implementierung desselben Schnittstellenmitglieds in der Basis, die der Typ neu implementiert, und eine auf einem Namen, den die Laufzeit von jedem Objekt liest, `equals`, `getHashCode` oder `toString` (*Seit 0.2.0-preview.66*). Ein typisiertes `Equals`, jede Überladung von `Equals` außer `Equals(object)`, hält ebenfalls einen eigenen Namen (`equals$1`, entlang der Klassenkette nummeriert, explizite Implementierungen zuerst), also werden zwei davon in einem Typ, oder eines neben dem der Basis, nicht abgelehnt, und jeder Aufruf erreicht die Überladung, an die er gebunden ist (*Seit 0.2.0-preview.64*). Der Zwilling einer Sequenz hat eine Iteration und ein `current`, also wird ein Typ abgelehnt, der `IEnumerable<T>` oder `IEnumerator<T>` über zwei Typen implementiert, da LINQ, ein Spread und ein `foreach` über jeden von ihnen eine Sequenz durchlaufen würden, und ebenso ein nicht generisches `GetEnumerator()` oder ein `Current`, das der Zwilling als eines mit dem Mitglied hält, das er behält, wo es anders antwortet, was C# erlaubt. Eines, das zurückgibt, was dieses Mitglied antwortet (`IEnumerator IEnumerable.GetEnumerator() => GetEnumerator();`, `object IEnumerator.Current => Current;`), antwortet gleich und wird als eines gehalten (*Seit 0.2.0-preview.61*). JEDES ANDERE PAAR von Mitgliedern eines Typs, das auf einem Schlüssel seines Zwillings landet, demselben gesenkten Namen und derselben Statik, wird ebenfalls abgelehnt, gleich welcher Art jedes Mitglied ist: ein Feld, eine Konstante, eine Eigenschaft, ein Ereignis, eine Methode, ein Operator, eine Konversion, die Eigenschaft, der Indexer oder die Methode eines Erweiterungsblocks, und der Parameter eines primären Konstruktors, den der Zwilling hält, auf einer Komponente jeder, gelesen oder nicht, da ihr Konstruktor jeden, den er erhält, auf die Instanz schreibt, außer er initialisiert nur die automatische Eigenschaft oder das Feld seines Namens, in welcher Schreibung auch immer, ohne dass zwischen beiden etwas umzuwandeln ist (`PolicyHref { get; init; } = policyHref`), das der Zwilling als dieses Mitglied hält (*Seit 0.2.0-preview.66*). Jedes kam durch den Build, und der Browser behielt eines davon: ein statisches Feld nahm beim Definieren der Klasse den Platz eines statischen Accessors oder einer statischen Methode seines Namens ein (`static int next;` neben `static int Next() => ++next;` machte `Next()` zu "not a function", und das Feld rückt jetzt aus dem Weg, siehe unten), ein auf jeder Instanz gehaltener Wert verdeckte einen Accessor oder eine Methode seines Namens (das `label` einer Komponente neben `Label => label.ToUpper()` antwortete `x`), und zwei `operator +` eines Typs, die der Zwilling allein nach ihrem Symbol benennt, antworteten füreinander. Was der Zwilling als ein Mitglied hält, bleibt: die beiden Accessoren einer Eigenschaft, das Feld einer einfachen Klasse neben einem Mitglied seines Namens, das auf einen eigenen Platz rückt (`name$`), das statische Feld jedes Typs neben einem statischen Mitglied seines Namens, seines Typs oder seiner Kette, eine Konstante eingeschlossen, das ebenso auf einen eigenen Platz rückt (das Backing-Field-Idiom `private static int count;` neben `public static int Count`, *Seit 0.2.0-preview.69*), und eine Methode, die einen eigenen Namen hält; eine statische Auto-Eigenschaft ist das Mitglied, das Aufrufer unter seinem Namen lesen, und bleibt neben einer statischen Methode ihres Namens abgelehnt; das Feld einer Komponente rückt nicht, da der Server es unter seinem Namen hydratisiert. Ein Mitglied auf einem Namen, den der Zwilling selbst hält, wird ebenso abgelehnt: der `constructor` einer Klasse (der einer Komponente gehört ihrer Runtime-Basis, die EQ2011 hält) und ihr statisches `prototype`, die JavaScript jeder Klasse gibt (eine Methode `Constructor()` hinterließ ein Modul, das sich nicht parsen ließ), das `with` eines Records oder eines Structs, und `equals`, `getHashCode`, `toString` und `toJSON`, die die Runtime und JavaScript jeden Wert fragen, eine Komponente eingeschlossen, wo .NET `Equals(object)`, `GetHashCode()` und `ToString()` aufruft, und nie ein `ToJSON`. Ein Override von `Equals(object)`, `GetHashCode()` oder `ToString()` ist das Mitglied, das .NET dort aufruft, und der Zwilling schreibt es an Stelle seines eigenen, also bleibt es, während ein Override eines typisierten `Equals`, das eine Basis deklariert, dessen eigenen Namen besetzt und das `equals` des Zwillings an seinem Platz lässt; eine Überladung (`ToString(string)`, `GetHashCode(int)`) oder ein `With(int)` wird abgelehnt. Ebenso abgelehnt wird ein Default, den die Klasse von einer Schnittstelle übernimmt, oder ein mit ihm kopierter privater Helfer, auf einem dieser Namen, der `constructor` einer Komponente eingeschlossen, da EQ2011 nur liest, was eine Komponente deklariert. Eine explizite Schnittstellenimplementierung bleibt außen vor, wie bei den Überladungen. Eine in einen Typ geschachtelte statische Klasse ist ein eigenes Modul und wird einmal als solches geprüft, und eine `[ServerOnly]`, die kein Modul ist, wird nicht geprüft. Entlang der Klassenkette wird jedes Paar wie die eines einzelnen Typs beurteilt (*Seit 0.2.0-preview.69*): eine Eigenschaft, ein Ereignis, ein Feld oder eine Methode, die eine abgeleitete Klasse auf dem Schlüssel deklariert, den ein Mitglied einer im Quellcode deklarierten Basis hält, statische eingeschlossen, wird abgelehnt, wenn eines der beiden keine Methode ist, mit der Datei und der Zeile der Basis (`Base.Size => 3` unter einem abgeleiteten `size()` machte `new Derived().Size` zu einer Funktion, und das Feld einer Komponente verdeckte einen abgeleiteten Getter seines Namens); ein Override, eine Methode, die ein Mitglied verdeckt und einen eigenen Namen hält, und ein Feld, das den Platz wechselt, bleiben. Eine Instanzeigenschaft oder ein Instanzereignis, das mit `new` ein gleichnamiges Mitglied der Basis verdeckt, wird ebenfalls abgelehnt, da ein Lesen über den Basistyp das abgeleitete erreichen würde, während ein statisches, das ein gleichnamiges statisches der Basis verdeckt, bleibt, jedes über seine eigene Klasse erreicht. | Gib jeder Überladung ihren eigenen Namen und behalte einen Indexer (`Compare` und `CompareLines`); benenne das Mitglied eines Records oder eines Structs um, das einem anderen begegnet (ein privates Feld `_amount`, ein Parameter eines primären Konstruktors nach dem, was er hält), und den Parameter eines primären Konstruktors einer Klasse, der einem Mitglied begegnet, oder halte ihn in einem eigenen Feld (`private readonly string _name = name;`). Implementiere `IEnumerable<T>` über einen Typ und gib eine andere Sequenz über ein eigenes Mitglied heraus (`public IEnumerable<string> Names => …`), und gib aus einem nicht generischen `GetEnumerator()` oder einem `Current` durch es hindurch zurück, was das Mitglied zurückgibt, das der Zwilling behält. Lassen Sie eine explizite Implementierung zurückgeben, was das Mitglied antwortet, auf das sie trifft, wo beide gleich antworten (`string IBar.Run() => ((IFoo)this).Run();`), oder geben Sie einem der Schnittstellenmitglieder einen eigenen Namen. Der gebundene Baum sagt, an welche Überladung jeder Aufruf bindet, also ist das eine Lücke, die der Compiler schließen kann, indem er Überladungen getrennt benennt, wie er es bei benutzerdefinierten Operatoren tut. Benenne eines von zwei Mitgliedern auf einem Schlüssel um (eine statische Auto-Eigenschaft neben einer statischen Methode ihres Namens, das Feld `_label` einer Komponente neben `Label`, ein abgeleitetes Mitglied auf dem Schlüssel seiner Basis), behalte einen `operator +` und schreibe den anderen als Methode mit eigenem Namen, und gib einem Mitglied auf einem Namen, den der Zwilling hält, einen eigenen Namen (`Resized(int)` für das `With(int)` eines Records, `Format(string)` für `ToString(string)`). |
| `EQ1008` | Eine Klasse stützt sich auf ein Standard-Schnittstellenmitglied einer Schnittstelle, die in eine referenzierte Assembly außerhalb des SDK kompiliert ist. JavaScript hat keine Schnittstellen, also schreibt eqc jeden Default, den eine Klasse nimmt, in ihren Zwilling: aus der Quelle der Schnittstelle konvertiert, wenn die Kompilierung sie hat, und an die Kopie der Laufzeit delegiert für die SDK-eigenen Schnittstellen (`IAppTheme`, `ICodeLanguage`, `ICodeCompletionProvider`), die öffentlichen Schnittstellen der Assemblys, die die Laufzeit bereitstellt. Die Schnittstelle jeder anderen Assembly hat keines von beidem, welchen Namensraum sie auch deklariert, also hat der Zwilling kein solches Mitglied und ein Aufruf darauf im Browser träfe undefined. Dasselbe für einen Default, der ein statisches Mitglied einer Schnittstelle verwendet, das keine JavaScript-Form hat, die es hält. | Deklariere das Mitglied in der Klasse, oder halte die Klasse aus dem Client-Code heraus. |
| `EQ1009` | Ein Konstruktor eines Records, eines Structs oder einer einfachen Klasse, den sein Zwilling nicht erreichen kann (der einer einfachen Klasse *Seit 0.2.0-preview.61*). Eine JavaScript-Klasse hat einen Konstruktor, also nimmt ihr Zwilling einen Zweig pro C#-Konstruktor danach, wie viele Argumente ankamen, die optionalen Parameter mitgezählt: jeder Konstruktor, der seine eigene Arbeit tut (der primäre, oder ein expliziter, der nicht mit `: this(…)` verkettet), bindet seine Parameter, setzt die Mitglieder, ruft den Konstruktor seiner Basis auf und führt seinen Körper aus, und jeder, der verkettet, führt den aus, zu dem er verkettet, nachdem er die Argumente der Kette ausgewertet hat. Ein Konstruktor, der eine Zahl von Argumenten nimmt, die ein anderer auch nimmt, kann von ihm nicht unterschieden werden, und einer, der zu einem Konstruktor verkettet, der seinerseits verkettet, oder `: this()` zum impliziten Konstruktor eines Structs neben eigenen Konstruktoren, erreicht seine Arbeit durch nichts. Der Kopierkonstruktor eines Records (`protected R(R original)`) ist kein Zweig: `new` erreicht ihn nie (*Seit 0.2.0-preview.61*). Ebenso wenig der Konstruktor, den nur .NETs Serialisierungen aufrufen, `(SerializationInfo, StreamingContext)`, den Visual Studios Ausnahmevorlage neben `(string, Exception)` schreibt: der Browser hat kein `SerializationInfo`, und eine Ausnahmeklasse der App ist eine Klasse, deren Konstruktoren wie die jeder Klasse geprüft werden (*Seit 0.2.0-preview.61*). Ein Aufruf eines solchen, den der Browser machen würde, ein `new`, oder die `: base(…)`-, `: this(…)`- oder Basisklausel eines Konstruktors, den der Zwilling schreibt, wird abgelehnt, da der Aufruf ohne Zweig dafür einen anderen Konstruktor mit zwei Argumenten ausführen würde (`new Snap(info, context)` führte `Snap(string, string)` aus); der der Vorlage ruft den seiner Basis auf, ist kein Zweig und macht keinen Aufruf (*Seit 0.2.0-preview.61*). | Gib dem Konstruktor eine eigene Zahl von Argumenten, oder verkette ihn zu einem, der seine eigene Arbeit tut. Eine statische Fabrik (`static Coded FromText(string text) => new(text.Length)`) sagt dasselbe ohne einen zweiten Konstruktor. Baue ein Objekt, dessen Serialisierungskonstruktor ein Aufruf durch einen anderen seiner Konstruktoren erreicht. |

## EQ2001–EQ2018: das Konstrukt kann nicht hinüber

Keine Lücke: es gibt kein Browser-Äquivalent, oder eine Übersetzung müsste eine Vermutung sein.
Diese schrumpfen nicht mit der Arbeit am Compiler: sie sind die Form des Ziels.

| Code | Bedeutung | Was zu tun ist |
|---|---|---|
| `EQ2001` | Ein C#-Konstrukt ohne Laufzeitäquivalent im Browser (Intrinsics für typisierte Referenzen: `__makeref`, `__reftype`, `__refvalue`, Zeiger). | Baue es ohne um. |
| `EQ2002` | `goto`. | Baue mit Schleifen und Bedingungen um, oder mit einem beschrifteten `break`/`continue` (die werden ÜBERSETZT). |
| `EQ2003` | `new T()` auf einem Typparameter: generische Argumente werden in JavaScript zur Laufzeit gelöscht, also ist der konkrete Typ unbekannt. | Übergib eine Fabrik (`Func<T>`) oder den fertig gebauten Wert. |
| `EQ2004` | Ein Mitglied ohne JavaScript-Übersetzung: eine Erweiterungsmethode, deren deklarierende Klasse nicht Teil dieser Kompilierung ist, oder ein Aufruf, für den der Transpiler nichts abbildet (`Stopwatch.StartNew`, Roslyn…) innerhalb einer Klasse, die er spiegelt, qualifiziert geschrieben oder bloß über `using static` erreicht (`WriteLine` unter `using static System.Console`, *seit 0.2.0-preview.60*). Auch eine Eigenschaft oder ein Feld eines .NET-Typs, den kein Wert im Browser trägt, einmal am Kopf einer Kette gemeldet (`CultureInfo.CurrentCulture` in `CultureInfo.CurrentCulture.NumberFormat.NumberDecimalSeparator`, `Environment.NewLine`, `TimeZoneInfo.Local`, `typeof(T).Name`, das `Capacity` einer Liste), die als ein Name hinausging, den nichts definiert, und im Browser undefined las oder warf (*seit 0.2.0-preview.64*). Auch ein `System.Range`-Wert, der gespeichert statt zum Indizieren verwendet wird, oder einem Indexer übergeben, der den `Range` selbst nimmt (`this[Range r]`, *seit 0.2.0-preview.61*). Eine Methodengruppe eines Mitglieds, das kein Zwilling trägt, ist der Delegat, der ihr Aufruf ist, also scheitert eine Gruppe, deren Aufruf keine Übersetzung hat, mit der Meldung des Aufrufs selbst, an der Gruppe (`Func<string, string, IFormatProvider, TimeSpan> read = TimeSpan.ParseExact`), und ebenso eine Gruppe, deren Methode einen Wert über einen `out`- oder `ref`-Parameter zurückgibt, und ein Delegat mit solchen Parametern, der aus einem anderen gebaut wird. Auch ein Mitglied eines Datums, einer Uhrzeit, eines Zeitpunkts oder einer Zeitspanne, das sein Zwilling nicht trägt (`TimeSpan.TryFormat`, `DateTime.ToBinary`); ein Static eines Typs eines PAKETS, aus einer Assembly, deren Quelle der Build nicht hat, gelesen, aufgerufen oder über `using static` erreicht, und eine Konstruktion eines solchen, mit der Assembly benannt (`Status.Label`, `new Gauge("a")`), während ein Wert davon, den der Server sendet, seine Mitglieder weiter liest und eine Konstante und das Mitglied eines Enums ihre Werte sind; eine Konstruktion eines .NET-Typs, den keine Strategie baut (`new Random()`, `new Stopwatch()`); und eine Interpolation, die außerhalb von `FormattableString.Invariant`, `FormattableString.CurrentCulture` und `string.Create(provider, …)` zu einem `FormattableString` oder `IFormattable` gemacht wird (*seit 0.2.0-preview.64*). Auch `GetType()` außerhalb eines Vergleichs von Laufzeittypen und `MemberwiseClone()`, aufgerufen oder als Methodengruppe genommen, eine Kette, die von einem davon liest (`x.GetType().Name`), einmal an ihrer Wurzel gemeldet (*seit 0.2.0-preview.64*). Auch ein Vergleich von Laufzeittypen, die der Browser nicht unterscheiden kann, ein Empfänger, der als Zahl, Zeichenkette oder Array oder über `object` oder eine Schnittstelle gehalten wird (`o.GetType() == typeof(int)`), während der von Ausnahmen und von Klassen und Structs, deren Werte der Browser baut, übersetzt wird; und ein Argumentwächter über einen Typ, den der Browser nicht als Zahl hält oder nicht wie .NET ordnen kann (`ThrowIfNegative` eines `nint`, `ThrowIfGreaterThan` einer `Guid`) (*seit 0.2.0-preview.68*). Ein Mitglied einer API, die nur ein Server hat (Dateien, Netzwerk, Betriebssystem-Threads), ist nie dieser Code: Es gehört zur Client-Grenze (`EQ2102`–`EQ2107`, `EQ2112`), einmal am Aufruf gemeldet. Auch ein Typtest oder `as` eines Pakettyps, den kein Twin beantworten kann. | Verwende ein Instanzmitglied oder bringe die deklarierende Quelle herein; füge eine Strategie hinzu; für den Namen eines Typs schreibe `nameof(T)`, und lies die Daten einer Kultur oder der Maschine in einer `[ServerAction]`, die dem Browser die Antwort übergibt; für einen Bereich indiziere direkt damit (`text[a..b]`), oder gib dem Typ ein `Length` (oder ein `Count`) und ein `Slice(int start, int length)`, das ein Bereich aufruft; konstruiere den Typ eines Pakets und lies seine Statics in einem `[ServerAction]`, oder referenziere das Projekt, in dem er geschrieben ist, dessen Typen der Build kompiliert; rufe eine Methode mit einem `out` dort auf, wo ihr Wert gebraucht wird; verlege den Aufruf hinter ein `[ServerAction]`; oder markiere, wenn die ganze Klasse nur auf dem Server läuft, die KLASSE als `[ServerOnly]`, und es wird kein Modul für sie ausgegeben (0.2.0-preview.46). |
| `EQ2005` | Ein unendlicher Iterator. Iteratoren werden in ein Array MATERIALISIERT, also würde die Schleife für immer laufen, statt faul zu liefern. | Gib der Schleife ein Ende (eine Grenze, ein `yield break`), oder nimm innerhalb der Methode, was du brauchst. |
| `EQ2006` | Das Mitglied bindet nicht im semantischen Modell, also wäre jede Übersetzung eine Vermutung. | Entweder kompiliert der Code nicht, oder eqc fehlen Referenzen oder generierte Quellen. Niemals geraten: siehe [Compiler](Compiler). |
| `EQ2007` | Ein Vergleicher, der ändert, was eine Sammlung als gleich oder in Ordnung ansieht: das `with(…)`-Argument eines Sammlungsausdrucks über einen Kapazitätshinweis hinaus, oder ein Vergleicher, der dem Konstruktor einer Sammlung übergeben wird (`new Dictionary<string, T>(StringComparer.OrdinalIgnoreCase)`) oder einem LINQ-Operator, der seine Schlüssel oder seine Elemente danach findet (`ToHashSet`, und `ToDictionary`, `ToLookup`, `GroupBy` und `Distinct` *seit 0.2.0-preview.61*). Eine Liste, eine Menge oder ein Wörterbuch findet ein Element über die Standardgleichheit seines Typs und nimmt keine andere: die Standardvergleicher und `StringComparer.Ordinal` gehen durch. Ein Sortieren oder eine binäre Suche nimmt den Standardvergleicher des Typs, ein `Comparison<T>`, die sechs eines `StringComparer`, `Comparer<T>.Create` und einen Vergleicher, den du schreibst, und lehnt nur einen ab, den kein Zwilling trägt (ein `StringComparer` für eine Kultur, ein Vergleicher, den eine Bibliothek kompiliert hat). | Lass den Vergleicher weg, oder normalisiere die Schlüssel selbst (setze sie beim Hereinkommen und bei jeder Suche in Kleinbuchstaben). Für ein Sortieren übergib ein `Comparison<T>`. |
| `EQ2008` | Abfragesyntax mit `join`, `let`, einem zweiten `from` oder `into`: ihre C#-Übersetzung läuft über vom Compiler erzeugte transparente Bezeichner. Auch die eingefassten Initialisiererformen. | Schreibe in Methodensyntax um, wo jeder Operator unterstützt wird. |
| `EQ2009` | Eine Komponente ist in einer Datei mehr als einmal deklariert (partielle Deklarationen). eqc gibt ein Modul pro Deklaration aus und kann sie nicht zusammenführen. | Fasse die Mitglieder zu einer einzigen Deklaration zusammen. |
| `EQ2010` | Ein Symbol, das das Framework auf dem HOST hält, ein Typ oder ein einzelnes Mitglied mit `[ServerOnly]` markiert, von Client-Code benannt. Die Laufzeit liefert keinen Zwilling, also würde die Referenz kompilieren, ausgeben und bei der Hydration an „does not provide an export named“ scheitern, während SSR weiter 200 antwortete. Eine Erweiterungsmethode, die auf einem Wert aufgerufen wird, der hinübergeht, benennt auch ihr Zuhause: `curve.Ease(t)` ist `CurveEvaluator.Ease(curve, t)`, und es scheiterte am Aufruf. Ein Typ, der in einem deklariert ist, der nie hinübergeht (eine `[ServerOnly]`-Klasse oder ein Attribut), hat ebenfalls keinen Zwilling, wie sein Besitzer keinen hat, während einer, der in einer Ausnahmeklasse der App deklariert ist, hinübergeht, wie diese Klasse es tut, also wird Client-Code, der ihn erreicht, auf dieselbe Weise abgelehnt, wie auch immer er ihn erreicht: über seinen Namen, einen Alias, `using static`, einen Operator oder eine Konvertierung, die sein Wert mitbringt, oder eine Null. Ein Modul, das seinen Zwilling importieren würde, meldet ihn an der Deklaration, die die Referenz enthält (*Seit 0.2.0-preview.61*). Ein mit `[ServerOnly]` markiertes Mitglied wird überall abgelehnt, wo Client-Code es benennt, einschließlich des Codes seines eigenen Typs: eine Komponente lässt eine solche Methode aus ihrem Zwilling, und ihr eigenes `Build`, das sie aufrief, war ein Aufruf eines Mitglieds, das der Zwilling nicht hat (*Seit 0.2.0-preview.62*). Eine Klasse, eine statische Klasse und ein Record lassen sie ebenfalls aus ihren Zwillingen. Ein mit `[ServerOnly]` markierter `add`- oder `remove`-Accessor eines Ereignisses, oder mit `[ServerAction]` bei dem einer Komponente, bleibt auf dieselbe Weise aus jedem Zwilling, und ein `+=` oder `-=` im Client-Code, das ihn aufruft, wird abgelehnt (*Seit 0.2.0-preview.69*, [#1445](https://github.com/eQuantic/equantic-ui/issues/1445)). Ein Aufruf oder eine Methodengruppe, die eine solche Methode über ihren Vertrag erreicht, das Schnittstellenmitglied, das sie implementiert, oder die Methode, die sie überschreibt, wird ebenfalls abgelehnt, unter Nennung der Methode, wo immer ihr Empfänger der Typ sein kann, der sie behält: der Vertrag trägt kein Attribut, also kompilierte `((IShape)new Circle()).Area()` und warf im Browser einen TypeError, und ein Aufruf über eine Basis führte die Methode der Basis aus, wo .NET die des Servers ausführte. Ein Aufruf, der an eine Methode ohne `[ServerOnly]` gebunden ist, ein Aufruf über `base`, ein Aufruf auf einem Typ, der die Methode nicht halten kann, und ein Vertrag, den kein Client-Code aufruft (eine Server-Schnittstelle, die eine Seite auf dem Server erfüllt), kompilieren, in der App und in den Projekten, die sie referenziert. Auch der Empfänger einer varianten Schnittstelle kann sie halten: `ISource<object>` hält eine `StringSource : ISource<string>`, und `ISink<string>` eine `ObjectSink : ISink<object>`, während `ISource<int>` keine von beiden hält. Ein `[ServerOnly]`-Mitglied wird als unqualifizierte Methodengruppe abgelehnt, wie es über `this.` bereits abgelehnt wurde, ebenso das eines Erweiterungsblocks, das kein Zwilling enthält. Ein `[ServerOnly]`-Operator oder eine `[ServerOnly]`-Konvertierung wird überall abgelehnt, wo Client-Code sie anwendet: eine Konvertierung, implizit oder als Cast geschrieben, eine Verbundzuweisung, eine Tupelgleichheit, das Element eines foreach und der Teil einer Dekonstruktion, wo `Amount a = 7` kompilierte und `Amount.fromInt(7)` aufrief. Ebenso wird eine `[ServerOnly]`-Methode abgelehnt, die C# für den Code aufruft, ohne dass er sie benennt: `Deconstruct` in einer Dekonstruktion, `Dispose` in einem `using`, und `GetEnumerator` oder das `MoveNext`, das `Current` oder das `Dispose` des Enumerators, den sie liefert, überall dort, wo eine Sequenz gelesen wird, in einem `foreach`, einem Spread `[.. xs]` oder einem LINQ-Operator. Ein Instanzmitglied eines Typs, für den der Build kein Modul schreibt, wird abgelehnt, wo Client-Code es von einem Wert liest, dessen Position keinen Typ benennt, es sei denn, der Ausdruck des Werts enthält bereits eine Ablehnung: `ledger.Describe()` über einem Parameter wurde als `ledger.describe()` geschrieben. Ein Typ der App oder eines Projekts, das sie referenziert, für den der Build kein Modul schreibt, wird überall abgelehnt, wo Client-Code seinen Namen schreibt, ein Typ der obersten Ebene ebenso wie ein verschachtelter: einer, der mit `[ServerOnly]` markiert ist, einer über einer `[ServerOnly]`-Basis, eine Attributklasse und der Nullwert einer `[ServerOnly]`-Struct. Ein Aufruf, ein Lesezugriff, `using static`, eine Methodengruppe, eine Konstruktion, ein Operator, eine Erweiterung, ein Typtest, die Annotation einer lokalen Variable oder eines Mitglieds und die Antwort oder der Parameter einer Server Action benennen ihn jeweils. Eine Position, die das Modul als nichts schreibt, ist frei: das Feld oder der Parameter einer Komponente (als `any` annotiert), ein Cast, ein `nameof`, der Nullwert eines Referenztyps, ein Typargument einer Basisliste, das kein Zwilling schreibt, der Schlüssel- oder Werttyp eines Wörterbuchs (mit dem Wörterbuch als `any` annotiert) und ein String-Literal, das den Namen enthält. Code, der nie in den Browser gelangt, benennt ihn frei: der Rumpf einer `[ServerAction]`, ein `[ServerOnly]`-Mitglied, eine andere `[ServerOnly]`-Klasse. Eine Komponente gelangt in den Browser, wie auch immer sie markiert ist. Auch ein `[ServerOnly]`-Override von `ToString`, `Equals(object)` oder `GetHashCode` auf einem Typ, der die Grenze überquert, gemeldet an seiner Deklaration: Die Runtime ruft diese Member für Text und Gleichheit von sich aus auf, und kein Twin hält ihn. | Rufe es von Server-Code aus auf: einem `[ServerAction]`, einer `[ServerOnly]`-Klasse oder einem Realisierer. Niemals aus dem `Build` einer Komponente. Ein Aufruf über einen Vertrag geschieht ebenfalls aus Server-Code, oder das `[ServerOnly]` der Methode wird entfernt, damit sie in den Browser gelangt. Anders als bei `EQ2004` ist dies eine ENTSCHEIDUNG, keine Lücke: eine Strategie hinzuzufügen ist nicht die Antwort. |
| `EQ2011` | Ein Mitglied, das einen Namen nehmen würde, den die Komponente der Laufzeit schon verwendet. C# hält einen Parameter eines primären Konstruktors, ein Feld und eine Eigenschaft auseinander und schreibt sie anders als das camelCase der Laufzeit; JavaScript faltet all das auf `this.<name>`, also ersetzt die Zuweisung das Mitglied der Laufzeit und die Seite scheitert nur im Browser. Die Liste wird aus der lebenden Laufzeit gelesen, niemals getippt. | Benenne das Mitglied um. Ein `override` ist ausgenommen: das `Build` einer Komponente soll das `build` der Laufzeit ersetzen, und ein Basismitglied zu ersetzen ist, wofür eines da ist, eine einfache Methode aber nicht: `public void Mount() { }` überschreibt nichts und gibt dennoch `mount()` über das eigene der Laufzeit aus, also wird die Komponente nie montiert. |
| `EQ2012` | Ein `[ServerAction]` auf einer ABSTRAKTEN Komponente. Der Server registriert eine Aktion unter dem Namen der KONKRETEN Komponente, die sie trägt, er überspringt abstrakte Typen und geht geerbte Methoden ab, also bedient er `Tile/Load`, während ein auf der Basis ausgegebener Stub `CardBase/Load` aufrufen würde. Nichts bedient diese ID und die Seite bekommt „action not found“, auf beiden Seiten im Stillen. | Deklariere die Aktion auf der konkreten Komponente. Ein Alias ist nicht die Antwort: der Deskriptor trägt den Komponenten-TYP, auf dem aufzurufen ist, also geben zwei Kinder, die eine Aktion erben, der ID der Basis zwei Antworten; der Besitzer einer geerbten Aktion ist eine Entscheidung, kein Flicken. |
| `EQ2013` | Ein Vokabulartyp, dessen Browser-Hälfte die Werte eines Typarguments wiederbelebt (`ServerTopic<T>`), wird dort gebaut, wo dieses Argument ein Typparameter ist oder einen enthält, wie in `static ServerTopic<T> Topic<T>(string name) => new(name)`. JavaScript löscht den Typ dort, also würde das Topic keine Spezifikation tragen und jede Nutzlast ihre Abonnenten unwiederbelebt erreichen: ein decimal oder ein long als der Text, den die Leitung schreibt, ein Record ohne seine Mitglieder. | Baue das Topic dort, wo sein Nutzlasttyp konkret ist, als statisches Mitglied des Typs, der die Topics der App deklariert: `static ServerTopic<RoomEvent> Room(string id) => new($"room:{id}")`. Siehe [Server-Ereignisse](ServerEvents). |
| `EQ2014` | Ein Ausnahmetyp wird dort gebaut oder geprüft, wo ein Typargument, das er trägt, sein eigenes oder eines eines Typs, in dem er verschachtelt ist, ein Typparameter ist oder einen enthält, wie in `static Exception Of<T>() => new Failed<T>()`, `catch (Failed<T>)` oder `new Missing()` innerhalb der generischen Klasse, die ihn deklariert. Eine Ausnahme trägt die Typen, die sie ist, die ein typisiertes `catch`, ein `is` und ihr Name lesen, und JavaScript löscht einen Typparameter, also würde die Ausnahme `T` selbst tragen oder die Prüfung ihn vergleichen: `catch (Failed<int>)` verpasste, was `Of<int>()` warf (*Seit 0.2.0-preview.61*). | Baue und prüfe eine Ausnahme dort, wo ihre Typargumente konkrete Typen sind, und deklariere eine Ausnahmeklasse außerhalb eines generischen Typs. |
| `EQ2015` | Eine Typprüfung gegen ein Interface, die der Browser nicht beantworten kann, wie in `x is IComparable`, `x as IEnumerable<int>` oder einem Typmuster darüber. JavaScript hat keine Interfaces, also deklariert eine Klasse, die der Compiler schreibt, die, nach denen eine Prüfung fragen kann, und die Prüfung liest sie: ein Interface der App selbst oder eines Projekts, das sie referenziert, eines einer Assembly, die die Runtime vollständig transpiliert mitbringt, und `IDisposable`. Ein Interface mit Typargumenten wird abgelehnt, da JavaScript sie löscht, ebenso eines, das ein String, eine Zahl oder ein Array implementiert, oder eines des visuellen Vokabulars, dessen Klassen die Runtime von Hand schreibt. | Prüfen Sie die Klasse, die der Wert ist, oder deklarieren Sie ein Interface der App, das die Klasse implementiert, und prüfen Sie dieses. |
| `EQ2016` | Eine Typprüfung gegen einen Typparameter, wie in `x is T`, `x as T`, einem Typmuster `T t` in einem `switch` oder einem `catch (T e)`. Der Browser trägt zur Laufzeit keine Typargumente: ein Wert ist mit ihnen nur als Text markiert, und „ist ein `T`“ nimmt eine Unterklasse an, die kein Text beantwortet, also sagt nichts, was `T` ist. Die Prüfung war `x != null`, wahr für jeden Wert. | Reichen Sie die Prüfung herein (ein `Func<object, bool>` oder den zu vergleichenden `Type`), oder prüfen Sie auf eine Klasse, die der Wert ist. |
| `EQ2017` | Ein `[ServerAction(TimeoutSeconds = …)]`, das der Aufruf nicht einhalten könnte: unter 0, über 600 oder keine Konstante, die der Build lesen kann. Der Browser wartet so lange und gibt den Aufruf dann auf (ohne Wert oder mit 0 sind es 30 Sekunden); ein negativer Wert gäbe sofort auf, und eine Stunde hielte eine Anfrage offen, lange nachdem ein Proxy vor der App sie abgeschnitten hat (*seit 0.2.0-preview.73*). | Geben Sie 1 bis 600 Sekunden an, oder 0 für den Standard. Arbeit ohne Grenze kehrt sofort zurück und sendet ihr Ergebnis über ein [`ServerTopic<T>`](ServerEvents-de). |
| `EQ2018` | Ein statisches Mitglied einer statischen generischen Klasse, über ein Typargument erreicht, das erst zur Laufzeit bekannt ist: `Cache<U>.Keep(u)` in einer generischen Methode, oder `Cache<T>` aus einem Typ, der in ihr deklariert ist. C# hält einen Satz Statics pro geschlossenem Typ, und der Browser hält ebenfalls einen pro geschlossenem Typ, beim ersten Gebrauch angelegt; in der Klasse erreichen ihre eigenen Mitglieder ihren eigenen geschlossenen Typ, und ein geschlossener Typ, den der Code nennt (`Cache<int>`), ist seiner. Der Browser trägt zur Laufzeit keine Typargumente, also sagt nichts, welcher geschlossene Typ `Cache<U>` ist (*seit 0.2.0-preview.73*). | Erreiche die Klasse über einen geschlossenen Typ, oder gib hinein, was ihre Statics halten (den Wert, oder ein `Func<T>`, das ihn liest), aus Code, in dem das Typargument bekannt ist. |

## EQ2100–EQ2101: resx-Vorlagen

Der Lokalisierungsvertrag, auf der Build-Maschine geprüft und nicht erst, wenn ein Besucher kommt.

| Code | Bedeutung | Was zu tun ist |
|---|---|---|
| `EQ2100` | Über **diesen Aufruf**: die Vorlage muss ein gültiges zusammengesetztes Format sein, dessen Spezifizierer innerhalb der unterstützten Teilmenge liegen, und der Aufruf muss jede Lücke übergeben, die sie deklariert. | Korrigiere die Argumentzahl, oder lass den Spezifizierer außerhalb der Teilmenge weg (eine Ausrichtung wie `{0,10}` liegt außerhalb von v1). |
| `EQ2101` | Über die **Übersetzungen**: das resx jeder Kultur wird gegen das neutrale gehalten, das der Aritätsvertrag ist. | Korrigiere die Vorlage der Kultur: ein fehlendes oder überzähliges `{n}` bricht den Build, nicht die Seite. |

## EQ2102–EQ2107, EQ2112, EQ2114: die Client-Server-Grenze

Client-Code griff nach einer API, die nur auf einem Server existiert, oder nach einem Wert, den nur
der Server hat. Die Brücke ist `[ServerAction]`.

Client-Code ist, was in den Browser gelangt, und der Build liest genau das und nichts anderes: jedes
Mitglied einer Komponente, das ihr Modul enthält, bei einer Komponente ohne Zustand ebenso wie bei einer
mit Zustand, und jede Klasse, jeder Record und jede statische Klasse, die das Modul einer Seite erreicht.
Der Rumpf einer `[ServerAction]`, ein `[ServerOnly]`-Mitglied und eine `[ServerOnly]`-Klasse gelangen nie
in den Browser und dürfen daher alle diese APIs verwenden. Die API wird dort gemeldet, wo der Code sie
schreibt, einmal pro Stelle: ein Aufruf, ein Lesezugriff, eine Konstruktion, eine Methodengruppe, eine
Erweiterung. Es entscheidet der Namespace, nie ein Präfix des Typnamens, und eine Exception dieser
Namespaces ist ein Wert, den der Browser baut und an seinem Namen prüft, sodass eine Seite eine
`IOException` werfen und fangen darf.

| Code | Bedeutung |
|---|---|
| `EQ2102` | Direkter Datenbankzugriff (`Microsoft.EntityFrameworkCore`, `System.Data`). |
| `EQ2103` | Netzwerk (`System.Net.Http`, `System.Net.Sockets`). |
| `EQ2104` | Betriebssystem-Threads und -Sperren (`Thread`, `Monitor`, `Mutex`, `Semaphore`, nicht `Task`). |
| `EQ2105` | Prozesse starten (`System.Diagnostics.Process`). |
| `EQ2106` | Native Interoperabilität / P-Invoke (`System.Runtime.InteropServices`). |
| `EQ2107` | IL-Erzeugung zur Laufzeit (`System.Reflection.Emit`). |
| `EQ2112` | Dateisystemzugriff (`System.IO`). |
| `EQ2114` | Eine Seite verwendet einen Wert, den der Container des Servers ihr gegeben hat (einen Konstruktorparameter eines Klassentyps, oder ein Mitglied, in dem die Seite einen hält), auf eine Weise, der der Build nicht folgen kann: eine darauf aufgerufene Methode, der Wert dorthin übergeben, wo der Build keine Quelle hat, in Text umgewandelt, verglichen, aufgezählt, in einer Sammlung gespeichert, über ein Mitglied gelesen, das ein .NET-Typ auf einem Wert deklariert, der nicht ganz hinübergeht (das `Count` einer Liste oder einer Menge von Objekten, das `Value` eines Paares), über einen Typ gelesen, dessen Mitglied dieses Namens der eigene Typ des Wertes verdeckt (`new`), oder gelesen, während die Seite konstruiert wird. Ein solcher Wert geht nur als das, was der Browser von ihm liest, in den Browser hinüber, also würde eine Verwendung, die der Build nicht sehen kann, dort etwas anderes zeichnen. Vom Quellgenerator gemeldet, also zeigt es sich im Editor. Entscheide auf dem Server, in `PrefetchAsync` oder einem `[ServerOnly]`-Mitglied, und halte das Ergebnis in einem Feld; oder rufe ein `[ServerAction]` auf, wenn der Zustand des Browsers eine Eingabe ist. |

`EQ2114` kam in 0.2.0-preview.60, als ein Dienst, den der Container einer Seite übergibt, aufhörte,
ganz hinüberzugehen (siehe [Server-Integration](ServerIntegration)).

`EQ2112` steht mit Absicht abseits seiner Familie: `System.IO` wurde als `EQ2101` gemeldet, bis sich
dieser Code als zur resx-Prüfung oben gehörend erwies, die das Wiki schon veröffentlicht hatte. Es
ist kein Nummerierungsfehler, den man zurückräumt.

## EQ2108–EQ2111, EQ2113: eine Bedeutung pro Ziel, oder keine

Das Konstrukt wird übersetzt, würde sich aber auf dem Server und im Browser anders LESEN. Statt für
dich zu wählen, fragt eqc.

| Code | Bedeutung | Was zu tun ist |
|---|---|---|
| `EQ2108` | Ein `CultureInfo`, dem der Browser nicht folgen kann: das Formatieren geht mit `InvariantCulture` und `CurrentCulture` hinüber, und das Lesen einer Zahl (`Parse`/`TryParse` auf jedem numerischen Typ, `Convert.ToInt32` und seine Geschwister auf einer Zeichenkette, `Convert.ToDecimal` auf einer Zeichenkette oder auf einem Wert, der eine halten kann, etwa einem `object`) mit `InvariantCulture`, `CurrentCulture` und einem Null, da der Browser die Kultur der Seite und die invariante liest. `Convert.ToBoolean` befragt seinen Anbieter nie, aber C# wertet ihn aus, also geht es mit `InvariantCulture`, `CurrentCulture` und einem Null hinüber, die wirkungslose Lesevorgänge sind, und mit jedem anderen Anbieter, den eine App schreibt, während ein anderes `CultureInfo` (`GetCultureInfo(name)`, `new CultureInfo(name)`), das werfen kann, keinen Zwilling hat, der es auswertet. Die Kultur ist die Eigenschaft, an die der Anbieter bindet, wie auch immer sie geschrieben ist: ein Mitglied eines anderen Typs, das ebenfalls `InvariantCulture` heißt, wird abgelehnt, da es jede Kultur zurückgeben kann. | Formatiere mit einem ausdrücklichen Spezifizierer (`ToString("N2")` folgt der Kultur der App auf beiden Zielen), oder konvertiere und lies mit der invarianten Kultur. |
| `EQ2111` | `GetService` ohne Typargument, das hinübergehen kann: das Register ist nach dem NAMEN der Schnittstelle geschlüsselt, und es gibt nichts, worauf zu schlüsseln wäre. | Rufe die generische Überladung auf. |
| `EQ2113` | `ConfigureAwait` wird verworfen, es gibt einen Kontext, in dem fortzusetzen ist, und es zu verwerfen würde ein NICHT KONSTANTES Argument wegwerfen, ohne es auszuwerten. | Übergib eine Konstante, oder werte den Ausdruck zuerst in eine lokale Variable aus. |

`EQ2110` wird nicht mehr gemeldet. Es warnte, dass eine ohne Kultur aus Text gelesene Zahl in C# in
der Kultur der Anfrage und im Browser in der invarianten gelesen wurde; seit 0.2.0-preview.66 liest der
Browser dort die Kultur der Seite, wie .NET die aktuelle liest.

## EQ2115: die Content-Security-Policy

| Code | Bedeutung | Was tun |
|---|---|---|
| `EQ2115` | Ein Inline-Handler des Escape Hatch in einer App, die die Content-Security-Policy eingeschaltet hat: `HtmlElement.OnClientClick` oder `OnLoad`, oder ein Schlüssel von `DynamicElement.CustomAttributes`, der mit `on` beginnt. Sie schreiben JavaScript als Text in ein `onclick` oder ein `onload`, und eine strikte Policy lehnt im Browser jeden Inline-Handler ab, wo auch immer das Markup geschrieben wurde. Gelesen in jeder Quelle des Builds, die Projekte, die die App referenziert, eingeschlossen. | Behandeln Sie das Ereignis in C#: ein `OnClick` oder ein Eintrag von `CustomEvents`, den die Runtime als Listener anhängt. |

## EQ2116: ein eigener Service der App im Browser

Eine Komponente, die einen eigenen Service der App über ihren Konstruktor erhält, bekommt ihn im Browser aus der Registrierung der App in `Program.cs`, so gebaut, wie der Container ihn baut. Der Build lehnt die Fälle ab, in denen der Browser nichts aufzulösen hätte, statt dass die Seite bei der Hydration scheitert.

| Code | Bedeutung | Was tun |
|---|---|---|
| `EQ2116` | Ein Service, den der Browser auflöst, kann dort nicht gebaut werden: Eine Komponente braucht einen Service der App, den `Program.cs` nicht registriert (`AddSingleton`, `AddScoped`, `AddTransient` oder ihre `TryAdd`-Formen), nur als etwas registriert, das der Server ausführt (eine Factory, eine Instanz), oder mehr als einmal registriert; oder seine Implementierung hat keinen öffentlichen Konstruktor, erhält einen Parameter, den kein Container liefert, hat zwei öffentliche Konstruktoren mit den meisten Parametern, zwischen denen der Container nicht wählen kann, oder hängt über ihre eigenen Registrierungen von sich selbst ab; oder die App deklariert zwei Interfaces gleichen Namens, die der nach dem Namen geschlüsselte Container des Browsers nicht unterscheiden kann. Gelesen in den Quellen der App und den Projekten, die sie referenziert. | Registrieren Sie die Klasse selbst, `builder.Services.AddSingleton<IService, Service>()`, einmal; geben Sie einem Konstruktorparameter, der kein Service ist, einen Standardwert; oder deklarieren Sie den Parameter der Komponente als `IService?`, wenn sie ohne ihn arbeiten kann. |

## EQ3001–EQ3007: der Photon-App-Generator

| Code | Bedeutung |
|---|---|
| `EQ3001` | Eine Photon-App hat kein Programm. |
| `EQ3002` | Eine Photon-App hat mehr als ein Programm. |
| `EQ3003` | Der Grund einer Fähigkeit muss eine Konstante sein. |
| `EQ3004` | Der Schlüssel einer Berechtigung muss eine Konstante sein: er wird zur Build-Zeit in die App signiert, also erreicht ein zur Laufzeit gebauter Schlüssel die Signatur nie. |
| `EQ3005` | Eine Bundle-Tatsache muss konstant sein: die Info.plist wird zur Build-Zeit geschrieben, also erreicht ein zur Laufzeit gebautes Argument das Manifest der App nie. Jedes der Argumente zählt, und was die Methode auch nimmt: eine Zeichenkette, ein bool, ein `AppCategory`. |
| `EQ3006` | Eine Photon-App schreibt ihren eigenen Einstiegspunkt. Das SDK erzeugt einen aus `CreateApp`, also hat eine App, die ihr `Main` (oder ihre Top-Level-Anweisungen) behielt, zwei, was der Compiler als `CS0017` gegen eine generierte Datei meldet, die die App nie gesehen hat. Lösche das der App: was es zuerst tat, gehört in `CreateApp`, die einzige Hälfte, die Android ausführt. |
| `EQ3007` | Ein Schema, das eine Telefon-App öffnet, muss eine Konstante sein. Ein Telefon antwortet `CanOpen` nur für die Schemata, die sein Manifest auflistet (`LSApplicationQueriesSchemes` unter iOS, `queries` unter Android), und das Manifest wird zur Build-Zeit geschrieben, also würde ein an `builder.Workspace.Opens(…)` oder an `OpenUrlPolicy.Allowing(…)` übergebenes Schema, das zur Laufzeit gebaut wird, seine Links öffnen und ihm würde dennoch gesagt, nichts öffne sie. Nur dort gemeldet, wo ein Manifest geschrieben wird: eine Desktop-App liest die Zeile allein zur Laufzeit. |

## EQ3101–EQ3107: die Quellgeneratoren und ihre Analyzer

Die generierte Fabrikfläche und die Formularmodelle, und was die Analyzer der Generatoren in jedem
Build und im Editor beim Tippen lesen. EQ3106 und EQ3107 kommen aus beiden SDKs: Eine Photon-App
trifft sie wie eine Web-App.

| Code | Bedeutung |
|---|---|
| `EQ3101` | Eine Komponente wählt mehr als einen Fabrikkonstruktor (`[UiFactory]`). |
| `EQ3102` | Zwei Komponenten teilen einen Namen. |
| `EQ3103` | Eine Eigenschaft eines Formularmodells hat einen Typ, den kein Textfeld halten kann. |
| `EQ3104` | Ein Validierungsattribut hat keine Regel, zu der es werden kann. |
| `EQ3105` | Ein `[Compare]` benennt eine Eigenschaft, die dieses Formular nicht hat. |
| `EQ3106` | Eine Konstante, die einem Parameter außerhalb der Werte übergeben wird, die er zulässt, wie der Parameter sie mit dem `[AllowedValues]` von .NET selbst deklariert: ein `Icon` mit 22 dp, dessen Größe eine von 16, 20, 24 und 32 ist (`IconSize`). Der Knoten lehnt sie beim Erzeugen ab, auf dem Server wie im Browser, also brach die Seite dort, wo nichts im Build hinsah (#1776). Ein eigener Parameter der App, der mit `[AllowedValues]` markiert ist, wird genauso gelesen. Ein Wert, der erst zur Laufzeit bekannt ist, bleibt der Prüfung des Parameters selbst überlassen. |
| `EQ3107` | *(Warnung)* Ein resx-Accessor, der einmal in ein static gelesen wird: `static readonly string Title = Strings.Title;`, der Initialisierer einer static-Eigenschaft oder ein static-Konstruktor. Der Accessor antwortet in der Kultur des Moments, in dem er gelesen wird, und ein static wird von dem initialisiert, der es zuerst erreicht: Auf dem Server bekommt jede spätere Anfrage den Text jener, und im Browser lässt ein Sprachwechsel ihn zurück (#1776). Lies ihn dort, wo er gezeigt wird, in einem Getter (`static string Title => Strings.Title;`) oder einer Methode. |

## EQ4xxx: der SDK-Build

Von den MSBuild-Targets des SDK selbst erhoben, vor oder nach dem Lauf des Compilers.

| Code | Bedeutung | Was zu tun ist |
|---|---|---|
| `EQ4001` | Das eQuantic-Icon-Werkzeug, `eqicon`, das die App-Icons, den Vektor- und den Schriftkatalog, das Fähigkeitsmanifest und das macOS-Bundle schreibt, fehlt dort, wo das SDK es sucht. In einem Build aus dem Quellbaum des Repositorys wurde `eQuantic.UI.Native.Build` nicht vor diesem Projekt gebaut: ein kaputter Build-Graph. Aus einem Paket wurde das Paket ohne `tools/net10.0/eqicon.dll` ausgeliefert. | Keines von beiden wird durch zweimaliges Bauen behoben. Aus der Quelle ist das Werkzeug ein `ProjectReference` jedes App-Projekts, sieh also auf die Fehler über diesem, der Build des Werkzeugs selbst ist fehlgeschlagen, oder darauf, wer die Kante entfernt hat. Aus einem Paket leere den eQuantic-Cache (`dotnet msbuild -t:ClearEQuanticCache`), stelle erneut wieder her, und melde die Paketversion, wenn es bleibt. |
| `EQ4002` | Der eQuantic-Compiler, `eqc`, der die Komponenten der App in JavaScript verwandelt, fehlt dort, wo das SDK ihn sucht: in einem Build aus dem Quellbaum des Repositorys wurde `eQuantic.Build` nicht vor diesem Projekt gebaut; aus einem Paket wurde das Paket ohne `tools/net10.0/eqc.dll` ausgeliefert; oder ein ausdrücklicher `EqcCliPath` benennt eine Datei, die nicht da ist. Das war früher eine Warnung, und eine Seite ohne JavaScript. | Wie EQ4001: nicht durch zweimaliges Bauen behoben. Aus der Quelle lies die Fehler über diesem oder stelle den `ProjectReference` wieder her; aus einem Paket leere den eQuantic-Cache und stelle wieder her; mit einem ausdrücklichen `EqcCliPath` korrigiere den Pfad. |
| `EQ4003` | *(Warnung)* Die App wird mit einer Ausnahme der gehärteten Laufzeit signiert (`com.apple.security.cs.*`, die Familie, die einen Schutz lockert, den die gehärtete Laufzeit auferlegt), während der Build nicht gehärtet ist. Der Schlüssel erreicht die Signatur und das System befragt sie nie. Das SDK signiert mit `--options runtime` nur dann, wenn `EQuanticHardenedRuntime` `true` ist, also ist jeder andere nicht leere Wert ein ungehärteter Build, `false`, `off` und der Tippfehler `ture` gleichermaßen, und die Meldung zitiert zurück, was geschrieben wurde. Ein LEERER Wert ist ein gewöhnlicher Entwicklungsbuild und wird nie gemeldet. | Setze `EQuanticHardenedRuntime=true`, oder lass die Deklaration weg. Nicht `EQuanticSigningIdentity`: das schaltet die Härtung nur dort ein, wo die Eigenschaft leer ist, also antwortet es hierauf nicht. Beachte, was dies NICHT bedeutet: die Berechtigungen der App Sandbox (`com.apple.security.network.*`, `…files.*`, `…device.*`) antworten auf `PhotonEntitlements.AppSandbox`, nicht auf die gehärtete Laufzeit, und ein Ad-hoc-Entwicklungsbuild beachtet sie, also werden sie hier nie gemeldet. |
| `EQ4004` | Ein Programm, das der Build gestartet hat, endete mit einem Exit-Code ungleich null und meldete keinen eigenen Fehler: `eqc`, `eqicon`, bun, git, oder unter macOS `codesign`, `ditto`, `notarytool`, `stapler` oder `hdiutil`. Die Meldung benennt das Programm und die Argumente, mit denen es gestartet wurde, wie MSBuilds `Exec` seinen Befehl benannte, außer bei einem Aufruf, dessen Befehlszeile nicht wiedergegeben wird: der des Notars, die ein Passwort trägt. Ein Programm, das seine eigenen Fehler gemeldet hat, etwa eqcs EQ-Codes, bekommt danach kein EQ4004. | Führe den Befehl aus, den die Meldung benennt, aus dem Ordner des Projekts, um zu sehen, was das Programm sagt. Ein Programm, das überhaupt nicht auf der Maschine ist, ist MSBuilds eigenes MSB6003. |
| `EQ4005` | Eine `.ttf`- oder `.otf`-Datei unter dem `Assets`-Ordner der App ist keine Schrift, die das SDK mitliefern kann. Das SDK bettet jede Schriftdatei dort ein und liest Familie, Gewichte und Kursive aus der Datei selbst, eine Datei, die es nicht lesen kann, würde also ein Theme ausliefern, dessen Schrift stillschweigend zurückfällt. Die Meldung sagt, warum: eine Schriftsammlung (`.ttc`), eine Webschrift (WOFF oder WOFF2), eine Datei, die keine Schrift ist, eine, deren Tabellen über ihr Ende hinausreichen, eine, deren Familienname sich in keiner Seite schreiben lässt (nur Buchstaben, Ziffern, Leerzeichen und `-_.+`), oder eine, deren Familie keinen Buchstaben und keine Ziffer hat, nach denen ihr Mitglied des Katalogs benannt werden könnte. | Liefern Sie jede Schrift als eigene OpenType-Datei mit, die `.ttf` oder `.otf`, aus der eine Webschrift gemacht wurde, die die Text-Engine jedes Ziels liest. Entfernen Sie aus `Assets`, was keine Schrift ist. |
| `EQ4006` | Zwei Schriftdateien unter `Assets` beanspruchen denselben Schnitt: eine Familie, überlappende Gewichte und derselbe Stil, etwa ein statisches Regular und eine variable Datei, deren Gewichtsachse 400 abdeckt. Oder zwei Familien, deren Namen dasselbe Member des Katalogs ergäben. | Behalten Sie eine der Dateien. Eine variable Schrift deckt schon jedes Gewicht ihrer Achse ab, sie ersetzt also die statischen Dateien ihres Stils. |
| `EQ4007` | Ein `[assembly: GoogleFont(…)]`, das der Build nicht lesen kann. Der Build liest es, bevor die App kompiliert, aus der Syntax der Datei, in der es steht, weil die Schriften, die er lädt, in genau diesen Compile eingebettet werden: Die Familie ist ein String-Literal, jedes Gewicht ein Member von `FontWeight`, und `Italic` ist `true` oder `false`, ausgeschrieben an der Stelle des Attributs. Die Meldung nennt, was sie stattdessen gefunden hat, etwa eine anderswo deklarierte Konstante, einen Cast oder eine Zahl oder eine leere Familie. Oder zwei deklarierte Familien, deren Namen dieselben Buchstaben und Ziffern haben, etwa `Roboto Mono` und `RobotoMono`, unter denen der Build ihre Dateien ablegt. Oder ein Alias des Attributs (`using GFont = …GoogleFontAttribute;`), den der Build nicht liest: Er kennt das Attribut nur unter seinem eigenen Namen. | Schreiben Sie Familie und Gewichte im Attribut aus: `[assembly: GoogleFont("Inter", FontWeight.Regular, FontWeight.Bold, Italic = true)]`. |
| `EQ4008` | Google Fonts kann eine Familie, die die App mit `GoogleFont` deklariert, nicht ausliefern: Es hat keine Familie dieses Namens, oder nicht das verlangte Gewicht oder die Kursive, die die Meldung nennt. Oder Google Fonts war nicht erreichbar oder hat nicht geantwortet, während noch eine Datei zu laden war, eine nie gepinnte oder eine gepinnte, die noch nicht unter `obj` liegt. | Schreiben Sie den Namen der Familie und ihre Schnitte so, wie Google Fonts sie hat. Ist der Anbieter nicht erreichbar, bauen Sie erneut, sobald das Netz wieder da ist: Ein Build, dessen Dateien alle geladen sind, fragt Google nach nichts. |
| `EQ4009` | Ein Pin in `fonts.lock.json` hält nicht mehr. Die Datei, die Google unter einer gepinnten URL ausliefert, ist nicht die gepinnte (ihr SHA-256 weicht ab), Google liefert die gepinnte URL nicht mehr aus, oder einer Familie, die Google seit dem Pinnen ihrer Schnitte ersetzt hat, wurde ein Schnitt hinzugefügt, was zwei Versionen von Google in einer Familie mischen würde. Oder das Lock selbst hält nicht, und es wird nie als weniger Pins gelesen. Der Build hält an, statt den Text der App zu ändern, ohne dass die App es wählt, und lässt das Lock, wie es war. | Nehmen Sie die Familie aus `fonts.lock.json`, oder löschen Sie die Datei, um jede Familie zu erneuern, und der nächste Build pinnt die Dateien, die Google jetzt ausliefert. Committen Sie das neue Lock, nachdem Sie sich den Text darin angesehen haben. Ein Lock, das nicht hält, schreibt das SDK: Löschen Sie es. |
| `EQ4010` | Das Projekt setzt `EQuanticUIVersion` auf eine andere Version als die des SDK selbst. Das SDK, in den `msbuild-sdks` der `global.json` gepinnt, wird mit seinen Paketen in seiner eigenen Version ausgeliefert und liest sie aus seinem Paket, also stellte eine zweite, im Projekt genannte Version Pakete der einen Version unter einem SDK einer anderen wieder her, und der Build scheiterte später auf Wegen, die keine von beiden nannten. Ausgelöst, bevor die Pakete für eine Wiederherstellung gesammelt werden, und vor einem Build. | Entfernen Sie `EQuanticUIVersion` (meist aus `Directory.Build.props`) und ändern Sie die Version allein in `global.json`. |
