# Capacidades del dispositivo

> 🌐 Esta página en: [English](Capabilities) · [Português](Capabilities-pt-BR) · **Español** · [Français](Capabilities-fr) · [Deutsch](Capabilities-de)

Lo que la máquina puede hacer (cámara, ubicación, fotos, biometría, la red) como **servicios que se
toman por constructor**, realizados por host. Un componente pide una capacidad y nunca se entera de
qué destino respondió.

```csharp
public sealed class ScanShell(ICamera? camera, ILocation? location) : StatefulComponent
{
    private async void LocateAsync()
    {
        if (location is null) return;             // este host no tiene
        var here = await location.GetCurrentAsync();
    }
}
```

**Anulable, siempre.** Un host que no puede hacer algo no registra nada, así que el servicio se
resuelve a `null` y la aplicación muestra lo que ya sabe mostrar. Esa es la respuesta del framework
en todas partes: reportar la ausencia en lugar de fingir con un stub que falla más tarde, en un
momento peor.

| Capacidad | Qué responde | Desde |
|---|---|---|
| `IPhotoLibrary` | `GetPermissionAsync()`, `PickImageAsync()`, una imagen que la persona eligió | 0.2.0-preview.1 |
| `ICamera` | `StartPreviewAsync()` para una `ICameraSession`: una textura en vivo, y su `Capture()` para una foto fija | 0.2.0-preview.1 |
| `ILocation` | `GetCurrentAsync()`, y `Subscribe(…)` para el flujo de cambios | 0.2.0-preview.1 |
| `IBiometrics` | `IsAvailable`, `AuthenticateAsync(reason)`: Face ID / Touch ID / lo propio de la plataforma | 0.2.0-preview.1 |
| `IMotionSensor` | `Subscribe(…)` para las lecturas de movimiento del dispositivo | 0.2.0-preview.1 |
| `INetworkStatus` | `Current`, y `Subscribe(…)`: la conectividad y qué la transporta | 0.2.0-preview.1 |
| `ITextClipboard` | `ReadAsync()` / `Write(text)`, para el botón Copiar propio de una página y aquello por donde un campo nativo copia, corta y pega. Todos los destinos, teléfonos incluidos | 0.2.0-preview.1 |
| `IThemeController` | El interruptor claro/oscuro. Vea [ServerIntegration](ServerIntegration-es) | 0.2.0-preview.1 |
| `IAppStorage` / `ISecretStore` | Preferencias y secretos duraderos. Vea [Almacenamiento](Storage-es) | **0.2.0-preview.10** |
| `IClock` | `Every(interval, onTick)`: el tiempo mismo, como algo a lo que un componente puede suscribirse | **0.2.0-preview.31** |
| `IFrameTicker` | `OnFrame(tick)`: un callback antes de cada frame, con su tiempo y el delta, para lo que un estilo no puede expresar | **0.2.0-preview.46** |
| `IUiDispatcher` | `IsOnUiThread`, `Post(work)`: el hilo desde el que se puede tocar una UI, y el camino hacia él | **0.2.0-preview.46** |
| `IConsent` | `State`, `Grant()`, `Deny()`: la respuesta de quien visita al seguimiento no esencial, la cookie de la que depende el instalador de GTM. Vea [Analytics](Analytics-es) | **0.2.0-preview.46** |
| `IDeepLinks` | `Launch`, `Subscribe(onOpened)`: las URL CON las que se abre esta aplicación. Photon | **0.2.0-preview.47** |
| `IFileDialogs` | `PickFile`, `PickFiles`, `PickFolder`, `PickSavePath`: pedirle un archivo a una PERSONA. Escritorio | **0.2.0-preview.47** |
| `IWorkspace` | `Reveal(path)`, `OpenFile(path)`: entregar un ARCHIVO al sistema. Escritorio | **0.2.0-preview.49** |
| `IUrlLauncher` | `OpenUrlAsync(url)`, `CanOpen(url)`: entregar un ENLACE al sistema, por los esquemas que la aplicación abre. Photon, los teléfonos incluidos | **0.2.0-preview.64** |
| `IServerEvents` | `Subscribe(topic, onEvent, onRefused)`, `Connection`, `OnConnectionChanged(…)`: lo que el servidor publica en un tópico tipado, sobre una conexión por página. Web. Vea [Eventos del servidor](ServerEvents-es) | **0.2.0-preview.61** |
| `IPasskeys` | `IsAvailable`, `CreateAsync(options)`, `AuthenticateAsync(options)`: una passkey creada y usada con el JSON de Web Authentication del relying party. Web. Véase [Passkeys](#passkeys) | **0.2.0-preview.65** |
| `IFilePicker` | `IsAvailable`, `PickFileAsync(filters)`, `PickFilesAsync(filters)`: pedirle a una PERSONA archivos para leer o enviar, respondidos como `PickedFile`. Web y Windows. Véase [Elegir archivos](#elegir-archivos) | **0.2.0-preview.66** |
| `IFileSaver` | `IsAvailable`, `SaveTextAsync(name, text)`, `SaveBytesAsync(name, content)`: ofrecerle a una PERSONA un archivo que hizo la página, para guardarlo. Web y escritorio. Véase [Guardar un archivo que hizo la página](#guardar-un-archivo-que-hizo-la-página) | **0.2.0-preview.68** |
| `IUploads` | `IsAvailable`, `Start(file, policy)`: enviar un `PickedFile` al servidor de la propia app bajo una `UploadPolicy`, respondido como un `Upload` para seguir, pausar o cancelar. Web. Véase [Uploads](Uploads-es) | **0.2.0-preview.66** |
| `IFrameHost` | `IsFramed`, `Post(kind, data)`, `Subscribe(onMessage)`: la página que enmarca a esta, oída y avisada solo desde los orígenes que la app permite, los únicos que pueden enmarcar las páginas de la app, con la Content-Security-Policy activada o no (`http` solo en el loopback fuera de Development). Web. Ver [Componentes](Components-es) | **0.2.0-preview.76** |
| `IAppLifecycle` | `Current`, `Subscribe(onChanged)`: si la aplicación está al frente, a la vista, fuera de la vista o detenida. Todos los destinos. Ver [Cuando la aplicación sale de la vista](#cuando-la-aplicación-sale-de-la-vista) | **0.3.0-preview.1** |
| `IMaps` | `IsAvailable`, `SearchAsync(query)`, `ShowAsync(latitude, longitude, label)`: un lugar abierto en el mapa de la persona, con el enlace compuesto por cada shell. Photon. Ver [Un lugar en el mapa de la persona](#un-lugar-en-el-mapa-de-la-persona) | **0.3.0-preview.2** |

*Desde **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="interface IClock" src="src/eQuantic.UI.Primitives" -->

### El hilo desde el que se puede tocar una UI

*Desde **0.2.0-preview.46***  <!-- eq:since 0.2.0-preview.46 symbol="interface IUiDispatcher" src="src/eQuantic.UI.Primitives" -->

Una pantalla se construye, se maqueta y se dibuja en UN solo hilo: el hilo principal de la
plataforma en cada destino nativo, y el único hilo que hay en un navegador. Todo lo demás que hace
una aplicación ocurre en otra parte: un escáner que recorre un disco, una descarga, una lectura de
base de datos. Cuando una de esas cosas termina quiere mostrar lo que encontró, y `SetState` es la
forma.

Los campos de un componente cambiados desde otro hilo, mientras el hilo de render lee ese mismo
árbol, son una carrera de datos sin mensaje de error: un frame dibujado con estado medio viejo, una
colección enumerada mientras crece, un fallo que se reproduce una vez por semana.

**Nada que activar.** `SetState` le pregunta primero a `IUiDispatcher`. Fuera del hilo de UI la
mutación entera se encola y se ejecuta al principio del siguiente frame, antes de que se construya
nada; dentro de él, en línea. Donde no hay otro hilo no hay nada que
transferir, y la respuesta honesta es que la capacidad se reporta como ya en el hilo de UI: el
navegador tiene un solo hilo, y un servidor renderiza una petición en el hilo que la pidió.

**Y la línea que no cruza.** El dispatcher vuelve seguro el estado que viaja a través de `SetState`.
El estado compartido que un hilo de trabajo toca POR FUERA sigue siendo de la aplicación para
proteger: un modelo que la aplicación poda en un hilo de fondo, una colección a la que una tarea
añade. Una aplicación que leyera esta capacidad como "el threading ya está resuelto" y borrara su
propia guarda estaría borrando lo único que hay entre la pasada de render y un árbol que se modifica
debajo de ella. Lo que el dispatcher sí le da a esa guarda es una garantía que vale la pena: el
`SetState` que LEVANTA una bandera se ejecuta en línea cuando viene del hilo de UI, así que la
bandera ya está arriba antes de que empiece el trabajo.

### El reloj de frames

*Desde **0.2.0-preview.46***  <!-- eq:since 0.2.0-preview.46 symbol="interface IFrameTicker" src="src/eQuantic.UI.Primitives" -->

`IClock` es periódico a propósito (cientos de milisegundos en adelante), y su propia valla dice por
qué la animación por frame no se ofreció a través de él. `IFrameTicker` es ese otro contrato: un
callback antes de cada frame, que lleva el tiempo del frame y el delta desde el último del
suscriptor, en el hilo de UI y antes de que se construya el árbol, así que un `SetState` dentro de
un tick es lo que ese mismo frame dibuja.

```csharp
protected override void OnMount() =>
    _ticking = Ticker.OnFrame(tick => SetState(() => _phase += tick.DeltaMs / 1000f));

protected override void OnUnmount() => _ticking?.Dispose();
```

Una suscripción MANTIENE LOS FRAMES FLUYENDO, que es el propósito y también el coste: libérala
cuando el movimiento se detenga. En un servidor no hay frames, así que suscribirse funciona y nunca
se dispara.

**La mayor parte del movimiento no necesita nada de esto.** Un cambio de estilo se desliza
solo (vea [Photon](Photon-es#movimiento-que-significa-lo-que-dice)); el ticker es para lo que un estilo no
puede expresar: física, una simulación, geometría recalculada en cada frame a partir de datos que
nunca se detienen.

#### El tiempo de un tick

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="record struct FrameTick(double TimeMs" src="src/eQuantic.UI.Primitives" -->

`tick.TimeMs` es el reloj de frames del host, un `double` de milisegundos, tan preciso después de días como en el primer
minuto. Cada host lo inicia en un momento propio, así que un componente lee la diferencia entre dos ticks: guarde el
tiempo como `double` y reduzca la diferencia.

### Cuando la aplicación sale de la vista

*Desde **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="interface IAppLifecycle" src="src/eQuantic.UI.Primitives" -->

`IAppLifecycle` dice dónde está la aplicación para la persona que la usa, y cada cambio de ello. Su
`Current` es un `AppLifecycleState`, los cinco estados del `WidgetsBindingObserver` de Flutter, en
el orden de Flutter:

- `Resumed`: a la vista, al frente y recibiendo la entrada.
- `Inactive`: a la vista, sin el foco. Otra ventana lo tiene, o un aviso está sobre la aplicación.
- `Hidden`: fuera de la vista. La ventana está minimizada o la pestaña está en segundo plano.
- `Paused`: detenida en segundo plano, donde un teléfono puede terminar el proceso sin decir nada
  más.
- `Detached`: sin ninguna vista, antes de que aparezca la primera y después de que se cierre la
  última.

Un cambio pasa por cada estado entre donde estaba la aplicación y donde está: una ventana minimizada
mientras tenía el foco se oye como `Inactive` y luego `Hidden`, y vuelve como `Inactive` y luego
`Resumed`. Así un componente actúa sobre el único estado que le importa. Un reloj que nadie ve se
detiene en `Hidden` y vuelve a andar a la vista:

```csharp
public sealed class LiveCounter(IClock clock, IAppLifecycle lifecycle) : StatefulComponent
{
    private IDisposable? _tick;
    private IDisposable? _watch;
    private int _seconds;

    protected override void OnMount()
    {
        _watch = lifecycle.Subscribe(state =>
        {
            if (state == AppLifecycleState.Hidden) Stop();
            else if (InView(state) && _tick is null) Start();
        });
        if (InView(lifecycle.Current)) Start();
    }

    protected override void OnUnmount()
    {
        _watch?.Dispose();
        Stop();
    }

    private static bool InView(AppLifecycleState state) =>
        state is AppLifecycleState.Resumed or AppLifecycleState.Inactive;

    private void Start() => _tick = clock.Every(TimeSpan.FromSeconds(1), () => SetState(() => _seconds++));

    private void Stop()
    {
        _tick?.Dispose();
        _tick = null;
    }

    public override VisualNode Build(ComponentContext context) => Text($"{_seconds}s in view");
}
```

Cada destino lee el estado de sus propios hechos. La web lee la visibilidad de la página, el foco de
la ventana, la página congelada o guardada en la caché de ida y vuelta, y su descarga. Windows lee la
ventana mostrada, minimizada, activada y destruida. Android lee la actividad iniciada, reanudada,
pausada, detenida y destruida. El renderizado en el servidor responde `Resumed` y no oye nada,
porque el marcado se renderiza para ser visto.

Un paso más allá de Flutter: una aplicación que empieza fuera de la vista entra en el estado en que
está. Flutter sube desde `detached` y dice `resumed` primero, y un componente que empieza su trabajo
en `resumed` lo empezaría para una pantalla que nadie vio.

La pantalla `/clock` del ejemplo del dashboard cuenta solo los segundos en que la página estuvo a la
vista.

### El Mac y el iPhone también lo informan

*Desde **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="class AppleSceneLifecycle" src="src/eQuantic.UI.Native.Shell.Apple" -->

Nada que escribir: en el Mac y en el iPhone `IAppLifecycle` se resuelve como en cualquier otro sitio, y
el `LiveCounter` de arriba detiene su reloj bajo una ventana minimizada y en el segundo plano de un
teléfono. Cada shell lee lo que dice su plataforma.

**En el Mac**, cuatro hechos leídos juntos: la aplicación activa o no, oculta (⌘H) o no, la ventana
minimizada o no, y la ventana cubierta por otra o no. La ventana es `Hidden` mientras está minimizada,
la aplicación oculta o la ventana cubierta, incluso con la aplicación activa, ya que un reloj que nadie
ve debe detenerse. Es `Resumed` mientras la aplicación está activa y la ventana a la vista, e
`Inactive` a la vista sin el foco: otra aplicación al frente, o al lado. Cerrar la ventana o salir es
`Detached`, y después no se dice nada más.

**En el iPhone**, los callbacks de la escena. Una escena que pasa a activa es `Resumed`. La que está a
punto de perder el foco (una llamada, el selector de apps, el camino a la pantalla de inicio) es
`Inactive`, la que entra en el segundo plano es `Paused`, oída pasando por `Hidden`, y la que vuelve es
`Inactive` hasta que está activa de nuevo. Enviada a la pantalla de inicio y abierta otra vez, la app se
oye `Inactive`, `Hidden`, `Paused`, y luego `Hidden`, `Inactive`, `Resumed`. El sistema puede terminar
una escena en el segundo plano y conectar otra cuando la persona vuelve, y solo habla la escena más
nueva: el fin de la antigua nunca se oye como la app deteniéndose bajo una pantalla que está al frente.

### Un enlace hacia dentro de la aplicación

*Desde **0.2.0-preview.47***  <!-- eq:since 0.2.0-preview.47 symbol="interface IDeepLinks" src="src/eQuantic.UI.Primitives" -->

El `acme://activate?key=…` de un correo de licencia, un enlace de vuelta desde un inicio de sesión
en el navegador, un colega que pega un enlace a una pantalla. Declarar el esquema es
`builder.Bundle.UrlScheme("acme")` (vea
[Photon](Photon-es#decir-lo-que-el-sistema-lee-sobre-tu-app)); `IDeepLinks` es la aplicación
LEYENDO con qué se abrió. Sin las dos mitades un deep link abre la aplicación por su puerta
principal y suelta lo que traía, lo que para quien hizo clic se ve exactamente como un enlace roto.

```csharp
protected override void OnMount()
{
    if (Links.Launch is { } opened) Activate(opened);   // lo que ARRANCÓ esta aplicación
    _link = Links.Subscribe(Activate);                  // y cada uno de ahora en adelante
}

protected override void OnUnmount() => _link?.Dispose();
```

**Haz las dos cosas, y este es el porqué.** `Launch` no se puede leer en un constructor en macOS,
medido y no supuesto. La URL de arranque llega como un AppleEvent, los AppleEvents los entrega EL
run loop, y el run loop arranca después de que se construye el primer árbol, así que un arranque en
frío llega a un SUSCRIPTOR y encuentra la propiedad todavía nula un momento antes. La suscripción es
lo que atrapa un arranque en frío; la propiedad es para preguntar después, en una pantalla
construida más tarde. Una aplicación que hace las dos cosas acierta en todas partes.

`Launch` no se vuelve a entregar a un suscriptor, así que una aplicación que hace las dos cosas
actúa una vez. Una URL que la aplicación no RECONOCE se entrega igual: decidir qué significa un host
desconocido es cosa de la aplicación, y tragársela sería decidir en su nombre sin dejar rastro. Una
cadena que no es una URL se descarta.

**En un teléfono** (*Desde 0.2.0-preview.63*) las mismas dos líneas funcionan, y el mismo
`builder.Bundle.UrlScheme("acme")` es la declaración entera: el build escribe el tipo de URL que un
iPhone lee y el filtro de enlaces que Android compara, y nadie abre un `Info.plist` ni un
manifiesto.

- Un teléfono entrega el enlace CON el arranque, así que ahí `Launch` ya está puesto cuando se
  construye el primer árbol, y es exacto: una aplicación abierta desde su icono responde `null`, y
  un enlace tocado una hora después lo oye un suscriptor y no pasa a ser ese valor.
- Un enlace abierto mientras la aplicación corre llega a la aplicación en ejecución. En Android una
  aplicación que declara un esquema es una sola tarea, así que el sistema le entrega el enlace en
  lugar de arrancar una segunda copia encima, y solo se entrega un enlace de un esquema que la
  aplicación declaró, lo envíe quien lo envíe.
- Estos son los esquemas propios de la aplicación. Un enlace `https` que abre la aplicación sin
  preguntar nada (Universal Links, App Links) necesita también la palabra del sitio, y
  [todavía no está](https://github.com/eQuantic/equantic-ui/issues/873).

Solo Photon: en la web un deep link es la barra de direcciones y el router ya es su dueño.

### Elegir archivos

*Desde **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="interface IFilePicker" src="src/eQuantic.UI.Primitives" -->

`IFilePicker` le pide a una persona archivos para leer o enviar, y un `DropTarget` recibe los que se
sueltan sobre un área. Ambos responden con `PickedFile`: un nombre, un tipo MIME, un tamaño y el
contenido, **nunca una ruta**. Un navegador le entrega a la página el contenido y no dónde está, y
el selector de un teléfono responde con una dirección de ámbito limitado, así que una ruta es una
promesa que solo un escritorio puede cumplir. Cuando la ruta ES lo que importa, abrir un documento
para editarlo en su sitio, la puerta es el [`IFileDialogs`](#pedirle-un-archivo-a-una-persona) del
escritorio.

```csharp
public sealed class ImportCard(IFilePicker? picker) : StatefulComponent
{
    private static readonly FileFilter[] Sheets = [new FileFilter("Spreadsheets", "csv")];
    private bool _over;
    private string _status = "Nothing imported yet";

    public override VisualNode Build(ComponentContext context) =>
        DropTarget(
            Column(gap: Space.S3, children: [
                Text(_over ? "Release to import" : _status, TypeRole.BodyM),
                Button("Choose a file", onPressed: Choose),
            ]),
            onDropped: files => _ = Import(files[0]),
            onDragOverChanged: over => SetState(() => _over = over));

    private async void Choose()
    {
        if (picker is not null && await picker.PickFileAsync(Sheets) is { } file)
            await Import(file);
    }

    private async Task Import(PickedFile file)
    {
        var text = await file.ReadAllTextAsync();
        SetState(() => _status = $"{file.Name}: {text.Split('\n').Length} rows");
    }
}
```

Pídelo desde un manejador de pulsación. Un navegador abre su selector solo en respuesta a un gesto
de la persona, así que una llamada desde un temporizador, o después de esperar otra cosa, se
rechaza, y la respuesta es la misma que la de una cancelación: `null` de `PickFileAsync`, una lista
vacía de `PickFilesAsync`.

Los filtros son lo que el selector ofrece primero, y un navegador deja que la persona los amplíe,
así que comprueba lo que llega allí donde se recibe. Elegir un archivo no lee nada de él:
`ReadAllBytesAsync` y `ReadAllTextAsync` (UTF-8) leen todo el contenido, lo que sirve para un
archivo lo bastante pequeño como para tenerlo entero, una hoja de cálculo que importar o una imagen
que previsualizar.

Un `DropTarget` es transparente para el layout: el hijo es el área y lo dibuja todo, y
`onDragOverChanged` avisa cuando se arrastran archivos sobre ella, para que el área invite a
soltarlos. Solo cuentan los archivos, y un área deshabilitada (`enabled: false`) rechaza lo que se
suelta en lugar de dejarlo caer a lo que hay detrás. Una vez que una página ha mostrado un área de
soltar, un archivo soltado fuera de todas las áreas se rechaza en lugar de abrirse encima de la
página. Soltar es un gesto del puntero, así que deja un botón junto al área: es lo que alcanzan un
teclado y un lector de pantalla.

Para enviar lo elegido al servidor de la propia app, en partes que puede reanudar, véase
[Uploads](Uploads-es): el componente `FileUpload` es el área, el botón y el progreso en uno.

Web y Windows (*Desde 0.2.0-preview.80*). macOS llega en [#1216](https://github.com/eQuantic/equantic-ui/issues/1216) y los teléfonos en
[#782](https://github.com/eQuantic/equantic-ui/issues/782): hasta entonces el selector se resuelve a `null` allí, y un área de soltar dibuja su
hijo y no recibe nada.

### Guardar un archivo que hizo la página

*Desde **0.2.0-preview.68***  <!-- eq:since 0.2.0-preview.68 symbol="interface IFileSaver" src="src/eQuantic.UI.Primitives" -->

`IFileSaver` es la dirección contraria: un archivo que la página HIZO, entregado a la persona para que
lo guarde. Códigos de recuperación mostrados una vez, un informe exportado de una tabla, un dibujo: el
contenido existe solo en la página, así que ninguna dirección podría servirlo después. La página da un
nombre y el contenido, como texto o como bytes, y cada destino hace lo que guardar significa allí.

```csharp
public sealed class RecoveryCodes(IFileSaver? saver, ITextClipboard? clipboard) : StatefulComponent
{
    private const string Codes = "7KQ2-M9XD\nP4TN-8WCE\nH6JB-2RZF\n";
    private string _said = "";

    public override VisualNode Build(ComponentContext context) =>
        Column(gap: Space.S3, children: [
            Text(Codes, TypeRole.BodyL),
            Row(gap: Space.S3, children: [
                Button("Download .txt", onPressed: () => _ = Download()),
                Button("Copy all", Variant.Outline, onPressed: () => clipboard?.Write(Codes)),
            ]),
            Text(_said, TypeRole.BodyM),
        ]);

    private async Task Download()
    {
        if (saver is null) return;
        var outcome = await saver.SaveTextAsync("recovery-codes.txt", Codes);
        SetState(() => _said = outcome == FileSaveOutcome.Cancelled ? "Nothing was saved." : "Saved.");
    }
}
```

- **El navegador** lo descarga: el contenido se vuelve un archivo con ese nombre, guardado como el
  navegador guarda cada descarga. Ofrécelo desde un handler de pulsación, antes de esperar cualquier
  otra cosa: el navegador decide lo que un clic puede hacer por el gesto todavía en curso.
- **Un escritorio** (macOS, Windows) abre su panel de guardar con el nombre, filtrado por su
  extensión, y escribe el archivo donde la persona eligió.
- **El tipo de medio** sale del nombre: `codes.txt` es `text/plain`, `report.csv` es `text/csv`, y un
  tipo que el SDK no conoce es bytes. Pasa `mimeType` solo para decir lo que el nombre no dice.

La respuesta es un `FileSaveOutcome`, lo que el destino sabe de verdad: `Saved` cuando el archivo se
escribió donde la persona eligió, `Cancelled` cuando la persona cerró el panel, y `Offered` desde el
navegador, que no le dice a la página adónde fue una descarga ni si la persona la guardó.

Los teléfonos guardan con su selector de exportación, que realiza [#782](https://github.com/eQuantic/equantic-ui/issues/782). Hasta entonces ningún shell
de teléfono registra uno, así que un componente que lo exige falla con la frase que nombra la
capacidad, y uno que recibe `IFileSaver?` recibe `null`. Un renderizado en el servidor no tiene una
persona a quien ofrecerle un archivo, así que allí una llamada lanza con ese motivo
([Renderizar en el servidor](#renderizar-en-el-servidor)).

### Pedirle un archivo a una persona

*Desde **0.2.0-preview.47***  <!-- eq:since 0.2.0-preview.47 symbol="interface IFileDialogs" src="src/eQuantic.UI.Primitives" -->

La única forma en que una aplicación en sandbox toca algo que no se le dio, y la razón por la que
existe `PhotonEntitlements.UserSelectedFiles`.

```csharp
var folder = await Dialogs.PickFolder("Choose a folder to scan");
var report = await Dialogs.PickSavePath("report.csv",
    filters: [new FileFilter("Spreadsheets", "csv")]);
```

Null significa que la persona CANCELÓ, que es una respuesta corriente y no una excepción: quien
cierra un diálogo no ha fallado en nada, y una aplicación que tiene que capturar para enterarse es
una aplicación que se va a olvidar de hacerlo. `PickFiles` responde con una lista vacía por la misma
razón: quien está a punto de iterar no debería tener que preguntar dos veces.

Llama desde cualquier parte. Los paneles son modales y solo del hilo principal, y la realización
pasa ella misma por `IUiDispatcher`, porque un panel abierto desde un hilo de trabajo no se abre en
absoluto: simplemente nunca aparece, sin nada en el registro.

**Una ruta vale para ESTA EJECUCIÓN.** En una aplicación en sandbox el permiso que una persona
concedió al elegir un archivo no sobrevive a un reinicio; eso necesita un marcador con ámbito de
seguridad (security-scoped bookmark), que es otra moneda y todavía no se ofrece. Una aplicación que
guarda la ruta y la lee en el siguiente arranque es rechazada sin explicación. Solo escritorio: el
selector de un teléfono responde con una URL con ámbito y no con una ruta.

### Entregarle un archivo al sistema

*Desde **0.2.0-preview.49***  <!-- eq:since 0.2.0-preview.49 symbol="interface IWorkspace" src="src/eQuantic.UI.Primitives" -->

La otra mitad de `IFileDialogs`: aquel le pide una ruta a una persona, este le devuelve una ruta al
sistema. Lo que hace un escáner de disco después de encontrar al culpable, lo que hace una aplicación
con el informe que acaba de escribir y que la persona quiere en su hoja de cálculo.

```csharp
Workspace.Reveal(folder);                    // mostrar dónde ESTÁ, seleccionado, sin abrir
Workspace.OpenFile(reportPath);              // entregarlo a quien sea dueño de ese tipo de archivo
```

Cada uno responde si el sistema lo aceptó. `false` es una respuesta corriente y no una excepción:
una ruta puede desaparecer entre un escaneo y un clic. La línea es QUIÉN se equivocó: que el sistema
rechace algo que se podía haber preguntado es `false`; una ruta relativa, que a ningún sistema se le
podría haber entregado, es error de quien llama y lanza. `Reveal` muestra un archivo o una carpeta
seleccionados en el explorador de archivos sin abrirlos; `OpenFile` toma un ARCHIVO y lo entrega a
quien es dueño de su tipo. Solo escritorio, por la misma razón que los diálogos: un teléfono tiene
una hoja de compartir y un proveedor de documentos, que no son esto.

### Abrir un enlace

*Desde **0.2.0-preview.64***  <!-- eq:since 0.2.0-preview.64 symbol="interface IUrlLauncher" src="src/eQuantic.UI.Primitives" -->

Un enlace se le entrega al sistema igual en un escritorio y en un teléfono: una pantalla de ajustes
con un enlace a su propia página de privacidad, un botón "Contactar con soporte", la dirección de una
tienda abierta en el mapa de la persona.

```csharp
await Links.OpenUrlAsync(new Uri("https://acme.example/privacy"));   // un navegador
await Links.OpenUrlAsync(new Uri("mailto:support@acme.example"));    // la app de correo, una vez que Program.cs abre mailto
if (Links.CanOpen(acmeLink)) …                                       // una PREGUNTA: sin diálogo, sin efecto secundario
```

Cada uno responde si el sistema lo aceptó, y `false` es una respuesta corriente: un esquema puede no
tener nada detrás en esta máquina. Una URL relativa, que a ningún sistema se le podría haber
entregado, es error de quien llama y lanza. Abrir es asíncrono porque un iPhone dice si abrió el
enlace en un callback, más tarde; un escritorio y Android responden en el acto, y la tarea ya viene
terminada.

Cada shell de Photon lo realiza. El navegador no registra ninguno: allí un enlace es un ancla, y el
navegador ya lo enruta. Es un contrato propio, aparte de `IWorkspace`, porque un contrato que
también muestra un archivo en un explorador de archivos es uno que un teléfono nunca podría
registrar.

#### Qué enlaces abre

*Desde **0.2.0-preview.50***  <!-- eq:since 0.2.0-preview.50 symbol="class OpenUrlPolicy" src="src/eQuantic.UI.Primitives" -->

**Una URL se entrega por esquema, y solo por los esquemas que tu aplicación abre.** Entregar una URL
al sistema operativo la entrega a quien reclame su esquema: `https` llega a un navegador, que es lo
que significa "abrir este enlace"; `file` lanza lo que la ruta nombra; otros esquemas abren sesiones
o ejecutan la aplicación que los haya registrado. Un enlace que llegó en contenido (un elemento de
un feed, un valor con el que respondió un servidor) nunca debe poder elegir entre esos, así que cada
realización consulta una `OpenUrlPolicy` antes que a la plataforma. Por defecto entrega `http`,
`https` y cada esquema al que la aplicación declaró responder con `builder.Bundle.UrlScheme(…)`: el
SDK los conoce, así que nadie los dice dos veces. Cualquier otra cosa es una línea en `Program.cs`:

```csharp
builder.Workspace.OpensMail();                          // mailto:, un botón "Contactar con soporte"
builder.Workspace.OpensPhone().OpensMessages();         // tel:, sms:
builder.Workspace.Opens("x-apple.systempreferences");   // el de otra aplicación, o el del sistema, por nombre
```

Una URL rechazada responde `false`, exactamente como hace el sistema con un esquema que nadie
reclama, y la realización registra el esquema y la única línea que lo abriría. No es una excepción,
porque la política existe para las URL que la aplicación no escribió, y un enlace hostil tiene que
ser algo que un manejador de clic pueda entregar sin un `try/catch`. `CanOpen` aplica la misma
política, así que un botón condicionado por él desaparece justo para los enlaces que `OpenUrlAsync`
rechazaría. `file` no se puede habilitar: un archivo tiene puertas tipadas, `OpenFile` y `Reveal`,
que comprueban que la ruta existe y nunca lanzan una carpeta. Una aplicación con reglas propias
registra su propia `OpenUrlPolicy` antes de `Build()`, y la del builder se aparta.

#### En un teléfono

Un teléfono responde `CanOpen` solo para los esquemas por los que el manifiesto de la aplicación dice
que puede preguntar: `LSApplicationQueriesSchemes` en iOS, y `queries` desde Android 11, donde a una
aplicación que no enumera nada se le dice que nada abre ni siquiera un enlace `https`. El build
escribe los dos a partir de las mismas líneas `builder.Workspace.Opens…` con las que se construye la
política (con los dos esquemas de la web en Android), así que la pregunta dice la verdad y nadie abre
un `Info.plist` ni un manifiesto. Por eso también un esquema abierto ahí es una constante: uno
construido en tiempo de ejecución no alcanza un manifiesto escrito en tiempo de build, y el build se
detiene en esa línea ([`EQ3007`](Diagnostics)). Una aplicación que registra su propia
`OpenUrlPolicy` tiene sus líneas `Allowing(…)` leídas de la misma manera.

Lo que abre cada uno:

- `tel:` el marcador del teléfono, con el número en él. La llamada la hace la persona.
- `sms:` la app de mensajes, y `mailto:` la app de correo.
- Un lugar, como enlace de mapa: `https://maps.apple.com/?q=…` abre Mapas en un iPhone, y
  `geo:0,0?q=…` (con `Opens("geo")`) la app de mapas en Android. Una llamada abre un lugar en
  cualquier sistema: [un lugar en el mapa de la persona](#un-lugar-en-el-mapa-de-la-persona).

El simulador de iOS no tiene la app Teléfono ni Mail, así que allí `tel:` y `mailto:` responden
`false`.

#### Un lugar en el mapa de la persona

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="interface IMaps" src="src/eQuantic.UI.Primitives" -->

La dirección de una tienda o un punto de encuentro se abre en el mapa de la persona con una
llamada, y cada shell compone el enlace que atiende el mapa de su sistema: `maps.apple.com` en un Mac y
en un iPhone, `geo:` en Android, `bingmaps:` en Windows. La aplicación dice el lugar y nunca aprende qué
enlace quiere cada sistema.

```csharp
await Maps.SearchAsync("Praça do Comércio, Lisboa");        // el mapa lo busca
await Maps.ShowAsync(38.7077, -9.1365, "Café da Baixa");    // un punto, con nombre
if (Maps.IsAvailable) …                                     // una PREGUNTA: nada se abre
```

Cada una responde si el sistema lo aceptó. Donde falta la aplicación de mapas del sistema, como en un
Windows sin Mapas o en un Android sin aplicación de mapas, el mismo lugar se abre en la página web de un
mapa (Bing Maps en Windows, Google Maps en Android), y `false` significa que nada en el dispositivo
abre ninguno de los dos. Una búsqueda en blanco y unas coordenadas que no son un punto de la Tierra son
un error de quien llama y lanzan una excepción. Las coordenadas se escriben con punto en los decimales,
sea cual sea la cultura de la persona.

No se declara nada en `Program.cs`. La `OpenUrlPolicy` de la aplicación juzga los enlaces que la
aplicación entrega, que pueden venir del contenido, y estos los compone el shell a partir del lugar, así
que la política no se consulta. En Android el build incluye `geo` en las `queries` de toda aplicación,
para que `IsAvailable` diga la verdad.

Todo shell Photon registra `IMaps`. El navegador registra uno no disponible, para que una página que lo recibe
se construya allí y muestre su propio enlace a la página web de un mapa.

### Passkeys

*Desde **0.2.0-preview.65***  <!-- eq:since 0.2.0-preview.65 symbol="interface IPasskeys" src="src/eQuantic.UI.Primitives" -->

Una passkey es un par de claves que el dispositivo guarda para un relying party: se crea una vez y
luego se usa para firmar el desafío de ese relying party, así que una persona inicia sesión con el
bloqueo del propio dispositivo y sin contraseña. `IPasskeys` crea una y firma con ella. El relying
party, tu servidor, escribe las opciones y verifica la respuesta.

```csharp
[Page("/sign-in")]
public sealed class SignInPage(IPasskeys? passkeys = null) : StatefulComponent
{
    private string? _options;
    private string _said = "";

    // Se piden cuando la pantalla se abre, para que la pulsación empiece la ceremonia de inmediato.
    protected override void OnMount() => _ = Prepare();

    [ServerAction]
    public Task<string> BeginSignIn() => RelyingParty.RequestOptionsAsync();   // tu biblioteca de Web Authentication

    [ServerAction]
    public Task<bool> FinishSignIn(string credential) => RelyingParty.VerifyAsync(credential);

    private async Task Prepare()
    {
        if (passkeys is not { IsAvailable: true }) return;
        var options = await BeginSignIn();
        SetState(() => _options = options);
    }

    private async Task SignIn()
    {
        if (passkeys is null || _options is not { } options) return;
        var result = await passkeys.AuthenticateAsync(options);   // lo primero que hace la pulsación
        var signedIn = result.Outcome == PasskeyOutcome.Succeeded && await FinishSignIn(result.Credential!);
        var next = await BeginSignIn();
        SetState(() =>
        {
            _said = signedIn ? "Welcome back." : "Not signed in.";
            _options = next;
        });
    }

    public override VisualNode Build(ComponentContext context) =>
        Column(gap: Space.S3, children: [
            Button("Sign in with a passkey", onPressed: () => _ = SignIn()),
            Text(_said, TypeRole.BodyM),
        ]);
}
```

**El JSON del relying party, de ida y de vuelta.** Las opciones son el JSON de Web Authentication del
W3C que escribe la biblioteca de tu servidor (fido2-net-lib en .NET, SimpleWebAuthn, py_webauthn),
solo o dentro de un miembro `publicKey`, y `Credential` es el JSON que ella verifica
(`RegistrationResponseJSON` de `CreateAsync`, `AuthenticationResponseJSON` de `AuthenticateAsync`). El
componente solo pasa el texto en los dos sentidos, y nunca se topa con un campo, una cadena base64url
ni un `ArrayBuffer`.

**Pide las opciones cuando la pantalla se abra.** Safari solo ejecuta una ceremonia dentro del gesto
de la persona, y una server action esperada entre la pulsación y la llamada puede gastarlo. Safari
entonces la rechaza igual que rechaza a una persona que se echó atrás, y la página lee `Cancelled`.
Pide las opciones cuando la pantalla se abra, empieza la ceremonia lo primero en la pulsación y vuelve
a pedirlas después de cada ceremonia, porque un desafío vale para una sola. Y vale solo por un tiempo:
una pantalla que guarda sus opciones mientras está quieta las renueva con un reloj (`IClock`), dentro
del tiempo de vida que su relying party da a un desafío, y no empieza ninguna ceremonia con opciones
más viejas que eso, porque el servidor rechazaría la respuesta y una passkey creada para ella se
quedaría en el dispositivo sin nada que la registre. La página `/passkeys` del sample del dashboard
hace las dos cosas.

| Desenlace | Qué pasó |
|---|---|
| `Succeeded` | `Credential` lleva el JSON para que el servidor lo verifique |
| `Cancelled` | La persona se echó atrás, o la ceremonia caducó (Web Authentication informa de las dos cosas igual, a propósito), o en Safari un gesto gastado |
| `AlreadyRegistered` | Una creación que el dispositivo rechazó porque guarda una passkey que las opciones excluían: deja que la persona inicie sesión con ella |
| `Failed` | Cualquier otro rechazo: opciones que no son el JSON, un relying party que no coincide con la dirección de la página |
| `Unavailable` | Este host no puede ejecutar una ceremonia. Es el cero del desenlace, así que un resultado que nadie rellenó nunca se lee como un inicio de sesión |

Un cancellation token pasado a cualquiera de las dos llamadas aborta la ceremonia, que entonces
responde `Cancelled`.

**Dónde se ejecuta.** En el navegador, en un contexto seguro: una página https, o localhost mientras
se desarrolla. Fuera de uno, `IsAvailable` es `false`. El renderizado en el servidor recibe una
ausente, y los shells nativos todavía ninguna: Apple, Android y Windows la realizan en
[#1018](https://github.com/eQuantic/equantic-ui/issues/1018),
[#1019](https://github.com/eQuantic/equantic-ui/issues/1019) y
[#1020](https://github.com/eQuantic/equantic-ui/issues/1020).

**Verificar le toca al servidor.** El dispositivo crea y firma, y nada en el SDK comprueba una firma
ni una atestación. La página `/passkeys` del sample del dashboard muestra la ida y la vuelta con un
relying party que solo comprueba que su desafío volvió, y lo dice en la propia página.

#### En Windows

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class WindowsPasskeys" src="src/eQuantic.UI.Native.Shell.Windows" -->

Una app Photon en Windows crea y usa un passkey a través del prompt que dibuja el sistema, que llega
a Windows Hello, a una llave de seguridad y a un teléfono, como lo hace un navegador en el mismo PC
([#1020](https://github.com/eQuantic/equantic-ui/issues/1020)). La página es la misma: entra el JSON del relying party, sale su JSON, y los desenlaces son
los mismos.

- **Las opciones nombran a su relying party**: el `rp.id` de una creación y el `rpId` de un inicio de
  sesión. Un navegador usa el dominio de la página cuando faltan; una app de escritorio no tiene
  página, así que unas opciones sin él terminan en `Failed`. La biblioteca del relying party lo
  escribe cuando conoce su dominio.
- **El origen es el del propio relying party.** El client data que firma el autenticador lleva
  `https://` y el id del relying party como origen, que es lo que debe esperar la biblioteca del
  servidor.
- **La ventana sigue dibujando.** La ceremonia corre en un hilo propio, con el prompt perteneciente a
  la ventana de la app.

## Respuestas que no se quedan quietas

`ILocation`, `IMotionSensor` e `INetworkStatus` son las que tienen una respuesta que CAMBIA, así que
devuelven un `IDisposable` desde `Subscribe` en lugar de un valor. Libéralo cuando el componente se
vaya, o la suscripción sobrevive a lo que estaba actualizando.

`IClock` es la que tiene una respuesta que NO ES MÁS QUE cambio, y es lo que necesita una
pantalla que avanza sola: un carrusel, un contador en vivo, un estado que hace polling. Todo lo
demás de aquí reacciona a algo que hizo una persona.

```csharp
public sealed class Carousel(IClock clock) : StatefulComponent
{
    private IDisposable? _tick;
    private int _slide;

    protected override void OnMount() =>
        _tick = clock.Every(TimeSpan.FromSeconds(4), () => SetState(() => _slide = (_slide + 1) % 3));

    protected override void OnUnmount() => _tick?.Dispose();
}
```

El par es el contrato: `OnMount` se suscribe, `OnUnmount` libera, y sin la segunda mitad cada
navegación deja un temporizador corriendo contra un componente que nadie puede ver. En un SERVIDOR
el reloj nunca hace tick, que es la respuesta correcta y no una que falte: un servidor renderiza un
frame, así que el primer pintado es el estado con el que se construyó el componente y los ticks
empiezan en la hidratación. Un teléfono que pasó diez minutos en un bolsillo vuelve a UN tick, nunca
a seiscientos.

Es un reloj PERIÓDICO y no un reloj de frames, a propósito. Lo que se mueve en cada frame usa el
[reloj de frames](#el-reloj-de-frames), `IFrameTicker`, y la mayor parte del movimiento no usa
ninguno de los dos: el `Transition` de un estilo lo anima.

`INetworkStatus` reporta **la conectividad tal como la ve la plataforma**, no una promesa de que un
host concreto vaya a responder. Una aplicación que muestra un "en línea" caducado es peor que una
que no dice nada.

## Permisos

`PermissionState` tiene cuatro respuestas, y la tercera es la que las aplicaciones olvidan:

- `NotDetermined`: nunca se preguntó. Preguntar muestra el aviso del sistema.
- `Granted`.
- `Denied`: rechazado, y **volver a preguntar no hace nada**. Solo los ajustes del sistema pueden
  cambiarlo, así que un botón que vuelve a preguntar es un botón que no hace nada; envía a la
  persona a los ajustes en su lugar.
- La plataforma también puede reportar una restricción que el usuario no puede levantar en absoluto.

En nativo, los textos que el sistema operativo muestra en el aviso vienen del builder, en `Program.cs`:

```csharp
builder.Capabilities.UseCamera("Scan a barcode to add an item.");
```

El build los lee hacia el manifiesto de la plataforma (`Info.plist`, el manifiesto de Android), así
que la razón que lee un usuario se enuncia una vez, en la aplicación. Tiene que ser una constante.

> **Cruza por NOMBRE, nunca por ordinal.** El manifiesto compara la cadena de la capacidad. Por
> ordinal, un valor insertado en medio de un enum convertiría Location en Motion en un manifiesto
> publicado: el build en verde, y la aplicación pidiendo el permiso equivocado.

### El estado de la red no pregunta a nadie

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="AsksNobody" src="src/eQuantic.UI.Native.Generators" -->

`INetworkStatus` necesita un permiso en Android, que lo concede al instalar la app y no lo muestra a nadie. Por eso su
método no recibe ninguna razón:

```csharp
builder.Capabilities.UseNetworkStatus();   // sin razón: nadie llega a ver una
```

Sin la línea, Android rechaza la primera lectura del estado de la red. Un iPhone, un Mac y Windows no piden nada, y la
línea no cambia nada en ellos.

### Una capacidad espera a su API

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="NoApiUsesIt" src="src/eQuantic.UI.Native.Generators" -->

Una capacidad solo se declara cuando una API del SDK la usa. `Microphone`, `PhotoLibraryAdd`, `Contacts` y
`Notifications` todavía no tienen ninguna, así que `builder.Capabilities.Use(DeviceCapability.Contacts, …)` hace
fallar el build con [`EQ3008`](Diagnostics-es), que nombra la capacidad: App Review y Google Play rechazan una app que
pide un permiso que no usa. Cada una vuelve con su API.

Una app cuyo propio código de plataforma usa una de ellas declara el permiso de cada plataforma: la frase de Apple con
`builder.Bundle.Key("NSMicrophoneUsageDescription", "…")`, y el de Android con el atributo de .NET
for Android, `[assembly: Android.App.UsesPermission(Android.Manifest.Permission.RecordAudio)]`.

## Qué shell responde

Un componente nunca pregunta en qué destino está. Quien elige destinos necesita saber igualmente qué
entrega cada uno, así que esta es la respuesta por contrato, para los shells nativos:

<!-- eq:shell-realizations -->
| Contrato | macOS | iOS | Android | Windows |
|---|---|---|---|---|
| `IPhotoLibrary` | ✓ | ✓ | ✓ | ✓ |
| `ICamera` | ✓ | ✓ | ✓ | no disponible |
| `ILocation` | ✓ | ✓ | ✓ | no disponible |
| `IBiometrics` | ✓ | ✓ | ✓ | no disponible |
| `IMotionSensor` | ✓ | ✓ | ✓ | no disponible |
| `INetworkStatus` | ✓ | ✓ | ✓ | ✓ |
| `ITextClipboard` | ✓ | ✓ | ✓ | ✓ |
| `IAppStorage` | ✓ | ✓ | ✓ | ✓ |
| `ISecretStore` | ✓ | ✓ | ✓ | ✓ |
| `IDeepLinks` | ✓ | ✓ | ✓ | ✓ |
| `IAppLifecycle` | ✓ | ✓ | ✓ | ✓ |
| `IFileDialogs` | ✓ | `null` | `null` | ✓ |
| `IFileSaver` | ✓ | `null` | `null` | ✓ |
| `IFilePicker` | `null` | `null` | `null` | ✓ |
| `IWorkspace` | ✓ | `null` | `null` | ✓ |
| `IUrlLauncher` | ✓ | ✓ | ✓ | ✓ |
| `IPasskeys` | `null` | `null` | `null` | ✓ |
| `IMaps` | ✓ | ✓ | ✓ | ✓ |

- **✓**: el shell tiene una realización. Si ESTA máquina tiene el hardware sigue siendo la respuesta
  propia del contrato: `IMotionSensor.IsAvailable` es `false` en un Mac, que tiene la API y ningún
  sensor.
- **no disponible**: el shell registra un objeto con un `IsAvailable` que siempre es `false`, así
  que una página escrita para un teléfono igualmente se construye ahí y muestra su rama "no en este
  dispositivo".
- **`null`**: el shell no registra nada, y el servicio se resuelve a `null`. `IFileDialogs` e
  `IWorkspace` son contratos de escritorio, y esta es su respuesta en un teléfono.

`IPasskeys` no tiene fila: ningún shell nativo lo realiza todavía, así que se resuelve a `null` en
cada uno hasta [#1018](https://github.com/eQuantic/equantic-ui/issues/1018),
[#1019](https://github.com/eQuantic/equantic-ui/issues/1019) y
[#1020](https://github.com/eQuantic/equantic-ui/issues/1020). Y `IFileSaver` es `null` en los teléfonos hasta que [#782](https://github.com/eQuantic/equantic-ui/issues/782) realice su selector de exportación.

El navegador es [la siguiente sección](#la-web).

### La cámara en un teléfono

`ICamera` responde en Android como lo hace en iOS (*Desde 0.2.0-preview.62*).

```csharp
public sealed class ScanPage(ICamera? camera) : StatefulComponent
{
    private ICameraSession? _session;

    private async void StartAsync()
    {
        if (camera is null) return;
        var session = await camera.StartPreviewAsync();   // pregunta mientras el sistema aún lo hace, null si se rechaza
        SetState(() => _session = session);
    }

    public override VisualNode Build(ComponentContext context) =>
        CameraPreview(_session, 320, 320, cornerRadius: new CornerRadii(24), label: "Scanner");
}
```

- **El permiso está dentro de `StartPreviewAsync`.** Muestra el aviso del sistema siempre que el
  sistema todavía muestre uno, y responde `null` cuando la persona lo rechaza. `Permission` lee
  `Denied` solo cuando volver a preguntar no mostraría nada, que es lo que la palabra significa en
  cada destino: en iOS eso es el primer rechazo, y en Android 11 y posteriores es el segundo, así
  que después de un rechazo ahí todavía lee `NotDetermined` y una segunda pregunta muestra el aviso.
  Android por sí mismo solo dice "concedido" o "no": el shell recuerda la última respuesta, que es
  lo que distingue un permiso nunca pedido de uno rechazado para siempre.
- **Los frames llegan como píxeles**, derechos para la forma en que se sostiene el dispositivo. La
  vista previa es un nodo corriente: recorta, toma un radio de esquina y queda debajo de lo que se
  dibuje encima.
- **`Capture()`** devuelve el frame en pantalla como una foto fija codificada (`image/jpeg` en
  Android).
- **La cámara se cierra cuando la aplicación sale de la pantalla** y se abre otra vez cuando vuelve,
  en la misma sesión. Una aplicación que solo está en pausa y sigue a la vista, junto a otra ventana
  o debajo de un aviso del sistema, conserva su vista previa.

## La web

El navegador realiza lo que honestamente puede (fotos y [archivos](#elegir-archivos) a través de un input de archivo, cámara,
ubicación y red a través de sus API web, una [passkey](#passkeys) a través de Web Authentication en
un contexto seguro) y registra el resto como **no disponible en lugar de
ausente**, así que una página que toma una capacidad igualmente recibe un objeto y muestra su
alternativa en lugar de fallar al construirse.

Una página toma lo que necesita por su constructor en cada destino:

```csharp
public sealed class ProfilePage(IPhotoLibrary photos) : StatefulComponent
{
    public override VisualNode Build(ComponentContext context) =>
        photos.IsAvailable ? Button(child: "Choose a picture", onPressed: Pick) : Text("No library here");
}
```

De forma nativa lo resuelve `ActivatorUtilities`. En el navegador el constructor transpilado lo
resuelve él mismo, por el NOMBRE de la interfaz: un tipo de C# no existe ahí en tiempo de ejecución,
pero `IPhotoLibrary` como cadena sí, y los dos lados coinciden en ella.

Sea cual sea la forma de constructor que lo declare: una sección escrita con un constructor
primario, `PairLoop(IClock clock)`, resuelve su reloj como una escrita por extenso.

Tampoco lo pasa nadie. La dependencia sale del constructor emitido, así que también sale del SITIO
DE LLAMADA y de la factory generada: `Quark(mood, size)` es la firma entera que ve quien llama, y
`new Quark(clock, mood, size)` en C# suelta el reloj al salir en lugar de desplazar un lugar cada
argumento que le sigue. La regla se le pregunta al modelo, no se adivina por un nombre: un parámetro
de constructor con un tipo que es una INTERFAZ es una dependencia, todo lo demás son datos que pasa
quien llama. Un componente toma lo que dibuja (una etiqueta, una variante, un callback) y nada de
eso es nunca una interfaz. (`IReadOnlyList<T>` e `IEnumerable<T>` son datos, explícitamente.)

### Una interfaz que es un valor

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class NotAServiceAttribute" src="src/eQuantic.UI.Primitives" -->

Un componente también recibe valores escritos contra una interfaz: la regla por la que pasan las ediciones de un
campo, la forma en que una fila dibuja su marca. Solo la interfaz puede decir que lo es, y lo dice, con
`[NotAService]`:

```csharp
[NotAService]
public interface IRowMark
{
    VisualNode Draw(string name);
}

public sealed class PersonRow(string name, IRowMark mark) : StatelessComponent
{
    public override VisualNode Build(ComponentContext context) => Row(gap: Space.S2, children: [mark.Draw(name), Text(name)]);
}
```

`PersonRow(name, new Initials())` lo entrega, en C#, en la factory y en el navegador. Las interfaces del SDK que un
componente recibe así, `ITextInputFormatter` entre ellas, ya llevan la marca. Una que extiende una interfaz marcada
lo dice de nuevo por sí misma.

Una página la construye el contenedor, así que le entrega el `IRowMark` que la app registra, como le entrega un
servicio. Un componente que dibuja la página le pasa uno propio.

### Una clase tuya para una capacidad

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class CapabilityRegistrations" src="src/eQuantic.UI.Compiler" -->

La clase que registras para una interfaz del SDK responde por ella en todas partes: en el servidor, en Photon y en el navegador.

```csharp
builder.Services.AddSingleton<IAnalytics, LoggedAnalytics>();

public sealed class LoggedAnalytics : IAnalytics
{
    public void Track(string eventName, Dictionary<string, object?>? data = null) => Console.WriteLine(eventName);
}
```

Una página que recibe `IAnalytics` obtiene `LoggedAnalytics`, y también un componente de la biblioteca que pide una capacidad por su
cuenta: `CookieConsent` lee el `IConsent` que registras, `FileUpload` el `IFilePicker` y el `IUploads`, `Markdown` el
`ITextClipboard`. El tiempo de vida es el que escribes, y el orden respecto a `AddUI()` no importa con `AddSingleton`, `AddScoped` o
`AddTransient`.

**Una respuesta solo para el servidor** es una clase marcada con `[ServerOnly]`. El navegador responde entonces con su propia clase,
como si no hubieras registrado nada:

```csharp
[ServerOnly]
public sealed class SessionStorage(IHttpContextAccessor requests) : IAppStorage { … }
```

Una clase sin la marca pasa al navegador, así que una que lee un archivo o recibe la petición hace fallar el build, y el mensaje
nombra la marca. Lo mismo ocurre con un registro cuya clase el build no puede saber,
[`EQ2116`](Diagnostics-es#eq2116-un-servicio-propio-de-la-app-en-el-navegador): dos clases para una capacidad, también la de un paquete junto a una tuya, o una clase
entregada por una factory o una instancia. Registra la propia clase.

Lo que el build lee es `AddSingleton`, `AddScoped`, `AddTransient` y sus formas `TryAdd`, en tus fuentes. Un `TryAdd` cuenta donde el
build puede saber que corre antes de `AddUI()`, y una factory que solo dice la interfaz deja respondiendo la clase del navegador.

## Un componente en medio de un árbol

*Desde **0.2.0-preview.18***  <!-- eq:since 0.2.0-preview.18 symbol="class CapabilityScope" -->

```csharp
public sealed class CopyButton : StatelessComponent
{
    public override VisualNode Build(ComponentContext context) =>
        context.GetService<ITextClipboard>() is { } clipboard
            ? IconButton(Icons.Copy, "Copy", onPressed: () => clipboard.Write(_code))
            : new Box();   // aquí no hay portapapeles, así que no dibujar nada en lugar de un botón muerto
}
```

La inyección por constructor sigue siendo la mejor respuesta donde encaja: explícita, testeable,
legible en la firma. Pero solo llega hasta la PÁGINA. Sin esto, a todo lo de abajo hay que pasarle
lo mismo a mano: una tarjeta con un botón Copiar necesita un `ITextClipboard`, así que el artículo
de encima carga con uno que nunca usa, y la sección de encima de ese también. Un componente que gana
una necesidad fuerza una edición en cada ancestro entre él y la página.

`context.GetService<T>()` responde null cuando el destino no tiene la capacidad, que es la respuesta
que quien llama a cualquier capacidad tiene que manejar de todos modos.

DESDE dónde se resuelve es asunto del host: el SSR usa el contenedor de la PETICIÓN (así que un
registro con ámbito funciona y los registros propios de una página ganan), el navegador usa el suyo,
que una página solo descarga cuando pide uno, y una aplicación Photon usa el del shell. El
componente hace la misma pregunta en todas partes.

## Donde no hay contexto

*Desde **0.2.0-preview.33***  <!-- eq:since 0.2.0-preview.33 symbol="protected T? GetService<T>()" src="src/eQuantic.UI.Primitives/Nodes/UiComponent.cs" -->

```csharp
public sealed class PairLoop : StatefulComponent
{
    private IDisposable? _tick;

    protected override void OnMount() =>
        _tick = GetService<IClock>()?.Every(Beat, () => SetState(() => _step++));

    protected override void OnUnmount() => _tick?.Dispose();
}
```

`OnMount` es donde corresponde una suscripción. Se ejecuta una vez, en la instancia que el
reconciliador conserva, y hace pareja con `OnUnmount`, que es lo que impide que una página de la que
se navegó fuera siga haciendo tick para siempre. No recibe ningún `ComponentContext`, y por eso el
componente tiene un accesor propio, y la suscripción queda fuera de `Build`, el único método que el
framework llama repetidamente.

El accesor del componente responde exactamente lo que responde `context.GetService<T>()`, desde
cualquier parte del componente: un hook de ciclo de vida, un manejador de eventos, el propio
`Build`.

## Qué hace una capacidad que falta

*Desde **0.2.0-preview.33***  <!-- eq:since 0.2.0-preview.33 symbol="public static T Require<T>" src="src/eQuantic.UI.Primitives/Nodes/CapabilityScope.cs" -->

El C# ya lo dice, así que el framework lo lee en lugar de volver a preguntar:

| Escrito | En un destino que la tiene | En un destino que no |
|---|---|---|
| `IClock clock` | la capacidad | un error que nombra la capacidad y el componente |
| `IClock? clock` | la capacidad | `null`, para que el componente lo maneje |

Un parámetro no anulable es el componente prometiendo que no puede funcionar sin él, así que un
`null` que se le entrega falla más tarde, dentro de código que nunca menciona capacidades, en el
único destino donde la pantalla está rota. El mensaje nombra qué capacidad, qué componente y las dos
salidas: registrarla en el host o declarar el parámetro como anulable. Los dos destinos lo dicen, o
el navegador sería el indulgente y el error existiría solo ahí.

Un archivo con nullable desactivado no da señal en ningún sentido, así que una capacidad que falta
allí es `null`, para que el componente la maneje.

## Entregar una en una prueba

*Desde **0.2.0-preview.33***  <!-- eq:since 0.2.0-preview.33 symbol="public static IDisposable With<T>" src="src/eQuantic.UI.Primitives/Nodes/CapabilityScope.cs" -->

```csharp
using var _ = CapabilityScope.With<IClock>(fake);

var owner = new ComponentBoundary().Owner();
owner.Build(new PairLoop(), new ComponentContext(theme), WindowSizeClass.Compact, rebuildAll: true);
owner.EndFrame();
```

Una capacidad, por encima de lo que ya esté en vigor, devuelta a su sitio al liberar. El anidamiento
compone. La sección se monta cuando termina el fotograma que la construyó, así que su `OnMount` pide el
reloj dentro del ámbito (*Desde 0.2.0-preview.64*), y una prueba nunca llama a `NotifyMounted`:
solo lo llama el dueño del árbol. El dueño viene de `new ComponentBoundary().Owner()` (*Desde 0.2.0-preview.68*), que le entrega la frontera de errores por la que construye todo destino, así que un build que lanza queda contenido y reportado como en la app.

## Renderizar en el servidor

*Desde **0.2.0-preview.13***  <!-- eq:since 0.2.0-preview.13 symbol="class AbsentCapabilities" -->

La misma página tiene que ser **renderizable en el servidor**, y el servidor no tiene cámara. Cada
capacidad se resuelve ahí a una realización AUSENTE: se reporta como no disponible y no devuelve
nada.

Sin ella la página no se podría construir en absoluto: ningún constructor que el contenedor pudiera
satisfacer, y la petición terminaría en un 500. La única página que hace algo sería la única página
que un crawler nunca ve, y quien visita esperaría al JavaScript solo para que le dijeran que la
página existe.

Ausente, a propósito, y no simulada. No hay cámara en un centro de datos y el `localStorage` de
quien visita está en la máquina de quien visita, así que un fake del lado del servidor sería peor
que el fallo: la página renderizaría una cosa, el navegador hidrataría otra, y la diferencia se le
achacaría al reconciliador. La página toma la rama de disponibilidad que ya tiene que tener, y la
capacidad real del arranque del cliente reemplaza la alternativa en el primer render del cliente.

Eso vale para todo lo que la página decide a partir de la respuesta, atributos y texto incluidos. Un
botón escrito `Disabled = saver is not { IsAvailable: true }` llega del servidor deshabilitado, y la
hidratación conserva el elemento que escribió el servidor mientras le da los atributos y el texto
del navegador: en cuanto la página corre donde se puede guardar un archivo, el botón queda
habilitado, sin esperar un segundo render.

`INetworkStatus` es la excepción, y la excepción es la clave: reportar sin conexión incrustaría el
banner de sin conexión en el marcado que ve cada crawler y cada primer pintado, para visitantes que
acaban de demostrar que están en línea al traer la página. Responde en línea.

`IFileSaver` es la excepción en el otro sentido: su saver ausente reporta `IsAvailable` como `false`
y LANZA cuando se le llama, con el motivo. Un selector que no elige nada se dibuja como "nada elegido
todavía", lo cual es cierto; un guardado que no hiciera nada le diría a la página que la persona tiene
un archivo que nunca recibió. Una página que recibe uno igual se renderiza, ya que solo falla la
llamada, y una llamada pertenece a un handler de pulsación, que corre en el navegador.

> Registrada con `TryAdd`, así que una aplicación con una respuesta genuina del lado del servidor
> (un almacenamiento respaldado por la sesión del usuario) registra la suya, marcada con `[ServerOnly]`, y gana.
