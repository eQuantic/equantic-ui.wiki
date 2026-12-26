# Fields and Styles

> 🌐 This page in: **English** · [Português](FieldsAndStyles-pt-BR) · [Español](FieldsAndStyles-es) · [Français](FieldsAndStyles-fr) · [Deutsch](FieldsAndStyles-de)

A field for each kind of value a form asks for, and how a component takes a style of the app's own
and a builder for the parts it repeats. The catalog of components is in [Components](Components).

## Typed values: a field for each kind of value

A value that has a type is never typed into a free text box. The field says what it takes, and each
target gives the person the keyboard, the autofill and the reading that kind needs.

### A text field takes every knob as an argument

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="bool selectOnFocus = false" src="src/eQuantic.UI.Primitives" -->

`TextEntry`, `TextInput`, `NumberInput` and `MoneyInput` take every knob as an argument, as their constructors do,
so a field is one call and never an initializer:

```csharp
TextEntry(name, Rename, label: "Name", onSubmit: Commit, autofocus: true, selectOnFocus: true)
TextInput(email, SetEmail, "Email", disabled: saving, onFocusChanged: Check)
NumberInput(quantity, SetQuantity, "Quantity", disabled: saving)
```

### A text entry says what kind of value it takes

*Since **0.2.0-preview.70***  <!-- eq:since 0.2.0-preview.70 symbol="enum TextEntryKind" src="src/eQuantic.UI.Primitives" -->

`TextEntry.Kind`, and the `kind:` of `TextInput` and `FormInput`, is a `TextEntryKind`: `Text` (the
default), `Email`, `Phone`, `Url`, `Number`, `Decimal`, `SignedNumber` or `SignedDecimal`.

```csharp
TextInput(email, v => SetState(() => email = v), "E-mail", kind: TextEntryKind.Email)
new FormInput(form, "phone", "Phone", kind: TextEntryKind.Phone)
```

| Kind | Web | iOS | Android |
|---|---|---|---|
| `Email` | `inputmode="email"`, `autocomplete="email"` | `EmailAddress` keyboard and content type | `TextVariationEmailAddress` |
| `Phone` | `type="tel"`, `autocomplete="tel"` | `PhonePad`, `TelephoneNumber` | `ClassPhone` |
| `Url` | `inputmode="url"`, `autocomplete="url"` | `Url` keyboard and content type | `TextVariationUri` |
| `Number` | `inputmode="numeric"` | `NumberPad` | `ClassNumber` |
| `Decimal` | `inputmode="decimal"` | `DecimalPad` | `ClassNumber` with `NumberFlagDecimal` |
| `SignedNumber` | `inputmode="text"` | `NumbersAndPunctuation` | `ClassNumber` with `NumberFlagSigned` |
| `SignedDecimal` | `inputmode="text"` | `NumbersAndPunctuation` | `ClassNumber` with `NumberFlagSigned` and `NumberFlagDecimal` |

A value is not prose: every kind but `Text` turns spelling, autocorrection and capitalization off.
The web never takes `type="email"` or `type="number"`: both refuse the selection API the runtime
places an autofocused field's caret with, and a number input writes only the invariant point. An
obscured field keeps its kind's keyboard (a PIN is a `Number` that hides what is typed), and a field
of several lines is prose whatever its kind. The autofill a kind does not imply, a name or a postal
code, is [#1762](https://github.com/eQuantic/equantic-ui/issues/1762).

### A number that may be below zero

*Since **0.2.0-preview.78***  <!-- eq:since 0.2.0-preview.78 symbol="SignedDecimal = 7" src="src/eQuantic.UI.Primitives" -->

A phone's digits and decimal pads have no minus, so an iPhone cannot type a `Number` or a `Decimal`
below zero. A field whose number may be negative, an adjustment, a balance, a temperature, a rate
that went below zero, takes a sign: `SignedNumber` for a whole number and `SignedDecimal` for one
with a fraction, Flutter's `TextInputType.numberWithOptions(signed: true)`.

```csharp
TextInput(rate, v => SetState(() => rate = v), "Euribor (%)", kind: TextEntryKind.SignedDecimal)
```

iOS opens its numbers and punctuation keyboard, which has the digits, the minus and both decimal
separators, as Flutter's embedder does, and Android adds the sign to its digits. On the web no
`inputmode` opens a pad with a minus on an iPhone, so the field asks for the text keyboard, whose
numbers page has the minus and the separators on iOS and Android alike. `MoneyInput` and
`NumberInput` take the signed kind by themselves unless their `min` is zero or more, since with no `min`
they take a negative value, so a field that is never negative says `min: 0`.

### A prefix and a suffix beside the text

`TextInput` and `FormInput` take a `prefix` and a `suffix`, drawn inside the field's box before and
after the text, in the muted colour, as Flutter's `InputDecoration.prefixText` and `suffixText`.
Beside a title they are read where they stand, after the title and before the entry. After a `semanticLabel`
they follow it in parentheses: a field named `Weight` by its `semanticLabel`, with the suffix `g`, is announced as
`Weight (g)`.

### Money: `MoneyInput` and `Currency`

*Since **0.2.0-preview.70***  <!-- eq:since 0.2.0-preview.70 symbol="class MoneyInput" src="src/eQuantic.UI.Components" -->

An amount of money is a whole number of the currency's minor units, a `long`: cents for the euro.
`MoneyInput` takes one and a `Currency`, its ISO code, its symbol and its minor digits.
`Currency.Euro`, `UsDollar`, `PoundSterling`, `BrazilianReal`, `SwissFranc` and `Yen` are ready, and
`new Currency("SEK", "kr", 2)` makes another.

```csharp
MoneyInput(priceCents, v => SetState(() => priceCents = v), "Price", Currency.Euro, min: 0)
```

- It writes the amount as the page's culture writes a number with the currency's digits
  (`1 234,50`), and puts the symbol on the side the culture puts its own: `12,50 €` in pt-PT,
  `€ 12.50` in English. What is typed stays as typed until the field is left, and taking the focus
  rewrites nothing, so the caret stays where the person pressed.
- It opens the decimal keypad when its `min` is zero or more (a price), and a keyboard with the
  minus otherwise (an adjustment, a balance), and reads what is typed in the culture, then with the other of `.`
  and `,` as the decimal point, since a phone's keypad shows the device's separator, which need not
  be the page's, then with the culture's group separators. A reading with more fraction digits than
  the currency has is not one: `1,234` in English is one thousand two hundred and thirty-four euros,
  and in pt-PT it is no amount at all.
- It hands `OnChanged` the amount in minor units as soon as what is typed is one inside `min` and
  `max`, and null when the field is emptied. Anything else is not handed on, and the field says
  what it wants (`Enter an amount, such as 12.50`, `Enter at least €10.00`) in the SDK's strings.
  An `error` of the app's is shown instead.

`Currency.Format(amount)` writes money as .NET's `C` writes it with the currency's symbol and
digits, for a price shown anywhere else on the page, and `ToMajor` and `ToMinor` convert between
the two units.

### A whole number with its unit: `NumberInput`

*Since **0.2.0-preview.70***  <!-- eq:since 0.2.0-preview.70 symbol="class NumberInput" src="src/eQuantic.UI.Components" -->

`NumberInput` takes an `int?` and the unit beside it, on the digits keypad, with `min` and `max`:

```csharp
NumberInput(days, v => SetState(() => days = v), "Lead time", unit: "days", min: 1, max: 30)
```

Where a `Stepper` steps a small count with two buttons, this takes a number typed whole: 250 g is
one word here and fifty presses there. It reads no group separator, since .NET reads one wherever
it stands, and English's `2,5` would otherwise be twenty-five.

Unless its `min` is zero or more, it takes a negative number, a temperature or an offset, and opens
a keyboard with the minus instead of the digits keypad (`SignedNumber`).

## A style of your own, and builders for what repeats

*Since **0.2.0-preview.73***  <!-- eq:since 0.2.0-preview.73 symbol="InputTheme? style" src="src/eQuantic.UI.Components" -->

*The inputs and pickers of the catalog take their family's theme record as a `style`, as the lists do.*

Each component below takes a `style:` constructor parameter, mirrored by the `UI` factory. It is the family's
slot record, laid over the theme's slot with the record's `Merge`: a member the instance sets wins, and a member
it leaves null stays the theme's.

| Family's record | Components |
|---|---|
| `InputTheme` | `TextInput`, `FormInput`, `NumberInput`, `MoneyInput`, `SearchField`, `Select`, `FileUpload`, `TimePicker`, `DatePicker`, `DateTimePicker` |
| `SegmentedTheme` | `SegmentedControl`, `Stepper`, `CultureSwitcher` |
| `CalendarTheme` | `Calendar` |

```csharp
TextInput(name, v => SetState(() => name = v), "Name", style: new InputTheme { Radius = 2 })
Calendar(day, v => SetState(() => day = v), style: new CalendarTheme { CellSize = 44 })
```

- **A calendar beside its field.** `DatePicker` and `DateTimePicker` also take `calendarStyle:`, a
  `CalendarTheme` for the calendar panel they open. Their `style` is the field's.
- **Handed on.** `FormInput`, `NumberInput` and `MoneyInput` hand their `style` to the `TextInput` they draw.
  `DateTimePicker` hands `style` to its date and time fields and `calendarStyle` to the date field's calendar. `CultureSwitcher` composes a
  `SegmentedControl` or a menu and hands its `style` to its segments.
- **Options and segments of your own.** `Select` takes `optionBuilder` and `SegmentedControl` takes
  `segmentBuilder`, each a `Func<int, VisualNode>`. For a `Select` the index is the flat index across its groups.
  What the builder answers is drawn inside the part's own chrome, and the option's or the segment's text stays
  its accessible name.

```csharp
Select(options: Names, selectedIndex: chosen, onChanged: i => SetState(() => chosen = i),
    optionBuilder: i => Text(Names[i]))
SegmentedControl(Modes, mode, i => SetState(() => mode = i), segmentBuilder: i => Text(Modes[i]))
```

### A state changes a box's shape and size

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="public CornerRadii? CornerRadius { get; init; }" src="src/eQuantic.UI.Primitives/Nodes/StyleDiff.cs" -->

A `StyleDiff` states a box's corners (`CornerRadius`) and the box's own `Width` and `Height`, so a button can change its
shape while pressed and a switch's handle can grow, out of boxes, with no animation code:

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

- **The size is the box's rectangle, about its centre.** What the box holds is laid out in the new rectangle, and
  nothing around the box moves: its parent places it at its resting size. A `Transform` in the same diff applies to the
  new rectangle, so a thumb that widens from the edge it rests against is
  `new StyleDiff { Width = 34, Transform = Transform2D.Translate(3.5f, 0) }` on a box 27 wide.
- **The box states both of its sides.** A state's `Width` or `Height` asks for a box whose own `Width` and `Height` are
  numbers, whichever side the state changes. Any other box fails where it is drawn with an `InvalidOperationException`
  that names the member. A `Collapsed` look and a pinned header's `ScrolledStyle` take no size.
- **Both glide with the box's transition**, when it names `StyleChannels.Size`, which `All` includes. A box whose
  transition does not name it changes at once, and so does every box for a person who asked for less motion. Where a
  state names corners and the box states its width or its height, a corner glides as it is drawn, held first to half the
  box's shorter side. Any other box glides the radii as written, so a change from a full corner shows near the end.
- **A part's look states them too.** `PartDiff` has `CornerRadius`, `Shape` (a step of the theme's shape scale, the
  corners winning over it), `Width` and `Height`, and `PartStyle` has `Width` and `Height`, the size a state replaces.
  A nearer look that names a `Shape` and no corners drops the corners beneath it. `MaterialTheme`'s buttons take the
  theme's small step while pressed:

```csharp
theme.With(button: new ButtonTheme
{
    Container = new() { All = new() { Pressed = new() { Shape = ShapeScale.Small } } },
})
```

### A button's icon has a look of its own

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="public VariantStyles? Icon" src="src/eQuantic.UI.Primitives/Theme/ButtonTheme.cs" -->

`ButtonTheme.Icon` is a look per variant for what leads a button's label, the leading node or the loading spinner: its
ink, its icon size, and what the button's hover, focus, press and disabled condition change of it. The icon follows the
BUTTON's states, apart from the label:

```csharp
var brand = ThemeColor.Of(ColorRole.Base, Variant.Primary);

Button("Save", Variant.Ghost, leading: Icon(Icons.Check), onPressed: Save, style: new ButtonTheme
{
    Icon = new() { Ghost = new() { Hover = new() { Foreground = brand }, Pressed = new() { Foreground = brand } } },
})
```

A theme states it for every button (`theme.With(button: …)`), and the instance's `style` wins over the theme's. Where
the look states nothing, what leads the label is drawn in the container's ink. `MaterialTheme` states the disabled icon
there, on-surface at 0.38 beside a label in on-surface-variant at 0.38. An icon you place inside the label's content
follows the container.

## A style of your own, and builders for the navigation

*Since **0.2.0-preview.74***  <!-- eq:since 0.2.0-preview.74 symbol="NavigationTheme? style" src="src/eQuantic.UI.Components" -->

*The navigation family takes its theme record as a `style`, and builders for what it repeats.*

`Tabs`, `AppBar`, `BottomNavigation`, `NavigationRail`, `Breadcrumb`, `Pagination` and `PageIndicator` each take a
`style:` constructor parameter, mirrored by the `UI` factory. It is a `NavigationTheme`, laid over the theme's
with the record's `Merge`: a member the instance sets wins, and a member it leaves null stays the theme's. One
record styles the whole family. `Pagination` hands the merged slot to the page cells and the ellipsis it draws;
its Previous and Next steps are `Button`s and keep the button's own record.

- **Builders.** What the family repeats is drawn by a `Func<int, VisualNode>` over the part's index: `Tabs` takes
  `tabBuilder` (the index into `labels`), `BottomNavigation` and `NavigationRail` take `destinationBuilder` (the
  index into `items`, drawn under the pill that keeps the glyph, the badge and the selection) and `Breadcrumb`
  takes `crumbBuilder` (the index into `crumbs`). The component keeps its chrome (the tab's indicator, the
  destination's pill, the separators and links) and hands the content its colour and its type, so a builder that
  answers `Text(labels[i])` draws as the tab does without one. The part's text stays its accessible name, so an icon-only
  crumb names itself with the icon's `label`. `AppBar`, `Pagination` and `PageIndicator` repeat nothing of
  yours and take no builder.
- **Three factories.** `Breadcrumb`, `Pagination` and `PageIndicator` each have the `UI` factory that mirrors
  its constructor. In a file that imports the declarative surface they shadow
  their types' names, so write their statics through the namespace
  (`eQuantic.UI.Components.Pagination.Window`).

```csharp
Tabs(sections, chosen, i => SetState(() => chosen = i), style: new NavigationTheme { TabHeight = 56 })
Tabs(sections, chosen, i => SetState(() => chosen = i), tabBuilder: i => Text(sections[i]))
NavigationRail(destinations, page, Go, style: new NavigationTheme { RailBorderWidth = 0 },
    destinationBuilder: i => Text(destinations[i].Label, TypeRole.Label))
Breadcrumb(path, crumbBuilder: i => i == 0 ? Icon(Icons.Person, label: "Account") : Text(path[i].Label))
```

## Navigation takes your own content

*Since **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="VisualNode? SelectedIcon" src="src/eQuantic.UI.Components" -->

An `AppBar`'s title, leading slot and actions are nodes, as Flutter's `AppBar(leading:, title:, actions:)` takes
them: a text, a row of a glyph and a word, a logo, an avatar or a button. A string is a node, so `AppBar("Inbox")`
compiles, and `AppBar(Text("Inbox"))` says the same. The bar keeps its chrome and hands the title its colour,
its type and one line, and everything it draws its ink and the icon size, so a node you pass draws as a string does.
Actions are any nodes and the bar caps nothing: Material's guidance of three, then an overflow menu, stays in the
doc comment as guidance and the constructor takes a fourth.

The title stays the screen's level-1 heading, whatever it holds, unless the bar
[says another level](Components#one-title-names-the-screen): the bar wraps it in
`MergeSemantics(title, headingLevel: 1)`, so a reader hears one heading named by what the title says, and no text of
it is a heading of its own. A `NavItem` is `NavItem(VisualNode Icon, string Label, VisualNode? SelectedIcon = null)`:
its icons are nodes, so a pack's glyph, an avatar or an image sits in a destination. `BottomNavigation` and
`NavigationRail` draw the node inside the pill and hand it the tint and the icon size they gave the glyph. Nothing
converts an `Icons` value into a node: write `Icon(Icons.Mail)`. `NavigationRail` takes `leading` in its
constructor, after `destinationBuilder`.

```csharp
AppBar(Text("Inbox"), actions: [
    IconButton(Icon(Icons.Search), "Search", onPressed: Search),
    Avatar("JD", name: "Jane Doe")])
AppBar(Row(gap: Space.S2, children: [Icon(Icons.Mail), Text("Inbox")]))   // one level-1 heading, named "Inbox"
new NavItem(Icon(Icons.Heart), "Saved", SelectedIcon: Icon(Icons.HeartFilled))
NavigationRail(items, page, Go, leading: Avatar("JD"))
```

## A style of your own for lists, cards and tables

*Since **0.2.0-preview.76***  <!-- eq:since 0.2.0-preview.76 symbol="TableTheme? style" src="src/eQuantic.UI.Components" -->

*The lists, the card and the tables take their family's theme record as a `style`, and a table builders for its
headings and its cells.*

| Family's record | Components |
|---|---|
| `ListTheme` | `ListItem`, `List`, `ListDetail`, `Divider`, `Accordion`, `SwipeableRow` |
| `CardTheme` | `Card` |
| `TableTheme` | `Table`, `DataTable` |

Each takes a `style:` constructor parameter, laid over the theme's slot with the record's `Merge`: a member the
instance sets wins, and a member it leaves null stays the theme's. The `UI` factories of `Card`, `Divider`,
`ListItem` and `ListDetail` mirror it, and the others are written with `new`.

- **A list's style reaches its rows.** A `List` holds rows you built, and a `ListDetail` panes you built, so each
  lays its style over the theme's list slot for everything inside it, through a `Theme` for the subtree: a row
  that names no style takes the list's, and a row's own `style` still wins. An `Accordion` hands its style to the
  dividers between its sections.
- **Headings and cells of your own.** `Table` takes `headerBuilder`, a `Func<int, VisualNode>` over a column's
  index, and `cellBuilder`, a `Func<int, int, VisualNode>` over a row's and a column's, and `DataTable` takes
  `headerBuilder`. The table keeps the grid, the padding and the hover, and on a data table the sort press with its
  chevron, the column's move and its resize handle. A column's name stays the name its sort press is read by
  ("Sort by Amount"), and a content that names no colour takes the heading's, the sorted one for the sorted
  column. The upper case a data table writes its headings in is the column name's: a builder's content is drawn as
  you wrote it.
- **`TableView`** builds only the cells in view, each one your cell builder's, and has no look of its own to style.

```csharp
ListItem("Inbox", "3 new", style: new ListTheme { ItemHeight = 60 })
new List(rows, style: new ListTheme { DividerColor = brand })
Card(body, CardKind.Outlined, style: new CardTheme { BorderWidth = 2 })
new Table(columns, cells, cellBuilder: (r, c) => c == 1 ? Icon(Icons.Check) : Text(cells[r][c]))
new DataTable(columns, rows, headerBuilder: i => Row(gap: 4, children: [Icon(Icons.Info), Text(columns[i].Header)]))
```
