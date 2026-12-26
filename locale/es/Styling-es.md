# Arquitectura de estilos de eQuantic.UI

> 🌐 Esta página en: [English](Styling) · [Português](Styling-pt-BR) · **Español** · [Français](Styling-fr) · [Deutsch](Styling-de)

## Filosofía central

**eQuantic.UI** ofrece una experiencia de desarrollo (DX) **inspirada en Flutter** mientras aprovecha
toda la potencia de cada destino de renderizado. La arquitectura de estilos se apoya en tres pilares:

1.  **Abstracción**: los componentes escriben _qué_ estilizar, como valores tipados de C#, nunca
    cadenas de CSS.
2.  **Una semántica, dos destinos**: el mismo vocabulario de estilos conduce valores dp en nativo
    (Photon) y CSS en la web.
3.  **Rendimiento**: generación y deduplicación de clases en tiempo de build, sin sobrecoste de un
    runtime de CSS-in-JS.

---

## 1. Estilizar componentes: C# tipado, sin plano CSS

El estilo de los componentes se escribe enteramente en C# tipado (`BoxStyle`, `StyleDiff`, tokens de
diseño) y lo baja el **motor de estilos atómico**: cada declaración corriente se convierte en UNA
clase atómica deduplicada, idéntica byte a byte entre SSR (C#) e hidratación (TS); los colores del
tema referencian custom properties `var(--eq-color-*)`. Los estados de hover y focus, la
adaptabilidad por clase de tamaño de ventana, el posicionamiento sticky y los transforms son todos
parte del vocabulario, sin nada de JavaScript involucrado.

### Una clase dibuja una declaración

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="uint HashState(" src="src/eQuantic.UI.Web" -->

Una clase atómica se nombra con un hash de su declaración, y un hash es corto, así que a dos declaraciones se les
puede proponer el mismo nombre. La página guarda a qué declaración se dio cada nombre, y un nombre ocupado
nunca se comparte: la segunda declaración toma otro. Lo que una app dibuja a partir de sus datos, la dirección
de un avatar o un ancho calculado, nunca se dibuja por tanto con la regla de otro elemento, ni cambia el
aspecto de otro. El id de un degradado en un dibujo vectorial sigue la misma regla.

El navegador lee los nombres que dio el servidor en los propios estilos de la página antes de nombrar nada, así
que la página se hidrata con las clases con las que se sirvió. Nada cambia en lo que una app escribe.

### El hover es derivado, y es solo de puntero

*Desde **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol="MidpointWith" src="src/eQuantic.UI.Primitives" -->

La paleta de variantes se queda en cinco sub-tokens; el hover se resuelve por DERIVACIÓN:
`VariantColors.Hover` es el punto medio por canal de `Base` → `Pressed`
(`ColorToken.MidpointWith`, el mismo color en el que aterriza
`color-mix(in srgb, Base 50%, Pressed)`), y las variantes discretas hacen hover sobre
`SurfaceSubtle`. Los componentes lo escriben como un diff `BoxStyle.Hover` corriente, así que los
dos realizadores ya sabían pintarlo: la web como una regla atómica `:hover`, Photon a través de la
pipeline de puntero.

Dos reglas van en la emisión misma. Cada regla atómica `:hover` se envuelve en
`@media (hover: hover)`, así que el hover emulado y pegajoso de un navegador táctil no encuentra
ninguna regla, y la puerta envuelve la regla, nunca el hash, así que SSR e hidratación siguen
comparando cadenas de clase idénticas. Y en Photon el hover se rastrea por la POSICIÓN del nodo como una
CADENA de todo lo que está bajo el puntero, porque el `:hover` de CSS coincide con cada ancestro:
hacer hover sobre el disparador de un tooltip hace hover sobre el tooltip también, y una
reconstrucción de componente, que reemplaza cada instancia de nodo, conserva el hover que repintó.

### Un color que un componente deriva corre en el navegador

*Desde **0.2.0-preview.60***  <!-- eq:since 0.2.0-preview.60 symbol="TwinIsDataAttribute" src="src/eQuantic.UI.Primitives" -->

El navegador guarda un `Color` como datos planos, `{ r, g, b, a }`, porque los estilos del runtime,
el design system generado y un payload de hidratación lo construyen todos sin un constructor. El
código del lado del navegador de un componente sigue escribiéndolo como C#: `Brand.WithOpacity(0.8f)`,
`a.MidpointWith(b)`, `new Color(…)`, `default(Color)`, `$"{color}"`, y un grupo de métodos como
`Func<float, Color> fade = Brand.WithOpacity`. eqc baja cada uno al `Color` del runtime, y el texto es
el texto de record que escribe .NET, `Color { R = 248, G = 113, B = 113, A = 204 }`. Un hueco de interpolación alineado, uno con formato y `string.Format` escriben el mismo texto, alineado, y un `Curve` también (*Desde 0.2.0-preview.64*).

Un tipo propio de la aplicación llamado `Color` se construye como el de la aplicación, no como el del
vocabulario.

### Una curva que un componente hace corre en el navegador

*Desde **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="[TwinIsData(" src="src/eQuantic.UI.Primitives/Theme/Tokens.cs" -->

Una `Curve` también es dato plano en el navegador, `{ x1, y1, x2, y2 }`, donde quiera que el
navegador se encuentre una: un preset, la curva de un rol de movimiento, el easing de una
transición, una curva que hace un componente, una curva en el estado de una página. Así que el
código del lado del navegador de un componente lee y hace una curva como lo hace C#:
`Curve.Standard.X1`, `Motion.Press.Curve`, `new Curve(0.2f, 0.9f, 0.3f, 1.25f)` como `Easing` de un
`TransitionSpec`, `==`, `with`, una deconstrucción, y `$"{curve}"`, que imprime
`Curve { X1 = 0.2, Y1 = 0, X2 = 0, Y2 = 1 }` como hace .NET.

```csharp
var easing = new Curve(0.2f, 0.9f, 0.3f, 1.25f);
var style = new BoxStyle
{
    Transition = new TransitionSpec(StyleChannels.Colors, 150) { Easing = easing },
};
```

El evaluador se queda en el servidor y en los shells nativos. Una transición web es una función de
temporización de CSS, así que el navegador evalúa la curva él mismo, y un componente que llama a
`curve.Ease(t)` o a `CurveEvaluator.Ease(curve, t)` falla el build con `EQ2010`. Entrega la curva a un
`TransitionSpec`, o llama al evaluador desde código de servidor.

### Un estado cambia cualquier miembro del estilo

*Desde **0.2.0-preview.60***  <!-- eq:since 0.2.0-preview.60 symbol="sealed record StyleDiff" src="src/eQuantic.UI.Primitives" -->

Un `StyleDiff` es el aspecto que tiene una caja mientras un estado está activo: `BoxStyle.Hover` bajo
el puntero, y `BoxStyle.Focus` y `BoxStyle.Pressed` mientras su control está enfocado o pulsado (más
abajo). Cada miembro que fija se aplica, en la web y en Photon, y cada miembro que deja sin fijar
conserva el valor de la base.

```csharp
Box(new BoxStyle
{
    Background = theme.Surface,
    Elevation = 1,
    Shadows = [new ShadowSpec(0, 12, 30, -12, glow)],
    Transition = new TransitionSpec(StyleChannels.Transform | StyleChannels.Shadow),
    Hover = new StyleDiff
    {
        Transform = Transform2D.Translate(0, -2),
        Elevation = 3,
        Shadows = [new ShadowSpec(0, 16, 36, -12, glow)],
    },
}, content)
```

Esa tarjeta se levanta 2dp y profundiza su resplandor bajo el puntero, y se desliza en los dos
sentidos. Lo que hace cada miembro mientras el estado está activo:

- `Background`, `Border`, `Opacity` y `BackdropBlur` reemplazan los de la base.
- `Transform` reemplaza el `Transform` de la base, igual que una regla de CSS reemplaza `transform`:
  una tarjeta rotada en reposo y levantada en hover declara los dos en su hover,
  `Transform2D.Rotate(2).WithTranslate(0, -2)`, y `Transform2D.Scale(1)` deshace el de reposo.
- `Elevation` y `Shadows` cambian su parte de UNA lista de sombras, y el resto de la lista se queda: los `Shadows`
  del estado reemplazan los de la caja, y las sombras de la elevación se quedan
  ([Las sombras de una caja](#las-sombras-de-una-caja)). Un estado que no deja nada que dibujar escribe una lista que no
  dibuja nada.
- Un `Background` es el relleno entero de la caja: mira [Un estado que fija un relleno](#un-estado-que-fija-un-relleno).

Una sombra sin desplazamiento, desenfoque ni expansión no dibuja nada, así que se deja fuera de la
lista en los dos destinos. Bajo una `Transition`, los dos destinos deslizan la opacidad, el
transform, los colores y cada sombra, las personalizadas incluidas, y una sombra que un estado añade
o quita aparece o desaparece con un fundido (Photon desde la 0.2.0-preview.61). Una caja levantada se
lleva además su área de impacto, en la web como hace cualquier transform de CSS y en Photon igual, así
que un puntero que descansa en el borde del que la caja se aparta puede levantarla y dejarla caer otra
vez. Mantén un levantamiento pequeño, o pon el hover en una caja que no se mueva.

`StyleDiff` es una clase: un miembro de un estado se lee como `Hover!.Background`, y una caja que no
declara ningún estado lleva un null en su lugar.

#### Un estado cambia también las esquinas y el tamaño

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="public CornerRadii? CornerRadius { get; init; }" src="src/eQuantic.UI.Primitives/Nodes/StyleDiff.cs" -->

`CornerRadius`, `Width` y `Height` también son miembros de un `StyleDiff`. Qué hace cada uno, y cómo se desliza, está en
[Un estado cambia la forma y el tamaño de una caja](FieldsAndStyles-es#un-estado-cambia-la-forma-y-el-tamaño-de-una-caja).

### La pulsación y el foco de un control

*Desde **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="public StyleDiff? Pressed" src="src/eQuantic.UI.Primitives" -->

Un hover, una pulsación y un foco de teclado le ocurren a un CONTROL, al `Pressable`, así que `Hover`,
`Pressed` y `Focus` se aplican a cada caja dentro del control, hasta un control anidado en él, mientras está
en hover, pulsado o enfocado: la superficie, y cualquier cosa en ella que diga cómo se ve entonces, como
una flecha que se mueve mientras el botón está en hover con el puntero sobre su etiqueta. Una caja fuera
de todo control hace su propio hover.

```csharp
Pressable(Box(new BoxStyle
{
    Background = theme.Surface,
    Elevation = 2,
    Transition = new TransitionSpec(StyleChannels.Transform, Motion.BaseMs),
    Pressed = new StyleDiff { Transform = Transform2D.Scale(0.985f) },
    Focus = new StyleDiff { Background = theme.SurfaceSubtle },
}, label), onPressed: save)
```

Ese control se hunde al 98,5% y vuelve, y toma un relleno más discreto con el foco del teclado, en los dos destinos. Las
reglas:

- Cuando los estados se encuentran, una pulsación le gana a un foco y un foco le gana a un hover,
  miembro por miembro, como los ordena el contrato de interacción del design system. Un relleno
  pulsado es el `Background` del diff `Pressed` de la caja que rellena, así que sigue el mismo orden
  que el resto del diff.
- El anillo de foco se dibuja al lado de las sombras de la caja: un control elevado o con resplandor
  conserva su elevación y su resplandor mientras tiene el foco.
- Una pulsación o un foco `Simulated` dibuja lo que dibuja uno real, el anillo incluido.
- La pulsación y el foco de un control se detienen en un control anidado en él: pulsar una fila deja
  el botón que contiene como está, pulsar el botón deja la fila como está, y una imagen `Simulated`
  de la fila muestra solo la fila.
- Dentro de un control el hover es del control. Una caja dentro de un control deshabilitado sigue
  haciendo su propio hover.
- Un control cuyas cajas no declaran relleno pulsado conserva su propio relleno mientras está
  pulsado.
- Una transición que declara la superficie es la suya: el fundido del relleno pulsado es un valor por
  defecto que una `Transition` en la caja sobrescribe, así que una pulsación que escala se desliza.
- Un control deshabilitado no muestra pulsación ni foco, en los dos destinos: no cuando se
  deshabilitó mientras se mantenía pulsado, no en una imagen `Simulated`, y no cuando un control
  habilitado a su alrededor está pulsado.

Donde los destinos difieren: Photon no tiene tecla mantenida, una tecla activa su control al bajar,
así que un diff `Pressed` se muestra para una tecla mantenida solo en la web.

`Focus` sigue el foco de su control, no el `:focus-visible` propio de la caja, que una caja nunca
tiene.

#### Un control deshabilitado, y un control de varios nodos

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="public bool Disabled { get; init; }" src="src/eQuantic.UI.Primitives/Nodes/Control.cs" -->

Una caja dentro de un control deshabilitado tampoco muestra hover. Un control de varios nodos, la etiqueta y la caja de un
campo, por ejemplo, dice que es uno solo con `Control` ([Un control hecho de varios nodos](Interaction-es#un-control-hecho-de-varios-nodos)).

### Un color que hereda el texto de dentro

*Desde **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="public ColorToken? Foreground" src="src/eQuantic.UI.Primitives" -->

`BoxStyle.Foreground` es el color que toman el texto, los iconos, los vectores y los spinners dentro de una caja cuando
no nombran uno propio, el `DefaultTextStyle` y el `IconTheme` de Flutter. El diff de un estado puede
cambiarlo, así que una etiqueta y su flecha se aclaran juntas:

```csharp
Pressable(Box(new BoxStyle
{
    Background = theme.Surface,
    Foreground = theme.TextSecondary,
    Hover = new StyleDiff { Foreground = theme.TextPrimary },
}, Row(gap: Space.S2, children: [
    Text("Read the docs", TypeRole.Label),
    Icon(Icons.ChevronRight, 16),
])), onPressed: open)
```

Decide la caja más cercana encima que declara uno, y sin ninguna el texto es el `TextPrimary` del tema.
Un `Color` que el texto o el icono nombra es suyo y se queda. En la web un texto sin color no escribe
ninguno y lo hereda, como hace un icono.

`Transform2D.FractionalTranslate(x, y)` mueve una caja en fracciones de su propio tamaño, el
`FractionalTranslation` de Flutter: `-1.3` es el 130% de su ancho hacia la izquierda, sea cual sea ese
ancho, así que una banda puede empezar fuera del botón que cruza en el hover. Se suma a la traslación en
unidades.

### El aspecto que hereda el contenido

*Desde **0.2.0-preview.73***  <!-- eq:since 0.2.0-preview.73 symbol="public ContentStyle? Content" src="src/eQuantic.UI.Primitives" -->

`BoxStyle.Content` es un `ContentStyle` (`Role`, `Type`, `MaxLines`, `Align`, `IconSize`): lo que un `Text` y un `Icon`
dentro de una caja toman cuando no nombran nada propio, junto a `Foreground`, el `DefaultTextStyle` y el `IconTheme`
de Flutter. Dos `ContentStyle` se combinan miembro a miembro (`ContentStyle.Merge(under, over)`), así que una caja que
declara solo `MaxLines` conserva el `Role` de la caja que la rodea.

```csharp
Box(new BoxStyle
{
    Content = new ContentStyle { Role = TypeRole.Label, MaxLines = 1, IconSize = 16 },
}, Row(gap: Space.S2, children: [
    "Read the docs",                       // a string is a node: a Text naming nothing
    Icon(Icons.ChevronRight),
]))
```

Decide la caja más cercana que declara un miembro, y sin ninguna el texto es `BodyL`, sin límite de líneas,
alineado al inicio, y el icono mide 24 dp. Un texto que nombra su
propio `Role` conserva entero el tipo de ese papel. Por eso `Text.Role`, `Text.MaxLines`, `Text.Align` e `Icon.Size`
son opcionales.

Un `string` se convierte implícitamente en un nodo, un `Text` sin nombrar nada, así que `Column(children: ["Title"])`
funciona y un componente que recibe su contenido como nodo sigue leyendo `Button("Save")`, con el aspecto de la caja en que está.

### Una cabecera por debajo de la que el contenido se desplaza

*Desde **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="ScrolledThreshold" src="src/eQuantic.UI.Primitives" -->

```csharp
new Pinned(header)
{
    Float = true,
    ScrolledStyle = new StyleDiff
    {
        Background = theme.Surface,
        Elevation = 2,                  // el scrolledUnderElevation de Flutter
        BackdropBlur = 24,
    },
    Transition = new TransitionSpec(StyleChannels.Colors | StyleChannels.Shadow),
}
```

Cada miembro de `ScrolledStyle` se aplica, en la web y en Photon, mientras la superficie a la que la
cabecera se fija se ha desplazado más allá de `Pinned.ScrolledThreshold` (8dp). Una cabecera no dibuja nada propio, así que el diff declara todo lo que muestra. Bajo la `Transition` de la
cabecera, entra y sale deslizándose en los dos destinos.

La superficie es aquella a la que `position: sticky` se fija: el `ScrollView` más cercano alrededor de
la cabecera, o la página cuando no está en ninguno. Una cabecera dentro de un panel que se desplaza
sigue al panel, no a la ventana. En Photon la página misma nunca se desplaza, así que una cabecera
fuera de todo `ScrollView` nunca está desplazada ahí.

#### La línea bajo una cabecera desplazada

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="public static Border Only(BorderSides sides" src="src/eQuantic.UI.Primitives/Nodes/Border.cs" -->

La línea fina de una cabecera es un `Border` en su lado inferior, el borde por debajo del que se desplaza el contenido,
declarado en el `ScrolledStyle`:

```csharp
ScrolledStyle = new StyleDiff
{
    Background = theme.Surface,
    Border = Border.Only(BorderSides.Bottom, 1, theme.Border),
}
```

### Lo que hay dentro de una cabecera que se desplaza

*Desde **0.2.0-preview.70***  <!-- eq:since 0.2.0-preview.70 symbol="StyleDiff? Scrolled { get; init; }" src="src/eQuantic.UI.Primitives" -->

`BoxStyle.Scrolled` es el aspecto de una caja dentro de una cabecera `Pinned` mientras esa cabecera está
desplazada, desde el momento en que se aplicaría su propio `ScrolledStyle`. Así una cabecera cambia lo
que muestra a medida que la página se desplaza, con una transición y sin reconstruir nada. Una cabecera
de sitio con un sello grande arriba de la página, que deja paso a una marca pequeña con el nombre de la
marca cuando la página se ha desplazado:

```csharp
var glide = new TransitionSpec(StyleChannels.Opacity | StyleChannels.Transform, Motion.BaseMs);

Pinned(Link("/", Stack(Alignment.CenterStart, children: [
    Box(new BoxStyle
    {
        Transition = glide,
        Scrolled = new StyleDiff { Opacity = 0, Transform = Transform2D.Scale(0.6f) },
    }, badge),
    Box(new BoxStyle
    {
        Opacity = 0,
        Transition = glide,
        Scrolled = new StyleDiff { Opacity = 1 },
    }, markAndName),
]), label: "Home"))
```

Las dos capas se dibujan, una sobre otra, y cada una dice qué aspecto tiene desplazada; la `Transition`
de la propia caja desliza el cambio en los dos sentidos, en la web y en Photon. Las reglas:

- Decide la cabecera MÁS CERCANA alrededor de la caja. Una lista con su propia cabecera de grupo fijada,
  dentro de un riel fijado, sigue a la lista y no a la página. En la web eso vale para una cabecera
  anidada en otra; un tercer nivel que vuelve a alternar va más allá de lo que una regla CSS puede
  decir, y Photon sigue a la cabecera más cercana a cualquier profundidad.
- Una caja fuera de toda cabecera nunca muestra su diff `Scrolled`. Una cabecera que no estiliza nada
  propio se sigue igualmente.
- Los estados de un control se aplican encima: el estilo de la propia caja, luego `Scrolled`, luego `Collapsed`
  (la sección siguiente), luego `Hover`, `Focus` y `Pressed`, miembro a miembro. Un enlace en una cabecera que se oscurece al
  desplazarse sigue iluminándose bajo el puntero.
- Una capa desvanecida con `Opacity = 0` sigue ahí para pulsarla, y se sigue leyendo: pon las dos capas
  dentro del mismo enlace, como arriba, para que cualquiera lleve al mismo sitio con un solo nombre.

### Una caja que sigue la contracción de su cabecera

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="StyleDiff? Collapsed" src="src/eQuantic.UI.Primitives" -->

`BoxStyle.Collapsed` es el aspecto de una caja cuando la cabecera que la rodea se ha contraído, y la caja se mezcla
con él en proporción a cuánto se ha contraído la cabecera. Una cabecera se contrae cuando su
`Pinned.CollapseExtent` es mayor que cero: se va desplazando fuera esos puntos y entonces se fija, y su fracción
va de 0 en reposo a 1 una vez fijada. Un `SliverPersistentHeader` y un `SliverAppBar` escriben ese `Pinned` por ti
([Listas y datos](ListsAndData-es#sliverpersistentheader-slivermainaxisgroup-y-sliverappbar-cabeceras-que-se-fijan-y-se-contraen)), y una cabecera propia se escribe así, una cabecera de 200 de alto que fija sus últimos
56 puntos:

```csharp
Pinned(
    Box(new BoxStyle
    {
        Height = SizeValue.Fixed(200),
        Background = theme.Surface,
        Collapsed = new StyleDiff { Elevation = 2 },                    // gains its shadow as it collapses
    }, Box(new BoxStyle
    {
        Collapsed = new StyleDiff { Opacity = 0, Transform = Transform2D.Translate(0, 108) },   // the cover fades and drops
    }, cover)),
    offset: 0,
    collapseExtent: 144)
```

La mezcla sigue el desplazamiento fotograma a fotograma en la web y en Photon, sin reconstruir nada. Las reglas:

- **El orden** es el estilo de la propia caja, luego `Scrolled`, luego `Collapsed`, luego `Hover`, `Focus` y
  `Pressed`, miembro a miembro. Una barra que gana sombra al contraerse sigue iluminándose bajo el puntero.
- **Se mezcla a partir del valor de la propia caja** de cada miembro que nombra, no del desplazado. Un miembro
  que nombran `Scrolled` y `Collapsed` se queda con la mezcla de la contracción.
- **Acepta** los colores (`Background`, `Foreground` y los de un `Border`), `Opacity`, `Transform`, `Elevation`,
  `Shadows` y `BackdropBlur`.
- **Rechaza un `Background` que no sea un color liso, y un borde de forma distinta a la del borde de la caja**, donde
  se escribe el `BoxStyle`, con una `ArgumentException` que nombra el miembro: un degradado, un patrón o varias capas
  no se mezclan entre dos aspectos, y el ancho de un borde mueve el layout donde una contracción solo mueve la pintura.
- **Decide la cabecera que se contrae MÁS CERCANA.** Una cabecera que no contrae nada deja pasar la que la
  rodea, así que la toolbar fijada dentro de una barra que se contrae sigue a la barra. (`Scrolled` sigue a la
  cabecera más cercana, contraiga lo que contraiga.) Una caja que no está en ninguna cabecera que se contraiga
  nunca muestra su diff `Collapsed`.
- **Un miembro que `Collapsed` nombra no se desliza.** La `Transition` de la caja lo deja fuera, o el valor de
  cada fotograma iría por detrás del desplazamiento; un hover sobre ese mismo miembro salta por lo mismo.
- **Una capa desvanecida a `Opacity = 0` sigue ahí para pulsar, y sigue leída**, como las de `Scrolled`.
- Una página que se renderiza en el servidor muestra el aspecto en reposo, y el navegador lo corrige al
  desplazamiento restaurado antes del primer pintado.

Flutter reconstruye una cabecera que se contrae a partir de su `shrinkOffset` en cada fotograma de
desplazamiento. Aquí el aspecto se declara y no se reconstruye nada. No se ofrece una curva que no sea lineal,
ni otro hijo en un encogimiento: dos capas con opacidades opuestas hacen lo segundo, como el ejemplo de
`Scrolled` de arriba.

### Qué está encima

*Desde **0.2.0-preview.23***  <!-- eq:since 0.2.0-preview.23 symbol="ChromeLayer" src="src/eQuantic.UI.Web" -->

Photon pinta en ORDEN DE HIJOS: un hermano posterior está encima, y no hace falta decir nada. CSS deja
de funcionar así en el momento en que las cajas adquieren contextos de apilado, así que el realizador
web deja escrito lo que el nativo da gratis, en las palabras propias del design system, nunca en las
de CSS.

**`Elevation` decide qué está por encima, no solo cuán profunda es la sombra.** Una sombra y nada
más sería media frase: una superficie elevada que cualquier cosa pintada después tapa no
está elevada. Los niveles 1 a 5 son el plano de CONTENIDO, y son los únicos números que escribe quien
programa.

**El chrome es un plano, no una tarjeta elevada.** Cualquier cosa fijada (una cabecera `Pinned`,
flotante o en el flujo) se sitúa por encima de toda elevación de contenido, nunca en un
escalón propio, que sería un número compitiendo con otros números: dale a la elevación el rango 1
a 5 y una tarjeta meramente elevada superaría a la cabecera en el apilado y se desplazaría por encima
de ella.

Por eso `Pinned` no tiene `Layer` y nunca lo tendrá. Un z-index es vocabulario de CSS, y a quien
programa y tiene que elegir uno se le está pidiendo saber qué números eligió todo lo demás. La
elevación dice *cuán alto*, el realizador decide *cómo se escribe eso*, y el chrome no está en la
misma escala que el contenido.

Una excepción a *una declaración, una clase*, y no es una excepción en absoluto una vez nombrada: un
**prefijo de proveedor no es una declaración propia**, es la misma escrita para otro motor. El par
comparte una clase cuya regla nombra las dos, la propiedad estándar al final. Sola en una regla,
`-webkit-backdrop-filter` la descarta entera un motor que solo acepta el nombre estándar
(`insertRule` deja una regla VACÍA en Chromium, medido), así que la clase se computaría, se hashearía,
se emitiría, se pondría en el elemento y no haría nada. *Desde 0.2.0-preview.21.*

**Una clase atómica es el selector más débil que existe.** Una clase es especificidad (0,1,0), así que
cada regla de la hoja de estilos generada que nombre un elemento (`.eq-spinner rect` es (0,1,1))
supera a la clase que lleva un nodo. Eso hace que la restricción sea unidireccional: la hoja generada
nunca debe declarar una propiedad que un nodo pueda llevar atómicamente, y un **atajo cuenta**,
porque escribe cada propiedad larga que deja fuera.

El spinner es el caso medido. Sus ocho barras llevan cada una su propio `animation-delay` negativo, y
esa fase ES la rotación; un fundido a su lado escrito como
`animation: eq-spinner-fade 800ms linear infinite` escribiría en silencio `animation-delay: 0s`
sobre las ocho, y el anillo renderizado en el servidor pulsaría en el sitio en lugar de girar. Por
eso esa regla se escribe en propiedades largas, y una guarda afirma que nada salvo Reduce Motion
declara el retardo de una barra. La misma forma que el prefijo de proveedor de arriba: la clase se
computa, se hashea, se emite, se pone en el elemento, y gana otra cosa.

#### Una cabecera fijada en Photon

*Desde **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="ReturnToDocument" src="src/eQuantic.UI.Native.Components" -->

En Photon una cabecera fijada se pinta después de los otros hijos de su padre, y una flotante después
de ellos: se dibuja sobre las filas que se desplazan debajo y recibe las pulsaciones sobre ella. Sus
controles conservan su lugar para el Tab, sus atajos el suyo para un acorde, y sus regiones vivas el
suyo para quien escucha.

### La tipografía de código

*Desde **0.2.0-preview.7***  <!-- eq:since 0.2.0-preview.7 symbol="eq-font-mono" -->

Un fragmento monoespaciado (un `Text` con `Mono`, un fragmento enriquecido, un `CodeBlock`) se dibuja
en la `MonoFamily` del tema en que está, y en la pila monoespaciada de la plataforma cuando ese tema no
nombra ninguna. Tu propia tipografía de código se nombra en el tema, en C#, y no escribes CSS para ello:

```csharp
public FontFamily? MonoFamily => new("JetBrains Mono");   // en tu IAppTheme
```

Una sección envuelta en un tema propio, `new Theme(value, child)`, fija su código en la `MonoFamily` de
ese tema; [Componentes write-once](WriteOnceComponents-es) lo muestra. Una familia que trae archivos la
declara la página que la usa.

El **medidor lee la misma tipografía**, y eso no es un detalle de implementación que puedas ignorar si
entregas un editor de código: `CodeEditor` coloca su caret a partir de un avance de columna medido, así
que medir en una tipografía mientras se dibuja en otra pone el caret al lado del carácter en el que
está en lugar de debajo. Mide en la tipografía del tema más cercano por encima del editor.


El motor completo (leyes, pseudo-estados, clases de tamaño, la hoja de estilos generada) está
documentado en [DesignSystem](DesignSystem-es). El vocabulario abstracto mismo (`Box`, `Row`/`Column`,
`Grid`, `Stack`, …) está documentado en [Componentes write-once](WriteOnceComponents-es).

### Theming = proveer un `IAppTheme`

Los temas también son C# tipado (colores como pares claro/oscuro de `ColorToken`, roles tipográficos,
escala de formas, elevación) seleccionados en una línea y puenteados de SSR al cliente:

```csharp
builder.Services.AddUI(options =>
{
    options.ScanAssembly(typeof(Program).Assembly)
           .UseTheme(PhotonTheme.Instance);          // o MaterialTheme.FromSeed(color)
});
```

Se entregan dos implementaciones: **PhotonTheme** (la de por defecto) y **MaterialTheme** (Material 3
de verdad, incluido el color dinámico a partir de una semilla). Cambia el tema y cada componente
cambia de marca, en servidor y en cliente, en web y en nativo. El cambio claro/oscuro en tiempo de
ejecución es un servicio (`IThemeController`); vea [DesignSystem](DesignSystem-es).

Un tema también responde con qué dibuja datos un **gráfico**: `IAppTheme.Data` es una `DataPalette`:
ocho colores de serie en un orden fijo (identidad), una rampa secuencial de un solo matiz (magnitud),
un par divergente sobre un punto medio neutro (polaridad), cuatro pasos de estado reservados (estado)
y un gris de de-énfasis. Viene con una paleta de referencia validada por defecto, así que un tema que
nunca pensó en gráficos sigue sirviendo uno correctamente; un tema con rampas de marca sobrescribe
`Data` y somete el resultado a la misma auditoría, `PaletteAudit` (luminosidad y croma en OKLab,
separación para visión del color, contraste), que es lo que hace que una paleta sea segura de cambiar.
Una novena serie se rechaza por nombre, nunca se le da un matiz generado. El plan detrás de esto es
`docs/CHARTS-PLAN.md` en el repositorio.

#### Y cuándo NO echar mano de un token

Un token INVIERTE con el modo, y es ese todo su propósito, y es por eso que casi todo debería ser
uno. Así que la excepción es cualquier cosa cuyo significado no se invierte.

El caso que encontró esto: un brillo especular en una burbuja, pintado con `TextInverse` porque en
modo claro eso es blanco y un brillo es blanco. En modo oscuro el mismo token es azul marino, así que
la aplicación dibujaba un borrón oscuro exactamente donde va un reflejo. **La luz es un blanco
explícito, nunca un token**: un reflejo es luz y no primer plano, y la luz no se vuelve oscura cuando
la interfaz lo hace. El mismo razonamiento cubre una sombra que debe quedarse oscura, y un color de
marca que una empresa no reestiliza al caer el sol.

---

### Un borde en algunos lados

*Desde **0.2.0-preview.13***  <!-- eq:since 0.2.0-preview.13 symbol="enum BorderSides" -->

Un borde está dentro de la caja, y el hijo también: la caja mantiene a su hijo dentro de su padding y
de su borde en los lados en los que el borde se dibuja, y una caja que abraza a su hijo cuenta los dos
en su tamaño, en los dos destinos.

Nada de esto es un `Divider`. Un `Divider` es un hermano **entre** dos cosas; estos pertenecen a la
caja misma, y dibujar uno como una `Row` envolviendo una `Box` de un dp es una mentira de layout
sobre lo que el diseño quería decir.

`Start` y `End` en lugar de `Left` y `Right`, igual que `EdgeInsets`: se reflejan en una lectura de
derecha a izquierda, y una barra de acento que se queda a la izquierda cuando el texto fluye al otro
lado está en el lado equivocado de él.

#### El borde es un solo valor

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="public static Border Only(BorderSides sides" src="src/eQuantic.UI.Primitives/Nodes/Border.cs" -->

`BoxStyle.Border` es un `Border`: cuatro lados, inicio, arriba, fin y abajo, cada uno un `BorderSide(Width, Color, Line)`
con su ancho en dp. Un lado de ancho 0 no es un lado.

```csharp
new BoxStyle { Border = new Border(1, theme.Border) }                                    // todos los lados, sólido
new BoxStyle { Border = new Border(1, theme.BorderStrong, BorderLine.Dashed) }           // una zona para soltar
new BoxStyle { Border = Border.Only(BorderSides.Top, 1, theme.Border) }                  // una línea sobre una sección
new BoxStyle { Border = Border.Only(BorderSides.Start, 3, theme.Colors(Variant.Primary).Base) }   // una barra de acento a lo largo de una llamada

var line = new BorderSide(1, theme.Border);
new BoxStyle { Border = new Border(line, line, line, new BorderSide(2, theme.BorderStrong)) }   // inicio, arriba, fin, abajo
```

- **Donde se encuentran sus lados.** Cada esquina del borde interior es el radio de la caja menos los anchos que se
  encuentran allí, así que un lado que no se encuentra con ninguno se desvanece al rodear la esquina, y dos colores se
  encuentran en la línea que va de la esquina de la caja a la interior. La web y Photon dibujan la misma forma.
- **La línea** es `BorderLine.Solid`, `Dashed` o `Dotted`. En la web los guiones y los puntos son los del navegador, y
  Photon dibuja los de Chrome: por debajo de 3 de ancho, guiones de tres anchos y huecos de dos; de 3 en adelante,
  guiones de dos anchos y huecos de uno; puntos de un ancho, cuadrados hasta 3 y redondos por encima, separados un ancho.
  El ancho que elige la regla se cuenta en píxeles del dispositivo.
- **`Align`** pone el borde dentro del canto de la caja (`Inside`, el valor por defecto), sobre él (`Center`) o fuera
  (`Outside`). **`Overlay = true`** lo dibuja sobre la caja y su contenido. Ambos piden los cuatro lados iguales, y
  rechazan lo demás con una `ArgumentException` que nombra el miembro.
- **Espacio.** La caja mantiene su contenido fuera de un borde interior, fuera de la mitad de uno centrado, y no reserva
  nada para uno exterior o superpuesto.
- **Un ancho negativo** se rechaza con una `ArgumentOutOfRangeException` que nombra `Width`.

**El `Border` de un estado reemplaza el borde entero y nunca mueve el contenido.** Se dibuja desde el canto de la caja,
en el espacio que reserva el borde en reposo, y sobre el padding donde es más ancho. `WithColor` cambia el color de un
borde:

```csharp
var rest = new Border(1, theme.Border);

new BoxStyle
{
    Border = rest,
    Hover = new StyleDiff { Border = rest.WithColor(theme.BorderStrong) },
    Focus = new StyleDiff { Border = new Border(2, theme.FocusRing) },
}
```

Un aspecto contraído mezcla solo los colores del borde: los anchos, las líneas, `Align` y `Overlay` son los de la caja, y
otra forma se rechaza. Un correo escribe el ancho, la línea y el color de cada lado, y no escribe `Align` ni `Overlay`.

## Las sombras de una caja

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="public bool Inner { get; init; }" src="src/eQuantic.UI.Primitives/Theme/ShadowSpec.cs" -->

`BoxStyle.Shadows` es una lista de `ShadowSpec`, la primera encima, cada una tal como su autor la declara:
`ShadowSpec(OffsetX, OffsetY, Blur, Spread, Color)`, en dp, e `Inner` para una dentro de la caja. Significa lo mismo en
la web y en Photon.

```csharp
var ink = new ColorToken(Color.FromRgba(0, 0, 0, 40), Color.FromRgba(0, 0, 0, 120));
var shine = new ColorToken(Color.FromRgb(255, 255, 255), Color.FromRgb(255, 255, 255));

Box(new BoxStyle
{
    Background = theme.Surface,
    Elevation = 2,
    Shadows =
    [
        new ShadowSpec(0, 0, 0, 1, theme.BorderStrong),            // un anillo de 1dp, encima
        new ShadowSpec(-6, 0, 16, 0, ink),                         // proyectada hacia la izquierda
        new ShadowSpec(0, 1, 0, 0, shine) { Inner = true },        // un brillo por dentro del borde superior
    ],
}, content)
```

- **Los desplazamientos** proyectan la sombra hacia la derecha de la pantalla y hacia abajo. Son físicos y no se reflejan
  en la lectura de derecha a izquierda, así que un componente que está al otro lado elige la otra sombra.
- **El desenfoque** es una gaussiana cuya desviación estándar es la mitad de su valor, y cero es un borde nítido. Un
  desenfoque negativo se rechaza con una `ArgumentOutOfRangeException` que nombra `Shadows`.
- **La extensión** (spread) agranda la forma de una sombra exterior y encoge la de una interior, esquinas incluidas. Una
  esquina recta sigue recta, y una esquina más cerrada que la extensión crece menos.
- **Una sombra exterior** se pinta solo fuera de la caja, bajo su relleno, así que no se ve a través de un relleno
  translúcido.
- **Una sombra interior** (`Inner = true`) se pinta solo dentro del borde de la caja (la padding box), sobre el relleno y
  bajo el borde.
- Una sombra sin desplazamiento, desenfoque ni extensión no dibuja nada.

**Una sola lista.** Los `Shadows` propios de la caja se pintan sobre las sombras de su `Elevation`, y el anillo de foco
sobre ambas. `IAppTheme.Elevation(nivel)` también responde una lista, `IReadOnlyList<ShadowSpec>`, vacía en el nivel 0:
`PhotonTheme` declara una sombra por nivel y `MaterialTheme` dos, las de Material.

**Un estado** reemplaza los `Shadows` de la caja por los suyos. Las sombras de la elevación, la del estado o la de la
caja, quedan debajo. Con una `Transition`, el cambio se desliza capa por capa: las sombras exteriores entre sí y las
interiores entre sí, y una sombra sin pareja aparece desde la nada o desaparece.

Un correo no dibuja sombra.

## El relleno de una caja es un pincel

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="abstract record Brush" src="src/eQuantic.UI.Primitives" -->

`BoxStyle.Background`, `StyleDiff.Background` y el `Background` de un `Row` o un `Column` reciben un `Brush`:
aquello con lo que se rellena la caja, un color, un degradado, un arte que se repite o varios de estos unos sobre
otros. Un `ColorToken` se convierte en pincel, así que `Background = theme.Surface` es un relleno de un color. El
conjunto de tipos es cerrado:

| Tipo | Cómo se escribe |
| --- | --- |
| `SolidBrush` | Un `ColorToken`, o `Brush.Solid(color)` |
| `LinearGradient` | `Brush.Linear(line, stops…)` |
| `RadialGradient` | `Brush.Radial(stops…)`, o `Brush.Radial(center, extent, stops…)` |
| `GridPattern`, `DrawingPattern`, `ImagePattern` | Sus constructores |
| `LayeredBrush` | `Brush.Layered(brushes…)` |

Las baldosas de [Arte en mosaico detrás de una superficie](#arte-en-mosaico-detrás-de-una-superficie) son pinceles: cada una es un `Background`, o una capa de uno. Lo mismo vale
para el campo embaldosado de [Desvanecer un subárbol](#desvanecer-un-subárbol).

### Degradados

Un degradado recibe cualquier número de paradas. Un color se convierte en una parada sin posición, y
`new GradientStop(color, 0.2f)` la coloca. Las posiciones se resuelven como las resuelve CSS: la primera parada sin
posición queda en 0 y la última en 1, una parada por debajo de una anterior sube hasta ella, una serie de paradas sin
posición se reparte por igual, y dos paradas en la misma posición hacen un salto. Una posición puede quedar fuera de
0 a 1. Un degradado sin paradas, o con una posición que no es un número finito o pasa de un millón hacia un lado, se
rechaza al construirse. Los colores se mezclan en sRGB, cada uno ponderado por su alfa, como en CSS, así que un
desvanecido hasta el transparente conserva el tono.

```csharp
var brand = theme.Colors(Variant.Primary).Base;
var soft = theme.Colors(Variant.Primary).Subtle;

new BoxStyle { Background = Brush.Linear(GradientDirection.ToRight, brand, soft) }
new BoxStyle { Background = Brush.Linear(GradientLine.Angle(30), brand, new GradientStop(soft, 0.2f), theme.Surface) }
new BoxStyle { Background = Brush.Linear(GradientLine.Between(new Point(0, 0), new Point(1, 1)), brand, soft) }
new BoxStyle { Background = Brush.Radial(brand, brand.WithOpacity(0)) }
new BoxStyle
{
    Background = Brush.Radial(new Point(0.5f, 0), RadialExtent.Dp(400, 300), brand, brand.WithOpacity(0)),
}
```

La línea de un degradado lineal tiene una de tres formas: un `GradientDirection` (los cuatro lados y las cuatro
esquinas, donde una esquina es el `to bottom right` de CSS y sus hermanas), `GradientLine.Angle(degrees)`, en
sentido horario desde "hacia arriba", o `GradientLine.Between(start, end)`, dos puntos dados como fracciones de la
caja. El centro de un degradado radial es una fracción de la caja, el medio por omisión, y su `RadialExtent` es una
de las extensiones listadas en [Las extensiones](#las-extensiones) o un círculo de uno de los cuatro tamaños con nombre
(`ClosestSideCircle`, `FarthestSideCircle`, `ClosestCornerCircle`, `FarthestCornerCircle`). Por omisión es la elipse
hasta la esquina más lejana.

Un `Text` recibe un degradado lineal o radial para sus glifos, y entonces ignora su `color`:

```csharp
Text("Aurora", gradient: Brush.Linear(GradientDirection.ToRight, brand, soft))
```

### Varias capas en un relleno

`Brush.Layered` pinta sus pinceles en el orden dado, el último encima, como un `Stack` ordena a sus hijos. Un
pincel en capas dado como capa se desarma en la lista, y ninguna capa o una capa `null` se rechaza.

```csharp
new BoxStyle
{
    Background = Brush.Layered(
        theme.Surface,                                                        // painted first
        new GridPattern(56, theme.Border),
        Brush.Radial(new Point(0.5f, 0), RadialExtent.Dp(400, 300), brand, brand.WithOpacity(0)),
        Brush.Linear(GradientDirection.ToBottom, soft.WithOpacity(0), soft)),  // on top
}
```

Todo pincel tiene un `Area`, donde se dispone (la línea y el centro de un degradado, el origen de una baldosa), y
un `ClipTo`, donde termina, cada uno `BoxArea.Border`, `Padding` o `Content`. Un color y un degradado se disponen en
la caja del borde, un patrón en la caja del padding, y todo pincel corre por debajo del borde por omisión. Fijar
`Area` o `ClipTo` en un pincel en capas lo fija en todas las capas. `WithOpacity` escala el alfa de cada color de un
pincel, y la opacidad propia de una baldosa vectorial; una baldosa raster queda como está.

```csharp
new BoxStyle
{
    Border = new Border(4, theme.Border),
    Background = Brush.Solid(brand) with { ClipTo = BoxArea.Padding },   // stops inside the border
}
```

### Un estado que fija un relleno

Un `Background` en `Hover`, `Focus`, `Pressed` o `Scrolled` reemplaza el relleno entero de la caja mientras el
estado está activo, en la web y en Photon: un color sobre un degradado muestra solo el color. Una capa que se quiera
conservar se escribe de nuevo en el pincel del estado.

```csharp
var grid = new GridPattern(56, theme.Border);

new BoxStyle
{
    Background = Brush.Layered(theme.Surface, grid),
    Hover = new StyleDiff
    {
        // The state's fill is the whole fill, so the grid is written again to stay under the sheen.
        Background = Brush.Layered(theme.Surface, grid,
            Brush.Linear(GradientDirection.ToBottom, brand.WithOpacity(0), brand.WithOpacity(0.2f))),
    },
}
```

### Cómo cambia un relleno

Con un `Transition` sobre `StyleChannels.Colors`, un color que pasa a otro se desliza. Cualquier otro cambio de
relleno se aplica de golpe, en los dos destinos. En la web, una caja que puede mostrar un relleno que no es un solo
color (un degradado, un patrón o capas), en reposo o en un estado, aplica de golpe todo cambio de relleno, incluido
el de un color a otro, donde Photon desliza ese. Un render que cambia un relleno así por un solo color todavía hace
la transición del color en la web.

### Un aspecto contraído y un mensaje

`Collapsed` admite un color liso como `Background`, dispuesto y recortado en la caja del borde. Un degradado, un
patrón, capas u otra área se rechazan con un `ArgumentException` que nombra `Background`, donde se escribe el
`BoxStyle`.

Un [correo](EmailRealizer-es) dibuja un color como el `background-color` de la celda. Un degradado se escribe dos
veces: la media de sus paradas como color, y encima el degradado como `background-image`, que un cliente que no lo
lee descarta. Un relleno en capas escribe su color más bajo y su degradado más alto, y un patrón no escribe nada.
Las áreas no se aplican.

## Arte en mosaico detrás de una superficie

*Desde **0.2.0-preview.74***  <!-- eq:since 0.2.0-preview.74 symbol="record DrawingPattern" src="src/eQuantic.UI.Primitives" -->

Una caja pinta capas de arte repetido detrás de su contenido. Cada capa es un `Pattern`, que es un pincel
([El relleno de una caja es un pincel](#el-relleno-de-una-caja-es-un-pincel)): es el `Background` de la caja, o una
capa de él. Son tres tipos, y el conjunto es cerrado: `GridPattern` (la rejilla de líneas finas), `DrawingPattern`
(una baldosa vectorial) e `ImagePattern` (una baldosa raster).
Todo es C#: el arte es un `Vectors.<Nombre>` que el SDK escribió a partir de
tus `Assets/*.svg` (mira [Icons](Icons-es)) o una ruta de imagen que ya usas con `Image`, y no interviene ningún CSS.

El escritorio de un back office viste el patrón de la marca, una baldosa vectorial de 675 x 518 repetida a 330 dp
de ancho, discreta detrás de las hojas:

```csharp
// Assets/pattern-tile.svg  ->  Vectors.PatternTile  (675 x 518)
new BoxStyle
{
    Background = Brush.Layered(
        cream,                                            // el color, pintado primero
        new DrawingPattern(Vectors.PatternTile, 330) { Opacity = 0.09f }),
}
```

Solo se da el ancho, así que el alto sigue la proporción del arte (unos 253 dp aquí). Sin `tint`, las formas que el
arte deja como `currentColor` toman el `TextPrimary` del tema.

### Los miembros

Todo tipo tiene estos:

| Miembro | Tipo | Qué hace |
| --- | --- | --- |
| `Area` | `BoxArea` | Dónde se coloca el patrón: desde dónde se miden su origen, sus fracciones y su ajuste. `Border` (toda la caja), `Padding` (dentro del borde, el valor por defecto) o `Content` (dentro del padding también). |
| `ClipTo` | `BoxArea` | Dónde se recorta, esquinas redondeadas incluidas. `Border` por defecto, así que el patrón corre bajo el borde. |
| `Attachment` | `TileAttachment` | `Box` (por defecto: acompaña a la caja) o `Window` (se queda quieto mientras el contenido pasa por encima). |

`DrawingPattern` e `ImagePattern` comparten además:

| Miembro | Tipo | Qué hace |
| --- | --- | --- |
| `Width`, `Height` | `TileLength` | El tamaño de la baldosa: un número de dp, `TileLength.Fraction(0.5f)` para una parte del área de colocación (por encima de 0, como máximo 1), u omitido. El lado omitido sigue al otro y a la proporción del arte. Una baldosa nunca se dimensiona por sus propios píxeles, así que una sin longitud y sin `Fit` se rechaza. |
| `Fit` | `ImageFit?` | El arte ajustado al área de colocación (`Contain`, `Cover`, `Stretch`) en lugar de un ancho y un alto. Se rechaza junto a un ancho o un alto. |
| `HorizontalRepeat`, `VerticalRepeat` | `TileRepeat` | Uno por eje. `Repeat` (por defecto) llena el área de recorte, `Once` pone una baldosa en el origen, `Spaced` encaja baldosas enteras repartiendo entre ellas el espacio sobrante, `Fitted` escala la baldosa para que un número entero de ellas llene el área. |
| `Anchor` | `Point` | Dónde está la primera baldosa, en fracciones del área de colocación de 0 a 1 en cada eje, la regla que sigue `Image.FocalPoint`. La esquina superior izquierda por defecto. |
| `Offset` | `Point` | Un desplazamiento en dp, sumado después de que el ancla colocó la baldosa. |

`DrawingPattern` añade `tint` (un `ColorToken`) y `Opacity` (0 a 1, pintada como UNA sola imagen, así que las formas
que se solapan dentro de la baldosa no se mezclan dos veces). `ImagePattern` añade `DarkSource`.
`GridPattern(cell, color, lineWidth)` usa los tres miembros de la primera tabla, y sus líneas empiezan en el origen
del área de colocación y siguen por toda el área de recorte. En los dos destinos la rejilla se coloca en el área
de padding y se recorta en las esquinas redondeadas.

### Varias capas en una caja

Una baldosa es una capa de un relleno, y `Brush.Layered` pinta sus capas en el orden dado, la última encima
([Varias capas en un relleno](#varias-capas-en-un-relleno)).

```csharp
new BoxStyle
{
    Background = Brush.Layered(
        cream,
        new ImagePattern("/textures/linen.png", 128),                       // debajo
        new DrawingPattern(Vectors.PatternTile, 330) { Opacity = 0.09f }),  // encima del lino
}
```

### Una baldosa de imagen

Un `ImagePattern` toma la fuente que toma un `Image`, y el mismo par oscuro (`DarkSource`), así que la app nombra
su arte una sola vez. Su tamaño es en dp como el de cualquier baldosa, lo que deja la densidad de tu lado: entrega
una imagen de al menos los dp de la baldosa por la mayor escala a la que la app sirve (una baldosa de 128 dp en una
pantalla 3x pide 384 píxeles), o se dibuja borrosa.

```csharp
new ImagePattern("/textures/linen.png", 128) { DarkSource = "/textures/linen-dark.png" }
```

Un `ImagePattern` no tiene opacidad. Ningún destino puede atenuar una capa raster, y la imagen lleva su propia
transparencia: para una baldosa más discreta, exporta la imagen con el alfa que debe tener.

### Fijada a la ventana

```csharp
new DrawingPattern(Vectors.PatternTile, 330) { Attachment = TileAttachment.Window }
```

Un patrón `Window` se coloca contra la ventana y sigue recortado por su caja, así que la baldosa se queda quieta
mientras el contenido se desplaza por encima. Photon lo fija a la ventana en todo shell. En la web, Safari de iOS
y de iPadOS conserva el comportamiento propio de WebKit: medido en iOS 27.0, la baldosa se ancla al documento, con
la fase empezando en el origen del documento, y se mueve con la página. Bajo una transformación, una caja que la
tiene o que está bajo una coloca el patrón contra su propia área, como hace un `Attachment` `Box`, en ambos destinos.

> **Valla.** `centerSlice` (nine-slice) no se ofrece, como tampoco está en `Image`. Repetir una imagen entera y
> cortarla en nueve regiones son dos modelos distintos, y el segundo pide su propio dibujo en cada destino. Llega
> con el nine-slice de `Image`, con la misma forma en ambos.

## Desvanecer un subárbol

*Desde **0.2.0-preview.75***  <!-- eq:since 0.2.0-preview.75 symbol="class OpacityMask" src="src/eQuantic.UI.Primitives" -->

`OpacityMask(gradient, child)` desvanece lo que envuelve a lo largo de un degradado de opacidades. El hijo puede ser
cualquier cosa: una caja, una línea de texto, una imagen, el contenido de un desplazable. Se dibuja como UN grupo y se
multiplica, en cada punto, por la opacidad que el degradado conserva allí, así que los hijos que se superponen nunca se
mezclan dos veces. Es el `ShaderMask` de Flutter con `BlendMode.dstIn`, como un nodo alrededor de cualquier hijo. Un feed
se desvanece hacia su borde inferior:

```csharp
OpacityMask(new LinearOpacityGradient(180, [new(0.6f, 1), new(1, 0)]), feed)
```

Una máscara radial desvanece un campo de baldosas desde un punto. El centro es una fracción de la caja en cada eje, la
regla que siguen `Pattern.Anchor` e `Image.FocalPoint`:

```csharp
OpacityMask(
    new RadialOpacityGradient(new(0.7f, 0.35f), RadialExtent.Fraction(0.7f, 0.7f), [new(0.35f, 1), new(0.76f, 0)]),
    Box(new BoxStyle { Background = Brush.Layered(field, azulejo) }))
```

`LinearOpacityGradient(angle, stops)` toma el ángulo en grados en sentido horario desde "hacia arriba": 0 va de abajo a
arriba, 90 de izquierda a derecha, 180 de arriba a abajo. Su línea pasa por el centro de la caja y mide lo que hace que
sus extremos toquen las esquinas, como lo definen CSS y toda herramienta de diseño. `RadialOpacityGradient(center,
extent, stops)` corre hacia fuera a lo largo de una elipse, y el offset de una parada es la fracción de su radio: 0 es el
centro, 1 el borde.

### Las paradas

`OpacityStop(offset, opacity)` es una opacidad de 0 (no se ve nada) a 1 (se ve todo) en una fracción del rayo del
degradado. Una máscara toma una o más y las resuelve como CSS resuelve las paradas de color:

- una parada es una opacidad sólida;
- una parada cuyo offset es menor que el de una anterior sube hasta él, así que los offsets nunca disminuyen;
- dos paradas en el mismo offset forman un escalón duro, y la opacidad de la segunda vale desde ahí;
- un offset fuera de 0 a 1 se queda donde se escribió, y antes de la primera parada y después de la última vale la
  opacidad de la parada vecina.

Se rechaza al construirla una máscara sin ninguna parada, con una opacidad fuera de 0 a 1 o con un offset que no es un
número finito.

### Las extensiones

La elipse de una máscara radial se dimensiona con un `RadialExtent`:

| Extensión | Los radios de la elipse |
| --- | --- |
| `RadialExtent.Fraction(x, y)` | Fracciones del ancho y del alto de la caja. Cada una es mayor que 0. |
| `RadialExtent.Dp(x, y)` | dp en cada eje. Cada uno es mayor que 0. |
| `RadialExtent.ClosestSide` | Llega al lado más cercano al centro en cada eje. |
| `RadialExtent.FarthestSide` | Llega al lado más lejano del centro en cada eje. |
| `RadialExtent.ClosestCorner` | Llega a la esquina más cercana, en las proporciones de `ClosestSide`. |
| `RadialExtent.FarthestCorner` | Llega a la esquina más lejana, en las proporciones de `FarthestSide`. Es el valor por defecto, como en CSS. |

Cuando el centro está sobre un lado que alcanza `ClosestSide`, un radio es 0 y rige la elipse degenerada de CSS: fuera de
la línea del centro, la opacidad es la de la última parada.

### Lo que no cambia

Una máscara es transparente al layout: su padre la dimensiona, la acota y la encoge como lo haría con su hijo. No cambia
ninguna prueba de impacto, así que un punto que la máscara oculta sigue recibiendo la pulsación que recibía. Lo que el
hijo dibuja fuera de los límites de la propia máscara se recorta.

### Cómo la dibuja cada destino

En la web el nodo es un elemento envoltorio con un `mask-image`, con las paradas escritas como CSS escribe un degradado,
tanto desde el servidor como desde el navegador. En Photon el hijo se dibuja en una capa que se compone una vez, y las
paradas se leen con exactitud, texel a texel, así que un escalón duro es tan duro como lo dibuja el navegador.

> **Valla.** La máscara desvanece por opacidad, nunca por color: los demás modos de mezcla de Flutter y un shader que
> no sea un degradado no se ofrecen. El renderizador de correo dibuja el hijo sin máscara, ya que un cliente de correo no
> tiene máscara.

## El desenfoque de la propia caja

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="record BlurredLayer" src="src/eQuantic.UI.Native.Engine" -->

`BoxStyle.Blur` desenfoca lo que dibuja la propia caja: su sombra, su fondo, su borde y sus hijos. El otro es
`BackdropBlur`, que desenfoca lo que hay detrás. La web y Photon dibujan los mismos píxeles, así que el resplandor de un
hero, un disco del color de la marca fundido en el fondo, se ve igual en el navegador y en una ventana nativa:

```csharp
Stack(children: [
    Positioned(Box(new BoxStyle
    {
        Width = 320, Height = 320, CornerRadius = new(160), Background = brand, Opacity = 0.2f, Blur = 64,
    }), top: -128, end: -128),
    content,
])
```

- **El número es la desviación estándar de una gaussiana en dp**, como en el `filter: blur()` de CSS y en el sigma de
  `ImageFilter.blur` de Flutter. Lo dibujado se extiende unas tres veces esa distancia.
- **El resplandor pasa de los límites de la caja** y no participa en el layout. La `Opacity` de la caja lo desvanece, y
  una superficie alrededor con `Clip = true` lo recorta.
- **La transformación de la caja lo escala**, con todo lo demás que dibuja la caja.
- **Se desliza** con una `Transition` que nombra `StyleChannels.Filters`.

> **Límite.** Photon dibuja una desviación de hasta 375 píxeles del dispositivo, y una mayor como esa. Un `BackdropBlur`
> en una caja dentro de una desenfocada no dibuja nada allí, como dentro de una caja con `Opacity`.

## Una decoración más allá de su superficie

Un `Positioned` con desplazamientos negativos, o colocado con fracciones que lo llevan más allá del stack, no participa
en el layout del `Stack` y pinta más allá de sus bordes. Puesto como el PRIMER hijo del stack, pinta detrás de todos los
hijos siguientes y encima del fondo de la caja en la que está el stack, en la web y en Photon. Una superficie con `Clip =
true` lo recorta a su rectángulo redondeado.

Así un campo de baldosas pasa de la esquina de una tarjeta y se desvanece dentro de ella: el campo es el primer hijo del
stack, el texto el segundo, y la tarjeta recorta lo que pasa del borde.

```csharp
Box(new BoxStyle { Background = surface, CornerRadius = new(20), Clip = true },
    Stack(children: [
        Positioned(OpacityMask(fade, field), top: -60, end: -60),   // detrás del texto, pasada la esquina
        text,
    ]))
```

> **Diferencia conocida (#1954).** Sin `Clip`, la web pinta un saliente encima de los vecinos del stack y deja que reciba su
> puntero, mientras que Photon pinta en el orden del árbol, así que los vecinos quedan encima. Recorta la superficie, o
> dale al saliente un espacio propio, hasta que la web siga a Photon.

## 2. La vía de escape a HTML

La capa web de bajo nivel (`eQuantic.UI.Web`) refleja el DOM 1:1. Cada `HtmlElement` expone los
atributos que tiene el navegador:

```csharp
public abstract class HtmlElement : IComponent {
    /// <summary>Raw CSS classes (space-separated).</summary>
    public string? ClassName { get; set; }

    /// <summary>Inline styles for dynamic values (e.g., coordinates, colors from DB).</summary>
    public HtmlStyle? Style { get; set; }
}
```

Una cadena en un `HtmlStyle` se escribe tal como llegó. Lo único que cambia el servidor es un `</` dentro
de un elemento style, que escribe `\3c /`, para que un valor nunca termine el elemento en el que está. El
CSS lo lee como los mismos dos caracteres dentro de una cadena o de un `url()`.

Este contrato significa que la capa web **no impone ningún framework de CSS**, renderiza atributos de
HTML. `DynamicElement` va más allá y renderiza cualquier etiqueta con cualquier atributo. Las clases
CSS corrientes de cualquier hoja de estilos funcionan de forma nativa:

```csharp
new DynamicElement("aside") { ClassName = "my-sidebar" }
```

### Lo que muestra un campo

Un `input` o un `textarea` escrito por la escotilla muestra su `Value` según una de dos reglas, y el handler
decide cuál:

- **Con un handler de `input`** (`OnInput`, o `"input"` en `CustomEvents`) y un `Value`, el campo muestra el
  `Value` que escribió la página después de cada render, haya cambiado ese valor desde el último render o
  no: lo que se tecleó y la página no guardó se reemplaza. Una página que vacía un campo en el mismo render
  que el tecleo que lo llenó lo ve vacío. Un `textarea` lee su `Value` de su texto. Es la regla que sigue un
  `TextEntry` con `onChanged`.
- **Sin un handler de `input`**, el campo conserva lo que se tecleó. Un `Value` que cambia entre renders se
  escribe en el campo, y uno que se mantiene igual deja lo tecleado donde está, porque el atributo del DOM es
  solo un valor por defecto.

Un campo con handler y sin `Value` también conserva lo que se tecleó: no hay valor de la página que mostrar.

---

## 3. Traer CSS externo

El framework entrega exactamente **un** motor de estilos, la pipeline de C# tipado de arriba. No hay
ningún framework de CSS incluido ni capa de adaptación: una página que necesita marcado escrito a mano
usa la vía de escape (`HtmlElement`/`DynamicElement` + `ClassName`), y cualquier hoja de estilos que
traiga la aplicación (su propio archivo CSS, un framework de utilidades que construya ella misma) se
referencia como en cualquier proyecto web:

```csharp
builder.Services.AddUI(options =>
{
    options.ConfigureHtmlShell(shell => shell.AddStylesheet("/css/app.css"));
});
```

El framework no genera ni procesa ese CSS; es asunto del build de la propia aplicación.

## 4. Papeles de los paquetes

| Paquete                  | Propósito                                                                      |
| :----------------------- | :----------------------------------------------------------------------------- |
| **eQuantic.UI.Primitives** | Estilos tipados, tokens de diseño, el vocabulario abstracto: la fuente de verdad de los estilos. |
| **eQuantic.UI.Web**      | El realizador web + el motor de estilos atómico (`StyleAtomizer`) + la hoja de estilos generada, y la vía de escape espejo del DOM: `HtmlElement`, `ClassName`, `HtmlStyle`, `DynamicElement`. |
