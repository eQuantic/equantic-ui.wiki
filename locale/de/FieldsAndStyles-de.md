# Felder und Stile

> 🌐 Diese Seite auf: [English](FieldsAndStyles) · [Português](FieldsAndStyles-pt-BR) · [Español](FieldsAndStyles-es) · [Français](FieldsAndStyles-fr) · **Deutsch**

Ein Feld für jede Art von Wert, die ein Formular verlangt, und wie eine Komponente einen eigenen
Stil der App und einen Builder für die Teile nimmt, die sie wiederholt. Der Katalog der Komponenten
steht unter [Komponenten](Components-de).

## Typisierte Werte: ein Feld für jede Art von Wert

Ein Wert, der einen Typ hat, wird nie in ein freies Textfeld getippt. Das Feld sagt, was es annimmt,
und jedes Ziel gibt der Person die Tastatur, das automatische Ausfüllen und das Lesen, das diese Art
braucht.

### Ein Textfeld nimmt jede Einstellung als Argument

*Seit **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="bool selectOnFocus = false" src="src/eQuantic.UI.Primitives" -->

`TextEntry`, `TextInput`, `NumberInput` und `MoneyInput` nehmen jede Einstellung als Argument, wie ihre
Konstruktoren, also ist ein Feld ein Aufruf und nie ein Initialisierer:

```csharp
TextEntry(name, Rename, label: "Name", onSubmit: Commit, autofocus: true, selectOnFocus: true)
TextInput(email, SetEmail, "Email", disabled: saving, onFocusChanged: Check)
NumberInput(quantity, SetQuantity, "Quantity", disabled: saving)
```

### Ein Texteingabefeld sagt, welche Art von Wert es annimmt

*Seit **0.2.0-preview.70***  <!-- eq:since 0.2.0-preview.70 symbol="enum TextEntryKind" src="src/eQuantic.UI.Primitives" -->

`TextEntry.Kind` und das `kind:` von `TextInput` und `FormInput` ist ein `TextEntryKind`: `Text` (der
Standard), `Email`, `Phone`, `Url`, `Number`, `Decimal`, `SignedNumber` oder `SignedDecimal`.

```csharp
TextInput(email, v => SetState(() => email = v), "E-Mail", kind: TextEntryKind.Email)
new FormInput(form, "phone", "Telefon", kind: TextEntryKind.Phone)
```

| Art | Web | iOS | Android |
|---|---|---|---|
| `Email` | `inputmode="email"`, `autocomplete="email"` | Tastatur und Inhaltstyp `EmailAddress` | `TextVariationEmailAddress` |
| `Phone` | `type="tel"`, `autocomplete="tel"` | `PhonePad`, `TelephoneNumber` | `ClassPhone` |
| `Url` | `inputmode="url"`, `autocomplete="url"` | Tastatur und Inhaltstyp `Url` | `TextVariationUri` |
| `Number` | `inputmode="numeric"` | `NumberPad` | `ClassNumber` |
| `Decimal` | `inputmode="decimal"` | `DecimalPad` | `ClassNumber` mit `NumberFlagDecimal` |
| `SignedNumber` | `inputmode="text"` | `NumbersAndPunctuation` | `ClassNumber` mit `NumberFlagSigned` |
| `SignedDecimal` | `inputmode="text"` | `NumbersAndPunctuation` | `ClassNumber` mit `NumberFlagSigned` und `NumberFlagDecimal` |

Ein Wert ist keine Prosa: Jede Art außer `Text` schaltet Rechtschreibprüfung, Autokorrektur und
automatische Großschreibung ab. Das Web nimmt nie `type="email"` oder `type="number"`: Beide
verweigern die Auswahl-API, mit der die Laufzeit den Cursor eines automatisch fokussierten Feldes
setzt, und ein Zahlenfeld schreibt nur den invarianten Punkt. Ein verdecktes Feld behält die Tastatur
seiner Art (eine PIN ist eine `Number`, die verbirgt, was getippt wird), und ein mehrzeiliges Feld ist
Prosa, welche Art es auch hat. Das automatische Ausfüllen, das eine Art nicht mitbringt, ein Name oder
eine Postleitzahl, ist [#1762](https://github.com/eQuantic/equantic-ui/issues/1762).

### Eine Zahl, die unter null liegen kann

*Seit **0.2.0-preview.78***  <!-- eq:since 0.2.0-preview.78 symbol="SignedDecimal = 7" src="src/eQuantic.UI.Primitives" -->

Die Ziffern- und die Dezimaltastatur eines Telefons haben kein Minus, also kann ein iPhone eine
`Number` oder ein `Decimal` nicht unter null eingeben. Ein Feld, dessen Zahl negativ sein kann, eine
Korrektur, ein Saldo, eine Temperatur, ein Zinssatz, der unter null gefallen ist, nimmt ein
Vorzeichen: `SignedNumber` für eine ganze Zahl und `SignedDecimal` für eine mit Nachkommastellen,
Flutters `TextInputType.numberWithOptions(signed: true)`.

```csharp
TextInput(rate, v => SetState(() => rate = v), "Euribor (%)", kind: TextEntryKind.SignedDecimal)
```

iOS öffnet seine Tastatur für Ziffern und Satzzeichen, die die Ziffern, das Minus und beide
Dezimaltrennzeichen hat, wie es Flutters Embedder tut, und Android fügt seinen Ziffern das Vorzeichen
hinzu. Im Web öffnet kein `inputmode` auf einem iPhone eine Zifferntastatur mit Minus, also verlangt
das Feld die Texttastatur, deren Ziffernseite das Minus und die Trennzeichen hat, auf iOS wie auf
Android. `MoneyInput` und `NumberInput` nehmen die Art mit Vorzeichen von selbst, außer ihr `min` ist
null oder mehr: ohne `min` nehmen sie einen negativen Wert, also sagt ein Feld, das nie negativ ist,
`min: 0`.

### Ein Präfix und ein Suffix neben dem Text

`TextInput` und `FormInput` nehmen ein `prefix` und ein `suffix`, im Kasten des Feldes vor und nach
dem Text gezeichnet, in der gedämpften Farbe, wie Flutters `InputDecoration.prefixText` und
`suffixText`. Neben einem Titel werden sie dort gelesen, wo sie stehen, nach dem Titel und vor der Eingabe. Nach einem `semanticLabel`
folgen sie ihm in Klammern: Ein Feld, das sein `semanticLabel` `Gewicht` nennt, mit dem Suffix `g`, wird als
`Gewicht (g)` angesagt.

### Geld: `MoneyInput` und `Currency`

*Seit **0.2.0-preview.70***  <!-- eq:since 0.2.0-preview.70 symbol="class MoneyInput" src="src/eQuantic.UI.Components" -->

Ein Geldbetrag ist eine ganze Zahl der kleineren Einheiten der Währung, ein `long`: Cent für den Euro.
`MoneyInput` nimmt einen solchen und eine `Currency`, mit ISO-Code, Symbol und Nachkommastellen.
`Currency.Euro`, `UsDollar`, `PoundSterling`, `BrazilianReal`, `SwissFranc` und `Yen` sind fertig, und
`new Currency("SEK", "kr", 2)` erzeugt eine weitere.

```csharp
MoneyInput(priceCents, v => SetState(() => priceCents = v), "Preis", Currency.Euro, min: 0)
```

- Es schreibt den Betrag so, wie die Kultur der Seite eine Zahl mit den Stellen der Währung schreibt
  (`1.234,50`), und setzt das Symbol auf die Seite, auf die die Kultur ihr eigenes setzt: `12,50 €` in
  pt-PT, `€ 12.50` auf Englisch. Das Getippte bleibt, wie es getippt wurde, bis das Feld verlassen
  wird, und der Fokus schreibt nichts um, also bleibt der Cursor, wo die Person getippt hat.
- Es öffnet die Dezimaltastatur, wenn sein `min` null oder mehr ist (ein Preis), und sonst eine
  Tastatur mit Minus (eine Korrektur, ein Saldo), und liest das Getippte in der Kultur, dann mit dem jeweils anderen
  von `.` und `,` als Dezimaltrennzeichen, weil die Tastatur eines Telefons das Trennzeichen des
  Geräts zeigt, das nicht das der Seite sein muss, dann mit den Tausendertrennzeichen der Kultur.
  Eine Lesung mit mehr Nachkommastellen, als die Währung hat, zählt nicht: `1,234` sind auf Englisch
  eintausendzweihundertvierunddreißig Euro, und in pt-PT ist es gar kein Betrag.
- Es gibt `OnChanged` den Betrag in kleineren Einheiten, sobald das Getippte einer innerhalb von
  `min` und `max` ist, und null, wenn das Feld geleert wird. Alles andere wird nicht weitergegeben,
  und das Feld sagt, was es erwartet, in den Zeichenketten des SDK. Ein `error` der App wird
  stattdessen gezeigt.

`Currency.Format(amount)` schreibt Geld, wie .NETs `C` es mit Symbol und Stellen der Währung schreibt,
für einen Preis, der anderswo auf der Seite steht, und `ToMajor` und `ToMinor` rechnen zwischen den
beiden Einheiten um.

### Eine ganze Zahl mit ihrer Einheit: `NumberInput`

*Seit **0.2.0-preview.70***  <!-- eq:since 0.2.0-preview.70 symbol="class NumberInput" src="src/eQuantic.UI.Components" -->

`NumberInput` nimmt ein `int?` und die Einheit daneben, auf der Zifferntastatur, mit `min` und `max`:

```csharp
NumberInput(days, v => SetState(() => days = v), "Lieferzeit", unit: "Tage", min: 1, max: 30)
```

Wo ein `Stepper` eine kleine Anzahl mit zwei Knöpfen weiterzählt, nimmt dieses die ganz getippte
Zahl: 250 g sind hier ein Wort und dort fünfzig Tipper. Es liest kein Tausendertrennzeichen, weil .NET
eines liest, wo es auch steht, und Englisch `2,5` wäre sonst fünfundzwanzig.

Außer sein `min` ist null oder mehr, nimmt es eine negative Zahl, eine Temperatur oder eine
Abweichung, und öffnet statt der Zifferntastatur eine Tastatur mit Minus (`SignedNumber`).

## Ein eigener Stil, und Builder für das, was sich wiederholt

*Seit **0.2.0-preview.73***  <!-- eq:since 0.2.0-preview.73 symbol="InputTheme? style" src="src/eQuantic.UI.Components" -->

*Die Eingaben und Auswahlen des Katalogs nehmen den Theme-Record ihrer Familie als `style`, wie die Listen.*

Jede Komponente unten nimmt den Konstruktorparameter `style:`, den die `UI`-Factory spiegelt. Er ist der
Slot-Record der Familie, mit dem `Merge` des Records über den Slot des Themes gelegt: Ein Member, das die Instanz
setzt, gewinnt, und eines, das sie null lässt, bleibt das des Themes.

| Record der Familie | Komponenten |
|---|---|
| `InputTheme` | `TextInput`, `FormInput`, `NumberInput`, `MoneyInput`, `SearchField`, `Select`, `FileUpload`, `TimePicker`, `DatePicker`, `DateTimePicker` |
| `SegmentedTheme` | `SegmentedControl`, `Stepper`, `CultureSwitcher` |
| `CalendarTheme` | `Calendar` |

```csharp
TextInput(name, v => SetState(() => name = v), "Name", style: new InputTheme { Radius = 2 })
Calendar(day, v => SetState(() => day = v), style: new CalendarTheme { CellSize = 44 })
```

- **Ein Kalender neben dem Feld.** `DatePicker` und `DateTimePicker` nehmen außerdem `calendarStyle:`, ein
  `CalendarTheme` für das Kalenderpanel, das sie öffnen. Ihr `style` ist der des Feldes.
- **Weitergereicht.** `FormInput`, `NumberInput` und `MoneyInput` reichen ihren `style` an das `TextInput` weiter,
  das sie zeichnen.
  `DateTimePicker` reicht `style` an seine Datums- und Zeitfelder weiter und `calendarStyle` an den Kalender des
  Datumsfelds. `CultureSwitcher` setzt ein `SegmentedControl` oder ein Menü zusammen und reicht seinen `style` an
  seine Segmente weiter.
- **Eigene Optionen und Segmente.** `Select` nimmt `optionBuilder` und `SegmentedControl` nimmt `segmentBuilder`,
  jeweils ein `Func<int, VisualNode>`. Bei einem `Select` ist der Index der flache Index über die Gruppen. Was der
  Builder zurückgibt, wird im Chrome des Teils selbst gezeichnet, und der Text der Option oder des Segments bleibt
  sein zugänglicher Name.

```csharp
Select(options: Names, selectedIndex: chosen, onChanged: i => SetState(() => chosen = i),
    optionBuilder: i => Text(Names[i]))
SegmentedControl(Modes, mode, i => SetState(() => mode = i), segmentBuilder: i => Text(Modes[i]))
```

### Ein Zustand ändert Form und Größe einer Box

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="public CornerRadii? CornerRadius { get; init; }" src="src/eQuantic.UI.Primitives/Nodes/StyleDiff.cs" -->

Ein `StyleDiff` gibt die Ecken einer Box an (`CornerRadius`) und `Width` und `Height` der Box selbst. So kann ein Button
beim Drücken seine Form ändern und der Griff eines Schalters wachsen, aus Boxen gebaut und ohne Animationscode:

```csharp
var primary = context.Theme.Colors(Variant.Primary);
var handle = Box(new BoxStyle
{
    Width = 16,
    Height = 16,
    CornerRadius = new CornerRadii(Radius.Full),
    Background = primary.Base,
    Transition = TransitionSpec.Of(StyleChannels.Size, Motion.Press),
    Pressed = new StyleDiff { Width = 28, Height = 28 },
});

Pressable(Box(new BoxStyle { Width = 52, Height = 32, Padding = EdgeInsets.Symmetric(8, 0) },
    Row(cross: CrossAlign.Center, height: SizeValue.Fill, children: [handle])),
    onPressed: Toggle, label: "Sync")

Pressable(Box(new BoxStyle
{
    Height = 40,
    Padding = EdgeInsets.Symmetric(Space.S5, 0),
    CornerRadius = new CornerRadii(Radius.Full),
    Background = primary.Base,
    Foreground = primary.OnBase,
    Transition = TransitionSpec.Of(StyleChannels.Size, Motion.Press),
    Pressed = new StyleDiff { CornerRadius = new CornerRadii(8) },
}, Text("Save")), onPressed: Save)
```

- **Die Größe ist das Rechteck der Box, um seine Mitte.** Was die Box enthält, wird im neuen Rechteck angeordnet, und
  nichts um sie herum bewegt sich: Ihr Elternteil platziert sie in ihrer Ruhegröße. Ein `Transform` im selben Diff wirkt
  auf das neue Rechteck, also ist ein Griff, der sich von der Kante aus verbreitert, an der er ruht,
  `new StyleDiff { Width = 34, Transform = Transform2D.Translate(3.5f, 0) }` auf einer 27 breiten Box.
- **Die Box gibt beide Seiten an.** `Width` oder `Height` eines Zustands verlangt eine Box, deren eigene `Width` und
  `Height` Zahlen sind, welche Seite der Zustand auch ändert. Jede andere Box schlägt dort, wo sie gezeichnet wird, mit
  einer `InvalidOperationException` fehl, die das Mitglied nennt. Ein `Collapsed`-Aussehen und der `ScrolledStyle` eines
  angehefteten Headers nehmen keine Größe an.
- **Beides gleitet mit der Transition der Box**, wenn sie `StyleChannels.Size` nennt, das in `All` enthalten ist. Eine
  Box, deren Transition es nicht nennt, ändert sich sofort, ebenso jede Box für jemanden, der weniger Bewegung wünscht.
  Wo ein Zustand Ecken nennt und die Box Breite oder Höhe angibt, gleitet eine Ecke so, wie sie gezeichnet wird, zuerst
  auf die halbe kürzere Seite der Box begrenzt. Jede andere Box lässt die Radien so gleiten, wie sie geschrieben sind,
  sodass eine Änderung von einer voll gerundeten Ecke erst gegen Ende sichtbar wird.
- **Auch das Aussehen eines Teils gibt sie an.** `PartDiff` hat `CornerRadius`, `Shape` (eine Stufe der Formskala des
  Themes, wobei die Ecken Vorrang haben), `Width` und `Height`, und `PartStyle` hat `Width` und `Height`, die Größe, die
  ein Zustand ersetzt. Ein näheres Aussehen, das ein `Shape` und keine Ecken nennt, verwirft die Ecken darunter. Die
  Buttons von `MaterialTheme` nehmen beim Drücken die kleine Stufe des Themes an:

```csharp
theme.With(button: new ButtonTheme
{
    Container = new() { All = new() { Pressed = new() { Shape = ShapeScale.Small } } },
})
```

### Das Icon eines Buttons hat ein eigenes Aussehen

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="public VariantStyles? Icon" src="src/eQuantic.UI.Primitives/Theme/ButtonTheme.cs" -->

`ButtonTheme.Icon` ist ein Aussehen je Variante für das, was vor der Beschriftung eines Buttons steht, den führenden
Knoten oder den Lade-Spinner: seine Tinte, seine Icon-Größe und was Hover, Fokus, Druck und der deaktivierte Zustand des
Buttons daran ändern. Das Icon folgt den Zuständen des BUTTONS, getrennt von der Beschriftung:

```csharp
var brand = ThemeColor.Of(ColorRole.Base, Variant.Primary);

Button("Save", Variant.Ghost, leading: Icon(Icons.Check), onPressed: Save, style: new ButtonTheme
{
    Icon = new() { Ghost = new() { Hover = new() { Foreground = brand }, Pressed = new() { Foreground = brand } } },
})
```

Ein Theme gibt es für alle Buttons an (`theme.With(button: …)`), und der `style` der Instanz hat Vorrang vor dem des
Themes. Wo das Aussehen nichts angibt, wird das führende Element in der Tinte des Containers gezeichnet. `MaterialTheme`
gibt dort das deaktivierte Icon an, on-surface mit 0.38 neben einer Beschriftung in on-surface-variant mit 0.38. Ein
Icon, das du in den Inhalt der Beschriftung setzt, folgt dem Container.

## Ein eigener Stil, und Builder für die Navigation

*Seit **0.2.0-preview.74***  <!-- eq:since 0.2.0-preview.74 symbol="NavigationTheme? style" src="src/eQuantic.UI.Components" -->

*Die Navigationsfamilie nimmt ihren Theme-Record als `style` und Builder für das, was sie wiederholt.*

`Tabs`, `AppBar`, `BottomNavigation`, `NavigationRail`, `Breadcrumb`, `Pagination` und `PageIndicator` nehmen
jeweils den Konstruktorparameter `style:`, den die `UI`-Factory spiegelt. Er ist ein `NavigationTheme`, mit dem
`Merge` des Records über das des Themes gelegt: Ein Member, das die Instanz setzt, gewinnt, und eines, das sie
null lässt, bleibt das des Themes. Ein einziger Record gestaltet die ganze Familie. `Pagination` reicht den
zusammengeführten Slot an die Seitenzellen und die Auslassungspunkte weiter, die es zeichnet; seine Schritte
Zurück und Weiter sind `Button`s und behalten den Record des Buttons selbst.

- **Builder.** Was die Familie wiederholt, zeichnet ein `Func<int, VisualNode>` über den Index des Teils: `Tabs`
  nimmt `tabBuilder` (der Index in `labels`), `BottomNavigation` und `NavigationRail` nehmen
  `destinationBuilder` (der Index in `items`, gezeichnet unter der Pille, die Glyphe, Badge und Auswahl hält)
  und `Breadcrumb` nimmt `crumbBuilder` (der Index in `crumbs`). Die Komponente behält ihr Chrome (den Indikator
  des Tabs, die Pille des Ziels, die Trenner und Links) und reicht dem Inhalt ihre Farbe und ihre Schrift, sodass
  ein Builder, der `Text(labels[i])` zurückgibt, so zeichnet wie der Tab ohne Builder. Der Text des Teils bleibt sein
  zugänglicher Name, ein reines Icon-Element benennt sich also mit dem `label` des Icons. `AppBar`,
  `Pagination` und `PageIndicator` wiederholen nichts von Ihnen und nehmen keinen Builder.
- **Drei Factories.** `Breadcrumb`, `Pagination` und `PageIndicator` haben jedes die `UI`-Factory, die seinen
  Konstruktor spiegelt. In einer Datei, die die deklarative Oberfläche
  importiert, verdecken sie den Namen ihrer Typen: Schreiben Sie ihre Statics über den Namensraum
  (`eQuantic.UI.Components.Pagination.Window`).

```csharp
Tabs(sections, chosen, i => SetState(() => chosen = i), style: new NavigationTheme { TabHeight = 56 })
Tabs(sections, chosen, i => SetState(() => chosen = i), tabBuilder: i => Text(sections[i]))
NavigationRail(destinations, page, Go, style: new NavigationTheme { RailBorderWidth = 0 },
    destinationBuilder: i => Text(destinations[i].Label, TypeRole.Label))
Breadcrumb(path, crumbBuilder: i => i == 0 ? Icon(Icons.Person, label: "Konto") : Text(path[i].Label))
```

## Die Navigation nimmt deinen eigenen Inhalt

*Seit **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="VisualNode? SelectedIcon" src="src/eQuantic.UI.Components" -->

Titel, `leading`-Slot und Aktionen eines `AppBar` sind Knoten, wie Flutters `AppBar(leading:, title:, actions:)` sie
nimmt: ein Text, eine Zeile aus Glyphe und Wort, ein Logo, ein Avatar oder eine Schaltfläche. Ein String ist ein Knoten,
also kompiliert `AppBar("Inbox")`, und `AppBar(Text("Inbox"))` sagt dasselbe. Die Leiste behält ihr Chrome und
gibt dem Titel ihre Farbe, ihren Typ und eine einzige Zeile, und allem, was sie zeichnet, ihre Tinte und die Icongröße,
sodass ein übergebener Knoten so gezeichnet wird wie ein String. Aktionen sind beliebige Knoten, und die Leiste
begrenzt nichts: Materials Empfehlung von drei, dann ein Überlaufmenü, bleibt als Empfehlung im Dokumentationskommentar,
und der Konstruktor nimmt auch eine vierte.

Der Titel bleibt die Überschrift der Ebene 1 des Bildschirms, was auch immer er enthält, sofern die Leiste nicht
[eine andere Ebene nennt](Components-de#ein-titel-benennt-den-bildschirm): Die Leiste hüllt ihn in
`MergeSemantics(title, headingLevel: 1)`, sodass ein Leser eine Überschrift hört, die nach dem benannt ist, was der
Titel sagt, und kein Text darin eine eigene Überschrift ist. Ein `NavItem` ist `NavItem(VisualNode Icon, string Label, VisualNode? SelectedIcon = null)`:
Seine Icons sind Knoten, also passt die Glyphe eines Pakets, ein Avatar oder ein Bild in ein Ziel. `BottomNavigation`
und `NavigationRail` zeichnen den Knoten in die Pille und geben ihm den Farbton und die Icongröße, die sie der Glyphe
gaben. Nichts wandelt einen `Icons`-Wert in einen Knoten um: Schreibe `Icon(Icons.Mail)`. `NavigationRail` nimmt
`leading` im Konstruktor, nach `destinationBuilder`.

```csharp
AppBar(Text("Inbox"), actions: [
    IconButton(Icon(Icons.Search), "Search", onPressed: Search),
    Avatar("JD", name: "Jane Doe")])
AppBar(Row(gap: Space.S2, children: [Icon(Icons.Mail), Text("Inbox")]))   // one level-1 heading, named "Inbox"
new NavItem(Icon(Icons.Heart), "Saved", SelectedIcon: Icon(Icons.HeartFilled))
NavigationRail(items, page, Go, leading: Avatar("JD"))
```

## Ein eigener Stil für Listen, Karten und Tabellen

*Seit **0.2.0-preview.76***  <!-- eq:since 0.2.0-preview.76 symbol="TableTheme? style" src="src/eQuantic.UI.Components" -->

*Die Listen, die Karte und die Tabellen nehmen den Theme-Datensatz ihrer Familie als `style`, und eine Tabelle
Builder für ihre Überschriften und ihre Zellen.*

| Datensatz der Familie | Komponenten |
|---|---|
| `ListTheme` | `ListItem`, `List`, `ListDetail`, `Divider`, `Accordion`, `SwipeableRow` |
| `CardTheme` | `Card` |
| `TableTheme` | `Table`, `DataTable` |

Jede nimmt einen Konstruktorparameter `style:`, mit dem `Merge` des Datensatzes über den Slot des Themes gelegt: ein
Mitglied, das die Instanz setzt, gewinnt, und eines, das sie null lässt, bleibt das des Themes. Die `UI`-Factories
von `Card`, `Divider`, `ListItem` und `ListDetail` spiegeln ihn, und die anderen werden mit `new` geschrieben.

- **Der Stil einer Liste erreicht ihre Zeilen.** Eine `List` hält Zeilen, die Sie gebaut haben, und ein
  `ListDetail` Bereiche, die Sie gebaut haben, also legt jede ihren Stil über den Listen-Slot des Themes für alles,
  was sie enthält, durch ein `Theme` für den Teilbaum: eine Zeile, die keinen Stil nennt, nimmt den der Liste, und
  der eigene `style` einer Zeile gewinnt weiterhin. Ein `Accordion` gibt seinen Stil an die Trennlinien zwischen
  seinen Abschnitten weiter.
- **Eigene Überschriften und Zellen.** `Table` nimmt `headerBuilder`, ein `Func<int, VisualNode>` über den Index
  einer Spalte, und `cellBuilder`, ein `Func<int, int, VisualNode>` über den einer Zeile und den einer Spalte, und
  `DataTable` nimmt `headerBuilder`. Die Tabelle behält das Raster, den Innenabstand und das Hover, und in einer
  Datentabelle den Druck, der sortiert, mit seinem Chevron, das Verschieben der Spalte und ihren Griff zum Ändern der
  Breite. Der Name einer Spalte bleibt der Name, unter dem ihr Sortierdruck gelesen wird („Sort by Amount“), und ein
  Inhalt, der keine Farbe nennt, nimmt die der Überschrift, die der sortierten Spalte für die sortierte Spalte. Die
  Großschreibung, in der eine Datentabelle ihre Überschriften schreibt, gehört dem Spaltennamen: der Inhalt eines
  Builders wird gezeichnet, wie Sie ihn geschrieben haben.
- **`TableView`** baut nur die sichtbaren Zellen, jede aus Ihrem Zellen-Builder, und hat kein eigenes Aussehen zum
  Gestalten.

```csharp
ListItem("Inbox", "3 new", style: new ListTheme { ItemHeight = 60 })
new List(rows, style: new ListTheme { DividerColor = brand })
Card(body, CardKind.Outlined, style: new CardTheme { BorderWidth = 2 })
new Table(columns, cells, cellBuilder: (r, c) => c == 1 ? Icon(Icons.Check) : Text(cells[r][c]))
new DataTable(columns, rows, headerBuilder: i => Row(gap: 4, children: [Icon(Icons.Info), Text(columns[i].Header)]))
```
