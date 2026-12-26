# Interação e acessibilidade

> 🌐 Esta página em: [English](Interaction) · **Português** · [Español](Interaction-es) · [Français](Interaction-fr) · [Deutsch](Interaction-de)

Como cada componente se comporta com o teclado, o ponteiro e um leitor de tela: o contrato que cada
um cumpre, o conteúdo que recebe no lugar de uma string, e o ponteiro bruto e os gestos para um
componente do próprio app. O catálogo de componentes está em [Componentes](Components-pt-BR).

## O contrato de interação

O contrato de interação do design system é implementado pelos realizadores, então cada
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

`Button`, `FormSubmit` e `Chip` recebem um `child`, e `Checkbox` e `RadioGroup` um `title`, cada um um nó: uma string,
ou uma linha com um ícone, um selo ou um componente do próprio app. Um texto que não diz o seu próprio visual é
desenhado como o rótulo do controle, e um `Icon` no tamanho dos ícones do próprio controle.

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
`actionTitle` que a sua ação revelada mostra. Uma string também funciona, e um texto que não nomeia visual próprio é
desenhado como o título da linha, a sua legenda, o cabeçalho da seção ou as palavras da ação.

```csharp
ListItem(Row(gap: Space.S1, children: [Text("Inbox"), Badge(3)]), "3 new", onPressed: Open)
new AccordionItem(Row(gap: Space.S2, children: [Icon(Icons.Info), Text("Shipping")])) { Content = details }
new SwipeableRow(row, actionTitle: "Archive", Icon(Icons.Check), onAction: Archive)
```

Uma linha que se toca, o cabeçalho de uma seção e uma ação revelada são nomeados pelas palavras do seu conteúdo, na web
e no Photon. Uma linha é lida pelo seu título e pelo seu subtítulo juntos, como o `ListTile` do Flutter os junta.

### Um diálogo, um aviso, um tooltip ou um avatar mostra o conteúdo do próprio app

*Desde **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="public VisualNode Message" src="src/eQuantic.UI.Components" -->

O que esses componentes mostram é um nó, uma linha com um ícone, um valor em negrito ou um componente do próprio app, e
uma string também funciona. Um `Dialog` recebe `title`, `content` e `actions`, uma `DialogAction` o seu `Child`, um
`Toast` o seu `content` e a sua `action`, um `Banner` o seu `title` e o seu `content`, um `Tooltip` a sua `message`, um
`EmptyState` o seu `icon`, `title` e `content`, e um `Avatar` o seu `child`. Cada texto que não nomeia visual próprio é
desenhado no visual que o componente lhe dá, e um nó que nomeia o seu próprio visual o mantém.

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

### O ícone de um botão, de um campo ou de uma ação é um nó do próprio app

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="public VisualNode? SelectedIcon" src="src/eQuantic.UI.Components" -->

O `leading` de um `Button`, o `icon` e o `selectedIcon` de um `IconButton`, o `leading` de um `TextInput` e de um
`FormInput`, o `icon` de um `CultureSwitcher` e o `actionIcon` de um `SwipeableRow` recebem cada um um nó:
`Icon(Icons.Plus)`, um ícone de um pacote ou um componente do próprio app. Um `Icon` que não nomeia tamanho nem cor é
desenhado no tamanho e na cor que o controle dava ao seu glifo, e um que nomeia os seus os mantém.

```csharp
Button("New invoice", onPressed: Create, leading: Icon(Icons.Plus))
IconButton(Icon(Icons.Heart), "Favourite", onPressed: Toggle, selectedIcon: Icon(Icons.HeartFilled))
TextInput(phone, onChanged, "Phone", leading: Row(gap: 4, children: [Text("+55")]))
new SwipeableRow(row, actionTitle: "Archive", Icon(Icons.Check), onAction: Archive)
```

Um botão de ícone é nomeado pelo seu `label`, um campo pelo seu título, e um botão e uma ação pelas suas palavras, seja
qual for o ícone. Um botão carregando mostra o seu spinner no lugar do nó à frente.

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

#### O nome dela, e o que recebe o foco primeiro

*Desde **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="data-eq-initial-focus" src="src/eQuantic.UI.Web" -->

A camada também diz o NOME dela (`Overlay.Label`, já que o `Dialog` passa o título como `aria-label`),
uma confirmação destrutiva é um `role="alertdialog"` anunciado assertivamente (`Overlay.Alert`), e
o foco inicial prefere a ação SEGURA: o `Dialog` marca o botão Ghost dele (`Button.InitialFocus`),
então Enter apertado por reflexo cancela em vez de destruir.

#### Uma camada começa onde o `Focus` diz

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="public FocusMove? EnterLayer" src="src/eQuantic.UI.Primitives" -->

Uma camada começa no primeiro controle dentro dela que pede o foco com `Focus(autofocus: true)`, em volta de um controle de qualquer tipo: um `Pressable`, um `Link`, um campo, um componente seu. Sem nenhum, ela começa no primeiro controle, e sem controle algum, na própria camada. `Button.InitialFocus` e `Pressable.InitialFocus` saíram, e o `Dialog` envolve o botão Ghost dele no mesmo `Focus` que um app escreve. Um campo de texto com o próprio `autofocus: true` fica com o teclado que toma, então um diálogo com um campo para digitar começa no campo, não no botão Ghost.

```csharp
public class RenameDialog(string name, Action<string> renamed, Action close) : StatelessComponent
{
    public override VisualNode Build(ComponentContext context) =>
        Overlay(label: "Rename the file", child: Column(gap: Space.S3, children:
        [
            Button("Close", Variant.Ghost, onPressed: close),
            Focus(autofocus: true, child: Button("Rename", onPressed: () => renamed(name))),
        ]));
}
```

O pedido do próprio app vem primeiro. `RequestFocus()` num nó da camada, chamado no handler que a abre, diz onde ela começa. Chamado num nó da página no handler que a fecha, diz para onde o foco vai em vez de voltar a quem abriu. Um pedido que não encontra onde pousar não muda nada.

Uma camada que toma o lugar de outra, o passo seguinte de um assistente, devolve o foco a quem abriu a primeira, e uma camada aberta de novo começa do início, não de onde parou. As mesmas regras, escritas uma vez no `FocusManager`, rodam na web e no Photon.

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

De dois atalhos da mesma combinação em que um envolve o outro, responde o de dentro, na web e no
Photon, como no Flutter respondem primeiro os atalhos mais perto do foco: num diálogo, o Escape da
barra de busca fecha a barra, e o Escape seguinte fecha o diálogo.

Um atalho de Escape espera pelo editor de código ou pela planilha em que está o teclado, na web e no
Photon, enquanto ele tem algo seu para fechar: uma lista de completação, um cartão, um snippet sendo
percorrido, um segundo cursor, uma célula em edição. Num diálogo, o Escape fecha a lista ou cancela a
edição e o diálogo continua aberto; o Escape seguinte fecha o diálogo. Qualquer outro atalho continua
respondendo antes do editor, então o ⌘K de uma paleta é do app também dentro dele, e o voltar do
Android fecha o diálogo seja o que for que o editor tenha aberto.

#### Uma combinação que nem sempre está ativa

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

#### `focusScoped` e `enabled` pela fábrica

*Desde **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="bool focusScoped = false" src="src/eQuantic.UI.Components" -->

A fábrica `Shortcut` recebe os dois, `focusScoped:` e `enabled:`, como o seu construtor, então uma tela os
passa como argumentos e nunca os define num inicializador.

#### Uma combinação que é uma no Mac e outra em todo o resto

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="KeyboardConvention? convention = null" src="src/eQuantic.UI.Primitives" -->

Um comando cuja combinação é uma no Mac e outra em todo o resto são dois atalhos, cada um dizendo a sua tradição
com `convention:`. Num host da outra, a combinação não liga nada e a tecla segue para o que mais a pegaria, então
Alt+C, uma combinação no Windows, nunca toma o ç que um Mac digita com ela:

```csharp
Shortcut(
    Shortcut(form, new KeyChord("f", KeyModifiers.Alt | KeyModifiers.Command), Replace, convention: KeyboardConvention.Apple),
    new KeyChord("h", KeyModifiers.Command), Replace, convention: KeyboardConvention.Standard)
```

### Os campos dizem à tecnologia assistiva o nome deles, e o erro

*Desde **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol=".eq-desc" src="src/eQuantic.UI.Web" -->

O `TextInput` dá à entrada o `title` dele como nome acessível, a legenda de ajuda/erro como
*descrição* acessível (associada por `aria-describedby`), e a condição de erro como `aria-invalid`.
A linha da legenda sob o campo é uma região viva em todos os alvos, presente desde o primeiro
quadro, então uma mensagem que aparece nela é anunciada uma vez, e quem percorre a página com um
leitor a encontra uma vez. O que um leitor de tela ouve é exatamente a string que a pessoa que
enxerga lê. O `SearchField` e a barra de busca do editor de código promovem o placeholder deles a um
nome de verdade: um placeholder some sob o texto, então ele nunca substitui um nome.

No Photon a condição de erro também é o estado do campo: o AppKit a lê como `AXInvalid`, que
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
fechado mostra antes de uma escolha, e desenha a palavra localizada do SDK quando não tem nenhum.
Um `FileUpload` recebe `title:` e `hint:` como nós. Um `Select` recebe `title:`, `semanticLabel:` e `titleHidden:` como os campos.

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

O `TimePicker` recebe `title:`, desenhado acima do seletor como o título de um campo, e `semanticLabel:`, que nunca é
desenhado. O `DateTimePicker` recebe `dateTitle:` e `timeTitle:`, desenhados acima de cada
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
coluna e limita as teclas Home e End. Se for omitido, vale o dia da cultura.

### Num telefone, o calendário de um seletor de data sobe numa sheet

*Desde **0.2.0-preview.75***  <!-- eq:since 0.2.0-preview.75 symbol="SheetOpener" src="src/eQuantic.UI.Components" -->

Numa janela mais estreita que 600 dp, a de um telefone, um `DatePicker` abre o calendário num `BottomSheet` que sobe da
borda inferior, onde o polegar alcança. De uma janela média para cima ele abre no painel ancorado sob o campo.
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
anuncia o estado **na língua do usuário**, e o SDK não carrega strings "Marcado"/"Ativado"
próprias.

### Um slider diz o valor que tem

*Desde **0.2.0-preview.55***  <!-- eq:since 0.2.0-preview.55 symbol="record struct AdjustableValue" src="src/eQuantic.UI.Primitives" -->

Um `Slider` declara o VALOR, não só o nome: `aria-valuenow`, `aria-valuemin` e `aria-valuemax` na
web, e o valor do nó semântico no Photon, para o VoiceOver e o TalkBack anunciarem a mesma string. O
ARIA exige que `role="slider"` traga `aria-valuenow`. Quando o número não é o que uma pessoa diria,
`valueText` diz em palavras, e um leitor de tela anuncia essas palavras EM VEZ do número:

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

Um título que não diz nada não é título em nenhum alvo: um vazio, um só de espaços ou um feito apenas de controles, como
um seletor de conta. Ponha um título assim em um `Group` com um `Label`, e o rótulo é o título, com os controles ainda
como paradas depois dele. Um texto com um link dentro nomeia o título com todas as suas palavras, e o link continua uma
parada depois dele.
*Desde 0.3.0-preview.3*.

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

#### Um título que nomeia só o seu contêiner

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
nenhum não é lido por ninguém. No Photon a sua parada é uma imagem nos limites da parte. Não envolva nenhum
controle com ela: um controle dentro ainda receberia um toque e um Tab sem que nenhum
leitor pudesse dizer a alguém que ele está ali. Dentro de um `MergeSemantics`, a parte é uma das palavras que o merge
junta.

#### Entre as palavras que nomeiam

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="? a part its author named gives that name among the words that name, a rule rather than a symbol" -->

Um controle sem `Label` próprio é nomeado pelo que contém, e um `LabelPart` e um `DescriptionPart` nomeiam e descrevem
pelas palavras que contêm. Entre essas palavras, uma parte que o seu autor nomeou dá esse nome e nada do que contém, na
web e no Photon da mesma forma, como um navegador toma o `aria-label` de um filho ou o `alt` de uma imagem: um
`Semantics` com rótulo, e um `Icon`, uma `Image`, um `Vector` ou um `Drawing` com um. Um botão que contém
`Icon(Icons.Close, label: "Close")` é "Close", e um diálogo cujo `LabelPart` contém `Semantics(Text("x"), "Rename")` é
"Rename". O que um leitor ignora, dentro de um `ExcludeSemantics`, não dá nada.

### Uma navegação diz ONDE VOCÊ ESTÁ

*Desde **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="class DestinationSemanticsTests" src="tests/eQuantic.UI.Web.Tests" -->

Desenhado como uma pílula e um tom de cor, o destino ativo não é absolutamente nada para um leitor
de tela: uma barra anunciaria os três destinos dela de forma idêntica, "Atividade, botão", "Busca,
botão", "Perfil, botão". É a única informação de estado que uma navegação existe para carregar, e
nenhuma das outras três grafias do vocabulário consegue dizê-la: um destino não é PRESSIONADO (ele não
alterna), não é MARCADO (não se está escolhendo nada) e não é SELECIONADO (uma aba troca um painel;
um destino muda ONDE você está).

Então o vocabulário tem o `PressableRole.Destination`, e o `Link.Current` ao lado dele para o idioma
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
que o [trilho de localização](Localization-pt-BR) preenche por cultura. O conjunto não tem
anúncios de alternância ("Marcado", "Ativado"): o estado de um check é `aria-checked`, e a plataforma
anuncia o estado na língua do usuário, o que nenhum resx nosso alcançaria.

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

Escopo: a ação "mostrar menu" de um leitor de tela ainda não é oferecida.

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

### Segurar o ponteiro num arrasto

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="public bool HoldsPointer" src="src/eQuantic.UI.Primitives" -->

Cada `PointerEvent` também traz o seu `Delta`, o `delta` do Flutter: quanto o ponteiro andou desde o evento anterior,
em dp. Ele é zero numa descida, numa subida, num cancelamento e numa rolagem.

Uma vista que orbita, ou um valor arrastado para o lado, deve continuar quando o cursor chegaria à borda da tela. Com
`holdsPointer: true`, uma pressão do mouse no listener segura o ponteiro assim que passa de `Touch.PressCancelSlop`,
até a pressão terminar. Enquanto o ponteiro está seguro:

- o cursor some;
- os movimentos continuam vindo além da borda;
- cada `Position` é onde o ponteiro estaria se a tela não tivesse borda.

Quando a trava termina, o cursor reaparece onde ela começou. Um clique nunca é segurado, nem um dedo ou uma caneta.

```csharp
Listener(
    viewport,
    onPointerDown: _ => _orbitAtDown = _orbit,
    onPointerMove: e => SetState(() => _orbit += e.Delta.X * 0.4f),
    onPointerCancel: _ => SetState(() => _orbit = _orbitAtDown),
    behavior: HitTestBehavior.Opaque,
    holdsPointer: true)
```

Escape encerra a trava como um cancelamento. Cada listener que seguia a pressão ouve `onPointerCancel` e nada mais
dela, então uma órbita volta para onde estava, como no Blender. O sistema tirando o ponteiro (a janela perdendo-o)
encerra a trava do mesmo jeito.

Cada alvo segura o ponteiro do seu jeito:

- o navegador, pelo seu bloqueio do ponteiro (pointer lock);
- o Windows, estacionando o cursor escondido no centro da janela e trazendo-o de volta a cada movimento;
- o macOS, desligando o cursor do mouse.

Um navegador que recusa o bloqueio deixa o arrasto sem trava, com os seus deltas: um frame sem permissão para pedi-lo,
ou um pedido logo depois de a pessoa sair de um. Um celular também o deixa sem trava.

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
dentro de um detector ainda o pressiona. Uma tela sem detector não é afetada por nada disso.

No Photon a arena é a do Flutter inteira: a rolagem de uma área de rolagem espera, então um toque longo que aceitou
impede a lista de se mover. No navegador a rolagem é do navegador: ele rola pela sua própria folga e cancela o
ponteiro, que todos os membros então perdem. Um reconhecedor só tira o ponteiro dela aceitando antes que ela role,
como um toque longo sempre consegue, já que o dedo está parado. Depois que um reconhecedor venceu, a página não rola,
não seleciona texto nem abre o seu menu sob o arraste, e uma pressão que perdeu não pressiona nada.

Escopo: um ponteiro de cada vez. Uma arena não fica aberta depois da soltura, então ainda não há toque duplo. Um
campo de texto, um editor de código e uma planilha ficam com a pressão na hora e não são membros.

A tela `/gestures` do dashboard mostra isso: cartões numa lista com rolagem, que um toque longo levanta e um arraste
leva para o lado.

### Um link também participa

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="? the tap of a link became a press of the arena, which is a behaviour and has no name" -->

O toque num `Link`, e num trecho de texto que é um link, disputa a arena como a pressão de um botão. Um toque num link
dentro de um detector continua a segui-lo, e um gesto que vence não segue nada, onde quer que o ponteiro solte. Um
controle dentro do link fica com o seu próprio toque, e um desabilitado não deixa o toque chegar ao link.

## Foco: um componente segura o teclado

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class FocusNode" src="src/eQuantic.UI.Primitives" -->

O foco do teclado é um objeto que o componente segura, com os nomes do Flutter. Um `FocusNode` vive num campo, como
um controller, e sobrevive a toda reconstrução. Entregue a um `Focus` em volta de qualquer filho, ele representa o foco
desse filho na web e no Photon:

- `RequestFocus()` dá o teclado à primeira parada do filho, e `Unfocus()` o tira.
- `NextFocus()` e `PreviousFocus()` o movem para a parada que Tab e Shift+Tab alcançariam a partir de onde ele está.
- `HasFocus` é verdadeiro enquanto qualquer parada sob o `Focus` tem o teclado, e `HasPrimaryFocus` enquanto uma
  parada do próprio nó o tem (as paradas que nenhum `Focus` interno possui).
- `Changed` é disparado sempre que uma das duas respostas muda, e o `onFocusChange` do `Focus` é chamado com
  `HasFocus`, do mais externo para dentro, seja o que for que moveu o teclado: Tab, um toque, um pedido, o navegador,
  ou o controle saindo da árvore.

```csharp
public sealed class FileSearch : StatefulComponent
{
    private readonly FocusNode _query = new();
    private readonly FocusNode _firstResult = new();
    private readonly FocusScopeNode _results = new();
    private string _text = "";
    private string _status = "";

    public override VisualNode Build(ComponentContext context) =>
        Column(gap: Space.S3, children:
        [
            Focus(focusNode: _query, child: TextInput(_text, value => SetState(() => _text = value), title: "Search")),
            Button("Show results", onPressed: () => _firstResult.RequestFocus()),
            FocusScope(node: _results, traversalEdgeBehavior: TraversalEdgeBehavior.ParentScope,
                child: Column(children:
                [
                    Focus(focusNode: _firstResult,
                        onFocusChange: hasFocus => SetState(() => _status = hasFocus ? "README.md" : ""),
                        child: Button("README.md", Variant.Ghost)),
                    Button("LICENSE", Variant.Ghost),
                ])),
            Text(_status),
        ]);
}
```
- **Um pedido espera a escrita.** `RequestFocus()` vale depois da próxima escrita da árvore, então um controle que a
  mesma mudança de estado remove já saiu antes de o teclado se mover: um campo de renomear fechado por Enter, e a
  lista retoma o teclado. De dois pedidos antes de uma escrita vale o último, e um pedido feito antes que algum
  `Focus` tenha mostrado o nó é atendido quando um o mostrar pela primeira vez. Um pedido não rola nada, como o do
  Flutter: a parada recebe o teclado onde está, e um campo de texto traz o cursor à vista; o Tab, `NextFocus()` e
  `PreviousFocus()` trazem à vista a parada que alcançam. `Unfocus()` antes da escrita cancela o pedido do próprio nó.
- **Os ajustes.** `Focus(canRequestFocus: false)` deixa o filho fora do Tab e de todo pedido. `Focus(skipTraversal:
  true)` o deixa fora só do Tab: `RequestFocus()` ainda o alcança. `autofocus: true` pede o teclado uma vez, quando a
  posição é construída pela primeira vez, e não quando o escopo dela já tem o teclado. De várias construídas juntas, a
  primeira na ordem da árvore fica com ele. Um ajuste com valor é escrito no nó a cada construção; deixado nulo, vale
  o valor do próprio nó.
- **Um `Focus` em volta de nenhum controle** faz do filho uma parada própria, que o Tab alcança e à qual um atalho
  `FocusScoped` dentro dele responde: um painel que atende Delete. Um `Focus` em volta de vários controles é um grupo,
  e o pedido dele cai no primeiro controle. Um controle desabilitado continua contando como controle: um `Focus` em
  volta de um campo desabilitado não é parada, e o Tab passa pelos dois. Um nó que não pode receber o teclado não faz
  parada, e um clique não o foca.

### O foco de um campo é um nó

*Desde **0.3.0-preview.4***  <!-- eq:since 0.3.0-preview.4 symbol="FocusNode FocusNode { get; }" src="src/eQuantic.UI.Primitives" -->

Aquilo em que uma pessoa digita também recebe o seu foco de um `FocusNode`. `TextInput`, `FormInput`, `NumberInput`,
`MoneyInput`, `DatePicker`, `DateTimePicker` e `SearchField` recebem `focusNode:` e `autofocus:`, um `TextEntry` recebe o
seu do `Focus` em volta dele, e um editor de código e uma planilha guardam um
([Editor de código](CodeEditor-pt-BR#o-foco-do-editor-é-um-nó), [Spreadsheet](ListsAndData-pt-BR#spreadsheet-a-grade-editável)).
Um `Focus` em volta de um campo ouve quando ele toma o teclado e quando o deixa:

```csharp
public sealed class SignIn : StatefulComponent
{
    private readonly FocusNode _email = new();
    private string _address = "";
    private string _problem = "";

    public override VisualNode Build(ComponentContext context) =>
        Column(gap: Space.S3, children:
        [
            Focus(onFocusChange: hasFocus => { if (!hasFocus) Check(); },
                child: TextInput(_address, value => SetState(() => _address = value), "Email", focusNode: _email, autofocus: true)),
            Text(_problem),
            Button("Sign in", onPressed: Submit),
        ]);

    private void Submit()
    {
        Check();
        if (_problem != "") _email.RequestFocus();
    }

    private void Check() => SetState(() => _problem = _address.Contains('@') ? "" : "An email address has an @ in it.");
}
```

- **Um autofocus nunca interrompe quem digita.** Um controle que aparece com `autofocus: true` toma o teclado de um botão, e
  o deixa com um campo, um editor de código ou uma planilha do seu escopo que o tenha. Um app que mostra um campo enquanto
  a pessoa digita em outro, e quer o teclado ali, chama o `RequestFocus()` do campo.
- **O cursor.** O Tab num campo de uma linha seleciona o texto dele, e um campo que recebe o teclado pela primeira vez por um
  pedido ou um autofocus tem o cursor no fim do texto. Um campo que seleciona ao focar seleciona nos dois casos.
- **Um campo desabilitado** não pode receber o teclado, nem um que esteja dentro de `Focus(canRequestFocus: false)`.
- **Enquanto outra janela tem o teclado** nenhum nó tem o foco: `HasFocus` é falso e o `onFocusChange` ouve isso, e o nó volta a
  tê-lo quando a janela volta. Um app de telefone o mantém, como o do Flutter.

### Um percurso, e suas bordas

Tab, Shift+Tab, `NextFocus()` e `PreviousFocus()` movem o teclado por uma regra, escrita uma vez e executada pelos dois
alvos: as paradas do `FocusScope` mais interno em volta da que tem o foco, na ordem do alvo (a ordem de pintura do
Photon, a ordem do documento na web). Depois da última parada de um escopo, ou antes da primeira, o
`TraversalEdgeBehavior` dele decide:

- `ClosedLoop`, o padrão de um `FocusScope`, dá a volta dentro do escopo.
- `ParentScope` continua no escopo que o envolve, a partir do lugar do escopo: Tab no último resultado alcança o que
  vem depois dos resultados.
- `Stop` deixa o teclado onde está.

Um `FocusScopeNode` guarda o `TraversalEdgeBehavior` do escopo e o seu `FocusedChild`; `RequestFocus()` nele foca esse
filho, ou a primeira parada do escopo. Um escopo sem nó recebe um, guardado no seu lugar. Uma camada modal aberta
(`Dialog`, `Drawer`, `BottomSheet`) é um escopo de laço fechado do mesmo percurso, e é assim que o teclado fica dentro
dela.

A borda da raiz é de cada alvo:

- **No Photon** o percurso dá a volta: Tab no último controle da janela alcança o primeiro.
- **Na web** ele sai da página: depois do último controle, o Tab do próprio navegador leva o teclado para fora da
  página, como em qualquer página. Um Tab que o controle focado consome, a indentação de um editor de código, não move
  nada.
- **Na web o primeiro Tab é o do navegador.** Sem nada focado e sem diálogo aberto, o Tab parte de onde a pessoa
  está (um clique no texto da página, um link para uma seção, a volta da barra do navegador), na ordem da página,
  pulando os controles que o percurso pula. Dali em diante o percurso conduz, como em todo lugar.
- **Conteúdo que o SDK não possui** continua alcançável na web, na ordem do Tab do próprio navegador: o `input` ou o
  link cru de um `HtmlElement`, um `iframe`, cujo documento o Tab do navegador percorre antes de voltar, e um `select`
  nativo.

### Mover por direção

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="bool FocusInDirection" src="src/eQuantic.UI.Primitives" -->

`FocusInDirection(TraversalDirection)` leva o teclado à parada mais próxima acima, à direita, abaixo ou à esquerda da
que o tem, entre as paradas do seu escopo, depois da próxima escrita, como `NextFocus()` faz. A decisão é do único
gerenciador nos dois alvos, tomada a partir de onde cada parada é desenhada, como a política direcional do Flutter a
toma:

- uma parada conta quando o seu centro fica além da borda da parada focada nesse sentido;
- as paradas na coluna da focada (para cima ou para baixo) ou na sua linha (para a esquerda ou para a direita) vencem,
  a mais próxima primeiro;
- sem nenhuma ali, vence a parada cuja borda mais próxima está mais perto no eixo transversal ao movimento.

Para baixo a partir do 7 de um teclado numérico chega ao 0 largo embaixo dele, coisa que a ordem do Tab nunca faria.
Para cima logo depois de para baixo refaz o mesmo caminho, até a tecla que o movimento para baixo deixou, enquanto o
teclado fica onde ele o pôs: um clique ou um Tab no meio recomeça o histórico. Sem nada focado, a primeira parada nesse
sentido recebe o teclado, a mais alta indo para baixo.

Nada associa as setas por padrão. Em todo alvo elas já pertencem a quem tem o teclado (as linhas de uma lista, um
slider, o cursor de um campo), e na web à rolagem da página. Um componente as associa onde o seu layout tem duas
dimensões:

```csharp
public sealed class Keypad : StatefulComponent
{
    private static readonly string[] Names = ["1", "2", "3", "4", "5", "6", "7", "8", "9", "0"];
    private readonly FocusNode[] _keys = [.. Names.Select(_ => new FocusNode())];
    private string _typed = "";

    public override VisualNode Build(ComponentContext context)
    {
        VisualNode keypad = Column(gap: Space.S2, children:
        [
            Row(gap: Space.S2, children: [KeyCap(0), KeyCap(1), KeyCap(2)]),
            Row(gap: Space.S2, children: [KeyCap(3), KeyCap(4), KeyCap(5)]),
            Row(gap: Space.S2, children: [KeyCap(6), KeyCap(7), KeyCap(8)]),
            KeyCap(9),
        ]);
        keypad = Shortcut(keypad, KeyChord.ArrowUp, () => Move(TraversalDirection.Up), focusScoped: true);
        keypad = Shortcut(keypad, KeyChord.ArrowRight, () => Move(TraversalDirection.Right), focusScoped: true);
        keypad = Shortcut(keypad, KeyChord.ArrowDown, () => Move(TraversalDirection.Down), focusScoped: true);
        keypad = Shortcut(keypad, KeyChord.ArrowLeft, () => Move(TraversalDirection.Left), focusScoped: true);
        return Column(gap: Space.S3, children:
        [
            FocusScope(keypad, traversalEdgeBehavior: TraversalEdgeBehavior.ParentScope),
            Text(_typed),
        ]);
    }

    private VisualNode KeyCap(int key) =>
        Focus(focusNode: _keys[key],
            child: Button(Names[key], Variant.Secondary, onPressed: () => SetState(() => _typed += Names[key])));

    private void Move(TraversalDirection direction)
    {
        foreach (var key in _keys)
        {
            if (!key.HasPrimaryFocus) continue;
            key.FocusInDirection(direction);
            return;
        }
    }
}
```

O escopo do teclado numérico declara `ParentScope` para o Tab, então o Tab segue adiante depois da última tecla. O padrão
de um `FocusScope` dá a volta com o Tab dentro dele, como um diálogo quer, e prenderia o teclado ali.

Quando nenhuma parada do escopo fica nesse sentido, o seu `DirectionalTraversalEdgeBehavior` decide:

- `Stop`, o padrão, como o do Flutter, deixa o teclado onde está, e `FocusInDirection` responde false.
- `ClosedLoop` chega à parada mais distante no sentido oposto.
- `ParentScope` segue entre as paradas do escopo em volta, sendo a página o escopo em volta de um escopo mais externo.

`FocusScope(directionalTraversalEdgeBehavior: …)` o define, como `traversalEdgeBehavior` define o do Tab. Uma camada
modal mantém o movimento dentro dela. A tela `/focus` do dashboard tem um teclado numérico cujas setas movem o teclado
por direção.
