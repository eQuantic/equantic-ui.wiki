# Système de gestion des assets

> 🌐 Cette page en : [English](Assets) · [Português](Assets-pt-BR) · [Español](Assets-es) · **Français** · [Deutsch](Assets-de)

eQuantic.UI fournit un système déclaratif de dépendances d'assets qui permet aux composants de déclarer les scripts et feuilles de styles dont ils ont besoin. Les assets sont collectés automatiquement pendant le SSR, dédupliqués, et injectés dans le `<head>` de la page.

## Vue d'ensemble

Le système résout un problème courant : les composants qui dépendent de bibliothèques externes (Prism.js, Chart.js, etc.) ont besoin que leurs scripts et leur CSS soient chargés, mais ne devraient pas incorporer de balises `<script>` en ligne dans le HTML qu'ils rendent. À la place, ils **déclarent** leurs dépendances, et le framework s'occupe de l'injection.

```
Parcours de l'arbre de composants → Collecter IRequireAssets → Collecter IComponentAssetProvider<T> → Dédupliquer → Injecter dans <head>
```

## Types centraux

Tous les types sont dans `eQuantic.UI.Server.Assets`.

### IAsset

L'interface de base de tous les types d'assets.

```csharp
public interface IAsset
{
    string Key { get; }      // Clé unique pour la déduplication
    string? Id { get; }      // Id HTML facultatif, pour manipuler côté client
    string Render();         // Se rend comme une balise HTML
}
```

### Implémentations d'assets

| Type | Sortie | Format de la clé |
|------|--------|-----------|
| `ScriptAsset` | `<script src="..." defer></script>` | `script:{Src}` |
| `InlineScriptAsset` | `<script>...</script>` | `inline-script:{hash}` |
| `StylesheetAsset` | `<link rel="stylesheet" href="...">` | `stylesheet:{Href}` |
| `InlineStyleAsset` | `<style>...</style>` | `inline-style:{hash}` |

Tous les types acceptent un paramètre `Id` facultatif pour manipuler le DOM côté client :

```csharp
new StylesheetAsset("https://cdn.example.com/theme.css", Id: "theme-css")
// Rend : <link rel="stylesheet" href="https://cdn.example.com/theme.css" id="theme-css">
```

### AssetBuilder

Le builder fluide passé aux composants pour déclarer leurs dépendances :

```csharp
public class AssetBuilder
{
    AssetBuilder AddScript(string src, bool defer = true, string? id = null);
    AssetBuilder AddInlineScript(string content, string? id = null);
    AssetBuilder AddStylesheet(string href, string? id = null);
    AssetBuilder AddInlineStyle(string content, string? id = null);
}
```

### AssetCollection

Collecte et déduplique les assets. L'ordre de rendu est optimisé : **le CSS d'abord, puis le JS** (le bon ordre de blocage du rendu).

```
StylesheetAsset → InlineStyleAsset → ScriptAsset → InlineScriptAsset
```

La déduplication utilise `TryAdd` avec la `Key` de l'asset, donc le premier enregistrement gagne.

## Deux motifs

### Motif 1 : IRequireAssets (auto-déclaratif)

Pour les composants qui **possèdent** leurs dépendances. Le composant lui-même déclare ce dont il a besoin.

```csharp
public class CodeBlock : StatelessComponent, IRequireAssets
{
    public void ConfigureAssets(AssetBuilder assets)
    {
        assets.AddStylesheet(
            "https://cdn.jsdelivr.net/npm/prismjs@1.29.0/themes/prism-tomorrow.min.css",
            id: "prism-theme");
        assets.AddScript("https://cdn.jsdelivr.net/npm/prismjs@1.29.0/prism.min.js");
    }
}
```

**Quand l'utiliser :**
- Les composants du framework (CodeBlock, graphiques, etc.)
- Les composants dont les dépendances sont intrinsèques
- Quand qui utilise le composant n'a pas besoin de connaître les bibliothèques sous-jacentes

### Motif 2 : IComponentAssetProvider\<T\> (fournisseur externe)

Pour associer des assets à des composants **de l'extérieur**, typiquement des composants tiers qui n'implémentent pas `IRequireAssets`.

```csharp
public class ChartJsAssetProvider : IComponentAssetProvider<ChartCanvas>
{
    public void ConfigureAssets(AssetBuilder assets)
    {
        assets.AddScript("https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js");
    }
}
```

**Enregistrement** (choisissez-en un) :

```csharp
// Option 1 : scan automatique (découverts seuls dans les assemblys scannés)
options.ScanAssembly(typeof(Program).Assembly);

// Option 2 : enregistrement manuel dans la DI
services.AddSingleton<IComponentAssetProvider<ChartCanvas>, ChartJsAssetProvider>();
```

**Quand l'utiliser :**
- Les composants tiers que vous ne pouvez pas modifier
- Les surcharges au niveau de l'application des assets d'un composant du framework
- Les composants venus de paquets externes

#### Nommé dans UIOptions

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="AddAssetProvider<" src="src/eQuantic.UI.Server" -->

Un fournisseur d'un assemblage que l'app ne balaye pas est nommé, et il l'emporte sur celui qu'un scan trouve :

```csharp
options.AddAssetProvider<ChartJsAssetProvider>();
```

### Priorité

Quand les deux motifs existent pour le même type de composant :

1. `IRequireAssets` s'exécute d'abord (la valeur par défaut du composant)
2. `IComponentAssetProvider<T>` s'exécute ensuite (le fournisseur externe)

La déduplication se fait par `Key` avec une sémantique de **premier arrivé gagnant**. Si vous avez besoin que le fournisseur surcharge l'asset par défaut d'un composant, utilisez une `Key` différente (par exemple une autre URL).

## Comment cela marche (la pipeline du SSR)

Pendant le rendu côté serveur, le serveur parcourt l'arbre de composants :

```
RenderPageAsync()
    ├── Crée l'AssetCollection
    ├── CollectAssets(rootComponent, assets, services, visited)
    │     ├── Vérifie IRequireAssets → ConfigureAssets()
    │     ├── Vérifie la DI pour IComponentAssetProvider<T> → ConfigureAssets()
    │     ├── Récurse dans component.Children
    │     └── Pour un StatelessComponent → Build() → récurse sur le résultat
    ├── Rend le HTML
    └── Renvoie la page avec ses Assets
```

Les assets sont ensuite fusionnés dans `HtmlShellOptions.HeadTags` avant de servir la page.

**Comportements clés :**
- **Déduplication par type** : chaque type de composant est traité une fois (via `HashSet<Type>`)
- **Déduplication par asset** : chaque clé d'asset est enregistrée une fois (via `Dictionary.TryAdd`)
- **Zéro surcoût** : les pages sans composant demandeur d'assets ne reçoivent aucune balise de plus
- **Dégradation élégante** : si `Build()` échoue (par exemple à cause d'une DI manquante), le composant est sauté

## Enregistrement automatique

Les implémentations d'`IComponentAssetProvider<T>` sont découvertes seules pendant `AddUI()` :

```csharp
builder.Services.AddUI(options =>
{
    options.ScanAssembly(typeof(Program).Assembly);  // Trouve les fournisseurs ici
});
```

Le scan cherche toutes les classes non abstraites qui implémentent `IComponentAssetProvider<T>` dans les assemblys scannés et les enregistre en singletons via `TryAddSingleton`.

Les enregistrements explicites via `AddAssetProvider<T>()` ont la priorité sur ceux scannés automatiquement (ils sont enregistrés d'abord).

## Exemple du monde réel : CodeBlock

*Depuis **0.2.0-preview.1***  <!-- eq:since 0.2.0-preview.1 symbol="record ScriptAsset" -->

Le composant `CodeBlock` démontre le motif complet :

```csharp
public class CodeBlock : StatelessComponent, IRequireAssets
{
    public void ConfigureAssets(AssetBuilder assets)
    {
        // Feuille de styles avec un id, pour changer de thème dynamiquement
        assets.AddStylesheet(
            "https://cdn.jsdelivr.net/npm/prismjs@1.29.0/themes/prism-tomorrow.min.css",
            id: "prism-theme");

        // Les scripts centraux de Prism.js
        assets.AddScript("https://cdn.jsdelivr.net/npm/prismjs@1.29.0/prism.min.js");
        assets.AddScript("https://cdn.jsdelivr.net/npm/prismjs@1.29.0/plugins/autoloader/prism-autoloader.min.js");

        // Fonctions utilitaires + bascule automatique entre thème clair et sombre
        assets.AddInlineScript(
            "function copyToClipboard(id){...}" +
            "function toggleCodeBlock(id){...}" +
            "(function(){" +
                "function updateTheme(){...}" +    // Bascule entre prism.css et prism-tomorrow.css
                "updateTheme();" +
                "new MutationObserver(function(){updateTheme()})" +
                    ".observe(document.documentElement,{attributes:true,attributeFilter:['class']});" +
            "})();"
        );
    }
}
```

Qui développe utilise simplement `new CodeBlock(code, "csharp")`, et les scripts de Prism.js, le CSS, la bascule de thème et les fonctions utilitaires sont tous gérés automatiquement.

## L'icône de l'application, dessinée en C# (`IAppIcon`)

*Depuis **0.2.0-preview.68***  <!-- eq:since 0.2.0-preview.68 symbol="enum AppIconUse" src="src/eQuantic.UI.Primitives" -->

L'icône est un composant comme un autre, dans le même vocabulaire, donc elle ne s'écarte pas de la
marque que l'application dessine déjà. Elle vit dans `Assets/AppIcon.cs` et s'écrit comme n'importe
quel autre fichier de l'application : les usings avec lesquels l'application compile lui parviennent,
et le catalogue des SVG de l'application aussi, sur le web et sur chaque appareil, donc une marque qui
existe comme artwork est dessinée à partir de lui plutôt que redessinée en formes :

```csharp
using eQuantic.UI.Primitives;

public sealed class AppIcon : IAppIcon
{
    public VisualNode Build(ComponentContext context, AppIconUse use) =>
        Drawing(use == AppIconUse.Small ? Vectors.Favicon : Vectors.Launcher, SizeValue.Fill, label: "Acme");
}
```

`use` dit où l'icône est dessinée. `AppIconUse.Launcher` est ce qu'affiche un écran d'accueil, un dock,
une barre des tâches ou une invitation à installer. `AppIconUse.Small` est l'onglet d'un navigateur, où
une seconde découpe de la marque, transparente et aux traits plus larges, se lit encore là où le carré
entier du launcher serait une tache. Une application avec un seul artwork ne lit rien de `use` et le
dessine pour les deux. Un PNG de designer, `Assets/AppIcon.png` en 1024 sur 1024, sert aussi aux deux.

Deux limites pour celle du launcher, toutes deux du support et non du framework :

- **Remplissez tout le carré, opaque.** Une icône transparente est composée sur ce que le launcher
  affiche, qui n'est jamais ce contre quoi vous l'avez dessinée.
- **Ni état, ni interaction.** Elle est construite une fois ; un gestionnaire d'appui sur une icône est
  un gestionnaire que personne n'atteint. Restez-en aux formes, aux dégradés et à une ou deux lettres au
  plus, car à la taille qu'affiche vraiment un écran d'accueil, tout ce qui est plus fin est une tache.

Le build la rastérise dans chaque taille que veut chaque plateforme, et lie celles du web dans chaque
page sans aucune balise écrite par l'application : les icônes d'installation et leur manifeste, le 180
qu'iOS épingle sur un écran d'accueil, et `favicon.ico`, les 16, 32 et 48 de l'onglet, à partir de la
petite découpe avec sa transparence conservée. Le serveur répond `/favicon.ico` à la racine à partir de
lui, que tout navigateur et tout crawler demandent quel que soit le lien de la page, et un
`wwwroot/favicon.ico` propre à l'application gagne toujours. L'artwork est dessiné de la même façon sur
toute machine, Linux compris, donc l'icône avec laquelle une image de conteneur est construite est celle
dessinée sur un portable.
