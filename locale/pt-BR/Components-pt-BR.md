# Componentes

> 🌐 Esta página em: [English](Components) · **Português** · [Español](Components-es) · [Français](Components-fr) · [Deutsch](Components-de)

A biblioteca de componentes (`eQuantic.UI.Components`) é **write-once**: cada componente é autorado
uma vez em C# contra o vocabulário abstrato do `eQuantic.UI.Primitives`, e realizado por alvo, DOM +
CSS no web, pixels de GPU pelo [Photon](Photon-pt-BR) no nativo. Não são "duas APIs parecidas", é
literalmente a mesma classe. A arquitetura (camadas, realizadores, paridade de hidratação) está
documentada em [Componentes write-once](WriteOnceComponents-pt-BR).

## O modelo de componente

| Tipo | Descrição |
|------|-------------|
| `StatelessComponent` | Depende só das propriedades dele. Sobrescreva `Build(ComponentContext)` para devolver a árvore. |
| `StatefulComponent` | Guarda estado interno persistente; o `SetState` dispara uma reconstrução. |

O `ComponentContext` é a porta sem modos por onde entra tudo que depende do alvo: o tema, a
[Densidade](DesignSystem-pt-BR), a medição de texto (`MeasureText`/`MonoAdvance`) e os serviços de
capacidade tomados por construtor (`IThemeController`, `ITextClipboard`, capacidades de dispositivo).
Os componentes autoram **tokens, nunca cores resolvidas**, então uma árvore construída realiza em
claro ou escuro.

Os eventos são propriedades tipadas (`OnPressed`, `OnChanged`, `OnSelectionChanged`, …) carregando
delegates C#; o mesmo handler roda nos dois alvos.

> A camada web de baixo nível (`HtmlElement`, `ClassName`, `DynamicElement`) continua existindo para
> as saídas de emergência só-web. Veja [Estilo](Styling-pt-BR).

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

O que uma base NÃO pode carregar é um `[ServerAction]`. O servidor registra uma ação sob o nome do
componente CONCRETO, porque ele pula os tipos abstratos e percorre os métodos herdados, então uma
ação declarada na base seria invocada sob um id que nada serve, e a página receberia "action not
found" sem erro de nenhum dos lados. O `EQ2012` recusa a forma: declare a ação no componente
concreto. No componente em si o `[ServerAction]` vale igual, stateful ou stateless.

## Catálogo

**Ações e entradas**: `Button`, `IconButton`, `TextInput`, `SearchField`, `Checkbox`, `Switch`,
`RadioGroup`, `Select`, `Slider`, `Stepper`, `NumberInput`, `MoneyInput`, `SegmentedControl`.

**Superfícies e exibição**: `Card`, `Divider`, `Badge`, `Chip`, `Avatar`, `Banner`, `ProgressBar`,
`EmptyState`, `Skeleton`.

**Navegação**: `Tabs`, `AppBar`, `BottomNavigation`, `NavigationRail`, `Breadcrumb`, `Pagination`,
`PageIndicator`, `Menu`, `Drawer`. A barra e a rail são os MESMOS destinos para duas larguras de
janela: entregue uma lista de `NavItem` às duas dentro de um `AdaptiveNode` e o shell acompanha a
janela, barra embaixo no telefone e rail na borda inicial no tablet, sem nenhum listener e sem um
segundo estado. A barra aceita de 3 a 5 destinos, a rail de 3 a 7 (ela é mais alta do que a barra é
larga); passando disso a resposta é um `Drawer` nas duas. O título, o slot `leading` e as ações da barra, e o ícone de um destino, são nós, não strings nem glifos do catálogo ([A navegação recebe o seu próprio conteúdo](#a-navegação-recebe-o-seu-próprio-conteúdo)).

*Desde **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="class NavigationRail" src="src/eQuantic.UI.Components" -->

A barra e o rail compartilham o MODELO de destino, não as métricas: o handoff dá métricas próprias
a cada um (B4: pílula 56×26, glifo Md 24, rótulo 11/700; C16: pílula 52×30 numa célula 80×56, Dense
20, um Caption 12 que vai a 700 quando selecionado, e uma borda de 1dp na aresta final). O rail tinha
sido construído a partir da barra, então era a barra de lado, e três shells desenhavam a borda que
ele agora pinta sozinho.

*Desde **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="class NavigationHandoffFidelityTests" src="tests/eQuantic.UI.Web.Tests" -->

Os destinos do rail ficam onde o `Alignment` disser (o topo do Material por padrão, o centro quando
há um header). Ele recebe o `MainAlign` do próprio vocabulário em vez de um enum com cara de rail, e
esperava por uma fatia do transpilador, não por uma de design: um componente que repassa a
propriedade enum dele para um slot do vocabulário precisava que essa propriedade chegasse ao gêmeo
como UNIÃO e não como string pelada.

*Desde **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="TheRailsDestinationsSitWhereTheAppSays" src="tests/eQuantic.UI.Web.Tests" -->

O `ListDetail` é a terceira forma, e o primeiro componente do catálogo que é ele próprio ADAPTATIVO:
uma lista ao lado de um detalhe numa janela larga, um painel de cada vez num telefone.

*Desde **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="class ListDetail" src="src/eQuantic.UI.Components" -->

O app é dono dos DADOS: um builder para a lista, e outro para o detalhe quando algo é escolhido. O
componente é dono da REGRA, que é a parte que todo app ia escrever de novo, e ia escrever duas vezes,
porque as duas larguras parecem duas telas diferentes e não são:

```csharp
new ListDetail(
    list: () => Inbox.List(_selected, index => SetState(() => _selected = index)),
    detail: _selected is { } chosen ? () => Inbox.Detail(context.Theme, chosen) : null,
    onBack: () => SetState(() => _selected = null))
{
    ListTitle = "Inbox",
    Title = _selected is { } open ? Inbox.Items[open].Title : null,
    Placeholder = EmptyState(Icon(Icons.Mail), "Pick a message",
        "Choose one on the left and it opens here."),
}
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

**Overlays**: `Dialog`, `Toast`, `BottomSheet` (arrastar para dispensar), `Popover`, `Tooltip`
(revelado por hover, só ponteiro, zero JS).

**Listas e dados**: `List`/`ListItem`, `ListView` (com reciclagem, abaixo), `Accordion`, `Table`,
`DataTable`, [`TableView`](TableView-pt-BR) (uma janela para uma grade em dois eixos), `Spreadsheet`
(abaixo), `TreeView` (uma árvore que carrega conforme abre, abaixo).

Uma linha tem 52 / 68 / 88 de altura para uma, duas e três linhas (o `SubtitleLines = 2` pede a
terceira, que existe para um subtítulo de configuração poder ocupar uma segunda frase), e a `List`
recua cada divisor até onde a linha DE CIMA começa o texto dela: 16 + leading + gap, para que o fio
nunca corte um ícone. Ela deriva esse número do slot: um `Icon` carrega o tamanho dele e um `Avatar`
o degrau dele, e só um slot que o app construiu por conta própria precisa declarar `LeadingWidth`.

*Desde **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="class ListHandoffFidelityTests" src="tests/eQuantic.UI.Web.Tests" -->

Uma cerca, nomeada porque é lacuna e não preferência: uma lista SELECIONÁVEL ainda é uma sequência de
paradas de Tab individuais, não uma parada única com ↑/↓ e Espaço. Por isso o `ListItem.Selected`
declara `aria-current="page"` (destino de navegação) e não `aria-selected` num `listbox`: a parada
que caminha pertence ao contêiner, e até a `List` compô-la, uma linha `option` sairia da ordem de Tab
sem nada para recolocá-la.

**Interação por toque**: `PullToRefresh`, `SwipeableRow`. Uma linha que descansa aberta guarda o
transform que a sua própria caixa desenha, o do hover incluído: o deslocamento é o `translate`
individual que o browser aplica junto com o `transform`, como o Photon compõe os dois, e um gesto
que termina antes de abrir desliza de volta (*desde 0.2.0-preview.61*).

**Código**: `CodeBlock` (só leitura) e `CodeEditor` (cursor, seleção, teclado). O modelo completo e as
duas superfícies estão documentados na página do [Editor de código](CodeEditor-pt-BR).

Cada componente vem com pinos do realizador web, imagens golden nativas (claro + escuro), fixtures
transpiladas pinadas executadas no vitest, e o showroom vivo (`/` e `/shared` no DefaultUIDashboard:
SSR + identidade de hidratação + interação verificados de ponta a ponta pela suíte do Playwright). Os
sistemas que vêm junto com a biblioteca: o sistema de movimento por transição de estado (entrada/saída
de Presence), o pipeline de ponteiro (hover, arrastar para dispensar com folga/cancelamento/deslize), o
compositor de rolagem (fixação `Pinned` de verdade), os overlays ancorados, e a gestão de foco modal
(abaixo).

## O contrato de interação

O contrato de interação do design system (spec §10) é implementado pelos realizadores, então cada
componente o herda em vez de improvisar por conta. O que segue é o comportamento publicado.

### O hover é derivado, e nunca dispara no toque

*Desde **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol="MidpointWith" src="src/eQuantic.UI.Primitives" -->

Não existe um sexto slot de cor: o preenchimento de hover de um controle preenchido é **derivado** (o
ponto médio de canal de `Base` → `Pressed`, exposto como `VariantColors.Hover`), e as variantes
discretas (Outline, Ghost, `IconButton` Standard) fazem hover em `SurfaceSubtle`, o preenchimento que o
estado pressionado delas já usa. O `Button` e o `IconButton` autoram isso; no web, toda regra `:hover`
que o motor atômico emite vive atrás de `@media (hover: hover)`, então o hover grudento de toque de um
browser não acha regra nenhuma, e no Photon um movimento marcado como toque pula o hover inteiramente. O
pressionado sempre vence o hover, e a entrada/saída de hover pega o mesmo degrau de 100 ms do feedback
de pressionado.

### Controles de seleção compostos são UMA parada de Tab

*Desde **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol="PressableRole" src="src/eQuantic.UI.Primitives" -->

O `RadioGroup` e o `SegmentedControl` seguem o contrato nativo do `<input type=radio>`: o grupo é um
único `role="radiogroup"` focável carregando o nome do grupo, as setas movem a seleção e dão a volta nas
pontas (Baixo é *próximo* num radiogroup: ordem de leitura, não valor de slider), e cada opção é um
`role="radio"` declarando `aria-checked`, fora da ordem de tabulação, ainda pressionável por ponteiro. O
vocabulário carrega isso como `PressableRole.Radio`, e a forma foi adotada pelos compostos desde
então: os itens do `Tabs` são `role="tab"` declarando `aria-selected` (uma aba é escolhida, não
marcada) sob a parada única da tira, e as linhas de Menu/Select são `menuitem`/`option` (abaixo).

### As opções de um grupo de rádio recebem um builder

*Desde **0.2.0-preview.73***  <!-- eq:since 0.2.0-preview.73 symbol="Func<int, VisualNode>? optionBuilder" src="src/eQuantic.UI.Components" -->

`optionBuilder` desenha o que uma opção mostra, pelo seu índice, ao lado do anel que o grupo mantém:

```csharp
RadioGroup(plans, selected, onChanged,
    optionBuilder: i => Row(gap: Space.S2, children: [Text(plans[i]), Text(prices[i], TypeRole.Caption)]))
```

O nome da opção em `options` continua sendo o seu nome acessível, então um leitor anuncia o plano enquanto a
tela o mostra com o seu preço, e o grupo mantém a sua única parada de Tab, as suas setas e as suas linhas. Um
texto a que o builder não dá cor recebe a da opção, esmaecida enquanto o grupo está desabilitado.

### Os itens de um menu recebem um builder

*Desde **0.2.0-preview.77***  <!-- eq:since 0.2.0-preview.77 symbol="Func<int, VisualNode>? itemBuilder" src="src/eQuantic.UI.Components" -->

`itemBuilder` desenha o que um item de um `Menu` ou de um `ContextMenu` mostra, pelo seu índice, na linha que o
menu mantém:

```csharp
Menu(trigger, items, onSelect,
    itemBuilder: i => Row(gap: Space.S2, children: [Text(items[i].Label), Text(shortcuts[i], TypeRole.Caption)]))
```

O `Label` do item continua sendo o seu nome acessível, então um leitor anuncia o comando enquanto a tela o
mostra com o seu atalho, e o menu mantém as suas linhas, o destaque do teclado e os seus toques. Um texto a que
o builder não dá cor recebe a do item, a destrutiva para um item destrutivo.

### Um botão, um chip ou uma marcação mostra o conteúdo do próprio app

*Desde **0.2.0-preview.76***  <!-- eq:since 0.2.0-preview.76 symbol="public VisualNode? Avatar" src="src/eQuantic.UI.Components" -->

`Button`, `FormSubmit` e `Chip` recebem um `child`, e `Checkbox` e `RadioGroup` um `title`, cada um um nó: uma string
como antes, ou uma linha com um ícone, um selo ou um componente do próprio app. Um texto que não diz o seu próprio
visual é desenhado como o rótulo do controle sempre foi, e um `Icon` no tamanho dos ícones do próprio controle.

```csharp
Button(Row(gap: Space.S2, children: [Icon(Icons.Plus), Text("New invoice")]), onPressed: Create)
Chip("Ana", onPressed: Toggle, avatar: Icon(Icons.Person))
RadioGroup(plans, selected, onPicked, title: Row(gap: Space.S1, children: [Icon(Icons.Info), Text("Plan")]))
```

Um controle é nomeado pelas palavras do seu conteúdo, na web e no Photon, então um filho que é um componente do
próprio app continua nomeando o botão. Um grupo de rádio é nomeado pelo seu título, que é a parte ao seu lado (veja
"Uma parte nomeia ou descreve o que está ao seu lado" abaixo). Uma caixa de seleção é nomeada pelo seu título, que
é a parte dentro dela, então um cabeçalho ao lado de uma lista de caixas de seleção nomeia o grupo em volta delas. Um
grupo de rádio desabilitado, ou sem opções, não é grupo, e o seu título é lido como o texto que é. O `avatar` de um chip é desenhado antes do seu filho,
e um chip de filtro selecionado desenha a sua marca no lugar do avatar, então o chip mantém a sua largura quando
alterna.

### Uma linha, uma seção ou uma ação mostra o conteúdo do próprio app

*Desde **0.2.0-preview.76***  <!-- eq:since 0.2.0-preview.76 symbol="public VisualNode ActionTitle" src="src/eQuantic.UI.Components" -->

Um `ListItem` recebe o seu `title` e o seu `subtitle` como nós, um `AccordionItem` o seu `Title`, e um `SwipeableRow` o
`actionTitle` que a sua ação revelada mostra. Uma string funciona como antes, e um texto que não nomeia visual próprio
é desenhado como o título da linha, a sua legenda, o cabeçalho da seção ou as palavras da ação sempre foram.

```csharp
ListItem(Row(gap: Space.S1, children: [Text("Inbox"), Badge(3)]), "3 new", onPressed: Open)
new AccordionItem(Row(gap: Space.S2, children: [Icon(Icons.Info), Text("Shipping")])) { Content = details }
new SwipeableRow(row, actionTitle: "Archive", Icons.Check, onAction: Archive)
```

Uma linha que se toca, o cabeçalho de uma seção e uma ação revelada são nomeados pelas palavras do seu conteúdo, na web
e no Photon. Uma linha é lida pelo seu título e pelo seu subtítulo juntos, como o `ListTile` do Flutter os junta.

### Um diálogo, um aviso, um tooltip ou um avatar mostra o conteúdo do próprio app

*Desde **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="public VisualNode Message" src="src/eQuantic.UI.Components" -->

O que esses componentes mostram é um nó, uma linha com um ícone, um valor em negrito ou um componente do próprio app, e
uma string funciona como antes. Um `Dialog` recebe `title`, `content` e `actions`, uma `DialogAction` o seu `Child`, um
`Toast` o seu `content` e a sua `action`, um `Banner` o seu `title` e o seu `content`, um `Tooltip` a sua `message`, um
`EmptyState` o seu `icon`, `title` e `content`, e um `Avatar` o seu `child`. Cada texto que não nomeia visual próprio é
desenhado no visual que o componente sempre lhe deu, e um nó que nomeia o seu próprio visual o mantém.

```csharp
Dialog(Row(gap: Space.S2, children: [Icon(Icons.Warning), "Delete card?"]),
    Row(children: ["Its ", Text("automatic payments", TypeRole.Label), " will stop."]),
    [new DialogAction("Keep", Close, Variant.Ghost), new DialogAction("Delete", Delete, Variant.Destructive)])
Toast(Row(children: ["Sent ", Text("€120.00", TypeRole.Label)]), action: "Undo", onAction: Undo)
Banner(Variant.Warning, "Offline", content: Row(children: ["Changes sync when ", Link("/status", "you reconnect")]))
EmptyState(Image("/empty-inbox.svg", 48, 48), "Inbox zero", "Nothing waits for you.")
Tooltip(IconButton(Icon(Icons.Search), "Search"), Row(gap: Space.S1, children: ["Search", Text("⌘K", TypeRole.Label)]))
Avatar("JD", name: "Jane Doe")
```

Um diálogo é nomeado pelo seu título, seja qual for: o título é uma `LabelPart` que nomeia só o diálogo
(`NamesContainer`, o `Semantics(namesRoute: true)` do Flutter), então um título que é um componente do próprio app
ainda o nomeia, e um campo no conteúdo, com rótulo ou sem, nunca toma o título. Um diálogo desenhado com `InFlow` não
tem camada a nomear, e o seu título é texto onde está. A ação de um diálogo, a `action` de um toast e a `message` de um
tooltip podem ser um componente do próprio app: uma ação é nomeada pelas palavras que tem dentro nos dois alvos, e um
tooltip é lido depois do nome da própria âncora. A web descreve a âncora pelas palavras do painel desenhado, então dois
tooltips cujas mensagens são componentes descrevem cada um a sua âncora.

O `icon` de um estado vazio é qualquer nó, um `Icon` de um pacote ou uma `Image` do próprio app. Ele é centralizado no
círculo, e um `Icon` que não nomeia tamanho nem cor é desenhado com os do círculo, enquanto um que nomeia os seus os
mantém. O `child` de um avatar é desenhado inteiro em uma linha, na cor do tom, e nenhum desenha o glifo de pessoa,
então passe as iniciais a desenhar. O tom nasce de `name:`, depois das palavras de um `child` string: um `child` que é
outro nó toma o primeiro tom da paleta a menos que o avatar receba um `name`, que é o que um app passa para manter tons
distintos. `name` também é o nome acessível de uma foto definida com `ImageSource`.

### Superfícies modais tomam o teclado, e devolvem

*Desde **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol="data-eq-trap" src="src/eQuantic.UI.Web" -->

Um `Overlay` modal e aberto (que é sobre o que o `Dialog`, o `Drawer` e o `BottomSheet` são
construídos) é um diálogo no web: `role="dialog"`, `aria-modal="true"` (a página atrás fica inerte para tecnologia
assistiva), e `tabindex="-1"` para que a própria camada seja o fallback de foco inicial (uma folha sem
nada focável foca a folha, conforme a spec). Enquanto está aberta, Tab e Shift+Tab circulam dentro dela e
uma guarda de `focusin` puxa de volta qualquer coisa que escape por outra rota; quando ela fecha
(removida, fechada mantendo a montagem pelo `Overlay.Motion`, ou no meio da animação de saída) **o foco
volta ao elemento que a abriu, em todo caminho de fechamento**. Diálogos empilham em último a entrar,
primeiro a sair. O `Toast` nunca prende (ele é a camada não modal), e o `Popover` deliberadamente não é
preso: um popover é uma superfície não modal, então o Tab sai dele.

O Photon prende o mesmo percurso. Enquanto um `Overlay` modal e aberto é mostrado, Tab e Shift+Tab
visitam só os controles do que está por cima e dão a volta dentro dele: um menu aberto no diálogo faz
parte do percurso, um toast não, e um diálogo sem controle segura o teclado sem nada focado atrás dele.
Nos dois alvos o controle que tem o foco responde primeiro ao Tab, então um editor de código num diálogo
indenta, e o diálogo só circula um Tab que o editor deixa passar.

Quando o elemento que abriu a camada já não existe ao fechar (o diálogo de confirmação apagou a linha cujo botão o abriu), o foco vai para o controle que agora está no lugar dele entre os que o Tab alcança abaixo da camada: o mesmo controle da linha seguinte, ou o último quando era a última linha, como o padrão de diálogo da WAI-ARIA pede um elemento lógico. Uma linha que só sai depois que o diálogo fechou, quando uma server action responde, passa o foco ao seu lugar nesse momento, a menos que o usuário o tenha movido, e de dois diálogos que fecham juntos, quem abriu o de baixo recebe o foco. O Photon faz tudo isso como a web: uma camada modal que abre toma o foco, no controle marcado `InitialFocus` ou no primeiro, e o devolve ao fechar, com o anel visível só quando o teclado a abriu (*Desde 0.2.0-preview.72*). Um diálogo aberto por um item de menu devolve o foco ao gatilho do menu: um item deixa o teclado no gatilho quando é pressionado, como as setas o deixam lá enquanto percorrem os itens, então o diálogo registra o gatilho mesmo que o item saia junto com o menu.

*Desde **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="data-eq-initial-focus" src="src/eQuantic.UI.Web" -->

A camada também diz o NOME dela (`Overlay.Label`, já que o `Dialog` passa o título como `aria-label`),
uma confirmação destrutiva é um `role="alertdialog"` anunciado assertivamente (`Overlay.Alert`), e
o foco inicial prefere a ação SEGURA: o `Dialog` marca o botão Ghost dele (`Button.InitialFocus`),
então Enter apertado por reflexo cancela em vez de destruir.

### As teclas de um componente respondem onde está o teclado

*Desde **0.2.0-preview.59***  <!-- eq:since 0.2.0-preview.59 symbol="bool FocusScoped" src="src/eQuantic.UI.Primitives" -->

Um `Shortcut` responde onde quer que esteja o teclado enquanto a sua subárvore está montada, e o
último montado ganha a combinação: é o que o ⌘K de uma paleta e o Escape de um diálogo precisam. As
teclas próprias de um componente são o outro tipo, e `FocusScoped` é para elas: a combinação só
responde enquanto o foco está dentro da subárvore, e uma tecla que nenhum escopo segura fica de fora,
para o browser no web.

```csharp
Shortcut(form, KeyChord.Command("s"), Save, focusScoped: true)
```

O ⌘F do editor de código e o F7 do diff são declarados assim. Com dois editores numa página, o ⌘F
abria a busca do último montado, onde quer que estivesse o teclado. Agora abre a busca do que está
sendo digitado, e com o teclado em nenhum deles o browser fica com a sua própria busca. Os
`Shortcuts` do Flutter respondem sempre ao foco: este é esse tipo, ao lado do da página inteira.

*Desde **0.2.0-preview.60***  <!-- eq:since 0.2.0-preview.60 symbol="bool Enabled" src="src/eQuantic.UI.Primitives" -->

Uma combinação que só vale enquanto algo está na tela fica na árvore e diz se está ativa com
`Enabled`: desligada, ela não liga nada, e a tecla segue para o que mais a pegaria, como uma `Action`
desabilitada a deixa passar no Flutter. Montada e desmontada em volta da sua subárvore, ela moveria
essa subárvore na árvore.

```csharp
Shortcut(layers, KeyChord.Escape, CloseFind, focusScoped: true, enabled: findOpen)
```

A barra de busca do editor de código fecha assim: o Escape fecha a barra do editor onde está o
teclado, na barra ou no código, e com a barra fechada um diálogo em volta do editor fica com o seu
próprio Escape. `Select`, `Menu`, `TimePicker` e `DatePicker` guardam as teclas do seu painel do
mesmo jeito, então abrir um painel não move nada na árvore e o foco do teclado fica onde estava.

*Desde **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="bool focusScoped = false" src="src/eQuantic.UI.Components" -->

A fábrica `Shortcut` recebe os dois, `focusScoped:` e `enabled:`, como o seu construtor, então uma tela os
passa como argumentos e nunca os define num inicializador.

De dois atalhos da mesma combinação em que um envolve o outro, responde o de dentro, na web e no
Photon, como no Flutter respondem primeiro os atalhos mais perto do foco: num diálogo, o Escape da
barra de busca fecha a barra, e o Escape seguinte fecha o diálogo.

Um atalho de Escape espera pelo editor de código ou pela planilha em que está o teclado, na web e no
Photon, enquanto ele tem algo seu para fechar: uma lista de completação, um cartão, um snippet sendo
percorrido, um segundo cursor, uma célula em edição. Num diálogo, o Escape fecha a lista ou cancela a
edição e o diálogo continua aberto; o Escape seguinte fecha o diálogo. Qualquer outro atalho continua
respondendo antes do editor, então o ⌘K de uma paleta é do app também dentro dele, e o voltar do
Android fecha o diálogo seja o que for que o editor tenha aberto.

### Os campos dizem à tecnologia assistiva o nome deles, e o erro

*Desde **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol=".eq-desc" src="src/eQuantic.UI.Web" -->

O `TextInput` dá à entrada o `title` dele como nome acessível, a legenda de ajuda/erro como
*descrição* acessível (associada por `aria-describedby`), e a condição de erro como `aria-invalid`.
A linha da legenda sob o campo é uma região viva em todos os alvos, presente desde o primeiro
quadro, então uma mensagem que aparece nela é anunciada uma vez, e quem percorre a página com um
leitor a encontra uma vez. O que um leitor de tela ouve é exatamente a string que a pessoa que
enxerga lê. O `SearchField` e a barra de busca do editor de código promovem o placeholder deles a um
nome de verdade: um placeholder some sob o texto, então ele nunca substitui um nome.

No Photon a condição de erro também é o estado do campo (#1967): o AppKit a lê como `AXInvalid`, que
é o que o WebKit informa para `aria-invalid`, e o Android como a marca de conteúdo inválido do nó. O
UIKit não tem esse estado na API pública, então no iOS o VoiceOver ouve a mensagem que a região viva
da legenda anuncia, e não um estado.

### O título, a ajuda e o erro de um campo são conteúdo

*Desde **0.2.0-preview.76***  <!-- eq:since 0.2.0-preview.76 symbol="bool TitleHidden" src="src/eQuantic.UI.Components" -->

```csharp
TextInput(_email, v => SetState(() => _email = v),
    title: Row(gap: Space.S1, children: [Icon(Icons.Mail), Text("Email")]),
    helper: Row(children: [Icon(Icons.Info), Text("We never share it.")]),
    error: _error)
```

`TextInput`, `FormInput`, `NumberInput`, `MoneyInput` e `DatePicker` recebem `title:`, `helper:` e `error:` como
um `VisualNode`, e uma string continua valendo. O título é desenhado acima do campo no papel Label e na cor
secundária, a menos que o nó diga o próprio visual. A ajuda e o erro são desenhados na linha da legenda. O título
nomeia o campo e a ajuda ou o erro o descreve, e um título que é um componente seu (um `Row` com um `Icon` e um
`Text`, por exemplo) nomeia o campo pelas palavras que desenha. Um `Select` recebe `hint:`, um nó, para o que o campo
fechado mostra antes de uma escolha, e desenha a palavra localizada do SDK quando não tem nenhum. Era
`placeholder:`. Um `FileUpload` recebe `title:` e `hint:` como nós. Um `Select` recebe `title:`, `semanticLabel:` e `titleHidden:` como os campos.

### Um formulário que desenha os próprios rótulos

*Desde **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="bool LabelHidden" src="src/eQuantic.UI.Components" -->

```csharp
Text("Delivery day", TypeRole.Label),
DatePicker(day, d => SetState(() => day = d), semanticLabel: "Delivery day", titleHidden: true),
```

Um formulário que posiciona ele mesmo seus rótulos, em uma coluna própria ou ao lado de cada campo,
mostraria o título de um campo uma segunda vez. `titleHidden:` no `TextInput`, no `DatePicker` e no
`DateTimePicker` (os dois títulos), ou `TitleHidden` no componente, não desenha nada no lugar do título.
`semanticLabel:` é o nome que nunca é desenhado, uma string, e nomeia o campo no lugar do título: um leitor de tela
o ouve uma vez, como quem enxerga vê o rótulo uma vez. `TextInput`, `FormInput`, `NumberInput`, `MoneyInput`,
`DatePicker` e `TimePicker` recebem `semanticLabel:`, e o `DateTimePicker` recebe `dateSemanticLabel:` e
`timeSemanticLabel:`. É o caminho para nomear um campo quando o formulário desenha os rótulos em uma célula própria,
como uma grade de rótulos ao lado de uma grade de campos, onde um `LabelPart` ao lado do campo alcançaria todos os
campos.

Um título oculto não desenha nada, então o campo precisa de um `semanticLabel`: o build recusa um título oculto sem
ele, com uma `InvalidOperationException` que cita `semanticLabel`.

### Um seletor é nomeado pelo seu título desenhado

*Desde **0.2.0-preview.76***  <!-- eq:since 0.2.0-preview.76 symbol="bool TitleHidden" src="src/eQuantic.UI.Components" -->

```csharp
TimePicker(_at, t => SetState(() => _at = t), title: "Pickup time", semanticLabel: "Pickup time")
DateTimePicker(_when, w => SetState(() => _when = w), dateTitle: "Day", timeTitle: "Time",
    dateSemanticLabel: "Pickup day", timeSemanticLabel: "Pickup time")
```

O `TimePicker` recebe `title:`, desenhado acima do seletor como o título de um campo, e `semanticLabel:`, que era o
`label:` dele e nunca foi desenhado. O `DateTimePicker` recebe `dateTitle:` e `timeTitle:`, desenhados acima de cada
metade, e `dateSemanticLabel:` e `timeSemanticLabel:`. Um seletor é nomeado pelas palavras que o seu título desenha, um componente seu inclusive, na web e no Photon
igualmente. O `semanticLabel:` o nomeia no lugar do título. Um seletor sem nenhum dos dois é nomeado pelo "Choose a
time" do SDK, então o app não repete as palavras do título no `semanticLabel`.

### Um seletor mostra o valor que recebe

*Desde **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="class DevelopmentNotices" src="src/eQuantic.UI.Primitives" -->

```csharp
DatePicker(_day, day => SetState(() => _day = day), title: "Day")   // handed back what it reported
```

Um `DatePicker`, um `TimePicker` ou um `DateTimePicker` mostra o valor que recebe e informa uma
escolha por `onChanged`, para a página guardar e devolver. Uma página que guarda o dia e entrega
`null` ao seletor (`DatePicker(null, ChooseDay)`) vê o campo vazio a cada redesenho enquanto o dia
continua escolhido por baixo. Em desenvolvimento o seletor avisa: o console do navegador, e o logger
de um app Photon em Development, recebem `A DatePicker reported 7/17/2026 through onChanged and was
drawn again with no date…`, uma vez para cada erro, e um `DateTimePicker` diz isso pelo momento,
nunca de novo pelas metades dele. Uma página em produção não diz nada, e não paga nada por isso.
*Como o Flutter resolve isso?* Um controller que a página possui; o React diz o mesmo de um input
que passa de controlado a não controlado.

### Um calendário começa a semana onde o app diz

*Desde **0.2.0-preview.75***  <!-- eq:since 0.2.0-preview.75 symbol="DayOfWeek? firstDayOfWeek" src="src/eQuantic.UI.Components" -->

```csharp
DatePicker(day, d => SetState(() => day = d), title: "Delivery day", firstDayOfWeek: DayOfWeek.Monday)
```

Um calendário começa as semanas no dia que a cultura indica, que é o do CLDR: domingo em pt-PT e nos Estados Unidos,
segunda-feira na maior parte da Europa. Um app cujos leitores contam a semana de outro jeito nomeia o dia com `firstDayOfWeek:`
em `Calendar`, `DatePicker` ou `DateTimePicker`, sem mudar a cultura. Ele começa as semanas da grade, encabeça a primeira
coluna e limita as teclas Home e End. Se for omitido, vale o dia da cultura, como antes.

### Num telefone, o calendário de um seletor de data sobe numa sheet

*Desde **0.2.0-preview.75***  <!-- eq:since 0.2.0-preview.75 symbol="SheetOpener" src="src/eQuantic.UI.Components" -->

Numa janela mais estreita que 600 dp, a de um telefone, um `DatePicker` abre o calendário num `BottomSheet` que sobe da
borda inferior, onde o polegar alcança. De uma janela média para cima ele abre no painel ancorado sob o campo, como antes.
O SDK decide pela classe de tamanho da janela, na web e no Photon, e o app não escreve nada: o campo continua digitável
em qualquer largura, o scrim, o Esc e um dia escolhido fecham a sheet, e o foco volta ao botão do calendário. Um leitor
de tela ouve a sheet como "Choose date": um `BottomSheet` recebe `label:`, o seu nome acessível, que qualquer sheet do
próprio app também pode passar.

### O estado de um check é um atributo, nunca o nome

*Desde **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="SemanticCheck" src="src/eQuantic.UI.Native.Components" -->

O `Checkbox` é um `role="checkbox"` e o `Switch` um `role="switch"`, cada um declarando o estado
como `aria-checked`, com `"mixed"` para o checkbox indeterminado, e só nele, regra do próprio ARIA. O
NOME acessível é para que o controle serve, e nunca muda quando o estado muda (um nome que alterna
lê como outro controle aparecendo). No nativo a árvore de semântica carrega a mesma resposta
(`SemanticCheck` Off/On/Mixed), que o macOS mapeia no valor numérico do `AXCheckBox`, e o VoiceOver
anuncia o estado **na língua do usuário**, e foi por isso que as antigas strings "Marcado"/"Ativado"
saíram do SDK por inteiro.

### Um slider diz o valor que tem

*Desde **0.2.0-preview.55***  <!-- eq:since 0.2.0-preview.55 symbol="record struct AdjustableValue" src="src/eQuantic.UI.Primitives" -->

Um `Slider` declara o VALOR, não só o nome: `aria-valuenow`, `aria-valuemin` e `aria-valuemax` na
web, e o valor do nó semântico no Photon, para o VoiceOver e o TalkBack anunciarem a mesma string. O
ARIA exige que `role="slider"` traga `aria-valuenow`, e todo slider antes desta versão anunciava o
rótulo e mais nada. Quando o número não é o que uma pessoa diria, `valueText` diz em palavras, e um
leitor de tela anuncia essas palavras EM VEZ do número:

```csharp
Slider(budget, onBudget, valueText: "R$ 400");
```

No vocabulário é o `Adjustable.Value`, um `RangeValue(Now, Min, Max)` com um `Text` opcional, e
o papel segue o valor: um `Adjustable` no papel padrão é um slider quando tem valor e um `group`
quando não tem, que é o que um contêiner focável ajustado pelas setas é. Um valor em `Tablist` ou
`Radiogroup`, papéis que não carregam valor, não é emitido.

### Uma região viva diz o que acabou de mudar

*Desde **0.2.0-preview.56***  <!-- eq:since 0.2.0-preview.56 symbol="class LiveRegion" src="src/eQuantic.UI.Primitives" -->

Algumas mudanças não têm foco que as carregue: um toast aparece, um banner troca o texto, um filtro
deixa três resultados onde havia quarenta. Um leitor de tela não diz nada sobre isso, a menos que a
região que mudou se anuncie. O `LiveRegion` envolve a parte que muda, e os dois realizadores a falam:
`aria-live` na web (`polite`, ou `assertive` para `LiveRegionUrgency.Assertive`) e o campo de anúncio
da semântica nativa no Photon, que é o que o VoiceOver e o TalkBack leem.

```csharp
LiveRegion(results, label: "Results");
```

O `Banner` e o `Toast` já trazem um, então o que eles dizem é anunciado sem o chamador pedir. O
anúncio é calculado UMA VEZ POR MUDANÇA, a partir do frame em que o conteúdo é desenhado, e não da
passada de semântica: essa passada responde a uma ponte da plataforma sempre que a tecnologia
assistiva pergunta, o que pode ser nunca, uma vez ou três vezes no mesmo frame, e um anúncio pendurado
nela se repetiria um número de vezes que ninguém escolheu.

### Uma subárvore é ouvida como uma só, ou não é ouvida

*Desde **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="class MergeSemantics" src="src/eQuantic.UI.Primitives" -->

Uma linha que desenha um switch ao lado do rótulo vira duas paradas para o leitor de tela: uma linha de texto e
um switch sem nome. E as iniciais que um avatar desenha são lidas antes do nome que a linha já diz. Dois
invólucros dizem o que o leitor deve ouvir, e nenhum dos dois desenha nada nem acrescenta geometria.

`MergeSemantics` faz da subárvore UMA parada, nomeada por tudo o que ela diz, na ordem de leitura. Quando há um
controle nela, a parada é o primeiro controle, com o papel, o valor e o estado dele, e pressionar a parada
pressiona o controle. Sem controle, a parada é um grupo nomeado do mesmo jeito. Um segundo controle continua
sendo uma parada própria. `ExcludeSemantics` tira a subárvore do que o leitor ouve, na web e em todas as pontes
nativas, e `excluding: false` desliga isso sem mudar a árvore.

```csharp
MergeSemantics(Row(children: [Text("Wi-Fi"), Switch(_on, Toggle)]));   // one switch, named "Wi-Fi"
Row(children: [ExcludeSemantics(Avatar("JD")), Text("Jane Doe")]);      // the initials are not read
```

Não envolva um controle em `ExcludeSemantics`: como o do Flutter, ele esconde tudo o que contém, então um
controle lá dentro continua recebendo o toque e o Tab sem que nenhum leitor possa dizer que ele existe. Na web,
a parada mesclada se nomeia pelas partes que esconde com `aria-labelledby`, então o próprio navegador calcula o
nome, e ele muda quando o texto muda.

Um merge também pode ser um título. `MergeSemantics(child, headingLevel: 2)` faz da única parada um título desse nível
(de 1 a 6; qualquer outro valor lança), nomeado pelo que o filho contém, então um título que é uma linha com um glifo
e uma palavra, ou um logo com rótulo, é UM só título. A web escreve um `h2` quando o filho vira apenas conteúdo de
fraseado (texto, seus trechos, um glifo ou imagem em linha) e uma `div` com `role="heading"` e `aria-level` quando ele
contém uma caixa; o Photon escreve um texto estático com esse nível de título.

### Uma parte nomeia ou descreve o que está ao seu lado

*Desde **0.2.0-preview.75***  <!-- eq:since 0.2.0-preview.75 symbol="class LabelPart" src="src/eQuantic.UI.Primitives" -->

Um diálogo cujo título é uma linha com um ícone, ou um campo cujo rótulo é um componente da própria app, não tem uma
string para dar como nome. `LabelPart` marca a parte que NOMEIA o nomeável mais próximo, e `DescriptionPart` a parte
que o DESCREVE, o que um leitor ouve depois do nome e do estado. Nenhuma das duas desenha nada, acrescenta geometria ou
é uma parada própria, então o que elas contêm continua a ser lido onde está.

Os nomeáveis são uma camada modal, um painel de diálogo, um `Group`, uma `LiveRegion`, um `TextEntry`, e uma caixa de
seleção, um botão de opção ou um interruptor. Uma parte alcança o mais próximo à sua volta, ou o único campo ao seu lado
na mesma coluna, então o rótulo de um campo nomeia o campo e o título de um diálogo nomeia o diálogo. Uma parte vence a
string que o nomeável traz, e a string continua a ser o nome quando a parte não diz nada.

```csharp
Overlay(Column(children: [
    LabelPart(Row(children: [Icon(Icons.Warning), "Delete file?"])),   // names the dialog
    DescriptionPart("It cannot be undone."),                            // describes it
]));
Column(children: [LabelPart("Email"), TextEntry(_email, SetEmail), DescriptionPart("We never share it.")]);
```

Uma coluna com um rótulo e dois campos é recusada quando é desenhada, em todos os alvos, em vez de nomear o primeiro
campo: dê a cada campo a sua `Column` ou o seu `Group`. Um campo que traz o seu próprio `Label` é reivindicado só contra as partes de rótulo,
então um título ao lado dele nomeia o diálogo que envolve os dois, e nunca um controle mais adiante. Uma
`DescriptionPart` ainda o descreve quando ele é o único controle do seu nó e nenhuma parte mais próxima o alcançou,
então a descrição de um diálogo que está no mesmo nó de um campo que se nomeia descreve o campo, e não o diálogo. Na web o nomeável aponta para as partes com
`aria-labelledby` e `aria-describedby`, então o navegador calcula as palavras e elas mudam quando o texto muda; no
Photon a sua parada é nomeada e descrita pelo texto sob as partes, e o VoiceOver e o TalkBack leem a descrição depois
do nome (o TalkBack a partir do Android 9 num controle que não é um campo).

*Desde **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="bool namesContainer = false" src="src/eQuantic.UI.Components" -->

`LabelPart(title, namesContainer: true)` nomeia só o contêiner em volta da parte, nunca um controle ao lado dela:
é assim que o título de um diálogo nomeia o diálogo, sejam quais forem os campos na sua coluna, como o
`Semantics(namesRoute: true)` do Flutter nomeia a rota. O construtor e a fábrica o recebem como argumento.

### Uma parte recebe um nome próprio

*Desde **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="class Semantics" src="src/eQuantic.UI.Primitives" -->

Um glifo e uma decoração que um builder desenha para a migalha atual, uma avaliação desenhada como estrelas, um estado
desenhado como uma forma colorida: cada um é uma parte sem palavras próprias, e nenhum dos wrappers acima consegue
nomeá-la. Um controle é nomeado pelo seu próprio `Label`, um grupo por `Group`, e uma parte com palavras é ouvida como
uma só parada por `MergeSemantics`.

`Semantics` nomeia-a. A parte é UMA parada, uma imagem nomeada pelo rótulo, e nada do que ela desenha é ouvido além
disso. Não desenha nada nem acrescenta geometria, e um rótulo vazio não nomeia nada, então a parte é lida como o que
contém.

```csharp
Semantics(Row(children: [Icon(Icons.Heart), Icon(Icons.Heart), Icon(Icons.Heart)]), "Rated 3 of 5");   // one picture
Semantics(Row(children: [Avatar("JD"), Icon(Icons.CheckCircle)]), "Jane Doe, online");                   // the initials are not read
```

Na web o host da parte recebe `role="img"` com o rótulo, porque um nome escrito num elemento cujo papel não aceita
nenhum não é lido por ninguém. No Photon a sua parada é uma imagem nos limites da parte. Use-a fora de qualquer
controle, e não envolva nenhum controle com ela: um controle dentro ainda receberia um toque e um Tab sem que nenhum
leitor pudesse dizer a alguém que ele está ali. Dentro de um `MergeSemantics`, a parte é uma das palavras que o merge
junta. Por enquanto, mantenha-a também fora de um `LabelPart` e de um `DescriptionPart`: o Photon ainda não lê uma
parte nomeada entre as palavras que nomeiam um diálogo, um grupo ou um campo, e a web lê (#2096).

### Uma navegação diz ONDE VOCÊ ESTÁ

*Desde **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="class DestinationSemanticsTests" src="tests/eQuantic.UI.Web.Tests" -->

Uma barra anunciava os três destinos dela de forma idêntica: "Atividade, botão", "Busca, botão",
"Perfil, botão", porque o ativo era uma pílula e um tom de cor, que não é absolutamente nada para um
leitor de tela. É a única informação de estado que uma navegação existe para carregar, e nenhuma das
três grafias que o vocabulário tinha conseguia dizê-la: um destino não é PRESSIONADO (ele não
alterna), não é MARCADO (não se está escolhendo nada) e não é SELECIONADO (uma aba troca um painel;
um destino muda ONDE você está).

Então o `PressableRole.Destination` entrou no conjunto, e o `Link.Current` ao lado dele para o idioma
de navegação do próprio web. O `BottomNavigation`, o `NavigationRail` e um `ListItem` marcado como
`Selected` declaram isso por você; uma barra lateral feita à mão com `Link`s diz `Current = true`
naquele que casa com a rota.

- **Web**: `aria-current="page"`, e só no atual. O `aria-current="false"` é legal, inútil e lido em
  voz alta, então nove links anunciando "não atual" é pior que silêncio.
- **Nativo**: a árvore de semântica carrega o bit, e cada ponte o reporta com a palavra mais próxima
  que a plataforma dela tem: o trait `Selected` no iOS, o `accessibilitySelected` no macOS e o
  `Selected` do node info no Android.
- **Ordem de Tab**: um destino MANTÉM a parada de Tab dele, ao contrário de uma aba ou de um radio.
  Uma navegação é uma lista de links, não um composto com uma entrada só, e quem chega na barra pelo
  teclado espera percorrê-la.

### Tooltips alcançam o teclado, e o Escape os dispensa

*Desde **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="DescribesAnchor" src="src/eQuantic.UI.Primitives" -->

O foco de teclado revela um `Tooltip` exatamente como o hover (`:has(:focus-visible)`, focus-visible
e não focus-within, porque tooltip abrindo a cada clique de mouse atrapalha), a pílula é um
`role="tooltip"` de verdade que o gatilho aponta com `aria-describedby` (o leitor de tela ouve a
dica depois do nome do controle sem nada estar revelado), e o Escape esconde um tooltip revelado SEM
mover ponteiro nem foco, que é a cláusula de dispensa do WCAG 1.4.13. Sair do gatilho limpa a
supressão, então a próxima visita revela de novo: Esc é um "agora não", nunca um "nunca mais". Em
repouso a pílula fica escondida do leitor tanto quanto da vista, em todos os alvos, então quem
percorre a página nunca a encontra como uma linha à parte.

### Um gatilho diz se está aberto

*Desde **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="public bool? Expanded" src="src/eQuantic.UI.Primitives" -->

Um chevron rodado é pintura, e pintura não diz nada à tecnologia assistiva. O `Pressable.Expanded`
declara a divulgação: `aria-expanded` no web, o bit expandido do nó de semântica nativo (o
"expanded"/"collapsed" do VoiceOver no macOS). E `null` traça a mesma linha do `Selected`: "não
controla divulgação nenhuma" é resposta diferente de "controla uma, fechada agora". Os cabeçalhos
do `Accordion`, o campo do `Select` e o gatilho do `Menu` declaram todos.

### Menus e selects falam o padrão inteiro deles

*Desde **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="AnchorPanelRole" src="src/eQuantic.UI.Primitives" -->

Um `Menu` aberto é um `role="menu"` de linhas `menuitem` (comandos desabilitados incluídos,
anunciados esmaecidos em vez de escondidos), com o gatilho carregando `aria-haspopup`/`aria-controls`.
Um `Select` aberto é o padrão combobox completo: o CAMPO é o `role="combobox"`, o painel um
`role="listbox"` de linhas `option` numeradas declarando `aria-selected`. E nos dois, o destaque
de teclado que as setas movem, que de outro modo seria só pintura, é declarado como
`aria-activedescendant` no gatilho, então um leitor de tela seguindo o teclado ouve cada passo. O
foco em si nunca sai do gatilho, que é o arranjo do próprio padrão combobox.

Um `Select` é nomeado pelo seu `title`, como um `TextInput`: desenhado acima do campo no papel Label e na cor
secundária, um nó seu se quiser, e entregue ao combobox como seu nome, de modo que um leitor ouve o título, o papel e a
escolha que o campo mostra, na web e no Photon. Um leitor de tela encontra as palavras do título onde elas estão, e
depois o combobox nomeado por elas. O `semanticLabel:` é uma string que nunca é desenhada, e nomeia o combobox no
lugar do título. `TitleHidden` (`titleHidden:` na factory) deixa o título fora do desenho para um formulário que
dispõe os próprios rótulos, e o build recusa um título oculto sem `semanticLabel`. Um título ou um `semanticLabel`
só de espaços é nenhum. Um combobox nunca é nomeado pelo seu conteúdo, então um `Select` sem nenhum dos dois não tem
nome: dê um título a cada um.

Um `Select` agrupa suas opções: `groups` recebe valores `OptionGroup(label, options)`, desenhados depois das
`options` sem grupo e cada um sob o seu título, que um leitor anuncia como um `role="group"` nomeado pelo rótulo.
`selectedIndex`, `onChanged` e as setas contam na ordem de leitura através dos grupos, como uma só lista, e
nunca param num título. Um grupo cujo rótulo está em branco ou que não tem opções não é desenhado como grupo: o `Select` não envolve nenhum e não desenha título, então um leitor encontra só as suas opções. O título é um `Text` com `ExcludeFromSemantics`, que o leitor ignora (a não ser que o parágrafo tenha um link, que é lido de qualquer modo), e o nome do grupo é ouvido uma só vez, como o do próprio grupo.

```csharp
Select(
    selectedIndex: i, onChanged: choose,
    groups:
    [
        new OptionGroup("Open", [.. open.Select(c => c.Name)]),
        new OptionGroup("Next", [.. next.Select(c => c.Name)]),
    ])
```

### As strings embutidas vivem atrás de uma única costura

*Desde **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol="class SdkStrings" src="src/eQuantic.UI.Components" -->

Nenhum componente fixa uma string voltada ao usuário: as afordâncias de dispensar, o placeholder
de busca e os rótulos da barra de busca leem todos o `SdkStrings`, a costura respaldada por resx
que o [trilho de localização](Localization-pt-BR) preenche por cultura. O conjunto ENCOLHEU no
preview.29: os antigos anúncios de alternância ("Marcado", "Ativado") saíram quando o estado de um
check virou `aria-checked`, porque a plataforma anuncia o estado na língua do usuário, o que nenhum resx
nosso alcançaria.

## Valores tipados: um campo para cada tipo de valor

Um valor que tem um tipo nunca é digitado numa caixa de texto livre. O campo diz o que recebe, e cada
alvo dá à pessoa o teclado, o preenchimento automático e a leitura que esse tipo pede.

### Uma entrada de texto diz que tipo de valor recebe

*Desde **0.2.0-preview.70***  <!-- eq:since 0.2.0-preview.70 symbol="enum TextEntryKind" src="src/eQuantic.UI.Primitives" -->

`TextEntry.Kind`, e o `kind:` de `TextInput` e `FormInput`, é um `TextEntryKind`: `Text` (o padrão),
`Email`, `Phone`, `Url`, `Number`, `Decimal`, `SignedNumber` ou `SignedDecimal`.

```csharp
TextInput(email, v => SetState(() => email = v), "E-mail", kind: TextEntryKind.Email)
new FormInput(form, "phone", "Telefone", kind: TextEntryKind.Phone)
```

| Tipo | Web | iOS | Android |
|---|---|---|---|
| `Email` | `inputmode="email"`, `autocomplete="email"` | teclado e tipo de conteúdo `EmailAddress` | `TextVariationEmailAddress` |
| `Phone` | `type="tel"`, `autocomplete="tel"` | `PhonePad`, `TelephoneNumber` | `ClassPhone` |
| `Url` | `inputmode="url"`, `autocomplete="url"` | teclado e tipo de conteúdo `Url` | `TextVariationUri` |
| `Number` | `inputmode="numeric"` | `NumberPad` | `ClassNumber` |
| `Decimal` | `inputmode="decimal"` | `DecimalPad` | `ClassNumber` com `NumberFlagDecimal` |
| `SignedNumber` | `inputmode="text"` | `NumbersAndPunctuation` | `ClassNumber` com `NumberFlagSigned` |
| `SignedDecimal` | `inputmode="text"` | `NumbersAndPunctuation` | `ClassNumber` com `NumberFlagSigned` e `NumberFlagDecimal` |

Um valor não é prosa: todo tipo exceto `Text` desliga a ortografia, a autocorreção e as maiúsculas
automáticas. A web nunca usa `type="email"` nem `type="number"`: os dois recusam a API de seleção com
que o runtime posiciona o cursor de um campo com foco automático, e um campo numérico só escreve o
ponto invariante. Um campo oculto mantém o teclado do seu tipo (um PIN é um `Number` que esconde o
que se digita), e um campo de várias linhas é prosa seja qual for o tipo. O preenchimento automático
que um tipo não implica, um nome ou um CEP, é o [#1762](https://github.com/eQuantic/equantic-ui/issues/1762).

### Um número que pode ser negativo

*Desde **0.2.0-preview.78***  <!-- eq:since 0.2.0-preview.78 symbol="SignedDecimal = 7" src="src/eQuantic.UI.Primitives" -->

Os teclados numérico e decimal de um celular não têm o sinal de menos, então um iPhone não digita um
`Number` ou um `Decimal` abaixo de zero. Um campo cujo número pode ser negativo, um ajuste, um saldo,
uma temperatura, uma taxa que ficou abaixo de zero, recebe um sinal: `SignedNumber` para um número
inteiro e `SignedDecimal` para um com casas decimais, o `TextInputType.numberWithOptions(signed: true)`
do Flutter.

```csharp
TextInput(rate, v => SetState(() => rate = v), "Euribor (%)", kind: TextEntryKind.SignedDecimal)
```

O iOS abre o seu teclado de números e pontuação, que tem os dígitos, o menos e os dois separadores
decimais, como faz o embedder do Flutter, e o Android acrescenta o sinal aos seus dígitos. Na web
nenhum `inputmode` abre um teclado numérico com o menos no iPhone, então o campo pede o teclado de
texto, cuja página de números tem o menos e os separadores, no iOS e no Android. `MoneyInput` e
`NumberInput` usam o tipo com sinal sozinhos, a menos que o seu `min` seja zero ou mais: sem `min`
aceitam um valor negativo, então um campo que nunca é negativo diz `min: 0` (na 0.2.0-preview.78 um campo
sem `min` mantinha o teclado numérico).

### Um prefixo e um sufixo ao lado do texto

`TextInput` e `FormInput` recebem um `prefix` e um `suffix`, desenhados dentro da caixa do campo antes
e depois do texto, na cor atenuada, como o `InputDecoration.prefixText` e o `suffixText` do Flutter.
Ao lado de um título, são lidos onde estão, depois do título e antes da entrada. Depois de um `semanticLabel`,
seguem-no entre parênteses: um campo nomeado `Peso` pelo seu `semanticLabel`, com o sufixo `g`, é anunciado como
`Peso (g)`.

### Dinheiro: `MoneyInput` e `Currency`

*Desde **0.2.0-preview.70***  <!-- eq:since 0.2.0-preview.70 symbol="class MoneyInput" src="src/eQuantic.UI.Components" -->

Um valor em dinheiro é um número inteiro das unidades menores da moeda, um `long`: centavos para o
real, cêntimos para o euro. `MoneyInput` recebe um e uma `Currency`, com o código ISO, o símbolo e os
dígitos menores. `Currency.Euro`, `UsDollar`, `PoundSterling`, `BrazilianReal`, `SwissFranc` e `Yen`
já estão prontas, e `new Currency("SEK", "kr", 2)` cria outra.

```csharp
MoneyInput(priceCents, v => SetState(() => priceCents = v), "Preço", Currency.BrazilianReal, min: 0)
```

- Escreve o valor como a cultura da página escreve um número com os dígitos da moeda (`1.234,50`),
  e põe o símbolo do lado em que a cultura põe o seu: `12,50 €` em pt-PT, `€ 12.50` em inglês. O que
  se digita fica como foi digitado até sair do campo, e ganhar o foco não reescreve nada, então o
  cursor fica onde a pessoa tocou.
- Abre o teclado decimal quando o seu `min` é zero ou mais (um preço), e um teclado com o menos
  nos outros casos (um ajuste, um saldo), e lê o que se digita na cultura, depois com o outro entre `.` e `,` como
  separador decimal, porque o teclado de um celular mostra o separador do aparelho, que não precisa
  ser o da página, e depois com os separadores de milhar da cultura. Uma leitura com mais casas
  decimais do que a moeda tem não conta: `1,234` em inglês são mil duzentos e trinta e quatro euros,
  e em pt-PT não é valor nenhum.
- Entrega a `OnChanged` o valor em unidades menores assim que o que se digitou é um valor dentro de
  `min` e `max`, e null quando o campo é esvaziado. Qualquer outra coisa não é entregue, e o campo
  diz o que quer (`Digite um valor, como 12,50`, `Digite pelo menos R$ 10,00`) com as strings do SDK.
  Um `error` do app aparece no lugar.

`Currency.Format(amount)` escreve dinheiro como o `C` do .NET escreve com o símbolo e os dígitos da
moeda, para um preço mostrado em outro lugar da página, e `ToMajor` e `ToMinor` convertem entre as
duas unidades.

### Um número inteiro com a sua unidade: `NumberInput`

*Desde **0.2.0-preview.70***  <!-- eq:since 0.2.0-preview.70 symbol="class NumberInput" src="src/eQuantic.UI.Components" -->

`NumberInput` recebe um `int?` e a unidade ao lado, no teclado numérico, com `min` e `max`:

```csharp
NumberInput(days, v => SetState(() => days = v), "Prazo", unit: "dias", min: 1, max: 30)
```

Onde um `Stepper` avança uma contagem pequena com dois botões, este recebe o número digitado inteiro:
250 g é uma palavra aqui e cinquenta toques lá. Não lê separador de milhar, porque o .NET o lê onde
quer que esteja, e o `2,5` do inglês seria vinte e cinco.

A menos que o seu `min` seja zero ou mais, ele aceita um número negativo, uma temperatura ou uma
diferença, e abre um teclado com o menos no lugar do teclado numérico (`SignedNumber`).

## Um estilo próprio, e builders para o que se repete

*Desde **0.2.0-preview.73***  <!-- eq:since 0.2.0-preview.73 symbol="InputTheme? style" src="src/eQuantic.UI.Components" -->

*Os campos e seletores do catálogo recebem o registro de tema da sua família como `style`, como as listas.*

Cada componente abaixo recebe o parâmetro de construtor `style:`, espelhado pela fábrica `UI`. É o registro de
slot da família, posto sobre o slot do tema com o `Merge` do registro: um membro que a instância define vence, e
um membro que ela deixa nulo continua o do tema.

| Registro da família | Componentes |
|---|---|
| `InputTheme` | `TextInput`, `FormInput`, `NumberInput`, `MoneyInput`, `SearchField`, `Select`, `FileUpload`, `TimePicker`, `DatePicker`, `DateTimePicker` |
| `SegmentedTheme` | `SegmentedControl`, `Stepper`, `CultureSwitcher` |
| `CalendarTheme` | `Calendar` |

```csharp
TextInput(name, v => SetState(() => name = v), "Nome", style: new InputTheme { Radius = 2 })
Calendar(day, v => SetState(() => day = v), style: new CalendarTheme { CellSize = 44 })
```

- **Um calendário ao lado do campo.** `DatePicker` e `DateTimePicker` também recebem `calendarStyle:`, um
  `CalendarTheme` para o painel do calendário que abrem. O `style` deles é o do campo.
- **Repassado.** `FormInput`, `NumberInput` e `MoneyInput` repassam o seu `style` ao `TextInput` que desenham.
  `DateTimePicker` repassa `style` aos campos de data e de hora e `calendarStyle` ao calendário do campo de data. `CultureSwitcher` compõe um
  `SegmentedControl` ou um menu e repassa o seu `style` aos segmentos.
- **Opções e segmentos próprios.** `Select` recebe `optionBuilder` e `SegmentedControl` recebe `segmentBuilder`,
  cada um um `Func<int, VisualNode>`. Num `Select` o índice é o índice plano através dos grupos. O que o builder
  devolve é desenhado dentro do chrome da própria parte, e o texto da opção ou do segmento continua sendo o seu
  nome acessível.

```csharp
Select(options: Names, selectedIndex: chosen, onChanged: i => SetState(() => chosen = i),
    optionBuilder: i => Text(Names[i]))
SegmentedControl(Modes, mode, i => SetState(() => mode = i), segmentBuilder: i => Text(Modes[i]))
```

## Um estilo próprio, e builders para a navegação

*Desde **0.2.0-preview.74***  <!-- eq:since 0.2.0-preview.74 symbol="NavigationTheme? style" src="src/eQuantic.UI.Components" -->

*A família de navegação recebe o seu registro de tema como `style`, e builders para o que ela repete.*

`Tabs`, `AppBar`, `BottomNavigation`, `NavigationRail`, `Breadcrumb`, `Pagination` e `PageIndicator` recebem cada
um o parâmetro de construtor `style:`, espelhado pela fábrica `UI`. É um `NavigationTheme`, posto sobre o do tema
com o `Merge` do registro: um membro que a instância define vence, e um membro que ela deixa nulo continua o do
tema. Um só registro estiliza a família inteira. `Pagination` repassa o slot combinado às células de página e às
reticências que desenha; seus passos Anterior e Próximo são `Button`s e mantêm o registro do próprio botão.

- **Builders.** O que a família repete é desenhado por um `Func<int, VisualNode>` sobre o índice da parte: `Tabs`
  recebe `tabBuilder` (o índice em `labels`), `BottomNavigation` e `NavigationRail` recebem `destinationBuilder`
  (o índice em `items`, desenhado sob a pílula que guarda o glifo, o selo e a seleção) e `Breadcrumb` recebe
  `crumbBuilder` (o índice em `crumbs`). O componente mantém o seu chrome (o indicador da aba, a pílula do
  destino, os separadores e os links) e entrega ao conteúdo a sua cor e o seu tipo, de modo que um builder que
  responde `Text(labels[i])` desenha como a aba desenhava. O texto da parte continua sendo o seu nome acessível,
  então um item só de ícone se nomeia com o `label` do ícone. `AppBar`, `Pagination` e `PageIndicator` não
  repetem nada seu e não recebem builder.
- **Três fábricas novas.** `Breadcrumb`, `Pagination` e `PageIndicator` só se alcançavam com `new`; cada um tem
  agora a fábrica `UI` que espelha o seu construtor. Num arquivo que importa a superfície declarativa elas
  ofuscam o nome dos seus tipos, então escreva os estáticos pelo namespace
  (`eQuantic.UI.Components.Pagination.Window`).

```csharp
Tabs(sections, chosen, i => SetState(() => chosen = i), style: new NavigationTheme { TabHeight = 56 })
Tabs(sections, chosen, i => SetState(() => chosen = i), tabBuilder: i => Text(sections[i]))
NavigationRail(destinations, page, Go, style: new NavigationTheme { RailBorderWidth = 0 },
    destinationBuilder: i => Text(destinations[i].Label, TypeRole.Label))
Breadcrumb(path, crumbBuilder: i => i == 0 ? Icon(Icons.Person, label: "Conta") : Text(path[i].Label))
```

## A navegação recebe o seu próprio conteúdo

*Desde **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="VisualNode? SelectedIcon" src="src/eQuantic.UI.Components" -->

O título, o slot `leading` e as ações de um `AppBar` são nós, como o `AppBar(leading:, title:, actions:)` do Flutter
os recebe: um texto, uma linha com um glifo e uma palavra, um logo, um avatar ou um botão. Uma string é um nó, então
`AppBar("Inbox")` continua compilando, e `AppBar(Text("Inbox"))` diz o mesmo. A barra mantém o seu chrome e entrega ao
título a cor, o tipo e a linha única, e a tudo o que desenha a sua tinta e o tamanho do ícone, então um nó que você
passa se desenha como a string se desenhava. As ações são quaisquer nós e a barra não limita nada: a orientação do
Material de três, depois um menu de transbordo, fica no comentário de documentação como orientação, e o construtor
não lança mais na quarta.

O título continua sendo o título de nível 1 da tela, seja o que for que contenha: a barra o envolve em
`MergeSemantics(title, headingLevel: 1)`, então quem lê ouve um título nomeado pelo que o título diz, e nenhum texto
dele é um título por conta própria. Um `NavItem` é `NavItem(VisualNode Icon, string Label, VisualNode? SelectedIcon = null)`:
seus ícones são nós, então o glifo de um pacote, um avatar ou uma imagem cabe num destino. `BottomNavigation` e
`NavigationRail` desenham o nó dentro da pílula e entregam a ele a cor e o tamanho de ícone que davam ao glifo. Nada
converte um valor de `Icons` em nó: escreva `Icon(Icons.Mail)`. `NavigationRail` recebe `leading` no construtor,
depois de `destinationBuilder`.

```csharp
AppBar(Text("Inbox"), actions: [
    IconButton(Icon(Icons.Search), "Search", onPressed: Search),
    Avatar("JD", name: "Jane Doe")])
AppBar(Row(gap: Space.S2, children: [Icon(Icons.Mail), Text("Inbox")]))   // one level-1 heading, named "Inbox"
new NavItem(Icon(Icons.Heart), "Saved", SelectedIcon: Icon(Icons.HeartFilled))
NavigationRail(items, page, Go, leading: Avatar("JD"))
```

## Um estilo próprio para listas, cards e tabelas

*Desde **0.2.0-preview.76***  <!-- eq:since 0.2.0-preview.76 symbol="TableTheme? style" src="src/eQuantic.UI.Components" -->

*As listas, o card e as tabelas recebem o registro de tema da sua família como `style`, e uma tabela recebe
builders para os seus cabeçalhos e as suas células.*

| Registro da família | Componentes |
|---|---|
| `ListTheme` | `ListItem`, `List`, `ListDetail`, `Divider`, `Accordion`, `SwipeableRow` |
| `CardTheme` | `Card` |
| `TableTheme` | `Table`, `DataTable` |

Cada um recebe um parâmetro de construtor `style:`, posto sobre o slot do tema com o `Merge` do registro: um membro
que a instância define vence, e um que ela deixa nulo continua o do tema. As factories `UI` de `Card`, `Divider`,
`ListItem` e `ListDetail` o espelham, e os outros são escritos com `new`.

- **O estilo de uma lista chega às suas linhas.** Uma `List` guarda linhas que você construiu, e um `ListDetail`
  painéis que você construiu, então cada um põe o seu estilo sobre o slot de lista do tema para tudo o que está
  dentro dele, por um `Theme` para a subárvore: uma linha que não nomeia estilo recebe o da lista, e o `style`
  próprio de uma linha continua vencendo. Um `Accordion` passa o seu estilo aos divisores entre as suas seções.
- **Cabeçalhos e células seus.** `Table` recebe `headerBuilder`, um `Func<int, VisualNode>` sobre o índice de uma
  coluna, e `cellBuilder`, um `Func<int, int, VisualNode>` sobre o de uma linha e o de uma coluna, e `DataTable`
  recebe `headerBuilder`. A tabela mantém a grade, o espaçamento e o hover, e numa tabela de dados o toque que ordena
  com o seu chevron, o mover da coluna e a sua alça de redimensionar. O nome de uma coluna continua o nome pelo qual
  o seu toque de ordenar é lido ("Sort by Amount"), e um conteúdo que não nomeia cor recebe a do cabeçalho, a de
  ordenado para a coluna ordenada. As maiúsculas em que uma tabela de dados escreve os seus cabeçalhos são as do
  nome da coluna: o conteúdo de um builder é desenhado como você o escreveu.
- **`TableView`** constrói só as células à vista, cada uma do seu builder de células, e não tem visual próprio para
  estilizar.

```csharp
ListItem("Inbox", "3 new", style: new ListTheme { ItemHeight = 60 })
new List(rows, style: new ListTheme { DividerColor = brand })
Card(body, CardKind.Outlined, style: new CardTheme { BorderWidth = 2 })
new Table(columns, cells, cellBuilder: (r, c) => c == 1 ? Icon(Icons.Check) : Text(cells[r][c]))
new DataTable(columns, rows, headerBuilder: i => Row(gap: 4, children: [Icon(Icons.Info), Text(columns[i].Header)]))
```

## ListView: a lista com reciclagem

Uma lista que só CONSTRÓI as linhas que você consegue ver: dê a ela uma contagem, uma extensão fixa por
item e um construtor por índice, e ela materializa a janela visível mais uma margem de sobrevarredura. O
resto da lista são dois espaçadores, então o layout (e a barra de rolagem) veem a altura de conteúdo
verdadeira enquanto dez mil linhas custam o que uma tela cheia custa. Write-once: o mesmo C# roda no
Photon e no web.

```csharp
new ListView(count: 10_000, itemExtent: 44, itemBuilder: i => RowFor(i))
{
    Width = SizeValue.Fill,
    Height = SizeValue.Fill,   // a lista é uma JANELA, dê uma a ela
}
```

A janela converge em vez de bloquear: o primeiro frame constrói contra um palpite de viewport, o frame
realizado reporta o viewport e o deslocamento verdadeiros pelos canais de saída do ScrollView
(`OnScrolled` / `OnViewportChanged`, ligados nos dois alvos), e o frame seguinte constrói a janela
corrigida. Os pixels rolam sem reconstrução; o estado só muda quando uma linha cruza a margem de
sobrevarredura. Escopo (v1): listas verticais com `ItemExtent` fixo; extensões variáveis não estão
incluídas.

Regras de layout que fazem janelas funcionarem em todo lugar (invariantes do SDK, não tarefas do app):

- O quadro `#app` do shell tem altura EXATA de viewport (`height: 100dvh`, grid, filhos
  `min-height: 0`): uma página de APP (raiz `Height = Fill`) resolve para exatamente um viewport e rola
  internamente; uma página de DOCUMENTO (raiz de altura automática) transborda o quadro e o body rola
  como um documento sempre rola.
- Um `ScrollView` sem `Height` explícito assume `height: 100%` no web, porque uma view de rolagem É a
  janela que o pai dá a ela, nunca o conteúdo dela (paridade nativa: o realizador entrega a ela os
  limites de layout e corta sempre). No Photon, uma view de rolagem que abraça um eixo que o pai estica
  fica com o tamanho esticado, como esse `height: 100%` fica.
- Um `ScrollView` com `FillViewport` estica o conteúdo até o viewport nos dois eixos, e o conteúdo só rola
  onde for mais longo; um tamanho que o conteúdo declare, fixo ou o da janela, fica. Isso é decidido no
  layout que dimensiona o viewport, nunca reportado de volta: o web faz do rolador uma linha flex no eixo
  dele e do filho um item que cresce, sobre a caixa de conteúdo, então uma barra de rolagem que ocupa
  espaço nunca conta como espaço livre, e o Photon mede o filho de novo no tamanho do viewport. O Flutter
  escreve o mesmo com um `LayoutBuilder` e um `ConstrainedBox(minHeight:)`. Um `CodeEditor` limitado usa
  isso nas duas views de rolagem dele. *Desde 0.2.0-preview.66*.
- A hidratação adota os marcadores `data-eq-*` do framework a partir da árvore do cliente, porque o SSR
  não pode conhecer identidades do lado do cliente, e as varreduras da passada posterior acham os
  elementos delas por eles.

## CustomScrollView e SliverList: uma rolagem de listas

*Desde **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="class CustomScrollView" src="src/eQuantic.UI.Components" -->

Uma área de rolagem composta de slivers ao longo de um eixo. Ela os posiciona em ordem, cada um depois das extensões dos anteriores. Cada sliver constrói só o que mostra, mais `cacheExtent` pontos além de cada borda (250 por padrão). O conteúdo mantém a extensão inteira de cada sliver, então a barra de rolagem fica certa.

`SliverList(count, itemBuilder, itemExtent: …)` ou `SliverList(count, itemBuilder, itemExtentBuilder: i => …)`: exatamente uma das duas extensões, ou lança exceção. Ela constrói só os itens à vista e o cache em volta, e os encontra por aritmética sobre as extensões que o app declara. Nunca mede um item.

Slivers não têm factory. São escritos com `new`, como as partes de um protocolo, igual aos delegates de layout.

```csharp
// Two lists in one scroll view: a fixed extent, then an extent that depends on the item.
CustomScrollView(
    slivers:
    [
        new SliverList(count: 5_000, itemBuilder: i => RowFor(i), itemExtent: 44),
        new SliverList(count: 800, itemBuilder: i => SectionFor(i),
            itemExtentBuilder: i => i % 10 == 0 ? 64 : 40),
    ],
    width: SizeValue.Fill,
    height: SizeValue.Fill,
    cacheExtent: 250)
```

O sliver próprio de um app deriva de `Sliver` e implementa o protocolo:

```csharp
// An app's own sliver: it states its geometry, then builds what that geometry says is shown.
public sealed class Banner : Sliver
{
    private const float Extent = 120;

    public override SliverGeometry Layout(SliverConstraints constraints, SliverContext context) =>
        new(ScrollExtent: Extent,
            PaintExtent: Math.Clamp(Extent - constraints.ScrollOffset, 0, constraints.RemainingPaintExtent),
            FirstBuilt: 0, LastBuilt: 0);

    public override VisualNode Build(SliverConstraints constraints, SliverContext context) =>
        Box(new BoxStyle { Width = SizeValue.Fill, Height = SizeValue.Fixed(Extent), Background = context.Theme.Surface },
            Text("Welcome"));
}
```

- `SliverGeometry Layout(SliverConstraints, SliverContext)` declara a extensão do sliver e o que ele constrói.
- `VisualNode Build(SliverConstraints, SliverContext)` o constrói.
- `SliverConstraints(ScrollOffset, Overlap, RemainingPaintExtent, RemainingCacheExtent, ViewportExtent, CacheExtent)` é o que a área entrega. `Overlap` é quanto do início da viewport os cabeçalhos fixados antes do sliver mantêm coberto: um cabeçalho próprio que se fixa fica sob eles ao se fixar nesse valor.
- `SliverContext(Theme)` é entregue junto das constraints a todo `Layout` e `Build`, o mesmo para todo sliver da área: o tema em que a área constrói, do qual a extensão de um sliver pode depender, como a altura da toolbar de uma barra é a do tema. Um sliver que guarda outros chama os deles com o contexto que recebeu.
- `SliverGeometry(ScrollExtent, PaintExtent, FirstBuilt, LastBuilt, MaxScrollObstructionExtent, Inner)` é o que o sliver responde. `MaxScrollObstructionExtent` é quanto do início da viewport o sliver mantém coberto por mais que a área role (um cabeçalho fixado responde o seu `minExtent`), e a área o soma ao `Overlap` dos slivers seguintes. `Inner` são as geometrias dos slivers que um grupo posicionou. Os três últimos têm valor padrão, então um sliver que não tem nenhum deles não diz nada.

A área só constrói de novo quando a faixa construída de um sliver se move, a de um dentro de um grupo inclusive.

`ListView` é um `CustomScrollView` de um só `SliverList`. Usa-se exatamente como antes.

A diferença do Flutter: o protocolo roda na passagem de build da área de rolagem, a partir do deslocamento e da viewport que o frame realizado informa, não no layout. Uma lista cujos itens se medem sozinhos não é suportada. Grades e caixas vêm a seguir.


## SliverPersistentHeader, SliverMainAxisGroup e SliverAppBar: cabeçalhos que se fixam e se recolhem

*Desde **0.2.0-preview.81***  <!-- eq:since 0.2.0-preview.81 symbol="class SliverAppBar" src="src/eQuantic.UI.Components" -->

Três slivers de um `CustomScrollView` para as duas coisas que toda tela de detalhe e toda lista agrupada pedem: uma barra de app que se recolhe numa toolbar fixada, e um cabeçalho de seção que fica acima da própria seção e é empurrado para fora no fim dela. Rodam na web e no Photon, e se escrevem com `new`, como o `SliverList`.

```csharp
CustomScrollView(slivers:
[
    new SliverAppBar(
        title: "Field guide",
        actions: [IconButton(Icon(Icons.Search), "Search")],
        flexibleSpace: new FlexibleSpaceBar(background: Image("/guide/cover.jpg", width: 1200, height: 400)),
        expandedHeight: 200,
        pinned: true),
    .. families.Select(family => new SliverMainAxisGroup(
    [
        new SliverPersistentHeader(SectionTitle(family.Name), maxExtent: 40, pinned: true),
        new SliverList(family.Species.Count, i => SpeciesRow(family.Species[i]), itemExtent: 56),
    ])),
])
```

**`SliverPersistentHeader(child, maxExtent, minExtent, pinned)`** ocupa `maxExtent` ao longo do eixo. Fixado, ele se recolhe até `minExtent` conforme a área rola e fica no início da viewport, sob os cabeçalhos anteriores. Não fixado, ele se recolhe e depois rola para fora junto com o conteúdo. `minExtent` vale `maxExtent` por padrão, um cabeçalho que não se recolhe. As extensões são suas para declarar, como as de um `SliverList`: o sliver nunca mede o filho. Uma extensão abaixo de zero, ou um `minExtent` acima de `maxExtent`, lança exceção onde é escrito.

**`SliverMainAxisGroup(slivers)`** é uma seção: seus slivers posicionados um depois do outro a partir do início dela. Um cabeçalho fixado nela fica acima dos slivers do próprio grupo e é solto quando o grupo termina, então o cabeçalho da próxima seção toma o lugar. Um grupo que fica inteiro antes ou depois da área à vista e do cache não constrói nada, então uma lista longa de seções custa só as que estão ao alcance.

**Um cabeçalho de seção se fixa sob a barra** sem nenhum argumento seu. Cada sliver recebe o `Overlap` dos cabeçalhos fixados antes dele, e um cabeçalho se fixa nele: no exemplo o cabeçalho da família para sob a toolbar da barra, não atrás dela.

**`SliverAppBar(title, leading, actions, flexibleSpace, expandedHeight, pinned, style)`** é uma barra de app que se recolhe. Ela ocupa `expandedHeight`, ou a altura da toolbar quando esta é maior, e se recolhe até a toolbar. A toolbar, o espaço `leading` e as ações, fica no topo da área enquanto a barra se recolhe, e sai com o fim da barra quando ela não está fixada. A altura da toolbar, o preenchimento da barra, a elevação dela depois de recolhida e o visual do título vêm do slot de navegação do tema, como os de um `AppBar`, com `style` por cima. Fixada, a barra fica depois de recolhida; não fixada, ela rola para fora.

A barra tem UM título, `title`, e ele é o único cabeçalho de nível 1 da tela em todo estágio do recolhimento. Com um espaço flexível, ele é desenhado no início inferior da barra expandida, com `expandedTitleScale` vezes o seu tamanho, e encolhe para dentro da toolbar conforme a barra se recolhe. Sem um, ele fica na toolbar. A toolbar é um cabeçalho fixado aninhado no da barra, então ela fica no topo por layout e não por um visual: os botões dela estão onde são desenhados, para um ponteiro e para um leitor de tela por igual.

**`FlexibleSpaceBar(background, collapseMode, expandedTitleScale)`** diz o que preenche a barra atrás da toolbar e como isso se move. O fundo esmaece conforme a barra se recolhe, e `collapseMode` é como ele viaja nesse meio tempo:

| `CollapseMode` | O fundo |
|---|---|
| `Parallax` (o padrão) | acompanha a rolagem a um quarto da velocidade |
| `Pin` | rola para fora junto com a barra |
| `None` | fica onde a área começa enquanto a barra se recolhe sobre ele |

`expandedTitleScale` é 1.5 por padrão e nunca menor que 1: um título desenhado menor expandido do que recolhido cresceria conforme a barra se recolhe, então uma escala menor lança exceção. Um `FlexibleSpaceBar` é um objeto que a barra lê e não um nó, e não recebe título próprio.

O visual de um recolhimento é o `BoxStyle.Collapsed`, um diff em que a caixa se mistura conforme o cabeçalho se recolhe, sem reconstruir nada ([Estilo](Styling-pt-BR#uma-caixa-que-acompanha-o-recolhimento-do-seu-cabeçalho)). A barra o usa no título, no fundo e na sombra, e um cabeçalho que você escreve o usa no que desenha nele:

```csharp
new SliverPersistentHeader(
    Box(new BoxStyle { Background = theme.Surface, Collapsed = new StyleDiff { Elevation = 2 } }, SectionTitle("Herons")),
    maxExtent: 96, minExtent: 48, pinned: true)
```

O sliver próprio de um app recebe o `SliverContext` da área junto das constraints, e o repassa aos slivers que guarda:

```csharp
// A sliver that wraps another: the context it was given goes down with the constraints.
public sealed class Framed(Sliver inner) : Sliver
{
    public override SliverGeometry Layout(SliverConstraints constraints, SliverContext context) =>
        inner.Layout(constraints, context);

    public override VisualNode Build(SliverConstraints constraints, SliverContext context) =>
        Box(new BoxStyle { Padding = EdgeInsets.All(8) }, inner.Build(constraints, context));
}
```

As diferenças do Flutter. Não há `SliverPersistentHeaderDelegate` nem um builder do deslocamento de encolhimento: o Flutter reconstrói o cabeçalho a cada frame de rolagem, o que aqui construiria de novo todos os slivers da área, então o visual é declarado e acompanhado. O que um builder faria e um diff não faz, escolher outro filho num encolhimento ou esmaecer por uma curva, não é oferecido: duas camadas com opacidades opostas fazem a primeira. O fundo esmaece de forma linear ao longo de todo o recolhimento, onde o Flutter o esmaece na última altura da toolbar. `floating` e `snap`, uma barra que volta a qualquer rolagem em direção ao início, vêm em releases próprios (#2158, #2159).

O `AppBar` que não é um sliver não recebe mais `Scrolled`: ele acompanha o cabeçalho em que está ([Atualizar de versão](Upgrading-pt-BR#para-020-preview81)).

## ContextTarget e ContextMenu: um menu pedido em qualquer lugar

*Desde **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="class ContextTarget" src="src/eQuantic.UI.Primitives" -->

Um `ContextTarget` envolve qualquer nó, uma linha, um cartão, um parágrafo ou um gráfico, e ouve a pessoa pedir o
menu dele: um clique direito (um Control-clique no Mac), um dedo parado por meio segundo, ou a tecla de menu ou
Shift+F10 com o foco dentro dele. `onRequested` recebe um `ContextRequest` cujo `At` é onde o ponteiro pediu, no
próprio box do alvo, ou nulo quando foi o teclado. Alvos se aninham, e só o mais interno responde; um desabilitado
não responde nada, e um campo de texto dentro de um alvo mantém o próprio menu. Na web o menu do próprio
navegador fica de fora só onde um alvo responde.

`ContextMenu` é a composição pronta: o painel, as teclas e a escolha do `Menu`, aberto onde o ponteiro pediu ou
abaixo do filho quando foi o teclado.

```csharp
ContextMenu(
    FileCard(file),
    [new MenuItem("Rename"), new MenuItem("Delete") { Destructive = true }],
    index => Run(file, index))
```

Para outra aparência, componha os blocos de que ele é feito: um `ContextTarget` sob um `Anchored` cujo `At` é o
ponto do pedido abre qualquer painel ali.

Num composto que mantém o foco na sua única parada e nomeia o item ativo (uma árvore, uma grade), a tecla de menu e
Shift+F10 chegam ao alvo em volta desse item: um `ContextTarget` por linha dá a cada linha de uma árvore o seu menu.

Escopo: a ação "mostrar menu" de um leitor de tela ainda não é oferecida, e um painel não se vira na borda da janela.

## Listener: o ponteiro bruto sobre qualquer subárvore

*Desde **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="class Listener" src="src/eQuantic.UI.Primitives" -->

Um `Listener` envolve qualquer nó e ouve o ponteiro sobre ele, nas coordenadas dele: `onPointerDown`,
`onPointerMove`, `onPointerUp`, `onPointerCancel`, `onPointerHover` (um mouse ou uma caneta sem nada pressionado,
nunca um dedo) e `onPointerScroll` (uma roda ou um trackpad). Cada um recebe um `PointerEvent` com a `Position` na
caixa do listener, o `Kind` do dispositivo, os `Buttons` pressionados (`PointerButtons`, as constantes do Flutter),
os `Modifiers`, qual `Pointer` ele é, e o `ScrollDelta` de uma rolagem. Uma pressão é seguida até soltar ou ser
cancelada, aonde quer que vá, então um arraste que sai da caixa continua sendo ouvido. Um listener só escuta: um
botão dentro dele ainda pressiona e uma área de rolagem ainda rola.

`behavior` diz onde ele ouve, como o `HitTestBehavior` do Flutter. `DeferToChild`, o padrão, ouve só onde o filho
desenha ou responde (um texto, um ícone, uma imagem, uma caixa com preenchimento, borda ou sombra, um controle, um
campo), então o espaço entre os itens de uma coluna não é dele. `Opaque` ouve em qualquer ponto da caixa e esconde
os listeners atrás dele. `Translucent` ouve em qualquer ponto da caixa e deixa os listeners atrás dele ouvirem
também. Um vão que redimensiona um painel é uma caixa vazia, então ele é opaco:

```csharp
Listener(
    Box(new BoxStyle { Width = Space.S4, Height = 440, Cursor = PointerCursor.ColResize }),
    onPointerDown: e => _grabbedAt = e.Position.X,
    onPointerMove: e => SetState(() => _treeWidth += e.Position.X - _grabbedAt),
    behavior: HitTestBehavior.Opaque)
```

Escopo: o Photon reporta um ponteiro, como os shells entregam um, e um clique secundário como a descida e a subida
de uma vez. Um comportamento decide quais listeners ouvem, nunca quem fica com uma pressão: um listener opaco
esconde os listeners atrás dele, não um botão.

## RawGestureDetector: um gesto do próprio app

*Desde **0.2.0-preview.73***  <!-- eq:since 0.2.0-preview.73 symbol="class RawGestureDetector" src="src/eQuantic.UI.Primitives" -->

Um gesto que o catálogo não traz é uma classe que o app escreve em C#, derivada de `GestureRecognizer`, com o
protocolo e os nomes do Flutter. `IsPointerAllowed` diz quais ponteiros ela quer. `AddAllowedPointer` começa a
seguir um, e pode chamar `StartDeadline`. `HandleEvent` ouve cada movimento, soltura e cancelamento, na caixa do
detector. `Resolve(GestureDisposition.Accepted)` pede o ponteiro e `Rejected` o larga, e `DidExceedDeadline`,
`AcceptGesture` e `RejectGesture` dizem o que aconteceu. Cada `PointerEvent` traz o seu `TimeMs`, então um
reconhecedor pode medir uma velocidade.

Um `RawGestureDetector` envolve qualquer nó e hospeda reconhecedores pelas suas fábricas:

```csharp
RawGestureDetector(card, [
    new GestureRecognizerFactoryWithHandlers<HoldThenDrag>(() => new(), drag =>
    {
        drag.OnHeld = () => SetState(() => _lifted = true);
        drag.OnMoved = offset => SetState(() => _carried = offset.X);
    }),
])
```

O reconhecedor sobrevive a uma reconstrução: `create` roda uma vez para o lugar do detector, e `initialize` entrega
a ele os callbacks de cada build. Uma fábrica de outro tipo no mesmo lugar cria um novo, como faz o `canUpdate` do
Flutter.

Todo reconhecedor sob um ponteiro disputa esse ponteiro numa arena só com os gestos do próprio SDK: a pressão de um
botão, um arraste, a pegada de uma lista ordenável, um toque longo de menu, a rolagem de uma área de rolagem ou de
uma tabela. Cada um mantém a sua regra de quando age (uma pressão só vence ao soltar, um arraste depois de passar da
sua folga), e o primeiro a pedir vence. Ao soltar sem nada decidido vence o mais interno, então um toque num botão
dentro de um detector ainda o pressiona. Uma tela sem detector se comporta como sempre se comportou.

No Photon a arena é a do Flutter inteira: a rolagem de uma área de rolagem espera, então um toque longo que aceitou
impede a lista de se mover. No navegador a rolagem é do navegador: ele rola pela sua própria folga e cancela o
ponteiro, que todos os membros então perdem. Um reconhecedor só tira o ponteiro dela aceitando antes que ela role,
como um toque longo sempre consegue, já que o dedo está parado. Depois que um reconhecedor venceu, a página não rola,
não seleciona texto nem abre o seu menu sob o arraste, e uma pressão que perdeu não pressiona nada.

Escopo: um ponteiro de cada vez. Uma arena não fica aberta depois da soltura, então ainda não há toque duplo. Um
campo de texto, um editor de código e uma planilha ficam com a pressão na hora e não são membros.

A tela `/gestures` do dashboard mostra isso: cartões numa lista com rolagem, que um toque longo levanta e um arraste
leva para o lado.

## TreeView: uma árvore que o teclado percorre

*Desde **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="class TreeView" src="src/eQuantic.UI.Components" -->

Uma hierarquia que o app tem, ou carrega conforme a pessoa a abre: as pastas de um workspace, os
arquivos de um repositório. Cada `TreeNode` tem uma `Key`, única na árvore, e um `Label`; traz os seus
`Children` quando o app os tem, e `IsLeaf` quando nunca tem nenhum. Um nó cujos filhos não foram dados
é carregado na primeira vez que abre, por `loadChildren`.

```csharp
TreeView(
    roots: Top.Select(entry => new TreeNode(entry.Path, entry.Name)
    {
        Icon = entry.IsDirectory ? LucideIcons.Folder : LucideIcons.File,
        IsLeaf = !entry.IsDirectory,
    }).ToList(),
    selectedKey: _open,
    onPressed: node => SetState(() => _open = node.Key),
    loadChildren: async folder => (await ListFolder(folder.Key)).Select(Node).ToList(),
    label: "Repository",
    height: SizeValue.Fill)
```

- **O que é de quem.** Os nós e o atual (`selectedKey`, o único item lido como selecionado) são do
  app. Quais nós estão abertos (a partir de `expandedKeys`), o que foi carregado e onde está o teclado
  são da árvore. Um toque, ou Enter, informa o nó por `onPressed`, e um nó que pode ter filhos também
  abre ou fecha, informado por `onToggled`.
- **Carregamento.** Enquanto uma pasta carrega, um item de carregamento fica abaixo dela; quando a carga
  falha, um item diz isso, e tocá-lo carrega de novo. O que foi carregado fica guardado pela chave do
  nó, e os filhos que o app dá ganham dele: é assim que um app que relê a árvore depois de uma mudança
  mostra a mudança.
- **O teclado** é o padrão de árvore do WAI-ARIA, numa única parada de Tab: Baixo e Cima percorrem os
  itens visíveis, Direita abre um nó e depois entra nele, Esquerda o fecha e depois vai ao pai, Home e
  End, Page Up e Page Down, Enter toca, e digitar as primeiras letras de um rótulo (com menos de 700 ms
  entre elas) salta até ele. Mover não muda nada do app, e um toque mantém o teclado na árvore.
- **Um leitor de tela** ouve uma árvore cujos itens dizem o seu nível, o seu lugar entre os irmãos e
  se estão abertos e selecionados: `role="tree"` e `treeitem`s com `aria-level`, `aria-posinset` e
  `aria-setsize` na web, um outline no Mac, e os mesmos itens nas pontes móveis.
- `revealPath` abre os ancestrais de um nó, carregando-os pelo caminho, e põe o teclado nele: passe o
  caminho da rota atual. Com uma `height`, a árvore rola e mantém à vista o item do teclado.

### Edição no lugar, um menu por nó, e uma linha sua

```csharp
TreeView(
    roots: Roots,
    loadChildren: Load,
    label: "Repository",
    onRenamed: async (node, name) => await Files.RenameAsync(node.Key, name),
    onCreated: async (folder, name) => await Files.CreateAsync(folder.Key, name),
    edit: _edit,
    reload: _reload,
    busyKeys: _busy,
    menuBuilder: node => [new MenuItem("New file"), new MenuItem("Rename"), new MenuItem("Delete") { Destructive = true }],
    onMenuSelect: Choose)
```

- **Renomear** com F2 no nó do teclado, ou dando a `edit` um `TreeEditRequest(version, key)` (o "Renomear" de um
  menu). Um campo fica onde estava o rótulo, com o texto selecionado. Enter, ou sair do campo, entrega o nome (sem
  os espaços em volta) a `onRenamed`. Escape, um nome vazio ou o mesmo nome cancelam. Enter e Escape devolvem o
  teclado à árvore.
- **Criar** com um pedido cujo `Creates` é verdadeiro: o nó abre, carregando se precisar, e um campo fica em
  primeiro lugar debaixo dele, com o `Icon` do pedido. O nome vai para `onCreated`.
- **A tarefa do app.** As duas callbacks devolvem uma tarefa. Enquanto ela corre, o nó fica ocupado. Quando ela
  termina, a árvore lê de novo a pasta alterada por `loadChildren`, e a mudança aparece sozinha. Uma tarefa que
  falha deixa a árvore como estava, e o app diz por quê.
- **Um menu por nó.** `menuBuilder` dá os itens de um nó quando o seu menu abre: um clique secundário, um dedo
  parado, ou a tecla de menu ou Shift+F10 no nó do teclado. A escolha chega a `onMenuSelect` com o nó e o índice do
  item. O que ela faz é do app. Depois de uma mudança feita por ele mesmo (uma exclusão), dê a `reload` um
  `TreeReloadRequest(version, keys)` e a árvore lê essas pastas de novo.
- **Ocupado.** Um nó em `busyKeys` fica esmaecido e não aceita toque, menu nem edição. O teclado ainda passa por
  ele.
- **Uma linha sua.** `rowBuilder` constrói o que uma linha mostra depois da seta, a partir de um `TreeRowState` (o
  nó, o nível, se está aberto, selecionado e ocupado). A árvore mantém a linha: o recuo, a seta, o fundo, o anel de
  foco e o que um leitor ouve. `style` recebe o `ListTheme` da família das listas, posto sobre o do tema:
  `TreeRowHeight`, `TreeIndent`, `TreePaddingX`, `TreeGap`, `TreeRowShape` e `TreeIconColor`, com o `QuietFill`, o
  `ChevronColor` e o `TitleColor` da família.

Um pedido é atendido uma vez por `Version`, como um `ScrollRequest`: aumente a versão a cada nova edição ou
recarga.

### Mover um nó

```csharp
TreeView(
    roots: Roots,
    loadChildren: Load,
    label: "Repository",
    onMoved: async move => await Files.MoveAsync(move.Node.Key, move.Parent?.Key, move.After?.Key),
    canMove: move => move.Parent?.Key != "archive")
```

- **Com o ponteiro.** Pressione um nó e arraste. Sobre a metade do meio de uma linha ele cai dentro daquele nó,
  como o primeiro filho; sobre o resto cai antes ou depois dele. Uma linha no recuo da linha, ou um anel na linha
  em que ele cai dentro, diz onde (`TreeDropColor` no `ListTheme` da família das listas, o anel de foco do tema por
  padrão). Segure um instante dentro de uma pasta fechada e a pasta abre.
- **Com o teclado.** Espaço no nó da árvore o pega, as setas para cima e para baixo o passam por todos os lugares
  (antes, dentro e depois de cada linha), Espaço ou Enter o soltam, e Escape o devolve. Cada passo é dito a um
  leitor.
- **O nível.** Entre o fim de uma pasta aberta e a linha depois dela, o nó pode cair em mais de um nível. Arrastado
  um recuo para a direita, ele vira o último filho da pasta, e arrastado de volta cai entre as linhas mais rasas; a
  linha vai para o recuo daquele nível. Com o teclado, Direita e Esquerda escolhem o nível ali, e um leitor ouve onde
  o nó está entre os irmãos: "README.md está na posição 4 de 4 em src."
- **Onde ele cai.** `onMoved` recebe um `TreeMove`: o nó, o novo pai (nulo no nível de cima) e o irmão depois do
  qual ele cai (nulo quando cai primeiro). Mover nos seus dados é do app. Enquanto a tarefa roda o nó fica ocupado,
  e depois dela a árvore lê as duas pastas de novo.
- **O que é recusado.** A árvore nunca oferece um lugar dentro de um arquivo, ou dentro do próprio nó ou de um
  descendente dele. `canMove` recusa mais: um lugar que ele recusa não é mostrado nem recebe o drop, e o teclado
  passa por cima dele.

O vocabulário por baixo dela está disponível para um composto seu: um `Navigable` com
`Role = NavigableRole.Tree`, cujas linhas têm `Pressable`s com `Role = PressableRole.TreeItem` e um
`TreePlace` (`Level`, `PositionInSet` e `SizeOfSet`, todos a partir de um, os nomes do próprio .NET), e
`Navigable.OnTextSearch` para a busca por digitação. Uma tecla digitada num campo dentro de um `Navigable` é do
campo, e `Navigable.FocusVersion` devolve o teclado ao composto depois que um campo assim fecha.
`TextEntry.SelectOnFocus` seleciona o texto de um campo quando ele recebe o teclado. Um `Sortable` em volta de
um `Navigable` começa a ordenação pelo teclado no item ativo do composto, e numa lista que aninha as setas passam
pelos lugares dentro dos itens (`SortPlacement.KeyStep`).

Escopo (v1): um único nó selecionado, sem virtualização, e sem conferir um nome enquanto é digitado.

## Spreadsheet: a grade editável

Uma planilha com usabilidade de Excel, construída sobre o mesmo princípio do
[Editor de código](CodeEditor-pt-BR): **o controller carrega tudo, os pixels são aritmética**. Um modelo C# +
um componente C# renderizam no Photon e no DOM; o build do browser transpila exatamente as mesmas fontes.

**O motor** (`eQuantic.UI.Sheet`, um assembly próprio que o SDK adiciona, compartilhado verbatim; um
arquivo que nomeia os seus tipos diz `using eQuantic.UI.Sheet;`):

- `SheetDocument`: células esparsas (vazia é ausente), tamanhos por linha/coluna, extensão lógica. O
  `SetCell`/`SetRowHeight`/`SetColWidth` é o caminho de carga/preview, deliberadamente não desfazível.
- `CellRef`/`SheetRange`: endereçamento A1; seleção âncora/foco em 2D. As células indexam por um long
  empacotado (`linha × 16384 + coluna`) porque um record struct é uma chave inútil num Map do JS, e
  um long porque a última célula do Excel, `XFD1048576`, empacota além de um int.
- `SheetController`: a semântica do Excel como métodos. Setas/Shift estendem, Ctrl+seta salta para a
  borda dos dados, Tab/Enter caminham (e dão a volta) dentro de uma seleção enquanto o retângulo fica
  parado (célula ativa ≠ foco da seleção, deliberadamente), vários intervalos ao mesmo tempo (`Ranges`,
  o ativo por último, que é o `Selection`), faixas de cabeçalho (`SelectRows` e `SelectCols` recebem
  uma âncora, um foco e `add`), a região atual e a última célula em uso, o resumo da barra de status
  (`Summary`), inserir/excluir/redimensionar linha/coluna com desfazer/refazer esparso baseado em inverso, copiar/colar
  TSV falando a citação do Excel, e a **entrada**: `SheetController.Entry` é o motor do
  [editor de código](CodeEditor-pt-BR) sobre o texto da célula em edição, numa linguagem que não fecha
  pares (`SheetEntryLanguage`), então a entrada tem um cursor em qualquer lugar, uma seleção, movimentos
  por palavra, uma composição e um desfazer próprio, e um commit (`CommitEdit`) é um passo do desfazer da
  planilha. `BeginEdit(seed, mode)` a abre no modo Inserir do Excel (uma seta comita e move) ou no modo
  Editar (as setas movem o cursor); `EditMode` diz qual e o F2 alterna. `FillSelectionWithEntry` a
  escreve em toda célula da seleção, e `GoTo("B7:D9")` seleciona uma célula, um intervalo, linhas ou
  colunas (`SheetReference`).
- `SheetKeymap`: O teclado ÚNICO. Digitar substitui (a entrada rápida do Excel), F2 edita no lugar,
  Enter/Tab comitam e avançam, Escape descarta, uma seta comita e move no modo Inserir, Alt+Enter (⌥↩)
  quebra a linha, Ctrl+Enter (⌘↩) preenche a seleção, Ctrl+; e Ctrl+Shift+; (⌃; e ⌘; num Mac) digitam a
  data e a hora na cultura da página, Backspace limpa a célula ativa e a edita enquanto Delete limpa a
  seleção, Ctrl+G (⌃G) e, no Photon, F5 levam o teclado a uma caixa de nome, ⌘Z e ⌘⇧Z. Em repouso ele
  tem os atalhos de seleção do Excel nas duas tradições: Shift+Space seleciona as linhas do intervalo
  ativo e Ctrl+Space (⌃Space num Mac) as colunas, Ctrl+A (⌘A) a região atual e depois a planilha,
  Ctrl+End (⌘End) vai à última célula em uso e Ctrl+Shift+End estica até ela, Alt+PageDown e Alt+PageUp
  (⌥) movem uma tela de colunas, Ctrl+Backspace (⌃Delete) traz a célula ativa de volta à vista,
  Ctrl+. (⌃.) percorre os cantos do intervalo, Ctrl+Y (⌘Y) refaz, e Shift+F8 entra no modo de adicionar,
  em que um toque adiciona um intervalo, até Shift+F8 ou Escape; Enter depois de uma sequência de Tabs
  desce para a coluna em que a sequência começou. Toda outra tecla de uma entrada é do motor de código,
  na tradição do teclado. Escape em repouso solta o Tab, então o
  próximo Tab sai da grade, e qualquer outra tecla o retoma. Nenhum host o chama: cada um entrega a
  tecla ao controller, que responde por este keymap, então o dialeto não pode bifurcar. ⌘C/⌘X/⌘V só são
  tomados por um host que entrega uma área de transferência (Photon); no browser ficam para os eventos
  de copiar, recortar e colar do próprio browser, que levam o mesmo TSV, ou o texto selecionado da
  entrada enquanto uma célula é editada.
- `ISheetSurfaceModel` (no `Primitives`, implementado pelo `SheetController`): tudo o que um host pode
  dizer ao motor, uma tecla com a convenção do teclado, texto digitado, uma composição, um ponteiro num
  ponto das coordenadas da própria superfície com o tipo dele (um mouse, um dedo, uma caneta), o foco e
  os eventos da área de transferência, e o que o host lhe pergunta de volta: os cursores da entrada, que
  o host pinta e faz piscar, onde fica a entrada de texto da plataforma (`InputBounds`: a célula ativa,
  depois o cursor, onde um método de entrada abre a janela dele), um pedido do teclado
  (`FocusVersion`), e o aspecto do ponteiro num ponto (`CursorAt`: uma mira onde um toque pegaria a alça
  de preenchimento, um I sobre o editor). A geometria também é do motor: o componente entrega
  o `SheetController.Grid` (um `SheetGrid`, a rolagem do viewport e as extensões dos cabeçalhos)
  enquanto constrói, e o motor lê a rolagem como ela está no momento do toque, pelos eixos do
  documento como `TableSpans` (`SheetDocument.RowSpans`, `ColumnSpans`), então um toque vira a mesma
  célula, o mesmo esticamento, a mesma edição ou o mesmo preenchimento nos dois alvos, em qualquer
  deslocamento.

**O componente** (`eQuantic.UI.Spreadsheets`, o assembly da família acima de `eQuantic.UI.Components`,
que o SDK acrescenta como acrescenta os gráficos; uma página escreve `Spreadsheet(controller)`, a factory
em escopo em todo lugar, ou nomeia o tipo com `using eQuantic.UI.Spreadsheets;`):

```csharp
var ledger = new SheetController(rows: 100_000, cols: 100);
ledger.Document.SetCell(new CellRef(0, 0), "Ledger");

Spreadsheet(ledger, height: SizeValue.Fill)
```

- **Uma grade em dois eixos.** A planilha é uma `SheetSurface` sobre um [`TableView`](TableView-pt-BR):
  os cabeçalhos de coluna são a primeira linha fixada dele, os números de linha a primeira coluna
  fixada, e a célula (r, c) da planilha é a célula (r + 1, c + 1) dele. Cabeçalhos e células
  compartilham um layout e uma rolagem, então uma célula começa sob o cabeçalho da sua coluna em toda
  largura e todo deslocamento, por construção, e só as células à vista são construídas, nos dois
  eixos, até as 1 048 576 linhas por 16 384 colunas do Excel. A roda, um trackpad, um dedo e as barras
  de rolagem a rolam; numa página que rola, ela ocupa o espaço que a página mostra e rola dentro dele.
  A coluna dos números de linha é tão larga quanto o número mais largo que ela mostra, medido na
  tipografia do cabeçalho, então ela se alarga depois da linha 9 999.
- **A célula ativa fica à vista.** Uma tecla que a move, uma colagem, um preenchimento, um desfazer e
  um refazer sobem a versão de revelação do motor, e o componente entrega ao viewport um pedido para
  revelar a célula ativa livre dos cabeçalhos; um toque não revela nada, a célula está sob o
  ponteiro. PageDown e PageUp a movem pelas linhas que a grade mostra sob os cabeçalhos.
- **Um arrasto mantido rola.** Uma seleção ou um preenchimento arrastado além de uma borda das células
  entrega a posição dele à rolagem do viewport, que rola mais rápido quanto mais além da borda ele é
  mantido, e o motor acompanha a grade enquanto ela se move (`SheetController.Follow`), então a
  seleção continua alcançando as células que entram à vista. A soltura ou um cancelamento o para.
- **As marcas.** Cada intervalo é um retângulo, um preenchimento translúcido sob um contorno, com a
  célula ativa sem preenchimento dentro do intervalo ativo; o anel da célula ativa, o preview do
  preenchimento e a alça de preenchimento também são marcas, todas desenhadas pela tabela acima das
  células, a partir dos retângulos do motor, e cortadas onde passam sob um cabeçalho fixado. Enquanto a
  grade não tem o teclado, os intervalos e o anel são desenhados esmaecidos. Uma célula é construída só a partir do seu valor, as
  linhas dele a partir do topo quando o valor tem uma quebra de linha, então uma mudança de seleção não
  reestiliza nenhuma célula.
- **O cursor desliza.** O anel da célula ativa é uma marca com chave e deslize (`TableViewCell.Key` e
  `Glide`, o `AnimatedPositioned` do Flutter para uma marca): uma tecla ou um toque que o move o leva
  na duração de estado do tema, e com movimento reduzido ele fica onde chega na hora.
- **Lida em voz alta.** Para um leitor de tela a grade é uma grade com o nome da planilha: as letras
  encabeçam as colunas, os números encabeçam as linhas, uma célula é lida com o que guarda, as células de
  cada intervalo selecionado estão selecionadas e a célula ativa é a atual. Cada movimento é anunciado de
  forma educada com o endereço da célula e o que ela guarda ("B3, 14,02"; "C3, em branco"), e Shift+setas
  anunciam o intervalo e o seu tamanho ("B3:C5, 3 linhas por 2 colunas"), na língua da página, onde quer
  que o leitor esteja. Ativar uma célula pelo leitor a torna ativa, e ativar um cabeçalho seleciona a sua
  coluna ou a sua linha.
- **O editor da célula** também é uma marca, sobre as células que o motor diz que ele cobre: a célula
  ativa, crescida para a direita em colunas inteiras enquanto a linha mais larga da entrada precisa de
  espaço e para baixo em linhas inteiras enquanto as linhas dela precisam, nunca além das bordas da
  vista, onde o texto dele desliza para manter o cursor à vista. Ele desenha a entrada na tipografia das
  próprias células, a seleção sob o texto e uma composição sublinhada; um toque dentro dele posiciona o
  cursor, um arrasto seleciona e um duplo clique seleciona uma palavra, e um duplo clique numa célula em
  repouso a abre com o cursor onde caiu.
- **Todo caractere que um teclado digita.** A planilha lê o texto pela própria porta de texto da
  plataforma, a que o editor de código tem, e a mantém a vida toda, porque uma composição morre quando o
  teclado se move: uma tecla morta, os candidatos de um método de entrada, o AltGr e o seletor de emoji
  chegam à célula, e a composição aparece nela enquanto é montada.
- **A barra de fórmulas e a caixa de nome** são componentes próprios, posicionados pelo app, vistas do
  mesmo controller:

  ```csharp
  var bars = Row(gap: Space.S2);
  bars.Add(NameBox(ledger));
  bars.Add(new Flexible(FormulaBar(ledger), 1));
  page.Add(bars);
  page.Add(new Flexible(Spreadsheet(ledger, height: SizeValue.Fill), 1));
  page.Add(StatusBar(ledger));
  ```

  A barra mostra o valor da célula ativa em repouso e a entrada enquanto ela é editada, o mesmo
  documento que o editor da célula mostra, então as duas concordam tecla a tecla; um toque nela edita a
  célula a partir dali, e Enter, Tab e Escape devolvem o teclado à grade. A caixa mostra o endereço da
  célula ativa, ou o tamanho de um arrasto (`5L x 3C`, na língua do app); Enter vai aonde lhe mandam, um
  texto que não nomeia nada é mantido e marcado como inválido, e um balão sob a caixa diz que a referência
  não é válida, na língua do app: um leitor de tela ouve a caixa como inválida, descrita por essas
  palavras, e as ouve uma vez quando aparecem. Digitar de novo ou Escape tira o balão, e Escape devolve o
  endereço. A barra de
  status, enquanto a seleção tem duas ou mais células em uso, escreve a Contagem delas e, quando
  algumas têm um número, a Soma e a Média, cada célula contada uma vez por mais intervalos que a
  cubram, na língua e na cultura do app (`7,01` é um número numa página pt-BR), e avisa enquanto o
  modo de adicionar está ligado. Toda vista ouve o controller (`Refreshed`), e um app que muda o próprio controller chama `controller.Refresh()`.
- **A seleção do Excel**: um toque num cabeçalho seleciona a linha ou a coluna inteira, um arrasto
  pelos cabeçalhos estica a faixa, Shift+clique a estica a partir da faixa da âncora e ⌘/Ctrl+clique a
  adiciona como intervalo; o canto seleciona tudo; um cabeçalho é destacado enquanto um intervalo cruza
  a faixa dele, e fortemente enquanto um cobre a linha ou a coluna inteira. Os cabeçalhos são lidos
  pelo motor, com os modificadores, e deixam o teclado na planilha, a única parada dela na ordem de
  Tab. Nas células, Shift+clique estica a partir da âncora sem mover a célula ativa, um arrasto simples
  varre um intervalo, ⌘/Ctrl+clique adiciona uma célula e um arrasto com ⌘/Ctrl um intervalo. O último
  intervalo é o ativo e tem a célula ativa: copiar, recortar, colar, ⌘D/⌘R e a alça de preenchimento
  agem nele, e Delete e Ctrl+Enter em todos os intervalos.
- **Um dedo** toca ou arrasta, como em toda plataforma de toque: o toque dele não seleciona nada até
  ele levantar, a soltura seleciona a célula em que ele começou, e um arrasto que a grade assume não
  seleciona nada (o host diz ao motor que o toque lhe foi tomado). Arrastar a alça de preenchimento
  pelo toque chega com o toque longo.
- **A alça de preenchimento**, o quadradinho do Excel no canto inferior direito da seleção, arrasta um
  preview pelo eixo DOMINANTE e despeja o bloco de origem por ele ao soltar, ladrilhando com volta em
  fase nas quatro direções, como UM passo de desfazer. ⌘D/⌘R despejam para baixo/direita pelo mesmo
  motor no keymap compartilhado. A semântica do gesto (`BeginFill`/`UpdateFill`/`CommitFill`, `Fill`,
  `FillDown`, `FillRight`, `SelectTo`) vive no controller, então os dois alvos preenchem de forma
  idêntica.
- **Redimensionar por arrasto**: a aresta final de cada cabeçalho carrega uma pega `Draggable` invisível
  de 6dp (`Stack` + `Positioned`, `Follows = false`). Os movimentos fazem preview direto no documento
  (`SetColWidth`/`SetRowHeight`); a soltura rebobina o preview e assenta o gesto inteiro como UM
  `Controller.Resize` desfazível. Os pisos (`MinColWidth` 24, `MinRowHeight` 14) mantêm uma lasca
  agarrável, limitados no componente, não no `Min`/`Max` do nó (esses reconstroem no meio do arrasto).
- **As cores vêm do slot de planilha do tema.** O `IAppTheme.Sheet` responde um `SheetTheme` cujos
  membros são todos opcionais (as linhas de grade, o fundo e o texto dos cabeçalhos, o sombreado deles
  quando selecionados e o destaque da faixa inteira, o fundo e o texto das células, o preenchimento e o
  contorno do intervalo, o contorno ativo, o preenchimento e o contorno esmaecidos de uma grade sem o
  teclado, o preview do preenchimento e a alça); um membro que o slot deixa de fora é tirado das cores
  de base do tema, então um tema que nunca pensou em planilhas desenha uma, e o slot chega ao browser
  no JSON do tema:

  ```csharp
  public SheetTheme? Sheet => new() { Gridline = BorderStrong, RangeFill = FocusRing.WithOpacity(0.12f) };
  ```
- Ligação da interação: os dois hosts entregam os eventos da plataforma ao modelo e não decidem nada.
  O host nativo entrega toques, movimentos, teclas, texto, o texto marcado de uma composição e a sua
  área de transferência, pinta os cursores da entrada e ancora a janela de um método de entrada onde o
  modelo diz; o rebaixamento web (`lowerSheetSurface`), uma div com `role="grid"` e `user-select: none`
  (um arrasto de seleção pinta a faixa, não a varredura azul do browser), guarda a porta de texto da
  superfície de código, uma textarea que é a parada da planilha na ordem de Tab e lê o `beforeinput`, os
  eventos de composição e os eventos de copiar, recortar e colar do próprio browser, tira do `keydown`
  só o que o keymap reivindica (nunca as teclas de recarregar do browser), e entrega ao modelo os
  eventos de ponteiro com o tipo deles e a contagem de cliques da plataforma, capturados até o toque
  levantar.
- **Cursores de ponteiro**: as pegas de redimensionamento dizem col-resize/row-resize pelo
  `BoxStyle.Cursor`, o espelho do `cursor` do CSS que o web emite e o Photon registra como uma
  `CursorRegion`; a alça de preenchimento diz crosshair porque o motor diz (`CursorAt`), nos dois
  alvos.

### Uma célula guarda o valor que significa

*Desde **0.2.0-preview.81***  <!-- eq:since 0.2.0-preview.81 symbol="interface ISheetCalculator" src="src/eQuantic.UI.Sheet" -->

Até esta versão toda célula era uma string. Agora uma célula guarda o que foi digitado (a barra de fórmulas continua
mostrando isso) e, ao lado, o valor que isso significa: um número, um texto, um booleano, uma data ou um erro. O valor
é lido UMA vez, quando a entrada é escrita, na cultura em que o app roda, pelas regras do próprio .NET e como o Excel
lê, e continua sendo o que foi lido se a cultura mudar depois. O navegador lê cada entrada exatamente como o servidor.

```csharp
var ledger = new SheetController(rows: 100_000, cols: 100);
ledger.Document.SetCell(new CellRef(0, 0), "1,000");

SheetValue amount = ledger.Document.GetValue(new CellRef(0, 0)); // the number 1000 in en-US
string shown = ledger.Document.Shown(new CellRef(0, 0));          // what the cell draws: "1,000"
```

- **O que uma entrada significa.** `1,000` é mil em `en-US` e `7,01` é texto ali, porque um separador de milhar só
  vale onde separa grupos inteiros como a cultura os escreve; em `pt-BR` `7,01` é um número e `7.01` é texto. Um `%`
  no fim divide por cem (`50%` é 0,5). Uma data ou uma hora que a cultura lê é uma data (uma hora sozinha é uma fração
  de dia). As palavras da cultura para verdadeiro e falso, em qualquer caixa, são booleanos: o componente entrega ao
  motor as palavras das strings do SDK, em cada idioma que ele tem. Os sete códigos de erro do Excel (`#NULL!`,
  `#DIV/0!`, `#VALUE!`, `#REF!`, `#NAME?`, `#NUM!`, `#N/A`) são erros. O resto é texto, e uma entrada vazia não guarda
  valor.
- **O documento.** `SheetDocument.GetValue(cell)` responde o valor e `GetCell(cell)` continua respondendo a entrada.
  `SetValue(cell, input, value)` é o caminho de carga de uma importação que já conhece seus valores, os resultados em
  cache de uma planilha, por exemplo; como `SetCell`, não é desfazível, enquanto uma edição pelo controlador é, e o
  desfazer devolve o valor que foi lido, não um lido de novo. `Reader` é o `SheetValueReader` que lê as entradas, e
  `Shown(cell)` é o que a célula desenha.
- **Um calculador se conecta.** `ISheetCalculator` é a costura que um motor de fórmulas usa, e o pacote opcional
  [`eQuantic.UI.Sheet.Formulas`](Formulas-pt-BR) a implementa. `Claims(input)` diz se uma entrada é uma que ele calcula,
  `Bind(cell, input)` ouve toda entrada que o documento guarda, `Evaluate(cell, document)` responde o valor do que ele
  ligou e `Dependents(changed)` nomeia, uma vez cada, na ordem de avaliá-las, as células cujos valores seguem qualquer
  uma das alteradas. Entregue-o ao controlador, `new SheetController(calculator: new FormulaCalculator())`, ou atribua-o a
  `SheetDocument.Calculator`: o documento faz o bind de cada escrita, recalcula uma vez por passo, e uma célula
  reclamada mostra o valor como o formato Geral do Excel o escreve, enquanto a entrada continua na barra de fórmulas.
  Referências, ordem e ciclos são do calculador; o motor só guarda os valores. Sem calculador, `=7*6` é o texto que foi digitado.
- **Uma célula desenha o tipo do seu valor.** Números e datas ficam no fim da célula, texto no começo, booleanos e
  erros no meio. Um texto mais largo que a célula corre sobre as células vazias depois dela, na mesma linha, sem linha
  de grade por cima, e é cortado na primeira que guarda algo; as células cobertas continuam lidas como vazias por um
  leitor de tela. Um número ou uma data mais largo que a coluna mostra `#` repetido pela largura da coluna, e alargá-la
  mostra o número de novo.
- **A alça de preenchimento continua uma série.** Números seguem o passo da sua tendência linear, um número só é
  copiado, uma data segue por um dia (duas ou mais, pelo passo delas), um dia da semana ou um mês segue pelos nomes da
  própria cultura, por extenso ou abreviados, e um texto que termina em número segue contando (`Item 1`, `Item 2`);
  números escritos como porcentagem continuam porcentagem (`10%`, `20%`, depois `30%`), e o resto é copiado. Segurar
  Ctrl (⌥ no Mac) ao soltar troca a série e a cópia. Um preenchimento para cima ou para a esquerda conta para trás,
  enquanto Ctrl+D e Ctrl+R continuam copiando. Arrastar a alça de volta para dentro da seleção sombreia as células que
  ela deixa e as limpa ao soltar, em um passo do desfazer. Um duplo clique na alça preenche para baixo até a última
  linha dos dados da coluna ao lado da seleção (a da esquerda, ou a da direita quando a da esquerda está vazia ali):
  `SheetController.FillToData()` é o mesmo movimento para um host sem mouse.
- **AutoComplete.** Em uma entrada, digitar o começo de um texto que a coluna já guarda nas células acima e abaixo da
  célula, sem lacuna, mostra o resto dele selecionado depois do cursor quando é a única correspondência; continuar
  digitando o substitui, Backspace o tira e Enter ou Tab escreve o texto inteiro. Um começo que corresponde a vários
  textos, e um número, não oferece nada.
- **A barra de status lê valores.** Uma célula conta como número quando seu valor é um número ou uma data, então `1,000`
  soma mil em uma página `en-US` e `7,01` é texto ali.

A exibição de um número (um formato, uma moeda) não está nesta versão: `R$ 10` e `$10` continuam texto até chegarem os
formatos de [#988](https://github.com/eQuantic/equantic-ui/issues/988).

Escopo: fórmulas só pelo pacote opcional [Formulas](Formulas-pt-BR), sem formatação por célula, sem mesclas, sem painéis congelados; o editor
não quebra uma linha na borda da vista até chegarem as linhas com quebra. As
suítes de controller, edição e componente dirigem a grade pelo host; o gêmeo transpilado roda os
mesmos movimentos sob o vitest, mais specs de superfície web com eventos DOM de verdade.

### Copiar uma fórmula

*Desde **0.2.0-preview.81***  <!-- eq:since 0.2.0-preview.81 symbol="public bool MoveRange" src="src/eQuantic.UI.Sheet" -->

Uma cópia põe na área de transferência o que as células copiadas mostram: uma célula com `=A1` e A1 em 7 põe `7`, e uma
planilha sem calculadora copia exatamente o que sempre copiou. A planilha também lembra o que copiou, então uma colagem
dentro dela escreve as fórmulas com as referências relativas movidas e as ancoradas mantidas (`#REF!` fora da grade),
enquanto o texto colado de outro aplicativo é escrito como foi digitado. Veja [Formulas](Formulas-pt-BR).

---

## Sortable: listas que um ponteiro põe em ordem

*Desde **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="class Sortable" src="src/eQuantic.UI.Primitives" -->

Um `Sortable` é uma lista cujos `SortableItem`s um ponteiro põe em ordem ao longo do seu `axis`, e as listas
que compartilham um `group` recebem os itens umas das outras, inclusive uma vazia: as colunas de um quadro.
Os dois nós marcam o seu filho e não acrescentam caixa, então a lista é disposta como você a escreveu.

```csharp
Sortable(
    Column(gap: Space.S2, children: [.. cards.Select(card => SortableItem(Card(card), card.Id))]),
    id: "todo",
    onDropped: drop => SetState(() => Move(drop.Item, drop.To, drop.Index)),
    group: "board",
    onHovered: drop => SetState(() => _landing = drop),
    accepts: drop => !drop.Item.StartsWith("locked", StringComparison.Ordinal))
```

- **A soltura é sua.** `onDropped` entrega um `SortDrop`: o id do item, a lista que ele deixou (`From`), a
  lista onde cai (`To`) e a posição que toma ali, contada nessa lista sem ele, então movê-lo é "tirar e
  inserir em `Index`". Nada é reordenado pelas suas costas; o próximo build mostra para onde ele foi.
- **Onde cairia** é informado enquanto um item é carregado (`onHovered`, `null` quando ele sai), então você
  desenha a sua linha ou o seu vão a partir do tema. `accepts` é perguntado antes, e um lugar que ele recusa
  não é oferecido nem recebe a soltura. Uma lista com `nests: true` também recebe um item DENTRO de outro (a
  metade do meio da caixa dele), que `SortDrop.Into` nomeia.
- **Na web e no Photon**, um mouse pega um item depois de 5 px, então um toque que não se desloca continua tocando, e um
  dedo depois de segurá-lo parado por 250 ms, então um gesto de deslizar continua rolando. Uma cópia segue o
  ponteiro e se inclina conforme a velocidade lateral (até 12°, nunca quando o sistema pede menos movimento), o item fica esmaecido no lugar, o rolador sob o ponteiro rola perto da borda, Escape o devolve, e
  o clique em que um arrasto termina nunca chega ao item.

- **O teclado** ordena do mesmo jeito, a partir do foco do item (uma caixa sem foco próprio vira uma parada
  de Tab): Espaço pega o item, as setas ao longo da lista o movem, as setas transversais o levam à lista
  vizinha do grupo, Espaço ou Enter o soltam, e Escape, Tab ou um toque o devolvem. Cada passo é dito numa
  região viva educada ("Draw the tree pego, posição 1 de 3 em To do."), nomeando a lista por `label`, no web e
  no Photon, e depois de soltar o teclado acompanha o item.
- **As palavras são da lista.** O que um leitor ouve são os `announcements` da lista: os do SDK, no idioma do
  leitor, a menos que você passe os seus. O texto de cada passo tem lacunas numeradas, `{0}` o nome do item,
  depois `{1}` a posição, `{2}` a contagem e `{3}` o nome da lista, ou `{1}` o item dentro do qual ele cai, e um
  texto pode deixar qualquer uma de fora. Um transporte fala nas palavras da lista de onde o item foi pego. Um item
  é nomeado nelas pelo seu `name` quando tem um, e pelo que contém caso contrário: um título que contém um botão
  "Sort by Amount" é `name: "Amount"`. As `Instructions` descrevem cada controle de um item, depois do que já o
  descreve, então quem lê ouve as teclas depois do nome do controle, na web e no Photon; um campo num item guarda as
  suas próprias teclas e não é descrito com elas.

```csharp
Sortable(
    Column(gap: Space.S2, children: [.. cards.Select(card => SortableItem(Card(card), card.Id))]),
    id: "todo",
    onDropped: drop => SetState(() => Move(drop.Item, drop.To, drop.Index)),
    label: "To do",
    announcements: new SortAnnouncements(
        Instructions: "Space picks the card up, the arrows move it, Space drops it.",
        PickedUp: "{0} lifted from {3}.",
        Moved: "{0}: slot {1} of {2}.",
        MovedInto: "{0} on top of {1}.",
        Refused: "{0} cannot go there.",
        Dropped: "{0} placed in {3}, slot {1}.",
        DroppedInto: "{0} placed on {1}.",
        PutBack: "{0} is back where it was."))
```

- **A aparência é do tema.** Um item carregado fica esmaecido no seu lugar, e a cópia dele segue o ponteiro sob uma
  sombra, inclinando-se com a velocidade. Um tema define essa aparência para todas as listas
  (`With(sortable: new SortableTheme { … })`), e uma lista põe o seu próprio `style` por cima, membro a membro:
  `LiftedOpacity` (0.4), `CopyOpacity` (0.92), `CopyElevation`, um nível da escala de elevação do tema (4), e
  `MaxLean`, o máximo que a cópia se inclina, em graus (12; 0 a mantém em pé). Um item carregado guarda a aparência da
  lista de onde foi pego, na web e no Photon.

```csharp
ui.UseTheme(PhotonTheme.Instance.With(sortable: new SortableTheme { CopyElevation = 5, MaxLean = 6 }));

Sortable(
    Column(gap: Space.S2, children: [.. cards.Select(card => SortableItem(Card(card), card.Id))]),
    id: "done",
    onDropped: drop => SetState(() => Move(drop.Item, drop.To, drop.Index)),
    style: new SortableTheme { LiftedOpacity = 0.25f, MaxLean = 0 })
```

- **Profundidades.** Uma lista cujos itens são as linhas de uma árvore diz a profundidade de cada um: `indent` na
  lista, a distância transversal ao seu eixo entre dois níveis, e `depth` em cada item, 0 no topo. Um item então leva
  consigo os itens mais fundos logo depois dele, a sua subárvore, e um lugar entre dois itens diz em `SortDrop.Depth`
  a profundidade em que ele cai, da profundidade do item depois do lugar até uma a mais que a do item antes dele. O
  ponteiro escolhe pelo deslocamento transversal, um nível por `indent` a partir da do próprio item, e as setas
  transversais passo a passo, indo para a lista vizinha só quando o lugar não oferece outra profundidade. Uma
  profundidade que `accepts` recusa cede à mais próxima que o lugar permite, e um leitor ouve a posição entre os
  itens daquela profundidade e o nome do item que os contém. O `TreeView` é construído assim.

```csharp
Sortable(
    Column(children: [.. rows.Select(row => SortableItem(Line(row), row.Id, depth: row.Depth))]),
    id: "outline",
    onDropped: drop => SetState(() => Move(drop.Item, drop.Index, drop.Depth)),
    nests: true,
    indent: 24)
```

Escopo: no Photon o teclado chega a um item por um controle dele (uma caixa sem nenhum não é parada de Tab lá)
([#1599](https://github.com/eQuantic/equantic-ui/issues/1599)).

## DropZone: um bloco cai onde é solto

*Desde **0.2.0-preview.79***  <!-- eq:since 0.2.0-preview.79 symbol="class DropZone" src="src/eQuantic.UI.Primitives" -->

Uma `DropZone` é uma área sobre a qual um `DragItem` é carregado e solto onde quer que a pessoa o largue: a semana
de uma agenda, onde um evento muda para outro horário e outro dia. As zonas que compartilham um `group` recebem os
itens umas das outras, uma semana com uma zona por dia. Os dois nós marcam o seu filho e não acrescentam caixa,
então a grade é disposta como você a escreveu, um `Stack` com os seus blocos em `Positioned`s.

```csharp
DropZone(
    Stack(height: 480, children: [.. day.Events.Select(e => Positioned(DragItem(EventCard(e), e.Id, name: e.Title), top: e.Top, start: 0))]),
    id: day.Id,
    onDropped: drop => SetState(() => Move(drop.Item, drop.To, drop.Position.Y)),
    group: "week",
    step: new Size(0, 24),
    onHovered: drop => SetState(() => _landing = drop),
    accepts: drop => drop.To != "sunday",
    describes: drop => $"{drop.To}, {TimeAt(drop.Position.Y)}",
    label: day.Name)
```

- **A soltura é sua.** `onDropped` entrega um `ZoneDrop`: o id do item, a zona que ele deixou (`From`), a zona onde
  cai (`To`) e onde nela (`Position`): o canto superior inicial do bloco, medido do topo da zona e do início da
  leitura, então um bloco pego pelo meio cai com o topo onde o topo foi carregado. Nada se move pelas suas costas;
  o próximo build mostra para onde ele foi. `Pointer` é onde está o ponteiro nas mesmas coordenadas, para uma zona
  de várias colunas que escolhe a coluna pelo dedo.
- **Os passos são seus.** `step` é o tamanho de um passo na horizontal e na vertical: um lugar é ajustado a ele em
  cada eixo cujo passo é maior que 0, e mantido dentro da zona, no último passo em que o bloco ainda cabe. Um aviso
  é feito cada vez que o lugar ajustado muda, meia hora e não um pixel.
- **Onde cairia** é informado enquanto um bloco é carregado (`onHovered`, `null` quando ele sai), então você pinta o
  lugar a partir do tema. `accepts` é perguntado antes, e um lugar que ele recusa não é oferecido nem recebe a
  soltura: um dia fechado.
- **Na web e no Photon**, um mouse pega um bloco depois de 5 px, então um clique que não se desloca continua abrindo
  um bloco que é um link, e um dedo depois de segurá-lo parado por 250 ms, então um gesto de deslizar continua
  rolando. Uma cópia segue o ponteiro, o bloco fica esmaecido no lugar, o rolador sob o ponteiro rola perto da
  borda, Escape o devolve, e o clique em que um carregamento termina nunca chega ao bloco. A aparência é a do
  `SortableTheme` do tema, como a de um item de uma lista ordenável.
- **O teclado** carrega um bloco a partir do foco dele (uma caixa sem foco próprio vira uma parada do Tab): Espaço o
  pega, as setas o movem um passo e, num eixo cujo passo é 0 ou além da borda da zona, para a zona mais próxima do
  grupo naquela direção, passando pelos lugares que `accepts` recusa; Enter ou Espaço o solta, e Escape, Tab ou um
  toque o devolvem.
- **As palavras são do app.** Cada passo é dito por uma região viva educada nos `announcements` da zona, os do SDK
  no idioma de quem lê a menos que você passe os seus: `{0}` é o nome do bloco, o seu `name` ou o que ele contém, e
  `{1}` o lugar, nas suas palavras vindas de `describes`, ou o `label` da zona sem ele ("Dentista pego, terça,
  10:30."). As `Instructions` descrevem cada controle de um bloco, como as de um item ordenável, na web e no Photon.

Ponha o rolador em volta da zona, nunca dentro dela: um lugar é medido na caixa da própria zona, que se move com a
rolagem em volta.

Escopo: no Photon o teclado chega a um bloco por um controle próprio dele (uma caixa sem nenhum não é parada do Tab
ali), como o item de uma lista ordenável ([#1599](https://github.com/eQuantic/equantic-ui/issues/1599)).

## DataTable: colunas que a pessoa ordena e dimensiona

*Desde **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="OnColumnsReordered" src="src/eQuantic.UI.Components" -->

Um `DataTable` deixa a pessoa pôr as colunas na ordem que quiser e dar a uma coluna a largura que quiser, e avisa
você, como avisa qual título foi pressionado para ordenar. Você guarda as duas, e o build seguinte as desenha.

```csharp
new DataTable(_columns, rows)
{
    ColumnOrder = _order,
    OnColumnsReordered = order => SetState(() => _order = order),
    OnColumnResized = (column, width) => SetState(() =>
        _columns[column] = _columns[column] with { Track = GridTrack.Fixed(width) }),
}
```

- **A ordem é uma lista de posições** em `Columns`, na ordem em que são desenhadas; nula, desenha-as como foram
  declaradas. As células de uma linha ficam na ordem declarada e seguem a sua coluna, e `SortColumn`, `OnSort` e
  `OnColumnResized` continuam a nomear uma coluna pela posição declarada. Uma ordem que deixa uma coluna de fora,
  ou nomeia uma duas vezes, ainda desenha cada coluna uma vez.
- **Mover uma coluna.** Enquanto `OnColumnsReordered` estiver definido, um título é arrastado por um ponteiro para
  outro lugar, ou movido pelo teclado: Espaço o pega, as setas o movem, Espaço o solta, e cada passo é dito a quem
  usa um leitor de tela. Uma linha mostra onde ele cai, na `TableTheme.ColumnDropColor` do tema. Um título que
  ordena ainda ordena com um clique que não se desloca e com Enter. A tabela entrega a nova ordem inteira.
- **Redimensionar uma coluna.** Enquanto `OnColumnResized` estiver definido, toda coluna cuja trilha é uma largura
  (`GridTrack.Fixed`) tem uma alça na borda do título: arraste-a e a largura segue o ponteiro, ou foque-a e as setas
  a mudam de 16 em 16 dp. Uma coluna fica entre a sua `MinWidth` (64 dp) e a sua `MaxWidth` (1024 dp). Uma coluna
  cuja largura o layout decide (`Flex`, `Auto`) não tem alça e fica com o que as outras deixam. Um leitor de tela
  ouve a alça como um separador com a sua largura, na web e no Photon.

Escopo: no Photon um título que não ordena só é movido por um ponteiro, já que não tem controle próprio
([#1599](https://github.com/eQuantic/equantic-ui/issues/1599)).

## Um selo de canto, e o contrato que o `Positioned` é

O `Positioned` é um contrato com o PAI: como um peso de flex, ele não significa nada em nenhum outro
lugar. Ele tem que ser filho de um `Stack`, e até a 0.2.0-preview.18 isso significava filho *direto*: um
componente cujo `Build` devolvia um não era reconhecido, degradava para o filho dele, e entrava no fluxo.
Um botão de canto renderizava acima da laje a que ele pertencia, colado na aresta esquerda, nos dois
alvos e em silêncio.

Os dois realizadores agora resolvem através do componente, então isto funciona:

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

## Saber quando algo está na tela

*Desde **0.2.0-preview.20***  <!-- eq:since 0.2.0-preview.20 symbol="class InView" src="src/eQuantic.UI.Primitives" -->

```csharp
InView(Heading(section.Title), visible => SetState(() => _active = visible ? section.Id : _active))
```

A pergunta que um índice de conteúdo de fato faz é *para qual título o leitor está olhando*, e o único
jeito de responder isso era a posição de rolagem da página, que vive num `ScrollView`, então o artigo
tinha que ser embrulhado num. Isso muda o modelo de rolagem da página inteira: o cabeçalho sticky para de
grudar na janela, a restauração de rolagem do próprio browser para de funcionar, e a barra de endereço
para de se esconder num celular.

Um deslocamento cru também não teria ajudado muito. Ele é um número nas coordenadas da página, e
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

Duas coisas tinham que ser verdade no web antes de qualquer disso reportar algo, e as duas eram falsas
quando isto foi publicado (corrigido na **0.2.0-preview.21**):

- **O marcador vai no FILHO**, nunca no embrulho transparente para o layout. O `display: contents` não
  gera caixa, então um observador apontado ao embrulho fica olhando um retângulo 0×0 na origem. Ele
  reporta fielmente, sobre um lugar onde o título nunca está.
- **Os observadores anexam depois que a passada foi ESCRITA.** Uma passada produz uma árvore; o gerente de
  render a escreve assim que a passada retorna. Comitar dentro da passada procurava elementos que ainda
  não existiam, não achava nenhum, e limpava as declarações, então uma página recém-hidratada carregava
  todo nó marcado sem observador, e só um re-render posterior os anexava. Numa página onde mais nada muda,
  isso é nunca.

## Onde um link deixa o leitor

*Desde **0.2.0-preview.23***  <!-- eq:since 0.2.0-preview.23 symbol="bool KeepsPosition" src="src/eQuantic.UI.Primitives" -->

```csharp
new Link("/docs/Storage", Text("Storage")) { KeepsPosition = true }
```

Uma navegação começa a nova página no topo dela, o que está certo para um link que te leva a outro lugar
e errado para um que troca um painel ao lado de uma lista em que você estava na metade. Uma barra lateral
de documentação é o caso que dá nome a isso: o shell é preservado e só umas duas centenas de nós são
remendados, e aí tudo salta para o topo, o que lê, para quem está olhando, exatamente como se a página
tivesse recarregado.

Chrome que mantém a PRÓPRIA rolagem nunca teve o problema e não precisa disto. Isto é para os layouts em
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
algo que uma árvore declara. Então uma galeria de documentação, uma revisão de design e uma suíte de
regressão visual só conseguiam mostrar o estado de repouso de um controle, e os três estados que um leitor
mais quer comparar eram os três que página nenhuma conseguia desenhar.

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

*Desde **0.2.0-preview.67***  <!-- eq:since 0.2.0-preview.67 symbol="Payment = 16" src="src/eQuantic.UI.Primitives" -->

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
{ "EQuantic": { "FrameHost": { "AllowedOrigins": [ "https://backoffice.example.com" ] } } }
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

## Veja também

- [Componentes write-once](WriteOnceComponents-pt-BR): a arquitetura compartilhada sobre a qual estes componentes andam
- [Design System](DesignSystem-pt-BR): tokens, densidade, tematização, o motor de estilo atômico
- [Editor de código](CodeEditor-pt-BR): o modelo do editor, o `CodeBlock` e o `CodeEditor`
- [Integração com o servidor](ServerIntegration-pt-BR): SSR, SEO e configuração do servidor
