# Upgrading

> 🌐 This page in: English · **[Português](Upgrading-pt-BR)**

What a release CHANGED under you, version by version — the compile errors you will meet and the
one-line answer to each.

Every entry here was met by a real app upgrading, not derived from a changelog. A break that cost
somebody an hour and was never written down costs the next person the same hour.

---

## To 0.2.0-preview.48

**The pre-write-once component model is gone.** This is the largest deletion the project has made,
and the first release where "breaking" means something. If your app is written against the
write-once vocabulary — `StatelessComponent`/`StatefulComponent` from `eQuantic.UI.Primitives`,
`VisualNode`, the factories — **nothing changes for you**. The three samples build untouched.

What was removed, all of it from `eQuantic.UI.Core`:

| Gone | If you used it |
|---|---|
| `StatelessComponent` / `StatefulComponent` built on `HtmlElement`, `ComponentState`, `ComponentState<T>`, `InputComponent<T>` | Move to the write-once model: state and lifecycle live on the COMPONENT, so a separate state class becomes fields plus `OnMount` — see [Architecture](Architecture#server-actions) for the shape |
| `IIconProvider` | There is no provider any more. A `.svg` in `Assets/` becomes a `Vectors.Mark`, and a hand-written glyph is an `IconGlyph` property — see [Icons](Icons#your-own-icons) |
| `SvgElement` | `HtmlElement("svg", …)` on the web, or a `Vectors.Mark` for something that has to work on all three targets |
| `ComponentAttribute` | It marked nothing the compiler read. Delete it |
| `Styling/Colors`, `Styling/Animations`, `Styling/EQ` | CSS values as strings, which the product principle rules out. Use `ColorToken`, `Space`, `TypeRole` and the transition channels — see [Styling](Styling) |

The TypeScript half went with it: 260 lines of `core/component.ts`, and the `ComponentState` export.
A runtime bundle you have vendored by hand needs replacing rather than patching.

Also removed: the three unpackaged template trees under `Templates/content/`. Nobody could scaffold
them (`dotnet new equantic-app` has always used the write-once ones), but they were in the
repository teaching the wrong model to anyone who opened the folder.

**Why now.** The SDK is preview and every consumer is one of our own projects. Doing this after 1.0
would mean carrying two component models and a compiler that reads both, for the sake of code that
nobody outside this repository ever wrote.

### And three renames, because the vocabulary stopped speaking the web's language

These bite an ordinary write-once app, unlike everything above. The rule behind them is one this
project already had and had not finished applying: the abstract layer names what a thing IS, not
what one target calls it.

| Was | Is | Why |
|---|---|---|
| `Sticky` | `Pinned` | "Sticky" is CSS's word for it. A node that stays put while its container scrolls is pinned on every target |
| `ZIndex` (on `Positioned`) | `Layer` | A z-index is a CSS coordinate. What the node declares is which layer it is in |
| `Alt` (on `Image`) | `Label` | "Alt text" is HTML's name for an accessible name. The same string becomes an `accessibilityLabel` on the phones and a semantics label on Photon |

The compiler will not help you here: these are renames, so the old names simply do not resolve.
`Sticky` is the one to grep for first, because a pinned header is the shape almost every app has.

## To 0.2.0-preview.47

**Nothing breaks.** Said plainly because the previous release broke four things and the question is
now reasonable. Everything below is new surface, and existing code compiles unchanged.

The one behaviour that CHANGES without a compile error: a macOS app's `.app` bundle now comes from
`dotnet publish` rather than from the build output, and it lands inside the publish directory. A
script that copied the bundle from `bin/<config>/<tfm>/` after a publish is still copying the
development one — point it at `bin/<config>/<tfm>/<rid>/publish/` instead.

If you turn on `PublishTrimmed` for the first time here, that is now supported and it was not
before: a trimmed Photon app used to open its window and ignore every setting, silently. Trim
warnings are zero on the sample; if you see one from your own code, it is yours.

## To 0.2.0-preview.46

Four things stop compiling. All four have a one-line fix, and none of them is a behaviour change in
your own code.

### An icon is a glyph; a child is a node

`Icons.Heart` no longer converts to a node on its own, so a component that wants a CHILD wants
`Icon(...)` around it:

```csharp
// before
new IconButton(Icons.Heart, onPressed: Like)
new EmptyState(Icons.Search, "Nothing here")
SelectedGlyph = Icons.HeartFilled

// after
IconButton(Icon(Icons.Heart), onPressed: Like)
EmptyState(Icon(Icons.Search), "Nothing here")
SelectedGlyph = Icon(Icons.HeartFilled)
```

The errors are `CS1503` and `CS0029`, and one site reported ten of them.

The conversion was removed rather than fixed because it could not be made to work: an implicit
conversion on a framework type is silently DROPPED when the component crosses to JavaScript — the
twin declared the glyph type and the call site emitted the raw string — so the same source built
one thing on Photon and another on the web. A node is the same node on both.

### The generated factory resolves capabilities itself

A component that takes a capability through its constructor no longer takes it through its factory:
the factory asks the container. So the arity drops, and the error reads as if your own generated
surface lost an overload:

```text
No overload for method 'ThemeToggle' takes 1 arguments
```

```csharp
ThemeToggle(controller)   →   ThemeToggle()
```

This is the point of the change — a site was threading an `IThemeController` through two
constructors to reach one button — but the first error you meet does not say so.

### Server-only types need to say so

The compiler walks further than it used to, so a type that only ever runs on the server and happens
to live in the web project now fails with `EQ2004` on things like `CSharpCompilation.Create`,
`Stopwatch.StartNew` or `LoggerExtensions.LogInformation`. Mark the TYPE:

```csharp
[ServerOnly]
public sealed class PlaygroundCompilation { … }
```

### The Roslyn pin moved to 5.9.0

`eQuantic.UI.Compiler` pins `Microsoft.CodeAnalysis.CSharp` 5.9.0. A project that references
`Microsoft.CodeAnalysis.CSharp.Features` for its own tooling has to move to 5.9.0 in the same
commit, or restore fails with `NU1107` — naming your test project rather than the SDK.

---

## Before that

Earlier releases are not covered here: this page starts where it starts, rather than pretending to
a history nobody recorded at the time.
