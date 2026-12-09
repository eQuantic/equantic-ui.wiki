# Roadmap du projet

> 🌐 Cette page en : [English](Roadmap) · [Português](Roadmap-pt-BR) · [Español](Roadmap-es) · **Français** · [Deutsch](Roadmap-de)

Synchronisée avec `ROADMAP.md` dans le dépôt principal (la source de vérité). Cette page liste ce qui
est **devant** ; ce que le produit fait déjà est documenté sur les pages de produit.

## La suite : la 1.0

La première version stable est le SDK web, avec la voie native expérimentale
([#898](https://github.com/eQuantic/equantic-ui/issues/898)). Ce qu'elle promet est un contrat : une
application écrite contre la 1.0 continue de compiler et de répondre de la même façon sur toute la
ligne 1.x, et ce qui change le fait à travers une fenêtre de dépréciation. Photon y entre comme
expérimental (voir [Photon](Photon-fr#la-piste-native-est-expérimentale-en-10)).

Une partie du chemin est déjà livrée. Les trois décisions prises le 2026-10-14 sont dans le SDK (la
conception est dans `docs/ELEMENT-TREE-PLAN.md` du dépôt principal) : l'arbre des Elements, une
instance par position sur Photon en 0.2.0-preview.64 et dans le navigateur et sur le serveur en
0.2.0-preview.69, qui a aussi apporté les composants hérités et un thème trouvé par la position ; le
moteur du tableur dans un assembly à lui, comme celui de l'éditeur de code, en 0.2.0-preview.64 ; et
les emplacements de thème par composant dans `IAppTheme` en 0.2.0-preview.69. La barre du prêt pour la
production aussi : un harnais de test qu'une application peut aussi utiliser, une revue de sécurité
et une CSP que le SDK écrit, en 0.2.0-preview.68 ; chaque composant livré épinglé à chaque variante et
annonçant la même chose sur chaque cible, et une modification qui atteint l'écran en moins d'une
seconde, mesurée, en 0.2.0-preview.69. Ce qui sépare aujourd'hui de cette version :

- **Aucune réponse fausse silencieuse du transpileur** : aucun bug ouvert où le code compile et
  répond autrement, et les nouveaux par semaine en baisse.
- **Le .NET qu'elle cible**, décidé avant la release candidate, et une release candidate que les
  applications déjà sur le SDK utilisent pendant deux semaines.

## Voie web

- **État global** (signaux, contexte).
- **Benchmarks au moment de l'hydratation et vérification du tree-shaking**, le reste du pilier performance : le runtime servi et la frame Photon ont déjà des budgets qui échouent en CI.
- **Événements serveur, les tranches suivantes** : une Server Action qui diffuse en flux (`IAsyncEnumerable<T>`), la présence, le rejeu depuis l'id du dernier événement, un transport WebSocket, un paquet de backplane Redis et la réalisation sur Photon. Les topics typés sur un seul flux par page sont sur [Événements serveur](ServerEvents-fr).
- **API `Navigator` programmatique et typée** : les routes comme types pour la navigation côté client (le routeur lui-même est complet, et `Navigator.Of(context).Go` navigue aujourd'hui par une chaîne de chemin).

## Voie native (Photon)

- **Décodage d'images sur le shell Android** (Apple décode via `CoreGraphicsImageLoader` et Windows via WIC, vers des textures RGBA8).

## Voie des composants

- **Étendues d'éléments variables dans le ListView** (mesure incrémentale) ; la v1 est verticale à étendue fixe.
- **Spreadsheet** : moteur de formules, mise en forme par cellule, fusions, volets figés, tout hors du périmètre de la v1. Le défilement 2D pour les feuilles larges est sorti en 0.2.0-preview.66.

Le rendu du texte marqué en ligne dans les surfaces de code pendant la composition IME est sorti en 0.2.0-preview.58.

## Track D : les capacités d'un téléphone en C#

Une capacité est un service : un contrat dans le vocabulaire, une déclaration comme
`builder.Capabilities.UseCamera("why")` que le SDK écrit dans l'Info.plist et le manifeste Android,
une réalisation par shell, et `null` là où un hôte n'en a pas ([Capacités](Capabilities-fr)). Ce
modèle est en place ; ce qui est devant, c'est le reste de ce qu'un téléphone offre. Mesuré contre ce
que les plateformes offrent aujourd'hui à qui développe (355 capacités sur iOS 26 et 27, et 323 sur
Android 16 et 17 avec Jetpack et les services Play, dont 129 d'IA), la moitié d'iOS et 60% d'Android
sont déjà liés par les workloads .NET et n'ont besoin que d'un contrat.

- **Les contrats qui n'ont pas besoin de pont** : un lien https de l'application qui l'ouvre sur les
  téléphones, partager, les notifications, un sélecteur de documents, les informations d'appareil et
  d'énergie, la caméra complète, les codes-barres, les visages et le texte, enregistrer dans la
  galerie, les contacts, le son, les autres capteurs et l'haptique. Quatre déclarations qui écrivent
  une permission qu'aucune API n'utilise encore reviennent avec l'API qui les utilise. Déjà sortis de
  ce groupe : la caméra sur Android (0.2.0-preview.62), un lien vers le schéma propre de l'application
  qui l'ouvre sur les téléphones (0.2.0-preview.63), et un téléphone qui ouvre un lien
  (0.2.0-preview.64).
- **Le pont** : des connecteurs Swift que le SDK compile en un framework, et des connecteurs Kotlin en
  un `.aar`, livrés tous deux dans les paquets propres au SDK. Votre machine n'a besoin de rien de
  neuf, et rien ne vient de MAUI.
- **IA et agents sur l'appareil** : un contrat au-dessus des Foundation Models d'Apple et de Gemini
  Nano ; parole, traduction et outils de texte ; App Intents et AppFunctions depuis une déclaration
  C# ; surfaces d'écran d'accueil et de verrouillage, Live Activities et Live Updates alimentées
  depuis le C#.
- **Entretien** : atteindre l'API 37 d'Android 17 depuis .NET 10, chaque capacité exécutée sur des
  appareils physiques, et le catalogue des plateformes rafraîchi après chaque WWDC et Google I/O.
- **Limite, avec la raison** : ce que le système dessine dans un autre processus (WidgetKit, la
  Dynamic Island, Glance) et ce qui n'existe qu'à la compilation (App Intents, `@Generable`, KSP,
  Compose) ne peut pas exécuter du C# ; le plan nomme la route de chacun.

## Track F : facteurs de forme (tablette, montre, TV)

Un facteur de forme n'est pas un second projet ici : le même C# tourne déjà sur macOS, iOS et Android
depuis un seul `equantic-native`. Ce qui diffère, c'est le SHELL à une largeur donnée, et ce qu'un
appareil peut faire et qu'un téléphone ne peut pas.

**La tablette marche déjà.** `WindowSizeClass` (Compact <600dp, Medium 600-839, Expanded ≥840) et
`AdaptiveNode` sont réalisés sur les deux cibles, et `NavigationRail` a complété le vocabulaire : une
liste de `NavItem`, une barre sous un téléphone et un rail le long du bord initial d'une tablette ;
`ListDetail` est le motif à deux volets sous forme de composant (le premier adaptatif du catalogue).

- **Shells préfabriqués dans les modèles, livrés** : `dotnet new equantic-native --shell blank|tabs|drawer|
  list-detail` (et `--shell blank|topnav|dashboard` sur le modèle web), un paramètre de CHOIX sur les
  deux modèles existants plutôt qu'un modèle par forme ; chaque forme est adaptative.
- **Wear OS** : zone sûre ronde, une classe de taille sous Compact (une montre fait environ 200dp),
  entrée rotative depuis la couronne ou la lunette, balayage pour fermer. Limite : les Tiles et les
  Complications ne sont pas des Activities, donc le write-once couvre l'application de la montre et
  pas la tuile.
- **Android TV** : la pièce centrale, la navigation du focus aux flèches, existe depuis la passe
  clavier ; ce qui manque, c'est le manifeste leanback, une zone sûre contre l'overscan, l'échelle
  typographique de trois mètres et un anneau de focus lisible à trois mètres.
- **Hors périmètre, avec la raison** : Android Auto et AAOS font que l'application assemble les
  modèles approuvés de Google au lieu de dessiner ce qu'elle veut, l'inverse de ce moteur. La XR est
  sur la même étagère.

## Track W : Photon sur le bureau

Les limites entre le Photon d'aujourd'hui et une plateforme d'**applications de bureau** livrable,
chacune vérifiée dans le code : aucun chemin arbitraire dans le moteur (uniquement des commandes SDF
et de texture, `FillAnnularSector` parmi elles depuis 0.2.0-preview.45), une surface de shell de
bureau à peine commencée (dialogues de fichiers, liens profonds et l'espace de travail sur macOS ;
menus, barre d'état et notifications à venir), et une fenêtre par processus. Deux limites du premier
balayage sont tombées : l'`IClock` périodique a une horloge de frames à côté (`IFrameTicker`,
0.2.0-preview.46), et le hit-testing n'est plus uniquement rectangulaire (un nœud de dessin reçoit le
pointeur dans ses propres coordonnées depuis 0.2.0-preview.46, et les formes d'un dessin sont pressées
là où elles sont peintes depuis 0.2.0-preview.66).

Ce qui réduit le travail, trouvé dans le même balayage : un canal de temps déterministe traverse déjà
le layout natif (`TransitionClock`), le pilote 120 Hz et les dégradés radiaux à deux arrêts existent,
et la toolchain de shaders se résout elle-même, et la première forme du moteur, le secteur annulaire,
est FAITE : un SDF exact avec la parité Reference↔Metal↔Vulkan, éprouvée chez un consommateur sur un
sunburst réel de 5,38 millions de fichiers.

Sept chantiers : les formes du moteur (le secteur est sorti ; la décision polygone contre texture
attend le benchmark de blobs du consommateur), l'horloge de frames + l'animation + un dispatcher
d'UI (sortis en 0.2.0-preview.46), un nœud de dessin personnalisé avec des événements de pointeur en
coordonnées locales (sorti en 0.2.0-preview.46), la surface de shell macOS, l'empaquetage réel (livré : une identité de signature, des entitlements, la
notarisation, des bundles à partir du publish et un DMG ; dû : un bundle notarisé réellement produit,
qui demande un Developer ID, et l'updater minimal ; voir [Photon](Photon-fr)), la boucle de
développement (lancements simulateur/émulateur en une commande, profils d'IDE, redéploiement à la
sauvegarde), et les shells au-delà de macOS : Windows a sa première tranche (une vraie fenêtre avec
le DPI par écran, Vulkan ou le backend Reference, DirectWrite, Direct2D et WIC), et Linux reste après
M5. Né d'une vraie migration d'application (un produit de bureau en Electron), et chaque pièce est
générique : le premier consommateur compile contre le SDK depuis des paquets LOCAUX (voir [Flux de
build](BuildFlow-fr)) et rend de façon identique octet pour octet depuis les paquets et depuis les
sources.

Plan complet : `docs/DESKTOP-PLAN.md` dans le dépôt principal.

## Track M : rendu des e-mails

Écrivez un e-mail en C# avec les mêmes composants qu'une page, et récupérez du HTML qu'un client de
messagerie va réellement rendre. L'e-mail est un **troisième réalisateur** à côté du web et de
Photon : une cible dont le moteur est simplement très restrictif, ce qui a la même forme
architecturale qu'une cible sans DOM.

**Livré en 0.2.0-preview.45** : `eQuantic.UI.Email`, avec des tables imbriquées et des cellules
d'espacement pour les gaps, des styles en ligne, des couleurs littérales, une garde d'URL absolue, une
coque de 600px, un jumeau en texte brut depuis le même arbre, et des refus au build pour tout ce qu'un
e-mail ne peut pas faire. Devant nous : la matrice de clients réels (un exemple généré face à Gmail,
Outlook et Apple Mail) et les pins HTML une fois la sortie stabilisée. La conception et les limites
sont sur **[Rendu des e-mails](EmailRealizer-fr)**.

## Track I : intelligence de l'éditeur (`CodeEditor`)

Le framework livre un vrai éditeur de code (modèle de document, sélection, historique, coloration,
appariement des accolades, recherche, soulignements ondulés), et la moitié d'intelligence qui lui
manquait est sortie, sur la pièce qui l'a rendue possible : Roslyn répond des complétions
**sémantiques** au-dessus de la même compilation que la page construit (éprouvé dans le
[playground](https://ui.equantic.tech/playground), qui compile le C# des visiteurs avec le vrai eqc)
(`context.` propose `Theme` ; `Col` propose `Column`, parce que la surface du `using static` fait
partie de cette compilation).

- **I1, le modèle de complétion, et I2, les touches et la liste** : sortis en 0.2.0-preview.61.
  L'éditeur complète pendant qu'un mot est tapé, et les flèches, Tab, Entrée et Échap parcourent,
  acceptent et ferment la liste.
- **I3, l'aide de signature** : sortie en 0.2.0-preview.66, l'éditeur aidant avec l'appel en train
  d'être écrit.

Le vrai problème était la latence, pas les complétions, et l'éditeur y répond : il interroge ses
fournisseurs une fois quand un mot commence, filtre ce qu'ils ont répondu à chaque frappe et écarte
une réponse tardive. Les diagnostics vivants, les soulignements pendant que vous tapez, sont sortis
en 0.2.0-preview.65.

## Track E : l'extension VS Code "eQuantic UI"

Un éditeur visuel de première partie sur le SDK lui-même : aperçu de l'écran en direct (le VRAI
réalisateur web dans une webview), clic pour sélectionner dans la visionneuse, un panneau de
propriétés qui modifie la source C# par des rewrites Roslyn, jusqu'à l'édition visuelle complète.
Jalons d'E1 (aperçu en direct) à E4 (édition complète).

**Correction (2026-08-14) : les source maps V3 ne pouvaient pas porter la sélection.** Tout le corps
de `Build` était alors émis par un seul appel, donc la position la plus fine qu'une map pouvait nommer
était le début de la méthode, et un module déjà livré avait une ligne de 942 caractères. Les maps
sont maintenant par instruction, et la décision tient : l'identité vient d'un `VisualNode.Origin`
neutre vis-à-vis de la cible, estampillé par une émission en mode conception, qui est exacte là où
une map est corrélée, et que la voie native hérite gratuitement.

E1 (aperçu en direct du **buffer non enregistré**), E2 (clic pour sélectionner et saut vers la
source), E3 (le panneau de propriétés) et la moitié structurelle d'E4 (insérer, déplacer, retirer)
ont atterri. Voir [Éditeur visuel](VisualEditor-fr).

## Directives permanentes

- **Zéro dépendance tierce** partout où la plateforme fournit la capacité (frameworks système, toolchains embarquées, le modèle Bun/slangc).
- **Échouer bruyamment** : tout ce que le SDK ne peut pas réaliser fidèlement est une erreur de build, jamais une divergence silencieuse.
- **Tout épinglé** : la conformité de façon différentielle, les styles par cross-pins identiques octet pour octet, les pixels par goldens, l'hydratation par identité de classe (e2e).
