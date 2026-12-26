# Where Your Code Runs

> 🌐 This page in: **English** · [Português](WhereCodeRuns-pt-BR) · [Español](WhereCodeRuns-es) · [Français](WhereCodeRuns-fr) · [Deutsch](WhereCodeRuns-de)

A page is one C# class, and it runs in two places. The server runs it to write the first HTML, and
the browser runs it from then on, as JavaScript the build compiled from your C#. Most of what you
write runs in the browser, which is why pressing a button needs no round trip. What must stay on the
server (a database, a file, a secret, a call to another service) goes in a method you mark, and the
build checks the line between the two for you.

This page says what runs where, what the browser cannot run, and how the browser reaches the server.
The [glossary](#glossary) at the end defines the words the rest of the documentation uses for it.

## A page's two halves

```mermaid
sequenceDiagram
  participant B as Browser
  participant S as Server
  B->>S: GET /notes
  S->>S: renders the page
  S-->>B: HTML and state
  B->>B: hydrates
  B->>B: runs the page
  B->>S: a Server Action
  S-->>B: its result
```

1. **The server renders.** On the first request the server builds the page and writes it as HTML.
   The page is on screen before any script loads, and a search engine reads it as it is.
2. **The browser hydrates.** The page's JavaScript builds the same tree from the same state and
   attaches the handlers to the HTML already there. Nothing is drawn twice.
3. **The browser runs the page.** From then on a handler runs in the browser, `SetState` builds the
   page again there, and the router moves between pages there. The server hears from the page only
   when the page calls a Server Action.

## What the browser runs

Most of C# runs in the browser: classes, records, structs, generics, pattern matching, LINQ,
`async`/`await`, collections, string interpolation, dates, and `decimal`, exactly.
[Supported C# Features](SupportedFeatures) lists it construct by construct.

What does not is what a browser has no equivalent for. The build stops at the line that uses it, with
a diagnostic that names the code:

| In code that runs in the browser | The build says | Do instead |
|---|---|---|
| `File`, `Directory` (`System.IO`) | `EQ2112` | read the file in a Server Action |
| `HttpClient` (`System.Net.Http`) | `EQ2103` | call the other service from a Server Action |
| Entity Framework, `System.Data` | `EQ2102` | query in a Server Action |
| `Thread`, `Monitor`, `Mutex` | `EQ2104` | `await` a `Task` |
| `.Result` or `.Wait()` on a task | `EQ2004` | `await` it |
| `typeof(Note).Name` and other reflection | `EQ2004` | `nameof(Note)`, or do it on the server |

A click handler that reads a file:

```csharp
private void Open() => SetState(() => _text = File.ReadAllText("draft.txt"));
```

stops the build here:

```text
Pages/DraftPage.cs(9,51): error EQ2112: 'System.IO.File' (file-system access) is not available in a client component. Move this to a [ServerAction].
```

The check belongs to the build, so the mistake shows up on your machine, with a line number, rather
than on a visitor's screen. [Diagnostics](Diagnostics) explains every code.

## Server code: `[ServerAction]`

A method marked `[ServerAction]` runs on the server, and the page calls it like any other method:

```csharp
[Page("/notes")]
public sealed class NotesPage(NoteStore store) : StatefulComponent
{
    private List<Note> _notes = [];

    // Runs on the server. The browser gets a call, never the body.
    [ServerAction]
    public Task<List<Note>> LoadNotes() => store.ListAsync();

    private async Task Reload()
    {
        var notes = await LoadNotes();
        SetState(() => _notes = notes);
    }

    public override VisualNode Build(ComponentContext context) =>
        Column(gap: Space.S2, children: [
            Button("Reload", onPressed: () => _ = Reload()),
            .. _notes.Select(note => Text(note.Title)),
        ]);
}
```

- **The call is a request.** In the browser, the build replaces the method's body with a request to
  the server, which runs the real method and sends the result back as JSON. So what an action takes
  and returns must be data: records, lists, strings, numbers, dates.
- **The body never reaches the browser**, so it may use all of .NET: a database, files, `HttpClient`,
  configuration, secrets.
- **Only what you mark can be called.** The server answers a method marked `[ServerAction]` and
  nothing else, and an `[Authorize]` on the action or its page is checked before it runs
  ([Security](Security)). `app.MapUI()` in `Program.cs` answers the calls, and the template has no other line for them.
- **Each call is a round trip**, so an action is for what needs the server. Sorting a list the page
  already has, or checking that a field is filled in, belongs in the browser.

### When an action fails

An action that throws, or that the server refuses because the visitor may not call it, throws in the
page, at the `await`. Catch it there and show something of your own:

```csharp
private string? _error;

private async Task Reload()
{
    try
    {
        var notes = await LoadNotes();
        SetState(() => { _notes = notes; _error = null; });
    }
    catch (Exception)
    {
        SetState(() => _error = "The notes could not be loaded. Try again.");
    }
}
```

The exception's own message stays in the server's log. Outside the `Development` environment the
browser is told only that the request failed, so a stack trace never reaches a visitor.

### Stopping an action

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="cancellationTokens" src="src/eQuantic.UI.Compiler" -->

An action that takes a `CancellationToken` gets the request's, as a controller or a minimal API does. Cancel the one the
page passes, and the call ends in the browser and the work stops on the server. A search that asks at each key stops the
question before it:

```csharp
private CancellationTokenSource? _asking;

[ServerAction]
public Task<List<Customer>> Find(string name, CancellationToken cancellationToken) =>
    _customers.FindAsync(name, cancellationToken);

private async Task Search(string name)
{
    _asking?.Cancel();
    var asking = _asking = new CancellationTokenSource();
    try
    {
        var found = await Find(name, asking.Token);
        SetState(() => _found = found);
    }
    catch (OperationCanceledException)
    {
        // A newer search took this one's place.
    }
}
```

- The `await` throws an `OperationCanceledException`, as a cancelled call does in .NET, so catch it before any other
  exception.
- The server cancels the action's token too when the visitor closes or reloads the page, or the browser stops waiting
  ([How long the browser waits](Security#how-long-the-browser-waits)). Hand the token on to what the action calls: a
  query that never sees it runs to its end.
- An action that ends this way with an `OperationCanceledException` is not logged as a failure, nor is one whose read or
  write of the closed connection throws an `IOException`. One that throws anything else is.

### Services in an action

A page is built on the server from the request's services, the way a controller is. A service the
browser must never see, such as one that holds a database or reads files, reaches an action in one of
two ways:

```csharp
// Program.cs
builder.Services.AddScoped<NoteStore>();

// The page takes the class through its constructor, and only its actions use it.
public sealed class NotesPage(NoteStore store) : StatefulComponent
{
    [ServerAction]
    public Task<List<Note>> LoadNotes() => store.ListAsync();

    public override VisualNode Build(ComponentContext context) => Text("Notes");
}
```

```csharp
// Or the action asks for it where it needs it, by its class or its interface.
[ServerAction]
public Task<List<Note>> LoadNotes() => GetService<INoteStore>()!.ListAsync();
```

In the browser the page is built without its constructor's arguments, so `store` is there only for
the actions and for `PrefetchAsync` (below). Calling it from a handler or from `Build` fails the build
with `EQ2114`, which says what to do instead.

Avoid taking a server-side service through the constructor **as an interface**. A component that takes
an interface gets it on every target, the browser included: that is how a [capability](Capabilities),
or a service of yours written to run in the browser, reaches a page. The build then compiles the
interface's implementation for the browser too, and a store that reads files fails the build with
`EQ2112`, in the store's file rather than the page's.

## Data on the first render: `IServerPrefetch`

A page that shows data as it opens loads it on the server, before the first render:

```csharp
[Page("/notes")]
public sealed class NotesPage(NoteStore store) : StatefulComponent, IServerPrefetch
{
    private List<Note> _notes = [];

    [ServerOnly]
    public async Task PrefetchAsync(IServiceProvider services, CancellationToken cancellationToken)
        => _notes = await store.ListAsync();

    public override VisualNode Build(ComponentContext context) =>
        Column(gap: Space.S2, children: [.. _notes.Select(note => Text(note.Title))]);
}
```

The server waits for `PrefetchAsync`, writes the HTML with the notes in it, and sends `_notes` along
with the page. The browser starts from the same list: no empty state, no spinner, no second request.

What crosses is what the prefetch wrote into the page's fields and properties, each under its name.
Keep a page's state in fields: a value worked out inside `Build` is worked out again in the browser,
from the fields. [Server Integration](ServerIntegration#server-data-on-the-first-render-iserverprefetch)
has the details, including what crosses of a service the page holds.

## Code only the server calls: `[ServerOnly]`

`PrefetchAsync` above is marked `[ServerOnly]`. The build leaves it out of the browser's JavaScript, so
it may use anything .NET offers. The rule of thumb:

- the **page** calls it: `[ServerAction]`;
- the **server** calls it (a prefetch, work done while the request is rendered): `[ServerOnly]`.

A `[ServerOnly]` member called from the page's own code fails the build with `EQ2010`, since the
browser has no copy of it. On a class, `[ServerOnly]` says the same of the whole type. A class that no
page uses needs no mark at all: the build compiles for the browser only what a page reaches.

## Glossary

The words the documentation uses for all of this:

- **Component**: a C# class that derives from `StatelessComponent` or `StatefulComponent` and returns
  what it shows from `Build`.
- **Page**: a component with a route, `[Page("/notes")]`.
- **Client code**, **client component**: code that runs in the browser. The diagnostics say "client
  component".
- **Server Action**: a method marked `[ServerAction]`, which runs on the server and is called from the
  browser.
- **`[ServerOnly]`**: a member or a class the build leaves out of the browser.
- **SSR**, server-side rendering: the server writing a page's first HTML.
- **Hydration**: the browser taking over that HTML: building the same tree from the same state and
  attaching the handlers, without drawing it again.
- **Prefetch**: the data a page loads on the server before its first render (`IServerPrefetch`).
- **Twin**: the JavaScript the build writes for one of your C# classes. The page's twin is the page as
  the browser runs it.
- **eqc**: the compiler that writes the twins. It reads your C# with Roslyn, the engine of the C#
  compiler itself, writes TypeScript, and the SDK bundles that into JavaScript during `dotnet build`.
  The `EQ` diagnostics are its.
- **Vocabulary**: the nodes, styles and tokens every component is built from (`Box`, `Row`, `Text`,
  `BoxStyle`, `Space`), the same on every target.
- **Realizer**: what turns a component's tree into what a target shows. The web realizer writes HTML
  and CSS, [Photon](Photon)'s draws pixels, and the [email](EmailRealizer) realizer writes an email.
- **Lowering**: the realizer's step that turns one node of the tree, a `Box` or a `Text`, into the
  target's own: an HTML element and its CSS classes, on the web.
- **Atomic CSS**: the CSS the web realizer writes, one small class per style value, shared by every
  element that uses it.
- **Capability**: a device feature (the camera, the location, the network) as an interface a
  component takes through its constructor. Each host answers it, or answers `null`
  ([Capabilities](Capabilities)).
- **Photon**: the experimental engine that draws the same components as a native app.
- **Shell**: Photon's host on one platform (macOS, iOS, Android, Windows): the window, input, text and
  accessibility.
- **Hot reload**: `dotnet watch` applying an edit to the running app without restarting it
  ([Debug](Debug)).
