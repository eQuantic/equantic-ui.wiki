# Système de design Photon

> 🌐 Cette page en : [English](DesignSystem) · [Português](DesignSystem-pt-BR) · [Español](DesignSystem-es) · **Français** · [Deutsch](DesignSystem-de)

Le système de design derrière les [composants à écriture unique](WriteOnceComponents) : une spécification complète de tokens et de composants (conservée dans le dépôt à `docs/design/Photon-Design-System.dc.html`, la source de vérité) implémentée en **tokens C# typés** dans `eQuantic.UI.Primitives` et consommée par chaque cible de réalisation.

## Couches de tokens

- **Couleurs** : toute couleur est un `ColorToken` apparié clair/sombre ; les composants ne détiennent jamais de couleur brute. Les variantes interactives résolvent cinq sous-tokens (`Base`, `OnBase`, `Pressed`, un vrai token et non une surcouche, `Subtle`, `OnSubtle`). Désactivé n'est pas une couleur : c'est un groupe à 38 % d'opacité.
- **Couleurs de données** : ce avec quoi un graphique dessine ses données vit aussi sur le thème, `IAppTheme.Data`, une `DataPalette` de huit emplacements de série fixes, une rampe séquentielle, une paire divergente, les paliers d'état et un gris d'atténuation, auditée par `PaletteAudit` (voir [Styles](Styling)).
- **Échelle typographique** : pilotée par le rôle (`Display` … `BodyM`, `Caption`, `Label`) avec des bornes Dynamic Type par rôle, plus **l'extrémité dense** où vit tout habillage de bureau : `TitleSmall` (15/700, le barreau entre `Label` 13 et `Title` 20), `LabelSmall` (11, pour les rails d'état, les relevés d'inspecteur, les légendes de spécimen) et `Overline` (10/800, suivi élargi, le surtitre en capitales au-dessus d'un groupe). Une échelle qui s'arrête à 12dp est une échelle tactile ; une barre latérale, une barre d'outils et une barre d'état vivent toutes en dessous, et sans ces barreaux chacune d'elles sort d'un cinquième trop grande. Un style porte aussi sa **fonte** : `TypeStyle.Mono` sélectionne la monospace (celle du système, SF Mono sur un Mac), et `TypeStyle.Italic` la coupe inclinée (depuis 0.2.0-preview.28 c'est un AXE, donc le gras italique et le code en italique existent tous les deux), que le mesureur, le rastériseur et le cache de rastérisation respectent tous parce qu'ils s'indexent déjà sur le style.
- **Les boîtes de ligne suivent la taille** : `TypeStyle.WithSize(size)` met l'interligne à la même échelle (le `line-height` sans unité de CSS), et `TypeStyle.OfSize(size, weight)` en dérive un au 1,25× typographique. Ne corriger que la taille laisse un glyphe plus grand dans l'ancienne boîte, et c'est ainsi qu'un jambage descendant finit hors de sa ligne.
- **Une taille peut suivre la fenêtre** (*depuis 0.2.0-preview.61*) : `TypeStyle.WithFluidSize(min, percentOfWindow, max)` est le `clamp(34px, 4.2vw, 54px)` de CSS, un titre qui grandit avec la fenêtre entre un plancher et un plafond au lieu de sauter à chaque classe de fenêtre. Le web écrit le clamp et un interligne sans unité, Photon résout la taille depuis la fenêtre contre laquelle il met en page (`TypeStyle.AtWindow`), et une cible qui ne connaît aucune fenêtre (un courriel) fixe le plafond, ce que détient `Size`. Une taille donnée avec `WithSize` est de nouveau une taille en dp. C'est pour un paragraphe ou un rôle : un `TextRun` ne prend qu'une taille de sa surcharge, donc une série fluide est posée à son plafond, et une série qui doit grandir avec la fenêtre grandit avec son paragraphe.

  ```csharp
  var display = context.Theme.Type(TypeRole.Display).WithSize(40).WithFluidSize(34, 4.2f, 54);
  Text("Escolha o seu distrito.", styleOverride: display, headingLevel: 1);
  ```
- **Espacement** (`Space.S1`–`S16`, les pas de l'échelle `Spacing` du thème, base de 4dp, détenu par le gap, la marge n'existe pas), **rayon** (`Radius.Xs`–`Full`, borné par le moteur), **tailles d'icône** (les quatre de Photon, `IconSize` : 16/20/24/32), **toucher** (contrat de zone ≥48dp sous un doigt, plancher de 24dp sous un pointeur), **élévation** (une ombre analytique par nœud), **mouvement** (durées, courbes et ressort).

## Densité : le même bouton, 32dp sous un pouce et 26dp sous une souris

`Density` (`Comfortable` | `Compact`) est une propriété de la **cible**, jamais du site d'appel : une app ne demande jamais un bouton plus petit sur le Mac ; c'est le Mac qui demande une app plus dense. C'est la densité de Material et la taille de contrôle d'Apple, et c'est ce qui garde UN arbre honnête sur un téléphone et sur un bureau.

`Sizing.Height`, `PaddingX`, `LabelSize` et `HitTarget` se résolvent par elle (Small 32→26, Medium 40→32, Large 48→40, XLarge 56→48), et l'échelle de sélection aussi (`SwitchWidth`/`SwitchHeight`/`SwitchThumb`/`SwitchTravel`, `SelectionBox`, `RadioDot`). Sous un pointeur la **zone de contact cesse de s'étendre** : le minimum de 48dp est le contrat d'un doigt, et sur une barre d'outils de boutons de 26dp ces marges invisibles se chevaucheraient. Elle garde un plancher à la place, `Touch.MinPointerTarget` (24dp), le minimum que la SC 2.5.8 de WCAG 2.2 demande d'une cible : les barreaux Compact le dépassent déjà et ne grandissent pas, et un Checkbox ou un Radio sans libellé, une boîte de 20dp, est une cible de 24 × 24. Sur le web le jeu se place sous le contenu propre du contrôle, donc un bouton garde son survol et un contrôle à l'intérieur d'un Pressable garde ses propres contacts, y compris quand l'enfant du contrôle ne dessine aucune boîte (un `InView`, un `Adaptive`, une `Image` claire et sombre) : les premières choses en dessous qui en dessinent une sont remontées au-dessus du jeu (*depuis 0.2.0-preview.61*).

Elle atteint les composants par `ComponentContext.Density`, la même porte par laquelle arrive le thème, donc aucune signature de `Build` n'a changé. Celui qui décide est la cible : le shell macOS dit `Compact` ; l'amorçage web lit `(pointer: fine)`.

### Le serveur rend à la densité du navigateur

*Depuis **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="DENSITY_COOKIE" src="src/eQuantic.UI.Runtime" -->

Le serveur ne peut pas voir le pointeur, alors le navigateur le lui dit : le runtime laisse la densité que son pointeur demande dans un cookie de session (`eq-density`), et chaque requête ultérieure de la session est construite avec elle, dès son premier octet. La page dit à quelle densité elle a été construite, et l'hydratation descend à celle-là, donc elle adopte le balisage servi tel quel. À la première requête d'une session le serveur ne sait pas encore et construit `Comfortable` ; sous une souris la page entière bascule alors en `Compact` d'un coup, juste après l'hydratation.

Le cookie détient un fait de présentation sur l'appareil et s'en va quand le navigateur se ferme ; il n'y a rien à configurer.

> **L'échelle vit dans la couche de tokens, toujours.** Un composant ne garde jamais une copie privée de sa propre table de tailles, parce qu'une copie ne peut pas suivre la densité que la cible demande. `Sizing.Avatar(size)` et les barreaux de sélection existent pour que l'appelant lise le même nombre que celui que le composant dessine.

## Les réglages de la personne : mode, contraste, moins de mouvement et taille du texte

*Depuis **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="record SystemSettings" src="src/eQuantic.UI.Primitives" -->

Une personne dit quatre choses à son système qu'une app doit respecter, et le vocabulaire les garde en un seul enregistrement, `SystemSettings` : `Mode` (clair ou sombre), `Contrast` (un `ContrastLevel`), `ReducedMotion` et `TypeScale` (la taille de texte de la personne : le facteur dont grandit le texte de corps de la plateforme, 1 par défaut, jamais 0 ni moins, et la taille que la plateforme elle-même donne à un texte). Chaque membre est `required`, donc un shell ou un outil qui construit un hôte en oubliant un membre ne compile pas, et il n'y a pas d'enregistrement par défaut. Les noms sont ceux du vocabulaire, jamais ceux d'une plateforme : `ReducedMotion` est Réduire les animations sur les systèmes d'Apple, « Supprimer les animations » sur Android, les effets d'animation sous Windows et `prefers-reduced-motion` dans un navigateur.

Une app n'écrit rien pour eux. Un jeton de couleur se résout avec le mode et le contraste quand le frame est peint, chaque rôle de texte grandit comme son style le déclare ([Comment un rôle grandit](#comment-un-rôle-grandit-avec-la-taille-de-texte-de-la-personne)), et les transitions et les boucles du SDK lui-même se reposent avec moins de mouvement. Ce que chaque shell de Photon lit de sa plateforme est dans [Photon](Photon-fr#ce-quune-app-photon-suit-du-système).

### Un composant demande moins de mouvement

Un composant qui avance tout seul (une horloge, un carrousel) lit `context.ReducedMotion` là où il lit la densité, et se repose quand c'est vrai :

```csharp
public override VisualNode Build(ComponentContext context)
{
    _resting = context.ReducedMotion;            // le tick ne fait rien tant que le dernier build a lu true
    var step = _resting ? 0 : _step;             // et l'écran dessine son pas au repos
    // ...
}
```

C'est `false` sur le serveur, qui ne peut pas connaître le réglage de la personne, la réponse du navigateur sur le web une fois la page hydratée, et celle du système sur Photon. Une page s'hydrate avec le mouvement tel que le serveur l'a écrit, puis se règle sur la réponse du navigateur en un seul rendu, comme pour la densité. Quand la réponse change, chaque composant qui l'a lue est construit de nouveau (un stateful entend `OnDependenciesChanged` d'abord) et un composant qui n'a rien lu ne l'est pas. Un changement du contraste ne construit aucun composant, et un changement du mode ne construit que ce qui [montre le mode](#un-composant-montre-le-mode) : une couleur est un jeton, résolu quand le frame est peint.

Le web interroge le navigateur une seule fois : le runtime garde une seule requête et suit son événement de changement, si bien que la personne qui active le réglage pendant qu'une page est ouverte la voit se reposer aussitôt.

### Comment un rôle grandit avec la taille de texte de la personne

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="struct TypeScaling" src="src/eQuantic.UI.Primitives" -->

Un `TypeStyle` déclare comment il grandit, dans `Scaling`, si bien qu'un rôle, le style d'un slot de composant et un style écrit là où il sert grandissent chacun comme son auteur l'a dit. Il prend la place du plafond unique, `TypeStyle.MaxScale`. Il y a trois façons, et un quatrième nom pour le cas qui ne grandit pas :

| `TypeScaling` | Quelle est la taille à la taille de texte de la personne |
|---|---|
| `Platform` | Celle que la plateforme elle-même donne à un texte de cette taille, la boîte de ligne et l'interlettrage gardant le rapport du style. C'est ce qu'a un style qui ne déclare rien. |
| `Linear(growth, ceiling)` | `size × min(ceiling, 1 + growth × (s − 1))`, où `s` est le facteur de la taille de texte de la personne, jamais lu sous 0,5. La boîte de ligne grandit avec elle et l'interlettrage ne change pas. Sans plafond, il n'y en a pas. |
| `Stops(…)` | Une taille et une boîte de ligne à chaque facteur d'une table, une droite entre deux, et les valeurs des extrémités au-delà. L'interlettrage garde son rapport. |
| `Fixed` | `Linear(0, 1)` : la taille propre du style à toute taille de texte. |

```csharp
// Grows a third as fast as the text size, and stops at 1.15 times its size.
var hero = new TypeStyle(34, 40, FontWeight.ExtraBold, -0.4f, TypeScaling.Linear(0.3f, 1.15f));
Text("R$ 1.240", styleOverride: hero);

// Set at 11dp at every text size.
var legal = new TypeStyle(11, 14, FontWeight.Regular, 0, TypeScaling.Fixed);
```

`PhotonTheme` déclare une croissance et un plafond pour chaque rôle : Display 0,3 et 1,15, Heading 0,5 et 1,4, Title et TitleSmall 0,8 et 1,6, BodyL, BodyM, Label, Caption et LabelSmall 1 et 2, Overline 0,6 et 1,4. `MaterialTheme` déclare `Platform` pour chaque rôle, puisque Material déclare sa typographie en pixels mis à l'échelle et que chaque plateforme les fait grandir à sa façon.

**Une table d'arrêts** est la façon dont Apple déclare un style : une taille et un interligne à chacune de douze tailles de texte, et l'interligne n'est pas le rapport de la taille. Voici le Body d'Apple en tant que rôle :

```csharp
public sealed class AppleBodyTheme(IAppTheme inner) : IAppTheme
{
    private static readonly TypeStyle Body = new TypeStyle(17, 22, FontWeight.Regular, 0, TypeScaling.Platform).WithStops(
        new(14f / 17, 14, 19), new(15f / 17, 15, 20), new(16f / 17, 16, 21), new(1, 17, 22),
        new(19f / 17, 19, 24), new(21f / 17, 21, 26), new(23f / 17, 23, 29), new(28f / 17, 28, 34),
        new(33f / 17, 33, 40), new(40f / 17, 40, 48), new(47f / 17, 47, 56), new(53f / 17, 53, 62));

    public TypeStyle Type(TypeRole role) => role == TypeRole.BodyL ? Body : inner.Type(role);
    // …the rest delegates to inner
}
```

`WithStops` prend la taille et la boîte de ligne du style à l'arrêt du facteur 1, et une table sans cet arrêt est refusée. Est refusée aussi une table dont les facteurs ne montent pas strictement, ou dont les tailles ou les boîtes de ligne diminuent. `WithSize` est la façon de redimensionner un tel style : il met la table à l'échelle avec la taille, tandis que `with { Size = … }` laisse la table telle quelle. `WithFluidSize` refuse un style qui grandit par arrêts. Une croissance vaut au plus 2, et `TypeStyle.OfSize` prend son `scaling` sans valeur par défaut, si bien que chaque appel dit comment son style grandit. Un rôle qui doit être le Body d'Apple déclare la table : sur un iPhone à la plus grande taille d'accessibilité, `Platform` met un texte de 17 à 48, là où le Body d'Apple fait 53.

`ScaledSize`, `ScaledLineHeight` et `ScaledTracking` prennent le `TypeScale` du frame et sont l'unique résolution par laquelle chaque cible dimensionne le texte. Elles calculent en simple précision et n'arrondissent à aucun pas. Une taille qui suit la fenêtre grandit à ses deux extrémités, chacune comme le scaling du style fait grandir une taille de ce nombre de dp, et son milieu suit la fenêtre (`AtWindow(windowWidth, typeScale)`). Les services de texte de Photon ne dessinent pas encore l'interlettrage (#2584).

### La page suit la taille de texte du navigateur

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="struct TypeCss" src="src/eQuantic.UI.Web" -->

Le web écrit chaque taille qu'un style fixe comme une fonction d'une seule longueur, `var(--eq-rem)`, que la feuille de style du thème déclare à `1rem` : un produit pour `Platform`, un `clamp()` pour `Linear` et une somme de rampes pour `Stops`. La boîte de ligne grandit avec elle, le navigateur le calcule sans script, et l'app n'écrit rien.

- **La taille de police du navigateur** déplace tout texte, dans tout navigateur. Un CSS propre à l'app qui change la taille de la racine, comme `html { font-size: 62.5% }`, entraîne tout le texte du SDK avec lui : ne touchez pas à la taille de la racine.
- **La taille de texte du système** atteint la page là où le navigateur la propose. Le document servi porte `<meta name="text-scale" content="scale">`, que Chrome lit à partir de la 146. Un Chrome plus ancien sur Android l'ignore.
- **Safari sur iOS** prend l'unité du style Body du système : sous une règle qui ne vaut que sur iOS, le body est composé en `font: -apple-system-body` et la racine reste à 16px. Sur un iPhone, un texte qui ne déclare aucune taille fait donc 17px à la taille de texte par défaut, et `em` le suit, tandis que `rem` ne bouge pas.
- **Firefox et Safari sur ordinateur** n'offrent aucun moyen de lire la taille de texte du système, la page suit donc la seule taille de police du navigateur.

Un composant qui calcule une géométrie à partir d'un style (la ligne d'un bloc de code) lit la taille de texte dans le navigateur une fois la page hydratée : le serveur a construit la page à 1. Un email écrit chaque taille en `px`, car un message n'a pas de taille de texte à lire. Une mise en page qui ne tient pas à une grande taille de texte déborde jusqu'à ce que les lignes puissent s'empiler (#2479).

### Un composant montre le mode

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="ThemeMode AppMode" src="src/eQuantic.UI.Primitives" -->

Un sélecteur clair et sombre montre dans lequel des deux se trouve l'app. Il lit `context.AppMode` et en demande un autre à `IThemeController` :

```csharp
public sealed class ThemeSwitch(IThemeController? theme = null) : StatelessComponent
{
    public override VisualNode Build(ComponentContext context) =>
        SegmentedControl(["Light", "Dark"], context.AppMode == ThemeMode.Dark ? 1 : 0,
            picked => theme?.Apply(picked == 1 ? ThemeMode.Dark : ThemeMode.Light));
}
```

`AppMode` est le choix propre de l'app tant qu'elle en a un, et celui du système sinon. Quand il change, qui que ce soit qui l'ait changé (ce sélecteur, une autre partie de l'app, le système de la personne), les composants qui l'ont lu sont construits de nouveau et rien d'autre ne l'est. Le sélecteur ne garde aucun champ à lui et ne s'abonne à rien.

`theme.Apply(null)` met fin au choix de l'app et suit de nouveau le système, ce que demande un troisième segment, « Système ». Un mode que l'app a appliqué tient jusqu'à ce que l'app en applique un autre, sur chaque cible : le système qui passe du jour à la nuit ne le reprend pas.

Le serveur dessine une page qui suit le système avec `AppMode` clair, puisqu'il ne peut pas voir le système de la personne. La page s'hydrate telle qu'elle a été servie et se règle sur la réponse du navigateur en un seul rendu.

**Ne choisissez jamais une couleur d'après lui.** Un `ColorToken` porte les deux modes et chaque cible le résout là où elle peint. Sur le web, un changement du mode repeint la page sans aucun build, donc une couleur choisie dans un build serait celle de l'autre mode jusqu'à ce que quelque chose construise de nouveau le composant. Aucun composant livré par le SDK ne lit `AppMode`.

## La fidélité à la spécification est testée, pas espérée

- Les valeurs des tokens sont épinglées, et **le contraste est recalculé dans les tests** pour chaque
  paire déclarée, deux fois : le ratio WCAG 2 et le contraste de luminosité APCA (Lc 75 pour le texte
  courant, 60 pour le texte atténué, les liens et les libellés, 15 pour la limite d'un champ), dans
  les deux thèmes. APCA est la raison pour laquelle les remplissages de la palette sombre sont plus
  clairs, avec du texte sombre dessus.
- Les pages du système de design sont elles-mêmes tenues au SDK : un chiffre qu'une page imprime est
  comparé à son token, l'état d'un bloc est dérivé de l'API publique, et tout token public est publié
  dans `docs/design/tokens.json` ou nommé comme exempté.
- Les métriques de composant viennent des tables de la spécification (p. ex. la table de tailles de Button : hauteurs 32/40/48/56) et sont vérifiées sur tous les axes : épinglages du réalisateur web en C#, images golden natives (clair et sombre), exécution de fixtures transpilées dans vitest.
- Les règles du résolveur de styles vivent en C# neutre vis-à-vis de la cible : les couleurs de chaque variante, y compris les Outline/Ghost/Link dérivés, viennent de `IAppTheme.Colors(variant)`, et le `Button` à écriture unique en dérive ses remplissages pressé et survolé (une variante remplie échange Base pour Pressed sur la même forme, Outline et Ghost prennent `SurfaceSubtle`).

## La règle « généré, jamais écrit à la main »

Les artefacts côté client qui portent des **valeurs** du système de design sont générés depuis la source unique C# et épinglés octet par octet en CI (une dérive casse la compilation ; les flux par variable d'environnement régénèrent) :

| Artefact | Générateur | Régénérer avec |
|---|---|---|
| Feuille de styles normative (propriétés personnalisées, `.eq-type-*`, `.eq-elevation-*`, variables de mouvement) | `PhotonCssGenerator` | (fonction pure, testée par valeur) |
| `design-system.generated.ts` (tokens, objet de thème, table de tailles de Button) | `DesignSystemTsGenerator` | `EQ_UPDATE_DESIGN_TS=1` |
| `icons.generated.ts` (données de tracé des glyphes) | `IconTsGenerator` | `EQ_UPDATE_ICONS_TS=1` |
| Modules de composant transpilés et embarqués | sortie vive d'eqc | `EQ_UPDATE_TRANSPILED=1` |

La même règle alimente l'hydratation : le SSR (réalisateur C#) et l'abaissement client (TS) sont tenus identiques octet par octet par des littéraux épinglés de part et d'autre dans les deux suites de tests.

## Chaîne des icônes

Un enum `Icons` curaté (23 glyphes et ça continue : `Menu`, le déclencheur de navigation du shell compact, est arrivé en 0.2.0-preview.26) avec les données de tracé vivant **une seule fois** dans l'`IconRegistry` C# (masques alpha à tracé unique 24×24) : le web émet du `<svg fill="currentColor">` en ligne (la teinte voyage avec le token de couleur exactement comme le texte), le côté TS consomme le module généré, et le futur atlas natif de glyphes rastérise depuis le même registre. Contour et plein sont des glyphes distincts ; les icônes ignorent Dynamic Type.

## Styler sans CSS : le moteur atomique

L'écriture est à 100 % du C# typé (`BoxStyle`, `StyleDiff`, tokens), et il n'y a pas de plan CSS. Trois lois gouvernent la réalisation web :

1. **Une sémantique** : le même vocabulaire de style pilote des valeurs en dp sur Photon et du CSS sur le web.
2. **Aucun plafond d'expressivité** : Wrap, Grid, AspectRatio, AlignSelf, Opacity de groupe, Transform2D statique, diffs d'état Hover/Focus, adaptativité par classe de taille de fenêtre (`AdaptiveNode`), Pinned, Layer, défilement sur les deux axes.
3. **Aucune réécriture par construction** : toute déclaration régulière s'abaisse en UNE classe atomique dédupliquée (`eq-` + hachage FNV-1a de `prop:value`, après un tiret bas quand le hachage commence par `vc`, `vm` ou `vx`, qui nomment les bras d'un `AdaptiveNode`) ; les couleurs de thème référencent `var(--eq-color-*)` ; le SSR rassemble les règles de la page dans un unique `<style id="eq-atomic">` que le client **adopte par identité** (hydratation = égalité de classes, imposée de bout en bout par le test e2e d'identité). ~118 règles / 4,8 Ko couvraient tout le showroom. Ce que tout nœud d'une sorte déclare à l'identique est plutôt une classe de la sorte, écrite une fois dans la feuille de style du thème : `eq-box` sur chaque Box, Row et Column (border-box, et une cible du pointeur), `eq-press` sur chaque pressable (le bouton du navigateur défait), de sorte que le markup d'une page ne les répète pas sur chaque élément.

Les pseudo-états s'abaissent en règles atomiques de pseudo-variante (`:hover`/`:focus-visible`, zéro JS) ; les classes de taille en classes fixes de barrière média. Le `StyleAtomizer` C# et le `style-atomizer.ts` TS sont des jumeaux identiques octet par octet (fixture épinglée de part et d'autre).

## Thématiser = fournir un `IAppTheme`

Une interface (couleurs en paires `ColorToken` clair/sombre, rôles typographiques, échelle de forme, spécifications d'élévation, opacité de désactivé, et le document autour des composants : voir [Le document est au thème](#le-document-est-au-thème)), sélectionnée via `AddUI(...).UseTheme(...)` et pontée du SSR au client.

**Basculer clair/sombre à l'exécution est un SERVICE** : `IThemeController` se prend par constructeur comme toute capacité, et le composant n'apprend jamais quelle cible a répondu. L'exécuteur natif repeint la fenêtre contre l'autre palette, le navigateur inverse une seule déclaration `color-scheme` (toute la palette web est écrite en paires `light-dark()`, donc l'échange ne construit que ce qui [montre le mode](#un-composant-montre-le-mode)). `ITextClipboard` est offert de la même façon pour le bouton Copier d'une page. Deux implémentations sont livrées : **PhotonTheme** (celle par défaut) et **MaterialTheme** (du vrai Material 3 : ligne de base `MaterialTheme.Instance` ou couleur dynamique `FromSeed(color)` via un portage CAM16/HCT validé contre les valeurs de Google). La forme est pilotée par le thème ; le même arbre de composants change de marque en une ligne.

### Niveaux de contraste

*Depuis **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="enum ContrastLevel" src="src/eQuantic.UI.Primitives" -->

Qui augmente le contraste de son système reçoit une palette d'un cran plus forte, et l'app n'écrit
rien pour cela. Le réglage du système est l'entrée, comme pour clair et sombre : Augmenter le
contraste sur iOS et macOS, le niveau de contraste sur Android 14 et suivants, et
`prefers-contrast: more` dans le navigateur. Les thèmes à contraste élevé de Windows remplacent toute
la palette par celle du système, et sont une demande à part.

Chaque `ColorToken` se résout sur deux axes, `token.Resolve(ThemeMode, ContrastLevel)`, et un thème
dit ce que devient un token en `ContrastLevel.More` avec `WithMore` :

```csharp
public ColorToken TextMuted { get; } =
    new ColorToken(light, dark).WithMore(moreLight, moreDark);
```

Un token sans paire More se résout en sa paire Standard, si bien qu'un thème qui n'a jamais entendu
parler des niveaux de contraste peint pareil aux deux. PhotonTheme livre la palette More du handoff :
un niveau APCA au-dessus (texte Muted 60 → 75, Secondary 75 → 90, libellés sur remplissages et
Subtles 60 → 75, BorderStrong 15 → 30), jamais sous les cibles WCAG 2, et ses tests tournent une fois
par niveau. Sur le web, les variables de couleur du thème sont déclarées à nouveau sous
`@media (prefers-contrast: more)`, si bien que chaque classe atomique suit sans classe à elle.
Photon résout chaque token avec le niveau au moment de peindre.

Un jeton propre à l'app monte de la même façon, que son thème déclare une paire More ou non.
Le web écrit un jeton doté d'une paire More avec ses deux paires, chacune derrière un interrupteur
que la même requête bascule, donc un texte, une bordure ou une tuile teintés par lui peignent leurs
couleurs More sur le web comme sur Photon.

#### Un niveau intermédiaire

*Depuis **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="WithMedium" src="src/eQuantic.UI.Primitives" -->

`ContrastLevel` a trois membres : `Standard`, `Medium` et `More`. Un langage qui définit un niveau
intermédiaire, le contraste moyen de Material, déclare une paire pour lui avec `WithMedium`, à côté de
`WithMore` :

```csharp
public ColorToken Outline { get; } =
    new ColorToken(light, dark)
        .WithMedium(mediumLight, mediumDark)
        .WithMore(moreLight, moreDark);
```

Chaque appel déclare un niveau et laisse l'autre tel qu'il était, donc les deux appels donnent le même
token dans n'importe quel ordre. Un token garde les paires comme elles ont été déclarées, une jambe
égale à sa jambe Standard comprise : « pareil en Medium qu'en Standard, et plus fort en More » est un
token qu'un thème peut déclarer.

Un niveau qu'un token ne déclare pas répond le plus proche de ceux qu'il déclare :

| Niveau lu | Le token répond |
|---|---|
| `Medium` | sa paire Medium, sinon sa paire More, sinon sa paire Standard |
| `More` | sa paire More, sinon sa paire Medium, sinon sa paire Standard |

Ainsi un thème qui ne déclare que More le peint en Medium, et un token qui ne déclare que Medium le
garde en More : une personne qui demande le maximum de contraste n'en reçoit jamais moins qu'au niveau
inférieur. Deux tokens sont égaux quand ils peignent pareil, donc une paire Medium déclarée égale à la
paire More ne change rien, et `WithOpacity`, `MidpointWith` et les tons de référence dérivent les trois
niveaux. Les nombres de `ContrastLevel` sont l'ordre dans lequel les niveaux sont arrivés (`Medium`
vaut 2), jamais un ordre de contraste : ne comparez pas les niveaux avec `<` ou `>`.

Quel réglage sélectionne quel niveau :

| Cible | `Standard` | `Medium` | `More` |
|---|---|---|---|
| Android 14 et suivants | le niveau de contraste sous 1/3 | à partir de 1/3 | à partir de 2/3 |
| iOS et macOS | Augmenter le contraste désactivé | jamais : Apple définit deux niveaux | Augmenter le contraste activé |
| Windows | pas de thème de contraste | jamais | un thème de contraste |
| Le web | `prefers-contrast` n'est pas `more` | jamais : aucun navigateur ne signale de niveau intermédiaire | `prefers-contrast: more` |

Le nombre d'Android va de -1 à 1, et ses réglages écrivent 0, 0,5 et 1, qui sélectionnent les trois
niveaux. Android avant la version 14 est `Standard`. Les seuils sont ceux que Material Components pour
Android applique pour choisir entre les trois palettes d'un thème. Une page dans un navigateur sur un
téléphone réglé au niveau intermédiaire peint `Standard`, là où une app Photon sur le même téléphone
peint `Medium`, car aucune API ne donne le nombre à la page. PhotonTheme ne déclare pas de paire
Medium : son langage définit deux niveaux, donc son Medium est son More. `MaterialTheme` n'en déclare
pas encore au-dessus de Standard.

### Slots du thème

*Depuis **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="record ControlsTheme" src="src/eQuantic.UI.Primitives" -->

Ce qui donne à un contrôle son allure, c'est au thème de le dire, par des slots : un record par
famille de composants, chaque membre facultatif. `Controls` est l'échelle que lit tout contrôle à
taille (hauteur, marge horizontale et taille du libellé par taille et densité, et l'espacement,
l'icône et le rayon par taille), et `Button` porte l'échelle propre au bouton et les valeurs qu'il lit
au lieu de constantes (sa largeur minimale, la graisse et l'approche de son libellé, la largeur et
la couleur du contour, la marge d'un lien, et le remplissage des variantes outline et ghost sous le
pointeur ou à l'appui).

Un contrôle prend chaque valeur du slot de sa famille, puis du `Controls` du thème, puis de sa propre
valeur par défaut, à la densité de la cible. Ainsi un thème qui change la hauteur d'un contrôle moyen
change tous les contrôles moyens d'un coup :

```csharp
builder.Services.AddUI(ui => ui.UseTheme(PhotonTheme.Instance.With(
    controls: new ControlsTheme
    {
        Height = new DensityLadder
        {
            Comfortable = new SizeLadder { Medium = 44 },
            Compact = new SizeLadder { Medium = 36 },
        },
    })));
```

Un échelon omis garde celui du design system : `With` superpose chaque slot qu'il reçoit à celui du
thème, membre par membre, si bien que nommer une valeur garde toutes les autres que le design system
a fixées, échelles imbriquées comprises. Il transmet tous les autres membres du thème, ses valeurs par défaut comprises, là où un thème enveloppé à la
main ne transmet que les membres qu'il déclare. Les slots arrivent au navigateur avec le reste du
thème, si bien qu'une page les garde après l'hydratation. PhotonTheme les remplit avec les tailles du
design system lui-même, et le Button de MaterialTheme est le bouton commun de Material 3.

#### Le style propre d'un composant

*Depuis **0.2.0-preview.75***  <!-- eq:since 0.2.0-preview.75 symbol="ButtonTheme? style = null" src="src/eQuantic.UI.Components" -->

Un composant prend aussi l'enregistrement du slot de sa famille comme `style:`, posé sur le slot du thème
membre par membre : ce qu'il nomme l'emporte, et ce qu'il laisse nul est celui du slot, puis de l'échelle et
du défaut. C'est la première étape de l'ordre, pour une instance, là où `With` vaut pour un thème entier :

```csharp
Button("Delete", Variant.Outline, style: new ButtonTheme { MinWidth = 120 })
Checkbox(accepted, onChanged, "I agree", style: new SelectionControlsTheme { Box = new DensityPair { Comfortable = 24 } })
Dialog("Delete the report?", "It goes for good.", actions, style: new ModalTheme { DialogMaxWidth = 480 })
```

Les boutons (`Button` et `FormSubmit` avec `ButtonTheme`, `IconButton` avec `IconButtonTheme`), les chips
(`ChipTheme`), les contrôles de sélection (`Checkbox`, `RadioGroup`, `Switch` et `Slider` avec
`SelectionControlsTheme`) et la progression (`ProgressBar`, `PullToRefresh` et `Skeleton` avec
`ProgressTheme`) le prennent, sur le web comme sur Photon.

De même pour les badges (`Avatar`, `Badge` et `EmptyState` avec `BadgeTheme`), les notifications (`Banner`,
`Toast` et `CookieConsent` avec `NoticeTheme`), les surfaces (`Dialog`, `BottomSheet` et `Drawer` avec
`ModalTheme`) et les menus (`Menu`, `ContextMenu`, `Popover` et `Tooltip` avec `MenuTheme`). Un avatar
dimensionné par son propre style déplace le séparateur de la ligne de liste qu'il ouvre.

#### Les slots des contrôles de formulaire

*Depuis **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="record IconButtonTheme" src="src/eQuantic.UI.Primitives" -->

Les contrôles de formulaire ont un slot par famille, lu dans le même ordre :

| Slot | Stylise |
|---|---|
| `IconButton` | IconButton : l'échelle du glyphe, la forme, le contour, et le remplissage et la teinte des types discrets |
| `Input` | TextInput, SearchField, Select, TimePicker : les marges, la bordure au repos et au focus, les coins, les remplissages, le type du libellé et de l'aide, et le panneau d'un sélecteur et ses lignes |
| `SelectionControls` | Checkbox, RadioGroup, Switch, Slider : la case, le point, le rail et le bouton du switch, le rail et le curseur du slider |
| `Segmented` | SegmentedControl, Stepper : la lèvre, le rail et son contour, le segment choisi, la bordure et les glyphes du stepper |
| `Chip` | Chip : marge, libellé, coin, remplissage, le contour d'un chip de filtre non choisi et la bordure quand il est choisi |

Un contrôle de sélection varie seulement avec la densité, ses tailles sont donc un `DensityPair`, avec
un côté confortable et un côté compact. La taille d'un glyphe est aussi celle du slot, en dp.
Une couleur que le contrôle prend de sa variante reste celle de la variante ; le slot garde
celles que le contrôle a choisies lui-même.

```csharp
ui.UseTheme(PhotonTheme.Instance.With(
    selectionControls: new SelectionControlsTheme
    {
        Box = new DensityPair { Comfortable = 24, Compact = 20 },
    }));
```

MaterialTheme remplit les cinq avec les spécifications de composant de Material 3 : un champ de texte
de 56dp, une case de 18dp, un switch de 52 sur 32 et un chip de 32dp au petit coin.

#### Les slots des surfaces

*Depuis **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="record ModalTheme" src="src/eQuantic.UI.Primitives" -->

Les surfaces, les menus, les avis, la progression et les cartes ont leurs propres slots : `Modal` (le
Dialog, le BottomSheet et le Drawer), `Menu` (le Popover, le Menu et le Tooltip), `Notice` (le Toast, le
Banner et la carte de consentement aux cookies), `Progress` (le ProgressBar, PullToRefresh et le
Skeleton) et `Card`. Chacun garde ce que ses composants lisent au lieu de constantes, la largeur maximale
et les marges d'un dialogue, les élévations, les formes et les couleurs, tandis que ce qui est
comportement (le seuil d'une traction, une durée) reste au composant. PhotonTheme les remplit avec les
tailles propres au design system, et MaterialTheme avec les spécifications de composants de
Material 3.

Une couleur que l'un des rôles du thème donne déjà, comme le texte d'un tooltip ou d'un toast, reste nulle dans
les deux thèmes, si bien qu'un thème qui recolore le rôle recolore aussi le composant.

```csharp
ui.UseTheme(PhotonTheme.Instance.With(modal: new ModalTheme { DialogMaxWidth = 560 }));
```

#### Les slots de la navigation et des collections

*Depuis **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="record NavigationTheme" src="src/eQuantic.UI.Primitives" -->

La navigation et les collections lisent les leurs de la même façon. `Navigation` porte l'allure des
onglets, de la barre et du rail de navigation, de la barre d'application, du fil d'Ariane, de la
pagination et de l'indicateur de page, `List` celle de l'élément de liste, du séparateur, de
l'accordéon et de la ligne à glisser, `Table` celle des deux tableaux, `Badge` celle du badge, de
l'avatar et de l'état vide, et `Calendar` celle du calendrier et du sélecteur de date : leurs tailles,
marges, espacements, bordures et le type du libellé, et les couleurs que chacun choisit. Une couleur
qu'une variante donne reste celle de la variante. PhotonTheme laisse nulle une couleur qui est l'un de
ses rôles, y compris le contour et le remplissage discret du Button : le composant lit le rôle
lui-même, donc un thème qui recolore le rôle recolore le composant. Le style du document rendu est un
slot lui aussi, `Markdown` (voir [Markdown](Markdown-fr)), tout comme l'aspect d'un élément qu'une liste triable
porte, `Sortable` (voir [Components](Components-fr)). MaterialTheme remplit Navigation, List,
Badge et Calendar avec les spécifications de Material 3 : une barre de navigation de 80dp aux
indicateurs de 64 sur 32, une barre d'application de 64dp, des éléments de liste de 56dp, un petit
badge de 6dp et des jours de 40dp.

### L'apparence entière d'une partie et les recettes d'un bouton

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="record PartStyle" src="src/eQuantic.UI.Primitives" -->

Un `PartStyle` déclare l'apparence entière d'une partie d'un composant en une seule valeur. Chaque membre est
facultatif.

| Membre | Ce qu'il déclare |
|---|---|
| `Padding`, `Background`, `Foreground`, `Border`, `CornerRadius`, `Elevation`, `Shadows`, `Opacity`, `Transition` | la boîte de la partie, comme `BoxStyle`, chaque couleur étant un `ThemeColor`, le remplissage un `ThemeBrush` et la bordure un `ThemeBorder` |
| `Shape` | un échelon de l'échelle de formes du thème ; `CornerRadius` l'emporte |
| `Role`, `Type`, `IconSize` | le style de texte et la taille d'icône de ce que la partie contient |
| `Hover`, `Focus`, `Pressed`, `Disabled` | un `PartDiff` : ce que cet état change au remplissage, à l'encre, au contour, à l'élévation, aux ombres et à l'opacité |

`PartStyle.Merge(under, over)` pose une apparence sur une autre membre par membre, chaque diff aussi. Une apparence
qui nomme un `Role` sans `Type` écarte le `Type` du dessous, et une qui nomme un `Shape` sans `CornerRadius` écarte
les coins du dessous. `ApplyTo(box, theme, variant, disabled)` pose une
apparence sur un `BoxStyle` : ce que l'apparence déclare l'emporte, et ce qu'elle laisse nul reste celui de la boîte.
Un composant à vous dessine une partie de la même façon :

```csharp
var card = new PartStyle
{
    Background = ColorRole.Surface,
    Border = new ThemeBorder(1, ColorRole.Border),
    Shape = ShapeScale.Medium,
    Hover = new PartDiff { Border = new ThemeBorder(1, ColorRole.BorderStrong) },
};

return Box(card.ApplyTo(new BoxStyle { Padding = EdgeInsets.All(Space.S4) }, context.Theme), Text("Total"));
```

#### Une couleur qui nomme un rôle

Un `ThemeColor` est une couleur à part entière (un `ColorToken`), un rôle du thème (`ColorRole`) ou aucune couleur :

```csharp
ThemeColor fill = ColorRole.Base;                                    // the fill of the variant being drawn
ThemeColor outline = ColorRole.BorderStrong;                         // a role of the theme
ThemeColor primary = ThemeColor.Of(ColorRole.Base, Variant.Primary); // a role of a variant it names
ThemeColor tint = ColorRole.TextPrimary.WithOpacity(0.1f);           // a role at an opacity
ThemeColor hovered = ColorRole.OnBase.WithOpacity(0.08f).Over(ColorRole.Base); // a layer over a fill
ThemeColor brand = new ColorToken(Color.FromRgb(0x1B, 0x5E, 0x4B), Color.FromRgb(0x9C, 0xCB, 0xAB)); // a literal
ThemeColor none = ThemeColor.None;                                   // no colour
```

`ColorRole` a un membre pour chaque couleur de `IAppTheme` et pour chaque membre des couleurs d'une variante (`Base`,
`OnBase`, `Pressed`, `Subtle`, `OnSubtle`, `Hover`), sous le même nom. La couleur est lue dans le thème en vigueur là
où le composant se construit, donc un thème qui recolore un rôle recolore toute apparence qui le nomme, y compris un
`Theme` autour d'une partie d'écran. `ThemeColor.None` retire ce qu'une apparence du dessous déclare au repos ou désactivée,
et un côté d'un `Border` dont la couleur est `ThemeColor.None` n'est pas un côté. Dans le diff d'un `Hover`, d'un `Focus`
ou d'un `Pressed`, `None` laisse l'apparence au repos, sauf dans un `Border` : la bordure du diff remplace toute la
bordure, et une bordure sans couleur retire donc le contour dans cet état.

#### Un remplissage qui est un pinceau

Le `Background` d'une apparence, au repos et dans un `PartDiff`, est un `ThemeBrush` : un [pinceau](Styling-fr#le-remplissage-dune-boîte-est-un-pinceau)
dont les couleurs sont des `ThemeColor`. Un `ThemeColor`, un `ColorRole` et un `ColorToken` se convertissent en un
remplissage d'une couleur, et un `Brush` en un dégradé ou un motif avec les jetons du thème. `ThemeBrush.Of(shape,
colors…)` est un pinceau dont les couleurs sont lues dans le thème : un `ThemeColor` pour chaque couleur que la forme
peint, dans l'ordre où `Brush.Colors` les liste, et un autre nombre est refusé. `ThemeBrush.None` ne déclare aucun
remplissage.

```csharp
var sheen = Brush.Linear(GradientDirection.ToRight, theme.Surface, theme.Surface);   // only its shape is used

var card = new PartStyle
{
    Background = ThemeBrush.Of(sheen, ColorRole.Surface, ColorRole.SurfaceSubtle),   // a gradient of two roles
};
```

Les couleurs sont résolues là où le composant se construit, donc le dégradé suit un thème qui recolore un rôle.
Un remplissage qu'une apparence déclare remplace le remplissage entier de la boîte, couches comprises.

#### Une ombre qui nomme un rôle

Les `Shadows` d'un aspect, au repos et dans un `PartDiff`, sont des `ThemeShadow` : une ombre dont la couleur est un `ThemeColor`, si bien qu'une recette nomme un rôle et qu'un thème qui recolore le rôle recolore l'ombre. Un `ShadowSpec` se convertit en l'une d'elles. Un aspect qui énonce une liste remplace celle qui est en dessous, et une ombre dont la couleur se résout en aucune est laissée de côté.

```csharp
var card = new PartStyle
{
    Background = ColorRole.Surface,
    Shadows = [new ThemeShadow(0, 0, 0, 1, ColorRole.BorderStrong) { Inner = true }],   // un anneau de 1dp à l'intérieur, dans un rôle
};
```

#### Les sortes d'un bouton sont des recettes

`ButtonTheme` contient `Controls`, `MinWidth` et `Container`. `Container` est un `VariantStyles` : un `PartStyle` par
`Variant`, et `All`, posé sous chacun. Un `Button` dessine la recette de sa variante et ne décide rien d'après la
variante. `ButtonTheme.Default` déclare les dix sortes du SDK en rôles, et `PhotonTheme` le répond :

| Variante | Au repos | Survol et appui |
|---|---|---|
| `Primary`, `Secondary`, `Destructive`, `Success`, `Warning`, `Info`, `Tertiary` | rempli avec `Base`, encre `OnBase` | `Hover`, `Pressed` |
| `Outline` | sans remplissage, contour de 1dp en `BorderStrong` | `SurfaceSubtle` |
| `Ghost` | sans remplissage | `SurfaceSubtle` |
| `Link` | sans remplissage, 6dp de padding de chaque côté | aucun |

Le slot d'un thème et le `style:` d'un bouton se posent sur `ButtonTheme.Default`, membre par membre. Un thème qui ne
répond pas au slot `Button` dessine ces recettes avec ses propres couleurs. L'échelle des contrôles donne la hauteur,
le padding, l'écart, la taille d'icône et le rayon, et une recette qui déclare un padding, une taille d'icône ou une forme l'emporte sur ceux de l'échelle. Le libellé est composé
avec le `Type` de la recette à la taille de l'échelle. Une recette qui déclare un `Role` sans `Type` prend la graisse et l'interlettrage du rôle et la taille de l'échelle.

Une couche plus proche l'emporte sur une plus lointaine, son `All` compris. L'ordre est le `style:` du bouton (le
membre de la variante, puis son `All`), puis le slot du thème (le membre de la variante, puis `All`), puis
`ButtonTheme.Default` (le membre de la variante, puis `All`). Ainsi, `style: new ButtonTheme { Container = new() { All = new() { Background = brand } } }`
recolore un bouton rempli, et un thème posé avec `With(button: …)` sur `MaterialTheme` qui déclare `All` l'emporte sur
les recettes de Material. Dans une même table, le membre propre à la variante l'emporte sur le `All` de cette table :

```csharp
builder.Services.AddUI(ui => ui.UseTheme(PhotonTheme.Instance.With(button: new ButtonTheme
{
    Container = new()
    {
        All = new() { Type = TypeStyle.OfSize(13, FontWeight.Bold, 0.1f, TypeScaling.Linear(1, 1.3f)) },
        Outline = new() { Border = new ThemeBorder(2, ColorRole.BorderStrong) },
        Ghost = new() { Background = ColorRole.SurfaceSubtle },
    },
})));
```

Une recette qui déclare `Disabled` dessine ce diff tant que le bouton est désactivé ou en chargement. Une recette qui
n'en déclare aucun dessine son remplissage, son encre et son contour avec le `DisabledOpacity` du thème. Un bouton
désactivé n'a ni apparence de survol, ni de focus, ni d'appui.

#### Une sorte à vous

`VariantStyles.Every(look)` met une apparence dans toutes les variantes, donc un bouton qui la reçoit comme `style:`
dessine cette sorte quelle que soit la variante qu'il nomme. Un membre que l'apparence laisse nul garde ce que la
sorte du dessous déclare, donc une sorte entière déclare tout membre qu'elle ne doit pas hériter :

```csharp
var tinted = new ButtonTheme
{
    Container = VariantStyles.Every(new PartStyle
    {
        Background = ColorRole.Subtle,
        Foreground = ColorRole.OnSubtle,
        Padding = EdgeInsets.Symmetric(Space.S4, 0),
        Border = new ThemeBorder(0, ThemeColor.None),
        Hover = new PartDiff { Background = ColorRole.OnSubtle.WithOpacity(0.08f).Over(ColorRole.Subtle) },
        Pressed = new PartDiff { Background = ColorRole.OnSubtle.WithOpacity(0.1f).Over(ColorRole.Subtle) },
    }),
};

return Button("Save", style: tinted);
```

#### Les boutons de Material

`MaterialTheme` (paquet `eQuantic.UI.Material`) déclare ses boutons comme des recettes, à partir des fichiers de
tokens de Compose Material 3 à la version 41.1.19 :

| Variante | Bouton de Material | Apparence |
|---|---|---|
| `Primary` | rempli | primary et on-primary ; monte à l'élévation 1 au survol |
| `Secondary` | rempli tonal | secondary container et on-secondary-container |
| `Outline` | à contour | contour de 1dp en outline-variant, libellé en on-surface-variant |
| `Ghost`, `Link` | texte | libellé en primary, 12dp de padding de chaque côté |
| `Destructive`, `Tertiary`, `Success`, `Warning`, `Info` | rempli, aux couleurs de la variante | Material ne nomme pas un tel bouton : c'est le choix du paquet |

Le contour du bouton détouré est posé par-dessus le bouton (`Overlay`) et ne prend pas de place : son libellé se trouve
là où se trouve celui des autres boutons.

Un survol, un focus et un appui posent la couleur du libellé sur le conteneur à 0.08, 0.1 et 0.1. Un bouton rempli ou
tonal désactivé a un conteneur en on-surface à 0.1 et un libellé en on-surface-variant à 0.38. Un bouton n'est jamais
plus étroit que 58dp. Le bouton surélevé n'est pas une variante : c'est un style que vous donnez à un bouton, dans
l'espace de noms `eQuantic.UI.Material` :

```csharp
Button("Save", style: MaterialButtons.Elevated)
```

Le code de Compose lui-même s'écarte de ses fichiers de tokens sur trois valeurs désactivées. Le
[README du paquet](https://github.com/eQuantic/equantic-ui/blob/main/src/eQuantic.UI.Material/README.md) les énumère ; le paquet dessine les valeurs des fichiers de tokens.

### Espacement

*Depuis **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="record SpaceScale" src="src/eQuantic.UI.Primitives" -->

Un `Space` est une distance qui est soit un **pas** de l'échelle du thème, soit un nombre **littéral** : `Gap(12)` est le littéral 12dp, et un pas est un échelon des dix que nomme le thème, `S1` à `S16`, chacun avec sa valeur en dp. `IAppTheme.Spacing` renvoie cette `SpaceScale` ; un thème qui n'en déclare aucune reçoit `SpaceScale.Default`, la grille de 4dp, et `SpaceScale.OnGrid(unit)` crée l'échelle d'une autre grille : chaque échelon est le numéro de son pas multiplié par l'unité. Les dix constantes `Space.S1` à `Space.S16` et `Space.Gutter` gardent leurs noms et leurs valeurs, donc aucun écran ne bouge.

```csharp
// The app's scale on a 6dp grid: its S4 rung is 24dp and its S8 rung is 48dp.
builder.Services.AddUI(ui => ui.UseTheme(
    PhotonTheme.Instance.With(spacing: SpaceScale.OnGrid(6))));

// The scale of one section, under the app's own.
new Theme(PhotonTheme.Instance.With(spacing: SpaceScale.OnGrid(8)), child)
```

`With(spacing:)` pose l'échelle sur le thème qu'il enveloppe, comme `With` le fait pour chaque slot. Un pas se résout contre le thème **le plus proche** : un sous-arbre sous un `Theme` d'une autre échelle se résout selon cette échelle, et le reste de la page garde celle de l'app.

Ce que chaque cible fait d'une échelle :

- **Web** : les dix variables `--eq-space-*` sont déclarées sur `:root` à partir du thème de l'app, et à nouveau sur l'élément propre de la section (la classe `eq-space-scope`) là où l'échelle d'un `Theme` diffère de celle en vigueur. Un pas s'écrit `var(--eq-space-s4)`, donc la cascade le résout là.
- **Photon** : la mesure garde l'échelle du thème en vigueur là où se trouve le nœud, et a le résolveur d'un pas.
- **E-mail** : le parcours a aussi le résolveur, en pixels, puisqu'un e-mail n'a pas de variables.

Aucun membre ne prend un `Space` : `EdgeInsets`, les écarts et les espacements internes des composants sont des nombres, et `Space.S4` est la constante 16. Une échelle déclare donc ses variables et répond à `Resolve` où on le lui demande, et rien de ce qu'un écran dessine ne bouge avec elle.

### Les records propres d'un thème

*Depuis **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="eQuantic.UI.Primitives.ThemeValues" src="src/eQuantic.UI.Primitives" -->

Les slots ci-dessus sont ce dont toute interface a besoin. Un langage de design en a davantage, et une app a ses propres valeurs, et aucune liste fermée du vocabulaire ne les contient. Un thème les porte comme des **records** : un record de données que le langage ou l'app déclare et que le thème répond depuis `IAppTheme.Values`.

```csharp
public sealed record BrandInks
{
    public ColorToken Forest { get; init; } = new(Color.FromRgb(0x1B, 0x5E, 0x4B), Color.FromRgb(0x9C, 0xCB, 0xAB));
    public ColorToken Paper { get; init; } = new(Color.FromRgb(0xFF, 0xFF, 0xFF), Color.FromRgb(0x1C, 0x17, 0x15));
}

public sealed class BrandTheme : IAppTheme
{
    public ThemeValues Values { get; } = ThemeValues.Of(new BrandInks());
    // … the members every theme answers
}
```

Un composant en lit un comme il lit les membres du thème lui-même, sur le serveur, dans le navigateur et sur Photon, et un sous-arbre le surcharge comme il surcharge un slot :

```csharp
var forest = context.Theme.Value<BrandInks>().Forest;

// a subtree
Theme(context.Theme.With(values: [inks with { Paper = Color.FromRgb(0xF4, 0xEF, 0xE6) }]), child)
```

- **Une couleur suit les modes.** Un `ColorToken` lu ainsi suit clair et sombre et le niveau de contraste sur les deux cibles, comme tout autre token. Dans le code d'une page, `token.MoreLight` d'un token qui ne déclare pas de jambe de contraste renforcé est sa jambe claire, comme sur .NET, et `MediumLight`, `MediumDark`, `DiffersAtMore`, `DiffersAtMedium`, `WithMedium` et `Resolve` existent.
- **Un record absent échoue là où il est lu.** `Value<T>()` sur un thème qui ne porte pas le record lève une exception qui nomme le record et le thème. `theme.Values.Get<T>()` répond null à qui veut seulement demander.
- **Un record est remplacé en entier.** `With(values: …)` pose un record sur celui de son type ; `inks with { Paper = … }` est la surcharge membre par membre que C# a déjà. Un thème porte un record de chaque type.
- **Un record est une donnée.** Ses membres sont un `ColorToken`, un `VariantColors`, un `TypeStyle`, une `FontFamily`, un `Space`, un `EdgeInsets`, un `ShadowSpec`, un `MotionSpec`, une `Curve`, un nombre, un flag, une chaîne, un enum, une liste de ceux-ci ou un record de ceux-ci. Jamais un delegate ni un nœud. Le build refuse un record dont un membre n'a pas de forme sur le fil, dans le SDK web et dans le natif, si bien qu'un record écrit pour une cible fonctionne sur l'autre : **EQ3108** le signale là où le type est remis à `ThemeValues.Of` ou lu avec `Value<T>()`, et **EQ2020** signale une lecture que le navigateur ne pouvait pas satisfaire, un record d'un paquet qui ne porte pas ses sources (voir [Architecture des paquets](PackageArchitecture-fr)).
- **Comment il traverse.** Le serveur écrit chaque record sous le nom complet de son type, dans le JSON du thème, sur le fil qu'utilise le résultat d'une Server Action, et le navigateur le ranime avec le jumeau du record lui-même à la première lecture ; une seconde lecture est la même instance. Une lecture gardée comme groupe de méthodes, `Func<BrandInks> read = context.Theme.Value<BrandInks>`, est la même lecture.
- **Le style de texte d'un slot traverse en entier.** Le `TypeStyle` d'un slot de composant arrive dans le navigateur avec sa face, son inclinaison, son flag mono et sa taille fluide.

#### `MaterialColorRoles`

*Depuis **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="eQuantic.UI.Material.MaterialColorRoles" src="src/eQuantic.UI.Material" -->

`eQuantic.UI.Material` publie les rôles de couleur qu'il dérive sous les noms mêmes de Material, depuis `MaterialTheme.Values`, pour le baseline et pour une graine : `context.Theme.Value<MaterialColorRoles>().InverseSurface`. Il porte `Surface`, `OnSurface`, `SurfaceVariant`, `OnSurfaceVariant`, `Outline`, `OutlineVariant`, `InverseSurface`, `InverseOnSurface`, `SurfaceContainerLow`, `SurfaceContainerHighest`, et `Primary`, `OnPrimary`, `PrimaryContainer` et `OnPrimaryContainer` avec les mêmes quatre pour secondary, tertiary et error : les rôles que le paquet dérive, non le schéma entier de Material 3. Les valeurs du baseline sont le schéma baseline publié par Google, tenues par un test. Le paquet porte ses sources, si bien qu'une page qui lit un rôle reçoit le jumeau du record et qu'une app qui n'en lit aucun n'expédie rien de Material.

## Le document est au thème

*Depuis **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="ColorToken ScrollbarThumb" src="src/eQuantic.UI.Primitives" -->

Le thème dessine la page autour des composants en plus des composants : sa surface, son texte, sa
police, la sélection, le placeholder de chaque champ et les barres de défilement. Une app n'écrit de
CSS pour aucun d'eux.

| Slot | Ce qu'il dessine | Par défaut |
| --- | --- | --- |
| `Background`, `TextPrimary` | la surface du document et son texte | ceux du thème |
| `TextFamily` | la police de tout texte qui n'en nomme aucune | null : celle de la plateforme |
| `Selection` | le voile derrière le texte sélectionné, celui de l'éditeur de code compris | `FocusRing` à 28 % |
| `OnSelection` | la couleur du texte sélectionné, celui de l'éditeur de code compris | null : le texte garde la sienne |
| `Placeholder` | le placeholder d'un champ vide | `TextMuted` |
| `ScrollbarThumb`, `ScrollbarTrack` | les barres de défilement de la page, et celles d'un tableau | `TextMuted` à 55 %, `SurfaceSubtle` |

Un thème qui n'en définit aucune dessine avec ces valeurs par défaut. Les barres de défilement de la
page restent celles du navigateur tant qu'un thème ne définit pas leurs deux slots :
`scrollbar-color` désactive le CSS `::-webkit-scrollbar` d'une app partout où il s'applique, et
celles du navigateur suivent déjà le clair ou le sombre du thème. Une marque définit celles qui
l'intéressent :

```csharp
public sealed class BrandTheme(IAppTheme inner) : IAppTheme
{
    public FontFamily? TextFamily => new("Atkinson Hyperlegible Next");
    public ColorToken Selection => new(new Color(0x1B, 0x5E, 0x4B, 255));
    public ColorToken? OnSelection => new(Color.White);
    // …le reste délègue à inner
}
```

Sur le web, chaque page porte la feuille de style du thème (celle de Photon quand l'app n'en a
choisi aucun), et elle vient avant le CSS propre de l'app, donc une règle que l'app ajoute avec `AddStyles`
l'emporte à chaque égalité avec celles du SDK (voir [ServerIntegration](ServerIntegration-fr#htmlshelloptions)).
Photon remplit sa fenêtre avec `Background`, compose le texte en `TextFamily` et dessine le placeholder
d'un champ, les barres d'un tableau et la sélection de l'éditeur de code à partir des mêmes slots.

## Nommer une police

*Depuis **0.2.0-preview.51***  <!-- eq:since 0.2.0-preview.51 symbol="string? Family" src="src/eQuantic.UI.Primitives" -->

Un thème nomme les polices dans lesquelles il compose le texte.

Trois propriétés, parce qu'elles répondent à des questions différentes. `TypeStyle.Family` est par
RÔLE, donc un thème peut composer les titres dans une police et le corps dans une autre.
`IAppTheme.TextFamily` est la police de tout texte dont le rôle n'en nomme aucune, et celle du document
sur le web. `IAppTheme.MonoFamily` est la police de CODE, et elle doit être à part : `Mono` est une propriété par
NŒUD, le nom d'une branche est en monospace et le mot à côté ne l'est pas, tous deux
`TypeRole.Caption`, donc un rôle ne peut jamais vous dire quel texte voulait l'autre police.

```csharp
public sealed class BrandTheme(IAppTheme inner) : IAppTheme
{
    public FontFamily? TextFamily => new("IBM Plex Sans");
    public FontFamily? MonoFamily => new("JetBrains Mono");
    public TypeStyle Type(TypeRole role) => role is TypeRole.Display or TypeRole.Heading
        ? inner.Type(role) with { Family = new("Newsreader") }
        : inner.Type(role);
    // …le reste délègue à inner
}
```

Un `Text` peut aussi en nommer une pour lui-même, et la spécificité l'emporte comme partout ailleurs
ici : un style qui NOMME une famille la garde, et un style sans nom prend la police du thème : celle
de code quand il est en monospace, celle de texte sinon. Le texte d'un champ la prend de la même façon.

```csharp
Text("git log", TypeRole.Caption, mono: true)                     // prend MonoFamily
Text("git log", TypeRole.Caption, styleOverride: style with { Family = new("Fira Code"), Mono = true })
```

### Une police qui n'est pas là est SIGNALÉE

Tout moteur de texte substitue une famille inconnue au lieu de refuser, CoreText, DirectWrite et
Android le font tous, donc une police de marque qui manque à la machine serait sinon une différence
silencieuse entre le design et l'app en marche. Photon la nomme sur la ligne que le résumé d'image
utilise déjà, sur les quatre shells :

```
[photon] screenshot: out.png — FACE NOT FOUND: IBM Plex Sans
```

Le web n'a pas besoin de signalement et n'en reçoit aucun : l'abaissement cite la famille nommée
devant la pile que la page aurait utilisée de toute façon, donc une famille indisponible retombe sur
la police propre du document et non sur la supposition du navigateur. Nommer VERS QUOI retomber est la
seule chose que CSS fait mieux ici.

**Une police que la machine n'a pas est livrée par l'app,** avec ses fichiers : voir
[Livrer une police](#livrer-une-police). Une famille nommée sans fichiers ne se résout que si elle est
installée.

### Avec quoi une famille peut s'écrire

Le nom d'une famille est le seul texte libre de la chaîne de styles, et il atterrit dans un élément
`<style>` et dans du JSON dans un élément `<script>`. Les guillemets ne sont pas une défense là,
ni une chaîne CSS ni une chaîne JSON ne neutralise `</style>` ou `</script>` pour l'analyseur HTML,
donc une famille est VÉRIFIÉE plutôt qu'échappée : lettres et chiffres Unicode, espace, et `-`, `_`,
`.`, `+`. Une famille CJK ou cyrillique passe ; tout ce qui signifie quelque chose pour CSS, JSON ou
HTML ne passe pas, et un nom rejeté est signalé comme une police que cette exécution a demandée et
n'a pas obtenue, plutôt que jeté en silence.

## Livrer une police

*Depuis **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="record FontFamily(" src="src/eQuantic.UI.Primitives" -->

Une police que la machine n'a pas est livrée par l'app. Mettez ses fichiers dans `Assets/`, en `.ttf`
ou `.otf` (le fichier OpenType que chaque cible lit), et nommez la famille dans le thème :

```csharp
public sealed class BrandTheme(IAppTheme inner) : IAppTheme
{
    public FontFamily? TextFamily => Fonts.AtkinsonHyperlegibleNext;
    // …le reste délègue à inner
}
```

Rien d'autre n'est déclaré. Le SDK embarque dans l'assembly de l'app chaque fichier de police sous
`Assets`, lit dans le fichier lui-même la famille, les graisses et l'italique de chacun, et écrit
`Fonts`, une classe avec un membre par famille. Une police variable couvre toutes les graisses de son
axe. Un fichier que le SDK ne sait pas lire arrête le build avec EQ4005 (une collection, une police
web, un fichier qui n'est pas une police), et deux fichiers qui revendiquent la même police d'une
famille l'arrêtent avec EQ4006.

Nommer la famille, c'est ce qui la livre, sur chaque cible :

- **Web :** le serveur sert chaque fichier à une URL adressée par son contenu, mise en cache comme
  immuable, et le déclare par une règle `@font-face` dans la feuille de style du thème. Les fichiers
  romains de la police de texte sont préchargés, et toute autre police se charge quand un texte
  l'utilise pour la première fois. Les familles de `Fonts` de l'app sont déclarées aussi, pour qu'une
  page puisse en nommer une à un point d'appel.
- **Photon :** chaque shell enregistre les fichiers auprès de son propre moteur de texte la première
  fois qu'un texte demande la famille (CoreText sur Apple, DirectWrite sur Windows, les typefaces de la
  plateforme sur Android), lus depuis l'assembly de l'app. Rien n'est ajouté au bundle de l'app. Le texte
  est composé dans le fichier de sa graisse et de son style, ou dans celui qu'un navigateur choisirait quand
  la famille n'a pas cette graisse. Sur Apple et sous Windows, un fichier variable est composé à la graisse demandée, sur son
  axe.

Une bibliothèque qui livre un thème déclare elle-même ses polices, avec les fichiers embarqués dans sa
propre assembly sous les noms de ressource qu'elle leur donne :

```csharp
public static FontFamily Roboto { get; } = new("Roboto",
    new FontFile("Acme.Theme", "Fonts/Roboto-Variable.ttf", 100, 900),
    new FontFile("Acme.Theme", "Fonts/Roboto-Italic-Variable.ttf", 100, 900, Italic: true));
```

Une famille qu'une page nomme à l'appel se charge d'où qu'elle vienne, faite à la main ou lue dans le
catalogue d'une bibliothèque : le serveur la déclare dans le head d'une page qu'il rend, et le runtime la
déclare la première fois qu'une page construite par le navigateur y écrit du texte. Le web sert une police
que le thème nomme, ou une qu'un build eQuantic a embarquée, un fichier de police sous les `Assets` de l'app
ou d'une bibliothèque qu'elle référence, de la même façon sur chaque instance de l'app : une famille sur une
police qu'une bibliothèque a embarquée autrement retombe sur la police de repli sur le web, et le journal du
serveur dit pourquoi. Une police hors de la feuille de style du thème est servie par son identité, la
bibliothèque et la ressource avec le hash de ses octets à côté, et chaque instance y répond en chargeant la
bibliothèque par son nom, comme Photon la lit : une bibliothèque que l'app ne nomme que sous forme de texte,
dans une app publiée en un seul fichier, est servie comme une autre. Une police qui échoue à charger dans le
navigateur retire sa famille entière, comme sur Photon.

### Une police variable sous Android

*Depuis **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="SetFontVariationSettings" src="src/eQuantic.UI.Native.Shell.Android" -->

Sous Android aussi, un fichier variable est composé à la graisse demandée, sur son axe : un titre SemiBold dans
une police variable livrée avec l'app y sort à 600, comme sur Apple, sous Windows et sur le web.

### Une police de Google Fonts

Une famille de Google Fonts se déclare en C#, n'importe où dans l'app, et se nomme dans le thème comme
une famille sous `Assets` :

```csharp
[assembly: GoogleFont("Inter", FontWeight.Regular, FontWeight.Bold, Italic = true)]
```

Le build récupère le fichier de chaque graisse, et de l'italique de chaque graisse quand `Italic` est
activé, avant que l'app compile. Il garde les fichiers sous `obj`, hors de l'arbre des sources, et les
embarque dans l'assembly de l'app, si bien que `Fonts.Inter` est dans le catalogue et que chaque cible
charge la famille depuis l'app. Aucune page ne demande rien à Google. Une famille, une graisse ou un
italique que Google n'a pas arrête le build avec EQ4008. La famille et les graisses s'écrivent en toutes
lettres dans l'attribut, parce que le build le lit avant que l'app compile (EQ4007).

Le premier build qui récupère un fichier l'épingle dans `fonts.lock.json`, à côté du projet, par son URL
et le hash de ses octets. Committez-le, comme `packages.lock.json` : chaque build ensuite compose le texte
dans les mêmes octets, et un rebuild ne récupère rien. Quand Google change un fichier épinglé, cesse de le
servir ou a remplacé une famille à laquelle on ajoute une coupe, le build s'arrête avec EQ4009 au lieu de
changer le texte de l'app. Pour prendre les fichiers actuels de Google, retirez la famille de
`fonts.lock.json`, relancez le build et committez les nouvelles épingles.

`FontWeight` nomme les neuf graisses, de `Thin` (100) à `Black` (900), et `GoogleFont` accepte chacune d'elles.
