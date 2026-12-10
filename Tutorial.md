# Tutorial: a Todo List

> 🌐 This page in: **English** · [Português](Tutorial-pt-BR) · [Español](Tutorial-es) · [Français](Tutorial-fr) · [Deutsch](Tutorial-de)

This tutorial builds a todo list where each person signs in and keeps a list of their own. On the way
it uses everything a typical app needs: data kept on the server, a page that arrives with its data,
Server Actions that change it, a component of your own, and a sign-in. It takes about half an hour,
and the app runs at the end of every step.

## 1. Create the app

```bash
dotnet new install eQuantic.UI.Templates
```

```bash
dotnet new equantic-app -n Todos
```

```bash
cd Todos && dotnet run
```

The template's own page is at the address `dotnet run` prints. [Getting Started](GettingStarted)
walks through it. Everything below adds files to this project.

## 2. Keep the todos on the server

Create `Data/TodoStore.cs`:

```csharp
namespace Todos.Data;

public sealed record TodoItem(int Id, string Title, bool Done);

// Every owner's todo list, kept in memory: enough to try the app. A real app keeps them in a database.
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

It is ordinary .NET. The `lock` is there because the server answers many requests at once, and that is
fine here: only the server will run this class. The page reaches it through Server Actions and its
prefetch, so the build never compiles it for the browser
([Where Your Code Runs](WhereCodeRuns)).

Register it in `Program.cs`, before `var app = builder.Build();`, with `using Todos.Data;` at the top:

```csharp
builder.Services.AddSingleton<TodoStore>();
```

One instance for the whole app, so the lists live as long as the server does.

## 3. A row of the list

Create `Components/TodoRow.cs`:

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
        Key = $"todo-{todo.Id}";   // the reconciler follows the todo, not the position
    }

    public TodoItem Todo { get; init; }
    public Action OnToggle { get; init; }
    public Action OnDelete { get; init; }

    public override VisualNode Build(ComponentContext context) =>
        Row(gap: Space.S3, cross: CrossAlign.Center, children: [
            Checkbox(Todo.Done, onChanged: OnToggle, label: Todo.Title),
            Spacer(),
            Button("Delete", Variant.Ghost, onPressed: OnDelete),
        ]);
}
```

- **A component of your own** is a class with a `Build`, like the template's `StatTile`. The build
  writes a `TodoRow(...)` factory from its constructor, so the page uses it as it uses `Button`.
- **It holds no state.** The row shows a todo and says when it was pressed; the page owns the list
  and decides what a press does.
- **`Key`** names the row after its todo. When a todo is deleted, the rows after it keep their own
  identity instead of each taking its neighbour's place.

## 4. The page

Create `Pages/TodosPage.cs`:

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

    // Whose list this is. Everyone shares one until the app has a sign-in.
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
                TextInput(_title, value => SetState(() => _title = value), label: "New todo"),
                Button("Add", onPressed: () => _ = Add()),
            ]),
            .. _todos.Select(todo => TodoRow(todo, () => _ = Toggle(todo), () => _ = Delete(todo))),
            Text(left == 1 ? "1 left" : $"{left} left", TypeRole.Caption),
        ]);
    }
}
```

Run the app and open `/todos`. Add a few todos, check one, delete one, then reload the page: the list
comes back as you left it, because the server keeps it.

What each part does:

- **`TodoStore store`** comes from the server's services, as in any ASP.NET Core class. Only the
  server's code uses it: the prefetch and the actions.
- **`PrefetchAsync`** loads the list before the page is drawn, so it arrives in the HTML, and the
  browser starts from the same `_todos` with no loading state.
- **`AddTodo`, `SetDone` and `DeleteTodo` are Server Actions.** They run on the server, and the page
  calls them with `await` as if they were local methods.
- **`Add`, `Toggle` and `Delete` run in the browser.** Each one calls an action, waits for the server,
  then changes the page's state with `SetState`, which draws the page again.
- **`Owner()`** is `[ServerOnly]`: only the server's code calls it. For now every visitor gets the same
  list; the next step changes that.

## 5. Sign in, and a list for each person

Add the sign-in to `Program.cs`, with `using Microsoft.AspNetCore.Authentication.Cookies;` at the top.
Before `var app = builder.Build();`:

```csharp
var accounts = new Accounts();
accounts.Register("ana@example.com", "Ana", "correct horse");   // a demo account
builder.Services.AddSingleton(accounts);

builder.Services
    .AddAuthentication(CookieAuthenticationDefaults.AuthenticationScheme)
    .AddCookie(options => options.LoginPath = "/login");
builder.Services.AddAuthorization();
```

And after `app.UseStaticFiles();`:

```csharp
app.UseAuthentication();
app.UseAuthorization();
```

Create `Data/Accounts.cs`, which keeps a hash of each password, never the password:

```csharp
using Microsoft.AspNetCore.Identity;

namespace Todos.Data;

public sealed record Account(string Email, string Name, string PasswordHash);

// The app's users, kept in memory like the todos.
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

Create `Pages/LoginPage.cs`:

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

[Signing In](SignIn) explains this page line by line. Now the todo page asks for a signed-in visitor,
keeps each visitor's list apart, and lets them sign out. In `Pages/TodosPage.cs`, add
`using System.Security.Claims;` and `using Microsoft.AspNetCore.Authentication;` at the top, then mark
the page:

```csharp
[Page("/todos", Title = "Todos")]
[Authorize]
public sealed class TodosPage(TodoStore store) : StatefulComponent, IServerPrefetch
```

Replace `Owner()`, and add the sign-out action and its handler:

```csharp
[ServerAction]
public Task SignOut() => GetService<IHttpContextAccessor>()!.HttpContext!.SignOutAsync();

// Whose list this is: the signed-in visitor's.
[ServerOnly]
private string Owner() =>
    GetService<IHttpContextAccessor>()!.HttpContext!.User.FindFirst(ClaimTypes.Email)!.Value;

private async Task SignOutAndLeave(ComponentContext context)
{
    await SignOut();
    Navigator.Of(context).Go("/login");
}
```

And give `Build` a last line, after the count:

```csharp
Button("Sign out", Variant.Outline, onPressed: () => _ = SignOutAndLeave(context)),
```

Run the app and open `/todos`. It sends you to `/login`. Sign in as `ana@example.com`, with the
password `correct horse`, and you are back at `/todos`, with a list that is Ana's alone. Every action
the page calls is guarded by the same `[Authorize]`: called by somebody who is not signed in, it
answers 401 without running.

## 6. Where to go from here

- Put it on a server: [Deploying](Deploy).
- Test `TodoRow` without a browser: [Testing](Testing).
- Give each todo its own page, `/todos/{id}`: [Routes and Navigation](Routing).
- Validate a new todo before it is added, with rules of its own: [Forms](Forms).
- Keep the lists in a database: the store is the only class that changes, since the page reaches it
  only through its actions and its prefetch.
