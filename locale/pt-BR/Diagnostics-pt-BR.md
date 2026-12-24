# Diagnósticos

> 🌐 Esta página em: [English](Diagnostics) · **Português** · [Español](Diagnostics-es) · [Français](Diagnostics-fr) · [Deutsch](Diagnostics-de)

Todo erro e aviso de build que o eqc pode imprimir, com o que significa e o que fazer. Os códigos
são estáveis: são por eles que você busca, e são eles que uma supressão nomeia.

Esta página vem da mesma referência que o repositório confere: `docs/DIAGNOSTICS.md`, mantida
contra o compilador por `DiagnosticsDocumentedTests`. Um código que o compilador — ou um target
MSBuild do próprio SDK — levanta e não tem linha aqui quebra a build, assim como uma linha que
nomeia um código que não existe mais — e assim também um código que ganha um novo ponto de
emissão, o que não é regra de estilo: **um código levantado para dois erros sem relação** passa num
teste verde para cada um, porque os dois nunca se encontram numa mesma compilação.

Os diagnósticos saem no formato canônico do MSBuild, então a IDE e o `dotnet build` linkam ambos:

```text
Pages/Counter.cs(14,9): error EQ2002: C# 'goto' cannot be transpiled to JavaScript …
```

## Os que você encontra primeiro

A maioria dos builds que param, param num de poucos códigos, e cada um tem o mesmo tipo de
correção. Aqui estão eles como o build os imprime, cada um com o código que o causou e o código que
o corrige.

### Um arquivo, um banco de dados ou outro serviço: `EQ2112`, `EQ2102`, `EQ2103`

```csharp
private void Open() => SetState(() => _text = File.ReadAllText("draft.txt"));
```

```text
Pages/DraftPage.cs(9,51): error EQ2112: 'System.IO.File' (file-system access) is not available in a client component. Move this to a [ServerAction].
```

O handler roda no browser, que não tem sistema de arquivos. Leia o arquivo numa Server Action, e
entregue à página o texto dele:

```csharp
[ServerAction]
public Task<string> ReadDraft() => File.ReadAllTextAsync("draft.txt");

private async Task Open()
{
    var text = await ReadDraft();
    SetState(() => _text = text);
}
```

Um banco de dados (`EQ2102`) e o `HttpClient` (`EQ2103`) vão para uma Server Action do mesmo jeito.
[Onde o seu código roda](WhereCodeRuns-pt-BR#serviços-numa-action) mostra como uma action alcança um
serviço.

### Esperar uma task sem `await`: `EQ2004`

```csharp
private void Load() => SetState(() => _orders = LoadOrders().Result);
```

```text
Pages/OrdersPage.cs(19,53): error EQ2004: 'System.Threading.Tasks.Task<System.Collections.Generic.List<Todos.Pages.Order>>.Result' has no JavaScript translation …
```

O browser roda a página numa thread só, então não consegue parar e esperar. Use `await` na task em
vez disso:

```csharp
private async Task Load()
{
    var orders = await LoadOrders();
    SetState(() => _orders = orders);
}

// Dentro do Build:
Button("Load", onPressed: () => _ = Load())
```

O `.Wait()` para o build do mesmo jeito.

### Reflexão: `EQ2004`

```csharp
Text($"{typeof(Order).Name} list", TypeRole.Title)
```

```text
Pages/OrdersPage.cs(29,21): error EQ2004: 'System.Reflection.MemberInfo.Name' has no JavaScript translation …
```

O browser não guarda descrição nenhuma dos seus tipos. Um nome que você conhece enquanto escreve o
código vem do `nameof`, que o build responde:

```csharp
Text($"{nameof(Order)} list", TypeRole.Title)
```

### Comparar texto pela cultura atual: `EQ1004`

```csharp
.. _orders.Where(o => o.Reference.StartsWith(_query)).Select(o => Text(o.Reference)),
```

```text
Pages/OrdersPage.cs(30,35): error EQ1004: 'o.Reference.StartsWith(_query)' matched the string.StartsWith with no StringComparison (.NET searches by the current culture here, which has no search in the browser: pass StringComparison.Ordinal or OrdinalIgnoreCase) …
```

Sem um `StringComparison`, o .NET compara pela cultura atual, o que o browser não consegue fazer do
mesmo jeito. Diga como comparar:

```csharp
.. _orders.Where(o => o.Reference.StartsWith(_query, StringComparison.OrdinalIgnoreCase)).Select(o => Text(o.Reference)),
```

### Um método que só o servidor tem: `EQ2010`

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

O `[ServerOnly]` deixa o método fora do browser, então o próprio código da página não pode chamá-lo.
Um método que a página chama é uma Server Action:

```csharp
[ServerAction]
public Task<decimal> SumOrders() => GetService<OrderStore>()!.SumAsync();
```

### Um serviço que a página recebeu no servidor: `EQ2114`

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

O servidor constrói a página com o `store`, e o browser a constrói sem ele. Chame o serviço a partir
de uma Server Action, e faça o handler chamar a action:

```csharp
[ServerAction]
public Task<List<Note>> LoadNotes() => store.ListAsync();

private async Task Reload()
{
    var notes = await LoadNotes();
    SetState(() => _notes = notes);
}
```

## EQ0xxx — o host de build

O próprio processo `eqc`, antes ou em volta de uma compilação.

| Código | Significado | O que fazer |
|---|---|---|
| `EQ0000` | Um erro de compilação chegou sem código próprio. | Leia a mensagem — o que falta é o código, não o diagnóstico. |
| `EQ0001` | O eqc quebrou. | É bug do compilador. A mensagem traz a exceção; reporte com o fonte que a provocou. Um caso não é do compilador: os projetos que o app referencia não puderam ser lidos do fonte, porque a lista que o SDK escreveu para o build não está lá ou não tem nenhum projeto, ou um assembly ou um projeto que ela cita não está lá. A mensagem diz o que não se sustentou, e o build para ali, porque seguir escreveria uma página que cita tipos que nada importa (*Desde 0.2.0-preview.62*). Faça o build de novo, e reporte se continuar. |
| `EQ0002` | A lista de referências do MSBuild está vazia, então o modelo semântico viria de uma compilação incompleta e argumentos nomeados poderiam sair na ordem errada. | Reconstrua (`dotnet build`). Se persistir, o alvo `EqCompile` rodou sem `FindReferenceAssembliesForReferences`. |
| `EQ0003` | O conjunto do runtime, entregue ao build pelo manifesto (`runtime.modules.json`), não tem módulo que exporte um tipo que o app nomeia. O manifesto é escrito pelo build do Server, então o build e o SDK que traz o tipo discordam. | Compile contra o SDK que traz o tipo, ou rode `dotnet restore --force`. |

## EQ1xxx — a tradução ainda não existe

Uma lacuna do compilador, não do seu código. O construto é C# legal e poderia ser traduzido; hoje
nada o faz. São os códigos que encolhem conforme o compilador cresce.

| Código | Significado | O que fazer |
|---|---|---|
| `EQ1001` | Um tipo de **expressão** C# sem estratégia de transpilação. | Reescreva numa forma transpilável, ou adicione uma estratégia de conversão para o construto. |
| `EQ1002` | Um tipo de **statement** C# sem estratégia. | Idem. |
| `EQ1003` | Um **nó** C# (nem expressão nem statement) sem estratégia. | Idem. |
| `EQ1004` | Uma estratégia **casou** com o construto, mas esta forma exata não tem emissão — a tradução sairia silenciosamente errada, então ela para. | Reescreva a forma, ou adicione o caso que falta à estratégia. |
| `EQ1005` | Dois tipos dividem o nome do twin, que os namespaces não separam. Dois tipos da app, ou dos projetos que ela referencia, com o mesmo nome ou com nomes que diferem só em maiúsculas (um arquivo só no Windows e no macOS), em dois arquivos ou num só: os twins seriam UM arquivo e o segundo sobrescreveria o primeiro. Ou um módulo nomeia um tipo da app e um tipo do SDK com um mesmo nome, o record `Text` da própria app ao lado do `Text` do vocabulário, ou um record chamado `Card` numa tela que mostra o `Card` do SDK: o módulo importa o nome uma vez, então o código que construiu um receberia o outro no navegador. O que só o código de servidor nomeia (um membro `[ServerOnly]`, o corpo de uma Server Action) não é nome do módulo. | Renomeie o tipo da app. |
| `EQ1006` | *(aviso)* Um tipo está declarado em mais de um lugar e o eqc emite um módulo por declaração, então o twin fica só com os membros da primeira. | Junte numa declaração só, ou mantenha juntos os membros que um componente usa. Inofensivo quando as outras metades são server-only, e é por isso que não para a build. |
| `EQ1007` | Um nome de método declarado duas vezes num tipo: duas sobrecargas, ou dois nomes que viram um só (`Foo` e `foo`). O C# distingue sobrecargas pelos parâmetros, e uma classe JavaScript tem um membro por nome, então o twin ficaria com uma delas e toda chamada chegaria a ela: uma classe, um record ou uma classe estática ficariam com a ÚLTIMA, um componente com a PRIMEIRA, tudo em silêncio. Um método estático e um de instância podem ter o mesmo nome, as duas metades de um método partial são um método só, e também as de uma propriedade, de um indexador ou de um evento partial, escritos a partir da metade que os implementa (*Desde 0.2.0-preview.69*), e uma implementação explícita de interface leva o nome da interface, que nenhuma renomeação muda, então a checagem de sobrecargas a deixa de fora; ao lado de um padrão de outra interface ela leva o nome do seu membro como qualquer membro, e é checada. Dois padrões que uma classe herda de interfaces diferentes, ou um padrão e um membro que a classe declara, caem num nome só do mesmo jeito, e os mesmos pares ao longo da cadeia de classes também: um membro que uma classe derivada declara com o nome de um padrão que a base herda (a menos que ele implemente o membro de interface desse padrão, com a classe listando a interface de novo), um padrão com o nome de um membro que a base declara, e dois padrões de membros de interface diferentes, um herdado pela base e o outro pela derivada. Um indexador leva dois nomes no seu twin, `item` para o getter e `setItem` para o setter, então um segundo indexador, ou qualquer membro que o twin guarde nesses nomes (um método, um campo, uma propriedade, um evento, o parâmetro de um construtor primário que um membro lê, e qualquer parâmetro de um componente) cai no mesmo membro, e a mensagem diz o que renomear. Uma implementação explícita do indexador de uma interface guarda `item` e `setItem`, que todo acesso pela interface alcança, e o indexador próprio do tipo ao lado dela ganha nomes próprios; o que um acesso por uma interface não consegue distinguir, duas implementações explícitas ou uma ao lado de um indexador ou de um padrão que responde a outra interface, é recusado. Os membros de instância de um record ou de uma struct que caem num mesmo nome também são recusados: o twin guarda o estado de cada instância como propriedades próprias e os seus métodos e propriedades calculadas no protótipo, então dois deles dividiriam um lugar (`struct S(int x) { public int X { get; } = x * 2; }` responderia `6|6` para `3|6`) ou o construtor escreveria um por cima do outro (`readonly struct Money(decimal amount) { public decimal Amount => amount; }` lançaria no `new`). Um membro que o corpo declara com o nome próprio de um parâmetro posicional é a propriedade desse parâmetro, e o parâmetro de um construtor primário lido só por um inicializador não fica em nenhuma instância (*Desde 0.2.0-preview.61*). Uma classe comum guarda do mesmo jeito o parâmetro do construtor primário que um membro lê, então um que cai no nome de outro membro é recusado: `class Greeter(string name) { public string Name => name.ToUpper(); }` responderia o parâmetro para `Name` (*Desde 0.2.0-preview.61*). Um CAMPO de instância de uma classe comum que difere de outro membro só pela caixa não é recusado: ele vai para um lugar próprio, `value$` ao lado de `Value`, toda leitura e escrita dele chega a esse lugar, e a propriedade, o método ou o evento fica com o nome (*Desde 0.2.0-preview.61*). Dois parâmetros de um construtor primário que caem num mesmo nome (`x` ao lado de `X`) são recusados numa classe, num record e numa struct igualmente: o construtor do twin os nomeia em camelCase, e uma função não aceita dois parâmetros de um mesmo nome (*Desde 0.2.0-preview.61*). Um método que OCULTA um membro herdado, com `new` ou com a mesma assinatura e sem `override`, não é um segundo método: o twin o guarda sob um nome próprio (`name$1`), e uma chamada ligada ao membro oculto continua chegando a ele, então ele não é recusado; um que oculta um membro e responde a uma interface é, já que uma chamada pela interface chega ao nome do membro oculto (*Desde 0.2.0-preview.61*). O mesmo vale para um método ao lado de uma implementação explícita de interface do seu nome, que guarda esse nome: um que também responde a outra interface é recusado, já que uma chamada por essa interface chegaria à explícita (*Desde 0.2.0-preview.61*). Uma implementação explícita que devolve o que o membro dono do seu nome responde (`string IBar.Run() => ((IFoo)this).Run();`, `string IFoo.Run() => Run();`, `int IVal.Value => Value;`, com os parâmetros repassados como chegaram, sobre `this` e sem passar por membro que um tipo derivado possa sobrescrever, e o valor devolvido como estava: um número alargado para `long`, uma struct encaixotada numa cópia, um `as` ou uma conversão para baixo, um `out` ou um `ref`, um array entregue a um parâmetro `params` e um corpo async não são repasse, e o stub de uma server action ou um membro mantido no servidor é onde um repasse termina) não é escrita: esse membro responde a toda chamada por cada interface, então um método a que ela repassa mantém o seu nome, e não é recusado por responder a outra interface. Toda outra é escrita sob o nome do seu membro, que uma chamada pela interface alcança seja qual for o tipo que a implementa, então o que mais o twin guardaria nesse nome ao longo da sua cadeia é recusado, onde o navegador ficaria com um deles em silêncio (`IFoo.Run()` e `IBar.Run()` responderiam ambos como o de `IBar`, e um que repassasse ao outro, escrito por último, chamaria a si mesmo até estourar a pilha): duas implementações explícitas de um nome (membros de duas interfaces, ou uma interface sobre dois argumentos de tipo, estáticas também), uma ao lado de uma propriedade, de um evento ou de um override do próprio tipo (um campo estático ao lado de uma estática explícita do seu nome vai para um lugar próprio, *Desde 0.2.0-preview.69*), uma no nome de um membro que uma base declarada no código-fonte guarda (o de um método abstrato incluído, que os seus overrides preenchem), a não ser que seja a implementação explícita da base do mesmo membro de interface, que o tipo reimplementa, e uma num nome que o runtime lê de todo objeto, `equals`, `getHashCode` ou `toString` (*Desde 0.2.0-preview.66*). Um `Equals` tipado, qualquer sobrecarga de `Equals` que não seja `Equals(object)`, também guarda um nome próprio (`equals$1`, numerado ao longo da cadeia de classes, implementações explícitas primeiro), então dois deles num tipo, ou um ao lado do da base, não são recusados, e cada chamada chega à sobrecarga a que se liga (*Desde 0.2.0-preview.64*). O twin de uma sequência tem uma iteração só e um `current` só, então um tipo que implementa `IEnumerable<T>`, ou `IEnumerator<T>`, sobre dois tipos é recusado, já que o LINQ, um spread e um `foreach` sobre cada um deles percorreriam uma sequência só, e também um `GetEnumerator()` não genérico ou um `Current` que o twin guarda como um só com o membro que mantém, quando responde de outro modo, o que o C# permite. Um que devolve o que esse membro responde (`IEnumerator IEnumerable.GetEnumerator() => GetEnumerator();`, `object IEnumerator.Current => Current;`) responde igual, e é guardado como um só (*Desde 0.2.0-preview.61*). TODO OUTRO PAR de membros de um tipo que cai numa mesma chave do twin, o mesmo nome rebaixado e o mesmo caráter estático, também é recusado, seja qual for o tipo de cada membro: um campo, uma constante, uma propriedade, um evento, um método, um operador, uma conversão, a propriedade, o indexador ou o método de um bloco de extensão, e o parâmetro de um construtor primário que o twin guarda, que num componente é todo parâmetro, lido ou não, porque o construtor dele escreve na instância cada um que recebe, a menos que só inicialize a propriedade automática ou o campo do seu nome, em qualquer caixa, sem nada a converter entre os dois (`PolicyHref { get; init; } = policyHref`), que o twin guarda como esse membro (*Desde 0.2.0-preview.66*). Deixado ao navegador, ele ficaria com um deles: um campo estático tomaria o lugar de um acessor ou de um método estático do seu nome quando a classe é definida (`static int next;` ao lado de `static int Next() => ++next;` faria `Next()` "not a function", por isso o campo sai do caminho, veja abaixo), um valor guardado em cada instância esconderia um acessor ou um método do seu nome (o `label` de um componente ao lado de `Label => label.ToUpper()` responderia `x`), e dois `operator +` de um tipo, que o twin nomeia só pelo símbolo, responderiam um pelo outro. O que o twin guarda como um membro só continua valendo: os dois acessores de uma propriedade, o campo de uma classe simples ao lado de um membro do seu nome, que vai para um lugar próprio (`name$`), o campo estático de qualquer tipo ao lado de um membro estático do seu nome, do seu tipo ou da sua cadeia, uma constante incluída, que vai para um lugar próprio do mesmo jeito (o idioma do campo de apoio, `private static int count;` ao lado de `public static int Count`, *Desde 0.2.0-preview.69*), e um método que guarda um nome próprio; uma autopropriedade estática é o membro que quem chama lê pelo nome, e continua recusada ao lado de um método estático do seu nome; o campo de um componente não se move, porque o servidor o hidrata pelo nome. Um membro num nome que o próprio twin guarda é recusado do mesmo jeito: o `constructor` de uma classe (o de um componente é da base dele no runtime, que a EQ2011 guarda) e o seu `prototype` estático, que o JavaScript dá a toda classe (um método `Constructor()` deixaria um módulo que não faz parse), o `with` de um record ou de uma struct, e `equals`, `getHashCode`, `toString` e `toJSON`, que o runtime e o JavaScript pedem a qualquer valor, um componente incluído, onde o .NET chama `Equals(object)`, `GetHashCode()` e `ToString()`, e nunca um `ToJSON`. Um override de `Equals(object)`, `GetHashCode()` ou `ToString()` é o membro que o .NET chama ali, e o twin o escreve no lugar do seu, então ele continua valendo, enquanto um override de um `Equals` tipado que uma base declara ocupa o nome próprio daquele e deixa o `equals` do twin no lugar; uma sobrecarga (`ToString(string)`, `GetHashCode(int)`) ou um `With(int)` é recusado. Também é recusado um default que a classe recebe de uma interface, ou um helper privado copiado com ele, em qualquer desses nomes, inclusive o `constructor` de um componente, porque a EQ2011 só lê o que um componente declara. Uma implementação explícita de interface fica de fora, como fica para as sobrecargas. Uma classe estática aninhada num tipo é um módulo próprio, verificado uma vez, como tal, e uma `[ServerOnly]`, que não é módulo, não é verificada. Ao longo da cadeia de classes cada par é julgado como os de um tipo só (*Desde 0.2.0-preview.69*): uma propriedade, um evento, um campo ou um método que uma classe derivada declara na chave que um membro de uma base declarada no código-fonte guarda, estáticos incluídos, quando um dos dois não é método, é recusado, com o arquivo e a linha da base (`Base.Size => 3` sob um `size()` derivado faria de `new Derived().Size` uma função, e o campo de um componente esconderia um getter derivado do seu nome); um override, um método que esconde um membro e guarda um nome próprio, e um campo que muda de lugar continuam valendo. Uma propriedade ou um evento de instância que esconde com `new` um membro do mesmo nome da base também é recusado, porque uma leitura pelo tipo base chegaria ao derivado, enquanto um estático que esconde um estático do mesmo nome da base continua valendo, cada um alcançado pela sua própria classe. Um EVENTO padrão recebe os dois nomes dos seus acessores, `$add$<e>` e `$remove$<e>`, então dois eventos padrão de um mesmo nome são recusados. | Dê a cada sobrecarga um nome próprio, e mantenha um indexador só (`Compare` e `CompareLines`); renomeie o membro de um record ou de uma struct que encontra outro (um campo privado `_amount`, o parâmetro de um construtor primário pelo que ele guarda), e o parâmetro do construtor primário de uma classe que encontra um membro, ou guarde-o num campo seu (`private readonly string _name = name;`). Implemente `IEnumerable<T>` sobre um tipo só e entregue outra sequência por um membro próprio (`public IEnumerable<string> Names => …`), e devolva de um `GetEnumerator()` não genérico ou de um `Current` o que o membro que o twin mantém devolve, por meio dele. Faça uma implementação explícita devolver o que o membro com que ela se encontra responde, onde os dois respondem igual (`string IBar.Run() => ((IFoo)this).Run();`), ou dê a um dos membros das interfaces um nome próprio. A árvore vinculada diz qual sobrecarga cada chamada liga, então esta é uma lacuna que o compilador pode fechar dando nomes distintos às sobrecargas, como já faz com os operadores definidos pelo usuário. Renomeie um de dois membros numa mesma chave (uma autopropriedade estática ao lado de um método estático do seu nome, o campo `_label` de um componente ao lado de `Label`, um membro derivado na chave da sua base), mantenha um `operator +` só e escreva o outro como um método de nome próprio, e dê um nome próprio a um membro num nome que o twin guarda (`Resized(int)` para o `With(int)` de um record, `Format(string)` para `ToString(string)`). |
| `EQ1008` | Uma classe depende de um membro padrão de uma interface compilada num assembly referenciado de fora do SDK. O JavaScript não tem interfaces, então o eqc escreve no twin de cada classe os padrões que ela herda: convertidos do código-fonte da interface quando a compilação o tem, e delegados à cópia do runtime para as interfaces do próprio SDK (`IAppTheme`, `ICodeLanguage`, `ICodeCompletionProvider`), as interfaces públicas dos assemblies que o runtime provê. A interface de qualquer outro assembly não tem nem um nem outro, seja qual for o namespace que ela declara, então o twin fica sem esse membro e uma chamada a ele no browser encontraria undefined. O mesmo vale para um padrão que usa um membro estático de uma interface, que não tem forma no JavaScript para guardá-lo. | Declare o membro na classe, ou mantenha a classe fora do código do cliente. |
| `EQ1009` | Um construtor de um record, de uma struct ou de uma classe comum que o twin não alcança (o de uma classe comum *Desde 0.2.0-preview.61*). Uma classe JavaScript tem um construtor só, então o twin toma um ramo por construtor C# pela quantidade de argumentos que chegaram, contando os parâmetros opcionais: cada construtor que faz o próprio trabalho (o primário, ou um explícito que não encadeia com `: this(…)`) liga os seus parâmetros, define os membros, chama o construtor da base e roda o seu corpo, e cada um que encadeia roda aquele em que encadeia depois de avaliar os argumentos do encadeamento. Um construtor que aceita uma quantidade de argumentos que outro também aceita não se distingue dele, e um que encadeia num construtor que encadeia por sua vez, ou um `: this()` para o construtor implícito de uma struct ao lado de construtores próprios, não chega ao trabalho por nada. O construtor de cópia de um record (`protected R(R original)`) não é um ramo: nenhum `new` o alcança (*Desde 0.2.0-preview.61*). Nem o construtor que só a serialização do .NET chama, `(SerializationInfo, StreamingContext)`, que o template de exceção do Visual Studio escreve ao lado de `(string, Exception)`: o browser não tem `SerializationInfo`, e uma classe de exceção da app é uma classe cujos construtores são verificados como os de qualquer classe (*Desde 0.2.0-preview.61*). Uma chamada dele que o browser faria, um `new`, ou o `: base(…)`, o `: this(…)` ou a cláusula de base de um construtor que o twin escreve, é recusada, já que sem um ramo para ele a chamada rodaria outro construtor de dois argumentos (`new Snap(info, context)` rodava `Snap(string, string)`); o do template chama o da base, não é um ramo, e não faz chamada nenhuma (*Desde 0.2.0-preview.61*). | Dê ao construtor uma quantidade de argumentos só sua, ou encadeie-o num que faz o próprio trabalho. Uma factory estática (`static Coded FromText(string text) => new(text.Length)`) diz o mesmo sem um segundo construtor. Construa um objeto cujo construtor de serialização uma chamada alcança por outro dos seus construtores. |

## EQ2001–EQ2020 — o construto não atravessa

Não é lacuna: não há equivalente no browser, ou a tradução teria de ser um palpite. Estes não
encolhem com trabalho no compilador — são o formato do alvo.

| Código | Significado | O que fazer |
|---|---|---|
| `EQ2001` | Um construto C# sem equivalente em runtime no browser (intrínsecos de typed reference: `__makeref`, `__reftype`, `__refvalue`, ponteiros). | Reestruture sem ele. |
| `EQ2002` | `goto`. | Reestruture com laços e condicionais, ou um `break`/`continue` rotulado (esses TRADUZEM). |
| `EQ2003` | `new T()` sobre parâmetro de tipo — argumentos genéricos são apagados em runtime no JavaScript, então o tipo concreto é desconhecido. | Passe uma fábrica (`Func<T>`) ou o valor já construído. |
| `EQ2004` | Um membro sem tradução para JavaScript: um método de extensão cuja classe declarante não faz parte desta compilação, ou uma chamada que o transpilador não mapeia (`Stopwatch.StartNew`, Roslyn…) dentro de uma classe que ele espelha, escrita qualificada ou alcançada pelo nome simples por um `using static` (`WriteLine` sob `using static System.Console`, *desde 0.2.0-preview.60*). Também uma propriedade ou um campo de um tipo .NET que nenhum valor no navegador carrega, reportado uma vez na cabeça de uma cadeia (`CultureInfo.CurrentCulture` em `CultureInfo.CurrentCulture.NumberFormat.NumberDecimalSeparator`, `Environment.NewLine`, `TimeZoneInfo.Local`, `typeof(T).Name`, o `Capacity` de uma lista), que sairia como um nome que nada define e leria undefined ou lançaria no navegador (*desde 0.2.0-preview.64*). Também um valor `System.Range` guardado em vez de usado como índice, ou passado a um indexador que recebe o próprio `Range` (`this[Range r]`, *desde 0.2.0-preview.61*). Um grupo de métodos de um membro que nenhum gêmeo carrega é o delegate que a sua chamada é, então um grupo cuja chamada não tem tradução falha com a mensagem da própria chamada, no grupo (`Func<string, string, IFormatProvider, TimeSpan> read = TimeSpan.ParseExact`), e também um grupo cujo método devolve um valor por um parâmetro `out` ou `ref`, e um delegate com tais parâmetros construído a partir de outro. Também um membro de uma data, uma hora, um instante ou um intervalo que o seu gêmeo não carrega (`TimeSpan.TryFormat`, `DateTime.ToBinary`); um static de um tipo de PACOTE, de um assembly cujo fonte o build não tem, lido, chamado ou alcançado por `using static`, e uma construção de um, nomeados com o assembly (`Status.Label`, `new Gauge("a")`), enquanto um valor dele que o servidor envia continua lendo os seus membros e uma constante e o membro de um enum são os seus valores; uma construção de um tipo .NET que nenhuma estratégia constrói (`new Random()`, `new Stopwatch()`); e uma interpolação feita `FormattableString` ou `IFormattable` fora de `FormattableString.Invariant`, `FormattableString.CurrentCulture` e `string.Create(provider, …)` (*desde 0.2.0-preview.64*). Também `GetType()` fora de uma comparação de tipos em tempo de execução, e `MemberwiseClone()`, chamados ou tomados como method group, uma cadeia lida a partir de um deles (`x.GetType().Name`) acusada uma vez, na raiz (*desde 0.2.0-preview.64*). Também uma comparação de tipos em tempo de execução que o browser não sabe distinguir, um receptor guardado como número, string ou array, ou através de `object` ou de uma interface (`o.GetType() == typeof(int)`), enquanto a de exceções e de classes e structs cujos valores o browser constrói é traduzida; e um guarda de argumento sobre um tipo que o browser não guarda como número ou não sabe ordenar como o .NET (`ThrowIfNegative` de um `nint`, `ThrowIfGreaterThan` de um `Guid`) (*desde 0.2.0-preview.68*). Um membro de uma API que só um servidor tem (arquivos, rede, threads do sistema) nunca é este código: é da fronteira do cliente (`EQ2102`–`EQ2107`, `EQ2112`), dito uma vez na chamada. Também um teste de tipo ou `as` de um tipo de pacote, que nenhum twin pode responder. | Use um membro de instância ou traga o fonte declarante; adicione uma estratégia; para o nome de um tipo, escreva `nameof(T)`, e leia os dados de uma cultura ou da máquina numa `[ServerAction]` que entregue a resposta ao navegador; para um intervalo, indexe com ele diretamente (`text[a..b]`), ou dê ao tipo um `Length` (ou um `Count`) e um `Slice(int start, int length)`, que um intervalo chama; construa o tipo de um pacote e leia os seus statics num `[ServerAction]`, ou referencie o projeto onde ele é escrito, cujos tipos o build compila; chame um método com um `out` onde o seu valor é preciso; mova a chamada para trás de um `[ServerAction]`; ou, quando a classe inteira só roda no servidor, marque a CLASSE com `[ServerOnly]` e nenhum módulo é emitido para ela (0.2.0-preview.46). |
| `EQ2005` | Um iterador infinito. Iteradores são MATERIALIZADOS num array, então o laço rodaria para sempre em vez de render preguiçosamente. | Dê um fim ao laço (um limite, um `yield break`), ou consuma o que precisa dentro do método. |
| `EQ2006` | O membro não vincula no modelo semântico, então qualquer tradução seria palpite. | Ou o código não compila, ou faltam referências / fontes gerados ao eqc. Nunca é adivinhado — veja [Compilador](Compiler-pt-BR). |
| `EQ2007` | Um comparador que muda o que uma coleção considera igual ou em ordem: um argumento `with(…)` de collection expression além da dica de capacidade, ou um comparador passado ao construtor de uma coleção (`new Dictionary<string, T>(StringComparer.OrdinalIgnoreCase)`) ou a um operador LINQ que acha as suas chaves ou os seus elementos por ele (`ToHashSet`, e `ToDictionary`, `ToLookup`, `GroupBy` e `Distinct` *desde 0.2.0-preview.61*). Uma lista, um set ou um dicionário acha um elemento pela igualdade padrão do seu tipo e não aceita outra: os comparadores padrão e o `StringComparer.Ordinal` passam. Uma ordenação ou uma busca binária aceita o comparador padrão do tipo, um `Comparison<T>`, os seis do `StringComparer`, `Comparer<T>.Create` e um comparador que você escreve, e recusa só um que nenhum twin carrega (um `StringComparer` feito para uma cultura, um comparador que uma biblioteca compilou). | Remova o comparador, ou normalize as chaves você mesmo (em minúsculas na entrada e em cada busca). Para uma ordenação, passe um `Comparison<T>`. |
| `EQ2008` | Query syntax com `join`, `let`, um segundo `from` ou `into` — a tradução em C# passa por identificadores transparentes gerados pelo compilador. Também as formas cercadas de inicializador, uma propriedade ou um indexador de extensão cujo getter escreve no seu receptor `ref`, `this` entregue a um construtor por `ref`, e um override que dá a um parâmetro `out` ou `ref` o nome que a base dá a outro. | Reescreva a consulta em method syntax, onde todo operador é suportado, faça da propriedade um método, dê aos parâmetros do override os nomes da base, e entregue ao construtor uma variável local, atribuída a `this` depois. |
| `EQ2009` | Um componente declarado mais de uma vez num arquivo (declarações parciais). O eqc emite um módulo por declaração e não sabe fundi-las. | Junte os membros numa declaração só. |
| `EQ2010` | Um símbolo que o framework mantém no HOST — um tipo ou um único membro marcado `[ServerOnly]` — nomeado a partir de código do cliente. O runtime não traz gêmeo, portanto a referência compilaria, seria emitida e falharia na hidratação com "does not provide an export named", enquanto o SSR continuaria a responder 200. Um método de extensão chamado sobre um valor que atravessa também nomeia a casa dele: `curve.Ease(t)` é `CurveEvaluator.Ease(curve, t)`, e falharia na chamada. Um tipo declarado dentro de um que nunca atravessa (uma classe `[ServerOnly]` ou um atributo) também não tem gêmeo, como o dono não tem, enquanto um declarado dentro de uma classe de exceção da app atravessa como essa classe, então código do cliente que o alcança é recusado da mesma forma, seja como for que o alcance: pelo nome, por um alias, por `using static`, por um operador ou uma conversão que o seu valor traz, ou por um zero. Um módulo que importaria o seu gêmeo o reporta na declaração que guarda a referência (*Desde 0.2.0-preview.61*). Um membro marcado `[ServerOnly]` é recusado onde quer que código do cliente o nomeie, inclusive o código do próprio tipo: um componente deixa um método assim fora do gêmeo, e o `Build` dele chamando-o seria uma chamada a um membro que o gêmeo não tem (*Desde 0.2.0-preview.62*). Uma classe, uma classe estática e um record também o deixam fora dos seus. Um acessor `add` ou `remove` de um evento marcado `[ServerOnly]`, fica fora de todo gêmeo da mesma forma, e um `+=` ou `-=` em código do cliente que o chama é recusado (*Desde 0.2.0-preview.69*), e também uma assinatura por uma interface que o evento implementa ou por um evento virtual que ele sobrescreve, quando o seu acessor é apenas de servidor. Uma chamada ou um grupo de métodos que alcança um método assim através do seu contrato, o membro de interface que ele implementa ou o método que ele sobrescreve, também é recusado, nomeando o método, sempre que o seu receptor pode ser o tipo que o mantém: o contrato não carrega atributo, então `((IShape)new Circle()).Area()` compilaria e lançaria um TypeError no navegador, e uma chamada através de uma base executaria o método da base onde o .NET executa o do servidor. Uma chamada ligada a um método que não é `[ServerOnly]`, uma chamada através de `base`, uma chamada feita sobre um tipo que não pode conter o método, e um contrato que nenhum código do cliente chama (uma interface de servidor que uma página cumpre no servidor) compilam, na app e nos projetos que ela referencia. O receptor de uma interface variante também pode contê-lo: `ISource<object>` contém um `StringSource : ISource<string>`, e `ISink<string>` um `ObjectSink : ISink<object>`, enquanto `ISource<int>` não contém nenhum dos dois. Um membro `[ServerOnly]` é recusado como grupo de métodos sem qualificação, como já o era através de `this.`, e também o de um bloco de extensão, que nenhum gêmeo contém. Um operador ou uma conversão `[ServerOnly]` é recusado onde quer que código do cliente o aplique: uma conversão, implícita ou escrita como cast, uma atribuição composta, uma igualdade de tuplas, o elemento de um foreach e a parte de uma desconstrução, onde `Amount a = 7` compilaria e chamaria `Amount.fromInt(7)`. Também é recusado um método `[ServerOnly]` que o C# chama pelo código sem nomeá-lo: `Deconstruct` numa desconstrução, `Dispose` num `using`, e `GetEnumerator`, ou o `MoveNext`, o `Current` ou o `Dispose` do enumerador que ele devolve, onde quer que uma sequência seja lida, um `foreach`, um spread `[.. xs]` ou um operador LINQ. Um membro de instância de um tipo para o qual o build não escreve módulo é recusado onde código do cliente o lê de um valor, cuja posição não nomeia tipo, a menos que a expressão do valor já contenha uma recusa: `ledger.Describe()` sobre um parâmetro seria escrito como `ledger.describe()`. Um tipo da app, ou de um projeto que ela referencia, para o qual o build não escreve módulo é recusado onde quer que código do cliente escreva o seu nome, tanto um de primeiro nível quanto um aninhado: um marcado `[ServerOnly]`, um sobre uma base `[ServerOnly]`, uma classe de atributo, e o zero de uma struct `[ServerOnly]`. Uma chamada, uma leitura, `using static`, um grupo de métodos, uma construção, um operador, uma extensão, um teste de tipo, a anotação de uma variável local ou de um membro, e a resposta ou o parâmetro de uma Server Action, cada um o nomeia. Uma posição que o módulo escreve como nada é livre: o campo ou o parâmetro de um componente (anotado `any`), um cast, um `nameof`, o zero de um tipo de referência, o argumento de tipo de uma lista de bases, que nenhum gêmeo escreve, o tipo da chave ou do valor de um dicionário (anotado `any` junto com o dicionário), e uma string literal que contém o nome. Código que nunca atravessa o nomeia livremente: o corpo de um `[ServerAction]`, um membro `[ServerOnly]`, outra classe `[ServerOnly]`. Um componente atravessa como quer que esteja marcado. Também um override `[ServerOnly]` de `ToString`, `Equals(object)` ou `GetHashCode` num tipo que cruza, relatado onde é declarado: o runtime chama esses membros por conta própria para texto e igualdade, e nenhum twin o guarda. | Chame-o de código de servidor: um `[ServerAction]`, uma classe `[ServerOnly]` ou um realizador. Nunca do `Build` de um componente. Uma chamada através de um contrato também se faz de código de servidor, ou se tira o `[ServerOnly]` do método para que ele atravesse. Ao contrário do `EQ2004`, isto é uma DECISÃO e não uma lacuna — acrescentar uma estratégia não é a resposta. |
| `EQ2011` | Um membro que tomaria um nome que o componente do runtime já usa. O C# mantém separados um parâmetro de construtor primário, um campo e uma propriedade, e os escreve diferente do camelCase do runtime; o JavaScript dobra tudo isso em `this.<nome>`, então a atribuição substitui o membro do runtime e a página falha só no browser. A lista é lida do runtime vivo, nunca digitada. | Renomeie o membro. Um `override` é isento — o `Build` de um componente existe para substituir o `build` do runtime, e substituir membro de base é para isso que serve — mas um método comum não é: `public void Mount() { }` não sobrescreve nada e mesmo assim emite `mount()` por cima do do runtime, então o componente nunca monta. |
| `EQ2012` | Um `[ServerAction]` num componente ABSTRATO. O servidor registra uma ação sob o nome do componente CONCRETO que a carrega — ele pula os tipos abstratos e percorre os métodos herdados — então serve `Tile/Load` enquanto um stub emitido na base invocaria `CardBase/Load`. Nada serve esse id e a página recebe "action not found", em silêncio dos dois lados. | Declare a ação no componente concreto. Um alias não resolve: o descritor carrega o TIPO do componente em que invocar, então duas filhas herdando uma ação dão duas respostas ao id da base — quem é dono de uma ação herdada é uma decisão, não um remendo. |
| `EQ2013` | Um tipo do vocabulário cuja metade no browser revive os valores de um argumento de tipo (`ServerTopic<T>`) é construído onde esse argumento é, ou contém, um parâmetro de tipo, como em `static ServerTopic<T> Topic<T>(string name) => new(name)`. O JavaScript apaga o tipo ali, então o tópico não levaria spec e todo payload chegaria aos assinantes sem ser revivido: um decimal ou um long como o texto que o fio escreve, um record sem os seus membros. | Construa o tópico onde o tipo do payload é concreto, como um membro estático do tipo que declara os tópicos do app: `static ServerTopic<RoomEvent> Room(string id) => new($"room:{id}")`. Veja [Eventos do servidor](ServerEvents-pt-BR). |
| `EQ2014` | Um tipo de exceção é construído ou testado onde um argumento de tipo que ele carrega, o seu ou o de um tipo em que está aninhado, é, ou contém, um parâmetro de tipo, como em `static Exception Of<T>() => new Failed<T>()`, `catch (Failed<T>)`, ou `new Missing()` dentro da classe genérica que a declara. Uma exceção carrega os tipos que é, que um `catch` tipado, um `is` e o seu nome leem, e o JavaScript apaga um parâmetro de tipo, então a exceção carregaria, ou o teste compararia, o próprio `T`: `catch (Failed<int>)` não pegaria o que `Of<int>()` lança (*Desde 0.2.0-preview.61*). | Construa e teste uma exceção onde os seus argumentos de tipo são tipos concretos, e declare uma classe de exceção fora de um tipo genérico. |
| `EQ2015` | Um teste de tipo contra uma interface que o browser não sabe responder, como em `x is IComparable`, `x as IEnumerable<int>` ou um padrão de tipo sobre uma. O JavaScript não tem interfaces, então uma classe que o compilador escreve declara as que um teste pode perguntar, e o teste as lê: uma interface do próprio app ou de um projeto que ele referencia, uma de um assembly que o runtime carrega transpilado inteiro, e `IDisposable`. Uma interface com argumentos de tipo é recusada, já que o JavaScript os apaga, e também uma que uma string, um número ou um array implementa, ou uma do vocabulário visual, cujas classes o runtime escreve à mão. | Teste a classe que o valor é, ou declare uma interface do próprio app que a classe implementa e teste essa. |
| `EQ2016` | Um teste de tipo contra um parâmetro de tipo, como em `x is T`, `x as T`, um padrão de tipo `T t` num `switch` ou um `catch (T e)`. O browser não carrega argumentos de tipo em tempo de execução: um valor só é marcado com eles como texto, e "é um `T`" aceita uma subclasse, que nenhum texto responde, então nada diz o que `T` é. | Passe o teste como argumento (um `Func<object, bool>`, ou o `Type` a comparar), ou teste por uma classe que o valor é. |
| `EQ2017` | Um `[ServerAction(TimeoutSeconds = …)]` que a chamada não poderia cumprir: abaixo de 0, acima de 600, ou não uma constante que o build consiga ler. O browser espera esse tempo e depois abandona a chamada (sem valor, ou 0, são 30 segundos); um valor negativo desistiria de imediato, e uma hora manteria um pedido aberto muito depois de um proxy à frente do app o ter cortado (*desde 0.2.0-preview.73*). | Indique de 1 a 600 segundos, ou 0 para o padrão. Um trabalho sem limite volta de imediato e manda o seu resultado por um [`ServerTopic<T>`](ServerEvents-pt-BR). |
| `EQ2018` | Um membro estático de uma classe estática genérica alcançado por um argumento de tipo conhecido só em tempo de execução: `Cache<U>.Keep(u)` dentro de um método genérico, ou `Cache<T>` a partir de um tipo declarado dentro dela. O C# guarda um conjunto de estáticos por tipo fechado, e o browser também guarda um por tipo fechado, criado no primeiro uso; dentro da classe, os próprios membros alcançam o próprio tipo fechado, e um tipo fechado que o código nomeia (`Cache<int>`) é o dele. O browser não carrega argumentos de tipo em tempo de execução, então nada diz qual tipo fechado `Cache<U>` é (*desde 0.2.0-preview.73*). | Alcance a classe por um tipo fechado, ou passe o que os estáticos dela guardam (o valor, ou um `Func<T>` que o lê), a partir de um código em que o argumento de tipo é conhecido. |
| `EQ2019` | Uma marca de servidor em um acessor. O C# aceita `[ServerAction]` e `[ServerOnly]`, atributos de método, em qualquer acessor, e nenhuma das duas significa ali o que significa em um método. `[ServerAction]` em qualquer acessor (um getter, um setter, o de um indexador ou o `add`/`remove` de um evento) é recusada: o servidor não registra acessor algum como ação e nenhum stub do cliente consegue chamar um. `[ServerOnly]` em um getter ou setter de propriedade ou de indexador também é recusada, pois atravessaria com o código do servidor em vez de manter leituras e escritas do cliente de fora. As mesmas marcas são recusadas em um acessor de propriedade, indexador ou evento padrão de uma interface, e `[method: ServerAction]` em um evento de campo. `[ServerOnly]` no `add` ou `remove` de um evento mantém o acessor no servidor e vale. | Mova o código para um método `[ServerAction]` e chame-o, ou para um método `[ServerOnly]` chamado do código do servidor, ou tire a marca. |
| `EQ2020` | Uma leitura de um valor próprio do tema, `context.Theme.Value<T>()` ou `theme.Values.Get<T>()`, que o navegador não poderia responder (#2464). O eqc baixa a leitura com o nome completo do record, que encontra o record que o servidor escreveu na página, e com o seu gêmeo, que o revive; por isso recusa um argumento de tipo que o JavaScript apaga (um parâmetro de tipo, como em `static T Read<T>(IAppTheme theme) => theme.Value<T>()`, ou um record genérico), um record com um membro sem forma no fio, que a mensagem nomeia (um delegate, um nó, um serviço, um `object`, uma interface: a regra que o EQ3108 lê, perguntada de novo aqui para um record de um projeto que o app referencia, que o analisador do app nunca viu), e um record de que o navegador não tem gêmeo, declarado num pacote que não carrega fontes, cujo assembly a mensagem nomeia. Um grupo de métodos de uma leitura é o delegate que a sua chamada é, e é recusado onde o grupo é escrito (`Func<Inks> read = context.Theme.Value<Inks>`). Cada um compilaria, renderizaria no servidor e falharia no navegador, ou nunca chegaria a ele. | Leia o record onde o seu tipo é escrito e declare-o como um record de dados no app, num projeto que ele referencia ou num pacote que carrega as suas fontes (um pacote de C# escrito uma vez, como o `eQuantic.UI.Material`): tokens, estilos de texto, famílias, distâncias, insets, sombras, movimento, números, flags, strings, enums, e listas e records deles. |

## EQ2100–EQ2101 — templates resx

O contrato de localização, conferido na máquina de build em vez de quando um visitante chega.

| Código | Significado | O que fazer |
|---|---|---|
| `EQ2100` | Sobre **esta chamada**: o template precisa ser um composite format válido cujos especificadores estejam dentro do subconjunto suportado, e a chamada precisa passar todos os buracos declarados. | Corrija a contagem de argumentos, ou tire o especificador fora do subconjunto (alinhamento como `{0,10}` está fora do v1). |
| `EQ2101` | Sobre as **traduções**: o resx de cada cultura é conferido contra o neutro, que é o contrato de aridade. | Corrija o template da cultura — um `{n}` a mais ou a menos quebra a build, não a página. |

## EQ2102–EQ2107, EQ2112, EQ2114 — a fronteira cliente/servidor

Código do cliente buscou uma API que só existe num servidor, ou um valor que só o servidor tem. A ponte
é `[ServerAction]`.

Código do cliente é o que atravessa para o browser, e o build lê isso e nada mais: cada membro de um
componente que o seu módulo guarda, tanto de um componente sem estado quanto de um com estado, e cada
classe, record e classe estática que o módulo de uma página alcança. O corpo de um `[ServerAction]`, um
membro `[ServerOnly]` e uma classe `[ServerOnly]` nunca atravessam, então podem usar todas estas APIs. A
API é dita onde o código a escreve, uma vez por lugar: uma chamada, uma leitura, uma construção, um grupo
de métodos, uma extensão. Quem decide é o namespace, nunca um prefixo do nome de um tipo, e uma exceção
destes namespaces é um valor que o browser constrói e testa pelo nome, então uma página pode lançar e
capturar uma `IOException`.

| Código | Significado |
|---|---|
| `EQ2102` | Acesso direto a banco (`Microsoft.EntityFrameworkCore`, `System.Data`). |
| `EQ2103` | Rede (`System.Net.Http`, `System.Net.Sockets`). |
| `EQ2104` | Threading e locking do SO (`Thread`, `Monitor`, `Mutex`, `Semaphore` — não `Task`). |
| `EQ2105` | Criação de processos (`System.Diagnostics.Process`). |
| `EQ2106` | Interop nativo / P-Invoke (`System.Runtime.InteropServices`). |
| `EQ2107` | Geração de IL em runtime (`System.Reflection.Emit`). |
| `EQ2112` | Acesso ao sistema de arquivos (`System.IO`). |
| `EQ2114` | Uma página usa um valor que o container do servidor lhe deu (um parâmetro de construtor de tipo classe, ou um membro onde a página o guarda) de um jeito que o build não consegue seguir: um método chamado nele, o valor passado onde o build não tem o fonte, convertido em texto, comparado, enumerado, guardado numa coleção, lido através de um membro que um tipo do .NET declara num valor que não atravessa inteiro (o `Count` de uma lista ou de um conjunto de objetos, o `Value` de um par), lido através de um tipo cujo membro com esse nome o tipo do próprio valor esconde (`new`), ou lido enquanto a página é construída. Um valor assim atravessa para o browser só como o que o browser lê dele, então um uso que o build não enxerga desenharia outra coisa lá. Reportado pelo source generator, então aparece no editor. Decida no servidor, no `PrefetchAsync` ou num membro `[ServerOnly]`, e guarde o resultado num campo; ou chame uma `[ServerAction]` quando o estado do browser é uma entrada. |

O `EQ2114` chegou na 0.2.0-preview.60. Um serviço que o container entrega a uma página não atravessa
inteiro (veja [Integração com o servidor](ServerIntegration-pt-BR)).

O `EQ2112` fica separado da família de propósito: o `EQ2101` pertence à checagem de resx acima. Não é
um deslize de numeração para arrumar de volta.

## EQ2108–EQ2111, EQ2113 — um significado por alvo, ou nenhum

O construto traduz, mas seria LIDO de forma diferente no servidor e no browser. Em vez de escolher
por você, o eqc pergunta.

| Código | Significado | O que fazer |
|---|---|---|
| `EQ2108` | Um `CultureInfo` que o browser não consegue seguir: a formatação atravessa `InvariantCulture` e `CurrentCulture`, e a leitura de um número (`Parse`/`TryParse` de qualquer tipo numérico, `Convert.ToInt32` e seus irmãos de uma string, `Convert.ToDecimal` de uma string ou de um valor que pode conter uma, como um `object`) `InvariantCulture`, `CurrentCulture` e um null, porque o browser lê a cultura da página e a invariante. `Convert.ToBoolean` nunca consulta o seu provider, mas o C# o avalia, então ele atravessa `InvariantCulture`, `CurrentCulture` e um null, que são leituras sem efeito, e qualquer outro provider que a app escreva, enquanto outro `CultureInfo` (`GetCultureInfo(name)`, `new CultureInfo(name)`), que pode lançar exceção, não tem twin para avaliá-lo. A cultura é a propriedade a que o provider se liga, seja qual for a grafia: um membro de outro tipo que também se chame `InvariantCulture` é recusado, porque pode retornar qualquer cultura. | Formate com especificador explícito (`ToString("N2")` segue a cultura da app nos dois alvos), ou converta e leia com a cultura invariante. |
| `EQ2111` | `GetService` sem argumento de tipo para atravessar — o registro é chaveado pelo NOME da interface, e aqui não há nada para chavear. | Chame a sobrecarga genérica. |
| `EQ2113` | O `ConfigureAwait` é descartado — só existe um contexto onde retomar — e descartá-lo jogaria fora um argumento NÃO-CONSTANTE sem avaliá-lo. | Passe uma constante, ou avalie a expressão numa variável local antes. |

O `EQ2110` não é emitido: um número lido de texto sem cultura é lido na cultura da página no browser,
como o .NET lê a atual (*Desde 0.2.0-preview.66*).

## EQ2115 — a Content-Security-Policy

| Código | Significado | O que fazer |
|---|---|---|
| `EQ2115` | Um handler inline do escape hatch num app que ligou a Content-Security-Policy: `HtmlElement.OnClientClick` ou `OnLoad`, ou uma chave de `DynamicElement.CustomAttributes` que começa com `on`. Eles escrevem JavaScript como texto num `onclick` ou num `onload`, e uma política estrita recusa todo handler inline no browser, onde quer que o markup tenha sido escrito. Lido em todo fonte do build, inclusive os projetos que o app referencia. | Trate o evento em C#: um `OnClick`, ou uma entrada de `CustomEvents`, que o runtime anexa como listener. |

## EQ2116 — um serviço do próprio app no browser

Um componente que recebe um serviço do próprio app pelo construtor o recebe no browser a partir do registro do app em `Program.cs`, construído como o container o constrói. O build recusa os casos em que o browser não teria o que resolver, em vez de a página falhar na hidratação.

| Código | Significado | O que fazer |
|---|---|---|
| `EQ2116` | Um serviço que o browser resolve não pode ser construído lá: um componente precisa de um serviço do app que `Program.cs` não registra (`AddSingleton`, `AddScoped`, `AddTransient` ou as formas `TryAdd`), ou registra só como algo que o servidor roda (uma factory, uma instância), ou registra mais de uma vez; ou a sua implementação não tem construtor público, recebe um parâmetro que nenhum container fornece, tem dois construtores públicos com o máximo de parâmetros, entre os quais o container não sabe escolher, ou depende de si mesma pelos próprios registros; ou o app declara duas interfaces com o mesmo nome, que o container do browser, indexado pelo nome, não distingue. Lido nos fontes do app e nos projetos que ele referencia. | Registre a própria classe, `builder.Services.AddSingleton<IService, Service>()`, uma vez; dê um default a um parâmetro do construtor que não é serviço; ou declare o parâmetro do componente como `IService?` quando ele funciona sem o serviço. |

## EQ3001–EQ3007 — o gerador de app Photon

| Código | Significado |
|---|---|
| `EQ3001` | Uma app Photon sem programa. |
| `EQ3002` | Uma app Photon com mais de um programa. |
| `EQ3003` | A razão de uma capacidade precisa ser constante. |
| `EQ3004` | A chave de um entitlement precisa ser constante — ela é assinada no app em tempo de build, então uma chave construída em runtime nunca chega à assinatura. |
| `EQ3005` | Um fato do bundle precisa ser constante — o Info.plist é escrito em tempo de build, então um argumento construído em runtime nunca chega ao manifesto do app. Qualquer argumento conta, e seja o que for que o método receba: uma string, um bool, um `AppCategory`. |
| `EQ3006` | Um app Photon escreve o próprio entry point. O SDK gera um a partir do `CreateApp`, então um app que manteve o `Main` dele (ou as instruções de nível superior) tem dois — o que o compilador reporta como `CS0017` contra um arquivo gerado que o app nunca viu. Apague o do app: o que ele fazia primeiro pertence ao `CreateApp`, que é a única metade que o Android roda. |
| `EQ3007` | Um esquema que um app de telefone abre precisa ser uma constante. Um telefone responde `CanOpen` só para os esquemas que o manifesto dele lista (`LSApplicationQueriesSchemes` no iOS, `queries` no Android), e o manifesto é escrito em tempo de build, então um esquema passado a `builder.Workspace.Opens(…)` ou a `OpenUrlPolicy.Allowing(…)` construído em runtime abriria os links dele e ainda ouviria que nada os abre. Reportado só onde um manifesto é escrito: um app de desktop lê a linha só em runtime. |

## EQ3101–EQ3108 — os source generators e seus analisadores

A superfície de factories gerada e os modelos de formulário, e o que os analisadores dos generators
leem em todo build e no editor, enquanto se digita. EQ3106 e EQ3107 vêm dos dois SDKs: um app Photon
os encontra como um app web.

| Código | Significado |
|---|---|
| `EQ3101` | Um componente elege mais de um construtor de factory (`[UiFactory]`). |
| `EQ3102` | Dois componentes dividem o mesmo nome. |
| `EQ3103` | Uma propriedade de form model tem tipo que nenhuma caixa de texto comporta. |
| `EQ3104` | Um atributo de validação sem regra em que virar. |
| `EQ3105` | Um `[Compare]` nomeia uma propriedade que este formulário não tem. |
| `EQ3106` | Uma constante passada a um parâmetro fora dos valores que ele aceita, como o parâmetro os declara com o `[AllowedValues]` do próprio .NET: um `Icon` de 22 dp, cujo tamanho é um de 16, 20, 24 e 32 (`IconSize`). O nó a recusa quando é construído, no servidor e no navegador, então sem essa checagem a página quebraria onde nada no build olha. Um parâmetro da própria app marcado com `[AllowedValues]` é lido do mesmo jeito. Um valor só conhecido quando o código roda fica com a verificação do próprio parâmetro. |
| `EQ3107` | *(aviso)* Um acessor de resx lido uma vez só, num static: `static readonly string Title = Strings.Title;`, o inicializador de uma propriedade static ou um construtor static. O acessor responde na cultura do momento em que é lido, e um static é inicializado por quem chega primeiro: no servidor, toda requisição seguinte recebe o texto daquela, e no navegador uma troca de idioma o deixa para trás. Leia-o onde ele aparece, num getter (`static string Title => Strings.Title;`) ou num método. |
| `EQ3108` | Um valor de tema sem forma no fio: um tipo entregue a `ThemeValues.Of`, posto sobre um tema com `ThemeValues.With` ou `theme.With(values: …)`, ou lido com `Value<T>()` ou `Get<T>()`, que tem um membro público que o servidor não pode escrever na página e o navegador não pode reviver: um delegate, um nó, um componente ou um serviço (uma classe que não é record), um `object`, uma interface, um tipo abstrato ou um tipo da plataforma como `DateTime`. Ou o próprio tipo é um desses, ou um tipo de valor. A mensagem nomeia o membro pelo seu caminho a partir do record (`Nested.Pick`). O servidor escreve na página todo record que um tema carrega, então um record assim falhava onde a página era servida, depois de um build que nada dizia (#2464). Reportado nos dois SDKs: o Photon nunca escreve um tema num fio, e um record escrito para um alvo funciona no outro. Um record entregue como `object` é um que só a execução conhece, e fica para a verificação do próprio servidor. Declare o record como dado: tokens, estilos de texto, famílias, distâncias, insets, sombras, movimento, números, flags, strings, enums, e listas e records deles. |

## EQ4xxx — o build do SDK

Levantados pelos próprios targets MSBuild do SDK, antes ou depois de o compilador rodar.

| Código | Significado | O que fazer |
|---|---|---|
| `EQ4001` | A ferramenta de ícones do eQuantic — `eqicon`, que escreve os ícones do app, os catálogos de vetores e de fontes, o manifesto de capacidades e o bundle do macOS — está faltando onde o SDK a procura. Num build a partir da árvore de código do repositório, `eQuantic.UI.Native.Build` não foi construído antes deste projeto: um grafo de build quebrado. A partir de um pacote, o pacote saiu sem `tools/net10.0/eqicon.dll`. | Nenhum dos dois se resolve construindo duas vezes. A partir do código, a ferramenta é um `ProjectReference` de todo projeto de app, então olhe os erros acima deste — o build da própria ferramenta falhou — ou quem removeu a aresta. A partir de um pacote, apague as pastas `equantic.*` do cache do NuGet (`dotnet nuget locals global-packages --list` diz onde ele está), restaure de novo e reporte a versão do pacote se persistir. |
| `EQ4002` | O compilador do eQuantic — `eqc`, que transforma os componentes do app em JavaScript — está faltando onde o SDK o procura: num build a partir da árvore de código do repositório, `eQuantic.Build` não foi construído antes deste projeto; a partir de um pacote, o pacote saiu sem `tools/net10.0/eqc.dll`; ou um `EqcCliPath` explícito nomeia um arquivo que não existe. | Como o EQ4001: não se resolve construindo duas vezes. A partir do código, leia os erros acima deste ou restaure o `ProjectReference`; a partir de um pacote, limpe o cache do eQuantic e restaure; com um `EqcCliPath` explícito, corrija o caminho. |
| `EQ4003` | *(aviso)* O app será assinado com uma exceção do hardened runtime (`com.apple.security.cs.*` — a família que relaxa uma proteção que o hardened runtime impõe) enquanto o build não é hardened. A chave chega à assinatura e o sistema nunca a consulta. O SDK assina com `--options runtime` apenas quando `EqHardenedRuntime` é `true`, então qualquer outro valor não vazio é um build sem hardening — `false`, `off` e o erro de digitação `ture` igualmente — e a mensagem cita de volta o que foi escrito. Um valor VAZIO é um build de desenvolvimento comum e nunca é reportado. | Defina `EqHardenedRuntime=true`, ou remova a declaração. Não `EqSigningIdentity`: essa liga o hardening apenas onde a propriedade está vazia, então não responde a isto. Note o que isto NÃO significa: as permissões do App Sandbox (`com.apple.security.network.*`, `…files.*`, `…device.*`) respondem a `PhotonEntitlements.AppSandbox`, não ao hardened runtime, e um build de desenvolvimento ad-hoc as honra — por isso nunca são reportadas aqui. |
| `EQ4004` | Um programa que o build iniciou terminou com um código de saída diferente de zero e não reportou nenhum erro próprio: `eqc`, `eqicon`, o bun, o git ou, no macOS, `codesign`, `ditto`, `notarytool`, `stapler` ou `hdiutil`. A mensagem nomeia o programa e os argumentos com que ele foi iniciado, como o `Exec` do MSBuild nomeava seu comando, exceto numa chamada cuja linha de comando não é ecoada: a do notário, que carrega uma senha. Um programa que reportou seus próprios erros, os códigos EQ do eqc por exemplo, não recebe um EQ4004 depois deles. | Rode o comando que a mensagem nomeia, da pasta do projeto, para ver o que o programa diz. Um programa que nem está na máquina é o MSB6003 do próprio MSBuild. |
| `EQ4005` | Um arquivo `.ttf` ou `.otf` sob a pasta `Assets` do app não é uma face que o SDK consegue distribuir. O SDK embute todo arquivo de fonte ali e lê a família, os pesos e o itálico no próprio arquivo, então um arquivo que ele não consegue ler distribuiria um tema cuja face cai no fallback em silêncio. A mensagem diz por quê: uma coleção de fontes (`.ttc`), uma fonte web (WOFF ou WOFF2), um arquivo que não é fonte, um cujas tabelas passam do seu fim, um cujo nome de família não pode ser escrito numa página (só letras, dígitos, espaços e `-_.+`), ou um cuja família não tem letra nem dígito com que nomear seu membro do catálogo. | Distribua cada face como um arquivo OpenType próprio, o `.ttf` ou `.otf` de que uma fonte web foi feita, que o motor de texto de todo alvo lê. Tire de `Assets` o que não é fonte. |
| `EQ4006` | Dois arquivos de fonte sob `Assets` reivindicam a mesma face: uma família, pesos que se sobrepõem e o mesmo estilo, como um Regular estático e um arquivo variável cujo eixo de peso cobre 400. Ou duas famílias cujos nomes dariam o mesmo membro do catálogo. | Fique com um dos arquivos. Uma fonte variável já define todos os pesos do seu eixo, então substitui os arquivos estáticos do seu estilo. |
| `EQ4007` | Um `[assembly: GoogleFont(…)]` que o build não consegue ler. O build o lê antes de o app compilar, pela sintaxe do arquivo onde ele está, porque as faces que busca são embutidas nesse mesmo compile: a família é um literal de string, cada peso um membro de `FontWeight`, e `Italic` é `true` ou `false`, escritos por extenso onde o atributo está. A mensagem diz o que encontrou no lugar, como uma constante declarada em outro lugar, um cast ou um número, ou uma família vazia. Ou duas famílias declaradas cujos nomes têm as mesmas letras e dígitos, como `Roboto Mono` e `RobotoMono`, sob os quais o build guarda os arquivos. Ou um alias do atributo (`using GFont = …GoogleFontAttribute;`), que o build não lê: ele conhece o atributo pelo próprio nome. | Escreva a família e os pesos por extenso no atributo: `[assembly: GoogleFont("Inter", FontWeight.Regular, FontWeight.Bold, Italic = true)]`. |
| `EQ4008` | O Google Fonts não consegue servir uma família que o app declara com `GoogleFont`: não tem família com esse nome, ou não tem o peso ou o itálico pedido, que a mensagem nomeia. Ou o Google Fonts não pôde ser alcançado, ou não respondeu, enquanto ainda havia um arquivo a buscar, um nunca fixado ou um fixado que ainda não está sob `obj`. | Escreva o nome da família e os cortes como o Google Fonts os tem. Para um provedor fora de alcance, faça o build de novo quando a rede voltar: um build com todos os arquivos já buscados não pede nada ao Google. |
| `EQ4009` | Um pin do `fonts.lock.json` não se sustenta mais. O arquivo que o Google serve numa URL fixada não é o que foi fixado (o SHA-256 difere), o Google não serve mais a URL fixada, ou um corte foi acrescentado a uma família que o Google substituiu desde que seus cortes foram fixados, o que misturaria duas versões do Google numa família. Ou o próprio lock não se sustenta, e nunca é lido como menos pins. O build para em vez de mudar o texto do app sem o app escolher, e deixa o lock como estava. | Tire a família do `fonts.lock.json`, ou apague o arquivo para renovar todas as famílias, e o build seguinte fixa os arquivos que o Google serve agora. Faça commit do novo lock depois de olhar o texto neles. Um lock que não se sustenta é o SDK quem escreve: apague-o. |
| `EQ4010` | O projeto escreve uma versão de um pacote `eQuantic.UI` que não é a do próprio SDK: um `Version` na referência, um `VersionOverride` ou um `PackageVersion` central (Central Package Management). O SDK, fixado no `msbuild-sdks` do `global.json`, vem com os seus pacotes na versão dele e dá essa versão a toda referência `eQuantic.UI` que não tem uma, então uma segunda versão declarada no projeto restauraria pacotes de uma versão sob um SDK de outra, e o build falharia depois de formas que não nomeiam nenhuma das duas. A mesma versão é aceita, pois é redundante, não errada. A mensagem nomeia cada pacote e a versão escrita ao lado da do SDK. Levantado antes de os pacotes serem coletados para um restore, e antes de um build (*Desde 0.3.0-preview.2*: antes ele lia `EQuanticUIVersion`). | Remova o `Version` (um pacote opcional é `<PackageReference Include="eQuantic.UI.Lucide" />`), o `VersionOverride` ou o `PackageVersion` central, e mude a versão só no `global.json`. |
| `EQ4011` | O build usa um nome que o SDK aposentou. O que um app define se chama `Eq…` (`EqSourceMaps`, `EqSigningIdentity`, `EqBundleId`), e os nomes de antes eram `EQuantic…`; o build nomeia cada um que achou, com o que escrever no lugar, onde quer que o antigo tenha sido definido: o projeto, o `Directory.Build.props`, `-p:` ou o ambiente, a senha de notarização de um CI inclusive (o valor nunca é impresso). O metadado `EQuanticFont` num `EmbeddedResource` é recusado do mesmo modo, `IsEQuanticDevMode` não tem nome novo, pois agora é do próprio SDK, e `EQuanticUIVersion` também não: o SDK não a lê mais, todo pacote `eQuantic.UI` leva a versão do SDK, e um projeto fora do SDK que a lê precisa de uma propriedade com um nome seu. Um pacote de ícones que se declara com o antigo `EQuanticIconPack.marker` também é recusado, com o nome do pacote e o novo `EqIconPack.marker`. O nome antigo nunca é lido, pois uma configuração que o SDK deixou de ler seria ignorada em silêncio, e um app que a mantivesse sairia sem assinatura. Levantado antes de os pacotes serem coletados para um restore, e antes de um build, uma vez, listando todos (*Desde 0.3.0-preview.2*). | Renomeie cada nome que a mensagem lista, como ela diz; apague os dois que não têm nome novo. O resto da migração está em [Upgrading](Upgrading). |
| `EQ4012` | Um build ao lado da árvore de código-fonte do próprio repositório tem um `PackageReference` para um pacote `eQuantic.UI` sem versão. Ao lado da árvore um pacote é um projeto e não há versão de pacote a dar, e preencher uma restauraria o pacote mais recente de um feed sob projetos da árvore, misturando versões em silêncio (*Desde 0.3.0-preview.2*). | Referencie o projeto, como fazem os samples: `<ProjectReference Include="../../src/eQuantic.UI.Lucide/eQuantic.UI.Lucide.csproj" />`. A pasta de um pacote nem sempre leva o id dele (`eQuantic.UI.FontAwesome6.Solid` compila `eQuantic.UI.FontAwesome6Solid.csproj`). |
| `EQ4013` | O projeto escreve um pacote `eQuantic.UI` que o SDK já referencia, mais de uma vez (o mesmo id no `Directory.Build.props` e no csproj, por exemplo), e as cópias que carregam metadados não concordam: `PrivateAssets="all"` numa e `PrivateAssets="none"` noutra, ou um `Aliases` só numa ao lado de um `ExcludeAssets` diferente. O SDK faz das cópias do projeto uma referência só, pois o SDK do .NET remove toda referência implícita de um id escrito duas vezes e o pacote sumiria do restore, e não dá para escolher um valor de uma configuração entre dois sem perder o do próprio projeto. A mensagem nomeia o id e o que cada cópia escreve (*Desde 0.3.0-preview.2*). | Escreva o id uma vez, com todos os seus metadados, ou escreva o mesmo em cada cópia. Uma cópia sem metadados não está em conflito com uma que os tem. |
