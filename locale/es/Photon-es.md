# Photon: el motor nativo de GPU

> 🌐 Esta página en: [English](Photon) · [Português](Photon-pt-BR) · **Español** · [Français](Photon-fr) · [Deutsch](Photon-de)

**Photon** es el motor de renderizado de GPU propio de eQuantic.UI para los destinos nativos: un
renderizador hecho desde cero, inspirado en Impeller, que dibuja el árbol de componentes **píxel a
píxel en la GPU** (Metal en macOS e iOS, Vulkan en Android), **sin capa de Skia y sin WebView**. Es el
segundo destino de realización de la [arquitectura de componentes de escritura única](WriteOnceComponents-es):
los mismos componentes de C# que bajan a DOM y CSS en la web los rasteriza Photon de forma nativa.

## La pista nativa es experimental en 1.0

1.0 promete la pista web: una app escrita contra ella sigue compilando y sigue respondiendo lo mismo a
lo largo de la línea 1.x. La pista nativa todavía no está prometida (*Desde 0.2.0-preview.64*). Sus
ensamblados, todo `eQuantic.UI.Native.*`, llevan el `[Experimental("EQX0001")]` de .NET, y su API
puede cambiar en una versión menor ([#324](https://github.com/eQuantic/equantic-ui/issues/324)).

Una app construida con `eQuantic.UI.Sdk.Native` no escribe nada para eso. Elegir el SDK nativo es
elegir la pista, así que el SDK suprime EQX0001, y una publicación lo dice una vez. Un proyecto que no
es una app Photon y usa un ensamblado nativo rompe su compilación con EQX0001 hasta que diga, en su
propio proyecto, que lo quiere:

```xml
<NoWarn>$(NoWarn);EQX0001</NoWarn>
```

Los componentes que una app Photon coloca son los del contrato, los mismos que la web dibuja. Lo que
la promesa todavía no cubre es cómo la pista nativa los dibuja, y la API propia de la pista.

## Por qué propio, por qué sin Skia

Tener una capa nativa propia significa tener **toda** la pila de renderizado: backends directos de
Metal y Vulkan con **shaders precompilados**, no una envoltura sobre Skia. Eso compra:

- **Rendimiento predecible**: registro fijo de estados de pipeline, cero compilación de shaders en tiempo de ejecución (la fuente de tirones que Impeller nació para matar). Las cachés de pipeline persisten entre arranques en los dos backends.
- **Una superficie diminuta**: renderizar una UI necesita un puñado de primitivas, no una biblioteca 2D general.
- **Un solo modelo normativo**: la misma matemática, comprobable al píxel, en la referencia de CPU y en todo backend de GPU.

## La arquitectura de un vistazo

```
C# components (write-once, eQuantic.UI.Primitives vocabulary)
        │  Build(ComponentContext)          // pure, token-based, mode-free
        ▼
eQuantic.UI.Native.Framework                // C# flex layout engine (spec A2)
        ▼
eQuantic.UI.Native.Components               // PhotonRealizer: abstract tree → display list
        ▼
eQuantic.UI.Native.Engine                   // geometry, color model, Sdf.cs (NORMATIVE), DisplayList
        ▼
IRenderBackend
   ├── eQuantic.UI.Native.Engine.Reference  // scalar CPU rasterizer (golden ground truth, never shipped)
   ├── eQuantic.UI.Native.Engine.Metal      // Apple GPUs (macOS, iOS)
   └── eQuantic.UI.Native.Engine.Vulkan     // Android

eQuantic.UI.Native.Shell.MacOS / .iOS / .Android / .Windows   // the window/host per platform
```

## El núcleo normativo

- **`Sdf.cs` es una especificación, no una biblioteca**: distancia con signo de rectángulo redondeado por esquina, trazo centrado (`|d| − w/2`), rampa de cobertura de antialias de 1 píxel. Todo rasterizador, la referencia de CPU y los shaders de fragmento de la GPU por igual, implementa exactamente estas fórmulas.
- **Modelo de color**: autoría en sRGB → **mezcla premultiplicada de los valores codificados en sRGB** → almacenamiento en sRGB, como mezclan los navegadores, Flutter y Skia, así que una pintura translúcida lee en Photon lo que lee en la web: blanco a media alfa sobre negro da 128. Una imagen se sigue filtrando en luz lineal, y el borde de un glifo recibe una corrección de cobertura (el mask gamma de Skia) para que el texto conserve su peso (*Desde 0.2.0-preview.80*).
- **Listas de display**: registros `DrawCommand` planos y sin montículo, nueve tipos: Clear, FillRRect, StrokeRRect, ShadowRRect (la sombra analítica de §05), BeginLayer/EndLayer (opacidad de grupo), Texture (cobertura A8 o imágenes RGBA8), BackdropBlur (vidrio esmerilado) y FillAnnularSector (la tajada de anillo, desde 0.2.0-preview.45); pinturas sólidas, lineales de dos paradas y radiales elípticas; transformaciones 2D cocidas y recortes en espacio de dispositivo.

## El arnés de imágenes golden

Toda escena se renderiza por un backend a una superficie, se leen de vuelta los píxeles sRGB, y se comparan con PNG golden comiteados (códec sin dependencias, flujo de regeneración con `EQ_UPDATE_GOLDENS=1`, tolerancia de ±2, artefactos de fallo con diferencias amplificadas). El catálogo de escenas es compartido: el backend de Referencia fija los golden, los backends de GPU corren el mismo catálogo para la paridad, y **la paridad GPU↔CPU se cumple en todo el catálogo compartido dentro de la tolerancia golden**, en Metal y en Vulkan.

Los backends de GPU se manejan por **enlaces tipados y delgados de `objc_msgSend` y P-Invoke: ningún framework de enlaces, ningún shim de C, cero paquetes de terceros**.

## Renderizado de componentes

El realizador nativo dibuja cromo de componente de verdad (rellenos resueltos por token, bordes por dentro, radios por esquina):

| Subsistema | Estado |
|---|---|
| Formas, bordes, degradados, transformaciones, mezcla, recorte | ✅ Completo, probado con golden |
| Maquetación (flex + wrap, grid, pilas, adaptativo, truncado) | ✅ Motor en C# |
| Sombras (elevación §05) | ✅ `ShadowCoverage` analítica, los dos backends |
| **Texto** | ✅ REAL. Primitiva `Texture` (cobertura A8 × tinte) + `ITextRasterizer` de plataforma; macOS = **CoreText** (solo frameworks del sistema, sin HarfBuzz ni FreeType donde la plataforma tiene motor de texto). Un solo motor mide Y rasteriza, así que los cortes de línea coinciden por construcción. Dos tipografías: la proporcional del sistema y su **monoespaciada** (`TypeStyle.Mono`). **Ningún glifo se recorta nunca**: el bitmap se dimensiona desde la caja de TINTA de la línea (`CTLineGetImageBounds`, no las métricas declaradas de la fuente, ya que la cola de una `g` profunda pasa más allá de ellas) y reporta cuánto por encima de la caja de línea tuvo que llegar, así que el realizador eleva el dibujo exactamente eso y la caja de línea igual aterriza donde la maquetación la puso |
| **Iconos** | ✅ REAL. Parser de trazados SVG en C# puro (juego completo de comandos, arcos por F.6.5) + rasterizador de CoreGraphics, la misma primitiva Texture |
| Opacidad de grupo / transformaciones | ✅ Capas del motor |
| Compositor de scroll | ✅ El desplazamiento de cada vista guardado en su posición, fijado `Pinned` real (vertical) |
| Movimiento | ✅ Movimiento en bucle, entrada y salida de Presence con repetición de instantánea de comandos, y **todo canal de estilo se desliza**, ver abajo |
| Dibujo propio | ✅ `Canvas`: la app pinta las formas propias del motor en su caja, y el puntero llega en sus coordenadas |
| Gestos | ✅ Cadena de hover, presión con cancelación por holgura, arrastrar para descartar (seguir + deslizar) |
| Superposiciones ancladas | ✅ Capas de superposición sintéticas posicionadas desde límites de ancla absolutos |
| Imágenes | ✅ REAL en Apple y Windows. Decodificadas por la plataforma (`CoreGraphicsImageLoader` en los shells de Apple, `WicImageLoader` en Windows) a texturas RGBA8 en sRGB directo, dibujadas por la misma primitiva Texture que el texto y los iconos. El shell de Android aún no tiene decodificador, así que allí un `Image` dibuja su relleno `SurfaceSubtle` |

### Una frase se dibuja serie por serie

*Desde **0.2.0-preview.28***  <!-- eq:since 0.2.0-preview.28 symbol="TextFragment" src="src/eQuantic.UI.Native.Framework" -->

Un párrafo rico (`Text.Spans`) solía rasterizarse como UN bloque en el estilo base, así que la palabra
en negrita, la serie de código en línea, el término en cursiva y el enlace en medio de la frase se
disolvían todos en prosa plana, la divergencia de escritura única más ancha que quedaba, ya que la web
emite un span por serie desde el día en que las series existieron. La unidad ahora es un FRAGMENTO,
una serie en una línea, porque es la única pieza con un rectángulo y las dos mitades necesitan uno:
cada fragmento se rasteriza en su propio estilo (peso, mono, cursiva, su propio tamaño), y el
rectángulo de un fragmento enlazado es una región de impacto desde la que el shell navega, así que los
enlaces en línea se pueden presionar en Photon, cerrando el punto de la hoja de ruta que los nombraba.

#### Un párrafo alinea sus líneas

`Text.Align` lo honraba el realizador web e IGNORABA Photon, salido de una pantalla de bienvenida de
verdad: un párrafo centrado de dos líneas se renderizaba pegado a la izquierda, bajo un título que
solo parecía correcto porque UNA línea se centra por su contenedor.

No era un paso directo, porque todo servicio de texto corta su raster justo a la línea más larga y no
hay caja dentro de la que alinear. Desplazar el raster terminado por (caja − raster) / 2 centra el
BLOQUE, y para un párrafo cuya línea más larga ya llena su caja eso es un desplazamiento de casi cero
mientras las líneas cortas se quedan a la izquierda, exactamente el caso que duele. **La alineación es
por LÍNEA.** El rasterizador la toma, los tres servicios colocan cada línea por ella, y las barras de
relleno sin cabeza colocan sus rectángulos por la misma aritmética, que es lo que la hace afirmable
sin ningún servicio de texto de plataforma en el circuito.

Dos consecuencias que vale conocer cuando lo usas:

- **Un `Text` de Photon toma el ancho que decide su padre**, como hace un bloque en la web y como hace
  el de Flutter bajo una restricción apretada: un `Box` con un ancho, una `Row` o una `Column` que
  estira a sus hijos, la página misma. Sus líneas se alinean en ese ancho, la más larga incluida.
  Donde nada decide uno (a lo largo de una `Row`, dentro de un botón), el texto es el ancho de su
  contenido, así que el bloque en el que una línea se centra es la línea más larga del párrafo, y el
  párrafo como un todo lo coloca su contenedor. Centrar el bloque y centrar sus líneas son dos
  trabajos distintos, y una etiqueta de dos líneas dentro de una forma (los nodos de `Mermaid`, por
  ejemplo) quiere los dos.
- **Un párrafo rico también se alinea**, y sus piezas se mueven con la línea en vez de con el raster,
  así que una serie enlazada se queda presionable donde se dibuja. Esos son dos cálculos separados en
  el código y pasan por una sola función a propósito: un enlace que se mueve en pantalla y no en la
  prueba de impacto es un enlace que deja de funcionar.

La interacción está conectada: `PhotonHost` mantiene su árbol entre fotogramas, `SetState` marca su componente para el siguiente fotograma, los toques se despachan a regiones de impacto: gana la caja dibujada bajo el punto, y el objetivo que un control conserva más allá de su caja (≥48dp bajo un dedo, al menos 24dp bajo un puntero, ver [Densidad](DesignSystem-es)) responde solo donde no hay caja dibujada a su lado, o delante de la caja en la que está, así que una lista de filas cortas le da a cada fila sus propias presiones; un control deshabilitado se la traga. Una caja transformada toma el puntero donde se dibuja, una rotada en su forma, y una presión sobre un campo, una superficie de código, una hoja o un lienzo dibujado a escala o girado aterriza en el caret, la celda o el punto bajo él; una vista de scroll dibujada a escala o girada revela un control enfocado y un caret tan lejos como lo haría sin transformar. Un campo de texto, una superficie de código o una hoja toma presiones solo donde está en pantalla dentro de la vista de scroll que la muestra. El Counter nativo corre toque → SetState → reconstrucción de extremo a extremo en las pruebas. `PhotonHost.FocusedId` reporta qué tiene el teclado, por el id de su posición, **incluido un campo en edición** (el caret es el indicador de foco propio de ese campo), porque un puente de accesibilidad de plataforma necesita una respuesta honesta, no la mitad del anillo.

#### Los dedos nunca pasan por encima, y el hover sobrevive a la reconstrucción

*Desde **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol="enum PointerKind" src="src/eQuantic.UI.Native.Components" -->

Los eventos de puntero llevan un `PointerKind`, por EVENTO y no por host, porque la capacidad de pasar
por encima pertenece al dispositivo que está en la mano (un iPad gana un trackpad, un Android gana un
ratón). Un `PointerMove` etiquetado `Touch` maneja arrastres, paneos y selecciones exactamente como un
ratón y solo se salta la resolución de hover; un `PressUp`/`PointerCancel` de toque limpia cualquier
hover que una sesión de entrada mixta haya dejado atrás, mientras que un ratón conserva su hover a lo
largo de un clic. El shell de macOS instala un `NSTrackingArea` y enruta `MouseExited` a
`PointerLeave()`, así que cruzar el borde de la ventana limpia el hover en vez de dejarlo trabado.

La identidad del hover es la POSICIÓN del nodo, no la referencia al nodo, y la presión lo aprendió
primero: una reconstrucción de componente reemplaza toda instancia, y un hover que solo conocía la
referencia vieja pintaba exactamente un fotograma. Es además una CADENA de toda región bajo el
puntero (el `:hover` de CSS coincide con todo ancestro, y el realizador nativo responde la misma
pregunta que responde el gemelo web), que es lo que deja a un Anchored abierto por hover quedarse
abierto mientras pasas por encima del disparador que está dentro de él. Presionado sigue ganando sobre
hover en la caja que consumió el cambio.

### La ventana aprende el idioma de la máquina

*Desde **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol="class PhotonCultureController" src="src/eQuantic.UI.Native.Hosting" -->

Un proceso de GUI lanzado fuera de una terminal no tiene `LANG` ni `LC_*`, así que .NET arranca
invariante incluso en una máquina pt-BR. Los shells ahora resuelven la verdad de la configuración
regional de la plataforma y la aplican antes del primer fotograma: `AppleLocale` lee `NSLocale`, donde
`preferredLanguages[0]` es la cultura de UI (recursos) y `currentLocale` la cultura de formato (fechas,
separadores), nativamente el mismo par que .NET modela como `CurrentUICulture`/`CurrentCulture`, y
`AndroidLocale` alimenta los dos estáticos desde `Locale.getDefault()`. `PhotonCultureController` es
dueño de la escritura de los estáticos (hilo por defecto Y hilo actual, así que todo hilo posterior
concuerda) y repinta en `Apply`, la forma del controlador de tema; registrado con TryAdd, así que una
app que fuerza una cultura gana. Observar que la configuración regional del SO *cambia* en tiempo de
ejecución es una cerca por shell.

## Maquetación: las reglas de CSS que el motor te debe

El motor nativo se juzga contra el navegador, porque el gemelo web renderiza el mismo árbol allí:

- **Fill hereda la indeterminación**: en un eje en el que el padre se dimensiona por contenido, un hijo `Fill` no tiene nada que llenar y pasa la pregunta adelante; lo que sobra no se distribuye en un eje así.
- **Semántica de bloque en el ancho, y una altura DECIDIDA se entrega hacia abajo**: una caja cuyo ancho está decidido estira a un hijo CONTENEDOR de tamaño automático por todo él (el hijo div de un div es de ancho completo), mientras que un **botón, un enlace o un input se ajustan** ahí: son inline-block, y solo un estirado FLEX los atraviesa (`StretchKind`). La mitad de la altura está abajo.

*Desde **0.2.0-preview.28***  <!-- eq:since 0.2.0-preview.28 symbol="hands that height to its child" src="src/eQuantic.UI.Native.Framework" -->
Una caja cuya altura está DECIDIDA (fija, llenada o acotada) se la entrega a su único hijo, en los dos
destinos. Esta es la regla que retiró la familia recurrente de «barra de herramientas pegada arriba de
su barra de altura fija», donde toda Row dentro de un Box de 64dp necesitaba un `Height = Fill` manual
para llegar al fondo de su propia barra.
- **flex-shrink con un suelo de min-content**: una línea que no cabe encoge sus elementos en vez de desbordar, y nunca por debajo del min-content de cada elemento (la palabra más larga de un texto, la suma de los hijos de una fila), salvo un `Flexible`, cuyo mínimo es cero como lo hace el `min-width: 0` de la web (`min-height: 0` en una columna): devuelve espacio más allá del min-content de su hijo, y un hijo de tamaño fijo lo desborda. En una columna de una sola línea, una caja o un contenedor flex que llena la columna sin altura fija, y un scroller o una table viewport sin altura fija, se encogen hasta el mínimo que la web escribe para ellos, y cualquier otro elemento conserva la altura de su min-content, así que un texto nunca se corta. El suelo importa doblemente porque el recorte guarda los píxeles Y el puntero: una región de presión recortada no se puede presionar.
- **Reflujo por Min/Max**: cuando una cota cambia la extensión de una caja, su hijo vuelve a medirse contra el tamaño final.

## Los shells: Photon en una ventana de verdad

**macOS** (`eQuantic.UI.Native.Shell.MacOS`): una NSWindow que hospeda una CAMetalLayer, **cero paquetes de terceros**, solo enlaces tipados y delgados de AppKit por `objc_msgSend`. El backend de Metal codifica cada fotograma directo en el drawable de la capa (caché de pipeline por formato de píxel, BGRA8Unorm para ventanas); `PhotonHost.RenderScale` rasteriza a `backingScaleFactor` mientras la maquetación y la entrada se quedan en dp (retina). Los eventos de ratón, scroll y teclado del SO se enrutan a la cadena de entrada ordinaria, así que los visuales de presión, los diffs de hover y los menús anclados se comportan exactamente como en las pruebas. Texto San Francisco de verdad e iconos de paquete de verdad se renderizan en pantalla. Pruébalo: `dotnet run --project samples/PhotonDesktop`. Dos modos sin cabeza no necesitan ventana en absoluto: `--Photon:MaxFrames 120` presenta esa cantidad de fotogramas y sale, y **`--Photon:ScreenshotPath out.png`** (con `--Photon:Mode Dark` para la otra paleta) renderiza UN fotograma asentado por el backend de referencia con las mismas métricas de CoreText. Ese es el paso de captura de CI, y la manera de comprobar una pasada de fidelidad contra una entrega de diseño. Llamar a `Run()` fuera del hilo principal lo dice en términos de .NET en vez de morir dentro de AppKit. Redimensiona la ventana libremente: el host adopta el viewport con todo el estado intacto.

**Ninguno de los dos modos sin cabeza te dice que la app funcionó, y vale entenderlo antes de
construir una comprobación sobre uno.** Un componente que lanza está CONTENIDO: su subárbol se
reemplaza por una pequeña superficie roja y la app sigue, que es lo que una app entregada debería
hacer. Toda señal automática se pone del lado de la contención: los fotogramas se presentan, el código
de salida es cero, y la cuenta de accesibilidad SUBE, porque la superficie de contención tiene texto
propio. Un consumidor tenía «fotogramas presentados y salida 0» anotado como la comprobación que
atrapa una ventana negra, y descubrió una app cuya barra de título entera lanzaba en cada fotograma
pasándola toda.

Así que el resumen de fotograma nombra lo que quedó contenido:

    [photon] frames presented: 6 — CONTAINED: TitleBar

Nombres, no una cuenta: un componente que lanza lanza en cada fotograma, así que una cuenta reporta la
tasa de fotogramas y sepulta el único dato que vale tener. Se imprime en los dos modos sin cabeza, y
`--Photon:StrictRender true` hace que el proceso salga con código distinto de cero mientras algo esté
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

## Movimiento que significa lo que dice

Un `BoxStyle.Transition` solía ser un deslizado solo de web: el nativo SALTABA a cada valor nuevo, y lo
decía en una cerca. Ya no. Los colores, la opacidad, los componentes de la transformación, la sombra de
elevación y un tamaño fijo todos interpolan bajo la especificación propia de la caja, su duración, su
retraso, su curva, y un canal que el autor dejó fuera de `Channels` salta, por la misma llamada.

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

Las curvas también son de verdad ahora. `Curve` eran cuatro puntos de control sin evaluador, así que el
almacén nativo sustituía un smoothstep por cada una de ellas: `Motion.Press` producía el
`cubic-bezier(.2,0,0,1)` de CSS en la web y otra cosa en Photon, una intención de autoría, dos
movimientos. El solucionador hace lo que hacen los navegadores, así que una curva con nombre significa
lo mismo en los dos destinos. El solucionador, `CurveEvaluator`, es del host: en la web una transición
es una función de tiempo de CSS, así que el runtime no entrega gemelo de él, y un componente que lo
nombra rompe la compilación con `EQ2010` (*desde 0.2.0-preview.61*).

*Desde **0.2.0-preview.46***  <!-- eq:since 0.2.0-preview.46 symbol="static class CurveEvaluator" src="src/eQuantic.UI.Primitives" -->

## Dibujar tus propios píxeles: `Canvas`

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
pertenece al lienzo; un lienzo sin manejadores no registra región alguna, así que el ornamento puro
nunca se traga la presión de debajo.

**Un arrastre en una pantalla táctil es del canvas.** Un canvas cuyos handlers siguen un arrastre,
un `onPointerDown` y un `onPointerMove`, reclama el dedo en la web (`touch-action: none`), así que
un teléfono no desplaza la página bajo el arrastre ni cancela el flujo de punteros que siguen los
handlers. Uno que solo pasa el puntero por encima (el tooltip de un gráfico) o solo recibe una
pulsación deja el dedo a la página, así que un gráfico tan ancho como la pantalla nunca atrapa su
desplazamiento. Photon ya enruta el toque a la región del canvas.

*Desde **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="? a canvas whose handlers follow a drag claims the finger, a rule rather than a symbol" -->

**El vocabulario del pintor es el del MOTOR**, rectángulos redondeados, círculos, sectores anulares,
trazos, y no hay trazados arbitrarios, porque Photon es un rasterizador de SDF y un motor de trazados
es una cerca de v2. Esa restricción es lo que compra un segundo destino gratis: las mismas llamadas se
vuelven SVG en línea en la web, así que una visualización se escribe una vez. La entrada degenerada no
dibuja nada por las reglas propias del motor (un radio externo no positivo, un ángulo final en el
inicio o antes, un radio interno que alcanza al externo), y los dos destinos se fijan contra esas
reglas en vez de uno contra el otro.

*Desde **0.2.0-preview.46***  <!-- eq:since 0.2.0-preview.46 symbol="class Canvas" src="src/eQuantic.UI.Primitives" -->

## Entregar una app de macOS: el bundle `.app`

*Desde **0.2.0-preview.45***  <!-- eq:since 0.2.0-preview.45 symbol="_EqRuntimesPayload" src="src/eQuantic.UI.Sdk.Native" -->

Una cabeza de escritorio construida con `eQuantic.UI.Sdk.Native` en macOS sale como una APLICACIÓN, no
como un proceso con una ventana: después de `Build`, el SDK escribe `<ApplicationTitle>.app` al lado de
la salida de compilación, el `Info.plist` desde el proyecto (`ApplicationTitle`, `Version`, el id de
bundle desde `EQuanticBundleId`, por defecto `com.equantic.<assemblyname>`), el icono desde el mismo
`Assets/AppIcon` que alimenta a los teléfonos, el manifiesto de capacidades leído del ensamblado, y lo
firma de forma ad hoc bajo ese identificador. Quédate fuera con
`<EQuanticMacAppBundle>false</EQuanticMacAppBundle>`.

### Firmar una app que puedas entregar de verdad

Ad hoc es correcto para el desarrollo y honesto sobre lo que es: no prueba nada sobre el origen. Una
compilación PUBLICADA dice quién es, y en el momento en que lo hace, macOS aplica el runtime
endurecido, que prohíbe cosas por defecto y no las rechaza con cortesía. El código que necesita una de
ellas no se deniega, el proceso se mata.

```xml
<EQuanticSigningIdentity>Developer ID Application: Your Org (TEAMID)</EQuanticSigningIdentity>
```

Esa única propiedad es todo el interruptor: reemplaza la firma ad hoc y enciende el runtime endurecido
con ella (`EQuanticHardenedRuntime` sobrescribe ese valor por defecto en cualquier dirección).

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

*Desde **0.2.0-preview.46***  <!-- eq:since 0.2.0-preview.46 symbol="class PhotonEntitlementAttribute" src="src/eQuantic.UI.Primitives" -->

Tres reglas mantienen la firma honesta, cada una aprendida de una app de verdad:

- **El bundle es la carga.** `Contents/MacOS` se reconstruye desde la salida de compilación cada vez,
  nunca se acumula: un archivo que la salida dejó de producir no se queda dentro de la app.
- **`runtimes/` es una lista blanca** (`osx*`, `unix*`). Solo entran los RID que un proceso de macOS
  puede cargar; un paquete que además entrega activos nativos de `browser-wasm` o `linux-x64`
  (Microsoft.Data.Sqlite lo hace) ya no hace que `codesign --deep` rechace el bundle entero.
- **Un fallo de firma rompe la compilación.** Antes era una advertencia, y la app conservaba la firma
  ANTERIOR: una identidad que cambia entre compilaciones es cómo una concesión de Acceso Total al Disco
  se evapora en silencio, porque TCC indexa sus concesiones por la identidad de firma.

### La app que entregas viene de `dotnet publish`

Hasta 0.2.0-preview.47 no venía. El `.app` se ensamblaba desde la salida de COMPILACIÓN y `publish/`
tenía archivos suel­tos sin ningún bundle, así que toda decisión de publicación se detenía en la puerta
del bundle: recorte, autocontenido, archivo único, AOT. Medido en el sample de escritorio propio de
este repositorio con el recorte encendido: **publish 23 MB, bundle 172 MB**. La app que habrías
entregado era siete veces la app que pediste, y nada del recorte la alcanzaba.

Ahora el bundle aterriza DENTRO del directorio de publicación, al lado de los archivos sueltos, que es
donde MAUI pone el suyo y por tanto donde las herramientas ya miran. Nada que configurar:
`dotnet publish` lo produce.

```bash
dotnet publish -c Release -r osx-arm64 --self-contained
# → bin/Release/net10.0/osx-arm64/publish/My App.app
```

**El recorte funciona, y hubo que hacer que funcionara.** Cuatro defectos, cada uno de ellos el
recortador leyendo la misma evidencia en la que este diseño se apoya y llegando a la conclusión
opuesta: una app nunca nombra su shell en código, así que el recortador lo quitaba y la app moría al
lanzar diciendo que no se referenciaba ningún shell. El SDK ahora enraíza lo que el SDK agregó, anota
las costuras por las que el contenedor alcanza, y enciende el generador de enlace de configuración en
el ensamblado que enlaza: sin este último una app abría su ventana e ignoraba todo ajuste, en silencio.
Medido después: 86 MB → 23 MB, cero advertencias de recorte, los mismos 110 elementos de
accesibilidad.

*Desde **0.2.0-preview.47***  <!-- eq:since 0.2.0-preview.47 symbol="EQuanticMacAppPackage" src="src/eQuantic.UI.Sdk.Native" -->

### Native AOT: la matriz, fila por fila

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

*Desde **0.2.0-preview.81***  <!-- eq:since 0.2.0-preview.81 symbol="aot-windows" src=".github/workflows" -->

### Decir lo que el sistema lee sobre tu app

El Info.plist tenía un juego fijo de claves, así que cualquier otra cosa era indecible. Ahora es C#, en
el mismo builder que todo lo demás:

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
de prelanzamiento de .NET no lo es. `0.2.0-preview.46` iba al plist tal cual y producía un bundle que
la notarización rechaza, en un vocabulario que no nombra nada de lo que escribiste. Se vuelve `0.2.0`,
y la compilación lo dice una vez.

*Desde **0.2.0-preview.47***  <!-- eq:since 0.2.0-preview.47 symbol="class PhotonBundleBuilder" src="src/eQuantic.UI.Native.Hosting" -->

### Notarización y una imagen de disco

Apple escaneando la app firmada y emitiendo un ticket, sin el cual una app descargada se rechaza con
«no se puede abrir porque no se puede verificar al desarrollador». Siempre son los mismos tres pasos,
así que el SDK los hace: comprimir como `notarytool` espera, enviar y ESPERAR, y luego grapar el ticket
dentro del bundle para que se verifique sin red alguna.

```xml
<EQuanticSigningIdentity>Developer ID Application: Acme (TEAMID)</EQuanticSigningIdentity>
<EQuanticNotaryProfile>acme-notary</EQuanticNotaryProfile>
<EQuanticPackageFormat>Dmg</EQuanticPackageFormat>
```

Las credenciales nunca viven en el proyecto: o un perfil de llavero de `notarytool`, o
`EQuanticNotaryAppleId` + `EQuanticNotaryTeamId` + `EQuanticNotaryPassword` desde los secretos de un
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

*Desde **0.2.0-preview.47***  <!-- eq:since 0.2.0-preview.47 symbol="_EqNotaryArgs" src="src/eQuantic.UI.Sdk.Native" -->

## El caret, y lo que una selección tiene que mostrar

Una selección tiene dos extremos y solo uno de ellos se mueve. Cuál no es algo que una persona pueda
deducir de la banda, así que el caret se dibuja CON la selección, no en vez de ella: la banda dice qué
caracteres están tomados, el caret dice qué EXTREMO estás sosteniendo, el que ⇧-flecha moverá, el
desde el que el siguiente carácter reemplaza.

Dos reglas van con eso, y las dos son sobre ser visible cuando importa:

- **La fase del parpadeo empieza en el último MOVIMIENTO del caret**, no en la época. Con una fase
  corriendo libre, un caret que acaba de llegar a algún lugar puede estar en su mitad APAGADA por medio
  segundo: pulsas ⇧→ y miras a nada. Toda escritura al caret reinicia el ciclo, que es por lo que el
  host las enruta todas por una sola propiedad.
- **Mientras un arrastre dibuja una selección el caret no parpadea en absoluto.** El extremo que sigue
  a tu puntero es lo único que estás mirando.

En la web el campo es un `<input>` de verdad y el navegador es dueño de su caret; lo que se describe
aquí es lo que Photon pinta, y lo que hace la superficie de editor (que los dos destinos pintan ellos
mismos).

### El parpadeo va a RITMO, no clavado

Un caret es movimiento de 2Hz, no movimiento de vsync, así que un caret en edición PROGRAMA sus
fotogramas en vez de mantener caliente el bucle de render:

- `RenderFrame` deja `NeedsRender` en falso cuando el caret es la única razón para un próximo
  fotograma, y anota cuándo vence la próxima TRANSICIÓN del parpadeo;
- los ticks de inactividad de los shells (el temporizador de 120Hz de macOS, los callbacks de vsync de
  los teléfonos) preguntan `host.IsFrameDue(nowMs)` junto a `NeedsRender`: una presentación por medio
  período, aterrizando en la transición, ~2 por segundo en vez de la tasa de refresco de la pantalla.

El movimiento de verdad (un spinner, un deslizado, una transición) todavía mantiene caliente el bucle,
y la programación existe solo para el caret. Mientras un arrastre dibuja una selección no se programa
nada en absoluto: el caret se fuerza sólido y el movimiento propio del puntero maneja los fotogramas.
Diez segundos simulados de un campo enfocado: 20 presentaciones, cada una invirtiendo el parpadeo,
afirmado en `CaretPacingTests`, la cuenta incluida.

La web no necesita nada de esto: el navegador es dueño del caret del `<input>`, y el div del caret de
la superficie de editor puede parpadear en el compositor.

## Lo que construye un fotograma

Un host Photon mantiene un elemento por nodo de su árbol entre fotogramas, el árbol del medio que
Flutter llama árbol de elementos (el plan es `docs/ELEMENT-TREE-PLAN.md`). Un fotograma CONSTRUYE
primero y luego maqueta y pinta lo construido, así que un contenedor que mide un hijo dos veces mide un
subárbol, construido una vez (*Desde 0.2.0-preview.64*):

- un `SetState` construye su propio componente, y lo que este construye, en el siguiente fotograma, y
  nada más;
- un fotograma dibujado solo para mover algo (un bucle, un deslizamiento, una transición, una
  presencia, un suscriptor del ticker de fotogramas) no construye nada;
- un fotograma tras una entrada construye lo que sus handlers marcaron con `SetState`. Una tecla
  escrita en un campo no construye nada más: el campo guarda lo que se escribió y lo muestra hasta que
  la página vuelve a construirlo, y entonces muestra lo que la página guarda, haya cambiado ese valor
  o no, como hace un campo en la web tras un renderizado. El handler de una superficie de código o de
  una hoja que no llama a `SetState` recibe un fotograma que reconstruye todos los componentes, porque
  el host no ve qué componente muestra lo que guarda el modelo de la superficie;
- el trabajo publicado para el hilo que dibuja construye lo que marca;
- `PhotonHost.Invalidate()`, un cambio de tamaño, un cambio de densidad y una recarga en caliente
  reconstruyen todos los componentes, porque cada uno cambia lo que lee todo build.

Así que un componente cambia lo que muestra con `SetState`, como en la web. Un modelo que vive fuera
del árbol, un controlador que una app maneja desde un temporizador o la red, lo observa el componente
que lo muestra, que llama a `SetState`, o se le comunica al host con `Invalidate()`.

Una instancia con estado pertenece a su POSICIÓN: el mismo tipo y la misma clave en el mismo lugar la
conservan, los miembros de una lista con clave la conservan dondequiera que se muevan, y los demás la
conservan por índice. El hijo de un overlay y el panel de un anchored se construyen cuando su capa se
muestra, y salen del árbol cuando se cierra.

Lo que un nodo guarda entre frames también pertenece a su posición: el desplazamiento de un scroll
view, un arrastre, lo que un `InView` informó por última vez, la entrada de un `Presence` y el avance
de una transición. Un nodo dibujado en el lugar de otro, porque una página reemplazó a otra o cambió
una key, empieza con lo suyo: su lista en su propio desplazamiento, su caja en su propio tamaño, su
`InView` informando lo que ve, y su `Presence` entrando mientras el anterior se desvanece, como en la
web.

El host también encuentra un control por su posición. Una presión, el foco del teclado, el campo en
edición y el hover siguen al elemento del control entre reconstrucciones, y ninguno pasa a un nodo
dibujado en su lugar: una página que reemplaza a otra bajo el foco no se lo entrega al botón de la
página nueva, una presión cuyo control se reemplaza antes de que el dedo se levante no ejecuta nada, y
un foco cuyo control sale del árbol se suelta, como el de un navegador. Cada posición lleva un id
entero desde que se monta y mientras vive (`Element.Id`), y es por ese id que `PhotonHost.FocusedId`
y los puentes de accesibilidad nombran un nodo.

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

Una app que publica recortada (trimming) o compilada de antemano (AOT) conserva esto. El recorte apaga
los startup hooks de .NET en cada compilación, una edición llega a una app en ejecución por uno de
ellos, y una app así se reiniciaba en cada edición. El SDK deja el hook encendido en la compilación de
Debug que ejecuta `dotnet watch`, y una publicación sale recortada exactamente como antes. Cada edición
dice además en la consola de la app cuánto tardó en llegar a la ventana,
`[eQuantic.HotReload] drew the edit 12ms after it was applied`, y `scripts/measure-edit-to-view.cs`
sostiene el sample de escritorio en un segundo, desde el guardado hasta el fotograma que la dibuja.

Móvil: el mismo registro sirve a los hosts de iOS y Android (sus ticks de vsync consultan el mismo
bool), así que la recarga en caliente funciona en el SIMULADOR. Un dispositivo físico necesita que
`dotnet watch` alcance el proceso, que es una pregunta de canal de despliegue, no de framework.

### Correr en un simulador o emulador hoy

Solo el bucle de escritorio es un comando hoy (`dotnet run`, `dotnet watch run`); los teléfonos son una
receta a mano hasta que el W7 de la pista W lo doble en el SDK como `dotnet build -t:RunIos` /
`-t:RunAndroid`. Lo que funciona ahora, y las trampas que costaron una sesión cada una:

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
  entorno (`SIMCTL_CHILD_Photon__MaxFrames=90 xcrun simctl launch …`). Una caída de «AOT module … out
  of date» después de recompilar un shell significa `obj/` y `bin/` rancios para el TFM de iOS:
  bórralos.
- **Emulador de Android**: arráncalo con **`-gpu host`**: con `swiftshader_indirect` no hay Vulkan,
  Photon cae al backend de Referencia por software, el hilo de UI se clava al 100% y toda consulta de
  accesibilidad expira. Compila `-c Debug -p:EmbedAssembliesIntoApk=true` (si no el APK no lleva
  ensamblados), luego `adb install -r` y `adb shell am start`. La configuración viaja por un archivo
  `@(AndroidEnvironment)` (`Photon__MaxFrames=90`); `setprop debug.mono.env` no. Lo que el teclado en
  pantalla y el shell se dicen se registra después de
  `adb shell setprop log.tag.PhotonInput DEBUG`, desde la siguiente edición en adelante
  (`adb logcat -s PhotonInput`). Un campo que esconde lo que se teclea muestra solo cuán largo es su
  texto.

## Shaders: UNA fuente normativa de Slang

`Sdf.slang` (transliterando `Sdf.cs`) compila fuera de línea por la cadena de herramientas slangc
fijada a MSL + SPIR-V comiteados: el fragmento de SDF más el **fragmento texturizado** (`Load` de
texel, nearest por definición, porque los rasters son a escala de dispositivo, paridad exacta con
Referencia). Los desarrolladores de apps nunca ejecutan la cadena de shaders; consumen los artefactos
comiteados.

## Rendimiento: las promesas reciben números

`PerfHarnessTests` mide lo que la definición de hecho promete («120 Hz, cero asignaciones en estado
estable, presupuestos cumplidos») en vez de asumirlo. En una escena con forma de dashboard (24
tarjetas + una tira de movimiento en bucle), por fotograma en estado estable (línea base de serie M):
**146 comandos de dibujo**, **realize p50 0,23 ms / p95 0,32 ms** contra el presupuesto de 8,33 ms, y
**asignación en estado estable por debajo de 74 KB por fotograma con el reciclaje de fotogramas
encendido**.

Lo que mantiene el número bajo:

- **ninguna cadena de identidad**: el host encuentra un nodo por su elemento, así que un fotograma no
  forma ninguna ruta para encontrarlo ni guarda caché de ellas;
- un **`DisplayListBuilder` reusado**: `Reset()` conserva la capacidad del búfer; los shells corren un
  builder por bucle;
- **reciclaje de fotogramas** (`PhotonHost.RecycleFrames`, hay que pedirlo, apagado por defecto):
  `RealizeResult` lleva una historia de propiedad explícita. Con el reciclaje encendido, el host es
  DUEÑO de todo fotograma que reemplaza, el árbol reemplazado alimenta un `LayoutNodePool`, y el
  próximo fotograma se construye desde él. Los shells de producción (macOS, iOS, Android) lo encienden
  porque nada retiene sus fotogramas; las pruebas y las herramientas que tienen `RealizeResult`s lo
  dejan apagado y conservan árboles inmutables.

Los techos se fijan como TRINQUETES de regresión un margen por encima de los números medidos (152 KB
en el perfil por defecto / 74 KB con pool, 200 comandos, alarma de 33 ms, el tiempo deliberadamente
holgado para que un CI compartido nunca se vuelva inestable). La mitad de GPU del fotograma sigue
cubierta por golden de paridad, no por tiempos de CI.

Una pantalla con capas abiertas tiene una regla propia. La escena densa no tiene superposición, así que
su techo con pool no dice nada sobre un menú, una hoja y un tooltip abiertos; la regla es lo que
agrega UNA capa, la diferencia entre una escena con 24 capas y una con 32, sobre las ocho que hay entre
ellas. La parte densa son los mismos bytes en las dos, y entre 24 y 32 las listas por fotograma del
realizador conservan una capacidad, así que lo que queda es el costo de una capa y no de una lista. El
techo es 528 bytes por capa, lo cual deja menos margen que el objeto más pequeño que .NET asigna: un
objeto más por capa falla. El arnés corre solo (`PerfHarnessCollection`, paralelización apagada),
porque una regla de bytes por fotograma medida al lado del resto de la suite mide también algo de
ella.

## IME: la composición es el texto de la plataforma

Mientras un campo tiene el caret, el shell de macOS entrega los eventos de tecla al contexto de entrada
de la PLATAFORMA (`NSTextInputClient`: la vista se conforma, registrada en tiempo de ejecución como
toda otra sobrescritura):

- Una tecla muerta o un método CJK compone a lo largo de varias pulsaciones como **texto marcado**:
  lo tiene el host (`SetMarkedText`), se renderiza EN LÍNEA en el caret con un subrayado, mientras el
  VALOR del campo queda intacto. El commit (`CommitText`) entra al campo por la misma puerta que usa
  toda pulsación; cancelar deja el campo exactamente como estaba. Componer sobre una selección la
  reemplaza, la misma regla que tiene teclear. Un campo oscurecido compone a ciegas (hacer eco de la
  composición haría eco del secreto).
- Las teclas de edición vuelven DEL contexto de entrada como selectores (`doCommandBySelector:`) y
  reentran por la misma puerta `OnKey`, reescritas a nombres del DOM: Backspace, flechas (con variantes
  Shift y Alt), Home/End, Escape. Los acordes de Command y Control nunca entran al contexto: ⌘A/⌘C/⌘Z
  son de la app.
- `firstRectForCharacterRange` ancla la ventana de candidatos en el CARET (`CaretRect()` del host →
  volteo en y → vista → ventana → pantalla), así que el selector CJK aparece bajo la composición.
- Prueba: `ImeCompositionTests` en el host (secuencia de tecla muerta, cancelar, componer sobre
  selección, cabalgar el caret, rangos, pérdida de foco suelta la composición), y la autoprueba de
  ventana maneja los selectores REALES registrados (`setMarkedText:` → `insertText:`) contra un campo
  vivo. Teclea `option+e e` en cualquier campo para ver `é` componerse.
- Alcance: las superficies de código componen a ciegas. El commit funciona, pero la cara del editor no
  renderiza serie marcada en línea.

En un teléfono la composición no se tiene aparte: el teclado la mantiene dentro del texto del campo, y
el host solo la marca ([El teclado del teléfono](#el-teclado-del-teléfono)).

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
  el nodo sale del árbol: cuando cada consulta construía elementos nuevos, el elemento en el que estaba
  VoiceOver moría, y su recorrido se detenía en la barra de título
  ([#1111](https://github.com/eQuantic/equantic-ui/issues/1111)). La vista de contenido es ella misma el
  `AXGroup` que la ventana lista, el padre de los elementos. Su elemento enfocado es el del nodo que tiene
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
  nada se debe allí. El árbol es neutral al destino y todo shell tiene ya su puente.

### Windows: UI Automation

*Desde **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="class UiaBridge" src="src/eQuantic.UI.Native.Shell.Windows" -->

Una ventana Photon en Windows se lee a través de UI Automation, desde el mismo árbol de semántica que
leen VoiceOver y TalkBack, y la app no escribe nada para ello
([#310](https://github.com/eQuantic/equantic-ui/issues/310)).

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

*Desde **0.2.0-preview.81***  <!-- eq:since 0.2.0-preview.81 symbol="class UiaTextRange" src="src/eQuantic.UI.Native.Shell.Windows" -->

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

*Desde **0.2.0-preview.81***  <!-- eq:since 0.2.0-preview.81 symbol="bool Obscured" src="src/eQuantic.UI.Primitives" -->

Un `TextEntry` con `Obscure` activado se dice de contraseña, como el `type="password"` de la web
([#2256](https://github.com/eQuantic/equantic-ui/issues/2256)): el `IsPassword` de UI Automation es verdadero para él, así que Narrator lo llama contraseña
y no repite lo que se escribe, y en Android se activa el estado de contraseña del nodo, que TalkBack
lee del mismo modo. Un campo cuyos puntos se muestran y se ocultan de nuevo avisa al lector, como el
mismo elemento.

### Cada rol presionable, en las palabras de cada plataforma

*Desde **0.2.0-preview.60***  <!-- eq:since 0.2.0-preview.60 symbol="AppKitSubrole" src="src/eQuantic.UI.Native.Components" -->

Un radio, una pestaña, un elemento de menú, una opción y un destino de navegación llegan cada uno al
árbol como su propio rol, con su estado donde la web lo pone, y cada puente lo dice en las palabras
propias de la plataforma. Hasta esta versión los cinco se anunciaban como un botón.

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
`alertdialog`. Hasta esta versión un `Tabs` y un `RadioGroup` eran un solo slider sin nombre cuyas
pestañas y radios nunca se leían
([#500](https://github.com/eQuantic/equantic-ui/issues/500)), el campo de un select era un botón que se
expande, y un diálogo un grupo simple con un nombre
([#501](https://github.com/eQuantic/equantic-ui/issues/501)).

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
  toque. El teclado no cambió: la barra sigue siendo una sola parada de Tab, y sus flechas siguen
  moviendo la elección. El grupo mismo no toma gesto de ajuste en ninguna plataforma, como no lo toman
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

*Desde **0.2.0-preview.73***  <!-- eq:since 0.2.0-preview.73 symbol="EditableComboBox" src="src/eQuantic.UI.Primitives" -->

Un campo de texto del que cuelga un listbox es un **combobox editable**
([#1088](https://github.com/eQuantic/equantic-ui/issues/1088)), y el campo de ir a del editor de código es uno de ellos. Se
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
