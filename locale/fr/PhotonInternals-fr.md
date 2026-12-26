# Fonctionnement interne du moteur Photon

> 🌐 Cette page en : [English](PhotonInternals) · [Português](PhotonInternals-pt-BR) · [Español](PhotonInternals-es) · **Français** · [Deutsch](PhotonInternals-de)

Comment Photon dessine : pourquoi il possède toute sa pile, son architecture, le cœur que suit chaque
rastériseur et les images golden qui le tiennent, comment le texte et la mise en page s'accordent
avec le navigateur, ce qu'une image construit, le caret, les shaders, les nombres auxquels il est
tenu et comment une méthode de saisie compose. Une app n'a besoin de rien de cela, et
[Photon](Photon-fr) est là où commencer. Cette page est pour le contributeur, et pour une app qui
dessine sur Photon quelque chose qu'elle ne dessine pas sur le web.

## Pourquoi propriétaire, pourquoi pas de Skia

Posséder un étage natif veut dire posséder **toute** la pile de rendu : des backends Metal et Vulkan
directs avec des **shaders précompilés**, pas une enveloppe sur Skia. Cela achète :

- **Des performances prévisibles** : registre fixe d'états de pipeline, zéro compilation de shaders à l'exécution (la source de saccades qu'Impeller a été construit pour tuer). Les caches de pipeline persistent entre les lancements sur les deux backends.
- **Une surface minuscule** : rendre une UI a besoin d'une poignée de primitives, pas d'une bibliothèque 2D générale.
- **Un seul modèle normatif** : les mêmes mathématiques, vérifiables au pixel, sur la référence CPU et sur chaque backend GPU.

## L'architecture d'un coup d'œil

```
C# components (write-once, eQuantic.UI.Primitives vocabulary)
        │  Build(ComponentContext)          // pure, token-based, mode-free
        ▼
eQuantic.UI.Native.Framework                // C# flex layout engine (spec A2)
        ▼
eQuantic.UI.Native.Components               // PhotonRealizer: abstract tree → display list
        ▼
eQuantic.UI.Native.Engine                   // geometry, color model, Sdf.cs (NORMATIVE), DisplayList
        ▼
IRenderBackend
   ├── eQuantic.UI.Native.Engine.Reference  // scalar CPU rasterizer (golden ground truth, never shipped)
   ├── eQuantic.UI.Native.Engine.Metal      // Apple GPUs (macOS, iOS)
   └── eQuantic.UI.Native.Engine.Vulkan     // Android

eQuantic.UI.Native.Shell.MacOS / .iOS / .Android / .Windows   // the window/host per platform
```

## Le cœur normatif

- **`Sdf.cs` est une spécification, pas une bibliothèque** : distance signée de rectangle arrondi par coin, trait centré (`|d| − w/2`), rampe de couverture d'anti-aliasing d'un pixel. Chaque rastériseur, la référence CPU et les shaders de fragment du GPU pareillement, implémente exactement ces formules.
- **Modèle de couleur** : écriture en sRGB → **mélange prémultiplié des valeurs encodées en sRGB** → stockage en sRGB, comme mélangent les navigateurs, Flutter et Skia, si bien qu'une peinture translucide se lit sur Photon comme sur le web : du blanc à demi-alpha sur du noir donne 128. Une image reste filtrée en lumière linéaire, et le bord d'un glyphe reçoit une correction de couverture (le mask gamma de Skia) pour que le texte garde sa graisse (*Depuis 0.2.0-preview.80*).
- **Listes d'affichage** : enregistrements `DrawCommand` plats et sans tas, neuf sortes : Clear, FillRRect, StrokeRRect, ShadowRRect (l'ombre analytique de l'élévation), BeginLayer/EndLayer (opacité de groupe), Texture (couverture A8 ou images RGBA8), BackdropBlur (verre dépoli) et FillAnnularSector (la tranche d'anneau, depuis 0.2.0-preview.45) ; peintures unies, linéaires à deux arrêts et radiales elliptiques ; transformations 2D cuites et découpes en espace écran.

## Le harnais d'images golden

Chaque scène se rend par un backend dans une surface, relit les pixels sRGB et les compare à des PNG golden commités (codec sans dépendance, flux de régénération avec `EQ_UPDATE_GOLDENS=1`, tolérance de ±2, artefacts d'échec avec des différences amplifiées). Le catalogue de scènes est partagé : le backend de Référence épingle les golden, les backends GPU lancent le même catalogue pour la parité, et **la parité GPU↔CPU tient sur tout le catalogue partagé dans la tolérance golden**, sur Metal et sur Vulkan.

Les backends GPU sont pilotés par des **liaisons typées et minces d'`objc_msgSend` et de P-Invoke : aucun framework de liaison, aucun shim C, zéro paquet tiers**.

## Rendu des composants

Le réalisateur natif dessine du vrai habillage de composant (remplissages résolus par token, bordures à l'intérieur, rayons par coin) :

| Sous-système | État |
|---|---|
| Formes, bordures, dégradés, transformations, mélange, découpe | ✅ Complet, testé au golden |
| Mise en page (flex + wrap, grille, piles, adaptatif, troncature) | ✅ Moteur en C# |
| Ombres (élévation) | ✅ `ShadowCoverage` analytique, les deux backends |
| **Texte** | ✅ RÉEL. Primitive `Texture` (couverture A8 × teinte) + `ITextRasterizer` de plateforme ; macOS = **CoreText** (frameworks du système seulement, pas de HarfBuzz ni de FreeType là où la plateforme a un moteur de texte). Un seul moteur mesure ET rastérise, donc les coupures de ligne s'accordent par construction. Deux fontes : la proportionnelle du système et sa **monospace** (`TypeStyle.Mono`). **Aucun glyphe n'est jamais coupé** : le bitmap est dimensionné depuis la boîte d'ENCRE de la ligne (`CTLineGetImageBounds`, pas les métriques déclarées de la police, puisque la queue d'un `g` profond passe au-delà) et rapporte de combien au-dessus de la boîte de ligne il a dû aller, donc le réalisateur relève le dessin d'exactement cela et la boîte de ligne atterrit quand même là où la mise en page l'a mise |
| **Icônes** | ✅ RÉEL. Analyseur de tracés SVG en C# pur (jeu complet de commandes, arcs par F.6.5) + rastériseur CoreGraphics, la même primitive Texture. Le raster est fait des pixels de l'appareil que la courbe couvre : des pixels entiers quand seule l'échelle de l'appareil l'entoure, comme un remplissage, et là où la transformation la place sous une échelle, si bien qu'un texel est toujours un pixel |
| Opacité de groupe / transformations | ✅ Couches du moteur |
| Compositeur de défilement | ✅ Le décalage de chaque vue gardé sur sa position, épinglage `Pinned` réel (vertical) |
| Mouvement | ✅ Mouvement en boucle, entrée et sortie de Presence avec relecture d'instantané de commandes, et **chaque canal de style glisse**, voir plus bas |
| Dessin personnalisé | ✅ `Canvas` : l'app peint les formes propres du moteur dans sa boîte, et le pointeur arrive dans ses coordonnées |
| Gestes | ✅ Chaîne de survol, pression avec annulation par jeu, glisser pour écarter (suivre + glisser) |
| Surcouches ancrées | ✅ Couches de surcouche synthétiques positionnées depuis des limites d'ancre absolues |
| Images | ✅ RÉEL sur Apple et Windows. Décodées par la plateforme (`CoreGraphicsImageLoader` sur les shells Apple, `WicImageLoader` sur Windows) en textures RGBA8 en sRGB direct, dessinées par la même primitive Texture que le texte et les icônes. Le shell Android n'a pas encore de décodeur, donc là une `Image` dessine sa surface de remplacement `SurfaceSubtle` |

### Une phrase se dessine suite par suite

*Depuis **0.2.0-preview.28***  <!-- eq:since 0.2.0-preview.28 symbol="TextFragment" src="src/eQuantic.UI.Native.Framework" -->

Un paragraphe riche (`Text.Spans`) se dessine suite par suite, comme le web émet un span par suite.
L'unité est un FRAGMENT, une suite sur une ligne, parce que c'est la seule pièce avec un rectangle et
que les deux moitiés en ont besoin : chaque fragment se rastérise dans son propre style (graisse,
mono, italique, sa propre taille), et le rectangle d'un fragment lié est une région de contact depuis
laquelle le shell navigue, donc les liens en ligne sont pressables sur Photon.

#### Un paragraphe aligne ses lignes

`Text.Align` aligne les lignes d'un paragraphe sur Photon comme sur le web : un paragraphe centré
de deux lignes centre chaque ligne, pas seulement le bloc, ce qu'UNE ligne obtient de toute façon de
son conteneur.

Ce n'est pas un simple passage, parce que chaque service de texte coupe son raster au plus près de
la ligne la plus longue et qu'il n'y a pas de boîte dans laquelle aligner. Décaler le raster fini de
(boîte − raster) / 2 centre le BLOC, et pour un paragraphe dont la ligne la plus longue remplit déjà
sa boîte, c'est un décalage d'à peu près zéro tandis que les lignes courtes restent à gauche,
exactement le cas qui fait mal. **L'alignement est par LIGNE.** Le rastériseur le prend, les trois
services placent chaque ligne d'après lui, et les barres de remplacement sans affichage placent leurs
rectangles par la même arithmétique, et c'est ce qui le rend assertable sans aucun service de texte de
plateforme dans la boucle.

Deux conséquences à connaître quand vous l'utilisez :

- **Un `Text` de Photon prend la largeur que son parent décide**, comme le fait un bloc sur le web et
  comme le fait celui de Flutter sous une contrainte serrée : une `Box` avec une largeur, une `Row` ou
  une `Column` qui étire ses enfants, la page elle-même. Ses lignes s'alignent sur cette largeur, la
  plus longue comprise. Là où rien n'en décide une (le long d'une `Row`, dans un bouton), le texte est
  la largeur de son contenu, donc le bloc dans lequel une ligne se centre est la ligne la plus longue
  du paragraphe, et le paragraphe dans son ensemble est placé par son conteneur. Centrer le bloc et
  centrer ses lignes sont deux travaux différents, et une étiquette de deux lignes dans une forme (les
  nœuds de `Mermaid`, par exemple) veut les deux.
- **Un paragraphe riche s'aligne aussi**, et ses pièces bougent avec la ligne plutôt qu'avec le
  raster, donc une suite liée reste pressable là où elle est dessinée. Ce sont deux calculs séparés
  dans le code et ils passent par une seule fonction exprès : un lien qui bouge à l'écran et pas dans
  le test de contact est un lien qui cesse de fonctionner.

L'interaction est branchée : `PhotonHost` garde son arbre d'une image à l'autre, `SetState` marque son composant pour l'image suivante, les touches se répartissent vers des régions de contact : la boîte dessinée sous le point gagne, et la cible qu'un contrôle garde au-delà de sa boîte (≥48dp sous un doigt, au moins 24dp sous un pointeur, voir [Densité](DesignSystem-fr)) ne répond que là où aucune boîte à côté d'elle n'est dessinée, ou devant la boîte dans laquelle elle se tient, donc une liste de rangées courtes donne à chaque rangée ses propres pressions ; un contrôle désactivé l'avale. Une boîte transformée prend le pointeur là où elle est dessinée, une boîte tournée dans sa forme, et une pression sur un champ, une surface de code, une feuille ou un canevas dessiné à l'échelle ou tourné atterrit sur le caret, la cellule ou le point sous elle ; une vue de défilement dessinée à l'échelle ou tournée révèle un contrôle focalisé et un caret aussi loin qu'elle le ferait sans transformation. Un champ de texte, une surface de code ou une feuille ne prend des pressions que là où elle est à l'écran dans la vue de défilement qui la montre. Le Counter natif fait touche → SetState → reconstruction de bout en bout dans les tests. `PhotonHost.FocusedId` rapporte ce qui tient le clavier, par l'id de sa position, **y compris un champ en cours d'édition** (le caret est l'indicateur de focus propre de ce champ), parce qu'un pont d'accessibilité de plateforme a besoin d'une réponse honnête, pas de la moitié de l'anneau.

#### Les doigts ne survolent jamais, et le survol survit à la reconstruction

*Depuis **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol="enum PointerKind" src="src/eQuantic.UI.Native.Components" -->

Les événements de pointeur portent un `PointerKind`, par ÉVÉNEMENT et non par hôte, parce que la
capacité de survol appartient à l'appareil qui est dans la main (un iPad gagne un pavé tactile, un
Android gagne une souris). Un `PointerMove` étiqueté `Touch` pilote les glissers, les panoramiques et
les sélections exactement comme une souris et ne saute que la résolution du survol ; un
`PressUp`/`PointerCancel` tactile efface le survol qu'une session d'entrée mixte a laissé derrière,
tandis qu'une souris garde son survol à travers un clic. Le shell macOS installe une `NSTrackingArea`
et route `MouseExited` vers `PointerLeave()`, donc franchir le bord de la fenêtre efface le survol au
lieu de le verrouiller.

L'identité du survol est la POSITION du nœud, pas la référence au nœud, comme celle d'une pression :
une reconstruction de composant remplace chaque instance, et un survol qui ne connaîtrait que
l'ancienne référence peindrait exactement une image. C'est aussi une CHAÎNE de chaque
région sous le pointeur (le `:hover` de CSS correspond à chaque ancêtre, et le réalisateur natif
répond à la même question que le jumeau web), et c'est ce qui laisse un Anchored ouvert par survol
rester ouvert pendant que vous survolez le déclencheur qui est dedans. Pressé gagne toujours sur
survolé sur la boîte qui a consommé l'échange.

### La fenêtre apprend la langue de la machine

*Depuis **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol="class PhotonCultureController" src="src/eQuantic.UI.Native.Hosting" -->

Un processus graphique lancé hors d'un terminal n'a ni `LANG` ni `LC_*`, donc .NET démarre invariant
même sur une machine pt-BR. Les shells résolvent la vérité de la locale de la plateforme et
l'appliquent avant la première image : `AppleLocale` lit `NSLocale`, où `preferredLanguages[0]` est la
culture d'UI (ressources) et `currentLocale` la culture de format (dates, séparateurs), nativement la
même paire que .NET modélise en `CurrentUICulture`/`CurrentCulture`, et `AndroidLocale` alimente les
deux statiques depuis `Locale.getDefault()`. `PhotonCultureController` possède l'écriture des
statiques (fil par défaut ET fil courant, pour que chaque fil ultérieur s'accorde) et repeint sur
`Apply`, la forme du contrôleur de thème ; enregistré en TryAdd, donc une app qui force une culture
gagne. Observer la locale de l'OS *changer* à l'exécution est une barrière par shell.

### Le flou de la boîte elle-même

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="record struct BlurKernel" src="src/eQuantic.UI.Native.Engine" -->

`BoxStyle.Blur` enregistre un `BeginLayer` qui porte le flou, dans la transformation où il est enregistré. Un moteur de
rendu demande à la liste d'affichage un `BlurredLayer` : les commandes du calque déplacées dans une cible à elles, de la
taille de ce que le calque peint de la surface et d'une dispersion autour : la pyramide répète ce qui se trouve au bord de
sa cible, donc rien ne doit s'y trouver. Il les dessine, parcourt la pyramide dual-Kawase que `BackdropBlur` utilise et
compose le résultat une fois, à l'alpha du calque et à travers sa découpe.

Le parcours est un `BlurKernel` : combien de fois la pyramide divise par deux, et à quelle distance du centre chaque passe
lit sur chaque axe. La profondeur seule donne huit flous, chacun environ le double du précédent ; la portée donne donc les
écarts types entre eux, calculée à partir de la variance des prélèvements et de l'échantillonneur. Le bord dessiné est à
moins de 2,5 % de celui de la gaussienne. Un arrière-plan garde les quatre profondeurs qu'il avait, avec une portée de 1.

## Mise en page : les règles CSS que le moteur vous doit

Le moteur natif est jugé contre le navigateur, parce que le jumeau web rend le même arbre là-bas :

- **Fill hérite de l'indétermination** : sur un axe où le parent se dimensionne par le contenu, un enfant `Fill` n'a rien à remplir et passe la question ; le reste n'est pas distribué sur un tel axe.
- **Sémantique de bloc sur la largeur, et une hauteur DÉCIDÉE se transmet** : une boîte dont la largeur est décidée étire un enfant CONTENEUR dimensionné automatiquement sur toute sa largeur (l'enfant div d'un div fait toute la largeur), tandis qu'un **bouton, un lien ou un input épouse** là : ils sont inline-block, et seul un étirement FLEX les traverse (`StretchKind`). La moitié de la hauteur est plus bas.
- **flex-shrink avec un plancher de min-content** : une ligne qui ne tient pas rétrécit ses éléments au lieu de déborder, et jamais sous le min-content de chaque élément (le mot le plus long d'un texte, la somme des enfants d'une rangée), sauf un `Flexible`, dont le minimum est zéro comme le fait le `min-width: 0` du web (`min-height: 0` dans une colonne) : il rend de la place au-delà du min-content de son enfant, et un enfant de taille fixe le déborde. Dans une colonne d'une seule ligne, une boîte ou un conteneur flex qui remplit la colonne sans hauteur fixe, et un scroller ou une table viewport sans hauteur fixe, rétrécissent jusqu'au minimum que le web écrit pour eux, et tout autre élément garde la hauteur de son min-content, donc un texte n'est jamais coupé. Le plancher compte doublement parce que la découpe garde les pixels ET le pointeur : une région de pression découpée ne peut pas être pressée.
- **Reflux par Min/Max** : quand une borne change l'étendue d'une boîte, son enfant se remesure contre la taille finale.

### Une hauteur décidée se transmet

*Depuis **0.2.0-preview.28***  <!-- eq:since 0.2.0-preview.28 symbol="hands that height to its child" src="src/eQuantic.UI.Native.Framework" -->

Une boîte dont la hauteur est DÉCIDÉE (fixe, remplie ou bornée) la transmet à son unique enfant, sur
les deux cibles, donc une Row dans une Box de 64dp atteint le bas de sa propre barre sans
`Height = Fill` à elle.

## Le caret, et ce qu'une sélection doit montrer

Une sélection a deux bouts et un seul d'eux bouge. Lequel n'est pas quelque chose qu'une personne peut
déduire de la bande, donc le caret est dessiné AVEC la sélection, pas à sa place : la bande dit quels
caractères sont tenus, le caret dit quel BOUT vous tenez, celui que ⇧-flèche bougera, celui depuis
lequel le caractère suivant remplace.

Deux règles vont avec, et les deux portent sur le fait d'être visible quand cela compte :

- **La phase du clignotement démarre au dernier DÉPLACEMENT du caret**, pas à l'époque. Sur une phase
  qui court librement, un caret qui vient d'arriver quelque part peut être dans sa moitié ÉTEINTE
  pendant une demi-seconde : vous appuyez sur ⇧→ et vous regardez rien. Chaque écriture au caret
  redémarre le cycle, et c'est pourquoi l'hôte les route toutes par une seule propriété.
- **Pendant qu'un glisser dessine une sélection le caret ne clignote pas du tout.** Le bout qui suit
  votre pointeur est la seule chose que vous regardez.

Sur le web le champ est un vrai `<input>` et le navigateur possède son caret ; ce qui est décrit ici est
ce que Photon peint, et ce que fait la surface d'éditeur (que les deux cibles peignent elles-mêmes).

### Le clignotement est CADENCÉ, pas épinglé

Un caret est un mouvement à 2 Hz, pas un mouvement à la vsync, donc un caret en édition PLANIFIE ses
images au lieu de garder la boucle de rendu chaude :

- `RenderFrame` laisse `NeedsRender` à faux quand le caret est la seule raison d'une image suivante, et
  note quand la prochaine TRANSITION du clignotement est due ;
- les ticks d'inactivité des shells (le minuteur 120 Hz de macOS, les callbacks de vsync des
  téléphones) demandent `host.IsFrameDue(nowMs)` à côté de `NeedsRender` : une présentation par
  demi-période, atterrissant sur la transition, ~2 par seconde au lieu de la fréquence de
  rafraîchissement de l'écran.

Le vrai mouvement (un spinner, un glissement, une transition) garde toujours la boucle chaude, et la
planification n'existe que pour le caret. Pendant qu'un glisser dessine une sélection rien n'est
planifié du tout : le caret est forcé solide et le mouvement propre du pointeur mène les images. Dix
secondes simulées d'un champ focalisé : 20 présentations, chacune inversant le clignotement, assertées
dans `CaretPacingTests`, le compte compris.

Le web n'a besoin de rien de tout cela : le navigateur possède le caret de l'`<input>`, et le div du
caret de la surface d'éditeur peut clignoter sur le compositeur.

## Ce qu'une image construit

Un hôte Photon garde un élément par nœud de son arbre d'une image à l'autre, l'arbre du milieu que
Flutter appelle l'arbre d'éléments (le plan est `docs/ELEMENT-TREE-PLAN.md`). Une image CONSTRUIT
d'abord, puis met en page et peint ce qui a été construit, donc un conteneur qui mesure un enfant deux
fois mesure un sous-arbre, construit une fois (*Depuis 0.2.0-preview.64*) :

- un `SetState` construit son propre composant, et ce qu'il construit, à l'image suivante, et rien
  d'autre ;
- une image dessinée seulement pour faire bouger quelque chose (une boucle, un glissement, une
  transition, une présence, un abonné du ticker d'images) ne construit rien ;
- une image après une entrée bâtit ce que ses handlers ont marqué avec `SetState`. Une touche tapée
  dans un champ ne bâtit rien de plus : le champ garde ce qui a été tapé et le montre jusqu'à ce que
  la page le bâtisse à nouveau, puis il montre ce que la page tient, que cette valeur ait changé ou
  non, comme le fait un champ sur le web après un rendu. Le handler d'une surface de code ou d'une
  feuille qui n'appelle pas `SetState` reçoit une image qui reconstruit tous les composants, parce
  que l'hôte ne voit pas quel composant montre ce que tient le modèle de la surface ;
- le travail posté pour le fil qui dessine bâtit ce qu'il marque ;
- `PhotonHost.Invalidate()`, un redimensionnement, un changement de densité et un rechargement à
  chaud reconstruisent tous les composants, parce que chacun change ce que lit tout build.

Un composant change donc ce qu'il montre par `SetState`, comme sur le web. Un modèle qui vit hors de
l'arbre, un contrôleur qu'une app pilote depuis un minuteur ou le réseau, est observé par le composant
qui le montre, qui appelle `SetState`, ou signalé à l'hôte avec `Invalidate()`.

Une instance avec état appartient à sa POSITION : le même type et la même clé au même endroit la
gardent, les membres d'une liste avec une clé la gardent où qu'ils se déplacent, et les autres la
gardent par index. L'enfant d'un overlay et le panneau d'un anchored se construisent quand leur couche
est montrée, et quittent l'arbre quand elle se ferme.

Ce qu'un nœud garde d'une frame à l'autre appartient aussi à sa position : le défilement d'un scroll
view, un glissement, ce qu'un `InView` a signalé en dernier, l'entrée d'un `Presence` et l'avancement
d'une transition. Un nœud dessiné à la place d'un autre, parce qu'une page en a remplacé une autre ou
qu'une clé a changé, commence avec les siens : sa liste à son propre défilement, sa boîte à sa propre
taille, son `InView` qui signale ce qu'il voit, et son `Presence` qui entre pendant que l'ancien
s'efface, comme sur le web.

L'hôte trouve aussi un contrôle par sa position. Une pression, le focus du clavier, le champ en cours
d'édition et le survol suivent l'élément du contrôle d'une reconstruction à l'autre, et aucun ne passe
à un nœud dessiné à sa place : une page qui en remplace une autre sous le focus ne le donne pas au
bouton de la nouvelle page, une pression dont le contrôle est remplacé avant que le doigt se lève ne
lance rien, et un focus dont le contrôle quitte l'arbre est lâché, comme celui d'un navigateur. Chaque
position porte un id entier dès qu'elle est montée et tant qu'elle vit (`Element.Id`), et c'est par
cet id que `PhotonHost.FocusedId` et les ponts d'accessibilité nomment un nœud.

## La taille de texte de la personne est une valeur

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="record TypeScale" src="src/eQuantic.UI.Primitives" -->

L'hôte met en page et dessine à un seul `TypeScale`, que portent ses `SystemSettings`. `LayoutContext`, `ITextMeasurer.Measure`, `ITextRasterizer.Rasterize` et la clé du cache de rasters le prennent là où ils prenaient un nombre, si bien qu'aucun appel ne peut dimensionner un texte en oubliant la fonction de la plateforme : elle est dans la valeur que l'appel passe déjà.

- `TypeStyle.ScaledSize`, `ScaledLineHeight` et `ScaledTracking` sont l'unique résolution. Un service de texte les appelle et ne garde aucune règle à lui.
- Une taille qui suit la fenêtre est résolue d'abord, par `TypeStyle.AtWindow(windowWidth, typeScale)`, qui rend un style dont le scaling est `Fixed`, pour que le service ne le fasse pas grandir une seconde fois.
- Un run est dimensionné par le scaling de son paragraphe.
- Aucune taille n'est arrondie à un pas : il n'y a pas d'atlas de glyphes par taille à borner, et un pas d'un demi-dp dessinerait le 18,8 d'Android à 19.
- Deux échelles de texte sont égales quand leur facteur et leur fonction le sont, un shell garde donc sa fonction dans un champ, et une lecture qui ne change rien ne demande pas de frame.

## Shaders : UNE source normative en Slang

`Sdf.slang` (translittérant `Sdf.cs`) compile hors ligne par la chaîne slangc épinglée en MSL +
SPIR-V commités : le fragment SDF plus le **fragment texturé** (`Load` de texel, au plus proche par
définition, parce que les rasters sont à l'échelle de l'appareil, parité exacte avec la Référence). Les
développeurs d'apps ne lancent jamais la chaîne de shaders ; ils consomment les artefacts commités.

## Performances : les promesses reçoivent des nombres

`PerfHarnessTests` mesure ce que la définition de fini promet (« 120 Hz, zéro allocation en régime
établi, budgets tenus ») au lieu de le supposer. Sur une scène en forme de tableau de bord (24 cartes +
une bande de mouvement en boucle), par image en régime établi (base série M) : **146 commandes de
dessin**, **realize p50 0,23 ms / p95 0,32 ms** contre le budget de 8,33 ms, et **allocation en régime
établi sous 39 Ko par image avec le recyclage d'images allumé**.

Ce qui garde le nombre bas :

- **aucune chaîne d'identité** : l'hôte trouve un nœud par son élément, donc une image ne forme aucun
  chemin pour le trouver et n'en garde aucun cache ;
- un **`DisplayListBuilder` réutilisé** : `Reset()` garde la capacité du tampon ; les shells font
  tourner un builder par boucle ;
- le **recyclage d'images** (`PhotonHost.RecycleFrames`, à demander, désactivé par défaut) :
  `RealizeResult` porte une histoire de propriété explicite. Avec le recyclage allumé, l'hôte POSSÈDE
  chaque image qu'il remplace, l'arbre remplacé alimente un `LayoutNodePool`, et l'image suivante est
  bâtie depuis lui. Les shells de production (macOS, iOS, Android) l'allument parce que rien ne retient
  leurs images ; les tests et l'outillage qui tiennent des `RealizeResult` le laissent éteint et gardent
  des arbres immuables.

Les plafonds sont épinglés comme des CLIQUETS de régression une marge au-dessus des nombres mesurés
(100 Ko en profil par défaut / 39 Ko avec pool, 200 commandes, alarme de 33 ms, le temps
délibérément lâche pour qu'une CI partagée ne devienne jamais instable). La moitié GPU de l'image reste
couverte par des golden de parité, pas par des temps de CI.

Un écran avec des couches ouvertes a sa propre règle. La scène dense n'a pas de surcouche, donc son
plafond avec pool ne dit rien d'un menu, d'une feuille et d'une infobulle ouverts ; la règle est ce
qu'UNE couche ajoute, la différence entre une scène à 24 couches et une à 32, sur les huit qui les
séparent. La partie dense fait les mêmes octets dans les deux, et entre 24 et 32 les listes par image
du réalisateur gardent une capacité, donc ce qui reste est le coût d'une couche et non d'une liste. Le
plafond est de 352 octets par couche, ce qui laisse moins de marge que le plus petit objet que .NET
alloue : un objet de plus par couche échoue. Le harnais tourne seul (`PerfHarnessCollection`,
parallélisation éteinte), parce qu'une règle d'octets par image mesurée à côté du reste de la suite en
mesure une partie aussi.

Chaque règle avec pool lit une image en régime établi, la plus petite valeur de plusieurs séries. Les
premières images d'une scène allouent davantage : un nœud recyclé garde sa liste d'enfants à la plus
grande taille qu'elle a eue, et avec 24 couches ouvertes la dernière liste grandit à l'image 332. Et ce
que l'hôte dit de l'entrée de la personne pour une image (l'appui, le focus, le pointeur, le curseur, la
composition) est gardé une fois pour toutes ses couches, donc ce qu'une couche ajoute ne grandit pas avec.

## IME : la composition est le texte de la plateforme

Pendant qu'un champ tient le caret, le shell macOS remet les événements de touche au contexte d'entrée
de la PLATEFORME (`NSTextInputClient` : la vue s'y conforme, enregistrée à l'exécution comme chaque
autre surcharge) :

- Une touche morte ou une méthode CJK compose sur plusieurs frappes en **texte marqué** : tenu par
  l'hôte (`SetMarkedText`), rendu EN LIGNE au caret avec un souligné, tandis que la VALEUR du champ
  reste intacte. La validation (`CommitText`) entre dans le champ par la même porte que chaque frappe ;
  annuler laisse le champ exactement comme il était. Composer sur une sélection la remplace, la même
  règle que la saisie. Un champ masqué compose à l'aveugle (faire écho à la composition ferait écho au
  secret).
- Les touches d'édition reviennent DU contexte d'entrée comme des sélecteurs
  (`doCommandBySelector:`) et rentrent par la même porte `OnKey`, réécrites en noms du DOM :
  Backspace, flèches (avec les variantes Shift et Alt), Home/End, Échap. Les accords Command et
  Control n'entrent jamais dans le contexte : ⌘A/⌘C/⌘Z appartiennent à l'app.
- `firstRectForCharacterRange` ancre la fenêtre de candidats au CARET (`CaretRect()` de l'hôte →
  inversion en y → vue → fenêtre → écran), donc le sélecteur CJK apparaît sous la composition.
- Preuve : `ImeCompositionTests` à l'hôte (séquence de touche morte, annulation, composition sur
  sélection, suivi du caret, plages, la perte de focus lâche la composition), et l'auto-test de fenêtre
  pilote les sélecteurs RÉELS enregistrés (`setMarkedText:` → `insertText:`) contre un champ vivant.
  Tapez `option+e e` dans n'importe quel champ pour voir `é` se composer.
- Portée : les surfaces de code composent à l'aveugle. La validation marche, mais la face de l'éditeur
  ne rend aucune suite marquée en ligne.

Sur un téléphone la composition n'est pas tenue à part : le clavier la garde dans le texte du champ, et
l'hôte ne fait que la marquer ([Le clavier du téléphone](Photon-fr#le-clavier-du-téléphone)).
