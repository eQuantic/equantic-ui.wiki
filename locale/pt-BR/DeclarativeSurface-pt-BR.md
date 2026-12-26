# A superfície declarativa (autoria sem `new`)

> 🌐 Esta página em: [English](DeclarativeSurface) · **Português** · [Español](DeclarativeSurface-es) · [Français](DeclarativeSurface-fr) · [Deutsch](DeclarativeSurface-de)

Uma tela é C# puro em expressões: sem linguagem de marcação, sem cerimônia de builder, e sem `new`:

```csharp
public override VisualNode Build(ComponentContext context) =>
    Column(gap: Space.S4, children: [
        Text($"Contagem: {_count}", TypeRole.Display, context.Theme.TextPrimary),
        Row(gap: Space.S3, children: [
            Button("Somar", onPressed: () => SetState(() => _count++)),
            Button("Zerar", Variant.Outline, onPressed: () => SetState(() => _count = 0)),
        ]),
    ]);
```

Todo nome ali é um **método fábrica** chamado exatamente como o tipo que ele retorna. Não há import
para escrever: o SDK coloca a superfície do framework em escopo em cada arquivo do seu projeto, e os
seus próprios componentes entram nela automaticamente (veja abaixo).

Como os estilos são valores tipados em vez de strings CSS, o compilador confere a interface inteira,
layout e estilo incluídos, e a mesma classe renderiza no web e no nativo pelo [Photon](Photon-pt-BR).

## O contrato

- Uma fábrica é **chamada exatamente como o tipo dela**. `Column`, `Text`, `Button`.
- Ela **espelha um construtor parâmetro por parâmetro** (mesmos nomes, mesma ordem, mesmos padrões),
  então argumentos nomeados atravessam de `new X(…)` para `X(…)` sem mudança.
- Depois dos parâmetros espelhados, uma factory pode receber uma **cauda semântica** opcional:
  parâmetros que correspondem, um a um, a uma propriedade *init-only* pública do nó (mesmo nome,
  mesmo tipo), aplicados via object initializer. É assim que uma tela declarativa afirma o que os
  construtores deliberadamente não carregam:
  `Slider(value, onChanged, min:, max:, step:, label:)` e `LiveRegion(child, urgency:, label:)`.
- Um ajuste passa da cauda para o **construtor**, que a fábrica então espelha (#2122): `TextEntry(value, onChanged, label:, placeholder:, disabled:, obscure:, description:, invalid:, onSubmit:, onFocusChanged:, kind:, formatter:, role:, autofocus:, selectOnFocus:, lines:)` recebe assim cada ajuste de um campo de texto, e `Pressable(child, onPressed, label:, selected:, disabled:, expanded:, role:, canRequestFocus:, mixed:, treePlace:)` e `Link(destination, child, label:, current:, opensBeside:, keepsPosition:)` recebem cada um dos seus. Um initializer que define um deles não compila mais.
- Nós contêineres recebem um parâmetro **`children`** ao final, escrito como expressão de coleção.
- **Não há sobrecargas**. A superfície transpila para um gêmeo JavaScript, e métodos JS não podem
  sobrecarregar, então cada tipo tem UMA fábrica canônica.

### Toda fábrica recebe uma chave

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="string? key = null, VisualNode[]? children = null" src="src/eQuantic.UI.Components" -->

A chave de um nó é a sua identidade entre os irmãos, e toda fábrica a recebe como a sua última cauda, antes dos
`children` de um contêiner: as do SDK e as que o gerador escreve para os seus próprios componentes. Uma lista com a
chave do que mostra mantém o elemento de cada item quando uma reconstrução insere, remove ou reordena os itens, na web
e no Photon, com o foco, a rolagem e o estado que o elemento tinha.

```csharp
Column(children: [.. orders.Select(order =>
    Pressable(Text(order.Title), () => Open(order), label: order.Title, key: order.Id))])
```

Sem chave, cada elemento fica no seu lugar e recebe o item que agora está ali. Um componente cujo construtor recebe uma
`key` própria a mantém como a que a sua fábrica espelha. (#2500)

### Layout é parâmetro, não inicializador

*Desde **0.2.0-preview.13***  <!-- eq:since 0.2.0-preview.13 symbol="public Row(float gap = 0, MainAlign main" -->

```csharp
Row(gap: Space.S3, main: MainAlign.SpaceBetween, cross: CrossAlign.Start, children: [ … ])
Column(gap: Space.S2, wrap: true, runGap: Space.S4, children: [ … ])
Text("42", TypeRole.Display, align: TextAlignment.Center, tabular: true)
```

### Semântica também é parâmetro

*Desde **0.2.0-preview.45***  <!-- eq:since 0.2.0-preview.45 symbol="bool? selected = null, bool disabled = false" -->

Um botão só-ícone que o VoiceOver sabe nomear, um item de navegação que AFIRMA estar selecionado,
o link da página em que o leitor está, tudo alcançável sem sair da forma de factory:

```csharp
Pressable(Icon(Icons.Search), onPressed: Search, label: "Search", selected: true)
Link("/inbox", Icon(Icons.Mail), label: "Inbox", current: true)
TextEntry(_password, OnPassword, label: "Password", obscure: true)
```

#### Um toque que deixa o foco onde estava

*Desde **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="PressableRole role = PressableRole.Button, bool canRequestFocus = true" src="src/eQuantic.UI.Components" -->

Um controle tocado enquanto o teclado fica onde está, o botão de uma barra de formatação ao lado do
texto que ele formata ou uma linha de sugestões debaixo de um campo, diz isso com
`canRequestFocus: false`: o toque roda, e o foco fica onde estava.

```csharp
Pressable(Icon(Icons.Check), onPressed: Apply, label: "Apply", canRequestFocus: false)
```

### Layout também é parâmetro

*Desde **0.2.0-preview.46***  <!-- eq:since 0.2.0-preview.46 symbol="SizeValue width = default, SizeValue height = default," src="src/eQuantic.UI.Components" -->

Um contêiner que preenche o pai (o layout mais comum que existe) também dispensa o `new`:
`Column`, `Row`, `Grid`, `Stack`, `ScrollView` e `ListView` recebem `width` e `height` antes de
`children` (um `SizeValue`; omitir é Hug, exatamente o que um initializer sem eles significa), e
`Pressable` recebe seu `role` de composto.

```csharp
Row(gap: Space.S2, width: SizeValue.Fill, children: [ … ])
Column(height: SizeValue.Fill, children: [ ScrollView(list, height: SizeValue.Fill) ])
Pressable(Text("Overview"), Select, selected: true, role: PressableRole.Radio)
```

`Stack` recebe dois knobs antes de `children`, então o children dele é nomeado,
`Stack(Alignment.Center, children: [ … ])`, como o de todo outro contêiner.

### E os controlos de configuração

*Desde **0.2.0-preview.46***  <!-- eq:since 0.2.0-preview.46 symbol="new Switch(on, onChanged) { Label = label, Disabled = disabled }" src="src/eQuantic.UI.Components" -->

Mais três, pela mesma regra. Um `Switch` se anuncia e fica inerte enquanto um lote se aplica; um
`Checkbox` também fica inerte; e o `SegmentedControl` tem uma factory própria, então uma faixa de abas
se escreve sem `new`.

```csharp
Switch(on: item.Enabled, onChanged: Toggle, label: item.Name, disabled: applying)
Checkbox(includeSystem, onChanged: Flip, title: "Incluir ficheiros de sistema", disabled: scanning)
SegmentedControl(["Apps", "Itens de arranque"], selected, onChanged: Pick, stretch: false)
```

Uma lista de switches sem nomes é uma lista de controlos idênticos para a tecnologia assistiva, que é
porque o `label` vem primeiro deles.

### Um link precisa de um sítio onde chegar

*Desde **0.2.0-preview.46***  <!-- eq:since 0.2.0-preview.46 symbol="public string? Bookmark" src="src/eQuantic.UI.Primitives" -->

O `Bookmark` nomeia um lugar da tela que um link consegue alcançar: o `Link("#features", …)` chega
ao nó que diz `Bookmark = "features"`.

```csharp
new Box(SectionStyle, Column(children: [ … ])) { Bookmark = "features" }
```

Deliberadamente **não** é o `Key`, e a confusão custou a um site a navegação inteira da landing mais o
rail "nesta página" das docs: um Key é identidade de reconciliação, única só entre IRMÃOS, e numa
lista é tipicamente "1", "2", "3", e projetar isso num nome de tela inteira colide na primeira lista
repetida. Um nó pode ter os dois.

Nada valida o valor além de vazio, de propósito: bookmarks são frequentemente GERADOS (um rail de
documentação faz slug dos títulos que encontra), e recusar um duplicado em tempo de build faria uma
página falhar porque a fonte que ela renderiza ganhou um título repetido.

Na web vira o `id` do elemento, e o realizador dá-lhe **espaço para aterrar**: um navegador rola o
alvo até ao topo, então debaixo de um cabeçalho fixo ele chegaria escondido. O offset é medido do
sticky que a app já declarou, nunca um número repetido na página: um site tem 60dp de nav na landing
e 56dp de topbar nas docs e não declara nenhum. No Photon fica inerte hoje: um bookmark é um sítio
para onde rolar, e rolagem programática ainda está à frente.

### O que mais é parâmetro, e o que não é

`Row` e `Column` recebem `main`, `cross`, `wrap`, `runGap` e `padding`; `Text` recebe `align`,
`mono`, `tabular` e `styleOverride`. São parâmetros, e não propriedades init-only, porque definir uma
propriedade exige um inicializador de objeto, que exige `new`, e `new` é exatamente o que essa
superfície remove: uma linha que centraliza o conteúdo continua na superfície.

Largura, altura, fundo e raio de canto deliberadamente **não** são parâmetros de um flex: um flex
carregando isso é um `Box` embrulhando um flex, e as propriedades já dizem isso.

O `styleOverride` do `Text` é a saída de uma escala de tipo fechada. Os degraus são o padrão certo, e
um design que passa por cima deles em todo lugar deixou de ter escala, mas uma escala fechada sem
saída acaba contornada aninhando um `HtmlElement` cru, o que é pior, porque só funciona num alvo.

`children` vem ao final (o contrato de contêiner), então os botões ficam entre ele e o `gap`, e uma
chamada que passa o `gap` por posição nomeia o children: `Column(Space.S3, children: [ … ])`.

Propriedades `init` mais raras mantêm a forma construtor + inicializador; as fábricas são açúcar
sobre os mesmos tipos, nunca uma segunda API:

```csharp
Box(new BoxStyle { Padding = EdgeInsets.All(Space.S4), Background = theme.Surface },
    Text("Continua o mesmo Box", TypeRole.BodyM))
```

Records de valor (`GridTrack`, `DialogAction`, `NavItem`) deliberadamente **não** têm fábricas: eles
são dado, e o `new(…)` com tipo alvo já lê bem.

## Os seus componentes entram nela

Defina um componente; o build gera a fábrica dele. Nada para registrar, nada para importar:

```csharp
// Components/StatTile.cs
public sealed class StatTile : StatelessComponent
{
    public StatTile(string label, string value) { Label = label; Value = value; }
    public string Label { get; init; }
    public string Value { get; init; }
    public override VisualNode Build(ComponentContext context) => /* … */;
}
```

```csharp
// Pages/HomePage.cs, sem using, sem new
Row(gap: Space.S3, children: [
    StatTile("Contagem", $"{_count}"),
    StatTile("Dobro", $"{_count * 2}"),
])
```

Um gerador de código lê a compilação, encontra os componentes, e escreve uma classe estática `AppUI`
mais o `global using static` que a põe em escopo. Ele fica em passo com os seus componentes porque é
gerado a partir deles.

**Páginas não ganham fábrica.** Uma `[Page]` é alcançada pela rota dela, nunca composta na mão.

### Os componentes de um projeto referenciado entram também

*Desde **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="_EQuanticFactoryReferences" src="src/eQuantic.UI.Sdk" -->

```csharp
// SharedLibrary.Web/Pages/HomePage.cs: Wordmark é declarado na biblioteca de classes que ele referencia
Column(gap: Space.S4, children: [
    Wordmark(),
    Text(Strings.Title, TypeRole.Heading),
])
```

Um componente declarado numa biblioteca de classes que o app referencia com um `ProjectReference`
ganha a fábrica dele como os do próprio app, sem configuração e sem atributo. O build já sabe quais
referências vieram de projetos (as que ele compila a partir do código-fonte para o browser) e entrega
esse conjunto ao gerador, que lê os componentes públicos delas com as mesmas regras. Um componente que
veio de um pacote não ganha nenhuma: o browser não tem módulo dele para construir. Quando o app e uma
biblioteca declaram um componente com o mesmo nome, o do app mantém a fábrica, e o EQ3102 nomeia o
outro. A superfície continua no namespace do seu app.

### Num app Photon também

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="_EqFactoryReferences" src="src/eQuantic.UI.Sdk.Native" -->

```csharp
// Screens/HomeScreen.cs de um app Photon: o StatTile acima, sem using, sem new
Row(gap: Space.S3, children: [
    StatTile("Count", $"{_count}"),
    StatTile("Doubled", $"{_count * 2}"),
])
```

Um app construído com `eQuantic.UI.Sdk.Native` ganha as fábricas dele pelas mesmas regras: os componentes do próprio
app e os públicos dos projetos que ele referencia. Assim, um arquivo que um app web e um app Photon compilam
lê-se igual nos dois. Uma classe `[FormModel]` também ganha o formulário dela, como [Formulários](Forms-pt-BR)
descreve. A chave abaixo deixa as fábricas de fora, e os formulários ficam.

### Um membro `required` se define com `new`

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="AFactoryCanCall" src="src/Shared" -->

```csharp
public sealed class Invoice : StatelessComponent
{
    public required string Number { get; init; }
    public override VisualNode Build(ComponentContext context) => Text(Number);
}

public static class Orders
{
    public static VisualNode First() => new Invoice { Number = "2026-041" };
}
```

Um componente com um membro `required` não ganha fábrica, nem num app web nem num app Photon: a fábrica recebe os
parâmetros do construtor, e esse membro é de quem chama definir, no inicializador. Faça do membro um parâmetro do
construtor para ter a fábrica, ou faça [o construtor que a fábrica espelha](#qual-construtor-é-espelhado) defini-lo e dizer
isso com `[SetsRequiredMembers]`.

Um construtor que recebe um `ref` ou um `out` também deixa o componente sem fábrica, e um componente assim também é
composto com `new`.

### Qual construtor é espelhado

O **mais largo**, a mesma regra que o transpilador aplica quando colapsa sobrecargas de construtor,
para que a fábrica e o construtor emitido nunca discordem. Quando o mais largo não é o que você quer
oferecer, eleja outro:

```csharp
public sealed class Badge : StatelessComponent
{
    [UiFactory]
    public Badge(string label) { … }              // ← este ganha a fábrica
    public Badge(string label, int count, bool dot) { … }
}
```

### Diagnósticos

| Código | Severidade | Significado |
|---|---|---|
| `EQ3101` | Erro | Dois construtores de um componente estão marcados com `[UiFactory]`. Uma eleição precisa de um único vencedor. |
| `EQ3102` | Aviso | Dois componentes compartilham um nome, então só um pode ser dono daquela fábrica. Renomeie um, ou construa o outro com `new`. |

### Desligando

```xml
<PropertyGroup>
  <EqGenerateFactorySurface>false</EqGenerateFactorySurface>
</PropertyGroup>
```

Os seus componentes passam a compor com `new`, exatamente como antes.

## A única aresta afiada: uma fábrica sombreia o tipo dela

Um método chamado como um tipo **sombreia aquele tipo** em qualquer arquivo onde a superfície esteja
em escopo. Isso só morde tipos que chegam por um `using`, ou seja, os do framework, não os seus:

```csharp
Spacer.Fixed(34)   // ✗ CS0119: `Spacer` liga ao método fábrica
Panel.Empty("x")   // ✓ seu próprio tipo, declarado no seu namespace, vence
```

O C# resolve nomes declarados no **namespace atual** antes dos imports `using static`, então os seus
componentes nunca são sombreados pelas próprias fábricas, e você nunca precisa do contorno abaixo.

Isso vale no namespace do próprio componente. De outro, onde um arquivo traz o componente com um
`using` no topo, a factory e o tipo chegam no mesmo nível e o C# ficaria com o método, o que
tornaria `ProductEditor.Toggled(true)` CS0119 ali. Por isso o gerador escreve um alias `global using` para
cada componente seu que declara um membro estático, que vence os dois, e a factory continua respondendo a
uma chamada do nome. Não escreve nenhum para um componente com o nome de um tipo que um arquivo seu
importa de outro lugar (`Timer`, ao lado de `System.Threading`), onde o alias mudaria o que aquele arquivo
quer dizer.

Os statics do próprio framework que ficam atrás de um nome de fábrica ganham uma fábrica com nome
próprio:

| Em vez de | Escreva |
|---|---|
| `Spacer.Fixed(34)` | `Gap(34)` |
| `Badge.AsDot(variant)` | `DotBadge(variant)` |

Um teste de conformidade percorre cada fábrica, procura statics no tipo que ela sombreia, e falha
nomeando-os até que cada um tenha uma fábrica com nome próprio, para que uma terceira não possa
aparecer despercebida.

### Um glifo de pacote, pelo mesmo `Icon`

*Desde **0.2.0-preview.57***  <!-- eq:since 0.2.0-preview.57 symbol="static Icon Icon(IconGlyph glyph" -->

Um glifo de pacote não precisa de fábrica própria: o `Icon` tem **um** construtor, que recebe o
`IconGlyph` que um pacote de ícones entrega, e o enum `Icons` curado do framework se converte em um
`IconGlyph`, então o `Icon(...)` espelhado desenha os dois: veja
[Ícones](Icons-pt-BR#glifos-de-pacote-write-once).

```csharp
using eQuantic.UI.MaterialSymbols;

Icon(MaterialSymbolsIcons.PlayArrowRounded)       // o catálogo de qualquer pacote de ícones
Icon(Icons.Check)                                  // o conjunto curado
```

## Como isso chega ao browser

A superfície gerada é escrita em disco (`EmitCompilerGeneratedFiles`) porque **o eqc lê arquivos, não
a compilação C#**: uma fábrica que a sua página chama tem que fazer parte do que o transpilador
enxerga, ou a chamada resolve para nada e o JavaScript emitido degrada em silêncio. Depois ela é
transpilada em módulos como uma classe sem estado, uma função para cada factory, então `AppUI$statTile(…)`
existe no bundle ao lado de `UI$column(…)`, e uma página importa as factories que chama e nenhuma outra.

> **O que um gerador deixa vai com ele.** O compilador não remove arquivo gerado nenhum, então um
> componente que você apaga, ou um gerador que você renomeia ou remove, deixaria a última saída para
> o eqc ler: um tipo fantasma, ou uma segunda cópia de um vivo. O SDK remove isso sozinho: depois de
> uma compilação que roda, um arquivo gerado que ela não escreveu é apagado, e o log do build diz
> qual. Não é preciso `dotnet clean`.

## Veja também

- [Componentes write-once](WriteOnceComponents-pt-BR): a arquitetura sobre a qual a superfície repousa
- [Componentes](Components-pt-BR): o catálogo a que cada fábrica corresponde
- [Design System](DesignSystem-pt-BR): os tokens tipados de que os argumentos são feitos
