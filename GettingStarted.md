# Getting Started

> 🌐 This page in: **English** · [Português](GettingStarted-pt-BR) · [Español](GettingStarted-es) · [Français](GettingStarted-fr) · [Deutsch](GettingStarted-de)

> Not ready to install anything? **[Try it in the playground](https://ui.equantic.tech/playground)**,
> the same compiler, in your browser.

Three commands, no Node, no bundlers, no JavaScript:

```bash
dotnet new install eQuantic.UI.Templates
```

```bash
dotnet new equantic-app -n MyApp
```

```bash
cd MyApp && dotnet run
```

Open the printed URL: a themed, server-rendered page with a counter. Press **Count** and the number
goes up without a request to the server: the build compiled the page to JavaScript for you, with a
toolchain that ships inside the SDK.

## The code you just ran

The page is `Pages/HomePage.cs`. Here is its heart; the full file also draws a title, a background
box, the language switcher and a line counting the presses:

```csharp
[Page("/", Title = "MyApp")]
public sealed class HomePage : StatefulComponent
{
    private int _count;

    public override VisualNode Build(ComponentContext context)
    {
        var theme = context.Theme;

        return Column(gap: Space.S4, children: [
            Text(Strings.Tagline, TypeRole.BodyM, theme.TextSecondary),
            Row(gap: Space.S3, children: [
                StatTile("Count", $"{_count}"),
                StatTile("Doubled", $"{_count * 2}"),
            ]),
            Row(gap: Space.S3, children: [
                Button("Count", onPressed: () => SetState(() => _count++)),
                Button("Reset", Variant.Outline, onPressed: () => SetState(() => _count = 0)),
            ]),
        ]);
    }
}
```

Every part of it is something you will write again:

- **`[Page("/")]`** makes the class a page at that route. Another class with `[Page("/about")]` is
  another page, and the router moves between them without reloading.
- **`StatefulComponent`**, because the page holds state: the field `_count`. A component with no state
  of its own derives from `StatelessComponent` instead.
- **`Build`** returns what the page shows, as a tree of nodes. `Column`, `Row`, `Text` and `Button`
  are factories in scope in every file, with no `new` and no `using`
  ([Declarative Surface](DeclarativeSurface)).
- **`SetState(() => _count++)`** changes the state and builds the page again. Only what changed is
  updated in the browser.
- **`context.Theme`** is where colours and type come from. The theme is chosen once, in `Program.cs`.

`StatTile` is not the framework's. It is the template's own component, in `Components/StatTile.cs`:

```csharp
public sealed class StatTile : StatelessComponent
{
    public StatTile(string label, string value)
    {
        Label = label;
        Value = value;
    }

    public string Label { get; init; }
    public string Value { get; init; }

    public override VisualNode Build(ComponentContext context)
    {
        var theme = context.Theme;

        return Box(new BoxStyle
        {
            Padding = EdgeInsets.All(Space.S4),
            Background = theme.Surface,
            CornerRadius = new CornerRadii(theme.Shape(ShapeScale.Medium)),
        },
        Column(gap: Space.S1, children: [
            Text(Label, TypeRole.Caption, theme.TextMuted, maxLines: 1),
            Text(Value, TypeRole.Title, theme.TextPrimary, maxLines: 1),
        ]));
    }
}
```

Because it is a component, the build generates a `StatTile(...)` factory from its constructor, and the
page composes it exactly as it composes `Button`. Write a component and it joins the vocabulary.

## Where your code runs

The page runs in two places. The server renders it to HTML for the first request, so the page is
on screen before any script loads. Then the browser takes over: `_count`, `Build` and the handlers
run there, compiled from your C#, which is why pressing **Count** never calls the server.

Code that must run on the server (a database, a file, a secret) goes in a method marked
`[ServerAction]`. The page calls it with `await`, like any method, and the build turns the call into
a request:

```csharp
private DateTime? _serverTime;

[ServerAction]
public Task<DateTime> ServerTime() => Task.FromResult(DateTime.UtcNow);

private async Task ShowServerTime()
{
    var time = await ServerTime();
    SetState(() => _serverTime = time);
}

// In Build: Button("What time is it on the server?", onPressed: () => _ = ShowServerTime())
```

A Server Action's body never reaches the browser, so it may use anything .NET offers. The rest of the
page is held to what the browser can run: reading a file (`System.IO`), calling `HttpClient` directly
or blocking on `.Wait()` there fails the **build**, with a diagnostic that names the line, never a
visitor's page. [Server Integration](ServerIntegration) covers actions in depth,
[Security](Security) who may call them, and [Supported C# Features](SupportedFeatures) and
[Diagnostics](Diagnostics) what the browser runs and what each build error means.

[Where Your Code Runs](WhereCodeRuns) tells the whole of it, with a glossary of the words the
documentation uses for it.

## What the template gives you

```
MyApp/
├─ MyApp.csproj        # <Project Sdk="eQuantic.UI.Sdk">, that line IS the build pipeline
├─ global.json         # pins the SDK version (stamped by the template)
├─ Program.cs          # AddUI → UseTheme → MapUI, UseRequestLocalization for the cultures
├─ Components/
│  └─ StatTile.cs      # your first component; its factory is generated from it
├─ Pages/
│  └─ HomePage.cs      # [Page("/")], a write-once StatefulComponent
└─ Resources/
   ├─ Strings.resx     # your strings: ordinary .NET resx, the only localization artifact
   └─ Strings.pt-BR.resx   # its accessors (Strings.Tagline) are written by the build
```

- **Pages**: SSR, hydration, client-side navigation and a true 404 for unknown routes are wired.
  Declare `[Page("/404")]` to brand the 404.
- **Two languages from birth.** The page reads `Strings.Tagline` from the resx and renders a
  `CultureSwitcher`: click Português and the page re-renders in place. Ship a third language by adding
  `Strings.fr.resx` and listing `fr` in `UseRequestLocalization`. See [Localization](Localization).
- **Theming** is one line: swap `PhotonTheme.Instance` for `MaterialTheme.FromSeed(color)` in
  `Program.cs` and every component rebrands, server and client.
- **Hot reload**: run with `dotnet watch`, save a file, and the browser updates with your page, its
  state kept.
- The same component source can also run as a native app on the experimental Photon engine. See
  [Photon](Photon).

## Starting from a shape instead of a blank page

*Since **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="AppShell" src="src/eQuantic.UI.Templates" -->

The layout above is `--shell blank`, the default. Both templates take the parameter, and every shape
adapts to the window with no code of yours:

```bash
dotnet new equantic-app -n MyApp --shell dashboard
```

```bash
dotnet new equantic-native -n MyApp --shell tabs
```

| `equantic-app` | What you get |
| --- | --- |
| `blank` | One page and a counter. |
| `topnav` | A header with links, and a second route to prove the router. |
| `dashboard` | A sidebar past 840dp, the same sections wrapped under the header below it. |

| `equantic-native` | What you get |
| --- | --- |
| `blank` | One screen and a counter. |
| `tabs` | Destinations in a bottom bar, standing up as a navigation rail past 600dp. |
| `drawer` | A sliding panel on a phone, docked beside the content past 840dp. |
| `list-detail` | One pane at a time on a phone, two side by side on a tablet. |

The shape lives in one file, `AppShell`, so changing it later is one file and never the entry point.
How a shell adapts, and how a screen keeps its state when it moves, is in
[Write-Once Components](WriteOnceComponents#adaptive-shells).

## Local/preview feeds

Until packages are on nuget.org, point a `nuget.config` at the feed that carries them:

```xml
<configuration>
  <packageSources>
    <add key="equantic" value="PATH-OR-URL-TO-FEED" />
  </packageSources>
</configuration>
```

## Next steps

Read on in this order. Each page builds on the one before:

1. [Declarative Surface](DeclarativeSurface): how a screen is written, and how your components join in.
2. [Components](Components): the component library, from buttons to lists and dialogs.
3. [Design System](DesignSystem) and [Styling](Styling): theme the app and style a box.
4. [Forms](Forms): fields, validation and submitting.
5. [Where Your Code Runs](WhereCodeRuns): what runs in the browser, what on the server, and the
   words for both.
6. [Server Integration](ServerIntegration): routes, data from the server, configuration.

Prefer to build a whole app first? The [Tutorial](Tutorial) writes a todo list with a sign-in, step
by step.
