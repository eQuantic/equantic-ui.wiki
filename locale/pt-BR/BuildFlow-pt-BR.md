# Fluxo de build do eQuantic.UI

> 🌐 Esta página em: [English](BuildFlow) · **Português** · [Español](BuildFlow-es) · [Français](BuildFlow-fr) · [Deutsch](BuildFlow-de)

Este documento descreve o fluxo de build do eQuantic.UI, demonstrando como o framework mantém **zero dependências externas** para o consumidor.

## Fluxo visual

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    DESENVOLVIMENTO (árvore de código)                       │
└─────────────────────────────────────────────────────────────────────────────┘

  src/eQuantic.UI.Runtime/src/**/*.ts          src/eQuantic.UI.Sdk/Resources/boot.ts
         │                                              │
         └──────────────────┬───────────────────────────┘
                            ▼
  ┌──────────────────────────────────┐
  │  dotnet build                    │
  │  (eQuantic.UI.Server)            │
  │                                  │
  │  Target ResolveBunForServer:     │
  │  └─ o bun embarcado do projeto   │
  │     Runtime.{Os}{Arch}           │
  │     (extraído do .zip, +x)       │
  │                                  │
  │  Target BundleRuntime, antes de  │
  │  todo build:                     │
  │  └─ "$(_BunPath)" build boot.ts  │
  │     --outfile wwwroot/runtime.js │
  └──────────────────────────────────┘
         │
         ▼
  wwwroot/runtime.js  ──── o ÚNICO bundle: embarcado no Server.dll e servido em
         │                 /_equantic/runtime/<set hash>/runtime.js, e o arquivo que um build da árvore
         │                 copia ao lado dos módulos de um app
         ▼
  ┌──────────────────────────────────┐
  │  dotnet pack                     │
  │  (todo projeto empacotável)      │
  │                                  │
  │  Server: CollectServedRuntime    │
  │  └─ wwwroot/runtime.js →         │
  │     tools/runtime/runtime.js     │
  │  Sdk: CollectBuildOutput         │
  │  └─ eqc + eqicon →               │
  │     tools/net10.0/               │
  └──────────────────────────────────┘
         │
         ▼
  *.nupkg — bin/Release/ no CI, ou um feed local (veja abaixo); a versão vem do
  Directory.Build.props (ou da tag de release), nunca de um arquivo na árvore


┌─────────────────────────────────────────────────────────────────────────────┐
│                      CONSUMIDOR (projeto cliente)                           │
└─────────────────────────────────────────────────────────────────────────────┘

  MyApp.csproj
  └─ <Project Sdk="eQuantic.UI.Sdk">          ← essa linha é o pipeline de build inteiro
  global.json
  └─ { "msbuild-sdks": { "eQuantic.UI.Sdk": "<version>" } }   ← o ÚNICO lugar onde a versão vive
  (sem PackageReference: o SDK adiciona os dele)

         │
         ▼
  ┌──────────────────────────────────┐
  │  dotnet restore                  │
  │                                  │
  │  O NuGet instala os pacotes:     │
  │  ├─ eQuantic.UI.Sdk              │
  │  ├─ eQuantic.UI.Primitives       │
  │  ├─ eQuantic.UI.Code             │
  │  ├─ eQuantic.UI.Components       │
  │  ├─ eQuantic.UI.Charts           │
  │  ├─ eQuantic.UI.Web              │
  │  ├─ eQuantic.UI.Server           │  ◄── o runtime que ele serve, também
  │  │  └─ tools/runtime/runtime.js  │      como arquivo para o SDK copiar
  │  ├─ eQuantic.UI.Generators       │  (analisador)
  │  └─ eQuantic.UI.Runtime.OsxArm64 │  ◄── o Bun vem embarcado aqui! UM pacote,
  │     └─ tools/bun/bun-darwin.zip  │      escolhido por sistema + arquitetura
  └──────────────────────────────────┘

> **Qual Bun?** O `src/eQuantic.UI.Runtime/bun-toolchain.json` guarda a versão e um SHA-256 por
> plataforma, conferidos a cada execução dos testes. Os digests provam que os bytes comitados são os
> que o release publicou; a versão é verificada extraindo o binário do host e rodando ele, porque um
> manifesto que ninguém compara com aquilo que ele descreve acaba se afastando dele.
>
> Os seis pacotes de plataforma (`Osx64`, `OsxArm64`, `Win64`, `WinArm64`, `Linux64`, `LinuxArm64`)
> carregam o mesmo build; um Bun diferente por arquitetura é como se consegue um bundle que só falha
> na máquina de uma pessoa.
>
> Para atualizar: troque os arquivos `.zip`, rode os testes uma vez com `EQ_UPDATE_BUN_MANIFEST=1`, e
> leia o diff. Uma versão que mudou com digests que não mudaram é um erro, e o contrário também.

         │
         ▼
  ┌────────────────────────────────────────┐
  │  dotnet build                          │
  │                                        │
  │  wwwroot/_equantic/** não é Content:   │
  │  este build o escreve (passo 11)       │
  │                                        │
  │  Na ordem em que os targets rodam:     │
  │                                        │
  │  1. EqVectors                    │  (quando Assets/ existe)
  │     └─ eqicon: *.svg → C#, antes que a │
  │        compilação o leia               │
  │                                        │
  │  2. CoreCompile                        │
  │     └─ o C# do app, target do .NET     │
  │                                        │
  │  3. ResolveBunZipPath                  │
  │     └─ $(PkgeQuantic_UI_Runtime_       │
  │        OsxArm64)/tools/bun/*.zip       │
  │                                        │
  │  4. EnsureBunExtracted                 │
  │     └─ UnpackProgram: no cache do      │
  │        usuário, sob o SHA-256 do zip,  │
  │        nunca ao lado do zip            │
  │                                        │
  │  5. ResolveBunPath                     │
  │     └─ Define $(BunPath)               │
  │                                        │
  │  6. InstallBunPackages                 │
  │     ├─ <BunPackage> → bun add          │
  │     └─ Symlink node_modules            │
  │                                        │
  │  7. EqRequireCompiler            │
  │     └─ eqc faltando → EQ4002           │
  │                                        │
  │  8. EqCompile                  │
  │     └─ argumentos, um por linha, em    │
  │        obj/…/equantic.eqc.rsp          │
  │     └─ dotnet eqc.dll                  │
  │        @obj/…/equantic.eqc.rsp         │
  │                                        │
  │  9. EqCopyRuntime                │  ◄── entrega do runtime.js
  │     └─ o runtime.js servido,           │
  │        do pacote Server,               │
  │        para wwwroot/_equantic/         │
  │                                        │
  │ 10. EqWebAppIcon                 │  (quando há um AppIcon declarado)
  │     └─ eqicon →                        │
  │        wwwroot/_equantic/icons         │
  │                                        │
  │ 11. _EqOutputAsStaticWebAssets   │  ◄── o gancho dos static web assets
  │     └─ wwwroot/_equantic/ como os      │
  │        passos 8 a 10 o escreveram, sem │
  │        os mapas, definido como static  │
  │        web assets                      │
  │                                        │
  │  depois o pipeline de static web       │
  │  assets comprime e escreve os          │
  │  manifestos: os arquivos deste build   │
  └────────────────────────────────────────┘
         │
         ▼
  wwwroot/_equantic/
  ├─ runtime.js (o bundle do Server, byte a byte)
  ├─ *.js (componentes compilados, e os chunks que eles compartilham)
  └─ *.js.map (só em Debug, por padrão)
         │
         ▼
  ┌──────────────────────────────────┐
  │  dotnet run                      │
  │                                  │
  │  O servidor serve:               │
  │  ├─ runtime.js (do Server.dll)   │
  │  └─ *.js (de wwwroot/_equantic)  │
  └──────────────────────────────────┘
         │
         ▼
  O browser carrega a aplicação
```

## Origem do Bun por componente

| Componente                      | Origem do Bun                                                        |
| ------------------------------- | -------------------------------------------------------------------- |
| **Runtime** (`-t:TestRuntime`)  | `eQuantic.UI.Runtime.{Os}{Arch}/tools/bun/` (árvore de código)       |
| **Server** (build do pacote)    | `eQuantic.UI.Runtime.{Os}{Arch}/tools/bun/` (árvore de código)       |
| **SDK** (consumidor)            | `$(PkgeQuantic_UI_Runtime_{Os}{Arch})/tools/bun/` (cache do NuGet)   |
| **SDK** (árvore de código)      | `eQuantic.UI.Runtime.{Os}{Arch}/tools/bun/` ao lado dos arquivos do SDK |

Todos eles rodam o programa que o seu zip contém a partir do cache do usuário: `~/Library/Caches/eQuantic`
no macOS, `$XDG_CACHE_HOME/eQuantic` (ou `~/.cache/eQuantic`) no Linux, `%LOCALAPPDATA%\eQuantic\Cache` no
Windows, numa pasta com o nome do SHA-256 do zip (`ProgramArchive`, em `eQuantic.UI.Sdk.Tasks`, a quem o
harness de conformidade também pergunta). Nada é escrito ao lado do zip, então um cache de pacotes pode ser
somente leitura, embutido numa imagem ou compartilhado num volume, e um zip que passa a outra versão
é descompactado de novo em vez de ficar à sombra do Bun que um mais antigo deixou. A pasta aparece
num só rename, inteira, então dois builds que começam juntos num cache limpo deixam uma. Numa árvore de
código o caminho está a um comando: `dotnet msbuild -restore src/eQuantic.UI.Runtime -t:ResolveEmbeddedBun -getProperty:_BunPath`.

## Requisitos do consumidor

O consumidor só precisa de:

- .NET SDK 10.0
- `dotnet restore` + `dotnet build`

**Nenhuma instalação de Node.js, npm ou Bun global é necessária.**

## Uma biblioteca de classes compartilhada pelos projetos de uma solução

*Desde 0.2.0-preview.62*

Um app que cresce além de um projeto compartilha código por uma biblioteca de classes: os tokens da
marca, um record, um componente que dois apps usam. O app referencia a biblioteca com um
`ProjectReference` e não escreve mais nada sobre ela.

```xml
<Project Sdk="eQuantic.UI.Sdk">
    <ItemGroup>
        <ProjectReference Include="../Shop.Common/Shop.Common.csproj" />
    </ItemGroup>
</Project>
```

O que uma página USA da biblioteca chega ao browser, como os tipos do próprio app:

| A página                                         | O bundle contém                                                                   |
| ------------------------------------------------ | --------------------------------------------------------------------------------- |
| lê `Palette.Cobalt`, um membro estático          | um módulo `Palette`                                                               |
| executa `new Cursor(3)`, um record               | um módulo `Cursor`, igual por valor lá também                                     |
| usa `new Wordmark()`, um componente              | um módulo `Wordmark`, renderizado no servidor e reconstruído na hidratação        |
| recebe um `Receipt` como resposta de um Server Action | o twin do próprio record, que lê um `long`, uma data e um `Guid` como o que são |

Um tipo que esses tipos citam atravessa com eles, seja qual for o projeto que o declara. Um record de um
projeto `Domain` que a biblioteca referencia e o app não também é um módulo.

O código da própria biblioteca lê os projetos que ela referencia como o compilador de C# os lê, seja o que
for que leia deles: uma constante, ou um tipo que ela usa só dentro de um método. Qual projeto referencia
qual sai do que o restore escreveu para o app, e os assemblies não sabem dizer: uma constante é copiada para
o código que a lê, então uma biblioteca que lê só uma constante de um projeto não cita nenhuma referência a
ele.

**O build lê o que o compilador do C# compilou** (*Desde 0.2.0-preview.69*). Para o app e para cada
projeto que ele referencia, o eqc recebe os itens `Compile` e o `DefineConstants` do projeto como o MSBuild
os avaliou, entre eles os símbolos implícitos do seu target framework. Um arquivo que o projeto remove com
`<Compile Remove>` não é módulo, um arquivo que ele liga de fora da sua pasta é, `#if DEBUG` toma o ramo que
a configuração compila, em cada projeto pelos próprios símbolos, e um build de Release lê os próprios usings
gerados, não os de um build de Debug ao lado deles.

**Só o que o código do browser alcança é compilado.** O build escreve os tipos do próprio app e segue o
que eles importam, até não sobrar import sem módulo. Uma classe da biblioteca que nenhuma página cita
nunca é compilada para o browser, então um projeto Domain ou Persistence custa o que as páginas usam dele
e não reporta nada, tenha o que tiver. O corpo de um Server Action não atravessa, e um método marcado
`[ServerOnly]` também não, então os dois citam o código de servidor da biblioteca à vontade: um Server
Action que mapeia o `Order` do Domain para o `Order` do próprio app alcança o do app e nada do Domain. Um
nome para o qual o build não escreve nada também não alcança nada: dentro de um `nameof`, num atributo, e
uma constante, que é escrita como o seu valor.

Um tipo alcançado segue as regras que os tipos do próprio app seguem:

- O que um browser não consegue executar é recusado no PRÓPRIO arquivo da biblioteca, com o diagnóstico
  que o mesmo código gera no app. Uma classe que lê um arquivo é `EQ2112`.
- Um tipo ou um membro marcado `[ServerOnly]` é recusado onde a página o cita (`EQ2010`), e também uma
  chamada através do membro de interface que um método assim implementa ou do método que ele
  sobrescreve, inclusive a chamada da própria biblioteca quando a app cumpre esse contrato no servidor.
- Um módulo tem o nome do seu tipo, então dois tipos ALCANÇADOS com o mesmo nome são recusados, com os
  dois arquivos na mensagem (`EQ1005`). Um tipo que nada alcança não colide com nada.

Um record de um projeto referenciado que um Server Action responde tem como twin o record inteiro, como
um record do próprio app, então um método dele que um browser não consegue executar falha o build
naquele método, mesmo que nenhuma página o chame. Até que um membro possa ficar fora de um twin
([#826](https://github.com/eQuantic/equantic-ui/issues/826)), mantenha esse método fora do tipo que a
página lê: um método de extensão numa classe própria é chamado do mesmo jeito.

Cada projeto mantém o seu próprio escopo de C#: as diretivas `global using` e os tipos internos de uma
biblioteca são dela, e os do app são do app. Um tipo interno que a biblioteca abre para o app com
`InternalsVisibleTo` atravessa como um público. Essa declaração cita o ASSEMBLY do app, e o build conhece
o app pelo nome que o projeto dele avalia, então um app cujo arquivo de projeto define `<AssemblyName>`
diferente do próprio nome é o amigo que a biblioteca citou.

### O que uma base dela carrega

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class BundleHydration" src="src/eQuantic.UI.Server" -->

Um componente do app pode derivar de uma classe da biblioteca que carrega os seus dados no servidor, e uma página pode
colocar um componente da biblioteca que faz isso. O que um ou outro carregou está no navegador como estava no servidor,
um campo privado da biblioteca incluído, e nenhum dos dois projetos escreve nada para isso:

```csharp
// Shop.Common: loads the rate, and keeps it to itself
public interface IRates { Task<decimal> TodayAsync(CancellationToken cancellationToken); }

public abstract class LiveRate : StatelessComponent, IServerPrefetch
{
    private decimal _rate;

    protected string Rate => $"1 EUR = {_rate} USD";

    [ServerOnly]
    public async Task PrefetchAsync(IServiceProvider services, CancellationToken cancellationToken) =>
        _rate = await services.GetRequiredService<IRates>().TodayAsync(cancellationToken);
}

// Shop: draws it
public sealed class RateLine : LiveRate
{
    public override VisualNode Build(ComponentContext context) => Text(Rate);
}
```

O build escreve o que esse componente leva em `_equantic/hydration.json`, ao lado do módulo dele, e o servidor lê dali. O
`dotnet publish` leva o arquivo com o resto da pasta, e um servidor que não o encontra diz no log qual componente e qual
base ficaram sem os seus dados.

O componente da biblioteca segue as regras que o do app segue, no arquivo da própria biblioteca: um valor do servidor que
o build não consegue seguir é [`EQ2114`](Diagnostics-pt-BR), e um objeto que cada lado cria para si, preenchido no
servidor, é [`EQ2117`](Diagnostics-pt-BR). Um tipo de um pacote que não traz o código-fonte não pode ser base: nada o
escreve para o navegador, então um componente ou um record que deriva dele é [`EQ2004`](Diagnostics-pt-BR), e
qualquer outra classe que deriva também, onde o código do navegador a nomeia. Uma classe que só o servidor usa compila.
Referencie o projeto em que a base está escrita.

### Os ícones dela

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="IsInlinedGlyph" src="src/eQuantic.UI.Compiler" -->

Um componente da biblioteca pode desenhar um glifo de um pacote de ícones, e o bundle leva os dados desse glifo
onde a biblioteca o cita, como nas páginas do próprio app. Vale tanto se o app referencia o pacote quanto se só a
biblioteca o referencia.

### As strings dela

Um componente da biblioteca lê as suas strings do `.resx` da própria biblioteca. Os catálogos do app
trazem as chaves que ele leu, em cada cultura para a qual a biblioteca tem um `.resx`, e nenhuma outra
chave daquele catálogo. O app e a biblioteca podem ter, cada um, um `Strings` com um `Title`: cada
leitura mostra o texto do seu próprio projeto.

### Escrever a biblioteca

A biblioteca é um projeto .NET comum. Uma que contém componentes referencia a biblioteca de componentes,
na versão do SDK do app, e traz as factories para o escopo:

```xml
<Project Sdk="Microsoft.NET.Sdk">
    <ItemGroup>
        <!-- A plain .NET project: no eQuantic target fills a version here, so it states the one its app's SDK has -->
        <PackageReference Include="eQuantic.UI.Components" Version="(a versão do SDK)" />
        <Using Include="eQuantic.UI.Components.UI" Static="true" />
    </ItemGroup>
</Project>
```

Um projeto que não contém componente, um Domain, não referencia nada do eQuantic.UI.

### O que ainda não existe

- Uma `[Page]` ou um `[ServerAction]` declarados na biblioteca
  ([#819](https://github.com/eQuantic/equantic-ui/issues/819)).
- O que um source generator escreve na biblioteca não chega ao build
  ([#820](https://github.com/eQuantic/equantic-ui/issues/820)).
- Um estático de um tipo de um PACOTE, do qual o build não tem a fonte, é recusado onde uma página o
  lê, o chama ou o constrói (`EQ2004`): leia-o num `[ServerAction]`, ou referencie o projeto em que ele
  é escrito.

`samples/SharedLibrary` é esta seção em três projetos: um app web, a biblioteca que ele referencia e o
projeto que essa biblioteca referencia.

## Desenvolver o framework: sem pacote nenhum

Um build a partir da própria árvore do repositório — os samples, um scaffold em teste — nunca
passa por um pacote. (O site NÃO é um destes: o `equantic-web` consome pacotes publicados via
`global.json`, como qualquer outro consumidor. A seção depois da próxima é como um repo fora desta
árvore consegue o loop sem pacote mesmo assim.) O `Sdk.props` vê a árvore de código ao lado dele e troca cada `PackageReference`
por um `ProjectReference`; o `Sdk.targets` executa o `eqc` e o `eqicon` que o grafo acabou de
construir, e copia o `runtime.js` de `src/eQuantic.UI.Server/wwwroot/runtime.js`, que o
`BundleRuntime` do projeto Server escreve antes de todo build do Server. Não há feed local para
encher, nem cache para limpar, nem passo de pack entre uma edição e o sample que a mostra:

```bash
dotnet build samples/DefaultUIDashboard
```

O mecanismo — `_EqSourceTree` e as arestas das ferramentas — está descrito em
[Arquitetura de pacotes](PackageArchitecture-pt-BR#cenário-de-desenvolvimento-árvore-de-código). A
seção abaixo é para a OUTRA pergunta: a mudança sobrevive ao caminho real do consumidor?

### A linguagem em que o framework é escrito

Os projetos do próprio framework (os que ficam diretamente em `src/` e `tests/`) são escritos em C# 15
sobre o .NET 10. O restore traz o compilador, `Microsoft.Net.Compilers.Toolset` 5.9.0, então quem
contribui não instala nada e o `global.json` fica onde está. A `LangVersion` é `preview`, porque o 5.9.0
ainda não conhece `15`, e o compilador do .NET 11 (5.12.0) não carrega no MSBuild do SDK do .NET 10. Um
projeto que declara um `union` ou um tipo `closed` define `<EqCSharp15Types>true</EqCSharp15Types>`, que
compila nele, internos, os três tipos que a linguagem pede ao runtime.

Nada disso chega a um app. Os samples e os templates compilam com o compilador do próprio SDK do .NET e
C# 14, os pacotes não dependem de compilador nenhum, e nenhum tipo que um app vê é um union ou um tipo
closed: um teste lê os assemblies publicados e falha diante de um. Uma IDE cujo Roslyn é mais antigo pode
sublinhar a sintaxe nova no código do framework enquanto o build passa.

## O mesmo loop a partir de OUTRO repositório

Uma app desenvolvida ao lado do SDK — um repo consumidor, não um sample — quer o mesmo que os samples
têm: editar o framework, reconstruir a app, ver. Ela pode ter isso, e o mecanismo é o que os samples já
usam, não algo novo. O `_DevRootDir` é relativo a onde o `Sdk.props` ESTÁ FISICAMENTE, portanto importar
o SDK por caminho a partir de qualquer sítio faz a sonda cair dentro da árvore e liga o dev mode.

Quatro coisas aqui não se adivinham, e cada uma foi medida em vez de deduzida.

**O dev mode alcança só o projeto que importa o SDK.** Numa solução com um head e bibliotecas, trocar
só o head dá a pior metade do negócio: a app CORRE contra a sua árvore de trabalho enquanto as
bibliotecas ainda COMPILAM contra o pacote fixo. No momento em que você muda uma API — que é para isso
que o loop existe — as bibliotecas compilam limpas e a app falha em runtime com um membro que não
existe. Todo projeto que referencia eQuantic.UI tem de bifurcar.

**A propriedade tem de estar definida ANTES do import do SDK, portanto o `Directory.Build.props` chega
tarde demais para o head.** O `Directory.Build.props` é importado pelos props do próprio
`Microsoft.NET.Sdk`, que o SDK do eQuantic importa no topo — quando ele é lido, o `<Import>`
condicional do head já foi avaliado e saltado. Isto falha EM SILÊNCIO: você fica com os pacotes
publicados a acreditar que está na árvore, e descobre enquanto depura outra coisa.

**Um ficheiro de props partilhado, importado pelo head E pelo `Directory.Build.props`, precisa de uma
sentinela**, senão o MSBuild levanta `MSB4011` no segundo import.

**O braço dos pacotes publicados precisa de `global.json`.** Sem `msbuild-sdks` a fixar uma versão, o
fallback morre com `MSB4236: The SDK could not be found` e uma mensagem de resolver que não menciona o
pin em falta.

A forma inteira, quatro ficheiros:

```xml
<!-- EqDev.props — a definição única, lida pelo head E pelo Directory.Build.props -->
<Project>
    <PropertyGroup>
        <_EqDevPropsImported>true</_EqDevPropsImported>
    </PropertyGroup>
    <PropertyGroup Condition="'$(EqDevRoot)' == ''">
        <_EqDevCandidate>$(MSBuildThisFileDirectory)../equantic-ui</_EqDevCandidate>
        <EqDevRoot Condition="Exists('$(_EqDevCandidate)/src/eQuantic.UI.Primitives/eQuantic.UI.Primitives.csproj')">$(_EqDevCandidate)</EqDevRoot>
    </PropertyGroup>
</Project>
```

```xml
<!-- Directory.Build.props -->
<Project>
    <Import Project="$(MSBuildThisFileDirectory)EqDev.props" Condition="'$(_EqDevPropsImported)' != 'true'" />
    ...
</Project>
```

```xml
<!-- O HEAD: um <Project> pelado, porque o atributo Sdk não aceita Condition -->
<Project>
    <Import Project="$(MSBuildThisFileDirectory)../../EqDev.props" />

    <Import Project="$(EqDevRoot)/src/eQuantic.UI.Sdk.Native/Sdk/Sdk.props" Condition="'$(EqDevRoot)' != ''" />
    <Import Project="Sdk.props" Sdk="eQuantic.UI.Sdk.Native"                        Condition="'$(EqDevRoot)' == ''" />

    <PropertyGroup>
        <OutputType>Exe</OutputType>
    </PropertyGroup>

    <Import Project="$(EqDevRoot)/src/eQuantic.UI.Sdk.Native/Sdk/Sdk.targets" Condition="'$(EqDevRoot)' != ''" />
    <Import Project="Sdk.targets" Sdk="eQuantic.UI.Sdk.Native"                        Condition="'$(EqDevRoot)' == ''" />
</Project>
```

```xml
<!-- Toda BIBLIOTECA que referencia eQuantic.UI bifurca do mesmo jeito -->
<Project Sdk="Microsoft.NET.Sdk">
    <ItemGroup Condition="'$(EqDevRoot)' == ''">
        <!-- A plain .NET project: no eQuantic target fills a version here, so it states the one its app's SDK has -->
        <PackageReference Include="eQuantic.UI.Primitives" Version="(a versão do SDK)" />
    </ItemGroup>
    <ItemGroup Condition="'$(EqDevRoot)' != ''">
        <ProjectReference Include="$(EqDevRoot)/src/eQuantic.UI.Primitives/eQuantic.UI.Primitives.csproj" />
    </ItemGroup>
</Project>
```

Confira que pegou, em vez de assumir — a falha é silenciosa:

```bash
dotnet msbuild src/App/App.csproj -getProperty:_EqSourceTree          # true
dotnet msbuild src/Lib/Lib.csproj -t:ResolveReferences -getItem:ReferencePath | grep Primitives
# → .../equantic-ui/src/eQuantic.UI.Primitives/bin/... e NÃO ~/.nuget/packages/
```

O que custa: o primeiro build compila o framework inteiro a partir do código, e uma árvore partida
passa a ser um build de app partido. A guarda `Exists(...)` é o que mantém a CI e um clone limpo nos
pacotes publicados.

**Acrescentar o seu próprio projeto à sua própria solução pode arrastar este repo para dentro dela.**
O `dotnet sln add` lê o csproj, vê os `ProjectReference` do dev mode e puxa o `eQuantic.UI.Primitives`,
o `Components` e o pack de ícones para o SEU `.sln`. Inofensivo até alguém construir o braço de
fallback, onde esses caminhos não existem e a solução deixa de abrir. Confira o `.sln` depois de
acrescentar um projeto.

## Consumir um SDK não lançado a partir de pacotes locais

*Desde **0.2.0-preview.45***  <!-- eq:since 0.2.0-preview.45 symbol="GetDirectories('$(_NuGetCache)', 'equantic.*')" src="Directory.Build.targets" -->

Valide uma mudança do framework num app REAL — pacotes, `global.json`, restore, o caminho inteiro do
consumidor — sem cortar versão nem correr pipeline. O primeiro consumidor do Trilho W provou a sua
migração assim: frames byte-idênticos entre o build por pacotes e o build por source.

No checkout do framework:

```bash
dotnet pack -c Release -p:PackageVersion=1.0.0-dev -o artifacts/local-feed
```

`1.0.0-dev` nunca colide com uma versão publicada, os dois SDKs derivam a versão de cada pacote irmão
da sua própria, e nem os samples nem os testes empacotam — o feed é só produto. No app:

- `global.json`: `{ "msbuild-sdks": { "eQuantic.UI.Sdk.Native": "1.0.0-dev" } }` (ou `eQuantic.UI.Sdk`)
- `nuget.config`: `<clear />`, depois o feed local PRIMEIRO, nuget.org a seguir
- o ficheiro de projeto: `Sdk="eQuantic.UI.Sdk.Native"`, sem atributo de versão

Depois de cada repack, limpe a cópia em cache e restaure de novo — o NuGet nunca baixa outra vez uma
versão que já tem. O `EqClearCache` vive no `Directory.Build.targets` do framework, então corra
a partir desse checkout (ele alcança todo projeto pela solução); ele remove todo pacote `equantic.*`
do cache do NuGet reativamente:

```bash
dotnet msbuild -t:EqClearCache
```

```bash
dotnet restore --force
```

Prova headless para um app nativo, sem janela: `--Eq:Photon:ScreenshotPath out.png`.

## Arquivos-chave

| Arquivo               | Responsabilidade                                                 |
| --------------------- | ---------------------------------------------------------------- |
| `Sdk/Sdk.props`       | Adiciona os pacotes do framework — ou, ao lado de uma árvore de código, os PROJETOS do framework e as duas arestas das ferramentas (`_EqSourceTree`) |
| `Sdk/Sdk.targets`     | Encontra as ferramentas (`_EqSourceTree`: o build da árvore ou o `tools/` do pacote), resolve o Bun, instala os itens `<BunPackage>`, compila os componentes (com os source maps que o `EqSourceMaps` pede, e nenhum num publish), copia o runtime.js, escreve os vetores e o ícone do app, define a pasta de saída como static web assets; falha pelo nome quando uma ferramenta falta (EQ4001, EQ4002) |
| `Runtime.csproj`      | O TypeScript do runtime e a prova dele: o `-t:TestRuntime` roda `bun install --frozen-lockfile`, `tsc` e `vitest run` pelo bun embarcado. Não empacota nada e não é empacotado (`IsPackable=false`) |
| `Server.csproj`       | O único escritor do runtime: empacota `boot.ts` → `wwwroot/runtime.js` antes de todo build, embarca o arquivo (servido em `/_equantic/runtime/<set hash>/runtime.js`) e publica o mesmo arquivo como `tools/runtime/runtime.js` |
| `Runtime.{Os}{Arch}.csproj` | Empacota o executável compactado do Bun para um sistema e arquitetura |
| `Sdk.csproj`          | Empacota `Sdk/`, e recolhe `eqc` e `eqicon` em `tools/net10.0/` a partir dos projetos de ferramenta que referencia como arestas |

## Targets do MSBuild (ordem de execução)

### No SDK (consumidor)

Na ordem em que rodam num `dotnet build`:

1. **EqRequireIconTool** / **EqVectors** - quando `Assets/` existe, antes da compilação C#: falha com `EQ4001` se o `eqicon.dll` falta, senão escreve `Assets/**/*.svg` como `Vectors.g.cs`
2. **CoreCompile** - a compilação C# do app, target do próprio SDK do .NET; tudo abaixo roda depois dele
3. **ResolveBunZipPath** - encontra o .zip do Bun no cache do NuGet (ou ao lado do SDK numa árvore de código)
4. **EnsureBunExtracted** - descompacta o executável no cache do usuário, numa pasta com o nome do SHA-256 do zip, nunca ao lado do zip (`UnpackProgram`)
5. **ResolveBunPath** - define `$(BunPath)` para uso posterior
6. **InstallBunPackages** - instala os itens `<BunPackage>` via `bun add` (veja [BunPackage](BunPackage-pt-BR))
7. **EqRequireCompiler** - falha com `EQ4002` quando o `eqc.dll` não está onde o `EqcCliPath` diz
8. **EqCompile** - transpila C# → TypeScript → JavaScript
9. **EqCopyRuntime** - copia o runtime.js servido, do pacote Server (ao lado de uma árvore de código, o `wwwroot/runtime.js` do projeto Server), para wwwroot/\_equantic/, e apaga um `equantic.css` que um SDK anterior tenha deixado ali
10. **EqWebAppIcon** - quando há um ícone de app declarado: escreve os tamanhos do ícone, o `favicon.ico` da aba e o manifesto web
11. **_EqOutputAsStaticWebAssets** - define `wwwroot/_equantic/` como static web assets a partir do que os passos 8 a 10 escreveram, sem os mapas

Os passos 3 a 10 rodam onde rodam por causa do último. O `_EqOutputAsStaticWebAssets` se
pendura em `$(GenerateComputedBuildStaticWebAssetsDependsOn)`, o gancho do próprio pipeline de static
web assets para os assets que um build gera, que roda depois do `CoreCompile` e antes de o pipeline
resolver as entradas dele, e depende do compilador, da cópia do runtime e do ícone do app. O
`EqCompile` continua declarando `BeforeTargets="Build"`, e nessa hora já rodou.

A pasta não é `Content` pela mesma razão. O pipeline registra o que o `wwwroot/` contém enquanto o
projeto é avaliado, e o build depois reescreve esta pasta: um arquivo registrado e depois apagado faria
falhar a compressão do publish seguinte, e isso vale para todo mapa que um build Release remove, e para
todo chunk compartilhado que o bun renomeia quando muda um componente que duas páginas compartilham, na
sequência mais comum que existe: editar, depois publicar. Definida a partir do disco depois que os
escritores dela rodaram, a pasta chega à compressão, aos manifestos e ao publish como este build a
escreveu, e só isso. Um publish com `--no-build` carrega o manifesto do build em vez disso, então leva
os arquivos que o último build escreveu. Com `EqEnableCompilation=false` nenhuma das duas
metades se aplica, e os arquivos da pasta continuam sendo `Content` comum.

### No SDK (publish do consumidor)

1. **_EqKeepSourceMapsOutOfPublish** - depois do `ComputeResolvedFilesToPublishList`: tira do `ResolvedFileToPublish` todo `.map` em `wwwroot/_equantic/`, diga o `EqSourceMaps` o que disser. Os mapas também não estão entre os web assets acima, então esta é a segunda linha de defesa

### No Runtime (`-t:TestRuntime`)

1. **ResolveBunForRuntime** - encontra o Bun embarcado na árvore de código
2. **TestRuntime** - `bun install --frozen-lockfile`, depois `tsc` e `vitest run`. Nada é empacotado aqui

### No Server (build do pacote)

1. **ResolveBunForServer** - encontra o Bun embarcado na árvore de código
2. **BundleRuntime** - compila boot.ts → wwwroot/runtime.js, antes de todo build
3. **CollectServedRuntime** - na hora do pack, coloca em tools/runtime/runtime.js o wwwroot/runtime.js que o build escreveu, e nunca empacota de novo

## Arquitetura de pacotes e autocontenção

O eQuantic.UI segue uma **arquitetura de pacotes autocontidos**, em que cada pacote gerencia os próprios artefatos. O SDK age como orquestrador, referenciando os outros pacotes pelas propriedades `$(Pkg*)` do NuGet.

### Princípios da arquitetura

**Antes (problemático):**

```
Pacote SDK ❌
├─ runtime.js embarcado (copiado do Server)
└─ arquivos *.cs embarcados (copiados do Components)
```

Problemas: acoplamento forte, conflitos de versão, duplicação de artefatos

**Depois (correto):**

```
Pacote Server ✅
└─ tools/runtime/runtime.js (o runtime que ele serve, como arquivo)

Pacote Components ✅
└─ tools/strings/*.resx (os textos que os componentes falam)

Pacote SDK ✅
└─ Referencia os outros pacotes via $(PkgeQuantic_UI_*)
```

Benefícios: desacoplamento, versionamento correto, sem duplicação

### Entrega do runtime.js

**1. Empacotamento (desenvolvimento)**

Todo build do **eQuantic.UI.Server** escreve o bundle, e o compilador o embarca; na hora do pack um
target recolhe o mesmo arquivo. Um `<Content Condition="Exists(…)">` estático seria avaliado antes de
o bundle existir num build limpo, e o target recolhe o que o build escreveu sem empacotar de novo,
então um pack sem build não consegue escrever um segundo bundle depois do embarcado:

```xml
<!-- eQuantic.UI.Server.csproj -->
<PropertyGroup>
  <TargetsForTfmSpecificContentInPackage>$(TargetsForTfmSpecificContentInPackage);CollectServedRuntime</TargetsForTfmSpecificContentInPackage>
</PropertyGroup>

<ItemGroup>
  <!-- uma SAÍDA DE BUILD, nunca um arquivo comitado -->
  <None Remove="wwwroot/runtime.js" />
  <EmbeddedResource Include="wwwroot/runtime.js">
    <LogicalName>eQuantic.UI.Server.runtime.js</LogicalName>
  </EmbeddedResource>
</ItemGroup>

<Target Name="CollectServedRuntime">
  <ItemGroup>
    <TfmSpecificPackageFile Include="wwwroot/runtime.js" PackagePath="tools/runtime/runtime.js" />
  </ItemGroup>
  <Error Condition="!Exists('wwwroot/runtime.js')"
    Text="eQuantic.UI.Server: wwwroot/runtime.js was not produced, and the package would ship no runtime." />
</Target>

<Target Name="BundleRuntime" BeforeTargets="BeforeBuild" DependsOnTargets="ResolveBunForServer">
  <MakeDir Directories="wwwroot" />
  <Exec Command="&quot;$(_BunPath)&quot; build ../eQuantic.UI.Sdk/Resources/boot.ts --outfile wwwroot/runtime.js --minify-syntax --minify-whitespace" />
</Target>
```

O pacote que serve o runtime é o mesmo que o entrega, então o que um app recebe do servidor e o que o
build dele copia são um arquivo só.

**2. Entrega (build do consumidor)**

Durante o `dotnet build`, o target **EqCopyRuntime** do SDK executa:

```xml
<!-- Sdk/Sdk.targets -->
<Target Name="EqCopyRuntime" AfterTargets="EqCompile"
        Condition="'$(EqEnableCompilation)' == 'true'">
  <PropertyGroup>
    <!-- O arquivo do pacote Server, pela propriedade do NuGet -->
    <_RuntimeSourcePath Condition="'$(PkgeQuantic_UI_Server)' != ''">$(PkgeQuantic_UI_Server)/tools/runtime/runtime.js</_RuntimeSourcePath>

    <!-- Ao lado de uma árvore de código: a saída de build do próprio projeto Server -->
    <_RuntimeSourcePath
        Condition="'$(_RuntimeSourcePath)' == '' And Exists('$(MSBuildThisFileDirectory)../../eQuantic.UI.Server/wwwroot/runtime.js')">$(MSBuildThisFileDirectory)../../eQuantic.UI.Server/wwwroot/runtime.js</_RuntimeSourcePath>

    <_RuntimeDestPath>$(MSBuildProjectDirectory)/$(EqOutputPath)runtime.js</_RuntimeDestPath>
  </PropertyGroup>

  <Error Text="eQuantic.UI: the served runtime was not found. It ships inside the eQuantic.UI.Server package (version $(_EqVersion)) at tools/runtime/runtime.js; try 'dotnet restore --force'."
         Condition="'$(_RuntimeSourcePath)' == '' Or !Exists('$(_RuntimeSourcePath)')" />

  <Copy SourceFiles="$(_RuntimeSourcePath)" DestinationFiles="$(_RuntimeDestPath)" SkipUnchangedFiles="true" />
  <!-- a folha de estilos base que um SDK anterior copiava para cá, e que nenhuma página linkava -->
  <Delete Files="$(MSBuildProjectDirectory)/$(EqOutputPath)equantic.css" />
</Target>
```

Um app em execução nunca lê essa cópia: o Server responde `/_equantic/runtime/<set hash>/runtime.js` com o bundle que
embarca, antes dos arquivos estáticos. A cópia é para as ferramentas que carregam os módulos de um app
fora de um servidor (o preview do VS Code lê `wwwroot/_equantic/runtime/<set hash>/runtime.js`), e é por isso que ela é
esse bundle, byte a byte.

### Os textos dos componentes

**1. Empacotamento (desenvolvimento)**

Durante o `dotnet pack` do **eQuantic.UI.Components**:

```xml
<!-- eQuantic.UI.Components.csproj -->
<ItemGroup>
  <Content Include="SdkResources*.resx" PackagePath="tools\strings\" />
</ItemGroup>
```

O pacote Components embarca os textos que os componentes falam, e nenhum código: o build de um app lê os tipos no assembly.

**2. Compilação (build do consumidor)**

Durante o `dotnet build`, o target **EqCompile** do SDK executa:

```xml
<!-- Sdk/Sdk.targets -->
<Target Name="EqCompile" BeforeTargets="Build"
        DependsOnTargets="ResolveReferences;FindReferenceAssembliesForReferences;GenerateGlobalUsings">
  <PropertyGroup>
    <!-- O pacote Components, pela propriedade do NuGet -->
    <_EqcLibraryStringsDir Condition="'$(PkgeQuantic_UI_Components)' != ''">$(PkgeQuantic_UI_Components)/tools/strings</_EqcLibraryStringsDir>

    <!-- Alternativa pela árvore de código (só em desenvolvimento) -->
    <_DevComponentsDir>$(MSBuildThisFileDirectory)../../eQuantic.UI.Components</_DevComponentsDir>
    <_EqcLibraryStringsDir
        Condition="'$(_EqcLibraryStringsDir)' == '' And Exists('$(_DevComponentsDir)')">$(_DevComponentsDir)</_EqcLibraryStringsDir>
  </PropertyGroup>

  <Error Text="eQuantic.UI: the component library's strings were not found. They ship inside the eQuantic.UI.Components package (version $(_EqVersion)) at tools/strings/; try 'dotnet restore --force'."
         Condition="'$(_EqcLibraryStringsDir)' == '' Or !Exists('$(_EqcLibraryStringsDir)')" />

  <!-- O que o eqc recebe é um arquivo, um argumento por linha, entre eles os mesmos assemblies
       contra os quais o csc compila (refs), para o modelo semântico do eqc bater com o build real -->
  <WriteLinesToFile File="$(_EqcArgumentsPath)" Lines="@(_EqcArgument->'%(Value)')" Overwrite="true" />
  <!-- Dois argumentos: o compilador, e aquele arquivo pelo caminho completo -->
  <RunProgram Program="dotnet" Arguments="@(_EqcStartArgument)" />
</Target>
```

No `Sdk.targets` isso são três targets, encadeados: o que o eqc lê (a pasta do app, os textos da biblioteca e as listas das
referências, dos pacotes de ícones e dos projetos referenciados), o arquivo de resposta, e o próprio
eqc. O eqc é iniciado com a `RunProgram`, a task com que o SDK inicia todo programa: o compilador e o
arquivo de resposta pelo caminho completo, como uma lista de argumentos, sem shell entre o build e o
programa. O `Exec` do próprio MSBuild escreve o comando num script que um shell lê primeiro, e esse
shell lê um nome de assembly `Cash$Flow` como `Cash`. Então um nome ou uma pasta com `$`, crase ou
aspas, simples ou duplas, chega ao eqc como é, e ao bun depois dele, a quem o eqc entrega cada caminho
como um argumento à parte (*Desde 0.2.0-preview.62*).

O mesmo vale para todo outro programa que os dois SDKs iniciam: o `chmod` e o `bun add` do bun, o
`eqicon`, o `git` numa árvore de fontes e, no macOS, `codesign`, `ditto`, `notarytool`, `stapler` e
`hdiutil`. Um argumento é um item cujo metadado `Value` guarda o texto, depois do metadado `Option`
quando ele nomeia uma opção, então o MSBuild nem o divide num ponto e vírgula nem expande um curinga
nele. As tasks viajam dentro dos pacotes dos SDKs, em `tools/netstandard2.0/`, e um programa que falha
sem um erro próprio é o `EQ4004`, que nomeia os argumentos com que foi iniciado.

O `BeforeTargets="Build"` é o mais tarde que o target pode rodar. Num build ele roda antes, logo
depois do `CoreCompile`, porque o target que define a pasta de saída como static web assets depende
dele (veja a ordem de execução acima).

### Principais benefícios da arquitetura

- **Desacoplamento**: o SDK não embarca artefatos de outros pacotes
- **Versionamento correto**: o SDK lê os artefatos da versão que o NuGet resolveu — nunca carrega uma cópia que possa discordar do pacote instalado
- **Sem duplicação**: cada artefato existe só no pacote de origem dele
- **Flexibilidade**: os pacotes evoluem independentemente, sem acoplamento forte
- **Interface clara**: o SDK referencia os pacotes por propriedades bem definidas do NuGet (`$(Pkg*)`)
- **Alternativa em desenvolvimento**: os caminhos da árvore de código funcionam para o desenvolvimento do framework

### O núcleo do runtime e o runtime de dev

*Desde **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="runtime.modules.json" src="src/eQuantic.UI.Server" -->

Uma página chega ao runtime como um único módulo, `@equantic/runtime`, que o import map do shell aponta para
`/_equantic/runtime/<set hash>/runtime.js`. Esse arquivo é a entrada do NÚCLEO, e o núcleo é a entrada e os chunks que
ela importa estaticamente, que o navegador busca junto com ela; a seção abaixo diz como o conjunto é construído. Uma
segunda entrada, `runtime.dev.js`, é o mesmo núcleo com o laço de dev (o overlay de erro e a captura dos campos de uma
página em volta de um hot reload), escrita a partir do `boot.dev.ts` pelo mesmo build; o import map do servidor indica
ela no lugar em Development e com hot reload, então uma página de produção não carrega nenhum byte do laço de dev. As
duas entradas importam os mesmos chunks do núcleo, então o laço lê as próprias classes do runtime e `instanceof`
responde verdadeiro.

**O que o núcleo cumpre**

- **O que uma página carrega primeiro**: o núcleo, e nada da biblioteca de componentes, cujos módulos chegam com a página que os alcança. [Performance](Performance-pt-BR) tem o núcleo medido a cada passo desde a 0.2.0-preview.80 e o que cada página do sample do dashboard baixa.
- **Tamanho**: um orçamento, não um número citado aqui. O `ServedRuntimeBudgetTests` comprime em gzip cada arquivo do núcleo como o Server o embarca (`CompressionLevel.SmallestSize`), soma-os e compara a soma com o registro em `tests/eQuantic.UI.Server.Tests/Budgets/served-runtime.json`: crescer mais de 1% falha, e encolher mais de 5% também, o que trava um ganho. Uma mudança que passa de um dos dois grava o próprio delta ao lado da base, `Budgets/served-runtime/<branch>.json`, com `EQ_UPDATE_RUNTIME_BUDGET=1` e `EQ_RUNTIME_BOUGHT` dizendo o que os bytes compraram, e uma release soma os deltas na base (`./scripts/fold-runtime-budget.sh`), então dois pull requests nunca reescrevem o mesmo número

Os módulos de página são o caso oposto. O eqc roda o bun com `--splitting`, então o que dois ou mais
módulos compartilham é um chunk com o nome de um deles e um hash (`NotFoundScreen-<hash>.js`
no sample do dashboard é o shell do console dele, não um segundo tipo com esse nome), e ele carrega uma
vez, com a primeira página que precisa dele. Os tamanhos deles são reportados em vez de barrados,
porque um módulo de página é o código do próprio app: o CI escreve o tamanho de cada um, cru e em gzip,
no resumo do job de todo pull request.

O bun calcula esse hash a partir do que o chunk contém e do caminho de cada módulo dele, contado da
pasta em que o bun roda. Por isso o eqc roda o bun na pasta do projeto, onde quer que o próprio eqc
rode, e um chunk mantém o nome de um build para o outro enquanto o que ele contém não muda.

#### Dois builds do Server ao mesmo tempo

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="RuntimeSetLock" src="src/eQuantic.UI.Compiler" -->

Dois builds do Server a partir de um mesmo checkout, em quaisquer duas configurações (o `dotnet watch` recompilando
o Debug ao lado de um `dotnet test -c Release`), escrevem o conjunto um de cada vez. O `eqc runtime-set` segura a sua
pasta de rascunho e `wwwroot/runtime/` durante toda a execução, seja como for que um build as nomeie, por um link ou
noutra caixa, e o segundo build espera, dizendo "another build is writing the runtime's set", e depois encontra o
conjunto no lugar. Um build que não consegue segurá-las em dez minutos falha, nomeando a pasta e o processo que a segura.

## O runtime é um conjunto de módulos (*Since 0.3.0-preview.1*)

`runtime.js` é o núcleo, não o runtime inteiro. O `BundleRuntime` do Server roda `eqc runtime-set`, que constrói o núcleo, o
runtime de desenvolvimento (`runtime.dev.js`) e os módulos que o núcleo não carrega (toda a biblioteca de componentes, os três motores por trás dela e as classes de nó cujo lowering é adiado) em UM build do bun com `--splitting`: o que dois deles compartilham vira um chunk próprio, e um módulo
tem uma cópia e um estado. Ele escreve o conjunto em `wwwroot/runtime/` e o `runtime.modules.json` a partir do que o bundler exportou:
para cada nome, o módulo que o exporta, e o hash do conjunto.

O núcleo é o que o `boot.ts` alcança por import estático, e a biblioteca não tem barril: uma página baixa o módulo de um componente, e o que só esse componente usa, quando o grafo de módulos dela alcança o componente, e nunca de outro modo.

- O eqc lê esse manifesto (`--runtime-modules`, entregue pelo `Sdk.targets`): um nome que o núcleo exporta é importado de `@equantic/runtime`,
  um nome que uma entrada exporta, de `@equantic/runtime/<Entrada>`, e um tipo que o manifesto não tem é o erro de build `EQ0003`.
- O Server serve o conjunto em `/_equantic/runtime/<hash do conjunto>/`, imutável e comprimido, e o import map da página nomeia o núcleo e o
  prefixo: `"@equantic/runtime": "/_equantic/runtime/<hash>/runtime.js"` e `"@equantic/runtime/": "/_equantic/runtime/<hash>/"`. O hash vem
  dos arquivos do conjunto e muda com o SDK, nunca com o build do app, então um módulo tem uma URL só durante a vida de um documento,
  inclusive num hot reload.
- O pacote leva o conjunto em `tools/runtime/`, e o `EqCopyRuntime` copia essa pasta para `wwwroot/_equantic/runtime/`.
- O documento pré-carrega o grafo da sua página. O eqc escreve `wwwroot/_equantic/modules.graph.json` ao lado do bundle: para cada página
  e para o layout, os módulos do app que ela alcança por import estático e os módulos do conjunto por trás deles, lidos dos grafos dos
  próprios bundlers. O servidor escreve um `<link rel="modulepreload">` por módulo do fecho do núcleo (o do runtime de desenvolvimento onde o
  ciclo de desenvolvimento roda) e do grafo da página e do layout, com o nonce da página, depois do import map. Cada um nomeia a URL pela
  qual a página depois importa o módulo, então o navegador pede o grafo inteiro de uma vez, e cada módulo uma vez só, em vez de descobri-lo
  um import por vez. O app não escreve nada.
