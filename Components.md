# Components

> 🌐 This page in: **English** · [Português](Components-pt-BR) · [Español](Components-es) · [Français](Components-fr) · [Deutsch](Components-de)

The component library (`eQuantic.UI.Components`) is **write-once**: every component is authored
once in C# against the abstract vocabulary in `eQuantic.UI.Primitives`, and realized per target,
DOM + CSS on the web, GPU pixels through [Photon](Photon) on native. Not "two similar APIs",
literally the same class. The architecture (layers, realizers, hydration parity) is documented in
[Write-Once Components](WriteOnceComponents).

## The component model

| Type | Description |
|------|-------------|
| `StatelessComponent` | Depends only on its properties. Override `Build(ComponentContext)` to return the tree. |
| `StatefulComponent` | Holds persistent internal state; `SetState` triggers a rebuild. |

`ComponentContext` is the mode-free door everything target-dependent comes through: the theme,
[Density](DesignSystem), text measurement (`MeasureText`/`MonoAdvance`), and capability services
taken by constructor (`IThemeController`, `ITextClipboard`, device capabilities). Components author
**tokens, never resolved colors**, so one built tree realizes in light or dark.

Events are typed properties (`OnPressed`, `OnChanged`, `OnSelectionChanged`, …) carrying C#
delegates; the same handler runs on both targets.

> The low-level web layer (`HtmlElement`, `ClassName`, `DynamicElement`) still exists for
> web-only escape hatches. See [Styling](Styling).

## A component may be written over a base of your own

A component's base does not have to be `StatelessComponent` or `StatefulComponent` directly. A base
of your own (holding a shared frame, shared padding, a prefetch several pages repeat) is an
ordinary thing to write, and everything the subclass declares crosses into its twin: constructors,
fields, properties, instance methods, static methods and `[ServerAction]` stubs.

```csharp
public abstract class CardBase : StatelessComponent
{
    protected VisualNode Frame(VisualNode child) =>
        Box(new BoxStyle { Padding = EdgeInsets.All(Space.S4) }, child);
}

public sealed class Tile : CardBase
{
    public Tile(string caption) => Caption = caption;

    public string Caption { get; init; }

    public override VisualNode Build(ComponentContext context) => Frame(Text(Caption));
}
```

Two `Build` cases, and a reader meets both immediately:

- **The child overrides `Build`.** Its twin carries that `build` and every member the body reaches,
  inherited ones included.
- **The child does not, and inherits the base's.** Its twin carries no `build` at all, and the
  prototype chain answers: the base's is the one that runs.

An abstract base that declares members and no `Build` is emitted with those members, so a child
calling into it finds them there.

What a base may NOT carry is a `[ServerAction]`. The server registers an action under the name of
the CONCRETE component (it skips abstract types and walks inherited methods), so an action declared
on the base would be invoked under an id nothing serves, and the page would get "action not found"
with no error on either side. `EQ2012` refuses the shape: declare the action on the concrete
component. On the component itself a `[ServerAction]` is fine whether it is stateful or stateless.

## Catalog

**Actions & inputs**: `Button`, `IconButton`, `TextInput`, `SearchField`, `Checkbox`, `Switch`,
`RadioGroup`, `Select`, `Slider`, `Stepper`, `NumberInput`, `MoneyInput`, `SegmentedControl`.

**Surfaces & display**: `Card`, `Divider`, `Badge`, `Chip`, `Avatar`, `Banner`, `ProgressBar`,
`EmptyState`, `Skeleton`.

**Navigation**: `Tabs`, `AppBar`, `BottomNavigation`, `NavigationRail`, `Breadcrumb`, `Pagination`,
`PageIndicator`, `Menu`, `Drawer`. The bar and the rail are the SAME destinations for two window
widths: hand one `NavItem` list to both inside an `AdaptiveNode` and the shell follows the window,
bar under a phone and rail down the leading edge of a tablet, with no listener and no second state.
The bar takes 3-5 destinations, the rail 3-7 (it is taller than a bar is wide); past that the answer
is a `Drawer` on either. The bar's title, leading slot and actions, and a destination's icon, are nodes, not strings or catalog glyphs ([Navigation takes your own content](#navigation-takes-your-own-content)).

*Since **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="class NavigationRail" src="src/eQuantic.UI.Components" -->

The bar and the rail share the destination MODEL and not their metrics: the handoff gives each its
own (B4: a 56×26 pill, a Md 24 glyph, an 11/700 label; C16: a 52×30 pill in an 80×56 cell, Dense 20,
a Caption 12 that goes to 700 when selected, and a 1dp border on the trailing edge). The rail had
been built from the bar, so it was the bar stood on its side, and three shells drew the edge it now
paints itself.

*Since **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="class NavigationHandoffFidelityTests" src="tests/eQuantic.UI.Web.Tests" -->

The rail's destinations sit where `Alignment` says (Material's top by default, centre under a
header). It takes the vocabulary's own `MainAlign` rather than a rail-shaped enum, and it waited on
a transpiler slice, not a design one: a component forwarding its enum property into a vocabulary
slot needed that property to reach the twin as a UNION and not as a bare string.

*Since **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="TheRailsDestinationsSitWhereTheAppSays" src="tests/eQuantic.UI.Web.Tests" -->

`ListDetail` is the third shape, and the first component in the catalog that is itself ADAPTIVE: a
list beside a detail on a wide window, one pane at a time on a phone.

*Since **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="class ListDetail" src="src/eQuantic.UI.Components" -->

The app owns the DATA: a builder for the list, and one for the detail once something is chosen. The
component owns the RULE, which is the part every app was about to write again, and would have
written twice, because the two widths look like two different screens and are not:

```csharp
new ListDetail(
    list: () => Inbox.List(_selected, index => SetState(() => _selected = index)),
    detail: _selected is { } chosen ? () => Inbox.Detail(context.Theme, chosen) : null,
    onBack: () => SetState(() => _selected = null))
{
    ListTitle = "Inbox",
    Title = _selected is { } open ? Inbox.Items[open].Title : null,
    Placeholder = EmptyState(Icon(Icons.Mail), "Pick a message",
        "Choose one on the left and it opens here."),
}
```

One field answers both shapes. On a phone `Detail` being null is a PLACE: the list is the screen,
and back un-chooses; past `TwoPaneFrom` (840dp, the spec's Expanded class) it is only an absence,
filled by `Placeholder`. The back affordance is drawn on the compact pane ONLY: wide, both panes are
visible, and a control returning you to something you can see is how an adaptive layout reads as
broken. `dotnet new equantic-native --shell list-detail` scaffolds exactly the call above.

The compact detail answers BACK: it binds Escape to `OnBack`, the key a desktop closes a layer with
and the one Photon's Android shell sends its back gesture to ([Photon](Photon#the-system-back)), so
on a phone back leaves the detail for the list, and in a narrow browser window Escape does the same.
Nothing else binds it: wide, both panes are on screen, and with the list on screen back is the
system's, which leaves the app.

One honest fence, about the compact pane swap, which is a navigation and not just a re-layout:
keyboard focus stays where it was rather than moving into the pane that arrived (the vocabulary has
no target-neutral "focus this subtree" yet).

**Overlays**: `Dialog`, `Toast`, `BottomSheet` (drag-to-dismiss), `Popover`, `Tooltip`
(hover-revealed, pointer-only, zero JS).

**Lists & data**: `List`/`ListItem`, `ListView` (recycling, below), `Accordion`, `Table`,
`DataTable`, [`TableView`](TableView) (a window onto a grid on two axes), `Spreadsheet` (below),
`TreeView` (a tree that loads as it opens, below).

A row is 52 / 68 / 88 tall for one, two and three lines (`SubtitleLines = 2` asks for the third,
which exists so a settings subtitle can take a second sentence), and the `List` insets each divider
to where the row ABOVE starts its text, 16 + leading + gap, so a hairline never cuts across an
icon. It derives that from the slot: an `Icon` carries its size and an `Avatar` its tier, and only a
slot the app built itself has to state a `LeadingWidth`.

*Since **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="class ListHandoffFidelityTests" src="tests/eQuantic.UI.Web.Tests" -->

One fence, named because it is a gap and not a preference: a SELECTABLE list is still a row of
individual tab stops, not one stop with ↑/↓ and Space. `ListItem.Selected` therefore states
`aria-current="page"` (a navigation destination) and not `aria-selected` on a `listbox`: the roving
stop belongs to the container, and until `List` composes it, an `option` row would leave the tab
order with nothing to put it back.

**Touch interaction**: `PullToRefresh`, `SwipeableRow`. A row that rests open keeps the transform
its own box draws, its hover's included: the offset is the individual `translate` the browser applies
together with `transform`, as Photon composes the two, and a swipe that ends short of opening glides
home (*since 0.2.0-preview.61*).

**Code**: `CodeBlock` (read-only) and `CodeEditor` (caret, selection, keyboard). The full model
and both surfaces are documented on the [Code Editor](CodeEditor) page.

Each component ships with web realizer pins, native golden images (light + dark), pinned
transpiled fixtures executed in vitest, and the live showroom (`/` and `/shared` in
DefaultUIDashboard: SSR + hydration identity + interaction verified end-to-end by the Playwright
suite). Systems shipping alongside the library: the state-transition motion system (Presence
enter/exit), the pointer pipeline (hover, drag-to-dismiss with slop/cancel/glide), the scroll
compositor (real `Pinned` pinning), anchored overlays, and modal focus management (below).

## The interaction contract

The design system's interaction contract (spec §10) is implemented by the realizers, so every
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

`Button`, `FormSubmit` and `Chip` take a `child`, and `Checkbox` and `RadioGroup` a `title`, each a node: a string as
before, or a row with an icon, a badge or a component of the app's own. A text that names no look of its own is drawn
as the control's label always was, and an `Icon` at the size the control's own icons take.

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
`actionTitle` its revealed action shows. A string works as before, and a text that names no look of its own is drawn as
the row's title, its caption, the section's header or the action's words always were.

```csharp
ListItem(Row(gap: Space.S1, children: [Text("Inbox"), Badge(3)]), "3 new", onPressed: Open)
new AccordionItem(Row(gap: Space.S2, children: [Icon(Icons.Info), Text("Shipping")])) { Content = details }
new SwipeableRow(row, actionTitle: "Archive", Icons.Check, onAction: Archive)
```

A pressable row, a section's header and a revealed action are named by the words of their content, on the web and on
Photon. A row is read by its title and its subtitle together, as Flutter's `ListTile` merges them.

### A dialog, a notice, a tooltip or an avatar shows the app's own content

*Since **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="public VisualNode Message" src="src/eQuantic.UI.Components" -->

What these components show is a node, a row with an icon, a bold amount or a component of the app's own, and a string
works as before. A `Dialog` takes `title`, `content` and `actions`, a `DialogAction` its `Child`, a `Toast` its
`content` and its `action`, a `Banner` its `title` and `content`, a `Tooltip` its `message`, an `EmptyState` its
`icon`, `title` and `content`, and an `Avatar` its `child`. Each text that names no look of its own is drawn in the look
the component always gave it, and a node that names its own look keeps it.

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

*Since **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="data-eq-initial-focus" src="src/eQuantic.UI.Web" -->

The layer also says its NAME (`Overlay.Label`, since the `Dialog` passes its title as `aria-label`), a
destructive confirm is a `role="alertdialog"` announced assertively (`Overlay.Alert`), and the
initial focus prefers the SAFE action: the `Dialog` marks its Ghost button
(`Button.InitialFocus`), so Enter pressed on reflex cancels instead of destroying.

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

*Since **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="bool focusScoped = false" src="src/eQuantic.UI.Components" -->

The `Shortcut` factory takes both, `focusScoped:` and `enabled:`, as its constructor does, so a screen passes
them as arguments and never sets them in an initializer.

Of two shortcuts of one chord where one wraps the other, the inner one answers, on the web and on
Photon, as the shortcuts nearest the focus answer first in Flutter: in a dialog, the find bar's
Escape closes the bar, and the next Escape closes the dialog.

A binding of Escape waits for the code editor or the spreadsheet the keyboard is in, on the web and
on Photon, while it has something of its own to close: a completion list, a card, a snippet being
walked, a second caret, a cell being edited. In a dialog, Escape closes the list or cancels the edit
and the dialog stays open; the next Escape closes the dialog. Every other chord still answers before
the editor, so a palette's ⌘K is the app's inside it too, and Android's back closes the dialog
whatever the editor holds.

### Fields tell assistive tech their name, and their error

*Since **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol=".eq-desc" src="src/eQuantic.UI.Web" -->

`TextInput` gives the entry its `title` as the accessible name, its helper/error caption as the
accessible *description* (associated via `aria-describedby`), and error-ness as `aria-invalid`. The
caption line under the field is a live region on every target, there from the first frame, so a
message that appears in it is announced once, and a reader walking the page meets it once. What a
screen reader hears is exactly the string the sighted user reads. `SearchField` and the code
editor's find bar promote their placeholder to a real name: a placeholder vanishes under text, so it
never substitutes for one.

On Photon the error-ness is the field's state too (#1967): AppKit reads it as `AXInvalid`, which is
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
for what its closed field shows before a choice, and draws the SDK's localized word when it has none. It was
`placeholder:`. A `FileUpload` takes `title:` and `hint:` as nodes. A `Select` takes `title:`, `semanticLabel:` and `titleHidden:` as the fields do.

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

`TimePicker` takes `title:`, drawn above the picker as a field's title is, and `semanticLabel:`, which was its
`label:` and was never drawn. `DateTimePicker` takes `dateTitle:` and `timeTitle:`, drawn above each half, and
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
column and bounds the Home and End keys. Left out, it is the culture's day, as before.

### On a phone, a date picker's calendar rises in a sheet

*Since **0.2.0-preview.75***  <!-- eq:since 0.2.0-preview.75 symbol="SheetOpener" src="src/eQuantic.UI.Components" -->

In a window narrower than 600 dp, a phone's, a `DatePicker` opens its calendar in a `BottomSheet` that rises from
the bottom edge, where a thumb reaches it. From a medium window up it opens in the panel anchored under the field,
as before. The SDK decides by the window's size class, on the web and on Photon, and the app writes nothing: the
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
VoiceOver announces the state **in the user's language**, which is why the old "Checked"/"On"
strings left the SDK entirely.

### A slider says what it holds

*Since **0.2.0-preview.55***  <!-- eq:since 0.2.0-preview.55 symbol="record struct AdjustableValue" src="src/eQuantic.UI.Primitives" -->

A `Slider` states its VALUE, not only its name: `aria-valuenow`, `aria-valuemin` and
`aria-valuemax` on the web, and the semantic node's value on Photon, so VoiceOver and TalkBack
announce the same string. ARIA requires `role="slider"` to carry `aria-valuenow`, and every slider
before this release announced its label and nothing else. When the number is not what a person
would say, `valueText` says it in words, and a reader announces those words INSTEAD of the number:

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
none is read by no one. On Photon its stop is an image at the part's bounds. Use it outside any control, and wrap no
control in it: a control inside would still take a press and a Tab while no reader could tell anyone it is there.
Inside a `MergeSemantics`, the part is one of the words the merge joins. Keep it out of a `LabelPart` and a
`DescriptionPart` for now: Photon does not yet read a named part among the words that name a dialog, a group or a
field, while the web does (#2096).

### A navigation says WHERE YOU ARE

*Since **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="class DestinationSemanticsTests" src="tests/eQuantic.UI.Web.Tests" -->

A bar announced its three destinations identically, "Activity, button", "Search, button",
"Profile, button", because the active one was a pill and a tint, which is nothing at all to a
screen reader. It is the one piece of state a navigation exists to carry, and none of the three
spellings the vocabulary had could say it: a destination is not PRESSED (it does not toggle), not
CHECKED (nothing is being chosen), and not SELECTED (a tab switches a panel; a destination changes
where you ARE).

So `PressableRole.Destination` joined the set, and `Link.Current` beside it for the web's own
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
[localization track](Localization) fills per culture. The set SHRANK in preview.29: the old
toggle announcements ("Checked", "On") left when a check's state moved into `aria-checked`, because
the platform announces state in the user's language, which no resx of ours could match.

## Typed values: a field for each kind of value

A value that has a type is never typed into a free text box. The field says what it takes, and each
target gives the person the keyboard, the autofill and the reading that kind needs.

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
they take a negative value, so a field that is never negative says `min: 0` (in 0.2.0-preview.78 a field
with no `min` kept the pad).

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
  answers `Text(labels[i])` draws as the tab did. The part's text stays its accessible name, so an icon-only
  crumb names itself with the icon's `label`. `AppBar`, `Pagination` and `PageIndicator` repeat nothing of
  yours and take no builder.
- **Three new factories.** `Breadcrumb`, `Pagination` and `PageIndicator` were reached only with `new`; each now
  has the `UI` factory that mirrors its constructor. In a file that imports the declarative surface they shadow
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
still compiles, and `AppBar(Text("Inbox"))` says the same. The bar keeps its chrome and hands the title its colour,
its type and one line, and everything it draws its ink and the icon size, so a node you pass draws as the string did.
Actions are any nodes and the bar caps nothing: Material's guidance of three, then an overflow menu, stays in the
doc comment as guidance and the constructor no longer throws on a fourth.

The title stays the screen's level-1 heading, whatever it holds: the bar wraps it in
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

## ListView: the recycling list

A list that only BUILDS the rows you can see: give it a count, a fixed per-item extent and a
builder by index, and it materializes the visible window plus an overscan margin. The rest of the
list is two spacers, so layout (and the scrollbar) see the true content height while ten thousand
rows cost what a screenful costs. Write-once: the same C# runs on Photon and on the web.

```csharp
new ListView(count: 10_000, itemExtent: 44, itemBuilder: i => RowFor(i))
{
    Width = SizeValue.Fill,
    Height = SizeValue.Fill,   // the list is a WINDOW, give it one
}
```

The window converges rather than blocks: the first frame builds against a viewport guess, the
realized frame reports the true viewport and offset through the ScrollView's out-channels
(`OnScrolled` / `OnViewportChanged`, wired on both targets), and the next frame builds the
corrected window. Pixels scroll without a rebuild; state only changes when a row crosses the
overscan margin. Scope (v1): vertical lists with a fixed `ItemExtent`; variable extents are not
included.

Layout rules that make windows work everywhere (SDK invariants, not app chores):

- The app shell's `#app` frame has EXACT viewport height (`height: 100dvh`, grid, children
  `min-height: 0`): an APP page (root `Height = Fill`) resolves to exactly one viewport and
  scrolls internally; a DOCUMENT page (auto-height root) overflows the frame and the body
  scrolls as a document always does.
- A `ScrollView` without an explicit `Height` defaults to `height: 100%` on web, because a scroll
  view IS the window its parent gives it, never its content (native parity: the realizer hands it
  layout bounds and clips always). On Photon a scroll view hugging an axis its parent stretches takes
  the stretched size, as that `height: 100%` does.
- A `ScrollView` with `FillViewport` stretches its content to its viewport on both axes, and the
  content scrolls only where it is longer; a size the content states, a fixed one or the window's,
  stands. It is decided in the layout
  that sizes the viewport, never reported back: the web makes the scroller a flex line on its axis and
  its child a growing item, over its content box, so a scrollbar that takes space is never counted as
  room, and Photon measures the child again at the viewport's size. Flutter writes the same with a
  `LayoutBuilder` and a `ConstrainedBox(minHeight:)`. A bounded `CodeEditor` uses it on both of its
  scroll views. *Since 0.2.0-preview.66*.
- Hydration adopts `data-eq-*` framework markers from the client tree, because SSR cannot know
  client-side identities, and the after-pass sweeps find their elements by them.

## CustomScrollView and SliverList: a scroll view of lists

*Since **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="class CustomScrollView" src="src/eQuantic.UI.Components" -->

A scroll view composed of slivers along one axis. It lays them out in order, each after the extents of those before it. Each sliver builds only what it shows, plus `cacheExtent` points beyond each edge (250 by default). The content keeps every sliver's whole extent, so the scrollbar is right.

`SliverList(count, itemBuilder, itemExtent: …)` or `SliverList(count, itemBuilder, itemExtentBuilder: i => …)`: exactly one of the two extents, or it throws. It builds only the items in view and the cache around them, and finds them by arithmetic over the extents the app states. It never measures an item.

Slivers have no factory. They are written with `new`, as the parts of a protocol, like the layout delegates.

```csharp
// Two lists in one scroll view: a fixed extent, then an extent that depends on the item.
CustomScrollView(
    slivers:
    [
        new SliverList(count: 5_000, itemBuilder: i => RowFor(i), itemExtent: 44),
        new SliverList(count: 800, itemBuilder: i => SectionFor(i),
            itemExtentBuilder: i => i % 10 == 0 ? 64 : 40),
    ],
    width: SizeValue.Fill,
    height: SizeValue.Fill,
    cacheExtent: 250)
```

An app's own sliver derives from `Sliver` and implements the protocol:

```csharp
// An app's own sliver: it states its geometry, then builds what that geometry says is shown.
public sealed class Banner : Sliver
{
    private const float Extent = 120;

    public override SliverGeometry Layout(SliverConstraints constraints, SliverContext context) =>
        new(ScrollExtent: Extent,
            PaintExtent: Math.Clamp(Extent - constraints.ScrollOffset, 0, constraints.RemainingPaintExtent),
            FirstBuilt: 0, LastBuilt: 0);

    public override VisualNode Build(SliverConstraints constraints, SliverContext context) =>
        Box(new BoxStyle { Width = SizeValue.Fill, Height = SizeValue.Fixed(Extent), Background = context.Theme.Surface },
            Text("Welcome"));
}
```

- `SliverGeometry Layout(SliverConstraints, SliverContext)` states the sliver's extent and what it builds.
- `VisualNode Build(SliverConstraints, SliverContext)` builds it.
- `SliverConstraints(ScrollOffset, Overlap, RemainingPaintExtent, RemainingCacheExtent, ViewportExtent, CacheExtent)` is what the view hands in. `Overlap` is how much of the viewport's start the pinned headers before the sliver keep covered: a header of your own that pins stays under them by pinning at it.
- `SliverContext(Theme)` is handed beside the constraints to every `Layout` and `Build`, the same for every sliver of the view: the theme the view builds in, which a sliver's extent may depend on, as a bar's toolbar height is the theme's. A sliver that holds others calls theirs with the context it was given.
- `SliverGeometry(ScrollExtent, PaintExtent, FirstBuilt, LastBuilt, MaxScrollObstructionExtent, Inner)` is what the sliver answers. `MaxScrollObstructionExtent` is how much of the viewport's start the sliver keeps covered however far the view scrolls (a pinned header answers its `minExtent`), and the view adds it to the `Overlap` of the slivers after it. `Inner` is the geometries of the slivers a group laid out. The last three default, so a sliver that has none of them says nothing.

The view builds again only when a sliver's built range moves, one inside a group included.

`ListView` is a `CustomScrollView` of one `SliverList`. It is used exactly as before.

The difference from Flutter: the protocol runs in the scroll view's build pass, from the offset and viewport the realized frame reports, not in layout. A list whose items measure themselves is not supported. Grids and boxes come next.


## SliverPersistentHeader, SliverMainAxisGroup and SliverAppBar: headers that pin and collapse

*Since **0.2.0-preview.81***  <!-- eq:since 0.2.0-preview.81 symbol="class SliverAppBar" src="src/eQuantic.UI.Components" -->

Three slivers of a `CustomScrollView` for the two things every detail screen and every grouped list asks for: an app bar that collapses into a pinned toolbar, and a section header that stays above its own section and is pushed off at the section's end. They run on the web and on Photon, and they are written with `new`, like `SliverList`.

```csharp
CustomScrollView(slivers:
[
    new SliverAppBar(
        title: "Field guide",
        actions: [IconButton(Icon(Icons.Search), "Search")],
        flexibleSpace: new FlexibleSpaceBar(background: Image("/guide/cover.jpg", width: 1200, height: 400)),
        expandedHeight: 200,
        pinned: true),
    .. families.Select(family => new SliverMainAxisGroup(
    [
        new SliverPersistentHeader(SectionTitle(family.Name), maxExtent: 40, pinned: true),
        new SliverList(family.Species.Count, i => SpeciesRow(family.Species[i]), itemExtent: 56),
    ])),
])
```

**`SliverPersistentHeader(child, maxExtent, minExtent, pinned)`** occupies `maxExtent` along the axis. Pinned, it collapses to `minExtent` as the view scrolls and stays at the viewport's start, under the headers before it. Not pinned, it collapses and then scrolls away with the content. `minExtent` defaults to `maxExtent`, a header that does not collapse. The extents are yours to state, as a `SliverList`'s are: the sliver never measures its child. An extent below zero, or a `minExtent` above `maxExtent`, throws where it is written.

**`SliverMainAxisGroup(slivers)`** is a section: its slivers laid out one after the other from its start. A pinned header in it stays above the group's own slivers and lets go when the group ends, so the next section's header takes its place. A group that lies wholly before or past the view and its cache builds nothing, so a long list of sections costs the ones in reach.

**A section header pins under the bar** with no argument of yours. Each sliver is handed the `Overlap` of the pinned headers before it, and a header pins at it: in the example the family's header stops under the app bar's toolbar, not behind it.

**`SliverAppBar(title, leading, actions, flexibleSpace, expandedHeight, pinned, style)`** is an app bar that collapses. It occupies `expandedHeight`, or its toolbar's height when that is greater, and collapses to the toolbar. The toolbar, the leading slot and the actions, stays at the top of the view while the bar collapses, and leaves with the bar's end when the bar is not pinned. The toolbar's height, the bar's fill, its elevation once collapsed and the title's look are the theme's navigation slot, as an `AppBar`'s are, with `style` laid over it. Pinned, the bar stays once collapsed; not pinned, it scrolls away.

The bar has ONE title, `title`, and it is the screen's one level-1 heading at every stage of the collapse. With a flexible space, it is drawn at the bottom start of the expanded bar, `expandedTitleScale` times its size, and shrinks into the toolbar as the bar collapses. Without one it stays in the toolbar. The toolbar is a pinned header nested in the bar's, so it stays at the top by layout and not by a look: its buttons are where they are drawn for a pointer and for a screen reader alike.

**`FlexibleSpaceBar(background, collapseMode, expandedTitleScale)`** says what fills the bar behind the toolbar and how that moves. The background fades as the bar collapses, and `collapseMode` is how it travels meanwhile:

| `CollapseMode` | The background |
|---|---|
| `Parallax` (the default) | trails the scroll at a quarter of its speed |
| `Pin` | scrolls away with the bar |
| `None` | stays where the view starts while the bar collapses over it |

`expandedTitleScale` is 1.5 by default and never below 1: a title drawn smaller expanded than collapsed would grow as the bar collapses, so a smaller scale throws. A `FlexibleSpaceBar` is an object the bar reads and not a node, and it takes no title of its own.

The look of a collapse is `BoxStyle.Collapsed`, a diff a box blends into as its header collapses, with nothing built again ([Styling](Styling#a-box-that-follows-its-headers-collapse)). The bar uses it for its title, its background and its shadow, and a header you write uses it for what you draw in it:

```csharp
new SliverPersistentHeader(
    Box(new BoxStyle { Background = theme.Surface, Collapsed = new StyleDiff { Elevation = 2 } }, SectionTitle("Herons")),
    maxExtent: 96, minExtent: 48, pinned: true)
```

An app's own sliver receives the view's `SliverContext` beside its constraints, and passes it on to the slivers it holds:

```csharp
// A sliver that wraps another: the context it was given goes down with the constraints.
public sealed class Framed(Sliver inner) : Sliver
{
    public override SliverGeometry Layout(SliverConstraints constraints, SliverContext context) =>
        inner.Layout(constraints, context);

    public override VisualNode Build(SliverConstraints constraints, SliverContext context) =>
        Box(new BoxStyle { Padding = EdgeInsets.All(8) }, inner.Build(constraints, context));
}
```

The differences from Flutter. There is no `SliverPersistentHeaderDelegate` and no builder of the shrink offset: Flutter rebuilds the header on every scroll frame, which here would build every sliver of the view again, so the look is declared and followed instead. What a builder could do that a diff cannot, choose another child at a shrink or fade along a curve, is not offered: two layers with opposite opacities do the first. The background fades linearly over the whole collapse, where Flutter fades it over the last toolbar's height. `floating` and `snap`, a bar that returns on any scroll toward the start, come in their own releases (#2158, #2159).

The `AppBar` that is not a sliver no longer takes `Scrolled`: it follows the header it is in ([Upgrading](Upgrading#to-020-preview81)).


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

Scope: a reader's own "show menu" action is not offered yet, and a panel does not flip at the viewport's edge.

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
detector behaves as it always did.

On Photon the arena is Flutter's whole: a scroll view's pan waits, so a hold that accepted keeps the list from
moving. In the browser the scroll is the browser's: it pans by its own slop and cancels the pointer, which every
member then loses. A recognizer takes the pointer from it only by accepting before it pans, as a hold always can,
since the finger is still. Once a recognizer has won, the page does not scroll, select text or open its menu under
the drag, and a press that lost presses nothing.

Scope: one pointer at a time. An arena is not held open past the up, so there is no double tap yet. A text field,
a code editor and a sheet take the press at once and are not members.

The dashboard's `/gestures` screen shows it: cards in a scrolling list that a hold lifts and a drag carries sideways.

## TreeView: a tree the keyboard walks

*Since **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="class TreeView" src="src/eQuantic.UI.Components" -->

A hierarchy an app has, or loads as the person opens it: a workspace's folders, a repository's files.
Every `TreeNode` has a `Key`, unique in the tree, and a `Label`; it carries its `Children` when the app
has them, and `IsLeaf` when it never has any. A node whose children are not given is loaded the first
time it opens, through `loadChildren`.

```csharp
TreeView(
    roots: Top.Select(entry => new TreeNode(entry.Path, entry.Name)
    {
        Icon = entry.IsDirectory ? LucideIcons.Folder : LucideIcons.File,
        IsLeaf = !entry.IsDirectory,
    }).ToList(),
    selectedKey: _open,
    onPressed: node => SetState(() => _open = node.Key),
    loadChildren: async folder => (await ListFolder(folder.Key)).Select(Node).ToList(),
    label: "Repository",
    height: SizeValue.Fill)
```

- **What is whose.** The nodes and the current one (`selectedKey`, the one item read as selected) are
  the app's. Which nodes are open (started from `expandedKeys`), what was loaded and where the keyboard
  is are the tree's. A press, or Enter, reports the node through `onPressed`, and a node that may have
  children opens or closes as well, reported through `onToggled`.
- **Loading.** While a folder loads, a loading item stands under it; when the load fails, an item says
  so, and pressing it loads again. What was loaded is kept by the node's key, and children the app gives
  win over it, which is how an app that reads its tree again after a change shows the change.
- **The keyboard** is the WAI-ARIA tree pattern, on one Tab stop: Down and Up walk the visible items,
  Right opens a node and then enters it, Left closes it and then goes to the parent, Home and End,
  Page Up and Page Down, Enter presses, and typing a label's first letters (within 700 ms of each
  other) jumps to it. Moving changes nothing of the app's, and a press keeps the keyboard on the tree.
- **A reader** hears a tree whose items say their level, their place among their siblings, and
  whether they are open and selected: `role="tree"` and `treeitem`s with `aria-level`,
  `aria-posinset` and `aria-setsize` on the web, an outline on the Mac, and the same items on the
  mobile bridges.
- `revealPath` opens a node's ancestors, loading them as it goes, and puts the keyboard on it: give it
  the path of the current route. Given a `height`, the tree scrolls and keeps the keyboard's item in
  view.

### Editing in place, a menu per node, and a row of your own

```csharp
TreeView(
    roots: Roots,
    loadChildren: Load,
    label: "Repository",
    onRenamed: async (node, name) => await Files.RenameAsync(node.Key, name),
    onCreated: async (folder, name) => await Files.CreateAsync(folder.Key, name),
    edit: _edit,
    reload: _reload,
    busyKeys: _busy,
    menuBuilder: node => [new MenuItem("New file"), new MenuItem("Rename"), new MenuItem("Delete") { Destructive = true }],
    onMenuSelect: Choose)
```

- **Rename** with F2 on the keyboard's node, or by giving `edit` a `TreeEditRequest(version, key)` (a menu's
  "Rename"). A field stands where the label was, its text selected. Enter, or leaving the field, hands the name
  (without the spaces around it) to `onRenamed`. Escape, an empty name or the same name cancel. Enter and Escape
  give the keyboard back to the tree.
- **Create** with a request whose `Creates` is true: the node opens, loading if it must, and a field stands first
  under it, with the request's `Icon`. The name goes to `onCreated`.
- **The app's task.** Both callbacks return a task. While it runs, the node is busy. When it ends, the tree reads
  the changed folder again through `loadChildren`, so the change shows by itself. A task that fails leaves the tree
  as it was, and the app says why.
- **A menu per node.** `menuBuilder` gives a node's items when its menu opens: a right-click, a finger's hold, or
  the menu key or Shift+F10 on the keyboard's node. The choice arrives at `onMenuSelect` with the node and the
  item's index. What it does is the app's. After a change of its own (a deletion), give `reload` a
  `TreeReloadRequest(version, keys)` and the tree reads those folders again.
- **Busy.** A node in `busyKeys` is dimmed and takes no press, no menu and no edit. The keyboard still walks over
  it.
- **A row of your own.** `rowBuilder` builds what a row shows after its chevron, from a `TreeRowState` (the node,
  its level, whether it is open, selected and busy). The tree keeps the row itself: its indentation, chevron,
  fill, focus ring and what a reader hears. `style` takes the list family's `ListTheme`, laid over the theme's:
  `TreeRowHeight`, `TreeIndent`, `TreePaddingX`, `TreeGap`, `TreeRowShape` and `TreeIconColor`, with the family's
  `QuietFill`, `ChevronColor` and `TitleColor`.

A request is honoured once per `Version`, as a `ScrollRequest` is: raise the version for each new edit or reload.

### Moving a node

```csharp
TreeView(
    roots: Roots,
    loadChildren: Load,
    label: "Repository",
    onMoved: async move => await Files.MoveAsync(move.Node.Key, move.Parent?.Key, move.After?.Key),
    canMove: move => move.Parent?.Key != "archive")
```

- **By pointer.** Press a node and drag it. Over the middle half of a row it lands inside that node, as its first
  child; over the rest it lands before or after it. A line at the row's indentation, or a ring on the row it lands
  inside, says where (`TreeDropColor` in the list family's `ListTheme`, the theme's focus ring by default). Hold it
  a moment inside a closed folder and the folder opens.
- **By keyboard.** Space on the tree's node picks it up, the up and down arrows step it through every place
  (before, inside and after each row), Space or Enter drops it, and Escape puts it back. Each step is said to a
  reader.
- **The level.** Between the end of an open folder and the row after it, the node can land at more than one level.
  Dragged one indentation to the right it becomes the folder's last child, and dragged back it lands among the
  shallower rows; the line moves to that level's indentation. With the keyboard, Right and Left choose the level
  there, and a reader hears where the node is among its siblings: "README.md is at position 4 of 4 in src."
- **Where it lands.** `onMoved` receives a `TreeMove`: the node, its new parent (null at the top level) and the
  sibling it lands after (null when it lands first). Moving it in your data is the app's. While the task runs the
  node is busy, and after it the tree reads both folders again.
- **What is refused.** The tree never offers a place inside a file, or inside the node itself or one of its
  descendants. `canMove` refuses more: a place it refuses is neither shown nor dropped on, and the keyboard passes
  over it.

The vocabulary under it is there for a composite of your own: a `Navigable` with
`Role = NavigableRole.Tree`, whose rows hold `Pressable`s with `Role = PressableRole.TreeItem` and a
`TreePlace` (`Level`, `PositionInSet` and `SizeOfSet`, all from one, .NET's own names), and
`Navigable.OnTextSearch` for type-ahead. A key typed into a field inside a `Navigable` is the field's, and
`Navigable.FocusVersion` gives the keyboard back to the composite after such a field closes.
`TextEntry.SelectOnFocus` selects an entry's text as it takes the keyboard. A `Sortable` around a
`Navigable` takes its keyboard sort from the composite's active item, and in a list that nests the arrows step
through the places inside its items (`SortPlacement.KeyStep`).

Scope (v1): one selected node, no virtualization, and no check of a name while it is typed.

## Spreadsheet: the editable grid

An Excel-usability spreadsheet, built on the same principle as the [Code Editor](CodeEditor):
**the controller carries everything, the pixels are arithmetic**. One C# model + one C# component
render on Photon and the DOM; the browser build transpiles the very same sources.

**The engine** (`eQuantic.UI.Sheet`, an assembly of its own that the SDK adds, shared verbatim; a file
that names its types says `using eQuantic.UI.Sheet;`):

- `SheetDocument`: sparse cells (empty is absent), per-row/column sizes, logical extent.
  `SetCell`/`SetRowHeight`/`SetColWidth` are the load/preview path, deliberately not undoable.
- `CellRef`/`SheetRange`: A1 addressing; anchor/focus selection in 2D. Cells key by a packed long
  (`row × 16384 + col`) because a record struct is a useless JS Map key, and a long because Excel's
  last cell, `XFD1048576`, packs past an int.
- `SheetController`: Excel's semantics as methods. Arrows/Shift extend, Ctrl+arrow data-edge
  jumps, Tab/Enter walking (and wrapping) inside a selection while the rectangle stands still
  (active cell ≠ selection focus, deliberately), several ranges at once (`Ranges`, the active one
  last, which `Selection` is), header bands (`SelectRows` and `SelectCols` take an anchor, a focus and
  `add`), the current region and the last cell in use, the status bar's summary (`Summary`), row/column
  insert/delete/resize with sparse inverse-based undo/redo, TSV copy/paste speaking Excel's
  quoting, and the **entry**: `SheetController.Entry` is the [code editor's](CodeEditor) engine over
  the text of the cell being edited, in a language that pairs nothing (`SheetEntryLanguage`), so the
  entry has a caret anywhere, a selection, word moves, a composition and an undo of its own, and a
  commit (`CommitEdit`) is one step of the sheet's undo. `BeginEdit(seed, mode)` opens it in Excel's
  Enter mode (an arrow commits and moves) or Edit mode (the arrows move the caret); `EditMode` says
  which and F2 switches. `FillSelectionWithEntry` writes it into every cell of the selection, and
  `GoTo("B7:D9")` selects a cell, a range, rows or columns (`SheetReference`).
- `SheetKeymap`: the ONE keyboard. Typing replaces (Excel's quick-entry), F2 edits in place,
  Enter/Tab commit-and-step, Escape discards, an arrow commits and moves in Enter mode, Alt+Enter
  (⌥↩) breaks the line, Ctrl+Enter (⌘↩) fills the selection, Ctrl+; and Ctrl+Shift+; (⌃; and ⌘; on a
  Mac) type the date and the time in the page's culture, Backspace clears the active cell and edits
  it while Delete clears the selection, Ctrl+G (⌃G) and, on Photon, F5 take the keyboard to a name
  box, ⌘Z and ⌘⇧Z. At rest it has Excel's selection chords in both traditions: Shift+Space selects
  the active range's rows and Ctrl+Space (⌃Space on a Mac) its columns, Ctrl+A (⌘A) the current
  region and then the sheet, Ctrl+End (⌘End) goes to the last cell in use and Ctrl+Shift+End stretches
  to it, Alt+PageDown and Alt+PageUp (⌥) move a screen of columns, Ctrl+Backspace (⌃Delete) brings the
  active cell back into view, Ctrl+. (⌃.) walks the range's corners, Ctrl+Y (⌘Y) redoes, and Shift+F8
  enters add mode, where a press adds a range, until Shift+F8 or Escape; Enter after a run of Tabs goes
  down to the column the run began in. Every other key of an entry is the code engine's, in the
  keyboard's tradition. Escape at rest releases Tab, so the next Tab leaves the grid, and any other
  key takes it back. Neither host
  calls it: each hands the key to the controller, which answers through this keymap, so the dialect
  cannot fork. ⌘C/⌘X/⌘V are claimed only by a host that hands a clipboard (Photon); in the browser
  they are left for its own copy, cut and paste events, which carry the same TSV, or the entry's
  selected text while a cell is edited.
- `ISheetSurfaceModel` (in `Primitives`, implemented by `SheetController`): everything a host may
  tell the engine, a key with the keyboard's convention, typed text, a composition, a pointer at a
  point in the surface's own coordinates with its kind (a mouse, a finger, a stylus), focus and the
  clipboard's events, and what it asks back: the entry's carets, which the host paints and blinks,
  where the platform's text input stands (`InputBounds`: the active cell, then the caret, where an
  input method opens its window), a request for the keyboard (`FocusVersion`), and the pointer's look
  at a point (`CursorAt`: a crosshair where a press would grab the fill handle, a beam over the
  editor). The
  geometry is the engine's too: the component hands `SheetController.Grid` (a `SheetGrid`, the
  viewport's scroll and the headers' extents) over as it builds, and the engine reads the scroll as it
  stands at the moment of the press, through the document's axes as `TableSpans`
  (`SheetDocument.RowSpans`, `ColumnSpans`), so a press turns into the same cell, stretch, edit or
  fill on both targets at any offset.

**The component** (`eQuantic.UI.Spreadsheets`, the family's assembly above `eQuantic.UI.Components`,
which the SDK adds as it adds the charts; a page writes `Spreadsheet(controller)`, the factory in scope
everywhere, or names the type with `using eQuantic.UI.Spreadsheets;`):

```csharp
var ledger = new SheetController(rows: 100_000, cols: 100);
ledger.Document.SetCell(new CellRef(0, 0), "Ledger");

Spreadsheet(ledger, height: SizeValue.Fill)
```

- **A grid on two axes.** The spreadsheet is a `SheetSurface` over a [`TableView`](TableView): the
  column headers are its pinned first row, the row numbers its pinned first column, and the sheet's
  cell (r, c) its cell (r + 1, c + 1). Headers and cells share one layout and one scroll, so a cell
  starts under its column's header at every width and every offset, by construction, and only the
  cells in view are built, on both axes, up to Excel's 1 048 576 rows by 16 384 columns. The wheel, a
  trackpad, a finger and the scrollbars scroll it; in a page that scrolls it takes the room the page
  shows and scrolls inside it. The row-number column is as wide as the widest number it shows,
  measured in the header's type, so it widens past row 9 999.
- **The active cell stays in view.** A key that moves it, a paste, a fill, an undo and a redo raise
  the engine's reveal version, and the component hands the viewport a request to reveal the active
  cell clear of the headers; a press reveals nothing, the cell is under the pointer. PageDown and
  PageUp move it by the rows the grid shows under its headers.
- **A held drag scrolls.** A selection or a fill dragged past an edge of the cells hands its position
  to the viewport's scroll, which scrolls faster the further past the edge it is held, and the engine
  follows the grid as it moves (`SheetController.Follow`), so the selection keeps reaching the cells
  that come into view. The release or a cancel stops it.
- **The marks.** Each range is one rectangle, a translucent fill under an outline, with the active
  cell left unfilled inside the active range; the active cell's ring, the fill's preview and the fill
  handle are marks too, all of them drawn by the table above the cells, from the engine's rectangles,
  and cut where they pass under a pinned header. While the grid does not hold the keyboard the ranges
  and the ring are drawn dimmed. A cell is built from its value alone, its lines from the top when the
  value holds a line break, so a selection change restyles no cell.
- **The cursor glides.** The active cell's ring is a keyed mark with a glide (`TableViewCell.Key` and
  `Glide`, Flutter's `AnimatedPositioned` for a mark): a key or a press that moves it moves it over the
  theme's state duration, and under reduced motion it stands where it lands at once.
- **Read aloud.** To a screen reader the grid is a grid named after the sheet: the letters head their
  columns, the numbers head their rows, a cell is read with what it holds, the cells of every selected
  range are selected and the active cell is current. Each move is announced politely with the cell's
  address and what it holds ("B3, 14,02"; "C3, blank"), and Shift+arrows announce the range and its size
  ("B3:C5, 3 rows by 2 columns"), in the page's language, wherever the reader is. A reader's activation of
  a cell makes it active, and of a header selects its column or its row.
- **The cell's editor** is a mark too, over the cells the engine says it covers: the active cell,
  grown to the right in whole columns while the entry's widest line needs room and down in whole rows
  while its lines do, never past the edges of the view, where its text slides to keep the caret in
  sight. It draws the entry in the cells' own type, its selection under the text and a composition
  underlined; a press inside it places the caret, a drag selects and a double click selects a word,
  and a double click on a cell at rest opens it with the caret where it landed.
- **Every character a keyboard types.** The sheet reads text through the platform's own text door,
  the one the code editor has, and keeps it for its whole life, because a composition dies when the
  keyboard moves: a dead key, an input method's candidates, AltGr and the emoji picker reach the cell,
  and the composition shows in it as it is built.
- **The formula bar and the name box** are components of their own, placed by the app, views of the
  same controller:

  ```csharp
  var bars = Row(gap: Space.S2);
  bars.Add(NameBox(ledger));
  bars.Add(new Flexible(FormulaBar(ledger), 1));
  page.Add(bars);
  page.Add(new Flexible(Spreadsheet(ledger, height: SizeValue.Fill), 1));
  page.Add(StatusBar(ledger));
  ```

  The bar shows the active cell's value at rest and the entry while it is edited, the same document
  the cell's editor shows, so the two agree keystroke by keystroke; a press in it edits the cell from
  there, and Enter, Tab and Escape hand the keyboard back to the grid. The box shows the active cell's
  address, or the size of a drag (`5R x 3C`, in the app's language); Enter goes where it is told, a
  text that names nothing is kept and marked invalid, and a balloon under the box says the reference is
  not valid, in the app's language: a screen reader hears the box as invalid, described by those words,
  and hears them once when they appear. Typing again or Escape takes the balloon away, and Escape puts the
  address back. The status bar, while
  the selection holds two or more cells in use, writes their Count and, when some hold a number, their
  Sum and Average, each cell counted once however many ranges cover it, in the app's language and
  culture (`7,01` is a number on a pt-BR page), and says so while add mode is on. Every view listens
  to the controller (`Refreshed`), and an app that changes the controller itself calls
  `controller.Refresh()`.
- **Excel's selection**: a press on a header selects its whole row or column, a drag across headers
  stretches the band, Shift+click stretches it from the anchor's band and ⌘/Ctrl+click adds it as a
  range; the corner selects all; a header is emphasized while a range crosses its band, and strongly
  while one covers its whole row or column. The headers are read by the engine, with their modifiers,
  and leave the keyboard on the sheet, its one stop of the Tab order. On the cells, Shift+click
  stretches from the anchor without moving the active cell, a plain drag sweeps a range, ⌘/Ctrl+click
  adds a cell and a ⌘/Ctrl drag a range. The last range is the active one and holds the active cell:
  copy, cut, paste, ⌘D/⌘R and the fill handle act on it, and Delete and Ctrl+Enter on every range.
- **A finger** taps or pans, as on every touch platform: its press selects nothing until it lifts,
  its release selects the cell it began on, and a pan the grid takes selects nothing (the host tells
  the engine the press was taken away). Dragging the fill handle by touch arrives with the long press.
- **The fill handle**, Excel's little square on the selection's bottom-right corner, drags a
  preview along the DOMINANT axis and pours the source block across it on release, tiling
  wrap-around in phase in all four directions, as ONE undo step. ⌘D/⌘R pour down/right through the
  same engine in the shared keymap. The gesture's semantics (`BeginFill`/`UpdateFill`/`CommitFill`,
  `Fill`, `FillDown`, `FillRight`, `SelectTo`) live in the controller, so both targets fill
  identically.
- **Resize by drag**: every header's trailing edge carries an invisible 6dp `Draggable` grip
  (`Stack` + `Positioned`, `Follows = false`). Moves preview straight into the document
  (`SetColWidth`/`SetRowHeight`); the release rewinds the preview and lands the whole gesture as
  ONE undoable `Controller.Resize`. Floors (`MinColWidth` 24, `MinRowHeight` 14) keep a sliver
  grabbable, clamped in the component, not in the node's `Min`/`Max` (those rebuild mid-drag).
- **The colours come from the theme's sheet slot.** `IAppTheme.Sheet` answers a `SheetTheme` whose
  every member is optional (the gridlines, the headers' background and text, their selected shade and
  their whole-band emphasis, the cells' background and text, the range's fill and outline, the active
  outline, the dimmed fill and outline of a grid without the keyboard, the fill's preview and the
  handle); a member the slot leaves out is drawn from the theme's foundation colours, so a
  theme that never thought about sheets draws one, and the slot reaches the browser in the theme's
  JSON:

  ```csharp
  public SheetTheme? Sheet => new() { Gridline = BorderStrong, RangeFill = FocusRing.WithOpacity(0.12f) };
  ```
- Interaction wiring: both hosts hand the platform's events to the model and decide nothing. The
  native host hands it presses, moves, keys, text, the marked text of a composition and its
  clipboard, paints the entry's carets and anchors an input method's window where the model says; the
  web lowering (`lowerSheetSurface`), a `role="grid"` div with `user-select: none` (a selection drag
  paints the band, not the browser's blue sweep), holds the code surface's text door, a textarea that
  is the sheet's stop of the Tab order and reads `beforeinput`, the composition events and the
  browser's own copy, cut and paste events, takes from `keydown` only what the keymap claims (never the
  browser's reload keys), and hands the model the pointer's events with their kind and the platform's
  click count, captured until the press lifts.
- **Pointer cursors**: the resize grips say col-resize/row-resize through `BoxStyle.Cursor`, the CSS
  `cursor` mirror the web emits and Photon registers as a `CursorRegion`; the fill handle says
  crosshair because the engine says so (`CursorAt`), on both targets.

### A cell holds the value it means

*Since **0.2.0-preview.81***  <!-- eq:since 0.2.0-preview.81 symbol="interface ISheetCalculator" src="src/eQuantic.UI.Sheet" -->

Until this release every cell was a string. A cell now keeps what was typed (the formula bar still shows it) and,
beside it, the value it means: a number, text, a boolean, a date or an error. The value is read ONCE, when the
input is written, in the culture the app runs in, by .NET's own rules and as Excel reads it, and it stays what it
was read as if the culture changes later. The browser reads every input exactly as the server does.

```csharp
var ledger = new SheetController(rows: 100_000, cols: 100);
ledger.Document.SetCell(new CellRef(0, 0), "1,000");

SheetValue amount = ledger.Document.GetValue(new CellRef(0, 0)); // the number 1000 in en-US
string shown = ledger.Document.Shown(new CellRef(0, 0));          // what the cell draws: "1,000"
```

- **What an input means.** `1,000` is a thousand in `en-US` and `7,01` is text there, because a group separator
  counts only where it separates whole groups as the culture writes them; in `pt-BR` `7,01` is a number and
  `7.01` is text. A trailing `%` divides by a hundred (`50%` is 0.5). A date or a time the culture reads is a date
  (a clock alone is a fraction of a day). The culture's words for true and false, in any case, are booleans: the
  component hands the engine the words from the SDK's strings, in each language it has. Excel's seven error codes
  (`#NULL!`, `#DIV/0!`, `#VALUE!`, `#REF!`, `#NAME?`, `#NUM!`, `#N/A`) are errors. Anything else is text, and an
  empty input holds no value.
- **The document.** `SheetDocument.GetValue(cell)` answers the value and `GetCell(cell)` still answers the input.
  `SetValue(cell, input, value)` is the loading path of an import that already knows its values, a workbook's
  cached results say; like `SetCell` it is not undoable, while an edit through the controller is, and its undo
  puts back the value that was read, not one read again. `Reader` is the `SheetValueReader` that reads the
  inputs, and `Shown(cell)` is what the cell draws.
- **A calculator plugs in.** `ISheetCalculator` is the seam a formula engine uses, and the opt-in package
  [`eQuantic.UI.Sheet.Formulas`](Formulas) implements it. `Claims(input)` says whether an input is one it computes,
  `Bind(cell, input)` hears every input the document holds, `Evaluate(cell, document)` answers the value of what it
  bound, and `Dependents(changed)` names, once each and in the order to evaluate them, the cells whose values follow
  any of the changed ones. Give it to the controller, `new SheetController(calculator: new FormulaCalculator())`, or set it as
  `SheetDocument.Calculator`: the document binds each write, recalculates once per step, and a claimed cell shows its
  value as Excel's General format writes it, while its input stays in the formula bar. References, order and cycles
  are the calculator's; the engine only keeps the values. Without a calculator `=7*6` is the text that was typed.
- **A cell draws its value's kind.** Numbers and dates stand at the end of the cell, text at its start, booleans
  and errors in its middle. A text wider than its cell runs over the empty cells after it in its row, with no
  gridline through it, and is cut at the first cell that holds something; the cells it covers still read as
  blank to a screen reader. A number or a date wider than its column shows `#` repeated across the column, and
  widening it shows the number again.
- **The fill handle continues a series.** Numbers count on by the step of their linear trend, a single number
  is copied, a date goes on by a day (two or more by their step), a weekday or a month goes on by the culture's own
  names, full or short, and a text ending in a number counts on (`Item 1`, `Item 2`); numbers written as percents stay
  percents (`10%`, `20%`, then `30%`), and anything else is copied. Holding Ctrl (⌥ on a Mac) at the release swaps the series and the
  copy. A fill upwards or to the left counts back, while Ctrl+D and Ctrl+R still copy. Dragging the handle back
  into the selection shades the cells it leaves and clears them on release, as one step of undo. A double-click
  on the handle fills down to the last row of the data in the column beside the selection (the left one, or the
  right one when the left is empty there): `SheetController.FillToData()` is the same move for a host that
  has no mouse.
- **AutoComplete.** In an entry, typing the start of a text that the column already holds in the cells above
  and below the cell, with no gap, shows the rest of it selected after the caret when it is the only match; typing
  on replaces it, Backspace takes it away, and Enter or Tab writes the whole text. A start that matches several
  texts, and a number, offers nothing.
- **The status bar reads values.** A cell counts as a number when its value is a number or a date, so `1,000`
  adds a thousand on an `en-US` page and `7,01` is text there.

The display of a number (a format, a currency) is not in this release: `R$ 10` and `$10` stay text until the formats
of [#988](https://github.com/eQuantic/equantic-ui/issues/988) arrive.

Scope: formulas only through the opt-in [Formulas](Formulas) package, no per-cell formatting, no merges, no frozen panes; the editor does not
wrap a line at the view's edge until wrapping rows come. Controller, editing and
component suites drive the grid through the host; the transpiled twin runs the same moves under
vitest, plus web-surface specs with real DOM events.

### Copying a formula

*Since **0.2.0-preview.81***  <!-- eq:since 0.2.0-preview.81 symbol="public bool MoveRange" src="src/eQuantic.UI.Sheet" -->

A copy puts on the clipboard what the copied cells show: a cell holding `=A1` with A1 at 7 puts `7` there, and a sheet
with no calculator copies what it always did. The sheet also remembers what it copied, so a paste inside the sheet writes
the formulas with their relative references moved and the anchored ones held (`#REF!` off the grid), while text pasted
from another application is written as typed. See [Formulas](Formulas#references-that-follow-the-grid).

---

## Sortable: lists a pointer puts in order

*Since **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="class Sortable" src="src/eQuantic.UI.Primitives" -->

A `Sortable` is a list whose `SortableItem`s a pointer puts in order along its `axis`, and the lists that
share a `group` take each other's items, an empty one included: a board's columns. Both nodes mark their
child and add no box, so the list is laid out as you wrote it.

```csharp
Sortable(
    Column(gap: Space.S2, children: [.. cards.Select(card => SortableItem(Card(card), card.Id))]),
    id: "todo",
    onDropped: drop => SetState(() => Move(drop.Item, drop.To, drop.Index)),
    group: "board",
    onHovered: drop => SetState(() => _landing = drop),
    accepts: drop => !drop.Item.StartsWith("locked", StringComparison.Ordinal))
```

- **The drop is yours.** `onDropped` hands over a `SortDrop`: the item's id, the list it left (`From`), the
  one it lands in (`To`) and its position there, counted in that list without it, so moving it is "take it
  out, insert it at `Index`". Nothing is reordered behind your back; the next build shows where it went.
- **Where it would land** is reported while an item is carried (`onHovered`, `null` once it leaves), so you
  draw your own line or gap from the theme. `accepts` is asked first, and a place it refuses is neither
  offered nor dropped on. A list with `nests: true` also takes an item INTO another one (the middle half of
  its box), which `SortDrop.Into` names.
- **On the web and on Photon**, a mouse picks an item up past 5 px, so a press that does not travel still presses it, and a
  finger after holding it still for 250 ms, so a swipe still scrolls. A copy follows the pointer and leans with
  its speed across (up to 12°, never when the system asks for less motion), the item is dimmed in place, the scroller under the pointer scrolls near its edge, Escape puts it back, and the click a
  drag ends in never reaches the item.

- **The keyboard** sorts the same way, from the item's focus (a box with no focus of its own becomes a Tab
  stop): Space picks it up, the arrows along the list move it, the cross arrows carry it to the
  neighbouring list of its group, Space or Enter drops it, and Escape, Tab or a press puts it back. Each step
  is said through a polite live region ("Picked up Draw the tree, position 1 of 3 in To do."), naming the list
  by `label`, on the web and on Photon, and after a drop the keyboard follows the item.
- **The words are the list's.** What a reader hears is the list's `announcements`: the SDK's, in the reader's
  language, unless you pass your own. Each step's text has numbered holes, `{0}` the item's name, then `{1}` its
  position, `{2}` the count and `{3}` the list's name, or `{1}` the item it lands inside, and a text may leave any
  of them out. A carry speaks in the words of the list the item was picked up from. An item is named in them by
  its `name` when it has one, and by what it holds otherwise: a heading that holds a "Sort by Amount" press is
  `name: "Amount"`. The `Instructions` describe every control of an item, after what describes it already, so a
  reader hears the keys after the control's name, on the web and on Photon; a field in an item keeps its own keys and
  is not described with them.

```csharp
Sortable(
    Column(gap: Space.S2, children: [.. cards.Select(card => SortableItem(Card(card), card.Id))]),
    id: "todo",
    onDropped: drop => SetState(() => Move(drop.Item, drop.To, drop.Index)),
    label: "To do",
    announcements: new SortAnnouncements(
        Instructions: "Space picks the card up, the arrows move it, Space drops it.",
        PickedUp: "{0} lifted from {3}.",
        Moved: "{0}: slot {1} of {2}.",
        MovedInto: "{0} on top of {1}.",
        Refused: "{0} cannot go there.",
        Dropped: "{0} placed in {3}, slot {1}.",
        DroppedInto: "{0} placed on {1}.",
        PutBack: "{0} is back where it was."))
```

- **The look is the theme's.** A carried item is dimmed in its place, and its copy follows the pointer under a
  shadow, leaning with its speed. A theme sets that look for every list (`With(sortable: new SortableTheme { … })`),
  and a list lays its own `style` over it, member by member: `LiftedOpacity` (0.4), `CopyOpacity` (0.92),
  `CopyElevation`, a level of the theme's elevation scale (4), and `MaxLean`, the most the copy leans in degrees (12;
  0 keeps it upright). A carried item keeps the look of the list it was picked up from, on the web and on Photon.

```csharp
ui.UseTheme(PhotonTheme.Instance.With(sortable: new SortableTheme { CopyElevation = 5, MaxLean = 6 }));

Sortable(
    Column(gap: Space.S2, children: [.. cards.Select(card => SortableItem(Card(card), card.Id))]),
    id: "done",
    onDropped: drop => SetState(() => Move(drop.Item, drop.To, drop.Index)),
    style: new SortableTheme { LiftedOpacity = 0.25f, MaxLean = 0 })
```

- **Depths.** A list whose items are the rows of a tree says how deep each one is: `indent` on the list, the
  distance across its axis between two levels, and `depth` on each item, 0 at the top. An item then carries the
  deeper items right after it, its subtree, and a place between two items says in `SortDrop.Depth` how deep it
  lands, from the depth of the item after the place to one deeper than the item before it. The pointer chooses by
  its travel across, one level per `indent` from the item's own, and the cross arrows by steps, moving to the
  neighbouring list only once the place offers no other depth. A depth `accepts` refuses gives way to the nearest
  one the place allows, and a reader hears the position among the items at that depth and the name of the item
  that holds them. `TreeView` is built this way.

```csharp
Sortable(
    Column(children: [.. rows.Select(row => SortableItem(Line(row), row.Id, depth: row.Depth))]),
    id: "outline",
    onDropped: drop => SetState(() => Move(drop.Item, drop.Index, drop.Depth)),
    nests: true,
    indent: 24)
```

Scope: on Photon the keyboard reaches an item through a control of its own (a box with none is not a Tab stop there)
([#1599](https://github.com/eQuantic/equantic-ui/issues/1599)).

## DropZone: a block lands where it is dropped

*Since **0.2.0-preview.79***  <!-- eq:since 0.2.0-preview.79 symbol="class DropZone" src="src/eQuantic.UI.Primitives" -->

A `DropZone` is an area a `DragItem` is carried over and dropped wherever in it the person lets go: a scheduler's
week, where an event moves to another time and another day. The zones that share a `group` take each other's
items, a week of one zone a day. Both nodes mark their child and add no box, so the grid is laid out as you wrote
it, a `Stack` holding its blocks in `Positioned`s.

```csharp
DropZone(
    Stack(height: 480, children: [.. day.Events.Select(e => Positioned(DragItem(EventCard(e), e.Id, name: e.Title), top: e.Top, start: 0))]),
    id: day.Id,
    onDropped: drop => SetState(() => Move(drop.Item, drop.To, drop.Position.Y)),
    group: "week",
    step: new Size(0, 24),
    onHovered: drop => SetState(() => _landing = drop),
    accepts: drop => drop.To != "sunday",
    describes: drop => $"{drop.To}, {TimeAt(drop.Position.Y)}",
    label: day.Name)
```

- **The drop is yours.** `onDropped` hands over a `ZoneDrop`: the item's id, the zone it left (`From`), the one it
  lands in (`To`) and where in it (`Position`): the block's top-start corner, measured from the zone's top and its
  reading start, so a block picked up by its middle lands with its top where its top was carried. Nothing moves
  behind your back; the next build shows where it went. `Pointer` is where the pointer is in the same coordinates,
  for a zone of several columns that picks a column by the finger.
- **The steps are yours.** `step` is the size of one step across and down: a place is snapped to it on each axis
  whose step is above 0, and kept inside the zone, on the last step at which the block still fits. A report is made
  each time the snapped place changes, a half hour rather than a pixel.
- **Where it would land** is reported while a block is carried (`onHovered`, `null` once it leaves), so you paint
  the place from the theme. `accepts` is asked first, and a place it refuses is neither offered nor dropped on: a
  closed day.
- **On the web and on Photon**, a mouse picks a block up past 5 px, so a click that does not travel still opens a
  block that is a link, and a finger after holding it still for 250 ms, so a swipe still scrolls. A copy follows
  the pointer, the block is dimmed in place, the scroller under the pointer scrolls near its edge, Escape puts it
  back, and the click a carry ends in never reaches the block. The look is the theme's `SortableTheme`, as a sortable
  item's.
- **The keyboard** carries a block from its focus (a box with no focus of its own becomes a Tab stop): Space picks it
  up, the arrows move it one step, and on an axis whose step is 0, or past the zone's edge, to the nearest zone of its
  group that way, passing over the places `accepts` refuses; Enter or Space drops it, and Escape, Tab or a press puts
  it back.
- **The words are the app's.** Each step is said through a polite live region in the zone's `announcements`, the
  SDK's in the reader's language unless you pass your own: `{0}` is the block's name, its `name` or what it holds,
  and `{1}` the place, in your words from `describes`, or the zone's `label` without it ("Picked up Dentist,
  Tuesday, 10:30."). The `Instructions` describe every control of a block, as a sortable item's, on the web and on
  Photon.

Put the scroller around the zone, never inside it: a place is measured in the zone's own box, which moves with the
scroll around it.

Scope: on Photon the keyboard reaches a block through a control of its own (a box with none is not a Tab stop there),
as a sortable item's ([#1599](https://github.com/eQuantic/equantic-ui/issues/1599)).

## DataTable: columns a person orders and sizes

*Since **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="OnColumnsReordered" src="src/eQuantic.UI.Components" -->

A `DataTable` lets a person put its columns in the order they want and give a column the width they want, and
tells you, as it tells you which heading was pressed to sort. You keep both, and the next build draws them.

```csharp
new DataTable(_columns, rows)
{
    ColumnOrder = _order,
    OnColumnsReordered = order => SetState(() => _order = order),
    OnColumnResized = (column, width) => SetState(() =>
        _columns[column] = _columns[column] with { Track = GridTrack.Fixed(width) }),
}
```

- **The order is a list of positions** into `Columns`, in the order they are drawn; null draws them as declared.
  A row's cells stay in the declared order and follow their column, and `SortColumn`, `OnSort` and
  `OnColumnResized` keep naming a column by its declared position. An order that leaves a column out, or names
  one twice, still draws every column once.
- **Moving a column.** While `OnColumnsReordered` is set, a heading is dragged by a pointer to another place, or
  moved with the keyboard: Space picks it up, the arrows move it, Space drops it, each step said to a reader. A
  line shows where it lands, in the theme's `TableTheme.ColumnDropColor`. A heading that sorts still sorts on a
  click that does not travel and on Enter. The table hands you the whole new order.
- **Resizing a column.** While `OnColumnResized` is set, every column whose track is a width (`GridTrack.Fixed`)
  has a handle at its heading's edge: drag it and the width follows the pointer, or focus it and the arrows step
  it by 16 dp. A column keeps between its `MinWidth` (64 dp) and `MaxWidth` (1024 dp). A column whose width the
  layout decides (`Flex`, `Auto`) has no handle and takes what the others leave. A reader hears the handle as a
  separator with its width, on the web and on Photon.

Scope: on Photon a heading that does not sort is moved by a pointer only, since it has no control of its own
([#1599](https://github.com/eQuantic/equantic-ui/issues/1599)).

## A corner badge, and the contract `Positioned` is

`Positioned` is a contract with the PARENT: like a flex weight, it means nothing anywhere else. It
has to be a child of a `Stack`, and until 0.2.0-preview.18 that meant a *direct* child: a component
whose `Build` returned one was not recognised, degraded to its child, and joined the flow. A corner
button rendered above the slab it belonged to, hard against the left edge, on both targets and
silently.

Both realizers now resolve through the component, so this works:

```csharp
Stack(children: [
    CodeSlab(code),
    CopyAction(code),      // its Build returns Positioned(top: 0, end: 0)
])
```

> A positioned child still takes no part in the stack's CONTENT size, or a corner badge
> would grow the slab it sits on.

A positioned child that FILLS spans the stack between its anchors, also when the stack sizes from
its content: the flow sizes the stack first, and then `Positioned(action, top: 0, bottom: 0, end: 0)`
around a box whose height is `Fill` is exactly as tall as the row beside it. That is how a
`SwipeableRow`'s action stands as tall as its row on every target, as the web's absolute box and
Flutter's positioned child do.

A box that does not fill, anchored at both the start and the end, takes the width between them, as
a block takes the width of its container on the web:
`Positioned(Box(new BoxStyle { Height = 1, Background = line }), top: 40, start: 0, end: 0)` is an hour line as wide as its day, on every target.
The stretch is a block's, so a button or a link inside keeps its own width, the height is not
stretched between a top and a bottom anchor, and a child moved by `ShiftX` or `ShiftY` keeps its own
width, so the shift stays a fraction of the child.

### Placed by fraction, shifted by its own size

*Since **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="public float? StartFraction" src="src/eQuantic.UI.Primitives" -->

An edge is a point offset, a FRACTION of the stack, or both added; then `ShiftX` and `ShiftY` move
the child by fractions of its OWN size (Flutter's `FractionalTranslation`). That is how something
is placed on a box whose size the app never learns: a tooltip centred 16 above the point at 50% /
25% of a map, whatever width the map ends up.

```csharp
Positioned(tooltip, top: -16, startFraction: 0.5f, topFraction: 0.25f, shiftX: -0.5f, shiftY: -1f)
```

The web writes `left: 50%; top: calc(25% - 16px); transform: translate(-50%, -100%)`. Photon
places by the same arithmetic in its layout pass, so the hit region is where the child is drawn,
as a CSS transform leaves it in the browser.

## A grid that repeats a track as often as fits

*Since **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="public static GridTrack AutoFill" src="src/eQuantic.UI.Primitives" -->

`GridTrack.AutoFill(min)` is as many columns as fit tracks at least `min` wide, the grid's gap
between them, sharing what is left: the card grid every handoff draws as
`repeat(auto-fill, minmax(210px, 1fr))`, which the web writes as `minmax(min(210px, 100%), 1fr)` so that a grid narrower than one track is one column of its own width rather than an overflow, as Photon draws it. The minimum is at least 1dp and the weight at least 1.

```csharp
Grid([GridTrack.AutoFill(210)], gap: 10, width: SizeValue.Fill, children: [.. cards])
```

It is the grid's whole column list: beside another track it would need a solver to share the
width, and the constructor refuses it with the reason. On a width the grid sizes from its own
content there is nothing to divide, so it is one column at its minimum, as CSS answers there.

## Knowing when something is on screen

*Since **0.2.0-preview.20***  <!-- eq:since 0.2.0-preview.20 symbol="class InView" src="src/eQuantic.UI.Primitives" -->

```csharp
InView(Heading(section.Title), visible => SetState(() => _active = visible ? section.Id : _active))
```

The question a table of contents actually asks is *which heading is the reader looking at*, and the
only way to answer it was the page's scroll position, which lives on a `ScrollView`, so the article
had to be wrapped in one. That changes the scroll model of the whole page: the sticky header stops
sticking to the window, the browser's own scroll restoration stops working, and the address bar
stops hiding on a phone.

A raw offset would not have helped much either. It is a number in the page's coordinates, and
answering "is this heading past it" needs every heading's position, measurement a write-once
component has no business doing, and cannot do the same way on both targets. Presence is the
question, so presence is what this reports.

- Fires on the **transitions** only: true when the child comes into view, false when it leaves.
  Never once a frame while it sits there.
- `Threshold` (0–1) asks for more than a sliver: a heading half off the top is not the one the
  reader is on.
- Not visible is the assumed state, so a component that mounts with its child off screen hears
  nothing. Thirty headings do not announce thirty absences.
- Layout-transparent: it takes no space and draws nothing.

On the web it is an `IntersectionObserver`: no scroll listener, so no work on the frames where
nothing crosses, and the measuring happens off the main thread. Photon compares bounds with the
surface once a frame, on a walk it is already doing.

Both clip. A row scrolled out of a `ScrollView`, or out of a `Box` that clips, is not on screen. On
Photon what counts as visible narrows through each clip, the same way paint and input already
narrow; on the web the observer clips to every ancestor by itself. So a windowed list only loads
what the reader can see, which is the job this makes cheap. *Clipping narrowed on Photon since
0.2.0-preview.21.*

Two things had to be true on the web before any of it reported anything, and both were false when
this shipped (fixed in **0.2.0-preview.21**):

- **The marker goes on the CHILD**, never on the layout-transparent wrapper. `display: contents`
  generates no box, so an observer pointed at the wrapper watches a 0×0 rectangle at the origin. It
  reports faithfully, about a place the heading never is.
- **The observers attach after the pass has been WRITTEN.** A pass produces a tree; the render
  manager writes it once the pass returns. Committing inside the pass looked for elements that did
  not exist yet, found none, and cleared the declarations, so a freshly hydrated page carried every
  marked node with no observer, and only a later re-render attached them. On a page where nothing
  else ever changes, that is never.

## Where a link leaves the reader

*Since **0.2.0-preview.23***  <!-- eq:since 0.2.0-preview.23 symbol="bool KeepsPosition" src="src/eQuantic.UI.Primitives" -->

```csharp
new Link("/docs/Storage", Text("Storage")) { KeepsPosition = true }
```

A navigation starts the new page at its top, which is right for a link that takes you somewhere
else and wrong for one that swaps a panel beside a list you were half-way down. A documentation
sidebar is the case that names it: the shell is preserved and only a couple of hundred nodes are
patched, and then everything jumps to the top, which reads, to the person looking at it, exactly
like the page reloaded.

Chrome that keeps its OWN scrolling never had the problem and does not need this. It is for the
layouts where the list and the content share one scroll.

## A link that opens beside the page

*Since **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="bool OpensBeside" src="src/eQuantic.UI.Primitives" -->

```csharp
Link("/terms", Text("terms of use"), opensBeside: true)
```

A form that keeps its draft in the page's state loses it when a link beside its consent box takes the
reader away. `opensBeside:` opens the destination in a new tab, cut from the page (`target="_blank"
rel="noopener noreferrer"`, on the server and after hydration alike), and the router leaves the click to
the browser. On Photon an absolute `http` or `https` destination goes to the system's browser and the
app stays where it is; a route of the app's own navigates in place, since there is no second page to
open it in.

## Opening what an action answered with

*Since **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="ValueTask<bool> OpenAsync" src="src/eQuantic.UI.Primitives" -->

```csharp
Button("See the PDF", onPressed: async () =>
{
    var address = await PrepareCatalogue();           // a [ServerAction]
    await Navigator.Of(context).OpenAsync(address);   // or DownloadAsync(address, "Catalogue.pdf")
})
```

A handler that awaited a Server Action opens the address it answered with, without a second press on a
link. `OpenAsync` opens it beside the app (a new tab cut from the page on the web, the system's browser
on Photon), and `DownloadAsync` hands the file over under a name: the browser downloads a file of the
page's own origin under it, and opens another origin's in a tab, since it would ignore the name and
navigate the page away. Both answer whether it happened: false when the browser blocked the tab (a
browser lets a page open one for a few seconds after a person's press, and an awaited action stays
inside them), where the target opens nothing (a server's render), and for any scheme but `http` and
`https`, which never opens. An address relative to the page resolves against it on the web; Photon has
no page, so it takes an absolute address and refuses the rest. A file the app holds in memory is
`IFileSaver`'s. *How does Flutter solve it?* `url_launcher`'s `launchUrl`, a plugin; here it ships with
the navigator.

## Which destinations a link carries

A `Link`, a `TextRun` with a `Destination` and a link in `Markdown` write their destination on the web
only when it is a path (relative or rooted), a query, a fragment, a protocol-relative address, or an
`http`, `https`, `mailto` or `tel` URL. Any other scheme is written as no `href` at all: the text stays,
and it leads nowhere. A `javascript:` destination is the reason, since a browser runs it when the link
is followed, and a reader's Markdown can carry one. The scheme is read as the browser reads it, letter case and
the characters it ignores included. On Photon a pressed link hands its destination to the app's
`NavigationRequested`, and an `IUrlLauncher` opens only what the app's `OpenUrlPolicy` allows.

## Showing an overlay that nothing opened

*Since **0.2.0-preview.16***  <!-- eq:since 0.2.0-preview.16 symbol="class InFlow" -->

```csharp
InFlow(Dialog("Delete this?", "It cannot be undone.", [new DialogAction("Delete")]))
InFlow(Drawer(content))          // no `open: true` needed, see below
InFlow(BottomSheet(content))
InFlow(Popover(trigger, panel))
```

A dialog, a drawer, a sheet and a popover only exist once something opens them, and when they do
they take the whole viewport: a scrim over the page, the surface centred or pinned in front of it,
an Escape binding, an enter animation. A page that wants to SHOW one (documentation, a design
review, a visual-regression suite) wants the surface and none of that. Five components rendered
blank.

`InFlow` states the intent; each overlay answers it by building its panel and nothing else, because
the component is the only thing that knows what its surface is.

In the flow there is **no open or closed**: the panel is placed, therefore it is there. `Open`
governs whether the LAYER exists, and there is no layer. A drawer hugs its content rather than
filling the viewport (full height belongs to the edge it is pinned to, and it has no edge); a
popover draws its panel without its trigger; a `PullToRefresh` rests with its indicator uncovered,
since nothing can be pulled.

It is not a preview mode: the surface is real, with real actions. What is dropped is the
presentation. And the intent ends with the node: a dialog opened for real beside a previewed one
still takes the viewport.

## Showing a state that has not happened

*Since **0.2.0-preview.15***  <!-- eq:since 0.2.0-preview.15 symbol="class Simulated" -->

```csharp
Simulated(SimulatedState.Hovered, Button("Save"))
Simulated(SimulatedState.Pressed | SimulatedState.Focused, IconButton(Icons.Check, "Done"))
```

A pressed button cannot be handed to a constructor: pressed is something the host observes, not
something a tree states. So a documentation gallery, a design review and a visual-regression suite
could only ever show a control's rest state, and the three states a reader most wants to compare
were the three no page could draw.

One node rather than a property on every interactive component: it composes, it covers the
components that do not exist yet, and it works for a control nested three levels inside a card being
previewed. Nested previews COMBINE: a hovered card holding a pressed button is two nodes, and the
inner one does not turn the outer's hover off.

It changes only what is DRAWN. Nothing is invoked, no state is entered, no handler runs, and the
state ends with the node: the control beside it behaves normally.

On the web, `:hover` and `:focus-visible` cannot be forced from CSS (nothing can, which is the
point of a pseudo-class), so the diffs those rules carry are folded into the base rule instead.
Same declarations, so the preview is the real thing rather than an approximation of it. A simulated
press reuses the very selector body a real press uses, which is what keeps the two from drifting.

## An embedded page: `WebFrame`

`WebFrame` shows a document that is not the app's, by its address or handed over whole, isolated
from the tree around it: a payment provider's checkout, a map, a video, the playground's preview.

```csharp
WebFrame(WebContent.Url("https://checkout.example.com/pay"), "Payment",
    sandbox: WebSandbox.Scripts | WebSandbox.SameOrigin | WebSandbox.Forms | WebSandbox.Popups
        | WebSandbox.Payment)
```

The title is what assistive tech announces the frame as, so it is not optional. The frame fills
what its parent offers unless it is given a size, since a document has no size of its own to ask.

`WebSandbox` says what the document may do, and nothing that is not named is allowed. It starts at
`Scripts` alone. Four flags loosen the frame's own isolation: `Scripts`, `SameOrigin`, `Forms` and
`Popups`. The rest hand the document something its page may use, which a browser refuses an
embedded page of another origin until the page hands it over:

| Flag | What the document may do |
| --- | --- |
| `Payment` | take a payment through the device's wallet (Apple Pay, Google Pay) |
| `Camera` | ask for the camera |
| `Microphone` | ask for the microphone |
| `Location` | ask where the device is |
| `Fullscreen` | fill the screen, as a video player does |
| `CopyToClipboard` | copy into the clipboard (reading it is not handed over) |
| `Passkeys` | sign in with a passkey, and create one |

A checkout embedded from a payment provider offers the card without `Payment`, and the wallets
only with it. A capability handed over is still the person's to grant: a document given the
camera asks for it as the page would, and the person may refuse. The wallet and a passkey also need `SameOrigin`, because a document without its origin is refused
both, and a page hands over only what it has: a `Permissions-Policy` header the host, or a proxy in
front of it, sends that denies the page a capability denies it to every frame on the page.

*Since **0.2.0-preview.67***  <!-- eq:since 0.2.0-preview.67 symbol="Payment = 16" src="src/eQuantic.UI.Primitives" -->

On the web the server and the browser write the frame the same way, the isolation into the
iframe's `sandbox` and what the page hands over into its `allow`, so a wallet does not appear only
once the page has finished loading. Photon has no surface for a web document yet, and when it has
one it reads the same flags.

### Talking to the framed page

*Since **0.2.0-preview.76***  <!-- eq:since 0.2.0-preview.76 symbol="interface IFrameHost" src="src/eQuantic.UI.Primitives" -->

A frame and the document in it can talk, and both sides are C#: an editor that frames the site it
edits hears which text was tapped there, and tells the frame to read its texts again after a save.

The page that frames hears with `onMessage` and posts with `post`:

```csharp
public sealed class SiteEditor : StatefulComponent
{
    private FramePost? _refresh;
    private string _editing = "";

    private void Selected(FrameMessage message)
    {
        if (message.Kind == "select") SetState(() => _editing = message.Data);   // "text:Home_Title"
    }

    private void Saved() => SetState(() =>
        _refresh = new FramePost((_refresh?.Version ?? 0) + 1, "refresh", _editing));

    public override VisualNode Build(ComponentContext context) =>
        WebFrame(WebContent.Url("https://site.example.com/?preview=ticket"), "The site",
            sandbox: WebSandbox.Scripts | WebSandbox.SameOrigin,
            onMessage: Selected, post: _refresh);
}
```

The framed page takes `IFrameHost`, and asks whether it is framed in `OnMount`:

```csharp
public sealed class EditableHome(IFrameHost host) : StatefulComponent
{
    private IDisposable? _messages;
    private bool _editing;
    private int _reads;

    protected override void OnMount()
    {
        _messages = host.Subscribe(message =>
        {
            if (message.Kind == "refresh") SetState(() => _reads++);
        });
        SetState(() => _editing = host.IsFramed);
    }

    protected override void OnUnmount() => _messages?.Dispose();

    private void Tapped(string key) => host.Post("select", $"text:{key}");
}
```

The app says which pages may frame its pages and talk to them, in `Program.cs` or in configuration:

```csharp
ui.AllowFrameHostOrigins("https://backoffice.example.com")
```

```json
{ "EQuantic": { "FrameHost": { "AllowedOrigins": [ "https://backoffice.example.com" ] } } }
```

A message is two strings, a `Kind` the app names and `Data` it writes and reads, and
`FrameMessage.Origin` is the origin the browser stamped on it, never one the message claims. Who is
heard is decided before any callback runs:

- The frame hears only the document it loaded, from the origin of its address. A message from the
  page's own window, from another frame, or from the frame after it navigated to another site is
  dropped. A post is addressed to that same origin, so the browser delivers it to no other document.
- The framed page hears only the page that frames it, and only when that page's origin is one the
  app allows. It posts to the allowed origins by name, so a page of any other origin that frames it
  receives nothing. A value that is not an origin stops the app at start.
- The allowed origins alone may frame the app's pages, besides the app's own, with the
  Content-Security-Policy on or off. With it off, each page carries
  `Content-Security-Policy: frame-ancestors 'self'` and the allowed origins, and nothing else. With
  it on, its own `frame-ancestors` carries them, and `AllowFramingBy` lets a page frame without being
  heard. A page that shows editing controls when framed cannot be framed by another site.
- An `http` origin is refused at start outside Development, since anyone on the network between the
  browser and it could pose as it, unless its host is the loopback (`localhost`, `127.0.0.1`, `[::1]`).

A post is data, as a scroll request is: the frame sends each `Version` once, after the page has
drawn, to the document in it at that moment. A document still loading misses it, so a framed page
that needs to be told something asks first.

A frame that talks needs `SameOrigin` and a document loaded by address. Without `SameOrigin` the
browser gives the document an opaque origin, and a document handed over whole has none of its own,
so no message could be traced to either. The page refuses such a frame, on the server and in the
browser, with a message naming the fix. It never adds `SameOrigin` for you, since that would loosen
the isolation you chose.

Outside a frame `IFrameHost` is inert: `IsFramed` is false, a post goes nowhere and nothing arrives.
On the server it is the same, so the page renders there as a page nobody frames, and reading
`IsFramed` in `OnMount` keeps the browser's first frame the server's. Photon has no surface for a
web document yet and registers no `IFrameHost`, so a page shared with Photon takes `IFrameHost?`.
A native web view will answer the same members through its script message handlers.

## See Also

- [Write-Once Components](WriteOnceComponents): the shared architecture these components ride on
- [Design System](DesignSystem): tokens, density, theming, the atomic style engine
- [Code Editor](CodeEditor): the editor model, `CodeBlock` and `CodeEditor`
- [Server Integration](ServerIntegration): SSR, SEO, and server configuration
