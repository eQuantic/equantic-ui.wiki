# La superficie declarativa (escribir sin `new`)

> 🌐 Esta página en: [English](DeclarativeSurface) · [Português](DeclarativeSurface-pt-BR) · **Español** · [Français](DeclarativeSurface-fr) · [Deutsch](DeclarativeSurface-de)

Una pantalla son expresiones C# corrientes: ningún lenguaje de marcado, ninguna ceremonia de
builder, y ningún `new`:

```csharp
public override VisualNode Build(ComponentContext context) =>
    Column(gap: Space.S4, children: [
        Text($"Count: {_count}", TypeRole.Display, context.Theme.TextPrimary),
        Row(gap: Space.S3, children: [
            Button("Up", onPressed: () => SetState(() => _count++)),
            Button("Reset", Variant.Outline, onPressed: () => SetState(() => _count = 0)),
        ]),
    ]);
```

Cada nombre de ahí es un **método factory** llamado exactamente como el tipo que devuelve. No hay
ningún import que escribir: el SDK pone la superficie del framework al alcance en todos los archivos
de tu proyecto, y tus propios componentes se suman a ella automáticamente (ver más abajo).

Como los estilos son valores tipados y no cadenas de CSS, el compilador verifica toda la interfaz,
layout y estilos incluidos, y la misma clase se renderiza en la web y de forma nativa a través de
[Photon](Photon-es).

## El contrato

- Una factory se **llama exactamente como su tipo**. `Column`, `Text`, `Button`.
- **Refleja un constructor parámetro por parámetro** (mismos nombres, mismo orden, mismos valores
  por defecto), así que los argumentos nombrados pasan entre `new X(…)` y `X(…)` sin cambio.
- Después de los parámetros reflejados, una factory puede tomar una **cola semántica** opcional:
  parámetros que corresponden cada uno a una propiedad pública *init-only* del nodo (mismo nombre,
  mismo tipo) y que se aplican con un inicializador de objeto. Así es como una pantalla declarativa
  declara lo que los constructores deliberadamente no llevan:
  `Slider(value, onChanged, min:, max:, step:, label:)` y `LiveRegion(child, urgency:, label:)`.
- Un ajuste pasa de la cola al **constructor**, que la fábrica refleja entonces (#2122): `TextEntry(value, onChanged, label:, placeholder:, disabled:, obscure:, description:, invalid:, onSubmit:, onFocusChanged:, kind:, formatter:, role:, autofocus:, selectOnFocus:, lines:)` recibe así cada ajuste de un campo de texto, y `Pressable(child, onPressed, label:, selected:, disabled:, expanded:, role:, canRequestFocus:, mixed:, treePlace:)` y `Link(destination, child, label:, current:, opensBeside:, keepsPosition:)` reciben cada uno de los suyos. Un inicializador que fije uno ya no compila.
- Los nodos contenedores toman un parámetro **`children`** final, escrito como una expresión de
  colección.
- **No hay sobrecargas.** La superficie se transpila a un gemelo en JavaScript, y los métodos de JS
  no pueden sobrecargarse, así que cada tipo tiene UNA factory canónica.

### Toda fábrica recibe una clave

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="string? key = null, VisualNode[]? children = null" src="src/eQuantic.UI.Components" -->

La clave de un nodo es su identidad entre sus hermanos, y toda fábrica la recibe como su última cola, antes de los
`children` de un contenedor: las del SDK y las que el generador escribe para tus propios componentes. Una lista con la
clave de lo que muestra conserva el elemento de cada ítem cuando una reconstrucción inserta, quita o reordena sus
ítems, en la web y en Photon, con el foco, el desplazamiento y el estado que tenía el elemento.

```csharp
Column(children: [.. orders.Select(order =>
    Pressable(Text(order.Title), () => Open(order), label: order.Title, key: order.Id))])
```

Sin clave, cada elemento se queda en su sitio y recibe el ítem que ahora está allí. Un componente cuyo constructor
recibe una `key` propia la conserva como la que su fábrica refleja. (#2500)

### El layout son parámetros, no un inicializador

*Desde **0.2.0-preview.13***  <!-- eq:since 0.2.0-preview.13 symbol="public Row(float gap = 0, MainAlign main" -->

```csharp
Row(gap: Space.S3, main: MainAlign.SpaceBetween, cross: CrossAlign.Start, children: [ … ])
Column(gap: Space.S2, wrap: true, runGap: Space.S4, children: [ … ])
Text("42", TypeRole.Display, align: TextAlignment.Center, tabular: true)
```

### La semántica también son parámetros

*Desde **0.2.0-preview.45***  <!-- eq:since 0.2.0-preview.45 symbol="bool? selected = null, bool disabled = false" -->

Un botón de solo icono que VoiceOver puede nombrar, un elemento de navegación que DECLARA que está
seleccionado, el enlace a la página en la que está el lector, todo alcanzable sin salir de la forma
de factory:

```csharp
Pressable(Icon(Icons.Search), onPressed: Search, label: "Search", selected: true)
Link("/inbox", Icon(Icons.Mail), label: "Inbox", current: true)
TextEntry(_password, OnPassword, label: "Password", obscure: true)
```

#### Una pulsación que deja el foco donde estaba

*Desde **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="PressableRole role = PressableRole.Button, bool canRequestFocus = true" src="src/eQuantic.UI.Components" -->

Un control que se pulsa mientras el teclado se queda donde está, el botón de una barra de formato al
lado del texto que formatea o una fila de sugerencias bajo un campo, lo dice con
`canRequestFocus: false`: la pulsación corre, y el foco se queda donde estaba.

```csharp
Pressable(Icon(Icons.Check), onPressed: Apply, label: "Apply", canRequestFocus: false)
```

### El layout también son parámetros

*Desde **0.2.0-preview.46***  <!-- eq:since 0.2.0-preview.46 symbol="SizeValue width = default, SizeValue height = default," src="src/eQuantic.UI.Components" -->

Un contenedor que llena a su padre (el layout más común que existe) tampoco necesita `new`: `Column`,
`Row`, `Grid`, `Stack`, `ScrollView` y `ListView` toman `width` y `height` antes de `children` (un
`SizeValue`; dejarlos fuera es Hug, exactamente lo que significa un inicializador sin ellos), y
`Pressable` toma su `role` compuesto.

```csharp
Row(gap: Space.S2, width: SizeValue.Fill, children: [ … ])
Column(height: SizeValue.Fill, children: [ ScrollView(list, height: SizeValue.Fill) ])
Pressable(Text("Overview"), Select, selected: true, role: PressableRole.Radio)
```

### Y los controles de configuración

*Desde **0.2.0-preview.46***  <!-- eq:since 0.2.0-preview.46 symbol="new Switch(on, onChanged) { Label = label, Disabled = disabled }" src="src/eQuantic.UI.Components" -->

Tres más, por la misma regla. Un `Switch` se anuncia y se vuelve inerte mientras se aplica un lote;
un `Checkbox` se vuelve inerte también; y `SegmentedControl` tiene una factory propia, así que una
tira de pestañas se escribe sin `new`.

```csharp
Switch(on: item.Enabled, onChanged: Toggle, label: item.Name, disabled: applying)
Checkbox(includeSystem, onChanged: Flip, title: "Include system files", disabled: scanning)
SegmentedControl(["Apps", "Login items"], selected, onChanged: Pick, stretch: false)
```

Una lista de switches sin nombres es una lista de controles idénticos para la tecnología de apoyo, y
por eso `label` es el primero de ellos.

### Un enlace necesita un sitio donde llegar

*Desde **0.2.0-preview.46***  <!-- eq:since 0.2.0-preview.46 symbol="public string? Bookmark" src="src/eQuantic.UI.Primitives" -->

`Bookmark` nombra un lugar de una pantalla al que un enlace puede llegar: `Link("#features", …)`
llega al nodo que dice `Bookmark = "features"`.

```csharp
new Box(SectionStyle, Column(children: [ … ])) { Bookmark = "features" }
```

Deliberadamente **no** es `Key`, y la confusión le costó a un sitio toda la navegación de su landing
más el raíl de "En esta página" de sus docs: una Key es identidad para el reconciliador, única solo
entre HERMANOS, y en una lista es típicamente "1", "2", "3", y proyectar eso sobre un nombre de
pantalla entera choca en la primera lista repetida. Un nodo puede llevar ambas.

Nada valida el valor más allá de que no esté vacío, a propósito: los bookmarks se GENERAN con
frecuencia (un raíl de docs saca el slug de los encabezados que encuentra), y rechazar un duplicado
en tiempo de build haría fallar una página porque la fuente que renderiza ganó un encabezado
repetido.

En la web se vuelve el `id` del elemento, y el realizador le da **espacio donde aterrizar**: un
navegador desplaza un destino hasta arriba del todo, así que bajo una cabecera fija llegaría
escondido. El desplazamiento se mide desde la cabecera fija que la aplicación ya declaró, nunca un
número repetido en la página: un sitio tiene una nav de 60dp en su landing y una topbar de 56dp en
sus docs y no declara ninguna de las dos. En Photon es inerte hoy: un bookmark es un sitio al que
desplazarse, y el desplazamiento programático todavía está por llegar.

### Qué más es un parámetro, y qué no

`Stack` toma dos mandos antes de `children`, así que su children va nombrado,
`Stack(Alignment.Center, children: [ … ])`, como el de todos los demás contenedores.

`Row` y `Column` toman `main`, `cross`, `wrap`, `runGap` y `padding`; `Text` toma `align`, `mono`,
`tabular` y `styleOverride`. Son parámetros, no propiedades init-only, porque fijar una propiedad
significa un inicializador de objeto, lo que significa `new`, y `new` es exactamente lo que esta
superficie quita: una fila que centra su contenido se queda en la superficie.

Ancho, alto, fondo y radio de esquina deliberadamente **no** son parámetros de un flex: un flex que
lleve eso es un `Box` envolviendo un flex, y las propiedades ya lo dicen.

`styleOverride` en `Text` es la salida de una escala tipográfica cerrada. Los peldaños son el
default correcto y un diseño que se sale de ellos en todas partes ha dejado de tener una escala,
pero una escala cerrada sin salida se sortea anidando un `HtmlElement` crudo, que es peor, porque
solo funciona en un destino.

`children` va al final (el contrato de los contenedores), así que los mandos se sitúan entre él y
`gap`, y una llamada que pasa `gap` por posición nombra su children: `Column(Space.S3, children: [ … ])`.

Las propiedades `init` más raras conservan la forma constructor + inicializador; las factories son
azúcar sobre los mismos tipos, nunca una segunda API:

```csharp
Box(new BoxStyle { Padding = EdgeInsets.All(Space.S4), Background = theme.Surface },
    Text("Still the same Box", TypeRole.BodyM))
```

Los registros de valor (`GridTrack`, `DialogAction`, `NavItem`) deliberadamente **no** tienen
factories: son datos, y un `new(…)` con tipo inferido ya se lee bien.

## Tus propios componentes se suman

Define un componente; el build genera su factory. Nada que registrar, nada que importar:

```csharp
// Components/StatTile.cs
public sealed class StatTile : StatelessComponent
{
    public StatTile(string label, string value) { Label = label; Value = value; }
    public string Label { get; init; }
    public string Value { get; init; }
    public override VisualNode Build(ComponentContext context) => /* … */;
}
```

```csharp
// Pages/HomePage.cs, sin using, sin new
Row(gap: Space.S3, children: [
    StatTile("Count", $"{_count}"),
    StatTile("Doubled", $"{_count * 2}"),
])
```

Un generador de código lee la compilación, encuentra los componentes, y escribe una clase estática
`AppUI` más el `global using static` que la pone al alcance. Se mantiene al paso de tus componentes
porque se genera a partir de ellos.

**Las páginas no reciben factory.** Una `[Page]` se alcanza por su ruta, nunca se compone a mano.

### Los componentes de un proyecto referenciado también entran

*Desde **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="_EQuanticFactoryReferences" src="src/eQuantic.UI.Sdk" -->

```csharp
// SharedLibrary.Web/Pages/HomePage.cs: Wordmark se declara en la biblioteca de clases que referencia
Column(gap: Space.S4, children: [
    Wordmark(),
    Text(Strings.Title, TypeRole.Heading),
])
```

Un componente declarado en una biblioteca de clases que la app referencia con un `ProjectReference`
recibe su factory como los de la propia app, sin ajuste y sin atributo. El build ya sabe qué
referencias vinieron de proyectos (las que compila desde el código fuente para el navegador) y entrega
ese conjunto al generador, que lee sus componentes públicos con las mismas reglas. Un componente que
vino de un paquete no recibe ninguna: el navegador no tiene un módulo de él que construir. Cuando la
app y una biblioteca declaran un componente con el mismo nombre, el de la app conserva la factory, y
EQ3102 nombra al otro. La superficie se queda en el namespace de tu app.

### También en una app de Photon

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="_EqFactoryReferences" src="src/eQuantic.UI.Sdk.Native" -->

```csharp
// Screens/HomeScreen.cs de una app de Photon: el StatTile de arriba, sin using, sin new
Row(gap: Space.S3, children: [
    StatTile("Count", $"{_count}"),
    StatTile("Doubled", $"{_count * 2}"),
])
```

Una app construida con `eQuantic.UI.Sdk.Native` recibe sus factories con las mismas reglas: las de sus propios
componentes y las de los públicos de los proyectos que referencia. Así, un archivo que compilan una app web y una
app de Photon se lee igual en las dos. Una clase `[FormModel]` también recibe su formulario, como cuenta
[Formularios](Forms-es). El interruptor de abajo deja fuera las factories, y los formularios se quedan.

### Un miembro `required` se asigna con `new`

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="AFactoryCanCall" src="src/Shared" -->

```csharp
public sealed class Invoice : StatelessComponent
{
    public required string Number { get; init; }
    public override VisualNode Build(ComponentContext context) => Text(Number);
}

public static class Orders
{
    public static VisualNode First() => new Invoice { Number = "2026-041" };
}
```

Un componente con un miembro `required` no recibe factory, ni en una app web ni en una de Photon: la factory toma los
parámetros del constructor, y ese miembro le toca a quien llama, en el inicializador. Convierte el miembro en un parámetro
del constructor para tener la factory, o haz que [el constructor que la factory refleja](#qué-constructor-se-refleja) lo
asigne y lo diga con `[SetsRequiredMembers]`.

Un constructor que recibe un `ref` o un `out` también deja su componente sin factory, y un componente así también se
compone con `new`.

### Qué constructor se refleja

El **más ancho**, la misma regla que aplica el transpilador cuando colapsa las sobrecargas de
constructor, para que la factory y el constructor emitido nunca discrepen. Cuando el más ancho no es
el que quieres ofrecer, elige otro:

```csharp
public sealed class Badge : StatelessComponent
{
    [UiFactory]
    public Badge(string label) { … }              // ← este recibe la factory
    public Badge(string label, int count, bool dot) { … }
}
```

### Diagnósticos

| Código | Severidad | Significado |
|---|---|---|
| `EQ3101` | Error | Dos constructores de un componente están marcados con `[UiFactory]`. Una elección necesita un único ganador. |
| `EQ3102` | Advertencia | Dos componentes comparten nombre, así que solo uno puede ser dueño de esa factory. Renombra uno, o construye el otro con `new`. |

### Cómo apagarlo

```xml
<PropertyGroup>
  <EqGenerateFactorySurface>false</EqGenerateFactorySurface>
</PropertyGroup>
```

Tus componentes entonces se componen con `new`, exactamente como antes.

## La única arista afilada: una factory ensombrece su tipo

Un método llamado como un tipo **ensombrece ese tipo** en cualquier archivo donde la superficie esté
al alcance. Solo muerde en los tipos que llegan por un `using`, lo que significa los del framework,
no los tuyos:

```csharp
Spacer.Fixed(34)   // ✗ CS0119: `Spacer` se liga al método factory
Panel.Empty("x")   // ✓ tu propio tipo, declarado en tu propio namespace, gana
```

C# resuelve los nombres declarados en el **namespace actual** antes que los imports `using static`,
así que tus propios componentes nunca quedan ensombrecidos por sus propias factories, y nunca
necesitas el apaño de abajo.

Eso vale en el namespace del propio componente. Desde otro, donde un archivo trae el componente con un
`using` arriba, la fábrica y el tipo llegan al mismo nivel y C# se quedaría con el método, lo
que haría de `ProductEditor.Toggled(true)` un CS0119 allí. Por eso el generador escribe un alias
`global using` para cada componente tuyo que declara un miembro estático, que gana a ambos, y la fábrica
sigue respondiendo a una llamada del nombre. No escribe ninguno para un componente con el nombre de
un tipo que un archivo
tuyo importa de otro lugar (`Timer`, junto a `System.Threading`), donde el alias cambiaría lo que ese
archivo quiere decir.

Los estáticos propios del framework que quedan detrás de un nombre de factory reciben una factory
con un nombre propio:

| En lugar de | Escribe |
|---|---|
| `Spacer.Fixed(34)` | `Gap(34)` |
| `Badge.AsDot(variant)` | `DotBadge(variant)` |

Un test de conformidad recorre cada factory, busca estáticos en el tipo que ensombrece, y falla
nombrándolos hasta que cada uno tiene una factory con nombre, así que un tercero no puede aparecer
sin que se note.

### Un glifo de pack, con el mismo `Icon`

*Desde **0.2.0-preview.57***  <!-- eq:since 0.2.0-preview.57 symbol="static Icon Icon(IconGlyph glyph" -->

Un glifo de pack no necesita factory propia: `Icon` tiene **un** constructor, que toma el `IconGlyph`
que entrega un paquete de iconos, y el enum `Icons` curado del framework se convierte en un
`IconGlyph`, así que el `Icon(...)` reflejado dibuja los dos: ver
[Iconos](Icons-es#glifos-de-paquete-escritura-única).

```csharp
using eQuantic.UI.MaterialSymbols;

Icon(MaterialSymbolsIcons.PlayArrowRounded)       // el catálogo de cualquier paquete de iconos
Icon(Icons.Check)                                  // el conjunto curado
```

## Cómo llega al navegador

La superficie generada se escribe a disco (`EmitCompilerGeneratedFiles`) porque **eqc lee archivos,
no la compilación de C#**: una factory que llama tu página tiene que ser parte de lo que ve el
transpilador, o la llamada se resuelve a nada y el JavaScript emitido se degrada en silencio.
Después se transpila a módulos como una clase sin estado, una función por cada factory, así que `AppUI$statTile(…)`
existe en el bundle al lado de `UI$column(…)`, y una página importa las factories que llama y ninguna otra.

> **Las sobras de un generador se van con él.** El compilador no elimina ningún archivo generado, así
> que un componente que borres, o un generador que renombres o quites, dejaría su última salida ahí
> para que eqc la lea: un tipo fantasma, o una segunda copia de uno vivo. El SDK los quita él mismo:
> después de una compilación que corre, un archivo generado que esa compilación no escribió se
> borra, y el log del build lo nombra. No hace falta ningún `dotnet clean`.

## Ver también

- [Componentes write-once](WriteOnceComponents-es): la arquitectura sobre la que se asienta la superficie
- [Componentes](Components-es): el catálogo al que corresponde cada factory
- [Design System](DesignSystem-es): los tokens tipados de los que están hechos los argumentos
