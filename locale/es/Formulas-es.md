# Fórmulas

> 🌐 Esta página en: [English](Formulas) · [Português](Formulas-pt-BR) · **Español** · [Français](Formulas-fr) · [Deutsch](Formulas-de)

*Desde **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="class FormulaCalculator" src="src/eQuantic.UI.Sheet.Formulas" -->

La [Spreadsheet](ListsAndData-es#spreadsheet-la-cuadrícula-editable) calcula cuando la app lo pide. El motor es un paquete
aparte, `eQuantic.UI.Sheet.Formulas`, así que una app que no calcula no paga nada por él, ni en su bundle ni en su build.
Sin él, `=1+1` es el texto que se escribió. Todo es C#: el mismo motor corre como .NET en Photon y, compilado con tu app,
en el navegador.

## Activarlo

Dos pasos, y nada más: ninguna propiedad, ningún elemento, ningún script.

```xml
<PackageReference Include="eQuantic.UI.Sheet.Formulas" />
```

```csharp
using eQuantic.UI.Sheet;
using eQuantic.UI.Sheet.Formulas;

var ledger = new SheetController(rows: 100_000, cols: 100, calculator: new FormulaCalculator());
```

Escribir `=1+1` en A1 ahora muestra `2`, en el navegador y en una ventana de Photon. El calculador pertenece al
controlador, así que una página puede tener una hoja que calcula junto a otra que no debe (una cuadrícula de códigos de
producto que empiezan con `=`): la segunda se construye sin calculador.

En la web el paquete es una *biblioteca de fuentes* (véase [Package Architecture](PackageArchitecture-es#una-biblioteca-de-fuentes-un-paquete-de-c-write-once)): tu build
compila lo que tus páginas alcanzan de él en módulos de tu propio bundle, y el `runtime.js` servido es el mismo con el
paquete y sin él.

## Qué dice una fórmula

Una entrada que empieza con `=` se lee con la gramática de Excel:

- referencias `A1`, `$A$1`, `A$1` y `$A1`; rangos `A1:B2` con cada extremo anclado por separado; columnas enteras `A:C` y
  filas enteras `1:3`. Una columna más allá de `XFD` o una fila más allá de 1 048 576 no es una referencia, así que
  `=XFE1` es `#NAME?`;
- números (`1.5`, `.5`, `1E3`), texto entre comillas dobles con `""` para una comilla, `TRUE` y `FALSE`, y los siete
  códigos de error;
- llamadas a funciones, con argumento omitido permitido (`=IF(A1,,2)`), y paréntesis;
- los operadores, de mayor a menor precedencia: `:`, la intersección (un espacio), `-` y `+` unarios, `%`, `^`, `*` y `/`,
  `+` y `-`, `&`, y luego las comparaciones `=`, `<>`, `<`, `>`, `<=` y `>=`. Cada uno asocia por la izquierda, como en
  Excel, así que `=-2^2` es 4 y `=2^3^2` es 64.

Una fórmula se lee una vez, cuando se escribe. Una fórmula confirmada tiene sus referencias y nombres en mayúsculas y los
extremos del rango en orden: `=sum(b2:a1)` queda como `=SUM(A1:B2)`. Una fórmula escrita que no se lee no se confirma: la
entrada sigue abierta, marcada como no válida con las palabras de la página para el motivo, hasta que se corrige o Escape
la cancela. Escrita por tu propio código de carga (`SetCell`), guarda `#NAME?`. Una fórmula tiene el límite de Excel de
8 192 caracteres y 64 niveles de anidamiento.

### Valores

El valor de una fórmula es lo que Excel calcula para ella.

- La aritmética es sobre números. Un resultado que no es un número finito es `#NUM!`, y una división por cero es `#DIV/0!`.
- Un texto que la cultura lee como número o fecha cuenta como ese número en la aritmética (`="1"+1` es 2); otro texto es
  `#VALUE!`. `TRUE` es 1 y `FALSE` es 0. Una celda vacía es 0, o texto vacío donde se espera texto.
- El texto se compara sin distinguir mayúsculas, y entre tipos los números van antes que el texto, el texto antes que
  `FALSE` y `FALSE` antes que `TRUE`.
- El primer error que guarda un operando o un argumento es el resultado. Los errores viajan como valores, nunca como
  excepciones.
- Una fecha más o menos un número es una fecha, y una fecha menos una fecha es un número. Una función o un nombre
  desconocido es `#NAME?`.
- Un valor se muestra como lo escribe el formato General de Excel, en la cultura: `=0.1+0.2` muestra `0,3` en pt-BR.

## El primer nivel

`FormulaCatalog.Standard` guarda 42 funciones:

| categoría | funciones |
|---|---|
| Matemáticas | `SUM`, `PRODUCT`, `ABS`, `ROUND`, `ROUNDUP`, `ROUNDDOWN`, `INT`, `TRUNC`, `MOD`, `POWER`, `SQRT`, `SIGN`, `PI` |
| Estadística | `AVERAGE`, `COUNT`, `COUNTA`, `COUNTBLANK`, `MIN`, `MAX` |
| Lógica | `IF`, `AND`, `OR`, `NOT`, `IFERROR`, `IFNA`, `TRUE`, `FALSE` |
| Texto | `LEN`, `LEFT`, `RIGHT`, `MID`, `UPPER`, `LOWER`, `TRIM`, `CONCAT`, `CONCATENATE` |
| Información | `ISBLANK`, `ISNUMBER`, `ISTEXT`, `ISERROR`, `ISNA`, `NA` |

`ROUND`, `ROUNDUP`, `ROUNDDOWN` y `TRUNC` redondean el número como Excel lo muestra, sus quince dígitos significativos,
así que `=ROUND(2.675,2)` es 2,68 y `=ROUND(1.005,2)` es 1,01. `MOD` toma el signo del divisor (`=MOD(-3,2)` es 1). Una
función cuya respuesta es infinita da `#NUM!`, y un cero negativo es 0. La estadística con condiciones,
las fechas y las búsquedas están en [los otros niveles](#los-otros-niveles).

## Los otros niveles

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class SumIfsFunction" src="src/eQuantic.UI.Sheet.Formulas" -->

`FormulaCatalog.Standard` guarda 113 funciones: las 42 del primer nivel y estas 71. Una app no escribe nada para tenerlas.

| grupo | funciones |
|---|---|
| Condiciones | `SUMIF`, `SUMIFS`, `COUNTIF`, `COUNTIFS`, `AVERAGEIF`, `AVERAGEIFS`, `MAXIFS`, `MINIFS` |
| Estadística | `MEDIAN`, `MODE.SNGL`, `STDEV.S`, `STDEV.P`, `VAR.S`, `VAR.P`, `LARGE`, `SMALL`, `RANK.EQ` |
| Matemáticas | `SUMPRODUCT`, `CEILING.MATH`, `FLOOR.MATH`, `EXP`, `LN`, `LOG`, `LOG10`, `RAND`, `RANDBETWEEN` |
| Lógica | `IFS`, `SWITCH`, `XOR` |
| Texto | `FIND`, `SEARCH`, `SUBSTITUTE`, `REPLACE`, `REPT`, `EXACT`, `VALUE`, `TEXTJOIN`, `PROPER` |
| Fechas | `DATE`, `TIME`, `YEAR`, `MONTH`, `DAY`, `HOUR`, `MINUTE`, `SECOND`, `TODAY`, `NOW`, `WEEKDAY`, `WEEKNUM`, `EDATE`, `EOMONTH`, `DATEDIF`, `DAYS`, `NETWORKDAYS`, `WORKDAY`, `DATEVALUE`, `TIMEVALUE` |
| Búsqueda y referencia | `VLOOKUP`, `HLOOKUP`, `XLOOKUP`, `MATCH`, `XMATCH`, `INDEX`, `CHOOSE`, `ROW`, `COLUMN`, `ROWS`, `COLUMNS`, `OFFSET`, `INDIRECT` |

Cada una responde lo que responde Excel. Un libro que Excel para la web calculó y guardó es una referencia de las pruebas
del motor, y las pocas filas en que el motor difiere están anotadas allí con el motivo.

**Condiciones.** Un criterio se escribe como en Excel: un valor (`"pending"`, `10`), una comparación (`">=10"`, `"<>"&A1`) o
un patrón, donde `?` es un carácter, `*` cualquier serie de ellos y `~` toma tal cual el carácter que le sigue. Los textos se comparan
sin distinguir mayúsculas.

**Fechas.** Una fecha es el número de serie de Excel, los días desde el comienzo de 1900, así que `=DATE(2024,1,31)+1` es el
día siguiente y `=DATE(2024,3,1)-DATE(2024,1,31)` es 30. Excel cuenta un 29 de febrero de 1900 que nunca existió, y la hoja
también, lo que mantiene cada número igual al del libro. Una fecha anterior a 1900 es texto, como en Excel.

**Los dados y el reloj.** `TODAY`, `NOW`, `RAND`, `RANDBETWEEN`, `OFFSET` e `INDIRECT` son volátiles: cada paso recalcula las
celdas que las llaman, y lo que sigue a esas celdas. La hora se lee una vez por paso, así que dos celdas con `=NOW()`
siempre coinciden.

**Búsquedas y referencias.** `OFFSET`, `INDEX` e `INDIRECT` responden una referencia, así que un rango puede terminar en una:
`=SUM(C1:INDEX(C1:F1,3))` suma tres celdas. `INDIRECT` lee su texto en la forma propia de Excel, en todos los idiomas. Una
celda que calcula la referencia que lee espera, dentro de un paso, a las celdas de esa referencia, así que ninguna celda
guarda un valor calculado a partir de otro que el mismo paso cambió después.

**Muchos valores a la vez.** Donde una función lee muchos valores, un operador o una función de un valor sobre un rango se
calcula para cada celda de él, sin ninguna tecla especial para confirmar:

| Con A1:A3 en `a`, `b`, `a` y B1:B3 en 1, 2, 3 | guarda |
|---|---|
| `=SUMPRODUCT((A1:A3="a")*B1:B3)` | 4 |
| `=SUM((A1:A3="a")*B1:B3)` | 4 |
| `=SUMPRODUCT(1/COUNTIF(A1:A3,A1:A3))`, cuántos valores distintos | 2 |

Nada se desborda: una fórmula escribe su propia celda y ninguna otra. En cualquier otro sitio un rango vale por la celda de
él en la fila o la columna de la propia fórmula, así que `=LEN(A1:A3)` en D2 es la longitud de A2.

**Límites.** `&` y `CONCATENATE` cortan ahí un texto más largo que los 32 767 caracteres que guarda una celda, y toda otra
función responde `#VALUE!`. Una fecha que una fórmula lleva más allá del 31 de diciembre de 9999, o antes del primer día del
calendario, se muestra como `####`, igual que en Excel. Un argumento calculado celda por celda sobre más de 4 194 304 celdas es `#NUM!`,
contadas las celdas hasta la última fila y la última columna que tienen algo, así que una columna entera cuesta lo que tiene.
`EXP`, `LN`, `LOG`, `LOG10` y `^` son la aritmética de la propia plataforma, así que el último dígito de uno de ellos puede
diferir entre el servidor y un navegador.

## La función propia de una app

Una función es un nombre, sus parámetros y un delegado de los argumentos a un valor. Añádela al catálogo y entrega el
catálogo al calculador:

```csharp
var catalog = FormulaCatalog.Standard.With(new FormulaFunction(
    "COMMISSION",
    [new FormulaParameter("amount")],
    args => SheetValue.FromNumber(args.Number(0) * 0.05)));

var ledger = new SheetController(calculator: new FormulaCalculator(catalog));
```

`=COMMISSION(200)` ahora es 10, en el navegador y en Photon por igual, y `=COMMISSION("x")` es `#VALUE!`. El catálogo es
inmutable: `With` responde uno nuevo, `Without(name)` responde uno sin una función, y `With` lanza una `ArgumentException`
que nombra una función que ya existe. La categoría de una función es `Custom` salvo que digas otra, y `Volatile: true` la
recalcula en cada paso.

Un delegado que lanza una excepción deja la celda en `#VALUE!`, como hace en Excel una función definida por el usuario que falla. El resto del paso se calcula igualmente, y la edición se puede deshacer. Una función cuyo nombre es también una celda de la cuadrícula de Excel, como `TAX2026` o el `LOG10` de Excel, se llama cuando un paréntesis sigue directamente a su nombre, como Excel lo lee.

`FormulaArguments` lee cada argumento como `Number(i)`, `Text(i)`, `Boolean(i)` o `Value(i)`, y un rango como
`Numbers(i)` o `Values(i)`, aplanado. El primer error que guarda un argumento es el resultado de la función sin que tu
delegado lo lea. Tu delegado es C# write-once, así que debe quedarse dentro de lo que el navegador sabe ejecutar
([Supported C# Features](SupportedFeatures-es)).

### Una función sobre rangos, o una que responde una referencia

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="enum FormulaReading" src="src/eQuantic.UI.Sheet.Formulas" -->

Un parámetro dice cómo se lee su argumento. `FormulaReading.Value`, el predeterminado, es un valor: `Number(i)`, `Text(i)`,
`Boolean(i)` y `Value(i)` leen de un rango la celda en la fila o la columna de la propia fórmula, y `Numbers(i)` y `Values(i)`
lo leen entero. `Values` acepta también una expresión sobre un rango, `=SPREAD(A1:A9*2)`, calculada celda a celda.
`Reference` es dónde están las celdas y nunca lo que guardan.

```csharp
var catalog = FormulaCatalog.Standard
    .With(new FormulaFunction("SPREAD",
        [new FormulaParameter("numbers", Reading: FormulaReading.Values)],
        args =>
        {
            var numbers = args.Numbers(0);
            return SheetValue.FromNumber(numbers.Count == 0 ? 0 : numbers.Max() - numbers.Min());
        }))
    .With(new FormulaFunction("LASTOF",
        [new FormulaParameter("cells")],
        args => args.Reference(0) is { } cells
            ? FormulaOperand.FromReference(new SheetRange(new CellRef(cells.BottomRow, cells.RightCol)))
            : SheetValue.FromError(SheetError.Value)));
```

`=SPREAD(B2:B41)` es la distancia entre el mayor y el menor, `=SPREAD(B2:B41*2)` el doble, y `=SUM(LASTOF(C1:E1),10)` lee E1 y
lo sigue. Una función responde un `SheetValue`, que se convierte, o una referencia de `FormulaOperand.FromReference`. Una
función que no es `Volatile` solo puede responder celdas que uno de sus argumentos lee, y uno leído como `Reference` nombra
celdas sin leerlas, así que no cuenta: nada recalcularía cualquier otra, así que la celda guarda `#REF!`.

Varios parámetros que se repiten al final se repiten juntos, por turnos, como los pares de `SUMIFS`. Un argumento se evalúa
cuando tu delegate lo lee por primera vez, y nunca cuando no lo lee, así que una función que elige, como `IF`, calcula solo lo
que eligió. Donde una fórmula lee muchos valores, una llamada cuyo argumento de un valor contiene muchos se calcula para cada
lugar, y ahí se evalúa cada uno de esos argumentos. `args.Now` es el momento del paso y `args.NextRandom()` los dados del calculador, para una función que declaras
`Volatile: true`.

## Guardada en la forma de Excel, mostrada en la de la cultura

Una celda guarda una fórmula en la forma propia de Excel: `.` como separador decimal, `,` entre argumentos, `TRUE` y
`FALSE`, nombres de función y códigos de error en inglés. El editor de celda y la barra de fórmulas la muestran en la
forma de la cultura, y una fórmula escrita en esa forma se guarda en la de Excel:

| la cultura | escrita y mostrada | guardada |
|---|---|---|
| `en-US` | `=SUM(1.5,2)` | `=SUM(1.5,2)` |
| `pt-BR` | `=MOD(7,5;2)` | `=MOD(7.5,2)` |
| `de-DE` | `=MAX(WAHR;1,5)` | `=MAX(TRUE,1.5)` |
| `en-PT` | `=SUM(1,5;2)` | `=SUM(1.5,2)` |

El separador decimal y el separador entre argumentos son los de la propia cultura (el separador de lista de su
`TextInfo`, que llega al navegador con el resto de los datos de la cultura), y las palabras para verdadero y falso son
las que la hoja ya lee. Así una hoja guarda las mismas fórmulas y calcula los mismos valores sea cual sea la cultura que
la lee, y un valor nunca cambia de sentido cuando cambia la cultura de la página.

Donde el separador de lista de una cultura es su propio separador decimal (el `en-PT` de .NET escribe una coma para ambos), los argumentos se separan con punto y coma, como hace Excel donde los dos chocarían: `=SUM(1,5;2)`. Cuando cambian las palabras de la hoja para verdadero y falso (el componente recibe el idioma de la app al construirse), todas las fórmulas se recalculan, porque una fórmula escribe un booleano como texto, y lo lee de texto, con esas palabras.

### Los nombres de las funciones en el idioma de la página

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class FormulaNames" src="src/eQuantic.UI.Sheet.Formulas" -->

Las funciones llevan los nombres que Excel les da en portugués de Brasil, español, francés y alemán, en el editor de la
celda, en la barra de fórmulas, en la lista de nombres y en la ayuda de los argumentos. La celda guarda el nombre en inglés.

| el idioma de la página | escrita y mostrada | guardada |
|---|---|---|
| `pt-BR` | `=SOMA(1,5;2)` | `=SUM(1.5,2)` |
| `es-ES` | `=SUMA(1,5;2)` | `=SUM(1.5,2)` |
| `fr-FR` | `=SOMME(1,5;2)` | `=SUM(1.5,2)` |
| `de-DE` | `=WENN(WAHR;1,5;0)` | `=IF(TRUE,1.5,0)` |
| `en-US`, y cualquier otro idioma | `=SUM(1.5,2)` | `=SUM(1.5,2)` |

- Un nombre en inglés se lee en todos los idiomas y se muestra en el de la página, así que una fórmula copiada de una página
  en inglés funciona: `=SUM(1;2)` escrita en pt-BR se muestra como `=SOMA(1;2)`.
- El idioma es el de la página (`CurrentUICulture`), y los separadores son los de su formato de números (`CurrentCulture`),
  como .NET los mantiene separados.
- La función propia de una app conserva el nombre que le diste, en todos los idiomas. Donde ese nombre es el que un idioma da
  a una función del catálogo, la tuya se lo queda: con un `SOMA` de la app en el catálogo, `=SUM(1,2)` se muestra como
  `=SUM(1;2)` en pt-BR.
- Lo que escribe tu código (`SetCell`) es la forma propia de Excel, nombres en inglés incluidos, en todos los idiomas:
  `=SOMA(1,2)` escrita así es `#NAME?`.
- Los códigos de error quedan en inglés, y una página en portugués europeo muestra los nombres en inglés.

## Errores y ciclos

Un error es un valor, uno de los siete de Excel (`#NULL!`, `#DIV/0!`, `#VALUE!`, `#REF!`, `#NAME?`, `#NUM!`, `#N/A`), y
viaja por las fórmulas que lo leen.

Una celda que se lee a sí misma, directamente o por otras, guarda 0, como Excel lo muestra, y las celdas del ciclo no se
evalúan más en ese paso. El controlador nombra una de ellas (`SheetController.Circular`), la barra de estado escribe las
palabras de la página para una referencia circular con su dirección, y la hoja lo anuncia una vez a un lector de pantalla.
Las celdas posteriores al ciclo calculan a partir de ese 0. Dar a una celda del ciclo un valor que lo rompe las recalcula
y borra el aviso.

Al moverse a una celda que guarda una fórmula, un lector de pantalla oye el valor que la celda muestra, como lo lee el narrador de Excel, y la fórmula misma está en la barra de fórmulas.

### Solo lo que una fórmula lee forma un ciclo

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class FormulaCycleGroup" src="src/eQuantic.UI.Sheet.Formulas" -->

Una fórmula puede nombrar su propia celda en una rama que no toma, igual que en Excel: `=IF(C1="",0,B1+1)` en B1 es 0 mientras
C1 está vacía, y no se avisa de nada. B1 es una referencia circular desde el paso en que la fórmula la lee.

## Recálculo

Un paso (una confirmación, un pegado, un relleno, un borrado, Ctrl+Enter, un deshacer, un rehacer, una escritura de la
app) recalcula, una vez y después de todo lo que cada celda lee, solo las celdas que siguen a lo que cambió. Un pegado de
mil números bajo `=SUM(A1:A1000)` evalúa la suma una vez. Un rango se guarda como un área, así que una referencia a
`A1:A100000` no son 100 000 aristas, y el recorrido no tiene recursión, así que la profundidad de una cadena no es un
límite: una cadena de 100 000 celdas cuya cabeza cambia se recalcula en 35 ms en .NET y 274 ms en el navegador,
y una prueba falla en una ejecución diez veces más lenta que esas.

Una búsqueda y una suma condicional leen su rango desde el principio, sin índice por valor, así que una columna de `n` de
ellas sobre `n` filas lee `n` × `n` celdas, cuando la hoja se carga y cuando cambia una celda del rango. 5 000 `VLOOKUP`
(`BUSCARV`) y 5 000 `SUMIF` (`SUMAR.SI`) sobre 5 000 filas tardan 3,1 s en .NET y 7,4 s en el navegador. Con muchas más
filas, calcúlalas en el servidor y escribe cada fórmula con su valor, como abajo.

Una fórmula que tu código de carga escribe con el valor que recibe (`SetValue`, el resultado en caché de un libro) la
siguen los cambios posteriores como una que se calculó.

### El reloj y los dados de la hoja

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class SheetRecalculation" src="src/eQuantic.UI.Sheet" -->

`TODAY` y `NOW` leen el reloj del documento, el mismo que lee el atajo que escribe la fecha de hoy, y `RAND` y `RANDBETWEEN`
los dados del calculador. Ambos son tuyos para cambiarlos, en una prueba o en una hoja que debe mostrar un día pasado:

```csharp
var ledger = new SheetController(calculator: new FormulaCalculator(random: () => 0.5));
ledger.Document.Now = () => new DateTime(2024, 1, 31, 12, 0, 0);
```

## Referencias que siguen a la cuadrícula

*Desde **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="public bool MoveRange" src="src/eQuantic.UI.Sheet" -->

Las referencias de una fórmula siguen lo que ocurre con las celdas que nombran, como las de Excel. El motor reescribe la
fórmula que la hoja ya guarda y nunca la analiza de nuevo, y cada fórmula que cambió, o que lee lo que cambió, se
recalcula una vez.

**Filas y columnas insertadas y eliminadas.** Una inserción mueve toda referencia posterior a la banda según su tamaño,
anclada o no, y ensancha un rango en cuyo interior cae la banda. Una eliminación devuelve lo que queda después, encoge un
rango que la cruza y escribe `#REF!` en el texto de una referencia que queda entera dentro de la banda.

| Antes | Paso | Después |
|---|---|---|
| `=A5`, `=$A$5`, `=SUM(A2:A10)` | dos filas insertadas en la fila 3 | `=A7`, `=$A$7`, `=SUM(A2:A12)` |
| `=SUM(A2:A10)` | una fila insertada en la fila 2 | `=SUM(A3:A11)` |
| `=SUM(A2:A10)` | una fila insertada en la fila 11, justo después del rango | `=SUM(A2:A10)` |
| `=A5+1` | fila 5 eliminada | `=#REF!+1`, valor `#REF!` |
| `=SUM(A2:A10)` | filas 4 y 5 eliminadas | `=SUM(A2:A8)` |
| `=SUM(B2:B3)` | filas 2 a 3 eliminadas | `=SUM(#REF!)`, valor `#REF!` |

Una fórmula en una fila que se mueve va con ella: `=A5*2` en C5 pasa a `=A6*2` en C6 tras insertar una fila en la fila 3.
Un deshacer devuelve el texto y el valor de cada fórmula exactamente. Los restaura desde lo que el paso registró, nunca
desde el `#REF!` que escribió la eliminación, así que `=A5+1` vuelve a ser `=A5+1`, con el valor 5 cuando A5 guarda 4.

**Rellenos, Ctrl+Enter y un pegado de lo que la hoja copió.** El controlador de relleno, ⌘D, ⌘R, Ctrl+Enter sobre una
selección y el pegado de celdas que la propia hoja copió escriben cada fórmula con las referencias relativas movidas por
la distancia desde su origen. Una fila o columna anclada se mantiene, y una referencia movida antes de la primera fila o
columna pasa a `#REF!`. Una línea de fórmulas nunca se continúa como serie: el controlador las copia.

| Origen | Escrita en | Resultado |
|---|---|---|
| B1 `=A1*2` rellenada hacia abajo | B2, B3 | `=A2*2`, `=A3*2` |
| C1 `=$A$1*A1+A$1+$A1` rellenada a la derecha | D1 | `=$A$1*B1+B$1+$A1` |
| `=A1` escrita sobre B1:B3, luego Ctrl+Enter | B1, B2, B3 | `=A1`, `=A2`, `=A3` |
| B2 `=A1` copiada | A1 | `=#REF!` |

**El portapapeles.** Una copia pone en el portapapeles lo que las celdas muestran, como Excel y Sheets: C1 con `=A1` y A1
en 7 pone `7`. La hoja también recuerda las celdas que copió, así que un pegado dentro de ella escribe sus fórmulas
movidas (C5 guarda `=A5` tras pegar C1 allí), mientras que el texto de otra aplicación se escribe tal como se tecleó
(`=A1` pegada en C6 sigue siendo `=A1`). Una hoja sin calculadora copia el texto de las celdas tal como se escribió, porque una entrada que
ninguna calculadora reclama se muestra tal cual. Cortar y pegar escribe las fórmulas recordadas sin moverlas hasta que un
gesto lo enlace con un movimiento.

Una copia termina como el modo de copia de Excel: con Escape, con cualquier edición de las celdas de la hoja (cambiar el tamaño de una fila o columna no lo es) (una entrada confirmada o cancelada, una limpieza, un relleno, Ctrl+Enter, el pegado de otro texto, una inserción, una eliminación o un movimiento), con un deshacer o un rehacer, y con una copia nueva. Mientras vive, dos pegados suyos escriben sus fórmulas movidas, y un corte termina en su primer pegado, tras el cual un segundo pegado de su texto no hace nada, porque Excel vacía su portapapeles cuando se pega un corte (el portapapeles de la plataforma aún guarda el texto, así que otra aplicación puede pegarlo). Cuando una copia termina, el pegado del mismo texto es texto tal como se tecleó.

**Mover un rango.** `SheetController.MoveRange(source, to)` mueve las entradas y los valores de un rango sin cambiarlos y
hace que toda referencia a él lo siga, en un solo paso de deshacer. Responde `false` para un destino fuera de la hoja o
igual al origen.

Un movimiento sobrescribe lo que alcanza, como el cortar y pegar de Excel. Una referencia a una sola celda que el movimiento sobrescribe pasa a `#REF!`, y también un rango cuyas celdas se sobrescriben todas; un rango sobrescrito solo en parte conserva su texto y suma lo que las celdas guardan ahora.

Con D3:D5, G3:G5 y J3:J5 guardando 1, 2 y 3, `E1` en `=SUM(D3:D5)`, `F1` en `=D4`, `H1` en `=SUM(G3:G5)` y `K1` en `=SUM(J3:J5)`, A1 movida a D4, A2 a G3 y A5:A7 a J3:

| Celda | Antes | Después |
|---|---|---|
| `F1` | `=D4` | `=#REF!` |
| `E1` | `=SUM(D3:D5)` | `=SUM(D3:D5)`, una esquina o el medio sobrescritos, conserva su texto |
| `H1` | `=SUM(G3:G5)` | `=SUM(G3:G5)`, conservada del mismo modo |
| `K1` | `=SUM(J3:J5)` | `=SUM(#REF!)`, todas las celdas sobrescritas |

Las referencias a filas y columnas enteras (una columna seleccionada por su encabezado, sea cual sea el tamaño de la hoja) siguen la misma regla que los rangos: `=SUM(A:A)` sigue a la columna A movida y pasa a `=SUM(D:D)`; una columna entera sobrescrita del todo pasa a `#REF!`, y una sobrescrita en parte conserva su texto.

```csharp
// A1 holds 5, B1 holds =A1, C1 holds =A1*2
ledger.MoveRange(new SheetRange(new CellRef(0, 0)), new CellRef(3, 3)); // A1 to D4: B1 holds =D4 and 5
ledger.MoveRange(new SheetRange(new CellRef(0, 2)), new CellRef(4, 2)); // C1 to C5: C5 holds =D4*2 and 10
```

Ningún gesto lo llama todavía: enlazar cortar y pegar y el arrastre del borde a él es una issue posterior del plan de la
hoja ([#986](https://github.com/eQuantic/equantic-ui/issues/986)).

## Editar una fórmula

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="ReferencesOf" src="src/eQuantic.UI.Primitives" -->

Una fórmula en edición se escribe con ayuda, en el editor de la celda y en la barra de fórmulas, en el navegador y en
una ventana Photon. La app no escribe nada para ello: una hoja creada con `new FormulaCalculator()` ya la tiene.

**Referencias coloreadas.** Cada referencia de la fórmula se dibuja en un tono, y el rango que nombra se delinea en la
cuadrícula con el mismo tono, como en Excel. El mismo rango conserva su tono sean cuales sean sus anclas (`A1` y `$A$1`
comparten uno), y las marcas siguen al texto mientras se escribe, antes de que la fórmula esté completa: `=SUM(A1,` ya
dibuja `A1`. El rango que se está señalando (abajo) se delinea con trazos, los demás con línea continua. Los tonos son
`SheetTheme.References`, y un tema que no nombra ninguno recibe tonos derivados de sus series de datos: cada uno
conserva su matiz y se oscurece o aclara hasta que el texto llega a 4,5:1 frente a la celda, en modo claro y oscuro. El
espacio de la hoja en el tema es el único lugar para cambiarlos:

```csharp
public SheetTheme? Sheet => new()
{
    References = [Colors(Variant.Primary).Base, Colors(Variant.Destructive).Base,
                  Colors(Variant.Success).Base, Colors(Variant.Info).Base],
};
```

**Modo Señalar.** Donde un operando puede empezar, es decir, tras `=`, un operador, `(` o el separador de lista de la
cultura, una flecha escribe la referencia de la celda vecina, Shift la extiende a un rango y Ctrl (⌘ en Mac) la lleva
hasta el borde de los datos. Un clic escribe la referencia de una celda, un arrastre la de un rango, y el encabezado de
una columna o de una fila escribe la columna (`F:F`) o la fila (`3:3`) entera, en vez de confirmar la entrada. Escribir
sale del modo Señalar al modo Enter, y F2 pasa al modo Editar. Donde el cursor no está en un lugar así, la flecha y el
clic hacen lo que siempre hicieron.

**F4.** Alterna la referencia bajo el cursor entre `A1`, `$A$1`, `A$1` y `$A1`, y vuelve. Un rango escrito cambia solo el
extremo donde está el cursor, un rango señalado cambia entero, y con texto seleccionado cada referencia sigue el
siguiente estado de la primera. Las referencias cambiadas quedan seleccionadas, y el cambio es un paso del deshacer de
la propia entrada. En Mac, el atajo es ⌘T en una app Photon. En un navegador, ⌘T pertenece al navegador y nunca llega a
la página, así que la tecla allí es F4 (fn+F4 en el teclado de un Mac). La hoja no reclama ninguna de las dos mientras
nada se edita.

**Autocompletado.** Un nombre escrito donde un operando puede empezar abre una lista de los nombres del catálogo que
empiezan por él, las funciones propias registradas por la app incluidas, con la grafía de la cultura. ↑ y ↓ se mueven
por la lista, Tab escribe el nombre y `(` y abre su ayuda, Escape cierra solo la lista, y un clic en un nombre lo escribe
como Tab. La lista es un listbox que un lector de pantalla oye, nombrado por el campo que tiene el cursor. Cuando la
barra de fórmulas lo tiene, la lista y la ayuda quedan bajo la barra, sobre la cuadrícula.

**La ayuda de argumentos.** Dentro de una llamada, una ayuda muestra los parámetros de la función, el opcional entre
corchetes y separados por el separador de lista de la cultura, con el del argumento en que está el cursor marcado. Un
parámetro repetido se expande a medida que se escriben los argumentos: tras `=SUM(1,2,3,` dice
`SUM(..., [number4], [number5], ...)`.

Estas reglas se midieron en Excel para la web el 2026-12-12; lo que no pudo mostrar (las teclas de la propia lista, el
separador en otras culturas, F4 en modo Señalar seguido de una flecha) sigue el comportamiento documentado de Excel y
está marcado en el diseño del cambio.

## Lo que viene después

Un nombre que el catálogo no guarda es `#NAME?`: las matrices que se desbordan sobre las celdas vecinas (`FILTER`, `UNIQUE`)
no se calculan. Varias hojas, rangos con nombre, formatos de número y el archivo XLSX son otras porciones del
[plan de la hoja](https://github.com/eQuantic/equantic-ui/blob/main/docs/SPREADSHEET-PLAN.md). Esta página cubre las
fórmulas de una hoja.

## Relacionado

[Components: la Spreadsheet](ListsAndData-es#spreadsheet-la-cuadrícula-editable) · [Package Architecture](PackageArchitecture-es) ·
[Localization](Localization-es) · [Upgrading](Upgrading)
