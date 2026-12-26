# Server Integration

> 🌐 This page in: **English** · [Português](ServerIntegration-pt-BR) · [Español](ServerIntegration-es) · [Français](ServerIntegration-fr) · [Deutsch](ServerIntegration-de)

eQuantic.UI integrates with ASP.NET Core through a fluent API for service registration, middleware configuration, and HTML shell customization.

## Quick Start

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddUI(options =>
{
    options.ScanAssembly(typeof(Program).Assembly)
           .UseTheme(PhotonTheme.Instance)  // Write-once theme
           .UseChartJs()               // Charts
           .UseApexCharts()            // Charts
           .ConfigureHtmlShell(shell =>
           {
               shell.Title = "My App";
               shell.HtmlClass = "dark";
               shell.AddHeadTag(HtmlTag.Meta("theme-color", "#3b82f6"));
           });
});

var app = builder.Build();

app.UseStaticFiles();
app.MapUI();                           // SPA routing & package endpoints

app.Run();
```

## AddUI

`AddUI()` is the main entry point that registers all core services:

```csharp
builder.Services.AddUI(options => { ... });
```

**What it registers:**

- `UIOptions` (singleton) - Configuration
- `IServerActionRegistry` - Scans assemblies for `[ServerAction]` methods
- `IServerActionAuthorizationService` - Authorization for server actions
- `IAppTheme` - The selected write-once theme (`UseTheme(...)`; PhotonTheme by default, see [DesignSystem](DesignSystem))
- `IComponentAssetProvider<T>` - Auto-scanned from assemblies (see [Assets](Assets))
- `IThemeController` - The light/dark hand during SSR (`UseInitialThemeMode(...)`); the browser's own takes over at hydration
- `IServerEvents` - A capability that never connects while the server renders; `UseServerEvents(...)` adds the endpoints a page's connection uses (see [Server events](ServerEvents))

### AddUI may be called more than once

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="RunServiceRegistrations" src="src/eQuantic.UI.Server" -->

A library may call `AddUI` with a lambda of its own (to scan its own assemblies, say), and so may the app. Every call finds the `UIOptions` an earlier call registered and runs its lambda on that one object, so the pages of the app and of each library, the topics, the origins and the settings are ONE configuration. A second call registers no second registry, header filter, policy or decorator, and the services registered once read the configuration when they are first resolved, never when the call that registered them ran.

An app's own registration wins: one made before `AddUI` stands, and one made after it replaces the SDK's.

```csharp
builder.Services.AddUI(options => options.ScanAssembly(typeof(Program).Assembly));
builder.Services.AddPartnerPages();   // a library that calls AddUI(o => o.ScanAssembly(its own assembly))
```

## UIOptions

Fluent configuration API for the UI framework.

### How each option is written

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class UISwitches" src="src/eQuantic.UI.Server" -->

An option's shape says what it is, so one you have not met yet is where you would look for it:

| What you say | How it is written |
| --- | --- |
| on or off | a property: `options.PoweredByHeader = false` |
| a feature, and how it behaves | `Use…`: `options.UseTheme(…)`, `options.UseUploads(…)` |
| one more of a list | `Add…`, or `Allow…` for a permission: `options.AllowServerActionOrigins(…)` |
| the settings of one thing | `Configure…`: `options.ConfigureHtmlShell(shell => …)` |

These are the switches:

| Switch | Default | What it turns on |
| --- | --- | --- |
| `ServerRendering` | `true` | the server renders each page before it sends it |
| `HotReload` | unset | a save rebuilds the page in the browser; unset, it is on in Development and under `dotnet watch` |
| `PoweredByHeader` | `true` | the `x-powered-by` header |
| `LinkedShellStylesheet` | `false` | the stylesheet is a link after the first page |

What varies per environment needs no code. Every switch is read from the `Eq:UI` section of the configuration, so
a deployment says it in its `appsettings`, or in an environment variable (`Eq__UI__PoweredByHeader=false`):

```json
"Eq": {
  "UI": {
    "PoweredByHeader": false,
    "LinkedShellStylesheet": true
  }
}
```

What `Program.cs` says stands over the configuration. The theme's cookie (`Eq:ThemeCookie`), Google Tag Manager
([`Eq:Gtm`](Analytics#settings-per-environment)) and the image optimizer
([`Eq:Images`](Image#settings-per-environment)) have a section each, and a value a setting cannot take stops the app
at start, with an error that names its key.

### ScanAssembly

Scans an assembly for `[Page]` components, `[ServerAction]` methods, and `IComponentAssetProvider<T>` implementations.

```csharp
options.ScanAssembly(typeof(Program).Assembly);
```

Multiple assemblies can be scanned:

```csharp
options.ScanAssembly(typeof(Program).Assembly)
       .ScanAssembly(typeof(SharedComponents).Assembly);
```

### Rendering on the server

*Since **0.2.0-preview.1***  <!-- eq:since 0.2.0-preview.1 symbol="WithSsr" -->

The server renders each page before it sends it, so a visitor and a search engine receive the page's own text and markup,
and the browser takes it over from there.

#### Leaving a page to the browser

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="bool ServerRendering" src="src/eQuantic.UI.Server" -->

One page, or the whole app, can be left to the browser:

```csharp
[Page("/interactive", ServerRendering = false)]   // this page
public class InteractivePage : StatefulComponent { }
```

```csharp
options.ServerRendering = false;                  // every page
```

Until its module mounts, such a page shows the SDK's loading placeholder, centred by the theme's
stylesheet, and it answers 200: the app's `/500` page answers only for a page whose server render
broke.

### UseInitialThemeMode

*Since **0.2.0-preview.11***  <!-- eq:since 0.2.0-preview.11 symbol="ThemeCookie.Resolve" -->

The light/dark mode a page is served in, which is what the browser paints before any JavaScript
runs. Unset, the page follows the person's system.

```csharp
options.UseInitialThemeMode(ThemeMode.Dark);
```

It is a DEFAULT, not a fixed value: a visitor who has toggled the theme carries a cookie
(`eq-theme`), and that wins. The browser's own controller writes it from `document.cookie`, which
costs nothing and needs no round trip per toggle, and the server reads it, which is the whole
reason it is a cookie and not `localStorage`: the requirement is not "remember" but **tell the
server**. Remembering in `localStorage` works perfectly and the server cannot see a word of it, so
the page would arrive in the default mode and be corrected at hydration, which is the flash this
removes.

An unrecognised cookie value is ignored rather than trusted: it is user-supplied text.

### A mode for each request

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="UseInitialThemeMode(Func<" src="src/eQuantic.UI.Server" -->

An app that keeps the mode somewhere of its own, a signed-in person's profile or a header, answers it
for each request, and null follows the system:

```csharp
options.UseInitialThemeMode(http => http.User.FindFirst("theme")?.Value switch
{
    "dark" => ThemeMode.Dark,
    "light" => ThemeMode.Light,
    _ => null,
});
```

The page's colours and its components read this one answer: a component that
[shows the mode](DesignSystem#a-component-shows-the-mode) reads it as `context.AppMode`.

A visitor who hands the mode back to their system (`Apply(null)`) is remembered in the cookie as `system`, and
that outranks this answer as a chosen mode does.

**Applying a mode on the server does nothing.** A component that offers a switch takes `IThemeController`
through its constructor and gets one on the server too, where `Apply` is inert: there is no page on
screen to switch, and the controller is a **singleton**, so a mode kept in it would be handed to the
next visitor. The mode of a request has one source, the visitor's cookie and then
`UseInitialThemeMode`, and a component reads it from its context. In the browser the controller sets
the page's `color-scheme`, writes the cookie, and the switch is built again wherever it stands.

### The theme cookie is configurable, including off

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="ConfigureThemeCookie(" src="src/eQuantic.UI.Server" -->

```csharp
options.ConfigureThemeCookie(cookie =>
{
    cookie.Name = "acme-theme";   // rename
    cookie.Days = 30;             // shorten
});

options.ConfigureThemeCookie(cookie => cookie.Enabled = false);   // never write one
```

The same three, `Enabled`, `Name` and `Days`, are read from `Eq:ThemeCookie`.

It is ONE setting because both halves must agree: the browser's controller writes this cookie and
the server reads it. Configure them separately and they drift, at which point the server reads a
name nobody writes: persistence stops working while every part of it still looks correct. The
setting crosses to the browser in the page's own config for exactly that reason.

Worth renaming when two eQuantic apps share a domain and should not inherit each other's theme, or
when a site already has a cookie convention.

**Off, and consent.** Whether a preference cookie needs consent under the GDPR or
the LGPD depends on your jurisdiction and your own assessment. The framework does not make that
call for you, it gives you the switch. With it off nothing is written and the toggle still works:
the mode applies to the page in front of the visitor, it simply does not outlive it, so every visit
starts from `UseInitialThemeMode` or the OS.

Note the fence: the switch is the **app's**, not the visitor's. An app that wants to start persisting the moment a
visitor accepts a banner needs its own hand on the writing: the framework does not yet expose a
runtime consent hook.

### AddAssetProvider\<T\>

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="AddAssetProvider<" src="src/eQuantic.UI.Server" -->

Explicitly registers an `IComponentAssetProvider<T>` implementation. Useful for providers from external assemblies not covered by `ScanAssembly`.

```csharp
options.AddAssetProvider<ChartJsAssetProvider>();
```

See [Assets](Assets) for details on the asset provider system.

### ConfigureHtmlShell

Configures the HTML template that wraps all pages. The document's look is not here: it is the
theme's (see [DesignSystem](DesignSystem#the-document-is-the-themes)), and the viewport and the app's
icons the template and the SDK write themselves.

```csharp
options.ConfigureHtmlShell(shell =>
{
    shell.Title = "My App";
    shell.ConfigureMetadata(seo => seo.Description("What the app is, for a search engine and a shared link"));
});
```

#### With the app's services

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="Action<IServiceProvider, HtmlShellOptions>" src="src/eQuantic.UI.Server" -->

The shell is configured once the app's services exist. What only a service knows is read from them, handed first:

```csharp
options.ConfigureHtmlShell((services, shell) =>
    shell.Title = services.GetRequiredService<IOptions<Brand>>().Value.Name);
```

### UseLayout: one frame around every page

*Since **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="UseLayout" src="src/eQuantic.UI.Server" -->

An app's frame (a sidebar, a toolbar) is declared ONCE, as a layout every page is rendered inside. It
stays mounted while the reader moves between pages: the layout keeps its instance and its state, and
only the page is replaced under it, the old page leaving before the new one arrives. A sidebar opened
on one page is still open on the next.

```csharp
builder.Services.AddUI(options => options
    .ScanAssembly(typeof(Program).Assembly)
    .UseLayout<ConsoleLayout>());

public sealed class ConsoleLayout(VisualNode body) : StatefulComponent
{
    private bool _navOpen;

    public override VisualNode Build(ComponentContext context) =>
        Column(children: [
            Button(_navOpen ? "Close menu" : "Menu", Variant.Secondary,
                onPressed: () => SetState(() => _navOpen = !_navOpen)),
            Text($"You are at {Navigator.Of(context).Location}", TypeRole.Label),
            body,
        ]);
}
```

A layout is a component with a public constructor that takes the page, `VisualNode body`, and places
it where the page belongs. `UseLayout` refuses a type without that constructor when it is called, and
names it. `Navigator.Of(context).Location` is the path of the page shown, as the app writes it
(`/charts`, never `/pt-BR/charts`), so the layout marks its active destination by comparing it with
the hrefs it wrote. The server renders every page inside the same layout, so the first load arrives
whole. *How does Flutter solve it?* go_router's `ShellRoute`, and in .NET, Blazor's `DefaultLayout`.

### The provenance header

*Since **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="class PoweredByHeader" src="src/eQuantic.UI.Server" -->

Every response the app sends (pages, Server Actions, static bundles, even the 404) carries
`x-powered-by: eQuantic.UI`. It installs itself: `AddUI` registers a startup filter, so no
Program.cs mentions it. The value is the name alone (a version in a response header is a gift to
vulnerability scanners), and it never overwrites an `x-powered-by` something else already set.

#### Turning it off

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="bool PoweredByHeader" src="src/eQuantic.UI.Server" -->

An app whose hardening checklist flags any `x-powered-by` at all turns it off, here or in `Eq:UI`:

```csharp
options.PoweredByHeader = false;
```

### UseContentSecurityPolicy

```csharp
options.UseContentSecurityPolicy(csp => csp
    .AllowConnectionsTo("https://api.example.com")      // your code's API on another domain
    .AllowFramingBy("https://partner.example.com"));    // a site that may frame your pages
```

Turns on a strict Content-Security-Policy on every page. Scripts are admitted by the request's nonce,
which the shell stamps on every script it writes, and by `'strict-dynamic'`, which admits what those
scripts load, so you never list a script host. Plugins and a changed base URL are refused, and only
your own origin may frame a page. Connections go to your own origin, to what your integrations need
(`UseGtm` declares Google's hosts itself) and to what you state here. No method takes a policy
string.

What varies per environment is read from configuration:

```json
"Eq": {
  "ContentSecurityPolicy": {
    "ReportOnly": true,
    "ReportUri": "/csp-reports",
    "ConnectSources": [ "wss://*.live.example.com" ]
  }
}
```

`ReportOnly` writes `Content-Security-Policy-Report-Only`, which reports what the policy would refuse
and refuses nothing: the way to try it on a live app. A source that is not
`scheme://host[:port][/path]` (a host may start with `*.`) stops the app at start. Under
`dotnet watch`, whose own script no nonce admits, the policy is written report-only, and the start-up
log names the policy it writes. It brings `X-Content-Type-Options: nosniff` and
`Referrer-Policy: strict-origin-when-cross-origin` on every response. Styles are admitted by the same nonce, on the shell's style elements and stylesheet links and on
the ones the runtime creates, and a `style` attribute by `style-src-attr`, since it cannot carry a
nonce and cannot run script.

### ConfigureCompression

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="ConfigureCompression(" src="src/eQuantic.UI.Server" -->

Responses leave compressed, Brotli or Gzip as the browser accepts, with no line in `Program.cs`, except an answer that
may hold a visitor's secret:

- what every visitor receives alike (the runtime, the modules, the styles, SVG, wasm) is always compressed;
- what answers one visitor (a page's HTML, an action's JSON, XML, plain text) is compressed when its request carries no
  credential, and goes out as it is otherwise.

A request carries a credential when it has an `Authorization` header, a client certificate, a signed-in user, or a
cookie the SDK does not know to hold no secret. Those are what a browser attaches on its own, so they are all that
another site's page can make a visitor's browser send and could not send itself. A compressed answer that holds a
secret beside text that site chose gives the secret away through its length (BREACH). An answer to a request with no
credential is what anyone would be sent, so its length gives nothing away. A crawler and a visitor who is not signed in
get every page compressed, and a signed-in visitor gets it as before.

The cookies known to hold no secret are the SDK's own (the theme, the density, the consent, the shell's stylesheet, the
culture `CultureSwitcher` writes, and ASP.NET Core's consent cookie) and Google's, which `UseGtm` declares. A cookie of
your own that holds no secret, such as an A/B test's variant or another analytics tag's id, is declared in one line:

```csharp
builder.Services.AddUI(options => options
    .ConfigureCompression(compression => compression.AllowCookies("ab-variant", "_hj*")));
```

A name that ends in `*` covers every cookie that starts with the rest of it. A name that could cover a credential (the
authentication cookie, the session, antiforgery, or a family as broad as `*`, such as `_*` or `__Host-*`) is refused at startup. A cookie nobody declared reads as a
credential, so a missing declaration costs bytes, never a secret.

An app that admits visitors by their network address, such as an intranet with no sign-in, answers by something no
request shows, so it keeps every answer as it is:

```csharp
builder.Services.AddUI(options => options.ConfigureCompression(compression => compression.AssetsOnly()));
```

The rule holds whatever else the app does with ASP.NET Core's compression: `AddResponseCompression` before or after
`AddUI`, `ResponseCompressionOptions.MimeTypes` widened, or a provider of its own, never compresses a signed-in visitor's answer. It reads the
request, never its scheme, so it is the same behind a proxy that ends TLS.

## HtmlShellOptions

| Member                 | Description                                                    |
| ---------------------- | -------------------------------------------------------------- |
| `Title`                | Page `<title>`                                                 |
| `HtmlClass`            | Class on the `<html>` element                                  |
| `ConfigureMetadata(seo => …)` | What every page says of itself unless it says otherwise, its description among it |
| `AddStyles(string)`    | CSS of the app's own, after the theme's stylesheet (escape hatch) |
| `AddHeadTag(HtmlTag)`  | A head element, as data                                        |

### What the `<head>` holds

*Since **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="AddStyles(string css)" src="src/eQuantic.UI.Server" -->

A page's `<head>` holds, in this order:

1. **The shell's stylesheet**, written into the document (see below), which holds:
   - **the framework's invariants**, structural: `#app` is a determinate frame (`height: 100dvh;
     display: grid`, its child `min-height: 100%`), the web mirror of the native window. An APP page
     (root `Height = Fill`) gets exactly one viewport and scrolls internally; a DOCUMENT page
     (auto-height root) overflows the frame and the body scrolls as it always did;
   - **the theme's stylesheet**: its tokens, the classes the components name, and the document it
     draws (surface, text, faces, selection, placeholder, scrollbars). Every page is drawn from it,
     Photon's when the app chose no theme.
2. **The app's own CSS**, from `AddStyles`, in the order it was added.
3. **The app's head tags.**

When the app turns the policy on (`UseContentSecurityPolicy`), every `<script>` and `<style>` the
shell writes, in the head and below the page, carries the request's nonce: 128 random bits, made once
per request, so the policy can admit the SDK's own elements and nothing else. That is why a head tag
is an `HtmlTag` and never markup: the shell renders it for each request, and stamps it when it is a
script or a style. With no policy, nothing reads a nonce, and none is written.

`AddStyles` is the escape hatch for what a theme cannot say yet. Each call appends, and the CSS comes
after the SDK's, so an app's rule wins every tie and can never wipe the SDK's by accident. Nothing
replaces the SDK's own block: the document's rules are the theme's, so there is nothing left for an
app to replace.

### The data of a theme is a file of its own

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class ShellResources" src="src/eQuantic.UI.Server" -->

The data of a theme the runtime does not already carry is not written into each document. It is a
file named by the hash of its text, `/_equantic/shell/<hash>.js`, which the browser fetches once,
compressed, and keeps for every page it visits, since it never changes under that name. Photon's
theme, which the runtime carries, crosses no data, whether the app chose it or not. The document
itself answers one visitor, and leaves compressed only for a request that carries no credential
([ConfigureCompression](#configurecompression)), so what stays in it is the page's own (its
markup, its atomic classes, its state and its strings) and the shell's stylesheet. A linked sheet
would hold the first paint until it arrived, a round trip after the document's own, so every page
carries it and paints without waiting for anything.

### The stylesheet as a link, after the first page

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="UseLinkedShellStylesheet()" src="src/eQuantic.UI.Server" -->

An app whose visitors open many documents can link the sheet on every page after the first instead.

The first page a browser opens still carries the sheet. Once that page is read, it fetches the
sheet's file, `/_equantic/shell/<hash>.css`, without waiting for it, and keeps an `eq-shell` cookie
that names it. Every later page links the file, and the browser's cache answers it. What that buys
and what it costs:

- it saves the sheet's bytes, about 15 KB with Photon's theme, on every document after the first;
- it sets a functional cookie, which names the file and nothing about the visitor, and which an app
  may have to declare in its privacy notice. Under a cookie consent policy (`UseCookiePolicy`) that
  has not been given, nothing is written and every page carries the sheet;
- the document varies by that cookie, so a CDN that caches documents has to vary them by it.

#### Turning it on

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="bool LinkedShellStylesheet" src="src/eQuantic.UI.Server" -->

It is a switch, here or in `Eq:UI`:

```csharp
builder.Services.AddUI(options => options.LinkedShellStylesheet = true);
```

## MapPage: a route declared beside every other endpoint

*Since **0.2.0-preview.13***  <!-- eq:since 0.2.0-preview.13 symbol="public static IEndpointRouteBuilder MapPage<TPage>" -->

```csharp
app.MapPage<HomePage>("/");
app.MapPage<DocPage>("/docs/{slug}", title: "Docs");
```

The `[Page("/route")]` attribute stays, and for a page whose route is part of what it IS (a 404, a
login) it remains the better answer. `MapPage<T>` is for the rest: routes an app wants to read in
one place, routes that differ between hosts, a page mounted at a path its own file has no business
knowing. It is also the **only** way to route a page from an assembly you do not own.

Declare it where every other endpoint is declared, before `app.Run()`. The route registers in all
three places a route has to exist (the endpoint table, the SSR page index, and the client's table
for SPA navigation) so nothing downstream can tell the two ways of declaring a route apart. A route
that only half-registers is worse than none: the page serves, and then the first client-side link to
it reloads the whole document for no visible reason.

A type that is not a component throws at startup naming itself, rather than on the first request to
a route nobody can serve.

### Two pages with one name

*Since **0.2.0-preview.60***  <!-- eq:since 0.2.0-preview.60 symbol="Task<ServerRenderResult> RenderPageAsync(Type pageType" src="src/eQuantic.UI.Server" -->

A route renders its page by the page's TYPE, however the route was declared, so two pages with one
name in two namespaces each answer at their own route: the app's `Dashboard` and one a library
routes, say. The server held its pages by their simple name, and the page registered last answered
at both routes, with no error. Inside one project the build still refuses two types of one name
(EQ1005), since each becomes a module named after it.

## A page answers HEAD as it answers GET

*Since **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="MapGetAndHead" src="src/eQuantic.UI.Server" -->

Every page route, a `[Page]` or a `MapPage<T>`, and the modules under `/_equantic/` answer a HEAD as
they answer a GET: the same status and headers, and no body (RFC 9110, section 9.3.2), so an uptime
monitor, a link checker or a crawler that asks with HEAD reads a page as it is.

## A page is built from the REQUEST's services

*Since **0.2.0-preview.13***  <!-- eq:since 0.2.0-preview.13 symbol="CreateComponentInstance(Type componentType, IServiceProvider services)" -->

```csharp
builder.Services.AddScoped<IOrders, Orders>();   // a DbContext, a unit of work, the current tenant

public sealed class OrdersPage(IOrders orders) : StatelessComponent { … }
```

Pages and server actions are constructed from `context.RequestServices`, never from the
application's root container: .NET refuses to hand a scoped service out of the root by design,
because a scoped service resolved there outlives the request and is then shared by every later one.

The server-action path is where that matters most, since that is precisely where the scoped things
live.

> Invisible until the container is asked to check: a container built with the default options hands
> scoped services out of the root perfectly happily, and ASP.NET Core only validates in Development.

A page whose own constructor throws says so, with the exception that explains it.

## Middleware

### The Server Actions endpoint

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class ServerActionsEndpoint" src="src/eQuantic.UI.Server" -->

`MapUI` maps the Server Actions' endpoint, `POST /api/_equantic/actions`, and it answers the RPC calls from the browser. The app writes no other call for it.

```csharp
app.MapUI();
```

- **Anonymous to the authorization middleware, decided by the SDK's rule.** The endpoint carries `AllowAnonymous`, so ASP.NET Core's `UseAuthorization` never decides an action. The SDK does, for each action, with the same rule as before: a method's `[Authorize]` closes its component's `[AllowAnonymous]`, and the app's fallback policy stands for an action that names no requirement.
- **It runs after the app's whole pipeline.** `UseAuthentication`, `UseAuthorization`, `UseRequestLocalization` and every other middleware the app wrote run before an action, wherever they stand, before `MapUI` or after it: the endpoint runs after the whole pipeline.
- **A `GET` to the address** is answered by the fallback endpoint, since the endpoint takes `POST` only.

Server Actions are methods marked with `[ServerAction]` that execute server-side and return results to the client:

```csharp
[ServerAction]
public async Task<List<Todo>> LoadTodos()
{
    using var db = new AppDbContext();
    return await db.Todos.ToListAsync();
}
```

#### Validation before an action runs

Before the action runs, the endpoint validates every argument it deserialized with .NET's DataAnnotations: a parameter's own attributes, every attribute and `IValidatableObject` of a model, and, recursively, each property that holds a model and each element of a collection. A model is a type of the assemblies an action may receive one from (the scanned assemblies and [the ones the app names](#a-type-of-another-assembly)), and a cycle in the graph ends the walk.

```csharp
public sealed class Patient
{
    [Required] public string Name { get; set; } = "";
    public Address Address { get; set; } = new();
}

public sealed class Address
{
    [Required, RegularExpression(@"^\d{5}$")] public string PostalCode { get; set; } = "";
}

[ServerAction]
public Task Save(Patient patient, [Range(1, 100)] int page) => _patients.Save(patient);
```

An error is keyed by its path from the argument, as `Microsoft.Extensions.Validation` keys them: `Name`, `Address.PostalCode`, `Items[0].Name`. A scalar argument, or a collection one, is keyed by its parameter's name (`page`, `items[0].Name`), and an `IValidatableObject` result that names no member is keyed by the object's path, empty at the root.

A refusal is `400` with `application/problem+json`, .NET's own `HttpValidationProblemDetails`, and the action never runs. A valid call is answered as before:

```json
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "One or more validation errors occurred.",
  "status": 400,
  "errors": {
    "Name": ["The Name field is required."],
    "Address.PostalCode": ["The field PostalCode must match the regular expression '^\\d{5}$'."],
    "page": ["The field page must be between 1 and 100."]
  }
}
```

- **Culture.** A message is written in the request's culture, which is the page's: the runtime names it on every call. .NET ships its own DataAnnotations messages in English only. An attribute's `ErrorMessageResourceType` and `ErrorMessageResourceName`, an app's resx, resolve in the page's culture.
- **In the browser** the call throws `ServerValidationException` (namespace `eQuantic.UI.Primitives`): `Message` is the problem's title and `Errors` an `IReadOnlyList<FieldError>`, one entry per message. A C# `catch` around the call takes it, and any other failure throws as it did. A form shows the refusal on its fields by itself: see [Forms](Forms).
- **There is no opt-out.** An action that must accept an invalid model, a draft saved half filled, takes a type without the attributes.

```csharp
try { await Save(patient, page); }
catch (ServerValidationException refusal)
{
    foreach (var error in refusal.Errors) Console.WriteLine($"{error.Field}: {error.Message}");
}
```

#### A type of another assembly

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="AllowServerActionTypesFrom(" src="src/eQuantic.UI.Server" -->

An action receives the types of the assemblies the app scans. The assembly of any other type an action takes is named:

```csharp
options.AllowServerActionTypesFrom(typeof(OrderLine).Assembly);
```

### MapUI

Maps SPA routing: every `[Page]` route gets an endpoint, and a fallback serves the HTML shell
for everything else.

```csharp
app.MapUI();
```

On the client, navigation is a full SPA router: no-reload navigation, typed route params,
persistent layout via reconcile-on-navigate, guards, prefetch and scroll restoration, verified
end-to-end by the Playwright suite.

The fallback answers an unknown route with a **true HTTP 404**, never a 200 that merely looks
like one, so crawlers and monitors learn the truth. What renders with that status:

- **The app's own 404 page, when one is declared.** Route an ordinary write-once page at `"/404"`
  and it becomes the not-found page: SSR'd and client-mounted for every unknown URL, with the
  app's theme, transpiled into the app's own bundle like any page:

  ```csharp
  [Page("/404", Title = "Not found | My App")]
  public sealed class NotFoundScreen : StatelessComponent
  {
      public override VisualNode Build(ComponentContext context) => /* any page */;
  }
  ```

  A page routed at `"/500"` is registered the same way: in production, when SSR of the requested
  page fails, that page renders with status 500. A page left to the browser has not failed, and is
  never answered with it.

- **A styled built-in, otherwise.** The runtime paints a minimal theme-aware not-found page
  (tokens via `var(--eq-color-*)`, OS light/dark fallback when the app selected no theme). The
  same shared renderer backs the boot error page and the no-page welcome screen, and none of them
  depend on any stylesheet existing.

Browsing straight to `/404` hits a mapped page and answers 200; only the fallback speaks 404.

### RegisterServices / RegisterEndpoints

The seam a PACKAGE extends the app through, which is how `UseChartJs()` and friends are built,
rather than something an app normally calls:

```csharp
options.RegisterServices(services => services.AddSingleton<IMyThing, MyThing>());
options.RegisterEndpoints(endpoints => endpoints.MapGet("/_mine/thing.js", …));
```

The first runs inside `AddUI()`, the second inside `MapUI()`, so a package ships one extension
method and an app gains both its services and its routes from a single line.

### Styling and icons need no registration

There is no `UseTailwind()` and no `UseLucideIcons()`, and the reason is worth knowing rather than
guessing at:

- **Styling** is one engine: typed C# lowered to deduplicated atomic classes, described in
  [Styling](Styling). Nothing is registered and no utility stylesheet is fetched. Whatever external
  CSS you bring is your own build's concern.
- **Icons** are catalogs, not providers: you name the glyph (`Icon(LucideIcons.Search)`) and the
  compiler inlines that one. There is no registry to add to and no name to resolve at run time.
  See [Icons](Icons).

### UseServerEvents

*Since **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="UseServerEvents" src="src/eQuantic.UI.Server" -->

Lets a component hear what the server publishes to a typed topic, over one connection per page, and
says who may hear each topic. `MapUI()` maps the endpoints. See [Server events](ServerEvents).

```csharp
builder.Services.AddUI(options =>
{
    options.UseServerEvents(events => events
        .Topic("prices", rule => rule.AllowAnonymous())
        .Topic("room:{roomId}", rule => rule.RequireAuthorization("RoomMember")));
});
```

### UseChartJs / UseApexCharts

Enables services and CDN script endpoints for chart libraries.

```csharp
builder.Services.AddUI(options =>
{
    options.UseChartJs()
           .UseApexCharts();
});
```

## Hot reload (web)

On in Development, and under `dotnet watch` in any environment but Production; `options.HotReload` set
to `true` or `false` decides instead. A run under `dotnet watch` with no launch profile is a Production
one, and Production streams rebuilds only when the app says `HotReload = true`: run that way with
`ASPNETCORE_ENVIRONMENT=Development`, or say so. The server watches the app's `*.cs`, hands each save to
an eqc it keeps running, and tells every connected browser
to refresh over SSE (`/_equantic/hmr`). A page listens exactly when its server streams: the server
says so in the page's configuration. The time from a save to the frame that draws it is measured on
every pull request (`scripts/measure-edit-to-view.cs`).

The stream is the page's one source of reloads, and each save reloads the page once. `dotnet watch`
injects a refresh script of its own into every page it serves, which would reload the page as soon as
the server took the edit, with the modules from before it: while the stream runs, the page tells that
script it is taken, and the script does not connect.

Behaviors that make the circuit reliable:

- A reload triggered by hot reload **HYDRATES** the server's markup when the server holds the edit,
  which `dotnet watch` makes the ordinary case: it applies each save to the running server, and the
  rebuild announces itself once that edit has arrived, up to five seconds after the save. When no edit
  reaches the server (outside `dotnet watch`, or a save that changes nothing .NET compiles), the page
  **MOUNTS** instead, rendering client-side with the new code, since adopting markup from before the
  edit would show the old pixels.
- The page keeps its state: the fields its C# declares cross the reload and reach the new page,
  after it hydrates as a change its next render draws, or before it builds when it mounts, each
  exactly as the type it was at every depth (a `long` in a list, a
  dictionary's keys and values, a `Point`, a record's own stores), rebuilt the way the server's state
  is, and only into a field the new page still types the same way. The server's payload for the page
  never writes over a field the reload decided. A field the edit removed is left behind, and one it
  added keeps its initializer. So does a field the reload cannot give back exactly: one holding a NaN
  or a negative zero, a controller or a service, a sorted dictionary, a list of the app's own
  records, or a type the edit changed. A page that prefetches declares its fields' types to the
  browser; on any other page a `long`, a date, a dictionary or a record crosses into a field whose
  initializer is empty or null only where the page declares it, since nothing else says the edited
  code still expects it.
- The stream names the run of the server on every connection, and a page that reconnects to another
  run reloads: a restart, the one `dotnet watch` makes after an edit hot reload cannot apply, reaches
  every open tab.
- A rebuild that does not compile sends its errors, which the development overlay shows over the
  page. The page keeps running the code it has, and the next save that compiles reloads it.
- A change to a file under the app's own `wwwroot` reloads the page too, which hydrates it, as
  `dotnet watch`'s script would. eqc's output is announced by the rebuild that wrote it.
- The SSE channel sends a `: ping` comment every 20s so idle-dropping proxies and Kestrel keep the
  parked request alive; the browser's own `EventSource` reconnection handles transient drops.
- No MSBuild runs for a save. The server asks the project's MSBuild once, while the app starts, how
  to start eqc, with the response file the build writes, and keeps that eqc running: each save is a
  compile it answers in one line, from the project's compilation it keeps between saves, with the
  files a save changed replaced in it. A file added or removed, or a changed reference, loads the
  compilation again. A save that changes code inside bodies alone compiles again only the files it
  changed and the files whose compile read them, and takes every other file as it compiled it: an edit
  to one screen compiles that screen. A save that changes a declaration (a signature, a constant, an
  attribute) compiles every file. The server owns the process: eqc ends with the server, a compile past its limit stops it, and
  the next save starts it again, as it does after eqc dies. A save that does not compile shows its
  errors in the overlay, and the next one compiles again with nothing restarted. The project file is
  not among what a save changes: `dotnet watch` restarts the app when it changes.
- The rebuild logs its duration.
- eqc writes its output in place, a module, a map or a catalog only when its text changed, and
  removes what it stopped producing itself, only after it wrote the rest and by what the compile
  produced, never by a file's time, and `wwwroot/_equantic` is declared as build output (`DefaultItemExcludes`), which `dotnet watch`
  ignores: a rebuild neither leaves the page without its modules nor adds a file `dotnet watch` would
  stop on.
- Stopping the app stops a rebuild still running and ends every stream, so a restart (the one
  `dotnet watch` makes after an edit hot reload cannot apply) neither leaves eqc writing beside the
  next build nor waits on an open tab.

Scope: this pipeline refreshes the CLIENT, while the server's own C# (server actions, SSR bodies)
runs the loaded assembly. For server-side edits, run under `dotnet watch run`: .NET hot reload
patches the running server in-process, and this pipeline keeps handling the client half.

## The error overlay: a C# stack, because the developer wrote C#

An uncaught error in development raises the Next.js-style modal (message, code frame, call stack),
except the stack it shows is **C#**: `Screens/PaymentsPage.cs:441`, with the failing lines of the
C# file rendered and highlighted. A minified JS stack is noise from a machine the developer never
asked to meet.

How it works: the bundle's own `.js.map`, which a Debug build writes, lands in the C#: file, line,
and the source text itself, embedded in the map. Bun maps the JavaScript only as far as the TS
intermediate, so eqc composes that map with its own `.ts.map` (TypeScript to C#) while it builds, in
C#, with nothing installed. A map eqc could not compose stays as bun wrote it, leading to the
intermediate, and eqc reports it in the build log; for that case the browser takes a second hop
through the `.ts.map` beside the intermediate, served in development at `/_equantic/src-map/{name}`
and 404ing in production. A frame that maps nowhere stays labeled `(js)`, and one that reaches only
the intermediate keeps its TypeScript answer, because a true statement about where mapping stopped
beats a guessed C# line.

Precision is STATEMENT-level: the frame lands on the C# statement that threw or called, a lambda's
block included (see [Debug](Debug) for what still maps to the statement around it).

## Server-Side Rendering (SSR)

*Since **0.2.0-preview.1***  <!-- eq:since 0.2.0-preview.1 symbol="interface IServerPrefetch" -->

When SSR is enabled, the framework:

1. Finds the matching `[Page]` component for the route
2. Creates the component instance (with DI support)
3. Collects asset dependencies (see [Assets](Assets))
4. Collects SEO metadata (see below)
5. Renders the component tree to HTML
6. Serializes state for client-side hydration
7. Serves the complete HTML page

### Server data on the first render (`IServerPrefetch`)

A page declares the data it needs, the SSR pipeline **awaits it before building the tree**, and the
values travel to the browser so hydration sees exactly what the server rendered. The markup carries
real numbers for crawlers, and the client never flashes an empty state into a filled one.

```csharp
public sealed class HomePage : StatelessComponent, IServerPrefetch
{
    private PackageStats _stats = PackageStats.Empty;

    [ServerOnly]
    public async Task PrefetchAsync(IServiceProvider services, CancellationToken cancellationToken)
        => _stats = await services.GetRequiredService<IPackageStats>().LoadAsync(cancellationToken);

    public override VisualNode Build(ComponentContext context) => new HeroSection(_stats);
}
```

Three things decide whether this works:

- **`[ServerOnly]`** keeps the implementation out of the client bundle, whatever type declares the
  method, so it may use the whole server surface: `HttpClient`, EF, the request's own services.
  Client code that reaches such a method through the interface member it implements, or the method it
  overrides, is refused (`EQ2010`): the browser would call a member the twin does not have.
  `PrefetchAsync` fulfils `IServerPrefetch`, which only the server calls, so it builds.
  On a **class** it says the same of the whole type — a Roslyn compilation service, a hosted warm-up,
  a repository living in the web project: no module is emitted for it, so its server-only calls are
  never read as client code (0.2.0-preview.46). A component crosses whatever it is marked, and a class
  the client's code names must not carry it: the build refuses that code (`EQ2010`), for the app's own
  class as for a referenced project's.
  A class, a record or a static class no component names needs no mark at all: the build writes a
  module only for what a component reaches through what it imports, so a middleware, an endpoint or a
  configuration reader is server code by inference, and so is a `[GeneratedRegex]` the regex generator
  implements beside it. A component crosses whatever it is marked, and what of it runs on the
  server alone is a `[ServerOnly]` member or a Server Action.
- **Keep a result where the page reads it.** A field, an auto-property and a primary-constructor
  parameter the prefetch rewrites all cross, each under the name the browser's code reads it by
  (below).
- It runs **once per request, before the first build**, which is what makes it different from
  loading in a handler and calling `SetState`.
- **A stateful section is drawn with what its page loaded.** The page is built before its prefetch
  runs and again after it, and a position keeps a `StatefulComponent` from one build to the next. While
  the server loads a page's data it keeps only a component that loads data itself: any other stateful
  component the page builds, `new HeroSection(_stats)` written as a `StatefulComponent`, is built again
  with what the page holds once it has loaded, as the browser builds it.

Native hosts render locally and prefetch nothing: a Photon shell loads the same data before
constructing the tree, as an explicit call.

#### A list the page changes

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="takeServerData" src="src/eQuantic.UI.Runtime" -->

What the server loaded stays with the component it was loaded for. When the page adds, removes or
reorders components that load their own data, give each one a `Key`:

```csharp
public sealed class StockRow(string item) : StatelessComponent, IServerPrefetch
{
    private int _inStock;

    [ServerOnly]
    public async Task PrefetchAsync(IServiceProvider services, CancellationToken cancellationToken)
        => _inStock = await services.GetRequiredService<IStock>().CountAsync(item, cancellationToken);

    public override VisualNode Build(ComponentContext context) => Text($"{item}: {_inStock} in stock");
}

public sealed class StockList : StatefulComponent
{
    private List<string> _items = ["Bolts", "Nuts", "Washers"];

    public override VisualNode Build(ComponentContext context) =>
        Column(gap: Space.S3, children: [
            Button("Remove the first", onPressed: () => SetState(() => _items = [.. _items.Skip(1)])),
            .. _items.Select(item => StockRow(item, key: item)),
        ]);
}
```

- **A key moves the data with its component.** Reverse the list and each row keeps its own count.
  Remove the first row and its count goes with it.
- **Without a key, a stateless component is known by its arguments.** The rows above would still show
  their own counts, but a row the server never saw would show the count its place held. A stateful
  component stays in its place with what it loaded, as a Flutter `State` does.
- **Give a key to what a layout draws for the page in the address.** A navigation moves the address
  first and brings the next page's data after. With `key: item`, the next item's bar shows its defaults
  until its own data arrives. Without a key, a stateless one shows the last item's data beside the next
  item until then.
- **An argument is always the parent's.** When the page hands a component a new value, the component
  shows it, and keeps the rest of what it loaded.
- **A component with a key the server never saw shows its defaults**, because the browser cannot run its
  prefetch. Load its data with a Server Action and hand it in as an argument.
- **A component that leaves and comes back** with the same key and arguments shows what the server
  loaded for it.

#### Whose list it is

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="ownCopy" src="src/eQuantic.UI.Runtime" -->

A list, a dictionary or a record a component holds has one owner in the browser, as it has in .NET:

```csharp
public sealed class Crate(List<string> packed, Action onPacked) : StatefulComponent, IServerPrefetch
{
    private string _destination = "";

    [ServerOnly]
    public async Task PrefetchAsync(IServiceProvider services, CancellationToken cancellationToken)
        => _destination = await services.GetRequiredService<IStock>().DestinationAsync(cancellationToken);

    public override VisualNode Build(ComponentContext context) =>
        Button($"Pack nuts for {_destination}", onPressed: () =>
        {
            packed.Add("Nuts");
            onPacked();
        });
}
```

- **What the page hands a component is the page's own object.** `packed` above is the list the page made,
  so what the component adds to it is in the page's list too, and `onPacked` lets the page build again.
- **What the server loaded is the component's own.** Each instance that takes it gets a new one, so a line
  crossed off in one is still there in the next one that shows the same data.
- **A prefetch that writes into an argument gives the component an object of its own.** The component shows
  what the prefetch made of it, and the page's stays as the page made it, because the browser never runs a
  prefetch. Load into a field of the component, and the argument stays shared.

#### What crosses, and under which name

*Since **0.2.0-preview.60***  <!-- eq:since 0.2.0-preview.60 symbol="HydratedMemberAttribute" src="src/eQuantic.UI.Primitives" -->

The build writes down what a prefetching component carries to the browser. A source generator, which
the SDK adds to every app, reads each component as C# declares it and writes a **hydration manifest**
into the app's own assembly: one entry per value, naming the member as C# declares it. The server
writes the payload from those entries alone, and eqc writes the twin's adoption from the same ones, so
each value crosses under the name the twin declares it under, and the two halves cannot disagree.

```csharp
public sealed class StatsPage : StatelessComponent, IServerPrefetch
{
    public long Downloads { get; private set; }

    [ServerOnly]
    public async Task PrefetchAsync(IServiceProvider services, CancellationToken cancellationToken)
        => Downloads = await services.GetRequiredService<IPackageStats>().CountAsync(cancellationToken);

    public override VisualNode Build(ComponentContext context) =>
        Column(children: [Text($"{Downloads} downloads"), Quote("acme")]);
}

public sealed class Quote(string symbol) : StatelessComponent, IServerPrefetch
{
    [ServerOnly]
    public Task PrefetchAsync(IServiceProvider services, CancellationToken cancellationToken)
    {
        symbol = symbol.ToUpperInvariant();
        return Task.CompletedTask;
    }

    public override VisualNode Build(ComponentContext context) => Text(symbol);
}
```

`Downloads` crosses as `downloads`, and `symbol` as `symbol`, into a `Quote` the browser builds with
`"acme"` exactly as the server did: what it draws after hydration is `ACME`, the value the prefetch
left. A delegate does not cross, and neither does a dependency the browser resolves for itself (see
below). A property with a body of its own stores nothing, so the browser computes it again from the
values that did cross.

#### A member has the name its twin has

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class MemberNames" src="src/eQuantic.UI.Server" -->

Each member of a value that reaches the browser, in a page's state, in what a Server Action answers or on a topic, crosses
under the name the browser's code reads it by: the C# name with its first letter in lower case, whatever comes after it.

```csharp
using System.Text.Json.Serialization;

public sealed record Product(long ID, string SKU, [property: JsonPropertyName("unit_price")] decimal Price);
```

A `Product` crosses as `{"iD":"1","sKU":"tea","price":"2.5"}`, and its `ID`, its `SKU` and its `Price` answer in the browser
what they do on the server. `[JsonPropertyName]` names a member in the JSON of an API of your own, which still says
`unit_price`. A dictionary marked `[JsonExtensionData]` crosses whole, as a member of its own, and comes back a dictionary.

#### What a value computes stays behind

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="TwinWire" src="src/eQuantic.UI.Server" -->

A record or a struct of the app's own crosses with the members it was given, and without the ones it computes. The
browser rebuilds the value on the same type, whose property computes them again:

```csharp
public record OrderLine(string Name, int Quantity, decimal Price)
{
    public decimal Total => Quantity * Price;
}
```

A page that holds a `List<OrderLine>` writes the name, the quantity and the price of each line into its HTML, and no
total: `line.Total` answers in the browser what it answers on the server. What a Server Action answers and what a topic
publishes are written the same way.

- **What the value was given always crosses:** a positional parameter, a property with a `set` or an `init`, one the
  type sets as it is built (`public int Made { get; } = 7;`), and one whose accessors share a `field`.
- **Everywhere else, every member crosses:** a value held as `object`, one inside a
  class, one of a type a package brings, and one a generic component declares by its own type parameter (the `List<T>` of a
  `Feed<T>`).
- **A program of your own that calls a Server Action, or reads a topic's stream, does not receive the computed members.** Give
  it an endpoint of its own with `app.MapGet`, which writes every public property as ASP.NET Core does.

A record that derives from another arrives whole: a `long`, a `decimal`, a date or a record its base declares is read
back as that type, as the derived record's own members are.

#### A base in a class library

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class BundleHydration" src="src/eQuantic.UI.Server" -->

A component carries what a base of it loaded wherever that base is declared, in the app or in a class library the app
references, and the build writes the second beside the bundle, since the library is another assembly
([What a base of it loads](BuildFlow#what-a-base-of-it-loads)).

#### Every field is public

*Since **0.2.0-preview.43***  <!-- eq:since 0.2.0-preview.43 symbol="IsDependency" src="src/eQuantic.UI.Server" -->

The payload is written into the served HTML. A value a prefetch stores is readable by anyone who
views the page source — it stops being "server data" the moment it lands in a field.

Load what the page **displays**, and nothing else. The access token used to fetch, the connection
string behind the query, the internal id you only needed while loading: none of those belong in a
field.

A secret belongs in neither place. A `[ServerAction]` runs on the server and may **use** one — read
a token, open a connection, call an API with it — but its return value is serialized to the browser
exactly as a field is, so return the **answer** and never the secret that produced it. The rule is
the same on both sides: what crosses is what the page may show.

What does **not** travel is a **dependency**: a field whose type is an interface from outside
`System`, which the client resolves for itself — the same rule the compiler applies when it decides
a constructor parameter is a capability rather than a value. The `System` exclusion is deliberate
and not a detail: `IReadOnlyList<T>` is how a component *receives* its items, so skipping every
interface would delete state rather than protect anything.

Everything else that **can be written** travels, including a `string` nobody meant to publish, but
for a service the container hands a page, which crosses as what the page reads of it (below). A
delegate and a value that fails to serialize are left out — but read that as what it is, a robustness
rule so one bad field cannot empty the whole payload. It is **not** a protection: never rely on a
value being unserializable to keep it off the page.

#### A service crosses as what the page reads of it

*Since **0.2.0-preview.60***  <!-- eq:since 0.2.0-preview.60 symbol="ServerValueEscapes" src="src/eQuantic.UI.Generators" -->

A page is built from the request's services, and the browser builds it with none: the router
constructs a page with no arguments. So a service the container hands a page as a **class** never
crosses whole. It crosses as what the page's browser-side code reads of it: whether it is null, and the
members it reads, down to a scalar (a number, a string, a date, an enum, a GUID) or to a list, a
dictionary, a set, a sorted set, a queue, a stack or a linked list of scalars, which cross whole and
arrive as the browser's own collections. A struct and a pair are read member by member as well, since
what the server's serializer writes of one is not what the browser's code reads. A sorted one
arrives in its element type's order, as .NET's default comparer orders it: a string in the current
culture, a decimal or a date by its value. And a set or a dictionary the browser's copy would answer
differently does not cross: one holding a comparer of its own (a case-insensitive set, read through a
`ReadOnlyDictionary` or from an `ImmutableHashSet` as well), a sorted one ordered by any comparer but
its element type's default, and a set of a class of your own, whose equality nothing can read. The
server leaves that read out, keeps the rest of the value, and logs it.

```csharp
[Page("/login")]
public sealed class LoginPage(SiteIdentity? identity) : StatelessComponent
{
    public override VisualNode Build(ComponentContext context) =>
        Link(identity is null ? "/signin" : "/account",
            Text(identity is null ? "Sign in" : $"Signed in as {identity.DisplayName}"));
}
```

`identity` crosses as `{ "displayName": "Ada" }`, or as `null`: the browser draws the branch the server
drew, and the identity's `Authority`, which the page never reads, is nowhere in the HTML. The build
follows the value through a null test, a member read, a pattern, a local, a field the page keeps it
in, a member that returns it, and a component or a method of the app that receives it, whose reads
join the page's. It reads only the members the browser runs, so a value that `PrefetchAsync` or
another `[ServerOnly]` member alone reads does not cross at all.

Any other use fails the build with [EQ2114](Diagnostics), naming the page, the value and the
expression: a method called on it, the value passed where the build has no source, converted to text,
compared, enumerated, stored in a collection, read through a member a .NET type declares on a value
that does not cross whole (the `Count` of a list or a set of objects, a pair's `Value`, which the
browser answers from its own form of the type), read
through a type whose member of that name the value's own type hides (`new`), or read while the page is
constructed, before the browser has it. Decide on the server, in `PrefetchAsync` or a `[ServerOnly]` member, and keep the
result in a field; or call a `[ServerAction]` when the browser's state is an input.

The container has the last word as well. A value written whole that it hands out as a service,
registered as its own type or as an interface or a base type the value's type derives from, is left out
of the page, and the log names the member that held it and the service it is registered as: a field
typed `object` is the one place the build cannot see what a value is.

#### An object each side makes stays with it

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="HostHandRule" src="src/Shared" -->

Some of what a page keeps in a field is no data. The navigator moves the page it stands in, a form's or an editor's
controller holds what is typed on this side, and a node is what the page builds. The server's says nothing to the
browser, which has its own, so such a field does not cross, and the browser starts with the one its own code makes:

```csharp
[Page("/profile")]
public sealed class ProfilePage : StatefulComponent, IServerPrefetch
{
    private readonly FormController _form = new();
    private Navigator? _navigator;
    private string? _name;

    [ServerOnly]
    public async Task PrefetchAsync(IServiceProvider services, CancellationToken cancellationToken)
        => _name = await services.GetRequiredService<IProfiles>().NameAsync(cancellationToken);

    public override VisualNode Build(ComponentContext context)
    {
        _navigator = Navigator.Of(context);
        if (_name is not null && _form.Fields.Count == 0) _form.Add("name", _name);
        return Column(children: [
            new FormInput(_form, "name", "Name"),
            Button("Home", onPressed: () => _navigator.Go("/")),
        ]);
    }
}
```

`_name` crosses. `_form` and `_navigator` do not, and the button navigates. The server runs `Build` before the prefetch
as well, when `_name` is still null, so the form takes its field once there is a name.

The rule reads what the type is and asks for no attribute: a class of the SDK that cannot be made again from what it
answers in public stays, and so do a class of yours that derives from one, a list, an array or a tuple of them, and a
record or a class of yours that is always given one, as `record Entry(string Title, VisualNode Icon)` is. Declared
`VisualNode?`, the icon may be missing, and the record crosses. So does one that computes it, as a `Badge` property that
answers `new Text(Name)`: the browser computes it again. Every other record, struct and class of yours is data, and crosses.

What the server would write into such an object never reaches the browser, so a `PrefetchAsync` or a `[ServerOnly]`
member that fills one in fails the build with [`EQ2117`](Diagnostics). Keep what was loaded in a field of its own, as
`_name` above, and hand it to the object in `Build`. Asking one something is accepted, as `_navigator?.Location` is,
except by a method of the SDK's that takes something: `Insert(text)` answers whether it did, so one that takes an argument
is read as filling it in. The build follows the object by the names the code gives it, a local, a pattern, a loop or a
lambda's parameter, into a list or an object it keeps (`_editor.KeyBindings`), and into the private methods that only
server-only code calls. It does not follow what a method of the page hands back, what you put in a list or an object of
your own and read out of it again, a local that is given another object too, a method you hand the page itself, nor a
method the browser's code calls too, which fills the browser's own there.

#### A class of your own comes back as it was

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class ClassTwin" src="src/eQuantic.UI.Compiler" -->

A class of your own in a field is data, and what the browser holds there is an object of that class. The one the page's
own code made stays, and is given what the class shows. Where the field starts empty, one is made by the class's
constructor, as System.Text.Json makes it. Either way it has its methods, and a list behind a read-only property goes
back into the list, so what the page adds joins what the server loaded:

```csharp
public sealed class Basket
{
    private readonly List<string> _lines = new();
    public IReadOnlyList<string> Lines => _lines;
    public void Add(string line) => _lines.Add(line);
}

[Page("/basket")]
public sealed class BasketPage : StatefulComponent, IServerPrefetch
{
    private Basket? _basket;

    [ServerOnly]
    public async Task PrefetchAsync(IServiceProvider services, CancellationToken cancellationToken)
        => _basket = await services.GetRequiredService<IBaskets>().OfTodayAsync(cancellationToken);

    public override VisualNode Build(ComponentContext context) => Column(children: [
        Text($"{_basket?.Lines.Count ?? 0} lines"),
        Button("Add milk", onPressed: () => SetState(() => _basket?.Add("milk"))),
    ]);
}
```

What a class keeps to itself is not sent: a counter no public property answers with, a listener, a parameter only its
methods read. The browser's object has what its own constructor gave it. Where `PrefetchAsync` changed one of these and
the browser's code reads it, the build fails with [`EQ2021`](Diagnostics) at that line, and names the field and the
method that reads it. Show it with a public property, or keep what was loaded in a field and make the object from it in
`Build`. An entity with a private version number for its repository, on a page that draws what the entity shows, builds.
A Server Action that answers with an object of yours follows the same rule. Where `PrefetchAsync` hands the page itself
to code the build cannot read, a package's `loader.Fill(this)`, `EQ2021` is a warning on the member it may have changed.

An object the prefetch makes where it gives it, `_counter = new Counter { Title = "a" }`, is as its constructor leaves it on
both sides, so a counter only a press adds to builds. A setter that marks the object beside keeping its value, with
`_dirty = true`, is `EQ2021` where the browser reads the mark, since the browser gives the object its value through that
setter. A member that `[JsonIgnore(Condition = …)]` leaves out for being null or a default crosses all the same, or the
browser's object would keep what its constructor gave it.

Nothing sent says which class an object is. A member declared as an interface of yours starts in the browser as the
page's own code leaves it, and one that the prefetch fills and the browser reads is `EQ2021` too, as is one declared as
a class that others derive from where what the browser does depends on which it is. Declare the class.

#### A service a component takes through an interface

A component that takes an app's own service through its constructor, as an interface, gets it on every
target from one registration in `Program.cs`:

```csharp
// Program.cs
builder.Services.AddSingleton<IWalletLedger, WalletLedger>();

// The component
public sealed class WalletApp(IWalletLedger ledger) : StatefulComponent { … }
```

The server and Photon resolve it from the container. The build writes the same registration into the
browser: wherever browser code resolves `IWalletLedger`, it builds `WalletLedger` as the container does,
through its widest public constructor with each service it takes resolved the same way, and keeps one
instance for a singleton (a scoped service lives as long, since a browser session is one scope). So
`WalletLedger` crosses to the browser as any type a page reaches, and a class the browser cannot run
fails the build at the client boundary, never at hydration. A registration crosses only where the
browser resolves its service, so a service only the server uses is never compiled for the browser.

The build refuses with `EQ2116` a component that cannot work without a service the browser cannot
build: one `Program.cs` does not register, registers only as a factory or an instance, or registers more
than once. Declare the parameter as `IWalletLedger?` when the component can work without it.

### …and on a client NAVIGATION

*Since **0.2.0-preview.21***  <!-- eq:since 0.2.0-preview.21 symbol="NavigationHeader" src="src/eQuantic.UI.Server" -->

A link inside a booted app loads no new document, yet the page it opens needs the data its prefetch
loads, or it renders the empty state it was written to show while data loads, with nothing loading
it. Its head needs its own title and canonical too: a head that kept the previous document's would be,
for a crawler, one page asserting that two URLs are the same document.

So the router asks the **target route itself** for the page's data, carrying a header:

```
GET /docs/Photon        X-EQ-Navigate: 1
→ { "title": "Photon | …", "head": "<link rel=canonical …>", "state": { … } }
```

Going to the route rather than to a side endpoint is the load-bearing part: the route params, the
query and the page resolution are the ones a full load would have, because it IS the same route. A
side endpoint taking a path would have had to reimplement all three.

The state arrives through the same door the SSR payload uses, so the values an `IServerPrefetch`
loaded are in place before the first build. The head is patched **by identity**, on the attribute that names
a tag (`name`, `property`, `rel`), never appended to, or the previous page's canonical would survive
beside the new one. A failure is not fatal: the page then renders exactly what it rendered before
this existed.

**It does not draw.** `PreparePageAsync` runs the same code the shell runs minus the markup: a
client navigation has the component already and builds the tree itself, so HTML rendered here would
be HTML thrown away. Affordable once per navigation, and not at all once per hovered link, which is
what the next section is about.

### The router and the server choose the same page

*Since **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="routerDisagrees" src="src/eQuantic.UI.Runtime" -->

The server draws the page its routing resolves for a request, after whatever the app's middleware did to it;
the browser's router resolves a URL from the route table alone. When the two choose differently, a navigation
the router answers shows its page with the data the server loads for the other: a site that rewrote `/` to its
catalogue on the server saw its home page draw empty texts after a language change, and nothing said why.

So the browser compares them, at load (the page the document says the server drew) and after each client
navigation (the payload names the server's page, `"page": "CataloguePage"`). In development a different page
is an error in the console:

```
[eQuantic.UI] the server drew CataloguePage, the router chose HomePage for /. …
```

Production says nothing. `HydrationAssert` fails on it in either environment (see [Testing](Testing)).

To serve one page at another page's path, declare it there instead of rewriting the request: give the page the
route (`[Page("/")]`, or `MapPage`), or let the page the route declares draw what that host should show. A
rewrite hides the path from the route table the browser reads.

### A hovered link arrives warm

*Since **0.2.0-preview.23***  <!-- eq:since 0.2.0-preview.23 symbol="data-prefetch" src="src/eQuantic.UI.Web" -->

Pointing at an app link warms both halves of the navigation it suggests: the page bundle, and the
payload above. The click that follows makes **no request at all**.

Measured on this wiki's own site, on a large document: **172 ms → 28 ms** to the first DOM patch.

Three things have to be true:

- **A link has to invite it.** The router warms a route on hover when its link carries
  `data-prefetch`, and the framework marks every app-internal destination with it; an absolute URL is
  somebody else's server and does not carry it.
- **The warmed answer has to be FOUND.** The hover stores the payload under the key the click looks it
  up by. A cache nobody hits is worse than no cache, because it costs the request it was there to
  save, and it looks like it is working.
- **The router asks once per link** and swallows failures, so the worst case is work the click was
  about to do anyway, done slightly earlier.

What remains is the page's own build. On a big document that is most of the time, and no framework
lever shortens it: the content decides.

### A page that found nothing (`IHandleStatus`)

*Since **0.2.0-preview.13***  <!-- eq:since 0.2.0-preview.13 symbol="interface IHandleStatus" -->

A route like `/docs/{slug}` matches every slug, including the ones naming no document. The page
renders "not found", and without this the server still answers **200 OK**, so the reader sees the
right thing while every machine is told the wrong one. A crawler indexes the empty page, a link
checker calls the site healthy, and an uptime probe never notices. The failure is invisible to
exactly the things whose job is noticing.

```csharp
public sealed class DocPage : StatelessComponent, IServerPrefetch, IHandleStatus
{
    private Doc? _doc;

    [ServerOnly]
    public async Task PrefetchAsync(IServiceProvider services, CancellationToken cancellationToken)
        => _doc = await services.GetRequiredService<IDocs>().FindAsync(Slug, cancellationToken);

    public int StatusCode => _doc is null ? 404 : 200;
}
```

Read **after** the prefetch, because "does this exist" is something a page usually learns by loading
it. A page that does not implement it answers 200, so nothing written before this changes. Native
hosts have no status to answer with and ignore it; the tree is the same either way.

### SEO & Metadata

*Since **0.2.0-preview.1***  <!-- eq:since 0.2.0-preview.1 symbol="interface IHandleMetadata" -->

Components implement `IHandleMetadata` for dynamic SEO:

```csharp
public class BlogPost : StatelessComponent, IHandleMetadata
{
    public void ConfigureMetadata(SeoBuilder seo)
    {
        seo.Title("Blog Post Title")
           .Description("A summary of the post...")
           .Canonical("https://example.com/blog/post")
           .OpenGraph("type", "article")
           .Twitter("card", "summary_large_image");
    }
}
```

**SeoBuilder methods:**

| Method                      | Description             |
| --------------------------- | ----------------------- |
| `Title(string)`             | Page title              |
| `Description(string)`       | Meta description        |
| `Canonical(string)`         | Canonical URL           |
| `Alternate(string, string)` | One language's URL in the translation group (`hreflang`). Writing the same language twice REPLACES it, so a page overrides the app-wide policy for that language alone |
| `AlternateDefault(string)`  | The `x-default` URL: where a visitor whose language matched nothing lands |
| `Image(string, string?)`    | The share image. Writes `og:image` AND `twitter:image`, plus both `:alt` variants when you pass one. Forgetting the Twitter half is why a card shows up blank in half the places it is pasted |
| `Keywords(string)`          | Meta keywords           |
| `Robots(bool, bool)`        | Index/follow directives |
| `OpenGraph(string, string)` | OG property             |
| `Twitter(string, string)`   | Twitter card property   |

#### What only the server calls stays on the server

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class ServerContract" src="src/Shared/ServerContract.cs" -->

`ConfigureMetadata`, `ConfigureAssets` and `PrefetchAsync` need no mark: the interface says that only the server calls
them, so the browser gets none of their code. A method of your own that takes the builder says it with `[ServerOnly]`:

```csharp
public class BlogPost(Post post) : StatelessComponent, IHandleMetadata
{
    public void ConfigureMetadata(SeoBuilder seo) => Share(seo.Title(post.Title));

    [ServerOnly]
    private static void Share(SeoBuilder seo) => seo.Twitter("card", "summary_large_image");
}
```

An interface of your own says the same of whoever implements it: mark its method `[ServerOnly]`.

#### App-wide defaults, and a page overriding them

The shell states what every page should say unless it says otherwise; a page's own
`ConfigureMetadata` overrides it **by key**, so the two never both appear.

```csharp
builder.Services.AddUI(options => options
    .ConfigureHtmlShell(shell =>
    {
        shell.Title = "Acme";
        shell.ConfigureMetadata(seo => seo
            .Image("https://acme.test/og-default.png", "Acme")
            .Twitter("card", "summary_large_image"));
    }));
```

A page then restates only what differs, and the card type and the fallback image above survive
untouched:

```csharp
public void ConfigureMetadata(SeoBuilder seo) =>
    seo.Title("Playground")
       .Description("Write a component in C#, press Run…")
       .Canonical("https://acme.test/playground")
       .Image("https://acme.test/og-playground.png");
```

Shell metadata seeds the same collection the page writes into, so an app with a global description
and a page with its own ships **one** `<meta name="description">`, the page's.

`AddHeadTag` is still the escape hatch for genuinely raw markup (a `<link rel="icon">`, a JSON-LD
block). Anything with a metadata key belongs in `ConfigureMetadata`, or it cannot be overridden.

#### A route's title and description

A route states its document's title and description where it is declared, and a page that knows
better says so in `ConfigureMetadata`. The order is the page's own words, then its route's, then the
app's, the same on a full load and on a client navigation (*Since 0.2.0-preview.60*):

```csharp
[Page("/orders", Title = "Orders | Acme", Description = "Every order, newest first")]
[Page("/orders/archive", Title = "Archive | Acme")]
public sealed class OrdersPage : StatelessComponent { … }

app.MapPage<ReportPage>("/report", title: "Report | Acme");
```

Each route gives its own title, so a page declared at two routes is titled by the one it was reached
at.

A client navigation replaces the head's metadata as a set: every tag the metadata writes is marked,
and the next page's set takes the place of the previous one's, its translation group included, so a
description or a canonical the next page does not have does not stay behind. A page the server does
not render still answers its route's title and description on a navigation, and so does a page that
answers with a status of its own (a 404 through `IHandleStatus` for content that does not exist).

#### hreflang: one policy, every page

*Since **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="UseAlternateLinks" src="src/eQuantic.UI.Server" -->

A localized site that never says which URL is which language is a site a crawler indexes as
duplicates of one another, and it never complains: the pages rank against each other and the
translation nobody asked for is the one that shows up. The fix is `rel="alternate" hreflang`, and it
is an APP-WIDE fact, not a per-page one, so the app declares the URL policy once:

```csharp
builder.Services.AddUI(options => options
    .UseAlternateLinks(AlternateUrls.PathPrefix(), "en", "pt-BR", "es"));
```

Every page then carries the whole group:

```html
<link rel="alternate" hreflang="en" href="https://acme.test/en/pricing">
<link rel="alternate" hreflang="pt-BR" href="https://acme.test/pt-BR/pricing">
<link rel="alternate" hreflang="es" href="https://acme.test/es/pricing">
<link rel="alternate" hreflang="x-default" href="https://acme.test/en/pricing">
```

The three rules the standard imposes are enforced here rather than left to the app, because each
one fails silently when it is broken:

- **The set includes the page ITSELF.** A group that omits the current page is discarded whole, so
  a page always advertises its own language too, and every translation carries the identical set.
- **Every URL is absolute.** A relative `hreflang` looks right in the markup and is dropped by
  every crawler, so a policy that answers `/es/pricing` gets the request's scheme and host.
- **`x-default` names where a visitor who matched nothing lands.** It follows the app's own default
  culture when the middleware shared one, and otherwise the first language named.

Two URL shapes come ready, and either can be swapped for a lambda when a site spells it its own way
(a subdomain, or a slug that is simply another page):

| Policy                              | Shape                        |
| ----------------------------------- | ---------------------------- |
| `AlternateUrls.PathPrefix()`        | `/pt-BR/pricing` — the shape Google recommends; a segment that already names a culture is REPLACED, not stacked |
| `AlternateUrls.QueryString()`       | `/pricing?culture=pt-BR` — the rest of the query survives, only the culture key is replaced |
| `r => …`                            | Anything, from `r.Culture` and `r.Request`; a relative answer still gets made absolute |

```csharp
options.UseAlternateLinks(r => $"https://{r.Culture.ToLowerInvariant()}.acme.test{r.Request.Path}");
```

**Name the languages** unless the app shares its localization options through DI. The overload
almost every app uses — `app.UseRequestLocalization(o => …)` — builds its options inline and
registers nothing, so asking the container answers with the invariant default and the head comes
out empty. An app that calls `services.Configure<RequestLocalizationOptions>(…)` and then the
argumentless `app.UseRequestLocalization()` keeps one list and can leave the names out.

A page can still override one language on its own — `seo.Alternate("pt-BR", "…/precos")` replaces
the app's answer for that language and leaves the rest of the group intact, which is what makes an
app-wide policy safe to turn on for a site with a handful of translated slugs.

Nothing is emitted when the app declared no policy, or when it has a single language: a translation
group of one asserts the page exists in no other language, which is a claim, not an absence.

The recommended way to register UI features is within the `AddUI` fluent block:

```csharp
builder.Services.AddUI(options =>
{
    options
        .UseChartJs()
        .UseApexCharts()
        .ScanAssembly(typeof(Program).Assembly);
});
```

Middleware order:

```csharp
app.UseStaticFiles();
app.UseRouting();
app.MapUI();               // SPA fallback + Package endpoints (last)
```
