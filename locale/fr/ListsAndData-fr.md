# Listes et données

> 🌐 Cette page en : [English](ListsAndData) · [Português](ListsAndData-pt-BR) · [Español](ListsAndData-es) · **Français** · [Deutsch](ListsAndData-de)

Les composants qui contiennent beaucoup d'éléments : une liste qui recycle ses lignes, une vue
défilante de listes, un arbre, la feuille de calcul éditable, des listes qu'un pointeur met en
ordre, des blocs qui atterrissent là où on les dépose et un tableau dont une personne ordonne et
dimensionne les colonnes. Le catalogue des composants est dans [Composants](Components-fr).

## ListView : la liste à recyclage

Une liste qui ne CONSTRUIT que les rangées que vous pouvez voir : donnez-lui un compte, une étendue
fixe par élément et un constructeur par index, et elle matérialise la fenêtre visible plus une marge
d'overscan. Le reste de la liste, ce sont deux espaceurs, si bien que le layout (et la barre de
défilement) voient la vraie hauteur du contenu tandis que dix mille rangées coûtent ce que coûte un
écran. Write-once : le même C# tourne sur Photon et sur le web.

```csharp
ListView(count: 10_000, itemExtent: 44, itemBuilder: i => RowFor(i),
    width: SizeValue.Fill,
    height: SizeValue.Fill)   // la liste est une FENÊTRE, donnez-lui en une
```

La fenêtre converge au lieu de bloquer : la première frame construit contre une supposition de
viewport, la frame réalisée rapporte le vrai viewport et le vrai décalage par les canaux de sortie du
ScrollView (`OnScrolled` / `OnViewportChanged`, câblés sur les deux cibles), et la frame suivante
construit la fenêtre corrigée. Les pixels défilent sans reconstruction ; l'état ne change que quand
une rangée franchit la marge d'overscan. Portée (v1) : listes verticales à `ItemExtent` fixe ; les
étendues variables ne sont pas incluses.

Des règles de layout qui font marcher les fenêtres partout (invariants du SDK, pas des corvées
d'application) :

- Le cadre `#app` du shell de l'application a une hauteur EXACTE de viewport (`height: 100dvh`,
  grid, enfants à `min-height: 0`) : une page APP (racine à `Height = Fill`) se résout à exactement
  un viewport et défile en interne ; une page DOCUMENT (racine à hauteur automatique) déborde du cadre
  et le body défile comme un document le fait toujours.
- Un `ScrollView` sans `Height` explicite vaut `height: 100%` par défaut sur le web, parce qu'une vue
  de défilement EST la fenêtre que son parent lui donne, jamais son contenu (parité native : le
  réalisateur lui remet des bornes de layout et rogne toujours). Sur Photon, une vue de défilement qui
  épouse un axe que son parent étire prend la taille étirée, comme ce `height: 100%` la prend.
- Un `ScrollView` avec `FillViewport` étire son contenu jusqu'à son viewport sur les deux axes, et le
  contenu ne défile que là où il est plus long ; une taille que le contenu déclare, fixe ou celle de la
  fenêtre, tient. C'est décidé dans le layout qui dimensionne le viewport, jamais rapporté en retour : le web fait du
  défileur une ligne flex sur son axe et de son enfant un élément qui grandit, sur sa boîte de contenu,
  si bien qu'une barre de défilement qui prend de la place ne compte jamais comme espace libre, et
  Photon mesure l'enfant à nouveau à la taille du viewport. Flutter écrit la même chose avec un
  `LayoutBuilder` et un `ConstrainedBox(minHeight:)`. Un `CodeEditor` borné s'en sert sur ses deux vues
  de défilement. *Depuis 0.2.0-preview.66*.
- Un `ScrollView` dont le contenu ne contient rien qui prenne le clavier, une page de texte, est lui-même un
  arrêt de Tab, pour qu'une personne sans pointeur puisse le faire défiler : les flèches de son axe avancent
  d'une ligne, Page Up, Page Down et la barre d'espace d'une page (Shift revient en arrière), et Home et End
  vont à ses extrémités. Celui qui contient un contrôle est atteint par le contrôle et n'a pas d'arrêt propre.
  L'arrêt est décidé par l'arbre, avant la mise en page, comme le web doit le décider en écrivant la page, donc
  une vue dont le contenu tient est aussi un arrêt, de la même façon sur les deux cibles.
  *Depuis 0.3.0-preview.2*.
- L'hydratation adopte les marqueurs `data-eq-*` du framework depuis l'arbre du client, parce que le
  SSR ne peut pas connaître les identités côté client, et les passes ultérieures retrouvent leurs
  éléments par eux.

## CustomScrollView et SliverList : un défilement de listes

*Depuis **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="class CustomScrollView" src="src/eQuantic.UI.Components" -->

Une vue de défilement composée de slivers le long d'un axe. Elle les dispose dans l'ordre, chacun après les étendues des précédents. Chaque sliver ne construit que ce qu'il montre, plus `cacheExtent` points au-delà de chaque bord (250 par défaut). Le contenu garde l'étendue entière de chaque sliver, donc la barre de défilement est juste.

`SliverList(count, itemBuilder, itemExtent: …)` ou `SliverList(count, itemBuilder, itemExtentBuilder: i => …)` : exactement une des deux étendues, sinon une exception est levée. Elle ne construit que les éléments visibles et le cache autour, et les trouve par arithmétique sur les étendues que l'app déclare. Elle ne mesure jamais un élément.

Les slivers n'ont pas de factory. Ils s'écrivent avec `new`, comme les parties d'un protocole, à l'image des delegates de layout.

```csharp
// Two lists in one scroll view: a fixed extent, then an extent that depends on the item.
CustomScrollView(
    slivers:
    [
        new SliverList(count: 5_000, itemBuilder: i => RowFor(i), itemExtent: 44),
        new SliverList(count: 800, itemBuilder: i => SectionFor(i),
            itemExtentBuilder: i => i % 10 == 0 ? 64 : 40),
    ],
    width: SizeValue.Fill,
    height: SizeValue.Fill,
    cacheExtent: 250)
```

Le sliver propre à une app dérive de `Sliver` et implémente le protocole :

```csharp
// An app's own sliver: it states its geometry, then builds what that geometry says is shown.
public sealed class Banner : Sliver
{
    private const float Extent = 120;

    public override SliverGeometry Layout(SliverConstraints constraints, SliverContext context) =>
        new(ScrollExtent: Extent,
            PaintExtent: Math.Clamp(Extent - constraints.ScrollOffset, 0, constraints.RemainingPaintExtent),
            FirstBuilt: 0, LastBuilt: 0);

    public override VisualNode Build(SliverConstraints constraints, SliverContext context) =>
        Box(new BoxStyle { Width = SizeValue.Fill, Height = SizeValue.Fixed(Extent), Background = context.Theme.Surface },
            Text("Welcome"));
}
```

- `SliverGeometry Layout(SliverConstraints, SliverContext)` déclare l'étendue du sliver et ce qu'il construit.
- `VisualNode Build(SliverConstraints, SliverContext)` le construit.
- `SliverConstraints(ScrollOffset, Overlap, RemainingPaintExtent, RemainingCacheExtent, ViewportExtent, CacheExtent)` est ce que la vue remet. `Overlap` est la part du début du viewport que les en-têtes épinglés avant le sliver gardent couverte : un en-tête à soi qui s'épingle reste sous eux en s'épinglant à cette valeur.
- `SliverContext(Theme)` est remis à tout `Layout` et `Build` avec les constraints, le même pour tous les slivers de la vue : le thème dans lequel la vue construit, dont l'étendue d'un sliver peut dépendre, comme la hauteur de la toolbar d'une barre est celle du thème. Un sliver qui en contient un autre appelle les siens avec le contexte qu'il a reçu, et un sliver qui en contient plusieurs donne à chacun un contexte propre ([plus bas](#un-sliver-à-vous-qui-en-contient-plusieurs)).
- `SliverGeometry(ScrollExtent, PaintExtent, FirstBuilt, LastBuilt, MaxScrollObstructionExtent, Inner)` est ce que le sliver répond. `MaxScrollObstructionExtent` est la part du début du viewport que le sliver garde couverte, aussi loin que la vue défile (un en-tête épinglé répond son `minExtent`), et la vue l'ajoute à l'`Overlap` des slivers suivants. `Inner` est la géométrie des slivers qu'un groupe a disposés. Les trois derniers ont une valeur par défaut : un sliver qui n'en a aucun n'en dit rien.

La vue ne reconstruit que lorsque la plage construite d'un sliver bouge, celle d'un sliver dans un groupe comprise.

`ListView` est un `CustomScrollView` d'un seul `SliverList`.

La différence avec Flutter : le protocole s'exécute dans la passe de build de la vue de défilement, à partir du décalage et du viewport que rapporte le frame réalisé, pas dans le layout. Une liste dont les éléments se mesurent eux-mêmes n'est pas prise en charge. Une boîte qui se mesure elle-même, une à la fois entre les listes, est un [`SliverToBoxAdapter`](#slivertoboxadapter--une-boîte-aussi-haute-que-son-contenu).

### La largeur que reçoit un sliver

*Depuis **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="eQuantic.UI.Components.SliverConstraints.CrossAxisExtent.get -> float" src="src/eQuantic.UI.Components" -->

`SliverConstraints` porte `CrossAxisExtent` comme dernier membre : la largeur, à travers l'axe de défilement, dans laquelle la vue dispose le contenu, c'est-à-dire la place à l'intérieur du scroller, sans la barre de défilement qui prend de la place. Un sliver qui en contient d'autres leur remet la sienne, `constraints.CrossAxisExtent`.

## SliverGrid : une grille qui ne construit que les lignes en vue

*Depuis **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class SliverGrid" src="src/eQuantic.UI.Components" -->

`SliverGrid(count, gridDelegate, itemBuilder)` est une grille de `count` carreaux d'une seule taille dans un `CustomScrollView`, à côté d'autres slivers. Elle ne construit que les lignes en vue et dans le cache qui les entoure, de sorte que dix mille carreaux coûtent les lignes qu'une personne peut voir, là où un `Grid` garde un nœud pour chaque carreau qu'il reçoit. Le delegate dit combien il y a de colonnes et quelle est la taille d'un carreau. Le builder crée le carreau d'un index et n'est appelé que pour les index des lignes en cours de construction. Elle s'écrit avec `new`, comme les autres slivers.

```csharp
// A list, then a grid of photos: each builds only what is in view.
CustomScrollView(
    slivers:
    [
        new SliverList(count: recent.Count, itemBuilder: i => RecentRow(recent[i]), itemExtent: 56),
        new SliverGrid(photos.Count,
            new SliverGridDelegateWithMaxCrossAxisExtent(maxCrossAxisExtent: 200, mainAxisSpacing: 8,
                crossAxisSpacing: 8, childAspectRatio: 4f / 3),
            i => PhotoTile(photos[i])),
    ],
    width: SizeValue.Fill,
    height: SizeValue.Fill)
```

Deux delegates, nommés comme ceux de Flutter, répondent pour les colonnes :

| Delegate | Colonnes |
|---|---|
| `SliverGridDelegateWithFixedCrossAxisCount(crossAxisCount, …)` | autant, qui se partagent la largeur |
| `SliverGridDelegateWithMaxCrossAxisExtent(maxCrossAxisExtent, …)` | le moins qui garde chaque carreau pas plus large que le maximum, et au moins une |

```csharp
// Three columns sharing the width, square tiles, 8 points between them.
new SliverGrid(icons.Count,
    new SliverGridDelegateWithFixedCrossAxisCount(crossAxisCount: 3, mainAxisSpacing: 8, crossAxisSpacing: 8),
    i => IconTile(icons[i]))
```

Tous deux reçoivent, après le premier argument, `mainAxisSpacing` et `crossAxisSpacing` (les points entre deux lignes et entre deux colonnes, 0 par défaut), `childAspectRatio` (la largeur d'un carreau sur sa hauteur, 1 par défaut) et `mainAxisExtent` (la hauteur d'un carreau, qui l'emporte sur le rapport lorsqu'elle est donnée, `null` par défaut). Un nombre inférieur à un, un espacement négatif ou non fini, un rapport inférieur ou égal à zéro, une étendue négative et un maximum inférieur ou égal à zéro lèvent une exception là où ils sont écrits, et un `count` négatif aussi.

**Le carreau.** Les colonnes se partagent ce que les espacements laissent de la largeur. Avec `n` colonnes, `W` points de large et `s` points entre deux colonnes, un carreau mesure `(W − (n − 1)s) / n` de large, et autant de haut que `mainAxisExtent`, ou que sa largeur sur `childAspectRatio`. Le delegate d'étendue maximale prend `n = max(1, ceil((W + s) / (M + s)))`, avec `M` le maximum, le moins de colonnes dont le carreau n'est pas plus large que `M` : sur 630 points, avec un maximum de 200 et 10 points entre deux colonnes, il dessine quatre colonnes de 150. Chaque carreau a exactement cette taille, quoi que le builder renvoie.

**La fenêtre.** Une fenêtre est faite de lignes entières, du premier carreau de la première ligne à portée au dernier de la dernière, si bien qu'un défilement ne déplace jamais un carreau vers une autre colonne. L'étendue de défilement de la grille est celle de toutes les lignes, donc la barre mesure la grille entière, et la vue ne reconstruit que lorsque les lignes qu'elle construit changent.

**La largeur.** Compter les colonnes demande la largeur dans laquelle la vue les dispose, `SliverConstraints.CrossAxisExtent`. La vue rapporte la taille de son viewport dès qu'elle est connue, et jusque-là l'étendue est le `Width` fixe de la vue, sinon 800 points : la première fenêtre est construite contre cela, une page servie avant que le navigateur ait rien mesuré comprise, et le client corrige le nombre à son premier frame.

**Un delegate à vous.** Dérivez de `SliverGridDelegate` et répondez un `SliverGridLayout` à partir des contraintes et du contexte. Il est consulté à chaque layout de la grille, et tourne sur chaque cible comme les deux ci-dessus. Un layout sans aucune colonne, ou dont le pas est plus court que le carreau, est refusé en disant ce que le delegate a répondu : comptez donc au moins une colonne, si étroite que soit la vue :

```csharp
// A delegate of its own: two columns on a narrow view, four on a wide one.
public sealed class ByBreakpoint : SliverGridDelegate
{
    public override SliverGridLayout GetLayout(SliverConstraints constraints, SliverContext context)
    {
        var columns = constraints.CrossAxisExtent < 600 ? 2 : 4;
        var tile = Math.Max(0, constraints.CrossAxisExtent - 8 * (columns - 1)) / columns;
        return new SliverGridLayout(columns, MainAxisStride: tile + 8, CrossAxisStride: tile + 8,
            ChildMainAxisExtent: tile, ChildCrossAxisExtent: tile);
    }
}
```

**De droite à gauche.** Le web commence une ligne au début de la lecture. Photon dessine chaque ligne depuis la gauche, comme tout son layout jusqu'à [#197](https://github.com/eQuantic/equantic-ui/issues/197).

Les différences avec Flutter. Le delegate d'étendue maximale compte `ceil((W + s) / (M + s))` colonnes, là où Flutter 3.50.3 compte `ceil(W / (M + s))` et ne borne rien : dans le dernier espacement sous chaque multiple de `M + s`, le multiple compris, Flutter dessine des carreaux plus larges que le maximum que son nom déclare, et dans le cas de 630 points ci-dessus il dessine trois colonnes de 203,33. Sans espacement, les deux comptes n'en font qu'un. Et, comme pour tout sliver, la fenêtre se trouve dans la passe de build de la vue de défilement, pas dans le layout.

## SliverToBoxAdapter : une boîte aussi haute que son contenu

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class SliverToBoxAdapter" src="src/eQuantic.UI.Components" -->

`SliverToBoxAdapter(child)` place n'importe quelle boîte entre les slivers d'un `CustomScrollView` : un champ de recherche, une note, une image et sa légende. La boîte occupe toute la largeur de la vue et a la hauteur de ce qu'elle contient, et vous n'indiquez aucune hauteur. Les slivers qui la suivent commencent là où elle finit, et la suivent quand elle change de taille : une image qui se charge, une section qui s'ouvre, une fenêtre rétrécie.

```csharp
// Une note entre deux listes. Personne ne dit quelle hauteur elle a.
CustomScrollView(
    slivers:
    [
        new SliverList(count: waypoints.Count, itemBuilder: i => WaypointRow(waypoints[i]), itemExtent: 56),
        new SliverToBoxAdapter(Column(gap: Space.S3, children: [Text(note.Title, TypeRole.Title), Text(note.Body)])),
        new SliverList(count: sightings.Count, itemBuilder: i => SightingRow(sightings[i]), itemExtent: 40),
    ],
    width: SizeValue.Fill,
    height: SizeValue.Fill)
```

**Ce qu'on lit reste en place.** Quand une boîte située entièrement au-dessus du décalage de la vue change de taille, le décalage change avec elle, donc la ligne en haut de la vue reste en haut. Quand la boîte est en vue, le décalage reste où il est, donc ce qui a été pressé reste sous le pointeur. Sur le web, aucun frame ne montre le contenu déplacé. Photon dessine un frame où il est déplacé et le remet en place au suivant.

**Elle reste construite.** La boîte est construite chaque fois que son parent l'est, où que soit le défilement, donc ce qu'on y a tapé est là au retour. Un `SliverMainAxisGroup` hors de la vue et de son cache ne construit rien, pas même ses boîtes, et compte toujours leur dernière hauteur. Pour de nombreux éléments, prenez un `SliverList`, qui ne construit que ceux en vue.

**Le premier build.** Une hauteur est connue une fois la boîte passée par le layout, et jusque-là elle compte pour 0. Une page servie avant que le navigateur ait rien mesuré contient la boîte entière et construit les slivers qui la suivent comme si elle n'était pas là, ce qui fait quelques lignes de plus que celles qu'on voit et jamais moins, et le client corrige cela à son premier frame.

**Sa key.** Là où des slivers sont insérés ou retirés avant une boîte, donnez une `key` à la boîte. Sa hauteur et son état suivent la key, et sans key ils suivent la position de la boîte parmi les slivers.

### Un sliver à vous qui en contient plusieurs

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="eQuantic.UI.Components.SliverContext.At(int index" src="src/eQuantic.UI.Components" -->

Un sliver propre à l'app qui en contient plus d'un donne à chacun son propre contexte, `context.At(index, sliver)`, dans `Layout` et dans `Build`. C'est là que la vue garde la hauteur d'une boîte, donc deux boîtes au même contexte partageraient un seul nombre, et la vue le refuse avec une exception qui nomme l'appel. `SliverMainAxisGroup` le fait déjà.

```csharp
// Un sliver qui montre l'un des deux qu'il contient : chacun à sa propre place, donc chaque boîte garde sa hauteur.
public sealed class Either(bool first, Sliver one, Sliver other) : Sliver
{
    private Sliver Shown => first ? one : other;
    private int Index => first ? 0 : 1;

    public override SliverGeometry Layout(SliverConstraints constraints, SliverContext context) =>
        Shown.Layout(constraints, context.At(Index, Shown));

    public override VisualNode Build(SliverConstraints constraints, SliverContext context) =>
        Shown.Build(constraints, context.At(Index, Shown));
}
```

Les différences avec Flutter. Quand une boîte change de taille au-dessus du décalage, l'adapter de Flutter laisse ce qu'on lit sauter de la différence, et ici cela reste en place. Une largeur que la boîte indique tient, là où Flutter étire la boîte par-dessus. Et, comme la fenêtre de tout sliver se trouve dans la passe de build de la vue de défilement, une hauteur arrive un build après le premier layout de la boîte.

## SliverPersistentHeader, SliverMainAxisGroup et SliverAppBar : des en-têtes qui s'épinglent et se réduisent

*Depuis **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class SliverAppBar" src="src/eQuantic.UI.Components" -->

Trois slivers d'un `CustomScrollView` pour les deux choses que demandent tout écran de détail et toute liste groupée : une barre d'app qui se réduit en une toolbar épinglée, et un en-tête de section qui reste au-dessus de sa propre section et en est chassé à la fin de celle-ci. Ils tournent sur le web et sur Photon, et s'écrivent avec `new`, comme `SliverList`.

```csharp
CustomScrollView(slivers:
[
    new SliverAppBar(
        title: "Field guide",
        actions: [IconButton(Icon(Icons.Search), "Search")],
        flexibleSpace: new FlexibleSpaceBar(background: Image("/guide/cover.jpg", width: 1200, height: 400)),
        expandedHeight: 200,
        pinned: true),
    .. families.Select(family => new SliverMainAxisGroup(
    [
        new SliverPersistentHeader(SectionTitle(family.Name), maxExtent: 40, pinned: true),
        new SliverList(family.Species.Count, i => SpeciesRow(family.Species[i]), itemExtent: 56),
    ])),
])
```

**`SliverPersistentHeader(child, maxExtent, minExtent, pinned)`** occupe `maxExtent` le long de l'axe. Épinglé, il se réduit jusqu'à `minExtent` à mesure que la vue défile et reste au début du viewport, sous les en-têtes qui le précèdent. Non épinglé, il se réduit puis s'en va avec le contenu. `minExtent` vaut `maxExtent` par défaut, un en-tête qui ne se réduit pas. Les étendues sont à vous de les déclarer, comme celles d'un `SliverList` : le sliver ne mesure jamais son enfant. Une étendue sous zéro, ou un `minExtent` au-dessus de `maxExtent`, lève une exception là où elle est écrite.

**`SliverMainAxisGroup(slivers)`** est une section : ses slivers disposés l'un après l'autre depuis son début. Un en-tête épinglé dedans reste au-dessus des slivers du groupe et se relâche quand le groupe se termine, si bien que l'en-tête de la section suivante prend sa place. Un groupe entièrement avant ou après la vue et son cache ne construit rien, donc une longue liste de sections ne coûte que celles à portée.

**Un en-tête de section s'épingle sous la barre** sans aucun argument de votre part. Chaque sliver reçoit l'`Overlap` des en-têtes épinglés avant lui, et un en-tête s'épingle à cette valeur : dans l'exemple l'en-tête de la famille s'arrête sous la toolbar de la barre, pas derrière.

**`SliverAppBar(title, leading, actions, flexibleSpace, expandedHeight, pinned, style, headingLevel)`** est une barre d'app qui se réduit. Elle occupe `expandedHeight`, ou la hauteur de sa toolbar quand celle-ci est plus grande, et se réduit jusqu'à la toolbar. La toolbar, l'emplacement `leading` et les actions, reste en haut de la vue pendant que la barre se réduit, et s'en va avec la fin de la barre quand celle-ci n'est pas épinglée. La hauteur de la toolbar, le fond de la barre, son élévation une fois réduite et l'apparence du titre viennent du slot de navigation du thème, comme ceux d'un `AppBar`, avec `style` par-dessus. Épinglée, la barre reste une fois réduite ; non épinglée, elle défile hors de la vue.

La barre a UN titre, `title`, et c'est un seul titre à chaque étape de la réduction, celui de niveau 1 de l'écran sauf si `headingLevel` en dit un autre. Avec un espace flexible, il est dessiné au début du bas de la barre déployée, à `expandedTitleScale` fois sa taille, et rétrécit vers la toolbar à mesure que la barre se réduit. Sans espace flexible, il reste dans la toolbar. La toolbar est un en-tête épinglé imbriqué dans celui de la barre, donc elle reste en haut par la disposition et non par une apparence : ses boutons sont là où ils sont dessinés, pour un pointeur comme pour un lecteur d'écran.

**`FlexibleSpaceBar(background, collapseMode, expandedTitleScale)`** dit ce qui remplit la barre derrière la toolbar et comment cela bouge. Le fond s'estompe à mesure que la barre se réduit, et `collapseMode` est la façon dont il voyage entre-temps :

| `CollapseMode` | Le fond |
|---|---|
| `Parallax` (par défaut) | suit le défilement au quart de sa vitesse |
| `Pin` | s'en va avec la barre |
| `None` | reste là où la vue commence pendant que la barre se réduit par-dessus |

`expandedTitleScale` vaut 1.5 par défaut et jamais moins que 1 : un titre dessiné plus petit déployé que réduit grandirait à mesure que la barre se réduit, donc une échelle plus petite lève une exception. Un `FlexibleSpaceBar` est un objet que la barre lit et non un nœud, et il ne prend pas de titre à lui.

L'apparence d'une réduction est `BoxStyle.Collapsed`, un diff dans lequel la boîte se fond à mesure que son en-tête se réduit, sans rien reconstruire ([Styles](Styling-fr#une-boîte-qui-suit-la-réduction-de-son-en-tête)). La barre l'utilise pour son titre, son fond et son ombre, et un en-tête que vous écrivez l'utilise pour ce que vous y dessinez :

```csharp
new SliverPersistentHeader(
    Box(new BoxStyle { Background = theme.Surface, Collapsed = new StyleDiff { Elevation = 2 } }, SectionTitle("Herons")),
    maxExtent: 96, minExtent: 48, pinned: true)
```

Le sliver propre d'une app reçoit le `SliverContext` de la vue avec ses constraints, et le transmet au sliver qu'il contient, ou à [plusieurs](#un-sliver-à-vous-qui-en-contient-plusieurs) avec une place pour chacun :

```csharp
// A sliver that wraps another: the context it was given goes down with the constraints.
public sealed class Framed(Sliver inner) : Sliver
{
    public override SliverGeometry Layout(SliverConstraints constraints, SliverContext context) =>
        inner.Layout(constraints, context);

    public override VisualNode Build(SliverConstraints constraints, SliverContext context) =>
        Box(new BoxStyle { Padding = EdgeInsets.All(8) }, inner.Build(constraints, context));
}
```

Les différences avec Flutter. Il n'y a ni `SliverPersistentHeaderDelegate` ni builder du décalage de rétrécissement : Flutter reconstruit l'en-tête à chaque frame de défilement, ce qui reconstruirait ici tous les slivers de la vue, donc l'apparence est déclarée puis suivie. Ce qu'un builder ferait et qu'un diff ne fait pas, choisir un autre enfant à un rétrécissement ou estomper selon une courbe, n'est pas offert : deux couches aux opacités opposées font le premier. Le fond s'estompe linéairement sur toute la réduction, là où Flutter l'estompe sur la dernière hauteur de la toolbar. `floating` et `snap`, une barre qui revient à tout défilement vers le début, arrivent dans leurs propres versions (#2158, #2159).

Le `AppBar` qui n'est pas un sliver ne prend plus `Scrolled` : il suit l'en-tête dans lequel il est ([Upgrading](Upgrading#to-030-preview2)).

## TreeView : un arbre que parcourt le clavier

*Depuis **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="class TreeView" src="src/eQuantic.UI.Components" -->

Une hiérarchie que l'app possède, ou qu'elle charge à mesure que la personne l'ouvre : les dossiers d'un
espace de travail, les fichiers d'un dépôt. Chaque `TreeNode` a une `Key`, unique dans l'arbre, et un
`Label` ; il porte ses `Children` quand l'app les a, et `IsLeaf` quand il n'en a jamais. Un nœud dont les
enfants ne sont pas donnés est chargé la première fois qu'il s'ouvre, par `loadChildren`.

```csharp
TreeView(
    roots: Top.Select(entry => new TreeNode(entry.Path, entry.Name)
    {
        Icon = entry.IsDirectory ? LucideIcons.Folder : LucideIcons.File,
        IsLeaf = !entry.IsDirectory,
    }).ToList(),
    selectedKey: _open,
    onPressed: node => SetState(() => _open = node.Key),
    loadChildren: async folder => (await ListFolder(folder.Key)).Select(Node).ToList(),
    label: "Repository",
    height: SizeValue.Fill)
```

- **Ce qui est à qui.** Les nœuds et le nœud courant (`selectedKey`, le seul élément lu comme
  sélectionné) sont à l'app. Les nœuds ouverts (à partir de `expandedKeys`), ce qui a été chargé et
  l'endroit où se trouve le clavier sont à l'arbre. Un appui, ou Entrée, signale le nœud par
  `onPressed`, et un nœud qui peut avoir des enfants s'ouvre ou se ferme aussi, ce que signale
  `onToggled`.
- **Chargement.** Pendant qu'un dossier se charge, un élément de chargement se tient sous lui ; quand le
  chargement échoue, un élément le dit, et l'appuyer charge à nouveau. Ce qui a été chargé est gardé par
  la clé du nœud, et les enfants que donne l'app l'emportent : c'est ainsi qu'une app qui relit son arbre
  après un changement montre le changement.
- **Le clavier** suit le motif d'arbre de WAI-ARIA, sur un seul arrêt de Tab : Bas et Haut parcourent les
  éléments visibles, Droite ouvre un nœud puis y entre, Gauche le ferme puis va au parent, Début et Fin,
  Page préc. et Page suiv., Entrée appuie, et taper les premières lettres d'un libellé (à moins de
  700 ms d'intervalle) y saute. Se déplacer ne change rien de l'app, et un appui garde le clavier sur
  l'arbre.
- **Un lecteur d'écran** entend un arbre dont les éléments disent leur niveau, leur place parmi leurs
  frères et s'ils sont ouverts et sélectionnés : `role="tree"` et des `treeitem` avec `aria-level`,
  `aria-posinset` et `aria-setsize` sur le web, un outline sur le Mac, et les mêmes éléments sur les
  ponts mobiles.
- `revealPath` ouvre les ancêtres d'un nœud, en les chargeant en chemin, et y place le clavier : donnez-lui
  le chemin de la route courante. Avec une `height`, l'arbre défile et garde en vue l'élément du clavier.

### Édition sur place, un menu par nœud, et une ligne à vous

```csharp
TreeView(
    roots: Roots,
    loadChildren: Load,
    label: "Repository",
    onRenamed: async (node, name) => await Files.RenameAsync(node.Key, name),
    onCreated: async (folder, name) => await Files.CreateAsync(folder.Key, name),
    edit: _edit,
    reload: _reload,
    busyKeys: _busy,
    menuBuilder: node => [new MenuItem("New file"), new MenuItem("Rename"), new MenuItem("Delete") { Destructive = true }],
    onMenuSelect: Choose)
```

- **Renommer** avec F2 sur le nœud du clavier, ou en donnant à `edit` un `TreeEditRequest(version, key)` (le
  « Renommer » d'un menu). Un champ se tient là où était le libellé, son texte sélectionné. Entrée, ou quitter le
  champ, remet le nom (sans les espaces autour) à `onRenamed`. Échap, un nom vide ou le même nom annulent. Entrée et
  Échap rendent le clavier à l'arbre.
- **Créer** avec une demande dont `Creates` est vrai : le nœud s'ouvre, en chargeant s'il le faut, et un champ se
  tient en premier sous lui, avec l'`Icon` de la demande. Le nom va à `onCreated`.
- **La tâche de l'app.** Les deux callbacks renvoient une tâche. Pendant qu'elle tourne, le nœud est occupé. Quand
  elle se termine, l'arbre relit le dossier modifié par `loadChildren`, et le changement apparaît de lui-même. Une
  tâche qui échoue laisse l'arbre tel qu'il était, et l'app dit pourquoi.
- **Un menu par nœud.** `menuBuilder` donne les éléments d'un nœud quand son menu s'ouvre : un clic secondaire, un
  doigt immobile, ou la touche de menu ou Maj+F10 sur le nœud du clavier. Le choix arrive à `onMenuSelect` avec le
  nœud et l'indice de l'élément. Ce qu'il fait appartient à l'app. Après un changement fait par elle (une
  suppression), donnez à `reload` un `TreeReloadRequest(version, keys)` et l'arbre relit ces dossiers.
- **Occupé.** Un nœud dans `busyKeys` est estompé et ne prend ni appui, ni menu, ni édition. Le clavier passe
  toujours sur lui.
- **Une ligne à vous.** `rowBuilder` construit ce qu'une ligne montre après son chevron, à partir d'un
  `TreeRowState` (le nœud, son niveau, s'il est ouvert, sélectionné et occupé). L'arbre garde la ligne : son retrait,
  son chevron, son fond, son anneau de focus et ce qu'entend un lecteur. `style` prend le `ListTheme` de la famille
  des listes, posé sur celui du thème : `TreeRowHeight`, `TreeIndent`, `TreePaddingX`, `TreeGap`, `TreeRowShape` et
  `TreeIconColor`, avec le `QuietFill`, le `ChevronColor` et le `TitleColor` de la famille.

Une demande est honorée une fois par `Version`, comme un `ScrollRequest` : augmentez la version à chaque nouvelle
édition ou relecture.

### Déplacer un nœud

```csharp
TreeView(
    roots: Roots,
    loadChildren: Load,
    label: "Repository",
    onMoved: async move => await Files.MoveAsync(move.Node.Key, move.Parent?.Key, move.After?.Key),
    canMove: move => move.Parent?.Key != "archive")
```

- **Au pointeur.** Appuyez sur un nœud et faites-le glisser. Sur la moitié centrale d'une ligne il tombe dans ce
  nœud, comme son premier enfant ; sur le reste il tombe avant ou après lui. Une ligne au retrait de la ligne, ou un
  anneau sur la ligne où il tombe dedans, dit où (`TreeDropColor` dans le `ListTheme` de la famille des listes,
  l'anneau de focus du thème par défaut). Tenez-le un instant dans un dossier fermé et le dossier s'ouvre.
- **Au clavier.** Espace sur le nœud de l'arbre le prend, les flèches haut et bas le font passer par chaque place
  (avant, dans et après chaque ligne), Espace ou Entrée le lâchent, et Échap le remet en place. Chaque pas est dit à
  un lecteur.
- **Le niveau.** Entre la fin d'un dossier ouvert et la ligne qui le suit, le nœud peut tomber à plus d'un niveau.
  Glissé d'un retrait vers la droite, il devient le dernier enfant du dossier, et glissé en arrière il tombe parmi
  les lignes moins profondes ; la ligne passe au retrait de ce niveau. Au clavier, Droite et Gauche y choisissent le
  niveau, et un lecteur entend où le nœud se trouve parmi ses frères : « README.md is at position 4 of 4 in src. »
- **Où il tombe.** `onMoved` reçoit un `TreeMove` : le nœud, son nouveau parent (null au niveau du haut) et le
  frère après lequel il tombe (null quand il tombe en premier). Le déplacer dans vos données revient à l'app.
  Pendant que la tâche tourne le nœud est occupé, et après elle l'arbre relit les deux dossiers.
- **Ce qui est refusé.** L'arbre n'offre jamais une place dans un fichier, ni dans le nœud lui-même ou l'un de ses
  descendants. `canMove` refuse davantage : une place qu'il refuse n'est ni montrée ni acceptée, et le clavier la
  saute.

Le vocabulaire en dessous est là pour un composite à vous : un `Navigable` avec
`role: NavigableRole.Tree`, dont les lignes contiennent des `Pressable` avec
`Role = PressableRole.TreeItem` et un `TreePlace` (`Level`, `PositionInSet` et `SizeOfSet`, tous à partir
de un, les noms de .NET lui-même), et `Navigable.OnTextSearch` pour la recherche à la frappe. Une touche tapée
dans un champ à l'intérieur d'un `Navigable` est celle du champ, et un `FocusNode` que le composant tient, remis à un
`Focus` autour du composite, lui rend le clavier avec `RequestFocus()` après la fermeture d'un tel champ (voir [Focus : un composant tient le clavier](Interaction-fr#focus--un-composant-tient-le-clavier)). `TextEntry.SelectOnFocus` sélectionne le texte d'un champ quand il
reçoit le clavier. Un `Sortable` autour d'un `Navigable` commence le tri au clavier par l'élément actif du composite, et dans une
liste qui imbrique, les flèches passent par les places à l'intérieur de ses éléments (`SortPlacement.KeyStep`).

Portée (v1) : un seul nœud sélectionné, pas de virtualisation, et pas de vérification d'un nom pendant la frappe.

## Spreadsheet : la grille éditable

Un tableur à l'ergonomie d'Excel, bâti sur le même principe que l'[Éditeur de code](CodeEditor-fr) :
**le contrôleur porte tout, les pixels sont de l'arithmétique**. Un modèle C# + un composant C# se
rendent sur Photon et sur le DOM ; le build du navigateur transpile exactement les mêmes sources.

**Le moteur** (`eQuantic.UI.Sheet`, un assembly à lui que le SDK ajoute, partagé mot pour mot ; un
fichier qui nomme ses types écrit `using eQuantic.UI.Sheet;`) :

- `SheetDocument` : cellules creuses (vide est absent), tailles par ligne et par colonne, étendue
  logique. `SetCell`/`SetRowHeight`/`SetColWidth` sont le chemin de chargement et d'aperçu,
  délibérément non annulables.
- `CellRef`/`SheetRange` : adressage A1 ; sélection ancre/focus en 2D. Les cellules s'indexent par un
  long empaqueté (`row × 16384 + col`) parce qu'un record struct est une clé inutile pour un Map JS,
  et un long parce que la dernière cellule d'Excel, `XFD1048576`, s'empaquette au-delà d'un int.
- `SheetController` : la sémantique d'Excel sous forme de méthodes. Flèches/Maj étendent, Ctrl+flèche
  saute au bord des données, Tab/Entrée parcourent (et bouclent) à l'intérieur d'une sélection pendant
  que le rectangle reste immobile (cellule active ≠ focus de la sélection, délibérément), plusieurs
  plages à la fois (`Ranges`, l'active en dernier, qui est `Selection`), des bandes d'en-tête
  (`SelectRows` et `SelectCols` prennent une ancre, un focus et `add`), la région courante et la
  dernière cellule utilisée, le résumé de la barre d'état (`Summary`), insérer/supprimer/redimensionner ligne/colonne avec annuler/rétablir clairsemé
  fondé sur des inverses, copier/coller TSV parlant l'échappement d'Excel, et la **saisie** :
  `SheetController.Entry` est le moteur de l'[éditeur de code](CodeEditor-fr) sur le texte de la
  cellule en cours d'édition, dans un langage qui ne ferme aucune paire (`SheetEntryLanguage`), si bien
  que la saisie a un caret n'importe où, une sélection, des déplacements par mot, une composition et un
  annuler à elle, et une validation (`CommitEdit`) est un pas de l'annuler de la feuille.
  `BeginEdit(seed, mode)` l'ouvre dans le mode Entrer d'Excel (une flèche valide et déplace) ou le mode
  Modifier (les flèches déplacent le caret) ; `EditMode` dit lequel et F2 bascule.
  `FillSelectionWithEntry` l'écrit dans chaque cellule de la sélection, et `GoTo("B7:D9")` sélectionne
  une cellule, une plage, des lignes ou des colonnes (`SheetReference`).
- `SheetKeymap` : LE clavier unique. Taper remplace (la saisie rapide d'Excel), F2 édite sur place,
  Entrée/Tab valident et avancent, Échap abandonne, une flèche valide et déplace en mode Entrer,
  Alt+Entrée (⌥↩) coupe la ligne, Ctrl+Entrée (⌘↩) remplit la sélection, Ctrl+; et Ctrl+Maj+; (⌃; et ⌘;
  sur un Mac) tapent la date et l'heure dans la culture de la page, Retour arrière efface la cellule
  active et l'édite tandis que Suppr efface la sélection, Ctrl+G (⌃G) et, sur Photon, F5 emmènent le
  clavier dans une zone Nom, ⌘Z et ⌘⇧Z. Au repos il a les raccourcis de sélection d'Excel dans les deux
  traditions : Maj+Espace sélectionne les lignes de la plage active et Ctrl+Espace (⌃Espace sur un Mac)
  ses colonnes, Ctrl+A (⌘A) la région courante puis la feuille, Ctrl+Fin (⌘Fin) va à la dernière
  cellule utilisée et Ctrl+Maj+Fin s'étire jusqu'à elle, Alt+PgSuiv et Alt+PgPréc (⌥) déplacent d'un
  écran de colonnes, Ctrl+Retour arrière (⌃Suppr) ramène la cellule active en vue, Ctrl+. (⌃.) parcourt
  les coins de la plage, Ctrl+Y (⌘Y) rétablit, et Maj+F8 entre dans le mode d'ajout, où un appui ajoute
  une plage, jusqu'à Maj+F8 ou Échap ; Entrée après une série de Tab descend à la colonne où la série a
  commencé. Toute autre touche d'une saisie est celle du moteur de code, dans la tradition du clavier. Échap au repos relâche Tab, si bien que le Tab suivant quitte la grille, et
  toute autre touche le reprend. Aucun hôte ne l'appelle : chacun remet la touche au contrôleur, qui
  répond par ce keymap, si bien que le dialecte ne peut pas bifurquer. ⌘C/⌘X/⌘V ne sont pris que par un
  hôte qui remet un presse-papiers (Photon) ; dans le navigateur, ils sont laissés à ses propres
  événements copier, couper et coller, qui portent le même TSV, ou le texte sélectionné de la saisie
  pendant qu'une cellule est éditée.
- `ISheetSurfaceModel` (dans `Primitives`, implémenté par `SheetController`) : tout ce qu'un hôte
  peut dire au moteur, une touche avec la convention du clavier, du texte tapé, une composition, un
  pointeur en un point des coordonnées de la surface elle-même avec son type (une souris, un doigt, un
  stylet), le focus et les événements du presse-papiers, et ce qu'il lui demande en retour : les carets
  de la saisie, que l'hôte peint et fait clignoter, l'endroit où se tient l'entrée de texte de la
  plateforme (`InputBounds` : la cellule active, puis le caret, là où une méthode de saisie ouvre sa
  fenêtre), une demande du clavier (`FocusVersion`), et l'aspect du pointeur en un point (`CursorAt` :
  une croix là où un appui saisirait la poignée de remplissage, un I sur l'éditeur). La géométrie est aussi
  au moteur : le composant remet `SheetController.Grid` (un `SheetGrid`, le défilement du viewport et
  les étendues des en-têtes) pendant qu'il construit, et le moteur lit le défilement tel qu'il est au
  moment de l'appui, à travers les axes du document comme `TableSpans` (`SheetDocument.RowSpans`,
  `ColumnSpans`), si bien qu'un appui devient la même cellule, le même étirement, la même édition ou
  le même remplissage sur les deux cibles, à n'importe quel décalage.

**Le composant** (`eQuantic.UI.Spreadsheets`, l'assembly de la famille au-dessus de
`eQuantic.UI.Components`, que le SDK ajoute comme il ajoute les graphiques ; une page écrit
`Spreadsheet(controller)`, la factory en portée partout, ou nomme le type avec
`using eQuantic.UI.Spreadsheets;`) :

```csharp
var ledger = new SheetController(rows: 100_000, cols: 100);
ledger.Document.SetCell(new CellRef(0, 0), "Ledger");

Spreadsheet(ledger, height: SizeValue.Fill)
```

- **Une grille sur deux axes.** Le tableur est un `SheetSurface` posé sur un
  [`TableView`](TableView-fr) : les en-têtes de colonnes sont sa première ligne épinglée, les numéros
  de ligne sa première colonne épinglée, et la cellule (r, c) de la feuille sa cellule (r + 1, c + 1).
  En-têtes et cellules partagent un layout et un défilement, si bien qu'une cellule commence sous
  l'en-tête de sa colonne à toute largeur et à tout décalage, par construction, et seules les
  cellules à la vue sont construites, sur les deux axes, jusqu'aux 1 048 576 lignes sur 16 384
  colonnes d'Excel. La molette, un trackpad, un doigt et les barres de défilement le font défiler ;
  dans une page qui défile, il prend la place que la page montre et défile à l'intérieur. La colonne
  des numéros de ligne est aussi large que le numéro le plus large qu'elle montre, mesuré dans la
  typographie de l'en-tête, si bien qu'elle s'élargit après la ligne 9 999.
- **La cellule active reste en vue.** Une touche qui la déplace, un collage, un remplissage, une
  annulation et un rétablissement font monter la version de révélation du moteur, et le composant
  remet au viewport une demande de révéler la cellule active à l'écart des en-têtes ; un appui ne
  révèle rien, la cellule est sous le pointeur. Page suivante et Page précédente la déplacent des
  lignes que la grille montre sous ses en-têtes.
- **Un glissement maintenu fait défiler.** Une sélection ou un remplissage glissé au-delà d'un bord
  des cellules remet sa position au défilement du viewport, qui défile d'autant plus vite qu'il est
  maintenu loin au-delà du bord, et le moteur suit la grille pendant qu'elle bouge
  (`SheetController.Follow`), si bien que la sélection continue d'atteindre les cellules qui entrent
  en vue. Le relâchement ou une annulation l'arrête.
- **Les marques.** Chaque plage est un rectangle, un remplissage translucide sous un contour, la
  cellule active restant sans remplissage dans la plage active ; l'anneau de la cellule active,
  l'aperçu du remplissage et la poignée de remplissage sont aussi des marques, toutes dessinées par le
  tableau au-dessus des cellules, à partir des rectangles du moteur, et coupées là où elles passent
  sous un en-tête épinglé. Tant que la grille n'a pas le clavier, les plages et l'anneau sont dessinés
  atténués. Une cellule
  se construit à partir de sa seule valeur, ses lignes depuis le haut quand la valeur contient un saut
  de ligne, si bien qu'un changement de sélection ne restyle aucune cellule.
- **Le curseur glisse.** L'anneau de la cellule active est une marque à clé qui glisse
  (`TableViewCell.Key` et `Glide`, l'`AnimatedPositioned` de Flutter pour une marque) : une touche ou
  un appui qui le déplace l'emmène dans la durée d'état du thème, et avec le mouvement réduit il se pose
  aussitôt là où il arrive.
- **Lue à voix haute.** Pour un lecteur d'écran la grille est une grille au nom de la feuille : les lettres
  coiffent les colonnes, les nombres coiffent les lignes, une cellule est lue avec ce qu'elle contient, les
  cellules de chaque plage sélectionnée sont sélectionnées et la cellule active est la courante. Chaque
  déplacement est annoncé poliment avec l'adresse de la cellule et ce qu'elle contient, et Maj+flèches
  annoncent la plage et sa taille, dans la langue de la page quand le SDK la parle (anglais, portugais et
  espagnol ; « B3:C5, 3 rows by 2 columns » ailleurs), où que soit le lecteur. Activer une cellule avec le
  lecteur la rend active, et activer un en-tête sélectionne sa colonne ou sa ligne.
- **L'éditeur de la cellule** est aussi une marque, sur les cellules que le moteur dit qu'il couvre : la
  cellule active, agrandie vers la droite par colonnes entières tant que la ligne la plus large de la
  saisie a besoin de place et vers le bas par lignes entières tant que ses lignes en ont besoin, jamais
  au-delà des bords de la vue, où son texte glisse pour garder le caret en vue. Il dessine la saisie dans
  la typographie des cellules elles-mêmes, la sélection sous le texte et une composition soulignée ; un
  appui dedans place le caret, un glisser sélectionne et un double-clic sélectionne un mot, et un
  double-clic sur une cellule au repos l'ouvre avec le caret là où il est tombé.
- **Chaque caractère qu'un clavier tape.** La feuille lit le texte par la propre porte de texte de la
  plateforme, celle qu'a l'éditeur de code, et la garde toute sa vie, parce qu'une composition meurt
  quand le clavier se déplace : une touche morte, les candidats d'une méthode de saisie, AltGr et le
  sélecteur d'emoji atteignent la cellule, et la composition s'y affiche pendant qu'elle se construit.
- **La barre de formule et la zone Nom** sont des composants à part entière, placés par l'app, des vues
  du même contrôleur :

  ```csharp
  var bars = Row(gap: Space.S2);
  bars.Add(NameBox(ledger));
  bars.Add(new Flexible(FormulaBar(ledger), 1));
  page.Add(bars);
  page.Add(new Flexible(Spreadsheet(ledger, height: SizeValue.Fill), 1));
  page.Add(StatusBar(ledger));
  ```

  La barre montre la valeur de la cellule active au repos et la saisie pendant qu'elle est éditée, le
  même document que montre l'éditeur de la cellule, si bien que les deux concordent frappe par frappe ;
  un appui dedans édite la cellule depuis là, et Entrée, Tab et Échap rendent le clavier à la grille. La
  zone montre l'adresse de la cellule active, ou la taille d'un glisser (`5L x 3C`, dans la langue de
  l'app) ; Entrée va là où on le lui dit, un texte qui ne nomme rien est gardé et marqué invalide, et une
  bulle sous la zone dit que la référence n'est pas valide, dans la langue de l'app : un lecteur d'écran
  entend la zone comme invalide, décrite par ces mots, et les entend une fois quand ils apparaissent.
  Taper de nouveau ou Échap retire la bulle, et Échap remet l'adresse. La barre d'état, tant que la sélection contient deux cellules utilisées ou plus,
  écrit leur Nombre et, quand certaines contiennent un nombre, leur Somme et leur Moyenne, chaque
  cellule comptée une fois quel que soit le nombre de plages qui la couvrent, dans la langue et la
  culture de l'app (`7,01` est un nombre sur une page pt-BR), et le dit tant que le mode d'ajout est
  actif. Chaque vue écoute le contrôleur (`Refreshed`), et une app qui change elle-même le
  contrôleur appelle `controller.Refresh()`.
- **La sélection d'Excel** : un appui sur un en-tête sélectionne toute sa ligne ou sa colonne, un
  glissement sur les en-têtes étire la bande, Maj+clic l'étire depuis la bande de l'ancre et
  ⌘/Ctrl+clic l'ajoute comme plage ; le coin sélectionne tout ; un en-tête est mis en valeur tant
  qu'une plage traverse sa bande, et fortement tant qu'une plage couvre toute sa ligne ou sa colonne.
  Le moteur lit les en-têtes, avec leurs modificateurs, et ils laissent le clavier sur la feuille, son
  unique arrêt dans l'ordre de tabulation. Sur les cellules, Maj+clic étire depuis l'ancre sans
  déplacer la cellule active, un glissement simple balaie une plage, ⌘/Ctrl+clic ajoute une cellule et
  un glissement avec ⌘/Ctrl une plage. La dernière plage est l'active et contient la cellule active :
  copier, couper, coller, ⌘D/⌘R et la poignée de remplissage agissent sur elle, et Suppr et Ctrl+Entrée
  sur toutes les plages.
- **Un doigt** touche ou fait panoramiquer, comme sur toute plateforme tactile : son appui ne
  sélectionne rien tant qu'il ne se lève pas, son relâchement sélectionne la cellule où il a
  commencé, et un panoramique que la grille prend ne sélectionne rien (l'hôte dit au moteur que
  l'appui lui a été retiré). Glisser la poignée de remplissage au toucher arrive avec l'appui long.
- **La poignée de remplissage**, le petit carré d'Excel au coin inférieur droit de la sélection,
  traîne un aperçu le long de l'axe DOMINANT et déverse le bloc source dessus au relâchement, en
  carrelant en phase avec rebouclage dans les quatre directions, comme UNE étape d'annulation. ⌘D/⌘R
  déversent vers le bas et vers la droite par le même moteur dans le keymap partagé. La sémantique du
  geste (`BeginFill`/`UpdateFill`/`CommitFill`, `Fill`, `FillDown`, `FillRight`, `SelectTo`) vit dans
  le contrôleur, donc les deux cibles remplissent à l'identique.
- **Redimensionner au glissement** : le bord final de chaque en-tête porte une poignée `Draggable`
  invisible de 6dp (`Stack` + `Positioned`, `Follows = false`). Les mouvements s'aperçoivent
  directement dans le document (`SetColWidth`/`SetRowHeight`) ; le relâchement rembobine l'aperçu et
  pose tout le geste comme UN `Controller.Resize` annulable. Les planchers (`MinColWidth` 24,
  `MinRowHeight` 14) gardent un filet saisissable, bornés dans le composant et non dans les
  `Min`/`Max` du nœud (ceux-là reconstruisent au milieu du glissement).
- **Les couleurs viennent de l'emplacement tableur du thème.** `IAppTheme.Sheet` répond un
  `SheetTheme` dont chaque membre est facultatif (le quadrillage, le fond et le texte des en-têtes,
  leur ombre de sélection et la mise en valeur de la bande entière, le fond et le texte des cellules, le
  remplissage et le contour de la plage, le contour actif, le remplissage et le contour atténués d'une
  grille sans le clavier, l'aperçu du remplissage et la poignée) ; un membre que l'emplacement omet est tiré des
  couleurs de base du thème, si bien qu'un thème qui n'a jamais pensé aux feuilles en dessine une, et
  l'emplacement atteint le navigateur dans le JSON du thème :

  ```csharp
  public SheetTheme? Sheet => new() { Gridline = BorderStrong, RangeFill = FocusRing.WithOpacity(0.12f) };
  ```

  Une feuille qui calcule nomme aussi `References`, les tons dans lesquels les références d'une formule sont dessinées
  pendant la modification (un thème qui n'en nomme aucun reçoit des tons dérivés de ses séries de données). Les modes de
  la saisie sont Entrée, Modifier et, depuis 0.3.0-preview.2, Pointer, où une flèche ou un clic écrit une référence ;
  F2 en sort et F4 fait défiler les ancrages d'une référence. Voir [Formulas](Formulas-fr).
- Câblage de l'interaction : les deux hôtes remettent les événements de la plateforme au modèle et ne
  décident rien. L'hôte natif lui remet les appuis, les déplacements, les touches, le texte, le texte
  marqué d'une composition et son presse-papiers, peint les carets de la saisie et ancre la fenêtre d'une
  méthode de saisie là où le modèle le dit ; l'abaissement web (`lowerSheetSurface`), une div
  `role="grid"` avec `user-select: none` (un glisser de sélection peint la bande, pas le balayage bleu du
  navigateur), tient la porte de texte de la surface de code, un textarea qui est l'arrêt de la feuille
  dans l'ordre de Tab et lit `beforeinput`, les événements de composition et les propres événements
  copier, couper et coller du navigateur, ne prend du `keydown` que ce que le keymap réclame (jamais les
  touches de rechargement du navigateur), et remet au modèle les événements du pointeur avec leur type
  et le nombre de clics de la plateforme, capturés jusqu'à ce que l'appui se relève.
- **Curseurs de pointeur** : les poignées de redimensionnement disent col-resize/row-resize par
  `BoxStyle.Cursor`, le miroir du `cursor` CSS que le web émet et que Photon enregistre comme une
  `CursorRegion` ; la poignée de remplissage dit crosshair parce que le moteur le dit (`CursorAt`),
  sur les deux cibles.

### Une cellule garde la valeur qu'elle signifie

*Depuis **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="interface ISheetCalculator" src="src/eQuantic.UI.Sheet" -->

Une cellule garde ce qui a été saisi (la barre de formule l'affiche) et,
à côté, la valeur que cela signifie : un nombre, un texte, un booléen, une date ou une
erreur. La valeur est lue UNE fois, quand l'entrée est écrite, dans la culture où l'app tourne, par les règles de .NET
lui-même et comme Excel la lit, et elle reste ce qu'elle a été lue si la culture change ensuite. Le navigateur lit
chaque entrée exactement comme le serveur.

```csharp
var ledger = new SheetController(rows: 100_000, cols: 100);
ledger.Document.SetCell(new CellRef(0, 0), "1,000");

SheetValue amount = ledger.Document.GetValue(new CellRef(0, 0)); // the number 1000 in en-US
string shown = ledger.Document.Shown(new CellRef(0, 0));          // what the cell draws: "1,000"
```

- **Ce qu'une entrée signifie.** `1,000` vaut mille en `en-US` et `7,01` y est du texte, car un séparateur de milliers
  ne compte que là où il sépare des groupes entiers comme la culture les écrit ; en `pt-BR`, `7,01` est un nombre et
  `7.01` est du texte. Un `%` final divise par cent (`50%` vaut 0,5). Une date ou une heure que la culture lit est une
  date (une heure seule est une fraction de jour). Les mots de la culture pour vrai et faux, quelle que soit la casse,
  sont des booléens : le composant donne au moteur les mots des chaînes du SDK, dans chaque langue qu'il a. Les sept
  codes d'erreur d'Excel (`#NULL!`, `#DIV/0!`, `#VALUE!`, `#REF!`, `#NAME?`, `#NUM!`, `#N/A`) sont des erreurs. Le reste
  est du texte, et une entrée vide ne garde aucune valeur.
- **Le document.** `SheetDocument.GetValue(cell)` répond la valeur et `GetCell(cell)` répond toujours l'entrée.
  `SetValue(cell, input, value)` est le chemin de chargement d'un import qui connaît déjà ses valeurs, les résultats en
  cache d'un classeur par exemple ; comme `SetCell`, il ne s'annule pas, alors qu'une modification par le contrôleur
  s'annule, et son annulation remet la valeur qui avait été lue, non une valeur relue. `Reader` est le
  `SheetValueReader` qui lit les entrées, et `Shown(cell)` est ce que la cellule dessine.
- **Un calculateur se branche.** `ISheetCalculator` est la couture qu'utilise un moteur de formules, et le paquet
  facultatif [`eQuantic.UI.Sheet.Formulas`](Formulas-fr) l'implémente. `Claims(input)` dit si une entrée est de celles
  qu'il calcule, `Bind(cell, input)` entend chaque entrée que le document garde, `Evaluate(cell, document)` répond la
  valeur de ce qu'il a lié et `Dependents(changed)` nomme, une fois chacune et dans l'ordre où les évaluer, les cellules
  dont les valeurs suivent l'une des cellules changées. Donnez-le au contrôleur,
  `new SheetController(calculator: new FormulaCalculator())`, ou affectez-le à `SheetDocument.Calculator` : le document
  lie chaque écriture, recalcule une fois par étape, et une cellule revendiquée affiche sa valeur comme le format
  Standard d'Excel l'écrit, tandis que son entrée reste dans la barre de formule. Les références, l'ordre et les cycles
  sont ceux du calculateur ; le moteur ne fait que garder les valeurs. Sans calculateur, `=7*6` est le texte qui a été saisi.
- **Une cellule dessine le genre de sa valeur.** Les nombres et les dates se placent à la fin de la cellule, le texte au
  début, les booléens et les erreurs au milieu. Un texte plus large que sa cellule déborde sur les cellules vides qui la
  suivent dans la ligne, sans quadrillage au travers, et est coupé à la première qui contient quelque chose ; les
  cellules recouvertes restent lues comme vides par un lecteur d'écran. Un nombre ou une date plus large que sa colonne
  affiche `#` répété sur la largeur de la colonne, et l'élargir montre de nouveau le nombre.
- **La poignée de recopie continue une série.** Les nombres suivent le pas de leur tendance linéaire, un nombre seul est
  copié, une date continue d'un jour (deux ou plus, par leur pas), un jour de la semaine ou un mois continue par les noms
  de la culture, en entier ou abrégés, et un texte qui finit par un nombre continue de compter (`Item 1`, `Item 2`) ; les
  nombres écrits en pourcentage restent des pourcentages (`10%`, `20%`, puis `30%`), et le reste est copié. Maintenir
  Ctrl (⌥ sur un Mac) au relâchement échange la série et la copie. Une recopie vers le haut ou vers la gauche compte à
  rebours, alors que Ctrl+D et Ctrl+R continuent de copier. Faire glisser la poignée en arrière dans la sélection grise
  les cellules qu'elle quitte et les vide au relâchement, en une étape de l'annulation. Un double-clic sur la poignée
  recopie vers le bas jusqu'à la dernière ligne des données de la colonne voisine de la sélection (celle de gauche, ou
  celle de droite quand la gauche est vide à cet endroit) : `SheetController.FillToData()` est le même geste pour un hôte
  sans souris.
- **AutoComplete.** Dans une entrée, saisir le début d'un texte que la colonne contient déjà dans les cellules au-dessus
  et en dessous, sans trou, affiche la suite sélectionnée après le curseur quand c'est la seule correspondance ; continuer
  à taper la remplace, Retour arrière l'enlève et Entrée ou Tab écrit le texte entier. Un début qui correspond à
  plusieurs textes, et un nombre, ne propose rien.
- **La barre d'état lit les valeurs.** Une cellule compte comme un nombre quand sa valeur est un nombre ou une date, donc
  `1,000` ajoute mille sur une page `en-US` et `7,01` y est du texte.

L'affichage d'un nombre (un format, une devise) n'est pas dans cette version : `R$ 10` et `$10` restent du texte
jusqu'à l'arrivée des formats de [#988](https://github.com/eQuantic/equantic-ui/issues/988).

Portée : formules seulement par le paquet facultatif [Formulas](Formulas-fr), pas de mise en forme par cellule, pas de fusions, pas de volets
figés ; l'éditeur ne coupe pas une ligne au bord de la vue avant l'arrivée des lignes à renvoi. Les suites de contrôleur, d'édition et de composant mènent la grille à travers l'hôte ; le
jumeau transpilé joue les mêmes mouvements sous vitest, plus des spécifications de surface web avec
de vrais événements DOM.

### Un calculateur à vous calcule une étape

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="void Recalculate(SheetRecalculation step)" src="src/eQuantic.UI.Sheet" -->

`Evaluate` et `Dependents` ne sont plus qu'un membre, `Recalculate(step)`. Le document l'appelle une fois par étape, et le
calculateur remet chaque valeur avec `step.Hold(cell, value)` : celle des cellules que l'étape a écrites encore sans valeur
(`step.Written`, `step.Owed(cell)`) et celle de chaque cellule dont la valeur en suit une, chacune après celles qu'elle lit.
`step.Now` est le moment de l'étape. Ce qu'il remplace, côte à côte, est sur
[Upgrading](Upgrading#a-calculator-of-your-own-computes-a-step-in-recalculate).

### Une date ou une heure dans les formes qu'Excel lit

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class SheetMomentReader" src="src/eQuantic.UI.Sheet" -->

Une cellule, un critère et une fonction qui reçoit un texte lisent une date ou une heure comme Excel, dans l'ordre de la
culture, avec les noms de ses mois et ses mots pour le matin et l'après-midi :

| saisi en `en-US` | contient |
|---|---|
| `1/31/2024`, `2024-01-31`, `31 Jan 2024`, `January 31, 2024` | le 31 janvier 2024 |
| `1/31/29`, `1/31/30` | le 31 janvier 2029, le 31 janvier 1930 |
| `Jan 2024`, `1/2024` | le 1er janvier 2024 |
| `1:30 PM`, `13:30` | une heure et demie de l'après-midi |
| `25:00`, `0:90` | vingt-cinq heures, une heure et demie |
| `January 31 2024`, `1:30PM`, `Wednesday, January 31, 2024` | le texte saisi : sans virgule, sans espace, avec le jour de la semaine |

Ce que la culture de la page écrit y est relu, avec ses caractères, ses marques et son horloge : `2024年1月31日` en japonais,
`31.1.2024 13.30` en finnois. Un code qui n'est pas une date, `A10-12`, est du texte.

Un mois et un nombre sont une année là où la culture écrit le jour avant le mois et le mois avant l'année, `janv. 24` en
`fr-FR`, et un jour dans toute autre, `Jan 24` en `en-US`. Une date saisie sans année est de l'année en cours à l'horloge de la machine.

### Copier une formule

*Depuis **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="public bool MoveRange" src="src/eQuantic.UI.Sheet" -->

Une copie met dans le presse-papiers ce que les cellules copiées affichent : une cellule avec `=A1` et A1 à 7 y met `7`, et
une feuille sans calculateur copie le texte des cellules tel qu'il a été saisi. La feuille se souvient aussi de ce qu'elle a
copié, si bien qu'un collage dans la feuille écrit les formules avec leurs références relatives déplacées et les ancrées
conservées (`#REF!` hors de la grille), tandis que le texte collé depuis une autre application s'écrit tel qu'il a été
saisi. Voir [Formulas](Formulas-fr).

### Insérer, supprimer et copier à la taille d'Excel

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="public bool Insert(SheetAxis axis" src="src/eQuantic.UI.Sheet" -->

`SheetController.Insert` et `Delete` répondent s'ils ont fait quelque chose. Une insertion qui pousserait une cellule remplie
hors de la dernière ligne ou colonne de la feuille ne change rien et répond `false`, comme Excel la refuse, et
l'application le dit avec ses propres mots :

```csharp
var sheet = new SheetController(rows: 1_048_576, cols: 16_384);
var inserted = sheet.Insert(SheetAxis.Cols, at: 0); // false quand XFD contient quelque chose
```

Une suppression prend les lignes que la feuille possède, donc une bande qui dépasse la dernière s'y arrête. Annuler l'une ou
l'autre rend les cellules, les lignes et leurs tailles. Une feuille n'est jamais plus grande que celle d'Excel,
1 048 576 lignes sur 16 384 colonnes.

Une copie coûte ce que la sélection contient, quelle que soit la taille de la feuille. Une sélection qui atteint la dernière
ligne ou colonne, une colonne entière ou ⌘A, est écrite dans le presse-papiers jusqu'à sa dernière cellule utilisée, comme
Excel l'écrit, et un collage dans la même feuille couvre toujours toute la sélection et vide les cellules où tombent les
vides. Une cellule vide se copie comme une ligne vide, donc la coller efface une cellule. Une coupe est épuisée par son
premier collage, dans une feuille sans calculateur aussi.

## Sortable : des listes qu'un pointeur met en ordre

*Depuis **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="class Sortable" src="src/eQuantic.UI.Primitives" -->

Un `Sortable` est une liste dont un pointeur met les `SortableItem` en ordre le long de son `axis`, et les
listes qui partagent un `group` prennent les éléments les unes des autres, une liste vide comprise : les
colonnes d'un tableau. Les deux nœuds marquent leur enfant et n'ajoutent aucune boîte, si bien que la liste est
disposée comme vous l'avez écrite.

```csharp
Sortable(
    Column(gap: Space.S2, children: [.. cards.Select(card => SortableItem(Card(card), card.Id))]),
    id: "todo",
    onDropped: drop => SetState(() => Move(drop.Item, drop.To, drop.Index)),
    group: "board",
    onHovered: drop => SetState(() => _landing = drop),
    accepts: drop => !drop.Item.StartsWith("locked", StringComparison.Ordinal))
```

- **Le dépôt est à vous.** `onDropped` remet un `SortDrop` : l'id de l'élément, la liste qu'il a quittée
  (`From`), celle où il arrive (`To`) et la position qu'il y prend, comptée dans cette liste sans lui, si bien
  que le déplacer revient à « le retirer, l'insérer à `Index` ». Rien n'est réordonné dans votre dos ; le
  build suivant montre où il est allé.
- **Où il arriverait** est signalé pendant qu'un élément est porté (`onHovered`, `null` quand il sort), si bien
  que vous dessinez votre propre ligne ou espace à partir du thème. `accepts` est consulté d'abord, et une
  place qu'il refuse n'est ni proposée ni ne reçoit le dépôt. Une liste avec `nests: true` prend aussi un
  élément DANS un autre (la moitié centrale de sa boîte), que nomme `SortDrop.Into`.
- **Sur le web et sur Photon**, une souris prend un élément au-delà de 5 px, si bien qu'un appui qui ne se déplace pas
  l'appuie toujours, et un doigt après l'avoir tenu immobile 250 ms, si bien qu'un balayage fait toujours
  défiler. Une copie suit le pointeur et s'incline selon sa vitesse latérale (jusqu'à 12°, jamais quand le système demande moins de mouvement), l'élément est estompé sur place, le conteneur défilant sous le pointeur
  défile près de son bord, Échap le remet en place, et le clic par lequel finit un glisser n'atteint jamais
  l'élément.

- **Le clavier** trie de la même façon, depuis le focus de l'élément (une boîte sans focus propre devient un
  arrêt de Tab) : Espace le prend, les flèches le long de la liste le déplacent, les flèches transversales le
  portent à la liste voisine du groupe, Espace ou Entrée le déposent, et Échap, Tab ou un appui le remettent en
  place. Chaque étape est dite dans une région vivante polie, en nommant la liste par `label`, sur le web et sur
  Photon, et après le dépôt le clavier suit l'élément.
- **Les mots sont ceux de la liste.** Ce qu'entend un lecteur, ce sont les `announcements` de la liste : ceux du
  SDK, dans la langue du lecteur, sauf si vous passez les vôtres. Le texte de chaque étape a des trous numérotés,
  `{0}` le nom de l'élément, puis `{1}` sa position, `{2}` le nombre et `{3}` le nom de la liste, ou `{1}`
  l'élément dans lequel il tombe, et un texte peut omettre n'importe lequel. Un transport parle avec les mots de
  la liste d'où l'élément a été pris. Un élément y est nommé par son `name` quand il en a un, et sinon par ce
  qu'il contient : un en-tête qui contient un bouton « Sort by Amount » est `name: "Amount"`. Les `Instructions`
  décrivent chaque contrôle d'un élément, après ce qui le décrit déjà, donc qui lit entend les touches après le nom
  du contrôle, sur le web et sur Photon ; un champ dans un élément garde ses propres touches et n'en est pas décrit.

```csharp
Sortable(
    Column(gap: Space.S2, children: [.. cards.Select(card => SortableItem(Card(card), card.Id))]),
    id: "todo",
    onDropped: drop => SetState(() => Move(drop.Item, drop.To, drop.Index)),
    label: "To do",
    announcements: new SortAnnouncements(
        Instructions: "Space picks the card up, the arrows move it, Space drops it.",
        PickedUp: "{0} lifted from {3}.",
        Moved: "{0}: slot {1} of {2}.",
        MovedInto: "{0} on top of {1}.",
        Refused: "{0} cannot go there.",
        Dropped: "{0} placed in {3}, slot {1}.",
        DroppedInto: "{0} placed on {1}.",
        PutBack: "{0} is back where it was."))
```

- **L'aspect est celui du thème.** Un élément porté est estompé à sa place, et sa copie suit le pointeur sous une
  ombre, en s'inclinant avec sa vitesse. Un thème fixe cet aspect pour toutes les listes
  (`With(sortable: new SortableTheme { … })`), et une liste pose son propre `style` par-dessus, membre par membre :
  `LiftedOpacity` (0.4), `CopyOpacity` (0.92), `CopyElevation`, un niveau de l'échelle d'élévation du thème (4), et
  `MaxLean`, l'inclinaison maximale de la copie en degrés (12 ; 0 la garde droite). Un élément porté garde l'aspect
  de la liste d'où il a été pris, sur le web et sur Photon.

```csharp
ui.UseTheme(PhotonTheme.Instance.With(sortable: new SortableTheme { CopyElevation = 5, MaxLean = 6 }));

Sortable(
    Column(gap: Space.S2, children: [.. cards.Select(card => SortableItem(Card(card), card.Id))]),
    id: "done",
    onDropped: drop => SetState(() => Move(drop.Item, drop.To, drop.Index)),
    style: new SortableTheme { LiftedOpacity = 0.25f, MaxLean = 0 })
```

- **Profondeurs.** Une liste dont les éléments sont les lignes d'un arbre dit la profondeur de chacun : `indent` sur
  la liste, la distance en travers de son axe entre deux niveaux, et `depth` sur chaque élément, 0 en haut. Un
  élément emporte alors les éléments plus profonds qui le suivent, son sous-arbre, et une place entre deux éléments
  dit dans `SortDrop.Depth` à quelle profondeur il tombe, de celle de l'élément après la place à une de plus que
  celle de l'élément avant elle. Le pointeur la choisit par son déplacement en travers, un niveau par `indent` depuis
  celle de l'élément, et les flèches transversales pas à pas, ne passant à la liste voisine que lorsque la place
  n'offre aucune autre profondeur. Une profondeur que `accepts` refuse cède à la plus proche que la place permet, et
  un lecteur entend la position parmi les éléments de cette profondeur et le nom de l'élément qui les contient.
  `TreeView` est bâti ainsi.

```csharp
Sortable(
    Column(children: [.. rows.Select(row => SortableItem(Line(row), row.Id, depth: row.Depth))]),
    id: "outline",
    onDropped: drop => SetState(() => Move(drop.Item, drop.Index, drop.Depth)),
    nests: true,
    indent: 24)
```

Portée : sur Photon le clavier atteint un élément par un contrôle à lui (une boîte qui n'en a pas n'y est pas un
arrêt de Tab) ([#1599](https://github.com/eQuantic/equantic-ui/issues/1599)).

## DropZone : un bloc tombe là où on le lâche

*Depuis **0.2.0-preview.79***  <!-- eq:since 0.2.0-preview.79 symbol="class DropZone" src="src/eQuantic.UI.Primitives" -->

Une `DropZone` est une zone au-dessus de laquelle on porte un `DragItem` et où on le lâche là où la personne le
laisse : la semaine d'un agenda, où un événement passe à une autre heure et à un autre jour. Les zones qui partagent
un `group` prennent les éléments les unes des autres, une semaine d'une zone par jour. Les deux nœuds marquent leur
enfant et n'ajoutent aucune boîte, donc la grille est disposée comme vous l'avez écrite, un `Stack` qui tient ses
blocs dans des `Positioned`.

```csharp
DropZone(
    Stack(height: 480, children: [.. day.Events.Select(e => Positioned(DragItem(EventCard(e), e.Id, name: e.Title), top: e.Top, start: 0))]),
    id: day.Id,
    onDropped: drop => SetState(() => Move(drop.Item, drop.To, drop.Position.Y)),
    group: "week",
    step: new Size(0, 24),
    onHovered: drop => SetState(() => _landing = drop),
    accepts: drop => drop.To != "sunday",
    describes: drop => $"{drop.To}, {TimeAt(drop.Position.Y)}",
    label: day.Name)
```

- **Le dépôt est à vous.** `onDropped` remet un `ZoneDrop` : l'id de l'élément, la zone qu'il a quittée (`From`),
  celle où il tombe (`To`) et où dans celle-ci (`Position`) : le coin haut du début du bloc, mesuré depuis le haut
  de la zone et depuis le début de la lecture, donc un bloc saisi par le milieu tombe avec son haut là où son haut a
  été porté. Rien ne bouge dans votre dos ; le build suivant montre où il est allé. `Pointer` est l'endroit du
  pointeur dans les mêmes coordonnées, pour une zone de plusieurs colonnes qui choisit la colonne par le doigt.
- **Les pas sont à vous.** `step` est la taille d'un pas en largeur et en hauteur : une place y est ajustée sur chaque
  axe dont le pas dépasse 0, et gardée dans la zone, au dernier pas où le bloc tient encore. Un signalement a lieu
  chaque fois que la place ajustée change, une demi-heure et non un pixel.
- **Là où il tomberait** est signalé pendant qu'on porte un bloc (`onHovered`, `null` quand il sort), donc vous
  peignez la place depuis le thème. `accepts` est consulté d'abord, et une place qu'il refuse n'est ni offerte ni
  reçoit le dépôt : un jour fermé.
- **Sur le web et sur Photon**, une souris prend un bloc au-delà de 5 px, donc un clic qui ne se déplace pas ouvre
  toujours un bloc qui est un lien, et un doigt après l'avoir tenu immobile 250 ms, donc un balayage fait toujours
  défiler. Une copie suit le pointeur, le bloc est estompé à sa place, le défileur sous le pointeur défile près de son
  bord, Échap le remet, et le clic où finit un port n'atteint jamais le bloc. L'apparence est le `SortableTheme` du
  thème, comme celle d'un élément d'une liste triable.
- **Le clavier** porte un bloc depuis son focus (une boîte sans focus propre devient un arrêt de Tab) : Espace le
  prend, les flèches le déplacent d'un pas et, sur un axe dont le pas est 0 ou au-delà du bord de la zone, vers la
  zone la plus proche de son groupe dans ce sens, en passant les places que `accepts` refuse ; Entrée ou Espace le
  lâche, et Échap, Tab ou un appui le remettent.
- **Les mots sont ceux de l'app.** Chaque étape est dite par une région vivante polie dans les `announcements` de la
  zone, ceux du SDK dans la langue de qui lit sauf si vous donnez les vôtres : `{0}` est le nom du bloc, son `name`
  ou ce qu'il contient, et `{1}` la place, dans vos mots venus de `describes`, ou le `label` de la zone sans lui.
  Les `Instructions` décrivent chaque contrôle d'un bloc, comme celles d'un élément triable, sur le web et sur
  Photon.

Mettez le défileur autour de la zone, jamais dedans : une place se mesure dans la boîte de la zone elle-même, qui
bouge avec le défilement autour.

Portée : sur Photon le clavier atteint un bloc par un contrôle à lui (une boîte qui n'en a pas n'y est pas un arrêt
de Tab), comme l'élément d'une liste triable ([#1599](https://github.com/eQuantic/equantic-ui/issues/1599)).

## DataTable : des colonnes qu'une personne ordonne et dimensionne

*Depuis **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="OnColumnsReordered" src="src/eQuantic.UI.Components" -->

Un `DataTable` laisse une personne mettre ses colonnes dans l'ordre qu'elle veut et donner à une colonne la largeur
qu'elle veut, et vous le dit, comme il vous dit quel en-tête a été pressé pour trier. Vous gardez les deux, et le
build suivant les dessine.

```csharp
new DataTable(_columns, rows)
{
    ColumnOrder = _order,
    OnColumnsReordered = order => SetState(() => _order = order),
    OnColumnResized = (column, width) => SetState(() =>
        _columns[column] = _columns[column] with { Track = GridTrack.Fixed(width) }),
}
```

- **L'ordre est une liste de positions** dans `Columns`, dans l'ordre où elles sont dessinées ; nul, il les dessine
  comme elles ont été déclarées. Les cellules d'une ligne restent dans l'ordre déclaré et suivent leur colonne, et
  `SortColumn`, `OnSort` et `OnColumnResized` continuent de nommer une colonne par sa position déclarée. Un ordre qui
  oublie une colonne, ou en nomme une deux fois, dessine quand même chaque colonne une fois.
- **Déplacer une colonne.** Tant que `OnColumnsReordered` est défini, un en-tête se glisse avec un pointeur vers une
  autre place, ou se déplace au clavier : Espace le prend, les flèches le déplacent, Espace le dépose, et chaque
  étape est dite à un lecteur d'écran. Une ligne montre où il tombe, dans la `TableTheme.ColumnDropColor` du thème.
  Un en-tête qui trie trie toujours sur un clic qui ne se déplace pas et sur Entrée. Le tableau vous remet le nouvel
  ordre en entier.
- **Redimensionner une colonne.** Tant que `OnColumnResized` est défini, chaque colonne dont la piste est une largeur
  (`GridTrack.Fixed`) a une poignée au bord de son en-tête : faites-la glisser et la largeur suit le pointeur, ou
  donnez-lui le focus et les flèches la changent par pas de 16 dp. Une colonne reste entre sa `MinWidth` (64 dp) et
  sa `MaxWidth` (1024 dp). Une colonne dont le layout décide la largeur (`Flex`, `Auto`) n'a pas de poignée et prend
  ce que les autres laissent, une colonne flexible au moins sa `MinWidth`. Un lecteur d'écran entend la poignée comme un séparateur avec sa largeur, sur le web et
  sur Photon.

Une table qui sélectionne nomme les cases de sa colonne de sélection pour un lecteur d'écran, dans la culture de
l'application : « Select all rows » sur celle de l'en-tête, et « Select row 2 » sur celle d'une ligne, par sa
place parmi les lignes (en anglais, tant que l'application n'a pas ces mots en français). Elles ne dessinent
aucun mot à côté, donc elles sont nommées comme toute `Checkbox` qui n'en dessine aucun, par son `label` :
`Checkbox(value, onChanged, label: "J'accepte les conditions")`. *Depuis 0.3.0-preview.2*.

Portée : sur Photon un en-tête qui ne trie pas ne se déplace qu'avec un pointeur, faute de contrôle à lui
([#1599](https://github.com/eQuantic/equantic-ui/issues/1599)).

### Ce qui ne tient pas dans sa colonne est coupé

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="bool cut = true" src="src/eQuantic.UI.Components/DataTable.cs" -->

Une colonne garde la largeur qu'on lui a donnée, quoi que contiennent ses cellules, et une colonne flexible
(`GridTrack.Flex`) prend ce que les autres laissent, jusqu'à sa `MinWidth`. Ce qu'une cellule dessine au-delà du bord de
sa colonne est coupé là, un en-tête compris, sur le web et sur Photon : aucun texte ne passe par-dessus la colonne
suivante. Un montant plus large qu'une colonne alignée à la fin est coupé à la fin, donc ses premiers chiffres restent
visibles.

Ce qu'une cellule ouvre n'est pas coupé avec elle : un menu, une liste ou une infobulle se voit en entier au-dessus des
lignes, et l'anneau de focus d'un contrôle aussi. Les cases de la colonne de sélection gardent les 48 dp donnés à un
doigt, et celle de l'en-tête 44, là où le bord supérieur de la table l'arrête. Un contrôle à vous dans une cellule se
presse à l'intérieur de sa cellule.

Un nom se lit mieux terminé par des points de suspension que coupé au milieu d'une lettre. Donnez à la cellule un texte
d'une ligne, qui se raccourcit jusqu'à sa colonne :

```csharp
new DataRow(id, [Text(customer, TypeRole.BodyM, maxLines: 1), Text(total)])
```

### Un tableau plus large que sa place défile sur le côté

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="LeastWidth" src="src/eQuantic.UI.Components/DataTable.cs" -->

Un tableau n'est jamais plus étroit que ce dont ses colonnes ont besoin : la largeur de chaque colonne fixe, la `MinWidth`
de chacune des autres (64 dp si vous n'en dites pas une autre), la colonne de sélection et la bordure. Dans une place au
moins aussi large, il la remplit. Dans une place plus étroite, celle d'un téléphone ou d'un panneau latéral, il défile sur
le côté, les en-têtes et les lignes ensemble, sur le web et sur Photon. Vous n'écrivez rien pour cela, sinon la plus petite
largeur à laquelle une colonne se lit bien :

```csharp
new DataTable(
[
    new DataColumn("Customer", GridTrack.Flex(), MinWidth: 200),
    new DataColumn("Date", GridTrack.Fixed(120)),
    new DataColumn("Amount", GridTrack.Fixed(140), TextAlignment.End),
], rows)
```

Un doigt, un trackpad et le clavier le font défiler, et un contrôle au-delà du bord vient en vue quand Tab l'atteint. Ce que
le tableau montre quand il n'a pas de lignes (`Empty`) garde la largeur de la place. Une colonne flexible qui peut rétrécir
jusqu'à rien dit `MinWidth: 0`.

Portée : aucune colonne ne reste en place pendant que les autres défilent, celle de sélection comprise. Une `TableView`
épingle des colonnes ([TableView](TableView-fr)).
