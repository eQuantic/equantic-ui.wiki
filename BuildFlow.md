# eQuantic.UI Build Flow

> 🌐 This page in: English · **[Português](BuildFlow-pt-BR)**

This document describes the eQuantic.UI build flow, demonstrating how the framework maintains **zero external dependencies** for the consumer.

## Visual Flow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           DEVELOPMENT (source tree)                         │
└─────────────────────────────────────────────────────────────────────────────┘

  src/eQuantic.UI.Runtime/src/**/*.ts          src/eQuantic.UI.Sdk/Resources/boot.ts
         │                                              │
         └──────────────────┬───────────────────────────┘
                            ▼
  ┌──────────────────────────────────┐    ┌──────────────────────────────────┐
  │  dotnet build                    │    │  dotnet build                    │
  │  (eQuantic.UI.Runtime)           │    │  (eQuantic.UI.Server)            │
  │                                  │    │                                  │
  │  ResolveBunForRuntime target:    │    │  ResolveBunForServer target:     │
  │  └─ the embedded bun from the    │    │  └─ the same embedded bun        │
  │     Runtime.{Os}{Arch} project   │    │                                  │
  │     (extracted from .zip, +x)    │    │  BundleRuntime target:           │
  │                                  │    │  └─ "$(_BunPath)" build boot.ts  │
  │  GenerateRuntimeBundle target:   │    │     --outfile wwwroot/runtime.js │
  │  └─ "$(_BunPath)" build boot.ts  │    └──────────────────────────────────┘
  │     --outfile dist/index.js      │                   │
  │     (incremental: only when a    │                   ▼
  │      source is newer)            │      wwwroot/runtime.js
  └──────────────────────────────────┘      (embedded in Server.dll, served at
         │                                   /_equantic/runtime.js)
         ▼
  dist/index.js  ──── also the fallback the SDK copies in a source-tree build
         │
         ▼
  ┌──────────────────────────────────┐
  │  dotnet pack                     │
  │  (every packable project)        │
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
  *.nupkg — bin/Release/ in CI, or a local feed (see below); the version comes from
  Directory.Build.props (or the release tag), never from a file in the tree


┌─────────────────────────────────────────────────────────────────────────────┐
│                        CONSUMER (client project)                            │
└─────────────────────────────────────────────────────────────────────────────┘

  MyApp.csproj
  └─ <Project Sdk="eQuantic.UI.Sdk">          ← that line is the whole build pipeline
  global.json
  └─ { "msbuild-sdks": { "eQuantic.UI.Sdk": "<version>" } }   ← the ONE place the version lives
  (no PackageReference: the SDK adds its own)

         │
         ▼
  ┌──────────────────────────────────┐
  │  dotnet restore                  │
  │                                  │
  │  NuGet installs packages:        │
  │  ├─ eQuantic.UI.Sdk              │
  │  ├─ eQuantic.UI.Primitives       │
  │  ├─ eQuantic.UI.Components       │
  │  ├─ eQuantic.UI.Web              │
  │  ├─ eQuantic.UI.Server           │
  │  ├─ eQuantic.UI.Runtime          │
  │  │  └─ (meta-package)            │
  │  ├─ eQuantic.UI.Generators       │  (analyzer)
  │  └─ eQuantic.UI.Runtime.OsxArm64 │  ◄── Bun embedded here! ONE package,
  │     └─ tools/bun/bun-darwin.zip  │      chosen by OS + architecture
  └──────────────────────────────────┘

> **Which Bun?** `src/eQuantic.UI.Runtime/bun-toolchain.json` holds the version and a SHA-256 per
> platform, checked on every test run. The digests prove the committed bytes are the ones the
> release published; the version is verified by extracting the host's binary and running it, because
> a manifest nobody compares against the thing it describes drifts from it.
>
> All six platform packages (`Osx64`, `OsxArm64`, `Win64`, `WinArm64`, `Linux64`, `LinuxArm64`) carry
> the same build; a different Bun per architecture is how you get a bundle that only fails on one
> person's machine.
>
> Updating it: replace the `.zip` files, run the tests once with `EQ_UPDATE_BUN_MANIFEST=1`, and read
> the diff. A version that moved with digests that did not is a mistake, and so is the reverse.

         │
         ▼
  ┌──────────────────────────────────┐
  │  dotnet build                    │
  │                                  │
  │  Sdk.targets executes:           │
  │                                  │
  │  1. ResolveBunZipPath            │
  │     └─ $(PkgeQuantic_UI_Runtime_ │
  │        OsxArm64)/tools/bun/*.zip │
  │                                  │
  │  2. EnsureBunExtracted           │
  │     ├─ Unzip if needed           │
  │     └─ chmod +x (Unix)           │
  │                                  │
  │  3. ResolveBunPath               │
  │     └─ Defines $(BunPath)        │
  │                                  │
  │  4. InstallBunPackages           │
  │     ├─ <BunPackage> → bun add   │
  │     └─ Symlink node_modules      │
  │                                  │
  │  5. EQuanticRequireCompiler      │
  │     └─ eqc missing → EQ4002     │
  │                                  │
  │  6. EQuanticVectors              │  (when Assets/ exists)
  │     └─ eqicon: *.svg → C#        │
  │                                  │
  │  7. CompileEQuanticUI            │
  │     └─ dotnet eqc.dll ... --refs │
  │        --bun "$(BunPath)"        │
  │                                  │
  │  8. CopyEQuanticRuntime          │  ◄── runtime.js deployment
  │     └─ runtime.js + equantic.css │
  │        from the Runtime package  │
  │        to wwwroot/_equantic/     │
  │                                  │
  │  9. EQuanticWebAppIcon           │  (when an AppIcon is declared)
  │     └─ eqicon → wwwroot/icons    │
  └──────────────────────────────────┘
         │
         ▼
  wwwroot/_equantic/
  ├─ runtime.js (from Runtime package)
  ├─ equantic.css
  └─ *.js (compiled components)
         │
         ▼
  ┌──────────────────────────────────┐
  │  dotnet run                      │
  │                                  │
  │  Server serves:                  │
  │  ├─ runtime.js (from Server.dll) │
  │  └─ *.js (from wwwroot/_equantic)│
  └──────────────────────────────────┘
         │
         ▼
  Browser loads application
```

## Bun Source by Component

| Component                     | Bun Source                                                        |
| ----------------------------- | ----------------------------------------------------------------- |
| **Runtime** (package build)   | `eQuantic.UI.Runtime.{Os}{Arch}/tools/bun/` (source tree)         |
| **Server** (package build)    | `eQuantic.UI.Runtime.{Os}{Arch}/tools/bun/` (source tree)         |
| **SDK** (consumer)            | `$(PkgeQuantic_UI_Runtime_{Os}{Arch})/tools/bun/` (NuGet cache)   |
| **SDK** (source tree)         | `eQuantic.UI.Runtime.{Os}{Arch}/tools/bun/` beside the SDK's own files |

## Consumer Requirements

The consumer only needs:

- .NET SDK 10.0
- `dotnet restore` + `dotnet build`

**No Node.js, npm, or global Bun installation required.**

## Developing the framework: no packages at all

A build from the repository's own tree — the samples, a scaffold under test — never goes
through a package. (The website is NOT one of these any more: `equantic-web` consumes released
packages through `global.json`, like any other consumer. The section after next is how a repo
outside this tree gets the no-package loop anyway.) `Sdk.props` sees the source tree beside it and swaps every `PackageReference` for
a `ProjectReference`; `Sdk.targets` runs the `eqc` and `eqicon` the graph just built, and copies
`runtime.js` from `src/eQuantic.UI.Runtime/dist/index.js`. There is no local feed to fill, no cache to
clear, and no pack step between an edit and the sample that shows it:

```bash
dotnet build samples/DefaultUIDashboard
```

The mechanism — `IsEQuanticDevMode`, the tool edges, `_EqSourceTree` — is described in
[Package Architecture](PackageArchitecture#development-scenario-source-tree). The section below is
for the OTHER question: does the change survive the real consumer path?

## The same loop from ANOTHER repository

An app developed alongside the SDK — a consumer repo, not a sample — wants the same thing the samples
get: edit the framework, rebuild the app, see it. It can have that, and the mechanism is the one the
samples already use rather than anything new. `_DevRootDir` is relative to where `Sdk.props` PHYSICALLY
SITS, so importing the SDK by path from anywhere lands the probe inside the tree and dev mode turns on.

Four things about this are not guessable, and each one was measured rather than reasoned about.

**Dev mode reaches only the project that imports the SDK.** In a solution of a head plus libraries,
switching the head alone gives you the worst half of the deal: the app RUNS against your working tree
while the libraries still COMPILE against the pinned package, so the moment you change an API — the
thing the loop exists for — the libraries compile clean and the app fails at run time with a missing
member. Every project that references eQuantic.UI has to fork.

**The property has to be set before the SDK import, so `Directory.Build.props` is too late for the
head.** `Directory.Build.props` is imported by `Microsoft.NET.Sdk`'s own props, which the eQuantic SDK
imports at its top — by the time it is read, the head's conditional `<Import>` has already been
evaluated and skipped. This fails SILENTLY: you get released packages while believing you are on the
tree, and you find out while debugging something else.

**A shared props file imported by both the head and `Directory.Build.props` needs a sentinel**, or
MSBuild raises `MSB4011` for the second import.

**The released-package arm needs `global.json`.** Without `msbuild-sdks` pinning a version, the
fallback fails with `MSB4236: The SDK could not be found` and a resolver message that does not mention
the missing pin.

The whole shape, four files:

```xml
<!-- EQuanticDev.props — the one definition, read by the head AND by Directory.Build.props -->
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
<!-- The HEAD: a bare <Project>, because the Sdk attribute cannot carry a Condition -->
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
<!-- Every LIBRARY that references eQuantic.UI forks the same way -->
<Project Sdk="Microsoft.NET.Sdk">
    <ItemGroup Condition="'$(EQuanticUIDevRoot)' == ''">
        <PackageReference Include="eQuantic.UI.Primitives" Version="$(EQuanticUIVersion)" />
    </ItemGroup>
    <ItemGroup Condition="'$(EQuanticUIDevRoot)' != ''">
        <ProjectReference Include="$(EQuanticUIDevRoot)/src/eQuantic.UI.Primitives/eQuantic.UI.Primitives.csproj" />
    </ItemGroup>
</Project>
```

Check it took, rather than assuming — the failure is silent:

```bash
dotnet msbuild src/App/App.csproj -getProperty:IsEQuanticDevMode          # true
dotnet msbuild src/Lib/Lib.csproj -t:ResolveReferences -getItem:ReferencePath | grep Primitives
# → .../equantic-ui/src/eQuantic.UI.Primitives/bin/... and NOT ~/.nuget/packages/
```

What it costs: the first build compiles the whole framework from source, and a broken tree becomes a
broken app build. The `Exists(...)` guard is what keeps CI and a clean clone on released packages.

**Adding your own project to your own solution can drag this repo into it.** `dotnet sln add` reads
the csproj, sees the dev-mode `ProjectReference`s and pulls `eQuantic.UI.Primitives`, `Components`
and the icon pack into YOUR `.sln`. Harmless until someone builds the fallback arm, where those
paths do not exist and the solution stops loading. Check the `.sln` after adding a project, or add
with `--in-root` and keep the references out.

## Consuming an unreleased SDK from local packages

*Since **0.2.0-preview.45***  <!-- eq:since 0.2.0-preview.45 symbol="GetDirectories('$(_NuGetCache)', 'equantic.*')" src="Directory.Build.targets" -->

Validate a framework change in a REAL app — packages, `global.json`, restore, the whole consumer
path — without cutting a version or running a pipeline. The first Track W consumer proved its
migration this way: byte-identical frames from the package build and from the source build.

In the framework checkout:

```bash
dotnet pack -c Release -p:PackageVersion=1.0.0-dev -o artifacts/local-feed
```

`1.0.0-dev` never collides with a published version, both SDKs derive the version of every sibling
package from their own, and neither the samples nor the tests pack — the feed is all product. In the app:

- `global.json`: `{ "msbuild-sdks": { "eQuantic.UI.Sdk.Native": "1.0.0-dev" } }` (or `eQuantic.UI.Sdk`)
- `nuget.config`: `<clear />`, then the local feed FIRST, nuget.org after
- the project file: `Sdk="eQuantic.UI.Sdk.Native"`, no version attribute

After every repack, clear the cached copy and restore again — NuGet never re-downloads a version it
already has. `ClearEQuanticCache` lives in the framework's `Directory.Build.targets`, so run it from
that checkout (it reaches every project through the solution); it removes every `equantic.*` package
from the NuGet cache reactively (a hand-kept list once missed all the native packages):

```bash
dotnet msbuild -t:ClearEQuanticCache
```

```bash
dotnet restore --force
```

Headless proof for a native app, no window needed: `--Photon:ScreenshotPath out.png`.

## Key Files

| File                  | Responsibility                                                   |
| --------------------- | ---------------------------------------------------------------- |
| `Sdk/Sdk.props`       | Adds the framework packages — or, beside a source tree, the framework PROJECTS and the two tool edges (`IsEQuanticDevMode`) |
| `Sdk/Sdk.targets`     | Finds the tools (`_EqSourceTree`: the tree's build or the package's `tools/`), resolves Bun, installs `<BunPackage>` items, compiles components, copies runtime.js, writes vectors and the app icon; fails by name when a tool is missing (EQ4001, EQ4002) |
| `Runtime.csproj`      | Bundles `boot.ts` → `dist/index.js` with the embedded bun and packs it as `tools/runtime/runtime.js` |
| `Server.csproj`       | Bundles the same `boot.ts` → `wwwroot/runtime.js`, embedded and served at `/_equantic/runtime.js` |
| `Runtime.{Os}{Arch}.csproj` | Packages the zipped Bun executable for one OS and architecture |
| `Sdk.csproj`          | Packs `Sdk/`, and collects `eqc` and `eqicon` into `tools/net10.0/` from the tool projects it references as edges |

## MSBuild Targets (Execution Order)

### In SDK (consumer)

1. **ResolveBunZipPath** - Finds the Bun .zip in the NuGet cache (or beside the SDK in a source tree)
2. **EnsureBunExtracted** - Extracts the executable if needed
3. **ResolveBunPath** - Defines `$(BunPath)` for later use
4. **InstallBunPackages** - Installs `<BunPackage>` items via `bun add` (see [BunPackage](BunPackage))
5. **EQuanticRequireCompiler** - Fails with `EQ4002` when `eqc.dll` is not where `EqcCliPath` says
6. **EQuanticRequireIconTool** / **EQuanticVectors** - When `Assets/` exists: fails with `EQ4001` if `eqicon.dll` is missing, otherwise writes `Assets/**/*.svg` as `Vectors.g.cs`
7. **CompileEQuanticUI** - Transpiles C# → TypeScript → JavaScript
8. **CopyEQuanticRuntime** - Copies runtime.js and equantic.css from the Runtime package to wwwroot/\_equantic/
9. **EQuanticWebAppIcon** - When an app icon is declared: writes the icon sizes and the web manifest

### In Runtime (package build)

1. **ResolveBunForRuntime** - Finds the embedded Bun in the source tree
2. **GenerateRuntimeBundle** - Bundles boot.ts → dist/index.js (incremental)
3. **CollectRuntimeBundle** - At pack time, puts dist/index.js and equantic.css under tools/runtime/

### In Server (package build)

1. **ResolveBunForServer** - Finds the embedded Bun in the source tree
2. **BundleRuntime** - Compiles boot.ts → wwwroot/runtime.js

## Package Architecture & Self-Containment

eQuantic.UI follows a **self-contained package architecture** where each package manages its own artifacts. The SDK acts as an orchestrator, referencing other packages via NuGet's `$(Pkg*)` properties.

### Architecture Principles

**Before (Problematic):**

```
SDK Package ❌
├─ Embedded runtime.js (copied from Runtime)
└─ Embedded *.cs files (copied from Components)
```

Problems: tight coupling, version conflicts, artifact duplication

**After (Correct):**

```
Runtime Package ✅
└─ tools/runtime/runtime.js (self-contained)

Components Package ✅
└─ tools/source/*.cs (self-contained)

SDK Package ✅
└─ References other packages via $(PkgeQuantic_UI_*)
```

Benefits: decoupling, correct versioning, no duplication

### Runtime.js Deployment

**1. Packaging (Development)**

During `dotnet pack` of **eQuantic.UI.Runtime**, the bundle is generated by a target and collected
at pack time — a static `<Content Condition="Exists(…)">` would be evaluated before any target runs
and miss a fresh bundle:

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

The Runtime package embeds its own compiled JavaScript artifact.

**2. Deployment (Consumer Build)**

During `dotnet build`, the SDK's **CopyEQuanticRuntime** target executes:

```xml
<!-- Sdk/Sdk.targets -->
<Target Name="CopyEQuanticRuntime" AfterTargets="CompileEQuanticUI"
        Condition="'$(EnableEQuanticUICompilation)' == 'true'">
  <PropertyGroup>
    <!-- Resolve from Runtime package via NuGet property -->
    <_RuntimeSourcePath Condition="'$(PkgeQuantic_UI_Runtime)' != ''">$(PkgeQuantic_UI_Runtime)/tools/runtime/runtime.js</_RuntimeSourcePath>
    <_CssSourcePath Condition="'$(PkgeQuantic_UI_Runtime)' != ''">$(PkgeQuantic_UI_Runtime)/tools/runtime/equantic.css</_CssSourcePath>

    <!-- Fallback to source tree (development only) -->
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

### Components Source Deployment

**1. Packaging (Development)**

During `dotnet pack` of **eQuantic.UI.Components**:

```xml
<!-- eQuantic.UI.Components.csproj -->
<ItemGroup>
  <Content Include="**\*.cs" Exclude="obj\**;bin\**" PackagePath="tools\source\" />
  <Content Include="SdkResources*.resx" PackagePath="tools\source\" />
</ItemGroup>
```

The Components package embeds its own C# source files for compiler type resolution.

**2. Compilation (Consumer Build)**

During `dotnet build`, the SDK's **CompileEQuanticUI** target executes:

```xml
<!-- Sdk/Sdk.targets -->
<Target Name="CompileEQuanticUI" BeforeTargets="Build"
        DependsOnTargets="ResolveReferences;FindReferenceAssembliesForReferences;GenerateGlobalUsings">
  <PropertyGroup>
    <!-- Resolve from Components package via NuGet property -->
    <_StandardComponentsDir Condition="'$(PkgeQuantic_UI_Components)' != ''">$(PkgeQuantic_UI_Components)/tools/source</_StandardComponentsDir>

    <!-- Fallback to source tree (development only) -->
    <_DevComponentsDir>$(MSBuildThisFileDirectory)../../eQuantic.UI.Components</_DevComponentsDir>
    <_StandardComponentsDir
        Condition="'$(_StandardComponentsDir)' == '' And Exists('$(_DevComponentsDir)')">$(_DevComponentsDir)</_StandardComponentsDir>

    <_EqcSourceDirs>$(MSBuildProjectDirectory);$(_StandardComponentsDir)</_EqcSourceDirs>
  </PropertyGroup>

  <Error Text="eQuantic.UI: Standard components not found. Ensure the eQuantic.UI.Components package (version $(EQuanticUIVersion)) is installed."
         Condition="'$(_StandardComponentsDir)' == '' Or !Exists('$(_StandardComponentsDir)')" />

  <!-- --refs: the exact assemblies csc compiles against, so eqc's semantic model matches the real build -->
  <Exec Command="dotnet $(EqcCliPath) &quot;$(_EqcSourceDirs)&quot; $(MSBuildProjectDirectory)/$(EQuanticOutputPath) --refs &quot;$(_EqcRefsFile)&quot; ..." />
</Target>
```

### Key Architectural Benefits

- **Decoupling**: SDK doesn't embed artifacts from other packages
- **Correct Versioning**: the SDK reads the artifacts of whatever version NuGet resolved — it never carries a copy that can disagree with the installed package
- **No Duplication**: Each artifact exists only in its source package
- **Flexibility**: Packages evolve independently without tight coupling
- **Clear Interface**: SDK references packages via well-defined NuGet properties (`$(Pkg*)`)
- **Development Fallback**: Source tree paths work for framework development

### Runtime Single Bundle Strategy

The runtime is ONE file whichever tool bundles it. The csproj target hands bun a single `--outfile`;
the `build` script (tsc + Vite, which CI runs through the embedded bun in its `build-runtime` job) uses Vite's
**`inlineDynamicImports: true`** for the same reason:

```typescript
// eQuantic.UI.Runtime/vite.config.ts
export default defineConfig({
  build: {
    rollupOptions: {
      output: {
        inlineDynamicImports: true, // ← Creates single bundle
      },
    },
  },
});
```

**Why Single Bundle?**

- **Simplified Deployment**: Only one file to copy (runtime.js)
- **No Chunk Management**: Avoids issues with separate logger-_.js, error-overlay-_.js chunks
- **Reliable Distribution**: Guaranteed that all runtime features (logger, error overlay) are included
- **Size**: measured by the site's build on every release, not quoted here

Without this, Vite would create separate chunks for dynamic imports, and the SDK would need to copy multiple files with hash-based names.
