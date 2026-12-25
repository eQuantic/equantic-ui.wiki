# Asset Management System

> 🌐 This page in: **English** · [Português](Assets-pt-BR) · [Español](Assets-es) · [Français](Assets-fr) · [Deutsch](Assets-de)

eQuantic.UI provides a declarative asset dependency system that allows components to declare their required scripts and stylesheets. Assets are automatically collected during SSR, deduplicated, and injected into the page's `<head>`.

## Overview

The system solves a common problem: components that depend on external libraries (Prism.js, Chart.js, etc.) need their scripts/CSS loaded, but shouldn't embed `<script>` tags inline in their rendered HTML. Instead, they **declare** dependencies, and the framework handles injection.

```
Component Tree Walk → Collect IRequireAssets → Collect IComponentAssetProvider<T> → Deduplicate → Inject into <head>
```

## Core Types

All types are in `eQuantic.UI.Server.Assets`.

### IAsset

Base interface for all asset types.

```csharp
public interface IAsset
{
    string Key { get; }      // Unique key for deduplication
    string? Id { get; }      // Optional HTML id for client-side manipulation
    string Render();         // Renders as HTML tag
}
```

### Asset Implementations

| Type | Output | Key Format |
|------|--------|-----------|
| `ScriptAsset` | `<script src="..." defer></script>` | `script:{Src}` |
| `InlineScriptAsset` | `<script>...</script>` | `inline-script:{hash}` |
| `StylesheetAsset` | `<link rel="stylesheet" href="...">` | `stylesheet:{Href}` |
| `InlineStyleAsset` | `<style>...</style>` | `inline-style:{hash}` |

All types support an optional `Id` parameter for client-side DOM manipulation:

```csharp
new StylesheetAsset("https://cdn.example.com/theme.css", Id: "theme-css")
// Renders: <link rel="stylesheet" href="https://cdn.example.com/theme.css" id="theme-css">
```

### AssetBuilder

Fluent builder passed to components for declaring dependencies:

```csharp
public class AssetBuilder
{
    AssetBuilder AddScript(string src, bool defer = true, string? id = null);
    AssetBuilder AddInlineScript(string content, string? id = null);
    AssetBuilder AddStylesheet(string href, string? id = null);
    AssetBuilder AddInlineStyle(string content, string? id = null);
}
```

### AssetCollection

Collects and deduplicates assets. Rendering order is optimized: **CSS first, then JS** (proper render-blocking order).

```
StylesheetAsset → InlineStyleAsset → ScriptAsset → InlineScriptAsset
```

Deduplication uses `TryAdd` with the asset's `Key`, so the first registration wins.

## Two Patterns

### Pattern 1: IRequireAssets (Self-Declaring)

For components that **own** their dependencies. The component itself declares what it needs.

```csharp
public class CodeBlock : StatelessComponent, IRequireAssets
{
    public void ConfigureAssets(AssetBuilder assets)
    {
        assets.AddStylesheet(
            "https://cdn.jsdelivr.net/npm/prismjs@1.29.0/themes/prism-tomorrow.min.css",
            id: "prism-theme");
        assets.AddScript("https://cdn.jsdelivr.net/npm/prismjs@1.29.0/prism.min.js");
    }
}
```

**When to use:**
- Framework components (CodeBlock, charts, etc.)
- Components where dependencies are intrinsic
- The developer using the component doesn't need to know about the underlying libraries

### Pattern 2: IComponentAssetProvider\<T\> (External Provider)

For associating assets with components **externally**, typically third-party components that don't implement `IRequireAssets`.

```csharp
public class ChartJsAssetProvider : IComponentAssetProvider<ChartCanvas>
{
    public void ConfigureAssets(AssetBuilder assets)
    {
        assets.AddScript("https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js");
    }
}
```

**Registration** (choose one):

```csharp
// Option 1: Auto-scan (discovered automatically in scanned assemblies)
options.ScanAssembly(typeof(Program).Assembly);

// Option 2: Manual DI registration
services.AddSingleton<IComponentAssetProvider<ChartCanvas>, ChartJsAssetProvider>();
```

**When to use:**
- Third-party components that you can't modify
- App-level overrides for framework component assets
- Components from external packages

#### Named in UIOptions

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="AddAssetProvider<" src="src/eQuantic.UI.Server" -->

A provider of an assembly the app does not scan is named, and it wins over one a scan finds:

```csharp
options.AddAssetProvider<ChartJsAssetProvider>();
```

### Priority

When both patterns exist for the same component type:

1. `IRequireAssets` executes first (component default)
2. `IComponentAssetProvider<T>` executes second (external provider)

Deduplication is by `Key` with **first-wins** semantics. If you need the provider to override a component's default asset, use a different `Key` (e.g., different URL).

## How It Works (SSR Pipeline)

During Server-Side Rendering, the server walks the component tree:

```
RenderPageAsync()
    ├── Create AssetCollection
    ├── CollectAssets(rootComponent, assets, services, visited)
    │     ├── Check IRequireAssets → ConfigureAssets()
    │     ├── Check DI for IComponentAssetProvider<T> → ConfigureAssets()
    │     ├── Recurse into component.Children
    │     └── For StatelessComponent → Build() → recurse result
    ├── Render HTML
    └── Return the page with its Assets
```

Assets are then merged into `HtmlShellOptions.HeadTags` before serving the page.

**Key behaviors:**
- **Per-type deduplication**: Each component type is processed once (via `HashSet<Type>`)
- **Per-asset deduplication**: Each asset key is registered once (via `Dictionary.TryAdd`)
- **Zero overhead**: Pages without asset-requiring components get no extra tags
- **Graceful fallback**: If `Build()` fails (e.g., missing DI), the component is skipped

## Auto-Registration

`IComponentAssetProvider<T>` implementations are auto-discovered during `AddUI()`:

```csharp
builder.Services.AddUI(options =>
{
    options.ScanAssembly(typeof(Program).Assembly);  // Auto-finds providers here
});
```

The scan looks for all non-abstract classes implementing `IComponentAssetProvider<T>` in the scanned assemblies and registers them as singletons via `TryAddSingleton`.

Explicit registrations via `AddAssetProvider<T>()` take priority over auto-scanned ones (registered first).

## Real-World Example: CodeBlock

*Since **0.2.0-preview.1***  <!-- eq:since 0.2.0-preview.1 symbol="record ScriptAsset" -->

The `CodeBlock` component demonstrates the full pattern:

```csharp
public class CodeBlock : StatelessComponent, IRequireAssets
{
    public void ConfigureAssets(AssetBuilder assets)
    {
        // Stylesheet with id for dynamic theme switching
        assets.AddStylesheet(
            "https://cdn.jsdelivr.net/npm/prismjs@1.29.0/themes/prism-tomorrow.min.css",
            id: "prism-theme");

        // Core Prism.js scripts
        assets.AddScript("https://cdn.jsdelivr.net/npm/prismjs@1.29.0/prism.min.js");
        assets.AddScript("https://cdn.jsdelivr.net/npm/prismjs@1.29.0/plugins/autoloader/prism-autoloader.min.js");

        // Utility functions + dark/light theme auto-switching
        assets.AddInlineScript(
            "function copyToClipboard(id){...}" +
            "function toggleCodeBlock(id){...}" +
            "(function(){" +
                "function updateTheme(){...}" +    // Switches between prism.css and prism-tomorrow.css
                "updateTheme();" +
                "new MutationObserver(function(){updateTheme()})" +
                    ".observe(document.documentElement,{attributes:true,attributeFilter:['class']});" +
            "})();"
        );
    }
}
```

The developer just uses `new CodeBlock(code, "csharp")`, and Prism.js scripts, CSS, theme switching, and utility functions are all handled automatically.

## The app icon, drawn in C# (`IAppIcon`)

*Since **0.2.0-preview.68***  <!-- eq:since 0.2.0-preview.68 symbol="enum AppIconUse" src="src/eQuantic.UI.Primitives" -->

The icon is a component like anything else, in the same vocabulary, so it cannot drift from the brand
the app already draws with. It lives in `Assets/AppIcon.cs`, and it is written like any other file of
the app: the usings the app compiles with reach it, and so does the catalog of the app's own SVGs, on
the web and on every device, so a brand that exists as artwork is drawn from it rather than redrawn as
shapes:

```csharp
using eQuantic.UI.Primitives;

public sealed class AppIcon : IAppIcon
{
    public VisualNode Build(ComponentContext context, AppIconUse use) =>
        Drawing(use == AppIconUse.Small ? Vectors.Favicon : Vectors.Launcher, SizeValue.Fill, label: "Acme");
}
```

`use` says where the icon is drawn. `AppIconUse.Launcher` is what a home screen, a dock, a taskbar or
an install prompt shows. `AppIconUse.Small` is a browser's tab, where a second cut of the mark,
transparent and with wider strokes, still reads where the launcher's full square would be a smudge.
An app with one artwork reads nothing of `use` and draws it for both. A designer's PNG,
`Assets/AppIcon.png` at 1024 by 1024, serves both as well.

Two fences for the launcher's, both from the medium rather than the framework:

- **Fill the whole square, opaque.** A transparent icon is composited against whatever the launcher
  happens to be showing, which is never what you designed against.
- **No state, no interaction.** It is built once; a press handler on an icon is a handler nobody can
  reach. Keep it to shapes, gradients and at most a letter or two, because at the size a home screen
  actually shows, anything finer is a smudge.

The build rasterizes it into every size each platform wants, and links the web ones into every page
with no tag written by the app: the install icons and their manifest, the 180 that iOS pins to a home
screen, and `favicon.ico`, the tab's 16, 32 and 48 from the small cut with its transparency kept. The
server answers `/favicon.ico` at the root from it, which every browser and crawler asks for whatever a
page links, and an app's own `wwwroot/favicon.ico` still wins. The artwork is drawn the same on every
machine, Linux included, so the icon a container image is built with is the one drawn on a laptop.
