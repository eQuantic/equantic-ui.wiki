# Componentes Write-Once (arquitetura compartilhada)

> 🌐 Esta página em: [English](WriteOnceComponents) · **Português** · [Español](WriteOnceComponents-es) · [Français](WriteOnceComponents-fr) · [Deutsch](WriteOnceComponents-de)

A promessa central da história multi-alvo do eQuantic.UI: **componentes são escritos uma vez, em C#,
contra um vocabulário abstrato, e realizados por alvo**: DOM + CSS no web, pixels de GPU através do
[Photon](Photon-pt-BR) no nativo. Não são "duas APIs parecidas", é literalmente a mesma classe.

> Esta página é a visão de arquitetura; o catálogo de componentes vive na página
> [Components](Components-pt-BR), e como se ESCREVE uma árvore (factories em vez de `new`, inclusive para
> os seus próprios componentes) em [Declarative Surface](DeclarativeSurface-pt-BR).

## As camadas

| Pacote | Papel | Depende de |
|---|---|---|
| `eQuantic.UI.Primitives` | A fundação compartilhada: cores, tokens de design, estilos tipados, **nós abstratos**, modelo de componente | nada (zero) |
| `eQuantic.UI.Components` | A biblioteca de componentes write-once | Primitives, Code (o motor do editor de código) |
| `eQuantic.UI.Web` | Realizer web: árvore abstrata → `HtmlElement`/DOM + CSS (SSR) + stylesheet gerado | só Primitives |
| `eQuantic.UI.Native.Components` | Realizer nativo: árvore abstrata → display list do Photon | Primitives, Engine, Framework |
| Runtime TS (`@equantic/runtime`) | Lowering client-side (hidratação) + módulos da biblioteca embarcados | nada |

## O vocabulário abstrato

Estrutura: `Box` (+`BoxStyle`: pintura, opacidade, transform, aspect-ratio, diffs de hover/focus),
`Row`/`Column` (flex com gap + `Wrap`/`RunGap`), `Grid` (+`GridTrack`, o gêmeo do CSS Grid),
`Stack`/`Positioned` (ordem z + `Layer`), `AdaptiveNode` (classes de tamanho de janela, zero
listeners), `LayoutBuilder` (um filho construído contra a própria caixa), `CustomMultiChildLayout`/`CustomSingleChildLayout` (o seu próprio layout, escrito em C#), `ScrollView` (+`Pinned`), `Overlay` (camada de viewport, flag `Modal`), `Anchored`
(painéis flutuantes: posicionamentos, scrim de toque-fora, `MatchAnchorWidth`, `OpenOnHover`).
Conteúdo: `Text` (papéis de tipo), `TextEntry`, `Icon` (curado + glifo de qualquer pack), `Image`,
`Spinner`, [`Markdown`](Markdown-pt-BR) (um documento renderizado como o design system),
[`Mermaid`](Mermaid-pt-BR) (diagramas desenhados por ele).
Interação e movimento: `Pressable` (contrato de alvo ≥48dp sob um dedo, 24dp sob um ponteiro), `Link` (âncoras reais no web, a costura
de navegação do host no nativo), `DragDismiss` (o gesto da folha), `LoopMotion`, `Presence`
(movimento de entrada/saída), `AnimatedBuilder` (um filho construído a partir de um valor que se move),
`Hero` (um elemento que voa entre duas telas).
Mais os tipos de valor (`EdgeInsets`, `SizeValue` Hug/Fill/Fixed/WindowMinus, `CornerRadii`, `ColorToken` em
pares claro/escuro, `StyleDiff`, `Transform2D`) e o modelo de componente (`StatelessComponent`,
`StatefulComponent` + `SetState`, `ComponentContext` sem modo).

**O estilo não tem um plano CSS.** Veja o engine de estilo atômico em
[DesignSystem](DesignSystem-pt-BR): cada declaração de estilo vira uma classe atômica deduplicada,
byte-idêntica entre SSR (C#) e hidratação (TS).

### Paridade de layout

*Desde **0.2.0-preview.6***  <!-- eq:since 0.2.0-preview.6 symbol="?" note="layout parity predates the first tag; no single symbol pins it" -->

A paridade de layout é um contrato: o engine flex em C# (nativo) e o flex do CSS (web) implementam a
mesma spec: `Flexible` distribuindo a sobra por peso, o contrato de truncamento (o texto encolhe até
a elipse antes de empurrar os irmãos), stretch preenchendo só o que é automático.

### Painéis responsivos: `Flexible` com uma base

`Flexible(child, flex, basis, shrink)` é o trio `flex: grow shrink basis` do CSS. A **base** é o
tamanho contra o qual um pai com wrap quebra linhas, e é o que torna um layout responsivo
expressável:

```csharp
var panes = Row(gap: Space.S4, wrap: true, width: SizeValue.Fill, children: [
    Flexible(EditorPane(), flex: 1, basis: 440),
    Flexible(PreviewPane(), flex: 1, basis: 380),
]);
```

Largo o bastante para as duas bases, os painéis dividem a linha e repartem a sobra por peso.
Estreito demais, cada um toma uma linha própria **e cresce para preenchê-la**, em vez de ficar em
440 com o resto da linha vazio. Essa segunda parte é uma passada de verdade, não efeito colateral da
quebra de linha: a sobra vai para quem cresce, por peso, e uma linha que transborda é retomada de
quem encolhe, ponderada pela base (como o CSS faz). A largura mínima de um Flexible é zero, como o
`min-width: 0` da web a faz, então um que encolhe passa do que o filho precisa e o filho transborda
dele, na web e no Photon.

Uma base `0`, o padrão, é nenhuma base: um filho com peso não contribui com nada próprio e é
dimensionado puramente pelo peso, o comportamento histórico. `shrink: 0` recusa devolver espaço,
então uma linha que não cabe quebra em vez de espremer.

#### Um peso zero não fica com parte nenhuma

*Desde **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="A flex weight is zero or more" src="src/eQuantic.UI.Primitives" -->

`flex: 0` é um peso como qualquer outro, e não fica com parte nenhuma da sobra: o filho mantém a sua
base, ou o seu próprio tamanho quando não tem uma. É o `flex: 0` do Flutter e o `flex-grow: 0` do
CSS, na web e no Photon. Uma imagem que começa em 540 e nunca cresce fica ao lado de um texto que
fica com o resto:

```csharp
var story = Row(gap: Space.S6, wrap: true, width: SizeValue.Fill, children: [
    Flexible(Picture(), flex: 0, basis: 540),
    Flexible(Story(), flex: 1, basis: 380),
]);
```

Um peso, uma base ou um shrink negativos são recusados onde são escritos, com uma
`ArgumentOutOfRangeException`, em vez de virarem um número que ninguém escreveu.

Um `Spacer` não tem filho que guarde um tamanho, então o seu peso é 1 ou mais, como o do Flutter:
`Spacer(0)` é recusado do mesmo jeito, e um espaço rígido é `Gap(dp)`.

### Construir um filho contra a própria caixa: `LayoutBuilder`, `BoxConstraints` e `ConstrainedBox`

*Desde **0.2.0-preview.73***  <!-- eq:since 0.2.0-preview.73 symbol="class LayoutBuilder" src="src/eQuantic.UI.Primitives" -->

`AdaptiveNode` responde pela classe de tamanho da JANELA. Um cartão com três colunas de largura numa janela larga é tão estreito quanto um celular, e a janela não consegue dizer isso. `LayoutBuilder(builder)` é o nó cujo filho é o que `builder` responde para os `BoxConstraints` da própria caixa:

```csharp
LayoutBuilder(constraints => constraints.MaxWidth >= 480
    ? Row(gap: Space.S4, children: [Flexible(Amount()), Flexible(Category())])
    : Column(gap: Space.S3, children: [Amount(), Category()]))
```

`BoxConstraints` é o espaço que uma caixa pode ocupar, o valor do Flutter no nome e na forma: `MinWidth`, `MaxWidth`, `MinHeight` e `MaxHeight`, e um máximo ilimitado é `float.PositiveInfinity`. `new BoxConstraints()` é `BoxConstraints.Unbounded` (é uma classe porque o padrão de um struct seria justo em 0×0). Oferece `Tight(size)`, `Loose(size)`, `IsTight`, `HasBoundedWidth`, `HasBoundedHeight`, `Biggest`, `Smallest`, `Constrain(size)`, `Enforce(parent)`, `Loosen()` e `Deflate(insets)`, e recusa um mínimo negativo, infinito ou NaN, ou um mínimo acima do máximo, com uma `ArgumentOutOfRangeException`.

A caixa preenche os dois eixos, como um `Box` com `Width` e `Height` em `Fill`. O builder recebe como máximo o tamanho que o pai decide em cada eixo, e um máximo ilimitado onde o tamanho da caixa fica para o que ela contém (uma coluna que calcula a altura pelos filhos, o eixo de um scroller). Os mínimos são zero, então o builder sempre pode receber um espaço mais estreito que o do filho que construiu por último.

No Photon o builder roda na passada de layout, como o do Flutter, e de novo só quando o espaço ou o nó muda; roda também sempre que o componente que o contém constrói de novo. Na web o servidor escreve a caixa VAZIA, porque não tem caixa para medir. Depois da hidratação o navegador mede o espaço que a caixa recebe, como se ela estivesse vazia, constrói o filho e constrói de novo quando o espaço muda. Os componentes sob um builder, portanto, não recebem dados do servidor, e o servidor não desenha nada sob um. Uma decisão que precise sair renderizada no servidor pertence à classe de tamanho da janela, que o `AdaptiveNode` serve. O e-mail recusa um `LayoutBuilder`.

`ConstrainedBox(constraints, child)` é o sentido oposto: APLICA um `BoxConstraints` que o autor tem em mãos. O filho recebe o espaço do pai, no máximo os máximos, e a caixa tem no mínimo os mínimos. Ela constrói um `Box` com esses limites, que seguem o CSS, onde um máximo declarado vence o esticamento do pai: num encaixe que estica além do máximo, a caixa tem a largura do máximo (o `enforce` do Flutter manteria a largura do encaixe).

```csharp
ConstrainedBox(BoxConstraints.Loose(new Size(320, 480)), child: Preview())
```

Use `LayoutBuilder` quando o filho precisa MUDAR com o espaço que recebe. Use `ConstrainedBox` quando o espaço já é conhecido e só precisa de limite. Use `AdaptiveNode` quando a escolha precisa estar na página que o servidor envia.

### Um valor que se anima: `AnimatedBuilder`

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class AnimatedBuilder" src="src/eQuantic.UI.Primitives" -->

Um anel de progresso cujo traço acompanha o progresso, um contador que rola até o total: o próprio desenho lê um valor que muda com o tempo. `AnimatedBuilder(value, builder)` é o nó cujo filho é o que `builder` responde para esse valor, quadro a quadro, a caminho de `value`:

```csharp
AnimatedBuilder(_progress, shown => Row(gap: Space.S3, cross: CrossAlign.Center, children: [
    Canvas(painter => DrawRing(painter, shown), width: 96, height: 96),
    Text($"{(int)(shown * 100)}%", TypeRole.Title),
]), motion: Motion.Enter, from: 0)
```

O builder recebe o valor em movimento rumo a `value`, na curva e pela duração de um `MotionSpec` (`motion:`, `Motion.State` por padrão). `from:` é o valor em que o nó chega; sem ele o nó chega em `value` e só se move quando uma construção posterior entrega outro. `repeat:` aceita `AnimationRepeat.None`, `Restart` ou `Reverse`, para um valor que se repete de `from` até `value`, como um spinner. `onEnd:` é avisado uma vez quando uma corrida chega ao repouso, depois do quadro que a desenhou; uma corrida que se repete nunca termina.

Uma construção que entrega outro `value` parte de onde o valor está, pela duração inteira do movimento, então um anel pressionado duas vezes nunca dá um salto. Uma construção que entrega o mesmo `value` não muda nada, e por isso o componente ao redor do nó pode construir de novo à vontade enquanto o valor se move. Um quadro reconstrói só o filho do builder, nunca o componente que contém o nó. O servidor desenha o filho para o valor de chegada, e o navegador o adota e segue dali. Com Reduzir Movimento ligado, o valor está em `value` de imediato, `from` é ignorado, uma corrida que se repete fica parada ali e `onEnd` é avisado nesse quadro.

Um valor é um número. Qualquer outra coisa se move por um progresso de 0 a 1 que o builder transforma no que desenha: a cor, o ângulo ou o caminho.

É o `TweenAnimationBuilder` do Flutter, com o nome que um desenvolvedor Flutter procura. Não há controller para criar, conduzir nem descartar: o nó guarda o alvo e o movimento, e o host mantém a corrida, escrita uma vez para a web e para o Photon. Também não há parâmetro `child:`. O Flutter o passa para que a parte que não muda não seja construída de novo a cada quadro, mas aqui o builder fecha sobre os nós que o componente já construiu, e um quadro nunca constrói o componente.

`Simulation` (`X`, `Dx` e `IsDone` num instante em segundos) e `CurveSimulation` (uma duração sobre uma `Curve`, com a sua repetição) são públicas, escritas uma vez em C# e iguais nos dois alvos, de modo que um app pode executar uma por conta própria.

### Dar vida a um filho em loop: `LoopMotion`

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="float phase = 0" src="src/eQuantic.UI.Primitives" -->

Um ponto ao vivo que pulsa, os pontos de um indicador de digitação, um brilho: o filho se move enquanto está na tela, e nada precisa iniciá-lo nem pará-lo. `LoopMotion(child, effect, from, to, durationMs)` repete o movimento do filho por um `LoopEffect`: `SlideX` o desloca por uma fração da própria largura, `Scale` o escala em torno do centro, e `Fade` define a opacidade da subárvore inteira, composta como um grupo só. `from` e `to` estão na unidade do efeito: `-0.35f` é 35% da largura para a esquerda, `1` é o filho no seu tamanho, `0` é transparente.

```csharp
// Um anel que cresce e se apaga em volta de um ponto ao vivo: dois efeitos são dois loops, um dentro do outro.
Stack(align: Alignment.Center, children: [
    LoopMotion(LoopMotion(Ring(), LoopEffect.Scale, 1, 2.2f, 1600, Curve.Decelerate, hideAtRest: true),
        LoopEffect.Fade, 0.6f, 0, 1600, Curve.Decelerate, hideAtRest: true),
    Dot(),
])

// Três pontos que se apagam à vez, a um terço de período um do outro.
Row(gap: Space.S1, children: [
    LoopMotion(Dot(), LoopEffect.Fade, 0.3f, 1, 900, repeat: AnimationRepeat.Reverse),
    LoopMotion(Dot(), LoopEffect.Fade, 0.3f, 1, 900, repeat: AnimationRepeat.Reverse, phase: 1f / 3),
    LoopMotion(Dot(), LoopEffect.Fade, 0.3f, 1, 900, repeat: AnimationRepeat.Reverse, phase: 2f / 3),
])
```

`curve:` é a `Curve` em que cada período se move, linear quando nenhuma é dada. `repeat:` é `AnimationRepeat.Restart`, que recomeça cada período a partir de `from`, ou `Reverse`, que volta; um loop nunca para, então `None` é recusado. `phase:` põe irmãos à vez: é quanto do período um loop está adiantado, no mínimo 0 e abaixo de 1. Dois efeitos ao mesmo tempo são dois loops, um dentro do outro.

Com o Reduzir Movimento ligado, um loop desenha o filho sem deslocar, sem escalar e opaco, ou não o desenha onde `hideAtRest: true` está definido, então o anel acima desaparece e o ponto fica.

O Photon lê o valor do loop da `CurveSimulation` que um `AnimatedBuilder` executa, no tempo do quadro. A web o transforma em keyframes CSS que o navegador executa fora da thread principal, com os próprios pontos de controle da curva como `cubic-bezier()`, a fase como um atraso negativo e `Reverse` como `alternate`, então os dois alvos desenham a mesma curva. Loops desenhados na mesma passada começam juntos na web, e um adicionado depois começa o seu próprio relógio lá, como qualquer animação CSS, enquanto o Photon executa todos os loops num só relógio.

É o que o Flutter monta com `ScaleTransition` e `FadeTransition` sobre um `AnimationController` que se repete, com um `Interval` para o escalonamento, e não há controller a criar nem a descartar.

### Um elemento que voa entre duas telas: `Hero`

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class Hero" src="src/eQuantic.UI.Primitives" -->

Uma fotografia pressionada numa lista abre uma página cujo cabeçalho é a mesma fotografia. Envolva as duas num `Hero` com a mesma tag, e a imagem voa da caixa de onde saiu para a caixa aonde chega, acima de tudo o que está na tela:

```csharp
// a lista, em /gallery
Link($"/gallery/{piece.Id}", Hero($"photo-{piece.Id}", Thumbnail(piece)))

// a página que ela abre, em /gallery/7
Hero($"photo-{piece.Id}", Photograph(piece), path: FlightPath.Arc)
```

As duas telas não precisam se conhecer. Uma navegação de página no navegador faz o voo, para a frente e para trás, e o mesmo faz qualquer build que mostre outra tela no lugar desta, na web e no Photon. A tag é um texto seu, um Hero por tela para cada tag. Uma tag de um lado só não voa, e dois Heroes de uma tela com a mesma tag também não, com um aviso em desenvolvimento que diz qual é a tag.

- `motion:` é a duração e a curva de um voo até este Hero. Sem ela, vale a do tema: [`IAppTheme.MotionRoles`](DesignSystem-pt-BR#o-movimento-de-um-tema).
- `path:` é o caminho da caixa. `FlightPath.Straight` é o padrão e `FlightPath.Arc` é o arco do Material. Escreva o seu com `new FlightPath((begin, end, t) => …)`, que responde um `Rect` e roda no navegador como o C# que você escreveu.
- `shuttle:` constrói o que voa, a cada frame. Ele recebe o `Progress`, o `Size` da caixa em voo e as duas imagens, `From` e `To`. Sem ele, voa a imagem do Hero que chega, escalada por igual nos dois eixos para cobrir a caixa e cortada nas bordas.
- `placeholder:` constrói o que fica no lugar do Hero até o voo pousar. Ele recebe o `Size` desse lugar e a imagem do filho. Sem ele, o espaço fica vazio.

Uma transição cruzada, sobre um fundo discreto:

```csharp
Hero(tag, Photograph(piece),
    shuttle: flight => Stack(width: SizeValue.Fill, height: SizeValue.Fill, children: [
        Positioned(flight.From, top: 0, end: 0, bottom: 0, start: 0),
        Positioned(Box(new BoxStyle { Width = SizeValue.Fill, Height = SizeValue.Fill, Opacity = (float)flight.Progress },
            flight.To), top: 0, end: 0, bottom: 0, start: 0),
    ]),
    placeholder: _ => Box(new BoxStyle { Width = SizeValue.Fill, Height = SizeValue.Fill, Background = context.Theme.SurfaceSubtle }))
```

Durante o voo, o filho que chega continua onde está, com o seu estado, o seu tamanho, o seu lugar na ordem de leitura e os seus toques: só a imagem está fora. Uma página que rola ou se move leva o voo junto, já que o destino é lido a cada frame. Uma nova navegação no meio do voo faz a imagem voltar de onde está, então um voltar pressionado logo em seguida a traz de volta sem salto. Um Hero dentro de outro voa na imagem do de fora, e sozinho quando o de fora não tem par.

Um Hero que fica na mesma posição da árvore é o mesmo Hero, e não voa aonde quer que a sua caixa vá. Quando um componente mostra uma tela ou a outra no mesmo lugar, dê uma `key` a cada tela.

Com Reduzir Movimento ligado nada voa: o Hero que chega aparece aos poucos no seu lugar, e nenhum dos dois builders é chamado. Um builder que lança é relatado como qualquer componente que falha, e a imagem voa sem ele.

É o `Hero` do Flutter, com `path` para `createRectTween`, `shuttle` para `flightShuttleBuilder` e `placeholder` para `placeholderBuilder`. O Flutter voa entre duas rotas do seu `Navigator`. Aqui não há navigator a consultar: qualquer build que troca duas telas voa.

### Dispor filhos com o seu próprio layout: `CustomMultiChildLayout` e `CustomSingleChildLayout`

Um layout que os outros nós não têm, uma grade masonry, um menu radial, uma linha do tempo cujos cartões se evitam, é um `CustomMultiChildLayout`. Cada filho é um `LayoutId(id, child)`, e o layout é um `MultiChildLayoutDelegate` que você escreve em C#, com os passos e os nomes do Flutter:

```csharp
sealed class Radial(float radius) : MultiChildLayoutDelegate
{
    public override void PerformLayout(Size size)
    {
        var count = 0;
        while (HasChild(count)) count++;
        var centre = new Point(size.Width / 2, size.Height / 2);
        for (var i = 0; i < count; i++)
        {
            var child = LayoutChild(i, BoxConstraints.Loose(size));
            var angle = 2 * MathF.PI * i / count - MathF.PI / 2;
            PositionChild(i, new Point(centre.X + radius * MathF.Cos(angle) - child.Width / 2,
                centre.Y + radius * MathF.Sin(angle) - child.Height / 2));
        }
    }
}

Box(new BoxStyle { Width = 240, Height = 240 }, CustomMultiChildLayout(new Radial(88),
    children: [.. actions.Select((action, i) => LayoutId(i, ActionButton(action)))]))
```

- `GetSize(constraints)` é o tamanho do nó antes de qualquer filho ser disposto, o maior que o espaço permite por padrão. `PerformLayout(size)` dispõe os filhos nele.
- `LayoutChild(id, constraints)` mede um filho como o conteúdo de uma caixa com esses limites e responde o tamanho dele: um filho que abraça o conteúdo tem o próprio tamanho dentro deles, e uma restrição justa é o tamanho exato. `PositionChild(id, offset)` o coloca, a partir do canto superior esquerdo do nó.
- Cada filho é disposto exatamente uma vez. Um filho disposto duas vezes, um id que nenhum filho tem, dois filhos com o mesmo id e um filho deixado de fora são recusados, cada um com uma mensagem que nomeia o id do filho, a mesma na web e no Photon, e um filho que não é um `LayoutId` é recusado ao ser adicionado. `HasChild(id)` permite tratar um filho que nem sempre está lá.
- `Layout(constraints)` roda os dois passos e responde o tamanho. Sobrescreva-o no lugar deles quando o tamanho segue os filhos, o que o delegate do Flutter não consegue: uma grade masonry dispõe os blocos e depois responde a altura da coluna mais alta.

```csharp
public override Size Layout(BoxConstraints constraints)
{
    var width = (constraints.MaxWidth - gap * (columns - 1)) / columns;
    var heights = new float[columns];
    for (var i = 0; HasChild(i); i++)
    {
        var into = Shortest(heights);
        var child = LayoutChild(i, new BoxConstraints(width, width, 0, float.PositiveInfinity));
        PositionChild(i, new Point(into * (width + gap), heights[into]));
        heights[into] += child.Height + gap;
    }
    return new Size(constraints.MaxWidth, MathF.Max(0, heights.Max() - gap));
}
```

O nó toma o seu espaço como um `LayoutBuilder` toma. O delegate recebe o tamanho que o pai decide em cada eixo que ele decide, e um máximo ilimitado onde o tamanho fica por conta do que o nó contém. O nó tem o tamanho do espaço num eixo que o pai decide, e o tamanho que o seu delegate respondeu num eixo dimensionado pelo conteúdo, que então precisa ser finito. Coloque um menu radial numa caixa do tamanho dele. Uma grade masonry numa coluna toma a largura da coluna e a altura dela própria.

`CustomSingleChildLayout(delegate, child)` é a forma de um filho só, com um `SingleChildLayoutDelegate`: `GetSize`, `GetConstraintsForChild` e `GetPositionForChild(size, childSize)`, com os padrões do Flutter (o maior que o espaço permite, o próprio espaço, a origem).

No Photon o delegate roda na passada de layout, como o do Flutter. No navegador o seu delegate roda como C# transpilado, logo depois do layout do próprio navegador. O servidor escreve os filhos, então o conteúdo e os dados de servidor deles estão na página, com a caixa escondida até o navegador colocá-los. O navegador os dispõe de novo sempre que o espaço ou o tamanho de um filho muda. Um leitor de tela alcança os filhos na ordem deles em `children`, onde quer que o delegate os coloque. O e-mail recusa os dois nós.

## Como a mesma classe alcança os dois alvos

**Nativo**: o `PhotonHost` expande `Build()` inline durante o layout e o realizer emite comandos de
desenho.

**Web, servidor (SSR)**: o `WebRealizer` desce a árvore para `HtmlElement`s. Cores viram
`light-dark(#l, #d)` para o DOM ficar livre de modo (troca de tema = `color-scheme`). Uma página
desenhada com a válvula de escape do DOM (`HtmlElement`, em `eQuantic.UI.Web`) pode embutir
subárvores write-once pela ponte `VisualNodeComponent`, e um `StatefulComponent` de Primitives com
`[Page]` é uma **página inteira** (o servidor faz a ponte automaticamente).

**Web, cliente**: o eqc (o compilador C#→JS) transpila as mesmas fontes; o lowering do runtime
(`lowerVisualNode`) espelha o WebRealizer **regra por regra**, e a paridade de hidratação é garantida
por strings de estilo cross-pinadas byte a byte afirmadas nas suítes C# e TS.

## Uma falha, uma subárvore

Todo alvo expande um componente pela MESMA costura, e essa costura é uma fronteira: se o `Build`
lançar, a subárvore do componente que falhou é substituída por uma superfície contida e tudo em volta
continua renderizando. Uma página que não tem pai para contê-la carrega a mesma fronteira na própria
costura de render, então uma página quebrada vira um painel, nunca um documento em branco.

|                 | um throw sem fronteira               | com a fronteira                           |
| --------------- | ------------------------------------ | ----------------------------------------- |
| Servidor (SSR)  | 500 para a requisição inteira        | 200, painel no lugar da subárvore         |
| Browser         | o mount lança, a raiz nunca é escrita| painel, irmãos interativos                |
| Janela (Photon) | nenhum frame chega                   | painel, o app segue apresentando          |

O painel é construído com o **vocabulário**, então é a mesma superfície numa página e numa janela.
Em desenvolvimento ele nomeia o componente e cita o que foi lançado; em produção diz apenas que uma
seção não pôde ser exibida, porque uma mensagem de exceção é escrita para quem escreveu o código e
pode citar um id, um caminho ou uma query. De qualquer forma a falha chega ao log do host pelo
`Report` do `ComponentBoundary` da árvore, um por árvore: o servidor mantém um por pedido, e um host
Photon um para a sua janela (`PhotonHost.Boundary`). Uma fronteira que só engole troca um crash
barulhento por um silencioso. Desde a 0.2.0-preview.49 toda janela Photon reporta por omissão (o seu
logger se tiver um, stderr caso contrário), e `PhotonApplication.ContainedReport`, definido antes de
`Run`, manda-o para outro lugar.

Nada é lembrado. Um componente que para de lançar (uma nova tentativa, novas props, um hot reload)
simplesmente constrói de novo na próxima passada.

O CONTRATO do próprio componente não é uma falha de render e não pertence aqui: declare-o onde o erro
é escrito (`init => field = value.Count > 3 ? throw … : value`), para que o autor receba uma exceção
na linha que errou em vez de um painel vermelho uma vez por frame.

### Um componente que constrói a si mesmo

*Desde **0.2.0-preview.55***  <!-- eq:since 0.2.0-preview.55 symbol="ExpandContained" src="src/eQuantic.UI.Primitives/Contracts/ComponentBoundary.cs" -->

Um componente cujo `Build` devolve ele mesmo, ou dois que devolvem um ao outro, é contido do mesmo
jeito. Todo realizador expande o que o `Build` devolveu, então um ciclo voltaria ao `Build` até
estourar a pilha, e o .NET não deixa ninguém capturar um `StackOverflowException`: a requisição, o
frame ou a janela iriam junto. Por isso a costura conta a profundidade de aninhamento dos componentes,
e depois de 64 trata o percurso como um que nunca termina: o mesmo painel, a mesma entrada no
`Contained` da fronteira, o mesmo relatório. Uma árvore finita aninhada mais fundo que isso parece
idêntica vista de dentro, por isso o painel diz o que observou (um componente ainda construindo
componentes depois de 64 expansões) em vez de chamar aquilo de ciclo.

Vale também onde um host constrói a árvore antes de desenhá-la, como o servidor faz em toda página e o
navegador em todo render: um componente que constrói a si mesmo, ou uma caixa em volta de si, custa ali
também só a própria subárvore e é relatado uma vez: o desenho segue as posições que a árvore
construiu, no servidor e no navegador como numa janela, então uma página assim não derruba o processo
do servidor nem congela a aba do navegador.

## A biblioteca é fornecida pelo runtime

Os módulos transpilados de `eQuantic.UI.Components` viajam **com o runtime, como módulos do seu conjunto**,
pinados byte a byte na CI contra a saída viva do eqc. O `runtime.js` é só o núcleo: uma página importa um
componente da entrada do conjunto que o manifesto do runtime nomeia (`@equantic/runtime/<Entry>.js`), e assim
baixa o módulo de um componente quando o seu grafo de módulos chega a ele, e nunca de outro modo. Componentes
write-once escritos pelo usuário não precisam de fiação: vivem no app e fluem pela varredura normal
de páginas (o eqc detecta as formas de componente de Primitives, incluindo stateful com `SetState`
direto).

## Gerado, nunca escrito à mão

Todo valor do design system no cliente é **gerado da fonte única em C#** e pinado byte a byte:

- `PhotonCssGenerator` → o stylesheet normativo (custom properties, classes de papel de tipo,
  elevação, movimento).
- `DesignSystemTsGenerator` → `design-system.generated.ts` (tokens, tema, tabela de tamanhos do
  Button).
- `IconTsGenerator` → `icons.generated.ts` (dados de path dos glifos, do `IconRegistry` em C#).

Veja [DesignSystem](DesignSystem-pt-BR).

## A biblioteca: uma biblioteca, escrita uma vez

Existe exatamente UMA biblioteca de componentes. Botões, cartões, inputs, navegação, overlays,
listas, o `ListView` com reciclagem, a grade `Spreadsheet`, o editor de código. O catálogo completo,
agrupado e descrito, está na página [Components](Components-pt-BR).

Cada componente vem com pins do realizer web, goldens nativos (claro+escuro), fixtures transpiladas
pinadas executadas no vitest, e o showroom vivo (`/` e `/shared` no DefaultUIDashboard: SSR +
identidade de hidratação + interação verificados de ponta a ponta pela suíte Playwright). Sistemas
que acompanham a biblioteca: o sistema de movimento por transição de estado (entrada/saída de
`Presence`), o pipeline de ponteiro (hover, arrastar-para-dispensar com slop/cancel/glide), o
compositor de scroll (fixação real do `Pinned`) e os overlays ancorados.

## Um link dentro de uma frase

*Desde **0.2.0-preview.13***  <!-- eq:since 0.2.0-preview.13 symbol="string? Destination { get; init; }" src="src/eQuantic.UI.Primitives" -->

`TextRun.Destination`, porque um link no meio de um parágrafo não tem outro lugar para morar:

```csharp
new Text("", TypeRole.BodyM)
{
    Spans =
    [
        new TextRun("Leia o "),
        new TextRun("guia inicial") { Destination = "/docs/start", Weight = FontWeight.SemiBold },
        new TextRun("."),
    ],
}
```

Um `Link` em volta do `Text` inteiro faz o parágrafo todo virar um link. Uma `Row` de `Text`s quebra
entre **runs** em vez de entre palavras, então uma frase com três spans de código quebra nos spans,
que é justamente por que ênfase mista precisa ser um `Text` com `Spans`. Entre esses dois, um link no
meio da frase seria inexpressável, e para prosa isso é a maioria dos parágrafos.

Um run também pode ter TAMANHO diferente da prosa em volta: `StyleOverride` no run, a mesma válvula
de escape que `Text.StyleOverride` é. Código inline em 13,5 dentro de um parágrafo 16 é o caso, e o
run mantém a caixa de linha do parágrafo: definir a própria altura de linha abriria um vão acima e
abaixo: isso é uma linha, não um run. *Desde 0.2.0-preview.15.*

Um `Text` em si nunca é inline: na web ele é um bloco onde quer que esteja, com a própria caixa de
linha na altura de linha que o seu estilo de tipo diz (*desde 0.2.0-preview.61*). Como um span inline
dentro de um `Box` com padding ele ficava na linha da caixa, cujo strut é a fonte do corpo da
página, e um rótulo 10/15 numa pílula saía com 26,5px de altura onde as partes somam 21. Como bloco
ele pega a largura que o pai dá, como o `Text` do Flutter faz sob uma largura justa, então o
alinhamento dele se lê ao longo dessa largura. Uma frase é um `Text` com `Spans`: vários `Text`s
dentro de um `HtmlElement` ocupam uma linha cada.

A FORMA é universal: um `NSAttributedString` da Apple carrega um atributo `.link` num intervalo, um
`Spannable` do Android carrega um `URLSpan`. Um link inline é um run com um atributo em todo lugar, e
não pode ser um nó separado, porque um nó separado é o que quebra a linha.

O NOME segue a mesma regra. A Apple diz `link`, o Android diz `URLSpan`, o HTML diz `href`, então
`href` é a palavra de um alvo, e a camada abstrata não fala a língua de nenhum alvo (`Pressable`, não
"Button"). É `Destination` tanto em `Link` quanto em `TextRun`: o que o valor É, que é uma rota ou uma
URL, numa palavra que nenhum dos três alvos possui.

> **`Spans` é realizado no web hoje.** O Photon realiza `Link` (coleta as regiões do link e faz
> hit-test nelas, entregando o destino à costura de navegação do shell) mas não o destino por RUN,
> então um parágrafo com links inline desenha lá como o texto dele, sem link. O que falta é
> hit-testing por run, não significado.

## A rota em que uma página está

*Desde **0.2.0-preview.13***  <!-- eq:since 0.2.0-preview.13 symbol="class RouteValues" -->

Uma página em `/docs/{slug}` lê o slug do próprio contexto:

```csharp
[Page("/docs/{slug}")]
public sealed class DocPage : StatelessComponent, IServerPrefetch
{
    private Doc? _doc;

    [ServerOnly]
    public async Task PrefetchAsync(IServiceProvider services, CancellationToken cancellationToken)
        => _doc = await services.GetRequiredService<IDocs>()
            .FindAsync(services.GetRequiredService<RouteValues>().Param("slug"), cancellationToken);

    public override VisualNode Build(ComponentContext context) =>
        Text(_doc?.Title ?? "Not found", TypeRole.Heading);
}
```

- `context.Route.Param("slug")` no `Build`, `services.GetRequiredService<RouteValues>().Param("slug")`
  num prefetch (que roda antes de existir um contexto, e recebe os serviços da requisição).
- Uma navegação que mantém o tipo de página reconstrói os componentes que leram a rota, e nenhum outro.
- `context.Route.Query("page")` para a query string.
- Nunca nulo; um nome sem correspondência responde `null`.

O `IHttpContextAccessor` também funciona, e custa à página justamente o que a torna write-once: um
componente que conhece o ASP.NET é um componente que não roda no Photon. Ler um parâmetro de rota é a
coisa mais ordinária que uma página faz, e se o jeito de fazer isso é específico do web, então
"write-once" vale para o visual e não para a página.

A rota é armada **antes** do prefetch, e essa é a parte que importa: uma página em `/docs/{slug}`
carrega *pelo* slug, então uma rota que chega depois do prefetch chega depois da única pergunta que
ela existia para responder.

Por requisição, num `AsyncLocal` como todo valor por requisição, porque o SSR renderiza requisições
concorrentes sobre instâncias compartilhadas, e um slug guardado num campo entregaria o documento de
um visitante a outro.

## Entrando na árvore, e saindo dela

*Desde **0.2.0-preview.13***  <!-- eq:since 0.2.0-preview.13 symbol="protected virtual void OnMount()" src="src/eQuantic.UI.Primitives" -->

```csharp
public sealed class LiveRates : StatefulComponent
{
    private IDisposable? _subscription;
    private NetworkState _network;

    protected override void OnMount() =>
        _subscription = _status.Subscribe(state => SetState(() => _network = state));

    protected override void OnUnmount() => _subscription?.Dispose();

    public override VisualNode Build(ComponentContext context) => …;
}
```

Um construtor não pode ser o lugar de carregar estado guardado, assinar um dispositivo ou iniciar uma
requisição: o build de um pai faz instâncias **novas** a cada vez e a posição do componente mantém a retida, então
qualquer coisa que um construtor inicie é iniciada de novo para uma instância que é jogada fora. O
`OnMount` roda uma vez, na instância que fica.

O `OnUnmount` veio junto, e não depois, porque sem o segundo todo mount é um vazamento.

Quatro coisas que vale saber:

- **Entregue quando o frame termina**, não no meio do build. Um hook rodando dentro do build roda
  enquanto o próprio pai ainda está construindo, então um `SetState` dali mutaria uma árvore no meio
  da produção.
- **O que sai desmonta antes de o que entra montar**: a ordem que permite dois componentes
  compartilharem um recurso exclusivo durante uma troca.
- **Não significa "os pixels existem".** O Photon não tem DOM de onde ler geometria, então um hook que
  prometesse isso não poderia ser write-once. Significa: este componente está na árvore, o build dele
  está prestes a ser mostrado, e um `SetState` daqui agenda o próximo frame em vez de brigar com o
  atual.
- **Um frame mostra o que um `SetState` disse.** Um frame constrói os componentes que um `SetState`
  marcou, então um campo mudado sem um só aparece quando outra coisa reconstrói o componente dele, em
  qualquer alvo (*Desde 0.2.0-preview.64* no Photon).

A RAIZ de uma página não tem pai para montá-la: no Photon ela é uma posição como as outras e monta
quando o primeiro frame termina, e na web a base a monta no mount/hydrate.

## Shells adaptativos

Os shells dos templates ([Primeiros Passos](GettingStarted-pt-BR#começar-de-uma-forma-em-vez-de-uma-página-em-branco)) mudam de layout com a janela, e essa é a tese write-once aplicada ao primeiro arquivo que um app tem.

Um template por fator de forma negaria a tese write-once no primeiro arquivo que a pessoa abre, então
isto é, em vez disso, um CHOICE do `dotnet new` sobre os dois templates. A forma vive em UM arquivo,
o `AppShell`, e nada mais o nomeia: no nativo o `Program.cs` diz `UseRoot<AppShell>()` seja qual for
a escolha; na web um shell é um componente comum que toda página compõe, então ele ganha uma factory
gerada como qualquer outro e uma página escreve `AppShell("/", …)`. Trocar de forma depois é um
arquivo, nunca o ponto de entrada.

As metades adaptativas não carregam listener: o `AdaptiveNode` guarda as duas árvores, o servidor
escreve as duas atrás de media queries (a certa já está na tela no primeiro paint, antes de qualquer
JavaScript rodar) e, depois que a página hidrata, o browser mantém a que cabe na janela, como o Photon
dispõe só essa: um controle está no documento uma vez, e a metade que a janela esconde não roda
(*Desde 0.2.0-preview.71*). Uma janela que cruza o limiar desenha a outra metade. Como uma página
servida ainda MONTA as duas metades enquanto hidrata, o que estiver nas duas roda duas vezes, uma
instância de componente em dois lugares, então cada metade constrói os próprios nós, e um shell
mantém a página e o cabeçalho fora das metades e adapta só a navegação em volta deles. A página fica
então na árvore uma vez, no mesmo lugar em qualquer largura. Uma tela que precisa ficar dentro das
duas metades mantém o estado entre elas com uma `GlobalKey`, como fazem os shells nativos `tabs` e
`drawer` (veja [Componentes write-once](WriteOnceComponents-pt-BR#uma-posição-que-se-move-globalkey)).

## Uma posição que se move: `GlobalKey`

*Desde **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="class GlobalKey" src="src/eQuantic.UI.Primitives" -->

```csharp
public sealed class AppShell : StatefulComponent
{
    private readonly GlobalKey _screen = new("screen");

    public override VisualNode Build(ComponentContext context)
    {
        var phone = Column(children: [new ActivityScreen { GlobalKey = _screen }]);
        var wide = Row(children: [NavigationRail(Destinations, 0), new ActivityScreen { GlobalKey = _screen }]);
        return AdaptiveNode(phone, expanded: wide);
    }
}
```

Um componente mantém o estado enquanto o mesmo tipo está na mesma posição. Uma tela construída nas duas metades
de um `AdaptiveNode` está em duas posições, então uma janela que cruza o limiar (um telefone indo para a
paisagem) a recomeça. Uma `GlobalKey` faz dela uma posição só: colocada sob outro pai no mesmo frame, a
posição vai junto, com todo componente com estado abaixo dela, e nada desmonta nem monta por causa da mudança.
É a `GlobalKey` do Flutter, e funciona do mesmo jeito no Photon e no browser.

- **A identidade é a instância.** Crie a chave uma vez, em um campo do componente que constrói a árvore, e
  entregue a mesma instância ao nó em cada build. Uma chave criada dentro de `Build` é uma chave nova a cada
  frame.
- **Uma posição por vez.** Uma chave colocada em duas posições no mesmo frame preenche as duas, recomeça uma
  delas e avisa em desenvolvimento. Uma página servida que guarda todas as metades de um nó adaptativo
  enquanto hidrata é a exceção: a posição de cada metade é só dela até o browser manter uma.
- **O que se move lê onde pousa.** Um componente abaixo da chave lê o valor do `InheritedComponent` acima do
  novo lugar dele e recebe `OnDependenciesChanged`.
- **Nenhuma chave é necessária entre duas metades do mesmo tipo.** Quando as duas metades são o mesmo
  componente, o que está na tela mantém a posição ao cruzar o limiar por conta própria.

## Um valor para uma subárvore

*Desde **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="abstract class InheritedComponent" src="src/eQuantic.UI.Primitives" -->

```csharp
public sealed class Basket(int count, VisualNode child) : InheritedComponent(child)
{
    public int Count { get; } = count;

    protected override bool UpdateShouldNotify(InheritedComponent old) => ((Basket)old).Count != Count;
}

public sealed class BasketBadge : StatelessComponent
{
    public override VisualNode Build(ComponentContext context) =>
        Text($"{context.DependOn<Basket>()?.Count ?? 0}", TypeRole.BodyM);
}
```

Uma página que guarda um valor lido por toda a sua subárvore não o repassa por cada construtor no
caminho: ela coloca um `InheritedComponent` sobre a subárvore, e um componente em qualquer ponto
abaixo lê o mais próximo com `context.DependOn<T>()`. Quando a página constrói de novo e coloca um
valor cujo `UpdateShouldNotify` responde true, os componentes que o leram constroem de novo no mesmo
frame, e a subárvore entre eles não. `context.Find<T>()` lê um valor uma vez, e não constrói de novo
quando ele muda. Um `StatefulComponent` ouve a mudança em `OnDependenciesChanged()`, antes de
construir.

- Mantenha o filho do valor construído uma vez (um campo do estado da página): um filho construído de
  novo a cada build é uma subárvore nova, e constrói tudo o que contém.
- No Photon um componente lê o tema, a densidade e a escala de texto do mesmo jeito, então uma troca
  de densidade constrói o que lê a densidade, e nada mais.
- Na web e no servidor um componente os lê do mesmo jeito, no navegador também, e uma navegação que
  mantém o tipo de página constrói o que leu a rota (`context.Route`) e nada mais. Um e-mail é
  construído sem árvore, e suas buscas respondem null.
- `new Theme(value, child)` entrega outro tema à sua subárvore: um componente abaixo dele lê esse tema em
  `context.Theme`, um componente ao lado lê o do app, e um tema novo constrói o que o leu. As fontes
  do texto abaixo dele seguem o tema da subárvore em todos os alvos, como a seção a seguir diz. O
  tamanho de um papel, a cor padrão de um texto e uma cor que um alvo escolhe sozinho para um nó (o
  texto de um campo, um cursor, a sombra de uma elevação) ainda seguem o tema do app.

### Uma seção com as suas próprias fontes

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="EffectiveTypeStyle.Resolve(this eQuantic.UI.Primitives.TextEntry! entry, eQuantic.UI.Primitives.IAppTheme! theme, eQuantic.UI.Primitives.IAppTheme! faces)" src="src/eQuantic.UI.Primitives" -->

Uma parte da tela que se lê em outra tipografia se envolve num tema que nomeia as suas fontes,
`TextFamily` para o texto e `MonoFamily` para o código. Todo texto abaixo dele, o seu código e os
componentes construídos dentro dele (um `CodeBlock`, uma `Spreadsheet`, as linhas de uma lista) se
leem nessas fontes na web, no Photon e num e-mail, e nenhum componente recebe uma fonte como
argumento. Um componente que mede texto, um editor de código posicionando o cursor, mede na fonte em
que desenha.

```csharp
public sealed class PricingTheme(IAppTheme inner) : IAppTheme
{
    public FontFamily? TextFamily => new("Fraunces");
    public FontFamily? MonoFamily => new("Victor Mono");
    // …the rest delegates to inner
}

// in a component's Build
new Theme(new PricingTheme(context.Theme),
    Column(gap: Space.S3, children: [
        Text("Pricing", TypeRole.Heading),
        Text("dotnet add package eQuantic.UI", TypeRole.Caption, mono: true)]))
```

- Um texto ou um papel que nomeia uma família própria a mantém.
- Uma família que traz arquivos é declarada pela página que a usa: nomeá-la no tema da seção basta, e
  uma página que não alcança a seção não declara nada.
- O tema mais próximo vence, então uma seção dentro de uma seção lê no tema de dentro. Um tema que não
  nomeia `TextFamily` define a fonte da plataforma.
- Nada muda onde uma seção nomeia as fontes do próprio app: a saída é a que ela tinha sem o `Theme`.
- Uma ponte desenhada num tema próprio (`new VisualNodeComponent(node, brand)`) é uma seção assim na web, como no
  Photon: onde as fontes do tema dela diferem das da página, a raiz dela as carrega e o texto é composto e medido
  nelas. Uma ponte sem tema próprio é desenhada no tema da página.

## Testar uma árvore sem servidor

Um componente é um valor, então afirmar sobre o que ele renderiza custa um assert, não um processo. O
realizer web é público e os próprios testes do framework usam exatamente isto:

```csharp
using eQuantic.UI.Primitives;
using eQuantic.UI.Web;

var html = HtmlRenderer.RenderNode(
    WebRealizer.Lower(new PriceTag(1999), PhotonTheme.Instance).Render());

html.Should().Contain("R$ 19,99");
```

Três passos, porque cada um faz uma coisa: `Lower(node, theme)` realiza a árvore, `.Render()`
transforma o elemento realizado num `HtmlNode`, e `HtmlRenderer.RenderNode(...)` escreve esse nó como
markup. Parar no `.Render()` te dá o nó, o que é útil quando a afirmação é sobre estrutura (`.Tag`,
`.Attributes`) e não sobre texto, que é o que a maioria dos testes do próprio framework quer. Sem um
sink de estilo, os estilos ficam inline, que é o que se quer num teste: a forma de classe atômica é
para a página, e afirmar sobre um hash de conteúdo é afirmar sobre um artefato de build.

Duas coisas que isso compra além de velocidade. Um teste pode renderizar o MESMO nó nos dois
realizers e comparar o que cada um fez com ele, que é como o contrato de paridade de layout é
mantido. E um componente que lança é pego pela fronteira, então uma subárvore quebrada falha o
próprio assert em vez de levar a suíte junto.
