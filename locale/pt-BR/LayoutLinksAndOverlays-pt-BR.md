# Layout, links e overlays

> 🌐 Esta página em: [English](LayoutLinksAndOverlays) · **Português** · [Español](LayoutLinksAndOverlays-es) · [Français](LayoutLinksAndOverlays-fr) · [Deutsch](LayoutLinksAndOverlays-de)

Colocar um badge sobre um canto, uma grade que repete uma trilha quantas vezes couber, saber quando
algo está na tela, para onde um link leva o leitor, overlays e estados mostrados sem que nada os
abra, e uma página embutida numa página. O catálogo de componentes está em
[Componentes](Components-pt-BR).

## Um selo de canto, e o contrato que o `Positioned` é

O `Positioned` é um contrato com o PAI: como um peso de flex, ele não significa nada em nenhum outro
lugar. Ele tem que ser filho de um `Stack`, direto ou como o que o `Build` de um componente devolve.

Os dois realizadores resolvem através do componente, então isto funciona:

```csharp
Stack(children: [
    CodeSlab(code),
    CopyAction(code),      // o Build dele devolve Positioned(top: 0, end: 0)
])
```

> Um filho posicionado continua não participando do tamanho de CONTEÚDO do stack, ou um selo de canto
> faria crescer a laje sobre a qual ele se apoia.

Um filho posicionado que PREENCHE ocupa o stack entre as suas âncoras, também quando o stack se mede
pelo conteúdo: o fluxo dá o tamanho ao stack primeiro, e então `Positioned(action, top: 0, bottom: 0, end: 0)`
em volta de uma caixa de altura `Fill` fica exatamente da altura da linha ao lado. É assim que a ação
de um `SwipeableRow` fica da altura da sua linha em todos os alvos, como a caixa absoluta da web e o
filho posicionado do Flutter.

Uma caixa que não preenche, ancorada no início e no fim, ocupa a largura entre eles, como um bloco
ocupa a largura do seu contêiner na web:
`Positioned(Box(new BoxStyle { Height = 1, Background = line }), top: 40, start: 0, end: 0)` é uma linha de hora tão larga quanto o seu dia, em
todos os alvos. O esticamento é o de um bloco, então um botão ou um link dentro dele mantém a própria
largura, a altura não é esticada entre uma âncora no topo e outra embaixo, e um filho deslocado por
`ShiftX` ou `ShiftY` mantém a própria largura, para que o deslocamento continue uma fração do filho.

### Posicionado por fração, deslocado pelo próprio tamanho

*Desde **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="public float? StartFraction" src="src/eQuantic.UI.Primitives" -->

Uma borda é um deslocamento em pontos, uma FRAÇÃO da pilha, ou as duas somadas; depois `ShiftX` e
`ShiftY` movem o filho por frações do PRÓPRIO tamanho (o `FractionalTranslation` do Flutter). É assim
que se põe algo sobre uma caixa cujo tamanho o app nunca fica sabendo: um tooltip centrado 16 acima do
ponto a 50% / 25% de um mapa, seja qual for a largura que o mapa acabe tendo.

```csharp
Positioned(tooltip, top: -16, startFraction: 0.5f, topFraction: 0.25f, shiftX: -0.5f, shiftY: -1f)
```

A web escreve `left: 50%; top: calc(25% - 16px); transform: translate(-50%, -100%)`. O Photon
posiciona pela mesma aritmética na passada de layout, então a região de toque fica onde o filho é
desenhado, como um transform CSS a deixa no browser.

## Uma grade que repete uma trilha quantas vezes couber

*Desde **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="public static GridTrack AutoFill" src="src/eQuantic.UI.Primitives" -->

`GridTrack.AutoFill(min)` são tantas colunas quanto cabem trilhas de pelo menos `min` de largura, com
o gap da grade entre elas, dividindo o que sobra: a grade de cards que todo handoff desenha como
`repeat(auto-fill, minmax(210px, 1fr))`, que a web escreve como `minmax(min(210px, 100%), 1fr)` para que uma grade mais estreita que uma trilha seja uma coluna da própria largura em vez de transbordar, como o Photon desenha. O mínimo é de pelo menos 1dp e o peso de pelo menos 1.

```csharp
Grid([GridTrack.AutoFill(210)], gap: 10, width: SizeValue.Fill, children: [.. cards])
```

Ela é a lista inteira de colunas da grade: ao lado de outra trilha precisaria de um solver para
dividir a largura, e o construtor a recusa dizendo o motivo. Numa largura que a grade dimensiona
pelo próprio conteúdo não há o que dividir, então é uma coluna na largura mínima, como o CSS responde ali.

### Uma coluna flexível que mantém uma largura mínima

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="Flex(float weight = 1, float min = 0)" src="src/eQuantic.UI.Primitives" -->

`GridTrack.Flex(weight, min)` divide o que as outras colunas deixam e nunca é mais estreita do que `min`. Uma coluna cuja
parte é menor fica com o seu mínimo, e as outras flexíveis dividem o que então sobra, na web e no Photon do mesmo jeito:

```csharp
Grid([GridTrack.Fixed(240), GridTrack.Flex(1, min: 320)], gap: 16, width: SizeValue.Fill, children: [menu, page])
```

Sem um mínimo, uma coluna flexível encolhe até nada. Onde os mínimos não cabem, as colunas passam da borda da grade, então
ponha uma grade assim num `ScrollView`. Uma `DataTable` faz isso por você.

### Uma grade de muitos ladrilhos, ou com uma largura máxima de ladrilho

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class SliverGrid" src="src/eQuantic.UI.Components" -->

`AutoFill` continua sendo o mínimo que um `Grid` recebe, e um `Grid` constrói todo ladrilho que guarda. Para uma grade de muitos ladrilhos, ou cujos ladrilhos não podem passar de um máximo, como tem o `SliverGridDelegateWithMaxCrossAxisExtent` do Flutter, pegue o sliver: um `SliverGrid` num `CustomScrollView` conta as colunas a partir de uma largura máxima e constrói só as linhas à vista ([Listas e dados](ListsAndData-pt-BR#slivergrid-uma-grade-que-constrói-só-as-linhas-à-vista)).

## Saber quando algo está na tela

*Desde **0.2.0-preview.20***  <!-- eq:since 0.2.0-preview.20 symbol="class InView" src="src/eQuantic.UI.Primitives" -->

```csharp
InView(Heading(section.Title), visible => SetState(() => _active = visible ? section.Id : _active))
```

A pergunta que um índice de conteúdo de fato faz é *para qual título o leitor está olhando*, e, sem isto, o
único jeito de responder é a posição de rolagem da página, que vive num `ScrollView`, então o artigo
teria que ser embrulhado num. Isso muda o modelo de rolagem da página inteira: o cabeçalho sticky para de
grudar na janela, a restauração de rolagem do próprio browser para de funcionar, e a barra de endereço
para de se esconder num celular.

Um deslocamento cru também não ajudaria muito. Ele é um número nas coordenadas da página, e
responder "este título já passou dele" precisa da posição de cada título, uma medição que um componente
write-once não tem por que fazer, e não consegue fazer do mesmo jeito nos dois alvos. Presença é a
pergunta, então presença é o que isto reporta.

- Dispara só nas **transições**: verdadeiro quando o filho entra em vista, falso quando ele sai. Nunca
  uma vez por frame enquanto ele fica ali.
- O `Threshold` (0–1) pede mais que uma lasca: um título metade fora do topo não é aquele em que o leitor
  está.
- Não visível é o estado assumido, então um componente que monta com o filho fora da tela não ouve nada.
  Trinta títulos não anunciam trinta ausências.
- Transparente para o layout: ele não ocupa espaço e não desenha nada.

No web ele é um `IntersectionObserver`: sem listener de rolagem, então sem trabalho nos frames em que
nada cruza, e a medição acontece fora da thread principal. O Photon compara os limites com a superfície
uma vez por frame, num percurso que ele já está fazendo.

Os dois cortam. Uma linha rolada para fora de um `ScrollView`, ou de um `Box` que corta, não está na
tela. No Photon o que conta como visível se estreita a cada corte, do mesmo jeito que pintura e entrada
já se estreitam; no web o observador corta contra todo ancestral sozinho. Então uma lista em janela só
carrega o que o leitor consegue ver, que é o trabalho que isto torna barato. *Corte estreitado no Photon
desde a 0.2.0-preview.21.*

No web, isto só reporta algo graças a duas coisas:

- **O marcador vai no FILHO**, nunca no embrulho transparente para o layout. O `display: contents` não
  gera caixa, então um observador apontado ao embrulho fica olhando um retângulo 0×0 na origem. Ele
  reporta fielmente, sobre um lugar onde o título nunca está.
- **Os observadores anexam depois que a passada foi ESCRITA.** Uma passada produz uma árvore; o gerente de
  render a escreve assim que a passada retorna. Dentro da passada os elementos ainda não existem:
  observadores anexados ali não achariam nenhum, e uma página recém-hidratada carregaria todo nó marcado
  sem observador até um re-render posterior, o que numa página onde mais nada muda é nunca.

## Saber com que tamanho algo ficou

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class Measured" src="src/eQuantic.UI.Primitives" -->

Um componente é construído antes de qualquer layout, então a altura de um parágrafo quebrado em linhas ou de um formulário é um número que ele teria de inventar. `Measured(child, onChanged)` diz qual é: o `Size` com que o filho ficou no layout, quando é conhecido pela primeira vez e de novo a cada mudança da largura ou da altura.

```csharp
Column(gap: Space.S2, children:
[
    Text(_long ? "A long read" : "A short read", TypeRole.Label),
    Measured(Text(article.Body), size => SetState(() => _long = size.Height > 1200)),
])
```

- O tamanho é o do layout, com as frações, e uma transformação em volta do filho não o muda.
- Nada é informado enquanto o filho não passa pelo layout: numa página renderizada no servidor, ou numa parte da página que não é exibida.
- Transparente ao layout: não ocupa espaço e não desenha nada.
- Um tamanho chega depois do layout que o produziu, então o que o callback muda aparece num frame seguinte, e não pode mudar o tamanho que lhe foi dito, ou cada aviso pede outro. Um layout que precisa estar certo no mesmo frame é o de um layout próprio.

Num `CustomScrollView`, o [`SliverToBoxAdapter`](ListsAndData-pt-BR#slivertoboxadapter-uma-caixa-da-altura-do-seu-conteúdo) mede por você uma caixa entre as listas.

### Manter no lugar o que se lê enquanto algo acima cresce

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="eQuantic.UI.Primitives.ScrollView.OffsetCorrection.get -> float?" src="src/eQuantic.UI.Primitives" -->

Um chat que carrega mensagens antigas acima das que estão à vista não pode empurrá-las para baixo. O `ScrollView` recebe `offsetCorrection`, quanto o conteúdo acima já cresceu, como um total acumulado: a área muda o seu deslocamento por cada mudança dele, uma vez, no frame que desenha a mudança. O primeiro valor que ela recebe não move nada, por isso comece em 0, e uma rolagem em andamento segue para o mesmo conteúdo.

```csharp
// Mensagens antigas chegam acima: o deslocamento muda pela altura delas, e o que está sendo lido fica onde está.
ScrollView(
    Column(children:
    [
        Measured(Column(children: [.. older.Select(Bubble)]), size => SetState(() => _above = size.Height)),
        Column(children: [.. recent.Select(Bubble)]),
    ]),
    height: SizeValue.Fill,
    offsetCorrection: _above)
```

## Onde um link deixa o leitor

*Desde **0.2.0-preview.23***  <!-- eq:since 0.2.0-preview.23 symbol="bool KeepsPosition" src="src/eQuantic.UI.Primitives" -->

```csharp
Link("/docs/Storage", Text("Storage"), keepsPosition: true)
```

Uma navegação começa a nova página no topo dela, o que está certo para um link que te leva a outro lugar
e errado para um que troca um painel ao lado de uma lista em que você estava na metade. Uma barra lateral
de documentação é o caso que dá nome a isso: o shell é preservado e só umas duas centenas de nós são
remendados, e aí tudo salta para o topo, o que lê, para quem está olhando, exatamente como se a página
tivesse recarregado.

Chrome que mantém a PRÓPRIA rolagem não tem o problema e não precisa disto. Isto é para os layouts em
que a lista e o conteúdo dividem uma rolagem.

## Um link que abre ao lado da página

*Desde **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="bool OpensBeside" src="src/eQuantic.UI.Primitives" -->

```csharp
Link("/terms", Text("terms of use"), opensBeside: true)
```

Um formulário que guarda o rascunho no estado da página o perde quando um link ao lado da caixa de
consentimento leva a pessoa embora. `opensBeside:` abre o destino em uma nova aba, separada da
página (`target="_blank" rel="noopener noreferrer"`, no servidor e depois da hidratação), e o
roteador deixa o clique para o navegador. No Photon um destino `http` ou `https` absoluto vai para o
navegador do sistema e o app fica onde está; uma rota do próprio app navega no lugar, já que não há
segunda página para abri-la.

## Abrir o que uma ação respondeu

*Desde **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="ValueTask<bool> OpenAsync" src="src/eQuantic.UI.Primitives" -->

```csharp
Button("See the PDF", onPressed: async () =>
{
    var address = await PrepareCatalogue();           // a [ServerAction]
    await Navigator.Of(context).OpenAsync(address);   // or DownloadAsync(address, "Catalogue.pdf")
})
```

Um handler que aguardou uma Server Action abre o endereço com que ela respondeu, sem uma segunda
pressão em um link. `OpenAsync` o abre ao lado do app (uma nova aba separada da página na web, o
navegador do sistema no Photon), e `DownloadAsync` entrega o arquivo sob um nome: o navegador baixa
sob esse nome um arquivo da origem da própria página, e abre em uma aba o de outra origem, pois
ignoraria o nome e navegaria para longe da página. Os dois respondem se aconteceu: false quando o
navegador bloqueou a aba (um navegador deixa uma página abrir uma por alguns segundos depois da
pressão de uma pessoa, e uma ação aguardada fica dentro deles), onde o alvo não abre nada (a
renderização de um servidor), e para qualquer esquema que não seja `http` e `https`, que nunca abre.
Um endereço relativo à página se resolve contra ela na web; o Photon não tem página, então aceita um
endereço absoluto e recusa o resto. Um arquivo que o app guarda em memória é do `IFileSaver`. *Como
o Flutter resolve isso?* O `launchUrl` do `url_launcher`, um plugin; aqui ele vem com o navegador.

## Que destinos um link leva

Um `Link`, um `TextRun` com `Destination` e um link num `Markdown` escrevem o seu destino na web só
quando ele é um caminho (relativo ou a partir da raiz), uma query, um fragmento, um endereço sem
protocolo (`//`) ou uma URL `http`, `https`, `mailto` ou `tel`. Qualquer outro esquema é escrito sem
`href` nenhum: o texto fica e não leva a lugar algum. O motivo é o destino `javascript:`, que o
navegador executa quando o link é seguido e que o Markdown de um leitor pode trazer. O esquema é lido
como o navegador o lê, com maiúsculas e os caracteres que ele ignora. No Photon, um link pressionado entrega o
seu destino ao `NavigationRequested` do app, e um `IUrlLauncher` só abre o que a `OpenUrlPolicy` do
app permite.

## Um painel aberto fica onde há espaço

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class PanelPlacement" src="src/eQuantic.UI.Primitives" -->

Um menu, a lista de um select, um popover, o painel de um seletor, uma lista de sugestões e uma dica abrem ao lado do
controle a que pertencem, e o SDK põe cada um onde a janela tem espaço para ele, no navegador e no Photon. Não há nada a
declarar:

- Ele abre do lado que o seu `placement` nomeia quando cabe ali, e do outro lado do controle quando só cabe lá. Uma lista
  sob um campo perto do rodapé da janela abre sobre o campo.
- O que não cabe em nenhum dos lados fica com o lado de mais espaço, na altura desse espaço. Mantém a borda e os cantos e
  rola o que contém, então a última opção sempre é alcançada e o controle continua à vista.
- Um menu ou uma lista aberta mostra a opção em que o teclado está, ao abrir e conforme as setas andam.
- Nada da página o corta nem o cobre: aberto em uma linha que rola, em uma célula, em uma caixa com `Clip` ou ao lado de uma
  elevada, ele é desenhado inteiro sobre a página.
- Ele acompanha o controle quando a página rola, sai com ele quando o controle sai de vista, e fica a 8 dp das bordas da
  janela.

O `placement` é, portanto, o lado que um painel toma quando há espaço nos dois. Uma lista que deva ser mais baixa que o
seu espaço diz isso na própria caixa, com `MaxHeight`.

## Mostrar um overlay que nada abriu

*Desde **0.2.0-preview.16***  <!-- eq:since 0.2.0-preview.16 symbol="class InFlow" -->

```csharp
InFlow(Dialog("Delete this?", "It cannot be undone.", [new DialogAction("Delete")]))
InFlow(Drawer(content))          // sem precisar de `open: true`, veja abaixo
InFlow(BottomSheet(content))
InFlow(Popover(trigger, panel))
```

Um diálogo, uma gaveta, uma folha e um popover só existem depois que algo os abre, e quando isso acontece
eles tomam o viewport inteiro: um véu sobre a página, a superfície centrada ou fixada à frente dela, um
atalho de Escape, uma animação de entrada. Uma página que quer MOSTRAR um deles (documentação, uma
revisão de design, uma suíte de regressão visual) quer a superfície e nada disso. Cinco componentes
renderizavam em branco.

O `InFlow` declara a intenção; cada overlay a responde construindo o painel dele e nada mais, porque o
componente é a única coisa que sabe qual é a superfície dele.

No fluxo **não há aberto ou fechado**: o painel está posicionado, portanto ele está lá. O `Open` governa
se a CAMADA existe, e não há camada. Uma gaveta se aperta ao conteúdo dela em vez de preencher o viewport
(altura cheia pertence à aresta em que ela está fixada, e ela não tem aresta); um popover desenha o painel
dele sem o gatilho; um `PullToRefresh` descansa com o indicador descoberto, já que não há o que puxar.

Não é um modo de preview: a superfície é real, com ações reais. O que é descartado é a apresentação. E a
intenção termina no nó: um diálogo aberto de verdade ao lado de um previsualizado continua tomando o
viewport.

## Mostrar um estado que não aconteceu

*Desde **0.2.0-preview.15***  <!-- eq:since 0.2.0-preview.15 symbol="class Simulated" -->

```csharp
Simulated(SimulatedState.Hovered, Button("Save"))
Simulated(SimulatedState.Pressed | SimulatedState.Focused, IconButton(Icons.Check, "Done"))
```

Um botão pressionado não pode ser entregue a um construtor: pressionado é algo que o host observa, não
algo que uma árvore declara. Sem este nó, uma galeria de documentação, uma revisão de design e uma
suíte de regressão visual só conseguiriam mostrar o estado de repouso de um controle, e os três estados
que um leitor mais quer comparar seriam os três que página nenhuma consegue desenhar.

Um nó em vez de uma propriedade em todo componente interativo: ele compõe, cobre os componentes que ainda
não existem, e funciona para um controle aninhado três níveis dentro de um cartão sendo previsualizado.
Previews aninhados se COMBINAM: um cartão em hover segurando um botão pressionado são dois nós, e o
interno não desliga o hover do externo.

Ele muda só o que é DESENHADO. Nada é invocado, nenhum estado é entrado, nenhum handler roda, e o estado
termina no nó: o controle ao lado se comporta normalmente.

No web, `:hover` e `:focus-visible` não podem ser forçados pelo CSS (nada pode, que é o ponto de uma
pseudo-classe), então os diffs que essas regras carregam são dobrados na regra base. As mesmas
declarações, então o preview é a coisa real em vez de uma aproximação dela. Um toque simulado reusa o
próprio corpo de seletor que um toque real usa, que é o que impede os dois de divergirem.

## Uma página embutida: `WebFrame`

*Desde **0.2.0-preview.67***  <!-- eq:since 0.2.0-preview.67 symbol="Payment = 16" src="src/eQuantic.UI.Primitives" -->

`WebFrame` mostra um documento que não é do app, pelo endereço ou entregue inteiro, isolado da
árvore ao redor: o checkout de um provedor de pagamento, um mapa, um vídeo, a pré-visualização do
playground.

```csharp
WebFrame(WebContent.Url("https://checkout.example.com/pay"), "Payment",
    sandbox: WebSandbox.Scripts | WebSandbox.SameOrigin | WebSandbox.Forms | WebSandbox.Popups
        | WebSandbox.Payment)
```

O título é o que a tecnologia assistiva anuncia como nome do frame, por isso não é opcional. O
frame ocupa o que o pai oferece, a menos que receba um tamanho, porque um documento não tem
tamanho próprio para ser perguntado.

`WebSandbox` diz o que o documento pode fazer, e nada que não esteja nomeado é permitido. Ele
começa só com `Scripts`. Quatro flags afrouxam o isolamento do próprio frame: `Scripts`,
`SameOrigin`, `Forms` e `Popups`. As outras entregam ao documento algo que a página dele pode usar,
e que o navegador recusa a uma página embutida de outra origem até que a página o entregue:

| Flag | O que o documento pode fazer |
| --- | --- |
| `Payment` | receber um pagamento pela carteira do dispositivo (Apple Pay, Google Pay) |
| `Camera` | pedir a câmera |
| `Microphone` | pedir o microfone |
| `Location` | perguntar onde o dispositivo está |
| `Fullscreen` | ocupar a tela inteira, como faz um player de vídeo |
| `CopyToClipboard` | copiar para a área de transferência (lê-la não é entregue) |
| `Passkeys` | entrar com uma passkey, e criar uma |

Um checkout embutido de um provedor de pagamento oferece o cartão sem `Payment`, e as carteiras só
com ele. Uma capacidade entregue continua sendo da pessoa conceder: um documento que recebeu a
câmera a pede como a página pediria, e a pessoa pode recusar. A carteira e a passkey também precisam de `SameOrigin`, porque um documento sem a sua origem é
recusado nas duas, e uma página só entrega o que tem: um cabeçalho `Permissions-Policy` que o host,
ou um proxy na frente dele, envia negando uma capacidade à página a nega a todo frame nela.

Na web, o servidor e o navegador escrevem o frame do mesmo jeito, o isolamento no `sandbox` do
iframe e o que a página entrega no `allow` dele, então uma carteira não aparece só depois que a
página termina de carregar. O Photon ainda não tem uma superfície para documentos web, e quando
tiver vai ler as mesmas flags.

### Conversando com a página emoldurada

*Desde **0.2.0-preview.76***  <!-- eq:since 0.2.0-preview.76 symbol="interface IFrameHost" src="src/eQuantic.UI.Primitives" -->

Um frame e o documento dentro dele podem conversar, e os dois lados são C#: um editor que emoldura o
site que edita ouve qual texto foi tocado lá, e pede ao frame que leia os textos de novo depois de
salvar.

A página que emoldura ouve com `onMessage` e envia com `post`:

```csharp
public sealed class SiteEditor : StatefulComponent
{
    private FramePost? _refresh;
    private string _editing = "";

    private void Selected(FrameMessage message)
    {
        if (message.Kind == "select") SetState(() => _editing = message.Data);   // "text:Home_Title"
    }

    private void Saved() => SetState(() =>
        _refresh = new FramePost((_refresh?.Version ?? 0) + 1, "refresh", _editing));

    public override VisualNode Build(ComponentContext context) =>
        WebFrame(WebContent.Url("https://site.example.com/?preview=ticket"), "The site",
            sandbox: WebSandbox.Scripts | WebSandbox.SameOrigin,
            onMessage: Selected, post: _refresh);
}
```

A página emoldurada recebe `IFrameHost`, e pergunta se está num frame em `OnMount`:

```csharp
public sealed class EditableHome(IFrameHost host) : StatefulComponent
{
    private IDisposable? _messages;
    private bool _editing;
    private int _reads;

    protected override void OnMount()
    {
        _messages = host.Subscribe(message =>
        {
            if (message.Kind == "refresh") SetState(() => _reads++);
        });
        SetState(() => _editing = host.IsFramed);
    }

    protected override void OnUnmount() => _messages?.Dispose();

    private void Tapped(string key) => host.Post("select", $"text:{key}");
}
```

O app diz quais páginas podem emoldurar as suas e conversar com elas, no `Program.cs` ou na
configuração:

```csharp
ui.AllowFrameHostOrigins("https://backoffice.example.com")
```

```json
{ "Eq": { "FrameHost": { "AllowedOrigins": [ "https://backoffice.example.com" ] } } }
```

Uma mensagem são duas strings, um `Kind` que o app nomeia e um `Data` que ele escreve e lê, e
`FrameMessage.Origin` é a origem que o navegador carimbou nela, nunca uma que a mensagem alega. Quem
é ouvido se decide antes de qualquer callback rodar:

- O frame ouve só o documento que carregou, da origem do seu endereço. Uma mensagem da própria janela
  da página, de outro frame, ou do frame depois de navegar para outro site é descartada. Um envio vai
  endereçado a essa mesma origem, então o navegador não o entrega a nenhum outro documento.
- A página emoldurada ouve só a página que a emoldura, e só quando a origem dela é uma que o app
  permite. Ela envia para as origens permitidas pelo nome, então uma página de qualquer outra origem
  que a emoldure não recebe nada. Um valor que não é uma origem impede o app de iniciar.
- Só as origens permitidas podem emoldurar as páginas do app, além da origem do próprio app, com a
  Content-Security-Policy ligada ou desligada. Com ela desligada, cada página leva
  `Content-Security-Policy: frame-ancestors 'self'` e as origens permitidas, e nada mais. Com ela
  ligada, o seu próprio `frame-ancestors` as leva, e `AllowFramingBy` deixa uma página emoldurar sem
  ser ouvida. Uma página que mostra controles de edição quando emoldurada não pode ser emoldurada por
  outro site.
- Uma origem `http` é recusada ao iniciar fora de Development, já que qualquer um na rede entre o
  navegador e ela poderia se passar por ela, a menos que o seu host seja o loopback (`localhost`,
  `127.0.0.1`, `[::1]`).

Um envio é dado, como um pedido de rolagem: o frame manda cada `Version` uma vez, depois que a página
desenhou, para o documento que está nele naquele momento. Um documento ainda carregando perde o
envio, então uma página emoldurada que precisa ser avisada de algo pergunta primeiro.

Um frame que conversa precisa de `SameOrigin` e de um documento carregado por endereço. Sem
`SameOrigin` o navegador dá ao documento uma origem opaca, e um documento entregue inteiro não tem
origem própria, então nenhuma mensagem poderia ser atribuída a nenhum dos dois. A página recusa um
frame assim, no servidor e no navegador, com uma mensagem que diz como corrigir. Ela nunca acrescenta
`SameOrigin` por você, já que isso afrouxaria o isolamento que você escolheu.

Fora de um frame, `IFrameHost` é inerte: `IsFramed` é falso, um envio não vai a lugar nenhum e nada
chega. No servidor é igual, então a página é renderizada lá como uma página que ninguém emoldura, e
ler `IsFramed` em `OnMount` mantém o primeiro quadro do navegador igual ao do servidor. O Photon ainda
não tem uma superfície para documentos web e não registra `IFrameHost`, então uma página compartilhada
com o Photon recebe `IFrameHost?`. Uma web view nativa vai responder aos mesmos membros pelos seus
handlers de mensagens de script.
