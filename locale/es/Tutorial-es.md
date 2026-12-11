# Tutorial: una lista de tareas

> 🌐 Esta página en: [English](Tutorial) · [Português](Tutorial-pt-BR) · **Español** · [Français](Tutorial-fr) · [Deutsch](Tutorial-de)

Este tutorial construye una lista de tareas en la que cada persona inicia sesión y guarda una lista
propia. Por el camino usa todo lo que necesita una app típica: datos guardados en el servidor, una
página que llega con sus datos, Server Actions que los cambian, un componente tuyo y un inicio de
sesión. Lleva una media hora, y la app corre al final de cada paso.

## 1. Crear la app

```bash
dotnet new install eQuantic.UI.Templates
```

```bash
dotnet new equantic-app -n Todos
```

```bash
cd Todos && dotnet run
```

La página propia de la plantilla está en la dirección que imprime `dotnet run`.
[Primeros pasos](GettingStarted-es) la recorre. Todo lo que sigue añade archivos a este proyecto.

## 2. Guardar las tareas en el servidor

Crea `Data/TodoStore.cs`:

```csharp
namespace Todos.Data;

public sealed record TodoItem(int Id, string Title, bool Done);

// La lista de tareas de cada propietario, guardada en memoria: basta para probar la app. Una app real las guarda en una base de datos.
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

Es .NET corriente. El `lock` está ahí porque el servidor responde muchas peticiones a la vez, y aquí
eso está bien: solo el servidor ejecutará esta clase. La página llega a ella a través de Server
Actions y de su prefetch, así que el build nunca la compila para el navegador
([Dónde corre tu código](WhereCodeRuns-es)).

Regístrala en `Program.cs`, antes de `var app = builder.Build();`, con `using Todos.Data;` al
principio:

```csharp
builder.Services.AddSingleton<TodoStore>();
```

Una sola instancia para toda la app, así que las listas viven tanto como el servidor.

## 3. Una fila de la lista

Crea `Components/TodoRow.cs`:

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
        Key = $"todo-{todo.Id}";   // el reconciliador sigue a la tarea, no a la posición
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

- **Un componente tuyo** es una clase con un `Build`, como el `StatTile` de la plantilla. El build
  escribe una factory `TodoRow(...)` a partir de su constructor, así que la página lo usa como usa
  `Button`.
- **No guarda estado.** La fila muestra una tarea y avisa cuando se pulsa; la lista es de la página,
  que decide qué hace una pulsación.
- **`Key`** da a la fila el nombre de su tarea. Cuando se elimina una tarea, las filas que la siguen
  conservan su propia identidad, en vez de ocupar cada una el lugar de su vecina.

## 4. La página

Crea `Pages/TodosPage.cs`:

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

    // De quién es esta lista. Todos comparten una hasta que la app tenga inicio de sesión.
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

Ejecuta la app y abre `/todos`. Añade algunas tareas, marca una, elimina una y después recarga la
página: la lista vuelve tal como la dejaste, porque la guarda el servidor.

Qué hace cada parte:

- **`TodoStore store`** sale de los servicios del servidor, como en cualquier clase de ASP.NET Core.
  Solo lo usa el código del servidor: el prefetch y las acciones.
- **`PrefetchAsync`** carga la lista antes de que se dibuje la página, así que llega en el HTML, y
  el navegador parte del mismo `_todos` sin estado de carga.
- **`AddTodo`, `SetDone` y `DeleteTodo` son Server Actions.** Corren en el servidor, y la página las
  llama con `await` como si fueran métodos locales.
- **`Add`, `Toggle` y `Delete` corren en el navegador.** Cada uno llama a una acción, espera al
  servidor y después cambia el estado de la página con `SetState`, que vuelve a dibujar la página.
- **`Owner()`** es `[ServerOnly]`: solo lo llama el código del servidor. Por ahora cada visitante
  recibe la misma lista; el siguiente paso cambia eso.

## 5. Iniciar sesión, y una lista para cada persona

Añade el inicio de sesión a `Program.cs`, con `using Microsoft.AspNetCore.Authentication.Cookies;`
al principio. Antes de `var app = builder.Build();`:

```csharp
var accounts = new Accounts();
accounts.Register("ana@example.com", "Ana", "correct horse");   // una cuenta de demostración
builder.Services.AddSingleton(accounts);

builder.Services
    .AddAuthentication(CookieAuthenticationDefaults.AuthenticationScheme)
    .AddCookie(options => options.LoginPath = "/login");
builder.Services.AddAuthorization();
```

Y después de `app.UseStaticFiles();`:

```csharp
app.UseAuthentication();
app.UseAuthorization();
```

Crea `Data/Accounts.cs`, que guarda un hash de cada contraseña, nunca la contraseña:

```csharp
using Microsoft.AspNetCore.Identity;

namespace Todos.Data;

public sealed record Account(string Email, string Name, string PasswordHash);

// Los usuarios de la app, guardados en memoria como las tareas.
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

Crea `Pages/LoginPage.cs`:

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

[Inicio de sesión](SignIn-es) explica esta página línea por línea. Ahora la página de tareas pide un
visitante con sesión iniciada, mantiene separada la lista de cada visitante y le deja cerrar sesión.
En `Pages/TodosPage.cs`, añade `using System.Security.Claims;` y
`using Microsoft.AspNetCore.Authentication;` al principio, y después marca la página:

```csharp
[Page("/todos", Title = "Todos")]
[Authorize]
public sealed class TodosPage(TodoStore store) : StatefulComponent, IServerPrefetch
```

Sustituye `Owner()`, y añade la acción de cierre de sesión y su manejador:

```csharp
[ServerAction]
public Task SignOut() => GetService<IHttpContextAccessor>()!.HttpContext!.SignOutAsync();

// De quién es esta lista: del visitante con sesión iniciada.
[ServerOnly]
private string Owner() =>
    GetService<IHttpContextAccessor>()!.HttpContext!.User.FindFirst(ClaimTypes.Email)!.Value;

private async Task SignOutAndLeave(ComponentContext context)
{
    await SignOut();
    Navigator.Of(context).Go("/login");
}
```

Y dale a `Build` una última línea, después del recuento:

```csharp
Button("Sign out", Variant.Outline, onPressed: () => _ = SignOutAndLeave(context)),
```

Ejecuta la app y abre `/todos`. Te envía a `/login`. Inicia sesión como `ana@example.com`, con la
contraseña `correct horse`, y vuelves a `/todos`, con una lista que es solo de Ana. Cada acción que
llama la página está protegida por el mismo `[Authorize]`: si la llama alguien que no ha iniciado
sesión, responde 401 sin ejecutarse.

## 6. Adónde ir a partir de aquí

- Ponla en un servidor: [Despliegue](Deploy-es).
- Prueba `TodoRow` sin navegador: [Pruebas de componentes](Testing-es).
- Da a cada tarea su propia página, `/todos/{id}`: [Rutas y navegación](Routing-es).
- Valida una tarea nueva antes de añadirla, con reglas propias: [Formularios](Forms-es).
- Guarda las listas en una base de datos: el almacén es la única clase que cambia, ya que la página
  solo llega a él a través de sus acciones y de su prefetch.
