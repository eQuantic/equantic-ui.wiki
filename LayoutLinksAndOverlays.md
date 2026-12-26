# Layout, Links and Overlays

> 🌐 This page in: **English** · [Português](LayoutLinksAndOverlays-pt-BR) · [Español](LayoutLinksAndOverlays-es) · [Français](LayoutLinksAndOverlays-fr) · [Deutsch](LayoutLinksAndOverlays-de)

Placing a badge over a corner, a grid that repeats a track as often as it fits, knowing when
something is on screen, where a link takes the reader, overlays and states shown without anything
opening them, and a page embedded in a page. The catalog of components is in
[Components](Components).

## A corner badge, and the contract `Positioned` is

`Positioned` is a contract with the PARENT: like a flex weight, it means nothing anywhere else. It
has to be a child of a `Stack`, directly or as what a component's `Build` returns.

Both realizers resolve through the component, so this works:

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

### A flexible column that keeps a least width

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="Flex(float weight = 1, float min = 0)" src="src/eQuantic.UI.Primitives" -->

`GridTrack.Flex(weight, min)` shares what the other columns leave, and is never narrower than `min`. A column whose share
is less takes its minimum, and the other flexible ones share what is then left, on the web and on Photon alike:

```csharp
Grid([GridTrack.Fixed(240), GridTrack.Flex(1, min: 320)], gap: 16, width: SizeValue.Fill, children: [menu, page])
```

Without a minimum a flexible column shrinks to nothing. Where the minimums do not fit, the columns run past the grid's
edge, so put such a grid in a `ScrollView`. A `DataTable` does it for you.

### A grid of many tiles, or of a widest tile

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class SliverGrid" src="src/eQuantic.UI.Components" -->

`AutoFill` stays the minimum a `Grid` takes, and a `Grid` builds every tile it holds. For a grid of many tiles, or one whose tiles must be no wider than a maximum, as Flutter's `SliverGridDelegateWithMaxCrossAxisExtent` has it, take the sliver instead: a `SliverGrid` in a `CustomScrollView` counts its columns from a maximum width and builds only the rows in view ([Lists and Data](ListsAndData#slivergrid-a-grid-that-builds-only-the-rows-in-view)).

## Knowing when something is on screen

*Since **0.2.0-preview.20***  <!-- eq:since 0.2.0-preview.20 symbol="class InView" src="src/eQuantic.UI.Primitives" -->

```csharp
InView(Heading(section.Title), visible => SetState(() => _active = visible ? section.Id : _active))
```

The question a table of contents actually asks is *which heading is the reader looking at*, and
without this the only way to answer it is the page's scroll position, which lives on a `ScrollView`,
so the article would have to be wrapped in one. That changes the scroll model of the whole page:
the sticky header stops sticking to the window, the browser's own scroll restoration stops working,
and the address bar stops hiding on a phone.

A raw offset would not help much either. It is a number in the page's coordinates, and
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

On the web, two things make any of it report at all:

- **The marker goes on the CHILD**, never on the layout-transparent wrapper. `display: contents`
  generates no box, so an observer pointed at the wrapper watches a 0×0 rectangle at the origin. It
  reports faithfully, about a place the heading never is.
- **The observers attach after the pass has been WRITTEN.** A pass produces a tree; the render
  manager writes it once the pass returns. Inside the pass the elements do not exist yet: observers
  attached there would find none, and a freshly hydrated page would carry every marked node with no
  observer until a later re-render, which on a page where nothing else ever changes is never.

## Knowing how big something was laid out

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class Measured" src="src/eQuantic.UI.Primitives" -->

A component builds before anything is laid out, so the height of a wrapped paragraph or of a form is a number it would have to invent. `Measured(child, onChanged)` tells it: the `Size` the child was laid out at, once it is first known and again each time its width or its height changes.

```csharp
Column(gap: Space.S2, children:
[
    Text(_long ? "A long read" : "A short read", TypeRole.Label),
    Measured(Text(article.Body), size => SetState(() => _long = size.Height > 1200)),
])
```

- The size is the one laid out, fractions included, and a transform around the child does not change it.
- Nothing is reported while the child is not laid out: in a page rendered on the server, or in a part of the page that is not displayed.
- Layout-transparent: it takes no space and draws nothing.
- A size arrives after the layout that produced it, so what the callback changes shows in a later frame, and it must not change the size it was told, or every report asks for another. A layout that has to be right in the same frame is a custom layout's.

In a `CustomScrollView`, [`SliverToBoxAdapter`](ListsAndData#slivertoboxadapter-a-box-as-tall-as-its-content) measures a box between the lists for you.

### Holding what is read while something above it grows

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="eQuantic.UI.Primitives.ScrollView.OffsetCorrection.get -> float?" src="src/eQuantic.UI.Primitives" -->

A chat that loads older messages above the ones in view must not push them down. `ScrollView` takes `offsetCorrection`, how much the content above has grown so far, as a running total: the view moves its offset by each change of it, once, in the frame that draws the change. The first value it states moves nothing, so start at 0, and a scroll in flight goes on to the same content.

```csharp
// Older messages arrive above: the offset moves by their height, and what is being read stays where it is.
ScrollView(
    Column(children:
    [
        Measured(Column(children: [.. older.Select(Bubble)]), size => SetState(() => _above = size.Height)),
        Column(children: [.. recent.Select(Bubble)]),
    ]),
    height: SizeValue.Fill,
    offsetCorrection: _above)
```

## Where a link leaves the reader

*Since **0.2.0-preview.23***  <!-- eq:since 0.2.0-preview.23 symbol="bool KeepsPosition" src="src/eQuantic.UI.Primitives" -->

```csharp
Link("/docs/Storage", Text("Storage"), keepsPosition: true)
```

A navigation starts the new page at its top, which is right for a link that takes you somewhere
else and wrong for one that swaps a panel beside a list you were half-way down. A documentation
sidebar is the case that names it: the shell is preserved and only a couple of hundred nodes are
patched, and then everything jumps to the top, which reads, to the person looking at it, exactly
like the page reloaded.

Chrome that keeps its OWN scrolling does not have the problem and does not need this. It is for the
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

## An open panel stands where it has room

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class PanelPlacement" src="src/eQuantic.UI.Primitives" -->

A menu, a select's list, a popover, a picker's panel, a completion list and a hint open beside the control they belong
to, and the SDK puts each one where the window has room for it, in the browser and on Photon. There is nothing to
declare:

- It opens on the side its placement names when it fits there, and on the other side of the control when it fits only
  there. A list under a field near the foot of the window opens over the field.
- One that fits on neither side takes the side with more room and is as tall as that room. It keeps its border and its
  corners and scrolls what it holds, so its last option is always reached and the control stays in sight.
- An open menu or list shows the option the keyboard is on, when it opens and as the arrows move.
- Nothing of the page cuts it or covers it: opened in a row that scrolls, in a cell, in a box with `Clip` or beside a raised
  one, it is drawn whole over the page.
- It follows its control when the page scrolls, leaves with it when the control scrolls out of sight, and stays 8 dp away
  from the window's edges.

`placement` is therefore the side a panel takes when both have room. A list that should be shorter than its room says
so in its own box, with `MaxHeight`.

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
something a tree states. Without this node, a documentation gallery, a design review and a
visual-regression suite could only ever show a control's rest state, and the three states a reader
most wants to compare would be the three no page can draw.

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

*Since **0.2.0-preview.67***  <!-- eq:since 0.2.0-preview.67 symbol="Payment = 16" src="src/eQuantic.UI.Primitives" -->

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
{ "Eq": { "FrameHost": { "AllowedOrigins": [ "https://backoffice.example.com" ] } } }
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
