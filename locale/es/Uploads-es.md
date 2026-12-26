# Uploads

> 🌐 Esta página en: [English](Uploads) · [Português](Uploads-pt-BR) · **Español** · [Français](Uploads-fr) · [Deutsch](Uploads-de)

Archivos que una persona envía al servidor de la propia app: un modelo 3D para imprimir, un PDF para
adjuntar, una hoja de cálculo para importar. La app declara **lo que acepta** una vez, en C# que leen
la página y el servidor, pone un `FileUpload` en la página y recibe cada archivo en una **Server Action**
como un `UploadedFile`, que lee como un stream. Todo lo que queda en medio, las partes, el progreso,
una conexión que se cae, una página recargada a mitad de camino, es del SDK.

*Desde **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="class UploadPolicy" src="src/eQuantic.UI.Primitives" -->

## Lo que la app acepta

```csharp
public static class Uploads
{
    public static readonly UploadPolicy Models = new("models",
        filters: [new FileFilter("3D models", "stl", "obj", "3mf")],
        maxSize: 250 * 1024 * 1024);
}
```

Una política tiene un nombre por el que el servidor la conoce, los formatos que acepta (una lista vacía
acepta cualquier archivo) y el archivo más grande que recibe. `requireSignedIn: true` la reserva para
quien inició sesión.

El servidor acepta las políticas que la app nombra en `Program.cs`, y `MapUI()` mapea el endpoint al
que envía la página:

```csharp
builder.Services.AddUI(ui => ui.UseUploads(uploads => uploads.Accept(Uploads.Models)));
```

**La política es la regla en los dos lados.** La página pregunta `policy.RefusalOf(name, size)` antes
de enviar un byte, y el servidor vuelve a preguntar la misma regla, con las mismas palabras, sea lo que
sea que la página dejó pasar: "Only .stl, .obj, .3mf files are accepted here.", "The file is larger than
the 262144000 bytes accepted here." Un rechazo del servidor (una política que no acepta, un visitante
bajo una política que exige sesión, demasiados uploads sin terminar) llega a la página como su motivo
corto, en inglés.

## Una página que recibe archivos

```csharp
[Page("/models")]
public sealed class ModelsScreen : StatefulComponent
{
    private string _saved = "";

    [ServerAction]
    public async Task<string> SaveModel(UploadedFile model)
    {
        await using var content = await model.OpenRead();
        // … store it where the app keeps its data …
        await model.Delete();
        return model.Name;
    }

    public override VisualNode Build(ComponentContext context) =>
        Column(gap: Space.S4, children: [
            FileUpload(Uploads.Models, onCompleted: model => _ = Save(model)),
            Text(_saved, TypeRole.BodyM),
        ]);

    private async Task Save(UploadedFile model)
    {
        var name = await SaveModel(model);
        SetState(() => _saved = $"Saved {name}");
    }
}
```

`FileUpload` dibuja un área donde se sueltan archivos, un botón que se los pide a la persona (el camino
del teclado y del lector de pantalla) y una fila por archivo con su progreso, su estado, **Pausar**,
**Reanudar**, **Cancelar** y, cuando falló, por qué. Lo que llega o falla se anuncia. Las palabras son
las del SDK, en todas las culturas que trae el SDK; `title:` y `hint:` (nodos, una cadena sigue valiendo) sustituyen la invitación y la
línea que dice lo que el área acepta. `multiple: false` recibe un archivo a la vez.

`onCompleted` recibe cada archivo en cuanto llegó su último byte. La página lo entrega a su propia
Server Action, y el servidor enlaza el parámetro solo por el id del upload: el nombre, el tipo, el
tamaño y la política son los que registró cuando empezó el upload, sea lo que sea que la página envió
junto al id. Enlaza el archivo solo para quien lo subió, y solo cuando está entero.

`OpenRead` lee el contenido de donde el servidor lo guarda, y `Delete` lo elimina. Los dos son del
servidor (`[ServerOnly]`): el código de cliente que llame a cualquiera de ellos se rechaza en el build
([EQ2010](Diagnostics-es)).

## Cómo viaja un archivo

- **En partes de 8 MB**, cada una respondida antes de enviar la siguiente, así que el progreso avanza
  dentro de una parte y ninguna petición se acerca a los 30 MB que un servidor acepta en una sola, por
  defecto.
- **Tres a la vez.** Una página envía tres archivos a la vez, y los demás esperan su turno, en
  `Waiting`, en el orden en que se eligieron. Su primera creación va sola, porque la respuesta del
  servidor a ella es lo que da nombre al navegador de un visitante. Una creación rechazada porque la
  persona ya tiene tantos uploads sin terminar como permite `MaxUnfinished` espera lo que diga el
  servidor (`Retry-After`) y vuelve a pedir, durante hasta diez minutos.
- **Una parte que falla se envía de nuevo**, tras una pausa que crece (0, 1, 3, 5 y 10 segundos), desde
  el offset que el servidor dice tener. Pasada la última pausa, el upload falla con "The connection to
  the server was lost."
- **Una página recargada continúa.** La dirección del upload queda guardada en el navegador bajo el
  nombre, el tamaño, la fecha y la política del archivo: elegir el mismo archivo de nuevo le pregunta al
  servidor cuánto llegó y envía el resto. Un archivo cuya área sale de la pantalla se pausa, y continúa
  de la misma forma.
- **Cancelar lo elimina**, también en el servidor.

El protocolo es tus 1.0, hablado por el runtime del navegador y por el servidor; ninguna página lo
nombra.

## Dónde los guarda el servidor

```json
{
  "Eq": {
    "Uploads": {
      "Folder": "uploads",
      "Expiry": "1.00:00:00",
      "MaxUnfinished": 5
    }
  }
}
```

La carpeta es un **área de paso**: todo upload, terminado o no, se elimina cuando pasa su caducidad, así
que la Server Action guarda lo que recibió donde la app mantiene sus datos. Sin `Folder`, el servidor usa
una carpeta propia dentro de la carpeta temporal del sistema, y registra cuál en el log.

Un upload pertenece a quien lo empezó: la persona que inició sesión, o el navegador, por una cookie
HttpOnly (`eq-uploads`). Nadie más lo continúa, lee su offset, lo borra o lo recibe en una action. Una
página de otro sitio se rechaza, por la misma regla y el mismo `Eq:ServerActions:AllowedOrigins`
que las Server Actions.

### Quién puede leer la carpeta

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="UnixFileMode OwnerOnly" src="src/eQuantic.UI.Server" -->

Solo la cuenta que ejecuta la app. Una máquina Linux tiene una única carpeta temporal para todas sus cuentas, así que sin
`Folder` el servidor guarda los uploads allí en una carpeta de la cuenta y de la app, cerrada a las demás cuentas. Si una
carpeta con ese nombre es de otra cuenta, la app se detiene al arrancar y pide un `Folder`.

Un `Folder` que crea el servidor queda cerrado igual. Uno que ya existe conserva los permisos que le diste, así que un
antivirus que se ejecuta con otra cuenta sigue leyéndolo. Una app que se ejecuta como root debe indicar su `Folder`: root
escribe en la carpeta de cualquier cuenta, y el servidor no puede saber que no es la suya.

### Los límites, y el tipo y el nombre de un archivo

*Desde **0.2.0-preview.68***  <!-- eq:since 0.2.0-preview.68 symbol="long MaxTotalBytes { get; set; }" src="src/eQuantic.UI.Server" -->

```json
{
  "EQuantic": {
    "Uploads": {
      "MaxUploadsPerOwner": 100,
      "MaxBytesPerOwner": 1073741824,
      "MaxTotalUploads": 10000,
      "MaxTotalBytes": 10737418240
    }
  }
}
```

Lo que el servidor guarda tiene límite, el de cada persona y el de todos juntos, y una subida terminada
cuenta hasta que caduca: `MaxUploadsPerOwner` (100) y `MaxBytesPerOwner` (1 GiB) para una persona,
`MaxTotalUploads` (10.000) y `MaxTotalBytes` (10 GiB) para todo el almacén. Un navegador que no envía
cookie es una persona nueva cada vez, así que solo los límites del almacén detienen un script que nunca
guarda una. Una subida que pasa un límite de subidas se rechaza con 429, y una que pasa un límite de bytes
con 413, cada una nombrando el límite.

El servidor dice qué es cada archivo: su tipo es el que nombra su extensión, como lo leen los archivos
estáticos de ASP.NET Core, nunca lo que envió el dispositivo, y su nombre no guarda carpeta, carácter de
control, carácter que un sistema de archivos rechaza, ninguno de los nombres que Windows reserva para sus
dispositivos, y nunca es `.` ni `..`. Una `Folder` dentro del web root detiene la app al arrancar, porque
los archivos estáticos servirían cada subida. La cookie `eq-uploads` es `Secure` salvo en HTTP plano hacia
la propia máquina o en Development, así que una app detrás de un proxy que termina el TLS la escribe bien sin forwarded
headers.

### Varias instancias

*Desde **0.2.0-preview.73***  <!-- eq:since 0.2.0-preview.73 symbol="interface IUploadStorage" src="src/eQuantic.UI.Server" -->

La carpeta pertenece a la instancia que la escribe. Detrás de un balanceador, cada parte de un upload y la
Server Action que lo recibe pueden llegar a otra instancia, así que una app que ejecuta varias da a sus
uploads un almacenamiento que todas alcanzan: una clase propia sobre su object store, contenedor de blobs,
base de datos o volumen compartido.

```csharp
builder.Services.AddUI(ui => ui.UseUploads(uploads => uploads
    .Accept(Uploads.Models)
    .UseStorage<BucketUploadStorage>()));
```

`BucketUploadStorage` implementa `IUploadStorage` y se registra como singleton. Guarda el registro de cada
upload, un `StoredUpload` (su id, su dueño, su política, el nombre del archivo, su tipo, su tamaño, su
inicio y su expiración), y sus bytes, mediante siete miembros: `CreateAsync`, `FindAsync`, `LengthAsync`,
`AppendAsync`, `OpenReadAsync`, `DeleteAsync` y `ListAsync`. El servidor lo lee todo de él, de quién es un
upload, hasta dónde llegó, los límites y la expiración, así que toda instancia responde igual a cada
petición de un upload.

Lo que un almacenamiento debe garantizar:

- `AppendAsync(id, offset, content)` añade el contenido solo cuando `offset` es la longitud que guarda, y
  si no, no guarda nada y responde 0: dos instancias pueden aceptar cada una una parte para el mismo
  offset. Un object store escribe cada parte como un objeto propio y las lee en orden; una base de datos
  añade una fila.
- Una parte cortada puede dejar todos, algunos o ninguno de sus bytes, en orden, siempre que `LengthAsync`
  responda lo que quedó guardado: la página lo pregunta y envía el resto.
- `ListAsync` se lee en cada creación, para contar los límites, y cada diez minutos, para eliminar lo que
  expiró.

El servidor solo entrega a un almacenamiento los ids que él mismo da, 32 dígitos hexadecimales en
minúscula, y responde cualquier otro como un upload que no existe. Entre instancias, creaciones que llegan
en el mismo instante a instancias distintas pueden ocupar cada una el último lugar que permite un límite.

## Dibujar el tuyo

*Desde **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="interface IUploads" src="src/eQuantic.UI.Primitives" -->

`FileUpload` se dibuja sobre la [capability](Capabilities-es) `IUploads`, que una página recibe para
dibujar otra cosa: una foto como avatar, un progreso en una barra de herramientas.

```csharp
public sealed class ModelButton(IFilePicker? picker, IUploads? uploads) : StatefulComponent
{
    private Upload? _upload;
    private IDisposable? _changes;

    protected override void OnUnmount() => _changes?.Dispose();

    public override VisualNode Build(ComponentContext context) => _upload switch
    {
        null => Button("Send a model", onPressed: () => _ = Choose()),
        { State: UploadState.Failed } failed => Text(failed.Error ?? "", TypeRole.BodyM),
        { State: UploadState.Completed } => Text("Sent", TypeRole.BodyM),
        var sending => ProgressBar((float)sending.Sent / sending.Size, label: "Sending the model"),
    };

    private async Task Choose()
    {
        if (picker is null || uploads is null) return;
        if (await picker.PickFileAsync(Uploads.Models.Filters) is not { } file) return;
        var upload = uploads.Start(file, Uploads.Models);
        _changes?.Dispose();
        _changes = upload.Subscribe(_ => SetState(() => { }));
        SetState(() => _upload = upload);
    }
}
```

`Start` responde al instante con el `Upload`, que sigue solo. Su `State` es `Waiting`, `Sending`,
`Paused`, `Completed`, `Failed` o `Cancelled`; `Sent` y `Size` son su progreso en bytes, `Error` por qué
falló y `Result` el `UploadedFile` cuando terminó. `Subscribe` escucha cada cambio y responde un
`IDisposable`, como [`INetworkStatus`](Capabilities-es), para que el componente lo termine donde él
mismo termina.

**Donde no existe.** El renderizado en el servidor no tiene navegador desde el que enviar, y los shells
nativos aún no tienen transporte: allí `IsAvailable` es falso, `FileUpload` dibuja la misma área
deshabilitada y `Start` responde un upload que ya falló, diciéndolo. El navegador habilita el área
cuando la página corre en él.

### Un rechazo en el idioma de la página

*Desde **0.2.0-preview.78***  <!-- eq:since 0.2.0-preview.78 symbol="UploadRefusal" src="src/eQuantic.UI.Primitives" -->

`policy.RefusalOf(name, size)` responde la regla que el archivo incumple, un `UploadRefusal`
(`Format`, luego `Size`), y los dos lados la dicen con las palabras del SDK,
`SdkStrings.UploadRefused(policy, refusal)`, en la cultura de la página: la página le dice su
cultura al servidor como lo hace la llamada de una Server Action, así que la fila y la respuesta del
servidor dicen lo mismo. "Aquí solo se aceptan archivos STL, OBJ, 3MF." y "El archivo supera los 250
MB que se aceptan aquí." en una página en español, "Only STL, OBJ, 3MF files are accepted here." en
una en inglés. Cualquier otro rechazo del servidor (una política que no acepta, un visitante bajo
una política que exige sesión, demasiados uploads sin terminar) llega a la página como su motivo
corto, en inglés.

Un `Upload` que falló guarda esa regla en `Refusal`, la regla de su política que rechazó el archivo
antes del envío, así que una página que dibuja el suyo la dice con las mismas palabras:

```csharp
{ State: UploadState.Failed } failed => Text(failed.Refusal is { } refusal
    ? SdkStrings.UploadRefused(failed.Policy, refusal)
    : failed.Error ?? "", TypeRole.BodyM),
```

## Límites

- Detrás de un balanceador, los uploads necesitan un almacenamiento que alcancen todas las instancias
  (Varias instancias, arriba): la carpeta sirve a una instancia.
- Una página de otro dominio necesita además que la política CORS de la app exponga las cabeceras de
  tus, que el SDK no configura.
