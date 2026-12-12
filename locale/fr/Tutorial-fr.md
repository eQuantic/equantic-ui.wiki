# Tutoriel : une liste de tâches

> 🌐 Cette page en : [English](Tutorial) · [Português](Tutorial-pt-BR) · [Español](Tutorial-es) · **Français** · [Deutsch](Tutorial-de)

Ce tutoriel construit une liste de tâches où chaque personne se connecte et garde sa propre liste. En
chemin, il utilise tout ce dont une app typique a besoin : des données gardées sur le serveur, une
page qui arrive avec ses données, des Server Actions qui les modifient, un composant à vous, et une
connexion. Il prend environ une demi-heure, et l'app tourne à la fin de chaque étape.

## 1. Créer l'app

```bash
dotnet new install eQuantic.UI.Templates
```

```bash
dotnet new equantic-app -n Todos
```

```bash
cd Todos && dotnet run
```

La page propre au modèle est à l'adresse qu'affiche `dotnet run`. [Premiers pas](GettingStarted-fr)
la parcourt. Tout ce qui suit ajoute des fichiers à ce projet.

## 2. Garder les tâches sur le serveur

Créez `Data/TodoStore.cs` :

```csharp
namespace Todos.Data;

public sealed record TodoItem(int Id, string Title, bool Done);

// La liste de tâches de chaque propriétaire, gardée en mémoire : de quoi essayer l'app. Une vraie app les garde dans une base de données.
public sealed class TodoStore
{
    private readonly Dictionary<string, List<TodoItem>> _lists = [];
    private int _lastId;

    public List<TodoItem> List(string owner)
    {
        lock (_lists) return [.. ListOf(owner)];
    }

    public TodoItem Add(string owner, string title)
    {
        lock (_lists)
        {
            var item = new TodoItem(++_lastId, title, false);
            ListOf(owner).Add(item);
            return item;
        }
    }

    public void SetDone(string owner, int id, bool done)
    {
        lock (_lists)
        {
            var list = ListOf(owner);
            var at = list.FindIndex(item => item.Id == id);
            if (at >= 0) list[at] = list[at] with { Done = done };
        }
    }

    public void Delete(string owner, int id)
    {
        lock (_lists) ListOf(owner).RemoveAll(item => item.Id == id);
    }

    private List<TodoItem> ListOf(string owner) =>
        _lists.TryGetValue(owner, out var list) ? list : _lists[owner] = [];
}
```

C'est du .NET ordinaire. Le `lock` est là parce que le serveur répond à de nombreuses requêtes à la
fois, et ici c'est sans problème : seul le serveur exécutera cette classe. La page l'atteint par des
Server Actions et par son prefetch, donc le build ne la compile jamais pour le navigateur
([Où tourne votre code](WhereCodeRuns-fr)).

Enregistrez-la dans `Program.cs`, avant `var app = builder.Build();`, avec `using Todos.Data;` en
haut :

```csharp
builder.Services.AddSingleton<TodoStore>();
```

Une seule instance pour toute l'app, donc les listes vivent aussi longtemps que le serveur.

## 3. Une ligne de la liste

Créez `Components/TodoRow.cs` :

```csharp
using eQuantic.UI.Components;
using eQuantic.UI.Primitives;
using Todos.Data;

namespace Todos.Components;

public sealed class TodoRow : StatelessComponent
{
    public TodoRow(TodoItem todo, Action onToggle, Action onDelete)
    {
        Todo = todo;
        OnToggle = onToggle;
        OnDelete = onDelete;
        Key = $"todo-{todo.Id}";   // le réconciliateur suit la tâche, pas la position
    }

    public TodoItem Todo { get; init; }
    public Action OnToggle { get; init; }
    public Action OnDelete { get; init; }

    public override VisualNode Build(ComponentContext context) =>
        Row(gap: Space.S3, cross: CrossAlign.Center, children: [
            Checkbox(Todo.Done, onChanged: OnToggle, title: Todo.Title),
            Spacer(),
            Button("Delete", Variant.Ghost, onPressed: OnDelete),
        ]);
}
```

- **Un composant à vous** est une classe avec un `Build`, comme le `StatTile` du modèle. Le build
  écrit une factory `TodoRow(...)` à partir de son constructeur, donc la page l'utilise comme elle
  utilise `Button`.
- **Il ne détient aucun état.** La ligne affiche une tâche et dit quand on a appuyé dessus ; la page
  détient la liste et décide de ce que fait un appui.
- **`Key`** nomme la ligne d'après sa tâche. Quand une tâche est supprimée, les lignes qui la suivent
  gardent leur propre identité au lieu de prendre chacune la place de sa voisine.

## 4. La page

Créez `Pages/TodosPage.cs` :

```csharp
using eQuantic.UI.Components;
using eQuantic.UI.Primitives;
using Todos.Data;

namespace Todos.Pages;

[Page("/todos", Title = "Todos")]
public sealed class TodosPage(TodoStore store) : StatefulComponent, IServerPrefetch
{
    private List<TodoItem> _todos = [];
    private string _title = "";

    [ServerOnly]
    public Task PrefetchAsync(IServiceProvider services, CancellationToken cancellationToken)
    {
        _todos = store.List(Owner());
        return Task.CompletedTask;
    }

    [ServerAction]
    public Task<TodoItem> AddTodo(string title) => Task.FromResult(store.Add(Owner(), title));

    [ServerAction]
    public Task SetDone(int id, bool done)
    {
        store.SetDone(Owner(), id, done);
        return Task.CompletedTask;
    }

    [ServerAction]
    public Task DeleteTodo(int id)
    {
        store.Delete(Owner(), id);
        return Task.CompletedTask;
    }

    // À qui appartient cette liste. Tout le monde en partage une tant que l'app n'a pas de connexion.
    [ServerOnly]
    private string Owner() => "everyone";

    private async Task Add()
    {
        if (string.IsNullOrWhiteSpace(_title)) return;
        var added = await AddTodo(_title.Trim());
        SetState(() =>
        {
            _todos = [.. _todos, added];
            _title = "";
        });
    }

    private async Task Toggle(TodoItem todo)
    {
        await SetDone(todo.Id, !todo.Done);
        SetState(() => _todos = [.. _todos.Select(t => t.Id == todo.Id ? t with { Done = !t.Done } : t)]);
    }

    private async Task Delete(TodoItem todo)
    {
        await DeleteTodo(todo.Id);
        SetState(() => _todos = [.. _todos.Where(t => t.Id != todo.Id)]);
    }

    public override VisualNode Build(ComponentContext context)
    {
        var left = _todos.Count(t => !t.Done);

        return Column(gap: Space.S4, children: [
            Text("Todos", TypeRole.Title),
            Row(gap: Space.S2, cross: CrossAlign.End, children: [
                TextInput(_title, value => SetState(() => _title = value), title: "New todo"),
                Button("Add", onPressed: () => _ = Add()),
            ]),
            .. _todos.Select(todo => TodoRow(todo, () => _ = Toggle(todo), () => _ = Delete(todo))),
            Text(left == 1 ? "1 left" : $"{left} left", TypeRole.Caption),
        ]);
    }
}
```

Lancez l'app et ouvrez `/todos`. Ajoutez quelques tâches, cochez-en une, supprimez-en une, puis
rechargez la page : la liste revient telle que vous l'avez laissée, parce que le serveur la garde.

Ce que fait chaque partie :

- **`TodoStore store`** vient des services du serveur, comme dans n'importe quelle classe
  ASP.NET Core. Seul le code du serveur l'utilise : le prefetch et les actions.
- **`PrefetchAsync`** charge la liste avant que la page ne soit dessinée, donc elle arrive dans le
  HTML, et le navigateur part du même `_todos` sans état de chargement.
- **`AddTodo`, `SetDone` et `DeleteTodo` sont des Server Actions.** Elles tournent sur le serveur, et
  la page les appelle avec `await` comme s'il s'agissait de méthodes locales.
- **`Add`, `Toggle` et `Delete` tournent dans le navigateur.** Chacune appelle une action, attend le
  serveur, puis change l'état de la page avec `SetState`, qui dessine la page à nouveau.
- **`Owner()`** est `[ServerOnly]` : seul le code du serveur l'appelle. Pour l'instant, chaque
  visiteur reçoit la même liste ; l'étape suivante change cela.

## 5. Se connecter, et une liste pour chaque personne

Ajoutez la connexion à `Program.cs`, avec `using Microsoft.AspNetCore.Authentication.Cookies;` en
haut. Avant `var app = builder.Build();` :

```csharp
var accounts = new Accounts();
accounts.Register("ana@example.com", "Ana", "correct horse");   // un compte de démonstration
builder.Services.AddSingleton(accounts);

builder.Services
    .AddAuthentication(CookieAuthenticationDefaults.AuthenticationScheme)
    .AddCookie(options => options.LoginPath = "/login");
builder.Services.AddAuthorization();
```

Et après `app.UseStaticFiles();` :

```csharp
app.UseAuthentication();
app.UseAuthorization();
```

Créez `Data/Accounts.cs`, qui garde un hash de chaque mot de passe, jamais le mot de passe :

```csharp
using Microsoft.AspNetCore.Identity;

namespace Todos.Data;

public sealed record Account(string Email, string Name, string PasswordHash);

// Les utilisateurs de l'app, gardés en mémoire comme les tâches.
public sealed class Accounts
{
    private static readonly PasswordHasher<Account> Hasher = new();
    private readonly List<Account> _accounts = [];

    public void Register(string email, string name, string password)
    {
        var account = new Account(email, name, "");
        _accounts.Add(account with { PasswordHash = Hasher.HashPassword(account, password) });
    }

    public Account? Check(string email, string password)
    {
        var account = _accounts.FirstOrDefault(a => string.Equals(a.Email, email, StringComparison.OrdinalIgnoreCase));
        return account is not null
            && Hasher.VerifyHashedPassword(account, account.PasswordHash, password) != PasswordVerificationResult.Failed
            ? account
            : null;
    }
}
```

Créez `Pages/LoginPage.cs` :

```csharp
using System.Security.Claims;
using eQuantic.UI.Components;
using eQuantic.UI.Primitives;
using Microsoft.AspNetCore.Authentication;
using Microsoft.AspNetCore.Authentication.Cookies;
using Todos.Data;

namespace Todos.Pages;

[Page("/login", Title = "Sign in")]
[AllowAnonymous]
public sealed class LoginPage : StatefulComponent
{
    private readonly FormController _form = new();

    public LoginPage()
    {
        _form.Add("email", rules: [Rules.Required(), Rules.Email()]);
        _form.Add("password", rules: [Rules.Required()]);
        _form.Changed += () => SetState(() => { });
    }

    [ServerAction]
    public async Task<bool> SignIn(string email, string password)
    {
        var account = GetService<Accounts>()!.Check(email, password);
        if (account is null) return false;

        var identity = new ClaimsIdentity(
            [new Claim(ClaimTypes.Name, account.Name), new Claim(ClaimTypes.Email, account.Email)],
            CookieAuthenticationDefaults.AuthenticationScheme);
        await GetService<IHttpContextAccessor>()!.HttpContext!.SignInAsync(new ClaimsPrincipal(identity));
        return true;
    }

    private async Task Submit(ComponentContext context)
    {
        var signedIn = await SignIn(_form.Field("email")!.Value, _form.Field("password")!.Value);
        if (!signedIn)
        {
            _form.ApplyServerErrors([new FieldError("password", "That email and password do not match.")]);
            return;
        }

        var back = context.Route.Query("ReturnUrl");
        var local = back is not null && back.StartsWith('/') && !back.StartsWith("//", StringComparison.Ordinal);
        Navigator.Of(context).Go(local ? back! : "/todos");
    }

    public override VisualNode Build(ComponentContext context) =>
        Column(gap: Space.S3, children: [
            Text("Sign in", TypeRole.Title),
            new FormInput(_form, "email", "Email"),
            new FormInput(_form, "password", "Password") { Obscure = true },
            new FormSubmit(_form, "Sign in", () => Submit(context)),
        ]);
}
```

[Connexion](SignIn-fr) explique cette page ligne par ligne. Maintenant, la page des tâches demande un
visiteur connecté, garde la liste de chaque visiteur à part, et lui permet de se déconnecter. Dans
`Pages/TodosPage.cs`, ajoutez `using System.Security.Claims;` et
`using Microsoft.AspNetCore.Authentication;` en haut, puis marquez la page :

```csharp
[Page("/todos", Title = "Todos")]
[Authorize]
public sealed class TodosPage(TodoStore store) : StatefulComponent, IServerPrefetch
```

Remplacez `Owner()`, et ajoutez l'action de déconnexion et son gestionnaire :

```csharp
[ServerAction]
public Task SignOut() => GetService<IHttpContextAccessor>()!.HttpContext!.SignOutAsync();

// À qui appartient cette liste : au visiteur connecté.
[ServerOnly]
private string Owner() =>
    GetService<IHttpContextAccessor>()!.HttpContext!.User.FindFirst(ClaimTypes.Email)!.Value;

private async Task SignOutAndLeave(ComponentContext context)
{
    await SignOut();
    Navigator.Of(context).Go("/login");
}
```

Et donnez à `Build` une dernière ligne, après le décompte :

```csharp
Button("Sign out", Variant.Outline, onPressed: () => _ = SignOutAndLeave(context)),
```

Lancez l'app et ouvrez `/todos`. Elle vous envoie vers `/login`. Connectez-vous en tant que
`ana@example.com`, avec le mot de passe `correct horse`, et vous voilà de retour sur `/todos`, avec
une liste qui n'appartient qu'à Ana. Chaque action que la page appelle est gardée par le même
`[Authorize]` : appelée par quelqu'un qui n'est pas connecté, elle répond 401 sans s'exécuter.

## 6. Où aller ensuite

- Mettez-la sur un serveur : [Déploiement](Deploy-fr).
- Testez `TodoRow` sans navigateur : [Tests de composants](Testing-fr).
- Donnez à chaque tâche sa propre page, `/todos/{id}` : [Routes et navigation](Routing-fr).
- Validez une nouvelle tâche avant qu'elle ne soit ajoutée, avec ses propres règles :
  [Formulaires](Forms-fr).
- Gardez les listes dans une base de données : le store est la seule classe qui change, puisque la
  page ne l'atteint qu'à travers ses actions et son prefetch.
