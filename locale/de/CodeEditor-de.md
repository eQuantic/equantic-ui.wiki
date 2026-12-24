# Code-Editor

> 🌐 Diese Seite auf: [English](CodeEditor) · [Português](CodeEditor-pt-BR) · [Español](CodeEditor-es) · [Français](CodeEditor-fr) · **Deutsch**

`CodeBlock` zeigt Code und `CodeEditor` bearbeitet ihn, mit den Tasten, der Suchleiste und dem
Rückgängig, die eine Person von einem Code-Editor erwartet. Beide zeichnen denselben Baum im Web und
auf Photon.

```csharp
[Page("/editor")]
public sealed class EditorPage : StatefulComponent
{
    private string _code = "var total = items.Sum(item => item.Price);";
    private string _position = "Ln 1, Col 1";

    public override VisualNode Build(ComponentContext context) => Column(gap: Space.S3, children:
    [
        new CodeEditor(_code, "csharp")
        {
            Height = 320,
            OnChanged = code => _code = code,
            OnSelectionChanged = range => SetState(() =>
                _position = $"Ln {range.Focus.Line + 1}, Col {range.Focus.Column + 1}"),
        },
        Text(_position, TypeRole.Caption),
    ]);
}
```

Der Editor behält sein eigenes Dokument. `_code` ist der Text, mit dem er öffnet, und `OnChanged` gibt
nach jeder Bearbeitung den ganzen Text zurück, für ein Speichern oder eine Vorschau.

Die Seite hat zwei Teile:

- **In einer Seite verwenden:** [`CodeBlock`](#codeblock-die-schreibgeschützte-oberfläche),
  [`CodeEditor`](#codeeditor-die-bearbeitbare-oberfläche) und seine Tasten,
  [die Suche](#suchen-zuordnen-und-dateien-die-zu-lang-zum-bauen-sind) und
  [die Diff-Ansicht](#die-diff-ansicht).
- **Eine IDE darauf bauen:** das Modell unter beiden Komponenten, von [den Teilen](#die-teile) und den
  Befehlen des Controllers bis zu den Verträgen, die ein Sprachdienst füllt,
  [Vervollständigung](#vervollständigung), [Probleme](#die-probleme-und-die-karte),
  [Signaturhilfe](#signaturhilfe) und [Falten](#code-falten).

Wie der Editor zeichnet und misst, und warum er auf beiden Zielen auf derselben Zelle landet, steht in
[Interna des Code-Editors](CodeEditorInternals-de).

## `CodeBlock`: die schreibgeschützte Oberfläche

Das Modell zeichnet sich durch eine Komponente. Jede Zeile wird eine `Row` aus gefärbten
`Text`-Läufen, und darum braucht es keine Unterstützung der Engine über die nichtproportionale
Schrift hinaus: derselbe Baum rendert als GPU-Pixel und als DOM.

```csharp
new CodeBlock(source, "csharp")
{
    ShowLineNumbers = true,
    FirstLineNumber = 120,          // ein aus Zeile 120 zitierter Ausschnitt sagt 120
    MaxHeight = 320,                // begrenzt die Höhe und scrollt darüber hinaus
    ActiveLines = [4],              // die aktuelle Zeile des Debuggers
    GutterMarkers = [new CodeGutterMarker(4, CodeGutterKind.Breakpoint)],
    Decorations  = [new CodeDecoration(range, CodeDecorationKind.Search)],
    OnGutterPressed = line => ToggleBreakpoint(line),
    OnCopy = () => clipboard.Write(source),
    Caption = "Program.cs",
}
```

| Eigenschaft | Wofür sie da ist |
|---|---|
| `Inverse` | Eine dunkle Platte in BEIDEN Modi: Code als Abbildung in einer Dokumentation, nicht als Steuerelement. |
| `Highlighter` | Verwende einen über Bilder hinweg wieder, damit das Färben inkrementell bleibt (ein Editor tut das; ein Ausschnitt braucht es nicht). |
| `Size` | Die eigene Größe des Codes; die Randspalte folgt ihr. |
| `Standalone` | Ob der Block die ganze Komponente ist (eigene Platte, eigener Viewport) oder nackter Inhalt, den etwas von außen rahmt und scrollt. Vorgabe true; `CodeEditor` setzt es auf false. |
| `ViewportWidth` | Wie breit der Viewport geworden ist, aus dem Layout zurückgegeben. Der Inhalt ist nie schmaler als das und nie breiter, als er sein muss. |

Zwei Regeln, die die Komponente hält und die leicht falsch zu machen sind:

- **Die Randspalte wird GEMESSEN, nicht geraten**: `context.MeasureText(lastNumber + "0", style)`.
  Eine Datei mit 1000 Zeilen braucht eine Spalte, die eine mit 10 nicht braucht.
- **Lange Zeilen scrollen zur Seite, sie brechen nie um.** Eine umgebrochene Codezeile hat das Eine
  verloren, was ihre Einrückung dir sagte.

## `CodeEditor`: die bearbeitbare Oberfläche

Dasselbe Zeichnen, plus die drei Dinge, die es zu einem Editor machen: ein Caret, eine Auswahl und
eine Tastatur.

```csharp
new CodeEditor(source, "csharp")
{
    Height = SizeValue.Fill,        // so hoch wie sein Platz: der Bereich einer IDE
    OnChanged = text => _dirty = true,
    OnSelectionChanged = range => _status = $"Ln {range.Focus.Line + 1}, Col {range.Focus.Column + 1}",
    Autofocus = true,
    ReadOnly = false,
}
```

Die Komponente besitzt einen `CodeEditorController` und übergibt ihn einem `CodeSurface`-Knoten. Eine
IDE greift nach `editor.Editor`, um Befehle auszuführen, die niemand getippt hat (ein Formatierer, ein
Umbenennen, die Bearbeitung eines Sprachservers), und sie machen sich rückgängig wie alles andere,
weil sie durch dieselbe Primitive gehen.

`OnChanged` wird für eine Bearbeitung erhoben und `OnSelectionChanged` für eine Bewegung, jedes nur
dann, wenn seine eigene Sache sich geändert hat: ein Pfeil ist keine Bearbeitung, und eine Statusleiste
hört auf das zweite.

### Eine Tastenkarte, zwei Oberflächen, zwei Traditionen

*Seit **0.2.0-preview.58***  <!-- eq:since 0.2.0-preview.58 symbol="enum KeyboardConvention" src="src/eQuantic.UI.Primitives" -->

`CodeKeymap.Handle(editor, key, modifiers, convention, clipboard)` ist der Ort, an dem ein
Tasten-NAME zu einem Befehl wird. Es ist schlichtes C#, also transpiliert es mit allem anderen und
beide Oberflächen rufen dieselbe Funktion: ein Photon-Host aus seinem Tastenereignis, der Browser aus
seinem `keydown`. Nichts darüber, was ⌥← oder ⇧Tab bedeuten, wird in einem Realisierer entschieden.

Sie spricht beide Tastaturtraditionen, denn sie sind sich genau über die Tasten uneinig, von denen ein
Editor lebt: ⌘← ist auf einem Mac „Zeilenanfang“ und Strg+← ist überall sonst „ein Wort zurück“. Der
Host sagt, in welcher seine Nutzer leben (`KeyboardConvention.Apple` unter macOS und iPadOS,
`Standard` überall sonst), und `KeyModifiers.Command` ist ⌘ auf der einen und Strg auf der anderen.

| Taste | Apple | Standard |
|---|---|---|
| ← → | ein Zeichen; `⌥` ein Wort; `⌘` der Rand der Zeile | ein Zeichen; Strg ein Wort |
| ↑ ↓ | eine Zeile; `⌘` der Rand des Dokuments | eine Zeile (Strg+↑ und Strg+↓ scrollen eine Ansicht und bleiben dem Host) |
| Home / End | der Rand der Zeile; `⌘` der des Dokuments | der Rand der Zeile; Strg der des Dokuments |
| PageUp / PageDown | eine Seite | eine Seite |
| `⇧` + eine davon | erweitert vom Anker aus | erweitert vom Anker aus |
| Enter | eine neue Zeile, die Einrückung erbend (eine Ebene mehr nach `{`) | dasselbe |
| Tab / `⇧`Tab | einrücken / ausrücken: die Auswahl, oder zum nächsten Tabstopp; in einem Snippet sein nächster oder voriger Tabstopp | dasselbe |
| Backspace / Delete | ein Zeichen; `⌥` ein Wort; `⌘`⌫ die Zeile bis zum Caret; führender Weißraum geht einen ganzen Schritt | ein Zeichen; Strg ein Wort |
| rückgängig / wiederholen | `⌘Z` / `⇧⌘Z`, und `⌘Y` | Strg+Z / Strg+Umschalt+Z, und Strg+Y |
| alles auswählen, kopieren, ausschneiden, einfügen | `⌘A` `⌘C` `⌘X` `⌘V`; ein Kopieren ohne Auswahl nimmt die Zeile | Strg+A, C, X, V, dasselbe |
| kommentieren | `⌘/` schaltet Zeilenkommentare um (nichts in einer Sprache, die keine hat) | Strg+/ |
| Zeilen | `⌥↑` `⌥↓` verschieben sie, `⇧⌥↑` `⇧⌥↓` kopieren sie, `⇧⌘K` löscht sie, `⌃J` verbindet sie (`⌘J` auch: ein Browser meldet Strg als die Befehlstaste) | Alt+↑ ↓, Umschalt+Alt+↑ ↓, Strg+Umschalt+K; keine Taste zum Verbinden, wie in VS Code |
| eine neue Zeile, wo immer das Caret steht | `⌘↩` unter seiner Zeile, `⇧⌘↩` darüber | Strg+Enter, Strg+Umschalt+Enter |
| Carets | `⌥⌘↑` `⌥⌘↓` fügen über oder unter jedem Caret eines hinzu, `⌘D` das nächste Vorkommen, `⇧⌘L` jedes; `⌥` und ein Druck fügt eines hinzu oder nimmt es weg, `⇧⌥` und ein Ziehen wählen eine Spalte | Strg+Alt+↑ ↓, Strg+D, Strg+Umschalt+L; Alt und ein Druck, Umschalt+Alt und ein Ziehen |
| gehe zu, und zurück | `⌃G` eine Zeile, `⇧⌘O` ein Symbol; `⌃-` und `⌃⇧-` gehen die Sprungliste durch | Ctrl+G, Ctrl+Shift+O; Alt+← und Alt+→ |
| Definitionen und Verweise | `F12` die Definition, `⌘F12` die Implementierungen, `⇧F12` die Verweise, `F4` `⇧F4` durch sie; `⌘` und ein Klick auf einen Namen | F12, Ctrl+F12, Shift+F12, F4 und Shift+F4; Ctrl und ein Klick |
| Escape | verlässt ein Snippet, nimmt dann die anderen Carets weg, dann gibt es Tab frei (unten) | dasselbe |

**Tasten sind Befehle, und die Tastenkarte ist Daten** (*Seit 0.2.0-preview.66*). Jede Taste führt
einen `CodeCommand` aus, und `CodeKeymap.Defaults(convention)` ist die Tabelle oben, ein
`CodeKeyBinding` von einem `KeyChord` zu einem Befehl, eine Tabelle für jede Tradition. Ein Akkord
nennt seine Modifikatoren genau: ⌥← springt auf einem Mac über ein Wort, und ⌃⌥⇧← gehört niemandem,
also gehört ein Akkord, den die Tabelle nicht nennt, dem Host. Ein Akkord kann mehrere Befehle nennen,
der Reihe nach versucht, bis einer läuft: ↓ ist der nächste Eintrag der Vervollständigungsliste,
solange eine Liste sich zeigt, dann die nächste Überladung des Signaturfelds, dann eine Zeile tiefer.

**Befehle, und eigene Tasten.** `CodeEditorController.Execute(command)` führt einen Befehl ohne Taste
aus, wie es ein Menü oder eine Palette tut, und antwortet, ob er etwas getan hat, und `CanExecute` sagt, ob er es täte, damit ein Menü einen Eintrag ausgrauen kann. Ein Befehl,
der nichts zu tun findet, antwortet false, und der nächste Befehl, den sein Akkord nennt, läuft. Eine App legt ihre eigenen
Tastenbelegungen über die Vorgaben mit `CodeEditor.KeyBindings` (oder dem `KeyBindings` des
Controllers): ein Akkord, den sie belegt, gehört ihr allein, und einen an `CodeCommand.None` zu binden, gibt ihn dem Host zurück, zusammen mit den
vorgegebenen Akkorden, die auf ihm beginnen. Ihre Belegungen kommen vor jeder Vorgabe, auch die ersten Hälften ihrer
Akkorde aus zwei Tasten, also beginnt ein Akkord der App, der auf ⌘A beginnt, dort, obwohl die Vorgaben
auf ⌘A alles auswählen. Eine Belegung aus zwei Tasten nennt den Akkord, der zuerst kommt, wie ⌘K ⌘I,
wartet auf ihre zweite Hälfte nur, solange ihr Befehl laufen könnte, und die Taste, die sie vollendet,
gehört dem Editor, auch wenn der Befehl nichts zu tun findet.

```csharp
new CodeEditor(source, "csharp")
{
    KeyBindings =
    [
        new CodeKeyBinding(KeyChord.Command("d"), CodeCommand.SelectAll),
        new CodeKeyBinding(KeyChord.Command("a"), CodeCommand.None),   // ⌘A is the page's again
        new CodeKeyBinding(KeyChord.Command("u"), CodeCommand.ToggleLineComment) { First = KeyChord.Command("k") },
    ],
}
```

**Tab gehört dem Editor, und Escape gibt es zurück.** Ein Editor nimmt Tab, das ist der Sinn, und ein
Tastaturnutzer muss ihn dennoch verlassen können. Escape löst die Falle, also bewegt das nächste Tab
den Fokus weiter, statt einzurücken, und jede andere Taste spannt sie wieder. Escape selbst bleibt
unbeansprucht, bedeutet also weiterhin, was es um den Editor herum bedeutet (es schließt den Dialog,
in dem der Editor sitzt), und auf Photon nimmt es die Tastatur zusätzlich aus dem Editor. Ein
schreibgeschützter Editor nimmt Tab überhaupt nicht. Innerhalb eines Dialogs gilt dasselbe: der Dialog
lässt nur ein Tab umlaufen, das der Editor nicht genommen hat, also rückt ein Editor an jedem Ende
eines Dialogs weiterhin ein, und nach Escape geht das nächste Tab weiter, wie der Dialog umläuft.

**Text kommt von der Plattform, nie von einer Taste.** Was ein Tastendruck erzeugt, ist Sache der
Plattform (eine Tottaste, eine Eingabemethode, AltGr auf einem europäischen Layout, Diktat, „á“ aus
drei Ereignissen), also kommt Text als Zeichenkette an und geht an `HandleText`, wo die sich selbst
schließenden Paare und die Regel zum Überschreiten der schließenden leben. Die Komposition einer
Eingabemethode ist IM Dokument, während sie gebaut wird, in der eigenen Tinte des Codes
unterstrichen, und bestätigt sich als eine Bearbeitung; sie abzubrechen lässt das Dokument, wie es
war. Die Zwischenablage ist ebenfalls die der Plattform: im Web bleiben die Kopiertasten den eigenen
Kopier-, Ausschneide- und Einfügeereignissen des Browsers, die den Text tragen, also landet ein Einfügen aus einer anderen Anwendung. Copy und Cut schreiben über das eigene Kopierereignis des
Browsers, das die Taste auslöst, auf welcher Taste sie auch liegen, wie die von VS Code, und ein
Ausschneiden löscht nur, was die Zwischenablage erreicht hat. Ein Paste auf einer Taste, auf der der
Browser einfügt, wartet auf dessen Einfügeereignis, das den Text ohne Rückfrage bringt, und ein Paste auf
jeder anderen Taste liest über die Clipboard API (`navigator.clipboard.readText()`), wie der Web-Build
von VS Code: der Browser kann zuerst die Person um Erlaubnis fragen, und ein abgelehntes Lesen fügt
nichts ein.

### Die Randspalte bleibt, wo sie ist

*Seit **0.2.0-preview.25***  <!-- eq:since 0.2.0-preview.25 symbol="GutterCell" src="src/eQuantic.UI.Components" -->

Die Zahlen sind eine eigene Spalte, NEBEN dem seitlichen Scrollen und innerhalb des vertikalen: sie
fahren mit dem Code die Datei hinab und bleiben stehen, während er quer hinüber gleitet.

Die beiden anderen Anordnungen sind auf dieselbe Weise falsch. Innerhalb des Scrollens würden die
Zahlen mit dem Code wandern, und ein Leser verlöre die Nummer der Zeile, die er liest. Darüber gelegt,
glitte der Code UNTER eine deckende Spalte, und echte Zeichen verschwänden: `using` würde zu
`eQuantic.UI.Core;`, was wie ein Renderfehler aussieht und tatsächlich ein Schichtfehler ist.

Daneben bleiben beide wahr und keines gleicht das andere aus. Der Preis steht in den Metriken:

```
ContentLeft  =  das eigene linke Padding des Codes     ← wo Spalte 0 beginnt
             ≠  Randspalte + Padding                    ← die Randspalte zählt nicht mit
```

Spalte null ist der Ort, an dem das Caret, das Auswahlband und jede Dekoration zu zählen beginnen,
also ist ihr Ursprung eine Eigenschaft und nicht drei, und ihn zu bewegen bewegt alle drei auf
einmal. Der ABSTAND zwischen den Zahlen und dem Code gehört der Randspalte, nicht dem Code: Padding
innerhalb des Scrollens gleitet mit ihm weg, und die Ziffern würden am Ende das erste Zeichen
berühren.

## Suchen, zuordnen, und Dateien, die zu lang zum Bauen sind


### Suchen

`⌘F` (Strg+F) öffnet eine Leiste über der rechten oberen Ecke, darüber und nicht oberhalb: Code, der
springt, wenn du die Suche öffnest, hat die Zeile verloren, die du angesehen hast. Jeder Treffer ist
gewaschen und der AKTUELLE ist umrandet, denn ein „nächster Treffer“, der etwas Unsichtbares bewegt,
hat dir nichts gesagt.

Eine IDE mit eigener Suchoberfläche überspringt all das und setzt `Search` direkt:
ihre Treffer werden markiert, während die eigene Leiste des Editors geschlossen oder ihr Feld leer
ist.

#### Die Tastatur in der Suchleiste

*Seit **0.2.0-preview.58***  <!-- eq:since 0.2.0-preview.58 symbol="CloseFind" src="src/eQuantic.UI.Components" -->

- **Das Feld nimmt die Tastatur**, wenn die Leiste öffnet, und behält sie: Enter und die Pfeilspitzen
  schreiten durch die Treffer, und die Zählung liest `3/17`. Sie zählt, was IHR Feld sucht, also zeigt
  ein leeres Feld keine Zählung.
- **Ein Schritt wählt den Treffer aus**, was ihn enthüllt, und die App hört die Bewegung auf
  `OnSelectionChanged`, wie sie es tut, wenn eine Taste das Caret bewegt.
- **Escape schließt die Leiste**, wo auch die Tastatur ist, in der Leiste oder im Code, und gibt die
  Tastatur dem Code zurück.
- Der Schließknopf ist in der Sprache der Oberfläche benannt (`SdkStrings.CloseFind`).

### Suchen nach Muster, und ersetzen

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="record CodeSearch" src="src/eQuantic.UI.Code" -->

Drei Optionen stehen neben dem Feld, wie in VS Code: Groß- und Kleinschreibung, ganzes Wort und regulärer
Ausdruck. Ein ganzes Wort ist ein Treffer, der an keinem Ende ein Wort zerschneidet, im einfachen Text wie in
einem Muster. `⌥⌘F` (Strg+H) öffnet die Leiste mit einem Ersetzungsfeld unter dem ersten, und der Pfeil vor dem
Feld tut es auch.

| | Apple | Standard |
|---|---|---|
| suchen, und suchen mit dem Ersetzungsfeld | `⌘F`, `⌥⌘F` | Strg+F, Strg+H |
| der nächste Treffer, und der vorige | `⌘G` `⇧⌘G`, F3 `⇧`F3 | F3, Umschalt+F3 |
| Schreibung, ganzes Wort, regulärer Ausdruck | `⌥⌘C`, `⌥⌘W`, `⌥⌘R` | Alt+C, Alt+W, Alt+R |
| einen ersetzen, alle ersetzen | `⇧⌘1`, `⌥⌘`Enter | Strg+Umschalt+1, Strg+Alt+Enter |
| alle auswählen, ein Caret auf jedem | `⌥`Enter | Alt+Enter |
| im Suchfeld | Enter der nächste, `⇧`Enter der vorige | ebenso |
| im Ersetzungsfeld | Enter ersetzt einen, `⌘`Enter alle | Enter ersetzt einen |

- **Die Suche geht von der Auswahl aus**, wenn sie auf einer Zeile liegt, maskiert, wenn der reguläre Ausdruck an
  ist. Die Suche überdauert die Leiste: F3 geht bei geschlossener Leiste weiter durch die Treffer.
- **Ein Muster ist .NETs `Regex` auf jedem Ziel.** Es läuft über jede Zeile für sich, also sind `^` und `$` die
  Enden einer Zeile, es sei denn, es kann einen Zeilenumbruch treffen, wie `\n` oder `\W` es können: Dann darf
  ein Treffer über Zeilen gehen. Ein Muster, das sich nicht suchen lässt, sagt unter dem Feld warum und markiert
  nichts. In einer Seite gehört ein Rückverweis (`\1`) dazu, bis die Schreibung beachtet wird, weil ein Browser
  ihn nach einer anderen Regel vergleicht.
- **Ersetzen schreibt über den Treffer, den du siehst.** Der erste Druck wählt ihn aus, der nächste schreibt
  darüber und geht weiter. Alle zu ersetzen ist ein einziger Schritt zum Rückgängigmachen. Mit dem regulären
  Ausdruck liest die Ersetzung .NETs Ersetzungen (`$1`, `${name}`, `$&`, `$$`) und `\n`, `\t` und `\\`. Im
  einfachen Text wird sie geschrieben, wie sie ist.
- **Die Leiste sagt, wo du bist**, `3 von 12` oder dass es keine Ergebnisse gibt, in der Sprache der Oberfläche,
  und ein Screenreader hört die Änderung. Ein schreibgeschützter Editor sucht und bietet kein Ersetzen an.

`CodeEditorController.Find` ist die Sitzung, die die Leiste zeichnet, also steuert eine App sie ganz ohne Taste:

```csharp
var editor = new CodeEditorController(text, CodeLanguages.CSharp);

editor.Find.Search = new CodeSearch(@"(\w+)\.Name", MatchCase: true, IsRegex: true);
editor.Find.Replacement = "Name($1)";
editor.Find.Next();         // wählt den ersten Treffer nach dem Caret aus
editor.Find.Replace();      // schreibt darüber und wählt den nächsten aus
editor.Find.ReplaceAll();   // alle übrigen, in einem Schritt zum Rückgängigmachen
```

Der Editor auf dem Bildschirm zeigt jeden davon, und `OnChanged` und `OnSelectionChanged` erfahren es wie bei
einer Taste. Die Tasten, die die Leiste öffnen, antworten nur, wo sie gezeichnet wird: in den Seiten eines
`CodeDiff` und in einer Zelle in Bearbeitung gehen sie an die Suche des Browsers weiter. Wer eine eigene Leiste
über einem Controller zeichnet, sagt es mit `editor.Find.HasBar = true`.

Ihre Befehle laufen aus einem Menü wie jeder andere (`Execute(CodeCommand.FindReplace)`), und eine eigene Taste
für einen davon antwortet im Code und in der Leiste. Ein `CodeSearch` ist auch das, was `FindAll`, `FindNext` und
das `Search` des Editors nehmen, für eine IDE mit eigener Suchoberfläche:

```csharp
new CodeEditor(source, "csharp") { Search = new CodeSearch("total", WholeWord: true) }
```

### Klammern

`MatchBrackets` (standardmäßig an) umrandet die Klammer, an der das Caret steht, und die, zu der sie
passt. Ein Caret sitzt ZWISCHEN Zeichen, gehört also der Klammer auf jeder seiner Seiten, und die
DAHINTER gewinnt: hat man eben `)` getippt, ist das die, die man meint.

Beide Marken sind `CodeDecorationKind.Outline`, keine Waschung: eine Waschung würde das Zeichen
verbergen, auf das die Marke zeigt.

### Dekorationen sind Bereiche

Eine Dekoration ist ein BEREICH, und sie zeichnet sich als ein Rechteck je Zeile, die sie umspannt,
dieselbe Arithmetik, die das Auswahlband verwendet.

| Art | Was sie zeichnet |
|---|---|
| `Highlight` | eine Hintergrundwaschung: ein Suchtreffer, ein Symbol unter dem Caret |
| `Outline` | einen Kasten um den Bereich: eine passende Klammer |
| `Squiggle` | eine Welle darunter: ein Problem |
| `Dots` | drei Punkte unter seinem Anfang: einen Hinweis |
| `Strike` | einen Strich hindurch: in einem Diff gelöscht, unerreichbarer Code |

Auf einer `Inverse`-Platte nimmt jede davon die DUNKLE Hälfte ihrer Farbe, aus demselben Grund wie die
Tokens: ein Token im hellen Modus über dunklem Code liest sich wie ein Renderfehler.

### Virtualisierung

Ein BEGRENZTER `CodeEditor` baut nur die Zeilen, die der Viewport zeigen kann, plus einen Rand auf
jeder Seite, damit ein Scrollen um eine Zeile nichts baut. Über und unter dem Fenster sitzt je ein
Abstandhalter, also ist der Inhalt weiterhin so hoch wie die Datei und die Scrollleiste sagt die
Wahrheit.

Alles andere, was ein Build zeichnet, ist mit den Zeilen gefenstert: die Bänder der Auswahl, die
Treffer einer Suche (einmal je Suche gefunden, nicht je Build) und jede andere Marke werden nur für
die Zeilen im Blick gemacht, und die breiteste Zeile, die die Breite des Codes festlegt, wird einmal
je Dokument gemessen. Ein Scrollschritt über 50.000 Zeilen mit allem ausgewählt und eingeschalteter
Suche dauert etwa 3 ms.

Beide Zahlen kommen aus dem Layout, über zwei Kanäle an `ScrollView`:

```csharp
new ScrollView(content)
{
    OnScrolled = offset => …,          // wo es IST, wann immer sich das ändert
    OnViewportChanged = height => …,   // wie hoch es geworden ist
}
```

Sie sind der Ausgangskanal zum Eingangskanal von `Offset`, und sie sind es, was jede lange Liste
möglich macht: ohne sie lebt der Versatz im Host und keine Komponente kann fragen. Das erste Bild hat
keines von beidem und baut alles, was für einen Ausschnitt richtig ist; das zweite kennt beide und
engt ein. Im Web wird der Viewport gemessen, sobald das Rendern geschrieben ist, und erneut, wann
immer er seine Größe ohne jedes Rendern ändert (das Fenster wurde skaliert, ein Teiler gezogen), also
baut ein `Fill`-Editor in einem Bereich, der gewachsen ist, die Zeilen, die der Bereich jetzt zeigt.

#### Die Höhe des Editors

*Seit **0.2.0-preview.58***  <!-- eq:since 0.2.0-preview.58 symbol="public SizeValue Height" src="src/eQuantic.UI.Components/CodeEditor.cs" -->

`Height` sagt, wie hoch der Editor ist. `Hug`, die Vorgabe, ist so hoch wie der Code, bis zu
`MaxHeight`, wenn eines gesetzt ist; `Fill` nimmt die Höhe, die sein Platz ihm gibt, und so verwendet
der Bereich einer IDE es; und eine feste Höhe sind so viele dp. Alles außer einem ungedeckelten `Hug`
ist begrenzt, und ein begrenzter Editor mit einem `MaxHeight` nimmt die Höhe seines Platzes bis zur
Deckelung. Ohne Grenze gibt es keinen Viewport und kein Fenster, und jeder Tastendruck baut jede
Zeile.

Der Code eines begrenzten Editors füllt seinen Viewport, wie kurz die Datei auch ist: ein Druck unter
der letzten Zeile setzt das Caret an das Ende des Dokuments, wie in jedem Code-Editor, und ein Ziehen
von dort wählt zurück bis dorthin, wo es anhält. Die Füller eines Diffs nach seiner letzten Zeile sind
ebenfalls Zeilen, und ein Druck auf einen landet auf dieser Zeile an ihrer Spalte, wie auf jedem
Füller. *Seit 0.2.0-preview.61*.

`Fill` folgt der Layoutregel: in einem Elternteil ohne eigene Grenze, etwa einer Seite, die scrollt,
ist es so hoch wie der Code, auf beiden Zielen. Gib ihm einen Platz mit einer Höhe.

#### Eine kurze Datei füllt den Viewport

*Seit **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="public bool FillViewport" src="src/eQuantic.UI.Primitives" -->

Der Code füllt seinen Viewport durch das LAYOUT, ab dem ersten Frame, und lässt den Editor nie von selbst
scrollen: Eine kurze Datei scrollt um nichts, mit Zeilennummern oder ohne, wo immer eine Scrollleiste
Platz einnimmt. Beide Scroll-Ansichten füllen ihren Viewport (siehe
[Ein Koordinatenraum](CodeEditorInternals-de#ein-koordinatenraum)), also ist der Code so hoch wie der
Raum unter der seitlichen Leiste, den der Browser aus der Inhaltsbox eines Scrollers herauslässt.

### Die Tastatur verlangen

*Seit **0.2.0-preview.58***  <!-- eq:since 0.2.0-preview.58 symbol="FocusVersion" src="src/eQuantic.UI.Primitives" -->

Eine IDE legt die Tastatur zurück in den Code, nachdem ein Bereich darüber schließt, oder wenn eine
Datei öffnet:

```csharp
editor.Editor.RequestFocus();
```

Die Anforderung gehört dem MODELL (`ICodeSurfaceModel.FocusVersion`), also beachtet sie, welcher Host
die Oberfläche auch zeichnet, einmal: eine vor dem ersten Bild gestellte Anforderung wird beachtet,
wenn die Oberfläche gezeichnet wird, und eine schon beachtete wird nicht erneut beachtet, wenn die
Oberfläche irgendwo anders gezeichnet wird. Die eigene Suchleiste des Editors nutzt sie beim
Schließen.

`Autofocus` wird einmal je MONTAGE beachtet, wie ein Browser es tut: ein Feld oder ein Editor, der
erscheint, nimmt die Tastatur von dem, was sie hielt, denn er erschien, weil jemand ihn geöffnet hat,
und einer, der geht und zurückkommt, verlangt erneut.

## Die Diff-Ansicht

*Seit **0.2.0-preview.59***  <!-- eq:since 0.2.0-preview.59 symbol="class CodeDiff" src="src/eQuantic.UI.Components" -->

`CodeDiff` zeichnet zwei Versionen eines Textes und was sich zwischen ihnen unterscheidet, wie eine
Durchsicht es tut. Es ist eine Write-once-Komponente: derselbe Baum im Web und auf Photon.

```csharp
new CodeDiff(before, after, "csharp")
{
    OriginalCaption = "Invoice.cs (main)",
    ModifiedCaption = "Invoice.cs",
    MaxHeight = 460,
    OnChanged = text => Save(text),   // jede Bearbeitung der geänderten Seite, mit ihrem ganzen Text
}

// Eine Änderung, wie git sie schreibt: eine Datei eines Patches, die sich nur liest.
CodeDiff.OfPatch(CodePatch.Parse(patchText)[0], "csharp")
```

- **Nebeneinander** sind die beiden Seiten an jeder Änderung auf gleicher Höhe: die Seite mit weniger
  Zeilen wird gefüllt, also ist die Zeile nach einer Änderung auf beiden in derselben Reihe. **Inline**
  (`Inline = true`, oder der Schalter der Werkzeugleiste) werden die Zeilen, die eine Änderung entfernt
  hat, zwischen die Zeilen gezeichnet, die sie ersetzt haben, mit den Nummern des Originals neben
  denen der geänderten.
- Eine geänderte Zeile ist über ihre Reihe hinweg gewaschen, und die Wörter, die sich darin geändert
  haben, sind markiert, aus den inneren Änderungen von `CodeDiffer`.
  Ein geändertes Wort wird im primären Text des Themes gezeichnet, auf einem Hintergrund, der schwach genug ist,
  dass es in jedem Theme, hell und dunkel, mit 4,5:1 oder mehr lesbar ist: Die Syntaxfarben sind für die Fläche
  des Codes selbst gewählt, und in einem geänderten Wort ist die Änderung das, was zu lesen ist.
  *Seit 0.3.0-preview.2*.
- Eine Folge unveränderter Zeilen, die länger als `Context` ist (3 auf jeder Seite einer Änderung),
  faltet sich zu einer Reihe, die sagt, wie viele Zeilen sie hält, und öffnet sich bei einem Druck. Ein
  Schritt, eine Suche oder ein Caret, das in einer Faltung landet, öffnet sie.
  Eine Faltung nimmt einen Druck, aber keinen Tab-Stopp, und ebenso nichts anderes, was im Text einer Seite
  gezeichnet ist: Die Tastatur erreicht, was eine Faltung verbirgt, über das Caret der Seite.
  *Seit 0.3.0-preview.2*.
- **F7** und **Umschalt+F7** schreiten zur nächsten und zur vorigen Änderung (auch VS Codes Alt+F5),
  und die Pfeile der Werkzeugleiste ebenso, an jedem Ende umlaufend. Ein Schritt bewegt beide Carets,
  und das ist es, was die Änderung auf beiden Seiten enthüllt. Die Tasten gehören dem Diff: von zwei
  Diffs auf einer Seite schreitet das, in dem die Tastatur ist.
- Jede Seite ist numeriert, wie ihre Datei es ist. Die Seiten eines Patches sind numeriert, wie der
  Patch es sagt, und die Zeilen, die ein Patch auslässt, sind eine Reihe mit dem Kopf ihres Stücks an
  ihrer Stelle.
- Die geänderte Seite BEARBEITET, wenn das Diff aus zwei Texten besteht und nicht `ReadOnly` ist, und
  sie wird nach jeder Bearbeitung erneut verglichen. Wie bei `CodeEditor.InitialCode` öffnet
  `Modified` das Dokument, und das Dokument ist vom ersten Tastendruck an das eigene des Diffs.
  `Editor` ist der Controller der geänderten Seite, den eine IDE wie den jedes Editors treibt.
- Beide Seiten liegen in einem vertikalen Scrollen, also können sie nicht auseinanderdriften, jede mit
  ihrem eigenen seitlichen Scrollen. `Height` ist Hug (bis `MaxHeight`), Fill oder fest, und nur die
  Reihen im Blick werden gebaut.

Darunter zeichnet `CodeBlock` REIHEN statt Zeilen, wenn ihm eine `CodeRows`-Karte gegeben wird
(`Rows`): eine Füllreihe (`CodeFiller`), eine Zeile eines anderen Dokuments, zwischen zwei eigene
gezeichnet (`FillerDocument`), und eine Faltung (`CodeCollapse`). Ein Diff ist eine Verwendung davon,
und eine eigene Ansicht einer App, die Reihen braucht, die ihr Dokument nicht hat, ist eine andere.

Was es festnagelt: die Komponente auf Photons Layout (`CodeDiffComponentTests`: die Seiten auf gleicher
Höhe, die Inline-Reihenfolge, eine Faltung, die sich bei einem Druck über die eigene Verteilung des
Hosts öffnet, die Schritte und ihr Umlauf, eine erneut verglichene Bearbeitung, die Ansicht eines
Patches, die Tasten zweier Diffs), die Reihen darunter (`CodeBlockRowsTests`), und die `/diff`-Seite
des Samples, in einem Browser abgegangen.

## Zwei Texte vergleichen

*Seit **0.2.0-preview.59***  <!-- eq:since 0.2.0-preview.59 symbol="class CodeDiffer" src="src/eQuantic.UI.Code" -->

`CodeDiffer` antwortet, was sich zwischen zwei Texten unterscheidet: die Zeilen, und innerhalb jeder
geänderten Region die Wörter. Es ist das, was eine Diff-Ansicht zeichnet und was eine IDE liest, um
eine Datei gegen ihren letzten Commit zu zeigen.

```csharp
var changes = CodeDiffer.Compare(original, modified);   // two CodeDocuments
foreach (var change in changes)
{
    // OriginalCount Zeilen ab OriginalStart wurden ModifiedCount Zeilen ab ModifiedStart.
    // Eine Zahl von 0 ist eine Einfügung, oder eine Löschung, an dieser Zeile.
    foreach (var inner in change.Inner)
    {
        // inner.Original wurde inner.Modified: die Wörter, in den Positionen jeder Seite.
    }
}

CodeDiffer.CompareLines(originalLines, modifiedLines);   // or two lists of lines
```

Das Zeilen-Diff ist Myers' kürzestes Bearbeitungsskript, das git mit `--minimal` berechnet: so wenige
Zeilen entfernt und hinzugefügt, wie die beiden Texte es erlauben. Der gemeinsame Kopf und Schwanz
werden zuerst abgeschnitten, also folgt der Preis der Größe der Änderung statt der Größe der Datei.
Das Wort-Diff lässt denselben Algorithmus über die Tokens einer geänderten Region laufen (Folgen von
Wortzeichen, Folgen von Weißraum, jedes andere Zeichen für sich, und ein Surrogatpaar ganz), mit einem
Zeilenumbruch zwischen zwei Zeilen, also liest sich eine in zwei geteilte Zeile als der Umbruch, der
sie ist.

Zwei Bereiche, die zu weit auseinanderliegen, um durchsucht zu werden, jenseits von 2.000 Runden,
werden ganz markiert: ein längeres Skript als das kürzeste, und dennoch ein richtiges. Eine Zahl von
Runden und keine Uhr, damit .NET und das Web am selben Punkt aufhören und dasselbe antworten. Eine
geänderte Region mit mehr als 20.000 Tokens auf einer Seite wird ebenfalls ganz markiert, ohne Wörter,
und es ist bekannt, sobald die Grenze überschritten ist: die Tokens darüber hinaus werden nie gebaut,
also kostet eine Zeile mit einer Million Satzzeichen so viel wie 20.000.

Was es festnagelt: die Gestalten, die eine Diff-Ansicht zeigt, von Hand; 500 zufällige Paare gegen eine
längste gemeinsame Teilfolge (das Skript baut den geänderten Text wieder auf und ist so kurz, wie es
sein kann); gits eigene `--minimal`-Zählungen an echten Dateien aus der Geschichte des Repositorys;
und der Zwilling in der ausgelieferten Laufzeit, Änderung für Änderung verglichen, Wörter
eingeschlossen, mit dem C#.

## Die Teile

Das SDK liefert das **Modell eines Code-Editors**, nicht bloß einen Kasten mit Syntaxfärbung: ein
Dokument aus Zeilen, einen inkrementellen Hervorheber, eine Rückgängig-Geschichte, die in Wörtern
denkt, und einen Controller, dessen Methoden die Befehle sind, die eine IDE in ihre Menüs legt. Das
Modell lebt in `eQuantic.UI.Code`, einer eigenen Assembly zwischen Primitives und Components, die das
SDK mit ihnen mitbringt: reine Logik **ohne Pixel**, und das lässt eine darauf gebaute App ihre
eigenen Editierbefehle ohne Bildschirm testen, und das lässt denselben Editor als GPU-Pixel nativ und
als DOM im Web laufen. Primitives behält nur den `CodeSurface`-Knoten und das Protokoll, über das ein
Realisierer mit dem Editor spricht (`ICodeSurfaceModel`), also weiß ein Realisierer nichts von der
Engine und die Engine nichts von irgendeinem Realisierer.

> **Warum überhaupt eine Modellschicht?** Weil „ein Editor“ zu 90 % Arithmetik ist: auf welcher
> Spalte ein Caret nach ↓ durch eine kurze Zeile landet, was Backspace innerhalb der Einrückung tut,
> welche Klammer zu welcher passt. Verdrahte das in ein Steuerelement und es lässt sich nur durch
> Klicken prüfen. Halte es hier und es wird durch Behaupten geprüft.

| Typ | Was es ist |
|---|---|
| `CodeDocument` | Der Text, als **Zeilen** gehalten. Unveränderlich: jede Bearbeitung gibt ein neues Dokument zurück (das ist, was das Rückgängig behält). |
| `CodePosition` / `CodeRange` | Eine Zeile+Spalte, und ein **gerichtetes** Paar (Anker → Fokus), damit Shift+Pfeil weiß, welches Ende es zieht. |
| `ICodeLanguage` | Ein Tokenisierer Zeile für Zeile mit übertragenem Zustand, dazu die `Rules` der Sprache. |
| `CodeHighlighter` | Die Farben eines Dokuments, **inkrementell** aktuell gehalten. |
| `CodeHistory` | Rückgängig und Wiederholen: ein Schritt sind die Bearbeitungen, die ein Befehl gemacht hat, und eine Folge von Tastendrücken verschmilzt zu einem. |
| `CodeEditorController` | Jeder Editierbefehl, auf einem Dokument und einer Auswahl: der Editor minus die Pixel. |
| `CodeLineCells` | Wo eine Zeile auf dem Gitter landet: die Zelle, bei der jedes Textelement beginnt, und die Breite der Zeile in Zellen. |
| `ICodeSurfaceModel` | Was ein Realisierer dem Editor sagen darf (eine Taste, etwas Text, eine Komposition, den Zeiger, die Zwischenablage, den Fokus) und ihn fragen darf (die Carets zum Malen, und was ein Screenreader ihn enthalten hört, `Reading`). In Primitives, neben `CodeSurface`, das sagt, ob sein Inhalt ungültig ist und warum (`Invalid`, `Description`), wie es ein Texteingabefeld sagt. |

## Dokumente sind Zeilen

```csharp
var document = CodeDocument.FromText(File.ReadAllText(path));   // CRLF, CR and LF all accepted
document.LineCount;                    // 42
document.Line(7);                      // "    public void Run()"
document.OffsetOf(new CodePosition(7, 4));   // ↔ PositionOf(offset)
```

Zeilen statt einer Zeichenkette, weil alles, was ein Editor tut, die Gestalt einer Zeile hat: die
Randspalte numeriert sie, der Tokenisierer färbt sie eine nach der anderen, das Caret bewegt sich
zwischen ihnen, und ein Tastendruck darf kein Megabyte neu kopieren.

Eine Editierprimitive, **einen Bereich durch Text ersetzen**, deckt Einfügen (leerer Bereich),
Löschen (leerer Text) und Tippen über eine Auswahl (beides) ab:

```csharp
var next = document.Replace(range, "renamed", out var caret);
```

`Clamp` heftet jede Position in das Dokument, und darum muss keine Navigation an die Ränder denken.
`LineStart` setzt das Home um, das jeder Editor hat: das **erste nicht leere** Zeichen, und Spalte
null nur dann, wenn das Caret schon dort ist.

## Sprachen

Enthalten: **C#**, **TypeScript/JavaScript**, **Python**, **JSON**, **XML** (und `.csproj`/`.plist`
dazu), und einfacher Text als Rückfall, der immer rendert.

```csharp
var language = CodeLanguages.For("cs");          // by name or extension; PlainText when unknown
CodeLanguages.Register("sql", new SqlLanguage()); // an app brings its own dialect
```

Ein Tokenisierer liest **eine Zeile** und gibt den Zustand zurück, in dem die nächste beginnt:

```csharp
int Tokenize(string line, int state, List<CodeToken> into);
```

Diese Gestalt ist es, die das Neufärben eines Tastendrucks billig macht, und sie ist der einzige Weg,
auf dem ein Konstrukt, das über Zeilen reicht, überhaupt funktionieren kann: ein Blockkommentar, eine
wörtliche oder rohe C#-Zeichenkette (`@"…"`, `"""…"""`, interpoliert oder nicht), ein
JS-Template-Literal, ein Python-Docstring. Die Tokenarten sind eine kleine geschlossene Menge
(`Keyword`, `Type`, `String`, `Number`, `Comment`, `Operator`, `Punctuation`, `Function`,
`Attribute`, `Property`, `Constant`, `Plain`), denn ein Designsystem hat eine Palette für Code.

Jede Sprache deklariert außerdem ihre **Regeln**, und jedes Verhalten wird aus ihnen gebaut:

```csharp
public CodeLanguageRules Rules { get; } = new()
{
    LineComment = "#",                       // ⌘/ ; null = der Befehl tut nichts (JSON)
    IndentAfter = [':', '(', '[', '{'],      // was eine Ebene öffnet (Python rückt nach einem Doppelpunkt ein)
    OutdentOn  = [')', ']', '}'],
    IndentWidth = 4,
    InsertSpaces = true,
};
```

Und ihre **Wörter**, `IReadOnlyList<string> Keywords`: die reservierten Wörter, die eingebauten Typen
und die Konstanten, die eine Vervollständigung überall anbietet, wo ein Wort beginnt. Eine von
`CurlyBraceLanguage` abgeleitete Sprache bekommt sie aus den Tabellen, mit denen sie färbt
(`ReservedWords`, `TypeWords`, `ConstantWords`), also lesen die Farben und die Vervollständigung eine
Liste. *Seit 0.2.0-preview.61*.

## Inkrementelles Hervorheben

```csharp
var highlighter = new CodeHighlighter(CodeLanguages.CSharp);
var tokens = highlighter.TokensFor(document, line);

// nach einer Bearbeitung
int repaintThrough = highlighter.LineChanged(document, line);
```

`LineChanged` tokenisiert diese Zeile neu und macht **nur weiter, solange der Endzustand weiterhin
anders herauskommt**, was geschieht, wenn ein Blockkommentar oder eine mehrzeilige Zeichenkette
öffnet oder schließt, und in keinem anderen Fall. Es gibt zurück, wie weit die Farben sich bewegt
haben, also kann ein Aufrufer nur das neu malen.

## Der Controller

`CodeEditorController` ist das Verhalten des Editors. Eine IDE treibt ihn aus ihrer eigenen
Tastenkarte, ihrem eigenen Menü oder ihrem eigenen Sprachserver; die Komponente ist nur das, was ihn
zeichnet.

```csharp
var editor = new CodeEditorController(text, CodeLanguages.CSharp);

editor.Type('(');                 // schließt sich selbst, das Caret landet darin
editor.InsertNewLine();           // erbt die Einrückung, öffnet einen Block, setzt die schließende Klammer ab
editor.Indent();                  // Caret → nächster Tabstopp; Auswahl → jede Zeile
editor.ToggleLineComment();       // ⌘/ fügt hinzu, oder entfernt, wenn alle Zeilen es schon sind
editor.JoinLines();               // ⌃J: die nächste Zeile kommt dazu, ohne ihre Einrückung
editor.MoveLines(CodeDirection.Backward);
editor.AddCursor(CodeDirection.Forward);  // ⌥⌘↓: ein Caret unter jedem Caret
editor.AddNextOccurrence();       // ⌘D: das Wort, dann sein nächstes Vorkommen
editor.InsertSnippet(CodeSnippet.Parse("Log($1);$0"));  // Tab geht seine Tabstopps durch
editor.Move(CodeMotion.Line, CodeDirection.Forward, extend: true);
editor.Undo();  editor.Redo();
editor.MatchingBracket(editor.Caret);
editor.Apply(range, "renamed");   // ein Refactor: macht sich rückgängig wie alles Getippte
```

### Die Verhalten, die du umsonst bekommst

- **Paare**: eine öffnende Klammer schließt sich selbst; die schließende Hälfte über den automatisch
  eingefügten Zwilling zu tippen überschreitet ihn, statt ihn zu verdoppeln; die öffnende Hälfte zu
  löschen nimmt die schließende mit; ein Apostroph in einem Wort bleibt ein Apostroph (`don't`).
- **Einrückung**: eine neue Zeile erbt die aktuelle Einrückung und gewinnt nach `{` eine Ebene; Enter
  zwischen `{}` öffnet den Block und setzt die schließende auf eine eigene Zeile; eine schließende
  Klammer, die dort getippt wird, wo nur Einrückung vor ihr steht, tritt eine Ebene zurück, zu dem
  Block, den sie schließt; Backspace im führenden Weißraum entfernt einen ganzen Schritt; Tab geht zum
  **nächsten Stopp**, nicht zu einer festen Zahl von Leerzeichen.
- **Eine Auswahl überlebt ihre Bearbeitung**: Tab, `⇧`Tab und `⌘/` lassen die Zeilen, die sie
  eingerückt oder kommentiert haben, ausgewählt, also tut ein weiteres Drücken dasselbe noch einmal.
- **Zeilen** (*Seit 0.2.0-preview.66*): ⌥↑ und ⌥↓ verschieben die Zeilen, die die Auswahl nimmt, an
  der Zeile daneben vorbei, die Auswahl mit ihnen und auch ein Problem darauf, da die Zeile, an der sie
  vorbeigehen, die neu geschriebene ist; ⇧⌥↑ und ⇧⌥↓ kopieren sie über oder unter sich
  selbst; ⇧⌘K löscht sie; ⌘↩ und ⇧⌘↩ öffnen eine Zeile unter oder über der des Carets, von überall
  auf ihr, eingerückt, wie Enter einrückt. ⌃J verbindet sie, oder die Zeile des Carets mit der
  nächsten, wie VS Code verbindet: die Leerzeichen und Tabs am Anfang der nächsten Zeile fallen weg,
  und ein Leerzeichen verbindet die beiden, außer die erste ist leer oder endet schon auf einem
  Leerzeichen oder Tab, die zu diesem einen Leerzeichen zusammenfallen (ein geschütztes Leerzeichen ist
  Text). Die Sortierungen, `CodeCommand.SortLinesAscending` und
  `SortLinesDescending`, haben keine Taste, wie in VS Code, und laufen aus einem Menü oder einer
  Palette über `Execute`: sie ordnen ohne Rücksicht auf Groß- und Kleinschreibung, dann nach
  Codeeinheit, auf beiden Zielen gleich, was die Sortierfolge einer Kultur nicht wäre. Jede Operation
  ist ein Rückgängig-Schritt, und Rückgängig und Wiederholen bringen die Auswahl mit den Zeilen
  zurück. Eine Auswahl, die in Spalte 0 endet, nimmt diese Zeile nicht, die Regel, der Tab und ⌘/
  folgen, und ein Verbinden nimmt sie, wie das von VS Code.
- **Mehrere Carets** (*Seit 0.2.0-preview.66*): ⌥⌘↑ und ⌥⌘↓ fügen über oder unter jedem Caret ein Caret
  hinzu, ⌘D wählt das Wort am Caret und fügt dann sein nächstes ganzes Vorkommen hinzu, ⇧⌘L wählt jedes
  Vorkommen, ⌥ und ein Druck fügt ein Caret hinzu oder nimmt eines weg, und ⇧⌥ und ein Ziehen wählen eine
  Spalte. Jeder Befehl wirkt dann an jedem Caret als ein Rückgängig-Schritt: Tippen, Löschen, Enter, Tab
  und ⌘/, die Zeilenoperationen (die Carets auf Zeilen, die sich berühren, bewegen sich als ein Block), ein
  Einfügen (eine Zeile für jedes Caret geht zeilenweise an jedes, jeder andere Text ganz an alle) und eine
  angenommene Vervollständigung. Carets, die sich treffen, werden eins, wie VS Code seine Cursor vereint,
  und das primäre ist das zuletzt gesetzte, wie das von Rider: das, das in den Blick geholt wird, und das,
  das Escape behält. `Selections` liest und setzt sie alle, das primäre zuerst. Eine Eingabemethode setzt
  am primären zusammen, und was sie bestätigt, wird an jedem Caret getippt.
- **Bewegung**: eine Folge von ↓ durch ungleiche Zeilen erinnert sich an die Spalte, von der sie
  ausging; Wortschritte halten dort, wo ein Leser halten würde; ein schlichtes → fällt eine Auswahl
  auf ihren Rand zusammen.
- **Rückgängig**: eine Folge von Tastendrücken ist **ein** Schritt; das Caret zu bewegen beendet die
  Folge; über eine Auswahl zu tippen ist ein Schritt mit dem, was sie ersetzte, und ein Einfügen ist
  ein eigener Schritt; eine neue Bearbeitung tötet den Wiederherstellungszweig.

### Ereignisse

```csharp
editor.Changed += change => { /* dirty flag, language server, diff */ };
editor.SelectionChanged += range => { /* status bar: Ln 12, Col 4 */ };
```

`Changed` trägt die `CodeChange`: die Bearbeitungen, die eine Änderung gemacht hat, in der
Reihenfolge, in der sie sie gemacht hat, jede ein `CodeEdit` mit Bereich, entferntem Text, eingefügtem
Text und der Auswahl auf jeder Seite (*Seit 0.2.0-preview.66*). Eine IDE
abonniert **Bearbeitungen, nicht Tastendrücke**, denn ein Einfügen und ein Refactor sind Bearbeitungen,
die niemand getippt hat. Rückgängig und Wiederholen lösen ebenfalls die Bearbeitungen aus, die sie
gemacht haben (*Seit 0.2.0-preview.65*), und eine Änderung ohne Bearbeitungen, `Replaced`, bedeutet nur
ein ganz ersetztes Dokument; `edit.Carry(range)` sagt, wo ein Bereich nach einer Bearbeitung steht, die
Regel, nach der die eigenen Probleme des Editors reisen. Ein Befehl, der an mehr als einer Stelle
bearbeitet, eine verschobene Zeile, ist ein Rückgängig-Schritt aus mehreren Ersetzungen, gehört als eine
Änderung, sobald alle gemacht sind, jeder Bereich dort, wo die vorigen den Text gelassen haben, wie die
Inhaltsänderungen eines Sprachservers, und Rückgängig und Wiederholen werden ebenso gehört. Das Dokument
ist schon das Ergebnis der Änderung, wenn sie gehört wird, also trägt ein Zuhörer seine Bereiche durch
jede Bearbeitung, bevor er den Text liest, und ein Bereich, den er meldet, während er die Änderung hört,
steht dort, wo er ihn gemeldet hat. Eine Änderung, die ein Zuhörer macht, während er eine andere hört,
wird auf dem Text gemacht, den jene hinterlassen hat, und jeder Zuhörer hört sie nach ihr.
`CodeHistory.Record` nimmt einen `CodeStep`, die Bearbeitungen eines Schritts und jede Auswahl auf jeder Seite davon, und `Undo` und `Redo` geben die Ersetzungen zurück, die sie gemacht haben, und die Auswahlen, die sie zurücksetzen (*Seit 0.2.0-preview.66*). Der eingefügte Text ist der Text, den das Dokument hält, seine
Zeilen dort gebrochen, wo das Dokument sie bricht: ein Einfügen, das CR oder CRLF trug, kommt mit LF
an, und das Rückgängig danach stellt das Dokument genau wieder her.

## Erweiterungspunkte für eine IDE

Das sind Verträge, die die **App** umsetzt; die Aufgabe des Editors ist, das zu platzieren, was sie
zurückgeben.

```csharp
public interface ICodeCompletionProvider
{
    IReadOnlyList<char> TriggerCharacters => [];
    Task<CodeCompletionList> CompleteAsync(CodeDocument document, CodePosition position,
        CodeCompletionContext context, CancellationToken cancellation);
    Task<CodeCompletionItem> ResolveAsync(CodeCompletionItem item, CancellationToken cancellation) =>
        Task.FromResult(item);
}

public interface ICodeDiagnosticProvider { Task<IReadOnlyList<CodeDiagnostic>> DiagnoseAsync(…); }
public interface ICodeHoverProvider   { Task<CodeHover?> HoverAsync(…); }
public interface ICodeSignatureProvider { Task<CodeSignatureHelp?> SignatureHelpAsync(…); }
public interface ICodeFoldProvider    { Task<IReadOnlyList<CodeFold>> FoldsAsync(…); }
```

Asynchron, weil die Antwort gewöhnlich eine Prozessgrenze überquert, und ein Editor, der darauf
blockiert, ist ein Editor, der stottert. `IndentationFoldProvider` ist der Standard-Faltanbieter: er
funktioniert für jede Sprache, auch für die, für die niemand einen Parser geschrieben hat.

Daten, die eine App je Bild übergibt:

| Typ | Für |
|---|---|
| `CodeDiagnostic` | Die Welle unter dem Code, die Marke in der Randspalte, die Meldung der Karte **und** die Zeile in der Problemliste. Ein Record, `Range` + `Severity` + `Message` (+ `Code`, `Source`). Siehe [Die Probleme und die Karte](#die-probleme-und-die-karte). |
| `CodeDecoration` | Jede zusätzliche Marke über einem Bereich: Suchtreffer, das Symbol unter dem Caret, eine passende Klammer, ein Diff-Stück. `Highlight`/`Squiggle`/`Outline`/`Strike`. |
| `CodeGutterMarker` | Haltepunkte, der Git-Zustand, die Anweisung, an der ein Debugger stehen geblieben ist. |

## Vervollständigung

*Seit **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="sealed class CodeCompletion" src="src/eQuantic.UI.Code" -->

`CodeEditorController.Completion` ist die Vervollständigung des Editors: die Anbieter, die er fragt,
und die Liste, während eine offen ist, als Modell, das ein Test mit Tastendrücken treibt und das jeder
Host zeichnet. `CodeEditor` zeichnet die Liste ([unten](#die-liste-die-codeeditor-zeichnet)); eine
IDE, die ihre eigene zeichnet, liest `IsOpen`, `IsLoading`, `Items`, `Selected` und `Start` und hört
auf `Changed`.

```csharp
var editor = new CodeEditorController(source, CodeLanguages.CSharp);
editor.Completion.Providers.Add(languageService);                   // was eine IDE weiß
editor.Completion.Providers.Add(new CodeKeywordCompletionProvider()); // die Wörter der Sprache
editor.Completion.Providers.Add(new CodeWordCompletionProvider());    // die Wörter, die schon in der Datei stehen
```

Ein Controller beginnt **ohne** Anbieter, und ohne einen öffnet sich keine Liste und keine Taste geht
an eine: eine Liste, die nichts zeichnet, darf nie Enter nehmen. `CodeEditor` übergibt seinem
Controller die Wörter der Sprache und die des Dokuments, sofern ihm nichts anderes gesagt wird
(`Completions`).

`CodeWordCompletionProvider` antwortet, bevor der Tastendruck zurückkehrt, also liest er zuerst die
Zeilen, die dem Caret am nächsten sind, und nicht mehr als 50.000 Zeichen davon, die eigene Zeile des
Carets um das Caret herum: ein begonnenes Wort kostet in einer Datei jeder Länge dasselbe, und was
eine lange Datei (oder eine minifizierte Zeile) auslässt, ist das, was am weitesten vom getippten
Wort entfernt liegt.

### Wann sie fragt

Eine Liste fragt ihre Anbieter **einmal**, wenn ein Wort beginnt, und filtert, was sie geantwortet
haben, bei jedem Tastendruck danach, hier und sofort: ein Sprachdienst wird je Wort gefragt, nie je
Taste.

| Was | Fragt | Für das Wort, das beginnt |
|---|---|---|
| Eines der `TriggerCharacters` eines Anbieters (der `.` nach einem Namen) | nur diesen Anbieter | nach dem Zeichen |
| Ein durch Tippen begonnenes Wort, außerhalb eines Kommentars oder einer Zeichenkette, und keine Zahl | jeden Anbieter | am Anfang des Wortes |
| ⌃Leertaste (Strg+Leertaste unter Windows und Linux) | jeden Anbieter | am Wort vor dem Caret, oder am Caret |

Ein Anbieter, der `IsIncomplete` antwortet, wird erneut gefragt, sobald das Wort sich ändert, mit dem
Auslöser `Incomplete`; die anderen behalten ihre Antworten, solange das Wort wächst. Eine vollständige Antwort gilt für
die Wörter, die das erfragte Wort verlängern, und nur für sie: Geht der Cursor vor dieses Wort zurück, wird der
Anbieter erneut nach dem Wort gefragt, wie es jetzt steht, mit dem Auslöser, mit dem die Liste geöffnet wurde. Eine Antwort, die ankommt, nachdem ihr
Wort verlassen wurde, oder nach einer neueren Anfrage, wird verworfen, und das Token ihrer Anfrage
wird abgebrochen. Eine Antwort, die auf einem anderen Thread fertig wird, wird auf dem UI-Thread
angewandt, wie `SetState` es ist.

Jeder Anbieter antwortet für sich (*Seit 0.2.0-preview.66*). Jede Antwort zeigt sich, sobald sie
ankommt, gelistet in der Reihenfolge von `Providers`, in welcher Reihenfolge die Antworten auch
ankommen, und der ausgewählte Eintrag bleibt ausgewählt. Die Liste schließt sich mangels Einträgen
erst, wenn jeder gefragte Anbieter geantwortet hat, und `IsLoading` ist wahr, solange einer noch
unterwegs ist. Einen Anbieter nach einer `IsIncomplete`-Antwort erneut zu fragen, bricht seine eigene
Anfrage ab und keine andere, sodass die Antwort eines langsamen Anbieters trotzdem ankommt. Eine unvollständige
Antwort wird erneut erfragt, sobald das Wort nicht mehr das ist, für das ihr Anbieter zuletzt gefragt
wurde, also wird auch eine Anfrage ersetzt, die noch für einen inzwischen gelöschten Buchstaben
unterwegs ist, und eine Antwort, die jeden Eintrag zurückzieht, den ihr Anbieter angeboten hat, nimmt
sie beim Eintreffen weg, auch wenn ein anderer Anbieter noch unterwegs ist. `Changed` meldet eine
Liste, die sich öffnet, sobald ihre Anfragen unterwegs sind, also sagt `IsLoading` es schon.

### Die Tasten, während eine Liste sich zeigt

| Taste | Tut |
|---|---|
| ↓ ↑ | Gehen die Liste ab, im Kreis vom letzten Eintrag zum ersten. Bei nur einem gezeigten Eintrag bewegen sie das Caret. |
| PageDown PageUp | Eine Seite (`PageSize`), an beiden Enden haltend. |
| Tab | Nimmt den ausgewählten Eintrag an. |
| Enter | Nimmt ihn an, wenn das den Text ändert; ein ganz ausgetipptes Wort beendet stattdessen seine Zeile. |
| Escape | Schließt die Liste, und nur die Liste: die Falle auf Tab bleibt gespannt und ein Dialog um den Editor bleibt offen. |
| Ein Bestätigungszeichen (`CommitCharacters`) | Nimmt an und tippt dann das Zeichen: `Console.` nimmt `Console` und geht weiter zu seinen Mitgliedern. |

Jede andere Taste, ⌃Leertaste und die der Liste selbst darunter, spannt die Falle auf Tab wieder:
nach Escape, ⌃Leertaste und Escape rückt Tab weiterhin ein.

Annehmen schreibt über das getippte Wort, oder über den eigenen Bereich des Anbieters (`Replacing`),
dessen Ende seinen Abstand zum Zeilenende behält: was am Caret getippt oder gelöscht wird, verschiebt
es, und eine Bewegung des Carets nicht. Es lässt das Caret hinter dem Text und ist ein
Rückgängig-Schritt. Die Liste schließt, wenn das Caret das Wort verlässt (eine andere Zeile, vor
seinem Anfang, eine Auswahl, ein Zeichen, das ein Wort beendet), wenn der Editor die Tastatur verliert
und wenn sein Dokument ersetzt wird.

### Die Rangfolge

`CodeFuzzyMatch` ist der Filter, und er ist öffentlich für alles andere, das einengt, während eine
Person tippt: die Zeichen des Musters in Reihenfolge, Groß- und Kleinschreibung beiseite, das erste
dort, wo ein Teil des Wortes beginnt (`bc` findet `BarChart`, `col` findet `Column`, `lum` findet
nichts), und die beste Art, eines über das andere zu legen, eine Folge über denselben Zeichen mit
Abstand. Gleiche Treffer gehen nach dem `SortText` des Anbieters, dann nach der Beschriftung. Unter
den besten Treffern wird ein Eintrag ausgewählt, den ein Anbieter mit `Preselect` markiert. Zwei
Anbieter, die einen Eintrag anbieten (eine Beschriftung, ein eingefügter Text), listen ihn einmal, als
die Kopie des ersten Anbieters, die zum Wort passt. Ein Eintrag, der ein Snippet einfügt, ist ein anderer
als einer, der Text einfügt: das `for` der Sprache und ein Snippet namens `for` erscheinen beide.

### Einen Anbieter schreiben

```csharp
public sealed class ColumnNames(IReadOnlyList<string> columns) : ICodeCompletionProvider
{
    public Task<CodeCompletionList> CompleteAsync(CodeDocument document, CodePosition position,
        CodeCompletionContext context, CancellationToken cancellation) =>
        Task.FromResult(new CodeCompletionList(
            columns.Select(name => new CodeCompletionItem(name, CodeCompletionKind.Field)).ToList()));
}
```

Die Verträge sind die des Language Server Protocol, typisiert, also ist ein LSP-Client ein Adapter:
der `Typing`-Auslöser des Kontexts ist LSPs `Invoked`, `IsIncomplete` sein `isIncomplete`,
`Replacing` sein Bearbeitungsbereich, `ResolveAsync` sein `completionItem/resolve`, und das Token sein
`$/cancelRequest`. `CodeCompletionKind` hat jede Art, die LSP hat.

Der Fehlschlag eines Anbieters ist sein eigener: einer, der wirft, dessen Antwort scheitert, oder
dessen Callback am Token wirft, wenn die Liste ihn abbricht (eine Verbindung, die abriss), wird über
`Failed` gemeldet, und die Liste macht mit dem weiter, was die anderen angeboten haben. Kein
Tastendruck scheitert dafür. Eine `OperationCanceledException` ist der eigene Abbruch der Anfrage nur
dann, wenn die Liste sie abgebrochen hat, und sonst der Fehlschlag des Anbieters.

### Snippets

*Seit **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="class CodeSnippet" src="src/eQuantic.UI.Code" -->

Ein Eintrag kann ein Snippet einfügen: Text mit Tabstopps, in der Snippet-Syntax des Language Server Protocol
geschrieben, in der die Snippets von VS Code und die Einträge jedes Language Servers geschrieben sind.
`CodeSnippet.Parse` liest sie und schlägt nie fehl: was keine Syntax ist, ist Text, wie VS Code sie liest.

| Syntax | Was es ist |
|---|---|
| `$1`, `${1}` | ein Tabstopp |
| `${1:name}` | ein Platzhalter, ausgewählt, wenn sein Tabstopp erreicht wird; Platzhalter lassen sich verschachteln |
| `${1\|eins,zwei\|}` | eine Auswahl: ihre Optionen erscheinen als Liste am Tabstopp |
| `$0` | der letzte Tabstopp; ohne ihn das Ende des Snippets |
| ein zweimal geschriebener Tabstopp | ein Spiegel, der mit seinem Tabstopp getippt wird |
| `$TM_SELECTED_TEXT`, `$TM_CURRENT_LINE`, `$TM_CURRENT_WORD`, `$TM_LINE_INDEX`, `$TM_LINE_NUMBER` | die Variablen; `${NAME:standard}` gibt einer einen Standardwert, und eine unbekannte ist ein Platzhalter mit ihrem Namen |

```csharp
// Ein Eintrag, der eines einfügt, aus dem eigenen Anbieter der App oder dem Adapter eines Language Servers:
new CodeCompletionItem("for", CodeCompletionKind.Snippet)
{
    Snippet = CodeSnippet.Parse("for (var ${1:i} = 0; $1 < ${2:count}; $1++)\n{\n\t$0\n}"),
};

// Benannte Snippets, wie eine Snippet-Datei von VS Code sie auflistet:
editor.Completion.Providers.Add(new CodeSnippetCompletionProvider(
[
    new CodeSnippetDefinition("for", "for (var ${1:i} = 0; $1 < ${2:count}; $1++)\n{\n\t$0\n}", "A loop"),
]));

// Ein eigener Befehl der App, der Knopf einer Werkzeugleiste:
editor.InsertSnippet(CodeSnippet.Parse("Console.WriteLine($1);$0"));
```

Einmal eingefügt, ist ein Snippet eine Sitzung, `editor.Snippet`, wie die von VS Code:

- Tab geht zum nächsten Tabstopp und ⇧Tab zum vorigen, jede Stelle, an der der Tabstopp steht, mit ihm
  ausgewählt: ein Spiegel ist ein Caret, also wird, was am Tabstopp getippt wird, an jedem getippt. Den
  letzten Tabstopp zu erreichen beendet die Sitzung, ebenso Escape, ein Rückgängig und ein Caret, das das Snippet verlässt.
  ⇧Tab am ersten Tabstopp rückt aus.
- Der Tabstopp, an dem die Carets stehen, nimmt auf, was an seinen Rändern getippt wird, die anderen nicht:
  am Ende von `${1:a}` neben `$2` zu tippen verlängert den ersten und lässt den zweiten hinter dem Getippten.
- Ein Tabstopp in einem überschriebenen Platzhalter verschwindet.
- Eine Auswahl zeigt ihre Optionen als Liste am Tabstopp, alle, solange der Platzhalter ausgewählt ist, und
  die gewählte wird an jeder Stelle geschrieben, an der der Tabstopp steht.
- Mit mehreren Carets kommt an jedes eine Kopie, und ein Tabstopp wird in allen Kopien zugleich getippt.
- Jede Zeile nach der ersten übernimmt die Einrückung der Zeile, in die das Snippet eingefügt wird, und ein
  Tab am Zeilenanfang ist der Einrückschritt der Sprache.
- Die Platzhalter werden im informativen Ton des Themes hinterlegt, im Web und auf Photon.

Ein LSP-Adapter bildet einen Eintrag, dessen `insertTextFormat` `Snippet` ist, auf `Snippet = CodeSnippet.Parse(insertText)` ab.
Eine Transformation (`${1/(.*)/${1:/upcase}/}`) wird gelesen und verworfen: ihr Tabstopp kommt hinein, wie er
es ohne sie täte.

### Die Liste, die `CodeEditor` zeichnet

*Seit **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="ICodeCompletionProvider>? Completions" src="src/eQuantic.UI.Components" -->

Während seine Vervollständigung eine Liste zeigt, zeichnet `CodeEditor` sie am Wort, das sie
vervollständigt, durch die Code-Oberfläche und in den eigenen Koordinaten des Codes, also bewegt sich
die Liste mit dem Code, während der Code scrollt.

```csharp
new CodeEditor(source, "csharp")
{
    Height = SizeValue.Fill,
    // Woraus sie vervollständigt, in dieser Reihenfolge. Null, die Vorgabe, sind die Wörter der
    // Sprache und die des Dokuments; eine leere Liste ist überhaupt keine Vervollständigung.
    Completions = [languageService, new CodeKeywordCompletionProvider(), new CodeWordCompletionProvider()],
}
```

Ein schreibgeschützter Editor vervollständigt nichts, was man ihm auch gibt, und einen Editor
schreibgeschützt zu machen schließt die Liste, die er zeigt, und verwirft eine Antwort, die noch
unterwegs ist. Der Editor übergibt die Anbieter seinem Controller einmal, und erneut nur dann, wenn
die Liste andere Anbieter enthält (eine Liste, die der Elternteil an Ort und Stelle geändert hat,
eingeschlossen), also ändert ein Elternteil, der mit denselben neu baut, nichts, und eine schon
gezeigte Liste macht mit den Anbietern weiter, mit denen sie gefragt wurde. Er nimmt nur heraus, was
er hineingelegt hat: ein Anbieter, den eine App selbst zu `Editor.Completion.Providers` hinzugefügt
hat, bleibt neben ihnen.

- **Wo sie steht.** Eine Zeile unter dem Wort, mit ihren Beschriftungen an dem ausgerichtet, was
  getippt wurde. Wenn eine Seite von Zeilen darunter innerhalb des Viewports des Editors nicht passt
  und darüber passt, steht sie über der Zeile; wenn keine Seite eine Seite hält, nimmt sie die
  geräumigere und zeigt so viele Zeilen, wie passen, nie weniger als eine. Ihr rechter Rand bleibt im
  Viewport. Ein Editor, der sich an seinen Code schmiegt, hat die Höhe des Codes als Viewport, also
  zeigt ein zweizeiliger Editor eine kurze Liste; der Code eines begrenzten Editors füllt seinen
  Viewport, also hat eine kurze Datei in einem hohen Bereich den Platz des Bereichs.
- **Was eine Zeile sagt.** Die Zeilen sind die eigenen Zeilen des Codes, die Zeilenhöhe des Editors in
  seiner Code-Schrift: die Art des Eintrags als Buchstabe, in der Farbe, die der Code dem gibt, was er
  benennt, seine Beschriftung mit dem, was das Wort getroffen hat, in der Akzentfarbe, und sein
  Detail, gedämpft. Der ausgewählte Eintrag ist gewaschen, und seine Dokumentation zeigt sich unter
  der Liste (über ihr, wenn die Liste über der Zeile steht), sobald sein Anbieter sie aufgelöst hat,
  als bis zu vier Zeilen einfachen Textes. Sie nimmt den Platz, den die Zeilen auf dieser Seite
  lassen, und nicht mehr, so viele ihrer Zeilen, wie passen, oder keine: die Zeilen weichen ihr nie,
  also springt die Liste nicht, während die Auswahl zwischen Einträgen mit und ohne Dokumentation
  wandert. Eine Zeile, die länger als die Liste ist, kürzt zuerst ihr Detail und danach ihre
  Beschriftung, jedes mit Auslassungspunkten endend, wobei die Zellen gezählt werden, die das Gitter
  des Codes jedem Zeichen gibt (ein breites Zeichen oder ein Emoji nimmt zwei) und nie in einem
  geschnitten wird, und ihr Name für unterstützende Technik behält beide ganz.
- **Eine Seite.** Die Liste zeigt bis zu zwölf Zeilen und baut nur diese, die erste folgt der Auswahl
  über jedes Ende hinaus. PageUp und PageDown schreiten um die gezeigten Zeilen, und eine Marke rechts
  sagt, wo die Seite im Ganzen liegt.
- **Ein Druck** auf eine Zeile nimmt sie an, und die Tastatur bleibt im Code
  (`Pressable.CanRequestFocus`). Ein Druck auf die Liste, den keine Zeile nimmt, bewegt kein Caret.
- **Unterstützende Technik.** Im Web ist die Liste die Listbox des Code-Inputs: während sie sich
  zeigt, sagt der Input `aria-autocomplete="list"`, benennt die Liste in `aria-controls` und die
  ausgewählte Option in `aria-activedescendant`. Auf Photon melden sich die Zeilen als Optionen nach
  dem Code-Feld, die ausgewählte ausgewählt.

| Buchstabe | Arten |
|---|---|
| `m` | Methode, Funktion, Konstruktor |
| `v` | Feld, Variable |
| `p` | Eigenschaft |
| `e` | Ereignis |
| `C` `S` `I` `E` `T` `N` | Klasse, Struct, Schnittstelle, Enum, Typparameter, Modul |
| `c` | Konstante, Enum-Mitglied |
| `#` | Wert, Einheit, Farbe |
| `k` | Schlüsselwort |
| `s` | Schnipsel |
| `o` | Operator |
| `r` `f` `d` | Referenz, Datei, Ordner |
| `a` | Text (ein Wort des Dokuments) |

Eingezäunt, mit Absicht: ein Rad über der Liste scrollt den Code und nicht die Liste, die die Pfeile
und die Seitentasten abgehen; und die Dokumentation ist einfacher Text, bis die Hover-Karte
Markdown rendert.

## Die Probleme und die Karte

*Seit **0.2.0-preview.65***  <!-- eq:since 0.2.0-preview.65 symbol="class CodeDiagnostics" src="src/eQuantic.UI.Code" -->

Ein Editor zeigt die Probleme seines Codes und erklärt, worauf der Zeiger ruht. Zwei Sitzungen am
Controller halten sie, so wie die Vervollständigung eine ist: `CodeEditorController.Diagnostics`
(`CodeDiagnostics`) und `CodeEditorController.Hover` (`CodeHoverSession`), gesteuert von Tasten, Text
und Zeigern in einem Test ohne Bildschirm. `CodeEditor` zeichnet beide.

```csharp
new CodeEditor(source, "csharp")
{
    Height = SizeValue.Fill,
    Diagnostics = lastBuild.Problems,      // was die App weiß: die Ausgabe eines Builds, eine Analyse
    DiagnosticProviders = [_analyzer],     // gefragt, während sich der Text ändert
    HoverProviders = [_languageService],   // was den Code erklärt
}
```

### Die Probleme

- **Zwei Quellen, eine Liste.** Die Probleme, die die App meldet (`Diagnostics`, oder `Report` an der
  Sitzung), und die letzte Antwort jedes Anbieters erscheinen zusammen, in der Reihenfolge des
  Dokuments, das schlimmste zuerst unter denen, die zusammen beginnen. Eine Meldung ersetzt nur, was
  die App vorher gemeldet hat, und eine Antwort nur, was dieser Anbieter vorher geantwortet hat. Ein
  Elternteil, das mit anderen Problemen neu baut, reicht sie dem Editor, den seine Position behält;
  dieselben Probleme noch einmal ändern nichts.
- **Gefragt, wenn das Tippen pausiert.** Eine Bearbeitung startet eine Wartezeit von `Delay` (500 ms)
  neu; wenn sie endet, wird jeder Anbieter nach dem Dokument gefragt, wie es dasteht. Es ist jeweils
  eine Anfrage unterwegs: die nächste Bearbeitung bricht ihr Token ab, und eine Antwort, die nach einer
  neueren Bearbeitung eintrifft, wird verworfen, ob ihr Anbieter das Token beachtet hat oder nicht.
  `Check()` fragt sofort, was der Editor tut, wenn ihm seine Anbieter gereicht werden. Ein Anbieter,
  der eine Ausnahme wirft, löst `Failed` aus, und die Probleme der anderen erscheinen weiter.
- **Ein Problem reist mit dem Text, um den es geht.** Jede Bearbeitung trägt jedes Problem durch sich hindurch, in dem Moment, in dem das Dokument sie aufnimmt, Rückgängig und Wiederholen eingeschlossen, bis der, der es gemeldet hat, erneut meldet:
  Text, der davor getippt wird, verschiebt es, Text, der direkt davor oder direkt dahinter getippt
  wird, gehört nicht dazu, und eine Neufassung seines Textes bleibt von ihm abgedeckt. Ein ganz ersetztes Dokument verwirft sie alle. Ein Problem, das zu irgendeinem Zeitpunkt gemeldet wird, beschreibt den Text, wie er dann steht, auch eines, das ein Zuhörer meldet, während er eine Änderung hört (*Seit 0.2.0-preview.66*). `CodeEdit.Carry(range)` ist dieselbe Regel, öffentlich, für
  alles andere, was eine IDE über dem Text hält.
- **In seiner Schwere gezeichnet.** Ein Fehler, eine Warnung und eine Information sind eine Welle unter
  ihrem Bereich, in der destruktiven, der Warn- und der Info-Farbe; ein Hinweis sind drei Punkte unter
  seinen ersten Zeichen, gedämpft (`CodeDecorationKind.Dots`). Ein Problem ohne Breite wird unter dem
  Zeichen gezeichnet, an dem es steht. Die Randspalte markiert jede Zeile mit einem Fehler oder einer
  Warnung, das schlimmste entscheidet, außer die eigene Markierung der App steht auf dieser Zeile.
- **F8 und Shift+F8** setzen das Caret an den Anfang des nächsten oder des vorigen Problems, an beiden
  Enden herum, und zeigen seine Karte. Sie gehören dem Editor nur, solange er ein Problem hält.
- **Nur eine Änderung wird gemeldet.** `Changed` wird ausgelöst, wenn sich die Probleme von den
  gehaltenen unterscheiden. Ein Anbieter wird an seiner Referenz erkannt, wie ein Controller, also
  halten Sie ihn in einem Feld: einer, der in `Build` entsteht, ist bei jedem Build ein neuer Anbieter
  und wird sofort wieder gefragt.

```csharp
public sealed class TodoFinder : ICodeDiagnosticProvider
{
    public Task<IReadOnlyList<CodeDiagnostic>> DiagnoseAsync(CodeDocument document,
        CancellationToken cancellation)
    {
        var found = new List<CodeDiagnostic>();
        for (var line = 0; line < document.LineCount; line++)
        {
            var at = document.Line(line).IndexOf("TODO", StringComparison.Ordinal);
            if (at < 0) continue;
            found.Add(new CodeDiagnostic(new CodeRange(new CodePosition(line, at), new CodePosition(line, at + 4)),
                "Something is left to do.", CodeDiagnosticSeverity.Information) { Source = "todo" });
        }
        return Task.FromResult<IReadOnlyList<CodeDiagnostic>>(found);
    }
}
```

### Die Karte

- **Ein ruhender Zeiger.** Ruht er für `Delay` (300 ms, VS Codes `editor.hover.delay`) über einem
  Zeichen, zeigt das die Karte des Wortes darunter, oder des Problems darunter außerhalb jedes Wortes.
  Ein Zeiger, der vorbeizieht, fragt nichts, und einer, der zieht, ebenso wenig. Hinter dem Ende einer
  Zeile, in der Randspalte und unter der letzten Zeile ist der Zeiger über keinem Zeichen, und eine
  Karte, die er gezeigt hat, schließt sich.
- **Was sie enthält.** Die Probleme, die dort gemeldet sind, wo sie verlangt wurde, das schlimmste
  zuerst, jedes mit der Marke seiner Schwere, seiner Meldung und, gedämpft, seiner Quelle und seiner
  Regel; dann, was die Anbieter geantwortet haben, eine Signatur in der Schrift des Codes und ihr Text,
  in der Reihenfolge von `Providers`. Sie erscheint, sobald es etwas zu zeigen gibt, und wächst, wenn
  spätere Antworten eintreffen; eine Antwort für ein Wort, das der Zeiger verlassen hat, wird
  verworfen. Die Probleme sind die, die jetzt dort sind: eines, das gemeldet wird, nachdem die Karte
  erschienen ist, kommt hinzu, eines, das wegfällt, verlässt sie, und die Karte schließt sich, wenn
  nichts übrig bleibt.
- **Wo sie steht.** Über der Zeile, die sie erklärt, ihr linker Rand am Wort, und unter der Zeile, wenn
  die Ansicht darüber keinen Platz hat; seitlich innerhalb der Ansicht, wie weit der Code auch gleitet.
  Sie ist so breit wie ihre längste Zeile, bis zu 80 Spalten und der Ansicht, und jeder Text bricht auf
  höchstens acht Zeilen um.
- **Wie sie sich schließt.** Sie bleibt, solange der Zeiger auf dem Wort oder auf der Karte selbst ist:
  ein Zeiger auf der Karte gehört der Karte, und ein Druck dort bewegt kein Caret. Sie schließt sich,
  wenn der Zeiger anderswo ruht oder den Editor verlässt, mit Escape (das die Karte vor allem um den
  Editor herum nimmt und eine erbetene, noch nicht gezeigte Liste mitnimmt), mit einem Druck in den Code und wenn die Vervollständigungsliste aufgeht: es
  steht immer nur eine Sache über dem Caret.
- **Die Tastatur.** ⌘K ⌘I (Ctrl+K Ctrl+I) zeigt sofort die Karte des Carets, und F8 die Karte des
  Problems, zu dem es gegangen ist. Eine Karte, die die Tastatur verlangt hat, bleibt, während der
  Zeiger vorbeizieht, schließt sich, wenn sich das Caret bewegt oder der Text ändert, und ist auf beiden
  Zielen eine höfliche Live-Region, sodass ein Bildschirmleser sagt, was die Taste gebracht hat; eine
  Karte, die der Zeiger verlangt hat, ist es nicht, denn ein ruhender Zeiger bittet niemanden zu
  sprechen.

```csharp
public sealed class Summaries(IReadOnlyDictionary<string, string> summaries) : ICodeHoverProvider
{
    public Task<CodeHover?> HoverAsync(CodeDocument document, CodePosition position,
        CancellationToken cancellation)
    {
        var word = document.WordAt(position);
        var name = document.TextIn(word);
        return Task.FromResult(summaries.TryGetValue(name, out var text)
            ? new CodeHover(word, text) { Signature = $"class {name}" }
            : null);
    }
}
```

Die Karte ist eine Notiz der Code-Oberfläche (`CodeSurface.Notes`), über den Code und das Caret in den
eigenen Koordinaten des Codes gezeichnet, so wie die Vervollständigungsliste ihre Optionen ist, und
bewegt sich daher mit dem Code. Der Bildschirm `/code` des Dashboard-Samples hat beides: ein falsch
geschriebenes Feld ist ein Fehler, und es zu korrigieren nimmt ihm seine Welle.

Eingezäunt, mit Absicht: die Karte nimmt keine Tastatur, also wird eine lange Antwort abgeschnitten
statt gescrollt; ihr Text ist einfach, bis sie Markdown rendert; und das Problemfenster einer IDE gehört
der App selbst, über `Diagnostics.Items` und `Diagnostics.Changed`.

## Signaturhilfe

*Seit **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="class CodeSignatureHelpSession" src="src/eQuantic.UI.Code" -->

Während ein Aufruf geschrieben wird, zeigt ein Feld über der Zeile des Carets die aufgerufene
Signatur und markiert das Argument, auf dem das Caret steht, wie die Parameterhinweise von VS Code. `CodeEditorController.SignatureHelp` (`CodeSignatureHelpSession`) hält es, gesteuert von
Tasten und Text in einem Test ohne Bildschirm, und `CodeEditor` zeichnet es.

```csharp
new CodeEditor(source, "csharp")
{
    Height = SizeValue.Fill,
    SignatureProviders = [_languageService],   // what explains the calls
}
```

- **Wann es aufgeht.** Ein getipptes Zeichen aus den `TriggerCharacters` eines Anbieters (`(`
  standardmäßig) fragt jeden Anbieter, wie VS Code es tut (das Zeichen sagt, wann gefragt wird, und
  jeder Anbieter liest den Aufruf selbst), und ⇧⌘Leertaste (Strg+Umschalt+Leertaste)
  fragt jeden Anbieter am Caret. Ein Editor ohne Anbieter nimmt keine der beiden Tasten und fragt
  nichts.
- **Solange es sich zeigt.** Jede Bearbeitung und jede Bewegung des Carets fragt nach `Delay` erneut
  (120 ms, wie VS Code), und ein Zeichen aus den `RetriggerCharacters` eines Anbieters (`,`
  standardmäßig) fragt sofort. Es ist immer nur eine Anfrage unterwegs, und eine Antwort, die nach
  einer neueren ankommt, wird verworfen. Alle Anbieter werden zugleich gefragt, und das Feld zeigt die
  erste Antwort in der Reihenfolge von `Providers`, die eine Signatur enthält, sodass ein langsamer
  Anbieter keinen anderen aufhält. Ein Anbieter, der eine Ausnahme wirft, löst `Failed` aus.
- **Der Anbieter entscheidet.** Seine Antwort (`CodeSignatureHelp`) sagt, welche Signatur gilt
  (`ActiveSignature`) und auf welchem Argument das Caret steht (`ActiveParameter`, oder das einer
  Signatur), ein benanntes Argument eingeschlossen; der Editor zählt keine Kommas. Eine Antwort ohne
  Signatur schließt das Feld, und so schließt es sich, wenn das Caret den Aufruf verlässt.
  `CodeSignatureContext` sagt, warum der Anbieter gefragt wurde (`Trigger`, `Character`), ob ein Feld
  sich zeigt (`IsRetrigger`) und was es zeigt (`Active`).
- **Die Tasten.** Bei mehr als einer Signatur gehen ↓ und ↑ sie durch, an den Enden ringsum, und ⌥↓
  und ⌥↑ (Alt+↓, Alt+↑) tun es neben einer Vervollständigungsliste, die die bloßen Pfeile behält, solange sie mehr als
  einen Eintrag listet, wie die von VS Code. Die
  Wahl hält, solange der Aufruf ebenso viele Signaturen hat. Bei einer Signatur, oder solange eine
  Karte das Feld verdeckt, bewegen die Pfeile das Caret und ⌥↑ und ⌥↓ die Zeilen
  (*Seit 0.2.0-preview.66*). Escape schließt das Feld, nach einer Liste und
  einer Karte, die es zuerst schließt, nimmt eine erbetene, noch nicht gezeigte Liste mit, und Tab rückt
  weiter ein. Die Tastatur, die geht, ein
  anderes Dokument und entfernte Anbieter schließen es ebenfalls.
- **Wo es steht.** Über der Zeile des Carets, sein linker Rand am Caret, und unter der Zeile, wenn die
  Ansicht darüber keinen Platz hat. Bei einer offenen Vervollständigungsliste nimmt es die andere Seite
  der Zeile, sodass sich beide zeigen, und wird nicht gezeichnet, wenn diese Seite keinen Platz hat.
  Eine Hover-Karte verdeckt es, ohne es zu schließen.
- **Was es zeigt.** Die Bezeichnung der Signatur in der Schrift des Codes, das Argument, auf dem das
  Caret steht, in der Akzentfarbe (die Bezeichnung jedes Parameters in der der Signatur gefunden, der
  Reihe nach und als ganzes Wort) und, bei Überladungen, welche von wie vielen sich zeigt (`2/3`);
  dann die Bezeichnung und die Dokumentation des Parameters; dann die Dokumentation der Signatur. Es
  ist auf beiden Zielen eine höfliche Live-Region.

```csharp
/// <summary>The calls to Add, in miniature: a real app hands its language service.</summary>
public sealed class AddCalls : ICodeSignatureProvider
{
    private static readonly CodeSignature Add = new("void Add(decimal amount, string note)")
    {
        Documentation = "Adds an amount to the total.",
        Parameters =
        [
            new CodeSignatureParameter("decimal amount") { Documentation = "More than zero." },
            new CodeSignatureParameter("string note"),
        ],
    };

    public Task<CodeSignatureHelp?> SignatureHelpAsync(CodeDocument document, CodePosition position,
        CodeSignatureContext context, CancellationToken cancellation)
    {
        var text = document.Line(position.Line);
        var before = text[..Math.Min(position.Column, text.Length)];
        var open = before.LastIndexOf("Add(", StringComparison.Ordinal);
        // Outside a call to Add, or past its closing parenthesis: no signature, and the panel closes.
        if (open < 0 || before.IndexOf(')', open) >= 0) return Task.FromResult<CodeSignatureHelp?>(null);
        var argument = before[open..].Count(c => c == ',');
        return Task.FromResult<CodeSignatureHelp?>(new CodeSignatureHelp([Add]) { ActiveParameter = argument });
    }
}
```

Das Feld ist eine Notiz der Code-Oberfläche, wie die Karte, also bewegt es sich mit dem Code. Der
Bildschirm `/code` des Dashboard-Samples erklärt die Aufrufe des Hauptbuchs (`LedgerSignatures`) und liest eine Zeichenkette, ein Zeichen oder
einen Kommentar an den C#-Tokens des SDK selbst (`CodeHighlighter.TokensFor`), wo ein Komma oder eine
Klammer nichts trennt: tippen Sie dort `Add(` oder `new Invoice(`.

Abgegrenzt, mit Absicht: die Dokumentation ist reiner Text, bis das Feld Markdown rendert; ein
Parameter ist seine Bezeichnung, gefunden in der der Signatur, wo LSP auch die Versätze der
Bezeichnung erlaubt, die ein Adapter in den Text umsetzt, den sie abdecken; und die Überladungen
werden mit den Tasten durchgegangen, ohne Pfeile im Feld, die man drücken könnte.

## Zu einer Zeile, zu einem Symbol, und zurück

*Seit **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="class CodeGoTo" src="src/eQuantic.UI.Code" -->

`⌃G` (Ctrl+G) und `⇧⌘O` (Ctrl+Shift+O) öffnen ein Feld über dem oberen Rand des Codes, wie der Quick Input
von VS Code über seinem Editor steht. `CodeEditorController.GoTo` (`CodeGoTo`) hält es, gesteuert durch Tasten
und Text in einem Test ohne Bildschirm, und sein Text behält die Präfixe von VS Code: `:` geht zu einer Zeile
und `@` zu einem Symbol, sodass das Löschen des einen und das Tippen des anderen vom einen zum anderen führt.

- **Eine Zeile** wird gelesen, wie VS Code sie liest: `40`, `40:5`, `40,5` oder `40#5`, eine negative Zahl
  zählt vom Ende, eine Zahl jenseits eines der Enden ist die nächste Zeile, und die Spalte ist eine sichtbare
  Spalte, in der ein Tab die Zellen bis zu seinem Stopp einnimmt.
- **Ein Symbol** ist, was die Symbolanbieter des Editors deklarieren, abgeflacht, wie die Outline von VS Code
  es abflacht, jedes mit dem Namen des Symbols, das es enthält. Was getippt wird, filtert sie: das erste Wort
  gegen den Namen und die anderen gegen den Container (`@add ledger`), geordnet nach demselben Vergleicher wie
  die Vervollständigung. Ohne Getipptes ist das Symbol ausgewählt, in dem das Caret steht, und ↑ ↓ und die
  Seitentasten gehen die Liste durch.
- **Der Code folgt dem Gelesenen**: Er wird auf die Zeile oder das Symbol zentriert, dessen Zeilen
  hinterlegt werden, und das Caret bleibt, wo es war. Enter geht dorthin und gibt dem Code die Tastatur
  zurück, und Escape gibt die Ansicht genau so zurück, wie sie stand. Ein Klick in den Code schließt das Feld,
  wo die Ansicht steht, und landet dort, wo man gezeigt hat, wie ein Klick in den Editor von VS Code seinen
  Quick Input verbirgt.

Die Symbole kommen von `ICodeSymbolProvider`, nach dem Vorbild von `textDocument/documentSymbol` aus LSP,
sodass ein Adapter `range`, `selectionRange`, `kind` und die Markierung als veraltet eins zu eins abbildet:

```csharp
public sealed class Outline : ICodeSymbolProvider
{
    public Task<IReadOnlyList<CodeSymbol>> SymbolsAsync(CodeDocument document, CancellationToken cancellation) =>
        Task.FromResult<IReadOnlyList<CodeSymbol>>(
        [
            new CodeSymbol("Ledger", CodeSymbolKind.Class, wholeClass, whereItsNameIs)
            {
                Children = [new CodeSymbol("Balance", CodeSymbolKind.Method, wholeMethod, whereItsNameIs)],
            },
        ]);
}

new CodeEditor(source, "csharp") { SymbolProviders = [_outline] };   // in einem Feld gehalten, wie jeder Anbieter
```

**Die Sprungliste.** Jede Bewegung des Carets hört `CodeEditorController.JumpList`, nach den Regeln des
Navigationsverlaufs von VS Code: eine Bewegung von zehn Zeilen oder mehr ist ein neuer Ort, eine nähere
ersetzt den Ort, den sie verlassen hat, und ein Sprung, eine Zeile oder ein Symbol, zu dem man ging, ist immer
ein eigener Ort. `⌃-` und `⌃⇧-` (Alt+← und Alt+→ unter Windows und Linux) gehen sie durch, ein Ort außerhalb
der Ansicht wird zentriert, und fünfzig Orte werden behalten. Die Orte werden durch jede Bearbeitung
mitgeführt, wie die von Rider, sodass eine darüber eingefügte Zeile den Rückweg nicht zu der Zeile schickt,
die dort stand.

**Eine Position zeigen.** `RevealInCenter(position)` und `RevealInCenterIfOutsideView(position)` bringen eine
Position in die Mitte der Ansicht, ohne das Caret zu bewegen, wie die gleichnamigen Methoden von Monaco. Der
Editor kennt die Ansicht, in der er gezeichnet wird (`View`), und bittet sie zu scrollen (`VerticalScroll`,
`HorizontalScroll`), und `CodeEditor` reicht die Bitten an seine Scrollansichten weiter, die dorthin gehen, wo
ein `ScrollView.Request` es verlangt, einmal pro Bitte: `ScrollController.jumpTo` aus Flutter, als Daten.

Ausgeklammert, mit Absicht: die Versätze `::` und die Gruppierung nach Art `@:`, spätere Ergänzungen von VS
Code; ein Verlauf über Dokumente hinweg, der zu einer IDE gehört, die mehrere hält, wie der von VS Code in
seiner Workbench lebt und nicht in Monaco; und das Durchstreichen eines veralteten Symbols, das in der
gedämpften Tinte gezeichnet wird, bis das Vokabular ein Durchstreichen für Text hat.

## Definitionen und Verweise

*Seit **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="class CodeDefinitions" src="src/eQuantic.UI.Code" -->

`F12` geht dorthin, wo der Name am Caret definiert ist, `⌘F12` (Ctrl+F12) dorthin, wo er implementiert ist,
und `⇧F12` findet, wo er verwendet wird, so wie VS Code sie belegt. `GoToDeclaration` und `GoToTypeDefinition`
sind ebenfalls Befehle, denen VS Code keine Taste gibt, die das Menü einer App über `Execute` ausführt.

- **Eine Antwort wird angesprungen**: das Caret an ihrem Anfang, die Zeile nahe an den oberen Rand der Ansicht
  geholt, wenn sie außerhalb liegt (ein Fünftel der Ansicht darüber, mindestens fünf Zeilen, so wie VS Code
  zeigt, wohin es geht), und der Sprung in der Sprungliste vermerkt, damit `⌃-` zurückkehrt.
- **Mehrere werden aufgelistet** im Gehe-zu-Feld, über dem Code: eine Zeile je Stelle, der Text ihrer Zeile
  mit dem markierten Namen, dazu Zeile und Spalte. Die Stelle, die dem Caret am nächsten ist, wird ausgewählt,
  der Code auf die ausgewählte zentriert und ihre Zeilen hervorgehoben, was getippt wird, filtert die Zeilen
  nach ihrem Text, Enter geht dorthin und Escape gibt die Ansicht genau zurück.
- **Keine wird gesagt** in einer Karte am Caret, mit den Worten von VS Code („Keine Definition gefunden für
  'amount'“), bis sich das Caret bewegt, der Text sich ändert oder eine Taste gedrückt wird.
- **Auf der Definition selbst** findet `F12` ihre Verweise, der alternative Befehl von VS Code.
- **`F4` und `⇧F4` gehen die Stellen der letzten Liste durch**, die nächste und die vorige, ob die Liste noch
  offen ist oder nicht, jede ein Sprung. Die Stellen werden durch jede Bearbeitung mitgeführt, wie die der
  Sprungliste, sodass das Korrigieren jeder Verwendung eines Namens, eine nach der anderen, weiter die
  richtigen Stellen durchgeht.

**`⌘` über einem Namen** (Ctrl unter Windows und Linux) fragt, wo er definiert ist, und wenn ein Anbieter
antwortet, wird der Name unterstrichen und der Zeiger zur Hand; ein Klick dort geht zur Definition. `⌘` bei
ruhendem Zeiger zu drücken, zeigt den Link ebenfalls, und ihn loszulassen, eine andere Taste, ein Ziehen, eine
Bearbeitung oder ein Scrollen nehmen ihn weg. `⌥` und ein Klick fügen weiterhin ein Caret hinzu, auf jedem Ziel.

**Eine Stelle in einem anderen Dokument gehört der App.** Der Editor hält ein Dokument, also löst eine
Definition in einer anderen Datei `OnOpenRequested` mit ihrem `CodeLocation` aus, und die App öffnet die Datei
und setzt das Caret dorthin:

```csharp
new CodeEditor(source, "csharp")
{
    DefinitionProviders = [_names],   // kept in fields, as every provider is
    ReferenceProviders = [_names],
    OnOpenRequested = place => Open(place.Document!, place.Range.Start),
};
```

Die Antworten kommen von `ICodeDefinitionProvider` und `ICodeReferenceProvider`, nach dem Vorbild von
`textDocument/definition` aus LSP (mit `declaration`, `typeDefinition` und `implementation`, die vier über eine
Methode erfragt und durch `CodeDefinitionKind` unterschieden) und von `textDocument/references`. Ein
`CodeLocation` ist ein Bereich und das Dokument, in dem er liegt, null für das des Editors selbst:

```csharp
public sealed class Names : ICodeDefinitionProvider, ICodeReferenceProvider
{
    public Task<IReadOnlyList<CodeLocation>> DefinitionsAsync(CodeDocument document, CodePosition position,
        CodeDefinitionKind kind, CancellationToken cancellation) =>
        Task.FromResult<IReadOnlyList<CodeLocation>>(
            [new CodeLocation(whereItIsDeclared), new CodeLocation(range) { Document = "src/Ledger.cs" }]);

    public Task<IReadOnlyList<CodeLocation>> ReferencesAsync(CodeDocument document, CodePosition position,
        CancellationToken cancellation) => Task.FromResult(everyUse);
}
```

Alle Anbieter werden auf einmal gefragt, ihre Antworten in der Reihenfolge des Dokuments zusammengeführt, jede
Stelle einmal, und eine Antwort, die kommt, nachdem sich das Caret bewegt oder der Text geändert hat, wird
verworfen. `RevealNearTopIfOutsideView(position)` ist das Zeigen, das eine Definition nutzt, für einen eigenen
Befehl der App.

Ausgeklammert, mit Absicht: der Peek von VS Code, ein zwischen den Zeilen eingebetteter Editor, wo die Liste im
Editor selbst eine Vorschau zeigt; der Code der Definition in einer Karte, solange `⌘` gehalten wird; das
Öffnen daneben (`⌘⌥` und ein Klick); und ein Verlauf über Dokumente hinweg, der einer IDE gehört, die mehrere
hält.

## Wo ein Name steht, und wie er umbenannt wird

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class CodeRename" src="src/eQuantic.UI.Code" -->

Bleibt das Caret auf einem Namen stehen, werden alle anderen Stellen, an denen er im Dokument steht, hinterlegt, die
schreibenden in einer anderen Farbe als die lesenden. `F2` benennt ihn um: Unter dem Namen öffnet sich ein Feld, in
dem der Name ausgewählt ist, Enter schreibt den neuen überall hin, und Escape lässt den Text, wie er war.

- **Ohne Sprachdienst antwortet der Text**: dasselbe Wort, ganz und in derselben Schreibung, alles in einer Farbe.
  `HighlightOccurrences = false` schaltet die Hinterlegung aus.
- **Tippen nimmt die Hinterlegung weg**, und sie kommt zurück, wenn sich das Caret wieder bewegt. Die Treffer der
  Suche und die Klammern werden darüber gezeichnet.
- **Umbenennen ist ein einziger Schritt beim Rückgängigmachen**, und `OnChanged` hört es wie eine Taste. Ein
  unveränderter oder leerer Name schließt das Feld und fragt nichts.
- **Was sich nicht umbenennen lässt, sagt warum**, in einer Karte am Caret und in den Worten des Anbieters selbst, und
  nichts wird geschrieben.
- **`F2` gehört dem Editor nur, wenn er umbenennen kann**: Ohne Anbieter oder in einem schreibgeschützten Editor geht
  die Taste an Ihre App weiter.

```csharp
new CodeEditor(source, "csharp")
{
    OccurrenceProviders = [_names],   // kept in fields, as every provider is
    RenameProviders = [_names],
    OnEditRequested = documents => Write(documents),
};
```

**Die Änderungen in anderen Dokumenten sind Sache der App.** Der Editor hält ein Dokument, also schreibt er dessen
Änderungen und übergibt die anderen an `OnEditRequested`, alle in einem Aufruf. Ohne ihn gehen diese Änderungen
verloren, und der Name wird nur in dieser Datei umbenannt.

Beide Antworten haben die Form von LSP (`textDocument/documentHighlight`, `prepareRename` und `rename`):

```csharp
public sealed class Names : ICodeOccurrenceProvider, ICodeRenameProvider
{
    public Task<IReadOnlyList<CodeOccurrence>?> OccurrencesAsync(CodeDocument document, CodePosition position,
        CancellationToken cancellation) =>
        Task.FromResult<IReadOnlyList<CodeOccurrence>?>(
            [new CodeOccurrence(declaration, CodeOccurrenceKind.Write), new CodeOccurrence(use, CodeOccurrenceKind.Read)]);

    public Task<CodeRenameTarget?> PrepareAsync(CodeDocument document, CodePosition position,
        CancellationToken cancellation) =>
        Task.FromResult<CodeRenameTarget?>(isDeclaredHere
            ? new CodeRenameTarget(document.WordAt(position))
            : CodeRenameTarget.Refused("A name of the framework cannot be renamed."));

    public Task<CodeRenameEdits?> RenameAsync(CodeDocument document, CodePosition position, string newName,
        CancellationToken cancellation) =>
        Task.FromResult<CodeRenameEdits?>(new CodeRenameEdits(
        [
            new CodeDocumentEdit([new CodeTextEdit(declaration, newName), new CodeTextEdit(use, newName)]),
            new CodeDocumentEdit([new CodeTextEdit(elsewhere, newName)]) { Document = "src/Ledger.cs" },
        ]));
}
```

Die Anbieter werden einzeln gefragt, in der Reihenfolge, in der Sie sie angegeben haben, und der erste, der antwortet,
gilt. Null heißt „nicht meiner“ und überlässt den Namen dem nächsten. Eine Antwort, die kommt, nachdem das Caret den
Namen verlassen oder der Text sich geändert hat, wird verworfen, und Änderungen, die sich überlappen oder außerhalb des
Dokuments liegen, schreiben gar nichts.

Ein eigener Editor über einem `CodeEditorController` führt dieselben zwei Sitzungen. Er sagt, dass er sie zeichnet
(`editor.Occurrences.Enabled`, `editor.Rename.HasField`), liest `editor.Occurrences.Items` und ruft
`editor.Rename.Start()`, `Accept()` und `Close()` auf.

## Was sich am Caret tun lässt

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class CodeActions" src="src/eQuantic.UI.Code" -->

Neben der Zeile des Carets steht eine Glühbirne, wenn Ihr Sprachdienst dort etwas anzubieten hat. Ein Druck darauf oder
`⌘.` (sonst Strg+.) listet die Aktionen auf, die Korrekturen zuerst, und die gewählte wird als ein einziger Schritt beim
Rückgängigmachen geschrieben.

- **Die Tastatur bleibt im Code**: ↑ und ↓ gehen durch die Liste, Enter führt die Aktion aus, und Escape schließt die
  Liste. Jede andere Taste schließt sie auch und tut, was sie immer tut.
- **Eine Aktion, die nicht ausgeführt werden kann, ist abgeblendet und sagt warum**, und die Pfeiltasten übergehen sie.
- **`⌘.` ohne etwas anzubieten sagt das**, in einer Karte am Caret.
- **Die Glühbirne verdeckt nie den Code.** Sie steht im Einzug der Zeile, oder an derselben Stelle auf einer Zeile
  daneben, wo nichts geschrieben ist, oder am Ende der Zeile. Ist keine dieser Stellen zu sehen, wird sie nicht gezeichnet,
  und `⌘.` antwortet weiterhin.
- **`⌘.` gehört dem Editor nur, wenn jemand antworten kann**: Ohne Anbieter oder in einem schreibgeschützten Editor geht
  die Taste an Ihre App weiter.

```csharp
new CodeEditor(source, "csharp")
{
    ActionProviders = [_fixes],       // kept in fields, as every provider is
    FormattingProviders = [_format],
    OnEditRequested = documents => Write(documents),
};
```

Ein Anbieter antwortet mit `CodeAction`s in der Form von LSP (`textDocument/codeAction` und `codeAction/resolve`):

```csharp
public sealed class Fixes : ICodeActionProvider
{
    public Task<IReadOnlyList<CodeAction>> ActionsAsync(CodeActionRequest request, CancellationToken cancellation)
    {
        var actions = new List<CodeAction>();
        foreach (var problem in request.Problems)   // what is reported under the caret or the selection
            if (problem.Code == "CS0103")
                actions.Add(new CodeAction("Change to '_amounts'")
                {
                    Kind = CodeActionKind.QuickFix,
                    IsPreferred = true,
                    Edits = [new CodeDocumentEdit([new CodeTextEdit(problem.Range, "_amounts")])],
                });
        actions.Add(new CodeAction("Extract method")
        {
            Kind = CodeActionKind.Extract,
            DisabledReason = request.Range.IsEmpty ? "Select the statements first" : null,
            Data = request.Range,                   // yours, handed back to ResolveAsync
        });
        return Task.FromResult<IReadOnlyList<CodeAction>>(actions);
    }

    public async Task<CodeAction> ResolveAsync(CodeAction action, CancellationToken cancellation) =>
        action with { Edits = await ExtractAsync((CodeRange)action.Data!, cancellation) };
}
```

Alle Anbieter werden zugleich gefragt, jedes Mal, wenn das Caret ruht, und die Liste führt ihre Antworten zusammen: die
Korrekturen, dann die Aktionen der anderen Arten, und innerhalb einer Art die bevorzugten zuerst. Überlassen Sie Teures
also `ResolveAsync`, das nur für eine gewählte Aktion ohne `Edits` und ohne `Run` gefragt wird. `Trigger` sagt, ob die
Person gefragt hat (`Invoked`) oder das Caret nur ruhte (`Automatic`), sodass eine Aktion, die keine Glühbirne wert ist,
warten kann, bis nach ihr gefragt wird.

`Run` ist das, was Ihre App tut, sobald die Änderungen geschrieben sind: eine Datei anlegen oder einen Befehl an Ihren
Server zurückschicken. Die Änderungen in anderen Dokumenten gehen an `OnEditRequested`, wie die einer Umbenennung, und
Änderungen, die sich überlappen oder außerhalb des Dokuments liegen, schreiben nichts und führen nichts aus.

Ein eigener Editor über einem `CodeEditorController` führt dieselbe Sitzung. Er sagt, dass er sie zeichnet
(`editor.Actions.Enabled`), liest `IsOffering`, `Items`, `IsOpen` und `Selected` und ruft `Show()`, `Open()`, `Accept()`
und `Close()` auf.

## Code formatieren

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class CodeFormatting" src="src/eQuantic.UI.Code" -->

`⇧⌥F` (Umschalt+Alt+F) formatiert das Dokument und `⌘K ⌘F` (Strg+K Strg+F) die Auswahl, oder die Zeile des Carets, wenn
nichts ausgewählt ist. Beides ist je ein einziger Schritt beim Rückgängigmachen, und die Tasten gehören dem Editor nur,
wenn er einen Formatierer hat und beschreibbar ist.

Der Formatierer ist Ihrer: ein Sprachserver, Roslyn oder ein Kommandozeilenwerkzeug.

```csharp
public sealed class Format : ICodeFormattingProvider
{
    public async Task<IReadOnlyList<CodeTextEdit>?> FormatAsync(CodeFormattingRequest request,
        CancellationToken cancellation)
    {
        if (request.Range is not null) return null;   // this one formats whole documents only
        var document = request.Document;
        var text = await FormatterAsync(document.Text, request.IndentWidth, cancellation);
        var last = document.LineCount - 1;
        var whole = new CodeRange(new CodePosition(0, 0), new CodePosition(last, document.Line(last).Length));
        return [new CodeTextEdit(whole, text)];
    }
}
```

- **Antworten Sie mit dem ganzen neu formatierten Text, wenn Ihr Formatierer das liefert.** Der Editor schreibt nur, was
  sich unterscheidet: Jedes Caret bleibt auf seinem Code, die Faltungen bleiben zu, und die Ansicht bewegt sich nicht.
- **Eine leere Liste sagt, dass der Text schon formatiert ist**, und lässt nichts zum Rückgängigmachen. Null sagt, dass er
  nicht Ihrer ist, und der nächste Anbieter wird gefragt: Sie werden einzeln gefragt, und der erste, der antwortet, gilt.
- **Eine Antwort auf einen Text, der sich seither geändert hat, wird verworfen.**

Um beim Speichern zu formatieren, rufen Sie `editor.Formatting.Format()` auf einem eigenen Controller auf und speichern,
sobald sein `Changed` sagt, dass `IsFormatting` vorbei ist.

## Ein Name in der Farbe dessen, was er ist

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class CodeSemanticTokens" src="src/eQuantic.UI.Code" -->

Die Grammatik des Editors färbt einen Namen danach, wie er geschrieben ist: Ein Großbuchstabe ist ein Typ, und ein Name vor
einer Klammer ist eine Funktion. Ein Sprachdienst weiß, was jeder Name ist. Geben Sie Ihren hinein, und ein Typ, eine
Methode, eine Eigenschaft und ein Parameter sind auf einen Blick zu unterscheiden, im Web und auf Photon.

```csharp
new CodeEditor(source, "csharp")
{
    SemanticTokenProviders = [_meanings],   // kept in a field, as every provider is
};
```

Ein Anbieter antwortet, wo jeder Name steht und was er ist, wie `textDocument/semanticTokens` in LSP:

```csharp
public sealed class Meanings : ICodeSemanticTokenProvider
{
    public async Task<IReadOnlyList<CodeSemanticToken>?> TokensAsync(CodeDocument document,
        CancellationToken cancellation)
    {
        var tokens = new List<CodeSemanticToken>();
        foreach (var name in await NamesAsync(document.Text, cancellation))   // what your language server answers
            tokens.Add(new CodeSemanticToken(
                new CodeRange(new CodePosition(name.Line, name.Start), new CodePosition(name.Line, name.End)),
                KindOf(name.Type)));
        return tokens;
    }

    private static CodeTokenKind KindOf(string type) => type switch
    {
        "class" or "struct" or "interface" or "enum" or "type" or "typeParameter" => CodeTokenKind.Type,
        "method" or "function" or "macro" => CodeTokenKind.Function,
        "property" or "event" => CodeTokenKind.Property,
        "enumMember" => CodeTokenKind.Constant,
        "parameter" => CodeTokenKind.Parameter,
        "decorator" => CodeTokenKind.Attribute,
        "keyword" or "modifier" => CodeTokenKind.Keyword,
        "string" or "regexp" => CodeTokenKind.String,
        "number" => CodeTokenKind.Number,
        "comment" => CodeTokenKind.Comment,
        "operator" => CodeTokenKind.Operator,
        _ => CodeTokenKind.Plain,   // a local variable, a namespace
    };
}
```

- **Wozu Sie nichts sagen, behält die Farbe der Grammatik.** Antworten Sie also mit den Namen, und lassen Sie den Rest.
- **Auch `Plain` ist eine Antwort.** Es zeichnet einen Namen in der Farbe des Textes, wo die Grammatik ihn für etwas anderes
  hielt.
- **Die Farben bleiben, während jemand tippt.** Sie gehen mit dem Text bis zu Ihrer nächsten Antwort, und ein Name, der
  gerade getippt wird, behält seine.
- **Sie werden gefragt, wenn ein Dokument aufgeht, und 300 ms nach einer Änderung**, eine Frage zur Zeit. Eine Antwort auf
  einen seither geänderten Text geht nicht verloren: Sie wird durch diese Änderungen geführt und gezeichnet, und Sie werden
  erneut gefragt.
- **Der erste Anbieter, der antwortet, gilt.** Null sagt, dass das Dokument nicht Ihres ist, und der nächste wird gefragt.
  Eine leere Liste sagt, dass es nichts zu färben gibt. Einer, der eine Ausnahme wirft, lässt die Farben, wie sie sind, und
  `editor.SemanticTokens.Failed` meldet es.

Ein eigener Editor über einem `CodeEditorController` hat die Farben in `Highlighter.TokensFor`, das er ohnehin zeichnet.
Fügen Sie Ihre Anbieter zu `editor.SemanticTokens.Providers` hinzu, rufen Sie `Check()` auf, und zeichnen Sie neu, wenn
`Changed` ausgelöst wird.

### Die Farbe eines Parameters in Ihrem Theme

`CodeTokenKind.Parameter` ist die Art, die eine Grammatik nie findet. Ein Theme ohne eigene Farben für Code nimmt sie aus
seiner Palette, ohne dass Sie etwas schreiben. Eines, das `Code` beantwortet, nennt sie wie die anderen:

```csharp
public ColorToken Code(CodeTokenKind kind) => kind switch
{
    CodeTokenKind.Parameter => _parameter,
    CodeTokenKind.Function => _function,
    // the kinds you already answer
    _ => TextPrimary,
};
```

## Was der Code nicht sagt

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class CodeInlayHints" src="src/eQuantic.UI.Code" -->

`Add(1, true)` sagt nicht, was die 1 und das true sind, und `var total = Sum(lines)` sagt nicht, was ein total ist. Ein
Sprachdienst weiß beides. Geben Sie Ihren hinein, und der Editor sagt es in der Zeile, im Web und auf Photon.

```csharp
new CodeEditor(source, "csharp")
{
    InlayHintProviders = [_hints],   // kept in a field, as every provider is
};
```

Ein Anbieter antwortet, was wo zu sagen ist, für die Zeilen, nach denen er gefragt wird, wie `textDocument/inlayHint` von
LSP:

```csharp
public sealed class Hints : ICodeInlayHintProvider
{
    public async Task<IReadOnlyList<CodeInlayHint>?> HintsAsync(CodeDocument document, CodeRange range,
        CancellationToken cancellation)
    {
        var hints = new List<CodeInlayHint>();
        foreach (var hint in await InlayHintsAsync(document.Text, range, cancellation))   // what your language server answers
            hints.Add(new CodeInlayHint(new CodePosition(hint.Line, hint.Character), hint.Label,
                hint.Kind == 1 ? CodeInlayHintKind.Type : CodeInlayHintKind.Parameter)
            {
                SpaceBefore = hint.PaddingLeft,
                SpaceAfter = hint.PaddingRight,
            });
        return hints;
    }
}
```

- **Ein Hinweis ist kein Text.** Die Pfeiltasten gehen über ihn hinweg, ein Klick darauf setzt das Caret daneben, und was
  kopiert, gesucht und vorgelesen wird, ist allein Ihr Dokument.
- **Das Caret steht bei dem Text, von dem der Hinweis spricht.** Nach dem Namen eines Parameters, also ist das, was Sie dort
  tippen, das Argument, und vor einem Typ, der nach einem Namen steht. Bei einem Typ vor einem Namen, wie in einem
  C#-Lambda, steht das Caret danach.
- **Sie werden nach den sichtbaren Zeilen und einer Seite auf jeder Seite gefragt**: wenn ein Dokument aufgeht, wenn beim
  Scrollen diese Zeilen verlassen werden und 300 ms nach der letzten Änderung. Ein Hinweis außerhalb der erfragten Zeilen
  wird nicht gezeichnet.
- **Die Hinweise gehen mit dem Text, während jemand tippt**, bis zu Ihrer nächsten Antwort.
- **Alle Anbieter werden gefragt, und ihre Hinweise kommen zusammen**, in der Reihenfolge der Anbieter, wo zwei an einer
  Stelle stehen. Einer, der eine Ausnahme wirft, zählt als einer, der nichts zu sagen hat, und `editor.InlayHints.Failed`
  meldet es.
- **Eine Beschriftung ist eine Zeile von höchstens 43 Zeichen.** Eine längere endet mit Auslassungspunkten.

`ShowInlayHints = false` blendet sie aus und fragt niemanden, damit eine Einstellung oder eine Taste Ihrer App sie ein- und
ausschaltet.

Ein eigener Editor über einem `CodeEditorController` fügt seine Anbieter zu `editor.InlayHints.Providers` hinzu und setzt
`editor.InlayHints.Enabled = true`. Ein `CodeBlock` zeichnet die Hinweise, wenn der Controller sagt, wo seine Zeilen landen:

```csharp
new CodeBlock("") { Document = editor.Document, LineCells = editor.CellsOf };
```

## Was worin steht

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class CodeIndentGuides" src="src/eQuantic.UI.Code" -->

Eine dünne Linie läuft jede Ebene der Einrückung hinunter, und die des Blocks, in dem das Caret steht, ist kräftiger. Jedes
Klammerpaar hat eine Farbe nach seiner Tiefe, eine von dreien, die sich wiederholen, und eine Klammer, die nichts schließt,
hat eine vierte. Der Editor liest beides aus dem Text, in jeder Sprache, die er kennt, und in einer, die Sie registrieren,
im Web und auf Photon. Sie schreiben dafür nichts. Schalten Sie ab, was Sie nicht wollen:

```csharp
new CodeEditor(source, "csharp")
{
    ShowIndentGuides = false,
    ColorBrackets = false,
};
```

- **Eine leere Zeile hat die Linien des Blocks, in dem sie steht**, welchen Leerraum sie auch enthält.
- **Auf einer Zeile, die einen Block öffnet oder schließt**, ist die kräftigere Linie die dieses Blocks.
- **Eine Linie steht an jedem Schritt des `IndentWidth` der Sprache**, wohin auch Tab geht. Ein Tabulator im Text zählt bis
  zu seinem nächsten Stopp.
- **Eine Klammer in Text hat weder Farbe noch Tiefe**: in einer Zeichenkette, einem Kommentar, einem JSON-Schlüssel in
  Anführungszeichen oder einem regulären Ausdruck in TypeScript. Eine schließende gehört zur letzten offenen ihrer
  Art. Eine halb getippte Zeile färbt daher nur sich selbst falsch und nicht den Rest der Datei.

Eine Sprache sagt, welche Paare sich verschachteln und ob ein Block mit seiner Einrückung endet, wie in Python. Sie färbt
die Paare aus `Brackets`, wenn sie keine eigenen nennt, und Markup und reiner Text färben keine:

```csharp
public CodeLanguageRules Rules { get; } = new()
{
    ColoredBrackets = [('(', ')'), ('<', '>')],   // die Paare, die sich verschachteln
    BlocksEndByIndentation = true,                // keine Zeile schließt einen Block
};
```

### Die Farben der Klammern in Ihrem Theme

Ein Theme ohne eigene Farben für Code nimmt die vier aus seiner Palette. Eines, das `Code` beantwortet, nennt sie wie die
anderen:

```csharp
public ColorToken Code(CodeTokenKind kind) => kind switch
{
    CodeTokenKind.BracketFirst => _outer,
    CodeTokenKind.BracketSecond => _inner,
    CodeTokenKind.BracketThird => _innermost,
    CodeTokenKind.BracketUnpaired => _mistake,
    // die Arten, die Sie schon beantworten
    _ => TextPrimary,
};
```

### In einem Block und in einem eigenen Editor

Ein `CodeBlock` zeichnet beides, wenn Sie es verlangen:

```csharp
new CodeBlock(source, "csharp") { ShowIndentGuides = true, ColorBrackets = true };
```

In einem eigenen Editor hat `editor.IndentGuides` die Linien des vorhandenen Textes und liest jede Zeile einmal, bis der
Text sich ändert: `LevelOf(line)` sagt, wie viele auf einer Zeile stehen, und `Around(line, first, last)`, welche die des
Blocks ist, in dem sie steht, über die Zeilen, die du zeichnest. `new CodeIndentGuides(document, rules)` liest die eines
beliebigen Dokuments.
`Highlighter.TokensFor(document, line, colorBrackets: true)` antwortet die Farben einer Zeile mit denen ihrer Klammern.

## Wo Sie in einer langen Datei sind

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class CodePinnedScopes" src="src/eQuantic.UI.Code" -->

Während der Code scrollt, bleiben die Zeile der Klasse und die der Methode, in denen die Ansicht beginnt, über ihm stehen,
wie beim Sticky Scroll von VS Code. Jede behält ihre Nummer, ihre Markierung und ihre Farben, und das Ende ihres Bereichs
schiebt sie weg. Klicken Sie auf eine, um zu ihr zu gehen, und `⌃-` (Alt+←) bringt Sie zurück.

Der Editor liest die Bereiche aus seinen `SymbolProviders`, denselben, die [Zu einem Symbol gehen](#zu-einer-zeile-zu-einem-symbol-und-zurück) fragt. Ein
Editor, der sie hat, braucht also nichts weiter. Ohne einen wird nichts angeheftet. Schalten Sie es so ab:

```csharp
new CodeEditor(source, "csharp")
{
    SymbolProviders = [_outline],
    PinScopes = false,
};
```

- **Höchstens fünf Zeilen, und nie mehr als ein Viertel der Ansicht.** Gibt es mehr Bereiche, bleiben die äußeren.
  `editor.Editor.PinnedScopes.Most` ändert die fünf.
- **Ein Bereich wird mit der Zeile angeheftet, in der sein Name steht**, seiner `SelectionRange`, und nicht mit einem
  Attribut oder Kommentar darüber.
- **Ein gefalteter Bereich wird nicht angeheftet**, ebenso wenig einer ohne etwas zwischen der ersten und der letzten Zeile.
- **Nichts, was der Editor in die Ansicht holt, steht hinter ihnen**, sei es das Caret auf dem Weg nach oben, ein Treffer
  oder eine Karte.
- **Die Bereiche wandern mit dem Text, während Sie tippen**, und die Anbieter werden erneut gefragt, sobald Sie aufhören.
- **Ein Editor, der mit seinem Code wächst, heftet nichts an**, denn dort scrollt die Seite.

### Angeheftete Zeilen in einem eigenen Editor

Der Controller sagt, welche Zeilen anzuheften sind und wie weit unten in der Ansicht jede steht, und Sie zeichnen sie.
`Changed` meldet, wenn eine Antwort sie ändert, und `GoTo(line)` ist, was ein Klick tut. `ScrollPadding` ist der Raum, den
die Oberfläche um das Caret lässt, wenn sie es in die Ansicht holt:

```csharp
controller.PinnedScopes.Enabled = true;

// die äußerste zuerst
foreach (var line in controller.PinnedScopes.Lines)
    Pin(line.Line, line.Top);

// so wird das Caret nie hinter sie geholt
var surface = CodeSurface(block, controller,
    scrollPadding: new EdgeInsets(0, controller.PinnedScopes.HeightOver(controller.Caret.Line), 0, 0));
```

## Code falten

*Seit **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="class CodeFolding" src="src/eQuantic.UI.Code" -->

Ein Pfeil neben den Zeilennummern markiert jede Zeile, auf der eine Region beginnt, nach unten zeigend,
solange sie offen ist, und nach rechts, solange sie gefaltet ist, und ein Druck darauf faltet die Region oder
entfaltet sie. Ein gefalteter Kopf behält seine Zeile und zeigt `⋯` nach seinem Text, das die Region auf
einen Druck entfaltet, und die Zeilen darunter belegen keine Reihe: das Caret steigt über sie hinweg, wie in
VS Code. `CodeEditorController.Folding` (`CodeFolding`) hält es, gesteuert durch Tasten und Methoden in einem
Test ohne Bildschirm.

| | Apple | Windows und Linux |
|---|---|---|
| Die Region falten, in der das Caret steht | `⌥⌘[` | `Ctrl+Shift+[` |
| Sie entfalten | `⌥⌘]` | `Ctrl+Shift+]` |
| Sie und jede Region in ihr falten | `⌘K ⌘[` | `Ctrl+K Ctrl+[` |
| Sie und jede Region in ihr entfalten | `⌘K ⌘]` | `Ctrl+K Ctrl+]` |
| Sie falten oder entfalten | `⌘K ⌘L` | `Ctrl+K Ctrl+L` |
| Jede Region falten | `⌘K ⌘0` | `Ctrl+K Ctrl+0` |
| Jede Region entfalten | `⌘K ⌘J` | `Ctrl+K Ctrl+J` |

Ohne Region, auf die sie wirken kann, beansprucht eine Taste nichts und erreicht, was sie sonst bindet.

- **Eine Faltung verbirgt nie, woran gearbeitet wird.** Eine Bearbeitung, die eine verborgene Zeile ändert,
  entfaltet die Region, und ebenso ein Caret, das auf eine gesetzt wird: ein Sprung, eine Suche, eine Zeile
  oder ein Symbol, zu dem gegangen wurde. Eine Faltung, die ein Caret verbirgt, setzt es ans Ende des Kopfes,
  und eine Antwort faltet nie eine Region über einem. Kopieren oder Ausschneiden über eine Faltung hinweg
  nimmt die Zeilen mit, die sie verbirgt, denn sie gehören dem Dokument.
- **Die Regionen folgen dem Text.** Zwischen zwei Antworten werden sie durch jede Bearbeitung getragen, eine
  gefaltete bleibt gefaltet, und eine Region, deren Kopfzeile geht, geht mit ihr. Wenn die nächste Antwort
  kommt, bleibt eine Region, die auf einer gefalteten Zeile beginnt, gefaltet, wie VS Code seine Faltungen
  nach ihrer Startzeile hält.

Die Regionen kommen von `ICodeFoldProvider`, nach LSPs `textDocument/foldingRange` geformt und gefragt,
sobald der Text ruht (`Folding.Delay`, 200 ms). Ohne einen antwortet `IndentationFoldProvider`, also faltet
jede Sprache, auch die, für die niemand einen Parser geschrieben hat:

```csharp
public sealed class Regions : ICodeFoldProvider
{
    public Task<IReadOnlyList<CodeFold>> FoldsAsync(CodeDocument document, CancellationToken cancellation) =>
        Task.FromResult<IReadOnlyList<CodeFold>>([new CodeFold(4, 12) { Placeholder = "{ … }" }]);
}

new CodeEditor(source, "csharp") { FoldProviders = [_regions] };   // in einem Feld gehalten, wie jeder Anbieter
```

Jeder Anbieter wird auf einmal gefragt, und ihre Antworten werden zusammengeführt, wie VS Code sie
zusammenführt: eine Region je Startzeile, die am weitesten reichende, eine Region, die eine andere kreuzt,
verworfen, und eine Antwort, die kommt, nachdem sich der Text erneut geändert hat, verworfen, ebenso eine, in
der ein Anbieter scheiterte, damit ein Language Server, der einmal zu lange brauchte, nichts Gefaltetes
öffnet. `Placeholder` ist LSPs `collapsedText`, statt `⋯` gezeichnet.

`Folding.Enabled = false` schaltet das Falten in einem Editor ab, der jede Zeile selbst zeichnet, wie die
Eingabe einer Zelle der Tabelle: er hat dann keine Region, fragt nichts, und seine Falttasten beanspruchen
nichts.

Ausgeklammert, mit Absicht: Falten nach Art (jeder Kommentar, jede `#region`) und nach Ebene (`⌘K ⌘1`
bis `⌘7`) und alles falten außer der Region des Carets, spätere Zusätze von VS Code; Faltungen, die über
Dokumente hinweg gemerkt werden, die der App gehören, die die Dokumente hält; und Pfeile, die nur gezeigt
werden, solange der Zeiger über der Randspalte ist, der Standard von VS Code, da das Vokabular kein Hover
hat, das die Kinder einer Spalte erreicht.

## Was der Editor umfasst

| Schicht | |
|---|---|
| Dokument, Positionen, Bereiche | ✅ |
| Tokenisierer (C#, TS/JS, Python, JSON, XML, Text) | ✅ |
| Inkrementeller Hervorheber | ✅ |
| Rückgängig und Wiederholen mit Verschmelzen | ✅ |
| Controller: Tippen, Paare, Einrücken, Kommentieren, Bewegung, Suchen, Klammernzuordnung | ✅ |
| IDE-Verträge: Vervollständigung, Hover, Signaturhilfe, Faltungen, Diagnosen, Dekorationen, Randspalte | ✅ |
| `CodeBlock`-Komponente (schreibgeschützte Pixel, Randspalte, Marker, Dekorationen) | ✅ |
| `MeasureText` / `MonoAdvance` am Kontext (beide Ziele) | ✅ |
| `CodeEditor`-Komponente (Caret, Auswahl, Tastatur, Maus) | ✅ |
| `CodeKeymap`, eine Tastenabbildung, die beide Ziele aufrufen | ✅ |
| Tasten sind Befehle: `CodeCommand`, die Tabellen beider Konventionen, die eigenen Belegungen einer App (`CodeEditor.KeyBindings`) | ✅ seit 0.2.0-preview.66 |
| Die Web-Oberfläche, von ihrer eigenen Spec getrieben (`code-editor.spec.ts`) | ✅ |
| Suchen (⌘F), Klammernzuordnung, Dekorationen über Bereiche | ✅ |
| Virtualisierung: ein Fenster über den Zeilen, beide Zahlen aus dem Layout | ✅ |
| Beide Tastaturtraditionen (`KeyboardConvention`), und Escape, das Tab freigibt | ✅ |
| Text von der Plattform: Eingabemethoden, Tottasten, die eigenen Ereignisse der Zwischenablage | ✅ |
| Spalten auf Zellen abgebildet: Tabulatoren, breite Zeichen, ganze Textelemente (`CodeLineCells`) | ✅ |
| `Height`: Hug, Fill oder fest, mit allem auf die Zeilen im Blick gefenstert gezeichnet | ✅ |
| Fokusanforderungen (`RequestFocus`) und `Autofocus` einmal je Montage | ✅ |
| Server-Rendering: die vom Server geschriebene Oberfläche, neu gezeichnet, wo er nicht messen konnte | ✅ |
| Zwei Texte vergleichen: Zeilen und Wörter (`CodeDiffer`) | ✅ seit 0.2.0-preview.59 |
| Die Diff-Ansicht: nebeneinander und inline, Faltungen, Schritte, Bearbeiten, Patches (`CodeDiff`) | ✅ seit 0.2.0-preview.59 |
| Vervollständigung: die Sitzung, ihr Filter, ihre Tasten, die Wörter der Sprache und des Dokuments (`CodeCompletion`) | ✅ seit 0.2.0-preview.61 |
| Die Vervollständigungsliste, am Wort, das sie vervollständigt (`CodeEditor.Completions`) | ✅ seit 0.2.0-preview.61 |
| Die Probleme: gemeldet und erfragt, durch Bearbeitungen getragen, Wellen, Punkte und Marken in der Randspalte, F8 (`CodeDiagnostics`) | ✅ seit 0.2.0-preview.65 |
| Die Karte, die den Code erklärt: ein ruhender Zeiger, ⌘K ⌘I, F8 (`CodeHoverSession`) | ✅ seit 0.2.0-preview.65 |
| Signaturhilfe: das Feld über einem Aufruf, seine Überladungen, das Argument, auf dem das Caret steht (`CodeSignatureHelpSession`) | ✅ seit 0.2.0-preview.66 |
| Zeilenoperationen: verschieben, kopieren, löschen, verbinden, sortieren, eine neue Zeile darüber und darunter | ✅ seit 0.2.0-preview.66 |
| Zu einer Zeile und einem Symbol gehen, und die Sprungliste (`CodeGoTo`, `CodeJumpList`) | ✅ seit 0.2.0-preview.66 |
| Definitionen und Verweise: F12, ⌘F12, ⇧F12, ⌘ und ein Klick, F4 (`CodeDefinitions`) | ✅ seit 0.2.0-preview.66 |
| Code falten: die Pfeile, das `⋯`, sieben Tasten, eine Faltung, die nie verbirgt, woran gearbeitet wird (`CodeFolding`) | ✅ seit 0.2.0-preview.66 |
| Suchen nach Muster, ganzem Wort und Schreibung, und einen oder alle ersetzen (`CodeFind`, `CodeSearch`) | ✅ seit 0.3.0-preview.3 |
| Wo ein Name steht, und wie er umbenannt wird: die Hinterlegung, F2 (`CodeOccurrences`, `CodeRename`) | ✅ seit 0.3.0-preview.3 |
| Was sich am Caret tun lässt: die Glühbirne, ⌘. und ihre Liste (`CodeActions`) | ✅ seit 0.3.0-preview.3 |
| Dokument und Auswahl formatieren: ⇧⌥F, ⌘K ⌘F (`CodeFormatting`) | ✅ seit 0.3.0-preview.3 |
| Was ein Name bedeutet, in seiner Farbe: ein Typ, eine Methode, eine Eigenschaft, ein Parameter (`CodeSemanticTokens`) | ✅ seit 0.3.0-preview.3 |
| Was der Code nicht sagt, in der Zeile gesagt: der Name eines Parameters, ein Typ (`CodeInlayHints`) | ✅ seit 0.3.0-preview.3 |
| Was worin steht: die Einrückungslinien und die Farbe jedes Klammerpaars (`CodeIndentGuides`) | ✅ seit 0.3.0-preview.3 |
| Wo Sie in einer langen Datei sind: die Klasse und die Methode, über dem Code angeheftet (`CodePinnedScopes`) | ✅ seit 0.3.0-preview.3 |

Das Modell, die Oberfläche und die abschließenden Verhalten sind in
`eQuantic.UI.Native.Engine.Tests` abgedeckt (`CodeModelTests`, `CodeEditorControllerTests`,
`CodeEditorSurfaceTests`, `CodeEditorFinishTests`, `CodeViewModelTests`, `CodeEditorComponentTests`,
`CodeEditorPerfTests`, `CodeDiagnosticsTests`, `CodeHoverTests`, `CodeEditorProblemsTests`, `CodeSignatureHelpTests`, `CodeEditorSignatureTests`, `CodeKeymapBehaviourTests`, `CodeKeymapTableTests`, `CodeEditorKeyBindingsTests`, `CodeLinesTests`, `CodeNavigationTests`, `CodeGoToViewTests`, `CodeFoldingTests`, `CodeFindTests`, `CodeFindBarTests`, `CodeOccurrencesTests`, `CodeRenameTests`, `CodeRenameFieldTests`, `CodeActionsTests`, `CodeActionViewTests`, `CodeFormattingTests`, `CodeSemanticTokensTests`, `CodeSemanticTokensViewTests`, `CodeInlayHintsTests`, `CodeInlayHintsViewTests`, `CodeIndentGuidesTests`, `CodeBracketColoursTests`, `CodeStructureViewTests`, `CodePinnedScopesTests`, `CodePinnedScopesViewTests`), und die Breitentabelle auf beiden Seiten in `CellWidthOracleTests`.
Jedes Verhalten von oben wird dort behauptet, und das ist auch der beste Ort, um zu lesen, was der
Editor verspricht.

## Verwandt

- [Interna des Code-Editors](CodeEditorInternals-de): wie der Editor zeichnet, misst und eine Spalte
  auf eine Zelle abbildet, auf beiden Zielen.
- [Designsystem](DesignSystem-de): die typografische Skala (die Mono-Schrift eingeschlossen) und die
  Token-Palette, mit der der Editor färbt.
- [Write-once-Komponenten](WriteOnceComponents-de): wie die Komponentenschicht über diesem Modell
  beide Ziele erreicht.
