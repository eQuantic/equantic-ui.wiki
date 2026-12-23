# Composants write-once (architecture partagée)

> 🌐 Cette page en : [English](WriteOnceComponents) · [Português](WriteOnceComponents-pt-BR) · [Español](WriteOnceComponents-es) · **Français** · [Deutsch](WriteOnceComponents-de)

La promesse centrale du récit multi-cible d'eQuantic.UI : **les composants sont écrits une seule fois, en C#, contre un vocabulaire abstrait, et réalisés selon la cible** : DOM + CSS sur le web, pixels GPU via [Photon](Photon-fr) en natif. Pas "deux API similaires", littéralement la même classe.

> Cette page est la vue d'ensemble de l'architecture ; le catalogue de composants vit sur la page
> [Composants](Components-fr), et la façon d'ÉCRIRE un arbre (des factories plutôt que `new`, y
> compris pour vos propres composants) sur [Surface déclarative](DeclarativeSurface-fr).

## Les couches

| Paquet | Rôle | Dépend de |
|---|---|---|
| `eQuantic.UI.Primitives` | La base partagée : couleurs, tokens de design, styles typés, **nœuds abstraits**, modèle de composants | rien (zéro) |
| `eQuantic.UI.Components` | La bibliothèque de composants write-once | Primitives, Code (le moteur de l'éditeur de code) |
| `eQuantic.UI.Web` | Réalisateur web : arbre abstrait → `HtmlElement`/DOM + CSS (SSR) + feuille de styles générée | Primitives seulement |
| `eQuantic.UI.Native.Components` | Réalisateur natif : arbre abstrait → display list Photon | Primitives, Engine, Framework |
| Runtime TS (`@equantic/runtime`) | Lowering côté client (hydratation) + modules de bibliothèque embarqués | rien |

## Le vocabulaire abstrait

Structure : `Box` (+`BoxStyle` : peinture, opacité, transform, aspect-ratio, diffs hover/focus), `Row`/`Column` (flex dont le gap est propriétaire + `Wrap`/`RunGap`), `Grid` (+`GridTrack`, le jumeau de CSS Grid), `Stack`/`Positioned` (ordre z + `Layer`), `AdaptiveNode` (classes de taille de fenêtre, zéro listener), `LayoutBuilder` (un enfant construit contre sa propre boîte), `CustomMultiChildLayout`/`CustomSingleChildLayout` (votre propre disposition, écrite en C#), `ScrollView` (+`Pinned`), `Overlay` (couche du viewport, drapeau `Modal`), `Anchored` (panneaux flottants : placements, scrim au tap extérieur, `MatchAnchorWidth`, `OpenOnHover`).
Contenu : `Text` (rôles typographiques), `TextEntry`, `Icon` (glyphes curés + n'importe quel glyphe d'un pack), `Image`, `Spinner`, [`Markdown`](Markdown-fr) (un document rendu comme le design system), [`Mermaid`](Mermaid-fr) (des diagrammes qu'il dessine lui-même).
Interaction et mouvement : `Pressable` (contrat de zone tactile ≥48dp sous un doigt, 24dp sous un pointeur), `Link` (de vraies ancres sur le web, la couture de navigation de l'hôte en natif), `DragDismiss` (le geste de la feuille), `LoopMotion`, `Presence` (mouvement d'entrée/sortie), `AnimatedBuilder` (un enfant construit à partir d'une valeur qui bouge), `Hero` (un élément qui vole entre deux écrans).
Plus les types valeur (`EdgeInsets`, `SizeValue` Hug/Fill/Fixed/WindowMinus, `CornerRadii`, `ColorToken` en paires clair/sombre, `StyleDiff`, `Transform2D`) et le modèle de composants (`StatelessComponent`, `StatefulComponent` + `SetState`, `ComponentContext` sans modes).

**Les styles n'ont pas de plan CSS.** Voir le moteur de styles atomique dans [DesignSystem](DesignSystem-fr) : chaque déclaration de style devient une classe atomique dédupliquée, identique octet pour octet entre le SSR (C#) et l'hydratation (TS).

### La parité de layout

*Depuis **0.2.0-preview.6***  <!-- eq:since 0.2.0-preview.6 symbol="?" note="layout parity predates the first tag; no single symbol pins it" -->

La parité de layout est un contrat : le moteur flex en C# (natif) et le flex CSS (web) implémentent la même spécification : `Flexible` répartit le reste par poids, le contrat de troncature (le texte se réduit jusqu'aux points de suspension avant de pousser ses voisins), stretch ne remplit que l'automatique.

### Panneaux responsives : `Flexible` avec une base

`Flexible(child, flex, basis, shrink)` est le triplet CSS `flex: grow shrink basis`. La **base** est
la taille contre laquelle un parent qui enveloppe casse ses lignes, et c'est elle qui rend un layout
responsive exprimable tout court :

```csharp
var panes = Row(gap: Space.S4, wrap: true, width: SizeValue.Fill, children: [
    Flexible(EditorPane(), flex: 1, basis: 440),
    Flexible(PreviewPane(), flex: 1, basis: 380),
]);
```

Assez large pour les deux bases, les panneaux partagent une ligne et se répartissent le reste par
poids. Trop étroit, chacun prend une ligne à lui **et grandit pour la remplir**, au lieu de rester à
440 avec le reste de la ligne vide. Cette seconde partie est une vraie passe, pas un effet de bord
du retour à la ligne : le reste va aux grandissants selon leur poids, une ligne qui déborde est
reprise aux rétrécissants pondérés par la base (comme CSS la met à l'échelle). La largeur minimale
d'un Flexible est zéro, comme le fait le `min-width: 0` du web, donc un Flexible qui rétrécit passe
sous ce dont son enfant a besoin et l'enfant le déborde, sur le web et sur Photon.

Une base de `0`, la valeur par défaut, est l'absence de base : un enfant pondéré n'apporte rien de
lui-même et est dimensionné purement par son poids, le comportement historique. `shrink: 0` refuse de rendre de la place, donc
une ligne qui ne tient pas enveloppe plutôt que de se serrer.

#### Un poids de zéro ne prend aucune part

*Depuis **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="A flex weight is zero or more" src="src/eQuantic.UI.Primitives" -->

`flex: 0` est un poids comme un autre, et il ne prend aucune part du reste : l'enfant garde sa base,
ou sa propre taille quand il n'en a pas. C'est le `flex: 0` de Flutter et le `flex-grow: 0` de CSS,
sur le web comme sur Photon. Une image qui commence à 540 et ne grandit jamais se tient à côté d'un
texte qui prend le reste :

```csharp
var story = Row(gap: Space.S6, wrap: true, width: SizeValue.Fill, children: [
    Flexible(Picture(), flex: 0, basis: 540),
    Flexible(Story(), flex: 1, basis: 380),
]);
```

Un poids, une base ou un shrink négatifs sont refusés là où ils sont écrits, avec une
`ArgumentOutOfRangeException`, au lieu d'être ramenés à un nombre que personne n'a écrit.

Un `Spacer` n'a pas d'enfant dont garder la taille, donc son poids est 1 ou plus, comme celui de
Flutter : `Spacer(0)` est refusé de la même façon, et un espace rigide est `Gap(dp)`.

### Construire un enfant contre sa propre boîte : `LayoutBuilder`, `BoxConstraints` et `ConstrainedBox`

*Depuis **0.2.0-preview.73***  <!-- eq:since 0.2.0-preview.73 symbol="class LayoutBuilder" src="src/eQuantic.UI.Primitives" -->

`AdaptiveNode` répond par la classe de taille de la FENÊTRE. Une carte large de trois colonnes dans une fenêtre large est aussi étroite qu'un téléphone, et la fenêtre ne peut pas le dire. `LayoutBuilder(builder)` est le nœud dont l'enfant est ce que `builder` répond pour les `BoxConstraints` de sa propre boîte :

```csharp
LayoutBuilder(constraints => constraints.MaxWidth >= 480
    ? Row(gap: Space.S4, children: [Flexible(Amount()), Flexible(Category())])
    : Column(gap: Space.S3, children: [Amount(), Category()]))
```

`BoxConstraints` est la place qu'une boîte peut prendre, la valeur de Flutter par le nom et par la forme : `MinWidth`, `MaxWidth`, `MinHeight` et `MaxHeight`, un maximum non borné étant `float.PositiveInfinity`. `new BoxConstraints()` est `BoxConstraints.Unbounded` (c'est une classe parce que la valeur par défaut d'un struct serait serrée à 0×0). Elle offre `Tight(size)`, `Loose(size)`, `IsTight`, `HasBoundedWidth`, `HasBoundedHeight`, `Biggest`, `Smallest`, `Constrain(size)`, `Enforce(parent)`, `Loosen()` et `Deflate(insets)`, et refuse un minimum négatif, infini ou NaN, ou un minimum au-dessus de son maximum, par une `ArgumentOutOfRangeException`.

La boîte remplit les deux axes, comme un `Box` dont `Width` et `Height` valent `Fill`. Le builder reçoit pour maximum la taille que le parent décide sur chaque axe, et un maximum non borné là où la taille de la boîte est laissée à ce qu'elle contient (une colonne qui calcule sa hauteur d'après ses enfants, l'axe d'un scroller). Les minimums sont zéro : le builder peut donc toujours recevoir une place plus étroite que celle de l'enfant qu'il a construit en dernier.

Sur Photon le builder s'exécute dans la passe de mise en page, comme celui de Flutter, et de nouveau seulement quand la place ou le nœud change ; il s'exécute aussi chaque fois que le composant qui le contient se reconstruit. Sur le web le serveur écrit la boîte VIDE, faute de boîte à mesurer. Après l'hydratation, le navigateur mesure la place donnée à la boîte, comme si elle était vide, construit l'enfant et reconstruit quand la place change. Les composants sous un builder ne reçoivent donc aucune donnée du serveur, et le serveur ne dessine rien dessous. Une décision qui doit être rendue par le serveur relève de la classe de taille de fenêtre, que sert `AdaptiveNode`. L'e-mail refuse un `LayoutBuilder`.

`ConstrainedBox(constraints, child)` est l'autre sens : il APPLIQUE des `BoxConstraints` que l'auteur détient. L'enfant reçoit la place du parent, au plus les maximums, et la boîte est au moins les minimums. Il construit un `Box` avec ces bornes, qui suivent CSS, où un maximum déclaré l'emporte sur l'étirement du parent : dans un emplacement qui s'étire plus que le maximum, la boîte a la largeur du maximum (l'`enforce` de Flutter garderait la largeur de l'emplacement).

```csharp
ConstrainedBox(BoxConstraints.Loose(new Size(320, 480)), child: Preview())
```

Employez `LayoutBuilder` quand l'enfant doit CHANGER avec la place qu'il reçoit. Employez `ConstrainedBox` quand la place est déjà connue et doit seulement être bornée. Employez `AdaptiveNode` quand le choix doit figurer dans la page qu'envoie le serveur.

### Une valeur qui s'anime : `AnimatedBuilder`

*Depuis **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class AnimatedBuilder" src="src/eQuantic.UI.Primitives" -->

Un anneau de progression dont l'arc suit la progression, un compteur qui roule jusqu'à son total : le dessin lui-même lit une valeur qui change avec le temps. `AnimatedBuilder(value, builder)` est le nœud dont l'enfant est ce que `builder` répond pour cette valeur, image par image, en route vers `value` :

```csharp
AnimatedBuilder(_progress, shown => Row(gap: Space.S3, cross: CrossAlign.Center, children: [
    Canvas(painter => DrawRing(painter, shown), width: 96, height: 96),
    Text($"{(int)(shown * 100)}%", TypeRole.Title),
]), motion: Motion.Enter, from: 0)
```

Le builder reçoit la valeur en mouvement vers `value`, sur la courbe et pendant la durée d'un `MotionSpec` (`motion:`, `Motion.State` par défaut). `from:` est la valeur avec laquelle le nœud arrive ; sans lui le nœud arrive à `value` et ne bouge que lorsqu'une construction ultérieure en remet une autre. `repeat:` accepte `AnimationRepeat.None`, `Restart` ou `Reverse`, pour une valeur qui boucle de `from` à `value`, comme un spinner. `onEnd:` est prévenu une fois quand une course arrive au repos, après l'image qui l'a dessinée ; une course qui se répète ne finit jamais.

Une construction qui remet un autre `value` part de là où se trouve la valeur, sur toute la durée du mouvement, de sorte qu'un anneau pressé deux fois ne saute jamais. Une construction qui remet le même `value` ne change rien, et le composant autour du nœud peut donc se reconstruire librement pendant que la valeur bouge. Une image reconstruit l'enfant du builder seul, jamais le composant qui contient le nœud. Le serveur dessine l'enfant pour la valeur d'arrivée, et le navigateur l'adopte et continue à partir de là. Avec Réduire les animations activé, la valeur est à `value` aussitôt, `from` est ignoré, une course qui se répète y reste et `onEnd` est prévenu à cette image.

Une valeur est un nombre. Tout le reste bouge par une progression de 0 à 1 que le builder transforme en ce qu'il dessine : la couleur, l'angle ou le tracé.

C'est le `TweenAnimationBuilder` de Flutter, sous le nom que cherche un développeur Flutter. Il n'y a pas de controller à créer, à piloter ni à libérer : le nœud garde la cible et le mouvement, et l'hôte tient la course, écrite une fois pour le web et pour Photon. Il n'y a pas non plus de paramètre `child:`. Flutter en passe un pour que la partie qui ne change pas ne soit pas reconstruite à chaque image, mais ici le builder se referme sur les nœuds que le composant a déjà construits, et une image ne construit jamais le composant.

`Simulation` (`X`, `Dx` et `IsDone` à un instant en secondes) et `CurveSimulation` (une durée sur une `Curve`, avec sa répétition) sont publiques, écrites une fois en C# et identiques sur les deux cibles, si bien qu'une app peut en exécuter une elle-même.

### Animer un enfant en boucle : `LoopMotion`

*Depuis **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="float phase = 0" src="src/eQuantic.UI.Primitives" -->

Un point en direct qui pulse, les points d'un indicateur de saisie, un reflet : l'enfant bouge tant qu'il est à l'écran, et rien ne doit le démarrer ni l'arrêter. `LoopMotion(child, effect, from, to, durationMs)` fait boucler son enfant selon un `LoopEffect` : `SlideX` le décale d'une fraction de sa propre largeur, `Scale` le met à l'échelle autour de son centre, et `Fade` règle l'opacité de tout le sous-arbre, composé comme un seul groupe. `from` et `to` sont dans l'unité de l'effet : `-0.35f` vaut 35 % de la largeur vers la gauche, `1` est l'enfant à sa taille, `0` est transparent.

```csharp
// Un anneau qui grandit et s'efface autour d'un point en direct : deux effets sont deux boucles, l'une dans l'autre.
Stack(align: Alignment.Center, children: [
    LoopMotion(LoopMotion(Ring(), LoopEffect.Scale, 1, 2.2f, 1600, Curve.Decelerate, hideAtRest: true),
        LoopEffect.Fade, 0.6f, 0, 1600, Curve.Decelerate, hideAtRest: true),
    Dot(),
])

// Trois points qui s'effacent à tour de rôle, à un tiers de période l'un de l'autre.
Row(gap: Space.S1, children: [
    LoopMotion(Dot(), LoopEffect.Fade, 0.3f, 1, 900, repeat: AnimationRepeat.Reverse),
    LoopMotion(Dot(), LoopEffect.Fade, 0.3f, 1, 900, repeat: AnimationRepeat.Reverse, phase: 1f / 3),
    LoopMotion(Dot(), LoopEffect.Fade, 0.3f, 1, 900, repeat: AnimationRepeat.Reverse, phase: 2f / 3),
])
```

`curve:` est la `Curve` sur laquelle chaque période avance, linéaire quand aucune n'est donnée. `repeat:` vaut `AnimationRepeat.Restart`, qui reprend chaque période depuis `from`, ou `Reverse`, qui revient ; une boucle ne s'arrête jamais, donc `None` est refusé. `phase:` fait passer des frères à tour de rôle : c'est l'avance d'une boucle sur sa période, au moins 0 et en dessous de 1. Deux effets à la fois sont deux boucles, l'une dans l'autre.

Avec Réduire les animations activé, une boucle dessine son enfant sans le décaler, sans le mettre à l'échelle et opaque, ou ne le dessine pas là où `hideAtRest: true` est fixé : l'anneau ci-dessus disparaît et le point reste.

Photon lit la valeur de la boucle dans la `CurveSimulation` qu'exécute un `AnimatedBuilder`, au temps de l'image. Le web la traduit en keyframes CSS que le navigateur exécute hors du thread principal, avec les points de contrôle de la courbe en `cubic-bezier()`, la phase en délai négatif et `Reverse` en `alternate`, si bien que les deux cibles dessinent la même courbe. Les boucles dessinées dans une même passe démarrent ensemble sur le web, et une boucle ajoutée plus tard y démarre sa propre horloge, comme toute animation CSS, tandis que Photon fait tourner toutes les boucles sur une seule horloge.

C'est ce que Flutter construit avec `ScaleTransition` et `FadeTransition` sur un `AnimationController` qui se répète, avec un `Interval` pour le décalage, et il n'y a aucun controller à créer ni à libérer.

### Un élément qui vole entre deux écrans : `Hero`

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class Hero" src="src/eQuantic.UI.Primitives" -->

Une photographie pressée dans une liste ouvre une page dont l'en-tête est la même photographie. Enveloppez les deux dans un `Hero` avec la même étiquette, et l'image vole de la boîte qu'elle a quittée à la boîte où elle arrive, au-dessus de tout le reste de l'écran :

```csharp
// la liste, à /gallery
Link($"/gallery/{piece.Id}", Hero($"photo-{piece.Id}", Thumbnail(piece)))

// la page qu'elle ouvre, à /gallery/7
Hero($"photo-{piece.Id}", Photograph(piece), path: FlightPath.Arc)
```

Les deux écrans n'ont pas à se connaître. Une navigation de page dans le navigateur la fait voler, en avant et en arrière, et il en va de même de tout build qui montre un autre écran à la place de celui-ci, sur le web et sur Photon. L'étiquette est un texte à vous, un seul Hero par écran pour chaque étiquette. Une étiquette présente d'un seul côté ne vole pas, et deux Heroes d'un écran avec la même étiquette non plus, avec un avis en développement qui nomme l'étiquette.

- `motion:` est la durée et la courbe d'un vol vers ce Hero. Sans elle, c'est celle du thème : [`IAppTheme.MotionRoles`](DesignSystem-fr#le-mouvement-dun-thème).
- `path:` est le chemin de la boîte. `FlightPath.Straight` est la valeur par défaut et `FlightPath.Arc` est l'arc de Material. Écrivez le vôtre avec `new FlightPath((begin, end, t) => …)`, qui répond un `Rect` et s'exécute dans le navigateur comme le C# que vous avez écrit.
- `shuttle:` construit ce qui vole, à chaque image. Il reçoit le `Progress`, le `Size` de la boîte en vol et les deux images, `From` et `To`. Sans lui, c'est l'image du Hero qui arrive qui vole, mise à la même échelle sur les deux axes pour couvrir la boîte et coupée à ses bords.
- `placeholder:` construit ce qui tient la place du Hero jusqu'à l'atterrissage. Il reçoit le `Size` de cette place et l'image de l'enfant. Sans lui, l'espace reste vide.

Un fondu enchaîné, sur un fond discret :

```csharp
Hero(tag, Photograph(piece),
    shuttle: flight => Stack(width: SizeValue.Fill, height: SizeValue.Fill, children: [
        Positioned(flight.From, top: 0, end: 0, bottom: 0, start: 0),
        Positioned(Box(new BoxStyle { Width = SizeValue.Fill, Height = SizeValue.Fill, Opacity = (float)flight.Progress },
            flight.To), top: 0, end: 0, bottom: 0, start: 0),
    ]),
    placeholder: _ => Box(new BoxStyle { Width = SizeValue.Fill, Height = SizeValue.Fill, Background = context.Theme.SurfaceSubtle }))
```

Pendant un vol, l'enfant qui arrive reste où il est, avec son état, sa taille, sa place dans l'ordre de lecture et ses pressions : seule son image est ailleurs. Une page qui défile ou qui bouge emmène le vol avec elle, puisque la destination est lue à chaque image. Une nouvelle navigation au milieu d'un vol fait repartir l'image d'où elle est, donc un retour pressé aussitôt la ramène sans saut. Un Hero dans un autre vole dans l'image de celui qui l'entoure, et seul quand celui-ci n'a pas de correspondant.

Un Hero qui reste à la même position de l'arbre est le même Hero, et ne vole pas où que sa boîte aille. Quand un composant montre l'un ou l'autre écran à la même place, donnez une `key` à chaque écran.

Avec Réduire les animations activé, rien ne vole : le Hero qui arrive apparaît en fondu à sa place, et aucun des deux builders n'est appelé. Un builder qui lève une exception est signalé comme tout composant qui échoue, et l'image vole sans lui.

C'est le `Hero` de Flutter, avec `path` pour `createRectTween`, `shuttle` pour `flightShuttleBuilder` et `placeholder` pour `placeholderBuilder`. Flutter vole entre deux routes de son `Navigator`. Ici il n'y a pas de navigator à interroger : tout build qui échange deux écrans vole.

### Disposer des enfants avec votre propre disposition : `CustomMultiChildLayout` et `CustomSingleChildLayout`

Une disposition que les autres nœuds n'ont pas, une grille masonry, un menu radial, une frise dont les cartes s'évitent, est un `CustomMultiChildLayout`. Chaque enfant est un `LayoutId(id, child)`, et la disposition est un `MultiChildLayoutDelegate` que vous écrivez en C#, avec les étapes et les noms de Flutter :

```csharp
sealed class Radial(float radius) : MultiChildLayoutDelegate
{
    public override void PerformLayout(Size size)
    {
        var count = 0;
        while (HasChild(count)) count++;
        var centre = new Point(size.Width / 2, size.Height / 2);
        for (var i = 0; i < count; i++)
        {
            var child = LayoutChild(i, BoxConstraints.Loose(size));
            var angle = 2 * MathF.PI * i / count - MathF.PI / 2;
            PositionChild(i, new Point(centre.X + radius * MathF.Cos(angle) - child.Width / 2,
                centre.Y + radius * MathF.Sin(angle) - child.Height / 2));
        }
    }
}

Box(new BoxStyle { Width = 240, Height = 240 }, CustomMultiChildLayout(new Radial(88),
    children: [.. actions.Select((action, i) => LayoutId(i, ActionButton(action)))]))
```

- `GetSize(constraints)` est la taille du nœud avant qu'aucun enfant soit disposé, la plus grande que la place permet par défaut. `PerformLayout(size)` y dispose les enfants.
- `LayoutChild(id, constraints)` mesure un enfant comme le contenu d'une boîte à ces bornes et répond sa taille : un enfant qui épouse son contenu a sa propre taille entre elles, et une contrainte serrée est sa taille exacte. `PositionChild(id, offset)` le place, depuis le coin supérieur gauche du nœud.
- Chaque enfant est disposé exactement une fois. Un enfant disposé deux fois, un id qu'aucun enfant ne porte, deux enfants au même id et un enfant laissé de côté sont refusés, chacun avec un message qui nomme l'id de l'enfant, le même sur le web et sur Photon, et un enfant qui n'est pas un `LayoutId` est refusé quand il est ajouté. `HasChild(id)` permet de traiter un enfant qui n'est pas toujours là.
- `Layout(constraints)` exécute les deux étapes et répond la taille. Redéfinissez-la à leur place quand la taille suit les enfants, ce que le délégué de Flutter ne peut pas faire : une grille masonry dispose ses tuiles, puis répond la hauteur de sa colonne la plus haute.

```csharp
public override Size Layout(BoxConstraints constraints)
{
    var width = (constraints.MaxWidth - gap * (columns - 1)) / columns;
    var heights = new float[columns];
    for (var i = 0; HasChild(i); i++)
    {
        var into = Shortest(heights);
        var child = LayoutChild(i, new BoxConstraints(width, width, 0, float.PositiveInfinity));
        PositionChild(i, new Point(into * (width + gap), heights[into]));
        heights[into] += child.Height + gap;
    }
    return new Size(constraints.MaxWidth, MathF.Max(0, heights.Max() - gap));
}
```

Le nœud prend sa place comme un `LayoutBuilder` la prend. Le délégué reçoit la taille que le parent décide sur chaque axe qu'il décide, et un maximum illimité là où la taille revient à ce que le nœud contient. Le nœud a la taille de la place sur un axe que décide le parent, et la taille qu'a répondue votre délégué sur un axe dimensionné par le contenu, qui doit alors être finie. Placez un menu radial dans une boîte à sa taille. Une grille masonry dans une colonne prend la largeur de la colonne et sa propre hauteur.

`CustomSingleChildLayout(delegate, child)` est la forme à un seul enfant, avec un `SingleChildLayoutDelegate` : `GetSize`, `GetConstraintsForChild` et `GetPositionForChild(size, childSize)`, avec les valeurs par défaut de Flutter (la plus grande que la place permet, la place elle-même, l'origine).

Sur Photon le délégué s'exécute dans la passe de disposition, comme celui de Flutter. Dans le navigateur votre délégué s'exécute en C# transpilé, juste après la disposition du navigateur lui-même. Le serveur écrit les enfants, donc leur contenu et leurs données de serveur sont dans la page, la boîte restant cachée jusqu'à ce que le navigateur les place. Le navigateur les dispose de nouveau chaque fois que la place ou la taille d'un enfant change. Un lecteur d'écran atteint les enfants dans leur ordre dans `children`, où que le délégué les place. L'e-mail refuse les deux nœuds.

## Comment la même classe atteint les deux cibles

**Natif** : `PhotonHost` déplie `Build()` en ligne pendant le layout et le réalisateur émet des commandes de dessin.

**Web, serveur (SSR)** : le `WebRealizer` abaisse l'arbre en `HtmlElement`s. Les couleurs deviennent `light-dark(#l, #d)` pour que le DOM reste sans mode (changer de thème = `color-scheme`). Une page dessinée avec l'échappatoire DOM (`HtmlElement`, dans `eQuantic.UI.Web`) peut embarquer des sous-arbres write-once via le pont `VisualNodeComponent`, et un `StatefulComponent` de Primitives portant `[Page]` est une **page complète** (le serveur fait le pont automatiquement).

**Web, client** : eqc (le compilateur C# vers JS) transpile les mêmes sources ; le lowering du runtime (`lowerVisualNode`) reflète le WebRealizer **règle pour règle**, et la parité d'hydratation est garantie par des chaînes de style identiques octet pour octet, épinglées de façon croisée et affirmées dans la suite C# comme dans celle en TS.

## Une panne, un sous-arbre

Chaque cible déplie un composant par la MÊME couture, et cette couture est une frontière : si
`Build` lève, le sous-arbre du composant en échec est remplacé par une surface contenue et tout ce
qui l'entoure continue de rendre. Une page qui n'a pas de parent pour la contenir porte la même
frontière sur sa propre couture de rendu, donc une page cassée est un panneau, jamais un document
blanc.

|                   | un throw sans frontière                 | avec la frontière                          |
| ----------------- | --------------------------------------- | ------------------------------------------ |
| Serveur (SSR)     | 500 pour toute la requête               | 200, panneau à la place du sous-arbre      |
| Navigateur        | le mount lève, la racine jamais écrite  | panneau, les voisins interactifs           |
| Fenêtre (Photon)  | aucune frame n'arrive                   | panneau, l'application continue de présenter |

Le panneau est construit avec le **vocabulaire**, c'est donc la même surface sur une page et dans
une fenêtre. En développement il nomme le composant et cite l'exception ; en production il dit
seulement qu'une section n'a pas pu être affichée, parce qu'un message d'exception est écrit pour
qui a écrit le code, et peut nommer un id, un chemin ou une requête. Dans les deux cas la panne
atteint le log de l'hôte via le `Report` du `ComponentBoundary` de l'arbre, un par arbre : le
serveur en garde un par requête, et un hôte Photon un pour sa fenêtre (`PhotonHost.Boundary`). Une
frontière qui ne fait qu'avaler échange un crash bruyant contre un crash silencieux. Depuis la
0.2.0-preview.49 chaque fenêtre Photon rapporte par défaut (votre logger si vous en avez un, stderr
sinon), et `PhotonApplication.ContainedReport`, défini avant `Run`, l'envoie ailleurs.

Rien n'est mémorisé. Un composant qui cesse de lever (une nouvelle tentative, de nouvelles props, un
hot reload) se construit simplement de nouveau à la passe suivante.

Le CONTRAT propre d'un composant n'est pas une panne au moment du rendu et n'a pas sa place ici :
énoncez-le là où l'erreur est écrite (`init => field = value.Count > 3 ? throw … : value`), pour que
l'auteur reçoive une exception à la ligne qui s'est trompée plutôt qu'un panneau rouge une fois par
frame.

### Un composant qui se construit lui-même

*Depuis **0.2.0-preview.55***  <!-- eq:since 0.2.0-preview.55 symbol="ExpandContained" src="src/eQuantic.UI.Primitives/Contracts/ComponentBoundary.cs" -->

Un composant dont le `Build` se renvoie lui-même, ou deux qui se renvoient l'un l'autre, est contenu
de la même manière. Chaque réalisateur déplie ce que `Build` a renvoyé, donc un cycle rentrerait dans
`Build` jusqu'au débordement de pile, et .NET ne laisse personne attraper une `StackOverflowException`
: la requête, la frame ou la fenêtre partiraient avec elle. La couture compte donc la profondeur
d'imbrication des composants, et au-delà de 64 elle traite le parcours comme un parcours sans fin : le
même panneau, la même entrée dans le `Contained` de la frontière, le même report. Un arbre fini
imbriqué plus profondément que cela est identique vu de l'intérieur, donc le panneau nomme ce qu'il a
observé (un composant qui construit encore des composants après 64 dépliages) plutôt que de l'appeler
un cycle.

Cela vaut aussi là où un hôte construit l'arbre avant de le dessiner, comme le serveur le fait pour
chaque page et le navigateur pour chaque rendu : un composant qui se construit lui-même, ou une boîte
autour de lui-même, n'y coûte que son propre sous-arbre et n'est signalé qu'une fois : le dessin suit les
positions que l'arbre a construites, sur le serveur et dans le navigateur comme dans une fenêtre, donc
une telle page n'emporte pas le processus du serveur et ne fige pas l'onglet du navigateur.

## La bibliothèque est fournie par le runtime

Les modules transpilés d'`eQuantic.UI.Components` sont livrés **avec le runtime, comme modules de son ensemble**, épinglés octet pour octet en CI contre la sortie vive d'eqc. `runtime.js` n'est que le noyau : une page importe un composant depuis l'entrée de l'ensemble que nomme le manifeste du runtime (`@equantic/runtime/<Entry>.js`), elle télécharge donc le module d'un composant quand son graphe de modules l'atteint, et jamais autrement. Les composants write-once écrits par l'utilisateur n'ont besoin d'aucun câblage : ils vivent dans l'application et passent par le scan de pages normal (eqc détecte les formes de composant de Primitives, y compris le stateful à `SetState` direct).

## Généré, jamais écrit à la main

Chaque valeur du design system côté client est **générée depuis la source C# unique** et épinglée octet pour octet :

- `PhotonCssGenerator` → la feuille de styles normative (custom properties, classes de rôle typographique, élévation, mouvement).
- `DesignSystemTsGenerator` → `design-system.generated.ts` (tokens, thème, table de tailles de Button).
- `IconTsGenerator` → `icons.generated.ts` (données de path des glyphes depuis l'`IconRegistry` en C#).

Voir [DesignSystem](DesignSystem-fr).

## La bibliothèque : une bibliothèque, écrite une fois

Il existe exactement UNE bibliothèque de composants. Boutons, cartes, champs, navigation, overlays,
listes, la `ListView` à recyclage, la grille `Spreadsheet`, l'éditeur de code. Le catalogue complet,
groupé et décrit, est sur la page [Composants](Components-fr).

Chaque composant est livré avec des pins du réalisateur web, des goldens natifs (clair+sombre), des fixtures transpilées et épinglées exécutées dans vitest, et le showroom vivant (`/` et `/shared` dans DefaultUIDashboard : SSR + identité d'hydratation + interaction vérifiées de bout en bout par la suite Playwright). Les systèmes livrés aux côtés de la bibliothèque : le système de mouvement par transition d'état (entrée/sortie de Presence), la pipeline de pointeur (hover, glisser-pour-fermer avec slop/cancel/glide), le compositeur de scroll (vrai épinglage, via `Pinned`) et les overlays ancrés.

## Un lien à l'intérieur d'une phrase

*Depuis **0.2.0-preview.13***  <!-- eq:since 0.2.0-preview.13 symbol="string? Destination { get; init; }" src="src/eQuantic.UI.Primitives" -->

`TextRun.Destination`, parce qu'un lien au milieu d'un paragraphe n'a nulle part ailleurs où vivre :

```csharp
new Text("", TypeRole.BodyM)
{
    Spans =
    [
        new TextRun("Read the "),
        new TextRun("getting started") { Destination = "/docs/start", Weight = FontWeight.SemiBold },
        new TextRun(" guide."),
    ],
}
```

Un `Link` autour du `Text` entier fait du paragraphe entier un seul lien. Une `Row` de `Text`s casse
entre les **runs** et non entre les mots, donc une phrase avec trois fragments de code enveloppe aux
fragments, et c'est précisément pourquoi l'emphase mixte doit être un seul `Text` avec des `Spans`
dès le départ. Entre ces deux, un lien en milieu de phrase serait inexprimable, et pour de la prose
cela fait la plupart des paragraphes.

Un run peut aussi avoir une TAILLE différente de la prose qui l'entoure : `StyleOverride` sur le run,
la même échappatoire qu'est `Text.StyleOverride`. Du code en ligne à 13.5 dans un paragraphe à 16 est
le cas, et le run garde la boîte de ligne du paragraphe : fixer sa propre line-height ouvrirait un
vide au-dessus et en dessous, ce qui est une ligne, pas un run. *Depuis 0.2.0-preview.15.*

Un `Text` n'est jamais en ligne de lui-même : sur le web c'est un bloc où qu'il se trouve, avec sa
propre boîte de ligne à la hauteur que dicte son style typographique (*depuis 0.2.0-preview.61*). En
span en ligne dans un `Box` avec du padding, il se posait sur la ligne de la boîte, dont le strut est
la police du corps de la page, et un label 10/15 dans une pilule sortait à 26.5px de haut là où ses
parties totalisent 21. En bloc il prend la largeur que son parent lui donne, comme le fait le `Text`
de Flutter sous une largeur contrainte, donc son alignement se lit sur cette largeur. Une phrase est
un `Text` avec des `Spans` : plusieurs `Text`s dans un `HtmlElement` prennent une ligne chacun.

La FORME est universelle : un `NSAttributedString` d'Apple porte un attribut `.link` sur une plage,
un `Spannable` d'Android porte un `URLSpan`. Un lien en ligne est un run avec un attribut partout, et
ne peut pas être un nœud séparé, parce qu'un nœud séparé est justement ce qui casse la ligne.

Le NOM découle de la même règle. Apple dit `link`, Android dit `URLSpan`, HTML dit `href`, donc
`href` est le mot d'une seule cible, et la couche abstraite ne parle la langue d'aucune cible
(`Pressable`, pas "Button"). C'est `Destination` sur `Link` comme sur `TextRun` : ce que la valeur
EST, c'est-à-dire une route ou une URL, dans un mot qu'aucune des trois cibles ne possède.

> **`Spans` est réalisé sur le web aujourd'hui.** Photon réalise `Link` (il collecte les régions de
> lien et les teste au clic, remettant la destination à la couture de navigation du shell) mais pas
> la destination par RUN, donc un paragraphe avec des liens en ligne s'y dessine comme son texte,
> sans lien. Ce qui manque, c'est le hit-test par run, pas le sens.

## La route sur laquelle se trouve une page

*Depuis **0.2.0-preview.13***  <!-- eq:since 0.2.0-preview.13 symbol="class RouteValues" -->

Une page sur `/docs/{slug}` lit le slug depuis son propre contexte :

```csharp
[Page("/docs/{slug}")]
public sealed class DocPage : StatelessComponent, IServerPrefetch
{
    private Doc? _doc;

    [ServerOnly]
    public async Task PrefetchAsync(IServiceProvider services, CancellationToken cancellationToken)
        => _doc = await services.GetRequiredService<IDocs>()
            .FindAsync(services.GetRequiredService<RouteValues>().Param("slug"), cancellationToken);

    public override VisualNode Build(ComponentContext context) =>
        Text(_doc?.Title ?? "Not found", TypeRole.Heading);
}
```

- `context.Route.Param("slug")` dans `Build`, `services.GetRequiredService<RouteValues>().Param("slug")`
  dans un prefetch (qui tourne avant qu'il y ait un contexte, et reçoit les services de la requête).
- Une navigation qui garde le type de page reconstruit les composants qui ont lu la route, et aucun autre.
- `context.Route.Query("page")` pour la query string.
- Jamais null ; un nom sans correspondance répond `null`.

`IHttpContextAccessor` marche aussi, et cela coûte à la page exactement ce qui la rend write-once : un
composant qui connaît ASP.NET est un composant qui ne peut pas tourner sur Photon. Lire un paramètre
de route est la chose la plus ordinaire que fait une page, et si la façon de le faire est spécifique
au web, alors "write-once" tient pour le visuel et pas pour la page.

La route est armée **avant** le prefetch, et c'est la partie qui compte : une page sur `/docs/{slug}`
charge *par* le slug, donc une route qui arrive après le prefetch arrive après la seule question à
laquelle elle était là pour répondre.

Par requête, sur un `AsyncLocal` comme toute autre valeur par requête, parce que le SSR rend des
requêtes concurrentes sur des instances partagées, et un slug gardé dans un champ remettrait le
document d'un visiteur à un autre.

## Entrer dans l'arbre, et en sortir

*Depuis **0.2.0-preview.13***  <!-- eq:since 0.2.0-preview.13 symbol="protected virtual void OnMount()" src="src/eQuantic.UI.Primitives" -->

```csharp
public sealed class LiveRates : StatefulComponent
{
    private IDisposable? _subscription;
    private NetworkState _network;

    protected override void OnMount() =>
        _subscription = _status.Subscribe(state => SetState(() => _network = state));

    protected override void OnUnmount() => _subscription?.Dispose();

    public override VisualNode Build(ComponentContext context) => …;
}
```

Un constructeur ne peut pas être l'endroit où charger un état stocké, s'abonner à un périphérique ou
lancer une requête : le build d'un parent fait des instances **neuves** à chaque fois et la position du composant garde
celle qui est retenue, donc tout ce qu'un constructeur démarre est démarré de nouveau pour une
instance qui est ensuite jetée. `OnMount` tourne une fois, sur l'instance qui reste.

`OnUnmount` est livré avec lui plutôt qu'après lui, parce que sans le second chaque mount est une
fuite.

Quatre choses à savoir :

- **Livré quand l'image se termine**, pas au milieu du build. Un hook qui tournerait dans le
  build tournerait pendant que son propre parent est encore en construction, donc un `SetState`
  depuis là muterait un arbre à moitié produit.
- **Le sortant se démonte avant que l'entrant ne se monte** : l'ordre qui permet à deux composants de
  partager une ressource exclusive à travers un échange.
- **Cela ne veut pas dire "les pixels existent".** Photon n'a pas de DOM dont lire la géométrie, donc
  un hook qui le promettrait ne pourrait pas être write-once. Cela veut dire : ce composant est dans
  l'arbre, son build est sur le point d'être montré, et un `SetState` d'ici planifie l'image
  suivante au lieu de se battre avec l'actuelle.
- **Une image montre ce qu'un `SetState` a dit.** Une image construit les composants qu'un
  `SetState` a marqués, donc un champ changé sans lui n'apparaît que quand autre chose reconstruit son
  composant, sur toute cible (*Depuis 0.2.0-preview.64* sur Photon).

Une RACINE de page n'a pas de parent pour la monter : sur Photon elle est une position comme les
autres et se monte quand la première image se termine, et sur le web la base la monte au
mount/hydrate.

## Shells adaptatifs

Les shells des modèles ([Premiers pas](GettingStarted-fr#partir-dune-forme-plutôt-que-dune-page-blanche)) changent de disposition avec la fenêtre, et c'est la thèse write-once appliquée au premier fichier d'une application.

Un modèle par facteur de forme renierait la thèse write-once dès le premier fichier qu'ouvre une
développeuse, donc c'est plutôt un CHOIX de `dotnet new` sur les deux modèles. La forme vit dans UN
seul fichier, `AppShell`, et rien d'autre ne la nomme : en natif, `Program.cs` dit
`UseRoot<AppShell>()` quel que soit votre choix ; sur le web un shell est un composant ordinaire que
chaque page compose, il a donc une factory générée comme n'importe quel autre et une page écrit
`AppShell("/", …)`. Changer de forme plus tard, c'est un fichier, jamais le point d'entrée.

Les moitiés adaptatives ne portent aucun listener : `AdaptiveNode` détient les deux arbres, le serveur
écrit les deux derrière des media queries (la bonne est à l'écran au premier affichage, avant que le
moindre JavaScript ne tourne) et, une fois la page hydratée, le navigateur garde celle qui tient dans
la fenêtre, comme Photon ne met en page que celle-là : un contrôle est une seule fois dans le
document, et la moitié que la fenêtre cache ne tourne pas (*Depuis 0.2.0-preview.71*). Une fenêtre
qui franchit le seuil dessine l'autre moitié. Comme une page servie MONTE encore les deux moitiés
pendant son hydratation, tout ce qui est placé dans les deux tourne deux fois, une instance de
composant à deux endroits ; chaque moitié construit donc ses propres nœuds, et un shell garde la page
et l'en-tête hors des moitiés et n'adapte que la navigation autour d'eux. La page est alors une seule
fois dans l'arbre, au même endroit à toutes les largeurs. Un écran qui doit se trouver dans les deux
moitiés garde son état entre elles avec une `GlobalKey`, comme le font les shells natifs `tabs` et
`drawer` (voir
[Composants write-once](WriteOnceComponents-fr#une-position-qui-se-déplace--globalkey)).

## Une position qui se déplace : `GlobalKey`

*Depuis **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="class GlobalKey" src="src/eQuantic.UI.Primitives" -->

```csharp
public sealed class AppShell : StatefulComponent
{
    private readonly GlobalKey _screen = new("screen");

    public override VisualNode Build(ComponentContext context)
    {
        var phone = Column(children: [new ActivityScreen { GlobalKey = _screen }]);
        var wide = Row(children: [NavigationRail(Destinations, 0), new ActivityScreen { GlobalKey = _screen }]);
        return AdaptiveNode(phone, expanded: wide);
    }
}
```

Un composant garde son état tant que le même type reste à la même position. Un écran construit dans les deux
moitiés d'un `AdaptiveNode` se trouve à deux positions, donc une fenêtre franchissant le seuil (un téléphone qui
passe en paysage) le recommence. Une `GlobalKey` en fait une seule position : placée sous un autre parent dans
le même frame, la position suit, avec tout composant à état qui se trouve dessous, et rien ne se démonte ni ne
se monte pour le déplacement. C'est la `GlobalKey` de Flutter, et elle fonctionne de la même façon sur Photon
et dans le navigateur.

- **L'identité, c'est l'instance.** Créez la clé une fois, dans un champ du composant qui construit l'arbre, et
  donnez la même instance au nœud à chaque build. Une clé créée dans `Build` est une nouvelle clé à chaque
  frame.
- **Une position à la fois.** Une clé placée à deux positions dans un même frame remplit les deux, en recommence
  une et le dit en développement. Une page servie qui détient toutes les moitiés d'un nœud adaptatif pendant
  son hydratation fait exception : la position de chaque moitié lui est propre tant que le navigateur n'en
  garde pas une.
- **Ce qui se déplace lit là où il atterrit.** Un composant sous la clé lit la valeur de l'`InheritedComponent`
  au-dessus de son nouvel emplacement, et reçoit `OnDependenciesChanged`.
- **Aucune clé n'est nécessaire entre deux moitiés d'un même type.** Quand les deux moitiés sont le même
  composant, celle qui est à l'écran garde sa position en franchissant le seuil, d'elle-même.

## Une valeur pour un sous-arbre

*Depuis **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="abstract class InheritedComponent" src="src/eQuantic.UI.Primitives" -->

```csharp
public sealed class Basket(int count, VisualNode child) : InheritedComponent(child)
{
    public int Count { get; } = count;

    protected override bool UpdateShouldNotify(InheritedComponent old) => ((Basket)old).Count != Count;
}

public sealed class BasketBadge : StatelessComponent
{
    public override VisualNode Build(ComponentContext context) =>
        Text($"{context.DependOn<Basket>()?.Count ?? 0}", TypeRole.BodyM);
}
```

Une page qui garde une valeur que tout son sous-arbre lit ne la fait pas passer par chaque
constructeur du chemin : elle place un `InheritedComponent` sur le sous-arbre, et un composant
n'importe où en dessous lit le plus proche avec `context.DependOn<T>()`. Quand la page construit de
nouveau et place une valeur dont `UpdateShouldNotify` répond true, les composants qui l'ont lue
construisent de nouveau dans la même frame, et le sous-arbre entre eux non. `context.Find<T>()` lit
une valeur une fois, et ne construit pas de nouveau quand elle change. Un `StatefulComponent` entend
le changement dans `OnDependenciesChanged()`, avant de construire.

- Gardez l'enfant de la valeur construit une fois (un champ de l'état de la page) : un enfant construit
  de nouveau à chaque build est un nouveau sous-arbre, et construit tout ce qu'il contient.
- Sur Photon un composant lit le thème, la densité et l'échelle du texte de la même manière, donc un
  changement de densité construit ce qui lit la densité, et rien d'autre.
- Sur le web et le serveur un composant les lit de la même manière, dans le navigateur aussi, et une
  navigation qui garde le type de page construit ce qui a lu la route (`context.Route`) et rien d'autre.
  Un e-mail est construit sans arbre, et ses recherches répondent null.
- `new Theme(value, child)` donne un autre thème à son sous-arbre : un composant en dessous lit ce thème dans
  `context.Theme`, un composant à côté lit celui de l'app, et un nouveau thème construit ce qui l'a lu.
  Les polices du texte en dessous suivent le thème du sous-arbre sur toutes les cibles, comme le dit la
  section suivante. La taille d'un rôle, la couleur par défaut d'un texte et une couleur qu'une cible
  choisit d'elle-même pour un nœud (le texte d'un champ, un curseur, l'ombre d'une élévation) suivent
  toujours le thème de l'app.

### Une section avec ses propres polices

*Depuis **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="EffectiveTypeStyle.Resolve(this eQuantic.UI.Primitives.TextEntry! entry, eQuantic.UI.Primitives.IAppTheme! theme, eQuantic.UI.Primitives.IAppTheme! faces)" src="src/eQuantic.UI.Primitives" -->

Une partie de l'écran qui se lit dans une autre typographie s'enveloppe dans un thème qui nomme les
siennes, `TextFamily` pour le texte et `MonoFamily` pour le code. Tout texte en dessous, son code et les
composants construits à l'intérieur (un `CodeBlock`, une `Spreadsheet`, les lignes d'une liste) se lisent
dans ces polices sur le web, sur Photon et dans un e-mail, et aucun composant ne reçoit une police en
argument. Un composant qui mesure du texte, un éditeur de code plaçant son caret, mesure dans la police
dans laquelle il dessine.

```csharp
public sealed class PricingTheme(IAppTheme inner) : IAppTheme
{
    public FontFamily? TextFamily => new("Fraunces");
    public FontFamily? MonoFamily => new("Victor Mono");
    // …the rest delegates to inner
}

// in a component's Build
new Theme(new PricingTheme(context.Theme),
    Column(gap: Space.S3, children: [
        Text("Pricing", TypeRole.Heading),
        Text("dotnet add package eQuantic.UI", TypeRole.Caption, mono: true)]))
```

- Un texte ou un rôle qui nomme une famille à lui la garde.
- Une famille qui livre des fichiers est déclarée par la page qui l'utilise : la nommer dans le thème de
  la section suffit, et une page qui n'atteint pas la section ne déclare rien.
- Le thème le plus proche gagne, donc une section dans une section se lit dans celle de l'intérieur. Un
  thème qui ne nomme pas de `TextFamily` fixe la police de la plateforme.
- Rien ne change là où une section nomme les polices de l'app elle-même : sa sortie est celle qu'elle
  avait sans le `Theme`.
- Un pont dessiné dans un thème qui lui est propre (`new VisualNodeComponent(node, brand)`) est une telle section sur
  le web, comme sur Photon : là où les polices de son thème diffèrent de celles de la page, sa racine les porte et son
  texte est composé et mesuré dans ces polices. Un pont sans thème propre est dessiné dans le thème de la page.

## Tester un arbre sans serveur

Un composant est une valeur, donc affirmer ce qu'il rend coûte un assert, pas un processus. Le
réalisateur web est public et les tests du framework lui-même utilisent exactement ceci :

```csharp
using eQuantic.UI.Primitives;
using eQuantic.UI.Web;

var html = HtmlRenderer.RenderNode(
    WebRealizer.Lower(new PriceTag(1999), PhotonTheme.Instance).Render());

html.Should().Contain("R$ 19,99");
```

Trois étapes, parce que chacune fait une chose : `Lower(node, theme)` réalise l'arbre, `.Render()`
transforme l'élément réalisé en `HtmlNode`, et `HtmlRenderer.RenderNode(...)` écrit ce nœud comme du
balisage. S'arrêter à `.Render()` vous donne le nœud, ce qui est utile quand l'assertion porte sur la
structure (`.Tag`, `.Attributes`) plutôt que sur le texte, ce que veulent la plupart des tests du
framework lui-même. Sans puits de styles, les styles restent en ligne, et c'est ce que vous voulez
dans un test : la forme en classe atomique est pour la page, et affirmer sur un hash de contenu c'est
affirmer sur un artefact de build.

Deux choses que cela apporte au-delà de la vitesse. Un test peut rendre le MÊME nœud pour les deux
réalisateurs et comparer ce que chacun en a fait, et c'est ainsi que le contrat de parité de layout
est tenu. Et un composant qui lève est attrapé par la frontière, donc un sous-arbre cassé fait
échouer son propre assert au lieu d'emporter la suite avec lui.
