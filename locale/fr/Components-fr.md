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

`ComponentContext` est la porte sans modes par laquelle passe tout ce qui dépend de la cible : le
thème, la [densité](DesignSystem-fr), la mesure de texte (`MeasureText`/`MonoAdvance`) et les
services de capacité pris par constructeur (`IThemeController`, `ITextClipboard`, les capacités de
l'appareil). Les composants écrivent des **tokens, jamais des couleurs résolues**, si bien qu'un
seul arbre construit se réalise en clair comme en sombre.

Les événements sont des propriétés typées (`OnPressed`, `OnChanged`, `OnSelectionChanged`, …) qui
portent des délégués C# ; le même gestionnaire tourne sur les deux cibles.

> La couche web bas niveau (`HtmlElement`, `ClassName`, `DynamicElement`) existe toujours pour les
> échappatoires propres au web. Voir [Styles](Styling-fr).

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

Ce qu'une base ne peut PAS porter, c'est un `[ServerAction]`. Le serveur enregistre une action sous
le nom du composant CONCRET (il saute les types abstraits et parcourt les méthodes héritées), donc
une action déclarée sur la base serait invoquée sous un id que rien ne sert, et la page recevrait
"action not found" sans aucune erreur d'aucun côté. `EQ2012` refuse la forme : déclarez l'action sur
le composant concret. Sur le composant lui-même, un `[ServerAction]` convient, qu'il soit stateful
ou stateless.

## Catalogue

**Actions et saisies** : `Button`, `IconButton`, `TextInput`, `SearchField`, `Checkbox`, `Switch`,
`RadioGroup`, `Select`, `Slider`, `Stepper`, `NumberInput`, `MoneyInput`, `SegmentedControl`.

**Surfaces et affichage** : `Card`, `Divider`, `Badge`, `Chip`, `Avatar`, `Banner`, `ProgressBar`,
`EmptyState`, `Skeleton`.

**Navigation** : `Tabs`, `AppBar`, `BottomNavigation`, `NavigationRail`, `Breadcrumb`, `Pagination`,
`PageIndicator`, `Menu`, `Drawer`. La barre et le rail sont les MÊMES destinations pour deux largeurs
de fenêtre : remettez une liste de `NavItem` aux deux dans un `AdaptiveNode` et le shell suit la
fenêtre, barre sous un téléphone et rail le long du bord initial d'une tablette, sans listener et
sans second état. La barre prend 3 à 5 destinations, le rail 3 à 7 (il est plus haut qu'une barre
n'est large) ; au-delà, la réponse est un `Drawer` dans les deux cas. Le titre, le slot `leading` et les actions de la barre, et l'icône d'une destination, sont des nœuds, pas des chaînes ni des glyphes du catalogue ([La navigation reçoit votre propre contenu](FieldsAndStyles-fr#la-navigation-reçoit-votre-propre-contenu)).

*Depuis **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="class NavigationRail" src="src/eQuantic.UI.Components" -->

La barre et le rail partagent le MODÈLE de destination et non leurs métriques : le handoff donne à
chacun les siennes (B4 : une pilule 56×26, un glyphe Md 24, un libellé 11/700 ; C16 : une pilule
52×30 dans une cellule 80×56, Dense 20, un Caption 12 qui passe à 700 quand il est sélectionné, et
une bordure de 1dp sur le bord final). Le rail avait été construit à partir de la barre, c'était donc
la barre mise sur le côté, et trois shells dessinaient le bord qu'il peint désormais lui-même.

*Depuis **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="class NavigationHandoffFidelityTests" src="tests/eQuantic.UI.Web.Tests" -->

Les destinations du rail se placent là où `Alignment` le dit (en haut par défaut, comme Material,
centrées sous un en-tête). Il prend le `MainAlign` du vocabulaire lui-même plutôt qu'un enum en forme
de rail, et il a attendu une tranche du transpileur, pas une tranche de design : un composant qui
transmet sa propriété d'enum vers un emplacement du vocabulaire avait besoin que cette propriété
atteigne le jumeau comme une UNION et non comme une simple chaîne.

*Depuis **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="TheRailsDestinationsSitWhereTheAppSays" src="tests/eQuantic.UI.Web.Tests" -->

`ListDetail` est la troisième forme, et le premier composant du catalogue qui est lui-même ADAPTATIF :
une liste à côté d'un détail sur une fenêtre large, un volet à la fois sur un téléphone.

*Depuis **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="class ListDetail" src="src/eQuantic.UI.Components" -->

L'application possède les DONNÉES : un builder pour la liste, et un autre pour le détail une fois
quelque chose choisi. Le composant possède la RÈGLE, qui est la part que chaque application était sur
le point d'écrire à nouveau, et aurait écrite deux fois, parce que les deux largeurs ressemblent à deux
écrans différents et n'en sont pas :

```csharp
new ListDetail(
    list: () => Inbox.List(_selected, index => SetState(() => _selected = index)),
    detail: _selected is { } chosen ? () => Inbox.Detail(context.Theme, chosen) : null,
    onBack: () => SetState(() => _selected = null))
{
    ListTitle = "Inbox",
    Title = _selected is { } open ? Inbox.Items[open].Title : null,
    Placeholder = EmptyState(Icon(Icons.Mail), "Pick a message",
        "Choose one on the left and it opens here."),
}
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

**Overlays** : `Dialog`, `Toast`, `BottomSheet` (glisser pour fermer), `Popover`, `Tooltip` (révélé
au survol, pointeur seulement, zéro JS).

**Listes et données** : `List`/`ListItem`, `ListView` (à recyclage, plus bas), `Accordion`, `Table`,
`DataTable`, [`TableView`](TableView-fr) (une fenêtre sur une grille à deux axes), `Spreadsheet`
(plus bas), `TreeView` (un arbre qui se charge à mesure qu'il s'ouvre, plus bas).

Une rangée mesure 52 / 68 / 88 de haut pour une, deux et trois lignes (`SubtitleLines = 2` demande la
troisième, qui existe pour qu'un sous-titre de réglage puisse prendre une seconde phrase), et la
`List` rentre chaque séparateur jusqu'à l'endroit où la rangée AU-DESSUS commence son texte,
16 + leading + gap, si bien qu'un filet ne coupe jamais une icône. Elle le déduit de l'emplacement :
une `Icon` porte sa taille et un `Avatar` son palier, et seul un emplacement que l'application a
construit elle-même doit énoncer une `LeadingWidth`.

*Depuis **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="class ListHandoffFidelityTests" src="tests/eQuantic.UI.Web.Tests" -->

Une limite, nommée parce que c'est un manque et non une préférence : une liste SÉLECTIONNABLE reste
une rangée d'arrêts de tabulation individuels, pas un arrêt avec ↑/↓ et Espace. `ListItem.Selected`
énonce donc `aria-current="page"` (une destination de navigation) et non `aria-selected` sur une
`listbox` : l'arrêt itinérant appartient au conteneur, et jusqu'à ce que `List` le compose, une
rangée `option` quitterait l'ordre de tabulation sans rien pour l'y remettre.

**Interaction tactile** : `PullToRefresh`, `SwipeableRow`. Une rangée qui reste ouverte conserve le
transform que sa propre boîte dessine, celui de son survol compris : le décalage est le `translate`
individuel que le navigateur applique en même temps que `transform`, comme Photon compose les deux,
et un glissement qui s'arrête avant l'ouverture revient en douceur (*depuis 0.2.0-preview.61*).

**Code** : `CodeBlock` (lecture seule) et `CodeEditor` (caret, sélection, clavier). Le modèle complet
et les deux surfaces sont documentés sur la page [Éditeur de code](CodeEditor-fr).

Chaque composant est livré avec des pins du réalisateur web, des images golden natives (clair +
sombre), des fixtures transpilées et épinglées exécutées dans vitest, et le showroom vivant (`/` et
`/shared` dans DefaultUIDashboard : SSR + identité d'hydratation + interaction vérifiées de bout en
bout par la suite Playwright). Les systèmes livrés aux côtés de la bibliothèque : le système de
mouvement par transition d'état (entrée/sortie de Presence), la pipeline de pointeur (survol,
glisser-pour-fermer avec slop/cancel/glide), le compositeur de scroll (vrai épinglage par `Pinned`),
les overlays ancrés, et la gestion du focus modal (plus bas).

## Voir aussi

- [Interaction et accessibilité](Interaction-fr)
- [Champs et styles](FieldsAndStyles-fr)
- [Listes et données](ListsAndData-fr)
- [Mise en page, liens et overlays](LayoutLinksAndOverlays-fr)
- [Composants write-once](WriteOnceComponents-fr) : l'architecture partagée sur laquelle roulent ces composants
- [Design System](DesignSystem-fr) : tokens, densité, theming, le moteur de styles atomique
- [Éditeur de code](CodeEditor-fr) : le modèle de l'éditeur, `CodeBlock` et `CodeEditor`
- [Intégration serveur](ServerIntegration-fr) : SSR, SEO et configuration serveur
