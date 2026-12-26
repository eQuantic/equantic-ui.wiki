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
        TextInput(_email, email => SetState(() => _email = email), title: "Email"),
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

### Un toque cambia la página

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class LoadedData" src="src/eQuantic.UI.Web" -->

Lo que una página cargó se queda con ella en los fotogramas siguientes, como en el navegador, así que una prueba
sigue desde ahí:

```csharp
await tester.PumpPageAsync(new CatalogPage());

tester.Tap("Más recientes primero");
tester.Pump();

Assert.Equal(SemanticRole.StaticText, tester.Find("beta: 20").Role);
```

Un componente que carga conserva sus datos mientras la página le entrega los mismos argumentos, adonde lo lleve su
`Key`. Sin una `Key`, uno que recibe aquello con lo que cargó otro de la página muestra los datos de ese otro. Un
argumento que la página cambia es de la página.

El navegador no puede ejecutar un prefetch, así que no se carga nada para un componente que un toque añade. Con una
`Key` propia dibuja sus valores por defecto, que es el caso que hay que probar. Sin ninguna, muestra los datos del
componente cuyo lugar ocupa.

Un componente que declara su proyecto de pruebas, un sustituto, no lo compila el SDK, así que nada dice cuáles de sus
miembros le entrega la página, y todos cuentan. Cuando un sustituto crea una hora o un id para sí, cada instancia nueva
parece otro componente, y solo conserva sus datos en su propio lugar: dele una `Key`, para que el lugar lo acompañe.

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
| `Css` | La hoja de estilos atómica con la que está escrito el markup del frame: la regla de cada clase que nombra, para que una prueba lea el aspecto de un componente. Desde 0.2.0-preview.69. |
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

### Los ajustes que lee un componente

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="ThemeMode mode = ThemeMode.Light" src="src/eQuantic.UI.Testing/ComponentTester.cs" -->

Un componente que lee de su contexto los ajustes de la persona o el modo de la app se prueba en cada uno:

```csharp
new ComponentTester(
    reducedMotion: true,      // context.ReducedMotion; false si se omite
    mode: ThemeMode.Dark);    // context.AppMode; claro si se omite
```

### Si un botón está activado

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="aria-pressed" src="src/eQuantic.UI.Testing" -->

Un botón que alterna, un chip de filtro o un `Pressable` cuyo `selected` declaras, lo dice con el mismo
`Selected` que tiene una pestaña o una opción: `true` cuando está activado, `false` cuando está
desactivado y `null` para un botón que no alterna nada, así que una prueba nunca lee "desactivado" en un
botón corriente.

```csharp
public sealed class Filters : StatefulComponent
{
    private bool _income = true;

    public override VisualNode Build(ComponentContext context) => Row(gap: Space.S2, children:
    [
        Pressable(Text("Income"), () => SetState(() => _income = !_income), selected: _income),
        Button("Apply", onPressed: () => { }),
    ]);
}

[Fact]
public void AFilterThatIsOn()
{
    using var tester = new ComponentTester();
    tester.Pump(new Filters());
    Assert.True(tester.Find("Income").Selected);

    tester.Tap("Income");
    tester.Pump();

    Assert.False(tester.Find("Income").Selected);
    Assert.Null(tester.Find("Apply").Selected);
}
```

## Cómo dibuja

Cada frame se dibuja como lo dibuja una app viva. El tester guarda el árbol en el `BuildOwner` del
propio vocabulario, así que un componente con estado puesto dentro de una página conserva su estado
de un frame al siguiente, `OnMount` se ejecuta una vez cuando termina el primer frame, y un frame
construye solo lo que marcó un `SetState`. El frame lo baja el mismo realizador web que usa el
servidor, así que `Html` es el markup que recibe un navegador, y `Semantics` se lee de los atributos
de accesibilidad que hay en él, como los lee el lector de pantalla del navegador. Lo que la página
oculta no se anuncia: un subárbol marcado como oculto, y el brazo de un `AdaptiveNode` que el ancho
del viewport no muestra.

## Lo que diagrama Photon

*Desde **0.2.0-preview.68***  <!-- eq:since 0.2.0-preview.68 symbol="class PhotonTester" src="src/eQuantic.UI.Native.Testing" -->

Cuando tu aplicación también sale por Photon, `eQuantic.UI.Native.Testing` responde a la otra pregunta
que un componente responde dos veces: dónde cae cada nodo y cómo se parte su texto, tal como lo diagrama
un shell nativo, sin ventana y sin GPU. Es un paquete propio, para que el proyecto de pruebas de una
aplicación solo web nunca restaure el motor nativo.

```bash
dotnet add MyApp.Tests package eQuantic.UI.Native.Testing
```

El paquete es experimental, como lo es [la pista nativa](Photon-es#la-pista-nativa-es-experimental-en-10),
así que el proyecto de pruebas dice que quiere usarlo, en su propio archivo de proyecto:

```xml
<NoWarn>$(NoWarn);EQX0001</NoWarn>
```

La misma tarjeta, medida al ancho de un escritorio y al de un teléfono:

```csharp
[Theory]
[InlineData(1280f, 1)]
[InlineData(360f, 2)]
public void ACardOnPhoton(float width, int lines)
{
    using var tester = new PhotonTester(width: width, height: 640);

    tester.Pump(new ProfileCard("Ana Lima", "Principal Engineer, Platform Reliability and Developer Experience"));

    var role = tester.Find("Principal Engineer, Platform Reliability and Developer Experience");
    Assert.Equal(lines, role.Text!.Lines.Count);
    Assert.True(role.Bounds.Right <= tester.Root.Bounds.Right);
}
```

`Find` recibe el nombre que anuncia un lector de pantalla, el mismo con el que `ComponentTester`
encuentra el control en la web, y responde un `MeasuredNode`: el nodo diagramado, sus `Bounds` en dp
desde la esquina superior izquierda del viewport, las `Lines` de su `Text` cuando es texto, y sus
`Children`. `Root` es la página entera y `Layers` cada diálogo, menú u hoja abierta. Una medida que
guardas sigue siendo lo que midió su frame después del siguiente `Pump()`.

Un `PhotonTester` recibe el tema, la cultura, el `width` y el `height` en dp, la densidad, el modo del
tema y la escala del texto, cada uno opcional. El texto se mide con las métricas sustitutas del propio
motor y se dibuja como una barra por línea, como las pruebas de Flutter dibujan cada glifo como una
caja, así que una caja que fijas en un Mac es la caja que la CI mide en Linux. `ReadPixelsSrgb()`
pinta el frame en la CPU, con el backend de referencia al que se atan los goldens del propio SDK.

Un `PhotonTester` también declara lo que la persona le dijo a su sistema: `contrast` (un `ContrastLevel`: `Standard` si se omite, o `Medium` o `More` para dibujar el par de un token para ese nivel) y `reducedMotion` (false si se omite) junto a `mode` y `typeScale`, cada uno con una propiedad de su nombre, y un componente bajo prueba lee el último como `context.ReducedMotion`. Un `ComponentTester` también recibe `reducedMotion`, y el markup que dibuja es el que llevaría la página del servidor para esa respuesta.

Photon tiene un hilo de UI por proceso, como lo tiene una aplicación, así que ejecuta de uno en uno
los tests que miden en él. En xUnit es una línea en el proyecto de pruebas:

```csharp
[assembly: CollectionBehavior(DisableTestParallelization = true)]
```

Un tester bombeado desde un segundo hilo mientras otro está montado falla, y dice por qué.

### Un tamaño de texto que la plataforma fija con su propia función

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="platformTypeSize" src="src/eQuantic.UI.Native.Testing" -->

```csharp
// Android's answers at a font scale of 1.3, for Material's 14 and 45.
var tester = new PhotonTester(MaterialTheme.Instance, typeScale: 1.3f,
    platformTypeSize: size => size switch { 14 => 18.8f, 45 => 45, _ => size * 1.3f });
```

`typeScale` por sí solo hace crecer todo tamaño por ese factor. `platformTypeSize` declara el tamaño que la propia plataforma da a un texto de un tamaño dado, así que una prueba ejecuta la curva de una plataforma en cualquier máquina: un estilo que crece por `TypeScaling.Platform` se pone en esa respuesta, y un estilo `Linear` o `Stops` lee el factor. La propiedad `TypeScale` del tester es el `TypeScale` construido con los dos.

### Lo que anuncia Photon

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="IReadOnlyList<SemanticNode> Semantics" src="src/eQuantic.UI.Native.Testing" -->

`Semantics` lista lo que un shell de Photon entrega a VoiceOver, a TalkBack o a Narrator en el último
fotograma, en orden de lectura. Cada parada es un `SemanticNode`: su rol, su nombre en `Label`, su valor
y los mismos estados que tiene un `Announcement`, así que la pregunta que le haces a la web es la que
haces aquí.

```csharp
using var tester = new PhotonTester(width: 360, height: 640);
tester.Pump(new Filters());

Assert.True(tester.Semantics.Single(stop => stop.Label == "Income").Selected);
```

## Una página que se hidrata

*Desde **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="class HydrationAssert" src="src/eQuantic.UI.Testing" -->

```csharp
public sealed class SiteFactory : WebApplicationFactory<Program>;

public class CataloguePageTests(SiteFactory site) : IClassFixture<SiteFactory>
{
    [Fact]
    public Task TheCatalogueHydratesAsTheServerDrewIt() => HydrationAssert.PageAsync(site, "/catalogue");
}
```

El tester de arriba dibuja un componente como lo dibuja el servidor. Una página también tiene que sobrevivir a que el navegador la tome, y ahí es donde se rompieron las páginas de un sitio real mientras pasaba toda prueba del HTML del servidor: una etiqueta que el navegador dibujó en blanco, un tamaño de icono que el navegador rechazó, un texto que un campo estático conservó en el idioma de la primera petición, una ruta que el servidor reescribió a otra página distinta de la que eligió el enrutador del navegador.
`HydrationAssert.PageAsync` sirve la app en un puerto de la máquina, carga la página como lo hace un navegador, ejecuta sus propios scripts sobre el marcado del servidor y lanza una `HydrationException` que nombra, lo más revelador primero:

- un error que la página reportó (un componente que lanzó en el navegador, un tamaño de icono que rechazó);
- el enrutador del navegador eligiendo para la ruta otra página distinta de la que dibujó el servidor;
- una página que el navegador volvió a dibujar en lugar de adoptarla, y por qué;
- un texto que la página leyó y que ningún catálogo contiene;
- cada texto, atributo o elemento que el navegador dibujó distinto del servidor, con dónde está y los dos valores: `the text of div#app > section > p was 'Our cakes' on the server and '' in the browser`.

Una página que se hidrata como la dibujó el servidor devuelve su `HydrationReport`. La página corre en happy-dom, el DOM en el que corren las pruebas del propio runtime, bajo el bun embebido con el que se compiló la app: el proyecto de pruebas referencia el proyecto de la app y `eQuantic.UI.Testing`, y no instala nada más, ni Node, ni npm, ni navegador. El build del paquete encuentra el bun a partir de la app que el proyecto de pruebas referencia.

- **La factory la sirve Kestrel**, porque los scripts de una página se piden por un socket. Entréguela a `HydrationAssert` antes de que algo la inicie en memoria (un cliente que ella creó), o llame antes a `UseKestrel()` sobre ella, como puede hacerlo la factory de arriba en su constructor.
- **La ventana mide 1280 píxeles de ancho** salvo que `HydrationOptions.Width` diga otra cosa, lo que decide el brazo de cada nodo adaptativo, y la página tiene treinta segundos para cargar (`HydrationOptions.Timeout`).
- **Las clases en otro orden, y los marcadores `data-eq-*` del propio runtime, no son diferencia.**
- **Un frame queda vacío.** Un `WebFrame` que la página dibuja tiene una ventana en su dirección, como la tiene en
  un navegador, con un documento vacío: no se pide nada a la dirección, y lo que la página le envía llega a un
  documento que no oye nada. El propio frame se compara como cualquier otro elemento, con su dirección y su tamaño.
- **El navegador puede guardar cookies.** `HydrationOptions.Cookies` nombra las cookies que el navegador guarda para
  el origen de la página antes de pedirla: van con su petición y con cada petición que la página hace una vez
  dibujada, sus server actions incluidas. Una redirección en el camino se sigue como la sigue un navegador, y una
  cookie que define llega a la página a la que lleva, con su `HttpOnly`, así que ningún script de la página la lee:
  una página dibujada para un editor detrás de un enlace de vista previa se prueba por ese enlace. Una cookie Secure
  llega a la página en la dirección de la propia máquina, donde la prueba la sirve y un navegador también la envía. Un
  nombre que no es nombre de cookie, o un valor con un espacio, una coma, un punto y coma, una barra invertida o un
  carácter de control, solo o entre comillas, se rechaza antes de servir nada.

Los casos están en `tests/eQuantic.UI.Testing.Tests/HydrationAssertTests.cs`, sobre las páginas de `tests/HydrationSite`.

### Los ajustes del propio navegador

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="SystemMode" src="src/eQuantic.UI.Testing/HydrationOptions.cs" -->

- **El navegador puede pedir menos movimiento.** `HydrationOptions.ReducedMotion` es lo que el navegador informa del ajuste de la persona, false si no se dice. La página se hidrata con el movimiento como lo escribió el servidor, pues el servidor no puede saberlo, y enseguida se ajusta a lo que el navegador informa; `HydrationReport.Html` es el cuerpo de la página una vez ajustada, de modo que una prueba lee lo que se le muestra a la persona.
- **El sistema del navegador puede estar en oscuro.** `HydrationOptions.SystemMode` es el modo que el navegador informa del sistema de la persona, claro si no se dice. Una página para la que nadie eligió un modo se sirve en claro, se hidrata como se sirvió y se ajusta: lo que [muestra el modo](DesignSystem-es#un-componente-muestra-el-modo) dice oscuro en `HydrationReport.Html`.

## Todavía no

- Un trabajo que un componente empieza en `OnMount` y termina después de un `await` fija su estado
  en el hilo donde se reanuda el `await`. Los datos de servidor de una página llegan por
  `PumpPageAsync`, que el tester lleva hasta el final.
- El tester no navega: un enlace sin un manejador de toque propio lo sigue el navegador, así que
  `Tap` sobre él falla, diciendo que nada maneja el toque.

Los ejemplos de esta página son las pruebas de `tests/eQuantic.UI.Testing.Tests/DocumentedShapesTests.cs`
y `tests/eQuantic.UI.Native.Testing.Tests/DocumentedMeasurementTests.cs`, que se ejecutan en cada
build: la página se copia de ellas.
