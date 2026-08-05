# eQuantic.UI Documentation Wiki

Welcome to the official wiki for **eQuantic.UI**, a C# framework for ultra-fast interface development: components are written once in C# and realized as **DOM + CSS on the web** (via TypeScript compilation and Intelligent Reconciliation) and as **GPU pixels on native** (via the proprietary Photon engine — Metal/Vulkan, no WebView, no Skia).

## 📌 Navigation

### 📱 Native & Write-Once (Track N)

- [Write-Once Components](WriteOnceComponents) - THE architecture (since the 2026-07-31 legacy excision): 28 components, one vocabulary, two realizers.
- [Photon Engine](Photon) - The native GPU engine: normative SDF core, real text/icons (CoreText/CoreGraphics), the macOS window shell, 17/17 Metal parity.
- [Design System](DesignSystem) - Typed tokens, the ATOMIC style engine (styling without CSS), IAppTheme/Material 3 theming, density and the dense type rungs.
- [Code Editor](CodeEditor) - The editor MODEL an IDE is built on: line documents, incremental highlighting for six languages, undo that thinks in words, and the controller behind every editing command.

### 🏗️ Architecture & Concepts

- [Architecture Overview](Architecture) - DDD, CQRS, and the Clean Architecture philosophy in the UI.
- [Package Architecture](PackageArchitecture) - Self-contained package design and artifact management.
- [Components](Components) - ⚠️ LEGACY page (the old web library was excised) — see [Write-Once Components](WriteOnceComponents).
- [Styling](Styling) - ⚠️ LEGACY page — styling is now CSS-free typed C# (see [DesignSystem](DesignSystem)).

### ⚙️ Compilation Engine

- [Compiler (CSharpToJs)](Compiler) - How we convert C# into performant TypeScript.
- [Compile-Time Evaluation](CompileTimeEvaluation) - Zero-overhead abstractions with symbolic compilation.
- [Supported C# Features](SupportedFeatures) - Detailed matrix of supported language features and APIs.
- [External Type Resolution](ExternalTypeResolution) - How the compiler resolves classes defined in external files.
- [Compiler Evolution](CompilerEvolution) - The history of changes and improvements in code generation.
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
- [Charts](Charts) - Chart.js and ApexCharts integration.
- [Icons](Icons) - Lucide, Tabler, Heroicons, and more.
- [Tailwind Updates](TailwindUpdates) - Theme package enhancements and dark mode.

### 🚀 Development Guide

- [Debugging & Development Tools](Debug) - Professional debugging with logger and error overlay.
- [Project Roadmap](Roadmap) - What has been achieved and what's next.

---

> [!TIP]
> This documentation is updated as the project evolves. If you find any inconsistencies, feel free to report them.
