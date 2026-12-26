# Arquitetura de estilo do eQuantic.UI

> 🌐 Esta página em: [English](Styling) · **Português** · [Español](Styling-es) · [Français](Styling-fr) · [Deutsch](Styling-de)

## Filosofia central

O **eQuantic.UI** entrega uma experiência de desenvolvimento (DX) **inspirada no Flutter** enquanto
aproveita a força inteira de cada alvo de renderização. A arquitetura de estilo se apoia em três
pilares:

1.  **Abstração**: componentes autoram _o que_ estilizar, como valores C# tipados, nunca strings CSS.
2.  **Uma semântica, dois alvos**: o mesmo vocabulário de estilo comanda valores em dp no nativo (Photon) e CSS no web.
3.  **Performance**: geração e deduplicação de classes em tempo de build, sem custo de runtime CSS-in-JS.

---

## 1. Estilizando componentes: C# tipado, sem plano CSS

O estilo de um componente é autorado inteiramente em C# tipado (`BoxStyle`, `StyleDiff`, tokens de
design) e rebaixado pelo **motor de estilo atômico**: cada declaração comum vira UMA classe atômica
deduplicada, idêntica byte a byte entre o SSR (C#) e a hidratação (TS); cores de tema referenciam as
custom properties `var(--eq-color-*)`. Estados de hover/foco, adaptação por classe de tamanho de
janela, posicionamento sticky e transforms fazem todos parte do vocabulário, com zero JavaScript
envolvido.

### Uma classe desenha uma declaração

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="uint HashState(" src="src/eQuantic.UI.Web" -->

Uma classe atômica é nomeada por um hash da sua declaração, e um hash é curto, então duas declarações podem
receber a proposta do mesmo nome. A página guarda a qual declaração cada nome foi dado, e um nome ocupado nunca
é compartilhado: a segunda declaração fica com outro. O que um app desenha a partir dos seus dados, o endereço de
um avatar ou uma largura calculada, portanto nunca é desenhado pela regra de outro elemento, e nunca muda a
aparência de outro. O id de um gradiente num desenho vetorial segue a mesma regra.

O browser lê os nomes que o servidor deu nos próprios estilos da página antes de nomear qualquer coisa, então a
página hidrata com as classes com que foi servida. Nada muda no que um app escreve.

### O hover é derivado, e é só para ponteiro

*Desde **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol="MidpointWith" src="src/eQuantic.UI.Primitives" -->

A paleta de variante continua com cinco sub-tokens; o hover resolve por DERIVAÇÃO: o
`VariantColors.Hover` é o ponto médio canal a canal de `Base` → `Pressed`
(`ColorToken.MidpointWith`, a mesma cor onde `color-mix(in srgb, Base 50%, Pressed)` cai), e
variantes discretas fazem hover em `SurfaceSubtle`. Componentes autoram isso como um diff comum de
`BoxStyle.Hover`, então os dois realizadores já sabiam pintá-lo: o web como uma regra atômica
`:hover`, o Photon pelo pipeline de ponteiro.

Duas regras acompanham a própria emissão. Toda regra atômica `:hover` é embrulhada em
`@media (hover: hover)`, para que o hover emulado e grudento de um browser de toque não ache regra
nenhuma, e a cerca embrulha a regra, nunca o hash, então SSR e hidratação continuam comparando strings
de classe idênticas. E no Photon, o hover é rastreado pela POSIÇÃO do nó, como uma CADEIA de tudo
que está sob o ponteiro, porque o `:hover` do CSS casa com todo ancestral: passar sobre o gatilho de
um tooltip também faz hover no tooltip, e uma reconstrução de componente, que troca cada instância
de nó, mantém o hover que ela mesma repintou.

### Uma cor que o componente deriva roda no browser

*Desde **0.2.0-preview.60***  <!-- eq:since 0.2.0-preview.60 symbol="TwinIsDataAttribute" src="src/eQuantic.UI.Primitives" -->

O browser guarda um `Color` como dado simples, `{ r, g, b, a }`, porque os estilos do runtime, o
design system gerado e um payload de hidratação criam um sem construtor. O código do componente que
roda no browser continua escrevendo em C#: `Brand.WithOpacity(0.8f)`, `a.MidpointWith(b)`,
`new Color(…)`, `default(Color)`, `$"{color}"`, e um grupo de método como
`Func<float, Color> fade = Brand.WithOpacity`. O eqc traduz cada um para o `Color` do runtime, e o
texto é o texto de record que o .NET escreve, `Color { R = 248, G = 113, B = 113, A = 204 }`. Um buraco de interpolação alinhado, um com formato e o `string.Format` escrevem o mesmo texto, com o alinhamento, e um `Curve` também (*Desde 0.2.0-preview.64*).

Um tipo do próprio app chamado `Color` é construído como o do app, não como o do vocabulário.

### Uma curva que o componente cria roda no browser

*Desde **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="[TwinIsData(" src="src/eQuantic.UI.Primitives/Theme/Tokens.cs" -->

Um `Curve` também é dado simples no browser, `{ x1, y1, x2, y2 }`, onde quer que o browser encontre
um: um preset, a curva de um papel de movimento, o easing de uma transição, uma curva que o
componente cria, uma curva no estado de uma página. Por isso o código do componente que roda no
browser lê e cria uma curva como o C#: `Curve.Standard.X1`, `Motion.Press.Curve`,
`new Curve(0.2f, 0.9f, 0.3f, 1.25f)` como `Easing` de um `TransitionSpec`, `==`, `with`, uma
desconstrução, e `$"{curve}"`, que escreve `Curve { X1 = 0.2, Y1 = 0, X2 = 0, Y2 = 1 }` como o .NET.

```csharp
var easing = new Curve(0.2f, 0.9f, 0.3f, 1.25f);
var style = new BoxStyle
{
    Transition = new TransitionSpec(StyleChannels.Colors, 150) { Easing = easing },
};
```

O avaliador fica no servidor e nos shells nativos. Uma transição na web é uma função de tempo do
CSS, então o próprio browser avalia a curva, e um componente que chama `curve.Ease(t)` ou
`CurveEvaluator.Ease(curve, t)` falha o build com `EQ2010`. Entregue a curva a um `TransitionSpec`,
ou chame o avaliador de código de servidor.

### Um estado muda qualquer membro do estilo

*Desde **0.2.0-preview.60***  <!-- eq:since 0.2.0-preview.60 symbol="sealed record StyleDiff" src="src/eQuantic.UI.Primitives" -->

Um `StyleDiff` é a aparência de uma caixa enquanto um estado está ativo: `BoxStyle.Hover` sob o
ponteiro, e `BoxStyle.Focus` e `BoxStyle.Pressed` enquanto o controle dela está focado ou pressionado
(abaixo). Todo membro que ele define
vale, na web e no Photon, e todo membro que ele deixa sem valor mantém o da base.

```csharp
Box(new BoxStyle
{
    Background = theme.Surface,
    Elevation = 1,
    Shadows = [new ShadowSpec(0, 12, 30, -12, glow)],
    Transition = new TransitionSpec(StyleChannels.Transform | StyleChannels.Shadow),
    Hover = new StyleDiff
    {
        Transform = Transform2D.Translate(0, -2),
        Elevation = 3,
        Shadows = [new ShadowSpec(0, 16, 36, -12, glow)],
    },
}, content)
```

Esse card sobe 2dp e aprofunda o brilho sob o ponteiro, e desliza nos dois sentidos. O que cada
membro faz enquanto o estado está ativo:

- `Background`, `Border`, `Opacity` e `BackdropBlur` substituem os da base.
- `Transform` substitui o `Transform` da base, como uma regra CSS substitui `transform`: um card
  girado em repouso e erguido no hover diz as duas coisas no hover,
  `Transform2D.Rotate(2).WithTranslate(0, -2)`, e `Transform2D.Scale(1)` desfaz o de repouso.
- `Elevation` e `Shadows` mudam a sua parte de UMA lista de sombras, e o resto da lista fica: os `Shadows` do estado
  substituem os da caixa, e as sombras da elevação ficam ([As sombras de uma caixa](#as-sombras-de-uma-caixa)). Um estado
  que não deixa nada para desenhar escreve uma lista que não desenha nada.
- Um `Background` é o preenchimento inteiro da caixa: veja [Um estado que define um preenchimento](#um-estado-que-define-um-preenchimento).

Uma sombra sem deslocamento, desfoque nem expansão não desenha nada, então fica fora da lista nos dois
alvos. Sob um `Transition`, os dois alvos deslizam a opacidade, o transform, as cores e todas as
sombras, inclusive as próprias, e uma sombra que um estado acrescenta ou tira entra ou sai esmaecendo
(no Photon desde a 0.2.0-preview.61). Uma caixa erguida também leva a sua área de clique junto, na
web como qualquer transform de CSS e no Photon da mesma forma, então um ponteiro parado na borda de
onde a caixa se afasta pode erguê-la e soltá-la de volta. Mantenha o deslocamento pequeno, ou ponha o
hover numa caixa que não se move.

O `StyleDiff` é uma classe: um membro de um estado se lê como `Hover!.Background`, e uma caixa que
não declara estado carrega um nulo no lugar dele.

#### Um estado muda também os cantos e o tamanho

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="public CornerRadii? CornerRadius { get; init; }" src="src/eQuantic.UI.Primitives/Nodes/StyleDiff.cs" -->

`CornerRadius`, `Width` e `Height` também são membros de um `StyleDiff`. O que cada um faz, e como desliza, está em
[Um estado muda a forma e o tamanho de uma caixa](FieldsAndStyles-pt-BR#um-estado-muda-a-forma-e-o-tamanho-de-uma-caixa).

### O pressionado e o foco de um controle

*Desde **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="public StyleDiff? Pressed" src="src/eQuantic.UI.Primitives" -->

Um hover, um pressionar e um foco de teclado acontecem a um CONTROLE, o `Pressable`, então `Hover`,
`Pressed` e `Focus` valem para toda caixa dentro do controle, até um controle aninhado nele, enquanto ele
está em hover, pressionado ou focado: a superfície, e qualquer coisa nela que diga como fica então, como
uma seta que se move enquanto o botão está em hover com o ponteiro sobre o rótulo. Uma caixa fora de
qualquer controle faz o próprio hover.

```csharp
Pressable(Box(new BoxStyle
{
    Background = theme.Surface,
    Elevation = 2,
    Transition = new TransitionSpec(StyleChannels.Transform, Motion.BaseMs),
    Pressed = new StyleDiff { Transform = Transform2D.Scale(0.985f) },
    Focus = new StyleDiff { Background = theme.SurfaceSubtle },
}, label), onPressed: save)
```

Esse controle afunda para 98,5% e volta, e ganha um preenchimento mais discreto com o foco do teclado, nos dois alvos. As
regras:

- Quando estados se encontram, o pressionado vence o foco e o foco vence o hover, membro a membro,
  na ordem do contrato de interação do design system. Um preenchimento pressionado é o `Background`
  do diff `Pressed` da caixa que ele preenche, portanto segue a mesma ordem que o resto do diff.
- O anel de foco é desenhado ao lado das sombras da caixa: um controle elevado ou com brilho mantém a
  elevação e o brilho enquanto está focado.
- Um pressionar ou um foco de `Simulated` desenha o mesmo que um real, inclusive o anel.
- O pressionar e o foco de um controle param num controle aninhado nele: pressionar uma linha deixa
  o botão dentro dela como está, pressionar o botão deixa a linha como está, e uma imagem de
  `Simulated` da linha mostra só a linha.
- Dentro de um controle o hover é do controle. Uma caixa dentro de um controle desabilitado continua
  fazendo o próprio hover.
- Um controle cujas caixas não declaram preenchimento pressionado mantém o próprio preenchimento
  enquanto pressionado.
- Uma transição que a superfície declara é dela: o esmaecer do preenchimento pressionado é um padrão
  que um `Transition` na caixa substitui, então um pressionar que escala desliza.
- Um controle desabilitado não mostra pressionado nem foco, nos dois alvos: nem quando foi desabilitado
  enquanto estava seguro, nem numa imagem de `Simulated`, nem quando um controle habilitado em volta
  dele é pressionado.

Onde os alvos diferem: o Photon não tem tecla segura, uma tecla ativa o controle na descida, então um
diff de `Pressed` aparece com uma tecla segura só na web.

O `Focus` segue o foco do controle dela, não o `:focus-visible` da própria caixa, que uma caixa nunca
tem.

#### Um controle desabilitado, e um controle de vários nós

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="public bool Disabled { get; init; }" src="src/eQuantic.UI.Primitives/Nodes/Control.cs" -->

Uma caixa dentro de um controle desabilitado também não mostra hover. Um controle de vários nós, o rótulo e a caixa de um
campo, por exemplo, diz que é um só com `Control` ([Um controle feito de vários nós](Interaction-pt-BR#um-controle-feito-de-vários-nós)).

### Uma cor que o texto de dentro herda

*Desde **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="public ColorToken? Foreground" src="src/eQuantic.UI.Primitives" -->

`BoxStyle.Foreground` é a cor que o texto, os ícones, os vetores e os spinners dentro de uma caixa tomam quando não
nomeiam uma própria, o `DefaultTextStyle` e o `IconTheme` do Flutter. O diff de um estado pode mudá-la,
então um rótulo e a sua seta clareiam juntos:

```csharp
Pressable(Box(new BoxStyle
{
    Background = theme.Surface,
    Foreground = theme.TextSecondary,
    Hover = new StyleDiff { Foreground = theme.TextPrimary },
}, Row(gap: Space.S2, children: [
    Text("Read the docs", TypeRole.Label),
    Icon(Icons.ChevronRight, 16),
])), onPressed: open)
```

Decide a caixa mais próxima acima que declara uma, e sem nenhuma o texto é o `TextPrimary` do tema.
Um `Color` que o texto ou o ícone nomeia é dele e fica. Na web um texto sem cor não escreve nenhuma e
a herda, como faz um ícone.

`Transform2D.FractionalTranslate(x, y)` move uma caixa em frações do próprio tamanho, o
`FractionalTranslation` do Flutter: `-1.3` é 130% da largura dela para a esquerda, seja qual for essa
largura, então uma faixa pode começar fora do botão que atravessa no hover. Soma com a translação em
unidades.

### O visual que o conteúdo herda

*Desde **0.2.0-preview.73***  <!-- eq:since 0.2.0-preview.73 symbol="public ContentStyle? Content" src="src/eQuantic.UI.Primitives" -->

`BoxStyle.Content` é um `ContentStyle` (`Role`, `Type`, `MaxLines`, `Align`, `IconSize`): o que um `Text` e um `Icon`
dentro de uma caixa tomam quando não nomeiam nada, ao lado de `Foreground`, o `DefaultTextStyle` e o `IconTheme` do
Flutter. Dois `ContentStyle` se combinam membro a membro (`ContentStyle.Merge(under, over)`), então uma caixa que
declara só `MaxLines` mantém o `Role` da caixa ao redor.

```csharp
Box(new BoxStyle
{
    Content = new ContentStyle { Role = TypeRole.Label, MaxLines = 1, IconSize = 16 },
}, Row(gap: Space.S2, children: [
    "Read the docs",                       // a string is a node: a Text naming nothing
    Icon(Icons.ChevronRight),
]))
```

A caixa mais próxima que declara um membro decide por ele, e sem nenhuma o texto é `BodyL`, sem limite de linhas,
alinhado ao início, e o ícone tem 24 dp. Um texto que nomeia o
próprio `Role` mantém o tipo desse papel inteiro. Por isso `Text.Role`, `Text.MaxLines`, `Text.Align` e `Icon.Size`
são opcionais.

Uma `string` converte implicitamente em um nó, um `Text` sem nomear nada, então `Column(children: ["Title"])`
funciona e um componente que recebe o conteúdo como nó continua lendo `Button("Save")`, com o visual da caixa em que está.

### Um cabeçalho sob o qual o conteúdo rola

*Desde **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="ScrolledThreshold" src="src/eQuantic.UI.Primitives" -->

```csharp
new Pinned(header)
{
    Float = true,
    ScrolledStyle = new StyleDiff
    {
        Background = theme.Surface,
        Elevation = 2,                  // o scrolledUnderElevation do Flutter
        BackdropBlur = 24,
    },
    Transition = new TransitionSpec(StyleChannels.Colors | StyleChannels.Shadow),
}
```

Todo membro de `ScrolledStyle` se aplica, na web e no Photon, enquanto a superfície em que o
cabeçalho se fixa tiver rolado além de `Pinned.ScrolledThreshold` (8dp). Um cabeçalho não desenha nada próprio, então o diff declara tudo o que ele mostra. Sob a `Transition` do cabeçalho ele entra e sai
deslizando nos dois alvos.

A superfície é aquela em que o `position: sticky` se fixa: o `ScrollView` mais próximo em volta do
cabeçalho, ou a página quando não há nenhum. Um cabeçalho dentro de um painel que rola segue o
painel, não a janela. No Photon a página em si nunca rola, então um cabeçalho fora de todo
`ScrollView` nunca fica rolado lá.

#### O fio sob um cabeçalho rolado

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="public static Border Only(BorderSides sides" src="src/eQuantic.UI.Primitives/Nodes/Border.cs" -->

O fio de um cabeçalho é uma `Border` no lado de baixo, a aresta sob a qual o conteúdo rola, declarada no
`ScrolledStyle`:

```csharp
ScrolledStyle = new StyleDiff
{
    Background = theme.Surface,
    Border = Border.Only(BorderSides.Bottom, 1, theme.Border),
}
```

### O que fica dentro de um cabeçalho que rola

*Desde **0.2.0-preview.70***  <!-- eq:since 0.2.0-preview.70 symbol="StyleDiff? Scrolled { get; init; }" src="src/eQuantic.UI.Primitives" -->

`BoxStyle.Scrolled` é como uma caixa dentro de um cabeçalho `Pinned` fica enquanto esse cabeçalho está
rolado, a partir do momento em que o `ScrolledStyle` dele próprio se aplicaria. Assim um cabeçalho troca
o que mostra conforme a página rola, deslizando, sem reconstruir nada. Um cabeçalho de site com um selo
grande no topo da página, que dá lugar a uma marca pequena com o nome da marca quando a página rola:

```csharp
var glide = new TransitionSpec(StyleChannels.Opacity | StyleChannels.Transform, Motion.BaseMs);

Pinned(Link("/", Stack(Alignment.CenterStart, children: [
    Box(new BoxStyle
    {
        Transition = glide,
        Scrolled = new StyleDiff { Opacity = 0, Transform = Transform2D.Scale(0.6f) },
    }, badge),
    Box(new BoxStyle
    {
        Opacity = 0,
        Transition = glide,
        Scrolled = new StyleDiff { Opacity = 1 },
    }, markAndName),
]), label: "Home"))
```

As duas camadas são desenhadas, uma sobre a outra, e cada uma diz como fica rolada; a `Transition` da
própria caixa desliza a troca nos dois sentidos, na web e no Photon. As regras:

- Decide o cabeçalho MAIS PRÓXIMO em volta da caixa. Uma lista com o próprio cabeçalho de grupo fixado,
  dentro de um trilho fixado, segue a lista e não a página. Na web isso vale para um cabeçalho aninhado
  em outro; um terceiro nível que alterna de novo vai além do que uma regra CSS consegue dizer, e o
  Photon segue o cabeçalho mais próximo em qualquer profundidade.
- Uma caixa fora de qualquer cabeçalho nunca mostra o diff `Scrolled`. Um cabeçalho que não estiliza
  nada de si mesmo é acompanhado do mesmo jeito.
- Os estados de um controle vêm por cima: o estilo da própria caixa, depois `Scrolled`, depois `Collapsed` (próxima
  seção), depois `Hover`, `Focus` e `Pressed`, membro a membro. Um link num cabeçalho que escurece ao rolar ainda acende sob o
  ponteiro.
- Uma camada apagada com `Opacity = 0` continua lá para ser pressionada, e continua sendo lida: ponha as
  duas camadas dentro do mesmo link, como acima, para que qualquer uma leve ao mesmo lugar com um só
  nome.

### Uma caixa que acompanha o recolhimento do seu cabeçalho

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="StyleDiff? Collapsed" src="src/eQuantic.UI.Primitives" -->

`BoxStyle.Collapsed` é como uma caixa fica quando o cabeçalho em volta dela se recolheu, e a caixa se mistura
a ele na proporção de quanto o cabeçalho se recolheu. Um cabeçalho se recolhe quando o seu
`Pinned.CollapseExtent` é maior que zero: ele rola para fora por esses pontos e então se fixa, e a fração dele
vai de 0 em repouso a 1 depois de fixado. Um `SliverPersistentHeader` e um `SliverAppBar` escrevem esse
`Pinned` por você ([Listas e Dados](ListsAndData-pt-BR#sliverpersistentheader-slivermainaxisgroup-e-sliverappbar-cabeçalhos-que-se-fixam-e-se-recolhem)), e um cabeçalho próprio se escreve assim, um cabeçalho de 200 de altura
que fixa os seus últimos 56 pontos:

```csharp
Pinned(
    Box(new BoxStyle
    {
        Height = SizeValue.Fixed(200),
        Background = theme.Surface,
        Collapsed = new StyleDiff { Elevation = 2 },                    // gains its shadow as it collapses
    }, Box(new BoxStyle
    {
        Collapsed = new StyleDiff { Opacity = 0, Transform = Transform2D.Translate(0, 108) },   // the cover fades and drops
    }, cover)),
    offset: 0,
    collapseExtent: 144)
```

A mistura acompanha a rolagem frame a frame na web e no Photon, sem reconstruir nada. As regras:

- **A ordem** é o estilo da própria caixa, depois `Scrolled`, depois `Collapsed`, depois `Hover`, `Focus` e
  `Pressed`, membro a membro. Uma barra que ganha sombra ao se recolher ainda acende sob o ponteiro.
- **Ela se mistura a partir do valor da própria caixa** de cada membro que nomeia, não do valor rolado. Um membro
  que `Scrolled` e `Collapsed` nomeiam fica com a mistura do recolhimento.
- **Ela aceita** as cores (`Background`, `Foreground` e as de uma `Border`), `Opacity`, `Transform`, `Elevation`,
  `Shadows` e `BackdropBlur`.
- **Ela recusa um `Background` que não seja uma cor simples, e uma borda de forma diferente da borda da caixa**,
  onde o `BoxStyle` é escrito, com uma `ArgumentException` que nomeia o membro: um gradiente, um padrão ou camadas
  não se misturam entre dois visuais, e a largura de uma borda move o layout onde um recolhimento move só a pintura.
- **O cabeçalho que se recolhe MAIS PRÓXIMO decide.** Um cabeçalho que não recolhe nada repassa o que está em
  volta dele, então a toolbar fixada dentro de uma barra que se recolhe ainda acompanha a barra. (`Scrolled`
  acompanha o cabeçalho mais próximo, recolha ele o que recolher.) Uma caixa em nenhum cabeçalho que se recolhe
  nunca mostra o diff `Collapsed`.
- **Um membro que `Collapsed` nomeia não desliza.** A `Transition` da caixa o deixa de fora, ou o valor de cada
  frame ficaria atrás da rolagem; um hover nesse mesmo membro salta pelo mesmo motivo.
- **Uma camada esmaecida a `Opacity = 0` continua ali para pressionar, e continua lida**, como as de `Scrolled`.
- Uma página renderizada no servidor mostra o visual em repouso, e o navegador o corrige para a rolagem
  restaurada antes da primeira pintura.

O Flutter constrói de novo um cabeçalho que se recolhe a partir do `shrinkOffset` a cada frame de rolagem. Aqui o
visual é declarado e nada é reconstruído. Uma curva que não seja linear, ou outro filho num encolhimento, não é
oferecida: duas camadas com opacidades opostas fazem o segundo, como o exemplo de `Scrolled` acima.

### O que fica por cima

*Desde **0.2.0-preview.23***  <!-- eq:since 0.2.0-preview.23 symbol="ChromeLayer" src="src/eQuantic.UI.Web" -->

O Photon pinta em ORDEM DE FILHO: um irmão posterior fica por cima, e não é preciso dizer nada. O CSS
para de funcionar assim no momento em que caixas adquirem contextos de empilhamento, então o
realizador web soletra o que o nativo dá de graça, nas palavras do design system, nunca nas do CSS.

**`Elevation` decide o que está acima, não só quão profunda é a sombra.** Uma sombra e nada mais
seria meia frase: uma superfície elevada que qualquer coisa pintada depois cobre não está elevada.
Os níveis 1–5 são o plano de CONTEÚDO, e são os únicos números que um autor escreve.

**Chrome é um plano, não um cartão elevado.** Qualquer coisa fixada (um cabeçalho `Pinned`,
flutuante ou no fluxo) fica acima de toda elevação de conteúdo, nunca num degrau próprio, que
seria um número competindo com outros números: dê à elevação a faixa 1–5 e um cartão meramente
elevado passaria a empilhar acima do cabeçalho e rolaria por cima dele.

É por isso que `Pinned` não tem `Layer` e nunca vai ter. Um z-index é vocabulário CSS, e um autor
que precisa escolher um está sendo obrigado a saber quais números todo o resto escolheu. A elevação
diz *quão alto*, o realizador decide *como isso se soletra*, e chrome não está na mesma escala que
conteúdo.

Uma exceção ao *uma declaração, uma classe*, e ela deixa de ser exceção assim que é nomeada: um
**prefixo de fabricante não é uma declaração própria**, é a mesma escrita para outro motor. O par
divide uma classe cuja regra nomeia os dois, com a propriedade padrão por último. Sozinho numa regra,
o `-webkit-backdrop-filter` é descartado inteiro por um motor que só aceita o nome padrão (o
`insertRule` deixa uma regra VAZIA no Chromium, medido), então a classe seria computada, hasheada,
emitida, posta no elemento, e não faria nada. *Desde 0.2.0-preview.21.*

**Uma classe atômica é o seletor mais fraco que existe.** Uma classe é especificidade (0,1,0),
portanto toda regra da folha gerada que nomeie um elemento (`.eq-spinner rect` é (0,1,1)) passa
por cima da classe que o nó carrega. A restrição é de mão única: a folha gerada nunca pode declarar
uma propriedade que um nó consiga carregar atomicamente, e um **shorthand conta**, porque ele
escreve todo longhand que omite.

O spinner é o caso medido. Cada uma das oito barras carrega o seu `animation-delay` negativo, e essa
fase É a rotação; um fade ao lado delas escrito como
`animation: eq-spinner-fade 800ms linear infinite` escreveria `animation-delay: 0s` por cima das
oito em silêncio, e o anel renderizado no servidor pulsaria no lugar em vez de girar. Por isso aquela
regra é escrita em longhands, e uma guarda afirma que nada além do Reduce Motion declara o delay de
uma barra. A mesma forma do prefixo de fabricante acima: a classe é computada, hasheada, emitida,
posta no elemento, e outra coisa vence.

#### Um cabeçalho fixado no Photon

*Desde **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="ReturnToDocument" src="src/eQuantic.UI.Native.Components" -->

No Photon um cabeçalho fixado é pintado depois dos outros filhos do pai, e um flutuante depois
deles: é desenhado sobre as linhas que rolam por baixo e recebe os toques sobre ele. Seus controles
mantêm o lugar para o Tab, seus atalhos o deles para um acorde, e suas regiões vivas o delas para quem
ouve.

### A face de código

*Desde **0.2.0-preview.7***  <!-- eq:since 0.2.0-preview.7 symbol="eq-font-mono" -->

Um trecho monoespaçado (`Text` com `Mono`, um trecho rico, um `CodeBlock`) desenha na `MonoFamily`
do tema em que está, e na pilha monoespaçada da plataforma quando esse tema não nomeia nenhuma. A sua
própria face de código se nomeia no tema, em C#, e você não escreve CSS para isso:

```csharp
public FontFamily? MonoFamily => new("JetBrains Mono");   // no seu IAppTheme
```

Uma seção envolvida num tema próprio, `new Theme(value, child)`, define o seu código na `MonoFamily`
desse tema; [Componentes write-once](WriteOnceComponents-pt-BR) mostra como. Uma família que traz
arquivos é declarada pela página que a usa.

O **medidor lê a mesma face**, e isso não é um detalhe de implementação que dá para ignorar se você
publica um editor de código: o `CodeEditor` posiciona o cursor a partir de um avanço de coluna
medido, então medir numa face e desenhar em outra põe o cursor ao lado do caractere em que ele está,
em vez de embaixo dele. Ele mede na face do tema mais próximo acima do editor.


O motor completo (leis, pseudo-estados, classes de tamanho, a folha de estilo gerada) está
documentado em [DesignSystem](DesignSystem-pt-BR). O vocabulário abstrato em si (`Box`,
`Row`/`Column`, `Grid`, `Stack`, …) está documentado em
[Componentes write-once](WriteOnceComponents-pt-BR).

### Tematizar = fornecer um `IAppTheme`

Temas também são C# tipado (cores como pares `ColorToken` claro/escuro, papéis de tipo, escala de
forma, elevação) selecionados numa linha e ponteados do SSR para o cliente:

```csharp
builder.Services.AddUI(options =>
{
    options.ScanAssembly(typeof(Program).Assembly)
           .UseTheme(PhotonTheme.Instance);          // ou MaterialTheme.FromSeed(color)
});
```

Duas implementações vêm na caixa: **PhotonTheme** (o padrão) e **MaterialTheme** (Material 3 de
verdade, incluindo cor dinâmica a partir de uma semente). Troque o tema e todo componente se
rebranda, servidor e cliente, web e nativo. A troca claro/escuro em tempo de execução é um serviço
(`IThemeController`); veja [DesignSystem](DesignSystem-pt-BR).

Um tema também responde com que cores um **gráfico** desenha os dados: `IAppTheme.Data` é uma
`DataPalette`: oito cores de série numa ordem fixa (identidade), uma rampa sequencial de um só matiz
(magnitude), um par divergente sobre um ponto médio neutro (polaridade), quatro degraus de estado
reservados (estado) e um cinza de desênfase. Vem com uma paleta de referência validada por omissão,
então um tema que nunca pensou em gráficos ainda serve um corretamente; um tema com rampas da marca
sobrescreve `Data` e submete o resultado à mesma auditoria, `PaletteAudit` (luminosidade e croma em
OKLab, separação para daltonismo, contraste), que é o que torna uma paleta segura de mudar. Uma nona
série é recusada pelo nome, nunca recebe um matiz gerado. O plano por trás disso é o
`docs/CHARTS-PLAN.md` no repositório.

---

#### E quando NÃO usar um token

Um token INVERTE com o modo, e é esse o objetivo dele, e é por isso que quase tudo devia ser um. A
exceção é, portanto, tudo aquilo cujo significado não inverte.

O caso que descobriu isto: um brilho especular numa bolha, pintado com `TextInverse` porque no modo
claro esse token é branco e um brilho é branco. No modo escuro o mesmo token é navy, então a app
desenhou uma mancha escura exatamente onde devia estar um reflexo. **Luz é branco explícito, nunca
um token**: um reflexo é luz e não primeiro plano, e a luz não fica escura quando a interface fica.
O mesmo raciocínio cobre uma sombra que tem de continuar escura, e a cor de uma marca que a empresa
não muda ao anoitecer.

---

### Uma borda em algumas arestas

*Desde **0.2.0-preview.13***  <!-- eq:since 0.2.0-preview.13 symbol="enum BorderSides" -->

A borda fica dentro da caixa, e o filho também: a caixa guarda o filho dentro do padding e da borda
nos lados em que a borda é desenhada, e uma caixa que abraça o filho conta os dois no seu tamanho,
nos dois alvos.

Nenhuma dessas é um `Divider`. Um `Divider` é um irmão **entre** duas coisas; estas pertencem à
própria caixa, e desenhar uma como um `Row` embrulhando um `Box` de um dp é uma mentira de layout
sobre o que o design queria dizer.

`Start` e `End` em vez de `Left` e `Right`, casando com `EdgeInsets`: eles espelham numa leitura da
direita para a esquerda, e uma barra de acento que fica à esquerda quando o texto flui para o outro
lado está do lado errado dele.

#### A borda é um valor só

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="public static Border Only(BorderSides sides" src="src/eQuantic.UI.Primitives/Nodes/Border.cs" -->

`BoxStyle.Border` é uma `Border`: quatro lados, início, topo, fim e base, cada um um `BorderSide(Width, Color, Line)`
com a largura em dp. Um lado de largura 0 não é lado nenhum.

```csharp
new BoxStyle { Border = new Border(1, theme.Border) }                                    // todos os lados, sólida
new BoxStyle { Border = new Border(1, theme.BorderStrong, BorderLine.Dashed) }           // uma área de soltar
new BoxStyle { Border = Border.Only(BorderSides.Top, 1, theme.Border) }                  // um filete acima de uma seção
new BoxStyle { Border = Border.Only(BorderSides.Start, 3, theme.Colors(Variant.Primary).Base) }   // uma barra de acento ao lado de um destaque

var line = new BorderSide(1, theme.Border);
new BoxStyle { Border = new Border(line, line, line, new BorderSide(2, theme.BorderStrong)) }   // início, topo, fim, base
```

- **Onde os lados se encontram.** Cada canto da aresta interna é o raio da caixa menos as larguras que se encontram ali,
  então um lado que não encontra outro se desfaz ao contornar o canto, e duas cores se encontram na linha que vai do
  canto da caixa ao canto interno. A web e o Photon desenham a mesma forma.
- **A linha** é `BorderLine.Solid`, `Dashed` ou `Dotted`. Na web os traços e os pontos são os do navegador, e o Photon
  desenha os do Chrome: abaixo de 3 de largura, traços de três larguras e vãos de duas; de 3 para cima, traços de duas
  larguras e vãos de uma; pontos de uma largura, quadrados até 3 e redondos acima, a uma largura um do outro. A largura
  que escolhe a regra é em pixels do dispositivo.
- **`Align`** põe a borda por dentro da aresta da caixa (`Inside`, o padrão), sobre ela (`Center`) ou por fora
  (`Outside`). **`Overlay = true`** a desenha sobre a caixa e o conteúdo. Os dois pedem os quatro lados iguais, e recusam
  o resto com uma `ArgumentException` que nomeia o membro.
- **Espaço.** A caixa mantém o conteúdo fora de uma borda por dentro da aresta, fora de metade de uma centralizada, e
  não reserva nada para uma externa ou sobreposta.
- **Uma largura negativa** é recusada com uma `ArgumentOutOfRangeException` que nomeia `Width`.

**O `Border` de um estado substitui a borda inteira e nunca move o conteúdo.** Ela é desenhada a partir da aresta da
caixa, no espaço que a borda em repouso reserva, e sobre o padding onde for mais larga. `WithColor` muda a cor de uma
borda:

```csharp
var rest = new Border(1, theme.Border);

new BoxStyle
{
    Border = rest,
    Hover = new StyleDiff { Border = rest.WithColor(theme.BorderStrong) },
    Focus = new StyleDiff { Border = new Border(2, theme.FocusRing) },
}
```

Um visual recolhido mistura só as cores da borda: larguras, linhas, `Align` e `Overlay` são os da caixa, e outra forma é
recusada. Um e-mail escreve a largura, a linha e a cor de cada lado, e não escreve `Align` nem `Overlay`.

## As sombras de uma caixa

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="public bool Inner { get; init; }" src="src/eQuantic.UI.Primitives/Theme/ShadowSpec.cs" -->

`BoxStyle.Shadows` é uma lista de `ShadowSpec`, a primeira por cima, cada uma como o seu autor a declara:
`ShadowSpec(OffsetX, OffsetY, Blur, Spread, Color)`, em dp, e `Inner` para uma dentro da caixa. Ela significa a mesma
coisa na web e no Photon.

```csharp
var ink = new ColorToken(Color.FromRgba(0, 0, 0, 40), Color.FromRgba(0, 0, 0, 120));
var shine = new ColorToken(Color.FromRgb(255, 255, 255), Color.FromRgb(255, 255, 255));

Box(new BoxStyle
{
    Background = theme.Surface,
    Elevation = 2,
    Shadows =
    [
        new ShadowSpec(0, 0, 0, 1, theme.BorderStrong),            // um anel de 1dp, por cima
        new ShadowSpec(-6, 0, 16, 0, ink),                         // lançada para a esquerda
        new ShadowSpec(0, 1, 0, 0, shine) { Inner = true },        // um realce por dentro da borda de cima
    ],
}, content)
```

- **Os deslocamentos** lançam a sombra para a direita da tela e para baixo. São físicos e não se espelham na leitura da
  direita para a esquerda, então um componente que fica do outro lado escolhe a outra sombra.
- **O desfoque** é uma gaussiana cujo desvio padrão é a metade dele, e zero é uma borda nítida. Um desfoque negativo é
  recusado com uma `ArgumentOutOfRangeException` que nomeia `Shadows`.
- **A expansão** (spread) aumenta a forma de uma sombra externa e encolhe a de uma interna, cantos incluídos. Um canto
  reto continua reto, e um canto mais fechado que a expansão cresce menos.
- **Uma sombra externa** é pintada só por fora da caixa, sob o preenchimento, então não aparece através de um
  preenchimento translúcido.
- **Uma sombra interna** (`Inner = true`) é pintada só por dentro da borda da caixa (a padding box), sobre o
  preenchimento e sob a borda.
- Uma sombra sem deslocamento, desfoque nem expansão não desenha nada.

**Uma lista só.** Os `Shadows` da própria caixa são pintados sobre as sombras da sua `Elevation`, e o anel de foco sobre
as duas. `IAppTheme.Elevation(nivel)` também responde uma lista, `IReadOnlyList<ShadowSpec>`, vazia no nível 0: o
`PhotonTheme` declara uma sombra por nível e o `MaterialTheme` duas, as do Material.

**Um estado** substitui os `Shadows` da caixa pelos seus. As sombras da elevação, a do estado ou a da caixa, ficam por
baixo deles. Sob uma `Transition`, a mudança desliza camada por camada: as sombras externas entre si e as internas entre
si, e uma sombra sem par surge do nada ou some.

Um e-mail não desenha sombra.

## O preenchimento de uma caixa é um pincel

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="abstract record Brush" src="src/eQuantic.UI.Primitives" -->

`BoxStyle.Background`, `StyleDiff.Background` e o `Background` de um `Row` ou de um `Column` recebem um `Brush`:
aquilo com que a caixa é preenchida, uma cor, um gradiente, uma arte que se repete ou vários destes uns sobre os
outros. Um `ColorToken` converte em pincel, então `Background = theme.Surface` é um preenchimento de uma cor. O
conjunto de tipos é fechado:

| Tipo | Como se escreve |
| --- | --- |
| `SolidBrush` | Um `ColorToken`, ou `Brush.Solid(color)` |
| `LinearGradient` | `Brush.Linear(line, stops…)` |
| `RadialGradient` | `Brush.Radial(stops…)`, ou `Brush.Radial(center, extent, stops…)` |
| `GridPattern`, `DrawingPattern`, `ImagePattern` | Seus construtores |
| `LayeredBrush` | `Brush.Layered(brushes…)` |

Os ladrilhos de [Arte em ladrilhos atrás de uma superfície](#arte-em-ladrilhos-atrás-de-uma-superfície) são pincéis: cada um é um `Background`, ou uma camada de um. O mesmo vale
para o campo ladrilhado de [Esmaecendo uma subárvore](#esmaecendo-uma-subárvore).

### Gradientes

Um gradiente recebe qualquer número de paradas. Uma cor converte em uma parada sem posição, e
`new GradientStop(color, 0.2f)` posiciona uma. As posições são resolvidas como o CSS as resolve: a primeira parada
sem posição fica em 0 e a última em 1, uma parada abaixo de uma anterior sobe até ela, uma sequência de paradas sem
posição é espaçada por igual, e duas paradas na mesma posição fazem um degrau. Uma posição pode ficar fora de 0 a 1.
Um gradiente sem parada, ou com uma posição que não é um número finito ou passa de um milhão para um dos lados, é
recusado quando é construído. As cores se misturam em sRGB, cada uma pesada pelo seu alfa, como no CSS, então um
esmaecer até o transparente mantém o matiz.

```csharp
var brand = theme.Colors(Variant.Primary).Base;
var soft = theme.Colors(Variant.Primary).Subtle;

new BoxStyle { Background = Brush.Linear(GradientDirection.ToRight, brand, soft) }
new BoxStyle { Background = Brush.Linear(GradientLine.Angle(30), brand, new GradientStop(soft, 0.2f), theme.Surface) }
new BoxStyle { Background = Brush.Linear(GradientLine.Between(new Point(0, 0), new Point(1, 1)), brand, soft) }
new BoxStyle { Background = Brush.Radial(brand, brand.WithOpacity(0)) }
new BoxStyle
{
    Background = Brush.Radial(new Point(0.5f, 0), RadialExtent.Dp(400, 300), brand, brand.WithOpacity(0)),
}
```

A linha de um gradiente linear tem uma de três formas: um `GradientDirection` (os quatro lados e os quatro
cantos, em que um canto é o `to bottom right` do CSS e os seus irmãos), `GradientLine.Angle(degrees)`, no sentido
horário a partir de "para cima", ou `GradientLine.Between(start, end)`, dois pontos dados como frações da caixa. O
centro de um gradiente radial é uma fração da caixa, o meio por padrão, e o seu `RadialExtent` é uma das extensões
listadas em [As extensões](#as-extensões) ou um círculo de um dos quatro tamanhos nomeados (`ClosestSideCircle`,
`FarthestSideCircle`, `ClosestCornerCircle`, `FarthestCornerCircle`). O padrão é a elipse até o canto mais distante.

Um `Text` recebe um gradiente linear ou radial para os seus glifos, e então ignora o `color`:

```csharp
Text("Aurora", gradient: Brush.Linear(GradientDirection.ToRight, brand, soft))
```

### Várias camadas em um preenchimento

`Brush.Layered` pinta os pincéis na ordem dada, o último por cima, como um `Stack` ordena os seus filhos. Um
pincel em camadas dado como camada é desmontado na lista, e nenhuma camada ou uma camada `null` é recusada.

```csharp
new BoxStyle
{
    Background = Brush.Layered(
        theme.Surface,                                                        // painted first
        new GridPattern(56, theme.Border),
        Brush.Radial(new Point(0.5f, 0), RadialExtent.Dp(400, 300), brand, brand.WithOpacity(0)),
        Brush.Linear(GradientDirection.ToBottom, soft.WithOpacity(0), soft)),  // on top
}
```

Todo pincel tem um `Area`, onde é disposto (a linha e o centro de um gradiente, a origem de um ladrilho), e um
`ClipTo`, onde para, cada um sendo `BoxArea.Border`, `Padding` ou `Content`. Uma cor e um gradiente são dispostos na
caixa da borda, um padrão na caixa do padding, e todo pincel corre por baixo da borda por padrão. Definir `Area` ou
`ClipTo` em um pincel em camadas define em todas as camadas. `WithOpacity` escala o alfa de cada cor de um pincel, e
a opacidade própria de um ladrilho vetorial; um ladrilho raster fica como está.

```csharp
new BoxStyle
{
    Border = new Border(4, theme.Border),
    Background = Brush.Solid(brand) with { ClipTo = BoxArea.Padding },   // stops inside the border
}
```

### Um estado que define um preenchimento

Um `Background` em `Hover`, `Focus`, `Pressed` ou `Scrolled` substitui o preenchimento inteiro da caixa enquanto
o estado está ativo, na web e no Photon: uma cor sobre um gradiente mostra só a cor. Uma camada a manter é escrita
de novo no pincel do estado.

```csharp
var grid = new GridPattern(56, theme.Border);

new BoxStyle
{
    Background = Brush.Layered(theme.Surface, grid),
    Hover = new StyleDiff
    {
        // The state's fill is the whole fill, so the grid is written again to stay under the sheen.
        Background = Brush.Layered(theme.Surface, grid,
            Brush.Linear(GradientDirection.ToBottom, brand.WithOpacity(0), brand.WithOpacity(0.2f))),
    },
}
```

### Como um preenchimento muda

Com um `Transition` sobre `StyleChannels.Colors`, uma cor que vira outra desliza. Qualquer outra mudança de
preenchimento se aplica de uma vez, nos dois alvos. Na web, uma caixa que pode mostrar um preenchimento que não é
uma cor só (um gradiente, um padrão ou camadas), em repouso ou em um estado, aplica toda mudança de preenchimento de
uma vez, de cor para cor inclusive, onde o Photon desliza essa. Um render que troca um preenchimento desses por uma
cor só ainda faz a cor transicionar na web.

### Um visual recolhido e uma mensagem

`Collapsed` aceita uma cor lisa como `Background`, disposta e recortada na caixa da borda. Um gradiente, um
padrão, camadas ou outra área são recusados com um `ArgumentException` que nomeia `Background`, onde o `BoxStyle` é
escrito.

Um [e-mail](EmailRealizer-pt-BR) desenha uma cor como o `background-color` da célula. Um gradiente é escrito duas
vezes: a média das paradas como a cor, e por cima o gradiente como `background-image`, que um cliente que não o lê
descarta. Um preenchimento em camadas escreve a sua cor mais baixa e o seu gradiente mais alto, e um padrão não
escreve nada. As áreas não são aplicadas.

## Arte em ladrilhos atrás de uma superfície

*Desde **0.2.0-preview.74***  <!-- eq:since 0.2.0-preview.74 symbol="record DrawingPattern" src="src/eQuantic.UI.Primitives" -->

Uma caixa pinta camadas de arte repetida atrás do conteúdo. Cada camada é um `Pattern`, que é um pincel
([O preenchimento de uma caixa é um pincel](#o-preenchimento-de-uma-caixa-é-um-pincel)): ele é o `Background` da
caixa, ou uma camada dele. São três tipos, e o conjunto é fechado: `GridPattern` (a grade de linhas finas),
`DrawingPattern` (um ladrilho vetorial) e `ImagePattern` (um ladrilho raster).
Tudo é C#: a arte é um `Vectors.<Nome>` que o SDK escreveu a partir dos seus
`Assets/*.svg` (veja [Icons](Icons-pt-BR)) ou um caminho de imagem que você já usa com `Image`, e nenhum CSS entra.

A mesa de um back office veste o padrão da marca, um ladrilho vetorial de 675 x 518 repetido a 330 dp de largura,
discreto atrás das folhas:

```csharp
// Assets/pattern-tile.svg  ->  Vectors.PatternTile  (675 x 518)
new BoxStyle
{
    Background = Brush.Layered(
        cream,                                            // a cor, pintada primeiro
        new DrawingPattern(Vectors.PatternTile, 330) { Opacity = 0.09f }),
}
```

Só a largura é dada, então a altura segue a proporção da arte (cerca de 253 dp aqui). Sem `tint`, as formas que a
arte deixa como `currentColor` tomam o `TextPrimary` do tema.

### Os membros

Todo tipo tem estes:

| Membro | Tipo | O que faz |
| --- | --- | --- |
| `Area` | `BoxArea` | Onde o padrão é posicionado: de onde se medem sua origem, suas frações e seu ajuste. `Border` (a caixa inteira), `Padding` (dentro da borda, o padrão) ou `Content` (dentro do padding também). |
| `ClipTo` | `BoxArea` | Onde é recortado, cantos arredondados incluídos. `Border` por padrão, então o padrão corre por baixo da borda. |
| `Attachment` | `TileAttachment` | `Box` (o padrão: acompanha a caixa) ou `Window` (fica parado enquanto o conteúdo passa por cima). |

`DrawingPattern` e `ImagePattern` ainda compartilham:

| Membro | Tipo | O que faz |
| --- | --- | --- |
| `Width`, `Height` | `TileLength` | O tamanho do ladrilho: um número de dp, `TileLength.Fraction(0.5f)` para uma parte da área de posicionamento (acima de 0, no máximo 1), ou omitido. O lado omitido segue o outro e a proporção da arte. Um ladrilho nunca é dimensionado pelos próprios pixels, então um sem comprimento e sem `Fit` é recusado. |
| `Fit` | `ImageFit?` | A arte ajustada à área de posicionamento (`Contain`, `Cover`, `Stretch`) em vez de largura e altura. Recusado junto de uma largura ou de uma altura. |
| `HorizontalRepeat`, `VerticalRepeat` | `TileRepeat` | Um por eixo. `Repeat` (o padrão) preenche a área de recorte, `Once` põe um ladrilho na origem, `Spaced` encaixa ladrilhos inteiros dividindo entre eles o espaço que sobra, `Fitted` escala o ladrilho para que um número inteiro deles preencha a área. |
| `Anchor` | `Point` | Onde fica o primeiro ladrilho, em frações da área de posicionamento de 0 a 1 em cada eixo, a regra que `Image.FocalPoint` segue. O canto superior esquerdo por padrão. |
| `Offset` | `Point` | Um deslocamento em dp, somado depois que a âncora posicionou o ladrilho. |

`DrawingPattern` acrescenta `tint` (um `ColorToken`) e `Opacity` (0 a 1, pintada como UMA imagem, então formas que
se sobrepõem dentro do ladrilho não se misturam duas vezes). `ImagePattern` acrescenta `DarkSource`.
`GridPattern(cell, color, lineWidth)` usa os três membros da primeira tabela, e suas linhas começam na origem da
área de posicionamento e continuam por toda a área de recorte. Nos dois alvos a grade é posicionada na área de
padding e recortada nos cantos arredondados.

### Várias camadas numa caixa

Um ladrilho é uma camada de um preenchimento, e `Brush.Layered` pinta as camadas na ordem dada, a última por
cima ([Várias camadas em um preenchimento](#várias-camadas-em-um-preenchimento)).

```csharp
new BoxStyle
{
    Background = Brush.Layered(
        cream,
        new ImagePattern("/textures/linen.png", 128),                       // por baixo
        new DrawingPattern(Vectors.PatternTile, 330) { Opacity = 0.09f }),  // por cima do linho
}
```

### Um ladrilho de imagem

Um `ImagePattern` aceita a fonte que um `Image` aceita, e o mesmo par escuro (`DarkSource`), então a app nomeia a
arte uma só vez. O tamanho é em dp como o de qualquer ladrilho, o que deixa a densidade por sua conta: forneça uma
imagem com pelo menos os dp do ladrilho vezes a maior escala que a app atende (um ladrilho de 128 dp numa tela 3x
pede 384 pixels), ou ele é desenhado borrado.

```csharp
new ImagePattern("/textures/linen.png", 128) { DarkSource = "/textures/linen-dark.png" }
```

Um `ImagePattern` não tem opacidade. Nenhum alvo consegue esmaecer uma camada raster, e a imagem carrega a própria
transparência: para um ladrilho mais discreto, exporte a imagem com o alfa que ela deve ter.

### Presa à janela

```csharp
new DrawingPattern(Vectors.PatternTile, 330) { Attachment = TileAttachment.Window }
```

Um padrão `Window` é posicionado contra a janela e continua recortado pela caixa, então o ladrilho fica parado
enquanto o conteúdo rola por cima. O Photon o prende à janela em todo shell. Na web, o Safari do iOS e do iPadOS
mantém o comportamento próprio do WebKit: medido no iOS 27.0, o ladrilho é ancorado ao documento, com a fase
começando na origem do documento, e se move com a página. Sob uma transformação, uma caixa que a tem ou que está
sob uma posiciona o padrão contra a própria área, como faz um `Attachment` `Box`, nos dois alvos.

> **Cerca.** `centerSlice` (nine-slice) não é oferecido, como também não está em `Image`. Repetir uma imagem
> inteira e cortá-la em nove regiões são dois modelos diferentes, e o segundo pede um desenho próprio em cada
> alvo. Ele chega com o nine-slice de `Image`, na mesma forma nos dois.

## Esmaecendo uma subárvore

*Desde **0.2.0-preview.75***  <!-- eq:since 0.2.0-preview.75 symbol="class OpacityMask" src="src/eQuantic.UI.Primitives" -->

`OpacityMask(gradient, child)` esmaece o que envolve ao longo de um gradiente de opacidades. O filho pode ser qualquer
coisa: uma caixa, uma linha de texto, uma imagem, o conteúdo de um rolador. Ele é desenhado como UM grupo e multiplicado,
em cada ponto, pela opacidade que o gradiente mantém ali, então filhos que se sobrepõem nunca se misturam duas vezes. É o
`ShaderMask` do Flutter com `BlendMode.dstIn`, como um nó em volta de qualquer filho. Um feed some em direção à sua borda
inferior:

```csharp
OpacityMask(new LinearOpacityGradient(180, [new(0.6f, 1), new(1, 0)]), feed)
```

Uma máscara radial esmaece um campo de ladrilhos a partir de um ponto. O centro é uma fração da caixa em cada eixo, a
regra que `Pattern.Anchor` e `Image.FocalPoint` seguem:

```csharp
OpacityMask(
    new RadialOpacityGradient(new(0.7f, 0.35f), RadialExtent.Fraction(0.7f, 0.7f), [new(0.35f, 1), new(0.76f, 0)]),
    Box(new BoxStyle { Background = Brush.Layered(field, azulejo) }))
```

`LinearOpacityGradient(angle, stops)` recebe o ângulo em graus no sentido horário a partir de "para o topo": 0 vai de
baixo para cima, 90 da esquerda para a direita, 180 de cima para baixo. Sua linha passa pelo centro da caixa e tem o
comprimento que faz suas pontas tocarem os cantos, como o CSS e toda ferramenta de design a definem.
`RadialOpacityGradient(center, extent, stops)` corre para fora ao longo de uma elipse, e o offset de uma parada é a fração
do seu raio: 0 é o centro, 1 a borda.

### As paradas

`OpacityStop(offset, opacity)` é uma opacidade de 0 (nada aparece) a 1 (tudo aparece) em uma fração do raio do
gradiente. Uma máscara recebe uma ou mais e as resolve como o CSS resolve paradas de cor:

- uma parada é uma opacidade sólida;
- uma parada cujo offset é menor que o de uma anterior sobe até ele, então os offsets nunca diminuem;
- duas paradas no mesmo offset formam um degrau seco, e a opacidade da segunda vale dali em diante;
- um offset fora de 0 a 1 fica onde foi escrito, e antes da primeira parada e depois da última vale a opacidade da parada
  vizinha.

Uma máscara sem nenhuma parada, com opacidade fora de 0 a 1 ou com um offset que não é um número finito é recusada ao ser
construída.

### As extensões

A elipse de uma máscara radial tem o tamanho dado por um `RadialExtent`:

| Extensão | Os raios da elipse |
| --- | --- |
| `RadialExtent.Fraction(x, y)` | Frações da largura e da altura da caixa. Cada uma é maior que 0. |
| `RadialExtent.Dp(x, y)` | dp em cada eixo. Cada um é maior que 0. |
| `RadialExtent.ClosestSide` | Alcança o lado mais próximo do centro em cada eixo. |
| `RadialExtent.FarthestSide` | Alcança o lado mais distante do centro em cada eixo. |
| `RadialExtent.ClosestCorner` | Alcança o canto mais próximo, nas proporções de `ClosestSide`. |
| `RadialExtent.FarthestCorner` | Alcança o canto mais distante, nas proporções de `FarthestSide`. É o padrão, como no CSS. |

Quando o centro está sobre um lado que `ClosestSide` alcança, um raio é 0 e vale a elipse degenerada do CSS: fora da linha
do centro, a opacidade é a da última parada.

### O que não muda

Uma máscara é transparente ao layout: o pai a dimensiona, a limita e a encolhe como faria com o filho. Ela não muda
nenhum teste de acerto, então um ponto que a máscara esconde ainda recebe o toque que recebia. O que o filho desenha fora
dos limites da própria máscara é cortado.

### Como cada alvo a desenha

Na web o nó é um elemento envoltório com um `mask-image`, com as paradas escritas como o CSS escreve um gradiente, tanto
a partir do servidor quanto do navegador. No Photon o filho é desenhado em uma camada composta uma vez, e as paradas são
lidas com exatidão, texel a texel, então um degrau seco é tão seco quanto o navegador o desenha.

> **Cerca.** A máscara esmaece por opacidade, nunca por cor: os outros modos de mistura do Flutter e um shader que não
> seja um gradiente não são oferecidos. O renderizador de e-mail desenha o filho sem máscara, já que um cliente de e-mail
> não tem máscara.

## O desfoque da própria caixa

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="record BlurredLayer" src="src/eQuantic.UI.Native.Engine" -->

`BoxStyle.Blur` desfoca o que a própria caixa desenha: a sombra, o fundo, a borda e os filhos. O outro é o
`BackdropBlur`, que desfoca o que está atrás. A web e o Photon desenham os mesmos pixels, então o brilho de um hero, um
disco da cor da marca derretido no fundo, fica igual no navegador e numa janela nativa:

```csharp
Stack(children: [
    Positioned(Box(new BoxStyle
    {
        Width = 320, Height = 320, CornerRadius = new(160), Background = brand, Opacity = 0.2f, Blur = 64,
    }), top: -128, end: -128),
    content,
])
```

- **O número é o desvio padrão de uma gaussiana em dp**, como no `filter: blur()` do CSS e no sigma do
  `ImageFilter.blur` do Flutter. O que é desenhado se espalha por cerca de três vezes isso.
- **O brilho passa dos limites da caixa** e não participa do layout. A `Opacity` da caixa o esmaece, e uma superfície em
  volta com `Clip = true` o recorta.
- **A transformação da caixa o escala**, com tudo o mais que a caixa desenha.
- **Ele desliza** com uma `Transition` que nomeia `StyleChannels.Filters`.

> **Limite.** O Photon desenha um desvio de até 375 pixels do dispositivo, e um maior como esse. Um `BackdropBlur` numa
> caixa dentro de uma desfocada não desenha nada ali, como dentro de uma caixa com `Opacity`.

## Uma decoração além da sua superfície

Um `Positioned` com deslocamentos negativos, ou posicionado com frações que o levam além do stack, não participa do layout
do `Stack` e pinta além das bordas dele. Colocado como o PRIMEIRO filho do stack, pinta atrás de todos os filhos seguintes
e acima do fundo da caixa em que o stack está, na web e no Photon. Uma superfície com `Clip = true` o recorta no seu
retângulo arredondado.

É assim que um campo de ladrilhos passa do canto de um cartão e esmaece dentro dele: o campo é o primeiro filho do stack,
o texto o segundo, e o cartão recorta o que passa da borda.

```csharp
Box(new BoxStyle { Background = surface, CornerRadius = new(20), Clip = true },
    Stack(children: [
        Positioned(OpacityMask(fade, field), top: -60, end: -60),   // atrás do texto, além do canto
        text,
    ]))
```

> **Diferença conhecida (#1954).** Sem `Clip`, a web pinta um excedente por cima dos vizinhos do stack e deixa que ele receba o
> ponteiro deles, enquanto o Photon pinta na ordem da árvore, então os vizinhos ficam por cima. Recorte a superfície, ou
> dê ao excedente um espaço próprio, até que a web siga o Photon.

## 2. A saída de emergência do HTML

A camada web de baixo nível (`eQuantic.UI.Web`) espelha o DOM 1:1. Todo `HtmlElement` expõe os
atributos que o browser tem:

```csharp
public abstract class HtmlElement : IComponent {
    /// <summary>Classes CSS cruas (separadas por espaço).</summary>
    public string? ClassName { get; set; }

    /// <summary>Estilos inline para valores dinâmicos (ex.: coordenadas, cores vindas do banco).</summary>
    public HtmlStyle? Style { get; set; }
}
```

Uma string num `HtmlStyle` é escrita como veio. A única coisa que o servidor muda é um `</` dentro de
um elemento style, que ele escreve `\3c /`, para que um valor nunca termine o elemento em que está. O
CSS lê isso como os mesmos dois caracteres dentro de uma string ou de um `url()`.

Esse contrato significa que a camada web **não impõe nenhum framework CSS**, ela renderiza atributos
HTML. O `DynamicElement` vai além e renderiza qualquer tag com quaisquer atributos. Classes CSS
padrão de qualquer folha de estilo funcionam nativamente:

```csharp
new DynamicElement("aside") { ClassName = "my-sidebar" }
```

### O que um campo mostra

Um `input` ou um `textarea` escrito pela escotilha mostra o seu `Value` por uma de duas regras, e quem
decide é o handler:

- **Com um handler de `input`** (`OnInput`, ou `"input"` em `CustomEvents`) e um `Value`, o campo mostra o
  `Value` que a página escreveu depois de cada render, tenha esse valor mudado desde o último render ou não:
  o que foi digitado e a página não guardou é substituído. Uma página que limpa um campo no mesmo render da
  digitação que o preencheu o vê vazio. Um `textarea` lê o seu `Value` do próprio texto. É a regra que um
  `TextEntry` com `onChanged` segue.
- **Sem um handler de `input`**, o campo guarda o que foi digitado. Um `Value` que muda entre renders é
  escrito no campo, e um que continua igual deixa o que foi digitado onde está, porque o atributo do DOM é
  só um valor padrão.

Um campo com handler e sem `Value` também guarda o que foi digitado: não há valor da página para mostrar.

---

## 3. Trazendo CSS externo

O framework publica exatamente **um** motor de estilo, o pipeline C# tipado acima. Não há framework
CSS embutido nem camada de adaptação: uma página que precisa de markup escrito à mão usa a saída de
emergência (`HtmlElement`/`DynamicElement` + `ClassName`), e qualquer folha de estilo que o app traga
(o CSS dele, um framework utilitário que ele mesmo constrói) é referenciada como em qualquer projeto
web:

```csharp
builder.Services.AddUI(options =>
{
    options.ConfigureHtmlShell(shell => shell.AddStylesheet("/css/app.css"));
});
```

O framework não gera nem processa esse CSS; é assunto do build do próprio app.

## 4. Papéis dos pacotes

| Pacote                  | Propósito                                                                        |
| :----------------------- | :----------------------------------------------------------------------------- |
| **eQuantic.UI.Primitives** | Estilos tipados, tokens de design, o vocabulário abstrato: a fonte da verdade do estilo. |
| **eQuantic.UI.Web**      | O realizador web + o motor de estilo atômico (`StyleAtomizer`) + a folha de estilo gerada., e a saída de escape espelho do DOM: `HtmlElement`, `ClassName`, `HtmlStyle`, `DynamicElement`. |
