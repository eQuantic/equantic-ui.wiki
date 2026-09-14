# Fluxo de build do eQuantic.UI

> 🌐 Esta página em: **[English](BuildFlow)** · Português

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
  ┌──────────────────────────────────┐    ┌──────────────────────────────────┐
  │  dotnet build                    │    │  dotnet build                    │
  │  (eQuantic.UI.Runtime)           │    │  (eQuantic.UI.Server)            │
  │                                  │    │                                  │
  │  Target ResolveBunForRuntime:    │    │  Target ResolveBunForServer:     │
  │  └─ o bun embarcado do projeto   │    │  └─ o mesmo bun embarcado        │
  │     Runtime.{Os}{Arch}           │    │                                  │
  │     (extraído do .zip, +x)       │    │  Target BundleRuntime:           │
  │                                  │    │  └─ "$(_BunPath)" build boot.ts  │
  │  Target GenerateRuntimeBundle:   │    │     --outfile wwwroot/runtime.js │
  │  └─ "$(_BunPath)" build boot.ts  │    └──────────────────────────────────┘
  │     --outfile dist/index.js      │                   │
  │     (incremental: só quando uma  │                   ▼
  │      fonte é mais nova)          │      wwwroot/runtime.js
  └──────────────────────────────────┘      (embarcado no Server.dll, servido em
         │                                   /_equantic/runtime.js)
         ▼
  dist/index.js  ──── também a alternativa que o SDK copia num build da árvore
         │
         ▼
  ┌──────────────────────────────────┐
  │  dotnet pack                     │
  │  (todo projeto empacotável)      │
  │                                  │
  │  Runtime: CollectRuntimeBundle   │
  │  └─ dist/index.js →              │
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
  │  ├─ eQuantic.UI.Components       │
  │  ├─ eQuantic.UI.Web              │
  │  ├─ eQuantic.UI.Server           │
  │  ├─ eQuantic.UI.Runtime          │
  │  │  └─ (metapacote)              │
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
  ┌──────────────────────────────────┐
  │  dotnet build                    │
  │                                  │
  │  O Sdk.targets executa:          │
  │                                  │
  │  1. ResolveBunZipPath            │
  │     └─ $(PkgeQuantic_UI_Runtime_ │
  │        OsxArm64)/tools/bun/*.zip │
  │                                  │
  │  2. EnsureBunExtracted           │
  │     ├─ Descompacta se preciso    │
  │     └─ chmod +x (Unix)           │
  │                                  │
  │  3. ResolveBunPath               │
  │     └─ Define $(BunPath)         │
  │                                  │
  │  4. InstallBunPackages           │
  │     ├─ <BunPackage> → bun add   │
  │     └─ Symlink node_modules      │
  │                                  │
  │  5. EQuanticRequireCompiler      │
  │     └─ eqc faltando → EQ4002    │
  │                                  │
  │  6. EQuanticVectors              │  (quando Assets/ existe)
  │     └─ eqicon: *.svg → C#        │
  │                                  │
  │  7. CompileEQuanticUI            │
  │     └─ dotnet eqc.dll ... --refs │
  │        --bun "$(BunPath)"        │
  │                                  │
  │  8. CopyEQuanticRuntime          │  ◄── entrega do runtime.js
  │     └─ runtime.js + equantic.css │
  │        do pacote Runtime         │
  │        para wwwroot/_equantic/   │
  │                                  │
  │  9. EQuanticWebAppIcon           │  (quando há um AppIcon declarado)
  │     └─ eqicon → wwwroot/icons    │
  └──────────────────────────────────┘
         │
         ▼
  wwwroot/_equantic/
  ├─ runtime.js (do pacote Runtime)
  ├─ equantic.css
  └─ *.js (componentes compilados)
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
| **Runtime** (build do pacote)   | `eQuantic.UI.Runtime.{Os}{Arch}/tools/bun/` (árvore de código)       |
| **Server** (build do pacote)    | `eQuantic.UI.Runtime.{Os}{Arch}/tools/bun/` (árvore de código)       |
| **SDK** (consumidor)            | `$(PkgeQuantic_UI_Runtime_{Os}{Arch})/tools/bun/` (cache do NuGet)   |
| **SDK** (árvore de código)      | `eQuantic.UI.Runtime.{Os}{Arch}/tools/bun/` ao lado dos arquivos do SDK |

## Requisitos do consumidor

O consumidor só precisa de:

- .NET SDK 10.0
- `dotnet restore` + `dotnet build`

**Nenhuma instalação de Node.js, npm ou Bun global é necessária.**

## Desenvolver o framework: sem pacote nenhum

Um build a partir da própria árvore do repositório — os samples, um scaffold em teste — nunca
passa por um pacote. (O site JÁ NÃO é um destes: o `equantic-web` consome pacotes publicados via
`global.json`, como qualquer outro consumidor. A secção depois da próxima é como um repo fora desta
árvore consegue o loop sem pacote mesmo assim.) O `Sdk.props` vê a árvore de código ao lado dele e troca cada `PackageReference`
por um `ProjectReference`; o `Sdk.targets` executa o `eqc` e o `eqicon` que o grafo acabou de
construir, e copia o `runtime.js` de `src/eQuantic.UI.Runtime/dist/index.js`. Não há feed local para
encher, nem cache para limpar, nem passo de pack entre uma edição e o sample que a mostra:

```bash
dotnet build samples/DefaultUIDashboard
```

O mecanismo — `IsEQuanticDevMode`, as arestas das ferramentas, `_EqSourceTree` — está descrito em
[Arquitetura de pacotes](PackageArchitecture-pt-BR#cenário-de-desenvolvimento-árvore-de-código). A
seção abaixo é para a OUTRA pergunta: a mudança sobrevive ao caminho real do consumidor?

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
<!-- EQuanticDev.props — a definição única, lida pelo head E pelo Directory.Build.props -->
<Project>
    <PropertyGroup>
        <_EqDevPropsImported>true</_EqDevPropsImported>
    </PropertyGroup>
    <PropertyGroup Condition="'$(EQuanticUIDevRoot)' == ''">
        <_EqDevCandidate>$(MSBuildThisFileDirectory)../equantic-ui</_EqDevCandidate>
        <EQuanticUIDevRoot Condition="Exists('$(_EqDevCandidate)/src/eQuantic.UI.Primitives/eQuantic.UI.Primitives.csproj')">$(_EqDevCandidate)</EQuanticUIDevRoot>
    </PropertyGroup>
</Project>
```

```xml
<!-- Directory.Build.props -->
<Project>
    <Import Project="$(MSBuildThisFileDirectory)EQuanticDev.props" Condition="'$(_EqDevPropsImported)' != 'true'" />
    ...
</Project>
```

```xml
<!-- O HEAD: um <Project> pelado, porque o atributo Sdk não aceita Condition -->
<Project>
    <Import Project="$(MSBuildThisFileDirectory)../../EQuanticDev.props" />

    <Import Project="$(EQuanticUIDevRoot)/src/eQuantic.UI.Sdk.Native/Sdk/Sdk.props" Condition="'$(EQuanticUIDevRoot)' != ''" />
    <Import Project="Sdk.props" Sdk="eQuantic.UI.Sdk.Native"                        Condition="'$(EQuanticUIDevRoot)' == ''" />

    <PropertyGroup>
        <OutputType>Exe</OutputType>
    </PropertyGroup>

    <Import Project="$(EQuanticUIDevRoot)/src/eQuantic.UI.Sdk.Native/Sdk/Sdk.targets" Condition="'$(EQuanticUIDevRoot)' != ''" />
    <Import Project="Sdk.targets" Sdk="eQuantic.UI.Sdk.Native"                        Condition="'$(EQuanticUIDevRoot)' == ''" />
</Project>
```

```xml
<!-- Toda BIBLIOTECA que referencia eQuantic.UI bifurca do mesmo jeito -->
<Project Sdk="Microsoft.NET.Sdk">
    <ItemGroup Condition="'$(EQuanticUIDevRoot)' == ''">
        <PackageReference Include="eQuantic.UI.Primitives" Version="$(EQuanticUIVersion)" />
    </ItemGroup>
    <ItemGroup Condition="'$(EQuanticUIDevRoot)' != ''">
        <ProjectReference Include="$(EQuanticUIDevRoot)/src/eQuantic.UI.Primitives/eQuantic.UI.Primitives.csproj" />
    </ItemGroup>
</Project>
```

Confira que pegou, em vez de assumir — a falha é silenciosa:

```bash
dotnet msbuild src/App/App.csproj -getProperty:IsEQuanticDevMode          # true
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

*Since **0.2.0-preview.45***  <!-- eq:since 0.2.0-preview.45 symbol="GetDirectories('$(_NuGetCache)', 'equantic.*')" src="Directory.Build.targets" -->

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
versão que já tem. O `ClearEQuanticCache` vive no `Directory.Build.targets` do framework, então corra
a partir desse checkout (ele alcança todo projeto pela solução); ele remove todo pacote `equantic.*`
do cache do NuGet reativamente (uma lista mantida à mão já deixou passar todos os pacotes nativos):

```bash
dotnet msbuild -t:ClearEQuanticCache
```

```bash
dotnet restore --force
```

Prova headless para um app nativo, sem janela: `--Photon:ScreenshotPath out.png`.

## Arquivos-chave

| Arquivo               | Responsabilidade                                                 |
| --------------------- | ---------------------------------------------------------------- |
| `Sdk/Sdk.props`       | Adiciona os pacotes do framework — ou, ao lado de uma árvore de código, os PROJETOS do framework e as duas arestas das ferramentas (`IsEQuanticDevMode`) |
| `Sdk/Sdk.targets`     | Encontra as ferramentas (`_EqSourceTree`: o build da árvore ou o `tools/` do pacote), resolve o Bun, instala os itens `<BunPackage>`, compila os componentes, copia o runtime.js, escreve os vetores e o ícone do app; falha pelo nome quando uma ferramenta falta (EQ4001, EQ4002) |
| `Runtime.csproj`      | Empacota `boot.ts` → `dist/index.js` com o bun embarcado e o publica como `tools/runtime/runtime.js` |
| `Server.csproj`       | Empacota o mesmo `boot.ts` → `wwwroot/runtime.js`, embarcado e servido em `/_equantic/runtime.js` |
| `Runtime.{Os}{Arch}.csproj` | Empacota o executável compactado do Bun para um sistema e arquitetura |
| `Sdk.csproj`          | Empacota `Sdk/`, e recolhe `eqc` e `eqicon` em `tools/net10.0/` a partir dos projetos de ferramenta que referencia como arestas |

## Targets do MSBuild (ordem de execução)

### No SDK (consumidor)

1. **ResolveBunZipPath** - encontra o .zip do Bun no cache do NuGet (ou ao lado do SDK numa árvore de código)
2. **EnsureBunExtracted** - extrai o executável se preciso
3. **ResolveBunPath** - define `$(BunPath)` para uso posterior
4. **InstallBunPackages** - instala os itens `<BunPackage>` via `bun add` (veja [BunPackage](BunPackage-pt-BR))
5. **EQuanticRequireCompiler** - falha com `EQ4002` quando o `eqc.dll` não está onde o `EqcCliPath` diz
6. **EQuanticRequireIconTool** / **EQuanticVectors** - quando `Assets/` existe: falha com `EQ4001` se o `eqicon.dll` falta, senão escreve `Assets/**/*.svg` como `Vectors.g.cs`
7. **CompileEQuanticUI** - transpila C# → TypeScript → JavaScript
8. **CopyEQuanticRuntime** - copia o runtime.js e o equantic.css do pacote Runtime para wwwroot/\_equantic/
9. **EQuanticWebAppIcon** - quando há um ícone de app declarado: escreve os tamanhos do ícone e o manifesto web

### No Runtime (build do pacote)

1. **ResolveBunForRuntime** - encontra o Bun embarcado na árvore de código
2. **GenerateRuntimeBundle** - empacota boot.ts → dist/index.js (incremental)
3. **CollectRuntimeBundle** - na hora do pack, coloca dist/index.js e equantic.css em tools/runtime/

### No Server (build do pacote)

1. **ResolveBunForServer** - encontra o Bun embarcado na árvore de código
2. **BundleRuntime** - compila boot.ts → wwwroot/runtime.js

## Arquitetura de pacotes e autocontenção

O eQuantic.UI segue uma **arquitetura de pacotes autocontidos**, em que cada pacote gerencia os próprios artefatos. O SDK age como orquestrador, referenciando os outros pacotes pelas propriedades `$(Pkg*)` do NuGet.

### Princípios da arquitetura

**Antes (problemático):**

```
Pacote SDK ❌
├─ runtime.js embarcado (copiado do Runtime)
└─ arquivos *.cs embarcados (copiados do Components)
```

Problemas: acoplamento forte, conflitos de versão, duplicação de artefatos

**Depois (correto):**

```
Pacote Runtime ✅
└─ tools/runtime/runtime.js (autocontido)

Pacote Components ✅
└─ tools/source/*.cs (autocontido)

Pacote SDK ✅
└─ Referencia os outros pacotes via $(PkgeQuantic_UI_*)
```

Benefícios: desacoplamento, versionamento correto, sem duplicação

### Entrega do runtime.js

**1. Empacotamento (desenvolvimento)**

Durante o `dotnet pack` do **eQuantic.UI.Runtime**, o bundle é gerado por um target e recolhido na
hora do pack — um `<Content Condition="Exists(…)">` estático seria avaliado antes de qualquer target
rodar e deixaria passar um bundle recém-gerado:

```xml
<!-- eQuantic.UI.Runtime.csproj -->
<Target Name="GenerateRuntimeBundle" BeforeTargets="Build"
        Inputs="@(_RuntimeSources);$(_BootEntry);$(MSBuildProjectFullPath)" Outputs="$(_RuntimeDist)">
  <Exec Command="&quot;$(_BunPath)&quot; build &quot;$(_BootEntry)&quot; --outfile &quot;$(_RuntimeDist)&quot; --minify-syntax --minify-whitespace" />
</Target>

<Target Name="CollectRuntimeBundle" DependsOnTargets="GenerateRuntimeBundle">
  <ItemGroup>
    <TfmSpecificPackageFile Include="$(_RuntimeDist)" PackagePath="tools/runtime/runtime.js" />
    <TfmSpecificPackageFile Include="assets/equantic.css" PackagePath="tools/runtime/equantic.css" />
  </ItemGroup>
  <Error Condition="!Exists('$(_RuntimeDist)')"
         Text="eQuantic.UI.Runtime: dist/index.js was not produced — the package would ship without runtime.js." />
</Target>
```

O pacote Runtime embarca o próprio artefato JavaScript compilado.

**2. Entrega (build do consumidor)**

Durante o `dotnet build`, o target **CopyEQuanticRuntime** do SDK executa:

```xml
<!-- Sdk/Sdk.targets -->
<Target Name="CopyEQuanticRuntime" AfterTargets="CompileEQuanticUI"
        Condition="'$(EnableEQuanticUICompilation)' == 'true'">
  <PropertyGroup>
    <!-- Resolve a partir do pacote Runtime pela propriedade do NuGet -->
    <_RuntimeSourcePath Condition="'$(PkgeQuantic_UI_Runtime)' != ''">$(PkgeQuantic_UI_Runtime)/tools/runtime/runtime.js</_RuntimeSourcePath>
    <_CssSourcePath Condition="'$(PkgeQuantic_UI_Runtime)' != ''">$(PkgeQuantic_UI_Runtime)/tools/runtime/equantic.css</_CssSourcePath>

    <!-- Alternativa pela árvore de código (só em desenvolvimento) -->
    <_RuntimeSourcePath
        Condition="'$(_RuntimeSourcePath)' == '' And Exists('$(MSBuildThisFileDirectory)../../eQuantic.UI.Runtime/dist/index.js')">
        $(MSBuildThisFileDirectory)../../eQuantic.UI.Runtime/dist/index.js</_RuntimeSourcePath>

    <_RuntimeDestPath>$(MSBuildProjectDirectory)/$(EQuanticOutputPath)runtime.js</_RuntimeDestPath>
  </PropertyGroup>

  <Error Text="eQuantic.UI: Runtime not found. Ensure the eQuantic.UI.Runtime package (version $(Version)) is installed. Try running 'dotnet restore --force'."
         Condition="'$(_RuntimeSourcePath)' == '' Or !Exists('$(_RuntimeSourcePath)')" />

  <Copy SourceFiles="$(_RuntimeSourcePath)" DestinationFiles="$(_RuntimeDestPath)" />
</Target>
```

### Entrega das fontes do Components

**1. Empacotamento (desenvolvimento)**

Durante o `dotnet pack` do **eQuantic.UI.Components**:

```xml
<!-- eQuantic.UI.Components.csproj -->
<ItemGroup>
  <Content Include="**\*.cs" Exclude="obj\**;bin\**" PackagePath="tools\source\" />
  <Content Include="SdkResources*.resx" PackagePath="tools\source\" />
</ItemGroup>
```

O pacote Components embarca os próprios arquivos de código C# para a resolução de tipos do compilador.

**2. Compilação (build do consumidor)**

Durante o `dotnet build`, o target **CompileEQuanticUI** do SDK executa:

```xml
<!-- Sdk/Sdk.targets -->
<Target Name="CompileEQuanticUI" BeforeTargets="Build"
        DependsOnTargets="ResolveReferences;FindReferenceAssembliesForReferences;GenerateGlobalUsings">
  <PropertyGroup>
    <!-- Resolve a partir do pacote Components pela propriedade do NuGet -->
    <_StandardComponentsDir Condition="'$(PkgeQuantic_UI_Components)' != ''">$(PkgeQuantic_UI_Components)/tools/source</_StandardComponentsDir>

    <!-- Alternativa pela árvore de código (só em desenvolvimento) -->
    <_DevComponentsDir>$(MSBuildThisFileDirectory)../../eQuantic.UI.Components</_DevComponentsDir>
    <_StandardComponentsDir
        Condition="'$(_StandardComponentsDir)' == '' And Exists('$(_DevComponentsDir)')">$(_DevComponentsDir)</_StandardComponentsDir>

    <_EqcSourceDirs>$(MSBuildProjectDirectory);$(_StandardComponentsDir)</_EqcSourceDirs>
  </PropertyGroup>

  <Error Text="eQuantic.UI: Standard components not found. Ensure the eQuantic.UI.Components package (version $(EQuanticUIVersion)) is installed."
         Condition="'$(_StandardComponentsDir)' == '' Or !Exists('$(_StandardComponentsDir)')" />

  <!-- --refs: os mesmos assemblies contra os quais o csc compila, para o modelo semântico do eqc bater com o build real -->
  <Exec Command="dotnet $(EqcCliPath) &quot;$(_EqcSourceDirs)&quot; $(MSBuildProjectDirectory)/$(EQuanticOutputPath) --refs &quot;$(_EqcRefsFile)&quot; ..." />
</Target>
```

### Principais benefícios da arquitetura

- **Desacoplamento**: o SDK não embarca artefatos de outros pacotes
- **Versionamento correto**: o SDK lê os artefatos da versão que o NuGet resolveu — nunca carrega uma cópia que possa discordar do pacote instalado
- **Sem duplicação**: cada artefato existe só no pacote de origem dele
- **Flexibilidade**: os pacotes evoluem independentemente, sem acoplamento forte
- **Interface clara**: o SDK referencia os pacotes por propriedades bem definidas do NuGet (`$(Pkg*)`)
- **Alternativa em desenvolvimento**: os caminhos da árvore de código funcionam para o desenvolvimento do framework

### Estratégia de bundle único do runtime

O runtime é UM arquivo, seja qual for a ferramenta que o empacota. O target do csproj entrega ao bun um
único `--outfile`; o script `build` (tsc + Vite, que o CI roda pelo bun embutido no job `build-runtime`) usa
o **`inlineDynamicImports: true`** do Vite pela mesma razão:

```typescript
// eQuantic.UI.Runtime/vite.config.ts
export default defineConfig({
  build: {
    rollupOptions: {
      output: {
        inlineDynamicImports: true, // ← Cria um bundle único
      },
    },
  },
});
```

**Por que um bundle único?**

- **Entrega simplificada**: só um arquivo para copiar (runtime.js)
- **Sem gestão de chunks**: evita problemas com chunks separados de logger-_.js, error-overlay-_.js
- **Distribuição confiável**: garante que todos os recursos do runtime (logger, overlay de erro) estejam incluídos
- **Tamanho**: medido pelo build do site a cada release, não citado aqui

Sem isso, o Vite criaria chunks separados para os imports dinâmicos, e o SDK precisaria copiar vários arquivos com nomes baseados em hash.
