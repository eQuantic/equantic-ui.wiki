# Flux de compilation d'eQuantic.UI

> 🌐 Cette page en : [English](BuildFlow) · [Português](BuildFlow-pt-BR) · [Español](BuildFlow-es) · **Français** · [Deutsch](BuildFlow-de)

Ce document décrit le flux de compilation d'eQuantic.UI, en montrant comment le framework maintient **zéro dépendance externe** pour le consommateur.

## Flux visuel

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      DÉVELOPPEMENT (arbre de sources)                       │
└─────────────────────────────────────────────────────────────────────────────┘

  src/eQuantic.UI.Runtime/src/**/*.ts          src/eQuantic.UI.Sdk/Resources/boot.ts
         │                                              │
         └──────────────────┬───────────────────────────┘
                            ▼
  ┌──────────────────────────────────┐
  │  dotnet build                    │
  │  (eQuantic.UI.Server)            │
  │                                  │
  │  cible ResolveBunForServer :     │
  │  └─ le bun embarqué du projet    │
  │     Runtime.{Os}{Arch}           │
  │     (extrait du .zip, +x)        │
  │                                  │
  │  cible BundleRuntime, avant      │
  │  chaque compilation :            │
  │  └─ "$(_BunPath)" build boot.ts  │
  │     --outfile wwwroot/runtime.js │
  └──────────────────────────────────┘
         │
         ▼
  wwwroot/runtime.js  ──── le SEUL bundle : embarqué dans Server.dll et servi à
         │                 /_equantic/runtime/<set hash>/runtime.js, et le fichier qu'une compilation
         │                 depuis l'arbre copie à côté des modules d'une app
         ▼
  ┌──────────────────────────────────┐
  │  dotnet pack                     │
  │  (tout projet empaquetable)      │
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
  *.nupkg — bin/Release/ en CI, ou un dépôt local (voir plus bas). La version vient de
  Directory.Build.props (ou du tag de la release), jamais d'un fichier de l'arbre


┌─────────────────────────────────────────────────────────────────────────────┐
│                        CONSOMMATEUR (projet client)                         │
└─────────────────────────────────────────────────────────────────────────────┘

  MyApp.csproj
  └─ <Project Sdk="eQuantic.UI.Sdk">          ← cette ligne est tout le pipeline
  global.json
  └─ { "msbuild-sdks": { "eQuantic.UI.Sdk": "<version>" } }   ← le SEUL endroit de la version
  (aucun PackageReference : le SDK ajoute les siens)

         │
         ▼
  ┌──────────────────────────────────┐
  │  dotnet restore                  │
  │                                  │
  │  NuGet installe les paquets :    │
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

> **Quel Bun ?** Le `src/eQuantic.UI.Runtime/bun-toolchain.json` tient la version et un SHA-256 par
> plateforme, vérifiés à chaque passage des tests. Les empreintes prouvent que les octets commités
> sont ceux que la release a publiés. La version est vérifiée en extrayant le binaire de l'hôte et
> en le lançant, parce qu'un manifeste que personne ne compare à ce qu'il décrit s'en écarte.
>
> Les six paquets de plateforme (`Osx64`, `OsxArm64`, `Win64`, `WinArm64`, `Linux64`,
> `LinuxArm64`) portent la même compilation. Un Bun différent par architecture est la façon d'obtenir
> un bundle qui ne casse que sur la machine d'une seule personne.
>
> Pour le mettre à jour : remplacez les `.zip`, lancez les tests une fois avec
> `EQ_UPDATE_BUN_MANIFEST=1`, et lisez le diff. Une version qui a bougé avec des empreintes qui n'ont pas bougé est une erreur, et l'inverse aussi.

         │
         ▼
  ┌────────────────────────────────────────┐
  │  dotnet build                          │
  │                                        │
  │  wwwroot/_equantic/** pas en Content   │
  │  cette compilation l'écrit (étape 11)  │
  │                                        │
  │  Dans l'ordre d'exécution :            │
  │                                        │
  │  1. EqVectors                    │  (when Assets/ exists)
  │     └─ eqicon : *.svg → C#, avant      │
  │       que le compilateur le lise       │
  │                                        │
  │  2. CoreCompile                        │
  │     └─ le C# de l'app, cible de .NET   │
  │                                        │
  │  3. ResolveBunZipPath                  │
  │     └─ $(PkgeQuantic_UI_Runtime_       │
  │        OsxArm64)/tools/bun/*.zip       │
  │                                        │
  │  4. EnsureBunExtracted                 │
  │     └─ UnpackProgram : dans le cache   │
  │        utilisateur, sous le SHA-256    │
  │        du zip, jamais à côté           │
  │                                        │
  │  5. ResolveBunPath                     │
  │         └─ Définit $(BunPath)          │
  │                                        │
  │  6. InstallBunPackages                 │
  │     ├─ <BunPackage> → bun add          │
  │          └─ Lie node_modules           │
  │                                        │
  │  7. EqRequireCompiler            │
  │        └─ eqc manquant → EQ4002        │
  │                                        │
  │  8. EqCompile                  │
  │    └─ arguments, un par ligne, dans    │
  │        obj/…/equantic.eqc.rsp          │
  │     └─ dotnet eqc.dll                  │
  │        @obj/…/equantic.eqc.rsp         │
  │                                        │
  │  9. EqCopyRuntime                │  ◄── runtime.js deployment
  │        └─ le runtime.js servi,         │
  │           du paquet Server,            │
  │        vers wwwroot/_equantic/         │
  │                                        │
  │ 10. EqWebAppIcon                 │  (when an AppIcon is declared)
  │     └─ eqicon →                        │
  │        wwwroot/_equantic/icons         │
  │                                        │
  │ 11. _EqOutputAsStaticWebAssets   │  ◄── the static web assets hook
  │     └─ wwwroot/_equantic/ comme 8 à 10 │
  │     l'ont écrit, sans les cartes,      │
  │        défini en static web assets     │
  │                                        │
  │  puis le pipeline static web assets    │
  │  les compresse et écrit les            │
  │  manifestes : ceux de cette compilation│
  └────────────────────────────────────────┘
         │
         ▼
  wwwroot/_equantic/
  ├─ runtime.js (le bundle du Server, octet pour octet)
  ├─ *.js (composants compilés, et les chunks qu'ils partagent)
  └─ *.js.map (Debug seulement, par défaut)
         │
         ▼
  ┌──────────────────────────────────┐
  │  dotnet run                      │
  │                                  │
  │  Le Server sert :                │
  │  ├─ runtime.js (de Server.dll)   │
  │  └─ *.js (de wwwroot/_equantic)  │
  └──────────────────────────────────┘
         │
         ▼
  Le navigateur charge l'application
```

## Origine de Bun par composant

| Composant                     | Origine de Bun                                                    |
| ----------------------------- | ----------------------------------------------------------------- |
| **Runtime** (`-t:TestRuntime`) | `eQuantic.UI.Runtime.{Os}{Arch}/tools/bun/` (arbre de sources)   |
| **Server** (compilation du paquet) | `eQuantic.UI.Runtime.{Os}{Arch}/tools/bun/` (arbre de sources) |
| **SDK** (consommateur)        | `$(PkgeQuantic_UI_Runtime_{Os}{Arch})/tools/bun/` (cache NuGet)   |
| **SDK** (arbre de sources)    | `eQuantic.UI.Runtime.{Os}{Arch}/tools/bun/` à côté des fichiers du SDK lui-même |

Tous exécutent le programme que contient leur zip depuis le cache de l'utilisateur : `~/Library/Caches/eQuantic`
sur macOS, `$XDG_CACHE_HOME/eQuantic` (ou `~/.cache/eQuantic`) sur Linux, `%LOCALAPPDATA%\eQuantic\Cache` sur
Windows, dans un dossier nommé par le SHA-256 du zip (`ProgramArchive`, dans `eQuantic.UI.Sdk.Tasks`, que le
harnais de conformité interroge aussi). Rien n'est écrit à côté du zip, donc un cache de paquets peut être en
lecture seule, intégré à une image ou partagé sur un volume, et un zip qui passe à une autre version est
décompressé à nouveau au lieu d'être masqué par le Bun qu'un plus ancien a laissé. Le dossier apparaît en
un seul renommage, entier, donc deux builds qui démarrent ensemble sur un cache vide n'en laissent qu'un. Dans
un arbre de sources, le chemin est à une commande : `dotnet msbuild -restore src/eQuantic.UI.Runtime -t:ResolveEmbeddedBun -getProperty:_BunPath`.

## Prérequis du consommateur

Le consommateur n'a besoin que de :

- Le SDK .NET 10.0
- `dotnet restore` + `dotnet build`

**Aucun Node.js, npm ni installation globale de Bun n'est requis.**

## Une bibliothèque de classes partagée par les projets d'une solution

*Depuis 0.2.0-preview.62*

Une app qui devient trop grande pour un seul projet partage du code par une bibliothèque de classes :
les tokens de sa marque, un record, un composant que deux apps placent. L'app référence la
bibliothèque avec un `ProjectReference` et n'écrit rien d'autre à son sujet.

```xml
<Project Sdk="eQuantic.UI.Sdk">
    <ItemGroup>
        <ProjectReference Include="../Shop.Common/Shop.Common.csproj" />
    </ItemGroup>
</Project>
```

Ce qu'une page UTILISE de la bibliothèque atteint le navigateur, comme le font les types propres de
l'app :

| La page                                      | Le bundle contient                                                              |
| -------------------------------------------- | ------------------------------------------------------------------------------- |
| lit `Palette.Cobalt`, un membre statique     | un module `Palette`                                                             |
| exécute `new Cursor(3)`, un record           | un module `Cursor`, égal par valeur là aussi                                    |
| place `new Wordmark()`, un composant         | un module `Wordmark`, rendu sur le serveur et reconstruit à l'hydratation       |
| reçoit un `Receipt` d'une Server Action      | le jumeau propre du record, qui lit un `long`, une date et un `Guid` pour ce qu'ils sont |

Un type que ces types nomment traverse avec eux, dans le projet où il est déclaré. Un record d'un
projet `Domain` que la bibliothèque référence et que l'app ne référence pas est un module aussi.

Le code propre de la bibliothèque lit les projets que la bibliothèque référence comme le compilateur
C# les lit, quoi qu'il en lise : une constante, ou un type qu'il n'utilise qu'à l'intérieur d'une
méthode. Quel projet référence lequel est pris de ce que restore a écrit pour l'app, et les
assemblages ne peuvent pas le dire : une constante est copiée dans le code qui la lit, donc une
bibliothèque qui ne lit qu'une constante d'un projet ne nomme aucune référence vers ce projet.

**Le build lit ce que le compilateur C# a compilé** (*Depuis 0.2.0-preview.69*). Pour l'app et pour chaque
projet qu'elle référence, eqc reçoit les éléments `Compile` et le `DefineConstants` du projet tels que MSBuild
les a évalués, dont les symboles implicites de son target framework. Un fichier que le projet retire avec
`<Compile Remove>` n'est pas un module, un fichier qu'il lie depuis l'extérieur de son dossier en est un,
`#if DEBUG` prend la branche que la configuration compile, dans chaque projet selon ses propres symboles, et
un build Release lit ses propres usings générés, pas ceux d'un build Debug à côté d'eux.

**Seul ce que le code du navigateur atteint est compilé.** La compilation écrit les types propres de
l'app et suit ce qu'ils importent, jusqu'à ce qu'aucun import ne reste non satisfait. Une classe de la
bibliothèque qu'aucune page ne nomme n'est jamais compilée pour le navigateur, donc un projet Domain
ou Persistence coûte ce que les pages en utilisent et ne signale rien, quoi qu'il contienne d'autre. Le
corps d'une Server Action ne traverse pas, ni une méthode marquée `[ServerOnly]`, donc les deux
nomment librement le code serveur de la bibliothèque : une Server Action qui mappe l'`Order` du Domain
vers l'`Order` propre de l'app atteint celui de l'app et rien du Domain. Un nom pour lequel la
compilation n'écrit rien n'atteint rien non plus : un dans `nameof`, un dans un attribut, et une
constante, qui est écrite comme sa valeur.

Un type atteint est tenu aux règles auxquelles les types propres de l'app sont tenus :

- Ce qu'un navigateur ne peut pas exécuter est refusé au fichier PROPRE de la bibliothèque, avec le
  diagnostic que le même code lève dans l'app. Une classe qui lit un fichier est `EQ2112`.
- Un type ou un membre marqué `[ServerOnly]` est refusé là où la page le nomme (`EQ2010`), tout comme
  un appel à travers le membre d'interface qu'une telle méthode implémente ou la méthode qu'elle
  redéfinit, y compris l'appel de la bibliothèque elle-même quand l'application remplit ce contrat sur le
  serveur.
- Un module est nommé d'après son type, donc deux types ATTEINTS d'un même nom sont refusés, en
  nommant les deux fichiers (`EQ1005`). Un type que rien n'atteint n'entre en collision avec rien.

Un record d'un projet référencé qu'une Server Action renvoie a pour jumeau le record entier, comme un
record propre de l'app, donc une de ses méthodes qu'un navigateur ne peut pas exécuter casse la
compilation à cette méthode, bien qu'aucune page ne l'appelle. Jusqu'à ce qu'un membre puisse être
laissé hors d'un jumeau ([#826](https://github.com/eQuantic/equantic-ui/issues/826)), gardez cette
méthode hors du type que la page lit : une méthode d'extension dans une classe à elle s'appelle de la
même façon.

Chaque projet garde sa propre portée C# : les directives `global using` d'une bibliothèque et ses
types internes sont les siens, et ceux de l'app sont ceux de l'app. Un type interne que la
bibliothèque ouvre à l'app avec `InternalsVisibleTo` traverse comme le fait un type public. Cette
déclaration nomme l'ASSEMBLAGE de l'app, et la compilation connaît l'app par le nom auquel son projet
s'évalue, donc une app dont le fichier de projet pose un `<AssemblyName>` différent de son propre nom
est l'ami que la bibliothèque a nommé.

### Ce que charge une de ses bases

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class BundleHydration" src="src/eQuantic.UI.Server" -->

Un composant de l'app peut dériver d'une classe de la bibliothèque qui charge ses données sur le serveur, et une page peut
placer un composant de la bibliothèque qui le fait. Ce que l'un ou l'autre a chargé est dans le navigateur comme il était
sur le serveur, un champ privé de la bibliothèque compris, et aucun des deux projets n'écrit rien pour cela :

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

Le build écrit ce que porte un tel composant dans `_equantic/hydration.json`, à côté de son module, et le serveur le lit là.
`dotnet publish` l'emporte avec le reste du dossier, et un serveur qui ne le trouve pas dit dans son journal quel composant
et quelle base restent sans leurs données.

Le composant de la bibliothèque suit les règles que suit celui de l'app, dans le fichier de la bibliothèque elle-même : une
valeur du serveur que le build ne peut pas suivre est [`EQ2114`](Diagnostics-fr), et un objet que chaque côté fabrique pour
lui-même, rempli sur le serveur, est [`EQ2117`](Diagnostics-fr). Un type d'un paquet qui ne livre pas ses sources ne peut
pas être une base : rien ne l'écrit pour le navigateur, donc un composant ou un record qui en dérive est
[`EQ2004`](Diagnostics-fr), et toute autre classe qui en dérive l'est aussi, là où le code du navigateur la nomme. Une
classe que seul le serveur utilise se compile. Référencez le projet où la base est écrite.

### Ses icônes

*Depuis **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="IsInlinedGlyph" src="src/eQuantic.UI.Compiler" -->

Un composant de la bibliothèque peut dessiner un glyphe d'un pack d'icônes, et le bundle porte les données de ce
glyphe là où la bibliothèque le nomme, comme dans les pages de l'app. C'est le cas que l'app référence le pack
elle-même ou que seule la bibliothèque le fasse.

### Ses chaînes

Un composant de la bibliothèque lit ses chaînes depuis le `.resx` propre de la bibliothèque. Les
catalogues de l'app contiennent les clés qu'il a lues, dans chaque culture pour laquelle la
bibliothèque a un `.resx`, et aucune autre clé de ce catalogue. L'app et la bibliothèque peuvent avoir
chacune un `Strings` avec un `Title` : chaque lecture montre le texte de son propre projet.

### Écrire la bibliothèque

La bibliothèque est un projet .NET ordinaire. Une qui contient des composants référence la
bibliothèque de composants, à la version qu'a le SDK de l'app, et amène les fabriques dans la portée :

```xml
<Project Sdk="Microsoft.NET.Sdk">
    <ItemGroup>
        <!-- A plain .NET project: no eQuantic target fills a version here, so it states the one its app's SDK has -->
        <PackageReference Include="eQuantic.UI.Components" Version="(the SDK's version)" />
        <Using Include="eQuantic.UI.Components.UI" Static="true" />
    </ItemGroup>
</Project>
```

Un projet qui ne contient aucun composant, un Domain, ne référence rien d'eQuantic.UI.

### Ce qui n'est pas encore là

- Un `[Page]` ou un `[ServerAction]` déclaré dans la bibliothèque
  ([#819](https://github.com/eQuantic/equantic-ui/issues/819)).
- Ce qu'un générateur de source écrit dans la bibliothèque n'atteint pas la compilation
  ([#820](https://github.com/eQuantic/equantic-ui/issues/820)).
- Un statique d'un type d'un PAQUET, pour lequel la compilation n'a pas de source, est refusé là où
  une page le lit, l'appelle ou le construit (`EQ2004`) : lisez-le dans une `[ServerAction]`, ou
  référencez le projet où il est écrit.

`samples/SharedLibrary` est cette section en trois projets : une app web, la bibliothèque qu'elle
référence et le projet que cette bibliothèque référence.

## Développer le framework : aucun paquet du tout

Une compilation depuis l'arbre propre du dépôt, les samples, un scaffold en cours de test, ne passe
jamais par un paquet. (Le site web n'est PAS l'un de ceux-là : `equantic-web` consomme des paquets
publiés par `global.json`, comme tout autre consommateur. La section d'après la suivante est comment
un dépôt hors de cet arbre obtient quand même la boucle sans paquets.) `Sdk.props` voit l'arbre de
sources à côté de lui et échange chaque `PackageReference` contre un `ProjectReference` ;
`Sdk.targets` lance l'`eqc` et l'`eqicon` que le graphe vient de construire, et copie `runtime.js`
depuis `src/eQuantic.UI.Server/wwwroot/runtime.js`, que le `BundleRuntime` du projet Server écrit avant
chaque compilation du Server. Il n'y a aucun dépôt local à remplir, aucun cache à vider, et aucune
étape de pack entre une modification et le sample qui la montre :

```bash
dotnet build samples/DefaultUIDashboard
```

Le mécanisme, `_EqSourceTree` et les arêtes d'outils, est décrit dans
[Architecture des paquets](PackageArchitecture-fr#scénario-de-développement-arbre-de-sources). La section
ci-dessous est pour l'AUTRE question : la modification survit-elle au vrai chemin du consommateur ?

### Le langage dans lequel le framework est écrit

Les projets du framework lui-même (ceux qui sont directement dans `src/` et `tests/`) sont écrits en C# 15
sur .NET 10. La restauration apporte le compilateur, `Microsoft.Net.Compilers.Toolset` 5.9.0, si bien
qu'un contributeur n'installe rien et que `global.json` reste où il est. Son `LangVersion` est `preview`,
parce que 5.9.0 ne connaît pas encore `15`, et le compilateur de .NET 11 (5.12.0) ne se charge pas dans le
MSBuild du SDK .NET 10. Un projet qui déclare un `union` ou un type `closed` définit
`<EqCSharp15Types>true</EqCSharp15Types>`, qui y compile, internes, les trois types que le langage
demande au runtime.

Rien de cela n'atteint une app. Les samples et les modèles compilent avec le compilateur du SDK .NET
lui-même et C# 14, les paquets ne dépendent d'aucun compilateur, et aucun type qu'une app voit n'est un
union ni un type closed : un test lit les assemblys publiés et échoue sur un seul. Un IDE dont le Roslyn est plus ancien peut
souligner la nouvelle syntaxe dans le code du framework alors que le build passe.

## La même boucle depuis UN AUTRE dépôt

Une app développée aux côtés du SDK, un dépôt consommateur et non un sample, veut la même chose que ce
que les samples obtiennent : modifier le framework, recompiler l'app, le voir. Elle peut l'avoir, et
le mécanisme est celui que les samples utilisent déjà plutôt que quoi que ce soit de nouveau.
`_DevRootDir` est relatif à l'endroit où `Sdk.props` SE TROUVE PHYSIQUEMENT, donc importer le SDK par
chemin depuis n'importe où pose la sonde dans l'arbre et le mode développement s'allume.

Quatre choses là-dessus ne se devinent pas, et chacune a été mesurée plutôt que raisonnée.

**Le mode développement n'atteint que le projet qui importe le SDK.** Dans une solution d'une tête
plus des bibliothèques, basculer la tête seule vous donne la pire moitié du marché : l'app TOURNE
contre votre arbre de travail tandis que les bibliothèques COMPILENT encore contre le paquet épinglé,
donc au moment où vous changez une API, la chose pour laquelle la boucle existe, les bibliothèques
compilent proprement et l'app échoue à l'exécution sur un membre manquant. Chaque projet qui référence
eQuantic.UI doit se dédoubler.

**La propriété doit être posée avant l'import du SDK, donc `Directory.Build.props` est trop tard pour
la tête.** `Directory.Build.props` est importé par les props propres de `Microsoft.NET.Sdk`, que le SDK
eQuantic importe en haut de lui-même : au moment où il est lu, l'`<Import>` conditionnel de la tête a
déjà été évalué et sauté. Cela échoue EN SILENCE : vous obtenez des paquets publiés en croyant être
sur l'arbre, et vous le découvrez en déboguant autre chose.

**Un fichier de props partagé importé à la fois par la tête et par `Directory.Build.props` a besoin
d'une sentinelle**, sinon MSBuild lève `MSB4011` pour le second import.

**Le bras des paquets publiés a besoin de `global.json`.** Sans que `msbuild-sdks` épingle une
version, le repli échoue avec `MSB4236: The SDK could not be found` et un message du résolveur qui ne
mentionne pas l'épinglage manquant.

La forme entière, quatre fichiers :

```xml
<!-- EqDev.props — la seule définition, lue par la tête ET par Directory.Build.props -->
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
<!-- La TÊTE : un <Project> nu, parce que l'attribut Sdk ne peut pas porter de Condition -->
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
<!-- Chaque BIBLIOTHÈQUE qui référence eQuantic.UI se dédouble de la même façon -->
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

Vérifiez que cela a pris, plutôt que de le supposer : l'échec est silencieux :

```bash
dotnet msbuild src/App/App.csproj -getProperty:_EqSourceTree          # true
dotnet msbuild src/Lib/Lib.csproj -t:ResolveReferences -getItem:ReferencePath | grep Primitives
# → .../equantic-ui/src/eQuantic.UI.Primitives/bin/... et NON ~/.nuget/packages/
```

Ce que cela coûte : la première compilation compile le framework entier depuis la source, et un arbre
cassé devient une compilation d'app cassée. La garde `Exists(...)` est ce qui maintient la CI et un
clone propre sur des paquets publiés.

**Ajouter votre propre projet à votre propre solution peut y entraîner ce dépôt.** `dotnet sln add`
lit le csproj, voit les `ProjectReference` du mode développement et tire `eQuantic.UI.Primitives`,
`Components` et le pack d'icônes dans VOTRE `.sln`. Inoffensif jusqu'à ce que quelqu'un compile le
bras de repli, où ces chemins n'existent pas et la solution cesse de se charger. Vérifiez le `.sln`
après avoir ajouté un projet, ou ajoutez avec `--in-root` et gardez les références dehors.

## Consommer un SDK non publié depuis des paquets locaux

*Depuis **0.2.0-preview.45***  <!-- eq:since 0.2.0-preview.45 symbol="GetDirectories('$(_NuGetCache)', 'equantic.*')" src="Directory.Build.targets" -->

Validez une modification du framework dans une VRAIE app, paquets, `global.json`, restore, tout le
chemin du consommateur, sans couper une version ni lancer un pipeline. Le premier consommateur de la
piste W a prouvé sa migration ainsi : des images identiques octet pour octet depuis la compilation du
paquet et depuis la compilation de la source.

Dans le checkout du framework :

```bash
dotnet pack -c Release -p:PackageVersion=1.0.0-dev -o artifacts/local-feed
```

`1.0.0-dev` n'entre jamais en collision avec une version publiée, les deux SDK dérivent la version de
chaque paquet frère de la leur, et ni les samples ni les tests ne s'empaquettent : le dépôt est tout
produit. Dans l'app :

- `global.json` : `{ "msbuild-sdks": { "eQuantic.UI.Sdk.Native": "1.0.0-dev" } }` (ou `eQuantic.UI.Sdk`)
- `nuget.config` : `<clear />`, puis le dépôt local D'ABORD, nuget.org ensuite
- le fichier de projet : `Sdk="eQuantic.UI.Sdk.Native"`, sans attribut de version

Après chaque repack, videz la copie en cache et restaurez de nouveau : NuGet ne retélécharge jamais une
version qu'il a déjà. `EqClearCache` vit dans le `Directory.Build.targets` du framework, donc
lancez-le depuis ce checkout (il atteint chaque projet par la solution) ; il retire chaque paquet
`equantic.*` du cache NuGet de façon réactive :

```bash
dotnet msbuild -t:EqClearCache
```

```bash
dotnet restore --force
```

Preuve sans affichage pour une app native, aucune fenêtre nécessaire :
`--Eq:Photon:ScreenshotPath out.png`.

## Fichiers clés

| Fichier               | Responsabilité                                                   |
| --------------------- | ---------------------------------------------------------------- |
| `Sdk/Sdk.props`       | Ajoute les paquets du framework, ou, à côté d'un arbre de sources, les PROJETS du framework et les deux arêtes d'outils (`_EqSourceTree`) |
| `Sdk/Sdk.targets`     | Trouve les outils (`_EqSourceTree` : la compilation de l'arbre ou le `tools/` du paquet), résout Bun, installe les items `<BunPackage>`, compile les composants (avec les source maps qu'`EqSourceMaps` demande, et aucune dans une publication), copie runtime.js, écrit les vecteurs et l'icône de l'app, définit son dossier de sortie en static web assets ; échoue par nom quand un outil manque (EQ4001, EQ4002) |
| `Runtime.csproj`      | Le TypeScript du runtime et sa preuve : `-t:TestRuntime` lance `bun install --frozen-lockfile`, `tsc` et `vitest run` par le bun embarqué. Il n'empaquette rien et n'est pas empaqueté (`IsPackable=false`) |
| `Server.csproj`       | Le seul écrivain du runtime : empaquette `boot.ts` → `wwwroot/runtime.js` avant chaque compilation, l'embarque (servi à `/_equantic/runtime/<set hash>/runtime.js`) et empaquette le même fichier comme `tools/runtime/runtime.js` |
| `Runtime.{Os}{Arch}.csproj` | Empaquette l'exécutable Bun compressé pour un OS et une architecture |
| `Sdk.csproj`          | Empaquette `Sdk/`, et rassemble `eqc` et `eqicon` dans `tools/net10.0/` depuis les projets d'outils qu'il référence comme arêtes |

## Cibles MSBuild (ordre d'exécution)

### Dans le SDK (consommateur)

Dans l'ordre où elles tournent dans un `dotnet build` :

1. **EqRequireIconTool** / **EqVectors** - Quand `Assets/` existe, avant la compilation du C# : échoue avec `EQ4001` si `eqicon.dll` manque, sinon écrit `Assets/**/*.svg` comme `Vectors.g.cs`
2. **CoreCompile** - La compilation du C# de l'app, la cible propre du SDK .NET ; tout ce qui est en dessous tourne après elle
3. **ResolveBunZipPath** - Trouve le .zip de Bun dans le cache NuGet (ou à côté du SDK dans un arbre de sources)
4. **EnsureBunExtracted** - Décompresse l'exécutable dans le cache de l'utilisateur, dans un dossier nommé par le SHA-256 du zip, jamais à côté du zip (`UnpackProgram`)
5. **ResolveBunPath** - Définit `$(BunPath)` pour la suite
6. **InstallBunPackages** - Installe les items `<BunPackage>` par `bun add` (voir [BunPackage](BunPackage))
7. **EqRequireCompiler** - Échoue avec `EQ4002` quand `eqc.dll` n'est pas là où `EqcCliPath` le dit
8. **EqCompile** - Transpile C# → TypeScript → JavaScript
9. **EqCopyRuntime** - Copie le runtime.js servi depuis le paquet Server (à côté d'un arbre de sources, le `wwwroot/runtime.js` du projet Server) vers wwwroot/\_equantic/, et supprime un `equantic.css` qu'un SDK antérieur y a laissé
10. **EqWebAppIcon** - Quand une icône d'app est déclarée : écrit les tailles de l'icône, le `favicon.ico` de l'onglet et le manifeste web
11. **_EqOutputAsStaticWebAssets** - Définit `wwwroot/_equantic/` en static web assets d'après ce que 8 à 10 ont écrit, les cartes laissées dehors

Les étapes 3 à 10 tournent où elles tournent à cause de la dernière.
`_EqOutputAsStaticWebAssets` s'accroche à
`$(GenerateComputedBuildStaticWebAssetsDependsOn)`, le crochet propre du pipeline static web assets
pour les actifs qu'une compilation génère, qui tourne après `CoreCompile` et avant que le pipeline ne
résolve ses entrées, et elle dépend du compilateur, de la copie du runtime et de l'icône de l'app.
`EqCompile` déclare toujours `BeforeTargets="Build"`, et à ce moment-là elle a déjà tourné.

Le dossier n'est pas `Content` pour la même raison. Le pipeline enregistre ce que `wwwroot/` contient
pendant que le projet s'évalue, et la compilation réécrit ensuite ce dossier : un fichier enregistré
puis supprimé ferait échouer la compression de la publication suivante, et c'est chaque carte qu'une
compilation Release retire, et chaque chunk partagé que bun renomme quand un composant que deux pages
partagent change, dans la séquence la plus ordinaire qui soit : modifier, puis publier. Défini depuis le
disque une fois que ses écrivains ont tourné, le dossier atteint la compression, les manifestes et la
publication tel que cette compilation l'a écrit, et cela seulement. Une publication `--no-build` charge
le manifeste de la compilation à la place, donc elle porte les fichiers que la dernière compilation a
écrits. Avec `EqEnableCompilation=false` aucune des deux moitiés ne s'applique, et les fichiers
du dossier restent du `Content` ordinaire.

### Dans le SDK (publication du consommateur)

1. **_EqKeepSourceMapsOutOfPublish** - Après `ComputeResolvedFilesToPublishList` : sort chaque `.map` sous `wwwroot/_equantic/` de `ResolvedFileToPublish`, quoi que dise `EqSourceMaps`. Les cartes ne sont pas non plus parmi les web assets ci-dessus, donc ceci est la seconde ligne

### Dans Runtime (`-t:TestRuntime`)

1. **ResolveBunForRuntime** - Trouve le Bun embarqué dans l'arbre de sources
2. **TestRuntime** - `bun install --frozen-lockfile`, puis `tsc` et `vitest run`. Rien n'est empaqueté ici

### Dans Server (compilation du paquet)

1. **ResolveBunForServer** - Trouve le Bun embarqué dans l'arbre de sources
2. **BundleRuntime** - Compile boot.ts → wwwroot/runtime.js, avant chaque compilation
3. **CollectServedRuntime** - Au pack, met le wwwroot/runtime.js que la compilation a écrit sous tools/runtime/runtime.js, et n'empaquette plus jamais

## Architecture des paquets et auto-suffisance

eQuantic.UI suit une **architecture de paquets auto-suffisante** où chaque paquet gère ses propres artefacts. Le SDK agit en orchestrateur, en référençant les autres paquets par les propriétés `$(Pkg*)` de NuGet.

### Principes de l'architecture

**Avant (problématique) :**

```
SDK Package ❌
├─ Embedded runtime.js (copied from Server)
└─ Embedded *.cs files (copied from Components)
```

Problèmes : couplage fort, conflits de version, duplication d'artefacts

**Après (correct) :**

```
Server Package ✅
└─ tools/runtime/runtime.js (the runtime it serves, as a file)

Components Package ✅
└─ tools/strings/*.resx (les textes que disent les composants)

SDK Package ✅
└─ References other packages via $(PkgeQuantic_UI_*)
```

Bénéfices : découplage, versionnage correct, aucune duplication

### Déploiement de runtime.js

**1. Empaquetage (développement)**

Chaque compilation d'**eQuantic.UI.Server** écrit le bundle, et le compilateur l'embarque ; au pack une
cible rassemble le même fichier. Un `<Content Condition="Exists(…)">` statique serait évalué avant que
le bundle n'existe dans une compilation propre, et la cible rassemble ce que la compilation a écrit
sans empaqueter de nouveau, donc un pack sans compilation ne peut pas écrire un second bundle après
l'embarquement :

```xml
<!-- eQuantic.UI.Server.csproj -->
<PropertyGroup>
  <TargetsForTfmSpecificContentInPackage>$(TargetsForTfmSpecificContentInPackage);CollectServedRuntime</TargetsForTfmSpecificContentInPackage>
</PropertyGroup>

<ItemGroup>
  <!-- une SORTIE DE COMPILATION, jamais un fichier commité -->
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

Le paquet qui sert le runtime est celui qui le livre, donc ce qu'une app reçoit et ce que sa
compilation copie sont un seul fichier.

**2. Déploiement (compilation du consommateur)**

Pendant `dotnet build`, la cible **EqCopyRuntime** du SDK s'exécute :

```xml
<!-- Sdk/Sdk.targets -->
<Target Name="EqCopyRuntime" AfterTargets="EqCompile"
        Condition="'$(EqEnableCompilation)' == 'true'">
  <PropertyGroup>
    <!-- Le fichier du paquet Server, par une propriété NuGet -->
    <_RuntimeSourcePath Condition="'$(PkgeQuantic_UI_Server)' != ''">$(PkgeQuantic_UI_Server)/tools/runtime/runtime.js</_RuntimeSourcePath>

    <!-- À côté d'un arbre de sources : la sortie de compilation du projet Server -->
    <_RuntimeSourcePath
        Condition="'$(_RuntimeSourcePath)' == '' And Exists('$(MSBuildThisFileDirectory)../../eQuantic.UI.Server/wwwroot/runtime.js')">$(MSBuildThisFileDirectory)../../eQuantic.UI.Server/wwwroot/runtime.js</_RuntimeSourcePath>

    <_RuntimeDestPath>$(MSBuildProjectDirectory)/$(EqOutputPath)runtime.js</_RuntimeDestPath>
  </PropertyGroup>

  <Error Text="eQuantic.UI: the served runtime was not found. It ships inside the eQuantic.UI.Server package (version $(_EqVersion)) at tools/runtime/runtime.js; try 'dotnet restore --force'."
         Condition="'$(_RuntimeSourcePath)' == '' Or !Exists('$(_RuntimeSourcePath)')" />

  <Copy SourceFiles="$(_RuntimeSourcePath)" DestinationFiles="$(_RuntimeDestPath)" SkipUnchangedFiles="true" />
  <!-- la feuille de styles de base qu'un SDK antérieur copiait ici, qu'aucune page ne liait -->
  <Delete Files="$(MSBuildProjectDirectory)/$(EqOutputPath)equantic.css" />
</Target>
```

Une app en marche ne lit jamais cette copie : le Server répond à `/_equantic/runtime/<set hash>/runtime.js` avec le bundle
qu'il embarque, avant les fichiers statiques. La copie est pour les outils qui chargent les modules
d'une app hors d'un serveur (l'aperçu de VS Code lit `wwwroot/_equantic/runtime/<set hash>/runtime.js`), et c'est
pourquoi c'est ce bundle, octet pour octet.

### Les textes des composants

**1. Empaquetage (développement)**

Pendant le `dotnet pack` d'**eQuantic.UI.Components** :

```xml
<!-- eQuantic.UI.Components.csproj -->
<ItemGroup>
  <Content Include="SdkResources*.resx" PackagePath="tools\strings\" />
</ItemGroup>
```

Le paquet Components embarque les textes que disent ses composants, et aucune source : la compilation d'une application lit les types dans l'assemblage.

**2. Compilation (compilation du consommateur)**

Pendant `dotnet build`, la cible **EqCompile** du SDK s'exécute :

```xml
<!-- Sdk/Sdk.targets -->
<Target Name="EqCompile" BeforeTargets="Build"
        DependsOnTargets="ResolveReferences;FindReferenceAssembliesForReferences;GenerateGlobalUsings">
  <PropertyGroup>
    <!-- Le paquet Components, par une propriété NuGet -->
    <_EqcLibraryStringsDir Condition="'$(PkgeQuantic_UI_Components)' != ''">$(PkgeQuantic_UI_Components)/tools/strings</_EqcLibraryStringsDir>

    <!-- Repli vers l'arbre de sources (développement seulement) -->
    <_DevComponentsDir>$(MSBuildThisFileDirectory)../../eQuantic.UI.Components</_DevComponentsDir>
    <_EqcLibraryStringsDir
        Condition="'$(_EqcLibraryStringsDir)' == '' And Exists('$(_DevComponentsDir)')">$(_DevComponentsDir)</_EqcLibraryStringsDir>
  </PropertyGroup>

  <Error Text="eQuantic.UI: the component library's strings were not found. They ship inside the eQuantic.UI.Components package (version $(_EqVersion)) at tools/strings/; try 'dotnet restore --force'."
         Condition="'$(_EqcLibraryStringsDir)' == '' Or !Exists('$(_EqcLibraryStringsDir)')" />

  <!-- Ce qu'on remet à eqc est un fichier, un argument par ligne, parmi eux les assemblages exacts
       contre lesquels csc compile (refs), pour que le modèle sémantique d'eqc corresponde à la
       vraie compilation -->
  <WriteLinesToFile File="$(_EqcArgumentsPath)" Lines="@(_EqcArgument->'%(Value)')" Overwrite="true" />
  <!-- Deux arguments : le compilateur, et ce fichier par son chemin complet -->
  <RunProgram Program="dotnet" Arguments="@(_EqcStartArgument)" />
</Target>
```

Dans `Sdk.targets` ce sont trois cibles, enchaînées : ce qu'eqc lit (le dossier de l'application, les textes de la bibliothèque et les
listes des références, les packs d'icônes et les projets référencés), le fichier de réponse, et eqc
lui-même. eqc est démarré avec `RunProgram`, la tâche avec laquelle le SDK démarre chaque programme : le
compilateur et le fichier de réponse par son chemin complet, comme une liste d'arguments, sans aucun
shell entre la compilation et le programme. L'`Exec` propre de MSBuild écrit sa commande dans un script
qu'un shell lit d'abord, et ce shell lit un nom d'assemblage `Cash$Flow` comme `Cash`. Donc un nom ou un
dossier contenant un `$`, un accent grave ou un guillemet, simple ou double, atteint eqc tel quel, et
bun après lui, auquel eqc remet chaque chemin comme un argument à lui (*Depuis 0.2.0-preview.62*).

Il en va de même pour chaque autre programme que les deux SDK démarrent : le `chmod` et le `bun add` de
bun, `eqicon`, `git` dans un arbre de sources, et sur macOS `codesign`, `ditto`, `notarytool`, `stapler`
et `hdiutil`. Un argument est un item dont la métadonnée `Value` tient le texte, après sa métadonnée
`Option` quand elle en nomme une, donc MSBuild ne le coupe ni à un point-virgule ni n'étend un joker
dedans. Les tâches sont livrées dans les paquets du SDK, sous `tools/netstandard2.0/`, et un programme
qui échoue sans erreur à lui est `EQ4004`, en nommant les arguments avec lesquels il a été démarré.

`BeforeTargets="Build"` est le plus tard que la cible puisse tourner. Dans une compilation elle tourne
plus tôt, juste après `CoreCompile`, parce que la cible qui définit le dossier de sortie en static web
assets dépend d'elle (voir l'ordre d'exécution ci-dessus).

### Bénéfices architecturaux clés

- **Découplage** : le SDK n'embarque pas d'artefacts d'autres paquets
- **Versionnage correct** : le SDK lit les artefacts de la version que NuGet a résolue, il ne porte jamais une copie qui pourrait être en désaccord avec le paquet installé
- **Aucune duplication** : chaque artefact n'existe que dans son paquet d'origine
- **Souplesse** : les paquets évoluent indépendamment sans couplage fort
- **Interface claire** : le SDK référence les paquets par des propriétés NuGet bien définies (`$(Pkg*)`)
- **Repli de développement** : les chemins de l'arbre de sources fonctionnent pour le développement du framework

### Le cœur du runtime et le runtime de développement

*Depuis **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="runtime.modules.json" src="src/eQuantic.UI.Server" -->

Une page atteint le runtime comme un unique module nu, `@equantic/runtime`, que l'import map du shell pointe vers
`/_equantic/runtime/<set hash>/runtime.js`. Ce fichier est l'entrée du CŒUR, et le cœur est l'entrée et les chunks
qu'elle importe statiquement, que le navigateur télécharge avec elle ; la section ci-dessous dit comment l'ensemble est
construit. Une seconde entrée, `runtime.dev.js`, est le même cœur avec la boucle de développement (la surcouche d'erreurs
et la capture des champs d'une page autour d'un hot reload), écrite depuis `boot.dev.ts` par le même build ; l'import map
du serveur la nomme à sa place en Development et sous hot reload, donc une page de production ne charge aucun octet de la
boucle de développement. Les deux entrées importent les mêmes chunks du cœur, donc la boucle lit les propres classes du
runtime et `instanceof` répond vrai.

**Ce que le cœur respecte**

- **Ce qu'une page charge d'abord** : le cœur, et rien de la bibliothèque de composants, dont les modules arrivent avec la page qui les atteint. [Performance](Performance-fr) donne le cœur mesuré à chaque étape depuis 0.2.0-preview.80 et ce que télécharge chaque page du sample du dashboard.
- **Taille** : un budget, pas un nombre cité ici. `ServedRuntimeBudgetTests` compresse en gzip chaque fichier du cœur tel que le Server l'embarque (`CompressionLevel.SmallestSize`), les additionne et compare la somme au relevé dans `tests/eQuantic.UI.Server.Tests/Budgets/served-runtime.json` : une croissance au-delà de 1 % échoue, et de même un rétrécissement au-delà de 5 %, ce qui verrouille un gain. Un changement qui dépasse l'un des deux écrit son propre delta à côté de la base, `Budgets/served-runtime/<branch>.json`, avec `EQ_UPDATE_RUNTIME_BUDGET=1` et `EQ_RUNTIME_BOUGHT` qui dit ce que les octets ont acheté, et une release additionne les deltas dans la base (`./scripts/fold-runtime-budget.sh`), si bien que deux pull requests ne réécrivent jamais le même nombre

Les modules de page sont le cas inverse. eqc lance bun avec `--splitting`, donc ce que deux modules ou
plus partagent est un chunk nommé d'après l'un d'eux avec un hachage (`NotFoundScreen-<hash>.js` dans
le sample du dashboard est son shell de console, pas un second type de ce nom), et il se charge une
fois, avec la première page qui en a besoin. Leurs tailles sont rapportées plutôt que bornées, puisque
un module de page est le code propre de l'app : la CI écrit la taille de chacun, brute et gzippée,
dans le résumé du job de chaque pull request.

bun calcule ce hachage d'après ce que le chunk contient et d'après le chemin de chacun de ses modules,
pris du dossier où bun tourne. Donc eqc lance bun dans le dossier du projet, où qu'eqc lui-même
tourne, et un chunk garde son nom d'une compilation à la suivante tant que ce qu'il contient reste le
même.

#### Deux builds du Server en même temps

*Depuis **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="RuntimeSetLock" src="src/eQuantic.UI.Compiler" -->

Deux builds du Server depuis un même checkout, dans deux configurations quelconques (`dotnet watch` qui recompile
Debug à côté de `dotnet test -c Release`), écrivent l'ensemble l'un après l'autre. `eqc runtime-set` tient son dossier
de travail et `wwwroot/runtime/` pendant toute son exécution, quelle que soit la façon dont un build les nomme, par un
lien ou dans une autre casse, et le second build attend, en disant « another build is writing the runtime's set », puis
trouve l'ensemble en place. Un build qui ne peut pas les tenir en dix minutes échoue, en nommant le dossier et le
processus qui le tient.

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
