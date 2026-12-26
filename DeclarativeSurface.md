# The Declarative Surface (authoring without `new`)

> 🌐 This page in: **English** · [Português](DeclarativeSurface-pt-BR) · [Español](DeclarativeSurface-es) · [Français](DeclarativeSurface-fr) · [Deutsch](DeclarativeSurface-de)

A screen is plain C# expressions: no markup language, no builder ceremony, and no `new`:

```csharp
public override VisualNode Build(ComponentContext context) =>
    Column(gap: Space.S4, children: [
        Text($"Count: {_count}", TypeRole.Display, context.Theme.TextPrimary),
        Row(gap: Space.S3, children: [
            Button("Up", onPressed: () => SetState(() => _count++)),
            Button("Reset", Variant.Outline, onPressed: () => SetState(() => _count = 0)),
        ]),
    ]);
```

Every name there is a **factory method** named exactly like the type it returns. There is no import
to write: the SDK puts the framework's surface in scope in every file of your project, and your own
components join it automatically (see below).

Because styles are typed values rather than CSS strings, the compiler checks the whole
interface, layout and styling included, and the same class renders on the web and natively
through [Photon](Photon).

## The contract

- A factory is **named exactly like its type**. `Column`, `Text`, `Button`.
- It **mirrors a constructor parameter for parameter** (same names, same order, same defaults), so
  named arguments carry between `new X(…)` and `X(…)` unchanged.
- After the mirrored parameters, a factory may take an optional **semantic tail**: parameters that
  each match a public *init-only* property of the node (same name, same type) and are applied via
  an object initializer. This is how a declarative screen states what constructors deliberately do
  not carry: `Slider(value, onChanged, min:, max:, step:, label:)` and `LiveRegion(child, urgency:, label:)`.
- A knob is moving out of the tail into the **constructor**, which the factory then mirrors (#2122): `TextEntry(value, onChanged, label:, placeholder:, disabled:, obscure:, description:, invalid:, onSubmit:, onFocusChanged:, kind:, formatter:, role:, autofocus:, selectOnFocus:, lines:)` takes every knob of a text field this way, and `Pressable(child, onPressed, label:, selected:, disabled:, expanded:, role:, canRequestFocus:, mixed:, treePlace:)` and `Link(destination, child, label:, current:, opensBeside:, keepsPosition:)` every knob of theirs. An initializer that sets one no longer compiles.
- Container nodes take a final trailing **`children`** parameter, written as a collection expression.
- There are **no overloads**. The surface transpiles to a JavaScript twin, and JS methods cannot
  overload, so each type has ONE canonical factory.

### Every factory takes a key

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="string? key = null, VisualNode[]? children = null" src="src/eQuantic.UI.Components" -->

A node's key is its identity among its siblings, and every factory takes it as its last tail, before a container's
`children`: the SDK's, and the ones the generator writes for your own components. A list keyed by what it shows keeps
each item's element when a rebuild inserts, removes or reorders its items, on the web and on Photon, with the focus,
the scroll and the state the element held.

```csharp
Column(children: [.. orders.Select(order =>
    Pressable(Text(order.Title), () => Open(order), label: order.Title, key: order.Id))])
```

Unkeyed, each element stays at its place and takes the item now there. A component whose constructor takes a `key`
of its own keeps it as the one its factory mirrors. (#2500)

### Layout is parameters, not an initializer

*Since **0.2.0-preview.13***  <!-- eq:since 0.2.0-preview.13 symbol="public Row(float gap = 0, MainAlign main" -->

```csharp
Row(gap: Space.S3, main: MainAlign.SpaceBetween, cross: CrossAlign.Start, children: [ … ])
Column(gap: Space.S2, wrap: true, runGap: Space.S4, children: [ … ])
Text("42", TypeRole.Display, align: TextAlignment.Center, tabular: true)
```

### Semantics are parameters too

*Since **0.2.0-preview.45***  <!-- eq:since 0.2.0-preview.45 symbol="bool? selected = null, bool disabled = false" -->

An icon-only button VoiceOver can name, a nav item that STATES it is selected, the link to the
page the reader is on, all reachable without leaving the factory form:

```csharp
Pressable(Icon(Icons.Search), onPressed: Search, label: "Search", selected: true)
Link("/inbox", Icon(Icons.Mail), label: "Inbox", current: true)
TextEntry(_password, OnPassword, label: "Password", obscure: true)
```

#### A press that leaves the focus where it was

*Since **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="PressableRole role = PressableRole.Button, bool canRequestFocus = true" src="src/eQuantic.UI.Components" -->

A control pressed while the keyboard stays where it is, a formatting toolbar's button beside the text
it formats or a row of suggestions under a field, says so with `canRequestFocus: false`: the press
runs, and the focus stays where it was.

```csharp
Pressable(Icon(Icons.Check), onPressed: Apply, label: "Apply", canRequestFocus: false)
```

### Layout is parameters too

*Since **0.2.0-preview.46***  <!-- eq:since 0.2.0-preview.46 symbol="SizeValue width = default, SizeValue height = default," src="src/eQuantic.UI.Components" -->

A container that fills its parent (the most common layout there is) needs no `new` either:
`Column`, `Row`, `Grid`, `Stack`, `ScrollView` and `ListView` take `width` and `height` before
`children` (a `SizeValue`; leaving them out is Hug, exactly what an initializer without them means),
and `Pressable` takes its composite `role`.

```csharp
Row(gap: Space.S2, width: SizeValue.Fill, children: [ … ])
Column(height: SizeValue.Fill, children: [ ScrollView(list, height: SizeValue.Fill) ])
Pressable(Text("Overview"), Select, selected: true, role: PressableRole.Radio)
```

### And the settings controls

*Since **0.2.0-preview.46***  <!-- eq:since 0.2.0-preview.46 symbol="new Switch(on, onChanged) { Label = label, Disabled = disabled }" src="src/eQuantic.UI.Components" -->

Three more, by the same rule. A `Switch` announces itself and goes inert while a batch applies; a
`Checkbox` goes inert too; and `SegmentedControl` has a factory of its own, so a tab strip is written
without `new`.

```csharp
Switch(on: item.Enabled, onChanged: Toggle, label: item.Name, disabled: applying)
Checkbox(includeSystem, onChanged: Flip, title: "Include system files", disabled: scanning)
SegmentedControl(["Apps", "Login items"], selected, onChanged: Pick, stretch: false)
```

A list of switches with no names is a list of identical controls to assistive technology, which is
why `label` is the first of them.

### A link needs somewhere to arrive

*Since **0.2.0-preview.46***  <!-- eq:since 0.2.0-preview.46 symbol="public string? Bookmark" src="src/eQuantic.UI.Primitives" -->

`Bookmark` names a place in a screen that a link can reach: `Link("#features", …)` arrives at the
node that says `Bookmark = "features"`.

```csharp
new Box(SectionStyle, Column(children: [ … ])) { Bookmark = "features" }
```

It is deliberately **not** `Key`, and the confusion cost a site its whole landing nav plus the "On
this page" rail of its docs: a Key is reconciler identity, unique among SIBLINGS only, and in a list
it is typically "1", "2", "3", and projecting that onto a screen-wide name collides on the first
repeated list. A node can carry both.

Nothing validates the value beyond emptiness, on purpose: bookmarks are frequently GENERATED (a docs
rail slugs the headings it finds), and refusing a duplicate at build time would fail a page because
the source it renders grew a repeated heading.

On the web it becomes the element's `id`, and the realizer gives it **room to land**: a browser
scrolls a target to the very top, so under a sticky header it would arrive hidden. The offset is
measured from the sticky the app already declared, never a number repeated in the page: one site has
a 60dp nav on its landing and a 56dp topbar in its docs and states neither. On Photon it is inert
today: a bookmark is somewhere to scroll to, and programmatic scrolling is still ahead.

### What else is a parameter, and what is not

`Stack` takes two knobs before `children`, so its children is named, `Stack(Alignment.Center,
children: [ … ])`, as every other container's is.

`Row` and `Column` take `main`, `cross`, `wrap`, `runGap` and `padding`; `Text` takes `align`,
`mono`, `tabular` and `styleOverride`. They are parameters, not init-only properties, because
setting a property takes an object initializer, which means `new`, and `new` is exactly what this
surface removes: a row that centres its content stays in the surface.

Width, height, background and corner radius are deliberately **not** parameters on a flex: a flex
carrying those is a `Box` wrapping a flex, and the properties already say so.

`styleOverride` on `Text` is the way out of a closed type scale. The rungs are the right default and
a design that reaches past them everywhere has stopped having a scale, but a closed scale with no
way out gets worked around by nesting a raw `HtmlElement`, which is worse, because it only works on
one target.

`children` is trailing (the container contract), so the knobs sit between it and `gap`, and a call
that passes `gap` by position names its children: `Column(Space.S3, children: [ … ])`.

Rarer `init` properties keep the constructor + initializer form; the factories are sugar over the
same types, never a second API:

```csharp
Box(new BoxStyle { Padding = EdgeInsets.All(Space.S4), Background = theme.Surface },
    Text("Still the same Box", TypeRole.BodyM))
```

Value records (`GridTrack`, `DialogAction`, `NavItem`) deliberately have **no** factories: they are
data, and target-typed `new(…)` already reads well.

## Your own components join it

Define a component; the build generates its factory. Nothing to register, nothing to import:

```csharp
// Components/StatTile.cs
public sealed class StatTile : StatelessComponent
{
    public StatTile(string label, string value) { Label = label; Value = value; }
    public string Label { get; init; }
    public string Value { get; init; }
    public override VisualNode Build(ComponentContext context) => /* … */;
}
```

```csharp
// Pages/HomePage.cs, no using, no new
Row(gap: Space.S3, children: [
    StatTile("Count", $"{_count}"),
    StatTile("Doubled", $"{_count * 2}"),
])
```

A source generator reads the compilation, finds the components, and writes a static `AppUI` class
plus the `global using static` that puts it in scope. It stays in step with your components because
it is generated from them.

**Pages get no factory.** A `[Page]` is reached by its route, never composed by hand.

### A referenced project's components join it too

*Since **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="_EQuanticFactoryReferences" src="src/eQuantic.UI.Sdk" -->

```csharp
// SharedLibrary.Web/Pages/HomePage.cs: Wordmark is declared in the class library it references
Column(gap: Space.S4, children: [
    Wordmark(),
    Text(Strings.Title, TypeRole.Heading),
])
```

A component declared in a class library the app references with a `ProjectReference` gets its factory
like one of the app's own, with no setting and no attribute. The build already knows which references
came from projects (the ones it compiles from source for the browser), and hands that set to the
generator, which reads their public components with the same rules. A component that came from a
package gets none: the browser has no module of it to build. When the app and a library both declare a
component of one name, the app's keeps the factory, and EQ3102 names the other. The surface stays in
your app's namespace.

### In a Photon app too

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="_EqFactoryReferences" src="src/eQuantic.UI.Sdk.Native" -->

```csharp
// Screens/HomeScreen.cs of a Photon app: the StatTile above, no using, no new
Row(gap: Space.S3, children: [
    StatTile("Count", $"{_count}"),
    StatTile("Doubled", $"{_count * 2}"),
])
```

An app built with `eQuantic.UI.Sdk.Native` gets its factories by the same rules: its own components, and the public
ones of the projects it references. So a file that a web app and a Photon app both compile reads the same in each.
A `[FormModel]` class gets its form there too, as [Forms](Forms) says. The switch below leaves the factories out,
and the forms stay.

### A `required` member is set with `new`

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="AFactoryCanCall" src="src/Shared" -->

```csharp
public sealed class Invoice : StatelessComponent
{
    public required string Number { get; init; }
    public override VisualNode Build(ComponentContext context) => Text(Number);
}

public static class Orders
{
    public static VisualNode First() => new Invoice { Number = "2026-041" };
}
```

A component with a `required` member gets no factory, in a web app or a Photon one: the factory takes the constructor's
parameters, and this member is the caller's to set, in the initializer. Make the member a constructor parameter to have
the factory, or have [the constructor the factory mirrors](#which-constructor-is-mirrored) set it and say so with
`[SetsRequiredMembers]`.

A constructor that takes a `ref` or an `out` leaves its component without a factory too, and such a component is also
composed with `new`.

### Which constructor is mirrored

The **widest**, the same rule the transpiler applies when it collapses constructor overloads, so
the factory and the emitted constructor never disagree. When the widest is not the one you want
offered, elect another:

```csharp
public sealed class Badge : StatelessComponent
{
    [UiFactory]
    public Badge(string label) { … }              // ← this one gets the factory
    public Badge(string label, int count, bool dot) { … }
}
```

### Diagnostics

| Code | Severity | Meaning |
|---|---|---|
| `EQ3101` | Error | Two constructors of one component are marked `[UiFactory]`. An election needs a single winner. |
| `EQ3102` | Warning | Two components share a name, so only one can own that factory. Rename one, or build the other with `new`. |

### Turning it off

```xml
<PropertyGroup>
  <EqGenerateFactorySurface>false</EqGenerateFactorySurface>
</PropertyGroup>
```

Your components then compose with `new`, exactly as before.

## The one sharp edge: a factory shadows its type

A method named like a type **shadows that type** in any file where the surface is in scope. It bites
only on types that arrive through a `using`, which means the framework's, not yours:

```csharp
Spacer.Fixed(34)   // ✗ CS0119: `Spacer` binds to the factory method
Panel.Empty("x")   // ✓ your own type, declared in your own namespace, wins
```

C# resolves names declared in the **current namespace** ahead of `using static` imports, so your own
components are never shadowed by their own factories, and you never need the workaround below.

That holds in the component's own namespace. From another one, where a file brings the component in
with a `using` at its top, the factory and the type arrive at one level and C# would take the method,
making `ProductEditor.Toggled(true)` CS0119 there. So the generator writes a `global using` alias for
each of your components that declares a static member, which outranks both, and the factory still
answers a call of the name. It writes none for a component named like a type a file of yours imports
from elsewhere (`Timer`, beside `System.Threading`), where the alias would change what that file means.

The framework's own statics that sit behind a factory name get a factory under a name of their own:

| Instead of | Write |
|---|---|
| `Spacer.Fixed(34)` | `Gap(34)` |
| `Badge.AsDot(variant)` | `DotBadge(variant)` |

A conformance test walks every factory, looks for statics on the type it shadows, and fails naming
them until each has a named factory, so a third one cannot appear unnoticed.

### A pack glyph, through the same `Icon`

*Since **0.2.0-preview.57***  <!-- eq:since 0.2.0-preview.57 symbol="static Icon Icon(IconGlyph glyph" -->

A pack glyph needs no factory of its own: `Icon` has **one** constructor, taking the `IconGlyph` an
icon package hands out, and the framework's curated `Icons` enum converts to an `IconGlyph`, so the
mirrored `Icon(...)` draws both: see [Icons](Icons#pack-glyphs-write-once).

```csharp
using eQuantic.UI.MaterialSymbols;

Icon(MaterialSymbolsIcons.PlayArrowRounded)       // any icon package's catalog
Icon(Icons.Check)                                  // the curated set
```

## How it reaches the browser

The generated surface is written to disk (`EmitCompilerGeneratedFiles`) because **eqc reads files,
not the C# compilation**: a factory your page calls has to be part of what the transpiler sees, or
the call resolves to nothing and the emitted JavaScript degrades silently. It is then transpiled
into modules as a class that holds no state is, one function for each factory, so `AppUI$statTile(…)`
exists in the bundle beside `UI$column(…)`, and a page imports the factories it calls and no other.

> **A generator's leftovers go with it.** The compiler removes no generated file, so a component you
> delete, or a generator you rename or remove, would leave its last output behind for eqc to read:
> a phantom type, or a second copy of a live one. The SDK removes them itself: after a compile that
> runs, a generated file that compile did not write is deleted, and the build log names it. No
> `dotnet clean` is needed.

## See also

- [Write-Once Components](WriteOnceComponents): the architecture the surface sits on
- [Components](Components): the catalog every factory corresponds to
- [Design System](DesignSystem): the typed tokens the arguments are made of
