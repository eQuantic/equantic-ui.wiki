# Package Architecture

> 🌐 This page in: English · **[Português](PackageArchitecture-pt-BR)**

This document explains eQuantic.UI's package architecture and the principles behind its self-contained design.

## Core Principle: Self-Contained Packages

Each eQuantic.UI package is **self-contained** and manages its own artifacts. The SDK acts as an orchestrator that references other packages via NuGet's auto-generated properties.

### The Design Rationale

**Anti-pattern the design rejects, the SDK embedding other packages' artifacts:**

```
eQuantic.UI.Sdk.nupkg ❌
├─ tools/runtime/runtime.js (copied from Runtime)
└─ tools/StandardComponents/*.cs (copied from Components)
```

**Why that shape fails:**

- **Tight Coupling**: SDK has direct knowledge of Runtime and Components internals
- **Version Conflicts**: the consumer restores one Runtime version and the SDK carries a copy from another
- **Artifact Duplication**: Same files exist in multiple packages
- **Inflexible**: Can't update Runtime or Components without republishing SDK

### The Architecture: Self-Contained Packages

```
eQuantic.UI.Runtime.nupkg ✅
└─ tools/runtime/runtime.js + equantic.css (self-managed)

eQuantic.UI.Components.nupkg ✅
└─ tools/source/*.cs (self-managed)

eQuantic.UI.Sdk.nupkg ✅
├─ Sdk/Sdk.props   (auto-includes Primitives, Components, Web, Server, Runtime,
│                   the platform bun package and the Generators analyzer)
├─ Sdk/Sdk.targets (resolves the other packages' artifacts via $(Pkg*) properties)
└─ tools/net10.0/  (eqc and eqicon — the two build tools the SDK runs)
```

**Benefits:**

- ✅ **Decoupling**: Each package owns and manages its artifacts
- ✅ **Correct Versioning**: Consumer's installed version is always used
- ✅ **No Duplication**: Single source of truth per artifact
- ✅ **Independent Evolution**: Packages can be updated separately
- ✅ **Clear Interface**: SDK uses well-defined NuGet properties

## Package Responsibilities

There is no `eQuantic.UI.Core` package. It was dissolved into the assemblies that owned its parts:
the DOM surface went to **Web**, the contract attributes to **Primitives**, metadata and assets to
**Server**, image optimization state to **Images**. A page that imported `eQuantic.UI.Core` for
`[Page]` or `[ServerAction]` deletes the line — the namespace it already imports for the vocabulary
carries them.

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
- **Source files** (`tools/source/*.cs`) for compiler type resolution, with the SDK's own `.resx` beside its Designer

**Packaging:**

```xml
<!-- eQuantic.UI.Components.csproj -->
<ItemGroup>
  <Content Include="**\*.cs" Exclude="obj\**;bin\**" PackagePath="tools\source\" />
  <Content Include="SdkResources*.resx" PackagePath="tools\source\" />
</ItemGroup>
```

**Why Source Files?**

The compiler (`eqc.dll`) builds a semantic model of the page it transpiles, and that model needs the
component definitions: when a page composes `Button(…)`, the compiler reads the `Button` class from
the Components sources. The library's JavaScript is NOT compiled per app — the transpiled modules
ship inside `runtime.js`, and eqc routes `using eQuantic.UI.Components` imports there.

**SDK Usage:**

```xml
<!-- Sdk/Sdk.targets, target CompileEQuanticUI -->
<_StandardComponentsDir Condition="'$(PkgeQuantic_UI_Components)' != ''">$(PkgeQuantic_UI_Components)/tools/source</_StandardComponentsDir>
<_EqcSourceDirs>$(MSBuildProjectDirectory);$(_StandardComponentsDir)</_EqcSourceDirs>

<!-- Passed to the compiler, with the exact assemblies csc compiles against (--refs) -->
<Exec Command="dotnet $(EqcCliPath) &quot;$(_EqcSourceDirs)&quot; $(MSBuildProjectDirectory)/$(EQuanticOutputPath) --refs &quot;$(_EqcRefsFile)&quot; ..." />
```

### eQuantic.UI.Runtime

**Purpose**: Browser runtime (Virtual DOM, reconciler, state management)

**Contains:**

- **runtime.js** (`tools/runtime/runtime.js`) — the TypeScript runtime as ONE bundle, produced by the embedded bun
- **equantic.css** (`tools/runtime/equantic.css`) — the base styles

**Packaging:**

The bundle is produced by a TARGET and collected at pack time. A static `<Content>` item with an
`Exists` condition would be evaluated before any target runs, so a freshly generated bundle would be
missed:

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
</Target>
```

**Build Process:**

1. `src/**/*.ts` plus the boot entry (`src/eQuantic.UI.Sdk/Resources/boot.ts`) → `GenerateRuntimeBundle` (embedded bun, no Node) → `dist/index.js`. The target is incremental: it runs only when the output is missing or older than a source. In CI, `dist/` is produced once by the `build-runtime` job (`bun x tsc && bun x vite build`, which is what `npm run build` runs) and handed to the packing jobs.
2. `dotnet pack` → `CollectRuntimeBundle` → `tools/runtime/runtime.js` and `tools/runtime/equantic.css`

**SDK Usage:**

```xml
<!-- Sdk/Sdk.targets, target CopyEQuanticRuntime -->
<_RuntimeSourcePath Condition="'$(PkgeQuantic_UI_Runtime)' != ''">$(PkgeQuantic_UI_Runtime)/tools/runtime/runtime.js</_RuntimeSourcePath>
<_CssSourcePath Condition="'$(PkgeQuantic_UI_Runtime)' != ''">$(PkgeQuantic_UI_Runtime)/tools/runtime/equantic.css</_CssSourcePath>

<!-- Copied to the consumer's wwwroot/_equantic/ -->
<Copy SourceFiles="$(_RuntimeSourcePath)" DestinationFiles="$(_RuntimeDestPath)" />
```

### eQuantic.UI.Runtime.{Os}{Arch}

**Purpose**: The embedded Bun, one package per OS and architecture: `Osx64`, `OsxArm64`, `Win64`, `WinArm64`, `Linux64`, `LinuxArm64`

**Contains:**

- The Bun executable, zipped (`tools/bun/bun-darwin.zip`, `bun-linux.zip` or `bun.exe.zip`); the SDK extracts it on the first build
- Nothing else — the packages declare no dependencies

**Why Separate Packages?**

- `Sdk.props` references exactly ONE of them, chosen by `[MSBuild]::IsOSPlatform` and the machine's `OSArchitecture` — a consumer downloads one binary, never six
- Clean separation of runtime logic vs. build tools
- The version and the SHA-256 of every zip are pinned in `bun-toolchain.json` and checked by the tests — see [Build Flow](BuildFlow)

### eQuantic.UI.Server

**Purpose**: ASP.NET Core integration

**Contains:**

- Server-side rendering (SSR)
- Server Actions RPC system
- Middleware and routing
- Metadata (`SeoBuilder`, `MetaTags`, `IHandleMetadata`) and assets (`IRequireAssets`, `AssetBuilder`)
- Embedded runtime.js served at `/_equantic/runtime.js`

**Note:** Server embeds its own copy of runtime.js as an **EmbeddedResource** for serving via HTTP, bundled from the same `boot.ts` entry by its own `BundleRuntime` target. This is separate from the consumer's build-time copy.

### eQuantic.UI.Generators

**Purpose**: The source generator that writes the declarative factory surface for the APP's own components

**Contains:**

- The generator only. `Sdk.props` delivers it as an analyzer (`PrivateAssets="all"`), so it is a build-time dependency and nothing of it ships with the app
- Opt out with `<EQuanticGenerateFactorySurface>false</EQuanticGenerateFactorySurface>` — see [Declarative Surface](DeclarativeSurface)

### eQuantic.UI.Sdk

**Purpose**: MSBuild SDK orchestrator

**Contains:**

- `Sdk.props` - Auto-includes Primitives, Components, Web, Server, Runtime, the platform bun package and the Generators analyzer
- `Sdk.targets` - MSBuild targets for compilation, the runtime.js/equantic.css copy, the vector catalog and the web app icon
- `tools/net10.0/eqc.dll` - The compiler executable (project `eQuantic.Build`)
- `tools/net10.0/eqicon.dll` - The icon tool (project `eQuantic.UI.Native.Build`): `Assets/**/*.svg` → `Vectors.g.cs`, and the app icon → `wwwroot/_equantic/icons`

The two tools reach `tools/` as **edges of the SDK project's own build graph**: `ProjectReference`
items with `ReferenceOutputAssembly="false"` and `PrivateAssets="All"`, whose output the pack
target `CollectBuildOutput` collects. Nothing links against them and the package gains no dependency.

**Does NOT Contain:**

- ❌ Runtime artifacts (references Runtime package)
- ❌ Components source (references Components package)

**Responsibilities:**

1. **Package Management**: Auto-includes required packages via `Sdk.props`
2. **Build Orchestration**: Coordinates compilation, bundling and asset generation
3. **Artifact Resolution**: Resolves runtime.js and component sources from their packages
4. **Tooling**: Provides the compiler (`eqc.dll`) and the icon tool (`eqicon.dll`)

### eQuantic.UI.Sdk.Native

**Purpose**: The same SDK for devices (macOS, iOS, Android) — see [Photon](Photon)

It answers the two questions above the same way: the sibling packages resolve at the SDK's own
version, and the tool it runs (`eqicon`, for the app icon, the bundle and the capability manifest)
is either what the source tree just built or what the package shipped under `tools/net10.0/`.

### eQuantic.UI.Lucide / Heroicons / ...

**Purpose**: Icon catalogs

**Contains:**

- A generated `IconGlyph` per icon, as a property so the trimmer can drop the ones nobody names — write-once data, used on web and native alike
- An `EQuanticIconPack.marker` at the source root. The SDK discovers a referenced pack by that marker and hands its sources to eqc as reference sources, so a glyph is inlined at the use site and no per-pack JavaScript module is shipped
- No registration call: referencing the package is the whole setup — see [Icons](Icons)

### eQuantic.UI.Charts.ChartJs / ApexCharts

**Purpose**: Specialized chart components

**Contains:**

- Chart wrappers
- Asset declarations via `IRequireAssets`
- **Fluent API**: Registers itself via `UseChartJs()` / `UseApexCharts()` extensions on `UIOptions`.

## NuGet Package Properties

NuGet generates a `$(Pkg*)` property for an installed package ONLY when its `PackageReference`
carries `GeneratePathProperty="true"`. `Sdk.props` sets it on exactly the packages whose CONTENT
the targets read — Components, Runtime and the platform bun package:

```xml
<!-- Auto-generated in obj/*.nuget.g.props -->
<PropertyGroup>
  <PkgeQuantic_UI_Components>/Users/name/.nuget/packages/equantic.ui.components/<version></PkgeQuantic_UI_Components>
  <PkgeQuantic_UI_Runtime>/Users/name/.nuget/packages/equantic.ui.runtime/<version></PkgeQuantic_UI_Runtime>
  <PkgeQuantic_UI_Runtime_OsxArm64>/Users/name/.nuget/packages/equantic.ui.runtime.osxarm64/<version></PkgeQuantic_UI_Runtime_OsxArm64>
</PropertyGroup>
```

**SDK uses these to resolve artifacts:**

```xml
<!-- Sdk/Sdk.targets -->
<Target Name="CopyEQuanticRuntime">
  <PropertyGroup>
    <_RuntimeSourcePath>$(PkgeQuantic_UI_Runtime)/tools/runtime/runtime.js</_RuntimeSourcePath>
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
every release, and a stale number in the docs is how a reader is misled — read the file.

### The SDK Pins Its Siblings to Its Own Version

`Sdk.props` reads the version from the installed SDK package's own nuspec and asks for every sibling
at that version. The fallback is a wildcard, so a build never fails for lack of a number:

```xml
<!-- Sdk/Sdk.props -->
<PropertyGroup Condition="'$(EQuanticUIVersion)' == '' AND Exists('$(_EQuanticSdkNuspecPath)')">
  <EQuanticUIVersion>$([System.Text.RegularExpressions.Regex]::Match($([System.IO.File]::ReadAllText('$(_EQuanticSdkNuspecPath)')),
      '&lt;version&gt;(.+?)&lt;/version&gt;').Groups[1].Value)</EQuanticUIVersion>
</PropertyGroup>
<PropertyGroup Condition="'$(EQuanticUIVersion)' == ''">
  <EQuanticUIVersion>*</EQuanticUIVersion>
</PropertyGroup>

<ItemGroup Condition="'$(IsEQuanticDevMode)' != 'true'">
  <PackageReference Include="eQuantic.UI.Primitives" Version="$(EQuanticUIVersion)" />
  <PackageReference Include="eQuantic.UI.Components" Version="$(EQuanticUIVersion)" GeneratePathProperty="true" />
  <PackageReference Include="eQuantic.UI.Web" Version="$(EQuanticUIVersion)" />
  <PackageReference Include="eQuantic.UI.Server" Version="$(EQuanticUIVersion)" />
  <PackageReference Include="eQuantic.UI.Runtime" Version="$(EQuanticUIVersion)" GeneratePathProperty="true" />
  <!-- plus the ONE eQuantic.UI.Runtime.{Os}{Arch} package for this machine -->
</ItemGroup>
```

So the consumer states the version ONCE — the `msbuild-sdks` entry in `global.json` that the
template stamps — and the siblings follow. The native SDK does the same with a `*-*` fallback, so a
preview SDK can restore its own preview siblings.

**Users can override:**

```xml
<PropertyGroup>
  <EQuanticUIVersion>the-version-you-want</EQuanticUIVersion>
</PropertyGroup>
```

The property moves every sibling together; the conditions above only assign it when it is empty.

## Development vs. Consumer Scenarios

### Consumer Scenario (NuGet Packages)

```
MyApp.csproj: <Project Sdk="eQuantic.UI.Sdk">
global.json:  { "msbuild-sdks": { "eQuantic.UI.Sdk": "<version>" } }

dotnet restore
  ↓ Sdk.props: no source tree beside it → PackageReferences at $(EQuanticUIVersion)
  ↓ NuGet installs packages to cache
~/.nuget/packages/equantic.ui.runtime/<version>/
~/.nuget/packages/equantic.ui.components/<version>/
  ↓ NuGet generates $(Pkg*) properties
obj/MyApp.csproj.nuget.g.props
  ↓ SDK resolves artifacts
Sdk.targets uses $(PkgeQuantic_UI_Runtime)/tools/runtime/runtime.js
  ↓ and runs the tools it shipped
<Sdk package>/tools/net10.0/eqc.dll, eqicon.dll
```

### Development Scenario (Source Tree)

A build from the repository's own tree — the samples, the site, a scaffold under test — goes through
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
<IsEQuanticDevMode Condition="Exists('$(_DevRootDir)eQuantic.UI.Primitives/eQuantic.UI.Primitives.csproj')">true</IsEQuanticDevMode>

<ItemGroup Condition="'$(IsEQuanticDevMode)' == 'true'">
  <!-- The BUILD TOOLS this project runs, as graph edges: nothing links against them, they only
       have to EXIST before our targets run, which is exactly what an edge guarantees. -->
  <ProjectReference Include="$(_DevRootDir)eQuantic.Build\eQuantic.Build.csproj"
                    ReferenceOutputAssembly="false" Private="false" SkipGetTargetFrameworkProperties="true"
                    GlobalPropertiesToRemove="$(_EqToolGlobalsToRemove)" />
  <ProjectReference Include="$(_DevRootDir)eQuantic.UI.Native.Build\eQuantic.UI.Native.Build.csproj"
                    ReferenceOutputAssembly="false" Private="false" SkipGetTargetFrameworkProperties="true"
                    GlobalPropertiesToRemove="$(_EqToolGlobalsToRemove)" />
  <ProjectReference Include="$(_DevRootDir)eQuantic.UI.Primitives\eQuantic.UI.Primitives.csproj" />
  <ProjectReference Include="$(_DevRootDir)eQuantic.UI.Components\eQuantic.UI.Components.csproj" />
  <ProjectReference Include="$(_DevRootDir)eQuantic.UI.Web\eQuantic.UI.Web.csproj" />
  <ProjectReference Include="$(_DevRootDir)eQuantic.UI.Server\eQuantic.UI.Server.csproj" />
  <ProjectReference Include="$(_DevRootDir)eQuantic.UI.Runtime\eQuantic.UI.Runtime.csproj" />
  <!-- plus the ONE eQuantic.UI.Runtime.{Os}{Arch} project, and eQuantic.UI.Generators as an analyzer -->
</ItemGroup>
```

Why edges and not an inline `<MSBuild>` task: an inline build ran a SECOND instance of each tool
project under its own global properties, racing the solution's own build into the same `bin/`, and
every target that ran the tool was guarded by `Exists(eqicon.dll)` — which answered "no" on a cold
build and "yes" on the second. It passed for months by the accident of where the projects sat in the
`.sln`. An edge is ordered and serialized by MSBuild itself. `Private="false"` keeps an exe's
apphost and json out of the app's `bin/`; `GlobalPropertiesToRemove` keeps a device head from handing
a plain `net10.0` tool its framework or runtime identifier.

`Sdk.targets` then asks ONE question — is there a source tree beside me? — to decide where both
tools are, and where the artifacts come from when no `$(Pkg*)` property is set:

```xml
<!-- Sdk/Sdk.targets -->
<_SdkToolsDir>$(MSBuildThisFileDirectory)../tools/net10.0/</_SdkToolsDir>
<_EqSourceTree Condition="Exists('$(MSBuildThisFileDirectory)../../eQuantic.Build/eQuantic.Build.csproj')">true</_EqSourceTree>

<!-- A source tree runs what its edges just built; a package runs what it shipped under tools/.
     An EqcCliPath the project states wins over both. -->
<EqcCliPath Condition="'$(EqcCliPath)' == '' AND '$(_EqSourceTree)' == 'true'">$(MSBuildThisFileDirectory)../../eQuantic.Build/bin/$(Configuration)/net10.0/eqc.dll</EqcCliPath>
<EqcCliPath Condition="'$(EqcCliPath)' == ''">$(_SdkToolsDir)eqc.dll</EqcCliPath>
<_EqIconToolDir Condition="'$(_EqSourceTree)' == 'true'">$(MSBuildThisFileDirectory)../../eQuantic.UI.Native.Build/bin/$(Configuration)/net10.0/</_EqIconToolDir>
<_EqIconToolDir Condition="'$(_EqIconToolDir)' == ''">$(_SdkToolsDir)</_EqIconToolDir>

<!-- Artifacts: the package's $(Pkg*) first, the tree beside the SDK otherwise -->
<_StandardComponentsDir Condition="'$(_StandardComponentsDir)' == '' And Exists('$(_DevComponentsDir)')">$(_DevComponentsDir)</_StandardComponentsDir>
<_RuntimeSourcePath Condition="'$(_RuntimeSourcePath)' == '' And Exists('$(MSBuildThisFileDirectory)../../eQuantic.UI.Runtime/dist/index.js')">$(MSBuildThisFileDirectory)../../eQuantic.UI.Runtime/dist/index.js</_RuntimeSourcePath>
<BunZipPath Condition="'$(BunZipPath)' == '' and Exists('$(MSBuildThisFileDirectory)../../$(BunRuntimePackageId)/tools/bun/$(_BunZipName)')">$(MSBuildThisFileDirectory)../../$(BunRuntimePackageId)/tools/bun/$(_BunZipName)</BunZipPath>
```

A tool that is missing anyway fails by name before anything runs: `EQ4002` for eqc, `EQ4001` for
eqicon — a broken graph in a source tree, a broken package from NuGet, a wrong path under an explicit
`EqcCliPath`. None of them is fixed by building twice. See [Diagnostics](Diagnostics).

The `artifacts/packages` directory the repository's `nuget.config` still declares as a local source
is NOT part of this flow: nothing in a source-tree build writes to it or reads from it. To validate a
change through the REAL consumer path — packages, `global.json`, restore — use the local-feed recipe
in [Build Flow](BuildFlow#consuming-an-unreleased-sdk-from-local-packages).

**Benefits:**

- Framework developers work directly with source; an edit is visible on the next `dotnet build`
- No pack, no restore, no cache step between an edit and the sample that shows it
- Same `Sdk.props` and `Sdk.targets` work for both scenarios — the consumer path is never a different code path, only a different answer to "is there a tree beside me?"

## Best Practices

### ✅ Do

1. **Let packages manage their own artifacts**
   - Runtime packages runtime.js
   - Components packages source files

2. **Reference via NuGet properties**
   - Use `$(PkgeQuantic_UI_*)` instead of hardcoded paths

3. **Provide development fallbacks**
   - Allow SDK to find artifacts in source tree when developing the framework

4. **Fail by name**
   - A missing tool or artifact is an error that says which package or which edge is missing, never a warning and a build that goes on without JavaScript

### ❌ Don't

1. **Don't embed other packages' artifacts**
   - SDK should NOT copy Runtime's runtime.js into itself

2. **Don't use relative paths across packages**
   - Bad: `$(MSBuildThisFileDirectory)../../../Runtime/dist/`
   - Good: `$(PkgeQuantic_UI_Runtime)/tools/runtime/`

3. **Don't stage a tool beside the SDK by hand**
   - A copy an earlier build left there is stale by construction; the SDK runs what its edges just built, or what the package shipped

4. **Don't create circular dependencies**
   - Packages should have clear dependency graph

## Troubleshooting

### Runtime.js not found

```
Error: eQuantic.UI: Runtime not found. Ensure the eQuantic.UI.Runtime package (version …) is installed. Try running 'dotnet restore --force'.
```

**Cause:** `$(PkgeQuantic_UI_Runtime)` is empty and there is no source tree beside the SDK

**Fix:**

```bash
dotnet restore --force
# Check that the Runtime package is installed
ls ~/.nuget/packages/equantic.ui.runtime/<version>/tools/runtime/
```

### Components source not found

```
Error: eQuantic.UI: Standard components not found. Ensure the eQuantic.UI.Components package (version …) is installed.
```

**Cause:** `$(PkgeQuantic_UI_Components)` is empty and there is no source tree beside the SDK

**Fix:**

```bash
dotnet restore --force
# Verify the Components package has source files
ls ~/.nuget/packages/equantic.ui.components/<version>/tools/source/
```

### EQ4002 / EQ4001: a build tool is missing

```
error EQ4002: The eQuantic compiler (eqc) is missing at '…/tools/net10.0/eqc.dll'. …
```

**Cause:** in a source tree, the tool's project did not build before this one (a broken build
graph — read the errors ABOVE this one); from a package, the package shipped without `tools/net10.0/`;
with an explicit `EqcCliPath`, the path names a file that is not there

**Fix:** none of them is fixed by building twice. Fix the graph, clear the eQuantic packages from the
cache and restore again, or fix the path — see [Diagnostics](Diagnostics)

### Using wrong version

**Symptom:** Build uses old runtime.js despite updating the Runtime package

**Cause:** NuGet cache not cleared

**Fix:**

```bash
# Clear the specific package from the cache
rm -rf ~/.nuget/packages/equantic.ui.runtime/<version>

# Force restore
dotnet restore --force --no-cache
```

From the framework checkout, `dotnet msbuild -t:ClearEQuanticCache` removes every `equantic.*`
package from the cache at once.

## Related Documentation

- [Build Flow](BuildFlow) - Complete build pipeline, and the local-feed recipe
- [Runtime](Runtime) - Runtime architecture and distribution
- [Compiler](Compiler) - How the C# to JS compiler works
- [Diagnostics](Diagnostics) - Every EQxxxx the SDK and the compiler report
