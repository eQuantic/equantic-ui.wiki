# Components

> 🌐 This page in: **English** · [Português](Components-pt-BR) · [Español](Components-es) · [Français](Components-fr) · [Deutsch](Components-de)

The component library (`eQuantic.UI.Components`) is **write-once**: every component is authored
once in C# against the abstract vocabulary in `eQuantic.UI.Primitives`, and realized per target,
DOM + CSS on the web, GPU pixels through [Photon](Photon) on native. Not "two similar APIs",
literally the same class. The architecture (layers, realizers, hydration parity) is documented in
[Write-Once Components](WriteOnceComponents).

This page is the component model and the catalog. What the components share has a page of its own:

- [Interaction and Accessibility](Interaction): the keyboard, focus, what a screen reader hears, and
  the content a component takes.
- [Fields and Styles](FieldsAndStyles): a field for each kind of value, and a style of your own.
- [Lists and Data](ListsAndData): recycling lists, trees, the sheet, sorting, dropping and tables.
- [Layout, Links and Overlays](LayoutLinksAndOverlays): placing over a corner, repeating grids, what
  is on screen, links, overlays and embedded pages.

## The component model

| Type | Description |
|------|-------------|
| `StatelessComponent` | Depends only on its properties. Override `Build(ComponentContext)` to return the tree. |
| `StatefulComponent` | Holds persistent internal state; `SetState` triggers a rebuild. |

Whether the person asked for less motion reaches a component the same way, as `context.ReducedMotion` ([A component asks for less motion](DesignSystem#a-component-asks-for-less-motion)). So does the mode the app draws in, as `context.AppMode`, for the few components that show it ([A component shows the mode](DesignSystem#a-component-shows-the-mode)).

`ComponentContext` is the door everything target-dependent comes through: the theme,
[Density](DesignSystem), text measurement (`MeasureText`/`MonoAdvance`), and capability services
taken by constructor (`IThemeController`, `ITextClipboard`, device capabilities). Components author
**tokens, never resolved colors**, so one built tree realizes in light or dark.

Events are typed properties (`OnPressed`, `OnChanged`, `OnSelectionChanged`, …) carrying C#
delegates; the same handler runs on both targets.

> The low-level web layer (`HtmlElement`, `ClassName`, `DynamicElement`) still exists for
> web-only escape hatches. See [Styling](Styling).

### A component reads the person's text size

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="record TypeScale" src="src/eQuantic.UI.Primitives" -->

`context.TypeScale` is the person's text size as the frame states it, a `TypeScale`. `context.TypeScale.Factor` is the factor body text grows by, 1 at the platform's default. A size a component computes from a style comes from `TypeStyle.ScaledSize` or `ScaledLineHeight` at that value, so it is the size the text is drawn at; multiplying by the factor misses a role's ceiling, its table and the platform's own curve.

```csharp
public override VisualNode Build(ComponentContext context)
{
    // The line box the text below is drawn in, at the person's text size.
    var row = context.Theme.Type(TypeRole.BodyM).ScaledLineHeight(context.TypeScale);
    return Box(new BoxStyle { Height = row * 3 }, Text(Summary, TypeRole.BodyM, maxLines: 3));
}
```

It is the system's answer on Photon, 1 on the server and in an email, and in the browser 1 while a served page hydrates and then the browser's answer, followed while the page is open. The type itself needs none of this: the text is set at the person's size with no component reading anything.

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

A base may take arguments, and declare members a subclass implements. `: base(controller)` hands the
base's constructor what the subclass is built with, as C# hands it, and a member the base declares
`abstract`, its `Build` included, stays abstract in its twin for the subclass to implement. The
spreadsheet's views, the grid and its bars, share their lifecycle this way, through `SheetView`.
(*Since 0.3.0-preview.2*)

What a base may NOT carry is a `[ServerAction]`. The server registers an action under the name of
the CONCRETE component (it skips abstract types and walks inherited methods), so an action declared
on the base would be invoked under an id nothing serves, and the page would get "action not found"
with no error on either side. `EQ2012` refuses the shape: declare the action on the concrete
component. On the component itself a `[ServerAction]` is fine whether it is stateful or stateless.

## Catalog

Every component here is a class of `eQuantic.UI.Components`, in scope in every file of an app
with no `using`. A name links to the component's reference page: an example, every prop with its
type and default, its states, and what a screen reader hears. A component with no reference page
links to the section that teaches it.

### Actions and inputs

| Component | What it is for |
|-----------|----------------|
| [`Button`](https://ui.equantic.tech/docs/api-Button) | An action, in ten semantic variants and four sizes. |
| [`IconButton`](https://ui.equantic.tech/docs/api-IconButton) | An action shown as a glyph alone, with the name a screen reader says. |
| [`TextInput`](https://ui.equantic.tech/docs/api-TextInput) | A line of text, with a title above it and a line for help or an error below. |
| [`SearchField`](https://ui.equantic.tech/docs/api-SearchField) | A query, with Enter to submit it apart from each keystroke. |
| [`Checkbox`](https://ui.equantic.tech/docs/api-Checkbox) | A yes or a no, or a mixed state for a group. |
| [`Switch`](https://ui.equantic.tech/docs/api-Switch) | A setting that applies the moment it flips. |
| [`RadioGroup`](https://ui.equantic.tech/docs/api-RadioGroup) | One of two to five options, all of them visible. |
| [`Select`](https://ui.equantic.tech/docs/api-Select) | One of many options, in a list that opens under the field. |
| [`SegmentedControl`](https://ui.equantic.tech/docs/api-SegmentedControl) | One of two to four choices in a strip, filtering the current view. |
| [`Slider`](https://ui.equantic.tech/docs/api-Slider) | An approximate value in a range, from 0 to 1 unless you say otherwise. |
| [`Stepper`](https://ui.equantic.tech/docs/api-Stepper) | A bounded whole number, one step at a time. |
| [`NumberInput`](FieldsAndStyles#a-whole-number-with-its-unit-numberinput) | A whole number typed with its unit. |
| [`MoneyInput`](FieldsAndStyles#money-moneyinput-and-currency) | An amount of money in a currency. |

```csharp
Column(gap: Space.S4, children:
[
    new TextInput(_email, v => SetState(() => _email = v), title: "Work email", kind: TextEntryKind.Email),
    new Select(["Personal", "Business"], _account, i => SetState(() => _account = i), title: "Account"),
    new Checkbox(_accepted, () => SetState(() => _accepted = !_accepted), title: "I accept the terms"),
    new Button("Create account", onPressed: CreateAccount) { Disabled = !_accepted },
])
```

### Surfaces and display

| Component | What it is for |
|-----------|----------------|
| [`Card`](https://ui.equantic.tech/docs/api-Card) | A surface that groups one child: elevated, outlined or filled. |
| [`Divider`](https://ui.equantic.tech/docs/api-Divider) | A hairline between groups of content. |
| [`Badge`](https://ui.equantic.tech/docs/api-Badge) | A count, or a dot that only marks presence. |
| [`Chip`](https://ui.equantic.tech/docs/api-Chip) | A short token for a filter, a tag or an entity, that can be selected or removed. |
| [`Avatar`](https://ui.equantic.tech/docs/api-Avatar) | A person: a photo, the initials or a neutral glyph, with a presence dot. |
| [`Banner`](https://ui.equantic.tech/docs/api-Banner) | A message about the page that stays in its flow, with up to two actions. |
| [`ProgressBar`](https://ui.equantic.tech/docs/api-ProgressBar) | Progress along a track, measured or not. |
| [`EmptyState`](https://ui.equantic.tech/docs/api-EmptyState) | What a collection shows when it is empty, and the action that fills it. |
| [`Skeleton`](https://ui.equantic.tech/docs/api-EmptyState) | The shape of content that is still loading. |

```csharp
new Card(Column(gap: Space.S3, children:
[
    Row(gap: Space.S3, cross: CrossAlign.Center, children:
    [
        Avatar("AB", name: "Ana Beatriz", status: PresenceStatus.Online),
        Text("Ana Beatriz", TypeRole.Title),
        new Chip("Admin", ChipKind.Tag),
    ]),
    new ProgressBar(0.6f) { Label = "Profile complete" },
]), CardKind.Outlined)
```

### Navigation

| Component | What it is for |
|-----------|----------------|
| [`AppBar`](https://ui.equantic.tech/docs/api-AppBar) | The bar on top of a screen: a title, an action before it and others after. |
| [`Tabs`](https://ui.equantic.tech/docs/api-Tabs) | Sibling views inside one screen. |
| [`BottomNavigation`](https://ui.equantic.tech/docs/api-BottomNavigation) | Three to five top-level destinations along the bottom of a phone. |
| [`NavigationRail`](#one-set-of-destinations-for-every-window-width) | The same destinations down the leading edge of a tablet. |
| [`Drawer`](https://ui.equantic.tech/docs/api-Drawer) | Destinations in a side panel, for more than a bar or a rail can hold. |
| [`Menu`](https://ui.equantic.tech/docs/api-Menu) | A list of actions anchored to a trigger. |
| [`Breadcrumb`](https://ui.equantic.tech/docs/api-Breadcrumb) | The path back up a hierarchy, on a wide screen. |
| [`Pagination`](https://ui.equantic.tech/docs/api-Pagination) | A long result set, page by page. |
| [`PageIndicator`](https://ui.equantic.tech/docs/api-PageIndicator) | The position in a carousel or an onboarding pager. |
| [`ListDetail`](#listdetail-a-list-beside-a-detail) | A list beside a detail, one pane at a time on a phone. |

```csharp
NavItem[] destinations =
[
    new(Icon(Icons.Mail), "Inbox"),
    new(Icon(Icons.Calendar), "Agenda"),
    new(Icon(Icons.Person), "Profile"),
];
return new AdaptiveNode(
    Column(children: [Screen(), new BottomNavigation(destinations, _tab, i => SetState(() => _tab = i))]),
    expanded: Row(children: [new NavigationRail(destinations, _tab, i => SetState(() => _tab = i)), Screen()]));
```

#### One set of destinations for every window width

*Since **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="class NavigationRail" src="src/eQuantic.UI.Components" -->

The bar and the rail are the same destinations for two window widths: hand one `NavItem` list to
both inside an `AdaptiveNode`, as above, and the shell follows the window, the bar along the bottom of a
phone and the rail down the leading edge of a tablet, with no listener and no second state. The bar takes 3 to
5 destinations and the rail 3 to 7; past that, the answer is a `Drawer` on either. The app bar's
title, leading slot and actions, and a destination's icon, are nodes of your own, not strings or
catalog glyphs ([Navigation takes your own content](FieldsAndStyles#navigation-takes-your-own-content)).

#### Where the rail's destinations sit

*Since **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="TheRailsDestinationsSitWhereTheAppSays" src="tests/eQuantic.UI.Web.Tests" -->

The rail's destinations sit where its `Alignment` says: at the top by default, where Material puts
them, or in the centre under a header.

#### ListDetail: a list beside a detail

*Since **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="class ListDetail" src="src/eQuantic.UI.Components" -->

`ListDetail` is the third shape, and the first component in the catalog that is itself ADAPTIVE: a
list beside a detail on a wide window, one pane at a time on a phone.

The app owns the DATA: a builder for the list, and one for the detail once something is chosen. The
component owns the RULE, which is the part every app was about to write again, and would have
written twice, because the two widths look like two different screens and are not:

```csharp
ListDetail(
    list: () => Inbox.List(_selected, index => SetState(() => _selected = index)),
    detail: _selected is { } chosen ? () => Inbox.Detail(context.Theme, chosen) : null,
    onBack: () => SetState(() => _selected = null),
    listTitle: () => "Inbox",
    title: () => _selected is { } open ? Inbox.Items[open].Title : null,
    placeholder: EmptyState(Icon(Icons.Mail), "Pick a message",
        "Choose one on the left and it opens here."))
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

#### ListDetail's titles take your own content

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="Func<VisualNode?>? listTitle" src="src/eQuantic.UI.Components" -->

The list's title and the detail's are builders like the panes, `Func<VisualNode?>?`, because each is drawn in both
shapes. They are arguments after `onBack`. A string reads through the lambda, and any node of the app's own, a glyph
beside the words or a count, is the bar's title and its heading:

```csharp
ListDetail(
    list: () => Inbox.List(_selected, index => SetState(() => _selected = index)),
    detail: _selected is { } chosen ? () => Inbox.Detail(context.Theme, chosen) : null,
    onBack: () => SetState(() => _selected = null),
    listTitle: () => Row(gap: Space.S2, children: [Icon(Icons.Mail), Text("Inbox")]),
    title: () => _selected is { } open ? Inbox.Items[open].Title : null,
    placeholder: EmptyState(Icon(Icons.Mail), "Pick a message",
        "Choose one on the left and it opens here."))
```

The detail's builder also runs with nothing chosen, for the wide pane that holds the placeholder, so it answers for
that too, and a builder that returns nothing draws no bar.

#### One title names the screen

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="int headingLevel = 1" src="src/eQuantic.UI.Components" -->

A screen has one level-1 heading, and a wide window shows both titles. The list's is that heading and the detail's is
one level under it, so a reader who jumps by heading finds "Inbox", and what is open under it. On a phone the one pane on
screen has the level-1 heading, and so has the detail where the list has no title.

Under a bar of your own that already names the screen, say the level the list-detail starts at. Two bars you place side
by side take the same argument:

```csharp
// under AppBar("Mail"): the list's title is a 2 and the open item's a 3
ListDetail(list, detail, listTitle: () => "Inbox", title: () => open?.Title, headingLevel: 2)
// over a second pane, beside the bar that names the screen
AppBar("Message", headingLevel: 2)
```

`headingLevel` goes from 1 to 6 and throws on anything else. It changes nothing that is drawn. `SliverAppBar` takes it
too.

### Overlays

| Component | What it is for |
|-----------|----------------|
| [`Dialog`](https://ui.equantic.tech/docs/api-Dialog) | A decision that interrupts, with at most two actions. |
| [`BottomSheet`](https://ui.equantic.tech/docs/api-BottomSheet) | A surface that rises from the bottom and is dragged down to dismiss. |
| [`Toast`](https://ui.equantic.tech/docs/api-Toast) | A short confirmation of what happened, with at most one action. |
| [`Popover`](https://ui.equantic.tech/docs/api-Popover) | A small surface anchored to its trigger, for secondary content. |
| [`Tooltip`](https://ui.equantic.tech/docs/api-Tooltip) | The name of an icon-only control, on hover or a long press, with no JavaScript. |

An overlay is on screen while the page builds it, and gone when the page stops building it: there
is no `Show()` to call and nothing to close.

```csharp
_confirming
    ? new Dialog("Delete card?", "Its automatic payments will stop.",
    [
        new DialogAction("Keep card", () => SetState(() => _confirming = false), Variant.Ghost),
        new DialogAction("Delete", DeleteCard, Variant.Destructive),
    ])
    : new Button("Delete card", Variant.Destructive, onPressed: () => SetState(() => _confirming = true))
```

### Lists and data

| Component | What it is for |
|-----------|----------------|
| [`List`](https://ui.equantic.tech/docs/api-List) and `ListItem` | Rows with a title, a subtitle, and slots before and after. |
| [`ListView`](https://ui.equantic.tech/docs/api-ListView) | A list that builds only the rows on screen, for thousands of them. |
| [`Accordion`](https://ui.equantic.tech/docs/api-Accordion) | Rows that open to show more. |
| [`Table`](https://ui.equantic.tech/docs/api-Table) | Rows and columns of plain values. |
| [`DataTable`](https://ui.equantic.tech/docs/api-Table) | A table a person sorts, selects from and resizes. |
| [`TableView`](TableView) | A window onto a grid on two axes. |
| [`TreeView`](ListsAndData#treeview-a-tree-the-keyboard-walks) | A tree that loads as it opens. |
| [`Spreadsheet`](ListsAndData#spreadsheet-the-editable-grid) | An editable grid of cells, with formulas. |

```csharp
ListView(count: _messages.Count, itemExtent: 68, itemBuilder: i =>
    ListItem(_messages[i].From, _messages[i].Subject, onPressed: () => Open(i),
        leading: Avatar(_messages[i].From)),
    height: SizeValue.Fill)
```

One limit, named because it is a gap and not a choice: a selectable list is still a row of separate
Tab stops, not one stop with ↑/↓ and Space. So `ListItem.Selected` states `aria-current="page"`, a
navigation destination, and not `aria-selected` in a `listbox`, which would need the one stop the
`List` does not give yet.

#### A row's height and its divider

*Since **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="class ListHandoffFidelityTests" src="tests/eQuantic.UI.Web.Tests" -->

A row is 52, 68 or 88 tall for one, two and three lines (`subtitleLines: 2` asks for the third, so
a settings subtitle can take a second sentence), and the `List` insets each divider to where the row
above starts its text, so a hairline never cuts across an icon. It reads that from the slot: an
`Icon` carries its size and an `Avatar` its tier, and only a slot the app built itself states a
`LeadingWidth`.

### Touch

| Component | What it is for |
|-----------|----------------|
| [`PullToRefresh`](https://ui.equantic.tech/docs/api-PullToRefresh) | A list refreshed by pulling past its top. |
| [`SwipeableRow`](https://ui.equantic.tech/docs/api-SwipeableRow) | One action revealed by swiping a row. |

```csharp
new PullToRefresh(Inbox(), onRefresh: () => _ = ReloadAsync()) { Refreshing = _loading }
```

### Code

| Component | What it is for |
|-----------|----------------|
| [`CodeBlock`](https://ui.equantic.tech/docs/api-CodeBlock) | Highlighted code a reader can copy. |
| [`CodeEditor`](CodeEditor) | Code a person edits: caret, selection, keyboard and completion. |

```csharp
new CodeBlock(_source, "csharp") { Caption = "Program.cs", ShowLineNumbers = true }
```

## See Also

- [Interaction and Accessibility](Interaction)
- [Fields and Styles](FieldsAndStyles)
- [Lists and Data](ListsAndData)
- [Layout, Links and Overlays](LayoutLinksAndOverlays)
- [Write-Once Components](WriteOnceComponents): the shared architecture these components ride on
- [Design System](DesignSystem): tokens, density, theming, the atomic style engine
- [Code Editor](CodeEditor): the editor model, `CodeBlock` and `CodeEditor`
- [Server Integration](ServerIntegration): SSR, SEO, and server configuration
