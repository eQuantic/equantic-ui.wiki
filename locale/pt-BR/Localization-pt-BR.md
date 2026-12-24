# Localização

> 🌐 Esta página em: [English](Localization) · **Português** · [Español](Localization-es) · [Français](Localization-fr) · [Deutsch](Localization-de)

Multi-idioma no eQuantic.UI segue uma lei: o desenvolvedor localiza com **o que o próprio .NET
oferece**: `.resx`, o acessor fortemente tipado, `CultureInfo`. Ele nunca vê um catálogo
JavaScript nem uma DSL do framework. O design completo (Track L: como o `eqc` faz a ponte do
`ResourceManager` até o browser, catálogos por cultura, o subconjunto de formatação, as cercas
honestas) vive no repositório em `docs/I18N-PLAN.md`.

## As strings do próprio SDK

*Desde **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol="class SdkStrings" src="src/eQuantic.UI.Components" -->

Componentes nunca embutem uma string de interface. Todo rótulo interno (os anúncios que um leitor
de tela ouve ("Marcado", "Ativado"), as afordâncias de dispensar, o placeholder de busca, a barra
de localizar do editor) lê `SdkStrings`, que hoje é um resx com satélites. Um app com **zero**
resx próprio já anuncia "Marcado" para um leitor de tela em pt-BR: as chaves do SDK entram no
catálogo de toda cultura que o app emite.

**Quais idiomas viajam, e como levar menos.** As strings do SDK estão traduzidas hoje para `es`,
`pt-BR` e `pt`, sendo `pt` o português europeu, para onde recai toda cultura portuguesa menos a do
Brasil (`pt-PT`, `pt-AO`, `pt-MZ`…), como o .NET percorre uma cultura até a mãe (*desde
0.2.0-preview.67*). Elas vão DENTRO do pacote como assemblies satélite
(`lib/net10.0/<cultura>/eQuantic.UI.Components.resources.dll`, cerca de 8 KB cada): um pacote
levando os seus idiomas, como o Roslyn e a plataforma de testes fazem, em vez de um pacote por
idioma. Um app que quer só alguns deles não precisa de outro pacote, porque o .NET já é dono dessa
decisão:

```xml
<SatelliteResourceLanguages>en</SatelliteResourceLanguages>
```

Medido num consumidor do pacote publicado: sem isso a saída do app leva `es/` e `pt-BR/`, e também
`pt/` desde 0.2.0-preview.67; com isso, nenhum deles. O único sítio onde não se aplica é uma referência de PROJETO: os samples deste
repositório mantêm os satélites de qualquer forma, porque a propriedade filtra o que chega por
pacote.

## Janelas Photon adotam o locale da máquina ao abrir

*Desde **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol="class PhotonCultureController" src="src/eQuantic.UI.Native.Hosting" -->

Um processo de interface aberto pelo Finder não carrega `LANG`/`LC_*`, então o .NET começa
invariante mesmo numa máquina pt-BR. Os shells resolvem a verdade da plataforma antes do primeiro
frame: `NSLocale.preferredLanguages[0]` como cultura de interface e `currentLocale` como cultura de
formato na Apple (a mesma divisão que o .NET modela como `CurrentUICulture` versus `CurrentCulture`),
`Locale.getDefault()` alimentando as duas no Android, e o `PhotonCultureController` copia o par para
os statics do processo, repintando num `Apply` posterior exatamente como o controller de tema
repinta numa troca de modo.

## O build escreve os acessores

*Desde **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="EQuanticResourceAccessors" src="src/eQuantic.UI.Sdk" -->

Um `Strings.resx` é tudo o que um app escreve: o build escreve `Strings.Hero_Title` e as irmãs dela, a
classe que o designer do Visual Studio escreveria, então nenhum `Strings.Designer.cs` é mantido,
commitado nem comparado no CI. É o gerador do próprio MSBuild, no namespace raiz seguido da pasta do
arquivo (`MyApp.Resources.Strings`), com uma propriedade por chave: numa chave que não é um
identificador, o que ela não pode conter vira `_` (`Hero.Title` vira `Hero_Title`). O arquivo de uma
cultura (`Strings.pt-BR.resx`) não traz chaves próprias e não ganha nada. O browser lê os mesmos
catálogos, quer a classe tenha sido escrita pelo build, quer mantida na mão, então apagar um Designer
não muda nenhuma página. Um `.resx` com um `Strings.Designer.cs` ao lado o mantém, e o mesmo vale para
um projeto em qualquer dos SDKs, web ou nativo.

## Uma página carrega só as strings que lê

*Desde **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="PageIndexFile" src="src/eQuantic.UI.Compiler" -->

O documento de uma página embute as strings que os módulos dela leem, e as do layout, não o catálogo inteiro:
as páginas da loja não carregam nenhuma palavra do back office, e um teste pode dizer que uma palavra está
ausente de uma página. O eqc escreve, ao lado dos catálogos, quais strings cada página lê pelos módulos que
alcança (`page-strings.json`), e o payload de uma navegação no cliente traz as da próxima página. Um catálogo
guarda só o que o código que o browser executa lê, então uma string que só o código de servidor lê (o assunto
de um e-mail) nunca é enviada. O catálogo do próprio SDK vai inteiro em toda página, já que os componentes que
o runtime carrega o leem. Nada muda no que um app escreve: uma página que o build não indexou recebe o catálogo
inteiro, e uma chave que o browser não recebeu é buscada junto com o resto do catálogo dela antes de ser
reportada como ausente.

## Uma página fala resx no web, de ponta a ponta

*Desde **0.2.0-preview.26***  <!-- eq:since 0.2.0-preview.26 symbol="ResourceAccessorStrategy" -->

Um app escreve localização exatamente como qualquer app .NET: um `Resources/Strings.resx` mais um
`Strings.pt-BR.resx`, os acessores comuns (que o build escreve), `string.Format(Strings.Greeting, nome)`, e
a página responde na cultura do request nas DUAS metades do alvo web.

```mermaid
sequenceDiagram
  participant B as Browser
  participant S as Servidor
  participant R as Runtime
  B->>S: GET /pagina + Accept-Language
  S->>S: escolhe catalogo (exata, pai, neutra)
  S-->>B: shell + window.__EQ_CULTURE__
  B->>R: boot instala a cultura
  R->>R: hidrata com as MESMAS strings
```

As peças, espelhando a ponte de tema encaixe por encaixe:

- **O `eqc` REESCREVE os acessores, nunca os inline.** `Strings.Hero_Title` compila para
  `$eq.str("Strings", "Hero.Title")`, porque fazer inline gravaria a cultura da máquina de build dentro
  do bundle. A detecção é por FORMA (as propriedades estáticas `ResourceManager` + `Culture` do
  Designer), então qualquer resx em qualquer lugar do projeto funciona, com o nome que o
  desenvolvedor quiser.
- **O build emite catálogos a partir das chaves que o app realmente usa.**
  `wwwroot/_equantic/strings/neutral.json` mais um `{cultura}.json` por variante autorada, cada um
  já ACHATADO contra a cadeia de fallback do .NET: o servidor escolhe um arquivo, nunca mescla.
- **O servidor embute a resposta.** O `UseRequestLocalization` (o APP liga a negociação, o SDK só
  lê o que o middleware definiu) alimenta o `<html lang>` e um slot
  `window.__EQ_CULTURE__ = { name, formatName, format, strings }`; o boot o instala ANTES da
  hidratação, então o cliente resolve exatamente as strings que o servidor renderizou. O `format` é o
  `NumberFormatInfo` e o `DateTimeFormatInfo` da própria cultura de formatação, escritos pelo .NET em
  toda página, tenha o app strings para traduzir ou não: o browser escreve cada número e cada data, e
  nomeia cada mês de um calendário, a partir dele (*Desde 0.2.0-preview.61*). O `format` de uma cultura nomeada não vai escrito no documento: viaja num
  arquivo que o shell linka, `/_equantic/shell/culture.<name>.<hash>.js`, o mesmo para toda página nessa cultura,
  então o browser o baixa uma vez e o guarda em cache (*Desde 0.3.0-preview.2*). Ele leva o calendário
  em que se contam os números de uma data, medido do próprio .NET, então th-TH escreve e lê os anos
  budistas tailandeses, fa-IR os do calendário persa e ar-SA os do Umm al-Qura como o .NET faz
  (*Desde 0.2.0-preview.69*). A grade do mês conta nesse calendário
  também: `Calendar` e `DatePicker` mostram, intitulam e paginam o mês do calendário da cultura, e
  `CultureCalendar` responde o ano, o mês e o dia de uma data nele (*Desde 0.2.0-preview.73*). A coluna de um dia é encabeçada com os nomes CURTOS de dia da cultura, a largura curta do CLDR, da tabela que o SDK carrega ("dom." em pt-PT, "Su" em en-US, "So." em de-DE), igual em todo host, o Windows incluído (*Desde 0.2.0-preview.80*), que os dados de formato também carregam: os abreviados são palavras inteiras em pt-PT e não cabem (*Desde 0.2.0-preview.75*). O `Intl` não tem largura curta, então uma cultura trocada no navegador enquanto os seus dados não puderam ser buscados (sem rede, servidor fora) encabeça as colunas com os nomes abreviados do `Intl` até a próxima requisição trazer os dados.

## Uma página em árabe ou hebraico lê da direita para a esquerda

*Desde **0.2.0-preview.73***  <!-- eq:since 0.2.0-preview.73 symbol="class Directionality" src="src/eQuantic.UI.Primitives" -->

O vocabulário de layout já fala em início e fim, nunca em esquerda e direita: `EdgeInsets(Start, Top, End,
Bottom)`, `Positioned.Start`, `TextAlignment.End`, `MainAlign.Start`. Então a mesma tela lê certo num idioma que
corre da direita para a esquerda, sem nada a escrever. O servidor escreve `dir` ao lado de `lang` a partir da
cultura de interface do pedido, que o .NET diz se corre da direita para a esquerda, e uma troca de cultura no
navegador o atualiza sem recarregar. A web escreve todo início e fim como CSS lógico, então padding, posições e
alinhamento espelham com esse único atributo.

```csharp
// The page reads the way its culture does: nothing to write. A subtree that must read the other way:
Directionality(TextDirection.LeftToRight, new CodeBlock(snippet, "csharp"));

// A back link draws the glyph as it points in English: it turns where the page reads right to left.
var back = Icons.ChevronLeft;

// A glyph of the app's own that points somewhere says so, and turns the same way:
var own = new IconGlyph("back", "M15 6l-6 6 6 6", IconGlyphStyle.Stroke, MatchTextDirection: true);
```

Um glifo que define `MatchTextDirection` (o `IconData.matchTextDirection` do Flutter) é desenhado espelhado onde o seu elemento lê da direita para a esquerda, na web. `Icons.ChevronLeft` e `Icons.ChevronRight` o definem, então um link de voltar desenha `ChevronLeft` e ele se vira, sem testar a direção no componente. Dentro de uma superfície da esquerda para a direita (código, uma planilha, uma tabela) ele fica como foi desenhado, e o Photon o desenha sem espelhar. Um glifo de um pacote de ícones ainda não o define (#1875): o app marca o seu com `MatchTextDirection: true`.

Gestos e teclas seguem a direção do mesmo modo, sem nada a escrever na web. Um arrasto horizontal (um `Switch`, um `SwipeableRow`, um `Slider`, a borda de redimensionar de uma coluna) e uma lista ordenável horizontal contam "em direção ao fim". As setas Esquerda e Direita de `Tabs`, `RadioGroup`, `SegmentedControl`, `Slider`, `Calendar` e `TreeView` significam anterior e próximo na ordem de leitura. O deslocamento de um `ScrollView` horizontal conta a partir do início. Um componente nunca escolhe um glifo ou um sinal a partir de `context.TextDirection`: a web liga a direção onde o elemento está.

`Directionality` define a direção de uma subárvore, e `context.TextDirection` a lê: o `Directionality` mais
próximo, ou o da cultura quando não há nenhum. O editor de código, o bloco de código, os diagramas e as planilhas
leem da esquerda para a direita em todo idioma, e uma tabela mantém as colunas da esquerda para a direita por
enquanto. O Photon lê a direção e faz o layout da esquerda para a direita: texto da direita para a esquerda na
trilha nativa vem depois do 1.0.

## Trocar de idioma re-renderiza, nunca recarrega

*Desde **0.2.0-preview.27***  <!-- eq:since 0.2.0-preview.27 symbol="ICultureController" -->

`ICultureController` é a mão do app sobre o IDIOMA, um serviço como o `IThemeController`, resolvido
por nome de interface, então um componente que oferece o seletor nunca aprende qual alvo respondeu.
Ele fala **nomes** BCP-47, nunca `CultureInfo`: o contrato atravessa para um browser onde esse tipo
não existe, e um nome é a única moeda que .NET, web e as duas plataformas móveis compartilham.

- **Web**: o `setCulture` busca o catálogo da cultura só quando ele ainda não está em memória,
  escolhendo o arquivo do mesmo jeito que o SERVIDOR escolhe (exata → pais → neutra), e os dados da
  cultura de formatação em `/_equantic/culture/{nome}.json` (*Desde 0.2.0-preview.61*), troca os
  dois, e re-renderiza pelo mesmo agendador que o `SetState` usa. O estado sobrevive; só o texto que mudou
  é tocado. A troca também sobrevive à página: o controller escreve o cookie de cultura **do
  próprio ASP.NET**, no formato dele, então o próximo request já chega traduzido.
- **Catálogos**: a página nomeia os catálogos que o build escreveu, então a troca para um idioma sem
  catálogo próprio vai direto ao pai ou a `neutral.json`, sem nenhuma requisição que não pudesse dar certo.
- **Server Actions**: toda chamada nomeia a cultura da sua página, nas chaves de query `culture` e
  `ui-culture` que o `QueryStringRequestCultureProvider` do próprio ASP.NET lê, antes do cookie e do
  `Accept-Language`. Assim um handler responde em português a uma página em `/pt-BR/pricing`, seja qual
  for a preferência do navegador, o `UseRequestLocalization` do app a aplica, e uma cultura que o app não
  suporta é recusada ali, como qualquer outra.
- **Nativo**: o `PhotonCultureController` realiza a mesma interface: os statics do processo mudam
  e a janela repinta.
- **`CultureSwitcher`** é a superfície embutida: um segmented control para dois ou três idiomas, um
  menu acima disso, acendendo a opção ativa por nome exato e depois pela parte do idioma (uma
  página servida como `pt-BR` precisa acender uma entrada `pt`).

```csharp
new CultureSwitcher([
    new("en", "English"),
    new("pt-BR", "Português"),
    new("es", "Español"),
])
```

## Um especificador de formato sobrevive à viagem

*Desde **0.2.0-preview.27***  <!-- eq:since 0.2.0-preview.27 symbol="FormatSubset" -->

`{0:C2}` escrito uma vez em C# imprime **R$ 1.234,50** numa página pt-BR e **1234,50 €** numa es,
com SSR e cliente concordando caractere por caractere, e uma troca de cultura reformatando ao vivo
junto com as strings.

A prova é o método: a fixture pinada é **gerada do .NET real** (`value.ToString(spec, culture)`,
sete culturas escolhidas para discordar) e o runtime transpilado precisa reproduzi-la byte a byte,
espaço inquebrável incluído. Essa direção pega todas as divergências em tempo de build. O `Intl` e
o .NET leem builds diferentes do ICU e dispõem um número por tabelas diferentes: o `Intl` escreve
os dígitos próprios de ar-EG onde o .NET escreve ASCII, um espaço inquebrável onde o padrão de moeda
do .NET tem um espaço comum, e dois dígitos para `N` onde o .NET lê três no ICU. Por isso o browser
desenha cada número e cada data a partir do `NumberFormatInfo` e do `DateTimeFormatInfo` da própria
cultura, que o servidor manda com a página, e o `Intl` só dispõe uma cultura trocada sem servidor a
quem perguntar (*Desde 0.2.0-preview.61*).

O que não consegue concordar é recusado no build, nunca aproximado: **EQ2100** rejeita alinhamento
e especificadores fora do subconjunto num template resx; **EQ2101** confere os placeholders de cada
TRADUÇÃO contra o resx neutro, então uma string pt-BR que pede `{2}` onde a neutra tem `{0}`/`{1}`
falha o build em vez de estourar só para os leitores brasileiros.

Escopo, dito com clareza: a promessa de concordância exata das STRINGS cobre as culturas que o app
entrega, e uma cultura negociada em runtime sem catálogo autorado degrada para as strings neutras.
Os FORMATOS dela são os da cultura da request, existam catálogos ou não, escritos a partir dos dados
que o servidor manda, determinísticos e nunca dependentes do browser; uma página sem cultura instalada
formata na cultura invariante (*Desde 0.2.0-preview.61*).

## Nativo: satélites provados sob AOT

O Photon roda .NET de verdade, sem transpilação: `ResourceManager` e assemblies satélite já
funcionam lá: um app nativo localiza hoje com resx comum. O risco não é o mecanismo, é o
EMPACOTAMENTO: um publish com trimming/NativeAOT que derruba os satélites não quebra, ele responde
inglês em silêncio. Por isso a prova é executável (`scripts/verify-aot-satellites.sh`): um binário
NativeAOT que referencia a biblioteca só passa se en/pt-BR/es responderem com a TRADUÇÃO, e se
es-AR cair em es pelo caminho de pai real.

## Duas culturas numa janela

*Desde **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="class WindowCultureTests" src="tests/eQuantic.UI.Native.Engine.Tests" -->

A metade web desta história é uma requisição: uma cultura entra, SSR e hidratação concordam. Uma
janela não tem requisição, então uma troca ali tem três juntas que o web nunca tem... a plataforma
decide o locale inicial, alguém o copia para os statics do .NET, e a árvore precisa RECONSTRUIR
para a mudança alcançar os pixels.

Um componente não diz nada disso. A seção Language do sample Studio é um `CultureSwitcher` comum,
que resolve o `ICultureController` pelo contexto e não nomeia plataforma nenhuma... a mesma classe
que o browser renderiza. Aplicar uma cultura escreve os dois statics (o par do D13: recursos e
formatos são decisões separadas) e repinta a janela, então a troca cai no frame seguinte com todo o
estado da página intacto.

O caminho de screenshot a renderiza dos dois jeitos, que foi o que fechou o marco: sem argumento a
janela mostra o par da MÁQUINA (interface em inglês com formatos portugueses, num Mac configurado
assim), e com `--culture pt-BR` ela mostra Marcado, Ativado, Planilha ao lado de R$ 1.234,50.

> Escrever o sample achou o bug que os testes não achavam: o host registrava só o controller
> concreto, então um componente que pedia a INTERFACE resolvia nulo e o switcher não trocava nada.
> Dois registros, uma instância. Uma capacidade que ninguém resolve numa janela de verdade é uma
> capacidade que não funciona.

## Um app novo nasce localizado

*Desde **0.2.0-preview.28***  <!-- eq:since 0.2.0-preview.28 symbol="CountedTimes" src="src/eQuantic.UI.Templates" -->

O `dotnet new equantic-app` scaffolda o que esta página prega: um `Resources/Strings.resx`
com o satélite `pt-BR` e o acessor comum do Designer, um `CultureSwitcher` na página inicial, e a
história inteira numa linha, `string.Format(Strings.CountedTimes, _count)`. O primeiro projeto de
uma pessoa responde em dois idiomas antes de ela escrever qualquer código, que é o momento mais
barato de aprender que string de interface nunca se fixa no código. Veja
[Primeiros passos](GettingStarted-pt-BR) para o scaffold completo.

## Um buscador sabe qual URL é qual idioma

*Desde **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="UseAlternateLinks" src="src/eQuantic.UI.Server" -->

Traduzir um site e nunca declarar o grupo de tradução é como um site localizado passa a competir
contra si mesmo em silêncio. Uma política do app inteiro,
`options.UseAlternateLinks(AlternateUrls.PathPrefix(), "en", "pt-BR", "es")`, coloca o conjunto
`rel="alternate" hreflang` inteiro mais o `x-default` no head de toda página, com as regras de
reciprocidade e de URL absoluta garantidas em vez de deixadas para o app. Veja
[Integração com o servidor](ServerIntegration-pt-BR#hreflang-uma-política-todas-as-páginas).

## O idioma viaja na URL

*Desde **0.2.0-preview.36***  <!-- eq:since 0.2.0-preview.36 symbol="UseCultureRoutes" src="src/eQuantic.UI.Server" -->

Um site público quer cada tradução no seu próprio endereço (`/pt-BR/pricing`) porque é a única
forma que um buscador indexa como tradução e que um leitor consegue compartilhar. Uma declaração
resolve:

```csharp
builder.Services.AddUI(options => options
    .ScanAssembly(typeof(Program).Assembly)
    .UseCultureRoutes("en", "pt-BR", "es"));   // a primeira é servida sem prefixo
…
app.UseRequestLocalization();                  // o middleware do próprio ASP.NET, já configurado
app.MapUI();
```

Nada ali é maquinaria própria do SDK. `UseCultureRoutes` preenche as `RequestLocalizationOptions`
da plataforma a partir dessa lista (cultura padrão, culturas suportadas, e o
`RouteDataRequestCultureProvider` do ASP.NET em primeiro lugar), e registra uma route constraint
`culture`, de modo que toda página (um `[Page]` ou um `MapPage<T>`) também é mapeada em
`/{culture:culture}/…`. A partir daí:

- **`/pt-BR/pricing` renderiza em pt-BR**, e o segmento vence o cookie e o `Accept-Language`: uma
  URL que nomeia um idioma é uma promessa sobre o que a página diz.
- **Todo href interno carrega o idioma**: o autor escreve `/about` uma vez e servidor e navegador
  emitem `/pt-BR/about` enquanto o leitor está em português. Um `Link`, um `TextRun` com link e um
  link de Markdown igual (o run e o link de Markdown *desde 0.2.0-preview.60*: mantinham o destino
  como escrito), e cada um interno é aquecido no hover. URLs absolutas, as relativas ao protocolo
  (`//cdn…`), âncoras e `mailto:` ficam intactas.
- **`/fr/pricing` é 404**, não inglês num endereço francês: a constraint aceita exatamente os
  prefixos que você nomeou.
- **Um `/pricing` nu pedido em português** (o cookie que o `CultureSwitcher` grava, ou o
  `Accept-Language`) é redirecionado (302) para `/pt-BR/pricing`, para que o que se vê, compartilha
  e salva sempre nomeie o seu idioma. A cultura padrão mantém as URLs nuas.
- **Trocar de idioma é uma navegação**: o `CultureSwitcher` vai para a mesma página no outro
  endereço, pelo router, sem reload.
- **`hreflang` e `x-default`** saem do mesmo mapa sem segunda declaração, e um `canonical` que a
  página escreveu à mão é localizado na saída, para nunca apontar o buscador para a tradução
  errada.

Um app que configura o middleware pela sobrecarga com lambda (`app.UseRequestLocalization(o =>
…)`) monta as opções inline e não vê nada da DI, então passe a mesma lista ali com
`o.UseCultureRoutes("en", "pt-BR", "es")`.

## Cercas honestas

- **Chave ausente nunca lança.** Renderiza a chave e avisa uma vez. As chaves do próprio SDK têm
  uma rede a mais: o inglês neutro viaja no runtime como dado gerado, então uma página sem catálogo
  nenhum lê "Search…" em vez de "SearchPlaceholder".
- **Uma cultura negociada sem catálogo autorado** cai para os fatos NEUTROS (formatos invariantes,
  determinísticos, nunca dependentes do browser).
- **Plurais** em v1 são chaves explícitas (correto para as línguas de 2 formas); 3+ formas é uma
  cerca documentada, não uma resposta errada em silêncio.
- **RTL e cobertura de scripts** (CJK, árabe) são outros trilhos, explicitamente.
- **O fluxo do tradutor é `.resx`/XLIFF**, e o framework não vai crescer uma UI de tradução.
