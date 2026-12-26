# C# im Code-Editor

> 🌐 Diese Seite auf: [English](CodeEditorCSharp) · [Português](CodeEditorCSharp-pt-BR) · [Español](CodeEditorCSharp-es) · [Français](CodeEditorCSharp-fr) · **Deutsch**

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class CSharpProject" src="src/eQuantic.UI.Code.CSharp" -->

Ein [Code-Editor](CodeEditor-de) färbt C# und vervollständigt seine Schlüsselwörter von sich aus. Um die Typen hinter einem
Namen zu kennen, das, was auf einen Punkt folgt, und das, was eine Methode nimmt, braucht er den Compiler.
`eQuantic.UI.Code.CSharp` stellt Roslyn, den Compiler von .NET selbst, hinter den Editor. Es ist ein eigenes Paket, also
bringt eine App, die kein C# bearbeitet, nichts davon mit.

## Einschalten

```xml
<PackageReference Include="eQuantic.UI.Code.CSharp" />
```

```csharp
using eQuantic.UI.Code.CSharp;

public sealed class ScriptScreen : StatefulComponent
{
    private readonly CSharpProject _project = new();
    private string _code = "var total = new[] { 1, 2, 3 }.Sum();";

    public override VisualNode Build(ComponentContext context) => new CodeEditor(_code, "csharp")
    {
        Height = SizeValue.Fill,
        OnChanged = code => _code = code,
        Completions = [_project.File("Script.cs")],
    };
}
```

Ein `CSharpProject` ist ein C#-Projekt im Speicher, und `File` ist eine Datei davon, die der Editor fragt. Jede Frage trägt
den Text des Editors selbst, also gibt es nichts aktuell zu halten, während jemand tippt.

Legen Sie das Projekt einmal an, mit dem Bildschirm oder im Container, und nicht in `Build`. Es anzulegen startet die
Dienste des Compilers, und eine Datei zu nennen beginnt, das Projekt zu lesen, sodass ein kurz darauf geöffneter Editor auf
keines von beiden wartet.

## Die Dateien des Projekts

`Add` legt eine Datei in das Projekt, und jede andere Datei sieht ihre Typen.

```csharp
_project.Add("Shapes.cs", File.ReadAllText(path));
_project.Remove("Old.cs");
```

Der Pfad ist der Name, unter dem das Projekt die Datei kennt. Nichts wird von der Festplatte gelesen: Eine App, die Dateien
bearbeitet, übergibt deren Text.

Zwei Editoren über zwei Dateien eines Projekts teilen es sich. Eine Datei ist für die anderen der Text, mit dem sie zuletzt
gefragt wurde. Setzen Sie `Document`, wenn sich der Text eines Editors ändert, und der andere sieht die Änderung bei seiner
nächsten Frage:

```csharp
OnChanged = code => _shapes.Document = CodeDocument.FromText(code),
```

## Die Einstellungen des Projekts

`CSharpProjectSettings` sagt, was eine csproj sagt, mit denselben Wörtern. Jede hat den Wert eines neuen Projekts.

```csharp
var project = new CSharpProject(new CSharpProjectSettings
{
    References = [.. CSharpProjectSettings.FrameworkReferences, typeof(Order).Assembly.Location],
    Usings = ["Shop.Orders"],
    DefineConstants = ["TRIAL"],
});
```

| Einstellung | Ohne sie |
|---|---|
| `AssemblyName` | `App` |
| `References`, die Pfade der Assemblys | das .NET, auf dem die App läuft |
| `ImplicitUsings` | an: `System`, `System.Linq` und die anderen eines neuen Projekts |
| `Usings`, Namespaces, die jede Datei außerdem sieht | keine |
| `LangVersion` | `latest` |
| `Nullable` | an |
| `AllowUnsafeBlocks` | aus |
| `DefineConstants` | `TRACE` und `DEBUG` |

`FrameworkReferences` ist das, was ein Projekt hat, das keine Referenz nennt: das .NET, für das die App geschrieben ist,
dessen Typen ihre Dokumentation haben. Mit ihm kommen die Symbole, die ein Build für diese Version definiert, darunter
`NET10_0` und `NET8_0_OR_GREATER`, was auch immer `DefineConstants` sagt. Eine XML-Datei neben einer eigenen Assembly, mit deren Namen, ist ihre Dokumentation.

## Was er vervollständigt

- **Member, Typen, lokale Variablen und Schlüsselwörter** der Stelle, an der die Einfügemarke steht, aus dem ganzen Projekt
  und seinen Referenzen.
- **Nach einem Zeichen, das etwas beginnt**: einem Punkt, dem Leerzeichen nach `new` oder `override`, `<` in einem
  Dokumentationskommentar, `#` einer Direktive. Ein Argument, nach einem `(`, einem `[` oder einem Komma und seinem
  Leerzeichen, öffnet nur dort eine Liste, wo ein Wert erwartet wird, den die Liste nennen kann, wie der eines Enums, also
  beginnt Enter nach jedem anderen eine Zeile.
- **In einer Zeichenkette, die ein Muster ist**: die Teile eines regulären Ausdrucks und des Formats eines Datums, so
  geschrieben, wie die Zeichenkette sie braucht, samt ihrer Escapes.
- **Der ausgewählte Eintrag sagt, was er ist**: seine Signatur neben ihm, seine Dokumentation unter der Liste.
- **Ein Eintrag, der mehr als ein Name ist, schreibt alles.** `override ToS` bietet `ToString()` an, und ihn anzunehmen
  schreibt die ganze Methode an die Stelle des Schlüsselworts, eingerückt wie die Datei, mit der Einfügemarke in ihrem Rumpf,
  als einen Schritt beim Rückgängigmachen. Ein nach einem Aufruf getipptes `await` kommt vor ihn.
- **Ein danach getipptes Zeichen nimmt den Eintrag an, für den das Wort kurz steht**, wie in Visual Studio: `Cons.`
  nimmt `Console` an und geht weiter. Jedes andere Wort bleibt, wie es getippt ist, und ebenso `items[start..]`,
  `new { Name = "a" }`, ein verworfener Wert und ein noch nicht deklarierter Name. Ist kein Buchstabe getippt, wird der
  erwartete Eintrag angenommen und der, zu dem eine Taste oder der Zeiger ging. Wo das Wort ein neuer Name sein kann,
  der Parameter eines Lambdas, nimmt kein Zeichen an.

Ein Typ, dessen Namespace die Datei nicht importiert, wird nicht angeboten. Sein `using` käme an den Anfang der Datei, und
ein Eintrag schreibt in seine eigene Zeile. Sein Name, ganz getippt, bleibt, wie er getippt ist. Eine Methode zum Überschreiben wird angeboten, gleich welche Typen sie hat, und
ohne das `using` geschrieben.

## Was er über den Code sagt

Dieselbe Datei beantwortet die übrigen Fragen des Editors. Geben Sie sie jedem Parameter, der eine Antwort haben soll:

```csharp
public override VisualNode Build(ComponentContext context)
{
    var file = _project.File("Script.cs");
    return new CodeEditor(_code, "csharp")
    {
        Height = SizeValue.Fill,
        OnChanged = code => _code = code,
        Completions = [file],
        HoverProviders = [file],
        SignatureProviders = [file],
        DefinitionProviders = [file],
        ReferenceProviders = [file],
        SymbolProviders = [file],
        FoldProviders = [file],
        OnOpenRequested = place => Open(place.Document, place.Range),
    };
}
```

- **Die Karte über einem Namen** nennt seine Signatur, die der Überladung, die der Aufruf nimmt, und seine Dokumentation.
- **Das Feld über einem Aufruf** listet, was dort aufgerufen werden kann, und markiert das Argument, das gerade
  geschrieben wird. Ein benanntes Argument markiert diesen Parameter, wo immer er steht.
- **Zur Definition, zum Typ und zu den Implementierungen** geht es über die Dateien des Projekts hinweg. Eine Stelle in
  einer anderen Datei kommt bei `OnOpenRequested` mit dem Namen an, unter dem das Projekt sie kennt. Der Typ einer
  `List<Circle>` ist `Circle`, und ein partieller Typ hat so viele Stellen wie Teile. Ein Member einer Assembly hat
  keinen Text, zu dem man gehen könnte.
- **Die Verweise** sind die des ganzen Projekts, die Deklaration eingeschlossen.
- **Gehe zu Symbol** listet die Typen, ihre Member und die lokalen Funktionen, jeweils mit Typ und Parametern.
- **Ein Rumpf klappt auf die Zeile zusammen, die ihn benennt**, die Zeile seiner schließenden Klammer eingeschlossen.
  Auch die `using`-Zeilen, die Kommentare, die Regionen und die Fälle eines `switch` lassen sich falten.

Die Symbole und die Faltungen kommen allein aus dem Text, also hat auch eine Datei beides, die nicht kompiliert.

## Wo er läuft

In einer Desktop-App auf [Photon](Photon-de), im Prozess der App. Keine Anfrage verlässt ihn, und kein anderer Prozess wird
gestartet. Eine Frage arbeitet auf einem anderen Thread als dem, der zeichnet.

Auf einem Telefon wird er nicht unterstützt: Das .NET, das das Paket neben einer Desktop-App veröffentlicht, bleibt aus der
eines Telefons heraus.

Eine Seite kann ihn nicht ausführen: Der Browser hat kein .NET. Eine Komponente, die im Web einen seiner Typen nennt, lässt
den Build mit [EQ2010](Diagnostics-de) fehlschlagen.

## Die App veröffentlichen

Es gibt nichts zu deklarieren. Die App vervollständigt veröffentlicht genauso wie aus ihrem Build, samt Dokumentation: mit
Trimming, in einer einzigen Datei oder auf einem Rechner ohne installiertes .NET. Vorab kompiliert (`PublishAot`) wird sie
nicht unterstützt.

`dotnet publish` schreibt das .NET, aus dem Ihr Code vervollständigt wird, 37 MB, in den Ordner `csharp-references`
neben der App. Er geht dorthin, wohin die App geht. Eine App, die ihr .NET mitbringt (`SelfContained`), hat den Ordner
auch neben ihrem Build. Roslyn bleibt ganz, daher ist eine App mit Trimming mit dem Paket rund 40 MB größer als ohne,
und ihr Build nennt die Assemblys von Roslyn in der Warnung IL2104. Sie ist erwartet.
