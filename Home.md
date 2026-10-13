# eQuantic.UI Documentation Wiki

> 🌐 This page in: **English** · [Português](Home-pt-BR) · [Español](Home-es) · [Français](Home-fr) · [Deutsch](Home-de)

Welcome to the official wiki for **eQuantic.UI**, a C# framework for ultra-fast interface development: components are written once in C# and realized as **DOM + CSS on the web** (via TypeScript compilation and Intelligent Reconciliation) and as **GPU pixels on native** (via the proprietary Photon engine: Metal/Vulkan, no WebView, no Skia).

## Try it first

**[ui.equantic.tech/playground](https://ui.equantic.tech/playground)**: write a component in C#,
press Run, and watch it render. It is not a simulation: the same `eqc` your build uses compiles the
snippet server-side and the result mounts in the page, so what you see is what the framework
actually does. Nothing to install.

The rest of the site is at **[ui.equantic.tech](https://ui.equantic.tech)**, and it is itself an
eQuantic.UI app consuming the published packages, a standing proof that a consumer's build works
from nothing but nuget.org.

## Reading the version marks

A feature carries the release it shipped in: *Since **0.2.0-preview.7*** under a heading, or a
**Since** column when a table's rows have different ages. If a section has no mark, it predates the
marks rather than predating the feature.

These are derived from git, never written from memory:

```bash
c=$(git log --diff-filter=A --format=%h -- path/to/File.cs | tail -1)   # the commit that added it
git tag --contains $c --sort=v:refname | head -1                        # the first release with it
```

Each mark is written **twice**, and that is deliberate. The italic line is for whoever reads this on
GitHub; the HTML comment beside it is the same fact in a shape a machine can filter on, and it is
invisible here:

```markdown
*Since **0.2.0-preview.20***  <!-- eq:since 0.2.0-preview.20 symbol="class InView" src="src/eQuantic.UI.Primitives" -->
```

`symbol` is what the version was derived FROM, so the next person can re-run the two commands above
against the same thing rather than trusting the number. `src` narrows the search when the name is
not unique, and `note` replaces `symbol` when no single symbol pins the answer.

Where the mark sits is what it covers:

- **Under a heading**, it covers that section, down to the next heading of the same or higher level.
- **Before any heading**, it covers the whole page, which is how a page that did not exist in an
  older release says so. `Storage`, `Analytics`, `Markdown` and `Mermaid` do that today.

The site reads these; a test fails the build when the comment and the italic line disagree. Marks
written inside a sentence or in a table cell are prose only, and nothing filters on them yet.

## 📌 Navigation

### 🏁 Start Here

- [Getting Started](GettingStarted) - Three commands and no Node: install the template, create an app, run it. What the template gives you, and where to point a preview feed.

### 🏗️ Architecture & Concepts

- [Architecture Overview](Architecture) - The map: one vocabulary, two kinds of target, the layers and the two pipelines, Server Actions, routing, and where to read next.
- [Write-Once Components](WriteOnceComponents) - THE architecture: one vocabulary, two realizers, the same class on web and native.
- [Declarative Surface](DeclarativeSurface) - Authoring without `new`: the factory surface, your own components joining it automatically, `[UiFactory]`, and the one sharp edge.
- [Package Architecture](PackageArchitecture) - Self-contained package design and artifact management.
- [Components](Components) - The component catalog: actions, surfaces, navigation, overlays, the recycling ListView, the Spreadsheet grid.
- [Styling](Styling) - Typed C# styling: one engine, atomic CSS on the web, GPU paint on native, plus the low-level HTML escape hatch.
- [Localization](Localization) - Multi-language the .NET way: the shipped seams (SdkStrings, the Photon culture hand) and the Track L design.
- [Analytics & GTM](Analytics) - Analytics as a capability the app takes by constructor, with Google Tag Manager as one installer rather than the interface.
- [Architecture, measured](https://github.com/eQuantic/equantic-ui/blob/main/docs/README.md) - The repository's `docs/` index: the architecture audit, the Flutter parity audit, the plans in flight.

### 📱 Write-once features

- [Photon Engine](Photon) - The native GPU engine: normative SDF core, real text and icons on each platform (CoreText, DirectWrite, the Android text layout), Metal + Vulkan backends, the macOS/iOS/Android/Windows shells.
- [Design System](DesignSystem) - Typed tokens, the ATOMIC style engine (styling without CSS), IAppTheme/Material 3 theming, density and the dense type rungs.
- [Capabilities](Capabilities) - Camera, location, photos, biometrics, network: services taken by constructor, realized per host, and null where the host has none.
- [Storage](Storage) - One signature over each platform's own store (localStorage, NSUserDefaults, SharedPreferences) and why secrets are a separate type the browser cannot provide.
- [Forms](Forms) - A form is a MODEL, not a control: values, flags, rules, errors and the one in-flight submit live in Primitives, so the same C# runs on the server, in the browser twin and in a native window.
- [Code Editor](CodeEditor) - The editor MODEL an IDE is built on: line documents, incremental highlighting for five languages and any an app registers, undo that merges a run of typing, and the controller behind every editing command.
- [Markdown](Markdown) - Markdown rendered as the design system: one parser on every side (SSR, Photon, browser twin), themed by the app's own IAppTheme.
- [Mermaid](Mermaid) - Flowcharts and sequence diagrams drawn by the design system itself, with no mermaid.js; ```mermaid fences in Markdown render natively.

### ⚙️ Compilation Engine

- [Compiler (CSharpToJs)](Compiler) - How we convert C# into performant TypeScript.
- [Supported C# Features](SupportedFeatures) - Detailed matrix of supported language features and APIs.
- [External Type Resolution](ExternalTypeResolution) - How the compiler resolves classes defined in external files.
- [Build Flow](BuildFlow) - How the compilation pipeline works with zero external dependencies.

### ⚡ Runtime & Performance

- [Runtime (TypeScript)](Runtime) - Details on the reconciler, state management, and component lifecycle.
- [Performance & Optimization](Performance) - Keyed Diffing, WeakMap Listener tracking, and other optimizations.

### 🔌 Server & Integration

- [Server Integration](ServerIntegration) - `AddUI()`, `UIOptions`, middleware, SSR, and SEO configuration.
- [Asset Management](Assets) - `IRequireAssets`, `IComponentAssetProvider<T>`, and automatic asset injection.
- [BunPackage](BunPackage) - Declare npm packages directly in `.csproj` (zero `package.json`).
- [Security & Server Actions](Security) - Authorization, payload validation, and server action protection.

### 🎨 Ecosystem

- [Image Optimization](Image) - Next.js-style server-side image optimization (resize, WebP, caching).
- [Charts](Charts) - `BarChart` and the chart layer, written once and drawn on every target.
- [Icons](Icons) - Lucide, Tabler, Heroicons, and more.
- [Lottie](Lottie) - `.lottie` and `.json` animations through the dotLottie player component.

### 🚀 Development Guide

- [Debugging & Development Tools](Debug) - Professional debugging with logger and error overlay.
- [Project Roadmap](Roadmap) - What's ahead.

---

> [!TIP]
> This documentation is updated as the project evolves. If you find any inconsistencies, feel free to report them.
