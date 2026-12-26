# Dónde corre tu código

> 🌐 Esta página en: [English](WhereCodeRuns) · [Português](WhereCodeRuns-pt-BR) · **Español** · [Français](WhereCodeRuns-fr) · [Deutsch](WhereCodeRuns-de)

Una página es una clase C#, y corre en dos lugares. El servidor la ejecuta para escribir el primer
HTML, y el navegador la ejecuta desde entonces, como JavaScript que el build compiló a partir de tu
C#. Casi todo lo que escribes corre en el navegador, y por eso pulsar un botón no necesita ida y
vuelta. Lo que tiene que quedarse en el servidor (una base de datos, un archivo, un secreto, una
llamada a otro servicio) va en un método que marcas, y el build comprueba por ti la frontera entre
los dos.

Esta página dice qué corre dónde, qué no puede ejecutar el navegador y cómo llega el navegador al
servidor. El [glosario](#glosario) del final define las palabras que el resto de la documentación
usa para ello.

## Las dos mitades de una página

```mermaid
sequenceDiagram
  participant B as Navegador
  participant S as Servidor
  B->>S: GET /notes
  S->>S: renderiza la página
  S-->>B: HTML y estado
  B->>B: hidrata
  B->>B: ejecuta la página
  B->>S: una Server Action
  S-->>B: su resultado
```

1. **El servidor renderiza.** En la primera petición el servidor construye la página y la escribe
   como HTML. La página está en pantalla antes de que cargue cualquier script, y un buscador la lee
   tal como está.
2. **El navegador hidrata.** El JavaScript de la página construye el mismo árbol a partir del mismo
   estado y conecta los manejadores al HTML que ya está ahí. Nada se dibuja dos veces.
3. **El navegador ejecuta la página.** Desde entonces un manejador corre en el navegador, `SetState`
   vuelve a construir la página allí, y el router pasa de una página a otra allí. El servidor solo
   sabe de la página cuando la página llama a una Server Action.

## Lo que ejecuta el navegador

Casi todo C# corre en el navegador: clases, records, structs, genéricos, coincidencia de patrones,
LINQ, `async`/`await`, colecciones, interpolación de cadenas, fechas y `decimal`, exacto.
[Funciones de C# compatibles](SupportedFeatures-es) lo lista construcción por construcción.

Lo que no corre es aquello para lo que un navegador no tiene equivalente. El build se detiene en la
línea que lo usa, con un diagnóstico que nombra el código:

| En código que corre en el navegador | El build dice | Qué hacer en su lugar |
|---|---|---|
| `File`, `Directory` (`System.IO`) | `EQ2112` | lee el archivo en una Server Action |
| `HttpClient` (`System.Net.Http`) | `EQ2103` | llama al otro servicio desde una Server Action |
| Entity Framework, `System.Data` | `EQ2102` | haz la consulta en una Server Action |
| `Thread`, `Monitor`, `Mutex` | `EQ2104` | haz `await` de una `Task` |
| `.Result` o `.Wait()` sobre una tarea | `EQ2004` | haz `await` de ella |
| `typeof(Note).Name` y otra reflexión | `EQ2004` | `nameof(Note)`, o hazlo en el servidor |

Un manejador de clic que lee un archivo:

```csharp
private void Open() => SetState(() => _text = File.ReadAllText("draft.txt"));
```

detiene el build aquí:

```text
Pages/DraftPage.cs(9,51): error EQ2112: 'System.IO.File' (file-system access) is not available in a client component. Move this to a [ServerAction].
```

La comprobación es del build, así que el error aparece en tu máquina, con un número de línea, y no
en la pantalla de un visitante. [Diagnósticos](Diagnostics-es) explica cada código.

## Código de servidor: `[ServerAction]`

Un método marcado con `[ServerAction]` corre en el servidor, y la página lo llama como a cualquier
otro método:

```csharp
[Page("/notes")]
public sealed class NotesPage(NoteStore store) : StatefulComponent
{
    private List<Note> _notes = [];

    // Corre en el servidor. El navegador recibe una llamada, nunca el cuerpo.
    [ServerAction]
    public Task<List<Note>> LoadNotes() => store.ListAsync();

    private async Task Reload()
    {
        var notes = await LoadNotes();
        SetState(() => _notes = notes);
    }

    public override VisualNode Build(ComponentContext context) =>
        Column(gap: Space.S2, children: [
            Button("Reload", onPressed: () => _ = Reload()),
            .. _notes.Select(note => Text(note.Title)),
        ]);
}
```

- **La llamada es una petición.** En el navegador, el build sustituye el cuerpo del método por una
  petición al servidor, que ejecuta el método real y devuelve el resultado como JSON. Así que lo que
  una acción recibe y devuelve tiene que ser datos: records, listas, cadenas, números, fechas.
- **El cuerpo nunca llega al navegador**, así que puede usar todo .NET: una base de datos, archivos,
  `HttpClient`, configuración, secretos.
- **Solo se puede llamar a lo que marcas.** El servidor responde a un método marcado con
  `[ServerAction]` y a nada más, y un `[Authorize]` en la acción o en su página se comprueba antes de
  que corra ([Seguridad](Security-es)). `app.MapUI()` en `Program.cs` responde a las llamadas, y la plantilla no trae otra línea para ellas.
- **Cada llamada es una ida y vuelta**, así que una acción es para lo que necesita el servidor.
  Ordenar una lista que la página ya tiene, o comprobar que un campo está rellenado, corresponde al
  navegador.

### Cuando una acción falla

Una acción que lanza, o que el servidor rechaza porque el visitante no puede llamarla, lanza en la
página, en el `await`. Captúrala ahí y muestra algo tuyo:

```csharp
private string? _error;

private async Task Reload()
{
    try
    {
        var notes = await LoadNotes();
        SetState(() => { _notes = notes; _error = null; });
    }
    catch (Exception)
    {
        SetState(() => _error = "The notes could not be loaded. Try again.");
    }
}
```

El mensaje propio de la excepción se queda en el log del servidor. Fuera del entorno `Development`
al navegador solo se le dice que la petición falló, así que una traza de pila nunca llega a un
visitante.

### Detener una acción

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="cancellationTokens" src="src/eQuantic.UI.Compiler" -->

Una acción que recibe un `CancellationToken` obtiene el de la petición, igual que un controlador o una API mínima. Cancela
el que pasa la página, y la llamada termina en el navegador y el trabajo se detiene en el servidor. Una búsqueda que
pregunta en cada tecla detiene la pregunta anterior:

```csharp
private CancellationTokenSource? _asking;

[ServerAction]
public Task<List<Customer>> Find(string name, CancellationToken cancellationToken) =>
    _customers.FindAsync(name, cancellationToken);

private async Task Search(string name)
{
    _asking?.Cancel();
    var asking = _asking = new CancellationTokenSource();
    try
    {
        var found = await Find(name, asking.Token);
        SetState(() => _found = found);
    }
    catch (OperationCanceledException)
    {
        // Una búsqueda más nueva ocupó el lugar de esta.
    }
}
```

- El `await` lanza una `OperationCanceledException`, como una llamada cancelada en .NET, así que captúrala antes que
  cualquier otra excepción.
- El servidor también cancela el token de la acción cuando el visitante cierra o recarga la página, o el navegador deja de esperar
  ([Cuánto espera el navegador](Security-es#cuánto-espera-el-navegador)). Pasa el token a lo que la acción llama: una consulta que nunca lo ve
  corre hasta el final.
- Una acción que termina así con una `OperationCanceledException` no se registra como un fallo, ni tampoco una cuya lectura
  o escritura de la conexión cerrada lanza una `IOException`. Una que lanza otra excepción sí.

### Servicios en una acción

Una página se construye en el servidor con los servicios de la petición, igual que un controlador.
Un servicio que el navegador nunca debe ver, como uno que tiene una base de datos o lee archivos,
llega a una acción de una de estas dos formas:

```csharp
// Program.cs
builder.Services.AddScoped<NoteStore>();

// La página recibe la clase por su constructor, y solo sus acciones la usan.
public sealed class NotesPage(NoteStore store) : StatefulComponent
{
    [ServerAction]
    public Task<List<Note>> LoadNotes() => store.ListAsync();

    public override VisualNode Build(ComponentContext context) => Text("Notes");
}
```

```csharp
// O la acción lo pide donde lo necesita, por su clase o por su interfaz.
[ServerAction]
public Task<List<Note>> LoadNotes() => GetService<INoteStore>()!.ListAsync();
```

En el navegador la página se construye sin los argumentos de su constructor, así que `store` está
ahí solo para las acciones y para `PrefetchAsync` (abajo). Llamarlo desde un manejador o desde
`Build` hace fallar el build con `EQ2114`, que dice qué hacer en su lugar.

Evita recibir un servicio del lado del servidor por el constructor **como interfaz**. Un componente
que recibe una interfaz la recibe en cada destino, el navegador incluido: así es como una
[capacidad](Capabilities-es), o un servicio tuyo escrito para correr en el navegador, llega a una
página. El build compila entonces también para el navegador la implementación de la interfaz, y un
almacén que lee archivos hace fallar el build con `EQ2112`, en el archivo del almacén y no en el de
la página.

## Datos en el primer renderizado: `IServerPrefetch`

Una página que muestra datos al abrirse los carga en el servidor, antes del primer renderizado:

```csharp
[Page("/notes")]
public sealed class NotesPage(NoteStore store) : StatefulComponent, IServerPrefetch
{
    private List<Note> _notes = [];

    [ServerOnly]
    public async Task PrefetchAsync(IServiceProvider services, CancellationToken cancellationToken)
        => _notes = await store.ListAsync();

    public override VisualNode Build(ComponentContext context) =>
        Column(gap: Space.S2, children: [.. _notes.Select(note => Text(note.Title))]);
}
```

El servidor espera a `PrefetchAsync`, escribe el HTML con las notas dentro y envía `_notes` junto
con la página. El navegador parte de la misma lista: sin estado vacío, sin spinner, sin segunda
petición.

Lo que cruza es lo que el prefetch escribió en los campos y las propiedades de la página, cada uno
bajo su nombre. Guarda el estado de una página en campos: un valor calculado dentro de `Build` se
vuelve a calcular en el navegador, a partir de los campos.
[Integración con el servidor](ServerIntegration-es#datos-del-servidor-en-el-primer-renderizado-iserverprefetch)
tiene los detalles, incluido qué cruza de un servicio que la página guarda.

## Código que solo llama el servidor: `[ServerOnly]`

`PrefetchAsync`, arriba, está marcado con `[ServerOnly]`. El build lo deja fuera del JavaScript del
navegador, así que puede usar todo lo que ofrece .NET. La regla práctica:

- lo llama la **página**: `[ServerAction]`;
- lo llama el **servidor** (un prefetch, trabajo hecho mientras se renderiza la petición):
  `[ServerOnly]`.

Un miembro `[ServerOnly]` llamado desde el propio código de la página hace fallar el build con
`EQ2010`, ya que el navegador no tiene copia de él. En una clase, `[ServerOnly]` dice lo mismo del
tipo entero. Una clase que ninguna página usa no necesita marca alguna: el build compila para el
navegador solo lo que alcanza una página.

## Glosario

Las palabras que la documentación usa para todo esto:

- **Componente**: una clase C# que deriva de `StatelessComponent` o de `StatefulComponent` y devuelve
  desde `Build` lo que muestra.
- **Página**: un componente con una ruta, `[Page("/notes")]`.
- **Código de cliente**, **componente de cliente**: código que corre en el navegador. Los
  diagnósticos dicen «client component».
- **Server Action**: un método marcado con `[ServerAction]`, que corre en el servidor y se llama desde
  el navegador.
- **`[ServerOnly]`**: un miembro o una clase que el build deja fuera del navegador.
- **SSR**, renderizado del lado del servidor: el servidor escribiendo el primer HTML de una página.
- **Hidratación**: el navegador tomando el relevo de ese HTML: construir el mismo árbol a partir del
  mismo estado y conectar los manejadores, sin volver a dibujarlo.
- **Prefetch**: los datos que una página carga en el servidor antes de su primer renderizado
  (`IServerPrefetch`).
- **Twin** (gemelo): el JavaScript que el build escribe para una de tus clases C#. El gemelo de la
  página es la página tal como la ejecuta el navegador.
- **eqc**: el compilador que escribe los gemelos. Lee tu C# con Roslyn, el motor del propio
  compilador de C#, escribe TypeScript, y el SDK lo empaqueta en JavaScript durante `dotnet build`.
  Los diagnósticos `EQ` son suyos.
- **Vocabulario**: los nodos, estilos y tokens con los que se construye cada componente (`Box`, `Row`,
  `Text`, `BoxStyle`, `Space`), los mismos en cada destino.
- **Realizer** (realizador): lo que convierte el árbol de un componente en lo que muestra un destino.
  El realizador web escribe HTML y CSS, el de [Photon](Photon-es) dibuja píxeles, y el realizador de
  [email](EmailRealizer-es) escribe un email.
- **Lowering**: el paso del realizador que convierte un nodo del árbol, un `Box` o un `Text`, en el
  propio del destino: un elemento HTML y sus clases CSS, en la web.
- **CSS atómico**: el CSS que escribe el realizador web, una clase pequeña por valor de estilo,
  compartida por cada elemento que la usa.
- **Capacidad**: una funcionalidad del dispositivo (la cámara, la ubicación, la red) como una
  interfaz que un componente recibe por su constructor. Cada host la responde, o responde `null`
  ([Capacidades](Capabilities-es)).
- **Photon**: el motor experimental que dibuja los mismos componentes como una aplicación nativa.
- **Shell**: el host de Photon en una plataforma (macOS, iOS, Android, Windows): la ventana, la
  entrada, el texto y la accesibilidad.
- **Hot reload** (recarga en caliente): `dotnet watch` aplicando una edición a la aplicación en
  marcha sin reiniciarla ([Depuración](Debug-es)).
