# Componentes write-once (arquitectura compartida)

> 🌐 Esta página en: [English](WriteOnceComponents) · [Português](WriteOnceComponents-pt-BR) · **Español** · [Français](WriteOnceComponents-fr) · [Deutsch](WriteOnceComponents-de)

La promesa central de la historia multi-destino de eQuantic.UI: **los componentes se escriben una sola vez, en C#, contra un vocabulario abstracto, y se realizan según el destino**: DOM + CSS en la web, píxeles de GPU a través de [Photon](Photon-es) en nativo. No "dos APIs parecidas", literalmente la misma clase.

> Esta página es la visión general de la arquitectura; el catálogo de componentes vive en la página
> [Componentes](Components-es), y cómo se ESCRIBE un árbol (factories en lugar de `new`, incluidos
> los de tus propios componentes) en [Superficie declarativa](DeclarativeSurface-es).

## Las capas

| Paquete | Papel | Depende de |
|---|---|---|
| `eQuantic.UI.Primitives` | La base compartida: colores, tokens de diseño, estilos tipados, **nodos abstractos**, modelo de componentes | nada (cero) |
| `eQuantic.UI.Components` | La biblioteca de componentes write-once | Primitives, Code (el motor del editor de código) |
| `eQuantic.UI.Web` | Realizador web: árbol abstracto → `HtmlElement`/DOM + CSS (SSR) + hoja de estilos generada | solo Primitives |
| `eQuantic.UI.Native.Components` | Realizador nativo: árbol abstracto → display list de Photon | Primitives, Engine, Framework |
| Runtime TS (`@equantic/runtime`) | Lowering en el cliente (hidratación) + módulos de biblioteca embebidos | nada |

## El vocabulario abstracto

Estructura: `Box` (+`BoxStyle`: pintura, opacidad, transform, aspect-ratio, diffs de hover/focus), `Row`/`Column` (flex con el gap como dueño + `Wrap`/`RunGap`), `Grid` (+`GridTrack`, el gemelo de CSS Grid), `Stack`/`Positioned` (orden z + `Layer`), `AdaptiveNode` (clases de tamaño de ventana, cero listeners), `LayoutBuilder` (un hijo construido contra su propia caja), `CustomMultiChildLayout`/`CustomSingleChildLayout` (su propio layout, escrito en C#), `ScrollView` (+`Pinned`), `Overlay` (capa del viewport, flag `Modal`), `Anchored` (paneles flotantes: emplazamientos, scrim al tocar fuera, `MatchAnchorWidth`, `OpenOnHover`).
Contenido: `Text` (roles tipográficos), `TextEntry`, `Icon` (curados + cualquier glifo de un pack), `Image`, `Spinner`, [`Markdown`](Markdown-es) (un documento renderizado como el design system), [`Mermaid`](Mermaid-es) (diagramas dibujados por él).
Interacción y movimiento: `Pressable` (contrato de área táctil ≥48dp bajo un dedo, 24dp bajo un puntero), `Link` (anclas reales en la web, la costura de navegación del host en nativo), `DragDismiss` (el gesto de la hoja), `LoopMotion`, `Presence` (movimiento de entrada/salida), `AnimatedBuilder` (un hijo construido a partir de un valor que se mueve), `Hero` (un elemento que vuela entre dos pantallas).
Más los tipos de valor (`EdgeInsets`, `SizeValue` Hug/Fill/Fixed/WindowMinus, `CornerRadii`, `ColorToken` con pares claro/oscuro, `StyleDiff`, `Transform2D`) y el modelo de componentes (`StatelessComponent`, `StatefulComponent` + `SetState`, `ComponentContext` sin modos).

**Los estilos no tienen plano CSS.** Mira el motor de estilos atómico en [DesignSystem](DesignSystem-es): cada declaración de estilo se convierte en una clase atómica deduplicada, idéntica byte a byte entre SSR (C#) e hidratación (TS).

### Paridad de layout

*Desde **0.2.0-preview.6***  <!-- eq:since 0.2.0-preview.6 symbol="?" note="layout parity predates the first tag; no single symbol pins it" -->

La paridad de layout es un contrato: el motor flex de C# (nativo) y el flex de CSS (web) implementan la misma especificación: `Flexible` reparte el sobrante por peso, el contrato de truncado (el texto se encoge hasta la elipsis antes de empujar a sus hermanos), stretch rellena solo lo automático.

### Paneles responsivos: `Flexible` con una base

`Flexible(child, flex, basis, shrink)` es el trío `flex: grow shrink basis` de CSS. La **base** es el
tamaño contra el que un padre que envuelve rompe las líneas, y es lo que hace que un layout
responsivo sea expresable en absoluto:

```csharp
var panes = Row(gap: Space.S4, wrap: true, width: SizeValue.Fill, children: [
    Flexible(EditorPane(), flex: 1, basis: 440),
    Flexible(PreviewPane(), flex: 1, basis: 380),
]);
```

Si hay ancho suficiente para las dos bases, los paneles comparten línea y se reparten el sobrante
por peso. Si es demasiado estrecho, cada uno toma una línea propia **y crece hasta llenarla**, en
lugar de quedarse en 440 con el resto de la línea vacío. Esa segunda parte es una pasada de verdad,
no un efecto colateral del salto de línea: el sobrante va a los que crecen según su peso, de una
línea que desborda se recupera espacio de los que se encogen ponderado por la base (como lo escala
CSS). El ancho mínimo de un Flexible es cero, como lo hace el `min-width: 0` de la web, así que uno que
se encoge pasa de lo que su hijo necesita y el hijo lo desborda, en la web y en Photon.

Una base de `0`, la opción por defecto, es ninguna base: un hijo con peso no aporta nada propio y se
dimensiona puramente por su peso, el comportamiento histórico. `shrink: 0` se niega a devolver espacio, así que una
línea que no cabe envuelve en vez de apretarse.

#### Un peso cero no se lleva parte alguna

*Desde **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="A flex weight is zero or more" src="src/eQuantic.UI.Primitives" -->

`flex: 0` es un peso como cualquier otro, y no se lleva parte alguna del sobrante: el hijo conserva su
base, o su propio tamaño cuando no tiene una. Es el `flex: 0` de Flutter y el `flex-grow: 0` de CSS,
en la web y en Photon por igual. Una imagen que empieza en 540 y nunca crece queda junto a un texto
que se lleva el resto:

```csharp
var story = Row(gap: Space.S6, wrap: true, width: SizeValue.Fill, children: [
    Flexible(Picture(), flex: 0, basis: 540),
    Flexible(Story(), flex: 1, basis: 380),
]);
```

Un peso, una base o un shrink negativos se rechazan donde se escriben, con una
`ArgumentOutOfRangeException`, en lugar de ajustarse a un número que nadie escribió.

Un `Spacer` no tiene hijo cuyo tamaño conservar, así que su peso es 1 o más, como el de Flutter:
`Spacer(0)` se rechaza igual, y un hueco rígido es `Gap(dp)`.

### Construir un hijo contra su propia caja: `LayoutBuilder`, `BoxConstraints` y `ConstrainedBox`

*Desde **0.2.0-preview.73***  <!-- eq:since 0.2.0-preview.73 symbol="class LayoutBuilder" src="src/eQuantic.UI.Primitives" -->

`AdaptiveNode` responde por la clase de tamaño de la VENTANA. Una tarjeta de tres columnas de ancho en una ventana ancha es tan estrecha como un móvil, y la ventana no puede decirlo. `LayoutBuilder(builder)` es el nodo cuyo hijo es lo que `builder` responde para los `BoxConstraints` de su propia caja:

```csharp
LayoutBuilder(constraints => constraints.MaxWidth >= 480
    ? Row(gap: Space.S4, children: [Flexible(Amount()), Flexible(Category())])
    : Column(gap: Space.S3, children: [Amount(), Category()]))
```

`BoxConstraints` es el espacio que una caja puede ocupar, el valor de Flutter en nombre y forma: `MinWidth`, `MaxWidth`, `MinHeight` y `MaxHeight`, y un máximo sin límite es `float.PositiveInfinity`. `new BoxConstraints()` es `BoxConstraints.Unbounded` (es una clase porque el valor por defecto de un struct sería estricto en 0×0). Ofrece `Tight(size)`, `Loose(size)`, `IsTight`, `HasBoundedWidth`, `HasBoundedHeight`, `Biggest`, `Smallest`, `Constrain(size)`, `Enforce(parent)`, `Loosen()` y `Deflate(insets)`, y rechaza un mínimo negativo, infinito o NaN, o un mínimo por encima del máximo, con una `ArgumentOutOfRangeException`.

La caja llena los dos ejes, como un `Box` con `Width` y `Height` en `Fill`. Al builder se le da como máximo el tamaño que el padre decide en cada eje, y un máximo sin límite donde el tamaño de la caja queda en lo que contiene (una columna que calcula su alto por sus hijos, el eje de un scroller). Los mínimos son cero, así que al builder siempre se le puede dar un espacio más estrecho que el del hijo que construyó por última vez.

En Photon el builder se ejecuta en la pasada de layout, como el de Flutter, y de nuevo solo cuando cambia el espacio o el nodo; también se ejecuta cada vez que el componente que lo contiene vuelve a construir. En la web el servidor escribe la caja VACÍA, porque no tiene caja que medir. Tras la hidratación el navegador mide el espacio que recibe la caja, como si estuviera vacía, construye el hijo y vuelve a construir cuando el espacio cambia. Los componentes bajo un builder, por tanto, no reciben datos del servidor, y el servidor no dibuja nada bajo uno. Una decisión que deba renderizarse en el servidor pertenece a la clase de tamaño de ventana, que sirve `AdaptiveNode`. El correo rechaza un `LayoutBuilder`.

`ConstrainedBox(constraints, child)` es el otro sentido: APLICA unos `BoxConstraints` que el autor tiene. El hijo recibe el espacio del padre, como mucho los máximos, y la caja es al menos los mínimos. Construye un `Box` con esos límites, que siguen a CSS, donde un máximo declarado gana al estiramiento del padre: en un hueco que se estira más que el máximo, la caja tiene el ancho del máximo (el `enforce` de Flutter mantendría el ancho del hueco).

```csharp
ConstrainedBox(BoxConstraints.Loose(new Size(320, 480)), child: Preview())
```

Use `LayoutBuilder` cuando el hijo deba CAMBIAR con el espacio que recibe. Use `ConstrainedBox` cuando el espacio ya se conoce y solo hay que acotarlo. Use `AdaptiveNode` cuando la elección deba estar en la página que envía el servidor.

### Un valor que se anima: `AnimatedBuilder`

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class AnimatedBuilder" src="src/eQuantic.UI.Primitives" -->

Un anillo de progreso cuyo trazo sigue al progreso, un contador que rueda hasta su total: el propio dibujo lee un valor que cambia con el tiempo. `AnimatedBuilder(value, builder)` es el nodo cuyo hijo es lo que `builder` responde para ese valor, fotograma a fotograma, de camino a `value`:

```csharp
AnimatedBuilder(_progress, shown => Row(gap: Space.S3, cross: CrossAlign.Center, children: [
    Canvas(painter => DrawRing(painter, shown), width: 96, height: 96),
    Text($"{(int)(shown * 100)}%", TypeRole.Title),
]), motion: Motion.Enter, from: 0)
```

El builder recibe el valor en movimiento hacia `value`, en la curva y durante la duración de un `MotionSpec` (`motion:`, `Motion.State` por defecto). `from:` es el valor con que el nodo llega; sin él el nodo llega en `value` y solo se mueve cuando una construcción posterior entrega otro. `repeat:` acepta `AnimationRepeat.None`, `Restart` o `Reverse`, para un valor que se repite de `from` a `value`, como un spinner. `onEnd:` se avisa una vez cuando una carrera llega al reposo, después del fotograma que la dibujó; una carrera que se repite nunca termina.

Una construcción que entrega otro `value` parte de donde está el valor, durante toda la duración del movimiento, así que un anillo pulsado dos veces nunca da un salto. Una construcción que entrega el mismo `value` no cambia nada, y por eso el componente que rodea al nodo puede construir de nuevo con libertad mientras el valor se mueve. Un fotograma reconstruye solo el hijo del builder, nunca el componente que contiene el nodo. El servidor dibuja el hijo para el valor de llegada, y el navegador lo adopta y sigue desde ahí. Con Reducir movimiento activado, el valor está en `value` de inmediato, `from` se ignora, una carrera que se repite se queda ahí y `onEnd` se avisa en ese fotograma.

Un valor es un número. Cualquier otra cosa se mueve por un progreso de 0 a 1 que el builder convierte en lo que dibuja: el color, el ángulo o el trazado.

Es el `TweenAnimationBuilder` de Flutter con el nombre que busca un desarrollador de Flutter. No hay controller que crear, conducir ni desechar: el nodo guarda el objetivo y el movimiento, y el host mantiene la carrera, escrita una vez para la web y para Photon. Tampoco hay parámetro `child:`. Flutter lo pasa para que la parte que no cambia no se construya de nuevo en cada fotograma, pero aquí el builder se cierra sobre los nodos que el componente ya construyó, y un fotograma nunca construye el componente.

`Simulation` (`X`, `Dx` e `IsDone` en un instante en segundos) y `CurveSimulation` (una duración sobre una `Curve`, con su repetición) son públicas, escritas una vez en C# e iguales en ambos destinos, de modo que una app puede ejecutar una por su cuenta.

### Dar vida a un hijo en bucle: `LoopMotion`

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="float phase = 0" src="src/eQuantic.UI.Primitives" -->

Un punto en vivo que late, los puntos de un indicador de escritura, un brillo: el hijo se mueve mientras está en pantalla, y nada tiene que iniciarlo ni detenerlo. `LoopMotion(child, effect, from, to, durationMs)` repite el movimiento de su hijo con un `LoopEffect`: `SlideX` lo desplaza una fracción de su propio ancho, `Scale` lo escala alrededor de su centro, y `Fade` fija la opacidad de todo el subárbol, compuesto como un solo grupo. `from` y `to` están en la unidad del efecto: `-0.35f` es el 35% del ancho hacia la izquierda, `1` es el hijo a su tamaño, `0` es transparente.

```csharp
// Un anillo que crece y se desvanece alrededor de un punto en vivo: dos efectos son dos bucles, uno dentro del otro.
Stack(align: Alignment.Center, children: [
    LoopMotion(LoopMotion(Ring(), LoopEffect.Scale, 1, 2.2f, 1600, Curve.Decelerate, hideAtRest: true),
        LoopEffect.Fade, 0.6f, 0, 1600, Curve.Decelerate, hideAtRest: true),
    Dot(),
])

// Tres puntos que se desvanecen por turnos, a un tercio de periodo uno del otro.
Row(gap: Space.S1, children: [
    LoopMotion(Dot(), LoopEffect.Fade, 0.3f, 1, 900, repeat: AnimationRepeat.Reverse),
    LoopMotion(Dot(), LoopEffect.Fade, 0.3f, 1, 900, repeat: AnimationRepeat.Reverse, phase: 1f / 3),
    LoopMotion(Dot(), LoopEffect.Fade, 0.3f, 1, 900, repeat: AnimationRepeat.Reverse, phase: 2f / 3),
])
```

`curve:` es la `Curve` sobre la que se mueve cada periodo, lineal cuando no se da ninguna. `repeat:` es `AnimationRepeat.Restart`, que empieza cada periodo de nuevo desde `from`, o `Reverse`, que vuelve; un bucle nunca se detiene, así que `None` se rechaza. `phase:` pone a los hermanos por turnos: es cuánto de su periodo va adelantado un bucle, al menos 0 y por debajo de 1. Dos efectos a la vez son dos bucles, uno dentro del otro.

Con Reducir movimiento activado, un bucle dibuja su hijo sin desplazar, sin escalar y opaco, o no lo dibuja donde se fija `hideAtRest: true`, así que el anillo de arriba desaparece y el punto se queda.

Photon lee el valor del bucle de la `CurveSimulation` que ejecuta un `AnimatedBuilder`, en el tiempo del fotograma. La web lo convierte en keyframes CSS que el navegador ejecuta fuera del hilo principal, con los propios puntos de control de la curva como `cubic-bezier()`, la fase como un retraso negativo y `Reverse` como `alternate`, así que los dos destinos dibujan la misma curva. Los bucles dibujados en una misma pasada empiezan juntos en la web, y uno añadido después empieza allí su propio reloj, como cualquier animación CSS, mientras que Photon ejecuta todos los bucles con un solo reloj.

Es lo que Flutter arma con `ScaleTransition` y `FadeTransition` sobre un `AnimationController` que se repite, con un `Interval` para el escalonado, y no hay ningún controller que crear ni que desechar.

### Un elemento que vuela entre dos pantallas: `Hero`

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class Hero" src="src/eQuantic.UI.Primitives" -->

Una fotografía pulsada en una lista abre una página cuya cabecera es la misma fotografía. Envuelva las dos en un `Hero` con la misma etiqueta, y la imagen vuela de la caja que dejó a la caja a la que llega, por encima de todo lo demás en la pantalla:

```csharp
// la lista, en /gallery
Link($"/gallery/{piece.Id}", Hero($"photo-{piece.Id}", Thumbnail(piece)))

// la página que abre, en /gallery/7
Hero($"photo-{piece.Id}", Photograph(piece), path: FlightPath.Arc)
```

Las dos pantallas no necesitan conocerse. Una navegación de página en el navegador la hace volar, hacia delante y hacia atrás, y lo mismo hace cualquier build que muestre otra pantalla en el lugar de esta, en la web y en Photon. La etiqueta es un texto propio, un Hero por pantalla para cada etiqueta. Una etiqueta en un solo lado no vuela, y dos Heroes de una pantalla con la misma etiqueta tampoco, con un aviso en desarrollo que nombra la etiqueta.

- `motion:` es la duración y la curva de un vuelo hacia este Hero. Sin ella vale la del tema: [`IAppTheme.MotionRoles`](DesignSystem-es#el-movimiento-de-un-tema).
- `path:` es el camino de la caja. `FlightPath.Straight` es el valor por defecto y `FlightPath.Arc` es el arco de Material. Escriba el suyo con `new FlightPath((begin, end, t) => …)`, que responde un `Rect` y se ejecuta en el navegador como el C# que escribió.
- `shuttle:` construye lo que vuela, en cada fotograma. Recibe el `Progress`, el `Size` de la caja en vuelo y las dos imágenes, `From` y `To`. Sin él vuela la imagen del Hero que llega, escalada por igual en los dos ejes para cubrir la caja y cortada en sus bordes.
- `placeholder:` construye lo que queda en el lugar del Hero hasta que el vuelo aterriza. Recibe el `Size` de ese lugar y la imagen del hijo. Sin él, el espacio queda vacío.

Un fundido cruzado, sobre un fondo discreto:

```csharp
Hero(tag, Photograph(piece),
    shuttle: flight => Stack(width: SizeValue.Fill, height: SizeValue.Fill, children: [
        Positioned(flight.From, top: 0, end: 0, bottom: 0, start: 0),
        Positioned(Box(new BoxStyle { Width = SizeValue.Fill, Height = SizeValue.Fill, Opacity = (float)flight.Progress },
            flight.To), top: 0, end: 0, bottom: 0, start: 0),
    ]),
    placeholder: _ => Box(new BoxStyle { Width = SizeValue.Fill, Height = SizeValue.Fill, Background = context.Theme.SurfaceSubtle }))
```

Durante un vuelo, el hijo que llega sigue donde está, con su estado, su tamaño, su lugar en el orden de lectura y sus pulsaciones: solo su imagen está fuera. Una página que se desplaza o se mueve lleva el vuelo consigo, porque el destino se lee en cada fotograma. Una nueva navegación en mitad de un vuelo hace volver la imagen desde donde está, así que un atrás pulsado enseguida la devuelve sin un salto. Un Hero dentro de otro vuela en la imagen del exterior, y por su cuenta cuando el exterior no tiene pareja.

Un Hero que se queda en la misma posición del árbol es el mismo Hero, y no vuela vaya donde vaya su caja. Cuando un componente muestra una pantalla u otra en el mismo lugar, dé una `key` a cada pantalla.

Con Reducir Movimiento activado nada vuela: el Hero que llega aparece con un fundido en su lugar, y no se llama a ninguno de los dos builders. Un builder que lanza se notifica como cualquier componente que falla, y la imagen vuela sin él.

Es el `Hero` de Flutter, con `path` por `createRectTween`, `shuttle` por `flightShuttleBuilder` y `placeholder` por `placeholderBuilder`. Flutter vuela entre dos rutas de su `Navigator`. Aquí no hay un navigator al que preguntar: cualquier build que cambia dos pantallas vuela.

### Disponer hijos con su propio layout: `CustomMultiChildLayout` y `CustomSingleChildLayout`

Un layout que los demás nodos no tienen, una cuadrícula masonry, un menú radial, una línea de tiempo cuyas tarjetas se evitan, es un `CustomMultiChildLayout`. Cada hijo es un `LayoutId(id, child)`, y el layout es un `MultiChildLayoutDelegate` que usted escribe en C#, con los pasos y los nombres de Flutter:

```csharp
sealed class Radial(float radius) : MultiChildLayoutDelegate
{
    public override void PerformLayout(Size size)
    {
        var count = 0;
        while (HasChild(count)) count++;
        var centre = new Point(size.Width / 2, size.Height / 2);
        for (var i = 0; i < count; i++)
        {
            var child = LayoutChild(i, BoxConstraints.Loose(size));
            var angle = 2 * MathF.PI * i / count - MathF.PI / 2;
            PositionChild(i, new Point(centre.X + radius * MathF.Cos(angle) - child.Width / 2,
                centre.Y + radius * MathF.Sin(angle) - child.Height / 2));
        }
    }
}

Box(new BoxStyle { Width = 240, Height = 240 }, CustomMultiChildLayout(new Radial(88),
    children: [.. actions.Select((action, i) => LayoutId(i, ActionButton(action)))]))
```

- `GetSize(constraints)` es el tamaño del nodo antes de disponer ningún hijo, el mayor que permite el espacio por defecto. `PerformLayout(size)` dispone los hijos en él.
- `LayoutChild(id, constraints)` mide un hijo como el contenido de una caja con esos límites y responde su tamaño: un hijo que se ajusta a su contenido tiene su propio tamaño dentro de ellos, y una restricción ajustada es su tamaño exacto. `PositionChild(id, offset)` lo coloca, desde la esquina superior izquierda del nodo.
- Cada hijo se dispone exactamente una vez. Un hijo dispuesto dos veces, un id que ningún hijo lleva, dos hijos con un mismo id y un hijo que se queda fuera se rechazan, cada uno con un mensaje que nombra el id del hijo, el mismo en la web y en Photon, y un hijo que no es un `LayoutId` se rechaza al añadirlo. `HasChild(id)` permite tratar un hijo que no siempre está.
- `Layout(constraints)` ejecuta los dos pasos y responde el tamaño. Sobrescríbalo en su lugar cuando el tamaño sigue a los hijos, lo que el delegate de Flutter no puede hacer: una cuadrícula masonry dispone sus bloques y luego responde la altura de su columna más alta.

```csharp
public override Size Layout(BoxConstraints constraints)
{
    var width = (constraints.MaxWidth - gap * (columns - 1)) / columns;
    var heights = new float[columns];
    for (var i = 0; HasChild(i); i++)
    {
        var into = Shortest(heights);
        var child = LayoutChild(i, new BoxConstraints(width, width, 0, float.PositiveInfinity));
        PositionChild(i, new Point(into * (width + gap), heights[into]));
        heights[into] += child.Height + gap;
    }
    return new Size(constraints.MaxWidth, MathF.Max(0, heights.Max() - gap));
}
```

El nodo toma su espacio como lo toma un `LayoutBuilder`. El delegate recibe el tamaño que el padre decide en cada eje que decide, y un máximo ilimitado donde el tamaño queda a cargo de lo que el nodo contiene. El nodo tiene el tamaño del espacio en un eje que decide el padre, y el tamaño que respondió su delegate en un eje dimensionado por el contenido, que entonces debe ser finito. Ponga un menú radial en una caja de su tamaño. Una cuadrícula masonry en una columna toma el ancho de la columna y su propia altura.

`CustomSingleChildLayout(delegate, child)` es la forma de un solo hijo, con un `SingleChildLayoutDelegate`: `GetSize`, `GetConstraintsForChild` y `GetPositionForChild(size, childSize)`, con los valores por defecto de Flutter (el mayor que permite el espacio, el propio espacio, el origen).

En Photon el delegate se ejecuta en la pasada de layout, como el de Flutter. En el navegador su delegate se ejecuta como C# transpilado, justo después del layout del propio navegador. El servidor escribe los hijos, así que su contenido y sus datos de servidor están en la página, con la caja oculta hasta que el navegador los coloca. El navegador los dispone de nuevo cada vez que cambia el espacio o el tamaño de un hijo. Un lector de pantalla llega a los hijos en su orden en `children`, dondequiera que el delegate los coloque. El correo rechaza ambos nodos.

## Cómo llega la misma clase a los dos destinos

**Nativo**: `PhotonHost` expande `Build()` en línea durante el layout y el realizador emite comandos de dibujo.

**Web, servidor (SSR)**: el `WebRealizer` baja el árbol a `HtmlElement`s. Los colores se vuelven `light-dark(#l, #d)` para que el DOM quede sin modo (cambiar de tema = `color-scheme`). Una página dibujada con la vía de escape al DOM (`HtmlElement`, en `eQuantic.UI.Web`) puede embeber subárboles write-once mediante el puente `VisualNodeComponent`, y un `StatefulComponent` de Primitives con `[Page]` es una **página completa** (el servidor lo puentea automáticamente).

**Web, cliente**: eqc (el compilador de C# a JS) transpila las mismas fuentes; el lowering del runtime (`lowerVisualNode`) refleja el WebRealizer **regla por regla**, y la paridad de hidratación se asegura con cadenas de estilo idénticas byte a byte, fijadas de forma cruzada y afirmadas tanto en la suite de C# como en la de TS.

## Un fallo, un subárbol

Todos los destinos expanden un componente por la MISMA costura, y esa costura es una frontera: si
`Build` lanza, el subárbol del componente que falló se sustituye por una superficie contenida y todo
lo que lo rodea sigue renderizando. Una página que no tiene padre que la contenga lleva esa misma
frontera en su propia costura de render, así que una página rota es un panel, nunca un documento en
blanco.

|                   | un throw sin frontera                 | con la frontera                              |
| ----------------- | ------------------------------------- | -------------------------------------------- |
| Servidor (SSR)    | 500 para toda la petición             | 200, panel en lugar del subárbol             |
| Navegador         | el mount lanza, la raíz nunca se escribe | panel, los hermanos interactivos           |
| Ventana (Photon)  | no llega ningún frame                 | panel, la aplicación sigue presentando       |

El panel se construye con el **vocabulario**, así que es la misma superficie en una página y en una
ventana. En desarrollo nombra el componente y cita la excepción; en producción dice solo que una
sección no pudo mostrarse, porque un mensaje de excepción está escrito para quien escribió el
código, y puede nombrar un id, una ruta o una consulta. En cualquier caso el fallo llega al log del
host a través del `Report` del `ComponentBoundary` del árbol, uno por árbol: el servidor guarda uno
por petición, y un host Photon uno para su ventana (`PhotonHost.Boundary`). Una frontera que solo se
traga las cosas cambia un fallo ruidoso por uno silencioso. Desde la 0.2.0-preview.49 toda ventana
Photon reporta por defecto (tu logger si tienes uno, stderr si no), y
`PhotonApplication.ContainedReport`, asignado antes de `Run`, lo envía a otro sitio.

Nada se recuerda. Un componente que deja de lanzar (un reintento, props nuevas, un hot reload)
simplemente se construye otra vez en la siguiente pasada.

El CONTRATO propio de un componente no es un fallo de tiempo de render y no pertenece aquí:
decláralo donde se escribe el error (`init => field = value.Count > 3 ? throw … : value`), para que
quien lo escribe reciba una excepción en la línea que se equivocó y no un panel rojo una vez por
frame.

### Un componente que se construye a sí mismo

*Desde **0.2.0-preview.55***  <!-- eq:since 0.2.0-preview.55 symbol="ExpandContained" src="src/eQuantic.UI.Primitives/Contracts/ComponentBoundary.cs" -->

Un componente cuyo `Build` se devuelve a sí mismo, o dos que se devuelven el uno al otro, queda
contenido de la misma forma. Cada realizador expande lo que devolvió `Build`, así que un ciclo
volvería a entrar en `Build` hasta desbordar la pila, y .NET no permite a nadie capturar una
`StackOverflowException`: la petición, el frame o la ventana se irían con ella. Por eso la costura
cuenta cuán profundo se anidan los componentes, y pasados 64 trata el recorrido como uno que no
termina nunca: el mismo panel, la misma entrada en el `Contained` de la frontera, el mismo report. Un
árbol finito anidado más profundo que eso se ve idéntico desde dentro, así que el panel nombra lo que
observó (un componente que sigue construyendo componentes después de 64 expansiones) en lugar de
llamarlo un ciclo.

Vale también donde un host construye el árbol antes de dibujarlo, como el servidor hace con cada página
y el navegador con cada render: un componente que se construye a sí mismo, o una caja alrededor de sí,
cuesta allí también solo su propio subárbol y se informa una vez: el dibujo sigue las posiciones que
el árbol construyó, en el servidor y en el navegador como en una ventana, así que una página así no se
lleva consigo el proceso del servidor ni congela la pestaña del navegador.

## La biblioteca la provee el runtime

Los módulos transpilados de `eQuantic.UI.Components` se entregan **con el runtime, como módulos de su conjunto**, fijados byte a byte en CI contra la salida viva de eqc. `runtime.js` es solo el núcleo: una página importa un componente desde la entrada del conjunto que nombra el manifiesto del runtime (`@equantic/runtime/<Entry>.js`), así que descarga el módulo de un componente cuando su grafo de módulos llega a él, y nunca de otro modo. Los componentes write-once escritos por quien usa el framework no necesitan ningún cableado: viven en la aplicación y pasan por el escaneo normal de páginas (eqc detecta las formas de componente de Primitives, incluido el stateful con `SetState` directo).

## Generado, nunca escrito a mano

Cada valor del design system en el cliente se **genera desde la única fuente en C#** y se fija byte a byte:

- `PhotonCssGenerator` → la hoja de estilos normativa (custom properties, clases de rol tipográfico, elevación, movimiento).
- `DesignSystemTsGenerator` → `design-system.generated.ts` (tokens, tema, tabla de tamaños de Button).
- `IconTsGenerator` → `icons.generated.ts` (datos de path de los glifos desde el `IconRegistry` de C#).

Mira [DesignSystem](DesignSystem-es).

## La biblioteca: una biblioteca, escrita una vez

Hay exactamente UNA biblioteca de componentes. Botones, tarjetas, inputs, navegación, overlays,
listas, el `ListView` con reciclado, la cuadrícula `Spreadsheet`, el editor de código. El catálogo
completo, agrupado y descrito, está en la página [Componentes](Components-es).

Cada componente se entrega con pins del realizador web, goldens nativos (claro+oscuro), fixtures transpilados y fijados que se ejecutan en vitest, y el showroom en vivo (`/` y `/shared` en DefaultUIDashboard: SSR + identidad de hidratación + interacción verificadas de punta a punta por la suite de Playwright). Sistemas que se entregan junto a la biblioteca: el sistema de movimiento por transición de estado (entrada/salida de Presence), la pipeline de puntero (hover, arrastrar para descartar con slop/cancel/glide), el compositor de scroll (anclado real, a través de `Pinned`) y los overlays anclados.

## Un enlace dentro de una frase

*Desde **0.2.0-preview.13***  <!-- eq:since 0.2.0-preview.13 symbol="string? Destination { get; init; }" src="src/eQuantic.UI.Primitives" -->

`TextRun.Destination`, porque un enlace en medio de un párrafo no tiene otro sitio donde vivir:

```csharp
new Text("", TypeRole.BodyM)
{
    Spans =
    [
        new TextRun("Read the "),
        new TextRun("getting started") { Destination = "/docs/start", Weight = FontWeight.SemiBold },
        new TextRun(" guide."),
    ],
}
```

Un `Link` alrededor de todo el `Text` convierte el párrafo entero en un enlace. Una `Row` de `Text`s
rompe entre **runs** y no entre palabras, así que una frase con tres fragmentos de código envuelve
en los fragmentos, que es justo por lo que el énfasis mezclado tiene que ser un solo `Text` con
`Spans` desde el principio. Entre esas dos, un enlace a mitad de frase sería inexpresable, y para la
prosa eso es la mayoría de los párrafos.

Un run también puede tener un TAMAÑO distinto de la prosa que lo rodea: `StyleOverride` en el run,
la misma vía de escape que es `Text.StyleOverride`. Código en línea a 13.5 dentro de un párrafo a 16
es el caso, y el run conserva la caja de línea del párrafo: fijar su propio line-height abriría un
hueco arriba y abajo, que es una línea, no un run. *Desde 0.2.0-preview.15.*

Un `Text` nunca es en línea por sí mismo: en la web es un bloque donde quiera que esté, con su
propia caja de línea a la altura que diga su estilo tipográfico (*desde 0.2.0-preview.61*). Como
span en línea dentro de un `Box` con padding se apoyaba en la línea de la caja, cuyo strut es la
fuente del cuerpo de la página, y una etiqueta 10/15 en una píldora salía de 26.5px de alto cuando
sus partes suman 21. Como bloque toma el ancho que le da su padre, igual que hace el `Text` de
Flutter bajo un ancho estrecho, así que su alineación se lee a lo largo de ese ancho. Una frase es
un `Text` con `Spans`: varios `Text`s dentro de un `HtmlElement` toman una línea cada uno.

La FORMA es universal: un `NSAttributedString` de Apple lleva un atributo `.link` en un rango, un
`Spannable` de Android lleva un `URLSpan`. Un enlace en línea es un run con un atributo en todas
partes, y no puede ser un nodo aparte, porque un nodo aparte es lo que rompe la línea.

El NOMBRE se sigue de la misma regla. Apple dice `link`, Android dice `URLSpan`, HTML dice `href`,
así que `href` es la palabra de un destino, y la capa abstracta no habla el idioma de ningún destino
(`Pressable`, no "Button"). Es `Destination` tanto en `Link` como en `TextRun`: lo que el valor ES,
que es una ruta o una URL, en una palabra que ninguno de los tres destinos posee.

> **`Spans` se realiza hoy en la web.** Photon realiza `Link` (recoge las regiones de enlace y les
> hace hit-test, entregando el destino a la costura de navegación del shell) pero no el destino por
> RUN, así que un párrafo con enlaces en línea se dibuja ahí como su texto, sin enlazar. Lo que
> falta es el hit-test por run, no el significado.

## La ruta en la que está una página

*Desde **0.2.0-preview.13***  <!-- eq:since 0.2.0-preview.13 symbol="class RouteValues" -->

Una página en `/docs/{slug}` lee el slug de su propio contexto:

```csharp
[Page("/docs/{slug}")]
public sealed class DocPage : StatelessComponent, IServerPrefetch
{
    private Doc? _doc;

    [ServerOnly]
    public async Task PrefetchAsync(IServiceProvider services, CancellationToken cancellationToken)
        => _doc = await services.GetRequiredService<IDocs>()
            .FindAsync(services.GetRequiredService<RouteValues>().Param("slug"), cancellationToken);

    public override VisualNode Build(ComponentContext context) =>
        Text(_doc?.Title ?? "Not found", TypeRole.Heading);
}
```

- `context.Route.Param("slug")` en `Build`, `services.GetRequiredService<RouteValues>().Param("slug")`
  en un prefetch (que corre antes de que haya un contexto, y recibe los servicios de la petición).
- Una navegación que mantiene el tipo de página reconstruye los componentes que leyeron la ruta, y ningún otro.
- `context.Route.Query("page")` para la query string.
- Nunca null; un nombre sin coincidencia responde `null`.

`IHttpContextAccessor` también funciona, y le cuesta a la página justo lo que la hace write-once: un
componente que sabe de ASP.NET es un componente que no puede correr en Photon. Leer un parámetro de
ruta es lo más corriente que hace una página, y si la manera de hacerlo es específica de la web,
entonces "write-once" vale para lo visual y no para la página.

La ruta se arma **antes** del prefetch, y eso es lo que importa: una página en `/docs/{slug}` carga
*por* el slug, así que una ruta que llega después del prefetch llega después de la única pregunta que
venía a responder.

Por petición, en un `AsyncLocal` como cualquier otro valor por petición, porque el SSR renderiza
peticiones concurrentes sobre instancias compartidas, y un slug guardado en un campo le entregaría
el documento de un visitante a otro.

## Entrar en el árbol, y salir de él

*Desde **0.2.0-preview.13***  <!-- eq:since 0.2.0-preview.13 symbol="protected virtual void OnMount()" src="src/eQuantic.UI.Primitives" -->

```csharp
public sealed class LiveRates : StatefulComponent
{
    private IDisposable? _subscription;
    private NetworkState _network;

    protected override void OnMount() =>
        _subscription = _status.Subscribe(state => SetState(() => _network = state));

    protected override void OnUnmount() => _subscription?.Dispose();

    public override VisualNode Build(ComponentContext context) => …;
}
```

Un constructor no puede ser el lugar donde cargar estado guardado, suscribirse a un dispositivo o
lanzar una petición: el build de un padre hace instancias **nuevas** cada vez y la posición del componente conserva la
retenida, así que todo lo que arranca un constructor arranca otra vez para una instancia que luego
se tira. `OnMount` corre una vez, en la instancia que se queda.

`OnUnmount` se entrega con él y no después, porque sin el segundo cada mount es una fuga.

Cuatro cosas que vale saber:

- **Se entrega cuando termina el fotograma**, no a mitad del build. Un hook que corriera dentro del
  build correría mientras su propio padre todavía se construye, así que un `SetState` desde ahí
  mutaría un árbol a medio producir.
- **El que sale se desmonta antes de que el que entra se monte**: el orden que permite a dos
  componentes compartir un recurso exclusivo a través de un cambio.
- **No significa "los píxeles existen".** Photon no tiene DOM del que leer geometría, así que un
  hook que lo prometiera no podría ser write-once. Significa: este componente está en el árbol, su
  build está a punto de mostrarse, y un `SetState` desde aquí agenda el siguiente fotograma en lugar de
  pelearse con el actual.
- **Un fotograma muestra lo que dijo un `SetState`.** Un fotograma construye los componentes que un
  `SetState` marcó, así que un campo cambiado sin uno solo aparece cuando otra cosa reconstruye su
  componente, en cualquier destino (*Desde 0.2.0-preview.64* en Photon).

Una RAÍZ de página no tiene padre que la monte: en Photon es una posición como las demás y se monta
cuando termina el primer fotograma, y en la web la base la monta en mount/hydrate.

## Shells adaptativos

Los shells de las plantillas ([Primeros pasos](GettingStarted-es#empezar-desde-una-forma-en-vez-de-una-página-en-blanco)) cambian su disposición con la ventana, y eso es la tesis write-once aplicada al primer archivo que tiene una aplicación.

Una plantilla por factor de forma negaría la tesis write-once en el primer archivo que abre quien
programa, así que esto es una ELECCIÓN de `dotnet new` sobre las dos plantillas. La forma vive en UN
archivo, `AppShell`, y nada más la nombra: en nativo, `Program.cs` dice `UseRoot<AppShell>()`
cualquiera que hayas elegido; en la web un shell es un componente corriente que cada página compone,
así que tiene una factory generada como cualquier otro y una página escribe `AppShell("/", …)`.
Cambiar la forma más adelante es un archivo, nunca el punto de entrada.

Las mitades adaptativas no llevan ningún listener: `AdaptiveNode` guarda los dos árboles, el servidor
escribe los dos detrás de media queries (la correcta está en pantalla en el primer pintado, antes de
que corra cualquier JavaScript) y, una vez hidratada la página, el navegador conserva la que cabe en la
ventana, como Photon maqueta solo esa: un control está una sola vez en el documento, y la mitad que la
ventana oculta no corre (*Desde 0.2.0-preview.71*). Una ventana que cruza el umbral dibuja la otra
mitad. Como una página servida todavía MONTA las dos mitades mientras se hidrata, todo lo que se ponga
en ambas corre dos veces, una instancia de componente en dos lugares, así que cada mitad construye sus
propios nodos, y un shell mantiene la página y la cabecera fuera de las mitades y adapta solo la
navegación a su alrededor. La página queda entonces una sola vez en el árbol, en el mismo lugar a
cualquier ancho. Una pantalla que tiene que estar dentro de las dos mitades conserva su estado entre
ellas con una `GlobalKey`, como hacen los shells nativos `tabs` y `drawer` (mira
[Componentes write-once](WriteOnceComponents-es#una-posición-que-se-mueve-globalkey)).

## Una posición que se mueve: `GlobalKey`

*Desde **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="class GlobalKey" src="src/eQuantic.UI.Primitives" -->

```csharp
public sealed class AppShell : StatefulComponent
{
    private readonly GlobalKey _screen = new("screen");

    public override VisualNode Build(ComponentContext context)
    {
        var phone = Column(children: [new ActivityScreen { GlobalKey = _screen }]);
        var wide = Row(children: [NavigationRail(Destinations, 0), new ActivityScreen { GlobalKey = _screen }]);
        return AdaptiveNode(phone, expanded: wide);
    }
}
```

Un componente conserva su estado mientras el mismo tipo esté en la misma posición. Una pantalla construida en las
dos mitades de un `AdaptiveNode` está en dos posiciones, así que una ventana que cruza el umbral (un teléfono
que pasa a horizontal) la vuelve a empezar. Una `GlobalKey` la hace una sola posición: colocada bajo otro padre
en el mismo frame, la posición se va con ella, con todo componente con estado que tenga debajo, y nada se
desmonta ni se monta por el movimiento. Es la `GlobalKey` de Flutter, y funciona igual en Photon y en el
navegador.

- **La identidad es la instancia.** Crea la clave una vez, en un campo del componente que construye el árbol, y
  entrega la misma instancia al nodo en cada build. Una clave creada dentro de `Build` es una clave nueva en
  cada frame.
- **Una posición a la vez.** Una clave colocada en dos posiciones en un mismo frame llena las dos, vuelve a
  empezar una de ellas y lo dice en desarrollo. Una página servida que guarda todas las mitades de un nodo
  adaptativo mientras se hidrata es la excepción: la posición de cada mitad es solo suya hasta que el navegador
  conserva una.
- **Lo que se mueve lee donde aterriza.** Un componente debajo de la clave lee el valor del
  `InheritedComponent` que hay encima de su nuevo lugar, y recibe `OnDependenciesChanged`.
- **No hace falta clave entre dos mitades del mismo tipo.** Cuando las dos mitades son el mismo componente, el
  que está en pantalla conserva su posición al cruzar el umbral por sí solo.

## Un valor para un subárbol

*Desde **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="abstract class InheritedComponent" src="src/eQuantic.UI.Primitives" -->

```csharp
public sealed class Basket(int count, VisualNode child) : InheritedComponent(child)
{
    public int Count { get; } = count;

    protected override bool UpdateShouldNotify(InheritedComponent old) => ((Basket)old).Count != Count;
}

public sealed class BasketBadge : StatelessComponent
{
    public override VisualNode Build(ComponentContext context) =>
        Text($"{context.DependOn<Basket>()?.Count ?? 0}", TypeRole.BodyM);
}
```

Una página que guarda un valor que lee todo su subárbol no lo pasa por cada constructor del camino:
coloca un `InheritedComponent` sobre el subárbol, y un componente en cualquier punto debajo lee el más
cercano con `context.DependOn<T>()`. Cuando la página construye de nuevo y coloca un valor cuyo
`UpdateShouldNotify` responde true, los componentes que lo leyeron construyen de nuevo en el mismo
frame, y el subárbol entre ellos no. `context.Find<T>()` lee un valor una vez, y no construye de nuevo
cuando cambia. Un `StatefulComponent` oye el cambio en `OnDependenciesChanged()`, antes de construir.

- Mantén el hijo del valor construido una vez (un campo del estado de la página): un hijo construido de
  nuevo en cada build es un subárbol nuevo, y construye todo lo que contiene.
- En Photon un componente lee el tema, la densidad y la escala de texto de la misma manera, así que un
  cambio de densidad construye lo que lee la densidad, y nada más.
- En la web y en el servidor un componente los lee de la misma manera, también en el navegador, y una
  navegación que mantiene el tipo de página construye lo que leyó la ruta (`context.Route`) y nada más.
  Un correo se construye sin árbol, y sus búsquedas responden null.
- `new Theme(value, child)` entrega otro tema a su subárbol: un componente debajo de él lee ese tema en
  `context.Theme`, un componente a su lado lee el de la app, y un tema nuevo construye lo que lo leyó.
  Las tipografías del texto debajo de él siguen el tema del subárbol en todos los destinos, como dice la
  sección siguiente. El tamaño de un rol, el color por defecto de un texto y un color que un destino
  elige por sí mismo para un nodo (el texto de un campo, un caret, la sombra de una elevación) siguen
  el tema de la app.

### Una sección con sus propias tipografías

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="EffectiveTypeStyle.Resolve(this eQuantic.UI.Primitives.TextEntry! entry, eQuantic.UI.Primitives.IAppTheme! theme, eQuantic.UI.Primitives.IAppTheme! faces)" src="src/eQuantic.UI.Primitives" -->

Una parte de la pantalla que se lee en otra tipografía se envuelve en un tema que nombra las suyas,
`TextFamily` para el texto y `MonoFamily` para el código. Todo texto debajo de él, su código y los
componentes construidos dentro (un `CodeBlock`, una `Spreadsheet`, las filas de una lista) se leen en
esas tipografías en la web, en Photon y en un correo, y a ningún componente se le pasa una tipografía
como argumento. Un componente que mide texto, un editor de código que coloca su caret, mide en la
tipografía en que dibuja.

```csharp
public sealed class PricingTheme(IAppTheme inner) : IAppTheme
{
    public FontFamily? TextFamily => new("Fraunces");
    public FontFamily? MonoFamily => new("Victor Mono");
    // …the rest delegates to inner
}

// in a component's Build
new Theme(new PricingTheme(context.Theme),
    Column(gap: Space.S3, children: [
        Text("Pricing", TypeRole.Heading),
        Text("dotnet add package eQuantic.UI", TypeRole.Caption, mono: true)]))
```

- Un texto o un rol que nombra una familia propia la conserva.
- Una familia que trae archivos la declara la página que la usa: nombrarla en el tema de la sección
  basta, y una página que no llega a la sección no declara nada.
- Gana el tema más cercano, así que una sección dentro de una sección lee en la de dentro. Un tema que
  no nombra `TextFamily` fija la tipografía de la plataforma.
- No cambia nada donde una sección nombra las tipografías de la propia app: su salida es la que tenía
  sin el `Theme`.
- Un puente dibujado en un tema propio (`new VisualNodeComponent(node, brand)`) es una sección así en la web, como en
  Photon: donde las fuentes de su tema difieren de las de la página, su raíz las lleva y su texto se compone y se
  mide en ellas. Un puente sin tema propio se dibuja en el tema de la página.

## Probar un árbol sin servidor

Un componente es un valor, así que afirmar sobre lo que renderiza cuesta un assert, no un proceso.
El realizador web es público y los propios tests del framework usan exactamente esto:

```csharp
using eQuantic.UI.Primitives;
using eQuantic.UI.Web;

var html = HtmlRenderer.RenderNode(
    WebRealizer.Lower(new PriceTag(1999), PhotonTheme.Instance).Render());

html.Should().Contain("R$ 19,99");
```

Tres pasos, porque cada uno hace una cosa: `Lower(node, theme)` realiza el árbol, `.Render()`
convierte el elemento realizado en un `HtmlNode`, y `HtmlRenderer.RenderNode(...)` escribe ese nodo
como marcado. Pararse en `.Render()` te da el nodo, que es útil cuando la afirmación va sobre la
estructura (`.Tag`, `.Attributes`) y no sobre el texto, que es lo que quieren la mayoría de los
tests del propio framework. Sin un sumidero de estilos los estilos se quedan en línea, que es lo que
quieres en un test: la forma de clase atómica es para la página, y afirmar sobre un hash de
contenido es afirmar sobre un artefacto de build.

Dos cosas que esto da más allá de la velocidad. Un test puede renderizar el MISMO nodo para los dos
realizadores y comparar qué hizo cada uno con él, que es cómo se sostiene el contrato de paridad de
layout. Y un componente que lanza queda capturado por la frontera, así que un subárbol roto falla su
propio assert en vez de llevarse la suite con él.
