# Composants

> 🌐 Cette page en : [English](Components) · [Português](Components-pt-BR) · [Español](Components-es) · **Français** · [Deutsch](Components-de)

La bibliothèque de composants (`eQuantic.UI.Components`) est **write-once** : chaque composant est
écrit une fois en C# contre le vocabulaire abstrait d'`eQuantic.UI.Primitives`, et réalisé selon la
cible, DOM + CSS sur le web, pixels GPU via [Photon](Photon-fr) en natif. Pas "deux API
similaires", littéralement la même classe. L'architecture (couches, réalisateurs, parité
d'hydratation) est documentée dans [Composants write-once](WriteOnceComponents-fr).

Cette page présente le modèle de composants et le catalogue. Ce que les composants partagent a sa
propre page :

- [Interaction et accessibilité](Interaction-fr) : le clavier, le focus, ce qu'entend un lecteur
  d'écran et le contenu qu'un composant reçoit.
- [Champs et styles](FieldsAndStyles-fr) : un champ pour chaque sorte de valeur, et un style à vous.
- [Listes et données](ListsAndData-fr) : des listes qui recyclent leurs lignes, des arbres, la feuille
  de calcul, trier, déposer et les tableaux.
- [Mise en page, liens et overlays](LayoutLinksAndOverlays-fr) : placer sur un coin, des grilles qui
  se répètent, ce qui est à l'écran, les liens, les overlays et les pages intégrées.

## Le modèle de composants

| Type | Description |
|------|-------------|
| `StatelessComponent` | Ne dépend que de ses propriétés. Surchargez `Build(ComponentContext)` pour renvoyer l'arbre. |
| `StatefulComponent` | Détient un état interne persistant ; `SetState` déclenche une reconstruction. |

Savoir si la personne a demandé moins de mouvement arrive à un composant de la même façon, comme `context.ReducedMotion` ([Un composant demande moins de mouvement](DesignSystem-fr#un-composant-demande-moins-de-mouvement)). Le mode dans lequel l'app dessine arrive de même, comme `context.AppMode`, pour les quelques composants qui le montrent ([Un composant montre le mode](DesignSystem-fr#un-composant-montre-le-mode)).

`ComponentContext` est la porte par laquelle passe tout ce qui dépend de la cible : le
thème, la [densité](DesignSystem-fr), la mesure de texte (`MeasureText`/`MonoAdvance`) et les
services de capacité pris par constructeur (`IThemeController`, `ITextClipboard`, les capacités de
l'appareil). Les composants écrivent des **tokens, jamais des couleurs résolues**, si bien qu'un
seul arbre construit se réalise en clair comme en sombre.

Les événements sont des propriétés typées (`OnPressed`, `OnChanged`, `OnSelectionChanged`, …) qui
portent des délégués C# ; le même gestionnaire tourne sur les deux cibles.

> La couche web bas niveau (`HtmlElement`, `ClassName`, `DynamicElement`) existe toujours pour les
> échappatoires propres au web. Voir [Styles](Styling-fr).

### Un composant lit la taille de texte de la personne

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="record TypeScale" src="src/eQuantic.UI.Primitives" -->

`context.TypeScale` est la taille de texte de la personne telle que le frame la déclare, un `TypeScale`. `context.TypeScale.Factor` est le facteur dont grandit le texte de corps, 1 au réglage par défaut de la plateforme. Une taille qu'un composant calcule à partir d'un style vient de `TypeStyle.ScaledSize` ou `ScaledLineHeight` à cette valeur, c'est donc la taille à laquelle le texte est dessiné ; multiplier par le facteur ignore le plafond d'un rôle, sa table et la courbe de la plateforme.

```csharp
public override VisualNode Build(ComponentContext context)
{
    // The line box the text below is drawn in, at the person's text size.
    var row = context.Theme.Type(TypeRole.BodyM).ScaledLineHeight(context.TypeScale);
    return Box(new BoxStyle { Height = row * 3 }, Text(Summary, TypeRole.BodyM, maxLines: 3));
}
```

C'est la réponse du système sur Photon, 1 sur le serveur et dans un email, et dans le navigateur 1 pendant qu'une page servie s'hydrate puis la réponse du navigateur, suivie tant que la page est ouverte. Le texte lui-même n'a besoin de rien de cela : il est mis à la taille de la personne sans qu'aucun composant ne lise quoi que ce soit.

## Un composant peut s'écrire sur une base à vous

La base d'un composant n'a pas à être `StatelessComponent` ou `StatefulComponent` directement. Une
base à vous (qui détient un cadre partagé, un padding partagé, un prefetch que plusieurs pages
répètent) est une chose ordinaire à écrire, et tout ce que la sous-classe déclare passe dans son
jumeau : constructeurs, champs, propriétés, méthodes d'instance, méthodes statiques et stubs de
`[ServerAction]`.

```csharp
public abstract class CardBase : StatelessComponent
{
    protected VisualNode Frame(VisualNode child) =>
        Box(new BoxStyle { Padding = EdgeInsets.All(Space.S4) }, child);
}

public sealed class Tile : CardBase
{
    public Tile(string caption) => Caption = caption;

    public string Caption { get; init; }

    public override VisualNode Build(ComponentContext context) => Frame(Text(Caption));
}
```

Deux cas de `Build`, et un lecteur rencontre les deux tout de suite :

- **L'enfant surcharge `Build`.** Son jumeau porte ce `build` et chaque membre que le corps atteint,
  les membres hérités compris.
- **L'enfant ne le fait pas, et hérite de celui de la base.** Son jumeau ne porte aucun `build`, et
  c'est la chaîne de prototypes qui répond : celui de la base est celui qui tourne.

Une base abstraite qui déclare des membres et aucun `Build` est émise avec ces membres, donc un
enfant qui l'appelle les y trouve.

Une base peut prendre des arguments et déclarer des membres que l'enfant implémente.
`: base(controller)` remet au constructeur de la base ce avec quoi l'enfant est construit, comme C#
le remet, et un membre que la base déclare `abstract`, son `Build` compris, reste abstrait dans son
jumeau pour que l'enfant l'implémente. Les vues du tableur, la grille et ses barres, partagent ainsi
leur cycle de vie, par `SheetView`. (*Depuis 0.3.0-preview.2*)

Ce qu'une base ne peut PAS porter, c'est un `[ServerAction]`. Le serveur enregistre une action sous
le nom du composant CONCRET (il saute les types abstraits et parcourt les méthodes héritées), donc
une action déclarée sur la base serait invoquée sous un id que rien ne sert, et la page recevrait
"action not found" sans aucune erreur d'aucun côté. `EQ2012` refuse la forme : déclarez l'action sur
le composant concret. Sur le composant lui-même, un `[ServerAction]` convient, qu'il soit stateful
ou stateless.

## Catalogue

Chaque composant ici est une classe de `eQuantic.UI.Components`, disponible dans tout fichier d'une
app sans aucun `using`. Le nom mène à la page de référence du composant : un exemple, chaque
propriété avec son type et sa valeur par défaut, ses états et ce qu'annonce un lecteur d'écran. Un
composant sans page de référence mène à la section qui l'enseigne.

### Actions et saisies

| Composant | À quoi il sert |
|-----------|----------------|
| [`Button`](https://ui.equantic.tech/docs/api-Button) | Une action, en dix variantes sémantiques et quatre tailles. |
| [`IconButton`](https://ui.equantic.tech/docs/api-IconButton) | Une action montrée par un seul glyphe, avec le nom qu'annonce le lecteur d'écran. |
| [`TextInput`](https://ui.equantic.tech/docs/api-TextInput) | Une ligne de texte, avec un titre au-dessus et une ligne d'aide ou d'erreur en dessous. |
| [`SearchField`](https://ui.equantic.tech/docs/api-SearchField) | Une recherche, avec Entrée pour l'envoyer à part de chaque frappe. |
| [`Checkbox`](https://ui.equantic.tech/docs/api-Checkbox) | Un oui ou un non, ou un état mixte pour un groupe. |
| [`Switch`](https://ui.equantic.tech/docs/api-Switch) | Un réglage qui s'applique dès qu'il bascule. |
| [`RadioGroup`](https://ui.equantic.tech/docs/api-RadioGroup) | Une option parmi deux à cinq, toutes visibles. |
| [`Select`](https://ui.equantic.tech/docs/api-Select) | Une option parmi beaucoup, dans une liste qui s'ouvre sous le champ. |
| [`SegmentedControl`](https://ui.equantic.tech/docs/api-SegmentedControl) | Un choix parmi deux à quatre dans une bande, qui filtre la vue courante. |
| [`Slider`](https://ui.equantic.tech/docs/api-Slider) | Une valeur approximative dans une plage, de 0 à 1 sauf indication contraire. |
| [`Stepper`](https://ui.equantic.tech/docs/api-Stepper) | Un nombre entier borné, un pas à la fois. |
| [`NumberInput`](FieldsAndStyles-fr#un-nombre-entier-avec-son-unité--numberinput) | Un nombre entier saisi avec son unité. |
| [`MoneyInput`](FieldsAndStyles-fr#largent--moneyinput-et-currency) | Un montant d'argent, dans une devise. |

```csharp
Column(gap: Space.S4, children:
[
    new TextInput(_email, v => SetState(() => _email = v), title: "Work email", kind: TextEntryKind.Email),
    new Select(["Personal", "Business"], _account, i => SetState(() => _account = i), title: "Account"),
    new Checkbox(_accepted, () => SetState(() => _accepted = !_accepted), title: "I accept the terms"),
    new Button("Create account", onPressed: CreateAccount) { Disabled = !_accepted },
])
```

### Surfaces et affichage

| Composant | À quoi il sert |
|-----------|----------------|
| [`Card`](https://ui.equantic.tech/docs/api-Card) | Une surface qui regroupe un enfant : surélevée, contourée ou remplie. |
| [`Divider`](https://ui.equantic.tech/docs/api-Divider) | Un filet entre des groupes de contenu. |
| [`Badge`](https://ui.equantic.tech/docs/api-Badge) | Un compte, ou un point qui marque seulement une présence. |
| [`Chip`](https://ui.equantic.tech/docs/api-Chip) | Une étiquette courte pour un filtre, une tag ou une entité, qu'on peut sélectionner ou retirer. |
| [`Avatar`](https://ui.equantic.tech/docs/api-Avatar) | Une personne : une photo, les initiales ou un glyphe neutre, avec un point de présence. |
| [`Banner`](https://ui.equantic.tech/docs/api-Banner) | Un message sur la page qui reste dans son flux, avec jusqu'à deux actions. |
| [`ProgressBar`](https://ui.equantic.tech/docs/api-ProgressBar) | La progression le long d'une piste, mesurée ou non. |
| [`EmptyState`](https://ui.equantic.tech/docs/api-EmptyState) | Ce qu'une collection montre quand elle est vide, et l'action qui la remplit. |
| [`Skeleton`](https://ui.equantic.tech/docs/api-EmptyState) | La forme d'un contenu encore en chargement. |

```csharp
new Card(Column(gap: Space.S3, children:
[
    Row(gap: Space.S3, cross: CrossAlign.Center, children:
    [
        Avatar("AB", name: "Ana Beatriz", status: PresenceStatus.Online),
        Text("Ana Beatriz", TypeRole.Title),
        new Chip("Admin", ChipKind.Tag),
    ]),
    new ProgressBar(0.6f) { Label = "Profile complete" },
]), CardKind.Outlined)
```

### Navigation

| Composant | À quoi il sert |
|-----------|----------------|
| [`AppBar`](https://ui.equantic.tech/docs/api-AppBar) | La barre en haut d'un écran : un titre, une action avant lui et d'autres après. |
| [`Tabs`](https://ui.equantic.tech/docs/api-Tabs) | Des vues sœurs dans un même écran. |
| [`BottomNavigation`](https://ui.equantic.tech/docs/api-BottomNavigation) | Trois à cinq destinations principales en bas d'un téléphone. |
| [`NavigationRail`](#les-mêmes-destinations-pour-toute-largeur-de-fenêtre) | Les mêmes destinations le long du bord de début d'une tablette. |
| [`Drawer`](https://ui.equantic.tech/docs/api-Drawer) | Des destinations dans un panneau latéral, pour plus qu'une barre ou un rail n'en contiennent. |
| [`Menu`](https://ui.equantic.tech/docs/api-Menu) | Une liste d'actions ancrée à un déclencheur. |
| [`Breadcrumb`](https://ui.equantic.tech/docs/api-Breadcrumb) | Le chemin de retour dans une hiérarchie, sur un écran large. |
| [`Pagination`](https://ui.equantic.tech/docs/api-Pagination) | Un long résultat, page par page. |
| [`PageIndicator`](https://ui.equantic.tech/docs/api-PageIndicator) | La position dans un carrousel ou un onboarding. |
| [`ListDetail`](#listdetail--une-liste-à-côté-dun-détail) | Une liste à côté d'un détail, un panneau à la fois sur un téléphone. |

```csharp
NavItem[] destinations =
[
    new(Icon(Icons.Mail), "Inbox"),
    new(Icon(Icons.Calendar), "Agenda"),
    new(Icon(Icons.Person), "Profile"),
];
return new AdaptiveNode(
    Column(children: [Screen(), new BottomNavigation(destinations, _tab, i => SetState(() => _tab = i))]),
    expanded: Row(children: [new NavigationRail(destinations, _tab, i => SetState(() => _tab = i)), Screen()]));
```

#### Les mêmes destinations pour toute largeur de fenêtre

*Depuis **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="class NavigationRail" src="src/eQuantic.UI.Components" -->

La barre et le rail sont les mêmes destinations pour deux largeurs de fenêtre : donnez une liste de
`NavItem` aux deux dans un `AdaptiveNode`, comme ci-dessus, et le shell suit la fenêtre, la barre en
bas sur un téléphone et le rail le long du bord de début sur une tablette, sans listener et sans
second état. La barre prend 3 à 5 destinations et le rail 3 à 7 ; au-delà, la réponse est un
`Drawer` sur les deux. Le titre, l'emplacement de début et les actions de l'app bar, et l'icône d'une
destination, sont des nœuds à vous, ni des chaînes ni des glyphes du catalogue ([La navigation
reçoit votre propre contenu](FieldsAndStyles-fr#la-navigation-reçoit-votre-propre-contenu)).

#### Où se placent les destinations du rail

*Depuis **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="TheRailsDestinationsSitWhereTheAppSays" src="tests/eQuantic.UI.Web.Tests" -->

Les destinations du rail se placent là où le dit son `Alignment` : en haut par défaut, là où
Material les met, ou au centre sous un en-tête.

#### ListDetail : une liste à côté d'un détail

*Depuis **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="class ListDetail" src="src/eQuantic.UI.Components" -->

`ListDetail` est la troisième forme, et le premier composant du catalogue qui est lui-même ADAPTATIF :
une liste à côté d'un détail sur une fenêtre large, un volet à la fois sur un téléphone.

L'application possède les DONNÉES : un builder pour la liste, et un autre pour le détail une fois
quelque chose choisi. Le composant possède la RÈGLE, qui est la part que chaque application était sur
le point d'écrire à nouveau, et aurait écrite deux fois, parce que les deux largeurs ressemblent à deux
écrans différents et n'en sont pas :

```csharp
ListDetail(
    list: () => Inbox.List(_selected, index => SetState(() => _selected = index)),
    detail: _selected is { } chosen ? () => Inbox.Detail(context.Theme, chosen) : null,
    onBack: () => SetState(() => _selected = null),
    listTitle: () => "Inbox",
    title: () => _selected is { } open ? Inbox.Items[open].Title : null,
    placeholder: EmptyState(Icon(Icons.Mail), "Pick a message",
        "Choose one on the left and it opens here."))
```

Un seul champ répond aux deux formes. Sur un téléphone, `Detail` à null est un LIEU : la liste est
l'écran, et retour dé-choisit ; au-delà de `TwoPaneFrom` (840dp, la classe Expanded de la
spécification) ce n'est qu'une absence, que `Placeholder` remplit. L'affordance de retour n'est
dessinée QUE sur le volet compact : en large, les deux volets sont visibles, et un contrôle qui vous
ramène à quelque chose que vous voyez déjà, c'est ainsi qu'un layout adaptatif se lit comme cassé.
`dotnet new equantic-native --shell list-detail` génère exactement l'appel ci-dessus.

Le détail compact répond à RETOUR : il lie Escape à `OnBack`, la touche avec laquelle un bureau ferme
une couche et celle à laquelle le shell Android de Photon envoie son geste de retour
([Photon](Photon-fr#le-retour-du-système)), donc sur un téléphone retour quitte le détail pour la liste,
et dans une fenêtre de navigateur étroite Escape fait de même. Rien d'autre ne la lie : en large les
deux volets sont à l'écran, et avec la liste à l'écran retour appartient au système, qui quitte
l'application.

Une limite honnête, à propos de l'échange du volet compact, qui est une navigation et pas seulement
une remise en page : le focus clavier reste où il était plutôt que de passer dans le volet qui est
arrivé (le vocabulaire n'a pas encore de "donne le focus à ce sous-arbre" neutre vis-à-vis de la
cible).

#### Les titres de ListDetail reçoivent votre propre contenu

*Depuis **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="Func<VisualNode?>? listTitle" src="src/eQuantic.UI.Components" -->

Le titre de la liste et celui du détail sont des builders comme les volets, `Func<VisualNode?>?`, parce que chacun est
dessiné dans les deux formes. Ce sont des arguments après `onBack`. Une chaîne se lit à travers la lambda, et tout nœud de l'application elle-même, un glyphe à côté des
mots ou un compteur, est le titre de la barre et son en-tête :

```csharp
ListDetail(
    list: () => Inbox.List(_selected, index => SetState(() => _selected = index)),
    detail: _selected is { } chosen ? () => Inbox.Detail(context.Theme, chosen) : null,
    onBack: () => SetState(() => _selected = null),
    listTitle: () => Row(gap: Space.S2, children: [Icon(Icons.Mail), Text("Inbox")]),
    title: () => _selected is { } open ? Inbox.Items[open].Title : null,
    placeholder: EmptyState(Icon(Icons.Mail), "Pick a message",
        "Choose one on the left and it opens here."))
```

Le builder du détail s'exécute aussi quand rien n'est choisi, pour le volet large qui montre le placeholder, il répond
donc aussi de ce cas, et un builder qui ne renvoie rien ne dessine aucune barre.

#### Un titre nomme l'écran

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="int headingLevel = 1" src="src/eQuantic.UI.Components" -->

Un écran a un seul titre de niveau 1, et une fenêtre large montre les deux barres. Le titre de la liste est au niveau 1
et celui du détail un niveau en dessous, si bien qu'un lecteur qui saute de titre en titre trouve « Inbox » et, dessous,
ce qui est ouvert. Sur un téléphone, le seul volet à l'écran a le titre de niveau 1, et le détail l'a aussi quand la
liste n'a pas de titre.

Sous une barre à vous qui nomme déjà l'écran, dites le niveau auquel la liste avec détail commence. Deux barres placées
côte à côte prennent le même argument :

```csharp
// sous AppBar("Mail") : le titre de la liste est un 2 et celui de l'élément ouvert un 3
ListDetail(list, detail, listTitle: () => "Inbox", title: () => open?.Title, headingLevel: 2)
// au-dessus d'un second volet, à côté de la barre qui nomme l'écran
AppBar("Message", headingLevel: 2)
```

`headingLevel` va de 1 à 6 et lève une exception pour tout autre nombre. Il ne change rien à ce qui est dessiné.
`SliverAppBar` le prend aussi.

### Overlays

| Composant | À quoi il sert |
|-----------|----------------|
| [`Dialog`](https://ui.equantic.tech/docs/api-Dialog) | Une décision qui interrompt, avec au plus deux actions. |
| [`BottomSheet`](https://ui.equantic.tech/docs/api-BottomSheet) | Une surface qui monte du bas et se ferme en la tirant vers le bas. |
| [`Toast`](https://ui.equantic.tech/docs/api-Toast) | Une courte confirmation de ce qui s'est passé, avec au plus une action. |
| [`Popover`](https://ui.equantic.tech/docs/api-Popover) | Une petite surface ancrée à son déclencheur, pour un contenu secondaire. |
| [`Tooltip`](https://ui.equantic.tech/docs/api-Tooltip) | Le nom d'un contrôle fait d'une seule icône, au survol ou sur un appui long, sans JavaScript. |

Un overlay est à l'écran tant que la page le construit, et disparaît quand elle cesse de le
construire : il n'y a aucun `Show()` à appeler ni rien à fermer.

```csharp
_confirming
    ? new Dialog("Delete card?", "Its automatic payments will stop.",
    [
        new DialogAction("Keep card", () => SetState(() => _confirming = false), Variant.Ghost),
        new DialogAction("Delete", DeleteCard, Variant.Destructive),
    ])
    : new Button("Delete card", Variant.Destructive, onPressed: () => SetState(() => _confirming = true))
```

### Listes et données

| Composant | À quoi il sert |
|-----------|----------------|
| [`List`](https://ui.equantic.tech/docs/api-List) et `ListItem` | Des lignes avec un titre, un sous-titre, et des emplacements avant et après. |
| [`ListView`](https://ui.equantic.tech/docs/api-ListView) | Une liste qui ne construit que les lignes à l'écran, pour des milliers d'entre elles. |
| [`Accordion`](https://ui.equantic.tech/docs/api-Accordion) | Des lignes qui s'ouvrent pour en montrer plus. |
| [`Table`](https://ui.equantic.tech/docs/api-Table) | Des lignes et des colonnes de valeurs simples. |
| [`DataTable`](https://ui.equantic.tech/docs/api-Table) | Un tableau que la personne trie, sélectionne et redimensionne. |
| [`TableView`](TableView-fr) | Une fenêtre sur une grille à deux axes. |
| [`TreeView`](ListsAndData-fr#treeview--un-arbre-que-parcourt-le-clavier) | Un arbre qui se charge à mesure qu'il s'ouvre. |
| [`Spreadsheet`](ListsAndData-fr#spreadsheet--la-grille-éditable) | Une grille de cellules modifiable, avec des formules. |

```csharp
ListView(count: _messages.Count, itemExtent: 68, itemBuilder: i =>
    ListItem(_messages[i].From, _messages[i].Subject, onPressed: () => Open(i),
        leading: Avatar(_messages[i].From)),
    height: SizeValue.Fill)
```

Une limite, nommée parce que c'est un manque et non un choix : une liste sélectionnable reste une
suite d'arrêts de Tab séparés, et non un seul arrêt avec ↑/↓ et Espace. C'est pourquoi
`ListItem.Selected` déclare `aria-current="page"`, une destination de navigation, et non
`aria-selected` dans une `listbox`, qui demanderait l'arrêt unique que la `List` ne donne pas encore.

#### La hauteur d'une ligne et son séparateur

*Depuis **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="class ListHandoffFidelityTests" src="tests/eQuantic.UI.Web.Tests" -->

Une ligne mesure 52, 68 ou 88 de haut pour une, deux et trois lignes (`subtitleLines: 2` demande la
troisième, pour qu'un sous-titre de réglage puisse tenir une deuxième phrase), et la `List` décale
chaque séparateur jusqu'à l'endroit où la ligne du dessus commence son texte, pour que le filet ne
coupe jamais une icône. Elle le lit dans l'emplacement : une `Icon` porte sa taille et un `Avatar` son
palier, et seul un emplacement que l'app a construit elle-même déclare un `LeadingWidth`.

### Tactile

| Composant | À quoi il sert |
|-----------|----------------|
| [`PullToRefresh`](https://ui.equantic.tech/docs/api-PullToRefresh) | Une liste qu'on actualise en la tirant au-delà de son début. |
| [`SwipeableRow`](https://ui.equantic.tech/docs/api-SwipeableRow) | Une action révélée en balayant une ligne. |

```csharp
new PullToRefresh(Inbox(), onRefresh: () => _ = ReloadAsync()) { Refreshing = _loading }
```

### Code

| Composant | À quoi il sert |
|-----------|----------------|
| [`CodeBlock`](https://ui.equantic.tech/docs/api-CodeBlock) | Du code coloré que le lecteur peut copier. |
| [`CodeEditor`](CodeEditor-fr) | Du code que la personne modifie : curseur, sélection, clavier et complétion. |

```csharp
new CodeBlock(_source, "csharp") { Caption = "Program.cs", ShowLineNumbers = true }
```

## Voir aussi

- [Interaction et accessibilité](Interaction-fr)
- [Champs et styles](FieldsAndStyles-fr)
- [Listes et données](ListsAndData-fr)
- [Mise en page, liens et overlays](LayoutLinksAndOverlays-fr)
- [Composants write-once](WriteOnceComponents-fr) : l'architecture partagée sur laquelle roulent ces composants
- [Design System](DesignSystem-fr) : tokens, densité, theming, le moteur de styles atomique
- [Éditeur de code](CodeEditor-fr) : le modèle de l'éditeur, `CodeBlock` et `CodeEditor`
- [Intégration serveur](ServerIntegration-fr) : SSR, SEO et configuration serveur
