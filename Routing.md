# Routes and Navigation

> 🌐 This page in: **English** · [Português](Routing-pt-BR) · [Español](Routing-es) · [Français](Routing-fr) · [Deutsch](Routing-de)

A page is a class with a route. Moving from one page to another happens in the browser, without
reloading, and a page reached through a link gets its data the same way as a page reached by typing
its address. This page covers routes and their parameters, links, navigating from code, the frame
around every page, and the page that finds nothing.

## A route is an attribute

```csharp
[Page("/todos")]
public sealed class TodoListPage : StatefulComponent
{
    public override VisualNode Build(ComponentContext context) => Text("Todos", TypeRole.Title);
}
```

The build finds every `[Page]`, so there is no route table to keep in step with the pages, and
`app.MapUI()` in `Program.cs` serves them all. A page may carry several routes, one `[Page]` each, and
a title for the browser's tab:

```csharp
[Page("/about", Title = "About")]
[Page("/about-us")]
public sealed class AboutPage : StatelessComponent
{
    public override VisualNode Build(ComponentContext context) => Text("A todo list.");
}
```

## Parameters and the query string

A route uses ASP.NET Core's syntax, constraints included. The page reads what the route matched from
its context:

```csharp
[Page("/todos/{id:int}")]
public sealed class TodoPage : StatelessComponent
{
    public override VisualNode Build(ComponentContext context) =>
        Text($"Todo {context.Route.Param("id")}");
}
```

`/todos/3` opens this page, and `/todos/abc` does not match the `int` constraint, so it answers 404.
`Param` returns the text of the parameter, or `null` when the route has no such parameter.

The query string is read the same way. `/todos?filter=done` gives `"done"` here:

```csharp
var filter = context.Route.Query("filter");
var shown = filter == "done" ? _items.Where(item => item.Done) : _items;
```

## Links

```csharp
Link("/todos/1", Text("Buy milk"))
```

A `Link` is a real anchor, so it opens in a new tab, can be copied, and is followed by a search engine.
Inside the app, the router takes the click: the page changes without reloading, and the browser's
back button works as usual. Pointing at a link starts loading the page it leads to, so the click that
follows is usually answered at once. A link to another site leaves the app as any link does.

`current: true` marks the link that points at the page being shown. Assistive technology announces
it, and a menu can draw it differently:

```csharp
Link("/about", Text("About"), current: true)
```

## Navigating from code

When the page decides where to go, after a Server Action for instance, it navigates with
`Navigator.Of(context)`:

```csharp
private async Task AddAndOpen(ComponentContext context)
{
    var id = await Add(_title);                    // a Server Action that returns the new id
    Navigator.Of(context).Go($"/todos/{id}");
}

// In Build:
Button("Add and open", onPressed: () => _ = AddAndOpen(context))
```

`Navigator.Of` takes the context that `Build` was handed, so a handler that navigates either sits in
`Build`, as a lambda, or receives the context, as `AddAndOpen` does. A shorter case:

```csharp
Button("Back to the list", onPressed: () => Navigator.Of(context).Go("/todos"))
```

## Data for a page with parameters

A page loads its data on the server before its first render, through `IServerPrefetch`
([Where Your Code Runs](WhereCodeRuns#data-on-the-first-render-iserverprefetch)). On a page with
parameters, the prefetch reads them from the request's services:

```csharp
[Page("/todos/{id:int}")]
public sealed class TodoPage(TodoBoard board) : StatelessComponent, IServerPrefetch, IHandleStatus
{
    private TodoItem? _item;

    [ServerOnly]
    public Task PrefetchAsync(IServiceProvider services, CancellationToken cancellationToken)
    {
        var id = int.Parse(services.GetRequiredService<RouteValues>().Param("id")!);
        _item = board.Find(id);
        return Task.CompletedTask;
    }

    public int StatusCode => _item is null ? 404 : 200;

    public override VisualNode Build(ComponentContext context) =>
        _item is null
            ? Text($"There is no todo {context.Route.Param("id")}.")
            : Column(gap: Space.S2, children: [
                Text(_item.Title, TypeRole.Title),
                Text(_item.Done ? "Done" : "Still to do"),
            ]);
}
```

- **The prefetch runs on every arrival.** On the first load it runs before the server writes the
  HTML. When the reader arrives through a link, the router asks the same route for the page's data
  in one request, and the prefetch runs for it, so the page builds with its data either way.
- **`IHandleStatus` gives the HTTP status.** A route like `/todos/{id:int}` matches ids that do not
  exist. Without `StatusCode` the server would answer 200 for those and show "There is no todo 99",
  which a reader understands and a search engine indexes as a real page. With it, the answer is 404.

## One frame around every page: layouts

A frame that every page shares, such as a menu or a header, is a layout. It is declared once:

```csharp
// Program.cs
builder.Services.AddUI(options => options
    .ScanAssembly(typeof(Program).Assembly)
    .UseLayout<AppLayout>());
```

```csharp
public sealed class AppLayout(VisualNode body) : StatelessComponent
{
    public override VisualNode Build(ComponentContext context)
    {
        var here = Navigator.Of(context).Location;

        return Column(gap: Space.S4, children: [
            Row(gap: Space.S4, children: [
                Link("/todos", Text("Todos"), current: here.StartsWith("/todos", StringComparison.Ordinal)),
                Link("/about", Text("About"), current: here == "/about"),
            ]),
            body,
        ]);
    }
}
```

The layout takes the page as `body` and places it. It stays on screen while the reader moves between
pages, and only `body` changes, so a stateful layout keeps its state (a menu left open stays open).
`Navigator.Of(context).Location` is the path of the page being shown, without the query string, which
is how the layout marks its current link.

`StartsWith` takes a `StringComparison` here on purpose. Without one, .NET compares by the current
culture, which the browser cannot do, and the build stops with `EQ1004`. Pass
`StringComparison.Ordinal` for paths.

## Pages that need a signed-in reader

`[Authorize]` on a page asks for a signed-in visitor, or for a role or a policy, before the page is
served or its data loaded:

```csharp
[Page("/admin")]
[Authorize(Roles = "Admin")]
public sealed class AdminPage : StatelessComponent
{
    public override VisualNode Build(ComponentContext context) => Text("Admin");
}
```

[Security](Security) explains what it guards, the page's Server Actions included, and
[Signing In](SignIn) builds the page where the visitor signs in.

## More

- A route declared in `Program.cs` beside the app's other endpoints, rather than on the class:
  [`MapPage`](ServerIntegration#mappage-a-route-declared-beside-every-other-endpoint).
- The language in the address, `/pt-BR/todos`: [Localization](Localization#the-language-rides-the-url).
- The title and description of each route for search engines: [Server Integration](ServerIntegration#seo--metadata).
