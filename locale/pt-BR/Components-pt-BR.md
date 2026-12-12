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
larga); passando disso a resposta é um `Drawer` nas duas. O título, o slot `leading` e as ações da barra, e o ícone de um destino, são nós, não strings nem glifos do catálogo ([A navegação recebe o seu próprio conteúdo](FieldsAndStyles-pt-BR#a-navegação-recebe-o-seu-próprio-conteúdo)).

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

## Veja também

- [Interação e acessibilidade](Interaction-pt-BR)
- [Campos e estilos](FieldsAndStyles-pt-BR)
- [Listas e dados](ListsAndData-pt-BR)
- [Layout, links e overlays](LayoutLinksAndOverlays-pt-BR)
- [Componentes write-once](WriteOnceComponents-pt-BR): a arquitetura compartilhada sobre a qual estes componentes andam
- [Design System](DesignSystem-pt-BR): tokens, densidade, tematização, o motor de estilo atômico
- [Editor de código](CodeEditor-pt-BR): o modelo do editor, o `CodeBlock` e o `CodeEditor`
- [Integração com o servidor](ServerIntegration-pt-BR): SSR, SEO e configuração do servidor
