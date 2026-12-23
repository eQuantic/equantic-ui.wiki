# Write-Once Components (Shared Architecture)

> 🌐 This page in: **English** · [Português](WriteOnceComponents-pt-BR) · [Español](WriteOnceComponents-es) · [Français](WriteOnceComponents-fr) · [Deutsch](WriteOnceComponents-de)

The core promise of eQuantic.UI's multi-target story: **components are authored once, in C#, against an abstract vocabulary, and realized per target**: DOM + CSS on the web, GPU pixels through [Photon](Photon) on native. Not "two similar APIs", literally the same class.

> This page is the architecture overview; the component catalog lives on the [Components](Components)
> page, and how you WRITE a tree (factories rather than `new`, including for your own
> components) on [Declarative Surface](DeclarativeSurface).

## The layers

| Package | Role | Depends on |
|---|---|---|
| `eQuantic.UI.Primitives` | The shared foundation: colors, design tokens, typed styles, **abstract nodes**, component model | nothing (zero) |
| `eQuantic.UI.Components` | The write-once component library | Primitives, Code (the code editor's engine) |
| `eQuantic.UI.Web` | Web realizer: abstract tree → `HtmlElement`/DOM + CSS (SSR) + generated stylesheet | Primitives only |
| `eQuantic.UI.Native.Components` | Native realizer: abstract tree → Photon display list | Primitives, Engine, Framework |
| TS runtime (`@equantic/runtime`) | Client-side lowering (hydration) + embedded library modules | nothing |

## The abstract vocabulary

Structure: `Box` (+`BoxStyle`: paint, opacity, transform, aspect-ratio, hover/focus diffs), `Row`/`Column` (gap-owned flex + `Wrap`/`RunGap`), `Grid` (+`GridTrack`, the CSS Grid twin), `Stack`/`Positioned` (z-order + `Layer`), `AdaptiveNode` (window size classes, zero listeners), `LayoutBuilder` (a child built against its own box), `CustomMultiChildLayout`/`CustomSingleChildLayout` (your own layout, written in C#), `ScrollView` (+`Pinned`), `Overlay` (viewport layer, `Modal` flag), `Anchored` (floating panels: placements, outside-tap scrim, `MatchAnchorWidth`, `OpenOnHover`).
Content: `Text` (type roles), `TextEntry`, `Icon` (curated + any pack glyph), `Image`, `Spinner`, [`Markdown`](Markdown) (a document rendered as the design system), [`Mermaid`](Mermaid) (diagrams drawn by it).
Interaction & motion: `Pressable` (≥48dp hit contract under a finger, 24dp under a pointer), `Link` (real anchors on web, the host navigation seam on native), `DragDismiss` (the sheet gesture), `LoopMotion`, `Presence` (enter/exit motion), `AnimatedBuilder` (a child built from a value that moves), `Hero` (an element that flies between two screens).
Plus value types (`EdgeInsets`, `SizeValue` Hug/Fill/Fixed/WindowMinus, `CornerRadii`, `ColorToken` light/dark pairs, `StyleDiff`, `Transform2D`) and the component model (`StatelessComponent`, `StatefulComponent` + `SetState`, mode-free `ComponentContext`).

**Styling has no CSS plane.** See the atomic style engine in [DesignSystem](DesignSystem): every style declaration becomes one deduplicated atomic class, byte-identical between SSR (C#) and hydration (TS).

### Layout parity

*Since **0.2.0-preview.6***  <!-- eq:since 0.2.0-preview.6 symbol="?" note="layout parity predates the first tag; no single symbol pins it" -->

Layout parity is a contract: the C# flex engine (native) and CSS flex (web) implement the same spec: leftover-by-weight `Flexible`, the truncation contract (text shrinks to ellipsis before pushing siblings), stretch-fills-auto-only.

### Responsive panes: `Flexible` with a basis

`Flexible(child, flex, basis, shrink)` is the CSS `flex: grow shrink basis` triple. The **basis** is
the size a wrapping parent breaks lines against, and it is what makes a responsive layout
expressible at all:

```csharp
var panes = Row(gap: Space.S4, wrap: true, width: SizeValue.Fill, children: [
    Flexible(EditorPane(), flex: 1, basis: 440),
    Flexible(PreviewPane(), flex: 1, basis: 380),
]);
```

Wide enough for both bases, the panes share a line and split the leftover by weight. Too narrow,
each takes a line of its own **and grows to fill it**, rather than sitting at 440 with the rest of
the line empty. That second part is a real pass, not a side effect of line-breaking: leftover goes
to the growers by weight, and an overflowing line is taken back from the shrinkers weighted by basis
(as CSS scales it). A Flexible's minimum width is zero, as the web's `min-width: 0` makes it, so a
shrinking one goes past what its child needs and the child overflows it, on the web and on Photon.

A basis of `0`, the default, is no basis: a weighted child contributes nothing of its own and is
sized purely from its weight, the historical behaviour. `shrink: 0` refuses to give space back, so
a line that cannot fit wraps instead of squeezing.

#### A weight of zero takes no share

*Since **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="A flex weight is zero or more" src="src/eQuantic.UI.Primitives" -->

`flex: 0` is a weight like any other, and it takes no share of the leftover: the child keeps its
basis, or its own size when it has none. It is Flutter's `flex: 0` and CSS's `flex-grow: 0`, on the
web and on Photon alike. A picture that starts at 540 and never grows sits beside text that takes
the rest:

```csharp
var story = Row(gap: Space.S6, wrap: true, width: SizeValue.Fill, children: [
    Flexible(Picture(), flex: 0, basis: 540),
    Flexible(Story(), flex: 1, basis: 380),
]);
```

A negative weight, basis or shrink is refused where it is written, with an
`ArgumentOutOfRangeException`, instead of being clamped into a number nobody wrote.

A `Spacer` has no child to keep a size for, so its weight is 1 or more, as Flutter's is: `Spacer(0)`
is refused the same way, and a rigid gap is `Gap(dp)`.

### Building a child against its own box: `LayoutBuilder`, `BoxConstraints` and `ConstrainedBox`

*Since **0.2.0-preview.73***  <!-- eq:since 0.2.0-preview.73 symbol="class LayoutBuilder" src="src/eQuantic.UI.Primitives" -->

`AdaptiveNode` answers by the WINDOW's size class. A card three columns wide in a wide window is as narrow as a phone, and the window cannot say so. `LayoutBuilder(builder)` is the node whose child is what `builder` answers for the `BoxConstraints` its own box has:

```csharp
LayoutBuilder(constraints => constraints.MaxWidth >= 480
    ? Row(gap: Space.S4, children: [Flexible(Amount()), Flexible(Category())])
    : Column(gap: Space.S3, children: [Amount(), Category()]))
```

`BoxConstraints` is the room a box may take, Flutter's value by name and shape: `MinWidth`, `MaxWidth`, `MinHeight` and `MaxHeight`, an unbounded maximum being `float.PositiveInfinity`. `new BoxConstraints()` is `BoxConstraints.Unbounded` (it is a class because a struct's default would be tight at 0×0). It offers `Tight(size)`, `Loose(size)`, `IsTight`, `HasBoundedWidth`, `HasBoundedHeight`, `Biggest`, `Smallest`, `Constrain(size)`, `Enforce(parent)`, `Loosen()` and `Deflate(insets)`, and refuses a negative, infinite or NaN minimum, or a minimum above its maximum, with an `ArgumentOutOfRangeException`.

The box fills on both axes, like a `Box` with `Width` and `Height` set to `Fill`. The builder is told the size the parent decides on each axis as the maximum, and an unbounded maximum where the box's size is left to what it holds (a column sizing its height from its children, a scroller's axis). The minimums are zero, so the builder can always be told a narrower room than the child it last built.

On Photon the builder runs in the layout pass, as Flutter's does, and again only when the room or the node changes; it also runs again whenever the component holding it builds again. On the web the server writes the box EMPTY, because it has no box to measure. After hydration the browser measures the room the box is given, as if it held nothing, builds the child, and builds again when the room changes. Components under a builder therefore get no server data, and the server draws nothing under one. A decision that must render on the server belongs to the window size class, which `AdaptiveNode` serves. Email refuses a `LayoutBuilder`.

`ConstrainedBox(constraints, child)` is the other direction: it APPLIES a `BoxConstraints` an author holds. The child gets the parent's room, at most the maximums, and the box is at least the minimums. It builds a `Box` with those bounds, so they follow CSS, where a stated maximum wins over a parent's stretch: in a slot stretching wider than the maximum, the box is the maximum wide (Flutter's `enforce` would keep the slot's width).

```csharp
ConstrainedBox(BoxConstraints.Loose(new Size(320, 480)), child: Preview())
```

Use `LayoutBuilder` when the child must CHANGE with the room it is given. Use `ConstrainedBox` when the room is already known and only has to be bounded. Use `AdaptiveNode` when the choice must be on the page the server sends.

### A value that animates: `AnimatedBuilder`

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class AnimatedBuilder" src="src/eQuantic.UI.Primitives" -->

A progress ring whose sweep follows the progress, a counter that rolls to its total: the drawing itself reads a value that changes over time. `AnimatedBuilder(value, builder)` is the node whose child is what `builder` answers for that value, frame by frame, on its way to `value`:

```csharp
AnimatedBuilder(_progress, shown => Row(gap: Space.S3, cross: CrossAlign.Center, children: [
    Canvas(painter => DrawRing(painter, shown), width: 96, height: 96),
    Text($"{(int)(shown * 100)}%", TypeRole.Title),
]), motion: Motion.Enter, from: 0)
```

The builder is handed the value moving toward `value` on the curve and for the duration of a `MotionSpec` (`motion:`, `Motion.State` by default). `from:` is the value the node arrives at; without it the node arrives at `value` and moves only when a later build hands another one. `repeat:` takes `AnimationRepeat.None`, `Restart` or `Reverse`, for a value that loops from `from` to `value`, as a spinner does. `onEnd:` is told once when a run comes to rest, after the frame that drew it; a repeating run never ends.

A build that hands another `value` starts from where the value is, over the full duration of the motion, so a ring pressed twice never jumps. A build that hands the same `value` changes nothing, so the component around the node can build again freely while the value moves. A frame rebuilds the builder's child alone, never the component that holds the node. The server draws the child for the arrival value, and the browser adopts it and moves on from there. With Reduce Motion on, the value is at `value` at once, `from` is ignored, a repeating run holds there and `onEnd` is told on that frame.

A value is a number. Anything else moves by a progress from 0 to 1 that the builder turns into what it draws: the colour, the angle or the path.

It is Flutter's `TweenAnimationBuilder` under the name a Flutter developer looks for. There is no controller to create, drive or dispose: the node holds the target and the motion, and the host keeps the run, written once for the web and for Photon. There is no `child:` parameter either. Flutter passes one so that the part that does not change is not built again at every frame, but here the builder closes over the nodes the component already built, and a frame never builds the component.

`Simulation` (`X`, `Dx` and `IsDone` at a time in seconds) and `CurveSimulation` (a duration on a `Curve`, with its repeat) are public, written once in C# and the same on both targets, so an app can run one itself.

### Bringing a child to life in a loop: `LoopMotion`

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="float phase = 0" src="src/eQuantic.UI.Primitives" -->

A live dot that pulses, the dots of a typing indicator, a shimmer: the child moves for as long as it is on screen, and nothing has to start or stop it. `LoopMotion(child, effect, from, to, durationMs)` loops its child by one `LoopEffect`: `SlideX` translates it by a fraction of its own width, `Scale` scales it about its centre, and `Fade` sets the opacity of the whole subtree, composited as one group. `from` and `to` are in the effect's unit: `-0.35f` is 35% of the width to the left, `1` is the child at its size, `0` is transparent.

```csharp
// A ring that grows and fades around a live dot: two effects are two loops, one inside the other.
Stack(align: Alignment.Center, children: [
    LoopMotion(LoopMotion(Ring(), LoopEffect.Scale, 1, 2.2f, 1600, Curve.Decelerate, hideAtRest: true),
        LoopEffect.Fade, 0.6f, 0, 1600, Curve.Decelerate, hideAtRest: true),
    Dot(),
])

// Three dots that fade in turn, a third of a period apart.
Row(gap: Space.S1, children: [
    LoopMotion(Dot(), LoopEffect.Fade, 0.3f, 1, 900, repeat: AnimationRepeat.Reverse),
    LoopMotion(Dot(), LoopEffect.Fade, 0.3f, 1, 900, repeat: AnimationRepeat.Reverse, phase: 1f / 3),
    LoopMotion(Dot(), LoopEffect.Fade, 0.3f, 1, 900, repeat: AnimationRepeat.Reverse, phase: 2f / 3),
])
```

`curve:` is the `Curve` each period moves on, linear when none is given. `repeat:` is `AnimationRepeat.Restart`, which starts each period again from `from`, or `Reverse`, which comes back; a loop never stops, so `None` is refused. `phase:` puts siblings in turn: it is how far into its period a loop is ahead, at least 0 and below 1. Two effects at once are two loops, one inside the other.

With Reduce Motion on, a loop draws its child unmoved, unscaled and opaque, or not at all where `hideAtRest: true` is set, so the ring above disappears and the dot stays.

Photon reads the loop's value from the `CurveSimulation` an `AnimatedBuilder` runs, at the frame's time. The web lowers it to CSS keyframes that the browser runs off the main thread, with the curve's own control points as `cubic-bezier()`, the phase as a negative delay and `Reverse` as `alternate`, so both targets draw the same curve. Loops drawn in one pass start together on the web, and one added later starts its own clock there, as any CSS animation does, while Photon runs every loop on one clock.

It is what Flutter builds from `ScaleTransition` and `FadeTransition` on a repeating `AnimationController`, with an `Interval` for a stagger, and there is no controller to create or dispose.

### An element that flies between two screens: `Hero`

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class Hero" src="src/eQuantic.UI.Primitives" -->

A photograph pressed in a list opens a page whose header is the same photograph. Wrap both in a `Hero` with the same tag, and the picture flies from the box it left to the box it arrives at, above everything else on the screen:

```csharp
// the list, at /gallery
Link($"/gallery/{piece.Id}", Hero($"photo-{piece.Id}", Thumbnail(piece)))

// the page it opens, at /gallery/7
Hero($"photo-{piece.Id}", Photograph(piece), path: FlightPath.Arc)
```

The two screens need not know each other. A page navigation in the browser flies it, forward and back, and so does any build that shows another screen in the place of this one, on the web and on Photon. A tag is a text of your own, one Hero to a screen for each tag. A tag on one side only does not fly, and two Heroes of one screen with the same tag do not fly either, with a notice in development that names the tag.

- `motion:` is the duration and the curve of a flight to this Hero. With none it is the theme's: [`IAppTheme.MotionRoles`](DesignSystem#a-themes-motion).
- `path:` is the way the box goes. `FlightPath.Straight` is the default and `FlightPath.Arc` is Material's arc. Write your own with `new FlightPath((begin, end, t) => …)`, which answers a `Rect` and runs in the browser as the C# you wrote.
- `shuttle:` builds what flies, at each frame. It is handed the `Progress`, the `Size` of the box in flight and the two pictures, `From` and `To`. With none, the arriving Hero's picture flies, scaled the same on both axes to cover the box and cut at its edges.
- `placeholder:` builds what stands in the Hero's place until the flight lands. It is handed the `Size` of that place and the picture of the child. With none, the room is empty.

A crossfade, over a quiet ground:

```csharp
Hero(tag, Photograph(piece),
    shuttle: flight => Stack(width: SizeValue.Fill, height: SizeValue.Fill, children: [
        Positioned(flight.From, top: 0, end: 0, bottom: 0, start: 0),
        Positioned(Box(new BoxStyle { Width = SizeValue.Fill, Height = SizeValue.Fill, Opacity = (float)flight.Progress },
            flight.To), top: 0, end: 0, bottom: 0, start: 0),
    ]),
    placeholder: _ => Box(new BoxStyle { Width = SizeValue.Fill, Height = SizeValue.Fill, Background = context.Theme.SurfaceSubtle }))
```

During a flight the arriving child stays where it is, with its state, its size, its place in the reading order and its presses: only its picture is away. A page that scrolls or moves takes the flight with it, since the destination is read at every frame. A new navigation in the middle of a flight turns the picture from where it is, so a back pressed at once brings it home without a jump. A Hero inside another flies in the picture of the outer one, and on its own when the outer one has no match.

A Hero that stays at the same position in the tree is the same Hero, and does not fly wherever its box goes. When one component shows either screen at the same place, give each screen a `key`.

With Reduce Motion on nothing flies: the arriving Hero fades in at its place, and neither builder is called. A builder that throws is reported as any component that fails, and the picture flies without it.

It is Flutter's `Hero`, with `path` for `createRectTween`, `shuttle` for `flightShuttleBuilder` and `placeholder` for `placeholderBuilder`. Flutter flies between two routes of its `Navigator`. Here there is no navigator to ask: any build that swaps two screens flies.

### Laying out children with your own layout: `CustomMultiChildLayout` and `CustomSingleChildLayout`

A layout the other nodes do not have, a masonry grid, a radial menu, a timeline whose cards avoid each other, is a `CustomMultiChildLayout`. Each child is a `LayoutId(id, child)`, and the layout is a `MultiChildLayoutDelegate` you write in C#, with Flutter's steps and names:

```csharp
sealed class Radial(float radius) : MultiChildLayoutDelegate
{
    public override void PerformLayout(Size size)
    {
        var count = 0;
        while (HasChild(count)) count++;
        var centre = new Point(size.Width / 2, size.Height / 2);
        for (var i = 0; i < count; i++)
        {
            var child = LayoutChild(i, BoxConstraints.Loose(size));
            var angle = 2 * MathF.PI * i / count - MathF.PI / 2;
            PositionChild(i, new Point(centre.X + radius * MathF.Cos(angle) - child.Width / 2,
                centre.Y + radius * MathF.Sin(angle) - child.Height / 2));
        }
    }
}

Box(new BoxStyle { Width = 240, Height = 240 }, CustomMultiChildLayout(new Radial(88),
    children: [.. actions.Select((action, i) => LayoutId(i, ActionButton(action)))]))
```

- `GetSize(constraints)` is the node's size before any child is laid out, the room's biggest by default. `PerformLayout(size)` lays the children out in it.
- `LayoutChild(id, constraints)` measures a child as the content of a box with those bounds, and answers its size: a hugging child is its own size inside them, and a tight constraint is its exact size. `PositionChild(id, offset)` places it, from the node's top left corner.
- Each child is laid out exactly once. A child laid out twice, an id no child carries, two children with one id and a child left out are refused, each with a message naming the child's id, the same on the web and on Photon, and a child that is no `LayoutId` is refused when it is added. `HasChild(id)` lets a delegate handle a child that is not always there.
- `Layout(constraints)` runs the two steps and answers the size. Override it instead when the size follows the children, which Flutter's delegate cannot do: a masonry grid lays its tiles out, then answers the height of its tallest column.

```csharp
public override Size Layout(BoxConstraints constraints)
{
    var width = (constraints.MaxWidth - gap * (columns - 1)) / columns;
    var heights = new float[columns];
    for (var i = 0; HasChild(i); i++)
    {
        var into = Shortest(heights);
        var child = LayoutChild(i, new BoxConstraints(width, width, 0, float.PositiveInfinity));
        PositionChild(i, new Point(into * (width + gap), heights[into]));
        heights[into] += child.Height + gap;
    }
    return new Size(constraints.MaxWidth, MathF.Max(0, heights.Max() - gap));
}
```

The node takes its room as a `LayoutBuilder` does. The delegate is told the size the parent decides on each axis it decides, and an unbounded maximum where the size is left to what the node holds. The node is the room's size on an axis the parent decides, and the size your delegate answered on an axis sized by content, which must then be finite. Put a radial menu in a box of its size. A masonry grid in a column takes the column's width and its own height.

`CustomSingleChildLayout(delegate, child)` is the one-child shape, with a `SingleChildLayoutDelegate`: `GetSize`, `GetConstraintsForChild` and `GetPositionForChild(size, childSize)`, with Flutter's defaults (the room's biggest, the room, the origin).

On Photon the delegate runs in the layout pass, as Flutter's does. In the browser your delegate runs as transpiled C#, right after the browser's own layout. The server writes the children, so their content and their server data are in the page, with the box hidden until the browser places them. The browser lays them out again whenever the room or a child's size changes. A screen reader reaches the children in their order in `children`, wherever the delegate places them. Email refuses both nodes.

## How the same class reaches both targets

**Native**: `PhotonHost` expands `Build()` inline during layout and the realizer emits draw commands.

**Web, server (SSR)**: the `WebRealizer` lowers the tree to `HtmlElement`s. Colors become `light-dark(#l, #d)` so the DOM stays mode-free (theme switch = `color-scheme`). A page drawn with the DOM escape hatch (`HtmlElement`, in `eQuantic.UI.Web`) can embed write-once subtrees via the `VisualNodeComponent` bridge, and a Primitives `StatefulComponent` with `[Page]` is a **full page** (the server bridges it automatically).

**Web, client**: eqc (the C#→JS compiler) transpiles the same sources; the runtime's lowering (`lowerVisualNode`) mirrors the WebRealizer **rule-for-rule**, and hydration parity is enforced by cross-pinned byte-exact style strings asserted in both the C# and TS test suites.

## One failure, one subtree

Every target expands a component through the SAME seam, and that seam is a boundary: if `Build`
throws, the failing component's subtree is replaced by a contained surface and everything around it
still renders. A page that has no parent to contain it carries the same boundary at its own render
seam, so a broken page is a panel, never a blank document.

|                 | a throw with no boundary              | with the boundary                          |
| --------------- | ------------------------------------- | ------------------------------------------ |
| Server (SSR)    | 500 for the whole request             | 200, panel in place of the subtree          |
| Browser         | mount throws, root is never written   | panel, siblings interactive                 |
| Window (Photon) | no frame arrives                      | panel, the app keeps presenting             |

The panel is built from the **vocabulary**, so it is the same surface on a page and in a window. In
development it names the component and quotes the throw; in production it says only that a section
could not be displayed, because an exception message is written for whoever wrote the code, and can
name an id, a path or a query. Either way the failure reaches the host's log through the `Report` of
the tree's `ComponentBoundary`, one per tree: the server keeps one for a request, and a Photon host
one for its window (`PhotonHost.Boundary`). A boundary that only swallows trades a loud crash for a
silent one. Since 0.2.0-preview.49 every Photon window reports by default (your logger if you have
one, stderr otherwise), and `PhotonApplication.ContainedReport`, set before `Run`, sends it
somewhere else.

Nothing is remembered. A component that stops throwing (a retry, new props, a hot reload) simply
builds again on the next pass.

A component's own CONTRACT is not a render-time failure and does not belong here: state it where the
mistake is written (`init => field = value.Count > 3 ? throw … : value`), so the author gets an
exception at the line that got it wrong instead of a red panel once per frame.

### A component that builds itself

*Since **0.2.0-preview.55***  <!-- eq:since 0.2.0-preview.55 symbol="ExpandContained" src="src/eQuantic.UI.Primitives/Contracts/ComponentBoundary.cs" -->

A component whose `Build` returns itself, or two that return each other, is contained the same way.
Every realizer expands what `Build` returned, so a cycle would walk back into `Build` until the stack
overflowed, and .NET does not let anyone catch a `StackOverflowException`: the request, the frame or
the window would go with it. So the seam counts how deeply components nest, and past 64 it treats the
walk as one that never ends: the same panel, the same entry in the boundary's `Contained`, the same
report. A finite tree nested deeper than that looks identical from inside, so the panel names what it
observed (a component still building components after 64 expansions) rather than calling it a cycle.

It holds where a host builds the tree before it draws it, as the server does for every page and the
browser for every render: a component that builds itself, or a box around itself, costs its own
subtree there too and is reported once: the drawing follows the positions the tree built, on the
server and in the browser as in a window, so such a page takes down neither the server's process nor
the browser's tab.

## The library is runtime-provided

The transpiled `eQuantic.UI.Components` modules ship **with the runtime, as modules of its set**, byte-pinned in CI against the live eqc output. `runtime.js` is only the core: a page imports a component from the entry of the set the runtime's manifest names (`@equantic/runtime/<Entry>.js`), so it downloads a component's module when its module graph reaches the component, and never otherwise. User-authored write-once components need no wiring: they live in the app and flow through the normal page scan (eqc detects the Primitives component shapes, including direct-`SetState` stateful).

## Generated, never hand-written

Every design-system value on the client is **generated from the C# single source** and byte-pinned:

- `PhotonCssGenerator` → the normative stylesheet (custom properties, type-role classes, elevation, motion).
- `DesignSystemTsGenerator` → `design-system.generated.ts` (tokens, theme, Button size table).
- `IconTsGenerator` → `icons.generated.ts` (glyph path data from the C# `IconRegistry`).

See [DesignSystem](DesignSystem).

## The library: one library, written once

There is exactly ONE component library. Buttons, cards, inputs, navigation, overlays, lists, the
recycling `ListView`, the `Spreadsheet` grid, the code editor. The full catalog, grouped and
described, is on the [Components](Components) page.

Each component ships with web realizer pins, native goldens (light+dark), pinned transpiled fixtures executed in vitest, and the live showroom (`/` and `/shared` in DefaultUIDashboard: SSR + hydration identity + interaction verified end-to-end by the Playwright suite). Systems shipping alongside the library: the state-transition motion system (Presence enter/exit), the pointer pipeline (hover, drag-to-dismiss with slop/cancel/glide), the scroll compositor (real pinning, through `Pinned`) and anchored overlays.

## A link inside a sentence

*Since **0.2.0-preview.13***  <!-- eq:since 0.2.0-preview.13 symbol="string? Destination { get; init; }" src="src/eQuantic.UI.Primitives" -->

`TextRun.Destination`, because a link in the middle of a paragraph has nowhere else to live:

```csharp
new Text("", TypeRole.BodyM)
{
    Spans =
    [
        new TextRun("Read the "),
        new TextRun("getting started") { Destination = "/docs/start", Weight = FontWeight.SemiBold },
        new TextRun(" guide."),
    ],
}
```

A `Link` around the whole `Text` makes the entire paragraph one link. A `Row` of `Text`s breaks
between **runs** rather than between words, so a sentence with three code spans wraps at the spans,
which is why mixed emphasis has to be one `Text` with `Spans` to begin with. Between those two, a
mid-sentence link would be inexpressible, and for prose that is most paragraphs.

A run can also be a different SIZE from the prose around it: `StyleOverride` on the run, the same
escape hatch `Text.StyleOverride` is. Inline code at 13.5 inside a 16 paragraph is the case, and the
run keeps the paragraph's line box: setting its own line-height would open a gap above and below,
which is a line, not a run. *Since 0.2.0-preview.15.*

A `Text` itself is never inline: on the web it is a block wherever it sits, with its own line box at
the line height its type style says (*since 0.2.0-preview.61*). As an inline span inside a padded
`Box` it sat on the box's line, whose strut is the page's body font, and a 10/15 label in a pill came
out 26.5px tall where its parts add up to 21. As a block it takes the width its parent gives, as
Flutter's `Text` does under a tight width, so its alignment reads across that width. A sentence is
one `Text` with `Spans`: several `Text`s inside an `HtmlElement` take a line each.

The SHAPE is universal: an Apple `NSAttributedString` carries a `.link` attribute on a range, an
Android `Spannable` carries a `URLSpan`. An inline link is a run with an attribute everywhere, and
cannot be a separate node, because a separate node is what breaks the line.

The NAME follows from the same rule. Apple says `link`, Android says `URLSpan`, HTML says `href`,
so `href` is one target's word, and the abstract layer does not speak any target's language
(`Pressable`, not "Button"). It is `Destination` on both `Link` and `TextRun`: what the value IS,
which is a route or a URL, in a word none of the three targets owns.

> **`Spans` is web-realized today.** Photon realizes `Link` (it collects link regions and hit-tests
> them, handing the destination to the shell's navigation seam) but not the per-RUN destination, so
> a paragraph with inline links draws there as its text, unlinked. What is missing is per-run hit
> testing, not meaning.

## The route a page is on

*Since **0.2.0-preview.13***  <!-- eq:since 0.2.0-preview.13 symbol="class RouteValues" -->

A page on `/docs/{slug}` reads the slug from its own context:

```csharp
[Page("/docs/{slug}")]
public sealed class DocPage : StatelessComponent, IServerPrefetch
{
    private Doc? _doc;

    [ServerOnly]
    public async Task PrefetchAsync(IServiceProvider services, CancellationToken cancellationToken)
        => _doc = await services.GetRequiredService<IDocs>()
            .FindAsync(services.GetRequiredService<RouteValues>().Param("slug"), cancellationToken);

    public override VisualNode Build(ComponentContext context) =>
        Text(_doc?.Title ?? "Not found", TypeRole.Heading);
}
```

- `context.Route.Param("slug")` in `Build`, `services.GetRequiredService<RouteValues>().Param("slug")`
  in a prefetch (which runs before there is a context, and is handed the request's services).
- A navigation that keeps the page type rebuilds the components that read the route, and no other.
- `context.Route.Query("page")` for the query string.
- Never null; an unmatched name answers `null`.

`IHttpContextAccessor` works too, and it costs the page the thing that makes it write-once: a
component that knows about ASP.NET is a component that cannot run on Photon. Reading a route parameter
is the most ordinary thing a page does, and if the way to do it is web-specific then "write-once"
holds for the visuals and not for the page.

The route is armed **before** the prefetch, which is the part that matters: a page on `/docs/{slug}`
loads *by* the slug, so a route arriving after the prefetch arrives after the only question it was
there to answer.

Per request, on an `AsyncLocal` like every other per-request value, because SSR renders concurrent
requests on shared instances, and a slug held in a field would hand one visitor's document to
another.

## Entering the tree, and leaving it

*Since **0.2.0-preview.13***  <!-- eq:since 0.2.0-preview.13 symbol="protected virtual void OnMount()" src="src/eQuantic.UI.Primitives" -->

```csharp
public sealed class LiveRates : StatefulComponent
{
    private IDisposable? _subscription;
    private NetworkState _network;

    protected override void OnMount() =>
        _subscription = _status.Subscribe(state => SetState(() => _network = state));

    protected override void OnUnmount() => _subscription?.Dispose();

    public override VisualNode Build(ComponentContext context) => …;
}
```

A constructor cannot be the place to load stored state, subscribe to a device, or start a request:
a parent's build makes **fresh** instances every time and the component's position keeps the retained one, so anything a
constructor starts is started again for an instance that is then thrown away. `OnMount` runs once,
on the instance that stays.

`OnUnmount` ships with it rather than after it, because without the second every mount is a leak.

Four things worth knowing:

- **Delivered when the frame ends**, not mid-build. A hook running inside the build runs while
  its own parent is still building, so a `SetState` from there would mutate a tree half-way through
  being produced.
- **Outgoing unmounts before incoming mounts**: the order that lets two components share one
  exclusive resource across a swap.
- **It does not mean "the pixels exist."** Photon has no DOM to read geometry from, so a hook
  promising it could not be write-once. It means: this component is in the tree, its build is about
  to be shown, and a `SetState` from here schedules the next frame instead of fighting the current
  one.
- **A frame shows what a `SetState` said.** A frame builds the components a `SetState` marked, so a
  field changed without one shows only when something else rebuilds its component, on either target
  (*Since 0.2.0-preview.64* on Photon).

A page ROOT has no parent to mount it: on Photon it is a position like the others and mounts when
the first frame ends, and on the web the base mounts it on mount/hydrate.

## Adaptive shells

The templates' shells ([Getting Started](GettingStarted#starting-from-a-shape-instead-of-a-blank-page)) change their layout with the window, and that is the write-once thesis applied to the first file an app has.

A template per form factor would deny the write-once thesis on the first file a developer opens, so
this is a `dotnet new` CHOICE on the two templates instead. The shape lives in ONE file, `AppShell`,
and nothing else names it: on native, `Program.cs` says `UseRoot<AppShell>()` whichever you
picked; on the web a shell is an ordinary component every page composes, so it has a generated
factory like any other and a page writes `AppShell("/", …)`. Swapping the shape later is one file,
never the entry point.

The adaptive halves carry no listener: `AdaptiveNode` holds both trees, the server writes both behind
media queries (the right one is on screen at first paint, before any JavaScript runs), and once the
page has hydrated the browser keeps the one that fits the window, as Photon lays out only that one: a
control is in the document once, and the half the window hides does not run (*Since
0.2.0-preview.71*). A window crossing the threshold draws the other half. Because a served page still
MOUNTS both halves while it hydrates, anything placed in both runs twice, one component instance at
two places, so each half builds its own nodes, and a shell keeps the page and the header out of the
halves and adapts only the navigation around them. The page is then in the tree once, at the same
place at every width. A screen that has to sit inside both halves keeps its state across them with a
`GlobalKey`, as the native `tabs` and `drawer` shells do (see
[Write-once components](WriteOnceComponents#a-position-that-moves-globalkey)).

## A position that moves: `GlobalKey`

*Since **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="class GlobalKey" src="src/eQuantic.UI.Primitives" -->

```csharp
public sealed class AppShell : StatefulComponent
{
    private readonly GlobalKey _screen = new("screen");

    public override VisualNode Build(ComponentContext context)
    {
        var phone = Column(children: [new ActivityScreen { GlobalKey = _screen }]);
        var wide = Row(children: [NavigationRail(Destinations, 0), new ActivityScreen { GlobalKey = _screen }]);
        return AdaptiveNode(phone, expanded: wide);
    }
}
```

A component keeps its state while the same type stands at the same position. A screen built in both
halves of an `AdaptiveNode` stands at two positions, so a window crossing the threshold (a phone turning
to landscape) starts it again. A `GlobalKey` makes it one position: placed under another parent
in the same frame, the position goes along, with every stateful component below it, and nothing
unmounts or mounts for the move. It is Flutter's `GlobalKey`, and works the same way on Photon and in
the browser.

- **The identity is the instance.** Make the key once, in a field of the component that builds the
  tree, and hand the same instance to the node on every build. A key made inside `Build` is a new key
  every frame.
- **One position at a time.** A key placed at two positions in one frame fills both, starts one of them
  again, and says so in development. A served page that holds every half of an adaptive node while it
  hydrates is the exception: each half's position is its own until the browser keeps one.
- **What moves reads where it lands.** A component below the key reads the value of the
  `InheritedComponent` above its new place, and hears `OnDependenciesChanged`.
- **No key is needed between two halves of one type.** When both halves are the same component, the one
  on screen keeps its position across the threshold by itself.

## A value for a subtree

*Since **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="abstract class InheritedComponent" src="src/eQuantic.UI.Primitives" -->

```csharp
public sealed class Basket(int count, VisualNode child) : InheritedComponent(child)
{
    public int Count { get; } = count;

    protected override bool UpdateShouldNotify(InheritedComponent old) => ((Basket)old).Count != Count;
}

public sealed class BasketBadge : StatelessComponent
{
    public override VisualNode Build(ComponentContext context) =>
        Text($"{context.DependOn<Basket>()?.Count ?? 0}", TypeRole.BodyM);
}
```

A page that holds a value its whole subtree reads does not hand it down through every constructor
between them: it places an `InheritedComponent` over the subtree, and a component anywhere below reads
the nearest one with `context.DependOn<T>()`. When the page builds again and places a value whose
`UpdateShouldNotify` answers true, the components that read it build again in the same frame, and the
subtree between them does not. `context.Find<T>()` reads a value once, and does not build again when
it changes. A `StatefulComponent` hears the change in `OnDependenciesChanged()`, before it builds.

- Keep the value's child built once (a field of the page's state): a child built again in every build
  is a new subtree, and builds everything it holds.
- On Photon a component reads the theme, the density and the type scale the same way, so a density
  switch builds what reads the density, and nothing else.
- On the web and the server a component reads them the same way, the browser included, and a
  navigation that keeps the page type builds what read the route (`context.Route`) and nothing else.
  An email builds with no tree, and its lookups answer null.
- `new Theme(value, child)` hands its subtree another theme: a component below it reads that one from
  `context.Theme`, a component beside it reads the app's, and a new theme builds what read it. The
  faces of the text below it follow the subtree's theme on every target, as the section below says. A
  role's size, a text's default colour, and a colour a target picks for a node by itself (a field's
  text, a caret, an elevation's shadow) still follow the app's theme.

### A section with its own faces

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="EffectiveTypeStyle.Resolve(this eQuantic.UI.Primitives.TextEntry! entry, eQuantic.UI.Primitives.IAppTheme! theme, eQuantic.UI.Primitives.IAppTheme! faces)" src="src/eQuantic.UI.Primitives" -->

A part of a screen that reads in other type wraps itself in a theme that names its faces,
`TextFamily` for text and `MonoFamily` for code. Every text under it, its code and the components
built inside it (a `CodeBlock`, a `Spreadsheet`, a list's rows) read in those faces on the web, on
Photon and in an email, and no component is handed a face as an argument. A component that measures
text, a code editor placing its caret, measures in the face it draws in.

```csharp
public sealed class PricingTheme(IAppTheme inner) : IAppTheme
{
    public FontFamily? TextFamily => new("Fraunces");
    public FontFamily? MonoFamily => new("Victor Mono");
    // …the rest delegates to inner
}

// in a component's Build
new Theme(new PricingTheme(context.Theme),
    Column(gap: Space.S3, children: [
        Text("Pricing", TypeRole.Heading),
        Text("dotnet add package eQuantic.UI", TypeRole.Caption, mono: true)]))
```

- A text or a role that names a family of its own keeps it.
- A family that ships files is declared by the page that uses it: naming it in the section's theme is
  enough, and a page that does not reach the section declares nothing.
- The nearest theme wins, so a section inside a section reads in the inner one. A theme that names no
  `TextFamily` sets the platform's face.
- Nothing changes where a section names the app's own faces: its output is the output it had without
  the `Theme`.
- A bridge drawn in a theme of its own (`new VisualNodeComponent(node, brand)`) is such a section on the web, as on
  Photon: where its theme's faces differ from the page's, its root carries them and its text is set and measured in
  them. A bridge with no theme of its own is drawn in the page's theme.

## Testing a tree without a server

A component is a value, so asserting on what it renders costs an assert, not a process. The web
realizer is public and the framework's own tests use exactly this:

```csharp
using eQuantic.UI.Primitives;
using eQuantic.UI.Web;

var html = HtmlRenderer.RenderNode(
    WebRealizer.Lower(new PriceTag(1999), PhotonTheme.Instance).Render());

html.Should().Contain("R$ 19,99");
```

Three steps, because each does one thing: `Lower(node, theme)` realizes the tree, `.Render()` turns
the realized element into an `HtmlNode`, and `HtmlRenderer.RenderNode(...)` writes that node as
markup. Stopping at `.Render()` gives you the node, which is useful when the assertion is about
structure (`.Tag`, `.Attributes`) rather than text, which is what most of the framework's own tests
want. Without a style sink the styles stay inline, which is what you want in a test: the
atomic-class form is for the page, and asserting on a content hash is asserting on a build artefact.

Two things this buys beyond speed. A test can render the SAME node for both realizers and compare
what each did with it, which is how the layout parity contract is held. And a component that throws
is caught by the boundary, so a broken subtree fails its own assert instead of taking the suite with
it.
