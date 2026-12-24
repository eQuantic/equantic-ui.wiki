# Editor de código

> 🌐 Esta página en: [English](CodeEditor) · [Português](CodeEditor-pt-BR) · **Español** · [Français](CodeEditor-fr) · [Deutsch](CodeEditor-de)

`CodeBlock` muestra código y `CodeEditor` lo edita, con las teclas, la barra de búsqueda y el deshacer
que una persona espera de un editor de código. Los dos dibujan el mismo árbol en la web y en Photon.

```csharp
[Page("/editor")]
public sealed class EditorPage : StatefulComponent
{
    private string _code = "var total = items.Sum(item => item.Price);";
    private string _position = "Ln 1, Col 1";

    public override VisualNode Build(ComponentContext context) => Column(gap: Space.S3, children:
    [
        new CodeEditor(_code, "csharp")
        {
            Height = 320,
            OnChanged = code => _code = code,
            OnSelectionChanged = range => SetState(() =>
                _position = $"Ln {range.Focus.Line + 1}, Col {range.Focus.Column + 1}"),
        },
        Text(_position, TypeRole.Caption),
    ]);
}
```

El editor guarda su propio documento. `_code` es el texto con el que abre, y `OnChanged` devuelve el
texto entero después de cada edición, para un guardado o una vista previa.

La página tiene dos partes:

- **Usarlo en una página:** [`CodeBlock`](#codeblock-la-superficie-de-solo-lectura),
  [`CodeEditor`](#codeeditor-la-superficie-editable) y sus teclas,
  [la búsqueda](#buscar-emparejar-y-archivos-demasiado-largos-para-construir) y
  [la vista de diff](#la-vista-de-diff).
- **Construir un IDE sobre él:** el modelo bajo los dos componentes, desde [las piezas](#las-piezas) y
  los comandos del controlador hasta los contratos que llena un servicio de lenguaje,
  [la completación](#completación), [los problemas](#los-problemas-y-la-tarjeta),
  [la ayuda de firma](#ayuda-de-firma) y [el plegado](#plegar-el-código).

Cómo dibuja y mide el editor, y por qué aterriza en la misma celda en los dos destinos, está en
[Detalles internos del editor de código](CodeEditorInternals-es).

## `CodeBlock`: la superficie de solo lectura

El modelo se dibuja por un solo componente. Toda línea se vuelve una `Row` de series de `Text`
coloreadas, que es por lo que no necesita soporte del motor más allá de la tipografía monoespaciada: el
mismo árbol renderiza como píxeles de GPU y como DOM.

```csharp
new CodeBlock(source, "csharp")
{
    ShowLineNumbers = true,
    FirstLineNumber = 120,          // un fragmento citado desde la línea 120 dice 120
    MaxHeight = 320,                // acota la altura y desplaza más allá
    ActiveLines = [4],              // la línea actual del depurador
    GutterMarkers = [new CodeGutterMarker(4, CodeGutterKind.Breakpoint)],
    Decorations  = [new CodeDecoration(range, CodeDecorationKind.Search)],
    OnGutterPressed = line => ToggleBreakpoint(line),
    OnCopy = () => clipboard.Write(source),
    Caption = "Program.cs",
}
```

| Propiedad | Para qué sirve |
|---|---|
| `Inverse` | Una losa oscura en LOS DOS modos: código como figura en documentación, no como control. |
| `Highlighter` | Reúsalo entre fotogramas para que el coloreado siga siendo incremental (un editor lo hace; un fragmento no lo necesita). |
| `Size` | El tamaño propio del código; el margen lo sigue. |
| `Standalone` | Si el bloque es el componente entero (su propia losa, su propio viewport) o contenido desnudo que algo de fuera enmarca y desplaza. Por defecto true; `CodeEditor` lo pone en false. |
| `ViewportWidth` | Cuán ancho resultó el viewport, devuelto desde la maquetación. El contenido nunca es más estrecho que esto y nunca más ancho de lo que necesita. |

Dos reglas que el componente conserva y que es fácil equivocar:

- **El margen se MIDE, no se adivina**: `context.MeasureText(lastNumber + "0", style)`. Un archivo con
  1000 líneas necesita una columna que uno con 10 no.
- **Las líneas largas se desplazan de lado, nunca se envuelven.** Una línea de código envuelta ha
  perdido lo único que su indentación te estaba diciendo.

## `CodeEditor`: la superficie editable

El mismo dibujo, más las tres cosas que lo hacen un editor: un caret, una selección y un teclado.

```csharp
new CodeEditor(source, "csharp")
{
    Height = SizeValue.Fill,        // tan alto como su lugar: el panel de un IDE
    OnChanged = text => _dirty = true,
    OnSelectionChanged = range => _status = $"Ln {range.Focus.Line + 1}, Col {range.Focus.Column + 1}",
    Autofocus = true,
    ReadOnly = false,
}
```

El componente es dueño de un `CodeEditorController` y lo entrega a un nodo `CodeSurface`. Un IDE
alcanza `editor.Editor` para ejecutar comandos que nadie tecleó (un formateador, un renombrado, la
edición de un servidor de lenguaje), y se deshacen como cualquier otra cosa, porque pasan por la misma
primitiva.

`OnChanged` se levanta para una edición y `OnSelectionChanged` para un movimiento, cada uno solo
cuando su propia cosa cambió: una flecha no es una edición, y una barra de estado escucha el segundo.

### Un mapa de teclas, dos superficies, dos tradiciones

*Desde **0.2.0-preview.58***  <!-- eq:since 0.2.0-preview.58 symbol="enum KeyboardConvention" src="src/eQuantic.UI.Primitives" -->

`CodeKeymap.Handle(editor, key, modifiers, convention, clipboard)` es donde un NOMBRE de tecla se
vuelve un comando. Es C# simple, así que transpila con todo lo demás y las dos superficies llaman a la
misma función: un host de Photon desde su evento de tecla, el navegador desde su `keydown`. Nada sobre
lo que significan ⌥← o ⇧Tab se decide en un realizador.

Habla las dos tradiciones de teclado, porque discrepan exactamente en las teclas de las que vive un
editor: ⌘← es «inicio de línea» en un Mac y Ctrl+← es «una palabra atrás» en todos los demás lugares.
El host dice en cuál viven sus usuarios (`KeyboardConvention.Apple` en macOS y iPadOS, `Standard` en
todos los demás), y `KeyModifiers.Command` es ⌘ en uno y Ctrl en el otro.

| Tecla | Apple | Estándar |
|---|---|---|
| ← → | un carácter; `⌥` una palabra; `⌘` el borde de la línea | un carácter; Ctrl una palabra |
| ↑ ↓ | una línea; `⌘` el borde del documento | una línea (Ctrl+↑ y Ctrl+↓ desplazan una vista, y se dejan al host) |
| Home / End | el borde de la línea; `⌘` el del documento | el borde de la línea; Ctrl el del documento |
| PageUp / PageDown | una página | una página |
| `⇧` + cualquiera de ellas | extiende desde el ancla | extiende desde el ancla |
| Enter | una línea nueva, heredando la indentación (un nivel más después de `{`) | lo mismo |
| Tab / `⇧`Tab | indentar / desindentar: la selección, o a la siguiente parada de tabulación; en un snippet, su parada siguiente o anterior | lo mismo |
| Backspace / Delete | un carácter; `⌥` una palabra; `⌘`⌫ la línea hasta el caret; el blanco inicial se va un paso entero | un carácter; Ctrl una palabra |
| deshacer / rehacer | `⌘Z` / `⇧⌘Z`, y `⌘Y` | Ctrl+Z / Ctrl+Shift+Z, y Ctrl+Y |
| seleccionar todo, copiar, cortar, pegar | `⌘A` `⌘C` `⌘X` `⌘V`; una copia sin nada seleccionado toma la línea | Ctrl+A, C, X, V, lo mismo |
| comentar | `⌘/` alterna comentarios de línea (nada en un lenguaje que no tiene) | Ctrl+/ |
| líneas | `⌥↑` `⌥↓` las mueven, `⇧⌥↑` `⇧⌥↓` las copian, `⇧⌘K` las borra, `⌃J` las une (`⌘J` también: un navegador informa Ctrl como la tecla de comando) | Alt+↑ ↓, Shift+Alt+↑ ↓, Ctrl+Shift+K; ninguna tecla para unir, como en VS Code |
| una línea nueva, esté donde esté el caret | `⌘↩` debajo de su línea, `⇧⌘↩` encima | Ctrl+Enter, Ctrl+Shift+Enter |
| carets | `⌥⌘↑` `⌥⌘↓` añaden uno encima o debajo de cada caret, `⌘D` la siguiente aparición, `⇧⌘L` todas; `⌥` y una pulsación añade o quita uno, `⇧⌥` y un arrastre seleccionan una columna | Ctrl+Alt+↑ ↓, Ctrl+D, Ctrl+Shift+L; Alt y una pulsación, Shift+Alt y un arrastre |
| ir a, y volver | `⌃G` una línea, `⇧⌘O` un símbolo; `⌃-` y `⌃⇧-` recorren la lista de saltos | Ctrl+G, Ctrl+Shift+O; Alt+← y Alt+→ |
| definiciones y referencias | `F12` la definición, `⌘F12` las implementaciones, `⇧F12` las referencias, `F4` `⇧F4` por ellas; `⌘` y un clic en un nombre | F12, Ctrl+F12, Shift+F12, F4 y Shift+F4; Ctrl y un clic |
| Escape | sale de un snippet, luego quita los demás carets, luego libera Tab (abajo) | lo mismo |

**Las teclas son comandos, y el keymap es dato** (*Desde 0.2.0-preview.66*). Cada tecla ejecuta un
`CodeCommand`, y `CodeKeymap.Defaults(convention)` es la tabla de arriba, un `CodeKeyBinding` de un
`KeyChord` a un comando, una tabla para cada tradición. Un acorde nombra sus modificadores
exactamente: ⌥← salta una palabra en un Mac, y ⌃⌥⇧← no es de nadie, así que un acorde que la tabla no
nombra es del host. Un acorde puede nombrar varios comandos, probados en orden hasta que uno se
ejecuta: ↓ es la siguiente entrada de la lista de completación mientras se muestra una lista, después
la siguiente sobrecarga del panel de firma, después una línea abajo.

**Comandos, y teclas propias.** `CodeEditorController.Execute(command)` ejecuta un comando sin tecla,
como lo hace un menú o una paleta, y responde si hizo algo, y `CanExecute` dice si lo haría, para que un menú pueda deshabilitar un elemento. Un comando que
no encuentra nada que hacer responde false, y se ejecuta el siguiente comando que nombra su acorde. Una app pone sus propios atajos sobre los predeterminados con
`CodeEditor.KeyBindings` (o el `KeyBindings` del controlador): un acorde que enlaza es suyo, y enlazar uno a `CodeCommand.None` lo devuelve al host, junto con los acordes predeterminados que
empiezan en él. Sus atajos
van antes que cualquier predeterminado, también las primeras mitades de sus acordes de dos teclas, así
que un acorde de la app que empieza en ⌘A empieza ahí aunque los predeterminados seleccionen todo en ⌘A.
Un atajo de dos teclas nombra el acorde que va antes, como ⌘K ⌘I, espera su segunda mitad solo mientras
su comando podría ejecutarse, y la tecla que lo completa es del editor aunque el comando no encuentre
nada que hacer.

```csharp
new CodeEditor(source, "csharp")
{
    KeyBindings =
    [
        new CodeKeyBinding(KeyChord.Command("d"), CodeCommand.SelectAll),
        new CodeKeyBinding(KeyChord.Command("a"), CodeCommand.None),   // ⌘A is the page's again
        new CodeKeyBinding(KeyChord.Command("u"), CodeCommand.ToggleLineComment) { First = KeyChord.Command("k") },
    ],
}
```

**Tab es del editor, y Escape lo devuelve.** Un editor toma Tab, que es el punto, y un usuario de
teclado tiene que seguir pudiendo salir de él. Escape libera la trampa, así que el siguiente Tab mueve
el foco en vez de indentar, y cualquier otra tecla la vuelve a poner. Escape mismo se deja sin
reclamar, así que todavía significa lo que significa alrededor del editor (cierra el diálogo en el que
el editor se sienta), y en Photon además saca el teclado del editor. Un editor de solo lectura nunca
toma Tab en absoluto. Dentro de un diálogo es lo mismo: el diálogo cicla solo un Tab que el editor no
tomó, así que un editor en cualquiera de los extremos de un diálogo todavía indenta, y después de
Escape el siguiente Tab sigue a medida que el diálogo cicla.

**El texto viene de la plataforma, nunca de una tecla.** Lo que produce una pulsación es asunto de la
plataforma (una tecla muerta, un método de entrada, AltGr en una distribución europea, dictado, «á»
desde tres eventos), así que el texto llega como una cadena y va a `HandleText`, donde viven los pares
que se autocierran y la regla de pasar por encima del cierre. La composición de un método de entrada
está EN el documento mientras se construye, subrayada en la tinta propia del código, y se confirma
como una sola edición; cancelarla deja el documento como estaba. El portapapeles también es de la
plataforma: en la web las teclas de copiar se dejan a los eventos propios de copiar, cortar y pegar
del navegador, que llevan el texto, así que un pegado desde otra aplicación aterriza. Copy y Cut escriben por el propio evento de copiar del
navegador, que la tecla dispara, en cualquier tecla a la que estén enlazados, como los de VS Code, y un
corte borra solo lo que llegó al portapapeles. Un Paste en una tecla en la que el navegador pega espera
su evento de pegar, que trae el texto sin preguntar nada, y un Paste enlazado a cualquier otra tecla lee
por la Clipboard API (`navigator.clipboard.readText()`), como la versión web de VS Code: el navegador
puede pedir antes el permiso de la persona, y una lectura rechazada no pega nada.

### El margen se queda donde está

*Desde **0.2.0-preview.25***  <!-- eq:since 0.2.0-preview.25 symbol="GutterCell" src="src/eQuantic.UI.Components" -->

Los números son una columna propia, AL LADO del desplazamiento lateral y dentro del vertical: viajan
hacia abajo por el archivo con el código y se quedan quietos mientras se desliza de lado.

Las otras dos disposiciones están mal de la misma manera. Dentro del scroll, los números se irían
con el código y un lector perdería el número de la línea que está leyendo. Superpuestos encima de
él, el código se deslizaría POR DEBAJO de una columna opaca y caracteres reales desaparecerían:
`using` se volvería `eQuantic.UI.Core;`, lo cual parece un defecto de renderizado y en realidad es
uno de capas.

Al lado, los dos siguen siendo verdad y ninguno compensa al otro. El precio se declara en las
métricas:

```
ContentLeft  =  el padding izquierdo propio del código  ← donde empieza la columna 0
             ≠  margen + padding                         ← el margen no cuenta
```

La columna cero es donde el caret, la banda de selección y toda decoración empiezan a contar, así que
su origen es una propiedad y no tres, y moverlo mueve las tres a la vez. El HUECO entre los números
y el código pertenece al margen, no al código: el relleno dentro del scroll se desliza fuera con él,
y los dígitos acabarían tocando el primer carácter.

## Buscar, emparejar, y archivos demasiado largos para construir


### Buscar

`⌘F` (Ctrl+F) abre una barra sobre la esquina superior derecha, sobre y no encima: el código que salta
cuando abres la búsqueda ha perdido la línea que estabas mirando. Toda coincidencia está lavada y la
ACTUAL está delineada, porque una «siguiente coincidencia» que mueve algo invisible no te ha dicho
nada.

Un IDE con su propia UI de búsqueda se salta todo eso y pone `Search`
directamente: sus coincidencias se marcan mientras la barra propia del editor está cerrada o su campo
vacío.

#### El teclado en la barra de búsqueda

*Desde **0.2.0-preview.58***  <!-- eq:since 0.2.0-preview.58 symbol="CloseFind" src="src/eQuantic.UI.Components" -->

- **El campo toma el teclado** cuando la barra abre, y lo conserva: Enter y los galones avanzan por las
  coincidencias, y la cuenta lee `3/17`. Cuenta lo que busca SU campo, así que un campo vacío no
  muestra cuenta.
- **Un paso selecciona la coincidencia**, lo cual la revela, y la app oye el movimiento en
  `OnSelectionChanged`, como lo hace cuando una tecla mueve el caret.
- **Escape cierra la barra** donde sea que esté el teclado, en la barra o en el código, y devuelve el
  teclado al código.
- El botón de cerrar se nombra en el idioma de la interfaz (`SdkStrings.CloseFind`).

### Buscar por patrón, y reemplazar

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="record CodeSearch" src="src/eQuantic.UI.Code" -->

Tres opciones están junto al campo, como en VS Code: distinguir mayúsculas, palabra completa y expresión
regular. Una palabra completa es una coincidencia que no corta ninguna palabra en sus extremos, en texto
simple y en un patrón. `⌥⌘F` (Ctrl+H) abre la barra con un campo de reemplazo debajo del primero, y la flecha
que precede al campo también.

| | Apple | Estándar |
|---|---|---|
| buscar, y buscar con el campo de reemplazo | `⌘F`, `⌥⌘F` | Ctrl+F, Ctrl+H |
| la coincidencia siguiente, y la anterior | `⌘G` `⇧⌘G`, F3 `⇧`F3 | F3, Shift+F3 |
| mayúsculas, palabra completa, expresión regular | `⌥⌘C`, `⌥⌘W`, `⌥⌘R` | Alt+C, Alt+W, Alt+R |
| reemplazar una, reemplazar todas | `⇧⌘1`, `⌥⌘`Enter | Ctrl+Shift+1, Ctrl+Alt+Enter |
| seleccionar todas, un caret en cada una | `⌥`Enter | Alt+Enter |
| en el campo de búsqueda | Enter la siguiente, `⇧`Enter la anterior | igual |
| en el campo de reemplazo | Enter reemplaza una, `⌘`Enter todas | Enter reemplaza una |

- **La búsqueda parte de la selección**, cuando está en una sola línea, escapada cuando la expresión regular
  está encendida. La búsqueda dura más que la barra: F3 sigue por las coincidencias con la barra cerrada.
- **Un patrón es el `Regex` de .NET en todos los destinos.** Corre sobre cada línea por separado, así que `^` y
  `$` son los extremos de una línea, salvo que pueda coincidir con un salto de línea, como pueden `\n` o `\W`:
  entonces una coincidencia puede abarcar líneas. Un patrón que no se puede buscar dice por qué debajo del
  campo y no marca nada. En una página, una referencia a un grupo (`\1`) es uno de esos casos hasta que
  enciendes las mayúsculas, porque un navegador la compara con otra regla.
- **Reemplazar escribe sobre la coincidencia que ves.** La primera pulsación la selecciona, la siguiente
  escribe sobre ella y avanza. Reemplazar todas es un solo paso de deshacer. Con la expresión regular
  encendida, el reemplazo lee las sustituciones de .NET (`$1`, `${nombre}`, `$&`, `$$`) y `\n`, `\t` y `\\`.
  En texto simple se escribe tal cual.
- **La barra dice dónde estás**, `3 de 12` o que no hay resultados, en el idioma de la interfaz, y un lector de
  pantalla oye el cambio. Un editor de solo lectura busca y no ofrece reemplazo.

`CodeEditorController.Find` es la sesión que la barra dibuja, así que una app la conduce sin ninguna tecla:

```csharp
var editor = new CodeEditorController(text, CodeLanguages.CSharp);

editor.Find.Search = new CodeSearch(@"(\w+)\.Name", MatchCase: true, IsRegex: true);
editor.Find.Replacement = "Name($1)";
editor.Find.Next();         // selecciona la primera coincidencia tras el caret
editor.Find.Replace();      // escribe sobre ella y selecciona la siguiente
editor.Find.ReplaceAll();   // todas las que quedan, en un solo paso de deshacer
```

El editor en pantalla muestra cada uno de ellos, y `OnChanged` y `OnSelectionChanged` se enteran como con una
tecla. Las teclas que abren la barra solo responden donde se dibuja: en los lados de un `CodeDiff` y en una celda
en edición siguen hacia la búsqueda del propio navegador. Si dibujas una barra tuya sobre un controller, dilo con
`editor.Find.HasBar = true`.

Sus comandos corren desde un menú como cualquier otro (`Execute(CodeCommand.FindReplace)`), y una tecla tuya
para uno de ellos responde en el código y en la barra. Un `CodeSearch` es también lo que reciben `FindAll`,
`FindNext` y el `Search` del editor, para un IDE con su propia UI de búsqueda:

```csharp
new CodeEditor(source, "csharp") { Search = new CodeSearch("total", WholeWord: true) }
```

### Llaves

`MatchBrackets` (encendido por defecto) delinea la llave contra la que está el caret y la que empareja
con ella. Un caret se sienta ENTRE caracteres, así que pertenece a la llave de cualquiera de sus lados,
y gana la de DETRÁS: habiendo tecleado `)` recién, esa es la que quieres decir.

Las dos marcas son `CodeDecorationKind.Outline`, no un lavado: un lavado esconderían el carácter al que
la marca apunta.

### Las decoraciones son rangos

Una decoración es un RANGO, y se dibuja como un rectángulo por línea que abarca, la misma aritmética
que usa la banda de selección.

| Clase | Qué dibuja |
|---|---|
| `Highlight` | un lavado de fondo: una coincidencia de búsqueda, un símbolo bajo el caret |
| `Outline` | una caja alrededor del rango: una llave emparejada |
| `Squiggle` | una onda debajo: un problema |
| `Dots` | tres puntos bajo su principio: una pista |
| `Strike` | una regla a través: borrado en un diff, código inalcanzable |

Sobre una losa `Inverse` cada una de ellas toma la mitad OSCURA de su color, por la misma razón que lo
hacen los tokens: un token de modo claro sobre código oscuro se lee como un fallo de renderizado.

### Virtualización

Un `CodeEditor` ACOTADO construye solo las líneas que el viewport puede mostrar, más un margen a cada
lado para que un desplazamiento de una línea no construya nada. Arriba y abajo de la ventana se sienta
un espaciador cada uno, así que el contenido sigue siendo tan alto como el archivo y la barra de
desplazamiento dice la verdad.

Todo lo demás que dibuja una construcción se enventana con las líneas: las bandas de la selección, las
coincidencias de una búsqueda (encontradas una vez por búsqueda, no por construcción) y toda otra
marca se hacen solo para las líneas a la vista, y la línea más ancha, que fija el ancho del código, se
mide una vez por documento. Un paso de desplazamiento sobre 50.000 líneas con todo seleccionado y una
búsqueda encendida toma unos 3 ms.

Los dos números vienen de la maquetación, por dos canales en `ScrollView`:

```csharp
new ScrollView(content)
{
    OnScrolled = offset => …,          // donde ESTÁ, cuando eso cambia
    OnViewportChanged = height => …,   // cuán alto resultó ser
}
```

Son el canal de salida al canal de entrada de `Offset`, y son lo que hace posible cualquier lista
larga: sin ellos el desplazamiento vive en el host y ningún componente puede preguntar. El primer
fotograma no tiene ninguno y construye todo, lo cual es correcto para un fragmento; el segundo sabe los
dos y estrecha. En la web el viewport se mide una vez que el render se ha escrito, y otra vez cuando
sea que cambie de tamaño sin render alguno (la ventana cambió de tamaño, se arrastró un divisor), así
que un editor `Fill` en un panel que creció construye las filas que el panel muestra ahora.

#### La altura del editor

*Desde **0.2.0-preview.58***  <!-- eq:since 0.2.0-preview.58 symbol="public SizeValue Height" src="src/eQuantic.UI.Components/CodeEditor.cs" -->

`Height` dice cuán alto es el editor. `Hug`, el valor por defecto, es tan alto como el código, hasta
`MaxHeight` cuando se fija uno; `Fill` toma la altura que le da su lugar, que es cómo lo usa el panel
de un IDE; y una altura fija son esos dp. Cualquier cosa menos un `Hug` sin tope está acotada, y un
editor acotado con un `MaxHeight` toma la altura de su lugar hasta el tope. Sin una cota no hay
viewport y no hay ventana, y toda pulsación construye toda línea.

El código de un editor acotado llena su viewport por corto que sea el archivo: una presión bajo la
última fila pone el caret al final del documento, como en cualquier editor de código, y un arrastre
desde ahí selecciona de vuelta hasta donde se detiene. Los rellenos de un diff después de su última
línea también son filas, y una presión en uno aterriza en esa línea en su columna, como en cualquier
relleno. *Desde 0.2.0-preview.61*.

`Fill` sigue la regla de la maquetación: en un padre sin cota propia, una página que se desplaza por
ejemplo, es tan alto como el código, en los dos destinos. Dale un lugar con una altura.

#### Un archivo corto llena el viewport

*Desde **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="public bool FillViewport" src="src/eQuantic.UI.Primitives" -->

El código llena su viewport por la MAQUETACIÓN, desde el primer fotograma, y nunca hace que el editor se
desplace por sí solo: un archivo corto no se desplaza nada, con números de línea o sin ellos, dondequiera
que una barra de scroll ocupe espacio. Las dos vistas de scroll llenan sus viewports (ver
[Un solo espacio de coordenadas](CodeEditorInternals-es#un-solo-espacio-de-coordenadas)), así que el
código es tan alto como el espacio bajo la barra lateral, que el navegador deja fuera de la caja de
contenido de un desplazador.

### Pedir el teclado

*Desde **0.2.0-preview.58***  <!-- eq:since 0.2.0-preview.58 symbol="FocusVersion" src="src/eQuantic.UI.Primitives" -->

Un IDE devuelve el teclado al código después de que un panel sobre él cierra, o cuando un archivo
abre:

```csharp
editor.Editor.RequestFocus();
```

La petición pertenece al MODELO (`ICodeSurfaceModel.FocusVersion`), así que el host que dibuje la
superficie la honra, una vez: una petición hecha antes del primer fotograma se honra cuando la
superficie se dibuja, y una ya honrada no se honra otra vez cuando la superficie se dibuja en otro
lugar. La barra de búsqueda propia del editor la usa al cerrarse.

`Autofocus` se honra una vez por MONTAJE, como hace un navegador: un campo o un editor que aparece toma
el teclado de lo que lo tuviera, porque apareció porque alguien lo abrió, y uno que se va y vuelve lo
pide otra vez.

## La vista de diff

*Desde **0.2.0-preview.59***  <!-- eq:since 0.2.0-preview.59 symbol="class CodeDiff" src="src/eQuantic.UI.Components" -->

`CodeDiff` dibuja dos versiones de un texto y qué difiere entre ellas, como hace una revisión. Es un
componente de escritura única: el mismo árbol en la web y en Photon.

```csharp
new CodeDiff(before, after, "csharp")
{
    OriginalCaption = "Invoice.cs (main)",
    ModifiedCaption = "Invoice.cs",
    MaxHeight = 460,
    OnChanged = text => Save(text),   // toda edición del lado modificado, con su texto entero
}

// Un cambio como lo escribe git: un archivo de un parche, que solo se lee.
CodeDiff.OfPatch(CodePatch.Parse(patchText)[0], "csharp")
```

- **Lado a lado**, los dos lados están nivelados en todo cambio: el lado con menos líneas se rellena,
  así que la línea después de un cambio está en la misma fila en los dos. **En línea**
  (`Inline = true`, o el interruptor de la barra de herramientas), las líneas que un cambio quitó se
  dibujan entre las líneas que las reemplazaron, con los números del original al lado de los del
  modificado.
- Una línea cambiada está lavada por toda su fila, y las palabras que cambiaron dentro de ella están
  marcadas, desde los cambios internos de `CodeDiffer`.
  Una palabra cambiada se dibuja en el texto primario del tema, sobre un fondo lo bastante débil para que se lea
  a 4,5:1 o más en todo tema, claro y oscuro: los colores de sintaxis se eligen para la superficie del propio
  código, y dentro de una palabra cambiada lo que hay que leer es el cambio. *Desde 0.3.0-preview.2*.
- Una tirada de líneas sin cambios más larga que `Context` (3 a cada lado de un cambio) se pliega en
  una sola fila que dice cuántas líneas contiene, y abre con una presión. Un paso, una búsqueda o un
  caret que aterriza dentro de un pliegue lo abre.
  Un pliegue toma una presión pero ninguna parada de Tab, ni nada más dibujado en el texto de un lado: el
  teclado alcanza lo que un pliegue esconde por el caret del lado. *Desde 0.3.0-preview.2*.
- **F7** y **Shift+F7** avanzan al cambio siguiente y al anterior (el Alt+F5 de VS Code también), y lo
  mismo hacen las flechas de la barra de herramientas, dando la vuelta en cualquiera de los extremos.
  Un paso mueve los dos carets, que es lo que revela el cambio en los dos lados. Las teclas son
  propias del diff: de dos diffs en una página, avanza el que tiene el teclado.
- Cada lado se numera como se numera su archivo. Los lados de un parche se numeran como dice el parche,
  y las líneas que un parche deja fuera son una fila con la cabecera de su trozo en su lugar.
- El lado modificado EDITA cuando el diff es de dos textos y no es `ReadOnly`, y se compara otra vez
  después de toda edición. Como con `CodeEditor.InitialCode`, `Modified` abre el documento, y el
  documento es propio del diff desde la primera pulsación. `Editor` es el controlador del lado
  modificado, que un IDE maneja como el de cualquier editor.
- Los dos lados están en un solo scroll vertical, así que no pueden separarse, cada uno con su propio
  scroll lateral. `Height` es Hug (hasta `MaxHeight`), Fill o fija, y solo se construyen las filas a la
  vista.

Debajo de ella, `CodeBlock` dibuja FILAS en vez de líneas cuando se le da un mapa `CodeRows` (`Rows`):
una fila de relleno (`CodeFiller`), una línea de otro documento dibujada entre dos de las suyas
(`FillerDocument`), y un pliegue (`CodeCollapse`). Un diff es un uso de ello, y una vista propia de una
app que necesita filas que su documento no tiene es otro.

Lo que lo fija: el componente sobre la maquetación de Photon (`CodeDiffComponentTests`: los lados
nivelados, el orden en línea, un pliegue que abre con una presión por el despacho propio del host, los
pasos y su vuelta, una edición comparada otra vez, la vista de un parche, las teclas de dos diffs), las
filas debajo de ello (`CodeBlockRowsTests`), y la página `/diff` del sample, recorrida en un navegador.

## Comparar dos textos

*Desde **0.2.0-preview.59***  <!-- eq:since 0.2.0-preview.59 symbol="class CodeDiffer" src="src/eQuantic.UI.Code" -->

`CodeDiffer` responde qué difiere entre dos textos: las líneas, y dentro de cada región cambiada las
palabras. Es lo que dibuja una vista de diff y lo que lee un IDE para mostrar un archivo contra su
último commit.

```csharp
var changes = CodeDiffer.Compare(original, modified);   // two CodeDocuments
foreach (var change in changes)
{
    // OriginalCount líneas desde OriginalStart se volvieron ModifiedCount líneas desde ModifiedStart.
    // Una cuenta de 0 es una inserción, o un borrado, en esa línea.
    foreach (var inner in change.Inner)
    {
        // inner.Original se volvió inner.Modified: las palabras, en las posiciones de cada lado.
    }
}

CodeDiffer.CompareLines(originalLines, modifiedLines);   // or two lists of lines
```

El diff de líneas es el script de edición más corto de Myers, el que git computa con `--minimal`: tan
pocas líneas quitadas y agregadas como los dos textos permiten. La cabeza y la cola comunes se recortan
primero, así que el costo sigue el tamaño del cambio en vez del tamaño del archivo. El diff de palabras
corre el mismo algoritmo sobre los tokens de una región cambiada (tiradas de caracteres de palabra,
tiradas de blanco, cualquier otro carácter por sí mismo, y un par subrogado entero), con un salto de
línea entre dos líneas, así que una línea partida en dos se lee como el salto que es.

Dos rangos demasiado apartados para buscar, pasadas 2.000 rondas, se marcan enteros: un script más
largo que el más corto, y todavía uno correcto. Una cuenta de rondas y no un reloj, así que .NET y la
web paran en el mismo punto y responden lo mismo. Una región cambiada con más de 20.000 tokens de un
lado se marca entera también, sin palabras, y se sabe en cuanto se pasa el límite: los tokens pasados
él nunca se construyen, así que una línea de un millón de signos de puntuación cuesta lo que cuestan
20.000.

Lo que lo fija: las formas que una vista de diff muestra, a mano; 500 pares aleatorios contra una
subsecuencia común más larga (el script reconstruye el texto modificado, y es tan corto como puede
ser); las cuentas propias de `--minimal` de git sobre archivos reales de la historia del repositorio; y
el gemelo en el runtime servido, comparado cambio por cambio, palabras incluidas, con el C#.

## Las piezas

El SDK entrega el **modelo de un editor de código**, no solo una caja con sintaxis coloreada: un
documento hecho de líneas, un resaltador incremental, un historial de deshacer que piensa en
palabras, y un controlador cuyos métodos son los comandos que un IDE pone en sus menús. El modelo vive
en `eQuantic.UI.Code`, un ensamblado propio entre Primitives y Components que el SDK trae con ellos:
lógica pura **sin píxeles**, que es lo que deja a una app construida sobre él probar por unidad sus
propios comandos de edición sin pantalla, y lo que deja al mismo editor correr como píxeles de GPU en
nativo y como DOM en la web. Primitives conserva solo el nodo `CodeSurface` y el protocolo por el que
un realizador le habla al editor (`ICodeSurfaceModel`), así que un realizador no sabe nada del motor y
el motor nada de ningún realizador.

> **¿Por qué una capa de modelo?** Porque «un editor» es 90% aritmética: en qué columna aterriza un
> caret después de ↓ por una línea corta, qué hace Backspace dentro de la indentación, qué llave
> empareja con cuál. Conecta eso a un control y solo se puede probar haciendo clic. Mantenlo aquí y se
> prueba afirmando.

| Tipo | Qué es |
|---|---|
| `CodeDocument` | El texto, guardado como **líneas**. Inmutable: toda edición devuelve un documento nuevo (eso es lo que guarda el deshacer). |
| `CodePosition` / `CodeRange` | Una línea+columna, y un par **dirigido** (ancla → foco) para que shift+flecha sepa qué extremo está arrastrando. |
| `ICodeLanguage` | Un tokenizador de una línea a la vez con estado que se arrastra, más las `Rules` del lenguaje. |
| `CodeHighlighter` | Los colores de un documento, mantenidos al día **incrementalmente**. |
| `CodeHistory` | Deshacer y rehacer: un paso son las ediciones que hizo un comando, y una tirada de tecleo se fusiona en uno. |
| `CodeEditorController` | Todo comando de edición, sobre un documento y una selección: el editor menos los píxeles. |
| `CodeLineCells` | Dónde aterriza una línea en la rejilla: la celda en la que empieza cada elemento de texto, y el ancho de la línea en celdas. |
| `ICodeSurfaceModel` | Lo que un realizador puede decirle al editor (una tecla, algo de texto, una composición, el puntero, el portapapeles, el foco) y preguntarle (los carets que pintar, y lo que un lector de pantalla oye que contiene, `Reading`). En Primitives, al lado de `CodeSurface`, que dice si lo que contiene es inválido y por qué (`Invalid`, `Description`), como lo dice una entrada de texto. |

## Los documentos son líneas

```csharp
var document = CodeDocument.FromText(File.ReadAllText(path));   // CRLF, CR and LF all accepted
document.LineCount;                    // 42
document.Line(7);                      // "    public void Run()"
document.OffsetOf(new CodePosition(7, 4));   // ↔ PositionOf(offset)
```

Líneas en vez de una sola cadena porque todo lo que hace un editor tiene forma de línea: el margen las
numera, el tokenizador las colorea de una en una, el caret se mueve entre ellas, y una pulsación no
debe volver a copiar un megabyte.

Una sola primitiva de edición, **reemplazar un rango con texto**, cubre insertar (rango vacío),
borrar (texto vacío) y teclear sobre una selección (las dos):

```csharp
var next = document.Replace(range, "renamed", out var caret);
```

`Clamp` fija cualquier posición dentro del documento, que es por lo que ninguna navegación tiene que
pensar en los bordes. `LineStart` implementa el Home que tiene todo editor: el **primer carácter no
blanco**, y la columna cero solo cuando el caret ya está ahí.

## Lenguajes

Incluidos: **C#**, **TypeScript/JavaScript**, **Python**, **JSON**, **XML** (y `.csproj`/`.plist` con
él), y texto plano como la reserva que siempre renderiza.

```csharp
var language = CodeLanguages.For("cs");          // by name or extension; PlainText when unknown
CodeLanguages.Register("sql", new SqlLanguage()); // an app brings its own dialect
```

Un tokenizador lee **una línea** y devuelve el estado en el que empieza la siguiente:

```csharp
int Tokenize(string line, int state, List<CodeToken> into);
```

Esa forma es lo que hace barato volver a colorear una pulsación, y es la única manera de que una
construcción que abarca líneas pueda funcionar en absoluto: un comentario de bloque, una cadena
textual o cruda de C# (`@"…"`, `"""…"""`, interpolada o no), un literal de plantilla de JS, un
docstring de Python. Las clases de token son un conjunto cerrado y pequeño (`Keyword`, `Type`,
`String`, `Number`, `Comment`, `Operator`, `Punctuation`, `Function`, `Attribute`, `Property`,
`Constant`, `Plain`), porque un sistema de diseño tiene una sola paleta para el código.

Cada lenguaje declara además sus **reglas**, y todo comportamiento se construye desde ellas:

```csharp
public CodeLanguageRules Rules { get; } = new()
{
    LineComment = "#",                       // ⌘/ ; null = el comando no hace nada (JSON)
    IndentAfter = [':', '(', '[', '{'],      // qué abre un nivel (Python indenta después de dos puntos)
    OutdentOn  = [')', ']', '}'],
    IndentWidth = 4,
    InsertSpaces = true,
};
```

Y sus **palabras**, `IReadOnlyList<string> Keywords`: las palabras reservadas, los tipos integrados y
las constantes, que una completación ofrece donde sea que empiece una palabra. Un lenguaje derivado de
`CurlyBraceLanguage` las obtiene de las tablas con las que colorea (`ReservedWords`, `TypeWords`,
`ConstantWords`), así que los colores y la completación leen una sola lista. *Desde 0.2.0-preview.61*.

## Resaltado incremental

```csharp
var highlighter = new CodeHighlighter(CodeLanguages.CSharp);
var tokens = highlighter.TokensFor(document, line);

// después de una edición
int repaintThrough = highlighter.LineChanged(document, line);
```

`LineChanged` vuelve a tokenizar esa línea y sigue **solo mientras el estado final siga saliendo
distinto**, lo cual ocurre cuando un comentario de bloque o una cadena multilínea abre o cierra, y en
ningún otro caso. Devuelve cuán lejos se movieron los colores, así que quien llama puede repintar solo
eso.

## El controlador

`CodeEditorController` es el comportamiento del editor. Un IDE lo maneja desde su propio mapa de
teclas, su propio menú o su propio servidor de lenguaje; el componente es solo lo que lo dibuja.

```csharp
var editor = new CodeEditorController(text, CodeLanguages.CSharp);

editor.Type('(');                 // se autocierra, el caret aterriza dentro
editor.InsertNewLine();           // hereda la indentación, abre un bloque, suelta la llave de cierre
editor.Indent();                  // caret → siguiente parada de tabulación; selección → toda línea
editor.ToggleLineComment();       // ⌘/ agrega, o quita cuando todas las líneas ya lo están
editor.JoinLines();               // ⌃J: la línea siguiente se une, sin su indentación
editor.MoveLines(CodeDirection.Backward);
editor.AddCursor(CodeDirection.Forward);  // ⌥⌘↓: un caret debajo de cada caret
editor.AddNextOccurrence();       // ⌘D: la palabra, luego su siguiente aparición
editor.InsertSnippet(CodeSnippet.Parse("Log($1);$0"));  // Tab recorre sus paradas
editor.Move(CodeMotion.Line, CodeDirection.Forward, extend: true);
editor.Undo();  editor.Redo();
editor.MatchingBracket(editor.Caret);
editor.Apply(range, "renamed");   // un refactor: se deshace como cualquier cosa tecleada
```

### Los comportamientos que vienen gratis

- **Pares**: una llave de apertura se cierra sola; teclear la mitad de cierre sobre el gemelo
  autoinsertado lo salta en vez de doblarlo; borrar la mitad de apertura se lleva el cierre con ella;
  una comilla dentro de una palabra se queda apóstrofo (`don't`).
- **Indentación**: una línea nueva hereda la indentación actual y gana un nivel después de `{`; Enter
  entre `{}` abre el bloque y suelta el cierre a su propia línea; una llave de cierre tecleada donde
  solo hay indentación delante retrocede un nivel, al bloque que cierra; Backspace en el blanco
  inicial quita un paso entero; Tab va a la **siguiente parada**, no a un número fijo de espacios.
- **Una selección sobrevive a su edición**: Tab, `⇧`Tab y `⌘/` dejan seleccionadas las líneas que
  indentaron o comentaron, así que volver a pulsar hace lo mismo otra vez.
- **Líneas** (*Desde 0.2.0-preview.66*): ⌥↑ y ⌥↓ mueven las líneas que toma la selección más allá de
  la línea de al lado, con la selección y con un problema que tengan, ya que la línea que pasan es la que
  se escribe de nuevo; ⇧⌥↑ y ⇧⌥↓ las copian encima o debajo de sí mismas; ⇧⌘K las
  borra; ⌘↩ y ⇧⌘↩ abren una línea debajo o encima de la del caret desde cualquier punto de ella,
  indentada como indenta Enter. ⌃J las une, o la línea del caret con la siguiente, como las une VS
  Code: los espacios y tabuladores del inicio de la línea siguiente se van, y un espacio une las dos
  salvo que la primera esté vacía o ya termine en un espacio o un tabulador, que se reducen a ese único
  espacio (un espacio de no separación es texto). Las ordenaciones,
  `CodeCommand.SortLinesAscending` y `SortLinesDescending`, no tienen tecla, como en VS Code, y se
  ejecutan desde un menú o una paleta con `Execute`: ordenan sin distinguir mayúsculas de minúsculas,
  luego por unidad de código, igual en los dos destinos, lo que la intercalación de una cultura no
  sería. Cada operación es un paso de deshacer, y deshacer y rehacer devuelven la selección con las
  líneas. Una selección que termina en la columna 0 no toma esa línea, la regla que siguen Tab y ⌘/,
  y una unión sí la toma, como la de VS Code.
- **Varios carets** (*Desde 0.2.0-preview.66*): ⌥⌘↑ y ⌥⌘↓ añaden un caret encima o debajo de cada caret,
  ⌘D selecciona la palabra en el caret y luego añade su siguiente aparición entera, ⇧⌘L selecciona todas
  las apariciones, ⌥ y una pulsación añade un caret o quita uno, y ⇧⌥ y un arrastre seleccionan una
  columna. Cada comando actúa entonces en todos los carets como un solo paso de deshacer: teclear, borrar,
  Enter, Tab y ⌘/, las operaciones de línea (los carets en líneas que se tocan se mueven como un bloque),
  un pegado (una línea por caret va una línea a cada uno, cualquier otro texto entero a todos) y una
  completion aceptada. Los carets que se encuentran se vuelven uno, como VS Code une sus cursores, y el
  primario es el último colocado, como el de Rider: el que se trae a la vista y el que Escape conserva.
  `Selections` lee y coloca todos, el primario primero. Un método de entrada compone en el primario, y lo
  que confirma se teclea en todos los carets.
- **Movimiento**: una tirada de ↓ por líneas irregulares recuerda la columna de la que empezó; los
  pasos de palabra paran donde pararía un lector; un → simple colapsa una selección a su borde.
- **Deshacer**: una tirada de tecleo es **un** paso; mover el caret termina la tirada; teclear sobre
  una selección es un paso con lo que la reemplazó, y un pegado es un paso propio; una edición nueva
  mata la rama de rehacer.

### Eventos

```csharp
editor.Changed += change => { /* dirty flag, language server, diff */ };
editor.SelectionChanged += range => { /* status bar: Ln 12, Col 4 */ };
```

`Changed` lleva el `CodeChange`: las ediciones que hizo un cambio, en el orden en que las hizo, cada una
un `CodeEdit` con su rango, texto quitado, texto insertado y la selección en cada lado
(*Desde 0.2.0-preview.66*). Un IDE se suscribe a
**ediciones, no a pulsaciones**, porque un pegado y un refactor son ediciones que nadie tecleó. Deshacer y
rehacer también disparan las ediciones que hicieron (*Desde 0.2.0-preview.65*), y un cambio sin
ediciones, `Replaced`, significa solo un documento reemplazado entero; `edit.Carry(range)` dice dónde
queda un rango después de una edición, la regla con la que viajan los propios problemas del editor. Un
comando que edita en más de un lugar, una línea movida, es un paso de deshacer con varios reemplazos, oído
como un solo cambio una vez hechos todos, cada rango donde los anteriores dejaron el texto, como los
cambios de contenido de un servidor de lenguaje, y deshacer y rehacer se oyen igual. El documento ya es el
resultado del cambio cuando se oye, así que un oyente lleva sus rangos por todas las ediciones antes de
leer el texto, y un rango que reporta mientras oye el cambio queda donde lo reportó. Un cambio que un
oyente hace mientras oye otro se hace sobre el texto que aquel dejó, y todo oyente lo oye después de él.
`CodeHistory.Record` recibe un `CodeStep`, las ediciones de un paso y todas las selecciones a cada lado de ellas, y `Undo` y `Redo` devuelven los reemplazos que hicieron y las selecciones que repusieron (*Desde 0.2.0-preview.66*). El texto insertado es el texto que el documento contiene, con sus líneas cortadas donde el
documento las corta: un pegado que llevaba CR o CRLF llega con LF, y el deshacer después restaura el
documento exactamente.

## Puntos de extensión para un IDE

Estos son contratos que implementa la **app**; el trabajo del editor es colocar lo que devuelven.

```csharp
public interface ICodeCompletionProvider
{
    IReadOnlyList<char> TriggerCharacters => [];
    Task<CodeCompletionList> CompleteAsync(CodeDocument document, CodePosition position,
        CodeCompletionContext context, CancellationToken cancellation);
    Task<CodeCompletionItem> ResolveAsync(CodeCompletionItem item, CancellationToken cancellation) =>
        Task.FromResult(item);
}

public interface ICodeDiagnosticProvider { Task<IReadOnlyList<CodeDiagnostic>> DiagnoseAsync(…); }
public interface ICodeHoverProvider   { Task<CodeHover?> HoverAsync(…); }
public interface ICodeSignatureProvider { Task<CodeSignatureHelp?> SignatureHelpAsync(…); }
public interface ICodeFoldProvider    { Task<IReadOnlyList<CodeFold>> FoldsAsync(…); }
```

Asíncronos porque la respuesta normalmente cruza una frontera de proceso, y un editor que se bloquea
en ella es un editor que tartamudea. `IndentationFoldProvider` es el proveedor de pliegues por
defecto: funciona para todo lenguaje, incluidos los que nadie escribió un parser.

Datos que una app entrega por fotograma:

| Tipo | Para |
|---|---|
| `CodeDiagnostic` | La onda bajo el código, la marca en el margen, el mensaje de la tarjeta **y** la fila en la lista de problemas. Un solo record, `Range` + `Severity` + `Message` (+ `Code`, `Source`). Vea [Los problemas y la tarjeta](#los-problemas-y-la-tarjeta). |
| `CodeDecoration` | Cualquier marca extra sobre un rango: coincidencias de búsqueda, el símbolo bajo el caret, una llave emparejada, un trozo de diff. `Highlight`/`Squiggle`/`Outline`/`Strike`. |
| `CodeGutterMarker` | Puntos de ruptura, estado de git, la sentencia en la que un depurador se detuvo. |

## Completación

*Desde **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="sealed class CodeCompletion" src="src/eQuantic.UI.Code" -->

`CodeEditorController.Completion` es la completación del editor: los proveedores a los que pregunta,
y la lista mientras una está abierta, como un modelo que una prueba maneja con pulsaciones y que
cualquier host dibuja. `CodeEditor` dibuja la lista ([abajo](#la-lista-que-dibuja-codeeditor)); un
IDE que dibuja la suya lee `IsOpen`, `IsLoading`, `Items`, `Selected` y `Start`, y escucha `Changed`.

```csharp
var editor = new CodeEditorController(source, CodeLanguages.CSharp);
editor.Completion.Providers.Add(languageService);                   // lo que un IDE sabe
editor.Completion.Providers.Add(new CodeKeywordCompletionProvider()); // las palabras del lenguaje
editor.Completion.Providers.Add(new CodeWordCompletionProvider());    // las palabras ya en el archivo
```

Un controlador empieza **sin** proveedor, y sin ninguno no se abre lista y ninguna tecla va a una: una
lista que nada dibuja nunca debe tomar Enter. `CodeEditor` entrega a su controlador las palabras del
lenguaje y las del documento salvo que se le diga otra cosa (`Completions`).

`CodeWordCompletionProvider` responde antes de que la pulsación retorne, así que lee primero las
líneas más cercanas al caret, y no más de 50.000 caracteres de ellas, la línea propia del caret
alrededor del caret: una palabra empezada cuesta lo mismo en un archivo de cualquier largo, y lo que
un archivo largo (o una línea minificada) deja fuera es lo que queda más lejos de la palabra que se
teclea.

### Cuándo pregunta

Una lista pregunta a sus proveedores **una vez**, cuando empieza una palabra, y filtra lo que
respondieron en cada pulsación posterior, aquí y de inmediato: a un servicio de lenguaje se le
pregunta por palabra, nunca por tecla.

| Qué | Pregunta a | Para la palabra que empieza |
|---|---|---|
| Uno de los `TriggerCharacters` de un proveedor (el `.` tras un nombre) | ese proveedor solo | después del carácter |
| Una palabra empezada al teclear, fuera de un comentario o una cadena, y que no es un número | todo proveedor | al inicio de la palabra |
| ⌃Espacio (Ctrl+Espacio en Windows y Linux) | todo proveedor | en la palabra antes del caret, o en el caret |

A un proveedor que responde `IsIncomplete` se le pregunta otra vez cuando la palabra cambia, con el
disparador `Incomplete`; los demás conservan sus respuestas mientras la palabra crece. Una respuesta completa vale para
las palabras que extienden la palabra pedida, y solo para ellas: cuando el cursor vuelve antes de esa palabra,
se le pregunta otra vez al proveedor por la palabra tal como está, con el disparador con el que se abrió la lista. Una respuesta que llega después de que su
palabra fue dejada, o después de una petición más nueva, se descarta, y el token de su petición se
cancela. Una respuesta que termina en otro hilo se aplica en el hilo de UI, como lo hace `SetState`.

Cada proveedor responde por su cuenta (*Desde 0.2.0-preview.66*). Cada respuesta se muestra al
llegar, listada en el orden de `Providers` sea cual sea el orden en que llegan las respuestas, y la
entrada seleccionada sigue seleccionada. La lista solo se cierra por falta de entradas cuando todos los
proveedores preguntados han respondido, y `IsLoading` es verdadero mientras alguno sigue sin responder.
Preguntar otra vez a un proveedor, tras una respuesta `IsIncomplete`, cancela su propia petición y
ninguna otra, así que la respuesta de un proveedor lento todavía llega. Una respuesta incompleta se pide otra vez cuando la palabra ya no es aquella por la que se
preguntó a su proveedor por última vez, así que una petición aún pendiente para una letra ya borrada
también se reemplaza, y una respuesta que retira todas las entradas que su proveedor ofreció las
quita al llegar, aunque otro proveedor siga sin responder. `Changed` avisa de que una lista se abrió
cuando sus peticiones ya salieron, así que `IsLoading` ya lo dice.

### Las teclas, mientras una lista se muestra

| Tecla | Hace |
|---|---|
| ↓ ↑ | Recorren la lista, en círculo de la última entrada a la primera. Con una sola entrada mostrándose, mueven el caret. |
| PageDown PageUp | Una página (`PageSize`), parando en cualquiera de los extremos. |
| Tab | Acepta la entrada seleccionada. |
| Enter | La acepta cuando eso cambia el texto; una palabra tecleada por completo termina su línea en su lugar. |
| Escape | Cierra la lista, y solo la lista: la trampa sobre Tab sigue armada y un diálogo alrededor del editor sigue abierto. |
| Un carácter de confirmación (`CommitCharacters`) | Acepta, y luego teclea el carácter: `Console.` toma `Console` y sigue a sus miembros. |

Toda otra tecla, ⌃Espacio y las propias de la lista entre ellas, vuelve a armar la trampa sobre Tab:
después de Escape, ⌃Espacio y Escape, Tab todavía indenta.

Aceptar escribe sobre la palabra tecleada, o sobre el rango propio del proveedor (`Replacing`), cuyo
final conserva su distancia al final de la línea: lo que se teclea o se borra en el caret lo mueve, y
un movimiento del caret no. Deja el caret después del texto, y es un paso de deshacer. La lista se
cierra cuando el caret deja la palabra (otra línea, antes de su inicio, una selección, un carácter que
termina una palabra), cuando el editor pierde el teclado y cuando su documento se reemplaza.

### Clasificación

`CodeFuzzyMatch` es el filtro, y es público para cualquier otra cosa que estreche mientras una persona
teclea: los caracteres del patrón en orden, dejando el caso aparte, el primero donde empieza una parte
de la palabra (`bc` encuentra `BarChart`, `col` encuentra `Column`, `lum` no encuentra nada), y la
mejor manera de poner uno sobre el otro, una tirada por encima de los mismos caracteres separados. Las
coincidencias iguales van por el `SortText` del proveedor, y luego por la etiqueta. Entre las mejores
coincidencias, se selecciona una entrada que un proveedor marca `Preselect`. Dos proveedores que
ofrecen una entrada (una etiqueta, un texto insertado) la listan una vez, como la copia del primer
proveedor que coincide con la palabra. Una entrada que inserta un snippet es otra entrada que la que
inserta texto, así que el `for` del lenguaje y un snippet llamado `for` aparecen los dos.

### Escribir un proveedor

```csharp
public sealed class ColumnNames(IReadOnlyList<string> columns) : ICodeCompletionProvider
{
    public Task<CodeCompletionList> CompleteAsync(CodeDocument document, CodePosition position,
        CodeCompletionContext context, CancellationToken cancellation) =>
        Task.FromResult(new CodeCompletionList(
            columns.Select(name => new CodeCompletionItem(name, CodeCompletionKind.Field)).ToList()));
}
```

Los contratos son los del Language Server Protocol, tipados, así que un cliente de LSP es un
adaptador: el disparador `Typing` del contexto es el `Invoked` de LSP, `IsIncomplete` su
`isIncomplete`, `Replacing` su rango de edición, `ResolveAsync` su `completionItem/resolve`, y el
token su `$/cancelRequest`. `CodeCompletionKind` tiene toda clase que tiene LSP.

El fallo de un proveedor es suyo: uno que lanza, cuya respuesta falla, o cuyo callback sobre el token
lanza cuando la lista lo cancela (una conexión que se cayó) se reporta por `Failed`, y la lista sigue
con lo que ofrecieron los demás. Ninguna pulsación falla por él. Una `OperationCanceledException` es la
cancelación propia de la petición solo cuando la lista la canceló, y el fallo del proveedor en caso
contrario.

### Snippets

*Desde **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="class CodeSnippet" src="src/eQuantic.UI.Code" -->

Una entrada puede insertar un snippet: texto con paradas de tabulación, escrito en la sintaxis de snippets
del Language Server Protocol, en la que se escriben los snippets de VS Code y los elementos de todo servidor
de lenguaje. `CodeSnippet.Parse` la lee y nunca falla: lo que no es sintaxis es texto, como lo lee VS Code.

| Sintaxis | Qué es |
|---|---|
| `$1`, `${1}` | una parada |
| `${1:nombre}` | un placeholder, seleccionado cuando se llega a su parada; los placeholders se anidan |
| `${1\|uno,dos\|}` | una elección: sus opciones aparecen como lista en la parada |
| `$0` | la parada final; sin ella, el final del snippet |
| una parada escrita dos veces | un espejo, que se escribe con su parada |
| `$TM_SELECTED_TEXT`, `$TM_CURRENT_LINE`, `$TM_CURRENT_WORD`, `$TM_LINE_INDEX`, `$TM_LINE_NUMBER` | las variables; `${NOMBRE:defecto}` le da a una un valor por defecto, y una desconocida es un placeholder con su nombre |

```csharp
// Una entrada que inserta uno, desde el proveedor de la propia app o el adaptador de un servidor de lenguaje:
new CodeCompletionItem("for", CodeCompletionKind.Snippet)
{
    Snippet = CodeSnippet.Parse("for (var ${1:i} = 0; $1 < ${2:count}; $1++)\n{\n\t$0\n}"),
};

// Snippets con nombre, como los lista un archivo de snippets de VS Code:
editor.Completion.Providers.Add(new CodeSnippetCompletionProvider(
[
    new CodeSnippetDefinition("for", "for (var ${1:i} = 0; $1 < ${2:count}; $1++)\n{\n\t$0\n}", "A loop"),
]));

// Un comando de la propia app, el botón de una barra de herramientas:
editor.InsertSnippet(CodeSnippet.Parse("Console.WriteLine($1);$0"));
```

Una vez insertado, un snippet es una sesión, `editor.Snippet`, como la de VS Code:

- Tab va a la siguiente parada y ⇧Tab a la anterior, con cada lugar donde está escrita la parada
  seleccionado con ella: un espejo es un caret, así que lo que se escribe en la parada se escribe en cada uno.
  Llegar a la parada final termina la sesión, y también Escape, un deshacer y un caret que sale del snippet. ⇧Tab en la
  primera parada desindenta.
- La parada donde están los carets incluye lo que se escribe en sus bordes, y las demás no: escribir al final
  de `${1:a}` junto a `$2` alarga la primera y deja la segunda después de lo escrito.
- Una parada anidada en un placeholder sobre el que se escribió desaparece.
- Una elección muestra sus opciones como lista en la parada, todas mientras el placeholder está
  seleccionado, y la elegida se escribe en cada lugar donde está escrita la parada.
- Con varios carets, entra una copia en cada uno, y una parada se escribe en todas las copias a la vez.
- Cada línea después de la primera toma la indentación de la línea donde se inserta el snippet, y un tab al
  inicio de una línea es el paso de indentación del lenguaje.
- Los placeholders se resaltan con el tono informativo del tema, en la web y en Photon.

Un adaptador LSP convierte un elemento cuyo `insertTextFormat` es `Snippet` en `Snippet = CodeSnippet.Parse(insertText)`.
Una transformación (`${1/(.*)/${1:/upcase}/}`) se lee y se descarta: su parada entra como entraría sin ella.

### La lista que dibuja `CodeEditor`

*Desde **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="ICodeCompletionProvider>? Completions" src="src/eQuantic.UI.Components" -->

Mientras su completación muestra una lista, `CodeEditor` la dibuja en la palabra que completa, por la
superficie de código y en las coordenadas propias del código, así que la lista se mueve con el código
a medida que el código se desplaza.

```csharp
new CodeEditor(source, "csharp")
{
    Height = SizeValue.Fill,
    // De qué completa, en este orden. Null, el valor por defecto, son las palabras del lenguaje y
    // las del documento; una lista vacía es ninguna completación.
    Completions = [languageService, new CodeKeywordCompletionProvider(), new CodeWordCompletionProvider()],
}
```

Un editor de solo lectura no completa nada, se le dé lo que se le dé, y volver un editor de solo
lectura cierra la lista que muestra y descarta una respuesta todavía en camino. El editor entrega los
proveedores a su controlador una vez, y otra vez solo cuando la lista contiene otros proveedores (una
lista que el padre cambió en el sitio incluida), así que un padre que reconstruye con los mismos no
cambia nada, y una lista que ya se muestra sigue con los proveedores con los que se pidió. Saca solo
lo que puso: un proveedor que una app agregó a `Editor.Completion.Providers` ella misma se queda al
lado de ellos.

- **Dónde se para.** Una línea debajo de la palabra, con sus etiquetas alineadas con lo que se tecleó.
  Cuando una página de filas no cabe debajo dentro del viewport del editor y cabe arriba, se para
  sobre la línea; cuando ninguno de los dos lados aguanta una página, toma el más holgado y muestra
  tantas filas como caben, nunca menos de una. Su borde derecho se queda dentro del viewport. Un
  editor que se ajusta a su código tiene la altura del código como viewport, así que un editor de dos
  líneas muestra una lista corta; el código de un editor acotado llena su viewport, así que un archivo
  corto en un panel alto tiene el espacio del panel.
- **Qué dice una fila.** Las filas son las líneas propias del código, la altura de línea del editor en
  su tipografía de código: la clase de la entrada como una letra, en el color que el código da a lo que
  nombra, su etiqueta con lo que la palabra coincidió en el color de acento, y su detalle, atenuado. La
  entrada seleccionada está lavada, y su documentación se muestra bajo la lista (sobre ella, cuando la
  lista se para encima de la línea) en cuanto su proveedor la resolvió, como hasta cuatro líneas de
  texto plano. Toma el espacio que las filas dejan en ese lado y no más, tantas de sus líneas como
  caben o ninguna: las filas nunca le ceden, así que la lista no salta a medida que la selección se
  mueve entre entradas con y sin documentación. Una fila más larga que la lista corta primero su
  detalle y después su etiqueta, cada uno terminando en puntos suspensivos, contando las celdas que la
  rejilla del código da a cada carácter (un carácter ancho o un emoji toma dos) y nunca cortando
  dentro de uno, y su nombre para la tecnología asistiva conserva los dos enteros.
- **Una página.** La lista muestra hasta doce filas y construye solo esas, la primera siguiendo a la
  selección más allá de cualquiera de los extremos. PageUp y PageDown avanzan por las filas
  mostradas, y una marca a la derecha dice dónde está la página en el conjunto.
- **Una presión** sobre una fila la acepta, y el teclado se queda en el código
  (`Pressable.CanRequestFocus`). Una presión en la lista que ninguna fila toma no mueve ningún caret.
- **Tecnología asistiva.** En la web la lista es el listbox del input de código: mientras se muestra,
  el input dice `aria-autocomplete="list"`, nombra la lista en `aria-controls` y la opción seleccionada
  en `aria-activedescendant`. En Photon las filas se anuncian como opciones después del campo de
  código, la seleccionada seleccionada.

| Letra | Clases |
|---|---|
| `m` | método, función, constructor |
| `v` | campo, variable |
| `p` | propiedad |
| `e` | evento |
| `C` `S` `I` `E` `T` `N` | clase, struct, interfaz, enum, parámetro de tipo, módulo |
| `c` | constante, miembro de enum |
| `#` | valor, unidad, color |
| `k` | palabra clave |
| `s` | fragmento |
| `o` | operador |
| `r` `f` `d` | referencia, archivo, carpeta |
| `a` | texto (una palabra del documento) |

Cercado, a propósito: una rueda sobre la lista desplaza el código y no la lista, que recorren las
flechas y las teclas de página; y la documentación es texto plano hasta que la tarjeta de hover
renderice Markdown.

## Los problemas y la tarjeta

*Desde **0.2.0-preview.65***  <!-- eq:since 0.2.0-preview.65 symbol="class CodeDiagnostics" src="src/eQuantic.UI.Code" -->

Un editor muestra los problemas de su código, y explica aquello sobre lo que el puntero reposa. Dos
sesiones del controlador los guardan, como la completación es una:
`CodeEditorController.Diagnostics` (`CodeDiagnostics`) y `CodeEditorController.Hover`
(`CodeHoverSession`), conducidas por teclas, texto y punteros en una prueba sin pantalla. `CodeEditor`
dibuja las dos.

```csharp
new CodeEditor(source, "csharp")
{
    Height = SizeValue.Fill,
    Diagnostics = lastBuild.Problems,      // lo que la app sabe: la salida de un build, un análisis
    DiagnosticProviders = [_analyzer],     // consultados mientras el texto cambia
    HoverProviders = [_languageService],   // lo que explica el código
}
```

### Los problemas

- **Dos fuentes, una lista.** Los problemas que la app informa (`Diagnostics`, o `Report` en la sesión)
  y la última respuesta de cada proveedor se muestran juntos, en el orden del documento, el peor
  primero entre los que empiezan juntos. Un informe reemplaza solo lo que la app informó antes, y una
  respuesta solo lo que ese proveedor respondió antes. Un padre que reconstruye con otros problemas los
  entrega al editor que su posición conserva; los mismos problemas otra vez no cambian nada.
- **Consultados cuando la escritura se detiene.** Una edición reinicia una espera de `Delay` (500 ms);
  cuando termina, se consulta a cada proveedor sobre el documento tal como está. Sale una petición a
  la vez: la edición siguiente cancela su token, y una respuesta que llega después de una edición más
  nueva se descarta, haya respetado el proveedor el token o no. `Check()` consulta en el acto, lo que
  el editor hace cuando se le entregan sus proveedores. Un proveedor que lanza una excepción dispara
  `Failed`, y los problemas de los demás se siguen mostrando.
- **Un problema viaja con el texto del que trata.** Cada edición lleva cada problema a través de ella en el momento en que el documento la recibe, deshacer y rehacer incluidos, hasta que quien lo informó informe de nuevo: el texto escrito antes de
  él lo mueve, el texto escrito justo antes o justo después de él no está en él, y una reescritura de
  su texto sigue cubierta por él. Un documento reemplazado entero los descarta todos. Un problema informado en cualquier momento describe el texto tal como está entonces, incluido uno que un oyente informa mientras oye un cambio (*Desde 0.2.0-preview.66*). `CodeEdit.Carry(range)` es la misma regla, pública, para cualquier otra cosa que un IDE guarde sobre
  el texto.
- **Dibujado en su gravedad.** Un error, una advertencia y una información son una onda bajo su rango,
  en el color destructivo, el de advertencia y el de información; una pista son tres puntos bajo sus
  primeros caracteres, atenuados (`CodeDecorationKind.Dots`). Un problema sin ancho se dibuja bajo el
  carácter donde está. El margen marca cada línea que tiene un error o una advertencia, decidiendo el
  peor, salvo que el marcador propio de la app esté en esa línea.
- **F8 y Shift+F8** ponen el caret al principio del problema siguiente o del anterior, dando la vuelta
  en cualquier extremo, y muestran su tarjeta. Son del editor solo mientras tiene un problema.
- **Solo se anuncia un cambio.** `Changed` se dispara cuando los problemas difieren de los que había.
  Un proveedor se conoce por su referencia, como un controlador, así que guárdelo en un campo: uno
  creado en `Build` es un proveedor nuevo en cada build, y se consulta otra vez en el acto.

```csharp
public sealed class TodoFinder : ICodeDiagnosticProvider
{
    public Task<IReadOnlyList<CodeDiagnostic>> DiagnoseAsync(CodeDocument document,
        CancellationToken cancellation)
    {
        var found = new List<CodeDiagnostic>();
        for (var line = 0; line < document.LineCount; line++)
        {
            var at = document.Line(line).IndexOf("TODO", StringComparison.Ordinal);
            if (at < 0) continue;
            found.Add(new CodeDiagnostic(new CodeRange(new CodePosition(line, at), new CodePosition(line, at + 4)),
                "Something is left to do.", CodeDiagnosticSeverity.Information) { Source = "todo" });
        }
        return Task.FromResult<IReadOnlyList<CodeDiagnostic>>(found);
    }
}
```

### La tarjeta

- **Un puntero en reposo.** Reposar sobre un carácter durante `Delay` (300 ms, el
  `editor.hover.delay` de VS Code) muestra la tarjeta de la palabra que tiene debajo, o del problema
  que tiene debajo fuera de toda palabra. Un puntero que pasa no consulta nada, y uno que arrastra
  tampoco. Más allá del final de una línea, en el margen y bajo la última línea el puntero no está
  sobre ningún carácter, y una tarjeta que mostró se cierra.
- **Lo que contiene.** Los problemas informados donde se pidió, el peor primero, cada uno con la marca
  de su gravedad, su mensaje y, atenuados, su origen y su regla; después lo que respondieron los
  proveedores, una firma en la fuente del código y su texto, en el orden de `Providers`. Se muestra en
  cuanto hay algo que mostrar y crece a medida que llegan las respuestas siguientes; una respuesta para
  una palabra que el puntero dejó se descarta. Los problemas son los que hay ahí ahora: uno informado
  después de que la tarjeta apareció entra en ella, y uno retirado sale de ella, y la tarjeta se cierra
  cuando no queda nada.
- **Dónde se coloca.** Encima de la línea que explica, con su borde izquierdo en el de la palabra, y
  debajo de la línea cuando la vista no tiene espacio encima; dentro de la vista en horizontal, por
  mucho que el código se deslice. Es tan ancha como su línea más larga, hasta 80 columnas y la vista,
  y cada texto se parte en ocho líneas como mucho.
- **Cómo se cierra.** Se queda mientras el puntero está en la palabra o en la propia tarjeta: un
  puntero sobre la tarjeta es de la tarjeta, y una presión ahí no mueve ningún caret. Se cierra cuando
  el puntero reposa en otro sitio o sale del editor, con Escape (que la tarjeta toma antes que nada
  alrededor del editor, llevándose una lista pedida que aún no se muestra), con una presión en el código, y cuando la lista de completación se abre: una
  sola cosa a la vez se coloca sobre el caret.
- **El teclado.** ⌘K ⌘I (Ctrl+K Ctrl+I) muestra en el acto la tarjeta del caret, y F8 la tarjeta del
  problema al que fue. Una tarjeta que pidió el teclado se queda mientras el puntero pasa, se cierra
  cuando el caret se mueve o el texto cambia, y es una live region educada en los dos destinos, así que
  un lector de pantalla dice lo que trajo la tecla; una tarjeta que pidió el puntero no lo es, porque
  un puntero en reposo no le pide a nadie que hable.

```csharp
public sealed class Summaries(IReadOnlyDictionary<string, string> summaries) : ICodeHoverProvider
{
    public Task<CodeHover?> HoverAsync(CodeDocument document, CodePosition position,
        CancellationToken cancellation)
    {
        var word = document.WordAt(position);
        var name = document.TextIn(word);
        return Task.FromResult(summaries.TryGetValue(name, out var text)
            ? new CodeHover(word, text) { Signature = $"class {name}" }
            : null);
    }
}
```

La tarjeta es una nota de la superficie de código (`CodeSurface.Notes`), dibujada sobre el código y el
caret en las coordenadas propias del código, como la lista de completación son sus opciones, así que
se mueve con el código. La pantalla `/code` del sample del dashboard tiene las dos: un campo mal
escrito es un error, y corregirlo le quita la onda.

Cercado, a propósito: la tarjeta no toma el teclado, así que una respuesta larga se corta en vez de
desplazarse; su texto es plano hasta que renderice Markdown; y el panel de problemas de un IDE es de
la propia app, sobre `Diagnostics.Items` y `Diagnostics.Changed`.

## Ayuda de firma

*Desde **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="class CodeSignatureHelpSession" src="src/eQuantic.UI.Code" -->

Mientras se escribe una llamada, un panel sobre la línea del caret muestra la firma a la que se llama
y marca el argumento en el que está el caret, como las sugerencias de parámetros de VS Code.
`CodeEditorController.SignatureHelp` (`CodeSignatureHelpSession`) lo guarda, conducido por teclas y
texto en una prueba sin pantalla, y `CodeEditor` lo dibuja.

```csharp
new CodeEditor(source, "csharp")
{
    Height = SizeValue.Fill,
    SignatureProviders = [_languageService],   // what explains the calls
}
```

- **Cuándo se abre.** Escribir uno de los `TriggerCharacters` de un proveedor (`(` por defecto)
  pregunta a todo proveedor, como hace VS Code (el carácter dice cuándo preguntar, y cada
  proveedor lee la llamada por su cuenta), y ⇧⌘Espacio (Ctrl+Mayús+Espacio) pregunta a todo
  proveedor en el caret. Un editor sin proveedor no toma ninguna de las dos teclas y no pregunta nada.
- **Mientras se muestra.** Cada edición y cada movimiento del caret preguntan otra vez tras `Delay`
  (120 ms, el de VS Code), y uno de los `RetriggerCharacters` de un proveedor (`,` por defecto)
  pregunta en el acto. Hay una petición a la vez, y una respuesta que llega después de una más nueva se
  descarta. Se pregunta a todos los proveedores a la vez, y el panel muestra la primera respuesta, en el
  orden de `Providers`, que trae una firma, así que un proveedor lento no retiene a ningún otro. Un
  proveedor que lanza una excepción dispara `Failed`.
- **El proveedor decide.** Su respuesta (`CodeSignatureHelp`) dice qué firma vale (`ActiveSignature`)
  y en qué argumento está el caret (`ActiveParameter`, o el de una firma), un argumento con nombre
  incluido; el editor no cuenta comas. Una respuesta sin firma cierra el panel, y así se cierra cuando
  el caret sale de la llamada. `CodeSignatureContext` dice por qué se preguntó al proveedor (`Trigger`,
  `Character`), si se muestra un panel (`IsRetrigger`) y qué muestra (`Active`).
- **Las teclas.** Con más de una firma, ↓ y ↑ las recorren, dando la vuelta en los extremos, y ⌥↓ y ⌥↑
  (Alt+↓, Alt+↑) hacen lo mismo junto a una lista de completación, que se queda con las flechas solas mientras liste más de
  una entrada, como la de VS Code.
  La elección se mantiene mientras la llamada tenga tantas firmas. Con una sola firma, o mientras una
  tarjeta oculta el panel, las flechas mueven el caret y ⌥↑ y ⌥↓ las líneas
  (*Desde 0.2.0-preview.66*). Escape cierra el panel, después de una lista y
  de una tarjeta, que cierra primero, llevándose una lista pedida que aún no se muestra, y Tab sigue
  sangrando. El teclado al salir, otro documento y los proveedores retirados también lo cierran.
- **Dónde se coloca.** Encima de la línea del caret, con su borde izquierdo en el caret, y debajo de la
  línea cuando la vista no tiene espacio encima. Con una lista de completación abierta se coloca al
  otro lado de la línea, para que se vean las dos, y no se dibuja cuando ese lado no tiene espacio. Una
  tarjeta de hover lo oculta sin cerrarlo.
- **Lo que muestra.** La etiqueta de la firma en la fuente del código, el argumento en el que está el
  caret en el color de acento (la etiqueta de cada parámetro encontrada en la de la firma, en orden y
  como palabra entera) y, con sobrecargas, cuál se muestra de cuántas (`2/3`); después la etiqueta y la
  documentación del parámetro; después la documentación de la firma. Es una live region educada en los
  dos destinos.

```csharp
/// <summary>The calls to Add, in miniature: a real app hands its language service.</summary>
public sealed class AddCalls : ICodeSignatureProvider
{
    private static readonly CodeSignature Add = new("void Add(decimal amount, string note)")
    {
        Documentation = "Adds an amount to the total.",
        Parameters =
        [
            new CodeSignatureParameter("decimal amount") { Documentation = "More than zero." },
            new CodeSignatureParameter("string note"),
        ],
    };

    public Task<CodeSignatureHelp?> SignatureHelpAsync(CodeDocument document, CodePosition position,
        CodeSignatureContext context, CancellationToken cancellation)
    {
        var text = document.Line(position.Line);
        var before = text[..Math.Min(position.Column, text.Length)];
        var open = before.LastIndexOf("Add(", StringComparison.Ordinal);
        // Outside a call to Add, or past its closing parenthesis: no signature, and the panel closes.
        if (open < 0 || before.IndexOf(')', open) >= 0) return Task.FromResult<CodeSignatureHelp?>(null);
        var argument = before[open..].Count(c => c == ',');
        return Task.FromResult<CodeSignatureHelp?>(new CodeSignatureHelp([Add]) { ActiveParameter = argument });
    }
}
```

El panel es una nota de la superficie del código, como la tarjeta, así que se mueve con el código. La
pantalla `/code` del sample del dashboard explica las llamadas del libro contable (`LedgerSignatures`), y lee una cadena, un carácter o un
comentario por los tokens de C# del propio SDK (`CodeHighlighter.TokensFor`), donde una coma o un
paréntesis no separa nada: escriba en ella `Add(`, o `new Invoice(`.

Acotado, a propósito: la documentación es texto plano hasta que el panel renderice Markdown; un
parámetro es su etiqueta, encontrada en la de la firma, donde LSP también admite los offsets de la
etiqueta, que un adaptador convierte en el texto que cubren; y las sobrecargas se recorren con las
teclas, sin flechas dibujadas en el panel para pulsar.

## Ir a una línea, a un símbolo, y volver

*Desde **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="class CodeGoTo" src="src/eQuantic.UI.Code" -->

`⌃G` (Ctrl+G) y `⇧⌘O` (Ctrl+Shift+O) abren un campo sobre la parte de arriba del código, como el quick input
de VS Code está sobre su editor. `CodeEditorController.GoTo` (`CodeGoTo`) lo guarda, dirigido por teclas y
texto en una prueba sin pantalla, y su texto conserva los prefijos de VS Code: `:` va a una línea y `@` a un
símbolo, así que borrar uno y escribir el otro pasa de uno al otro.

- **Una línea** se lee como la lee VS Code: `40`, `40:5`, `40,5` o `40#5`, un número negativo contando desde
  el final, un número más allá de cualquier extremo la línea más cercana, y la columna una columna visible,
  donde un tab ocupa las celdas hasta su parada.
- **Un símbolo** es lo que declaran los proveedores de símbolos del editor, aplanado como lo aplana el outline
  de VS Code, cada uno con el nombre del símbolo que lo contiene. Lo que se escribe los filtra: la primera
  palabra contra el nombre y las demás contra el contenedor (`@add ledger`), en el orden del mismo comparador
  de la completion. Sin nada escrito, queda seleccionado el símbolo en el que está el caret, y ↑ ↓ y las
  teclas de página recorren la lista.
- **El código sigue lo que se lee**: se centra en la línea o el símbolo, cuyas líneas se resaltan, y el caret
  se queda donde estaba. Entrar va allí y devuelve el teclado al código, y Escape devuelve la vista
  exactamente como estaba. Un clic en el código cierra el campo donde está la vista y cae donde se apuntó, como
  un clic en el editor de VS Code esconde su quick input.

Los símbolos vienen de `ICodeSymbolProvider`, con la forma del `textDocument/documentSymbol` de LSP, así que un
adaptador mapea `range`, `selectionRange`, `kind` y la marca de obsoleto uno a uno:

```csharp
public sealed class Outline : ICodeSymbolProvider
{
    public Task<IReadOnlyList<CodeSymbol>> SymbolsAsync(CodeDocument document, CancellationToken cancellation) =>
        Task.FromResult<IReadOnlyList<CodeSymbol>>(
        [
            new CodeSymbol("Ledger", CodeSymbolKind.Class, wholeClass, whereItsNameIs)
            {
                Children = [new CodeSymbol("Balance", CodeSymbolKind.Method, wholeMethod, whereItsNameIs)],
            },
        ]);
}

new CodeEditor(source, "csharp") { SymbolProviders = [_outline] };   // guardado en un campo, como todo proveedor
```

**La lista de saltos.** Todo movimiento del caret lo oye `CodeEditorController.JumpList`, con las reglas del
historial de navegación de VS Code: un movimiento de diez líneas o más es un lugar nuevo, uno más cercano
reemplaza el lugar que dejó, y un salto, una línea o un símbolo al que se fue, siempre es un lugar propio.
`⌃-` y `⌃⇧-` (Alt+← y Alt+→ en Windows y Linux) la recorren, un lugar fuera de la vista se centra, y se
guardan cincuenta lugares. Los lugares se llevan a través de cada edición, como los de Rider, así que una
línea insertada encima de uno no manda la vuelta a la línea que estaba allí.

**Revelar una posición.** `RevealInCenter(position)` y `RevealInCenterIfOutsideView(position)` traen una
posición al medio de la vista sin mover el caret, como los métodos del mismo nombre de Monaco. El editor
conoce la vista en la que se dibuja (`View`) y le pide que se desplace (`VerticalScroll`,
`HorizontalScroll`), y `CodeEditor` entrega los pedidos a sus vistas de desplazamiento, que van adonde pide un
`ScrollView.Request`, una vez por pedido: el `ScrollController.jumpTo` de Flutter, como dato.

Fuera, a propósito: los desplazamientos `::` y la agrupación por tipo `@:`, añadidos posteriores de VS Code;
un historial entre documentos, que pertenece a un IDE que guarda varios, como el de VS Code vive en su
workbench y no en Monaco; y el tachado de un símbolo obsoleto, que se dibuja con la tinta atenuada hasta que
el vocabulario tenga un tachado para texto.

## Definiciones y referencias

*Desde **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="class CodeDefinitions" src="src/eQuantic.UI.Code" -->

`F12` va adonde se define el nombre bajo el caret, `⌘F12` (Ctrl+F12) adonde se implementa, y `⇧F12` encuentra
dónde se usa, como los asocia VS Code. `GoToDeclaration` y `GoToTypeDefinition` también son comandos, a los que
VS Code no da tecla, para que el menú de una app los ejecute con `Execute`.

- **Una respuesta se visita**: el caret en su inicio, la línea traída cerca de la parte de arriba de la vista
  cuando está fuera de ella (un quinto de la vista encima, cinco líneas como mínimo, como VS Code revela adonde
  va), y el salto registrado en la lista de saltos, para que `⌃-` vuelva.
- **Varias se listan** en el campo de ir a, sobre el código: una fila por lugar, el texto de su línea con el
  nombre marcado, y su línea y columna. Se selecciona el lugar más cercano al caret, el código se centra en el
  seleccionado y sus líneas se resaltan, lo que se escribe filtra las filas por su texto, Enter va allí y
  Escape devuelve la vista exactamente.
- **Ninguna se dice** en una tarjeta junto al caret, con las palabras de VS Code ("No se encontró ninguna
  definición para 'amount'"), hasta que el caret se mueve, el texto cambia o se pulsa una tecla.
- **En la propia definición**, `F12` encuentra sus referencias, el comando alternativo de VS Code.
- **`F4` y `⇧F4` recorren los lugares de la última lista**, el siguiente y el anterior, con la lista abierta o
  no, cada uno un salto. Los lugares se llevan a través de cada edición, como los de la lista de saltos, así que
  corregir cada uso de un nombre, uno tras otro, sigue recorriendo los lugares correctos.

**`⌘` sobre un nombre** (Ctrl en Windows y Linux) pregunta dónde se define, y cuando un proveedor responde, el
nombre se subraya y el puntero se vuelve una mano; un clic allí va a la definición. Pulsar `⌘` con el puntero
quieto también muestra el enlace, y soltarlo, otra tecla, un arrastre, una edición o un desplazamiento lo
quitan. `⌥` y un clic siguen añadiendo un caret, en todos los destinos.

**Un lugar en otro documento es de la app.** El editor guarda un documento, así que una definición en otro
archivo dispara `OnOpenRequested` con su `CodeLocation`, y la app abre el archivo y pone el caret allí:

```csharp
new CodeEditor(source, "csharp")
{
    DefinitionProviders = [_names],   // kept in fields, as every provider is
    ReferenceProviders = [_names],
    OnOpenRequested = place => Open(place.Document!, place.Range.Start),
};
```

Las respuestas vienen de `ICodeDefinitionProvider` e `ICodeReferenceProvider`, con la forma de
`textDocument/definition` de LSP (con `declaration`, `typeDefinition` e `implementation`, los cuatro pedidos por
un método y distinguidos por `CodeDefinitionKind`) y de `textDocument/references`. Un `CodeLocation` es un
rango, y el documento en el que está, nulo para el del propio editor:

```csharp
public sealed class Names : ICodeDefinitionProvider, ICodeReferenceProvider
{
    public Task<IReadOnlyList<CodeLocation>> DefinitionsAsync(CodeDocument document, CodePosition position,
        CodeDefinitionKind kind, CancellationToken cancellation) =>
        Task.FromResult<IReadOnlyList<CodeLocation>>(
            [new CodeLocation(whereItIsDeclared), new CodeLocation(range) { Document = "src/Ledger.cs" }]);

    public Task<IReadOnlyList<CodeLocation>> ReferencesAsync(CodeDocument document, CodePosition position,
        CancellationToken cancellation) => Task.FromResult(everyUse);
}
```

Se consulta a todos los proveedores a la vez, sus respuestas se juntan en el orden del documento, cada lugar
una vez, y una respuesta que llega después de que el caret se movió o el texto cambió se descarta.
`RevealNearTopIfOutsideView(position)` es la revelación que usa una definición, para un comando de la propia app.

Fuera, a propósito: el peek de VS Code, un editor incrustado entre las líneas, donde la lista previsualiza en
el propio editor; el código de la definición en una tarjeta mientras se mantiene `⌘`; abrir al lado (`⌘⌥` y un
clic); y un historial entre documentos, que es de un IDE que guarda varios.

## Dónde está un nombre, y cómo renombrarlo

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class CodeRename" src="src/eQuantic.UI.Code" -->

Deja el caret quieto en un nombre y todos los demás lugares en los que está en el documento quedan resaltados, los
que lo escriben en un color distinto de los que lo leen. `F2` lo renombra: se abre un campo debajo del nombre, con
el nombre seleccionado dentro, Enter escribe el nuevo en todas partes, y Escape deja el texto como estaba.

- **Sin un servicio de lenguaje, responde el texto**: la misma palabra, completa y con las mismas mayúsculas, todo
  en un solo color. `HighlightOccurrences = false` apaga los resaltados.
- **Escribir quita los resaltados**, y vuelven cuando el caret se mueve otra vez. Las coincidencias de la búsqueda y
  los corchetes se dibujan por encima.
- **Renombrar es un solo paso de deshacer**, y `OnChanged` lo oye como oye una tecla. Un nombre que se deja como
  estaba, o en blanco, cierra el campo y no pregunta nada.
- **Lo que no se puede renombrar dice por qué** en una tarjeta en el caret, con las palabras del propio proveedor, y
  no se escribe nada.
- **`F2` solo es del editor cuando puede renombrar**: sin proveedor, o en un editor de solo lectura, la tecla sigue
  hacia tu app.

```csharp
new CodeEditor(source, "csharp")
{
    OccurrenceProviders = [_names],   // kept in fields, as every provider is
    RenameProviders = [_names],
    OnEditRequested = documents => Write(documents),
};
```

**Las ediciones en otros documentos son de la app.** El editor guarda un documento, así que escribe las ediciones de
ese y entrega las demás a `OnEditRequested`, todas en una llamada. Sin él esas ediciones se pierden, y el nombre se
renombra solo en este archivo.

Las dos respuestas tienen la forma del LSP (`textDocument/documentHighlight`, `prepareRename` y `rename`):

```csharp
public sealed class Names : ICodeOccurrenceProvider, ICodeRenameProvider
{
    public Task<IReadOnlyList<CodeOccurrence>?> OccurrencesAsync(CodeDocument document, CodePosition position,
        CancellationToken cancellation) =>
        Task.FromResult<IReadOnlyList<CodeOccurrence>?>(
            [new CodeOccurrence(declaration, CodeOccurrenceKind.Write), new CodeOccurrence(use, CodeOccurrenceKind.Read)]);

    public Task<CodeRenameTarget?> PrepareAsync(CodeDocument document, CodePosition position,
        CancellationToken cancellation) =>
        Task.FromResult<CodeRenameTarget?>(isDeclaredHere
            ? new CodeRenameTarget(document.WordAt(position))
            : CodeRenameTarget.Refused("A name of the framework cannot be renamed."));

    public Task<CodeRenameEdits?> RenameAsync(CodeDocument document, CodePosition position, string newName,
        CancellationToken cancellation) =>
        Task.FromResult<CodeRenameEdits?>(new CodeRenameEdits(
        [
            new CodeDocumentEdit([new CodeTextEdit(declaration, newName), new CodeTextEdit(use, newName)]),
            new CodeDocumentEdit([new CodeTextEdit(elsewhere, newName)]) { Document = "src/Ledger.cs" },
        ]));
}
```

Los proveedores se consultan uno a uno, en el orden en que los diste, y vale el primero que responde. Nulo dice "no
es mío" y deja el nombre al siguiente. Una respuesta que llega después de que el caret saliera del nombre, o de que
el texto cambiara, se descarta, y unas ediciones que se solapan o quedan fuera del documento no escriben nada.

Un editor tuyo sobre un `CodeEditorController` conduce las mismas dos sesiones. Dice que las dibuja
(`editor.Occurrences.Enabled`, `editor.Rename.HasField`), lee `editor.Occurrences.Items`, y llama a
`editor.Rename.Start()`, `Accept()` y `Close()`.

## Qué se puede hacer en el caret

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class CodeActions" src="src/eQuantic.UI.Code" -->

Una bombilla aparece junto a la línea del caret cuando tu servicio de lenguaje tiene algo que ofrecer ahí. Un toque en
ella, o `⌘.` (Ctrl+. en los demás sistemas), lista las acciones, con las correcciones primero, y la que elijas se escribe
como un solo paso de deshacer.

- **El teclado sigue en el código**: ↑ y ↓ recorren la lista, Enter ejecuta la acción y Escape cierra la lista.
  Cualquier otra tecla también la cierra, y hace lo que hace siempre.
- **Una acción que no se puede ejecutar sale atenuada y dice por qué**, y las flechas pasan de largo.
- **`⌘.` sin nada que ofrecer lo dice**, en una tarjeta en el caret.
- **La bombilla nunca tapa el código.** Ocupa la sangría de la línea, o el mismo lugar en una línea de al lado donde no
  hay nada escrito, o el final de la línea. Cuando ninguno de esos lugares está a la vista no se dibuja, y `⌘.` sigue
  respondiendo.
- **`⌘.` solo es del editor cuando alguien puede responder**: sin proveedor, o en un editor de solo lectura, la tecla
  sigue hacia tu app.

```csharp
new CodeEditor(source, "csharp")
{
    ActionProviders = [_fixes],       // kept in fields, as every provider is
    FormattingProviders = [_format],
    OnEditRequested = documents => Write(documents),
};
```

Un proveedor responde con `CodeAction`s, con la forma del LSP (`textDocument/codeAction` y `codeAction/resolve`):

```csharp
public sealed class Fixes : ICodeActionProvider
{
    public Task<IReadOnlyList<CodeAction>> ActionsAsync(CodeActionRequest request, CancellationToken cancellation)
    {
        var actions = new List<CodeAction>();
        foreach (var problem in request.Problems)   // what is reported under the caret or the selection
            if (problem.Code == "CS0103")
                actions.Add(new CodeAction("Change to '_amounts'")
                {
                    Kind = CodeActionKind.QuickFix,
                    IsPreferred = true,
                    Edits = [new CodeDocumentEdit([new CodeTextEdit(problem.Range, "_amounts")])],
                });
        actions.Add(new CodeAction("Extract method")
        {
            Kind = CodeActionKind.Extract,
            DisabledReason = request.Range.IsEmpty ? "Select the statements first" : null,
            Data = request.Range,                   // yours, handed back to ResolveAsync
        });
        return Task.FromResult<IReadOnlyList<CodeAction>>(actions);
    }

    public async Task<CodeAction> ResolveAsync(CodeAction action, CancellationToken cancellation) =>
        action with { Edits = await ExtractAsync((CodeRange)action.Data!, cancellation) };
}
```

Se consulta a todos los proveedores a la vez, cada vez que el caret se detiene, y la lista junta lo que responden: las
correcciones, después las acciones de los demás tipos, y dentro de un tipo las preferidas primero. Así que deja lo costoso
para `ResolveAsync`, que solo se llama para una acción elegida sin `Edits` y sin `Run`. `Trigger` dice si la persona lo
pidió (`Invoked`) o si el caret solo se detuvo (`Automatic`), de modo que una acción que no merece la bombilla puede
esperar a que la pidan.

`Run` es lo que hace tu app una vez escritas las ediciones: crear un archivo, o devolver un comando a tu servidor. Las
ediciones en otros documentos van a `OnEditRequested`, como las de renombrar, y unas ediciones que se solapan o quedan
fuera del documento no escriben ni ejecutan nada.

Un editor tuyo sobre un `CodeEditorController` conduce la misma sesión. Dice que la dibuja (`editor.Actions.Enabled`), lee
`IsOffering`, `Items`, `IsOpen` y `Selected`, y llama a `Show()`, `Open()`, `Accept()` y `Close()`.

## Formatear el código

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class CodeFormatting" src="src/eQuantic.UI.Code" -->

`⇧⌥F` (Shift+Alt+F) formatea el documento, y `⌘K ⌘F` (Ctrl+K Ctrl+F) la selección, o la línea del caret cuando no hay nada
seleccionado. Cada uno es un solo paso de deshacer, y las teclas solo son del editor cuando tiene un formateador y se puede
escribir en él.

El formateador es tuyo: un servidor de lenguaje, Roslyn, o una herramienta de línea de comandos.

```csharp
public sealed class Format : ICodeFormattingProvider
{
    public async Task<IReadOnlyList<CodeTextEdit>?> FormatAsync(CodeFormattingRequest request,
        CancellationToken cancellation)
    {
        if (request.Range is not null) return null;   // this one formats whole documents only
        var document = request.Document;
        var text = await FormatterAsync(document.Text, request.IndentWidth, cancellation);
        var last = document.LineCount - 1;
        var whole = new CodeRange(new CodePosition(0, 0), new CodePosition(last, document.Line(last).Length));
        return [new CodeTextEdit(whole, text)];
    }
}
```

- **Responde el texto entero formateado de nuevo, si es lo que da tu formateador.** El editor escribe solo lo que cambia,
  así que cada caret sigue en su código, los pliegues siguen plegados y la vista no se mueve.
- **Una lista vacía dice que el texto ya está formateado**, y no deja nada que deshacer. Nulo dice que no te toca a ti
  formatearlo, y se consulta al siguiente proveedor: se consultan uno a uno, y vale el primero que responde.
- **Una respuesta sobre un texto que ha cambiado desde entonces se descarta.**

Para formatear al guardar, llama a `editor.Formatting.Format()` en un controlador tuyo, y guarda cuando su `Changed` diga
que `IsFormatting` terminó.

## Un nombre en el color de lo que es

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class CodeSemanticTokens" src="src/eQuantic.UI.Code" -->

La gramática del editor colorea un nombre por cómo está escrito: una mayúscula es un tipo, y un nombre antes de un
paréntesis es una función. Un servicio de lenguaje sabe qué es cada nombre. Entrega el tuyo, y un tipo, un método, una
propiedad y un parámetro se distinguen de un vistazo, en la web y en Photon.

```csharp
new CodeEditor(source, "csharp")
{
    SemanticTokenProviders = [_meanings],   // kept in a field, as every provider is
};
```

Un proveedor responde dónde está cada nombre y qué es, como el `textDocument/semanticTokens` de LSP:

```csharp
public sealed class Meanings : ICodeSemanticTokenProvider
{
    public async Task<IReadOnlyList<CodeSemanticToken>?> TokensAsync(CodeDocument document,
        CancellationToken cancellation)
    {
        var tokens = new List<CodeSemanticToken>();
        foreach (var name in await NamesAsync(document.Text, cancellation))   // what your language server answers
            tokens.Add(new CodeSemanticToken(
                new CodeRange(new CodePosition(name.Line, name.Start), new CodePosition(name.Line, name.End)),
                KindOf(name.Type)));
        return tokens;
    }

    private static CodeTokenKind KindOf(string type) => type switch
    {
        "class" or "struct" or "interface" or "enum" or "type" or "typeParameter" => CodeTokenKind.Type,
        "method" or "function" or "macro" => CodeTokenKind.Function,
        "property" or "event" => CodeTokenKind.Property,
        "enumMember" => CodeTokenKind.Constant,
        "parameter" => CodeTokenKind.Parameter,
        "decorator" => CodeTokenKind.Attribute,
        "keyword" or "modifier" => CodeTokenKind.Keyword,
        "string" or "regexp" => CodeTokenKind.String,
        "number" => CodeTokenKind.Number,
        "comment" => CodeTokenKind.Comment,
        "operator" => CodeTokenKind.Operator,
        _ => CodeTokenKind.Plain,   // a local variable, a namespace
    };
}
```

- **Lo que no mencionas conserva el color de la gramática**, así que responde los nombres y deja el resto.
- **`Plain` también es una respuesta.** Dibuja un nombre en el color del propio texto donde la gramática lo tomó por otra
  cosa.
- **Los colores se quedan mientras la persona escribe.** Se mueven con el texto hasta tu próxima respuesta, y un nombre que
  se está escribiendo conserva el suyo.
- **Se te consulta cuando se abre un documento y 300 ms después de una edición**, una pregunta cada vez. Una respuesta
  sobre un texto editado desde entonces no se pierde: pasa por esas ediciones y se dibuja, y se te consulta de nuevo.
- **Vale el primer proveedor que responde.** Nulo dice que el documento no es tuyo, y se consulta al siguiente. Una lista
  vacía dice que no hay nada que colorear. Uno que lanza una excepción deja los colores como están, y
  `editor.SemanticTokens.Failed` lo avisa.

Un editor tuyo sobre un `CodeEditorController` tiene los colores en `Highlighter.TokensFor`, que ya dibuja. Añade tus
proveedores a `editor.SemanticTokens.Providers`, llama a `Check()`, y dibuja de nuevo cuando se dispare `Changed`.

### El color de un parámetro en tu tema

`CodeTokenKind.Parameter` es la clase que una gramática nunca encuentra. Un tema sin colores propios para el código lo saca
de su paleta, sin nada que escribir. Uno que responde `Code` lo dice como dice los demás:

```csharp
public ColorToken Code(CodeTokenKind kind) => kind switch
{
    CodeTokenKind.Parameter => _parameter,
    CodeTokenKind.Function => _function,
    // the kinds you already answer
    _ => TextPrimary,
};
```

## Lo que el código no dice

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class CodeInlayHints" src="src/eQuantic.UI.Code" -->

`Add(1, true)` no dice qué son el 1 y el true, y `var total = Sum(lines)` no dice qué es un total. Un servicio de lenguaje
sabe las dos cosas. Entrega el tuyo, y el editor las dice dentro de la línea, en la web y en Photon.

```csharp
new CodeEditor(source, "csharp")
{
    InlayHintProviders = [_hints],   // kept in a field, as every provider is
};
```

Un proveedor responde qué decir y dónde, para las líneas sobre las que se le consulta, como el `textDocument/inlayHint` de
LSP:

```csharp
public sealed class Hints : ICodeInlayHintProvider
{
    public async Task<IReadOnlyList<CodeInlayHint>?> HintsAsync(CodeDocument document, CodeRange range,
        CancellationToken cancellation)
    {
        var hints = new List<CodeInlayHint>();
        foreach (var hint in await InlayHintsAsync(document.Text, range, cancellation))   // what your language server answers
            hints.Add(new CodeInlayHint(new CodePosition(hint.Line, hint.Character), hint.Label,
                hint.Kind == 1 ? CodeInlayHintKind.Type : CodeInlayHintKind.Parameter)
            {
                SpaceBefore = hint.PaddingLeft,
                SpaceAfter = hint.PaddingRight,
            });
        return hints;
    }
}
```

- **Una pista no es texto.** Las flechas pasan por encima, un clic en ella pone el cursor al lado, y lo que se copia, se
  busca y se lee en voz alta es solo tu documento.
- **El cursor queda junto al texto del que habla la pista.** Después del nombre de un parámetro, así que lo que escribes
  ahí es el argumento, y antes de un tipo dicho después de un nombre. Un tipo dicho antes de un nombre, como en una lambda
  de C#, tiene el cursor después.
- **Se te consulta sobre las líneas a la vista y una página a cada lado**: cuando se abre un documento, cuando un
  desplazamiento sale de esas líneas y 300 ms después de la última edición. Una pista fuera de las líneas consultadas no
  se dibuja.
- **Las pistas se mueven con el texto mientras la persona escribe**, hasta tu próxima respuesta.
- **Se consulta a todos los proveedores, y sus pistas se juntan**, en el orden de los proveedores cuando dos quedan en el
  mismo lugar. Uno que lanza una excepción cuenta como quien no tiene nada que decir, y `editor.InlayHints.Failed` lo
  avisa.
- **Una etiqueta es una línea de 43 caracteres como máximo.** Una más larga termina en puntos suspensivos.

`ShowInlayHints = false` oculta las pistas y no consulta a nadie, para que un ajuste o una tecla de tu app las active y las
desactive.

Un editor tuyo sobre un `CodeEditorController` añade los proveedores a `editor.InlayHints.Providers` y pone
`editor.InlayHints.Enabled = true`. Un `CodeBlock` dibuja las pistas cuando el controlador dice dónde caen sus líneas:

```csharp
new CodeBlock("") { Document = editor.Document, LineCells = editor.CellsOf };
```

## Qué está dentro de qué

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class CodeIndentGuides" src="src/eQuantic.UI.Code" -->

Una guía fina baja por cada nivel de la sangría, y la del bloque en el que está el cursor es más fuerte. Cada par de
paréntesis, corchetes o llaves tiene un color según su profundidad, uno de tres que se repiten, y uno que no cierra nada
tiene un cuarto. El editor lee los dos del texto, en todo lenguaje que conoce y en uno que registres, en la web y en
Photon, así que no escribes nada para tenerlos. Desactiva lo que no quieras:

```csharp
new CodeEditor(source, "csharp")
{
    ShowIndentGuides = false,
    ColorBrackets = false,
};
```

- **Una línea vacía tiene las guías del bloque en el que está**, sea cual sea el espacio en blanco que tenga.
- **En una línea que abre o cierra un bloque**, la guía más fuerte es la de ese bloque.
- **Una guía queda en cada paso del `IndentWidth` del lenguaje**, que es adonde va el Tab. Una tabulación en el texto
  cuenta hasta su siguiente parada.
- **Un corchete en un texto no tiene color ni profundidad**: en una cadena, un comentario, una clave de JSON entre
  comillas o una expresión regular de TypeScript. Uno que cierra forma par con el último abierto de su mismo tipo, así
  que una línea a medio escribir equivoca su propio color, y no el del resto del archivo.

Un lenguaje dice qué pares se anidan, y si un bloque termina con su sangría, como los de Python. Colorea los pares de
`Brackets` cuando no dice ninguno propio, y el marcado y el texto simple no colorean ninguno:

```csharp
public CodeLanguageRules Rules { get; } = new()
{
    ColoredBrackets = [('(', ')'), ('<', '>')],   // los pares que se anidan
    BlocksEndByIndentation = true,                // ninguna línea cierra un bloque
};
```

### Los colores de los corchetes en tu tema

Un tema sin colores propios para el código toma los cuatro de su paleta. Uno que responde `Code` los dice como dice los
demás:

```csharp
public ColorToken Code(CodeTokenKind kind) => kind switch
{
    CodeTokenKind.BracketFirst => _outer,
    CodeTokenKind.BracketSecond => _inner,
    CodeTokenKind.BracketThird => _innermost,
    CodeTokenKind.BracketUnpaired => _mistake,
    // los tipos que ya respondes
    _ => TextPrimary,
};
```

### En un bloque, y en un editor tuyo

Un `CodeBlock` dibuja los dos cuando se lo pides:

```csharp
new CodeBlock(source, "csharp") { ShowIndentGuides = true, ColorBrackets = true };
```

En un editor propio, `editor.IndentGuides` tiene las guías del texto que hay, y lee cada línea una vez hasta que el texto
cambia: `LevelOf(line)` dice cuántas hay en una línea, y `Around(line, first, last)` cuál es la del bloque en el que está,
en las líneas que dibujas. `new CodeIndentGuides(document, rules)` lee las de cualquier documento.
`Highlighter.TokensFor(document, line, colorBrackets: true)` responde los colores de una línea con los de sus corchetes.

## Dónde estás en un archivo largo

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class CodePinnedScopes" src="src/eQuantic.UI.Code" -->

Mientras el código se desplaza, la línea de la clase y la del método en los que empieza la vista se quedan sobre él, como
en el sticky scroll de VS Code. Cada una conserva su número, su marca y sus colores, y el final de su ámbito la empuja
fuera. Pulsa una para ir a ella, y `⌃-` (Alt+←) te trae de vuelta.

El editor lee los ámbitos de sus `SymbolProviders`, los mismos a los que pregunta [Ir a un símbolo](#ir-a-una-línea-a-un-símbolo-y-volver), así que un
editor que los tiene no necesita nada más. Sin ninguno, nada queda fijo. Desactívalo con:

```csharp
new CodeEditor(source, "csharp")
{
    SymbolProviders = [_outline],
    PinScopes = false,
};
```

- **Cinco líneas como máximo, y nunca más de un cuarto de la vista.** Cuando hay más ámbitos, se quedan los de fuera.
  `editor.Editor.PinnedScopes.Most` cambia los cinco.
- **Un ámbito se fija por la línea en la que está su nombre**, su `SelectionRange`, y no por un atributo o un comentario
  encima.
- **Un ámbito plegado no se fija**, ni uno que no tiene nada entre su primera línea y la última.
- **Nada de lo que el editor trae a la vista queda detrás de ellas**, sea el caret al subir, una coincidencia o una
  tarjeta.
- **Los ámbitos se mueven con el texto mientras escribes**, y a los proveedores se les pregunta de nuevo cuando paras.
- **Un editor que crece con su código no fija nada**, porque ahí lo que se desplaza es la página.

### Líneas fijas en un editor tuyo

El controlador dice qué líneas fijar y a qué altura de la vista queda cada una, y tú las dibujas. `Changed` avisa cuando
una respuesta las cambia, y `GoTo(line)` es lo que hace una pulsación. `ScrollPadding` es el espacio que la superficie
guarda alrededor del caret cuando lo trae a la vista:

```csharp
controller.PinnedScopes.Enabled = true;

// la más externa primero
foreach (var line in controller.PinnedScopes.Lines)
    Pin(line.Line, line.Top);

// así el caret nunca queda detrás de ellas
var surface = CodeSurface(block, controller,
    scrollPadding: new EdgeInsets(0, controller.PinnedScopes.HeightOver(controller.Caret.Line), 0, 0));
```

## Plegar el código

*Desde **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="class CodeFolding" src="src/eQuantic.UI.Code" -->

Una flecha junto a los números marca cada línea donde empieza una región, apuntando hacia abajo mientras
está abierta y hacia la derecha mientras está plegada, y un toque en ella pliega o despliega la región. Una
cabecera plegada conserva su línea y muestra `⋯` después de su texto, que despliega la región al tocarlo, y
las líneas debajo de ella no ocupan ninguna fila: el caret pasa por encima de ellas, como en VS Code. Lo
guarda `CodeEditorController.Folding` (`CodeFolding`), conducido por teclas y métodos en una prueba sin
pantalla.

| | Apple | Windows y Linux |
|---|---|---|
| Plegar la región donde está el caret | `⌥⌘[` | `Ctrl+Shift+[` |
| Desplegarla | `⌥⌘]` | `Ctrl+Shift+]` |
| Plegarla y todas las regiones dentro de ella | `⌘K ⌘[` | `Ctrl+K Ctrl+[` |
| Desplegarla y todas las regiones dentro de ella | `⌘K ⌘]` | `Ctrl+K Ctrl+]` |
| Plegarla o desplegarla | `⌘K ⌘L` | `Ctrl+K Ctrl+L` |
| Plegar todas las regiones | `⌘K ⌘0` | `Ctrl+K Ctrl+0` |
| Desplegar todas las regiones | `⌘K ⌘J` | `Ctrl+K Ctrl+J` |

Sin región sobre la que actuar, la tecla no reclama nada, y llega a quien más la asocie.

- **Un pliegue nunca esconde aquello en que se trabaja.** Una edición que cambia una línea escondida despliega
  la región, y lo mismo hace un caret puesto en una de ellas: un salto, una búsqueda, una línea o un símbolo
  al que se fue. Un pliegue que esconde un caret lo pone al final de la cabecera, y una respuesta nunca pliega
  una región encima de uno. Copiar o cortar a través de un pliegue se lleva las líneas que esconde, que son
  del documento.
- **Las regiones siguen al texto.** Entre una respuesta y otra se llevan a través de cada edición, una plegada
  sigue plegada, y una región cuya línea de cabecera desaparece se va con ella. Cuando llega la respuesta
  siguiente, una región que empieza en una línea que estaba plegada sigue plegada, como VS Code guarda sus
  pliegues por la línea de inicio.

Las regiones vienen de `ICodeFoldProvider`, modelado según `textDocument/foldingRange` de LSP, consultado
cuando el texto reposa (`Folding.Delay`, 200 ms). Sin ninguno, responde `IndentationFoldProvider`, así que
todo lenguaje se pliega, incluso aquellos para los que nadie escribió un parser:

```csharp
public sealed class Regions : ICodeFoldProvider
{
    public Task<IReadOnlyList<CodeFold>> FoldsAsync(CodeDocument document, CancellationToken cancellation) =>
        Task.FromResult<IReadOnlyList<CodeFold>>([new CodeFold(4, 12) { Placeholder = "{ … }" }]);
}

new CodeEditor(source, "csharp") { FoldProviders = [_regions] };   // guardado en un campo, como todo proveedor
```

Todos los proveedores se consultan a la vez, y sus respuestas se juntan como las junta VS Code: una región por
línea de inicio, la que llega más lejos, una región que cruza otra descartada, y una respuesta que llega
después de que el texto cambió otra vez descartada, como una en la que un proveedor falló, para que un
servidor de lenguaje que tardó una vez no abra nada de lo plegado. `Placeholder` es el `collapsedText` de LSP,
dibujado en lugar de `⋯`.

`Folding.Enabled = false` apaga el plegado en un editor que dibuja él mismo todas las líneas, como la entrada
de una celda de la hoja: se queda sin región, no consulta nada, y las teclas de plegado no reclaman nada.

Fuera, a propósito: plegar por tipo (todo comentario, toda `#region`) y por nivel (`⌘K ⌘1` a `⌘7`), y
plegar todo menos la región del caret, añadidos posteriores de VS Code; pliegues recordados entre
documentos, que son de la app que guarda los documentos; y flechas mostradas solo mientras el puntero está
sobre el margen, el valor por defecto de VS Code, ya que el vocabulario no tiene un hover que alcance a los
hijos de una columna.

## Qué incluye el editor

| Capa | |
|---|---|
| Documento, posiciones, rangos | ✅ |
| Tokenizadores (C#, TS/JS, Python, JSON, XML, texto) | ✅ |
| Resaltador incremental | ✅ |
| Deshacer y rehacer con fusión | ✅ |
| Controlador: teclear, pares, indentar, comentar, movimiento, buscar, emparejar llaves | ✅ |
| Contratos de IDE: completación, hover, ayuda de firma, pliegues, diagnósticos, decoraciones, margen | ✅ |
| Componente `CodeBlock` (píxeles de solo lectura, margen, marcadores, decoraciones) | ✅ |
| `MeasureText` / `MonoAdvance` en el contexto (los dos destinos) | ✅ |
| Componente `CodeEditor` (caret, selección, teclado, ratón) | ✅ |
| `CodeKeymap`, un mapeo de teclas que los dos destinos llaman | ✅ |
| Las teclas son comandos: `CodeCommand`, las tablas de las dos convenciones, los atajos de la app (`CodeEditor.KeyBindings`) | ✅ desde 0.2.0-preview.66 |
| La superficie web, manejada por su propia spec (`code-editor.spec.ts`) | ✅ |
| Buscar (⌘F), emparejado de llaves, decoraciones por rango | ✅ |
| Virtualización: una ventana sobre las líneas, los dos números desde la maquetación | ✅ |
| Las dos tradiciones de teclado (`KeyboardConvention`), y Escape liberando Tab | ✅ |
| Texto desde la plataforma: métodos de entrada, teclas muertas, los eventos propios del portapapeles | ✅ |
| Columnas mapeadas a celdas: tabuladores, caracteres anchos, elementos de texto enteros (`CodeLineCells`) | ✅ |
| `Height`: Hug, Fill o fija, con todo dibujado enventanado a las líneas a la vista | ✅ |
| Peticiones de foco (`RequestFocus`) y `Autofocus` una vez por montaje | ✅ |
| Renderizado en el servidor: la superficie escrita por el servidor, redibujada donde no pudo medir | ✅ |
| Comparar dos textos: líneas y palabras (`CodeDiffer`) | ✅ desde 0.2.0-preview.59 |
| La vista de diff: lado a lado y en línea, pliegues, pasos, edición, parches (`CodeDiff`) | ✅ desde 0.2.0-preview.59 |
| Completación: la sesión, su filtro, sus teclas, las palabras del lenguaje y del documento (`CodeCompletion`) | ✅ desde 0.2.0-preview.61 |
| La lista de completación, en la palabra que completa (`CodeEditor.Completions`) | ✅ desde 0.2.0-preview.61 |
| Los problemas: informados y consultados, llevados por las ediciones, ondas, puntos y marcas en el margen, F8 (`CodeDiagnostics`) | ✅ desde 0.2.0-preview.65 |
| La tarjeta que explica el código: un puntero en reposo, ⌘K ⌘I, F8 (`CodeHoverSession`) | ✅ desde 0.2.0-preview.65 |
| Ayuda de firma: el panel sobre una llamada, sus sobrecargas, el argumento en el que está el caret (`CodeSignatureHelpSession`) | ✅ desde 0.2.0-preview.66 |
| Operaciones de línea: mover, copiar, borrar, unir, ordenar, una línea nueva encima y debajo | ✅ desde 0.2.0-preview.66 |
| Ir a una línea y a un símbolo, y la lista de saltos (`CodeGoTo`, `CodeJumpList`) | ✅ desde 0.2.0-preview.66 |
| Definiciones y referencias: F12, ⌘F12, ⇧F12, ⌘ y un clic, F4 (`CodeDefinitions`) | ✅ desde 0.2.0-preview.66 |
| Plegar el código: las flechas, el `⋯`, siete teclas, un pliegue que nunca esconde aquello en que se trabaja (`CodeFolding`) | ✅ desde 0.2.0-preview.66 |
| Buscar por patrón, palabra completa y mayúsculas, y reemplazar una o todas (`CodeFind`, `CodeSearch`) | ✅ desde 0.3.0-preview.3 |
| Dónde está un nombre, y cómo renombrarlo: los resaltados, F2 (`CodeOccurrences`, `CodeRename`) | ✅ desde 0.3.0-preview.3 |
| Qué se puede hacer en el caret: la bombilla, ⌘. y su lista (`CodeActions`) | ✅ desde 0.3.0-preview.3 |
| Formatear el documento y la selección: ⇧⌥F, ⌘K ⌘F (`CodeFormatting`) | ✅ desde 0.3.0-preview.3 |
| Lo que significa un nombre, en su color: un tipo, un método, una propiedad, un parámetro (`CodeSemanticTokens`) | ✅ desde 0.3.0-preview.3 |
| Lo que el código no dice, dicho dentro de la línea: el nombre de un parámetro, un tipo (`CodeInlayHints`) | ✅ desde 0.3.0-preview.3 |
| Qué está dentro de qué: las guías de sangría y el color de cada par de corchetes (`CodeIndentGuides`) | ✅ desde 0.3.0-preview.3 |
| Dónde estás en un archivo largo: la clase y el método fijos sobre el código (`CodePinnedScopes`) | ✅ desde 0.3.0-preview.3 |

El modelo, la superficie y los comportamientos de acabado están cubiertos en
`eQuantic.UI.Native.Engine.Tests` (`CodeModelTests`, `CodeEditorControllerTests`,
`CodeEditorSurfaceTests`, `CodeEditorFinishTests`, `CodeViewModelTests`, `CodeEditorComponentTests`,
`CodeEditorPerfTests`, `CodeDiagnosticsTests`, `CodeHoverTests`, `CodeEditorProblemsTests`, `CodeSignatureHelpTests`, `CodeEditorSignatureTests`, `CodeKeymapBehaviourTests`, `CodeKeymapTableTests`, `CodeEditorKeyBindingsTests`, `CodeLinesTests`, `CodeNavigationTests`, `CodeGoToViewTests`, `CodeFoldingTests`, `CodeFindTests`, `CodeFindBarTests`, `CodeOccurrencesTests`, `CodeRenameTests`, `CodeRenameFieldTests`, `CodeActionsTests`, `CodeActionViewTests`, `CodeFormattingTests`, `CodeSemanticTokensTests`, `CodeSemanticTokensViewTests`, `CodeInlayHintsTests`, `CodeInlayHintsViewTests`, `CodeIndentGuidesTests`, `CodeBracketColoursTests`, `CodeStructureViewTests`, `CodePinnedScopesTests`, `CodePinnedScopesViewTests`), y la tabla de anchos en los dos lados en `CellWidthOracleTests`.
Todo comportamiento de arriba se afirma ahí, que es además el mejor lugar para leer qué promete el
editor.

## Relacionado

- [Detalles internos del editor de código](CodeEditorInternals-es): cómo el editor dibuja, mide y
  mapea una columna a una celda, en los dos destinos.
- [Sistema de diseño](DesignSystem-es): la escala tipográfica (incluida la tipografía mono) y la
  paleta de tokens con la que el editor colorea.
- [Componentes de escritura única](WriteOnceComponents-es): cómo la capa de componentes sobre este
  modelo alcanza los dos destinos.
