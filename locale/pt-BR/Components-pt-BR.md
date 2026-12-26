# Componentes

> 🌐 Esta página em: [English](Components) · **Português** · [Español](Components-es) · [Français](Components-fr) · [Deutsch](Components-de)

A biblioteca de componentes (`eQuantic.UI.Components`) é **write-once**: cada componente é autorado
uma vez em C# contra o vocabulário abstrato do `eQuantic.UI.Primitives`, e realizado por alvo, DOM +
CSS no web, pixels de GPU pelo [Photon](Photon-pt-BR) no nativo. Não são "duas APIs parecidas", é
literalmente a mesma classe. A arquitetura (camadas, realizadores, paridade de hidratação) está
documentada em [Componentes write-once](WriteOnceComponents-pt-BR).

Esta página traz o modelo de componentes e o catálogo. O que os componentes compartilham tem uma
página própria:

- [Interação e acessibilidade](Interaction-pt-BR): o teclado, o foco, o que um leitor de tela ouve e o
  conteúdo que um componente recebe.
- [Campos e estilos](FieldsAndStyles-pt-BR): um campo para cada tipo de valor, e um estilo próprio.
- [Listas e dados](ListsAndData-pt-BR): listas que reciclam as linhas, árvores, a planilha, ordenar,
  soltar e tabelas.
- [Layout, links e overlays](LayoutLinksAndOverlays-pt-BR): posicionar sobre um canto, grades que se
  repetem, o que está na tela, links, overlays e páginas embutidas.

## O modelo de componente

| Tipo | Descrição |
|------|-------------|
| `StatelessComponent` | Depende só das propriedades dele. Sobrescreva `Build(ComponentContext)` para devolver a árvore. |
| `StatefulComponent` | Guarda estado interno persistente; o `SetState` dispara uma reconstrução. |

Se a pessoa pediu menos movimento chega a um componente do mesmo jeito, como `context.ReducedMotion` ([Um componente pede menos movimento](DesignSystem-pt-BR#um-componente-pede-menos-movimento)). Também chega assim o modo em que o app desenha, como `context.AppMode`, para os poucos componentes que o mostram ([Um componente mostra o modo](DesignSystem-pt-BR#um-componente-mostra-o-modo)).

O `ComponentContext` é a porta por onde entra tudo que depende do alvo: o tema, a
[Densidade](DesignSystem-pt-BR), a medição de texto (`MeasureText`/`MonoAdvance`) e os serviços de
capacidade tomados por construtor (`IThemeController`, `ITextClipboard`, capacidades de dispositivo).
Os componentes autoram **tokens, nunca cores resolvidas**, então uma árvore construída realiza em
claro ou escuro.

Os eventos são propriedades tipadas (`OnPressed`, `OnChanged`, `OnSelectionChanged`, …) carregando
delegates C#; o mesmo handler roda nos dois alvos.

> A camada web de baixo nível (`HtmlElement`, `ClassName`, `DynamicElement`) continua existindo para
> as saídas de emergência só-web. Veja [Estilo](Styling-pt-BR).

### Um componente lê o tamanho de texto da pessoa

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="record TypeScale" src="src/eQuantic.UI.Primitives" -->

`context.TypeScale` é o tamanho de texto da pessoa como o frame o declara, um `TypeScale`. `context.TypeScale.Factor` é o fator pelo qual o texto de corpo cresce, 1 no padrão da plataforma. Um tamanho que um componente calcula a partir de um estilo vem de `TypeStyle.ScaledSize` ou `ScaledLineHeight` nesse valor, então é o tamanho em que o texto é desenhado; multiplicar pelo fator erra o teto de um papel, a sua tabela e a curva da própria plataforma.

```csharp
public override VisualNode Build(ComponentContext context)
{
    // The line box the text below is drawn in, at the person's text size.
    var row = context.Theme.Type(TypeRole.BodyM).ScaledLineHeight(context.TypeScale);
    return Box(new BoxStyle { Height = row * 3 }, Text(Summary, TypeRole.BodyM, maxLines: 3));
}
```

É a resposta do sistema no Photon, 1 no servidor e num email, e no browser 1 enquanto uma página servida hidrata e depois a resposta do browser, seguida enquanto a página está aberta. O texto em si não precisa de nada disso: ele é posto no tamanho da pessoa sem que componente algum leia nada.

## Um componente pode ser escrito sobre uma base sua

A base de um componente não precisa ser `StatelessComponent` ou `StatefulComponent` diretamente. Uma
base sua, guardando uma moldura compartilhada, um padding compartilhado ou um prefetch que várias
páginas repetem, é uma coisa normal de escrever, e tudo que a subclasse declara atravessa para o
gêmeo dela: construtores, campos, propriedades, métodos de instância, métodos estáticos e os stubs
de `[ServerAction]`.

```csharp
public abstract class CardBase : StatelessComponent
{
    protected VisualNode Frame(VisualNode child) =>
        Box(new BoxStyle { Padding = EdgeInsets.All(Space.S4) }, child);
}

public sealed class Tile : CardBase
{
    public Tile(string caption) => Caption = caption;

    public string Caption { get; init; }

    public override VisualNode Build(ComponentContext context) => Frame(Text(Caption));
}
```

São dois casos de `Build`, e o leitor encontra os dois de imediato:

- **A filha sobrescreve o `Build`.** O gêmeo dela carrega esse `build` e todo membro que o corpo
  alcança, os herdados inclusive.
- **A filha não sobrescreve e herda o da base.** O gêmeo dela não carrega `build` nenhum, e a cadeia
  de protótipos responde: quem roda é o da base.

Uma base abstrata que declara membros e nenhum `Build` é emitida com esses membros, então a filha que
chama neles os encontra lá.

Uma base pode receber argumentos e declarar membros que a filha implementa. O `: base(controller)`
entrega ao construtor da base aquilo com que a filha é construída, como o C# entrega, e um membro
que a base declara `abstract`, o `Build` incluído, continua abstrato no gêmeo para a filha implementar.
As vistas da planilha, a grade e as suas barras, partilham o ciclo de vida assim, pela `SheetView`.
(*Desde 0.3.0-preview.2*)

O que uma base NÃO pode carregar é um `[ServerAction]`. O servidor registra uma ação sob o nome do
componente CONCRETO, porque ele pula os tipos abstratos e percorre os métodos herdados, então uma
ação declarada na base seria invocada sob um id que nada serve, e a página receberia "action not
found" sem erro de nenhum dos lados. O `EQ2012` recusa a forma: declare a ação no componente
concreto. No componente em si o `[ServerAction]` vale igual, stateful ou stateless.

## Catálogo

Cada componente aqui é uma classe de `eQuantic.UI.Components`, disponível em qualquer arquivo de um
app sem nenhum `using`. O nome leva à página de referência do componente: um exemplo, cada
propriedade com o tipo e o valor padrão, os estados e o que um leitor de tela anuncia. Um componente
sem página de referência leva à seção que o ensina.

### Ações e entradas

| Componente | Para que serve |
|------------|----------------|
| [`Button`](https://ui.equantic.tech/docs/api-Button) | Uma ação, em dez variantes semânticas e quatro tamanhos. |
| [`IconButton`](https://ui.equantic.tech/docs/api-IconButton) | Uma ação mostrada só por um glifo, com o nome que o leitor de tela anuncia. |
| [`TextInput`](https://ui.equantic.tech/docs/api-TextInput) | Uma linha de texto, com um título em cima e uma linha de ajuda ou de erro embaixo. |
| [`SearchField`](https://ui.equantic.tech/docs/api-SearchField) | Uma busca, com o Enter para enviá-la à parte de cada tecla. |
| [`Checkbox`](https://ui.equantic.tech/docs/api-Checkbox) | Um sim ou um não, ou um estado misto para um grupo. |
| [`Switch`](https://ui.equantic.tech/docs/api-Switch) | Uma configuração que vale no momento em que é alternada. |
| [`RadioGroup`](https://ui.equantic.tech/docs/api-RadioGroup) | Uma entre duas a cinco opções, todas visíveis. |
| [`Select`](https://ui.equantic.tech/docs/api-Select) | Uma entre muitas opções, numa lista que abre sob o campo. |
| [`SegmentedControl`](https://ui.equantic.tech/docs/api-SegmentedControl) | Uma entre duas a quatro escolhas numa faixa, que filtra a vista atual. |
| [`Slider`](https://ui.equantic.tech/docs/api-Slider) | Um valor aproximado numa faixa, de 0 a 1 se você não disser outra. |
| [`Stepper`](https://ui.equantic.tech/docs/api-Stepper) | Um número inteiro com limites, um passo de cada vez. |
| [`NumberInput`](FieldsAndStyles-pt-BR#um-número-inteiro-com-a-sua-unidade-numberinput) | Um número inteiro digitado com a sua unidade. |
| [`MoneyInput`](FieldsAndStyles-pt-BR#dinheiro-moneyinput-e-currency) | Um valor em dinheiro, numa moeda. |

```csharp
Column(gap: Space.S4, children:
[
    new TextInput(_email, v => SetState(() => _email = v), title: "Work email", kind: TextEntryKind.Email),
    new Select(["Personal", "Business"], _account, i => SetState(() => _account = i), title: "Account"),
    new Checkbox(_accepted, () => SetState(() => _accepted = !_accepted), title: "I accept the terms"),
    new Button("Create account", onPressed: CreateAccount) { Disabled = !_accepted },
])
```

### Superfícies e exibição

| Componente | Para que serve |
|------------|----------------|
| [`Card`](https://ui.equantic.tech/docs/api-Card) | Uma superfície que agrupa um filho: elevada, contornada ou preenchida. |
| [`Divider`](https://ui.equantic.tech/docs/api-Divider) | Um fio entre grupos de conteúdo. |
| [`Badge`](https://ui.equantic.tech/docs/api-Badge) | Uma contagem, ou um ponto que só marca presença. |
| [`Chip`](https://ui.equantic.tech/docs/api-Chip) | Um rótulo curto para um filtro, uma tag ou uma entidade, que pode ser selecionado ou removido. |
| [`Avatar`](https://ui.equantic.tech/docs/api-Avatar) | Uma pessoa: uma foto, as iniciais ou um glifo neutro, com um ponto de presença. |
| [`Banner`](https://ui.equantic.tech/docs/api-Banner) | Uma mensagem sobre a página que fica no fluxo dela, com até duas ações. |
| [`ProgressBar`](https://ui.equantic.tech/docs/api-ProgressBar) | O progresso numa trilha, medido ou não. |
| [`EmptyState`](https://ui.equantic.tech/docs/api-EmptyState) | O que uma coleção mostra quando está vazia, e a ação que a preenche. |
| [`Skeleton`](https://ui.equantic.tech/docs/api-EmptyState) | A forma de um conteúdo que ainda está carregando. |

```csharp
new Card(Column(gap: Space.S3, children:
[
    Row(gap: Space.S3, cross: CrossAlign.Center, children:
    [
        Avatar("AB", name: "Ana Beatriz", status: PresenceStatus.Online),
        Text("Ana Beatriz", TypeRole.Title),
        new Chip("Admin", ChipKind.Tag),
    ]),
    new ProgressBar(0.6f) { Label = "Profile complete" },
]), CardKind.Outlined)
```

### Navegação

| Componente | Para que serve |
|------------|----------------|
| [`AppBar`](https://ui.equantic.tech/docs/api-AppBar) | A barra no topo de uma tela: um título, uma ação antes dele e outras depois. |
| [`Tabs`](https://ui.equantic.tech/docs/api-Tabs) | Vistas irmãs dentro de uma tela. |
| [`BottomNavigation`](https://ui.equantic.tech/docs/api-BottomNavigation) | De três a cinco destinos principais na base de um telefone. |
| [`NavigationRail`](#os-mesmos-destinos-para-qualquer-largura-de-janela) | Os mesmos destinos na borda inicial de um tablet. |
| [`Drawer`](https://ui.equantic.tech/docs/api-Drawer) | Destinos num painel lateral, para mais do que uma barra ou um rail comportam. |
| [`Menu`](https://ui.equantic.tech/docs/api-Menu) | Uma lista de ações ancorada a um gatilho. |
| [`Breadcrumb`](https://ui.equantic.tech/docs/api-Breadcrumb) | O caminho de volta numa hierarquia, numa tela larga. |
| [`Pagination`](https://ui.equantic.tech/docs/api-Pagination) | Um resultado longo, página a página. |
| [`PageIndicator`](https://ui.equantic.tech/docs/api-PageIndicator) | A posição num carrossel ou num onboarding. |
| [`ListDetail`](#listdetail-uma-lista-ao-lado-de-um-detalhe) | Uma lista ao lado de um detalhe, um painel de cada vez num telefone. |

```csharp
NavItem[] destinations =
[
    new(Icon(Icons.Mail), "Inbox"),
    new(Icon(Icons.Calendar), "Agenda"),
    new(Icon(Icons.Person), "Profile"),
];
return new AdaptiveNode(
    Column(children: [Screen(), new BottomNavigation(destinations, _tab, i => SetState(() => _tab = i))]),
    expanded: Row(children: [new NavigationRail(destinations, _tab, i => SetState(() => _tab = i)), Screen()]));
```

#### Os mesmos destinos para qualquer largura de janela

*Desde **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="class NavigationRail" src="src/eQuantic.UI.Components" -->

A barra e o rail são os mesmos destinos para duas larguras de janela: entregue uma lista de
`NavItem` aos dois dentro de um `AdaptiveNode`, como acima, e o shell acompanha a janela, a barra
embaixo num telefone e o rail na borda inicial de um tablet, sem nenhum listener e sem um segundo
estado. A barra aceita de 3 a 5 destinos e o rail de 3 a 7; passando disso, a resposta é um `Drawer`
nos dois. O título, o slot inicial e as ações da app bar, e o ícone de um destino, são nós seus, não
strings nem glifos do catálogo ([A navegação recebe o seu próprio conteúdo](FieldsAndStyles-pt-BR#a-navegação-recebe-o-seu-próprio-conteúdo)).

#### Onde ficam os destinos do rail

*Desde **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="TheRailsDestinationsSitWhereTheAppSays" src="tests/eQuantic.UI.Web.Tests" -->

Os destinos do rail ficam onde o `Alignment` dele disser: no topo por padrão, onde o Material os põe,
ou no centro quando há um header.

#### ListDetail: uma lista ao lado de um detalhe

*Desde **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="class ListDetail" src="src/eQuantic.UI.Components" -->

O `ListDetail` é a terceira forma, e o primeiro componente do catálogo que é ele próprio ADAPTATIVO:
uma lista ao lado de um detalhe numa janela larga, um painel de cada vez num telefone.

O app é dono dos DADOS: um builder para a lista, e outro para o detalhe quando algo é escolhido. O
componente é dono da REGRA, que é a parte que todo app ia escrever de novo, e ia escrever duas vezes,
porque as duas larguras parecem duas telas diferentes e não são:

```csharp
ListDetail(
    list: () => Inbox.List(_selected, index => SetState(() => _selected = index)),
    detail: _selected is { } chosen ? () => Inbox.Detail(context.Theme, chosen) : null,
    onBack: () => SetState(() => _selected = null),
    listTitle: () => "Inbox",
    title: () => _selected is { } open ? Inbox.Items[open].Title : null,
    placeholder: EmptyState(Icon(Icons.Mail), "Pick a message",
        "Choose one on the left and it opens here."))
```

Um campo responde pelas duas formas. Num telefone, `Detail` nulo é um LUGAR: a lista é a tela, e o
voltar desescolhe; acima do `TwoPaneFrom` (840dp, a classe Expanded da spec) é apenas uma ausência,
preenchida pelo `Placeholder`. A afordância de voltar é desenhada SÓ no painel compacto: na largura,
os dois painéis estão visíveis, e um controle que te devolve para algo que você já vê é exatamente
como um layout adaptativo passa a parecer quebrado. O
`dotnet new equantic-native --shell list-detail` escafolda exatamente a chamada acima.

O detalhe compacto responde ao VOLTAR: ele liga o Escape ao `OnBack`, a tecla com que um desktop
fecha uma camada e a mesma para onde o shell Android do Photon manda o gesto de voltar
([Photon](Photon-pt-BR#o-voltar-do-sistema)). Assim, num telefone o voltar sai do detalhe para a
lista, e numa janela estreita do navegador o Escape faz o mesmo. Nada mais o liga: na largura, os dois
painéis estão na tela, e com a lista na tela o voltar é do sistema, que sai do app.

Uma cerca honesta, sobre a troca de painel no compacto, que é uma navegação e não só um re-layout: o
foco do teclado fica onde estava em vez de ir para o painel que chegou (o vocabulário ainda não tem um
"foque esta subárvore" neutro de alvo).

#### Os títulos do ListDetail recebem o seu próprio conteúdo

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="Func<VisualNode?>? listTitle" src="src/eQuantic.UI.Components" -->

O título da lista e o do detalhe são builders como os painéis, `Func<VisualNode?>?`, porque cada um é desenhado nas
duas formas. São argumentos depois do `onBack`. Uma string
é lida pela lambda, e qualquer nó do próprio app, um glifo ao lado das palavras ou uma contagem, é o título da barra e
o seu cabeçalho:

```csharp
ListDetail(
    list: () => Inbox.List(_selected, index => SetState(() => _selected = index)),
    detail: _selected is { } chosen ? () => Inbox.Detail(context.Theme, chosen) : null,
    onBack: () => SetState(() => _selected = null),
    listTitle: () => Row(gap: Space.S2, children: [Icon(Icons.Mail), Text("Inbox")]),
    title: () => _selected is { } open ? Inbox.Items[open].Title : null,
    placeholder: EmptyState(Icon(Icons.Mail), "Pick a message",
        "Choose one on the left and it opens here."))
```

O builder do detalhe também roda sem nada escolhido, para o painel largo que mostra o placeholder, então ele responde
por esse caso também, e um builder que não devolve nada não desenha barra.

#### Um título nomeia a tela

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="int headingLevel = 1" src="src/eQuantic.UI.Components" -->

Uma tela tem um só cabeçalho de nível 1, e uma janela larga mostra os dois títulos. O da lista é esse cabeçalho e o do
detalhe fica um nível abaixo, então quem lê pulando de cabeçalho em cabeçalho encontra "Inbox" e, abaixo dele, o que
está aberto. Num telefone o único painel na tela tem o cabeçalho de nível 1, e também o tem o detalhe quando a lista não
tem título.

Sob uma barra sua que já nomeia a tela, diga o nível em que a lista com detalhe começa. Duas barras que você põe lado a
lado recebem o mesmo argumento:

```csharp
// sob AppBar("Mail"): o título da lista é um 2 e o do item aberto um 3
ListDetail(list, detail, listTitle: () => "Inbox", title: () => open?.Title, headingLevel: 2)
// sobre um segundo painel, ao lado da barra que nomeia a tela
AppBar("Message", headingLevel: 2)
```

`headingLevel` vai de 1 a 6 e lança uma exceção em qualquer outro número. Ele não muda nada do que é desenhado.
`SliverAppBar` também o recebe.

### Overlays

| Componente | Para que serve |
|------------|----------------|
| [`Dialog`](https://ui.equantic.tech/docs/api-Dialog) | Uma decisão que interrompe, com no máximo duas ações. |
| [`BottomSheet`](https://ui.equantic.tech/docs/api-BottomSheet) | Uma superfície que sobe da base e se dispensa arrastando para baixo. |
| [`Toast`](https://ui.equantic.tech/docs/api-Toast) | Uma confirmação curta do que aconteceu, com no máximo uma ação. |
| [`Popover`](https://ui.equantic.tech/docs/api-Popover) | Uma pequena superfície ancorada ao gatilho, para conteúdo secundário. |
| [`Tooltip`](https://ui.equantic.tech/docs/api-Tooltip) | O nome de um controle só de ícone, no hover ou num toque longo, sem JavaScript. |

Um overlay está na tela enquanto a página o constrói, e some quando ela deixa de construí-lo: não há
`Show()` para chamar nem nada para fechar.

```csharp
_confirming
    ? new Dialog("Delete card?", "Its automatic payments will stop.",
    [
        new DialogAction("Keep card", () => SetState(() => _confirming = false), Variant.Ghost),
        new DialogAction("Delete", DeleteCard, Variant.Destructive),
    ])
    : new Button("Delete card", Variant.Destructive, onPressed: () => SetState(() => _confirming = true))
```

### Listas e dados

| Componente | Para que serve |
|------------|----------------|
| [`List`](https://ui.equantic.tech/docs/api-List) e `ListItem` | Linhas com título, subtítulo e slots antes e depois. |
| [`ListView`](https://ui.equantic.tech/docs/api-ListView) | Uma lista que só constrói as linhas na tela, para milhares delas. |
| [`Accordion`](https://ui.equantic.tech/docs/api-Accordion) | Linhas que abrem para mostrar mais. |
| [`Table`](https://ui.equantic.tech/docs/api-Table) | Linhas e colunas de valores simples. |
| [`DataTable`](https://ui.equantic.tech/docs/api-Table) | Uma tabela que a pessoa ordena, seleciona e redimensiona. |
| [`TableView`](TableView-pt-BR) | Uma janela para uma grade em dois eixos. |
| [`TreeView`](ListsAndData-pt-BR#treeview-uma-árvore-que-o-teclado-percorre) | Uma árvore que carrega conforme abre. |
| [`Spreadsheet`](ListsAndData-pt-BR#spreadsheet-a-grade-editável) | Uma grade de células editável, com fórmulas. |

```csharp
ListView(count: _messages.Count, itemExtent: 68, itemBuilder: i =>
    ListItem(_messages[i].From, _messages[i].Subject, onPressed: () => Open(i),
        leading: Avatar(_messages[i].From)),
    height: SizeValue.Fill)
```

Um limite, nomeado porque é uma lacuna e não uma escolha: uma lista selecionável ainda é uma
sequência de paradas de Tab separadas, não uma parada única com ↑/↓ e Espaço. Por isso o
`ListItem.Selected` declara `aria-current="page"`, um destino de navegação, e não `aria-selected`
num `listbox`, que precisaria da parada única que a `List` ainda não dá.

#### A altura de uma linha e o seu divisor

*Desde **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="class ListHandoffFidelityTests" src="tests/eQuantic.UI.Web.Tests" -->

Uma linha tem 52, 68 ou 88 de altura para uma, duas e três linhas (o `subtitleLines: 2` pede a
terceira, para um subtítulo de configuração poder ocupar uma segunda frase), e a `List` recua cada
divisor até onde a linha de cima começa o texto, para que o fio nunca corte um ícone. Ela lê isso do
slot: um `Icon` carrega o seu tamanho e um `Avatar` o seu degrau, e só um slot que o app construiu
por conta própria declara um `LeadingWidth`.

### Toque

| Componente | Para que serve |
|------------|----------------|
| [`PullToRefresh`](https://ui.equantic.tech/docs/api-PullToRefresh) | Uma lista que se atualiza ao ser puxada além do topo. |
| [`SwipeableRow`](https://ui.equantic.tech/docs/api-SwipeableRow) | Uma ação revelada ao deslizar uma linha. |

```csharp
new PullToRefresh(Inbox(), onRefresh: () => _ = ReloadAsync()) { Refreshing = _loading }
```

### Código

| Componente | Para que serve |
|------------|----------------|
| [`CodeBlock`](https://ui.equantic.tech/docs/api-CodeBlock) | Código destacado que o leitor pode copiar. |
| [`CodeEditor`](CodeEditor-pt-BR) | Código que a pessoa edita: cursor, seleção, teclado e sugestões. |

```csharp
new CodeBlock(_source, "csharp") { Caption = "Program.cs", ShowLineNumbers = true }
```

## Veja também

- [Interação e acessibilidade](Interaction-pt-BR)
- [Campos e estilos](FieldsAndStyles-pt-BR)
- [Listas e dados](ListsAndData-pt-BR)
- [Layout, links e overlays](LayoutLinksAndOverlays-pt-BR)
- [Componentes write-once](WriteOnceComponents-pt-BR): a arquitetura compartilhada sobre a qual estes componentes andam
- [Design System](DesignSystem-pt-BR): tokens, densidade, tematização, o motor de estilo atômico
- [Editor de código](CodeEditor-pt-BR): o modelo do editor, o `CodeBlock` e o `CodeEditor`
- [Integração com o servidor](ServerIntegration-pt-BR): SSR, SEO e configuração do servidor
