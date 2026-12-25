# Performance et optimisation

> 🌐 Cette page en : [English](Performance) · [Português](Performance-pt-BR) · [Español](Performance-es) · **Français** · [Deutsch](Performance-de)

L'objectif d'**eQuantic.UI** est d'offrir une expérience de Single Page Application (SPA) avec un surcoût minimal, en exploitant la puissance du C# pour générer du code frontend fortement optimisé.

## 🚀 Réconciliation et DOM virtuel

Le système de DOM virtuel a été conçu pour être efficace et anticiper les changements d'état.

### Stratégie de diffing (algorithme Keyed LIS)

L'algorithme de réconciliation utilise une stratégie efficace de **Keyed Diffing** fondée sur l'algorithme de la **plus longue sous-suite croissante (LIS)**.

- **La propriété Key** : la propriété `key` identifie les éléments d'un rendu à l'autre. Les éléments de même clé sont réutilisés et mis à jour sur place.
- **Optimisation par LIS** : quand les éléments sont réordonnés, l'algorithme calcule la plus longue sous-suite croissante pour minimiser les déplacements dans le DOM. Seuls les éléments hors de la LIS ont besoin d'être déplacés.
- **Optimisation préfixe et suffixe** : les préfixes et suffixes communs sont traités d'abord sans diffing complexe, ce qui améliore la performance des opérations de liste typiques (ajout en fin, ajout en tête).
- **Efficacité mémoire** : les éléments non déplacés préservent leur état de navigateur (focus d'un champ, position de défilement, etc.).

## 🧠 Gestion des ressources (gestion mémoire)

Les fuites de mémoire sont atténuées par l'usage intelligent de références faibles et d'un nettoyage automatique.

### Suivi des listeners d'événements

Les listeners d'événements sont suivis avec `WeakMap<HTMLElement, Map<string, EventHandler>>`.

- **Références faibles** : `WeakMap` permet au ramasse-miettes de collecter les éléments du DOM quand ils sont retirés de l'arbre, même si le framework garde encore des références internes à leurs gestionnaires.
- **Nettoyage automatique** : en retirant un composant, le réconciliateur tente de débrancher les listeners explicitement, mais le `WeakMap` sert de filet de sécurité contre les fuites dans les cycles de vie complexes.

## 📦 Empaquetage et chargement

### Stratégie hybride avec Bun

Le SDK utilise un binaire **Bun** embarqué pour traiter la sortie finale.

- **Performance du build** : Bun traite les fichiers TS/JS jusqu'à 10 fois plus vite que les outils fondés sur Node.js.
- **Tree-shaking** : le code mort est retiré automatiquement pendant le build.
- **Minification** : les scripts sont livrés compressés.

### Du CSS atomique, nommé pareil des deux côtés

Un style est une valeur C# abstraite (`BoxStyle`, props de layout, rôles), jamais du CSS. Le
réalisateur web transforme chaque propriété en une classe ATOMIQUE dédupliquée, nommée par un hash de
la valeur (la même règle FNV sur le serveur (`StyleAtomizer`) et dans le navigateur
(`style-atomizer.ts`)), si bien que le balisage que le SSR a écrit et l'arbre que le client construit
nomment une classe pour un style, et l'hydratation ne réécrit rien.

- **Une règle par valeur distincte** : cent cartes partageant un style partagent ses classes au lieu
  de répéter cent chaînes de style en ligne.
- **Aucune feuille de styles à récupérer** : le serveur écrit les règles qu'une page utilise dans la
  page elle-même (`<style id="eq-atomic">`), et le navigateur ajoute une règle à cette même feuille la
  première fois que son arbre a besoin d'une classe que la page n'avait pas.
- **Aucun décalage de layout dû au style** : les classes que le serveur a rendues sont celles que le
  client garde.

### Découpage du code

- **Des chunks par page** : chaque page est son propre module, que le boot importe à la première navigation vers elle, et ce que deux pages ou plus partagent est un chunk que bun sépare une fois. L'utilisateur ne télécharge que le nécessaire pour la route courante. Le document précharge les modules que sa page atteint : un premier chargement récupère tout son graphe d'un coup, et non un import après l'autre.
- **Chargement paresseux** : les composants et bibliothèques complexes peuvent être chargés à la demande.

### Ce qu'une page télécharge, mesuré

*Depuis **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="runtime.modules.json" src="src/eQuantic.UI.Server" -->

Mesuré le 2026-12-12 sur `main` à `b0bda507e`. Le runtime qu'une page charge d'abord est son cœur, `runtime.js` et les
chunks qu'il importe statiquement ; chaque fichier est mesuré seul et les tailles additionnées (brut, `gzip -9`,
`brotli -q 11`) :

| | Fichiers | Brut | gzip | Brotli |
|---|---:|---:|---:|---:|
| `runtime.js` tel que 0.2.0-preview.80 l'a publié, toute la bibliothèque de composants dedans | 1 | 1,735,683 | 425,369 | 336,697 |
| Le cœur sur `main` | 7 | 574,475 | 179,689 | 155,027 |

C'est 58 % de moins en gzip. Deux changements en ont fait l'essentiel : chaque variable locale renommée court pendant
que chaque classe et chaque fonction garde son nom (61,543 octets gzip), et la bibliothèque de composants sortie du cœur
(185,792), de sorte qu'un composant est un module que la page télécharge là où elle l'atteint.

Ce que télécharge chaque page du sample du dashboard, construit en Release et servi en Production, mesuré avec
`scripts/measure-page-downloads.py`, qui suit les imports statiques qu'un navigateur suit et récupère chaque module tel
que le serveur le répond. Octets gzip, et entre parenthèses le nombre de modules :

| Page | Premier chargement avant | Premier chargement sur `main` | Arrivée depuis `/` avant | Arrivée depuis `/` sur `main` |
|---|---:|---:|---:|---:|
| `/` | 551,102 (4) | 323,601 (65) | — | — |
| `/code` | 549,662 (4) | 402,433 (50) | 8,787 (1) | 129,260 (20) |
| `/sheet` | 542,112 (4) | 437,683 (52) | 1,237 (1) | 164,730 (23) |
| `/markdown` | 543,571 (4) | 316,956 (64) | 2,696 (1) | 40,880 (29) |
| `/azulejo` | 548,063 (6) | 279,171 (30) | 7,188 (3) | 6,218 (1) |

« Avant » est `main` à `147d61f9a`, avant que la bibliothèque sorte du cœur. Un premier chargement est de 19 % à 49 %
plus léger. Arriver sur une page qui construit un moteur coûte plus qu'avant, puisque la page d'accueil ne télécharge
pas toute la bibliothèque à l'avance, et une visite qui ouvre `/` puis `/sheet` télécharge encore moins au total
(488,331 octets) que `/` seule avant. Chaque étape depuis 0.2.0-preview.80, les tailles brutes et Brotli, et la manière
de refaire la mesure sont dans le [docs/SERVED-RUNTIME-GROWTH.md](https://github.com/eQuantic/equantic-ui/blob/main/docs/SERVED-RUNTIME-GROWTH.md#measured-again-after-2196-2240) du dépôt.

#### Compressé une fois, à la construction

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class PublishedCopies" src="src/eQuantic.UI.Server" -->

Le runtime et les modules d'une app publiée partent dans une copie compressée à leur construction, en Brotli ou en gzip
au meilleur niveau, et rien ne les compresse à nouveau pour une requête. L'app n'écrit rien pour cela. Les 23 modules
que charge le `/` de l'app du benchmark, publiée et servie en Production sur Kestrel (octets) :

| Le navigateur accepte | Compressé à la réponse | Compressé une fois |
|---|---:|---:|
| Brotli | 212,569 | 180,830 |
| gzip | 292,793 | 210,259 |

Un module n'est répondu avec une copie qu'une fois que le serveur a lu que la copie est bien celle de ce module. Un
module remplacé dans un dossier publié est compressé à la réponse, donc le navigateur n'exécute jamais le code du
fichier qui était là avant.

### Ce que porte le document d'une page

*Depuis **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class ShellResources" src="src/eQuantic.UI.Server" -->

Le document d'une page répond à un visiteur. Il porte ce que seule cette page a : son markup, les règles atomiques que ce markup nomme, son état
pour l'hydratation et ses textes. Les données d'un thème que le runtime ne porte pas déjà sont un
fichier que le navigateur télécharge une fois et garde. La feuille de style du shell (le cadre, les polices
et la feuille du thème) reste dans le document, donc le premier rendu n'attend rien. Ce que toute boîte et tout
contrôle déclarent à l'identique est une classe de leur sorte (`eq-box`, `eq-press`) au lieu de deux ou sept classes
atomiques sur chacun, et le nonce n'est écrit que là où une politique le lit.

Les documents de l'app du benchmark, servis en Production (octets, non compressés) :

| Route | 0.3.0-preview.1 | 0.3.0-preview.2 | liée, pages suivantes | Blazor Server |
|---|---:|---:|---:|---:|
| `/` | 138,492 | 112,857 | 97,292 | 29,937 |
| `/grid` | 1,609,146 | 1,312,925 | 1,297,360 | 333,822 |
| `/form` | 56,721 | 40,368 | 24,803 | 7,495 |

Chaque document porte la feuille de style du shell (15,565 octets ici), donc le premier rendu n'attend aucune autre
requête : sur la 4G faible du benchmark, une feuille liée rendait le premier rendu d'une page à froid environ deux
fois plus tardif. Une app qui appelle `UseLinkedShellStylesheet()` économise ces octets sur chaque page après la
première, qui lie le fichier depuis le cache du navigateur, au prix d'un cookie (voir [ServerIntegration](ServerIntegration-fr#htmlshelloptions)).

Ce qui reste est surtout les classes atomiques du markup : une boîte nomme une classe par déclaration, et
sur `/grid` c'est les trois quarts du markup. Chaque route du sample du dashboard a la taille de son
document enregistrée dans le dépôt, et la suite échoue quand l'un d'eux la dépasse (`DocumentBudgetTests`).

#### Compressé quand rien en lui n'est au visiteur

*Depuis **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class AnonymousAnswerCompression" src="src/eQuantic.UI.Server" -->

Un document part compressé pour une requête qui ne porte aucun identifiant, celle d'un crawler ou d'un visiteur non
connecté, et tel quel pour une requête qui en porte un ([ConfigureCompression](ServerIntegration-fr#configurecompression)).
Les documents de l'app du benchmark sur le réseau, servis en Production sur Kestrel (octets) :

| Route | Tel quel | Brotli | gzip |
|---|---:|---:|---:|
| `/` | 111,514 | 10,866 | 15,762 |
| `/grid` | 1,311,582 | 57,444 | 99,608 |
| `/form` | 39,025 | 8,553 | 11,644 |

Un visiteur connecté reçoit toujours la première colonne. Brotli est écrit à sa qualité 4 : à sa qualité 1, nourri par
les morceaux d'environ 4 Ko qu'écrit la compression des réponses d'ASP.NET Core, `/` partait en 21,147 octets et
`/grid` en 209,987, plus qu'en gzip, et chaque navigateur prend Brotli en premier.
