# Detalles internos del editor de código

> 🌐 Esta página en: [English](CodeEditorInternals) · [Português](CodeEditorInternals-pt-BR) · **Español** · [Français](CodeEditorInternals-fr) · [Deutsch](CodeEditorInternals-de)

Cómo dibujan `CodeBlock` y `CodeEditor`: la rejilla sobre la que se sienta toda marca, cómo una
columna se vuelve una celda, el único espacio de coordenadas que comparten el código y sus marcas, y lo
que hace la mitad del navegador del editor. Usar el editor no necesita nada de esto, y
[Editor de código](CodeEditor-es) es donde empezar. Esta página es para quien contribuye, y para una
app cuyo editor dibuja algo que no debería.

## Una sola rejilla, y un caret que puedes ver

El caret y la banda de selección se colocan por aritmética (`contentTop + line × lineHeight`,
`contentLeft + cell × columnWidth`), lo cual solo funciona mientras TODA parte del editor concuerde en
esos números. Cuatro reglas los mantienen de acuerdo:

- **Una sola medición.** `CodeEditor` mide la rejilla y se la entrega a `CodeBlock` (`Metrics`), que
  nunca mide la suya. Dos mediciones se separan en el momento en que las dos mitades se construyen con
  contextos que difieren, y un caret entonces se sienta entre líneas.
- **La tinta de las marcas viaja en el nodo** (`CaretColor` / `SelectionColor`), no en el realizador.
  Un editor sobre una losa inversa escribe con tinta propia; pintado desde el tema de la página, un
  caret es invisible exactamente en la superficie en la que la gente teclea. Solo el parpadeo y la
  puerta de foco son mecánica de hoja de estilos: 500ms por fase, la misma con la que el host nativo
  parpadea desde su propio reloj.
- **Mide con una fuente que CSS pueda parsear.** `FontWeight` baja a un nombre de miembro; un canvas
  al que se le da `regular 11.5px …` conserva `10px sans-serif` y responde con un avance proporcional,
  en silencio.
- **Un solo mapa de una columna a su celda** (`CodeLineCells`). Una columna de documento cuenta
  unidades UTF-16 y la rejilla cuenta celdas, y las dos se separan en un tabulador, un carácter ancho
  o un emoji. El caret, la selección, el clic, las flechas, Backspace y el dibujo todos leen el mismo
  mapa: ver [Las columnas no son celdas](#las-columnas-no-son-celdas).

## Medir es parte del contexto

`ComponentContext.MeasureText(text, style)` y `MonoAdvance(style)` responden cuán ancha SERÍA una
cadena, en dp, antes de que se maquete. El nativo pregunta al servicio de texto de la plataforma; la
web pregunta al navegador por un contexto 2D de canvas usando las mismas pilas de fuentes que usa el
CSS, así que los dos responden con los mismos números con los que cada destino maquetará el texto,
que es de lo que depende mapear un clic a una columna.

## La geometría es aritmética

La tipografía es monoespaciada, así que una (línea, celda) ES
`(contentTop + line × lineHeight, contentLeft + cell × columnWidth)`, y un caret se repinta en cada
pulsación sin medir nada ni volver a maquetar. Los dos realizadores usan los mismos números, y
`CodeBlock.MetricsFor` es el único lugar del que vienen; dos cálculos independientes se separarían por
un píxel y luego por un carácter. El motor hace la aritmética (`editor.Grid` tiene las métricas), así
que un realizador pinta rectángulos que se le entregan y nunca vuelve una columna en píxeles.

Una selección es una BANDA POR LÍNEA, nunca un rectángulo sobre el rango: un solo rectángulo cubriría
la indentación de líneas que el rango nunca tocó. El componente dibuja las bandas bajo el texto, en
las capas propias del código, así que se ven igual en todo destino; un realizador pinta solo los
carets, que tienen que parpadear.

## Las columnas no son celdas

*Desde **0.2.0-preview.58***  <!-- eq:since 0.2.0-preview.58 symbol="class CodeLineCells" src="src/eQuantic.UI.Code" -->

Una COLUMNA de documento es un desplazamiento en el texto UTF-16 de la línea, y una CELDA es un avance
de la tipografía mono en pantalla. Son el mismo número solo mientras todo carácter sea de una unidad de
largo y de una celda de ancho, y tres cosas no lo son:

- **Un tabulador** corre hasta la siguiente parada, un múltiplo del ancho de indentación del lenguaje:
  con paradas de 4, `\tx` pone `x` en la celda 4.
- **Un carácter ancho** (ancho o de ancho completo del Asia oriental, y un emoji) toma dos celdas.
- **Un elemento de texto** (un clúster de grafemas extendido: 👍🏽, una bandera, `e` con un acento
  combinante) nunca se parte: sus marcas, uniones, modificadores y la segunda mitad de un par
  subrogado no toman celda propia, y ningún caret para dentro de él.

`CodeLineCells` es el único mapa de cada uno al otro, y todo lo lee: el caret y la selección se
colocan por él, el bloque dibuja las celdas que nombra, un clic es su inverso (un punto en la mitad
izquierda de un tabulador aterriza antes de él, en la mitad derecha después), las flechas y Backspace
avanzan por elemento, y los pasos de palabra y los dobles clics seleccionan elementos enteros. En la
web los elementos vienen de `Intl.Segmenter`, que parte el texto como lo hace el `StringInfo` de .NET.
Qué caracteres son anchos es una tabla que el motor conserva, y se compara, en los dos lados y para
todo punto de código, con la convención de terminal que sigue el Bun incrustado del SDK
(`CellWidthOracleTests`).

La tabla sigue el Unicode que sigue Bun, que es 17 ya que el SDK incrusta Bun 1.4.3 (*Desde
0.2.0-preview.62*). Los símbolos del Yijing y del Tai Xuan Jing, las varillas de conteo y los emoji
que Unicode 16 y 17 agregaron toman dos celdas, y una incrustación, anulación o aislamiento
direccional no toma ninguna. Una sílaba Hangul escrita en jamo conjunto toma las dos celdas de su
consonante: la vocal y la final son parte de su elemento.

### Hangul en la cuadrícula

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="int HangulBlocks(" src="src/eQuantic.UI.Code/Editing/CodeLineCells.cs" -->

El Hangul toma dos celdas por cada bloque que una fuente dibuja. Una sílaba entera es un bloque,
escrita en un carácter o en jamo conjunto, y también lo es una consonante, una vocal o una final que
no se une a ninguna sílaba: en macOS, Windows y Linux una fuente dibuja cada una con un ancho de
entre 1 y 1,82 celdas. Dos consonantes seguidas son un elemento de cuatro celdas, y ningún cursor se
detiene dentro.

### El dibujo de lo que toma dos celdas

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="int AddWide(" src="src/eQuantic.UI.Components/CodeBlock.cs" -->

Los caracteres anchos vienen de otra fuente que la del código, con un avance que no es de dos
columnas. Las letras de dos celdas que se siguen son un solo texto, con el espacio entre ellas que
pone cada una en sus celdas, en una caja tan ancha como todas ellas, y lo que sigue queda en la
cuadrícula. El bloque mide ese texto antes de dibujarlo. Donde la medida no es la de sus celdas, las
letras vienen de fuentes de dos avances, como los kanji y los kana en un Mac, y cada tramo de un mismo
avance es un texto. En un destino que no espacia letras cada una tiene su propia caja, y también la
puntuación ancha y los emojis, siempre.

Un servidor no mide texto, así que su página los dibuja con el ancho de su propia fuente, y el
navegador los pone en la cuadrícula al hidratar.

## Un solo espacio de coordenadas

*Desde **0.2.0-preview.21***  <!-- eq:since 0.2.0-preview.21 symbol="bool Standalone" src="src/eQuantic.UI.Components" -->

Las marcas se dibujan contra la SUPERFICIE que las contiene, así que nada puede desplazarse dentro de
ella. El viewport vive FUERA de `CodeSurface` (el editor lo construye), y la superficie viaja con el
código:

```
Stack (las capas, siempre ahí)
 ├ Box (la losa, cortada)
 │  └ ScrollView (vertical, cuando el editor está acotado; llena su viewport)
 │     └ Row                ← está con o sin el margen, y estira lo que sostiene
 │        ├ el margen       ← al lado del scroll lateral, dentro del vertical
 │        └ ScrollView (horizontal; llena su viewport)
 │           └ CodeSurface  ← se mueve con el código, así que las marcas también
 │              └ CodeBlock ← Standalone = false: contenido desnudo, sin losa, sin viewport
 ├ la esquina (el título)
 └ la barra de búsqueda, mientras está abierta
```

El código es la PRIMERA capa esté o no algo encima, la barra de búsqueda incluida. Una superficie que
se mueve en el árbol es una superficie nueva para todo host: su desplazamiento vuelve a empezar arriba,
y en Photon el teclado apunta a una ruta que nada tiene ya.

Equivocar esto no es sutil en cuanto lo buscas, y es invisible hasta que lo haces: un bloque que se
desplaza DENTRO de la superficie pone el código en un espacio y el caret en otro. Desplaza una línea
larga de lado y el texto viaja mientras el caret se queda atrás; haz clic, y la columna se lee como si
nada se hubiera desplazado. Poner el viewport fuera hace verdadera toda una de esas sumas por
construcción: no queda nada que mantener sincronizado.

De ahí se siguen tres consecuencias:

- **El contenido tiene el ancho del VIEWPORT, nunca menos que la línea más larga.** Llenar solo es por
  lo que el desplazamiento de lado nunca se desplazaba: una vista de scroll cuyo contenido es
  exactamente su propio tamaño no tiene nada que mover. Dimensionar al código solo es el error
  opuesto: un clic en el espacio vacío a la derecha de una línea corta aterrizaría en nada.
- **El ancho vuelve DESDE la maquetación** (`ViewportWidth`), como la altura ya lo hacía. Los dos
  destinos discrepan sobre qué significa llenar dentro de una vista de scroll lateral (una página
  resuelve 100% contra el desplazador, Photon mide el contenido sin acotar en el eje de scroll), y un
  número reportado es la única aritmética con la que los dos realizadores concuerdan.
- **La altura es de la MAQUETACIÓN, nunca un número.** El ancho conserva su número porque las marcas
  pintan de lado a lado sobre él. Un número para la altura falló dos veces: la altura reportada por el
  viewport vertical contaba el espacio bajo la barra de scroll lateral, que el código no tiene, y llegaba
  un fotograma tarde. Las dos vistas de scroll llenan sus viewports (`ScrollView.FillViewport`), y la
  fila estira la lateral hasta el viewport vertical, así que el código es tan alto como el espacio bajo
  la barra lateral, decidido en la maquetación que dimensiona el viewport, en los dos destinos.

## El caret vuelve a la vista

*Desde **0.2.0-preview.22***  <!-- eq:since 0.2.0-preview.22 symbol="revealCaret" src="src/eQuantic.UI.Runtime" -->

Irse con las flechas del borde de una línea larga, o abajo más allá de la última visible, desplaza el
código hasta que el caret vuelve a la vista. Dos cosas tienen que estar bien, y cada una es fácil de
equivocar de una manera que parece implementada:

- **Qué elemento.** Toda pulsación reconstruye el árbol, así que la superficie sobre la que corrió el
  manejador está desprendida para cuando algo corre después, y `scrollIntoView` sobre un caret
  desprendido tiene éxito en silencio. La superficie lleva su ruta (`data-eq-code`), y la revelación
  se resuelve por ella.
- **Cuándo.** El render de una pulsación se ejecuta al final de su tarea, pero un render que este pide a
  su vez espera al siguiente fotograma ([Runtime](Runtime-es)), así que la revelación espera al fotograma
  siguiente al próximo, el primero en que el caret está con seguridad donde la pulsación lo puso, y
  TAMBIÉN un tiempo de espera, el mismo par que conserva el programador de render para ese render, porque
  una pestaña oculta o limitada deja de entregar fotogramas y el render ocurre de todos modos.

## En una página renderizada en el servidor

*Desde **0.2.0-preview.58***  <!-- eq:since 0.2.0-preview.58 symbol="UNMEASURED_MARK" src="src/eQuantic.UI.Runtime" -->

El servidor escribe la superficie (el código, sus carets y su input), pero no tiene fuentes: mide toda
cadena como de 0 de ancho. Un componente cuyo propio `Build` midió texto en el servidor queda marcado
(`data-eq-unmeasured`), y la hidratación dibuja ese subárbol otra vez en el cliente en vez de adoptar
marcado construido con anchos que nadie midió. El margen de un bloque de código en una página
renderizada en el servidor es tan ancho como sus números gracias a eso.

## La mitad web

`CodeSurface` baja a un `div` con los carets como hijos posicionados absolutamente y un TEXTAREA en el
caret primario. Todo comportamiento es del motor, llamado por `ICodeSurfaceModel`: el controlador, el
documento, los tokenizadores y el historial de deshacer son salida de eqc del mismo C#, y nada en el
camino del navegador reimplementa un comportamiento de editor, que es la única manera de que los dos
destinos no puedan separarse.

- **`keydown`** lleva solo lo que el mapa de teclas RECLAMA como comando. Una tecla que el `Shortcut`
  de una app reclamó no alcanza el manejador propio de ningún elemento, como en Photon.
- **El texto llega como input**, nunca desde `keydown`: `beforeinput` para teclear, teclas muertas,
  AltGr y dictado; los eventos de composición para un método de entrada, cuyo texto se dibuja en el
  documento mientras se construye y se confirma una vez; y los propios eventos `copy`, `cut` y `paste`
  del portapapeles. Una superficie que leía caracteres de `keydown` perdía cada uno de esos.
- **El puntero** lo mapea el motor: una presión, un arrastre que extiende la selección, Shift+clic,
  doble y triple clic (la cuenta viene de la presión, que Chrome reporta como 0 en `pointerdown` y solo
  cuenta en `mousedown`).
- **Un puntero en reposo**, un movimiento sin botón pulsado, llega al modelo como un hover, y salir de
  la superficie como una salida; una nota dibujada sobre el código, la tarjeta, toma el puntero, así que
  el código bajo ella no oye nada y una presión ahí es de la nota.
- **La superficie se encuentra por su ruta** (`data-eq-code`) siempre que algo tenga que pasar después
  del render (una revelación, una petición de foco), porque el elemento sobre el que corrió un manejador
  queda reemplazado por él.

`code-editor.spec.ts` maneja la superficie como lo hace un navegador: un keydown con banderas de
modificador, un evento de input, un pointerdown con coordenadas de cliente. Es la prueba de escritura
única del editor: todo comportamiento que el host nativo afirma se ejercita también en el camino web.
