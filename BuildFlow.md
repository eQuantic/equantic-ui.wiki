# eQuantic.UI Build Flow

> 🌐 This page in: **English** · [Português](BuildFlow-pt-BR) · [Español](BuildFlow-es) · [Français](BuildFlow-fr) · [Deutsch](BuildFlow-de)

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
  ┌──────────────────────────────────┐
  │  dotnet build                    │
  │  (eQuantic.UI.Server)            │
  │                                  │
  │  ResolveBunForServer target:     │
  │  └─ the embedded bun from the    │
  │     Runtime.{Os}{Arch} project   │
  │     (extracted from .zip, +x)    │
  │                                  │
  │  BundleRuntime target, before    │
  │  every build:                    │
  │  └─ "$(_BunPath)" build boot.ts  │
  │     --outfile wwwroot/runtime.js │
  └──────────────────────────────────┘
         │
         ▼
  wwwroot/runtime.js  ──── the ONE bundle: embedded in Server.dll and served at
         │                 /_equantic/runtime/<set hash>/runtime.js, and the file a source-tree build
         │                 copies beside an app's modules
         ▼
  ┌──────────────────────────────────┐
  │  dotnet pack                     │
  │  (every packable project)        │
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
  │  ├─ eQuantic.UI.Code             │
  │  ├─ eQuantic.UI.Components       │
  │  ├─ eQuantic.UI.Charts           │
  │  ├─ eQuantic.UI.Web              │
  │  ├─ eQuantic.UI.Server           │  ◄── the runtime it serves, also as
  │  │  └─ tools/runtime/runtime.js  │      a file for the SDK to copy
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
  ┌────────────────────────────────────────┐
  │  dotnet build                          │
  │                                        │
  │  wwwroot/_equantic/** is not Content:  │
  │  this build writes it (step 11)        │
  │                                        │
  │  In the order the targets run:         │
  │                                        │
  │  1. EqVectors                    │  (when Assets/ exists)
  │     └─ eqicon: *.svg → C#, before the  │
  │        compile reads it                │
  │                                        │
  │  2. CoreCompile                        │
  │     └─ the app's C#, .NET's own target │
  │                                        │
  │  3. ResolveBunZipPath                  │
  │     └─ $(PkgeQuantic_UI_Runtime_       │
  │        OsxArm64)/tools/bun/*.zip       │
  │                                        │
  │  4. EnsureBunExtracted                 │
  │     └─ UnpackProgram: into the         │
  │        user's cache, under the zip's   │
  │        SHA-256, never beside the zip   │
  │                                        │
  │  5. ResolveBunPath                     │
  │     └─ Defines $(BunPath)              │
  │                                        │
  │  6. InstallBunPackages                 │
  │     ├─ <BunPackage> → bun add          │
  │     └─ Symlink node_modules            │
  │                                        │
  │  7. EqRequireCompiler            │
  │     └─ eqc missing → EQ4002            │
  │                                        │
  │  8. EqCompile                  │
  │     └─ arguments, one a line, in       │
  │        obj/…/equantic.eqc.rsp          │
  │     └─ dotnet eqc.dll                  │
  │        @obj/…/equantic.eqc.rsp         │
  │                                        │
  │  9. EqCopyRuntime                │  ◄── runtime.js deployment
  │     └─ the served runtime.js,          │
  │        from the Server package,        │
  │        to wwwroot/_equantic/           │
  │                                        │
  │ 10. EqWebAppIcon                 │  (when an AppIcon is declared)
  │     └─ eqicon →                        │
  │        wwwroot/_equantic/icons         │
  │                                        │
  │ 11. _EqOutputAsStaticWebAssets   │  ◄── the static web assets hook
  │     └─ wwwroot/_equantic/ as 8 to 10   │
  │        wrote it, maps left out,        │
  │        defined as static web assets    │
  │                                        │
  │  then the static web assets pipeline   │
  │  compresses them and writes the        │
  │  manifests: this build's files         │
  └────────────────────────────────────────┘
         │
         ▼
  wwwroot/_equantic/
  ├─ runtime.js (the Server's bundle, byte for byte)
  ├─ *.js (compiled components, and the chunks they share)
  └─ *.js.map (Debug only, by default)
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
| **Runtime** (`-t:TestRuntime`) | `eQuantic.UI.Runtime.{Os}{Arch}/tools/bun/` (source tree)        |
| **Server** (package build)    | `eQuantic.UI.Runtime.{Os}{Arch}/tools/bun/` (source tree)         |
| **SDK** (consumer)            | `$(PkgeQuantic_UI_Runtime_{Os}{Arch})/tools/bun/` (NuGet cache)   |
| **SDK** (source tree)         | `eQuantic.UI.Runtime.{Os}{Arch}/tools/bun/` beside the SDK's own files |

Every one of them runs the program its zip holds from the user's cache: `~/Library/Caches/eQuantic` on
macOS, `$XDG_CACHE_HOME/eQuantic` (or `~/.cache/eQuantic`) on Linux, `%LOCALAPPDATA%\eQuantic\Cache` on
Windows, in a folder named by the zip's SHA-256 (`ProgramArchive`, in `eQuantic.UI.Sdk.Tasks`, which the
conformance harness asks too). Nothing is written beside the zip, so a package cache may be read-only,
baked into an image or shared on a volume, and a zip that moves to another version is unpacked
again instead of being shadowed by the Bun an older one left. The folder appears in one rename,
whole, so two builds starting together on a clean cache leave one. In a source tree the path is one
command away: `dotnet msbuild -restore src/eQuantic.UI.Runtime -t:ResolveEmbeddedBun -getProperty:_BunPath`.

## Consumer Requirements

The consumer only needs:

- .NET SDK 10.0
- `dotnet restore` + `dotnet build`

**No Node.js, npm, or global Bun installation required.**

## A class library shared by a solution's projects

*Since 0.2.0-preview.62*

An app that outgrows one project shares code through a class library: its brand's tokens, a record, a
component two apps place. The app references the library with a `ProjectReference` and writes nothing
else about it.

```xml
<Project Sdk="eQuantic.UI.Sdk">
    <ItemGroup>
        <ProjectReference Include="../Shop.Common/Shop.Common.csproj" />
    </ItemGroup>
</Project>
```

What a page USES of the library reaches the browser, as the app's own types do:

| The page                                     | The bundle holds                                                                |
| -------------------------------------------- | ------------------------------------------------------------------------------- |
| reads `Palette.Cobalt`, a static member      | a module `Palette`                                                              |
| runs `new Cursor(3)`, a record               | a module `Cursor`, equal by value there too                                     |
| places `new Wordmark()`, a component         | a module `Wordmark`, rendered on the server and rebuilt at hydration            |
| is answered a `Receipt` by a Server Action   | the record's own twin, which reads a `long`, a date and a `Guid` as what they are |

A type those types name crosses with them, in whichever project it is declared. A record of a `Domain`
project that the library references and the app does not is a module too.

The library's own code reads the projects the library references as the C# compiler reads them, whatever
it reads of them: a constant, or a type it uses only inside a method. Which project references which is
taken from what restore wrote for the app, and the assemblies cannot say it: a constant is copied into the
code that reads it, so a library that reads only a constant of a project names no reference to that
project.

**The build reads what the C# compiler compiled** (*Since 0.2.0-preview.69*). For the app and for each
project it references, eqc is handed the project's `Compile` items and its `DefineConstants` as MSBuild
evaluated them, the implicit symbols of its target framework among them. A file the project removes with
`<Compile Remove>` is no module, a file it links from outside its folder is one, `#if DEBUG` takes the
branch the configuration builds, in each project by its own symbols, and a Release build reads its own
generated usings, not a Debug build's beside them.

**Only what the browser code reaches is compiled.** The build writes the app's own types and follows what
they import, until no import is unmet. A class of the library that no page names is never compiled for the
browser, so a Domain or a Persistence project costs what the pages use of it and reports nothing,
whatever else it holds. A Server Action's body does not cross, and neither does a method marked
`[ServerOnly]`, so both name the library's server code freely: a Server Action that maps the Domain's
`Order` into the app's own `Order` reaches the app's and nothing of the Domain. A name the build writes
nothing for reaches nothing either: one inside `nameof`, one in an attribute, and a constant, which is
written as its value.

A reached type is held to the rules the app's own types are held to:

- What a browser cannot run is refused at the library's OWN file, with the diagnostic the same code
  raises in the app. A class that reads a file is `EQ2112`.
- A type or a member marked `[ServerOnly]` is refused where the page names it (`EQ2010`), and so is a
  call through the interface member such a method implements or the method it overrides, a library's
  own call included when the app fulfils that contract on the server.
- A module is named for its type, so two REACHED types of one name are refused, naming both files
  (`EQ1005`). A type nothing reaches collides with nothing.

A record of a referenced project that a Server Action answers has the whole record as its twin, as an
app's own record has, so a method of it that a browser cannot run fails the build at that method, though
no page calls it. Until one member can be left out of a twin
([#826](https://github.com/eQuantic/equantic-ui/issues/826)), keep that method out of the type the page
reads: an extension method in a class of its own is called the same way.

Each project keeps its own C# scope: a library's `global using` directives and its internal types are
its own, and the app's are the app's. An internal type the library opens to the app with
`InternalsVisibleTo` crosses as a public one does. That declaration names the app's ASSEMBLY, and the
build knows the app by the name its project evaluates to, so an app whose project file sets
`<AssemblyName>` apart from its own name is the friend the library named.

### What a base of it loads

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class BundleHydration" src="src/eQuantic.UI.Server" -->

A component of the app may derive from a class of the library that loads its data on the server, and a page may place a
component of the library that does. What either loaded is in the browser as it was on the server, a private field of the
library's included, and neither project writes anything for it:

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

The build writes what such a component carries in `_equantic/hydration.json`, beside its module, and the server reads it
there. `dotnet publish` takes it with the rest of the folder, and a server that does not find it says in its log which
component and which base are left without their data.

The library's component is held to the rules the app's is held to, at the library's own file: a server value the build
cannot follow is [`EQ2114`](Diagnostics), and an object each side makes for itself, filled in on the server, is
[`EQ2117`](Diagnostics). A type of a package that ships no source cannot be a base: nothing writes it for the browser, so
a component or a record that derives from one is [`EQ2004`](Diagnostics), and so is any other class that does, where the
browser's code names it. A class only the server uses builds. Reference the project the base is written in.

### Its icons

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="IsInlinedGlyph" src="src/eQuantic.UI.Compiler" -->

A component of the library may draw a glyph of an icon pack, and the bundle holds that glyph's data where the
library names it, as in the app's own pages. It is so whether the app references the pack itself or only the
library does.

### Its strings

A component of the library reads its strings from the library's own `.resx`. The app's catalogs hold the
keys it read, in every culture the library has a `.resx` for, and no other key of that catalogue. The
app and the library may each have a `Strings` with a `Title`: each read shows its own project's text.

### Writing the library

The library is an ordinary .NET project. One that holds components references the component library, at
the version the app's SDK has, and brings the factories into scope:

```xml
<Project Sdk="Microsoft.NET.Sdk">
    <ItemGroup>
        <!-- A plain .NET project: no eQuantic target fills a version here, so it states the one its app's SDK has -->
        <PackageReference Include="eQuantic.UI.Components" Version="(the SDK's version)" />
        <Using Include="eQuantic.UI.Components.UI" Static="true" />
    </ItemGroup>
</Project>
```

A project that holds no component, a Domain, references nothing of eQuantic.UI.

### What is not there yet

- A `[Page]` or a `[ServerAction]` declared in the library
  ([#819](https://github.com/eQuantic/equantic-ui/issues/819)).
- What a source generator writes in the library does not reach the build
  ([#820](https://github.com/eQuantic/equantic-ui/issues/820)).
- A static of a PACKAGE's type, which the build has no source for, is refused where a page reads, calls
  or constructs it (`EQ2004`): read it in a `[ServerAction]`, or reference the project it is written in.

`samples/SharedLibrary` is this section as three projects: a web app, the library it references and the
project that library references.

## Developing the framework: no packages at all

A build from the repository's own tree — the samples, a scaffold under test — never goes
through a package. (The website is NOT one of these: `equantic-web` consumes released
packages through `global.json`, like any other consumer. The section after next is how a repo
outside this tree gets the no-package loop anyway.) `Sdk.props` sees the source tree beside it and swaps every `PackageReference` for
a `ProjectReference`; `Sdk.targets` runs the `eqc` and `eqicon` the graph just built, and copies
`runtime.js` from `src/eQuantic.UI.Server/wwwroot/runtime.js`, which the Server project's
`BundleRuntime` writes before every build of the Server. There is no local feed to fill, no cache to
clear, and no pack step between an edit and the sample that shows it:

```bash
dotnet build samples/DefaultUIDashboard
```

The mechanism — `_EqSourceTree` and the tool edges — is described in
[Package Architecture](PackageArchitecture#development-scenario-source-tree). The section below is
for the OTHER question: does the change survive the real consumer path?

### The language the framework is written in

The framework's own projects (the ones directly in `src/` and `tests/`) are written in C# 15 on .NET 10.
Restore brings the compiler, `Microsoft.Net.Compilers.Toolset` 5.9.0, so a contributor installs nothing
and `global.json` stays where it is. Its `LangVersion` is `preview`, because 5.9.0 does not know `15` yet,
and the .NET 11 compiler (5.12.0) does not load on the .NET 10 SDK's MSBuild. A project that declares a
`union` or a `closed` type sets `<EqCSharp15Types>true</EqCSharp15Types>`, which compiles the three
types the language asks of the runtime into it, internal.

None of it reaches an app. The samples and the templates build with the .NET SDK's own compiler and
C# 14, the packages depend on no compiler, and no type an app can see is a union or a closed type: a test
reads the shipped assemblies and fails on one.
An IDE whose own Roslyn is older may underline the new syntax in the framework's source while the build
passes.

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
<!-- EqDev.props — the one definition, read by the head AND by Directory.Build.props -->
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
<!-- The HEAD: a bare <Project>, because the Sdk attribute cannot carry a Condition -->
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
<!-- Every LIBRARY that references eQuantic.UI forks the same way -->
<Project Sdk="Microsoft.NET.Sdk">
    <ItemGroup Condition="'$(EqDevRoot)' == ''">
        <!-- A plain .NET project: no eQuantic target fills a version here, so it states the one its app's SDK has -->
        <PackageReference Include="eQuantic.UI.Primitives" Version="(the SDK's version)" />
    </ItemGroup>
    <ItemGroup Condition="'$(EqDevRoot)' != ''">
        <ProjectReference Include="$(EqDevRoot)/src/eQuantic.UI.Primitives/eQuantic.UI.Primitives.csproj" />
    </ItemGroup>
</Project>
```

Check it took, rather than assuming — the failure is silent:

```bash
dotnet msbuild src/App/App.csproj -getProperty:_EqSourceTree          # true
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
already has. `EqClearCache` lives in the framework's `Directory.Build.targets`, so run it from
that checkout (it reaches every project through the solution); it removes every `equantic.*` package
from the NuGet cache reactively:

```bash
dotnet msbuild -t:EqClearCache
```

```bash
dotnet restore --force
```

Headless proof for a native app, no window needed: `--Eq:Photon:ScreenshotPath out.png`.

## Key Files

| File                  | Responsibility                                                   |
| --------------------- | ---------------------------------------------------------------- |
| `Sdk/Sdk.props`       | Adds the framework packages — or, beside a source tree, the framework PROJECTS and the two tool edges (`_EqSourceTree`) |
| `Sdk/Sdk.targets`     | Finds the tools (`_EqSourceTree`: the tree's build or the package's `tools/`), resolves Bun, installs `<BunPackage>` items, compiles components (with the source maps `EqSourceMaps` asks for, and none in a publish), copies runtime.js, writes vectors and the app icon, defines its output folder as static web assets; fails by name when a tool is missing (EQ4001, EQ4002) |
| `Runtime.csproj`      | The runtime's TypeScript and its proof: `-t:TestRuntime` runs `bun install --frozen-lockfile`, `tsc` and `vitest run` through the embedded bun. It bundles nothing and is not packed (`IsPackable=false`) |
| `Server.csproj`       | The runtime's one writer: bundles `boot.ts` → `wwwroot/runtime.js` before every build, embeds it (served at `/_equantic/runtime/<set hash>/runtime.js`) and packs the same file as `tools/runtime/runtime.js` |
| `Runtime.{Os}{Arch}.csproj` | Packages the zipped Bun executable for one OS and architecture |
| `Sdk.csproj`          | Packs `Sdk/`, and collects `eqc` and `eqicon` into `tools/net10.0/` from the tool projects it references as edges |

## MSBuild Targets (Execution Order)

### In SDK (consumer)

In the order they run in a `dotnet build`:

1. **EqRequireIconTool** / **EqVectors** - When `Assets/` exists, before the C# compile: fails with `EQ4001` if `eqicon.dll` is missing, otherwise writes `Assets/**/*.svg` as `Vectors.g.cs`
2. **CoreCompile** - The app's C# compile, the .NET SDK's own target; everything below runs after it
3. **ResolveBunZipPath** - Finds the Bun .zip in the NuGet cache (or beside the SDK in a source tree)
4. **EnsureBunExtracted** - Unpacks the executable into the user's cache, in a folder named by the zip's SHA-256, never beside the zip (`UnpackProgram`)
5. **ResolveBunPath** - Defines `$(BunPath)` for later use
6. **InstallBunPackages** - Installs `<BunPackage>` items via `bun add` (see [BunPackage](BunPackage))
7. **EqRequireCompiler** - Fails with `EQ4002` when `eqc.dll` is not where `EqcCliPath` says
8. **EqCompile** - Transpiles C# → TypeScript → JavaScript
9. **EqCopyRuntime** - Copies the served runtime.js from the Server package (beside a source tree, the Server project's `wwwroot/runtime.js`) to wwwroot/\_equantic/, and deletes an `equantic.css` an earlier SDK left there
10. **EqWebAppIcon** - When an app icon is declared: writes the icon sizes, the tab's `favicon.ico` and the web manifest
11. **_EqOutputAsStaticWebAssets** - Defines `wwwroot/_equantic/` as static web assets from what 8 to 10 wrote, the maps left out

Steps 3 to 10 run where they do because of the last one. `_EqOutputAsStaticWebAssets` hangs on
`$(GenerateComputedBuildStaticWebAssetsDependsOn)`, the static web assets pipeline's own hook for
assets a build generates, which runs after `CoreCompile` and before the pipeline resolves its inputs,
and it depends on the compiler, the runtime copy and the app icon. `EqCompile` still declares
`BeforeTargets="Build"`, and by then it has already run.

The folder is not `Content` for the same reason. The pipeline registers what `wwwroot/` holds while the
project evaluates, and the build then rewrites this folder: a file registered and then deleted would
fail the next publish's compression, and that is every map a Release build removes, and every shared
chunk bun renames when a component two pages share changes, in the most ordinary sequence there is:
edit, then publish. Defined from disk once its writers have run, the folder reaches the compression, the
manifests and the publish as this build wrote it, and only that. A `--no-build` publish loads the
build's manifest instead, so it carries the files the last build wrote. With
`EqEnableCompilation=false` neither half applies, and the folder's files stay ordinary
`Content`.

### In SDK (consumer publish)

1. **_EqKeepSourceMapsOutOfPublish** - After `ComputeResolvedFilesToPublishList`: takes every `.map` under `wwwroot/_equantic/` out of `ResolvedFileToPublish`, whatever `EqSourceMaps` says. The maps are not among the web assets above either, so this is the second line

### In Runtime (`-t:TestRuntime`)

1. **ResolveBunForRuntime** - Finds the embedded Bun in the source tree
2. **TestRuntime** - `bun install --frozen-lockfile`, then `tsc` and `vitest run`. Nothing is bundled here

### In Server (package build)

1. **ResolveBunForServer** - Finds the embedded Bun in the source tree
2. **BundleRuntime** - Compiles boot.ts → wwwroot/runtime.js, before every build
3. **CollectServedRuntime** - At pack time, puts the wwwroot/runtime.js the build wrote under tools/runtime/runtime.js, and never bundles again

## Package Architecture & Self-Containment

eQuantic.UI follows a **self-contained package architecture** where each package manages its own artifacts. The SDK acts as an orchestrator, referencing other packages via NuGet's `$(Pkg*)` properties.

### Architecture Principles

**Before (Problematic):**

```
SDK Package ❌
├─ Embedded runtime.js (copied from Server)
└─ Embedded *.cs files (copied from Components)
```

Problems: tight coupling, version conflicts, artifact duplication

**After (Correct):**

```
Server Package ✅
└─ tools/runtime/runtime.js (the runtime it serves, as a file)

Components Package ✅
└─ tools/strings/*.resx (the strings the components speak)

SDK Package ✅
└─ References other packages via $(PkgeQuantic_UI_*)
```

Benefits: decoupling, correct versioning, no duplication

### Runtime.js Deployment

**1. Packaging (Development)**

Every build of **eQuantic.UI.Server** writes the bundle, and the compiler embeds it; at pack time a
target collects the same file. A static `<Content Condition="Exists(…)">` would be evaluated before
the bundle exists on a clean build, and the target collects what the build wrote without bundling
again, so a pack with no build cannot write a second bundle after the embed:

```xml
<!-- eQuantic.UI.Server.csproj -->
<PropertyGroup>
  <TargetsForTfmSpecificContentInPackage>$(TargetsForTfmSpecificContentInPackage);CollectServedRuntime</TargetsForTfmSpecificContentInPackage>
</PropertyGroup>

<ItemGroup>
  <!-- a BUILD OUTPUT, never a committed file -->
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

The package that serves the runtime is the one that ships it, so what an app is served and what its
build copies are one file.

**2. Deployment (Consumer Build)**

During `dotnet build`, the SDK's **EqCopyRuntime** target executes:

```xml
<!-- Sdk/Sdk.targets -->
<Target Name="EqCopyRuntime" AfterTargets="EqCompile"
        Condition="'$(EqEnableCompilation)' == 'true'">
  <PropertyGroup>
    <!-- The Server package's file, via NuGet property -->
    <_RuntimeSourcePath Condition="'$(PkgeQuantic_UI_Server)' != ''">$(PkgeQuantic_UI_Server)/tools/runtime/runtime.js</_RuntimeSourcePath>

    <!-- Beside a source tree: the Server project's own build output -->
    <_RuntimeSourcePath
        Condition="'$(_RuntimeSourcePath)' == '' And Exists('$(MSBuildThisFileDirectory)../../eQuantic.UI.Server/wwwroot/runtime.js')">$(MSBuildThisFileDirectory)../../eQuantic.UI.Server/wwwroot/runtime.js</_RuntimeSourcePath>

    <_RuntimeDestPath>$(MSBuildProjectDirectory)/$(EqOutputPath)runtime.js</_RuntimeDestPath>
  </PropertyGroup>

  <Error Text="eQuantic.UI: the served runtime was not found. It ships inside the eQuantic.UI.Server package (version $(_EqVersion)) at tools/runtime/runtime.js; try 'dotnet restore --force'."
         Condition="'$(_RuntimeSourcePath)' == '' Or !Exists('$(_RuntimeSourcePath)')" />

  <Copy SourceFiles="$(_RuntimeSourcePath)" DestinationFiles="$(_RuntimeDestPath)" SkipUnchangedFiles="true" />
  <!-- the base stylesheet an earlier SDK copied here, which no page linked -->
  <Delete Files="$(MSBuildProjectDirectory)/$(EqOutputPath)equantic.css" />
</Target>
```

A running app never reads this copy: the Server answers `/_equantic/runtime/<set hash>/runtime.js` with the bundle it
embeds, ahead of the static files. The copy is for the tools that load an app's modules outside a
server (the VS Code preview reads `wwwroot/_equantic/runtime/<set hash>/runtime.js`), which is why it is that bundle,
byte for byte.

### The components' strings

**1. Packaging (Development)**

During `dotnet pack` of **eQuantic.UI.Components**:

```xml
<!-- eQuantic.UI.Components.csproj -->
<ItemGroup>
  <Content Include="SdkResources*.resx" PackagePath="tools\strings\" />
</ItemGroup>
```

The Components package embeds the text its components speak, and no source: an app's build reads the types from the assembly.

**2. Compilation (Consumer Build)**

During `dotnet build`, the SDK's **EqCompile** target executes:

```xml
<!-- Sdk/Sdk.targets -->
<Target Name="EqCompile" BeforeTargets="Build"
        DependsOnTargets="ResolveReferences;FindReferenceAssembliesForReferences;GenerateGlobalUsings">
  <PropertyGroup>
    <!-- The Components package, via NuGet property -->
    <_EqcLibraryStringsDir Condition="'$(PkgeQuantic_UI_Components)' != ''">$(PkgeQuantic_UI_Components)/tools/strings</_EqcLibraryStringsDir>

    <!-- Fallback to source tree (development only) -->
    <_DevComponentsDir>$(MSBuildThisFileDirectory)../../eQuantic.UI.Components</_DevComponentsDir>
    <_EqcLibraryStringsDir
        Condition="'$(_EqcLibraryStringsDir)' == '' And Exists('$(_DevComponentsDir)')">$(_DevComponentsDir)</_EqcLibraryStringsDir>
  </PropertyGroup>

  <Error Text="eQuantic.UI: the component library's strings were not found. They ship inside the eQuantic.UI.Components package (version $(_EqVersion)) at tools/strings/; try 'dotnet restore --force'."
         Condition="'$(_EqcLibraryStringsDir)' == '' Or !Exists('$(_EqcLibraryStringsDir)')" />

  <!-- What eqc is handed is a file, one argument a line, among them the exact assemblies csc
       compiles against (refs), so eqc's semantic model matches the real build -->
  <WriteLinesToFile File="$(_EqcArgumentsPath)" Lines="@(_EqcArgument->'%(Value)')" Overwrite="true" />
  <!-- Two arguments: the compiler, and that file by its full path -->
  <RunProgram Program="dotnet" Arguments="@(_EqcStartArgument)" />
</Target>
```

In `Sdk.targets` this is three targets, chained: what eqc reads (the app's folder, the library's strings and the lists of the
references, the icon packs and the referenced projects), the response file, and eqc itself. eqc is
started with `RunProgram`, the task the SDK starts every program with: the compiler and the response
file by its full path, as a list of arguments, with no shell between the build and the program.
MSBuild's own `Exec` writes its command into a script a shell reads first, and that shell reads an
assembly name `Cash$Flow` as `Cash`. So a name or a folder holding a `$`, a backtick or a quote, single
or double, reaches eqc as it is, and bun after it, which eqc hands each path as an argument of its own
(*Since 0.2.0-preview.62*).

The same holds for every other program the two SDKs start: bun's `chmod` and `bun add`, `eqicon`, `git`
in a source tree, and on macOS `codesign`, `ditto`, `notarytool`, `stapler` and `hdiutil`. An argument
is an item whose `Value` metadata holds the text, after its `Option` metadata when it names one, so
MSBuild neither splits it at a semicolon nor expands a wildcard in it. The tasks ship inside the SDK
packages, under `tools/netstandard2.0/`, and a program that fails without an error of its own is
`EQ4004`, naming the arguments it was started with.

`BeforeTargets="Build"` is the latest the target can run. In a build it runs earlier, right after
`CoreCompile`, because the target that defines the output folder as static web assets depends on it
(see the execution order above).

### Key Architectural Benefits

- **Decoupling**: SDK doesn't embed artifacts from other packages
- **Correct Versioning**: the SDK reads the artifacts of whatever version NuGet resolved — it never carries a copy that can disagree with the installed package
- **No Duplication**: Each artifact exists only in its source package
- **Flexibility**: Packages evolve independently without tight coupling
- **Clear Interface**: SDK references packages via well-defined NuGet properties (`$(Pkg*)`)
- **Development Fallback**: Source tree paths work for framework development

### The runtime's core and the dev runtime

*Since **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="runtime.modules.json" src="src/eQuantic.UI.Server" -->

A page reaches the runtime as one bare module, `@equantic/runtime`, which the shell's import map points at
`/_equantic/runtime/<set hash>/runtime.js`. That file is the entry of the CORE, and the core is the entry and the chunks
it imports statically, which the browser fetches with it; how the set is built is in the section below. A second entry,
`runtime.dev.js`, is the same core with the dev loop (the error overlay and the capture of a page's fields around a hot
reload), written from `boot.dev.ts` by the same build; the server's import map names it instead in Development and under
hot reload, so a production page loads no byte of the dev loop. Both entries import the same core chunks, so the loop
reads the runtime's own classes and `instanceof` answers true.

**What the core is held to**

- **What a page loads first**: the core, and none of the component library, whose modules come with the page that reaches them. [Performance](Performance) has the core measured at each step since 0.2.0-preview.80 and what each page of the dashboard sample downloads.
- **Size**: a budget, not a number quoted here. `ServedRuntimeBudgetTests` gzips each file of the core as the Server embeds it (`CompressionLevel.SmallestSize`), adds them up and compares the sum with the record in `tests/eQuantic.UI.Server.Tests/Budgets/served-runtime.json`: growth past 1% fails, and so does a shrink past 5%, which locks a win in. A change past either writes its own delta beside the base, `Budgets/served-runtime/<branch>.json`, with `EQ_UPDATE_RUNTIME_BUDGET=1` and `EQ_RUNTIME_BOUGHT` saying what the bytes bought, and a release folds the deltas into the base (`./scripts/fold-runtime-budget.sh`), so two pull requests never rewrite one number

The page modules are the opposite case. eqc runs bun with `--splitting`, so what two or more modules
share is a chunk named after one of them with a hash (`NotFoundScreen-<hash>.js` in the
dashboard sample is its console shell, not a second type of that name), and it loads once, with the
first page that needs it. Their sizes are reported rather than gated, since a page module is the
app's own code: CI writes each one's size, raw and gzipped, to the job summary of every pull request.

bun computes that hash from what the chunk holds and from each of its modules' paths, taken from the
folder bun runs in. So eqc runs bun in the project's folder, wherever eqc itself runs, and a chunk
keeps its name from one build to the next as long as what it holds stays the same.

#### Two builds of the Server at once

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="RuntimeSetLock" src="src/eQuantic.UI.Compiler" -->

Two builds of the Server from one checkout, in any two configurations (`dotnet watch` rebuilding Debug beside
`dotnet test -c Release`), write the set one at a time. `eqc runtime-set` holds its scratch folder and `wwwroot/runtime/`
for its whole run, however a build names them, through a link or in another case, and the second build waits, saying
"another build is writing the runtime's set", then finds the set in place. A build that cannot hold them within ten
minutes fails, naming the folder and the process holding it.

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
