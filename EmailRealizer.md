# Email Rendering (Track M)

> 🌐 This page in: **English** · [Português](EmailRealizer-pt-BR) · [Español](EmailRealizer-es) · [Français](EmailRealizer-fr) · [Deutsch](EmailRealizer-de)

*Since **0.2.0-preview.45***  <!-- eq:since 0.2.0-preview.45 symbol="public static class EmailRealizer" -->

> **Status: the core SHIPPED in 0.2.0-preview.45** (merged 2026-08-25). `EmailRealizer`
> and `EmailRenderer` exist in `eQuantic.UI.Email` with the vocabulary below. Still ahead: the
> real-client matrix (a generated sample against Gmail/Outlook/Apple Mail) and HTML pins once the
> output settles.

Write the email in C# with the same components a page is written with, and get back HTML an email
client will actually render.

## Why this fits the architecture rather than fighting it

A component here is a `VisualNode` tree that knows nothing about its target. The web realizer turns
it into DOM and CSS; Photon turns it into GPU paint. **Email is a third realizer**: a target whose
rendering engine happens to be very restrictive, which is architecturally the same shape as a target
with no DOM at all.

Nothing about the authoring layer changes. The same `Column`, `Text`, `Image` and theme tokens, the
same `Build(context)`.

## What already exists

Two pieces are in the tree today, verified by reading them:

- **`WebRealizer.Lower(node, theme, typeScale, styles: null)`**: without a style sink, styles stay
  **inline** on the element instead of becoming deduplicated atomic classes. Inline style is email's
  hardest constraint, and this path already produces it.
- **`HtmlRenderer.RenderNode(...)`** turns the lowered tree into an HTML string.

So *"C# component → HTML with inline styles"* is two existing calls. What is missing is everything
about the medium.

## What email actually demands

| Demand | Why | Where the web realizer differs |
|---|---|---|
| Nested `<table>` layout | Outlook on Windows renders with **Word's** engine: no flexbox, no grid | `Row`/`Column` lower to `FlexDirection` |
| Inline `style=""` only | `<style>` blocks and external CSS are stripped or ignored by several clients | Atomic classes + a stylesheet (the sink path) |
| Literal colors | CSS custom properties are not resolved | Tokens emit `var(--eq-color-…, fallback)` |
| Absolute image URLs or CID | `data:` URIs are dropped by Gmail | Assets assume a served origin |
| A constrained width | ~600px is the convention every client tolerates | Pages are fluid |
| No interaction | No JS, no hover in most clients, no scrolling containers | `Pressable`, `ScrollView`, hover states exist |

## Design

A new package, `eQuantic.UI.Email`, depending only on **Primitives** and **Core**, never on
`eQuantic.UI.Web`, so the two realizers cannot drift into each other.

```csharp
// Authored exactly like a page.
public sealed class WelcomeEmail(string name) : StatelessComponent
{
    public override VisualNode Build(ComponentContext context) =>
        Column(gap: Space.S4, children: [
            Image(Assets.Logo, width: 132, height: 26),
            Text($"Welcome, {name}", TypeRole.Heading),
            // The bulletproof button: a Link around a painted Box. A Button is a Pressable,
            // which no email can realize.
            Link("https://…", Box(new BoxStyle
            {
                Background = context.Theme.Colors(Variant.Primary).Base,
                Padding = EdgeInsets.Symmetric(Space.S4, Space.S2),
            }, Text("Confirm your address", TypeRole.Label, context.Theme.Colors(Variant.Primary).OnBase))),
        ]);
}

// Rendered where it is sent.
EmailMessage message = EmailRenderer.Render(new WelcomeEmail("Edgar"), theme);
// message.Html          table-lowered, fully inline
// message.PlainText     generated from the SAME tree, not written twice
```

`EmailMessage` carries both parts because a multipart message needs both, and generating the text
alternative from the tree is the only way it stays in step with the HTML.

A message names its language. Pass its culture,
`EmailRenderer.Render(new WelcomeEmail("Edgar"), theme, culture: CultureInfo.GetCultureInfo("pt-BR"))`,
and the document says `<html lang="pt-BR">`, which screen readers and the clients that hyphenate or
translate read. The tree is rendered in that culture, so a number, a date or a localized text a
component writes in `Build` is in the same language, while the markup is the same in every culture.
With no culture the message says English, as it always has (*Since 0.2.0-preview.64*).

## Slices

**M0: measure before building.** *Done, and it changed the plan.* Besides the two expected
findings (flex layout, `light-dark()` colors), a third the plan did not have: **typography lives in
`eq-type-*` classes**, and an email has no stylesheet, so every text rendered at one size. M2 grew
to inline the theme's ramp onto every text. The remaining half of M0 is human: the generated sample
against real mailboxes.

**M1: table lowering.** *Done.* `Box`, `Row`, `Column` and `Gap` become nested `<table>`/`<tr>`/`<td>` with
cell padding and spacer rows. Alignment maps to `align`/`valign`. This is the bulk of the track.

**M2: inline styles and literal theming.** *Done (plus the inlined type ramp).* Reuse the no-sink path; resolve every token to a literal
color and length so nothing depends on custom properties. Density and type scale resolve once, at
render.

**M3: document shell.** *Done.* `EmailDocument`: doctype, `<meta>` set, the 600px container, the invisible
preheader line, and the dark-mode meta clients honour.

**M4: vocabulary fence.** *Done.* Diagnostics naming what an email cannot do: `ScrollView`, `Pressable`,
`Draggable`, hover and focus styling, `position: absolute`. A `Link` becomes `<a>`: around a `Text`
an underlined one, and around a painted `Box` the bulletproof button, an anchor the box's own size
with no underline. A `Button` is a `Pressable`, so it is refused like one. An `Image` without an
absolute URL is an error, not a broken picture in someone's inbox.

**M5: plain-text alternative.** *Done.* Walk the same tree for the `text/plain` part.

## What the review taught the contract

The slice went through five review rounds (32 findings) and the survivors are rules worth stating:

- **A property the medium cannot express is fenced, not approximated**: gradient ink and `MaxLines`
  throw naming the way out, because a solid stand-in is a different ink nobody chose, and showing more
  text than the author bounded is a content divergence.
- **A property the medium expresses differently is honoured**: container padding (a one-cell
  wrapper table), `Cross` and per-child `AlignSelf` (cell alignment), per-corner radii, borders,
  heading elements, `aria-label` from `Link.Label`.
- **`MainAlign` is vacuous here, documented rather than fenced**: an email table sizes to its
  content, so there is no free space to distribute, so every value renders identically, which is
  faithful.
- **A broken component fails the SEND.** Components expand via `Build`, not the web's
  `BuildContained`: a describe-box is right on a live page a developer is watching and wrong in a
  message about to reach a reader's inbox dressed as content.
  Since 0.2.0-preview.55 a cycle fails it the same way: the walk shares the seam's depth count
  through `ComponentBoundary.Enter`, and past the bound it throws `InvalidOperationException`
  instead of containing. Before, a component that built itself was a `StackOverflowException`,
  which nothing can catch, and the sending process died without reporting anything.
- **Addresses are parsed, not prefix-checked**; attribute values are attribute-encoded; a `Link`
  around linked runs refuses to nest anchors, naming the choice.

## Fences

- **No `<style>` block, ever**, even where a client supports it. One rule beats a matrix of
  exceptions.
- **No interactivity.** An email is a printed page that happens to have links.
- **No client-specific hacks in components.** Anything Outlook needs lives in the realizer, never in
  something an author writes.
- **Attachments and delivery are not ours.** The output is HTML plus text; sending is the app's job
  (MailKit, SES, whatever it already uses).

### An image is sized in pixels

*Since **0.3.0-preview.4***  <!-- eq:since 0.3.0-preview.4 symbol="private static (float Width, float Height) EmailBox" src="src/eQuantic.UI.Email" -->

An email writes an image's `width` and `height` in pixels, as attributes and as inline style. A side the image
leaves out is derived from the other and its aspect, rounded to a whole pixel, and `ImageFit.Contain` still
leaves the height to the client.

```csharp
var logo = new ImageSource("https://example.com/logo.png", 264, 70);
Image(logo, width: 132, label: "Example")   // width="132" height="35"
```

An image whose width or height is `SizeValue.Fill` or `SizeValue.WindowMinus` is refused with a
`NotSupportedException`: give it a width in dp.

## How it is tested

The same two nets the rest of the framework uses:

- **HTML pins**, regenerated on purpose like the transpiled fixtures, so a layout change is visible
  as a diff rather than a surprise.
- **A client matrix as conformance**, run against real clients and recorded: the browser-is-the-
  arbiter rule applies here even harder, because email clients are further from a spec than browsers
  are.
