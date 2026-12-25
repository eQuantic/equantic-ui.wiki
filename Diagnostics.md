# Diagnostics

> 🌐 This page in: **English** · [Português](Diagnostics-pt-BR) · [Español](Diagnostics-es) · [Français](Diagnostics-fr) · [Deutsch](Diagnostics-de)

Every build error and warning eqc can print, with what it means and what to do about it. The
codes are stable: they are what you search for, and what a suppression would name.

This page is generated from the same reference the repository checks: `docs/DIAGNOSTICS.md`, held
against the compiler by `DiagnosticsDocumentedTests`. A code raised by the compiler — or by the
SDK's own MSBuild targets — with no row here fails the build, as does a row naming a code that no
longer exists — and so does a code that gains a new reporting site, which is not a style rule: **one
code raised for two unrelated errors** passes a green test for each of them, because the two never
meet in one compilation.

Diagnostics print in MSBuild-canonical form, so the IDE and `dotnet build` both link them:

```text
Pages/Counter.cs(14,9): error EQ2002: C# 'goto' cannot be transpiled to JavaScript …
```

## The ones you meet first

Most builds that stop, stop on one of a few codes, and each has the same kind of fix. Here they are
as the build prints them, each with the code that caused it and the code that fixes it.

### A file, a database or another service: `EQ2112`, `EQ2102`, `EQ2103`

```csharp
private void Open() => SetState(() => _text = File.ReadAllText("draft.txt"));
```

```text
Pages/DraftPage.cs(9,51): error EQ2112: 'System.IO.File' (file-system access) is not available in a client component. Move this to a [ServerAction].
```

The handler runs in the browser, which has no file system. Read the file in a Server Action, and hand
the page its text:

```csharp
[ServerAction]
public Task<string> ReadDraft() => File.ReadAllTextAsync("draft.txt");

private async Task Open()
{
    var text = await ReadDraft();
    SetState(() => _text = text);
}
```

A database (`EQ2102`) and `HttpClient` (`EQ2103`) move to a Server Action the same way.
[Where Your Code Runs](WhereCodeRuns#services-in-an-action) shows how an action reaches a service.

### Waiting for a task without `await`: `EQ2004`

```csharp
private void Load() => SetState(() => _orders = LoadOrders().Result);
```

```text
Pages/OrdersPage.cs(19,53): error EQ2004: 'System.Threading.Tasks.Task<System.Collections.Generic.List<Todos.Pages.Order>>.Result' has no JavaScript translation …
```

The browser runs the page on one thread, so it cannot stop and wait. `await` the task instead:

```csharp
private async Task Load()
{
    var orders = await LoadOrders();
    SetState(() => _orders = orders);
}

// In Build:
Button("Load", onPressed: () => _ = Load())
```

`.Wait()` stops the build the same way.

### Reflection: `EQ2004`

```csharp
Text($"{typeof(Order).Name} list", TypeRole.Title)
```

```text
Pages/OrdersPage.cs(29,21): error EQ2004: 'System.Reflection.MemberInfo.Name' has no JavaScript translation …
```

The browser keeps no description of your types. A name you know as you write the code comes from
`nameof`, which the build answers:

```csharp
Text($"{nameof(Order)} list", TypeRole.Title)
```

### Comparing text by the current culture: `EQ1004`

```csharp
.. _orders.Where(o => o.Reference.StartsWith(_query)).Select(o => Text(o.Reference)),
```

```text
Pages/OrdersPage.cs(30,35): error EQ1004: 'o.Reference.StartsWith(_query)' matched the string.StartsWith with no StringComparison (.NET searches by the current culture here, which has no search in the browser: pass StringComparison.Ordinal or OrdinalIgnoreCase) …
```

With no `StringComparison`, .NET compares by the current culture, which the browser cannot do the same
way. Say how to compare:

```csharp
.. _orders.Where(o => o.Reference.StartsWith(_query, StringComparison.OrdinalIgnoreCase)).Select(o => Text(o.Reference)),
```

### A method only the server has: `EQ2010`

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

`[ServerOnly]` leaves the method out of the browser, so the page's own code cannot call it. A method
the page calls is a Server Action:

```csharp
[ServerAction]
public Task<decimal> SumOrders() => GetService<OrderStore>()!.SumAsync();
```

### A service the page was given on the server: `EQ2114`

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

The server builds the page with `store`, and the browser builds it without. Call the service from a
Server Action, and have the handler call the action:

```csharp
[ServerAction]
public Task<List<Note>> LoadNotes() => store.ListAsync();

private async Task Reload()
{
    var notes = await LoadNotes();
    SetState(() => _notes = notes);
}
```

## EQ0xxx — the build host

The `eqc` process itself, before or around a compilation.

| Code | Meaning | What to do |
|---|---|---|
| `EQ0000` | A compilation error arrived with no code of its own. | Read the message — the code is missing, not the diagnosis. |
| `EQ0001` | eqc crashed. | A bug in the compiler. The message carries the exception; please report it with the source that triggered it. One case is not the compiler's: the projects the app references could not be read from their source, because the list the SDK wrote for the build is not there or holds no project, or an assembly or a project it names is not there. The message names what did not hold, and the build stops there, since going on would write a page that names types nothing imports (*Since 0.2.0-preview.62*). Build again, and report it if it stays. |
| `EQ0002` | The MSBuild reference list is empty, so the semantic model would be built from an incomplete compilation and named arguments could be emitted in the wrong order. | Rebuild (`dotnet build`). If it persists, `EqCompile` ran without `FindReferenceAssembliesForReferences`. |
| `EQ0003` | The runtime's set, which the build was handed through its manifest (`runtime.modules.json`), holds no module that exports a type the app names. The manifest is written by the Server's build, so the build and the SDK that ships the type disagree. | Build against the SDK that ships the type, or `dotnet restore --force`. |

## EQ1xxx — no translation exists yet

A gap in the compiler, not in your code. The construct is legal C# and could be translated; today
nothing does it. These are the codes that shrink as the compiler grows.

| Code | Meaning | What to do |
|---|---|---|
| `EQ1001` | A C# **expression** kind has no transpilation strategy. | Rewrite it in a transpilable form, or add a conversion strategy for the construct. |
| `EQ1002` | A C# **statement** kind has no transpilation strategy. | As above. |
| `EQ1003` | A C# **node** (neither expression nor statement) has no strategy. | As above. |
| `EQ1004` | A strategy **matched** the construct but this exact form has no emission — the translation would be silently wrong, so it stops. | Rewrite the form, or add the missing case to the strategy. |
| `EQ1005` | Two types share a twin's name, which namespaces do not separate. Two types of the app, or of the projects it references, named alike or differing only in case (one file on Windows and macOS), in two files or in one: their twins would be ONE file and the second would overwrite the first. Or one module names a type of the app's and a type of the SDK's under one name, the app's own `Text` record beside the vocabulary's `Text`, or a record called `Card` in a screen that shows the SDK's `Card`: the module imports the name once, so the code that built one would get the other in the browser. What only server code names (a `[ServerOnly]` member, a Server Action's body) is no name of the module. | Rename the app's type. |
| `EQ1006` | *(warning)* One type is declared in more than one place and eqc emits one module per declaration, so the twin holds only the first declaration's members. | Combine them into a single declaration, or keep the members a component uses together in one. Harmless when the other halves are server-only, which is why it does not stop the build. |
| `EQ1007` | A method name declared twice in one type: two overloads, or two names that lower to one (`Foo` and `foo`). C# tells overloads apart by their parameters, and a JavaScript class has one member per name, so the twin would keep one of them and every call would reach it: a class, a record or a static class would keep the LAST, a component the FIRST, all in silence. A static and an instance method may share a name, a partial method's two halves are one method, and so are a partial property's, indexer's or event's, written from the half that implements them (*Since 0.2.0-preview.69*), and an explicit interface implementation takes the interface's name, which no rename can change, so the overload check leaves it out; beside a default of another interface it takes its member's name like any member, and is checked. Two defaults a class takes from different interfaces, or a default and a member the class declares, land on one name the same way, and so do the same pairs along the class chain: a member a derived class declares on the name of a default its base takes (unless it implements that default's interface member, the class listing the interface again), a default on the name of a member a base declares, and two defaults of different interface members, one taken by a base and one by the derived class. An indexer takes two names on its twin, `item` for its getter and `setItem` for its setter, so a second indexer, or any member the twin holds on those names (a method, a field, a property, an event, a primary constructor's parameter a member reads, and any parameter of a component's) lands on the same member, and the message names what to rename. An explicit implementation of an interface's indexer holds `item` and `setItem`, which every access through the interface reaches, and the type's own indexer beside it takes names of its own; what an access through an interface cannot tell apart, two explicit implementations or one beside an indexer or a default that answers another interface, is refused. A record's or a struct's instance members that land on one name are refused too: its twin holds the state of each instance as properties of its own and its methods and computed properties on its prototype, so two of them would share one slot (`struct S(int x) { public int X { get; } = x * 2; }` would answer `6|6` for `3|6`) or the constructor would write one over the other (`readonly struct Money(decimal amount) { public decimal Amount => amount; }` would throw at `new`). A member the body declares under a positional parameter's own name is that parameter's property, and a primary constructor's parameter read only by an initializer is held by no instance (*Since 0.2.0-preview.61*). A plain class holds a primary constructor's parameter that a member reads the same way, so one that lands on another member's name is refused: `class Greeter(string name) { public string Name => name.ToUpper(); }` would answer the parameter for `Name` (*Since 0.2.0-preview.61*). A plain class's instance FIELD a case apart from another member is not refused: it moves to a slot of its own, `value$` beside `Value`, every read and write of it reaches that slot, and the property, the method or the event keeps its name (*Since 0.2.0-preview.61*). Two parameters of a primary constructor that land on one name (`x` beside `X`) are refused on a class, a record and a struct alike: the twin's constructor names them camelCased, and a function cannot take two parameters of one name (*Since 0.2.0-preview.61*). A method that HIDES an inherited member, with `new` or with the same signature and no `override`, is no second method: its twin holds it under a name of its own (`name$1`), and a call bound to the hidden member keeps reaching it, so it is not refused; one that hides a member and answers an interface is, since a call through the interface reaches the hidden member's name (*Since 0.2.0-preview.61*). So does a method beside an explicit interface implementation of its name, which holds that name: one that also answers another interface is refused, since a call through that interface would reach the explicit one (*Since 0.2.0-preview.61*). An explicit implementation that hands back what the member holding its name answers (`string IBar.Run() => ((IFoo)this).Run();`, `string IFoo.Run() => Run();`, `int IVal.Value => Value;`, its parameters passed through as they came, on `this` and through no member a derived type can override on the way, and the value handed back as it was: a number widened to a `long`, a struct boxed into a copy, an `as` or a cast down, an `out` or a `ref`, an array handed to a `params` parameter and an async body are no hand-off, and a server action's stub or a member kept on the server is where one ends) is not written: that member answers every call through each interface, so a method it hands off to keeps its name, and is not refused for answering another interface. Every other one is written under its member's name, which a call through the interface reaches whatever type implements it, so what else the twin would hold on that name along its chain is refused, where the browser would keep one of them in silence (`IFoo.Run()` and `IBar.Run()` would both answer as `IBar`'s, and one handing off to the other, written last, would call itself until the stack overflowed): two explicit implementations of one name (two interfaces' members, or one interface over two type arguments, static ones too), one beside a property, an event or an override of the type's own (a static field beside an explicit static of its name moves to a slot of its own, *Since 0.2.0-preview.69*), one on the name of a member a base the source declares holds (an abstract method's included, which its overrides fill), unless that is the base's explicit implementation of the same interface member, which the type re-implements, and one on a name the runtime reads of every object, `equals`, `getHashCode` or `toString` (*Since 0.2.0-preview.66*). A typed `Equals`, any `Equals` overload but `Equals(object)`, holds a name of its own too (`equals$1`, numbered along the class chain, explicit implementations first), so two of them in one type, or one beside a base's, are not refused, and each call reaches the overload it binds (*Since 0.2.0-preview.64*). A sequence's twin has one iteration and one `current`, so a type that implements `IEnumerable<T>`, or `IEnumerator<T>`, over two types is refused, since LINQ, a spread and a `foreach` over each of them would walk one sequence, and so is a non-generic `GetEnumerator()` or a `Current` the twin holds as one with the member it keeps, where it answers otherwise, which C# allows. One that hands back what that member answers (`IEnumerator IEnumerable.GetEnumerator() => GetEnumerator();`, `object IEnumerator.Current => Current;`) answers alike, and is held as one (*Since 0.2.0-preview.61*). EVERY OTHER PAIR of members of one type that lands on one key of its twin, the same lowered name and the same static-ness, is refused too, whatever kind each member is: a field, a constant, a property, an event, a method, an operator, a conversion, an extension block's property, indexer or method, and a primary constructor's parameter the twin holds, which on a component is every one, read or not, since its constructor writes each one it is handed onto the instance, unless it only initializes the auto-property or the field of its name, in either case, with nothing to convert between the two (`PolicyHref { get; init; } = policyHref`), which the twin holds as that member (*Since 0.2.0-preview.66*). Left to the browser, it would keep one of them: a static field would take the place of a static accessor or method of its name when the class is defined (`static int next;` beside `static int Next() => ++next;` would make `Next()` "not a function", so the field moves out of its way, below), a value held on each instance would hide an accessor or a method of its name (a component's `label` beside `Label => label.ToUpper()` would answer `x`), and two `operator +` of one type, which the twin names by their symbol alone, would answer for each other. What the twin holds as one member stands: the two accessors of a property, a plain class's field beside a member of its name, which moves to a slot of its own (`name$`), a static field of any type beside a static member of its name, its type's or its chain's, a constant included, which moves the same way (the backing-field idiom `private static int count;` beside `public static int Count`, *Since 0.2.0-preview.69*), and a method that holds a name of its own; a static auto-property is the member callers read by its name, and stays refused beside a static method of its name; a component's field does not move, since the server hydrates it by its name. A member on a name the twin holds itself is refused the same way: a class's `constructor` (a component's is its runtime base's, which EQ2011 holds) and its static `prototype`, which JavaScript gives every class (a `Constructor()` method would leave a module that does not parse), a record's or a struct's `with`, and `equals`, `getHashCode`, `toString` and `toJSON`, which the runtime and JavaScript ask any value, a component included, wherever .NET calls `Equals(object)`, `GetHashCode()` and `ToString()`, and never a `ToJSON`. An override of `Equals(object)`, `GetHashCode()` or `ToString()` is the member .NET calls there, and the twin writes it in place of its own, so it stands, while an override of a typed `Equals` a base declares fills that one's own name and leaves the twin's `equals` in place; an overload (`ToString(string)`, `GetHashCode(int)`) or a `With(int)` is refused. So is a default the class takes from an interface, or a private helper copied with one, on any of those names, a component's `constructor` included, since EQ2011 reads only what a component declares. An explicit interface implementation is left out, as it is for overloads. A static class nested in a type is a module of its own, checked once, as one, and a `[ServerOnly]` one, which is no module, is not checked. Along the class chain every pair is judged as one type's is (*Since 0.2.0-preview.69*): a property, an event, a field or a method a derived class declares on the key a member of a base the source declares holds, statics included, where one of the two is not a method, is refused, naming the base's file and line (`Base.Size => 3` beneath a derived `size()` would make `new Derived().Size` a function, and a component's field would hide a derived getter of its name); an override, a method that hides a member and holds a name of its own, and a field that moves stand. An instance property or event that hides a base's member of its name with `new` is refused too, since a read through the base type would reach the derived one, while a static one that hides a base's static of its name stands, each reached through its own class. A default EVENT takes the two names of its accessors, `$add$<e>` and `$remove$<e>`, so two default events of one name are refused. | Give each overload its own name, and keep one indexer (`Compare` and `CompareLines`); rename a record's or a struct's member that meets another (a private field `_amount`, a primary constructor's parameter by what it holds), and a class's primary constructor parameter that meets a member, or hold it in a field of your own (`private readonly string _name = name;`). Implement `IEnumerable<T>` over one type and hand another sequence out through a member of its own (`public IEnumerable<string> Names => …`), and return what the member the twin keeps returns from a non-generic `GetEnumerator()` or a `Current`, through it. Have an explicit implementation hand back what the member it meets answers where the two answer alike (`string IBar.Run() => ((IFoo)this).Run();`), or give one of the interfaces' members a name of its own. The bound tree says which overload each call binds, so this is a gap the compiler can close by naming overloads apart, as it does user-defined operators. Rename one of two members on one key (a static auto-property beside a static method of its name, a component's field `_label` beside `Label`, a derived member on its base's key), keep one `operator +` and write the other as a method of its own name, and give a member on a name the twin holds a name of its own (`Resized(int)` for a record's `With(int)`, `Format(string)` for `ToString(string)`). |
| `EQ1008` | A class relies on a default interface member of an interface compiled into a referenced assembly outside the SDK. JavaScript has no interfaces, so eqc writes each default a class takes into its twin: converted from the interface's source when the compilation has it, and delegated to the runtime's copy for the SDK's own interfaces (`IAppTheme`, `ICodeLanguage`, `ICodeCompletionProvider`), the public interfaces of the assemblies the runtime provides. Any other assembly's interface has neither, whatever namespace it declares, so the twin has no such member and a call to it in the browser would meet undefined. The same for a default that uses a static member of an interface compiled into such an assembly, or of its own generic interface, which C# keeps for each closed type and the copy in the class cannot name, and for one that reaches a `static abstract` or `static virtual` member through a type parameter (`T.Zero`), which each type implements for itself. A static of any other interface is held by the interface's module, and the default calls it there (*since 0.3.0-preview.3*). | Declare the member in the class, or keep the class out of client code. |
| `EQ1009` | A record's, a struct's or a plain class's constructor its twin cannot reach (a plain class's *Since 0.2.0-preview.61*). A JavaScript class has one constructor, so its twin takes a branch per C# constructor on how many arguments arrived, its optional parameters counted: each constructor that does its own work (the primary one, or an explicit one that does not chain with `: this(…)`) binds its parameters, sets the members, calls its base's constructor and runs its body, and each one that chains runs the one it chains to after evaluating the chain's arguments. A constructor that takes a count of arguments another one takes too cannot be told from it, and one that chains to a constructor that chains in turn, or `: this()` to a struct's implicit constructor beside constructors of its own, reaches its work through nothing. A record's copy constructor (`protected R(R original)`) is no branch: `new` never reaches it (*Since 0.2.0-preview.61*). Nor is the constructor only .NET's serialization calls, `(SerializationInfo, StreamingContext)`, which Visual Studio's exception template writes beside `(string, Exception)`: the browser has no `SerializationInfo`, and an exception class of the app's is a class whose constructors are checked as any class's are (*Since 0.2.0-preview.61*). A call of one the browser would make, a `new`, or the `: base(…)`, `: this(…)` or base clause of a constructor the twin writes, is refused, since with no branch for it the call would run another constructor of two arguments (`new Snap(info, context)` ran `Snap(string, string)`); the template's own calls its base's, is no branch, and makes no call (*Since 0.2.0-preview.61*). | Give the constructor a count of arguments of its own, or chain it to one that does its own work. A static factory (`static Coded FromText(string text) => new(text.Length)`) says the same thing without a second constructor. Build an object whose serialization constructor a call reaches through another of its constructors. |

## EQ2001–EQ2020 — the construct cannot cross

Not a gap: there is no browser equivalent, or a translation would have to be a guess. These do
not shrink with compiler work — they are the shape of the target.

| Code | Meaning | What to do |
|---|---|---|
| `EQ2001` | A C# construct with no runtime equivalent in the browser (typed-reference intrinsics: `__makeref`, `__reftype`, `__refvalue`, pointers). | Restructure without it. |
| `EQ2002` | `goto`. | Restructure with loops and conditionals, or a labelled `break`/`continue` (those DO translate). |
| `EQ2003` | `new T()` on a type parameter — generic arguments are erased at runtime in JavaScript, so the concrete type is unknown. | Pass a factory (`Func<T>`) or the constructed value in. |
| `EQ2004` | A member with no JavaScript translation: an extension method whose declaring class is not part of this compilation, or a call the transpiler maps nothing for (`Stopwatch.StartNew`, Roslyn…) inside a class it mirrors, written qualified or reached bare through `using static` (`WriteLine` under `using static System.Console`, *since 0.2.0-preview.60*). Also a property or a field of a .NET type that no value in the browser carries, reported once at the head of a chain (`CultureInfo.CurrentCulture` in `CultureInfo.CurrentCulture.NumberFormat.NumberDecimalSeparator`, `Environment.NewLine`, `TimeZoneInfo.Local`, `typeof(T).Name`, a list's `Capacity`), which would go out as a name nothing defines and read undefined or throw in the browser (*since 0.2.0-preview.64*). Also a `System.Range` value stored rather than indexed with, or handed to an indexer that takes the `Range` itself (`this[Range r]`, *since 0.2.0-preview.61*). A method group of a member no twin carries is the delegate its call is, so a group whose call has no translation fails with the call's own message, at the group (`Func<string, string, IFormatProvider, TimeSpan> read = TimeSpan.ParseExact`), and so does a group whose method hands a value back through an `out` or a `ref`, and a delegate with such parameters built from another. Also a member of a date, a time, an instant or a span that its twin does not carry (`TimeSpan.TryFormat`, `DateTime.ToBinary`); a static of a PACKAGE's type, from an assembly the build has no source for, read, called or reached through `using static`, and a construction of one, named with the assembly (`Status.Label`, `new Gauge("a")`), while a value of it the server sends keeps reading its members and a constant and an enum's member are their values; a construction of a .NET type no strategy builds (`new Random()`, `new Stopwatch()`); and an interpolation made a `FormattableString` or an `IFormattable` anywhere but `FormattableString.Invariant`, `FormattableString.CurrentCulture` and `string.Create(provider, …)` (*since 0.2.0-preview.64*). Also `GetType()` outside a comparison of runtime types, and `MemberwiseClone()`, called or taken as a method group, a chain read from one (`x.GetType().Name`) reported once, at its root (*since 0.2.0-preview.64*). Also a comparison of runtime types the browser cannot tell apart, a receiver held as a number, a string or an array, or through `object` or an interface (`o.GetType() == typeof(int)`), while one of exceptions and of classes and structs whose values the browser builds is translated; and an argument guard over a type the browser does not hold as a number or cannot order as .NET does (`ThrowIfNegative` of an `nint`, `ThrowIfGreaterThan` of a `Guid`) (*since 0.2.0-preview.68*). A member of an API only a server has (file I/O, networking, OS threading) is never this code: it is the client boundary's (`EQ2102`–`EQ2107`, `EQ2112`), told once at the call. Also a type test or `as` of a package's type, which no twin can answer. | Use an instance member or bring the declaring source in; add a strategy; for a type's name, write `nameof(T)`, and read a culture's or the machine's data in a `[ServerAction]` that hands the browser its answer; for a range, index with it directly (`text[a..b]`), or give the type a `Length` (or a `Count`) and a `Slice(int start, int length)`, which a range calls; construct a package's type and read its statics in a `[ServerAction]`, or reference the project it is written in, whose types the build compiles; call a method that has an `out` where its value is needed; move the call behind a `[ServerAction]`; or, when the whole class only ever runs on the server, mark the CLASS `[ServerOnly]` and no module is emitted for it (0.2.0-preview.46). |
| `EQ2005` | An infinite iterator. Iterators are MATERIALISED into an array, so the loop would run forever instead of yielding lazily. | Give the loop an end (a bound, a `yield break`), or take what you need inside the method. |
| `EQ2006` | The member does not bind in the semantic model, so any translation would be a guess. | Either the code does not compile, or eqc is missing references / generated sources. Never guessed — see [Compiler](Compiler). |
| `EQ2007` | A comparer that changes what a collection considers equal or in order: a collection expression's `with(…)` argument beyond a capacity hint, or a comparer handed to a collection's constructor (`new Dictionary<string, T>(StringComparer.OrdinalIgnoreCase)`) or to a LINQ operator that finds its keys or its elements by it (`ToHashSet`, and `ToDictionary`, `ToLookup`, `GroupBy` and `Distinct` *since 0.2.0-preview.61*). A list, a set or a dictionary finds an element by its type's default equality and takes no other: the default comparers and `StringComparer.Ordinal` pass. A sort or a binary search takes the type's default comparer, a `Comparison<T>`, a `StringComparer`'s six, `Comparer<T>.Create` and a comparer you write, and refuses only one no twin carries (a `StringComparer` made for a culture, a comparer a library compiled). | Drop the comparer, or normalize the keys yourself (lower-case them on the way in and on every lookup). For a sort, pass a `Comparison<T>`. |
| `EQ2008` | Query syntax using `join`, `let`, a second `from`, or `into` — its C# translation runs through compiler-generated transparent identifiers. Also the fenced initializer forms. | Rewrite in method syntax, where every operator is supported. |
| `EQ2009` | A component is declared more than once in one file (partial declarations). eqc emits one module per declaration and cannot merge them. | Combine the members into a single declaration. |
| `EQ2010` | A symbol the framework keeps on the HOST — a type or a single member marked `[ServerOnly]` — named from client code. The runtime ships no twin, so the reference would compile, emit, and fail at hydration on "does not provide an export named" while SSR would keep answering 200. An extension method called on a value that crosses names its home too: `curve.Ease(t)` is `CurveEvaluator.Ease(curve, t)`, and it would fail at the call. A type declared inside one that never crosses (a `[ServerOnly]` class or an attribute) has no twin either, as its owner has none, while one declared inside an exception class of the app's crosses as that class does, so client code that reaches it is refused the same way, however it reaches it: its name, an alias, `using static`, an operator or a conversion its value brings, or a zero. A module that would import its twin reports it at the declaration that holds the reference (*Since 0.2.0-preview.61*). A member marked `[ServerOnly]` is refused wherever client code names it, the code of its own type included: a component leaves such a method out of its twin, and its own `Build` calling it would be a call to a member the twin does not have (*Since 0.2.0-preview.62*). A class, a static class and a record leave it out of theirs too. An event's `add` or `remove` accessor marked `[ServerOnly]`, is left out of every twin the same way, and a `+=` or `-=` in client code that calls it is refused (*Since 0.2.0-preview.69*), and so is a subscription through an interface the event implements or a virtual event it overrides, when its accessor is server-only. A call or a method group that reaches such a method through its contract, the interface member it implements or the method it overrides, is refused as well, naming the method, wherever its receiver can be the type that keeps it: the contract carries no attribute, so `((IShape)new Circle()).Area()` would build and throw a TypeError in the browser, and a call through a base would run the base's method where .NET runs the server's. A call bound to a method that is not `[ServerOnly]`, a call through `base`, a call made on a type that cannot hold the method, and a contract no client code calls (a server interface a page fulfils on the server) build, across the app and the projects it references. A variant interface's receiver can hold it too: `ISource<object>` holds a `StringSource : ISource<string>`, and `ISink<string>` an `ObjectSink : ISink<object>`, while `ISource<int>` holds neither. A `[ServerOnly]` member is refused as a bare method group as it is through `this.`, and so is an extension block's, which no twin holds either. A `[ServerOnly]` operator or conversion is refused wherever client code applies it: a conversion, implicit or spelled as a cast, a compound assignment, a tuple equality, a foreach's element and a deconstruction's part, where `Amount a = 7` would build and call `Amount.fromInt(7)`. So is a `[ServerOnly]` method C# calls for the code without naming it: `Deconstruct` in a deconstruction, `Dispose` in a `using`, and `GetEnumerator`, or the `MoveNext`, `Current` or `Dispose` of the enumerator it answers, wherever a sequence is read, a `foreach`, a spread `[.. xs]` or a LINQ operator. An instance member of a type the build writes no module for is refused where client code reads it off a value, whose position names no type, unless the value's expression holds a refusal already: `ledger.Describe()` over a parameter would be written as `ledger.describe()`. A type of the app, or of a project it references, that the build writes no module for is refused wherever client code writes its name, a top-level one as much as a nested one: one marked `[ServerOnly]`, one over a `[ServerOnly]` base, an attribute class, and the zero of a `[ServerOnly]` struct. A call, a read, `using static`, a method group, a construction, an operator, an extension, a type test, a local's or a member's annotation, and a Server Action's answer or parameter each name it. A position the module writes as nothing is free: a component's field or parameter (annotated `any`), a cast, a `nameof`, a reference type's zero, a type argument of a base list, which no twin writes, a dictionary's key or value type (annotated `any` with the dictionary), and a string literal that holds the name. Code that never crosses names it freely: a `[ServerAction]`'s body, a `[ServerOnly]` member, another `[ServerOnly]` class. A component crosses whatever it is marked. Also a `[ServerOnly]` override of `ToString`, `Equals(object)` or `GetHashCode` on a type that crosses, reported where it is declared: the runtime calls those on its own for text and for equality, and no twin holds it. | Call it from server code: a `[ServerAction]`, a `[ServerOnly]` class, or a realizer. Never from a component's `Build`. A call through a contract is made from server code too, or the method's `[ServerOnly]` is taken off so it crosses. Unlike `EQ2004` this is a DECISION, not a gap — adding a strategy is not the answer. |
| `EQ2011` | A member that would take a name the runtime's component already uses. C# keeps a primary-constructor parameter, a field and a property apart, and spells them differently from the runtime's camelCase; JavaScript folds all of it onto `this.<name>`, so the assignment replaces the runtime's member and the page fails only in the browser. The list is read from the live runtime, never typed. | Rename the member. An `override` is exempt — a component's `Build` is meant to replace the runtime's `build`, and replacing a base member is what one is for — but a plain method is not: `public void Mount() { }` overrides nothing and still emits `mount()` over the runtime's own, so the component never mounts. |
| `EQ2012` | A `[ServerAction]` on an ABSTRACT component. The server registers an action under the name of the CONCRETE component carrying it — it skips abstract types and walks inherited methods — so it serves `Tile/Load` while a stub emitted on the base would invoke `CardBase/Load`. Nothing serves that id and the page gets "action not found", on both sides silently. | Declare the action on the concrete component. An alias is not the answer: the descriptor carries the component TYPE to invoke on, so two children inheriting one action give the base's id two answers — the owner of an inherited action is a decision, not a patch. |
| `EQ2013` | A vocabulary type whose browser half revives the values of a type argument (`ServerTopic<T>`) is built where that argument is, or holds, a type parameter, as in `static ServerTopic<T> Topic<T>(string name) => new(name)`. JavaScript erases the type there, so the topic would carry no spec and every payload would reach its subscribers unrevived: a decimal or a long as the text the wire writes, a record without its members. | Build the topic where its payload type is concrete, as a static member of the type that declares the app's topics: `static ServerTopic<RoomEvent> Room(string id) => new($"room:{id}")`. See [Server events](ServerEvents). |
| `EQ2014` | An exception type is built or tested where a type argument it carries, its own or one of a type it is nested in, is, or holds, a type parameter, as in `static Exception Of<T>() => new Failed<T>()`, `catch (Failed<T>)`, or `new Missing()` inside the generic class that declares it. An exception carries the types it is, which a typed `catch`, `is` and its name read, and JavaScript erases a type parameter, so the exception would carry, or the test compare, `T` itself: `catch (Failed<int>)` would miss what `Of<int>()` throws (*Since 0.2.0-preview.61*). | Build and test an exception where its type arguments are concrete types, and declare an exception class outside a generic type. |
| `EQ2015` | A type test against an interface the browser cannot answer, as in `x is IComparable`, `x as IEnumerable<int>` or a type pattern over one. JavaScript has no interfaces, so a class the compiler writes declares the ones a test can ask for, and the test reads them: an interface of the app's own or of a project it references, one of an assembly the runtime carries transpiled whole, and `IDisposable`. An interface with type arguments is refused, since JavaScript erases them, and so is one that a string, a number or an array implements, or one of the visual vocabulary, whose classes the runtime writes by hand. | Test for the class the value is, or declare an interface of the app's own that the class implements and test for that. |
| `EQ2016` | A type test against a type parameter, as in `x is T`, `x as T`, a type pattern `T t` in a `switch` or a `catch (T e)`. The browser carries no type arguments at run time: a value is marked with them only as text, and "is a `T`" takes a subclass, which no text can answer, so nothing can say what `T` is. | Pass the test in (a `Func<object, bool>`, or the `Type` to compare), or test for a class the value is. |
| `EQ2017` | A `[ServerAction(TimeoutSeconds = …)]` the call could not honour: below 0, above 600, or not a constant the build can read. The browser waits that long and then abandons the call (unset or 0 is 30 seconds); a negative value would give up at once, and an hour would hold a request open long after a proxy in front of the app had cut it (*since 0.2.0-preview.73*). | State 1 to 600 seconds, or 0 for the default. Work with no bound returns at once and sends its result over a [`ServerTopic<T>`](ServerEvents). |
| `EQ2018` | A static member of a static generic class, or of a generic interface (*since 0.3.0-preview.3*), reached through a type argument known only at run time: `Cache<U>.Keep(u)` inside a generic method, or `Cache<T>` from a type declared inside it. The same for a `static abstract` or `static virtual` member of an interface reached through a type parameter, by its name (`T.Zero`) or by an operator (`a + b`), which is the one of the type the argument is (*since 0.3.0-preview.3*). C# keeps one set of statics per closed type, and the browser keeps one per closed type too, made the first time it is used; inside the class its own members reach their own closed type, and a closed type the code names (`Cache<int>`) is its own. The browser carries no type arguments at run time, so nothing can say which closed type `Cache<U>` is (*since 0.2.0-preview.73*). | Reach the type through a closed one, and a static each type implements on the type that declares it (`Money.Zero`), or pass in what it holds (the value, or a `Func<T>` that reads it), from code where the type argument is known. |
| `EQ2019` | A server mark on an accessor. C# takes `[ServerAction]` and `[ServerOnly]`, a method's attributes, on any accessor, and neither means there what it means on a method. `[ServerAction]` on any accessor (a getter, a setter, an indexer's or an event's `add` or `remove`) is refused: the server registers no accessor as an action and no client stub can call one. `[ServerOnly]` on a getter or a setter of a property or an indexer is refused too, since it would cross with its server code instead of keeping client reads and writes out. The same marks are refused on an accessor of an interface's default property, indexer or event, and `[method: ServerAction]` on a field-like event. `[ServerOnly]` on an event's `add` or `remove` keeps that accessor on the server and stands. | Move the code into a `[ServerAction]` method and call that, or into a `[ServerOnly]` method called from server code, or take the mark off. |
| `EQ2020` | A read of a theme's own value, `context.Theme.Value<T>()` or `theme.Values.Get<T>()`, that the browser could not answer (#2464). eqc lowers the read with the record's full name, which finds the record the server wrote into the page, and its twin, which revives it, so it refuses a type argument JavaScript erases (a type parameter, as in `static T Read<T>(IAppTheme theme) => theme.Value<T>()`, or a generic record), a record with a member that has no form on the wire, which the message names (a delegate, a node, a service, an `object`, an interface: the rule EQ3108 reads, asked again here for a record of a project the app references, which the app's analyzer never saw), and a record the browser has no twin of, one declared in a package that carries no sources, whose assembly the message names. A method group of a read is the delegate its call is, and refused where the group is written (`Func<Inks> read = context.Theme.Value<Inks>`). Each would build, render on the server, and fail in the browser, or never reach it. | Read the record where its type is written, and declare it as a record of data in the app, in a project it references, or in a package that carries its sources (a package of write-once C#, as `eQuantic.UI.Material` is): tokens, type styles, families, distances, insets, shadows, motion, numbers, flags, strings, enums, and lists and records of them. |

## EQ2100–EQ2101 — resx templates

The localization contract, checked on the build machine rather than when a visitor arrives.

| Code | Meaning | What to do |
|---|---|---|
| `EQ2100` | About **this call**: the template must be a valid composite format whose specifiers are inside the supported subset, and the call must pass every hole it declares. | Fix the argument count, or drop the out-of-subset specifier (alignment such as `{0,10}` is outside v1). |
| `EQ2101` | About the **translations**: every culture's resx is held against the neutral one, which is the arity contract. | Fix the culture's template — a dropped or extra `{n}` fails the build, not the page. |

## EQ2102–EQ2107, EQ2112, EQ2114 — the client/server boundary

Client code reached for an API that only exists on a server, or for a value only the server has. The
bridge is `[ServerAction]`.

Client code is what crosses to the browser, and the build reads that and nothing else: every member of
a component that its module holds, a stateless component's as much as a stateful one's, and every
class, record and static class a page's module reaches. A `[ServerAction]`'s body, a `[ServerOnly]`
member and a `[ServerOnly]` class never cross, so they may use all of these APIs. The API is told where
the code writes it, once a site: a call, a read, a construction, a method group, an extension. It is the
namespace that decides, never a prefix of a type's name, and an exception of these namespaces is a value
the browser builds and tests by name, so a page may throw and catch an `IOException`.

| Code | Meaning |
|---|---|
| `EQ2102` | Direct database access (`Microsoft.EntityFrameworkCore`, `System.Data`). |
| `EQ2103` | Networking (`System.Net.Http`, `System.Net.Sockets`). |
| `EQ2104` | OS threading and locking (`Thread`, `Monitor`, `Mutex`, `Semaphore` — not `Task`). |
| `EQ2105` | Spawning processes (`System.Diagnostics.Process`). |
| `EQ2106` | Native interop / P-Invoke (`System.Runtime.InteropServices`). |
| `EQ2107` | Runtime IL generation (`System.Reflection.Emit`). |
| `EQ2112` | File-system access (`System.IO`). |
| `EQ2114` | A page uses a value the server's container gave it (a constructor parameter of a class type, or a member the page keeps one in) in a way the build cannot follow: a method called on it, the value passed where the build has no source, converted to text, compared, enumerated, stored in a collection, read through a member a .NET type declares on a value that does not cross whole (the `Count` of a list or a set of objects, a pair's `Value`), read through a type whose member of that name the value's own type hides (`new`), or read while the page is constructed. Such a value crosses to the browser as only what the browser reads of it, so a use the build cannot see would draw something else there. Reported by the source generator, so it shows in the editor. Decide on the server, in `PrefetchAsync` or a `[ServerOnly]` member, and keep the result in a field; or call a `[ServerAction]` when the browser's state is an input. |

`EQ2114` arrived in 0.2.0-preview.60. A service the container hands a page does not cross whole (see
[Server Integration](ServerIntegration)).

`EQ2112` sits apart from its family on purpose: `EQ2101` belongs to the resx check above. It is not a
numbering slip to tidy back.

## EQ2108–EQ2111, EQ2113 — one meaning per target, or none

The construct translates, but would READ differently on the server and in the browser. Rather
than pick for you, eqc asks.

| Code | Meaning | What to do |
|---|---|---|
| `EQ2108` | A `CultureInfo` the browser cannot follow: formatting crosses `InvariantCulture` and `CurrentCulture`, and reading a number (`Parse`/`TryParse` on any numeric type, `Convert.ToInt32` and its siblings of a string, `Convert.ToDecimal` of a string or of a value that may hold one, such as an `object`) `InvariantCulture`, `CurrentCulture` and a null, since the browser reads the page's culture and the invariant one. `Convert.ToBoolean` never consults its provider but C# evaluates it, so it crosses `InvariantCulture`, `CurrentCulture` and a null, which are reads with no effect, and any other provider an app writes, while another `CultureInfo` (`GetCultureInfo(name)`, `new CultureInfo(name)`), which may throw, has no twin to evaluate it. The culture is the property the provider binds to, however it is spelled: a member of another type that is also called `InvariantCulture` is refused, since it may return any culture. | Format with an explicit specifier (`ToString("N2")` follows the app's culture on both targets), or convert and read with the invariant culture. |
| `EQ2111` | `GetService` with no type argument to cross — the registry is keyed by the interface NAME, and there is nothing to key on. | Call the generic overload. |
| `EQ2113` | `ConfigureAwait` is dropped — there is one context to resume on — and dropping it would discard a NON-CONSTANT argument without evaluating it. | Pass a constant, or evaluate the expression into a local first. |

`EQ2110` is not reported: a number read from text with no culture reads the page's culture in the
browser, as .NET reads the current one (*Since 0.2.0-preview.66*).

## EQ2115 — the Content-Security-Policy

| Code | Meaning | What to do |
|---|---|---|
| `EQ2115` | An inline handler of the escape hatch in an app that turned on the Content-Security-Policy: `HtmlElement.OnClientClick` or `OnLoad`, or a `DynamicElement.CustomAttributes` key that starts with `on`. They write JavaScript as text into an `onclick` or an `onload`, and a strict policy refuses every inline handler in the browser, wherever the markup was written. Read in every source of the build, the projects the app references included. | Handle the event in C#: an `OnClick`, or an entry of `CustomEvents`, which the runtime attaches as a listener. |

## EQ2116 — an app's own service in the browser

A component that takes an app's own service through its constructor gets it in the browser from the app's registration in `Program.cs`, built as the container builds it. The build refuses the cases where the browser would have nothing to resolve, instead of the page failing at hydration.

| Code | Meaning | What to do |
|---|---|---|
| `EQ2116` | A service the browser resolves cannot be built there: a component needs an app service that `Program.cs` does not register (`AddSingleton`, `AddScoped`, `AddTransient` or their `TryAdd` forms), or registers only as something the server runs (a factory, an instance), or registers more than once; or its implementation has no public constructor, takes a parameter no container provides, has two public constructors of the most parameters, which the container cannot choose between, or depends on itself through its own registrations; or the app declares two interfaces of one name, which the browser's container, keyed by the name, cannot tell apart. Read in the app's sources and the projects it references. | Register the class itself, `builder.Services.AddSingleton<IService, Service>()`, once; give a constructor parameter that is not a service a default; declare the component's parameter as `IService?` when it can work without it; or, where the component needs it and is no page, mark the interface `[NotAService]` when it is a value whoever draws the component passes. |

## EQ3001–EQ3009 — the Photon app generator

| Code | Meaning |
|---|---|
| `EQ3001` | A Photon app has no program. |
| `EQ3002` | A Photon app has more than one program. |
| `EQ3003` | A capability's reason must be a constant. |
| `EQ3004` | An entitlement's key must be a constant — it is signed into the app at build time, so a key built at run time never reaches the signature. |
| `EQ3005` | A bundle fact must be constant — the Info.plist is written at build time, so an argument built at run time never reaches the app's manifest. Either argument counts, and whatever the method takes: a string, a bool, an `AppCategory`. |
| `EQ3006` | A Photon app writes its own entry point. The SDK generates one from `CreateApp`, so an app that kept its `Main` (or its top-level statements) has two — which the compiler reports as `CS0017` against a generated file the app has never seen. Delete the app's: whatever it did first belongs in `CreateApp`, which is the only half Android runs. |
| `EQ3007` | A scheme a phone app opens must be a constant. A phone answers `CanOpen` only for the schemes its manifest lists (`LSApplicationQueriesSchemes` on iOS, `queries` on Android), and the manifest is written at build time, so a scheme passed to `builder.Workspace.Opens(…)` or to `OpenUrlPolicy.Allowing(…)` that is built at run time would open its links and still be told nothing opens them. Reported only where a manifest is written: a desktop app reads the line at run time alone. |
| `EQ3008` | No API of the SDK uses this capability yet (`Microphone`, `PhotoLibraryAdd`, `Contacts`, `Notifications`). App Review and Google Play both reject an app that asks for a permission it does not use, so the declaration is refused rather than written into the manifest. Remove it until the API lands. An app whose own platform code uses the capability states Apple's sentence with `builder.Bundle.Key("NSMicrophoneUsageDescription", "…")` and Android's permission with .NET for Android's attribute, `[assembly: Android.App.UsesPermission(Android.Manifest.Permission.RecordAudio)]`. |
| `EQ3009` | **Warning.** A fact stated by name on `builder.Bundle` that an iPhone's manifest leaves out. `CFBundleIdentifier`, `MinimumOSVersion` and `CFBundleExecutable` come from the project's `EqBundleId`, `SupportedOSPlatformVersion` and `AssemblyName` there, since the app is compiled, signed and launched by those: set the property instead. `LSMinimumSystemVersion`, `LSUIElement` and `LSApplicationCategoryType` are read by a Mac alone. Reported only in an iPhone's build, and never for a line under .NET's own guard, `if (OperatingSystem.IsMacOS())`, which is where a `Program.cs` that serves both states one for the Mac, and which keeps it out of the iPhone's manifest. The methods that write one (`Agent`, `MinimumSystemVersion`, `Category`) are named by .NET's `CA1416` instead. |

## EQ3101–EQ3108 — the source generators and their analyzers

The generated factory surface and form models, and what the generators' analyzers read in every
build and in the editor as it is typed. EQ3106 and EQ3107 come from both SDKs: a Photon app meets
them as a web app does.

| Code | Meaning |
|---|---|
| `EQ3101` | A component elects more than one factory constructor (`[UiFactory]`). |
| `EQ3102` | Two components share a name. |
| `EQ3103` | A form model property has a type no text box can hold. |
| `EQ3104` | A validation attribute has no rule to become. |
| `EQ3105` | A `[Compare]` names a property this form does not have. |
| `EQ3106` | A constant handed to a parameter outside the values it allows, as the parameter declares them with .NET's own `[AllowedValues]`: an `Icon` of 22 dp, whose size is one of 16, 20, 24 and 32 (`IconSize`). The node refuses it when it is built, on the server and in the browser alike, so without this check the page would break where nothing in the build looks. An app's own parameter marked `[AllowedValues]` is read the same way. A value known only when the code runs is left to the parameter's own check. |
| `EQ3107` | *(warning)* A resx accessor read once, into a static: `static readonly string Title = Strings.Title;`, a static property's initializer, or a static constructor. The accessor answers in the culture of the moment it is read, and a static is initialized by whoever reaches it first: on the server every later request gets that request's text, and in the browser a change of language leaves it behind. Read it where it is shown, in a getter (`static string Title => Strings.Title;`) or a method. |
| `EQ3108` | A theme's value with no form on the wire: a type handed to `ThemeValues.Of`, laid over a theme with `ThemeValues.With` or `theme.With(values: …)`, or read with `Value<T>()` or `Get<T>()`, that has a public member the server cannot write into the page and the browser cannot revive: a delegate, a node, a component or a service (a class that is not a record), an `object`, an interface, an abstract type, or a type of the platform such as a `DateTime`. Or the type itself is one of those, or a value type. The message names the member, by its path from the record (`Nested.Pick`). The server writes every record a theme carries into the page, so such a record failed where the page was served, after a build that said nothing (#2464). Reported on both SDKs: Photon never writes a theme to a wire, and a record written for one target works on the other. A record handed as an `object` is one only the run knows, and is left to the server's own check. Declare the record as data: tokens, type styles, families, distances, insets, shadows, motion, numbers, flags, strings, enums, and lists and records of them. |

## EQ4xxx — the SDK build

Raised by the SDK's own MSBuild targets, before or after the compiler runs.

| Code | Meaning | What to do |
|---|---|---|
| `EQ4001` | The eQuantic icon tool — `eqicon`, which writes app icons, the vector and font catalogs, the capability manifest and the macOS bundle — is missing where the SDK looks for it. In a build from the repository's source tree, `eQuantic.UI.Native.Build` did not build before this project: a broken build graph. From a package, the package shipped without `tools/net10.0/eqicon.dll`. | Neither is fixed by building twice. From source, the tool is a `ProjectReference` of every app project, so look at the errors above this one — the tool's own build failed — or at whoever removed the edge. From a package, delete the `equantic.*` folders of the NuGet cache (`dotnet nuget locals global-packages --list` says where it is), restore again, and report the package version if it persists. |
| `EQ4002` | The eQuantic compiler — `eqc`, which turns the app's components into JavaScript — is missing where the SDK looks for it: in a build from the repository's source tree, `eQuantic.Build` did not build before this project; from a package, the package shipped without `tools/net10.0/eqc.dll`; or an explicit `EqcCliPath` names a file that is not there. | As EQ4001: not fixed by building twice. From source, read the errors above this one or restore the `ProjectReference`; from a package, clear the eQuantic cache and restore; with an explicit `EqcCliPath`, fix the path. |
| `EQ4003` | *(warning)* The app will be signed with a hardened-runtime exception (`com.apple.security.cs.*` — the family that relaxes a protection the hardened runtime imposes) while the build is not hardened. The key reaches the signature and the system never consults it. The SDK signs with `--options runtime` only when `EqHardenedRuntime` is `true`, so any other non-empty value is an unhardened build — `false`, `off`, and the typo `ture` alike — and the message quotes back what was written. An EMPTY value is an ordinary development build and is never reported. | Set `EqHardenedRuntime=true`, or drop the declaration. Not `EqSigningIdentity`: that turns hardening on only where the property is empty, so it does not answer this. Note what this does NOT mean: the App Sandbox's permissions (`com.apple.security.network.*`, `…files.*`, `…device.*`) answer to `PhotonEntitlements.AppSandbox`, not to the hardened runtime, and an ad-hoc development build honours them — so they are never reported here. |
| `EQ4004` | A program the build started ended with an exit code other than zero and reported no error of its own: `eqc`, `eqicon`, bun, git, or on macOS `codesign`, `ditto`, `notarytool`, `stapler` or `hdiutil`. The message names the program and the arguments it was started with, as MSBuild's `Exec` named its command, except for a call whose command line is not echoed: the notary's, which carries a password. A program that reported its own errors, eqc's EQ codes for one, gets no EQ4004 after them. | Run the command the message names, from the project's folder, to see what the program says. A program that is not on the machine at all is MSBuild's own MSB6003. |
| `EQ4005` | A `.ttf` or `.otf` file under the app's `Assets` folder is not a face the SDK can ship. The SDK embeds every font file there and reads its family, its weights and its italic from the file itself, so a file it cannot read would ship a theme whose face falls back in silence. The message says why: a font collection (`.ttc`), a web font (WOFF or WOFF2), a file that is not a font, one whose tables run past its end, one whose family name cannot be written in a page (letters, digits, spaces and `-_.+` only), or one whose family has no letter or digit to name its member of the catalog by. | Ship each face as an OpenType file of its own, the `.ttf` or `.otf` a web font was made from, which every target's text engine reads. Remove what is not a font from `Assets`. |
| `EQ4006` | Two font files under `Assets` claim the same face: one family, overlapping weights and the same style, such as a static Regular and a variable file whose weight axis covers 400. Or two families whose names would make the same member of the catalog. | Keep one of the files. A variable font already sets every weight on its axis, so it replaces the static files of its style. |
| `EQ4007` | A `[assembly: GoogleFont(…)]` the build cannot read. The build reads it before the app compiles, from the syntax of the file it stands in, because the faces it fetches are embedded in that same compile: the family is a string literal, each weight a member of `FontWeight`, and `Italic` is `true` or `false`, written out where the attribute stands. The message names what it found instead, such as a constant declared elsewhere, a cast or a number, or an empty family. Or two declared families whose names share their letters and digits, such as `Roboto Mono` and `RobotoMono`, under which the build keeps their files. Or an alias of the attribute (`using GFont = …GoogleFontAttribute;`), which the build does not read: it knows the attribute by its own name. | Write the family and the weights out in the attribute: `[assembly: GoogleFont("Inter", FontWeight.Regular, FontWeight.Bold, Italic = true)]`. |
| `EQ4008` | Google Fonts cannot serve a family the app declares with `GoogleFont`: it has no family of that name, or not the weight or the italic asked for, which the message names. Or Google Fonts could not be reached, or failed to answer, while a file was still to fetch, one never pinned or a pinned one not yet under `obj`. | Write the family's name and its cuts as Google Fonts has them. For a provider out of reach, build again once the network is back: a build whose files are all fetched asks Google for nothing. |
| `EQ4009` | A pin in `fonts.lock.json` no longer holds. The file Google serves at a pinned URL is not the one pinned (its SHA-256 differs), Google no longer serves the pinned URL, or a cut was added to a family Google has replaced since its cuts were pinned, which would mix two of Google's versions in one family. Or the lock itself does not hold, and it is never read as fewer pins. The build stops rather than change the app's text without the app choosing it, and leaves the lock as it was. | Take the family out of `fonts.lock.json`, or delete the file to renew every family, and the next build pins the files Google serves now. Commit the new lock once the text has been looked at in them. A lock that does not hold is the SDK's to write: delete it. |
| `EQ4010` | The project writes a version of an `eQuantic.UI` package that is not the SDK's own: a `Version` on its reference, a `VersionOverride`, or a central `PackageVersion` (Central Package Management). The SDK, pinned in `global.json`'s `msbuild-sdks`, ships with its packages at its own version and gives every `eQuantic.UI` reference that version when it has none, so a second version stated in the project would restore packages of one version under an SDK of another, and the build would fail later in ways that name neither. The same version is accepted, since it is redundant, not wrong. The message names each package and the version written beside the SDK's. Raised before the packages are collected for a restore, and before a build (*Since 0.3.0-preview.2*: it read `EQuanticUIVersion` before). | Remove the `Version` (an opt-in package is `<PackageReference Include="eQuantic.UI.Lucide" />`), the `VersionOverride` or the central `PackageVersion`, and change the version in `global.json` alone. |
| `EQ4011` | The build uses a name the SDK retired. What an app sets is named `Eq…` (`EqSourceMaps`, `EqSigningIdentity`, `EqBundleId`), and the names before were `EQuantic…`; the build names every one it found, with the one to write instead, wherever the old one was set: the project, `Directory.Build.props`, `-p:` or the environment, a CI's notary password included (the value is never printed). The metadata `EQuanticFont` on an `EmbeddedResource` is refused the same way, `IsEQuanticDevMode` has no new name, since it is the SDK's own now, and `EQuanticUIVersion` has none either: the SDK no longer reads it, every `eQuantic.UI` package takes the SDK's version, and a project outside the SDK that reads it needs a property with a name of its own. An icon pack declared with the old `EQuanticIconPack.marker` is refused too, naming the pack and the new `EqIconPack.marker`. The old name is never read, since a setting the SDK stopped reading is ignored in silence, and an app that kept it would ship unsigned. Raised before the packages are collected for a restore, and before a build, once, listing all of them (*Since 0.3.0-preview.2*). | Rename each name the message lists, as it says; delete the two that have no new name. The rest of the migration is on [Upgrading](Upgrading). |
| `EQ4012` | A build beside the repository's own source tree has a `PackageReference` to an `eQuantic.UI` package with no version. Beside the tree a package is a project and there is no package version to give, and filling one in would restore the latest package from a feed under projects of the tree, mixing versions in silence (*Since 0.3.0-preview.2*). | Reference the project instead, as the samples do: `<ProjectReference Include="../../src/eQuantic.UI.Lucide/eQuantic.UI.Lucide.csproj" />`. The folder of a pack does not always carry its id (`eQuantic.UI.FontAwesome6.Solid` builds `eQuantic.UI.FontAwesome6Solid.csproj`). |
| `EQ4013` | The project writes an `eQuantic.UI` package the SDK already references, more than once (the same id in `Directory.Build.props` and in the csproj, say), and the copies that carry metadata do not agree: `PrivateAssets="all"` in one and `PrivateAssets="none"` in another, or an `Aliases` in one only beside a different `ExcludeAssets`. The SDK makes the project's copies one reference, since .NET's SDK removes every implicit reference of an id that is written twice and the package would be missing from the restore, and one value of a setting cannot be picked from two without losing the project's own. The message names the id and what each copy writes (*Since 0.3.0-preview.2*). | Write the id once, with all its metadata, or write the same on each copy. A copy that carries no metadata is not in conflict with one that does. |
| `EQ4014` | A native app states two ids: `EqBundleId` and .NET's `ApplicationId`, with different values. A store knows an app by one, which the Mac's bundle, the iPhone's and Android's package all take from `EqBundleId`, or from `ApplicationId` when it is the only one stated ([One id on every platform](Photon#one-id-on-every-platform)) (*Since 0.3.0-preview.3*). | Set `EqBundleId` to the id the app has in its store, and remove `ApplicationId` from wherever it is set: the project, a `Directory.Build` file, the environment or `-p:`. Two ids that differ in the case of a letter are two: Android's stores tell them apart. An app that ships under another id on one platform gives `EqBundleId` a `Condition` on the `TargetFramework`. |
| `EQ4015` | **Warning.** A native app states no id and is built for a phone or a Mac in a configuration other than Debug. Its id is one the SDK made, `com.equantic.` and the assembly's name ([One id on every platform](Photon#one-id-on-every-platform)), and an id cannot change once a store or a customer's device knows the app by it: under another one it is another app, with none of the first one's settings, keychain items and permissions. Not raised in Debug, nor where the phone's own manifest (`Info.plist`, `AndroidManifest.xml`) names an id, which is the app's then (*Since 0.3.0-preview.3*). | Set `EqBundleId` in the project, to an id under a domain that is yours: `<EqBundleId>com.acme.cash</EqBundleId>`. |
