# Photon Engine Internals

> 🌐 This page in: **English** · [Português](PhotonInternals-pt-BR) · [Español](PhotonInternals-es) · [Français](PhotonInternals-fr) · [Deutsch](PhotonInternals-de)

How Photon draws: why it owns its whole stack, its architecture, the core every rasterizer follows and
the golden images that hold it, how text and layout match the browser, what a frame builds, the
caret, the shaders, the numbers it is held to and how an input method composes. An app needs none of
it, and [Photon](Photon) is where to start. This page is for the contributor, and for an app that
draws something on Photon it does not draw on the web.

## Why proprietary, why no Skia

Owning a native tier means owning the **whole** rendering stack: direct Metal/Vulkan backends
with **precompiled shaders**, not a wrapper over Skia. That buys:

- **Predictable performance**: fixed pipeline-state registry, zero shader compilation at runtime (the jank source Impeller was built to kill). Pipeline caches persist between launches on both backends.
- **A tiny surface**: UI rendering needs a handful of primitives, not a general 2D library.
- **One normative model**: the same math, testable to the pixel, across CPU reference and every GPU backend.

## Architecture at a glance

```
C# components (write-once, eQuantic.UI.Primitives vocabulary)
        │  Build(ComponentContext)          // pure, token-based, mode-free
        ▼
eQuantic.UI.Native.Framework                // C# flex layout engine (spec A2)
        ▼
eQuantic.UI.Native.Components               // PhotonRealizer: abstract tree → display list
        ▼
eQuantic.UI.Native.Engine                   // geometry, color model, Sdf.cs (NORMATIVE), DisplayList
        ▼
IRenderBackend
   ├── eQuantic.UI.Native.Engine.Reference  // scalar CPU rasterizer (golden ground truth, never shipped)
   ├── eQuantic.UI.Native.Engine.Metal      // Apple GPUs (macOS, iOS)
   └── eQuantic.UI.Native.Engine.Vulkan     // Android

eQuantic.UI.Native.Shell.MacOS / .iOS / .Android / .Windows   // the window/host per platform
```

## The normative core

- **`Sdf.cs` is a spec, not a library**: per-corner rounded-rect signed distance, centered stroke (`|d| − w/2`), 1-pixel anti-aliasing coverage ramp. Every rasterizer, the CPU reference and the GPU fragment shaders alike, implements exactly these formulas.
- **Color model**: sRGB authoring → **premultiplied blending of the sRGB-encoded values** → sRGB store, as the browsers, Flutter and Skia blend, so a translucent paint reads on Photon what it reads on the web: white at half alpha over black is 128. An image is still filtered in linear light, and a glyph's edge takes a coverage correction (Skia's mask gamma) so text keeps its weight (*Since 0.2.0-preview.80*).
- **Display lists**: flat, heap-free `DrawCommand` records — nine kinds: Clear, FillRRect, StrokeRRect, ShadowRRect (the analytic elevation shadow), BeginLayer/EndLayer (group opacity), Texture (A8 coverage or RGBA8 images), BackdropBlur (frosted glass) and FillAnnularSector (the ring slice, since 0.2.0-preview.45); solid, two-stop linear and elliptical radial paints; baked 2D transforms and device-space clips.

## Golden-image harness

Every scene renders through a backend into a surface, reads back sRGB pixels, and compares against committed PNG goldens (dependency-free codec, `EQ_UPDATE_GOLDENS=1` regeneration flow, ±2 tolerance, failure artifacts with amplified diffs). The scene catalog is shared: the Reference backend pins the goldens, the GPU backends run the same catalog for parity, and **GPU↔CPU parity holds across the full shared catalog within the golden tolerance**, on Metal and on Vulkan.

The GPU backends are driven through **slim typed `objc_msgSend`/P-Invoke bindings: no binding framework, no C shims, zero third-party packages**.

## Component rendering

The native realizer draws real component chrome (token-resolved fills, inside borders, per-corner radii):

| Subsystem | State |
|---|---|
| Shapes, borders, gradients, transforms, blending, clip | ✅ Full, golden-tested |
| Layout (flex + wrap, grid, stacks, adaptive, truncation) | ✅ C# engine |
| Shadows (elevation) | ✅ Analytic `ShadowCoverage`, both backends |
| **Text** | ✅ REAL. `Texture` primitive (A8 coverage × tint) + platform `ITextRasterizer`; macOS = **CoreText** (system frameworks only, no HarfBuzz/FreeType where the platform has a text engine). One engine measures AND rasters, so line breaks agree by construction. Two faces: the system's proportional one and its **monospaced** one (`TypeStyle.Mono`). **No glyph is ever clipped**: the bitmap is sized from the line's INK box (`CTLineGetImageBounds`, not the font's declared metrics, since a deep `g` tail passes beyond them) and reports how far above the line box it had to reach, so the realizer raises the draw by exactly that and the line box still lands where layout put it |
| **Icons** | ✅ REAL. Pure-C# SVG path parser (full command set, arcs via F.6.5) + CoreGraphics rasterizer, same Texture primitive. The raster is the device pixels the curve covers: whole pixels where only the device's scale is around it, as a fill, and where the transform puts it under a scale, so a texel is always one pixel |
| Group opacity / transforms | ✅ Engine layers |
| Scroll compositor | ✅ Each view's offset kept on its position, real `Pinned` pinning (vertical) |
| Motion | ✅ Loop motion, Presence enter/exit with command-snapshot replay, and **every style channel glides** — see below |
| Custom drawing | ✅ `Canvas`: the app paints the engine's own shapes in its box, and the pointer arrives in its coordinates |
| Gestures | ✅ Hover pipeline, press with slop-cancel, drag-to-dismiss (follow + glide) |
| Anchored overlays | ✅ Synthetic overlay layers positioned from absolute anchor bounds |
| Images | ✅ REAL on Apple and Windows. Decoded by the platform (`CoreGraphicsImageLoader` on the Apple shells, `WicImageLoader` on Windows) into straight-sRGB RGBA8 textures, drawn through the same Texture primitive as text and icons. The Android shell has no decoder yet, so there an `Image` draws its `SurfaceSubtle` placeholder |

### A sentence draws run by run

*Since **0.2.0-preview.28***  <!-- eq:since 0.2.0-preview.28 symbol="TextFragment" src="src/eQuantic.UI.Native.Framework" -->

A rich paragraph (`Text.Spans`) draws run by run, as the web emits a span per run. The unit is a
FRAGMENT, a run on a line, because that is the only piece with a rectangle and both halves need
one: each fragment rasterizes in its own style (weight, mono, italic, its own size), and a linked
fragment's rectangle is a hit region the shell navigates from, so inline links are pressable on
Photon.

#### A paragraph aligns its lines

`Text.Align` aligns a paragraph's lines on Photon as it does on the web: a two-line centred
paragraph centres each line, not only the block, which ONE line gets from its container anyway.

It is not a pass-through, because every text service cuts its raster tight to the longest line and
there is no box to align inside. Offsetting the finished raster by (box − raster) / 2 centres the
BLOCK, and for a paragraph whose longest line already fills its box that is a shift of about zero
while the short lines stay left — exactly the case that hurts. **Alignment is per LINE.** The
rasterizer takes it, the three services place each line by it, and the headless placeholder bars
place their rectangles by the same arithmetic, which is what makes it assertable with no platform
text service in the loop.

Two consequences worth knowing when you use it:

- **A Photon `Text` takes the width its parent decides**, as a block does on the web and as
  Flutter's does under a tight constraint: a `Box` with a width, a `Row` or a `Column` that stretches
  its children, the page itself. Its lines align across that width, the longest one included. Where
  nothing decides one (along a `Row`, inside a button), the text is its content's width, so the block
  a line centres in is the paragraph's longest line, and the paragraph as a whole is placed by its
  container. Centring the block and centring its lines are two different jobs, and a two-line label
  inside a shape (`Mermaid`'s nodes, for one) wants both.
- **A rich paragraph aligns too**, and its pieces move with the line rather than the raster, so a
  linked run stays pressable where it is drawn. Those are two separate calculations in the code and
  they go through one function on purpose: a link that moves on screen and not in the hit test is a
  link that stops working.

Interaction is wired: `PhotonHost` keeps its tree across frames, `SetState` marks its component for the next frame, taps dispatch to hit regions: the box drawn under the point wins, and the target a control keeps beyond its box (≥48dp under a finger, at least 24dp under a pointer, see [Density](DesignSystem)) answers only where no box beside it is drawn, or in front of the box it stands in, so a list of short rows gives each row its own presses; a disabled control swallows. A transformed box takes the pointer where it is drawn, a rotated one in its shape, and a press on a field, a code surface, a sheet or a canvas drawn scaled or turned lands on the caret, the cell or the point under it; a scroll view drawn scaled or turned reveals a focused control and a caret as far as it would untransformed. A text field, a code surface or a sheet takes presses only where it is on screen inside the scroll view showing it. The native Counter runs tap → SetState → rebuild end-to-end in tests. `PhotonHost.FocusedId` reports what holds the keyboard, by the id of its position, **including a field being edited** (the caret is that field's own focus indicator), because a platform accessibility bridge needs one honest answer, not the ring's half of it.

#### Fingers never hover, and hover survives the rebuild

*Since **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol="enum PointerKind" src="src/eQuantic.UI.Native.Components" -->

Pointer events carry a `PointerKind`, per EVENT and not per host, because hover-ability belongs to
the device in the hand (an iPad gains a trackpad, an Android gains a mouse). A `Touch`-labelled
`PointerMove` drives drags, pans and selections exactly like a mouse and skips only the hover
resolution; a touch `PressUp`/`PointerCancel` clears whatever hover a mixed-input session left
behind, while a mouse keeps its hover through a click. The macOS shell installs an
`NSTrackingArea` and routes `MouseExited` to `PointerLeave()`, so crossing the window edge clears
the hover instead of latching it.

Hover identity is the node's POSITION, not the node reference, as a press's is: a
component rebuild replaces every instance, and a hover that knew only the old reference would paint
exactly one frame. It is also a CHAIN of every region under the pointer (CSS `:hover` matches
every ancestor, and the native realizer answers the same question the web twin answers), which is
what lets a hover-opened Anchored stay open while you hover the trigger inside it. Pressed still
wins over hover on the box that consumed the swap.

### The window learns the machine's language

*Since **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol="class PhotonCultureController" src="src/eQuantic.UI.Native.Hosting" -->

A GUI process launched outside a terminal has no `LANG`/`LC_*`, so .NET starts invariant even on
a pt-BR machine. The shells resolve the platform's locale truth and apply it before the first
frame: `AppleLocale` reads `NSLocale`, where `preferredLanguages[0]` is the UI culture (resources) and
`currentLocale` the format culture (dates, separators), natively the same pair .NET models as
`CurrentUICulture`/`CurrentCulture`, and `AndroidLocale` feeds both statics from
`Locale.getDefault()`. `PhotonCultureController` owns the statics write (default-thread AND
current-thread, so every later thread agrees) and repaints on `Apply`, the theme controller's
shape; registered TryAdd, so an app that forces a culture wins. Observing the OS locale *changing*
at runtime is a per-shell fence.

### A box's own blur

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="record struct BlurKernel" src="src/eQuantic.UI.Native.Engine" -->

`BoxStyle.Blur` records a `BeginLayer` that carries the blur, in the transform it is recorded under. A renderer asks the
display list for a `BlurredLayer`: the layer's commands moved into a target of their own, as large as what the layer
paints of the surface and a spread around it: the pyramid repeats what lies on its target's edge, so nothing may lie there.
It draws them, walks the dual-Kawase pyramid `BackdropBlur` uses, and composites the result once, at the layer's alpha and
through its clip.

The walk is a `BlurKernel`: how many times the pyramid halves, and how far each pass reads from its centre along each
axis. A depth alone gives eight blurs, each about twice the last, so the reach gives the deviations between them, computed
from the variance of the taps and of the sampler. The edge it draws is within 2.5 % of the Gaussian's. A backdrop keeps the four depths
it had, at a reach of 1.

## Layout: the CSS rules the engine owes you

The native engine is judged against the browser, because the web twin renders the same tree there:

- **Fill inherits indeterminacy**: on an axis the parent sizes from content, a `Fill` child has nothing to fill and passes the question through; leftover is not distributed on such an axis.
- **Block semantics on width, and a DECIDED height hands itself down**: a box whose width is decided stretches an auto-sized CONTAINER child across it (a div's child div is full-width), while a **button, link or input hugs** there: they are inline-block, and only a FLEX stretch reaches through them (`StretchKind`). The height half is below.
- **flex-shrink with a min-content floor**: a line that does not fit shrinks its items instead of overflowing, and never below each item's min-content (the longest word of a text, the sum of a row's children), except a `Flexible`, whose minimum is zero as the web's `min-width: 0` (`min-height: 0` in a column) makes it: it gives space back past its child's min-content, and a child with a fixed size overflows it. In a single-line column, a box or a flex container that fills the column with no fixed height, and a scroller or a table viewport whose height is not fixed, shrink as far as the minimum the web writes for them, and any other item keeps its min-content height, so text is never cut. The floor matters doubly because the clip guards pixels AND pointer: a clipped press region cannot be pressed.
- **Min/Max reflow**: when a clamp changes a box's extent, its child re-measures against the final size.

### A decided height hands itself down

*Since **0.2.0-preview.28***  <!-- eq:since 0.2.0-preview.28 symbol="hands that height to its child" src="src/eQuantic.UI.Native.Framework" -->

A box whose height is DECIDED (fixed, filled or clamped) hands it to its single child, on both
targets, so a Row inside a 64dp Box reaches the bottom of its own bar with no `Height = Fill` of
its own.

## The caret, and what a selection has to show

A selection has two ends and only one of them moves. Which one is not something a person can deduce
from the band, so the caret is drawn WITH the selection, not instead of it: the band says which
characters are held, the caret says which END you are holding, the one ⇧-arrow will move, the one
the next character replaces from.

Two rules go with it, and both are about being visible when it matters:

- **The blink phase starts at the last caret MOVE**, not at the epoch. Off a free-running phase, a
  caret that just arrived somewhere can be in its OFF half for half a second: you press ⇧→ and look
  at nothing. Every write to the caret restarts the cycle, which is why the host routes them all
  through one property.
- **While a drag is drawing a selection the caret does not blink at all.** The end following your
  pointer is the one thing you are watching.

On the web the field is a real `<input>` and the browser owns its caret; what is described here is
what Photon paints, and what the editor surface (which both targets paint themselves) does.

### The blink is PACED, not pinned

A caret is 2Hz motion, not vsync motion, so an editing caret SCHEDULES its frames instead of
holding the render loop hot:

- `RenderFrame` leaves `NeedsRender` false when the caret is the only reason for a next frame, and
  records when the next blink TRANSITION is due;
- the shells' idle ticks (the macOS 120Hz timer, the phones' vsync callbacks) ask
  `host.IsFrameDue(nowMs)` alongside `NeedsRender`: one present per half-period, landing on the
  transition, ~2 a second instead of the display's refresh rate.

Real motion (a spinner, a glide, a transition) still keeps the loop hot, and the schedule exists
only for the caret. While a drag draws a selection nothing is scheduled at all: the caret is forced
solid and the pointer's own movement drives the frames. Ten simulated seconds of a focused field:
20 presents, every one flipping the blink, asserted in `CaretPacingTests`, count included.

The web needs none of this: the browser owns the `<input>` caret, and the editor surface's caret
div can blink on the compositor.

## What a frame builds

A Photon host keeps one element per node of its tree across frames, the middle tree Flutter calls
the element tree (the plan is `docs/ELEMENT-TREE-PLAN.md`). A frame BUILDS first and then lays out
and paints what was built, so a container that measures a child twice measures one subtree, built
once (*Since 0.2.0-preview.64*):

- a `SetState` builds its own component, and what that builds, in the next frame, and nothing else;
- a frame drawn only to move something (a loop, a glide, a transition, a presence, a frame ticker's
  subscriber) builds nothing;
- a frame after input builds what its handlers marked with `SetState`. A key typed into a field
  builds nothing more: the field keeps what was typed and shows it until the page builds the field
  again, and then shows what the page holds, whether or not that value changed, as a field does on
  the web after a render. A code surface's or a spreadsheet's handler that calls no `SetState` gets a
  frame that rebuilds every component, because the host cannot see which component shows what the
  surface's model holds;
- work posted to the thread that draws builds what it marks;
- `PhotonHost.Invalidate()`, a resize, a density change and a hot reload rebuild every component,
  because each changes what every build reads.

So a component changes what it shows through `SetState`, as it does on the web. A model that lives
outside the tree, a controller an app drives from a timer or the network, is observed by the
component that shows it, which calls `SetState`, or reported to the host with `Invalidate()`.

A stateful instance belongs to its POSITION: the same type and key at the same place keep it, the
members of a list with a key keep it wherever they move, and the others keep it by index. An
overlay's child and an anchored panel build when their layer is shown, and leave the tree when it
closes.

What a node keeps between frames belongs to its position too: a scroll view's offset, a drag, what an
`InView` last reported, a `Presence`'s entrance and a transition's progress. A node drawn at the place
of another, because a page replaced another or a key changed, starts with its own: its list at its own
offset, its box at its own size, its `InView` reporting what it sees, and its `Presence` entering while
the old one fades out, as on the web.

The host finds a control by its position as well. A press, the keyboard focus, the field being
edited and the hover follow the control's element across rebuilds, and none of them passes to a node
drawn at its place: a page that replaces another under the focus does not hand it to the new page's
button, a press whose control is replaced before the finger lifts runs nothing, and a focus whose
control leaves the tree is let go, as a browser's is. Each position carries an integer id from the
moment it mounts for as long as it lives (`Element.Id`), and that id is what `PhotonHost.FocusedId`
and the accessibility bridges name a node by.

## The person's text size is a value

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="record TypeScale" src="src/eQuantic.UI.Primitives" -->

The host lays out and draws at one `TypeScale`, which its `SystemSettings` carry. `LayoutContext`, `ITextMeasurer.Measure`, `ITextRasterizer.Rasterize` and the raster cache's key take it where they took a number, so no call can size a text and forget the platform's function: it is inside the value the call already passes.

- `TypeStyle.ScaledSize`, `ScaledLineHeight` and `ScaledTracking` are the one resolution. A text service calls them and keeps no rule of its own.
- A size that follows the window is resolved first, by `TypeStyle.AtWindow(windowWidth, typeScale)`, which answers a style whose scaling is `Fixed`, so the service does not grow it a second time.
- A run is sized by its paragraph's scaling.
- No size is rounded to a step: there is no glyph atlas of sizes to bound, and a half-dp step would draw Android's 18.8 at 19.
- Two type scales are equal when their factor and their function are, so a shell keeps its function in a field, and a read that changes nothing asks for no frame.

## Shaders: ONE normative Slang source

`Sdf.slang` (transliterating `Sdf.cs`) compiles offline via the pinned slangc toolchain into
committed MSL + SPIR-V: the SDF fragment plus the **textured fragment** (texel `Load`, nearest by
definition, because rasters are device-scale, exact Reference parity). App developers never run the
shader toolchain; they consume the committed artifacts.

## Performance: the promises get numbers

`PerfHarnessTests` measures what the definition of done promises ("120 Hz, zero steady-state
allocations, budgets met") instead of assuming it. On a dashboard-shaped scene (24 cards + a
loop-motion strip), per steady-state frame (M-series baseline): **146 draw commands**, **realize
p50 0.23 ms / p95 0.32 ms** against the 8.33 ms budget, and **steady-state allocation under 39 KB
per frame with frame recycling on**.

What keeps the number down:

- **no identity strings**: the host finds a node by its element, so a frame forms no path to find
  it by and keeps no cache of them;
- a **reused `DisplayListBuilder`**: `Reset()` keeps buffer capacity; the shells run one builder
  per loop;
- **frame recycling** (`PhotonHost.RecycleFrames`, opt-in, default off): `RealizeResult` carries an
  explicit ownership story. With recycling on, the host OWNS every frame it replaces, the replaced
  tree feeds a `LayoutNodePool`, and the next frame is built from it. The production shells
  (macOS/iOS/Android) turn it on because nothing retains their frames; tests and tooling that hold
  `RealizeResult`s leave it off and keep immutable trees.

Ceilings are pinned as regression RATCHETS a margin above the measured numbers (100 KB
default profile / 39 KB pooled, 200 commands, 33 ms alarm, time deliberately loose so shared CI
never flakes). The GPU half of the frame stays covered by parity goldens, not CI timing.

A screen with layers open has a ruler of its own. The dense scene has no overlay, so its pooled
ceiling says nothing about a menu, a sheet and a tooltip open; the ruler is what ONE layer adds, the
difference between a scene with 24 layers and one with 32, over the eight between them. The dense
part is the same bytes in both, and between 24 and 32 the realizer's per-frame lists keep one
capacity, so what remains is a layer's cost and not a list's. The ceiling is 352 bytes a layer, which
leaves less headroom than the smallest object .NET allocates: one more object per layer fails. The
harness runs alone (`PerfHarnessCollection`, parallelization off), because a ruler of bytes per frame
measured beside the rest of the suite measures some of it too.

Each pooled ruler reads a steady frame, the least of several rounds. A scene's first frames allocate more:
a recycled node keeps its list of children as long as it ever grew, and with 24 layers open the last list
grows in frame 332. And what the host says of the person's input for a frame (the press, the focus, the
pointer, the caret, the composition) is held once for all of its layers, so what a layer adds does not
grow with it.

## IME: composition is the platform's text

While a field holds the caret, the macOS shell hands key events to the PLATFORM's input context
(`NSTextInputClient`: the view conforms, registered at runtime like every other override):

- A dead key or a CJK method composes over several keystrokes as **marked text**: held by the host
  (`SetMarkedText`), rendered INLINE at the caret with an underline, while the field's VALUE stays
  untouched. Commit (`CommitText`) enters the field through the same door every keystroke uses;
  cancel leaves the field exactly as it was. Composing over a selection replaces it, the same rule
  typing has. An obscured field composes blind (echoing the composition would echo the secret).
- Editing keys come BACK from the input context as selectors (`doCommandBySelector:`) and re-enter
  through the same `OnKey` door, re-spelled to DOM names: Backspace, arrows (with Shift/Alt
  variants), Home/End, Escape. Command/Control chords never enter the context: ⌘A/⌘C/⌘Z belong to
  the app.
- `firstRectForCharacterRange` anchors the candidate window at the CARET (host `CaretRect()` →
  y-flip → view → window → screen), so the CJK picker appears under the composition.
- Proof: `ImeCompositionTests` at the host (dead-key sequence, cancel, compose-over-selection,
  caret-riding, ranges, focus-loss drops composition), and the window self-test drives the REAL
  registered selectors (`setMarkedText:` → `insertText:`) against a live field. Type `option+e e`
  in any field to see `é` compose.
- Scope: code surfaces compose blind. Commit works, but the editor's face renders no inline
  marked run.

On a phone the composition is not held apart: the keyboard keeps it inside the field's text, and
the host only marks it ([The phone's keyboard](Photon#the-phones-keyboard)).
