# Editor de código

> 🌐 Esta página em: [English](CodeEditor) · **Português** · [Español](CodeEditor-es) · [Français](CodeEditor-fr) · [Deutsch](CodeEditor-de)

O `CodeBlock` mostra código e o `CodeEditor` o edita, com as teclas, a barra de busca e o desfazer
que uma pessoa espera de um editor de código. Os dois desenham a mesma árvore no web e no Photon.

```csharp
[Page("/editor")]
public sealed class EditorPage : StatefulComponent
{
    private string _code = "var total = items.Sum(item => item.Price);";
    private string _position = "Ln 1, Col 1";

    public override VisualNode Build(ComponentContext context) => Column(gap: Space.S3, children:
    [
        new CodeEditor(_code, "csharp")
        {
            Height = 320,
            OnChanged = code => _code = code,
            OnSelectionChanged = range => SetState(() =>
                _position = $"Ln {range.Focus.Line + 1}, Col {range.Focus.Column + 1}"),
        },
        Text(_position, TypeRole.Caption),
    ]);
}
```

O editor guarda o próprio documento. O `_code` é o texto com que ele abre, e o `OnChanged` devolve o
texto inteiro depois de cada edição, para salvar ou para uma prévia.

A página tem duas partes:

- **Usar numa página:** o [`CodeBlock`](#codeblock-a-superfície-somente-leitura), o
  [`CodeEditor`](#codeeditor-a-superfície-editável) e as teclas dele, a
  [busca](#buscar-casar-e-arquivos-longos-demais-para-construir) e a [vista de diff](#a-vista-de-diff).
- **Construir uma IDE sobre ele:** o modelo sob os dois componentes, das [peças](#as-peças) e dos
  comandos do controller aos contratos que um serviço de linguagem preenche, a
  [completion](#completion), os [problemas](#problemas-e-o-cartão), a
  [ajuda de assinatura](#ajuda-de-assinatura) e as [dobras](#dobrar-o-código).

Como o editor desenha e mede, e por que ele cai na mesma célula nos dois alvos, está em
[Detalhes internos do editor de código](CodeEditorInternals-pt-BR).

## `CodeBlock`: a superfície somente leitura

O modelo desenha por um componente. Cada linha vira uma `Row` de trechos `Text` coloridos, que é por
que ele não precisa de suporte de motor além da face monoespaçada: a mesma árvore renderiza como
pixels de GPU e como DOM.

```csharp
new CodeBlock(source, "csharp")
{
    ShowLineNumbers = true,
    FirstLineNumber = 120,          // um fragmento citado da linha 120 diz 120
    MaxHeight = 320,                // limita a altura e rola além disso
    ActiveLines = [4],              // a linha atual do depurador
    GutterMarkers = [new CodeGutterMarker(4, CodeGutterKind.Breakpoint)],
    Decorations  = [new CodeDecoration(range, CodeDecorationKind.Search)],
    OnGutterPressed = line => ToggleBreakpoint(line),
    OnCopy = () => clipboard.Write(source),
    Caption = "Program.cs",
}
```

| Propriedade | Para que serve |
|---|---|
| `Inverse` | Uma laje escura nos DOIS modos: código como figura numa documentação, não como controle. |
| `Highlighter` | Reuse um entre frames para que a coloração continue incremental (um editor reusa; um trecho isolado não precisa). |
| `Size` | O tamanho do próprio código; a calha o segue. |
| `Standalone` | Se o bloco é o componente inteiro (laje própria, viewport próprio) ou conteúdo cru que algo de fora enquadra e rola. Verdadeiro por padrão; o `CodeEditor` o põe como falso. |
| `ViewportWidth` | Quão largo o viewport acabou sendo, devolvido pelo layout. O conteúdo nunca é mais estreito que isso e nunca mais largo do que precisa. |

Duas regras que o componente mantém e que é fácil errar:

- **A calha é MEDIDA, não adivinhada**: `context.MeasureText(lastNumber + "0", style)`. Um arquivo com
  1000 linhas precisa de uma coluna que um de 10 não precisa.
- **Linhas longas rolam para o lado, nunca quebram.** Uma linha de código quebrada perdeu a única coisa
  que a indentação dela estava te dizendo.

## `CodeEditor`: a superfície editável

O mesmo desenho, mais as três coisas que fazem dele um editor: um cursor, uma seleção e um teclado.

```csharp
new CodeEditor(source, "csharp")
{
    Height = SizeValue.Fill,        // tão alto quanto o lugar dele: o painel de uma IDE
    OnChanged = text => _dirty = true,
    OnSelectionChanged = range => _status = $"Ln {range.Focus.Line + 1}, Col {range.Focus.Column + 1}",
    Autofocus = true,
    ReadOnly = false,
}
```

O componente é dono de um `CodeEditorController` e o entrega a um nó `CodeSurface`. Uma IDE recorre ao
`editor.Editor` para rodar comandos que ninguém digitou (um formatador, uma renomeação, a edição de um
language server), e eles desfazem como qualquer outra coisa, porque passam pela mesma primitiva.

O `OnChanged` é disparado por uma edição e o `OnSelectionChanged` por um movimento, cada um só quando a
coisa dele mudou: uma seta não é uma edição, e uma barra de status escuta o segundo.

### Um keymap, duas superfícies, duas tradições

*Desde **0.2.0-preview.58***  <!-- eq:since 0.2.0-preview.58 symbol="enum KeyboardConvention" src="src/eQuantic.UI.Primitives" -->

O `CodeKeymap.Handle(editor, key, modifiers, convention, clipboard)` é onde um NOME de tecla vira um
comando. Ele é C# puro, então transpila junto com todo o resto e as duas superfícies chamam a mesma
função: um host do Photon a partir do evento de tecla dele, o browser a partir do `keydown` dele. Nada
sobre o que ⌥← ou ⇧Tab significam é decidido num realizador.

Ele fala as duas tradições de teclado, porque elas discordam exatamente nas teclas de que um editor
vive: ⌘← é "início da linha" num Mac e Ctrl+← é "uma palavra para trás" em todo o resto. O host diz em
qual delas os usuários dele vivem (`KeyboardConvention.Apple` no macOS e no iPadOS, `Standard` em todo
o resto), e o `KeyModifiers.Command` é ⌘ numa e Ctrl na outra.

| Tecla | Apple | Standard |
|---|---|---|
| ← → | um caractere; `⌥` uma palavra; `⌘` a borda da linha | um caractere; Ctrl uma palavra |
| ↑ ↓ | uma linha; `⌘` a borda do documento | uma linha (Ctrl+↑ e Ctrl+↓ rolam uma view, e ficam a cargo do host) |
| Home / End | a borda da linha; `⌘` a do documento | a borda da linha; Ctrl a do documento |
| PageUp / PageDown | uma página | uma página |
| `⇧` + qualquer uma delas | estende a partir da âncora | estende a partir da âncora |
| Enter | uma linha nova, herdando a indentação (um nível a mais depois de `{`) | igual |
| Tab / `⇧`Tab | indenta / desindenta: a seleção, ou até a próxima parada de tabulação; num snippet, a parada seguinte ou a anterior dele | igual |
| Backspace / Delete | um caractere; `⌥` uma palavra; `⌘`⌫ a linha até o cursor; espaço em branco inicial vai um passo inteiro | um caractere; Ctrl uma palavra |
| desfazer / refazer | `⌘Z` / `⇧⌘Z`, e `⌘Y` | Ctrl+Z / Ctrl+Shift+Z, e Ctrl+Y |
| selecionar tudo, copiar, recortar, colar | `⌘A` `⌘C` `⌘X` `⌘V`; uma cópia sem nada selecionado leva a linha | Ctrl+A, C, X, V, igual |
| comentário | `⌘/` alterna comentários de linha (nada numa linguagem que não tem) | Ctrl+/ |
| linhas | `⌥↑` `⌥↓` movem as linhas, `⇧⌥↑` `⇧⌥↓` copiam, `⇧⌘K` apaga, `⌃J` junta (`⌘J` também: o navegador informa o Ctrl como a tecla de comando) | Alt+↑ ↓, Shift+Alt+↑ ↓, Ctrl+Shift+K; nenhuma tecla de juntar, como no VS Code |
| uma linha nova, onde quer que o cursor esteja | `⌘↩` abaixo da linha dele, `⇧⌘↩` acima | Ctrl+Enter, Ctrl+Shift+Enter |
| cursores | `⌥⌘↑` `⌥⌘↓` adicionam um acima ou abaixo de cada cursor, `⌘D` a próxima ocorrência, `⇧⌘L` todas; `⌥` e um clique adiciona ou tira um, `⇧⌥` e um arrasto selecionam uma coluna | Ctrl+Alt+↑ ↓, Ctrl+D, Ctrl+Shift+L; Alt e um clique, Shift+Alt e um arrasto |
| ir para, e voltar | `⌃G` uma linha, `⇧⌘O` um símbolo; `⌃-` e `⌃⇧-` percorrem a lista de saltos | Ctrl+G, Ctrl+Shift+O; Alt+← e Alt+→ |
| definições e referências | `F12` a definição, `⌘F12` as implementações, `⇧F12` as referências, `F4` `⇧F4` por elas; `⌘` e um clique num nome | F12, Ctrl+F12, Shift+F12, F4 e Shift+F4; Ctrl e um clique |
| Escape | sai de um snippet, depois tira os outros cursores, depois libera o Tab (abaixo) | igual |

**Teclas são comandos, e o keymap é dado** (*Desde 0.2.0-preview.66*). Cada tecla executa um
`CodeCommand`, e `CodeKeymap.Defaults(convention)` é a tabela acima, um `CodeKeyBinding` de um
`KeyChord` para um comando, uma tabela para cada tradição. Um acorde nomeia os seus modificadores
exatamente: ⌥← pula uma palavra num Mac, e ⌃⌥⇧← não é de ninguém, então um acorde que a tabela não
nomeia é do host. Um acorde pode nomear vários comandos, tentados em ordem até um executar: ↓ é a
próxima entrada da lista de completion enquanto uma lista aparece, depois a próxima sobrecarga do
painel de assinatura, depois uma linha abaixo.

**Comandos, e teclas próprias.** `CodeEditorController.Execute(command)` executa um comando sem tecla,
como um menu ou uma paleta faz, e responde se fez alguma coisa, e `CanExecute` diz se faria, para um menu poder desabilitar um item. Um comando que não
encontra nada a fazer responde false, e o próximo comando que o seu acorde nomeia executa. Um app coloca os seus atalhos sobre os padrões com
`CodeEditor.KeyBindings` (ou o `KeyBindings` do controlador): um acorde que ele liga é dele, e ligar um a `CodeCommand.None` o devolve ao host, junto com os acordes padrão que começam nele. Os seus
atalhos vêm antes de qualquer padrão, as primeiras metades dos seus acordes de duas teclas também, então um
acorde do app que começa em ⌘A começa ali, embora os padrões selecionem tudo em ⌘A. Um atalho de duas
teclas nomeia o acorde que vem antes, como ⌘K ⌘I, espera pela segunda metade só enquanto o seu comando
poderia executar, e a tecla que o completa é do editor mesmo quando o comando não encontra nada a fazer.

```csharp
new CodeEditor(source, "csharp")
{
    KeyBindings =
    [
        new CodeKeyBinding(KeyChord.Command("d"), CodeCommand.SelectAll),
        new CodeKeyBinding(KeyChord.Command("a"), CodeCommand.None),   // ⌘A is the page's again
        new CodeKeyBinding(KeyChord.Command("u"), CodeCommand.ToggleLineComment) { First = KeyChord.Command("k") },
    ],
}
```

**O Tab é do editor, e o Escape o devolve.** Um editor fica com o Tab, que é o objetivo, e um usuário de
teclado ainda tem que conseguir sair dele. O Escape solta a armadilha, então o próximo Tab leva o foco
adiante em vez de indentar, e qualquer outra tecla a arma de novo. O próprio Escape não é reivindicado,
então continua significando o que significa em volta do editor (ele fecha o diálogo em que o editor
está), e no Photon ele também tira o teclado do editor. Um editor somente leitura nunca fica com o Tab.
Dentro de um diálogo é igual: o diálogo só cicla um Tab que o editor não pegou, então um editor em
qualquer ponta de um diálogo continua indentando, e depois do Escape o próximo Tab segue como o diálogo
cicla.

**O texto vem da plataforma, nunca de uma tecla.** O que um toque de tecla produz é assunto da
plataforma (uma tecla morta, um método de entrada, o AltGr num layout europeu, ditado, "á" a partir de
três eventos), então o texto chega como string e vai para o `HandleText`, onde vivem os pares que se
fecham sozinhos e a regra de passar por cima do fechamento. A composição de um método de entrada fica
DENTRO do documento enquanto está sendo montada, sublinhada com a tinta do próprio código, e é
confirmada como uma edição só; cancelá-la deixa o documento como estava. A área de transferência também
é da plataforma: no web as teclas de cópia ficam para os eventos de copiar, recortar e colar do próprio
browser, que carregam o texto, então uma colagem vinda de outro aplicativo chega. Copy e Cut gravam pelo próprio evento de copiar do browser,
que a tecla dispara, em qualquer tecla a que estejam ligados, como os do VS Code, e um corte apaga só o
que chegou à área de transferência. Um Paste numa tecla em que o browser cola espera o evento de colar
dele, que traz o texto sem pedir nada, e um Paste ligado a qualquer outra tecla lê pela Clipboard API
(`navigator.clipboard.readText()`), como o build web do VS Code: o browser pode antes pedir a permissão
da pessoa, e uma leitura recusada não cola nada.

### A calha fica onde está

*Desde **0.2.0-preview.25***  <!-- eq:since 0.2.0-preview.25 symbol="GutterCell" src="src/eQuantic.UI.Components" -->

Os números são uma coluna própria, AO LADO da rolagem lateral e dentro da vertical: eles descem o arquivo
com o código e ficam parados enquanto ele desliza de lado.

Os outros dois arranjos estão errados do mesmo jeito. Dentro da rolagem, os números iriam embora com o
código e o leitor perderia o número da linha que está lendo. Sobrepostos por cima dela, o código
deslizaria POR BAIXO de uma coluna opaca e caracteres reais sumiriam: `using` viraria
`eQuantic.UI.Core;`, o que parece um bug de renderização e na verdade é de camada.

Ao lado, os dois continuam verdadeiros e nenhum compensa o outro. O preço está declarado nas métricas:

```
ContentLeft  =  o padding esquerdo do próprio código      ← onde a coluna 0 começa
             ≠  calha + padding                            ← a calha não entra na conta
```

A coluna zero é de onde o cursor, a faixa de seleção e toda decoração começam a contar, então a origem
dela é uma propriedade e não três, e movê-la move as três de uma vez. O ESPAÇO entre os números e o
código pertence à calha, não ao código: um padding dentro da rolagem desliza embora com ela, e os
dígitos acabariam encostando no primeiro caractere.

## Buscar, casar, e arquivos longos demais para construir


### Buscar

O `⌘F` (Ctrl+F) abre uma barra sobre o canto superior direito, sobre e não acima: código que salta
quando você abre a busca perdeu a linha que você estava olhando. Todo resultado é lavado e o ATUAL é
contornado, porque um "próximo resultado" que move algo invisível não te disse nada.

Uma IDE com a própria interface de busca pula tudo isso e define `Search`
diretamente: os resultados dela são marcados enquanto a barra do próprio editor está fechada ou com o
campo vazio.

#### O teclado na barra de busca

*Desde **0.2.0-preview.58***  <!-- eq:since 0.2.0-preview.58 symbol="CloseFind" src="src/eQuantic.UI.Components" -->

- **O campo fica com o teclado** quando a barra abre, e não o larga: Enter e as setas percorrem os
  resultados, e a contagem lê `3/17`. A contagem é do que o PRÓPRIO campo procura, então um campo vazio
  não mostra contagem.
- **Um passo seleciona o resultado**, o que o revela, e o app ouve o movimento pelo
  `OnSelectionChanged`, como ouve quando uma tecla move o cursor.
- **O Escape fecha a barra** onde quer que o teclado esteja, na barra ou no código, e devolve o teclado
  ao código.
- O botão de fechar é nomeado no idioma da interface (`SdkStrings.CloseFind`).

### Buscar por padrão, e substituir

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="record CodeSearch" src="src/eQuantic.UI.Code" -->

Três opções ficam ao lado do campo, como no VS Code: diferenciar maiúsculas, palavra inteira e expressão
regular. Uma palavra inteira é um resultado que não corta palavra em nenhuma das pontas, em texto simples e
num padrão. O `⌥⌘F` (Ctrl+H) abre a barra com um campo de substituição embaixo do primeiro, e a seta antes
do campo também.

| | Apple | Padrão |
|---|---|---|
| buscar, e buscar com o campo de substituição | `⌘F`, `⌥⌘F` | Ctrl+F, Ctrl+H |
| o próximo resultado, e o anterior | `⌘G` `⇧⌘G`, F3 `⇧`F3 | F3, Shift+F3 |
| maiúsculas, palavra inteira, expressão regular | `⌥⌘C`, `⌥⌘W`, `⌥⌘R` | Alt+C, Alt+W, Alt+R |
| substituir um, substituir todos | `⇧⌘1`, `⌥⌘`Enter | Ctrl+Shift+1, Ctrl+Alt+Enter |
| selecionar todos, um cursor em cada | `⌥`Enter | Alt+Enter |
| no campo de busca | Enter o próximo, `⇧`Enter o anterior | igual |
| no campo de substituição | Enter substitui um, `⌘`Enter todos | Enter substitui um |

- **A busca começa pela seleção**, quando ela está numa linha só, escapada quando a expressão regular está
  ligada. A busca dura mais que a barra: o F3 continua pelos resultados com a barra fechada.
- **Um padrão é o `Regex` do .NET em todos os alvos.** Ele roda sobre cada linha sozinha, então `^` e `$` são
  as pontas de uma linha, a menos que possa casar uma quebra de linha, como `\n` ou `\W` podem: aí um
  resultado pode atravessar linhas. Um padrão que não pode ser buscado diz o motivo embaixo do campo e não
  marca nada. Numa página, uma referência a um grupo (`\1`) é um desses casos até você ligar as maiúsculas,
  porque um browser a compara por outra regra.
- **Substituir escreve sobre o resultado que você vê.** O primeiro toque o seleciona, o seguinte escreve
  sobre ele e avança. Substituir todos é um passo só de desfazer. Com a expressão regular ligada, a
  substituição lê as do .NET (`$1`, `${nome}`, `$&`, `$$`) e `\n`, `\t` e `\\`. Em texto simples ela é
  escrita como está.
- **A barra diz onde você está**, `3 de 12` ou que não há resultados, no idioma da interface, e um leitor de
  tela ouve a mudança. Um editor somente leitura busca e não oferece substituição.

`CodeEditorController.Find` é a sessão que a barra desenha, então um app a conduz sem tecla nenhuma:

```csharp
var editor = new CodeEditorController(text, CodeLanguages.CSharp);

editor.Find.Search = new CodeSearch(@"(\w+)\.Name", MatchCase: true, IsRegex: true);
editor.Find.Replacement = "Name($1)";
editor.Find.Next();         // seleciona o primeiro resultado depois do cursor
editor.Find.Replace();      // escreve sobre ele e seleciona o próximo
editor.Find.ReplaceAll();   // todos os que restam, num passo só de desfazer
```

O editor na tela mostra cada um deles, e `OnChanged` e `OnSelectionChanged` são avisados como por uma tecla. As
teclas que abrem a barra só respondem onde ela é desenhada: nos lados de um `CodeDiff` e numa célula em edição
elas seguem para a busca do próprio navegador. Se você desenha uma barra sua sobre um controller, diga isso com
`editor.Find.HasBar = true`.

Os comandos dela rodam de um menu como qualquer outro (`Execute(CodeCommand.FindReplace)`), e uma tecla sua
para um deles responde no código e na barra. Um `CodeSearch` é também o que `FindAll`, `FindNext` e o
`Search` do editor recebem, para uma IDE com a própria interface de busca:

```csharp
new CodeEditor(source, "csharp") { Search = new CodeSearch("total", WholeWord: true) }
```

### Chaves e colchetes

O `MatchBrackets` (ligado por padrão) contorna o delimitador contra o qual o cursor está e o par dele.
Um cursor fica ENTRE caracteres, então ele pertence ao delimitador de qualquer um dos lados, e o de
TRÁS vence: tendo acabado de digitar `)`, é esse que você quer dizer.

As duas marcas são `CodeDecorationKind.Outline`, não uma lavagem: uma lavagem esconderia o caractere para
o qual a marca está apontando.

### Decorações são intervalos

Uma decoração é um INTERVALO, e ela desenha como um retângulo por linha que atravessa, a mesma aritmética
que a faixa de seleção usa.

| Tipo | O que desenha |
|---|---|
| `Highlight` | uma lavagem de fundo: um resultado de busca, um símbolo sob o cursor |
| `Outline` | uma caixa em volta do intervalo: um delimitador casado |
| `Squiggle` | uma onda abaixo: um problema |
| `Dots` | três pontos sob o início: uma dica |
| `Strike` | um filete atravessando: apagado num diff, código inalcançável |

Numa laje `Inverse` cada uma delas pega a metade ESCURA da cor dela, pela mesma razão que os tokens
pegam: um token de modo claro sobre código escuro lê como falha de renderização.

### Virtualização

Um `CodeEditor` LIMITADO constrói só as linhas que o viewport consegue mostrar, mais uma margem de cada
lado para que uma rolagem de uma linha não construa nada. Acima e abaixo da janela fica um espaçador
cada, então o conteúdo continua tão alto quanto o arquivo e a barra de rolagem diz a verdade.

Todo o resto que uma construção desenha também fica restrito à janela, como as linhas: as faixas da
seleção, os resultados de uma busca (achados uma vez por busca, não por construção) e toda outra marca
são feitos só para as linhas à vista, e a linha mais larga, que define a largura do código, é medida uma
vez por documento. Um passo de rolagem sobre 50.000 linhas com tudo selecionado e uma busca ativa leva
uns 3 ms.

Os dois números vêm do layout, por dois canais no `ScrollView`:

```csharp
new ScrollView(content)
{
    OnScrolled = offset => …,          // onde ELA ESTÁ, sempre que isso muda
    OnViewportChanged = height => …,   // quão alta ela acabou sendo
}
```

Eles são o canal de saída para o canal de entrada do `Offset`, e são o que torna qualquer lista longa
possível: sem eles o deslocamento vive no host e nenhum componente consegue perguntar. O primeiro frame
não tem nenhum dos dois e constrói tudo, o que está certo para um trecho; o segundo sabe os dois e
estreita. No web o viewport é medido assim que o render foi escrito, e de novo sempre que ele muda de
tamanho sem render nenhum (a janela redimensionada, um divisor arrastado), então um editor `Fill` num
painel que cresceu constrói as linhas que o painel agora mostra.

#### A altura do editor

*Desde **0.2.0-preview.58***  <!-- eq:since 0.2.0-preview.58 symbol="public SizeValue Height" src="src/eQuantic.UI.Components/CodeEditor.cs" -->

O `Height` diz quão alto o editor é. O `Hug`, o padrão, é tão alto quanto o código, até o `MaxHeight`
quando há um; o `Fill` pega a altura que o lugar dele dá, que é como o painel de uma IDE o usa; e uma
altura fixa é essa quantidade de dp. Qualquer coisa que não seja um `Hug` sem teto é limitada, e um
editor limitado com um `MaxHeight` pega a altura do lugar dele até o teto. Sem um limite não há viewport
nem janela, e cada toque de tecla constrói todas as linhas.

O código de um editor limitado preenche o viewport por mais curto que seja o arquivo: um toque abaixo
da última fileira põe o cursor no fim do documento, como em qualquer editor de código, e um arrasto a
partir dali seleciona de volta até onde ele para. Os preenchimentos de um diff depois da última linha
também são fileiras, e um toque num deles cai nessa linha, na coluna dele, como em qualquer
preenchimento. *Desde 0.2.0-preview.61*.

O `Fill` segue a regra do layout: num pai sem limite próprio, uma página que rola por exemplo, ele é tão
alto quanto o código, nos dois alvos. Dê a ele um lugar com altura.

#### Um arquivo curto preenche o viewport

*Desde **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="public bool FillViewport" src="src/eQuantic.UI.Primitives" -->

O código preenche o viewport pelo LAYOUT, desde o primeiro quadro, e nunca faz o editor rolar sozinho:
um arquivo curto não rola nada, com números de linha ou sem eles, onde quer que uma barra de rolagem
ocupe espaço. As duas views de rolagem preenchem os viewports delas (veja
[Um espaço de coordenadas](CodeEditorInternals-pt-BR#um-espaço-de-coordenadas)), então o código é tão
alto quanto o espaço sob a barra lateral, que o navegador deixa fora da caixa de conteúdo de um rolador.

### Pedir o teclado

*Desde **0.2.0-preview.58***  <!-- eq:since 0.2.0-preview.58 symbol="FocusVersion" src="src/eQuantic.UI.Primitives" -->

Uma IDE devolve o teclado ao código depois que um painel sobre ele fecha, ou quando um arquivo abre:

```csharp
editor.Editor.RequestFocus();
```

O pedido pertence ao MODELO (`ICodeSurfaceModel.FocusVersion`), então qualquer host que desenhe a
superfície o atende, uma vez: um pedido feito antes do primeiro frame é atendido quando a superfície é
desenhada, e um já atendido não é atendido de novo quando a superfície é desenhada em outro lugar. A
própria barra de busca do editor o usa ao fechar.

O `Autofocus` é atendido uma vez por MONTAGEM, como um browser faz: um campo ou um editor que aparece
toma o teclado de quem o segurava, porque ele apareceu porque alguém o abriu, e um que sai e volta pede
de novo.

## A vista de diff

*Desde **0.2.0-preview.59***  <!-- eq:since 0.2.0-preview.59 symbol="class CodeDiff" src="src/eQuantic.UI.Components" -->

`CodeDiff` desenha duas versões de um texto e o que difere entre elas, como uma revisão faz. É um
componente write-once: a mesma árvore no web e no Photon.

```csharp
new CodeDiff(before, after, "csharp")
{
    OriginalCaption = "Invoice.cs (main)",
    ModifiedCaption = "Invoice.cs",
    MaxHeight = 460,
    OnChanged = text => Save(text),   // cada edição do lado modificado, com o texto inteiro
}

// Uma alteração como o git a escreve: um arquivo de um patch, que só se lê.
CodeDiff.OfPatch(CodePatch.Parse(patchText)[0], "csharp")
```

- **Lado a lado**, os dois lados ficam nivelados em cada alteração: o lado com menos linhas recebe
  preenchimento, e a linha depois de uma alteração fica na mesma fileira nos dois. **Em linha**
  (`Inline = true`, ou o botão da barra), as linhas que uma alteração removeu são desenhadas entre as
  linhas que as substituíram, com os números do original ao lado dos do modificado.
- Uma linha alterada ganha um fundo de ponta a ponta, e as palavras que mudaram dentro dela são
  marcadas, a partir das alterações internas do `CodeDiffer`.
  Uma palavra alterada é desenhada no texto primário do tema, sobre um fundo fraco o bastante para que leia a
  4,5:1 ou mais em todo tema, claro e escuro: as cores de sintaxe são escolhidas para a superfície do próprio
  código, e dentro de uma palavra alterada o que há para ler é a alteração. *Desde 0.3.0-preview.2*.
- Uma sequência de linhas inalteradas maior que `Context` (3 de cada lado de uma alteração) se dobra
  numa fileira que diz quantas linhas guarda, e abre com um toque. Um passo, uma busca ou um cursor
  que cai dentro de uma dobra a abre.
  Uma dobra recebe um toque mas nenhuma parada de Tab, nem nada mais desenhado no texto de um lado: o teclado
  alcança o que uma dobra esconde pelo cursor do lado. *Desde 0.3.0-preview.2*.
- **F7** e **Shift+F7** vão para a próxima alteração e para a anterior (o Alt+F5 do VS Code também),
  assim como as setas da barra, voltando ao começo em cada ponta. Um passo move os dois cursores, que
  é o que revela a alteração dos dois lados. As teclas são do próprio diff: de dois diffs numa
  página, anda o que tem o teclado.
- Cada lado é numerado como o seu arquivo. Os lados de um patch são numerados como o patch diz, e as
  linhas que um patch deixa de fora viram uma fileira com o cabeçalho do seu hunk no lugar delas.
- O lado modificado EDITA quando o diff é de dois textos e não é `ReadOnly`, e é comparado de novo a
  cada edição. Como com `CodeEditor.InitialCode`, `Modified` abre o documento, e o documento é do
  próprio diff desde a primeira tecla. `Editor` é o controlador do lado modificado, que uma IDE
  conduz como o de qualquer editor.
- Os dois lados ficam numa só rolagem vertical, para não se desalinharem, cada um com a sua rolagem
  lateral. `Height` é Hug (até `MaxHeight`), Fill ou fixo, e só as fileiras à vista são construídas.

Por baixo, o `CodeBlock` desenha FILEIRAS em vez de linhas quando recebe um mapa `CodeRows` (`Rows`):
uma fileira de preenchimento (`CodeFiller`), uma linha de outro documento desenhada entre duas das
suas (`FillerDocument`), e uma dobra (`CodeCollapse`). Um diff é um uso disso, e uma vista da própria
app que precise de fileiras que o seu documento não tem é outro.

O que a fixa: o componente no layout do Photon (`CodeDiffComponentTests`: os lados nivelados, a
ordem em linha, uma dobra que abre com um toque pelo despacho do próprio host, os passos e a volta,
uma edição comparada de novo, a vista de um patch, as teclas de dois diffs), as fileiras por baixo
(`CodeBlockRowsTests`), e a página `/diff` do sample, percorrida num browser.

## Comparar dois textos

*Desde **0.2.0-preview.59***  <!-- eq:since 0.2.0-preview.59 symbol="class CodeDiffer" src="src/eQuantic.UI.Code" -->

O `CodeDiffer` responde o que difere entre dois textos: as linhas, e dentro de cada região alterada
as palavras. É o que uma vista de diff desenha e o que uma IDE lê para mostrar um arquivo contra o
seu último commit.

```csharp
var changes = CodeDiffer.Compare(original, modified);   // dois CodeDocuments
foreach (var change in changes)
{
    // OriginalCount linhas a partir de OriginalStart viraram ModifiedCount linhas a partir de ModifiedStart.
    // Uma contagem 0 é uma inserção, ou uma remoção, naquela linha.
    foreach (var inner in change.Inner)
    {
        // inner.Original virou inner.Modified: as palavras, nas posições de cada lado.
    }
}

CodeDiffer.CompareLines(originalLines, modifiedLines);   // ou duas listas de linhas
```

O diff de linhas é o script de edição mais curto de Myers, o que o git calcula com `--minimal`: tão
poucas linhas removidas e adicionadas quanto os dois textos permitem. O começo e o fim em comum são
aparados primeiro, então o custo acompanha o tamanho da mudança e não o do arquivo. O diff de
palavras roda o mesmo algoritmo sobre os tokens de uma região alterada (sequências de caracteres de
palavra, sequências de espaço, qualquer outro caractere sozinho, e um par substituto inteiro), com
uma quebra de linha entre duas linhas, então uma linha partida em duas se lê como a quebra que é.

Dois trechos distantes demais para procurar, depois de 2.000 rodadas, são marcados inteiros: um
script mais longo que o mais curto, e ainda assim certo. Uma contagem de rodadas e não um relógio,
para que o .NET e o web parem no mesmo ponto e respondam o mesmo. Uma região alterada com mais de
20.000 tokens de um lado também é marcada inteira, sem palavras, e isso se sabe assim que o limite
é passado: os tokens depois dele nunca são construídos, e uma linha de um milhão de sinais de
pontuação custa o que custam 20.000.

O que o fixa: as formas que uma vista de diff mostra, à mão; 500 pares aleatórios contra uma maior
subsequência comum (o script reconstrói o texto modificado, e é tão curto quanto pode ser); as
contagens `--minimal` do próprio git em arquivos reais do histórico do repositório; e o gêmeo no
runtime servido, comparado mudança a mudança, palavras incluídas, com o C#.

## As peças

O SDK publica o **modelo de um editor de código**, não só uma caixa com realce de sintaxe: um
documento feito de linhas, um realçador incremental, um histórico de desfazer que pensa em palavras, e
um controller cujos métodos são os comandos que uma IDE põe nos menus dela. O modelo vive em
`eQuantic.UI.Code`, um assembly próprio entre o Primitives e o Components que o SDK traz junto com
eles: lógica pura e **sem pixels**, que é o que permite a um app construído sobre ele testar
unitariamente os próprios comandos de edição sem tela, e o que permite ao mesmo editor rodar como
pixels de GPU no nativo e como DOM no web. O Primitives guarda só o nó `CodeSurface` e o protocolo pelo
qual um realizador fala com o editor (`ICodeSurfaceModel`), então um realizador não sabe nada do motor
e o motor não sabe nada de realizador nenhum.

> **Por que uma camada de modelo?** Porque "um editor" é 90% aritmética: em qual coluna um cursor cai
> depois de ↓ por uma linha curta, o que o Backspace faz dentro da indentação, qual chave casa com
> qual. Costure isso num controle e só dá para testar clicando. Mantenha aqui e testa-se afirmando.

| Tipo | O que é |
|---|---|
| `CodeDocument` | O texto, guardado como **linhas**. Imutável: cada edição devolve um documento novo (é isso que o desfazer guarda). |
| `CodePosition` / `CodeRange` | Uma linha+coluna, e um par **direcionado** (âncora → foco) para que shift+seta saiba qual ponta está arrastando. |
| `ICodeLanguage` | Um tokenizador de uma linha por vez com estado carregado adiante, mais as `Rules` da linguagem. |
| `CodeHighlighter` | As cores de um documento, mantidas atualizadas **incrementalmente**. |
| `CodeHistory` | Desfazer/refazer: um passo é o conjunto das edições que um comando fez, e uma sequência de digitação vira um passo só. |
| `CodeEditorController` | Todo comando de edição, sobre um documento e uma seleção: o editor menos os pixels. |
| `CodeLineCells` | Onde uma linha cai na grade: a célula em que cada elemento de texto começa, e a largura da linha em células. |
| `ICodeSurfaceModel` | O que um realizador pode dizer ao editor (uma tecla, algum texto, uma composição, o ponteiro, a área de transferência, o foco) e perguntar a ele (os cursores a pintar, e o que um leitor de tela ouve que ele contém, `Reading`). No Primitives, ao lado do `CodeSurface`, que diz se o que ele contém é inválido e por quê (`Invalid`, `Description`), como uma entrada de texto diz. |

## Documentos são linhas

```csharp
var document = CodeDocument.FromText(File.ReadAllText(path));   // CRLF, CR e LF, todos aceitos
document.LineCount;                    // 42
document.Line(7);                      // "    public void Run()"
document.OffsetOf(new CodePosition(7, 4));   // ↔ PositionOf(offset)
```

Linhas em vez de uma string só porque tudo que um editor faz tem formato de linha: a calha as numera,
o tokenizador as colore uma por vez, o cursor se move entre elas, e um toque de tecla não pode
recopiar um megabyte.

Uma primitiva de edição, **substituir um intervalo por texto**, cobre inserir (intervalo vazio),
apagar (texto vazio) e digitar sobre uma seleção (os dois):

```csharp
var next = document.Replace(range, "renamed", out var caret);
```

O `Clamp` prende qualquer posição dentro do documento, que é por que nenhuma navegação precisa pensar
nas bordas. O `LineStart` implementa o Home que todo editor tem: o **primeiro caractere não branco**, e
só a coluna zero quando o cursor já está lá.

## Linguagens

Incluídas: **C#**, **TypeScript/JavaScript**, **Python**, **JSON**, **XML** (e `.csproj`/`.plist`
junto), e texto puro como o fallback que sempre renderiza.

```csharp
var language = CodeLanguages.For("cs");          // por nome ou extensão; PlainText quando desconhecida
CodeLanguages.Register("sql", new SqlLanguage()); // um app traz o dialeto dele
```

Um tokenizador lê **uma linha** e devolve o estado em que a próxima linha começa:

```csharp
int Tokenize(string line, int state, List<CodeToken> into);
```

Esse formato é o que torna barato recolorir um toque de tecla, e é o único jeito de uma construção que
atravessa linhas funcionar: um comentário de bloco, uma string verbatim ou raw de C# (`@"…"`, `"""…"""`,
interpolada ou não), um template literal de JS, uma docstring de Python. Os tipos de token são um
conjunto pequeno e fechado (`Keyword`, `Type`, `String`, `Number`, `Comment`, `Operator`,
`Punctuation`, `Function`, `Attribute`, `Property`, `Constant`, `Plain`), porque um design system tem
uma paleta para código.

Cada linguagem também declara as **regras** dela, e todo comportamento é construído a partir delas:

```csharp
public CodeLanguageRules Rules { get; } = new()
{
    LineComment = "#",                       // ⌘/ ; null = o comando não faz nada (JSON)
    IndentAfter = [':', '(', '[', '{'],      // o que abre um nível (Python indenta depois de dois pontos)
    OutdentOn  = [')', ']', '}'],
    IndentWidth = 4,
    InsertSpaces = true,
};
```

E as suas **palavras**, `IReadOnlyList<string> Keywords`: as palavras reservadas, os tipos embutidos e
as constantes, que uma completion oferece onde quer que uma palavra comece. Uma linguagem derivada de
`CurlyBraceLanguage` as tira das tabelas com que colore (`ReservedWords`, `TypeWords`,
`ConstantWords`), então as cores e a completion leem uma lista só. *Desde 0.2.0-preview.61*.

## Realce incremental

```csharp
var highlighter = new CodeHighlighter(CodeLanguages.CSharp);
var tokens = highlighter.TokensFor(document, line);

// depois de uma edição
int repaintThrough = highlighter.LineChanged(document, line);
```

O `LineChanged` re-tokeniza aquela linha e continua **só enquanto o estado final continuar saindo
diferente**, o que acontece quando um comentário de bloco ou uma string de várias linhas abre ou fecha,
e em nenhum outro caso. Ele devolve até onde as cores se moveram, para que quem chamou repinte só isso.

## O controller

O `CodeEditorController` é o comportamento do editor. Uma IDE o dirige a partir do mapa de teclas
dela, do menu dela ou do language server dela; o componente é só o que o desenha.

```csharp
var editor = new CodeEditorController(text, CodeLanguages.CSharp);

editor.Type('(');                 // fecha sozinho, o cursor cai dentro
editor.InsertNewLine();           // herda a indentação, abre um bloco, solta a chave de fechamento
editor.Indent();                  // cursor → próxima parada de tabulação; seleção → todas as linhas
editor.ToggleLineComment();       // ⌘/ adiciona, ou remove quando todas as linhas já são comentário
editor.JoinLines();               // ⌃J: a linha seguinte se junta, sem a indentação dela
editor.MoveLines(CodeDirection.Backward);
editor.AddCursor(CodeDirection.Forward);  // ⌥⌘↓: um cursor abaixo de cada cursor
editor.AddNextOccurrence();       // ⌘D: a palavra, depois a próxima ocorrência dela
editor.InsertSnippet(CodeSnippet.Parse("Log($1);$0"));  // Tab percorre as paradas dele
editor.Move(CodeMotion.Line, CodeDirection.Forward, extend: true);
editor.Undo();  editor.Redo();
editor.MatchingBracket(editor.Caret);
editor.Apply(range, "renamed");   // um refactor: desfaz como qualquer coisa digitada
```

### Os comportamentos que você ganha de graça

- **Pares**: um colchete de abertura se fecha sozinho; digitar a metade de fechamento sobre o gêmeo
  autoinserido passa por cima dele em vez de duplicá-lo; apagar a metade de abertura leva o fechamento
  junto; uma aspa dentro de uma palavra continua sendo um apóstrofo (`don't`).
- **Indentação**: uma linha nova herda a indentação atual e ganha um nível depois de `{`; Enter entre
  `{}` abre o bloco e solta o fechamento na linha dele; um colchete de fechamento digitado onde só há
  indentação antes dele recua um nível, até o bloco que ele fecha; Backspace no espaço em branco inicial
  remove um passo inteiro; Tab vai para a **próxima parada**, não um número fixo de espaços.
- **Uma seleção sobrevive à própria edição**: Tab, `⇧`Tab e `⌘/` deixam selecionadas as linhas que
  indentaram ou comentaram, então apertar de novo faz a mesma coisa de novo.
- **Linhas** (*Desde 0.2.0-preview.66*): ⌥↑ e ⌥↓ movem as linhas que a seleção ocupa para além da
  linha ao lado, com a seleção junto e um problema nelas também, já que a linha ultrapassada é a que se
  escreve de novo; ⇧⌥↑ e ⇧⌥↓ copiam essas linhas acima ou abaixo delas mesmas;
  ⇧⌘K apaga as linhas; ⌘↩ e ⇧⌘↩ abrem uma linha abaixo ou acima da linha do cursor, de qualquer ponto
  dela, indentada como o Enter indenta. ⌃J junta as linhas, ou a linha do cursor com a seguinte, como o
  VS Code junta: os espaços e tabs do início da linha seguinte somem, e um espaço une as duas, a não
  ser que a primeira esteja vazia ou já termine em espaço ou tab, que viram esse único espaço (um
  espaço não separável é texto). As ordenações,
  `CodeCommand.SortLinesAscending` e `SortLinesDescending`, não têm tecla, como no VS Code, e rodam de
  um menu ou de uma paleta por `Execute`: ordenam sem distinguir maiúsculas de minúsculas, depois por
  unidade de código, igual nos dois alvos, o que a ordenação de uma cultura não seria. Cada operação é
  um passo de desfazer, e desfazer e refazer trazem a seleção de volta com as linhas. Uma seleção que
  termina na coluna 0 não inclui essa linha, a regra que o Tab e o ⌘/ seguem, e uma junção inclui,
  como a do VS Code.
- **Vários cursores** (*Desde 0.2.0-preview.66*): ⌥⌘↑ e ⌥⌘↓ adicionam um cursor acima ou abaixo de cada
  cursor, ⌘D seleciona a palavra no cursor e depois adiciona a próxima ocorrência inteira dela, ⇧⌘L
  seleciona todas as ocorrências, ⌥ e um clique adiciona um cursor ou tira um, e ⇧⌥ e um arrasto
  selecionam uma coluna. Todo comando passa então a valer em todos os cursores, como um passo de desfazer:
  digitar, apagar, Enter, Tab e ⌘/, as operações de linha (os cursores em linhas que se encontram movem
  como um bloco), uma colagem (uma linha para cada cursor vai uma linha para cada um, qualquer outro texto
  inteiro para todos) e uma completion aceita. Cursores que se encontram viram um, como o VS Code funde os
  seus, e o primário é o último colocado, como o do Rider: o que é trazido à vista e o que o Escape mantém.
  `Selections` lê e posiciona todos, o primário primeiro. Um método de entrada compõe no primário, e o que
  ele confirma é digitado em todos os cursores.
- **Movimento**: uma sequência de ↓ por linhas irregulares lembra a coluna de onde começou; os passos
  por palavra param onde um leitor pararia; um → simples colapsa a seleção na borda dela.
- **Desfazer**: uma sequência de digitação é **um** passo; mover o cursor termina a sequência; digitar
  sobre uma seleção é um passo só com o que a substituiu, e uma colagem é um passo próprio; uma edição
  nova mata o ramo de refazer.

### Eventos

```csharp
editor.Changed += change => { /* flag de sujo, language server, diff */ };
editor.SelectionChanged += range => { /* barra de status: Ln 12, Col 4 */ };
```

O `Changed` carrega o `CodeChange`: as edições que uma mudança fez, na ordem em que as fez, cada uma um
`CodeEdit` com intervalo, texto removido, texto inserido e a seleção de cada lado
(*Desde 0.2.0-preview.66*). Uma IDE assina
**edições, não toques de tecla**, porque uma colagem e um refactor são edições que ninguém digitou.
Desfazer e refazer também disparam as edições que fizeram (*Desde 0.2.0-preview.65*), e uma mudança sem
edições, `Replaced`, quer dizer só um documento substituído inteiro; `edit.Carry(range)` diz onde um
intervalo fica depois de uma edição, a regra pela qual os próprios problemas do editor viajam. Um comando
que edita em mais de um lugar, uma linha movida, é um passo de desfazer com várias substituições, ouvido
como uma mudança só depois de feitas todas, cada intervalo onde as anteriores deixaram o texto, como as
mudanças de conteúdo de um servidor de linguagem, e o desfazer e o refazer são ouvidos do mesmo jeito. O
documento já é o resultado da mudança quando ela é ouvida, então um ouvinte leva seus intervalos por
todas as edições antes de ler o texto, e um intervalo que ele reporta enquanto ouve a mudança fica onde
foi reportado. Uma mudança que um ouvinte faz enquanto ouve outra é feita no texto que aquela deixou, e
todo ouvinte a ouve depois dela. O `CodeHistory.Record` recebe um `CodeStep`, as edições de um passo e todas as seleções de cada lado delas, e o `Undo` e o `Redo` devolvem as substituições que fizeram e as seleções que repuseram (*Desde 0.2.0-preview.66*). O texto inserido é o texto que o documento guarda, com as linhas quebradas onde o documento as
quebra: uma colagem que tinha CR ou CRLF chega com LF, e o desfazer depois dela restaura o documento
exatamente.

## Pontos de extensão para uma IDE

Estes são contratos que o **app** implementa; o trabalho do editor é posicionar o que eles devolvem.

```csharp
public interface ICodeCompletionProvider
{
    IReadOnlyList<char> TriggerCharacters => [];
    Task<CodeCompletionList> CompleteAsync(CodeDocument document, CodePosition position,
        CodeCompletionContext context, CancellationToken cancellation);
    Task<CodeCompletionItem> ResolveAsync(CodeCompletionItem item, CancellationToken cancellation) =>
        Task.FromResult(item);
}

public interface ICodeDiagnosticProvider { Task<IReadOnlyList<CodeDiagnostic>> DiagnoseAsync(…); }
public interface ICodeHoverProvider   { Task<CodeHover?> HoverAsync(…); }
public interface ICodeSignatureProvider { Task<CodeSignatureHelp?> SignatureHelpAsync(…); }
public interface ICodeFoldProvider    { Task<IReadOnlyList<CodeFold>> FoldsAsync(…); }
```

Assíncronos porque a resposta normalmente cruza uma fronteira de processo, e um editor que bloqueia
nela é um editor que engasga. O `IndentationFoldProvider` é o provedor de dobras padrão: ele funciona
para toda linguagem, incluindo aquelas para as quais ninguém escreveu um parser.

Dados que um app entrega por frame:

| Tipo | Para |
|---|---|
| `CodeDiagnostic` | A onda sob o código, a marca na calha, a mensagem do cartão **e** a linha na lista de problemas. Um record, `Range` + `Severity` + `Message` (+ `Code`, `Source`). Veja [Problemas e o cartão](#problemas-e-o-cartão). |
| `CodeDecoration` | Qualquer marca extra sobre um intervalo: resultados de busca, o símbolo sob o cursor, uma chave casada, um trecho de diff. `Highlight`/`Squiggle`/`Outline`/`Strike`. |
| `CodeGutterMarker` | Breakpoints, status do git, a instrução em que um depurador parou. |

## Completion

*Desde **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="sealed class CodeCompletion" src="src/eQuantic.UI.Code" -->

`CodeEditorController.Completion` é a completion do editor: os provedores que ele consulta, e a lista
enquanto uma está aberta, como um modelo que um teste dirige com teclas e que qualquer host desenha. O
`CodeEditor` desenha a lista ([abaixo](#a-lista-que-o-codeeditor-desenha)); uma IDE que desenha a sua
lê `IsOpen`, `IsLoading`, `Items`, `Selected` e `Start`, e escuta `Changed`.

```csharp
var editor = new CodeEditorController(source, CodeLanguages.CSharp);
editor.Completion.Providers.Add(languageService);                   // o que uma IDE sabe
editor.Completion.Providers.Add(new CodeKeywordCompletionProvider()); // as palavras da própria linguagem
editor.Completion.Providers.Add(new CodeWordCompletionProvider());    // as palavras que já estão no arquivo
```

Um controller começa **sem** provedor, e sem nenhum nenhuma lista abre e nenhuma tecla vai para uma:
uma lista que nada desenha nunca pode tomar o Enter. O `CodeEditor` entrega ao seu controller as
palavras da linguagem e as do documento, a menos que lhe digam outra coisa (`Completions`).

O `CodeWordCompletionProvider` responde antes de a tecla voltar, então lê primeiro as linhas mais
perto do cursor, e não mais que 50.000 caracteres delas, a própria linha do cursor em volta do cursor:
uma palavra começada custa o mesmo num arquivo de qualquer tamanho, e o que um arquivo longo (ou uma
linha minificada) deixa de fora é o que fica mais longe da palavra que está sendo digitada.

### Quando ela consulta

Uma lista consulta os seus provedores **uma vez**, quando uma palavra começa, e filtra o que eles
responderam a cada tecla depois disso, aqui e na hora: um serviço de linguagem é consultado por
palavra, nunca por tecla.

| O quê | Consulta | Para a palavra que começa |
|---|---|---|
| Um dos `TriggerCharacters` de um provedor (o `.` depois de um nome) | só esse provedor | depois do caractere |
| Uma palavra começada ao digitar, fora de um comentário ou de uma string, e que não é um número | todos os provedores | no início da palavra |
| ⌃Space (Ctrl+Space no Windows e no Linux) | todos os provedores | na palavra antes do cursor, ou no cursor |

Um provedor que responde `IsIncomplete` é consultado de novo sempre que a palavra muda, com o gatilho
`Incomplete`; os outros guardam as suas respostas enquanto a palavra cresce. Uma resposta completa vale para
as palavras que estendem a palavra pedida, e só para elas: quando o cursor volta para antes dessa palavra, o
provedor é consultado de novo pela palavra como ela está, com o gatilho com que a lista abriu. Uma resposta que chega depois que a sua palavra foi
deixada, ou depois de um pedido mais novo, é descartada, e o token do seu pedido é cancelado. Uma
resposta que termina em outra thread é aplicada na thread de UI, como o `SetState` é.

Cada provedor responde por conta própria (*Desde 0.2.0-preview.66*). Cada resposta aparece quando
chega, listada na ordem de `Providers` qualquer que seja a ordem em que as respostas chegam, e a
entrada selecionada continua selecionada. A lista só fecha por falta de entradas depois que todos os
provedores consultados responderam, e `IsLoading` é verdadeiro enquanto algum ainda não respondeu.
Consultar um provedor de novo, depois de uma resposta `IsIncomplete`, cancela o pedido dele e nenhum
outro, então a resposta de um provedor lento ainda chega. Uma resposta incompleta é pedida de novo quando a palavra não é mais aquela para a qual o seu
provedor foi consultado por último, então um pedido ainda pendente para uma letra já apagada também é
substituído, e uma resposta que retira todas as entradas que o seu provedor ofereceu as tira ao
chegar, mesmo com outro provedor ainda sem responder. `Changed` avisa que uma lista abriu depois que
os seus pedidos saíram, então `IsLoading` já diz isso.

### As teclas, enquanto uma lista aparece

| Tecla | Faz |
|---|---|
| ↓ ↑ | Percorrem a lista, dando a volta da última entrada para a primeira. Com uma entrada só, movem o cursor. |
| PageDown PageUp | Uma página (`PageSize`), parando em cada ponta. |
| Tab | Aceita a entrada selecionada. |
| Enter | Aceita quando isso muda o texto; uma palavra digitada por inteiro termina a sua linha em vez disso. |
| Escape | Fecha a lista, e só a lista: a armadilha do Tab continua armada e um diálogo em volta do editor continua aberto. |
| Um caractere de commit (`CommitCharacters`) | Aceita, e depois digita o caractere: `Console.` pega `Console` e segue para os seus membros. |

Qualquer outra tecla, o ⌃Space e as da própria lista entre elas, arma de novo a armadilha do Tab:
depois de Escape, ⌃Space e Escape, o Tab ainda indenta.

Aceitar escreve sobre a palavra digitada, ou sobre o intervalo do próprio provedor (`Replacing`), cujo
fim guarda a sua distância do fim da linha: o que é digitado ou apagado no cursor o move, e um
movimento do cursor não. Deixa o cursor depois do texto, e é um passo de desfazer. A lista fecha quando o cursor deixa a palavra (outra linha, antes do seu início, uma
seleção, um caractere que termina uma palavra), quando o editor perde o teclado e quando o seu
documento é trocado.

### Ordenação

`CodeFuzzyMatch` é o filtro, e é público para qualquer outra coisa que estreita enquanto alguém
digita: os caracteres do padrão em ordem, sem ligar para maiúsculas, o primeiro onde uma parte da
palavra começa (`bc` acha `BarChart`, `col` acha `Column`, `lum` não acha nada), e o melhor jeito de
pôr um sobre o outro, uma sequência acima dos mesmos caracteres separados. Casamentos iguais vão pelo
`SortText` do provedor, depois pelo rótulo. Entre os melhores casamentos, uma entrada que um provedor
marca com `Preselect` é a selecionada. Dois provedores que oferecem a mesma entrada (um rótulo, um
texto inserido) a listam uma vez, como a cópia do primeiro provedor que casa com a palavra. Uma entrada
que insere um snippet é outra entrada que não a que insere texto, então o `for` da linguagem e um
snippet chamado `for` aparecem os dois.

### Escrevendo um provedor

```csharp
public sealed class ColumnNames(IReadOnlyList<string> columns) : ICodeCompletionProvider
{
    public Task<CodeCompletionList> CompleteAsync(CodeDocument document, CodePosition position,
        CodeCompletionContext context, CancellationToken cancellation) =>
        Task.FromResult(new CodeCompletionList(
            columns.Select(name => new CodeCompletionItem(name, CodeCompletionKind.Field)).ToList()));
}
```

Os contratos são os do Language Server Protocol, tipados, então um cliente LSP é um adaptador: o
gatilho `Typing` do contexto é o `Invoked` do LSP, `IsIncomplete` o seu `isIncomplete`, `Replacing` o
seu intervalo de edição, `ResolveAsync` o seu `completionItem/resolve`, e o token o seu
`$/cancelRequest`. `CodeCompletionKind` tem todos os tipos que o LSP tem.

A falha de um provedor é dele: um que lança exceção, cuja resposta falha, ou cujo callback no token
lança quando a lista o cancela (uma conexão que caiu) é reportado por `Failed`, e a lista segue com o
que os outros ofereceram. Nenhuma tecla falha por causa dele. Uma `OperationCanceledException` é o
cancelamento do próprio pedido só quando a lista o cancelou, e a falha do provedor nos outros casos.

### Snippets

*Desde **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="class CodeSnippet" src="src/eQuantic.UI.Code" -->

Uma entrada pode inserir um snippet: texto com paradas de tabulação, escrito na sintaxe de snippets do
Language Server Protocol, em que são escritos os snippets do VS Code e os itens de todo servidor de
linguagem. `CodeSnippet.Parse` lê essa sintaxe e nunca falha: o que não é sintaxe é texto, como o VS Code lê.

| Sintaxe | O que é |
|---|---|
| `$1`, `${1}` | uma parada |
| `${1:nome}` | um placeholder, selecionado quando a parada é alcançada; placeholders se aninham |
| `${1\|um,dois\|}` | uma escolha: as opções aparecem como lista na parada |
| `$0` | a parada final; sem ela, o fim do snippet |
| uma parada escrita duas vezes | um espelho, digitado junto com a parada |
| `$TM_SELECTED_TEXT`, `$TM_CURRENT_LINE`, `$TM_CURRENT_WORD`, `$TM_LINE_INDEX`, `$TM_LINE_NUMBER` | as variáveis; `${NOME:padrão}` dá um valor padrão a uma, e uma desconhecida vira um placeholder com o próprio nome |

```csharp
// Uma entrada que insere um, do provedor do próprio app ou do adaptador de um servidor de linguagem:
new CodeCompletionItem("for", CodeCompletionKind.Snippet)
{
    Snippet = CodeSnippet.Parse("for (var ${1:i} = 0; $1 < ${2:count}; $1++)\n{\n\t$0\n}"),
};

// Snippets com nome, como um arquivo de snippets do VS Code os lista:
editor.Completion.Providers.Add(new CodeSnippetCompletionProvider(
[
    new CodeSnippetDefinition("for", "for (var ${1:i} = 0; $1 < ${2:count}; $1++)\n{\n\t$0\n}", "A loop"),
]));

// Um comando do próprio app, o botão de uma barra de ferramentas:
editor.InsertSnippet(CodeSnippet.Parse("Console.WriteLine($1);$0"));
```

Depois de inserido, um snippet é uma sessão, `editor.Snippet`, como a do VS Code:

- Tab vai para a próxima parada e ⇧Tab para a anterior, com todo lugar onde a parada está escrita
  selecionado junto: um espelho é um cursor, então o que se digita na parada é digitado em cada um. Chegar
  à parada final encerra a sessão, e Escape, um undo ou um cursor que sai do snippet também. ⇧Tab na primeira parada
  desindenta.
- A parada onde os cursores estão inclui o que é digitado nas bordas dela, e as outras não: digitar no fim
  de `${1:a}` ao lado de `$2` aumenta a primeira e deixa a segunda depois do que foi digitado.
- Uma parada aninhada num placeholder sobre o qual se digitou desaparece.
- Uma escolha mostra as opções como lista na parada, todas enquanto o placeholder está selecionado, e a
  escolhida é escrita em todo lugar onde a parada está escrita.
- Com vários cursores, uma cópia entra em cada um, e uma parada é digitada em todas as cópias de uma vez.
- Toda linha depois da primeira recebe a indentação da linha onde o snippet é inserido, e um tab no início
  de uma linha é o passo de indentação da linguagem.
- Os placeholders são realçados com o tom informativo do tema, na web e no Photon.

Um adaptador LSP mapeia um item cujo `insertTextFormat` é `Snippet` para `Snippet = CodeSnippet.Parse(insertText)`.
Uma transformação (`${1/(.*)/${1:/upcase}/}`) é lida e descartada: a parada entra como entraria sem ela.

### A lista que o `CodeEditor` desenha

*Desde **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="ICodeCompletionProvider>? Completions" src="src/eQuantic.UI.Components" -->

Enquanto a completion mostra uma lista, o `CodeEditor` a desenha na palavra que ela completa, pela
superfície do código e nas coordenadas do próprio código, então a lista se move com o código quando o
código rola.

```csharp
new CodeEditor(source, "csharp")
{
    Height = SizeValue.Fill,
    // De onde ele completa, nesta ordem. Null, o padrão, são as palavras da linguagem e as do
    // documento; uma lista vazia é nenhuma completion.
    Completions = [languageService, new CodeKeywordCompletionProvider(), new CodeWordCompletionProvider()],
}
```

Um editor somente leitura não completa nada, seja o que for que lhe derem, e tornar um editor
somente leitura fecha a lista que ele mostra e descarta uma resposta ainda a caminho. O editor
entrega os provedores ao seu controller uma vez, e de novo só quando a lista traz outros provedores
(inclusive uma lista que o pai mudou no lugar), então um pai que reconstrói com os mesmos não muda
nada, e uma lista que já está aparecendo segue com os provedores a que foi pedida. Ele só tira o que
pôs: um provedor que a app acrescentou ao próprio `Editor.Completion.Providers` fica ao lado deles.

- **Onde ela fica.** Uma linha abaixo da palavra, com os rótulos alinhados com o que foi digitado.
  Quando uma página de linhas não cabe abaixo dentro do viewport do editor e cabe acima, ela fica acima
  da linha; quando nenhum dos lados comporta uma página, ela fica no lado com mais espaço e mostra
  tantas linhas quantas couberem, nunca menos de uma. A borda direita fica dentro do viewport. Um
  editor que abraça o código tem a altura do código como viewport, então um editor de duas linhas
  mostra uma lista curta; o código de um editor limitado preenche o viewport, então um arquivo curto
  num painel alto tem o espaço do painel.
- **O que uma linha diz.** As linhas são as do próprio código, a altura de linha do editor na sua
  fonte de código: o tipo da entrada como uma letra, na cor que o código dá ao que ela nomeia, o
  rótulo com o que a palavra casou na cor de destaque, e o detalhe, esmaecido. A entrada selecionada
  fica realçada, e a documentação dela aparece abaixo da lista (acima, quando a lista fica acima da
  linha) assim que o provedor a resolve, em até quatro linhas de texto simples. Ela ocupa o espaço
  que as linhas deixam desse lado e nada mais, tantas linhas dela quantas couberem ou nenhuma: as
  linhas da lista nunca cedem a ela, então a lista não pula quando a seleção passa entre entradas
  com e sem documentação. Uma linha mais longa que a lista corta primeiro o detalhe e depois o
  rótulo, cada um terminando em reticências, contando as células que a grade do código dá a cada
  caractere (um caractere largo ou um emoji ocupa duas) e nunca cortando dentro de um, e o nome dela
  para a tecnologia assistiva guarda os dois inteiros.
- **Uma página.** A lista mostra até doze linhas e constrói só essas, a primeira seguindo a seleção
  quando ela passa de qualquer ponta. PageUp e PageDown andam pelas linhas mostradas, e uma marca à
  direita diz onde a página está no todo.
- **Um toque** numa linha a aceita, e o teclado fica no código (`Pressable.CanRequestFocus`). Um toque
  na lista que nenhuma linha pega não move cursor nenhum.
- **Tecnologia assistiva.** Na web a lista é o listbox do input do código: enquanto ela aparece, o
  input diz `aria-autocomplete="list"`, nomeia a lista em `aria-controls` e a opção
  selecionada em `aria-activedescendant`. No Photon as linhas são anunciadas como opções depois do
  campo de código, a selecionada como selecionada.

| Letra | Tipos |
|---|---|
| `m` | método, função, construtor |
| `v` | campo, variável |
| `p` | propriedade |
| `e` | evento |
| `C` `S` `I` `E` `T` `N` | classe, struct, interface, enum, parâmetro de tipo, módulo |
| `c` | constante, membro de enum |
| `#` | valor, unidade, cor |
| `k` | palavra-chave |
| `s` | snippet |
| `o` | operador |
| `r` `f` `d` | referência, arquivo, pasta |
| `a` | texto (uma palavra do documento) |

Cercado, de propósito: a roda do mouse sobre a lista rola o código e não a lista, que as setas e as
teclas de página percorrem; e a documentação é texto simples até o cartão de hover renderizar
Markdown.

## Problemas e o cartão

*Desde **0.2.0-preview.65***  <!-- eq:since 0.2.0-preview.65 symbol="class CodeDiagnostics" src="src/eQuantic.UI.Code" -->

Um editor mostra os problemas do seu código e explica aquilo sobre o que o ponteiro repousa. Duas
sessões no controller os guardam, como a completion é uma: `CodeEditorController.Diagnostics`
(`CodeDiagnostics`) e `CodeEditorController.Hover` (`CodeHoverSession`), dirigidas por teclas, texto e
ponteiros num teste sem tela. O `CodeEditor` desenha as duas.

```csharp
new CodeEditor(source, "csharp")
{
    Height = SizeValue.Fill,
    Diagnostics = lastBuild.Problems,      // o que o app sabe: a saída de um build, uma análise
    DiagnosticProviders = [_analyzer],     // consultados enquanto o texto muda
    HoverProviders = [_languageService],   // o que explica o código
}
```

### Os problemas

- **Duas fontes, uma lista.** Os problemas que o app reporta (`Diagnostics`, ou `Report` na sessão) e
  a última resposta de cada provedor aparecem juntos, na ordem do documento, o pior primeiro entre os
  que começam juntos. Um relatório substitui só o que o app reportou antes, e uma resposta só o que
  aquele provedor respondeu antes. Um pai que reconstrói com outros problemas os entrega ao editor que
  a sua posição mantém; os mesmos problemas de novo não mudam nada.
- **Consultados quando a digitação pausa.** Uma edição reinicia uma espera de `Delay` (500 ms); quando
  ela termina, todo provedor é consultado sobre o documento como ele está. Um pedido sai por vez: a
  edição seguinte cancela o token dele, e uma resposta que chega depois de uma edição mais nova é
  descartada, tenha o provedor respeitado o token ou não. `Check()` consulta na hora, o que o editor
  faz quando os provedores lhe são entregues. Um provedor que lança uma exceção dispara `Failed`, e os
  problemas dos outros continuam aparecendo.
- **Um problema viaja com o texto de que trata.** Toda edição carrega cada problema através dela no momento em que o documento a recebe, desfazer e refazer incluídos, até que quem o reportou reporte de novo: texto digitado antes dele o
  move, texto digitado logo antes ou logo depois dele não está nele, e uma reescrita do seu texto
  continua coberta por ele. Um documento substituído inteiro descarta todos. Um problema reportado a qualquer momento descreve o texto como ele está então, inclusive um que um ouvinte reporta enquanto ouve uma mudança (*Desde 0.2.0-preview.66*). `CodeEdit.Carry(range)` é
  a mesma regra, pública, para qualquer outra coisa que uma IDE mantenha sobre o texto.
- **Desenhado na sua severidade.** Um erro, um aviso e uma informação são uma onda sob o intervalo, na
  cor destrutiva, na de aviso e na de informação; uma dica são três pontos sob os primeiros caracteres,
  esmaecidos (`CodeDecorationKind.Dots`). Um problema sem largura é desenhado sob o caractere onde ele
  está. A calha marca cada linha que tem um erro ou um aviso, o pior decidindo, a não ser que o
  marcador do próprio app esteja nessa linha.
- **F8 e Shift+F8** põem o cursor no início do problema seguinte ou do anterior, dando a volta em
  qualquer ponta, e mostram o cartão dele. Elas são do editor só enquanto ele tem um problema.
- **Só uma mudança é anunciada.** `Changed` dispara quando os problemas diferem dos que estavam lá. Um
  provedor é conhecido pela referência, como um controller é, então guarde-o num campo: um criado no
  `Build` é um provedor novo a cada build, e é consultado de novo na hora.

```csharp
public sealed class TodoFinder : ICodeDiagnosticProvider
{
    public Task<IReadOnlyList<CodeDiagnostic>> DiagnoseAsync(CodeDocument document,
        CancellationToken cancellation)
    {
        var found = new List<CodeDiagnostic>();
        for (var line = 0; line < document.LineCount; line++)
        {
            var at = document.Line(line).IndexOf("TODO", StringComparison.Ordinal);
            if (at < 0) continue;
            found.Add(new CodeDiagnostic(new CodeRange(new CodePosition(line, at), new CodePosition(line, at + 4)),
                "Something is left to do.", CodeDiagnosticSeverity.Information) { Source = "todo" });
        }
        return Task.FromResult<IReadOnlyList<CodeDiagnostic>>(found);
    }
}
```

### O cartão

- **Um ponteiro em repouso.** Repousar sobre um caractere por `Delay` (300 ms, o
  `editor.hover.delay` do VS Code) mostra o cartão da palavra sob ele, ou do problema sob ele fora de
  qualquer palavra. Um ponteiro que passa não consulta nada, e um que arrasta também não. Depois do fim
  de uma linha, na calha e abaixo da última linha o ponteiro não está sobre caractere nenhum, e um
  cartão que ele mostrou fecha.
- **O que ele traz.** Os problemas reportados onde ele foi pedido, o pior primeiro, cada um com a marca
  da sua severidade, a mensagem e, esmaecidos, a origem e a regra; depois o que os provedores
  responderam, uma assinatura na fonte do código e o texto dela, na ordem de `Providers`. Ele aparece
  assim que há algo para mostrar e cresce conforme chegam as respostas seguintes; uma resposta para uma
  palavra que o ponteiro deixou é descartada. Os problemas são os que estão ali agora: um reportado
  depois que o cartão apareceu entra nele, e um retirado sai dele, e o cartão fecha quando nada sobra.
- **Onde ele fica.** Acima da linha que explica, com a borda esquerda na da palavra, e abaixo da linha
  quando a vista não tem espaço acima; dentro da vista na horizontal, por mais que o código deslize.
  Ele é tão largo quanto a sua linha mais longa, até 80 colunas e a vista, e cada texto quebra em no
  máximo oito linhas.
- **Como ele fecha.** Ele fica enquanto o ponteiro está na palavra ou no próprio cartão: um ponteiro
  no cartão é do cartão, e um toque ali não move cursor nenhum. Ele fecha quando o ponteiro repousa em
  outro lugar ou sai do editor, com Escape (que o cartão pega antes de qualquer coisa ao redor do
  editor, levando junto uma lista pedida que ainda não apareceu), com um toque no código, e quando a lista de completion abre: uma coisa por vez fica sobre o
  cursor.
- **O teclado.** ⌘K ⌘I (Ctrl+K Ctrl+I) mostra o cartão do cursor na hora, e F8 o cartão do problema
  para onde foi. Um cartão que o teclado pediu fica enquanto o ponteiro passa, fecha quando o cursor se
  move ou o texto muda, e é uma live region polida nos dois alvos, então um leitor de tela diz o que a
  tecla trouxe; um cartão que o ponteiro pediu não é, porque um ponteiro em repouso não pede a ninguém
  que fale.

```csharp
public sealed class Summaries(IReadOnlyDictionary<string, string> summaries) : ICodeHoverProvider
{
    public Task<CodeHover?> HoverAsync(CodeDocument document, CodePosition position,
        CancellationToken cancellation)
    {
        var word = document.WordAt(position);
        var name = document.TextIn(word);
        return Task.FromResult(summaries.TryGetValue(name, out var text)
            ? new CodeHover(word, text) { Signature = $"class {name}" }
            : null);
    }
}
```

O cartão é uma nota da superfície do código (`CodeSurface.Notes`), desenhada sobre o código e o cursor
nas coordenadas do próprio código, como a lista de completion são as opções dela, então ele se move
com o código. A tela `/code` do sample do dashboard tem os dois: um campo escrito errado é um erro, e
corrigi-lo tira a onda dele.

Cercado, de propósito: o cartão não pega o teclado, então uma resposta longa é cortada em vez de
rolada; o texto dele é simples até ele renderizar Markdown; e o painel de problemas de uma IDE é do
próprio app, sobre `Diagnostics.Items` e `Diagnostics.Changed`.

## Ajuda de assinatura

*Desde **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="class CodeSignatureHelpSession" src="src/eQuantic.UI.Code" -->

Enquanto uma chamada é escrita, um painel sobre a linha do cursor mostra a assinatura chamada e marca
o argumento em que o cursor está, como as dicas de parâmetro do VS Code.
`CodeEditorController.SignatureHelp` (`CodeSignatureHelpSession`) o guarda, conduzido por teclas e
texto num teste sem tela, e o `CodeEditor` o desenha.

```csharp
new CodeEditor(source, "csharp")
{
    Height = SizeValue.Fill,
    SignatureProviders = [_languageService],   // what explains the calls
}
```

- **Quando ele abre.** Digitar um dos `TriggerCharacters` de um provedor (`(` por padrão) consulta todos os provedores, como o VS Code faz (o caractere diz quando consultar, e
  cada provedor lê a chamada por conta própria), e ⇧⌘Space (Ctrl+Shift+Space) consulta todos os provedores no cursor. Um
  editor sem provedor não toma nenhuma das duas teclas e não consulta nada.
- **Enquanto ele aparece.** Cada edição e cada movimento do cursor consultam de novo depois de `Delay`
  (120 ms, o do VS Code), e um dos `RetriggerCharacters` de um provedor (`,` por padrão) consulta na
  hora. Há um pedido de cada vez, e uma resposta que chega depois de um mais novo é descartada. Todos os
  provedores são consultados ao mesmo tempo, e o painel mostra a primeira resposta, na ordem de
  `Providers`, que traz uma assinatura, então um provedor lento não segura nenhum outro. Um provedor que
  lança uma exceção dispara `Failed`.
- **O provedor decide.** A resposta dele (`CodeSignatureHelp`) diz qual assinatura vale
  (`ActiveSignature`) e em que argumento o cursor está (`ActiveParameter`, ou o de uma assinatura), um
  argumento nomeado incluído; o editor não conta vírgulas. Uma resposta sem assinatura fecha o painel, e
  é assim que ele fecha quando o cursor sai da chamada. O `CodeSignatureContext` diz por que o provedor
  foi consultado (`Trigger`, `Character`), se um painel aparece (`IsRetrigger`) e o que ele mostra
  (`Active`).
- **As teclas.** Com mais de uma assinatura, ↓ e ↑ percorrem as assinaturas, dando a volta nas pontas,
  e ⌥↓ e ⌥↑ (Alt+↓, Alt+↑) fazem o mesmo ao lado de uma lista de completion, que fica com as setas simples enquanto listar mais de uma
  entrada, como a do VS Code. A escolha vale enquanto a chamada tiver o mesmo número de assinaturas. Com uma assinatura
  só, ou enquanto um cartão esconde o painel, as setas movem o cursor e ⌥↑ e ⌥↓ as linhas
  (*Desde 0.2.0-preview.66*). Escape fecha o painel, depois de
  uma lista e de um cartão, que ele fecha primeiro, levando junto uma lista pedida que ainda não
  apareceu, e o Tab continua indentando. O teclado saindo, outro documento e os provedores sendo retirados também o fecham.
- **Onde ele fica.** Acima da linha do cursor, com a borda esquerda no cursor, e abaixo da linha quando
  a vista não tem espaço acima. Com uma lista de completion aberta, ele fica do outro lado da linha,
  para os dois aparecerem, e não é desenhado quando esse lado não tem espaço. Um cartão de hover o
  esconde sem fechá-lo.
- **O que ele mostra.** O rótulo da assinatura na fonte do código, o argumento em que o cursor está na
  cor de destaque (o rótulo de cada parâmetro encontrado no da assinatura, em ordem e como palavra
  inteira) e, com sobrecargas, qual aparece de quantas (`2/3`); depois o rótulo e a documentação do
  parâmetro; depois a documentação da assinatura. Ele é uma live region polida nos dois alvos.

```csharp
/// <summary>The calls to Add, in miniature: a real app hands its language service.</summary>
public sealed class AddCalls : ICodeSignatureProvider
{
    private static readonly CodeSignature Add = new("void Add(decimal amount, string note)")
    {
        Documentation = "Adds an amount to the total.",
        Parameters =
        [
            new CodeSignatureParameter("decimal amount") { Documentation = "More than zero." },
            new CodeSignatureParameter("string note"),
        ],
    };

    public Task<CodeSignatureHelp?> SignatureHelpAsync(CodeDocument document, CodePosition position,
        CodeSignatureContext context, CancellationToken cancellation)
    {
        var text = document.Line(position.Line);
        var before = text[..Math.Min(position.Column, text.Length)];
        var open = before.LastIndexOf("Add(", StringComparison.Ordinal);
        // Outside a call to Add, or past its closing parenthesis: no signature, and the panel closes.
        if (open < 0 || before.IndexOf(')', open) >= 0) return Task.FromResult<CodeSignatureHelp?>(null);
        var argument = before[open..].Count(c => c == ',');
        return Task.FromResult<CodeSignatureHelp?>(new CodeSignatureHelp([Add]) { ActiveParameter = argument });
    }
}
```

O painel é uma nota da superfície do código, como o cartão, então ele se move com o código. A tela
`/code` do sample do dashboard explica as chamadas do livro-caixa (`LedgerSignatures`), e lê uma string, um caractere ou um comentário
pelos tokens de C# do próprio SDK (`CodeHighlighter.TokensFor`), onde uma vírgula ou um parêntese não
separa nada: digite `Add(` nela, ou `new Invoice(`.

Cercado, de propósito: a documentação é texto simples até o painel renderizar Markdown; um parâmetro é
o seu rótulo, encontrado no da assinatura, onde o LSP também aceita os offsets do rótulo, que um
adaptador transforma no texto que eles cobrem; e as sobrecargas são percorridas com as teclas, sem
setas desenhadas no painel para clicar.

## Ir para uma linha, um símbolo, e voltar

*Desde **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="class CodeGoTo" src="src/eQuantic.UI.Code" -->

`⌃G` (Ctrl+G) e `⇧⌘O` (Ctrl+Shift+O) abrem um campo sobre o topo do código, como o quick input do VS Code
fica sobre o editor dele. `CodeEditorController.GoTo` (`CodeGoTo`) o guarda, dirigido por teclas e texto num
teste sem tela, e o texto dele mantém os prefixos do VS Code: `:` vai para uma linha e `@` para um símbolo,
então apagar um e digitar o outro passa de um para o outro.

- **Uma linha** é lida como o VS Code a lê: `40`, `40:5`, `40,5` ou `40#5`, um número negativo contando do
  fim, um número além de qualquer das pontas a linha mais próxima, e a coluna uma coluna visível, em que um
  tab ocupa as células até a sua parada.
- **Um símbolo** é o que os provedores de símbolos do editor declaram, achatado como o outline do VS Code o
  achata, cada um com o nome do símbolo que o contém. O que se digita os filtra: a primeira palavra contra o
  nome e as outras contra o contêiner (`@add ledger`), na ordem do mesmo comparador da completion. Sem nada
  digitado, o símbolo em que o cursor está fica selecionado, e ↑ ↓ e as teclas de página percorrem a lista.
- **O código segue o que é lido**: ele é centralizado na linha ou no símbolo, cujas linhas são realçadas, e o
  cursor fica onde estava. Enter vai até lá e devolve o teclado ao código, e Escape devolve a vista exatamente
  como estava. Um clique no código fecha o campo onde a vista está e cai onde se apontou, como um clique no
  editor do VS Code esconde o quick input.

Os símbolos vêm de `ICodeSymbolProvider`, no formato do `textDocument/documentSymbol` do LSP, então um
adaptador mapeia `range`, `selectionRange`, `kind` e a marca de obsoleto um para um:

```csharp
public sealed class Outline : ICodeSymbolProvider
{
    public Task<IReadOnlyList<CodeSymbol>> SymbolsAsync(CodeDocument document, CancellationToken cancellation) =>
        Task.FromResult<IReadOnlyList<CodeSymbol>>(
        [
            new CodeSymbol("Ledger", CodeSymbolKind.Class, wholeClass, whereItsNameIs)
            {
                Children = [new CodeSymbol("Balance", CodeSymbolKind.Method, wholeMethod, whereItsNameIs)],
            },
        ]);
}

new CodeEditor(source, "csharp") { SymbolProviders = [_outline] };   // guardado num campo, como todo provedor
```

**A lista de saltos.** Todo movimento do cursor é ouvido por `CodeEditorController.JumpList`, pelas regras do
histórico de navegação do VS Code: um movimento de dez linhas ou mais é um lugar novo, um mais perto substitui
o lugar que deixou, e um salto, uma linha ou um símbolo para onde se foi, é sempre um lugar próprio. `⌃-` e
`⌃⇧-` (Alt+← e Alt+→ no Windows e no Linux) a percorrem, um lugar fora da vista é centralizado, e cinquenta
lugares são guardados. Os lugares são levados por toda edição, como os do Rider, então uma linha inserida
acima de um não manda a volta para a linha que estava ali.

**Revelar uma posição.** `RevealInCenter(position)` e `RevealInCenterIfOutsideView(position)` trazem uma
posição para o meio da vista sem mover o cursor, como os métodos de mesmo nome do Monaco. O editor conhece a
vista em que é desenhado (`View`) e pede que ela role (`VerticalScroll`, `HorizontalScroll`), e o `CodeEditor`
entrega os pedidos às suas vistas de rolagem, que vão aonde um `ScrollView.Request` pede, uma vez por pedido:
o `ScrollController.jumpTo` do Flutter, como dado.

Fora, de propósito: os deslocamentos `::` e o agrupamento por tipo `@:`, acréscimos posteriores do VS Code; um
histórico entre documentos, que pertence a um IDE que guarda vários, como o do VS Code vive no workbench dele
e não no Monaco; e o tachado de um símbolo obsoleto, que é desenhado com a tinta atenuada até o vocabulário
ter um tachado para texto.

## Definições e referências

*Desde **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="class CodeDefinitions" src="src/eQuantic.UI.Code" -->

`F12` vai aonde o nome no cursor é definido, `⌘F12` (Ctrl+F12) aonde ele é implementado, e `⇧F12` encontra
onde ele é usado, como o VS Code os associa. `GoToDeclaration` e `GoToTypeDefinition` também são comandos, a
que o VS Code não dá tecla, para o menu de um app executar por `Execute`.

- **Uma resposta é visitada**: o cursor no início dela, a linha trazida para perto do topo da vista quando
  está fora dela (um quinto da vista acima, cinco linhas no mínimo, como o VS Code revela aonde vai), e o
  salto registrado na lista de saltos, para o `⌃-` voltar.
- **Várias são listadas** no campo de ir para, sobre o código: uma linha para cada lugar, o texto da sua linha
  com o nome marcado, e a sua linha e coluna. O lugar mais próximo do cursor é selecionado, o código é
  centralizado no selecionado e as suas linhas destacadas, o que é digitado filtra as linhas pelo texto, Enter
  vai até lá e Escape devolve a vista exatamente.
- **Nenhuma é dita** num cartão no cursor, com as palavras do VS Code ("Nenhuma definição encontrada para
  'amount'"), até o cursor se mover, o texto mudar ou uma tecla ser pressionada.
- **Na própria definição**, o `F12` encontra as referências dela, o comando alternativo do VS Code.
- **`F4` e `⇧F4` percorrem os lugares da última lista**, o seguinte e o anterior, a lista aberta ou não, cada
  um um salto. Os lugares são levados por cada edição, como os da lista de saltos, então corrigir cada uso de
  um nome, um após o outro, continua percorrendo os lugares certos.

**`⌘` sobre um nome** (Ctrl no Windows e no Linux) pergunta onde ele é definido, e quando um provedor responde,
o nome fica sublinhado e o ponteiro vira uma mão; um clique ali vai até a definição. Pressionar `⌘` com o
ponteiro parado também mostra o link, e soltá-lo, outra tecla, um arrasto, uma edição ou uma rolagem o tiram.
`⌥` e um clique continuam a acrescentar um cursor, em todos os alvos.

**Um lugar em outro documento é do app.** O editor guarda um documento, então uma definição em outro arquivo
dispara `OnOpenRequested` com o seu `CodeLocation`, e o app abre o arquivo e põe o cursor ali:

```csharp
new CodeEditor(source, "csharp")
{
    DefinitionProviders = [_names],   // kept in fields, as every provider is
    ReferenceProviders = [_names],
    OnOpenRequested = place => Open(place.Document!, place.Range.Start),
};
```

As respostas vêm de `ICodeDefinitionProvider` e `ICodeReferenceProvider`, no formato do `textDocument/definition`
do LSP (com `declaration`, `typeDefinition` e `implementation`, os quatro pedidos por um método e distinguidos
por `CodeDefinitionKind`) e do `textDocument/references`. Um `CodeLocation` é um intervalo, e o documento em que
ele está, nulo para o do próprio editor:

```csharp
public sealed class Names : ICodeDefinitionProvider, ICodeReferenceProvider
{
    public Task<IReadOnlyList<CodeLocation>> DefinitionsAsync(CodeDocument document, CodePosition position,
        CodeDefinitionKind kind, CancellationToken cancellation) =>
        Task.FromResult<IReadOnlyList<CodeLocation>>(
            [new CodeLocation(whereItIsDeclared), new CodeLocation(range) { Document = "src/Ledger.cs" }]);

    public Task<IReadOnlyList<CodeLocation>> ReferencesAsync(CodeDocument document, CodePosition position,
        CancellationToken cancellation) => Task.FromResult(everyUse);
}
```

Todos os provedores são consultados de uma vez, as respostas são juntadas na ordem do documento, cada lugar uma
vez, e uma resposta que chega depois de o cursor se mover ou de o texto mudar é descartada.
`RevealNearTopIfOutsideView(position)` é a revelação que uma definição usa, para um comando do próprio app.

Fora, de propósito: o peek do VS Code, um editor embutido entre as linhas, onde a lista pré-visualiza no
próprio editor; o código da definição num cartão enquanto o `⌘` está pressionado; abrir ao lado (`⌘⌥` e um
clique); e um histórico entre documentos, que é de um IDE que guarda vários.

## Onde um nome está, e como renomeá-lo

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class CodeRename" src="src/eQuantic.UI.Code" -->

Deixe o cursor parado num nome e todos os outros lugares em que ele está no documento ficam destacados, os que o
escrevem numa cor diferente dos que o leem. `F2` o renomeia: um campo abre embaixo do nome, com o nome selecionado
dentro dele, Enter escreve o novo em todos os lugares, e Escape deixa o texto como estava.

- **Sem um serviço de linguagem, o texto responde**: a mesma palavra, inteira e com as mesmas maiúsculas, tudo numa
  cor só. `HighlightOccurrences = false` desliga os destaques.
- **Digitar tira os destaques**, e eles voltam quando o cursor se mover de novo. As ocorrências da busca e os
  colchetes são desenhados por cima deles.
- **Renomear é um passo só de desfazer**, e `OnChanged` ouve a mudança como ouve a de uma tecla. Um nome deixado
  como estava, ou em branco, fecha o campo e não pergunta nada.
- **O que não pode ser renomeado diz por quê** num cartão no cursor, com as palavras do próprio provedor, e nada é
  escrito.
- **`F2` só é do editor quando ele pode renomear**: sem provedor, ou num editor só de leitura, a tecla segue para o
  seu app.

```csharp
new CodeEditor(source, "csharp")
{
    OccurrenceProviders = [_names],   // kept in fields, as every provider is
    RenameProviders = [_names],
    OnEditRequested = documents => Write(documents),
};
```

**As edições em outros documentos são do app.** O editor guarda um documento, então ele escreve as edições desse e
entrega as outras ao `OnEditRequested`, todas numa chamada. Sem ele essas edições se perdem, e o nome é renomeado só
neste arquivo.

As duas respostas têm o formato do LSP (`textDocument/documentHighlight`, `prepareRename` e `rename`):

```csharp
public sealed class Names : ICodeOccurrenceProvider, ICodeRenameProvider
{
    public Task<IReadOnlyList<CodeOccurrence>?> OccurrencesAsync(CodeDocument document, CodePosition position,
        CancellationToken cancellation) =>
        Task.FromResult<IReadOnlyList<CodeOccurrence>?>(
            [new CodeOccurrence(declaration, CodeOccurrenceKind.Write), new CodeOccurrence(use, CodeOccurrenceKind.Read)]);

    public Task<CodeRenameTarget?> PrepareAsync(CodeDocument document, CodePosition position,
        CancellationToken cancellation) =>
        Task.FromResult<CodeRenameTarget?>(isDeclaredHere
            ? new CodeRenameTarget(document.WordAt(position))
            : CodeRenameTarget.Refused("A name of the framework cannot be renamed."));

    public Task<CodeRenameEdits?> RenameAsync(CodeDocument document, CodePosition position, string newName,
        CancellationToken cancellation) =>
        Task.FromResult<CodeRenameEdits?>(new CodeRenameEdits(
        [
            new CodeDocumentEdit([new CodeTextEdit(declaration, newName), new CodeTextEdit(use, newName)]),
            new CodeDocumentEdit([new CodeTextEdit(elsewhere, newName)]) { Document = "src/Ledger.cs" },
        ]));
}
```

Os provedores são consultados um de cada vez, na ordem em que você os deu, e o primeiro que responde é o que vale.
Nulo diz "não é meu" e deixa o nome para o seguinte. Uma resposta que chega depois de o cursor sair do nome, ou de o
texto mudar, é descartada, e edições que se sobrepõem ou ficam fora do documento não escrevem nada.

Um editor seu sobre um `CodeEditorController` conduz as mesmas duas sessões. Ele diz que as desenha
(`editor.Occurrences.Enabled`, `editor.Rename.HasField`), lê `editor.Occurrences.Items`, e chama
`editor.Rename.Start()`, `Accept()` e `Close()`.

## O que dá para fazer no cursor

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class CodeActions" src="src/eQuantic.UI.Code" -->

Uma lâmpada fica ao lado da linha do cursor quando o seu serviço de linguagem tem algo a oferecer ali. Um toque nela, ou
`⌘.` (Ctrl+. nos outros sistemas), lista as ações, com as correções primeiro, e a que você escolher é escrita como um
passo só de desfazer.

- **O teclado continua no código**: ↑ e ↓ percorrem a lista, Enter executa a ação e Escape fecha a lista. Qualquer
  outra tecla também a fecha, e faz o que sempre faz.
- **Uma ação que não pode ser executada fica apagada e diz por quê**, e as setas passam por cima dela.
- **`⌘.` sem nada a oferecer diz isso**, num cartão no cursor.
- **A lâmpada nunca cobre o código.** Ela ocupa a indentação da linha, ou o mesmo lugar numa linha ao lado em que nada
  está escrito, ou o fim da linha. Quando nenhum desses lugares está à vista ela não é desenhada, e `⌘.` continua
  respondendo.
- **`⌘.` só é do editor quando há quem responda**: sem provedor, ou num editor só de leitura, a tecla segue para o seu
  app.

```csharp
new CodeEditor(source, "csharp")
{
    ActionProviders = [_fixes],       // kept in fields, as every provider is
    FormattingProviders = [_format],
    OnEditRequested = documents => Write(documents),
};
```

Um provedor responde com `CodeAction`s, no formato do LSP (`textDocument/codeAction` e `codeAction/resolve`):

```csharp
public sealed class Fixes : ICodeActionProvider
{
    public Task<IReadOnlyList<CodeAction>> ActionsAsync(CodeActionRequest request, CancellationToken cancellation)
    {
        var actions = new List<CodeAction>();
        foreach (var problem in request.Problems)   // what is reported under the caret or the selection
            if (problem.Code == "CS0103")
                actions.Add(new CodeAction("Change to '_amounts'")
                {
                    Kind = CodeActionKind.QuickFix,
                    IsPreferred = true,
                    Edits = [new CodeDocumentEdit([new CodeTextEdit(problem.Range, "_amounts")])],
                });
        actions.Add(new CodeAction("Extract method")
        {
            Kind = CodeActionKind.Extract,
            DisabledReason = request.Range.IsEmpty ? "Select the statements first" : null,
            Data = request.Range,                   // yours, handed back to ResolveAsync
        });
        return Task.FromResult<IReadOnlyList<CodeAction>>(actions);
    }

    public async Task<CodeAction> ResolveAsync(CodeAction action, CancellationToken cancellation) =>
        action with { Edits = await ExtractAsync((CodeRange)action.Data!, cancellation) };
}
```

Todos os provedores são consultados de uma vez, sempre que o cursor para, e a lista junta o que eles respondem: as
correções, depois as ações dos outros tipos, e dentro de um tipo as preferidas primeiro. Então deixe o que custa caro
para o `ResolveAsync`, que só é chamado para uma ação escolhida sem `Edits` e sem `Run`. `Trigger` diz se a pessoa pediu
(`Invoked`) ou se o cursor apenas parou (`Automatic`), então uma ação que não merece a lâmpada pode esperar o pedido.

`Run` é o que o seu app faz depois que as edições são escritas: criar um arquivo, ou mandar um comando de volta ao seu
servidor. As edições em outros documentos vão para o `OnEditRequested`, como as de renomear, e edições que se sobrepõem ou
ficam fora do documento não escrevem nem executam nada.

Um editor seu sobre um `CodeEditorController` conduz a mesma sessão. Ele diz que a desenha (`editor.Actions.Enabled`), lê
`IsOffering`, `Items`, `IsOpen` e `Selected`, e chama `Show()`, `Open()`, `Accept()` e `Close()`.

## Formatar o código

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class CodeFormatting" src="src/eQuantic.UI.Code" -->

`⇧⌥F` (Shift+Alt+F) formata o documento, e `⌘K ⌘F` (Ctrl+K Ctrl+F) a seleção, ou a linha do cursor quando nada está
selecionado. Cada um é um passo só de desfazer, e as teclas só são do editor quando ele tem um formatador e pode ser
escrito.

O formatador é seu: um servidor de linguagem, o Roslyn, ou uma ferramenta de linha de comando.

```csharp
public sealed class Format : ICodeFormattingProvider
{
    public async Task<IReadOnlyList<CodeTextEdit>?> FormatAsync(CodeFormattingRequest request,
        CancellationToken cancellation)
    {
        if (request.Range is not null) return null;   // this one formats whole documents only
        var document = request.Document;
        var text = await FormatterAsync(document.Text, request.IndentWidth, cancellation);
        var last = document.LineCount - 1;
        var whole = new CodeRange(new CodePosition(0, 0), new CodePosition(last, document.Line(last).Length));
        return [new CodeTextEdit(whole, text)];
    }
}
```

- **Responda o texto inteiro formatado de novo, se é isso que o seu formatador dá.** O editor escreve só o que muda, então
  cada cursor continua no seu código, as dobras continuam dobradas e a vista não se mexe.
- **Uma lista vazia diz que o texto já está formatado**, e não deixa nada para desfazer. Nulo diz que não é seu para
  formatar, e o provedor seguinte é consultado: eles são consultados um de cada vez, e o primeiro que responde é o que
  vale.
- **Uma resposta sobre um texto que mudou desde então é descartada.**

Para formatar ao salvar, chame `editor.Formatting.Format()` num controlador seu, e salve quando o `Changed` dele disser que
`IsFormatting` acabou.

## Um nome na cor do que ele é

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class CodeSemanticTokens" src="src/eQuantic.UI.Code" -->

A gramática do editor colore um nome pelo jeito como ele é escrito: uma maiúscula é um tipo, e um nome antes de um
parêntese é uma função. Um serviço de linguagem sabe o que cada nome é. Entregue o seu, e um tipo, um método, uma
propriedade e um parâmetro se distinguem num relance, na web e no Photon.

```csharp
new CodeEditor(source, "csharp")
{
    SemanticTokenProviders = [_meanings],   // kept in a field, as every provider is
};
```

Um provedor responde onde cada nome está e o que ele é, como o `textDocument/semanticTokens` do LSP:

```csharp
public sealed class Meanings : ICodeSemanticTokenProvider
{
    public async Task<IReadOnlyList<CodeSemanticToken>?> TokensAsync(CodeDocument document,
        CancellationToken cancellation)
    {
        var tokens = new List<CodeSemanticToken>();
        foreach (var name in await NamesAsync(document.Text, cancellation))   // what your language server answers
            tokens.Add(new CodeSemanticToken(
                new CodeRange(new CodePosition(name.Line, name.Start), new CodePosition(name.Line, name.End)),
                KindOf(name.Type)));
        return tokens;
    }

    private static CodeTokenKind KindOf(string type) => type switch
    {
        "class" or "struct" or "interface" or "enum" or "type" or "typeParameter" => CodeTokenKind.Type,
        "method" or "function" or "macro" => CodeTokenKind.Function,
        "property" or "event" => CodeTokenKind.Property,
        "enumMember" => CodeTokenKind.Constant,
        "parameter" => CodeTokenKind.Parameter,
        "decorator" => CodeTokenKind.Attribute,
        "keyword" or "modifier" => CodeTokenKind.Keyword,
        "string" or "regexp" => CodeTokenKind.String,
        "number" => CodeTokenKind.Number,
        "comment" => CodeTokenKind.Comment,
        "operator" => CodeTokenKind.Operator,
        _ => CodeTokenKind.Plain,   // a local variable, a namespace
    };
}
```

- **O que você não menciona fica com a cor da gramática**, então responda os nomes e deixe o resto.
- **`Plain` também é uma resposta.** Desenha um nome na cor do próprio texto onde a gramática o tomou por outra coisa.
- **As cores ficam enquanto a pessoa digita.** Elas andam com o texto até a sua próxima resposta, e um nome que está
  sendo digitado mantém a dele.
- **Você é consultado quando um documento abre e 300 ms depois de uma edição**, uma pergunta de cada vez. Uma resposta
  sobre um texto editado desde então não se perde: ela passa por essas edições e é desenhada, e você é consultado de
  novo.
- **O primeiro provedor que responde é o que vale.** Nulo diz que o documento não é seu, e o seguinte é consultado. Uma
  lista vazia diz que não há nada para colorir. Um que lança uma exceção deixa as cores como estão, e o
  `editor.SemanticTokens.Failed` avisa.

Um editor seu sobre um `CodeEditorController` tem as cores no `Highlighter.TokensFor`, que ele já desenha. Junte os seus
provedores a `editor.SemanticTokens.Providers`, chame `Check()`, e desenhe de novo quando o `Changed` disparar.

### A cor de um parâmetro no seu tema

`CodeTokenKind.Parameter` é o tipo que uma gramática nunca encontra. Um tema sem cores próprias para código a tira da sua
paleta, sem nada para escrever. Um que responde `Code` a diz como diz as outras:

```csharp
public ColorToken Code(CodeTokenKind kind) => kind switch
{
    CodeTokenKind.Parameter => _parameter,
    CodeTokenKind.Function => _function,
    // the kinds you already answer
    _ => TextPrimary,
};
```

## O que o código não diz

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class CodeInlayHints" src="src/eQuantic.UI.Code" -->

`Add(1, true)` não diz o que são o 1 e o true, e `var total = Sum(lines)` não diz o que é um total. Um serviço de
linguagem sabe os dois. Entregue o seu, e o editor os diz dentro da linha, na web e no Photon.

```csharp
new CodeEditor(source, "csharp")
{
    InlayHintProviders = [_hints],   // kept in a field, as every provider is
};
```

Um provedor responde o que dizer e onde, para as linhas sobre as quais é consultado, como o `textDocument/inlayHint` do
LSP:

```csharp
public sealed class Hints : ICodeInlayHintProvider
{
    public async Task<IReadOnlyList<CodeInlayHint>?> HintsAsync(CodeDocument document, CodeRange range,
        CancellationToken cancellation)
    {
        var hints = new List<CodeInlayHint>();
        foreach (var hint in await InlayHintsAsync(document.Text, range, cancellation))   // what your language server answers
            hints.Add(new CodeInlayHint(new CodePosition(hint.Line, hint.Character), hint.Label,
                hint.Kind == 1 ? CodeInlayHintKind.Type : CodeInlayHintKind.Parameter)
            {
                SpaceBefore = hint.PaddingLeft,
                SpaceAfter = hint.PaddingRight,
            });
        return hints;
    }
}
```

- **Uma dica não é texto.** As setas passam por cima dela, um clique nela põe o cursor ao lado, e o que se copia, se
  busca e se lê em voz alta é só o seu documento.
- **O cursor fica junto do texto de que a dica fala.** Depois do nome de um parâmetro, então o que você digita ali é o
  argumento, e antes de um tipo dito depois de um nome. Um tipo dito antes de um nome, como numa lambda do C#, tem o
  cursor depois dele.
- **Você é consultado sobre as linhas à vista e uma página de cada lado**: quando um documento abre, quando uma rolagem
  sai dessas linhas e 300 ms depois da última edição. Uma dica fora das linhas consultadas não é desenhada.
- **As dicas andam com o texto enquanto a pessoa digita**, até a sua próxima resposta.
- **Todos os provedores são consultados, e as dicas deles se juntam**, na ordem dos provedores quando duas ficam no mesmo
  lugar. Um que lança uma exceção conta como quem não tem nada a dizer, e o `editor.InlayHints.Failed` avisa.
- **Um rótulo é uma linha de no máximo 43 caracteres.** Um mais longo termina em reticências.

`ShowInlayHints = false` esconde as dicas e não consulta ninguém, para uma configuração ou uma tecla do seu app
ligá-las e desligá-las.

Um editor seu sobre um `CodeEditorController` junta os provedores a `editor.InlayHints.Providers` e define
`editor.InlayHints.Enabled = true`. Um `CodeBlock` desenha as dicas quando o controlador diz onde as linhas dele caem:

```csharp
new CodeBlock("") { Document = editor.Document, LineCells = editor.CellsOf };
```

## O que está dentro de quê

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class CodeIndentGuides" src="src/eQuantic.UI.Code" -->

Uma guia fina desce por cada nível do recuo, e a do bloco em que o cursor está é mais forte. Cada par de parênteses,
colchetes ou chaves tem uma cor conforme a profundidade, uma de três que se repetem, e um que não fecha nada tem uma
quarta. O editor lê os dois do texto, em toda linguagem que conhece e numa que você registre, na web e no Photon, então
você não escreve nada para tê-los. Desligue o que não quiser:

```csharp
new CodeEditor(source, "csharp")
{
    ShowIndentGuides = false,
    ColorBrackets = false,
};
```

- **Uma linha vazia tem as guias do bloco em que está**, qualquer que seja o espaço em branco dela.
- **Numa linha que abre ou fecha um bloco**, a guia mais forte é a desse bloco.
- **Uma guia fica em cada passo do `IndentWidth` da linguagem**, que é para onde o Tab vai. Uma tabulação no texto conta
  até a parada seguinte.
- **Um colchete num texto não tem cor nem profundidade**: numa string, num comentário, numa chave de JSON entre aspas
  ou numa expressão regular do TypeScript. Um que fecha faz par com o último aberto do mesmo tipo, então uma linha
  digitada pela metade erra a própria cor, e não a do resto do arquivo.

Uma linguagem diz quais pares se aninham, e se um bloco termina com o recuo, como os do Python. Ela colore os pares de
`Brackets` quando não diz nenhum próprio, e marcação e texto simples não colorem nenhum:

```csharp
public CodeLanguageRules Rules { get; } = new()
{
    ColoredBrackets = [('(', ')'), ('<', '>')],   // os pares que se aninham
    BlocksEndByIndentation = true,                // nenhuma linha fecha um bloco
};
```

### As cores dos colchetes no seu tema

Um tema sem cores próprias para código tira as quatro da paleta dele. Um que responde `Code` as diz como diz as outras:

```csharp
public ColorToken Code(CodeTokenKind kind) => kind switch
{
    CodeTokenKind.BracketFirst => _outer,
    CodeTokenKind.BracketSecond => _inner,
    CodeTokenKind.BracketThird => _innermost,
    CodeTokenKind.BracketUnpaired => _mistake,
    // os tipos que você já responde
    _ => TextPrimary,
};
```

### Num bloco, e num editor seu

Um `CodeBlock` desenha os dois quando você pede:

```csharp
new CodeBlock(source, "csharp") { ShowIndentGuides = true, ColorBrackets = true };
```

Num editor seu, `editor.IndentGuides` tem as guias do texto que existe, e lê cada linha uma vez até o texto mudar:
`LevelOf(line)` diz quantas ficam numa linha, e `Around(line, first, last)` qual é a do bloco em que ela está, nas linhas
que você desenha. `new CodeIndentGuides(document, rules)` lê as de qualquer documento.
`Highlighter.TokensFor(document, line, colorBrackets: true)` responde as cores de uma linha com as dos colchetes.

## Onde você está num arquivo longo

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class CodePinnedScopes" src="src/eQuantic.UI.Code" -->

Enquanto o código rola, a linha da classe e a do método em que a vista começa ficam sobre ele, como no sticky scroll do
VS Code. Cada uma mantém o número, a marca e as cores, e o fim do escopo dela a empurra para fora. Clique numa para ir até
ela, e `⌃-` (Alt+←) traz você de volta.

O editor lê os escopos dos `SymbolProviders` dele, os mesmos que [Ir para um símbolo](#ir-para-uma-linha-um-símbolo-e-voltar) pergunta, então um editor que
os tem não precisa de mais nada. Sem nenhum, nada fica preso. Desligue com:

```csharp
new CodeEditor(source, "csharp")
{
    SymbolProviders = [_outline],
    PinScopes = false,
};
```

- **Cinco linhas no máximo, e nunca mais que um quarto da vista.** Quando há mais escopos, ficam os de fora.
  `editor.Editor.PinnedScopes.Most` muda os cinco.
- **Um escopo é preso pela linha em que está o nome dele**, o `SelectionRange`, e não por um atributo ou comentário acima.
- **Um escopo dobrado não fica preso**, nem um que não tem nada entre a primeira linha e a última.
- **Nada que o editor traz para a vista fica atrás delas**, seja o cursor ao subir, uma ocorrência ou um cartão.
- **Os escopos se movem com o texto enquanto você digita**, e os provedores são perguntados de novo quando você para.
- **Um editor que cresce com o código não prende nada**, porque ali quem rola é a página.

### Linhas presas num editor seu

O controlador diz quais linhas prender e a que altura da vista cada uma fica, e você as desenha. `Changed` avisa quando uma
resposta as muda, e `GoTo(line)` é o que um clique faz. `ScrollPadding` é o espaço que a superfície guarda em volta do
cursor quando o traz para a vista:

```csharp
controller.PinnedScopes.Enabled = true;

// a mais externa primeiro
foreach (var line in controller.PinnedScopes.Lines)
    Pin(line.Line, line.Top);

// assim o cursor nunca é trazido para trás delas
var surface = CodeSurface(block, controller,
    scrollPadding: new EdgeInsets(0, controller.PinnedScopes.HeightOver(controller.Caret.Line), 0, 0));
```

## Dobrar o código

*Desde **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="class CodeFolding" src="src/eQuantic.UI.Code" -->

Uma seta ao lado dos números marca cada linha onde uma região começa, apontando para baixo enquanto ela
está aberta e para a direita enquanto está dobrada, e um toque nela dobra ou desdobra a região. Um cabeçalho
dobrado mantém a sua linha e mostra `⋯` depois do texto, que desdobra a região quando tocado, e as linhas
debaixo dele não ocupam linha nenhuma: o cursor passa por cima delas, como no VS Code. Quem guarda isso é o
`CodeEditorController.Folding` (`CodeFolding`), conduzido por teclas e métodos num teste sem tela.

| | Apple | Windows e Linux |
|---|---|---|
| Dobrar a região onde o cursor está | `⌥⌘[` | `Ctrl+Shift+[` |
| Desdobrá-la | `⌥⌘]` | `Ctrl+Shift+]` |
| Dobrá-la e todas as regiões dentro dela | `⌘K ⌘[` | `Ctrl+K Ctrl+[` |
| Desdobrá-la e todas as regiões dentro dela | `⌘K ⌘]` | `Ctrl+K Ctrl+]` |
| Dobrá-la ou desdobrá-la | `⌘K ⌘L` | `Ctrl+K Ctrl+L` |
| Dobrar todas as regiões | `⌘K ⌘0` | `Ctrl+K Ctrl+0` |
| Desdobrar todas as regiões | `⌘K ⌘J` | `Ctrl+K Ctrl+J` |

Sem região sobre a qual agir, a tecla não reivindica nada, e chega a quem mais a associa.

- **Uma dobra nunca esconde aquilo em que se trabalha.** Uma edição que muda uma linha escondida desdobra a
  região, e o mesmo faz um cursor posto numa delas: um salto, uma busca, uma linha ou um símbolo aonde se foi.
  Uma dobra que esconde um cursor o põe no fim do cabeçalho, e uma resposta nunca dobra uma região por cima de
  um. Copiar ou recortar através de uma dobra leva as linhas que ela esconde, que são do documento.
- **As regiões acompanham o texto.** Entre uma resposta e outra elas são carregadas por cada edição, uma
  dobrada continuando dobrada, e uma região cuja linha de cabeçalho some vai embora com ela. Quando chega a
  resposta seguinte, uma região que começa numa linha que estava dobrada continua dobrada, como o VS Code
  guarda as dobras pela linha de início.

As regiões vêm de `ICodeFoldProvider`, moldado no `textDocument/foldingRange` do LSP, consultado quando o
texto descansa (`Folding.Delay`, 200 ms). Sem nenhum, responde o `IndentationFoldProvider`, então toda
linguagem dobra, inclusive aquelas para as quais ninguém escreveu um parser:

```csharp
public sealed class Regions : ICodeFoldProvider
{
    public Task<IReadOnlyList<CodeFold>> FoldsAsync(CodeDocument document, CancellationToken cancellation) =>
        Task.FromResult<IReadOnlyList<CodeFold>>([new CodeFold(4, 12) { Placeholder = "{ … }" }]);
}

new CodeEditor(source, "csharp") { FoldProviders = [_regions] };   // guardado num campo, como todo provedor
```

Todos os provedores são consultados de uma vez, e as respostas são juntadas como o VS Code as junta: uma
região por linha de início, a que vai mais longe, uma região que cruza outra descartada, e uma resposta que
chega depois de o texto mudar de novo descartada, assim como uma em que um provedor falhou, para que um
servidor de linguagem que demorou uma vez não abra nada que estava dobrado. `Placeholder` é o `collapsedText`
do LSP, desenhado no lugar do `⋯`.

`Folding.Enabled = false` desliga a dobra num editor que desenha ele mesmo todas as linhas, como a entrada
de uma célula da planilha: ele fica sem região, não consulta nada, e as teclas de dobra não reivindicam nada.

Fora, de propósito: dobrar por tipo (todo comentário, toda `#region`) e por nível (`⌘K ⌘1` a `⌘7`), e
dobrar tudo menos a região do cursor, acréscimos posteriores do VS Code; dobras lembradas entre documentos,
que são do app que guarda os documentos; e setas mostradas só enquanto o ponteiro está sobre a calha, o
padrão do VS Code, já que o vocabulário não tem um hover que alcance os filhos de uma coluna.

## O que o editor inclui

| Camada | |
|---|---|
| Documento, posições, intervalos | ✅ |
| Tokenizadores (C#, TS/JS, Python, JSON, XML, texto) | ✅ |
| Realçador incremental | ✅ |
| Desfazer/refazer com junção | ✅ |
| Controller: digitação, pares, indentação, comentário, movimento, busca, casamento de delimitadores | ✅ |
| Contratos de IDE: completação, hover, ajuda de assinatura, dobras, diagnósticos, decorações, calha | ✅ |
| Componente `CodeBlock` (pixels somente leitura, calha, marcadores, decorações) | ✅ |
| `MeasureText` / `MonoAdvance` no contexto (nos dois alvos) | ✅ |
| Componente `CodeEditor` (cursor, seleção, teclado, mouse) | ✅ |
| `CodeKeymap`, um mapeamento de teclas que os dois alvos chamam | ✅ |
| Teclas são comandos: `CodeCommand`, as tabelas das duas convenções, os atalhos do app (`CodeEditor.KeyBindings`) | ✅ desde 0.2.0-preview.66 |
| A superfície web, dirigida pela spec própria (`code-editor.spec.ts`) | ✅ |
| Busca (⌘F), casamento de delimitadores, decorações por intervalo | ✅ |
| Virtualização: uma janela sobre as linhas, os dois números vindos do layout | ✅ |
| As duas tradições de teclado (`KeyboardConvention`), e o Escape liberando o Tab | ✅ |
| Texto da plataforma: métodos de entrada, teclas mortas, os eventos da própria área de transferência | ✅ |
| Colunas mapeadas para células: tabs, caracteres largos, elementos de texto inteiros (`CodeLineCells`) | ✅ |
| `Height`: Hug, Fill ou fixa, com tudo que é desenhado restrito às linhas à vista | ✅ |
| Pedidos de foco (`RequestFocus`) e `Autofocus` uma vez por montagem | ✅ |
| Renderização no servidor: a superfície escrita pelo servidor, redesenhada onde ele não conseguiu medir | ✅ |
| Comparar dois textos: linhas e palavras (`CodeDiffer`) | ✅ desde 0.2.0-preview.59 |
| A vista de diff: lado a lado e em linha, dobras, passos, edição, patches (`CodeDiff`) | ✅ desde 0.2.0-preview.59 |
| Completion: a sessão, o seu filtro, as suas teclas, as palavras da linguagem e do documento (`CodeCompletion`) | ✅ desde 0.2.0-preview.61 |
| A lista de completion, na palavra que ela completa (`CodeEditor.Completions`) | ✅ desde 0.2.0-preview.61 |
| Problemas: reportados e consultados, levados pelas edições, ondas, pontos e marcas na calha, F8 (`CodeDiagnostics`) | ✅ desde 0.2.0-preview.65 |
| O cartão que explica o código: um ponteiro em repouso, ⌘K ⌘I, F8 (`CodeHoverSession`) | ✅ desde 0.2.0-preview.65 |
| Ajuda de assinatura: o painel sobre uma chamada, as sobrecargas, o argumento em que o cursor está (`CodeSignatureHelpSession`) | ✅ desde 0.2.0-preview.66 |
| Operações de linha: mover, copiar, apagar, juntar, ordenar, uma linha nova acima e abaixo | ✅ desde 0.2.0-preview.66 |
| Ir para uma linha e um símbolo, e a lista de saltos (`CodeGoTo`, `CodeJumpList`) | ✅ desde 0.2.0-preview.66 |
| Definições e referências: F12, ⌘F12, ⇧F12, ⌘ e um clique, F4 (`CodeDefinitions`) | ✅ desde 0.2.0-preview.66 |
| Dobrar o código: as setas, o `⋯`, sete teclas, uma dobra que nunca esconde aquilo em que se trabalha (`CodeFolding`) | ✅ desde 0.2.0-preview.66 |
| Buscar por padrão, palavra inteira e maiúsculas, e substituir um ou todos (`CodeFind`, `CodeSearch`) | ✅ desde 0.3.0-preview.3 |
| Onde um nome está, e como renomeá-lo: os destaques, F2 (`CodeOccurrences`, `CodeRename`) | ✅ desde 0.3.0-preview.3 |
| O que dá para fazer no cursor: a lâmpada, ⌘. e a sua lista (`CodeActions`) | ✅ desde 0.3.0-preview.3 |
| Formatar o documento e a seleção: ⇧⌥F, ⌘K ⌘F (`CodeFormatting`) | ✅ desde 0.3.0-preview.3 |
| O que um nome significa, na sua cor: um tipo, um método, uma propriedade, um parâmetro (`CodeSemanticTokens`) | ✅ desde 0.3.0-preview.3 |
| O que o código não diz, dito dentro da linha: o nome de um parâmetro, um tipo (`CodeInlayHints`) | ✅ desde 0.3.0-preview.3 |
| O que está dentro de quê: as guias de recuo e a cor de cada par de colchetes (`CodeIndentGuides`) | ✅ desde 0.3.0-preview.3 |
| Onde você está num arquivo longo: a classe e o método presos sobre o código (`CodePinnedScopes`) | ✅ desde 0.3.0-preview.3 |

O modelo, a superfície e os comportamentos de acabamento estão cobertos em
`eQuantic.UI.Native.Engine.Tests` (`CodeModelTests`, `CodeEditorControllerTests`,
`CodeEditorSurfaceTests`, `CodeEditorFinishTests`, `CodeViewModelTests`, `CodeEditorComponentTests`,
`CodeEditorPerfTests`, `CodeDiagnosticsTests`, `CodeHoverTests`, `CodeEditorProblemsTests`, `CodeSignatureHelpTests`, `CodeEditorSignatureTests`, `CodeKeymapBehaviourTests`, `CodeKeymapTableTests`, `CodeEditorKeyBindingsTests`, `CodeLinesTests`, `CodeNavigationTests`, `CodeGoToViewTests`, `CodeFoldingTests`, `CodeFindTests`, `CodeFindBarTests`, `CodeOccurrencesTests`, `CodeRenameTests`, `CodeRenameFieldTests`, `CodeActionsTests`, `CodeActionViewTests`, `CodeFormattingTests`, `CodeSemanticTokensTests`, `CodeSemanticTokensViewTests`, `CodeInlayHintsTests`, `CodeInlayHintsViewTests`, `CodeIndentGuidesTests`, `CodeBracketColoursTests`, `CodeStructureViewTests`, `CodePinnedScopesTests`, `CodePinnedScopesViewTests`), e a tabela de larguras nos dois lados em `CellWidthOracleTests`. Todo
comportamento acima é afirmado lá, que também é o melhor lugar para ler o que o editor promete.

## Relacionado

- [Detalhes internos do editor de código](CodeEditorInternals-pt-BR): como o editor desenha, mede e
  mapeia uma coluna para uma célula, nos dois alvos.
- [Design System](DesignSystem-pt-BR): a escala de tipo (incluindo a face mono) e a paleta de tokens com
  que o editor colore.
- [Componentes write-once](WriteOnceComponents-pt-BR): como a camada de componentes acima deste modelo
  alcança os dois alvos.
