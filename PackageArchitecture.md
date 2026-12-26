# Package Architecture

> 🌐 This page in: **English** · [Português](PackageArchitecture-pt-BR) · [Español](PackageArchitecture-es) · [Français](PackageArchitecture-fr) · [Deutsch](PackageArchitecture-de)

This document explains eQuantic.UI's package architecture and the principles behind its self-contained design.

## Core Principle: Self-Contained Packages

Each eQuantic.UI package is **self-contained** and manages its own artifacts. The SDK acts as an orchestrator that references other packages via NuGet's auto-generated properties.

### The Design Rationale

**Anti-pattern the design rejects, the SDK embedding other packages' artifacts:**

```
eQuantic.UI.Sdk.nupkg ❌
├─ tools/runtime/runtime.js (copied from Server)
└─ tools/StandardComponents/*.cs (copied from Components)
```

**Why that shape fails:**

- **Tight Coupling**: SDK has direct knowledge of Server and Components internals
- **Version Conflicts**: the consumer restores one Server version and the SDK carries a copy from another
- **Artifact Duplication**: Same files exist in multiple packages
- **Inflexible**: Can't update Server or Components without republishing SDK

### The Architecture: Self-Contained Packages

```
eQuantic.UI.Server.nupkg ✅
├─ lib/net10.0/eQuantic.UI.Server.dll (embeds the runtime it serves at /_equantic/runtime/<set hash>/runtime.js)
└─ tools/runtime/runtime.js (the same bytes, for the SDK to copy)

eQuantic.UI.Components.nupkg ✅
└─ tools/strings/*.resx (the strings the components speak)

eQuantic.UI.Sdk.nupkg ✅
├─ Sdk/Sdk.props   (auto-includes Primitives, Code, Sheet, Components, Charts, Spreadsheets, Web, Server,
│                   the platform bun package and the Generators analyzer)
├─ Sdk/Sdk.targets (resolves the other packages' artifacts via $(Pkg*) properties)
├─ tools/net10.0/  (eqc and eqicon, the two build tools the SDK runs)
└─ tools/netstandard2.0/  (the tasks that start them, and every other program, with no shell)
```

**Benefits:**

- ✅ **Decoupling**: Each package owns and manages its artifacts
- ✅ **Correct Versioning**: Consumer's installed version is always used
- ✅ **No Duplication**: Single source of truth per artifact
- ✅ **Independent Evolution**: Packages can be updated separately
- ✅ **Clear Interface**: SDK uses well-defined NuGet properties

## Package Responsibilities

There is no `eQuantic.UI.Core` package: each part lives in the assembly that owns it. The DOM
surface is in **Web**, the contract attributes in **Primitives**, metadata and assets in **Server**,
image optimization state in **Images**, and `[Page]` and `[ServerAction]` come with the namespace a
page already imports for the vocabulary.

### eQuantic.UI.Primitives

**Purpose**: The abstract vocabulary and the contracts

**Contains:**

- The visual vocabulary a component is written against: nodes, layout, typed styles, tokens, theme
- The component bases, `StatelessComponent` and `StatefulComponent`
- The contract attributes: `[Page]`, `[ServerAction]`, `[ServerOnly]`, `[Authorize]`, `[AllowAnonymous]`, `[FormModel]`, `[UiFactory]`

**Packages:** Only compiled DLL (no additional artifacts). Zero dependencies.

### eQuantic.UI.Web

**Purpose**: The web realizer, and the DOM escape hatch

**Contains:**

- The realizer that lowers the shared components to DOM and atomic CSS
- The escape hatch: `HtmlElement`, `HtmlNode`, `HtmlStyle`, `DynamicElement`, `IComponent`, `RenderContext`, `ClassBuilder`

**Packages:** Only compiled DLL (no additional artifacts)

### eQuantic.UI.Components

**Purpose**: The write-once component library (Button, Input, Card, etc.), authored against Primitives and realized per target

**Contains:**

- Compiled DLL for runtime usage
- **The library's own strings** (`tools/strings/SdkResources*.resx`), the text its components show and announce, in every culture the SDK ships

**Packaging:**

```xml
<!-- eQuantic.UI.Components.csproj -->
<ItemGroup>
  <Content Include="SdkResources*.resx" PackagePath="tools\strings\" />
</ItemGroup>
```

**Why strings, and no source?**

An app's build writes the culture catalogs the browser reads, and the library's text goes into them whole: what reads it
is in the runtime's set, which another build made, so no page of the app says which of it a page needs. The rest of
the library reaches a build without its source. The compiler (`eqc.dll`) reads the definitions of the components from
the assembly the app references, as csc does, and the library's JavaScript is NOT compiled per app: the transpiled
modules ship as modules of the runtime's set, beside the core `runtime.js`, and eqc routes `using eQuantic.UI.Components`
imports to the entry of the set that holds each one.

**SDK Usage:**

```xml
<!-- Sdk/Sdk.targets, target EqCompile -->
<_EqcLibraryStringsDir Condition="'$(PkgeQuantic_UI_Components)' != ''">$(PkgeQuantic_UI_Components)/tools/strings</_EqcLibraryStringsDir>

<!-- Handed to the compiler in a response file, one argument a line, with the exact assemblies
     csc compiles against (refs). eqc is started with RunProgram, the compiler and that file as a
     list of arguments, so no shell reads a path or a name on the way -->
<RunProgram Program="dotnet" Arguments="@(_EqcStartArgument)" />
```

### eQuantic.UI.Runtime

**Purpose**: The browser runtime's TypeScript (Virtual DOM, reconciler, state management) and its proof

**Packages:** Nothing. The project is not packed (`IsPackable=false`): the bundle an app runs is
written by `eQuantic.UI.Server` from `boot.ts`, which imports this TypeScript, and that package
carries it (below). What the project runs is the runtime's proof, through the embedded bun:
`dotnet build src/eQuantic.UI.Runtime -t:TestRuntime` installs the dependencies from `bun.lock` as
pinned, type-checks with `tsc` and runs vitest once.

### eQuantic.UI.Runtime.{Os}{Arch}

**Purpose**: The embedded Bun, one package per OS and architecture: `Osx64`, `OsxArm64`, `Win64`, `WinArm64`, `Linux64`, `LinuxArm64`

**Contains:**

- The Bun executable, zipped (`tools/bun/bun-darwin.zip`, `bun-linux.zip` or `bun.exe.zip`); the SDK unpacks it into the user's cache, never into the package's folder, so the package cache may be read-only
- Nothing else. The packages declare no dependencies

**Why Separate Packages?**

- `Sdk.props` references exactly ONE of them, chosen by `[MSBuild]::IsOSPlatform` and the machine's `OSArchitecture`, so a consumer downloads one binary, never six
- Clean separation of runtime logic vs. build tools
- The version and the SHA-256 of every zip are pinned in `bun-toolchain.json` and checked by the tests. See [Build Flow](BuildFlow)

### eQuantic.UI.Server

**Purpose**: ASP.NET Core integration

**Contains:**

- Server-side rendering (SSR)
- Server Actions RPC system
- Middleware and routing
- Metadata (`SeoBuilder`, `MetaTags`, `IHandleMetadata`) and assets (`IRequireAssets`, `AssetBuilder`)
- Embedded runtime.js served at `/_equantic/runtime/<set hash>/runtime.js`
- `tools/runtime/runtime.js`: the same bytes as a file, for the SDK to copy beside an app's modules

**Note:** the Server is the runtime's one writer. Its `BundleRuntime` target bundles `boot.ts` into
`wwwroot/runtime.js` before every build; the compiler embeds that file as an **EmbeddedResource**,
which is what `/_equantic/runtime/<set hash>/runtime.js` answers, and the pack target `CollectServedRuntime` puts the
same file at `tools/runtime/runtime.js`. The consumer's build-time copy is that file, byte for byte.

### eQuantic.UI.Generators

**Purpose**: The source generator that writes the declarative factory surface for the APP's own components

**Contains:**

- The generators and their analyzers only: the factories, the forms, the values a page hydrates, the content policy the build reads, and the checks `EQ3106` to `EQ3108`. `Sdk.props` delivers them as an analyzer (`PrivateAssets="all"`), so they are a build-time dependency and nothing of them ships with the app
- A Photon app gets the factories, the forms and the same checks from `eQuantic.UI.Native.Generators`, compiled from the same files, so neither SDK brings a second assembly
- Leave the factories out with `<EqGenerateFactorySurface>false</EqGenerateFactorySurface>`. See [Declarative Surface](DeclarativeSurface)

### eQuantic.UI.Sdk

**Purpose**: MSBuild SDK orchestrator

**Contains:**

- `Sdk.props` - Auto-includes Primitives, Code, Sheet, Components, Charts, Spreadsheets, Web, Server, the platform bun package and the Generators analyzer
- `Sdk.targets` - MSBuild targets for compilation, the runtime.js copy, the vector catalog and the web app icon
- `tools/net10.0/eqc.dll` - The compiler executable (project `eQuantic.Build`)
- `tools/net10.0/eqicon.dll` - The icon tool (project `eQuantic.UI.Native.Build`): `Assets/**/*.svg` → `Vectors.g.cs`, and the app icon → `wwwroot/_equantic/icons`
- `tools/netstandard2.0/eQuantic.UI.Sdk.Tasks.dll` - The MSBuild tasks the SDK starts every program with (project `eQuantic.UI.Sdk.Tasks`): `RunProgram`, a program and a list of arguments with no shell, and `LinkDirectory`, the `node_modules` link a `BunPackage` needs. netstandard2.0 is what every MSBuild loads, the .NET SDK's and Visual Studio's (*Since 0.2.0-preview.62*)

The two tools and the tasks reach `tools/` as **edges of the SDK project's own build graph**: `ProjectReference`
items with `ReferenceOutputAssembly="false"` and `PrivateAssets="All"`, whose output the pack
target `CollectBuildOutput` collects. Nothing links against them and the package gains no dependency.

**Does NOT Contain:**

- ❌ Runtime artifacts (references the Server package)
- ❌ The components' strings (references the Components package)

**Responsibilities:**

1. **Package Management**: Auto-includes required packages via `Sdk.props`
2. **Build Orchestration**: Coordinates compilation, bundling and asset generation
3. **Artifact Resolution**: Resolves runtime.js and component sources from their packages
4. **Tooling**: Provides the compiler (`eqc.dll`) and the icon tool (`eqicon.dll`)

### eQuantic.UI.Sdk.Native

**Purpose**: The same SDK for devices (macOS, iOS, Android). See [Photon](Photon)

It answers the two questions above the same way: the sibling packages resolve at the SDK's own
version, and the tool it runs (`eqicon`, for the app icon, the bundle, the capability manifest and
the vector and font catalogs) is either what the source tree just built or what the package shipped
under `tools/net10.0/`.

### A source library: a package of write-once C#

*Since **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="class FormulaCalculator" src="src/eQuantic.UI.Sheet.Formulas" -->

**Purpose**: an opt-in package whose C# is compiled WITH each app, so an app that does not reference it pays nothing
for it. [`eQuantic.UI.Sheet.Formulas`](Formulas) is the first; any package author can write another.

**Contains:**

- The package's `.cs` files under `tools/source`
- An empty-looking `EqSourceLibrary.marker` at the root of `tools/source`. It is the package's own statement that its
  C# crosses to the browser, and the pack writes into it what the package's compiler compiled: the project's
  `DefineConstants` and its Compile items, one path a line, and the files its build generated. A file linked from
  outside the project is packed under `linked/`
- The assembly under `lib/`, an ordinary .NET reference for Photon and for the server

A project declares itself by holding an `EqSourceLibrary.marker` of its own beside its project file, and `dotnet pack`
does the rest; no MSBuild property is added.

**How the SDK hands it to eqc:** `Sdk.targets` finds the marker beside a referenced assembly as it finds an icon
pack's (`<package>/lib/<tfm>/X.dll` to `<package>/tools/source`) and puts the package in the list of referenced
projects it gives eqc, with the sources the marker names. eqc then compiles it as it compiles a project the app
references: only what the pages reach becomes a module of the app's bundle, each with the package's own C# scope and
constants, and a reached type that cannot cross is reported where it is declared. Beside a source tree, a
`ProjectReference` to a project of the SDK whose directory holds the marker is kept in that list, where every other
project of the SDK is the runtime's. eqc refuses a marker that names a file outside the package.

**What decides "the runtime provides it":** the type's own assembly, before its namespace. `eQuantic.UI.Sheet.Formulas`
starts like the engine's `eQuantic.UI.Sheet`, and a namespace alone would have imported its types from a
`runtime.js` that does not hold them.

**Does NOT change:** the served `runtime.js`, byte for byte, with the package and without it; and an app that does
not reference the package has none of its modules.

#### A design language's package

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="eQuantic.UI.Material.MaterialColorRoles" src="src/eQuantic.UI.Material" -->

[`eQuantic.UI.Material`](DesignSystem#a-themes-own-records) carries its sources the same way, with an `EqSourceLibrary.marker` beside its project file, so a page that reads its records (`context.Theme.Value<MaterialColorRoles>()`) or builds its theme (`MaterialTheme.FromSeed(seed)`) gets the twin of exactly what it reaches. A read of a record of a package that carries no sources is a build error that names the package (EQ2020). **Not yet for a package written outside this repository:** the step that writes the marker and packs the sources is this repository's own, so `dotnet pack` does not do it for another author's package until the pack step ships to every project that references the vocabulary (#2551).

### eQuantic.UI.Lucide / Heroicons / ...

**Purpose**: Icon catalogs

**Contains:**

- A generated `IconGlyph` per icon, as a property so the trimmer can drop the ones nobody names: write-once data, used on web and native alike
- An `EqIconPack.marker` at the source root. The SDK discovers a referenced pack by that marker and hands its sources to eqc as reference sources, so a glyph is inlined at the use site and no per-pack JavaScript module is shipped
- No registration call: referencing the package is the whole setup. See [Icons](Icons)

### eQuantic.UI.Charts.ChartJs / ApexCharts

**Purpose**: Specialized chart components

**Contains:**

- Chart wrappers
- Asset declarations via `IRequireAssets`
- **Fluent API**: Registers itself via `UseChartJs()` / `UseApexCharts()` extensions on `UIOptions`.

### eQuantic.UI.Design

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class DesignEngine" src="src/eQuantic.UI.Design" -->

**Purpose**: The design engine, for an editor or a server. Never an app's dependency: neither SDK references it.

**Contains:**

- The session that compiles the buffer being edited against the real project, and the operations of the design protocol, composed with `services.AddDesignEngine()`
- `tools/eqphoton/`: the Photon renderer the engine starts per native frame, which `buildTransitive/eQuantic.UI.Design.targets` copies to `eqphoton/` beside the consuming project's output
- **Surface class `tool`**: its API serves the SDK's tools and is outside the compatibility promise, as `eQuantic.UI.Compiler`'s is

## NuGet Package Properties

NuGet generates a `$(Pkg*)` property for an installed package ONLY when its `PackageReference`
carries `GeneratePathProperty="true"`. `Sdk.props` sets it on exactly the packages whose CONTENT
the targets read, namely Components, Charts, Spreadsheets, Server and the platform bun package:

```xml
<!-- Auto-generated in obj/*.nuget.g.props -->
<PropertyGroup>
  <PkgeQuantic_UI_Components>/Users/name/.nuget/packages/equantic.ui.components/<version></PkgeQuantic_UI_Components>
  <PkgeQuantic_UI_Charts>/Users/name/.nuget/packages/equantic.ui.charts/<version></PkgeQuantic_UI_Charts>
  <PkgeQuantic_UI_Spreadsheets>/Users/name/.nuget/packages/equantic.ui.spreadsheets/<version></PkgeQuantic_UI_Spreadsheets>
  <PkgeQuantic_UI_Server>/Users/name/.nuget/packages/equantic.ui.server/<version></PkgeQuantic_UI_Server>
  <PkgeQuantic_UI_Runtime_OsxArm64>/Users/name/.nuget/packages/equantic.ui.runtime.osxarm64/<version></PkgeQuantic_UI_Runtime_OsxArm64>
</PropertyGroup>
```

**SDK uses these to resolve artifacts:**

```xml
<!-- Sdk/Sdk.targets -->
<Target Name="EqCopyRuntime">
  <PropertyGroup>
    <_RuntimeSourcePath>$(PkgeQuantic_UI_Server)/tools/runtime/runtime.js</_RuntimeSourcePath>
  </PropertyGroup>
  <Copy SourceFiles="$(_RuntimeSourcePath)" DestinationFiles="..." />
</Target>
```

**Benefits:**

- ✅ SDK doesn't need to know package structure details
- ✅ Works with whatever package version the consumer installs
- ✅ Automatic cache resolution by NuGet
- ✅ No hardcoded paths

## Version Management

### One Version

Every package is versioned from ONE line in the repository's `Directory.Build.props`, and a release
tag publishes them all at that version. The current number is not quoted here on purpose: it changes
every release, and a stale number in the docs is how a reader is misled. Read the file.

### The SDK Pins Its Siblings to Its Own Version

`Sdk.props` reads the version from the installed SDK package's own nuspec and asks for every sibling
at that version. The fallback is a wildcard, so a build beside the source tree, which has no nuspec,
never fails for lack of a number:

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
  <!-- The Server carries the runtime it serves as a file too (tools/runtime/runtime.js). -->
  <PackageReference Include="eQuantic.UI.Server" Version="$(_EqVersion)" IsImplicitlyDefined="true" GeneratePathProperty="true" />
  <!-- plus the ONE eQuantic.UI.Runtime.{Os}{Arch} package for this machine -->
</ItemGroup>
```

So the consumer states the version ONCE, in the `msbuild-sdks` entry in `global.json` that the
template stamps, and the siblings follow. The native SDK does the same with a `*-*` fallback, so a
preview SDK can restore its own preview siblings.

#### An opt-in package takes the SDK's version too

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="_EqApplyImplicitVersions" src="src/eQuantic.UI.Sdk" -->

An app references an opt-in package by its id alone, `<PackageReference Include="eQuantic.UI.Lucide" />`,
and the SDK gives it its own version, as it gives its own references: a target of the SDK, run before
the packages are collected for a restore, fills every `eQuantic.UI` reference that has no version,
and under Central Package Management adds the `PackageVersion` the app did not list. `_EqVersion`
is the SDK's own and no longer something an app sets: a project that still sets `EQuanticUIVersion`
meets [EQ4011](Diagnostics). Beside the repository's source tree there is no package and no version,
so a versionless `eQuantic.UI` package reference there fails with [EQ4012](Diagnostics), which says
to write the project reference instead, as the samples do.

#### A second version fails the build

*Since **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="EQuanticRequireOneVersion" src="src/eQuantic.UI.Sdk" -->

A reference that writes a version of an `eQuantic.UI` package other than the SDK's own (a `Version`,
a `VersionOverride` or a central `PackageVersion`) fails with [EQ4010](Diagnostics), naming the
package, its version and the SDK's, before a restore collects the packages: packages of one version
under an SDK of another would build and then fail in ways that name neither. The same version is
accepted, since it is redundant. A project that pins both drops the version from its references and
changes it in `global.json` alone.

## Development vs. Consumer Scenarios

### Consumer Scenario (NuGet Packages)

```
MyApp.csproj: <Project Sdk="eQuantic.UI.Sdk">
global.json:  { "msbuild-sdks": { "eQuantic.UI.Sdk": "<version>" } }

dotnet restore
  ↓ Sdk.props: no source tree beside it → PackageReferences at $(_EqVersion)
  ↓ NuGet installs packages to cache
~/.nuget/packages/equantic.ui.server/<version>/
~/.nuget/packages/equantic.ui.components/<version>/
  ↓ NuGet generates $(Pkg*) properties
obj/MyApp.csproj.nuget.g.props
  ↓ SDK resolves artifacts
Sdk.targets uses $(PkgeQuantic_UI_Server)/tools/runtime/runtime.js
  ↓ and runs the tools it shipped
<Sdk package>/tools/net10.0/eqc.dll, eqicon.dll
```

### Development Scenario (Source Tree)

A build from the repository's own tree (the samples, the site, a scaffold under test) goes through
NO package. The same `Sdk.props` and `Sdk.targets` detect the tree beside them and switch to project
references; there is no local feed, no cache to clear, and no pack step between an edit and its
effect. `dotnet build samples/DefaultUIDashboard` is the whole loop.

A sample imports the SDK's two files directly:

```xml
<!-- samples/DefaultUIDashboard/DefaultUIDashboard.csproj -->
<Project>
    <Import Project="../../src/eQuantic.UI.Sdk/Sdk/Sdk.props" />

    <PropertyGroup>
        <TargetFramework>net10.0</TargetFramework>
    </PropertyGroup>

    <!-- Icon packs are OPT-IN: reference the sets you use. -->
    <ItemGroup>
        <ProjectReference Include="../../src/eQuantic.UI.Lucide/eQuantic.UI.Lucide.csproj" />
    </ItemGroup>

    <Import Project="../../src/eQuantic.UI.Sdk/Sdk/Sdk.targets" />
</Project>
```

`Sdk.props` decides between packages and projects with ONE property, and in dev mode it also declares
the two build tools as edges of the build graph:

```xml
<!-- Sdk/Sdk.props -->
<_EqSourceTree Condition="Exists('$(_DevRootDir)eQuantic.UI.Primitives/eQuantic.UI.Primitives.csproj')">true</_EqSourceTree>

<ItemGroup Condition="'$(_EqSourceTree)' == 'true'">
  <!-- The BUILD TOOLS this project runs, as graph edges: nothing links against them, they only
       have to EXIST before our targets run, which is exactly what an edge guarantees. -->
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
  <!-- plus the ONE eQuantic.UI.Runtime.{Os}{Arch} project, and eQuantic.UI.Generators as an analyzer -->
</ItemGroup>
```

Why edges and not an inline `<MSBuild>` task: an inline build runs a SECOND instance of each tool
project under its own global properties, racing the solution's own build into the same `bin/`, and a
target that runs the tool behind `Exists(eqicon.dll)` reads "no" on a cold build and "yes" on the
second, so it passes or fails by the accident of where the projects sit in the `.sln`. An edge is
ordered and serialized by MSBuild itself. `Private="false"` keeps an exe's
apphost and json out of the app's `bin/`; `GlobalPropertiesToRemove` keeps a device head from handing
a plain `net10.0` tool its framework or runtime identifier.

`Sdk.targets` then reads the same `_EqSourceTree`, set once in `Sdk.props`, to decide where both
tools are, and where the artifacts come from when no `$(Pkg*)` property is set:

```xml
<!-- Sdk/Sdk.targets -->
<_SdkToolsDir>$(MSBuildThisFileDirectory)../tools/net10.0/</_SdkToolsDir>

<!-- A source tree runs what its edges just built; a package runs what it shipped under tools/.
     An EqcCliPath the project states wins over both. -->
<EqcCliPath Condition="'$(EqcCliPath)' == '' AND '$(_EqSourceTree)' == 'true'">$(MSBuildThisFileDirectory)../../eQuantic.Build/bin/$(Configuration)/net10.0/eqc.dll</EqcCliPath>
<EqcCliPath Condition="'$(EqcCliPath)' == ''">$(_SdkToolsDir)eqc.dll</EqcCliPath>
<_EqIconToolDir Condition="'$(_EqSourceTree)' == 'true'">$(MSBuildThisFileDirectory)../../eQuantic.UI.Native.Build/bin/$(Configuration)/net10.0/</_EqIconToolDir>
<_EqIconToolDir Condition="'$(_EqIconToolDir)' == ''">$(_SdkToolsDir)</_EqIconToolDir>

<!-- Artifacts: the package's $(Pkg*) first, the tree beside the SDK otherwise -->
<_EqcLibraryStringsDir Condition="'$(_EqcLibraryStringsDir)' == '' And Exists('$(_DevComponentsDir)')">$(_DevComponentsDir)</_EqcLibraryStringsDir>
<_RuntimeSourcePath Condition="'$(_RuntimeSourcePath)' == '' And Exists('$(MSBuildThisFileDirectory)../../eQuantic.UI.Server/wwwroot/runtime.js')">$(MSBuildThisFileDirectory)../../eQuantic.UI.Server/wwwroot/runtime.js</_RuntimeSourcePath>
<BunZipPath Condition="'$(BunZipPath)' == '' and Exists('$(MSBuildThisFileDirectory)../../$(BunRuntimePackageId)/tools/bun/$(_BunZipName)')">$(MSBuildThisFileDirectory)../../$(BunRuntimePackageId)/tools/bun/$(_BunZipName)</BunZipPath>
```

A tool that is missing anyway fails by name before anything runs: `EQ4002` for eqc, `EQ4001` for
eqicon: a broken graph in a source tree, a broken package from NuGet, a wrong path under an explicit
`EqcCliPath`. None of them is fixed by building twice. See [Diagnostics](Diagnostics).

The `artifacts/packages` directory the repository's `nuget.config` still declares as a local source
is NOT part of this flow: nothing in a source-tree build writes to it or reads from it. To validate a
change through the REAL consumer path (packages, `global.json`, restore), use the local-feed recipe
in [Build Flow](BuildFlow#consuming-an-unreleased-sdk-from-local-packages).

**Benefits:**

- Framework developers work directly with source; an edit is visible on the next `dotnet build`
- No pack, no restore, no cache step between an edit and the sample that shows it
- Same `Sdk.props` and `Sdk.targets` work for both scenarios: the consumer path is never a different code path, only a different answer to "is there a tree beside me?"

## Best Practices

### ✅ Do

1. **Let packages manage their own artifacts**
   - Server packages the runtime.js it serves
   - Components packages the strings its components speak

2. **Reference via NuGet properties**
   - Use `$(PkgeQuantic_UI_*)` instead of hardcoded paths

3. **Provide development fallbacks**
   - Allow SDK to find artifacts in source tree when developing the framework

4. **Fail by name**
   - A missing tool or artifact is an error that says which package or which edge is missing, never a warning and a build that goes on without JavaScript

### ❌ Don't

1. **Don't embed other packages' artifacts**
   - SDK should NOT copy the Server's runtime.js into itself

2. **Don't use relative paths across packages**
   - Bad: `$(MSBuildThisFileDirectory)../../../Server/tools/runtime/`
   - Good: `$(PkgeQuantic_UI_Server)/tools/runtime/`

3. **Don't stage a tool beside the SDK by hand**
   - A copy an earlier build left there is stale by construction; the SDK runs what its edges just built, or what the package shipped

4. **Don't create circular dependencies**
   - Packages should have clear dependency graph

## Troubleshooting

### Runtime.js not found

```
Error: eQuantic.UI: the served runtime was not found. It ships inside the eQuantic.UI.Server package (version …) at tools/runtime/runtime.js; try 'dotnet restore --force'.
```

**Cause:** `$(PkgeQuantic_UI_Server)` is empty, and there is no source tree beside the SDK whose
Server project has written `wwwroot/runtime.js` (that file is the Server's build output)

**Fix:**

```bash
dotnet restore --force
# Check that the Server package carries the runtime
ls ~/.nuget/packages/equantic.ui.server/<version>/tools/runtime/
```

### The component library's strings not found

```
Error: eQuantic.UI: the component library's strings were not found. They ship inside the eQuantic.UI.Components package (version …) at tools/strings/; try 'dotnet restore --force'.
```

**Cause:** `$(PkgeQuantic_UI_Components)` is empty and there is no source tree beside the SDK

**Fix:**

```bash
dotnet restore --force
# Verify the Components package has the strings
ls ~/.nuget/packages/equantic.ui.components/<version>/tools/strings/
```

### EQ4002 / EQ4001: a build tool is missing

```
error EQ4002: The eQuantic compiler (eqc) is missing at '…/tools/net10.0/eqc.dll'. …
```

**Cause:** in a source tree, the tool's project did not build before this one (a broken build
graph, read the errors ABOVE this one); from a package, the package shipped without `tools/net10.0/`;
with an explicit `EqcCliPath`, the path names a file that is not there

**Fix:** none of them is fixed by building twice. Fix the graph, clear the eQuantic packages from the
cache and restore again, or fix the path. See [Diagnostics](Diagnostics)

### Using wrong version

**Symptom:** Build uses old runtime.js despite a new Server package

**Cause:** NuGet cache not cleared

**Fix:**

```bash
# Clear the specific package from the cache
rm -rf ~/.nuget/packages/equantic.ui.server/<version>

# Force restore
dotnet restore --force --no-cache
```

From the framework checkout, `dotnet msbuild -t:EqClearCache` removes every `equantic.*`
package from the cache at once.

## Related Documentation

- [Build Flow](BuildFlow) - Complete build pipeline, and the local-feed recipe
- [Runtime](Runtime) - Runtime architecture and distribution
- [Compiler](Compiler) - How the C# to JS compiler works
- [Diagnostics](Diagnostics) - Every EQxxxx the SDK and the compiler report


## The runtime is a set of modules (*Since 0.3.0-preview.1*)

`runtime.js` is the core, not the whole runtime. The Server's `BundleRuntime` runs `eqc runtime-set`, which builds the
core, the dev runtime (`runtime.dev.js`) and the modules the core does not carry (the whole component library, the three engines behind it and the node classes whose lowering is deferred) in ONE bun build with `--splitting`, so what two of them share is a chunk of its own and a module has one copy and one
state. It writes the set into `wwwroot/runtime/`, and `runtime.modules.json` from what the bundler exported: for each name, the
module that exports it, and the set's hash.

The core is what `boot.ts` reaches by static import, and the library has no barrel: a page downloads a component's module, and what only that component uses, when its module graph reaches the component, and never otherwise.

- eqc reads that manifest (`--runtime-modules`, handed by `Sdk.targets`): a name the core exports is imported from `@equantic/runtime`,
  a name an entry exports from `@equantic/runtime/<Entry>`, and a type the manifest lacks is the build error `EQ0003`.
- The Server serves the set at `/_equantic/runtime/<set hash>/`, immutable and compressed, and the page's import map names the core and
  the prefix: `"@equantic/runtime": "/_equantic/runtime/<hash>/runtime.js"` and `"@equantic/runtime/": "/_equantic/runtime/<hash>/"`. The
  hash comes from the set's files and changes with the SDK, never with the app's build, so a module has one URL for the life of a
  document, a hot reload included.
- The package ships the set at `tools/runtime/`, and `EqCopyRuntime` copies that folder to `wwwroot/_equantic/runtime/`.
- The document preloads its page's graph. eqc writes `wwwroot/_equantic/modules.graph.json` beside the bundle: for each page and
  the layout, the app's modules it reaches by static import and the modules of the set behind them, read from the bundlers' own graphs.
  The server writes one `<link rel="modulepreload">` per module of the core's closure (the dev runtime's where the dev loop runs) and of
  the page's and the layout's graph, with the page's nonce, after the import map. Each names the URL the page then imports the module by,
  so the browser requests the whole graph at once, and each module once, instead of finding it one import at a time. Nothing is
  written by the app.
