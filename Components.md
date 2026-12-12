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
is a `Drawer` on either. The bar's title, leading slot and actions, and a destination's icon, are nodes, not strings or catalog glyphs ([Navigation takes your own content](FieldsAndStyles#navigation-takes-your-own-content)).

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

## See Also

- [Interaction and Accessibility](Interaction)
- [Fields and Styles](FieldsAndStyles)
- [Lists and Data](ListsAndData)
- [Layout, Links and Overlays](LayoutLinksAndOverlays)
- [Write-Once Components](WriteOnceComponents): the shared architecture these components ride on
- [Design System](DesignSystem): tokens, density, theming, the atomic style engine
- [Code Editor](CodeEditor): the editor model, `CodeBlock` and `CodeEditor`
- [Server Integration](ServerIntegration): SSR, SEO, and server configuration
