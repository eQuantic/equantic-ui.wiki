# eQuantic.UI Styling Architecture

> 🌐 This page in: **English** · [Português](Styling-pt-BR) · [Español](Styling-es) · [Français](Styling-fr) · [Deutsch](Styling-de)

## Core Philosophy

**eQuantic.UI** provides a **Flutter-inspired** developer experience (DX) while leveraging the full
power of each rendering target. The styling architecture is built on three pillars:

1.  **Abstraction**: Components author _what_ to style, as typed C# values, never CSS strings.
2.  **One semantics, two targets**: the same style vocabulary drives dp values on native (Photon) and CSS on the web.
3.  **Performance**: build-time class generation and deduplication, with no CSS-in-JS runtime overhead.

---

## 1. Styling Components: Typed C#, No CSS Plane

Component styling is authored entirely in typed C# (`BoxStyle`, `StyleDiff`, design tokens) and
lowered by the **atomic style engine**: every regular declaration becomes ONE deduplicated atomic
class, byte-identical between SSR (C#) and hydration (TS); theme colors reference
`var(--eq-color-*)` custom properties. Hover/focus states, window-size-class adaptivity, sticky
positioning and transforms are all part of the vocabulary, with zero JavaScript involved.

### A class draws one declaration

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="uint HashState(" src="src/eQuantic.UI.Web" -->

An atomic class is named by a hash of its declaration, and a hash is short, so two declarations can be offered
the same name. The page keeps which declaration each name was given to, and a name that is taken is never shared:
the second declaration takes another. What an app draws from its data, an avatar's address or a width it
computed, is therefore never drawn by the rule of another element, and never changes how another one looks. The
id of a gradient in a vector drawing follows the same rule.

The browser reads the names the server gave from the page's own styles before it names anything, so a page
hydrates with the classes it was served with. Nothing changes in what an app writes.

### Hover is derived, and it is pointer-only

*Since **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol="MidpointWith" src="src/eQuantic.UI.Primitives" -->

The variant palette stays five sub-tokens; hover resolves by DERIVATION: `VariantColors.Hover` is
the per-channel midpoint of `Base` → `Pressed` (`ColorToken.MidpointWith`, the same color
`color-mix(in srgb, Base 50%, Pressed)` lands on), and quiet variants hover on `SurfaceSubtle`.
Components author it as an ordinary `BoxStyle.Hover` diff, so both realizers already knew how to
paint it: the web as an atomic `:hover` rule, Photon through the pointer pipeline.

Two rules ride the emission itself. Every atomic `:hover` rule is wrapped in
`@media (hover: hover)`, so a touch browser's sticky emulated hover finds no rule, and the gate wraps
the rule, never the hash, so SSR and hydration still compare identical class strings. And on
Photon, hover is tracked by the node's POSITION as a CHAIN of everything under the pointer, because CSS
`:hover` matches every ancestor: hovering a tooltip's trigger hovers the tooltip too, and a
component rebuild, which replaces every node instance, keeps the hover it repainted.

### A colour a component derives runs in the browser

*Since **0.2.0-preview.60***  <!-- eq:since 0.2.0-preview.60 symbol="TwinIsDataAttribute" src="src/eQuantic.UI.Primitives" -->

The browser holds a `Color` as plain data, `{ r, g, b, a }`, because the runtime's styles, the
generated design system and a hydration payload all make one without a constructor. A component's
browser-side code still writes it as C#: `Brand.WithOpacity(0.8f)`, `a.MidpointWith(b)`,
`new Color(…)`, `default(Color)`, `$"{color}"`, and a method group such as
`Func<float, Color> fade = Brand.WithOpacity`. eqc lowers each one to the runtime's `Color`, and the
text is the record text .NET writes, `Color { R = 248, G = 113, B = 113, A = 204 }`. An aligned hole, a hole with a format and `string.Format` write the same text, padded, and so does a `Curve` (*Since 0.2.0-preview.64*).

An app's own type named `Color` is built as the app's, not as the vocabulary's.

### A curve a component makes runs in the browser

*Since **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="[TwinIsData(" src="src/eQuantic.UI.Primitives/Theme/Tokens.cs" -->

A `Curve` is plain data in the browser too, `{ x1, y1, x2, y2 }`, wherever the browser meets one: a
preset, a motion role's curve, a transition's easing, a curve a component makes, a curve in a page's
state. So a component's browser-side code reads and makes a curve as C# does: `Curve.Standard.X1`,
`Motion.Press.Curve`, `new Curve(0.2f, 0.9f, 0.3f, 1.25f)` as a `TransitionSpec`'s `Easing`, `==`,
`with`, a deconstruction, and `$"{curve}"`, which prints `Curve { X1 = 0.2, Y1 = 0, X2 = 0, Y2 = 1 }`
as .NET does.

```csharp
var easing = new Curve(0.2f, 0.9f, 0.3f, 1.25f);
var style = new BoxStyle
{
    Transition = new TransitionSpec(StyleChannels.Colors, 150) { Easing = easing },
};
```

The evaluator stays on the server and in the native shells. A web transition is a CSS timing
function, so the browser evaluates the curve itself, and a component that calls `curve.Ease(t)` or
`CurveEvaluator.Ease(curve, t)` fails the build with `EQ2010`. Hand the curve to a `TransitionSpec`,
or call the evaluator from server code.

### A state changes any member of the style

*Since **0.2.0-preview.60***  <!-- eq:since 0.2.0-preview.60 symbol="sealed record StyleDiff" src="src/eQuantic.UI.Primitives" -->

A `StyleDiff` is what a box looks like while a state is active: `BoxStyle.Hover` under the pointer,
and `BoxStyle.Focus` and `BoxStyle.Pressed` while its control is focused or pressed (below). Every member it sets applies, on
the web and on Photon, and every member it leaves unset keeps the base's value.

```csharp
Box(new BoxStyle
{
    Background = theme.Surface,
    Elevation = 1,
    Shadows = [new ShadowSpec(0, 12, 30, -12, glow)],
    Transition = new TransitionSpec(StyleChannels.Transform | StyleChannels.Shadow),
    Hover = new StyleDiff
    {
        Transform = Transform2D.Translate(0, -2),
        Elevation = 3,
        Shadows = [new ShadowSpec(0, 16, 36, -12, glow)],
    },
}, content)
```

That card lifts 2dp and deepens its glow under the pointer, and glides both ways. What each member
does while the state is active:

- `Background`, `Border`, `Opacity` and `BackdropBlur` replace the base's.
- `Transform` replaces the base's `Transform`, the way a CSS rule replaces `transform`: a card rotated
  at rest and lifted on hover states both in its hover, `Transform2D.Rotate(2).WithTranslate(0, -2)`,
  and `Transform2D.Scale(1)` undoes the resting one.
- `Elevation` and `Shadows` change their part of ONE shadow list, and the rest of the list stays: the state's
  `Shadows` replace the box's, and the shadows of the elevation stay ([A box's shadows](#a-boxs-shadows)). A state that
  leaves nothing to draw writes a list that draws nothing.
- A `Background` is the box's whole fill: see [A state that sets a fill](#a-state-that-sets-a-fill).

A shadow with no offset, blur or spread draws nothing, so it is left out of the list on both targets.
Under a `Transition`, both targets glide the opacity, the transform, the colours and every shadow,
custom ones included, and a shadow a state adds or takes away fades in or out (Photon since
0.2.0-preview.61). A lifted box also takes its hit area with it, on the web as any CSS transform does
and on Photon alike, so a pointer resting on the edge the box moves away from can lift it off and drop
it back. Keep a lift small, or put the hover on a box that does not move.

`StyleDiff` is a class: a state's member reads as `Hover!.Background`, and a box that declares no
state carries a null in its place.

#### A state changes the corners and the size too

*Since **0.3.0-preview.4***  <!-- eq:since 0.3.0-preview.4 symbol="public CornerRadii? CornerRadius { get; init; }" src="src/eQuantic.UI.Primitives/Nodes/StyleDiff.cs" -->

`CornerRadius`, `Width` and `Height` are members of a `StyleDiff` as well. What each does, and how it glides, is in
[A state changes a box's shape and size](FieldsAndStyles#a-state-changes-a-boxs-shape-and-size).

### A control's press and focus

*Since **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="public StyleDiff? Pressed" src="src/eQuantic.UI.Primitives" -->

A hover, a press and a keyboard focus happen to a CONTROL, the `Pressable`, so `Hover`, `Pressed` and
`Focus` apply to every box inside the control, up to a control nested in it, while it is hovered, pressed
or focused: the surface, and anything in it that says how it looks then, like an arrow that nudges while
the button is hovered with the pointer on its label. A box outside every control hovers itself.

```csharp
Pressable(Box(new BoxStyle
{
    Background = theme.Surface,
    Elevation = 2,
    Transition = new TransitionSpec(StyleChannels.Transform, Motion.BaseMs),
    Pressed = new StyleDiff { Transform = Transform2D.Scale(0.985f) },
    Focus = new StyleDiff { Background = theme.SurfaceSubtle },
}, label), onPressed: save)
```

That control presses in to 98.5% and back, and takes a quieter fill under the keyboard's focus, on both
targets. The rules:

- When states meet, a press beats a focus and a focus beats a hover, member by member, as the
  design system's interaction contract orders them. A pressed fill is the `Pressed` diff's
  `Background` on the box it fills, so it takes the same order as the rest of the diff.
- The focus ring is drawn beside the box's shadows: a raised or glowing control keeps its elevation
  and its glow while it has focus.
- A `Simulated` press or focus draws what a real one does, the ring included.
- A control's press and focus stop at a control nested in it: pressing a row leaves the button in it
  as it is, pressing the button leaves the row as it is, and a `Simulated` picture of the row
  pictures the row alone.
- Inside a control a hover is the control's. A box inside a disabled control still hovers itself.
- A control whose boxes declare no pressed fill keeps its own fill while pressed.
- A transition the surface declares is its own: the pressed fill's fade is a default that a
  `Transition` on the box overrides, so a press that scales glides.
- A disabled control shows no press and no focus, on both targets: not when it was disabled while
  held, not in a `Simulated` picture, and not when an enabled control around it is pressed.

Where the targets differ: Photon has no held key, a key activates its control on the way down, so a
`Pressed` diff shows for a held key on the web only.

`Focus` follows its control's focus, not the box's own `:focus-visible`, which a box never has.

#### A disabled control, and a control of several nodes

*Since **0.3.0-preview.4***  <!-- eq:since 0.3.0-preview.4 symbol="public bool Disabled { get; init; }" src="src/eQuantic.UI.Primitives/Nodes/Control.cs" -->

A box inside a disabled control shows no hover either. A control of several nodes, a field's label and box for one, says
it is one with `Control` ([A control made of several nodes](Interaction#a-control-made-of-several-nodes)).

### A colour the text inside inherits

*Since **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="public ColorToken? Foreground" src="src/eQuantic.UI.Primitives" -->

`BoxStyle.Foreground` is the colour the text, the icons, the vectors and the spinners inside a box take when they name
none of their own, Flutter's `DefaultTextStyle` and `IconTheme`. A state's diff can change it, so a label
and its arrow brighten together:

```csharp
Pressable(Box(new BoxStyle
{
    Background = theme.Surface,
    Foreground = theme.TextSecondary,
    Hover = new StyleDiff { Foreground = theme.TextPrimary },
}, Row(gap: Space.S2, children: [
    Text("Read the docs", TypeRole.Label),
    Icon(Icons.ChevronRight, 16),
])), onPressed: open)
```

The nearest box above that states one decides, and with none the text is the theme's `TextPrimary`.
A `Color` the text or the icon names is its own and stays. On the web a text with no colour writes
none and inherits it, as an icon does.

`Transform2D.FractionalTranslate(x, y)` moves a box by fractions of its own size, Flutter's
`FractionalTranslation`: `-1.3` is 130% of its width to the left, whatever that width is, so a band can
start outside the button it crosses on hover. It adds to the translation in units.

### The look the content inherits

*Since **0.2.0-preview.73***  <!-- eq:since 0.2.0-preview.73 symbol="public ContentStyle? Content" src="src/eQuantic.UI.Primitives" -->

`BoxStyle.Content` is a `ContentStyle` (`Role`, `Type`, `MaxLines`, `Align`, `IconSize`): what a `Text` and an `Icon`
inside a box take when they name none of their own, beside `Foreground`, Flutter's `DefaultTextStyle` and `IconTheme`.
Two `ContentStyle` values merge member by member (`ContentStyle.Merge(under, over)`), so a box that states only
`MaxLines` keeps the `Role` of the box around it.

```csharp
Box(new BoxStyle
{
    Content = new ContentStyle { Role = TypeRole.Label, MaxLines = 1, IconSize = 16 },
}, Row(gap: Space.S2, children: [
    "Read the docs",                       // a string is a node: a Text naming nothing
    Icon(Icons.ChevronRight),
]))
```

The nearest box that states a member decides it, and with none a text is `BodyL`, has no line limit, aligns to the
start, and an icon is 24 dp. A text that names its own `Role` keeps that
role's type whole. `Text.Role`, `Text.MaxLines`, `Text.Align` and `Icon.Size` are optional for this reason.

A `string` converts implicitly to a node, a `Text` naming nothing, so `Column(children: ["Title"])` works and a
component that takes its content as a node still reads `Button("Save")`, taking the look of the box it sits in.

### A header the content scrolls under

*Since **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="ScrolledThreshold" src="src/eQuantic.UI.Primitives" -->

```csharp
new Pinned(header)
{
    Float = true,
    ScrolledStyle = new StyleDiff
    {
        Background = theme.Surface,
        Elevation = 2,                  // Flutter's scrolledUnderElevation
        BackdropBlur = 24,
    },
    Transition = new TransitionSpec(StyleChannels.Colors | StyleChannels.Shadow),
}
```

Every member of `ScrolledStyle` applies, on the web and on Photon, while the surface the header pins
to has scrolled past `Pinned.ScrolledThreshold` (8dp). A header
draws nothing of its own, so the diff states everything it shows. Under the header's `Transition` it glides in and out on both targets.

The surface is the one `position: sticky` pins to: the nearest `ScrollView` around the header, or the
page when it is in none. A header inside a scrolling panel follows the panel, not the window. On
Photon the page itself never scrolls, so a header outside every `ScrollView` is never scrolled there.

#### The hairline under a scrolled header

*Since **0.3.0-preview.4***  <!-- eq:since 0.3.0-preview.4 symbol="public static Border Only(BorderSides sides" src="src/eQuantic.UI.Primitives/Nodes/Border.cs" -->

A header's hairline is a `Border` on its bottom side, the edge the content scrolls under, stated in the
`ScrolledStyle`:

```csharp
ScrolledStyle = new StyleDiff
{
    Background = theme.Surface,
    Border = Border.Only(BorderSides.Bottom, 1, theme.Border),
}
```

### What is inside a header that scrolls

*Since **0.2.0-preview.70***  <!-- eq:since 0.2.0-preview.70 symbol="StyleDiff? Scrolled { get; init; }" src="src/eQuantic.UI.Primitives" -->

`BoxStyle.Scrolled` is what a box inside a `Pinned` header looks like while that header is scrolled,
from the moment its own `ScrolledStyle` would apply. A header swaps what it shows as the page scrolls
that way, gliding, with nothing rebuilt. A site header with a large badge at the top of the page,
which gives way to a small mark with the brand's name once the page has scrolled:

```csharp
var glide = new TransitionSpec(StyleChannels.Opacity | StyleChannels.Transform, Motion.BaseMs);

Pinned(Link("/", Stack(Alignment.CenterStart, children: [
    Box(new BoxStyle
    {
        Transition = glide,
        Scrolled = new StyleDiff { Opacity = 0, Transform = Transform2D.Scale(0.6f) },
    }, badge),
    Box(new BoxStyle
    {
        Opacity = 0,
        Transition = glide,
        Scrolled = new StyleDiff { Opacity = 1 },
    }, markAndName),
]), label: "Home"))
```

Both layers are drawn, one over the other, and each says what it looks like scrolled; the box's own
`Transition` glides the swap both ways, on the web and on Photon. The rules:

- The NEAREST header around the box decides. A list with its own pinned group header, inside a pinned
  rail, follows the list and not the page. On the web that holds for one header nested in another;
  a third level that alternates again is beyond what a CSS rule can say, and Photon follows the
  nearest header at any depth.
- A box in no header never shows its `Scrolled` diff. A header that styles nothing of its own is
  tracked all the same.
- A control's states are laid over it: the box's own style, then `Scrolled`, then `Collapsed` (next
  section), then `Hover`, `Focus` and `Pressed`, member by member. A link in a header that darkens once scrolled still lights under
  the pointer.
- A layer faded to `Opacity = 0` is still there to press, and still read: put both layers inside the
  one link, as above, so either one leads to the same place under one name.

### A box that follows its header's collapse

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="StyleDiff? Collapsed" src="src/eQuantic.UI.Primitives" -->

`BoxStyle.Collapsed` is what a box looks like once the header around it has collapsed, and the box
blends into it in proportion to how far the header has. A header collapses when its
`Pinned.CollapseExtent` is above zero: it scrolls away by that many points and then pins, and its
fraction runs from 0 at rest to 1 once it has pinned. A `SliverPersistentHeader` and a `SliverAppBar`
write that `Pinned` for you ([Lists and Data](ListsAndData#sliverpersistentheader-slivermainaxisgroup-and-sliverappbar-headers-that-pin-and-collapse)),
and one of your own is written like this, a header 200 tall that pins its last 56 points:

```csharp
Pinned(
    Box(new BoxStyle
    {
        Height = SizeValue.Fixed(200),
        Background = theme.Surface,
        Collapsed = new StyleDiff { Elevation = 2 },                    // gains its shadow as it collapses
    }, Box(new BoxStyle
    {
        Collapsed = new StyleDiff { Opacity = 0, Transform = Transform2D.Translate(0, 108) },   // the cover fades and drops
    }, cover)),
    offset: 0,
    collapseExtent: 144)
```

The blend follows the scroll frame by frame on the web and on Photon, with nothing rebuilt. The rules:

- **The order** is the box's own style, then `Scrolled`, then `Collapsed`, then `Hover`, `Focus` and
  `Pressed`, member by member. A bar that gains a shadow as it collapses still lights under the pointer.
- **It blends from the box's own value** of each member it names, not from the scrolled one. A member
  both `Scrolled` and `Collapsed` name takes the collapsed blend.
- **It accepts** the colours (`Background`, `Foreground`, and those of a `Border`), `Opacity`, `Transform`,
  `Elevation`, `Shadows` and `BackdropBlur`.
- **It refuses a `Background` that is not one plain colour, and a border of another shape than the box's**, where
  the `BoxStyle` is written, with an `ArgumentException` naming the member: a gradient, a pattern or layers do not
  blend between two looks, and a border's width moves layout where a collapse moves only paint.
- **The nearest COLLAPSING header decides.** A header that collapses nothing passes the one around it
  through, so the toolbar pinned inside a collapsing bar still follows the bar. (`Scrolled` follows the
  nearest header whatever it collapses.) A box in no collapsing header never shows its `Collapsed` diff.
- **A member `Collapsed` names does not glide.** The box's `Transition` leaves it out, or each frame's
  value would trail behind the scroll; a hover on that same member snaps for the same reason.
- **A layer faded to `Opacity = 0` is still there to press, and still read**, as `Scrolled`'s are.
- A page that renders on the server shows the resting look, and the browser corrects it to the
  restored scroll before the first paint.

Flutter builds a collapsing header again from its `shrinkOffset` on every scroll frame. This declares the
look instead and nothing is rebuilt. A curve other than linear, or a different child at a shrink, is not
offered: two layers with opposite opacities do the second, as the `Scrolled` example above does.

### What is on top

*Since **0.2.0-preview.23***  <!-- eq:since 0.2.0-preview.23 symbol="ChromeLayer" src="src/eQuantic.UI.Web" -->

Photon paints in CHILD ORDER: a later sibling is on top, and nothing has to be said. CSS stops
working that way the moment boxes acquire stacking contexts, so the web realizer spells out what
native gives for free, in the design system's own words, never in CSS's.

**`Elevation` decides what is above, not only how deep the shadow is.** A shadow and nothing else
would be half a sentence: a raised surface that anything painted after it covers is not raised.
Levels 1–5 are the CONTENT plane, and they are the only numbers an author writes.

**Chrome is a plane, not a raised card.** Anything pinned (a `Pinned` header, floating or in flow)
sits above every content elevation, never at a step of its own, which would be a number competing
with other numbers: give elevation the 1–5 range and a merely raised card would out-stack the header
and scroll straight over it.

That is why `Pinned` has no `Layer` and never will. A z-index is CSS vocabulary, and an author who
has to pick one is being asked to know which numbers everything else chose. Elevation says *how
high*, the realizer decides *how that is spelled*, and chrome is not on the same scale as content.

One exception to *one declaration, one class*, and it is not an exception at all once named: a
**vendor prefix is not a declaration of its own**, it is the same one written for another engine.
The pair shares a class whose rule names both, standard property last. Alone in a rule,
`-webkit-backdrop-filter` is dropped whole by an engine that only takes the standard name
(`insertRule` leaves an EMPTY rule in Chromium, measured), so the class would be computed, hashed,
emitted, put on the element, and do nothing. *Since 0.2.0-preview.21.*

**An atomic class is the weakest selector there is.** One class is specificity (0,1,0), so every
rule in the generated stylesheet that names an element (`.eq-spinner rect` is (0,1,1)) outranks
the class a node carries. That makes the constraint one-directional: the generated stylesheet must
never declare a property a node can carry atomically, and a **shorthand counts**, because it writes
every longhand it leaves out.

The spinner is the measured case. Its eight bars each carry their own negative `animation-delay`,
and that phase IS the rotation; a fade beside them written as
`animation: eq-spinner-fade 800ms linear infinite` would quietly write `animation-delay: 0s` over
all eight, and the server-rendered ring would pulse in place instead of turning. So that rule is
written in longhands, and a guard asserts nothing but Reduce Motion declares a bar's delay. The same
shape as the vendor prefix above: the class is computed, hashed, emitted, put on the element, and
something else wins.

#### A pinned header on Photon

*Since **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="ReturnToDocument" src="src/eQuantic.UI.Native.Components" -->

On Photon a pinned header is painted after its parent's other children, and a floating one after
those: it is drawn over the rows that scroll under it and takes the presses on it. Its controls keep
their place for Tab, its shortcuts theirs for a chord, and its live regions theirs for a reader.

### The code face

*Since **0.2.0-preview.7***  <!-- eq:since 0.2.0-preview.7 symbol="eq-font-mono" -->

A monospaced run (`Text` with `Mono`, a rich run, a `CodeBlock`) draws in the `MonoFamily` of the
theme it stands in, and in the platform's monospace stack when that theme names none. Your own code
face is named on the theme, in C#, and you write no CSS for it:

```csharp
public FontFamily? MonoFamily => new("JetBrains Mono");   // on your IAppTheme
```

A section wrapped in a theme of its own, `new Theme(value, child)`, sets its code in that theme's
`MonoFamily`; [Write-Once Components](WriteOnceComponents) shows it. A family that ships files is
declared by the page that uses it.

The **measurer reads the same face**, and that is not an implementation detail you can ignore if you
ship a code editor: `CodeEditor` places its caret from a measured column advance, so measuring in one
face while drawing in another puts the caret beside the character it is on rather than under it. It
measures in the face of the nearest theme above the editor.


The full engine (laws, pseudo-states, size classes, the generated stylesheet) is documented in
[DesignSystem](DesignSystem). The abstract vocabulary itself (`Box`, `Row`/`Column`, `Grid`,
`Stack`, …) is documented in [Write-Once Components](WriteOnceComponents).

### Theming = providing an `IAppTheme`

Themes are typed C# too (colors as light/dark `ColorToken` pairs, type roles, shape scale,
elevation) selected in one line and bridged SSR→client:

```csharp
builder.Services.AddUI(options =>
{
    options.ScanAssembly(typeof(Program).Assembly)
           .UseTheme(PhotonTheme.Instance);          // or MaterialTheme.FromSeed(color)
});
```

Two implementations ship: **PhotonTheme** (the default) and **MaterialTheme** (real Material 3,
including dynamic color from a seed). Swap the theme and every component rebrands, server and
client, web and native. Runtime light/dark switching is a service (`IThemeController`); see
[DesignSystem](DesignSystem).

A theme also answers what a **chart** draws data with: `IAppTheme.Data` is a `DataPalette`: eight
series colours in a fixed order (identity), a one-hue sequential ramp (magnitude), a diverging pair
on a neutral midpoint (polarity), four reserved status steps (state) and one de-emphasis gray. It is
defaulted to a validated reference palette, so a theme that never thought about charts still serves
one correctly; a theme with brand ramps overrides `Data` and holds the result to the same audit,
`PaletteAudit` (OKLab lightness and chroma, colour-vision separation, contrast), which is what makes
a palette safe to change. A ninth series is refused by name, never given a generated hue. The plan
behind it is `docs/CHARTS-PLAN.md` in the repository.

#### And when NOT to reach for a token

A token INVERTS with the mode, and that is the whole point of it, and it is why almost everything
should be one. So the exception is anything whose meaning does not invert.

The case that found this: a specular highlight on a bubble, painted with `TextInverse` because in
light mode that is white and a highlight is white. In dark mode the same token is navy, so the app
drew a dark smudge exactly where a reflection belongs. **Light is explicit white, never a token**:
a reflection is light rather than foreground, and light does not become dark when the interface
does. The same reasoning covers a shadow that must stay dark, and a brand colour a company does not
restyle after sunset.

---

### A border on some edges

*Since **0.2.0-preview.13***  <!-- eq:since 0.2.0-preview.13 symbol="enum BorderSides" -->

A border is inside the box, and so is the child: the box keeps its child inside its padding and its
border on the sides the border is drawn on, and a box that hugs its child counts both in its size,
on both targets.

None of these is a `Divider`. A `Divider` is a sibling **between** two things; these belong to the
box itself, and drawing one as a `Row` wrapping a one-dp `Box` is a layout lie about what the design
meant.

`Start` and `End` rather than `Left` and `Right`, matching `EdgeInsets`: they mirror in a
right-to-left reading, and an accent bar that stays on the left when the text flows the other way is
on the wrong side of it.

#### A border is one value

*Since **0.3.0-preview.4***  <!-- eq:since 0.3.0-preview.4 symbol="public static Border Only(BorderSides sides" src="src/eQuantic.UI.Primitives/Nodes/Border.cs" -->

`BoxStyle.Border` is a `Border`: four sides, start, top, end and bottom, each a `BorderSide(Width, Color, Line)` with
its width in dp. A side of width 0 is no side.

```csharp
new BoxStyle { Border = new Border(1, theme.Border) }                                    // every side, solid
new BoxStyle { Border = new Border(1, theme.BorderStrong, BorderLine.Dashed) }           // a drop zone
new BoxStyle { Border = Border.Only(BorderSides.Top, 1, theme.Border) }                  // a rule above a section
new BoxStyle { Border = Border.Only(BorderSides.Start, 3, theme.Colors(Variant.Primary).Base) }   // an accent bar down a callout

var line = new BorderSide(1, theme.Border);
new BoxStyle { Border = new Border(line, line, line, new BorderSide(2, theme.BorderStrong)) }   // start, top, end, bottom
```

- **Where its sides meet.** Each corner of the inner edge is the box's radius less the widths that meet there, so a side
  that meets none runs out to nothing around the corner, and two colours meet on the line from the box's corner to the
  inner one. The web and Photon draw the same shape.
- **The line** is `BorderLine.Solid`, `Dashed` or `Dotted`. On the web the dashes and dots are the browser's, and Photon
  draws Chrome's: below 3 wide, dashes of three widths and gaps of two; from 3 up, dashes of two widths and gaps of one;
  dots one width across, square up to 3 wide and round above, a width apart. The width that picks the rule is in device
  pixels.
- **`Align`** puts a border `Inside` the box's edge (the default), on it (`Center`) or `Outside` it. **`Overlay = true`**
  draws it over the box and its content. Both ask for four sides alike, and refuse anything else with an
  `ArgumentException` naming the member.
- **Room.** The box keeps its content out of a border inside the edge, half of a centred one, and none of an outside or
  an overlaid one.
- **A negative width** is refused with an `ArgumentOutOfRangeException` naming `Width`.

**A state's `Border` replaces the whole border and never moves the content.** It is drawn from the box's edge in the room
the resting border keeps, and over the padding where it is wider. `WithColor` recolours a border:

```csharp
var rest = new Border(1, theme.Border);

new BoxStyle
{
    Border = rest,
    Hover = new StyleDiff { Border = rest.WithColor(theme.BorderStrong) },
    Focus = new StyleDiff { Border = new Border(2, theme.FocusRing) },
}
```

A collapsed look blends a border's colours alone: its widths, lines, `Align` and `Overlay` are the box's, and another
shape is refused. An email writes each side's width, line and colour, and not `Align` or `Overlay`.

## A box's shadows

*Since **0.3.0-preview.4***  <!-- eq:since 0.3.0-preview.4 symbol="public bool Inner { get; init; }" src="src/eQuantic.UI.Primitives/Theme/ShadowSpec.cs" -->

`BoxStyle.Shadows` is a list of `ShadowSpec`, the first on top, each as its author states it:
`ShadowSpec(OffsetX, OffsetY, Blur, Spread, Color)`, in dp, and `Inner` for one inside the box. It means the same on the
web and on Photon.

```csharp
var ink = new ColorToken(Color.FromRgba(0, 0, 0, 40), Color.FromRgba(0, 0, 0, 120));
var shine = new ColorToken(Color.FromRgb(255, 255, 255), Color.FromRgb(255, 255, 255));

Box(new BoxStyle
{
    Background = theme.Surface,
    Elevation = 2,
    Shadows =
    [
        new ShadowSpec(0, 0, 0, 1, theme.BorderStrong),            // a ring of 1dp, on top
        new ShadowSpec(-6, 0, 16, 0, ink),                         // cast to the left
        new ShadowSpec(0, 1, 0, 0, shine) { Inner = true },        // a highlight inside the top edge
    ],
}, content)
```

- **The offsets** cast to the right of the screen and down. They are physical and do not mirror in a right-to-left
  reading, so a component that stands on the other side picks the other shadow.
- **The blur** is a Gaussian whose standard deviation is half of it, and zero is a sharp edge. A negative blur is
  refused with an `ArgumentOutOfRangeException` naming `Shadows`.
- **The spread** grows an outer shadow's shape and shrinks an inner one's, corners included. A square corner stays
  square, and a corner tighter than the spread grows by less.
- **An outer shadow** is painted outside the box alone, under its fill, so it does not show through a translucent fill.
- **An inner shadow** (`Inner = true`) is painted inside the box's border (the padding box) alone, over the fill and
  under the border.
- A shadow with no offset, blur or spread draws nothing.

**One list.** The box's own `Shadows` are painted over the shadows of its `Elevation`, and a focus ring over both.
`IAppTheme.Elevation(level)` answers a list too, `IReadOnlyList<ShadowSpec>`, empty at level 0: `PhotonTheme` states
one shadow a level and `MaterialTheme` two, Material's own.

**A state** replaces the box's `Shadows` with its own. The shadows of the elevation, the state's or the box's, stay
under them. Under a `Transition`, a change glides layer by layer: the outer shadows among themselves and the inner ones
among themselves, and a shadow with no counterpart fades from or to nothing.

An email draws no shadow.

## A box's fill is a brush

*Since **0.3.0-preview.4***  <!-- eq:since 0.3.0-preview.4 symbol="abstract record Brush" src="src/eQuantic.UI.Primitives" -->

`BoxStyle.Background`, `StyleDiff.Background` and the `Background` of a `Row` or a `Column` take a `Brush`: what
the box is filled with, a colour, a gradient, repeating artwork, or several of these over one another. A
`ColorToken` converts to a brush, so `Background = theme.Surface` is a fill of one colour. The set of kinds is closed:

| Kind | How it is written |
| --- | --- |
| `SolidBrush` | A `ColorToken`, or `Brush.Solid(color)` |
| `LinearGradient` | `Brush.Linear(line, stops…)` |
| `RadialGradient` | `Brush.Radial(stops…)`, or `Brush.Radial(center, extent, stops…)` |
| `GridPattern`, `DrawingPattern`, `ImagePattern` | Their constructors |
| `LayeredBrush` | `Brush.Layered(brushes…)` |

The tiles of [Tile artwork behind a surface](#tile-artwork-behind-a-surface) are brushes: each one is a `Background`, or a layer of
one. The same holds for the tiled field of [Fading a subtree](#fading-a-subtree).

### Gradients

A gradient takes any number of stops. A colour converts to a stop with no offset, and `new GradientStop(color,
0.2f)` places one. Offsets are resolved as CSS resolves them: the first stop without one stands at 0 and the last
at 1, a stop below an earlier one moves up to it, a run of stops without one is spaced evenly, and two stops at one
offset make a hard step. An offset may lie outside 0 to 1. A gradient with no stop, or with an offset that is not a
finite number or is past a million either way, is refused when it is built. Colours mix in sRGB, each weighted by
its alpha, as in CSS, so a fade to transparent keeps its hue.

```csharp
var brand = theme.Colors(Variant.Primary).Base;
var soft = theme.Colors(Variant.Primary).Subtle;

new BoxStyle { Background = Brush.Linear(GradientDirection.ToRight, brand, soft) }
new BoxStyle { Background = Brush.Linear(GradientLine.Angle(30), brand, new GradientStop(soft, 0.2f), theme.Surface) }
new BoxStyle { Background = Brush.Linear(GradientLine.Between(new Point(0, 0), new Point(1, 1)), brand, soft) }
new BoxStyle { Background = Brush.Radial(brand, brand.WithOpacity(0)) }
new BoxStyle
{
    Background = Brush.Radial(new Point(0.5f, 0), RadialExtent.Dp(400, 300), brand, brand.WithOpacity(0)),
}
```

A linear gradient's line is one of three forms: a `GradientDirection` (the four sides and the four corners, where
a corner is CSS's `to bottom right` and its siblings), `GradientLine.Angle(degrees)`, clockwise from toward the
top, or `GradientLine.Between(start, end)`, two points given as fractions of the box. A radial gradient's centre is
a fraction of the box, the middle by default, and its `RadialExtent` is one of the extents listed under
[The extents](#the-extents) or a circle of one of the four named sizes (`ClosestSideCircle`, `FarthestSideCircle`,
`ClosestCornerCircle`, `FarthestCornerCircle`). The default is the ellipse to the farthest corner.

A `Text` takes a linear or a radial gradient for its glyphs, and then ignores its `color`:

```csharp
Text("Aurora", gradient: Brush.Linear(GradientDirection.ToRight, brand, soft))
```

### Several layers in one fill

`Brush.Layered` paints its brushes in the order given, the last on top, as a `Stack` orders its children. A
layered brush given as a layer is taken apart into the list, and no layer or a `null` layer is refused.

```csharp
new BoxStyle
{
    Background = Brush.Layered(
        theme.Surface,                                                        // painted first
        new GridPattern(56, theme.Border),
        Brush.Radial(new Point(0.5f, 0), RadialExtent.Dp(400, 300), brand, brand.WithOpacity(0)),
        Brush.Linear(GradientDirection.ToBottom, soft.WithOpacity(0), soft)),  // on top
}
```

Every brush has an `Area`, where it is laid (a gradient's line and centre, a tile's origin), and a `ClipTo`,
where it stops, each one of `BoxArea.Border`, `Padding` and `Content`. A colour and a gradient are laid on the
border box, a pattern on the padding box, and every brush runs under the border by default. Setting `Area` or
`ClipTo` on a layered brush sets it on every layer. `WithOpacity` scales the alpha of every colour of a brush,
and a drawing tile's own opacity; a raster tile stays as it is.

```csharp
new BoxStyle
{
    Border = new Border(4, theme.Border),
    Background = Brush.Solid(brand) with { ClipTo = BoxArea.Padding },   // stops inside the border
}
```

### A state that sets a fill

A `Background` in `Hover`, `Focus`, `Pressed` or `Scrolled` replaces the box's whole fill while the state is
active, on the web and on Photon: a colour over a gradient shows the colour alone. A layer to keep is written
again in the state's brush.

```csharp
var grid = new GridPattern(56, theme.Border);

new BoxStyle
{
    Background = Brush.Layered(theme.Surface, grid),
    Hover = new StyleDiff
    {
        // The state's fill is the whole fill, so the grid is written again to stay under the sheen.
        Background = Brush.Layered(theme.Surface, grid,
            Brush.Linear(GradientDirection.ToBottom, brand.WithOpacity(0), brand.WithOpacity(0.2f))),
    },
}
```

### How a fill changes

With a `Transition` over `StyleChannels.Colors`, one colour that becomes another glides. Any other change of fill
applies at once, on both targets. On the web, a box that can show a fill other than one colour (a gradient, a
pattern or layers), at rest or in a state, applies every change of its fill at once, a colour to a colour included,
where Photon glides that one. A render that replaces such a fill with one colour still fades the colour on the web.

### A collapsed look and a message

`Collapsed` takes one plain colour as its `Background`, laid and clipped at the border box. A gradient, a
pattern, layers or another area are refused with an `ArgumentException` naming `Background`, where the `BoxStyle`
is written.

An [email](EmailRealizer) draws a colour as the cell's `background-color`. A gradient is written twice: the mean
of its stops as the colour, and over it the gradient as a `background-image`, which a client that cannot read it
drops. A layered fill writes its lowest colour and its topmost gradient, and a pattern writes nothing. Areas are
not applied.

## Tile artwork behind a surface

*Since **0.2.0-preview.74***  <!-- eq:since 0.2.0-preview.74 symbol="record DrawingPattern" src="src/eQuantic.UI.Primitives" -->

A box paints layers of repeating artwork behind its content. Each layer is a `Pattern`, which is a brush
([A box's fill is a brush](#a-boxs-fill-is-a-brush)): it is the box's `Background`, or a layer of it. There are
three kinds, and the set is closed: `GridPattern` (the hairline grid), `DrawingPattern` (a vector tile) and
`ImagePattern` (a raster tile).
Everything is C#: the artwork is a `Vectors.<Name>` the SDK wrote from your
`Assets/*.svg` (see [Icons](Icons)) or an image path you already use with `Image`, and no CSS is involved.

A back office desk wears the brand's pattern, a 675 x 518 vector tile repeated at 330 dp wide, quiet behind the
sheets:

```csharp
// Assets/pattern-tile.svg  ->  Vectors.PatternTile  (675 x 518)
new BoxStyle
{
    Background = Brush.Layered(
        cream,                                            // the colour, painted first
        new DrawingPattern(Vectors.PatternTile, 330) { Opacity = 0.09f }),
}
```

Only the width is given, so the height follows the artwork's shape (about 253 dp here). With no `tint`, the
shapes the artwork leaves as `currentColor` take the theme's `TextPrimary`.

### The members

Every kind has these:

| Member | Type | What it does |
| --- | --- | --- |
| `Area` | `BoxArea` | Where the pattern is placed: where its origin, its fractions and its fit are measured from. `Border` (the whole box), `Padding` (inside the border, the default) or `Content` (inside the padding too). |
| `ClipTo` | `BoxArea` | Where it is clipped, the rounded corners included. `Border` by default, so the pattern runs under the border. |
| `Attachment` | `TileAttachment` | `Box` (the default: it moves with the box) or `Window` (it stays still while the content passes over it). |

`DrawingPattern` and `ImagePattern` also share:

| Member | Type | What it does |
| --- | --- | --- |
| `Width`, `Height` | `TileLength` | The tile's size: a number of dp, `TileLength.Fraction(0.5f)` for a part of the placing area (above 0, at most 1), or left out. The side left out follows the other one and the artwork's aspect. A tile is never sized by its own pixels, so one with neither a length nor a `Fit` is refused. |
| `Fit` | `ImageFit?` | The artwork fitted to the placing area (`Contain`, `Cover`, `Stretch`) instead of a width and a height. Refused beside a width or a height. |
| `HorizontalRepeat`, `VerticalRepeat` | `TileRepeat` | One for each axis. `Repeat` (the default) fills the clip area, `Once` puts one tile at the origin, `Spaced` fits whole tiles with the room left over shared between them, `Fitted` scales the tile so a whole number of them fills the area. |
| `Anchor` | `Point` | Where the first tile stands, as fractions of the placing area from 0 to 1 on each axis, the rule `Image.FocalPoint` follows. The top-left corner by default. |
| `Offset` | `Point` | A shift in dp, added after the anchor placed the tile. |

`DrawingPattern` adds `tint` (a `ColorToken`) and `Opacity` (0 to 1, painted as ONE picture, so shapes that
overlap inside the tile do not blend twice). `ImagePattern` adds `DarkSource`. `GridPattern(cell, color,
lineWidth)` takes the three members of the first table, and its rules start at the placing area's origin and
continue across the clip area. On both targets a grid is placed in the padding area and clipped to the
rounded corners.

### Several layers in one box

A tile is one layer of a fill, and `Brush.Layered` paints its layers in the order given, the last on top
([Several layers in one fill](#several-layers-in-one-fill)).

```csharp
new BoxStyle
{
    Background = Brush.Layered(
        cream,
        new ImagePattern("/textures/linen.png", 128),                       // underneath
        new DrawingPattern(Vectors.PatternTile, 330) { Opacity = 0.09f }),  // on top of the linen
}
```

### An image tile

An `ImagePattern` takes the source an `Image` takes, and the same dark pair (`DarkSource`), so an app names its
artwork once. Its size is in dp like any tile's, which leaves its density to you: supply an image of at least the
tile's dp times the highest scale the app ships to (a 128 dp tile on a 3x screen wants 384 pixels), or it is drawn
soft.

```csharp
new ImagePattern("/textures/linen.png", 128) { DarkSource = "/textures/linen-dark.png" }
```

An `ImagePattern` has no opacity. No target can fade one raster layer, and the image carries its own
transparency: for a quieter tile, export the image with the alpha it should have.

### Attached to the window

```csharp
new DrawingPattern(Vectors.PatternTile, 330) { Attachment = TileAttachment.Window }
```

A `Window` pattern is placed against the window and still clipped to its box, so the tile stays put while the
content scrolls over it. Photon pins it to the window on every shell. On the web, iOS and iPadOS Safari keep
WebKit's own behaviour: measured on iOS 27.0, the tile is anchored to the document, its phase starting at the
document's origin, and it moves with the page. Under a transform, a box that has one or sits under one places the
pattern against its own area, as a `Box` attachment does, on both targets.

> **Fence.** `centerSlice` (nine-slice) is not offered, as it is not on `Image`. Repeating a whole image and
> cutting one into nine regions are two different models, and the second needs its own draw on each target. It
> arrives with `Image`'s nine-slice, in the same shape for both.

## Fading a subtree

*Since **0.2.0-preview.75***  <!-- eq:since 0.2.0-preview.75 symbol="class OpacityMask" src="src/eQuantic.UI.Primitives" -->

`OpacityMask(gradient, child)` fades whatever it wraps along a gradient of opacities. The child can be anything: a
box, a row of text, an image, a scroller's content. It is drawn as ONE group and multiplied, at every point, by the
opacity the gradient keeps there, so children that overlap never blend twice. This is Flutter's `ShaderMask` with
`BlendMode.dstIn`, as a node around any child. A feed fades out toward its bottom edge:

```csharp
OpacityMask(new LinearOpacityGradient(180, [new(0.6f, 1), new(1, 0)]), feed)
```

A radial mask fades a tiled field out from a point. The centre is a fraction of the box on each axis, the rule
`Pattern.Anchor` and `Image.FocalPoint` follow:

```csharp
OpacityMask(
    new RadialOpacityGradient(new(0.7f, 0.35f), RadialExtent.Fraction(0.7f, 0.7f), [new(0.35f, 1), new(0.76f, 0)]),
    Box(new BoxStyle { Background = Brush.Layered(field, azulejo) }))
```

`LinearOpacityGradient(angle, stops)` takes the angle in degrees clockwise from "toward the top": 0 runs bottom to
top, 90 left to right, 180 top to bottom. Its line passes through the box's centre and is as long as its ends
touching the corners makes it, as CSS and every design tool define it. `RadialOpacityGradient(center, extent,
stops)` runs outward along an ellipse, and a stop's offset is the fraction of its radius: 0 is the centre, 1 the edge.

### The stops

`OpacityStop(offset, opacity)` is an opacity from 0 (nothing shows) to 1 (all of it shows) at a fraction of the
gradient's ray. A mask takes one or more, and resolves them as CSS resolves colour stops:

- one stop is a solid opacity;
- a stop whose offset is below an earlier one's moves up to it, so offsets never decrease;
- two stops at one offset make a hard step, and the later one's opacity holds from there on;
- an offset outside 0 to 1 stays where it was written, and before the first stop and after the last the
  neighbouring stop's opacity holds.

A mask with no stop, an opacity outside 0 to 1 or an offset that is not a finite number is refused when it is built.

### The extents

A radial mask's ellipse is sized by a `RadialExtent`:

| Extent | The ellipse's radii |
| --- | --- |
| `RadialExtent.Fraction(x, y)` | Fractions of the box's width and height. Each is above 0. |
| `RadialExtent.Dp(x, y)` | dp on each axis. Each is above 0. |
| `RadialExtent.ClosestSide` | Reaches the side closest to the centre on each axis. |
| `RadialExtent.FarthestSide` | Reaches the side farthest from the centre on each axis. |
| `RadialExtent.ClosestCorner` | Reaches the closest corner, in the proportions of `ClosestSide`. |
| `RadialExtent.FarthestCorner` | Reaches the farthest corner, in the proportions of `FarthestSide`. It is the default, as in CSS. |

When the centre sits on a side that `ClosestSide` reaches, a radius is 0, and CSS's degenerate ellipse applies: off the
centre line, the opacity is the last stop's.

### What does not change

A mask is layout-transparent: its parent sizes, floors and shrinks it as it would its child. It changes no hit test,
so a point the mask hides still takes the press it took before. What the child draws outside the mask's own bounds is
cut.

### How each target draws it

On the web the node is one wrapper element with a `mask-image`, its stops written as CSS writes a gradient, from the
server and from the browser alike. On Photon the child is drawn into a layer that is composited once, and the stops
are read exactly, texel by texel, so a hard step is as hard as the browser draws it.

> **Fence.** The mask fades by opacity, never by colour: Flutter's other blend modes, and a shader that is not a
> gradient, are not offered. The email realizer draws the child unmasked, since a mail client has no mask.

## A box's own blur

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="record BlurredLayer" src="src/eQuantic.UI.Native.Engine" -->

`BoxStyle.Blur` blurs what the box itself draws: its shadow, its background, its border and its children.
`BackdropBlur` is the other one, and blurs what is behind. The web and Photon draw the same pixels, so the glow of a hero,
a disc of the brand's colour melted into the background, looks alike in a browser and in a native window:

```csharp
Stack(children: [
    Positioned(Box(new BoxStyle
    {
        Width = 320, Height = 320, CornerRadius = new(160), Background = brand, Opacity = 0.2f, Blur = 64,
    }), top: -128, end: -128),
    content,
])
```

- **The number is a Gaussian's standard deviation in dp**, as in CSS's `filter: blur()` and the sigma of Flutter's
  `ImageFilter.blur`. What is drawn spreads about three times as far.
- **The glow runs past the box's bounds** and takes no part in the layout. The box's `Opacity` fades it, and a surface
  around it with `Clip = true` cuts it.
- **The box's transform scales it**, with everything else the box draws.
- **It glides** under a `Transition` that names `StyleChannels.Filters`.

> **Fence.** Photon draws a deviation of up to 375 device pixels, and a larger one as that. A `BackdropBlur` on a box
> inside a blurred one draws nothing there, as inside a box with an `Opacity`.

## A decoration past its surface

A `Positioned` at negative offsets, or one placed with fractions that carry it past the stack, takes no part in the
`Stack`'s layout and paints past the stack's edges. Placed as the stack's FIRST child, it paints behind every later
child and above the background of the box the stack sits in, on the web and on Photon. A surface with `Clip = true`
clips it to its rounded rectangle.

This is how a tile field reaches past a card's corner and fades out inside it: the field is the stack's first child,
the text the second, and the card clips what runs over its edge.

```csharp
Box(new BoxStyle { Background = surface, CornerRadius = new(20), Clip = true },
    Stack(children: [
        Positioned(OpacityMask(fade, field), top: -60, end: -60),   // behind the text, past the corner
        text,
    ]))
```

> **Known difference (#1954).** Without a `Clip`, the web paints an overhang over the stack's neighbours and lets it
> take their pointer, where Photon paints in tree order, so the neighbours stay on top. Clip the surface, or give the
> overhang room of its own, until the web follows Photon.

## 2. The HTML Escape Hatch

The low-level web layer (`eQuantic.UI.Web`) mirrors the DOM 1:1. Every `HtmlElement` exposes the
attributes the browser has:

```csharp
public abstract class HtmlElement : IComponent {
    /// <summary>Raw CSS classes (space-separated).</summary>
    public string? ClassName { get; set; }

    /// <summary>Inline styles for dynamic values (e.g., coordinates, colors from DB).</summary>
    public HtmlStyle? Style { get; set; }
}
```

A string in an `HtmlStyle` is written as it came. The one thing the server changes is a `</` inside a
style element, which it writes `\3c /`, so a value can never end the element it is written in. CSS
reads it as the same two characters inside a string or a `url()`.

This contract means the web layer **does not enforce any CSS framework**, it renders HTML
attributes. `DynamicElement` goes further and renders any tag with any attributes. Standard CSS
classes from any stylesheet work natively:

```csharp
new DynamicElement("aside") { ClassName = "my-sidebar" }
```

### What a field shows

An `input` or a `textarea` written through the escape hatch shows its `Value` by one of two rules, and the
handler decides which:

- **With an `input` handler** (`OnInput`, or `"input"` in `CustomEvents`) and a `Value`, the field shows the
  `Value` the page wrote after every render, whether that value changed since the last render or not: what
  was typed and never stored by the page is replaced. A page that clears a field in the same render as the
  typing that filled it sees it empty. A `textarea` reads its `Value` from its text. This is the rule a
  `TextEntry` with an `onChanged` follows.
- **Without an `input` handler**, the field keeps what was typed. A `Value` that changes between renders is
  written into the field, and one that stays the same leaves what was typed where it is, as the DOM's
  attribute is only a default.

A field with a handler and no `Value` keeps what was typed too: there is no value of the page's to show.

---

## 3. Bringing external CSS

The framework ships exactly **one** styling engine, the typed C# pipeline above. There is no
bundled CSS framework and no adapter layer: a page that needs hand-written markup uses the escape
hatch (`HtmlElement`/`DynamicElement` + `ClassName`), and any stylesheet the app brings (its own
CSS file, a utility framework it builds itself) is referenced like on any web project:

```csharp
builder.Services.AddUI(options =>
{
    options.ConfigureHtmlShell(shell => shell.AddStylesheet("/css/app.css"));
});
```

The framework neither generates nor processes that CSS; it is the app's own build concern.

## 4. Package Roles

| Package                  | Purpose                                                                        |
| :----------------------- | :----------------------------------------------------------------------------- |
| **eQuantic.UI.Primitives** | Typed styles, design tokens, the abstract vocabulary: the styling source of truth. |
| **eQuantic.UI.Web**      | The web realizer + atomic style engine (`StyleAtomizer`) + generated stylesheet, and the DOM-mirror escape hatch: `HtmlElement`, `ClassName`, `HtmlStyle`, `DynamicElement`. |
