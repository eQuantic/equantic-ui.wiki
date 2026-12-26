# Onde o seu código roda

> 🌐 Esta página em: [English](WhereCodeRuns) · **Português** · [Español](WhereCodeRuns-es) · [Français](WhereCodeRuns-fr) · [Deutsch](WhereCodeRuns-de)

Uma página é uma classe C#, e ela roda em dois lugares. O servidor a roda para escrever o primeiro
HTML, e o browser a roda dali em diante, como o JavaScript que o build compilou a partir do seu C#. A
maior parte do que você escreve roda no browser, e é por isso que apertar um botão não precisa de ida
e volta. O que precisa ficar no servidor (um banco de dados, um arquivo, um segredo, uma chamada a
outro serviço) vai num método que você marca, e o build confere a fronteira entre os dois por você.

Esta página diz o que roda onde, o que o browser não consegue rodar e como o browser alcança o
servidor. O [glossário](#glossário) no fim define as palavras que o resto da documentação usa para
isso.

## As duas metades de uma página

```mermaid
sequenceDiagram
  participant B as Browser
  participant S as Servidor
  B->>S: GET /notes
  S->>S: renderiza a página
  S-->>B: HTML e estado
  B->>B: hidrata
  B->>B: roda a página
  B->>S: uma Server Action
  S-->>B: o resultado
```

1. **O servidor renderiza.** Na primeira requisição o servidor constrói a página e a escreve como
   HTML. A página já está na tela antes de qualquer script carregar, e um mecanismo de busca a lê
   como ela é.
2. **O browser hidrata.** O JavaScript da página constrói a mesma árvore a partir do mesmo estado e
   liga os handlers ao HTML que já está lá. Nada é desenhado duas vezes.
3. **O browser roda a página.** Dali em diante um handler roda no browser, o `SetState` constrói a
   página de novo ali, e o roteador navega entre as páginas ali. O servidor só tem notícia da página
   quando a página chama uma Server Action.

## O que o browser roda

A maior parte do C# roda no browser: classes, records, structs, generics, pattern matching, LINQ,
`async`/`await`, coleções, interpolação de strings, datas e `decimal`, com exatidão.
[Recursos C# suportados](SupportedFeatures-pt-BR) lista isso construto por construto.

O que não roda é aquilo para o que um browser não tem equivalente. O build para na linha que o usa,
com um diagnóstico que nomeia o código:

| No código que roda no browser | O build diz | Faça em vez disso |
|---|---|---|
| `File`, `Directory` (`System.IO`) | `EQ2112` | leia o arquivo numa Server Action |
| `HttpClient` (`System.Net.Http`) | `EQ2103` | chame o outro serviço a partir de uma Server Action |
| Entity Framework, `System.Data` | `EQ2102` | faça a consulta numa Server Action |
| `Thread`, `Monitor`, `Mutex` | `EQ2104` | use `await` numa `Task` |
| `.Result` ou `.Wait()` numa task | `EQ2004` | use `await` nela |
| `typeof(Note).Name` e outras formas de reflexão | `EQ2004` | `nameof(Note)`, ou faça isso no servidor |

Um handler de clique que lê um arquivo:

```csharp
private void Open() => SetState(() => _text = File.ReadAllText("draft.txt"));
```

faz o build parar aqui:

```text
Pages/DraftPage.cs(9,51): error EQ2112: 'System.IO.File' (file-system access) is not available in a client component. Move this to a [ServerAction].
```

A checagem é do build, então o erro aparece na sua máquina, com o número da linha, e não na tela de
um visitante. [Diagnósticos](Diagnostics-pt-BR) explica cada código.

## Código de servidor: `[ServerAction]`

Um método marcado com `[ServerAction]` roda no servidor, e a página o chama como qualquer outro
método:

```csharp
[Page("/notes")]
public sealed class NotesPage(NoteStore store) : StatefulComponent
{
    private List<Note> _notes = [];

    // Roda no servidor. O browser recebe uma chamada, nunca o corpo.
    [ServerAction]
    public Task<List<Note>> LoadNotes() => store.ListAsync();

    private async Task Reload()
    {
        var notes = await LoadNotes();
        SetState(() => _notes = notes);
    }

    public override VisualNode Build(ComponentContext context) =>
        Column(gap: Space.S2, children: [
            Button("Reload", onPressed: () => _ = Reload()),
            .. _notes.Select(note => Text(note.Title)),
        ]);
}
```

- **A chamada é uma requisição.** No browser, o build troca o corpo do método por uma requisição ao
  servidor, que roda o método de verdade e devolve o resultado como JSON. Então o que uma action
  recebe e devolve precisa ser dado: records, listas, strings, números, datas.
- **O corpo nunca chega ao browser**, então ele pode usar todo o .NET: um banco de dados, arquivos,
  `HttpClient`, configuração, segredos.
- **Só o que você marca pode ser chamado.** O servidor responde a um método marcado com
  `[ServerAction]` e a nada mais, e um `[Authorize]` na action ou na página dela é conferido antes de
  ela rodar ([Segurança](Security-pt-BR)). O `app.MapUI()` no `Program.cs` responde às chamadas, e o template não tem outra linha para elas.
- **Cada chamada é uma ida e volta**, então uma action é para o que precisa do servidor. Ordenar uma
  lista que a página já tem, ou conferir que um campo foi preenchido, fica no browser.

### Quando uma action falha

Uma action que lança, ou que o servidor recusa porque o visitante não pode chamá-la, lança na
página, no `await`. Capture a exceção ali e mostre algo seu:

```csharp
private string? _error;

private async Task Reload()
{
    try
    {
        var notes = await LoadNotes();
        SetState(() => { _notes = notes; _error = null; });
    }
    catch (Exception)
    {
        SetState(() => _error = "The notes could not be loaded. Try again.");
    }
}
```

A mensagem da própria exceção fica no log do servidor. Fora do ambiente `Development`, o browser só
fica sabendo que a requisição falhou, então uma stack trace nunca chega a um visitante.

### Interromper uma action

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="cancellationTokens" src="src/eQuantic.UI.Compiler" -->

Uma action que recebe um `CancellationToken` ganha o da requisição, como um controller ou uma minimal API. Cancele o que a
página passa, e a chamada termina no browser e o trabalho é interrompido no servidor. Uma busca que pergunta a cada
tecla interrompe a pergunta anterior:

```csharp
private CancellationTokenSource? _asking;

[ServerAction]
public Task<List<Customer>> Find(string name, CancellationToken cancellationToken) =>
    _customers.FindAsync(name, cancellationToken);

private async Task Search(string name)
{
    _asking?.Cancel();
    var asking = _asking = new CancellationTokenSource();
    try
    {
        var found = await Find(name, asking.Token);
        SetState(() => _found = found);
    }
    catch (OperationCanceledException)
    {
        // Uma busca mais nova tomou o lugar desta.
    }
}
```

- O `await` lança uma `OperationCanceledException`, como uma chamada cancelada no .NET, então capture-a antes de qualquer
  outra exceção.
- O servidor também cancela o token da action quando o visitante fecha ou recarrega a página, ou o browser para de esperar
  ([Quanto tempo o browser espera](Security-pt-BR#quanto-tempo-o-browser-espera)). Passe o token adiante para o que a action chama: uma consulta que
  nunca o vê roda até o fim.
- Uma action que termina assim com uma `OperationCanceledException` não é registrada como falha no log, nem uma cuja leitura
  ou escrita da conexão fechada lança uma `IOException`. Uma que lança outra exceção é.

### Serviços numa action

Uma página é construída no servidor a partir dos serviços da requisição, como um controller é. Um
serviço que o browser nunca deve ver, como um que guarda um banco de dados ou lê arquivos, chega a
uma action de um de dois jeitos:

```csharp
// Program.cs
builder.Services.AddScoped<NoteStore>();

// A página recebe a classe pelo construtor, e só as actions dela a usam.
public sealed class NotesPage(NoteStore store) : StatefulComponent
{
    [ServerAction]
    public Task<List<Note>> LoadNotes() => store.ListAsync();

    public override VisualNode Build(ComponentContext context) => Text("Notes");
}
```

```csharp
// Ou a action o pede onde precisa dele, pela classe ou pela interface dele.
[ServerAction]
public Task<List<Note>> LoadNotes() => GetService<INoteStore>()!.ListAsync();
```

No browser a página é construída sem os argumentos do construtor, então o `store` está lá só para as
actions e para o `PrefetchAsync` (abaixo). Chamá-lo de um handler ou do `Build` faz o build falhar
com `EQ2114`, que diz o que fazer em vez disso.

Evite receber um serviço do lado do servidor pelo construtor **como interface**. Um componente que
recebe uma interface a recebe em todo alvo, o browser incluído: é assim que uma
[capacidade](Capabilities-pt-BR), ou um serviço seu escrito para rodar no browser, chega a uma
página. O build então compila a implementação da interface para o browser também, e um store que lê
arquivos faz o build falhar com `EQ2112`, no arquivo do store e não no da página.

## Dados no primeiro render: `IServerPrefetch`

Uma página que mostra dados assim que abre os carrega no servidor, antes do primeiro render:

```csharp
[Page("/notes")]
public sealed class NotesPage(NoteStore store) : StatefulComponent, IServerPrefetch
{
    private List<Note> _notes = [];

    [ServerOnly]
    public async Task PrefetchAsync(IServiceProvider services, CancellationToken cancellationToken)
        => _notes = await store.ListAsync();

    public override VisualNode Build(ComponentContext context) =>
        Column(gap: Space.S2, children: [.. _notes.Select(note => Text(note.Title))]);
}
```

O servidor aguarda o `PrefetchAsync`, escreve o HTML com as notas dentro e envia `_notes` junto com
a página. O browser começa da mesma lista: sem estado vazio, sem spinner, sem segunda requisição.

O que atravessa é o que o prefetch escreveu nos campos e nas propriedades da página, cada um sob o
seu nome. Mantenha o estado de uma página em campos: um valor calculado dentro do `Build` é calculado
de novo no browser, a partir dos campos.
[Integração com o servidor](ServerIntegration-pt-BR#dados-do-servidor-no-primeiro-render-iserverprefetch)
traz os detalhes, inclusive o que atravessa de um serviço que a página guarda.

## Código que só o servidor chama: `[ServerOnly]`

O `PrefetchAsync` acima é marcado com `[ServerOnly]`. O build o deixa fora do JavaScript do browser,
então ele pode usar qualquer coisa que o .NET oferece. A regra prática:

- a **página** o chama: `[ServerAction]`;
- o **servidor** o chama (um prefetch, trabalho feito enquanto a requisição é renderizada):
  `[ServerOnly]`.

Um membro `[ServerOnly]` chamado a partir do próprio código da página faz o build falhar com
`EQ2010`, já que o browser não tem cópia dele. Numa classe, `[ServerOnly]` diz o mesmo do tipo
inteiro. Uma classe que nenhuma página usa não precisa de marca nenhuma: o build compila para o
browser só o que uma página alcança.

## Glossário

As palavras que a documentação usa para tudo isso:

- **Componente**: uma classe C# que deriva de `StatelessComponent` ou de `StatefulComponent` e devolve
  o que mostra a partir do `Build`.
- **Página**: um componente com uma rota, `[Page("/notes")]`.
- **Código do cliente**, **componente cliente**: código que roda no browser. Os diagnósticos dizem
  "client component".
- **Server Action**: um método marcado com `[ServerAction]`, que roda no servidor e é chamado a partir
  do browser.
- **`[ServerOnly]`**: um membro ou uma classe que o build deixa fora do browser.
- **SSR**, renderização no servidor: o servidor escrevendo o primeiro HTML de uma página.
- **Hydration** (hidratação): o browser assumindo esse HTML: construindo a mesma árvore a partir do
  mesmo estado e ligando os handlers, sem desenhá-lo de novo.
- **Prefetch**: os dados que uma página carrega no servidor antes do primeiro render
  (`IServerPrefetch`).
- **Twin** (gêmeo): o JavaScript que o build escreve para uma das suas classes C#. O twin da página é
  a página como o browser a roda.
- **eqc**: o compilador que escreve os twins. Ele lê o seu C# com o Roslyn, o motor do próprio
  compilador C#, escreve TypeScript, e o SDK empacota isso em JavaScript durante o `dotnet build`.
  Os diagnósticos `EQ` são dele.
- **Vocabulário**: os nós, estilos e tokens a partir dos quais todo componente é construído (`Box`,
  `Row`, `Text`, `BoxStyle`, `Space`), os mesmos em todo alvo.
- **Realizer** (realizador): o que transforma a árvore de um componente no que um alvo mostra. O
  realizer web escreve HTML e CSS, o do [Photon](Photon-pt-BR) desenha pixels, e o realizer de
  [email](EmailRealizer-pt-BR) escreve um email.
- **Lowering** (rebaixamento): o passo do realizer que transforma um nó da árvore, um `Box` ou um
  `Text`, no equivalente do próprio alvo: um elemento HTML e as classes CSS dele, na web.
- **CSS atômico**: o CSS que o realizer web escreve, uma classe pequena por valor de estilo,
  compartilhada por todo elemento que a usa.
- **Capacidade**: um recurso do dispositivo (a câmera, a localização, a rede) como uma interface que
  um componente recebe pelo construtor. Cada host a responde, ou responde `null`
  ([Capacidades](Capabilities-pt-BR)).
- **Photon**: o motor experimental que desenha os mesmos componentes como app nativo.
- **Shell**: o host do Photon numa plataforma (macOS, iOS, Android, Windows): a janela, a entrada, o
  texto e a acessibilidade.
- **Hot reload**: o `dotnet watch` aplicando uma edição ao app em execução sem reiniciá-lo
  ([Depuração](Debug-pt-BR)).
