# Routes et navigation

> 🌐 Cette page en : [English](Routing) · [Português](Routing-pt-BR) · [Español](Routing-es) · **Français** · [Deutsch](Routing-de)

Une page est une classe avec une route. Passer d'une page à une autre se fait dans le navigateur, sans
recharger, et une page atteinte par un lien reçoit ses données de la même façon qu'une page atteinte
en tapant son adresse. Cette page couvre les routes et leurs paramètres, les liens, la navigation
depuis le code, le cadre autour de chaque page, et la page qui ne trouve rien.

## Une route est un attribut

```csharp
[Page("/todos")]
public sealed class TodoListPage : StatefulComponent
{
    public override VisualNode Build(ComponentContext context) => Text("Todos", TypeRole.Title);
}
```

Le build trouve chaque `[Page]`, il n'y a donc aucune table de routes à tenir en phase avec les pages,
et `app.MapUI()` dans `Program.cs` les sert toutes. Une page peut porter plusieurs routes, un `[Page]`
pour chacune, et un titre pour l'onglet du navigateur :

```csharp
[Page("/about", Title = "About")]
[Page("/about-us")]
public sealed class AboutPage : StatelessComponent
{
    public override VisualNode Build(ComponentContext context) => Text("A todo list.");
}
```

## Les paramètres et la query string

Une route utilise la syntaxe d'ASP.NET Core, contraintes comprises. La page lit dans son contexte ce
que la route a reconnu :

```csharp
[Page("/todos/{id:int}")]
public sealed class TodoPage : StatelessComponent
{
    public override VisualNode Build(ComponentContext context) =>
        Text($"Todo {context.Route.Param("id")}");
}
```

`/todos/3` ouvre cette page, et `/todos/abc` ne respecte pas la contrainte `int`, donc la réponse est
un 404. `Param` renvoie le texte du paramètre, ou `null` quand la route n'a pas de tel paramètre.

La query string se lit de la même façon. `/todos?filter=done` donne ici `"done"` :

```csharp
var filter = context.Route.Query("filter");
var shown = filter == "done" ? _items.Where(item => item.Done) : _items;
```

## Les liens

```csharp
Link("/todos/1", Text("Buy milk"))
```

Un `Link` est une vraie ancre, il s'ouvre donc dans un nouvel onglet, peut être copié, et un moteur de
recherche le suit. À l'intérieur de l'app, le routeur prend le clic en charge : la page change sans
recharger, et le bouton retour du navigateur fonctionne comme d'habitude. Pointer un lien commence à
charger la page vers laquelle il mène, si bien que le clic qui suit obtient d'ordinaire sa réponse
aussitôt. Un lien vers un autre site quitte l'app comme le fait n'importe quel lien.

`current: true` marque le lien qui pointe vers la page affichée. Les technologies d'assistance
l'annoncent, et un menu peut le dessiner différemment :

```csharp
Link("/about", Text("About"), current: true)
```

## Naviguer depuis le code

Quand la page décide où aller, après une Server Action par exemple, elle navigue avec
`Navigator.Of(context)` :

```csharp
private async Task AddAndOpen(ComponentContext context)
{
    var id = await Add(_title);                    // une Server Action qui renvoie le nouvel id
    Navigator.Of(context).Go($"/todos/{id}");
}

// Dans Build :
Button("Add and open", onPressed: () => _ = AddAndOpen(context))
```

`Navigator.Of` prend le contexte que `Build` a reçu, donc un gestionnaire qui navigue soit se trouve
dans `Build`, sous forme de lambda, soit reçoit le contexte, comme le fait `AddAndOpen`. Un cas plus
court :

```csharp
Button("Back to the list", onPressed: () => Navigator.Of(context).Go("/todos"))
```

## Les données d'une page avec paramètres

Une page charge ses données sur le serveur avant son premier rendu, par `IServerPrefetch`
([Où tourne votre code](WhereCodeRuns-fr#les-données-au-premier-rendu--iserverprefetch)). Sur une
page avec paramètres, le prefetch les lit dans les services de la requête :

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

- **Le prefetch tourne à chaque arrivée.** Au premier chargement, il tourne avant que le serveur
  n'écrive le HTML. Quand le lecteur arrive par un lien, le routeur demande à la même route les
  données de la page en une seule requête, et le prefetch tourne pour elle, si bien que la page se
  construit avec ses données dans les deux cas.
- **`IHandleStatus` donne le statut HTTP.** Une route comme `/todos/{id:int}` correspond à des ids qui
  n'existent pas. Sans `StatusCode`, le serveur répondrait 200 pour ceux-là et afficherait « There is
  no todo 99 », ce qu'un lecteur comprend et qu'un moteur de recherche indexe comme une vraie page.
  Avec lui, la réponse est 404.

## Un cadre autour de chaque page : les layouts

Un cadre que toutes les pages partagent, comme un menu ou un en-tête, est un layout. Il se déclare une
seule fois :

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

Le layout reçoit la page comme `body` et la place. Il reste à l'écran pendant que le lecteur passe
d'une page à l'autre, et seul `body` change, donc un layout avec état garde son état (un menu laissé
ouvert reste ouvert). `Navigator.Of(context).Location` est le chemin de la page affichée, sans la
query string, et c'est ainsi que le layout marque son lien courant.

`StartsWith` reçoit ici un `StringComparison` exprès. Sans lui, .NET compare selon la culture
courante, ce que le navigateur ne sait pas faire, et le build s'arrête avec `EQ1004`. Passez
`StringComparison.Ordinal` pour les chemins.

## Les pages qui exigent un lecteur connecté

`[Authorize]` sur une page demande un visiteur connecté, ou un rôle ou une politique, avant que la
page ne soit servie ou que ses données ne soient chargées :

```csharp
[Page("/admin")]
[Authorize(Roles = "Admin")]
public sealed class AdminPage : StatelessComponent
{
    public override VisualNode Build(ComponentContext context) => Text("Admin");
}
```

[Sécurité](Security-fr) explique ce qu'il garde, les Server Actions de la page comprises, et
[Connexion](SignIn-fr) construit la page où le visiteur se connecte.

## Pour aller plus loin

- Une route déclarée dans `Program.cs` à côté des autres points de terminaison de l'app, plutôt que
  sur la classe :
  [`MapPage`](ServerIntegration-fr#mappage--une-route-déclarée-à-côté-de-tout-autre-point-de-terminaison).
- La langue dans l'adresse, `/pt-BR/todos` :
  [Localisation](Localization-fr#la-langue-voyage-dans-lurl).
- Le titre et la description de chaque route pour les moteurs de recherche :
  [Intégration serveur](ServerIntegration-fr#seo-et-métadonnées).
