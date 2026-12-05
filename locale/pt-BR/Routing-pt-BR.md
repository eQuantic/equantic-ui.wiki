# Rotas e navegação

> 🌐 Esta página em: [English](Routing) · **Português** · [Español](Routing-es) · [Français](Routing-fr) · [Deutsch](Routing-de)

Uma página é uma classe com uma rota. Passar de uma página para outra acontece no browser, sem
recarregar, e uma página alcançada por um link recebe os seus dados do mesmo jeito que uma página
alcançada digitando o endereço dela. Esta página cobre as rotas e os parâmetros delas, os links, a
navegação a partir do código, a moldura em volta de cada página e a página que não acha nada.

## Uma rota é um atributo

```csharp
[Page("/todos")]
public sealed class TodoListPage : StatefulComponent
{
    public override VisualNode Build(ComponentContext context) => Text("Todos", TypeRole.Title);
}
```

O build encontra todo `[Page]`, então não há tabela de rotas para manter em dia com as páginas, e o
`app.MapUI()` no `Program.cs` serve todas elas. Uma página pode carregar várias rotas, um `[Page]`
para cada uma, e um título para a aba do browser:

```csharp
[Page("/about", Title = "About")]
[Page("/about-us")]
public sealed class AboutPage : StatelessComponent
{
    public override VisualNode Build(ComponentContext context) => Text("A todo list.");
}
```

## Parâmetros e a query string

Uma rota usa a sintaxe do ASP.NET Core, constraints incluídas. A página lê no contexto dela o que a
rota casou:

```csharp
[Page("/todos/{id:int}")]
public sealed class TodoPage : StatelessComponent
{
    public override VisualNode Build(ComponentContext context) =>
        Text($"Todo {context.Route.Param("id")}");
}
```

`/todos/3` abre esta página, e `/todos/abc` não casa com a constraint `int`, então responde 404. O
`Param` devolve o texto do parâmetro, ou `null` quando a rota não tem esse parâmetro.

A query string é lida do mesmo jeito. `/todos?filter=done` dá `"done"` aqui:

```csharp
var filter = context.Route.Query("filter");
var shown = filter == "done" ? _items.Where(item => item.Done) : _items;
```

## Links

```csharp
Link("/todos/1", Text("Buy milk"))
```

Um `Link` é uma âncora de verdade, então ele abre numa nova aba, pode ser copiado e é seguido por um
mecanismo de busca. Dentro do app, o roteador assume o clique: a página muda sem recarregar, e o
botão de voltar do browser funciona como de costume. Apontar para um link começa a carregar a página
a que ele leva, então o clique que vem depois costuma ser respondido na hora. Um link para outro site
sai do app como qualquer link sai.

`current: true` marca o link que aponta para a página mostrada. A tecnologia assistiva o anuncia, e
um menu pode desenhá-lo de outro jeito:

```csharp
Link("/about", Text("About"), current: true)
```

## Navegar a partir do código

Quando a página decide para onde ir, depois de uma Server Action, por exemplo, ela navega com
`Navigator.Of(context)`:

```csharp
private async Task AddAndOpen(ComponentContext context)
{
    var id = await Add(_title);                    // uma Server Action que devolve o novo id
    Navigator.Of(context).Go($"/todos/{id}");
}

// Dentro do Build:
Button("Add and open", onPressed: () => _ = AddAndOpen(context))
```

O `Navigator.Of` recebe o contexto que foi entregue ao `Build`, então um handler que navega ou fica
no `Build`, como uma lambda, ou recebe o contexto, como o `AddAndOpen` faz. Um caso mais curto:

```csharp
Button("Back to the list", onPressed: () => Navigator.Of(context).Go("/todos"))
```

## Dados de uma página com parâmetros

Uma página carrega os seus dados no servidor antes do primeiro render, pelo `IServerPrefetch`
([Onde o seu código roda](WhereCodeRuns-pt-BR#dados-no-primeiro-render-iserverprefetch)). Numa
página com parâmetros, o prefetch os lê dos serviços da requisição:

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

- **O prefetch roda em toda chegada.** No primeiro carregamento ele roda antes de o servidor escrever
  o HTML. Quando o leitor chega por um link, o roteador pede os dados da página à mesma rota numa só
  requisição, e o prefetch roda para ela, então a página é construída com os seus dados nos dois
  casos.
- **`IHandleStatus` dá o status HTTP.** Uma rota como `/todos/{id:int}` casa com ids que não
  existem. Sem o `StatusCode` o servidor responderia 200 para eles e mostraria "There is no todo 99",
  que um leitor entende e um mecanismo de busca indexa como uma página de verdade. Com ele, a resposta
  é 404.

## Uma moldura em volta de cada página: layouts

Uma moldura que toda página compartilha, como um menu ou um cabeçalho, é um layout. Ele é declarado
uma vez:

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

O layout recebe a página como `body` e a posiciona. Ele continua na tela enquanto o leitor passa de
uma página para outra, e só o `body` muda, então um layout com estado mantém o seu estado (um menu
deixado aberto continua aberto). `Navigator.Of(context).Location` é o caminho da página mostrada,
sem a query string, e é assim que o layout marca o seu link atual.

O `StartsWith` recebe um `StringComparison` aqui de propósito. Sem ele, o .NET compara pela cultura
atual, o que o browser não consegue fazer, e o build para com `EQ1004`. Passe
`StringComparison.Ordinal` para caminhos.

## Páginas que exigem um leitor autenticado

Um `[Authorize]` numa página pede um visitante autenticado, ou um papel ou uma política, antes de a
página ser servida ou de os dados dela serem carregados:

```csharp
[Page("/admin")]
[Authorize(Roles = "Admin")]
public sealed class AdminPage : StatelessComponent
{
    public override VisualNode Build(ComponentContext context) => Text("Admin");
}
```

[Segurança](Security-pt-BR) explica o que ele protege, as Server Actions da página incluídas, e
[Login](SignIn-pt-BR) constrói a página onde o visitante entra.

## Mais

- Uma rota declarada no `Program.cs` ao lado dos outros endpoints do app, em vez de na classe:
  [`MapPage`](ServerIntegration-pt-BR#mappage-uma-rota-declarada-ao-lado-de-todo-outro-endpoint).
- O idioma no endereço, `/pt-BR/todos`: [Localização](Localization-pt-BR#o-idioma-viaja-na-url).
- O título e a descrição de cada rota para os mecanismos de busca:
  [Integração com o servidor](ServerIntegration-pt-BR#seo-e-metadados).
