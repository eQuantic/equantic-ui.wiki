# Photon: el motor nativo de GPU

> 🌐 Esta página en: [English](Photon) · [Português](Photon-pt-BR) · **Español** · [Français](Photon-fr) · [Deutsch](Photon-de)

**Photon** ejecuta una app de eQuantic.UI en una ventana nativa. Los componentes son los que la web
dibuja, y Photon los dibuja píxel a píxel en la GPU (Metal en macOS e iOS, Vulkan en Android y
Windows), sin WebView y sin Skia.

```bash
dotnet new equantic-native -n Notes
cd Notes
dotnet run
```

`dotnet run` abre una ventana en esta máquina. La app de la plantilla son dos archivos:
`Program.cs` declara la app, y `AppShell` es su raíz, el mismo tipo de componente del que está hecha
una página web.

```csharp
public partial class Program
{
    public static PhotonApplication CreateApp(string[] args)
    {
        var builder = PhotonApplication.CreateBuilder(args);
        builder.UseTheme(PhotonTheme.Instance);
        builder.Configure(photon =>
        {
            photon.Title = "Notes";
            photon.Width = 900;
            photon.Height = 620;
        });
        return builder.Build().UseRoot<AppShell>();
    }
}

public sealed class AppShell : StatefulComponent
{
    private int _count;

    public override VisualNode Build(ComponentContext context) =>
        Box(new BoxStyle { Width = SizeValue.Fill, Height = SizeValue.Fill, Background = context.Theme.Background },
            Column(gap: Space.S4, main: MainAlign.Center, cross: CrossAlign.Center, children:
            [
                Text("Notes", TypeRole.Heading),
                Text($"Pressed {_count} times"),
                Button("Count up", onPressed: () => SetState(() => _count++)),
            ]));
}
```

Bajo `dotnet watch run`, una edición de `Build` redibuja la ventana con su estado intacto
([Recarga en caliente](#recarga-en-caliente-dotnet-watch-run-y-la-app-sigue)).

El resto de la página es lo propio de una app nativa: [la ventana, y el atrás y el teclado de un
teléfono](#los-shells-photon-en-una-ventana-de-verdad), [correr en un simulador](#correr-en-un-simulador-o-emulador-hoy),
[dibujar tus propios píxeles](#dibujar-tus-propios-píxeles-canvas), [el movimiento](#movimiento-que-significa-lo-que-dice),
[entregar una app de macOS](#entregar-una-app-de-macos-el-bundle-app) y
[lo que oye un lector de pantalla](#accesibilidad-el-árbol-de-semántica). Cómo dibuja el motor, desde
su arquitectura hasta sus shaders y los números con los que se le mide, está en
[Detalles internos del motor Photon](PhotonInternals-es).

## La pista nativa es experimental en 1.0

1.0 promete la pista web: una app escrita contra ella sigue compilando y sigue respondiendo lo mismo a
lo largo de la línea 1.x. La pista nativa todavía no está prometida (*Desde 0.2.0-preview.64*). Sus
ensamblados, todo `eQuantic.UI.Native.*`, llevan el `[Experimental("EQX0001")]` de .NET, y su API
puede cambiar en una versión menor.

Una app construida con `eQuantic.UI.Sdk.Native` no escribe nada para eso. Elegir el SDK nativo es
elegir la pista, así que el SDK suprime EQX0001, y una publicación lo dice una vez. Un proyecto que no
es una app Photon y usa un ensamblado nativo rompe su compilación con EQX0001 hasta que diga, en su
propio proyecto, que lo quiere:

```xml
<NoWarn>$(NoWarn);EQX0001</NoWarn>
```

Los componentes que una app Photon coloca son los del contrato, los mismos que la web dibuja. Lo que
la promesa todavía no cubre es cómo la pista nativa los dibuja, y la API propia de la pista.

## Los shells: Photon en una ventana de verdad

**macOS** (`eQuantic.UI.Native.Shell.MacOS`): una NSWindow que hospeda una CAMetalLayer, **cero paquetes de terceros**, solo enlaces tipados y delgados de AppKit por `objc_msgSend`. El backend de Metal codifica cada fotograma directo en el drawable de la capa (caché de pipeline por formato de píxel, BGRA8Unorm para ventanas); `PhotonHost.RenderScale` rasteriza a `backingScaleFactor` mientras la maquetación y la entrada se quedan en dp (retina). Los eventos de ratón, scroll y teclado del SO se enrutan a la cadena de entrada ordinaria, así que los visuales de presión, los diffs de hover y los menús anclados se comportan exactamente como en las pruebas. Texto San Francisco de verdad e iconos de paquete de verdad se renderizan en pantalla. Dos modos sin cabeza no necesitan ventana en absoluto: `--Eq:Photon:MaxFrames 120` presenta esa cantidad de fotogramas y sale, y **`--Eq:Photon:ScreenshotPath out.png`** (con `--Eq:Photon:Mode Dark` para la otra paleta) renderiza UN fotograma asentado por el backend de referencia con las mismas métricas de CoreText. Ese es el paso de captura de CI, y la manera de comprobar una pasada de fidelidad contra una entrega de diseño. Llamar a `Run()` fuera del hilo principal lo dice en términos de .NET en vez de morir dentro de AppKit. Redimensiona la ventana libremente: el host adopta el viewport con todo el estado intacto.

**Ninguno de los dos modos sin cabeza te dice que la app funcionó, y vale entenderlo antes de
construir una comprobación sobre uno.** Un componente que lanza está CONTENIDO: su subárbol se
reemplaza por una pequeña superficie roja y la app sigue, que es lo que una app entregada debería
hacer. Toda señal automática se pone del lado de la contención: los fotogramas se presentan, el código
de salida es cero, y la cuenta de accesibilidad SUBE, porque la superficie de contención tiene texto
propio.

Así que el resumen de fotograma nombra lo que quedó contenido:

    [photon] frames presented: 6 — CONTAINED: TitleBar

Nombres, no una cuenta: un componente que lanza lanza en cada fotograma, así que una cuenta reporta la
tasa de fotogramas y sepulta el único dato que vale tener. Se imprime en los dos modos sin cabeza, y
`--Eq:Photon:StrictRender true` hace que el proceso salga con código distinto de cero mientras algo esté
contenido: apagado por defecto, porque la contención es lo correcto en una app entregada y un código
de salida no es donde un usuario se entera de ello, y encendido para una autoprueba o una barrera de
CI, donde lo contrario es verdad.

**iOS** (`eQuantic.UI.Native.Shell.iOS`): `PhotonApp.Run` es el punto de entrada; el mismo motor presenta por Metal.

La app corre bajo el ciclo de vida de escenas, sin el cual una app construida con el SDK de iOS 27 no
puede lanzar, y en Xcode 27 toda app se construye con ese SDK, cualquiera que sea el pack de .NET que
resuelva. El SDK declara el manifiesto de escenas en el Info.plist de la app y el
`PhotonSceneDelegate` del shell es dueño de la ventana, así que la app no escribe ningún delegado ni
clave de plist. La pantalla vive para el proceso en vez de para la escena: cuando el sistema
desconecta una escena en segundo plano y conecta una nueva, la app vuelve en la página en la que
estaba, con su estado. En segundo plano el shell no dibuja nada, y el primer fotograma de vuelta es
nuevo.

**Android** (`eQuantic.UI.Native.Shell.Android`): la app provee `CreateApp` (sin `Main`); la presentación va por **Vulkan** (el backend de Referencia es la reserva).

El host vive con la ACTIVIDAD, no con su superficie. Android destruye la superficie cada vez que la
app deja la pantalla (Inicio, otra app delante, la pantalla apagándose), y el shell entonces libera
solo lo que le presentaba: la swapchain, la ventana, el backend. La app vuelve en la pantalla en la
que estaba, con su estado. Una rotación, un cambio de modo oscuro, un teclado conectado o un cambio de
densidad tampoco recrean la actividad: el lanzador generado las declara como suyas, y el host sigue el
nuevo tamaño, paleta y escala. La swapchain se reconstruye al nuevo tamaño de la ventana y declara sus
imágenes derechas, así que el compositor las gira al panel: un teléfono girado con la app delante
muestra la misma pantalla, dibujada del lado correcto y llenando la ventana.

### El atrás del sistema

El atrás de la plataforma cierra lo que está abierto. Toda capa que se descarta ya enlaza Escape (un
`Dialog` descartable, un `BottomSheet`, un `Drawer`, un menú o selector abierto, el detalle compacto de
un `ListDetail`). `PhotonHost.Back()` corre ese enlace, y `PhotonHost.CanGoBack` dice si hay uno. Un
campo dentro de una capa se va con ella. Una edición en curso no toma atrás, y tampoco un anillo de
foco solo, como un `TextField` enfocado no tiene atrás en Flutter: en un teléfono el teclado ya gastó
el primer atrás bajando, conservando el caret, y un atrás que entonces solo quitara el caret o un
anillo se leería como una presión tragada.

A una app que declara atrás predictivo se le pregunta ANTES de que el gesto termine: el sistema dibuja
la pantalla de inicio bajo el dedo cuando la app no se ha registrado para el atrás. Así que el shell
se registra solo mientras `CanGoBack` es verdadero, releyéndolo después de cada fotograma; con nada
abierto, el atrás es del sistema y deja la app, como en toda app de Android. La actividad del lanzador
generado declara el atrás predictivo, así que la app no escribe nada para eso, y Android 14 y
posteriores leen esa declaración. Android 12 y anteriores entregan la TECLA de atrás en su lugar, y
también Android 13, que lee la declaración solo de la aplicación, donde .NET para Android no tiene
atributo para escribirla. El shell enruta la tecla al mismo `Back()`, así que una presión nunca se
maneja dos veces.

### El teclado del teléfono

Tocar un `TextEntry` (un `TextInput`, un `SearchField`), una superficie de código o una hoja en un
teléfono abre el teclado de la plataforma, y el fin de la edición lo cierra. La app no escribe nada
para eso: el campo que ya tiene es lo que el teclado edita.

El teclado de un teléfono edita un DOCUMENTO en vez de enviar teclas: lee el texto alrededor del caret,
reemplaza la palabra que autocorrigió, marca la palabra para la que está sugiriendo, toma un deslizado
o un dictado. Así que los shells entregan al host el estado nuevo entero del campo, un
`TextEditingValue` (el texto, la selección y la composición, los nombres de Flutter), por
`PhotonHost.UpdateEditingValue`, y la app oye el texto nuevo una vez, por `OnChanged`, como lo hace al
teclear. La palabra que se está componiendo está EN el valor y se dibuja subrayada, así que una
búsqueda filtra mientras la palabra se teclea. Una app que reescribe el valor (una máscara, un tope de
longitud) termina la composición, y al teclado se le dice. `TextInputSession` mantiene a los dos al
paso: después de cada fotograma dice si el teclado abre, empieza de nuevo en otro campo, cierra, o
toma un valor que la app cambió, y nunca devuelve al teclado una edición que el teclado hizo. Una
superficie de código y una hoja se guardan su texto y toman las teclas y el texto comiteado del
teclado, como en un escritorio, así que el código nunca se autocorrige.

El área del teclado es `PhotonHost.ViewInsets`, el `MediaQuery.viewInsets` de Flutter. El árbol se
maqueta por encima de ella, el área segura que cubre cuenta una vez, y un fotograma maquetado más
corto que el último (el teclado subiendo, una rotación, una pantalla partida) desplaza el campo en
edición hacia lo que queda. Donde nada se desplaza (un formulario que no cabe en lo que el teclado
deja, un teléfono de lado), la pantalla se levanta hasta que el campo se ve, como hace Android para una
ventana sin nada que desplazar, y baja de vuelta con el teclado. Un campo dentro de un `ScrollView` es
de la vista de scroll traerlo a la vista, y uno que la persona desplaza bajo el teclado se queda ahí,
como en Flutter. Pon un formulario en un `ScrollView` cuando su parte de arriba tenga que seguir
alcanzable mientras un campo se edita.

La tecla de acción del teclado en una sola línea (Listo) envía el campo, como hace Enter, y luego
guarda el teclado con la edición.

- **Android**: la vista de superficie responde al teclado con una conexión de entrada sobre un espejo
  del campo, descrito para él: un campo que esconde lo que se teclea no se aprende ni se sugiere, una
  sola línea termina con la tecla Listo del teclado, y una superficie de código o una hoja no son un
  documento. El primer atrás esconde el teclado y el campo conserva su caret, y un toque en él trae el
  teclado de vuelta. El atrás con el teclado abajo cierra una capa abierta o deja la app, como lo hace
  desde un campo nativo ([El atrás del sistema](#el-atrás-del-sistema)).
- **iOS**: una vista de texto invisible en el caret toma el teclado, así que UIKit corre
  autocorrección, sugerencias, dictado y composición contra ella como lo hace para sus propios campos,
  y la barra de candidatos aparece en el campo.
- Un teclado físico conectado a un teléfono o una tableta llega al host como en un escritorio:
  flechas, Tab, Escape y los atajos de la app, y el acento de una tecla muerta se combina con la letra
  siguiente (´ y luego a es á), lo cual Android deja al editor y el shell hace. Su copiar, cortar y
  pegar pasan por el portapapeles del sistema, el mismo `ITextClipboard` que pide el botón Copiar
  propio de una página ([Capacidades](Capabilities-es)).

## Recarga en caliente: `dotnet watch run`, y la app sigue

Ejecuta cualquier app Photon bajo `dotnet watch run`, edita un cuerpo de `Build`, guarda, y la ventana
se redibuja con el código nuevo y TODO el estado intacto, dentro de un tick. Ningún comando de SDK,
ninguna configuración: la plomería se entrega en `eQuantic.UI.Native.Components` y todo host se apunta
en su construcción.

La arquitectura tiene forma de recarga en caliente por construcción:

- una recarga en caliente reconstruye todos los componentes en el próximo fotograma, así que un
  cuerpo de `Build` parcheado simplemente toma efecto ahí;
- el estado del componente vive en la instancia que conserva su posición, no en los objetos que una
  edición reemplaza, así que nada hay que migrar. Tres clics de estado de contador sobreviven a una recarga
  porque nada los tocó.

`PhotonHotReload` (el `[MetadataUpdateHandler]`) provee la pieza que falta, el próximo fotograma
mismo, porque una ventana inactiva no presenta nada y una actualización de metadatos llega sin ningún
evento de entrada adjunto. Hace exactamente dos cosas:

1. despierta a todo host vivo por un bool que los bucles de render ya consultan (macOS dentro de 50ms,
   los teléfonos en su próximo vsync), y
2. incrementa una GENERACIÓN que el host compara **en su propio hilo de render** para soltar las cachés
   de contenido una vez (rasters de texto, iconos, imágenes). Las claves son el contenido, así que la
   mayoría de ediciones no las alcanzaría, pero un rasterizador parcheado o un trazado de icono editado
   es exactamente la edición que una persona hace mientras afina visuales. Nada se muta desde el hilo
   del manejador.

Las ediciones groseras (tipos nuevos, firmas cambiadas) son del runtime rechazarlas. `dotnet watch`
responde a esas con un reinicio, lo cual es correcto y no necesita nada del framework.

Una app que publica recortada (trimming) o compilada de antemano (AOT) conserva esto: una edición
llega a una app en ejecución por el startup hook de .NET, que el recorte apaga, y el SDK lo deja
encendido en la compilación de Debug que ejecuta `dotnet watch`, mientras una publicación sale
recortada como siempre. Cada edición dice en la consola de la app cuánto tardó en llegar a la ventana:
`[eQuantic.HotReload] drew the edit 12ms after it was applied`.

Móvil: el mismo registro sirve a los hosts de iOS y Android (sus ticks de vsync consultan el mismo
bool), así que la recarga en caliente funciona en el SIMULADOR. Un dispositivo físico necesita que
`dotnet watch` alcance el proceso, que es una pregunta de canal de despliegue, no de framework.

### Correr en un simulador o emulador hoy

Solo el bucle de escritorio es un comando hoy (`dotnet run`, `dotnet watch run`); los teléfonos son una
receta a mano. Lo que funciona, y las trampas que conviene conocer:

- **La comprobación de versión de Xcode está apagada por defecto.** .NET para iOS rechaza la
  compilación (E0191) salvo que el `MAJOR.MINOR` del Xcode instalado iguale al que su pack de SDK
  recomienda, una comparación de versiones, no una comprobación de capacidad. Instalar el Xcode
  «correcto» tampoco lo resuelve: CUÁL pack resuelve lo decide el manifiesto de workload, no el Xcode
  que tienes, así que una máquina que lleva Xcode 27.0 y los packs 26.0, 26.5 y 27.0 igual resuelve
  26.5 y se le dice que busque Xcode 26.6. El SDK pone `ValidateXcodeVersion=false` para el target
  framework de iOS, y solo cuando tú no lo has hecho: pon
  `<ValidateXcodeVersion>true</ValidateXcodeVersion>` en tu csproj para recuperar la comparación. Una
  cadena de herramientas que genuinamente no puede compilar igual falla, con el error de lo que falló.
- **Simulador de iOS**: `xcrun simctl boot <udid>`, luego
  `dotnet build -f net10.0-ios -r iossimulator-arm64 -c Release` (una compilación en Debug instala un
  `.app` sin ensamblados y se cae al lanzar), `xcrun simctl install booted <path>.app`,
  `xcrun simctl launch booted <bundle id>`. `Console.WriteLine` va a NINGUNA PARTE en iOS: lee el
  registro unificado (`xcrun simctl spawn booted log show --last 45s --predicate 'processImagePath
  CONTAINS "<App>"'`). Los argumentos de lanzamiento nunca llegan a `Main`; la configuración viaja como
  entorno (`SIMCTL_CHILD_Eq__Photon__MaxFrames=90 xcrun simctl launch …`). Una caída de «AOT module … out
  of date» después de recompilar un shell significa `obj/` y `bin/` rancios para el TFM de iOS:
  bórralos.
- **Emulador de Android**: arráncalo con **`-gpu host`**: con `swiftshader_indirect` no hay Vulkan,
  Photon cae al backend de Referencia por software, el hilo de UI se clava al 100% y toda consulta de
  accesibilidad expira. Compila `-c Debug -p:EmbedAssembliesIntoApk=true` (si no el APK no lleva
  ensamblados), luego `adb install -r` y `adb shell am start`. La configuración viaja por un archivo
  `@(AndroidEnvironment)` (`Eq__Photon__MaxFrames=90`); `setprop debug.mono.env` no. Lo que el teclado en
  pantalla y el shell se dicen se registra después de
  `adb shell setprop log.tag.PhotonInput DEBUG`, desde la siguiente edición en adelante
  (`adb logcat -s PhotonInput`). Un campo que esconde lo que se teclea muestra solo cuán largo es su
  texto.

## Dibujar tus propios píxeles: `Canvas`

*Desde **0.2.0-preview.46***  <!-- eq:since 0.2.0-preview.46 symbol="class Canvas" src="src/eQuantic.UI.Primitives" -->

Todo lo demás en el vocabulario se compone de nodos, lo cual es correcto para una interfaz de usuario y
equivocado para una visualización: un sunburst de un millón de archivos, un conjunto de burbujas
movido por física, un gráfico cuya geometría se recomputa desde datos que no paran. Esos son
ARITMÉTICA sobre una caja, y expresarlos como miles de nodos retenidos paga una pasada de
reconciliador para decir lo que un bucle podría decir directamente.

```csharp
Canvas(painter =>
{
    foreach (var slice in slices)
        painter.FillAnnularSector(cx, cy, slice.Inner, slice.Outer, slice.Start, slice.End, slice.Ink);
},
onPointerMove: p => Highlight(SliceAt(p.AngleFrom(cx, cy), p.DistanceFrom(cx, cy))),
label: "Disk usage by folder")
```

**El puntero llega en las coordenadas del CANVAS**, que es lo que hace que la prueba de impacto sea de
la app: polar para un sunburst, por partícula para una simulación. El motor entrega el punto y no
pretende saber qué se dibujó ahí. Una presión captura, así que un arrastre que deja la caja todavía
pertenece al lienzo; un lienzo sin manejadores no registra región alguna, así que en Photon el ornamento
puro nunca se traga la presión de debajo. En la web esa presión se queda en el dibujo, como en cualquier
imagen.

**El vocabulario del pintor es el del MOTOR**, rectángulos redondeados, círculos, sectores anulares,
trazos, y no hay trazados arbitrarios, porque Photon es un rasterizador de SDF y un motor de trazados
es una cerca de v2. Esa restricción es lo que compra un segundo destino gratis: las mismas llamadas se
vuelven SVG en línea en la web, así que una visualización se escribe una vez. La entrada degenerada no
dibuja nada por las reglas propias del motor (un radio externo no positivo, un ángulo final en el
inicio o antes, un radio interno que alcanza al externo), y los dos destinos se fijan contra esas
reglas en vez de uno contra el otro.

### Un arrastre en una pantalla táctil es del canvas

*Desde **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="? a canvas whose handlers follow a drag claims the finger, a rule rather than a symbol" -->

Un canvas cuyos handlers siguen un arrastre,
un `onPointerDown` y un `onPointerMove`, reclama el dedo en la web (`touch-action: none`), así que
un teléfono no desplaza la página bajo el arrastre ni cancela el flujo de punteros que siguen los
handlers. Uno que solo pasa el puntero por encima (el tooltip de un gráfico) o solo recibe una
pulsación deja el dedo a la página, así que un gráfico tan ancho como la pantalla nunca atrapa su
desplazamiento. Photon ya enruta el toque a la región del canvas.

### Una pulsación que termina sin soltarse se cancela

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="OnPointerCancel" src="src/eQuantic.UI.Primitives/Nodes/CanvasNode.cs" -->

Una pulsación que el canvas recibió puede terminar sin
soltarse: el sistema le quita el puntero, otra pulsación baja mientras la primera aún se sigue, o el navegador
convierte un toque en un desplazamiento, o, en la web, la pulsación pierde su captura, entre otros cuando el
elemento del canvas sale de la página. `onPointerCancel` se llama una vez, en lugar del soltar, y no le sigue
ningún soltar, así que un arrastre que el canvas dibuja (una selección, un trazo, un control deslizante propio) se
descarta en lugar de quedar abierto. Un canvas que solo escucha la cancelación recibe la pulsación, como uno que
escucha cualquier cosa.

```csharp
Canvas(painter => DrawSelection(painter, selection),
    onPointerDown: p => selection = Selection.From(p),
    onPointerMove: p => selection = selection?.To(p),
    onPointerUp: _ => Commit(selection),
    onPointerCancel: () => selection = null)
```

## Lo que una app Photon sigue del sistema

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="record SystemSettings" src="src/eQuantic.UI.Primitives" -->

Todo shell declara los cuatro ajustes de [`SystemSettings`](DesignSystem-es#los-ajustes-de-la-persona-modo-contraste-menos-movimiento-y-tamaño-del-texto) cuando la app arranca, y sigue cada uno que su plataforma anuncia mientras la app corre, sin reiniciar y sin perder estado. La app no escribe nada. Lo único que puede fijar es el modo (`PhotonOptions.Mode`), que el del sistema nunca reemplaza, y un modo al que la app cambió con `IThemeController` vale hasta que la app cambie otra vez: ni el cambio de modo del propio sistema ni el de cualquier otro ajuste lo retira, y `Apply(null)` vuelve a seguir el sistema. Un componente que muestra el modo lo lee como `context.AppMode` ([Un componente muestra el modo](DesignSystem-es#un-componente-muestra-el-modo)).

| | Modo | Contraste | Menos movimiento | Tamaño del texto |
|---|---|---|---|---|
| **iOS** | el trait de la pantalla | Aumentar contraste, un trait | Reducir movimiento, seguido por su notificación | Dynamic Type: el tamaño de Body al tamaño de la persona sobre el de Body por defecto |
| **Android** | el modo nocturno, un cambio de configuración que la activity maneja sola | el nivel de contraste, desde Android 14: `Medium` desde 1/3 y `More` desde 2/3 | «Quitar animaciones», leído del interruptor propio de los animadores | la escala de fuente, un cambio de configuración que la activity maneja sola |
| **Windows** | el ajuste claro u oscuro de las apps | la función de alto contraste | los efectos de animación del área de cliente desactivados | el ajuste de tamaño del texto |
| **macOS** | la apariencia efectiva de la ventana | Aumentar contraste | Reducir movimiento | 1, pues macOS no ofrece a una app ninguna lectura pública del tamaño de texto de la persona |

- **iOS** sigue el modo, el contraste y el tamaño del texto con un solo registro para los tres traits (el callback de cambio de trait por debajo de iOS 17).
- **Android** sigue el interruptor de los animadores con el listener de la escala de duración desde Android 13 y un observador del ajuste por debajo, y lee los cuatro de nuevo cada vez que la activity se reanuda. Un cambio del tamaño de fuente reconstruía la activity, y con ella la pantalla y el estado de la app, porque el launcher generado no lo manejaba; ahora maneja `FontScale` por sí mismo, así que la app se queda en la pestaña donde estaba.
- **Windows** lee los cuatro de nuevo cada vez que el sistema avisa de que cambió un ajuste o el tema, y la barra de título sigue el modo.
- **macOS** sigue el modo, el contraste y el menos movimiento mientras la ventana está abierta: AppKit avisa a la content view de la ventana de que su apariencia efectiva cambió, y el workspace notifica que sus opciones de visualización de accesibilidad cambiaron. La escala de tipo sigue en 1: macOS tiene un ajuste de tamaño de texto (Ajustes del Sistema > Accesibilidad > Pantalla > Tamaño del texto), que se aplica a las apps que ese panel enumera, todas de Apple, y a las superficies del propio sistema, y Apple no da a ninguna otra app una lectura pública de él ni un aviso de su cambio.
- **La web** le pregunta al navegador por `prefers-reduced-motion` una vez y sigue su evento de cambio ([Un componente pide menos movimiento](DesignSystem-es#un-componente-pide-menos-movimiento)).

Todo rol de texto crece como declara su tema ([Cómo crece un rol](DesignSystem-es#cómo-crece-un-rol-con-el-tamaño-de-texto-de-la-persona)), así que un rol con techo nunca lo supera. Un componente lee el ajuste que necesita como `context.ReducedMotion` y `context.TypeScale`.

### La función con la que la plataforma dimensiona el texto

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="record TypeScale" src="src/eQuantic.UI.Primitives" -->

El tamaño de texto que un shell entrega a su host es un `TypeScale`: el factor, y el tamaño que la propia plataforma da a un texto de un tamaño dado (`SizeOf`). Un estilo que crece por `TypeScaling.Platform` se pone en esa respuesta, así que vale la curva de la propia plataforma.

| Shell | Factor | El tamaño de un texto |
|---|---|---|
| **iOS** | el tamaño de Body con los traits de la pantalla entre el de Body al tamaño por defecto | aquello a lo que `UIFontMetrics.default` escala el tamaño |
| **Android** | el font scale de la configuración | lo que `TypedValue.applyDimension` responde para esa cantidad de píxeles escalados |
| **Windows** | el ajuste de tamaño de texto | el tamaño por el factor |
| **macOS** | 1 | el propio tamaño |

Android 14 dejó de escalar el texto por un solo número: con un font scale de 1,3 un texto de 14dp queda en 18,8 y uno de 45dp se queda en 45. Por debajo de Android 14 la respuesta es el tamaño por la escala. Un cambio del tamaño de texto llega al siguiente frame como un nuevo `TypeScale`, sin reiniciar. Un shell construido a mano declara `TypeScale.Proportional(factor)` o `TypeScale.OfPlatform(factor, size)`, guardando `size` en un campo para que dos lecturas con el mismo tamaño de texto sean iguales.

## Movimiento que significa lo que dice

*Desde **0.2.0-preview.46***  <!-- eq:since 0.2.0-preview.46 symbol="static class CurveEvaluator" src="src/eQuantic.UI.Primitives" -->

Un `BoxStyle.Transition` se desliza en Photon como lo hace en la web. Los colores, la opacidad, los
componentes de la transformación, la sombra de elevación y un tamaño fijo todos interpolan bajo la
especificación propia de la caja, su duración, su retraso, su curva, y un canal que el autor dejó
fuera de `Channels` salta, por la misma llamada.

```csharp
new Box(new BoxStyle
{
    Background = hovered ? theme.SurfaceSubtle : theme.Surface,
    Elevation = hovered ? 3 : 1,
    Transition = TransitionSpec.Of(StyleChannels.Colors | StyleChannels.Shadow, Motion.State),
})
```

Dos consecuencias que vale declarar, porque ninguna es obvia:

- **La sombra crece en vez de cambiarse.** Una tarjeta que se eleva de elevación 1 a 3 interpola el
  desplazamiento, el desenfoque, la extensión y el color; una que cae a 0 SE DESVANECE, lo cual
  `if (Elevation > 0)` nunca podría dibujar. El nivel 0 es una especificación de verdad, geometría cero,
  color transparente, así que no hay caso especial.
- **Un tamaño que se desliza se maqueta en el valor interpolado**, así que todo lo que está después de
  él sigue: el wrap del hijo, la parte de los hermanos en la fila. Eso es lo que hace
  `transition: width` en un navegador, y es por lo que el canal Size vive en la maquetación y no en la
  pintura.

Una curva con nombre significa lo mismo en los dos destinos: el solucionador hace lo que hacen los
navegadores, así que `Motion.Press` es el `cubic-bezier(.2,0,0,1)` de CSS también en Photon. El
solucionador, `CurveEvaluator`, es del host: en la web una transición
es una función de tiempo de CSS, así que el runtime no entrega gemelo de él, y un componente que lo
nombra rompe la compilación con `EQ2010` (*desde 0.2.0-preview.61*).

## Entregar una app de macOS: el bundle `.app`

*Desde **0.2.0-preview.45***  <!-- eq:since 0.2.0-preview.45 symbol="_EqRuntimesPayload" src="src/eQuantic.UI.Sdk.Native" -->

Una cabeza de escritorio construida con `eQuantic.UI.Sdk.Native` en macOS sale como una APLICACIÓN, no
como un proceso con una ventana: después de `Build`, el SDK escribe `<ApplicationTitle>.app` al lado de
la salida de compilación, el `Info.plist` desde el proyecto (`ApplicationTitle`, `Version`, el id de
bundle desde `EqBundleId`, por defecto `com.equantic.<assemblyname>`), el icono desde el mismo
`Assets/AppIcon` que alimenta a los teléfonos, el manifiesto de capacidades leído del ensamblado, y lo
firma de forma ad hoc bajo ese identificador. Quédate fuera con
`<EqMacAppBundle>false</EqMacAppBundle>`.

### Un solo id en toda plataforma

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="_EqDefaultBundleId" src="src/eQuantic.UI.Sdk.Native" -->

`EqBundleId` es el id de la app dondequiera que se entregue: el identificador de bundle del Mac y del iPhone, y el paquete
de Android.

```xml
<PropertyGroup>
  <EqBundleId>com.acme.wallet</EqBundleId>
</PropertyGroup>
```

El nombre que le da .NET, `ApplicationId`, recibe el mismo valor, y una app que declara solo ese también tiene el mismo id
en todas partes. Dos ids distintos detienen el build ([`EQ4014`](Diagnostics-es)). Una app que se entrega con otro id en
una plataforma le da a `EqBundleId` una `Condition` sobre el `TargetFramework`.

Una app que no declara ninguno es `com.equantic.` y el nombre de su ensamblado en las letras que aceptan los dos sistemas:
minúsculas, dígitos y puntos, así que `My_App` es `com.equantic.myapp`. Un build para un teléfono o un Mac que no es Debug
lo avisa ([`EQ4015`](Diagnostics-es)): define el tuyo antes de que la app llegue a una tienda o a un cliente, porque después
un id ya no cambia.

### Firmar una app que puedas entregar de verdad

*Desde **0.2.0-preview.46***  <!-- eq:since 0.2.0-preview.46 symbol="class PhotonEntitlementAttribute" src="src/eQuantic.UI.Primitives" -->

Ad hoc es correcto para el desarrollo y honesto sobre lo que es: no prueba nada sobre el origen. Una
compilación PUBLICADA dice quién es, y en el momento en que lo hace, macOS aplica el runtime
endurecido, que prohíbe cosas por defecto y no las rechaza con cortesía. El código que necesita una de
ellas no se deniega, el proceso se mata.

```xml
<EqSigningIdentity>Developer ID Application: Your Org (TEAMID)</EqSigningIdentity>
```

Esa única propiedad es todo el interruptor: reemplaza la firma ad hoc y enciende el runtime endurecido
con ella (`EqHardenedRuntime` sobrescribe ese valor por defecto en cualquier dirección).

Lo que tu propio código necesita, lo dice en C#, en el builder, al lado de todo lo demás que declara:

```csharp
builder.Entitlements.RequireNetworkClient();
builder.Entitlements.RequireUserSelectedFiles();
```

**Lo que el RUNTIME de .NET necesita, el SDK lo declara él mismo**, y esta es la parte que vale leer
dos veces porque está medida y no supuesta: una app de .NET dependiente del framework bajo el runtime
endurecido **no puede lanzar en absoluto**. La validación de bibliotecas rechaza el propio
`libhostfxr.dylib` de Microsoft antes de que corra una línea de tu código, *«mapping process and mapped
file (non-platform) have different Team IDs»*, y entregar el runtime dentro del bundle no ayuda, que es
la suposición razonable y la equivocada. Así que el SDK agrega `disable-library-validation` y
`allow-jit` cuando el endurecimiento está encendido y la app no es completamente AOT, registra lo que
agregó, y te deja declarando solo tus propias necesidades.

`PhotonEntitlements` nombra las claves que importan, cada una diciendo CUÁNDO la necesitas, y
`Require(key)` toma cualquier otra: la lista es de Apple y crece. `EQ3004` rechaza una clave construida
en tiempo de ejecución, porque las autorizaciones se firman en la compilación.

**Si incrustas wasmtime, la clave que declaras es `RequireUnsignedExecutableMemory()`, no
`RequireJit()`.** Los nombres engañan: `allow-jit` cubre páginas mapeadas a la manera de Apple
(`MAP_JIT`), que es lo que usa el propio JIT de .NET, y que es por lo que el SDK ya la pone en un
bundle endurecido no AOT por ti. wasmtime escribe memoria ejecutable simple en su lugar, así que esa
única clave es todo el requisito, y declarar `RequireJit()` al lado es una operación nula inofensiva.
Lo que decide es cómo el motor mapea sus páginas, no que ejecute WebAssembly: otro runtime de WASM
bien puede usar `MAP_JIT`, y entonces el SDK ya lo ha cubierto.

Medido con un certificado de verdad, las tres filas: JIT solo recibe SIGKILL en el primer uso, con
`"namespace":"CODESIGNING"` e `"indicator":"Invalid Page"` en el reporte de caída; JIT más unsigned
pasa; y unsigned SOLO también pasa, que es lo que probó que la declaración de JIT nunca fue la
variable. Bajo `PublishAot` el SDK no declara nada por ti, así que una app AOT resuelve su propia
receta: nadie ha medido esa.

Vale conocerlo porque nada sin un certificado de firma ejercita el runtime endurecido en absoluto, así
que esto sobrevive a una suite completamente verde y aparece en tu primer lanzamiento notarizado.

Tres reglas mantienen la firma honesta:

- **El bundle es la carga.** `Contents/MacOS` se reconstruye desde la salida de compilación cada vez,
  nunca se acumula: un archivo que la salida dejó de producir no se queda dentro de la app.
- **`runtimes/` es una lista blanca** (`osx*`, `unix*`). Solo entran los RID que un proceso de macOS
  puede cargar; un paquete que además entrega activos nativos de `browser-wasm` o `linux-x64`
  (Microsoft.Data.Sqlite lo hace) no hace que `codesign --deep` rechace el bundle entero.
- **Un fallo de firma rompe la compilación**, en vez de dejar la app con su firma anterior: una
  identidad que cambia entre compilaciones es cómo una concesión de Acceso Total al Disco se evapora en
  silencio, porque TCC indexa sus concesiones por la identidad de firma.

### La app que entregas viene de `dotnet publish`

*Desde **0.2.0-preview.47***  <!-- eq:since 0.2.0-preview.47 symbol="EQuanticMacAppPackage" src="src/eQuantic.UI.Sdk.Native" -->

El bundle aterriza DENTRO del directorio de publicación, al lado de los archivos sueltos, que es donde
MAUI pone el suyo y por tanto donde las herramientas ya miran, y toda decisión de publicación lo
alcanza: recorte, autocontenido, archivo único, AOT. Nada que configurar: `dotnet publish` lo produce.

```bash
dotnet publish -c Release -r osx-arm64 --self-contained
# → bin/Release/net10.0/osx-arm64/publish/My App.app
```

**El recorte funciona.** Una app nunca nombra su shell en código, así que el SDK enraíza lo que
agregó, anota las costuras por las que el contenedor alcanza, y enciende el generador de enlace de
configuración en el ensamblado que enlaza sus ajustes. Una app recortada se publica sin advertencias
de recorte.

### Native AOT: la matriz, fila por fila

*Desde **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="aot-windows" src=".github/workflows" -->

Una app Photon se publica como imagen nativa con `PublishAot`, y el CI la sostiene. El proyecto dice una línea, y el
SDK hace el resto:

```xml
<PublishAot>true</PublishAot>
```

```bash
dotnet publish -c Release -r win-x64
```

Lo que se sostiene es una matriz, una fila por cada plataforma que la afirmación cubre, y una fila existe solo cuando
un job de CI la publica, la cuenta y la ejecuta:

| Plataforma | Shell | Backend | Avisos de trimming y de AOT | CI |
|---|---|---|---|---|
| Windows (`win-x64`) | Win32 | Vulkan donde hay driver; el backend Reference donde no lo hay (el runner no lo tiene) | **0** `IL2xxx`/`IL3xxx` | `aot-windows` |

La fila es la app de escritorio de ejemplo (`samples/PhotonDesktop`: la galería de componentes, los gráficos, la hoja
de cálculo con sus fórmulas, el editor de código), publicada con el mismo SDK que usa la app de un desarrollador. El
job falla ante un aviso de trimming o de AOT que la línea base confirmada no tenga, y dice su código y su origen; la
línea base solo puede encogerse, y hoy no tiene ninguna entrada. Después ejecuta la imagen con 120 frames y lee lo que
imprime, nunca solo su código de salida: la imagen presentó 120 frames por el backend Reference, construyó sus 124
elementos de accesibilidad mediante UI Automation y salió sola con código 0. Un proceso que nunca arrancó, o nunca
dibujó, es un fallo.

**Aún sin cubrir:** macOS (una imagen nativa del ejemplo se genera y dibuja en un Mac, pero el CI no la sostiene, y su
bundle de desarrollo necesita `UseAppHost` con `PublishAot`), iOS, Android y Linux (Photon aún no tiene shell para
Linux). Cada una es una fila propia, y ninguna la promete esta.

### Decir lo que el sistema lee sobre tu app

*Desde **0.2.0-preview.47***  <!-- eq:since 0.2.0-preview.47 symbol="class PhotonBundleBuilder" src="src/eQuantic.UI.Native.Hosting" -->

El Info.plist se escribe desde C#, en el mismo builder que todo lo demás:

```csharp
builder.Bundle
       .Copyright("© 2026 Acme")
       .Category(AppCategory.Utilities)
       .MinimumSystemVersion("13.0")
       .Agent()                       // una app de barra de menús: sin baldosa en el Dock (Apple la llama LSUIElement)
       .UrlScheme("acme")             // acme://… abre esta app
       .Key("NSSomeNewAppleKey", "value");   // la salida de emergencia, todavía en C#
```

Una declaración GANA sobre el valor propio del framework para la misma clave, y ninguna clave se
escribe dos veces. `Category` es un enum en vez de `public.app-category.utilities`, porque esa cadena
está a un error de tipeo de ser ignorada en silencio y nadie debería tener que buscarla.

Una cosa que el SDK arregla sin preguntar: la versión de Apple son de uno a tres enteros, y una versión
de prelanzamiento de .NET no lo es, así que la notarización rechaza un bundle que la lleve.
`0.2.0-preview.46` se vuelve `0.2.0`, y la compilación lo dice una vez.

### Lo que un iPhone lee de ello

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="OnlyAMacReads" src="src/Shared" -->

Los mismos datos llegan al Info.plist de un iPhone, incluidos los declarados por su nombre:
`builder.Bundle.Flag("ITSAppUsesNonExemptEncryption", false)` responde a la pregunta que Apple hace sobre el cifrado
de una app. Lo que la app declara gana también ahí, sobre el nombre y la versión que .NET for iOS escribe por su cuenta.

Tres quedan fuera, porque solo un Mac los lee: `Category`, `MinimumSystemVersion` y `Agent`. El compilador lo dice en la
propia línea, con el aviso de .NET para una API sin uso en una plataforma (`CA1416`). Un `Program.cs` que sirve a un Mac
y a un teléfono los declara para el Mac:

```csharp
builder.Bundle.UrlScheme("acme");
if (OperatingSystem.IsMacOS()) builder.Bundle.Agent().Key("CFBundleDisplayName", "Acme for Mac");
else builder.Bundle.Key("CFBundleDisplayName", "Acme");
```

El build lee ese `if`, así que el manifiesto de cada sistema recibe las líneas que se ejecutan en él: el nombre del Mac de
arriba nunca llega al teléfono, ni el del teléfono al Mac. Lee `!`, `&&`, `||` y `else`, y no un `return` antes de la
llamada.

Tres claves vienen del archivo del proyecto y quedan fuera cuando se declaran por su nombre: `CFBundleIdentifier`
(`EqBundleId`), `MinimumOSVersion` (`SupportedOSPlatformVersion`) y `CFBundleExecutable` (`AssemblyName`). Una línea
que declara por su nombre una de ellas, o una clave que solo un Mac lee, es un aviso en el build de un iPhone
([`EQ3009`](Diagnostics-es)), que la misma guarda resuelve.

### Una app de iPhone que tiene un Info.plist propio

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class ManifestLists" src="src/eQuantic.UI.Native.Build" -->

Ninguna app necesita uno. Donde lo hay, por ejemplo para un paquete de inicio de sesión que pide su propio esquema, cuenta
junto a lo que la app declara en C#:

```csharp
builder.Bundle.UrlScheme("acme");          // acme:// opens the app, beside the scheme its file lists
builder.Workspace.OpensMail();             // asked about once, whichever side says it
```

- Los esquemas a los que la app responde, los esquemas por los que pregunta y lo que el dispositivo debe tener reúnen los
  de ambos lados, cada uno una vez.
- Las orientaciones que lista el archivo sustituyen el retrato del SDK, porque una lista así dice hacia dónde no gira la app.
- Una clave de un solo valor tiene una sola respuesta: un dato declarado por su nombre en C# gana al del archivo, y la frase
  del archivo para un permiso gana a la que está en C#.

Lo que lista el manifiesto parcial de un paquete también cuenta. Donde el archivo de la app llena la misma lista, .NET
para iOS se queda por defecto solo con la del paquete, y lo que la app declara en C# se suma a ella.

### Notarización y una imagen de disco

*Desde **0.2.0-preview.47***  <!-- eq:since 0.2.0-preview.47 symbol="_EqNotaryArgs" src="src/eQuantic.UI.Sdk.Native" -->

Apple escaneando la app firmada y emitiendo un ticket, sin el cual una app descargada se rechaza con
«no se puede abrir porque no se puede verificar al desarrollador». Siempre son los mismos tres pasos,
así que el SDK los hace: comprimir como `notarytool` espera, enviar y ESPERAR, y luego grapar el ticket
dentro del bundle para que se verifique sin red alguna.

```xml
<EqSigningIdentity>Developer ID Application: Acme (TEAMID)</EqSigningIdentity>
<EqNotaryProfile>acme-notary</EqNotaryProfile>
<EqPackageFormat>Dmg</EqPackageFormat>
```

Las credenciales nunca viven en el proyecto: o un perfil de llavero de `notarytool`, o
`EqNotaryAppleId` + `EqNotaryTeamId` + `EqNotaryPassword` desde los secretos de un
CI: un portátil tiene llavero y un agente de compilación no. Cada una de ellas llega a `notarytool`
como un argumento propio, sin ningún shell leyéndola, y la compilación no repite la línea de comandos
que lleva la contraseña (*Desde 0.2.0-preview.62*). Un diagnóstico o un registro binario todavía anota
los parámetros de toda tarea, así que el de una publicación notarizada no es un archivo para
compartir. La imagen de disco se construye desde el bundle GRAPADO, así que el ticket viaja dentro de
ella y la app se verifica sin conexión en el momento en que se arrastra fuera.

**Todavía no probado de extremo a extremo.** Los pasos corren en orden y fallan alto con una credencial
que no existe, y ningún bundle ha sido notarizado de verdad por nadie aquí: nadie tiene todavía un
certificado *Developer ID Application*, que es lo que la última línea de esto necesita y no más código.
Dicho con claridad porque una página que describe una función que nadie ha ejecutado es una página que
debería decirlo.

## Accesibilidad: el árbol de semántica

*Desde **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="class PhotonAccessibility" src="src/eQuantic.UI.Native.Shell.iOS" -->

Photon dibuja sus propios píxeles, así que el SO ve una sola vista opaca, y sin un árbol de semántica la
app es INVISIBLE para un lector de pantalla. El árbol es un artefacto de fotograma de primera clase:

- **`SemanticsTree.Collect(frame)`** (compartido, neutral al destino) deriva la semántica en orden de
  lectura desde la maquetación realizada, la página Y las capas de superposición las dos, así que los
  diálogos se ven. Roles: StaticText, Button, Link, TextField, CodeField, Slider (un Adjustable), Image
  (Icono etiquetado), Checkbox, Switch, GridCell, ProgressIndicator, Group, uno para cada rol
  presionable, y la barra de pestañas, el grupo de radios, el combobox y los diálogos (los dos abajo).
  El texto interior de un control es su nombre accesible (la regla `<button>text</button>` de la web);
  un `Icon` etiquetado anuncia, uno sin etiqueta es decoración; `TextEntry.Label` nombra un campo. La
  identidad es la POSICIÓN del nodo, un id entero que su elemento conserva del montaje al desmontaje
  (`SemanticNode.Id`), la misma identidad que usan las presiones, el foco y el scroll, porque una
  reconstrucción reemplaza los nodos y las referencias se vuelven rancias. Un enlace dentro de un
  párrafo tiene un id propio, que la posición del párrafo conserva.
- **El contenido desplazado fuera se incluye**, exactamente como `FocusStop` y deliberadamente al
  contrario de las regiones de impacto del puntero: la navegación lineal alcanza bajo el pliegue; el
  recorte guarda el puntero, no al lector.
- **`PhotonHost.Semantics()`** expone el árbol; **`PhotonHost.Activate(id)`** corre un control
  como lo hace un toque (resuelto desde las regiones del fotograma actual, rechazando los
  deshabilitados); los elementos ajustables responden a acciones de incremento y decremento por
  `Adjust(id, direction)`.
- **Puente de macOS** (`PhotonAccessibility`): la vista de contenido responde `accessibilityChildren`
  con `EQAXElement`s (un `NSAccessibilityElement` que se puede presionar): rol y subrol, etiqueta,
  valor, habilitado, `accessibilityFrameInParentSpace` volteado en y, el id del nodo como
  `accessibilityIdentifier`, y `accessibilityPerformPress` enrutado por `Activate`. Cada nodo tiene UN
  elemento mientras vive, informado de lo que el nodo dice ahora en cada consulta, y liberado solo cuando
  el nodo sale del árbol, así que el elemento en el que está VoiceOver nunca muere bajo él. La vista de
  contenido es ella misma el `AXGroup` que la ventana lista, el padre de los elementos. Su elemento enfocado es el del nodo que tiene
  el teclado, y VoiceOver recibe aviso cuando el teclado se mueve
  (`NSAccessibilityFocusedUIElementChangedNotification`), una vez que una app de asistencia leyó el árbol.
- **Puente de iOS** (`PhotonAccessibility`): el `PhotonView` es un CONTENEDOR de accesibilidad cuyos
  elementos se construyen desde el árbol en orden de lectura: el rol mapeado a `UIAccessibilityTrait`s,
  los marcos convertidos a espacio de pantalla, el id del nodo como `accessibilityIdentifier`, y el
  doble toque y el deslizado de ajuste exportados como `accessibilityActivate` /
  `accessibilityIncrement` / `accessibilityDecrement`, enrutados por `Activate` y `Adjust`. Una casilla es un botón cuyo
  VALOR es `"1"`/`"0"`, el contrato propio de UIKit para un interruptor, que es por lo que el estado se
  anuncia en el idioma del usuario sin que el framework entregue ninguna de las dos palabras. El
  despliegue va sobre el `accessibilityExpandedStatus` de iOS 17. Los elementos se reconstruyen cuando
  el árbol CAMBIA en vez de por consulta (VoiceOver pide la lista mientras la recorre), y
  `LayoutChanged` se publica solo mientras VoiceOver está corriendo.
- **Puente de Android** (`PhotonAccessibility`, un `AccessibilityNodeProvider`): el
  `PhotonSurfaceView` responde por una jerarquía VIRTUAL: un hijo por nodo de semántica, el rol como el
  nombre de clase de la plataforma (`android.widget.Button`, `CheckBox`, `RadioButton`, `Switch`,
  `SeekBar`, `EditText`, `ImageView`, `TextView`), límites en píxeles de pantalla, `ACTION_CLICK` por
  `Activate`, scroll adelante y atrás por `Adjust`, y explorar por toque respondido desde
  `dispatchHoverEvent`. El despliegue es una ACCIÓN allí en vez de una bandera: ofrecer expandir es
  cómo un nodo dice que está cerrado. La vista tiene que declararse
  `IMPORTANT_FOR_ACCESSIBILITY_YES`, ya que es la única vista en la ventana, y sin eso la ventana no
  tiene raíz accesible en absoluto.
- **Puente de Windows** (`UiaBridge`, UI Automation): la ventana responde a `WM_GETOBJECT` con una raíz
  de fragmentos, y cada nodo es un elemento propio bajo ella, que Narrator, NVDA e Inspect leen
  (abajo).
- **Dos cercas, una en cada teléfono**: ninguna plataforma tiene un tercer estado de casilla, así que
  una casilla `mixed` se anuncia sin uno en vez de afirmar estar apagada; y Android no tiene clase de
  enlace, así que un enlace se anuncia como lo que hace.
- **Prueba**: `SemanticsTests` fija el orden, el nombrado, la visibilidad de diálogos, el aflorar de
  los deshabilitados y la acción de activar, más la BARRERA DE PARIDAD `SemanticsMatchFocusStops`, que
  evita que el recorrido de semántica y el de entrada se separen nunca. La autoprueba de cada shell
  entonces pregunta a la PLATAFORMA, no al árbol: la ventana de macOS imprime sus
  `accessibilityChildren` vivos, el controlador de iOS envía los selectores de Objective-C reales, y en
  Android `uiautomator dump` lee la app desde fuera por la misma cadena de servicio que usa TalkBack.
  La misma pantalla responde con los mismos 26 elementos en los tres.
  En Windows, `UiaClientTests` pregunta al propio UI Automation, desde otro apartment, qué lee en una
  ventana real.
- La paridad web es nativa del realizador web (`<button>`/`aria-label`/placeholder de verdad), así que
  nada se debe allí. El árbol es neutral al destino y todo shell tiene su puente.

### Windows: UI Automation

*Desde **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="class UiaBridge" src="src/eQuantic.UI.Native.Shell.Windows" -->

Una ventana Photon en Windows se lee a través de UI Automation, desde el mismo árbol de semántica que
leen VoiceOver y TalkBack, y la app no escribe nada para ello.

- **Un elemento por nodo**, hijo directo de la raíz de la ventana en orden de lectura, encontrado por el
  id del nodo (su `AutomationId`) mientras el nodo viva. Una posición que pasa a tener otro TIPO de nodo,
  otro rol o un estado que le da otro patrón, es otro elemento, como en el Mac: un lector conserva el
  tipo de control y los patrones que leyó.
- **El tipo de control** es el rol en las palabras que el proveedor de Windows de Chromium da al mismo
  rol de ARIA (`NativeRole.Uia`): un campo es un `Edit`, una casilla un `CheckBox`, un interruptor un
  `Button`, una pestaña un `TabItem` dentro de un `Tab`, un diálogo una `Window` cuyo `IsDialog` es
  verdadero, una cuadrícula un `DataGrid` de `DataItem`s, un divisor un `Thumb`.
- **Los patrones siguen al estado**, como Chromium los decide, así que a un lector nunca se le dan dos
  maneras de pulsar una misma cosa: una casilla o un interruptor es `Toggle` y nunca `Invoke` a su lado;
  un radio y una pestaña, opción, fila de árbol o celda elegida son `SelectionItem`; un nodo que se abre
  es `ExpandCollapse`; un campo y un combo box son `Value`; un slider y una barra de progreso son
  `RangeValue`, de solo lectura donde nada lo ajusta; una tabla o una cuadrícula es `Grid` y sus celdas
  `GridItem`; `Invoke` es lo que queda de un presionable. Una pestaña no lleva `Invoke`.
- **Las propiedades**: la etiqueta es el nombre, la descripción el texto de ayuda, un encabezado su
  nivel, una región viva su configuración de live, una fila de árbol su nivel y su lugar, un valor que
  no pasa su validación `IsDataValidForForm` falso, y el destino actual `current=page` en sus
  propiedades ARIA.
- **Actuar**: `Invoke`, `Toggle`, `Select`, `Expand` y `Collapse` ejecutan el nodo por `Activate`, como
  lo hace una pulsación; `RangeValue.SetValue` da un paso hacia el valor por `Adjust`; y `SetFocus` se
  posa en una parada sin pulsarla, dentro de un campo, donde un lector escribe como lo hace una persona.
  Fijar el texto de un campo a través de UI Automation aún no se ofrece.
- **Lo que cambia se dice después del fotograma que lo cambió**: el teclado moviéndose, el nuevo estado
  de cada patrón, y las palabras de cada región viva como una notificación, la asertiva como la más
  importante. Nada se lanza antes de que un lector haya pedido la ventana, ni mientras ninguno escucha,
  así que una ventana que nadie lee no paga nada.
- **Un hilo**: UI Automation llama al puente en el propio hilo de la ventana, entre dos de sus mensajes,
  así que un lector nunca lee un fotograma a medio construir. Eso exige un single-threaded apartment, y
  el `Main` que escribe el SDK declara uno (`[STAThread]`), como todo hilo de UI de Windows. Una ventana
  abierta en un hilo que no lo es mantiene UI Automation apagado e imprime por qué.

#### Dónde está el cursor de un campo

*Desde **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="class UiaTextRange" src="src/eQuantic.UI.Native.Shell.Windows" -->

Un campo y una code surface también se leen por el patrón `Text` de UI Automation, así que Narrator
oye dónde está el cursor y qué está seleccionado, y lee el carácter, la palabra o la línea que el
cursor avanzó, como en cualquier control de edición de Windows ([#2180](https://github.com/eQuantic/equantic-ui/issues/2180)).

- El texto del campo es su rango de documento. Su selección es un rango, el rango vacío del cursor
  cuando no hay nada seleccionado, y un campo que nadie está editando no tiene ninguno.
- Un rango se mueve por carácter (un grafema entero, nunca medio emoji), por palabra, por línea y
  párrafo (en los saltos de línea del propio texto) y por documento.
- El texto de un campo de contraseña, en todo shell, son los puntos que dibuja, uno por cada carácter del
  secreto: el lector nunca recibe el secreto, y el cursor cuenta en los puntos.
- Seleccionar un rango mueve la selección del campo, como arrastrar sobre el texto.
- El cursor que se mueve dispara `TextSelectionChanged`, y el texto que cambia dispara `TextChanged`.
- Los rectángulos de un rango no se informan: el nodo sabe dónde está el campo, no dónde está cada
  glifo.

#### Un campo de contraseña

*Desde **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="bool Obscured" src="src/eQuantic.UI.Primitives" -->

Un `TextEntry` con `Obscure` activado se dice de contraseña, como el `type="password"` de la web
([#2256](https://github.com/eQuantic/equantic-ui/issues/2256)): el `IsPassword` de UI Automation es verdadero para él, así que Narrator lo llama contraseña
y no repite lo que se escribe, y en Android se activa el estado de contraseña del nodo, que TalkBack
lee del mismo modo. Un campo cuyos puntos se muestran y se ocultan de nuevo avisa al lector, como el
mismo elemento.

##### En el Mac y en iOS

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="SecureTextFieldSubrole" src="src/eQuantic.UI.Native.Shell.MacOS" -->

En el Mac ese campo es el campo de texto seguro de AppKit, el subrol `AXSecureTextField` que llevan
`NSSecureTextField` y el `type="password"` de WebKit, así que VoiceOver lo llama campo de texto seguro y
no repite lo que se escribe. Un campo cuyos puntos se muestran pierde el subrol, como el mismo elemento.
iOS no tiene una palabra pública con la que el elemento de accesibilidad propio de una app lo diga: los
traits de UIKit no nombran ningún campo seguro, y su `secureTextEntry` se lee de una entrada de texto,
que el elemento del campo no es. Allí VoiceOver lo llama campo de texto, y lee su valor como los puntos
que dibuja, nunca el secreto ([#2419](https://github.com/eQuantic/equantic-ui/issues/2419)).

### TalkBack oye el cursor y las ediciones de un campo

*Desde **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="class FieldEdits" src="src/eQuantic.UI.Native.Components" -->

En Android un campo le dice a TalkBack lo que le dice el propio campo de edición de Android
([#2180](https://github.com/eQuantic/equantic-ui/issues/2180)): el nodo dice dónde están el cursor y la selección, y un campo en el que se escribe dice
que es editable, que es donde TalkBack mueve el cursor por carácter, palabra y línea. Después de
cada frame, un campo cuyo texto cambió informa dónde empieza el cambio y cuánto salió y entró, así
que TalkBack dice los caracteres escritos o borrados, y un campo cuyo cursor se movió informa sus dos
extremos, así que TalkBack lee lo que el cursor recorrió. Un cambio nunca se cuenta como medio emoji.
Una code surface entrega al lector las líneas alrededor del cursor, una ventana que se desliza cuando
el cursor cambia de línea, así que allí un cambio solo se cuenta como edición cuando termina donde
ahora está el cursor, como escribir, borrar y pegar.

### Un lector sigue el cursor por un código largo

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class FieldReading" src="src/eQuantic.UI.Native.Components" -->

Un editor de código de cualquier tamaño se lee en Android y en Windows como los editores de esos
sistemas ([#2262](https://github.com/eQuantic/equantic-ui/issues/2262)):
TalkBack y Narrator leen la línea, la palabra o el carácter que el cursor recorrió, esté donde
esté, y una edición hecha lejos del cursor, como la de reemplazar todo, también se cuenta.

- Los dos reciben el texto entero, y no las líneas alrededor del cursor, así que un fragmento que un
  lector guarda mantiene su texto mientras el cursor se mueve. En Windows, lo que el campo dice mostrar
  son las líneas alrededor del cursor.
- Android recibe hasta 32.000 caracteres de un campo. De un texto más largo recibe la parte alrededor
  del cursor, y el lector oye los mismos movimientos y ediciones.
- Un cursor que pasa por encima de un fragmento plegado se oye sobre las líneas dibujadas, y no sobre lo
  que está oculto.
- Un lector que llega al editor en el Mac, en iOS y en la web oye las líneas alrededor del cursor, diez
  a cada lado, y no el archivo entero.
- Un modelo propio detrás de una `CodeSurface` responde su texto entero en `ReadWhole()`, junto a las
  líneas de su `Reading`, y dice allí qué fragmentos de él no dibuja ninguna línea.

### Cada rol presionable, en las palabras de cada plataforma

*Desde **0.2.0-preview.60***  <!-- eq:since 0.2.0-preview.60 symbol="AppKitSubrole" src="src/eQuantic.UI.Native.Components" -->

Un radio, una pestaña, un elemento de menú, una opción y un destino de navegación llegan cada uno al
árbol como su propio rol, con su estado donde la web lo pone, y cada puente lo dice en las palabras
propias de la plataforma.

| `PressableRole` | macOS (AppKit) | Clase de Android | iOS (UIKit) | Windows (UI Automation) | Estado |
|---|---|---|---|---|---|
| `Radio` | `AXRadioButton` | `RadioButton` | botón, seleccionado cuando se elige | `RadioButton` | checked, como `aria-checked` |
| `Tab` | `AXRadioButton`, subrol `AXTabButton` | `View` | botón | `TabItem` | selected, como `aria-selected` |
| `MenuItem` | `AXMenuItem` | `MenuItem` | botón | `MenuItem` | ninguno |
| `Option` | `AXMenuItem` | `View` | botón | `ListItem` | selected, como `aria-selected` |
| `Destination` | `AXButton` | `Button` | botón | `Button` | current, como `aria-current` |

Las palabras de AppKit, de Android y de UI Automation siguen el Core-AAM del W3C para el mismo rol de ARIA, que es lo que
Safari y Chrome exponen para la mitad web del mismo componente, con dos desvíos. Una opción es
`AXMenuItem`, la palabra para una elección en los propios popups de macOS, donde el `AXStaticText` de
Core-AAM la leería como un párrafo. Un destino conserva las palabras de un botón en los tres, como lo
hace el `<button aria-current="page">` de la web, porque un `ListItem` es un destino solo mientras es
la fila actual. Android no tiene clase para una sola pestaña, opción o elemento de menú, así que
TalkBack lee las palabras del elemento y su estado, como suenan los propios menús de Android. UIKit no
tiene rol para ninguno de los cinco, y dice un radio elegido como lo hacen sus controles segmentados,
con el rasgo Selected, en vez de con el «1» o el «0» de un interruptor.

Dónde se oyen: los elementos de un menú, las opciones de un select y de un selector de hora, los
destinos de una barra de navegación y de un rail, la fila actual de una lista, y las pestañas y los
radios de un `Tabs`, un `RadioGroup` y un `SegmentedControl`, cada uno leído por su cuenta dentro de su
grupo (abajo). Ningún elemento dice todavía dónde se sitúa en su conjunto
([#502](https://github.com/eQuantic/equantic-ui/issues/502)).

### Barras de pestañas, grupos de radios, comboboxes y diálogos

*Desde **0.2.0-preview.60***  <!-- eq:since 0.2.0-preview.60 symbol="TabBar" src="src/eQuantic.UI.Primitives" -->

Una tira de pestañas, un grupo de radios, el campo de un select y un diálogo abierto llegan al árbol
como lo que son, con las palabras que la web les da: `tablist`, `radiogroup`, `combobox`, `dialog` y
`alertdialog`.

| `SemanticRole` | macOS (AppKit) | Clase de Android | iOS (UIKit) | Dónde |
|---|---|---|---|---|
| `TabBar` | `AXTabGroup` | `TabWidget` | un grupo | una tira de `Tabs` |
| `RadioGroup` | `AXRadioGroup` | `RadioGroup` | un grupo | un `RadioGroup`, un `SegmentedControl` |
| `ComboBox` | `AXPopUpButton` | `Spinner` | botón, expandido o colapsado | el campo de un `Select`, el de un `TimePicker` |
| `EditableComboBox` | `AXComboBox` | `EditText` | campo de texto, expandido o colapsado | un campo de texto del que cuelga un listbox: el campo de ir a del editor de código |
| `Dialog` | `AXGroup`, subrol `AXApplicationDialog` | `Dialog` | un grupo | un `Overlay` modal abierto, el calendario de un `DatePicker` |
| `AlertDialog` | `AXGroup`, subrol `AXApplicationAlertDialog` | `AlertDialog` | un grupo | un `Dialog` cuya acción es destructiva |

- **Una barra de pestañas y un grupo de radios son contenedores.** Un lector aterriza en la barra o en
  el grupo, oye su nombre cuando el autor dio uno (la etiqueta de un `RadioGroup`), y luego cada
  pestaña o radio por turno, con si está elegida o marcada; activar una corre el manejador que corre un
  toque. El teclado queda intacto: la barra es una sola parada de Tab, y sus flechas mueven la
  elección. El grupo mismo no toma gesto de ajuste en ninguna plataforma, como no lo toman
  los grupos de pestañas de macOS ni los grupos de radios de Android.
- **El combobox es el campo desde el que se abre una lista**: el presionable del que cuelga un panel
  de listbox, como en la web, diciendo si su lista está abierta. El disparador de un menú sigue siendo
  un botón. El campo de un select y el de un selector de hora son de solo selección, así que toman las
  palabras propias de cada plataforma para un desplegable, el `AXPopUpButton` de NSPopUpButton y el
  `Spinner` de Android, que TalkBack llama «lista desplegable». Un campo de texto del que cuelga un
  listbox toma las del combo box editable, abajo.
- **Un diálogo es una capa modal abierta**, nombrada por su etiqueta; un confirmar destructivo es un
  diálogo de alerta. AppKit mismo describe el `AXGroup` del diálogo como «group», así que el subrol es
  lo que lo marca como diálogo. La capa que un menú, un select o un tooltip abierto abre en Photon no
  es diálogo y no es parada: la web no tiene capa ahí. El calendario de un selector de fecha es un
  diálogo, como lo es en la web.
- **UIKit no tiene rasgo para ninguno de los cuatro contenedores.** Dice una barra de pestañas y una
  vista modal con una propiedad de un CONTENEDOR que no es él mismo un elemento, que el puente de iOS
  no construye, así que los oye como un grupo que lleva el nombre.

#### Un campo de texto del que se abre una lista

*Desde **0.2.0-preview.73***  <!-- eq:since 0.2.0-preview.73 symbol="EditableComboBox" src="src/eQuantic.UI.Primitives" -->

Un campo de texto del que cuelga un listbox es un **combobox editable**, y el campo de ir a del editor de código es uno de ellos. Se
nombra por su etiqueta, tiene su texto como valor y dice si su lista está abierta, en las palabras de
Core-AAM para un combo box en el que la persona escribe: el `AXComboBox` de NSComboBox, que VoiceOver llama
«combo box», y el `EditText` de Android. La opción en la que está el teclado se anuncia desde el campo a
medida que se mueve, como un lector web sigue el `aria-activedescendant` del campo, y de nuevo cuando la
lista se abre. VoiceOver la oye, en macOS y en iOS. TalkBack todavía no: Android lee un cambio solo desde
el nodo de una región viva, y el nodo del campo lleva su propio texto.

## Estado

La suite nativa fija el comportamiento del motor con **120 imágenes golden comiteadas** (pares de
componente claro+oscuro, estados de hoja a media arrastre, cobertura de textura) junto a las suites de
unidad y de host. La ventana corre el showroom de escritura única con texto, iconos, menús y gestos de
verdad en los shells de macOS, iOS y Android. Cerca de alcance actual: el shell de Android aún no
decodifica imágenes, así que allí `Image` renderiza su superficie de relleno.
