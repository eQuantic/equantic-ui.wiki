# Tutorial: uma lista de tarefas

> 🌐 Esta página em: [English](Tutorial) · **Português** · [Español](Tutorial-es) · [Français](Tutorial-fr) · [Deutsch](Tutorial-de)

Este tutorial constrói uma lista de tarefas em que cada pessoa faz login e mantém uma lista só sua.
No caminho, ele usa tudo de que um app típico precisa: dados guardados no servidor, uma página que
chega com os dados dela, Server Actions que os alteram, um componente seu e um login. Leva cerca de
meia hora, e o app roda ao fim de cada passo.

## 1. Crie o app

```bash
dotnet new install eQuantic.UI.Templates
```

```bash
dotnet new equantic-app -n Todos
```

```bash
cd Todos && dotnet run
```

A página do próprio template está no endereço que o `dotnet run` imprime.
[Primeiros Passos](GettingStarted-pt-BR) a explica parte por parte. Tudo o que vem abaixo adiciona
arquivos a este projeto.

## 2. Guarde as tarefas no servidor

Crie `Data/TodoStore.cs`:

```csharp
namespace Todos.Data;

public sealed record TodoItem(int Id, string Title, bool Done);

// A lista de tarefas de cada dono, guardada em memória: basta para experimentar o app. Um app de verdade as guarda num banco de dados.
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

É .NET comum. O `lock` está ali porque o servidor responde a muitas requisições ao mesmo tempo, e
isso não é problema aqui: só o servidor vai rodar esta classe. A página a alcança pelas Server
Actions e pelo prefetch dela, então o build nunca a compila para o browser
([Onde o seu código roda](WhereCodeRuns-pt-BR)).

Registre-a no `Program.cs`, antes de `var app = builder.Build();`, com `using Todos.Data;` no topo:

```csharp
builder.Services.AddSingleton<TodoStore>();
```

Uma instância para o app inteiro, então as listas vivem enquanto o servidor viver.

## 3. Uma linha da lista

Crie `Components/TodoRow.cs`:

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
        Key = $"todo-{todo.Id}";   // o reconciliador segue a tarefa, não a posição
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

- **Um componente seu** é uma classe com um `Build`, como o `StatTile` do template. O build escreve
  uma factory `TodoRow(...)` a partir do construtor dele, então a página o usa como usa o `Button`.
- **Ele não guarda estado.** A linha mostra uma tarefa e avisa quando foi apertada; a página é dona
  da lista e decide o que fazer quando ela é apertada.
- **`Key`** nomeia a linha pela tarefa dela. Quando uma tarefa é excluída, as linhas depois dela
  mantêm a própria identidade, em vez de cada uma tomar o lugar da vizinha.

## 4. A página

Crie `Pages/TodosPage.cs`:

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

    // De quem é esta lista. Todos compartilham uma só até o app ter login.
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

Rode o app e abra `/todos`. Adicione algumas tarefas, marque uma, exclua uma e então recarregue a
página: a lista volta como você a deixou, porque o servidor a guarda.

O que cada parte faz:

- **`TodoStore store`** vem dos serviços do servidor, como em qualquer classe ASP.NET Core. Só o
  código do servidor o usa: o prefetch e as actions.
- **`PrefetchAsync`** carrega a lista antes de a página ser desenhada, então ela chega no HTML, e o
  browser começa do mesmo `_todos`, sem estado de carregamento.
- **`AddTodo`, `SetDone` e `DeleteTodo` são Server Actions.** Elas rodam no servidor, e a página as
  chama com `await` como se fossem métodos locais.
- **`Add`, `Toggle` e `Delete` rodam no browser.** Cada um chama uma action, espera o servidor e
  então muda o estado da página com o `SetState`, que desenha a página de novo.
- **`Owner()`** é `[ServerOnly]`: só o código do servidor o chama. Por enquanto todo visitante
  recebe a mesma lista; o próximo passo muda isso.

## 5. Login e uma lista para cada pessoa

Adicione o login ao `Program.cs`, com `using Microsoft.AspNetCore.Authentication.Cookies;` no topo.
Antes de `var app = builder.Build();`:

```csharp
var accounts = new Accounts();
accounts.Register("ana@example.com", "Ana", "correct horse");   // uma conta de demonstração
builder.Services.AddSingleton(accounts);

builder.Services
    .AddAuthentication(CookieAuthenticationDefaults.AuthenticationScheme)
    .AddCookie(options => options.LoginPath = "/login");
builder.Services.AddAuthorization();
```

E depois de `app.UseStaticFiles();`:

```csharp
app.UseAuthentication();
app.UseAuthorization();
```

Crie `Data/Accounts.cs`, que guarda um hash de cada senha, nunca a senha:

```csharp
using Microsoft.AspNetCore.Identity;

namespace Todos.Data;

public sealed record Account(string Email, string Name, string PasswordHash);

// Os usuários do app, guardados em memória como as tarefas.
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

Crie `Pages/LoginPage.cs`:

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

[Login](SignIn-pt-BR) explica esta página linha por linha. Agora a página de tarefas pede um
visitante autenticado, mantém a lista de cada visitante separada e o deixa fazer logout. No
`Pages/TodosPage.cs`, adicione `using System.Security.Claims;` e
`using Microsoft.AspNetCore.Authentication;` no topo e então marque a página:

```csharp
[Page("/todos", Title = "Todos")]
[Authorize]
public sealed class TodosPage(TodoStore store) : StatefulComponent, IServerPrefetch
```

Substitua o `Owner()` e adicione a action de logout e o handler dela:

```csharp
[ServerAction]
public Task SignOut() => GetService<IHttpContextAccessor>()!.HttpContext!.SignOutAsync();

// De quem é esta lista: do visitante autenticado.
[ServerOnly]
private string Owner() =>
    GetService<IHttpContextAccessor>()!.HttpContext!.User.FindFirst(ClaimTypes.Email)!.Value;

private async Task SignOutAndLeave(ComponentContext context)
{
    await SignOut();
    Navigator.Of(context).Go("/login");
}
```

E dê ao `Build` uma última linha, depois da contagem:

```csharp
Button("Sign out", Variant.Outline, onPressed: () => _ = SignOutAndLeave(context)),
```

Rode o app e abra `/todos`. Ele manda você para `/login`. Faça login como `ana@example.com`, com a
senha `correct horse`, e você volta a `/todos`, com uma lista que é só da Ana. Toda action que a
página chama é protegida pelo mesmo `[Authorize]`: chamada por alguém que não fez login, ela
responde 401 sem rodar.

## 6. Para onde ir daqui

- Coloque-o num servidor: [Deploy](Deploy-pt-BR).
- Teste o `TodoRow` sem browser: [Testes de componentes](Testing-pt-BR).
- Dê a cada tarefa a sua própria página, `/todos/{id}`: [Rotas e navegação](Routing-pt-BR).
- Valide uma nova tarefa antes de ela ser adicionada, com regras próprias:
  [Formulários](Forms-pt-BR).
- Guarde as listas num banco de dados: o store é a única classe que muda, já que a página só o
  alcança pelas actions e pelo prefetch dela.
