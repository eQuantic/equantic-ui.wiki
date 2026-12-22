# Diagnósticos

> 🌐 Esta página en: [English](Diagnostics) · [Português](Diagnostics-pt-BR) · **Español** · [Français](Diagnostics-fr) · [Deutsch](Diagnostics-de)

Todo error y advertencia de compilación que eqc puede imprimir, con lo que significa y qué hacer al
respecto. Los códigos son estables: son lo que buscas, y lo que nombraría una supresión.

Esta página se genera desde la misma referencia que comprueba el repositorio: `docs/DIAGNOSTICS.md`,
sujeta al compilador por `DiagnosticsDocumentedTests`. Un código que el compilador levante, o que
levanten los propios targets de MSBuild del SDK, sin una fila aquí rompe la compilación, igual que
una fila que nombre un código que ya no existe, y también un código que gane un nuevo lugar de
reporte, lo cual no es una regla de estilo: **un código levantado para dos errores sin relación**
pasa una prueba en verde por cada uno, porque los dos nunca se encuentran en una compilación.

Los diagnósticos se imprimen en la forma canónica de MSBuild, así que el IDE y `dotnet build` los
enlazan ambos:

```text
Pages/Counter.cs(14,9): error EQ2002: C# 'goto' cannot be transpiled to JavaScript …
```

## Los que encuentras primero

La mayoría de los builds que se detienen lo hacen en uno de unos pocos códigos, y cada uno tiene el
mismo tipo de arreglo. Aquí están tal como los imprime el build, cada uno con el código que lo
provocó y el código que lo arregla.

### Un archivo, una base de datos u otro servicio: `EQ2112`, `EQ2102`, `EQ2103`

```csharp
private void Open() => SetState(() => _text = File.ReadAllText("draft.txt"));
```

```text
Pages/DraftPage.cs(9,51): error EQ2112: 'System.IO.File' (file-system access) is not available in a client component. Move this to a [ServerAction].
```

El manejador corre en el navegador, que no tiene sistema de archivos. Lee el archivo en una
Server Action, y entrega su texto a la página:

```csharp
[ServerAction]
public Task<string> ReadDraft() => File.ReadAllTextAsync("draft.txt");

private async Task Open()
{
    var text = await ReadDraft();
    SetState(() => _text = text);
}
```

Una base de datos (`EQ2102`) y `HttpClient` (`EQ2103`) pasan a una Server Action del mismo modo.
[Dónde corre tu código](WhereCodeRuns-es#servicios-en-una-acción) muestra cómo una acción llega a
un servicio.

### Esperar una tarea sin `await`: `EQ2004`

```csharp
private void Load() => SetState(() => _orders = LoadOrders().Result);
```

```text
Pages/OrdersPage.cs(19,53): error EQ2004: 'System.Threading.Tasks.Task<System.Collections.Generic.List<Todos.Pages.Order>>.Result' has no JavaScript translation …
```

El navegador ejecuta la página en un solo hilo, así que no puede detenerse y esperar. Haz `await`
de la tarea en su lugar:

```csharp
private async Task Load()
{
    var orders = await LoadOrders();
    SetState(() => _orders = orders);
}

// En Build:
Button("Load", onPressed: () => _ = Load())
```

`.Wait()` detiene el build del mismo modo.

### Reflexión: `EQ2004`

```csharp
Text($"{typeof(Order).Name} list", TypeRole.Title)
```

```text
Pages/OrdersPage.cs(29,21): error EQ2004: 'System.Reflection.MemberInfo.Name' has no JavaScript translation …
```

El navegador no guarda ninguna descripción de tus tipos. Un nombre que conoces al escribir el
código sale de `nameof`, que el build responde:

```csharp
Text($"{nameof(Order)} list", TypeRole.Title)
```

### Comparar texto según la cultura actual: `EQ1004`

```csharp
.. _orders.Where(o => o.Reference.StartsWith(_query)).Select(o => Text(o.Reference)),
```

```text
Pages/OrdersPage.cs(30,35): error EQ1004: 'o.Reference.StartsWith(_query)' matched the string.StartsWith with no StringComparison (.NET searches by the current culture here, which has no search in the browser: pass StringComparison.Ordinal or OrdinalIgnoreCase) …
```

Sin un `StringComparison`, .NET compara según la cultura actual, lo que el navegador no puede
hacer del mismo modo. Di cómo comparar:

```csharp
.. _orders.Where(o => o.Reference.StartsWith(_query, StringComparison.OrdinalIgnoreCase)).Select(o => Text(o.Reference)),
```

### Un método que solo tiene el servidor: `EQ2010`

```csharp
[ServerOnly]
public Task<decimal> SumOrders() => GetService<OrderStore>()!.SumAsync();

private async Task ShowSum()
{
    var sum = await SumOrders();
    SetState(() => _sum = sum);
}
```

```text
Pages/OrdersPage.cs(23,25): error EQ2010: 'Todos.Pages.OrdersPage.SumOrders' is HOST ONLY ([ServerOnly]) and the runtime ships no twin for it, so a client component naming it would fail at hydration rather than here. …
```

`[ServerOnly]` deja el método fuera del navegador, así que el propio código de la página no puede
llamarlo. Un método que la página llama es una Server Action:

```csharp
[ServerAction]
public Task<decimal> SumOrders() => GetService<OrderStore>()!.SumAsync();
```

### Un servicio que la página recibió en el servidor: `EQ2114`

```csharp
public sealed class NotesPage(NoteStore store) : StatefulComponent
{
    private async Task Reload()
    {
        var notes = await store.ListAsync();
        SetState(() => _notes = notes);
    }
}
```

```text
Pages/NotesPage.cs(37,27): error EQ2114: 'NotesPage' uses 'store', which only the server has, at 'store.ListAsync()': a method is called on it. …
```

El servidor construye la página con `store`, y el navegador la construye sin él. Llama al servicio
desde una Server Action, y haz que el manejador llame a la acción:

```csharp
[ServerAction]
public Task<List<Note>> LoadNotes() => store.ListAsync();

private async Task Reload()
{
    var notes = await LoadNotes();
    SetState(() => _notes = notes);
}
```

## EQ0xxx: el host de compilación

El proceso `eqc` en sí, antes o alrededor de una compilación.

| Código | Significado | Qué hacer |
|---|---|---|
| `EQ0000` | Un error de compilación llegó sin código propio. | Lee el mensaje: falta el código, no el diagnóstico. |
| `EQ0001` | eqc se cayó. | Un fallo en el compilador. El mensaje lleva la excepción; repórtalo con el código fuente que lo provocó. Un caso no es del compilador: los proyectos que la app referencia no pudieron leerse desde su fuente, porque la lista que el SDK escribió para la compilación no está o no tiene ningún proyecto, o un ensamblado o un proyecto que nombra no está. El mensaje nombra qué no se cumplió, y la compilación se detiene ahí, ya que seguir escribiría una página que nombra tipos que nada importa (*Desde 0.2.0-preview.62*). Compila de nuevo, y repórtalo si persiste. |
| `EQ0002` | La lista de referencias de MSBuild está vacía, así que el modelo semántico se construiría desde una compilación incompleta y los argumentos nombrados podrían emitirse en el orden equivocado. | Recompila (`dotnet build`). Si persiste, `CompileEQuanticUI` corrió sin `FindReferenceAssembliesForReferences`. |
| `EQ0003` | El conjunto del runtime, entregado al build por su manifiesto (`runtime.modules.json`), no tiene un módulo que exporte un tipo que la app nombra. El manifiesto lo escribe el build del Server, así que el build y el SDK que trae el tipo discrepan. | Compila contra el SDK que trae el tipo, o ejecuta `dotnet restore --force`. |

## EQ1xxx: todavía no existe traducción

Un hueco en el compilador, no en tu código. La construcción es C# legal y podría traducirse; hoy
nada lo hace. Estos son los códigos que se encogen a medida que el compilador crece.

| Código | Significado | Qué hacer |
|---|---|---|
| `EQ1001` | Una clase de **expresión** de C# no tiene estrategia de transpilación. | Reescríbela en una forma transpilable, o añade una estrategia de conversión para la construcción. |
| `EQ1002` | Una clase de **sentencia** de C# no tiene estrategia de transpilación. | Como arriba. |
| `EQ1003` | Un **nodo** de C# (ni expresión ni sentencia) no tiene estrategia. | Como arriba. |
| `EQ1004` | Una estrategia **coincidió** con la construcción pero esta forma exacta no tiene emisión: la traducción sería silenciosamente incorrecta, así que se detiene. | Reescribe la forma, o añade el caso que falta a la estrategia. |
| `EQ1005` | Dos tipos comparten el nombre de su gemelo, que los espacios de nombres no separan. Dos tipos de la app, o de los proyectos que referencia, con el mismo nombre o con nombres que difieren solo en mayúsculas (un archivo en Windows y en macOS), en dos archivos o en uno: sus gemelos serían UN archivo y el segundo sobrescribiría al primero. O un módulo nombra un tipo de la app y uno del SDK con un mismo nombre, el record `Text` de la propia app junto al `Text` del vocabulario, o un record llamado `Card` en una pantalla que muestra el `Card` del SDK: el módulo importa el nombre una vez, así que el código que construyó uno recibiría el otro en el navegador. Lo que solo nombra el código de servidor (un miembro `[ServerOnly]`, el cuerpo de una Server Action) no es nombre del módulo. | Renombra el tipo de la app. |
| `EQ1006` | *(advertencia)* Un tipo está declarado en más de un lugar y eqc emite un módulo por declaración, así que el gemelo solo tiene los miembros de la primera declaración. | Combínalas en una sola declaración, o mantén juntos en una los miembros que un componente usa juntos. Es inocuo cuando las otras mitades son solo de servidor, que es por lo que no detiene la compilación. |
| `EQ1007` | Un nombre de método declarado dos veces en un tipo: dos sobrecargas, o dos nombres que bajan a uno (`Foo` y `foo`). C# distingue las sobrecargas por sus parámetros, y una clase de JavaScript tiene un miembro por nombre, así que el gemelo se quedaría con una de ellas y toda llamada llegaría a esa: una clase, un record o una clase estática se quedaría con la ÚLTIMA, un componente con la PRIMERA, todo en silencio. Un método estático y uno de instancia pueden compartir nombre, las dos mitades de un método parcial son un método, y también las de una propiedad, un indexador o un evento parcial, escritos desde la mitad que los implementa (*Desde 0.2.0-preview.69*), y una implementación explícita de interfaz toma el nombre de la interfaz, que ningún renombrado puede cambiar, así que la comprobación de sobrecargas la deja fuera; junto a un default de otra interfaz toma el nombre de su miembro como cualquier miembro, y se comprueba. Dos defaults que una clase toma de interfaces distintas, o un default y un miembro que la clase declara, aterrizan en un nombre del mismo modo, y lo mismo los mismos pares a lo largo de la cadena de clases: un miembro que una clase derivada declara con el nombre de un default que su base toma (salvo que implemente el miembro de interfaz de ese default, listando la clase la interfaz de nuevo), un default con el nombre de un miembro que una base declara, y dos defaults de miembros de interfaz distintos, uno tomado por una base y otro por la clase derivada. Un indexador toma dos nombres en su gemelo, `item` para su getter y `setItem` para su setter, así que un segundo indexador, o cualquier miembro que el gemelo tenga con esos nombres (un método, un campo, una propiedad, un evento, un parámetro de constructor primario que un miembro lee, y cualquier parámetro de un componente) aterriza en el mismo miembro, y el mensaje nombra qué renombrar. Una implementación explícita del indexador de una interfaz tiene `item` y `setItem`, a los que llega todo acceso por la interfaz, y el indexador propio del tipo junto a ella toma nombres propios; lo que un acceso por una interfaz no puede distinguir, dos implementaciones explícitas o una junto a un indexador o a un default que responde a otra interfaz, se rechaza. Los miembros de instancia de un record o de un struct que aterrizan en un nombre también se rechazan: su gemelo guarda el estado de cada instancia como propiedades propias y sus métodos y propiedades calculadas en su prototipo, así que dos de ellos compartirían una ranura (`struct S(int x) { public int X { get; } = x * 2; }` respondería `6|6` para `3|6`) o el constructor escribiría uno sobre el otro (`readonly struct Money(decimal amount) { public decimal Amount => amount; }` lanzaría en `new`). Un miembro que el cuerpo declara con el nombre propio de un parámetro posicional es la propiedad de ese parámetro, y un parámetro de constructor primario leído solo por un inicializador no lo guarda ninguna instancia (*Desde 0.2.0-preview.61*). Una clase simple guarda del mismo modo un parámetro de constructor primario que un miembro lee, así que uno que aterrice en el nombre de otro miembro se rechaza: `class Greeter(string name) { public string Name => name.ToUpper(); }` respondería el parámetro para `Name` (*Desde 0.2.0-preview.61*). Un CAMPO de instancia de una clase simple, caso aparte de otro miembro, no se rechaza: se mueve a una ranura propia, `value$` junto a `Value`, toda lectura y escritura suya llega a esa ranura, y la propiedad, el método o el evento conserva su nombre (*Desde 0.2.0-preview.61*). Dos parámetros de un constructor primario que aterrizan en un nombre (`x` junto a `X`) se rechazan por igual en una clase, un record y un struct: el constructor del gemelo los nombra en camelCase, y una función no puede tomar dos parámetros de un nombre (*Desde 0.2.0-preview.61*). Un método que OCULTA un miembro heredado, con `new` o con la misma firma y sin `override`, no es un segundo método: su gemelo lo guarda con un nombre propio (`name$1`), y una llamada enlazada al miembro oculto sigue llegando a él, así que no se rechaza; uno que oculta un miembro y responde a una interfaz sí, ya que una llamada por la interfaz llega al nombre del miembro oculto (*Desde 0.2.0-preview.61*). Lo mismo un método junto a una implementación explícita de interfaz de su nombre, que tiene ese nombre: uno que además responde a otra interfaz se rechaza, ya que una llamada por esa interfaz llegaría a la explícita (*Desde 0.2.0-preview.61*). Una implementación explícita que devuelve lo que responde el miembro que tiene su nombre (`string IBar.Run() => ((IFoo)this).Run();`, `string IFoo.Run() => Run();`, `int IVal.Value => Value;`, con sus parámetros pasados tal como llegaron, sobre `this` y sin pasar por un miembro que un tipo derivado pueda sobrescribir, y el valor devuelto tal como estaba: un número ampliado a `long`, una struct encajada en una copia, un `as` o una conversión hacia abajo, un `out` o un `ref`, un array entregado a un parámetro `params` y un cuerpo async no son un paso de la llamada, y el stub de una server action o un miembro mantenido en el servidor es donde uno termina) no se escribe: ese miembro responde a toda llamada por cada interfaz, así que un método al que pasa la llamada conserva su nombre, y no se rechaza por responder a otra interfaz. Toda otra se escribe con el nombre de su miembro, al que llega una llamada por la interfaz sea cual sea el tipo que la implementa, así que lo demás que el twin tendría con ese nombre a lo largo de su cadena se rechaza, donde el navegador se quedaría con uno de ellos en silencio (`IFoo.Run()` e `IBar.Run()` responderían ambos como el de `IBar`, y uno que pasara la llamada al otro, escrito el último, se llamaría a sí mismo hasta desbordar la pila): dos implementaciones explícitas de un nombre (miembros de dos interfaces, o una interfaz sobre dos argumentos de tipo, también estáticas), una junto a una propiedad, un evento o un override del propio tipo (un campo estático junto a una estática explícita de su nombre pasa a una ranura propia, *Desde 0.2.0-preview.69*), una con el nombre de un miembro que tiene una base declarada en el código fuente (el de un método abstracto incluido, que sus overrides llenan), salvo que sea la implementación explícita de la base del mismo miembro de interfaz, que el tipo reimplementa, y una con un nombre que el runtime lee de todo objeto, `equals`, `getHashCode` o `toString` (*Desde 0.2.0-preview.66*). Un `Equals` tipado, cualquier sobrecarga de `Equals` que no sea `Equals(object)`, también guarda un nombre propio (`equals$1`, numerado a lo largo de la cadena de clases, las implementaciones explícitas primero), así que dos de ellos en un tipo, o uno junto al de la base, no se rechazan, y cada llamada llega a la sobrecarga a la que se enlaza (*Desde 0.2.0-preview.64*). El gemelo de una secuencia tiene una iteración y un `current`, así que un tipo que implementa `IEnumerable<T>`, o `IEnumerator<T>`, sobre dos tipos se rechaza, ya que LINQ, un spread y un `foreach` sobre cada uno de ellos recorrerían una sola secuencia, y lo mismo un `GetEnumerator()` no genérico o un `Current` que el gemelo guarda como uno con el miembro que conserva, donde responde de otro modo, lo cual C# permite. Uno que devuelve lo que ese miembro responde (`IEnumerator IEnumerable.GetEnumerator() => GetEnumerator();`, `object IEnumerator.Current => Current;`) responde igual, y se guarda como uno (*Desde 0.2.0-preview.61*). TODO OTRO PAR de miembros de un tipo que aterriza en una misma clave de su gemelo, el mismo nombre bajado y el mismo carácter estático, también se rechaza, sea cual sea la clase de cada miembro: un campo, una constante, una propiedad, un evento, un método, un operador, una conversión, la propiedad, el indexador o el método de un bloque de extensión, y el parámetro de un constructor primario que el gemelo guarda, que en un componente es todo parámetro, leído o no, porque su constructor escribe en la instancia cada uno que recibe, salvo que solo inicialice la propiedad automática o el campo de su nombre, en mayúsculas o minúsculas, sin nada que convertir entre los dos (`PolicyHref { get; init; } = policyHref`), que el gemelo guarda como ese miembro (*Desde 0.2.0-preview.66*). Dejado al navegador, se quedaría con uno de ellos: un campo estático tomaría el lugar de un descriptor de acceso o de un método estático de su nombre al definirse la clase (`static int next;` junto a `static int Next() => ++next;` haría de `Next()` "not a function", por eso el campo se aparta, ver más abajo), un valor guardado en cada instancia ocultaría un descriptor de acceso o un método de su nombre (el `label` de un componente junto a `Label => label.ToUpper()` respondería `x`), y dos `operator +` de un tipo, que el gemelo nombra solo por su símbolo, responderían uno por el otro. Lo que el gemelo guarda como un solo miembro sigue en pie: los dos descriptores de acceso de una propiedad, el campo de una clase simple junto a un miembro de su nombre, que pasa a una ranura propia (`name$`), el campo estático de cualquier tipo junto a un miembro estático de su nombre, de su tipo o de su cadena, una constante incluida, que pasa a una ranura propia del mismo modo (el idioma del campo de respaldo, `private static int count;` junto a `public static int Count`, *Desde 0.2.0-preview.69*), y un método que guarda un nombre propio; una autopropiedad estática es el miembro que quien llama lee por su nombre, y sigue rechazada junto a un método estático de su nombre; el campo de un componente no se mueve, porque el servidor lo hidrata por su nombre. Un miembro en un nombre que el gemelo guarda él mismo se rechaza igual: el `constructor` de una clase (el de un componente es de su base del runtime, que guarda EQ2011) y su `prototype` estático, que JavaScript da a toda clase (un método `Constructor()` dejaría un módulo que no se analiza), el `with` de un record o de un struct, y `equals`, `getHashCode`, `toString` y `toJSON`, que el runtime y JavaScript piden a cualquier valor, un componente incluido, donde .NET llama a `Equals(object)`, `GetHashCode()` y `ToString()`, y nunca a un `ToJSON`. Un override de `Equals(object)`, `GetHashCode()` o `ToString()` es el miembro al que .NET llama ahí, y el gemelo lo escribe en lugar del suyo, así que sigue en pie, mientras que un override de un `Equals` tipado que declara una base ocupa el nombre propio de aquel y deja en su lugar el `equals` del gemelo; una sobrecarga (`ToString(string)`, `GetHashCode(int)`) o un `With(int)` se rechaza. También se rechaza un default que la clase toma de una interfaz, o un helper privado copiado con él, en cualquiera de esos nombres, incluido el `constructor` de un componente, porque EQ2011 solo lee lo que un componente declara. Una implementación explícita de interfaz queda fuera, como para las sobrecargas. Una clase estática anidada en un tipo es un módulo propio, que se comprueba una vez, como tal, y una `[ServerOnly]`, que no es módulo, no se comprueba. A lo largo de la cadena de clases cada par se juzga como los de un solo tipo (*Desde 0.2.0-preview.69*): una propiedad, un evento, un campo o un método que una clase derivada declara en la clave que guarda un miembro de una base declarada en el código fuente, estáticos incluidos, cuando uno de los dos no es un método, se rechaza, con el archivo y la línea de la base (`Base.Size => 3` bajo un `size()` derivado haría de `new Derived().Size` una función, y el campo de un componente ocultaría un getter derivado de su nombre); un override, un método que oculta un miembro y guarda un nombre propio, y un campo que cambia de ranura siguen en pie. Una propiedad o un evento de instancia que oculta con `new` un miembro del mismo nombre de la base también se rechaza, porque una lectura por el tipo base llegaría al derivado, mientras que uno estático que oculta un estático del mismo nombre de la base sigue en pie, cada uno alcanzado por su propia clase. Un EVENTO por defecto toma los dos nombres de sus accesores, `$add$<e>` y `$remove$<e>`, así que dos eventos por defecto con un mismo nombre se rechazan. | Dale a cada sobrecarga su propio nombre, y quédate con un indexador (`Compare` y `CompareLines`); renombra el miembro de un record o de un struct que se encuentra con otro (un campo privado `_amount`, un parámetro de constructor primario por lo que guarda), y el parámetro de constructor primario de una clase que se encuentra con un miembro, o guárdalo en un campo propio (`private readonly string _name = name;`). Implementa `IEnumerable<T>` sobre un tipo y entrega otra secuencia por un miembro propio (`public IEnumerable<string> Names => …`), y devuelve lo que devuelve el miembro que el gemelo conserva desde un `GetEnumerator()` no genérico o un `Current`, a través de él. Haz que una implementación explícita devuelva lo que responde el miembro con que se encuentra, donde los dos responden igual (`string IBar.Run() => ((IFoo)this).Run();`), o da a uno de los miembros de las interfaces un nombre propio. El árbol enlazado dice a qué sobrecarga enlaza cada llamada, así que este es un hueco que el compilador puede cerrar nombrando las sobrecargas por separado, como hace con los operadores definidos por el usuario. Renombra uno de dos miembros en una misma clave (una autopropiedad estática junto a un método estático de su nombre, el campo `_label` de un componente junto a `Label`, un miembro derivado en la clave de su base), quédate con un `operator +` y escribe el otro como un método de nombre propio, y dale un nombre propio a un miembro en un nombre que el gemelo guarda (`Resized(int)` para el `With(int)` de un record, `Format(string)` para `ToString(string)`). |
| `EQ1008` | Una clase se apoya en un miembro de interfaz por defecto de una interfaz compilada en un ensamblado referenciado fuera del SDK. JavaScript no tiene interfaces, así que eqc escribe cada default que una clase toma en su gemelo: convertido desde la fuente de la interfaz cuando la compilación la tiene, y delegado a la copia del runtime para las interfaces propias del SDK (`IAppTheme`, `ICodeLanguage`, `ICodeCompletionProvider`), las interfaces públicas de los ensamblados que el runtime provee. La interfaz de cualquier otro ensamblado no tiene ninguna de las dos, cualquiera sea el namespace que declare, así que el gemelo no tiene tal miembro y una llamada a él en el navegador encontraría undefined. Lo mismo para un default que usa un miembro estático de una interfaz, que no tiene forma de JavaScript que lo guarde. | Declara el miembro en la clase, o mantén la clase fuera del código de cliente. |
| `EQ1009` | Un constructor de un record, de un struct o de una clase simple al que su gemelo no puede llegar (el de una clase simple *Desde 0.2.0-preview.61*). Una clase de JavaScript tiene un constructor, así que su gemelo toma una rama por constructor de C# según cuántos argumentos llegaron, contando sus parámetros opcionales: cada constructor que hace su propio trabajo (el primario, o uno explícito que no encadena con `: this(…)`) enlaza sus parámetros, fija los miembros, llama al constructor de su base y ejecuta su cuerpo, y cada uno que encadena ejecuta aquel al que encadena tras evaluar los argumentos de la cadena. Un constructor que toma un número de argumentos que otro también toma no puede distinguirse de él, y uno que encadena a un constructor que a su vez encadena, o `: this()` al constructor implícito de un struct junto a constructores propios, llega a su trabajo por nada. El constructor de copia de un record (`protected R(R original)`) no es una rama: `new` nunca llega a él (*Desde 0.2.0-preview.61*). Tampoco lo es el constructor que solo llaman las serializaciones de .NET, `(SerializationInfo, StreamingContext)`, que la plantilla de excepción de Visual Studio escribe junto a `(string, Exception)`: el navegador no tiene `SerializationInfo`, y una clase de excepción de la app es una clase cuyos constructores se comprueban como los de cualquier clase (*Desde 0.2.0-preview.61*). Una llamada de una que el navegador haría, un `new`, o la cláusula `: base(…)`, `: this(…)` o de base de un constructor que el gemelo escribe, se rechaza, ya que sin rama para ella la llamada ejecutaría otro constructor de dos argumentos (`new Snap(info, context)` ejecutaba `Snap(string, string)`); la propia de la plantilla llama a la de su base, no es una rama, y no hace ninguna llamada (*Desde 0.2.0-preview.61*). | Dale al constructor un número de argumentos propio, o encadénalo a uno que haga su propio trabajo. Una fábrica estática (`static Coded FromText(string text) => new(text.Length)`) dice lo mismo sin un segundo constructor. Construye un objeto cuyo constructor de serialización alcance una llamada a través de otro de sus constructores. |

## EQ2001–EQ2020: la construcción no puede cruzar

No es un hueco: no hay equivalente en el navegador, o una traducción tendría que ser una conjetura.
Estos no se encogen con el trabajo del compilador: son la forma del destino.

| Código | Significado | Qué hacer |
|---|---|---|
| `EQ2001` | Una construcción de C# sin equivalente en tiempo de ejecución en el navegador (intrínsecos de referencia tipada: `__makeref`, `__reftype`, `__refvalue`, punteros). | Reestructura sin ella. |
| `EQ2002` | `goto`. | Reestructura con bucles y condicionales, o con un `break`/`continue` etiquetado (esos SÍ se traducen). |
| `EQ2003` | `new T()` sobre un parámetro de tipo: los argumentos genéricos se borran en tiempo de ejecución en JavaScript, así que el tipo concreto es desconocido. | Pasa una fábrica (`Func<T>`) o el valor ya construido. |
| `EQ2004` | Un miembro sin traducción a JavaScript: un método de extensión cuya clase declarante no es parte de esta compilación, o una llamada para la que el transpilador no mapea nada (`Stopwatch.StartNew`, Roslyn…) dentro de una clase que refleja, escrita cualificada o alcanzada a secas por `using static` (`WriteLine` bajo `using static System.Console`, *desde 0.2.0-preview.60*). También una propiedad o un campo de un tipo .NET que ningún valor en el navegador lleva, reportado una vez en la cabeza de una cadena (`CultureInfo.CurrentCulture` en `CultureInfo.CurrentCulture.NumberFormat.NumberDecimalSeparator`, `Environment.NewLine`, `TimeZoneInfo.Local`, `typeof(T).Name`, el `Capacity` de una lista), que saldría como un nombre que nada define y leería undefined o lanzaría en el navegador (*desde 0.2.0-preview.64*). También un valor `System.Range` almacenado en vez de usado para indexar, o entregado a un indexador que toma el propio `Range` (`this[Range r]`, *desde 0.2.0-preview.61*). Un grupo de métodos de un miembro que ningún gemelo lleva es el delegado que es su llamada, así que un grupo cuya llamada no tiene traducción falla con el mensaje de la propia llamada, en el grupo (`Func<string, string, IFormatProvider, TimeSpan> read = TimeSpan.ParseExact`), y también un grupo cuyo método devuelve un valor por un parámetro `out` o `ref`, y un delegado con tales parámetros construido a partir de otro. También un miembro de una fecha, una hora, un instante o un intervalo que su gemelo no lleva (`TimeSpan.TryFormat`, `DateTime.ToBinary`); un static de un tipo de PAQUETE, de un ensamblado del que la compilación no tiene la fuente, leído, llamado o alcanzado por `using static`, y una construcción de uno, nombrados con el ensamblado (`Status.Label`, `new Gauge("a")`), mientras un valor suyo que el servidor envía sigue leyendo sus miembros y una constante y el miembro de un enum son sus valores; una construcción de un tipo de .NET que ninguna estrategia construye (`new Random()`, `new Stopwatch()`); y una interpolación hecha `FormattableString` o `IFormattable` fuera de `FormattableString.Invariant`, `FormattableString.CurrentCulture` y `string.Create(provider, …)` (*desde 0.2.0-preview.64*). También `GetType()` fuera de una comparación de tipos en tiempo de ejecución, y `MemberwiseClone()`, llamados o tomados como grupo de métodos, una cadena de lecturas que parte de uno de ellos (`x.GetType().Name`) señalada una sola vez, en su raíz (*desde 0.2.0-preview.64*). También una comparación de tipos en tiempo de ejecución que el navegador no sabe distinguir, un receptor guardado como número, cadena o array, o a través de `object` o de una interfaz (`o.GetType() == typeof(int)`), mientras que la de excepciones y de clases y structs cuyos valores construye el navegador se traduce; y una guarda de argumento sobre un tipo que el navegador no guarda como número o no sabe ordenar como .NET (`ThrowIfNegative` de un `nint`, `ThrowIfGreaterThan` de un `Guid`) (*desde 0.2.0-preview.68*). Un miembro de una API que solo un servidor tiene (archivos, red, hilos del sistema) nunca es este código: es de la frontera del cliente (`EQ2102`–`EQ2107`, `EQ2112`), dicho una vez en la llamada. También una prueba de tipo o `as` de un tipo de paquete, que ningún twin puede responder. | Usa un miembro de instancia o trae la fuente declarante; añade una estrategia; para el nombre de un tipo, escribe `nameof(T)`, y lee los datos de una cultura o de la máquina en una `[ServerAction]` que entregue la respuesta al navegador; para un rango, indexa con él directamente (`text[a..b]`), o dale al tipo un `Length` (o un `Count`) y un `Slice(int start, int length)`, que un rango llama; construye el tipo de un paquete y lee sus statics en un `[ServerAction]`, o referencia el proyecto en el que está escrito, cuyos tipos sí se compilan; llama a un método con un `out` donde se necesita su valor; mueve la llamada detrás de un `[ServerAction]`; o, cuando la clase entera solo corre en el servidor, marca la CLASE `[ServerOnly]` y no se emite módulo para ella (0.2.0-preview.46). |
| `EQ2005` | Un iterador infinito. Los iteradores se MATERIALIZAN en un arreglo, así que el bucle correría para siempre en vez de producir perezosamente. | Dale un fin al bucle (una cota, un `yield break`), o toma lo que necesitas dentro del método. |
| `EQ2006` | El miembro no se enlaza en el modelo semántico, así que cualquier traducción sería una conjetura. | O el código no compila, o a eqc le faltan referencias o fuentes generadas. Nunca se conjetura: ver [Compilador](Compiler). |
| `EQ2007` | Un comparador que cambia lo que una colección considera igual o en orden: el argumento `with(…)` de una expresión de colección más allá de una pista de capacidad, o un comparador entregado al constructor de una colección (`new Dictionary<string, T>(StringComparer.OrdinalIgnoreCase)`) o a un operador de LINQ que encuentra sus claves o sus elementos por él (`ToHashSet`, y `ToDictionary`, `ToLookup`, `GroupBy` y `Distinct` *desde 0.2.0-preview.61*). Una lista, un conjunto o un diccionario encuentra un elemento por la igualdad por defecto de su tipo y no toma otra: los comparadores por defecto y `StringComparer.Ordinal` pasan. Una ordenación o una búsqueda binaria toma el comparador por defecto del tipo, un `Comparison<T>`, los seis de un `StringComparer`, `Comparer<T>.Create` y un comparador que escribas, y rechaza solo uno que ningún gemelo lleva (un `StringComparer` hecho para una cultura, un comparador que una biblioteca compiló). | Quita el comparador, o normaliza las claves tú (pásalas a minúsculas a la entrada y en cada búsqueda). Para una ordenación, pasa un `Comparison<T>`. |
| `EQ2008` | Sintaxis de consulta usando `join`, `let`, un segundo `from`, o `into`: su traducción a C# pasa por identificadores transparentes generados por el compilador. También las formas de inicializador con cerca. | Reescribe en sintaxis de método, donde todo operador está soportado. |
| `EQ2009` | Un componente está declarado más de una vez en un archivo (declaraciones parciales). eqc emite un módulo por declaración y no puede fusionarlas. | Combina los miembros en una sola declaración. |
| `EQ2010` | Un símbolo que el framework mantiene en el HOST, un tipo o un único miembro marcado `[ServerOnly]`, nombrado desde código de cliente. El runtime no entrega gemelo, así que la referencia compilaría, emitiría y fallaría en la hidratación con «does not provide an export named» mientras el SSR seguiría respondiendo 200. Un método de extensión llamado sobre un valor que cruza nombra también su hogar: `curve.Ease(t)` es `CurveEvaluator.Ease(curve, t)`, y fallaría en la llamada. Un tipo declarado dentro de uno que nunca cruza (una clase `[ServerOnly]` o un atributo) tampoco tiene gemelo, como su dueño no tiene ninguno, mientras que uno declarado dentro de una clase de excepción de la app cruza como esa clase, así que el código de cliente que llega a él se rechaza igual, como sea que llegue: su nombre, un alias, `using static`, un operador o una conversión que su valor trae, o un cero. Un módulo que importaría su gemelo lo reporta en la declaración que contiene la referencia (*Desde 0.2.0-preview.61*). Un miembro marcado `[ServerOnly]` se rechaza donde sea que el código de cliente lo nombre, incluido el código de su propio tipo: un componente deja tal método fuera de su gemelo, y su propio `Build` llamándolo sería una llamada a un miembro que el gemelo no tiene (*Desde 0.2.0-preview.62*). Una clase, una clase estática y un record también lo dejan fuera de los suyos. Un descriptor `add` o `remove` de un evento marcado `[ServerOnly]`, queda fuera de todo gemelo del mismo modo, y un `+=` o `-=` en código de cliente que lo llama se rechaza (*Desde 0.2.0-preview.69*), y también una suscripción a través de una interfaz que el evento implementa o de un evento virtual que sobrescribe, cuando su accesor es solo de servidor. Una llamada o un grupo de métodos que llega a tal método a través de su contrato, el miembro de interfaz que implementa o el método que sobrescribe, también se rechaza, nombrando el método, siempre que su receptor pueda ser el tipo que lo mantiene: el contrato no lleva atributo, así que `((IShape)new Circle()).Area()` compilaría y lanzaría un TypeError en el navegador, y una llamada a través de una base ejecutaría el método de la base donde .NET ejecuta el del servidor. Una llamada ligada a un método que no es `[ServerOnly]`, una llamada a través de `base`, una llamada hecha sobre un tipo que no puede contener el método, y un contrato que ningún código de cliente llama (una interfaz de servidor que una página cumple en el servidor) compilan, en la app y en los proyectos que esta referencia. El receptor de una interfaz variante también puede contenerlo: `ISource<object>` contiene un `StringSource : ISource<string>`, y `ISink<string>` un `ObjectSink : ISink<object>`, mientras que `ISource<int>` no contiene ninguno de los dos. Un miembro `[ServerOnly]` se rechaza como grupo de métodos sin calificar, como ya lo era a través de `this.`, y también el de un bloque de extensión, que ningún gemelo contiene. Un operador o una conversión `[ServerOnly]` se rechaza dondequiera que el código de cliente lo aplique: una conversión, implícita o escrita como cast, una asignación compuesta, una igualdad de tuplas, el elemento de un foreach y la parte de una deconstrucción, donde `Amount a = 7` compilaría y llamaría a `Amount.fromInt(7)`. También se rechaza un método `[ServerOnly]` que C# llama por el código sin nombrarlo: `Deconstruct` en una deconstrucción, `Dispose` en un `using`, y `GetEnumerator`, o el `MoveNext`, el `Current` o el `Dispose` del enumerador que devuelve, dondequiera que se lea una secuencia, un `foreach`, un spread `[.. xs]` o un operador LINQ. Un miembro de instancia de un tipo para el que el build no escribe módulo se rechaza donde el código de cliente lo lee de un valor, cuya posición no nombra tipo, salvo que la expresión del valor ya contenga un rechazo: `ledger.Describe()` sobre un parámetro se escribiría como `ledger.describe()`. Un tipo de la app, o de un proyecto que esta referencia, para el que el build no escribe módulo se rechaza donde sea que el código de cliente escriba su nombre, tanto uno de primer nivel como uno anidado: uno marcado `[ServerOnly]`, uno sobre una base `[ServerOnly]`, una clase de atributo, y el cero de una struct `[ServerOnly]`. Una llamada, una lectura, `using static`, un grupo de métodos, una construcción, un operador, una extensión, una prueba de tipo, la anotación de una variable local o de un miembro, y la respuesta o el parámetro de una Server Action lo nombran cada uno. Una posición que el módulo escribe como nada es libre: el campo o el parámetro de un componente (anotado `any`), un cast, un `nameof`, el cero de un tipo por referencia, el argumento de tipo de una lista de bases, que ningún gemelo escribe, el tipo de la clave o del valor de un diccionario (anotado `any` junto con el diccionario), y una cadena literal que contiene el nombre. El código que nunca cruza lo nombra libremente: el cuerpo de un `[ServerAction]`, un miembro `[ServerOnly]`, otra clase `[ServerOnly]`. Un componente cruza como sea que esté marcado. También un override `[ServerOnly]` de `ToString`, `Equals(object)` o `GetHashCode` en un tipo que cruza, informado donde se declara: el runtime llama a esos miembros por su cuenta para el texto y la igualdad, y ningún twin lo guarda. | Llámalo desde código de servidor: un `[ServerAction]`, una clase `[ServerOnly]`, o un realizador. Nunca desde el `Build` de un componente. Una llamada a través de un contrato también se hace desde código de servidor, o se quita el `[ServerOnly]` del método para que cruce. A diferencia de `EQ2004` esto es una DECISIÓN, no un hueco: añadir una estrategia no es la respuesta. |
| `EQ2011` | Un miembro que tomaría un nombre que el componente del runtime ya usa. C# mantiene aparte un parámetro de constructor primario, un campo y una propiedad, y los escribe distinto del camelCase del runtime; JavaScript lo pliega todo sobre `this.<name>`, así que la asignación reemplaza al miembro del runtime y la página falla solo en el navegador. La lista se lee del runtime vivo, nunca se escribe a mano. | Renombra el miembro. Un `override` está exento: el `Build` de un componente está hecho para reemplazar el `build` del runtime, y reemplazar un miembro de la base es para lo que uno sirve, pero un método simple no lo está: `public void Mount() { }` no sobrescribe nada y aun así emite `mount()` sobre el propio del runtime, así que el componente nunca se monta. |
| `EQ2012` | Un `[ServerAction]` en un componente ABSTRACTO. El servidor registra una acción con el nombre del componente CONCRETO que la lleva, salta los tipos abstractos y recorre los métodos heredados, así que sirve `Tile/Load` mientras un stub emitido en la base invocaría `CardBase/Load`. Nada sirve ese id y la página recibe «action not found», en ambos lados en silencio. | Declara la acción en el componente concreto. Un alias no es la respuesta: el descriptor lleva el TIPO de componente sobre el que invocar, así que dos hijos que heredan una acción le dan dos respuestas al id de la base; el dueño de una acción heredada es una decisión, no un parche. |
| `EQ2013` | Un tipo del vocabulario cuya mitad de navegador revive los valores de un argumento de tipo (`ServerTopic<T>`) se construye donde ese argumento es, o contiene, un parámetro de tipo, como en `static ServerTopic<T> Topic<T>(string name) => new(name)`. JavaScript borra el tipo ahí, así que el topic no llevaría spec y toda carga llegaría a sus suscriptores sin revivir: un decimal o un long como el texto que escribe el cable, un record sin sus miembros. | Construye el topic donde su tipo de carga es concreto, como miembro estático del tipo que declara los topics de la app: `static ServerTopic<RoomEvent> Room(string id) => new($"room:{id}")`. Ver [Eventos de servidor](ServerEvents). |
| `EQ2014` | Un tipo de excepción se construye o se prueba donde un argumento de tipo que lleva, el suyo o uno de un tipo en el que está anidado, es, o contiene, un parámetro de tipo, como en `static Exception Of<T>() => new Failed<T>()`, `catch (Failed<T>)`, o `new Missing()` dentro de la clase genérica que lo declara. Una excepción lleva los tipos que es, que un `catch` tipado, un `is` y su nombre leen, y JavaScript borra un parámetro de tipo, así que la excepción llevaría, o la prueba compararía, `T` mismo: `catch (Failed<int>)` no atraparía lo que `Of<int>()` lanza (*Desde 0.2.0-preview.61*). | Construye y prueba una excepción donde sus argumentos de tipo son tipos concretos, y declara una clase de excepción fuera de un tipo genérico. |
| `EQ2015` | Una prueba de tipo contra una interfaz que el navegador no sabe responder, como en `x is IComparable`, `x as IEnumerable<int>` o un patrón de tipo sobre una. JavaScript no tiene interfaces, así que una clase que el compilador escribe declara las que una prueba puede preguntar, y la prueba las lee: una interfaz de la propia app o de un proyecto que referencia, una de un ensamblado que el runtime lleva transpilado entero, e `IDisposable`. Una interfaz con argumentos de tipo se rechaza, ya que JavaScript los borra, y también una que implementa una cadena, un número o un array, o una del vocabulario visual, cuyas clases el runtime escribe a mano. | Prueba la clase que es el valor, o declara una interfaz de la propia app que la clase implemente y prueba esa. |
| `EQ2016` | Una prueba de tipo contra un parámetro de tipo, como en `x is T`, `x as T`, un patrón de tipo `T t` en un `switch` o un `catch (T e)`. El navegador no lleva argumentos de tipo en tiempo de ejecución: un valor solo se marca con ellos como texto, y "es un `T`" acepta una subclase, que ningún texto responde, así que nada dice qué es `T`. | Pase la prueba como argumento (un `Func<object, bool>`, o el `Type` a comparar), o pruebe por una clase que el valor es. |
| `EQ2017` | Un `[ServerAction(TimeoutSeconds = …)]` que la llamada no podría cumplir: por debajo de 0, por encima de 600, o no una constante que el build pueda leer. El navegador espera ese tiempo y luego abandona la llamada (sin valor, o 0, son 30 segundos); un valor negativo se rendiría enseguida, y una hora mantendría abierta una petición mucho después de que un proxy delante de la app la hubiera cortado (*desde 0.2.0-preview.73*). | Indique de 1 a 600 segundos, o 0 para el valor por defecto. Un trabajo sin límite vuelve enseguida y envía su resultado por un [`ServerTopic<T>`](ServerEvents-es). |
| `EQ2018` | Un miembro estático de una clase estática genérica alcanzado por un argumento de tipo que solo se conoce en tiempo de ejecución: `Cache<U>.Keep(u)` dentro de un método genérico, o `Cache<T>` desde un tipo declarado dentro de ella. C# guarda un conjunto de estáticos por tipo cerrado, y el navegador también guarda uno por tipo cerrado, creado en su primer uso; dentro de la clase, sus propios miembros alcanzan su propio tipo cerrado, y un tipo cerrado que el código nombra (`Cache<int>`) es el suyo. El navegador no lleva argumentos de tipo en tiempo de ejecución, así que nada dice qué tipo cerrado es `Cache<U>` (*desde 0.2.0-preview.73*). | Alcanza la clase por un tipo cerrado, o pasa lo que guardan sus estáticos (el valor, o un `Func<T>` que lo lee), desde código donde el argumento de tipo se conoce. |
| `EQ2019` | Una marca de servidor en un accesor. C# admite `[ServerAction]` y `[ServerOnly]`, atributos de método, en cualquier accesor, y ninguna significa ahí lo que significa en un método. `[ServerAction]` en cualquier accesor (un getter, un setter, el de un indexador o el `add`/`remove` de un evento) se rechaza: el servidor no registra ningún accesor como acción y ningún stub del cliente puede llamar a uno. `[ServerOnly]` en un getter o setter de una propiedad o de un indexador también se rechaza, pues cruzaría con su código de servidor en lugar de mantener fuera las lecturas y escrituras del cliente. Las mismas marcas se rechazan en un accesor de propiedad, indexador o evento por defecto de una interfaz, y `[method: ServerAction]` en un evento de campo. `[ServerOnly]` en el `add` o `remove` de un evento mantiene el accesor en el servidor y es válida. | Mueve el código a un método `[ServerAction]` y llámalo, o a un método `[ServerOnly]` llamado desde código del servidor, o quita la marca. |
| `EQ2020` | Una lectura de un valor propio del tema, `context.Theme.Value<T>()` o `theme.Values.Get<T>()`, que el navegador no podría responder (#2464). eqc baja la lectura con el nombre completo del record, que encuentra el record que el servidor escribió en la página, y con su gemelo, que lo revive; por eso rechaza un argumento de tipo que JavaScript borra (un parámetro de tipo, como en `static T Read<T>(IAppTheme theme) => theme.Value<T>()`, o un record genérico), un record con un miembro sin forma en el cable, que el mensaje nombra (un delegate, un nodo, un servicio, un `object`, una interfaz: la regla que lee EQ3108, preguntada de nuevo aquí para un record de un proyecto que la app referencia, que el analizador de la app nunca vio), y un record del que el navegador no tiene gemelo, declarado en un paquete que no lleva fuentes, cuyo ensamblado el mensaje nombra. Un grupo de métodos de una lectura es el delegate que es su llamada, y se rechaza donde se escribe el grupo (`Func<Inks> read = context.Theme.Value<Inks>`). Cada uno compilaría, se renderizaría en el servidor y fallaría en el navegador, o nunca llegaría a él. | Lea el record donde se escribe su tipo y decláralo como un record de datos en la app, en un proyecto que ella referencia o en un paquete que lleva sus fuentes (un paquete de C# escrito una vez, como `eQuantic.UI.Material`): tokens, estilos de texto, familias, distancias, insets, sombras, movimiento, números, flags, cadenas, enums, y listas y records de ellos. |

## EQ2100–EQ2101: plantillas resx

El contrato de localización, comprobado en la máquina de compilación y no cuando llega un visitante.

| Código | Significado | Qué hacer |
|---|---|---|
| `EQ2100` | Sobre **esta llamada**: la plantilla debe ser un formato compuesto válido cuyos especificadores estén dentro del subconjunto soportado, y la llamada debe pasar cada hueco que declara. | Corrige el número de argumentos, o quita el especificador fuera del subconjunto (la alineación como `{0,10}` está fuera de v1). |
| `EQ2101` | Sobre las **traducciones**: el resx de cada cultura se sujeta al neutral, que es el contrato de aridad. | Corrige la plantilla de la cultura: un `{n}` perdido o de más rompe la compilación, no la página. |

## EQ2102–EQ2107, EQ2112, EQ2114: la frontera cliente/servidor

El código de cliente buscó una API que solo existe en un servidor, o un valor que solo el servidor
tiene. El puente es `[ServerAction]`.

El código de cliente es lo que cruza al navegador, y el build lee eso y nada más: cada miembro de un
componente que su módulo guarda, tanto de un componente sin estado como de uno con estado, y cada clase,
record y clase estática que el módulo de una página alcanza. El cuerpo de un `[ServerAction]`, un miembro
`[ServerOnly]` y una clase `[ServerOnly]` nunca cruzan, así que pueden usar todas estas APIs. La API se
dice donde el código la escribe, una vez por sitio: una llamada, una lectura, una construcción, un grupo
de métodos, una extensión. Decide el namespace, nunca un prefijo del nombre de un tipo, y una excepción
de estos namespaces es un valor que el navegador construye y prueba por su nombre, así que una página
puede lanzar y capturar una `IOException`.

| Código | Significado |
|---|---|
| `EQ2102` | Acceso directo a base de datos (`Microsoft.EntityFrameworkCore`, `System.Data`). |
| `EQ2103` | Red (`System.Net.Http`, `System.Net.Sockets`). |
| `EQ2104` | Hilos y bloqueo del SO (`Thread`, `Monitor`, `Mutex`, `Semaphore`, no `Task`). |
| `EQ2105` | Lanzar procesos (`System.Diagnostics.Process`). |
| `EQ2106` | Interoperabilidad nativa / P-Invoke (`System.Runtime.InteropServices`). |
| `EQ2107` | Generación de IL en tiempo de ejecución (`System.Reflection.Emit`). |
| `EQ2112` | Acceso al sistema de archivos (`System.IO`). |
| `EQ2114` | Una página usa un valor que le dio el contenedor del servidor (un parámetro de constructor de un tipo de clase, o un miembro donde la página guarda uno) de un modo que la compilación no puede seguir: un método llamado sobre él, el valor pasado donde la compilación no tiene fuente, convertido a texto, comparado, enumerado, guardado en una colección, leído por un miembro que un tipo de .NET declara sobre un valor que no cruza entero (el `Count` de una lista o de un conjunto de objetos, el `Value` de un par), leído por un tipo cuyo miembro de ese nombre el propio tipo del valor oculta (`new`), o leído mientras la página se construye. Tal valor cruza al navegador solo como lo que el navegador lee de él, así que un uso que la compilación no puede ver dibujaría otra cosa allí. Lo reporta el generador de código fuente, así que se ve en el editor. Decide en el servidor, en `PrefetchAsync` o en un miembro `[ServerOnly]`, y guarda el resultado en un campo; o llama a un `[ServerAction]` cuando el estado del navegador es una entrada. |

`EQ2114` llegó en 0.2.0-preview.60. Un servicio que el contenedor entrega a una página no cruza entero
(ver [Integración con el servidor](ServerIntegration)).

`EQ2112` queda aparte de su familia a propósito: `EQ2101` pertenece a la comprobación de resx de
arriba. No es un desliz de numeración que haya que ordenar.

## EQ2108–EQ2111, EQ2113: un significado por destino, o ninguno

La construcción se traduce, pero se LEERÍA distinta en el servidor y en el navegador. En vez de
elegir por ti, eqc pregunta.

| Código | Significado | Qué hacer |
|---|---|---|
| `EQ2108` | Un `CultureInfo` que el navegador no puede seguir: el formateo cruza `InvariantCulture` y `CurrentCulture`, y leer un número (`Parse`/`TryParse` sobre cualquier tipo numérico, `Convert.ToInt32` y sus hermanos sobre una cadena, `Convert.ToDecimal` sobre una cadena o sobre un valor que pueda contener una, como un `object`) `InvariantCulture`, `CurrentCulture` y un nulo, ya que el navegador lee la cultura de la página y la invariante. `Convert.ToBoolean` nunca consulta su proveedor pero C# lo evalúa, así que cruza `InvariantCulture`, `CurrentCulture` y un nulo, que son lecturas sin efecto, y cualquier otro proveedor que una app escriba, mientras que otro `CultureInfo` (`GetCultureInfo(name)`, `new CultureInfo(name)`), que puede lanzar, no tiene gemelo que lo evalúe. La cultura es la propiedad a la que el proveedor se enlaza, como sea que se escriba: un miembro de otro tipo que también se llame `InvariantCulture` se rechaza, ya que puede devolver cualquier cultura. | Formatea con un especificador explícito (`ToString("N2")` sigue la cultura de la app en ambos destinos), o convierte y lee con la cultura invariante. |
| `EQ2111` | `GetService` sin argumento de tipo que cruzar: el registro se indexa por el NOMBRE de la interfaz, y no hay nada por lo que indexar. | Llama a la sobrecarga genérica. |
| `EQ2113` | `ConfigureAwait` se descarta, hay un solo contexto al que volver, y descartarlo tiraría un argumento NO CONSTANTE sin evaluarlo. | Pasa una constante, o evalúa la expresión en una variable local primero. |

`EQ2110` no se informa: un número leído desde texto sin cultura se lee en la cultura de la página en
el navegador, como .NET lee la actual (*Desde 0.2.0-preview.66*).

## EQ2115: la Content-Security-Policy

| Código | Significado | Qué hacer |
|---|---|---|
| `EQ2115` | Un handler inline del escape hatch en una app que activó la Content-Security-Policy: `HtmlElement.OnClientClick` u `OnLoad`, o una clave de `DynamicElement.CustomAttributes` que empieza por `on`. Escriben JavaScript como texto en un `onclick` o un `onload`, y una política estricta rechaza todo handler inline en el navegador, dondequiera que se haya escrito el markup. Se lee en cada fuente del build, incluidos los proyectos que la app referencia. | Maneje el evento en C#: un `OnClick`, o una entrada de `CustomEvents`, que el runtime adjunta como listener. |

## EQ2116: un servicio propio de la app en el navegador

Un componente que recibe un servicio propio de la app por su constructor lo recibe en el navegador a partir del registro de la app en `Program.cs`, construido como lo construye el contenedor. El build rechaza los casos en que el navegador no tendría nada que resolver, en lugar de que la página falle en la hidratación.

| Código | Significado | Qué hacer |
|---|---|---|
| `EQ2116` | Un servicio que el navegador resuelve no se puede construir allí: un componente necesita un servicio de la app que `Program.cs` no registra (`AddSingleton`, `AddScoped`, `AddTransient` o sus formas `TryAdd`), o registra solo como algo que ejecuta el servidor (una factory, una instancia), o registra más de una vez; o su implementación no tiene constructor público, recibe un parámetro que ningún contenedor proporciona, tiene dos constructores públicos con el máximo de parámetros, entre los que el contenedor no sabe elegir, o depende de sí misma a través de sus propios registros; o la app declara dos interfaces con el mismo nombre, que el contenedor del navegador, indexado por el nombre, no distingue. Se lee en las fuentes de la app y en los proyectos que referencia. | Registre la propia clase, `builder.Services.AddSingleton<IService, Service>()`, una vez; dé un valor por defecto a un parámetro del constructor que no es un servicio; o declare el parámetro del componente como `IService?` cuando puede funcionar sin él. |

## EQ3001–EQ3008: el generador de apps Photon

| Código | Significado |
|---|---|
| `EQ3001` | Una app Photon no tiene programa. |
| `EQ3002` | Una app Photon tiene más de un programa. |
| `EQ3003` | La razón de una capacidad debe ser una constante. |
| `EQ3004` | La clave de una autorización debe ser una constante: se firma en la app en tiempo de compilación, así que una clave construida en tiempo de ejecución nunca llega a la firma. |
| `EQ3005` | Un dato del bundle debe ser constante: el Info.plist se escribe en tiempo de compilación, así que un argumento construido en tiempo de ejecución nunca llega al manifiesto de la app. Cuenta cualquiera de los argumentos, y lo que sea que el método tome: una cadena, un bool, un `AppCategory`. |
| `EQ3006` | Una app Photon escribe su propio punto de entrada. El SDK genera uno desde `CreateApp`, así que una app que conservó su `Main` (o sus sentencias de nivel superior) tiene dos, lo cual el compilador reporta como `CS0017` contra un archivo generado que la app nunca ha visto. Borra el de la app: lo que hiciera primero pertenece a `CreateApp`, que es la única mitad que Android ejecuta. |
| `EQ3007` | Un esquema que una app de teléfono abre debe ser una constante. Un teléfono responde `CanOpen` solo para los esquemas que su manifiesto lista (`LSApplicationQueriesSchemes` en iOS, `queries` en Android), y el manifiesto se escribe en tiempo de compilación, así que un esquema pasado a `builder.Workspace.Opens(…)` o a `OpenUrlPolicy.Allowing(…)` que se construya en tiempo de ejecución abriría sus enlaces y aun así se le diría que nada los abre. Se reporta solo donde se escribe un manifiesto: una app de escritorio lee la línea solo en tiempo de ejecución. |
| `EQ3008` | Ninguna API del SDK usa todavía esta capacidad (`Microphone`, `PhotoLibraryAdd`, `Contacts`, `Notifications`). App Review y Google Play rechazan una app que pide un permiso que no usa, así que la declaración se rechaza en lugar de escribirse en el manifiesto. Quítela hasta que llegue la API. Una app cuyo propio código de plataforma usa la capacidad declara la frase de Apple con `builder.Bundle.Key("NSMicrophoneUsageDescription", "…")` y el permiso de Android con el atributo de .NET for Android, `[assembly: Android.App.UsesPermission(Android.Manifest.Permission.RecordAudio)]`. |

## EQ3101–EQ3108: los generadores de código fuente y sus analizadores

La superficie de fábrica generada y los modelos de formulario, y lo que los analizadores de los
generadores leen en cada compilación y en el editor mientras se escribe. EQ3106 y EQ3107 vienen de los
dos SDK: una app de Photon los encuentra igual que una app web.

| Código | Significado |
|---|---|
| `EQ3101` | Un componente elige más de un constructor de fábrica (`[UiFactory]`). |
| `EQ3102` | Dos componentes comparten nombre. |
| `EQ3103` | Una propiedad de modelo de formulario tiene un tipo que ningún cuadro de texto puede contener. |
| `EQ3104` | Un atributo de validación no tiene regla en la que convertirse. |
| `EQ3105` | Un `[Compare]` nombra una propiedad que este formulario no tiene. |
| `EQ3106` | Una constante pasada a un parámetro fuera de los valores que admite, tal como el parámetro los declara con el `[AllowedValues]` del propio .NET: un `Icon` de 22 dp, cuyo tamaño es uno de 16, 20, 24 y 32 (`IconSize`). El nodo la rechaza al construirse, en el servidor y en el navegador por igual, así que sin esta comprobación la página fallaría donde nada en la compilación mira. Un parámetro de la propia app marcado con `[AllowedValues]` se lee igual. Un valor que solo se conoce cuando el código se ejecuta queda a cargo de la comprobación del propio parámetro. |
| `EQ3107` | *(advertencia)* Un accesor de resx leído una sola vez, en un static: `static readonly string Title = Strings.Title;`, el inicializador de una propiedad static o un constructor static. El accesor responde en la cultura del momento en que se lee, y un static lo inicializa quien llega primero: en el servidor, cada petición posterior recibe el texto de esa, y en el navegador un cambio de idioma lo deja atrás. Léelo donde se muestra, en un getter (`static string Title => Strings.Title;`) o en un método. |
| `EQ3108` | Un valor de tema sin forma en el cable: un tipo entregado a `ThemeValues.Of`, puesto sobre un tema con `ThemeValues.With` o `theme.With(values: …)`, o leído con `Value<T>()` o `Get<T>()`, que tiene un miembro público que el servidor no puede escribir en la página y el navegador no puede revivir: un delegate, un nodo, un componente o un servicio (una clase que no es record), un `object`, una interfaz, un tipo abstracto o un tipo de la plataforma como `DateTime`. O el propio tipo es uno de esos, o un tipo de valor. El mensaje nombra el miembro por su ruta desde el record (`Nested.Pick`). El servidor escribe en la página todo record que un tema lleva, así que un record así fallaba donde se servía la página, tras un build que no decía nada (#2464). Se reporta en ambos SDK: Photon nunca escribe un tema en un cable, y un record escrito para un destino funciona en el otro. Un record entregado como `object` es uno que solo la ejecución conoce, y queda para la comprobación del propio servidor. Declare el record como dato: tokens, estilos de texto, familias, distancias, insets, sombras, movimiento, números, flags, cadenas, enums, y listas y records de ellos. |

## EQ4xxx: la compilación del SDK

Levantados por los propios targets de MSBuild del SDK, antes o después de que corra el compilador.

| Código | Significado | Qué hacer |
|---|---|---|
| `EQ4001` | La herramienta de iconos de eQuantic, `eqicon`, que escribe los iconos de la app, los catálogos vectorial y de fuentes, el manifiesto de capacidades y el bundle de macOS, no está donde el SDK la busca. En una compilación desde el árbol de fuentes del repositorio, `eQuantic.UI.Native.Build` no se compiló antes de este proyecto: un grafo de compilación roto. Desde un paquete, el paquete se entregó sin `tools/net10.0/eqicon.dll`. | Ninguno se arregla compilando dos veces. Desde la fuente, la herramienta es un `ProjectReference` de todo proyecto de app, así que mira los errores arriba de este, la compilación de la propia herramienta falló, o a quien quitó la arista. Desde un paquete, limpia la caché de eQuantic (`dotnet msbuild -t:ClearEQuanticCache`), restaura de nuevo, y reporta la versión del paquete si persiste. |
| `EQ4002` | El compilador de eQuantic, `eqc`, que convierte los componentes de la app en JavaScript, no está donde el SDK lo busca: en una compilación desde el árbol de fuentes del repositorio, `eQuantic.Build` no se compiló antes de este proyecto; desde un paquete, el paquete se entregó sin `tools/net10.0/eqc.dll`; o un `EqcCliPath` explícito nombra un archivo que no está. | Como EQ4001: no se arregla compilando dos veces. Desde la fuente, lee los errores arriba de este o restaura el `ProjectReference`; desde un paquete, limpia la caché de eQuantic y restaura; con un `EqcCliPath` explícito, corrige la ruta. |
| `EQ4003` | *(advertencia)* La app se firmará con una excepción del runtime endurecido (`com.apple.security.cs.*`, la familia que relaja una protección que el runtime endurecido impone) mientras la compilación no está endurecida. La clave llega a la firma y el sistema nunca la consulta. El SDK firma con `--options runtime` solo cuando `EQuanticHardenedRuntime` es `true`, así que cualquier otro valor no vacío es una compilación no endurecida, `false`, `off`, y el error de tipeo `ture` por igual, y el mensaje cita de vuelta lo que se escribió. Un valor VACÍO es una compilación de desarrollo ordinaria y nunca se reporta. | Pon `EQuanticHardenedRuntime=true`, o quita la declaración. No `EQuanticSigningIdentity`: eso activa el endurecimiento solo donde la propiedad está vacía, así que no responde a esto. Nota lo que esto NO significa: los permisos del App Sandbox (`com.apple.security.network.*`, `…files.*`, `…device.*`) responden a `PhotonEntitlements.AppSandbox`, no al runtime endurecido, y una compilación de desarrollo ad-hoc los honra, así que nunca se reportan aquí. |
| `EQ4004` | Un programa que la compilación inició terminó con un código de salida distinto de cero y no reportó error propio: `eqc`, `eqicon`, bun, git, o en macOS `codesign`, `ditto`, `notarytool`, `stapler` o `hdiutil`. El mensaje nombra el programa y los argumentos con los que se inició, como el `Exec` de MSBuild nombró su comando, salvo para una llamada cuya línea de comandos no se repite: la del notario, que lleva una contraseña. Un programa que reportó sus propios errores, los códigos EQ de eqc por ejemplo, no recibe un EQ4004 después de ellos. | Ejecuta el comando que el mensaje nombra, desde la carpeta del proyecto, para ver qué dice el programa. Un programa que no está en la máquina en absoluto es el MSB6003 propio de MSBuild. |
| `EQ4005` | Un archivo `.ttf` u `.otf` bajo la carpeta `Assets` de la app no es una tipografía que el SDK pueda distribuir. El SDK incrusta todo archivo de fuente que hay ahí y lee su familia, sus pesos y su itálica en el propio archivo, así que un archivo que no puede leer distribuiría un tema cuya tipografía cae en el respaldo en silencio. El mensaje dice por qué: una colección de fuentes (`.ttc`), una fuente web (WOFF o WOFF2), un archivo que no es una fuente, uno cuyas tablas pasan de su final, uno cuyo nombre de familia no puede escribirse en una página (solo letras, dígitos, espacios y `-_.+`), o uno cuya familia no tiene letra ni dígito con que nombrar su miembro del catálogo. | Distribuye cada tipografía como un archivo OpenType propio, el `.ttf` u `.otf` del que se hizo una fuente web, que lee el motor de texto de todo destino. Quita de `Assets` lo que no sea una fuente. |
| `EQ4006` | Dos archivos de fuente bajo `Assets` reclaman la misma tipografía: una familia, pesos que se solapan y el mismo estilo, como un Regular estático y un archivo variable cuyo eje de peso cubre 400. O dos familias cuyos nombres darían el mismo miembro del catálogo. | Quédate con uno de los archivos. Una fuente variable ya cubre todos los pesos de su eje, así que reemplaza los archivos estáticos de su estilo. |
| `EQ4007` | Un `[assembly: GoogleFont(…)]` que el build no puede leer. El build lo lee antes de que la app compile, por la sintaxis del archivo donde está, porque las tipografías que descarga se incrustan en ese mismo compile: la familia es un literal de cadena, cada peso un miembro de `FontWeight`, e `Italic` es `true` o `false`, escritos completos donde está el atributo. El mensaje dice qué encontró en su lugar, como una constante declarada en otra parte, un cast o un número, o una familia vacía. O dos familias declaradas cuyos nombres tienen las mismas letras y dígitos, como `Roboto Mono` y `RobotoMono`, bajo los que el build guarda sus archivos. O un alias del atributo (`using GFont = …GoogleFontAttribute;`), que el build no lee: conoce el atributo por su propio nombre. | Escribe la familia y los pesos completos en el atributo: `[assembly: GoogleFont("Inter", FontWeight.Regular, FontWeight.Bold, Italic = true)]`. |
| `EQ4008` | Google Fonts no puede servir una familia que la app declara con `GoogleFont`: no tiene una familia con ese nombre, o no tiene el peso o la cursiva pedidos, que el mensaje nombra. O no se pudo alcanzar Google Fonts, o no respondió, mientras quedaba un archivo por descargar, uno nunca fijado o uno fijado que aún no está bajo `obj`. | Escribe el nombre de la familia y sus cortes como los tiene Google Fonts. Con el proveedor fuera de alcance, vuelve a hacer el build cuando vuelva la red: un build con todos los archivos ya descargados no le pide nada a Google. |
| `EQ4009` | Un pin de `fonts.lock.json` ya no se sostiene. El archivo que Google sirve en una URL fijada no es el fijado (su SHA-256 difiere), Google ya no sirve la URL fijada, o se añadió un corte a una familia que Google ha reemplazado desde que se fijaron sus cortes, lo que mezclaría dos versiones de Google en una familia. O el propio lock no se sostiene, y nunca se lee como menos pines. El build se detiene en vez de cambiar el texto de la app sin que la app lo elija, y deja el lock como estaba. | Quita la familia de `fonts.lock.json`, o borra el archivo para renovar todas las familias, y el siguiente build fija los archivos que Google sirve ahora. Haz commit del nuevo lock después de mirar el texto en ellos. Un lock que no se sostiene lo escribe el SDK: bórralo. |
| `EQ4010` | El proyecto fija `EQuanticUIVersion` a una versión distinta de la del propio SDK. El SDK, fijado en el `msbuild-sdks` de `global.json`, trae sus paquetes a su propia versión y la lee de su paquete, así que una segunda versión declarada en el proyecto restauraría paquetes de una versión bajo un SDK de otra, y el build fallaría más tarde de maneras que no nombran ninguna de las dos. Se lanza antes de recolectar los paquetes para un restore, y antes de un build. | Quita `EQuanticUIVersion` (normalmente de `Directory.Build.props`) y cambia la versión solo en `global.json`. |
