# Tutorial: eine Aufgabenliste

> 🌐 Diese Seite auf: [English](Tutorial) · [Português](Tutorial-pt-BR) · [Español](Tutorial-es) · [Français](Tutorial-fr) · **Deutsch**

Dieses Tutorial baut eine Aufgabenliste, in der sich jede Person anmeldet und eine eigene Liste
führt. Unterwegs verwendet es alles, was eine typische App braucht: Daten, die auf dem Server
gehalten werden, eine Seite, die mit ihren Daten ankommt, Server Actions, die sie ändern, eine
eigene Komponente und eine Anmeldung. Es dauert etwa eine halbe Stunde, und die App läuft am Ende
jedes Schritts.

## 1. Die App anlegen

```bash
dotnet new install eQuantic.UI.Templates
```

```bash
dotnet new equantic-app -n Todos
```

```bash
cd Todos && dotnet run
```

Die eigene Seite der Vorlage liegt unter der Adresse, die `dotnet run` ausgibt.
[Erste Schritte](GettingStarted-de) geht sie durch. Alles Folgende fügt diesem Projekt Dateien
hinzu.

## 2. Die Aufgaben auf dem Server halten

Legen Sie `Data/TodoStore.cs` an:

```csharp
namespace Todos.Data;

public sealed record TodoItem(int Id, string Title, bool Done);

// Die Aufgabenliste jedes Besitzers, im Speicher gehalten: genug, um die App auszuprobieren. Eine echte App hält sie in einer Datenbank.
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

Es ist gewöhnliches .NET. Das `lock` steht da, weil der Server viele Anfragen gleichzeitig
beantwortet, und das ist hier in Ordnung: Nur der Server wird diese Klasse ausführen. Die Seite
erreicht sie über Server Actions und ihren Prefetch, sodass der Build sie nie für den Browser
kompiliert ([Wo Ihr Code läuft](WhereCodeRuns-de)).

Registrieren Sie sie in `Program.cs`, vor `var app = builder.Build();`, mit `using Todos.Data;` am
Anfang:

```csharp
builder.Services.AddSingleton<TodoStore>();
```

Eine Instanz für die ganze App, sodass die Listen so lange leben wie der Server.

## 3. Eine Zeile der Liste

Legen Sie `Components/TodoRow.cs` an:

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
        Key = $"todo-{todo.Id}";   // der Reconciler folgt der Aufgabe, nicht der Position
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

- **Eine eigene Komponente** ist eine Klasse mit einem `Build`, wie das `StatTile` der Vorlage. Der
  Build schreibt aus ihrem Konstruktor eine `TodoRow(...)`-Factory, sodass die Seite sie so
  verwendet, wie sie `Button` verwendet.
- **Die Zeile hält keinen Zustand.** Sie zeigt eine Aufgabe und meldet, wann sie gedrückt wurde; die
  Seite besitzt die Liste und entscheidet, was ein Druck bewirkt.
- **`Key`** benennt die Zeile nach ihrer Aufgabe. Wenn eine Aufgabe gelöscht wird, behalten die
  Zeilen danach ihre eigene Identität, statt dass jede den Platz ihrer Nachbarin einnimmt.

## 4. Die Seite

Legen Sie `Pages/TodosPage.cs` an:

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

    // Wessen Liste das ist. Alle teilen sich eine, bis die App eine Anmeldung hat.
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

Starten Sie die App und öffnen Sie `/todos`. Fügen Sie ein paar Aufgaben hinzu, haken Sie eine ab,
löschen Sie eine und laden Sie dann die Seite neu: Die Liste kommt so zurück, wie Sie sie verlassen
haben, weil der Server sie hält.

Was jeder Teil tut:

- **`TodoStore store`** kommt aus den Diensten des Servers, wie in jeder ASP.NET-Core-Klasse. Nur
  der Code des Servers verwendet ihn: der Prefetch und die Actions.
- **`PrefetchAsync`** lädt die Liste, bevor die Seite gezeichnet wird, sodass sie im HTML ankommt,
  und der Browser beginnt mit demselben `_todos`, ohne Ladezustand.
- **`AddTodo`, `SetDone` und `DeleteTodo` sind Server Actions.** Sie laufen auf dem Server, und die
  Seite ruft sie mit `await` auf, als wären sie lokale Methoden.
- **`Add`, `Toggle` und `Delete` laufen im Browser.** Jede ruft eine Action auf, wartet auf den
  Server und ändert dann den Zustand der Seite mit `SetState`, das die Seite erneut zeichnet.
- **`Owner()`** ist `[ServerOnly]`: Nur der Code des Servers ruft es auf. Vorerst bekommt jeder
  Besucher dieselbe Liste; der nächste Schritt ändert das.

## 5. Anmelden, und eine Liste für jede Person

Fügen Sie die Anmeldung zu `Program.cs` hinzu, mit
`using Microsoft.AspNetCore.Authentication.Cookies;` am Anfang. Vor `var app = builder.Build();`:

```csharp
var accounts = new Accounts();
accounts.Register("ana@example.com", "Ana", "correct horse");   // ein Demokonto
builder.Services.AddSingleton(accounts);

builder.Services
    .AddAuthentication(CookieAuthenticationDefaults.AuthenticationScheme)
    .AddCookie(options => options.LoginPath = "/login");
builder.Services.AddAuthorization();
```

Und nach `app.UseStaticFiles();`:

```csharp
app.UseAuthentication();
app.UseAuthorization();
```

Legen Sie `Data/Accounts.cs` an, das von jedem Passwort einen Hash speichert, nie das Passwort:

```csharp
using Microsoft.AspNetCore.Identity;

namespace Todos.Data;

public sealed record Account(string Email, string Name, string PasswordHash);

// Die Benutzer der App, im Speicher gehalten wie die Aufgaben.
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

Legen Sie `Pages/LoginPage.cs` an:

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

[Anmeldung](SignIn-de) erklärt diese Seite Zeile für Zeile. Jetzt verlangt die Aufgabenseite einen
angemeldeten Besucher, hält die Liste jedes Besuchers getrennt und lässt ihn sich abmelden. Fügen
Sie in `Pages/TodosPage.cs` am Anfang `using System.Security.Claims;` und
`using Microsoft.AspNetCore.Authentication;` hinzu, und markieren Sie dann die Seite:

```csharp
[Page("/todos", Title = "Todos")]
[Authorize]
public sealed class TodosPage(TodoStore store) : StatefulComponent, IServerPrefetch
```

Ersetzen Sie `Owner()`, und fügen Sie die Abmelde-Action und ihren Handler hinzu:

```csharp
[ServerAction]
public Task SignOut() => GetService<IHttpContextAccessor>()!.HttpContext!.SignOutAsync();

// Wessen Liste das ist: die des angemeldeten Besuchers.
[ServerOnly]
private string Owner() =>
    GetService<IHttpContextAccessor>()!.HttpContext!.User.FindFirst(ClaimTypes.Email)!.Value;

private async Task SignOutAndLeave(ComponentContext context)
{
    await SignOut();
    Navigator.Of(context).Go("/login");
}
```

Und geben Sie `Build` eine letzte Zeile, nach der Anzahl:

```csharp
Button("Sign out", Variant.Outline, onPressed: () => _ = SignOutAndLeave(context)),
```

Starten Sie die App und öffnen Sie `/todos`. Sie werden zu `/login` geschickt. Melden Sie sich als
`ana@example.com` an, mit dem Passwort `correct horse`, und Sie sind zurück auf `/todos`, mit einer
Liste, die allein Ana gehört. Jede Action, die die Seite aufruft, wird von demselben `[Authorize]`
bewacht: Ruft sie jemand auf, der nicht angemeldet ist, antwortet sie mit 401, ohne zu laufen.

## 6. Wie es weitergeht

- Bringen Sie die App auf einen Server: [Deployment](Deploy-de).
- Testen Sie `TodoRow` ohne Browser: [Komponententests](Testing-de).
- Geben Sie jeder Aufgabe ihre eigene Seite, `/todos/{id}`: [Routen und Navigation](Routing-de).
- Validieren Sie eine neue Aufgabe, bevor sie hinzugefügt wird, mit eigenen Regeln:
  [Formulare](Forms-de).
- Halten Sie die Listen in einer Datenbank: Der Store ist die einzige Klasse, die sich ändert, da
  die Seite ihn nur über ihre Actions und ihren Prefetch erreicht.
