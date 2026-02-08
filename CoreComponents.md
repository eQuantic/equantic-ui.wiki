# Core Components

The components of **eQuantic.UI** are the foundation of any application. They define how the interface is structured and how the state is managed.

## 🌳 HtmlNode

`HtmlNode` is the basic unit of our **Virtual DOM**. It is a lightweight representation of a real DOM element.

### Key Properties:

- **Tag**: The name of the HTML tag (e.g., `div`, `button`).
- **Key**: (Optional) Unique identifier for reconciliation optimization.
- **Attributes**: Dictionary of HTML attributes (`class`, `id`, `style`, etc.).
- **Events**: Dictionary of C# delegates that will be converted into event listeners.
- **Children**: List of other child `HtmlNode`s.
- **TextContent**: Used exclusively for text nodes (`#text`).

## 🏗️ Component Types

### 1. StatelessComponent

Functional components that depend only on their properties (`props`). They do not maintain internal state between re-renders.

- **Usage**: Ideal for purely visual components like `Text`, `Heading`, etc.

### 2. StatefulComponent

Components that have a persistent internal state. When the state changes (via `SetState`), only that component and its children are re-evaluated.

- **Lifecycle**: Has hooks like `OnMount` (mapped to `onInit` in TypeScript).

### 3. Primitive (HtmlElement)

Low-level components that map directly to an HTML tag.

- **Example**: `Box`, `Flex`, `Input`.
- In C#, they inherit from `HtmlElement` and in TypeScript, they are emitted as classes that return an `HtmlNode` in the `render()` method.

## 🎨 Theme & Styling System

**eQuantic.UI** features a decoupled and strongly typed theme system using Tailwind CSS classes.

### 1. Core Types (Enums)

To ensure visual consistency, we use enums instead of free strings:

- **Variant**: `Primary`, `Secondary`, `Destructive`, `Outline`, `Ghost`, `Link`, `Success`, `Warning`, `Info`.
- **Size**: `Small`, `Medium`, `Large`, `XLarge`.

### 2. StyleBuilder

`StyleBuilder` is a utility inspired by the **CVA** (Class Variance Authority) pattern to manage conditional CSS classes cleanly:

```csharp
["class"] = StyleBuilder.Create(theme?.Base)
                .Add(theme?.GetVariant(Variant))
                .Add(theme?.GetSize(Size))
                .Add(ClassName)
                .Build()
```

### 3. IColorTheme

Component themes (like `ButtonTheme`) inject an `IColorTheme` interface that maps semantic colors to concrete classes, facilitating global color palette customization.

### 4. Component Variants & States

Components now support granular variants for different visual styles and states:

**Card Variants:**

```csharp
new Card {
    Variant = CardVariant.Elevated,  // 5 options: Default, Outline, Elevated, Subtle, Ghost
    Shadow = Shadow.Large
}
```

**Input Validation States:**

```csharp
// Using FormField for validation feedback
new FormField {
    Label = "Email",
    Error = validationError,
    Children = { new TextInput { Type = "email" } }
}
```

**Loading States:**

```csharp
new Button {
    Text = "Submit",
    Loading = isSubmitting  // Automatic spinner + disabled state
}
```

**See [Component Robustness](ComponentRobustness) for complete documentation.**

## 📎 Events and Attributes

Events in C# follow the `on{EventName}` naming convention (e.g., `OnClick`, `OnChange`). The compiler automatically removes the `On` prefix and converts it to lowercase in TypeScript, registering handlers in the Runtime's event system.

```csharp
// Usage example
new Button {
    Text = "Clear",
    Variant = Variant.Secondary,
    OnClick = HandleClear
}
```

## 🔍 Metadata & SEO Management

**eQuantic.UI** providing a robust system for managing HTML `<head>` tags through a typed and fluent API.

### 1. IHandleMetadata Interface

Components (especially Pages) can implement this interface to define dynamic SEO metadata:

```csharp
public class BlogPostPage : StatelessComponent, IHandleMetadata
{
    public void ConfigureMetadata(SeoBuilder seo)
    {
        seo.Title("Blog Post Title")
           .Description("Summary of the post...")
           .Canonical("https://equantic.io/blog/post-1")
           .OpenGraph("type", "article");
    }
}
```

### 2. SeoBuilder Features

The `SeoBuilder` simplifies common SEO tasks:

- **Title/Description**: Automatically maps to standard meta, OpenGraph, and Twitter tags.
- **Utility methods**: `.Canonical()`, `.Image()`, `.Robots()`, `.Keywords()`.
- **Custom tags**: `.OpenGraph(prop, value)`, `.Twitter(name, value)`.

### 3. Automatic SSR Support

Metadata configured via `IHandleMetadata` is extracted during Server-Side Rendering and injected into the final HTML shell, ensuring search engines and social media crawlers see the correct information immediately.

## 📦 External Assets (`IRequireAssets`)

`IRequireAssets` is a core interface that allows components to declare their own external dependencies, such as CDN scripts or custom stylesheets.

### 1. Usage

When a component implements `IRequireAssets`, it must define the `ConfigureAssets` method:

```csharp
public class ChartComponent : StatelessComponent, IRequireAssets
{
    public void ConfigureAssets(AssetBuilder assets)
    {
        assets.AddScript("https://cdn.jsdelivr.net/npm/chart.js");
        assets.AddInlineScript("initializeChart()");
    }
}
```

### 2. Automatic Deduplication

The framework ensures that if multiple components require the same asset (e.g., several `CodeBlock`s requiring Prism.js), the script tag is only rendered **once** in the final HTML.

### 3. Unified Head Injection

All required assets are collected during the rendering process and injected into the `<head>` of the application shell, maintaining a clean and optimized document structure.
