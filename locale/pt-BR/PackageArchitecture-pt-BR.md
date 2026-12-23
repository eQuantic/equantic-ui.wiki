# Arquitetura de pacotes

> 🌐 Esta página em: [English](PackageArchitecture) · **Português** · [Español](PackageArchitecture-es) · [Français](PackageArchitecture-fr) · [Deutsch](PackageArchitecture-de)

Este documento explica a arquitetura de pacotes do eQuantic.UI e os princípios por trás do design autocontido dela.

## Princípio central: pacotes autocontidos

Cada pacote do eQuantic.UI é **autocontido** e gerencia os próprios artefatos. O SDK age como um orquestrador que referencia os outros pacotes pelas propriedades autogeradas do NuGet.

### A razão do design

**O antipadrão que o design rejeita, o SDK embarcando artefatos de outros pacotes:**

```
eQuantic.UI.Sdk.nupkg ❌
├─ tools/runtime/runtime.js (copiado do Server)
└─ tools/StandardComponents/*.cs (copiado do Components)
```

**Por que esse formato falha:**

- **Acoplamento forte**: o SDK conhece diretamente as entranhas do Server e do Components
- **Conflitos de versão**: o consumidor restaura uma versão do Server e o SDK carrega uma cópia de outra
- **Duplicação de artefatos**: os mesmos arquivos existem em vários pacotes
- **Inflexível**: não dá para atualizar o Server ou o Components sem republicar o SDK

### A arquitetura: pacotes autocontidos

```
eQuantic.UI.Server.nupkg ✅
├─ lib/net10.0/eQuantic.UI.Server.dll (embarca o runtime que serve em /_equantic/runtime/<set hash>/runtime.js)
└─ tools/runtime/runtime.js (os mesmos bytes, para o SDK copiar)

eQuantic.UI.Components.nupkg ✅
└─ tools/source/*.cs (autogerido)

eQuantic.UI.Spreadsheets.nupkg ✅
└─ tools/source/*.cs (autogerido)

eQuantic.UI.Sdk.nupkg ✅
├─ Sdk/Sdk.props   (inclui automaticamente Primitives, Code, Sheet, Components, Charts, Spreadsheets, Web, Server,
│                   o pacote do bun da plataforma e o analisador Generators)
├─ Sdk/Sdk.targets (resolve os artefatos dos outros pacotes pelas propriedades $(Pkg*))
├─ tools/net10.0/  (eqc e eqicon, as duas ferramentas de build que o SDK executa)
└─ tools/netstandard2.0/  (as tasks que as iniciam, e a todo outro programa, sem shell)
```

**Benefícios:**

- ✅ **Desacoplamento**: cada pacote possui e gerencia os artefatos dele
- ✅ **Versionamento correto**: a versão instalada pelo consumidor é sempre a usada
- ✅ **Sem duplicação**: uma única fonte da verdade por artefato
- ✅ **Evolução independente**: os pacotes podem ser atualizados separadamente
- ✅ **Interface clara**: o SDK usa propriedades bem definidas do NuGet

## Responsabilidades dos pacotes

Não existe um pacote `eQuantic.UI.Core`: cada parte vive no assembly que é dono dela. A superfície do
DOM fica no **Web**, os atributos de contrato no **Primitives**, metadados e assets no **Server**, o
estado de otimização de imagens no **Images**, e `[Page]` e `[ServerAction]` vêm com o namespace que a
página já importa para o vocabulário.

### eQuantic.UI.Primitives

**Propósito**: o vocabulário abstrato e os contratos

**Contém:**

- O vocabulário visual contra o qual um componente é escrito: nós, layout, estilos tipados, tokens, tema
- As bases de componente, `StatelessComponent` e `StatefulComponent`
- Os atributos de contrato: `[Page]`, `[ServerAction]`, `[ServerOnly]`, `[Authorize]`, `[AllowAnonymous]`, `[FormModel]`, `[UiFactory]`

**Empacota:** apenas a DLL compilada (sem artefatos adicionais). Zero dependências.

### eQuantic.UI.Web

**Propósito**: o realizador web, e a válvula de escape para o DOM

**Contém:**

- O realizador que baixa os componentes compartilhados para DOM e CSS atômico
- A válvula de escape: `HtmlElement`, `HtmlNode`, `HtmlStyle`, `DynamicElement`, `IComponent`, `RenderContext`, `ClassBuilder`

**Empacota:** apenas a DLL compilada (sem artefatos adicionais)

### eQuantic.UI.Components

**Propósito**: a biblioteca de componentes write-once (Button, Input, Card, etc.), escrita contra o Primitives e realizada por alvo

**Contém:**

- A DLL compilada para uso em tempo de execução
- Os **arquivos de código** (`tools/source/*.cs`) para a resolução de tipos do compilador, com os `.resx` do próprio SDK ao lado do seu Designer

**Empacotamento:**

```xml
<!-- eQuantic.UI.Components.csproj -->
<ItemGroup>
  <Content Include="**\*.cs" Exclude="obj\**;bin\**" PackagePath="tools\source\" />
  <Content Include="SdkResources*.resx" PackagePath="tools\source\" />
</ItemGroup>
```

**Por que arquivos de código?**

O compilador (`eqc.dll`) constrói um modelo semântico da página que transpila, e esse modelo precisa
das definições dos componentes: quando uma página compõe `Button(…)`, o compilador lê a classe
`Button` a partir das fontes do Components. O JavaScript da biblioteca NÃO é compilado por app: os
módulos transpilados são módulos do conjunto do runtime, ao lado do núcleo `runtime.js`, e o eqc encaminha os
imports de `using eQuantic.UI.Components` para a entrada do conjunto que tem cada um.

**Uso pelo SDK:**

```xml
<!-- Sdk/Sdk.targets, target EqCompile -->
<_StandardComponentsDir Condition="'$(PkgeQuantic_UI_Components)' != ''">$(PkgeQuantic_UI_Components)/tools/source</_StandardComponentsDir>
<_EqcSourceDirs>$(MSBuildProjectDirectory);$(_StandardComponentsDir)</_EqcSourceDirs>

<!-- Entregue ao compilador num arquivo de resposta, um argumento por linha, com os mesmos
     assemblies contra os quais o csc compila (refs). O eqc é iniciado com a RunProgram, o compilador
     e aquele arquivo como uma lista de argumentos, para nenhum shell ler um caminho ou um nome -->
<RunProgram Program="dotnet" Arguments="@(_EqcStartArgument)" />
```

### eQuantic.UI.Runtime

**Propósito**: o TypeScript do runtime do browser (DOM virtual, reconciliador, gestão de estado) e a prova dele

**Empacota:** nada. O projeto não é empacotado (`IsPackable=false`): o bundle que um app roda é
escrito pelo `eQuantic.UI.Server` a partir do `boot.ts`, que importa este TypeScript, e é esse pacote
que o carrega (abaixo). O que o projeto roda é a prova do runtime, pelo bun embarcado:
`dotnet build src/eQuantic.UI.Runtime -t:TestRuntime` instala as dependências do `bun.lock` como
estão fixadas, verifica os tipos com o `tsc` e roda o vitest uma vez.

### eQuantic.UI.Runtime.{Os}{Arch}

**Propósito**: o Bun embarcado, um pacote por sistema e arquitetura: `Osx64`, `OsxArm64`, `Win64`, `WinArm64`, `Linux64`, `LinuxArm64`

**Contém:**

- O executável do Bun, compactado (`tools/bun/bun-darwin.zip`, `bun-linux.zip` ou `bun.exe.zip`); o SDK o descompacta no cache do usuário, nunca na pasta do pacote, então o cache de pacotes pode ser somente leitura
- Nada mais. Os pacotes não declaram dependências

**Por que pacotes separados?**

- O `Sdk.props` referencia exatamente UM deles, escolhido por `[MSBuild]::IsOSPlatform` e pela `OSArchitecture` da máquina, então o consumidor baixa um binário, nunca seis
- Separação limpa entre a lógica de runtime e as ferramentas de build
- A versão e o SHA-256 de cada zip estão fixados no `bun-toolchain.json` e conferidos pelos testes. Veja [Fluxo de build](BuildFlow-pt-BR)

### eQuantic.UI.Server

**Propósito**: integração com o ASP.NET Core

**Contém:**

- Renderização no servidor (SSR)
- O sistema de RPC dos Server Actions
- Middleware e roteamento
- Metadados (`SeoBuilder`, `MetaTags`, `IHandleMetadata`) e assets (`IRequireAssets`, `AssetBuilder`)
- O runtime.js embarcado, servido em `/_equantic/runtime/<set hash>/runtime.js`
- `tools/runtime/runtime.js`: os mesmos bytes como arquivo, para o SDK copiar ao lado dos módulos de um app

**Nota:** o Server é o único escritor do runtime. O target `BundleRuntime` dele empacota o `boot.ts`
em `wwwroot/runtime.js` antes de todo build; o compilador embarca esse arquivo como
**EmbeddedResource**, que é o que `/_equantic/runtime/<set hash>/runtime.js` responde, e o target de pack
`CollectServedRuntime` coloca o mesmo arquivo em `tools/runtime/runtime.js`. A cópia de tempo de build
do consumidor é esse arquivo, byte a byte.

### eQuantic.UI.Generators

**Propósito**: o gerador de código que escreve a superfície declarativa de factories para os componentes do PRÓPRIO app

**Contém:**

- Só os geradores e os analisadores deles: as fábricas, os formulários, os valores que uma página hidrata, a política de conteúdo que o build lê e as verificações `EQ3106` a `EQ3108`. O `Sdk.props` os entrega como analisador (`PrivateAssets="all"`), então são uma dependência de tempo de build e nada deles viaja com o app
- Um app Photon recebe as fábricas, os formulários e as mesmas verificações do `eQuantic.UI.Native.Generators`, compilados dos mesmos arquivos, então nenhum dos SDKs traz um segundo assembly
- Deixe as fábricas de fora com `<EqGenerateFactorySurface>false</EqGenerateFactorySurface>`. Veja [Superfície declarativa](DeclarativeSurface-pt-BR)

### eQuantic.UI.Sdk

**Propósito**: o orquestrador do SDK MSBuild

**Contém:**

- `Sdk.props` - inclui automaticamente Primitives, Code, Sheet, Components, Charts, Spreadsheets, Web, Server, o pacote do bun da plataforma e o analisador Generators
- `Sdk.targets` - os targets MSBuild de compilação, da cópia do runtime.js, do catálogo de vetores e do ícone web do app
- `tools/net10.0/eqc.dll` - o executável do compilador (projeto `eQuantic.Build`)
- `tools/net10.0/eqicon.dll` - a ferramenta de ícones (projeto `eQuantic.UI.Native.Build`): `Assets/**/*.svg` → `Vectors.g.cs`, e o ícone do app → `wwwroot/_equantic/icons`
- `tools/netstandard2.0/eQuantic.UI.Sdk.Tasks.dll` - as tasks do MSBuild com que o SDK inicia todo programa (projeto `eQuantic.UI.Sdk.Tasks`): a `RunProgram`, um programa e uma lista de argumentos sem shell, e a `LinkDirectory`, o link do `node_modules` que um `BunPackage` precisa. netstandard2.0 é o que todo MSBuild carrega, o do .NET SDK e o do Visual Studio (*Desde 0.2.0-preview.62*)

As duas ferramentas e as tasks chegam a `tools/` como **arestas do grafo de build do próprio projeto do SDK**:
itens `ProjectReference` com `ReferenceOutputAssembly="false"` e `PrivateAssets="All"`, cuja saída o
target de pack `CollectBuildOutput` recolhe. Nada linka contra elas e o pacote não ganha dependência.

**NÃO contém:**

- ❌ Artefatos do runtime (referencia o pacote Server)
- ❌ Código dos componentes (referencia o pacote Components)

**Responsabilidades:**

1. **Gestão de pacotes**: inclui automaticamente os pacotes necessários pelo `Sdk.props`
2. **Orquestração do build**: coordena compilação, empacotamento e geração de assets
3. **Resolução de artefatos**: resolve o runtime.js e as fontes dos componentes a partir dos pacotes deles
4. **Ferramental**: fornece o compilador (`eqc.dll`) e a ferramenta de ícones (`eqicon.dll`)

### eQuantic.UI.Sdk.Native

**Propósito**: o mesmo SDK para dispositivos (macOS, iOS, Android). Veja [Photon](Photon-pt-BR)

Ele responde às duas perguntas acima do mesmo jeito: os pacotes irmãos resolvem na versão do próprio
SDK, e a ferramenta que ele executa (`eqicon`, para o ícone do app, o bundle, o manifesto de
capacidades e os catálogos de vetores e de fontes) é ou o que a árvore de código acabou de construir, ou o que o pacote enviou em
`tools/net10.0/`.

### Uma biblioteca de fontes: um pacote de C# write-once

*Desde **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="class FormulaCalculator" src="src/eQuantic.UI.Sheet.Formulas" -->

**Propósito**: um pacote opcional cujo C# é compilado COM cada app, de modo que um app que não o referencia nada paga
por ele. [`eQuantic.UI.Sheet.Formulas`](Formulas-pt-BR) é o primeiro; qualquer autor de pacote pode escrever outro.

**Contém:**

- Os arquivos `.cs` do pacote em `tools/source`, como `Components`, `Charts` e `Spreadsheets` já entregam os seus
- Um `EqSourceLibrary.marker` na raiz de `tools/source`. É a declaração do próprio pacote de que seu C# chega ao
  navegador, e o pack escreve nele o que o compilador do pacote compilou: as `DefineConstants` do projeto e seus itens
  Compile, um caminho por linha, e os arquivos que o build gerou. Um arquivo vinculado de fora do projeto é empacotado
  em `linked/`
- O assembly em `lib/`, uma referência .NET comum para o Photon e para o servidor

Um projeto se declara mantendo um `EqSourceLibrary.marker` próprio ao lado do arquivo de projeto, e o `dotnet pack` faz
o resto; nenhuma propriedade de MSBuild é acrescentada.

**Como o SDK o entrega ao eqc:** o `Sdk.targets` encontra o marker ao lado de um assembly referenciado como encontra o de
um pacote de ícones (`<pacote>/lib/<tfm>/X.dll` até `<pacote>/tools/source`) e põe o pacote na lista de projetos
referenciados que entrega ao eqc, com os fontes que o marker nomeia. O eqc então o compila como compila um projeto que
o app referencia: só o que as páginas alcançam vira módulo do bundle do app, cada um com o escopo de C# e as constantes
do próprio pacote, e um tipo alcançado que não pode cruzar é reportado onde é declarado. Ao lado de uma árvore de fontes,
uma `ProjectReference` a um projeto do SDK cujo diretório guarda o marker permanece nessa lista, onde todo outro projeto
do SDK é do runtime. O eqc recusa um marker que nomeia um arquivo fora do pacote.

**O que decide "o runtime o fornece":** o assembly do próprio tipo, antes do seu namespace. `eQuantic.UI.Sheet.Formulas`
começa como o `eQuantic.UI.Sheet` do motor, e só o namespace teria importado seus tipos de um `runtime.js` que não os tem.

**NÃO muda:** o `runtime.js` servido, byte a byte, com o pacote e sem ele; e um app que não referencia o pacote não tem
nenhum módulo dele.

#### O pacote de uma linguagem de design

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="eQuantic.UI.Material.MaterialColorRoles" src="src/eQuantic.UI.Material" -->

O [`eQuantic.UI.Material`](DesignSystem-pt-BR#os-records-próprios-de-um-tema) carrega as suas fontes do mesmo jeito, com um `EqSourceLibrary.marker` ao lado do arquivo de projeto, então uma página que lê os seus records (`context.Theme.Value<MaterialColorRoles>()`) ou monta o seu tema (`MaterialTheme.FromSeed(seed)`) recebe o gêmeo exato do que alcança. A leitura de um record de um pacote que não carrega fontes é um erro de build que nomeia o pacote (EQ2020). **Ainda não para um pacote escrito fora deste repositório:** o passo que escreve o marker e empacota as fontes é deste repositório, então o `dotnet pack` não o faz para o pacote de outro autor até que o passo de empacotamento chegue a todo projeto que referencia o vocabulário (#2551).

### eQuantic.UI.Lucide / Heroicons / ...

**Propósito**: catálogos de ícones

**Contêm:**

- Um `IconGlyph` gerado por ícone, como propriedade para o trimmer poder descartar os que ninguém nomeia: dados write-once, usados igual na web e no nativo
- Um `EqIconPack.marker` na raiz do código. O SDK descobre um pacote referenciado por esse marcador e entrega as fontes dele ao eqc como fontes de referência, então um glifo é inserido no ponto de uso e nenhum módulo JavaScript por pacote é enviado
- Nenhuma chamada de registro: referenciar o pacote é toda a configuração. Veja [Ícones](Icons-pt-BR)

### eQuantic.UI.Charts.ChartJs / ApexCharts

**Propósito**: componentes de gráfico especializados

**Contêm:**

- Wrappers de gráfico
- Declarações de asset via `IRequireAssets`
- **API fluente**: registra a si mesmo pelas extensões `UseChartJs()` / `UseApexCharts()` sobre o `UIOptions`.

### eQuantic.UI.Design

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class DesignEngine" src="src/eQuantic.UI.Design" -->

**Propósito**: O motor de design, para um editor ou um servidor. Nunca é dependência de uma app: nenhum dos SDKs o referencia.

**Contém:**

- A sessão que compila o buffer em edição contra o projeto real, e as operações do protocolo de design, compostas com `services.AddDesignEngine()`
- `tools/eqphoton/`: o renderizador Photon que o motor inicia a cada frame nativo, que `buildTransitive/eQuantic.UI.Design.targets` copia para `eqphoton/` ao lado da saída do projeto que o consome
- **Classe de superfície `tool`**: a sua API serve as ferramentas do SDK e fica fora da promessa de compatibilidade, como a do `eQuantic.UI.Compiler`

## Propriedades de pacote do NuGet

O NuGet gera uma propriedade `$(Pkg*)` para um pacote instalado SÓ quando o `PackageReference` dele
carrega `GeneratePathProperty="true"`. O `Sdk.props` a coloca exatamente nos pacotes cujo CONTEÚDO os
targets leem, a saber Components, Charts, Spreadsheets, Server e o pacote do bun da plataforma:

```xml
<!-- Autogerado em obj/*.nuget.g.props -->
<PropertyGroup>
  <PkgeQuantic_UI_Components>/Users/name/.nuget/packages/equantic.ui.components/<version></PkgeQuantic_UI_Components>
  <PkgeQuantic_UI_Charts>/Users/name/.nuget/packages/equantic.ui.charts/<version></PkgeQuantic_UI_Charts>
  <PkgeQuantic_UI_Spreadsheets>/Users/name/.nuget/packages/equantic.ui.spreadsheets/<version></PkgeQuantic_UI_Spreadsheets>
  <PkgeQuantic_UI_Server>/Users/name/.nuget/packages/equantic.ui.server/<version></PkgeQuantic_UI_Server>
  <PkgeQuantic_UI_Runtime_OsxArm64>/Users/name/.nuget/packages/equantic.ui.runtime.osxarm64/<version></PkgeQuantic_UI_Runtime_OsxArm64>
</PropertyGroup>
```

**O SDK usa essas para resolver artefatos:**

```xml
<!-- Sdk/Sdk.targets -->
<Target Name="EqCopyRuntime">
  <PropertyGroup>
    <_RuntimeSourcePath>$(PkgeQuantic_UI_Server)/tools/runtime/runtime.js</_RuntimeSourcePath>
  </PropertyGroup>
  <Copy SourceFiles="$(_RuntimeSourcePath)" DestinationFiles="..." />
</Target>
```

**Benefícios:**

- ✅ O SDK não precisa conhecer os detalhes de estrutura dos pacotes
- ✅ Funciona com qualquer versão de pacote que o consumidor instale
- ✅ Resolução de cache automática pelo NuGet
- ✅ Nenhum caminho fixo

## Gestão de versões

### Uma versão

Todo pacote é versionado a partir de UMA linha no `Directory.Build.props` do repositório, e uma tag de
release publica todos nessa versão. O número atual não é citado aqui de propósito: ele muda a cada
release, e um número velho na documentação é como se engana quem lê. Leia o arquivo.

### O SDK fixa os irmãos na própria versão

O `Sdk.props` lê a versão do nuspec do próprio pacote do SDK instalado e pede cada irmão nessa versão.
A alternativa é um curinga, para que um build ao lado da árvore de código, que não tem nuspec,
nunca falhe por falta de um número:

```xml
<!-- Sdk/Sdk.props -->
<PropertyGroup Condition="Exists('$(_EqSdkNuspecPath)')">
  <_EqSdkVersion>$([System.Text.RegularExpressions.Regex]::Match($([System.IO.File]::ReadAllText('$(_EqSdkNuspecPath)')),
      '&lt;version&gt;(.+?)&lt;/version&gt;').Groups[1].Value)</_EqSdkVersion>
</PropertyGroup>
<PropertyGroup Condition="'$(_EqSdkVersion)' != ''">
  <_EqVersion>$(_EqSdkVersion)</_EqVersion>
</PropertyGroup>
<PropertyGroup Condition="'$(_EqVersion)' == ''">
  <_EqVersion>*</_EqVersion>
</PropertyGroup>

<ItemGroup Condition="'$(_EqSourceTree)' != 'true'">
  <!-- IsImplicitlyDefined: Central Package Management takes these versions, and an id an app writes again keeps
       this item (and its GeneratePathProperty) instead of losing it to the app's. -->
  <PackageReference Include="eQuantic.UI.Primitives" Version="$(_EqVersion)" IsImplicitlyDefined="true" />
  <PackageReference Include="eQuantic.UI.Code" Version="$(_EqVersion)" IsImplicitlyDefined="true" />
  <PackageReference Include="eQuantic.UI.Sheet" Version="$(_EqVersion)" IsImplicitlyDefined="true" />
  <PackageReference Include="eQuantic.UI.Components" Version="$(_EqVersion)" IsImplicitlyDefined="true" GeneratePathProperty="true" />
  <PackageReference Include="eQuantic.UI.Charts" Version="$(_EqVersion)" IsImplicitlyDefined="true" GeneratePathProperty="true" />
  <PackageReference Include="eQuantic.UI.Spreadsheets" Version="$(_EqVersion)" IsImplicitlyDefined="true" GeneratePathProperty="true" />
  <PackageReference Include="eQuantic.UI.Web" Version="$(_EqVersion)" IsImplicitlyDefined="true" />
  <!-- O Server carrega o runtime que serve também como arquivo (tools/runtime/runtime.js). -->
  <PackageReference Include="eQuantic.UI.Server" Version="$(_EqVersion)" IsImplicitlyDefined="true" GeneratePathProperty="true" />
  <!-- mais o ÚNICO pacote eQuantic.UI.Runtime.{Os}{Arch} desta máquina -->
</ItemGroup>
```

Assim o consumidor declara a versão UMA vez, na entrada `msbuild-sdks` do `global.json` que o template
carimba, e os irmãos seguem. O SDK nativo faz o mesmo com a alternativa `*-*`, para um SDK preview
conseguir restaurar os próprios irmãos preview.

#### Um pacote opcional também leva a versão do SDK

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="_EqApplyImplicitVersions" src="src/eQuantic.UI.Sdk" -->

Um app referencia um pacote opcional só pelo id, `<PackageReference Include="eQuantic.UI.Lucide" />`, e
o SDK dá a ele a própria versão, como dá às suas referências: um target do SDK, executado antes de os
pacotes serem coletados para um restore, preenche toda referência `eQuantic.UI` sem versão e, sob o
Central Package Management, acrescenta o `PackageVersion` que o app não listou. `_EqVersion` é do
próprio SDK e não é mais algo que um app define: um projeto que ainda define `EQuanticUIVersion`
encontra o [EQ4011](Diagnostics-pt-BR). Ao lado da árvore de código-fonte do repositório não há pacote
nem versão, então uma referência sem versão a um pacote `eQuantic.UI` ali falha com o
[EQ4012](Diagnostics-pt-BR), que manda escrever a referência ao projeto, como fazem os samples.

#### Uma segunda versão falha o build

*Desde **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="EQuanticRequireOneVersion" src="src/eQuantic.UI.Sdk" -->

Uma referência que escreve uma versão de um pacote `eQuantic.UI` diferente da do próprio SDK (um
`Version`, um `VersionOverride` ou um `PackageVersion` central) falha com o
[EQ4010](Diagnostics-pt-BR), nomeando o pacote, a versão dele e a do SDK, antes de um restore coletar
os pacotes: pacotes de uma versão sob um SDK de outra compilariam e depois falhariam de formas que não
nomeiam nenhuma das duas. A mesma versão é aceita, pois é redundante. Um projeto que fixa as duas tira
a versão das referências e muda só o `global.json`.

## Cenários de desenvolvimento vs. de consumo

### Cenário do consumidor (pacotes NuGet)

```
MyApp.csproj: <Project Sdk="eQuantic.UI.Sdk">
global.json:  { "msbuild-sdks": { "eQuantic.UI.Sdk": "<version>" } }

dotnet restore
  ↓ Sdk.props: sem árvore de código ao lado → PackageReferences em $(_EqVersion)
  ↓ O NuGet instala os pacotes no cache
~/.nuget/packages/equantic.ui.server/<version>/
~/.nuget/packages/equantic.ui.components/<version>/
  ↓ O NuGet gera as propriedades $(Pkg*)
obj/MyApp.csproj.nuget.g.props
  ↓ O SDK resolve os artefatos
O Sdk.targets usa $(PkgeQuantic_UI_Server)/tools/runtime/runtime.js
  ↓ e executa as ferramentas que ele mesmo enviou
<pacote do Sdk>/tools/net10.0/eqc.dll, eqicon.dll
```

### Cenário de desenvolvimento (árvore de código)

Um build a partir da própria árvore do repositório (os samples, o site, um scaffold em teste) não
passa por pacote NENHUM. Os mesmos `Sdk.props` e `Sdk.targets` detectam a árvore ao lado deles e
trocam para referências de projeto; não há feed local, nem cache para limpar, nem passo de pack entre
uma edição e o efeito dela. `dotnet build samples/DefaultUIDashboard` é o ciclo inteiro.

Um sample importa os dois arquivos do SDK diretamente:

```xml
<!-- samples/DefaultUIDashboard/DefaultUIDashboard.csproj -->
<Project>
    <Import Project="../../src/eQuantic.UI.Sdk/Sdk/Sdk.props" />

    <PropertyGroup>
        <TargetFramework>net10.0</TargetFramework>
    </PropertyGroup>

    <!-- Pacotes de ícones são OPT-IN: referencie os conjuntos que usa. -->
    <ItemGroup>
        <ProjectReference Include="../../src/eQuantic.UI.Lucide/eQuantic.UI.Lucide.csproj" />
    </ItemGroup>

    <Import Project="../../src/eQuantic.UI.Sdk/Sdk/Sdk.targets" />
</Project>
```

O `Sdk.props` decide entre pacotes e projetos com UMA propriedade, e em modo dev também declara as
duas ferramentas de build como arestas do grafo de build:

```xml
<!-- Sdk/Sdk.props -->
<_EqSourceTree Condition="Exists('$(_DevRootDir)eQuantic.UI.Primitives/eQuantic.UI.Primitives.csproj')">true</_EqSourceTree>

<ItemGroup Condition="'$(_EqSourceTree)' == 'true'">
  <!-- As FERRAMENTAS DE BUILD que este projeto executa, como arestas do grafo: nada linka contra
       elas, só precisam EXISTIR antes dos nossos targets rodarem, que é exatamente o que uma
       aresta garante. -->
  <ProjectReference Include="$(_DevRootDir)eQuantic.Build\eQuantic.Build.csproj"
                    ReferenceOutputAssembly="false" Private="false" SkipGetTargetFrameworkProperties="true"
                    GlobalPropertiesToRemove="$(_EqToolGlobalsToRemove)" />
  <ProjectReference Include="$(_DevRootDir)eQuantic.UI.Native.Build\eQuantic.UI.Native.Build.csproj"
                    ReferenceOutputAssembly="false" Private="false" SkipGetTargetFrameworkProperties="true"
                    GlobalPropertiesToRemove="$(_EqToolGlobalsToRemove)" />
  <ProjectReference Include="$(_DevRootDir)eQuantic.UI.Primitives\eQuantic.UI.Primitives.csproj" />
  <ProjectReference Include="$(_DevRootDir)eQuantic.UI.Code\eQuantic.UI.Code.csproj" />
  <ProjectReference Include="$(_DevRootDir)eQuantic.UI.Sheet\eQuantic.UI.Sheet.csproj" />
  <ProjectReference Include="$(_DevRootDir)eQuantic.UI.Components\eQuantic.UI.Components.csproj" />
  <ProjectReference Include="$(_DevRootDir)eQuantic.UI.Charts\eQuantic.UI.Charts.csproj" />
  <ProjectReference Include="$(_DevRootDir)eQuantic.UI.Spreadsheets\eQuantic.UI.Spreadsheets.csproj" />
  <ProjectReference Include="$(_DevRootDir)eQuantic.UI.Web\eQuantic.UI.Web.csproj" />
  <ProjectReference Include="$(_DevRootDir)eQuantic.UI.Server\eQuantic.UI.Server.csproj" />
  <!-- mais o ÚNICO projeto eQuantic.UI.Runtime.{Os}{Arch}, e o eQuantic.UI.Generators como analisador -->
</ItemGroup>
```

Por que arestas e não uma tarefa `<MSBuild>` inline: um build inline roda uma SEGUNDA instância de
cada projeto de ferramenta sob as próprias propriedades globais, correndo contra o build da própria
solução para o mesmo `bin/`, e um target que executa a ferramenta atrás de `Exists(eqicon.dll)` lê
"não" num build frio e "sim" no segundo, então passa ou falha pelo acidente de onde os projetos estão
na `.sln`. Uma aresta é ordenada e serializada pelo próprio
MSBuild. `Private="false"` mantém o apphost e os json de um exe fora do `bin/` do app;
`GlobalPropertiesToRemove` impede que uma cabeça de dispositivo entregue a uma ferramenta `net10.0`
comum o seu framework ou identificador de runtime.

O `Sdk.targets` então lê o mesmo `_EqSourceTree`, definido uma vez no `Sdk.props`, para decidir onde
estão as duas ferramentas, e de onde vêm os artefatos quando nenhuma propriedade `$(Pkg*)` está
definida:

```xml
<!-- Sdk/Sdk.targets -->
<_SdkToolsDir>$(MSBuildThisFileDirectory)../tools/net10.0/</_SdkToolsDir>

<!-- Uma árvore de código executa o que as arestas dela acabaram de construir; um pacote executa o
     que enviou em tools/. Um EqcCliPath declarado pelo projeto vence os dois. -->
<EqcCliPath Condition="'$(EqcCliPath)' == '' AND '$(_EqSourceTree)' == 'true'">$(MSBuildThisFileDirectory)../../eQuantic.Build/bin/$(Configuration)/net10.0/eqc.dll</EqcCliPath>
<EqcCliPath Condition="'$(EqcCliPath)' == ''">$(_SdkToolsDir)eqc.dll</EqcCliPath>
<_EqIconToolDir Condition="'$(_EqSourceTree)' == 'true'">$(MSBuildThisFileDirectory)../../eQuantic.UI.Native.Build/bin/$(Configuration)/net10.0/</_EqIconToolDir>
<_EqIconToolDir Condition="'$(_EqIconToolDir)' == ''">$(_SdkToolsDir)</_EqIconToolDir>

<!-- Artefatos: primeiro o $(Pkg*) do pacote, senão a árvore ao lado do SDK -->
<_StandardComponentsDir Condition="'$(_StandardComponentsDir)' == '' And Exists('$(_DevComponentsDir)')">$(_DevComponentsDir)</_StandardComponentsDir>
<_RuntimeSourcePath Condition="'$(_RuntimeSourcePath)' == '' And Exists('$(MSBuildThisFileDirectory)../../eQuantic.UI.Server/wwwroot/runtime.js')">$(MSBuildThisFileDirectory)../../eQuantic.UI.Server/wwwroot/runtime.js</_RuntimeSourcePath>
<BunZipPath Condition="'$(BunZipPath)' == '' and Exists('$(MSBuildThisFileDirectory)../../$(BunRuntimePackageId)/tools/bun/$(_BunZipName)')">$(MSBuildThisFileDirectory)../../$(BunRuntimePackageId)/tools/bun/$(_BunZipName)</BunZipPath>
```

Uma ferramenta que mesmo assim esteja faltando falha pelo nome antes de qualquer coisa rodar:
`EQ4002` para o eqc, `EQ4001` para o eqicon: um grafo quebrado numa árvore de código, um pacote
quebrado vindo do NuGet, um caminho errado sob um `EqcCliPath` explícito. Nenhum dos três se resolve
construindo duas vezes. Veja [Diagnósticos](Diagnostics-pt-BR).

O diretório `artifacts/packages`, que o `nuget.config` do repositório ainda declara como fonte local,
NÃO faz parte deste fluxo: nada num build da árvore de código escreve nele ou lê dele. Para validar
uma mudança pelo caminho REAL do consumidor (pacotes, `global.json`, restore), use a receita do feed
local em [Fluxo de build](BuildFlow-pt-BR#consumir-um-sdk-não-lançado-a-partir-de-pacotes-locais).

**Benefícios:**

- Quem desenvolve o framework trabalha direto no código; uma edição aparece no próximo `dotnet build`
- Sem pack, sem restore, sem passo de cache entre uma edição e o sample que a mostra
- Os mesmos `Sdk.props` e `Sdk.targets` funcionam nos dois cenários: o caminho do consumidor nunca é outro código, só outra resposta a "existe uma árvore ao meu lado?"

## Boas práticas

### ✅ Faça

1. **Deixe cada pacote gerenciar os próprios artefatos**
   - O Server empacota o runtime.js que ele serve
   - O Components empacota os arquivos de código

2. **Referencie pelas propriedades do NuGet**
   - Use `$(PkgeQuantic_UI_*)` em vez de caminhos fixos

3. **Forneça alternativas de desenvolvimento**
   - Permita que o SDK encontre os artefatos na árvore de código ao desenvolver o framework

4. **Falhe pelo nome**
   - Uma ferramenta ou artefato faltando é um erro que diz qual pacote ou qual aresta falta, nunca um aviso e um build que segue sem JavaScript

### ❌ Não faça

1. **Não embarque artefatos de outros pacotes**
   - O SDK NÃO deve copiar o runtime.js do Server para dentro dele

2. **Não use caminhos relativos entre pacotes**
   - Ruim: `$(MSBuildThisFileDirectory)../../../Server/tools/runtime/`
   - Bom: `$(PkgeQuantic_UI_Server)/tools/runtime/`

3. **Não deixe uma ferramenta copiada à mão ao lado do SDK**
   - Uma cópia que um build anterior deixou ali está velha por construção; o SDK executa o que as arestas dele acabaram de construir, ou o que o pacote enviou

4. **Não crie dependências circulares**
   - Os pacotes devem ter um grafo de dependências claro

## Solução de problemas

### runtime.js não encontrado

```
Error: eQuantic.UI: the served runtime was not found. It ships inside the eQuantic.UI.Server package (version …) at tools/runtime/runtime.js; try 'dotnet restore --force'.
```

**Causa:** `$(PkgeQuantic_UI_Server)` está vazio, e não há ao lado do SDK uma árvore de código cujo
projeto Server tenha escrito o `wwwroot/runtime.js` (esse arquivo é a saída de build do Server)

**Correção:**

```bash
dotnet restore --force
# Confira que o pacote Server carrega o runtime
ls ~/.nuget/packages/equantic.ui.server/<version>/tools/runtime/
```

### Código do Components não encontrado

```
Error: eQuantic.UI: Standard components not found. Ensure the eQuantic.UI.Components package (version …) is installed.
```

**Causa:** `$(PkgeQuantic_UI_Components)` está vazio e não há árvore de código ao lado do SDK

**Correção:**

```bash
dotnet restore --force
# Verifique se o pacote Components tem os arquivos de código
ls ~/.nuget/packages/equantic.ui.components/<version>/tools/source/
```

### EQ4002 / EQ4001: uma ferramenta de build está faltando

```
error EQ4002: The eQuantic compiler (eqc) is missing at '…/tools/net10.0/eqc.dll'. …
```

**Causa:** numa árvore de código, o projeto da ferramenta não foi construído antes deste (um grafo de
build quebrado, leia os erros ACIMA deste); a partir de um pacote, o pacote saiu sem `tools/net10.0/`;
com um `EqcCliPath` explícito, o caminho aponta para um arquivo que não está lá

**Correção:** nenhum dos três se resolve construindo duas vezes. Corrija o grafo, limpe os pacotes do
eQuantic do cache e restaure de novo, ou corrija o caminho. Veja [Diagnósticos](Diagnostics-pt-BR)

### Usando a versão errada

**Sintoma:** o build usa um runtime.js velho apesar de um pacote Server novo

**Causa:** o cache do NuGet não foi limpo

**Correção:**

```bash
# Limpe o pacote específico do cache
rm -rf ~/.nuget/packages/equantic.ui.server/<version>

# Force a restauração
dotnet restore --force --no-cache
```

A partir do checkout do framework, `dotnet msbuild -t:EqClearCache` remove todo pacote
`equantic.*` do cache de uma vez.

## Documentação relacionada

- [Fluxo de build](BuildFlow-pt-BR) - o pipeline de build completo, e a receita do feed local
- [Runtime](Runtime-pt-BR) - a arquitetura e a distribuição do runtime
- [Compilador](Compiler-pt-BR) - como o compilador de C# para JS funciona
- [Diagnósticos](Diagnostics-pt-BR) - todo EQxxxx que o SDK e o compilador reportam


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
