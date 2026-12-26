# Diseño, enlaces y overlays

> 🌐 Esta página en: [English](LayoutLinksAndOverlays) · [Português](LayoutLinksAndOverlays-pt-BR) · **Español** · [Français](LayoutLinksAndOverlays-fr) · [Deutsch](LayoutLinksAndOverlays-de)

Colocar una insignia sobre una esquina, una cuadrícula que repite una pista tantas veces como quepa,
saber cuándo algo está en pantalla, adónde lleva un enlace al lector, overlays y estados mostrados
sin que nada los abra, y una página incrustada en una página. El catálogo de componentes está en
[Componentes](Components-es).

## Una insignia en la esquina, y el contrato que `Positioned` es

`Positioned` es un contrato con el PADRE: como un peso de flex, no significa nada en ningún otro
sitio. Tiene que ser hijo de un `Stack`, directo o como lo que devuelve el `Build` de un componente.

Los dos realizadores resuelven a través del componente, así que esto funciona:

```csharp
Stack(children: [
    CodeSlab(code),
    CopyAction(code),      // su Build devuelve Positioned(top: 0, end: 0)
])
```

> Un hijo posicionado sigue sin participar en el tamaño del CONTENIDO del stack, o una insignia de
> esquina haría crecer la losa sobre la que se apoya.

Un hijo posicionado que LLENA ocupa el stack entre sus anclas, también cuando el stack se mide por su
contenido: el flujo da primero el tamaño al stack, y entonces `Positioned(action, top: 0, bottom: 0, end: 0)`
alrededor de una caja de altura `Fill` es exactamente tan alto como la fila de al lado. Así la acción
de un `SwipeableRow` es tan alta como su fila en todos los destinos, como la caja absoluta de la web y
el hijo posicionado de Flutter.

Una caja que no llena, anclada al inicio y al final, ocupa el ancho entre ellos, como un bloque ocupa
el ancho de su contenedor en la web:
`Positioned(Box(new BoxStyle { Height = 1, Background = line }), top: 40, start: 0, end: 0)` es una línea de hora tan ancha como su día, en todos
los destinos. El estiramiento es el de un bloque, así que un botón o un enlace dentro conserva su
propio ancho, la altura no se estira entre un ancla arriba y otra abajo, y un hijo desplazado por
`ShiftX` o `ShiftY` conserva su propio ancho, para que el desplazamiento siga siendo una fracción del
hijo.

### Colocado por fracción, desplazado por su propio tamaño

*Desde **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="public float? StartFraction" src="src/eQuantic.UI.Primitives" -->

Un borde es un desplazamiento en puntos, una FRACCIÓN del stack, o los dos sumados; luego `ShiftX` y
`ShiftY` mueven al hijo por fracciones de su PROPIO tamaño (el `FractionalTranslation` de Flutter).
Así es como algo se coloca sobre una caja cuyo tamaño la aplicación nunca llega a conocer: un tooltip
centrado 16 por encima del punto al 50% / 25% de un mapa, sea cual sea el ancho que acabe teniendo
el mapa.

```csharp
Positioned(tooltip, top: -16, startFraction: 0.5f, topFraction: 0.25f, shiftX: -0.5f, shiftY: -1f)
```

La web escribe `left: 50%; top: calc(25% - 16px); transform: translate(-50%, -100%)`. Photon coloca
con la misma aritmética en su pasada de layout, así que la región de impacto está donde se dibuja el
hijo, igual que un transform de CSS lo deja en el navegador.

## Una cuadrícula que repite una pista tantas veces como quepa

*Desde **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="public static GridTrack AutoFill" src="src/eQuantic.UI.Primitives" -->

`GridTrack.AutoFill(min)` son tantas columnas como quepan con pistas de al menos `min` de ancho, el
gap de la cuadrícula entre ellas, repartiendo lo que queda: la cuadrícula de tarjetas que cada
handoff dibuja como `repeat(auto-fill, minmax(210px, 1fr))`, que la web escribe como
`minmax(min(210px, 100%), 1fr)` para que una cuadrícula más estrecha que una pista sea una columna de
su propio ancho en lugar de un desborde, igual que la dibuja Photon. El mínimo es de al menos 1dp y
el peso de al menos 1.

```csharp
Grid([GridTrack.AutoFill(210)], gap: 10, width: SizeValue.Fill, children: [.. cards])
```

Es toda la lista de columnas de la cuadrícula: al lado de otra pista necesitaría un solucionador para
repartir el ancho, y el constructor la rechaza con la razón. En un ancho que la cuadrícula dimensiona
desde su propio contenido no hay nada que dividir, así que es una columna en su mínimo, que es lo que
responde CSS ahí.

### Una columna flexible que mantiene un ancho mínimo

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="Flex(float weight = 1, float min = 0)" src="src/eQuantic.UI.Primitives" -->

`GridTrack.Flex(weight, min)` reparte lo que dejan las demás columnas y nunca es más estrecha que `min`. Una columna cuya
parte es menor ocupa su mínimo, y las demás flexibles se reparten lo que queda entonces, en la web y en Photon por igual:

```csharp
Grid([GridTrack.Fixed(240), GridTrack.Flex(1, min: 320)], gap: 16, width: SizeValue.Fill, children: [menu, page])
```

Sin un mínimo, una columna flexible encoge hasta nada. Donde los mínimos no caben, las columnas pasan del borde de la
cuadrícula, así que pon una cuadrícula así en un `ScrollView`. Una `DataTable` lo hace por ti.

### Una cuadrícula de muchas baldosas, o con un ancho máximo de baldosa

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class SliverGrid" src="src/eQuantic.UI.Components" -->

`AutoFill` sigue siendo el mínimo que recibe un `Grid`, y un `Grid` construye toda baldosa que guarda. Para una cuadrícula de muchas baldosas, o cuyas baldosas no deben pasar de un máximo, como tiene el `SliverGridDelegateWithMaxCrossAxisExtent` de Flutter, tome el sliver: un `SliverGrid` en un `CustomScrollView` cuenta las columnas a partir de un ancho máximo y construye solo las filas a la vista ([Listas y datos](ListsAndData-es#slivergrid-una-cuadrícula-que-construye-solo-las-filas-a-la-vista)).

## Saber cuándo algo está en pantalla

*Desde **0.2.0-preview.20***  <!-- eq:since 0.2.0-preview.20 symbol="class InView" src="src/eQuantic.UI.Primitives" -->

```csharp
InView(Heading(section.Title), visible => SetState(() => _active = visible ? section.Id : _active))
```

La pregunta que una tabla de contenidos hace de verdad es *qué encabezado está mirando quien lee*, y,
sin esto, la única manera de responderla es la posición de scroll de la página, que vive en un
`ScrollView`, así que el artículo tendría que envolverse en uno. Eso cambia el modelo de scroll de toda la página: la
cabecera fija deja de fijarse a la ventana, la restauración de scroll propia del navegador deja de
funcionar, y la barra de direcciones deja de esconderse en un teléfono.

Un desplazamiento crudo tampoco ayudaría mucho. Es un número en las coordenadas de la página, y
responder "está este encabezado más allá de él" necesita la posición de cada encabezado, una medición
que un componente write-once no tiene por qué hacer, y no puede hacer igual en los dos destinos. La
presencia es la pregunta, así que la presencia es lo que esto reporta.

- Se dispara solo en las **transiciones**: true cuando el hijo entra en vista, false cuando sale.
  Nunca una vez por frame mientras está ahí.
- `Threshold` (0 a 1) pide más que una astilla: un encabezado medio fuera por arriba no es el que
  está mirando quien lee.
- No visible es el estado supuesto, así que un componente que se monta con su hijo fuera de pantalla
  no oye nada. Treinta encabezados no anuncian treinta ausencias.
- Transparente al layout: no toma espacio y no dibuja nada.

En la web es un `IntersectionObserver`: ningún listener de scroll, así que ningún trabajo en los
frames donde nada cruza, y la medición ocurre fuera del hilo principal. Photon compara los límites
con la superficie una vez por frame, en un recorrido que ya está haciendo.

Los dos recortan. Una fila desplazada fuera de un `ScrollView`, o fuera de una `Box` que recorta, no
está en pantalla. En Photon lo que cuenta como visible se estrecha a través de cada recorte, igual que
ya se estrechan la pintura y la entrada; en la web el observer recorta a cada ancestro por sí mismo.
Así que una lista en ventana solo carga lo que quien lee puede ver, que es el trabajo que esto hace
barato. *El recorte se estrecha en Photon desde la 0.2.0-preview.21.*

En la web, que algo de esto reporte depende de dos cosas:

- **El marcador va en el HIJO**, nunca en el envoltorio transparente al layout. `display: contents`
  no genera ninguna caja, así que un observer apuntado al envoltorio vigila un rectángulo de 0×0 en
  el origen. Reporta con fidelidad, sobre un lugar donde el encabezado nunca está.
- **Los observers se adjuntan después de que la pasada se haya ESCRITO.** Una pasada produce un
  árbol; el gestor de render lo escribe una vez que la pasada vuelve. Dentro de la pasada los
  elementos todavía no existen: observers adjuntados allí no encontrarían ninguno, y una página
  recién hidratada llevaría cada nodo marcado sin observer hasta un re-render posterior, que en una
  página donde nada más cambia nunca es nunca.

## Saber de qué tamaño quedó algo

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class Measured" src="src/eQuantic.UI.Primitives" -->

Un componente se construye antes de cualquier layout, así que el alto de un párrafo partido en líneas o de un formulario es un número que tendría que inventar. `Measured(child, onChanged)` se lo dice: el `Size` con que el hijo quedó en el layout, cuando se conoce por primera vez y de nuevo cada vez que cambia su ancho o su alto.

```csharp
Column(gap: Space.S2, children:
[
    Text(_long ? "A long read" : "A short read", TypeRole.Label),
    Measured(Text(article.Body), size => SetState(() => _long = size.Height > 1200)),
])
```

- El tamaño es el del layout, con sus fracciones, y una transformación alrededor del hijo no lo cambia.
- No se informa nada mientras el hijo no pasa por el layout: en una página renderizada en el servidor, o en una parte de la página que no se muestra.
- Transparente al layout: no ocupa espacio y no dibuja nada.
- Un tamaño llega después del layout que lo produjo, así que lo que cambia el callback aparece en un frame posterior, y no debe cambiar el tamaño que se le dijo, o cada aviso pide otro. Un layout que tiene que estar bien en el mismo frame es el de un layout propio.

En un `CustomScrollView`, [`SliverToBoxAdapter`](ListsAndData-es#slivertoboxadapter-una-caja-tan-alta-como-su-contenido) mide por usted una caja entre las listas.

### Mantener en su sitio lo que se lee mientras algo crece por encima

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="eQuantic.UI.Primitives.ScrollView.OffsetCorrection.get -> float?" src="src/eQuantic.UI.Primitives" -->

Un chat que carga mensajes antiguos por encima de los que están a la vista no debe empujarlos hacia abajo. `ScrollView` recibe `offsetCorrection`, cuánto ha crecido hasta ahora el contenido de arriba, como un total acumulado: la vista mueve su desplazamiento por cada cambio de ese total, una vez, en el frame que dibuja el cambio. El primer valor que recibe no mueve nada, así que empiece en 0, y un desplazamiento en curso sigue hacia el mismo contenido.

```csharp
// Llegan mensajes antiguos por encima: el desplazamiento cambia por su alto, y lo que se está leyendo se queda donde está.
ScrollView(
    Column(children:
    [
        Measured(Column(children: [.. older.Select(Bubble)]), size => SetState(() => _above = size.Height)),
        Column(children: [.. recent.Select(Bubble)]),
    ]),
    height: SizeValue.Fill,
    offsetCorrection: _above)
```

## Dónde deja un enlace a quien lee

*Desde **0.2.0-preview.23***  <!-- eq:since 0.2.0-preview.23 symbol="bool KeepsPosition" src="src/eQuantic.UI.Primitives" -->

```csharp
Link("/docs/Storage", Text("Storage"), keepsPosition: true)
```

Una navegación empieza la página nueva en su parte de arriba, lo que está bien para un enlace que te
lleva a otro sitio y mal para uno que cambia un panel al lado de una lista por la que ibas a mitad de
camino. Una barra lateral de documentación es el caso que le da nombre: el shell se preserva y solo
se parchean un par de cientos de nodos, y entonces todo salta arriba, lo que se lee, para la persona
que lo está mirando, exactamente como si la página se hubiera recargado.

El chrome que conserva su PROPIO scroll no tiene el problema y no necesita esto. Es para los
layouts donde la lista y el contenido comparten un solo scroll.

## Un enlace que se abre junto a la página

*Desde **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="bool OpensBeside" src="src/eQuantic.UI.Primitives" -->

```csharp
Link("/terms", Text("terms of use"), opensBeside: true)
```

Un formulario que guarda su borrador en el estado de la página lo pierde cuando un enlace junto a su
casilla de consentimiento lleva al lector lejos. `opensBeside:` abre el destino en una pestaña
nueva, cortada de la página (`target="_blank" rel="noopener noreferrer"`, en el servidor y tras la
hidratación por igual), y el router deja el clic al navegador. En Photon un destino `http` o `https`
absoluto va al navegador del sistema y la app se queda donde está; una ruta de la propia app navega
en el lugar, ya que no hay una segunda página donde abrirla.

## Abrir aquello con lo que respondió una acción

*Desde **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="ValueTask<bool> OpenAsync" src="src/eQuantic.UI.Primitives" -->

```csharp
Button("See the PDF", onPressed: async () =>
{
    var address = await PrepareCatalogue();           // a [ServerAction]
    await Navigator.Of(context).OpenAsync(address);   // or DownloadAsync(address, "Catalogue.pdf")
})
```

Un handler que esperó a una Server Action abre la dirección con la que ella respondió, sin una
segunda pulsación en un enlace. `OpenAsync` la abre junto a la app (una pestaña nueva cortada de la
página en la web, el navegador del sistema en Photon), y `DownloadAsync` entrega el archivo bajo un
nombre: el navegador descarga bajo él un archivo del origen de la propia página, y abre en una
pestaña el de otro origen, pues ignoraría el nombre y navegaría lejos de la página. Ambos responden
si ocurrió: false cuando el navegador bloqueó la pestaña (un navegador deja que una página abra una
durante unos segundos tras la pulsación de una persona, y una acción esperada se queda dentro de
ellos), donde el destino no abre nada (el render de un servidor), y para cualquier esquema que no
sea `http` y `https`, que nunca abre. Una dirección relativa a la página se resuelve contra ella en
la web; Photon no tiene página, así que toma una dirección absoluta y rechaza el resto. Un archivo
que la app guarda en memoria es de `IFileSaver`. *¿Cómo lo resuelve Flutter?* El `launchUrl` de
`url_launcher`, un plugin; aquí viene con el navegador.

## Qué destinos lleva un enlace

Un `Link`, un `TextRun` con `Destination` y un enlace dentro de un `Markdown` escriben su destino en la
web solo cuando es una ruta (relativa o desde la raíz), una query, un fragmento, una dirección sin
protocolo (`//`) o una URL `http`, `https`, `mailto` o `tel`. Cualquier otro esquema se escribe sin
`href`: el texto se queda y no lleva a ninguna parte. El motivo es el destino `javascript:`, que el
navegador ejecuta cuando se sigue el enlace y que el Markdown de un lector puede traer. El esquema se
lee como lo lee el navegador, con mayúsculas y los caracteres que ignora. En Photon, un enlace pulsado
entrega su destino al `NavigationRequested` de la app, y un `IUrlLauncher` solo abre lo que permite
la `OpenUrlPolicy` de la app.

## Un panel abierto se coloca donde hay sitio

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class PanelPlacement" src="src/eQuantic.UI.Primitives" -->

Un menú, la lista de un select, un popover, el panel de un selector, una lista de sugerencias y un consejo se abren junto
al control al que pertenecen, y el SDK pone cada uno donde la ventana tiene sitio para él, en el navegador y en Photon.
No hay nada que declarar:

- Se abre del lado que nombra su `placement` cuando cabe ahí, y del otro lado del control cuando solo cabe allí. Una lista
  bajo un campo cerca del pie de la ventana se abre sobre el campo.
- El que no cabe en ninguno de los dos lados toma el que tiene más sitio, con la altura de ese sitio. Conserva el borde y
  las esquinas y desplaza lo que contiene, así que siempre se llega a la última opción y el control sigue a la vista.
- Un menú o una lista abierta muestra la opción en la que está el teclado, al abrirse y según avanzan las flechas.
- Nada de la página lo corta ni lo cubre: abierto en una fila que se desplaza, en una celda, en una caja con `Clip` o junto
  a una elevada, se dibuja entero sobre la página.
- Sigue a su control cuando la página se desplaza, se va con él cuando el control sale de la vista, y se queda a 8 dp de los
  bordes de la ventana.

El `placement` es, por tanto, el lado que toma un panel cuando hay sitio en los dos. Una lista que deba ser más baja que
su sitio lo dice en su propia caja, con `MaxHeight`.

## Mostrar un overlay que nada abrió

*Desde **0.2.0-preview.16***  <!-- eq:since 0.2.0-preview.16 symbol="class InFlow" -->

```csharp
InFlow(Dialog("Delete this?", "It cannot be undone.", [new DialogAction("Delete")]))
InFlow(Drawer(content))          // no hace falta `open: true`, ver más abajo
InFlow(BottomSheet(content))
InFlow(Popover(trigger, panel))
```

Un diálogo, un cajón, una hoja y un popover solo existen una vez que algo los abre, y cuando lo hacen
se quedan con todo el viewport: un scrim sobre la página, la superficie centrada o anclada delante de
ella, una ligadura de Escape, una animación de entrada. Una página que quiere MOSTRAR uno
(documentación, una revisión de diseño, una suite de regresión visual) quiere la superficie y nada de
eso. Cinco componentes se renderizaban en blanco.

`InFlow` declara la intención; cada overlay la responde construyendo su panel y nada más, porque el
componente es lo único que sabe qué es su superficie.

En el flujo no hay **abierto ni cerrado**: el panel está colocado, por lo tanto está ahí. `Open`
gobierna si la CAPA existe, y no hay ninguna capa. Un cajón abraza su contenido en lugar de llenar el
viewport (la altura completa pertenece al borde al que está anclado, y no tiene borde); un popover
dibuja su panel sin su disparador; un `PullToRefresh` descansa con su indicador descubierto, ya que
no hay nada que tirar.

No es un modo de previsualización: la superficie es real, con acciones reales. Lo que se descarta es
la presentación. Y la intención termina con el nodo: un diálogo abierto de verdad al lado de uno
previsualizado sigue quedándose con el viewport.

## Mostrar un estado que no ha ocurrido

*Desde **0.2.0-preview.15***  <!-- eq:since 0.2.0-preview.15 symbol="class Simulated" -->

```csharp
Simulated(SimulatedState.Hovered, Button("Save"))
Simulated(SimulatedState.Pressed | SimulatedState.Focused, IconButton(Icons.Check, "Done"))
```

Un botón pulsado no se le puede entregar a un constructor: pulsado es algo que el host observa, no
algo que un árbol declara. Sin este nodo, una galería de documentación, una revisión de diseño y una
suite de regresión visual solo podrían mostrar el estado de reposo de un control, y los tres estados
que quien lee más quiere comparar serían los tres que ninguna página puede dibujar.

Un nodo en lugar de una propiedad en cada componente interactivo: compone, cubre los componentes que
todavía no existen, y funciona para un control anidado tres niveles dentro de una tarjeta que se está
previsualizando. Las previsualizaciones anidadas se COMBINAN: una tarjeta con hover que contiene un
botón pulsado son dos nodos, y el de dentro no apaga el hover del de fuera.

Cambia solo lo que se DIBUJA. Nada se invoca, no se entra en ningún estado, no corre ningún manejador,
y el estado termina con el nodo: el control que está a su lado se comporta con normalidad.

En la web, `:hover` y `:focus-visible` no se pueden forzar desde CSS (nada se puede, que es el punto
de una pseudoclase), así que los diffs que llevan esas reglas se plegan dentro de la regla base. Las
mismas declaraciones, así que la previsualización es la cosa real y no una aproximación de ella. Una
pulsación simulada reutiliza el mismísimo cuerpo de selector que usa una pulsación real, que es lo
que evita que las dos se desvíen.

## Una página incrustada: `WebFrame`

*Desde **0.2.0-preview.67***  <!-- eq:since 0.2.0-preview.67 symbol="Payment = 16" src="src/eQuantic.UI.Primitives" -->

`WebFrame` muestra un documento que no es de la app, por su dirección o entregado entero, aislado
del árbol que lo rodea: el checkout de un proveedor de pagos, un mapa, un vídeo, la vista previa
del playground.

```csharp
WebFrame(WebContent.Url("https://checkout.example.com/pay"), "Payment",
    sandbox: WebSandbox.Scripts | WebSandbox.SameOrigin | WebSandbox.Forms | WebSandbox.Popups
        | WebSandbox.Payment)
```

El título es lo que la tecnología de asistencia anuncia como nombre del frame, así que no es
opcional. El frame ocupa lo que su padre le ofrece salvo que se le dé un tamaño, porque un
documento no tiene tamaño propio al que preguntar.

`WebSandbox` dice lo que el documento puede hacer, y nada que no esté nombrado está permitido.
Empieza solo con `Scripts`. Cuatro flags aflojan el aislamiento del propio frame: `Scripts`,
`SameOrigin`, `Forms` y `Popups`. Las demás le entregan al documento algo que su página puede usar,
y que el navegador le niega a una página incrustada de otro origen hasta que la página se lo entrega:

| Flag | Lo que el documento puede hacer |
| --- | --- |
| `Payment` | cobrar a través del monedero del dispositivo (Apple Pay, Google Pay) |
| `Camera` | pedir la cámara |
| `Microphone` | pedir el micrófono |
| `Location` | preguntar dónde está el dispositivo |
| `Fullscreen` | ocupar toda la pantalla, como hace un reproductor de vídeo |
| `CopyToClipboard` | copiar al portapapeles (leerlo no se entrega) |
| `Passkeys` | iniciar sesión con una passkey, y crear una |

Un checkout incrustado de un proveedor de pagos ofrece la tarjeta sin `Payment`, y los monederos
solo con él. Una capacidad entregada sigue siendo de la persona concederla: un documento que
recibió la cámara la pide como la pediría la página, y la persona puede negarse. El monedero y la passkey también necesitan `SameOrigin`, porque a un documento sin su origen se le
niegan ambos, y una página solo entrega lo que tiene: una cabecera `Permissions-Policy` que el host,
o un proxy delante de él, envía negándole una capacidad a la página se la niega a todo frame en ella.

En la web, el servidor y el navegador escriben el frame de la misma manera, el aislamiento en el
`sandbox` del iframe y lo que la página entrega en su `allow`, así que un monedero no aparece solo
cuando la página termina de cargar. Photon aún no tiene una superficie para documentos web, y
cuando la tenga leerá las mismas flags.

### Hablar con la página enmarcada

*Desde **0.2.0-preview.76***  <!-- eq:since 0.2.0-preview.76 symbol="interface IFrameHost" src="src/eQuantic.UI.Primitives" -->

Un frame y el documento que contiene pueden hablar, y los dos lados son C#: un editor que enmarca el
sitio que edita oye qué texto se tocó allí, y le pide al frame que vuelva a leer sus textos después
de guardar.

La página que enmarca oye con `onMessage` y envía con `post`:

```csharp
public sealed class SiteEditor : StatefulComponent
{
    private FramePost? _refresh;
    private string _editing = "";

    private void Selected(FrameMessage message)
    {
        if (message.Kind == "select") SetState(() => _editing = message.Data);   // "text:Home_Title"
    }

    private void Saved() => SetState(() =>
        _refresh = new FramePost((_refresh?.Version ?? 0) + 1, "refresh", _editing));

    public override VisualNode Build(ComponentContext context) =>
        WebFrame(WebContent.Url("https://site.example.com/?preview=ticket"), "The site",
            sandbox: WebSandbox.Scripts | WebSandbox.SameOrigin,
            onMessage: Selected, post: _refresh);
}
```

La página enmarcada recibe `IFrameHost`, y pregunta si está en un frame en `OnMount`:

```csharp
public sealed class EditableHome(IFrameHost host) : StatefulComponent
{
    private IDisposable? _messages;
    private bool _editing;
    private int _reads;

    protected override void OnMount()
    {
        _messages = host.Subscribe(message =>
        {
            if (message.Kind == "refresh") SetState(() => _reads++);
        });
        SetState(() => _editing = host.IsFramed);
    }

    protected override void OnUnmount() => _messages?.Dispose();

    private void Tapped(string key) => host.Post("select", $"text:{key}");
}
```

La app dice qué páginas pueden enmarcar las suyas y hablar con ellas, en `Program.cs` o en la
configuración:

```csharp
ui.AllowFrameHostOrigins("https://backoffice.example.com")
```

```json
{ "Eq": { "FrameHost": { "AllowedOrigins": [ "https://backoffice.example.com" ] } } }
```

Un mensaje son dos strings, un `Kind` que la app nombra y un `Data` que escribe y lee, y
`FrameMessage.Origin` es el origen que el navegador estampó en él, nunca uno que el mensaje afirme.
A quién se oye se decide antes de que corra ningún callback:

- El frame oye solo el documento que cargó, desde el origen de su dirección. Un mensaje de la propia
  ventana de la página, de otro frame, o del frame después de navegar a otro sitio se descarta. Un
  envío va dirigido a ese mismo origen, así que el navegador no lo entrega a ningún otro documento.
- La página enmarcada oye solo a la página que la enmarca, y solo cuando su origen es uno que la app
  permite. Envía a los orígenes permitidos por su nombre, así que una página de cualquier otro origen
  que la enmarque no recibe nada. Un valor que no es un origen detiene la app al arrancar.
- Solo los orígenes permitidos pueden enmarcar las páginas de la app, además del origen de la propia
  app, con la Content-Security-Policy activada o desactivada. Con ella desactivada, cada página lleva
  `Content-Security-Policy: frame-ancestors 'self'` y los orígenes permitidos, y nada más. Con ella
  activada, su propio `frame-ancestors` los lleva, y `AllowFramingBy` deja que una página enmarque sin
  ser oída. Una página que muestra controles de edición cuando está enmarcada no puede ser enmarcada
  por otro sitio.
- Un origen `http` se rechaza al arrancar fuera de Development, ya que cualquiera en la red entre el
  navegador y él podría hacerse pasar por él, salvo que su host sea el loopback (`localhost`,
  `127.0.0.1`, `[::1]`).

Un envío es un dato, como una petición de desplazamiento: el frame manda cada `Version` una vez,
después de que la página dibujó, al documento que contiene en ese momento. Un documento que aún carga
se lo pierde, así que una página enmarcada que necesita que le avisen de algo pregunta primero.

Un frame que habla necesita `SameOrigin` y un documento cargado por dirección. Sin `SameOrigin` el
navegador da al documento un origen opaco, y un documento entregado entero no tiene origen propio,
así que no se podría atribuir ningún mensaje a ninguno de los dos. La página rechaza un frame así, en
el servidor y en el navegador, con un mensaje que dice cómo corregirlo. Nunca añade `SameOrigin` por
usted, ya que eso aflojaría el aislamiento que usted eligió.

Fuera de un frame, `IFrameHost` es inerte: `IsFramed` es falso, un envío no va a ninguna parte y no
llega nada. En el servidor es igual, así que la página se renderiza allí como una página que nadie
enmarca, y leer `IsFramed` en `OnMount` mantiene el primer cuadro del navegador igual al del
servidor. Photon aún no tiene una superficie para documentos web y no registra `IFrameHost`, así que
una página compartida con Photon recibe `IFrameHost?`. Una web view nativa responderá a los mismos
miembros a través de sus manejadores de mensajes de script.
