# Campos y estilos

> 🌐 Esta página en: [English](FieldsAndStyles) · [Português](FieldsAndStyles-pt-BR) · **Español** · [Français](FieldsAndStyles-fr) · [Deutsch](FieldsAndStyles-de)

Un campo para cada tipo de valor que pide un formulario, y cómo un componente recibe un estilo
propio de la app y un builder para las partes que repite. El catálogo de componentes está en
[Componentes](Components-es).

## Valores tipados: un campo para cada tipo de valor

Un valor que tiene un tipo nunca se escribe en una caja de texto libre. El campo dice qué recibe, y
cada destino le da a la persona el teclado, el autocompletado y la lectura que ese tipo necesita.

### Un campo de texto recibe cada ajuste como argumento

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="bool selectOnFocus = false" src="src/eQuantic.UI.Primitives" -->

`TextEntry`, `TextInput`, `NumberInput` y `MoneyInput` reciben cada ajuste como argumento, como sus
constructores, así que un campo es una llamada y nunca un inicializador:

```csharp
TextEntry(name, Rename, label: "Name", onSubmit: Commit, autofocus: true, selectOnFocus: true)
TextInput(email, SetEmail, "Email", disabled: saving, onFocusChanged: Check)
NumberInput(quantity, SetQuantity, "Quantity", disabled: saving)
```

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
aceptan un valor negativo, así que un campo que nunca es negativo dice `min: 0`.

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

### Un estado cambia la forma y el tamaño de una caja

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="public CornerRadii? CornerRadius { get; init; }" src="src/eQuantic.UI.Primitives/Nodes/StyleDiff.cs" -->

Un `StyleDiff` declara las esquinas de la caja (`CornerRadius`) y el `Width` y el `Height` de la propia caja, así que un
botón puede cambiar de forma mientras está pulsado y el tirador de un interruptor puede crecer, hechos de cajas, sin
código de animación:

```csharp
var primary = context.Theme.Colors(Variant.Primary);
var handle = Box(new BoxStyle
{
    Width = 16,
    Height = 16,
    CornerRadius = new CornerRadii(Radius.Full),
    Background = primary.Base,
    Transition = TransitionSpec.Of(StyleChannels.Size, Motion.Press),
    Pressed = new StyleDiff { Width = 28, Height = 28 },
});

Pressable(Box(new BoxStyle { Width = 52, Height = 32, Padding = EdgeInsets.Symmetric(8, 0) },
    Row(cross: CrossAlign.Center, height: SizeValue.Fill, children: [handle])),
    onPressed: Toggle, label: "Sync")

Pressable(Box(new BoxStyle
{
    Height = 40,
    Padding = EdgeInsets.Symmetric(Space.S5, 0),
    CornerRadius = new CornerRadii(Radius.Full),
    Background = primary.Base,
    Foreground = primary.OnBase,
    Transition = TransitionSpec.Of(StyleChannels.Size, Motion.Press),
    Pressed = new StyleDiff { CornerRadius = new CornerRadii(8) },
}, Text("Save")), onPressed: Save)
```

- **El tamaño es el rectángulo de la caja, alrededor de su centro.** Lo que la caja contiene se dispone en el nuevo
  rectángulo y nada a su alrededor se mueve: su padre la coloca con el tamaño en reposo. Un `Transform` en el mismo diff
  se aplica al nuevo rectángulo, así que un tirador que se ensancha desde el borde en el que reposa es
  `new StyleDiff { Width = 34, Transform = Transform2D.Translate(3.5f, 0) }` en una caja de 27 de ancho.
- **La caja declara sus dos lados.** El `Width` o el `Height` de un estado pide una caja cuyos `Width` y `Height` propios
  sean números, cambie el estado el lado que cambie. Cualquier otra caja falla donde se dibuja, con una
  `InvalidOperationException` que nombra el miembro. Un aspecto `Collapsed` y el `ScrolledStyle` de una cabecera fija no
  admiten tamaño.
- **Los dos se deslizan con la transición de la caja**, cuando nombra `StyleChannels.Size`, que `All` incluye. Una caja
  cuya transición no lo nombra cambia de golpe, igual que toda caja para quien pidió menos movimiento. Donde un estado
  nombra esquinas y la caja declara su ancho o su alto, una esquina se desliza tal como se dibuja, limitada primero a la
  mitad del lado menor de la caja. Cualquier otra caja desliza los radios tal como se escribieron, así que un cambio
  desde una esquina completamente redonda se ve cerca del final.
- **El aspecto de una parte también los declara.** `PartDiff` tiene `CornerRadius`, `Shape` (un paso de la escala de
  formas del tema, y las esquinas prevalecen sobre él), `Width` y `Height`, y `PartStyle` tiene `Width` y `Height`, el
  tamaño que un estado sustituye. Un aspecto más cercano que nombra un `Shape` y ninguna esquina descarta las esquinas de
  debajo. Los botones de `MaterialTheme` toman el paso pequeño del tema mientras están pulsados:

```csharp
theme.With(button: new ButtonTheme
{
    Container = new() { All = new() { Pressed = new() { Shape = ShapeScale.Small } } },
})
```

### El icono de un botón tiene un aspecto propio

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="public VariantStyles? Icon" src="src/eQuantic.UI.Primitives/Theme/ButtonTheme.cs" -->

`ButtonTheme.Icon` es un aspecto por variante para lo que precede a la etiqueta del botón, el nodo inicial o el spinner
de carga: su tinta, su tamaño de icono y lo que el hover, el foco, la pulsación y la condición deshabilitada del botón
cambian en él. El icono sigue los estados del BOTÓN, aparte de la etiqueta:

```csharp
var brand = ThemeColor.Of(ColorRole.Base, Variant.Primary);

Button("Save", Variant.Ghost, leading: Icon(Icons.Check), onPressed: Save, style: new ButtonTheme
{
    Icon = new() { Ghost = new() { Hover = new() { Foreground = brand }, Pressed = new() { Foreground = brand } } },
})
```

Un tema lo declara para todos los botones (`theme.With(button: …)`), y el `style` de la instancia prevalece sobre el del
tema. Donde el aspecto no declara nada, lo que precede a la etiqueta se dibuja con la tinta del contenedor.
`MaterialTheme` declara ahí el icono deshabilitado, on-surface al 0.38 junto a una etiqueta en on-surface-variant al
0.38. Un icono que pones dentro del contenido de la etiqueta sigue al contenedor.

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
  color y su tipo, de modo que un builder que responde `Text(labels[i])` dibuja como la pestaña sin él. El texto de la
  parte sigue siendo su nombre accesible, así que un elemento solo de icono se nombra con el `label` del icono.
  `AppBar`, `Pagination` y `PageIndicator` no repiten nada tuyo y no reciben builder.
- **Tres fábricas.** `Breadcrumb`, `Pagination` y `PageIndicator` tienen cada uno la fábrica `UI` que refleja su
  constructor. En un archivo que importa la superficie declarativa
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
botón. Un string es un nodo, así que `AppBar("Inbox")` compila, y `AppBar(Text("Inbox"))` dice lo mismo. La
barra conserva su chrome y le entrega al título su color, su tipo y una sola línea, y a todo lo que dibuja su tinta y
el tamaño del icono, así que un nodo que pasas se dibuja como lo hace un string. Las acciones son nodos cualesquiera y
la barra no limita nada: la guía de Material de tres, luego un menú de desborde, queda en el comentario de
documentación como guía, y el constructor acepta una cuarta.

El título sigue siendo el encabezado de nivel 1 de la pantalla, contenga lo que contenga, salvo que la barra
[diga otro nivel](Components-es#un-título-nombra-la-pantalla): la barra lo envuelve en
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
