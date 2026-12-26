# Interacción y accesibilidad

> 🌐 Esta página en: [English](Interaction) · [Português](Interaction-pt-BR) · **Español** · [Français](Interaction-fr) · [Deutsch](Interaction-de)

Cómo se comporta cada componente con el teclado, el puntero y un lector de pantalla: el contrato que
cumple cada uno, el contenido que recibe en lugar de una cadena, y el puntero en bruto y los gestos
para un componente propio de la app. El catálogo de componentes está en
[Componentes](Components-es).

## El contrato de interacción

El contrato de interacción del design system lo implementan los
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
cadena, o una fila con un icono, una insignia o un componente de la propia app. Un texto que no indica su propio
aspecto se dibuja como la etiqueta del control, y un `Icon` al tamaño de los iconos del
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
`actionTitle` que muestra su acción revelada. Una string también funciona, y un texto que no nombra aspecto propio se
dibuja como el título de la fila, su leyenda, el encabezado de la sección o las palabras de la acción.

```csharp
ListItem(Row(gap: Space.S1, children: [Text("Inbox"), Badge(3)]), "3 new", onPressed: Open)
new AccordionItem(Row(gap: Space.S2, children: [Icon(Icons.Info), Text("Shipping")])) { Content = details }
new SwipeableRow(row, actionTitle: "Archive", Icon(Icons.Check), onAction: Archive)
```

Una fila que se pulsa, el encabezado de una sección y una acción revelada se nombran por las palabras de su contenido,
en la web y en Photon. Una fila se lee por su título y su subtítulo juntos, como el `ListTile` de Flutter los une.

### Un diálogo, un aviso, un tooltip o un avatar muestra el contenido de la propia app

*Desde **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="public VisualNode Message" src="src/eQuantic.UI.Components" -->

Lo que estos componentes muestran es un nodo, una fila con un icono, una cifra en negrita o un componente de la propia
app, y una string también funciona. Un `Dialog` recibe `title`, `content` y `actions`, una `DialogAction` su `Child`,
un `Toast` su `content` y su `action`, un `Banner` su `title` y su `content`, un `Tooltip` su `message`, un
`EmptyState` su `icon`, `title` y `content`, y un `Avatar` su `child`. Cada texto que no nombra aspecto propio se dibuja
con el aspecto que el componente le da, y un nodo que nombra su propio aspecto lo conserva.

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

### El icono de un botón, de un campo o de una acción es un nodo de la propia app

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="public VisualNode? SelectedIcon" src="src/eQuantic.UI.Components" -->

El `leading` de un `Button`, el `icon` y el `selectedIcon` de un `IconButton`, el `leading` de un `TextInput` y de un
`FormInput`, el `icon` de un `CultureSwitcher` y el `actionIcon` de un `SwipeableRow` reciben cada uno un nodo:
`Icon(Icons.Plus)`, un icono de un paquete o un componente de la propia app. Un `Icon` que no nombra tamaño ni color se
dibuja al tamaño y en el color que el control daba a su glifo, y uno que nombra los suyos los conserva.

```csharp
Button("New invoice", onPressed: Create, leading: Icon(Icons.Plus))
IconButton(Icon(Icons.Heart), "Favourite", onPressed: Toggle, selectedIcon: Icon(Icons.HeartFilled))
TextInput(phone, onChanged, "Phone", leading: Row(gap: 4, children: [Text("+55")]))
new SwipeableRow(row, actionTitle: "Archive", Icon(Icons.Check), onAction: Archive)
```

Un botón de icono se nombra por su `label`, un campo por su título, y un botón y una acción por sus palabras, sea cual
sea el icono. Un botón que carga muestra su spinner en lugar del nodo delantero.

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

#### Su nombre, y lo que recibe el foco primero

*Desde **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="data-eq-initial-focus" src="src/eQuantic.UI.Web" -->

La capa también declara su NOMBRE (`Overlay.Label`, ya que el `Dialog` pasa su título como
`aria-label`), una confirmación destructiva es un `role="alertdialog"` anunciado de forma asertiva
(`Overlay.Alert`), y el foco inicial prefiere la acción SEGURA: el `Dialog` marca su botón Ghost
(`Button.InitialFocus`), así que un Enter pulsado por reflejo cancela en lugar de destruir.

#### Una capa empieza donde dice `Focus`

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="public FocusMove? EnterLayer" src="src/eQuantic.UI.Primitives" -->

Una capa empieza en el primer control de su interior que pide el foco con `Focus(autofocus: true)`, alrededor de un control de cualquier tipo: un `Pressable`, un `Link`, un campo, un componente propio. Sin ninguno, empieza en su primer control, y sin controles, en la propia capa. `Button.InitialFocus` y `Pressable.InitialFocus` ya no existen, y el `Dialog` envuelve su botón Ghost en el mismo `Focus` que escribe una app. Un campo de texto con su propio `autofocus: true` conserva el teclado que toma, así que un diálogo con un campo donde escribir empieza en el campo, no en el botón Ghost.

```csharp
public class RenameDialog(string name, Action<string> renamed, Action close) : StatelessComponent
{
    public override VisualNode Build(ComponentContext context) =>
        Overlay(label: "Rename the file", child: Column(gap: Space.S3, children:
        [
            Button("Close", Variant.Ghost, onPressed: close),
            Focus(autofocus: true, child: Button("Rename", onPressed: () => renamed(name))),
        ]));
}
```

La petición de la propia app va primero. `RequestFocus()` en un nodo de la capa, llamado en el handler que la abre, dice dónde empieza. Llamado en un nodo de la página en el handler que la cierra, dice adónde va el foco en lugar de volver a quien la abrió. Una petición que no encuentra dónde posarse no cambia nada.

Una capa que ocupa el lugar de otra, el paso siguiente de un asistente, devuelve el foco a quien abrió la primera, y una capa abierta de nuevo empieza desde el principio, no donde se dejó. Las mismas reglas, escritas una vez en `FocusManager`, corren en la web y en Photon.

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

De dos atajos del mismo acorde donde uno envuelve al otro, responde el de dentro, en la web y en
Photon, igual que los atajos más cercanos al foco responden primero en Flutter: en un diálogo, el
Escape de la barra de buscar cierra la barra, y el siguiente Escape cierra el diálogo.

Un atajo de Escape espera al editor de código o a la hoja de cálculo en que está el teclado, en la web
y en Photon, mientras tenga algo propio que cerrar: una lista de autocompletado, una tarjeta, un
snippet que se recorre, un segundo cursor, una celda en edición. En un diálogo, el Escape cierra la
lista o cancela la edición y el diálogo sigue abierto; el siguiente Escape cierra el diálogo. Cualquier
otro atajo sigue respondiendo antes que el editor, así que el ⌘K de una paleta es de la app también
dentro de él, y el atrás de Android cierra el diálogo tenga lo que tenga el editor.

#### Un acorde que no siempre está vivo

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

#### `focusScoped` y `enabled` con la fábrica

*Desde **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="bool focusScoped = false" src="src/eQuantic.UI.Components" -->

La fábrica `Shortcut` recibe los dos, `focusScoped:` y `enabled:`, como su constructor, así que una pantalla
los pasa como argumentos y nunca los fija en un inicializador.

#### Un acorde que es uno en un Mac y otro en todo lo demás

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="KeyboardConvention? convention = null" src="src/eQuantic.UI.Primitives" -->

Un comando cuyo acorde es uno en un Mac y otro en todo lo demás son dos atajos, cada uno con su tradición en
`convention:`. En un host de la otra, el acorde no liga nada y la tecla sigue hacia lo que sea que la tomaría, así
que Alt+C, un acorde en Windows, nunca toma la ç que un Mac escribe con él:

```csharp
Shortcut(
    Shortcut(form, new KeyChord("f", KeyModifiers.Alt | KeyModifiers.Command), Replace, convention: KeyboardConvention.Apple),
    new KeyChord("h", KeyModifiers.Command), Replace, convention: KeyboardConvention.Standard)
```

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

En Photon el error también es el estado del campo: AppKit lo lee como `AXInvalid`, que es lo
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
su campo cerrado muestra antes de una elección, y dibuja la palabra localizada del SDK cuando no tiene ninguno.
Un `FileUpload` recibe `title:` y `hint:` como nodos. Un `Select` recibe `title:`, `semanticLabel:` y `titleHidden:` como los campos.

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

`TimePicker` recibe `title:`, dibujado encima del selector como el título de un campo, y `semanticLabel:`, que nunca se
dibuja. `DateTimePicker` recibe `dateTitle:` y `timeTitle:`, dibujados encima de cada mitad, y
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
cuadrícula, encabeza su primera columna y acota las teclas Home y End. Si se omite, es el día de la cultura.

### En un teléfono, el calendario de un selector de fecha sube en una sheet

*Desde **0.2.0-preview.75***  <!-- eq:since 0.2.0-preview.75 symbol="SheetOpener" src="src/eQuantic.UI.Components" -->

En una ventana más estrecha que 600 dp, la de un teléfono, un `DatePicker` abre su calendario en un `BottomSheet` que sube
desde el borde inferior, donde llega el pulgar. Desde una ventana mediana hacia arriba se abre en el panel anclado bajo el
campo. El SDK decide por la clase de tamaño de la ventana, en la web y en Photon, y la aplicación no escribe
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
`AXCheckBox`, así que VoiceOver anuncia el estado **en el idioma del usuario**, y el SDK no lleva
cadenas "Checked"/"On" propias.

### Un slider dice lo que tiene

*Desde **0.2.0-preview.55***  <!-- eq:since 0.2.0-preview.55 symbol="record struct AdjustableValue" src="src/eQuantic.UI.Primitives" -->

Un `Slider` declara su VALOR, no solo su nombre: `aria-valuenow`, `aria-valuemin` y `aria-valuemax`
en la web, y el valor del nodo semántico en Photon, así que VoiceOver y TalkBack anuncian la misma
cadena. ARIA exige que `role="slider"` lleve `aria-valuenow`. Cuando el número no es lo que diría
una persona, `valueText` lo dice en palabras, y un lector anuncia esas palabras EN LUGAR del número:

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

Un título que no dice nada no es un encabezado en ningún destino: uno vacío, uno de espacios o uno hecho solo de
controles, como un selector de cuenta. Ponga un título así en un `Group` con un `Label`, y la etiqueta es el encabezado,
con los controles como paradas después de él. Un texto con un enlace dentro nombra el encabezado con todas sus palabras,
y el enlace sigue siendo una parada después de él.
*Desde 0.3.0-preview.3*.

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

#### Un título que nombra solo su contenedor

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
admite ninguno no lo lee nadie. En Photon su parada es una imagen en los límites de la parte. No envuelva ningún
control con ella: un control dentro seguiría recibiendo una pulsación y un Tab sin que
ningún lector pudiera decirle a nadie que está ahí. Dentro de un `MergeSemantics`, la parte es una de las palabras que
el merge une.

#### Entre las palabras que nombran

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="? a part its author named gives that name among the words that name, a rule rather than a symbol" -->

Un control sin `Label` propio se nombra por lo que contiene, y un `LabelPart` y un `DescriptionPart` nombran y describen
por las palabras que contienen. Entre esas palabras, una parte que su autor nombró da ese nombre y nada de lo que
contiene, en la web y en Photon por igual, como un navegador toma el `aria-label` de un hijo o el `alt` de una imagen:
un `Semantics` con etiqueta, y un `Icon`, una `Image`, un `Vector` o un `Drawing` con una. Un botón que contiene
`Icon(Icons.Close, label: "Close")` es "Close", y un diálogo cuyo `LabelPart` contiene `Semantics(Text("x"), "Rename")`
es "Rename". Lo que un lector omite, dentro de un `ExcludeSemantics`, no da nada.

### Una navegación dice DÓNDE ESTÁS

*Desde **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="class DestinationSemanticsTests" src="tests/eQuantic.UI.Web.Tests" -->

Dibujado como una píldora y un tinte, el destino activo es absolutamente nada para un lector de
pantalla: una barra anunciaría sus tres destinos de forma idéntica, "Activity, button", "Search,
button", "Profile, button". Es la única pieza de estado que una navegación existe para llevar, y
ninguna de las otras tres grafías del vocabulario puede decirla: un destino no está PRESSED (no alterna), no
está CHECKED (no se está eligiendo nada), y no está SELECTED (una pestaña cambia un panel; un destino
cambia dónde ESTÁS).

Así que el vocabulario tiene `PressableRole.Destination`, y `Link.Current` a su lado para el modismo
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
respaldada por resx que la [vía de localización](Localization-es) llena por cultura. El conjunto no
tiene anuncios de alternancia ("Checked", "On"): el estado de una casilla es `aria-checked`, y la
plataforma anuncia el estado en el idioma del usuario, que ningún resx nuestro podría igualar.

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

Alcance: la acción "mostrar menú" de un lector de pantalla aún no se ofrece.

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

### Sujetar el puntero durante un arrastre

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="public bool HoldsPointer" src="src/eQuantic.UI.Primitives" -->

Cada `PointerEvent` también lleva su `Delta`, el `delta` de Flutter: cuánto se movió el puntero desde su evento
anterior, en dp. Es cero en una bajada, una subida, una cancelación y un desplazamiento.

Una vista que orbita, o un valor arrastrado de lado, debe seguir cuando el cursor llegaría al borde de la pantalla. Con
`holdsPointer: true`, una pulsación del ratón sobre el listener sujeta el puntero en cuanto pasa de
`Touch.PressCancelSlop`, hasta que la pulsación termina. Mientras el puntero está sujeto:

- el cursor se oculta;
- los movimientos siguen llegando más allá del borde;
- cada `Position` es donde estaría el puntero si la pantalla no tuviera borde.

Cuando termina, el cursor vuelve a aparecer donde empezó. Un clic nunca se sujeta, ni un dedo ni un lápiz.

```csharp
Listener(
    viewport,
    onPointerDown: _ => _orbitAtDown = _orbit,
    onPointerMove: e => SetState(() => _orbit += e.Delta.X * 0.4f),
    onPointerCancel: _ => SetState(() => _orbit = _orbitAtDown),
    behavior: HitTestBehavior.Opaque,
    holdsPointer: true)
```

Escape termina la sujeción como una cancelación. Cada listener que seguía la pulsación oye `onPointerCancel` y nada más
de ella, así que una órbita vuelve a donde estaba, como en Blender. Que el sistema se lleve el puntero (la ventana lo
pierde) la termina igual.

Cada destino sujeta el puntero a su manera:

- el navegador, con su bloqueo del puntero (pointer lock);
- Windows, aparcando el cursor oculto en el centro de la ventana y devolviéndolo allí tras cada movimiento;
- macOS, separando el cursor del ratón.

Un navegador que rechaza el bloqueo deja el arrastre sin sujetar, con sus deltas: un marco sin permiso para pedirlo, o
una petición justo después de que la persona saliera de uno. Un teléfono también lo deja sin sujetar.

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
interno, así que un toque en un botón dentro de un detector todavía lo pulsa. Una pantalla sin detector no se ve
afectada por nada de esto.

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

### Un enlace también participa

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="? the tap of a link became a press of the arena, which is a behaviour and has no name" -->

El toque en un `Link`, y en un tramo de texto que enlaza, compite en la arena como la pulsación de un botón. Un toque
en un enlace dentro de un detector lo sigue igual, y un gesto que gana no sigue nada, se levante donde se levante el
puntero. Un control dentro del enlace conserva su propio toque, y uno deshabilitado no lo deja llegar al enlace.

## Foco: un componente sostiene el teclado

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class FocusNode" src="src/eQuantic.UI.Primitives" -->

El foco del teclado es un objeto que sostiene el componente, con los nombres de Flutter. Un `FocusNode` vive en un
campo, como un controller, y sobrevive a cada reconstrucción. Entregado a un `Focus` alrededor de cualquier hijo,
representa el foco de ese hijo en la web y en Photon:

- `RequestFocus()` da el teclado a la primera parada del hijo, y `Unfocus()` se lo quita.
- `NextFocus()` y `PreviousFocus()` lo mueven a la parada que Tab y Shift+Tab alcanzarían desde donde está.
- `HasFocus` es verdadero mientras cualquier parada bajo el `Focus` tiene el teclado, y `HasPrimaryFocus` mientras lo
  tiene una parada del propio nodo (las paradas que ningún `Focus` interior posee).
- `Changed` se dispara cada vez que cambia una de las dos respuestas, y el `onFocusChange` del `Focus` se llama con
  `HasFocus`, del más externo hacia dentro, sea lo que sea lo que movió el teclado: Tab, una pulsación, una petición,
  el navegador, o el control saliendo del árbol.

```csharp
public sealed class FileSearch : StatefulComponent
{
    private readonly FocusNode _query = new();
    private readonly FocusNode _firstResult = new();
    private readonly FocusScopeNode _results = new();
    private string _text = "";
    private string _status = "";

    public override VisualNode Build(ComponentContext context) =>
        Column(gap: Space.S3, children:
        [
            Focus(focusNode: _query, child: TextInput(_text, value => SetState(() => _text = value), title: "Search")),
            Button("Show results", onPressed: () => _firstResult.RequestFocus()),
            FocusScope(node: _results, traversalEdgeBehavior: TraversalEdgeBehavior.ParentScope,
                child: Column(children:
                [
                    Focus(focusNode: _firstResult,
                        onFocusChange: hasFocus => SetState(() => _status = hasFocus ? "README.md" : ""),
                        child: Button("README.md", Variant.Ghost)),
                    Button("LICENSE", Variant.Ghost),
                ])),
            Text(_status),
        ]);
}
```
- **Una petición espera a la escritura.** `RequestFocus()` surte efecto tras la siguiente escritura del árbol, así que
  un control que el mismo cambio de estado quita ya no está antes de que el teclado se mueva: un campo de renombrar
  cerrado con Enter, y la lista recupera el teclado. De dos peticiones antes de una escritura gana la última, y una
  petición hecha antes de que ningún `Focus` haya mostrado el nodo se atiende cuando uno lo muestra por primera vez.
  Una petición no desplaza nada, como la de Flutter: la parada recibe el teclado donde está, y un campo de texto trae
  su cursor a la vista; el Tab, `NextFocus()` y `PreviousFocus()` traen a la vista la parada que alcanzan. `Unfocus()`
  antes de la escritura cancela la petición del propio nodo.
- **Los ajustes.** `Focus(canRequestFocus: false)` deja al hijo fuera del Tab y de toda petición.
  `Focus(skipTraversal: true)` lo deja fuera solo del Tab: `RequestFocus()` todavía lo alcanza. `autofocus: true` pide
  el teclado una vez, cuando la posición se construye por primera vez, y no cuando su ámbito ya tiene el teclado. De
  varias construidas juntas, la primera en el orden del árbol se lo queda. Un ajuste con valor se escribe en el nodo
  en cada construcción; dejado nulo, vale el valor del propio nodo.
- **Un `Focus` alrededor de ningún control** hace de su hijo una parada propia, que el Tab alcanza y a la que responde
  un atajo `FocusScoped` dentro de él: un panel que atiende Delete. Un `Focus` alrededor de varios controles es un
  grupo, y su petición cae en su primer control. Un control desactivado sigue contando como control: un `Focus`
  alrededor de un campo desactivado no es una parada, y el Tab pasa de largo por los dos. Un nodo que no puede tomar el
  teclado no hace parada, y un clic no lo enfoca.

### El foco de un campo es un nodo

*Desde **0.3.0-preview.4***  <!-- eq:since 0.3.0-preview.4 symbol="FocusNode FocusNode { get; }" src="src/eQuantic.UI.Primitives" -->

Aquello en lo que una persona escribe también recibe su foco de un `FocusNode`. `TextInput`, `FormInput`, `NumberInput`,
`MoneyInput`, `DatePicker`, `DateTimePicker` y `SearchField` reciben `focusNode:` y `autofocus:`, un `TextEntry` recibe el
suyo del `Focus` que lo rodea, y un editor de código y una hoja guardan uno
([Editor de código](CodeEditor-es#el-foco-del-editor-es-un-nodo), [Spreadsheet](ListsAndData-es#spreadsheet-la-cuadrícula-editable)).
Un `Focus` alrededor de un campo oye cuándo toma el teclado y cuándo lo deja:

```csharp
public sealed class SignIn : StatefulComponent
{
    private readonly FocusNode _email = new();
    private string _address = "";
    private string _problem = "";

    public override VisualNode Build(ComponentContext context) =>
        Column(gap: Space.S3, children:
        [
            Focus(onFocusChange: hasFocus => { if (!hasFocus) Check(); },
                child: TextInput(_address, value => SetState(() => _address = value), "Email", focusNode: _email, autofocus: true)),
            Text(_problem),
            Button("Sign in", onPressed: Submit),
        ]);

    private void Submit()
    {
        Check();
        if (_problem != "") _email.RequestFocus();
    }

    private void Check() => SetState(() => _problem = _address.Contains('@') ? "" : "An email address has an @ in it.");
}
```

- **Un autofocus nunca interrumpe a quien escribe.** Un control que aparece con `autofocus: true` toma el teclado de un botón,
  y lo deja en un campo, un editor de código o una hoja de su ámbito que lo tenga. Una app que muestra un campo mientras la
  persona escribe en otro, y quiere el teclado allí, llama al `RequestFocus()` del campo.
- **El cursor.** El Tab en un campo de una línea selecciona su texto, y un campo que recibe el teclado por primera vez por una
  petición o un autofocus tiene el cursor al final del texto. Un campo que selecciona al enfocarse selecciona en los dos casos.
- **Un campo deshabilitado** no puede recibir el teclado, ni tampoco uno dentro de `Focus(canRequestFocus: false)`.
- **Mientras otra ventana tiene el teclado** ningún nodo tiene el foco: `HasFocus` es falso y `onFocusChange` lo oye, y el nodo lo
  recupera cuando la ventana lo recupera. Una app de teléfono lo conserva, como la de Flutter.

### Un recorrido, y sus bordes

Tab, Shift+Tab, `NextFocus()` y `PreviousFocus()` mueven el teclado con una regla, escrita una vez y ejecutada por los
dos destinos: las paradas del `FocusScope` más interior alrededor de la que tiene el foco, en el orden del destino (el
orden de pintado de Photon, el orden del documento en la web). Pasada la última parada de un ámbito, o antes de la
primera, decide su `TraversalEdgeBehavior`:

- `ClosedLoop`, el valor por defecto de un `FocusScope`, da la vuelta dentro del ámbito.
- `ParentScope` sigue en el ámbito que lo envuelve, desde el lugar del ámbito: Tab en el último resultado alcanza lo
  que sigue a los resultados.
- `Stop` deja el teclado donde está.

Un `FocusScopeNode` guarda el `TraversalEdgeBehavior` del ámbito y su `FocusedChild`; `RequestFocus()` sobre él enfoca
ese hijo, o la primera parada del ámbito. Un ámbito sin nodo recibe uno, guardado en su lugar. Una capa modal abierta
(`Dialog`, `Drawer`, `BottomSheet`) es un ámbito de bucle cerrado del mismo recorrido, y así el teclado se queda dentro
de ella.

El borde de la raíz es de cada destino:

- **En Photon** el recorrido da la vuelta: Tab en el último control de la ventana alcanza el primero.
- **En la web** sale de la página: tras el último control, el Tab del propio navegador lleva el teclado fuera de la
  página, como en cualquier página. Un Tab que consume el control enfocado, la sangría de un editor de código, no mueve
  nada.
- **En la web el primer Tab es el del navegador.** Sin nada enfocado y sin un diálogo abierto, el Tab parte de donde
  está la persona (un clic en el texto de la página, un enlace a una sección, la vuelta desde la barra del navegador),
  en el orden de la página, saltando los controles que el recorrido salta. A partir de ahí el recorrido conduce, como
  en todas partes.
- **El contenido que el SDK no posee** sigue alcanzable en la web, en el orden del Tab del propio navegador: el `input`
  o el enlace en crudo de un `HtmlElement`, un `iframe`, cuyo documento recorre el Tab del navegador antes de volver, y
  un `select` nativo.

### Moverse por dirección

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="bool FocusInDirection" src="src/eQuantic.UI.Primitives" -->

`FocusInDirection(TraversalDirection)` lleva el teclado a la parada más cercana por encima, a la derecha, por debajo o
a la izquierda de la que lo tiene, entre las paradas de su ámbito, tras la siguiente escritura, como hace
`NextFocus()`. La decisión es del único gestor en los dos destinos, tomada a partir de dónde se dibuja cada parada,
como la toma la política direccional de Flutter:

- una parada cuenta cuando su centro queda más allá del borde de la parada enfocada en ese sentido;
- ganan las paradas de la columna de la enfocada (hacia arriba o hacia abajo) o de su fila (hacia la izquierda o la
  derecha), la más cercana primero;
- si no hay ninguna allí, gana la parada cuyo borde más cercano está más próximo en el eje transversal al movimiento.

Hacia abajo desde el 7 de un teclado numérico llega al 0 ancho que está debajo, algo que el orden del Tab nunca haría.
Hacia arriba justo después de hacia abajo recorre el mismo camino de vuelta, hasta la tecla que dejó el movimiento hacia
abajo, mientras el teclado siga donde este lo puso: un clic o un Tab entre medias reinicia el historial. Sin nada
enfocado, la primera parada en ese sentido toma el teclado, la más alta hacia abajo.

Nada asocia las flechas por defecto. En todos los destinos ya pertenecen a lo que tiene el teclado (las filas de una
lista, un deslizador, el cursor de un campo), y en la web al desplazamiento de la página. Un componente las asocia donde
su diseño tiene dos dimensiones:

```csharp
public sealed class Keypad : StatefulComponent
{
    private static readonly string[] Names = ["1", "2", "3", "4", "5", "6", "7", "8", "9", "0"];
    private readonly FocusNode[] _keys = [.. Names.Select(_ => new FocusNode())];
    private string _typed = "";

    public override VisualNode Build(ComponentContext context)
    {
        VisualNode keypad = Column(gap: Space.S2, children:
        [
            Row(gap: Space.S2, children: [KeyCap(0), KeyCap(1), KeyCap(2)]),
            Row(gap: Space.S2, children: [KeyCap(3), KeyCap(4), KeyCap(5)]),
            Row(gap: Space.S2, children: [KeyCap(6), KeyCap(7), KeyCap(8)]),
            KeyCap(9),
        ]);
        keypad = Shortcut(keypad, KeyChord.ArrowUp, () => Move(TraversalDirection.Up), focusScoped: true);
        keypad = Shortcut(keypad, KeyChord.ArrowRight, () => Move(TraversalDirection.Right), focusScoped: true);
        keypad = Shortcut(keypad, KeyChord.ArrowDown, () => Move(TraversalDirection.Down), focusScoped: true);
        keypad = Shortcut(keypad, KeyChord.ArrowLeft, () => Move(TraversalDirection.Left), focusScoped: true);
        return Column(gap: Space.S3, children:
        [
            FocusScope(keypad, traversalEdgeBehavior: TraversalEdgeBehavior.ParentScope),
            Text(_typed),
        ]);
    }

    private VisualNode KeyCap(int key) =>
        Focus(focusNode: _keys[key],
            child: Button(Names[key], Variant.Secondary, onPressed: () => SetState(() => _typed += Names[key])));

    private void Move(TraversalDirection direction)
    {
        foreach (var key in _keys)
        {
            if (!key.HasPrimaryFocus) continue;
            key.FocusInDirection(direction);
            return;
        }
    }
}
```

El ámbito del teclado numérico declara `ParentScope` para Tab, así que Tab sigue adelante tras la última tecla. El valor
por defecto de un `FocusScope` hace que Tab dé la vuelta dentro de él, como quiere un diálogo, y dejaría el teclado
atrapado ahí.

Cuando ninguna parada del ámbito queda en ese sentido, decide su `DirectionalTraversalEdgeBehavior`:

- `Stop`, el valor por defecto, como el de Flutter, deja el teclado donde está, y `FocusInDirection` responde false.
- `ClosedLoop` llega a la parada más lejana en el sentido opuesto.
- `ParentScope` sigue entre las paradas del ámbito que lo rodea, siendo la página el ámbito que rodea a uno más externo.

`FocusScope(directionalTraversalEdgeBehavior: …)` lo fija, como `traversalEdgeBehavior` fija el del Tab. Una capa modal
mantiene el movimiento dentro de ella. La pantalla `/focus` del dashboard tiene un teclado numérico cuyas flechas mueven
el teclado por dirección.
