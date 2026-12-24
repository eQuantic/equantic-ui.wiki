# Detalhes internos do editor de código

> 🌐 Esta página em: [English](CodeEditorInternals) · **Português** · [Español](CodeEditorInternals-es) · [Français](CodeEditorInternals-fr) · [Deutsch](CodeEditorInternals-de)

Como o `CodeBlock` e o `CodeEditor` desenham: a grade em que toda marca se assenta, como uma coluna
vira uma célula, o espaço de coordenadas único que o código e as marcas dele compartilham, e o que faz
a metade do editor que roda no browser. Usar o editor não exige nada disso, e o
[Editor de código](CodeEditor-pt-BR) é por onde começar. Esta página é para quem contribui, e para um
app cujo editor desenha algo que não deveria.

## Uma grade, e um cursor que dá para ver

O cursor e a faixa de seleção são posicionados por aritmética (`contentTop + linha × lineHeight`,
`contentLeft + célula × columnWidth`), o que só funciona enquanto TODA parte do editor concorda com
esses números. Quatro regras os mantêm concordando:

- **Uma medição.** O `CodeEditor` mede a grade e a entrega ao `CodeBlock` (`Metrics`), que nunca mede
  a dele. Duas medições divergem no momento em que as duas metades são construídas com contextos
  diferentes, e aí um cursor fica entre as linhas.
- **A tinta das marcas anda no nó** (`CaretColor` / `SelectionColor`), não no realizador. Um editor
  sobre uma laje inversa escreve com uma tinta própria; pintado a partir do tema da página, um cursor
  fica invisível exatamente na superfície em que as pessoas digitam. Só o piscar e a porteira de foco
  são mecânica de folha de estilo: 500ms por fase, o mesmo que o host nativo pisca pelo relógio dele.
- **Meça com uma fonte que o CSS consiga parsear.** O `FontWeight` rebaixa para um nome de membro; um
  canvas que recebe `regular 11.5px …` mantém `10px sans-serif` e responde com um avanço proporcional,
  em silêncio.
- **Um mapa de uma coluna para a célula dela** (`CodeLineCells`). Uma coluna do documento conta
  unidades UTF-16 e a grade conta células, e as duas se separam num tab, num caractere largo ou num
  emoji. O cursor, a seleção, o clique, as setas, o Backspace e o desenho leem todos o mesmo mapa:
  veja [Colunas não são células](#colunas-não-são-células).

## Medir faz parte do contexto

O `ComponentContext.MeasureText(text, style)` e o `MonoAdvance(style)` respondem quão larga uma string
SERIA, em dp, antes de ser posicionada. O nativo pergunta ao serviço de texto da plataforma; o web
pergunta ao browser por um contexto 2D de canvas usando as mesmas pilhas de fonte que o CSS usa, então
os dois respondem com os mesmos números com que cada alvo vai posicionar o texto, que é do que depende
mapear um clique para uma coluna.

## A geometria é aritmética

A face é monoespaçada, então uma (linha, célula) É
`(contentTop + linha × lineHeight, contentLeft + célula × columnWidth)`, e um cursor repinta a cada
toque de tecla sem medir nada nem refazer o layout. Os dois realizadores usam os mesmos números, e o
`CodeBlock.MetricsFor` é o único lugar de onde eles vêm; dois cálculos independentes divergiriam por um
pixel e depois por um caractere. O motor faz a aritmética (o `editor.Grid` guarda as métricas), então
um realizador pinta os retângulos que recebe e nunca transforma uma coluna em pixels.

Uma seleção é uma FAIXA POR LINHA, nunca um retângulo sobre o intervalo: um retângulo único cobriria a
indentação de linhas que o intervalo nunca tocou. O componente desenha as faixas sob o texto, nas
camadas do próprio código, então elas ficam iguais em todo alvo; um realizador pinta só os cursores,
que precisam piscar.

## Colunas não são células

*Desde **0.2.0-preview.58***  <!-- eq:since 0.2.0-preview.58 symbol="class CodeLineCells" src="src/eQuantic.UI.Code" -->

Uma COLUNA do documento é um deslocamento no texto UTF-16 da linha, e uma CÉLULA é um avanço da face
mono na tela. Elas são o mesmo número só enquanto todo caractere tem uma unidade de comprimento e uma
célula de largura, e três coisas não têm:

- **Um tab** vai até a próxima parada, um múltiplo da largura de indentação da linguagem: com paradas
  de 4, `\tx` põe o `x` na célula 4.
- **Um caractere largo** (largo ou de largura total do Leste Asiático, e um emoji) ocupa duas células.
- **Um elemento de texto** (um cluster de grafemas estendido: 👍🏽, uma bandeira, `e` com um acento
  combinante) nunca é partido: as marcas, os joiners e os modificadores dele, e a segunda metade de um
  par substituto, não ocupam célula própria, e nenhum cursor cai dentro dele.

O `CodeLineCells` é o único mapa de uma para a outra, e tudo o lê: o cursor e a seleção são
posicionados por ele, o bloco desenha as células que ele nomeia, um clique é o inverso dele (um ponto na
metade esquerda de um tab cai antes dele, na metade direita depois), as setas e o Backspace andam por
elemento, e os passos por palavra e os cliques duplos selecionam elementos inteiros. No web os elementos
vêm do `Intl.Segmenter`, que divide o texto como o `StringInfo` do .NET divide. Quais caracteres são
largos é uma tabela que o motor mantém, e ela é comparada, nos dois lados e para todo ponto de código,
com a convenção de terminal que o Bun embarcado do SDK segue (`CellWidthOracleTests`).

A tabela segue o Unicode que o Bun segue, que é o 17 desde que o SDK embarca o Bun 1.4.3 (*Desde
0.2.0-preview.62*). Os símbolos do I Ching e do Tai Xuan Jing, os numerais de varetas e os emojis que o
Unicode 16 e o 17 acrescentaram ocupam duas células, e um embedding, um override ou um isolate
direcional não ocupa nenhuma. Uma sílaba do Hangul escrita em jamos conjugáveis ocupa as duas células
da consoante: a vogal e a final fazem parte do elemento dela. Uma vogal ou uma final sem consoante
antes mantém uma célula, porque a fonte a desenha sozinha.

## Um espaço de coordenadas

*Desde **0.2.0-preview.21***  <!-- eq:since 0.2.0-preview.21 symbol="bool Standalone" src="src/eQuantic.UI.Components" -->

As marcas são desenhadas contra a SUPERFÍCIE que as segura, então nada pode rolar dentro dela. O
viewport vive FORA do `CodeSurface` (o editor o constrói), e a superfície viaja com o código:

```
Stack (as camadas, sempre lá)
 ├ Box (a laje, cortada)
 │  └ ScrollView (vertical, quando o editor é limitado; preenche o viewport)
 │     └ Row                ← existe com ou sem a calha, e estica o que segura
 │        ├ a calha         ← ao lado da rolagem lateral, dentro da vertical
 │        └ ScrollView (horizontal; preenche o viewport)
 │           └ CodeSurface  ← move com o código, então as marcas também
 │              └ CodeBlock ← Standalone = false: conteúdo cru, sem laje, sem viewport
 ├ o canto (a legenda)
 └ a barra de busca, enquanto está aberta
```

O código é a PRIMEIRA camada haja ou não alguma coisa sobre ele, a barra de busca incluída. Uma
superfície que se move na árvore é uma superfície nova para todo host: a rolagem dela recomeça no topo,
e no Photon o teclado aponta para um caminho que já não pertence a nada.

Errar isso não é sutil quando você procura, e é invisível até procurar: um bloco que rola DENTRO da
superfície põe o código num espaço e o cursor em outro. Role uma linha longa para o lado e o texto
viaja enquanto o cursor fica para trás; clique, e a coluna é lida como se nada tivesse rolado. Pôr o
viewport do lado de fora torna cada uma dessas somas verdadeira por construção: não sobra nada para
manter em sincronia.

Três consequências decorrem disso:

- **O conteúdo tem a largura do VIEWPORT, nunca menos que a linha mais longa.** Só preencher é por que a
  rolagem lateral nunca rolava: uma view de rolagem cujo conteúdo tem exatamente o tamanho dela não tem
  o que mover. Dimensionar só pelo código é o erro oposto: um clique no espaço vazio à direita de uma
  linha curta cairia em nada.
- **A largura volta DO layout** (`ViewportWidth`), do jeito que a altura já voltava. Os dois alvos
  discordam sobre o que preencher significa dentro de uma view de rolagem lateral (uma página resolve
  100% contra o rolador, o Photon mede o conteúdo sem limite no eixo da rolagem), e um número reportado é
  a aritmética com que os dois realizadores concordam.
- **A altura é do LAYOUT, nunca um número.** A largura mantém o número dela porque as marcas pintam de
  ponta a ponta nela. Um número para a altura errou duas vezes: a altura reportada pelo viewport vertical
  contava o espaço sob a barra de rolagem lateral, que o código não tem, e chegava um quadro atrasada. As
  duas views de rolagem preenchem os viewports delas (`ScrollView.FillViewport`), e a fileira estica a
  lateral até o viewport vertical, então o código é tão alto quanto o espaço sob a barra lateral,
  decidido no layout que dimensiona o viewport, nos dois alvos.

## A lista e as notas ficam na janela

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="struct SurfaceRoom" src="src/eQuantic.UI.Primitives" -->

O que um editor oferece e explica pertence à superfície, nas coordenadas dela, e é desenhado sobre a página. Três partes
dividem o trabalho:

- **O realizer diz o espaço.** `CodeSurface.OnRoomChanged` recebe um `SurfaceRoom`: a janela menos a distância que um painel
  `Anchored` guarda das bordas, e a parte da superfície que está à vista dentro de cada rolagem e de cada caixa que corta em
  volta dela. O Photon diz isso em cada quadro que desenha a superfície. A web mede quando um passe acaba de ser escrito,
  antes de o navegador pintar, em cada quadro enquanto algo aparece, e depois de uma rolagem ou de um redimensionamento
  enquanto nada aparece: uma lista cuja linha saiu da vista volta com ela.
- **`CodeOffers` posiciona, uma vez para os dois alvos**: o lado da linha, as linhas que cabem, a largura e a documentação.
  O editor guarda o espaço e só constrói de novo por causa dele enquanto algo aparece. Uma superfície que ainda não recebeu
  espaço nenhum, numa página escrita pelo servidor ou na primeira construção, é posicionada na vista do próprio editor.
- **O realizer desenha por cima.** No Photon, a lista e as notas passam pelo layout junto com a superfície e são emitidas no
  passe das camadas, sem corte, embaixo de uma camada aberta depois. No navegador, cada uma fica onde está no documento, então
  o campo continua nomeando a sua lista e um leitor de tela continua achando as linhas depois do campo, e sobe para o top
  layer do navegador, onde segue a superfície. A web mantém a escala em que a superfície é desenhada. O Photon mantém a
  transformação inteira.

As paradas de foco, os atalhos e as regiões vivas guardam o lugar da superfície no documento, seja o que for desenhado por
cima. O que não é desenhado, porque a linha saiu da vista ou porque nenhum lado tem espaço, avisa a sua sessão, que então não
recebe nenhuma tecla.

## O cursor volta para a vista

*Desde **0.2.0-preview.22***  <!-- eq:since 0.2.0-preview.22 symbol="revealCaret" src="src/eQuantic.UI.Runtime" -->

Andar com a seta para fora da borda de uma linha longa, ou para baixo além da última visível, rola o
cursor de volta para a vista. Duas coisas têm que estar certas, e cada uma é fácil de errar de um jeito
que parece implementado:

- **Qual elemento.** Cada toque de tecla reconstrói a árvore, então a superfície em que o handler rodou
  já está desanexada quando qualquer coisa roda depois, e o `scrollIntoView` num cursor desanexado tem
  sucesso em silêncio. A superfície carrega o caminho dela (`data-eq-code`), e a revelação resolve por
  ele.
- **Quando.** O render de uma tecla roda no fim da tarefa dela, mas um render que ele pede por sua vez
  espera o próximo frame ([Runtime](Runtime-pt-BR)), então a revelação espera o frame depois do próximo, o
  primeiro em que o cursor está com certeza onde a tecla o pôs, e TAMBÉM um timeout, o mesmo par que o
  agendador de render mantém para esse render, porque uma aba escondida ou estrangulada para de entregar
  frames e o render acontece de qualquer jeito.

## Numa página renderizada no servidor

*Desde **0.2.0-preview.58***  <!-- eq:since 0.2.0-preview.58 symbol="UNMEASURED_MARK" src="src/eQuantic.UI.Runtime" -->

O servidor escreve a superfície (o código, os cursores e a entrada dela), mas não tem fontes: ele mede
toda string com largura 0. Um componente cujo próprio `Build` mediu texto no servidor é marcado
(`data-eq-unmeasured`), e a hidratação desenha aquela subárvore de novo no cliente em vez de adotar uma
marcação construída sobre larguras que ninguém mediu. A calha de um bloco de código numa página
renderizada no servidor tem a largura dos números dela por causa disso.

## A metade web

O `CodeSurface` rebaixa para uma `div` com os cursores como filhos posicionados de forma absoluta e uma
TEXTAREA no cursor principal. Todo comportamento é do motor, chamado pelo `ICodeSurfaceModel`: o
controller, o documento, os tokenizadores e o histórico de desfazer são saída do eqc a partir do mesmo
C#, e nada no caminho do browser reimplementa um comportamento de editor, que é o único jeito de os dois
alvos não conseguirem divergir.

- **O `keydown`** leva só o que o keymap REIVINDICA como comando. Uma tecla que um `Shortcut` do app
  reivindicou não chega ao handler próprio de nenhum elemento, como no Photon.
- **O texto chega como input**, nunca do `keydown`: o `beforeinput` para digitação, teclas mortas, AltGr
  e ditado; os eventos de composição para um método de entrada, cujo texto é desenhado no documento
  enquanto é montado e é confirmado uma vez só; e os eventos `copy`, `cut` e `paste` da própria área de
  transferência. Uma superfície que lia caracteres do `keydown` perdia cada um desses.
- **O ponteiro** é mapeado pelo motor: um pressionamento, um arrasto que estende a seleção,
  Shift+clique, clique duplo e triplo (a contagem vem do pressionamento, que o Chrome reporta como 0 no
  `pointerdown` e só conta no `mousedown`).
- **Um ponteiro em repouso**, um movimento sem botão apertado, chega ao modelo como um hover, e sair da
  superfície como uma saída; uma nota desenhada sobre o código, o cartão, pega o ponteiro, então o
  código sob ela não ouve nada e um toque ali é da nota.
- **A superfície é achada pelo caminho dela** (`data-eq-code`) sempre que algo tem que acontecer depois
  do render (uma revelação, um pedido de foco), porque o render substitui o elemento em que um handler
  rodou.

O `code-editor.spec.ts` dirige a superfície do jeito que um browser dirige: um keydown com flags de
modificador, um evento de input, um pointerdown com coordenadas de cliente. Ele é a prova write-once do
editor: todo comportamento que o host nativo afirma é exercitado no caminho web também.
