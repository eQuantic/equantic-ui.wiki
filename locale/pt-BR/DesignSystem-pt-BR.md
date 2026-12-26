# Photon Design System

> 🌐 Esta página em: [English](DesignSystem) · **Português** · [Español](DesignSystem-es) · [Français](DesignSystem-fr) · [Deutsch](DesignSystem-de)

O design system por trás dos [componentes write-once](WriteOnceComponents-pt-BR): uma especificação
completa de tokens/componentes (preservada no repositório em
`docs/design/Photon-Design-System.dc.html`, a fonte da verdade) implementada como **tokens C#
tipados** em `eQuantic.UI.Primitives` e consumida por todos os alvos de realização.

## Camadas de tokens

- **Cores**: toda cor é um `ColorToken` par claro/escuro; componentes nunca guardam cores cruas.
- **Cores de dados**: com que um gráfico desenha os dados também vive no tema — `IAppTheme.Data`, uma `DataPalette` de oito posições de série fixas, uma rampa sequencial, um par divergente, os degraus de estado e um cinza de desênfase, auditada por `PaletteAudit` (veja [Styling](Styling-pt-BR)).
  Variantes interativas resolvem cinco sub-tokens (`Base`, `OnBase`, `Pressed`, que é um token real e não
  uma sobreposição, `Subtle`, `OnSubtle`). Desabilitado não é uma cor: é um grupo com 38% de
  opacidade.
- **Escala tipográfica**: dirigida por papéis (`Display` … `BodyM`, `Caption`, `Label`) com clamps
  de Dynamic Type por papel, mais a **ponta densa** onde todo chrome de desktop vive: `TitleSmall`
  (15/700, o degrau entre `Label` 13 e `Title` 20), `LabelSmall` (11, para trilhos de status,
  leituras de inspetor, legendas de espécime) e `Overline` (10/800, com tracking, a sobrancelha em
  maiúsculas acima de um grupo). Uma escala que para em 12dp é uma escala de toque; uma sidebar,
  uma toolbar e uma barra de status vivem todas abaixo dela, e sem esses degraus cada uma sai um
  quinto grande demais. Um estilo também carrega sua **face**: `TypeStyle.Mono` seleciona a
  monoespaçada (a do próprio sistema, SF Mono num Mac), e `TypeStyle.Italic` o corte inclinado
  (desde a 0.2.0-preview.28 é um EIXO, então negrito itálico e código itálico existem os dois), que
  o medidor, o rasterizador e o cache de raster honram porque já chaveiam pelo estilo.
- **Caixas de linha seguem o tamanho**: `TypeStyle.WithSize(size)` escala a altura de linha na
  mesma proporção (o `line-height` sem unidade do CSS), e `TypeStyle.OfSize(size, weight)` deriva
  uma no 1.25× tipográfico. Remendar só o tamanho deixa um glifo maior na caixa antiga, e é assim
  que uma descendente termina fora da linha dela.
- **Um tamanho pode seguir a janela** (*desde 0.2.0-preview.61*):
  `TypeStyle.WithFluidSize(min, percentOfWindow, max)` é o `clamp(34px, 4.2vw, 54px)` do CSS, um
  título que cresce com a janela entre um piso e um teto em vez de saltar a cada classe de janela. A
  web escreve o clamp e uma altura de linha sem unidade, o Photon resolve o tamanho pela janela
  contra a qual faz o layout (`TypeStyle.AtWindow`), e um alvo que não conhece janela (um e-mail)
  usa o teto, que é o que `Size` guarda. Um tamanho dado com `WithSize` volta a ser um tamanho em dp.
  Vale para um parágrafo ou um papel: um `TextRun` só leva o tamanho do seu override, então uma run
  fluida fica no teto, e uma run que deve crescer com a janela cresce com o seu parágrafo.

  ```csharp
  var display = context.Theme.Type(TypeRole.Display).WithSize(40).WithFluidSize(34, 4.2f, 54);
  Text("Escolha o seu distrito.", styleOverride: display, headingLevel: 1);
  ```
- **Espaçamento** (`Space.S1`–`S16`, os passos da escala `Spacing` do tema, base 4dp, pertencente ao gap, margem não existe), **raio**
  (`Radius.Xs`–`Full`, clampado pelo engine), **tamanhos de ícone** (os quatro do Photon,
  `IconSize`: 16/20/24/32), **toque** (contrato de alvo ≥48dp sob um dedo, um piso de 24dp sob um ponteiro), **elevação** (uma sombra
  analítica por nó), **movimento** (durações + curvas + mola).

## Densidade: o mesmo botão, 32dp sob um polegar e 26dp sob um mouse

`Density` (`Comfortable` | `Compact`) é uma propriedade do **alvo**, nunca do local da chamada: um
app nunca pede um botão menor no Mac; o Mac é que pede um app mais denso. É a densidade do Material
e o control size da Apple, e é o que mantém UMA árvore honesta num telefone e num desktop.

`Sizing.Height`, `PaddingX`, `LabelSize` e `HitTarget` resolvem por ela (Small 32→26, Medium 40→32,
Large 48→40, XLarge 56→48), e a escada de seleção também (`SwitchWidth`/`SwitchHeight`/
`SwitchThumb`/`SwitchTravel`, `SelectionBox`, `RadioDot`). Sob um ponteiro o **alvo de toque para
de inflar**: o mínimo de 48dp é um contrato de dedo, e numa toolbar de botões de 26dp aquelas
margens invisíveis se sobreporiam umas às outras. Ele guarda um piso no lugar,
`Touch.MinPointerTarget` (24dp), o mínimo que o WCAG 2.2 SC 2.5.8 pede de um alvo: os degraus
Compact já passam dele e não crescem, e uma Checkbox ou um Radio sem rótulo, uma caixa de 20dp, é um
alvo de 24 × 24. No web a folga fica por baixo do conteúdo do próprio controle, então um botão
mantém o seu hover e um controle dentro de um Pressable mantém os seus próprios hits, também quando
o filho do controle não desenha caixa própria (um `InView`, um `Adaptive`, uma `Image` clara e
escura): as primeiras coisas abaixo dele que desenham uma são erguidas acima da folga (*desde
0.2.0-preview.61*).

Ela chega aos componentes por `ComponentContext.Density`, a mesma porta pela qual o tema chega,
então nenhuma assinatura de `Build` mudou. Quem decide é o alvo: o shell do macOS diz `Compact`; o
boot do web lê `(pointer: fine)`.

### O servidor renderiza na densidade do browser

*Desde **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="DENSITY_COOKIE" src="src/eQuantic.UI.Runtime" -->

O servidor não vê o ponteiro, então o browser conta a ele: o runtime deixa a densidade que o seu
ponteiro pede num cookie de sessão (`eq-density`), e todo pedido seguinte da sessão é montado nela,
desde o primeiro byte. A página diz em que densidade foi montada, e a hidratação baixa nessa, então
adota a marcação servida como ela é. No primeiro pedido de uma sessão o servidor ainda não sabe e
monta `Comfortable`; sob um mouse a página inteira passa então a `Compact` de uma vez, logo depois da
hidratação.

O cookie guarda um fato de exibição sobre o aparelho e some quando o browser fecha; não há nada a
configurar.

> **A escada vive na camada de tokens, sempre.** Um componente nunca guarda uma cópia privada da
> própria tabela de tamanhos, porque uma cópia não consegue seguir a densidade que o alvo pede.
> `Sizing.Avatar(size)` e os degraus de seleção existem para que quem chama leia o mesmo número que
> o componente desenha.

## As configurações da pessoa: modo, contraste, menos movimento e tamanho do texto

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="record SystemSettings" src="src/eQuantic.UI.Primitives" -->

Uma pessoa diz quatro coisas ao seu sistema que um app deve respeitar, e o vocabulário as guarda como um único registro, `SystemSettings`: `Mode` (claro ou escuro), `Contrast` (um `ContrastLevel`), `ReducedMotion` e `TypeScale` (o tamanho de texto da pessoa: o fator pelo qual cresce o texto de corpo da plataforma, 1 no padrão, nunca 0 ou menos, e o tamanho que a própria plataforma dá a um texto). Todo membro é `required`, então um shell ou uma ferramenta que monta um host e deixa um de fora não compila, e não existe registro padrão. Os nomes são os do vocabulário, nunca os de uma plataforma: `ReducedMotion` é Reduzir Movimento nos sistemas da Apple, "Remover animações" no Android, os efeitos de animação no Windows e `prefers-reduced-motion` num navegador.

Um app não escreve nada para elas. Um token de cor resolve com o modo e o contraste quando o frame é pintado, todo papel de texto cresce como o seu estilo declara ([Como um papel cresce](#como-um-papel-cresce-com-o-tamanho-de-texto-da-pessoa)), e as transições e os loops do próprio SDK descansam com menos movimento. O que cada shell do Photon lê da sua plataforma está em [Photon](Photon-pt-BR#o-que-um-app-photon-segue-do-sistema).

### Um componente pede menos movimento

Um componente que avança sozinho (um relógio, um carrossel) lê `context.ReducedMotion` onde lê a densidade, e descansa quando é verdadeiro:

```csharp
public override VisualNode Build(ComponentContext context)
{
    _resting = context.ReducedMotion;            // o tick não faz nada enquanto o último build leu true
    var step = _resting ? 0 : _step;             // e a tela desenha o seu passo em repouso
    // ...
}
```

É `false` no servidor, que não pode saber a configuração da pessoa, a resposta do navegador na web depois que a página hidratou, e a do sistema no Photon. Uma página hidrata com o movimento como o servidor o escreveu e depois se ajusta à resposta do navegador num único render, como faz com a densidade. Quando a resposta muda, todo componente que a leu é construído de novo (um stateful ouve `OnDependenciesChanged` primeiro) e um componente que não leu nada não é. Uma mudança do contraste não constrói componente algum, e uma mudança do modo constrói só o que [mostra o modo](#um-componente-mostra-o-modo): uma cor é um token, resolvido quando o frame é pintado.

A web pergunta ao navegador uma vez só: o runtime guarda uma única consulta e segue o seu evento de mudança, então quem liga a configuração com uma página aberta a vê descansar na hora.

### Como um papel cresce com o tamanho de texto da pessoa

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="struct TypeScaling" src="src/eQuantic.UI.Primitives" -->

Um `TypeStyle` declara como cresce, em `Scaling`, então um papel, o estilo de um slot de componente e um estilo escrito onde é usado crescem cada um como o seu autor disse. Ele toma o lugar do teto único, `TypeStyle.MaxScale`. Há três formas, e um quarto nome para o caso que não cresce:

| `TypeScaling` | Qual é o tamanho no tamanho de texto da pessoa |
|---|---|
| `Platform` | O que a própria plataforma dá a um texto desse tamanho, com a caixa de linha e o tracking na proporção do estilo. É o que um estilo tem quando não declara nada. |
| `Linear(growth, ceiling)` | `size × min(ceiling, 1 + growth × (s − 1))`, onde `s` é o fator do tamanho de texto da pessoa, nunca lido abaixo de 0,5. A caixa de linha cresce junto e o tracking não muda. Sem teto, não há teto. |
| `Stops(…)` | Um tamanho e uma caixa de linha em cada fator de uma tabela, uma reta entre dois, e os valores das pontas fora delas. O tracking mantém a proporção. |
| `Fixed` | `Linear(0, 1)`: o tamanho do próprio estilo em qualquer tamanho de texto. |

```csharp
// Grows a third as fast as the text size, and stops at 1.15 times its size.
var hero = new TypeStyle(34, 40, FontWeight.ExtraBold, -0.4f, TypeScaling.Linear(0.3f, 1.15f));
Text("R$ 1.240", styleOverride: hero);

// Set at 11dp at every text size.
var legal = new TypeStyle(11, 14, FontWeight.Regular, 0, TypeScaling.Fixed);
```

O `PhotonTheme` declara um crescimento e um teto para cada papel: Display 0,3 e 1,15, Heading 0,5 e 1,4, Title e TitleSmall 0,8 e 1,6, BodyL, BodyM, Label, Caption e LabelSmall 1 e 2, Overline 0,6 e 1,4. O `MaterialTheme` declara `Platform` em todos os papéis, pois o Material declara a sua tipografia em pixels escalados e cada plataforma os faz crescer a seu modo.

**Uma tabela de paradas** é como a Apple declara um estilo: um tamanho e um leading em cada um de doze tamanhos de texto, e o leading não é a proporção do tamanho. Este é o Body da Apple como um papel:

```csharp
public sealed class AppleBodyTheme(IAppTheme inner) : IAppTheme
{
    private static readonly TypeStyle Body = new TypeStyle(17, 22, FontWeight.Regular, 0, TypeScaling.Platform).WithStops(
        new(14f / 17, 14, 19), new(15f / 17, 15, 20), new(16f / 17, 16, 21), new(1, 17, 22),
        new(19f / 17, 19, 24), new(21f / 17, 21, 26), new(23f / 17, 23, 29), new(28f / 17, 28, 34),
        new(33f / 17, 33, 40), new(40f / 17, 40, 48), new(47f / 17, 47, 56), new(53f / 17, 53, 62));

    public TypeStyle Type(TypeRole role) => role == TypeRole.BodyL ? Body : inner.Type(role);
    // …the rest delegates to inner
}
```

`WithStops` tira o tamanho e a caixa de linha do estilo da parada no fator 1, e uma tabela sem essa parada é recusada. Também é recusada uma cujos fatores não sobem estritamente, ou cujos tamanhos ou caixas de linha diminuem. `WithSize` é como se redimensiona um estilo desses: ele escala a tabela junto com o tamanho, enquanto `with { Size = … }` deixa a tabela como estava. `WithFluidSize` recusa um estilo que cresce por paradas. Um crescimento é no máximo 2, e `TypeStyle.OfSize` recebe o `scaling` sem valor padrão, então cada chamada diz como o seu estilo cresce. Um papel que precisa ser o Body da Apple declara a tabela: num iPhone no maior tamanho de acessibilidade, `Platform` põe um texto de 17 em 48, onde o Body da Apple é 53.

`ScaledSize`, `ScaledLineHeight` e `ScaledTracking` recebem o `TypeScale` do frame e são a única resolução pela qual todo alvo dimensiona o texto. Calculam em precisão simples e não arredondam a nenhum degrau. Um tamanho que segue a janela cresce nas duas pontas, cada uma como o scaling do estilo faz crescer um tamanho desses dp, e o meio segue a janela (`AtWindow(windowWidth, typeScale)`). Os serviços de texto do Photon ainda não desenham o tracking (#2584).

### A página segue o tamanho de texto do browser

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="struct TypeCss" src="src/eQuantic.UI.Web" -->

A web escreve todo tamanho que um estilo define como função de um único comprimento, `var(--eq-rem)`, que a folha de estilos do tema declara como `1rem`: um produto para `Platform`, um `clamp()` para `Linear` e uma soma de rampas para `Stops`. A caixa de linha cresce junto, o browser calcula sem script, e o app não escreve nada.

- **O tamanho de fonte do próprio browser** move todo texto, em qualquer browser. Um CSS do próprio app que muda o tamanho da raiz, como `html { font-size: 62.5% }`, leva junto todo texto do SDK, então deixe o tamanho da raiz como está.
- **O tamanho de texto do sistema** chega à página onde o browser o oferece. O documento servido leva `<meta name="text-scale" content="scale">`, que o Chrome lê a partir do 146. Um Chrome mais antigo no Android o ignora.
- **O Safari no iOS** tira a unidade do estilo Body do sistema: sob uma regra que vale só no iOS, o body usa `font: -apple-system-body` e a raiz fica em 16px. Por isso, num iPhone, um texto que não declara tamanho próprio tem 17px no tamanho de texto padrão, e `em` o acompanha, enquanto `rem` não se move.
- **Firefox e Safari no desktop** não oferecem como ler o tamanho de texto do sistema, então a página segue só o tamanho de fonte do browser.

Um componente que calcula geometria a partir de um estilo (a linha de um bloco de código) lê o tamanho de texto no browser depois que a página hidratou: o servidor montou a página em 1. Um email escreve cada tamanho em `px`, pois uma mensagem não tem tamanho de texto para ler. Um layout que não cabe num tamanho de texto grande transborda até que as linhas possam empilhar (#2479).

### Um componente mostra o modo

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="ThemeMode AppMode" src="src/eQuantic.UI.Primitives" -->

Um seletor de claro e escuro mostra em qual dos dois o app está. Ele lê `context.AppMode` e pede outro ao `IThemeController`:

```csharp
public sealed class ThemeSwitch(IThemeController? theme = null) : StatelessComponent
{
    public override VisualNode Build(ComponentContext context) =>
        SegmentedControl(["Light", "Dark"], context.AppMode == ThemeMode.Dark ? 1 : 0,
            picked => theme?.Apply(picked == 1 ? ThemeMode.Dark : ThemeMode.Light));
}
```

`AppMode` é a escolha do próprio app enquanto ele tem uma, e a do sistema quando não tem. Quando ele muda, quem quer que o tenha mudado (este seletor, outra parte do app, o sistema da pessoa), os componentes que o leram são construídos de novo e nada mais é. O seletor não guarda campo próprio e não assina nada.

`theme.Apply(null)` encerra a escolha do app e volta a seguir o sistema, que é o que um terceiro segmento, "Sistema", pede. Um modo que o app aplicou vale até o app aplicar outro, em todo alvo: o sistema passar do dia para a noite não o retira.

O servidor desenha uma página que segue o sistema com `AppMode` claro, pois não enxerga o sistema da pessoa. A página hidrata como foi servida e se ajusta à resposta do navegador num único render.

**Nunca escolha uma cor por ele.** Um `ColorToken` guarda os dois modos e cada alvo o resolve onde pinta. Na web, uma mudança do modo repinta a página sem build algum, então uma cor escolhida num build seria a do outro modo até algo construir o componente de novo. Nenhum componente que o SDK entrega lê `AppMode`.

## Fidelidade à spec é testada, não desejada

- Valores de token são pinados, e **o contraste é recalculado nos testes** para cada par afirmado,
  duas vezes: a razão do WCAG 2 e o contraste de luminosidade do APCA (Lc 75 para texto de corpo,
  60 para texto atenuado, links e rótulos, 15 para a borda de um campo), nos dois temas. O APCA é
  a razão de os preenchimentos da paleta escura serem mais claros, com texto escuro por cima.
- As próprias páginas do design system são mantidas contra o SDK: um número impresso numa página
  é comparado com o seu token, o estado de cada bloco vem da API pública, e todo token público
  está publicado em `docs/design/tokens.json` ou nomeado como isento.
- Métricas de componente vêm das tabelas da spec (ex.: a tabela de tamanhos do Button: alturas
  32/40/48/56) e são afirmadas em todos os eixos: pins do realizer web em C#, imagens golden
  nativas (claro + escuro), execução de fixture transpilada no vitest.
- As regras do resolvedor de estilo vivem em C# neutro de alvo: as cores de cada variante, as
  derivadas Outline/Ghost/Link incluídas, vêm de `IAppTheme.Colors(variant)`, e o `Button` escrito
  uma vez só deriva delas os preenchimentos de pressed e de hover (uma variante preenchida troca Base
  por Pressed na mesma forma, Outline e Ghost ficam com `SurfaceSubtle`).

## A regra "gerado, nunca escrito à mão"

Artefatos client-side que carregam **valores** do design system são gerados da fonte única em C# e
pinados byte a byte na CI (um desvio falha o build; fluxos por variável de ambiente regeneram):

| Artefato | Gerador | Regenerar com |
|---|---|---|
| Stylesheet normativo (custom properties, `.eq-type-*`, `.eq-elevation-*`, vars de motion) | `PhotonCssGenerator` | (função pura, testada por valor) |
| `design-system.generated.ts` (tokens, objeto de tema, tabela de tamanhos do Button) | `DesignSystemTsGenerator` | `EQ_UPDATE_DESIGN_TS=1` |
| `icons.generated.ts` (dados de path dos glifos) | `IconTsGenerator` | `EQ_UPDATE_ICONS_TS=1` |
| Módulos de componente transpilados embarcados | saída viva do eqc | `EQ_UPDATE_TRANSPILED=1` |

A mesma regra sustenta a hidratação: o SSR (realizer C#) e o lowering do cliente (TS) são mantidos
byte-idênticos por literais cross-pinadas nas duas suítes de teste.

## Pipeline de ícones

Um enum `Icons` curado (23 glifos e crescendo: `Menu`, o gatilho de navegação do shell compacto,
chegou na 0.2.0-preview.26) com os dados de path vivendo **uma vez** no `IconRegistry` em C#
(máscaras alpha de path única 24×24): o web emite `<svg fill="currentColor">` inline (o tom monta
no token de cor exatamente como o texto faz), o lado TS consome o módulo gerado, e o futuro atlas
de glifos nativo rasteriza do mesmo registro. Outline ↔ preenchido são glifos distintos; ícones
ignoram Dynamic Type.

## Estilo sem CSS: o engine atômico

A autoria é 100% C# tipado (`BoxStyle`, `StyleDiff`, tokens), e não existe um plano CSS. Três leis
governam a realização web:

1. **Uma semântica**: o mesmo vocabulário de estilo dirige valores dp no Photon e CSS no web.
2. **Sem teto de expressividade**: Wrap, Grid, AspectRatio, AlignSelf, Opacity de grupo,
   Transform2D estático, diffs de estado Hover/Focus, adaptatividade por classe de tamanho de
   janela (`AdaptiveNode`), Pinned, Layer, scroll nos dois eixos.
3. **Sem reescrita por construção**: toda declaração regular desce para UMA classe atômica
   deduplicada (`eq-` + hash FNV-1a de `prop:valor`, depois de um sublinhado quando o hash começa
   por `vc`, `vm` ou `vx`, que nomeiam os braços de um `AdaptiveNode`); cores de tema referenciam
   `var(--eq-color-*)`; o SSR junta as regras da página num único `<style id="eq-atomic">` que o
   cliente **adota por identidade** (hidratação = igualdade de classe, garantida de ponta a ponta
   pelo teste e2e de identidade). ~118 regras / 4,8 KB cobriram o showroom inteiro.
   O que todo nó de um tipo declara igual é antes uma classe do tipo, escrita uma vez na folha de
   estilo do tema: `eq-box` em cada Box, Row e Column (border-box, e um alvo do ponteiro), `eq-press`
   em cada pressable (o botão do navegador desfeito), então o markup de uma página não as repete em
   cada elemento.

Pseudo-estados descem para regras atômicas de pseudo-variante (`:hover`/`:focus-visible`, zero JS);
classes de tamanho para classes fixas com media gate. O `StyleAtomizer` em C# e o
`style-atomizer.ts` em TS são gêmeos byte-idênticos (fixture cross-pinada).

## Tema = fornecer um `IAppTheme`

Uma interface (cores como pares `ColorToken` claro/escuro, papéis de tipo, escala de forma, specs
de elevação, opacidade de desabilitado, e o documento em volta dos componentes: veja
[O documento é do tema](#o-documento-é-do-tema)), selecionada via `AddUI(...).UseTheme(...)` e
transportada do SSR para o cliente.

**Trocar claro/escuro em tempo de execução é um SERVIÇO**: `IThemeController`
é tomado por construtor como qualquer capacidade, e o componente nunca aprende qual alvo respondeu. O
runner nativo repinta a janela contra a outra paleta; o browser vira uma declaração `color-scheme`
(a paleta web inteira é autorada como pares `light-dark()`, então a troca constrói só o que
[mostra o modo](#um-componente-mostra-o-modo)).
`ITextClipboard` é oferecido do mesmo jeito para o botão de copiar de uma página. Duas
implementações acompanham: **PhotonTheme** (o padrão) e **MaterialTheme** (Material 3 de verdade:
baseline `MaterialTheme.Instance` ou cor dinâmica `FromSeed(cor)` via um port CAM16/HCT validado
contra os valores do Google). A forma é dirigida pelo tema; a mesma árvore de componentes se
rebrandiza com uma linha.

### Níveis de contraste

*Desde **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="enum ContrastLevel" src="src/eQuantic.UI.Primitives" -->

Quem aumenta o contraste do sistema recebe uma paleta um degrau mais forte, e a app não escreve nada
para isso. A configuração do sistema é a entrada, como é para claro e escuro: Aumentar Contraste no
iOS e no macOS, o nível de contraste no Android 14 em diante, e `prefers-contrast: more` no
navegador. Os temas de alto contraste do Windows trocam a paleta inteira pela do sistema, e são um
pedido à parte.

Todo `ColorToken` resolve em dois eixos, `token.Resolve(ThemeMode, ContrastLevel)`, e um tema diz
no que um token se torna em `ContrastLevel.More` com `WithMore`:

```csharp
public ColorToken TextMuted { get; } =
    new ColorToken(light, dark).WithMore(moreLight, moreDark);
```

Um token sem par More resolve para o seu par Standard, então um tema que nunca ouviu falar de níveis
de contraste pinta igual nos dois. O PhotonTheme traz a paleta More do handoff: um nível APCA acima
(texto Muted 60 → 75, Secondary 75 → 90, rótulos sobre preenchimentos e Subtles 60 → 75,
BorderStrong 15 → 30), nunca abaixo das metas WCAG 2, e os testes dele rodam uma vez por nível. Na
web as variáveis de cor do tema são declaradas de novo sob `@media (prefers-contrast: more)`, então
toda classe atômica acompanha sem classe própria. O Photon resolve cada token com o nível na pintura.

Um token do próprio app sobe do mesmo jeito, declare o tema um par More ou não. A web
escreve um token com par More com os dois pares, cada um atrás de um interruptor que a mesma
consulta vira, então um texto, uma borda ou um ladrilho tingido por ele pinta as cores More na web
como no Photon.

#### Um nível do meio

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="WithMedium" src="src/eQuantic.UI.Primitives" -->

`ContrastLevel` tem três membros: `Standard`, `Medium` e `More`. Uma linguagem que define um nível do
meio, o contraste médio do Material, declara um par para ele com `WithMedium`, ao lado de `WithMore`:

```csharp
public ColorToken Outline { get; } =
    new ColorToken(light, dark)
        .WithMedium(mediumLight, mediumDark)
        .WithMore(moreLight, moreDark);
```

Cada chamada declara um nível e deixa o outro como estava, então as duas chamadas dão o mesmo token em
qualquer ordem. Um token guarda os pares como foram declarados, uma perna igual à sua perna Standard
incluída: "igual no Medium e no Standard, e mais forte no More" é um token que um tema pode declarar.

Um nível que um token não declara responde o mais próximo que ele declara:

| Nível lido | O token responde |
|---|---|
| `Medium` | o seu par Medium, senão o seu par More, senão o seu par Standard |
| `More` | o seu par More, senão o seu par Medium, senão o seu par Standard |

Assim, um tema que declara só More o pinta no Medium, e um token que declara só Medium o mantém no
More: quem pede o máximo de contraste nunca recebe menos que no nível abaixo. Dois tokens são iguais
quando pintam igual, então um par Medium declarado igual ao par More não muda nada, e `WithOpacity`,
`MidpointWith` e os tons de referência derivam os três níveis. Os números de `ContrastLevel` são a
ordem em que os níveis chegaram (`Medium` é 2), nunca uma ordem de contraste: não compare níveis com
`<` ou `>`.

Qual configuração seleciona qual nível:

| Alvo | `Standard` | `Medium` | `More` |
|---|---|---|---|
| Android 14 em diante | o nível de contraste abaixo de 1/3 | a partir de 1/3 | a partir de 2/3 |
| iOS e macOS | Aumentar Contraste desligado | nunca: a Apple define dois níveis | Aumentar Contraste ligado |
| Windows | sem tema de contraste | nunca | um tema de contraste |
| A web | `prefers-contrast` não é `more` | nunca: nenhum navegador informa um nível do meio | `prefers-contrast: more` |

O número do Android vai de -1 a 1, e as configurações dele gravam 0, 0,5 e 1, que selecionam os três
níveis. O Android anterior ao 14 é `Standard`. Os limiares são os que o Material Components para
Android aplica para escolher entre as três paletas de um tema. Uma página num navegador de um celular
ajustado ao nível do meio pinta `Standard`, onde um app Photon no mesmo celular pinta `Medium`, porque
nenhuma API entrega o número à página. O PhotonTheme não declara par Medium: a linguagem dele define
dois níveis, então o Medium dele é o More. O `MaterialTheme` ainda não declara nenhum acima do Standard.

### Slots do tema

*Desde **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="record ControlsTheme" src="src/eQuantic.UI.Primitives" -->

O que faz um controle parecer ele mesmo é o tema que diz, por slots: um record por família de
componentes, todo membro opcional. `Controls` é a escada que todo controle com tamanho lê (altura,
padding horizontal e tamanho do rótulo por tamanho e densidade, e o espaço, o ícone e o raio por
tamanho), e `Button` guarda a escada do próprio botão e os valores que ele lê em vez de constantes (a largura
mínima, o peso e o espaçamento do rótulo, a largura e a cor do contorno, o padding de um link, e o
preenchimento das variantes outline e ghost sob o ponteiro ou ao pressionar).

Um controle pega cada valor do slot da sua família, depois do `Controls` do tema, depois do seu
próprio padrão, na densidade do alvo. Então um tema que muda a altura de um controle médio muda
todos os controles médios de uma vez:

```csharp
builder.Services.AddUI(ui => ui.UseTheme(PhotonTheme.Instance.With(
    controls: new ControlsTheme
    {
        Height = new DensityLadder
        {
            Comfortable = new SizeLadder { Medium = 44 },
            Compact = new SizeLadder { Medium = 36 },
        },
    })));
```

Um degrau deixado de fora fica com o do design system: `With` sobrepõe cada slot que recebe ao do
próprio tema, membro a membro, então nomear um valor mantém todos os outros que o design system
definiu, as escadas aninhadas incluídas. Ele repassa todos os outros membros do tema, os padrões incluídos, enquanto um tema embrulhado à mão repassa só
os membros que declara. Os slots chegam ao navegador com o resto do tema, então uma página os mantém
depois de hidratar. O PhotonTheme os preenche com os tamanhos do próprio design system, e o Button do
MaterialTheme é o botão comum do Material 3.

#### O estilo próprio de um componente

*Desde **0.2.0-preview.75***  <!-- eq:since 0.2.0-preview.75 symbol="ButtonTheme? style = null" src="src/eQuantic.UI.Components" -->

Um componente também recebe o registro do slot da sua família como `style:`, sobreposto ao slot do tema
membro a membro: o que ele nomeia vence, e o que deixa nulo é do slot, depois da escada e do padrão. É o
primeiro passo da ordem, para uma instância, onde `With` é para um tema inteiro:

```csharp
Button("Delete", Variant.Outline, style: new ButtonTheme { MinWidth = 120 })
Checkbox(accepted, onChanged, "I agree", style: new SelectionControlsTheme { Box = new DensityPair { Comfortable = 24 } })
Dialog("Delete the report?", "It goes for good.", actions, style: new ModalTheme { DialogMaxWidth = 480 })
```

Os botões (`Button` e `FormSubmit` com `ButtonTheme`, `IconButton` com `IconButtonTheme`), os chips
(`ChipTheme`), os controles de seleção (`Checkbox`, `RadioGroup`, `Switch` e `Slider` com
`SelectionControlsTheme`) e o progresso (`ProgressBar`, `PullToRefresh` e `Skeleton` com `ProgressTheme`)
o recebem, na web e no Photon igualmente.

O mesmo vale para os selos (`Avatar`, `Badge` e `EmptyState` com `BadgeTheme`), os avisos (`Banner`, `Toast`
e `CookieConsent` com `NoticeTheme`), as superfícies (`Dialog`, `BottomSheet` e `Drawer` com `ModalTheme`) e os
menus (`Menu`, `ContextMenu`, `Popover` e `Tooltip` com `MenuTheme`). Um avatar dimensionado pelo seu próprio
estilo move o divisor da linha de lista que ele abre.

#### Os slots dos controles de formulário

*Desde **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="record IconButtonTheme" src="src/eQuantic.UI.Primitives" -->

Os controles de formulário têm um slot por família, lido na mesma ordem:

| Slot | Estiliza |
|---|---|
| `IconButton` | IconButton: a escala do glifo, a forma, o contorno, e o preenchimento e a cor dos tipos discretos |
| `Input` | TextInput, SearchField, Select, TimePicker: espaçamentos, a borda em repouso e com foco, os cantos, os preenchimentos, o tipo do rótulo e da ajuda, e o painel de um seletor e as suas linhas |
| `SelectionControls` | Checkbox, RadioGroup, Switch, Slider: a caixa, o ponto, o trilho e o botão do switch, o trilho e o polegar do slider |
| `Segmented` | SegmentedControl, Stepper: a borda interna, o trilho e o seu contorno, o segmento escolhido, a borda e os glifos do stepper |
| `Chip` | Chip: espaçamento, rótulo, canto, preenchimento, o contorno de um chip de filtro não escolhido e a borda quando escolhido |

Um controle de seleção varia só com a densidade, então os seus tamanhos são um `DensityPair`, com um
lado confortável e um compacto. O tamanho de um glifo também é do slot, em dp. Uma
cor que o controle tira da sua variante continua da variante; o slot guarda as que o próprio controle
escolheu.

```csharp
ui.UseTheme(PhotonTheme.Instance.With(
    selectionControls: new SelectionControlsTheme
    {
        Box = new DensityPair { Comfortable = 24, Compact = 20 },
    }));
```

O MaterialTheme preenche os cinco com as especificações de componente do Material 3: um campo de texto
de 56dp, um checkbox de 18dp, um switch de 52 por 32 e um chip de 32dp com canto pequeno.

#### Os slots das superfícies

*Desde **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="record ModalTheme" src="src/eQuantic.UI.Primitives" -->

As superfícies, os menus, os avisos, o progresso e os cards têm slots próprios: `Modal` (o Dialog, o
BottomSheet e o Drawer), `Menu` (o Popover, o Menu e o Tooltip), `Notice` (o Toast, o Banner e o card de
consentimento de cookies), `Progress` (o ProgressBar, o PullToRefresh e o Skeleton) e `Card`. Cada um
guarda o que os seus componentes leem em vez de constantes, a largura máxima e os espaçamentos de um
diálogo, elevações, formas e cores, enquanto o que é comportamento (o limiar de um puxão, uma duração)
continua do componente. O PhotonTheme os preenche com os tamanhos do próprio design
system, e o MaterialTheme com as especificações de componentes do Material 3.

Uma cor que um dos papéis do tema já dá, como o texto de um tooltip ou de um toast, fica nula nos dois
temas, então um tema que recolore o papel recolore também o componente.

```csharp
ui.UseTheme(PhotonTheme.Instance.With(modal: new ModalTheme { DialogMaxWidth = 560 }));
```

#### Os slots da navegação e das coleções

*Desde **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="record NavigationTheme" src="src/eQuantic.UI.Primitives" -->

A navegação e as coleções leem os seus do mesmo jeito. `Navigation` guarda a aparência das abas, da
barra e do trilho de navegação, da barra do app, do breadcrumb, da paginação e do indicador de página,
`List` a do item de lista, do divisor, do acordeão e da linha deslizante, `Table` a das duas tabelas,
`Badge` a do badge, do avatar e do estado vazio, e `Calendar` a do calendário e do seletor de data: os
tamanhos, paddings, espaços, bordas e o tipo do rótulo, e as cores que cada um escolhe. Uma cor que
uma variante dá continua sendo da variante. O PhotonTheme deixa nula a cor que é um dos seus papéis,
incluindo o contorno e o preenchimento discreto do Button: o componente lê o papel ele mesmo, então um
tema que recolore o papel recolore o componente. O estilo do documento renderizado também é um slot,
`Markdown` (veja [Markdown](Markdown-pt-BR)), e também a aparência de um item que uma lista ordenável
carrega, `Sortable` (veja [Components](Components-pt-BR)). O MaterialTheme preenche Navigation, List, Badge e
Calendar com as especificações do Material 3: uma barra de navegação de 80dp com indicadores de 64 por
32, uma barra superior de 64dp, itens de lista de 56dp, um badge pequeno de 6dp e dias de 40dp.

### O visual inteiro de uma parte e as receitas de um botão

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="record PartStyle" src="src/eQuantic.UI.Primitives" -->

Um `PartStyle` declara o visual inteiro de uma parte de um componente em um só valor. Todo membro é opcional.

| Membro | O que declara |
|---|---|
| `Padding`, `Background`, `Foreground`, `Border`, `CornerRadius`, `Elevation`, `Shadows`, `Opacity`, `Transition` | a caixa da parte, como o `BoxStyle`, com cada cor um `ThemeColor`, o preenchimento um `ThemeBrush` e a borda um `ThemeBorder` |
| `Shape` | um degrau da escala de formas do tema; `CornerRadius` vence |
| `Role`, `Type`, `IconSize` | o tipo e o tamanho de ícone do que a parte contém |
| `Hover`, `Focus`, `Pressed`, `Disabled` | um `PartDiff`: o que esse estado muda no preenchimento, na tinta, no contorno, na elevação, nas sombras e na opacidade |

`PartStyle.Merge(under, over)` põe um visual sobre outro membro a membro, cada diff também. Um visual que nomeia um
`Role` e nenhum `Type` descarta o `Type` que está embaixo, e um que nomeia um `Shape` e nenhum `CornerRadius`
descarta os cantos que estão embaixo. `ApplyTo(box, theme, variant, disabled)` põe um visual
sobre um `BoxStyle`: o que o visual declara vence, e o que ele deixa nulo continua o da caixa. Um componente seu
desenha uma parte do mesmo jeito:

```csharp
var card = new PartStyle
{
    Background = ColorRole.Surface,
    Border = new ThemeBorder(1, ColorRole.Border),
    Shape = ShapeScale.Medium,
    Hover = new PartDiff { Border = new ThemeBorder(1, ColorRole.BorderStrong) },
};

return Box(card.ApplyTo(new BoxStyle { Padding = EdgeInsets.All(Space.S4) }, context.Theme), Text("Total"));
```

#### Uma cor que nomeia um papel

Um `ThemeColor` é uma cor própria (um `ColorToken`), um papel do tema (`ColorRole`) ou nenhuma cor:

```csharp
ThemeColor fill = ColorRole.Base;                                    // the fill of the variant being drawn
ThemeColor outline = ColorRole.BorderStrong;                         // a role of the theme
ThemeColor primary = ThemeColor.Of(ColorRole.Base, Variant.Primary); // a role of a variant it names
ThemeColor tint = ColorRole.TextPrimary.WithOpacity(0.1f);           // a role at an opacity
ThemeColor hovered = ColorRole.OnBase.WithOpacity(0.08f).Over(ColorRole.Base); // a layer over a fill
ThemeColor brand = new ColorToken(Color.FromRgb(0x1B, 0x5E, 0x4B), Color.FromRgb(0x9C, 0xCB, 0xAB)); // a literal
ThemeColor none = ThemeColor.None;                                   // no colour
```

`ColorRole` tem um membro para cada cor do `IAppTheme` e para cada membro das cores de uma variante (`Base`,
`OnBase`, `Pressed`, `Subtle`, `OnSubtle`, `Hover`), com o mesmo nome. A cor é lida do tema em vigor onde o
componente é construído, então um tema que muda a cor de um papel muda todo visual que o nomeia, inclusive um `Theme`
em volta de parte de uma tela. `ThemeColor.None` retira o que um visual embaixo declara em repouso ou desabilitado, e
um lado de uma `Border` cuja cor é `ThemeColor.None` não é lado nenhum. Dentro do diff de um `Hover`, um `Focus` ou um
`Pressed`, `None` deixa o visual de repouso, menos numa `Border`: a borda do diff substitui a borda inteira, então uma
sem cor tira o contorno naquele estado.

#### Um preenchimento que é um pincel

O `Background` de um visual, em repouso e em um `PartDiff`, é um `ThemeBrush`: um [pincel](Styling-pt-BR#o-preenchimento-de-uma-caixa-é-um-pincel) cujas
cores são `ThemeColor`s. Um `ThemeColor`, um `ColorRole` e um `ColorToken` convertem em um preenchimento de uma cor,
e um `Brush` em um gradiente ou uma arte nos tokens do próprio tema. `ThemeBrush.Of(shape, colors…)` é um pincel com
as cores lidas do tema: um `ThemeColor` para cada cor com que a forma pinta, na ordem em que `Brush.Colors` as lista,
e outra contagem é recusada. `ThemeBrush.None` declara nenhum preenchimento.

```csharp
var sheen = Brush.Linear(GradientDirection.ToRight, theme.Surface, theme.Surface);   // only its shape is used

var card = new PartStyle
{
    Background = ThemeBrush.Of(sheen, ColorRole.Surface, ColorRole.SurfaceSubtle),   // a gradient of two roles
};
```

As cores são resolvidas onde o componente é construído, então o gradiente acompanha um tema que recolore um papel.
Um preenchimento que um visual declara substitui o preenchimento inteiro da caixa, com as camadas.

#### Uma sombra que nomeia um papel

Os `Shadows` de um visual, em repouso e num `PartDiff`, são `ThemeShadow`s: uma sombra cuja cor é um `ThemeColor`, então uma receita nomeia um papel e um tema que muda a cor do papel muda a cor da sombra. Um `ShadowSpec` converte-se num. Um visual que declara uma lista substitui a lista por baixo dele, e uma sombra cuja cor se resolve em nenhuma fica de fora.

```csharp
var card = new PartStyle
{
    Background = ColorRole.Surface,
    Shadows = [new ThemeShadow(0, 0, 0, 1, ColorRole.BorderStrong) { Inner = true }],   // um anel de 1dp por dentro, num papel
};
```

#### Os tipos de um botão são receitas

`ButtonTheme` tem `Controls`, `MinWidth` e `Container`. `Container` é um `VariantStyles`: um `PartStyle` para cada
`Variant`, e `All`, posto embaixo de cada um. Um `Button` desenha a receita da sua variante e não decide nada pela
variante. `ButtonTheme.Default` declara os dez tipos do SDK em papéis, e o `PhotonTheme` o responde:

| Variante | Em repouso | Hover e pressão |
|---|---|---|
| `Primary`, `Secondary`, `Destructive`, `Success`, `Warning`, `Info`, `Tertiary` | preenchido com `Base`, tinta `OnBase` | `Hover`, `Pressed` |
| `Outline` | sem preenchimento, contorno de 1dp em `BorderStrong` | `SurfaceSubtle` |
| `Ghost` | sem preenchimento | `SurfaceSubtle` |
| `Link` | sem preenchimento, 6dp de padding em cada lado | nenhum |

O slot de um tema e o `style:` de um botão ficam sobre `ButtonTheme.Default`, membro a membro. Um tema que não
responde o slot `Button` desenha essas receitas com as suas próprias cores. A escada de controles dá a altura, o
padding, o espaçamento, o tamanho de ícone e o raio, e uma receita que declara um padding, um tamanho de ícone ou uma forma vence os da escada. O rótulo é escrito com
o `Type` da receita no tamanho da escada. Uma receita que declara um `Role` e nenhum `Type` toma o peso e o espaçamento entre letras do papel e o tamanho da escada.

Uma camada mais próxima vence uma mais distante, o seu `All` incluído. A ordem é o `style:` do botão (o membro da
variante, depois o `All`), depois o slot do tema (o membro da variante, depois o `All`), depois `ButtonTheme.Default`
(o membro da variante, depois o `All`). Assim, `style: new ButtonTheme { Container = new() { All = new() { Background = brand } } }`
muda a cor de um botão preenchido, e um tema posto com `With(button: …)` sobre o `MaterialTheme` que declara `All`
vence as receitas do Material. Dentro de uma tabela, o membro da própria variante vence o `All` dessa tabela:

```csharp
builder.Services.AddUI(ui => ui.UseTheme(PhotonTheme.Instance.With(button: new ButtonTheme
{
    Container = new()
    {
        All = new() { Type = TypeStyle.OfSize(13, FontWeight.Bold, 0.1f, TypeScaling.Linear(1, 1.3f)) },
        Outline = new() { Border = new ThemeBorder(2, ColorRole.BorderStrong) },
        Ghost = new() { Background = ColorRole.SurfaceSubtle },
    },
})));
```

Uma receita que declara `Disabled` desenha esse diff enquanto o botão está desabilitado ou carregando. Uma receita
que não declara nenhum desenha o preenchimento, a tinta e o contorno com o `DisabledOpacity` do tema. Um botão
desabilitado não tem visual de hover, foco ou pressão.

#### Um tipo seu

`VariantStyles.Every(look)` põe um visual em todas as variantes, então um botão que o recebe como `style:` desenha
esse tipo qualquer que seja a variante que nomeie. Um membro que o visual deixa nulo mantém o que o tipo embaixo
declara, então um tipo inteiro declara todo membro que não deve herdar:

```csharp
var tinted = new ButtonTheme
{
    Container = VariantStyles.Every(new PartStyle
    {
        Background = ColorRole.Subtle,
        Foreground = ColorRole.OnSubtle,
        Padding = EdgeInsets.Symmetric(Space.S4, 0),
        Border = new ThemeBorder(0, ThemeColor.None),
        Hover = new PartDiff { Background = ColorRole.OnSubtle.WithOpacity(0.08f).Over(ColorRole.Subtle) },
        Pressed = new PartDiff { Background = ColorRole.OnSubtle.WithOpacity(0.1f).Over(ColorRole.Subtle) },
    }),
};

return Button("Save", style: tinted);
```

#### Os botões do Material

O `MaterialTheme` (pacote `eQuantic.UI.Material`) declara os seus botões como receitas, a partir dos arquivos de
tokens do Compose Material 3 na versão 41.1.19:

| Variante | Botão do Material | Visual |
|---|---|---|
| `Primary` | preenchido | primary e on-primary; sobe para a elevação 1 no hover |
| `Secondary` | preenchido tonal | secondary container e on-secondary-container |
| `Outline` | contornado | contorno de 1dp em outline-variant, rótulo em on-surface-variant |
| `Ghost`, `Link` | de texto | rótulo em primary, 12dp de padding em cada lado |
| `Destructive`, `Tertiary`, `Success`, `Warning`, `Info` | preenchido, nas cores da variante | o Material não nomeia um botão assim: é escolha do pacote |

O contorno do botão contornado é posto sobre o botão (`Overlay`) e não ocupa espaço, então o rótulo fica onde fica o dos
outros botões.

Um hover, um foco e uma pressão põem a cor do rótulo sobre o container a 0.08, 0.1 e 0.1. Um botão preenchido ou
tonal desabilitado tem o container em on-surface a 0.1 e o rótulo em on-surface-variant a 0.38. Um botão nunca é mais
estreito que 58dp. O botão elevado não é uma variante, então é um estilo que você entrega a um botão, no namespace
`eQuantic.UI.Material`:

```csharp
Button("Save", style: MaterialButtons.Elevated)
```

O código do próprio Compose se afasta dos seus arquivos de tokens em três valores de desabilitado. O
[README do pacote](https://github.com/eQuantic/equantic-ui/blob/main/src/eQuantic.UI.Material/README.md) os lista; o pacote desenha os valores dos arquivos de tokens.

### Espaçamento

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="record SpaceScale" src="src/eQuantic.UI.Primitives" -->

Um `Space` é uma distância que é um **passo** da escala do tema ou um número **literal**: `Gap(12)` é o literal 12dp, e um passo é um degrau dos dez que o tema nomeia, `S1` a `S16`, cada um com o seu valor em dp. `IAppTheme.Spacing` devolve essa `SpaceScale`; um tema que não declara nenhuma recebe `SpaceScale.Default`, a grade de 4dp, e `SpaceScale.OnGrid(unit)` cria a escala de outra grade: cada degrau é o número do seu passo vezes a unidade. As dez constantes `Space.S1` a `Space.S16` e `Space.Gutter` mantêm nomes e valores, então nenhuma tela se mexe.

```csharp
// The app's scale on a 6dp grid: its S4 rung is 24dp and its S8 rung is 48dp.
builder.Services.AddUI(ui => ui.UseTheme(
    PhotonTheme.Instance.With(spacing: SpaceScale.OnGrid(6))));

// The scale of one section, under the app's own.
new Theme(PhotonTheme.Instance.With(spacing: SpaceScale.OnGrid(8)), child)
```

`With(spacing:)` coloca a escala sobre o tema que envolve, como `With` faz com cada slot. Um passo resolve contra o tema **mais próximo**: uma subárvore sob um `Theme` com outra escala resolve por essa escala, e o resto da página mantém a do app.

O que cada alvo faz com uma escala:

- **Web**: as dez variáveis `--eq-space-*` são declaradas em `:root` a partir do tema do app, e de novo no elemento próprio da seção (a classe `eq-space-scope`) onde a escala de um `Theme` difere da que vale. Um passo é escrito como `var(--eq-space-s4)`, então a cascata o resolve ali.
- **Photon**: a medição guarda a escala do tema em vigor onde o nó está, e tem o resolvedor de um passo.
- **E-mail**: o percurso tem o resolvedor também, em pixels, já que um e-mail não tem variáveis.

Nenhum membro recebe um `Space`: `EdgeInsets`, os espaços entre elementos e os espaçamentos internos dos componentes são números, e `Space.S4` é a constante 16. Então uma escala declara suas variáveis e responde a `Resolve` onde lhe perguntam, e nada do que uma tela desenha se mexe com ela.

### Os records próprios de um tema

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="eQuantic.UI.Primitives.ThemeValues" src="src/eQuantic.UI.Primitives" -->

Os slots acima são o que toda interface precisa. Uma linguagem de design tem mais, e um app tem valores seus, e nenhuma lista fechada do vocabulário os comporta. Um tema os carrega como **records**: um record de dados que a linguagem ou o app declara e o tema responde a partir de `IAppTheme.Values`.

```csharp
public sealed record BrandInks
{
    public ColorToken Forest { get; init; } = new(Color.FromRgb(0x1B, 0x5E, 0x4B), Color.FromRgb(0x9C, 0xCB, 0xAB));
    public ColorToken Paper { get; init; } = new(Color.FromRgb(0xFF, 0xFF, 0xFF), Color.FromRgb(0x1C, 0x17, 0x15));
}

public sealed class BrandTheme : IAppTheme
{
    public ThemeValues Values { get; } = ThemeValues.Of(new BrandInks());
    // … the members every theme answers
}
```

Um componente lê um como lê os membros do próprio tema, no servidor, no navegador e no Photon, e uma subárvore o sobrescreve como sobrescreve um slot:

```csharp
var forest = context.Theme.Value<BrandInks>().Forest;

// a subtree
Theme(context.Theme.With(values: [inks with { Paper = Color.FromRgb(0xF4, 0xEF, 0xE6) }]), child)
```

- **Uma cor acompanha os modos.** Um `ColorToken` lido assim acompanha claro e escuro e o nível de contraste nos dois alvos, como qualquer outro token. No código de uma página, `token.MoreLight` de um token que não declara perna de contraste elevado é a sua perna clara, como no .NET, e `MediumLight`, `MediumDark`, `DiffersAtMore`, `DiffersAtMedium`, `WithMedium` e `Resolve` existem.
- **Um record ausente falha onde é lido.** `Value<T>()` num tema que não carrega o record lança uma exceção que nomeia o record e o tema. `theme.Values.Get<T>()` responde null a quem quer apenas perguntar.
- **Um record é substituído inteiro.** `With(values: …)` põe um record sobre o do seu tipo; `inks with { Paper = … }` é a sobrescrita membro a membro que o C# já tem. Um tema carrega um record de cada tipo.
- **Um record é dado.** Os seus membros são um `ColorToken`, um `VariantColors`, um `TypeStyle`, uma `FontFamily`, um `Space`, um `EdgeInsets`, um `ShadowSpec`, um `MotionSpec`, uma `Curve`, um número, um flag, uma string, um enum, uma lista ou um record disso. Nunca um delegate nem um nó. O build recusa um record com membro sem forma no fio, no SDK web e no nativo, então um record escrito para um alvo funciona no outro: **EQ3108** o reporta onde o tipo é entregue a `ThemeValues.Of` ou lido com `Value<T>()`, e **EQ2020** reporta uma leitura que o navegador não poderia responder, um record de um pacote que não carrega fontes (veja [Arquitetura de pacotes](PackageArchitecture-pt-BR)).
- **Como cruza.** O servidor escreve cada record sob o nome completo do seu tipo, no JSON do tema, no fio que o resultado de uma Server Action usa, e o navegador o revive com o gêmeo do próprio record na primeira leitura; uma segunda leitura é a mesma instância. Uma leitura guardada como grupo de métodos, `Func<BrandInks> read = context.Theme.Value<BrandInks>`, é a mesma leitura.
- **O estilo de texto de um slot cruza inteiro.** O `TypeStyle` de um slot de componente chega ao navegador com a face, a inclinação, o flag mono e o tamanho fluido.

#### `MaterialColorRoles`

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="eQuantic.UI.Material.MaterialColorRoles" src="src/eQuantic.UI.Material" -->

O `eQuantic.UI.Material` publica os papéis de cor que deriva sob os nomes do próprio Material, a partir de `MaterialTheme.Values`, para o baseline e para uma semente: `context.Theme.Value<MaterialColorRoles>().InverseSurface`. Ele guarda `Surface`, `OnSurface`, `SurfaceVariant`, `OnSurfaceVariant`, `Outline`, `OutlineVariant`, `InverseSurface`, `InverseOnSurface`, `SurfaceContainerLow`, `SurfaceContainerHighest`, e `Primary`, `OnPrimary`, `PrimaryContainer` e `OnPrimaryContainer` com os mesmos quatro para secondary, tertiary e error: os papéis que o pacote deriva, não o esquema inteiro do Material 3. Os valores do baseline são o esquema baseline publicado pelo Google, mantidos por um teste. O pacote carrega as suas fontes, então uma página que lê um papel recebe o gêmeo do record e um app que não lê nenhum não envia nada do Material.

## O documento é do tema

*Desde **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="ColorToken ScrollbarThumb" src="src/eQuantic.UI.Primitives" -->

O tema desenha a página em volta dos componentes, além dos próprios componentes: a superfície, o
texto, a fonte, a seleção, o placeholder de cada campo e as barras de rolagem. Um app não escreve CSS
para nenhum deles.

| Slot | O que desenha | Padrão |
| --- | --- | --- |
| `Background`, `TextPrimary` | a superfície do documento e o seu texto | os do próprio tema |
| `TextFamily` | a fonte de todo texto que não nomeia nenhuma | null: a da plataforma |
| `Selection` | o véu por trás do texto selecionado, inclusive o do editor de código | `FocusRing` a 28% |
| `OnSelection` | a cor do texto selecionado, o do editor de código incluído | null: o texto mantém a sua |
| `Placeholder` | o placeholder de um campo vazio | `TextMuted` |
| `ScrollbarThumb`, `ScrollbarTrack` | as barras de rolagem da página, e as de uma tabela | `TextMuted` a 55%, `SurfaceSubtle` |

Um tema que não define nenhum deles desenha com esses padrões. As barras de rolagem da própria
página continuam as do navegador até um tema definir os dois slots delas: o `scrollbar-color`
desliga o CSS `::-webkit-scrollbar` de um app onde vale, e as do navegador já seguem o claro ou
escuro do tema. Uma marca define os que lhe interessam:

```csharp
public sealed class BrandTheme(IAppTheme inner) : IAppTheme
{
    public FontFamily? TextFamily => new("Atkinson Hyperlegible Next");
    public ColorToken Selection => new(new Color(0x1B, 0x5E, 0x4B, 255));
    public ColorToken? OnSelection => new(Color.White);
    // …o resto delega para inner
}
```

Na web, toda página leva a folha de estilo do tema (a do Photon quando o app não escolheu nenhum), e ela vem antes do CSS do próprio app, então uma regra que o app acrescenta com `AddStyles` ganha todo
empate com as do SDK (veja [ServerIntegration](ServerIntegration-pt-BR#htmlshelloptions)). O Photon
preenche a janela com `Background`, compõe o texto em `TextFamily` e desenha o placeholder de um
campo, as barras de rolagem de uma tabela e a seleção do editor de código a partir dos mesmos slots.

## Nomear um tipo de letra

*Desde **0.2.0-preview.51***  <!-- eq:since 0.2.0-preview.51 symbol="string? Family" src="src/eQuantic.UI.Primitives" -->

Um tema nomeia as faces em que compõe o texto.

Três propriedades, porque respondem a perguntas diferentes. `TypeStyle.Family` é por PAPEL, logo um
tema pode compor títulos numa face e corpo noutra. `IAppTheme.TextFamily` é a face de todo texto cujo
papel não nomeia nenhuma, e a face do documento na web. `IAppTheme.MonoFamily` é a face de CÓDIGO, e tem
de ser separada: `Mono` é uma propriedade por NÓ — um nome de branch é monoespaçado e a palavra ao
lado não é, ambos `TypeRole.Caption` — por isso um papel nunca consegue dizer que texto queria a
outra face.

```csharp
public sealed class BrandTheme(IAppTheme inner) : IAppTheme
{
    public FontFamily? TextFamily => new("IBM Plex Sans");
    public FontFamily? MonoFamily => new("JetBrains Mono");
    public TypeStyle Type(TypeRole role) => role is TypeRole.Display or TypeRole.Heading
        ? inner.Type(role) with { Family = new("Newsreader") }
        : inner.Type(role);
    // …o resto delega para inner
}
```

Um `Text` também pode nomear a sua, e a especificidade ganha como ganha em todo o resto daqui: um
estilo que NOMEIA uma família fica com ela, e um estilo sem nome recebe a face do tema: a de código
quando é monoespaçado, a de texto nos outros casos. O texto de um campo a recebe do mesmo jeito.

```csharp
Text("git log", TypeRole.Caption, mono: true)                     // recebe MonoFamily
Text("git log", TypeRole.Caption, styleOverride: style with { Family = new("Fira Code"), Mono = true })
```

### Uma face que não existe é REPORTADA

Todo motor de texto substitui uma família desconhecida em vez de recusar — CoreText, DirectWrite e
Android, todos — portanto uma face de marca que a máquina não tem seria uma diferença silenciosa
entre o design e a aplicação a correr. O Photon nomeia-a na linha que o resumo do frame já usa, nos
quatro shells:

```
[photon] screenshot: out.png — FACE NOT FOUND: IBM Plex Sans
```

A web não precisa de relatório e não o tem: o lowering cita a face nomeada à frente da pilha que a
página usaria de qualquer forma, logo uma família indisponível cai no próprio tipo de letra do
documento e não no palpite do browser. Nomear PARA ONDE cair é a única coisa que o CSS faz melhor
aqui.

**Uma face que a máquina não tem é distribuída pelo app,** com os seus arquivos: veja
[Distribuir um tipo de letra](#distribuir-um-tipo-de-letra). Uma família nomeada sem arquivos só
resolve se estiver instalada.

### Com o que se pode escrever uma família

O nome de uma família é o único texto livre no pipeline de estilo, e aterra dentro de um elemento
`<style>` e dentro de JSON num elemento `<script>`. Aspas não são defesa nenhuma aí — nem uma string
CSS nem uma string JSON neutralizam `</style>` ou `</script>` para o PARSER de HTML — por isso uma
família é VERIFICADA em vez de escapada: letras e dígitos Unicode, espaço, e `-`, `_`, `.`, `+`. Uma
família CJK ou cirílica passa; o que significa algo para CSS, JSON ou HTML não passa, e um nome
recusado é reportado como uma face que esta execução pediu e não obteve, em vez de desaparecer em
silêncio.

## Distribuir um tipo de letra

*Desde **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="record FontFamily(" src="src/eQuantic.UI.Primitives" -->

Uma face que a máquina não tem é distribuída pelo app. Coloque os arquivos dela em `Assets/`, como
`.ttf` ou `.otf` (o arquivo OpenType que todo alvo lê), e nomeie a família no tema:

```csharp
public sealed class BrandTheme(IAppTheme inner) : IAppTheme
{
    public FontFamily? TextFamily => Fonts.AtkinsonHyperlegibleNext;
    // …o resto delega para inner
}
```

Nada mais é declarado. O SDK embute no assembly do app todo arquivo de fonte sob `Assets`, lê a
família, os pesos e o itálico de cada um no próprio arquivo, e escreve `Fonts`, uma classe com um
membro por família. Uma fonte variável define todos os pesos do seu eixo. Um arquivo que o SDK não
consegue ler para o build com o EQ4005 (uma coleção, uma fonte web, um arquivo que não é fonte), e
dois arquivos que reivindicam a mesma face de uma família o param com o EQ4006.

Nomear a família é o que a distribui, em todo alvo:

- **Web:** o servidor serve cada arquivo numa URL endereçada pelo seu conteúdo, em cache como
  imutável, e o declara com uma regra `@font-face` na folha de estilo do tema. Os arquivos retos da
  face de texto são pré-carregados, e toda outra face carrega quando um texto a usa pela primeira vez.
  As famílias do `Fonts` do app também são declaradas, para que uma página possa nomear uma delas num
  ponto de chamada.
- **Photon:** cada shell registra os arquivos no seu próprio motor de texto na primeira vez que um
  texto pede a família (CoreText na Apple, DirectWrite no Windows, as typefaces da plataforma no
  Android), lidos do assembly do app. Nada é acrescentado ao bundle do app. O texto é escrito no arquivo
  do seu peso e da sua inclinação, ou no arquivo que um browser escolheria quando a família não traz esse peso.
  Na Apple e no Windows, um arquivo variável é escrito no peso pedido, sobre o seu eixo.

Uma biblioteca que distribui um tema declara as faces ela mesma, com os arquivos embutidos no próprio
assembly sob os nomes de recurso que lhes der:

```csharp
public static FontFamily Roboto { get; } = new("Roboto",
    new FontFile("Acme.Theme", "Fonts/Roboto-Variable.ttf", 100, 900),
    new FontFile("Acme.Theme", "Fonts/Roboto-Italic-Variable.ttf", 100, 900, Italic: true));
```

Uma família que uma página nomeia na chamada carrega venha de onde vier, feita à mão ou lida do catálogo
de uma biblioteca: o servidor a declara no head de uma página que renderiza, e o runtime a declara na
primeira vez que uma página montada no browser escreve texto nela. A web serve uma face que o tema nomeia,
ou uma que um build do eQuantic embutiu, um arquivo de fonte sob os `Assets` do app ou de uma biblioteca
que ele referencia, igual em toda instância do app: uma família sobre uma fonte que uma biblioteca embutiu
de outro jeito cai no fallback na web, e o log do servidor diz por quê. Uma face fora da folha de estilos
do tema é servida pela sua identidade, a biblioteca e o recurso com o hash dos seus bytes ao lado, e
qualquer instância a responde carregando a biblioteca pelo nome, como o Photon a lê: uma biblioteca que o
app nomeia só como texto, num app publicado como arquivo único, é servida como qualquer outra. Uma face
que falha ao carregar no browser leva a família inteira de volta, como no Photon.

### Uma face variável no Android

*Desde **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="SetFontVariationSettings" src="src/eQuantic.UI.Native.Shell.Android" -->

No Android também, um arquivo variável é desenhado no peso pedido, sobre o seu eixo: um título SemiBold numa face
variável enviada com o app sai a 600 lá, como na Apple, no Windows e na web.

### Uma face do Google Fonts

Uma família do Google Fonts é declarada em C#, em qualquer lugar do app, e nomeada no tema como uma sob
`Assets`:

```csharp
[assembly: GoogleFont("Inter", FontWeight.Regular, FontWeight.Bold, Italic = true)]
```

O build busca o arquivo de cada peso, e do itálico de cada peso quando `Italic` está ligado, antes de o
app compilar. Guarda os arquivos sob `obj`, fora da árvore de fontes, e os embute no assembly do app, de
modo que `Fonts.Inter` está no catálogo e todo alvo carrega a família do app. Nenhuma página pede nada ao
Google. Uma família, um peso ou um itálico que o Google não tem para o build com o EQ4008. A família e os
pesos são escritos por extenso no atributo, porque o build o lê antes de o app compilar (EQ4007).

O primeiro build que busca um arquivo o fixa no `fonts.lock.json`, ao lado do projeto, pela URL e pelo
hash dos bytes. Faça commit dele, como faz do `packages.lock.json`: todo build depois dele escreve o texto
nos mesmos bytes, e um rebuild não busca nada. Quando o Google muda um arquivo fixado, deixa de servi-lo
ou substituiu uma família à qual se está acrescentando um corte, o build para com o EQ4009 em vez de
mudar o texto do app. Para pegar os arquivos atuais do Google, tire a família do `fonts.lock.json`, faça o
build de novo e faça commit dos novos pins.

O `FontWeight` nomeia os nove pesos, de `Thin` (100) a `Black` (900), e o `GoogleFont` aceita qualquer um deles.
