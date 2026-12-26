# Componentes

> 🌐 Esta página en: [English](Components) · [Português](Components-pt-BR) · **Español** · [Français](Components-fr) · [Deutsch](Components-de)

La biblioteca de componentes (`eQuantic.UI.Components`) es **write-once**: cada componente se
escribe una vez en C# contra el vocabulario abstracto de `eQuantic.UI.Primitives`, y se realiza
según el destino, DOM + CSS en la web, píxeles de GPU a través de [Photon](Photon-es) en nativo. No
"dos APIs parecidas", literalmente la misma clase. La arquitectura (capas, realizadores, paridad de
hidratación) está documentada en [Componentes write-once](WriteOnceComponents-es).

Esta página reúne el modelo de componentes y el catálogo. Lo que los componentes comparten tiene una
página propia:

- [Interacción y accesibilidad](Interaction-es): el teclado, el foco, lo que oye un lector de pantalla
  y el contenido que recibe un componente.
- [Campos y estilos](FieldsAndStyles-es): un campo para cada tipo de valor, y un estilo propio.
- [Listas y datos](ListsAndData-es): listas que reciclan sus filas, árboles, la hoja de cálculo,
  ordenar, soltar y tablas.
- [Diseño, enlaces y overlays](LayoutLinksAndOverlays-es): colocar sobre una esquina, cuadrículas que
  se repiten, lo que está en pantalla, enlaces, overlays y páginas incrustadas.

## El modelo de componentes

| Tipo | Descripción |
|------|-------------|
| `StatelessComponent` | Depende solo de sus propiedades. Sobrescribe `Build(ComponentContext)` para devolver el árbol. |
| `StatefulComponent` | Guarda estado interno persistente; `SetState` dispara una reconstrucción. |

Si la persona pidió menos movimiento llega a un componente de la misma manera, como `context.ReducedMotion` ([Un componente pide menos movimiento](DesignSystem-es#un-componente-pide-menos-movimiento)). También llega así el modo en que la app dibuja, como `context.AppMode`, para los pocos componentes que lo muestran ([Un componente muestra el modo](DesignSystem-es#un-componente-muestra-el-modo)).

`ComponentContext` es la puerta por la que pasa todo lo que depende del destino: el tema,
la [densidad](DesignSystem-es), la medición de texto (`MeasureText`/`MonoAdvance`) y los servicios
de capacidad tomados por constructor (`IThemeController`, `ITextClipboard`, capacidades del
dispositivo). Los componentes escriben **tokens, nunca colores resueltos**, así que un solo árbol
construido se realiza en claro o en oscuro.

Los eventos son propiedades tipadas (`OnPressed`, `OnChanged`, `OnSelectionChanged`, …) que llevan
delegados de C#; el mismo manejador corre en los dos destinos.

> La capa web de bajo nivel (`HtmlElement`, `ClassName`, `DynamicElement`) sigue existiendo para las
> vías de escape solo-web. Vea [Estilos](Styling-es).

### Un componente lee el tamaño de texto de la persona

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="record TypeScale" src="src/eQuantic.UI.Primitives" -->

`context.TypeScale` es el tamaño de texto de la persona tal como lo declara el frame, un `TypeScale`. `context.TypeScale.Factor` es el factor por el que crece el texto de cuerpo, 1 en el valor por defecto de la plataforma. Un tamaño que un componente calcula a partir de un estilo viene de `TypeStyle.ScaledSize` o `ScaledLineHeight` con ese valor, así que es el tamaño con el que se dibuja el texto; multiplicar por el factor no respeta el techo de un rol, su tabla ni la curva de la propia plataforma.

```csharp
public override VisualNode Build(ComponentContext context)
{
    // The line box the text below is drawn in, at the person's text size.
    var row = context.Theme.Type(TypeRole.BodyM).ScaledLineHeight(context.TypeScale);
    return Box(new BoxStyle { Height = row * 3 }, Text(Summary, TypeRole.BodyM, maxLines: 3));
}
```

Es la respuesta del sistema en Photon, 1 en el servidor y en un email, y en el navegador 1 mientras una página servida se hidrata y luego la respuesta del navegador, seguida mientras la página está abierta. El texto en sí no necesita nada de esto: se pone al tamaño de la persona sin que ningún componente lea nada.

## Un componente puede escribirse sobre una base tuya

La base de un componente no tiene que ser `StatelessComponent` ni `StatefulComponent` directamente.
Una base tuya (que guarde un marco compartido, un padding compartido, un prefetch que varias páginas
repiten) es algo corriente de escribir, y todo lo que declara la subclase cruza a su gemelo:
constructores, campos, propiedades, métodos de instancia, métodos estáticos y los stubs de
`[ServerAction]`.

```csharp
public abstract class CardBase : StatelessComponent
{
    protected VisualNode Frame(VisualNode child) =>
        Box(new BoxStyle { Padding = EdgeInsets.All(Space.S4) }, child);
}

public sealed class Tile : CardBase
{
    public Tile(string caption) => Caption = caption;

    public string Caption { get; init; }

    public override VisualNode Build(ComponentContext context) => Frame(Text(Caption));
}
```

Dos casos de `Build`, y quien lee se encuentra con los dos de inmediato:

- **El hijo sobrescribe `Build`.** Su gemelo lleva ese `build` y cada miembro al que llega el
  cuerpo, los heredados incluidos.
- **El hijo no lo hace, y hereda el de la base.** Su gemelo no lleva ningún `build`, y responde la
  cadena de prototipos: el de la base es el que corre.

Una base abstracta que declara miembros y ningún `Build` se emite con esos miembros, así que un hijo
que llame hacia ella los encuentra ahí.

Una base puede recibir argumentos y declarar miembros que el hijo implementa. `: base(controller)`
entrega al constructor de la base aquello con lo que se construye el hijo, como lo entrega C#, y un
miembro que la base declara `abstract`, su `Build` incluido, sigue abstracto en su gemelo para que el
hijo lo implemente. Las vistas de la hoja de cálculo, la cuadrícula y sus barras, comparten así su
ciclo de vida, a través de `SheetView`. (*Desde 0.3.0-preview.2*)

Lo que una base NO puede llevar es un `[ServerAction]`. El servidor registra una acción bajo el
nombre del componente CONCRETO (se salta los tipos abstractos y recorre los métodos heredados), así
que una acción declarada en la base se invocaría bajo un id que nada sirve, y la página recibiría
"action not found" sin ningún error en ninguno de los dos lados. `EQ2012` rechaza la forma: declara
la acción en el componente concreto. En el componente mismo un `[ServerAction]` está bien, sea
stateful o stateless.

## Catálogo

Cada componente de aquí es una clase de `eQuantic.UI.Components`, disponible en cualquier archivo de
una app sin ningún `using`. El nombre lleva a la página de referencia del componente: un ejemplo,
cada propiedad con su tipo y su valor por defecto, sus estados y lo que anuncia un lector de
pantalla. Un componente sin página de referencia lleva a la sección que lo enseña.

### Acciones y entradas

| Componente | Para qué sirve |
|------------|----------------|
| [`Button`](https://ui.equantic.tech/docs/api-Button) | Una acción, en diez variantes semánticas y cuatro tamaños. |
| [`IconButton`](https://ui.equantic.tech/docs/api-IconButton) | Una acción mostrada solo con un glifo, con el nombre que anuncia el lector de pantalla. |
| [`TextInput`](https://ui.equantic.tech/docs/api-TextInput) | Una línea de texto, con un título encima y una línea de ayuda o de error debajo. |
| [`SearchField`](https://ui.equantic.tech/docs/api-SearchField) | Una búsqueda, con Enter para enviarla aparte de cada tecla. |
| [`Checkbox`](https://ui.equantic.tech/docs/api-Checkbox) | Un sí o un no, o un estado mixto para un grupo. |
| [`Switch`](https://ui.equantic.tech/docs/api-Switch) | Un ajuste que se aplica en el momento en que cambia. |
| [`RadioGroup`](https://ui.equantic.tech/docs/api-RadioGroup) | Una de entre dos y cinco opciones, todas visibles. |
| [`Select`](https://ui.equantic.tech/docs/api-Select) | Una de muchas opciones, en una lista que se abre bajo el campo. |
| [`SegmentedControl`](https://ui.equantic.tech/docs/api-SegmentedControl) | Una de entre dos y cuatro opciones en una franja, que filtra la vista actual. |
| [`Slider`](https://ui.equantic.tech/docs/api-Slider) | Un valor aproximado en un rango, de 0 a 1 si no se indica otro. |
| [`Stepper`](https://ui.equantic.tech/docs/api-Stepper) | Un número entero con límites, paso a paso. |
| [`NumberInput`](FieldsAndStyles-es#un-número-entero-con-su-unidad-numberinput) | Un número entero escrito con su unidad. |
| [`MoneyInput`](FieldsAndStyles-es#dinero-moneyinput-y-currency) | Una cantidad de dinero, en una moneda. |

```csharp
Column(gap: Space.S4, children:
[
    new TextInput(_email, v => SetState(() => _email = v), title: "Work email", kind: TextEntryKind.Email),
    new Select(["Personal", "Business"], _account, i => SetState(() => _account = i), title: "Account"),
    new Checkbox(_accepted, () => SetState(() => _accepted = !_accepted), title: "I accept the terms"),
    new Button("Create account", onPressed: CreateAccount) { Disabled = !_accepted },
])
```

### Superficies y presentación

| Componente | Para qué sirve |
|------------|----------------|
| [`Card`](https://ui.equantic.tech/docs/api-Card) | Una superficie que agrupa un hijo: elevada, con contorno o rellena. |
| [`Divider`](https://ui.equantic.tech/docs/api-Divider) | Una línea fina entre grupos de contenido. |
| [`Badge`](https://ui.equantic.tech/docs/api-Badge) | Un recuento, o un punto que solo marca presencia. |
| [`Chip`](https://ui.equantic.tech/docs/api-Chip) | Una etiqueta corta para un filtro, una tag o una entidad, que se puede seleccionar o quitar. |
| [`Avatar`](https://ui.equantic.tech/docs/api-Avatar) | Una persona: una foto, las iniciales o un glifo neutro, con un punto de presencia. |
| [`Banner`](https://ui.equantic.tech/docs/api-Banner) | Un mensaje sobre la página que se queda en su flujo, con hasta dos acciones. |
| [`ProgressBar`](https://ui.equantic.tech/docs/api-ProgressBar) | El progreso en una pista, medido o no. |
| [`EmptyState`](https://ui.equantic.tech/docs/api-EmptyState) | Lo que muestra una colección cuando está vacía, y la acción que la llena. |
| [`Skeleton`](https://ui.equantic.tech/docs/api-EmptyState) | La forma de un contenido que todavía se está cargando. |

```csharp
new Card(Column(gap: Space.S3, children:
[
    Row(gap: Space.S3, cross: CrossAlign.Center, children:
    [
        Avatar("AB", name: "Ana Beatriz", status: PresenceStatus.Online),
        Text("Ana Beatriz", TypeRole.Title),
        new Chip("Admin", ChipKind.Tag),
    ]),
    new ProgressBar(0.6f) { Label = "Profile complete" },
]), CardKind.Outlined)
```

### Navegación

| Componente | Para qué sirve |
|------------|----------------|
| [`AppBar`](https://ui.equantic.tech/docs/api-AppBar) | La barra en la parte superior de una pantalla: un título, una acción antes y otras después. |
| [`Tabs`](https://ui.equantic.tech/docs/api-Tabs) | Vistas hermanas dentro de una pantalla. |
| [`BottomNavigation`](https://ui.equantic.tech/docs/api-BottomNavigation) | De tres a cinco destinos principales en la parte inferior de un teléfono. |
| [`NavigationRail`](#los-mismos-destinos-para-cualquier-ancho-de-ventana) | Los mismos destinos en el borde inicial de una tableta. |
| [`Drawer`](https://ui.equantic.tech/docs/api-Drawer) | Destinos en un panel lateral, para más de los que caben en una barra o un rail. |
| [`Menu`](https://ui.equantic.tech/docs/api-Menu) | Una lista de acciones anclada a un disparador. |
| [`Breadcrumb`](https://ui.equantic.tech/docs/api-Breadcrumb) | El camino de vuelta por una jerarquía, en una pantalla ancha. |
| [`Pagination`](https://ui.equantic.tech/docs/api-Pagination) | Un resultado largo, página a página. |
| [`PageIndicator`](https://ui.equantic.tech/docs/api-PageIndicator) | La posición en un carrusel o en un onboarding. |
| [`ListDetail`](#listdetail-una-lista-junto-a-un-detalle) | Una lista junto a un detalle, un panel cada vez en un teléfono. |

```csharp
NavItem[] destinations =
[
    new(Icon(Icons.Mail), "Inbox"),
    new(Icon(Icons.Calendar), "Agenda"),
    new(Icon(Icons.Person), "Profile"),
];
return new AdaptiveNode(
    Column(children: [Screen(), new BottomNavigation(destinations, _tab, i => SetState(() => _tab = i))]),
    expanded: Row(children: [new NavigationRail(destinations, _tab, i => SetState(() => _tab = i)), Screen()]));
```

#### Los mismos destinos para cualquier ancho de ventana

*Desde **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="class NavigationRail" src="src/eQuantic.UI.Components" -->

La barra y el rail son los mismos destinos para dos anchos de ventana: entrega una lista de
`NavItem` a los dos dentro de un `AdaptiveNode`, como arriba, y el shell sigue a la ventana, la barra
abajo en un teléfono y el rail en el borde inicial de una tableta, sin ningún listener y sin un
segundo estado. La barra admite de 3 a 5 destinos y el rail de 3 a 7; más allá, la respuesta es un
`Drawer` en los dos. El título, el hueco inicial y las acciones de la app bar, y el icono de un
destino, son nodos tuyos, no strings ni glifos del catálogo ([La navegación recibe tu propio
contenido](FieldsAndStyles-es#la-navegación-recibe-tu-propio-contenido)).

#### Dónde se colocan los destinos del rail

*Desde **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="TheRailsDestinationsSitWhereTheAppSays" src="tests/eQuantic.UI.Web.Tests" -->

Los destinos del rail se colocan donde diga su `Alignment`: arriba por defecto, donde los pone
Material, o en el centro bajo una cabecera.

#### ListDetail: una lista junto a un detalle

*Desde **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="class ListDetail" src="src/eQuantic.UI.Components" -->

`ListDetail` es la tercera forma, y el primer componente del catálogo que es él mismo ADAPTATIVO:
una lista al lado de un detalle en una ventana ancha, un panel a la vez en un teléfono.

La aplicación es dueña de los DATOS: un builder para la lista, y otro para el detalle una vez que se
elige algo. El componente es dueño de la REGLA, que es la parte que cada aplicación estaba a punto de
escribir otra vez, y habría escrito dos veces, porque los dos anchos parecen dos pantallas distintas
y no lo son:

```csharp
ListDetail(
    list: () => Inbox.List(_selected, index => SetState(() => _selected = index)),
    detail: _selected is { } chosen ? () => Inbox.Detail(context.Theme, chosen) : null,
    onBack: () => SetState(() => _selected = null),
    listTitle: () => "Inbox",
    title: () => _selected is { } open ? Inbox.Items[open].Title : null,
    placeholder: EmptyState(Icon(Icons.Mail), "Pick a message",
        "Choose one on the left and it opens here."))
```

Un solo campo responde a las dos formas. En un teléfono que `Detail` sea null es un LUGAR: la lista
es la pantalla, y atrás des-elige; pasado `TwoPaneFrom` (840dp, la clase Expanded de la
especificación) es solo una ausencia, que llena `Placeholder`. El recurso de volver atrás se dibuja
SOLO en el panel compacto: en ancho los dos paneles son visibles, y un control que te devuelve a
algo que ya ves es la forma en la que un layout adaptativo se lee como roto.
`dotnet new equantic-native --shell list-detail` genera exactamente la llamada de arriba.

El detalle compacto responde a ATRÁS: liga Escape a `OnBack`, la tecla con la que un escritorio
cierra una capa y aquella a la que el shell de Android de Photon envía su gesto de volver
([Photon](Photon-es#el-atrás-del-sistema)), así que en un teléfono atrás deja el detalle por la lista, y
en una ventana de navegador estrecha Escape hace lo mismo. Nada más la liga: en ancho los dos
paneles están en pantalla, y con la lista en pantalla atrás es del sistema, que sale de la
aplicación.

Una valla honesta, sobre el cambio del panel compacto, que es una navegación y no solo un
re-layout: el foco del teclado se queda donde estaba en lugar de moverse al panel que llegó (el
vocabulario todavía no tiene un "enfoca este subárbol" neutral respecto al destino).

#### Los títulos de ListDetail reciben tu propio contenido

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="Func<VisualNode?>? listTitle" src="src/eQuantic.UI.Components" -->

El título de la lista y el del detalle son builders como los paneles, `Func<VisualNode?>?`, porque cada uno se dibuja
en las dos formas. Son argumentos después de `onBack`. Una cadena se lee a través de la lambda, y cualquier nodo de la propia aplicación, un glifo junto a las
palabras o un contador, es el título de la barra y su encabezado:

```csharp
ListDetail(
    list: () => Inbox.List(_selected, index => SetState(() => _selected = index)),
    detail: _selected is { } chosen ? () => Inbox.Detail(context.Theme, chosen) : null,
    onBack: () => SetState(() => _selected = null),
    listTitle: () => Row(gap: Space.S2, children: [Icon(Icons.Mail), Text("Inbox")]),
    title: () => _selected is { } open ? Inbox.Items[open].Title : null,
    placeholder: EmptyState(Icon(Icons.Mail), "Pick a message",
        "Choose one on the left and it opens here."))
```

El builder del detalle también se ejecuta sin nada elegido, para el panel ancho que muestra el placeholder, así que
responde también por ese caso, y un builder que no devuelve nada no dibuja barra.

#### Un título nombra la pantalla

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="int headingLevel = 1" src="src/eQuantic.UI.Components" -->

Una pantalla tiene un solo encabezado de nivel 1, y una ventana ancha muestra los dos títulos. El de la lista es ese
encabezado y el del detalle queda un nivel por debajo, así que quien lee saltando de encabezado en encabezado encuentra
"Inbox" y, debajo, lo que está abierto. En un teléfono el único panel en pantalla tiene el encabezado de nivel 1, y
también lo tiene el detalle cuando la lista no tiene título.

Bajo una barra tuya que ya nombra la pantalla, di el nivel en que empieza la lista con detalle. Dos barras que pones una
al lado de la otra reciben el mismo argumento:

```csharp
// bajo AppBar("Mail"): el título de la lista es un 2 y el del elemento abierto un 3
ListDetail(list, detail, listTitle: () => "Inbox", title: () => open?.Title, headingLevel: 2)
// sobre un segundo panel, junto a la barra que nombra la pantalla
AppBar("Message", headingLevel: 2)
```

`headingLevel` va de 1 a 6 y lanza una excepción con cualquier otro número. No cambia nada de lo que se dibuja.
`SliverAppBar` también lo recibe.

### Overlays

| Componente | Para qué sirve |
|------------|----------------|
| [`Dialog`](https://ui.equantic.tech/docs/api-Dialog) | Una decisión que interrumpe, con dos acciones como mucho. |
| [`BottomSheet`](https://ui.equantic.tech/docs/api-BottomSheet) | Una superficie que sube desde abajo y se descarta arrastrándola hacia abajo. |
| [`Toast`](https://ui.equantic.tech/docs/api-Toast) | Una confirmación breve de lo que pasó, con una acción como mucho. |
| [`Popover`](https://ui.equantic.tech/docs/api-Popover) | Una pequeña superficie anclada a su disparador, para contenido secundario. |
| [`Tooltip`](https://ui.equantic.tech/docs/api-Tooltip) | El nombre de un control solo de icono, al pasar el puntero o con una pulsación larga, sin JavaScript. |

Un overlay está en pantalla mientras la página lo construye, y desaparece cuando deja de
construirlo: no hay ningún `Show()` que llamar ni nada que cerrar.

```csharp
_confirming
    ? new Dialog("Delete card?", "Its automatic payments will stop.",
    [
        new DialogAction("Keep card", () => SetState(() => _confirming = false), Variant.Ghost),
        new DialogAction("Delete", DeleteCard, Variant.Destructive),
    ])
    : new Button("Delete card", Variant.Destructive, onPressed: () => SetState(() => _confirming = true))
```

### Listas y datos

| Componente | Para qué sirve |
|------------|----------------|
| [`List`](https://ui.equantic.tech/docs/api-List) y `ListItem` | Filas con título, subtítulo y huecos antes y después. |
| [`ListView`](https://ui.equantic.tech/docs/api-ListView) | Una lista que solo construye las filas en pantalla, para miles de ellas. |
| [`Accordion`](https://ui.equantic.tech/docs/api-Accordion) | Filas que se abren para mostrar más. |
| [`Table`](https://ui.equantic.tech/docs/api-Table) | Filas y columnas de valores simples. |
| [`DataTable`](https://ui.equantic.tech/docs/api-Table) | Una tabla que la persona ordena, selecciona y redimensiona. |
| [`TableView`](TableView-es) | Una ventana a una cuadrícula en dos ejes. |
| [`TreeView`](ListsAndData-es#treeview-un-árbol-que-recorre-el-teclado) | Un árbol que se carga a medida que se abre. |
| [`Spreadsheet`](ListsAndData-es#spreadsheet-la-cuadrícula-editable) | Una cuadrícula de celdas editable, con fórmulas. |

```csharp
ListView(count: _messages.Count, itemExtent: 68, itemBuilder: i =>
    ListItem(_messages[i].From, _messages[i].Subject, onPressed: () => Open(i),
        leading: Avatar(_messages[i].From)),
    height: SizeValue.Fill)
```

Un límite, nombrado porque es una carencia y no una elección: una lista seleccionable sigue siendo
una serie de paradas de Tab separadas, no una sola parada con ↑/↓ y Espacio. Por eso
`ListItem.Selected` declara `aria-current="page"`, un destino de navegación, y no `aria-selected`
en un `listbox`, que necesitaría la parada única que `List` todavía no da.

#### La altura de una fila y su divisor

*Desde **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="class ListHandoffFidelityTests" src="tests/eQuantic.UI.Web.Tests" -->

Una fila mide 52, 68 u 88 de alto para una, dos y tres líneas (`subtitleLines: 2` pide la tercera,
para que un subtítulo de ajustes pueda ocupar una segunda frase), y la `List` sangra cada divisor
hasta donde la fila de arriba empieza su texto, para que la línea nunca cruce un icono. Lo lee del
hueco: un `Icon` lleva su tamaño y un `Avatar` su escalón, y solo un hueco que la app construyó por
su cuenta declara un `LeadingWidth`.

### Táctil

| Componente | Para qué sirve |
|------------|----------------|
| [`PullToRefresh`](https://ui.equantic.tech/docs/api-PullToRefresh) | Una lista que se actualiza al tirar de ella más allá de su inicio. |
| [`SwipeableRow`](https://ui.equantic.tech/docs/api-SwipeableRow) | Una acción que aparece al deslizar una fila. |

```csharp
new PullToRefresh(Inbox(), onRefresh: () => _ = ReloadAsync()) { Refreshing = _loading }
```

### Código

| Componente | Para qué sirve |
|------------|----------------|
| [`CodeBlock`](https://ui.equantic.tech/docs/api-CodeBlock) | Código resaltado que el lector puede copiar. |
| [`CodeEditor`](CodeEditor-es) | Código que la persona edita: cursor, selección, teclado y sugerencias. |

```csharp
new CodeBlock(_source, "csharp") { Caption = "Program.cs", ShowLineNumbers = true }
```

## Ver también

- [Interacción y accesibilidad](Interaction-es)
- [Campos y estilos](FieldsAndStyles-es)
- [Listas y datos](ListsAndData-es)
- [Diseño, enlaces y overlays](LayoutLinksAndOverlays-es)
- [Componentes write-once](WriteOnceComponents-es): la arquitectura compartida sobre la que van estos componentes
- [Design System](DesignSystem-es): tokens, densidad, theming, el motor de estilos atómico
- [Editor de código](CodeEditor-es): el modelo del editor, `CodeBlock` y `CodeEditor`
- [Integración con el servidor](ServerIntegration-es): SSR, SEO y configuración del servidor
