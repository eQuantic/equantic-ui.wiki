# Build-Ablauf von eQuantic.UI

> 🌐 Diese Seite auf: [English](BuildFlow) · [Português](BuildFlow-pt-BR) · [Español](BuildFlow-es) · [Français](BuildFlow-fr) · **Deutsch**

Dieses Dokument beschreibt den Build-Ablauf von eQuantic.UI und zeigt, wie das Framework **null externe Abhängigkeiten** für den Verbraucher hält.

## Visueller Ablauf

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           ENTWICKLUNG (Quellbaum)                           │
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
  │  └─ das eingebettete bun aus dem │
  │     Projekt Runtime.{Os}{Arch}   │
  │     (aus .zip entpackt, +x)      │
  │                                  │
  │  Target BundleRuntime, vor       │
  │  jedem Build:                    │
  │  └─ "$(_BunPath)" build boot.ts  │
  │     --outfile wwwroot/runtime.js │
  └──────────────────────────────────┘
         │
         ▼
  wwwroot/runtime.js  ──── das EINE Bundle: in Server.dll eingebettet und geliefert unter
         │                 /_equantic/runtime/<set hash>/runtime.js, und die Datei, die ein Build aus dem
         │                 Quellbaum neben die Module einer App kopiert
         ▼
  ┌──────────────────────────────────┐
  │  dotnet pack                     │
  │  (jedes packbare Projekt)        │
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
  *.nupkg — bin/Release/ in CI, oder ein lokaler Feed (siehe unten). Die Version kommt aus
  Directory.Build.props (oder dem Release-Tag), nie aus einer Datei im Baum


┌─────────────────────────────────────────────────────────────────────────────┐
│                        VERBRAUCHER (Client-Projekt)                         │
└─────────────────────────────────────────────────────────────────────────────┘

  MyApp.csproj
  └─ <Project Sdk="eQuantic.UI.Sdk">          ← diese Zeile ist die ganze Pipeline
  global.json
  └─ { "msbuild-sdks": { "eQuantic.UI.Sdk": "<version>" } }   ← der EINE Ort der Version
  (kein PackageReference: das SDK fügt seine eigenen hinzu)

         │
         ▼
  ┌──────────────────────────────────┐
  │  dotnet restore                  │
  │                                  │
  │  NuGet installiert die Pakete:   │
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

> **Welches Bun?** Die `src/eQuantic.UI.Runtime/bun-toolchain.json` hält die Version und je einen
> SHA-256 pro Plattform, bei jedem Testlauf geprüft. Die Digests beweisen, dass die committeten
> Bytes die sind, die das Release veröffentlicht hat. Die Version wird geprüft, indem die Binärdatei
> des Hosts entpackt und ausgeführt wird, denn ein Manifest, das niemand mit dem vergleicht, was es beschreibt, entfernt sich davon.
>
> Alle sechs Plattformpakete (`Osx64`, `OsxArm64`, `Win64`, `WinArm64`, `Linux64`, `LinuxArm64`)
> tragen denselben Build. Ein anderes Bun je Architektur ist der Weg zu einem Bundle, das nur auf
> der Maschine einer Person scheitert.
>
> Zum Aktualisieren: ersetze die `.zip`-Dateien, lass die Tests einmal mit
> `EQ_UPDATE_BUN_MANIFEST=1` laufen, und lies den Diff. Eine Version, die sich bewegt hat, mit Digests, die es nicht taten, ist ein Fehler, und umgekehrt auch.

         │
         ▼
  ┌────────────────────────────────────────┐
  │  dotnet build                          │
  │                                        │
  │  wwwroot/_equantic/** ist kein Content:│
  │  dieser Build schreibt es (Schritt 11) │
  │                                        │
  │  In der Reihenfolge des Laufs:         │
  │                                        │
  │  1. EqVectors                    │  (when Assets/ exists)
  │     └─ eqicon: *.svg → C#, bevor der   │
  │           Compiler es liest            │
  │                                        │
  │  2. CoreCompile                        │
  │     └─ das C# der App, .NETs Target    │
  │                                        │
  │  3. ResolveBunZipPath                  │
  │     └─ $(PkgeQuantic_UI_Runtime_       │
  │        OsxArm64)/tools/bun/*.zip       │
  │                                        │
  │  4. EnsureBunExtracted                 │
  │     └─ UnpackProgram: in den Cache     │
  │        des Benutzers, unter dem        │
  │        SHA-256 der Zip, nie daneben    │
  │                                        │
  │  5. ResolveBunPath                     │
  │        └─ Definiert $(BunPath)         │
  │                                        │
  │  6. InstallBunPackages                 │
  │     ├─ <BunPackage> → bun add          │
  │        └─ Verlinkt node_modules        │
  │                                        │
  │  7. EqRequireCompiler            │
  │         └─ eqc fehlt → EQ4002          │
  │                                        │
  │  8. EqCompile                  │
  │    └─ Argumente, eins je Zeile, in     │
  │        obj/…/equantic.eqc.rsp          │
  │     └─ dotnet eqc.dll                  │
  │        @obj/…/equantic.eqc.rsp         │
  │                                        │
  │  9. EqCopyRuntime                │  ◄── runtime.js deployment
  │    └─ die ausgelieferte runtime.js,    │
  │         aus dem Server-Paket,          │
  │        nach wwwroot/_equantic/         │
  │                                        │
  │ 10. EqWebAppIcon                 │  (when an AppIcon is declared)
  │     └─ eqicon →                        │
  │        wwwroot/_equantic/icons         │
  │                                        │
  │ 11. _EqOutputAsStaticWebAssets   │  ◄── the static web assets hook
  │     └─ wwwroot/_equantic/ wie 8 bis 10 │
  │       es schrieben, ohne Karten,       │
  │        als static web assets definiert │
  │                                        │
  │  dann komprimiert die Pipeline der     │
  │  static web assets sie und schreibt    │
  │  die Manifeste dieses Builds           │
  └────────────────────────────────────────┘
         │
         ▼
  wwwroot/_equantic/
  ├─ runtime.js (das Bundle des Servers, Byte für Byte)
  ├─ *.js (kompilierte Komponenten, und die Chunks, die sie teilen)
  └─ *.js.map (nur Debug, standardmäßig)
         │
         ▼
  ┌──────────────────────────────────┐
  │  dotnet run                      │
  │                                  │
  │  Der Server liefert:             │
  │  ├─ runtime.js (aus Server.dll)  │
  │  └─ *.js (aus wwwroot/_equantic) │
  └──────────────────────────────────┘
         │
         ▼
  Der Browser lädt die Anwendung
```

## Bun-Quelle pro Komponente

| Komponente                    | Bun-Quelle                                                        |
| ----------------------------- | ----------------------------------------------------------------- |
| **Runtime** (`-t:TestRuntime`) | `eQuantic.UI.Runtime.{Os}{Arch}/tools/bun/` (Quellbaum)          |
| **Server** (Paket-Build)      | `eQuantic.UI.Runtime.{Os}{Arch}/tools/bun/` (Quellbaum)           |
| **SDK** (Verbraucher)         | `$(PkgeQuantic_UI_Runtime_{Os}{Arch})/tools/bun/` (NuGet-Cache)   |
| **SDK** (Quellbaum)           | `eQuantic.UI.Runtime.{Os}{Arch}/tools/bun/` neben den eigenen Dateien des SDK |

Alle führen das Programm ihrer Zip aus dem Cache des Benutzers aus: `~/Library/Caches/eQuantic` auf macOS,
`$XDG_CACHE_HOME/eQuantic` (oder `~/.cache/eQuantic`) auf Linux, `%LOCALAPPDATA%\eQuantic\Cache` auf Windows,
in einem Ordner, der nach dem SHA-256 der Zip benannt ist (`ProgramArchive` in `eQuantic.UI.Sdk.Tasks`, das auch
der Konformitäts-Harness fragt). Neben die Zip wird nichts geschrieben, also darf ein Paket-Cache schreibgeschützt,
in ein Image eingebacken oder auf einem Volume geteilt sein, und eine Zip, die zu einer anderen Version
wechselt, wird neu entpackt, statt vom Bun einer älteren verdeckt zu werden. Der Ordner erscheint in einem
einzigen Umbenennen, vollständig, sodass zwei Builds, die gleichzeitig auf einem leeren Cache starten, einen
hinterlassen. In einem Quellbaum ist der Pfad einen Befehl entfernt: `dotnet msbuild -restore src/eQuantic.UI.Runtime -t:ResolveEmbeddedBun -getProperty:_BunPath`.

## Voraussetzungen des Verbrauchers

Der Verbraucher braucht nur:

- Das .NET SDK 10.0
- `dotnet restore` + `dotnet build`

**Kein Node.js, kein npm und keine globale Bun-Installation nötig.**

## Eine Klassenbibliothek, die die Projekte einer Lösung teilen

*Seit 0.2.0-preview.62*

Eine App, die einem Projekt entwächst, teilt Code über eine Klassenbibliothek: die Tokens ihrer Marke,
einen Record, eine Komponente, die zwei Apps platzieren. Die App referenziert die Bibliothek mit einem
`ProjectReference` und schreibt nichts weiter über sie.

```xml
<Project Sdk="eQuantic.UI.Sdk">
    <ItemGroup>
        <ProjectReference Include="../Shop.Common/Shop.Common.csproj" />
    </ItemGroup>
</Project>
```

Was eine Seite von der Bibliothek VERWENDET, erreicht den Browser, wie es die eigenen Typen der App
tun:

| Die Seite                                    | Das Bundle enthält                                                              |
| -------------------------------------------- | ------------------------------------------------------------------------------- |
| liest `Palette.Cobalt`, ein statisches Mitglied | ein Modul `Palette`                                                          |
| führt `new Cursor(3)` aus, einen Record      | ein Modul `Cursor`, dort ebenfalls wertgleich                                   |
| platziert `new Wordmark()`, eine Komponente  | ein Modul `Wordmark`, auf dem Server gerendert und bei der Hydration neu gebaut |
| bekommt ein `Receipt` von einer Server Action | den eigenen Zwilling des Records, der ein `long`, ein Datum und ein `Guid` als das liest, was sie sind |

Ein Typ, den diese Typen benennen, geht mit ihnen hinüber, in welchem Projekt er auch deklariert ist.
Ein Record eines `Domain`-Projekts, das die Bibliothek referenziert und die App nicht, ist ebenfalls
ein Modul.

Der eigene Code der Bibliothek liest die Projekte, die die Bibliothek referenziert, wie der
C#-Compiler sie liest, was auch immer er von ihnen liest: eine Konstante, oder einen Typ, den er nur
innerhalb einer Methode verwendet. Welches Projekt welches referenziert, wird dem entnommen, was
restore für die App geschrieben hat, und die Assemblys können es nicht sagen: eine Konstante wird in
den Code kopiert, der sie liest, also benennt eine Bibliothek, die nur eine Konstante eines Projekts
liest, keine Referenz auf dieses Projekt.

**Der Build liest, was der C#-Compiler kompiliert hat** (*Seit 0.2.0-preview.69*). Für die App und für
jedes Projekt, das sie referenziert, erhält eqc die `Compile`-Elemente und das `DefineConstants` des Projekts,
wie MSBuild sie ausgewertet hat, darunter die impliziten Symbole seines Target Frameworks. Eine Datei, die das
Projekt mit `<Compile Remove>` entfernt, ist kein Modul, eine Datei, die es von außerhalb seines Ordners
verlinkt, ist eines, `#if DEBUG` nimmt den Zweig, den die Konfiguration baut, in jedem Projekt nach seinen
eigenen Symbolen, und ein Release-Build liest seine eigenen generierten Usings, nicht die eines Debug-Builds
daneben.

**Nur was der Browser-Code erreicht, wird kompiliert.** Der Build schreibt die eigenen Typen der App
und folgt dem, was sie importieren, bis kein Import unerfüllt bleibt. Eine Klasse der Bibliothek, die
keine Seite benennt, wird nie für den Browser kompiliert, also kostet ein Domain- oder
Persistence-Projekt, was die Seiten davon verwenden, und meldet nichts, was es sonst auch enthält. Der
Körper einer Server Action geht nicht hinüber, und eine mit `[ServerOnly]` markierte Methode auch
nicht, also benennen beide den Servercode der Bibliothek frei: eine Server Action, die den `Order` des
Domain auf den eigenen `Order` der App abbildet, erreicht den der App und nichts vom Domain. Ein Name,
für den der Build nichts schreibt, erreicht ebenfalls nichts: einer in `nameof`, einer in einem
Attribut, und eine Konstante, die als ihr Wert geschrieben wird.

Ein erreichter Typ wird an die Regeln gehalten, an die die eigenen Typen der App gehalten werden:

- Was ein Browser nicht ausführen kann, wird an der EIGENEN Datei der Bibliothek abgelehnt, mit der
  Diagnose, die derselbe Code in der App erhebt. Eine Klasse, die eine Datei liest, ist `EQ2112`.
- Ein Typ oder ein Mitglied mit `[ServerOnly]` wird dort abgelehnt, wo die Seite ihn benennt
  (`EQ2010`), ebenso ein Aufruf über das Schnittstellenmitglied, das eine solche Methode implementiert,
  oder über die Methode, die sie überschreibt, einschließlich des eigenen Aufrufs der Bibliothek, wenn
  die App diesen Vertrag auf dem Server erfüllt.
- Ein Modul wird nach seinem Typ benannt, also werden zwei ERREICHTE Typen eines Namens abgelehnt,
  wobei beide Dateien benannt werden (`EQ1005`). Ein Typ, den nichts erreicht, stößt mit nichts
  zusammen.

Ein Record eines referenzierten Projekts, das eine Server Action beantwortet, hat den ganzen Record als
Zwilling, wie ein eigener Record der App, also bricht eine seiner Methoden, die ein Browser nicht
ausführen kann, den Build an dieser Methode, obwohl keine Seite sie aufruft. Bis ein Mitglied aus einem
Zwilling ausgelassen werden kann ([#826](https://github.com/eQuantic/equantic-ui/issues/826)), halte
diese Methode aus dem Typ heraus, den die Seite liest: eine Erweiterungsmethode in einer eigenen Klasse
wird genauso aufgerufen.

Jedes Projekt behält seinen eigenen C#-Geltungsbereich: die `global using`-Direktiven einer Bibliothek
und ihre internen Typen sind ihre eigenen, und die der App sind die der App. Ein interner Typ, den die
Bibliothek der App mit `InternalsVisibleTo` öffnet, geht hinüber wie ein öffentlicher. Diese
Deklaration benennt die ASSEMBLY der App, und der Build kennt die App unter dem Namen, zu dem ihr
Projekt auswertet, also ist eine App, deren Projektdatei einen `<AssemblyName>` abweichend von ihrem
eigenen Namen setzt, der Freund, den die Bibliothek benannt hat.

### Was eine Basis von ihr lädt

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class BundleHydration" src="src/eQuantic.UI.Server" -->

Eine Komponente der App darf von einer Klasse der Bibliothek ableiten, die ihre Daten auf dem Server lädt, und eine Seite
darf eine Komponente der Bibliothek setzen, die das tut. Was die eine oder die andere geladen hat, ist im Browser, wie es auf
dem Server war, ein privates Feld der Bibliothek eingeschlossen, und keines der beiden Projekte schreibt etwas dafür:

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

Der Build schreibt in `_equantic/hydration.json`, neben ihrem Modul, was eine solche Komponente trägt, und der Server liest
es dort. `dotnet publish` nimmt die Datei mit dem Rest des Ordners mit, und ein Server, der sie nicht findet, nennt in seinem
Log die Komponente und die Basis, die ohne ihre Daten bleiben.

Für die Komponente der Bibliothek gelten die Regeln, die für die der App gelten, in der Datei der Bibliothek selbst: Ein
Serverwert, dem der Build nicht folgen kann, ist [`EQ2114`](Diagnostics-de), und ein Objekt, das jede Seite für sich selbst
erzeugt und das auf dem Server befüllt wird, ist [`EQ2117`](Diagnostics-de). Ein Typ eines Pakets, das keinen Quelltext
mitbringt, kann keine Basis sein: Nichts schreibt ihn für den Browser, also ist eine Komponente oder ein Record, der von ihm
ableitet, [`EQ2004`](Diagnostics-de), und jede andere Klasse, die es tut, ebenso, dort wo der Code des Browsers sie nennt.
Eine Klasse, die nur der Server benutzt, wird gebaut. Referenziere das Projekt, in dem die Basis geschrieben ist.

### Ihre Icons

*Seit **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="IsInlinedGlyph" src="src/eQuantic.UI.Compiler" -->

Eine Komponente der Bibliothek kann eine Glyphe eines Icon-Pakets zeichnen, und das Bundle enthält die Daten dieser
Glyphe dort, wo die Bibliothek sie benennt, wie in den eigenen Seiten der App. Das gilt, ob die App das Paket selbst
referenziert oder nur die Bibliothek.

### Ihre Zeichenketten

Eine Komponente der Bibliothek liest ihre Zeichenketten aus der eigenen `.resx` der Bibliothek. Die
Kataloge der App enthalten die Schlüssel, die sie gelesen hat, in jeder Kultur, für die die Bibliothek
eine `.resx` hat, und keinen anderen Schlüssel dieses Katalogs. Die App und die Bibliothek dürfen je
ein `Strings` mit einem `Title` haben: jedes Lesen zeigt den Text des eigenen Projekts.

### Die Bibliothek schreiben

Die Bibliothek ist ein gewöhnliches .NET-Projekt. Eine, die Komponenten enthält, referenziert die
Komponentenbibliothek in der Version, die das SDK der App hat, und bringt die Fabriken in den
Geltungsbereich:

```xml
<Project Sdk="Microsoft.NET.Sdk">
    <ItemGroup>
        <!-- A plain .NET project: no eQuantic target fills a version here, so it states the one its app's SDK has -->
        <PackageReference Include="eQuantic.UI.Components" Version="(the SDK's version)" />
        <Using Include="eQuantic.UI.Components.UI" Static="true" />
    </ItemGroup>
</Project>
```

Ein Projekt, das keine Komponente enthält, ein Domain, referenziert nichts von eQuantic.UI.

### Was noch nicht da ist

- Ein `[Page]` oder ein `[ServerAction]`, das in der Bibliothek deklariert ist
  ([#819](https://github.com/eQuantic/equantic-ui/issues/819)).
- Was ein Quellgenerator in der Bibliothek schreibt, erreicht den Build nicht
  ([#820](https://github.com/eQuantic/equantic-ui/issues/820)).
- Ein statisches Mitglied eines Typs eines PAKETS, für das der Build keine Quelle hat, wird abgelehnt,
  wo eine Seite es liest, aufruft oder konstruiert (`EQ2004`): lies es in einer `[ServerAction]`, oder
  referenziere das Projekt, in dem es geschrieben ist.

`samples/SharedLibrary` ist dieser Abschnitt als drei Projekte: eine Web-App, die Bibliothek, die sie
referenziert, und das Projekt, das diese Bibliothek referenziert.

## Das Framework entwickeln: überhaupt keine Pakete

Ein Build aus dem eigenen Baum des Repositorys, die Samples, ein Scaffold im Test, geht nie durch ein
Paket. (Die Website ist NICHT eine davon: `equantic-web` verbraucht veröffentlichte Pakete über
`global.json`, wie jeder andere Verbraucher. Der Abschnitt nach dem nächsten ist, wie ein Repository
außerhalb dieses Baums die paketlose Schleife dennoch bekommt.) `Sdk.props` sieht den Quellbaum neben
sich und tauscht jedes `PackageReference` gegen ein `ProjectReference`; `Sdk.targets` führt das `eqc`
und das `eqicon` aus, die der Graph eben gebaut hat, und kopiert `runtime.js` aus
`src/eQuantic.UI.Server/wwwroot/runtime.js`, das das `BundleRuntime` des Server-Projekts vor jedem
Build des Servers schreibt. Es gibt keinen lokalen Feed zu füllen, keinen Cache zu leeren und keinen
Pack-Schritt zwischen einer Änderung und dem Sample, das sie zeigt:

```bash
dotnet build samples/DefaultUIDashboard
```

Der Mechanismus, `_EqSourceTree` und die Werkzeugkanten, ist in
[Paketarchitektur](PackageArchitecture-de#entwicklungsszenario-quellbaum) beschrieben. Der Abschnitt
unten ist für die ANDERE Frage: übersteht die Änderung den echten Weg des Verbrauchers?

### Die Sprache, in der das Framework geschrieben ist

Die Projekte des Frameworks selbst (die direkt in `src/` und `tests/` liegen) sind in C# 15 auf .NET 10
geschrieben. Das Restore bringt den Compiler, `Microsoft.Net.Compilers.Toolset` 5.9.0, sodass niemand,
der beiträgt, etwas installiert, und `global.json` bleibt, wo es ist. Seine `LangVersion` ist `preview`,
weil 5.9.0 `15` noch nicht kennt und der Compiler von .NET 11 (5.12.0) im MSBuild des .NET-10-SDK nicht
lädt. Ein Projekt, das einen `union` oder einen `closed` Typ deklariert, setzt
`<EqCSharp15Types>true</EqCSharp15Types>`, was die drei Typen, die die Sprache von der Laufzeit verlangt,
intern in das Projekt kompiliert.

Nichts davon erreicht eine App. Die Samples und die Vorlagen kompilieren mit dem Compiler des .NET-SDK
selbst und C# 14, die Pakete hängen von keinem Compiler ab, und kein Typ, den eine App sieht, ist ein
Union oder ein closed Typ: Ein Test liest die ausgelieferten Assemblys und schlägt bei einem fehl. Eine IDE mit älterem Roslyn kann die neue
Syntax im Quelltext des Frameworks unterstreichen, während der Build durchläuft.

## Dieselbe Schleife aus EINEM ANDEREN Repository

Eine App, die neben dem SDK entwickelt wird, ein Verbraucher-Repository und kein Sample, will
dasselbe, was die Samples bekommen: das Framework ändern, die App neu bauen, es sehen. Sie kann das
haben, und der Mechanismus ist der, den die Samples schon verwenden, und nichts Neues. `_DevRootDir`
ist relativ zu dem Ort, an dem `Sdk.props` PHYSISCH LIEGT, also setzt ein Import des SDK per Pfad von
irgendwo die Sonde in den Baum und der Entwicklungsmodus schaltet sich ein.

Vier Dinge daran sind nicht erratbar, und jedes wurde gemessen statt erschlossen.

**Der Entwicklungsmodus erreicht nur das Projekt, das das SDK importiert.** In einer Lösung aus einem
Kopf plus Bibliotheken gibt dir das Umschalten des Kopfes allein die schlechtere Hälfte des Geschäfts:
die App LÄUFT gegen deinen Arbeitsbaum, während die Bibliotheken noch gegen das festgenagelte Paket
KOMPILIEREN, also kompilieren die Bibliotheken in dem Moment, in dem du eine API änderst, also genau
dem, wofür die Schleife existiert, sauber, und die App scheitert zur Laufzeit an einem fehlenden
Mitglied. Jedes Projekt, das eQuantic.UI referenziert, muss sich verzweigen.

**Die Eigenschaft muss vor dem Import des SDK gesetzt werden, also ist `Directory.Build.props` für den
Kopf zu spät.** `Directory.Build.props` wird von den eigenen props von `Microsoft.NET.Sdk` importiert,
die das eQuantic-SDK ganz oben importiert: wenn sie gelesen wird, ist der bedingte `<Import>` des
Kopfes schon ausgewertet und übersprungen. Das scheitert IM STILLEN: du bekommst veröffentlichte
Pakete und glaubst, auf dem Baum zu sein, und du findest es heraus, während du etwas anderes
debuggst.

**Eine gemeinsame props-Datei, die sowohl der Kopf als auch `Directory.Build.props` importiert,
braucht einen Wächter**, sonst erhebt MSBuild `MSB4011` für den zweiten Import.

**Der Arm der veröffentlichten Pakete braucht `global.json`.** Ohne dass `msbuild-sdks` eine Version
festnagelt, scheitert der Rückfall mit `MSB4236: The SDK could not be found` und einer Meldung des
Resolvers, die den fehlenden Nagel nicht erwähnt.

Die ganze Gestalt, vier Dateien:

```xml
<!-- EqDev.props — die eine Definition, vom Kopf UND von Directory.Build.props gelesen -->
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
<!-- Der KOPF: ein nacktes <Project>, weil das Sdk-Attribut keine Condition tragen kann -->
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
<!-- Jede BIBLIOTHEK, die eQuantic.UI referenziert, verzweigt sich genauso -->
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

Prüfe, dass es gegriffen hat, statt es anzunehmen: der Fehlschlag ist still:

```bash
dotnet msbuild src/App/App.csproj -getProperty:_EqSourceTree          # true
dotnet msbuild src/Lib/Lib.csproj -t:ResolveReferences -getItem:ReferencePath | grep Primitives
# → .../equantic-ui/src/eQuantic.UI.Primitives/bin/... und NICHT ~/.nuget/packages/
```

Was es kostet: der erste Build kompiliert das ganze Framework aus der Quelle, und ein kaputter Baum
wird ein kaputter App-Build. Die `Exists(...)`-Wache ist es, die CI und einen frischen Klon auf
veröffentlichten Paketen hält.

**Dein eigenes Projekt zu deiner eigenen Lösung hinzuzufügen kann dieses Repository mit hineinziehen.**
`dotnet sln add` liest die csproj, sieht die `ProjectReference`s des Entwicklungsmodus und zieht
`eQuantic.UI.Primitives`, `Components` und das Icon-Pack in DEINE `.sln`. Harmlos, bis jemand den
Rückfallarm baut, wo diese Pfade nicht existieren und die Lösung sich nicht mehr lädt. Prüfe die
`.sln`, nachdem du ein Projekt hinzugefügt hast, oder füge mit `--in-root` hinzu und halte die
Referenzen draußen.

## Ein unveröffentlichtes SDK aus lokalen Paketen verbrauchen

*Seit **0.2.0-preview.45***  <!-- eq:since 0.2.0-preview.45 symbol="GetDirectories('$(_NuGetCache)', 'equantic.*')" src="Directory.Build.targets" -->

Prüfe eine Änderung am Framework in einer ECHTEN App, Pakete, `global.json`, restore, der ganze Weg
des Verbrauchers, ohne eine Version zu schneiden oder eine Pipeline laufen zu lassen. Der erste
Verbraucher der Spur W hat seine Migration so bewiesen: byteidentische Bilder aus dem Paket-Build und
aus dem Quell-Build.

Im Checkout des Frameworks:

```bash
dotnet pack -c Release -p:PackageVersion=1.0.0-dev -o artifacts/local-feed
```

`1.0.0-dev` stößt nie mit einer veröffentlichten Version zusammen, beide SDKs leiten die Version jedes
Geschwisterpakets aus ihrer eigenen ab, und weder die Samples noch die Tests packen: der Feed ist
reines Produkt. In der App:

- `global.json`: `{ "msbuild-sdks": { "eQuantic.UI.Sdk.Native": "1.0.0-dev" } }` (oder `eQuantic.UI.Sdk`)
- `nuget.config`: `<clear />`, dann der lokale Feed ZUERST, nuget.org danach
- die Projektdatei: `Sdk="eQuantic.UI.Sdk.Native"`, ohne Versionsattribut

Nach jedem Neupacken leere die Kopie im Cache und stelle erneut wieder her: NuGet lädt eine Version,
die es schon hat, nie neu herunter. `EqClearCache` lebt in der `Directory.Build.targets` des
Frameworks, führe es also aus diesem Checkout aus (es erreicht jedes Projekt über die Lösung); es
entfernt jedes `equantic.*`-Paket reaktiv aus dem NuGet-Cache:

```bash
dotnet msbuild -t:EqClearCache
```

```bash
dotnet restore --force
```

Beweis ohne Anzeige für eine native App, kein Fenster nötig: `--Eq:Photon:ScreenshotPath out.png`.

## Schlüsseldateien

| Datei                 | Verantwortung                                                    |
| --------------------- | ---------------------------------------------------------------- |
| `Sdk/Sdk.props`       | Fügt die Pakete des Frameworks hinzu, oder, neben einem Quellbaum, die PROJEKTE des Frameworks und die zwei Werkzeugkanten (`_EqSourceTree`) |
| `Sdk/Sdk.targets`     | Findet die Werkzeuge (`_EqSourceTree`: den Build des Baums oder das `tools/` des Pakets), löst Bun auf, installiert die `<BunPackage>`-Items, kompiliert Komponenten (mit den Source Maps, die `EqSourceMaps` verlangt, und keinen in einer Veröffentlichung), kopiert runtime.js, schreibt die Vektoren und das App-Icon, definiert seinen Ausgabeordner als static web assets; scheitert mit Namen, wenn ein Werkzeug fehlt (EQ4001, EQ4002) |
| `Runtime.csproj`      | Das TypeScript der Laufzeit und ihr Beweis: `-t:TestRuntime` führt `bun install --frozen-lockfile`, `tsc` und `vitest run` über das eingebettete bun aus. Es bündelt nichts und wird nicht gepackt (`IsPackable=false`) |
| `Server.csproj`       | Der eine Schreiber der Laufzeit: bündelt `boot.ts` → `wwwroot/runtime.js` vor jedem Build, bettet es ein (ausgeliefert unter `/_equantic/runtime/<set hash>/runtime.js`) und packt dieselbe Datei als `tools/runtime/runtime.js` |
| `Runtime.{Os}{Arch}.csproj` | Packt die gezippte Bun-Programmdatei für ein Betriebssystem und eine Architektur |
| `Sdk.csproj`          | Packt `Sdk/` und sammelt `eqc` und `eqicon` aus den Werkzeugprojekten, die es als Kanten referenziert, in `tools/net10.0/` |

## MSBuild-Targets (Ausführungsreihenfolge)

### Im SDK (Verbraucher)

In der Reihenfolge, in der sie in einem `dotnet build` laufen:

1. **EqRequireIconTool** / **EqVectors** - Wenn `Assets/` existiert, vor der C#-Kompilierung: scheitert mit `EQ4001`, wenn `eqicon.dll` fehlt, sonst schreibt es `Assets/**/*.svg` als `Vectors.g.cs`
2. **CoreCompile** - Die C#-Kompilierung der App, das eigene Target des .NET SDK; alles darunter läuft danach
3. **ResolveBunZipPath** - Findet die Bun-.zip im NuGet-Cache (oder neben dem SDK in einem Quellbaum)
4. **EnsureBunExtracted** - Entpackt die Programmdatei in den Cache des Benutzers, in einen Ordner, der nach dem SHA-256 der Zip benannt ist, nie neben die Zip (`UnpackProgram`)
5. **ResolveBunPath** - Definiert `$(BunPath)` für die weitere Verwendung
6. **InstallBunPackages** - Installiert die `<BunPackage>`-Items über `bun add` (siehe [BunPackage](BunPackage))
7. **EqRequireCompiler** - Scheitert mit `EQ4002`, wenn `eqc.dll` nicht dort ist, wo `EqcCliPath` es sagt
8. **EqCompile** - Transpiliert C# → TypeScript → JavaScript
9. **EqCopyRuntime** - Kopiert die ausgelieferte runtime.js aus dem Server-Paket (neben einem Quellbaum die `wwwroot/runtime.js` des Server-Projekts) nach wwwroot/\_equantic/ und löscht eine `equantic.css`, die ein früheres SDK dort gelassen hat
10. **EqWebAppIcon** - Wenn ein App-Icon deklariert ist: schreibt die Icon-Größen, das `favicon.ico` des Tabs und das Web-Manifest
11. **_EqOutputAsStaticWebAssets** - Definiert `wwwroot/_equantic/` als static web assets aus dem, was 8 bis 10 geschrieben haben, die Karten ausgelassen

Die Schritte 3 bis 10 laufen dort, wo sie laufen, wegen des letzten.
`_EqOutputAsStaticWebAssets` hängt an
`$(GenerateComputedBuildStaticWebAssetsDependsOn)`, dem eigenen Haken der static-web-assets-Pipeline
für Assets, die ein Build erzeugt, der nach `CoreCompile` läuft und bevor die Pipeline ihre Eingaben
auflöst, und es hängt vom Compiler, von der Laufzeitkopie und vom App-Icon ab. `EqCompile`
deklariert weiterhin `BeforeTargets="Build"`, und bis dahin ist es schon gelaufen.

Der Ordner ist aus demselben Grund kein `Content`. Die Pipeline registriert, was `wwwroot/` enthält,
während das Projekt ausgewertet wird, und der Build schreibt diesen Ordner dann neu: eine Datei, die
registriert und dann gelöscht wird, ließe die Komprimierung der nächsten Veröffentlichung scheitern, und
das ist jede Karte, die ein Release-Build entfernt, und jeder geteilte Chunk, den bun umbenennt, wenn
sich eine Komponente ändert, die zwei Seiten teilen, in der gewöhnlichsten Reihenfolge, die es gibt:
ändern, dann veröffentlichen. Von der Platte definiert, sobald seine Schreiber gelaufen sind, erreicht
der Ordner die Komprimierung, die Manifeste und die Veröffentlichung so, wie dieser Build ihn
geschrieben hat, und nur das. Eine Veröffentlichung mit `--no-build` lädt stattdessen das Manifest des
Builds, trägt also die Dateien, die der letzte Build geschrieben hat. Mit
`EqEnableCompilation=false` gilt keine der beiden Hälften, und die Dateien des Ordners bleiben
gewöhnliches `Content`.

### Im SDK (Veröffentlichung des Verbrauchers)

1. **_EqKeepSourceMapsOutOfPublish** - Nach `ComputeResolvedFilesToPublishList`: nimmt jede `.map` unter `wwwroot/_equantic/` aus `ResolvedFileToPublish`, was `EqSourceMaps` auch sagt. Die Karten sind auch nicht unter den Web-Assets oben, dies ist also die zweite Linie

### In Runtime (`-t:TestRuntime`)

1. **ResolveBunForRuntime** - Findet das eingebettete Bun im Quellbaum
2. **TestRuntime** - `bun install --frozen-lockfile`, dann `tsc` und `vitest run`. Hier wird nichts gebündelt

### In Server (Paket-Build)

1. **ResolveBunForServer** - Findet das eingebettete Bun im Quellbaum
2. **BundleRuntime** - Kompiliert boot.ts → wwwroot/runtime.js, vor jedem Build
3. **CollectServedRuntime** - Beim Packen legt es die wwwroot/runtime.js, die der Build geschrieben hat, unter tools/runtime/runtime.js und bündelt nie wieder

## Paketarchitektur und Eigenständigkeit

eQuantic.UI folgt einer **eigenständigen Paketarchitektur**, in der jedes Paket seine eigenen Artefakte verwaltet. Das SDK wirkt als Dirigent und referenziert andere Pakete über NuGets `$(Pkg*)`-Eigenschaften.

### Grundsätze der Architektur

**Vorher (problematisch):**

```
SDK Package ❌
├─ Embedded runtime.js (copied from Server)
└─ Embedded *.cs files (copied from Components)
```

Probleme: starke Kopplung, Versionskonflikte, Artefaktdoppelung

**Nachher (korrekt):**

```
Server Package ✅
└─ tools/runtime/runtime.js (the runtime it serves, as a file)

Components Package ✅
└─ tools/strings/*.resx (die Texte, die die Komponenten sprechen)

SDK Package ✅
└─ References other packages via $(PkgeQuantic_UI_*)
```

Vorteile: Entkopplung, korrekte Versionierung, keine Doppelung

### Bereitstellung von runtime.js

**1. Packen (Entwicklung)**

Jeder Build von **eQuantic.UI.Server** schreibt das Bundle, und der Compiler bettet es ein; beim
Packen sammelt ein Target dieselbe Datei. Ein statisches `<Content Condition="Exists(…)">` würde
ausgewertet, bevor das Bundle in einem frischen Build existiert, und das Target sammelt, was der Build
geschrieben hat, ohne erneut zu bündeln, also kann ein Pack ohne Build nach dem Einbetten kein zweites
Bundle schreiben:

```xml
<!-- eQuantic.UI.Server.csproj -->
<PropertyGroup>
  <TargetsForTfmSpecificContentInPackage>$(TargetsForTfmSpecificContentInPackage);CollectServedRuntime</TargetsForTfmSpecificContentInPackage>
</PropertyGroup>

<ItemGroup>
  <!-- eine BUILD-AUSGABE, nie eine committete Datei -->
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

Das Paket, das die Laufzeit ausliefert, ist das, das sie mitbringt, also sind das, was einer App
ausgeliefert wird, und das, was ihr Build kopiert, eine Datei.

**2. Bereitstellung (Build des Verbrauchers)**

Während `dotnet build` läuft das Target **EqCopyRuntime** des SDK:

```xml
<!-- Sdk/Sdk.targets -->
<Target Name="EqCopyRuntime" AfterTargets="EqCompile"
        Condition="'$(EqEnableCompilation)' == 'true'">
  <PropertyGroup>
    <!-- Die Datei des Server-Pakets, über eine NuGet-Eigenschaft -->
    <_RuntimeSourcePath Condition="'$(PkgeQuantic_UI_Server)' != ''">$(PkgeQuantic_UI_Server)/tools/runtime/runtime.js</_RuntimeSourcePath>

    <!-- Neben einem Quellbaum: die eigene Build-Ausgabe des Server-Projekts -->
    <_RuntimeSourcePath
        Condition="'$(_RuntimeSourcePath)' == '' And Exists('$(MSBuildThisFileDirectory)../../eQuantic.UI.Server/wwwroot/runtime.js')">$(MSBuildThisFileDirectory)../../eQuantic.UI.Server/wwwroot/runtime.js</_RuntimeSourcePath>

    <_RuntimeDestPath>$(MSBuildProjectDirectory)/$(EqOutputPath)runtime.js</_RuntimeDestPath>
  </PropertyGroup>

  <Error Text="eQuantic.UI: the served runtime was not found. It ships inside the eQuantic.UI.Server package (version $(_EqVersion)) at tools/runtime/runtime.js; try 'dotnet restore --force'."
         Condition="'$(_RuntimeSourcePath)' == '' Or !Exists('$(_RuntimeSourcePath)')" />

  <Copy SourceFiles="$(_RuntimeSourcePath)" DestinationFiles="$(_RuntimeDestPath)" SkipUnchangedFiles="true" />
  <!-- das Basis-Stylesheet, das ein früheres SDK hierher kopierte und das keine Seite verlinkte -->
  <Delete Files="$(MSBuildProjectDirectory)/$(EqOutputPath)equantic.css" />
</Target>
```

Eine laufende App liest diese Kopie nie: der Server antwortet auf `/_equantic/runtime/<set hash>/runtime.js` mit dem
Bundle, das er einbettet, vor den statischen Dateien. Die Kopie ist für die Werkzeuge, die die Module
einer App außerhalb eines Servers laden (die VS-Code-Vorschau liest `wwwroot/_equantic/runtime/<set hash>/runtime.js`),
und darum ist sie genau dieses Bundle, Byte für Byte.

### Die Texte der Komponenten

**1. Packen (Entwicklung)**

Während des `dotnet pack` von **eQuantic.UI.Components**:

```xml
<!-- eQuantic.UI.Components.csproj -->
<ItemGroup>
  <Content Include="SdkResources*.resx" PackagePath="tools\strings\" />
</ItemGroup>
```

Das Components-Paket bettet die Texte ein, die seine Komponenten sprechen, und keinen Quellcode: Der Build einer Anwendung liest die Typen aus dem Assembly.

**2. Kompilierung (Build des Verbrauchers)**

Während `dotnet build` läuft das Target **EqCompile** des SDK:

```xml
<!-- Sdk/Sdk.targets -->
<Target Name="EqCompile" BeforeTargets="Build"
        DependsOnTargets="ResolveReferences;FindReferenceAssembliesForReferences;GenerateGlobalUsings">
  <PropertyGroup>
    <!-- Das Components-Paket, über eine NuGet-Eigenschaft -->
    <_EqcLibraryStringsDir Condition="'$(PkgeQuantic_UI_Components)' != ''">$(PkgeQuantic_UI_Components)/tools/strings</_EqcLibraryStringsDir>

    <!-- Rückfall auf den Quellbaum (nur in der Entwicklung) -->
    <_DevComponentsDir>$(MSBuildThisFileDirectory)../../eQuantic.UI.Components</_DevComponentsDir>
    <_EqcLibraryStringsDir
        Condition="'$(_EqcLibraryStringsDir)' == '' And Exists('$(_DevComponentsDir)')">$(_DevComponentsDir)</_EqcLibraryStringsDir>
  </PropertyGroup>

  <Error Text="eQuantic.UI: the component library's strings were not found. They ship inside the eQuantic.UI.Components package (version $(_EqVersion)) at tools/strings/; try 'dotnet restore --force'."
         Condition="'$(_EqcLibraryStringsDir)' == '' Or !Exists('$(_EqcLibraryStringsDir)')" />

  <!-- Was eqc übergeben wird, ist eine Datei, ein Argument je Zeile, darunter die exakten Assemblys,
       gegen die csc kompiliert (refs), damit eqcs semantisches Modell dem echten Build entspricht -->
  <WriteLinesToFile File="$(_EqcArgumentsPath)" Lines="@(_EqcArgument->'%(Value)')" Overwrite="true" />
  <!-- Zwei Argumente: der Compiler und diese Datei mit ihrem vollen Pfad -->
  <RunProgram Program="dotnet" Arguments="@(_EqcStartArgument)" />
</Target>
```

In `Sdk.targets` sind das drei verkettete Targets: was eqc liest (der Ordner der Anwendung, die Texte der Bibliothek und die Listen der
Referenzen, der Icon-Packs und der referenzierten Projekte), die Antwortdatei und eqc selbst. eqc wird
mit `RunProgram` gestartet, der Aufgabe, mit der das SDK jedes Programm startet: der Compiler und die
Antwortdatei mit ihrem vollen Pfad, als Liste von Argumenten, ohne Shell zwischen dem Build und dem
Programm. MSBuilds eigenes `Exec` schreibt seinen Befehl in ein Skript, das zuerst eine Shell liest, und
diese Shell liest einen Assemblynamen `Cash$Flow` als `Cash`. Also erreicht ein Name oder ein Ordner,
der ein `$`, ein Backtick oder ein Anführungszeichen, einfach oder doppelt, enthält, eqc so, wie er ist,
und bun danach, dem eqc jeden Pfad als eigenes Argument übergibt (*Seit 0.2.0-preview.62*).

Dasselbe gilt für jedes andere Programm, das die beiden SDKs starten: buns `chmod` und `bun add`,
`eqicon`, `git` in einem Quellbaum, und unter macOS `codesign`, `ditto`, `notarytool`, `stapler` und
`hdiutil`. Ein Argument ist ein Item, dessen `Value`-Metadatum den Text hält, nach seinem
`Option`-Metadatum, wenn es eines benennt, also teilt MSBuild es weder an einem Semikolon noch erweitert
es einen Platzhalter darin. Die Aufgaben werden in den SDK-Paketen ausgeliefert, unter
`tools/netstandard2.0/`, und ein Programm, das ohne eigenen Fehler scheitert, ist `EQ4004`, und es
benennt die Argumente, mit denen es gestartet wurde.

`BeforeTargets="Build"` ist das Späteste, zu dem das Target laufen kann. In einem Build läuft es
früher, direkt nach `CoreCompile`, weil das Target, das den Ausgabeordner als static web assets
definiert, von ihm abhängt (siehe die Ausführungsreihenfolge oben).

### Zentrale architektonische Vorteile

- **Entkopplung**: das SDK bettet keine Artefakte anderer Pakete ein
- **Korrekte Versionierung**: das SDK liest die Artefakte der Version, die NuGet aufgelöst hat, es trägt nie eine Kopie, die dem installierten Paket widersprechen könnte
- **Keine Doppelung**: jedes Artefakt existiert nur in seinem Quellpaket
- **Beweglichkeit**: Pakete entwickeln sich unabhängig weiter, ohne starke Kopplung
- **Klare Schnittstelle**: das SDK referenziert Pakete über klar definierte NuGet-Eigenschaften (`$(Pkg*)`)
- **Entwicklungsrückfall**: die Pfade des Quellbaums funktionieren für die Entwicklung des Frameworks

### Der Kern der Laufzeit und die Entwicklungslaufzeit

*Seit **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="runtime.modules.json" src="src/eQuantic.UI.Server" -->

Eine Seite erreicht die Laufzeit als ein nacktes Modul, `@equantic/runtime`, auf das die Import-Map der Shell
`/_equantic/runtime/<set hash>/runtime.js` zeigt. Diese Datei ist der Einstieg des KERNS, und der Kern ist der Einstieg
und die Chunks, die er statisch importiert und die der Browser mit ihm lädt; der Abschnitt unten sagt, wie die Menge
gebaut wird. Ein zweiter Einstieg, `runtime.dev.js`, ist derselbe Kern mit der Entwicklungsschleife (der
Fehlerüberlagerung und dem Festhalten der Felder einer Seite um einen Hot Reload), vom selben Build aus `boot.dev.ts`
geschrieben; die Import-Map des Servers nennt ihn stattdessen in Development und unter Hot Reload, sodass eine
Produktionsseite kein Byte der Entwicklungsschleife lädt. Beide Einstiege importieren dieselben Chunks des Kerns, also
liest die Schleife die eigenen Klassen der Laufzeit, und `instanceof` antwortet wahr.

**Woran der Kern gehalten wird**

- **Was eine Seite zuerst lädt**: der Kern, und nichts aus der Komponentenbibliothek, deren Module mit der Seite kommen, die sie erreicht. [Performance](Performance-de) zeigt den Kern, gemessen bei jedem Schritt seit 0.2.0-preview.80, und was jede Seite des Dashboard-Samples herunterlädt.
- **Größe**: ein Budget, keine hier zitierte Zahl. `ServedRuntimeBudgetTests` gzippt jede Datei des Kerns, wie der Server sie einbettet (`CompressionLevel.SmallestSize`), addiert sie und vergleicht die Summe mit dem Eintrag in `tests/eQuantic.UI.Server.Tests/Budgets/served-runtime.json`: ein Wachstum über 1 % scheitert, und ebenso ein Schrumpfen über 5 %, was einen Gewinn festhält. Eine Änderung, die eine der beiden Grenzen überschreitet, schreibt ihr eigenes Delta neben die Basis, `Budgets/served-runtime/<branch>.json`, mit `EQ_UPDATE_RUNTIME_BUDGET=1` und `EQ_RUNTIME_BOUGHT`, das sagt, was die Bytes gekauft haben, und ein Release addiert die Deltas zur Basis (`./scripts/fold-runtime-budget.sh`), sodass zwei Pull Requests nie dieselbe Zahl umschreiben

Die Seitenmodule sind der umgekehrte Fall. eqc führt bun mit `--splitting` aus, also ist das, was zwei
oder mehr Module teilen, ein Chunk, der nach einem von ihnen mit einem Hash benannt ist
(`NotFoundScreen-<hash>.js` im Dashboard-Sample ist seine Konsolen-Shell, kein zweiter Typ dieses
Namens), und er lädt einmal, mit der ersten Seite, die ihn braucht. Ihre Größen werden gemeldet statt
begrenzt, denn ein Seitenmodul ist der eigene Code der App: CI schreibt die Größe jedes einzelnen, roh
und gzippt, in die Job-Zusammenfassung jedes Pull Requests.

bun berechnet diesen Hash aus dem, was der Chunk enthält, und aus dem Pfad jedes seiner Module,
genommen aus dem Ordner, in dem bun läuft. Also führt eqc bun im Ordner des Projekts aus, wo eqc
selbst auch läuft, und ein Chunk behält seinen Namen von einem Build zum nächsten, solange das, was er
enthält, dasselbe bleibt.

#### Zwei Builds des Servers zur selben Zeit

*Seit **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="RuntimeSetLock" src="src/eQuantic.UI.Compiler" -->

Zwei Builds des Servers aus einem Checkout, in beliebigen zwei Konfigurationen (`dotnet watch`, das Debug neu baut,
neben `dotnet test -c Release`), schreiben das Set nacheinander. `eqc runtime-set` hält seinen Arbeitsordner und
`wwwroot/runtime/` während seines ganzen Laufs, wie auch immer ein Build sie benennt, über einen Link oder in anderer
Schreibweise, und der zweite Build wartet, meldet "another build is writing the runtime's set" und findet das Set dann
vor. Ein Build, der sie nicht binnen zehn Minuten halten kann, scheitert und nennt den Ordner und den Prozess, der ihn
hält.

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
