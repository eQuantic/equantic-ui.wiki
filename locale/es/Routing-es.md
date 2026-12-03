# Rutas y navegación

> 🌐 Esta página en: [English](Routing) · [Português](Routing-pt-BR) · **Español** · [Français](Routing-fr) · [Deutsch](Routing-de)

Una página es una clase con una ruta. El paso de una página a otra ocurre en el navegador, sin
recargar, y una página a la que se llega por un enlace recibe sus datos igual que una página a la
que se llega escribiendo su dirección. Esta página trata las rutas y sus parámetros, los enlaces, la
navegación desde código, el marco alrededor de cada página y la página que no encuentra nada.

## Una ruta es un atributo

```csharp
[Page("/todos")]
public sealed class TodoListPage : StatefulComponent
{
    public override VisualNode Build(ComponentContext context) => Text("Todos", TypeRole.Title);
}
```

El build encuentra cada `[Page]`, así que no hay una tabla de rutas que mantener al día con las
páginas, y `app.MapUI()` en `Program.cs` las sirve todas. Una página puede llevar varias rutas, un
`[Page]` cada una, y un título para la pestaña del navegador:

```csharp
[Page("/about", Title = "About")]
[Page("/about-us")]
public sealed class AboutPage : StatelessComponent
{
    public override VisualNode Build(ComponentContext context) => Text("A todo list.");
}
```

## Parámetros y la query string

Una ruta usa la sintaxis de ASP.NET Core, restricciones incluidas. La página lee de su contexto lo
que la ruta reconoció:

```csharp
[Page("/todos/{id:int}")]
public sealed class TodoPage : StatelessComponent
{
    public override VisualNode Build(ComponentContext context) =>
        Text($"Todo {context.Route.Param("id")}");
}
```

`/todos/3` abre esta página, y `/todos/abc` no cumple la restricción `int`, así que responde 404.
`Param` devuelve el texto del parámetro, o `null` cuando la ruta no tiene ese parámetro.

La query string se lee de la misma forma. `/todos?filter=done` da `"done"` aquí:

```csharp
var filter = context.Route.Query("filter");
var shown = filter == "done" ? _items.Where(item => item.Done) : _items;
```

## Enlaces

```csharp
Link("/todos/1", Text("Buy milk"))
```

Un `Link` es un ancla de verdad, así que se abre en una pestaña nueva, se puede copiar y un buscador
lo sigue. Dentro de la app, el router se encarga del clic: la página cambia sin recargar, y el botón
de atrás del navegador funciona como siempre. Apuntar a un enlace empieza a cargar la página a la
que lleva, así que el clic que sigue suele responderse al instante. Un enlace a otro sitio sale de
la app como cualquier enlace.

`current: true` marca el enlace que apunta a la página que se está mostrando. La tecnología de
apoyo lo anuncia, y un menú puede dibujarlo de otra forma:

```csharp
Link("/about", Text("About"), current: true)
```

## Navegar desde código

Cuando la página decide adónde ir, después de una Server Action por ejemplo, navega con
`Navigator.Of(context)`:

```csharp
private async Task AddAndOpen(ComponentContext context)
{
    var id = await Add(_title);                    // una Server Action que devuelve el nuevo id
    Navigator.Of(context).Go($"/todos/{id}");
}

// En Build:
Button("Add and open", onPressed: () => _ = AddAndOpen(context))
```

`Navigator.Of` toma el contexto que recibió `Build`, así que un manejador que navega o bien está en
`Build`, como lambda, o bien recibe el contexto, como hace `AddAndOpen`. Un caso más corto:

```csharp
Button("Back to the list", onPressed: () => Navigator.Of(context).Go("/todos"))
```

## Datos para una página con parámetros

Una página carga sus datos en el servidor antes de su primer renderizado, a través de
`IServerPrefetch`
([Dónde corre tu código](WhereCodeRuns-es#datos-en-el-primer-renderizado-iserverprefetch)). En una
página con parámetros, el prefetch los lee de los servicios de la petición:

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

- **El prefetch corre en cada llegada.** En la primera carga corre antes de que el servidor escriba
  el HTML. Cuando el lector llega por un enlace, el router le pide a la misma ruta los datos de la
  página en una sola petición, y el prefetch corre para ella, así que la página se construye con sus
  datos en ambos casos.
- **`IHandleStatus` da el código de estado HTTP.** Una ruta como `/todos/{id:int}` coincide con ids
  que no existen. Sin `StatusCode` el servidor respondería 200 para ellos y mostraría «There is no
  todo 99», que un lector entiende y un buscador indexa como una página real. Con él, la respuesta es
  404.

## Un marco alrededor de cada página: layouts

Un marco que comparten todas las páginas, como un menú o una cabecera, es un layout. Se declara una
vez:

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

El layout recibe la página como `body` y la coloca. Sigue en pantalla mientras el lector pasa de una
página a otra, y solo `body` cambia, así que un layout con estado conserva su estado (un menú que se
dejó abierto sigue abierto). `Navigator.Of(context).Location` es la ruta de la página que se está
mostrando, sin la query string, y así es como el layout marca su enlace actual.

`StartsWith` recibe aquí un `StringComparison` a propósito. Sin él, .NET compara según la cultura
actual, cosa que el navegador no puede hacer, y el build se detiene con `EQ1004`. Pasa
`StringComparison.Ordinal` para las rutas.

## Páginas que necesitan un lector con sesión iniciada

`[Authorize]` en una página pide un visitante con sesión iniciada, o un rol o una política, antes de
que la página se sirva o se carguen sus datos:

```csharp
[Page("/admin")]
[Authorize(Roles = "Admin")]
public sealed class AdminPage : StatelessComponent
{
    public override VisualNode Build(ComponentContext context) => Text("Admin");
}
```

[Seguridad](Security-es) explica qué protege, incluidas las Server Actions de la página, e
[Inicio de sesión](SignIn-es) construye la página donde el visitante inicia sesión.

## Más

- Una ruta declarada en `Program.cs` al lado de los demás endpoints de la app, en lugar de en la
  clase: [`MapPage`](ServerIntegration-es#mappage-una-ruta-declarada-al-lado-de-cualquier-otro-endpoint).
- El idioma en la dirección, `/pt-BR/todos`:
  [Localización](Localization-es#el-idioma-viaja-en-la-url).
- El título y la descripción de cada ruta para los buscadores:
  [Integración con el servidor](ServerIntegration-es#seo-y-metadatos).
