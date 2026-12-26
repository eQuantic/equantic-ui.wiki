# Icons Ecosystem

> 🌐 This page in: **English** · [Português](Icons-pt-BR) · [Español](Icons-es) · [Français](Icons-fr) · [Deutsch](Icons-de)

eQuantic.UI provides a comprehensive and extensible icon ecosystem. It supports multiple popular icon sets out of the box, all integrated through a unified component model.

## 🚀 Quick Start

To use icons in your project, install the desired icon set package and the core components package.

```bash
dotnet add package eQuantic.UI.Components
dotnet add package eQuantic.UI.Lucide
```

### Usage

Nothing to register. A pack is a **catalog of `IconGlyph`**: you name the glyph you want and the
compiler inlines that one:

```csharp
using eQuantic.UI.Lucide;

Icon(LucideIcons.Search)
Icon(LucideIcons.Check, size: 20)
```

Sizes are the icon size scale (16 / 20 / 24 / 32). For a size off that list, `Vector(glyph, size)`
draws the same paths without the icon contract, and `Vector(glyph, size, height: h)` gives a
non-square figure its own aspect (since 0.2.0-preview.28; a diagram's connector was the case). The same `Icon(...)` takes the framework's own
curated `Icons` enum: a curated member converts to an `IconGlyph`, so `Icon(Icons.Check)` and
`Icon(LucideIcons.Check)` reach one factory.

Because you name the glyph, nothing resolves at run time and two packs can never disagree about a
name: there is no lookup to lose.

| Package                            | Description                                                     |
| ---------------------------------- | --------------------------------------------------------------- |
| `eQuantic.UI.Lucide`               | Beautiful & consistent icons (default set).                     |
| `eQuantic.UI.Heroicons`            | Beautiful hand-crafted SVG icons by the makers of Tailwind CSS. |
| `eQuantic.UI.RadixIcons`           | A crisp set of 15×15 icons designed by the Radix UI team.       |
| `eQuantic.UI.TablerIcons`          | Over 4200 pixel-perfect icons for web design.                   |
| `eQuantic.UI.FontAwesome6.Solid`   | The world's most popular icon set (Solid variant).              |
| `eQuantic.UI.FontAwesome6.Regular` | Font Awesome 6 Regular icons.                                   |
| `eQuantic.UI.FontAwesome6.Brands`  | Font Awesome 6 Brand icons.                                     |
| `eQuantic.UI.Phosphor`             | A flexible icon family for interfaces, diagrams, and more.      |
| `eQuantic.UI.SimpleIcons`          | Over 3000 SVG icons for popular brands.                         |
| `eQuantic.UI.BootstrapIcons`       | Free, high quality, open source icon library with 2,000+ icons. |
| `eQuantic.UI.Iconoir`              | A high-quality set of 1500+ open-source icons.                  |
| `eQuantic.UI.MaterialSymbols`      | Google's Material Symbols: 16,284 glyphs, the largest pack here. |

## Pack glyphs, write-once

*Since **0.2.0-preview.7***  <!-- eq:since 0.2.0-preview.7 symbol="MaterialSymbols" -->

An icon package is a **catalog of `IconGlyph`**: target-neutral path data, so the same entry serves
the web realizer as inline SVG and the native atlas as glyph geometry. Draw one with `Icon`:

```csharp
using eQuantic.UI.MaterialSymbols;

Icon(MaterialSymbolsIcons.PlayArrowRounded)
Icon(MaterialSymbolsIcons.ExpandMore, size: 20)
```

One factory for every glyph: `Icon` takes an `IconGlyph`, and a curated `Icons` member converts to
one, so the declarative surface keeps its no-overloads rule with a single name. Sizes are the
icon size scale (16 / 20 / 24 / 32); for anything off it, `Vector(glyph, size)` draws the same paths
without the icon contract, and a `height:` argument frees the box from the square.

**You pay for what you name.** eqc inlines only the glyphs a page actually references: a page using
two Material Symbols glyphs emits a 627-byte module, out of a catalog whose source is ~8 MB. Pack
size is a build-time cost, not a download.

### A note on Material Symbols

Google ships Material Symbols as a variable **font** with `FILL`, `wght`, `GRAD` and `opsz` axes,
and the three cuts (outlined, rounded, sharp) are what those axes resolve to. A GPU display list
cannot draw a font, so this package carries the resolved paths instead: the cut lives in the icon's
**name** (`Home`, `HomeRounded`, `HomeSharp`) and there is no `FILL` axis, so `X` and `XOutline`
are two entries. Names are the Iconify ones in PascalCase, so `material-symbols:play-arrow-rounded`
is `PlayArrowRounded`.

It is also the heaviest pack the framework publishes (~13 MB of assembly against Phosphor's 8), and
a trimmed app does not carry that weight. See below.

## A pack ships the glyphs your app names

*Since **0.2.0-preview.47***  <!-- eq:since 0.2.0-preview.47 symbol="public static IconGlyph AArrowDown => new(" src="src/eQuantic.UI.Lucide" -->

A published app carries the icons it USES, not the pack it referenced. Measured on the biggest one:
the pack assembly goes from **14,558,720 bytes to 7,680**, and a publish that carried it from
35,256 KB to 20,952 KB — 41% smaller, for an app drawing a handful of glyphs out of 16,284.

Nothing to configure and nothing to name. It comes from the SHAPE the packs are generated in: a
field initializer compiles into one static constructor for the whole class, and a static
constructor is unremovable — so a pack of fields ships whole, all of it, to draw five glyphs. An
expression-bodied property is a separate method body, and the IL trimmer drops the ones nothing
calls:

```csharp
// a field: one static constructor, 16,284 glyphs, unremovable
public static readonly IconGlyph Camera = new("camera", "M14.5 4h-5L7 7", …);

// a property: a method body per glyph, and the trimmer keeps the ones you name
public static IconGlyph Camera => new("camera", "M14.5 4h-5L7 7", …);
```

**It needs `PublishTrimmed`,** which is what makes the trimmer run at all. Without it the pack
ships whole, so "choose a smaller pack" is the advice for an untrimmed publish. With it, pack size
stops being a reason to choose one set over another — pick the icons that look right.

## Artwork from a `.svg` file

*Since **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="class Drawing" src="src/eQuantic.UI.Primitives" -->

An icon is one path in one tint. A LOGO is several shapes, each in the colour its designer chose,
that is `Drawing`, and it is the node you point at a file.

Put the file in the app's `Assets` folder and it becomes a typed member, on the web and on a device alike:

```csharp
// Assets/mark.svg  →  Vectors.Mark
column.Add(new Drawing(Vectors.Mark, width: 240, label: "eQuantic"));
```

The reading happens at **build time**: nothing reads a file at runtime on either target, because a
browser cannot and a native app would be carrying its artwork twice. A typed member rather than a
path string, for the same reason the rest of this SDK generates surfaces: `Vectors.Mark` is a
compile error when it is wrong, and `Drawing("mark.svg")` is a blank space at runtime.

One number keeps the **artwork's own aspect** (an icon defaults to a square because that is what an
icon is; a squashed logo is a wrong logo). Give both to letterbox or stretch deliberately.

**Tinting.** A shape the file left as `currentColor` is the artwork asking to be tinted, so pass
`tint:` and it follows, while every shape that chose its own colour ignores it. On the web the word
`currentColor` reaches the markup and the tint is set as CSS `color`, so the cascade can answer it;
on Photon each shape is rasterized and painted in its own colour.

```csharp
new Drawing(Vectors.Mark, 240, tint: theme.TextPrimary)   // the monochrome half follows the theme
```

**The subset**, named the way the Markdown one is. Understood: `viewBox`, `path`, `rect` (with
`rx`/`ry`), `circle`, `ellipse`, `line`, `polyline`, `polygon`, nested `g`, `transform`
(translate / scale / rotate / skew / matrix, **baked into the path data** rather than carried),
`fill`, `stroke`, `stroke-width`, `fill-rule`, the three opacities, the same properties written in
a `style` attribute, and colours as `#rgb` / `#rrggbb` / `#rrggbbaa` / `rgb()` / `rgba()` / `none` /
`currentColor` / the basic names. Dropped, deliberately: patterns, `clipPath`, `mask`, `filter`,
`use`, `image` and `text`: each needs a paint server this model has no room for, or a font. Those
shapes arrive MISSING rather than filled with a colour nobody chose, and the build says which file
it skipped.

### At the width of its column

*Since **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="public Drawing(VectorDrawing artwork, SizeValue width" src="src/eQuantic.UI.Primitives" -->

The width is a `SizeValue`, so `SizeValue.Fill` takes the width
the parent offers and the artwork's aspect decides the height: a map in a responsive column, which
no number says for every window. The web writes `width: 100%` and `aspect-ratio`; Photon resolves
the width as it resolves a canvas's and paints at the box it laid out. A height you give still wins.
A fill on a width the parent sizes from its own content has nothing to fill and is zero wide, as a
canvas is, and a drawing refuses `SizeValue.Hug`, since it has no content to hug.

```csharp
column.Add(new Drawing(Vectors.Mark, SizeValue.Fill, label: "eQuantic"));
```

### A run of colours

*Since **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="VectorGradient" src="src/eQuantic.UI.Primitives" -->

`linearGradient` and `radialGradient` are understood, with their stops, in either units
(`objectBoundingBox`, the default, is a FRACTION of the shape's own box; `userSpaceOnUse` measures
on the viewBox grid), and `href` is followed for a palette two gradients share. The defs are read in
a pass of their own, so a fill may name a gradient the file declares after it, which is what half
the exporters in the world write.

Each target paints the run the way it natively can. On the web the artwork carries its own `defs`
and every shape names one with `url(#…)`, so the browser interpolates at whatever size the box ends
up; the id is a hash of the gradient itself, so one run used by two shapes is declared once and the
server and the client twin land on the same string. On Photon the alpha mask the rasterizer makes
is filled with the engine's own gradient paint, the one gradient TEXT uses: no draw command and no
shader entry point of its own.

Two fences: a run crosses with **two stops** on Photon (the first and the last, because the engine's
paint interpolates between a pair; multi-stop is its own slice), and `gradientTransform`,
`spreadMethod` and a radial's focal point are dropped. A paint server the reader does not
understand paints NOTHING.

### Shapes that are inputs

*Since **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="public bool IsInput => OnPressed" src="src/eQuantic.UI.Primitives" -->

A shape can be an input as well as paint: a concelho on a map, a seat on a plan. Give a `VectorShape`
an `OnPressed` and it is pressed where its path is painted, by its own fill rule, never across its
bounding box, so a press near a border goes to the region the finger is in. Tab reaches each input
shape in the drawing's order, Enter and Space press it, and the keyboard's focus strokes its outline
in the theme's focus colour. It is announced as a button named by its `Label`, with `Selected` as its
state, and the drawing that holds it is a group a reader can walk into, labelled or not.

```csharp
var shapes = concelhos.Select(concelho => new VectorShape(concelho.Path, VectorPaint.Solid(concelho.Fill))
{
    Label = concelho.Name,
    OnPressed = () => Choose(concelho.Id),
    Selected = concelho.Id == chosen,
    Hover = new StyleDiff { Background = theme.SurfaceSubtle },
}).ToList();

column.Add(new Drawing(new VectorDrawing(0, 0, 300, 200, shapes), SizeValue.Fill, label: "Porto district"));
```

`Hover` lays a `StyleDiff` over the shape's paint while the pointer is over it, through the members a
path has: `Background` is its fill, `Border` (four sides alike, solid, with no alignment or overlay) its stroke, and `Opacity` its
opacity. A diff that sets anything else (an elevation, a gradient, a blur, a transform, shadows) is
refused when the shape is built, since a path has nowhere to draw it. `Selected` is what a reader
hears; what the eye sees is the fill you give the picked shape.

On the web each input shape is a `path` with a button's role, a tab stop and pointer events taken
inside its fill. On Photon the host tests the press against the path and gives each shape an identity
of its own, so the press, the focus, a reader's activation and the semantics name the same region.
The dashboard sample shows one at `/map`.

## How an icon reaches the screen

An icon is a VALUE, not a service. `Icons.Heart` converts to an `IconGlyph` — a name, a path, and whether it
is stroked or filled — and the `Icon` node draws it. The web realizer writes an inline `<svg>`; the
Photon realizer rasterizes the path once and caches it. There is no registry to consult and nothing
to register.

There is no provider interface: a provider can only answer on the target it was written for, and an
icon has to be the same icon on three.

## An icon at the size its design states

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="static void Require(float size, string parameter)" src="src/eQuantic.UI.Primitives" -->

An `Icon` and a `Spinner` are drawn at any size above zero, in dp, and so are the icons of a box that states
`ContentStyle.IconSize`. The sizes belong to a design system, so a theme states its own: Photon's four are
`IconSize.Sm`, `Dense`, `Md` and `Lg` (16, 20, 24 and 32), and `MaterialTheme` draws the icons of a button, of a
chip and of a stepper at Material's 18dp.

```csharp
Row(gap: Space.S2, children: [
    Icon(Icons.Search, size: 18),
    Icon(Icons.Search, size: IconSize.Lg),
    Spinner(size: 40),
])
```

An icon that names no size takes the one the box around it states, and 24 where none does. Photon rasterizes the
glyph on the device pixels it covers, so 18 is as sharp as 24. Zero, a negative number and a number with no end are
refused when the icon is built, on the server and in the browser alike, with an `ArgumentOutOfRangeException`.

## Your own icons

Two ways, both without a provider:

- **A `.svg` file** in `Assets/` becomes a `Vectors.Mark` at build time — see
  [Artwork from a `.svg` file](#artwork-from-a-svg-file) above.
- **An `IconGlyph` you construct**, when you already have the path data:

```csharp
public static class MyIcons
{
    // A property and not a field, deliberately: a field pack compiles into one static
    // constructor and ships whole, which is what the trimming note above is about.
    public static IconGlyph Logo => new("logo", "M12 2L2 7l10 5 10-5-10-5z", IconGlyphStyle.Fill);
}

Icon(MyIcons.Logo, size: IconSize.Lg)
```
