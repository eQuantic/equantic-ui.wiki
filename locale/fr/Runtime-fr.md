# Runtime (TypeScript)

> 🌐 Cette page en : [English](Runtime) · [Português](Runtime-pt-BR) · [Español](Runtime-es) · **Français** · [Deutsch](Runtime-de)

Le **Runtime d'eQuantic.UI** est la bibliothèque qui donne vie à l'application dans le navigateur. Il a la charge de transformer l'arbre virtuel que génère le code compilé en vrais éléments du DOM et de réagir aux changements d'état.

## 📦 Distribution du runtime

Le runtime est un ensemble de modules, construit en un seul bundle et servi ensemble :

- **Le cœur**, `runtime.js` et les chunks qu'il importe statiquement, que toute page charge d'abord : le réconciliateur de DOM virtuel et le cycle de vie des composants, l'état réactif, le suivi des événements par WeakMap, le pont des Server Actions (RPC entre client et serveur) et le service provider (injection de dépendances).
- **La bibliothèque de composants** : chaque composant, et chaque moteur derrière l'un d'eux (celui de l'éditeur de code, celui du tableur, celui des masques), est un module du même ensemble, qu'une page télécharge là où son graphe de modules l'atteint, et jamais ailleurs.
- **Les outils de développement** : le logger et la surcouche d'erreurs, dans une seconde entrée, `runtime.dev.js`, qui importe les mêmes chunks du cœur et que l'import map du serveur nomme en Development et sous hot reload, donc une page de production n'en charge aucun.

La taille du cœur est un budget que `ServedRuntimeBudgetTests` fait respecter (voir [Flux de build](BuildFlow-fr)) ; ce qu'il a mesuré à chaque étape depuis 0.2.0-preview.80, et ce que télécharge chaque page, est sur [Performance](Performance-fr).

### Empaquetage et déploiement

*Depuis **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="runtime.modules.json" src="src/eQuantic.UI.Server" -->

Le runtime voyage dans le paquet qui le sert, **eQuantic.UI.Server** : le Server embarque l'ensemble et le sert sous
`/_equantic/runtime/<set hash>/`, où l'import map de la page nomme le cœur `@equantic/runtime`, et il porte les mêmes
fichiers sous `tools/runtime/`, avec `runtime.modules.json`, le manifeste qui dit quel module exporte chaque nom. Le SDK
copie ce dossier dans le `wwwroot/_equantic/runtime/` de l'app pendant le build (la cible MSBuild
`EqCopyRuntime`) pour les outils qui chargent les modules d'une app hors d'un serveur, comme l'aperçu de VS Code ;
une app en marche reçoit toujours l'ensemble embarqué.

**Flux de build :**

```text
Source TypeScript (src/eQuantic.UI.Runtime/src) + boot.ts et boot.dev.ts (src/eQuantic.UI.Sdk/Resources)
    ↓ cible BundleRuntime d'eQuantic.UI.Server : eqc runtime-set, un build du bun embarqué avec --splitting, avant chaque build
src/eQuantic.UI.Server/wwwroot/runtime/ (l'ensemble : runtime.js, runtime.dev.js, les modules des composants, leurs chunks, runtime.modules.json ; son unique auteur)
    ├─ embarqué dans eQuantic.UI.Server.dll → servi sous /_equantic/runtime/<set hash>/
    ↓ cible CollectServedRuntime, au moment du pack
eQuantic.UI.Server.nupkg/tools/runtime/
    ↓ le SDK le résout via $(PkgeQuantic_UI_Server)
    ↓ cible MSBuild EqCopyRuntime
wwwroot/_equantic/runtime/ du consommateur (les mêmes fichiers)
```

**Bénéfices de l'architecture :**

- ✅ **Un seul auteur** : l'ensemble est écrit une fois, par le paquet qui le sert ; le SDK ne fait que le référencer
- ✅ **La copie est le runtime servi** : ce qu'une app trouve dans `wwwroot/_equantic/runtime/` est, octet pour octet, ce que le serveur répond sous `/_equantic/runtime/<set hash>/`
- ✅ **Aucune duplication** : une copie de chaque module, donc chaque module a un seul état
- ✅ **Zéro dépendance** : qui le consomme reçoit le runtime automatiquement, sans Node.js ni npm

## ⏱️ Quand un changement d'état atteint l'écran

Un `SetState` marque ce qui change et demande un rendu, et le rendu s'exécute quand se termine la tâche qui l'a
demandé, au point de contrôle des microtâches de cette tâche : après le retour du gestionnaire d'événement et avant que
le navigateur ne calcule la mise en page ou ne peigne quoi que ce soit. Ainsi l'image qui suit un clic, une frappe ou la
réponse d'une server action montre déjà son résultat, comme Flutter construit dans l'image pour laquelle la marque a
été posée et comme Blazor rend dans l'événement.

- **Un rendu par tâche.** Tous les `SetState` d'un gestionnaire, et des gestionnaires qu'un événement atteint, sont
  dessinés par un seul rendu.
- **Un rendu demandé pendant un rendu attend l'image suivante.** Un `SetState` dans un `Build` est dessiné à l'image
  d'animation suivante. Une tâche exécute au plus huit rendus, et le suivant attend une image, donc un build qui
  redemande après chaque écriture suit le rythme des images et ne bloque jamais la page.
- **Un onglet caché rend toujours.** Un rendu qui attend une image attend aussi un minuteur, parce qu'un onglet en
  arrière-plan ne reçoit pas d'images, et ce qui attend encore est dessiné dès que l'onglet est de nouveau affiché.

## 🔄 Le réconciliateur

À la différence des frameworks qui recréent tout le DOM, le `Reconciler` d'eQuantic.UI compare la page actuelle avec la nouvelle version voulue et n'applique que les changements minimaux nécessaires.

### Algorithme de diffing :

1. **Comparaison de type** : si un nœud a changé de balise (par exemple de `div` à `span`), il est remplacé entièrement.
2. **Mise à jour des attributs** : seuls les attributs modifiés sont changés dans le DOM.
3. **Gestion des enfants** : le réconciliateur parcourt récursivement la liste des enfants.

## 🗝️ Identité par clé

Le réconciliateur prend en charge le **Keyed Diffing** par la propriété `key`.

- Si deux nœuds à des positions différentes ont la même clé, le framework comprend que l'élément a été déplacé, et préserve l'état interne du navigateur (comme la position du curseur dans un champ ou l'état du défilement).

### Un élément déplacé garde son focus

*Depuis **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="function moveKept" src="src/eQuantic.UI.Runtime" -->

Un élément que le réconciliateur déplace garde son focus : il est déplacé avec `moveBefore` là où le navigateur
l'offre et, ailleurs, le focus est rendu à l'élément qui le tenait, sans défilement. Un item muni d'une clé où se
trouvait la personne reste focalisé quand une reconstruction réordonne sa liste. (#2500)

## 🧠 Gestion des événements et de la mémoire

Pour prévenir les fuites de mémoire, le runtime utilise un système de suivi d'événements fondé sur **WeakMap**.

### Avantages de WeakMap :

- Les listeners d'événements sont mappés directement sur l'`HTMLElement`.
- Quand un élément est retiré du DOM et qu'il n'y a plus de références vers lui, le ramasse-miettes du navigateur peut nettoyer automatiquement les métadonnées de l'événement, ce qui garantit que la consommation mémoire de l'application reste stable même sur de longues sessions.

## 🎯 Deux contrats d'événements à connaître

*Depuis **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol="EVENT_NAME_EXCEPTIONS" src="src/eQuantic.UI.Runtime" -->

Le miroir d'`HtmlElement` abaisse les propriétés `on*` vers des noms d'événements du DOM, avec
l'orthographe propre au DOM là où la seule mise en minuscules se trompe : `OnDoubleClick` enregistre
`dblclick` (l'unique divergence de l'`EventNameMap` du C# : un listener `doubleclick` s'attache très
bien et ne se déclenche jamais). Et poser `OnSubmit` prend la PROPRIÉTÉ de la soumission : le runtime
appelle `preventDefault()` avant d'invoquer, donc la soumission avec navigation propre au navigateur
ne tourne jamais, et le gestionnaire valide puis appelle une server action à la place. Un formulaire
qui veut la soumission native ne pose simplement aucun gestionnaire. `click` garde les comportements
par défaut du navigateur qu'il a toujours eus : un clic sur un libellé doit encore basculer sa case.

## 🔒 Gestion du focus modal

*Depuis **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol="commitFocusTraps" src="src/eQuantic.UI.Runtime" -->

Les couches d'overlay modales arrivent des deux producteurs en portant `role="dialog"`, `aria-modal`,
`tabindex="-1"` et un marqueur `data-eq-trap`. Le contrôleur du client réconcilie les pièges contre le
DOM une fois que le render manager a écrit ce qu'une passe du réconciliateur a produit, dans la microtâche qui suit l'écriture : une
couche qui est apparue enregistre qui l'a invoquée et prend le focus après la frame suivante (une
couche qui s'estompe depuis `visibility:hidden` n'est pas focalisable avant que le style ne soit
posé) ; Tab et Maj+Tab tournent à l'intérieur, et une garde `focusin` rattrape ce qui s'échappe ; une
couche qui a cessé d'être marquée (retirée, fermée en restant montée, ou reparentée pour son animation
de sortie) rend le focus à qui l'a invoquée, ou, quand cet élément n'existe plus, au contrôle qui occupe maintenant sa place parmi ceux que Tab atteint sous la couche (*Depuis 0.2.0-preview.72*). La découverte par marqueur plutôt que par chemin est ce
qui garde les deux producteurs identiques octet pour octet.

Une couche à l'intérieur d'un bras adaptatif que la fenêtre cache ne retient rien : le contrôleur interroge les
gates autour d'une couche quand le Tab ou le focus arrive, d'après les conditions de media qu'applique le CSS des
gates, et la couche la plus haute dont tous les bras sont à l'écran garde le clavier. Un tiroir laissé ouvert dans le
bras compact laisse le clavier à la page quand la fenêtre s'élargit, et le reprend quand son bras réapparaît.

### Le gestionnaire de focus déplace le focus d'une couche

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="takeEarlyOpener" src="src/eQuantic.UI.Runtime" -->

Le contrôleur ci-dessus et son `commitFocusTraps` ont disparu. Après chaque écriture, le gestionnaire de focus du navigateur lit toutes les couches `data-eq-trap` du document, en sachant si leur bras est à l'écran, et le `FocusManager` transpilé, celui que Photon exécute, dit quel contrôle prend le focus et lequel le récupère. Le focus entre dans une couche à la frame qui suit l'écriture, pour que la touche qui a ouvert une boîte de dialogue n'appuie pas sur son premier contrôle, et revient dans l'écriture même. Une page qui construit un `Overlay` a le module du gestionnaire dans son graphe préchargé. Une couche dans un balisage que le lowering n'a pas écrit demande ce module à son ouverture, et retient le focus sur elle-même jusqu'à son arrivée.

## 💧 Hydratation (SSR)

Le runtime prend en charge le processus d'"hydratation", où il prend le contrôle du HTML que le serveur a déjà rendu (SSR). Au lieu de détruire et de recréer, le runtime n'attache que les listeners d'événements nécessaires aux éléments existants, ce qui garantit un chargement initial instantané.

## 🔧 Mode développement

Le runtime détecte l'environnement via le drapeau `window.__EQ_DEV__` (posé par le serveur d'après `IWebHostEnvironment.IsDevelopment()`).

### Fonctionnalités réservées au développement

#### Système de logger (`utils/logger.ts`)

Système de journalisation professionnel qui n'émet qu'en mode développement :

```typescript
import { logger } from './utils/logger';

logger.debug('Boot process started');  // Développement seulement
logger.info('Component rendered');     // Développement seulement
logger.warn('Deprecated API used');    // Journalise toujours
logger.error('Failed to load data');   // Journalise toujours
```

Tous les logs sont préfixés de `[eQuantic.UI]` pour les filtrer facilement.

#### Overlay d'erreurs (`dev/error-overlay.ts`)

Overlay d'erreurs à la manière de Next.js qui affiche les erreurs de runtime dans une interface plein écran (développement seulement) :

- **Capture automatique** : erreurs non gérées et rejets de promesses
- **Stack traces** : le contexte complet de l'erreur avec l'information de source
- **Prise en charge du clavier** : appuyez sur `Esc` pour fermer
- **UX propre** : semblable à l'overlay d'erreurs de Next.js

L'overlay d'erreurs est importé et activé automatiquement quand `window.__EQ_DEV__ === true`.

### Mode production

Dans les builds de production :

- `logger.debug()` et `logger.info()` sont réduits au silence
- L'overlay d'erreurs n'est jamais chargé
- Seuls `logger.warn()` et `logger.error()` émettent dans la console
- Surcoût de runtime minimal : un cœur que toute page charge, dont la taille gzip est un budget que la suite fait respecter, et seulement les composants que la page atteint

## 🎨 Le pont du thème

Le thème de l'application est du C# typé sur le serveur (`IAppTheme`, choisi via `UseTheme`, voir
[DesignSystem](DesignSystem-fr)). Le serveur sérialise le thème choisi dans `window.__EQ_THEME__`, un
script que la page lie avant le boot (rien ne transite pour le thème de Photon, que le runtime porte
déjà), et le pont de thème du runtime (`shared/theme-bridge.ts`) l'adopte
au boot, si bien que les pixels du SSR et le lowering du client résolvent les mêmes tokens, et qu'une
bascule clair/sombre à l'exécution retourne une seule déclaration `color-scheme`.
