# Ecossistema de ícones

> 🌐 Esta página em: [English](Icons) · **Português** · [Español](Icons-es) · [Français](Icons-fr) · [Deutsch](Icons-de)

O eQuantic.UI oferece um ecossistema de ícones abrangente e extensível. Ele suporta vários conjuntos de ícones populares prontos para uso, todos integrados por um modelo de componente unificado.

## 🚀 Começo rápido

Para usar ícones no seu projeto, instale o pacote do conjunto desejado e o pacote de componentes.

```bash
dotnet add package eQuantic.UI.Components
dotnet add package eQuantic.UI.Lucide
```

### Uso

Nada para registrar. Um pacote é um **catálogo de `IconGlyph`**: você nomeia o glifo que quer e o
compilador embute só aquele:

```csharp
using eQuantic.UI.Lucide;

Icon(LucideIcons.Search)
Icon(LucideIcons.Check, size: 20)
```

Os tamanhos são a escala de tamanhos de ícone (16 / 20 / 24 / 32). Para um tamanho fora dessa lista, o
`Vector(glyph, size)` desenha os mesmos caminhos sem o contrato de ícone, e o
`Vector(glyph, size, height: h)` dá a uma figura não quadrada o aspecto próprio dela (desde a
0.2.0-preview.28; o conector de um diagrama foi o caso). O mesmo `Icon(...)` recebe o enum
`Icons` curado do próprio framework: um membro curado se converte em `IconGlyph`, então
`Icon(Icons.Check)` e `Icon(LucideIcons.Check)` chegam à mesma fábrica.

Como você nomeia o glifo, nada resolve em tempo de execução e dois pacotes nunca podem discordar
sobre um nome: não há busca a se perder.

| Pacote                             | Descrição                                                       |
| ---------------------------------- | --------------------------------------------------------------- |
| `eQuantic.UI.Lucide`               | Ícones bonitos e consistentes (conjunto padrão).                |
| `eQuantic.UI.Heroicons`            | Ícones SVG feitos à mão pelos criadores do Tailwind CSS.        |
| `eQuantic.UI.RadixIcons`           | Um conjunto nítido de ícones 15×15 desenhado pelo time do Radix UI. |
| `eQuantic.UI.TablerIcons`          | Mais de 4200 ícones pixel-perfect para design web.              |
| `eQuantic.UI.FontAwesome6.Solid`   | O conjunto de ícones mais popular do mundo (variante Solid).    |
| `eQuantic.UI.FontAwesome6.Regular` | Ícones Font Awesome 6 Regular.                                  |
| `eQuantic.UI.FontAwesome6.Brands`  | Ícones de marcas do Font Awesome 6.                             |
| `eQuantic.UI.Phosphor`             | Uma família flexível de ícones para interfaces, diagramas e mais. |
| `eQuantic.UI.SimpleIcons`          | Mais de 3000 ícones SVG de marcas populares.                    |
| `eQuantic.UI.BootstrapIcons`       | Biblioteca livre, de alta qualidade e open source, com mais de 2.000 ícones. |
| `eQuantic.UI.Iconoir`              | Um conjunto de alta qualidade com mais de 1500 ícones open source. |
| `eQuantic.UI.MaterialSymbols`      | Os Material Symbols do Google: 16.284 glifos, o maior pacote aqui. |

## Glifos de pacote, write-once

*Desde **0.2.0-preview.7***  <!-- eq:since 0.2.0-preview.7 symbol="MaterialSymbols" -->

Um pacote de ícones é um **catálogo de `IconGlyph`**: dados de caminho neutros em relação ao alvo,
então a mesma entrada serve o realizador web como SVG inline e o atlas nativo como geometria de
glifo. Desenhe um com `Icon`:

```csharp
using eQuantic.UI.MaterialSymbols;

Icon(MaterialSymbolsIcons.PlayArrowRounded)
Icon(MaterialSymbolsIcons.ExpandMore, size: 20)
```

Uma fábrica para todo glifo: o `Icon` recebe um `IconGlyph`, e um membro curado de `Icons` se
converte em um, então a superfície declarativa mantém a regra de não ter sobrecargas com um nome só.
Os tamanhos são a escala de tamanhos de ícone (16 / 20 / 24 / 32); para qualquer coisa fora dela, o
`Vector(glyph, size)` desenha os mesmos caminhos sem o contrato de ícone, e um argumento `height:`
liberta a caixa do quadrado.

**Você paga pelo que nomeia.** O eqc embute apenas os glifos que uma página realmente referencia: uma
página que usa dois glifos do Material Symbols emite um módulo de 627 bytes, de um catálogo cuja
fonte tem ~8 MB. O tamanho do pacote é um custo de build, não de download.

### Uma nota sobre o Material Symbols

O Google publica o Material Symbols como uma **fonte** variável com os eixos `FILL`, `wght`, `GRAD` e
`opsz`, e os três cortes (outlined, rounded, sharp) são o que aqueles eixos resolvem. Uma display
list de GPU não sabe desenhar uma fonte, então este pacote carrega os caminhos já resolvidos: o corte
vive no **nome** do ícone (`Home`, `HomeRounded`, `HomeSharp`) e não há eixo `FILL`, então `X` e
`XOutline` são duas entradas. Os nomes são os do Iconify em PascalCase, então
`material-symbols:play-arrow-rounded` é `PlayArrowRounded`.

Ele também é o pacote mais pesado que o framework publica (~13 MB de assembly contra os 8 do
Phosphor), e uma app com trimming não carrega esse peso. Veja abaixo.

## Um pacote entrega os glifos que a sua app nomeia

*Desde **0.2.0-preview.47***  <!-- eq:since 0.2.0-preview.47 symbol="public static IconGlyph AArrowDown => new(" src="src/eQuantic.UI.Lucide" -->

Uma app publicada carrega os ícones que USA, não o pacote que referenciou. Medido no maior deles: o
assembly do pacote passa de **14.558.720 bytes para 7.680**, e um publish que o carregava passa de
35.256 KB para 20.952 KB — 41% mais pequeno, para uma app que desenha um punhado de glifos de entre
16.284.

Nada para configurar e nada para nomear. Vem da FORMA em que os pacotes são gerados: um
inicializador de campo compila para um único construtor estático da classe inteira, e um construtor
estático não é removível — portanto um pacote de campos viaja inteiro, todo ele, para desenhar
cinco glifos. Uma propriedade de corpo-expressão é um corpo de método separado, e o trimmer de IL
descarta os que ninguém chama:

```csharp
// um campo: um construtor estático, 16.284 glifos, não removível
public static readonly IconGlyph Camera = new("camera", "M14.5 4h-5L7 7", …);

// uma propriedade: um corpo de método por glifo, e o trimmer guarda os que você nomeia
public static IconGlyph Camera => new("camera", "M14.5 4h-5L7 7", …);
```

**Precisa do `PublishTrimmed`,** que é o que faz o trimmer correr de todo. Sem ele o pacote viaja
inteiro, portanto "escolha um pacote menor" é o conselho para um publish sem trimming. Com ele, o
tamanho do pacote deixa de ser razão para escolher um conjunto em vez de outro — escolha os ícones
que ficam bem.

## Arte a partir de um arquivo `.svg`

*Desde **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="class Drawing" src="src/eQuantic.UI.Primitives" -->

Um ícone é uma path num tint só. Um LOGO são várias formas, cada uma na cor que o designer
escolheu: isso é o `Drawing`, e é o nó que você aponta para um arquivo.

Ponha o arquivo na pasta `Assets` do app e ele vira um membro tipado, tanto na web quanto num dispositivo:

```csharp
// Assets/mark.svg  →  Vectors.Mark
column.Add(new Drawing(Vectors.Mark, width: 240, label: "eQuantic"));
```

A leitura acontece em **tempo de build**: nada lê arquivo em runtime em nenhum dos alvos, porque o
browser não consegue e um app nativo estaria carregando a arte duas vezes. Um membro tipado em vez
de uma string de caminho, pelo mesmo motivo que o resto deste SDK gera superfícies: `Vectors.Mark` é
erro de compilação quando está errado, e `Drawing("mark.svg")` é um espaço em branco em runtime.

Um número só mantém o **aspecto da própria arte** (um ícone assume quadrado porque é isso que um
ícone é; um logo espremido é um logo errado). Dê os dois para letterbox ou esticar de propósito.

**Tingir.** Uma forma que o arquivo deixou como `currentColor` é a arte pedindo para ser tingida, então
passe `tint:` e ela segue, enquanto toda forma que escolheu a própria cor ignora. Na web a palavra
`currentColor` chega ao markup e o tint vai como `color` do CSS, então a cascata pode responder; no
Photon cada forma é rasterizada e pintada na cor dela.

```csharp
new Drawing(Vectors.Mark, 240, tint: theme.TextPrimary)   // a metade monocromática segue o tema
```

**O subset**, nomeado como o do Markdown. Entendidos: `viewBox`, `path`, `rect` (com `rx`/`ry`),
`circle`, `ellipse`, `line`, `polyline`, `polygon`, `g` aninhado, `transform`
(translate / scale / rotate / skew / matrix, **assado na path data** em vez de carregado), `fill`,
`stroke`, `stroke-width`, `fill-rule`, as três opacidades, as mesmas propriedades escritas num
atributo `style`, e cores como `#rgb` / `#rrggbb` / `#rrggbbaa` / `rgb()` / `rgba()` / `none` /
`currentColor` / os nomes básicos. Descartados, de propósito: patterns, `clipPath`, `mask`,
`filter`, `use`, `image` e `text`: cada um precisa de um paint server que este modelo não comporta,
ou de uma fonte. Essas formas chegam FALTANDO em vez de preenchidas com uma cor que ninguém
escolheu, e o build diz qual arquivo pulou.

### Na largura da coluna

*Desde **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="public Drawing(VectorDrawing artwork, SizeValue width" src="src/eQuantic.UI.Primitives" -->

A largura é um `SizeValue`, então `SizeValue.Fill` toma a largura que o
pai oferece e o aspecto da arte decide a altura: um mapa numa coluna responsiva, que nenhum número
diz para toda janela. A web escreve `width: 100%` e `aspect-ratio`; o Photon resolve a largura como
resolve a de um canvas e pinta na caixa que diagramou. Uma altura que você der continua vencendo.
Um fill numa largura que o pai dimensiona pelo próprio conteúdo não tem o que preencher e fica com
largura zero, como um canvas, e um desenho recusa `SizeValue.Hug`, já que não tem conteúdo para abraçar.

```csharp
column.Add(new Drawing(Vectors.Mark, SizeValue.Fill, label: "eQuantic"));
```

### Uma corrida de cores

*Desde **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="VectorGradient" src="src/eQuantic.UI.Primitives" -->

`linearGradient` e `radialGradient` são entendidos, com as paradas deles, em qualquer unidade (o
`objectBoundingBox`, que é o padrão, é uma FRAÇÃO da caixa da própria forma; o `userSpaceOnUse`
mede na grade do viewBox), e o `href` é seguido quando dois gradientes compartilham a paleta. Os
defs são lidos numa passagem própria, então um preenchimento pode nomear um gradiente que o arquivo
declara depois dele, que é o que metade dos exportadores do mundo escreve.

Cada alvo pinta a corrida do jeito que ele sabe nativamente. No web a arte carrega os próprios
`defs` e cada forma nomeia um com `url(#…)`, então o browser interpola no tamanho em que a caixa
acabar; o id é um hash do próprio gradiente, então uma corrida usada por duas formas é declarada uma
vez e o servidor e o gêmeo cliente chegam na mesma string. No Photon a máscara de alpha que o
rasterizador faz é preenchida com a paint de gradiente do engine, a mesma que o TEXTO em degradê
usa: nenhum comando de desenho e nenhum ponto de entrada no shader só para isso.

Duas cercas: uma corrida atravessa com **duas paradas** no Photon (a primeira e a última, porque a
paint do engine interpola entre um par; multi-parada é fatia dele), e o `gradientTransform`, o
`spreadMethod` e o ponto focal de um radial são descartados. Um paint server que o leitor não
entende não pinta NADA.

### Formas que são entradas

*Desde **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="public bool IsInput => OnPressed" src="src/eQuantic.UI.Primitives" -->

Uma forma pode ser uma entrada além de pintura: um concelho num mapa, um lugar numa planta. Dê a uma
`VectorShape` um `OnPressed` e ela é pressionada onde o seu path é pintado, pela sua própria regra de
preenchimento, nunca pela caixa que a envolve, e um toque perto de uma fronteira vai para a região em
que o dedo está. O Tab chega a cada forma de entrada na ordem do desenho, Enter e Espaço pressionam-na,
e o foco do teclado traça o seu contorno na cor de foco do tema. Ela é anunciada como um botão com o
nome do seu `Label`, com `Selected` como estado, e o desenho que a contém é um grupo em que um leitor
de tela entra, com ou sem rótulo.

```csharp
var shapes = concelhos.Select(concelho => new VectorShape(concelho.Path, VectorPaint.Solid(concelho.Fill))
{
    Label = concelho.Name,
    OnPressed = () => Choose(concelho.Id),
    Selected = concelho.Id == chosen,
    Hover = new StyleDiff { Background = theme.SurfaceSubtle },
}).ToList();

column.Add(new Drawing(new VectorDrawing(0, 0, 300, 200, shapes), SizeValue.Fill, label: "Porto district"));
```

`Hover` aplica um `StyleDiff` sobre a pintura da forma enquanto o ponteiro está sobre ela, pelos
membros que um path tem: `Background` é o seu preenchimento, `Border` (quatro lados iguais, sólida, sem alinhamento nem sobreposição) o seu traço,
e `Opacity` a sua opacidade. Um diff que defina outra coisa (uma elevação, um gradiente, um desfoque,
uma transformação, sombras) é recusado quando a forma é construída, porque um path não tem onde
desenhá-la. `Selected` é o que um leitor ouve; o que o olho vê é o preenchimento que der à forma
escolhida.

Na web cada forma de entrada é um `path` com o papel de botão, uma paragem de Tab e eventos de ponteiro
tomados dentro do seu preenchimento. No Photon o host testa o toque contra o path e dá a cada forma uma
identidade própria, para que o toque, o foco, a ativação por um leitor e a semântica nomeiem a mesma
região. O sample do dashboard mostra uma em `/map`.

## Como um ícone chega à tela

Um ícone é um VALOR, não um serviço. O `Icons.Heart` se converte em um `IconGlyph` — um nome, um path, e se é
traçado ou preenchido — e o nó `Icon` o desenha. O realizador web escreve um `<svg>` inline; o
realizador Photon rasteriza o path uma vez e o guarda em cache. Não há registro nenhum a consultar nem
nada para registrar.

Não há interface de provedor: um provedor só sabe responder no alvo para o qual foi escrito, e um
ícone tem que ser o mesmo ícone em três.

## Um ícone no tamanho que o seu design declara

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="static void Require(float size, string parameter)" src="src/eQuantic.UI.Primitives" -->

Um `Icon` e um `Spinner` são desenhados em qualquer tamanho acima de zero, em dp, e também os ícones de uma caixa que
declara `ContentStyle.IconSize`. Os tamanhos pertencem a um design system, então um tema declara os seus: os quatro do
Photon são `IconSize.Sm`, `Dense`, `Md` e `Lg` (16, 20, 24 e 32), e o `MaterialTheme` desenha os ícones de um botão,
de um chip e de um stepper nos 18dp do Material.

```csharp
Row(gap: Space.S2, children: [
    Icon(Icons.Search, size: 18),
    Icon(Icons.Search, size: IconSize.Lg),
    Spinner(size: 40),
])
```

Um ícone que não nomeia tamanho toma o que a caixa em volta declara, e 24 onde nenhuma declara. O Photon rasteriza o
glifo nos pixels do dispositivo que ele cobre, então 18 é tão nítido quanto 24. Zero, um número negativo e um número sem
fim são recusados quando o ícone é construído, no servidor e no navegador, com uma `ArgumentOutOfRangeException`.

## Os seus próprios ícones

Duas formas, ambas sem provedor:

- **Um arquivo `.svg`** em `Assets/` vira um `Vectors.Mark` em tempo de build — veja
  [Arte a partir de um arquivo `.svg`](#arte-a-partir-de-um-arquivo-svg) acima.
- **Um `IconGlyph` que você constrói**, quando já tem os dados do path:

```csharp
public static class MeusIcones
{
    // Uma propriedade e não um campo, de propósito: um pacote de campos compila para um único
    // construtor estático e viaja inteiro, que é do que trata a nota sobre trimming acima.
    public static IconGlyph Logo => new("logo", "M12 2L2 7l10 5 10-5-10-5z", IconGlyphStyle.Fill);
}

Icon(MeusIcones.Logo, size: IconSize.Lg)
```
