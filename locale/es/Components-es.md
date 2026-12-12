# Componentes

> 🌐 Esta página en: [English](Components) · [Português](Components-pt-BR) · **Español** · [Français](Components-fr) · [Deutsch](Components-de)

La biblioteca de componentes (`eQuantic.UI.Components`) es **write-once**: cada componente se
escribe una vez en C# contra el vocabulario abstracto de `eQuantic.UI.Primitives`, y se realiza
según el destino, DOM + CSS en la web, píxeles de GPU a través de [Photon](Photon-es) en nativo. No
"dos APIs parecidas", literalmente la misma clase. La arquitectura (capas, realizadores, paridad de
hidratación) está documentada en [Componentes write-once](WriteOnceComponents-es).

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
una barra es ancha); pasado eso la respuesta es un `Drawer` en cualquiera de los dos. El título, el slot `leading` y las acciones de la barra, y el icono de un destino, son nodos, no strings ni glifos del catálogo ([La navegación recibe tu propio contenido](#la-navegación-recibe-tu-propio-contenido)).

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

## El contrato de interacción

El contrato de interacción del design system (§10 de la especificación) lo implementan los
realizadores, así que cada componente lo hereda en lugar de improvisarlo uno a uno. Lo que sigue es
el comportamiento entregado.

### El hover es derivado, y nunca se dispara en táctil

*Desde **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol="MidpointWith" src="src/eQuantic.UI.Primitives" -->

No hay una sexta ranura de color: el relleno de hover de un control relleno es **derivado** (el punto
medio por canal de `Base` → `Pressed`, expuesto como `VariantColors.Hover`), y las variantes
discretas (Outline, Ghost, `IconButton` Standard) hacen hover sobre `SurfaceSubtle`, el relleno que
su estado pressed ya usa. `Button` e `IconButton` lo escriben; en la web cada regla `:hover` que
emite el motor atómico vive detrás de `@media (hover: hover)`, así que el tap-hover pegajoso de un
navegador táctil no encuentra ninguna regla, y en Photon un movimiento etiquetado como táctil se
salta el hover por completo. Pressed siempre le gana a hover, y la entrada y salida del hover van en
el mismo peldaño de 100 ms que la respuesta de pressed.

### Los controles de selección compuestos son UNA parada de tabulación

*Desde **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol="PressableRole" src="src/eQuantic.UI.Primitives" -->

`RadioGroup` y `SegmentedControl` siguen el contrato nativo de `<input type=radio>`: el grupo es un
único `role="radiogroup"` enfocable que lleva el nombre del grupo, las flechas mueven la selección y
dan la vuelta en los extremos (Abajo es el *siguiente* en un radiogroup: orden de lectura, no valor
de slider), y cada opción es un `role="radio"` que declara `aria-checked`, fuera del orden de
tabulación, todavía pulsable con el puntero. El vocabulario lleva esto como `PressableRole.Radio`, y
la forma se ha adoptado desde entonces en los compuestos: los elementos de `Tabs` son `role="tab"`
que declaran `aria-selected` (una pestaña se escoge, no se marca) bajo la única parada de la tira, y
las filas de Menu/Select son `menuitem`/`option` (ver más abajo).

### Las opciones de un grupo de radio reciben un builder

*Desde **0.2.0-preview.73***  <!-- eq:since 0.2.0-preview.73 symbol="Func<int, VisualNode>? optionBuilder" src="src/eQuantic.UI.Components" -->

`optionBuilder` dibuja lo que muestra una opción, por su índice, junto al anillo que el grupo conserva:

```csharp
RadioGroup(plans, selected, onChanged,
    optionBuilder: i => Row(gap: Space.S2, children: [Text(plans[i]), Text(prices[i], TypeRole.Caption)]))
```

El nombre de la opción en `options` sigue siendo su nombre accesible, así que un lector anuncia el plan
mientras la pantalla lo muestra con su precio, y el grupo conserva su única parada de tabulación, sus flechas
y sus filas. Un texto al que el builder no da color toma el de la opción, atenuado mientras el grupo está
deshabilitado.

### Los elementos de un menú reciben un builder

*Desde **0.2.0-preview.77***  <!-- eq:since 0.2.0-preview.77 symbol="Func<int, VisualNode>? itemBuilder" src="src/eQuantic.UI.Components" -->

`itemBuilder` dibuja lo que muestra un elemento de un `Menu` o de un `ContextMenu`, por su índice, en la fila
que el menú conserva:

```csharp
Menu(trigger, items, onSelect,
    itemBuilder: i => Row(gap: Space.S2, children: [Text(items[i].Label), Text(shortcuts[i], TypeRole.Caption)]))
```

El `Label` del elemento sigue siendo su nombre accesible, así que un lector anuncia el comando mientras la
pantalla lo muestra con su atajo, y el menú conserva sus filas, el resaltado del teclado y sus pulsaciones. Un
texto al que el builder no da color toma el del elemento, el destructivo para un elemento destructivo.

### Un botón, un chip o una casilla muestra el contenido de la propia app

*Desde **0.2.0-preview.76***  <!-- eq:since 0.2.0-preview.76 symbol="public VisualNode? Avatar" src="src/eQuantic.UI.Components" -->

`Button`, `FormSubmit` y `Chip` reciben un `child`, y `Checkbox` y `RadioGroup` un `title`, cada uno un nodo: una
cadena como antes, o una fila con un icono, una insignia o un componente de la propia app. Un texto que no indica su
propio aspecto se dibuja como siempre se dibujó la etiqueta del control, y un `Icon` al tamaño de los iconos del
propio control.

```csharp
Button(Row(gap: Space.S2, children: [Icon(Icons.Plus), Text("New invoice")]), onPressed: Create)
Chip("Ana", onPressed: Toggle, avatar: Icon(Icons.Person))
RadioGroup(plans, selected, onPicked, title: Row(gap: Space.S1, children: [Icon(Icons.Info), Text("Plan")]))
```

Un control se nombra por las palabras de su contenido, en la web y en Photon, así que un hijo que es un componente de
la propia app sigue nombrando el botón. Un grupo de radio se nombra por su título, que es la parte que tiene al lado
(vea "Una parte nombra o describe lo que tiene al lado" más abajo). Una casilla se nombra por su título, que es la
parte dentro de ella, así que un encabezado junto a una lista de casillas nombra el grupo que las rodea. Un grupo de
radio deshabilitado, o sin opciones, no es un grupo, y su título se lee como el texto que es. El `avatar` de un chip se dibuja antes de su hijo,
y un chip de filtro seleccionado dibuja su marca en el lugar del avatar, así que el chip conserva su ancho cuando
alterna.

### Una fila, una sección o una acción muestra el contenido de la propia app

*Desde **0.2.0-preview.76***  <!-- eq:since 0.2.0-preview.76 symbol="public VisualNode ActionTitle" src="src/eQuantic.UI.Components" -->

Un `ListItem` recibe su `title` y su `subtitle` como nodos, un `AccordionItem` su `Title`, y un `SwipeableRow` el
`actionTitle` que muestra su acción revelada. Una string funciona como antes, y un texto que no nombra aspecto propio se
dibuja como siempre se dibujaron el título de la fila, su leyenda, el encabezado de la sección o las palabras de la
acción.

```csharp
ListItem(Row(gap: Space.S1, children: [Text("Inbox"), Badge(3)]), "3 new", onPressed: Open)
new AccordionItem(Row(gap: Space.S2, children: [Icon(Icons.Info), Text("Shipping")])) { Content = details }
new SwipeableRow(row, actionTitle: "Archive", Icons.Check, onAction: Archive)
```

Una fila que se pulsa, el encabezado de una sección y una acción revelada se nombran por las palabras de su contenido,
en la web y en Photon. Una fila se lee por su título y su subtítulo juntos, como el `ListTile` de Flutter los une.

### Un diálogo, un aviso, un tooltip o un avatar muestra el contenido de la propia app

*Desde **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="public VisualNode Message" src="src/eQuantic.UI.Components" -->

Lo que estos componentes muestran es un nodo, una fila con un icono, una cifra en negrita o un componente de la propia
app, y una string funciona como antes. Un `Dialog` recibe `title`, `content` y `actions`, una `DialogAction` su `Child`,
un `Toast` su `content` y su `action`, un `Banner` su `title` y su `content`, un `Tooltip` su `message`, un
`EmptyState` su `icon`, `title` y `content`, y un `Avatar` su `child`. Cada texto que no nombra aspecto propio se dibuja
con el aspecto que el componente siempre le dio, y un nodo que nombra su propio aspecto lo conserva.

```csharp
Dialog(Row(gap: Space.S2, children: [Icon(Icons.Warning), "Delete card?"]),
    Row(children: ["Its ", Text("automatic payments", TypeRole.Label), " will stop."]),
    [new DialogAction("Keep", Close, Variant.Ghost), new DialogAction("Delete", Delete, Variant.Destructive)])
Toast(Row(children: ["Sent ", Text("€120.00", TypeRole.Label)]), action: "Undo", onAction: Undo)
Banner(Variant.Warning, "Offline", content: Row(children: ["Changes sync when ", Link("/status", "you reconnect")]))
EmptyState(Image("/empty-inbox.svg", 48, 48), "Inbox zero", "Nothing waits for you.")
Tooltip(IconButton(Icon(Icons.Search), "Search"), Row(gap: Space.S1, children: ["Search", Text("⌘K", TypeRole.Label)]))
Avatar("JD", name: "Jane Doe")
```

Un diálogo se nombra por su título, sea el que sea: el título es una `LabelPart` que nombra solo el diálogo
(`NamesContainer`, el `Semantics(namesRoute: true)` de Flutter), así que un título que es un componente de la propia app
lo nombra igualmente, y un campo del contenido, con etiqueta o sin ella, nunca toma el título. Un diálogo dibujado con
`InFlow` no tiene capa que nombrar, y su título es texto donde está. La acción de un diálogo, la `action` de un toast y
el `message` de un tooltip pueden ser un componente de la propia app: una acción se nombra por las palabras que lleva
dentro en los dos destinos, y un tooltip se lee después del nombre de su propio ancla. La web describe el ancla por las
palabras del panel dibujado, así que dos tooltips cuyos mensajes son componentes describen cada uno su ancla.

El `icon` de un estado vacío es cualquier nodo, un `Icon` de un paquete o una `Image` de la propia app. Se centra en el
círculo, y un `Icon` que no nombra tamaño ni color se dibuja con los del círculo, mientras que uno que nombra los suyos
los conserva. El `child` de un avatar se dibuja entero en una línea, en el color del tono, y ninguno dibuja el glifo de
persona, así que pasa las iniciales que quieras dibujar. El tono nace de `name:`, después de las palabras de un `child`
string: un `child` que es otro nodo toma el primer tono de la paleta salvo que el avatar reciba un `name`, que es lo que
una app pasa para conservar tonos distintos. `name` es también el nombre accesible de una foto fijada con `ImageSource`.

### Las superficies modales son dueñas del teclado, y lo devuelven

*Desde **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol="data-eq-trap" src="src/eQuantic.UI.Web" -->

Un `Overlay` modal y abierto (que es sobre lo que se construyen `Dialog`, `Drawer` y `BottomSheet`)
es un diálogo en la web: `role="dialog"`, `aria-modal="true"` (la página de detrás es inerte para la
tecnología de apoyo), y `tabindex="-1"` para que la capa misma sea el recurso de foco inicial (una
hoja sin nada enfocable enfoca la hoja, según la especificación). Mientras está abierta, Tab y
Shift+Tab circulan dentro y una guarda de `focusin` recupera cualquier cosa que se escape por otra
vía; cuando se cierra (eliminada, cerrada manteniéndose montada a través de `Overlay.Motion`, o a
mitad de la animación de salida) **el foco vuelve al elemento que la abrió, en todos los caminos de
cierre**. Los diálogos se apilan en orden inverso al de entrada. `Toast` nunca atrapa (es la capa no
modal), y `Popover` deliberadamente no está atrapado: un popover es una superficie no modal, así que
Tab sale de él.

Photon retiene el mismo recorrido. Mientras se muestra un `Overlay` modal y abierto, Tab y Shift+Tab
visitan solo los controles del que está encima y dan la vuelta dentro de él: un menú abierto en el
diálogo forma parte del recorrido, un toast no, y un diálogo sin controles retiene el teclado sin nada
enfocado detrás. En los dos destinos el control que tiene el foco responde primero a Tab, así que un
editor de código en un diálogo indenta, y el diálogo solo hace circular un Tab que el editor deja pasar.

Cuando el elemento que abrió la capa ya no existe al cerrarse (el diálogo de confirmación borró la fila cuyo botón lo abrió), el foco va al control que ahora ocupa su lugar entre los que Tab alcanza debajo de la capa: el mismo control de la fila siguiente, o el último cuando era la última fila, como el patrón de diálogo de WAI-ARIA pide un elemento lógico. Una fila que solo sale después de que el diálogo se cerró, cuando una server action responde, pasa el foco a su lugar en ese momento, salvo que el usuario lo haya movido, y de dos diálogos que se cierran juntos, quien abrió el de abajo recibe el foco. Photon hace todo esto como la web: una capa modal que se abre toma el foco, en el control marcado `InitialFocus` o en el primero, y lo devuelve al cerrarse, con el anillo visible solo cuando el teclado la abrió (*Desde 0.2.0-preview.72*). Un diálogo abierto desde un elemento de menú devuelve el foco al disparador del menú: un elemento deja el teclado en el disparador cuando se pulsa, como las flechas lo dejan allí mientras recorren los elementos, así que el diálogo registra el disparador aunque el elemento se vaya con su menú.

*Desde **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="data-eq-initial-focus" src="src/eQuantic.UI.Web" -->

La capa también declara su NOMBRE (`Overlay.Label`, ya que el `Dialog` pasa su título como
`aria-label`), una confirmación destructiva es un `role="alertdialog"` anunciado de forma asertiva
(`Overlay.Alert`), y el foco inicial prefiere la acción SEGURA: el `Dialog` marca su botón Ghost
(`Button.InitialFocus`), así que un Enter pulsado por reflejo cancela en lugar de destruir.

### Las teclas propias de un componente responden donde está el teclado

*Desde **0.2.0-preview.59***  <!-- eq:since 0.2.0-preview.59 symbol="bool FocusScoped" src="src/eQuantic.UI.Primitives" -->

Un `Shortcut` responde donde sea que esté el teclado mientras su subárbol está montado, y el último
montado gana un acorde: lo que necesitan el ⌘K de una paleta y el Escape de un diálogo. Las teclas
propias de un componente son del otro tipo, y `FocusScoped` es para ellas: el acorde responde solo
mientras el foco está dentro del subárbol, y una tecla que ningún ámbito tiene se deja en paz, al
navegador en la web.

```csharp
Shortcut(form, KeyChord.Command("s"), Save, focusScoped: true)
```

El ⌘F del editor de código y el F7 del diff se declaran así. Con dos editores en una página, ⌘F
abría el buscar del último montado, donde quiera que estuviese el teclado. Abre el buscar de aquel
en el que se está escribiendo ahora, y con el teclado en ninguno de los dos el navegador conserva su
propio buscar. Los `Shortcuts` de Flutter siempre responden al foco: este es de ese tipo, al lado
del que vale para toda la página.

*Desde **0.2.0-preview.60***  <!-- eq:since 0.2.0-preview.60 symbol="bool Enabled" src="src/eQuantic.UI.Primitives" -->

Un acorde que solo vale mientras algo está en pantalla se queda en el árbol y declara si está vivo
con `Enabled`: si no, no liga nada, así que la tecla sigue hacia lo que sea que la tomaría, igual que
una `Action` que no está habilitada la deja pasar en Flutter. Montado y desmontado alrededor de su
subárbol en cambio, movería ese subárbol dentro del árbol.

```csharp
Shortcut(layers, KeyChord.Escape, CloseFind, focusScoped: true, enabled: findOpen)
```

La barra de buscar del editor de código se cierra así: Escape cierra la barra del editor en el que
está el teclado, la barra o el código, y mientras la barra está cerrada un diálogo alrededor del
editor conserva su propio Escape. `Select`, `Menu`, `TimePicker` y `DatePicker` sostienen las teclas
de su panel igual, así que abrir un panel no mueve nada en el árbol y el foco del teclado se queda
donde estaba.

*Desde **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="bool focusScoped = false" src="src/eQuantic.UI.Components" -->

La fábrica `Shortcut` recibe los dos, `focusScoped:` y `enabled:`, como su constructor, así que una pantalla
los pasa como argumentos y nunca los fija en un inicializador.

De dos atajos del mismo acorde donde uno envuelve al otro, responde el de dentro, en la web y en
Photon, igual que los atajos más cercanos al foco responden primero en Flutter: en un diálogo, el
Escape de la barra de buscar cierra la barra, y el siguiente Escape cierra el diálogo.

Un atajo de Escape espera al editor de código o a la hoja de cálculo en que está el teclado, en la web
y en Photon, mientras tenga algo propio que cerrar: una lista de autocompletado, una tarjeta, un
snippet que se recorre, un segundo cursor, una celda en edición. En un diálogo, el Escape cierra la
lista o cancela la edición y el diálogo sigue abierto; el siguiente Escape cierra el diálogo. Cualquier
otro atajo sigue respondiendo antes que el editor, así que el ⌘K de una paleta es de la app también
dentro de él, y el atrás de Android cierra el diálogo tenga lo que tenga el editor.

### Los campos le dicen a la tecnología de apoyo su nombre, y su error

*Desde **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol=".eq-desc" src="src/eQuantic.UI.Web" -->

`TextInput` da a la entrada su `title` como el nombre accesible, su texto de ayuda o de error
como la *descripción* accesible (asociada vía `aria-describedby`), y la condición de error como
`aria-invalid`. La línea del texto bajo el campo es una región viva en todos los destinos, presente
desde el primer fotograma, así que un mensaje que aparece en ella se anuncia una vez, y quien
recorre la página con un lector la encuentra una vez. Lo que oye un lector de pantalla es
exactamente la cadena que lee quien ve. `SearchField` y la barra de buscar del editor de código
promueven su placeholder a nombre real: un placeholder desaparece bajo el texto, así que nunca
sustituye a uno.

En Photon el error también es el estado del campo (#1967): AppKit lo lee como `AXInvalid`, que es lo
que WebKit informa para `aria-invalid`, y Android como la marca de contenido inválido del nodo.
UIKit no tiene ese estado en su API pública, así que en iOS VoiceOver oye el mensaje que anuncia la
región viva del texto, y no un estado.

### El título, la ayuda y el error de un campo son contenido

*Desde **0.2.0-preview.76***  <!-- eq:since 0.2.0-preview.76 symbol="bool TitleHidden" src="src/eQuantic.UI.Components" -->

```csharp
TextInput(_email, v => SetState(() => _email = v),
    title: Row(gap: Space.S1, children: [Icon(Icons.Mail), Text("Email")]),
    helper: Row(children: [Icon(Icons.Info), Text("We never share it.")]),
    error: _error)
```

`TextInput`, `FormInput`, `NumberInput`, `MoneyInput` y `DatePicker` reciben `title:`, `helper:` y `error:` como un
`VisualNode`, y una cadena sigue valiendo. El título se dibuja encima del campo en el rol Label y en el color
secundario, salvo que el nodo diga su propio aspecto. La ayuda y el error se dibujan en la línea del texto. El título
nombra el campo y la ayuda o el error lo describe, y un título que es un componente propio (un `Row` con un `Icon` y
un `Text`, por ejemplo) nombra el campo con las palabras que dibuja. Un `Select` recibe `hint:`, un nodo, para lo que
su campo cerrado muestra antes de una elección, y dibuja la palabra localizada del SDK cuando no tiene ninguno. Era
`placeholder:`. Un `FileUpload` recibe `title:` y `hint:` como nodos. Un `Select` recibe `title:`, `semanticLabel:` y `titleHidden:` como los campos.

### Un formulario que dibuja sus propias etiquetas

*Desde **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="bool LabelHidden" src="src/eQuantic.UI.Components" -->

```csharp
Text("Delivery day", TypeRole.Label),
DatePicker(day, d => SetState(() => day = d), semanticLabel: "Delivery day", titleHidden: true),
```

Un formulario que coloca él mismo sus etiquetas, en una columna propia o al lado de cada campo,
mostraría el título de un campo por segunda vez. `titleHidden:` en `TextInput`, `DatePicker` y `DateTimePicker`
(los dos títulos), o `TitleHidden` en el componente, no dibuja nada en el lugar del título. `semanticLabel:` es el
nombre que nunca se dibuja, una cadena, y nombra el campo en lugar del título: un lector de pantalla lo oye una vez,
como quien ve ve la etiqueta una vez. `TextInput`, `FormInput`, `NumberInput`, `MoneyInput`, `DatePicker` y
`TimePicker` reciben `semanticLabel:`, y `DateTimePicker` recibe `dateSemanticLabel:` y `timeSemanticLabel:`. Es el
camino para nombrar un campo cuando el formulario dibuja las etiquetas en una celda propia, como una cuadrícula de
etiquetas junto a una cuadrícula de campos, donde un `LabelPart` junto al campo alcanzaría todos los campos.

Un título oculto no dibuja nada, así que el campo necesita un `semanticLabel`: el build rechaza un título oculto sin
él, con una `InvalidOperationException` que nombra `semanticLabel`.

### Un selector se nombra por su título dibujado

*Desde **0.2.0-preview.76***  <!-- eq:since 0.2.0-preview.76 symbol="bool TitleHidden" src="src/eQuantic.UI.Components" -->

```csharp
TimePicker(_at, t => SetState(() => _at = t), title: "Pickup time", semanticLabel: "Pickup time")
DateTimePicker(_when, w => SetState(() => _when = w), dateTitle: "Day", timeTitle: "Time",
    dateSemanticLabel: "Pickup day", timeSemanticLabel: "Pickup time")
```

`TimePicker` recibe `title:`, dibujado encima del selector como el título de un campo, y `semanticLabel:`, que era su
`label:` y nunca se dibujó. `DateTimePicker` recibe `dateTitle:` y `timeTitle:`, dibujados encima de cada mitad, y
`dateSemanticLabel:` y `timeSemanticLabel:`. Un selector se nombra por las palabras que dibuja su título, un componente propio incluido, en la web y en Photon
por igual. `semanticLabel:` lo nombra por encima del título. Un selector sin ninguno de los dos se nombra con el
"Choose a time" del SDK, así que la app no repite las palabras del título en `semanticLabel`.

### Un selector muestra el valor que se le entrega

*Desde **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="class DevelopmentNotices" src="src/eQuantic.UI.Primitives" -->

```csharp
DatePicker(_day, day => SetState(() => _day = day), title: "Day")   // handed back what it reported
```

Un `DatePicker`, un `TimePicker` o un `DateTimePicker` muestra el valor que se le entrega e informa
una elección por `onChanged`, para que la página la guarde y se la devuelva. Una página que guarda
el día y le entrega `null` al selector (`DatePicker(null, ChooseDay)`) ve el campo vacío en cada
redibujado mientras el día sigue elegido por debajo. En desarrollo el selector lo dice: la consola
del navegador, y el logger de una app Photon en Development, reciben `A DatePicker reported
7/17/2026 through onChanged and was drawn again with no date…`, una vez por cada error, y un
`DateTimePicker` lo dice por el momento, nunca más por sus mitades. Una página en producción no dice
nada, y no paga nada por ello. *¿Cómo lo resuelve Flutter?* Un controller que la página posee; React
dice lo mismo de un input que pasa de controlado a no controlado.

### Un calendario empieza la semana donde la aplicación lo dice

*Desde **0.2.0-preview.75***  <!-- eq:since 0.2.0-preview.75 symbol="DayOfWeek? firstDayOfWeek" src="src/eQuantic.UI.Components" -->

```csharp
DatePicker(day, d => SetState(() => day = d), title: "Delivery day", firstDayOfWeek: DayOfWeek.Monday)
```

Un calendario empieza sus semanas en el día que nombra la cultura, que es el del CLDR: domingo en pt-PT y en Estados Unidos,
lunes en la mayor parte de Europa. Una aplicación cuyos lectores cuentan la semana de otra manera nombra el día con
`firstDayOfWeek:` en `Calendar`, `DatePicker` o `DateTimePicker`, sin cambiar su cultura. Empieza las semanas de la
cuadrícula, encabeza su primera columna y acota las teclas Home y End. Si se omite, es el día de la cultura, como antes.

### En un teléfono, el calendario de un selector de fecha sube en una sheet

*Desde **0.2.0-preview.75***  <!-- eq:since 0.2.0-preview.75 symbol="SheetOpener" src="src/eQuantic.UI.Components" -->

En una ventana más estrecha que 600 dp, la de un teléfono, un `DatePicker` abre su calendario en un `BottomSheet` que sube
desde el borde inferior, donde llega el pulgar. Desde una ventana mediana hacia arriba se abre en el panel anclado bajo el
campo, como antes. El SDK decide por la clase de tamaño de la ventana, en la web y en Photon, y la aplicación no escribe
nada: el campo sigue siendo escribible a cualquier ancho, el scrim, Esc y un día elegido cierran la sheet, y el foco vuelve
al botón del calendario. Un lector de pantalla oye la sheet como "Choose date": un `BottomSheet` recibe `label:`, su nombre
accesible, que cualquier sheet de una aplicación propia también puede pasar.

### El estado de una casilla es un atributo, nunca su nombre

*Desde **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="SemanticCheck" src="src/eQuantic.UI.Native.Components" -->

`Checkbox` es un `role="checkbox"` y `Switch` un `role="switch"`, cada uno declarando su estado como
`aria-checked`, con `"mixed"` para la casilla indeterminada, y solo ahí, la regla propia de ARIA. El
NOMBRE accesible es para qué sirve el control, y nunca cambia cuando cambia el estado (un nombre que
alterna se lee como si apareciera un control distinto). De forma nativa el árbol de semántica lleva
la misma respuesta (`SemanticCheck` Off/On/Mixed), que macOS mapea al valor numérico de
`AXCheckBox`, así que VoiceOver anuncia el estado **en el idioma del usuario**, que es por lo que las
viejas cadenas "Checked"/"On" salieron del SDK por completo.

### Un slider dice lo que tiene

*Desde **0.2.0-preview.55***  <!-- eq:since 0.2.0-preview.55 symbol="record struct AdjustableValue" src="src/eQuantic.UI.Primitives" -->

Un `Slider` declara su VALOR, no solo su nombre: `aria-valuenow`, `aria-valuemin` y `aria-valuemax`
en la web, y el valor del nodo semántico en Photon, así que VoiceOver y TalkBack anuncian la misma
cadena. ARIA exige que `role="slider"` lleve `aria-valuenow`, y cada slider anterior a esta versión
anunciaba su etiqueta y nada más. Cuando el número no es lo que diría una persona, `valueText` lo
dice en palabras, y un lector anuncia esas palabras EN LUGAR del número:

```csharp
Slider(budget, onBudget, valueText: "R$ 400");
```

En el vocabulario es `Adjustable.Value`, un `RangeValue(Now, Min, Max)` con un `Text` opcional, y el
rol sigue al valor: un `Adjustable` en su rol por defecto es un slider cuando tiene uno y un `group`
cuando no tiene ninguno, que es lo que es un contenedor enfocable que las flechas ajustan. Un valor
en `Tablist` o `Radiogroup`, roles que no llevan ninguno, no se emite.

### Una región viva dice lo que acaba de cambiar

*Desde **0.2.0-preview.56***  <!-- eq:since 0.2.0-preview.56 symbol="class LiveRegion" src="src/eQuantic.UI.Primitives" -->

Algunos cambios no tienen foco que los lleve: aparece un toast, un banner cambia su texto, un filtro
deja tres resultados donde había cuarenta. Un lector de pantalla no dice nada de todo eso a menos
que la región que cambió se anuncie. `LiveRegion` envuelve la parte que cambia, y los dos
realizadores la hablan: `aria-live` en la web (`polite`, o `assertive` para
`LiveRegionUrgency.Assertive`), y la ranura de anuncio de la semántica nativa en Photon, que es lo
que leen VoiceOver y TalkBack.

```csharp
LiveRegion(results, label: "Results");
```

`Banner` y `Toast` ya llevan una, así que lo que dicen se anuncia sin que quien llama lo pida. El
anuncio se calcula UNA VEZ POR CAMBIO, desde el frame en el que se dibuja el contenido y no desde el
recorrido de semántica: ese recorrido responde a un puente de plataforma cuando la tecnología de
apoyo tiene curiosidad, lo que puede ser nunca, una vez o tres veces en el mismo frame, y un anuncio
colgado de él se repetiría un número de veces que nadie eligió.

### Un subárbol se oye como uno solo, o no se oye

*Desde **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="class MergeSemantics" src="src/eQuantic.UI.Primitives" -->

Una fila que dibuja un interruptor junto a su etiqueta son dos paradas para un lector de pantalla: una línea de
texto y un interruptor sin nombre. Y las iniciales que dibuja un avatar se leen antes del nombre que la fila ya
dice. Dos envoltorios dicen lo que el lector debe oír, y ninguno dibuja nada ni añade geometría.

`MergeSemantics` hace de su subárbol UNA parada, nombrada por todo lo que dice en orden de lectura. Cuando hay un
control dentro, la parada es el primer control, con su rol, su valor y su estado, y pulsar la parada lo pulsa.
Sin control, la parada es un grupo nombrado de la misma forma. Un segundo control sigue siendo una parada propia.
`ExcludeSemantics` saca su subárbol de lo que el lector oye, en la web y en cada puente nativo, y
`excluding: false` lo desactiva sin cambiar el árbol.

```csharp
MergeSemantics(Row(children: [Text("Wi-Fi"), Switch(_on, Toggle)]));   // one switch, named "Wi-Fi"
Row(children: [ExcludeSemantics(Avatar("JD")), Text("Jane Doe")]);      // the initials are not read
```

No envuelvas un control en `ExcludeSemantics`: como el de Flutter, oculta todo lo que contiene, así que un
control dentro sigue recibiendo la pulsación y el Tab sin que ningún lector pueda decir que está ahí. En la web,
la parada fusionada se nombra por las partes que oculta con `aria-labelledby`, así que el navegador calcula el
nombre y cambia cuando cambia el texto.

Un merge también puede ser un encabezado. `MergeSemantics(child, headingLevel: 2)` hace de la única parada un
encabezado de ese nivel (de 1 a 6; cualquier otro valor lanza), nombrado por lo que contiene su hijo, así que un título
que es una fila con un glifo y una palabra, o un logo con etiqueta, es UN solo encabezado. La web escribe un `h2`
cuando el hijo baja solo a contenido de texto corrido (texto, sus tramos, un glifo o una imagen en línea) y un `div`
con `role="heading"` y `aria-level` cuando contiene una caja; Photon escribe un texto estático con ese nivel de
encabezado.

### Una parte nombra o describe lo que tiene al lado

*Desde **0.2.0-preview.75***  <!-- eq:since 0.2.0-preview.75 symbol="class LabelPart" src="src/eQuantic.UI.Primitives" -->

Un diálogo cuyo título es una fila con un icono, o un campo cuya etiqueta es un componente de la propia app, no tiene
una cadena que dar como nombre. `LabelPart` marca la parte que NOMBRA su nombrable más cercano, y `DescriptionPart` la
parte que lo DESCRIBE, lo que un lector oye después del nombre y el estado. Ninguna dibuja nada, añade geometría ni es
una parada propia, así que lo que contienen se sigue leyendo donde está.

Los nombrables son una capa modal, un panel de diálogo, un `Group`, una `LiveRegion`, un `TextEntry`, y una casilla,
un botón de opción o un interruptor. Una parte alcanza el más cercano a su alrededor, o el único campo a su lado en la
misma columna, así que la etiqueta de un campo nombra el campo y el título de un diálogo nombra el diálogo. Una parte
gana a la cadena que trae el nombrable, y la cadena sigue siendo el nombre cuando la parte no dice nada.

```csharp
Overlay(Column(children: [
    LabelPart(Row(children: [Icon(Icons.Warning), "Delete file?"])),   // names the dialog
    DescriptionPart("It cannot be undone."),                            // describes it
]));
Column(children: [LabelPart("Email"), TextEntry(_email, SetEmail), DescriptionPart("We never share it.")]);
```

Una columna con una etiqueta y dos campos se rechaza al dibujarse, en todos los destinos, en lugar de nombrar el primer
campo: dé a cada campo su propia `Column` o su propio `Group`. Un campo que trae su propio `Label` se reclama solo contra las partes de etiqueta,
así que un título a su lado nombra el diálogo que rodea a ambos, y nunca un control más adelante. Una
`DescriptionPart` aún lo describe cuando es el único control de su nodo y ninguna parte más cercana lo alcanzó, así que
la descripción de un diálogo que está en el mismo nodo que un campo que se nombra a sí mismo describe el campo, no el diálogo. En la web el nombrable apunta a las partes con
`aria-labelledby` y `aria-describedby`, así que el navegador calcula las palabras y cambian cuando cambia el texto; en
Photon su parada se nombra y se describe con el texto bajo las partes, y VoiceOver y TalkBack leen la descripción
después del nombre (TalkBack desde Android 9 en un control que no es un campo).

*Desde **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="bool namesContainer = false" src="src/eQuantic.UI.Components" -->

`LabelPart(title, namesContainer: true)` nombra solo el contenedor alrededor de la parte, nunca un control a su
lado: así el título de un diálogo nombra el diálogo, sean cuales sean los campos de su columna, como el
`Semantics(namesRoute: true)` de Flutter nombra la ruta. El constructor y la fábrica lo reciben como argumento.

### Una parte recibe un nombre propio

*Desde **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="class Semantics" src="src/eQuantic.UI.Primitives" -->

Un glifo y una decoración que un builder dibuja para la miga actual, una valoración dibujada como estrellas, un estado
dibujado como una forma de color: cada uno es una parte sin palabras propias, y ninguno de los wrappers de arriba puede
nombrarla. Un control se nombra con su propio `Label`, un grupo con `Group`, y una parte con palabras se oye como una
sola parada con `MergeSemantics`.

`Semantics` la nombra. La parte es UNA parada, una imagen nombrada por la etiqueta, y nada de lo que dibuja se oye
además. No dibuja nada ni añade geometría, y una etiqueta vacía no nombra nada, así que la parte se lee entonces como lo
que contiene.

```csharp
Semantics(Row(children: [Icon(Icons.Heart), Icon(Icons.Heart), Icon(Icons.Heart)]), "Rated 3 of 5");   // one picture
Semantics(Row(children: [Avatar("JD"), Icon(Icons.CheckCircle)]), "Jane Doe, online");                   // the initials are not read
```

En la web el host de la parte toma `role="img"` con la etiqueta, porque un nombre escrito en un elemento cuyo rol no
admite ninguno no lo lee nadie. En Photon su parada es una imagen en los límites de la parte. Úsela fuera de cualquier
control, y no envuelva ningún control con ella: un control dentro seguiría recibiendo una pulsación y un Tab sin que
ningún lector pudiera decirle a nadie que está ahí. Dentro de un `MergeSemantics`, la parte es una de las palabras que
el merge une. Por ahora, manténgala también fuera de un `LabelPart` y de un `DescriptionPart`: Photon todavía no lee
una parte nombrada entre las palabras que nombran un diálogo, un grupo o un campo, y la web sí (#2096).

### Una navegación dice DÓNDE ESTÁS

*Desde **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="class DestinationSemanticsTests" src="tests/eQuantic.UI.Web.Tests" -->

Una barra anunciaba sus tres destinos de forma idéntica, "Activity, button", "Search, button",
"Profile, button", porque el activo era una píldora y un tinte, que es absolutamente nada para un
lector de pantalla. Es la única pieza de estado que una navegación existe para llevar, y ninguna de
las tres grafías que tenía el vocabulario podía decirla: un destino no está PRESSED (no alterna), no
está CHECKED (no se está eligiendo nada), y no está SELECTED (una pestaña cambia un panel; un destino
cambia dónde ESTÁS).

Así que `PressableRole.Destination` se sumó al conjunto, y `Link.Current` a su lado para el modismo
de navegación propio de la web. `BottomNavigation`, `NavigationRail` y un `ListItem` marcado
`Selected` lo declaran por ti; una barra lateral construida a mano con `Link`s dice `Current = true`
en el que coincide con la ruta.

- **Web**: `aria-current="page"`, y solo en el actual. `aria-current="false"` es legal, inútil y se
  lee en voz alta, así que nueve enlaces anunciando "no actual" es peor que el silencio.
- **Nativo**: el árbol de semántica lleva el bit, y cada puente lo reporta con la palabra más cercana
  que tiene su plataforma: el trait `Selected` en iOS, `accessibilitySelected` en macOS, `Selected`
  en la info de nodo de Android.
- **Orden de tabulación**: un destino CONSERVA su parada de tabulación, al contrario que una pestaña
  o un radio. Una navegación es una lista de enlaces, no un compuesto con un único punto de entrada,
  y quien usa el teclado y llega a una barra espera recorrerla.

### Los tooltips llegan al teclado, y Escape los descarta

*Desde **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="DescribesAnchor" src="src/eQuantic.UI.Primitives" -->

El foco del teclado revela un `Tooltip` exactamente como el hover (`:has(:focus-visible)`,
focus-visible y no focus-within, porque un tooltip que salta en cada clic de ratón está en medio),
la píldora es un `role="tooltip"` real al que el disparador apunta con `aria-describedby` (un lector
de pantalla oye la pista después del nombre del control sin que nada se revele), y Escape oculta un
tooltip revelado SIN mover puntero ni foco, que es la cláusula de descartabilidad de la WCAG 1.4.13.
Salir del disparador limpia la supresión, así que la siguiente visita vuelve a revelar: Esc es un
"no ahora", nunca un "nunca más". En reposo la píldora queda oculta al lector igual que a la vista,
en todos los destinos, así que quien recorre la página nunca la encuentra como una línea aparte.

### Un disparador dice si está abierto

*Desde **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="public bool? Expanded" src="src/eQuantic.UI.Primitives" -->

Un chevron rotado es pintura, y la pintura no dice nada a la tecnología de apoyo.
`Pressable.Expanded` declara el despliegue: `aria-expanded` en la web, el bit de expandido del nodo
de semántica nativa (el "expanded"/"collapsed" de VoiceOver en macOS). Y `null` traza la misma línea
que traza `Selected`: "no controla ningún despliegue" es una respuesta distinta de "controla uno,
ahora cerrado". Las cabeceras del `Accordion`, el campo del `Select` y el disparador del `Menu` lo
declaran todos.

### Los menús y los selects hablan todo su patrón

*Desde **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="AnchorPanelRole" src="src/eQuantic.UI.Primitives" -->

Un `Menu` abierto es un `role="menu"` de filas `menuitem` (los comandos deshabilitados incluidos,
anunciados atenuados en vez de escondidos), con su disparador llevando
`aria-haspopup`/`aria-controls`. Un `Select` abierto es el patrón combobox completo: el CAMPO es el
`role="combobox"`, el panel un `role="listbox"` de filas `option` numeradas que declaran
`aria-selected`. Y en los dos, el resalte de teclado que mueven las flechas, que de otro modo sería
solo pintura, se declara como `aria-activedescendant` en el disparador, así que un lector de pantalla
que sigue al teclado oye cada paso. El foco mismo nunca sale del disparador, que es la disposición
propia del patrón combobox.

Un `Select` se nombra por su `title`, como un `TextInput`: dibujado encima del campo en el rol Label y el color
secundario, un nodo propio si se quiere, y entregado al combobox como su nombre, así que un lector oye el título, el
rol y la opción que el campo muestra, en la web y en Photon por igual. Un lector de pantalla encuentra las palabras del
título donde están, y después el combobox nombrado por ellas. `semanticLabel:` es una cadena que nunca se dibuja, y
nombra el combobox por encima del título. `TitleHidden` (`titleHidden:` en la factory) deja el título fuera del dibujo
para un formulario que dispone sus propias etiquetas, y el build rechaza un título oculto sin `semanticLabel`. Un
título o un `semanticLabel` de solo espacios es ninguno. Un combobox nunca se nombra por su contenido, así que un
`Select` sin ninguno de los dos no tiene nombre: dale un título a cada uno.

Un `Select` agrupa sus opciones: `groups` recibe valores `OptionGroup(label, options)`, dibujados después de las
`options` sin grupo y cada uno bajo su encabezado, que un lector anuncia como un `role="group"` nombrado por la
etiqueta. `selectedIndex`, `onChanged` y las flechas cuentan en el orden de lectura a través de los grupos,
como una sola lista, y nunca se detienen en un encabezado. Un grupo cuya etiqueta está en blanco o que no tiene opciones no se dibuja como grupo: el `Select` no envuelve ninguno ni dibuja encabezado, así que un lector solo encuentra sus opciones. El encabezado es un `Text` con `ExcludeFromSemantics`, que el lector omite (salvo que el párrafo contenga un enlace, que se lee de todos modos), y el nombre del grupo se oye una sola vez, como el del propio grupo.

```csharp
Select(
    selectedIndex: i, onChanged: choose,
    groups:
    [
        new OptionGroup("Open", [.. open.Select(c => c.Name)]),
        new OptionGroup("Next", [.. next.Select(c => c.Name)]),
    ])
```

### Las cadenas incorporadas viven detrás de una sola costura

*Desde **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol="class SdkStrings" src="src/eQuantic.UI.Components" -->

Ningún componente lleva una cadena de cara al usuario escrita a mano: los recursos para descartar, el
placeholder de búsqueda, las etiquetas de la barra de buscar, todos leen `SdkStrings`, la costura
respaldada por resx que la [vía de localización](Localization-es) llena por cultura. El conjunto se
ENCOGIÓ en la preview.29: los viejos anuncios de alternancia ("Checked", "On") se fueron cuando el
estado de una casilla pasó a `aria-checked`, porque la plataforma anuncia el estado en el idioma del
usuario, que ningún resx nuestro podría igualar.

## Valores tipados: un campo para cada tipo de valor

Un valor que tiene un tipo nunca se escribe en una caja de texto libre. El campo dice qué recibe, y
cada destino le da a la persona el teclado, el autocompletado y la lectura que ese tipo necesita.

### Una entrada de texto dice qué tipo de valor recibe

*Desde **0.2.0-preview.70***  <!-- eq:since 0.2.0-preview.70 symbol="enum TextEntryKind" src="src/eQuantic.UI.Primitives" -->

`TextEntry.Kind`, y el `kind:` de `TextInput` y `FormInput`, es un `TextEntryKind`: `Text` (el valor
por defecto), `Email`, `Phone`, `Url`, `Number`, `Decimal`, `SignedNumber` o `SignedDecimal`.

```csharp
TextInput(email, v => SetState(() => email = v), "Correo", kind: TextEntryKind.Email)
new FormInput(form, "phone", "Teléfono", kind: TextEntryKind.Phone)
```

| Tipo | Web | iOS | Android |
|---|---|---|---|
| `Email` | `inputmode="email"`, `autocomplete="email"` | teclado y tipo de contenido `EmailAddress` | `TextVariationEmailAddress` |
| `Phone` | `type="tel"`, `autocomplete="tel"` | `PhonePad`, `TelephoneNumber` | `ClassPhone` |
| `Url` | `inputmode="url"`, `autocomplete="url"` | teclado y tipo de contenido `Url` | `TextVariationUri` |
| `Number` | `inputmode="numeric"` | `NumberPad` | `ClassNumber` |
| `Decimal` | `inputmode="decimal"` | `DecimalPad` | `ClassNumber` con `NumberFlagDecimal` |
| `SignedNumber` | `inputmode="text"` | `NumbersAndPunctuation` | `ClassNumber` con `NumberFlagSigned` |
| `SignedDecimal` | `inputmode="text"` | `NumbersAndPunctuation` | `ClassNumber` con `NumberFlagSigned` y `NumberFlagDecimal` |

Un valor no es prosa: todo tipo salvo `Text` desactiva la ortografía, la autocorrección y las
mayúsculas automáticas. La web nunca usa `type="email"` ni `type="number"`: los dos rechazan la API
de selección con la que el runtime coloca el cursor de un campo con foco automático, y un campo
numérico solo escribe el punto invariante. Un campo oculto conserva el teclado de su tipo (un PIN es
un `Number` que oculta lo que se escribe), y un campo de varias líneas es prosa sea cual sea su tipo.
El autocompletado que un tipo no implica, un nombre o un código postal, es el
[#1762](https://github.com/eQuantic/equantic-ui/issues/1762).

### Un número que puede ser negativo

*Desde **0.2.0-preview.78***  <!-- eq:since 0.2.0-preview.78 symbol="SignedDecimal = 7" src="src/eQuantic.UI.Primitives" -->

Los teclados numérico y decimal de un teléfono no tienen el signo menos, así que un iPhone no escribe
un `Number` ni un `Decimal` por debajo de cero. Un campo cuyo número puede ser negativo, un ajuste, un
saldo, una temperatura, un tipo de interés que bajó de cero, lleva signo: `SignedNumber` para un
número entero y `SignedDecimal` para uno con decimales, el `TextInputType.numberWithOptions(signed: true)`
de Flutter.

```csharp
TextInput(rate, v => SetState(() => rate = v), "Euribor (%)", kind: TextEntryKind.SignedDecimal)
```

iOS abre su teclado de números y puntuación, que tiene los dígitos, el menos y los dos separadores
decimales, como hace el embedder de Flutter, y Android añade el signo a sus dígitos. En la web ningún
`inputmode` abre un teclado numérico con el menos en un iPhone, así que el campo pide el teclado de
texto, cuya página de números tiene el menos y los separadores, en iOS y en Android. `MoneyInput` y
`NumberInput` toman el tipo con signo por sí mismos salvo que su `min` sea cero o más: sin `min`
aceptan un valor negativo, así que un campo que nunca es negativo dice `min: 0` (en 0.2.0-preview.78 un
campo sin `min` mantenía el teclado numérico).

### Un prefijo y un sufijo junto al texto

`TextInput` y `FormInput` reciben un `prefix` y un `suffix`, dibujados dentro de la caja del campo
antes y después del texto, en el color atenuado, como el `InputDecoration.prefixText` y el
`suffixText` de Flutter. Junto a un título se leen donde están, después del título y antes de la entrada. Tras un `semanticLabel`
lo siguen entre paréntesis: un campo nombrado `Peso` por su `semanticLabel`, con el sufijo `g`, se anuncia como
`Peso (g)`.

### Dinero: `MoneyInput` y `Currency`

*Desde **0.2.0-preview.70***  <!-- eq:since 0.2.0-preview.70 symbol="class MoneyInput" src="src/eQuantic.UI.Components" -->

Un importe es un número entero de las unidades menores de la moneda, un `long`: céntimos para el
euro. `MoneyInput` recibe uno y una `Currency`, con su código ISO, su símbolo y sus dígitos menores.
`Currency.Euro`, `UsDollar`, `PoundSterling`, `BrazilianReal`, `SwissFranc` y `Yen` ya están listas,
y `new Currency("SEK", "kr", 2)` crea otra.

```csharp
MoneyInput(priceCents, v => SetState(() => priceCents = v), "Precio", Currency.Euro, min: 0)
```

- Escribe el importe como la cultura de la página escribe un número con los dígitos de la moneda
  (`1.234,50`), y pone el símbolo del lado en que la cultura pone el suyo: `12,50 €` en pt-PT,
  `€ 12.50` en inglés. Lo escrito se queda como se escribió hasta salir del campo, y tomar el foco no
  reescribe nada, así que el cursor queda donde la persona pulsó.
- Abre el teclado decimal cuando su `min` es cero o más (un precio), y un teclado con el menos en
  los demás casos (un ajuste, un saldo), y lee lo que se escribe en la cultura, luego con el otro entre `.` y `,`
  como separador decimal, porque el teclado de un teléfono muestra el separador del dispositivo, que
  no tiene por qué ser el de la página, y luego con los separadores de miles de la cultura. Una
  lectura con más decimales de los que tiene la moneda no cuenta: `1,234` en inglés son mil
  doscientos treinta y cuatro euros, y en pt-PT no es ningún importe.
- Entrega a `OnChanged` el importe en unidades menores en cuanto lo escrito es uno dentro de `min` y
  `max`, y null cuando el campo se vacía. Cualquier otra cosa no se entrega, y el campo dice lo que
  quiere (`Introduzca un importe, como 12,50`, `Introduzca al menos 10,00 €`) con las cadenas del SDK.
  Un `error` de la app se muestra en su lugar.

`Currency.Format(amount)` escribe dinero como lo escribe el `C` de .NET con el símbolo y los dígitos
de la moneda, para un precio mostrado en otra parte de la página, y `ToMajor` y `ToMinor` convierten
entre las dos unidades.

### Un número entero con su unidad: `NumberInput`

*Desde **0.2.0-preview.70***  <!-- eq:since 0.2.0-preview.70 symbol="class NumberInput" src="src/eQuantic.UI.Components" -->

`NumberInput` recibe un `int?` y la unidad a su lado, en el teclado numérico, con `min` y `max`:

```csharp
NumberInput(days, v => SetState(() => days = v), "Plazo", unit: "días", min: 1, max: 30)
```

Donde un `Stepper` avanza un recuento pequeño con dos botones, este recibe el número escrito entero:
250 g es una palabra aquí y cincuenta pulsaciones allí. No lee separador de miles, porque .NET lo lee
dondequiera que esté, y el `2,5` del inglés sería veinticinco.

Salvo que su `min` sea cero o más, acepta un número negativo, una temperatura o una diferencia, y
abre un teclado con el menos en lugar del teclado numérico (`SignedNumber`).

## Un estilo propio, y builders para lo que se repite

*Desde **0.2.0-preview.73***  <!-- eq:since 0.2.0-preview.73 symbol="InputTheme? style" src="src/eQuantic.UI.Components" -->

*Los campos y selectores del catálogo reciben el registro de tema de su familia como `style`, como las listas.*

Cada componente de abajo recibe el parámetro de constructor `style:`, reflejado por la fábrica `UI`. Es el
registro de slot de la familia, puesto sobre el slot del tema con el `Merge` del registro: un miembro que la
instancia define gana, y uno que deja nulo sigue siendo el del tema.

| Registro de la familia | Componentes |
|---|---|
| `InputTheme` | `TextInput`, `FormInput`, `NumberInput`, `MoneyInput`, `SearchField`, `Select`, `FileUpload`, `TimePicker`, `DatePicker`, `DateTimePicker` |
| `SegmentedTheme` | `SegmentedControl`, `Stepper`, `CultureSwitcher` |
| `CalendarTheme` | `Calendar` |

```csharp
TextInput(name, v => SetState(() => name = v), "Nombre", style: new InputTheme { Radius = 2 })
Calendar(day, v => SetState(() => day = v), style: new CalendarTheme { CellSize = 44 })
```

- **Un calendario junto al campo.** `DatePicker` y `DateTimePicker` reciben también `calendarStyle:`, un
  `CalendarTheme` para el panel del calendario que abren. Su `style` es el del campo.
- **Entregado.** `FormInput`, `NumberInput` y `MoneyInput` entregan su `style` al `TextInput` que dibujan.
  `DateTimePicker` entrega `style` a los campos de fecha y de hora y `calendarStyle` al calendario del campo de fecha. `CultureSwitcher` compone un
  `SegmentedControl` o un menú y entrega su `style` a sus segmentos.
- **Opciones y segmentos propios.** `Select` recibe `optionBuilder` y `SegmentedControl` recibe `segmentBuilder`,
  cada uno un `Func<int, VisualNode>`. En un `Select` el índice es el índice plano a través de los grupos. Lo que
  el builder devuelve se dibuja dentro del chrome de la propia parte, y el texto de la opción o del segmento sigue
  siendo su nombre accesible.

```csharp
Select(options: Names, selectedIndex: chosen, onChanged: i => SetState(() => chosen = i),
    optionBuilder: i => Text(Names[i]))
SegmentedControl(Modes, mode, i => SetState(() => mode = i), segmentBuilder: i => Text(Modes[i]))
```

## Un estilo propio, y builders para la navegación

*Desde **0.2.0-preview.74***  <!-- eq:since 0.2.0-preview.74 symbol="NavigationTheme? style" src="src/eQuantic.UI.Components" -->

*La familia de navegación recibe su registro de tema como `style`, y builders para lo que repite.*

`Tabs`, `AppBar`, `BottomNavigation`, `NavigationRail`, `Breadcrumb`, `Pagination` y `PageIndicator` reciben cada
uno el parámetro de constructor `style:`, reflejado por la fábrica `UI`. Es un `NavigationTheme`, puesto sobre el
del tema con el `Merge` del registro: un miembro que la instancia define gana, y uno que deja nulo sigue siendo el
del tema. Un solo registro da estilo a toda la familia. `Pagination` entrega el slot combinado a las celdas de
página y a los puntos suspensivos que dibuja; sus pasos Anterior y Siguiente son `Button`s y conservan el
registro del propio botón.

- **Builders.** Lo que la familia repite lo dibuja un `Func<int, VisualNode>` sobre el índice de la parte: `Tabs`
  recibe `tabBuilder` (el índice en `labels`), `BottomNavigation` y `NavigationRail` reciben
  `destinationBuilder` (el índice en `items`, dibujado bajo la píldora que guarda el glifo, la insignia y la
  selección) y `Breadcrumb` recibe `crumbBuilder` (el índice en `crumbs`). El componente conserva su chrome (el
  indicador de la pestaña, la píldora del destino, los separadores y los enlaces) y entrega al contenido su
  color y su tipo, de modo que un builder que responde `Text(labels[i])` dibuja como la pestaña. El texto de la
  parte sigue siendo su nombre accesible, así que un elemento solo de icono se nombra con el `label` del icono.
  `AppBar`, `Pagination` y `PageIndicator` no repiten nada tuyo y no reciben builder.
- **Tres fábricas nuevas.** `Breadcrumb`, `Pagination` y `PageIndicator` solo se alcanzaban con `new`; cada uno
  tiene ahora la fábrica `UI` que refleja su constructor. En un archivo que importa la superficie declarativa
  ocultan el nombre de sus tipos, así que escribe sus estáticos por el espacio de nombres
  (`eQuantic.UI.Components.Pagination.Window`).

```csharp
Tabs(sections, chosen, i => SetState(() => chosen = i), style: new NavigationTheme { TabHeight = 56 })
Tabs(sections, chosen, i => SetState(() => chosen = i), tabBuilder: i => Text(sections[i]))
NavigationRail(destinations, page, Go, style: new NavigationTheme { RailBorderWidth = 0 },
    destinationBuilder: i => Text(destinations[i].Label, TypeRole.Label))
Breadcrumb(path, crumbBuilder: i => i == 0 ? Icon(Icons.Person, label: "Cuenta") : Text(path[i].Label))
```

## La navegación recibe tu propio contenido

*Desde **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="VisualNode? SelectedIcon" src="src/eQuantic.UI.Components" -->

El título, el slot `leading` y las acciones de un `AppBar` son nodos, como los recibe el
`AppBar(leading:, title:, actions:)` de Flutter: un texto, una fila con un glifo y una palabra, un logo, un avatar o un
botón. Un string es un nodo, así que `AppBar("Inbox")` sigue compilando, y `AppBar(Text("Inbox"))` dice lo mismo. La
barra conserva su chrome y le entrega al título su color, su tipo y una sola línea, y a todo lo que dibuja su tinta y
el tamaño del icono, así que un nodo que pasas se dibuja como lo hacía el string. Las acciones son nodos cualesquiera y
la barra no limita nada: la guía de Material de tres, luego un menú de desborde, queda en el comentario de
documentación como guía, y el constructor ya no lanza con la cuarta.

El título sigue siendo el encabezado de nivel 1 de la pantalla, contenga lo que contenga: la barra lo envuelve en
`MergeSemantics(title, headingLevel: 1)`, así que quien lee oye un encabezado nombrado por lo que dice el título, y
ningún texto suyo es un encabezado por su cuenta. Un `NavItem` es `NavItem(VisualNode Icon, string Label, VisualNode? SelectedIcon = null)`:
sus iconos son nodos, así que el glifo de un paquete, un avatar o una imagen caben en un destino. `BottomNavigation` y
`NavigationRail` dibujan el nodo dentro de la píldora y le entregan el tinte y el tamaño de icono que daban al glifo.
Nada convierte un valor de `Icons` en nodo: escribe `Icon(Icons.Mail)`. `NavigationRail` recibe `leading` en el
constructor, después de `destinationBuilder`.

```csharp
AppBar(Text("Inbox"), actions: [
    IconButton(Icon(Icons.Search), "Search", onPressed: Search),
    Avatar("JD", name: "Jane Doe")])
AppBar(Row(gap: Space.S2, children: [Icon(Icons.Mail), Text("Inbox")]))   // one level-1 heading, named "Inbox"
new NavItem(Icon(Icons.Heart), "Saved", SelectedIcon: Icon(Icons.HeartFilled))
NavigationRail(items, page, Go, leading: Avatar("JD"))
```

## Un estilo propio para listas, cards y tablas

*Desde **0.2.0-preview.76***  <!-- eq:since 0.2.0-preview.76 symbol="TableTheme? style" src="src/eQuantic.UI.Components" -->

*Las listas, el card y las tablas reciben el registro de tema de su familia como `style`, y una tabla recibe
builders para sus encabezados y sus celdas.*

| Registro de la familia | Componentes |
|---|---|
| `ListTheme` | `ListItem`, `List`, `ListDetail`, `Divider`, `Accordion`, `SwipeableRow` |
| `CardTheme` | `Card` |
| `TableTheme` | `Table`, `DataTable` |

Cada uno recibe un parámetro de constructor `style:`, puesto sobre el slot del tema con el `Merge` del registro: un
miembro que la instancia define gana, y uno que deja nulo sigue siendo el del tema. Las factories `UI` de `Card`,
`Divider`, `ListItem` y `ListDetail` lo reflejan, y los demás se escriben con `new`.

- **El estilo de una lista llega a sus filas.** Una `List` guarda filas que usted construyó, y un `ListDetail`
  paneles que usted construyó, así que cada uno pone su estilo sobre el slot de lista del tema para todo lo que
  contiene, mediante un `Theme` para el subárbol: una fila que no nombra estilo recibe el de la lista, y el `style`
  propio de una fila sigue ganando. Un `Accordion` pasa su estilo a los divisores entre sus secciones.
- **Encabezados y celdas propios.** `Table` recibe `headerBuilder`, un `Func<int, VisualNode>` sobre el índice de
  una columna, y `cellBuilder`, un `Func<int, int, VisualNode>` sobre el de una fila y el de una columna, y
  `DataTable` recibe `headerBuilder`. La tabla conserva la cuadrícula, el relleno y el hover, y en una tabla de
  datos la pulsación que ordena con su chevron, el mover de la columna y su asa para redimensionar. El nombre de una
  columna sigue siendo el nombre con que se lee su pulsación de ordenar ("Sort by Amount"), y un contenido que no
  nombra color recibe el del encabezado, el de ordenado para la columna ordenada. Las mayúsculas en que una tabla
  de datos escribe sus encabezados son las del nombre de la columna: el contenido de un builder se dibuja como usted
  lo escribió.
- **`TableView`** construye solo las celdas a la vista, cada una de su builder de celdas, y no tiene aspecto propio
  que estilizar.

```csharp
ListItem("Inbox", "3 new", style: new ListTheme { ItemHeight = 60 })
new List(rows, style: new ListTheme { DividerColor = brand })
Card(body, CardKind.Outlined, style: new CardTheme { BorderWidth = 2 })
new Table(columns, cells, cellBuilder: (r, c) => c == 1 ? Icon(Icons.Check) : Text(cells[r][c]))
new DataTable(columns, rows, headerBuilder: i => Row(gap: 4, children: [Icon(Icons.Info), Text(columns[i].Header)]))
```

## ListView: la lista con reciclado

Una lista que solo CONSTRUYE las filas que puedes ver: dale un recuento, una extensión fija por
elemento y un constructor por índice, y materializa la ventana visible más un margen de overscan. El
resto de la lista son dos espaciadores, así que el layout (y la barra de scroll) ven la altura real
del contenido mientras diez mil filas cuestan lo que cuesta una pantalla. Write-once: el mismo C#
corre en Photon y en la web.

```csharp
new ListView(count: 10_000, itemExtent: 44, itemBuilder: i => RowFor(i))
{
    Width = SizeValue.Fill,
    Height = SizeValue.Fill,   // la lista es una VENTANA, dale una
}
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
- `SliverContext(Theme)` se entrega junto a las constraints a todo `Layout` y `Build`, el mismo para todos los slivers de la vista: el tema en el que la vista construye, del que la extensión de un sliver puede depender, como la altura de la toolbar de una barra es la del tema. Un sliver que contiene otros llama a los suyos con el contexto que recibió.
- `SliverGeometry(ScrollExtent, PaintExtent, FirstBuilt, LastBuilt, MaxScrollObstructionExtent, Inner)` es lo que el sliver responde. `MaxScrollObstructionExtent` es cuánto del inicio del viewport mantiene cubierto el sliver por mucho que la vista se desplace (una cabecera fijada responde su `minExtent`), y la vista lo suma al `Overlap` de los slivers siguientes. `Inner` son las geometrías de los slivers que un grupo colocó. Los tres últimos tienen valor por defecto, así que un sliver que no tiene ninguno no dice nada.

La vista solo construye de nuevo cuando el rango construido de un sliver se mueve, también el de uno dentro de un grupo.

`ListView` es un `CustomScrollView` de un solo `SliverList`. Se usa exactamente como antes.

La diferencia con Flutter: el protocolo corre en la pasada de build de la vista de desplazamiento, a partir del desplazamiento y del viewport que informa el frame realizado, no en el layout. Una lista cuyos elementos se miden solos no está soportada. Las cuadrículas y las cajas vienen después.


## SliverPersistentHeader, SliverMainAxisGroup y SliverAppBar: cabeceras que se fijan y se contraen

*Desde **0.2.0-preview.81***  <!-- eq:since 0.2.0-preview.81 symbol="class SliverAppBar" src="src/eQuantic.UI.Components" -->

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

**`SliverAppBar(title, leading, actions, flexibleSpace, expandedHeight, pinned, style)`** es una barra de app que se contrae. Ocupa `expandedHeight`, o la altura de su toolbar cuando esta es mayor, y se contrae hasta la toolbar. La toolbar, el espacio `leading` y las acciones, se queda arriba de la vista mientras la barra se contrae, y se va con el final de la barra cuando esta no está fijada. La altura de la toolbar, el relleno de la barra, su elevación una vez contraída y el aspecto del título vienen del slot de navegación del tema, como los de un `AppBar`, con `style` encima. Fijada, la barra se queda una vez contraída; sin fijar, se desplaza fuera.

La barra tiene UN título, `title`, y es el único encabezado de nivel 1 de la pantalla en cada fase de la contracción. Con un espacio flexible, se dibuja en el inicio inferior de la barra expandida, a `expandedTitleScale` veces su tamaño, y se encoge hacia la toolbar a medida que la barra se contrae. Sin uno, se queda en la toolbar. La toolbar es una cabecera fijada anidada en la de la barra, así que se queda arriba por layout y no por un aspecto: sus botones están donde se dibujan, para un puntero y para un lector de pantalla por igual.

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

El sliver propio de una app recibe el `SliverContext` de la vista junto a sus constraints, y lo pasa a los slivers que contiene:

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

El `AppBar` que no es un sliver ya no recibe `Scrolled`: sigue a la cabecera en la que está ([Upgrading](Upgrading#to-020-preview81)).

## ContextTarget y ContextMenu: un menú pedido en cualquier lugar

*Desde **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="class ContextTarget" src="src/eQuantic.UI.Primitives" -->

Un `ContextTarget` envuelve cualquier nodo, una fila, una tarjeta, un párrafo o un gráfico, y oye a la persona
pedir su menú: un clic derecho (un Control-clic en un Mac), un dedo quieto medio segundo, o la tecla de menú o
Shift+F10 con el foco dentro. `onRequested` recibe un `ContextRequest` cuyo `At` es donde pidió el puntero, en la
caja del propio objetivo, o null cuando fue el teclado. Los objetivos se anidan, y solo responde el más interno;
uno deshabilitado no responde nada, y un campo de texto dentro de un objetivo conserva su propio menú. En la web
el menú del propio navegador queda fuera solo donde responde un objetivo.

`ContextMenu` es la composición lista: el panel, las teclas y la elección del `Menu`, abierto donde pidió el
puntero o bajo el hijo cuando fue el teclado.

```csharp
ContextMenu(
    FileCard(file),
    [new MenuItem("Rename"), new MenuItem("Delete") { Destructive = true }],
    index => Run(file, index))
```

Para otro aspecto, componga los bloques de los que está hecho: un `ContextTarget` bajo un `Anchored` cuyo `At` es
el punto de la petición abre cualquier panel allí.

En un compuesto que mantiene el foco en su única parada y nombra su elemento activo (un árbol, una cuadrícula), la
tecla de menú y Shift+F10 llegan al objetivo que rodea ese elemento: un `ContextTarget` por fila da a cada fila de un
árbol su propio menú.

Alcance: la acción "mostrar menú" de un lector de pantalla aún no se ofrece, y un panel no se voltea en el borde de
la ventana.

## Listener: el puntero en bruto sobre cualquier subárbol

*Desde **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="class Listener" src="src/eQuantic.UI.Primitives" -->

Un `Listener` envuelve cualquier nodo y oye el puntero sobre él, en sus propias coordenadas: `onPointerDown`,
`onPointerMove`, `onPointerUp`, `onPointerCancel`, `onPointerHover` (un ratón o un lápiz sin nada pulsado, nunca un
dedo) y `onPointerScroll` (una rueda o un trackpad). Cada uno recibe un `PointerEvent` con la `Position` en la caja
del listener, el `Kind` de dispositivo, los `Buttons` pulsados (`PointerButtons`, las constantes de Flutter), los
`Modifiers`, qué `Pointer` es y el `ScrollDelta` de un desplazamiento. Una pulsación se sigue hasta que se suelta o
se cancela, vaya a donde vaya, así que un arrastre que sale de la caja se sigue oyendo. Un listener solo escucha:
un botón dentro de él sigue pulsándose y una vista desplazable sigue desplazándose.

`behavior` dice dónde oye, como el `HitTestBehavior` de Flutter. `DeferToChild`, el valor por defecto, oye solo
donde su hijo dibuja o responde (un texto, un icono, una imagen, una caja con relleno, borde o sombra, un control,
un campo), así que el hueco entre los elementos de una columna no es suyo. `Opaque` oye en cualquier punto de su
caja y oculta los listeners que tiene detrás. `Translucent` oye en cualquier punto de su caja y deja que los
listeners de detrás también oigan. Un hueco que redimensiona un panel es una caja vacía, así que es opaco:

```csharp
Listener(
    Box(new BoxStyle { Width = Space.S4, Height = 440, Cursor = PointerCursor.ColResize }),
    onPointerDown: e => _grabbedAt = e.Position.X,
    onPointerMove: e => SetState(() => _treeWidth += e.Position.X - _grabbedAt),
    behavior: HitTestBehavior.Opaque)
```

Alcance: Photon informa de un puntero, como sus shells entregan uno, y de un clic secundario como su bajada y su
subida a la vez. Un comportamiento decide qué listeners oyen, nunca quién se queda con una pulsación: un listener
opaco oculta los listeners de detrás, no un botón.

## RawGestureDetector: un gesto propio de la app

*Desde **0.2.0-preview.73***  <!-- eq:since 0.2.0-preview.73 symbol="class RawGestureDetector" src="src/eQuantic.UI.Primitives" -->

Un gesto que el catálogo no trae es una clase que la app escribe en C#, derivada de `GestureRecognizer`, con el
protocolo y los nombres de Flutter. `IsPointerAllowed` dice qué punteros quiere. `AddAllowedPointer` empieza a
seguir uno, y puede llamar a `StartDeadline`. `HandleEvent` oye cada movimiento, cada levantamiento y cada
cancelación, en la caja del detector. `Resolve(GestureDisposition.Accepted)` pide el puntero y `Rejected` lo suelta,
y `DidExceedDeadline`, `AcceptGesture` y `RejectGesture` dicen lo que pasó. Cada `PointerEvent` lleva su `TimeMs`,
así que un reconocedor puede medir una velocidad.

Un `RawGestureDetector` envuelve cualquier nodo y aloja reconocedores a través de sus fábricas:

```csharp
RawGestureDetector(card, [
    new GestureRecognizerFactoryWithHandlers<HoldThenDrag>(() => new(), drag =>
    {
        drag.OnHeld = () => SetState(() => _lifted = true);
        drag.OnMoved = offset => SetState(() => _carried = offset.X);
    }),
])
```

El reconocedor sobrevive a una reconstrucción: `create` se ejecuta una vez para el lugar del detector, e
`initialize` le entrega los callbacks de cada build. Una fábrica de otro tipo en el mismo lugar crea uno nuevo, como
hace el `canUpdate` de Flutter.

Todo reconocedor bajo un puntero compite por él en una sola arena con los gestos propios del SDK: la pulsación de un
botón, un arrastre, la recogida de una lista ordenable, una pulsación larga de menú, el desplazamiento de un área de
desplazamiento o de una tabla. Cada uno conserva su regla de cuándo actúa (una pulsación solo gana al levantar, un
arrastre una vez que pasa su holgura), y gana el primero que pide. Al levantar sin nada decidido gana el más
interno, así que un toque en un botón dentro de un detector todavía lo pulsa. Una pantalla sin detector se comporta
como siempre.

En Photon la arena es la de Flutter entera: el desplazamiento de un área de desplazamiento espera, así que una
pulsación larga que aceptó impide que la lista se mueva. En el navegador el desplazamiento es del navegador: se
desplaza por su propia holgura y cancela el puntero, que entonces pierden todos los miembros. Un reconocedor solo le
quita el puntero aceptando antes de que se desplace, como siempre puede una pulsación larga, ya que el dedo está
quieto. Una vez que un reconocedor ganó, la página no se desplaza, no selecciona texto ni abre su menú bajo el
arrastre, y una pulsación que perdió no pulsa nada.

Alcance: un puntero a la vez. Una arena no se mantiene abierta después del levantamiento, así que aún no hay doble
toque. Un campo de texto, un editor de código y una hoja de cálculo toman la pulsación en el acto y no son miembros.

La pantalla `/gestures` del dashboard lo muestra: tarjetas en una lista desplazable que una pulsación larga levanta y
un arrastre lleva hacia un lado.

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
`Role = NavigableRole.Tree`, cuyas filas contienen `Pressable`s con `Role = PressableRole.TreeItem` y un
`TreePlace` (`Level`, `PositionInSet` y `SizeOfSet`, todos desde uno, los nombres del propio .NET), y
`Navigable.OnTextSearch` para la búsqueda al escribir. Una tecla escrita en un campo dentro de un `Navigable` es
del campo, y `Navigable.FocusVersion` devuelve el teclado al compuesto cuando ese campo se cierra.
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

*Desde **0.2.0-preview.81***  <!-- eq:since 0.2.0-preview.81 symbol="interface ISheetCalculator" src="src/eQuantic.UI.Sheet" -->

Hasta esta versión cada celda era una cadena. Ahora una celda guarda lo que se escribió (la barra de fórmulas lo sigue
mostrando) y, a su lado, el valor que eso significa: un número, un texto, un booleano, una fecha o un error. El valor se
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

### Copiar una fórmula

*Desde **0.2.0-preview.81***  <!-- eq:since 0.2.0-preview.81 symbol="public bool MoveRange" src="src/eQuantic.UI.Sheet" -->

Una copia pone en el portapapeles lo que muestran las celdas copiadas: una celda con `=A1` y A1 en 7 pone `7`, y una hoja
sin calculadora copia exactamente lo que siempre copió. La hoja también recuerda lo que copió, así que un pegado dentro de
ella escribe las fórmulas con las referencias relativas movidas y las ancladas mantenidas (`#REF!` fuera de la
cuadrícula), mientras que el texto pegado desde otra aplicación se escribe tal como se tecleó. Véase [Formulas](Formulas-es).

---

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
  (1024 dp). Una columna cuyo ancho decide el layout (`Flex`, `Auto`) no tiene asa y ocupa lo que dejan las demás.
  Un lector de pantalla oye el asa como un separador con su ancho, en la web y en Photon.

Alcance: en Photon un encabezado que no ordena solo se mueve con un puntero, ya que no tiene control propio
([#1599](https://github.com/eQuantic/equantic-ui/issues/1599)).

## Una insignia en la esquina, y el contrato que `Positioned` es

`Positioned` es un contrato con el PADRE: como un peso de flex, no significa nada en ningún otro
sitio. Tiene que ser hijo de un `Stack`, y hasta la 0.2.0-preview.18 eso quería decir hijo *directo*:
un componente cuyo `Build` devolvía uno no era reconocido, degradaba a su hijo y se unía al flujo. Un
botón de esquina se renderizaba encima de la losa a la que pertenecía, pegado al borde izquierdo, en
los dos destinos y en silencio.

Los dos realizadores resuelven ahora a través del componente, así que esto funciona:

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

## Saber cuándo algo está en pantalla

*Desde **0.2.0-preview.20***  <!-- eq:since 0.2.0-preview.20 symbol="class InView" src="src/eQuantic.UI.Primitives" -->

```csharp
InView(Heading(section.Title), visible => SetState(() => _active = visible ? section.Id : _active))
```

La pregunta que una tabla de contenidos hace de verdad es *qué encabezado está mirando quien lee*, y
la única manera de responderla era la posición de scroll de la página, que vive en un `ScrollView`,
así que el artículo tenía que envolverse en uno. Eso cambia el modelo de scroll de toda la página: la
cabecera fija deja de fijarse a la ventana, la restauración de scroll propia del navegador deja de
funcionar, y la barra de direcciones deja de esconderse en un teléfono.

Un desplazamiento crudo tampoco habría ayudado mucho. Es un número en las coordenadas de la página, y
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

Dos cosas tenían que ser verdad en la web antes de que nada de esto reportara algo, y las dos eran
falsas cuando se entregó (corregido en la **0.2.0-preview.21**):

- **El marcador va en el HIJO**, nunca en el envoltorio transparente al layout. `display: contents`
  no genera ninguna caja, así que un observer apuntado al envoltorio vigila un rectángulo de 0×0 en
  el origen. Reporta con fidelidad, sobre un lugar donde el encabezado nunca está.
- **Los observers se adjuntan después de que la pasada se haya ESCRITO.** Una pasada produce un
  árbol; el gestor de render lo escribe una vez que la pasada vuelve. Confirmar dentro de la pasada
  buscaba elementos que todavía no existían, no encontraba ninguno y limpiaba las declaraciones, así
  que una página recién hidratada llevaba cada nodo marcado sin observer, y solo un re-render
  posterior los adjuntaba. En una página donde nada más cambia nunca, eso es nunca.

## Dónde deja un enlace a quien lee

*Desde **0.2.0-preview.23***  <!-- eq:since 0.2.0-preview.23 symbol="bool KeepsPosition" src="src/eQuantic.UI.Primitives" -->

```csharp
new Link("/docs/Storage", Text("Storage")) { KeepsPosition = true }
```

Una navegación empieza la página nueva en su parte de arriba, lo que está bien para un enlace que te
lleva a otro sitio y mal para uno que cambia un panel al lado de una lista por la que ibas a mitad de
camino. Una barra lateral de documentación es el caso que le da nombre: el shell se preserva y solo
se parchean un par de cientos de nodos, y entonces todo salta arriba, lo que se lee, para la persona
que lo está mirando, exactamente como si la página se hubiera recargado.

El chrome que conserva su PROPIO scroll nunca tuvo el problema y no necesita esto. Es para los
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
algo que un árbol declara. Así que una galería de documentación, una revisión de diseño y una suite
de regresión visual solo podían mostrar el estado de reposo de un control, y los tres estados que
quien lee más quiere comparar eran los tres que ninguna página podía dibujar.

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

*Desde **0.2.0-preview.67***  <!-- eq:since 0.2.0-preview.67 symbol="Payment = 16" src="src/eQuantic.UI.Primitives" -->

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
{ "EQuantic": { "FrameHost": { "AllowedOrigins": [ "https://backoffice.example.com" ] } } }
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

## Ver también

- [Componentes write-once](WriteOnceComponents-es): la arquitectura compartida sobre la que van estos componentes
- [Design System](DesignSystem-es): tokens, densidad, theming, el motor de estilos atómico
- [Editor de código](CodeEditor-es): el modelo del editor, `CodeBlock` y `CodeEditor`
- [Integración con el servidor](ServerIntegration-es): SSR, SEO y configuración del servidor
