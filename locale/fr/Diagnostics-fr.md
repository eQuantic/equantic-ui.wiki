# Diagnostics

> 🌐 Cette page en : [English](Diagnostics) · [Português](Diagnostics-pt-BR) · [Español](Diagnostics-es) · **Français** · [Deutsch](Diagnostics-de)

Chaque erreur et avertissement de compilation qu'eqc peut imprimer, avec ce qu'il signifie et quoi
faire. Les codes sont stables : ce sont eux que vous cherchez, et ceux qu'une suppression nommerait.

Cette page est générée depuis la même référence que le dépôt vérifie : `docs/DIAGNOSTICS.md`, tenue
contre le compilateur par `DiagnosticsDocumentedTests`. Un code que le compilateur lève, ou que
lèvent les cibles MSBuild du SDK elles-mêmes, sans ligne ici casse la compilation, de même qu'une
ligne nommant un code qui n'existe plus, et de même qu'un code qui gagne un nouveau lieu de report,
ce qui n'est pas une règle de style : **un code levé pour deux erreurs sans rapport** passe un test
vert pour chacune, parce que les deux ne se rencontrent jamais dans une compilation.

Les diagnostics s'impriment sous la forme canonique de MSBuild, donc l'IDE et `dotnet build` les
relient tous les deux :

```text
Pages/Counter.cs(14,9): error EQ2002: C# 'goto' cannot be transpiled to JavaScript …
```

## Ceux que vous rencontrez en premier

La plupart des builds qui s'arrêtent s'arrêtent sur l'un d'une poignée de codes, et chacun a le
même genre de correctif. Les voici tels que le build les imprime, chacun avec le code qui l'a causé
et le code qui le corrige.

### Un fichier, une base de données ou un autre service : `EQ2112`, `EQ2102`, `EQ2103`

```csharp
private void Open() => SetState(() => _text = File.ReadAllText("draft.txt"));
```

```text
Pages/DraftPage.cs(9,51): error EQ2112: 'System.IO.File' (file-system access) is not available in a client component. Move this to a [ServerAction].
```

Le gestionnaire tourne dans le navigateur, qui n'a pas de système de fichiers. Lisez le fichier dans
une Server Action, et remettez son texte à la page :

```csharp
[ServerAction]
public Task<string> ReadDraft() => File.ReadAllTextAsync("draft.txt");

private async Task Open()
{
    var text = await ReadDraft();
    SetState(() => _text = text);
}
```

Une base de données (`EQ2102`) et `HttpClient` (`EQ2103`) passent dans une Server Action de la même
façon. [Où tourne votre code](WhereCodeRuns-fr#les-services-dans-une-action) montre comment une
action atteint un service.

### Attendre une tâche sans `await` : `EQ2004`

```csharp
private void Load() => SetState(() => _orders = LoadOrders().Result);
```

```text
Pages/OrdersPage.cs(19,53): error EQ2004: 'System.Threading.Tasks.Task<System.Collections.Generic.List<Todos.Pages.Order>>.Result' has no JavaScript translation …
```

Le navigateur exécute la page sur un seul thread, donc il ne peut pas s'arrêter et attendre.
Attendez plutôt la tâche avec `await` :

```csharp
private async Task Load()
{
    var orders = await LoadOrders();
    SetState(() => _orders = orders);
}

// Dans Build :
Button("Load", onPressed: () => _ = Load())
```

`.Wait()` arrête le build de la même façon.

### Réflexion : `EQ2004`

```csharp
Text($"{typeof(Order).Name} list", TypeRole.Title)
```

```text
Pages/OrdersPage.cs(29,21): error EQ2004: 'System.Reflection.MemberInfo.Name' has no JavaScript translation …
```

Le navigateur ne garde aucune description de vos types. Un nom que vous connaissez au moment
d'écrire le code vient de `nameof`, auquel le build répond :

```csharp
Text($"{nameof(Order)} list", TypeRole.Title)
```

### Comparer du texte selon la culture courante : `EQ1004`

```csharp
.. _orders.Where(o => o.Reference.StartsWith(_query)).Select(o => Text(o.Reference)),
```

```text
Pages/OrdersPage.cs(30,35): error EQ1004: 'o.Reference.StartsWith(_query)' matched the string.StartsWith with no StringComparison (.NET searches by the current culture here, which has no search in the browser: pass StringComparison.Ordinal or OrdinalIgnoreCase) …
```

Sans `StringComparison`, .NET compare selon la culture courante, ce que le navigateur ne sait pas
faire de la même façon. Dites comment comparer :

```csharp
.. _orders.Where(o => o.Reference.StartsWith(_query, StringComparison.OrdinalIgnoreCase)).Select(o => Text(o.Reference)),
```

### Une méthode que seul le serveur possède : `EQ2010`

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

`[ServerOnly]` laisse la méthode hors du navigateur, donc le code propre de la page ne peut pas
l'appeler. Une méthode que la page appelle est une Server Action :

```csharp
[ServerAction]
public Task<decimal> SumOrders() => GetService<OrderStore>()!.SumAsync();
```

### Un service que la page a reçu sur le serveur : `EQ2114`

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

Le serveur construit la page avec `store`, et le navigateur la construit sans. Appelez le service
depuis une Server Action, et faites appeler l'action par le gestionnaire :

```csharp
[ServerAction]
public Task<List<Note>> LoadNotes() => store.ListAsync();

private async Task Reload()
{
    var notes = await LoadNotes();
    SetState(() => _notes = notes);
}
```

## EQ0xxx : l'hôte de compilation

Le processus `eqc` lui-même, avant une compilation ou autour d'elle.

| Code | Signification | Quoi faire |
|---|---|---|
| `EQ0000` | Une erreur de compilation est arrivée sans code propre. | Lisez le message : c'est le code qui manque, pas le diagnostic. |
| `EQ0001` | eqc a planté. | Un bug du compilateur. Le message porte l'exception ; signalez-le avec la source qui l'a déclenché. Un cas n'est pas celui du compilateur : les projets que l'app référence n'ont pas pu être lus depuis leur source, parce que la liste que le SDK a écrite pour la compilation n'est pas là ou ne contient aucun projet, ou qu'un assemblage ou un projet qu'elle nomme n'est pas là. Le message nomme ce qui n'a pas tenu, et la compilation s'arrête là, puisque continuer écrirait une page qui nomme des types que rien n'importe (*Depuis 0.2.0-preview.62*). Compilez de nouveau, et signalez-le si cela persiste. |
| `EQ0002` | La liste de références MSBuild est vide, donc le modèle sémantique serait construit depuis une compilation incomplète et les arguments nommés pourraient être émis dans le mauvais ordre. | Recompilez (`dotnet build`). Si cela persiste, `EqCompile` a tourné sans `FindReferenceAssembliesForReferences`. |
| `EQ0003` | L'ensemble du runtime, remis au build par son manifeste (`runtime.modules.json`), n'a aucun module qui exporte un type que l'app nomme. Le manifeste est écrit par le build du Server : le build et le SDK qui apporte le type ne s'accordent pas. | Compilez contre le SDK qui apporte le type, ou lancez `dotnet restore --force`. |

## EQ1xxx : aucune traduction n'existe encore

Un manque dans le compilateur, pas dans votre code. La construction est du C# légal et pourrait être
traduite ; aujourd'hui rien ne le fait. Ce sont les codes qui rétrécissent à mesure que le
compilateur grandit.

| Code | Signification | Quoi faire |
|---|---|---|
| `EQ1001` | Une sorte d'**expression** C# n'a aucune stratégie de transpilation. | Réécrivez-la sous une forme transpilable, ou ajoutez une stratégie de conversion pour la construction. |
| `EQ1002` | Une sorte d'**instruction** C# n'a aucune stratégie de transpilation. | Comme ci-dessus. |
| `EQ1003` | Un **nœud** C# (ni expression ni instruction) n'a aucune stratégie. | Comme ci-dessus. |
| `EQ1004` | Une stratégie a **correspondu** à la construction mais cette forme exacte n'a pas d'émission : la traduction serait silencieusement fausse, donc cela s'arrête. | Réécrivez la forme, ou ajoutez le cas manquant à la stratégie. |
| `EQ1005` | Deux types partagent le nom de leur jumeau, que les espaces de noms ne séparent pas. Deux types de l'app, ou des projets qu'elle référence, du même nom ou de noms qui ne diffèrent que par la casse (un fichier sous Windows et sous macOS), dans deux fichiers ou dans un seul : leurs jumeaux seraient UN fichier et le second écraserait le premier. Ou un module nomme un type de l'app et un type du SDK sous un même nom, le record `Text` de l'app à côté du `Text` du vocabulaire, ou un record appelé `Card` dans un écran qui affiche le `Card` du SDK : le module importe le nom une fois, donc le code qui construisait l'un recevrait l'autre dans le navigateur. Ce que seul le code serveur nomme (un membre `[ServerOnly]`, le corps d'une Server Action) n'est pas un nom du module. | Renommez le type de l'app. |
| `EQ1006` | *(avertissement)* Un type est déclaré à plus d'un endroit et eqc émet un module par déclaration, donc le jumeau ne contient que les membres de la première déclaration. | Combinez-les en une seule déclaration, ou gardez dans une seule les membres qu'un composant utilise ensemble. Inoffensif quand les autres moitiés sont réservées au serveur, et c'est pourquoi cela n'arrête pas la compilation. |
| `EQ1007` | Un nom de méthode déclaré deux fois dans un type : deux surcharges, ou deux noms qui s'abaissent en un seul (`Foo` et `foo`). C# distingue les surcharges par leurs paramètres, et une classe JavaScript a un membre par nom, donc le jumeau en garderait une et chaque appel l'atteindrait : une classe, un record ou une classe statique garderait la DERNIÈRE, un composant la PREMIÈRE, tout cela en silence. Une méthode statique et une d'instance peuvent partager un nom, les deux moitiés d'une méthode partielle sont une seule méthode, et de même celles d'une propriété, d'un indexeur ou d'un événement partiel, écrits depuis la moitié qui les implémente (*Depuis 0.2.0-preview.69*), et une implémentation explicite d'interface prend le nom de l'interface, qu'aucun renommage ne peut changer, donc la vérification des surcharges la laisse de côté ; à côté d'un default d'une autre interface elle prend le nom de son membre comme tout membre, et elle est vérifiée. Deux defaults qu'une classe prend d'interfaces différentes, ou un default et un membre que la classe déclare, atterrissent sur un seul nom de la même façon, et de même les mêmes paires le long de la chaîne de classes : un membre qu'une classe dérivée déclare sur le nom d'un default que sa base prend (sauf si elle implémente le membre d'interface de ce default, la classe listant l'interface de nouveau), un default sur le nom d'un membre qu'une base déclare, et deux defaults de membres d'interface différents, l'un pris par une base et l'autre par la classe dérivée. Un indexeur prend deux noms sur son jumeau, `item` pour son getter et `setItem` pour son setter, donc un second indexeur, ou tout membre que le jumeau tient sous ces noms (une méthode, un champ, une propriété, un événement, un paramètre de constructeur primaire qu'un membre lit, et tout paramètre d'un composant) atterrit sur le même membre, et le message nomme quoi renommer. Une implémentation explicite de l'indexeur d'une interface tient `item` et `setItem`, que tout accès par l'interface atteint, et l'indexeur propre du type à côté prend des noms à lui ; ce qu'un accès par une interface ne peut pas distinguer, deux implémentations explicites ou une à côté d'un indexeur ou d'un default qui répond à une autre interface, est refusé. Les membres d'instance d'un record ou d'un struct qui atterrissent sur un nom sont refusés aussi : son jumeau tient l'état de chaque instance comme des propriétés à lui et ses méthodes et propriétés calculées sur son prototype, donc deux d'entre eux partageraient un emplacement (`struct S(int x) { public int X { get; } = x * 2; }` répondrait `6|6` pour `3|6`) ou le constructeur écrirait l'un par-dessus l'autre (`readonly struct Money(decimal amount) { public decimal Amount => amount; }` lèverait à `new`). Un membre que le corps déclare sous le nom propre d'un paramètre positionnel est la propriété de ce paramètre, et un paramètre de constructeur primaire lu seulement par un initialiseur n'est tenu par aucune instance (*Depuis 0.2.0-preview.61*). Une classe simple tient de la même façon un paramètre de constructeur primaire qu'un membre lit, donc un qui atterrit sur le nom d'un autre membre est refusé : `class Greeter(string name) { public string Name => name.ToUpper(); }` répondrait le paramètre pour `Name` (*Depuis 0.2.0-preview.61*). Un CHAMP d'instance d'une classe simple, cas à part d'un autre membre, n'est pas refusé : il part dans un emplacement à lui, `value$` à côté de `Value`, chaque lecture et écriture atteint cet emplacement, et la propriété, la méthode ou l'événement garde son nom (*Depuis 0.2.0-preview.61*). Deux paramètres d'un constructeur primaire qui atterrissent sur un nom (`x` à côté de `X`) sont refusés sur une classe, un record et un struct pareillement : le constructeur du jumeau les nomme en camelCase, et une fonction ne peut pas prendre deux paramètres d'un seul nom (*Depuis 0.2.0-preview.61*). Une méthode qui MASQUE un membre hérité, avec `new` ou avec la même signature et sans `override`, n'est pas une seconde méthode : son jumeau la tient sous un nom à elle (`name$1`), et un appel lié au membre masqué continue de l'atteindre, donc elle n'est pas refusée ; une qui masque un membre et répond à une interface l'est, puisqu'un appel par l'interface atteint le nom du membre masqué (*Depuis 0.2.0-preview.61*). De même une méthode à côté d'une implémentation explicite d'interface de son nom, qui tient ce nom : une qui répond aussi à une autre interface est refusée, puisqu'un appel par cette interface atteindrait l'explicite (*Depuis 0.2.0-preview.61*). Une implémentation explicite qui rend ce que répond le membre qui tient son nom (`string IBar.Run() => ((IFoo)this).Run();`, `string IFoo.Run() => Run();`, `int IVal.Value => Value;`, ses paramètres passés tels qu'ils sont venus, sur `this` et sans passer par un membre qu'un type dérivé peut redéfinir, et la valeur rendue telle qu'elle était : un nombre élargi en `long`, une struct mise en boîte dans une copie, un `as` ou une conversion vers le bas, un `out` ou un `ref`, un tableau remis à un paramètre `params` et un corps async ne sont pas un passage d'appel, et le stub d'une server action ou un membre gardé sur le serveur est là où un passage s'arrête) n'est pas écrite : ce membre répond à tout appel par chaque interface, donc une méthode à laquelle elle passe l'appel garde son nom, et n'est pas refusée pour répondre à une autre interface. Toute autre est écrite sous le nom de son membre, qu'un appel par l'interface atteint quel que soit le type qui l'implémente, donc ce que le twin tiendrait d'autre sous ce nom le long de sa chaîne est refusé, là où le navigateur en garderait un en silence (`IFoo.Run()` et `IBar.Run()` répondraient tous deux comme celui de `IBar`, et un qui passerait l'appel à l'autre, écrit en dernier, s'appellerait lui-même jusqu'au débordement de la pile) : deux implémentations explicites d'un nom (membres de deux interfaces, ou une interface sur deux arguments de type, statiques aussi), une à côté d'une propriété, d'un événement ou d'un override du type lui-même (un champ statique à côté d'une statique explicite de son nom passe dans un emplacement à lui, *Depuis 0.2.0-preview.69*), une sous le nom d'un membre que tient une base déclarée dans le code source (celui d'une méthode abstraite compris, que ses overrides remplissent), sauf si c'est l'implémentation explicite de la base du même membre d'interface, que le type réimplémente, et une sous un nom que le runtime lit de tout objet, `equals`, `getHashCode` ou `toString` (*Depuis 0.2.0-preview.66*). Un `Equals` typé, toute surcharge de `Equals` autre que `Equals(object)`, tient lui aussi un nom à lui (`equals$1`, numéroté le long de la chaîne de classes, les implémentations explicites d'abord), donc deux d'entre eux dans un type, ou un à côté de celui de la base, ne sont pas refusés, et chaque appel atteint la surcharge à laquelle il est lié (*Depuis 0.2.0-preview.64*). Le jumeau d'une séquence a une itération et un `current`, donc un type qui implémente `IEnumerable<T>`, ou `IEnumerator<T>`, sur deux types est refusé, puisque LINQ, un spread et un `foreach` sur chacun d'eux parcourraient une seule séquence, et de même un `GetEnumerator()` non générique ou un `Current` que le jumeau tient comme un seul avec le membre qu'il garde, là où il répond autrement, ce que C# permet. Un qui rend ce que ce membre répond (`IEnumerator IEnumerable.GetEnumerator() => GetEnumerator();`, `object IEnumerator.Current => Current;`) répond pareil, et est tenu comme un seul (*Depuis 0.2.0-preview.61*). TOUTE AUTRE PAIRE de membres d'un type qui atterrit sur une même clé de son jumeau, le même nom abaissé et le même caractère statique, est refusée aussi, quelle que soit la sorte de chaque membre : un champ, une constante, une propriété, un événement, une méthode, un opérateur, une conversion, la propriété, l'indexeur ou la méthode d'un bloc d'extension, et le paramètre d'un constructeur primaire que le jumeau tient, qui sur un composant est chacun, lu ou non, puisque son constructeur écrit sur l'instance chacun de ceux qu'il reçoit, sauf s'il ne fait qu'initialiser la propriété automatique ou le champ de son nom, quelle que soit la casse, sans rien à convertir entre les deux (`PolicyHref { get; init; } = policyHref`), que le jumeau tient comme ce membre (*Depuis 0.2.0-preview.66*). Laissé au navigateur, il garderait l'un des deux : un champ statique prendrait la place d'un accesseur ou d'une méthode statique de son nom à la définition de la classe (`static int next;` à côté de `static int Next() => ++next;` ferait de `Next()` "not a function", c'est pourquoi le champ s'écarte, voir plus bas), une valeur tenue sur chaque instance cacherait un accesseur ou une méthode de son nom (le `label` d'un composant à côté de `Label => label.ToUpper()` répondrait `x`), et deux `operator +` d'un type, que le jumeau nomme par leur seul symbole, répondraient l'un pour l'autre. Ce que le jumeau tient comme un seul membre reste : les deux accesseurs d'une propriété, le champ d'une classe simple à côté d'un membre de son nom, qui passe dans un emplacement à lui (`name$`), le champ statique de tout type à côté d'un membre statique de son nom, de son type ou de sa chaîne, une constante comprise, qui passe dans un emplacement à lui de la même façon (l'idiome du champ de stockage, `private static int count;` à côté de `public static int Count`, *Depuis 0.2.0-preview.69*), et une méthode qui tient un nom à elle ; une propriété automatique statique est le membre que l'appelant lit par son nom, et reste refusée à côté d'une méthode statique de son nom ; le champ d'un composant ne bouge pas, puisque le serveur l'hydrate par son nom. Un membre sur un nom que le jumeau tient lui-même est refusé de la même façon : le `constructor` d'une classe (celui d'un composant est à sa base du runtime, que tient EQ2011) et son `prototype` statique, que JavaScript donne à toute classe (une méthode `Constructor()` laisserait un module qui ne s'analyse pas), le `with` d'un record ou d'un struct, et `equals`, `getHashCode`, `toString` et `toJSON`, que le runtime et JavaScript demandent à toute valeur, un composant compris, là où .NET appelle `Equals(object)`, `GetHashCode()` et `ToString()`, et jamais un `ToJSON`. Un override de `Equals(object)`, `GetHashCode()` ou `ToString()` est le membre que .NET appelle là, et le jumeau l'écrit à la place du sien, donc il reste, tandis qu'un override d'un `Equals` typé qu'une base déclare occupe le nom propre de celui-ci et laisse en place le `equals` du jumeau ; une surcharge (`ToString(string)`, `GetHashCode(int)`) ou un `With(int)` est refusé. Est refusé aussi un default que la classe prend d'une interface, ou un helper privé copié avec lui, sur l'un de ces noms, le `constructor` d'un composant compris, puisque EQ2011 ne lit que ce qu'un composant déclare. Une implémentation explicite d'interface est laissée de côté, comme pour les surcharges. Une classe statique imbriquée dans un type est un module à elle, vérifiée une fois, comme tel, et une `[ServerOnly]`, qui n'est pas un module, n'est pas vérifiée. Le long de la chaîne de classes chaque paire est jugée comme celles d'un seul type (*Depuis 0.2.0-preview.69*) : une propriété, un événement, un champ ou une méthode qu'une classe dérivée déclare sur la clé que tient un membre d'une base déclarée dans le code source, statiques compris, quand l'un des deux n'est pas une méthode, est refusé, avec le fichier et la ligne de la base (`Base.Size => 3` sous un `size()` dérivé ferait de `new Derived().Size` une fonction, et le champ d'un composant cacherait un getter dérivé de son nom) ; un override, une méthode qui cache un membre et tient un nom à elle, et un champ qui change d'emplacement restent. Une propriété ou un événement d'instance qui cache avec `new` un membre du même nom de la base est refusé aussi, puisqu'une lecture par le type de base atteindrait le dérivé, tandis qu'un statique qui cache un statique du même nom de la base reste, chacun atteint par sa propre classe. Un ÉVÉNEMENT par défaut prend les deux noms de ses accesseurs, `$add$<e>` et `$remove$<e>`, donc deux événements par défaut de même nom sont refusés. | Donnez à chaque surcharge son propre nom, et gardez un seul indexeur (`Compare` et `CompareLines`) ; renommez le membre d'un record ou d'un struct qui en rencontre un autre (un champ privé `_amount`, un paramètre de constructeur primaire d'après ce qu'il tient), et le paramètre de constructeur primaire d'une classe qui rencontre un membre, ou tenez-le dans un champ à vous (`private readonly string _name = name;`). Implémentez `IEnumerable<T>` sur un seul type et sortez une autre séquence par un membre à elle (`public IEnumerable<string> Names => …`), et retournez ce que retourne le membre que le jumeau garde depuis un `GetEnumerator()` non générique ou un `Current`, à travers lui. Faites rendre à une implémentation explicite ce que répond le membre qu'elle rencontre, là où les deux répondent pareil (`string IBar.Run() => ((IFoo)this).Run();`), ou donnez à l'un des membres des interfaces un nom à lui. L'arbre lié dit à quelle surcharge chaque appel se lie, donc c'est un manque que le compilateur peut combler en nommant les surcharges séparément, comme il le fait pour les opérateurs définis par l'utilisateur. Renommez l'un de deux membres sur une même clé (une propriété automatique statique à côté d'une méthode statique de son nom, le champ `_label` d'un composant à côté de `Label`, un membre dérivé sur la clé de sa base), gardez un seul `operator +` et écrivez l'autre comme une méthode d'un nom à elle, et donnez un nom à lui à un membre sur un nom que le jumeau tient (`Resized(int)` pour le `With(int)` d'un record, `Format(string)` pour `ToString(string)`). |
| `EQ1008` | Une classe s'appuie sur un membre d'interface par défaut d'une interface compilée dans un assemblage référencé en dehors du SDK. JavaScript n'a pas d'interfaces, donc eqc écrit chaque default qu'une classe prend dans son jumeau : converti depuis la source de l'interface quand la compilation l'a, et délégué à la copie du runtime pour les interfaces propres au SDK (`IAppTheme`, `ICodeLanguage`, `ICodeCompletionProvider`), les interfaces publiques des assemblages que le runtime fournit. L'interface de tout autre assemblage n'a ni l'un ni l'autre, quel que soit l'espace de noms qu'elle déclare, donc le jumeau n'a pas un tel membre et un appel à celui-ci dans le navigateur rencontrerait undefined. De même pour un default qui utilise un membre statique d'une interface, qui n'a aucune forme JavaScript pour le tenir. | Déclarez le membre dans la classe, ou gardez la classe hors du code client. |
| `EQ1009` | Un constructeur d'un record, d'un struct ou d'une classe simple que son jumeau ne peut pas atteindre (celui d'une classe simple *Depuis 0.2.0-preview.61*). Une classe JavaScript a un seul constructeur, donc son jumeau prend une branche par constructeur C# selon combien d'arguments sont arrivés, ses paramètres optionnels comptés : chaque constructeur qui fait son propre travail (le primaire, ou un explicite qui ne chaîne pas avec `: this(…)`) lie ses paramètres, fixe les membres, appelle le constructeur de sa base et exécute son corps, et chacun qui chaîne exécute celui vers lequel il chaîne après avoir évalué les arguments de la chaîne. Un constructeur qui prend un nombre d'arguments qu'un autre prend aussi ne peut pas en être distingué, et un qui chaîne vers un constructeur qui chaîne à son tour, ou `: this()` vers le constructeur implicite d'un struct à côté de constructeurs à lui, atteint son travail par rien. Le constructeur de copie d'un record (`protected R(R original)`) n'est pas une branche : `new` ne l'atteint jamais (*Depuis 0.2.0-preview.61*). Pas plus que le constructeur que seules les sérialisations de .NET appellent, `(SerializationInfo, StreamingContext)`, que le modèle d'exception de Visual Studio écrit à côté de `(string, Exception)` : le navigateur n'a pas de `SerializationInfo`, et une classe d'exception de l'app est une classe dont les constructeurs sont vérifiés comme ceux de toute classe (*Depuis 0.2.0-preview.61*). Un appel de l'un que le navigateur ferait, un `new`, ou la clause `: base(…)`, `: this(…)` ou de base d'un constructeur que le jumeau écrit, est refusé, puisque sans branche pour lui l'appel exécuterait un autre constructeur à deux arguments (`new Snap(info, context)` exécutait `Snap(string, string)`) ; celui du modèle appelle celui de sa base, n'est pas une branche, et ne fait aucun appel (*Depuis 0.2.0-preview.61*). | Donnez au constructeur un nombre d'arguments à lui, ou chaînez-le vers un qui fait son propre travail. Une fabrique statique (`static Coded FromText(string text) => new(text.Length)`) dit la même chose sans un second constructeur. Construisez un objet dont le constructeur de sérialisation est atteint par un appel à travers un autre de ses constructeurs. |

## EQ2001–EQ2019 : la construction ne peut pas traverser

Pas un manque : il n'y a pas d'équivalent dans le navigateur, ou une traduction devrait être une
supposition. Ceux-là ne rétrécissent pas avec le travail du compilateur : ils sont la forme de la
cible.

| Code | Signification | Quoi faire |
|---|---|---|
| `EQ2001` | Une construction C# sans équivalent à l'exécution dans le navigateur (intrinsèques de référence typée : `__makeref`, `__reftype`, `__refvalue`, pointeurs). | Restructurez sans elle. |
| `EQ2002` | `goto`. | Restructurez avec des boucles et des conditionnelles, ou un `break`/`continue` étiqueté (ceux-là SE traduisent). |
| `EQ2003` | `new T()` sur un paramètre de type : les arguments génériques sont effacés à l'exécution en JavaScript, donc le type concret est inconnu. | Passez une fabrique (`Func<T>`) ou la valeur déjà construite. |
| `EQ2004` | Un membre sans traduction JavaScript : une méthode d'extension dont la classe déclarante ne fait pas partie de cette compilation, ou un appel pour lequel le transpileur ne mappe rien (`Stopwatch.StartNew`, Roslyn…) dans une classe qu'il reflète, écrit qualifié ou atteint nu par `using static` (`WriteLine` sous `using static System.Console`, *depuis 0.2.0-preview.60*). Aussi une propriété ou un champ d'un type .NET qu'aucune valeur du navigateur ne porte, signalé une fois en tête d'une chaîne (`CultureInfo.CurrentCulture` dans `CultureInfo.CurrentCulture.NumberFormat.NumberDecimalSeparator`, `Environment.NewLine`, `TimeZoneInfo.Local`, `typeof(T).Name`, le `Capacity` d'une liste), qui sortirait comme un nom que rien ne définit et lirait undefined ou lèverait une erreur dans le navigateur (*depuis 0.2.0-preview.64*). Aussi une valeur `System.Range` stockée plutôt qu'utilisée pour indexer, ou remise à un indexeur qui prend le `Range` lui-même (`this[Range r]`, *depuis 0.2.0-preview.61*). Un groupe de méthodes d'un membre qu'aucun jumeau ne porte est le délégué qu'est son appel, donc un groupe dont l'appel n'a pas de traduction échoue avec le message de l'appel lui-même, au groupe (`Func<string, string, IFormatProvider, TimeSpan> read = TimeSpan.ParseExact`), et de même un groupe dont la méthode rend une valeur par un paramètre `out` ou `ref`, et un délégué avec de tels paramètres construit à partir d'un autre. Aussi un membre d'une date, d'une heure, d'un instant ou d'une durée que son jumeau ne porte pas (`TimeSpan.TryFormat`, `DateTime.ToBinary`) ; un static d'un type de PAQUET, d'un assembly dont la compilation n'a pas la source, lu, appelé ou atteint par `using static`, et une construction d'un tel type, nommés avec l'assembly (`Status.Label`, `new Gauge("a")`), tandis qu'une valeur de ce type que le serveur envoie continue de lire ses membres et qu'une constante et le membre d'une enum sont leurs valeurs ; une construction d'un type de .NET qu'aucune stratégie ne construit (`new Random()`, `new Stopwatch()`) ; et une interpolation faite `FormattableString` ou `IFormattable` ailleurs que dans `FormattableString.Invariant`, `FormattableString.CurrentCulture` et `string.Create(provider, …)` (*depuis 0.2.0-preview.64*). Aussi `GetType()` hors d'une comparaison de types à l'exécution, et `MemberwiseClone()`, appelés ou pris comme groupe de méthodes, une chaîne de lectures partie de l'un d'eux (`x.GetType().Name`) signalée une seule fois, à sa racine (*depuis 0.2.0-preview.64*). Aussi une comparaison de types à l'exécution que le navigateur ne sait pas distinguer, un récepteur tenu comme nombre, chaîne ou tableau, ou à travers `object` ou une interface (`o.GetType() == typeof(int)`), alors que celle d'exceptions et de classes et de structs dont le navigateur construit les valeurs est traduite ; et une garde d'argument sur un type que le navigateur ne tient pas comme nombre ou ne sait pas ordonner comme .NET (`ThrowIfNegative` d'un `nint`, `ThrowIfGreaterThan` d'un `Guid`) (*depuis 0.2.0-preview.68*). Un membre d'une API que seul un serveur possède (fichiers, réseau, threads du système) n'est jamais ce code : il relève de la frontière client (`EQ2102`–`EQ2107`, `EQ2112`), signalé une seule fois à l'appel. Aussi un test de type ou un `as` sur un type de paquet, auquel aucun twin ne peut répondre. | Utilisez un membre d'instance ou amenez la source déclarante ; ajoutez une stratégie ; pour le nom d'un type, écrivez `nameof(T)`, et lisez les données d'une culture ou de la machine dans une `[ServerAction]` qui remet la réponse au navigateur ; pour un intervalle, indexez avec lui directement (`text[a..b]`), ou donnez au type un `Length` (ou un `Count`) et un `Slice(int start, int length)`, qu'un intervalle appelle ; construisez le type d'un paquet et lisez ses statics dans un `[ServerAction]`, ou référencez le projet où il est écrit, dont la compilation compile les types ; appelez une méthode qui a un `out` là où sa valeur sert ; déplacez l'appel derrière un `[ServerAction]` ; ou, quand la classe entière ne tourne jamais que sur le serveur, marquez la CLASSE `[ServerOnly]` et aucun module n'est émis pour elle (0.2.0-preview.46). |
| `EQ2005` | Un itérateur infini. Les itérateurs sont MATÉRIALISÉS dans un tableau, donc la boucle tournerait pour toujours au lieu de produire paresseusement. | Donnez une fin à la boucle (une borne, un `yield break`), ou prenez ce qu'il vous faut dans la méthode. |
| `EQ2006` | Le membre ne se lie pas dans le modèle sémantique, donc toute traduction serait une supposition. | Soit le code ne compile pas, soit il manque à eqc des références ou des sources générées. Jamais supposé : voir [Compilateur](Compiler). |
| `EQ2007` | Un comparateur qui change ce qu'une collection considère égal ou dans l'ordre : l'argument `with(…)` d'une expression de collection au-delà d'un indice de capacité, ou un comparateur remis au constructeur d'une collection (`new Dictionary<string, T>(StringComparer.OrdinalIgnoreCase)`) ou à un opérateur LINQ qui trouve ses clés ou ses éléments par lui (`ToHashSet`, et `ToDictionary`, `ToLookup`, `GroupBy` et `Distinct` *depuis 0.2.0-preview.61*). Une liste, un ensemble ou un dictionnaire trouve un élément par l'égalité par défaut de son type et n'en prend pas d'autre : les comparateurs par défaut et `StringComparer.Ordinal` passent. Un tri ou une recherche binaire prend le comparateur par défaut du type, un `Comparison<T>`, les six d'un `StringComparer`, `Comparer<T>.Create` et un comparateur que vous écrivez, et refuse seulement un qu'aucun jumeau ne porte (un `StringComparer` fait pour une culture, un comparateur qu'une bibliothèque a compilé). | Retirez le comparateur, ou normalisez les clés vous-même (passez-les en minuscules à l'entrée et à chaque recherche). Pour un tri, passez un `Comparison<T>`. |
| `EQ2008` | Syntaxe de requête utilisant `join`, `let`, un second `from`, ou `into` : sa traduction en C# passe par des identifiants transparents générés par le compilateur. Aussi les formes d'initialiseur encadrées. | Réécrivez en syntaxe de méthode, où chaque opérateur est pris en charge. |
| `EQ2009` | Un composant est déclaré plus d'une fois dans un fichier (déclarations partielles). eqc émet un module par déclaration et ne peut pas les fusionner. | Combinez les membres en une seule déclaration. |
| `EQ2010` | Un symbole que le framework garde sur l'HÔTE, un type ou un seul membre marqué `[ServerOnly]`, nommé depuis du code client. Le runtime ne livre aucun jumeau, donc la référence compilerait, émettrait, et échouerait à l'hydratation sur « does not provide an export named » alors que le SSR continuerait de répondre 200. Une méthode d'extension appelée sur une valeur qui traverse nomme aussi son foyer : `curve.Ease(t)` est `CurveEvaluator.Ease(curve, t)`, et cela échouerait à l'appel. Un type déclaré dans un qui ne traverse jamais (une classe `[ServerOnly]` ou un attribut) n'a pas de jumeau non plus, comme son propriétaire n'en a aucun, tandis qu'un déclaré dans une classe d'exception de l'app traverse comme cette classe, donc le code client qui l'atteint est refusé de la même façon, quelle que soit la manière : son nom, un alias, `using static`, un opérateur ou une conversion que sa valeur apporte, ou un zéro. Un module qui importerait son jumeau le signale à la déclaration qui contient la référence (*Depuis 0.2.0-preview.61*). Un membre marqué `[ServerOnly]` est refusé partout où du code client le nomme, y compris le code de son propre type : un composant laisse une telle méthode hors de son jumeau, et son propre `Build` l'appelant serait un appel à un membre que le jumeau n'a pas (*Depuis 0.2.0-preview.62*). Une classe, une classe statique et un record la laissent aussi hors des leurs. Un accesseur `add` ou `remove` d'un événement marqué `[ServerOnly]`, reste hors de tout jumeau de la même façon, et un `+=` ou `-=` dans du code client qui l'appelle est refusé (*Depuis 0.2.0-preview.69*), et l'est aussi un abonnement par une interface que l'événement implémente ou par un événement virtuel qu'il redéfinit, quand son accesseur est réservé au serveur. Un appel ou un groupe de méthodes qui atteint une telle méthode à travers son contrat, le membre d'interface qu'elle implémente ou la méthode qu'elle redéfinit, est refusé aussi, en nommant la méthode, partout où son récepteur peut être le type qui la garde : le contrat ne porte aucun attribut, donc `((IShape)new Circle()).Area()` compilerait et lèverait une TypeError dans le navigateur, et un appel à travers une base exécuterait la méthode de la base là où .NET exécute celle du serveur. Un appel lié à une méthode qui n'est pas `[ServerOnly]`, un appel à travers `base`, un appel fait sur un type qui ne peut pas contenir la méthode, et un contrat qu'aucun code client n'appelle (une interface serveur qu'une page remplit sur le serveur) compilent, dans l'application et dans les projets qu'elle référence. Le récepteur d'une interface variante peut aussi le contenir : `ISource<object>` contient un `StringSource : ISource<string>`, et `ISink<string>` un `ObjectSink : ISink<object>`, alors que `ISource<int>` ne contient ni l'un ni l'autre. Un membre `[ServerOnly]` est refusé comme groupe de méthodes non qualifié, comme il l'était déjà à travers `this.`, et celui d'un bloc d'extension aussi, qu'aucun jumeau ne contient. Un opérateur ou une conversion `[ServerOnly]` est refusé partout où du code client l'applique : une conversion, implicite ou écrite comme un cast, une affectation composée, une égalité de tuples, l'élément d'un foreach et la partie d'une déconstruction, là où `Amount a = 7` compilerait et appellerait `Amount.fromInt(7)`. Est également refusée une méthode `[ServerOnly]` que C# appelle pour le code sans la nommer : `Deconstruct` dans une déconstruction, `Dispose` dans un `using`, et `GetEnumerator`, ou le `MoveNext`, le `Current` ou le `Dispose` de l'énumérateur qu'elle renvoie, partout où une séquence est lue, un `foreach`, un spread `[.. xs]` ou un opérateur LINQ. Un membre d'instance d'un type pour lequel le build n'écrit pas de module est refusé là où du code client le lit sur une valeur, dont la position ne nomme aucun type, sauf si l'expression de la valeur contient déjà un refus : `ledger.Describe()` sur un paramètre s'écrirait `ledger.describe()`. Un type de l'application, ou d'un projet qu'elle référence, pour lequel le build n'écrit pas de module est refusé partout où du code client écrit son nom, un type de premier niveau comme un type imbriqué : un type marqué `[ServerOnly]`, un type sur une base `[ServerOnly]`, une classe d'attribut, et le zéro d'une struct `[ServerOnly]`. Un appel, une lecture, `using static`, un groupe de méthodes, une construction, un opérateur, une extension, un test de type, l'annotation d'une variable locale ou d'un membre, et la réponse ou le paramètre d'une Server Action le nomment chacun. Une position que le module écrit comme rien est libre : le champ ou le paramètre d'un composant (annoté `any`), un cast, un `nameof`, le zéro d'un type référence, l'argument de type d'une liste de bases, qu'aucun jumeau n'écrit, le type de la clé ou de la valeur d'un dictionnaire (annoté `any` avec le dictionnaire), et une chaîne littérale qui contient le nom. Le code qui ne passe jamais au navigateur le nomme librement : le corps d'un `[ServerAction]`, un membre `[ServerOnly]`, une autre classe `[ServerOnly]`. Un composant passe au navigateur quel que soit son marquage. Aussi un override `[ServerOnly]` de `ToString`, `Equals(object)` ou `GetHashCode` sur un type qui traverse, signalé là où il est déclaré : le runtime appelle ces membres de lui-même pour le texte et l'égalité, et aucun twin ne le porte. | Appelez-le depuis du code serveur : un `[ServerAction]`, une classe `[ServerOnly]`, ou un réalisateur. Jamais depuis le `Build` d'un composant. Un appel à travers un contrat se fait aussi depuis du code serveur, ou bien on retire le `[ServerOnly]` de la méthode pour qu'elle passe au navigateur. Contrairement à `EQ2004` ceci est une DÉCISION, pas un manque : ajouter une stratégie n'est pas la réponse. |
| `EQ2011` | Un membre qui prendrait un nom que le composant du runtime utilise déjà. C# garde distincts un paramètre de constructeur primaire, un champ et une propriété, et les écrit différemment du camelCase du runtime ; JavaScript replie tout cela sur `this.<name>`, donc l'affectation remplace le membre du runtime et la page n'échoue que dans le navigateur. La liste est lue du runtime vivant, jamais saisie à la main. | Renommez le membre. Un `override` est exempté : le `Build` d'un composant est fait pour remplacer le `build` du runtime, et remplacer un membre de la base est à cela que cela sert, mais une méthode simple ne l'est pas : `public void Mount() { }` ne surcharge rien et émet quand même `mount()` par-dessus celui du runtime, donc le composant ne se monte jamais. |
| `EQ2012` | Un `[ServerAction]` sur un composant ABSTRAIT. Le serveur enregistre une action sous le nom du composant CONCRET qui la porte, il saute les types abstraits et parcourt les méthodes héritées, donc il sert `Tile/Load` alors qu'un stub émis sur la base invoquerait `CardBase/Load`. Rien ne sert cet id et la page reçoit « action not found », des deux côtés en silence. | Déclarez l'action sur le composant concret. Un alias n'est pas la réponse : le descripteur porte le TYPE de composant sur lequel invoquer, donc deux enfants qui héritent d'une action donnent deux réponses à l'id de la base ; le propriétaire d'une action héritée est une décision, pas un correctif. |
| `EQ2013` | Un type du vocabulaire dont la moitié navigateur ranime les valeurs d'un argument de type (`ServerTopic<T>`) est construit là où cet argument est, ou contient, un paramètre de type, comme dans `static ServerTopic<T> Topic<T>(string name) => new(name)`. JavaScript efface le type là, donc le topic ne porterait aucune spec et chaque charge atteindrait ses abonnés sans être ranimée : un decimal ou un long comme le texte que le câble écrit, un record sans ses membres. | Construisez le topic là où son type de charge est concret, comme membre statique du type qui déclare les topics de l'app : `static ServerTopic<RoomEvent> Room(string id) => new($"room:{id}")`. Voir [Événements serveur](ServerEvents). |
| `EQ2014` | Un type d'exception est construit ou testé là où un argument de type qu'il porte, le sien ou celui d'un type dans lequel il est imbriqué, est, ou contient, un paramètre de type, comme dans `static Exception Of<T>() => new Failed<T>()`, `catch (Failed<T>)`, ou `new Missing()` dans la classe générique qui le déclare. Une exception porte les types qu'elle est, que lisent un `catch` typé, un `is` et son nom, et JavaScript efface un paramètre de type, donc l'exception porterait, ou le test comparerait, `T` lui-même : `catch (Failed<int>)` manquerait ce que `Of<int>()` lève (*Depuis 0.2.0-preview.61*). | Construisez et testez une exception là où ses arguments de type sont des types concrets, et déclarez une classe d'exception en dehors d'un type générique. |
| `EQ2015` | Un test de type contre une interface à laquelle le navigateur ne sait pas répondre, comme dans `x is IComparable`, `x as IEnumerable<int>` ou un motif de type sur l'une d'elles. JavaScript n'a pas d'interfaces : une classe que le compilateur écrit déclare celles qu'un test peut demander, et le test les lit : une interface de l'app elle-même ou d'un projet qu'elle référence, une d'un assembly que le runtime embarque transpilé en entier, et `IDisposable`. Une interface à arguments de type est refusée, puisque JavaScript les efface, de même qu'une qu'implémente une chaîne, un nombre ou un tableau, ou une du vocabulaire visuel, dont le runtime écrit les classes à la main. | Testez la classe qu'est la valeur, ou déclarez une interface de l'app que la classe implémente et testez celle-ci. |
| `EQ2016` | Un test de type contre un paramètre de type, comme dans `x is T`, `x as T`, un motif de type `T t` dans un `switch` ou un `catch (T e)`. Le navigateur ne porte pas d'arguments de type à l'exécution : une valeur n'en est marquée que sous forme de texte, et « est un `T` » accepte une sous-classe, à laquelle aucun texte ne répond, donc rien ne dit ce qu'est `T`. | Passez le test en argument (un `Func<object, bool>`, ou le `Type` à comparer), ou testez une classe que la valeur est. |
| `EQ2017` | Un `[ServerAction(TimeoutSeconds = …)]` que l'appel ne pourrait pas tenir : inférieur à 0, supérieur à 600, ou pas une constante que le build sait lire. Le navigateur attend ce temps puis abandonne l'appel (sans valeur, ou 0, c'est 30 secondes) ; une valeur négative abandonnerait tout de suite, et une heure garderait une requête ouverte bien après qu'un proxy devant l'application l'a coupée (*depuis 0.2.0-preview.73*). | Indiquez de 1 à 600 secondes, ou 0 pour la valeur par défaut. Un travail sans borne répond tout de suite et envoie son résultat par un [`ServerTopic<T>`](ServerEvents-fr). |
| `EQ2018` | Un membre statique d'une classe statique générique atteint par un argument de type connu seulement à l'exécution : `Cache<U>.Keep(u)` dans une méthode générique, ou `Cache<T>` depuis un type déclaré à l'intérieur. C# garde un jeu de statiques par type fermé, et le navigateur en garde aussi un par type fermé, créé à sa première utilisation ; dans la classe, ses propres membres atteignent leur propre type fermé, et un type fermé que le code nomme (`Cache<int>`) est le sien. Le navigateur ne porte pas d'arguments de type à l'exécution, donc rien ne dit quel type fermé est `Cache<U>` (*depuis 0.2.0-preview.73*). | Atteignez la classe par un type fermé, ou passez ce que ses statiques gardent (la valeur, ou un `Func<T>` qui la lit), depuis un code où l'argument de type est connu. |
| `EQ2019` | Une marque de serveur sur un accesseur. C# accepte `[ServerAction]` et `[ServerOnly]`, attributs de méthode, sur n'importe quel accesseur, et aucune ne signifie là ce qu'elle signifie sur une méthode. `[ServerAction]` sur n'importe quel accesseur (un getter, un setter, celui d'un indexeur ou le `add`/`remove` d'un événement) est refusée : le serveur n'enregistre aucun accesseur comme action et aucun stub client ne peut en appeler un. `[ServerOnly]` sur un getter ou un setter de propriété ou d'indexeur est refusée aussi, car elle traverserait avec son code serveur au lieu d'écarter les lectures et écritures du client. Les mêmes marques sont refusées sur un accesseur de propriété, d'indexeur ou d'événement par défaut d'une interface, et `[method: ServerAction]` sur un événement de type champ. `[ServerOnly]` sur le `add` ou le `remove` d'un événement garde l'accesseur sur le serveur et reste valide. | Déplacez le code dans une méthode `[ServerAction]` et appelez-la, ou dans une méthode `[ServerOnly]` appelée depuis du code serveur, ou retirez la marque. |

## EQ2100–EQ2101 : modèles resx

Le contrat de localisation, vérifié sur la machine de compilation plutôt qu'à l'arrivée d'un
visiteur.

| Code | Signification | Quoi faire |
|---|---|---|
| `EQ2100` | À propos de **cet appel** : le modèle doit être un format composite valide dont les spécificateurs sont dans le sous-ensemble pris en charge, et l'appel doit passer chaque trou qu'il déclare. | Corrigez le nombre d'arguments, ou retirez le spécificateur hors sous-ensemble (un alignement comme `{0,10}` est hors v1). |
| `EQ2101` | À propos des **traductions** : le resx de chaque culture est tenu contre le neutre, qui est le contrat d'arité. | Corrigez le modèle de la culture : un `{n}` perdu ou en trop casse la compilation, pas la page. |

## EQ2102–EQ2107, EQ2112, EQ2114 : la frontière client/serveur

Du code client a cherché une API qui n'existe que sur un serveur, ou une valeur que seul le serveur
a. Le pont est `[ServerAction]`.

Le code client est ce qui passe au navigateur, et le build lit cela et rien d'autre : chaque membre d'un
composant que son module contient, d'un composant sans état comme d'un composant avec état, et chaque
classe, record et classe statique que le module d'une page atteint. Le corps d'un `[ServerAction]`, un
membre `[ServerOnly]` et une classe `[ServerOnly]` ne passent jamais au navigateur, ils peuvent donc
utiliser toutes ces API. L'API est signalée là où le code l'écrit, une seule fois par site : un appel, une
lecture, une construction, un groupe de méthodes, une extension. C'est le namespace qui décide, jamais un
préfixe du nom d'un type, et une exception de ces namespaces est une valeur que le navigateur construit
et teste par son nom, donc une page peut lever et attraper une `IOException`.

| Code | Signification |
|---|---|
| `EQ2102` | Accès direct à une base de données (`Microsoft.EntityFrameworkCore`, `System.Data`). |
| `EQ2103` | Réseau (`System.Net.Http`, `System.Net.Sockets`). |
| `EQ2104` | Threads et verrous de l'OS (`Thread`, `Monitor`, `Mutex`, `Semaphore`, pas `Task`). |
| `EQ2105` | Lancer des processus (`System.Diagnostics.Process`). |
| `EQ2106` | Interopérabilité native / P-Invoke (`System.Runtime.InteropServices`). |
| `EQ2107` | Génération d'IL à l'exécution (`System.Reflection.Emit`). |
| `EQ2112` | Accès au système de fichiers (`System.IO`). |
| `EQ2114` | Une page utilise une valeur que le conteneur du serveur lui a donnée (un paramètre de constructeur d'un type classe, ou un membre où la page en garde une) d'une façon que la compilation ne peut pas suivre : une méthode appelée sur elle, la valeur passée là où la compilation n'a pas de source, convertie en texte, comparée, énumérée, stockée dans une collection, lue par un membre qu'un type .NET déclare sur une valeur qui ne traverse pas entière (le `Count` d'une liste ou d'un ensemble d'objets, le `Value` d'une paire), lue par un type dont le membre de ce nom est masqué par le type propre de la valeur (`new`), ou lue pendant la construction de la page. Une telle valeur traverse vers le navigateur seulement comme ce que le navigateur en lit, donc un usage que la compilation ne peut pas voir dessinerait autre chose là-bas. Signalé par le générateur de source, donc cela se voit dans l'éditeur. Décidez sur le serveur, dans `PrefetchAsync` ou un membre `[ServerOnly]`, et gardez le résultat dans un champ ; ou appelez un `[ServerAction]` quand l'état du navigateur est une entrée. |

`EQ2114` est arrivé en 0.2.0-preview.60. Un service que le conteneur remet à une page ne traverse pas
entier (voir [Intégration serveur](ServerIntegration)).

`EQ2112` se tient à l'écart de sa famille exprès : `EQ2101` appartient à la vérification resx
ci-dessus. Ce n'est pas un faux pas de numérotation à ranger.

## EQ2108–EQ2111, EQ2113 : un sens par cible, ou aucun

La construction se traduit, mais se LIRAIT différemment sur le serveur et dans le navigateur. Plutôt
que de choisir pour vous, eqc demande.

| Code | Signification | Quoi faire |
|---|---|---|
| `EQ2108` | Un `CultureInfo` que le navigateur ne peut pas suivre : le formatage traverse `InvariantCulture` et `CurrentCulture`, et lire un nombre (`Parse`/`TryParse` sur tout type numérique, `Convert.ToInt32` et ses frères sur une chaîne, `Convert.ToDecimal` sur une chaîne ou sur une valeur qui peut en contenir une, comme un `object`) `InvariantCulture`, `CurrentCulture` et un null, puisque le navigateur lit la culture de la page et l'invariante. `Convert.ToBoolean` ne consulte jamais son fournisseur mais C# l'évalue, donc il traverse `InvariantCulture`, `CurrentCulture` et un null, qui sont des lectures sans effet, et tout autre fournisseur qu'une app écrit, tandis qu'un autre `CultureInfo` (`GetCultureInfo(name)`, `new CultureInfo(name)`), qui peut lever, n'a pas de jumeau pour l'évaluer. La culture est la propriété à laquelle le fournisseur se lie, quelle que soit son écriture : un membre d'un autre type qui s'appelle aussi `InvariantCulture` est refusé, puisqu'il peut retourner n'importe quelle culture. | Formatez avec un spécificateur explicite (`ToString("N2")` suit la culture de l'app sur les deux cibles), ou convertissez et lisez avec la culture invariante. |
| `EQ2111` | `GetService` sans argument de type à traverser : le registre est indexé par le NOM de l'interface, et il n'y a rien sur quoi indexer. | Appelez la surcharge générique. |
| `EQ2113` | `ConfigureAwait` est abandonné, il y a un seul contexte sur lequel reprendre, et l'abandonner jetterait un argument NON CONSTANT sans l'évaluer. | Passez une constante, ou évaluez l'expression dans une variable locale d'abord. |

`EQ2110` n'est pas signalé : un nombre lu depuis du texte sans culture est lu dans la culture de la
page dans le navigateur, comme .NET lit la culture courante (*Depuis 0.2.0-preview.66*).

## EQ2115 : la Content-Security-Policy

| Code | Signification | Que faire |
|---|---|---|
| `EQ2115` | Un handler inline de l'escape hatch dans une app qui a activé la Content-Security-Policy : `HtmlElement.OnClientClick` ou `OnLoad`, ou une clé de `DynamicElement.CustomAttributes` qui commence par `on`. Ils écrivent du JavaScript comme texte dans un `onclick` ou un `onload`, et une politique stricte refuse tout handler inline dans le navigateur, où que le markup ait été écrit. Lu dans chaque source du build, les projets que l'app référence compris. | Gérez l'événement en C# : un `OnClick`, ou une entrée de `CustomEvents`, que le runtime attache comme listener. |

## EQ2116 : un service propre à l'app dans le navigateur

Un composant qui reçoit un service propre à l'app par son constructeur le reçoit dans le navigateur à partir de l'enregistrement de l'app dans `Program.cs`, construit comme le conteneur le construit. Le build refuse les cas où le navigateur n'aurait rien à résoudre, au lieu que la page échoue à l'hydratation.

| Code | Signification | Que faire |
|---|---|---|
| `EQ2116` | Un service que le navigateur résout ne peut pas y être construit : un composant a besoin d'un service de l'app que `Program.cs` n'enregistre pas (`AddSingleton`, `AddScoped`, `AddTransient` ou leurs formes `TryAdd`), ou enregistre seulement comme quelque chose que le serveur exécute (une factory, une instance), ou enregistre plus d'une fois ; ou son implémentation n'a pas de constructeur public, reçoit un paramètre qu'aucun conteneur ne fournit, a deux constructeurs publics au plus grand nombre de paramètres, entre lesquels le conteneur ne sait pas choisir, ou dépend d'elle-même par ses propres enregistrements ; ou l'app déclare deux interfaces du même nom, que le conteneur du navigateur, indexé par le nom, ne distingue pas. Lu dans les sources de l'app et les projets qu'elle référence. | Enregistrez la classe elle-même, `builder.Services.AddSingleton<IService, Service>()`, une fois ; donnez une valeur par défaut à un paramètre du constructeur qui n'est pas un service ; ou déclarez le paramètre du composant comme `IService?` quand il peut fonctionner sans lui. |

## EQ3001–EQ3007 : le générateur d'apps Photon

| Code | Signification |
|---|---|
| `EQ3001` | Une app Photon n'a pas de programme. |
| `EQ3002` | Une app Photon a plus d'un programme. |
| `EQ3003` | La raison d'une capacité doit être une constante. |
| `EQ3004` | La clé d'une autorisation doit être une constante : elle est signée dans l'app au moment de la compilation, donc une clé construite à l'exécution n'atteint jamais la signature. |
| `EQ3005` | Un fait de bundle doit être constant : l'Info.plist est écrit au moment de la compilation, donc un argument construit à l'exécution n'atteint jamais le manifeste de l'app. L'un ou l'autre argument compte, et quoi que la méthode prenne : une chaîne, un bool, un `AppCategory`. |
| `EQ3006` | Une app Photon écrit son propre point d'entrée. Le SDK en génère un depuis `CreateApp`, donc une app qui a gardé son `Main` (ou ses instructions de haut niveau) en a deux, ce que le compilateur signale comme `CS0017` contre un fichier généré que l'app n'a jamais vu. Supprimez celui de l'app : ce qu'il faisait d'abord appartient à `CreateApp`, qui est la seule moitié qu'Android exécute. |
| `EQ3007` | Un schéma qu'une app de téléphone ouvre doit être une constante. Un téléphone ne répond `CanOpen` que pour les schémas que son manifeste liste (`LSApplicationQueriesSchemes` sur iOS, `queries` sur Android), et le manifeste est écrit au moment de la compilation, donc un schéma passé à `builder.Workspace.Opens(…)` ou à `OpenUrlPolicy.Allowing(…)` qui serait construit à l'exécution ouvrirait ses liens et on lui dirait quand même que rien ne les ouvre. Signalé seulement là où un manifeste est écrit : une app de bureau lit la ligne à l'exécution seulement. |

## EQ3101–EQ3107 : les générateurs de source et leurs analyseurs

La surface de fabrique générée et les modèles de formulaire, et ce que les analyseurs des générateurs
lisent à chaque compilation et dans l'éditeur pendant la saisie. EQ3106 et EQ3107 viennent des deux
SDK : une app Photon les rencontre comme une app web.

| Code | Signification |
|---|---|
| `EQ3101` | Un composant élit plus d'un constructeur de fabrique (`[UiFactory]`). |
| `EQ3102` | Deux composants partagent un nom. |
| `EQ3103` | Une propriété de modèle de formulaire a un type qu'aucune zone de texte ne peut contenir. |
| `EQ3104` | Un attribut de validation n'a aucune règle à devenir. |
| `EQ3105` | Un `[Compare]` nomme une propriété que ce formulaire n'a pas. |
| `EQ3106` | Une constante passée à un paramètre en dehors des valeurs qu'il admet, telles que le paramètre les déclare avec le `[AllowedValues]` de .NET : un `Icon` de 22 dp, dont la taille est l'une de 16, 20, 24 et 32 (`IconSize`). Le nœud la refuse quand il est construit, sur le serveur comme dans le navigateur, donc sans cette vérification la page casserait là où rien dans la compilation ne regarde. Un paramètre de l'app marqué `[AllowedValues]` est lu de la même façon. Une valeur connue seulement à l'exécution est laissée à la vérification du paramètre lui-même. |
| `EQ3107` | *(avertissement)* Un accesseur resx lu une seule fois, dans un static : `static readonly string Title = Strings.Title;`, l'initialiseur d'une propriété static ou un constructeur static. L'accesseur répond dans la culture du moment où il est lu, et un static est initialisé par le premier qui l'atteint : sur le serveur, chaque requête suivante reçoit le texte de celle-là, et dans le navigateur un changement de langue le laisse derrière. Lisez-le là où il est affiché, dans un getter (`static string Title => Strings.Title;`) ou une méthode. |

## EQ4xxx : la compilation du SDK

Levés par les cibles MSBuild du SDK elles-mêmes, avant ou après le passage du compilateur.

| Code | Signification | Quoi faire |
|---|---|---|
| `EQ4001` | L'outil d'icônes d'eQuantic, `eqicon`, qui écrit les icônes de l'app, les catalogues vectoriel et de polices, le manifeste de capacités et le bundle macOS, manque là où le SDK le cherche. Dans une compilation depuis l'arbre de sources du dépôt, `eQuantic.UI.Native.Build` ne s'est pas compilé avant ce projet : un graphe de compilation cassé. Depuis un paquet, le paquet a été livré sans `tools/net10.0/eqicon.dll`. | Aucun des deux ne se répare en compilant deux fois. Depuis la source, l'outil est un `ProjectReference` de chaque projet d'app, donc regardez les erreurs au-dessus de celle-ci, la compilation de l'outil lui-même a échoué, ou regardez qui a retiré l'arête. Depuis un paquet, supprimez les dossiers `equantic.*` du cache NuGet (`dotnet nuget locals global-packages --list` dit où il est), restaurez de nouveau, et signalez la version du paquet si cela persiste. |
| `EQ4002` | Le compilateur d'eQuantic, `eqc`, qui transforme les composants de l'app en JavaScript, manque là où le SDK le cherche : dans une compilation depuis l'arbre de sources du dépôt, `eQuantic.Build` ne s'est pas compilé avant ce projet ; depuis un paquet, le paquet a été livré sans `tools/net10.0/eqc.dll` ; ou un `EqcCliPath` explicite nomme un fichier qui n'est pas là. | Comme EQ4001 : cela ne se répare pas en compilant deux fois. Depuis la source, lisez les erreurs au-dessus de celle-ci ou restaurez le `ProjectReference` ; depuis un paquet, videz le cache eQuantic et restaurez ; avec un `EqcCliPath` explicite, corrigez le chemin. |
| `EQ4003` | *(avertissement)* L'app sera signée avec une exception au runtime durci (`com.apple.security.cs.*`, la famille qui relâche une protection que le runtime durci impose) alors que la compilation n'est pas durcie. La clé atteint la signature et le système ne la consulte jamais. Le SDK signe avec `--options runtime` seulement quand `EqHardenedRuntime` vaut `true`, donc toute autre valeur non vide est une compilation non durcie, `false`, `off`, et la faute de frappe `ture` pareillement, et le message cite en retour ce qui a été écrit. Une valeur VIDE est une compilation de développement ordinaire et n'est jamais signalée. | Mettez `EqHardenedRuntime=true`, ou retirez la déclaration. Pas `EqSigningIdentity` : cela active le durcissement seulement là où la propriété est vide, donc cela ne répond pas à ceci. Notez ce que cela ne signifie PAS : les permissions de l'App Sandbox (`com.apple.security.network.*`, `…files.*`, `…device.*`) répondent à `PhotonEntitlements.AppSandbox`, pas au runtime durci, et une compilation de développement ad-hoc les honore, donc elles ne sont jamais signalées ici. |
| `EQ4004` | Un programme que la compilation a démarré s'est terminé avec un code de sortie différent de zéro et n'a signalé aucune erreur propre : `eqc`, `eqicon`, bun, git, ou sur macOS `codesign`, `ditto`, `notarytool`, `stapler` ou `hdiutil`. Le message nomme le programme et les arguments avec lesquels il a été démarré, comme l'`Exec` de MSBuild nommait sa commande, sauf pour un appel dont la ligne de commande n'est pas répétée : celle du notaire, qui porte un mot de passe. Un programme qui a signalé ses propres erreurs, les codes EQ d'eqc par exemple, ne reçoit pas d'EQ4004 après elles. | Lancez la commande que le message nomme, depuis le dossier du projet, pour voir ce que le programme dit. Un programme qui n'est pas du tout sur la machine, c'est le MSB6003 propre à MSBuild. |
| `EQ4005` | Un fichier `.ttf` ou `.otf` sous le dossier `Assets` de l'app n'est pas une police que le SDK peut livrer. Le SDK embarque chaque fichier de police qui s'y trouve et lit sa famille, ses graisses et son italique dans le fichier lui-même, donc un fichier qu'il ne sait pas lire livrerait un thème dont la police retombe en silence sur celle de repli. Le message dit pourquoi : une collection de polices (`.ttc`), une police web (WOFF ou WOFF2), un fichier qui n'est pas une police, un dont les tables dépassent sa fin, un dont le nom de famille ne peut pas s'écrire dans une page (lettres, chiffres, espaces et `-_.+` seulement), ou un dont la famille n'a ni lettre ni chiffre pour nommer son membre du catalogue. | Livrez chaque police comme un fichier OpenType à part, le `.ttf` ou `.otf` dont une police web a été faite, que le moteur de texte de chaque cible lit. Retirez d'`Assets` ce qui n'est pas une police. |
| `EQ4006` | Deux fichiers de police sous `Assets` revendiquent la même police : une famille, des graisses qui se chevauchent et le même style, comme un Regular statique et un fichier variable dont l'axe de graisse couvre 400. Ou deux familles dont les noms donneraient le même membre du catalogue. | Gardez un des fichiers. Une police variable couvre déjà toutes les graisses de son axe, donc elle remplace les fichiers statiques de son style. |
| `EQ4007` | Un `[assembly: GoogleFont(…)]` que le build ne sait pas lire. Le build le lit avant que l'app compile, par la syntaxe du fichier où il se trouve, parce que les polices qu'il récupère sont embarquées dans cette même compilation : la famille est un littéral de chaîne, chaque graisse un membre de `FontWeight`, et `Italic` vaut `true` ou `false`, écrits en toutes lettres là où se trouve l'attribut. Le message dit ce qu'il a trouvé à la place, comme une constante déclarée ailleurs, un cast ou un nombre, ou une famille vide. Ou deux familles déclarées dont les noms ont les mêmes lettres et chiffres, comme `Roboto Mono` et `RobotoMono`, sous lesquels le build garde leurs fichiers. Ou un alias de l'attribut (`using GFont = …GoogleFontAttribute;`), que le build ne lit pas : il connaît l'attribut par son propre nom. | Écrivez la famille et les graisses en toutes lettres dans l'attribut : `[assembly: GoogleFont("Inter", FontWeight.Regular, FontWeight.Bold, Italic = true)]`. |
| `EQ4008` | Google Fonts ne peut pas servir une famille que l'app déclare avec `GoogleFont` : il n'a pas de famille de ce nom, ou pas la graisse ou l'italique demandés, que le message nomme. Ou Google Fonts était injoignable, ou n'a pas répondu, alors qu'un fichier restait à récupérer, jamais épinglé ou épinglé mais pas encore sous `obj`. | Écrivez le nom de la famille et ses coupes comme Google Fonts les a. Pour un fournisseur injoignable, relancez le build une fois le réseau revenu : un build dont tous les fichiers sont récupérés ne demande rien à Google. |
| `EQ4009` | Une épingle de `fonts.lock.json` ne tient plus. Le fichier que Google sert à une URL épinglée n'est pas celui épinglé (son SHA-256 diffère), Google ne sert plus l'URL épinglée, ou une coupe a été ajoutée à une famille que Google a remplacée depuis que ses coupes ont été épinglées, ce qui mélangerait deux versions de Google dans une famille. Ou le lock lui-même ne tient pas, et il n'est jamais lu comme moins d'épingles. Le build s'arrête plutôt que de changer le texte de l'app sans que l'app le choisisse, et laisse le lock tel qu'il était. | Retirez la famille de `fonts.lock.json`, ou supprimez le fichier pour renouveler toutes les familles, et le build suivant épingle les fichiers que Google sert maintenant. Committez le nouveau lock après avoir regardé le texte dans ces fichiers. Un lock qui ne tient pas, c'est au SDK de l'écrire : supprimez-le. |
| `EQ4010` | Le projet écrit une version d'un paquet `eQuantic.UI` qui n'est pas celle du SDK lui-même : un `Version` sur sa référence, un `VersionOverride` ou un `PackageVersion` central (Central Package Management). Le SDK, fixé dans le `msbuild-sdks` de `global.json`, vient avec ses paquets à sa propre version et donne cette version à toute référence `eQuantic.UI` qui n'en a pas, donc une seconde version déclarée dans le projet restaurerait des paquets d'une version sous un SDK d'une autre, et le build échouerait plus tard de façons qui ne nomment ni l'une ni l'autre. La même version est acceptée, car elle est redondante, non fausse. Le message nomme chaque paquet et la version écrite à côté de celle du SDK. Levé avant que les paquets soient collectés pour un restore, et avant un build (*Depuis 0.3.0-preview.2*: il lisait auparavant `EQuanticUIVersion`). | Retirez le `Version` (un paquet optionnel s'écrit `<PackageReference Include="eQuantic.UI.Lucide" />`), le `VersionOverride` ou le `PackageVersion` central, et changez la version dans `global.json` seul. |
| `EQ4011` | Le build utilise un nom que le SDK a retiré. Ce qu'une app définit s'appelle `Eq…` (`EqSourceMaps`, `EqSigningIdentity`, `EqBundleId`), et les noms d'avant étaient `EQuantic…` ; le build nomme chacun de ceux qu'il a trouvés, avec celui à écrire à la place, où que l'ancien ait été défini : le projet, `Directory.Build.props`, `-p:` ou l'environnement, le mot de passe de notarisation d'un CI compris (la valeur n'est jamais imprimée). La métadonnée `EQuanticFont` sur un `EmbeddedResource` est refusée de même, `IsEQuanticDevMode` n'a pas de nouveau nom, puisqu'il est désormais celui du SDK, et `EQuanticUIVersion` non plus : le SDK ne la lit plus, chaque paquet `eQuantic.UI` prend la version du SDK, et un projet hors du SDK qui la lit a besoin d'une propriété au nom bien à lui. Un paquet d'icônes qui se déclare avec l'ancien `EQuanticIconPack.marker` est refusé aussi, avec le nom du paquet et le nouveau `EqIconPack.marker`. L'ancien nom n'est jamais lu, car un réglage que le SDK ne lit plus serait ignoré en silence, et une app qui le garderait partirait non signée. Levé avant que les paquets soient collectés pour un restore, et avant un build, une fois, en les listant tous (*Depuis 0.3.0-preview.2*). | Renommez chaque nom que le message liste, comme il le dit ; supprimez les deux qui n'ont pas de nouveau nom. Le reste de la migration est sur [Upgrading](Upgrading). |
| `EQ4012` | Un build à côté de l'arbre de sources du dépôt lui-même a un `PackageReference` vers un paquet `eQuantic.UI` sans version. À côté de l'arbre un paquet est un projet et il n'y a pas de version de paquet à donner, et en remplir une restaurerait le paquet le plus récent d'un flux sous des projets de l'arbre, mêlant les versions en silence (*Depuis 0.3.0-preview.2*). | Référencez le projet, comme le font les samples : `<ProjectReference Include="../../src/eQuantic.UI.Lucide/eQuantic.UI.Lucide.csproj" />`. Le dossier d'un paquet ne porte pas toujours son id (`eQuantic.UI.FontAwesome6.Solid` compile `eQuantic.UI.FontAwesome6Solid.csproj`). |
