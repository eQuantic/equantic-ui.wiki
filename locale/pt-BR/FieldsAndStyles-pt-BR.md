# Campos e estilos

> 🌐 Esta página em: [English](FieldsAndStyles) · **Português** · [Español](FieldsAndStyles-es) · [Français](FieldsAndStyles-fr) · [Deutsch](FieldsAndStyles-de)

Um campo para cada tipo de valor que um formulário pede, e como um componente recebe um estilo do
próprio app e um builder para as partes que repete. O catálogo de componentes está em
[Componentes](Components-pt-BR).

## Valores tipados: um campo para cada tipo de valor

Um valor que tem um tipo nunca é digitado numa caixa de texto livre. O campo diz o que recebe, e cada
alvo dá à pessoa o teclado, o preenchimento automático e a leitura que esse tipo pede.

### Um campo de texto recebe cada ajuste como argumento

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="bool selectOnFocus = false" src="src/eQuantic.UI.Primitives" -->

`TextEntry`, `TextInput`, `NumberInput` e `MoneyInput` recebem cada ajuste como argumento, como os seus
construtores, então um campo é uma chamada e nunca um initializer:

```csharp
TextEntry(name, Rename, label: "Name", onSubmit: Commit, autofocus: true, selectOnFocus: true)
TextInput(email, SetEmail, "Email", disabled: saving, onFocusChanged: Check)
NumberInput(quantity, SetQuantity, "Quantity", disabled: saving)
```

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
aceitam um valor negativo, então um campo que nunca é negativo diz `min: 0`.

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

### Um estado muda a forma e o tamanho de uma caixa

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="public CornerRadii? CornerRadius { get; init; }" src="src/eQuantic.UI.Primitives/Nodes/StyleDiff.cs" -->

Um `StyleDiff` declara os cantos da caixa (`CornerRadius`) e o `Width` e o `Height` da própria caixa, de modo que um
botão pode mudar de forma enquanto pressionado e o pino de um interruptor pode crescer, feitos de caixas, sem código de
animação:

```csharp
var primary = context.Theme.Colors(Variant.Primary);
var handle = Box(new BoxStyle
{
    Width = 16,
    Height = 16,
    CornerRadius = new CornerRadii(Radius.Full),
    Background = primary.Base,
    Transition = TransitionSpec.Of(StyleChannels.Size, Motion.Press),
    Pressed = new StyleDiff { Width = 28, Height = 28 },
});

Pressable(Box(new BoxStyle { Width = 52, Height = 32, Padding = EdgeInsets.Symmetric(8, 0) },
    Row(cross: CrossAlign.Center, height: SizeValue.Fill, children: [handle])),
    onPressed: Toggle, label: "Sync")

Pressable(Box(new BoxStyle
{
    Height = 40,
    Padding = EdgeInsets.Symmetric(Space.S5, 0),
    CornerRadius = new CornerRadii(Radius.Full),
    Background = primary.Base,
    Foreground = primary.OnBase,
    Transition = TransitionSpec.Of(StyleChannels.Size, Motion.Press),
    Pressed = new StyleDiff { CornerRadius = new CornerRadii(8) },
}, Text("Save")), onPressed: Save)
```

- **O tamanho é o retângulo da caixa, em torno do centro.** O que a caixa contém é disposto no novo retângulo, e nada em
  volta se move: o pai a posiciona com o tamanho de repouso. Um `Transform` no mesmo diff se aplica ao novo retângulo,
  então um pino que se alarga a partir da borda em que repousa é
  `new StyleDiff { Width = 34, Transform = Transform2D.Translate(3.5f, 0) }` numa caixa de 27 de largura.
- **A caixa declara os dois lados.** O `Width` ou o `Height` de um estado pede uma caixa cujos `Width` e `Height`
  próprios sejam números, qualquer que seja o lado que o estado muda. Qualquer outra caixa falha onde é desenhada, com
  uma `InvalidOperationException` que nomeia o membro. Um visual `Collapsed` e o `ScrolledStyle` de um cabeçalho fixo não
  aceitam tamanho.
- **Os dois deslizam com a transição da caixa**, quando ela nomeia `StyleChannels.Size`, que o `All` inclui. Uma caixa
  cuja transição não o nomeia muda de uma vez, assim como toda caixa para quem pediu menos movimento. Onde um estado
  nomeia cantos e a caixa declara largura ou altura, um canto desliza como é desenhado, limitado primeiro à metade do
  lado menor da caixa. Qualquer outra caixa desliza os raios como foram escritos, então a mudança a partir de um canto
  totalmente redondo aparece perto do fim.
- **O visual de uma parte também os declara.** `PartDiff` tem `CornerRadius`, `Shape` (um degrau da escala de formas do
  tema, com os cantos prevalecendo sobre ele), `Width` e `Height`, e `PartStyle` tem `Width` e `Height`, o tamanho que um
  estado substitui. Um visual mais próximo que nomeia um `Shape` e nenhum canto descarta os cantos abaixo dele. Os botões
  do `MaterialTheme` usam o degrau pequeno do tema enquanto pressionados:

```csharp
theme.With(button: new ButtonTheme
{
    Container = new() { All = new() { Pressed = new() { Shape = ShapeScale.Small } } },
})
```

### O ícone de um botão tem um visual próprio

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="public VariantStyles? Icon" src="src/eQuantic.UI.Primitives/Theme/ButtonTheme.cs" -->

`ButtonTheme.Icon` é um visual por variante para o que vem antes do rótulo do botão, o nó inicial ou o spinner de
carregamento: sua tinta, o tamanho do ícone, e o que o hover, o foco, o pressionado e a condição desabilitada do botão
mudam nele. O ícone segue os estados do BOTÃO, separado do rótulo:

```csharp
var brand = ThemeColor.Of(ColorRole.Base, Variant.Primary);

Button("Save", Variant.Ghost, leading: Icon(Icons.Check), onPressed: Save, style: new ButtonTheme
{
    Icon = new() { Ghost = new() { Hover = new() { Foreground = brand }, Pressed = new() { Foreground = brand } } },
})
```

Um tema o declara para todos os botões (`theme.With(button: …)`), e o `style` da instância prevalece sobre o do tema.
Onde o visual não declara nada, o que vem antes do rótulo é desenhado na tinta do contêiner. O `MaterialTheme` declara ali
o ícone desabilitado, on-surface a 0.38 ao lado de um rótulo em on-surface-variant a 0.38. Um ícone que você põe dentro
do conteúdo do rótulo segue o contêiner.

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
  responde `Text(labels[i])` desenha como a aba desenha sem ele. O texto da parte continua sendo o seu nome acessível,
  então um item só de ícone se nomeia com o `label` do ícone. `AppBar`, `Pagination` e `PageIndicator` não
  repetem nada seu e não recebem builder.
- **Três fábricas.** `Breadcrumb`, `Pagination` e `PageIndicator` têm cada um a fábrica `UI` que espelha o seu
  construtor. Num arquivo que importa a superfície declarativa elas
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
`AppBar("Inbox")` compila, e `AppBar(Text("Inbox"))` diz o mesmo. A barra mantém o seu chrome e entrega ao
título a cor, o tipo e a linha única, e a tudo o que desenha a sua tinta e o tamanho do ícone, então um nó que você
passa se desenha como uma string se desenha. As ações são quaisquer nós e a barra não limita nada: a orientação do
Material de três, depois um menu de transbordo, fica no comentário de documentação como orientação, e o construtor
aceita uma quarta.

O título continua sendo o título de nível 1 da tela, seja o que for que contenha, a não ser que a barra
[diga outro nível](Components-pt-BR#um-título-nomeia-a-tela): a barra o envolve em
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
