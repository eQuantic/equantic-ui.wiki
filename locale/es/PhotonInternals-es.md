# Detalles internos del motor Photon

> 🌐 Esta página en: [English](PhotonInternals) · [Português](PhotonInternals-pt-BR) · **Español** · [Français](PhotonInternals-fr) · [Deutsch](PhotonInternals-de)

Cómo dibuja Photon: por qué es dueño de toda su pila, su arquitectura, el núcleo que sigue todo
rasterizador y las imágenes golden que lo sostienen, cómo el texto y la maquetación igualan al
navegador, lo que construye un fotograma, el caret, los shaders, los números con los que se le mide y
cómo compone un método de entrada. Una app no necesita nada de esto, y [Photon](Photon-es) es por
donde empezar. Esta página es para quien contribuye, y para una app que dibuja en Photon algo que no
dibuja en la web.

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
- **Listas de display**: registros `DrawCommand` planos y sin montículo, nueve tipos: Clear, FillRRect, StrokeRRect, ShadowRRect (la sombra analítica de la elevación), BeginLayer/EndLayer (opacidad de grupo), Texture (cobertura A8 o imágenes RGBA8), BackdropBlur (vidrio esmerilado) y FillAnnularSector (la tajada de anillo, desde 0.2.0-preview.45); pinturas sólidas, lineales de dos paradas y radiales elípticas; transformaciones 2D cocidas y recortes en espacio de dispositivo.

## El arnés de imágenes golden

Toda escena se renderiza por un backend a una superficie, se leen de vuelta los píxeles sRGB, y se comparan con PNG golden comiteados (códec sin dependencias, flujo de regeneración con `EQ_UPDATE_GOLDENS=1`, tolerancia de ±2, artefactos de fallo con diferencias amplificadas). El catálogo de escenas es compartido: el backend de Referencia fija los golden, los backends de GPU corren el mismo catálogo para la paridad, y **la paridad GPU↔CPU se cumple en todo el catálogo compartido dentro de la tolerancia golden**, en Metal y en Vulkan.

Los backends de GPU se manejan por **enlaces tipados y delgados de `objc_msgSend` y P-Invoke: ningún framework de enlaces, ningún shim de C, cero paquetes de terceros**.

## Renderizado de componentes

El realizador nativo dibuja cromo de componente de verdad (rellenos resueltos por token, bordes por dentro, radios por esquina):

| Subsistema | Estado |
|---|---|
| Formas, bordes, degradados, transformaciones, mezcla, recorte | ✅ Completo, probado con golden |
| Maquetación (flex + wrap, grid, pilas, adaptativo, truncado) | ✅ Motor en C# |
| Sombras (elevación) | ✅ `ShadowCoverage` analítica, los dos backends |
| **Texto** | ✅ REAL. Primitiva `Texture` (cobertura A8 × tinte) + `ITextRasterizer` de plataforma; macOS = **CoreText** (solo frameworks del sistema, sin HarfBuzz ni FreeType donde la plataforma tiene motor de texto). Un solo motor mide Y rasteriza, así que los cortes de línea coinciden por construcción. Dos tipografías: la proporcional del sistema y su **monoespaciada** (`TypeStyle.Mono`). **Ningún glifo se recorta nunca**: el bitmap se dimensiona desde la caja de TINTA de la línea (`CTLineGetImageBounds`, no las métricas declaradas de la fuente, ya que la cola de una `g` profunda pasa más allá de ellas) y reporta cuánto por encima de la caja de línea tuvo que llegar, así que el realizador eleva el dibujo exactamente eso y la caja de línea igual aterriza donde la maquetación la puso |
| **Iconos** | ✅ REAL. Parser de trazados SVG en C# puro (juego completo de comandos, arcos por F.6.5) + rasterizador de CoreGraphics, la misma primitiva Texture. El raster son los píxeles del dispositivo que la curva cubre: píxeles enteros cuando solo la escala del dispositivo la rodea, como un relleno, y donde la transformación la coloca bajo una escala, así que un texel es siempre un píxel |
| Opacidad de grupo / transformaciones | ✅ Capas del motor |
| Compositor de scroll | ✅ El desplazamiento de cada vista guardado en su posición, fijado `Pinned` real (vertical) |
| Movimiento | ✅ Movimiento en bucle, entrada y salida de Presence con repetición de instantánea de comandos, y **todo canal de estilo se desliza**, ver abajo |
| Dibujo propio | ✅ `Canvas`: la app pinta las formas propias del motor en su caja, y el puntero llega en sus coordenadas |
| Gestos | ✅ Cadena de hover, presión con cancelación por holgura, arrastrar para descartar (seguir + deslizar) |
| Superposiciones ancladas | ✅ Capas de superposición sintéticas posicionadas desde límites de ancla absolutos |
| Imágenes | ✅ REAL en Apple y Windows. Decodificadas por la plataforma (`CoreGraphicsImageLoader` en los shells de Apple, `WicImageLoader` en Windows) a texturas RGBA8 en sRGB directo, dibujadas por la misma primitiva Texture que el texto y los iconos. El shell de Android aún no tiene decodificador, así que allí un `Image` dibuja su relleno `SurfaceSubtle` |

### Una frase se dibuja serie por serie

*Desde **0.2.0-preview.28***  <!-- eq:since 0.2.0-preview.28 symbol="TextFragment" src="src/eQuantic.UI.Native.Framework" -->

Un párrafo rico (`Text.Spans`) se dibuja serie por serie, como la web emite un span por serie. La
unidad es un FRAGMENTO, una serie en una línea, porque es la única pieza con un rectángulo y las dos
mitades necesitan uno: cada fragmento se rasteriza en su propio estilo (peso, mono, cursiva, su propio
tamaño), y el rectángulo de un fragmento enlazado es una región de impacto desde la que el shell
navega, así que los enlaces en línea se pueden presionar en Photon.

#### Un párrafo alinea sus líneas

`Text.Align` alinea las líneas de un párrafo en Photon como lo hace en la web: un párrafo centrado
de dos líneas centra cada línea, no solo el bloque, algo que UNA línea ya obtiene de su contenedor.

No es un paso directo, porque todo servicio de texto corta su raster justo a la línea más larga y no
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

La identidad del hover es la POSICIÓN del nodo, no la referencia al nodo, como lo es la de una
presión: una reconstrucción de componente reemplaza toda instancia, y un hover que solo conociera la
referencia vieja pintaría exactamente un fotograma. Es además una CADENA de toda región bajo el
puntero (el `:hover` de CSS coincide con todo ancestro, y el realizador nativo responde la misma
pregunta que responde el gemelo web), que es lo que deja a un Anchored abierto por hover quedarse
abierto mientras pasas por encima del disparador que está dentro de él. Presionado sigue ganando sobre
hover en la caja que consumió el cambio.

### La ventana aprende el idioma de la máquina

*Desde **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol="class PhotonCultureController" src="src/eQuantic.UI.Native.Hosting" -->

Un proceso de GUI lanzado fuera de una terminal no tiene `LANG` ni `LC_*`, así que .NET arranca
invariante incluso en una máquina pt-BR. Los shells resuelven la verdad de la configuración
regional de la plataforma y la aplican antes del primer fotograma: `AppleLocale` lee `NSLocale`, donde
`preferredLanguages[0]` es la cultura de UI (recursos) y `currentLocale` la cultura de formato (fechas,
separadores), nativamente el mismo par que .NET modela como `CurrentUICulture`/`CurrentCulture`, y
`AndroidLocale` alimenta los dos estáticos desde `Locale.getDefault()`. `PhotonCultureController` es
dueño de la escritura de los estáticos (hilo por defecto Y hilo actual, así que todo hilo posterior
concuerda) y repinta en `Apply`, la forma del controlador de tema; registrado con TryAdd, así que una
app que fuerza una cultura gana. Observar que la configuración regional del SO *cambia* en tiempo de
ejecución es una cerca por shell.

### El desenfoque de la propia caja

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="record struct BlurKernel" src="src/eQuantic.UI.Native.Engine" -->

`BoxStyle.Blur` graba un `BeginLayer` que lleva el desenfoque, en la transformación en la que se graba. Un renderizador
pide a la lista de display un `BlurredLayer`: los comandos de la capa movidos a un destino propio, del tamaño de lo
que la capa pinta de la superficie y una dispersión alrededor: la pirámide repite lo que hay en el borde de su destino, así
que ahí no puede haber nada. Los dibuja, recorre la pirámide dual-Kawase que usa `BackdropBlur` y compone el resultado una
vez, con el alfa de la capa y a través de su recorte.

El recorrido es un `BlurKernel`: cuántas veces la pirámide reduce a la mitad, y a qué distancia del centro lee cada pasada
en cada eje. La profundidad sola da ocho desenfoques, cada uno cerca del doble del anterior, así que el alcance da las
desviaciones intermedias, calculado de la varianza de las muestras y del muestreador. El borde que dibuja queda a menos
del 2,5 % del de la gaussiana. Un backdrop conserva las cuatro profundidades que tenía, con alcance 1.

## Maquetación: las reglas de CSS que el motor te debe

El motor nativo se juzga contra el navegador, porque el gemelo web renderiza el mismo árbol allí:

- **Fill hereda la indeterminación**: en un eje en el que el padre se dimensiona por contenido, un hijo `Fill` no tiene nada que llenar y pasa la pregunta adelante; lo que sobra no se distribuye en un eje así.
- **Semántica de bloque en el ancho, y una altura DECIDIDA se entrega hacia abajo**: una caja cuyo ancho está decidido estira a un hijo CONTENEDOR de tamaño automático por todo él (el hijo div de un div es de ancho completo), mientras que un **botón, un enlace o un input se ajustan** ahí: son inline-block, y solo un estirado FLEX los atraviesa (`StretchKind`). La mitad de la altura está abajo.
- **flex-shrink con un suelo de min-content**: una línea que no cabe encoge sus elementos en vez de desbordar, y nunca por debajo del min-content de cada elemento (la palabra más larga de un texto, la suma de los hijos de una fila), salvo un `Flexible`, cuyo mínimo es cero como lo hace el `min-width: 0` de la web (`min-height: 0` en una columna): devuelve espacio más allá del min-content de su hijo, y un hijo de tamaño fijo lo desborda. En una columna de una sola línea, una caja o un contenedor flex que llena la columna sin altura fija, y un scroller o una table viewport sin altura fija, se encogen hasta el mínimo que la web escribe para ellos, y cualquier otro elemento conserva la altura de su min-content, así que un texto nunca se corta. El suelo importa doblemente porque el recorte guarda los píxeles Y el puntero: una región de presión recortada no se puede presionar.
- **Reflujo por Min/Max**: cuando una cota cambia la extensión de una caja, su hijo vuelve a medirse contra el tamaño final.

### Una altura decidida se transmite

*Desde **0.2.0-preview.28***  <!-- eq:since 0.2.0-preview.28 symbol="hands that height to its child" src="src/eQuantic.UI.Native.Framework" -->

Una caja cuya altura está DECIDIDA (fija, llenada o acotada) se la entrega a su único hijo, en los dos
destinos, así que una Row dentro de un Box de 64dp llega al fondo de su propia barra sin un
`Height = Fill` propio.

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

## El tamaño de texto de la persona es un valor

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="record TypeScale" src="src/eQuantic.UI.Primitives" -->

El host hace el layout y dibuja con un único `TypeScale`, que llevan sus `SystemSettings`. `LayoutContext`, `ITextMeasurer.Measure`, `ITextRasterizer.Rasterize` y la clave de la caché de rasters lo reciben donde recibían un número, así que ninguna llamada puede dimensionar un texto y olvidar la función de la plataforma: está dentro del valor que la llamada ya pasa.

- `TypeStyle.ScaledSize`, `ScaledLineHeight` y `ScaledTracking` son la única resolución. Un servicio de texto los llama y no guarda ninguna regla propia.
- Un tamaño que sigue la ventana se resuelve antes, con `TypeStyle.AtWindow(windowWidth, typeScale)`, que devuelve un estilo cuyo scaling es `Fixed`, así que el servicio no lo hace crecer otra vez.
- Un run se dimensiona con el scaling de su párrafo.
- Ningún tamaño se redondea a un paso: no hay un atlas de glifos por tamaño que acotar, y un paso de medio dp dibujaría el 18,8 de Android como 19.
- Dos escalas de texto son iguales cuando lo son su factor y su función, así que un shell guarda su función en un campo, y una lectura que no cambia nada no pide frame.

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
**asignación en estado estable por debajo de 39 KB por fotograma con el reciclaje de fotogramas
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

Los techos se fijan como TRINQUETES de regresión un margen por encima de los números medidos (100 KB
en el perfil por defecto / 39 KB con pool, 200 comandos, alarma de 33 ms, el tiempo deliberadamente
holgado para que un CI compartido nunca se vuelva inestable). La mitad de GPU del fotograma sigue
cubierta por golden de paridad, no por tiempos de CI.

Una pantalla con capas abiertas tiene una regla propia. La escena densa no tiene superposición, así que
su techo con pool no dice nada sobre un menú, una hoja y un tooltip abiertos; la regla es lo que
agrega UNA capa, la diferencia entre una escena con 24 capas y una con 32, sobre las ocho que hay entre
ellas. La parte densa son los mismos bytes en las dos, y entre 24 y 32 las listas por fotograma del
realizador conservan una capacidad, así que lo que queda es el costo de una capa y no de una lista. El
techo es 352 bytes por capa, lo cual deja menos margen que el objeto más pequeño que .NET asigna: un
objeto más por capa falla. El arnés corre solo (`PerfHarnessCollection`, paralelización apagada),
porque una regla de bytes por fotograma medida al lado del resto de la suite mide también algo de
ella.

Cada regla con pool lee un fotograma en estado estable, el menor valor de varias rondas. Los primeros
fotogramas de una escena asignan más: un nodo reciclado conserva su lista de hijos en el mayor tamaño que
ha tenido, y con 24 capas abiertas la última lista crece en el fotograma 332. Y lo que el host dice de la
entrada de la persona para un fotograma (la pulsación, el foco, el puntero, el cursor, la composición) se
guarda una vez para todas sus capas, así que lo que agrega una capa no crece con ello.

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
el host solo la marca ([El teclado del teléfono](Photon-es#el-teclado-del-teléfono)).
