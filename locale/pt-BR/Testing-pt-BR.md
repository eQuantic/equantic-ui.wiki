# Testes de componentes

> 🌐 Esta página em: [English](Testing) · **Português** · [Español](Testing-es) · [Français](Testing-fr) · [Deutsch](Testing-de)

*Desde **0.2.0-preview.68***  <!-- eq:since 0.2.0-preview.68 symbol="class ComponentTester" src="src/eQuantic.UI.Testing" -->

O `eQuantic.UI.Testing` desenha um componente como um browser o recebe, sem browser, para que os
seus testes possam conduzi-lo e ler o que ele mostra. Funciona num projeto comum de xUnit, NUnit ou
MSTest: não há fixture para copiar, e ele não depende de framework de teste nenhum, então você faz
as asserções com o seu.

Um teste encontra um controle pelo **nome que um leitor de tela anuncia**, do jeito que uma pessoa
que não vê a página o encontra, e nunca por uma classe ou por uma posição no markup. Um teste escrito
assim continua passando enquanto o layout muda, e falha quando o rótulo muda.

## Preparar

Um projeto de testes referencia a sua app e o pacote:

```bash
dotnet new xunit -n MyApp.Tests
dotnet add MyApp.Tests package eQuantic.UI.Testing
dotnet add MyApp.Tests reference MyApp
```

## Um card sem estado

O componente, na sua app:

```csharp
public sealed class ProfileCard(string name, string role) : StatelessComponent
{
    public override VisualNode Build(ComponentContext context) => Card(Column(gap: Space.S2, children:
    [
        Text(name, TypeRole.Title, headingLevel: 2),
        Text(role, TypeRole.BodyM),
    ]));
}
```

O teste:

```csharp
[Fact]
public void AStatelessCard()
{
    using var tester = new ComponentTester();

    tester.Pump(new ProfileCard("Ana Lima", "Engineer"));

    var name = tester.Find("Ana Lima");
    Assert.Equal(SemanticRole.StaticText, name.Role);
    Assert.Equal(2, name.HeadingLevel);
    Assert.Equal(["Ana Lima", "Engineer"], tester.Semantics.Select(stop => stop.Name));
}
```

## Um formulário com estado

```csharp
public sealed class SignupForm : StatefulComponent
{
    private string _email = "";
    private string? _welcome;

    public override VisualNode Build(ComponentContext context) => Column(gap: Space.S3, children:
    [
        TextInput(_email, email => SetState(() => _email = email), title: "Email"),
        Button("Sign up", onPressed: () => SetState(() => _welcome = $"Welcome, {_email}")),
        Text(_welcome ?? ""),
    ]);
}
```

```csharp
[Fact]
public void AStatefulForm()
{
    using var tester = new ComponentTester();
    tester.Pump(new SignupForm());

    tester.EnterText("Email", "ana@example.com");
    tester.Tap("Sign up");
    tester.Pump();

    Assert.Equal("ana@example.com", tester.Find(SemanticRole.TextField, "Email").Value);
    Assert.Equal(SemanticRole.StaticText, tester.Find("Welcome, ana@example.com").Role);
}
```

`Tap` e `EnterText` não desenham nada: como um browser, o testador desenha o próximo frame quando
você pede, com `Pump()`. `HasScheduledFrame` diz se um `SetState` pediu um.

## Uma página que carrega dados do servidor

```csharp
public interface IDownloads
{
    Task<long> CountAsync(CancellationToken cancellationToken);
}

[Page("/downloads")]
public sealed class DownloadsPage : StatelessComponent, IServerPrefetch
{
    private long _downloads;

    [ServerOnly]
    public async Task PrefetchAsync(IServiceProvider services, CancellationToken cancellationToken) =>
        _downloads = await services.GetRequiredService<IDownloads>().CountAsync(cancellationToken);

    public override VisualNode Build(ComponentContext context) => Text($"Downloads: {_downloads:N0}");
}
```

```csharp
private sealed class FakeDownloads(long count) : IDownloads
{
    public Task<long> CountAsync(CancellationToken cancellationToken) => Task.FromResult(count);
}

[Fact]
public async Task APageThatLoadsServerData()
{
    var services = new ServiceCollection()
        .AddSingleton<IDownloads>(new FakeDownloads(675_617))
        .BuildServiceProvider();
    using var tester = new ComponentTester(culture: new CultureInfo("pt-BR"), services: services);

    await tester.PumpPageAsync(new DownloadsPage());

    Assert.Equal(SemanticRole.StaticText, tester.Find("Downloads: 675.617").Role);
}
```

O `PumpPageAsync` pede os dados a cada componente `IServerPrefetch` que a página alcança, um de cada
vez e com os serviços que você passou, antes de desenhar, e faz o mesmo com um componente que os
dados trazem (um card por linha de uma lista que a página carregou). Uma página que ainda pede dados
depois de cinco rodadas faz o teste falhar, nomeando quem pediu: o servidor teria desenhado os
valores padrão.

### Um toque muda a página

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class LoadedData" src="src/eQuantic.UI.Web" -->

O que uma página carregou fica com ela nos quadros seguintes, como fica no navegador, então um teste continua
dali:

```csharp
await tester.PumpPageAsync(new CatalogPage());

tester.Tap("Mais novos primeiro");
tester.Pump();

Assert.Equal(SemanticRole.StaticText, tester.Find("beta: 20").Role);
```

Um componente que carrega guarda os seus dados enquanto a página lhe entrega os mesmos argumentos, para onde quer
que a sua `Key` o leve. Sem uma `Key`, um que recebe aquilo com que outro da página carregou mostra os dados desse
outro. Um argumento que a página muda é da página.

O navegador não pode rodar um prefetch, então nada é carregado para um componente que um toque acrescenta. Com uma
`Key` própria ele desenha os seus valores padrão, que é o caso a testar. Sem nenhuma, mostra os dados do componente
cujo lugar ocupa.

Um componente que o seu projeto de testes declara, um substituto, não é compilado pelo SDK, então nada diz quais dos
seus membros a página lhe entrega, e todos contam. Quando um substituto cria um horário ou um id para si, cada
instância nova parece outro componente, e ele só guarda os seus dados no próprio lugar: dê a ele uma `Key`, para que o
lugar o acompanhe.

## O que um testador responde

| Membro | O que é |
|---|---|
| `Pump(root)` | Monta um componente e desenha o primeiro frame. |
| `Pump()` | Desenha o próximo frame: constrói o que um `SetState` marcou. |
| `PumpPageAsync(page)` | Carrega os dados de servidor de uma página e desenha o primeiro frame. |
| `Tap(name)`, `Tap(role, name)` | Toca o controle anunciado com esse nome. |
| `EnterText(name, text)` | Digita no campo de texto anunciado com esse nome, substituindo o texto. |
| `Find(name)`, `Find(role, name)` | O único `Announcement` com esse nome. |
| `Semantics` | Tudo o que um leitor de tela anuncia, em ordem de leitura. |
| `Html` | O markup do frame atual, como o servidor o escreve. |
| `Css` | A folha de estilos atômica com que o markup do frame é escrito: a regra de cada classe que ele nomeia, para um teste ler a aparência de um componente. Desde 0.2.0-preview.69. |
| `HasScheduledFrame` | Se um `SetState` pediu um frame ainda não desenhado. |
| `Dispose()` | Desmonta a árvore, para que todo `OnUnmount` rode. |

Um `Announcement` fala as palavras do vocabulário: um `SemanticRole`, um nome, um valor, e se está
desativado, marcado, selecionado, expandido ou atual, e o nível de título. Ele nunca nomeia um
atributo ARIA, então o seu teste lê o mesmo seja o que for que a web escreva para ele.

Quando nada anuncia um nome, ou mais de uma parada o anuncia, a chamada falha e lista tudo o que
**é** anunciado, que é o nome a escrever.

Um testador é construído com o que varia, cada coisa opcional:

```csharp
new ComponentTester(
    theme: MaterialTheme.FromSeed(Color.FromRgb(0x67, 0x50, 0xA4)),  // eQuantic.UI.Material; the SDK's theme when omitted
    culture: new CultureInfo("pt-BR"),                   // the invariant culture when omitted
    width: 400,                                          // dp; 1280 when omitted
    density: Density.Compact,
    services: services);                                 // what a page's prefetch resolves
```

Sem uma cultura, um teste lê o mesmo em qualquer máquina.

### As configurações que um componente lê

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="ThemeMode mode = ThemeMode.Light" src="src/eQuantic.UI.Testing/ComponentTester.cs" -->

Um componente que lê do seu contexto as configurações da pessoa ou o modo do app é testado em cada uma:

```csharp
new ComponentTester(
    reducedMotion: true,      // context.ReducedMotion; false quando omitido
    mode: ThemeMode.Dark);    // context.AppMode; claro quando omitido
```

### Se um botão está ligado

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="aria-pressed" src="src/eQuantic.UI.Testing" -->

Um botão que alterna, um chip de filtro ou um `Pressable` cujo `selected` você declara, diz isso pelo
mesmo `Selected` que uma aba ou uma opção tem: `true` quando está ligado, `false` quando está desligado
e `null` para um botão que não alterna nada, então um teste nunca lê "desligado" num botão comum.

```csharp
public sealed class Filters : StatefulComponent
{
    private bool _income = true;

    public override VisualNode Build(ComponentContext context) => Row(gap: Space.S2, children:
    [
        Pressable(Text("Income"), () => SetState(() => _income = !_income), selected: _income),
        Button("Apply", onPressed: () => { }),
    ]);
}

[Fact]
public void AFilterThatIsOn()
{
    using var tester = new ComponentTester();
    tester.Pump(new Filters());
    Assert.True(tester.Find("Income").Selected);

    tester.Tap("Income");
    tester.Pump();

    Assert.False(tester.Find("Income").Selected);
    Assert.Null(tester.Find("Apply").Selected);
}
```

## Como ele desenha

Cada frame é desenhado como uma app viva desenha um. O testador mantém a árvore no `BuildOwner` do
próprio vocabulário, então um componente com estado colocado dentro de uma página mantém o estado de
um frame para o outro, o `OnMount` roda uma vez quando o primeiro frame termina, e um frame constrói
só o que um `SetState` marcou. O frame é baixado pelo mesmo realizador web que o servidor usa, então
o `Html` é o markup que um browser recebe, e o `Semantics` é lido dos atributos de acessibilidade que
estão nele, como o leitor de tela do browser os lê. O que a página esconde não é anunciado: uma
subárvore marcada como oculta, e o braço de um `AdaptiveNode` que a largura da viewport não mostra.

## O que o Photon diagrama

*Desde **0.2.0-preview.68***  <!-- eq:since 0.2.0-preview.68 symbol="class PhotonTester" src="src/eQuantic.UI.Native.Testing" -->

Quando a sua app também sai pelo Photon, o `eQuantic.UI.Native.Testing` responde à outra pergunta que
um componente responde duas vezes: onde cada nó cai e como o seu texto quebra, como um shell nativo o
diagrama, sem janela e sem GPU. É um pacote próprio, para que o projeto de testes de uma app só web
nunca restaure o motor nativo.

```bash
dotnet add MyApp.Tests package eQuantic.UI.Native.Testing
```

O pacote é experimental, como [a trilha nativa](Photon-pt-BR#a-trilha-nativa-é-experimental-na-10)
é, então o projeto de testes diz que quer usá-lo, no seu próprio arquivo de projeto:

```xml
<NoWarn>$(NoWarn);EQX0001</NoWarn>
```

O mesmo card, medido na largura de um desktop e na de um telefone:

```csharp
[Theory]
[InlineData(1280f, 1)]
[InlineData(360f, 2)]
public void ACardOnPhoton(float width, int lines)
{
    using var tester = new PhotonTester(width: width, height: 640);

    tester.Pump(new ProfileCard("Ana Lima", "Principal Engineer, Platform Reliability and Developer Experience"));

    var role = tester.Find("Principal Engineer, Platform Reliability and Developer Experience");
    Assert.Equal(lines, role.Text!.Lines.Count);
    Assert.True(role.Bounds.Right <= tester.Root.Bounds.Right);
}
```

O `Find` recebe o nome que um leitor de tela anuncia, o mesmo pelo qual o `ComponentTester` acha o
controle na web, e responde um `MeasuredNode`: o nó diagramado, os seus `Bounds` em dp a partir do
canto superior esquerdo do viewport, as `Lines` do seu `Text` quando ele é texto, e os seus
`Children`. `Root` é a página inteira e `Layers` cada diálogo, menu ou folha aberta. Uma medida que
você guarda continua sendo o que o seu frame mediu depois do próximo `Pump()`.

Um `PhotonTester` recebe o tema, a cultura, a `width` e a `height` em dp, a densidade, o modo do tema
e a escala do texto, cada um opcional. O texto é medido pelas métricas substitutas do próprio motor e
desenhado como uma barra por linha, como os testes do Flutter desenham cada glifo como uma caixa,
então uma caixa que você fixa num Mac é a caixa que a CI mede no Linux. O `ReadPixelsSrgb()` pinta o
frame na CPU, pelo backend de referência a que os goldens do próprio SDK são presos.

Um `PhotonTester` também declara o que a pessoa disse ao seu sistema: `contrast` (um `ContrastLevel`: `Standard` quando omitido, ou `Medium` ou `More` para desenhar o par de um token para esse nível) e `reducedMotion` (false quando omitido) ao lado de `mode` e `typeScale`, cada um com uma propriedade de mesmo nome, e um componente sob teste lê o último como `context.ReducedMotion`. Um `ComponentTester` também recebe `reducedMotion`, e o markup que ele desenha é o que a página do servidor levaria para essa resposta.

O Photon tem uma thread de UI por processo, como uma app tem, então rode os testes que medem nele um
de cada vez. No xUnit é uma linha no projeto de testes:

```csharp
[assembly: CollectionBehavior(DisableTestParallelization = true)]
```

Um testador bombeado de uma segunda thread enquanto outro está montado falha, e diz por quê.

### Um tamanho de texto que a plataforma define pela sua própria função

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="platformTypeSize" src="src/eQuantic.UI.Native.Testing" -->

```csharp
// Android's answers at a font scale of 1.3, for Material's 14 and 45.
var tester = new PhotonTester(MaterialTheme.Instance, typeScale: 1.3f,
    platformTypeSize: size => size switch { 14 => 18.8f, 45 => 45, _ => size * 1.3f });
```

`typeScale` sozinho faz todo tamanho crescer por esse fator. `platformTypeSize` declara o tamanho que a própria plataforma dá a um texto de um tamanho dado, então um teste roda a curva de uma plataforma em qualquer máquina: um estilo que cresce por `TypeScaling.Platform` é posto nessa resposta, e um estilo `Linear` ou `Stops` lê o fator. A propriedade `TypeScale` do tester é o `TypeScale` montado com os dois.

### O que o Photon anuncia

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="IReadOnlyList<SemanticNode> Semantics" src="src/eQuantic.UI.Native.Testing" -->

`Semantics` lista o que um shell do Photon entrega ao VoiceOver, ao TalkBack ou ao Narrator no último
quadro, em ordem de leitura. Cada parada é um `SemanticNode`: o seu papel, o seu nome em `Label`, o seu
valor e os mesmos estados que um `Announcement` tem, então a pergunta que você faz à web é a que faz aqui.

```csharp
using var tester = new PhotonTester(width: 360, height: 640);
tester.Pump(new Filters());

Assert.True(tester.Semantics.Single(stop => stop.Label == "Income").Selected);
```

## Uma página que hidrata

*Desde **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="class HydrationAssert" src="src/eQuantic.UI.Testing" -->

```csharp
public sealed class SiteFactory : WebApplicationFactory<Program>;

public class CataloguePageTests(SiteFactory site) : IClassFixture<SiteFactory>
{
    [Fact]
    public Task TheCatalogueHydratesAsTheServerDrewIt() => HydrationAssert.PageAsync(site, "/catalogue");
}
```

O testador acima desenha um componente como o servidor o desenha. Uma página também precisa sobreviver ao navegador assumindo o controle, e é aí que as páginas de um site real quebraram enquanto todo teste do HTML do servidor passava: um rótulo que o navegador desenhou em branco, um tamanho de ícone que o navegador recusou, um texto que um campo estático manteve no idioma da primeira requisição, um caminho que o servidor reescreveu para outra página que não a que o roteador do navegador escolheu.
`HydrationAssert.PageAsync` serve o app numa porta da máquina, carrega a página como um navegador faz, executa os próprios scripts dela sobre a marcação do servidor e lança uma `HydrationException` que nomeia, o mais revelador primeiro:

- um erro que a página reportou (um componente que lançou no navegador, um tamanho de ícone que ele recusou);
- o roteador do navegador escolhendo para o caminho outra página que não a que o servidor desenhou;
- uma página que o navegador redesenhou em vez de adotar, e por quê;
- um texto que a página leu e que nenhum catálogo contém;
- cada texto, atributo ou elemento que o navegador desenhou diferente do servidor, com o lugar onde está e os dois valores: `the text of div#app > section > p was 'Our cakes' on the server and '' in the browser`.

Uma página que hidrata como o servidor a desenhou devolve o seu `HydrationReport`. A página roda no happy-dom, o DOM em que os testes do próprio runtime rodam, sob o bun embutido com o qual o app foi compilado: o projeto de teste referencia o projeto do app e `eQuantic.UI.Testing`, e não instala mais nada, nem Node, nem npm, nem navegador. O build do pacote encontra o bun a partir do app que o projeto de teste referencia.

- **A factory é servida pelo Kestrel**, já que os scripts de uma página são buscados por um socket. Entregue-a ao `HydrationAssert` antes que algo a inicie em memória (um cliente que ela criou), ou chame `UseKestrel()` nela antes, como a factory acima pode fazer no construtor.
- **A janela tem 1280 pixels de largura**, a menos que `HydrationOptions.Width` diga outra coisa, o que decide o braço de cada nó adaptativo, e a página tem trinta segundos para carregar (`HydrationOptions.Timeout`).
- **Classes em outra ordem, e os marcadores `data-eq-*` do próprio runtime, não são diferença.**
- **Um frame fica vazio.** Um `WebFrame` que a página desenha tem uma janela no seu endereço, como tem num
  navegador, com um documento vazio: nada é buscado do endereço, e o que a página envia a ele chega a um documento
  que não ouve nada. O próprio frame é comparado como qualquer outro elemento, com o seu endereço e o seu tamanho.
- **O navegador pode guardar cookies.** `HydrationOptions.Cookies` nomeia os cookies que o navegador guarda para a
  origem da página antes de pedi-la: eles vão no seu pedido e em todo pedido que a página faz depois de desenhada,
  as suas server actions incluídas. Um redirecionamento no caminho é seguido como um navegador o segue, e um cookie
  que ele define chega à página a que leva, com o seu `HttpOnly`, então nenhum script da página o lê: uma página
  desenhada para um editor atrás de um link de prévia é testada por esse link. Um cookie Secure chega à página no
  endereço da própria máquina, onde o teste a serve e um navegador também o envia. Um nome que não é nome de cookie, ou
  um valor com espaço, vírgula, ponto e vírgula, barra invertida ou caractere de controle, puro ou entre aspas, é
  recusado antes de qualquer coisa ser servida.

Os casos estão em `tests/eQuantic.UI.Testing.Tests/HydrationAssertTests.cs`, sobre as páginas de `tests/HydrationSite`.

### As configurações do próprio navegador

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="SystemMode" src="src/eQuantic.UI.Testing/HydrationOptions.cs" -->

- **O navegador pode pedir menos movimento.** `HydrationOptions.ReducedMotion` é o que o navegador informa da configuração da pessoa, false se não for dito. A página hidrata com o movimento como o servidor o escreveu, pois o servidor não pode saber, e logo depois se ajusta ao que o navegador informa; `HydrationReport.Html` é o corpo da página depois que ela se ajustou, de modo que um teste lê o que a pessoa vê.
- **O sistema do navegador pode estar escuro.** `HydrationOptions.SystemMode` é o modo que o navegador informa do sistema da pessoa, claro se não for dito. Uma página para a qual ninguém escolheu um modo é servida clara, hidrata como foi servida e se ajusta: o que [mostra o modo](DesignSystem-pt-BR#um-componente-mostra-o-modo) diz escuro em `HydrationReport.Html`.

## Ainda não

- Um trabalho que um componente começa no `OnMount` e termina depois de um `await` define o estado
  na thread em que o `await` retoma. Os dados de servidor de uma página chegam pelo `PumpPageAsync`,
  que o testador leva até o fim.
- O testador não navega: um link sem um handler de toque próprio é seguido pelo browser, então o
  `Tap` nele falha, dizendo que nada trata o toque.

Os exemplos desta página são os testes em `tests/eQuantic.UI.Testing.Tests/DocumentedShapesTests.cs`
e `tests/eQuantic.UI.Native.Testing.Tests/DocumentedMeasurementTests.cs`, que rodam em todo build: a
página é copiada deles.
