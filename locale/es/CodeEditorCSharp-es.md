# C# en el editor de código

> 🌐 Esta página en: [English](CodeEditorCSharp) · [Português](CodeEditorCSharp-pt-BR) · **Español** · [Français](CodeEditorCSharp-fr) · [Deutsch](CodeEditorCSharp-de)

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class CSharpProject" src="src/eQuantic.UI.Code.CSharp" -->

Un [editor de código](CodeEditor-es) colorea C# y completa sus palabras clave por sí solo. Para conocer los tipos detrás de
un nombre, lo que sigue a un punto y lo que recibe un método, necesita el compilador. `eQuantic.UI.Code.CSharp` pone
Roslyn, el compilador del propio .NET, detrás del editor. Es un paquete aparte, así que una app que no edita C# no trae
nada de él.

## Cómo activarlo

```xml
<PackageReference Include="eQuantic.UI.Code.CSharp" />
```

```csharp
using eQuantic.UI.Code.CSharp;

public sealed class ScriptScreen : StatefulComponent
{
    private readonly CSharpProject _project = new();
    private string _code = "var total = new[] { 1, 2, 3 }.Sum();";

    public override VisualNode Build(ComponentContext context) => new CodeEditor(_code, "csharp")
    {
        Height = SizeValue.Fill,
        OnChanged = code => _code = code,
        Completions = [_project.File("Script.cs")],
    };
}
```

Un `CSharpProject` es un proyecto de C# que vive en memoria, y `File` es un archivo suyo, que es a quien pregunta el
editor. Cada pregunta lleva el texto del propio editor, así que no hay nada que mantener al día mientras alguien teclea.

Crea el proyecto una vez, con la pantalla o en el contenedor, y no en `Build`. Crearlo inicia los servicios del
compilador, y nombrar un archivo empieza a leer el proyecto, así que un editor abierto un momento después no espera por
ninguno de los dos.

## Los archivos del proyecto

`Add` pone un archivo en el proyecto, y todos los demás ven sus tipos.

```csharp
_project.Add("Shapes.cs", File.ReadAllText(path));
_project.Remove("Old.cs");
```

La ruta es el nombre por el que el proyecto conoce el archivo. Nada se lee del disco: una app que edita archivos entrega
su texto.

Dos editores sobre dos archivos de un proyecto lo comparten. Un archivo es, para los demás, el texto con el que se
preguntó por última vez. Asigna `Document` cuando cambia el texto de un editor, y el otro ve el cambio en su siguiente
pregunta:

```csharp
OnChanged = code => _shapes.Document = CodeDocument.FromText(code),
```

## La configuración del proyecto

`CSharpProjectSettings` dice lo que dice un csproj, con las mismas palabras. Cada una tiene el valor de un proyecto nuevo.

```csharp
var project = new CSharpProject(new CSharpProjectSettings
{
    References = [.. CSharpProjectSettings.FrameworkReferences, typeof(Order).Assembly.Location],
    Usings = ["Shop.Orders"],
    DefineConstants = ["TRIAL"],
});
```

| Configuración | Sin ella |
|---|---|
| `AssemblyName` | `App` |
| `References`, las rutas de los ensamblados | el .NET en el que corre la app |
| `ImplicitUsings` | activado: `System`, `System.Linq` y los demás de un proyecto nuevo |
| `Usings`, espacios de nombres que además ve cada archivo | ninguno |
| `LangVersion` | `latest` |
| `Nullable` | activado |
| `AllowUnsafeBlocks` | desactivado |
| `DefineConstants` | `TRACE` y `DEBUG` |

`FrameworkReferences` es lo que tiene un proyecto que no nombra ninguna referencia: el .NET para el que está escrita la app,
cuyos tipos tienen su documentación. Con él vienen los símbolos que una compilación define para esa versión, `NET10_0` y
`NET8_0_OR_GREATER` entre ellos, diga lo que diga `DefineConstants`. Un archivo XML junto a un ensamblado tuyo, con su nombre, es su documentación.

## Lo que completa

- **Miembros, tipos, variables locales y palabras clave** del lugar en que está el cursor, de todo el proyecto y de sus
  referencias.
- **Después de un carácter que empieza algo**: un punto, el espacio después de `new` u `override`, `<` en un comentario de
  documentación, `#` de una directiva. Un argumento, después de un `(`, de un `[` o de una coma y su espacio, abre una
  lista solo donde se espera un valor que la lista puede nombrar, como el de un enum, así que Enter después de cualquier
  otro empieza una línea.
- **Dentro de una cadena que es un patrón**: las partes de una expresión regular y del formato de una fecha, escritas como
  la cadena las necesita, con sus escapes.
- **La entrada seleccionada dice lo que es**: su firma al lado, su documentación debajo de la lista.
- **Una entrada que es más que un nombre lo escribe todo.** `override ToS` ofrece `ToString()`, y aceptarla escribe el
  método entero en lugar de la palabra clave, con la sangría del archivo y el cursor en su cuerpo, como un solo
  paso de deshacer. Un `await` tecleado tras una llamada va delante de ella.
- **Un carácter tecleado a continuación acepta la entrada que la palabra abrevia**, como en Visual Studio: `Cons.`
  acepta `Console` y sigue. Cualquier otra palabra queda como se tecleó, y también `items[start..]`,
  `new { Name = "a" }`, un descarte y un nombre aún sin declarar. Sin ninguna letra tecleada, se acepta la entrada
  esperada, y aquella a la que fue una tecla o el puntero. Donde la palabra puede ser un nombre nuevo, el parámetro de
  una lambda, ningún carácter acepta.

Un tipo cuyo espacio de nombres el archivo no importa no se ofrece. Su `using` iría al principio del archivo, y una entrada
escribe en su propia línea. Su nombre, tecleado entero, queda como se tecleó. Un método que redefinir se ofrece sean cuales sean sus tipos, y se escribe sin el `using`.

## Qué dice del código

El mismo archivo responde a las demás preguntas del editor. Páselo a cada parámetro que quiera ver respondido:

```csharp
public override VisualNode Build(ComponentContext context)
{
    var file = _project.File("Script.cs");
    return new CodeEditor(_code, "csharp")
    {
        Height = SizeValue.Fill,
        OnChanged = code => _code = code,
        Completions = [file],
        HoverProviders = [file],
        SignatureProviders = [file],
        DefinitionProviders = [file],
        ReferenceProviders = [file],
        SymbolProviders = [file],
        FoldProviders = [file],
        OnOpenRequested = place => Open(place.Document, place.Range),
    };
}
```

- **La tarjeta sobre un nombre** dice su firma, la de la sobrecarga que usa la llamada, y su documentación.
- **El panel sobre una llamada** enumera lo que se puede llamar ahí y marca el argumento que se está escribiendo. Un
  argumento dado por su nombre marca ese parámetro, esté donde esté.
- **Ir a la definición, al tipo y a las implementaciones** cruza los archivos del proyecto. Un lugar en otro archivo
  llega a `OnOpenRequested` con el nombre por el que el proyecto lo conoce. El tipo de un `List<Circle>` es `Circle`, y
  un tipo parcial tiene tantos lugares como partes. Un miembro de un ensamblado no tiene texto al que ir.
- **Las referencias** son las de todo el proyecto, con la declaración entre ellas.
- **Ir al símbolo** enumera los tipos, sus miembros y las funciones locales, cada uno con su tipo y sus parámetros.
- **Un cuerpo se pliega en la línea que lo nombra**, con la línea de su llave de cierre incluida. También se pliegan las
  líneas `using`, los comentarios, las regiones y los casos de un `switch`.

Los símbolos y los pliegues salen solo del texto, así que un archivo que no compila tiene ambos.

## Dónde corre

En una app de escritorio sobre [Photon](Photon-es), en el proceso de la app. Ninguna petición sale de él, y no se inicia
ningún otro proceso. Una pregunta trabaja en otro hilo que el que dibuja.

En un teléfono no es compatible: el .NET que el paquete publica junto a una app de escritorio queda fuera de la de un
teléfono.

Una página no puede ejecutarlo: el navegador no tiene .NET. Un componente que nombra uno de sus tipos en la web hace fallar
la compilación con [EQ2010](Diagnostics-es).

## Publicar la app

No hay nada que declarar. La app completa igual publicada que desde su compilación, con la documentación: con trimming, en un
único archivo, o en una máquina sin .NET instalado. Compilada antes de la ejecución (`PublishAot`) no es compatible.

`dotnet publish` escribe el .NET del que se completa tu código, 37 MB, en la carpeta `csharp-references` junto a la app.
Va adonde vaya la app. Una app que lleva su .NET (`SelfContained`) tiene la carpeta también junto a su compilación.
Roslyn se conserva entero, así que una app con trimming ocupa unos 40 MB más con el paquete que sin él, y su compilación
nombra los ensamblados de Roslyn en el aviso IL2104. Es lo esperado.
