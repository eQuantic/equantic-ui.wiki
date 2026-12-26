# Formeln

> 🌐 Diese Seite auf: [English](Formulas) · [Português](Formulas-pt-BR) · [Español](Formulas-es) · [Français](Formulas-fr) · **Deutsch**

*Seit **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="class FormulaCalculator" src="src/eQuantic.UI.Sheet.Formulas" -->

Die [Spreadsheet](ListsAndData-de#spreadsheet-das-editierbare-gitter) rechnet, wenn die App es verlangt. Die Engine ist ein
eigenes Paket, `eQuantic.UI.Sheet.Formulas`, sodass eine App, die nicht rechnet, nichts dafür zahlt, weder in ihrem Bundle
noch in ihrem Build. Ohne es ist `=1+1` der Text, der getippt wurde. Alles ist C#: dieselbe Engine läuft als .NET auf
Photon und, mit Ihrer App kompiliert, im Browser.

## Einschalten

Zwei Schritte, und sonst nichts: keine Eigenschaft, kein Element, kein Skript.

```xml
<PackageReference Include="eQuantic.UI.Sheet.Formulas" />
```

```csharp
using eQuantic.UI.Sheet;
using eQuantic.UI.Sheet.Formulas;

var ledger = new SheetController(rows: 100_000, cols: 100, calculator: new FormulaCalculator());
```

`=1+1` in A1 zu tippen zeigt jetzt `2`, im Browser und in einem Photon-Fenster. Der Rechner gehört dem Controller, also
kann eine Seite eine rechnende Tabelle neben einer halten, die nicht rechnen darf (ein Gitter von Produktcodes, die mit
`=` beginnen): die zweite wird ohne Rechner gebaut.

Im Web ist das Paket eine *Quellbibliothek* (siehe [Package Architecture](PackageArchitecture-de#eine-quellbibliothek-ein-paket-aus-write-once-c)): Ihr Build
kompiliert, was Ihre Seiten davon erreichen, zu Modulen Ihres eigenen Bundles, und die ausgelieferte `runtime.js` ist
mit dem Paket und ohne es dieselbe.

## Was eine Formel sagt

Eine Eingabe, die mit `=` beginnt, wird nach Excels Grammatik gelesen:

- Verweise `A1`, `$A$1`, `A$1` und `$A1`; Bereiche `A1:B2`, deren Enden je für sich verankert sind; ganze Spalten `A:C`
  und ganze Zeilen `1:3`. Eine Spalte hinter `XFD` oder eine Zeile hinter 1 048 576 ist kein Verweis, also ist `=XFE1`
  `#NAME?`;
- Zahlen (`1.5`, `.5`, `1E3`), Text in doppelten Anführungszeichen mit `""` für ein Anführungszeichen, `TRUE` und
  `FALSE` und die sieben Fehlercodes;
- Funktionsaufrufe, mit erlaubtem fehlendem Argument (`=IF(A1,,2)`), und Klammern;
- die Operatoren, höchste Rangfolge zuerst: `:`, der Schnitt (ein Leerzeichen), unäres `-` und `+`, `%`, `^`, `*` und
  `/`, `+` und `-`, `&`, dann die Vergleiche `=`, `<>`, `<`, `>`, `<=` und `>=`. Jeder ist linksassoziativ, wie in
  Excel, also ist `=-2^2` gleich 4 und `=2^3^2` gleich 64.

Eine Formel wird einmal gelesen, wenn sie geschrieben wird. Eine übernommene Formel hat ihre Verweise und Namen in
Großbuchstaben und die Enden eines Bereichs geordnet: `=sum(b2:a1)` bleibt als `=SUM(A1:B2)`. Eine getippte Formel, die
sich nicht lesen lässt, wird nicht übernommen: die Eingabe bleibt offen, als ungültig markiert mit den Worten der Seite
für den Grund, bis sie korrigiert wird oder Escape sie abbricht. Von Ihrem eigenen Ladecode (`SetCell`) geschrieben,
hält sie `#NAME?`. Eine Formel ist wie in Excel auf 8 192 Zeichen und 64 Verschachtelungsebenen begrenzt.

### Werte

Der Wert einer Formel ist das, was Excel für sie berechnet.

- Die Arithmetik rechnet mit Zahlen. Ein Ergebnis, das keine endliche Zahl ist, ist `#NUM!`, eine Division durch null
  `#DIV/0!`.
- Text, den die Kultur als Zahl oder Datum liest, zählt in der Arithmetik als diese Zahl (`="1"+1` ist 2); anderer Text
  ist `#VALUE!`. `TRUE` ist 1 und `FALSE` ist 0. Eine leere Zelle ist 0, oder leerer Text, wo Text erwartet wird.
- Text wird ohne Beachtung der Groß- und Kleinschreibung verglichen, und über Arten hinweg stehen Zahlen vor Text, Text
  vor `FALSE` und `FALSE` vor `TRUE`.
- Der erste Fehler, den ein Operand oder ein Argument hält, ist das Ergebnis. Fehler reisen als Werte, nie als
  Ausnahmen.
- Ein Datum plus oder minus eine Zahl ist ein Datum, und ein Datum minus ein Datum ist eine Zahl. Eine unbekannte
  Funktion oder ein unbekannter Name ist `#NAME?`.
- Ein Wert wird so angezeigt, wie Excels Standardformat ihn in der Kultur schreibt: `=0.1+0.2` zeigt in pt-BR `0,3`.

## Die erste Stufe

`FormulaCatalog.Standard` enthält 42 Funktionen:

| Kategorie | Funktionen |
|---|---|
| Mathematik | `SUM`, `PRODUCT`, `ABS`, `ROUND`, `ROUNDUP`, `ROUNDDOWN`, `INT`, `TRUNC`, `MOD`, `POWER`, `SQRT`, `SIGN`, `PI` |
| Statistik | `AVERAGE`, `COUNT`, `COUNTA`, `COUNTBLANK`, `MIN`, `MAX` |
| Logik | `IF`, `AND`, `OR`, `NOT`, `IFERROR`, `IFNA`, `TRUE`, `FALSE` |
| Text | `LEN`, `LEFT`, `RIGHT`, `MID`, `UPPER`, `LOWER`, `TRIM`, `CONCAT`, `CONCATENATE` |
| Information | `ISBLANK`, `ISNUMBER`, `ISTEXT`, `ISERROR`, `ISNA`, `NA` |

`ROUND`, `ROUNDUP`, `ROUNDDOWN` und `TRUNC` runden die Zahl so, wie Excel sie zeigt, ihre fünfzehn signifikanten
Stellen, also ist `=ROUND(2.675,2)` gleich 2,68 und `=ROUND(1.005,2)` gleich 1,01. `MOD` nimmt das Vorzeichen des
Divisors (`=MOD(-3,2)` ist 1). Eine Funktion mit unendlicher Antwort ergibt `#NUM!`, und eine negative Null ist 0. Statistik
mit Bedingungen, Datumswerte und Suchen stehen unter [Die anderen Stufen](#die-anderen-stufen).

## Die anderen Stufen

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class SumIfsFunction" src="src/eQuantic.UI.Sheet.Formulas" -->

`FormulaCatalog.Standard` hält 113 Funktionen: die 42 der ersten Stufe und diese 71. Eine App schreibt nichts dafür.

| Gruppe | Funktionen |
|---|---|
| Bedingungen | `SUMIF`, `SUMIFS`, `COUNTIF`, `COUNTIFS`, `AVERAGEIF`, `AVERAGEIFS`, `MAXIFS`, `MINIFS` |
| Statistik | `MEDIAN`, `MODE.SNGL`, `STDEV.S`, `STDEV.P`, `VAR.S`, `VAR.P`, `LARGE`, `SMALL`, `RANK.EQ` |
| Mathematik | `SUMPRODUCT`, `CEILING.MATH`, `FLOOR.MATH`, `EXP`, `LN`, `LOG`, `LOG10`, `RAND`, `RANDBETWEEN` |
| Logik | `IFS`, `SWITCH`, `XOR` |
| Text | `FIND`, `SEARCH`, `SUBSTITUTE`, `REPLACE`, `REPT`, `EXACT`, `VALUE`, `TEXTJOIN`, `PROPER` |
| Datum | `DATE`, `TIME`, `YEAR`, `MONTH`, `DAY`, `HOUR`, `MINUTE`, `SECOND`, `TODAY`, `NOW`, `WEEKDAY`, `WEEKNUM`, `EDATE`, `EOMONTH`, `DATEDIF`, `DAYS`, `NETWORKDAYS`, `WORKDAY`, `DATEVALUE`, `TIMEVALUE` |
| Suche und Verweis | `VLOOKUP`, `HLOOKUP`, `XLOOKUP`, `MATCH`, `XMATCH`, `INDEX`, `CHOOSE`, `ROW`, `COLUMN`, `ROWS`, `COLUMNS`, `OFFSET`, `INDIRECT` |

Jede antwortet, was Excel antwortet. Eine Arbeitsmappe, die Excel für das Web berechnet und gespeichert hat, ist eine Vorlage
der Tests der Engine, und die wenigen Zeilen, in denen die Engine abweicht, stehen dort mit dem Grund.

**Bedingungen.** Ein Kriterium schreibt man wie in Excel: ein Wert (`"pending"`, `10`), ein Vergleich (`">=10"`, `"<>"&A1`)
oder ein Muster, in dem `?` ein Zeichen ist, `*` jede Folge davon und `~` das Zeichen danach nimmt, wie es ist. Texte werden ohne
Unterschied von Groß- und Kleinschreibung verglichen.

**Datumswerte.** Ein Datum ist Excels fortlaufende Zahl, die Tage seit Anfang 1900, also ist `=DATE(2024,1,31)+1` der nächste
Tag und `=DATE(2024,3,1)-DATE(2024,1,31)` gleich 30. Excel zählt einen 29. Februar 1900, den es nie gab, und die Tabelle auch,
womit jede Zahl der der Arbeitsmappe gleicht. Ein Datum vor 1900 ist Text, wie in Excel.

**Die Würfel und die Uhr.** `TODAY`, `NOW`, `RAND`, `RANDBETWEEN`, `OFFSET` und `INDIRECT` sind flüchtig: Jeder Schritt berechnet
die Zellen neu, die sie aufrufen, und was diesen Zellen folgt. Die Zeit wird einmal je Schritt gelesen, also stimmen zwei
Zellen mit `=NOW()` immer überein.

**Suchen und Verweise.** `OFFSET`, `INDEX` und `INDIRECT` antworten einen Verweis, also kann ein Bereich mit einem enden:
`=SUM(C1:INDEX(C1:F1,3))` addiert drei Zellen. `INDIRECT` liest seinen Text in Excels eigener Form, in jeder Sprache. Eine Zelle,
die den Verweis berechnet, den sie liest, wartet innerhalb eines Schritts auf die Zellen dieses Verweises, also hält keine Zelle
einen Wert, der aus einem berechnet ist, den derselbe Schritt danach geändert hat.

**Viele Werte auf einmal.** Wo eine Funktion viele Werte liest, wird ein Operator oder eine Funktion eines Werts über einen
Bereich für jede seiner Zellen berechnet, ohne eine besondere Taste zum Bestätigen:

| Mit A1:A3 gleich `a`, `b`, `a` und B1:B3 gleich 1, 2, 3 | hält |
|---|---|
| `=SUMPRODUCT((A1:A3="a")*B1:B3)` | 4 |
| `=SUM((A1:A3="a")*B1:B3)` | 4 |
| `=SUMPRODUCT(1/COUNTIF(A1:A3,A1:A3))`, wie viele verschiedene Werte | 2 |

Nichts läuft über: Eine Formel schreibt ihre eigene Zelle und keine andere. Überall sonst steht ein Bereich für seine Zelle in
der Zeile oder Spalte der Formel selbst, also ist `=LEN(A1:A3)` in D2 die Länge von A2.

**Grenzen.** `&` und `CONCATENATE` schneiden einen Text nach den 32 767 Zeichen ab, die eine Zelle hält, und jede andere Funktion
antwortet `#VALUE!`. Ein Datum, das eine Formel über den 31. Dezember 9999 hinaus oder vor den ersten Tag des Kalenders bringt,
wird wie in Excel als `####` angezeigt. Ein Argument, das Zelle für Zelle über mehr als 4 194 304 Zellen berechnet wird, ist `#NUM!`,
gezählt bis zur letzten Zeile und Spalte, die etwas enthalten, sodass eine ganze Spalte kostet, was sie enthält. `EXP`, `LN`,
`LOG`, `LOG10` und `^` sind die Arithmetik der Plattform selbst, sodass die letzte Ziffer zwischen dem Server und einem
Browser abweichen kann.

## Die eigene Funktion einer App

Eine Funktion ist ein Name, ihre Parameter und ein Delegat von den Argumenten zu einem Wert. Fügen Sie sie dem Katalog
hinzu und geben Sie den Katalog dem Rechner:

```csharp
var catalog = FormulaCatalog.Standard.With(new FormulaFunction(
    "COMMISSION",
    [new FormulaParameter("amount")],
    args => SheetValue.FromNumber(args.Number(0) * 0.05)));

var ledger = new SheetController(calculator: new FormulaCalculator(catalog));
```

`=COMMISSION(200)` ist jetzt 10, im Browser und auf Photon gleichermaßen, und `=COMMISSION("x")` ist `#VALUE!`. Der Katalog
ist unveränderlich: `With` antwortet mit einem neuen, `Without(name)` mit einem ohne eine Funktion, und `With` wirft eine
`ArgumentException`, die eine bereits vorhandene Funktion nennt. Die Kategorie einer Funktion ist `Custom`, wenn Sie
keine andere angeben, und `Volatile: true` berechnet sie in jedem Schritt neu.

Ein Delegat, der eine Ausnahme wirft, macht die Zelle zu `#VALUE!`, wie es in Excel eine benutzerdefinierte Funktion tut, die fehlschlägt. Der Rest des Schritts wird trotzdem berechnet, und die Bearbeitung lässt sich rückgängig machen. Eine Funktion, deren Name auch eine Zelle in Excels Raster ist, etwa `TAX2026` oder Excels `LOG10`, wird aufgerufen, wenn direkt auf ihren Namen eine Klammer folgt, wie Excel es liest.

`FormulaArguments` liest jedes Argument als `Number(i)`, `Text(i)`, `Boolean(i)` oder `Value(i)` und einen Bereich als
`Numbers(i)` oder `Values(i)`, abgeflacht. Der erste Fehler, den ein Argument hält, ist das Ergebnis der Funktion, ohne
dass Ihr Delegat ihn liest. Ihr Delegat ist Write-once-C#, muss also innerhalb dessen bleiben, was der Browser ausführen
kann ([Supported C# Features](SupportedFeatures-de)).

### Eine Funktion über Bereiche, oder eine, die einen Verweis antwortet

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="enum FormulaReading" src="src/eQuantic.UI.Sheet.Formulas" -->

Ein Parameter sagt, wie sein Argument gelesen wird. `FormulaReading.Value`, die Vorgabe, ist ein Wert: `Number(i)`, `Text(i)`,
`Boolean(i)` und `Value(i)` lesen von einem Bereich die Zelle in der Zeile oder Spalte der Formel selbst, und `Numbers(i)` und
`Values(i)` lesen ihn ganz. `Values` nimmt auch einen Ausdruck über einen Bereich, `=SPREAD(A1:A9*2)`, Zelle für Zelle
berechnet. `Reference` ist, wo die Zellen sind, und nie, was sie halten.

```csharp
var catalog = FormulaCatalog.Standard
    .With(new FormulaFunction("SPREAD",
        [new FormulaParameter("numbers", Reading: FormulaReading.Values)],
        args =>
        {
            var numbers = args.Numbers(0);
            return SheetValue.FromNumber(numbers.Count == 0 ? 0 : numbers.Max() - numbers.Min());
        }))
    .With(new FormulaFunction("LASTOF",
        [new FormulaParameter("cells")],
        args => args.Reference(0) is { } cells
            ? FormulaOperand.FromReference(new SheetRange(new CellRef(cells.BottomRow, cells.RightCol)))
            : SheetValue.FromError(SheetError.Value)));
```

`=SPREAD(B2:B41)` ist der Abstand zwischen dem größten und dem kleinsten Wert, `=SPREAD(B2:B41*2)` das Doppelte davon, und
`=SUM(LASTOF(C1:E1),10)` liest E1 und folgt ihr. Eine Funktion antwortet einen `SheetValue`, der sich umwandelt, oder einen
Verweis von `FormulaOperand.FromReference`. Eine Funktion, die nicht `Volatile` ist, darf nur Zellen antworten, die eines ihrer
Argumente liest, und eines, das als `Reference` gelesen wird, nennt Zellen, ohne sie zu lesen, zählt also nicht: Nichts
würde eine andere neu berechnen, also hält die Zelle `#REF!`.

Mehrere Parameter, die sich am Ende wiederholen, wiederholen sich zusammen, der Reihe nach, wie die Paare von `SUMIFS`. Ein
Argument wird berechnet, wenn Ihr Delegate es zum ersten Mal liest, und nie, wenn er es nicht liest, also berechnet eine
Funktion, die auswählt, wie `IF`, nur, was sie gewählt hat. Wo eine Formel viele Werte liest, wird ein Aufruf, dessen
Argument für einen Wert viele hält, für jede Stelle berechnet, und dort wird jedes dieser Argumente berechnet. `args.Now` ist der Zeitpunkt des Schritts und `args.NextRandom()`
sind die Würfel des Rechners, für eine Funktion, die Sie als `Volatile: true` erklären.

## In Excels Form gespeichert, in der der Kultur angezeigt

Eine Zelle hält eine Formel in Excels eigener Form: `.` als Dezimaltrenner, `,` zwischen Argumenten, `TRUE` und `FALSE`,
englische Funktionsnamen und Fehlercodes. Der Zelleneditor und die Bearbeitungsleiste zeigen sie in der Form der Kultur,
und eine in dieser Form getippte Formel wird in Excels Form gespeichert:

| die Kultur | getippt und angezeigt | gespeichert |
|---|---|---|
| `en-US` | `=SUM(1.5,2)` | `=SUM(1.5,2)` |
| `pt-BR` | `=MOD(7,5;2)` | `=MOD(7.5,2)` |
| `de-DE` | `=MAX(WAHR;1,5)` | `=MAX(TRUE,1.5)` |
| `en-PT` | `=SUM(1,5;2)` | `=SUM(1.5,2)` |

Der Dezimaltrenner und der Trenner zwischen Argumenten sind die der Kultur selbst (das Listentrennzeichen ihres
`TextInfo`, das mit den übrigen Daten der Kultur im Browser ankommt), und die Wörter für wahr und falsch sind die, die
die Tabelle schon liest. So hält eine Tabelle dieselben Formeln und berechnet dieselben Werte, gleich welche Kultur sie
liest, und ein Wert ändert nie seine Bedeutung, wenn sich die Kultur der Seite ändert.

Wo das Listentrennzeichen einer Kultur ihr eigener Dezimaltrenner ist (.NETs `en-PT` schreibt für beide ein Komma), werden die Argumente durch ein Semikolon getrennt, wie Excel es tut, wo beide kollidieren würden: `=SUM(1,5;2)`. Ändern sich die Wörter der Tabelle für wahr und falsch (die Komponente erhält die Sprache der App, sobald sie gebaut wird), werden alle Formeln neu berechnet, denn eine Formel schreibt einen Booleschen Wert als Text und liest ihn aus Text, in diesen Wörtern.

### Die Namen der Funktionen in der Sprache der Seite

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class FormulaNames" src="src/eQuantic.UI.Sheet.Formulas" -->

Die Funktionen tragen die Namen, die Excel ihnen in brasilianischem Portugiesisch, Spanisch, Französisch und Deutsch gibt, im
Editor der Zelle, in der Bearbeitungsleiste, in der Liste der Namen und im Hinweis zu den Argumenten. Die Zelle behält den
englischen Namen.

| die Sprache der Seite | getippt und angezeigt | gespeichert |
|---|---|---|
| `pt-BR` | `=SOMA(1,5;2)` | `=SUM(1.5,2)` |
| `es-ES` | `=SUMA(1,5;2)` | `=SUM(1.5,2)` |
| `fr-FR` | `=SOMME(1,5;2)` | `=SUM(1.5,2)` |
| `de-DE` | `=WENN(WAHR;1,5;0)` | `=IF(TRUE,1.5,0)` |
| `en-US` und jede andere Sprache | `=SUM(1.5,2)` | `=SUM(1.5,2)` |

- Ein englischer Name wird in jeder Sprache gelesen und in der der Seite angezeigt, also funktioniert eine Formel, die von einer
  englischen Seite kopiert wurde: `=SUM(1;2)`, in pt-BR getippt, wird als `=SOMA(1;2)` angezeigt.
- Die Sprache ist die der Seite (`CurrentUICulture`), und die Trenner sind die ihres Zahlenformats (`CurrentCulture`), so wie
  .NET beide getrennt hält.
- Die eigene Funktion einer App behält den Namen, den Sie ihr gegeben haben, in jeder Sprache. Wo dieser Name der ist, den eine
  Sprache einer Funktion des Katalogs gibt, behält ihn Ihre: Mit einem `SOMA` der App im Katalog wird `=SUM(1,2)` in pt-BR als
  `=SUM(1;2)` angezeigt.
- Was Ihr Code schreibt (`SetCell`), ist Excels eigene Form, englische Namen eingeschlossen, in jeder Sprache: `=SOMA(1,2)`, so
  geschrieben, ist `#NAME?`.
- Die Fehlercodes bleiben englisch, und eine Seite in europäischem Portugiesisch zeigt die englischen Namen.

## Fehler und Zyklen

Ein Fehler ist ein Wert, einer der sieben von Excel (`#NULL!`, `#DIV/0!`, `#VALUE!`, `#REF!`, `#NAME?`, `#NUM!`, `#N/A`),
und er reist durch die Formeln, die ihn lesen.

Eine Zelle, die sich selbst liest, direkt oder über andere, hält 0, wie Excel es zeigt, und die Zellen des Zyklus werden
in diesem Schritt nicht weiter ausgewertet. Der Controller nennt eine davon (`SheetController.Circular`), die Statusleiste
schreibt die Worte der Seite für einen Zirkelbezug mit ihrer Adresse, und die Tabelle kündigt ihn einem Screenreader
einmal an. Zellen nach dem Zyklus rechnen von dieser 0 aus. Gibt man einer Zelle des Zyklus einen Wert, der ihn bricht,
werden sie neu berechnet und die Meldung verschwindet.

Beim Wechsel auf eine Zelle mit einer Formel hört ein Screenreader den Wert, den die Zelle zeigt, wie Excels Sprachausgabe ihn liest, und die Formel selbst steht in der Bearbeitungsleiste.

### Nur was eine Formel liest, bildet einen Zyklus

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class FormulaCycleGroup" src="src/eQuantic.UI.Sheet.Formulas" -->

Eine Formel darf ihre eigene Zelle in einem Zweig nennen, den sie nicht nimmt, wie in Excel: `=IF(C1="",0,B1+1)` in B1 ist 0,
solange C1 leer ist, und nichts wird gemeldet. B1 ist ein Zirkelbezug ab dem Schritt, in dem die Formel sie liest.

## Neuberechnung

Ein Schritt (eine Übernahme, ein Einfügen, ein Ausfüllen, ein Löschen, Strg+Enter, ein Rückgängig, ein Wiederholen, ein
Schreiben der App) berechnet, einmal und nach allem, was jede Zelle liest, nur die Zellen neu, die dem folgen, was er
geändert hat. Das Einfügen von tausend Zahlen unter `=SUM(A1:A1000)` wertet die Summe einmal aus. Ein Bereich wird als
Fläche gehalten, also sind ein Verweis auf `A1:A100000` nicht 100 000 Kanten, und der Durchlauf hat keine Rekursion, also
ist die Tiefe einer Kette keine Grenze: eine Kette von 100 000 Zellen, deren Kopf sich ändert, wird in 35 ms unter .NET
und 274 ms im Browser neu berechnet, und ein Test schlägt bei einem zehnmal langsameren Lauf fehl.

Eine Suche und eine bedingte Summe lesen ihren Bereich von Anfang an, ohne Index nach Wert. Eine Spalte mit `n` davon
über `n` Zeilen liest also `n` × `n` Zellen, wenn die Tabelle lädt und wenn sich eine Zelle des Bereichs ändert. 5 000
`VLOOKUP` (`SVERWEIS`) und 5 000 `SUMIF` (`SUMMEWENN`) über 5 000 Zeilen brauchen 3,1 s unter .NET und 7,4 s im Browser. Bei viel
mehr Zeilen berechnen Sie sie auf dem Server und schreiben jede Formel mit ihrem Wert, wie unten.

Eine Formel, die Ihr Ladecode mit dem Wert schreibt, den er erhält (`SetValue`, das zwischengespeicherte Ergebnis einer
Arbeitsmappe), folgen spätere Änderungen wie einer, die berechnet wurde.

### Die Uhr und die Würfel der Tabelle

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class SheetRecalculation" src="src/eQuantic.UI.Sheet" -->

`TODAY` und `NOW` lesen die Uhr des Dokuments, dieselbe, die auch das Tastenkürzel für das heutige Datum liest, und `RAND` und
`RANDBETWEEN` die Würfel des Rechners. Beides können Sie ersetzen, in einem Test oder in einer Tabelle, die einen vergangenen
Tag zeigen soll:

```csharp
var ledger = new SheetController(calculator: new FormulaCalculator(random: () => 0.5));
ledger.Document.Now = () => new DateTime(2024, 1, 31, 12, 0, 0);
```

## Verweise, die dem Gitter folgen

*Seit **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="public bool MoveRange" src="src/eQuantic.UI.Sheet" -->

Die Verweise einer Formel folgen dem, was mit den Zellen geschieht, die sie nennen, wie die von Excel. Die Engine
schreibt die Formel um, die das Blatt schon hält, und analysiert sie nie erneut, und jede Formel, die sich geändert hat
oder liest, was sich geändert hat, wird einmal neu berechnet.

**Eingefügte und gelöschte Zeilen und Spalten.** Ein Einfügen verschiebt jeden Verweis hinter dem Band um dessen Größe,
verankert oder nicht, und weitet einen Bereich, in den das Band fällt. Ein Löschen holt zurück, was dahinter liegt,
verkleinert einen Bereich, den es kreuzt, und schreibt `#REF!` in den Text eines Verweises, der ganz im Band liegt.

| Vorher | Schritt | Nachher |
|---|---|---|
| `=A5`, `=$A$5`, `=SUM(A2:A10)` | zwei Zeilen bei Zeile 3 eingefügt | `=A7`, `=$A$7`, `=SUM(A2:A12)` |
| `=SUM(A2:A10)` | eine Zeile bei Zeile 2 eingefügt | `=SUM(A3:A11)` |
| `=SUM(A2:A10)` | eine Zeile bei Zeile 11 eingefügt, direkt hinter dem Bereich | `=SUM(A2:A10)` |
| `=A5+1` | Zeile 5 gelöscht | `=#REF!+1`, Wert `#REF!` |
| `=SUM(A2:A10)` | Zeilen 4 und 5 gelöscht | `=SUM(A2:A8)` |
| `=SUM(B2:B3)` | Zeilen 2 bis 3 gelöscht | `=SUM(#REF!)`, Wert `#REF!` |

Eine Formel in einer Zeile, die sich verschiebt, geht mit: `=A5*2` in C5 ist nach dem Einfügen einer Zeile bei Zeile 3
`=A6*2` in C6. Ein Rückgängig gibt Text und Wert jeder Formel exakt zurück. Es stellt sie aus dem her, was der Schritt
aufgezeichnet hat, nie aus dem `#REF!`, das das Löschen schrieb: `=A5+1` ist wieder `=A5+1`, mit dem Wert 5, wenn A5 den
Wert 4 hält.

**Ausfüllen, Strg+Eingabe und ein Einfügen dessen, was das Blatt kopiert hat.** Der Ausfüllgriff, ⌘D, ⌘R, Strg+Eingabe
über einer Auswahl und das Einfügen von Zellen, die das Blatt selbst kopiert hat, schreiben jede Formel mit relativen
Verweisen, die um den Abstand zu ihrer Quelle verschoben sind. Eine verankerte Zeile oder Spalte bleibt, und ein Verweis,
der vor die erste Zeile oder Spalte rutscht, wird `#REF!`. Eine Zeile von Formeln wird nie als Reihe fortgesetzt: der
Griff kopiert sie.

| Quelle | Geschrieben nach | Ergebnis |
|---|---|---|
| B1 `=A1*2` nach unten ausgefüllt | B2, B3 | `=A2*2`, `=A3*2` |
| C1 `=$A$1*A1+A$1+$A1` nach rechts ausgefüllt | D1 | `=$A$1*B1+B$1+$A1` |
| `=A1` über B1:B3 eingegeben, dann Strg+Eingabe | B1, B2, B3 | `=A1`, `=A2`, `=A3` |
| B2 `=A1` kopiert | A1 | `=#REF!` |

**Die Zwischenablage.** Ein Kopieren legt in die Zwischenablage, was die Zellen anzeigen, wie Excel und Sheets: C1 mit
`=A1` und A1 bei 7 legt `7` dorthin. Das Blatt merkt sich auch die kopierten Zellen, sodass ein Einfügen im Blatt deren
Formeln verschoben schreibt (C5 hält `=A5`, nachdem C1 dort eingefügt wurde), während Text aus einer anderen Anwendung
so geschrieben wird, wie er getippt wurde (`=A1`, in C6 eingefügt, bleibt `=A1`). Ein Blatt ohne Rechner kopiert den Text
der Zellen, wie er getippt wurde, da eine Eingabe, die kein Rechner beansprucht, so angezeigt wird, wie sie ist. Ausschneiden und
Einfügen schreibt die gemerkten Formeln unverschoben, bis eine Geste es an ein Verschieben bindet.

Ein Kopieren endet wie Excels Kopiermodus: bei Escape, bei jeder Bearbeitung der Zellen des Blatts (das Ändern der Größe einer Zeile oder Spalte zählt nicht) (eine bestätigte oder abgebrochene Eingabe, ein Leeren, ein Ausfüllen, Strg+Eingabe, das Einfügen anderen Textes, ein Einfügen oder Löschen von Zeilen oder Spalten oder ein Verschieben), bei einem Rückgängig oder Wiederholen und bei einem neuen Kopieren. Solange es lebt, schreiben zwei Einfügungen davon dessen Formeln verschoben, und ein Ausschneiden endet an seinem ersten Einfügen, danach tut ein zweites Einfügen seines Textes nichts, da Excel seine Zwischenablage leert, sobald ein Ausschneiden eingefügt ist (die Zwischenablage der Plattform hält den Text noch, eine andere Anwendung kann ihn also einfügen). Nachdem ein Kopieren endet, ist das Einfügen desselben Textes Text, so wie er getippt wurde.

**Einen Bereich verschieben.** `SheetController.MoveRange(source, to)` verschiebt die Eingaben und Werte eines Bereichs
unverändert und lässt jeden Verweis auf ihn folgen, in einem einzigen Rückgängig-Schritt. Es antwortet `false` bei einem
Ziel außerhalb des Blatts oder gleich der Quelle.

Ein Verschieben überschreibt, was es trifft, wie Excels Ausschneiden und Einfügen. Ein Verweis auf eine einzelne Zelle, die das Verschieben überschreibt, wird `#REF!`, ebenso ein Bereich, dessen Zellen alle überschrieben werden; ein nur teilweise überschriebener Bereich behält seinen Text und summiert, was die Zellen jetzt halten.

Mit D3:D5, G3:G5 und J3:J5, die 1, 2 und 3 halten, `E1` bei `=SUM(D3:D5)`, `F1` bei `=D4`, `H1` bei `=SUM(G3:G5)` und `K1` bei `=SUM(J3:J5)`, A1 nach D4 verschoben, A2 nach G3 und A5:A7 nach J3:

| Zelle | Vorher | Nachher |
|---|---|---|
| `F1` | `=D4` | `=#REF!` |
| `E1` | `=SUM(D3:D5)` | `=SUM(D3:D5)`, eine Ecke oder die Mitte überschrieben, behält den Text |
| `H1` | `=SUM(G3:G5)` | `=SUM(G3:G5)`, ebenso behalten |
| `K1` | `=SUM(J3:J5)` | `=SUM(#REF!)`, alle Zellen überschrieben |

Verweise auf ganze Zeilen und Spalten (eine über ihre Kopfzelle gewählte Spalte, gleich wie groß das Blatt ist) folgen derselben Regel wie Bereiche: `=SUM(A:A)` folgt der verschobenen Spalte A und wird `=SUM(D:D)`; eine ganz überschriebene Spalte wird `#REF!`, eine nur teilweise überschriebene behält ihren Text.

```csharp
// A1 holds 5, B1 holds =A1, C1 holds =A1*2
ledger.MoveRange(new SheetRange(new CellRef(0, 0)), new CellRef(3, 3)); // A1 to D4: B1 holds =D4 and 5
ledger.MoveRange(new SheetRange(new CellRef(0, 2)), new CellRef(4, 2)); // C1 to C5: C5 holds =D4*2 and 10
```

Noch ruft keine Geste es auf: Ausschneiden und Einfügen sowie das Ziehen des Rands daran zu binden, ist eine spätere
Issue im Plan des Blatts ([#986](https://github.com/eQuantic/equantic-ui/issues/986)).

## Eine Formel bearbeiten

*Seit **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="ReferencesOf" src="src/eQuantic.UI.Primitives" -->

Eine Formel, die bearbeitet wird, entsteht mit Hilfe, im Editor der Zelle wie in der Formelleiste, im Browser und in
einem Photon-Fenster. Die App schreibt dafür nichts: Ein Blatt, das mit `new FormulaCalculator()` gebaut wird, hat sie.

**Farbige Verweise.** Jeder Verweis der Formel wird in einem Farbton gezeichnet, und der Bereich, den er nennt, wird auf
dem Gitter im selben Ton umrandet, wie in Excel. Derselbe Bereich behält seinen Ton, welche Anker er auch hat (`A1`
und `$A$1` teilen sich einen), und die Markierungen folgen dem Text beim Tippen, noch bevor die Formel vollständig ist:
`=SUM(A1,` zeichnet `A1` schon. Der Bereich, auf den gerade gezeigt wird (unten), wird gestrichelt umrandet, die übrigen
durchgezogen. Die Töne sind `SheetTheme.References`, und ein Theme, das keine nennt, erhält Töne, die aus seinen
Datenreihen abgeleitet sind: Jeder behält seinen Farbton und wird abgedunkelt oder aufgehellt, bis sein Text gegen die
Zelle 4,5:1 erreicht, im hellen wie im dunklen Modus. Der Platz des Blatts im Theme ist die einzige Stelle, sie zu
ändern:

```csharp
public SheetTheme? Sheet => new()
{
    References = [Colors(Variant.Primary).Base, Colors(Variant.Destructive).Base,
                  Colors(Variant.Success).Base, Colors(Variant.Info).Base],
};
```

**Zeigen-Modus.** Wo ein Operand beginnen darf, also nach `=`, einem Operator, `(` oder dem Listentrennzeichen der
Kultur, schreibt ein Pfeil den Verweis der Nachbarzelle, Umschalt dehnt ihn zu einem Bereich, und Strg (⌘ auf dem Mac)
bringt ihn an den Rand der Daten. Ein Klick schreibt den Verweis einer Zelle, ein Ziehen den eines Bereichs, und die
Kopfzelle einer Spalte oder Zeile schreibt die ganze Spalte (`F:F`) oder Zeile (`3:3`), statt die Eingabe zu
übernehmen. Tippen verlässt den Zeigen-Modus in den Eingabe-Modus, und F2 wechselt in den Bearbeiten-Modus. Wo die
Einfügemarke nicht an einer solchen Stelle steht, tun Pfeil und Klick, was sie immer taten.

**F4.** Sie schaltet den Verweis an der Einfügemarke durch `A1`, `$A$1`, `A$1` und `$A1` und wieder zurück. Ein
getippter Bereich ändert nur das Ende an der Einfügemarke, ein gezeigter Bereich ändert sich ganz, und bei markiertem
Text folgt jeder Verweis dem nächsten Zustand des ersten. Die geänderten Verweise bleiben markiert, und die Änderung ist
ein Schritt des eigenen Rückgängig der Eingabe. Auf dem Mac ist der Befehl ⌘T in einer Photon-App. In einem Browser
gehört ⌘T dem Browser und erreicht die Seite nie, die Taste dort ist also F4 (fn+F4 auf der Tastatur eines Macs). Das
Blatt beansprucht keine von beiden, solange nichts bearbeitet wird.

**Vervollständigung.** Ein Name, der dort getippt wird, wo ein Operand beginnen darf, öffnet eine Liste der Namen des
Katalogs, die damit beginnen, die eigenen registrierten Funktionen einer App eingeschlossen, in der Schreibweise der
Kultur. ↑ und ↓ bewegen sich in der Liste, Tab schreibt den Namen und `(` und öffnet seinen Hinweis, Escape schließt nur
die Liste, und ein Klick auf einen Namen schreibt ihn wie Tab. Die Liste ist eine Listbox, die ein Screenreader hört,
benannt vom Feld, das die Einfügemarke hat. Hat die Formelleiste sie, stehen Liste und Hinweis unter der Leiste, über dem
Gitter.

**Der Argumenthinweis.** Innerhalb eines Aufrufs zeigt ein Hinweis die Parameter der Funktion, den optionalen in eckigen
Klammern und getrennt durch das Listentrennzeichen der Kultur, mit dem Parameter des Arguments markiert, in dem die
Einfügemarke steht. Ein sich wiederholender Parameter erweitert sich, während Argumente getippt werden: Nach
`=SUM(1,2,3,` lautet er `SUM(..., [number4], [number5], ...)`.

Diese Regeln wurden am 2026-12-12 in Excel für das Web gemessen; was es nicht zeigen konnte (die Tasten der Liste selbst,
das Trennzeichen in anderen Kulturen, F4 im Zeigen-Modus gefolgt von einem Pfeil), folgt dem dokumentierten Verhalten von
Excel und ist im Design der Änderung markiert.

## Was als Nächstes kommt

Ein Name, den der Katalog nicht hält, ist `#NAME?`: Matrizen, die über die Nachbarzellen laufen (`FILTER`, `UNIQUE`), werden
nicht berechnet. Mehrere Tabellen, benannte Bereiche, Zahlenformate und die XLSX-Datei sind andere Scheiben des
[Tabellenplans](https://github.com/eQuantic/equantic-ui/blob/main/docs/SPREADSHEET-PLAN.md). Diese Seite deckt die Formeln einer
Tabelle ab.

## Siehe auch

[Components: die Spreadsheet](ListsAndData-de#spreadsheet-das-editierbare-gitter) · [Package Architecture](PackageArchitecture-de) ·
[Localization](Localization-de) · [Upgrading](Upgrading)
