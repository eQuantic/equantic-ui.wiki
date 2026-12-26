# Interaction and Accessibility

> 🌐 This page in: **English** · [Português](Interaction-pt-BR) · [Español](Interaction-es) · [Français](Interaction-fr) · [Deutsch](Interaction-de)

How every component behaves under the keyboard, the pointer and a screen reader: the contract each
one keeps, the content it takes in place of a string, and the raw pointer and gestures for a
component of the app's own. The catalog of components is in [Components](Components).

## The interaction contract

The design system's interaction contract is implemented by the realizers, so every
component inherits it rather than each one improvising. What follows is the shipped behavior.

### Hover is derived, and it never fires on touch

*Since **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol="MidpointWith" src="src/eQuantic.UI.Primitives" -->

There is no sixth color slot: a filled control's hover fill is **derived** (the channel midpoint
of `Base` → `Pressed`, exposed as `VariantColors.Hover`), and quiet variants (Outline, Ghost,
`IconButton` Standard) hover on `SurfaceSubtle`, the fill their pressed state already uses.
`Button` and `IconButton` author it; on the web every `:hover` rule the atomic engine emits lives
behind `@media (hover: hover)`, so a touch browser's sticky tap-hover finds no rule at all, and on
Photon a touch-labelled move skips hover entirely. Pressed always beats hover, and hover in/out
rides the same 100 ms rung as pressed feedback.

### Composite selection controls are ONE Tab stop

*Since **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol="PressableRole" src="src/eQuantic.UI.Primitives" -->

`RadioGroup` and `SegmentedControl` follow the native `<input type=radio>` contract: the group is
a single focusable `role="radiogroup"` carrying the group's name, arrow keys move the selection
and wrap at the ends (Down is *next* in a radiogroup: reading order, not slider value), and every
option is a `role="radio"` stating `aria-checked`, out of the tab order, still pressable by
pointer. The vocabulary carries this as `PressableRole.Radio`, and the shape has since been adopted
across the composites: `Tabs` items are `role="tab"` stating `aria-selected` (a tab is picked,
not checked) under the strip's single stop, and Menu/Select rows are `menuitem`/`option`
(see below).

### A radio group's options take a builder

*Since **0.2.0-preview.73***  <!-- eq:since 0.2.0-preview.73 symbol="Func<int, VisualNode>? optionBuilder" src="src/eQuantic.UI.Components" -->

`optionBuilder` draws what an option shows, by its index, beside the ring the group keeps:

```csharp
RadioGroup(plans, selected, onChanged,
    optionBuilder: i => Row(gap: Space.S2, children: [Text(plans[i]), Text(prices[i], TypeRole.Caption)]))
```

The option's name in `options` stays its accessible name, so a reader announces the plan while the screen
shows it with its price, and the group keeps its single Tab stop, its arrows and its rows. A text the builder
gives no colour takes the option's, muted while the group is disabled.

### A menu's items take a builder

*Since **0.2.0-preview.77***  <!-- eq:since 0.2.0-preview.77 symbol="Func<int, VisualNode>? itemBuilder" src="src/eQuantic.UI.Components" -->

`itemBuilder` draws what an item of a `Menu` or a `ContextMenu` shows, by its index, in the row the menu
keeps:

```csharp
Menu(trigger, items, onSelect,
    itemBuilder: i => Row(gap: Space.S2, children: [Text(items[i].Label), Text(shortcuts[i], TypeRole.Caption)]))
```

The item's `Label` stays its accessible name, so a reader announces the command while the screen shows it
with its shortcut, and the menu keeps its rows, the keyboard's highlight and its presses. A text the builder
gives no colour takes the item's, the destructive one for a destructive item.

### A button, a chip or a check shows the app's own content

*Since **0.2.0-preview.76***  <!-- eq:since 0.2.0-preview.76 symbol="public VisualNode? Avatar" src="src/eQuantic.UI.Components" -->

`Button`, `FormSubmit` and `Chip` take a `child`, and `Checkbox` and `RadioGroup` a `title`, each a node: a string,
or a row with an icon, a badge or a component of the app's own. A text that names no look of its own is drawn as the
control's label is, and an `Icon` at the size the control's own icons take.

```csharp
Button(Row(gap: Space.S2, children: [Icon(Icons.Plus), Text("New invoice")]), onPressed: Create)
Chip("Ana", onPressed: Toggle, avatar: Icon(Icons.Person))
RadioGroup(plans, selected, onPicked, title: Row(gap: Space.S1, children: [Icon(Icons.Info), Text("Plan")]))
```

A control is named by the words of its content, on the web and on Photon, so a child that is a component of the
app's own still names the button. A radio group is named by its title, which is the part beside it (see "A part names
or describes what it stands beside" below). A checkbox is named by its title, which is the part inside it, so a
heading beside a list of checkboxes names the group around them. A disabled radio group, or one with no options, is
no group, and its title is read as the text it is. A chip's `avatar` is drawn before its child, and a selected filter chip
draws its check in the avatar's place, so the chip keeps its width when it toggles.

### A list row, a section or an action shows the app's own content

*Since **0.2.0-preview.76***  <!-- eq:since 0.2.0-preview.76 symbol="public VisualNode ActionTitle" src="src/eQuantic.UI.Components" -->

A `ListItem` takes its `title` and its `subtitle` as nodes, an `AccordionItem` its `Title`, and a `SwipeableRow` the
`actionTitle` its revealed action shows. A string works too, and a text that names no look of its own is drawn as the
row's title, its caption, the section's header or the action's words are.

```csharp
ListItem(Row(gap: Space.S1, children: [Text("Inbox"), Badge(3)]), "3 new", onPressed: Open)
new AccordionItem(Row(gap: Space.S2, children: [Icon(Icons.Info), Text("Shipping")])) { Content = details }
new SwipeableRow(row, actionTitle: "Archive", Icon(Icons.Check), onAction: Archive)
```

A pressable row, a section's header and a revealed action are named by the words of their content, on the web and on
Photon. A row is read by its title and its subtitle together, as Flutter's `ListTile` merges them.

### A dialog, a notice, a tooltip or an avatar shows the app's own content

*Since **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="public VisualNode Message" src="src/eQuantic.UI.Components" -->

What these components show is a node, a row with an icon, a bold amount or a component of the app's own, and a string
works too. A `Dialog` takes `title`, `content` and `actions`, a `DialogAction` its `Child`, a `Toast` its
`content` and its `action`, a `Banner` its `title` and `content`, a `Tooltip` its `message`, an `EmptyState` its
`icon`, `title` and `content`, and an `Avatar` its `child`. Each text that names no look of its own is drawn in the look
the component gives it, and a node that names its own look keeps it.

```csharp
Dialog(Row(gap: Space.S2, children: [Icon(Icons.Warning), "Delete card?"]),
    Row(children: ["Its ", Text("automatic payments", TypeRole.Label), " will stop."]),
    [new DialogAction("Keep", Close, Variant.Ghost), new DialogAction("Delete", Delete, Variant.Destructive)])
Toast(Row(children: ["Sent ", Text("€120.00", TypeRole.Label)]), action: "Undo", onAction: Undo)
Banner(Variant.Warning, "Offline", content: Row(children: ["Changes sync when ", Link("/status", "you reconnect")]))
EmptyState(Image("/empty-inbox.svg", 48, 48), "Inbox zero", "Nothing waits for you.")
Tooltip(IconButton(Icon(Icons.Search), "Search"), Row(gap: Space.S1, children: ["Search", Text("⌘K", TypeRole.Label)]))
Avatar("JD", name: "Jane Doe")
```

A dialog is named by its title, whatever the title is: the title is a `LabelPart` that names only the dialog
(`NamesContainer`, Flutter's `Semantics(namesRoute: true)`), so a title that is a component of the app's own still
names it, and a field in the content, labelled or not, never takes the title. A dialog drawn with `InFlow` has no layer
to name, and its title is text where it stands. A dialog's action, a toast's `action` and a tooltip's `message` can be
a component of the app's own: an action is named by the words inside it on both targets, and a tooltip is read after
its anchor's own name. The web describes the anchor by the words of the drawn panel, so two tooltips whose messages are
components each describe their own anchor.

An empty state's `icon` is any node, an `Icon` of a pack or an `Image` of the app's own. It is centred in the well, and
an `Icon` that names no size or colour is drawn at the well's, while one that names its own keeps them. An avatar's
`child` is drawn whole on one line in the tint's colour, and none draws the person glyph, so pass the initials to draw.
The tint is seeded by `name:`, then by the words of a string `child`: a `child` that is any other node takes the
palette's first tint unless the avatar is given a `name`, which is what an app passes to keep distinct tints. `name`
is also the accessible name of a photo set with `ImageSource`.

### A button's, a field's or an action's icon is the app's own node

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="public VisualNode? SelectedIcon" src="src/eQuantic.UI.Components" -->

A `Button`'s `leading`, an `IconButton`'s `icon` and `selectedIcon`, a `TextInput`'s and a `FormInput`'s `leading`, a
`CultureSwitcher`'s `icon` and a `SwipeableRow`'s `actionIcon` each take a node: `Icon(Icons.Plus)`, an icon of a
pack, or a component of the app's own. An `Icon` that names no size and no colour is drawn at the size and in the
colour the control gave its glyph, and one that names its own keeps them.

```csharp
Button("New invoice", onPressed: Create, leading: Icon(Icons.Plus))
IconButton(Icon(Icons.Heart), "Favourite", onPressed: Toggle, selectedIcon: Icon(Icons.HeartFilled))
TextInput(phone, onChanged, "Phone", leading: Row(gap: 4, children: [Text("+55")]))
new SwipeableRow(row, actionTitle: "Archive", Icon(Icons.Check), onAction: Archive)
```

An icon button is named by its `label`, a field by its title, and a button and an action by their words, whatever the
icon is. A loading button shows its spinner in place of its leading node.

### Modal surfaces own the keyboard, and give it back

*Since **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol="data-eq-trap" src="src/eQuantic.UI.Web" -->

An open, modal `Overlay` (which is what `Dialog`, `Drawer` and `BottomSheet` build on) is a
dialog on the web: `role="dialog"`, `aria-modal="true"` (the page behind is inert to assistive
tech), and `tabindex="-1"` so the layer itself is the initial-focus fallback (a sheet with nothing
focusable focuses the sheet, per spec). While it is open, Tab and Shift+Tab cycle inside and a
`focusin` guard pulls back anything that escapes by another route; when it closes (removed,
closed keep-mounted through `Overlay.Motion`, or mid exit animation) **focus returns to the
element that opened it, on every close path**. Dialogs stack last-in-first-out. `Toast` never
traps (it is the non-modal layer), and `Popover` is deliberately not trapped: a popover is a
non-modal surface, so Tab walks out of it.

Photon holds the same walk. While a modal, open `Overlay` is shown, Tab and Shift+Tab visit the
controls of the topmost one only and wrap inside it: a menu opened in the dialog is part of the walk,
a toast is not, and a dialog with no control keeps the keyboard with nothing behind it focused. On
both targets the control that has the focus answers Tab first, so a code editor in a dialog indents,
and the dialog cycles only a Tab the editor leaves.

When the element that opened the layer is gone by the time it closes (the confirm dialog deleted the row whose button opened it), the focus goes to the control that now stands at its place among those Tab reaches beneath the layer: the same control of the next row, or the last one when it was the last row, as WAI-ARIA's dialog pattern asks for a logical element. A row that leaves only after the dialog closed, when a server action answers, hands the focus to its place then, unless the user moved it meanwhile, and of two dialogs closing together, the outermost's opener takes the focus. Photon does all of it as the web does: a modal layer that opens takes the focus, on the control marked `InitialFocus` or on its first, and gives it back when it closes, the ring shown only when the keyboard opened it (*Since 0.2.0-preview.72*). A dialog opened from a menu's item gives the focus back to the menu's trigger: an item leaves the keyboard on the trigger when it is pressed, as the arrows leave it there while they walk the items, so the dialog records the trigger even though the item leaves with its menu.

#### Its name, and what gets the focus first

*Since **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="data-eq-initial-focus" src="src/eQuantic.UI.Web" -->

The layer also says its NAME (`Overlay.Label`, since the `Dialog` passes its title as `aria-label`), a
destructive confirm is a `role="alertdialog"` announced assertively (`Overlay.Alert`), and the
initial focus prefers the SAFE action: the `Dialog` marks its Ghost button
(`Button.InitialFocus`), so Enter pressed on reflex cancels instead of destroying.

#### A layer starts where `Focus` says

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="public FocusMove? EnterLayer" src="src/eQuantic.UI.Primitives" -->

A layer starts on the first control in it that asks for the focus with `Focus(autofocus: true)`, around a control of any kind: a `Pressable`, a `Link`, a field, a component of your own. With none it starts on its first control, and with no control on the layer itself. `Button.InitialFocus` and `Pressable.InitialFocus` are gone, and the `Dialog` wraps its Ghost button in the same `Focus` an app writes. A text field with its own `autofocus: true` keeps the keyboard it takes, so a dialog with a field to type in starts in the field, not on the Ghost button.

```csharp
public class RenameDialog(string name, Action<string> renamed, Action close) : StatelessComponent
{
    public override VisualNode Build(ComponentContext context) =>
        Overlay(label: "Rename the file", child: Column(gap: Space.S3, children:
        [
            Button("Close", Variant.Ghost, onPressed: close),
            Focus(autofocus: true, child: Button("Rename", onPressed: () => renamed(name))),
        ]));
}
```

An app's own ask goes first. `RequestFocus()` on a node of the layer, called in the handler that opens it, says where the layer starts. Called on a node of the page in the handler that closes it, it says where the focus goes instead of back to the opener. An ask that lands nowhere changes nothing.

A layer that takes the place of another, the next step of a wizard, gives the focus back to what opened the first one, and a layer opened again starts from its beginning, not where it was left. The same rules, written once in `FocusManager`, run on the web and on Photon.

### A component's own keys answer where the keyboard is

*Since **0.2.0-preview.59***  <!-- eq:since 0.2.0-preview.59 symbol="bool FocusScoped" src="src/eQuantic.UI.Primitives" -->

A `Shortcut` answers wherever the keyboard is while its subtree is mounted, and the last one mounted
wins a chord: what a palette's ⌘K and a dialog's Escape need. A component's own keys are the other
kind, and `FocusScoped` is for them: the chord answers only while the focus is inside the subtree,
and a key no scope holds is left alone, to the browser on the web.

```csharp
Shortcut(form, KeyChord.Command("s"), Save, focusScoped: true)
```

The code editor's ⌘F and the diff's F7 are declared this way. With two editors on a page, ⌘F opened
the find of the last one mounted, wherever the keyboard was. It opens the find of the one being
typed into now, and with the keyboard in neither the browser keeps its own find. Flutter's
`Shortcuts` always answer for the focus: this is that kind, beside the page-wide one.

Of two shortcuts of one chord where one wraps the other, the inner one answers, on the web and on
Photon, as the shortcuts nearest the focus answer first in Flutter: in a dialog, the find bar's
Escape closes the bar, and the next Escape closes the dialog.

A binding of Escape waits for the code editor or the spreadsheet the keyboard is in, on the web and
on Photon, while it has something of its own to close: a completion list, a card, a snippet being
walked, a second caret, a cell being edited. In a dialog, Escape closes the list or cancels the edit
and the dialog stays open; the next Escape closes the dialog. Every other chord still answers before
the editor, so a palette's ⌘K is the app's inside it too, and Android's back closes the dialog
whatever the editor holds.

#### A chord that is not always live

*Since **0.2.0-preview.60***  <!-- eq:since 0.2.0-preview.60 symbol="bool Enabled" src="src/eQuantic.UI.Primitives" -->

A chord that holds only while something is on screen stays in the tree and says whether it is live
with `Enabled`: not, and it binds nothing, so the key goes on to whatever else would take it, as an
`Action` that is not enabled lets it go in Flutter. Mounted and unmounted around its subtree instead,
it would move that subtree in the tree.

```csharp
Shortcut(layers, KeyChord.Escape, CloseFind, focusScoped: true, enabled: findOpen)
```

The code editor's find bar closes this way: Escape closes the bar of the editor the keyboard is in,
the bar or the code, and while the bar is closed a dialog around the editor keeps its own Escape.
`Select`, `Menu`, `TimePicker` and `DatePicker` hold their panel's keys the same way, so opening a
panel moves nothing in the tree and the keyboard focus stays where it was.

#### `focusScoped` and `enabled` through the factory

*Since **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="bool focusScoped = false" src="src/eQuantic.UI.Components" -->

The `Shortcut` factory takes both, `focusScoped:` and `enabled:`, as its constructor does, so a screen passes
them as arguments and never sets them in an initializer.

#### A chord that is one on a Mac and another elsewhere

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="KeyboardConvention? convention = null" src="src/eQuantic.UI.Primitives" -->

A command whose chord is one on a Mac and another everywhere else is two shortcuts, each naming its tradition
with `convention:`. On a host of the other one the chord binds nothing and the key goes on to whatever else would
take it, so Alt+C, a chord on Windows, never takes the ç a Mac types with it:

```csharp
Shortcut(
    Shortcut(form, new KeyChord("f", KeyModifiers.Alt | KeyModifiers.Command), Replace, convention: KeyboardConvention.Apple),
    new KeyChord("h", KeyModifiers.Command), Replace, convention: KeyboardConvention.Standard)
```

### Fields tell assistive tech their name, and their error

*Since **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol=".eq-desc" src="src/eQuantic.UI.Web" -->

`TextInput` gives the entry its `title` as the accessible name, its helper/error caption as the
accessible *description* (associated via `aria-describedby`), and error-ness as `aria-invalid`. The
caption line under the field is a live region on every target, there from the first frame, so a
message that appears in it is announced once, and a reader walking the page meets it once. What a
screen reader hears is exactly the string the sighted user reads. `SearchField` and the code
editor's find bar promote their placeholder to a real name: a placeholder vanishes under text, so it
never substitutes for one.

On Photon the error-ness is the field's state too: AppKit reads it as `AXInvalid`, which is
what WebKit reports for `aria-invalid`, and Android as the node's content-invalid flag. UIKit has no
such state in its public API, so on iOS VoiceOver hears the message the caption's live region
announces, and not a state.

### A field's title, helper and error are content

*Since **0.2.0-preview.76***  <!-- eq:since 0.2.0-preview.76 symbol="bool TitleHidden" src="src/eQuantic.UI.Components" -->

```csharp
TextInput(_email, v => SetState(() => _email = v),
    title: Row(gap: Space.S1, children: [Icon(Icons.Mail), Text("Email")]),
    helper: Row(children: [Icon(Icons.Info), Text("We never share it.")]),
    error: _error)
```

`TextInput`, `FormInput`, `NumberInput`, `MoneyInput` and `DatePicker` take `title:`, `helper:` and `error:` as a
`VisualNode`, and a string is still one. The title is drawn above the field in the Label role and the
secondary colour, unless the node names its own look. The helper and the error are drawn in the caption line.
The title names the field and the helper or the error describes it, and a title that is a component of your own
(a `Row` with an `Icon` and a `Text`, say) names the field by the words it draws. A `Select` takes `hint:`, a node,
for what its closed field shows before a choice, and draws the SDK's localized word when it has none.
A `FileUpload` takes `title:` and `hint:` as nodes. A `Select` takes `title:`, `semanticLabel:` and `titleHidden:` as the fields do.

### A form that draws its own labels

*Since **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="bool LabelHidden" src="src/eQuantic.UI.Components" -->

```csharp
Text("Delivery day", TypeRole.Label),
DatePicker(day, d => SetState(() => day = d), semanticLabel: "Delivery day", titleHidden: true),
```

A form that lays its labels out itself, in a column of their own or beside each field, would show a
field's title a second time. `titleHidden:` on `TextInput`, `DatePicker` and `DateTimePicker` (both titles), or
`TitleHidden` on the component, draws nothing in the title's place. `semanticLabel:` is the name that is never
drawn, a string, and it names the field over its title: a screen reader hears it once, as a sighted reader sees the
label once. `TextInput`, `FormInput`, `NumberInput`, `MoneyInput`, `DatePicker` and `TimePicker` take `semanticLabel:`,
and `DateTimePicker` takes `dateSemanticLabel:` and `timeSemanticLabel:`. It is the way to name a field when a form
draws its labels in a cell of its own, such as a grid of labels beside a grid of fields, where a `LabelPart` beside
the field would reach every field.

A hidden title draws nothing, so the field must have a `semanticLabel`: the build refuses a hidden title with none,
with an `InvalidOperationException` that names `semanticLabel`.

### A picker is named by its drawn title

*Since **0.2.0-preview.76***  <!-- eq:since 0.2.0-preview.76 symbol="bool TitleHidden" src="src/eQuantic.UI.Components" -->

```csharp
TimePicker(_at, t => SetState(() => _at = t), title: "Pickup time", semanticLabel: "Pickup time")
DateTimePicker(_when, w => SetState(() => _when = w), dateTitle: "Day", timeTitle: "Time",
    dateSemanticLabel: "Pickup day", timeSemanticLabel: "Pickup time")
```

`TimePicker` takes `title:`, drawn above the picker as a field's title is, and `semanticLabel:`, which is never
drawn. `DateTimePicker` takes `dateTitle:` and `timeTitle:`, drawn above each half, and
`dateSemanticLabel:` and `timeSemanticLabel:`. A picker is named by the words its title draws, a component of your own included, on the web and on Photon alike.
`semanticLabel:` names it over the title. A picker with neither is named by the SDK's "Choose a time", so the app
does not repeat the title's words in `semanticLabel`.

### A picker shows the value it is handed

*Since **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="class DevelopmentNotices" src="src/eQuantic.UI.Primitives" -->

```csharp
DatePicker(_day, day => SetState(() => _day = day), title: "Day")   // handed back what it reported
```

A `DatePicker`, a `TimePicker` or a `DateTimePicker` shows the value it is handed and reports a choice
through `onChanged`, for the page to keep and hand back. A page that keeps the day and hands the picker
`null` (`DatePicker(null, ChooseDay)`) sees the field empty on every redraw while the day stays chosen
underneath. In development the picker says so: the browser's console, and a Photon app's logger in
Development, get `A DatePicker reported 7/17/2026 through onChanged and was drawn again with no date…`,
once for each mistake, and a `DateTimePicker` says it for the moment, never again for its halves. A
production page says nothing, and pays nothing for it. *How does Flutter solve it?* A controller the
page owns; React says the same of an input that turns from controlled to uncontrolled.

### A calendar starts its week where the app says

*Since **0.2.0-preview.75***  <!-- eq:since 0.2.0-preview.75 symbol="DayOfWeek? firstDayOfWeek" src="src/eQuantic.UI.Components" -->

```csharp
DatePicker(day, d => SetState(() => day = d), title: "Delivery day", firstDayOfWeek: DayOfWeek.Monday)
```

A calendar starts its weeks on the day the culture names, which is CLDR's: Sunday in pt-PT and in the United States,
Monday in most of Europe. An app whose readers count their week another way names the day with `firstDayOfWeek:` on
`Calendar`, `DatePicker` or `DateTimePicker`, without changing its culture. It starts the grid's weeks, heads its first
column and bounds the Home and End keys. Left out, it is the culture's day.

### On a phone, a date picker's calendar rises in a sheet

*Since **0.2.0-preview.75***  <!-- eq:since 0.2.0-preview.75 symbol="SheetOpener" src="src/eQuantic.UI.Components" -->

In a window narrower than 600 dp, a phone's, a `DatePicker` opens its calendar in a `BottomSheet` that rises from
the bottom edge, where a thumb reaches it. From a medium window up it opens in the panel anchored under the field.
The SDK decides by the window's size class, on the web and on Photon, and the app writes nothing: the
field stays typeable at every width, the scrim, Esc and a picked day close the sheet, and the focus goes back to the
calendar button. A screen reader hears the sheet as "Choose date": a `BottomSheet` takes `label:`, its accessible
name, which any sheet of an app's own can pass too.

### A check's state is an attribute, never its name

*Since **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="SemanticCheck" src="src/eQuantic.UI.Native.Components" -->

`Checkbox` is a `role="checkbox"` and `Switch` a `role="switch"`, each stating its state as
`aria-checked`, with `"mixed"` for the indeterminate checkbox, and only there, ARIA's own rule. The
accessible NAME is what the control is for, and it never changes when the state does (a name that
toggles reads as a different control appearing). Natively the semantics tree carries the same
answer (`SemanticCheck` Off/On/Mixed), which macOS maps onto `AXCheckBox`'s numeric value, so
VoiceOver announces the state **in the user's language**, and the SDK carries no "Checked"/"On"
strings of its own.

### A slider says what it holds

*Since **0.2.0-preview.55***  <!-- eq:since 0.2.0-preview.55 symbol="record struct AdjustableValue" src="src/eQuantic.UI.Primitives" -->

A `Slider` states its VALUE, not only its name: `aria-valuenow`, `aria-valuemin` and
`aria-valuemax` on the web, and the semantic node's value on Photon, so VoiceOver and TalkBack
announce the same string. ARIA requires `role="slider"` to carry `aria-valuenow`. When the number
is not what a person would say, `valueText` says it in words, and a reader announces those words
INSTEAD of the number:

```csharp
Slider(budget, onBudget, valueText: "R$ 400");
```

On the vocabulary it is `Adjustable.Value`, a `RangeValue(Now, Min, Max)` with an optional
`Text`, and the role follows the value: an `Adjustable` at its default role is a slider when it has
one and a `group` when it has none, which is what a focusable container the arrow keys adjust is. A
value on `Tablist` or `Radiogroup`, roles that carry none, is not emitted.

### A live region says what just changed

*Since **0.2.0-preview.56***  <!-- eq:since 0.2.0-preview.56 symbol="class LiveRegion" src="src/eQuantic.UI.Primitives" -->

Some changes have no focus to carry them: a toast appears, a banner swaps its text, a filter leaves
three results where there were forty. A screen reader says nothing about any of it unless the region
that changed announces itself. `LiveRegion` wraps the part that changes, and both realizers speak it:
`aria-live` on the web (`polite`, or `assertive` for `LiveRegionUrgency.Assertive`), and the
announcement slot of the native semantics on Photon, which is what VoiceOver and TalkBack read.

```csharp
LiveRegion(results, label: "Results");
```

`Banner` and `Toast` carry one already, so what they say is announced without the caller asking. The
announcement is computed ONCE PER CHANGE, from the frame the content is drawn in rather than from the
semantics walk: that walk answers a platform bridge whenever assistive tech is curious, which may be
never, once or three times in the same frame, and an announcement hung off it would repeat itself a
number of times nobody chose.

### A subtree is heard as one, or not at all

*Since **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="class MergeSemantics" src="src/eQuantic.UI.Primitives" -->

A row that draws a switch beside its label is two stops for a reader, a line of text and a switch with no
name, and the initials an avatar draws are read before the name the row already says. Two wrappers say what a
reader should hear, and both draw nothing and add no geometry.

`MergeSemantics` makes its subtree ONE stop, named by everything it says in reading order. When a control is
in it, the stop is the first control, with its role, its value and its state, and pressing the stop presses
it. With no control, the stop is a group named the same way. A second control stays a stop of its own.
`ExcludeSemantics` leaves its subtree out of what a reader hears, on the web and on every native bridge, and
`excluding: false` turns that off without changing the tree.

```csharp
MergeSemantics(Row(children: [Text("Wi-Fi"), Switch(_on, Toggle)]));   // one switch, named "Wi-Fi"
Row(children: [ExcludeSemantics(Avatar("JD")), Text("Jane Doe")]);      // the initials are not read
```

Wrap no control in `ExcludeSemantics`: like Flutter's, it hides everything it holds, so a control inside still
takes a press and a Tab while no reader can tell anyone it is there. On the web the merged stop names itself by
the parts it hides with `aria-labelledby`, so the browser computes the name and it changes when the text does.

A merge can also be a heading. `MergeSemantics(child, headingLevel: 2)` makes the one stop a heading of that level
(1 to 6; anything else throws), named by what its child holds, so a title that is a row of a glyph and a word, or a
logo with a label, is ONE heading. The web writes an `h2` when the child lowers to phrasing content only (text, its
runs, an inline glyph or image) and a `div` with `role="heading"` and `aria-level` when it holds a box; Photon
writes a static text with that heading level.

A title that says nothing is no heading on any target: an empty one, one of spaces, or one made only of controls, such as
an account switcher. Put a title like that in a `Group` with a `Label`, and the label is the heading, with the controls
still stops after it. A text with a link in it names the heading with all its words, and the link stays a stop after it.
*Since 0.3.0-preview.3*.

### A part names or describes what it stands beside

*Since **0.2.0-preview.75***  <!-- eq:since 0.2.0-preview.75 symbol="class LabelPart" src="src/eQuantic.UI.Primitives" -->

A dialog whose title is a row with an icon, or a field whose label is a component of the app's own, has no string to
give its name. `LabelPart` marks the part that NAMES its nearest nameable, and `DescriptionPart` the part that
DESCRIBES it, what a reader hears after the name and the state. Both draw nothing, add no geometry and are no stop of
their own, so what they hold is still read where it stands.

The nameables are a modal layer, a dialog panel, a `Group`, a `LiveRegion`, a `TextEntry`, and a checkbox, a radio or
a switch. A part reaches the nearest one around it, or the one field beside it in the same column, so a field's label
names the field and a dialog's title names the dialog. A part wins over the string a nameable carries, and the string
stays its name when the part says nothing.

```csharp
Overlay(Column(children: [
    LabelPart(Row(children: [Icon(Icons.Warning), "Delete file?"])),   // names the dialog
    DescriptionPart("It cannot be undone."),                            // describes it
]));
Column(children: [LabelPart("Email"), TextEntry(_email, SetEmail), DescriptionPart("We never share it.")]);
```

A column with one label and two fields is refused when it is drawn, on every target, rather than naming the first
field: give each field its own `Column` or `Group`. A field that carries its own `Label` is claimed against label parts only, so a title
beside it names the dialog around both, and never a control further on. A `DescriptionPart` still describes it when it
is the only control in its node and no nearer part reached it, so a dialog's description that stands in the same node
as a field that names itself describes the field, not the dialog. On the web the nameable points at the parts with `aria-labelledby` and
`aria-describedby`, so the browser computes the words and they change when the text does; on Photon its stop is named
and described by the text under the parts, and VoiceOver and TalkBack read the description after the name (TalkBack
from Android 9 on a control that is not a field).

#### A title that names only its container

*Since **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="bool namesContainer = false" src="src/eQuantic.UI.Components" -->

`LabelPart(title, namesContainer: true)` names only the container around the part, never a control beside it:
that is how a dialog's title names the dialog whatever fields stand in its column, as Flutter's
`Semantics(namesRoute: true)` names the route. The constructor and the factory both take it as an argument.

### A part takes a name of its own

*Since **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="class Semantics" src="src/eQuantic.UI.Primitives" -->

A glyph and a decoration a builder draws for the current crumb, a rating drawn as stars, a status drawn as a coloured
shape: each is a part with no words of its own, and none of the wrappers above can name it. A control is named by its
own `Label`, a group by `Group`, and a part with words is heard as one stop by `MergeSemantics`.

`Semantics` names it. The part is ONE stop, a picture named by the label, and nothing it draws is heard besides. It
draws nothing and adds no geometry, and an empty label names nothing, so the part then reads as what it holds.

```csharp
Semantics(Row(children: [Icon(Icons.Heart), Icon(Icons.Heart), Icon(Icons.Heart)]), "Rated 3 of 5");   // one picture
Semantics(Row(children: [Avatar("JD"), Icon(Icons.CheckCircle)]), "Jane Doe, online");                   // the initials are not read
```

On the web the part's host takes `role="img"` with the label, because a name written on an element whose role takes
none is read by no one. On Photon its stop is an image at the part's bounds. Wrap no control in it: a control inside would still take a press and a Tab while no reader could tell anyone it is there.
Inside a `MergeSemantics`, the part is one of the words the merge joins.

#### Among the words that name

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="? a part its author named gives that name among the words that name, a rule rather than a symbol" -->

A control with no `Label` of its own is named by what it holds, and a `LabelPart` and a `DescriptionPart` name and
describe by the words they hold. Among those words, a part its author named gives that name and nothing it holds, on the
web and on Photon alike, as a browser takes a child's `aria-label` or an image's `alt`: a `Semantics` with a label, and
an `Icon`, an `Image`, a `Vector` or a `Drawing` with one. A button that holds `Icon(Icons.Close, label: "Close")` is
"Close", and a dialog whose `LabelPart` holds `Semantics(Text("x"), "Rename")` is "Rename". What a reader passes over,
inside an `ExcludeSemantics`, gives nothing.

### A navigation says WHERE YOU ARE

*Since **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="class DestinationSemanticsTests" src="tests/eQuantic.UI.Web.Tests" -->

Drawn as a pill and a tint, the active destination is nothing at all to a screen reader: a bar would
announce its three destinations identically, "Activity, button", "Search, button", "Profile,
button". It is the one piece of state a navigation exists to carry, and none of the vocabulary's
other three spellings can say it: a destination is not PRESSED (it does not toggle), not
CHECKED (nothing is being chosen), and not SELECTED (a tab switches a panel; a destination changes
where you ARE).

So the vocabulary has `PressableRole.Destination`, and `Link.Current` beside it for the web's own
navigation idiom. `BottomNavigation`, `NavigationRail` and a `ListItem` marked `Selected` state it
for you; a hand-built sidebar of `Link`s says `Current = true` on the one that matches the route.

- **Web**: `aria-current="page"`, and only on the current one. `aria-current="false"` is legal,
  useless, and read out loud, so nine links announcing "not current" is worse than silence.
- **Native**: the semantics tree carries the bit, and each bridge reports it with the nearest word
  its platform has: the `Selected` trait on iOS, `accessibilitySelected` on macOS, `Selected` on
  Android's node info.
- **Tab order**: a destination KEEPS its Tab stop, unlike a tab or a radio. A navigation is a list
  of links, not a composite with one entry point, and a keyboard user reaching a bar expects to
  walk it.

### Tooltips reach the keyboard, and Escape dismisses them

*Since **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="DescribesAnchor" src="src/eQuantic.UI.Primitives" -->

Keyboard focus reveals a `Tooltip` exactly like hover (`:has(:focus-visible)`, focus-visible and not
focus-within, because a tooltip popping on every mouse click is in the way), the pill is a real
`role="tooltip"` the trigger points at with `aria-describedby` (a screen reader hears the hint after
the control's name without anything being revealed), and Escape hides a revealed tooltip WITHOUT
moving pointer or focus, which is WCAG 1.4.13's dismissable clause. Leaving the trigger clears the
suppression, so the next visit reveals again: Esc is a "not now", never a "never again". At rest the
pill is hidden from a reader as well as from sight, on every target, so a reader walking the page
never meets it as a line of its own.

### A trigger says whether it is open

*Since **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="public bool? Expanded" src="src/eQuantic.UI.Primitives" -->

A rotated chevron is paint, and paint says nothing to assistive tech. `Pressable.Expanded` states
the disclosure: `aria-expanded` on the web, the expanded bit of the native semantics node
(VoiceOver's "expanded"/"collapsed" on macOS). And `null` draws the same line `Selected` does:
"controls no disclosure at all" is a different answer from "controls one, currently closed". The
`Accordion`'s headers, the `Select`'s field and the `Menu`'s trigger all state it.

### Menus and selects speak their whole pattern

*Since **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="AnchorPanelRole" src="src/eQuantic.UI.Primitives" -->

An open `Menu` is a `role="menu"` of `menuitem` rows (disabled commands included, announced
dimmed rather than hidden), its trigger carrying `aria-haspopup`/`aria-controls`. An open `Select` is the
full combobox pattern: the FIELD is the `role="combobox"`, the panel a `role="listbox"` of
numbered `option` rows stating `aria-selected`. And in both, the keyboard highlight the arrows
move, which would otherwise be only paint, is stated as `aria-activedescendant` on the trigger, so a screen
reader following the keyboard hears every step. Focus itself never leaves the trigger, which is
the combobox pattern's own arrangement.

A `Select` is named by its `title`, as a `TextInput` is: drawn above the field in the Label role and the secondary
colour, a node of your own if you like, and handed to the combobox as its name, so a reader hears the title, the role
and the choice the field shows, on the web and on Photon alike. A screen reader meets the title's words where they
stand, then the combobox named by them. `semanticLabel:` is a string that is never drawn, and it names the combobox over
the title. `TitleHidden` (`titleHidden:` on the factory) leaves the title out of the drawing for a form that lays its
labels out itself, and the build refuses a hidden title with no `semanticLabel`. A title or a `semanticLabel` of
nothing but spaces is none. A combobox is never named from its content, so a `Select` with neither has no name: give
each one a title.

A `Select` groups its options: `groups` takes `OptionGroup(label, options)` values, drawn after the ungrouped
`options` and each under its heading, which a reader announces as a `role="group"` named by the label.
`selectedIndex`, `onChanged` and the arrows count in reading order across the groups, as one list, and
never stop on a heading. A group whose label is blank or that has no options is not drawn as a group: the `Select` wraps none and draws no heading, so a reader meets only its options. The heading is a `Text` with `ExcludeFromSemantics`, a reader passes over it (unless the paragraph holds a link, which is read anyway), and the group's name is heard once, as the group's own.

```csharp
Select(
    selectedIndex: i, onChanged: choose,
    groups:
    [
        new OptionGroup("Open", [.. open.Select(c => c.Name)]),
        new OptionGroup("Next", [.. next.Select(c => c.Name)]),
    ])
```

### Built-in strings live behind one seam

*Since **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol="class SdkStrings" src="src/eQuantic.UI.Components" -->

No component hardcodes a user-facing string: dismiss affordances, the search placeholder, the
find bar's labels all read `SdkStrings`, the resx-backed seam the
[localization track](Localization) fills per culture. The set holds no toggle announcements
("Checked", "On"): a check's state is `aria-checked`, and the platform announces state in the user's
language, which no resx of ours could match.

## ContextTarget and ContextMenu: a menu asked for anywhere

*Since **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="class ContextTarget" src="src/eQuantic.UI.Primitives" -->

A `ContextTarget` wraps any node, a row, a card, a paragraph or a chart, and hears a person ask for its menu: a
right-click (a Control-click on a Mac), a finger held still for half a second, or the menu key or Shift+F10 with
the focus inside it. `onRequested` gets a `ContextRequest` whose `At` is where the pointer asked, in the target's
own box, or null when the keyboard did. Targets nest, and the innermost one answers alone; a disabled one answers
nothing, and a text field inside one keeps its own menu. On the web the browser's own menu stays out only where a
target answers.

`ContextMenu` is the ready-made composition: the `Menu`'s panel, keys and choice, opened where the pointer asked
or under the child when the keyboard did.

```csharp
ContextMenu(
    FileCard(file),
    [new MenuItem("Rename"), new MenuItem("Delete") { Destructive = true }],
    index => Run(file, index))
```

For another look, compose the blocks it is made of: a `ContextTarget` under an `Anchored` whose `At` is the
request's point opens any panel there.

In a composite that keeps the focus on its one stop and names its active item (a tree, a grid), the menu key and
Shift+F10 reach the target around that item: a `ContextTarget` per row gives every row of a tree its own menu.

Scope: a reader's own "show menu" action is not offered yet.

## Listener: the raw pointer over any subtree

*Since **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="class Listener" src="src/eQuantic.UI.Primitives" -->

A `Listener` wraps any node and hears the pointer over it, in its own coordinates: `onPointerDown`,
`onPointerMove`, `onPointerUp`, `onPointerCancel`, `onPointerHover` (a mouse or a pen with nothing pressed, never a
finger) and `onPointerScroll` (a wheel or a trackpad). Each gets a `PointerEvent` with the `Position` in the
listener's box, the `Kind` of device, the `Buttons` held (`PointerButtons`, Flutter's constants), the `Modifiers`,
which `Pointer` it is, and a scroll's `ScrollDelta`. A press is followed to its up or its cancel wherever it goes,
so a drag that leaves the box still reports. A listener only listens: a button inside it still presses and a
scroll view still scrolls.

`behavior` says where it hears, as Flutter's `HitTestBehavior` does. `DeferToChild`, the default, hears only where
its child draws or answers (a text, an icon, an image, a box with a fill, a border or a shadow, a control, a
field), so a column's gap is not its own. `Opaque` hears anywhere in its box and hides the listeners behind it.
`Translucent` hears anywhere in its box and lets the listeners behind it hear too. A gap that resizes a pane is
an empty box, so it is opaque:

```csharp
Listener(
    Box(new BoxStyle { Width = Space.S4, Height = 440, Cursor = PointerCursor.ColResize }),
    onPointerDown: e => _grabbedAt = e.Position.X,
    onPointerMove: e => SetState(() => _treeWidth += e.Position.X - _grabbedAt),
    behavior: HitTestBehavior.Opaque)
```

Scope: Photon reports one pointer, as its shells deliver one, and a secondary click as its down and its up at
once. A behaviour decides which listeners hear, never who takes a press: an opaque listener hides the listeners
behind it and not a button.

### Holding the pointer for a drag

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="public bool HoldsPointer" src="src/eQuantic.UI.Primitives" -->

Each `PointerEvent` also carries its `Delta`, Flutter's `delta`: how far the pointer moved since its previous event,
in dp. It is zero on a down, an up, a cancel and a scroll.

A view that orbits, or a value dragged sideways, should keep going when the cursor would reach the screen's edge.
With `holdsPointer: true`, a mouse press on the listener holds the pointer once it travels past
`Touch.PressCancelSlop`, until the press ends. While the pointer is held:

- the cursor hides;
- the moves keep coming past the edge;
- each `Position` is where the pointer would be had the screen no edge.

When the hold ends, the cursor shows again where it began. A click is never held, and neither is a finger or a pen.

```csharp
Listener(
    viewport,
    onPointerDown: _ => _orbitAtDown = _orbit,
    onPointerMove: e => SetState(() => _orbit += e.Delta.X * 0.4f),
    onPointerCancel: _ => SetState(() => _orbit = _orbitAtDown),
    behavior: HitTestBehavior.Opaque,
    holdsPointer: true)
```

Escape ends the hold as a cancel. Every listener that followed the press hears `onPointerCancel` and nothing more of
it, so an orbit goes back to where it was, as Blender's does. The system taking the pointer away (the window losing
it) ends the hold the same way.

Each target holds the pointer in its own way:

- the browser through its pointer lock;
- Windows by parking the hidden cursor at the window's centre and bringing it back after each move;
- macOS by detaching the cursor from the mouse.

A browser that refuses the lock leaves the drag unheld, with its deltas: a frame not allowed to take it, or a request
right after the person left one. A phone leaves it unheld too.

## RawGestureDetector: a gesture of the app's own

*Since **0.2.0-preview.73***  <!-- eq:since 0.2.0-preview.73 symbol="class RawGestureDetector" src="src/eQuantic.UI.Primitives" -->

A gesture the catalog does not ship is a class the app writes in C#, deriving from `GestureRecognizer`, with
Flutter's protocol and names. `IsPointerAllowed` says which pointers it wants. `AddAllowedPointer` starts following
one, and may `StartDeadline`. `HandleEvent` hears each move, up and cancel, in the detector's box.
`Resolve(GestureDisposition.Accepted)` asks for the pointer and `Rejected` lets it go, and `DidExceedDeadline`,
`AcceptGesture` and `RejectGesture` say what happened. Each `PointerEvent` carries its `TimeMs`, so a recognizer can
measure a velocity.

A `RawGestureDetector` wraps any node and hosts recognizers through their factories:

```csharp
RawGestureDetector(card, [
    new GestureRecognizerFactoryWithHandlers<HoldThenDrag>(() => new(), drag =>
    {
        drag.OnHeld = () => SetState(() => _lifted = true);
        drag.OnMoved = offset => SetState(() => _carried = offset.X);
    }),
])
```

The recognizer outlives a rebuild: `create` runs once for the detector's place, and `initialize` hands it each
build's callbacks. A factory of another type at the same place makes a new one, as Flutter's `canUpdate` does.

Every recognizer under a pointer competes for it in one arena with the SDK's own gestures: a button's press, a drag,
a sortable list's pick-up, a context hold, a scroll view's or a table's pan. Each keeps its own rule for when it
moves (a press wins only at the up, a drag once it travels past its slop), and the first to ask wins. At the up with
nothing decided the innermost wins, so a tap on a button inside a detector still presses it. A screen with no
detector is untouched by any of it.

On Photon the arena is Flutter's whole: a scroll view's pan waits, so a hold that accepted keeps the list from
moving. In the browser the scroll is the browser's: it pans by its own slop and cancels the pointer, which every
member then loses. A recognizer takes the pointer from it only by accepting before it pans, as a hold always can,
since the finger is still. Once a recognizer has won, the page does not scroll, select text or open its menu under
the drag, and a press that lost presses nothing.

Scope: one pointer at a time. An arena is not held open past the up, so there is no double tap yet. A text field,
a code editor and a sheet take the press at once and are not members.

The dashboard's `/gestures` screen shows it: cards in a scrolling list that a hold lifts and a drag carries sideways.

### A link is a member too

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="? the tap of a link became a press of the arena, which is a behaviour and has no name" -->

The tap of a `Link`, and of a run of text that links, competes in the arena as a button's press does. A tap on a link
inside a detector still follows it, and a gesture that wins follows nothing, wherever the pointer comes up. A control
inside the link keeps its own tap, and a disabled one keeps the tap from the link.

## Focus: a component holds the keyboard

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class FocusNode" src="src/eQuantic.UI.Primitives" -->

The keyboard focus is an object a component holds, with Flutter's names. A `FocusNode` lives in a field, as a
controller does, and outlives every rebuild. Handed to a `Focus` around any child, it stands for that child's focus
on the web and on Photon:

- `RequestFocus()` gives the keyboard to the child's first stop, and `Unfocus()` takes it away.
- `NextFocus()` and `PreviousFocus()` move it to the stop Tab and Shift+Tab would reach from where it is.
- `HasFocus` is true while any stop under the `Focus` holds the keyboard, and `HasPrimaryFocus` while a stop the node
  owns does (the stops no inner `Focus` owns).
- `Changed` is raised whenever either answer changes, and the `Focus`'s `onFocusChange` is called with `HasFocus`,
  outermost first, whatever moved the keyboard: Tab, a press, a request, the browser, or the control leaving the tree.

```csharp
public sealed class FileSearch : StatefulComponent
{
    private readonly FocusNode _query = new();
    private readonly FocusNode _firstResult = new();
    private readonly FocusScopeNode _results = new();
    private string _text = "";
    private string _status = "";

    public override VisualNode Build(ComponentContext context) =>
        Column(gap: Space.S3, children:
        [
            Focus(focusNode: _query, child: TextInput(_text, value => SetState(() => _text = value), title: "Search")),
            Button("Show results", onPressed: () => _firstResult.RequestFocus()),
            FocusScope(node: _results, traversalEdgeBehavior: TraversalEdgeBehavior.ParentScope,
                child: Column(children:
                [
                    Focus(focusNode: _firstResult,
                        onFocusChange: hasFocus => SetState(() => _status = hasFocus ? "README.md" : ""),
                        child: Button("README.md", Variant.Ghost)),
                    Button("LICENSE", Variant.Ghost),
                ])),
            Text(_status),
        ]);
}
```

- **A request waits for the write.** `RequestFocus()` takes effect after the next write of the tree, so a control the
  same state change removes is gone before the keyboard moves: a rename field closed by Enter, then the list takes the
  keyboard back. Of two requests before one write the later wins, and a request made before any `Focus` has shown the
  node is honoured when one first does. A request scrolls nothing, as Flutter's does: the stop takes the keyboard
  where it is, and a text field brings its caret into view; Tab, `NextFocus()` and `PreviousFocus()` bring the stop
  they reach into view. `Unfocus()` before the write cancels the node's own request.
- **The knobs.** `Focus(canRequestFocus: false)` keeps its child out of Tab and out of every request.
  `Focus(skipTraversal: true)` keeps it out of Tab only: `RequestFocus()` still reaches it. `autofocus: true` asks for
  the keyboard once, when the position is first built, and not when its scope already holds the keyboard. Of several
  built together, the first in the tree's order takes it. A knob given a value is written onto the node at every
  build; left null, the node's own value stands.
- **A `Focus` around no control** makes its child a stop of its own, which Tab reaches and a `FocusScoped` shortcut
  inside it answers for: a panel that takes Delete. A `Focus` around several controls is a group, and its request
  lands on its first control. A disabled control still counts as one, so a `Focus` around a disabled field is no stop
  and Tab goes past both. A node that may not take the keyboard makes no stop, and a press does not focus it.

### A field's focus is a node

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="FocusNode FocusNode { get; }" src="src/eQuantic.UI.Primitives" -->

Whatever a person types into has its focus from a `FocusNode` too. `TextInput`, `FormInput`, `NumberInput`, `MoneyInput`,
`DatePicker`, `DateTimePicker` and `SearchField` take `focusNode:` and `autofocus:`, a `TextEntry` takes its own from the
`Focus` around it, and a code editor and a sheet hold one ([Code Editor](CodeEditor#the-editors-focus-is-a-node),
[Spreadsheet](ListsAndData#spreadsheet-the-editable-grid)). A `Focus` around a field hears it take the keyboard and leave it:

```csharp
public sealed class SignIn : StatefulComponent
{
    private readonly FocusNode _email = new();
    private string _address = "";
    private string _problem = "";

    public override VisualNode Build(ComponentContext context) =>
        Column(gap: Space.S3, children:
        [
            Focus(onFocusChange: hasFocus => { if (!hasFocus) Check(); },
                child: TextInput(_address, value => SetState(() => _address = value), "Email", focusNode: _email, autofocus: true)),
            Text(_problem),
            Button("Sign in", onPressed: Submit),
        ]);

    private void Submit()
    {
        Check();
        if (_problem != "") _email.RequestFocus();
    }

    private void Check() => SetState(() => _problem = _address.Contains('@') ? "" : "An email address has an @ in it.");
}
```

- **An autofocus never interrupts typing.** A control that appears with `autofocus: true` takes the keyboard from a button,
  and leaves it with a field, a code editor or a sheet of its scope that has it. An app that shows a field while the person
  types in another, and wants the keyboard there, calls the field's `RequestFocus()`.
- **The caret.** Tab into a field of one line selects its text, and a field given the keyboard for the first time by a
  request or an autofocus has its caret at the end of it. A field that selects on focus selects in both.
- **A disabled field** cannot take the keyboard, and neither can one inside `Focus(canRequestFocus: false)`.
- **While another window has the keyboard** no node has the focus: `HasFocus` is false and `onFocusChange` hears it, and the
  node has it back when the window does. A phone's app keeps it, as Flutter's does.

### One walk, and its edges

Tab, Shift+Tab, `NextFocus()` and `PreviousFocus()` move the keyboard by one rule, written once and run by both
targets: the stops of the innermost `FocusScope` around the focused one, in the target's order (Photon's paint order,
the web's document order). Past a scope's last stop, or before its first, its `TraversalEdgeBehavior` decides:

- `ClosedLoop`, a `FocusScope`'s default, wraps inside the scope.
- `ParentScope` goes on in the enclosing scope, from the scope's place: Tab from the last result reaches what follows
  the results.
- `Stop` leaves the keyboard where it is.

A `FocusScopeNode` holds the scope's `TraversalEdgeBehavior` and its `FocusedChild`; `RequestFocus()` on it focuses that
child, or the scope's first stop. A scope given no node gets one kept at its place. An open, modal layer (`Dialog`,
`Drawer`, `BottomSheet`) is a closed-loop scope of the same walk, which is how the keyboard stays inside it.

The root's edge is each target's:

- **On Photon** the walk wraps: Tab from the window's last control reaches its first.
- **On the web** it leaves the page: past the last control the browser's own Tab takes the keyboard out of the page, as
  it does on any page. A Tab a focused control consumes, a code editor's indent, moves nothing.
- **On the web the first Tab is the browser's.** With nothing focused and no dialog open, Tab goes from where the
  person is (a click in the page's text, a link to a section, a return from the browser's bar), in the page's order,
  skipping the controls the walk skips. From there the walk drives, as everywhere else.
- **Content the SDK does not own** stays reachable on the web, in the order the browser's own Tab takes: an
  `HtmlElement`'s raw `input` or link, an `iframe`, whose own document the browser's Tab walks before coming back, and a
  native `select`.

### Moving by direction

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="bool FocusInDirection" src="src/eQuantic.UI.Primitives" -->

`FocusInDirection(TraversalDirection)` moves the keyboard to the nearest stop above, to the right of, below or to the
left of the one that has it, among the stops of its scope, after the next write, as `NextFocus()` does. The decision is
the one manager's on both targets, made from where each stop is drawn, as Flutter's directional policy makes it:

- a stop counts when its centre lies past the focused stop's edge that way;
- the stops in the focused one's column (going up or down) or its row (going left or right) win, the nearest first;
- with none there, the stop whose nearer edge is closest across the move wins.

Down from a keypad's 7 reaches the wide 0 under it, which Tab's order never would. Up right after Down takes the same
path back, to the key Down left, while the keyboard stays where Down put it: a press or a Tab in between starts the
history again. With nothing focused, the first stop that way takes the keyboard, the topmost going down.

Nothing binds the arrows by default. On every target they already belong to what has the keyboard (a list's rows, a
slider, a field's caret), and on the web to the page's scroll. A component binds them where its layout has two
dimensions:

```csharp
public sealed class Keypad : StatefulComponent
{
    private static readonly string[] Names = ["1", "2", "3", "4", "5", "6", "7", "8", "9", "0"];
    private readonly FocusNode[] _keys = [.. Names.Select(_ => new FocusNode())];
    private string _typed = "";

    public override VisualNode Build(ComponentContext context)
    {
        VisualNode keypad = Column(gap: Space.S2, children:
        [
            Row(gap: Space.S2, children: [KeyCap(0), KeyCap(1), KeyCap(2)]),
            Row(gap: Space.S2, children: [KeyCap(3), KeyCap(4), KeyCap(5)]),
            Row(gap: Space.S2, children: [KeyCap(6), KeyCap(7), KeyCap(8)]),
            KeyCap(9),
        ]);
        keypad = Shortcut(keypad, KeyChord.ArrowUp, () => Move(TraversalDirection.Up), focusScoped: true);
        keypad = Shortcut(keypad, KeyChord.ArrowRight, () => Move(TraversalDirection.Right), focusScoped: true);
        keypad = Shortcut(keypad, KeyChord.ArrowDown, () => Move(TraversalDirection.Down), focusScoped: true);
        keypad = Shortcut(keypad, KeyChord.ArrowLeft, () => Move(TraversalDirection.Left), focusScoped: true);
        return Column(gap: Space.S3, children:
        [
            FocusScope(keypad, traversalEdgeBehavior: TraversalEdgeBehavior.ParentScope),
            Text(_typed),
        ]);
    }

    private VisualNode KeyCap(int key) =>
        Focus(focusNode: _keys[key],
            child: Button(Names[key], Variant.Secondary, onPressed: () => SetState(() => _typed += Names[key])));

    private void Move(TraversalDirection direction)
    {
        foreach (var key in _keys)
        {
            if (!key.HasPrimaryFocus) continue;
            key.FocusInDirection(direction);
            return;
        }
    }
}
```

The keypad's scope says `ParentScope` for Tab, so Tab goes on past the last key. A `FocusScope`'s default wraps Tab
inside it, as a dialog wants, and would keep the keyboard in the keypad.

When no stop of the scope lies that way, its `DirectionalTraversalEdgeBehavior` decides:

- `Stop`, the default, as Flutter's, leaves the keyboard where it is, and `FocusInDirection` answers false.
- `ClosedLoop` lands on the farthest stop the other way.
- `ParentScope` goes on among the stops of the scope around, the page being the scope around an outermost one.

`FocusScope(directionalTraversalEdgeBehavior: …)` sets it, as `traversalEdgeBehavior` sets Tab's. A modal layer keeps
the move inside it. The dashboard's `/focus` screen has a keypad whose arrows move the keyboard by direction.
