# Formulas

> 🌐 This page in: **English** · [Português](Formulas-pt-BR) · [Español](Formulas-es) · [Français](Formulas-fr) · [Deutsch](Formulas-de)

*Since **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="class FormulaCalculator" src="src/eQuantic.UI.Sheet.Formulas" -->

The [Spreadsheet](ListsAndData#spreadsheet-the-editable-grid) calculates when an app asks it to. The engine is a
package of its own, `eQuantic.UI.Sheet.Formulas`, so an app that does not calculate pays nothing for it, in its
bundle or in its build. Without it, `=1+1` is the text that was typed. All of it is C#: the same engine runs as
.NET on Photon and, compiled with your app, in the browser.

## Opting in

Two steps, and nothing else: no property, no item, no script.

```xml
<PackageReference Include="eQuantic.UI.Sheet.Formulas" />
```

```csharp
using eQuantic.UI.Sheet;
using eQuantic.UI.Sheet.Formulas;

var ledger = new SheetController(rows: 100_000, cols: 100, calculator: new FormulaCalculator());
```

Typing `=1+1` into A1 now shows `2`, in the browser and in a Photon window. The calculator belongs to the
controller, so one page can hold a sheet that calculates beside one that must not (a grid of product codes that
begin with `=`): the second is built without a calculator.

On the web the package is a *source library* (see [Package Architecture](PackageArchitecture#a-source-library-a-package-of-write-once-c)): your
build compiles what your pages reach of it into modules of your own bundle, and the served `runtime.js` is the
same with the package and without it.

## What a formula says

An input that starts with `=` is read by Excel's grammar:

- references `A1`, `$A$1`, `A$1` and `$A1`; ranges `A1:B2` with each end anchored on its own; whole columns `A:C`
  and whole rows `1:3`. A column past `XFD` or a row past 1 048 576 is not a reference, so `=XFE1` is `#NAME?`;
- numbers (`1.5`, `.5`, `1E3`), text in double quotes with `""` for a quote, `TRUE` and `FALSE`, and the seven
  error codes;
- function calls, with a missing argument allowed (`=IF(A1,,2)`), and parentheses;
- the operators, highest precedence first: `:`, the intersection (a space), unary `-` and `+`, `%`, `^`, `*` and
  `/`, `+` and `-`, `&`, then the comparisons `=`, `<>`, `<`, `>`, `<=` and `>=`. Each is left-associative, as in
  Excel, so `=-2^2` is 4 and `=2^3^2` is 64.

A formula is read once, when it is written. A committed formula has its references and names upper-cased and a
range's ends ordered: `=sum(b2:a1)` is kept as `=SUM(A1:B2)`. A typed formula that does not parse is not committed:
the entry stays open, marked invalid with the page's words for why, until it is corrected or Escape cancels it.
Written by your own loading code (`SetCell`), it holds `#NAME?`. A formula is limited to Excel's 8 192 characters and
64 levels of nesting.

### Values

A formula's value is what Excel computes for it.

- Arithmetic is on numbers. A result that is not a finite number is `#NUM!`, and a division by zero `#DIV/0!`.
- Text the culture reads as a number or a date counts as that number in arithmetic (`="1"+1` is 2); other text is
  `#VALUE!`. `TRUE` is 1 and `FALSE` is 0. An empty cell is 0, or empty text where text is expected.
- Text is compared without regard to case, and across kinds numbers come before text, text before `FALSE` and
  `FALSE` before `TRUE`.
- The first error an operand or an argument holds is the result. Errors travel as values, never as exceptions.
- A date plus or minus a number is a date, and a date minus a date is a number. An unknown function or name is
  `#NAME?`.
- A value is shown as Excel's General format writes it, in the culture: `=0.1+0.2` shows `0,3` in pt-BR.

## The first tier

`FormulaCatalog.Standard` holds 42 functions:

| category | functions |
|---|---|
| Math | `SUM`, `PRODUCT`, `ABS`, `ROUND`, `ROUNDUP`, `ROUNDDOWN`, `INT`, `TRUNC`, `MOD`, `POWER`, `SQRT`, `SIGN`, `PI` |
| Statistics | `AVERAGE`, `COUNT`, `COUNTA`, `COUNTBLANK`, `MIN`, `MAX` |
| Logic | `IF`, `AND`, `OR`, `NOT`, `IFERROR`, `IFNA`, `TRUE`, `FALSE` |
| Text | `LEN`, `LEFT`, `RIGHT`, `MID`, `UPPER`, `LOWER`, `TRIM`, `CONCAT`, `CONCATENATE` |
| Information | `ISBLANK`, `ISNUMBER`, `ISTEXT`, `ISERROR`, `ISNA`, `NA` |

`ROUND`, `ROUNDUP`, `ROUNDDOWN` and `TRUNC` round the number as Excel shows it, its fifteen significant digits, so
`=ROUND(2.675,2)` is 2.68 and `=ROUND(1.005,2)` is 1.01. `MOD` takes the divisor's sign (`=MOD(-3,2)` is 1). A
function whose answer is infinite gives `#NUM!`, and a negative zero is 0. Statistics with conditions, dates and lookups
are in [the other tiers](#the-other-tiers).

## The other tiers

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class SumIfsFunction" src="src/eQuantic.UI.Sheet.Formulas" -->

`FormulaCatalog.Standard` holds 113 functions: the 42 of the first tier and these 71. An app writes nothing for them.

| group | functions |
|---|---|
| Conditions | `SUMIF`, `SUMIFS`, `COUNTIF`, `COUNTIFS`, `AVERAGEIF`, `AVERAGEIFS`, `MAXIFS`, `MINIFS` |
| Statistics | `MEDIAN`, `MODE.SNGL`, `STDEV.S`, `STDEV.P`, `VAR.S`, `VAR.P`, `LARGE`, `SMALL`, `RANK.EQ` |
| Math | `SUMPRODUCT`, `CEILING.MATH`, `FLOOR.MATH`, `EXP`, `LN`, `LOG`, `LOG10`, `RAND`, `RANDBETWEEN` |
| Logic | `IFS`, `SWITCH`, `XOR` |
| Text | `FIND`, `SEARCH`, `SUBSTITUTE`, `REPLACE`, `REPT`, `EXACT`, `VALUE`, `TEXTJOIN`, `PROPER` |
| Dates | `DATE`, `TIME`, `YEAR`, `MONTH`, `DAY`, `HOUR`, `MINUTE`, `SECOND`, `TODAY`, `NOW`, `WEEKDAY`, `WEEKNUM`, `EDATE`, `EOMONTH`, `DATEDIF`, `DAYS`, `NETWORKDAYS`, `WORKDAY`, `DATEVALUE`, `TIMEVALUE` |
| Lookup and reference | `VLOOKUP`, `HLOOKUP`, `XLOOKUP`, `MATCH`, `XMATCH`, `INDEX`, `CHOOSE`, `ROW`, `COLUMN`, `ROWS`, `COLUMNS`, `OFFSET`, `INDIRECT` |

Each answers what Excel answers. A workbook that Excel for the web calculated and saved is a fixture of the engine's
tests, and the few rows where the engine differs are listed there with the reason.

**Conditions.** A criterion is written as in Excel: a value (`"pending"`, `10`), a comparison (`">=10"`, `"<>"&A1`) or a
pattern, where `?` is one character, `*` any run of them and `~` takes the character after it as it is. Text is compared without
regard to case.

**Dates.** A date is Excel's serial, the days since the start of 1900, so `=DATE(2024,1,31)+1` is the next day and
`=DATE(2024,3,1)-DATE(2024,1,31)` is 30. Excel counts a 29 February 1900 that never was, and so does the sheet, which
keeps every serial equal to the workbook's. A date before 1900 is text, as it is in Excel.

**Dice and the clock.** `TODAY`, `NOW`, `RAND`, `RANDBETWEEN`, `OFFSET` and `INDIRECT` are volatile: every step
recalculates the cells that call them, and what follows those cells. The time is read once a step, so two cells holding
`=NOW()` always agree.

**Lookups and references.** `OFFSET`, `INDEX` and `INDIRECT` answer a reference, so a range may end in one:
`=SUM(C1:INDEX(C1:F1,3))` adds three cells. `INDIRECT` reads its text in Excel's own form, in every language. A cell that
computes the reference it reads waits, inside a step, for the cells of that reference, so no cell ever holds a value
computed from one the same step changed afterwards.

**Many values at once.** Where a function reads many values, an operator or a function of one value over a range is
computed for each cell of it, with nothing to confirm by a special key:

| With A1:A3 at `a`, `b`, `a` and B1:B3 at 1, 2, 3 | holds |
|---|---|
| `=SUMPRODUCT((A1:A3="a")*B1:B3)` | 4 |
| `=SUM((A1:A3="a")*B1:B3)` | 4 |
| `=SUMPRODUCT(1/COUNTIF(A1:A3,A1:A3))`, how many different values | 2 |

Nothing spills: a formula writes its own cell and no other. Anywhere else a range stands for the cell of it on the
formula's own row or column, so `=LEN(A1:A3)` in D2 is the length of A2.

**Limits.** A text longer than the 32 767 characters a cell holds is cut there by `&` and `CONCATENATE`, and is `#VALUE!` from
every other function. A date a formula takes past 31 December 9999, or before the calendar's first day, is shown as `####`, as in Excel. An argument computed
cell by cell over more than 4 194 304 cells is `#NUM!`, the cells counted up to the last row and column that hold something, so a
whole column costs what it holds. `EXP`, `LN`, `LOG`, `LOG10` and `^` are the platform's own arithmetic, so the last digit of one
can differ between the server and a browser.

## An app's own function

A function is a name, its parameters and a delegate from its arguments to a value. Add it to the catalogue and
give the catalogue to the calculator:

```csharp
var catalog = FormulaCatalog.Standard.With(new FormulaFunction(
    "COMMISSION",
    [new FormulaParameter("amount")],
    args => SheetValue.FromNumber(args.Number(0) * 0.05)));

var ledger = new SheetController(calculator: new FormulaCalculator(catalog));
```

`=COMMISSION(200)` is now 10, in the browser and on Photon alike, and `=COMMISSION("x")` is `#VALUE!`. The catalogue is
immutable: `With` answers a new one, `Without(name)` answers one without a function, and `With` throws an
`ArgumentException` naming a function that already exists. A function's category is `Custom` unless you say
otherwise, and `Volatile: true` recalculates it in every step.

A delegate that throws makes the cell `#VALUE!`, as a user-defined function that fails does in Excel. The rest of the step is still computed, and the edit can be undone. A function whose name is also a cell of Excel's grid, such as `TAX2026` or Excel's `LOG10`, is called when a parenthesis follows its name directly, as Excel reads it.

`FormulaArguments` reads each argument as `Number(i)`, `Text(i)`, `Boolean(i)` or `Value(i)`, and a range as
`Numbers(i)` or `Values(i)`, flattened. The first error an argument holds is the function's result without your
delegate reading it. Your delegate is write-once C#, so it must stay inside what the browser can run
([Supported C# Features](SupportedFeatures)).

### A function over ranges, or one that answers a reference

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="enum FormulaReading" src="src/eQuantic.UI.Sheet.Formulas" -->

A parameter says how its argument is read. `FormulaReading.Value`, the default, is one value: `Number(i)`, `Text(i)`,
`Boolean(i)` and `Value(i)` read of a range the cell on the formula's own row or column, and `Numbers(i)` and `Values(i)`
read it whole. `Values` takes an expression over a range too, `=SPREAD(A1:A9*2)`, computed cell by cell. `Reference` is
where the cells are and never what they hold.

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

`=SPREAD(B2:B41)` is the distance between the largest and the smallest, `=SPREAD(B2:B41*2)` twice that, and
`=SUM(LASTOF(C1:E1),10)` reads E1 and follows it. A function answers a `SheetValue`, which converts, or a reference from
`FormulaOperand.FromReference`. A function that is not `Volatile` may only answer cells one of its arguments reads, and
one read as a `Reference` names cells without reading them, so it does not count: nothing would recalculate any other, so
the cell holds `#REF!`.

Several parameters that repeat at the end repeat together, in turn, as the pairs of `SUMIFS` do. An argument is evaluated
when your delegate first reads it, and never when it does not, so a function that chooses, as `IF` does, computes only
what it chose. Where a formula reads many values, a call whose one-value argument holds many is computed for each place,
and there every such argument is evaluated. `args.Now` is the step's moment and `args.NextRandom()` the calculator's dice, for a function you declare
`Volatile: true`.

## Stored in Excel's form, shown in the culture's

A cell holds a formula in Excel's own form: `.` as the decimal separator, `,` between arguments, `TRUE` and `FALSE`,
English function names and error codes. The cell editor and the formula bar show it in the culture's form, and a
formula typed in that form is stored in Excel's:

| the culture | typed and shown | stored |
|---|---|---|
| `en-US` | `=SUM(1.5,2)` | `=SUM(1.5,2)` |
| `pt-BR` | `=MOD(7,5;2)` | `=MOD(7.5,2)` |
| `de-DE` | `=MAX(WAHR;1,5)` | `=MAX(TRUE,1.5)` |
| `en-PT` | `=SUM(1,5;2)` | `=SUM(1.5,2)` |

The decimal separator and the separator between arguments are the culture's own (the list separator of its
`TextInfo`, which crosses to the browser with the rest of the culture's data), and the words for true and false are
the ones the sheet already reads. So a sheet holds the same formulas and computes the same values whatever culture
reads it, and a value never changes meaning when the page's culture does.

Where a culture's list separator is its own decimal separator (.NET's `en-PT` writes a comma for both), the arguments are separated by a semicolon, as Excel does where the two would collide: `=SUM(1,5;2)`. When the sheet's words for true and false change (the component hands the app's language once it builds), every formula is recalculated, since a formula writes a boolean as text, and reads one from text, in those words.

### The functions' names in the page's language

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class FormulaNames" src="src/eQuantic.UI.Sheet.Formulas" -->

The functions are named as Excel names them in Brazilian Portuguese, Spanish, French and German, in the cell's editor, in
the formula bar, in the list of names and in the argument hint. The cell keeps the English name.

| the page's language | typed and shown | stored |
|---|---|---|
| `pt-BR` | `=SOMA(1,5;2)` | `=SUM(1.5,2)` |
| `es-ES` | `=SUMA(1,5;2)` | `=SUM(1.5,2)` |
| `fr-FR` | `=SOMME(1,5;2)` | `=SUM(1.5,2)` |
| `de-DE` | `=WENN(WAHR;1,5;0)` | `=IF(TRUE,1.5,0)` |
| `en-US`, and every other language | `=SUM(1.5,2)` | `=SUM(1.5,2)` |

- An English name is read in every language and shown in the page's, so a formula copied from a page in English works:
  `=SUM(1;2)` typed in pt-BR is shown as `=SOMA(1;2)`.
- The language is the page's (`CurrentUICulture`), and the separators are its number format's (`CurrentCulture`), as
  .NET keeps them apart.
- An app's own function keeps the name you gave it, in every language. Where that name is what a language calls a
  built-in, yours keeps it: with an app's `SOMA` in the catalogue, `=SUM(1,2)` is shown as `=SUM(1;2)` in pt-BR.
- What your code writes (`SetCell`) is Excel's own form, English names included, in every language: `=SOMA(1,2)` written
  that way is `#NAME?`.
- The error codes stay in English, and a page in European Portuguese shows the English names.

## Errors and cycles

An error is a value, one of Excel's seven (`#NULL!`, `#DIV/0!`, `#VALUE!`, `#REF!`, `#NAME?`, `#NUM!`, `#N/A`), and it
travels through the formulas that read it.

A cell that reads itself, directly or through others, holds 0, as Excel shows it, and the cells of the cycle are
evaluated no further in that step. The controller names one of them (`SheetController.Circular`), the status bar
writes the page's words for a circular reference with its address, and the sheet announces it once to a screen
reader. Cells after the cycle compute from that 0. Giving a cell of the cycle a value that breaks it recalculates
them and clears the report.

Moving onto a cell that holds a formula, a screen reader hears the value the cell shows, as Excel's narrator reads it, and the formula itself is in the formula bar.

### Only what a formula reads makes a cycle

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class FormulaCycleGroup" src="src/eQuantic.UI.Sheet.Formulas" -->

A formula may name its own cell in a branch it does not take, as it may in Excel: `=IF(C1="",0,B1+1)` in B1 is 0 while C1
is empty, and nothing is reported. B1 is a circular reference from the step in which the formula reads it.

## Recalculation

A step (a commit, a paste, a fill, a clear, Ctrl+Enter, an undo, a redo, an app's write) recalculates, once and after
everything each cell reads, only the cells that follow what it changed. A paste of a thousand numbers under
`=SUM(A1:A1000)` evaluates the sum once. A range is held as an area, so a reference to `A1:A100000` is not 100 000
edges, and the walk has no recursion, so the depth of a chain is no limit: a chain of 100 000 cells whose head changes
recalculates in 35 ms in .NET and 274 ms in the browser, and a test fails on a run ten times slower than those.

A lookup and a conditional sum read their range from its start, with no index by value, so a column of `n` of them over
`n` rows reads `n` × `n` cells, when the sheet loads and when a cell of the range changes. 5 000 `VLOOKUP` and 5 000
`SUMIF` over 5 000 rows take 3.1 s in .NET and 7.4 s in the browser. Over many more rows, compute them on the server and
write each formula with its value, as below.

A formula your loading code writes with the value it is given (`SetValue`, a workbook's cached result) is followed
by later changes as one that was computed.

### The sheet's clock and dice

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class SheetRecalculation" src="src/eQuantic.UI.Sheet" -->

`TODAY` and `NOW` read the document's clock, the same one the chord that types today's date reads, and `RAND` and
`RANDBETWEEN` the calculator's dice. Both are yours to replace, in a test or in a sheet that must show a past day:

```csharp
var ledger = new SheetController(calculator: new FormulaCalculator(random: () => 0.5));
ledger.Document.Now = () => new DateTime(2024, 1, 31, 12, 0, 0);
```

## References that follow the grid

*Since **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="public bool MoveRange" src="src/eQuantic.UI.Sheet" -->

A formula's references follow what happens to the cells they name, as Excel's do. The engine rewrites the formula the
sheet already holds and never parses it again, and every formula that changed, or that reads what changed, is
recalculated once.

**Inserted and deleted rows and columns.** An insert moves every reference past the band by its size, anchored or not,
and widens a range the band falls inside. A delete moves what lies past it back, shrinks a range that crosses it and
writes `#REF!` into the text of a reference wholly inside the band.

| Before | Step | After |
|---|---|---|
| `=A5`, `=$A$5`, `=SUM(A2:A10)` | two rows inserted at row 3 | `=A7`, `=$A$7`, `=SUM(A2:A12)` |
| `=SUM(A2:A10)` | a row inserted at row 2 | `=SUM(A3:A11)` |
| `=SUM(A2:A10)` | a row inserted at row 11, just after the range | `=SUM(A2:A10)` |
| `=A5+1` | row 5 deleted | `=#REF!+1`, value `#REF!` |
| `=SUM(A2:A10)` | rows 4 and 5 deleted | `=SUM(A2:A8)` |
| `=SUM(B2:B3)` | rows 2 to 3 deleted | `=SUM(#REF!)`, value `#REF!` |

A formula in a row that moves goes with it: `=A5*2` in C5 is `=A6*2` in C6 after a row is inserted at row 3. An undo
gives each formula's text and value back exactly. It restores them from what the step recorded, never from the
`#REF!` the delete wrote, so `=A5+1` is `=A5+1` again, with the value 5 when A5 holds 4.

**Fills, Ctrl+Enter and a paste of what the sheet copied.** The fill handle, ⌘D, ⌘R, Ctrl+Enter over a selection and a
paste of cells the sheet itself copied write each formula with its relative references moved by the distance from its
source. An anchored row or column is held, and a reference moved before the first row or column becomes `#REF!`. A
line of formulas is never continued as a series: the handle copies them.

| Source | Written at | Result |
|---|---|---|
| B1 `=A1*2` filled down | B2, B3 | `=A2*2`, `=A3*2` |
| C1 `=$A$1*A1+A$1+$A1` filled right | D1 | `=$A$1*B1+B$1+$A1` |
| `=A1` typed over B1:B3, then Ctrl+Enter | B1, B2, B3 | `=A1`, `=A2`, `=A3` |
| B2 `=A1` copied | A1 | `=#REF!` |

**The clipboard.** A copy puts on the clipboard what the cells show, as Excel and Sheets do: C1 holding `=A1` with A1
at 7 puts `7` there. The sheet also remembers the cells it copied, so a paste inside the sheet writes their formulas
moved (C5 holds `=A5` after C1 is pasted there), while text from another application is written as typed (`=A1`
pasted into C6 stays `=A1`). A sheet with no calculator copies its cells' text as typed, since an input no calculator
claims shows as it is. A cut and paste writes the remembered formulas unmoved until a gesture binds it to a move.

A copy ends as Excel's copy mode does: at Escape, at any edit of the sheet's cells (a resize of a row or a column is not one) (an entry committed or cancelled, a clear, a fill, Ctrl+Enter, a paste of other text, an insert, a delete or a move), at an undo or a redo, and at a new copy. While it lives, two pastes of it both write its formulas moved, and a cut ends at its first paste, after which a second paste of its text does nothing, as Excel empties its clipboard once a cut is pasted (the platform clipboard still holds the text, so another application can paste it). After a copy ends, a paste of the same text is text as typed.

**Moving a range.** `SheetController.MoveRange(source, to)` moves a range's inputs and values unchanged and makes every
reference into it follow, as one undo step. It answers `false` for a destination off the sheet or equal to the source.

A move overwrites what it lands on, as Excel's cut and paste does. A reference to a single cell the move overwrites becomes `#REF!`, and so does a range every cell of which is overwritten; a range overwritten only in part keeps its text and sums what the cells hold now.

With D3:D5, G3:G5 and J3:J5 holding 1, 2 and 3, `E1` at `=SUM(D3:D5)`, `F1` at `=D4`, `H1` at `=SUM(G3:G5)` and `K1` at `=SUM(J3:J5)`, A1 moved to D4, A2 to G3 and A5:A7 to J3:

| Cell | Before | After |
|---|---|---|
| `F1` | `=D4` | `=#REF!` |
| `E1` | `=SUM(D3:D5)` | `=SUM(D3:D5)`, a corner or the middle overwritten, it keeps its text |
| `H1` | `=SUM(G3:G5)` | `=SUM(G3:G5)`, kept the same way |
| `K1` | `=SUM(J3:J5)` | `=SUM(#REF!)`, every cell overwritten |

Whole-row and whole-column references (a column selected by its header, whatever the sheet's size) follow the same rule as ranges: `=SUM(A:A)` follows a moved column A to `=SUM(D:D)`; a whole column wholly overwritten becomes `#REF!`, and one overwritten in part keeps its text.

```csharp
// A1 holds 5, B1 holds =A1, C1 holds =A1*2
ledger.MoveRange(new SheetRange(new CellRef(0, 0)), new CellRef(3, 3)); // A1 to D4: B1 holds =D4 and 5
ledger.MoveRange(new SheetRange(new CellRef(0, 2)), new CellRef(4, 2)); // C1 to C5: C5 holds =D4*2 and 10
```

No gesture calls it yet: binding cut-and-paste and the border drag to it is a later issue of the spreadsheet's plan
([#986](https://github.com/eQuantic/equantic-ui/issues/986)).

## Editing a formula

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="ReferencesOf" src="src/eQuantic.UI.Primitives" -->

A formula being edited is written with help, in the cell's editor and in the formula bar alike, in the browser and in
a Photon window. An app writes nothing for it: a sheet built with `new FormulaCalculator()` has it.

**Coloured references.** Each reference of the formula is drawn in a tone, and the range it names is outlined on the
grid in the same tone, as Excel does. The same range keeps its tone whatever its anchors (`A1` and `$A$1` share one),
and the marks follow the text as it is typed, before the formula is whole: `=SUM(A1,` already draws `A1`. The range
being pointed (below) is outlined dashed, the others solid. The tones are `SheetTheme.References`, and a theme that
names none gets tones derived from its data series: each keeps its hue and is darkened or lightened until its text
reads at 4.5:1 against the cell, in light and dark mode. The sheet's slot is the one place to change them:

```csharp
public SheetTheme? Sheet => new()
{
    References = [Colors(Variant.Primary).Base, Colors(Variant.Destructive).Base,
                  Colors(Variant.Success).Base, Colors(Variant.Info).Base],
};
```

**Point mode.** Where an operand may start, which is after `=`, an operator, `(` or the culture's list separator, an
arrow writes the reference of the neighbouring cell, Shift stretches it to a range, and Ctrl (⌘ on a Mac) moves it to
the edge of the data. A click writes a cell's reference, a drag a range's, and a column's or a row's header the whole
column (`F:F`) or row (`3:3`), instead of committing the entry. Typing leaves Point mode for Enter mode, and F2 switches
it to Edit mode. Where the caret is not at such a place, an arrow and a click do what they always did.

**F4.** It cycles the reference at the caret through `A1`, `$A$1`, `A$1` and `$A1`, and back. A typed range changes only
the end at the caret, a range being pointed changes whole, and with text selected every reference in it follows the
first one's next state. The references changed stay selected, and the change is one step of the entry's own undo. On a
Mac the chord is ⌘T in a Photon app. In a browser ⌘T belongs to the browser and never reaches the page, so the key
there is F4 (fn+F4 on a Mac's keyboard). The sheet claims neither while nothing is being edited.

**Completion.** A name typed where an operand may start opens a list of the catalogue's names that begin with it, an
app's own registered functions included, in the culture's spelling. ↑ and ↓ move in the list, Tab writes the name and
`(` and opens its hint, Escape closes only the list, and a click on a name writes it as Tab does. The list is a
listbox a screen reader hears, named by the field that has the caret. When the formula bar has it, the list and the
hint stand under the bar, over the grid.

**The argument hint.** Inside a call, a hint shows the function's parameters, an optional one in brackets and
separated by the culture's list separator, with the one the caret is in marked. A repeating parameter expands as
arguments are typed: after `=SUM(1,2,3,` it reads `SUM(..., [number4], [number5], ...)`.

These rules were measured in Excel for the web on 2026-12-12; what that could not show (the list's own keys, the
separator in other cultures, F4 in Point mode followed by an arrow) follows Excel's documented behaviour and is marked
in the change's design.

## What comes next

A name the catalogue does not hold is `#NAME?`: arrays that spill over their neighbours (`FILTER`, `UNIQUE`) are not
computed. Several sheets, named ranges, number formats and the XLSX file are other slices of the
[spreadsheet's plan](https://github.com/eQuantic/equantic-ui/blob/main/docs/SPREADSHEET-PLAN.md). This page covers the
formulas of one sheet.

## Related

[Components: the Spreadsheet](ListsAndData#spreadsheet-the-editable-grid) · [Package Architecture](PackageArchitecture) ·
[Localization](Localization) · [Upgrading](Upgrading)
