# Architecture des paquets

> 🌐 Cette page en : [English](PackageArchitecture) · [Português](PackageArchitecture-pt-BR) · [Español](PackageArchitecture-es) · **Français** · [Deutsch](PackageArchitecture-de)

Ce document explique l'architecture des paquets d'eQuantic.UI et les principes derrière sa conception autonome.

## Principe central : des paquets autonomes

Chaque paquet eQuantic.UI est **autonome** et gère ses propres artefacts. Le SDK agit comme un orchestrateur qui référence les autres paquets via les propriétés que NuGet génère lui-même.

### La raison de cette conception

**L'antipattern que la conception rejette, le SDK embarquant les artefacts d'autres paquets :**

```
eQuantic.UI.Sdk.nupkg ❌
├─ tools/runtime/runtime.js (copié depuis Server)
└─ tools/StandardComponents/*.cs (copié depuis Components)
```

**Pourquoi cette forme échoue :**

- **Couplage fort** : le SDK connaît directement les entrailles de Server et de Components
- **Conflits de version** : le consommateur restaure une version de Server et le SDK porte une copie d'une autre
- **Duplication d'artefacts** : les mêmes fichiers existent dans plusieurs paquets
- **Rigide** : impossible de mettre à jour Server ou Components sans republier le SDK

### L'architecture : des paquets autonomes

```
eQuantic.UI.Server.nupkg ✅
├─ lib/net10.0/eQuantic.UI.Server.dll (embarque le runtime qu'il sert sur /_equantic/runtime/<set hash>/runtime.js)
└─ tools/runtime/runtime.js (les mêmes octets, pour que le SDK les copie)

eQuantic.UI.Components.nupkg ✅
└─ tools/strings/*.resx (les textes que disent les composants)

eQuantic.UI.Sdk.nupkg ✅
├─ Sdk/Sdk.props   (inclut d'office Primitives, Code, Sheet, Components, Charts, Spreadsheets, Web, Server,
│                   le paquet bun de la plateforme et l'analyseur Generators)
├─ Sdk/Sdk.targets (résout les artefacts des autres paquets via les propriétés $(Pkg*))
├─ tools/net10.0/  (eqc et eqicon, les deux outils de build que le SDK lance)
└─ tools/netstandard2.0/  (les tâches qui les démarrent, et tout autre programme, sans shell)
```

**Bénéfices :**

- ✅ **Découplage** : chaque paquet possède et gère ses artefacts
- ✅ **Versionnage correct** : la version installée par le consommateur est toujours celle utilisée
- ✅ **Aucune duplication** : une seule source de vérité par artefact
- ✅ **Évolution indépendante** : les paquets peuvent être mis à jour séparément
- ✅ **Interface claire** : le SDK utilise des propriétés NuGet bien définies

## Responsabilités des paquets

Il n'existe pas de paquet `eQuantic.UI.Core` : chaque partie vit dans l'assembly qui la possède. La
surface DOM est dans **Web**, les attributs de contrat dans **Primitives**, les métadonnées et les
assets dans **Server**, l'état d'optimisation d'images dans **Images**, et `[Page]` et
`[ServerAction]` viennent avec le namespace que la page importe déjà pour le vocabulaire.

### eQuantic.UI.Primitives

**Objet** : le vocabulaire abstrait et les contrats

**Contient :**

- Le vocabulaire visuel contre lequel un composant est écrit : nœuds, layout, styles typés, tokens, thème
- Les bases de composant, `StatelessComponent` et `StatefulComponent`
- Les attributs de contrat : `[Page]`, `[ServerAction]`, `[ServerOnly]`, `[Authorize]`, `[AllowAnonymous]`, `[FormModel]`, `[UiFactory]`

**Empaquette :** seulement la DLL compilée (aucun artefact supplémentaire). Zéro dépendance.

### eQuantic.UI.Web

**Objet** : le réalisateur web, et l'échappatoire DOM

**Contient :**

- Le réalisateur qui abaisse les composants partagés en DOM et CSS atomique
- L'échappatoire : `HtmlElement`, `HtmlNode`, `HtmlStyle`, `DynamicElement`, `IComponent`, `RenderContext`, `ClassBuilder`

**Empaquette :** seulement la DLL compilée (aucun artefact supplémentaire)

### eQuantic.UI.Components

**Objet** : la bibliothèque de composants write-once (Button, Input, Card, etc.), écrite contre Primitives et réalisée par cible

**Contient :**

- La DLL compilée pour l'usage à l'exécution
- **Les textes de la bibliothèque elle-même** (`tools/strings/SdkResources*.resx`), ce que ses composants affichent et annoncent, dans chaque culture que le SDK livre

**Empaquetage :**

```xml
<!-- eQuantic.UI.Components.csproj -->
<ItemGroup>
  <Content Include="SdkResources*.resx" PackagePath="tools\strings\" />
</ItemGroup>
```

**Pourquoi des textes, et aucune source ?**

La compilation d'une application écrit les catalogues de culture que le navigateur lit, et les textes de la bibliothèque
y entrent en entier : ce qui les lit est dans l'ensemble du runtime, fait par une autre compilation, donc aucune page de
l'application ne dit desquels elle a besoin. Le reste de la bibliothèque arrive à la compilation sans sa source. Le
compilateur (`eqc.dll`) lit les définitions des composants dans l'assemblage que l'application référence, comme csc, et
le JavaScript de la bibliothèque n'est PAS compilé
par application : les modules transpilés sont des modules de l'ensemble du runtime, à côté du noyau `runtime.js`, et
eqc aiguille les imports de `using eQuantic.UI.Components` vers l'entrée de l'ensemble qui porte chacun.

**Usage par le SDK :**

```xml
<!-- Sdk/Sdk.targets, cible EqCompile -->
<_EqcLibraryStringsDir Condition="'$(PkgeQuantic_UI_Components)' != ''">$(PkgeQuantic_UI_Components)/tools/strings</_EqcLibraryStringsDir>

<!-- Remis au compilateur dans un fichier de réponse, un argument par ligne, avec les assemblys
     exacts contre lesquels csc compile (refs). eqc est démarré avec RunProgram, le compilateur et
     ce fichier en liste d'arguments, donc aucun shell ne lit un chemin ni un nom en route -->
<RunProgram Program="dotnet" Arguments="@(_EqcStartArgument)" />
```

### eQuantic.UI.Runtime

**Objet** : le TypeScript du runtime du navigateur (DOM virtuel, réconciliateur, gestion d'état) et sa preuve

**Empaquette :** rien. Le projet n'est pas packé (`IsPackable=false`) : le bundle qu'exécute une
application est écrit par `eQuantic.UI.Server` depuis `boot.ts`, qui importe ce TypeScript, et c'est
ce paquet qui le porte (plus bas). Ce que le projet exécute, c'est la preuve du runtime, via le bun
embarqué : `dotnet build src/eQuantic.UI.Runtime -t:TestRuntime` installe les dépendances de
`bun.lock` telles qu'elles sont figées, vérifie les types avec `tsc` et lance vitest une fois.

### eQuantic.UI.Runtime.{Os}{Arch}

**Objet** : le Bun embarqué, un paquet par OS et architecture : `Osx64`, `OsxArm64`, `Win64`, `WinArm64`, `Linux64`, `LinuxArm64`

**Contient :**

- L'exécutable Bun, zippé (`tools/bun/bun-darwin.zip`, `bun-linux.zip` ou `bun.exe.zip`) ; le SDK le décompresse dans le cache de l'utilisateur, jamais dans le dossier du paquet, donc le cache de paquets peut être en lecture seule
- Rien d'autre. Les paquets ne déclarent aucune dépendance

**Pourquoi des paquets séparés ?**

- `Sdk.props` référence exactement UN d'entre eux, choisi par `[MSBuild]::IsOSPlatform` et l'`OSArchitecture` de la machine, donc un consommateur télécharge un binaire, jamais six
- Séparation nette entre la logique du runtime et les outils de build
- La version et le SHA-256 de chaque zip sont figés dans `bun-toolchain.json` et vérifiés par les tests. Voir [Flux de build](BuildFlow-fr)

### eQuantic.UI.Server

**Objet** : l'intégration ASP.NET Core

**Contient :**

- Le rendu côté serveur (SSR)
- Le système RPC des Server Actions
- Les middlewares et le routage
- Les métadonnées (`SeoBuilder`, `MetaTags`, `IHandleMetadata`) et les assets (`IRequireAssets`, `AssetBuilder`)
- Le runtime.js embarqué, servi sur `/_equantic/runtime/<set hash>/runtime.js`
- `tools/runtime/runtime.js` : les mêmes octets sous forme de fichier, pour que le SDK le copie à côté des modules d'une application

**Note :** le Server est le seul à écrire le runtime. Sa cible `BundleRuntime` empaquette `boot.ts`
dans `wwwroot/runtime.js` avant chaque build ; le compilateur embarque ce fichier comme
**EmbeddedResource**, ce qui est ce que répond `/_equantic/runtime/<set hash>/runtime.js`, et la cible de pack
`CollectServedRuntime` place le même fichier dans `tools/runtime/runtime.js`. La copie utilisée au
build du consommateur est ce fichier, octet pour octet.

### eQuantic.UI.Generators

**Objet** : le générateur de source qui écrit la surface déclarative de factories pour les composants de l'APPLICATION elle-même

**Contient :**

- Les générateurs et leurs analyseurs seuls : les factories, les formulaires, les valeurs qu'une page hydrate, la politique de contenu que lit le build et les vérifications `EQ3106` à `EQ3108`. `Sdk.props` les livre comme analyseur (`PrivateAssets="all"`), ce sont donc des dépendances de build et rien d'eux ne part avec l'application
- Une app Photon reçoit les factories, les formulaires et les mêmes vérifications de `eQuantic.UI.Native.Generators`, compilés à partir des mêmes fichiers, donc aucun des deux SDK n'apporte un second assembly
- Les factories se retirent avec `<EqGenerateFactorySurface>false</EqGenerateFactorySurface>`. Voir [Surface déclarative](DeclarativeSurface-fr)

### eQuantic.UI.Sdk

**Objet** : l'orchestrateur du SDK MSBuild

**Contient :**

- `Sdk.props` - inclut d'office Primitives, Code, Sheet, Components, Charts, Spreadsheets, Web, Server, le paquet bun de la plateforme et l'analyseur Generators
- `Sdk.targets` - les cibles MSBuild pour la compilation, la copie de runtime.js, le catalogue de vecteurs et l'icône de l'application web
- `tools/net10.0/eqc.dll` - l'exécutable du compilateur (projet `eQuantic.Build`)
- `tools/net10.0/eqicon.dll` - l'outil d'icônes (projet `eQuantic.UI.Native.Build`) : `Assets/**/*.svg` → `Vectors.g.cs`, et l'icône de l'application → `wwwroot/_equantic/icons`
- `tools/netstandard2.0/eQuantic.UI.Sdk.Tasks.dll` - les tâches MSBuild avec lesquelles le SDK démarre chaque programme (projet `eQuantic.UI.Sdk.Tasks`) : `RunProgram`, un programme et une liste d'arguments sans shell, et `LinkDirectory`, le lien vers `node_modules` dont un `BunPackage` a besoin. netstandard2.0 est ce que charge tout MSBuild, celui du SDK .NET comme celui de Visual Studio (*Depuis 0.2.0-preview.62*)

Les deux outils et les tâches atteignent `tools/` comme **arêtes du graphe de build du projet du SDK
lui-même** : des items `ProjectReference` avec `ReferenceOutputAssembly="false"` et
`PrivateAssets="All"`, dont la cible de pack `CollectBuildOutput` récupère la sortie. Rien ne se lie
contre eux et le paquet ne gagne aucune dépendance.

**Ne contient PAS :**

- ❌ d'artefacts de runtime (il référence le paquet Server)
- ❌ les textes des composants (il référence le paquet Components)

**Responsabilités :**

1. **Gestion des paquets** : inclut d'office les paquets nécessaires via `Sdk.props`
2. **Orchestration du build** : coordonne la compilation, l'empaquetage et la génération des assets
3. **Résolution des artefacts** : résout runtime.js et les sources des composants depuis leurs paquets
4. **Outillage** : fournit le compilateur (`eqc.dll`) et l'outil d'icônes (`eqicon.dll`)

### eQuantic.UI.Sdk.Native

**Objet** : le même SDK pour les appareils (macOS, iOS, Android). Voir [Photon](Photon-fr)

Il répond aux deux questions ci-dessus de la même façon : les paquets frères se résolvent à la
version du SDK lui-même, et l'outil qu'il lance (`eqicon`, pour l'icône de l'application, le bundle,
le manifeste de capacités et les catalogues de vecteurs et de polices) est soit ce que l'arbre de sources vient de construire, soit ce que le
paquet a livré sous `tools/net10.0/`.

### Une bibliothèque de sources : un paquet de C# write-once

*Depuis **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="class FormulaCalculator" src="src/eQuantic.UI.Sheet.Formulas" -->

**Objet** : un paquet facultatif dont le C# est compilé AVEC chaque app, si bien qu'une app qui ne le référence pas n'en
paie rien. [`eQuantic.UI.Sheet.Formulas`](Formulas-fr) est le premier ; tout auteur de paquet peut en écrire un autre.

**Contient :**

- Les fichiers `.cs` du paquet sous `tools/source`
- Un `EqSourceLibrary.marker` à la racine de `tools/source`. C'est la déclaration du paquet lui-même que son C# passe au
  navigateur, et le pack y écrit ce que le compilateur du paquet a compilé : les `DefineConstants` du projet et ses
  éléments Compile, un chemin par ligne, et les fichiers que le build a générés. Un fichier lié depuis l'extérieur du
  projet est empaqueté sous `linked/`
- L'assembly sous `lib/`, une référence .NET ordinaire pour Photon et pour le serveur

Un projet se déclare en tenant un `EqSourceLibrary.marker` à lui à côté de son fichier de projet, et `dotnet pack` fait
le reste ; aucune propriété MSBuild n'est ajoutée.

**Comment le SDK le remet à eqc :** `Sdk.targets` trouve le marker à côté d'un assembly référencé comme il trouve celui
d'un paquet d'icônes (`<paquet>/lib/<tfm>/X.dll` jusqu'à `<paquet>/tools/source`) et met le paquet dans la liste des
projets référencés qu'il donne à eqc, avec les sources que le marker nomme. eqc le compile alors comme il compile un
projet que l'app référence : seul ce que les pages atteignent devient module du bundle de l'app, chacun avec la portée de
C# et les constantes du paquet lui-même, et un type atteint qui ne peut pas passer est signalé là où il est déclaré.
À côté d'un arbre de sources, une `ProjectReference` vers un projet du SDK dont le répertoire contient le marker reste
dans cette liste, là où tout autre projet du SDK est celui du runtime. eqc refuse un marker qui nomme un fichier hors du
paquet.

**Ce qui décide « le runtime le fournit » :** l'assembly du type lui-même, avant son namespace. `eQuantic.UI.Sheet.Formulas`
commence comme le `eQuantic.UI.Sheet` du moteur, et le seul namespace aurait fait importer ses types depuis un
`runtime.js` qui ne les a pas.

**Ne change PAS :** le `runtime.js` servi, octet pour octet, avec le paquet et sans lui ; et une app qui ne référence pas
le paquet n'en a aucun module.

#### Le paquet d'un langage de design

*Depuis **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="eQuantic.UI.Material.MaterialColorRoles" src="src/eQuantic.UI.Material" -->

[`eQuantic.UI.Material`](DesignSystem-fr#les-records-propres-dun-thème) porte ses sources de la même façon, avec un `EqSourceLibrary.marker` à côté de son fichier de projet, si bien qu'une page qui lit ses records (`context.Theme.Value<MaterialColorRoles>()`) ou construit son thème (`MaterialTheme.FromSeed(seed)`) reçoit le jumeau exact de ce qu'elle atteint. La lecture d'un record d'un paquet qui ne porte pas ses sources est une erreur de build qui nomme le paquet (EQ2020). **Pas encore pour un paquet écrit hors de ce dépôt :** l'étape qui écrit le marker et empaquette les sources est celle de ce dépôt, si bien que `dotnet pack` ne la fait pas pour le paquet d'un autre auteur tant que l'étape d'empaquetage n'atteint pas tout projet qui référence le vocabulaire (#2551).

### eQuantic.UI.Lucide / Heroicons / ...

**Objet** : des catalogues d'icônes

**Contient :**

- Un `IconGlyph` généré par icône, sous forme de propriété pour que le trimmer puisse jeter celles que personne ne nomme : des données write-once, utilisées sur le web comme en natif
- Un `EqIconPack.marker` à la racine des sources. Le SDK découvre un pack référencé grâce à ce marqueur et remet ses sources à eqc comme sources de référence, si bien qu'un glyphe est inliné au site d'usage et qu'aucun module JavaScript par pack n'est livré
- Aucun appel d'enregistrement : référencer le paquet est toute la configuration. Voir [Icônes](Icons-fr)

### eQuantic.UI.Charts.ChartJs / ApexCharts

**Objet** : des composants de graphiques spécialisés

**Contient :**

- Des enveloppes de graphiques
- Des déclarations d'assets via `IRequireAssets`
- **API fluide** : il s'enregistre lui-même via les extensions `UseChartJs()` / `UseApexCharts()` sur `UIOptions`.

### eQuantic.UI.Design

*Depuis **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class DesignEngine" src="src/eQuantic.UI.Design" -->

**Rôle** : Le moteur de design, pour un éditeur ou un serveur. Jamais une dépendance d'une app : aucun des deux SDK ne le référence.

**Contient :**

- La session qui compile le buffer en cours d'édition contre le vrai projet, et les opérations du protocole de design, composées avec `services.AddDesignEngine()`
- `tools/eqphoton/` : le moteur de rendu Photon que le moteur démarre à chaque image native, que `buildTransitive/eQuantic.UI.Design.targets` copie dans `eqphoton/` à côté de la sortie du projet qui le consomme
- **Classe de surface `tool`** : son API sert les outils du SDK et reste hors de la promesse de compatibilité, comme celle de `eQuantic.UI.Compiler`

## Propriétés de paquet NuGet

NuGet génère une propriété `$(Pkg*)` pour un paquet installé SEULEMENT quand sa `PackageReference`
porte `GeneratePathProperty="true"`. `Sdk.props` la met exactement sur les paquets dont les cibles
lisent le CONTENU, à savoir Components, Charts, Spreadsheets, Server et le paquet bun de la plateforme :

```xml
<!-- Auto-généré dans obj/*.nuget.g.props -->
<PropertyGroup>
  <PkgeQuantic_UI_Components>/Users/name/.nuget/packages/equantic.ui.components/<version></PkgeQuantic_UI_Components>
  <PkgeQuantic_UI_Charts>/Users/name/.nuget/packages/equantic.ui.charts/<version></PkgeQuantic_UI_Charts>
  <PkgeQuantic_UI_Spreadsheets>/Users/name/.nuget/packages/equantic.ui.spreadsheets/<version></PkgeQuantic_UI_Spreadsheets>
  <PkgeQuantic_UI_Server>/Users/name/.nuget/packages/equantic.ui.server/<version></PkgeQuantic_UI_Server>
  <PkgeQuantic_UI_Runtime_OsxArm64>/Users/name/.nuget/packages/equantic.ui.runtime.osxarm64/<version></PkgeQuantic_UI_Runtime_OsxArm64>
</PropertyGroup>
```

**Le SDK les utilise pour résoudre les artefacts :**

```xml
<!-- Sdk/Sdk.targets -->
<Target Name="EqCopyRuntime">
  <PropertyGroup>
    <_RuntimeSourcePath>$(PkgeQuantic_UI_Server)/tools/runtime/runtime.js</_RuntimeSourcePath>
  </PropertyGroup>
  <Copy SourceFiles="$(_RuntimeSourcePath)" DestinationFiles="..." />
</Target>
```

**Bénéfices :**

- ✅ Le SDK n'a pas besoin de connaître les détails de structure du paquet
- ✅ Fonctionne avec la version de paquet que le consommateur installe, quelle qu'elle soit
- ✅ Résolution automatique du cache par NuGet
- ✅ Aucun chemin écrit en dur

## Gestion des versions

### Une version

Chaque paquet est versionné depuis UNE ligne dans le `Directory.Build.props` du dépôt, et une
étiquette de release les publie tous à cette version. Le numéro courant n'est pas cité ici à dessein :
il change à chaque release, et un numéro périmé dans la documentation est la façon dont un lecteur
est trompé. Lisez le fichier.

### Le SDK fige ses frères à sa propre version

`Sdk.props` lit la version dans le nuspec du paquet SDK installé lui-même et demande chaque frère à
cette version. Le repli est un joker, donc un build à côté de l'arbre de sources, qui n'a pas de nuspec,
n'échoue jamais faute de numéro :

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
  <!-- Le Server porte aussi le runtime qu'il sert sous forme de fichier (tools/runtime/runtime.js). -->
  <PackageReference Include="eQuantic.UI.Server" Version="$(_EqVersion)" IsImplicitlyDefined="true" GeneratePathProperty="true" />
  <!-- plus le SEUL paquet eQuantic.UI.Runtime.{Os}{Arch} pour cette machine -->
</ItemGroup>
```

Ainsi le consommateur déclare la version UNE fois, dans l'entrée `msbuild-sdks` du `global.json` que le
template estampille, et les frères suivent. Le SDK natif fait de même avec la valeur de repli `*-*`, pour
qu'un SDK preview puisse restaurer ses propres frères preview.

#### Un paquet optionnel prend aussi la version du SDK

*Depuis **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="_EqApplyImplicitVersions" src="src/eQuantic.UI.Sdk" -->

Une app référence un paquet optionnel par son seul id, `<PackageReference Include="eQuantic.UI.Lucide" />`,
et le SDK lui donne sa propre version, comme à ses propres références : une cible du SDK, exécutée avant
que les paquets soient collectés pour un restore, remplit toute référence `eQuantic.UI` sans version et,
sous Central Package Management, ajoute le `PackageVersion` que l'app n'a pas listé. `_EqVersion` est
celui du SDK lui-même et n'est plus quelque chose qu'une app définit : un projet qui définit encore
`EQuanticUIVersion` rencontre [EQ4011](Diagnostics-fr). À côté de l'arbre de sources du dépôt il n'y a ni
paquet ni version, donc une référence sans version à un paquet `eQuantic.UI` y échoue avec
[EQ4012](Diagnostics-fr), qui dit d'écrire la référence au projet, comme le font les samples.

#### Une seconde version fait échouer le build

*Depuis **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="EQuanticRequireOneVersion" src="src/eQuantic.UI.Sdk" -->

Une référence qui écrit une version d'un paquet `eQuantic.UI` autre que celle du SDK (un `Version`, un
`VersionOverride` ou un `PackageVersion` central) échoue avec [EQ4010](Diagnostics-fr), en nommant le
paquet, sa version et celle du SDK, avant qu'un restore collecte les paquets : des paquets d'une version
sous un SDK d'une autre compileraient puis échoueraient de façons qui ne nomment ni l'une ni l'autre. La
même version est acceptée, car elle est redondante. Un projet qui fixe les deux retire la version de ses
références et ne change que `global.json`.

## Scénario de développement contre scénario de consommation

### Scénario de consommation (paquets NuGet)

```
MonApp.csproj: <Project Sdk="eQuantic.UI.Sdk">
global.json:   { "msbuild-sdks": { "eQuantic.UI.Sdk": "<version>" } }

dotnet restore
  ↓ Sdk.props : pas d'arbre de sources à côté → PackageReferences à $(_EqVersion)
  ↓ NuGet installe les paquets dans le cache
~/.nuget/packages/equantic.ui.server/<version>/
~/.nuget/packages/equantic.ui.components/<version>/
  ↓ NuGet génère les propriétés $(Pkg*)
obj/MonApp.csproj.nuget.g.props
  ↓ le SDK résout les artefacts
Sdk.targets utilise $(PkgeQuantic_UI_Server)/tools/runtime/runtime.js
  ↓ et lance les outils qu'il a livrés
<paquet du Sdk>/tools/net10.0/eqc.dll, eqicon.dll
```

### Scénario de développement (arbre de sources)

Un build depuis l'arbre du dépôt lui-même (les exemples, le site, un scaffold à l'essai) ne passe par
AUCUN paquet. Les mêmes `Sdk.props` et `Sdk.targets` détectent l'arbre à côté d'eux et basculent sur
des références de projet ; il n'y a pas de feed local, pas de cache à vider, et pas d'étape de pack
entre une modification et son effet. `dotnet build samples/DefaultUIDashboard` est toute la boucle.

Un exemple importe les deux fichiers du SDK directement :

```xml
<!-- samples/DefaultUIDashboard/DefaultUIDashboard.csproj -->
<Project>
    <Import Project="../../src/eQuantic.UI.Sdk/Sdk/Sdk.props" />

    <PropertyGroup>
        <TargetFramework>net10.0</TargetFramework>
    </PropertyGroup>

    <!-- Les packs d'icônes sont OPT-IN : référencez les ensembles que vous utilisez. -->
    <ItemGroup>
        <ProjectReference Include="../../src/eQuantic.UI.Lucide/eQuantic.UI.Lucide.csproj" />
    </ItemGroup>

    <Import Project="../../src/eQuantic.UI.Sdk/Sdk/Sdk.targets" />
</Project>
```

`Sdk.props` tranche entre paquets et projets avec UNE propriété, et en mode développement il déclare
en plus les deux outils de build comme arêtes du graphe de build :

```xml
<!-- Sdk/Sdk.props -->
<_EqSourceTree Condition="Exists('$(_DevRootDir)eQuantic.UI.Primitives/eQuantic.UI.Primitives.csproj')">true</_EqSourceTree>

<ItemGroup Condition="'$(_EqSourceTree)' == 'true'">
  <!-- Les OUTILS de build que ce projet lance, en arêtes du graphe : rien ne se lie contre eux,
       ils doivent seulement EXISTER avant que nos cibles tournent, ce qu'une arête garantit
       exactement. -->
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
  <!-- plus le SEUL projet eQuantic.UI.Runtime.{Os}{Arch}, et eQuantic.UI.Generators en analyseur -->
</ItemGroup>
```

Pourquoi des arêtes et non une tâche `<MSBuild>` en ligne : un build en ligne lance une SECONDE
instance de chaque projet d'outil sous ses propres propriétés globales, en course avec le build de la
solution vers le même `bin/`, et une cible qui lance l'outil derrière `Exists(eqicon.dll)` lit "non"
sur un build à froid et "oui" sur le second, donc elle passe ou échoue selon l'accident de l'endroit
où se trouvent les projets dans le `.sln`. Une arête
est ordonnée et sérialisée par MSBuild lui-même. `Private="false"` garde l'apphost et le json d'un
exe hors du `bin/` de l'application ; `GlobalPropertiesToRemove` empêche une tête d'appareil de
remettre à un outil `net10.0` simple son framework ou son identifiant de runtime.

`Sdk.targets` lit alors le même `_EqSourceTree`, défini une fois dans `Sdk.props`, pour décider où
sont les deux outils, et d'où viennent les artefacts quand aucune propriété `$(Pkg*)` n'est posée :

```xml
<!-- Sdk/Sdk.targets -->
<_SdkToolsDir>$(MSBuildThisFileDirectory)../tools/net10.0/</_SdkToolsDir>

<!-- Un arbre de sources lance ce que ses arêtes viennent de construire ; un paquet lance ce qu'il
     a livré sous tools/. Un EqcCliPath que le projet énonce gagne sur les deux. -->
<EqcCliPath Condition="'$(EqcCliPath)' == '' AND '$(_EqSourceTree)' == 'true'">$(MSBuildThisFileDirectory)../../eQuantic.Build/bin/$(Configuration)/net10.0/eqc.dll</EqcCliPath>
<EqcCliPath Condition="'$(EqcCliPath)' == ''">$(_SdkToolsDir)eqc.dll</EqcCliPath>
<_EqIconToolDir Condition="'$(_EqSourceTree)' == 'true'">$(MSBuildThisFileDirectory)../../eQuantic.UI.Native.Build/bin/$(Configuration)/net10.0/</_EqIconToolDir>
<_EqIconToolDir Condition="'$(_EqIconToolDir)' == ''">$(_SdkToolsDir)</_EqIconToolDir>

<!-- Artefacts : le $(Pkg*) du paquet d'abord, l'arbre à côté du SDK sinon -->
<_EqcLibraryStringsDir Condition="'$(_EqcLibraryStringsDir)' == '' And Exists('$(_DevComponentsDir)')">$(_DevComponentsDir)</_EqcLibraryStringsDir>
<_RuntimeSourcePath Condition="'$(_RuntimeSourcePath)' == '' And Exists('$(MSBuildThisFileDirectory)../../eQuantic.UI.Server/wwwroot/runtime.js')">$(MSBuildThisFileDirectory)../../eQuantic.UI.Server/wwwroot/runtime.js</_RuntimeSourcePath>
<BunZipPath Condition="'$(BunZipPath)' == '' and Exists('$(MSBuildThisFileDirectory)../../$(BunRuntimePackageId)/tools/bun/$(_BunZipName)')">$(MSBuildThisFileDirectory)../../$(BunRuntimePackageId)/tools/bun/$(_BunZipName)</BunZipPath>
```

Un outil manquant échoue de toute façon par son nom avant que quoi que ce soit ne tourne : `EQ4002`
pour eqc, `EQ4001` pour eqicon : un graphe cassé dans un arbre de sources, un paquet cassé venu de
NuGet, un mauvais chemin sous un `EqcCliPath` explicite. Aucun d'eux ne se règle en construisant deux
fois. Voir [Diagnostics](Diagnostics-fr).

Le répertoire `artifacts/packages` que le `nuget.config` du dépôt déclare encore comme source locale
ne fait PAS partie de ce flux : rien dans un build depuis l'arbre de sources n'y écrit ni n'y lit.
Pour valider une modification par le VRAI chemin du consommateur (paquets, `global.json`, restore),
utilisez la recette de feed local dans
[Flux de build](BuildFlow-fr#consommer-un-sdk-non-publié-depuis-des-paquets-locaux).

**Bénéfices :**

- Qui développe le framework travaille directement avec les sources ; une modification est visible au `dotnet build` suivant
- Pas de pack, pas de restore, pas d'étape de cache entre une modification et l'exemple qui la montre
- Les mêmes `Sdk.props` et `Sdk.targets` marchent dans les deux scénarios : le chemin du consommateur n'est jamais un autre code, seulement une autre réponse à "y a-t-il un arbre à côté de moi ?"

## Bonnes pratiques

### ✅ À faire

1. **Laissez chaque paquet gérer ses propres artefacts**
   - Server empaquette le runtime.js qu'il sert
   - Components empaquette les textes que disent ses composants

2. **Référencez via les propriétés NuGet**
   - Utilisez `$(PkgeQuantic_UI_*)` plutôt que des chemins écrits en dur

3. **Prévoyez des replis pour le développement**
   - Permettez au SDK de trouver les artefacts dans l'arbre de sources quand on développe le framework

4. **Échouez par le nom**
   - Un outil ou un artefact manquant est une erreur qui dit quel paquet ou quelle arête manque, jamais un avertissement et un build qui continue sans JavaScript

### ❌ À éviter

1. **N'embarquez pas les artefacts d'autres paquets**
   - Le SDK ne devrait PAS copier le runtime.js du Server en lui

2. **N'utilisez pas de chemins relatifs entre paquets**
   - Mauvais : `$(MSBuildThisFileDirectory)../../../Server/tools/runtime/`
   - Bon : `$(PkgeQuantic_UI_Server)/tools/runtime/`

3. **Ne déposez pas un outil à côté du SDK à la main**
   - Une copie qu'un build antérieur a laissée là est périmée par construction ; le SDK lance ce que ses arêtes viennent de construire, ou ce que le paquet a livré

4. **Ne créez pas de dépendances circulaires**
   - Les paquets doivent avoir un graphe de dépendances clair

## Dépannage

### runtime.js introuvable

```
Error: eQuantic.UI: the served runtime was not found. It ships inside the eQuantic.UI.Server package (version …) at tools/runtime/runtime.js; try 'dotnet restore --force'.
```

**Cause :** `$(PkgeQuantic_UI_Server)` est vide, et il n'y a pas d'arbre de sources à côté du SDK dont
le projet Server a écrit `wwwroot/runtime.js` (ce fichier est la sortie de build du Server)

**Correctif :**

```bash
dotnet restore --force
# Vérifiez que le paquet Server porte le runtime
ls ~/.nuget/packages/equantic.ui.server/<version>/tools/runtime/
```

### Textes de la bibliothèque de composants introuvables

```
Error: eQuantic.UI: the component library's strings were not found. They ship inside the eQuantic.UI.Components package (version …) at tools/strings/; try 'dotnet restore --force'.
```

**Cause :** `$(PkgeQuantic_UI_Components)` est vide et il n'y a pas d'arbre de sources à côté du SDK

**Correctif :**

```bash
dotnet restore --force
# Vérifiez que le paquet Components a les textes
ls ~/.nuget/packages/equantic.ui.components/<version>/tools/strings/
```

### EQ4002 / EQ4001 : un outil de build manque

```
error EQ4002: The eQuantic compiler (eqc) is missing at '…/tools/net10.0/eqc.dll'. …
```

**Cause :** dans un arbre de sources, le projet de l'outil ne s'est pas construit avant celui-ci (un
graphe de build cassé, lisez les erreurs AU-DESSUS de celle-ci) ; depuis un paquet, le paquet est
sorti sans `tools/net10.0/` ; avec un `EqcCliPath` explicite, le chemin nomme un fichier absent

**Correctif :** aucun d'eux ne se règle en construisant deux fois. Réparez le graphe, videz les
paquets eQuantic du cache et restaurez à nouveau, ou corrigez le chemin. Voir
[Diagnostics](Diagnostics-fr)

### Mauvaise version utilisée

**Symptôme :** le build utilise un ancien runtime.js malgré un nouveau paquet Server

**Cause :** le cache NuGet n'a pas été vidé

**Correctif :**

```bash
# Videz ce paquet précis du cache
rm -rf ~/.nuget/packages/equantic.ui.server/<version>

# Forcez le restore
dotnet restore --force --no-cache
```

Depuis le checkout du framework, `dotnet msbuild -t:EqClearCache` retire du cache tous les
paquets `equantic.*` d'un coup.

## Documentation associée

- [Flux de build](BuildFlow-fr) - la pipeline de build complète, et la recette du feed local
- [Runtime](Runtime-fr) - l'architecture du runtime et sa distribution
- [Compilateur](Compiler-fr) - comment fonctionne le compilateur C# vers JS
- [Diagnostics](Diagnostics-fr) - chaque EQxxxx que rapportent le SDK et le compilateur


## Le runtime est un ensemble de modules (*Since 0.3.0-preview.1*)

`runtime.js` est le noyau, pas le runtime entier. Le `BundleRuntime` du Server lance `eqc runtime-set`, qui construit le noyau, le
runtime de développement (`runtime.dev.js`) et les modules que le noyau ne porte pas (toute la bibliothèque de composants, les trois moteurs derrière elle et les classes de nœud dont le lowering est différé) en UN build de bun avec `--splitting` : ce que deux d'entre eux partagent devient un chunk à part, et un module a une
copie et un état. Il écrit l'ensemble dans `wwwroot/runtime/` et le `runtime.modules.json` à partir de ce que le bundler a exporté : pour chaque
nom, le module qui l'exporte, et le hash de l'ensemble.

Le noyau est ce que `boot.ts` atteint par import statique, et la bibliothèque n'a pas de tonneau : une page télécharge le module d'un composant, et ce que seul ce composant utilise, quand son graphe de modules atteint le composant, et jamais autrement.

- eqc lit ce manifeste (`--runtime-modules`, fourni par `Sdk.targets`) : un nom que le noyau exporte s'importe depuis `@equantic/runtime`, un nom
  qu'une entrée exporte depuis `@equantic/runtime/<Entrée>`, et un type que le manifeste n'a pas est l'erreur de build `EQ0003`.
- Le Server sert l'ensemble sous `/_equantic/runtime/<hash de l'ensemble>/`, immuable et compressé, et l'import map de la page nomme le noyau et le
  préfixe : `"@equantic/runtime": "/_equantic/runtime/<hash>/runtime.js"` et `"@equantic/runtime/": "/_equantic/runtime/<hash>/"`. Le hash vient des
  fichiers de l'ensemble et change avec le SDK, jamais avec le build de l'app : un module a donc une seule URL pendant la vie d'un document, un
  hot reload compris.
- Le paquet livre l'ensemble dans `tools/runtime/`, et `EqCopyRuntime` copie ce dossier vers `wwwroot/_equantic/runtime/`.
- Le document précharge le graphe de sa page. eqc écrit `wwwroot/_equantic/modules.graph.json` à côté du bundle : pour chaque page et
  pour le layout, les modules de l'app qu'elle atteint par import statique et les modules de l'ensemble derrière eux, lus dans les graphes
  des bundlers eux-mêmes. Le serveur écrit un `<link rel="modulepreload">` par module de la clôture du noyau (celle du runtime de
  développement là où tourne la boucle de développement) et du graphe de la page et du layout, avec le nonce de la page, après l'import
  map. Chacun nomme l'URL par laquelle la page importe ensuite le module : le navigateur demande donc tout le graphe d'un coup, et chaque
  module une seule fois, au lieu de le découvrir un import après l'autre. L'app n'écrit rien.
