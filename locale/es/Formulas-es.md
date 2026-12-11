# Fórmulas

> 🌐 Esta página en: [English](Formulas) · [Português](Formulas-pt-BR) · **Español** · [Français](Formulas-fr) · [Deutsch](Formulas-de)

*Desde **0.2.0-preview.81***  <!-- eq:since 0.2.0-preview.81 symbol="class FormulaCalculator" src="src/eQuantic.UI.Sheet.Formulas" -->

La [Spreadsheet](Components-es#spreadsheet-la-cuadrícula-editable) calcula cuando la app lo pide. El motor es un paquete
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
función cuya respuesta es infinita da `#NUM!`, y un cero negativo es 0. Las funciones que traen los niveles siguientes
(estadística con condiciones, fechas, búsquedas, los nombres en cada cultura) están en [Lo que viene después](#lo-que-viene-después).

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

## Guardada en la forma de Excel, mostrada en la de la cultura

Una celda guarda una fórmula en la forma propia de Excel: `.` como separador decimal, `,` entre argumentos, `TRUE` y
`FALSE`, nombres de función y códigos de error en inglés. El editor de celda y la barra de fórmulas la muestran en la
forma de la cultura, y una fórmula escrita en esa forma se guarda en la de Excel:

| la cultura | escrita y mostrada | guardada |
|---|---|---|
| `en-US` | `=SUM(1.5,2)` | `=SUM(1.5,2)` |
| `pt-BR` | `=SUM(1,5;2)` | `=SUM(1.5,2)` |
| `de-DE` | `=IF(WAHR;1,5;0)` | `=IF(TRUE,1.5,0)` |
| `en-PT` | `=SUM(1,5;2)` | `=SUM(1.5,2)` |

El separador decimal y el separador entre argumentos son los de la propia cultura (el separador de lista de su
`TextInfo`, que llega al navegador con el resto de los datos de la cultura), y las palabras para verdadero y falso son
las que la hoja ya lee. Así una hoja guarda las mismas fórmulas y calcula los mismos valores sea cual sea la cultura que
la lee, y un valor nunca cambia de sentido cuando cambia la cultura de la página. Los nombres de las funciones quedan en
inglés por ahora.

Donde el separador de lista de una cultura es su propio separador decimal (el `en-PT` de .NET escribe una coma para ambos), los argumentos se separan con punto y coma, como hace Excel donde los dos chocarían: `=SUM(1,5;2)`. Cuando cambian las palabras de la hoja para verdadero y falso (el componente recibe el idioma de la app al construirse), todas las fórmulas se recalculan, porque una fórmula escribe un booleano como texto, y lo lee de texto, con esas palabras.

## Errores y ciclos

Un error es un valor, uno de los siete de Excel (`#NULL!`, `#DIV/0!`, `#VALUE!`, `#REF!`, `#NAME?`, `#NUM!`, `#N/A`), y
viaja por las fórmulas que lo leen.

Una celda que se lee a sí misma, directamente o por otras, guarda 0, como Excel lo muestra, y las celdas del ciclo no se
evalúan más en ese paso. El controlador nombra una de ellas (`SheetController.Circular`), la barra de estado escribe las
palabras de la página para una referencia circular con su dirección, y la hoja lo anuncia una vez a un lector de pantalla.
Las celdas posteriores al ciclo calculan a partir de ese 0. Dar a una celda del ciclo un valor que lo rompe las recalcula
y borra el aviso.

Al moverse a una celda que guarda una fórmula, un lector de pantalla oye el valor que la celda muestra, como lo lee el narrador de Excel, y la fórmula misma está en la barra de fórmulas.

## Recálculo

Un paso (una confirmación, un pegado, un relleno, un borrado, Ctrl+Enter, un deshacer, un rehacer, una escritura de la
app) recalcula, una vez y después de todo lo que cada celda lee, solo las celdas que siguen a lo que cambió. Un pegado de
mil números bajo `=SUM(A1:A1000)` evalúa la suma una vez. Un rango se guarda como un área, así que una referencia a
`A1:A100000` no son 100 000 aristas, y el recorrido no tiene recursión, así que la profundidad de una cadena no es un
límite: una cadena de 100 000 celdas cuya cabeza cambia se recalcula en 62 ms en .NET y 215 ms en el navegador,
garantizado por pruebas que fallan por encima de 100 ms y 400 ms.

Una fórmula que tu código de carga escribe con el valor que recibe (`SetValue`, el resultado en caché de un libro) la
siguen los cambios posteriores como una que se calculó.

## Lo que viene después

Esta página describe la primera versión del motor. El resto de la porción 7 del
[plan de la hoja](https://github.com/eQuantic/equantic-ui/blob/main/docs/SPREADSHEET-PLAN.md) llega en versiones
posteriores, y esta página crece con cada una:

- **Referencias que siguen a la cuadrícula (7c):** las inserciones y eliminaciones mueven y encogen referencias, una
  celda eliminada pasa a `#REF!`, un relleno, una copia y Ctrl+Enter desplazan las referencias relativas y mantienen las
  ancladas, y un rango movido lleva consigo las referencias a él.
- **Editar una fórmula (7d):** cada referencia coloreada en el editor y delineada en la cuadrícula con el mismo color, el
  modo Señalar para escribir una referencia con una flecha o una pulsación, F4 para alternar los anclajes, completado de
  nombres de función y una pista del argumento en que está el cursor.
- **Más funciones (7e y 7f):** estadística, lógica y texto con condiciones (`SUMIFS`, `COUNTIF`, `TEXTJOIN`), luego
  fechas, búsquedas y referencias (`VLOOKUP`, `EDATE`, `OFFSET`). Hasta entonces, un nombre que el catálogo no guarda es
  `#NAME?`, y las funciones `DATE` están entre ellos.
- **Nombres en la cultura (7g):** `=SOMA(1,5;2)` en pt-BR, guardada como `=SUM(1.5,2)`.

Varias hojas, rangos con nombre, formatos de número y el archivo XLSX son otras porciones; las fórmulas de una hoja son
lo que cubre esta página.

## Relacionado

[Components: la Spreadsheet](Components-es#spreadsheet-la-cuadrícula-editable) · [Package Architecture](PackageArchitecture-es) ·
[Localization](Localization-es) · [Upgrading](Upgrading)
