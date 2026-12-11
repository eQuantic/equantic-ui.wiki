# Formeln

> 🌐 Diese Seite auf: [English](Formulas) · [Português](Formulas-pt-BR) · [Español](Formulas-es) · [Français](Formulas-fr) · **Deutsch**

*Seit **0.2.0-preview.81***  <!-- eq:since 0.2.0-preview.81 symbol="class FormulaCalculator" src="src/eQuantic.UI.Sheet.Formulas" -->

Die [Spreadsheet](Components-de#spreadsheet-das-editierbare-gitter) rechnet, wenn die App es verlangt. Die Engine ist ein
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
Divisors (`=MOD(-3,2)` ist 1). Eine Funktion mit unendlicher Antwort ergibt `#NUM!`, und eine negative Null ist 0. Die
Funktionen, die die späteren Stufen bringen (Statistik mit Bedingungen, Daten, Suchen, die Namen in jeder Kultur),
stehen unter [Was als Nächstes kommt](#was-als-nächstes-kommt).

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

## In Excels Form gespeichert, in der der Kultur angezeigt

Eine Zelle hält eine Formel in Excels eigener Form: `.` als Dezimaltrenner, `,` zwischen Argumenten, `TRUE` und `FALSE`,
englische Funktionsnamen und Fehlercodes. Der Zelleneditor und die Bearbeitungsleiste zeigen sie in der Form der Kultur,
und eine in dieser Form getippte Formel wird in Excels Form gespeichert:

| die Kultur | getippt und angezeigt | gespeichert |
|---|---|---|
| `en-US` | `=SUM(1.5,2)` | `=SUM(1.5,2)` |
| `pt-BR` | `=SUM(1,5;2)` | `=SUM(1.5,2)` |
| `de-DE` | `=IF(WAHR;1,5;0)` | `=IF(TRUE,1.5,0)` |
| `en-PT` | `=SUM(1,5;2)` | `=SUM(1.5,2)` |

Der Dezimaltrenner und der Trenner zwischen Argumenten sind die der Kultur selbst (das Listentrennzeichen ihres
`TextInfo`, das mit den übrigen Daten der Kultur im Browser ankommt), und die Wörter für wahr und falsch sind die, die
die Tabelle schon liest. So hält eine Tabelle dieselben Formeln und berechnet dieselben Werte, gleich welche Kultur sie
liest, und ein Wert ändert nie seine Bedeutung, wenn sich die Kultur der Seite ändert. Die Funktionsnamen bleiben
vorerst englisch.

Wo das Listentrennzeichen einer Kultur ihr eigener Dezimaltrenner ist (.NETs `en-PT` schreibt für beide ein Komma), werden die Argumente durch ein Semikolon getrennt, wie Excel es tut, wo beide kollidieren würden: `=SUM(1,5;2)`. Ändern sich die Wörter der Tabelle für wahr und falsch (die Komponente erhält die Sprache der App, sobald sie gebaut wird), werden alle Formeln neu berechnet, denn eine Formel schreibt einen Booleschen Wert als Text und liest ihn aus Text, in diesen Wörtern.

## Fehler und Zyklen

Ein Fehler ist ein Wert, einer der sieben von Excel (`#NULL!`, `#DIV/0!`, `#VALUE!`, `#REF!`, `#NAME?`, `#NUM!`, `#N/A`),
und er reist durch die Formeln, die ihn lesen.

Eine Zelle, die sich selbst liest, direkt oder über andere, hält 0, wie Excel es zeigt, und die Zellen des Zyklus werden
in diesem Schritt nicht weiter ausgewertet. Der Controller nennt eine davon (`SheetController.Circular`), die Statusleiste
schreibt die Worte der Seite für einen Zirkelbezug mit ihrer Adresse, und die Tabelle kündigt ihn einem Screenreader
einmal an. Zellen nach dem Zyklus rechnen von dieser 0 aus. Gibt man einer Zelle des Zyklus einen Wert, der ihn bricht,
werden sie neu berechnet und die Meldung verschwindet.

Beim Wechsel auf eine Zelle mit einer Formel hört ein Screenreader den Wert, den die Zelle zeigt, wie Excels Sprachausgabe ihn liest, und die Formel selbst steht in der Bearbeitungsleiste.

## Neuberechnung

Ein Schritt (eine Übernahme, ein Einfügen, ein Ausfüllen, ein Löschen, Strg+Enter, ein Rückgängig, ein Wiederholen, ein
Schreiben der App) berechnet, einmal und nach allem, was jede Zelle liest, nur die Zellen neu, die dem folgen, was er
geändert hat. Das Einfügen von tausend Zahlen unter `=SUM(A1:A1000)` wertet die Summe einmal aus. Ein Bereich wird als
Fläche gehalten, also sind ein Verweis auf `A1:A100000` nicht 100 000 Kanten, und der Durchlauf hat keine Rekursion, also
ist die Tiefe einer Kette keine Grenze: eine Kette von 100 000 Zellen, deren Kopf sich ändert, wird in 62 ms unter .NET
und 215 ms im Browser neu berechnet, gehalten von Tests, die über 100 ms und 400 ms fehlschlagen.

Eine Formel, die Ihr Ladecode mit dem Wert schreibt, den er erhält (`SetValue`, das zwischengespeicherte Ergebnis einer
Arbeitsmappe), folgen spätere Änderungen wie einer, die berechnet wurde.

## Was als Nächstes kommt

Diese Seite beschreibt die erste Version der Engine. Der Rest von Scheibe 7 des
[Tabellenplans](https://github.com/eQuantic/equantic-ui/blob/main/docs/SPREADSHEET-PLAN.md) folgt in späteren
Versionen, und diese Seite wächst mit jeder:

- **Verweise, die dem Gitter folgen (7c):** Einfügen und Löschen verschieben und verkleinern Verweise, eine gelöschte
  Zelle wird `#REF!`, ein Ausfüllen, ein Kopieren und Strg+Enter verschieben die relativen Verweise und halten die
  verankerten, und ein verschobener Bereich nimmt die Verweise auf ihn mit.
- **Eine Formel bearbeiten (7d):** jeder Verweis im Editor farbig und auf dem Gitter in derselben Farbe umrandet, der
  Zeigemodus, um einen Verweis mit einem Pfeil oder einem Klick zu schreiben, F4 zum Durchschalten der Anker,
  Vervollständigung von Funktionsnamen und ein Hinweis auf das Argument, in dem der Cursor steht.
- **Mehr Funktionen (7e und 7f):** Statistik, Logik und Text mit Bedingungen (`SUMIFS`, `COUNTIF`, `TEXTJOIN`), dann
  Daten, Suchen und Verweise (`VLOOKUP`, `EDATE`, `OFFSET`). Bis dahin ist ein Name, den der Katalog nicht hält,
  `#NAME?`, und die `DATE`-Funktionen gehören dazu.
- **Namen in der Kultur (7g):** `=SOMA(1,5;2)` in pt-BR, gespeichert als `=SUM(1.5,2)`.

Mehrere Tabellen, benannte Bereiche, Zahlenformate und die XLSX-Datei sind andere Scheiben; die Formeln einer Tabelle
sind das, was diese Seite abdeckt.

## Siehe auch

[Components: die Spreadsheet](Components-de#spreadsheet-das-editierbare-gitter) · [Package Architecture](PackageArchitecture-de) ·
[Localization](Localization-de) · [Upgrading](Upgrading)
