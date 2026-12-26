# Listas y datos

> 🌐 Esta página en: [English](ListsAndData) · [Português](ListsAndData-pt-BR) · **Español** · [Français](ListsAndData-fr) · [Deutsch](ListsAndData-de)

Los componentes que contienen muchos elementos: una lista que recicla sus filas, una vista de
desplazamiento de listas, un árbol, la hoja de cálculo editable, listas que un puntero pone en
orden, bloques que caen donde se sueltan y una tabla cuyas columnas una persona ordena y dimensiona.
El catálogo de componentes está en [Componentes](Components-es).

## ListView: la lista con reciclado

Una lista que solo CONSTRUYE las filas que puedes ver: dale un recuento, una extensión fija por
elemento y un constructor por índice, y materializa la ventana visible más un margen de overscan. El
resto de la lista son dos espaciadores, así que el layout (y la barra de scroll) ven la altura real
del contenido mientras diez mil filas cuestan lo que cuesta una pantalla. Write-once: el mismo C#
corre en Photon y en la web.

```csharp
ListView(count: 10_000, itemExtent: 44, itemBuilder: i => RowFor(i),
    width: SizeValue.Fill,
    height: SizeValue.Fill)   // la lista es una VENTANA, dale una
```

La ventana converge en lugar de bloquear: el primer frame construye contra una suposición de
viewport, el frame realizado reporta el viewport y el desplazamiento reales por los canales de salida
del ScrollView (`OnScrolled` / `OnViewportChanged`, conectados en los dos destinos), y el siguiente
frame construye la ventana corregida. Los píxeles hacen scroll sin una reconstrucción; el estado solo
cambia cuando una fila cruza el margen de overscan. Alcance (v1): listas verticales con un
`ItemExtent` fijo; las extensiones variables no están incluidas.

Reglas de layout que hacen que las ventanas funcionen en todas partes (invariantes del SDK, no tareas
de la aplicación):

- El marco `#app` del shell de la aplicación tiene altura EXACTA de viewport (`height: 100dvh`,
  grid, hijos con `min-height: 0`): una página APP (raíz con `Height = Fill`) resuelve a exactamente
  un viewport y hace scroll internamente; una página DOCUMENTO (raíz de altura automática) desborda
  el marco y el body hace scroll como siempre hace un documento.
- Un `ScrollView` sin un `Height` explícito usa por defecto `height: 100%` en la web, porque una
  vista de scroll ES la ventana que le da su padre, nunca su contenido (paridad nativa: el realizador
  le entrega los límites de layout y recorta siempre). En Photon, una vista de scroll que abraza un eje
  que su padre estira toma el tamaño estirado, como lo toma ese `height: 100%`.
- Un `ScrollView` con `FillViewport` estira su contenido hasta su viewport en los dos ejes, y el contenido
  solo se desplaza donde es más largo; un tamaño que el contenido declare, fijo o el de la ventana, se
  mantiene. Se decide en el layout que
  dimensiona el viewport, nunca se reporta de vuelta: la web hace del desplazador una línea flex en su
  eje y de su hijo un elemento que crece, sobre su caja de contenido, así que una barra de scroll que
  ocupa espacio nunca cuenta como espacio libre, y Photon mide el hijo de nuevo al tamaño del viewport.
  Flutter escribe lo mismo con un `LayoutBuilder` y un `ConstrainedBox(minHeight:)`. Un `CodeEditor`
  acotado lo usa en sus dos vistas de scroll. *Desde 0.2.0-preview.66*.
- Un `ScrollView` cuyo contenido no tiene nada que tome el teclado, una página de texto, es él mismo una parada
  de Tab, para que una persona sin puntero pueda desplazarlo: las flechas de su eje mueven una línea, Page Up,
  Page Down y la barra espaciadora una página (Shift vuelve atrás), y Home y End llegan a sus extremos. Uno que
  contiene un control se alcanza por el control y no tiene parada propia. La parada se decide por el árbol,
  antes del layout, como la web debe decidirla al escribir la página, así que una vista cuyo contenido cabe
  también es una parada, igual en los dos destinos. *Desde 0.3.0-preview.2*.
- La hidratación adopta los marcadores `data-eq-*` del framework del árbol del cliente, porque el SSR
  no puede conocer identidades del lado del cliente, y las pasadas posteriores encuentran sus
  elementos por ellos.

## CustomScrollView y SliverList: un scroll de listas

*Desde **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="class CustomScrollView" src="src/eQuantic.UI.Components" -->

Una vista de desplazamiento compuesta de slivers a lo largo de un eje. Los coloca en orden, cada uno después de las extensiones de los anteriores. Cada sliver construye solo lo que muestra, más `cacheExtent` puntos más allá de cada borde (250 por defecto). El contenido conserva la extensión completa de cada sliver, así que la barra de desplazamiento es correcta.

`SliverList(count, itemBuilder, itemExtent: …)` o `SliverList(count, itemBuilder, itemExtentBuilder: i => …)`: exactamente una de las dos extensiones, o lanza una excepción. Construye solo los elementos a la vista y la caché a su alrededor, y los encuentra por aritmética sobre las extensiones que la app declara. Nunca mide un elemento.

Los slivers no tienen factory. Se escriben con `new`, como las partes de un protocolo, igual que los delegates de layout.

```csharp
// Two lists in one scroll view: a fixed extent, then an extent that depends on the item.
CustomScrollView(
    slivers:
    [
        new SliverList(count: 5_000, itemBuilder: i => RowFor(i), itemExtent: 44),
        new SliverList(count: 800, itemBuilder: i => SectionFor(i),
            itemExtentBuilder: i => i % 10 == 0 ? 64 : 40),
    ],
    width: SizeValue.Fill,
    height: SizeValue.Fill,
    cacheExtent: 250)
```

El sliver propio de una app deriva de `Sliver` e implementa el protocolo:

```csharp
// An app's own sliver: it states its geometry, then builds what that geometry says is shown.
public sealed class Banner : Sliver
{
    private const float Extent = 120;

    public override SliverGeometry Layout(SliverConstraints constraints, SliverContext context) =>
        new(ScrollExtent: Extent,
            PaintExtent: Math.Clamp(Extent - constraints.ScrollOffset, 0, constraints.RemainingPaintExtent),
            FirstBuilt: 0, LastBuilt: 0);

    public override VisualNode Build(SliverConstraints constraints, SliverContext context) =>
        Box(new BoxStyle { Width = SizeValue.Fill, Height = SizeValue.Fixed(Extent), Background = context.Theme.Surface },
            Text("Welcome"));
}
```

- `SliverGeometry Layout(SliverConstraints, SliverContext)` declara la extensión del sliver y lo que construye.
- `VisualNode Build(SliverConstraints, SliverContext)` lo construye.
- `SliverConstraints(ScrollOffset, Overlap, RemainingPaintExtent, RemainingCacheExtent, ViewportExtent, CacheExtent)` es lo que la vista entrega. `Overlap` es cuánto del inicio del viewport mantienen cubierto las cabeceras fijadas antes del sliver: una cabecera propia que se fija queda debajo de ellas al fijarse en ese valor.
- `SliverContext(Theme)` se entrega junto a las constraints a todo `Layout` y `Build`, el mismo para todos los slivers de la vista: el tema en el que la vista construye, del que la extensión de un sliver puede depender, como la altura de la toolbar de una barra es la del tema. Un sliver que contiene otro llama a los suyos con el contexto que recibió, y uno que contiene varios entrega a cada uno un contexto propio ([abajo](#un-sliver-propio-que-contiene-varios)).
- `SliverGeometry(ScrollExtent, PaintExtent, FirstBuilt, LastBuilt, MaxScrollObstructionExtent, Inner)` es lo que el sliver responde. `MaxScrollObstructionExtent` es cuánto del inicio del viewport mantiene cubierto el sliver por mucho que la vista se desplace (una cabecera fijada responde su `minExtent`), y la vista lo suma al `Overlap` de los slivers siguientes. `Inner` son las geometrías de los slivers que un grupo colocó. Los tres últimos tienen valor por defecto, así que un sliver que no tiene ninguno no dice nada.

La vista solo construye de nuevo cuando el rango construido de un sliver se mueve, también el de uno dentro de un grupo.

`ListView` es un `CustomScrollView` de un solo `SliverList`.

La diferencia con Flutter: el protocolo corre en la pasada de build de la vista de desplazamiento, a partir del desplazamiento y del viewport que informa el frame realizado, no en el layout. Una lista cuyos elementos se miden solos no está soportada. Una caja que se mide sola, de una en una entre las listas, es un [`SliverToBoxAdapter`](#slivertoboxadapter-una-caja-tan-alta-como-su-contenido).

### El ancho que recibe un sliver

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="eQuantic.UI.Components.SliverConstraints.CrossAxisExtent.get -> float" src="src/eQuantic.UI.Components" -->

`SliverConstraints` lleva `CrossAxisExtent` como último miembro: el ancho, a través del eje de desplazamiento, en que la vista dispone el contenido, que es el espacio dentro del scroller, sin la barra de desplazamiento que ocupa espacio. Un sliver que contiene otros les pasa el suyo, `constraints.CrossAxisExtent`.

## SliverGrid: una cuadrícula que construye solo las filas a la vista

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class SliverGrid" src="src/eQuantic.UI.Components" -->

`SliverGrid(count, gridDelegate, itemBuilder)` es una cuadrícula de `count` baldosas de un solo tamaño en un `CustomScrollView`, junto a otros slivers. Construye solo las filas a la vista y en el caché que las rodea, así que diez mil baldosas cuestan las filas que una persona puede ver, donde un `Grid` guarda un nodo por cada baldosa que recibe. El delegate dice cuántas columnas hay y de qué tamaño es una baldosa. El builder crea la baldosa de un índice y solo se le pide por los índices de las filas que se construyen. Se escribe con `new`, como los demás slivers.

```csharp
// A list, then a grid of photos: each builds only what is in view.
CustomScrollView(
    slivers:
    [
        new SliverList(count: recent.Count, itemBuilder: i => RecentRow(recent[i]), itemExtent: 56),
        new SliverGrid(photos.Count,
            new SliverGridDelegateWithMaxCrossAxisExtent(maxCrossAxisExtent: 200, mainAxisSpacing: 8,
                crossAxisSpacing: 8, childAspectRatio: 4f / 3),
            i => PhotoTile(photos[i])),
    ],
    width: SizeValue.Fill,
    height: SizeValue.Fill)
```

Dos delegates, con los nombres que tienen los de Flutter, responden las columnas:

| Delegate | Columnas |
|---|---|
| `SliverGridDelegateWithFixedCrossAxisCount(crossAxisCount, …)` | esa cantidad, repartiéndose el ancho |
| `SliverGridDelegateWithMaxCrossAxisExtent(maxCrossAxisExtent, …)` | las menos que mantienen toda baldosa no más ancha que el máximo, y al menos una |

```csharp
// Three columns sharing the width, square tiles, 8 points between them.
new SliverGrid(icons.Count,
    new SliverGridDelegateWithFixedCrossAxisCount(crossAxisCount: 3, mainAxisSpacing: 8, crossAxisSpacing: 8),
    i => IconTile(icons[i]))
```

Ambos reciben, tras el primer argumento, `mainAxisSpacing` y `crossAxisSpacing` (los puntos entre dos filas y entre dos columnas, 0 por defecto), `childAspectRatio` (el ancho de una baldosa sobre su alto, 1 por defecto) y `mainAxisExtent` (el alto de una baldosa, que gana a la proporción cuando se da, `null` por defecto). Una cuenta menor que uno, un espaciado negativo o no finito, una proporción igual o menor que cero, una extensión negativa y un máximo igual o menor que cero lanzan una excepción donde se escriben, y un `count` negativo también.

**La baldosa.** Las columnas se reparten lo que los espaciados dejan del ancho. Con `n` columnas, `W` puntos de ancho y `s` puntos entre dos columnas, una baldosa mide `(W − (n − 1)s) / n` de ancho, y tanto de alto como `mainAxisExtent`, o como su ancho sobre `childAspectRatio`. El delegate de extensión máxima toma `n = max(1, ceil((W + s) / (M + s)))`, con `M` el máximo, las menos columnas cuya baldosa no es más ancha que `M`: en 630 puntos, con un máximo de 200 y 10 puntos entre dos columnas, dibuja cuatro columnas de 150. Cada baldosa mide exactamente eso, devuelva lo que devuelva el builder.

**La ventana.** Una ventana son filas enteras, desde la primera baldosa de la primera fila al alcance hasta la última de la última, así que un desplazamiento nunca mueve una baldosa a otra columna. La extensión de desplazamiento de la cuadrícula es la de todas las filas, así que la barra mide la cuadrícula entera, y la vista solo construye de nuevo cuando cambian las filas que construye.

**El ancho.** Contar columnas exige el ancho en que la vista las dispone, `SliverConstraints.CrossAxisExtent`. La vista informa el tamaño de su viewport cuando se conoce, y hasta entonces la extensión es el `Width` fijo de la vista, o si no 800 puntos: la primera ventana se construye contra eso, también en una página servida antes de que el navegador midiera nada, y el cliente corrige la cuenta en su primer frame.

**Un delegate propio.** Derive de `SliverGridDelegate` y responda un `SliverGridLayout` a partir de las constraints y del contexto. Se le consulta cada vez que la cuadrícula hace layout, y corre en todo destino como los dos anteriores. Un layout sin ninguna columna, o con un paso menor que la baldosa, se rechaza diciendo lo que respondió el delegate, así que cuente al menos una columna por estrecha que sea la vista:

```csharp
// A delegate of its own: two columns on a narrow view, four on a wide one.
public sealed class ByBreakpoint : SliverGridDelegate
{
    public override SliverGridLayout GetLayout(SliverConstraints constraints, SliverContext context)
    {
        var columns = constraints.CrossAxisExtent < 600 ? 2 : 4;
        var tile = Math.Max(0, constraints.CrossAxisExtent - 8 * (columns - 1)) / columns;
        return new SliverGridLayout(columns, MainAxisStride: tile + 8, CrossAxisStride: tile + 8,
            ChildMainAxisExtent: tile, ChildCrossAxisExtent: tile);
    }
}
```

**De derecha a izquierda.** La web empieza una fila en el inicio de la lectura. Photon dibuja toda fila desde la izquierda, como todo su layout hasta la [#197](https://github.com/eQuantic/equantic-ui/issues/197).

Las diferencias con Flutter. El delegate de extensión máxima cuenta `ceil((W + s) / (M + s))` columnas, donde Flutter 3.50.3 cuenta `ceil(W / (M + s))` y no limita nada: en el último espaciado por debajo de cada múltiplo de `M + s`, el múltiplo incluido, Flutter dibuja baldosas más anchas que el máximo que su nombre declara, y en el caso de 630 puntos de arriba dibuja tres columnas de 203,33. Sin espaciado las dos cuentas son una. Y, como en todo sliver, la ventana se halla en la pasada de build de la vista de desplazamiento, no en el layout.

## SliverToBoxAdapter: una caja tan alta como su contenido

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class SliverToBoxAdapter" src="src/eQuantic.UI.Components" -->

`SliverToBoxAdapter(child)` pone cualquier caja entre los slivers de un `CustomScrollView`: un campo de búsqueda, una nota, una imagen con su leyenda. La caja ocupa todo el ancho de la vista y es tan alta como lo que contiene, y usted no declara ningún alto. Los slivers que la siguen empiezan donde ella termina, y la acompañan cuando cambia de tamaño: una imagen que carga, una sección que se abre, una ventana que se estrecha.

```csharp
// Una nota entre dos listas. Nadie dice cuánto mide de alto.
CustomScrollView(
    slivers:
    [
        new SliverList(count: waypoints.Count, itemBuilder: i => WaypointRow(waypoints[i]), itemExtent: 56),
        new SliverToBoxAdapter(Column(gap: Space.S3, children: [Text(note.Title, TypeRole.Title), Text(note.Body)])),
        new SliverList(count: sightings.Count, itemBuilder: i => SightingRow(sightings[i]), itemExtent: 40),
    ],
    width: SizeValue.Fill,
    height: SizeValue.Fill)
```

**Lo que se está leyendo no se mueve.** Cuando cambia de tamaño una caja que está entera por encima del desplazamiento de la vista, el desplazamiento cambia con ella, así que la fila de arriba de la vista sigue arriba. Cuando la caja está a la vista, el desplazamiento se queda donde está, así que lo que se pulsó sigue bajo el puntero. En la web ningún frame muestra el contenido movido. Photon dibuja un frame con el contenido movido y lo repone en el siguiente.

**Sigue construida.** La caja se construye siempre que se construye su padre, esté donde esté el desplazamiento, así que lo que se escribió en ella está ahí a la vuelta. Un `SliverMainAxisGroup` fuera de la vista y de su caché no construye nada, tampoco sus cajas, y sigue contando su último alto. Para muchos elementos use un `SliverList`, que construye solo los que están a la vista.

**El primer build.** Un alto se conoce cuando la caja ya pasó por el layout, y hasta entonces cuenta como 0. Una página servida antes de que el navegador midiera nada contiene la caja entera y construye los slivers que la siguen como si ella no estuviera, lo que da algunas filas más de las que se ven y nunca menos, y el cliente lo corrige en su primer frame.

**Su key.** Donde se insertan o se quitan slivers antes de una caja, dele una `key` a la caja. Su alto y su estado siguen a la key, y sin key siguen la posición de la caja entre los slivers.

### Un sliver propio que contiene varios

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="eQuantic.UI.Components.SliverContext.At(int index" src="src/eQuantic.UI.Components" -->

Un sliver propio de la app que contiene más de uno entrega a cada uno su propio contexto, `context.At(index, sliver)`, en `Layout` y en `Build`. Ahí guarda la vista el alto de una caja, así que dos cajas con el mismo contexto compartirían un solo número, y la vista lo rechaza con una excepción que nombra la llamada. `SliverMainAxisGroup` ya lo hace.

```csharp
// Un sliver que muestra uno de los dos que contiene: cada uno en su propio lugar, así que cada caja conserva su alto.
public sealed class Either(bool first, Sliver one, Sliver other) : Sliver
{
    private Sliver Shown => first ? one : other;
    private int Index => first ? 0 : 1;

    public override SliverGeometry Layout(SliverConstraints constraints, SliverContext context) =>
        Shown.Layout(constraints, context.At(Index, Shown));

    public override VisualNode Build(SliverConstraints constraints, SliverContext context) =>
        Shown.Build(constraints, context.At(Index, Shown));
}
```

Las diferencias con Flutter. Cuando una caja cambia de tamaño por encima del desplazamiento, el adapter de Flutter deja que lo que se está leyendo salte por la diferencia, y aquí no se mueve. Un ancho que la caja declara vale, donde Flutter estira la caja por encima de él. Y, como la ventana de todo sliver se halla en la pasada de build de la vista de desplazamiento, un alto llega un build después del primer layout de la caja.

## SliverPersistentHeader, SliverMainAxisGroup y SliverAppBar: cabeceras que se fijan y se contraen

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class SliverAppBar" src="src/eQuantic.UI.Components" -->

Tres slivers de un `CustomScrollView` para las dos cosas que pide toda pantalla de detalle y toda lista agrupada: una barra de app que se contrae en una toolbar fijada, y una cabecera de sección que se queda encima de su propia sección y es empujada fuera al final de ella. Corren en la web y en Photon, y se escriben con `new`, como `SliverList`.

```csharp
CustomScrollView(slivers:
[
    new SliverAppBar(
        title: "Field guide",
        actions: [IconButton(Icon(Icons.Search), "Search")],
        flexibleSpace: new FlexibleSpaceBar(background: Image("/guide/cover.jpg", width: 1200, height: 400)),
        expandedHeight: 200,
        pinned: true),
    .. families.Select(family => new SliverMainAxisGroup(
    [
        new SliverPersistentHeader(SectionTitle(family.Name), maxExtent: 40, pinned: true),
        new SliverList(family.Species.Count, i => SpeciesRow(family.Species[i]), itemExtent: 56),
    ])),
])
```

**`SliverPersistentHeader(child, maxExtent, minExtent, pinned)`** ocupa `maxExtent` a lo largo del eje. Fijada, se contrae hasta `minExtent` a medida que la vista se desplaza y se queda en el inicio del viewport, bajo las cabeceras anteriores. Sin fijar, se contrae y después se va con el contenido. `minExtent` vale `maxExtent` por defecto, una cabecera que no se contrae. Las extensiones las declaras tú, como las de un `SliverList`: el sliver nunca mide a su hijo. Una extensión por debajo de cero, o un `minExtent` por encima de `maxExtent`, lanza una excepción donde se escribe.

**`SliverMainAxisGroup(slivers)`** es una sección: sus slivers colocados uno tras otro desde su inicio. Una cabecera fijada en ella se queda encima de los slivers del propio grupo y se suelta cuando el grupo termina, así que la cabecera de la sección siguiente ocupa su lugar. Un grupo que queda entero antes o después de lo visible y de la caché no construye nada, así que una lista larga de secciones cuesta solo las que están al alcance.

**Una cabecera de sección se fija bajo la barra** sin ningún argumento tuyo. Cada sliver recibe el `Overlap` de las cabeceras fijadas antes que él, y una cabecera se fija en él: en el ejemplo la cabecera de la familia se detiene bajo la toolbar de la barra, no detrás.

**`SliverAppBar(title, leading, actions, flexibleSpace, expandedHeight, pinned, style, headingLevel)`** es una barra de app que se contrae. Ocupa `expandedHeight`, o la altura de su toolbar cuando esta es mayor, y se contrae hasta la toolbar. La toolbar, el espacio `leading` y las acciones, se queda arriba de la vista mientras la barra se contrae, y se va con el final de la barra cuando esta no está fijada. La altura de la toolbar, el relleno de la barra, su elevación una vez contraída y el aspecto del título vienen del slot de navegación del tema, como los de un `AppBar`, con `style` encima. Fijada, la barra se queda una vez contraída; sin fijar, se desplaza fuera.

La barra tiene UN título, `title`, y es un solo encabezado en cada fase de la contracción, el de nivel 1 de la pantalla salvo que `headingLevel` diga otro. Con un espacio flexible, se dibuja en el inicio inferior de la barra expandida, a `expandedTitleScale` veces su tamaño, y se encoge hacia la toolbar a medida que la barra se contrae. Sin uno, se queda en la toolbar. La toolbar es una cabecera fijada anidada en la de la barra, así que se queda arriba por layout y no por un aspecto: sus botones están donde se dibujan, para un puntero y para un lector de pantalla por igual.

**`FlexibleSpaceBar(background, collapseMode, expandedTitleScale)`** dice qué llena la barra detrás de la toolbar y cómo se mueve. El fondo se desvanece a medida que la barra se contrae, y `collapseMode` es cómo viaja mientras tanto:

| `CollapseMode` | El fondo |
|---|---|
| `Parallax` (el predeterminado) | sigue el desplazamiento a un cuarto de su velocidad |
| `Pin` | se va con la barra |
| `None` | se queda donde empieza la vista mientras la barra se contrae sobre él |

`expandedTitleScale` es 1.5 por defecto y nunca menor que 1: un título dibujado más pequeño expandido que contraído crecería a medida que la barra se contrae, así que una escala menor lanza una excepción. Un `FlexibleSpaceBar` es un objeto que la barra lee y no un nodo, y no recibe título propio.

El aspecto de una contracción es `BoxStyle.Collapsed`, un diff en el que la caja se mezcla a medida que su cabecera se contrae, sin reconstruir nada ([Estilos](Styling-es#una-caja-que-sigue-la-contracción-de-su-cabecera)). La barra lo usa en su título, su fondo y su sombra, y una cabecera que tú escribes lo usa en lo que dibujas en ella:

```csharp
new SliverPersistentHeader(
    Box(new BoxStyle { Background = theme.Surface, Collapsed = new StyleDiff { Elevation = 2 } }, SectionTitle("Herons")),
    maxExtent: 96, minExtent: 48, pinned: true)
```

El sliver propio de una app recibe el `SliverContext` de la vista junto a sus constraints, y lo pasa al sliver que contiene, o a [varios](#un-sliver-propio-que-contiene-varios) con un lugar para cada uno:

```csharp
// A sliver that wraps another: the context it was given goes down with the constraints.
public sealed class Framed(Sliver inner) : Sliver
{
    public override SliverGeometry Layout(SliverConstraints constraints, SliverContext context) =>
        inner.Layout(constraints, context);

    public override VisualNode Build(SliverConstraints constraints, SliverContext context) =>
        Box(new BoxStyle { Padding = EdgeInsets.All(8) }, inner.Build(constraints, context));
}
```

Las diferencias con Flutter. No hay `SliverPersistentHeaderDelegate` ni un builder del desplazamiento de encogimiento: Flutter reconstruye la cabecera en cada frame de desplazamiento, lo que aquí construiría de nuevo todos los slivers de la vista, así que el aspecto se declara y se sigue. Lo que un builder haría y un diff no, elegir otro hijo en un encogimiento o desvanecer por una curva, no se ofrece: dos capas con opacidades opuestas hacen lo primero. El fondo se desvanece de forma lineal a lo largo de toda la contracción, donde Flutter lo desvanece en la última altura de la toolbar. `floating` y `snap`, una barra que vuelve ante cualquier desplazamiento hacia el inicio, llegan en sus propias versiones (#2158, #2159).

El `AppBar` que no es un sliver ya no recibe `Scrolled`: sigue a la cabecera en la que está ([Upgrading](Upgrading#to-030-preview2)).

## TreeView: un árbol que recorre el teclado

*Desde **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="class TreeView" src="src/eQuantic.UI.Components" -->

Una jerarquía que la app tiene, o que carga a medida que la persona la abre: las carpetas de un
workspace, los archivos de un repositorio. Cada `TreeNode` tiene una `Key`, única en el árbol, y un
`Label`; trae sus `Children` cuando la app los tiene, e `IsLeaf` cuando nunca tiene ninguno. Un nodo cuyos
hijos no se dieron se carga la primera vez que se abre, mediante `loadChildren`.

```csharp
TreeView(
    roots: Top.Select(entry => new TreeNode(entry.Path, entry.Name)
    {
        Icon = entry.IsDirectory ? LucideIcons.Folder : LucideIcons.File,
        IsLeaf = !entry.IsDirectory,
    }).ToList(),
    selectedKey: _open,
    onPressed: node => SetState(() => _open = node.Key),
    loadChildren: async folder => (await ListFolder(folder.Key)).Select(Node).ToList(),
    label: "Repository",
    height: SizeValue.Fill)
```

- **Qué es de quién.** Los nodos y el actual (`selectedKey`, el único elemento leído como seleccionado)
  son de la app. Qué nodos están abiertos (a partir de `expandedKeys`), qué se cargó y dónde está el
  teclado son del árbol. Una pulsación, o Enter, informa el nodo mediante `onPressed`, y un nodo que
  puede tener hijos además se abre o se cierra, lo que se informa mediante `onToggled`.
- **Carga.** Mientras una carpeta carga, un elemento de carga queda debajo de ella; cuando la carga
  falla, un elemento lo dice, y pulsarlo carga de nuevo. Lo cargado se guarda por la clave del nodo, y
  los hijos que da la app ganan sobre ello: así una app que vuelve a leer su árbol tras un cambio
  muestra el cambio.
- **El teclado** es el patrón de árbol de WAI-ARIA, en una sola parada de Tab: Abajo y Arriba recorren
  los elementos visibles, Derecha abre un nodo y luego entra en él, Izquierda lo cierra y luego va al
  padre, Inicio y Fin, Re Pág y Av Pág, Enter pulsa, y escribir las primeras letras de una etiqueta (a
  menos de 700 ms entre sí) salta a ella. Moverse no cambia nada de la app, y una pulsación deja el
  teclado en el árbol.
- **Un lector de pantalla** oye un árbol cuyos elementos dicen su nivel, su lugar entre sus hermanos y
  si están abiertos y seleccionados: `role="tree"` y `treeitem`s con `aria-level`, `aria-posinset` y
  `aria-setsize` en la web, un outline en el Mac, y los mismos elementos en los puentes móviles.
- `revealPath` abre los ancestros de un nodo, cargándolos por el camino, y pone el teclado en él: pásale
  la ruta actual. Con una `height`, el árbol se desplaza y mantiene a la vista el elemento del teclado.

### Edición en el sitio, un menú por nodo, y una fila propia

```csharp
TreeView(
    roots: Roots,
    loadChildren: Load,
    label: "Repository",
    onRenamed: async (node, name) => await Files.RenameAsync(node.Key, name),
    onCreated: async (folder, name) => await Files.CreateAsync(folder.Key, name),
    edit: _edit,
    reload: _reload,
    busyKeys: _busy,
    menuBuilder: node => [new MenuItem("New file"), new MenuItem("Rename"), new MenuItem("Delete") { Destructive = true }],
    onMenuSelect: Choose)
```

- **Renombrar** con F2 en el nodo del teclado, o dando a `edit` un `TreeEditRequest(version, key)` (el "Renombrar"
  de un menú). Un campo queda donde estaba la etiqueta, con el texto seleccionado. Enter, o salir del campo, entrega
  el nombre (sin los espacios alrededor) a `onRenamed`. Escape, un nombre vacío o el mismo nombre cancelan. Enter y
  Escape devuelven el teclado al árbol.
- **Crear** con una petición cuyo `Creates` es verdadero: el nodo se abre, cargando si hace falta, y un campo queda
  el primero debajo de él, con el `Icon` de la petición. El nombre va a `onCreated`.
- **La tarea de la app.** Los dos callbacks devuelven una tarea. Mientras corre, el nodo está ocupado. Cuando
  termina, el árbol vuelve a leer la carpeta cambiada mediante `loadChildren`, y el cambio aparece solo. Una tarea
  que falla deja el árbol como estaba, y la app dice por qué.
- **Un menú por nodo.** `menuBuilder` da los elementos de un nodo cuando su menú se abre: un clic secundario, un
  dedo quieto, o la tecla de menú o Shift+F10 en el nodo del teclado. La elección llega a `onMenuSelect` con el nodo
  y el índice del elemento. Lo que hace es de la app. Tras un cambio propio (un borrado), da a `reload` un
  `TreeReloadRequest(version, keys)` y el árbol vuelve a leer esas carpetas.
- **Ocupado.** Un nodo en `busyKeys` queda atenuado y no acepta pulsación, menú ni edición. El teclado sigue
  pasando por él.
- **Una fila propia.** `rowBuilder` construye lo que una fila muestra tras su flecha, a partir de un
  `TreeRowState` (el nodo, su nivel, si está abierto, seleccionado y ocupado). El árbol conserva la fila: su
  sangría, su flecha, su fondo, su anillo de foco y lo que oye un lector. `style` recibe el `ListTheme` de la
  familia de las listas, puesto sobre el del tema: `TreeRowHeight`, `TreeIndent`, `TreePaddingX`, `TreeGap`,
  `TreeRowShape` y `TreeIconColor`, con el `QuietFill`, el `ChevronColor` y el `TitleColor` de la familia.

Una petición se atiende una vez por `Version`, como un `ScrollRequest`: sube la versión en cada nueva edición o
recarga.

### Mover un nodo

```csharp
TreeView(
    roots: Roots,
    loadChildren: Load,
    label: "Repository",
    onMoved: async move => await Files.MoveAsync(move.Node.Key, move.Parent?.Key, move.After?.Key),
    canMove: move => move.Parent?.Key != "archive")
```

- **Con el puntero.** Pulsa un nodo y arrástralo. Sobre la mitad central de una fila cae dentro de ese nodo, como
  su primer hijo; sobre el resto cae antes o después de él. Una línea en la sangría de la fila, o un anillo en la
  fila dentro de la que cae, dice dónde (`TreeDropColor` en el `ListTheme` de la familia de las listas, el anillo de
  foco del tema por defecto). Mantenlo un momento dentro de una carpeta cerrada y la carpeta se abre.
- **Con el teclado.** Espacio en el nodo del árbol lo toma, las flechas arriba y abajo lo pasan por cada lugar
  (antes, dentro y después de cada fila), Espacio o Enter lo sueltan, y Escape lo devuelve. Cada paso se le dice a
  un lector.
- **El nivel.** Entre el final de una carpeta abierta y la fila que la sigue, el nodo puede caer en más de un nivel.
  Arrastrado una sangría a la derecha, se vuelve el último hijo de la carpeta, y arrastrado de vuelta cae entre las
  filas menos profundas; la línea pasa a la sangría de ese nivel. Con el teclado, Derecha e Izquierda eligen ahí el
  nivel, y un lector oye dónde está el nodo entre sus hermanos: «README.md está en la posición 4 de 4 en src.»
- **Dónde cae.** `onMoved` recibe un `TreeMove`: el nodo, su nuevo padre (nulo en el nivel superior) y el hermano
  tras el que cae (nulo cuando cae primero). Moverlo en tus datos es cosa de la app. Mientras la tarea corre el nodo
  está ocupado, y después el árbol lee las dos carpetas de nuevo.
- **Lo que se rechaza.** El árbol nunca ofrece un lugar dentro de un archivo, ni dentro del propio nodo o de uno de
  sus descendientes. `canMove` rechaza más: un lugar que rechaza no se muestra ni recibe la suelta, y el teclado lo
  salta.

El vocabulario que tiene debajo está ahí para un compuesto propio: un `Navigable` con
`role: NavigableRole.Tree`, cuyas filas contienen `Pressable`s con `Role = PressableRole.TreeItem` y un
`TreePlace` (`Level`, `PositionInSet` y `SizeOfSet`, todos desde uno, los nombres del propio .NET), y
`Navigable.OnTextSearch` para la búsqueda al escribir. Una tecla escrita en un campo dentro de un `Navigable` es
del campo, y un `FocusNode` que sostiene el componente, entregado a un `Focus` alrededor del compuesto, le devuelve
el teclado con `RequestFocus()` cuando ese campo se cierra (ver [Foco: un componente sostiene el teclado](Interaction-es#foco-un-componente-sostiene-el-teclado)).
`TextEntry.SelectOnFocus` selecciona el texto de un campo cuando recibe el teclado. Un `Sortable` alrededor de
un `Navigable` empieza la ordenación por teclado en el elemento activo del compuesto, y en una lista que anida las
flechas pasan por los lugares dentro de sus elementos (`SortPlacement.KeyStep`).

Alcance (v1): un solo nodo seleccionado, sin virtualización, y sin comprobar un nombre mientras se escribe.

## Spreadsheet: la cuadrícula editable

Una hoja de cálculo con usabilidad de Excel, construida sobre el mismo principio que el
[Editor de código](CodeEditor-es): **el controlador lleva todo, los píxeles son aritmética**. Un
modelo en C# + un componente en C# se renderizan en Photon y en el DOM; el build del navegador
transpila exactamente las mismas fuentes.

**El motor** (`eQuantic.UI.Sheet`, un ensamblado propio que el SDK añade, compartido literalmente; un
archivo que nombra sus tipos dice `using eQuantic.UI.Sheet;`):

- `SheetDocument`: celdas dispersas (vacío es ausente), tamaños por fila y por columna, extensión
  lógica. `SetCell`/`SetRowHeight`/`SetColWidth` son el camino de carga y de previsualización,
  deliberadamente no deshacibles.
- `CellRef`/`SheetRange`: direccionamiento A1; selección ancla/foco en 2D. Las celdas se indexan por
  un long empaquetado (`row × 16384 + col`) porque un record struct es una clave inútil para un Map
  de JS, y un long porque la última celda de Excel, `XFD1048576`, se empaqueta más allá de un int.
- `SheetController`: la semántica de Excel como métodos. Flechas/Shift extienden, Ctrl+flecha salta
  al borde de los datos, Tab/Enter recorren (y dan la vuelta) dentro de una selección mientras el
  rectángulo queda quieto (celda activa ≠ foco de la selección, deliberadamente), varios rangos a la
  vez (`Ranges`, el activo al final, que es `Selection`), bandas de cabecera (`SelectRows` y
  `SelectCols` reciben un ancla, un foco y `add`), la región actual y la última celda en uso, el resumen
  de la barra de estado (`Summary`), insertar/eliminar/redimensionar fila/columna con deshacer/rehacer disperso basado en
  inversas, copiar/pegar TSV hablando el entrecomillado de Excel, y la **entrada**:
  `SheetController.Entry` es el motor del [editor de código](CodeEditor-es) sobre el texto de la celda
  en edición, en un lenguaje que no cierra pares (`SheetEntryLanguage`), así que la entrada tiene un
  cursor en cualquier lugar, una selección, movimientos por palabra, una composición y un deshacer
  propio, y un commit (`CommitEdit`) es un paso del deshacer de la hoja. `BeginEdit(seed, mode)` la abre
  en el modo Introducir de Excel (una flecha confirma y mueve) o en el modo Modificar (las flechas
  mueven el cursor); `EditMode` dice cuál y F2 alterna. `FillSelectionWithEntry` la escribe en cada
  celda de la selección, y `GoTo("B7:D9")` selecciona una celda, un rango, filas o columnas
  (`SheetReference`).
- `SheetKeymap`: el ÚNICO teclado. Escribir reemplaza (la entrada rápida de Excel), F2 edita en el
  sitio, Enter/Tab confirman y avanzan, Escape descarta, una flecha confirma y mueve en el modo
  Introducir, Alt+Enter (⌥↩) rompe la línea, Ctrl+Enter (⌘↩) llena la selección, Ctrl+; y Ctrl+Shift+;
  (⌃; y ⌘; en un Mac) escriben la fecha y la hora en la cultura de la página, Retroceso limpia la celda
  activa y la edita mientras Suprimir limpia la selección, Ctrl+G (⌃G) y, en Photon, F5 llevan el
  teclado a un cuadro de nombres, ⌘Z y ⌘⇧Z. En reposo tiene los atajos de selección de Excel en las dos
  tradiciones: Mayús+Espacio selecciona las filas del rango activo y Ctrl+Espacio (⌃Espacio en un Mac)
  sus columnas, Ctrl+A (⌘A) la región actual y luego la hoja, Ctrl+Fin (⌘Fin) va a la última celda en
  uso y Ctrl+Mayús+Fin se estira hasta ella, Alt+AvPág y Alt+RePág (⌥) mueven una pantalla de columnas,
  Ctrl+Retroceso (⌃Suprimir) vuelve a mostrar la celda activa, Ctrl+. (⌃.) recorre las esquinas del
  rango, Ctrl+Y (⌘Y) rehace, y Mayús+F8 entra en el modo de agregar, donde una pulsación agrega un
  rango, hasta Mayús+F8 o Escape; Enter tras una serie de Tabs baja a la columna donde empezó la serie.
  Cualquier otra tecla de una entrada es del motor de código, en la tradición del teclado. Escape en reposo suelta el Tab, así que el siguiente Tab sale de la
  cuadrícula, y cualquier otra tecla lo retoma. Ningún host lo llama: cada uno entrega la tecla al
  controlador, que responde por este keymap, así que el dialecto no puede bifurcarse. ⌘C/⌘X/⌘V solo los
  toma un host que entrega un portapapeles (Photon); en el navegador quedan para sus propios eventos de
  copiar, cortar y pegar, que llevan el mismo TSV, o el texto seleccionado de la entrada mientras se
  edita una celda.
- `ISheetSurfaceModel` (en `Primitives`, implementado por `SheetController`): todo lo que un host
  puede decirle al motor, una tecla con la convención del teclado, texto escrito, una composición, un
  puntero en un punto de las coordenadas de la propia superficie con su tipo (un ratón, un dedo, un
  lápiz), el foco y los eventos del portapapeles, y lo que le pregunta de vuelta: los cursores de la
  entrada, que el host pinta y hace parpadear, dónde está la entrada de texto de la plataforma
  (`InputBounds`: la celda activa, luego el cursor, donde un método de entrada abre su ventana), una
  petición del teclado (`FocusVersion`), y el aspecto del puntero en un punto (`CursorAt`: una cruz donde
  una pulsación agarraría el tirador de relleno, una I sobre el editor). La geometría también es del motor: el componente
  entrega `SheetController.Grid` (un `SheetGrid`, el scroll del viewport y las extensiones de las
  cabeceras) mientras construye, y el motor lee el scroll tal como está en el momento de la
  pulsación, a través de los ejes del documento como `TableSpans` (`SheetDocument.RowSpans`,
  `ColumnSpans`), así que una pulsación se convierte en la misma celda, el mismo estiramiento, la
  misma edición o el mismo relleno en los dos destinos, con cualquier desplazamiento.

**El componente** (`eQuantic.UI.Spreadsheets`, el assembly de la familia por encima de
`eQuantic.UI.Components`, que el SDK añade como añade los gráficos; una página escribe
`Spreadsheet(controller)`, la factory en alcance en todas partes, o nombra el tipo con
`using eQuantic.UI.Spreadsheets;`):

```csharp
var ledger = new SheetController(rows: 100_000, cols: 100);
ledger.Document.SetCell(new CellRef(0, 0), "Ledger");

Spreadsheet(ledger, height: SizeValue.Fill)
```

- **Una cuadrícula en dos ejes.** La hoja de cálculo es un `SheetSurface` sobre un
  [`TableView`](TableView-es): las cabeceras de columna son su primera fila fija, los números de fila
  su primera columna fija, y la celda (r, c) de la hoja es su celda (r + 1, c + 1). Cabeceras y
  celdas comparten un layout y un scroll, así que una celda empieza bajo la cabecera de su columna con
  cualquier ancho y cualquier desplazamiento, por construcción, y solo se construyen las celdas a la
  vista, en los dos ejes, hasta las 1 048 576 filas por 16 384 columnas de Excel. La rueda, un
  trackpad, un dedo y las barras de desplazamiento la desplazan; en una página que hace scroll, ocupa
  el espacio que la página muestra y hace scroll dentro de él. La columna de números de fila es tan
  ancha como el número más ancho que muestra, medido en la tipografía de la cabecera, así que se
  ensancha pasada la fila 9 999.
- **La celda activa se queda a la vista.** Una tecla que la mueve, un pegado, un relleno, un deshacer
  y un rehacer suben la versión de revelado del motor, y el componente le entrega al viewport una
  solicitud para revelar la celda activa libre de las cabeceras; una pulsación no revela nada, la
  celda está bajo el puntero. AvPág y RePág la mueven por las filas que la cuadrícula muestra bajo
  sus cabeceras.
- **Un arrastre sostenido hace scroll.** Una selección o un relleno arrastrado más allá de un borde
  de las celdas entrega su posición al scroll del viewport, que desplaza más rápido cuanto más allá
  del borde se sostiene, y el motor sigue a la cuadrícula mientras se mueve
  (`SheetController.Follow`), así que la selección sigue alcanzando las celdas que entran a la vista.
  La liberación o una cancelación lo detiene.
- **Las marcas.** Cada rango es un rectángulo, un relleno translúcido bajo un contorno, con la celda
  activa sin relleno dentro del rango activo; el anillo de la celda activa, la previsualización del
  relleno y el tirador de relleno también son marcas, todas dibujadas por la tabla por encima de las
  celdas, a partir de los rectángulos del motor, y recortadas donde pasan bajo una cabecera fija.
  Mientras la cuadrícula no tiene el teclado, los rangos y el anillo se dibujan atenuados. Una celda se construye
  solo a partir de su valor, sus líneas desde arriba cuando el valor tiene un salto de línea, así que
  un cambio de selección no vuelve a dar estilo a ninguna celda.
- **El cursor se desliza.** El anillo de la celda activa es una marca con clave y deslizamiento
  (`TableViewCell.Key` y `Glide`, el `AnimatedPositioned` de Flutter para una marca): una tecla o una
  pulsación que lo mueve lo lleva en la duración de estado del tema, y con movimiento reducido queda
  donde llega al instante.
- **Leída en voz alta.** Para un lector de pantalla la cuadrícula es una cuadrícula con el nombre de la
  hoja: las letras encabezan las columnas, los números encabezan las filas, una celda se lee con lo que
  guarda, las celdas de cada rango seleccionado están seleccionadas y la celda activa es la actual. Cada
  movimiento se anuncia de forma cortés con la dirección de la celda y lo que guarda ("B3, 14,02"; "C3, en
  blanco"), y Mayús+flechas anuncian el rango y su tamaño ("B3:C5, 3 filas por 2 columnas"), en el idioma
  de la página, esté donde esté el lector. Activar una celda con el lector la vuelve activa, y activar un
  encabezado selecciona su columna o su fila.
- **El editor de la celda** también es una marca, sobre las celdas que el motor dice que cubre: la
  celda activa, crecida a la derecha en columnas enteras mientras la línea más ancha de la entrada
  necesita espacio y hacia abajo en filas enteras mientras sus líneas lo necesitan, nunca más allá de
  los bordes de la vista, donde su texto se desliza para mantener el cursor a la vista. Dibuja la
  entrada en la tipografía de las propias celdas, la selección bajo el texto y una composición
  subrayada; una pulsación dentro coloca el cursor, un arrastre selecciona y un doble clic selecciona
  una palabra, y un doble clic en una celda en reposo la abre con el cursor donde cayó.
- **Cada carácter que un teclado escribe.** La hoja lee el texto por la propia puerta de texto de la
  plataforma, la que tiene el editor de código, y la conserva toda su vida, porque una composición
  muere cuando el teclado se mueve: una tecla muerta, los candidatos de un método de entrada, AltGr y
  el selector de emoji llegan a la celda, y la composición aparece en ella mientras se arma.
- **La barra de fórmulas y el cuadro de nombres** son componentes propios, colocados por la app,
  vistas del mismo controlador:

  ```csharp
  var bars = Row(gap: Space.S2);
  bars.Add(NameBox(ledger));
  bars.Add(new Flexible(FormulaBar(ledger), 1));
  page.Add(bars);
  page.Add(new Flexible(Spreadsheet(ledger, height: SizeValue.Fill), 1));
  page.Add(StatusBar(ledger));
  ```

  La barra muestra el valor de la celda activa en reposo y la entrada mientras se edita, el mismo
  documento que muestra el editor de la celda, así que las dos coinciden tecla a tecla; una pulsación
  en ella edita la celda desde ahí, y Enter, Tab y Escape devuelven el teclado a la cuadrícula. El
  cuadro muestra la dirección de la celda activa, o el tamaño de un arrastre (`5F x 3C`, en el idioma de
  la app); Enter va adonde se le dice, un texto que no nombra nada se conserva y se marca como inválido,
  y un globo bajo el cuadro dice que la referencia no es válida, en el idioma de la app: un lector de
  pantalla oye el cuadro como inválido, descrito por esas palabras, y las oye una vez cuando aparecen.
  Escribir de nuevo o Escape quita el globo, y Escape devuelve la dirección. La barra de estado, mientras la selección tiene dos o más celdas en
  uso, escribe su Recuento y, cuando algunas tienen un número, su Suma y su Promedio, cada celda contada
  una vez aunque la cubran varios rangos, en el idioma y la cultura de la app (`7,01` es un número en una
  página pt-BR), y lo dice mientras el modo de agregar está activo. Cada vista escucha al controlador (`Refreshed`), y una app que cambia el
  propio controlador llama a `controller.Refresh()`.
- **La selección de Excel**: una pulsación en una cabecera selecciona toda su fila o columna, un
  arrastre por las cabeceras estira la banda, Mayús+clic la estira desde la banda del ancla y
  ⌘/Ctrl+clic la agrega como rango; la esquina selecciona todo; una cabecera se resalta mientras un
  rango cruza su banda, y fuertemente mientras uno cubre toda su fila o columna. El motor lee las
  cabeceras, con sus modificadores, y dejan el teclado en la hoja, su única parada en el orden de
  tabulación. En las celdas, Mayús+clic estira desde el ancla sin mover la celda activa, un arrastre
  normal barre un rango, ⌘/Ctrl+clic agrega una celda y un arrastre con ⌘/Ctrl un rango. El último rango
  es el activo y tiene la celda activa: copiar, cortar, pegar, ⌘D/⌘R y el tirador de relleno actúan
  sobre él, y Suprimir y Ctrl+Enter sobre todos los rangos.
- **Un dedo** toca o desplaza, como en toda plataforma táctil: su pulsación no selecciona nada hasta
  que se levanta, su liberación selecciona la celda en la que empezó, y un desplazamiento que toma la
  cuadrícula no selecciona nada (el host le dice al motor que la pulsación le fue quitada). Arrastrar
  el tirador de relleno con el dedo llega con la pulsación larga.
- **El tirador de relleno**, el cuadradito de Excel en la esquina inferior derecha de la selección,
  arrastra una previsualización por el eje DOMINANTE y vierte el bloque de origen por él al soltar,
  embaldosando en fase con vuelta en las cuatro direcciones, como UN solo paso de undo. ⌘D/⌘R
  vierten hacia abajo y a la derecha por el mismo motor en el keymap compartido. La semántica del
  gesto (`BeginFill`/`UpdateFill`/`CommitFill`, `Fill`, `FillDown`, `FillRight`, `SelectTo`) vive en
  el controlador, así que los dos destinos rellenan de forma idéntica.
- **Redimensionar arrastrando**: el borde final de cada cabecera lleva un asidero `Draggable`
  invisible de 6dp (`Stack` + `Positioned`, `Follows = false`). Los movimientos previsualizan
  directamente en el documento (`SetColWidth`/`SetRowHeight`); al soltar se rebobina la
  previsualización y se asienta todo el gesto como UN `Controller.Resize` deshacible. Los suelos
  (`MinColWidth` 24, `MinRowHeight` 14) mantienen agarrable una astilla, acotados en el componente,
  no en el `Min`/`Max` del nodo (esos reconstruyen a mitad del arrastre).
- **Los colores vienen de la ranura de hoja del tema.** `IAppTheme.Sheet` responde un `SheetTheme`
  cuyos miembros son todos opcionales (las líneas de la cuadrícula, el fondo y el texto de las
  cabeceras, su sombreado de selección y el resalte de la banda entera, el fondo y el texto de las
  celdas, el relleno y el contorno del rango, el contorno activo, el relleno y el contorno atenuados de
  una cuadrícula sin el teclado, la previsualización del relleno y el tirador); un miembro que la ranura deja fuera
  se toma de los colores base del tema, así que un tema que nunca pensó en hojas dibuja una, y la
  ranura llega al navegador en el JSON del tema:

  ```csharp
  public SheetTheme? Sheet => new() { Gridline = BorderStrong, RangeFill = FocusRing.WithOpacity(0.12f) };
  ```

  Una hoja que calcula también nombra `References`, los tonos en que se dibujan las referencias de una fórmula mientras
  se edita (un tema que no nombra ninguno recibe tonos derivados de sus series de datos). Los modos de la entrada son
  Enter, Editar y, desde 0.3.0-preview.2, Señalar, en el que una flecha o un clic escribe una referencia; F2 sale de él y
  F4 alterna las anclas de una referencia. Véase [Formulas](Formulas-es).
- Conexión de la interacción: los dos hosts entregan los eventos de la plataforma al modelo y no
  deciden nada. El host nativo entrega pulsaciones, movimientos, teclas, texto, el texto marcado de una
  composición y su portapapeles, pinta los cursores de la entrada y ancla la ventana de un método de
  entrada donde el modelo dice; el descenso web (`lowerSheetSurface`), un div con `role="grid"` y
  `user-select: none` (un arrastre de selección pinta la banda, no el barrido azul del navegador),
  guarda la puerta de texto de la superficie de código, un textarea que es la parada de la hoja en el
  orden de tabulación y lee `beforeinput`, los eventos de composición y los propios eventos de copiar,
  cortar y pegar del navegador, toma del `keydown` solo lo que el keymap reclama (nunca las teclas de
  recargar del navegador), y entrega al modelo los eventos de puntero con su tipo y el recuento de clics
  de la plataforma, capturados hasta que se levanta la pulsación.
- **Cursores de puntero**: los asideros de redimensionado dicen col-resize/row-resize a través de
  `BoxStyle.Cursor`, el espejo del `cursor` de CSS que la web emite y Photon registra como una
  `CursorRegion`; el tirador de relleno dice crosshair porque el motor lo dice (`CursorAt`), en los
  dos destinos.

### Una celda guarda el valor que significa

*Desde **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="interface ISheetCalculator" src="src/eQuantic.UI.Sheet" -->

Una celda guarda lo que se escribió (la barra de fórmulas lo muestra) y,
a su lado, el valor que eso significa: un número, un texto, un booleano, una fecha o un error. El valor se
lee UNA vez, cuando se escribe la entrada, en la cultura en que corre la app, con las reglas del propio .NET y como lo
lee Excel, y sigue siendo lo que se leyó si la cultura cambia después. El navegador lee cada entrada exactamente como
el servidor.

```csharp
var ledger = new SheetController(rows: 100_000, cols: 100);
ledger.Document.SetCell(new CellRef(0, 0), "1,000");

SheetValue amount = ledger.Document.GetValue(new CellRef(0, 0)); // the number 1000 in en-US
string shown = ledger.Document.Shown(new CellRef(0, 0));          // what the cell draws: "1,000"
```

- **Qué significa una entrada.** `1,000` es mil en `en-US` y `7,01` es texto allí, porque un separador de miles solo
  vale donde separa grupos completos como los escribe la cultura; en `pt-BR` `7,01` es un número y `7.01` es texto. Un
  `%` al final divide entre cien (`50%` es 0,5). Una fecha o una hora que la cultura lee es una fecha (una hora sola es
  una fracción de día). Las palabras de la cultura para verdadero y falso, en cualquier caja, son booleanos: el
  componente entrega al motor las palabras de las cadenas del SDK, en cada idioma que tiene. Los siete códigos de error
  de Excel (`#NULL!`, `#DIV/0!`, `#VALUE!`, `#REF!`, `#NAME?`, `#NUM!`, `#N/A`) son errores. Lo demás es texto, y una
  entrada vacía no guarda valor.
- **El documento.** `SheetDocument.GetValue(cell)` responde el valor y `GetCell(cell)` sigue respondiendo la entrada.
  `SetValue(cell, input, value)` es el camino de carga de una importación que ya conoce sus valores, los resultados en
  caché de un libro, por ejemplo; como `SetCell`, no se puede deshacer, mientras que una edición por el controlador sí,
  y su deshacer devuelve el valor que se leyó, no uno leído de nuevo. `Reader` es el `SheetValueReader` que lee las
  entradas, y `Shown(cell)` es lo que la celda dibuja.
- **Un calculador se conecta.** `ISheetCalculator` es la costura que usa un motor de fórmulas, y el paquete opcional
  [`eQuantic.UI.Sheet.Formulas`](Formulas-es) la implementa. `Claims(input)` dice si una entrada es de las que calcula,
  `Bind(cell, input)` oye toda entrada que el documento guarda, `Evaluate(cell, document)` responde el valor de lo que
  enlazó y `Dependents(changed)` nombra, una vez cada una y en el orden de evaluarlas, las celdas cuyos valores siguen a
  cualquiera de las cambiadas. Entrégalo al controlador, `new SheetController(calculator: new FormulaCalculator())`, o
  asígnalo a `SheetDocument.Calculator`: el documento enlaza cada escritura, recalcula una vez por paso, y una celda
  reclamada muestra su valor como lo escribe el formato General de Excel, mientras su entrada sigue en la barra de
  fórmulas. Referencias, orden y ciclos son del calculador; el motor solo guarda los valores. Sin calculador, `=7*6` es
  el texto que se escribió.
- **Una celda dibuja el tipo de su valor.** Números y fechas quedan al final de la celda, el texto al principio,
  booleanos y errores en el medio. Un texto más ancho que su celda corre sobre las celdas vacías que le siguen en la
  fila, sin línea de cuadrícula encima, y se corta en la primera que guarda algo; las celdas cubiertas siguen leyéndose
  como vacías para un lector de pantalla. Un número o una fecha más ancho que su columna muestra `#` repetido a lo ancho
  de la columna, y ensancharla muestra el número de nuevo.
- **El controlador de relleno continúa una serie.** Los números siguen el paso de su tendencia lineal, un número solo se
  copia, una fecha sigue de a un día (dos o más, por su paso), un día de la semana o un mes sigue por los nombres de la
  propia cultura, completos o abreviados, y un texto que termina en un número sigue contando (`Item 1`, `Item 2`); los
  números escritos como porcentaje siguen siendo porcentaje (`10%`, `20%`, luego `30%`), y lo demás se copia. Mantener
  Ctrl (⌥ en un Mac) al soltar intercambia la serie y la copia. Un relleno hacia arriba o hacia la izquierda cuenta
  hacia atrás, mientras que Ctrl+D y Ctrl+R siguen copiando. Arrastrar el controlador de vuelta hacia dentro de la
  selección sombrea las celdas que deja y las borra al soltar, en un paso del deshacer. Un doble clic en el controlador
  rellena hacia abajo hasta la última fila de los datos de la columna junto a la selección (la izquierda, o la derecha
  cuando la izquierda está vacía allí): `SheetController.FillToData()` es el mismo movimiento para un host sin ratón.
- **AutoComplete.** En una entrada, escribir el comienzo de un texto que la columna ya guarda en las celdas de arriba y
  de abajo, sin hueco, muestra el resto seleccionado tras el cursor cuando es la única coincidencia; seguir escribiendo
  lo reemplaza, Retroceso lo quita y Enter o Tab escribe el texto entero. Un comienzo que coincide con varios textos, y
  un número, no ofrecen nada.
- **La barra de estado lee valores.** Una celda cuenta como número cuando su valor es un número o una fecha, así que
  `1,000` suma mil en una página `en-US` y `7,01` es texto allí.

La visualización de un número (un formato, una moneda) no está en esta versión: `R$ 10` y `$10` siguen siendo texto
hasta que lleguen los formatos de [#988](https://github.com/eQuantic/equantic-ui/issues/988).

Alcance: fórmulas solo con el paquete opcional [Formulas](Formulas-es), sin formato por celda, sin combinaciones, sin paneles congelados; el
editor no rompe una línea en el borde de la vista hasta que lleguen las filas con ajuste. Las
suites de controlador, de edición y de componente recorren la cuadrícula a través del host; el gemelo
transpilado corre los mismos movimientos bajo vitest, más especificaciones de superficie web con
eventos de DOM reales.

### Un calculador tuyo calcula un paso

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="void Recalculate(SheetRecalculation step)" src="src/eQuantic.UI.Sheet" -->

`Evaluate` y `Dependents` son ahora un solo miembro, `Recalculate(step)`. El documento lo llama una vez por paso, y el
calculador entrega cada valor con `step.Hold(cell, value)`: el de las celdas que el paso escribió aún sin valor
(`step.Written`, `step.Owed(cell)`) y el de cada celda cuyo valor sigue a una de esas, cada una después de las que lee.
`step.Now` es el momento del paso. Lo que sustituyó, lado a lado, está en
[Upgrading](Upgrading#a-calculator-of-your-own-computes-a-step-in-recalculate).

### Una fecha o una hora en las formas que lee Excel

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class SheetMomentReader" src="src/eQuantic.UI.Sheet" -->

Una celda, un criterio y una función que recibe un texto leen una fecha o una hora como Excel, en el orden de la cultura, con
los nombres de sus meses y sus palabras para la mañana y la tarde:

| escrito en `en-US` | guarda |
|---|---|
| `1/31/2024`, `2024-01-31`, `31 Jan 2024`, `January 31, 2024` | 31 de enero de 2024 |
| `1/31/29`, `1/31/30` | 31 de enero de 2029, 31 de enero de 1930 |
| `Jan 2024`, `1/2024` | 1 de enero de 2024 |
| `1:30 PM`, `13:30` | la una y media de la tarde |
| `25:00`, `0:90` | veinticinco horas, una hora y media |
| `January 31 2024`, `1:30PM`, `Wednesday, January 31, 2024` | el texto escrito: sin coma, sin espacio, con el día de la semana |

Lo que escribe la cultura de la página se lee de vuelta en ella, con sus caracteres, sus marcas y su reloj:
`2024年1月31日` en japonés, `31.1.2024 13.30` en finés. Un código que no es una fecha, `A10-12`, es texto.

Un mes y un número son un año donde la cultura escribe el día antes del mes y el mes antes del año, `ene/24` en `es-ES`, y un
día en cualquier otra, `Jan 24` en `en-US`. Una fecha escrita sin año es del año en curso en el reloj de la máquina.

### Copiar una fórmula

*Desde **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="public bool MoveRange" src="src/eQuantic.UI.Sheet" -->

Una copia pone en el portapapeles lo que muestran las celdas copiadas: una celda con `=A1` y A1 en 7 pone `7`, y una hoja
sin calculadora copia el texto de las celdas tal como se escribió. La hoja también recuerda lo que copió, así que un pegado dentro de
ella escribe las fórmulas con las referencias relativas movidas y las ancladas mantenidas (`#REF!` fuera de la
cuadrícula), mientras que el texto pegado desde otra aplicación se escribe tal como se tecleó. Véase [Formulas](Formulas-es).

### Insertar, eliminar y copiar al tamaño de Excel

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="public bool Insert(SheetAxis axis" src="src/eQuantic.UI.Sheet" -->

`SheetController.Insert` y `Delete` responden si hicieron algo. Una inserción que empujaría una celda con contenido más allá
de la última fila o columna de la hoja no cambia nada y responde `false`, como Excel la rechaza, y la aplicación lo dice con
sus propias palabras:

```csharp
var sheet = new SheetController(rows: 1_048_576, cols: 16_384);
var inserted = sheet.Insert(SheetAxis.Cols, at: 0); // false cuando XFD guarda algo
```

Una eliminación toma las líneas que tiene la hoja, así que una banda que pasa de la última termina en ella. Deshacer
cualquiera de las dos devuelve las celdas, las líneas y sus tamaños. Una hoja nunca es mayor que la de Excel, 1.048.576
filas por 16.384 columnas.

Una copia cuesta lo que guarda la selección, sea cual sea el tamaño de la hoja. Una selección que llega a la última fila o
columna, una columna entera o ⌘A, se escribe en el portapapeles hasta su última celda en uso, como la escribe Excel, y un
pegado en la misma hoja sigue cubriendo toda la selección y vacía las celdas donde caen las vacías. Una celda vacía se copia
como una línea vacía, así que pegarla limpia una celda. Un corte se gasta con su primer pegado, también en una hoja sin
calculadora.

## Sortable: listas que un puntero pone en orden

*Desde **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="class Sortable" src="src/eQuantic.UI.Primitives" -->

Un `Sortable` es una lista cuyos `SortableItem`s un puntero pone en orden a lo largo de su `axis`, y las listas
que comparten un `group` toman los elementos de las otras, incluida una vacía: las columnas de un tablero. Los
dos nodos marcan a su hijo y no añaden caja, así que la lista se dispone como la escribiste.

```csharp
Sortable(
    Column(gap: Space.S2, children: [.. cards.Select(card => SortableItem(Card(card), card.Id))]),
    id: "todo",
    onDropped: drop => SetState(() => Move(drop.Item, drop.To, drop.Index)),
    group: "board",
    onHovered: drop => SetState(() => _landing = drop),
    accepts: drop => !drop.Item.StartsWith("locked", StringComparison.Ordinal))
```

- **La soltada es tuya.** `onDropped` entrega un `SortDrop`: el id del elemento, la lista que dejó (`From`),
  la lista donde cae (`To`) y la posición que toma ahí, contada en esa lista sin él, así que moverlo es
  "sacarlo e insertarlo en `Index`". Nada se reordena a tus espaldas; el siguiente build muestra adónde fue.
- **Dónde caería** se informa mientras se lleva un elemento (`onHovered`, `null` cuando sale), así que
  dibujas tu propia línea o hueco a partir del tema. Antes se pregunta a `accepts`, y un lugar que rechaza ni
  se ofrece ni recibe la soltada. Una lista con `nests: true` también toma un elemento DENTRO de otro (la mitad
  central de su caja), que `SortDrop.Into` nombra.
- **En la web y en Photon**, un ratón toma un elemento pasados 5 px, así que una pulsación que no se desplaza sigue
  pulsándolo, y un dedo tras mantenerlo quieto 250 ms, así que deslizar sigue desplazando. Una copia sigue al
  puntero y se inclina según su velocidad lateral (hasta 12°, nunca cuando el sistema pide menos movimiento), el elemento se atenúa en su sitio, el contenedor desplazable bajo el puntero se desplaza cerca de su
  borde, Escape lo devuelve, y el clic con que termina un arrastre nunca llega al elemento.

- **El teclado** ordena del mismo modo, desde el foco del elemento (una caja sin foco propio se vuelve una
  parada de Tab): Espacio lo toma, las flechas a lo largo de la lista lo mueven, las flechas transversales lo
  llevan a la lista vecina del grupo, Espacio o Enter lo sueltan, y Escape, Tab o una pulsación lo devuelven.
  Cada paso se dice en una región viva cortés ("Tomaste Draw the tree, posición 1 de 3 en To do."), nombrando la
  lista por `label`, en la web y en Photon, y tras soltarlo el teclado sigue al elemento.
- **Las palabras son de la lista.** Lo que oye un lector son los `announcements` de la lista: los del SDK, en el
  idioma del lector, a menos que pases los tuyos. El texto de cada paso tiene huecos numerados, `{0}` el nombre
  del elemento, luego `{1}` su posición, `{2}` la cuenta y `{3}` el nombre de la lista, o `{1}` el elemento dentro
  del cual cae, y un texto puede dejar fuera cualquiera. Un traslado habla con las palabras de la lista de la que
  se tomó el elemento. Un elemento se nombra en ellas por su `name` cuando tiene uno, y por lo que contiene si no:
  un encabezado que contiene un botón "Sort by Amount" es `name: "Amount"`. Las `Instructions` describen cada
  control de un elemento, después de lo que ya lo describe, así que quien lee oye las teclas después del nombre del
  control, en la web y en Photon; un campo en un elemento conserva sus propias teclas y no se describe con ellas.

```csharp
Sortable(
    Column(gap: Space.S2, children: [.. cards.Select(card => SortableItem(Card(card), card.Id))]),
    id: "todo",
    onDropped: drop => SetState(() => Move(drop.Item, drop.To, drop.Index)),
    label: "To do",
    announcements: new SortAnnouncements(
        Instructions: "Space picks the card up, the arrows move it, Space drops it.",
        PickedUp: "{0} lifted from {3}.",
        Moved: "{0}: slot {1} of {2}.",
        MovedInto: "{0} on top of {1}.",
        Refused: "{0} cannot go there.",
        Dropped: "{0} placed in {3}, slot {1}.",
        DroppedInto: "{0} placed on {1}.",
        PutBack: "{0} is back where it was."))
```

- **El aspecto es del tema.** Un elemento llevado se atenúa en su lugar, y su copia sigue al puntero bajo una sombra,
  inclinándose con su velocidad. Un tema define ese aspecto para todas las listas
  (`With(sortable: new SortableTheme { … })`), y una lista pone su propio `style` encima, miembro a miembro:
  `LiftedOpacity` (0.4), `CopyOpacity` (0.92), `CopyElevation`, un nivel de la escala de elevación del tema (4), y
  `MaxLean`, lo más que se inclina la copia, en grados (12; 0 la mantiene derecha). Un elemento llevado conserva el
  aspecto de la lista de la que se tomó, en la web y en Photon.

```csharp
ui.UseTheme(PhotonTheme.Instance.With(sortable: new SortableTheme { CopyElevation = 5, MaxLean = 6 }));

Sortable(
    Column(gap: Space.S2, children: [.. cards.Select(card => SortableItem(Card(card), card.Id))]),
    id: "done",
    onDropped: drop => SetState(() => Move(drop.Item, drop.To, drop.Index)),
    style: new SortableTheme { LiftedOpacity = 0.25f, MaxLean = 0 })
```

- **Profundidades.** Una lista cuyos elementos son las filas de un árbol dice la profundidad de cada uno: `indent`
  en la lista, la distancia transversal a su eje entre dos niveles, y `depth` en cada elemento, 0 arriba. Un elemento
  lleva entonces consigo los elementos más profundos que lo siguen, su subárbol, y un lugar entre dos elementos dice
  en `SortDrop.Depth` a qué profundidad cae, desde la del elemento tras el lugar hasta una más que la del elemento
  anterior. El puntero la elige por su desplazamiento transversal, un nivel por `indent` desde la del propio
  elemento, y las flechas transversales paso a paso, pasando a la lista vecina solo cuando el lugar no ofrece otra
  profundidad. Una profundidad que `accepts` rechaza cede a la más cercana que el lugar permite, y un lector oye la
  posición entre los elementos de esa profundidad y el nombre del elemento que los contiene. `TreeView` está hecho
  así.

```csharp
Sortable(
    Column(children: [.. rows.Select(row => SortableItem(Line(row), row.Id, depth: row.Depth))]),
    id: "outline",
    onDropped: drop => SetState(() => Move(drop.Item, drop.Index, drop.Depth)),
    nests: true,
    indent: 24)
```

Alcance: en Photon el teclado llega a un elemento por un control propio (una caja sin ninguno no es parada de Tab
allí) ([#1599](https://github.com/eQuantic/equantic-ui/issues/1599)).

## DropZone: un bloque cae donde se suelta

*Desde **0.2.0-preview.79***  <!-- eq:since 0.2.0-preview.79 symbol="class DropZone" src="src/eQuantic.UI.Primitives" -->

Una `DropZone` es un área sobre la que se lleva un `DragItem` y se suelta donde la persona lo deje: la semana de una
agenda, donde un evento pasa a otra hora y a otro día. Las zonas que comparten un `group` toman los elementos unas de
otras, una semana con una zona por día. Los dos nodos marcan a su hijo y no añaden caja, así que la cuadrícula se
dispone como la escribiste, un `Stack` con sus bloques en `Positioned`s.

```csharp
DropZone(
    Stack(height: 480, children: [.. day.Events.Select(e => Positioned(DragItem(EventCard(e), e.Id, name: e.Title), top: e.Top, start: 0))]),
    id: day.Id,
    onDropped: drop => SetState(() => Move(drop.Item, drop.To, drop.Position.Y)),
    group: "week",
    step: new Size(0, 24),
    onHovered: drop => SetState(() => _landing = drop),
    accepts: drop => drop.To != "sunday",
    describes: drop => $"{drop.To}, {TimeAt(drop.Position.Y)}",
    label: day.Name)
```

- **La suelta es tuya.** `onDropped` entrega un `ZoneDrop`: el id del elemento, la zona que dejó (`From`), la zona
  donde cae (`To`) y dónde en ella (`Position`): la esquina superior inicial del bloque, medida desde arriba de la
  zona y desde el inicio de la lectura, así que un bloque tomado por el medio cae con su parte de arriba donde se
  llevó. Nada se mueve a tus espaldas; el siguiente build muestra adónde fue. `Pointer` es dónde está el puntero en
  las mismas coordenadas, para una zona de varias columnas que elige la columna por el dedo.
- **Los pasos son tuyos.** `step` es el tamaño de un paso en horizontal y en vertical: un lugar se ajusta a él en cada
  eje cuyo paso es mayor que 0, y se mantiene dentro de la zona, en el último paso en que el bloque aún cabe. Se avisa
  cada vez que el lugar ajustado cambia, media hora y no un píxel.
- **Dónde caería** se informa mientras se lleva un bloque (`onHovered`, `null` cuando sale), así que pintas el lugar
  a partir del tema. `accepts` se pregunta antes, y un lugar que rechaza no se ofrece ni recibe la suelta: un día
  cerrado.
- **En la web y en Photon**, un ratón toma un bloque pasados 5 px, así que un clic que no se desplaza sigue abriendo
  un bloque que es un enlace, y un dedo tras sostenerlo quieto 250 ms, así que un deslizamiento sigue desplazando. Una
  copia sigue al puntero, el bloque se atenúa en su sitio, el desplazador bajo el puntero se desplaza cerca de su
  borde, Escape lo devuelve, y el clic en que termina una llevada nunca llega al bloque. El aspecto es el
  `SortableTheme` del tema, como el de un elemento de una lista ordenable.
- **El teclado** lleva un bloque desde su foco (una caja sin foco propio se vuelve una parada de Tab): Espacio lo
  toma, las flechas lo mueven un paso y, en un eje cuyo paso es 0 o más allá del borde de la zona, a la zona más
  cercana de su grupo en esa dirección, pasando por los lugares que `accepts` rechaza; Intro o Espacio lo suelta, y
  Escape, Tab o una pulsación lo devuelven.
- **Las palabras son de la app.** Cada paso se dice por una región viva cortés en los `announcements` de la zona, los
  del SDK en el idioma de quien lee salvo que pases los tuyos: `{0}` es el nombre del bloque, su `name` o lo que
  contiene, y `{1}` el lugar, en tus palabras desde `describes`, o el `label` de la zona sin él ("Tomaste Dentista,
  martes, 10:30."). Las `Instructions` describen cada control de un bloque, como las de un elemento ordenable, en la
  web y en Photon.

Pon el desplazador alrededor de la zona, nunca dentro: un lugar se mide en la caja de la propia zona, que se mueve
con el desplazamiento de alrededor.

Alcance: en Photon el teclado llega a un bloque por un control propio (una caja sin ninguno no es una parada de Tab
allí), como el elemento de una lista ordenable ([#1599](https://github.com/eQuantic/equantic-ui/issues/1599)).

## DataTable: columnas que una persona ordena y dimensiona

*Desde **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="OnColumnsReordered" src="src/eQuantic.UI.Components" -->

Un `DataTable` deja que una persona ponga sus columnas en el orden que quiera y dé a una columna el ancho que
quiera, y te lo dice, como te dice qué encabezado se pulsó para ordenar. Tú guardas ambos, y el siguiente build los
dibuja.

```csharp
new DataTable(_columns, rows)
{
    ColumnOrder = _order,
    OnColumnsReordered = order => SetState(() => _order = order),
    OnColumnResized = (column, width) => SetState(() =>
        _columns[column] = _columns[column] with { Track = GridTrack.Fixed(width) }),
}
```

- **El orden es una lista de posiciones** en `Columns`, en el orden en que se dibujan; nula, las dibuja como se
  declararon. Las celdas de una fila siguen en el orden declarado y siguen a su columna, y `SortColumn`, `OnSort` y
  `OnColumnResized` siguen nombrando una columna por su posición declarada. Un orden que deja fuera una columna, o
  nombra una dos veces, dibuja igualmente cada columna una vez.
- **Mover una columna.** Mientras `OnColumnsReordered` esté definido, un encabezado se arrastra con un puntero a otro
  lugar, o se mueve con el teclado: Espacio lo toma, las flechas lo mueven, Espacio lo suelta, y cada paso se le dice
  a un lector de pantalla. Una línea muestra dónde cae, en la `TableTheme.ColumnDropColor` del tema. Un encabezado
  que ordena sigue ordenando con un clic que no se desplaza y con Enter. La tabla te entrega el nuevo orden entero.
- **Cambiar el ancho de una columna.** Mientras `OnColumnResized` esté definido, cada columna cuya pista es un ancho
  (`GridTrack.Fixed`) tiene un asa en el borde de su encabezado: arrástrala y el ancho sigue al puntero, o enfócala y
  las flechas lo cambian de 16 en 16 dp. Una columna se mantiene entre su `MinWidth` (64 dp) y su `MaxWidth`
  (1024 dp). Una columna cuyo ancho decide el layout (`Flex`, `Auto`) no tiene asa y ocupa lo que dejan las demás,
  una flexible al menos su `MinWidth`. Un lector de pantalla oye el asa como un separador con su ancho, en la web y en
  Photon.

Una tabla que selecciona nombra las casillas de su columna de selección para un lector de pantalla, en la
cultura de la app: "Seleccionar todas las filas" en la del encabezado, y "Seleccionar la fila 2" en la de una
fila, por su lugar entre las filas. No dibujan palabras al lado, así que se nombran como cualquier `Checkbox`
que no dibuja ninguna, por su `label`: `Checkbox(value, onChanged, label: "Acepto los términos")`.
*Desde 0.3.0-preview.2*.

Alcance: en Photon un encabezado que no ordena solo se mueve con un puntero, ya que no tiene control propio
([#1599](https://github.com/eQuantic/equantic-ui/issues/1599)).

### Lo que no cabe en su columna se corta

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="bool cut = true" src="src/eQuantic.UI.Components/DataTable.cs" -->

Una columna mantiene el ancho que se le dio, tengan lo que tengan sus celdas, y una flexible (`GridTrack.Flex`) ocupa lo
que dejan las demás, hasta su `MinWidth`. Lo que una celda dibuja más allá del borde de su columna se corta ahí, un
encabezado incluido, en la web y en Photon: ningún texto pasa por encima de la columna siguiente. Un importe más ancho
que una columna alineada al final se corta por el final, así que sus primeras cifras se siguen viendo.

Lo que una celda abre no se corta con ella: un menú, una lista o una ayuda emergente se ve entero sobre las filas, y
también el anillo de foco de un control. Las casillas de la columna de selección mantienen los 48 dp que se le dan a un
dedo, y la del encabezado 44, donde la termina el borde superior de la tabla. Un control tuyo en una celda se pulsa
dentro de su celda.

Un nombre se lee mejor terminado en puntos suspensivos que cortado en mitad de una letra. Dale a la celda un texto de una
línea, que se acorta hasta su columna:

```csharp
new DataRow(id, [Text(customer, TypeRole.BodyM, maxLines: 1), Text(total)])
```

### Una tabla más ancha que su espacio se desplaza de lado

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="LeastWidth" src="src/eQuantic.UI.Components/DataTable.cs" -->

Una tabla nunca es más estrecha de lo que necesitan sus columnas: el ancho de cada columna fija, el `MinWidth` de cada una
de las demás (64 dp si no dices otro), la columna de selección y el borde. En un espacio al menos así de ancho lo ocupa
entero. En uno más estrecho, el de un teléfono o el de un panel lateral, se desplaza de lado, los encabezados y las filas
juntos, en la web y en Photon. No escribes nada para ello, salvo el menor ancho al que una columna se lee bien:

```csharp
new DataTable(
[
    new DataColumn("Customer", GridTrack.Flex(), MinWidth: 200),
    new DataColumn("Date", GridTrack.Fixed(120)),
    new DataColumn("Amount", GridTrack.Fixed(140), TextAlignment.End),
], rows)
```

Un dedo, un trackpad y el teclado la desplazan, y un control más allá del borde aparece cuando Tab llega a él. Lo que la
tabla muestra cuando no tiene filas (`Empty`) mantiene el ancho del espacio. Una columna flexible que puede encoger hasta
nada dice `MinWidth: 0`.

Alcance: ninguna columna se queda en su sitio mientras las demás se desplazan, tampoco la de selección. Una `TableView` fija
columnas ([TableView](TableView-es)).
