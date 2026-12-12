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

`ComponentContext` es la puerta sin modos por la que pasa todo lo que depende del destino: el tema,
la [densidad](DesignSystem-es), la medición de texto (`MeasureText`/`MonoAdvance`) y los servicios
de capacidad tomados por constructor (`IThemeController`, `ITextClipboard`, capacidades del
dispositivo). Los componentes escriben **tokens, nunca colores resueltos**, así que un solo árbol
construido se realiza en claro o en oscuro.

Los eventos son propiedades tipadas (`OnPressed`, `OnChanged`, `OnSelectionChanged`, …) que llevan
delegados de C#; el mismo manejador corre en los dos destinos.

> La capa web de bajo nivel (`HtmlElement`, `ClassName`, `DynamicElement`) sigue existiendo para las
> vías de escape solo-web. Vea [Estilos](Styling-es).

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

Lo que una base NO puede llevar es un `[ServerAction]`. El servidor registra una acción bajo el
nombre del componente CONCRETO (se salta los tipos abstractos y recorre los métodos heredados), así
que una acción declarada en la base se invocaría bajo un id que nada sirve, y la página recibiría
"action not found" sin ningún error en ninguno de los dos lados. `EQ2012` rechaza la forma: declara
la acción en el componente concreto. En el componente mismo un `[ServerAction]` está bien, sea
stateful o stateless.

## Catálogo

**Acciones y entradas**: `Button`, `IconButton`, `TextInput`, `SearchField`, `Checkbox`, `Switch`,
`RadioGroup`, `Select`, `Slider`, `Stepper`, `NumberInput`, `MoneyInput`, `SegmentedControl`.

**Superficies y presentación**: `Card`, `Divider`, `Badge`, `Chip`, `Avatar`, `Banner`,
`ProgressBar`, `EmptyState`, `Skeleton`.

**Navegación**: `Tabs`, `AppBar`, `BottomNavigation`, `NavigationRail`, `Breadcrumb`, `Pagination`,
`PageIndicator`, `Menu`, `Drawer`. La barra y el raíl son los MISMOS destinos para dos anchos de
ventana: entrega una lista de `NavItem` a los dos dentro de un `AdaptiveNode` y el shell sigue a la
ventana, barra bajo un teléfono y raíl por el borde inicial de una tableta, sin ningún listener y
sin un segundo estado. La barra admite de 3 a 5 destinos, el raíl de 3 a 7 (es más alto de lo que
una barra es ancha); pasado eso la respuesta es un `Drawer` en cualquiera de los dos. El título, el slot `leading` y las acciones de la barra, y el icono de un destino, son nodos, no strings ni glifos del catálogo ([La navegación recibe tu propio contenido](FieldsAndStyles-es#la-navegación-recibe-tu-propio-contenido)).

*Desde **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="class NavigationRail" src="src/eQuantic.UI.Components" -->

La barra y el raíl comparten el MODELO de destino y no sus métricas: el handoff le da a cada uno las
suyas (B4: una píldora de 56×26, un glifo Md 24, una etiqueta 11/700; C16: una píldora de 52×30 en
una celda de 80×56, Dense 20, un Caption 12 que pasa a 700 cuando está seleccionado, y un borde de
1dp en el borde final). El raíl se había construido a partir de la barra, así que era la barra
puesta de lado, y tres shells dibujaban el borde que ahora se pinta él mismo.

*Desde **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="class NavigationHandoffFidelityTests" src="tests/eQuantic.UI.Web.Tests" -->

Los destinos del raíl se sitúan donde dice `Alignment` (arriba por defecto, como Material, centrados
bajo una cabecera). Toma el `MainAlign` del propio vocabulario en lugar de un enum con forma de
raíl, y esperó a una porción del transpilador, no a una de diseño: un componente que reenvía su
propiedad de enum a una ranura del vocabulario necesitaba que esa propiedad llegara al gemelo como
UNIÓN y no como una cadena pelada.

*Desde **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="TheRailsDestinationsSitWhereTheAppSays" src="tests/eQuantic.UI.Web.Tests" -->

`ListDetail` es la tercera forma, y el primer componente del catálogo que es él mismo ADAPTATIVO:
una lista al lado de un detalle en una ventana ancha, un panel a la vez en un teléfono.

*Desde **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="class ListDetail" src="src/eQuantic.UI.Components" -->

La aplicación es dueña de los DATOS: un builder para la lista, y otro para el detalle una vez que se
elige algo. El componente es dueño de la REGLA, que es la parte que cada aplicación estaba a punto de
escribir otra vez, y habría escrito dos veces, porque los dos anchos parecen dos pantallas distintas
y no lo son:

```csharp
new ListDetail(
    list: () => Inbox.List(_selected, index => SetState(() => _selected = index)),
    detail: _selected is { } chosen ? () => Inbox.Detail(context.Theme, chosen) : null,
    onBack: () => SetState(() => _selected = null))
{
    ListTitle = "Inbox",
    Title = _selected is { } open ? Inbox.Items[open].Title : null,
    Placeholder = EmptyState(Icon(Icons.Mail), "Pick a message",
        "Choose one on the left and it opens here."),
}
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

**Overlays**: `Dialog`, `Toast`, `BottomSheet` (arrastrar para descartar), `Popover`, `Tooltip`
(revelado por hover, solo puntero, cero JS).

**Listas y datos**: `List`/`ListItem`, `ListView` (con reciclado, más abajo), `Accordion`, `Table`,
`DataTable`, [`TableView`](TableView-es) (una ventana a una cuadrícula en dos ejes), `Spreadsheet`
(más abajo), `TreeView` (un árbol que carga a medida que se abre, más abajo).

Una fila mide 52 / 68 / 88 de alto para una, dos y tres líneas (`SubtitleLines = 2` pide la tercera,
que existe para que el subtítulo de un ajuste pueda tomar una segunda frase), y la `List` mete cada
divisor hasta donde la fila DE ARRIBA empieza su texto, 16 + leading + gap, así que una línea fina
nunca corta un icono. Lo deriva de la ranura: un `Icon` lleva su tamaño y un `Avatar` su nivel, y
solo una ranura que la aplicación construyó ella misma tiene que declarar un `LeadingWidth`.

*Desde **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="class ListHandoffFidelityTests" src="tests/eQuantic.UI.Web.Tests" -->

Una valla, nombrada porque es un hueco y no una preferencia: una lista SELECCIONABLE sigue siendo
una fila de paradas de tabulación individuales, no una parada con ↑/↓ y Espacio. Por eso
`ListItem.Selected` declara `aria-current="page"` (un destino de navegación) y no `aria-selected` en
un `listbox`: la parada móvil pertenece al contenedor, y hasta que `List` la componga, una fila
`option` dejaría el orden de tabulación sin nada que lo devuelva.

**Interacción táctil**: `PullToRefresh`, `SwipeableRow`. Una fila que descansa abierta conserva el
transform que dibuja su propia caja, el de su hover incluido: el desplazamiento es el `translate`
individual que el navegador aplica junto con `transform`, igual que Photon compone los dos, y un
deslizamiento que termina sin llegar a abrir se desliza de vuelta (*desde 0.2.0-preview.61*).

**Código**: `CodeBlock` (solo lectura) y `CodeEditor` (caret, selección, teclado). El modelo completo
y las dos superficies están documentados en la página [Editor de código](CodeEditor-es).

Cada componente se entrega con pins del realizador web, imágenes golden nativas (claro + oscuro),
fixtures transpilados y fijados que se ejecutan en vitest, y el showroom en vivo (`/` y `/shared` en
DefaultUIDashboard: SSR + identidad de hidratación + interacción verificadas de punta a punta por la
suite de Playwright). Sistemas que se entregan junto a la biblioteca: el sistema de movimiento por
transición de estado (entrada/salida de Presence), la pipeline de puntero (hover, arrastrar para
descartar con slop/cancel/glide), el compositor de scroll (anclado real con `Pinned`), los overlays
anclados y la gestión de foco modal (más abajo).

## Ver también

- [Interacción y accesibilidad](Interaction-es)
- [Campos y estilos](FieldsAndStyles-es)
- [Listas y datos](ListsAndData-es)
- [Diseño, enlaces y overlays](LayoutLinksAndOverlays-es)
- [Componentes write-once](WriteOnceComponents-es): la arquitectura compartida sobre la que van estos componentes
- [Design System](DesignSystem-es): tokens, densidad, theming, el motor de estilos atómico
- [Editor de código](CodeEditor-es): el modelo del editor, `CodeBlock` y `CodeEditor`
- [Integración con el servidor](ServerIntegration-es): SSR, SEO y configuración del servidor
