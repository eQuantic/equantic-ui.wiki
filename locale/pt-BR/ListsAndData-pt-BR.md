# Listas e dados

> 🌐 Esta página em: [English](ListsAndData) · **Português** · [Español](ListsAndData-es) · [Français](ListsAndData-fr) · [Deutsch](ListsAndData-de)

Os componentes que guardam muitos itens: uma lista que recicla as linhas, uma view de rolagem de
listas, uma árvore, a planilha editável, listas que um ponteiro põe em ordem, blocos que caem onde
são soltos e uma tabela cujas colunas uma pessoa ordena e dimensiona. O catálogo de componentes está
em [Componentes](Components-pt-BR).

## ListView: a lista com reciclagem

Uma lista que só CONSTRÓI as linhas que você consegue ver: dê a ela uma contagem, uma extensão fixa por
item e um construtor por índice, e ela materializa a janela visível mais uma margem de sobrevarredura. O
resto da lista são dois espaçadores, então o layout (e a barra de rolagem) veem a altura de conteúdo
verdadeira enquanto dez mil linhas custam o que uma tela cheia custa. Write-once: o mesmo C# roda no
Photon e no web.

```csharp
ListView(count: 10_000, itemExtent: 44, itemBuilder: i => RowFor(i),
    width: SizeValue.Fill,
    height: SizeValue.Fill)   // a lista é uma JANELA, dê uma a ela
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
- Um `ScrollView` cujo conteúdo não tem nada que receba o teclado, uma página de texto, é ele mesmo uma parada
  de Tab, para que uma pessoa sem ponteiro possa rolá-lo: as setas do seu eixo movem uma linha, Page Up, Page
  Down e a barra de espaço uma página (Shift volta), e Home e End vão até as pontas. Um que contém um controle é
  alcançado pelo controle e não tem parada própria. A parada é decidida pela árvore, antes do layout, como o web
  precisa decidir ao escrever a página, então uma view cujo conteúdo cabe também é uma parada, igual nos dois
  alvos. *Desde 0.3.0-preview.2*.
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
- `SliverContext(Theme)` é entregue junto das constraints a todo `Layout` e `Build`, o mesmo para todo sliver da área: o tema em que a área constrói, do qual a extensão de um sliver pode depender, como a altura da toolbar de uma barra é a do tema. Um sliver que guarda outro chama os dele com o contexto que recebeu, e um que guarda vários entrega a cada um o seu próprio contexto ([abaixo](#um-sliver-seu-que-guarda-vários)).
- `SliverGeometry(ScrollExtent, PaintExtent, FirstBuilt, LastBuilt, MaxScrollObstructionExtent, Inner)` é o que o sliver responde. `MaxScrollObstructionExtent` é quanto do início da viewport o sliver mantém coberto por mais que a área role (um cabeçalho fixado responde o seu `minExtent`), e a área o soma ao `Overlap` dos slivers seguintes. `Inner` são as geometrias dos slivers que um grupo posicionou. Os três últimos têm valor padrão, então um sliver que não tem nenhum deles não diz nada.

A área só constrói de novo quando a faixa construída de um sliver se move, a de um dentro de um grupo inclusive.

`ListView` é um `CustomScrollView` de um só `SliverList`.

A diferença do Flutter: o protocolo roda na passagem de build da área de rolagem, a partir do deslocamento e da viewport que o frame realizado informa, não no layout. Uma lista cujos itens se medem sozinhos não é suportada. Uma caixa que se mede sozinha, uma por vez entre as listas, é um [`SliverToBoxAdapter`](#slivertoboxadapter-uma-caixa-da-altura-do-seu-conteúdo).

### A largura que um sliver recebe

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="eQuantic.UI.Components.SliverConstraints.CrossAxisExtent.get -> float" src="src/eQuantic.UI.Components" -->

`SliverConstraints` traz `CrossAxisExtent` como último membro: a largura, através do eixo de rolagem, em que a área dispõe o conteúdo, que é o espaço dentro do rolador, sem a barra de rolagem que ocupa espaço. Um sliver que guarda outros repassa a sua, `constraints.CrossAxisExtent`.

## SliverGrid: uma grade que constrói só as linhas à vista

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class SliverGrid" src="src/eQuantic.UI.Components" -->

`SliverGrid(count, gridDelegate, itemBuilder)` é uma grade de `count` ladrilhos de um só tamanho num `CustomScrollView`, ao lado de outros slivers. Ela constrói só as linhas à vista e no cache em volta delas, então dez mil ladrilhos custam as linhas que uma pessoa consegue ver, onde um `Grid` guarda um nó para cada ladrilho que recebe. O delegate diz quantas colunas há e qual o tamanho de um ladrilho. O builder cria o ladrilho de um índice e só é chamado para os índices das linhas que estão sendo construídas. Escreve-se com `new`, como os outros slivers.

```csharp
// A list, then a grid of photos: each builds only what is in view.
CustomScrollView(
    slivers:
    [
        new SliverList(count: recent.Count, itemBuilder: i => RecentRow(recent[i]), itemExtent: 56),
        new SliverGrid(photos.Count,
            new SliverGridDelegateWithMaxCrossAxisExtent(maxCrossAxisExtent: 200, mainAxisSpacing: 8,
                crossAxisSpacing: 8, childAspectRatio: 4f / 3),
            i => PhotoTile(photos[i])),
    ],
    width: SizeValue.Fill,
    height: SizeValue.Fill)
```

Dois delegates, com os nomes que os do Flutter têm, respondem as colunas:

| Delegate | Colunas |
|---|---|
| `SliverGridDelegateWithFixedCrossAxisCount(crossAxisCount, …)` | essa quantidade, dividindo a largura |
| `SliverGridDelegateWithMaxCrossAxisExtent(maxCrossAxisExtent, …)` | o mínimo que mantém todo ladrilho não mais largo que o máximo, e ao menos uma |

```csharp
// Three columns sharing the width, square tiles, 8 points between them.
new SliverGrid(icons.Count,
    new SliverGridDelegateWithFixedCrossAxisCount(crossAxisCount: 3, mainAxisSpacing: 8, crossAxisSpacing: 8),
    i => IconTile(icons[i]))
```

Os dois recebem, depois do primeiro argumento, `mainAxisSpacing` e `crossAxisSpacing` (os pontos entre duas linhas e entre duas colunas, 0 por padrão), `childAspectRatio` (a largura de um ladrilho sobre a sua altura, 1 por padrão) e `mainAxisExtent` (a altura de um ladrilho, que vale mais que a proporção quando dada, `null` por padrão). Uma contagem abaixo de um, um espaçamento negativo ou não finito, uma proporção igual ou menor que zero, uma extensão negativa e um máximo igual ou menor que zero lançam exceção onde são escritos, e um `count` negativo também.

**O ladrilho.** As colunas dividem o que os espaçamentos deixam da largura. Com `n` colunas, `W` pontos de largura e `s` pontos entre duas colunas, um ladrilho tem `(W − (n − 1)s) / n` de largura, e a altura de `mainAxisExtent`, ou a da sua largura sobre `childAspectRatio`. O delegate de extensão máxima usa `n = max(1, ceil((W + s) / (M + s)))`, com `M` o máximo, o mínimo de colunas cujo ladrilho não é mais largo que `M`: em 630 pontos, com máximo de 200 e 10 pontos entre duas colunas, ele desenha quatro colunas de 150. Cada ladrilho tem exatamente esse tamanho, o que quer que o builder devolva.

**A janela.** Uma janela é feita de linhas inteiras, do primeiro ladrilho da primeira linha ao alcance ao último da última, então uma rolagem nunca move um ladrilho para outra coluna. A extensão de rolagem da grade é a de todas as linhas, então a barra mede a grade inteira, e a área só constrói de novo quando as linhas que constrói mudam.

**A largura.** Contar colunas exige a largura em que a área as dispõe, `SliverConstraints.CrossAxisExtent`. A área informa o tamanho da sua viewport quando ele é conhecido, e até então a extensão é a `Width` fixa da área, ou então 800 pontos: a primeira janela é construída contra isso, inclusive numa página servida antes de o navegador medir qualquer coisa, e o cliente corrige a contagem no primeiro frame.

**Um delegate seu.** Derive de `SliverGridDelegate` e responda um `SliverGridLayout` a partir das constraints e do contexto. Ele é consultado a cada layout da grade, e roda em todo alvo como os dois acima. Um layout sem nenhuma coluna, ou com um passo menor que o ladrilho, é recusado com o que o delegate respondeu, então conte ao menos uma coluna por mais estreita que seja a área:

```csharp
// A delegate of its own: two columns on a narrow view, four on a wide one.
public sealed class ByBreakpoint : SliverGridDelegate
{
    public override SliverGridLayout GetLayout(SliverConstraints constraints, SliverContext context)
    {
        var columns = constraints.CrossAxisExtent < 600 ? 2 : 4;
        var tile = Math.Max(0, constraints.CrossAxisExtent - 8 * (columns - 1)) / columns;
        return new SliverGridLayout(columns, MainAxisStride: tile + 8, CrossAxisStride: tile + 8,
            ChildMainAxisExtent: tile, ChildCrossAxisExtent: tile);
    }
}
```

**Da direita para a esquerda.** A web começa uma linha no início da leitura. O Photon desenha toda linha a partir da esquerda, como todo o seu layout faz até a [#197](https://github.com/eQuantic/equantic-ui/issues/197).

As diferenças do Flutter. O delegate de extensão máxima conta `ceil((W + s) / (M + s))` colunas, onde o Flutter 3.50.3 conta `ceil(W / (M + s))` e não limita nada: no último espaçamento abaixo de cada múltiplo de `M + s`, o múltiplo incluído, o Flutter desenha ladrilhos mais largos que o máximo que o nome declara, e no caso de 630 pontos acima desenha três colunas de 203,33. Sem espaçamento as duas contagens são uma só. E, como em todo sliver, a janela é encontrada na passagem de build da área de rolagem, não no layout.

## SliverToBoxAdapter: uma caixa da altura do seu conteúdo

*Desde **0.3.0-preview.4***  <!-- eq:since 0.3.0-preview.4 symbol="class SliverToBoxAdapter" src="src/eQuantic.UI.Components" -->

`SliverToBoxAdapter(child)` põe qualquer caixa entre os slivers de um `CustomScrollView`: um campo de busca, uma nota, uma imagem com a sua legenda. A caixa ocupa a largura toda da área e tem a altura do que contém, e você não declara altura nenhuma. Os slivers depois dela começam onde ela termina, e a acompanham quando ela muda de tamanho: uma imagem que carrega, uma seção que se abre, uma janela que se estreita.

```csharp
// Uma nota entre duas listas. Ninguém diz que altura ela tem.
CustomScrollView(
    slivers:
    [
        new SliverList(count: waypoints.Count, itemBuilder: i => WaypointRow(waypoints[i]), itemExtent: 56),
        new SliverToBoxAdapter(Column(gap: Space.S3, children: [Text(note.Title, TypeRole.Title), Text(note.Body)])),
        new SliverList(count: sightings.Count, itemBuilder: i => SightingRow(sightings[i]), itemExtent: 40),
    ],
    width: SizeValue.Fill,
    height: SizeValue.Fill)
```

**O que está sendo lido fica no lugar.** Quando muda de tamanho uma caixa que está inteira acima do deslocamento da área, o deslocamento muda junto, então a linha no topo da área continua no topo. Quando a caixa está à vista, o deslocamento fica onde está, então o que foi pressionado continua sob o ponteiro. Na web nenhum frame mostra o conteúdo deslocado. O Photon desenha um frame com ele deslocado e o repõe no seguinte.

**Ela continua construída.** A caixa é construída sempre que o seu pai é, onde quer que a rolagem esteja, então o que foi digitado nela está lá na volta. Um `SliverMainAxisGroup` fora da área e do seu cache não constrói nada, nem as suas caixas, e ainda conta a última altura delas. Para muitos itens use um `SliverList`, que constrói só os que estão à vista.

**O primeiro build.** Uma altura é conhecida depois que a caixa passou pelo layout, e até lá conta como 0. Uma página servida antes de o navegador medir qualquer coisa contém a caixa inteira e constrói os slivers depois dela como se ela não estivesse ali, o que dá algumas linhas a mais do que as que aparecem e nunca a menos, e o cliente corrige isso no primeiro frame.

**A sua key.** Onde slivers são inseridos ou removidos antes de uma caixa, dê uma `key` à caixa. A altura e o estado dela seguem a key, e sem key seguem a posição da caixa entre os slivers.

### Um sliver seu que guarda vários

*Desde **0.3.0-preview.4***  <!-- eq:since 0.3.0-preview.4 symbol="eQuantic.UI.Components.SliverContext.At(int index" src="src/eQuantic.UI.Components" -->

Um sliver do próprio app que guarda mais de um entrega a cada um o seu próprio contexto, `context.At(index, sliver)`, no `Layout` e no `Build`. É ali que a área guarda a altura de uma caixa, então duas caixas com o mesmo contexto dividiriam um só número, e a área recusa isso com uma exceção que nomeia a chamada. O `SliverMainAxisGroup` já faz isso.

```csharp
// Um sliver que mostra um dos dois que guarda: cada um no seu lugar, então cada caixa mantém a sua altura.
public sealed class Either(bool first, Sliver one, Sliver other) : Sliver
{
    private Sliver Shown => first ? one : other;
    private int Index => first ? 0 : 1;

    public override SliverGeometry Layout(SliverConstraints constraints, SliverContext context) =>
        Shown.Layout(constraints, context.At(Index, Shown));

    public override VisualNode Build(SliverConstraints constraints, SliverContext context) =>
        Shown.Build(constraints, context.At(Index, Shown));
}
```

As diferenças do Flutter. Quando uma caixa muda de tamanho acima do deslocamento, o adapter do Flutter deixa o que está sendo lido saltar pela diferença, e aqui fica no lugar. Uma largura que a caixa declara vale, onde o Flutter estica a caixa por cima dela. E, como a janela de todo sliver é encontrada na passagem de build da área de rolagem, uma altura chega um build depois do primeiro layout da caixa.

## SliverPersistentHeader, SliverMainAxisGroup e SliverAppBar: cabeçalhos que se fixam e se recolhem

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class SliverAppBar" src="src/eQuantic.UI.Components" -->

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

**`SliverAppBar(title, leading, actions, flexibleSpace, expandedHeight, pinned, style, headingLevel)`** é uma barra de app que se recolhe. Ela ocupa `expandedHeight`, ou a altura da toolbar quando esta é maior, e se recolhe até a toolbar. A toolbar, o espaço `leading` e as ações, fica no topo da área enquanto a barra se recolhe, e sai com o fim da barra quando ela não está fixada. A altura da toolbar, o preenchimento da barra, a elevação dela depois de recolhida e o visual do título vêm do slot de navegação do tema, como os de um `AppBar`, com `style` por cima. Fixada, a barra fica depois de recolhida; não fixada, ela rola para fora.

A barra tem UM título, `title`, e ele é um só cabeçalho em todo estágio do recolhimento, o de nível 1 da tela a não ser que `headingLevel` diga outro. Com um espaço flexível, ele é desenhado no início inferior da barra expandida, com `expandedTitleScale` vezes o seu tamanho, e encolhe para dentro da toolbar conforme a barra se recolhe. Sem um, ele fica na toolbar. A toolbar é um cabeçalho fixado aninhado no da barra, então ela fica no topo por layout e não por um visual: os botões dela estão onde são desenhados, para um ponteiro e para um leitor de tela por igual.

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

O sliver próprio de um app recebe o `SliverContext` da área junto das constraints, e o repassa ao sliver que guarda, ou a [vários](#um-sliver-seu-que-guarda-vários) com um lugar para cada um:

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

O `AppBar` que não é um sliver não recebe mais `Scrolled`: ele acompanha o cabeçalho em que está ([Atualizar de versão](Upgrading-pt-BR#para-030-preview2)).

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
`role: NavigableRole.Tree`, cujas linhas têm `Pressable`s com `Role = PressableRole.TreeItem` e um
`TreePlace` (`Level`, `PositionInSet` e `SizeOfSet`, todos a partir de um, os nomes do próprio .NET), e
`Navigable.OnTextSearch` para a busca por digitação. Uma tecla digitada num campo dentro de um `Navigable` é do
campo, e um `FocusNode` que o componente segura, entregue a um `Focus` em volta do composto, devolve o teclado
a ele com `RequestFocus()` depois que um campo assim fecha (veja [Foco: um componente segura o teclado](Interaction-pt-BR#foco-um-componente-segura-o-teclado)).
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

  Uma planilha que calcula também nomeia `References`, os tons em que as referências de uma fórmula são desenhadas
  durante a edição (um tema que não nomeia nenhum recebe tons derivados das suas séries de dados). Os modos da entrada
  são Enter, Editar e, desde 0.3.0-preview.2, Apontar, em que uma seta ou um toque escreve uma referência; F2 sai dele e
  F4 alterna as âncoras de uma referência. Veja [Formulas](Formulas-pt-BR).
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

*Desde **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="interface ISheetCalculator" src="src/eQuantic.UI.Sheet" -->

Uma célula guarda o que foi digitado (a barra de fórmulas mostra isso) e,
ao lado, o valor que isso significa: um número, um texto, um booleano, uma data ou um erro. O valor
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

### Um calculador seu computa um passo

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="void Recalculate(SheetRecalculation step)" src="src/eQuantic.UI.Sheet" -->

`Evaluate` e `Dependents` são um membro só agora, `Recalculate(step)`. O documento o chama uma vez por passo, e o calculador
entrega cada valor com `step.Hold(cell, value)`: o das células que o passo escreveu ainda sem valor (`step.Written`,
`step.Owed(cell)`) e o de cada célula cujo valor segue uma dessas, cada uma depois das que lê. `step.Now` é o momento do
passo. O que ele substituiu, lado a lado, está em
[Atualização](Upgrading-pt-BR#um-calculador-seu-computa-um-passo-em-recalculate).

### Uma data ou uma hora nas formas que o Excel lê

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class SheetMomentReader" src="src/eQuantic.UI.Sheet" -->

Uma célula, um critério e uma função que recebe um texto leem uma data ou uma hora como o Excel, na ordem da cultura, com os
nomes dos meses dela e as suas palavras para a manhã e a tarde:

| digitado em `en-US` | guarda |
|---|---|
| `1/31/2024`, `2024-01-31`, `31 Jan 2024`, `January 31, 2024` | 31 de janeiro de 2024 |
| `1/31/29`, `1/31/30` | 31 de janeiro de 2029, 31 de janeiro de 1930 |
| `Jan 2024`, `1/2024` | 1º de janeiro de 2024 |
| `1:30 PM`, `13:30` | uma e meia da tarde |
| `25:00`, `0:90` | vinte e cinco horas, uma hora e meia |
| `January 31 2024`, `1:30PM`, `Wednesday, January 31, 2024` | o texto digitado: sem vírgula, sem espaço, com o dia da semana |

O que a cultura da página escreve é lido de volta nela, com os seus caracteres, as suas marcas e o seu relógio:
`2024年1月31日` em japonês, `31.1.2024 13.30` em finlandês. Um código que não é data, `A10-12`, é texto.

Um mês e um número são um ano onde a cultura escreve o dia antes do mês e o mês antes do ano, `jan/24` em `pt-BR`, e um dia em
qualquer outra, `Jan 24` em `en-US`. Uma data digitada sem o ano é do ano corrente no relógio da máquina.

### Copiar uma fórmula

*Desde **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="public bool MoveRange" src="src/eQuantic.UI.Sheet" -->

Uma cópia põe na área de transferência o que as células copiadas mostram: uma célula com `=A1` e A1 em 7 põe `7`, e uma
planilha sem calculadora copia o texto das células como foi digitado. A planilha também lembra o que copiou, então uma colagem
dentro dela escreve as fórmulas com as referências relativas movidas e as ancoradas mantidas (`#REF!` fora da grade),
enquanto o texto colado de outro aplicativo é escrito como foi digitado. Veja [Formulas](Formulas-pt-BR).

### Inserir, apagar e copiar no tamanho do Excel

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="public bool Insert(SheetAxis axis" src="src/eQuantic.UI.Sheet" -->

`SheetController.Insert` e `Delete` respondem se fizeram alguma coisa. Uma inserção que empurraria uma célula preenchida
para fora da última linha ou coluna da planilha não muda nada e responde `false`, como o Excel a recusa, e o app avisa com as
próprias palavras:

```csharp
var sheet = new SheetController(rows: 1_048_576, cols: 16_384);
var inserted = sheet.Insert(SheetAxis.Cols, at: 0); // false quando XFD tem algum valor
```

Uma exclusão leva as linhas que a planilha tem, então uma faixa que passa da última termina nela. Desfazer qualquer uma das
duas devolve as células, as linhas e os seus tamanhos. Uma planilha nunca é maior que a do Excel, 1.048.576 linhas por
16.384 colunas.

Uma cópia custa o que a seleção guarda, seja qual for o tamanho da planilha. Uma seleção que chega à última linha ou coluna,
uma coluna inteira ou ⌘A, vai para a área de transferência até a sua última célula em uso, como o Excel escreve, e uma
colagem na mesma planilha ainda cobre a seleção inteira, esvaziando as células em que as vazias caem. Uma célula vazia é
copiada como uma linha vazia, então colá-la limpa uma célula. Um recorte se gasta na primeira colagem, também numa
planilha sem calculadora.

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
  cuja largura o layout decide (`Flex`, `Auto`) não tem alça e fica com o que as outras deixam, uma flexível com a sua
  `MinWidth` pelo menos. Um leitor de tela ouve a alça como um separador com a sua largura, na web e no Photon.

Uma tabela que seleciona nomeia as caixas de seleção da sua coluna de seleção para um leitor de tela, na cultura
do app: "Selecionar todas as linhas" na do cabeçalho, e "Selecionar a linha 2" na de uma linha, pela sua posição
entre as linhas. Elas não desenham palavras ao lado, então são nomeadas como qualquer `Checkbox` que não desenha
nenhuma, pelo seu `label`: `Checkbox(value, onChanged, label: "Aceito os termos")`.
*Desde 0.3.0-preview.2*.

Escopo: no Photon um título que não ordena só é movido por um ponteiro, já que não tem controle próprio
([#1599](https://github.com/eQuantic/equantic-ui/issues/1599)).

### O que não cabe na coluna é cortado

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="bool cut = true" src="src/eQuantic.UI.Components/DataTable.cs" -->

Uma coluna mantém a largura que recebeu, seja o que for que as suas células tenham, e uma flexível (`GridTrack.Flex`)
fica com o que as outras deixam, até a sua `MinWidth`. O que uma célula desenha para além da borda da sua coluna é
cortado ali, um título incluído, na web e no Photon: nenhum texto passa por cima da coluna seguinte. Um valor mais largo
do que uma coluna alinhada ao fim é cortado no fim, então os seus primeiros algarismos continuam a aparecer.

O que uma célula abre não é cortado com ela: um menu, uma lista ou uma dica aparece inteiro por cima das linhas, e o anel
de foco de um controle também. As caixas de seleção da coluna de seleção mantêm os 48 dp que se dão a um dedo, e a do
cabeçalho 44, onde a borda de cima da tabela a termina. Um controle seu numa célula é pressionado dentro da sua célula.

Um nome lê-se melhor terminado em reticências do que cortado no meio de uma letra. Dê à célula um texto de uma linha, que
encurta até a sua coluna:

```csharp
new DataRow(id, [Text(customer, TypeRole.BodyM, maxLines: 1), Text(total)])
```

### Uma tabela mais larga do que o seu espaço rola de lado

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="LeastWidth" src="src/eQuantic.UI.Components/DataTable.cs" -->

Uma tabela nunca é mais estreita do que as suas colunas precisam: a largura de cada coluna fixa, a `MinWidth` de cada uma
das outras (64 dp, a menos que você diga outra), a coluna de seleção e a borda. Num espaço pelo menos dessa largura ela
ocupa o espaço todo. Num mais estreito, o de um telefone ou de um painel lateral, ela rola de lado, os títulos e as linhas
juntos, na web e no Photon. Você não escreve nada para isso além da menor largura em que uma coluna se lê bem:

```csharp
new DataTable(
[
    new DataColumn("Customer", GridTrack.Flex(), MinWidth: 200),
    new DataColumn("Date", GridTrack.Fixed(120)),
    new DataColumn("Amount", GridTrack.Fixed(140), TextAlignment.End),
], rows)
```

Um dedo, um trackpad e o teclado rolam a tabela, e um controle para além da borda aparece quando o Tab chega a ele. O que a
tabela mostra quando não tem linhas (`Empty`) mantém a largura do espaço. Uma coluna flexível que pode encolher até nada diz
`MinWidth: 0`.

Escopo: nenhuma coluna fica no lugar enquanto as outras rolam, nem a de seleção. Uma `TableView` fixa colunas
([TableView](TableView-pt-BR)).
