# Routen und Navigation

> 🌐 Diese Seite auf: [English](Routing) · [Português](Routing-pt-BR) · [Español](Routing-es) · [Français](Routing-fr) · **Deutsch**

Eine Seite ist eine Klasse mit einer Route. Der Wechsel von einer Seite zur anderen geschieht im
Browser, ohne neu zu laden, und eine Seite, die über einen Link erreicht wird, bekommt ihre Daten auf
dieselbe Weise wie eine Seite, deren Adresse eingetippt wurde. Diese Seite behandelt Routen und ihre
Parameter, Links, das Navigieren aus dem Code, den Rahmen um jede Seite und die Seite, die nichts
findet.

## Eine Route ist ein Attribut

```csharp
[Page("/todos")]
public sealed class TodoListPage : StatefulComponent
{
    public override VisualNode Build(ComponentContext context) => Text("Todos", TypeRole.Title);
}
```

Der Build findet jedes `[Page]`, also gibt es keine Routentabelle, die mit den Seiten Schritt halten
muss, und `app.MapUI()` in `Program.cs` liefert sie alle aus. Eine Seite kann mehrere Routen tragen,
je ein `[Page]`, und einen Titel für den Tab des Browsers:

```csharp
[Page("/about", Title = "About")]
[Page("/about-us")]
public sealed class AboutPage : StatelessComponent
{
    public override VisualNode Build(ComponentContext context) => Text("A todo list.");
}
```

## Parameter und der Query-String

Eine Route verwendet die Syntax von ASP.NET Core, Einschränkungen eingeschlossen. Die Seite liest aus
ihrem Kontext, was die Route erfasst hat:

```csharp
[Page("/todos/{id:int}")]
public sealed class TodoPage : StatelessComponent
{
    public override VisualNode Build(ComponentContext context) =>
        Text($"Todo {context.Route.Param("id")}");
}
```

`/todos/3` öffnet diese Seite, und `/todos/abc` erfüllt die Einschränkung `int` nicht, also antwortet
es mit 404. `Param` gibt den Text des Parameters zurück, oder `null`, wenn die Route keinen solchen
Parameter hat.

Der Query-String wird auf dieselbe Weise gelesen. `/todos?filter=done` ergibt hier `"done"`:

```csharp
var filter = context.Route.Query("filter");
var shown = filter == "done" ? _items.Where(item => item.Done) : _items;
```

## Links

```csharp
Link("/todos/1", Text("Buy milk"))
```

Ein `Link` ist ein echter Anker, also öffnet er sich in einem neuen Tab, lässt sich kopieren und wird
von einer Suchmaschine verfolgt. Innerhalb der App übernimmt der Router den Klick: Die Seite wechselt,
ohne neu zu laden, und der Zurück-Button des Browsers funktioniert wie gewohnt. Auf einen Link zu
zeigen startet das Laden der Seite, zu der er führt, sodass der Klick, der folgt, meist sofort
beantwortet wird. Ein Link zu einer anderen Website verlässt die App, wie es jeder Link tut.

`current: true` markiert den Link, der auf die angezeigte Seite zeigt. Assistive Technik sagt ihn an,
und ein Menü kann ihn anders zeichnen:

```csharp
Link("/about", Text("About"), current: true)
```

## Navigieren aus dem Code

Wenn die Seite entscheidet, wohin es geht, etwa nach einer Server Action, navigiert sie mit
`Navigator.Of(context)`:

```csharp
private async Task AddAndOpen(ComponentContext context)
{
    var id = await Add(_title);                    // eine Server Action, die die neue ID zurückgibt
    Navigator.Of(context).Go($"/todos/{id}");
}

// In Build:
Button("Add and open", onPressed: () => _ = AddAndOpen(context))
```

`Navigator.Of` nimmt den Kontext, den `Build` übergeben bekommen hat, also sitzt ein Handler, der
navigiert, entweder in `Build`, als Lambda, oder er erhält den Kontext, wie `AddAndOpen` es tut. Ein
kürzerer Fall:

```csharp
Button("Back to the list", onPressed: () => Navigator.Of(context).Go("/todos"))
```

## Daten für eine Seite mit Parametern

Eine Seite lädt ihre Daten auf dem Server, vor ihrem ersten Rendern, über `IServerPrefetch`
([Wo Ihr Code läuft](WhereCodeRuns-de#daten-beim-ersten-rendern-iserverprefetch)). Auf einer Seite mit
Parametern liest der Prefetch sie aus den Diensten der Anfrage:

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

- **Der Prefetch läuft bei jeder Ankunft.** Beim ersten Laden läuft er, bevor der Server das HTML
  schreibt. Kommt der Leser über einen Link an, fragt der Router dieselbe Route in einer Anfrage nach
  den Daten der Seite, und der Prefetch läuft für sie, sodass die Seite in beiden Fällen mit ihren
  Daten gebaut wird.
- **`IHandleStatus` liefert den HTTP-Status.** Eine Route wie `/todos/{id:int}` passt auf IDs, die
  nicht existieren. Ohne `StatusCode` würde der Server für sie 200 antworten und „There is no todo 99“
  zeigen, was ein Leser versteht und eine Suchmaschine als echte Seite indexiert. Damit lautet die
  Antwort 404.

## Ein Rahmen um jede Seite: Layouts

Ein Rahmen, den alle Seiten teilen, etwa ein Menü oder ein Header, ist ein Layout. Es wird einmal
deklariert:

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

Das Layout nimmt die Seite als `body` und platziert sie. Es bleibt auf dem Bildschirm, während der
Leser zwischen Seiten wechselt, und nur `body` ändert sich, also behält ein zustandsbehaftetes Layout
seinen Zustand (ein offen gelassenes Menü bleibt offen). `Navigator.Of(context).Location` ist der Pfad
der angezeigten Seite, ohne den Query-String, und so markiert das Layout seinen aktuellen Link.

`StartsWith` nimmt hier absichtlich einen `StringComparison`. Ohne ihn vergleicht .NET nach der
aktuellen Kultur, was der Browser nicht kann, und der Build hält mit `EQ1004` an. Übergeben Sie für
Pfade `StringComparison.Ordinal`.

## Seiten, die einen angemeldeten Leser verlangen

`[Authorize]` an einer Seite verlangt einen angemeldeten Besucher, oder eine Rolle oder eine
Richtlinie, bevor die Seite ausgeliefert oder ihre Daten geladen werden:

```csharp
[Page("/admin")]
[Authorize(Roles = "Admin")]
public sealed class AdminPage : StatelessComponent
{
    public override VisualNode Build(ComponentContext context) => Text("Admin");
}
```

[Sicherheit](Security-de) erklärt, was es bewacht, die Server Actions der Seite eingeschlossen, und
[Anmeldung](SignIn-de) baut die Seite, auf der sich der Besucher anmeldet.

## Mehr

- Eine Route, die in `Program.cs` neben den anderen Endpunkten der App deklariert wird statt an der
  Klasse: [`MapPage`](ServerIntegration-de#mappage-eine-route-neben-jedem-anderen-endpunkt-deklariert).
- Die Sprache in der Adresse, `/pt-BR/todos`:
  [Lokalisierung](Localization-de#die-sprache-reitet-auf-der-url).
- Titel und Beschreibung jeder Route für Suchmaschinen:
  [Server-Integration](ServerIntegration-de#seo-und-metadaten).
