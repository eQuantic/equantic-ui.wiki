# L'architecture des styles d'eQuantic.UI

> 🌐 Cette page en : [English](Styling) · [Português](Styling-pt-BR) · [Español](Styling-es) · **Français** · [Deutsch](Styling-de)

## Philosophie centrale

**eQuantic.UI** offre une expérience de développement (DX) **inspirée de Flutter** tout en exploitant
toute la puissance de chaque cible de rendu. L'architecture des styles repose sur trois piliers :

1.  **Abstraction** : les composants écrivent _quoi_ styler, sous forme de valeurs C# typées, jamais
    de chaînes CSS.
2.  **Une sémantique, deux cibles** : le même vocabulaire de styles conduit des valeurs dp en natif
    (Photon) et du CSS sur le web.
3.  **Performance** : génération et déduplication de classes au build, sans surcoût d'un runtime
    CSS-in-JS.

---

## 1. Styler des composants : du C# typé, aucun plan CSS

Le style des composants s'écrit entièrement en C# typé (`BoxStyle`, `StyleDiff`, tokens de design) et
est abaissé par le **moteur de styles atomique** : chaque déclaration ordinaire devient UNE classe
atomique dédupliquée, identique octet pour octet entre le SSR (C#) et l'hydratation (TS) ; les
couleurs du thème référencent des custom properties `var(--eq-color-*)`. Les états de survol et de
focus, l'adaptativité par classe de taille de fenêtre, le positionnement collant et les transforms
font tous partie du vocabulaire, sans le moindre JavaScript.

### Une classe dessine une déclaration

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="uint HashState(" src="src/eQuantic.UI.Web" -->

Une classe atomique est nommée par un hash de sa déclaration, et un hash est court : deux déclarations peuvent se
voir proposer le même nom. La page retient à quelle déclaration chaque nom a été donné, et un nom pris n'est
jamais partagé : la seconde déclaration en prend un autre. Ce qu'une app dessine à partir de ses données,
l'adresse d'un avatar ou une largeur calculée, n'est donc jamais dessiné par la règle d'un autre élément, et ne
change jamais l'apparence d'un autre. L'id d'un dégradé dans un dessin vectoriel suit la même règle.

Le navigateur lit les noms que le serveur a donnés dans les styles de la page avant de nommer quoi que ce soit :
la page s'hydrate avec les classes avec lesquelles elle a été servie. Rien ne change dans ce qu'une app écrit.

### Le survol est dérivé, et il est réservé au pointeur

*Depuis **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol="MidpointWith" src="src/eQuantic.UI.Primitives" -->

La palette de variantes reste à cinq sous-tokens ; le survol se résout par DÉRIVATION :
`VariantColors.Hover` est le milieu par canal de `Base` → `Pressed` (`ColorToken.MidpointWith`, la
même couleur sur laquelle tombe `color-mix(in srgb, Base 50%, Pressed)`), et les variantes discrètes
survolent sur `SurfaceSubtle`. Les composants l'écrivent comme un diff `BoxStyle.Hover` ordinaire,
les deux réalisateurs savaient donc déjà le peindre : le web comme une règle atomique `:hover`,
Photon via la pipeline de pointeur.

Deux règles voyagent dans l'émission elle-même. Chaque règle atomique `:hover` est enveloppée dans
`@media (hover: hover)`, si bien que le survol émulé et collant d'un navigateur tactile ne trouve
aucune règle, et la porte enveloppe la règle, jamais le hash, donc le SSR et l'hydratation comparent
toujours des chaînes de classes identiques. Et sur Photon, le survol est suivi par la POSITION du nœud
comme une CHAÎNE de tout ce qui se trouve sous le pointeur, parce que le `:hover` de CSS correspond à
chaque ancêtre : survoler le déclencheur d'une infobulle survole aussi l'infobulle, et une
reconstruction de composant, qui remplace chaque instance de nœud, garde le survol qu'elle a
repeint.

### Une couleur qu'un composant dérive tourne dans le navigateur

*Depuis **0.2.0-preview.60***  <!-- eq:since 0.2.0-preview.60 symbol="TwinIsDataAttribute" src="src/eQuantic.UI.Primitives" -->

Le navigateur garde une `Color` comme donnée brute, `{ r, g, b, a }`, parce que les styles du
runtime, le design system généré et un payload d'hydratation en fabriquent tous une sans
constructeur. Le code côté navigateur d'un composant l'écrit toujours comme du C# :
`Brand.WithOpacity(0.8f)`, `a.MidpointWith(b)`, `new Color(…)`, `default(Color)`, `$"{color}"`, et un
groupe de méthodes tel que `Func<float, Color> fade = Brand.WithOpacity`. eqc abaisse chacun vers la
`Color` du runtime, et le texte est le texte de record qu'écrit .NET,
`Color { R = 248, G = 113, B = 113, A = 204 }`. Un trou d'interpolation aligné, un avec un format et `string.Format` écrivent le même texte, aligné, et un `Curve` aussi (*Depuis 0.2.0-preview.64*).

Un type propre à l'application nommé `Color` est construit comme celui de l'application, pas comme
celui du vocabulaire.

### Une courbe qu'un composant fabrique tourne dans le navigateur

*Depuis **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="[TwinIsData(" src="src/eQuantic.UI.Primitives/Theme/Tokens.cs" -->

Une `Curve` est aussi une donnée brute dans le navigateur, `{ x1, y1, x2, y2 }`, partout où le
navigateur en rencontre une : un preset, la courbe d'un rôle de mouvement, l'easing d'une transition,
une courbe qu'un composant fabrique, une courbe dans l'état d'une page. Le code côté navigateur d'un
composant lit donc et fabrique une courbe comme le fait le C# : `Curve.Standard.X1`,
`Motion.Press.Curve`, `new Curve(0.2f, 0.9f, 0.3f, 1.25f)` comme `Easing` d'un `TransitionSpec`,
`==`, `with`, une déconstruction, et `$"{curve}"`, qui imprime
`Curve { X1 = 0.2, Y1 = 0, X2 = 0, Y2 = 1 }` comme le fait .NET.

```csharp
var easing = new Curve(0.2f, 0.9f, 0.3f, 1.25f);
var style = new BoxStyle
{
    Transition = new TransitionSpec(StyleChannels.Colors, 150) { Easing = easing },
};
```

L'évaluateur reste sur le serveur et dans les shells natifs. Une transition web est une fonction de
temporisation CSS, donc le navigateur évalue la courbe lui-même, et un composant qui appelle
`curve.Ease(t)` ou `CurveEvaluator.Ease(curve, t)` fait échouer le build avec `EQ2010`. Remettez la
courbe à un `TransitionSpec`, ou appelez l'évaluateur depuis du code serveur.

### Un état change n'importe quel membre du style

*Depuis **0.2.0-preview.60***  <!-- eq:since 0.2.0-preview.60 symbol="sealed record StyleDiff" src="src/eQuantic.UI.Primitives" -->

Un `StyleDiff` est l'aspect d'une boîte pendant qu'un état est actif : `BoxStyle.Hover` sous le
pointeur, et `BoxStyle.Focus` et `BoxStyle.Pressed` pendant que son contrôle est focalisé ou pressé
(plus bas). Chaque membre qu'il fixe s'applique, sur le web et sur Photon, et chaque membre qu'il
laisse non fixé garde la valeur de la base.

```csharp
Box(new BoxStyle
{
    Background = theme.Surface,
    Elevation = 1,
    Shadows = [new ShadowSpec(0, 12, 30, -12, glow)],
    Transition = new TransitionSpec(StyleChannels.Transform | StyleChannels.Shadow),
    Hover = new StyleDiff
    {
        Transform = Transform2D.Translate(0, -2),
        Elevation = 3,
        Shadows = [new ShadowSpec(0, 16, 36, -12, glow)],
    },
}, content)
```

Cette carte se soulève de 2dp et approfondit sa lueur sous le pointeur, et glisse dans les deux sens.
Ce que fait chaque membre pendant que l'état est actif :

- `Background`, `Border`, `Opacity` et `BackdropBlur` remplacent ceux de la base.
- `Transform` remplace le `Transform` de la base, comme une règle CSS remplace `transform` : une carte
  tournée au repos et soulevée au survol énonce les deux dans son survol,
  `Transform2D.Rotate(2).WithTranslate(0, -2)`, et `Transform2D.Scale(1)` défait celui du repos.
- `Elevation` et `Shadows` changent leur part d'UNE liste d'ombres, et le reste de la liste demeure : les `Shadows`
  de l'état remplacent celles de la boîte, et les ombres de l'élévation demeurent
  ([Les ombres d'une boîte](#les-ombres-dune-boîte)). Un état qui ne laisse rien à dessiner écrit une liste qui ne
  dessine rien.
- Un `Background` est tout le remplissage de la boîte : voir [Un état qui fixe un remplissage](#un-état-qui-fixe-un-remplissage).

Une ombre sans décalage, flou ni étalement ne dessine rien, elle est donc laissée hors de la liste sur
les deux cibles. Sous une `Transition`, les deux cibles font glisser l'opacité, le transform, les
couleurs et chaque ombre, les personnalisées comprises, et une ombre qu'un état ajoute ou retire
apparaît ou disparaît en fondu (Photon depuis la 0.2.0-preview.61). Une boîte soulevée emporte aussi
sa zone de clic, sur le web comme le fait tout transform CSS et sur Photon de même, donc un pointeur
posé sur le bord dont la boîte s'éloigne peut la soulever et la laisser retomber. Gardez un
soulèvement petit, ou mettez le survol sur une boîte qui ne bouge pas.

`StyleDiff` est une classe : le membre d'un état se lit `Hover!.Background`, et une boîte qui ne
déclare aucun état porte un null à sa place.

#### Un état change aussi les coins et la taille

*Depuis **0.3.0-preview.4***  <!-- eq:since 0.3.0-preview.4 symbol="public CornerRadii? CornerRadius { get; init; }" src="src/eQuantic.UI.Primitives/Nodes/StyleDiff.cs" -->

`CornerRadius`, `Width` et `Height` sont aussi des membres d'un `StyleDiff`. Ce que fait chacun, et comment il glisse, est
dans [Un état change la forme et la taille d'une boîte](FieldsAndStyles-fr#un-état-change-la-forme-et-la-taille-dune-boîte).

### La pression et le focus d'un contrôle

*Depuis **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="public StyleDiff? Pressed" src="src/eQuantic.UI.Primitives" -->

Un survol, une pression et un focus clavier arrivent à un CONTRÔLE, le `Pressable`, donc `Hover`,
`Pressed` et `Focus` s'appliquent à chaque boîte dans le contrôle, jusqu'à un contrôle imbriqué en lui,
pendant qu'il est survolé, pressé ou focalisé : la surface, et tout ce qu'elle contient qui dit à quoi
elle ressemble alors, comme une flèche qui se décale pendant que le bouton est survolé, le pointeur sur
son libellé. Une boîte hors de tout contrôle fait son propre survol.

```csharp
Pressable(Box(new BoxStyle
{
    Background = theme.Surface,
    Elevation = 2,
    Transition = new TransitionSpec(StyleChannels.Transform, Motion.BaseMs),
    Pressed = new StyleDiff { Transform = Transform2D.Scale(0.985f) },
    Focus = new StyleDiff { Background = theme.SurfaceSubtle },
}, label), onPressed: save)
```

Ce contrôle s'enfonce à 98,5% et revient, et prend un remplissage plus discret au focus du clavier, sur les deux
cibles. Les règles :

- Quand les états se rencontrent, une pression bat un focus et un focus bat un survol, membre par
  membre, dans l'ordre que donne le contrat d'interaction du design system. Un remplissage pressé
  est le `Background` du diff `Pressed` de la boîte qu'il remplit, il suit donc le même ordre que le
  reste du diff.
- L'anneau de focus est dessiné à côté des ombres de la boîte : un contrôle surélevé ou avec une lueur
  garde son élévation et sa lueur pendant qu'il a le focus.
- Une pression ou un focus `Simulated` dessine ce qu'un vrai dessine, l'anneau compris.
- La pression et le focus d'un contrôle s'arrêtent à un contrôle imbriqué en lui : presser une ligne
  laisse le bouton qu'elle contient tel qu'il est, presser le bouton laisse la ligne telle qu'elle
  est, et une image `Simulated` de la ligne ne montre que la ligne.
- Dans un contrôle, le survol est celui du contrôle. Une boîte dans un contrôle désactivé fait
  toujours son propre survol.
- Un contrôle dont les boîtes ne déclarent aucun remplissage pressé garde son propre remplissage
  pendant qu'il est pressé.
- Une transition que la surface déclare est la sienne : le fondu du remplissage pressé est une valeur
  par défaut qu'une `Transition` sur la boîte surcharge, donc une pression qui met à l'échelle glisse.
- Un contrôle désactivé ne montre ni pression ni focus, sur les deux cibles : ni quand il a été
  désactivé pendant qu'on le maintenait, ni dans une image `Simulated`, ni quand un contrôle activé
  autour de lui est pressé.

Là où les cibles diffèrent : Photon n'a pas de touche maintenue, une touche active son contrôle à la
descente, donc un diff `Pressed` ne s'affiche pour une touche maintenue que sur le web.

`Focus` suit le focus de son contrôle, pas le `:focus-visible` propre à la boîte, qu'une boîte n'a
jamais.

#### Un contrôle désactivé, et un contrôle de plusieurs nœuds

*Depuis **0.3.0-preview.4***  <!-- eq:since 0.3.0-preview.4 symbol="public bool Disabled { get; init; }" src="src/eQuantic.UI.Primitives/Nodes/Control.cs" -->

Une boîte à l'intérieur d'un contrôle désactivé ne montre pas non plus de survol. Un contrôle de plusieurs nœuds, le
libellé et la boîte d'un champ par exemple, dit qu'il n'en fait qu'un avec `Control`
([Un contrôle fait de plusieurs nœuds](Interaction-fr#un-contrôle-fait-de-plusieurs-nœuds)).

### Une couleur dont hérite le texte à l'intérieur

*Depuis **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="public ColorToken? Foreground" src="src/eQuantic.UI.Primitives" -->

`BoxStyle.Foreground` est la couleur que prennent le texte, les icônes, les vecteurs et les spinners dans une boîte
quand ils n'en nomment aucune, le `DefaultTextStyle` et l'`IconTheme` de Flutter. Le diff d'un état peut
la changer, donc un libellé et sa flèche s'éclaircissent ensemble :

```csharp
Pressable(Box(new BoxStyle
{
    Background = theme.Surface,
    Foreground = theme.TextSecondary,
    Hover = new StyleDiff { Foreground = theme.TextPrimary },
}, Row(gap: Space.S2, children: [
    Text("Read the docs", TypeRole.Label),
    Icon(Icons.ChevronRight, 16),
])), onPressed: open)
```

La boîte la plus proche au-dessus qui en déclare une décide, et sans aucune le texte est le
`TextPrimary` du thème. Une `Color` que le texte ou l'icône nomme lui appartient et reste. Sur le web
un texte sans couleur n'en écrit aucune et en hérite, comme une icône.

`Transform2D.FractionalTranslate(x, y)` déplace une boîte de fractions de sa propre taille, le
`FractionalTranslation` de Flutter : `-1.3` vaut 130 % de sa largeur vers la gauche, quelle que soit
cette largeur, donc une bande peut commencer hors du bouton qu'elle traverse au survol. Elle s'ajoute à la
translation en unités.

### L'aspect dont hérite le contenu

*Depuis **0.2.0-preview.73***  <!-- eq:since 0.2.0-preview.73 symbol="public ContentStyle? Content" src="src/eQuantic.UI.Primitives" -->

`BoxStyle.Content` est un `ContentStyle` (`Role`, `Type`, `MaxLines`, `Align`, `IconSize`) : ce que prennent un `Text` et
une `Icon` dans une boîte quand ils n'en nomment aucun, à côté de `Foreground`, le `DefaultTextStyle` et l'`IconTheme`
de Flutter. Deux `ContentStyle` se fusionnent membre par membre (`ContentStyle.Merge(under, over)`), donc une boîte
qui ne déclare que `MaxLines` garde le `Role` de la boîte autour.

```csharp
Box(new BoxStyle
{
    Content = new ContentStyle { Role = TypeRole.Label, MaxLines = 1, IconSize = 16 },
}, Row(gap: Space.S2, children: [
    "Read the docs",                       // a string is a node: a Text naming nothing
    Icon(Icons.ChevronRight),
]))
```

La boîte la plus proche qui déclare un membre décide, et sans aucune le texte est `BodyL`, sans limite de lignes,
aligné au début, et l'icône fait 24 dp. Un texte qui nomme son propre
`Role` garde entier le type de ce rôle. C'est pourquoi `Text.Role`, `Text.MaxLines`, `Text.Align` et `Icon.Size`
sont optionnels.

Un `string` se convertit implicitement en nœud, un `Text` sans rien nommer, donc `Column(children: ["Title"])`
fonctionne et un composant qui prend son contenu comme nœud lit toujours `Button("Save")`, avec l'aspect de la boîte où il se trouve.

### Un en-tête sous lequel le contenu défile

*Depuis **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="ScrolledThreshold" src="src/eQuantic.UI.Primitives" -->

```csharp
new Pinned(header)
{
    Float = true,
    ScrolledStyle = new StyleDiff
    {
        Background = theme.Surface,
        Elevation = 2,                  // le scrolledUnderElevation de Flutter
        BackdropBlur = 24,
    },
    Transition = new TransitionSpec(StyleChannels.Colors | StyleChannels.Shadow),
}
```

Chaque membre de `ScrolledStyle` s'applique, sur le web et sur Photon, pendant que la surface à
laquelle l'en-tête s'épingle a défilé au-delà de `Pinned.ScrolledThreshold` (8dp). Un en-tête ne dessine rien de lui-même : le diff déclare donc tout ce qu'il montre. Sous la `Transition` de
l'en-tête, il entre et sort en glissant sur les deux cibles.

La surface est celle à laquelle `position: sticky` s'épingle : le `ScrollView` le plus proche autour
de l'en-tête, ou la page quand il n'est dans aucun. Un en-tête dans un panneau qui défile suit le
panneau, pas la fenêtre. Sur Photon la page elle-même ne défile jamais, donc un en-tête hors de tout
`ScrollView` n'y est jamais défilé.

#### Le filet sous un en-tête défilé

*Depuis **0.3.0-preview.4***  <!-- eq:since 0.3.0-preview.4 symbol="public static Border Only(BorderSides sides" src="src/eQuantic.UI.Primitives/Nodes/Border.cs" -->

Le filet d'un en-tête est un `Border` sur son côté bas, le bord sous lequel le contenu défile, déclaré dans le
`ScrolledStyle` :

```csharp
ScrolledStyle = new StyleDiff
{
    Background = theme.Surface,
    Border = Border.Only(BorderSides.Bottom, 1, theme.Border),
}
```

### Ce qui est à l'intérieur d'un en-tête qui défile

*Depuis **0.2.0-preview.70***  <!-- eq:since 0.2.0-preview.70 symbol="StyleDiff? Scrolled { get; init; }" src="src/eQuantic.UI.Primitives" -->

`BoxStyle.Scrolled` est l'apparence d'une boîte à l'intérieur d'un en-tête `Pinned` tant que cet en-tête
a défilé, dès que son propre `ScrolledStyle` s'appliquerait. Un en-tête change ainsi ce qu'il montre à
mesure que la page défile, en glissant, sans rien reconstruire. Un en-tête de site avec un grand badge
en haut de la page, qui laisse la place à une petite marque avec le nom de la marque une fois la page
défilée :

```csharp
var glide = new TransitionSpec(StyleChannels.Opacity | StyleChannels.Transform, Motion.BaseMs);

Pinned(Link("/", Stack(Alignment.CenterStart, children: [
    Box(new BoxStyle
    {
        Transition = glide,
        Scrolled = new StyleDiff { Opacity = 0, Transform = Transform2D.Scale(0.6f) },
    }, badge),
    Box(new BoxStyle
    {
        Opacity = 0,
        Transition = glide,
        Scrolled = new StyleDiff { Opacity = 1 },
    }, markAndName),
]), label: "Home"))
```

Les deux calques sont dessinés, l'un sur l'autre, et chacun dit son apparence une fois défilé ; la
`Transition` de la boîte elle-même fait glisser l'échange dans les deux sens, sur le web et sur Photon.
Les règles :

- C'est l'en-tête le PLUS PROCHE autour de la boîte qui décide. Une liste avec son propre en-tête de
  groupe épinglé, dans un rail épinglé, suit la liste et non la page. Sur le web cela vaut pour un
  en-tête imbriqué dans un autre ; un troisième niveau qui alterne encore dépasse ce qu'une règle CSS
  peut dire, et Photon suit l'en-tête le plus proche à toute profondeur.
- Une boîte hors de tout en-tête ne montre jamais son diff `Scrolled`. Un en-tête qui ne stylise rien
  de lui-même est suivi tout de même.
- Les états d'un contrôle passent par-dessus : le style de la boîte, puis `Scrolled`, puis `Collapsed`
  (la section suivante), puis `Hover`, `Focus` et `Pressed`, membre par membre. Un lien dans un en-tête qui s'assombrit une fois défilé
  s'éclaire toujours sous le pointeur.
- Un calque effacé à `Opacity = 0` est toujours là pour être pressé, et toujours lu : mettez les deux
  calques dans le même lien, comme ci-dessus, pour que l'un ou l'autre mène au même endroit sous un
  seul nom.

### Une boîte qui suit la réduction de son en-tête

*Depuis **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="StyleDiff? Collapsed" src="src/eQuantic.UI.Primitives" -->

`BoxStyle.Collapsed` est l'apparence d'une boîte quand l'en-tête qui l'entoure s'est réduit, et la boîte s'y fond
en proportion de ce que l'en-tête s'est réduit. Un en-tête se réduit quand son `Pinned.CollapseExtent` est
au-dessus de zéro : il défile hors de la vue de ce nombre de points puis s'épingle, et sa fraction va de 0 au
repos à 1 une fois épinglé. Un `SliverPersistentHeader` et un `SliverAppBar` écrivent ce `Pinned` pour vous
([Listes et données](ListsAndData-fr#sliverpersistentheader-slivermainaxisgroup-et-sliverappbar--des-en-têtes-qui-sépinglent-et-se-réduisent)), et un en-tête à soi s'écrit ainsi, un en-tête de 200 de haut qui épingle ses 56 derniers
points :

```csharp
Pinned(
    Box(new BoxStyle
    {
        Height = SizeValue.Fixed(200),
        Background = theme.Surface,
        Collapsed = new StyleDiff { Elevation = 2 },                    // gains its shadow as it collapses
    }, Box(new BoxStyle
    {
        Collapsed = new StyleDiff { Opacity = 0, Transform = Transform2D.Translate(0, 108) },   // the cover fades and drops
    }, cover)),
    offset: 0,
    collapseExtent: 144)
```

Le fondu suit le défilement image par image sur le web et sur Photon, sans rien reconstruire. Les règles :

- **L'ordre** est le style de la boîte elle-même, puis `Scrolled`, puis `Collapsed`, puis `Hover`, `Focus` et
  `Pressed`, membre par membre. Une barre qui gagne une ombre en se réduisant s'éclaire toujours sous le pointeur.
- **Il part de la valeur propre de la boîte** pour chaque membre qu'il nomme, pas de la valeur défilée. Un membre
  que `Scrolled` et `Collapsed` nomment prend le fondu de la réduction.
- **Il refuse un `Background` qui n'est pas une couleur unie, et une bordure d'une autre forme que celle de la
  boîte**, là où le `BoxStyle` est écrit, avec une `ArgumentException` qui nomme le membre : un dégradé, un motif ou
  des couches ne se fondent pas entre deux apparences, et la largeur d'une bordure déplace la disposition là où une
  réduction ne déplace que la peinture.
- **L'en-tête qui se réduit LE PLUS PROCHE décide.** Un en-tête qui ne réduit rien laisse passer celui qui
  l'entoure, donc la toolbar épinglée dans une barre qui se réduit suit toujours la barre. (`Scrolled` suit
  l'en-tête le plus proche, quoi qu'il réduise.) Une boîte dans aucun en-tête qui se réduit ne montre jamais son
  diff `Collapsed`.
- **Un membre que `Collapsed` nomme ne glisse pas.** La `Transition` de la boîte le laisse de côté, sinon la
  valeur de chaque image traînerait derrière le défilement ; un survol sur ce même membre saute pour la même raison.
- **Une couche estompée à `Opacity = 0` est toujours là pour être pressée, et toujours lue**, comme celles de `Scrolled`.
- Une page rendue sur le serveur montre l'apparence au repos, et le navigateur la corrige au défilement
  restauré avant la première peinture.

Flutter reconstruit un en-tête qui se réduit à partir de son `shrinkOffset` à chaque frame de défilement. Ici
l'apparence est déclarée et rien n'est reconstruit. Une courbe autre que linéaire, ou un autre enfant à un
rétrécissement, n'est pas offerte : deux couches aux opacités opposées font le second, comme l'exemple de
`Scrolled` ci-dessus.

### Ce qui est au-dessus

*Depuis **0.2.0-preview.23***  <!-- eq:since 0.2.0-preview.23 symbol="ChromeLayer" src="src/eQuantic.UI.Web" -->

Photon peint dans l'ORDRE DES ENFANTS : un voisin plus tardif est au-dessus, et il n'y a rien à dire.
CSS cesse de fonctionner ainsi dès que les boîtes acquièrent des contextes d'empilement, donc le
réalisateur web explicite ce que le natif donne gratuitement, dans les mots propres du design system,
jamais dans ceux de CSS.

**`Elevation` décide de ce qui est au-dessus, pas seulement de la profondeur de l'ombre.** Une
ombre et rien d'autre serait une demi-phrase : une surface surélevée que recouvre tout ce qui est
peint après elle n'est pas surélevée. Les niveaux 1 à 5 sont le plan du CONTENU, et
ce sont les seuls nombres qu'un auteur écrit.

**Le chrome est un plan, pas une carte surélevée.** Tout ce qui est épinglé (un en-tête `Pinned`,
flottant ou dans le flux) se place au-dessus de toute élévation de contenu, jamais à un cran à lui,
qui serait un nombre en concurrence avec d'autres nombres : donnez à l'élévation la plage 1 à 5 et
une carte simplement surélevée dépasserait l'en-tête dans l'empilement et défilerait tout droit
par-dessus.

C'est pourquoi `Pinned` n'a pas de `Layer` et n'en aura jamais. Un z-index est du vocabulaire CSS, et
on demande à un auteur qui doit en choisir un de savoir quels nombres tout le reste a choisis.
L'élévation dit *à quelle hauteur*, le réalisateur décide *comment cela s'écrit*, et le chrome n'est
pas sur la même échelle que le contenu.

Une exception à *une déclaration, une classe*, et ce n'en est pas une du tout une fois nommée : un
**préfixe de fournisseur n'est pas une déclaration à lui**, c'est la même écrite pour un autre
moteur. La paire partage une classe dont la règle les nomme toutes deux, la propriété standard en
dernier. Seul dans une règle, `-webkit-backdrop-filter` est jeté en entier par un moteur qui ne prend
que le nom standard (`insertRule` laisse une règle VIDE dans Chromium, mesuré), donc la classe serait
calculée, hachée, émise, posée sur l'élément, et ne ferait rien. *Depuis la 0.2.0-preview.21.*

**Une classe atomique est le sélecteur le plus faible qui existe.** Une classe vaut une spécificité
(0,1,0), donc chaque règle de la feuille de styles générée qui nomme un élément (`.eq-spinner rect`
vaut (0,1,1)) dépasse la classe qu'un nœud porte. Cela rend la contrainte unidirectionnelle : la
feuille générée ne doit jamais déclarer une propriété qu'un nœud peut porter atomiquement, et un
**raccourci compte**, parce qu'il écrit chaque propriété longue qu'il omet.

Le spinner est le cas mesuré. Ses huit barres portent chacune leur propre `animation-delay` négatif,
et cette phase EST la rotation ; un fondu à côté d'elles écrit
`animation: eq-spinner-fade 800ms linear infinite` écrirait en silence `animation-delay: 0s` sur
les huit, et l'anneau rendu côté serveur pulserait sur place au lieu de tourner. Cette règle est donc
écrite en propriétés longues, et une garde affirme que rien sinon Reduce Motion ne déclare le retard
d'une barre. La même forme que le préfixe de fournisseur ci-dessus : la classe est calculée, hachée,
émise, posée sur l'élément, et autre chose gagne.

#### Un en-tête épinglé sous Photon

*Depuis **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="ReturnToDocument" src="src/eQuantic.UI.Native.Components" -->

Sous Photon, un en-tête épinglé est peint après les autres enfants de son parent, et un flottant après
eux : il est dessiné au-dessus des lignes qui défilent dessous et reçoit les appuis posés sur lui. Ses
contrôles gardent leur place pour la touche Tab, ses raccourcis la leur pour un accord, et ses régions
vivantes la leur pour qui écoute.

### La police du code

*Depuis **0.2.0-preview.7***  <!-- eq:since 0.2.0-preview.7 symbol="eq-font-mono" -->

Un passage à chasse fixe (un `Text` avec `Mono`, un run riche, un `CodeBlock`) se dessine dans la
`MonoFamily` du thème où il se trouve, et dans la pile à chasse fixe de la plateforme quand ce thème n'en
nomme aucune. Votre propre police de code se nomme sur le thème, en C#, et vous n'écrivez aucun CSS pour
cela :

```csharp
public FontFamily? MonoFamily => new("JetBrains Mono");   // sur votre IAppTheme
```

Une section enveloppée dans un thème à elle, `new Theme(value, child)`, fixe son code dans la
`MonoFamily` de ce thème ; [Composants write-once](WriteOnceComponents-fr) le montre. Une famille qui
livre des fichiers est déclarée par la page qui l'utilise.

Le **mesureur lit la même police**, et ce n'est pas un détail d'implémentation que vous pouvez ignorer
si vous livrez un éditeur de code : `CodeEditor` place son caret à partir d'une avance de colonne
mesurée, donc mesurer dans une police tout en dessinant dans une autre met le caret à côté du caractère
sur lequel il se trouve plutôt que dessous. Il mesure dans la police du thème le plus proche au-dessus
de l'éditeur.


Le moteur complet (lois, pseudo-états, classes de taille, la feuille de styles générée) est documenté
dans [DesignSystem](DesignSystem-fr). Le vocabulaire abstrait lui-même (`Box`, `Row`/`Column`,
`Grid`, `Stack`, …) est documenté dans [Composants write-once](WriteOnceComponents-fr).

### Theming = fournir un `IAppTheme`

Les thèmes sont du C# typé aussi (des couleurs en paires clair/sombre de `ColorToken`, des rôles
typographiques, une échelle de formes, l'élévation) sélectionnés en une ligne et pontés du SSR vers
le client :

```csharp
builder.Services.AddUI(options =>
{
    options.ScanAssembly(typeof(Program).Assembly)
           .UseTheme(PhotonTheme.Instance);          // ou MaterialTheme.FromSeed(color)
});
```

Deux implémentations sont livrées : **PhotonTheme** (celle par défaut) et **MaterialTheme** (du vrai
Material 3, couleur dynamique depuis une graine comprise). Changez le thème et chaque composant change
de marque, serveur et client, web et natif. Le basculement clair/sombre à l'exécution est un service
(`IThemeController`) ; voir [DesignSystem](DesignSystem-fr).

Un thème répond aussi avec quoi un **graphique** dessine ses données : `IAppTheme.Data` est une
`DataPalette` : huit couleurs de série dans un ordre fixe (identité), une rampe séquentielle d'une
seule teinte (magnitude), une paire divergente sur un milieu neutre (polarité), quatre paliers d'état
réservés (état) et un gris de mise en retrait. Elle a par défaut une palette de référence validée,
donc un thème qui n'a jamais pensé aux graphiques en sert tout de même une correctement ; un thème
avec des rampes de marque surcharge `Data` et soumet le résultat au même audit, `PaletteAudit`
(luminosité et chroma en OKLab, séparation pour la vision des couleurs, contraste), et c'est ce qui
rend une palette sûre à changer. Une neuvième série est refusée par son nom, jamais dotée d'une teinte
générée. Le plan derrière cela est `docs/CHARTS-PLAN.md` dans le dépôt.

#### Et quand NE PAS attraper un token

Un token S'INVERSE avec le mode, et c'est tout son intérêt, et c'est pourquoi presque tout devrait en
être un. L'exception est donc tout ce dont le sens ne s'inverse pas.

Le cas qui a trouvé ceci : un reflet spéculaire sur une bulle, peint avec `TextInverse` parce qu'en
mode clair c'est du blanc et qu'un reflet est blanc. En mode sombre le même token est bleu marine,
donc l'application dessinait une tache sombre exactement là où va un reflet. **La lumière est un blanc
explicite, jamais un token** : un reflet est de la lumière et non du premier plan, et la lumière ne
devient pas sombre quand l'interface le devient. Le même raisonnement couvre une ombre qui doit rester
sombre, et une couleur de marque qu'une entreprise ne restyle pas au coucher du soleil.

---

### Une bordure sur certains côtés

*Depuis **0.2.0-preview.13***  <!-- eq:since 0.2.0-preview.13 symbol="enum BorderSides" -->

Une bordure est à l'intérieur de la boîte, et l'enfant aussi : la boîte garde son enfant dans son
padding et sa bordure sur les côtés où la bordure est dessinée, et une boîte qui épouse son enfant
compte les deux dans sa taille, sur les deux cibles.

Aucun de ceux-ci n'est un `Divider`. Un `Divider` est un voisin **entre** deux choses ; ceux-ci
appartiennent à la boîte elle-même, et en dessiner un comme une `Row` enveloppant une `Box` d'un dp
est un mensonge de layout sur ce que le design voulait dire.

`Start` et `End` plutôt que `Left` et `Right`, comme `EdgeInsets` : ils se reflètent dans une lecture
de droite à gauche, et une barre d'accent qui reste à gauche quand le texte coule dans l'autre sens
est du mauvais côté de lui.

#### La bordure est une seule valeur

*Depuis **0.3.0-preview.4***  <!-- eq:since 0.3.0-preview.4 symbol="public static Border Only(BorderSides sides" src="src/eQuantic.UI.Primitives/Nodes/Border.cs" -->

`BoxStyle.Border` est un `Border` : quatre côtés, début, haut, fin et bas, chacun un `BorderSide(Width, Color, Line)` dont
la largeur est en dp. Un côté de largeur 0 n'est pas un côté.

```csharp
new BoxStyle { Border = new Border(1, theme.Border) }                                    // tous les côtés, pleine
new BoxStyle { Border = new Border(1, theme.BorderStrong, BorderLine.Dashed) }           // une zone de dépôt
new BoxStyle { Border = Border.Only(BorderSides.Top, 1, theme.Border) }                  // un filet au-dessus d'une section
new BoxStyle { Border = Border.Only(BorderSides.Start, 3, theme.Colors(Variant.Primary).Base) }   // une barre d'accent le long d'un encadré

var line = new BorderSide(1, theme.Border);
new BoxStyle { Border = new Border(line, line, line, new BorderSide(2, theme.BorderStrong)) }   // début, haut, fin, bas
```

- **Là où les côtés se rejoignent.** Chaque coin du bord intérieur est le rayon de la boîte moins les largeurs qui s'y
  rejoignent : un côté qui n'en rejoint aucun s'efface en contournant le coin, et deux couleurs se rejoignent sur la
  ligne qui va du coin de la boîte au coin intérieur. Le web et Photon dessinent la même forme.
- **La ligne** est `BorderLine.Solid`, `Dashed` ou `Dotted`. Sur le web les tirets et les points sont ceux du navigateur,
  et Photon dessine ceux de Chrome : sous 3 de large, des tirets de trois largeurs et des intervalles de deux ; à partir
  de 3, des tirets de deux largeurs et des intervalles d'une ; des points d'une largeur, carrés jusqu'à 3 et ronds
  au-delà, espacés d'une largeur. La largeur qui choisit la règle se compte en pixels de l'appareil.
- **`Align`** place la bordure à l'intérieur du bord de la boîte (`Inside`, par défaut), à cheval dessus (`Center`) ou à
  l'extérieur (`Outside`). **`Overlay = true`** la dessine par-dessus la boîte et son contenu. Les deux demandent quatre
  côtés identiques, et refusent le reste par une `ArgumentException` qui nomme le membre.
- **La place.** La boîte tient son contenu hors d'une bordure intérieure, hors de la moitié d'une bordure centrée, et ne
  réserve rien pour une bordure extérieure ou superposée.
- **Une largeur négative** est refusée par une `ArgumentOutOfRangeException` qui nomme `Width`.

**Le `Border` d'un état remplace toute la bordure et ne déplace jamais le contenu.** Il est dessiné depuis le bord de la
boîte, dans la place que garde la bordure au repos, et par-dessus le padding là où il est plus large. `WithColor` change
la couleur d'une bordure :

```csharp
var rest = new Border(1, theme.Border);

new BoxStyle
{
    Border = rest,
    Hover = new StyleDiff { Border = rest.WithColor(theme.BorderStrong) },
    Focus = new StyleDiff { Border = new Border(2, theme.FocusRing) },
}
```

Une apparence réduite ne fond que les couleurs de la bordure : largeurs, lignes, `Align` et `Overlay` sont ceux de la
boîte, et une autre forme est refusée. Un e-mail écrit la largeur, la ligne et la couleur de chaque côté, et n'écrit ni
`Align` ni `Overlay`.

## Les ombres d'une boîte

*Depuis **0.3.0-preview.4***  <!-- eq:since 0.3.0-preview.4 symbol="public bool Inner { get; init; }" src="src/eQuantic.UI.Primitives/Theme/ShadowSpec.cs" -->

`BoxStyle.Shadows` est une liste de `ShadowSpec`, la première au-dessus, chacune telle que son auteur l'énonce :
`ShadowSpec(OffsetX, OffsetY, Blur, Spread, Color)`, en dp, et `Inner` pour une ombre dans la boîte. Elle veut dire la
même chose sur le web et sur Photon.

```csharp
var ink = new ColorToken(Color.FromRgba(0, 0, 0, 40), Color.FromRgba(0, 0, 0, 120));
var shine = new ColorToken(Color.FromRgb(255, 255, 255), Color.FromRgb(255, 255, 255));

Box(new BoxStyle
{
    Background = theme.Surface,
    Elevation = 2,
    Shadows =
    [
        new ShadowSpec(0, 0, 0, 1, theme.BorderStrong),            // un anneau de 1dp, au-dessus
        new ShadowSpec(-6, 0, 16, 0, ink),                         // portée vers la gauche
        new ShadowSpec(0, 1, 0, 0, shine) { Inner = true },        // un reflet à l'intérieur du bord supérieur
    ],
}, content)
```

- **Les décalages** portent l'ombre vers la droite de l'écran et vers le bas. Ils sont physiques et ne se reflètent pas
  en lecture de droite à gauche : un composant placé de l'autre côté choisit l'autre ombre.
- **Le flou** est une gaussienne dont l'écart type vaut sa moitié, et zéro donne un bord net. Un flou négatif est refusé
  par une `ArgumentOutOfRangeException` qui nomme `Shadows`.
- **L'étalement** (spread) agrandit la forme d'une ombre extérieure et rétrécit celle d'une ombre intérieure, coins
  compris. Un coin droit reste droit, et un coin plus serré que l'étalement grandit moins.
- **Une ombre extérieure** n'est peinte qu'à l'extérieur de la boîte, sous son remplissage : elle ne transparaît donc pas
  à travers un remplissage translucide.
- **Une ombre intérieure** (`Inner = true`) n'est peinte qu'à l'intérieur de la bordure de la boîte (la padding box),
  par-dessus le remplissage et sous la bordure.
- Une ombre sans décalage, flou ni étalement ne dessine rien.

**Une seule liste.** Les `Shadows` de la boîte sont peintes par-dessus les ombres de son `Elevation`, et l'anneau de focus
par-dessus les deux. `IAppTheme.Elevation(niveau)` répond lui aussi par une liste, `IReadOnlyList<ShadowSpec>`, vide au
niveau 0 : `PhotonTheme` énonce une ombre par niveau et `MaterialTheme` deux, celles de Material.

**Un état** remplace les `Shadows` de la boîte par les siennes. Les ombres de l'élévation, celle de l'état ou celle de la
boîte, restent en dessous. Sous une `Transition`, le changement glisse couche par couche : les ombres extérieures entre
elles et les intérieures entre elles, et une ombre sans pendant apparaît de rien ou disparaît.

Un e-mail ne dessine aucune ombre.

## Le remplissage d'une boîte est un pinceau

*Depuis **0.3.0-preview.4***  <!-- eq:since 0.3.0-preview.4 symbol="abstract record Brush" src="src/eQuantic.UI.Primitives" -->

`BoxStyle.Background`, `StyleDiff.Background` et le `Background` d'un `Row` ou d'un `Column` prennent un `Brush` :
ce dont la boîte est remplie, une couleur, un dégradé, un motif répété, ou plusieurs de ceux-ci les uns sur les
autres. Un `ColorToken` se convertit en pinceau, donc `Background = theme.Surface` est un remplissage d'une couleur.
L'ensemble des sortes est fermé :

| Sorte | Comment elle s'écrit |
| --- | --- |
| `SolidBrush` | Un `ColorToken`, ou `Brush.Solid(color)` |
| `LinearGradient` | `Brush.Linear(line, stops…)` |
| `RadialGradient` | `Brush.Radial(stops…)`, ou `Brush.Radial(center, extent, stops…)` |
| `GridPattern`, `DrawingPattern`, `ImagePattern` | Leurs constructeurs |
| `LayeredBrush` | `Brush.Layered(brushes…)` |

Les tuiles de [Un motif en tuiles derrière une surface](#un-motif-en-tuiles-derrière-une-surface) sont des pinceaux : chacune est un `Background`, ou une couche d'un. Il en va de
même du champ carrelé de [Estomper un sous-arbre](#estomper-un-sous-arbre).

### Dégradés

Un dégradé prend autant d'arrêts que voulu. Une couleur se convertit en arrêt sans position, et
`new GradientStop(color, 0.2f)` en place un. Les positions sont résolues comme CSS les résout : le premier arrêt sans
position est à 0 et le dernier à 1, un arrêt sous un précédent remonte jusqu'à lui, une suite d'arrêts sans position
est répartie également, et deux arrêts à la même position font un saut net. Une position peut sortir de 0 à 1. Un
dégradé sans arrêt, ou avec une position qui n'est pas un nombre fini ou dépasse un million d'un côté, est refusé à
sa construction. Les couleurs se mêlent en sRGB, chacune pondérée par son alpha, comme en CSS, si bien qu'un fondu
vers le transparent garde sa teinte.

```csharp
var brand = theme.Colors(Variant.Primary).Base;
var soft = theme.Colors(Variant.Primary).Subtle;

new BoxStyle { Background = Brush.Linear(GradientDirection.ToRight, brand, soft) }
new BoxStyle { Background = Brush.Linear(GradientLine.Angle(30), brand, new GradientStop(soft, 0.2f), theme.Surface) }
new BoxStyle { Background = Brush.Linear(GradientLine.Between(new Point(0, 0), new Point(1, 1)), brand, soft) }
new BoxStyle { Background = Brush.Radial(brand, brand.WithOpacity(0)) }
new BoxStyle
{
    Background = Brush.Radial(new Point(0.5f, 0), RadialExtent.Dp(400, 300), brand, brand.WithOpacity(0)),
}
```

La ligne d'un dégradé linéaire prend l'une de trois formes : un `GradientDirection` (les quatre côtés et les
quatre coins, un coin étant le `to bottom right` de CSS et ses semblables), `GradientLine.Angle(degrees)`, dans le
sens horaire à partir de « vers le haut », ou `GradientLine.Between(start, end)`, deux points donnés en fractions de
la boîte. Le centre d'un dégradé radial est une fraction de la boîte, le milieu par défaut, et son `RadialExtent` est
l'une des étendues listées sous [Les étendues](#les-étendues) ou un cercle de l'une des quatre tailles nommées
(`ClosestSideCircle`, `FarthestSideCircle`, `ClosestCornerCircle`, `FarthestCornerCircle`). Par défaut c'est
l'ellipse jusqu'au coin le plus éloigné.

Un `Text` prend un dégradé linéaire ou radial pour ses glyphes, et ignore alors son `color` :

```csharp
Text("Aurora", gradient: Brush.Linear(GradientDirection.ToRight, brand, soft))
```

### Plusieurs couches dans un remplissage

`Brush.Layered` peint ses pinceaux dans l'ordre donné, le dernier au-dessus, comme un `Stack` ordonne ses
enfants. Un pinceau à couches donné comme couche est défait dans la liste, et aucune couche ou une couche `null` est
refusée.

```csharp
new BoxStyle
{
    Background = Brush.Layered(
        theme.Surface,                                                        // painted first
        new GridPattern(56, theme.Border),
        Brush.Radial(new Point(0.5f, 0), RadialExtent.Dp(400, 300), brand, brand.WithOpacity(0)),
        Brush.Linear(GradientDirection.ToBottom, soft.WithOpacity(0), soft)),  // on top
}
```

Tout pinceau a un `Area`, où il est posé (la ligne et le centre d'un dégradé, l'origine d'une tuile), et un
`ClipTo`, où il s'arrête, chacun valant `BoxArea.Border`, `Padding` ou `Content`. Une couleur et un dégradé sont posés
sur la boîte de la bordure, un motif sur la boîte du padding, et tout pinceau passe sous la bordure par défaut.
Définir `Area` ou `ClipTo` sur un pinceau à couches le définit sur chaque couche. `WithOpacity` met à l'échelle
l'alpha de chaque couleur d'un pinceau, et l'opacité propre d'une tuile vectorielle ; une tuile matricielle reste
telle quelle.

```csharp
new BoxStyle
{
    Border = new Border(4, theme.Border),
    Background = Brush.Solid(brand) with { ClipTo = BoxArea.Padding },   // stops inside the border
}
```

### Un état qui fixe un remplissage

Un `Background` dans `Hover`, `Focus`, `Pressed` ou `Scrolled` remplace le remplissage entier de la boîte tant que
l'état est actif, sur le web et sur Photon : une couleur sur un dégradé ne montre que la couleur. Une couche à
garder s'écrit de nouveau dans le pinceau de l'état.

```csharp
var grid = new GridPattern(56, theme.Border);

new BoxStyle
{
    Background = Brush.Layered(theme.Surface, grid),
    Hover = new StyleDiff
    {
        // The state's fill is the whole fill, so the grid is written again to stay under the sheen.
        Background = Brush.Layered(theme.Surface, grid,
            Brush.Linear(GradientDirection.ToBottom, brand.WithOpacity(0), brand.WithOpacity(0.2f))),
    },
}
```

### Comment un remplissage change

Avec un `Transition` sur `StyleChannels.Colors`, une couleur qui en devient une autre glisse. Tout autre
changement de remplissage s'applique d'un coup, sur les deux cibles. Sur le web, une boîte qui peut montrer un
remplissage autre qu'une seule couleur (un dégradé, un motif ou des couches), au repos ou dans un état, applique d'un
coup chaque changement de remplissage, d'une couleur à une autre comprise, là où Photon fait glisser celui-là. Un
rendu qui remplace un tel remplissage par une seule couleur fait encore la transition de la couleur sur le web.

### Une apparence repliée et un message

`Collapsed` accepte une couleur unie comme `Background`, posée et découpée sur la boîte de la bordure. Un dégradé,
un motif, des couches ou une autre zone sont refusés par une `ArgumentException` qui nomme `Background`, là où le
`BoxStyle` est écrit.

Un [e-mail](EmailRealizer-fr) dessine une couleur comme le `background-color` de la cellule. Un dégradé est écrit
deux fois : la moyenne de ses arrêts comme couleur, et par-dessus le dégradé comme `background-image`, qu'un client
qui ne le lit pas abandonne. Un remplissage à couches écrit sa couleur la plus basse et son dégradé le plus haut, et
un motif n'écrit rien. Les zones ne sont pas appliquées.

## Un motif en tuiles derrière une surface

*Depuis **0.2.0-preview.74***  <!-- eq:since 0.2.0-preview.74 symbol="record DrawingPattern" src="src/eQuantic.UI.Primitives" -->

Une boîte peint des couches de motifs répétés derrière son contenu. Chaque couche est un `Pattern`, qui est un
pinceau ([Le remplissage d'une boîte est un pinceau](#le-remplissage-dune-boîte-est-un-pinceau)) : c'est le
`Background` de la boîte, ou une de ses couches. Il y a trois sortes, et l'ensemble est fermé : `GridPattern` (la
grille de traits fins), `DrawingPattern` (une tuile vectorielle) et `ImagePattern` (une tuile raster).
Tout est en C# : le motif est un `Vectors.<Nom>` que le SDK a
écrit à partir de vos `Assets/*.svg` (voir [Icons](Icons-fr)) ou un chemin d'image que vous utilisez déjà avec
`Image`, et aucun CSS n'intervient.

Le bureau d'un back office porte le motif de la marque, une tuile vectorielle de 675 x 518 répétée sur 330 dp de
large, discrète derrière les feuilles :

```csharp
// Assets/pattern-tile.svg  ->  Vectors.PatternTile  (675 x 518)
new BoxStyle
{
    Background = Brush.Layered(
        cream,                                            // la couleur, peinte en premier
        new DrawingPattern(Vectors.PatternTile, 330) { Opacity = 0.09f }),
}
```

Seule la largeur est donnée, donc la hauteur suit les proportions du motif (environ 253 dp ici). Sans `tint`, les
formes que le motif laisse en `currentColor` prennent le `TextPrimary` du thème.

### Les membres

Toute sorte a ceux-ci :

| Membre | Type | Ce qu'il fait |
| --- | --- | --- |
| `Area` | `BoxArea` | Où le motif est placé : d'où se mesurent son origine, ses fractions et son ajustement. `Border` (toute la boîte), `Padding` (à l'intérieur de la bordure, par défaut) ou `Content` (à l'intérieur du padding aussi). |
| `ClipTo` | `BoxArea` | Où il est découpé, coins arrondis compris. `Border` par défaut, donc le motif passe sous la bordure. |
| `Attachment` | `TileAttachment` | `Box` (par défaut : il suit la boîte) ou `Window` (il reste immobile pendant que le contenu passe dessus). |

`DrawingPattern` et `ImagePattern` partagent aussi :

| Membre | Type | Ce qu'il fait |
| --- | --- | --- |
| `Width`, `Height` | `TileLength` | La taille de la tuile : un nombre de dp, `TileLength.Fraction(0.5f)` pour une part de la zone de placement (au-dessus de 0, au plus 1), ou omise. Le côté omis suit l'autre et les proportions du motif. Une tuile n'est jamais dimensionnée par ses propres pixels, donc une tuile sans longueur ni `Fit` est refusée. |
| `Fit` | `ImageFit?` | Le motif ajusté à la zone de placement (`Contain`, `Cover`, `Stretch`) au lieu d'une largeur et d'une hauteur. Refusé à côté d'une largeur ou d'une hauteur. |
| `HorizontalRepeat`, `VerticalRepeat` | `TileRepeat` | Un par axe. `Repeat` (par défaut) remplit la zone de découpe, `Once` pose une tuile à l'origine, `Spaced` place des tuiles entières en partageant entre elles la place restante, `Fitted` met la tuile à l'échelle pour qu'un nombre entier d'entre elles remplisse la zone. |
| `Anchor` | `Point` | Où se tient la première tuile, en fractions de la zone de placement de 0 à 1 sur chaque axe, la règle que suit `Image.FocalPoint`. Le coin supérieur gauche par défaut. |
| `Offset` | `Point` | Un décalage en dp, ajouté après que l'ancre a placé la tuile. |

`DrawingPattern` ajoute `tint` (un `ColorToken`) et `Opacity` (0 à 1, peinte comme UNE seule image, donc des formes
qui se chevauchent dans la tuile ne se mélangent pas deux fois). `ImagePattern` ajoute `DarkSource`.
`GridPattern(cell, color, lineWidth)` prend les trois membres du premier tableau, et ses traits partent de
l'origine de la zone de placement et continuent sur toute la zone de découpe. Sur les deux cibles, la grille est
placée dans la zone de padding et découpée aux coins arrondis.

### Plusieurs couches dans une boîte

Une tuile est une couche d'un remplissage, et `Brush.Layered` peint ses couches dans l'ordre donné, la dernière
au-dessus ([Plusieurs couches dans un remplissage](#plusieurs-couches-dans-un-remplissage)).

```csharp
new BoxStyle
{
    Background = Brush.Layered(
        cream,
        new ImagePattern("/textures/linen.png", 128),                       // dessous
        new DrawingPattern(Vectors.PatternTile, 330) { Opacity = 0.09f }),  // par-dessus le lin
}
```

### Une tuile d'image

Un `ImagePattern` prend la source qu'un `Image` prend, et la même paire sombre (`DarkSource`), donc une app nomme
son motif une seule fois. Sa taille est en dp comme celle de toute tuile, ce qui laisse la densité à votre charge :
fournissez une image d'au moins les dp de la tuile fois la plus grande échelle que l'app sert (une tuile de 128 dp
sur un écran 3x demande 384 pixels), sinon elle est dessinée floue.

```csharp
new ImagePattern("/textures/linen.png", 128) { DarkSource = "/textures/linen-dark.png" }
```

Un `ImagePattern` n'a pas d'opacité. Aucune cible ne sait estomper une couche raster, et l'image porte sa propre
transparence : pour une tuile plus discrète, exportez l'image avec l'alpha voulu.

### Attachée à la fenêtre

```csharp
new DrawingPattern(Vectors.PatternTile, 330) { Attachment = TileAttachment.Window }
```

Un motif `Window` est placé contre la fenêtre et reste découpé par sa boîte, donc la tuile reste en place pendant
que le contenu défile dessus. Photon l'épingle à la fenêtre sur chaque shell. Sur le web, Safari d'iOS et d'iPadOS
garde le comportement propre de WebKit : mesuré sur iOS 27.0, la tuile est ancrée au document, sa phase
commençant à l'origine du document, et elle bouge avec la page. Sous une transformation, une boîte qui en a une ou
qui se trouve sous une place le motif contre sa propre zone, comme le fait un `Attachment` `Box`, sur les deux cibles.

> **Barrière.** `centerSlice` (nine-slice) n'est pas offert, comme il ne l'est pas sur `Image`. Répéter une image
> entière et la découper en neuf régions sont deux modèles différents, et le second demande son propre dessin sur
> chaque cible. Il arrive avec le nine-slice d'`Image`, dans la même forme pour les deux.

## Estomper un sous-arbre

*Depuis **0.2.0-preview.75***  <!-- eq:since 0.2.0-preview.75 symbol="class OpacityMask" src="src/eQuantic.UI.Primitives" -->

`OpacityMask(gradient, child)` estompe ce qu'il enveloppe le long d'un dégradé d'opacités. L'enfant peut être n'importe
quoi : une boîte, une ligne de texte, une image, le contenu d'un défileur. Il est dessiné comme UN groupe et multiplié,
en chaque point, par l'opacité que le dégradé garde à cet endroit, si bien que des enfants qui se recouvrent ne se
mélangent jamais deux fois. C'est le `ShaderMask` de Flutter avec `BlendMode.dstIn`, comme un nœud autour de n'importe
quel enfant. Un flux s'estompe vers son bord inférieur :

```csharp
OpacityMask(new LinearOpacityGradient(180, [new(0.6f, 1), new(1, 0)]), feed)
```

Un masque radial estompe un champ de carreaux à partir d'un point. Le centre est une fraction de la boîte sur chaque axe,
la règle que suivent `Pattern.Anchor` et `Image.FocalPoint` :

```csharp
OpacityMask(
    new RadialOpacityGradient(new(0.7f, 0.35f), RadialExtent.Fraction(0.7f, 0.7f), [new(0.35f, 1), new(0.76f, 0)]),
    Box(new BoxStyle { Background = Brush.Layered(field, azulejo) }))
```

`LinearOpacityGradient(angle, stops)` prend l'angle en degrés dans le sens horaire depuis « vers le haut » : 0 va du bas
vers le haut, 90 de gauche à droite, 180 de haut en bas. Sa ligne passe par le centre de la boîte et a la longueur qui
fait toucher les coins par ses extrémités, comme CSS et tout outil de design la définissent. `RadialOpacityGradient(center,
extent, stops)` court vers l'extérieur le long d'une ellipse, et le décalage d'un arrêt est la fraction de son rayon : 0
est le centre, 1 le bord.

### Les arrêts

`OpacityStop(offset, opacity)` est une opacité de 0 (rien ne se voit) à 1 (tout se voit) à une fraction du rayon du
dégradé. Un masque en prend un ou plusieurs et les résout comme CSS résout les arrêts de couleur :

- un arrêt est une opacité pleine ;
- un arrêt dont le décalage est inférieur à celui d'un arrêt précédent remonte jusqu'à lui, donc les décalages ne
  diminuent jamais ;
- deux arrêts au même décalage forment une marche franche, et l'opacité du second vaut à partir de là ;
- un décalage hors de 0 à 1 reste où il a été écrit, et avant le premier arrêt comme après le dernier vaut l'opacité de
  l'arrêt voisin.

Un masque sans arrêt, avec une opacité hors de 0 à 1 ou avec un décalage qui n'est pas un nombre fini est refusé à la
construction.

### Les étendues

L'ellipse d'un masque radial est dimensionnée par un `RadialExtent` :

| Étendue | Les rayons de l'ellipse |
| --- | --- |
| `RadialExtent.Fraction(x, y)` | Des fractions de la largeur et de la hauteur de la boîte. Chacune est supérieure à 0. |
| `RadialExtent.Dp(x, y)` | Des dp sur chaque axe. Chacun est supérieur à 0. |
| `RadialExtent.ClosestSide` | Atteint le côté le plus proche du centre sur chaque axe. |
| `RadialExtent.FarthestSide` | Atteint le côté le plus éloigné du centre sur chaque axe. |
| `RadialExtent.ClosestCorner` | Atteint le coin le plus proche, dans les proportions de `ClosestSide`. |
| `RadialExtent.FarthestCorner` | Atteint le coin le plus éloigné, dans les proportions de `FarthestSide`. C'est la valeur par défaut, comme en CSS. |

Quand le centre est sur un côté qu'atteint `ClosestSide`, un rayon vaut 0 et l'ellipse dégénérée de CSS s'applique : hors
de la ligne du centre, l'opacité est celle du dernier arrêt.

### Ce qui ne change pas

Un masque est transparent à la mise en page : son parent le dimensionne, le borne et le réduit comme il le ferait de son
enfant. Il ne change aucun test de contact, donc un point que le masque cache reçoit toujours l'appui qu'il recevait.
Ce que l'enfant dessine hors des limites du masque lui-même est coupé.

### Comment chaque cible le dessine

Sur le web, le nœud est un élément enveloppe avec un `mask-image`, ses arrêts écrits comme CSS écrit un dégradé, depuis
le serveur comme depuis le navigateur. Sur Photon, l'enfant est dessiné dans une couche composée une seule fois, et les
arrêts sont lus exactement, texel par texel, si bien qu'une marche franche est aussi franche que le navigateur la
dessine.

> **Barrière.** Le masque estompe par l'opacité, jamais par la couleur : les autres modes de fusion de Flutter et un
> shader qui n'est pas un dégradé ne sont pas offerts. Le moteur d'e-mail dessine l'enfant sans masque, puisqu'un client
> de messagerie n'a pas de masque.

## Le flou de la boîte elle-même

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="record BlurredLayer" src="src/eQuantic.UI.Native.Engine" -->

`BoxStyle.Blur` floute ce que la boîte dessine elle-même : son ombre, son fond, sa bordure et ses enfants. L'autre est
`BackdropBlur`, qui floute ce qui est derrière. Le web et Photon dessinent les mêmes pixels : le halo d'un hero, un
disque à la couleur de la marque fondu dans l'arrière-plan, est le même dans un navigateur et dans une fenêtre native :

```csharp
Stack(children: [
    Positioned(Box(new BoxStyle
    {
        Width = 320, Height = 320, CornerRadius = new(160), Background = brand, Opacity = 0.2f, Blur = 64,
    }), top: -128, end: -128),
    content,
])
```

- **Le nombre est l'écart type d'une gaussienne en dp**, comme dans le `filter: blur()` de CSS et le sigma de
  `ImageFilter.blur` de Flutter. Ce qui est dessiné s'étend à environ trois fois cette distance.
- **Le halo dépasse les limites de la boîte** et ne participe pas à la mise en page. L'`Opacity` de la boîte l'estompe,
  et une surface autour avec `Clip = true` le découpe.
- **La transformation de la boîte le met à l'échelle**, avec tout ce que la boîte dessine.
- **Il glisse** avec une `Transition` qui nomme `StyleChannels.Filters`.

> **Limite.** Photon dessine un écart type jusqu'à 375 pixels de l'appareil, et un plus grand comme celui-là. Un
> `BackdropBlur` sur une boîte à l'intérieur d'une boîte floutée n'y dessine rien, comme dans une boîte avec `Opacity`.

## Une décoration au-delà de sa surface

Un `Positioned` à décalages négatifs, ou placé avec des fractions qui l'emmènent au-delà du stack, ne participe pas à la
mise en page du `Stack` et peint au-delà de ses bords. Placé comme PREMIER enfant du stack, il peint derrière tous les
enfants suivants et au-dessus du fond de la boîte où se trouve le stack, sur le web comme sur Photon. Une surface avec
`Clip = true` le découpe à son rectangle arrondi.

C'est ainsi qu'un champ de carreaux dépasse le coin d'une carte et s'estompe à l'intérieur : le champ est le premier
enfant du stack, le texte le second, et la carte découpe ce qui dépasse du bord.

```csharp
Box(new BoxStyle { Background = surface, CornerRadius = new(20), Clip = true },
    Stack(children: [
        Positioned(OpacityMask(fade, field), top: -60, end: -60),   // derrière le texte, au-delà du coin
        text,
    ]))
```

> **Différence connue (#1954).** Sans `Clip`, le web peint un débordement par-dessus les voisins du stack et lui laisse prendre
> leur pointeur, là où Photon peint dans l'ordre de l'arbre, de sorte que les voisins restent au-dessus. Découpez la
> surface, ou donnez au débordement sa propre place, jusqu'à ce que le web suive Photon.

## 2. L'échappatoire HTML

La couche web bas niveau (`eQuantic.UI.Web`) reflète le DOM à l'identique. Chaque `HtmlElement` expose
les attributs que le navigateur possède :

```csharp
public abstract class HtmlElement : IComponent {
    /// <summary>Raw CSS classes (space-separated).</summary>
    public string? ClassName { get; set; }

    /// <summary>Inline styles for dynamic values (e.g., coordinates, colors from DB).</summary>
    public HtmlStyle? Style { get; set; }
}
```

Une chaîne dans un `HtmlStyle` est écrite telle qu'elle est venue. La seule chose que le serveur change est
un `</` dans un élément style, qu'il écrit `\3c /`, pour qu'une valeur ne termine jamais l'élément où
elle est écrite. Le CSS le lit comme les deux mêmes caractères dans une chaîne ou un `url()`.

Ce contrat signifie que la couche web **n'impose aucun framework CSS**, elle rend des attributs HTML.
`DynamicElement` va plus loin et rend n'importe quelle balise avec n'importe quels attributs. Les
classes CSS ordinaires de n'importe quelle feuille de styles fonctionnent nativement :

```csharp
new DynamicElement("aside") { ClassName = "my-sidebar" }
```

### Ce qu'affiche un champ

Un `input` ou un `textarea` écrit par l'échappatoire affiche sa `Value` selon l'une de deux règles, et c'est
le handler qui décide :

- **Avec un handler d'`input`** (`OnInput`, ou `"input"` dans `CustomEvents`) et une `Value`, le champ
  affiche la `Value` que la page a écrite après chaque rendu, que cette valeur ait changé depuis le dernier
  rendu ou non : ce qui a été tapé et que la page n'a pas gardé est remplacé. Une page qui vide un champ dans
  le même rendu que la saisie qui l'a rempli le voit vide. Un `textarea` lit sa `Value` dans son texte. C'est
  la règle que suit un `TextEntry` avec `onChanged`.
- **Sans handler d'`input`**, le champ garde ce qui a été tapé. Une `Value` qui change d'un rendu à l'autre
  est écrite dans le champ, et une qui reste la même laisse ce qui a été tapé à sa place, puisque l'attribut
  du DOM n'est qu'une valeur par défaut.

Un champ avec un handler et sans `Value` garde lui aussi ce qui a été tapé : il n'y a aucune valeur de la
page à afficher.

---

## 3. Apporter du CSS externe

Le framework livre exactement **un** moteur de styles, la pipeline C# typée ci-dessus. Il n'y a aucun
framework CSS fourni et aucune couche d'adaptation : une page qui a besoin de balisage écrit à la main
utilise l'échappatoire (`HtmlElement`/`DynamicElement` + `ClassName`), et toute feuille de styles que
l'application apporte (son propre fichier CSS, un framework d'utilitaires qu'elle construit
elle-même) se référence comme sur n'importe quel projet web :

```csharp
builder.Services.AddUI(options =>
{
    options.ConfigureHtmlShell(shell => shell.AddStylesheet("/css/app.css"));
});
```

Le framework ne génère ni ne traite ce CSS ; c'est l'affaire du build de l'application.

## 4. Rôles des paquets

| Paquet                   | Objet                                                                          |
| :----------------------- | :----------------------------------------------------------------------------- |
| **eQuantic.UI.Primitives** | Styles typés, tokens de design, le vocabulaire abstrait : la source de vérité des styles. |
| **eQuantic.UI.Web**      | Le réalisateur web + le moteur de styles atomique (`StyleAtomizer`) + la feuille de styles générée, et l'échappatoire miroir du DOM : `HtmlElement`, `ClassName`, `HtmlStyle`, `DynamicElement`. |
