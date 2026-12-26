# Photon Design System

> 🌐 This page in: **English** · [Português](DesignSystem-pt-BR) · [Español](DesignSystem-es) · [Français](DesignSystem-fr) · [Deutsch](DesignSystem-de)

The design system behind the [write-once components](WriteOnceComponents): a complete token/component specification (preserved in-repo at `docs/design/Photon-Design-System.dc.html`, the source of truth) implemented as **typed C# tokens** in `eQuantic.UI.Primitives` and consumed by every realization target.

## Token layers

- **Colors**: every color is a paired light/dark `ColorToken`; components never hold raw colors. Interactive variants resolve five sub-tokens (`Base`, `OnBase`, `Pressed`, a real token rather than an overlay, `Subtle`, `OnSubtle`). Disabled is not a color: it's a 38% opacity group.
- **Data colours**: what a chart draws data with lives on the theme too — `IAppTheme.Data`, a `DataPalette` of eight fixed series slots, a sequential ramp, a diverging pair, the status steps and a de-emphasis gray, audited by `PaletteAudit` (see [Styling](Styling)).
- **Type scale**: role-driven (`Display` … `BodyM`, `Caption`, `Label`) with Dynamic Type clamps per role, plus the **dense end** every desktop chrome lives in: `TitleSmall` (15/700, the rung between `Label` 13 and `Title` 20), `LabelSmall` (11, for status rails, inspector read-outs, specimen captions) and `Overline` (10/800, tracked, the uppercase eyebrow over a group). A scale that stops at 12dp is a touch scale; a sidebar, a toolbar and a status bar all live below it, and without these rungs every one of them comes out a fifth too large. A style also carries its **face**: `TypeStyle.Mono` selects the monospaced one (the system's own, SF Mono on a Mac), and `TypeStyle.Italic` the slanted cut (since 0.2.0-preview.28 it is an AXIS, so bold italic and italic code both exist), which the measurer, the rasterizer and the raster cache all honour because they already key on the style.
- **Line boxes follow the size**: `TypeStyle.WithSize(size)` scales the line height by the same ratio (CSS's unitless `line-height`), and `TypeStyle.OfSize(size, weight)` derives one at the typographic 1.25×. Patching only the size leaves a bigger glyph in the old box, which is how a descender ends up outside its line.
- **A size can follow the window** (*since 0.2.0-preview.61*): `TypeStyle.WithFluidSize(min, percentOfWindow, max)` is CSS's `clamp(34px, 4.2vw, 54px)`, a heading that grows with the window between a floor and a ceiling instead of jumping at each window class. The web writes the clamp and a unitless line height, Photon resolves the size from the window it lays out against (`TypeStyle.AtWindow`), and a target that knows no window (an email) sets the ceiling, which is what `Size` holds. A size given with `WithSize` is a size in dp again. It is for a paragraph or a role: a `TextRun` takes only a size from its override, so a fluid run is set at its ceiling, and a run that should grow with the window grows with its paragraph.

  ```csharp
  var display = context.Theme.Type(TypeRole.Display).WithSize(40).WithFluidSize(34, 4.2f, 54);
  Text("Escolha o seu distrito.", styleOverride: display, headingLevel: 1);
  ```
- **Spacing** (`Space.S1`–`S16`, the steps of the theme's `Spacing` scale, 4dp base, gap-owned, no margin exists), **radius** (`Radius.Xs`–`Full`, engine-clamped), **icon sizes** (Photon's four, `IconSize`: 16/20/24/32), **touch** (≥48dp hit contract under a finger, a 24dp floor under a pointer), **elevation** (one analytic shadow per node), **motion** (durations + curves + spring).

## Density: the same button, 32dp under a thumb and 26dp under a mouse

`Density` (`Comfortable` | `Compact`) is a property of the **target**, never of the call site: an app never asks for a smaller button on the Mac; the Mac asks for a denser app. It is Material's density and Apple's control size, and it is what keeps ONE tree honest on a phone and on a desktop.

`Sizing.Height`, `PaddingX`, `LabelSize` and `HitTarget` resolve by it (Small 32→26, Medium 40→32, Large 48→40, XLarge 56→48), and so does the selection ladder (`SwitchWidth`/`SwitchHeight`/`SwitchThumb`/`SwitchTravel`, `SelectionBox`, `RadioDot`). Under a pointer the **hit target stops inflating**: the 48dp minimum is a finger's contract, and on a toolbar of 26dp buttons those invisible margins would overlap each other. It keeps a floor instead, `Touch.MinPointerTarget` (24dp), the minimum WCAG 2.2 SC 2.5.8 asks of a target: the Compact rungs are past it and grow nothing, and a Checkbox or a Radio without a label, a 20dp box, is a 24 × 24 target. On the web the slop lies under the control's own content, so a button keeps its hover and a control inside a Pressable keeps its own hits, also when the control's child draws no box of its own (an `InView`, an `Adaptive`, a light and dark `Image`): the first things under it that draw one are lifted above the slop (*since 0.2.0-preview.61*).

It reaches components through `ComponentContext.Density`, the same door the theme comes through, so no `Build` signature changed. Who decides is the target: the macOS shell says `Compact`; the web boot reads `(pointer: fine)`.

### The server renders at the browser's density

*Since **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="DENSITY_COOKIE" src="src/eQuantic.UI.Runtime" -->

The server cannot see the pointer, so the browser tells it: the runtime leaves the density its pointer asks for in a session cookie (`eq-density`), and every later request of the session is built at it, from its first byte. The page says which density it was built at, and hydration lowers at that one, so it adopts the served markup as it is. On the first request of a session the server does not know yet and builds `Comfortable`; under a mouse the whole page then switches to `Compact` at once, right after hydration.

The cookie holds a display fact about the device and goes when the browser closes; there is nothing to configure.

> **The ladder lives in the token layer, always.** A component never keeps a private copy of its own size table, because a copy cannot follow the density the target asks for. `Sizing.Avatar(size)` and the selection rungs exist so a caller reads the same number the component draws.

## The person's settings: mode, contrast, less motion and text size

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="record SystemSettings" src="src/eQuantic.UI.Primitives" -->

A person tells their system four things an app must honour, and the vocabulary holds them as one record, `SystemSettings`: `Mode` (light or dark), `Contrast` (a `ContrastLevel`), `ReducedMotion` and `TypeScale` (the person's text size: the factor the platform's body text grows by, 1 at its default, never 0 or less, and the size the platform itself sets a text at). Every member is `required`, so a shell or a tool that builds a host and leaves one out does not compile, and there is no default record. The names are the vocabulary's, never a platform's: `ReducedMotion` is Reduce Motion on Apple's systems, "Remove animations" on Android, animation effects on Windows and `prefers-reduced-motion` in a browser.

An app writes nothing for them. A colour token resolves with the mode and the contrast when the frame paints, every text role grows as its style states ([How a role grows](#how-a-role-grows-with-the-persons-text-size)), and the SDK's own transitions and loops rest under less motion. What each Photon shell reads from its platform is in [Photon](Photon#what-a-photon-app-follows-from-the-system).

### A component asks for less motion

A component that advances on its own (a clock, a carousel) reads `context.ReducedMotion` where it reads the density, and rests when it is true:

```csharp
public override VisualNode Build(ComponentContext context)
{
    _resting = context.ReducedMotion;            // the tick does nothing while the last build read true
    var step = _resting ? 0 : _step;             // and the screen draws its resting step
    // ...
}
```

It is `false` on the server, which cannot know the person's setting, the browser's answer on the web once the page has hydrated, and the system's on Photon. A page hydrates with motion as the server wrote it and then settles to the browser's answer in one render, as it does for the density. When the answer changes, every component that read it is built again (a stateful one hears `OnDependenciesChanged` first) and a component that read nothing is not. A change of the contrast builds no component, and a change of the mode builds only what [shows the mode](#a-component-shows-the-mode): a colour is a token, resolved when the frame paints.

The web asks the browser once: the runtime keeps one query and follows its change event, so the person who turns the setting on while a page is open sees it rest at once.

### How a role grows with the person's text size

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="struct TypeScaling" src="src/eQuantic.UI.Primitives" -->

A `TypeStyle` states how it grows, in `Scaling`, so a role, a component slot's style and a style written where it is used each grow as their author said. It takes the place of the single ceiling, `TypeStyle.MaxScale`. There are three ways, and a fourth name for the case that does not grow:

| `TypeScaling` | What the size is at the person's text size |
|---|---|
| `Platform` | What the platform itself sets a text of that size at, with the line box and the tracking kept at the style's ratio. It is what a style has when it states nothing. |
| `Linear(growth, ceiling)` | `size × min(ceiling, 1 + growth × (s − 1))`, where `s` is the factor of the person's text size, never read under 0.5. The line box grows with it and the tracking does not change. Without a ceiling there is none. |
| `Stops(…)` | A size and a line box at each factor of a table, a straight line between two, and the end values past them. The tracking keeps its ratio. |
| `Fixed` | `Linear(0, 1)`: the style's own size at every text size. |

```csharp
// Grows a third as fast as the text size, and stops at 1.15 times its size.
var hero = new TypeStyle(34, 40, FontWeight.ExtraBold, -0.4f, TypeScaling.Linear(0.3f, 1.15f));
Text("R$ 1.240", styleOverride: hero);

// Set at 11dp at every text size.
var legal = new TypeStyle(11, 14, FontWeight.Regular, 0, TypeScaling.Fixed);
```

`PhotonTheme` states a growth and a ceiling for each role: Display 0.3 and 1.15, Heading 0.5 and 1.4, Title and TitleSmall 0.8 and 1.6, BodyL, BodyM, Label, Caption and LabelSmall 1 and 2, Overline 0.6 and 1.4. `MaterialTheme` states `Platform` for every role, since Material states its type in scaled pixels and each platform grows them its own way.

**A table of stops** is how Apple states a style: a size and a leading at each of twelve text sizes, and the leading is not the size's ratio. This is Apple's Body as a role:

```csharp
public sealed class AppleBodyTheme(IAppTheme inner) : IAppTheme
{
    private static readonly TypeStyle Body = new TypeStyle(17, 22, FontWeight.Regular, 0, TypeScaling.Platform).WithStops(
        new(14f / 17, 14, 19), new(15f / 17, 15, 20), new(16f / 17, 16, 21), new(1, 17, 22),
        new(19f / 17, 19, 24), new(21f / 17, 21, 26), new(23f / 17, 23, 29), new(28f / 17, 28, 34),
        new(33f / 17, 33, 40), new(40f / 17, 40, 48), new(47f / 17, 47, 56), new(53f / 17, 53, 62));

    public TypeStyle Type(TypeRole role) => role == TypeRole.BodyL ? Body : inner.Type(role);
    // …the rest delegates to inner
}
```

`WithStops` takes the style's size and line box from the stop at a factor of 1, and a table with no such stop is refused. So is one whose factors do not strictly ascend, or whose sizes or line boxes get smaller. `WithSize` is how such a style is resized: it scales the table with the size, where `with { Size = … }` leaves the table as it was. `WithFluidSize` refuses a style that grows by stops. A growth is at most 2, and `TypeStyle.OfSize` takes its `scaling` with no default, so each call says how its style grows. A role that has to be Apple's Body states the table: on an iPhone at the largest accessibility size, `Platform` sets a text of 17 at 48, where Apple's Body is 53.

`ScaledSize`, `ScaledLineHeight` and `ScaledTracking` take the frame's `TypeScale` and are the one resolution every target sets type by. They compute in single precision and round to no step. A size that follows the window grows at its two ends, each as the style's scaling grows a size of that many dp, and its middle follows the window (`AtWindow(windowWidth, typeScale)`). Photon's text services do not draw tracking yet (#2584).

### The page follows the browser's text size

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="struct TypeCss" src="src/eQuantic.UI.Web" -->

The web writes every size a style sets as a function of one length, `var(--eq-rem)`, which the theme's stylesheet declares as `1rem`: a product for `Platform`, a `clamp()` for `Linear` and a sum of ramps for `Stops`. The line box grows with it, the browser computes it with no script, and an app writes nothing.

- **The browser's own font size** moves every text, in every browser. An app's own CSS that changes the root's size, such as `html { font-size: 62.5% }`, moves every text of the SDK with it, so leave the root's size alone.
- **The system's text size** reaches the page where the browser offers it. The served document carries `<meta name="text-scale" content="scale">`, which Chrome reads from 146. An older Chrome on Android ignores it.
- **Safari on iOS** takes the unit from the system's Body style: under a rule that holds on iOS alone, the body is set in `font: -apple-system-body` and the root stays at 16px. So on an iPhone a text that states no size of its own is 17px at the default text size, and `em` follows it, while `rem` does not move.
- **Firefox and desktop Safari** offer no way to read the system's text size, so the page follows the browser's font size alone.

A component that computes geometry from a style (a code block's row) reads the text size in the browser once the page has hydrated: the server built the page at 1. An email writes each size in `px`, as a message has no text size to read. A layout that cannot fit at a large text size overflows until rows can stack (#2479).

### A component shows the mode

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="ThemeMode AppMode" src="src/eQuantic.UI.Primitives" -->

A light and dark switch shows which of the two the app is in. It reads `context.AppMode`, and asks `IThemeController` for another one:

```csharp
public sealed class ThemeSwitch(IThemeController? theme = null) : StatelessComponent
{
    public override VisualNode Build(ComponentContext context) =>
        SegmentedControl(["Light", "Dark"], context.AppMode == ThemeMode.Dark ? 1 : 0,
            picked => theme?.Apply(picked == 1 ? ThemeMode.Dark : ThemeMode.Light));
}
```

`AppMode` is the app's own choice while it has one, and the system's otherwise. When it changes, whoever changed it (this switch, another part of the app, the person's system), the components that read it are built again and nothing else is. The switch keeps no field of its own and subscribes to nothing.

`theme.Apply(null)` ends the app's choice and follows the system again, which is what a third segment, "System", asks for. A mode the app applied stands until the app applies another, on every target: the system changing between day and night does not take it back.

The server draws a page that follows the system with `AppMode` light, since it cannot see the person's system. The page hydrates as it was served and settles to the browser's answer in one render.

**Never choose a colour by it.** A `ColorToken` holds both modes and each target resolves it where it paints. On the web a change of the mode repaints the page with no build, so a colour picked in a build would be the other mode's until something built the component again. No component the SDK ships reads `AppMode`.

## Spec fidelity is tested, not aspired to

- Token values are pinned, and **contrast is recomputed in tests** for every claimed pair, twice: the
  WCAG 2 ratio and the APCA lightness contrast (Lc 75 for body text, 60 for muted text, links and
  labels, 15 for a field's boundary), in both themes. APCA is why the dark palette's fills are
  lighter, with dark text on them.
- The design system's own pages are held to the SDK: a figure a page prints is compared with its
  token, a block's status is derived from the public API, and every public token is published in
  `docs/design/tokens.json` or named as exempt.
- Component metrics come from the spec tables (e.g. Button's size table: 32/40/48/56 heights) and are asserted on every axis: C# web realizer pins, native golden images (light + dark), transpiled-fixture execution in vitest.
- The style resolver rules live in target-neutral C#: every variant's colours, the derived Outline/Ghost/Link included, come from `IAppTheme.Colors(variant)`, and the write-once `Button` derives its pressed and hover fills from them (a filled variant swaps Base for Pressed on the same shape, Outline and Ghost take `SurfaceSubtle`).

## The "generated, never hand-written" rule

Client-side artifacts carrying design-system **values** are generated from the C# single source and byte-pinned in CI (a drift fails the build; env-var flows regenerate):

| Artifact | Generator | Regenerate with |
|---|---|---|
| Normative stylesheet (custom properties, `.eq-type-*`, `.eq-elevation-*`, motion vars) | `PhotonCssGenerator` | (pure function, tested per value) |
| `design-system.generated.ts` (tokens, theme object, Button size table) | `DesignSystemTsGenerator` | `EQ_UPDATE_DESIGN_TS=1` |
| `icons.generated.ts` (glyph path data) | `IconTsGenerator` | `EQ_UPDATE_ICONS_TS=1` |
| Embedded transpiled component modules | live eqc output | `EQ_UPDATE_TRANSPILED=1` |

The same rule powers hydration: SSR (C# realizer) and client lowering (TS) are held byte-identical by cross-pinned literals in both test suites.

## Icons pipeline

A curated `Icons` enum (23 glyphs and growing: `Menu`, the compact shell's navigation trigger, arrived in 0.2.0-preview.26) with the path data living **once** in the C# `IconRegistry` (24×24 single-path alpha masks): the web emits inline `<svg fill="currentColor">` (the tint rides the color token exactly like text), the TS side consumes the generated module, and the future native glyph atlas rasterizes from the same registry. Outline ↔ filled are distinct glyphs; icons ignore Dynamic Type.

## Styling without CSS: the atomic engine

Authoring is 100% typed C# (`BoxStyle`, `StyleDiff`, tokens), and there is no CSS plane. Three laws govern the web realization:

1. **One semantics**: the same style vocabulary drives dp values on Photon and CSS on web.
2. **No expressiveness ceiling**: Wrap, Grid, AspectRatio, AlignSelf, group Opacity, static Transform2D, Hover/Focus state diffs, window-size-class adaptivity (`AdaptiveNode`), Pinned, Layer, both-axis scroll.
3. **No rewrite by construction**: every regular declaration lowers to ONE deduplicated atomic class (`eq-` + FNV-1a hash of `prop:value`, after an underscore when the hash starts `vc`, `vm` or `vx`, which name an `AdaptiveNode`'s arms); theme colors reference `var(--eq-color-*)`; SSR collects the page's rules into a single `<style id="eq-atomic">` the client **adopts by identity** (hydration = class equality, enforced end-to-end by the e2e identity test). ~118 rules / 4.8 KB covered the entire showroom. What every node of a kind declares alike is a class of the kind instead, stated once in the theme's stylesheet: `eq-box` on every Box, Row and Column (border-box, and a target), `eq-press` on every pressable (the browser's button undone), so a page's markup does not repeat them on every element.

Pseudo-states lower to pseudo-variant atomic rules (`:hover`/`:focus-visible`, zero JS); size classes to fixed media-gate classes. The C# `StyleAtomizer` and the TS `style-atomizer.ts` are byte-identical twins (cross-pinned fixture).

## Theming = providing an `IAppTheme`

One interface (colors as light/dark `ColorToken` pairs, type roles, shape scale, elevation specs, disabled opacity, and the document around the components: see [The document is the theme's](#the-document-is-the-themes)), selected via `AddUI(...).UseTheme(...)` and bridged SSR→client.

**Switching light/dark at run time is a SERVICE**: `IThemeController` is taken through a constructor like any capability, and the component never learns which target answered. The native runner repaints the window against the other palette, the browser flips one `color-scheme` declaration (the whole web palette is authored as `light-dark()` pairs, so the swap builds only what [shows the mode](#a-component-shows-the-mode)). `ITextClipboard` is offered the same way for a page's own Copy button. Two implementations ship: **PhotonTheme** (the default) and **MaterialTheme** (real Material 3: `MaterialTheme.Instance` baseline or `FromSeed(color)` dynamic color via a CAM16/HCT port validated against Google's values). Shape is theme-driven; the same component tree rebrands with one line.

### Contrast levels

*Since **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="enum ContrastLevel" src="src/eQuantic.UI.Primitives" -->

A person who turns their system's contrast up gets a palette one step stronger, and the app writes
nothing for it. The system's setting is the input, as it is for light and dark: Increase Contrast on
iOS and macOS, the contrast level on Android 14 and later, and `prefers-contrast: more` in the
browser. Windows high-contrast themes replace the whole palette with the system's, and are a
separate request.

Every `ColorToken` resolves on two axes, `token.Resolve(ThemeMode, ContrastLevel)`, and a theme
says what a token becomes at `ContrastLevel.More` with `WithMore`:

```csharp
public ColorToken TextMuted { get; } =
    new ColorToken(light, dark).WithMore(moreLight, moreDark);
```

A token without a More pair resolves to its Standard one, so a theme that never heard of contrast
levels paints the same at both. PhotonTheme ships the handoff's More palette: one APCA level up
(Muted text 60 → 75, Secondary 75 → 90, labels on fills and Subtles 60 → 75, BorderStrong 15 → 30),
never below the WCAG 2 targets, and its tests run once per level. On the web the theme's colour
variables are declared again under `@media (prefers-contrast: more)`, so every atomic class follows
with no class of its own. Photon resolves every token with the level at paint.

An app's own token steps up the same way, whether or not its theme states a More pair. The
web writes a token with a More pair with both pairs, each behind a toggle the same query flips, so a
text, a border or a tile tinted by it paints its More colours on the web as on Photon.

#### A middle level

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="WithMedium" src="src/eQuantic.UI.Primitives" -->

`ContrastLevel` has three members: `Standard`, `Medium` and `More`. A language that defines a middle
level, Material's medium contrast, states a pair for it with `WithMedium`, beside `WithMore`:

```csharp
public ColorToken Outline { get; } =
    new ColorToken(light, dark)
        .WithMedium(mediumLight, mediumDark)
        .WithMore(moreLight, moreDark);
```

Each call states one level and leaves the other as it was, so the two calls give the same token in
either order. A token keeps the pairs as they were stated, a leg equal to its Standard one included:
"the same at Medium as at Standard, and stronger at More" is a token a theme can state.

A level a token does not state answers the nearest one it does:

| Level read | The token answers |
|---|---|
| `Medium` | its Medium pair, else its More pair, else its Standard pair |
| `More` | its More pair, else its Medium pair, else its Standard pair |

So a theme that states only More paints it at Medium, and a token that states only Medium keeps it at
More: a person who asks for the most contrast never gets less than at the level below. Two tokens
are equal when they paint the same, so a Medium pair stated equal to the More pair changes nothing,
and `WithOpacity`, `MidpointWith` and the reference tones derive all three levels. The numbers of
`ContrastLevel` are the order the levels arrived in (`Medium` is 2), never an order of contrast: do
not compare levels with `<` or `>`.

Which setting selects which level:

| Target | `Standard` | `Medium` | `More` |
|---|---|---|---|
| Android 14 and later | the contrast level below 1/3 | from 1/3 | from 2/3 |
| iOS and macOS | Increase Contrast off | never: Apple defines two levels | Increase Contrast on |
| Windows | no contrast theme | never | a contrast theme |
| The web | `prefers-contrast` is not `more` | never: no browser reports a middle level | `prefers-contrast: more` |

Android's number runs from -1 to 1, and its settings write 0, 0.5 and 1, which select the three
levels. Android before 14 is `Standard`. The thresholds are the ones Material Components for Android
applies to choose among a theme's three palettes. A page in a browser on a phone set to the middle
level paints `Standard`, where a Photon app on the same phone paints `Medium`, because no API hands a
page the number. PhotonTheme states no Medium pair: its language defines two levels, so its Medium
is its More. `MaterialTheme` states none above Standard yet.

### Theme slots

*Since **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="record ControlsTheme" src="src/eQuantic.UI.Primitives" -->

What makes a control look like itself is the theme's to say, through slots: one record per component
family, every member optional. `Controls` is the ladder every sized control reads (height,
horizontal padding and label size per size and density, and the gap, the icon and the radius per
size), and `Button` holds the button's own ladder and the values it reads instead of constants (its
minimum width, its label's weight and tracking, the outline's width and colour, a link's padding,
and the fill its outline and ghost variants take under a pointer or a press).

A control takes each value from its family's slot, then from the theme's `Controls`, then from its
own default, at the target's density. So a theme that changes how tall a medium control is changes
every medium control at once:

```csharp
builder.Services.AddUI(ui => ui.UseTheme(PhotonTheme.Instance.With(
    controls: new ControlsTheme
    {
        Height = new DensityLadder
        {
            Comfortable = new SizeLadder { Medium = 44 },
            Compact = new SizeLadder { Medium = 36 },
        },
    })));
```

A rung left out keeps the design system's: `With` lays each slot it is given over the theme's own,
member by member, so naming one value keeps every other the design system set, nested ladders
included. It forwards every other member of the theme, its defaults included, where a theme wrapped by hand forwards only the
members it declares. The slots reach the browser with the rest of the theme, so a page keeps them
after it hydrates. PhotonTheme fills them with the design system's own sizes, and MaterialTheme's
Button is Material 3's common button.

#### A component's own style

*Since **0.2.0-preview.75***  <!-- eq:since 0.2.0-preview.75 symbol="ButtonTheme? style = null" src="src/eQuantic.UI.Components" -->

A component also takes its family's slot record as `style:`, laid over the theme's slot member by member:
what it names wins, and what it leaves null is the slot's, then the ladder's and the default's. It is the
first step of the order, for one instance, where `With` is for a whole theme:

```csharp
Button("Delete", Variant.Outline, style: new ButtonTheme { MinWidth = 120 })
Checkbox(accepted, onChanged, "I agree", style: new SelectionControlsTheme { Box = new DensityPair { Comfortable = 24 } })
Dialog("Delete the report?", "It goes for good.", actions, style: new ModalTheme { DialogMaxWidth = 480 })
```

The buttons (`Button` and `FormSubmit` with `ButtonTheme`, `IconButton` with `IconButtonTheme`), the chips
(`ChipTheme`), the selection controls (`Checkbox`, `RadioGroup`, `Switch` and `Slider` with
`SelectionControlsTheme`) and progress (`ProgressBar`, `PullToRefresh` and `Skeleton` with `ProgressTheme`)
take it, on the web and on Photon alike.

So do the badges (`Avatar`, `Badge` and `EmptyState` with `BadgeTheme`), the notices (`Banner`, `Toast`
and `CookieConsent` with `NoticeTheme`), the surfaces (`Dialog`, `BottomSheet` and `Drawer` with `ModalTheme`)
and the menus (`Menu`, `ContextMenu`, `Popover` and `Tooltip` with `MenuTheme`). An avatar sized by its own
style moves the divider of the list row it leads.

#### The form controls' slots

*Since **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="record IconButtonTheme" src="src/eQuantic.UI.Primitives" -->

The form controls have a slot per family, read in the same order:

| Slot | Styles |
|---|---|
| `IconButton` | IconButton: its glyph ladder, its shape, the outline, and the quiet kinds' fill and tint |
| `Input` | TextInput, SearchField, Select, TimePicker: paddings, gaps, the border at rest and focused, the corners, the fills, the label's and the helper's type, and a picker's panel and its rows |
| `SelectionControls` | Checkbox, RadioGroup, Switch, Slider: the box, the dot, the switch's track and knob, the slider's track and thumb |
| `Segmented` | SegmentedControl, Stepper: the lip, the track and its outline, the selected segment, the stepper's border and glyphs |
| `Chip` | Chip: its padding, gap, label, corner, fill, the unselected filter chip's outline and the selected border |

A selection control varies by density alone, so its sizes are a `DensityPair` with a comfortable and
a compact side. A glyph's size is the slot's too, in dp. A colour a control takes from
its variant stays the variant's; a slot holds the ones the control chose itself.

```csharp
ui.UseTheme(PhotonTheme.Instance.With(
    selectionControls: new SelectionControlsTheme
    {
        Box = new DensityPair { Comfortable = 24, Compact = 20 },
    }));
```

MaterialTheme fills the five from Material 3's component specifications: a 56dp text field, an 18dp
checkbox, a 52 by 32 switch, and a 32dp chip with a small corner.

#### The surfaces' slots

*Since **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="record ModalTheme" src="src/eQuantic.UI.Primitives" -->

The surfaces, menus, notices, progress and cards have slots of their own: `Modal` (the Dialog, the
BottomSheet and the Drawer), `Menu` (the Popover, the Menu and the Tooltip), `Notice` (the Toast, the
Banner and the cookie consent card), `Progress` (the ProgressBar, PullToRefresh and the Skeleton) and
`Card`. Each holds what its components read instead of constants, a dialog's maximum width and
paddings, elevations, shapes and colours, while what is behaviour (a pull's threshold, a duration)
stays the component's. PhotonTheme fills them with the design system's own sizes, and
MaterialTheme with Material 3's component specifications.

A colour one of the theme's roles already gives, such as the words on a tooltip or a toast, stays
null in both themes, so a theme that recolours the role recolours the component too.

```csharp
ui.UseTheme(PhotonTheme.Instance.With(modal: new ModalTheme { DialogMaxWidth = 560 }));
```

#### The navigation and collection slots

*Since **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="record NavigationTheme" src="src/eQuantic.UI.Primitives" -->

Navigation and collections read theirs the same way. `Navigation` holds the tabs', the navigation
bar's and rail's, the app bar's, the breadcrumb's, the pagination's and the page indicator's look,
`List` the list item's, the divider's, the accordion's and the swipe row's, `Table` the two tables',
`Badge` the badge's, the avatar's and the empty state's, and `Calendar` the calendar's and the date
picker's: their sizes, paddings, gaps, borders and label type, and the colours each chooses itself. A
colour a variant gives stays the variant's. PhotonTheme leaves a colour that is one of its roles null,
the Button's outline and quiet fill included: the component reads the role itself, so a theme that
recolours the role recolours it. The rendered document's style is a slot too, `Markdown` (see
[Markdown](Markdown)), and so is the look of an item a sortable list carries, `Sortable` (see
[Components](Components)). MaterialTheme fills Navigation, List, Badge and Calendar from Material 3's
specifications: an 80dp navigation bar of 64 by 32 indicators, a 64dp top app bar, 56dp list items, a
6dp small badge and 40dp days.

### A part's whole look, and a button's recipes

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="record PartStyle" src="src/eQuantic.UI.Primitives" -->

A `PartStyle` states the whole look of one part of a component in one value. Every member is optional.

| Member | What it states |
|---|---|
| `Padding`, `Background`, `Foreground`, `Border`, `CornerRadius`, `Elevation`, `Shadows`, `Opacity`, `Transition` | the part's box, as `BoxStyle` does, with each colour a `ThemeColor`, the fill a `ThemeBrush` and the border a `ThemeBorder` |
| `Shape` | a step of the theme's shape scale; `CornerRadius` wins over it |
| `Role`, `Type`, `IconSize` | the type and the icon size of what the part holds |
| `Hover`, `Focus`, `Pressed`, `Disabled` | a `PartDiff`: what that state changes in the fill, ink, outline, elevation, shadows and opacity |

`PartStyle.Merge(under, over)` lays one look over another member by member, each diff too. A look that names a
`Role` and no `Type` drops the `Type` under it, and one that names a `Shape` and no `CornerRadius` drops the
corners under it. `ApplyTo(box, theme, variant, disabled)` lays a look over a
`BoxStyle`: what the look states wins, and what it leaves null stays the box's. A component of your own draws a
part the same way:

```csharp
var card = new PartStyle
{
    Background = ColorRole.Surface,
    Border = new ThemeBorder(1, ColorRole.Border),
    Shape = ShapeScale.Medium,
    Hover = new PartDiff { Border = new ThemeBorder(1, ColorRole.BorderStrong) },
};

return Box(card.ApplyTo(new BoxStyle { Padding = EdgeInsets.All(Space.S4) }, context.Theme), Text("Total"));
```

#### A colour that names a role

A `ThemeColor` is a colour of its own (a `ColorToken`), a role of the theme (`ColorRole`) or no colour:

```csharp
ThemeColor fill = ColorRole.Base;                                    // the fill of the variant being drawn
ThemeColor outline = ColorRole.BorderStrong;                         // a role of the theme
ThemeColor primary = ThemeColor.Of(ColorRole.Base, Variant.Primary); // a role of a variant it names
ThemeColor tint = ColorRole.TextPrimary.WithOpacity(0.1f);           // a role at an opacity
ThemeColor hovered = ColorRole.OnBase.WithOpacity(0.08f).Over(ColorRole.Base); // a layer over a fill
ThemeColor brand = new ColorToken(Color.FromRgb(0x1B, 0x5E, 0x4B), Color.FromRgb(0x9C, 0xCB, 0xAB)); // a literal
ThemeColor none = ThemeColor.None;                                   // no colour
```

`ColorRole` has a member for each colour of `IAppTheme` and for each member of a variant's colours (`Base`,
`OnBase`, `Pressed`, `Subtle`, `OnSubtle`, `Hover`), under the same name. The colour is read from the theme in
effect where the component builds, so a theme that recolours a role recolours every look that names it, a `Theme`
around part of a screen included. `ThemeColor.None` takes away what a look under it states at rest or disabled,
and a side of a `Border` whose colour is `ThemeColor.None` is no side. Inside the diff of a `Hover`, a `Focus` or a
`Pressed`, `None` leaves the look at rest, except in a `Border`: the diff's border replaces the whole one, so one of
no colour takes the outline away under that state.

#### A fill that is a brush

A look's `Background`, at rest and in a `PartDiff`, is a `ThemeBrush`: a [brush](Styling#a-boxs-fill-is-a-brush) whose colours are
`ThemeColor`s. A `ThemeColor`, a `ColorRole` and a `ColorToken` convert to a fill of one colour, and a `Brush` to
a gradient or artwork in the theme's own tokens. `ThemeBrush.Of(shape, colors…)` is a brush with its colours read
from the theme: one `ThemeColor` for each colour the shape paints with, in the order `Brush.Colors` lists them, and
another count is refused. `ThemeBrush.None` states no fill.

```csharp
var sheen = Brush.Linear(GradientDirection.ToRight, theme.Surface, theme.Surface);   // only its shape is used

var card = new PartStyle
{
    Background = ThemeBrush.Of(sheen, ColorRole.Surface, ColorRole.SurfaceSubtle),   // a gradient of two roles
};
```

The colours are resolved where the component builds, so the gradient follows a theme that recolours a role.
A fill a look states replaces the box's whole fill, its layers included.

#### A shadow that names a role

A look's `Shadows`, at rest and in a `PartDiff`, are `ThemeShadow`s: a shadow whose colour is a `ThemeColor`, so a recipe names a role and a theme that recolours the role recolours the shadow. A `ShadowSpec` converts to one. A look that states a list replaces the list under it, and a shadow whose colour resolves to none is left out.

```csharp
var card = new PartStyle
{
    Background = ColorRole.Surface,
    Shadows = [new ThemeShadow(0, 0, 0, 1, ColorRole.BorderStrong) { Inner = true }],   // a ring of 1dp inside, in a role
};
```

#### A button's kinds are recipes

`ButtonTheme` holds `Controls`, `MinWidth` and `Container`. `Container` is a `VariantStyles`: a `PartStyle` for each
`Variant`, and `All`, laid under each. A `Button` draws the recipe of its variant and decides nothing by the variant
itself. `ButtonTheme.Default` states the SDK's ten kinds in roles, and `PhotonTheme` answers it:

| Variant | At rest | Hover and press |
|---|---|---|
| `Primary`, `Secondary`, `Destructive`, `Success`, `Warning`, `Info`, `Tertiary` | filled with `Base`, inked `OnBase` | `Hover`, `Pressed` |
| `Outline` | no fill, a 1dp outline of `BorderStrong` | `SurfaceSubtle` |
| `Ghost` | no fill | `SurfaceSubtle` |
| `Link` | no fill, 6dp of padding at each side | none |

A theme's slot and a button's `style:` lie over `ButtonTheme.Default`, member by member. A theme that answers no
`Button` slot draws these recipes with its own colours. The control ladder gives the height, padding, gap, icon size
and radius, and a recipe that states a padding, an icon size or a shape wins over the ladder's. The label is set in the recipe's `Type` at the ladder's size.
A recipe that states a `Role` and no `Type` takes the weight and tracking from the role and the size from the ladder.

A nearer layer wins over a farther one, its `All` included. The order is the button's `style:` (its variant's member,
then its `All`), then the theme's slot (the variant's member, then `All`), then `ButtonTheme.Default` (the variant's
member, then `All`). So `style: new ButtonTheme { Container = new() { All = new() { Background = brand } } }` recolours a filled
button, and a theme laid with `With(button: …)` over `MaterialTheme` that states `All` wins over Material's recipes.
Within one table, a variant's own member wins over that table's `All`:

```csharp
builder.Services.AddUI(ui => ui.UseTheme(PhotonTheme.Instance.With(button: new ButtonTheme
{
    Container = new()
    {
        All = new() { Type = TypeStyle.OfSize(13, FontWeight.Bold, 0.1f, TypeScaling.Linear(1, 1.3f)) },
        Outline = new() { Border = new ThemeBorder(2, ColorRole.BorderStrong) },
        Ghost = new() { Background = ColorRole.SurfaceSubtle },
    },
})));
```

A recipe that states `Disabled` draws that diff while the button is disabled or loading. A recipe that states none
draws its fill, ink and outline at the theme's `DisabledOpacity`. A disabled button has no hover, focus or pressed
look.

#### A kind of your own

`VariantStyles.Every(look)` puts one look in every variant, so a button handed it as `style:` draws that kind
whatever variant it names. A member the look leaves null keeps what the kind under it states, so a whole kind states
every member it must not inherit:

```csharp
var tinted = new ButtonTheme
{
    Container = VariantStyles.Every(new PartStyle
    {
        Background = ColorRole.Subtle,
        Foreground = ColorRole.OnSubtle,
        Padding = EdgeInsets.Symmetric(Space.S4, 0),
        Border = new ThemeBorder(0, ThemeColor.None),
        Hover = new PartDiff { Background = ColorRole.OnSubtle.WithOpacity(0.08f).Over(ColorRole.Subtle) },
        Pressed = new PartDiff { Background = ColorRole.OnSubtle.WithOpacity(0.1f).Over(ColorRole.Subtle) },
    }),
};

return Button("Save", style: tinted);
```

#### Material's buttons

`MaterialTheme` (package `eQuantic.UI.Material`) states its buttons as recipes, from the token files of Compose
Material 3 at version 41.1.19:

| Variant | Material's button | Look |
|---|---|---|
| `Primary` | filled | primary and on-primary; rises to elevation 1 on hover |
| `Secondary` | filled tonal | secondary container and on-secondary-container |
| `Outline` | outlined | a 1dp outline of outline-variant, a label of on-surface-variant |
| `Ghost`, `Link` | text | a primary label, 12dp of padding at each side |
| `Destructive`, `Tertiary`, `Success`, `Warning`, `Info` | filled, in the variant's colours | Material names no such button: this is the package's choice |

The outlined button's outline is laid over the button (`Overlay`) and takes no room, so its label sits where the other
buttons' does.

A hover, a focus and a press lay the label's colour over the container at 0.08, 0.1 and 0.1. A disabled filled or
tonal button has a container of on-surface at 0.1 and a label of on-surface-variant at 0.38. A button is never
narrower than 58dp. The elevated button is no variant, so it is a style you hand a button, in the namespace
`eQuantic.UI.Material`:

```csharp
Button("Save", style: MaterialButtons.Elevated)
```

Compose's own code departs from its token files in three disabled values. The
[package's README](https://github.com/eQuantic/equantic-ui/blob/main/src/eQuantic.UI.Material/README.md) lists them; the package draws the token files' values.

### Spacing

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="record SpaceScale" src="src/eQuantic.UI.Primitives" -->

A `Space` is a distance that is either a **step** of the theme's scale or a **literal** number: `Gap(12)` is the literal 12dp, and a step is a rung of the ten the theme names, `S1` to `S16`, each with its value in dp. `IAppTheme.Spacing` returns that `SpaceScale`; a theme that states none gets `SpaceScale.Default`, the 4dp grid, and `SpaceScale.OnGrid(unit)` makes the scale of another grid: each rung is its step number times the unit. The ten constants `Space.S1` to `Space.S16` and `Space.Gutter` keep their names and their values, so no screen moves.

```csharp
// The app's scale on a 6dp grid: its S4 rung is 24dp and its S8 rung is 48dp.
builder.Services.AddUI(ui => ui.UseTheme(
    PhotonTheme.Instance.With(spacing: SpaceScale.OnGrid(6))));

// The scale of one section, under the app's own.
new Theme(PhotonTheme.Instance.With(spacing: SpaceScale.OnGrid(8)), child)
```

`With(spacing:)` lays the scale over the theme it wraps, as `With` does for every slot. A step resolves against the **nearest** theme: a subtree under a `Theme` with another scale resolves by that scale, and the rest of the page keeps the app's.

What each target does with a scale:

- **Web**: the ten `--eq-space-*` variables are declared at `:root` from the app's theme, and declared again on the section's own element (the class `eq-space-scope`) where a `Theme`'s scale differs from the one in effect. A step is written as `var(--eq-space-s4)`, so the cascade resolves it there.
- **Photon**: the measure holds the scale of the theme in effect where the node stands, and has the resolver for a step.
- **Email**: the walk has the resolver too, to pixels, since an email has no variables.

No member takes a `Space`: `EdgeInsets`, the gaps and the components' paddings are numbers, and `Space.S4` is the constant 16. So a scale declares its variables and answers `Resolve` where it is asked, and nothing a screen draws moves with it.

### A theme's own records

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="eQuantic.UI.Primitives.ThemeValues" src="src/eQuantic.UI.Primitives" -->

The slots above are what every interface needs. A design language has more, and an app has values of its own, and no closed list in the vocabulary holds them. A theme carries them as **records**: a record of data that the language or the app declares and the theme answers from `IAppTheme.Values`.

```csharp
public sealed record BrandInks
{
    public ColorToken Forest { get; init; } = new(Color.FromRgb(0x1B, 0x5E, 0x4B), Color.FromRgb(0x9C, 0xCB, 0xAB));
    public ColorToken Paper { get; init; } = new(Color.FromRgb(0xFF, 0xFF, 0xFF), Color.FromRgb(0x1C, 0x17, 0x15));
}

public sealed class BrandTheme : IAppTheme
{
    public ThemeValues Values { get; } = ThemeValues.Of(new BrandInks());
    // … the members every theme answers
}
```

A component reads one as it reads the theme's own members, on the server, in the browser and on Photon, and a subtree overrides it the way it overrides a slot:

```csharp
var forest = context.Theme.Value<BrandInks>().Forest;

// a subtree
Theme(context.Theme.With(values: [inks with { Paper = Color.FromRgb(0xF4, 0xEF, 0xE6) }]), child)
```

- **A colour follows the modes.** A `ColorToken` read this way follows light and dark and the contrast level on both targets, as any other token does. In a page's code `token.MoreLight` of a token that states no raised-contrast leg is its light leg, as on .NET, and `MediumLight`, `MediumDark`, `DiffersAtMore`, `DiffersAtMedium`, `WithMedium` and `Resolve` are there.
- **A missing record fails where it is read.** `Value<T>()` on a theme that carries no such record throws, naming the record and the theme. `theme.Values.Get<T>()` answers null for a caller that wants to ask.
- **A record is replaced whole.** `With(values: …)` lays a record over the one of its type; `inks with { Paper = … }` is the member-by-member override C# already has. A theme carries one record of each type.
- **A record is data.** Its members are a `ColorToken`, a `VariantColors`, a `TypeStyle`, a `FontFamily`, a `Space`, an `EdgeInsets`, a `ShadowSpec`, a `MotionSpec`, a `Curve`, a number, a flag, a string, an enum, a list of these or a record of these. Never a delegate and never a node. The build refuses a record with a member that has no form on the wire, on the web SDK and on the native one, so a record written for one target works on the other: **EQ3108** reports it where the type is handed to `ThemeValues.Of` or read with `Value<T>()`, and **EQ2020** reports a read the browser could not answer, a record of a package that carries no sources (see [Package Architecture](PackageArchitecture)).
- **How it crosses.** The server writes each record under its type's full name, in the theme's JSON, in the wire a Server Action's result uses, and the browser revives it with the record's own twin on the first read; a second read is the same instance. A read kept as a method group, `Func<BrandInks> read = context.Theme.Value<BrandInks>`, is the same read.
- **A slot's type style crosses whole.** A component slot's `TypeStyle` reaches the browser with its face, its slant, its mono flag and its fluid size.

#### `MaterialColorRoles`

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="eQuantic.UI.Material.MaterialColorRoles" src="src/eQuantic.UI.Material" -->

`eQuantic.UI.Material` publishes the colour roles it derives under Material's own names, from `MaterialTheme.Values`, for the baseline and for a seed: `context.Theme.Value<MaterialColorRoles>().InverseSurface`. It holds `Surface`, `OnSurface`, `SurfaceVariant`, `OnSurfaceVariant`, `Outline`, `OutlineVariant`, `InverseSurface`, `InverseOnSurface`, `SurfaceContainerLow`, `SurfaceContainerHighest`, and `Primary`, `OnPrimary`, `PrimaryContainer` and `OnPrimaryContainer` with the same four for secondary, tertiary and error: the roles the package derives, not Material 3's whole scheme. The baseline's values are Google's published baseline scheme, held by a test. The package carries its sources, so a page that reads a role gets the record's twin and an app that reads none ships nothing of Material.

## The document is the theme's

*Since **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="ColorToken ScrollbarThumb" src="src/eQuantic.UI.Primitives" -->

The theme draws the page around the components as well as the components: its surface, its text,
its face, the selection, the placeholder of every field and the scrollbars. An app writes no CSS for
any of them.

| Slot | What it draws | Default |
| --- | --- | --- |
| `Background`, `TextPrimary` | the document's surface and its text | the theme's own |
| `TextFamily` | the face of every text that names none | null: the platform's own |
| `Selection` | the wash behind selected text, the code editor's included | `FocusRing` at 28% |
| `OnSelection` | the selected text's colour, the code editor's included | null: the text keeps its own |
| `Placeholder` | an empty field's placeholder | `TextMuted` |
| `ScrollbarThumb`, `ScrollbarTrack` | the page's scrollbars, and a table's | `TextMuted` at 55%, `SurfaceSubtle` |

A theme that sets none of them draws with these defaults. The page's own scrollbars stay the
browser's until a theme sets the two scrollbar slots: `scrollbar-color` switches off an app's
`::-webkit-scrollbar` CSS wherever it applies, and the browser's already follow the theme's light or
dark. A brand sets the ones it has an opinion on:

```csharp
public sealed class BrandTheme(IAppTheme inner) : IAppTheme
{
    public FontFamily? TextFamily => new("Atkinson Hyperlegible Next");
    public ColorToken Selection => new(new Color(0x1B, 0x5E, 0x4B, 255));
    public ColorToken? OnSelection => new(Color.White);
    // …the rest delegates to inner
}
```

On the web every page carries the theme's stylesheet (Photon's when the app chose none), and it comes before the app's own CSS, so a rule an app adds with `AddStyles` wins every tie with the SDK's (see
[ServerIntegration](ServerIntegration#htmlshelloptions)). Photon clears its window to `Background`,
sets text in `TextFamily`, and draws a field's placeholder, a table's scrollbars and the code editor's
selection from the same slots.

## Naming a typeface

*Since **0.2.0-preview.51***  <!-- eq:since 0.2.0-preview.51 symbol="string? Family" src="src/eQuantic.UI.Primitives" -->

A theme names the faces it sets text in.

Three properties, because they answer different questions. `TypeStyle.Family` is per ROLE, so a
theme can set headings in one face and body in another. `IAppTheme.TextFamily` is the face of every
text whose role names none, and the document's face on the web. `IAppTheme.MonoFamily` is the CODE
face, and it has to be separate: `Mono` is a per-NODE property — a branch name is monospaced and the
word beside it is not, both `TypeRole.Caption` — so a role can never tell you which text wanted the
other face.

```csharp
public sealed class BrandTheme(IAppTheme inner) : IAppTheme
{
    public FontFamily? TextFamily => new("IBM Plex Sans");
    public FontFamily? MonoFamily => new("JetBrains Mono");
    public TypeStyle Type(TypeRole role) => role is TypeRole.Display or TypeRole.Heading
        ? inner.Type(role) with { Family = new("Newsreader") }
        : inner.Type(role);
    // …the rest delegates to inner
}
```

A `Text` may also name one for itself, and specificity wins the way it does everywhere else here: a
style that NAMES a family keeps it, and an unnamed style takes the theme's face, the code face when it
is monospaced and the text face otherwise. A field's text takes it the same way.

```csharp
Text("git log", TypeRole.Caption, mono: true)                     // takes MonoFamily
Text("git log", TypeRole.Caption, styleOverride: style with { Family = new("Fira Code"), Mono = true })
```

### A face that is not there is REPORTED

Every text engine substitutes for an unknown family rather than refusing — CoreText, DirectWrite and
Android all do — so a brand face the machine lacks would otherwise be a silent difference between the
design and the running app. Photon names it on the line the frame summary already uses, on all four
shells:

```
[photon] screenshot: out.png — FACE NOT FOUND: IBM Plex Sans
```

The web needs no report and gets none: the lowering quotes the named face in front of the stack the
page would have used anyway, so an unavailable family lands on the document's own font rather than on
the browser's guess. Naming what to fall back TO is the one thing CSS does better here.

**A face the machine does not have is shipped by the app,** with its files: see
[Shipping a typeface](#shipping-a-typeface). A family named with no files resolves only if it is
installed.

### What a family may be spelled with

A family name is the only free-form text in the style pipeline, and it lands inside a `<style>`
element and inside JSON in a `<script>` element. Quoting is not a defence there — neither a CSS
string nor a JSON string neutralises `</style>` or `</script>` for the HTML parser — so a family is
CHECKED rather than escaped: Unicode letters and digits, space, and `-`, `_`, `.`, `+`. A CJK or
Cyrillic family passes; anything that means something to CSS, JSON or HTML does not, and a rejected
name is reported as a face this run asked for and did not get rather than dropped in silence.

## Shipping a typeface

*Since **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="record FontFamily(" src="src/eQuantic.UI.Primitives" -->

A face the machine does not have is shipped by the app. Put its files in `Assets/`, as `.ttf` or
`.otf` (the OpenType file every target reads), and name the family in the theme:

```csharp
public sealed class BrandTheme(IAppTheme inner) : IAppTheme
{
    public FontFamily? TextFamily => Fonts.AtkinsonHyperlegibleNext;
    // …the rest delegates to inner
}
```

Nothing else is declared. The SDK embeds every font file under `Assets` in the app's assembly, reads
each one's family, weights and italic from the file itself, and writes `Fonts`, a class with one
member per family. A variable font sets every weight on its axis. A file the SDK cannot read stops
the build with EQ4005 (a collection, a web font, a file that is not a font), and two files that claim
the same face of a family stop it with EQ4006.

Naming the family is what ships it, on every target:

- **Web:** the server serves each file at a URL addressed by its content, cached as immutable, and
  declares it with an `@font-face` rule in the theme's stylesheet. The text face's upright files are
  preloaded, and every other face loads when text first uses it. The families of the app's `Fonts`
  are declared too, so a page can name one at a call site.
- **Photon:** each shell registers the files with its own text engine the first time text asks for
  the family (CoreText on Apple, DirectWrite on Windows, the platform's typefaces on Android), read
  from the app's assembly. Nothing is added to the app's bundle. Text is set in the file of its weight
  and slant, or the file a browser would choose when the family ships none at that weight. On Apple and
  on Windows, a variable file is set at the weight on its axis.

A library that ships a theme declares its faces itself, with the files embedded in its own assembly
under the resource names it gives them:

```csharp
public static FontFamily Roboto { get; } = new("Roboto",
    new FontFile("Acme.Theme", "Fonts/Roboto-Variable.ttf", 100, 900),
    new FontFile("Acme.Theme", "Fonts/Roboto-Italic-Variable.ttf", 100, 900, Italic: true));
```

A family a page names at a call site loads wherever it comes from, built by hand or read from a library's
catalog: the server declares it in the head of a page it renders, and the runtime declares it the first
time a page the browser builds sets text in it. The web serves a face the theme names, or one an eQuantic
build embedded, a font file under the `Assets` of the app or of a library it references, on every instance
of the app alike: a family over a font a library embedded another way falls back on the web, and the
server's log says why. A face outside the theme's stylesheet is served at its identity, the library and
the resource with the hash of its bytes beside them, and any instance answers it by loading the library by
its name, as Photon reads it: a library the app names only as text, in an app published as a single file,
is served like any other. A face that fails to load in the browser takes its family back whole, as on
Photon.

### A variable face on Android

*Since **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="SetFontVariationSettings" src="src/eQuantic.UI.Native.Shell.Android" -->

On Android too, a variable file is set at the weight on its axis, so a SemiBold heading in a shipped variable
face is drawn at 600 there, as on Apple, on Windows and on the web.

### A face from Google Fonts

A family from Google Fonts is declared in C#, anywhere in the app, and named in the theme as one under
`Assets` is:

```csharp
[assembly: GoogleFont("Inter", FontWeight.Regular, FontWeight.Bold, Italic = true)]
```

The build fetches the file of each weight, and of each weight's italic when `Italic` is set, before the
app compiles. It keeps the files under `obj`, out of the source tree, and embeds them in the app's
assembly, so `Fonts.Inter` is in the catalog and every target loads the family from the app. No page asks
Google for anything. A family, a weight or an italic Google does not have stops the build with EQ4008.
The family and the weights are written out in the attribute, because the build reads it before the app
compiles (EQ4007).

The first build that fetches a file pins it in `fonts.lock.json`, beside the project, by its URL and the
hash of its bytes. Commit it, as you commit `packages.lock.json`: every build after it sets the text in the
same bytes, and a rebuild fetches nothing. When Google changes a pinned file, stops serving it, or has
replaced a family a cut is being added to, the build stops with EQ4009 instead of changing the app's
text. To take Google's current files, take the family out of `fonts.lock.json` and build again, and commit
the new pins.

`FontWeight` names the nine weights, from `Thin` (100) to `Black` (900), and `GoogleFont` takes any of them.
