# C# in the Code Editor

> 🌐 This page in: **English** · [Português](CodeEditorCSharp-pt-BR) · [Español](CodeEditorCSharp-es) · [Français](CodeEditorCSharp-fr) · [Deutsch](CodeEditorCSharp-de)

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class CSharpProject" src="src/eQuantic.UI.Code.CSharp" -->

A [Code Editor](CodeEditor) colours C# and completes its keywords by itself. To know the types behind a name, what
follows a dot, and what a method takes, it needs the compiler. `eQuantic.UI.Code.CSharp` puts Roslyn, .NET's own
compiler, behind the editor. It is a package of its own, so an app that edits no C# brings none of it.

## Opting in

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

A `CSharpProject` is a C# project held in memory, and `File` is one file of it, which is what the editor asks. Each
question carries the editor's own text, so there is nothing to keep up to date while a person types.

Make the project once, with the screen or in the container, and not in `Build`. Making it starts the compiler's
services, and naming a file starts reading the project, so an editor opened a moment later waits for neither.

## The project's files

`Add` puts a file in the project, and every other file sees its types.

```csharp
_project.Add("Shapes.cs", File.ReadAllText(path));
_project.Remove("Old.cs");
```

The path is the name the project knows the file by. Nothing is read from the disk: an app that edits files hands
over their text.

Two editors over two files of one project share it. A file is, for the others, the text it was last asked with. Set
`Document` when an editor's text changes, and the other one sees the change with its next question:

```csharp
OnChanged = code => _shapes.Document = CodeDocument.FromText(code),
```

## The project's settings

`CSharpProjectSettings` says what a csproj says, in the same words. Each has the value a new project has.

```csharp
var project = new CSharpProject(new CSharpProjectSettings
{
    References = [.. CSharpProjectSettings.FrameworkReferences, typeof(Order).Assembly.Location],
    Usings = ["Shop.Orders"],
    DefineConstants = ["TRIAL"],
});
```

| Setting | Without it |
|---|---|
| `AssemblyName` | `App` |
| `References`, the paths of the assemblies | the .NET the app runs on |
| `ImplicitUsings` | on: `System`, `System.Linq` and the others of a new project |
| `Usings`, namespaces every file sees besides | none |
| `LangVersion` | `latest` |
| `Nullable` | on |
| `AllowUnsafeBlocks` | off |
| `DefineConstants` | `TRACE` and `DEBUG` |

`FrameworkReferences` is what a project that names no reference has: the .NET the app is written for, whose types have
their documentation. With it come the symbols a build defines for that version, `NET10_0` and `NET8_0_OR_GREATER` among
them, whatever `DefineConstants` says. An XML file beside an assembly of your own, of its name, is its documentation.

## What it completes

- **Members, types, locals and keywords** of the place the caret is in, of the whole project and its references.
- **After a character that starts something**: a dot, the space after `new` or `override`, `<` in a documentation
  comment, `#` of a directive. An argument, after a `(`, a `[` or a comma and its space, opens a list only where a value
  is expected that the list can name, as an enum's, so Enter after any other starts a line.
- **Inside a string that is a pattern**: the parts of a regular expression and of a date's format, written as the
  string needs them, its escapes included.
- **The entry selected says what it is**: its signature beside it, its documentation under the list.
- **An entry that is more than a name writes all of it.** `override ToS` offers `ToString()`, and accepting it
  writes the whole method over the keyword, indented as the file is, with the caret in its body, as one step to undo.
  `await` typed after a call goes before it.
- **A character typed on accepts the entry the word is short for**, as in Visual Studio: `Cons.` accepts `Console` and
  goes on. Any other word stays as it is typed, and so do `items[start..]`, `new { Name = "a" }`, a discard and a name
  not declared yet. With no letter typed, the entry expected is accepted, and the one a key or the pointer moved to.
  Where the word may be a new name, a lambda's parameter, no character accepts.

A type whose namespace the file does not import is not offered. Its `using` would go at the top of the file, and an
entry writes on its own line. Its name, typed whole, stays as it is typed. A method to override is offered whatever its types are, and is written without the `using`.

## What it says about the code

The same file answers the editor's other questions. Hand it to each parameter you want answered:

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

- **The card over a name** says its signature, as the overload the call takes, and its documentation.
- **The panel over a call** lists what can be called there, and marks the argument being written. An argument given by
  its name marks that parameter, wherever it stands.
- **Go to definition, to the type and to the implementations** cross the project's files. A place in another file
  arrives at `OnOpenRequested` with the name the project knows it by. The type of a `List<Circle>` is `Circle`, and a
  partial type has as many places as parts. A member of an assembly has no text to go to.
- **The references** are those of the whole project, the declaration among them.
- **Go to symbol** lists the types, their members and the local functions, each with its type and its parameters.
- **A body folds onto the line that names it**, the line of its closing brace included. The `using` lines, the
  comments, the regions and the cases of a `switch` fold too.

The symbols and the folds come from the text alone, so a file that does not compile has both.

## Where it runs

In a desktop app on [Photon](Photon), in the process of the app. No request leaves it, and no other process is started.
A question works on another thread than the one that draws.

On a phone it is not supported: the .NET the package publishes beside a desktop app is left out of a phone's.

A page cannot run it: the browser has no .NET. A component that names one of its types on the web fails the build with
[EQ2010](Diagnostics).

## Publishing the app

There is nothing to declare. The app completes the same published as from its build, documentation included: trimmed, in a
single file, or on a machine with no .NET installed. Compiled ahead of time (`PublishAot`) it is not supported.

`dotnet publish` writes the .NET your code is completed from, 37 MB, in the folder `csharp-references` beside the app.
It goes where the app goes. An app that carries its .NET (`SelfContained`) has the folder beside its build too. Roslyn
is kept whole, so a trimmed app is about 40 MB larger with the package than without it, and its build names Roslyn's
assemblies in warning IL2104. It is expected.
