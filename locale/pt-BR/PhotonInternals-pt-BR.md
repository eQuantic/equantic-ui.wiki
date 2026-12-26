# Detalhes internos do motor Photon

> 🌐 Esta página em: [English](PhotonInternals) · **Português** · [Español](PhotonInternals-es) · [Français](PhotonInternals-fr) · [Deutsch](PhotonInternals-de)

Como o Photon desenha: por que ele é dono da pilha inteira, a arquitetura, o núcleo que todo
rasterizador segue e as imagens golden que o seguram, como o texto e o layout batem com o navegador, o
que um frame constrói, o cursor, os shaders, os números a que ele se prende e como um método de
entrada compõe. Um app não precisa de nada disso, e o [Photon](Photon-pt-BR) é por onde começar. Esta
página é para quem contribui, e para um app que desenha no Photon algo que não desenha na web.

## Por que proprietário, por que sem Skia

Ter uma camada nativa própria significa ter a pilha de renderização **inteira**: backends Metal/Vulkan
diretos com **shaders pré-compilados**, não um wrapper sobre o Skia. Isso compra:

- **Performance previsível**: registro fixo de estados de pipeline, zero compilação de shader em tempo de execução (a fonte de travadas que o Impeller foi construído para matar). Os caches de pipeline persistem entre lançamentos nos dois backends.
- **Uma superfície minúscula**: renderizar interface precisa de um punhado de primitivas, não de uma biblioteca 2D geral.
- **Um único modelo normativo**: a mesma matemática, testável até o pixel, entre a referência em CPU e todos os backends de GPU.

## A arquitetura de relance

```
Componentes C# (write-once, vocabulário do eQuantic.UI.Primitives)
        │  Build(ComponentContext)          // puro, baseado em tokens, sem modos
        ▼
eQuantic.UI.Native.Framework                // motor de layout flex em C# (spec A2)
        ▼
eQuantic.UI.Native.Components               // PhotonRealizer: árvore abstrata → display list
        ▼
eQuantic.UI.Native.Engine                   // geometria, modelo de cor, Sdf.cs (NORMATIVO), DisplayList
        ▼
IRenderBackend
   ├── eQuantic.UI.Native.Engine.Reference  // rasterizador escalar em CPU (verdade das goldens, nunca publicado)
   ├── eQuantic.UI.Native.Engine.Metal      // GPUs da Apple (macOS, iOS)
   └── eQuantic.UI.Native.Engine.Vulkan     // Android

eQuantic.UI.Native.Shell.MacOS / .iOS / .Android / .Windows   // a janela/host de cada plataforma
```

## O núcleo normativo

- **`Sdf.cs` é uma especificação, não uma biblioteca**: distância com sinal de retângulo arredondado por canto, traço centrado (`|d| − w/2`), rampa de cobertura de antialiasing de 1 pixel. Todo rasterizador, tanto a referência em CPU quanto os fragment shaders da GPU, implementa exatamente essas fórmulas.
- **Modelo de cor**: autoria em sRGB → **mistura pré-multiplicada dos valores codificados em sRGB** → armazenamento em sRGB, como misturam os navegadores, o Flutter e o Skia, então uma pintura translúcida lê no Photon o que lê na web: branco a meio alfa sobre preto dá 128. Uma imagem continua filtrada em luz linear, e a borda de um glifo recebe uma correção de cobertura (o mask gamma do Skia) para o texto manter o peso (*Desde 0.2.0-preview.80*).
- **Display lists**: registros `DrawCommand` planos e sem heap — nove tipos: Clear, FillRRect, StrokeRRect, ShadowRRect (a sombra analítica da elevação), BeginLayer/EndLayer (opacidade de grupo), Texture (cobertura A8 ou imagens RGBA8), BackdropBlur (vidro fosco) e FillAnnularSector (a fatia de anel, desde a 0.2.0-preview.45); tintas sólidas, gradiente linear de duas paradas e radial elíptico; transforms 2D já assadas e clips em espaço de dispositivo.

## Arnês de imagens golden

Toda cena renderiza por um backend numa superfície, lê os pixels sRGB de volta e compara contra PNGs golden comitados (codec sem dependências, fluxo de regeneração com `EQ_UPDATE_GOLDENS=1`, tolerância ±2, artefatos de falha com diffs amplificados). O catálogo de cenas é compartilhado: o backend Reference pina as goldens, os backends de GPU rodam o mesmo catálogo para paridade, e a **paridade GPU↔CPU se sustenta em todo o catálogo compartilhado dentro da tolerância das goldens**, no Metal e no Vulkan.

Os backends de GPU são dirigidos por **bindings finos e tipados de `objc_msgSend`/P-Invoke: sem framework de binding, sem shims em C, zero pacotes de terceiros**.

## Renderização de componentes

O realizador nativo desenha chrome de componente de verdade (preenchimentos resolvidos por token, bordas internas, raios por canto):

| Subsistema | Estado |
|---|---|
| Formas, bordas, gradientes, transforms, mistura, clip | ✅ Completo, testado por golden |
| Layout (flex + wrap, grid, stacks, adaptativo, truncamento) | ✅ Motor em C# |
| Sombras (elevação) | ✅ `ShadowCoverage` analítico, nos dois backends |
| **Texto** | ✅ REAL. Primitiva `Texture` (cobertura A8 × tinta) + `ITextRasterizer` da plataforma; no macOS = **CoreText** (só frameworks do sistema, sem HarfBuzz/FreeType onde a plataforma tem um motor de texto). Um motor mede E rasteriza, então as quebras de linha concordam por construção. Duas faces: a proporcional do sistema e a **monoespaçada** dele (`TypeStyle.Mono`). **Nenhum glifo é jamais cortado**: o bitmap é dimensionado pela caixa de TINTA da linha (`CTLineGetImageBounds`, não as métricas declaradas da fonte, já que a cauda profunda de um `g` passa além delas) e reporta o quanto acima da caixa de linha ele precisou alcançar, então o realizador levanta o desenho exatamente por isso e a caixa de linha continua caindo onde o layout a colocou |
| **Ícones** | ✅ REAL. Parser de caminho SVG em C# puro (conjunto completo de comandos, arcos via F.6.5) + rasterizador CoreGraphics, a mesma primitiva Texture. O raster são os pixels do dispositivo que a curva cobre: pixels inteiros quando só a escala do dispositivo está em volta dela, como um preenchimento, e onde a transformação a coloca sob uma escala, então um texel é sempre um pixel |
| Opacidade/transforms de grupo | ✅ Camadas do motor |
| Compositor de rolagem | ✅ O deslocamento de cada view guardado na posição dela, fixação `Pinned` de verdade (vertical) |
| Movimento | ✅ Movimento em laço, entrada/saída de Presence com replay de snapshot, e **todo canal de estilo desliza** — ver abaixo |
| Desenho próprio | ✅ `Canvas`: a app pinta as formas do próprio engine na sua caixa, e o ponteiro chega nas coordenadas dela |
| Gestos | ✅ Pipeline de hover, toque com cancelamento por folga, arrastar-para-dispensar (seguir + deslizar) |
| Overlays ancorados | ✅ Camadas de overlay sintéticas posicionadas a partir dos limites absolutos da âncora |
| Imagens | ✅ REAL na Apple e no Windows. Decodificadas pela plataforma (`CoreGraphicsImageLoader` nos shells Apple, `WicImageLoader` no Windows) em texturas RGBA8 sRGB straight-alpha, desenhadas pela mesma primitiva Texture de texto e ícones. O shell Android ainda não tem decodificador, então lá um `Image` desenha o placeholder `SurfaceSubtle` dele |

### Uma frase desenha run a run

*Desde **0.2.0-preview.28***  <!-- eq:since 0.2.0-preview.28 symbol="TextFragment" src="src/eQuantic.UI.Native.Framework" -->

Um parágrafo rico (`Text.Spans`) desenha run por run, como o web emite um span por run. A unidade
é um FRAGMENTO, um run numa linha, porque essa é a única peça com um retângulo e as duas metades
precisam de um: cada fragmento rasteriza no
próprio estilo (peso, mono, itálico, o tamanho próprio), e o retângulo de um fragmento com link é
uma região de hit de onde o shell navega, então links inline são tocáveis no Photon.

#### Um parágrafo alinha as suas linhas

O `Text.Align` alinha as linhas de um parágrafo no Photon como faz na web: um parágrafo centrado
de duas linhas centra cada linha, não só o bloco, o que UMA linha já ganha do seu container.

Não é repasse, porque todo serviço de texto corta o raster justo à linha mais comprida e não
sobra caixa nenhuma onde alinhar. Deslocar o raster pronto por (caixa − raster) / 2 centra o BLOCO,
e num parágrafo cuja linha mais comprida já preenche a caixa isso é um deslocamento de quase zero
enquanto as linhas curtas ficam à esquerda — exatamente o caso que dói. **O alinhamento é por
LINHA.** O rasterizador recebe-o, os três serviços colocam cada linha por ele, e as barras de
marcador de posição do modo headless colocam os seus retângulos pela mesma aritmética, que é o que
o torna afirmável sem nenhum serviço de texto de plataforma no meio.

Duas consequências que interessa conhecer ao usar:

- **Um `Text` no Photon toma a largura que o pai decide**, como um bloco na web e como o do Flutter
  sob uma restrição justa: uma `Box` com largura, uma `Row` ou uma `Column` que estica os filhos, a
  própria página. As linhas dele alinham-se nessa largura, a mais comprida incluída. Onde nada decide
  uma (ao longo de uma `Row`, dentro de um botão), o texto tem a largura do conteúdo, portanto o bloco
  onde uma linha centra é a linha mais comprida do parágrafo, e o parágrafo inteiro é colocado pelo
  seu container. Centrar o bloco e centrar as linhas dele são dois trabalhos diferentes, e um rótulo
  de duas linhas dentro de uma forma (os nós do `Mermaid`, por exemplo) quer os dois.
- **Um parágrafo rico também alinha**, e as suas peças movem-se com a linha e não com o raster, por
  isso um run com link continua clicável onde é desenhado. São dois cálculos separados no código e
  passam por uma função só de propósito: um link que se move no ecrã e não no teste de acerto é um
  link que deixa de funcionar.

A interação está ligada: o `PhotonHost` mantém a sua árvore entre frames, o `SetState` marca o seu componente para o frame seguinte, os toques despacham para as regiões de hit: vence a caixa desenhada sob o ponto, e o alvo que um controle guarda além da caixa (≥48dp sob um dedo, pelo menos 24dp sob um ponteiro, veja [Densidade](DesignSystem-pt-BR)) só responde onde nenhuma caixa ao lado está desenhada, ou na frente da caixa em que ele está, então uma lista de linhas baixas dá a cada linha os seus próprios toques; um controle desabilitado engole. Uma caixa transformada recebe o ponteiro onde é desenhada, uma rodada na sua forma, e um toque num campo, numa superfície de código, numa planilha ou num canvas desenhado em escala ou girado cai no cursor, na célula ou no ponto sob ele; uma scroll view desenhada em escala ou girada revela um controle focado e um cursor tão longe quanto revelaria sem transformação. Um campo de texto, uma superfície de código ou uma planilha só recebe toques onde está na tela dentro da scroll view que a mostra. O Counter nativo roda toque → SetState → reconstrução de ponta a ponta nos testes. O `PhotonHost.FocusedId` reporta o que segura o teclado, pelo id da posição dele, **incluindo um campo em edição** (o cursor é o indicador de foco daquele campo), porque uma ponte de acessibilidade da plataforma precisa de uma resposta honesta, não de metade dela.

#### Dedos nunca fazem hover, e o hover sobrevive à reconstrução

*Desde **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol="enum PointerKind" src="src/eQuantic.UI.Native.Components" -->

Os eventos de ponteiro carregam um `PointerKind`, por EVENTO e não por host, porque a capacidade de
hover pertence ao dispositivo na mão (um iPad ganha um trackpad, um Android ganha um mouse). Um
`PointerMove` marcado como `Touch` guia arrastos, panorâmicas e seleções exatamente como um mouse e
pula apenas a resolução de hover; um `PressUp`/`PointerCancel` de toque limpa qualquer hover que uma
sessão de entrada mista tenha deixado para trás, enquanto um mouse mantém o hover dele durante um
clique. O shell do macOS instala uma `NSTrackingArea` e roteia `MouseExited` para `PointerLeave()`,
então cruzar a borda da janela limpa o hover em vez de travá-lo.

A identidade do hover é a POSIÇÃO do nó, não a referência do nó, como a de um toque:
uma reconstrução de componente substitui cada instância, e um hover que só conhecesse a referência
antiga pintaria exatamente um frame. Ele também é uma CADEIA de toda região sob o ponteiro (o `:hover`
do CSS casa com todo ancestral, e o realizador nativo responde a mesma pergunta que o gêmeo web
responde), que é o que permite a um Anchored aberto por hover ficar aberto enquanto você faz hover no
gatilho dentro dele. O pressionado continua vencendo o hover na caixa que consumiu a troca.

### A janela aprende o idioma da máquina

*Desde **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol="class PhotonCultureController" src="src/eQuantic.UI.Native.Hosting" -->

Um processo gráfico lançado fora de um terminal não tem `LANG`/`LC_*`, então o .NET começa invariante
mesmo numa máquina pt-BR. Os shells resolvem a verdade de locale da plataforma e a aplicam antes
do primeiro frame: o `AppleLocale` lê o `NSLocale`, onde `preferredLanguages[0]` é a cultura de interface
(recursos) e `currentLocale` a cultura de formato (datas, separadores), nativamente o mesmo par que o
.NET modela como `CurrentUICulture`/`CurrentCulture`, e o `AndroidLocale` alimenta os dois statics a
partir de `Locale.getDefault()`. O `PhotonCultureController` é dono da escrita dos statics (thread
padrão E thread atual, para que toda thread posterior concorde) e repinta no `Apply`, a forma do
controller de tema; registrado com TryAdd, então um app que força uma cultura vence. Observar o locale
do SO *mudando* em tempo de execução é uma cerca por shell.

### O desfoque da própria caixa

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="record struct BlurKernel" src="src/eQuantic.UI.Native.Engine" -->

`BoxStyle.Blur` grava um `BeginLayer` que leva o desfoque, na transformação em que é gravado. Um renderizador pede à
lista de display um `BlurredLayer`: os comandos da camada movidos para um alvo só deles, do tamanho do que a camada
pinta da superfície e um espalhamento em volta: a pirâmide repete o que está na borda do seu alvo, então nada pode estar
ali. Ele os desenha, percorre a pirâmide dual-Kawase que o `BackdropBlur` usa e compõe o resultado uma vez, no alfa da
camada e através do seu recorte.

O percurso é um `BlurKernel`: quantas vezes a pirâmide reduz à metade, e a que distância do centro cada passada lê em
cada eixo. A profundidade sozinha dá oito desfoques, cada um cerca do dobro do anterior, então o alcance dá os desvios
entre eles, calculado da variância das amostras e do amostrador. A borda que ele desenha fica a menos de 2,5 % da borda
da gaussiana. Um backdrop mantém as quatro profundidades que tinha, com alcance 1.

## Layout: as regras de CSS que o motor deve a você

O motor nativo é julgado contra o browser, porque o gêmeo web renderiza a mesma árvore lá:

- **O Fill herda a indeterminação**: num eixo em que o pai se dimensiona pelo conteúdo, um filho `Fill` não tem o que preencher e passa a pergunta adiante; o que sobra não é distribuído nesse eixo.
- **Semântica de bloco na largura, e uma altura DECIDIDA se entrega ao filho**: uma caixa cuja largura foi decidida estica um filho CONTÊINER de tamanho automático por ela (o filho div de uma div ocupa a largura toda), enquanto um **botão, link ou input se aperta** ali: eles são inline-block, e só um esticamento de FLEX atravessa por eles (`StretchKind`). A metade da altura está logo abaixo.
- **flex-shrink com piso de min-content**: uma linha que não cabe encolhe os itens em vez de transbordar, e nunca abaixo do min-content de cada item (a palavra mais longa de um texto, a soma dos filhos de uma linha), exceto um `Flexible`, cujo mínimo é zero como o `min-width: 0` da web (`min-height: 0` numa coluna) o faz: ele devolve espaço além do min-content do filho, e um filho de tamanho fixo transborda dele. Numa coluna de uma linha só, uma caixa ou um contêiner flex que preenche a coluna sem altura fixa, e um scroller ou uma table viewport sem altura fixa, encolhem até o mínimo que a web escreve para eles, e qualquer outro item mantém a altura do seu min-content, então um texto nunca é cortado. O piso importa em dobro porque o clip guarda pixels E ponteiro: uma região de toque cortada não pode ser tocada.
- **Refluxo de Min/Max**: quando um limite muda a extensão de uma caixa, o filho dela se remede contra o tamanho final.

### Uma altura decidida se repassa

*Desde **0.2.0-preview.28***  <!-- eq:since 0.2.0-preview.28 symbol="hands that height to its child" src="src/eQuantic.UI.Native.Framework" -->

Uma caixa cuja altura foi DECIDIDA (fixa, preenchida ou limitada) a entrega ao filho único, nos
dois alvos, então uma Row dentro de um Box de 64dp alcança o fundo da própria barra sem um
`Height = Fill` dela.

## O cursor, e o que uma seleção tem que mostrar

Uma seleção tem duas pontas e só uma delas se move. Qual é não é algo que uma pessoa consiga deduzir
da faixa, então o cursor é desenhado JUNTO com a seleção, não no lugar dela: a faixa diz quais
caracteres estão segurados, o cursor diz qual PONTA você está segurando, a que a seta com ⇧ vai mover,
a partir da qual o próximo caractere substitui.

Duas regras vêm junto, e as duas são sobre estar visível quando importa:

- **A fase do piscar começa no último MOVIMENTO do cursor**, não na época. Numa fase de rodagem livre,
  um cursor que acabou de chegar em algum lugar pode estar na metade APAGADA por meio segundo: você
  aperta ⇧→ e olha para nada. Toda escrita no cursor reinicia o ciclo, que é por que o host roteia
  todas elas por uma única propriedade.
- **Enquanto um arrasto está desenhando uma seleção o cursor não pisca de jeito nenhum.** A ponta que
  segue o seu ponteiro é a única coisa que você está olhando.

No web o campo é um `<input>` de verdade e o browser é dono do cursor dele; o que está descrito aqui é
o que o Photon pinta, e o que a superfície de editor (que os dois alvos pintam eles mesmos) faz.

### O piscar é RITMADO, não preso

Um cursor é movimento de 2Hz, não movimento de vsync, então um cursor em edição AGENDA os frames dele
em vez de manter o laço de render quente:

- o `RenderFrame` deixa `NeedsRender` como falso quando o cursor é a única razão para um próximo frame,
  e registra quando a próxima TRANSIÇÃO do piscar é devida;
- os ticks ociosos dos shells (o timer de 120Hz do macOS, os callbacks de vsync dos telefones)
  perguntam `host.IsFrameDue(nowMs)` junto com `NeedsRender`: uma apresentação por meio período,
  caindo na transição, ~2 por segundo em vez da taxa de atualização do display.

Movimento de verdade (um spinner, um deslize, uma transição) continua mantendo o laço quente, e o
agendamento existe só para o cursor. Enquanto um arrasto desenha uma seleção nada é agendado: o cursor
é forçado sólido e o movimento do próprio ponteiro guia os frames. Dez segundos simulados de um campo
focado: 20 apresentações, cada uma virando o piscar, afirmado em `CaretPacingTests`, contagem incluída.

O web não precisa de nada disso: o browser é dono do cursor do `<input>`, e a div de cursor da
superfície de editor pode piscar no compositor.

## O que um frame constrói

Um host Photon mantém um elemento por nó da sua árvore entre frames, a árvore do meio que o Flutter
chama de árvore de elementos (o plano é `docs/ELEMENT-TREE-PLAN.md`). Um frame CONSTRÓI primeiro e
depois faz o layout e pinta o que foi construído, então um contêiner que mede um filho duas vezes mede
uma subárvore, construída uma vez (*Desde 0.2.0-preview.64*):

- um `SetState` constrói o próprio componente, e o que ele constrói, no frame seguinte, e nada mais;
- um frame desenhado só para mover algo (um loop, um deslize, uma transição, uma presença, um
  assinante do ticker de frames) não constrói nada;
- um frame depois de uma entrada constrói o que os handlers dela marcaram com `SetState`. Uma tecla
  digitada num campo não constrói nada além disso: o campo guarda o que foi digitado e o mostra até a
  página construí-lo de novo, e então mostra o que a página guarda, tenha esse valor mudado ou não,
  como um campo faz na web depois de uma renderização. O handler de uma superfície de código ou de uma
  planilha que não chama `SetState` ganha um frame que reconstrói todo componente, porque o host não
  vê qual componente mostra o que o modelo da superfície guarda;
- o trabalho postado para a thread que desenha constrói o que ele marca;
- `PhotonHost.Invalidate()`, um redimensionamento, uma mudança de densidade e um hot reload
  reconstroem todo componente, porque cada um muda o que todo build lê.

Então um componente muda o que mostra por `SetState`, como faz na web. Um modelo que vive fora da
árvore, um controlador que um app dirige por um timer ou pela rede, é observado pelo componente que o
mostra, que chama `SetState`, ou comunicado ao host com `Invalidate()`.

Uma instância com estado pertence à sua POSIÇÃO: o mesmo tipo e a mesma chave no mesmo lugar a
mantêm, os membros de uma lista com chave a mantêm aonde quer que se movam, e os outros a mantêm pelo
índice. O filho de um overlay e o painel de um anchored são construídos quando a camada deles é
mostrada, e saem da árvore quando ela fecha.

O que um nó guarda entre frames também pertence à posição dele: o deslocamento de um scroll view, um
arrasto, o que um `InView` informou por último, a entrada de um `Presence` e o andamento de uma
transição. Um nó desenhado no lugar de outro, porque uma página substituiu outra ou uma key mudou,
começa com o seu: a lista no deslocamento dela, a caixa no tamanho dela, o `InView` informando o que
vê, e o `Presence` entrando enquanto o antigo some, como na web.

O host também encontra um controle pela posição dele. Um toque, o foco do teclado, o campo em edição
e o hover seguem o elemento do controle entre reconstruções, e nenhum deles passa para um nó desenhado
no lugar dele: uma página que substitui outra sob o foco não o entrega ao botão da página nova, um
toque cujo controle é substituído antes de o dedo subir não aciona nada, e um foco cujo controle sai
da árvore é solto, como o de um navegador. Cada posição carrega um id inteiro desde que é montada e
enquanto vive (`Element.Id`), e é por esse id que o `PhotonHost.FocusedId` e as pontes de
acessibilidade nomeiam um nó.

## O tamanho de texto da pessoa é um valor

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="record TypeScale" src="src/eQuantic.UI.Primitives" -->

O host faz o layout e desenha num único `TypeScale`, que o seu `SystemSettings` carrega. `LayoutContext`, `ITextMeasurer.Measure`, `ITextRasterizer.Rasterize` e a chave do cache de rasters o recebem onde recebiam um número, então nenhuma chamada consegue dimensionar um texto e esquecer a função da plataforma: ela está dentro do valor que a chamada já passa.

- `TypeStyle.ScaledSize`, `ScaledLineHeight` e `ScaledTracking` são a única resolução. Um serviço de texto os chama e não guarda regra própria.
- Um tamanho que segue a janela é resolvido antes, por `TypeStyle.AtWindow(windowWidth, typeScale)`, que devolve um estilo cujo scaling é `Fixed`, então o serviço não o faz crescer de novo.
- Um run é dimensionado pelo scaling do seu parágrafo.
- Nenhum tamanho é arredondado a um degrau: não há um atlas de glifos por tamanho para limitar, e um degrau de meio dp desenharia o 18,8 do Android como 19.
- Dois tipos de escala são iguais quando o fator e a função o são, então um shell guarda a sua função num campo, e uma leitura que não muda nada não pede frame.

## Shaders: UMA fonte Slang normativa

O `Sdf.slang` (transliterando o `Sdf.cs`) compila offline pela toolchain slangc pinada em MSL + SPIR-V
comitados: o fragmento SDF mais o **fragmento texturizado** (`Load` de texel, o mais próximo por
definição, porque as rasterizações são em escala de dispositivo, com paridade exata com a Reference). Os
desenvolvedores de app nunca rodam a toolchain de shaders; eles consomem os artefatos comitados.

## Performance: as promessas ganham números

O `PerfHarnessTests` mede o que a definição de pronto promete ("120 Hz, zero alocações em regime,
orçamentos cumpridos") em vez de assumir. Numa cena em formato de dashboard (24 cartões + uma faixa com
movimento em laço), por frame em regime (baseline série M): **146 comandos de desenho**, **realize p50
0,23 ms / p95 0,32 ms** contra o orçamento de 8,33 ms, e **alocação em regime abaixo de 39 KB por frame
com reciclagem de frames ligada**.

O que mantém o número baixo:

- **nenhuma string de identidade**: o host encontra um nó pelo elemento dele, então um frame não forma
  caminho nenhum para encontrá-lo nem guarda cache deles;
- um **`DisplayListBuilder` reutilizado**: o `Reset()` mantém a capacidade do buffer; os shells rodam um
  builder por laço;
- **reciclagem de frames** (`PhotonHost.RecycleFrames`, opcional, desligado por padrão): o
  `RealizeResult` carrega uma história explícita de propriedade. Com a reciclagem ligada, o host é DONO
  de todo frame que ele substitui, a árvore substituída alimenta um `LayoutNodePool`, e o próximo frame
  é construído a partir dele. Os shells de produção (macOS/iOS/Android) ligam isso porque nada retém os
  frames deles; testes e ferramentas que seguram `RealizeResult`s deixam desligado e ficam com árvores
  imutáveis.

Os tetos são pinados como CATRACAS de regressão com uma margem acima dos números medidos (100 KB no
perfil padrão / 39 KB com pool, 200 comandos, alarme de 33 ms, com o tempo deliberadamente frouxo para
que um CI compartilhado nunca fique instável). A metade de GPU do frame segue coberta por goldens de
paridade, não por cronometragem no CI.

Uma tela com camadas abertas tem uma régua própria. A cena densa não tem overlay, então o teto com pool
dela não diz nada sobre um menu, uma sheet e um tooltip abertos; a régua é o que UMA camada acrescenta,
a diferença entre uma cena com 24 camadas e outra com 32, dividida pelas oito entre elas. A parte densa
são os mesmos bytes nas duas, e entre 24 e 32 as listas por frame do realizador mantêm uma capacidade
só, então o que sobra é o custo de uma camada e não o de uma lista. O teto é de 352 bytes por camada,
o que deixa uma folga menor que o menor objeto que o .NET aloca: um objeto a mais por camada falha. O
harness roda sozinho (`PerfHarnessCollection`, com a paralelização desligada), porque uma régua de
bytes por frame medida ao lado do resto da suíte mede um pouco dela também.

Cada régua com pool lê um frame em regime, o menor valor de várias rodadas. Os primeiros frames de uma
cena alocam mais: um nó reciclado mantém a lista de filhos no maior tamanho que ela já teve, e com 24
camadas abertas a última lista cresce no frame 332. E o que o host diz da entrada da pessoa para um frame
(o toque, o foco, o ponteiro, o cursor, a composição) é guardado uma vez para todas as camadas dele, então
o que uma camada acrescenta não cresce com isso.

## IME: a composição é o texto da plataforma

Enquanto um campo segura o cursor, o shell do macOS entrega os eventos de tecla ao contexto de entrada
da PLATAFORMA (`NSTextInputClient`: a view conforma, registrada em tempo de execução como toda outra
sobreposição):

- Uma tecla morta ou um método CJK compõe ao longo de vários toques como **texto marcado**: segurado
  pelo host (`SetMarkedText`), renderizado INLINE no cursor com um sublinhado, enquanto o VALOR do campo
  fica intocado. O commit (`CommitText`) entra no campo pela mesma porta que todo toque de tecla usa; o
  cancelamento deixa o campo exatamente como estava. Compor sobre uma seleção a substitui, a mesma regra
  que digitar tem. Um campo obscurecido compõe às cegas (ecoar a composição ecoaria o segredo).
- As teclas de edição VOLTAM do contexto de entrada como seletores (`doCommandBySelector:`) e reentram
  pela mesma porta `OnKey`, re-soletradas para nomes do DOM: Backspace, setas (com variantes
  Shift/Alt), Home/End, Escape. Acordes de Command/Control nunca entram no contexto: ⌘A/⌘C/⌘Z pertencem
  ao app.
- O `firstRectForCharacterRange` ancora a janela de candidatos no CURSOR (host `CaretRect()` → inversão
  de y → view → janela → tela), então o seletor CJK aparece sob a composição.
- Prova: `ImeCompositionTests` no host (sequência de tecla morta, cancelamento, composição sobre
  seleção, acompanhamento do cursor, intervalos, perda de foco descarta a composição), e o autoteste da
  janela dirige os seletores registrados DE VERDADE (`setMarkedText:` → `insertText:`) contra um campo
  vivo. Digite `option+e e` em qualquer campo para ver o `é` compor.
- Escopo: superfícies de código compõem às cegas. O commit funciona, mas a face do editor não renderiza
  trecho marcado inline.

Num telefone a composição não fica à parte: o teclado a mantém dentro do texto do campo, e o host só a
marca ([O teclado do telefone](Photon-pt-BR#o-teclado-do-telefone)).
