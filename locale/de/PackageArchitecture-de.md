# Paketarchitektur

> 🌐 Diese Seite auf: [English](PackageArchitecture) · [Português](PackageArchitecture-pt-BR) · [Español](PackageArchitecture-es) · [Français](PackageArchitecture-fr) · **Deutsch**

Dieses Dokument erklärt die Paketarchitektur von eQuantic.UI und die Prinzipien hinter ihrem eigenständigen Entwurf.

## Kernprinzip: eigenständige Pakete

Jedes eQuantic.UI-Paket ist **eigenständig** und verwaltet seine eigenen Artefakte. Das SDK wirkt als Orchestrator, der die anderen Pakete über die von NuGet selbst erzeugten Eigenschaften referenziert.

### Der Grund für diesen Entwurf

**Das Antipattern, das der Entwurf ablehnt, nämlich das SDK, das Artefakte anderer Pakete einbettet:**

```
eQuantic.UI.Sdk.nupkg ❌
├─ tools/runtime/runtime.js (aus Server kopiert)
└─ tools/StandardComponents/*.cs (aus Components kopiert)
```

**Warum diese Form scheitert:**

- **Enge Kopplung**: Das SDK kennt die Innereien von Server und Components direkt
- **Versionskonflikte**: Der Konsument stellt eine Server-Version wieder her, und das SDK trägt eine Kopie einer anderen
- **Artefakt-Duplikation**: Dieselben Dateien liegen in mehreren Paketen
- **Unflexibel**: Server oder Components lassen sich nicht aktualisieren, ohne das SDK neu zu veröffentlichen

### Die Architektur: eigenständige Pakete

```
eQuantic.UI.Server.nupkg ✅
├─ lib/net10.0/eQuantic.UI.Server.dll (bettet die Runtime ein, die es auf /_equantic/runtime/<set hash>/runtime.js ausliefert)
└─ tools/runtime/runtime.js (dieselben Bytes, damit das SDK sie kopiert)

eQuantic.UI.Components.nupkg ✅
└─ tools/strings/*.resx (die Texte, die die Komponenten sprechen)

eQuantic.UI.Sdk.nupkg ✅
├─ Sdk/Sdk.props   (nimmt von selbst Primitives, Code, Sheet, Components, Charts, Spreadsheets, Web, Server,
│                   das Bun-Paket der Plattform und den Generators-Analyzer auf)
├─ Sdk/Sdk.targets (löst die Artefakte der anderen Pakete über $(Pkg*)-Eigenschaften auf)
├─ tools/net10.0/  (eqc und eqicon, die zwei Build-Werkzeuge, die das SDK ausführt)
└─ tools/netstandard2.0/  (die Tasks, die sie starten, und jedes andere Programm, ohne Shell)
```

**Vorteile:**

- ✅ **Entkopplung**: Jedes Paket besitzt und verwaltet seine Artefakte
- ✅ **Korrekte Versionierung**: Es wird immer die vom Konsumenten installierte Version verwendet
- ✅ **Keine Duplikation**: eine einzige Quelle der Wahrheit je Artefakt
- ✅ **Unabhängige Entwicklung**: Pakete können getrennt aktualisiert werden
- ✅ **Klare Schnittstelle**: Das SDK nutzt klar definierte NuGet-Eigenschaften

## Zuständigkeiten der Pakete

Es gibt kein Paket `eQuantic.UI.Core`: Jeder Teil lebt in der Assembly, der er gehört. Die
DOM-Oberfläche liegt in **Web**, die Kontraktattribute in **Primitives**, Metadaten und Assets in
**Server**, der Zustand der Bildoptimierung in **Images**, und `[Page]` und `[ServerAction]` kommen
mit dem Namespace, den eine Seite für das Vokabular schon importiert.

### eQuantic.UI.Primitives

**Zweck**: das abstrakte Vokabular und die Kontrakte

**Enthält:**

- Das visuelle Vokabular, gegen das eine Komponente geschrieben wird: Knoten, Layout, typisierte Styles, Tokens, Theme
- Die Komponentenbasen, `StatelessComponent` und `StatefulComponent`
- Die Kontraktattribute: `[Page]`, `[ServerAction]`, `[ServerOnly]`, `[Authorize]`, `[AllowAnonymous]`, `[FormModel]`, `[UiFactory]`

**Paketiert:** nur die kompilierte DLL (keine weiteren Artefakte). Null Abhängigkeiten.

### eQuantic.UI.Web

**Zweck**: der Web-Realisierer und die DOM-Notluke

**Enthält:**

- Den Realisierer, der die gemeinsamen Komponenten zu DOM und atomarem CSS absenkt
- Die Notluke: `HtmlElement`, `HtmlNode`, `HtmlStyle`, `DynamicElement`, `IComponent`, `RenderContext`, `ClassBuilder`

**Paketiert:** nur die kompilierte DLL (keine weiteren Artefakte)

### eQuantic.UI.Components

**Zweck**: die Write-once-Komponentenbibliothek (Button, Input, Card usw.), gegen Primitives geschrieben und je Ziel realisiert

**Enthält:**

- Die kompilierte DLL für die Laufzeitnutzung
- **Die Texte der Bibliothek selbst** (`tools/strings/SdkResources*.resx`), das, was ihre Komponenten anzeigen und ansagen, in jeder Kultur, die das SDK liefert

**Paketierung:**

```xml
<!-- eQuantic.UI.Components.csproj -->
<ItemGroup>
  <Content Include="SdkResources*.resx" PackagePath="tools\strings\" />
</ItemGroup>
```

**Warum Texte und kein Quellcode?**

Der Build einer Anwendung schreibt die Kulturkataloge, die der Browser liest, und die Texte der Bibliothek kommen
vollständig hinein: Was sie liest, steht im Satz der Runtime, den ein anderer Build gemacht hat, also sagt keine Seite
der Anwendung, welche davon sie braucht. Der Rest der Bibliothek erreicht den Build ohne seinen Quellcode. Der Compiler
(`eqc.dll`) liest die Definitionen der Komponenten aus dem Assembly, das die Anwendung referenziert, wie csc, und das
JavaScript der Bibliothek wird NICHT je
Anwendung kompiliert: Die transpilierten Module sind Module des Satzes der Runtime, neben dem Kern
`runtime.js`, und eqc leitet die Imports von `using eQuantic.UI.Components` zum Eintrag des Satzes, der jedes hält.

**Nutzung durch das SDK:**

```xml
<!-- Sdk/Sdk.targets, Target EqCompile -->
<_EqcLibraryStringsDir Condition="'$(PkgeQuantic_UI_Components)' != ''">$(PkgeQuantic_UI_Components)/tools/strings</_EqcLibraryStringsDir>

<!-- Dem Compiler in einer Antwortdatei übergeben, ein Argument je Zeile, mit genau den Assemblys,
     gegen die csc kompiliert (refs). eqc wird mit RunProgram gestartet, dem Compiler und dieser
     Datei als Argumentliste, also liest unterwegs keine Shell einen Pfad oder einen Namen -->
<RunProgram Program="dotnet" Arguments="@(_EqcStartArgument)" />
```

### eQuantic.UI.Runtime

**Zweck**: das TypeScript der Browser-Runtime (virtuelles DOM, Reconciler, Zustandsverwaltung) und ihr Beweis

**Paketiert:** nichts. Das Projekt wird nicht gepackt (`IsPackable=false`): Das Bundle, das eine
Anwendung ausführt, schreibt `eQuantic.UI.Server` aus `boot.ts`, das dieses TypeScript importiert,
und jenes Paket trägt es (siehe unten). Was das Projekt ausführt, ist der Beweis der Runtime, über
das eingebettete Bun: `dotnet build src/eQuantic.UI.Runtime -t:TestRuntime` installiert die
Abhängigkeiten aus `bun.lock` wie festgenagelt, prüft die Typen mit `tsc` und lässt vitest einmal
laufen.

### eQuantic.UI.Runtime.{Os}{Arch}

**Zweck**: das eingebettete Bun, ein Paket je Betriebssystem und Architektur: `Osx64`, `OsxArm64`, `Win64`, `WinArm64`, `Linux64`, `LinuxArm64`

**Enthält:**

- Die Bun-Binary, gezippt (`tools/bun/bun-darwin.zip`, `bun-linux.zip` oder `bun.exe.zip`); das SDK entpackt sie in den Cache des Benutzers, nie in den Ordner des Pakets, also darf der Paket-Cache schreibgeschützt sein
- Nichts weiter. Die Pakete deklarieren keine Abhängigkeiten

**Warum getrennte Pakete?**

- `Sdk.props` referenziert genau EINES von ihnen, gewählt über `[MSBuild]::IsOSPlatform` und die `OSArchitecture` der Maschine, also lädt ein Konsument eine Binary herunter, nie sechs
- Klare Trennung zwischen Runtime-Logik und Build-Werkzeugen
- Version und SHA-256 jedes Zips sind in `bun-toolchain.json` festgenagelt und werden von den Tests geprüft. Siehe [Build-Ablauf](BuildFlow-de)

### eQuantic.UI.Server

**Zweck**: die ASP.NET-Core-Integration

**Enthält:**

- Serverseitiges Rendering (SSR)
- Das RPC-System der Server Actions
- Middleware und Routing
- Metadaten (`SeoBuilder`, `MetaTags`, `IHandleMetadata`) und Assets (`IRequireAssets`, `AssetBuilder`)
- Die eingebettete runtime.js, ausgeliefert auf `/_equantic/runtime/<set hash>/runtime.js`
- `tools/runtime/runtime.js`: dieselben Bytes als Datei, damit das SDK sie neben die Module einer Anwendung kopiert

**Hinweis:** Der Server ist der einzige Schreiber der Runtime. Sein Target `BundleRuntime` bündelt
`boot.ts` vor jedem Build in `wwwroot/runtime.js`; der Compiler bettet diese Datei als
**EmbeddedResource** ein, und das ist, was `/_equantic/runtime/<set hash>/runtime.js` beantwortet, und das Pack-Target
`CollectServedRuntime` legt dieselbe Datei nach `tools/runtime/runtime.js`. Die Kopie, die der Build
des Konsumenten verwendet, ist diese Datei, Byte für Byte.

### eQuantic.UI.Generators

**Zweck**: der Source-Generator, der die deklarative Factory-Oberfläche für die Komponenten der ANWENDUNG selbst schreibt

**Enthält:**

- Nur die Generatoren und ihre Analyzer: die Factorys, die Formulare, die Werte, die eine Seite hydratisiert, die Inhaltsrichtlinie, die der Build liest, und die Prüfungen `EQ3106` bis `EQ3108`. `Sdk.props` liefert sie als Analyzer (`PrivateAssets="all"`), sie sind also eine Abhängigkeit zur Build-Zeit, und nichts von ihnen geht mit der Anwendung aus
- Eine Photon-App bekommt die Factorys, die Formulare und dieselben Prüfungen aus `eQuantic.UI.Native.Generators`, aus denselben Dateien kompiliert, also bringt keines der beiden SDKs eine zweite Assembly mit
- Die Factorys lassen sich weglassen mit `<EqGenerateFactorySurface>false</EqGenerateFactorySurface>`. Siehe [Deklarative Oberfläche](DeclarativeSurface-de)

### eQuantic.UI.Sdk

**Zweck**: der Orchestrator des MSBuild-SDK

**Enthält:**

- `Sdk.props` - nimmt von selbst Primitives, Code, Sheet, Components, Charts, Spreadsheets, Web, Server, das Bun-Paket der Plattform und den Generators-Analyzer auf
- `Sdk.targets` - die MSBuild-Targets für die Kompilierung, das Kopieren von runtime.js, den Vektorkatalog und das Icon der Web-Anwendung
- `tools/net10.0/eqc.dll` - die Compiler-Binary (Projekt `eQuantic.Build`)
- `tools/net10.0/eqicon.dll` - das Icon-Werkzeug (Projekt `eQuantic.UI.Native.Build`): `Assets/**/*.svg` → `Vectors.g.cs`, und das Anwendungs-Icon → `wwwroot/_equantic/icons`
- `tools/netstandard2.0/eQuantic.UI.Sdk.Tasks.dll` - die MSBuild-Tasks, mit denen das SDK jedes Programm startet (Projekt `eQuantic.UI.Sdk.Tasks`): `RunProgram`, ein Programm und eine Argumentliste ohne Shell, und `LinkDirectory`, der `node_modules`-Link, den ein `BunPackage` braucht. netstandard2.0 ist das, was jedes MSBuild lädt, das des .NET-SDK und das von Visual Studio (*Seit 0.2.0-preview.62*)

Die zwei Werkzeuge und die Tasks erreichen `tools/` als **Kanten des eigenen Build-Graphen des
SDK-Projekts**: `ProjectReference`-Items mit `ReferenceOutputAssembly="false"` und
`PrivateAssets="All"`, deren Ausgabe das Pack-Target `CollectBuildOutput` einsammelt. Nichts linkt
gegen sie, und das Paket gewinnt keine Abhängigkeit.

**Enthält NICHT:**

- ❌ Runtime-Artefakte (es referenziert das Server-Paket)
- ❌ die Texte der Komponenten (es referenziert das Components-Paket)

**Zuständigkeiten:**

1. **Paketverwaltung**: nimmt die benötigten Pakete über `Sdk.props` von selbst auf
2. **Build-Orchestrierung**: koordiniert Kompilierung, Bündelung und Asset-Erzeugung
3. **Artefaktauflösung**: löst runtime.js und die Komponentenquellen aus ihren Paketen auf
4. **Werkzeuge**: stellt den Compiler (`eqc.dll`) und das Icon-Werkzeug (`eqicon.dll`) bereit

### eQuantic.UI.Sdk.Native

**Zweck**: dasselbe SDK für Geräte (macOS, iOS, Android). Siehe [Photon](Photon-de)

Es beantwortet die zwei Fragen von oben genauso: Die Geschwisterpakete lösen sich auf die Version des
SDK selbst auf, und das Werkzeug, das es ausführt (`eqicon`, für das Anwendungs-Icon, das Bundle,
das Fähigkeiten-Manifest und die Vektor- und Schriftkataloge), ist entweder das, was der Quellbaum gerade gebaut hat, oder das, was das
Paket unter `tools/net10.0/` ausgeliefert hat.

### Eine Quellbibliothek: ein Paket aus Write-once-C#

*Seit **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="class FormulaCalculator" src="src/eQuantic.UI.Sheet.Formulas" -->

**Zweck**: ein optionales Paket, dessen C# MIT jeder App kompiliert wird, sodass eine App, die es nicht referenziert,
nichts dafür zahlt. [`eQuantic.UI.Sheet.Formulas`](Formulas-de) ist das erste; jeder Paketautor kann ein weiteres schreiben.

**Enthält:**

- Die `.cs`-Dateien des Pakets unter `tools/source`
- Eine `EqSourceLibrary.marker` im Stamm von `tools/source`. Sie ist die Erklärung des Pakets selbst, dass sein C# im
  Browser ankommt, und das Pack schreibt hinein, was der Compiler des Pakets kompiliert hat: die `DefineConstants` des
  Projekts und seine Compile-Elemente, ein Pfad je Zeile, und die Dateien, die der Build erzeugt hat. Eine von außerhalb
  des Projekts verknüpfte Datei wird unter `linked/` verpackt
- Die Assembly unter `lib/`, eine gewöhnliche .NET-Referenz für Photon und für den Server

Ein Projekt erklärt sich, indem es eine eigene `EqSourceLibrary.marker` neben seiner Projektdatei hält, und `dotnet pack`
erledigt den Rest; es wird keine MSBuild-Eigenschaft hinzugefügt.

**Wie das SDK es an eqc übergibt:** `Sdk.targets` findet den Marker neben einer referenzierten Assembly, wie es den eines
Icon-Pakets findet (`<Paket>/lib/<tfm>/X.dll` bis `<Paket>/tools/source`), und nimmt das Paket in die Liste der
referenzierten Projekte auf, die es eqc gibt, mit den Quellen, die der Marker nennt. eqc kompiliert es dann, wie es ein
Projekt kompiliert, das die App referenziert: nur was die Seiten erreichen, wird Modul des Bundles der App, jedes mit dem
C#-Geltungsbereich und den Konstanten des Pakets selbst, und ein erreichter Typ, der nicht übergehen kann, wird dort
gemeldet, wo er deklariert ist. Neben einem Quellbaum bleibt eine `ProjectReference` auf ein Projekt des SDK, dessen
Verzeichnis den Marker hält, in dieser Liste, wo jedes andere Projekt des SDK das der Runtime ist. eqc lehnt einen
Marker ab, der eine Datei außerhalb des Pakets nennt.

**Was „die Runtime liefert es" entscheidet:** die Assembly des Typs selbst, vor seinem Namespace.
`eQuantic.UI.Sheet.Formulas` beginnt wie das `eQuantic.UI.Sheet` der Engine, und der Namespace allein hätte seine Typen
aus einer `runtime.js` importiert, die sie nicht hat.

**Ändert sich NICHT:** die ausgelieferte `runtime.js`, Byte für Byte, mit dem Paket und ohne es; und eine App, die das
Paket nicht referenziert, hat keines seiner Module.

#### Das Paket einer Designsprache

*Seit **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="eQuantic.UI.Material.MaterialColorRoles" src="src/eQuantic.UI.Material" -->

[`eQuantic.UI.Material`](DesignSystem-de#die-eigenen-records-eines-themes) trägt seine Quellen auf dieselbe Weise, mit einer `EqSourceLibrary.marker` neben seiner Projektdatei, sodass eine Seite, die seine Records liest (`context.Theme.Value<MaterialColorRoles>()`) oder sein Theme baut (`MaterialTheme.FromSeed(seed)`), den Zwilling genau dessen erhält, was sie erreicht. Das Lesen eines Records eines Pakets, das keine Quellen trägt, ist ein Build-Fehler, der das Paket nennt (EQ2020). **Noch nicht für ein Paket, das außerhalb dieses Repositorys geschrieben wurde:** der Schritt, der die Marker-Datei schreibt und die Quellen packt, gehört diesem Repository, sodass `dotnet pack` ihn für das Paket eines anderen Autors nicht ausführt, bis der Pack-Schritt jedes Projekt erreicht, das das Vokabular referenziert (#2551).

### eQuantic.UI.Lucide / Heroicons / ...

**Zweck**: Icon-Kataloge

**Enthält:**

- Ein generiertes `IconGlyph` je Icon, als Eigenschaft, damit der Trimmer die wegwerfen kann, die niemand nennt: Write-once-Daten, im Web und auf Native gleichermaßen genutzt
- Einen `EqIconPack.marker` in der Quellwurzel. Das SDK entdeckt ein referenziertes Pack an diesem Marker und übergibt seine Quellen eqc als Referenzquellen, sodass eine Glyphe an der Verwendungsstelle eingesetzt wird und kein JavaScript-Modul je Pack ausgeliefert wird
- Kein Registrierungsaufruf: Das Paket zu referenzieren ist die ganze Einrichtung. Siehe [Icons](Icons-de)

### eQuantic.UI.Charts.ChartJs / ApexCharts

**Zweck**: spezialisierte Diagrammkomponenten

**Enthält:**

- Diagramm-Hüllen
- Asset-Deklarationen über `IRequireAssets`
- **Fluent API**: Es registriert sich selbst über die Erweiterungen `UseChartJs()` / `UseApexCharts()` auf `UIOptions`.

### eQuantic.UI.Design

*Seit **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class DesignEngine" src="src/eQuantic.UI.Design" -->

**Zweck**: Die Design-Engine, für einen Editor oder einen Server. Nie eine Abhängigkeit einer App: Keines der beiden SDKs referenziert sie.

**Enthält:**

- Die Sitzung, die den bearbeiteten Puffer gegen das echte Projekt kompiliert, und die Operationen des Design-Protokolls, zusammengesetzt mit `services.AddDesignEngine()`
- `tools/eqphoton/`: der Photon-Renderer, den die Engine pro nativem Frame startet und den `buildTransitive/eQuantic.UI.Design.targets` nach `eqphoton/` neben die Ausgabe des konsumierenden Projekts kopiert
- **Oberflächenklasse `tool`**: Ihre API dient den Werkzeugen des SDK und liegt außerhalb des Kompatibilitätsversprechens, wie die von `eQuantic.UI.Compiler`

## NuGet-Paketeigenschaften

NuGet erzeugt eine `$(Pkg*)`-Eigenschaft für ein installiertes Paket NUR dann, wenn seine
`PackageReference` `GeneratePathProperty="true"` trägt. `Sdk.props` setzt das genau auf den Paketen,
deren INHALT die Targets lesen, nämlich Components, Charts, Spreadsheets, Server und das Bun-Paket der Plattform:

```xml
<!-- Automatisch erzeugt in obj/*.nuget.g.props -->
<PropertyGroup>
  <PkgeQuantic_UI_Components>/Users/name/.nuget/packages/equantic.ui.components/<version></PkgeQuantic_UI_Components>
  <PkgeQuantic_UI_Charts>/Users/name/.nuget/packages/equantic.ui.charts/<version></PkgeQuantic_UI_Charts>
  <PkgeQuantic_UI_Spreadsheets>/Users/name/.nuget/packages/equantic.ui.spreadsheets/<version></PkgeQuantic_UI_Spreadsheets>
  <PkgeQuantic_UI_Server>/Users/name/.nuget/packages/equantic.ui.server/<version></PkgeQuantic_UI_Server>
  <PkgeQuantic_UI_Runtime_OsxArm64>/Users/name/.nuget/packages/equantic.ui.runtime.osxarm64/<version></PkgeQuantic_UI_Runtime_OsxArm64>
</PropertyGroup>
```

**Das SDK nutzt sie, um Artefakte aufzulösen:**

```xml
<!-- Sdk/Sdk.targets -->
<Target Name="EqCopyRuntime">
  <PropertyGroup>
    <_RuntimeSourcePath>$(PkgeQuantic_UI_Server)/tools/runtime/runtime.js</_RuntimeSourcePath>
  </PropertyGroup>
  <Copy SourceFiles="$(_RuntimeSourcePath)" DestinationFiles="..." />
</Target>
```

**Vorteile:**

- ✅ Das SDK muss die Strukturdetails des Pakets nicht kennen
- ✅ Funktioniert mit jeder Paketversion, die der Konsument installiert
- ✅ Automatische Cache-Auflösung durch NuGet
- ✅ Keine hart verdrahteten Pfade

## Versionsverwaltung

### Eine Version

Jedes Paket wird aus EINER Zeile in der `Directory.Build.props` des Repositorys versioniert, und ein
Release-Tag veröffentlicht sie alle in dieser Version. Die aktuelle Nummer wird hier mit Absicht
nicht genannt: Sie ändert sich mit jedem Release, und eine veraltete Nummer in der Dokumentation ist
die Art, wie eine Leserin irregeführt wird. Lesen Sie die Datei.

### Das SDK nagelt seine Geschwister auf seine eigene Version

`Sdk.props` liest die Version aus dem nuspec des installierten SDK-Pakets selbst und fordert jedes
Geschwister in dieser Version an. Der Rückfall ist ein Platzhalter, also scheitert ein Build neben dem
Quellbaum, der kein nuspec hat, nie am Fehlen einer Nummer:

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
  <!-- Der Server trägt die Runtime, die er ausliefert, auch als Datei (tools/runtime/runtime.js). -->
  <PackageReference Include="eQuantic.UI.Server" Version="$(_EqVersion)" IsImplicitlyDefined="true" GeneratePathProperty="true" />
  <!-- dazu das EINE eQuantic.UI.Runtime.{Os}{Arch}-Paket für diese Maschine -->
</ItemGroup>
```

So gibt der Konsument die Version EINMAL an, im `msbuild-sdks`-Eintrag der `global.json`, den das
Template stempelt, und die Geschwister folgen. Das native SDK tut dasselbe mit dem Rückfallwert `*-*`,
damit ein Preview-SDK seine eigenen Preview-Geschwister wiederherstellen kann.

#### Ein optionales Paket übernimmt ebenfalls die Version des SDKs

*Seit **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="_EqApplyImplicitVersions" src="src/eQuantic.UI.Sdk" -->

Eine App referenziert ein optionales Paket allein mit seiner Id, `<PackageReference Include="eQuantic.UI.Lucide" />`,
und das SDK gibt ihm seine eigene Version, wie seinen eigenen Referenzen: ein Target des SDKs, vor dem
Sammeln der Pakete für einen Restore ausgeführt, füllt jede `eQuantic.UI`-Referenz ohne Version und
ergänzt unter Central Package Management das `PackageVersion`, das die App nicht aufgeführt hat.
`_EqVersion` gehört dem SDK selbst und wird nicht mehr von einer App gesetzt: ein Projekt, das noch
`EQuanticUIVersion` setzt, trifft auf [EQ4011](Diagnostics-de). Neben dem Quellbaum des Repositorys gibt
es weder Paket noch Version, daher scheitert dort eine versionslose Referenz auf ein `eQuantic.UI`-Paket
mit [EQ4012](Diagnostics-de), der sagt, stattdessen die Projektreferenz zu schreiben, wie es die Samples
tun.

#### Eine zweite Version lässt den Build scheitern

*Seit **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="EQuanticRequireOneVersion" src="src/eQuantic.UI.Sdk" -->

Eine Referenz, die eine andere Version eines `eQuantic.UI`-Pakets als die des SDKs schreibt (ein
`Version`, ein `VersionOverride` oder ein zentrales `PackageVersion`), scheitert mit
[EQ4010](Diagnostics-de), unter Nennung von Paket, seiner Version und der des SDKs, bevor ein Restore die
Pakete sammelt: Pakete einer Version unter einem SDK einer anderen würden bauen und dann auf Wegen
scheitern, die keine der beiden nennen. Dieselbe Version wird akzeptiert, da sie überflüssig ist. Ein
Projekt, das beide festlegt, entfernt die Version aus seinen Referenzen und ändert sie allein in
`global.json`.

## Entwicklungs- gegen Konsumentenszenario

### Konsumentenszenario (NuGet-Pakete)

```
MeineApp.csproj: <Project Sdk="eQuantic.UI.Sdk">
global.json:     { "msbuild-sdks": { "eQuantic.UI.Sdk": "<version>" } }

dotnet restore
  ↓ Sdk.props: kein Quellbaum daneben → PackageReferences auf $(_EqVersion)
  ↓ NuGet installiert die Pakete in den Cache
~/.nuget/packages/equantic.ui.server/<version>/
~/.nuget/packages/equantic.ui.components/<version>/
  ↓ NuGet erzeugt die $(Pkg*)-Eigenschaften
obj/MeineApp.csproj.nuget.g.props
  ↓ das SDK löst die Artefakte auf
Sdk.targets nutzt $(PkgeQuantic_UI_Server)/tools/runtime/runtime.js
  ↓ und führt die Werkzeuge aus, die es ausgeliefert hat
<Sdk-Paket>/tools/net10.0/eqc.dll, eqicon.dll
```

### Entwicklungsszenario (Quellbaum)

Ein Build aus dem eigenen Baum des Repositorys (die Beispiele, die Website, ein Scaffold im Test)
geht durch KEIN Paket. Dieselben `Sdk.props` und `Sdk.targets` erkennen den Baum neben sich und
schalten auf Projektreferenzen um; es gibt keinen lokalen Feed, keinen Cache zu leeren und keinen
Pack-Schritt zwischen einer Änderung und ihrer Wirkung. `dotnet build samples/DefaultUIDashboard` ist
die ganze Schleife.

Ein Beispiel importiert die zwei Dateien des SDK direkt:

```xml
<!-- samples/DefaultUIDashboard/DefaultUIDashboard.csproj -->
<Project>
    <Import Project="../../src/eQuantic.UI.Sdk/Sdk/Sdk.props" />

    <PropertyGroup>
        <TargetFramework>net10.0</TargetFramework>
    </PropertyGroup>

    <!-- Icon-Packs sind OPT-IN: referenzieren Sie die Sätze, die Sie nutzen. -->
    <ItemGroup>
        <ProjectReference Include="../../src/eQuantic.UI.Lucide/eQuantic.UI.Lucide.csproj" />
    </ItemGroup>

    <Import Project="../../src/eQuantic.UI.Sdk/Sdk/Sdk.targets" />
</Project>
```

`Sdk.props` entscheidet zwischen Paketen und Projekten mit EINER Eigenschaft, und im
Entwicklungsmodus deklariert es zusätzlich die zwei Build-Werkzeuge als Kanten des Build-Graphen:

```xml
<!-- Sdk/Sdk.props -->
<_EqSourceTree Condition="Exists('$(_DevRootDir)eQuantic.UI.Primitives/eQuantic.UI.Primitives.csproj')">true</_EqSourceTree>

<ItemGroup Condition="'$(_EqSourceTree)' == 'true'">
  <!-- Die BUILD-WERKZEUGE, die dieses Projekt ausführt, als Graphkanten: Nichts linkt gegen sie,
       sie müssen nur EXISTIEREN, bevor unsere Targets laufen, und genau das garantiert eine
       Kante. -->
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
  <!-- dazu das EINE eQuantic.UI.Runtime.{Os}{Arch}-Projekt, und eQuantic.UI.Generators als Analyzer -->
</ItemGroup>
```

Warum Kanten und keine `<MSBuild>`-Task inline: Ein Inline-Build führt eine ZWEITE Instanz jedes
Werkzeugprojekts unter eigenen globalen Eigenschaften aus, im Wettlauf mit dem Build der Solution in
dasselbe `bin/`, und ein Target, das das Werkzeug hinter `Exists(eqicon.dll)` ausführt, liest bei
einem kalten Build "nein" und beim zweiten "ja", besteht oder scheitert also nach dem Zufall, wo die
Projekte in der `.sln` stehen. Eine Kante wird von MSBuild selbst
geordnet und serialisiert. `Private="false"` hält Apphost und json einer exe aus dem `bin/` der
Anwendung; `GlobalPropertiesToRemove` verhindert, dass ein Gerätekopf einem einfachen
`net10.0`-Werkzeug sein Framework oder seinen Runtime-Identifier mitgibt.

`Sdk.targets` liest dann dasselbe `_EqSourceTree`, einmal in `Sdk.props` gesetzt, um zu entscheiden, wo die
beiden Werkzeuge liegen und woher die Artefakte kommen, wenn keine `$(Pkg*)`-Eigenschaft gesetzt ist:

```xml
<!-- Sdk/Sdk.targets -->
<_SdkToolsDir>$(MSBuildThisFileDirectory)../tools/net10.0/</_SdkToolsDir>

<!-- Ein Quellbaum führt aus, was seine Kanten gerade gebaut haben; ein Paket führt aus, was es
     unter tools/ ausgeliefert hat. Ein EqcCliPath, den das Projekt nennt, gewinnt über beide. -->
<EqcCliPath Condition="'$(EqcCliPath)' == '' AND '$(_EqSourceTree)' == 'true'">$(MSBuildThisFileDirectory)../../eQuantic.Build/bin/$(Configuration)/net10.0/eqc.dll</EqcCliPath>
<EqcCliPath Condition="'$(EqcCliPath)' == ''">$(_SdkToolsDir)eqc.dll</EqcCliPath>
<_EqIconToolDir Condition="'$(_EqSourceTree)' == 'true'">$(MSBuildThisFileDirectory)../../eQuantic.UI.Native.Build/bin/$(Configuration)/net10.0/</_EqIconToolDir>
<_EqIconToolDir Condition="'$(_EqIconToolDir)' == ''">$(_SdkToolsDir)</_EqIconToolDir>

<!-- Artefakte: zuerst das $(Pkg*) des Pakets, sonst der Baum neben dem SDK -->
<_EqcLibraryStringsDir Condition="'$(_EqcLibraryStringsDir)' == '' And Exists('$(_DevComponentsDir)')">$(_DevComponentsDir)</_EqcLibraryStringsDir>
<_RuntimeSourcePath Condition="'$(_RuntimeSourcePath)' == '' And Exists('$(MSBuildThisFileDirectory)../../eQuantic.UI.Server/wwwroot/runtime.js')">$(MSBuildThisFileDirectory)../../eQuantic.UI.Server/wwwroot/runtime.js</_RuntimeSourcePath>
<BunZipPath Condition="'$(BunZipPath)' == '' and Exists('$(MSBuildThisFileDirectory)../../$(BunRuntimePackageId)/tools/bun/$(_BunZipName)')">$(MSBuildThisFileDirectory)../../$(BunRuntimePackageId)/tools/bun/$(_BunZipName)</BunZipPath>
```

Ein Werkzeug, das ohnehin fehlt, scheitert mit seinem Namen, bevor irgendetwas läuft: `EQ4002` für
eqc, `EQ4001` für eqicon: ein kaputter Graph in einem Quellbaum, ein kaputtes Paket aus NuGet, ein
falscher Pfad unter einem ausdrücklichen `EqcCliPath`. Keiner davon lässt sich dadurch beheben, dass
man zweimal baut. Siehe [Diagnose](Diagnostics-de).

Das Verzeichnis `artifacts/packages`, das die `nuget.config` des Repositorys noch als lokale Quelle
deklariert, ist NICHT Teil dieses Ablaufs: Nichts in einem Build aus dem Quellbaum schreibt dorthin
oder liest daraus. Um eine Änderung über den ECHTEN Konsumentenweg zu prüfen (Pakete, `global.json`,
Restore), nutzen Sie das Rezept für den lokalen Feed in
[Build-Ablauf](BuildFlow-de#ein-unveröffentlichtes-sdk-aus-lokalen-paketen-verbrauchen).

**Vorteile:**

- Wer das Framework entwickelt, arbeitet direkt mit dem Quellcode; eine Änderung ist beim nächsten `dotnet build` sichtbar
- Kein Pack, kein Restore, kein Cache-Schritt zwischen einer Änderung und dem Beispiel, das sie zeigt
- Dieselben `Sdk.props` und `Sdk.targets` funktionieren in beiden Szenarien: Der Konsumentenweg ist nie ein anderer Codeweg, nur eine andere Antwort auf "gibt es einen Baum neben mir?"

## Bewährte Praktiken

### ✅ Tun

1. **Lassen Sie jedes Paket seine eigenen Artefakte verwalten**
   - Server paketiert die runtime.js, die es ausliefert
   - Components paketiert die Texte, die seine Komponenten sprechen

2. **Referenzieren Sie über NuGet-Eigenschaften**
   - Nutzen Sie `$(PkgeQuantic_UI_*)` statt hart verdrahteter Pfade

3. **Sehen Sie Rückfälle für die Entwicklung vor**
   - Erlauben Sie dem SDK, die Artefakte im Quellbaum zu finden, wenn das Framework entwickelt wird

4. **Scheitern Sie mit Namen**
   - Ein fehlendes Werkzeug oder Artefakt ist ein Fehler, der sagt, welches Paket oder welche Kante fehlt, nie eine Warnung und ein Build, der ohne JavaScript weiterläuft

### ❌ Nicht tun

1. **Betten Sie keine Artefakte anderer Pakete ein**
   - Das SDK sollte die runtime.js des Servers NICHT in sich kopieren

2. **Nutzen Sie keine relativen Pfade über Pakete hinweg**
   - Schlecht: `$(MSBuildThisFileDirectory)../../../Server/tools/runtime/`
   - Gut: `$(PkgeQuantic_UI_Server)/tools/runtime/`

3. **Legen Sie kein Werkzeug von Hand neben das SDK**
   - Eine Kopie, die ein früherer Build dort gelassen hat, ist von Bauart veraltet; das SDK führt aus, was seine Kanten gerade gebaut haben, oder was das Paket ausgeliefert hat

4. **Erzeugen Sie keine zyklischen Abhängigkeiten**
   - Pakete sollten einen klaren Abhängigkeitsgraphen haben

## Fehlersuche

### runtime.js nicht gefunden

```
Error: eQuantic.UI: the served runtime was not found. It ships inside the eQuantic.UI.Server package (version …) at tools/runtime/runtime.js; try 'dotnet restore --force'.
```

**Ursache:** `$(PkgeQuantic_UI_Server)` ist leer, und es gibt neben dem SDK keinen Quellbaum, dessen
Server-Projekt `wwwroot/runtime.js` geschrieben hat (diese Datei ist die Build-Ausgabe des Servers)

**Behebung:**

```bash
dotnet restore --force
# Prüfen, ob das Server-Paket die Runtime trägt
ls ~/.nuget/packages/equantic.ui.server/<version>/tools/runtime/
```

### Texte der Komponentenbibliothek nicht gefunden

```
Error: eQuantic.UI: the component library's strings were not found. They ship inside the eQuantic.UI.Components package (version …) at tools/strings/; try 'dotnet restore --force'.
```

**Ursache:** `$(PkgeQuantic_UI_Components)` ist leer und es gibt neben dem SDK keinen Quellbaum

**Behebung:**

```bash
dotnet restore --force
# Prüfen, ob das Components-Paket die Texte hat
ls ~/.nuget/packages/equantic.ui.components/<version>/tools/strings/
```

### EQ4002 / EQ4001: ein Build-Werkzeug fehlt

```
error EQ4002: The eQuantic compiler (eqc) is missing at '…/tools/net10.0/eqc.dll'. …
```

**Ursache:** In einem Quellbaum hat das Projekt des Werkzeugs nicht vor diesem gebaut (ein kaputter
Build-Graph, lesen Sie die Fehler ÜBER diesem); aus einem Paket ist das Paket ohne `tools/net10.0/`
ausgeliefert worden; mit einem ausdrücklichen `EqcCliPath` nennt der Pfad eine Datei, die nicht da
ist

**Behebung:** Keiner davon lässt sich dadurch beheben, dass man zweimal baut. Reparieren Sie den
Graphen, leeren Sie die eQuantic-Pakete aus dem Cache und stellen Sie neu wieder her, oder
korrigieren Sie den Pfad. Siehe [Diagnose](Diagnostics-de)

### Falsche Version im Einsatz

**Symptom:** Der Build nutzt eine alte runtime.js trotz eines neuen Server-Pakets

**Ursache:** Der NuGet-Cache wurde nicht geleert

**Behebung:**

```bash
# Dieses eine Paket aus dem Cache leeren
rm -rf ~/.nuget/packages/equantic.ui.server/<version>

# Restore erzwingen
dotnet restore --force --no-cache
```

Aus dem Framework-Checkout entfernt `dotnet msbuild -t:EqClearCache` alle `equantic.*`-Pakete
auf einmal aus dem Cache.

## Verwandte Dokumentation

- [Build-Ablauf](BuildFlow-de) - die vollständige Build-Pipeline, und das Rezept für den lokalen Feed
- [Runtime](Runtime-de) - die Architektur der Runtime und ihre Verteilung
- [Compiler](Compiler-de) - wie der Compiler von C# nach JS arbeitet
- [Diagnose](Diagnostics-de) - jedes EQxxxx, das SDK und Compiler melden


## Die Runtime ist eine Menge von Modulen (*Since 0.3.0-preview.1*)

`runtime.js` ist der Kern, nicht die ganze Runtime. Das `BundleRuntime` des Servers startet `eqc runtime-set`, das den Kern, die
Entwicklungs-Runtime (`runtime.dev.js`) und die Module, die der Kern nicht trägt (die ganze Komponentenbibliothek, die drei Engines dahinter und die Knotenklassen, deren Lowering aufgeschoben ist), in EINEM bun-Build mit `--splitting` baut: Was zwei davon teilen, ist ein eigener Chunk, und ein Modul hat eine Kopie und einen
Zustand. Es schreibt die Menge nach `wwwroot/runtime/` und die `runtime.modules.json` aus dem, was der Bundler exportiert hat: je Name das Modul,
das ihn exportiert, und den Hash der Menge.

Der Kern ist, was `boot.ts` per statischem Import erreicht, und die Bibliothek hat kein Fass: Eine Seite lädt das Modul einer Komponente, und was nur diese Komponente braucht, wenn ihr Modulgraph die Komponente erreicht, und sonst nie.

- eqc liest dieses Manifest (`--runtime-modules`, von `Sdk.targets` übergeben): Ein Name, den der Kern exportiert, wird aus `@equantic/runtime`
  importiert, ein Name, den ein Einstieg exportiert, aus `@equantic/runtime/<Einstieg>`, und ein Typ, den das Manifest nicht kennt, ist der
  Build-Fehler `EQ0003`.
- Der Server liefert die Menge unter `/_equantic/runtime/<Hash der Menge>/`, unveränderlich und komprimiert, und die Import Map der Seite nennt den
  Kern und das Präfix: `"@equantic/runtime": "/_equantic/runtime/<Hash>/runtime.js"` und `"@equantic/runtime/": "/_equantic/runtime/<Hash>/"`. Der
  Hash stammt aus den Dateien der Menge und ändert sich mit dem SDK, nie mit dem Build der App, also hat ein Modul für die Lebenszeit eines
  Dokuments eine URL, ein Hot Reload eingeschlossen.
- Das Paket liefert die Menge unter `tools/runtime/`, und `EqCopyRuntime` kopiert diesen Ordner nach `wwwroot/_equantic/runtime/`.
- Das Dokument lädt den Graphen seiner Seite vorab. eqc schreibt `wwwroot/_equantic/modules.graph.json` neben das Bundle: für jede Seite
  und das Layout die Module der App, die sie per statischem Import erreicht, und die Module der Menge dahinter, gelesen aus den Graphen der
  Bundler selbst. Der Server schreibt einen `<link rel="modulepreload">` je Modul der Hülle des Kerns (der des Dev-Runtimes, wo die
  Dev-Schleife läuft) und des Graphen der Seite und des Layouts, mit der Nonce der Seite, nach der Import Map. Jeder nennt die URL, unter
  der die Seite das Modul danach importiert, also fordert der Browser den ganzen Graphen auf einmal an, und jedes Modul nur einmal, statt
  ihn Import für Import zu entdecken. Die App schreibt nichts.
