# Lists and Data

> 🌐 This page in: **English** · [Português](ListsAndData-pt-BR) · [Español](ListsAndData-es) · [Français](ListsAndData-fr) · [Deutsch](ListsAndData-de)

The components that hold many items: a list that recycles its rows, a scroll view of lists, a tree,
the editable sheet, lists a pointer puts in order, blocks that land where they are dropped, and a
table whose columns a person orders and sizes. The catalog of components is in
[Components](Components).

## ListView: the recycling list

A list that only BUILDS the rows you can see: give it a count, a fixed per-item extent and a
builder by index, and it materializes the visible window plus an overscan margin. The rest of the
list is two spacers, so layout (and the scrollbar) see the true content height while ten thousand
rows cost what a screenful costs. Write-once: the same C# runs on Photon and on the web.

```csharp
ListView(count: 10_000, itemExtent: 44, itemBuilder: i => RowFor(i),
    width: SizeValue.Fill,
    height: SizeValue.Fill)   // the list is a WINDOW, give it one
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
- A `ScrollView` whose content holds nothing that takes the keyboard, a page of words, is a Tab stop itself, so
  a person without a pointer can scroll it: the arrows along its axis move a line, Page Up, Page Down and the
  space bar a page (Shift goes back), and Home and End go to its ends. One that holds a control is reached
  through the control and takes no stop of its own. The stop is decided from the tree, before layout, as the web
  must decide it when it writes the page, so a view whose content fits is a stop too, on both targets alike.
  *Since 0.3.0-preview.2*.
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
- `SliverContext(Theme)` is handed beside the constraints to every `Layout` and `Build`, the same for every sliver of the view: the theme the view builds in, which a sliver's extent may depend on, as a bar's toolbar height is the theme's. A sliver that holds another calls its with the context it was given, and one that holds several hands each a context of its own ([below](#a-sliver-of-your-own-that-holds-several)).
- `SliverGeometry(ScrollExtent, PaintExtent, FirstBuilt, LastBuilt, MaxScrollObstructionExtent, Inner)` is what the sliver answers. `MaxScrollObstructionExtent` is how much of the viewport's start the sliver keeps covered however far the view scrolls (a pinned header answers its `minExtent`), and the view adds it to the `Overlap` of the slivers after it. `Inner` is the geometries of the slivers a group laid out. The last three default, so a sliver that has none of them says nothing.

The view builds again only when a sliver's built range moves, one inside a group included.

`ListView` is a `CustomScrollView` of one `SliverList`.

The difference from Flutter: the protocol runs in the scroll view's build pass, from the offset and viewport the realized frame reports, not in layout. A list whose items measure themselves is not supported. A box that measures itself, one at a time between the lists, is a [`SliverToBoxAdapter`](#slivertoboxadapter-a-box-as-tall-as-its-content).

### The width a sliver is handed

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="eQuantic.UI.Components.SliverConstraints.CrossAxisExtent.get -> float" src="src/eQuantic.UI.Components" -->

`SliverConstraints` carries `CrossAxisExtent` as its last member: the width across the scroll axis the view has to lay content in, which is the room inside the scroller, with a scrollbar that takes space left out. A sliver that holds others hands them its own, `constraints.CrossAxisExtent`.

## SliverGrid: a grid that builds only the rows in view

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class SliverGrid" src="src/eQuantic.UI.Components" -->

`SliverGrid(count, gridDelegate, itemBuilder)` is a grid of `count` tiles of one size in a `CustomScrollView`, beside other slivers. It builds only the rows in view and in the cache around them, so ten thousand tiles cost the rows a person can see, where a `Grid` holds a node for every tile it is given. The delegate says how many columns there are and how big a tile is. The builder makes the tile at an index, and is asked only for the indices of the rows being built. It is written with `new`, like the other slivers.

```csharp
// A list, then a grid of photos: each builds only what is in view.
CustomScrollView(
    slivers:
    [
        new SliverList(count: recent.Count, itemBuilder: i => RecentRow(recent[i]), itemExtent: 56),
        new SliverGrid(photos.Count,
            new SliverGridDelegateWithMaxCrossAxisExtent(maxCrossAxisExtent: 200, mainAxisSpacing: 8,
                crossAxisSpacing: 8, childAspectRatio: 4f / 3),
            i => PhotoTile(photos[i])),
    ],
    width: SizeValue.Fill,
    height: SizeValue.Fill)
```

Two delegates, named as Flutter's are, answer the columns:

| Delegate | Columns |
|---|---|
| `SliverGridDelegateWithFixedCrossAxisCount(crossAxisCount, …)` | that many, sharing the width |
| `SliverGridDelegateWithMaxCrossAxisExtent(maxCrossAxisExtent, …)` | the fewest that keep every tile no wider than the maximum, and at least one |

```csharp
// Three columns sharing the width, square tiles, 8 points between them.
new SliverGrid(icons.Count,
    new SliverGridDelegateWithFixedCrossAxisCount(crossAxisCount: 3, mainAxisSpacing: 8, crossAxisSpacing: 8),
    i => IconTile(icons[i]))
```

Both take, after the first argument, `mainAxisSpacing` and `crossAxisSpacing` (the points between two rows and between two columns, 0 by default), `childAspectRatio` (a tile's width over its height, 1 by default) and `mainAxisExtent` (a tile's height, which wins over the aspect ratio when given, `null` by default). A count under one, a spacing that is negative or not finite, an aspect ratio at or below zero, a negative extent and a maximum at or below zero throw where they are written, and so does a negative `count`.

**The tile.** The columns share what the spacings leave of the width. With `n` columns, `W` points across and `s` points between two columns, a tile is `(W − (n − 1)s) / n` wide, and as high as `mainAxisExtent`, or as its width over `childAspectRatio`. The maximum-extent delegate takes `n = max(1, ceil((W + s) / (M + s)))`, with `M` the maximum, the fewest columns whose tile is no wider than `M`: across 630 points, with a maximum of 200 and 10 points between two columns, it draws four columns of 150. Each tile is exactly that size, whatever the builder returns.

**The window.** A window is whole rows, from the first tile of the first row in reach to the last tile of the last, so a scroll never moves a tile to another column. The grid's scroll extent is every row's, so the scrollbar measures the whole grid, and the view builds again only when the rows it builds change.

**The width.** Counting columns needs the width the view has to lay them across, `SliverConstraints.CrossAxisExtent`. The view reports the size of its viewport once it is known, and until it does the extent is the view's fixed `Width`, or else 800 points: the first window is built against that, a page served before the browser measured anything included, and the client corrects the count on its first frame.

**A delegate of your own.** Derive from `SliverGridDelegate` and answer a `SliverGridLayout` from the constraints and the context. It is asked each time the grid lays out, and runs on every target as the two above do. A layout of no column, or of a stride shorter than its tile, is refused with what the delegate answered, so count at least one column however narrow the view:

```csharp
// A delegate of its own: two columns on a narrow view, four on a wide one.
public sealed class ByBreakpoint : SliverGridDelegate
{
    public override SliverGridLayout GetLayout(SliverConstraints constraints, SliverContext context)
    {
        var columns = constraints.CrossAxisExtent < 600 ? 2 : 4;
        var tile = Math.Max(0, constraints.CrossAxisExtent - 8 * (columns - 1)) / columns;
        return new SliverGridLayout(columns, MainAxisStride: tile + 8, CrossAxisStride: tile + 8,
            ChildMainAxisExtent: tile, ChildCrossAxisExtent: tile);
    }
}
```

**Right to left.** The web starts a row at its reading start. Photon draws every row from the left, as all its layout does until [#197](https://github.com/eQuantic/equantic-ui/issues/197).

The differences from Flutter. The maximum-extent delegate counts `ceil((W + s) / (M + s))` columns, where Flutter 3.50.3 counts `ceil(W / (M + s))` and clamps nothing: in the last spacing below each multiple of `M + s`, the multiple included, Flutter draws tiles wider than the maximum its name states, and in the 630-point case above it draws three columns of 203.33. With no spacing the two counts are one. And, as for every sliver, the window is found in the scroll view's build pass, not in layout.

## SliverToBoxAdapter: a box as tall as its content

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class SliverToBoxAdapter" src="src/eQuantic.UI.Components" -->

`SliverToBoxAdapter(child)` puts any box between the slivers of a `CustomScrollView`: a search field, a note, a picture with its caption. The box lies across the whole width of the view and is as tall as what it holds, and you state no height. The slivers after it start where it ends, and follow it when it resizes: an image that loads, a section that opens, a window made narrower.

```csharp
// A note between two lists. Nobody says how tall it is.
CustomScrollView(
    slivers:
    [
        new SliverList(count: waypoints.Count, itemBuilder: i => WaypointRow(waypoints[i]), itemExtent: 56),
        new SliverToBoxAdapter(Column(gap: Space.S3, children: [Text(note.Title, TypeRole.Title), Text(note.Body)])),
        new SliverList(count: sightings.Count, itemBuilder: i => SightingRow(sightings[i]), itemExtent: 40),
    ],
    width: SizeValue.Fill,
    height: SizeValue.Fill)
```

**What is being read stays put.** When a box that lies wholly above the view's offset resizes, the offset moves with it, so the row at the top of the view stays at the top. When the box is in view, the offset stays where it is, so what was pressed stays under the pointer. On the web no frame shows the content moved. Photon draws one frame with it moved and puts it back in the next.

**It stays built.** The box is built whenever its parent builds, wherever the view has scrolled to, so what was typed in it is there on the way back. A `SliverMainAxisGroup` out of the view and its cache builds nothing, its boxes included, and still counts their last height. For many items take a `SliverList`, which builds only the ones in view.

**The first build.** A height is known once the box has been laid out, and until then it counts as 0. A page served before the browser measured anything holds the box whole and builds the slivers after it as if it were not there, which is a few more rows than show and never fewer, and the client corrects it on its first frame.

**Its key.** Where slivers are inserted or removed before a box, give the box a `key`. Its height and its state follow the key, and with no key they follow the box's position among the slivers.

### A sliver of your own that holds several

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="eQuantic.UI.Components.SliverContext.At(int index" src="src/eQuantic.UI.Components" -->

A sliver of the app's own that holds more than one hands each its own context, `context.At(index, sliver)`, to `Layout` and to `Build`. It is where the view keeps the height of a box, so two boxes handed the same context would share one number, and the view refuses that with an exception that names the call. `SliverMainAxisGroup` already does it.

```csharp
// A sliver that shows one of the two it holds: each at a place of its own, so each box keeps its own height.
public sealed class Either(bool first, Sliver one, Sliver other) : Sliver
{
    private Sliver Shown => first ? one : other;
    private int Index => first ? 0 : 1;

    public override SliverGeometry Layout(SliverConstraints constraints, SliverContext context) =>
        Shown.Layout(constraints, context.At(Index, Shown));

    public override VisualNode Build(SliverConstraints constraints, SliverContext context) =>
        Shown.Build(constraints, context.At(Index, Shown));
}
```

The differences from Flutter. When a box resizes above the offset, Flutter's adapter lets what is being read jump by the difference, and here it stays. A width the box states stands, where Flutter stretches the box over it. And, as the window of every sliver is found in the scroll view's build pass, a height arrives one build after the box is first laid out.

## SliverPersistentHeader, SliverMainAxisGroup and SliverAppBar: headers that pin and collapse

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class SliverAppBar" src="src/eQuantic.UI.Components" -->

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

**`SliverAppBar(title, leading, actions, flexibleSpace, expandedHeight, pinned, style, headingLevel)`** is an app bar that collapses. It occupies `expandedHeight`, or its toolbar's height when that is greater, and collapses to the toolbar. The toolbar, the leading slot and the actions, stays at the top of the view while the bar collapses, and leaves with the bar's end when the bar is not pinned. The toolbar's height, the bar's fill, its elevation once collapsed and the title's look are the theme's navigation slot, as an `AppBar`'s are, with `style` laid over it. Pinned, the bar stays once collapsed; not pinned, it scrolls away.

The bar has ONE title, `title`, and it is one heading at every stage of the collapse, the screen's level 1 unless `headingLevel` says another. With a flexible space, it is drawn at the bottom start of the expanded bar, `expandedTitleScale` times its size, and shrinks into the toolbar as the bar collapses. Without one it stays in the toolbar. The toolbar is a pinned header nested in the bar's, so it stays at the top by layout and not by a look: its buttons are where they are drawn for a pointer and for a screen reader alike.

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

An app's own sliver receives the view's `SliverContext` beside its constraints, and passes it on to the sliver it holds, or to [several](#a-sliver-of-your-own-that-holds-several) with a place for each:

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

The `AppBar` that is not a sliver no longer takes `Scrolled`: it follows the header it is in ([Upgrading](Upgrading#to-030-preview2)).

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
`role: NavigableRole.Tree`, whose rows hold `Pressable`s with `Role = PressableRole.TreeItem` and a
`TreePlace` (`Level`, `PositionInSet` and `SizeOfSet`, all from one, .NET's own names), and
`Navigable.OnTextSearch` for type-ahead. A key typed into a field inside a `Navigable` is the field's, and
a `FocusNode` the component holds, handed to a `Focus` around the composite, gives it the keyboard back with
`RequestFocus()` after such a field closes (see [Focus: a component holds the keyboard](Interaction#focus-a-component-holds-the-keyboard)).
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

  A sheet that calculates also names `References`, the tones a formula's references are drawn in while it is edited
  (a theme that names none gets tones derived from its data series). The entry's modes are Enter, Edit and, since
  0.3.0-preview.2, Point, in which an arrow or a press writes a reference; F2 leaves it and F4 cycles a reference's
  anchors. See [Formulas](Formulas#editing-a-formula).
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

*Since **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="interface ISheetCalculator" src="src/eQuantic.UI.Sheet" -->

A cell keeps what was typed (the formula bar shows it) and,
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

### A calculator of your own computes a step

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="void Recalculate(SheetRecalculation step)" src="src/eQuantic.UI.Sheet" -->

`Evaluate` and `Dependents` are one member now, `Recalculate(step)`. The document calls it once a step, and the calculator
hands each value over with `step.Hold(cell, value)`: for the cells the step wrote with no value yet (`step.Written`,
`step.Owed(cell)`), and for every cell whose value follows one of those, each after the cells it reads. `step.Now` is the
step's moment. What it replaced, side by side, is on
[Upgrading](Upgrading#a-calculator-of-your-own-computes-a-step-in-recalculate).

### A date or a time in the shapes Excel reads

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class SheetMomentReader" src="src/eQuantic.UI.Sheet" -->

A cell, a criterion and a function that takes a text read a date or a time as Excel does, in the culture's order, with its
months' names and its words for the morning and the afternoon:

| typed in `en-US` | holds |
|---|---|
| `1/31/2024`, `2024-01-31`, `31 Jan 2024`, `January 31, 2024` | 31 January 2024 |
| `1/31/29`, `1/31/30` | 31 January 2029, 31 January 1930 |
| `Jan 2024`, `1/2024` | 1 January 2024 |
| `1:30 PM`, `13:30` | half past one in the afternoon |
| `25:00`, `0:90` | twenty-five hours, an hour and a half |
| `January 31 2024`, `1:30PM`, `Wednesday, January 31, 2024` | the text typed: no comma, no space, a day of the week |

What the page's culture writes is read back in it, with its own characters, marks and clock: `2024年1月31日` in Japanese,
`31.1.2024 13.30` in Finnish. A code that is no date, `A10-12`, is text.

A month and one number are a year where the culture writes a day before its month and a month before its year, `jan/24` in
`pt-BR`, and a day in any other, `Jan 24` in `en-US`. A date typed without a year is of the current year on the clock of the machine.

### Copying a formula

*Since **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="public bool MoveRange" src="src/eQuantic.UI.Sheet" -->

A copy puts on the clipboard what the copied cells show: a cell holding `=A1` with A1 at 7 puts `7` there, and a sheet
with no calculator copies the cells' text as typed. The sheet also remembers what it copied, so a paste inside the sheet writes
the formulas with their relative references moved and the anchored ones held (`#REF!` off the grid), while text pasted
from another application is written as typed. See [Formulas](Formulas#references-that-follow-the-grid).

### Inserting, deleting and copying at Excel's size

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="public bool Insert(SheetAxis axis" src="src/eQuantic.UI.Sheet" -->

`SheetController.Insert` and `Delete` answer whether they did anything. An insert that would push a cell that holds
something off the sheet's last row or column changes nothing and answers `false`, as Excel refuses it, and the app says so
in its own words:

```csharp
var sheet = new SheetController(rows: 1_048_576, cols: 16_384);
var inserted = sheet.Insert(SheetAxis.Cols, at: 0); // false where XFD holds something
```

A delete takes the lines the sheet has, so a band that reaches past the last one ends there. The undo of either gives back
the cells, the lines and their sizes. A sheet is never larger than Excel's 1,048,576 rows by 16,384 columns.

A copy costs what the selection holds, whatever the sheet's size. A selection that reaches the sheet's last row or column,
a whole column or ⌘A, is written to the clipboard as far as its last cell in use, as Excel writes it, and a paste in the
same sheet still covers the whole selection, emptying what its empty cells land on. An empty cell copies as an empty
line, so pasting it clears a cell. A cut is spent by its first paste, on a sheet with no calculator too.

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
  layout decides (`Flex`, `Auto`) has no handle and takes what the others leave, a flexible one its `MinWidth`
  at least. A reader hears the handle as a separator with its width, on the web and on Photon.

A table that selects names the checkboxes of its selection column for a reader, in the app's culture: "Select
all rows" on the header's, and "Select row 2" on a row's, by its place among the rows. They draw no words beside
them, so they are named as any `Checkbox` that draws none is, by its `label`:
`Checkbox(value, onChanged, label: "Accept the terms")`. *Since 0.3.0-preview.2*.

Scope: on Photon a heading that does not sort is moved by a pointer only, since it has no control of its own
([#1599](https://github.com/eQuantic/equantic-ui/issues/1599)).

### What does not fit its column is cut

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="bool cut = true" src="src/eQuantic.UI.Components/DataTable.cs" -->

A column keeps the width it was given, whatever its cells hold, and a flexible one (`GridTrack.Flex`) takes what the
others leave, down to its `MinWidth`. What a cell draws past its column's edge is cut there, a heading included, on the
web and on Photon: no text runs over the next column. An amount wider than a column aligned to its end is cut at its
end, so its first digits still show.

What a cell opens is not cut with it: a menu, a list or a tooltip shows whole over the rows, and so does the focus ring
of a control. The checkboxes of the selection column keep the 48 dp a finger is given, and the heading's 44, where the
table's top edge ends it. A control of your own in a cell is pressed inside its cell.

A name reads better ending in an ellipsis than cut in the middle of a letter. Give the cell a text of one line, which
shortens to its column:

```csharp
new DataRow(id, [Text(customer, TypeRole.BodyM, maxLines: 1), Text(total)])
```

### A table wider than its room scrolls sideways

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="LeastWidth" src="src/eQuantic.UI.Components/DataTable.cs" -->

A table is never narrower than its columns need: the width of each fixed column, the `MinWidth` of each other one (64 dp
unless you say so), the selection column and the border. In a room at least that wide it fills the room. In a narrower
one, a phone's or a side panel's, it scrolls sideways, its headings and its rows together, on the web and on Photon. You
write nothing for it but the least width a column reads well at:

```csharp
new DataTable(
[
    new DataColumn("Customer", GridTrack.Flex(), MinWidth: 200),
    new DataColumn("Date", GridTrack.Fixed(120)),
    new DataColumn("Amount", GridTrack.Fixed(140), TextAlignment.End),
], rows)
```

A finger, a trackpad and the keyboard scroll it, and a control past the edge comes into view when Tab reaches it. What the
table shows when it has no rows (`Empty`) keeps the room's width. A flexible column that may shrink to nothing says
`MinWidth: 0`.

Scope: no column stays in place while the others scroll, the selection column included. A `TableView` pins columns
([TableView](TableView)).
