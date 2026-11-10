# Pruebas de componentes

> 🌐 Esta página en: [English](Testing) · [Português](Testing-pt-BR) · **Español** · [Français](Testing-fr) · [Deutsch](Testing-de)

*Desde **0.2.0-preview.68***  <!-- eq:since 0.2.0-preview.68 symbol="class ComponentTester" src="src/eQuantic.UI.Testing" -->

`eQuantic.UI.Testing` dibuja un componente tal como lo recibe un navegador, sin navegador, para que
tus pruebas puedan manejarlo y leer lo que muestra. Funciona en un proyecto corriente de xUnit,
NUnit o MSTest: no hay fixture que copiar, y no depende de ningún framework de pruebas, así que
haces las aserciones con el tuyo.

Una prueba encuentra un control por el **nombre que anuncia un lector de pantalla**, como lo
encuentra una persona que no ve la página, y nunca por una clase ni por una posición en el markup.
Una prueba escrita así sigue pasando mientras cambia el diseño, y falla cuando cambia la etiqueta.

## Preparar

Un proyecto de pruebas referencia tu app y el paquete:

```bash
dotnet new xunit -n MyApp.Tests
dotnet add MyApp.Tests package eQuantic.UI.Testing
dotnet add MyApp.Tests reference MyApp
```

## Una tarjeta sin estado

El componente, en tu app:

```csharp
public sealed class ProfileCard(string name, string role) : StatelessComponent
{
    public override VisualNode Build(ComponentContext context) => Card(Column(gap: Space.S2, children:
    [
        Text(name, TypeRole.Title, headingLevel: 2),
        Text(role, TypeRole.BodyM),
    ]));
}
```

La prueba:

```csharp
[Fact]
public void AStatelessCard()
{
    using var tester = new ComponentTester();

    tester.Pump(new ProfileCard("Ana Lima", "Engineer"));

    var name = tester.Find("Ana Lima");
    Assert.Equal(SemanticRole.StaticText, name.Role);
    Assert.Equal(2, name.HeadingLevel);
    Assert.Equal(["Ana Lima", "Engineer"], tester.Semantics.Select(stop => stop.Name));
}
```

## Un formulario con estado

```csharp
public sealed class SignupForm : StatefulComponent
{
    private string _email = "";
    private string? _welcome;

    public override VisualNode Build(ComponentContext context) => Column(gap: Space.S3, children:
    [
        TextInput(_email, email => SetState(() => _email = email), label: "Email"),
        Button("Sign up", onPressed: () => SetState(() => _welcome = $"Welcome, {_email}")),
        Text(_welcome ?? ""),
    ]);
}
```

```csharp
[Fact]
public void AStatefulForm()
{
    using var tester = new ComponentTester();
    tester.Pump(new SignupForm());

    tester.EnterText("Email", "ana@example.com");
    tester.Tap("Sign up");
    tester.Pump();

    Assert.Equal("ana@example.com", tester.Find(SemanticRole.TextField, "Email").Value);
    Assert.Equal(SemanticRole.StaticText, tester.Find("Welcome, ana@example.com").Role);
}
```

`Tap` y `EnterText` no dibujan nada: como un navegador, el tester dibuja el siguiente frame cuando
lo pides, con `Pump()`. `HasScheduledFrame` te dice si un `SetState` pidió uno.

## Una página que carga datos del servidor

```csharp
public interface IDownloads
{
    Task<long> CountAsync(CancellationToken cancellationToken);
}

[Page("/downloads")]
public sealed class DownloadsPage : StatelessComponent, IServerPrefetch
{
    private long _downloads;

    [ServerOnly]
    public async Task PrefetchAsync(IServiceProvider services, CancellationToken cancellationToken) =>
        _downloads = await services.GetRequiredService<IDownloads>().CountAsync(cancellationToken);

    public override VisualNode Build(ComponentContext context) => Text($"Downloads: {_downloads:N0}");
}
```

```csharp
private sealed class FakeDownloads(long count) : IDownloads
{
    public Task<long> CountAsync(CancellationToken cancellationToken) => Task.FromResult(count);
}

[Fact]
public async Task APageThatLoadsServerData()
{
    var services = new ServiceCollection()
        .AddSingleton<IDownloads>(new FakeDownloads(675_617))
        .BuildServiceProvider();
    using var tester = new ComponentTester(culture: new CultureInfo("pt-BR"), services: services);

    await tester.PumpPageAsync(new DownloadsPage());

    Assert.Equal(SemanticRole.StaticText, tester.Find("Downloads: 675.617").Role);
}
```

`PumpPageAsync` pide sus datos a cada componente `IServerPrefetch` que alcanza la página, uno cada
vez y con los servicios que le diste, antes de dibujar, y hace lo mismo con un componente que traen
los datos (una tarjeta por fila de una lista que cargó la página). Una página que sigue pidiendo
datos después de cinco rondas hace fallar la prueba, nombrando a quién los pidió: el servidor
habría dibujado los valores por defecto.

## Lo que responde un tester

| Miembro | Qué es |
|---|---|
| `Pump(root)` | Monta un componente y dibuja su primer frame. |
| `Pump()` | Dibuja el siguiente frame: construye lo que marcó un `SetState`. |
| `PumpPageAsync(page)` | Carga los datos de servidor de una página y dibuja su primer frame. |
| `Tap(name)`, `Tap(role, name)` | Toca el control anunciado con ese nombre. |
| `EnterText(name, text)` | Escribe en el campo de texto anunciado con ese nombre, sustituyendo su texto. |
| `Find(name)`, `Find(role, name)` | El único `Announcement` con ese nombre. |
| `Semantics` | Todo lo que anuncia un lector de pantalla, en orden de lectura. |
| `Html` | El markup del frame actual, tal como lo escribe el servidor. |
| `HasScheduledFrame` | Si un `SetState` pidió un frame aún no dibujado. |
| `Dispose()` | Desmonta el árbol, para que se ejecute cada `OnUnmount`. |

Un `Announcement` habla las palabras del vocabulario: un `SemanticRole`, un nombre, un valor, y si
está desactivado, marcado, seleccionado, expandido o actual, y su nivel de encabezado. Nunca nombra
un atributo ARIA, así que tu prueba lee lo mismo escriba lo que escriba la web.

Cuando nada anuncia un nombre, o lo anuncia más de una parada, la llamada falla y lista todo lo que
**sí** se anuncia, que es el nombre que hay que escribir.

Un tester se construye con lo que varía, cada cosa opcional:

```csharp
new ComponentTester(
    theme: MaterialTheme.FromSeed(Color.FromRgb(0x67, 0x50, 0xA4)),  // eQuantic.UI.Material; the SDK's theme when omitted
    culture: new CultureInfo("pt-BR"),                   // the invariant culture when omitted
    width: 400,                                          // dp; 1280 when omitted
    density: Density.Compact,
    services: services);                                 // what a page's prefetch resolves
```

Sin una cultura, una prueba lee lo mismo en cualquier máquina.

## Cómo dibuja

Cada frame se dibuja como lo dibuja una app viva. El tester guarda el árbol en el `BuildOwner` del
propio vocabulario, así que un componente con estado puesto dentro de una página conserva su estado
de un frame al siguiente, `OnMount` se ejecuta una vez cuando termina el primer frame, y un frame
construye solo lo que marcó un `SetState`. El frame lo baja el mismo realizador web que usa el
servidor, así que `Html` es el markup que recibe un navegador, y `Semantics` se lee de los atributos
de accesibilidad que hay en él, como los lee el lector de pantalla del navegador. Lo que la página
oculta no se anuncia: un subárbol marcado como oculto, y el brazo de un `AdaptiveNode` que el ancho
del viewport no muestra.

## Todavía no

- Lo que diagrama Photon, la caja de un nodo y las líneas de un texto, llega en un corte posterior
  del mismo paquete.
- Un trabajo que un componente empieza en `OnMount` y termina después de un `await` fija su estado
  en el hilo donde se reanuda el `await`. Los datos de servidor de una página llegan por
  `PumpPageAsync`, que el tester lleva hasta el final.
- El tester no navega: un enlace sin un manejador de toque propio lo sigue el navegador, así que
  `Tap` sobre él falla, diciendo que nada maneja el toque.

Los ejemplos de esta página son las pruebas de `tests/eQuantic.UI.Testing.Tests/DocumentedShapesTests.cs`,
que se ejecutan en cada build: la página se copia de ellas.
