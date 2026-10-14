# Débogage et outils de développement

> 🌐 Cette page en : [English](Debug) · [Português](Debug-pt-BR) · [Español](Debug-es) · **Français** · [Deutsch](Debug-de)

eQuantic.UI fournit des outils de débogage professionnels semblables à ceux de Next.js, avec des fonctions réservées au développement qui vous aident à repérer et corriger les problèmes vite.

## 🔍 Détection du mode développement

Le framework détecte l'environnement automatiquement avec `IWebHostEnvironment.IsDevelopment()` et l'expose au navigateur par :

```javascript
window.__EQ_DEV__; // true in development, false in production
```

Tous les outils de développement sont chargés conditionnellement selon ce drapeau.

## 📝 Système de logger

Le logger fournit une journalisation cohérente et préfixée qui ne sort qu'en mode développement.

### Utilisation

```typescript
import { logger } from "@equantic/ui-runtime";

// Développement seulement (silencieux en production)
logger.debug("Component state:", state);
logger.info("API call completed");

// Journalise toujours (même en production)
logger.warn("Deprecated API used");
logger.error("Failed to load data:", error);
```

### Niveaux de journalisation

| Méthode   | Sortie        | Production  | Préfixe         |
| --------- | ------------- | ----------- | --------------- |
| `debug()` | Console debug | ❌ Silencieux | `[eQuantic.UI]` |
| `info()`  | Console info  | ❌ Silencieux | `[eQuantic.UI]` |
| `warn()`  | Console warn  | ✅ Toujours  | `[eQuantic.UI]` |
| `error()` | Console error | ✅ Toujours  | `[eQuantic.UI]` |

### Filtrer les journaux

Dans les DevTools du navigateur, vous pouvez filtrer par le préfixe :

```
[eQuantic.UI]
```

### Implémentation

Le logger est implémenté dans `src/eQuantic.UI.Runtime/src/utils/logger.ts` :

```typescript
const isDev = typeof window !== "undefined" && window.__EQ_DEV__;

export const logger = {
  debug(...args: any[]) {
    if (isDev) console.debug("[eQuantic.UI]", ...args);
  },

  info(...args: any[]) {
    if (isDev) console.info("[eQuantic.UI]", ...args);
  },

  warn(...args: any[]) {
    console.warn("[eQuantic.UI]", ...args);
  },

  error(...args: any[]) {
    console.error("[eQuantic.UI]", ...args);
  },
};
```

## 🚨 Surcouche d'erreurs

La surcouche d'erreurs fournit une interface d'erreur en plein écran, à la manière de Next.js, qui apparaît automatiquement quand des erreurs surviennent à l'exécution.

### Caractéristiques

- **Capture automatique** : attrape les erreurs non gérées et les rejets de promesses
- **Piles d'appels C#** ✨ : la surcouche **comprend les source maps** : elle récupère le `.js.map` de
  chaque bundle, le décode (`src/dev/source-map.ts` + `src/dev/stack-remapper.ts`), et réécrit la pile
  d'appels comme les **cadres C#** d'origine, plus un extrait de la ligne de **source C#** en défaut.
  Elle retombe sur la vue JS si aucune carte n'est disponible. (C'est ce qui rend réelle la promesse
  « 0 connaissance de JS » au moment du débogage : un développeur C# voit du C#, pas du JavaScript
  transpilé.)
- **Prise en charge du clavier** : appuyez sur `Esc` pour fermer
- **Développement seulement** : n'apparaît jamais en production (chargée par un `import()` dynamique
  en développement)
- **UX propre** : en-tête rouge, police à largeur fixe, contenu défilable

### Quand elle apparaît

La surcouche d'erreurs s'affiche automatiquement pour :

1. **Erreurs non gérées** : toute exception non attrapée en JavaScript
2. **Rejets de promesses** : erreurs asynchrones non gérées

```javascript
// Ceci déclenchera la surcouche d'erreurs en mode développement
throw new Error("Something went wrong");

Promise.reject("Async error");

await fetch("/api/data"); // Si le fetch échoue et n'est pas attrapé
```

### L'interface de la surcouche d'erreurs

```
┌─────────────────────────────────────────────┐
│ ⚠️ Build Error                    Close (Esc)│
├─────────────────────────────────────────────┤
│                                             │
│ Error message here                          │
│                                             │
│ ┌─────────────────────────────────────────┐ │
│ │ Stack trace:                            │ │
│ │   at MyComponent.render (page.js:42)    │ │
│ │   at Reconciler.patch (reconciler.js:12)│ │
│ │   ...                                   │ │
│ └─────────────────────────────────────────┘ │
│                                             │
├─────────────────────────────────────────────┤
│ This error overlay only appears in          │
│ development. Fix the error to continue.     │
└─────────────────────────────────────────────┘
```

### Afficher une erreur à la main

Vous pouvez afficher des erreurs dans la surcouche à la main :

```typescript
import { errorOverlay } from "@equantic/ui-runtime/dev";

if (window.__EQ_DEV__) {
  errorOverlay.show({
    message: "Custom error message",
    stack: error.stack,
    componentStack: "Component hierarchy...",
  });
}
```

### Effacer la surcouche

```typescript
// Effacer par programme
errorOverlay.clear();

// Actions de l'utilisateur
// - Appuyer sur la touche Esc
// - Cliquer sur le bouton "Close"
```

### Implémentation

La surcouche d'erreurs est implémentée dans `src/eQuantic.UI.Runtime/src/dev/error-overlay.ts` :

```typescript
class ErrorOverlay {
  private overlay: HTMLDivElement | null = null;
  private errors: ErrorInfo[] = [];

  show(error: ErrorInfo) {
    if (!window.__EQ_DEV__) return; // Développement seulement

    this.errors.push(error);
    this.render();
  }

  clear() {
    this.errors = [];
    if (this.overlay) {
      this.overlay.remove();
      this.overlay = null;
    }
  }

  private render() {
    // Crée une surcouche en plein écran avec les détails de l'erreur
  }
}

export const errorOverlay = new ErrorOverlay();

// Capture automatique des erreurs
if (window.__EQ_DEV__) {
  window.addEventListener("error", (event) => {
    errorOverlay.show({
      message: event.message,
      stack: event.error?.stack,
    });
  });

  window.addEventListener("unhandledrejection", (event) => {
    errorOverlay.show({
      message: `Unhandled Promise Rejection: ${event.reason}`,
      stack: event.reason?.stack,
    });
  });
}
```

## 🛠️ Déboguer des composants

### DevTools du navigateur

Une compilation en Debug écrit une source map à côté de chaque module, liée depuis lui et portant le
C# dont le module est venu, donc le débogueur du navigateur montre le C# lui-même.

**Chrome DevTools :**

1. Ouvrez les DevTools (F12)
2. Allez dans l'onglet **Sources**
3. Trouvez le fichier C# dans l'arbre, nommé par son chemin dans le projet (`Pages/Home.cs`), jamais par celui de la machine de compilation
4. Posez des points d'arrêt directement dans la source C#
5. Inspectez l'état, les props et les variables locales

### Source maps

Ce que porte la carte d'un module est la propriété `EQuanticSourceMaps`, et sa valeur par défaut suit
la configuration :

| `EQuanticSourceMaps` | Par défaut pour | Ce que la compilation écrit |
| --- | --- | --- |
| `full` | Debug | une carte à côté de chaque module, liée depuis lui, avec le C# dedans, pour le débogueur du navigateur |
| `external` | (à demander) | une carte sans le C# et sans le lien, pour un rapporteur d'erreurs qui téléverse les cartes lui-même ; le `debugId` de bun est conservé |
| `none` | toute autre configuration | aucune carte, et aucun lien |

Une carte avec le C# dedans est la source du composant, le corps d'un `[ServerAction]` compris, et le
dossier de sortie est une racine web : c'est pourquoi seul Debug en écrit une. Quoi que dise la
propriété, une publication ne prend aucune carte de la sortie du compilateur. Pour garder des cartes
pour une compilation déployée, écrivez-les sans le C# :

```xml
<PropertyGroup Condition="'$(Configuration)' == 'Release'">
  <EQuanticSourceMaps>external</EQuanticSourceMaps>
</PropertyGroup>
```

eqc compose chaque carte lui-même, en C#, sans rien d'installé : bun mappe le JavaScript vers le
TypeScript qu'eqc a écrit, la carte V3 propre d'eqc mène de ce TypeScript au C#, et les deux
deviennent une carte du JavaScript que le navigateur exécute jusqu'au C#. Ses sources sont nommées
relativement à la carte et dans le projet, donc un débogueur montre le chemin propre du projet ; un
fichier venu de l'extérieur du projet (les sources d'un paquet dans le cache NuGet) est nommé par son
seul nom de fichier. Un module écrit depuis plus d'un fichier les nomme tous, avec leur propre C# :
une classe qui prend le default qu'une interface fournit mène les lignes du default vers le fichier de
l'interface, où le débogueur les montre (*Depuis 0.2.0-preview.60*). Une carte est du JSON quoi que
contienne le C#, un saut de page ou tout autre contrôle dans un commentaire compris (*Depuis
0.2.0-preview.60*). Une carte `full`, raccourcie :

```json
{
  "version": 3,
  "sources": ["../../Pages/Home.cs"],
  "sourcesContent": ["…the C# of Pages/Home.cs…"],
  "mappings": "AAAA;AACA;..."
}
```

Chaque instruction a un segment à elle (*Depuis 0.2.0-preview.58*) : un cadre ou un point d'arrêt
atterrit sur l'instruction C# qui a levé ou sur laquelle il a été posé, pas sur la première ligne de
sa méthode. Une ligne que le compilateur écrit de lui-même appartient à l'instruction qui l'a
produite : le `else if` d'un switch de motifs mappe vers son `case`, le dispose d'un `using` vers le
`using`, la condition d'un `do` vers elle-même, et les instructions d'une fonction locale et
l'expression d'un membre à corps d'expression vers leurs propres lignes. Le bloc d'une lambda mappe
instruction par instruction aussi (*Depuis 0.2.0-preview.60*), et ce qui suit le bloc sur sa ligne de
fermeture mappe de nouveau vers l'instruction. Cela vaut pour une lambda passée à une méthode
d'instance ou statique propre à l'app, à une méthode propre d'une liste (`ForEach`, `Find`,
`Exists`…) ou à `Where`, `Select`, `Any`, `All`, `Aggregate` et les autres opérateurs LINQ écrits
comme une seule forme, pour une dans une expression de collection (`children: [ … ]`), et pour une
tenue par une locale, une fonction locale ou un `delegate` ; et, depuis la même version, pour une
dans un membre à corps d'expression, une création d'objet, un initialiseur d'objet ou de collection ou
un objet anonyme. Chaque instruction d'un corps avec un paramètre `out` ou `ref` mappe aussi vers sa
propre ligne. Ce corps tourne dans une flèche que le compilateur ajoute, donc une pile lue dans le
navigateur a un cadre de plus que celle de .NET entre le lever et l'appelant. Ailleurs le bloc d'une
lambda mappe, pour l'instant, vers l'instruction qui le contient : passée à une méthode d'extension, à
un délégué ou par `?.`, donnée à `First`, `Count`, `Sum`, `OrderBy`, `GroupBy` et les autres
opérateurs avec une traduction à eux.

Cela vous permet de :

- Poser des points d'arrêt dans du code C#
- Avancer pas à pas dans la logique C#
- Inspecter les noms de variables C#
- Voir les numéros de ligne d'origine dans les piles d'appels

### Inspection de composants

Pour inspecter l'état et les props d'un composant :

```typescript
// Dans la console du navigateur
window.__EQ_DEBUG = true; // Active le mode débogage

// Les composants exposent leur état
const component = document.querySelector(
  '[data-component-id="abc"]',
).__component;
console.log(component.state);
console.log(component.props);
```

## 🧪 Tests et débogage

### Tests d'intégration avec Playwright

Pour déboguer des problèmes de rendu SSR contre CSR :

```typescript
test("SSR matches CSR", async ({ page }) => {
  // Obtenir le HTML du SSR
  const ssrResponse = await page.goto("http://localhost:5000");
  const ssrHtml = await ssrResponse.text();

  // Attendre l'hydratation du CSR
  await page.waitForLoadState("networkidle");
  const csrHtml = await page.content();

  // Comparer
  expect(normalizeHtml(ssrHtml)).toBe(normalizeHtml(csrHtml));
});
```

### Débogage côté serveur

Déboguez le code C# normalement avec Visual Studio ou VS Code :

1. Posez des points d'arrêt dans les fichiers `.cs`
2. Lancez avec le débogueur attaché : `dotnet run`
3. Les points d'arrêt sont atteints pendant :
   - Le rendu côté serveur (SSR)
   - Les invocations de Server Actions
   - La compilation des composants

### Débogage réseau

Surveillez les Server Actions dans les DevTools du navigateur :

1. Ouvrez l'onglet **Network**
2. Filtrez par `_equantic/actions`
3. Inspectez :
   - La charge de la requête (nom de la méthode, arguments)
   - Les données de la réponse
   - Les informations de temps
   - Les erreurs (avec les piles d'appels)

### Débogage du fournisseur d'actifs

En utilisant `IRequireAssets`, vérifiez que les dépendances sont correctement injectées :

1.  **Inspectez la source** : ouvrez « Afficher le code source de la page » dans le navigateur et cherchez les balises de script et de style.
2.  **Onglet Network** : vérifiez si les URL externes (p. ex. les CDN) se chargent bien (Status 200).
3.  **Déduplication** : vérifiez que plusieurs composants n'ont pas injecté le même script deux fois.
4.  **Ordre** : les feuilles de style doivent apparaître avant les scripts pour un rendu correct.

### Actifs du rendu côté serveur (SSR)

Si des actifs manquent dans le HTML initial :

1.  Vérifiez que le composant implémente `IRequireAssets`.
2.  Assurez-vous qu'`AddUI()` est appelé dans `Program.cs`.
3.  Vérifiez si l'`AssetCollection` rassemble correctement les actifs pendant la passe de rendu.

## 📊 Débogage des performances

### Performances à l'exécution

Le réconciliateur suit des métriques de performance en mode développement :

```typescript
// Active le suivi des performances
window.__EQ_PERF = true;

// Voir les métriques
console.table(window.__EQ_PERF_DATA);
```

Les métriques comprennent :

- **Temps de rendu** : combien de temps chaque composant a mis à se rendre
- **Temps de diff** : temps passé dans le réconciliateur
- **Opérations DOM** : nombre de changements DOM réels
- **Écouteurs d'événements** : compte des écouteurs actifs

### Performances de la compilation

Surveillez les temps de compilation :

```bash
dotnet build -v:detailed
```

Cherchez :

- La durée de la cible `CompileEQuanticUI`
- Le nombre de composants compilés
- Le temps de génération du TypeScript
- Le temps d'empaquetage de Bun

## 🔧 Problèmes courants

### runtime.js ne se charge pas

**Symptôme** : `boot()` ne s'exécute jamais, `GET /_equantic/runtime.js` renvoie 404

**Solution** : c'est le Server qui répond au navigateur, pas le fichier dans `wwwroot/_equantic/` : `app.MapUI()` mappe `/_equantic/runtime.js` vers le bundle que l'assemblage **eQuantic.UI.Server** embarque. Un 404 vient soit de ce point de terminaison, dont la réponse nomme alors les ressources que l'assemblage porte bien, soit d'aucun point de terminaison du tout, donc vérifiez qu'`app.MapUI()` s'exécute. La copie propre de la compilation, `wwwroot/_equantic/runtime.js`, est les mêmes octets pour les outils qui chargent les modules hors d'un serveur ; la cible `CopyEQuanticRuntime` la prend du paquet Server, et la compilation échoue avec « the served runtime was not found » quand elle ne peut pas (voir [Architecture des paquets](PackageArchitecture))

```bash
# The copy comes from the Server package (not the SDK's)
ls ~/.nuget/packages/equantic.ui.server/<version>/tools/runtime/

# Force rebuild
dotnet clean
dotnet build -v:n
```

### Les tokens du thème manquent dans le CSR

**Symptôme** : le HTML rendu sur le serveur est thématisé, mais le rendu côté client ne l'est pas

**Cause racine** : le blob du pont de thème n'a pas été adopté au démarrage

**Solution** :

1. Vérifiez que runtime.js se charge avant les scripts des composants
2. Cherchez dans la console du navigateur `[eQuantic.UI] Boot process started`
3. Inspectez `window.__EQ_THEME__` dans la console, il devrait contenir le thème sérialisé

### Les source maps ne fonctionnent pas

**Symptôme** : impossible de déboguer le code C# d'origine dans les DevTools du navigateur

**Solution** :

1. Compilez en Debug, ou mettez `EQuanticSourceMaps` à `full` : une compilation dans toute autre configuration n'écrit aucune carte, et une carte `external` n'est pas liée depuis son module, donc le navigateur ne la trouve pas de lui-même
2. Vérifiez que les fichiers `.map` existent dans `wwwroot/_equantic/`
3. Activez les source maps dans les réglages des DevTools du navigateur
4. Videz le cache du navigateur et recompilez
5. Un cadre qui s'arrête dans l'intermédiaire TypeScript (`obj/eQuantic/ts/…`) vient d'une carte qu'eqc n'a pas pu composer, et eqc signale chacune dans le journal de compilation (« … leads to the TypeScript only »)

### La surcouche d'erreurs n'apparaît pas

**Symptôme** : les erreurs sont journalisées dans la console mais il n'y a pas de surcouche

**Vérifications** :

1. `window.__EQ_DEV__` est-il true ? (Vérifiez dans la console)
2. La surcouche d'erreurs est-elle importée ? (Vérifiez que runtime.js l'inclut)
3. Le CSS de la surcouche d'erreurs est-il chargé ? (Cherchez des styles de `#equantic-error-overlay`)

**Forcer l'affichage** :

```javascript
// Manually trigger overlay
import { errorOverlay } from "@equantic/ui-runtime/dev";
errorOverlay.show({ message: "Test error" });
```

## 🎯 Bonnes pratiques

### Flux de travail de développement

1. **Utilisez le logger généreusement** : ajoutez des journaux de débogage pendant le développement, ils sont gratuits en production
2. **Testez les deux modes** : testez toujours avec les environnements `Development` et `Production`
3. **Surveillez le réseau** : gardez l'onglet Network des DevTools ouvert pour attraper les Server Actions en échec
4. **Les source maps viennent avec Debug** : une compilation en Debug les écrit (`EQuanticSourceMaps` y vaut `full`), il n'y a donc rien à activer
5. **Utilisez la surcouche d'erreurs** : ne supprimez pas les erreurs, laissez la surcouche les montrer

### Débogage en production

Pour les problèmes en production :

1. **Journaux du serveur** : consultez les journaux d'ASP.NET Core pour les erreurs de Server Actions
2. **Console du navigateur** : seuls les journaux `warn` et `error` apparaissent
3. **Sentry/AppInsights** : intégrez des services de suivi d'erreurs
4. **Source maps** : une publication n'en livre aucune. Compilez avec `EQuanticSourceMaps=external` et téléversez les cartes qu'elle écrit dans `wwwroot/_equantic/` vers votre traqueur d'erreurs ; ne servez jamais une carte `full` depuis une racine web, puisque c'est la source du composant

### Liste de vérification de débogage

Avant de signaler des problèmes :

- [ ] Consultez la console du navigateur pour des erreurs
- [ ] Vérifiez que `window.__EQ_DEV__` est true (développement) ou false (production)
- [ ] Confirmez que runtime.js se charge (onglet Network)
- [ ] Vérifiez le blob du pont de thème (`window.__EQ_THEME__`)
- [ ] Testez avec le cache du navigateur désactivé
- [ ] Essayez en mode incognito ou privé
- [ ] Comparez le HTML du SSR avec celui du CSR
- [ ] Vérifiez la sortie de MSBuild pour des avertissements
- [ ] Vérifiez que les paquets NuGet sont aux bonnes versions

## 📚 Documentation liée

- [Architecture du runtime](Runtime) : comprendre le système du runtime
- [Flux de compilation](BuildFlow) : comment fonctionnent la compilation et l'empaquetage
- [Performance](Performance) : techniques d'optimisation
