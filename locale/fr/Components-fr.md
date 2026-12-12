# Composants

> 🌐 Cette page en : [English](Components) · [Português](Components-pt-BR) · [Español](Components-es) · **Français** · [Deutsch](Components-de)

La bibliothèque de composants (`eQuantic.UI.Components`) est **write-once** : chaque composant est
écrit une fois en C# contre le vocabulaire abstrait d'`eQuantic.UI.Primitives`, et réalisé selon la
cible, DOM + CSS sur le web, pixels GPU via [Photon](Photon-fr) en natif. Pas "deux API
similaires", littéralement la même classe. L'architecture (couches, réalisateurs, parité
d'hydratation) est documentée dans [Composants write-once](WriteOnceComponents-fr).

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
n'est large) ; au-delà, la réponse est un `Drawer` dans les deux cas. Le titre, le slot `leading` et les actions de la barre, et l'icône d'une destination, sont des nœuds, pas des chaînes ni des glyphes du catalogue ([La navigation reçoit votre propre contenu](#la-navigation-reçoit-votre-propre-contenu)).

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

## Le contrat d'interaction

Le contrat d'interaction du design system (§10 de la spécification) est implémenté par les
réalisateurs, donc chaque composant en hérite au lieu que chacun improvise. Ce qui suit est le
comportement livré.

### Le survol est dérivé, et il ne se déclenche jamais au tactile

*Depuis **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol="MidpointWith" src="src/eQuantic.UI.Primitives" -->

Il n'y a pas de sixième emplacement de couleur : le remplissage de survol d'un contrôle plein est
**dérivé** (le milieu par canal de `Base` → `Pressed`, exposé comme `VariantColors.Hover`), et les
variantes discrètes (Outline, Ghost, `IconButton` Standard) survolent sur `SurfaceSubtle`, le
remplissage que leur état pressé utilise déjà. `Button` et `IconButton` l'écrivent ; sur le web,
chaque règle `:hover` que le moteur atomique émet vit derrière `@media (hover: hover)`, si bien que
le tap-survol collant d'un navigateur tactile ne trouve aucune règle, et sur Photon un mouvement
étiqueté tactile saute entièrement le survol. Pressé bat toujours survolé, et l'entrée et la sortie
du survol prennent le même cran de 100 ms que le retour de pression.

### Les contrôles de sélection composites sont UN seul arrêt de tabulation

*Depuis **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol="PressableRole" src="src/eQuantic.UI.Primitives" -->

`RadioGroup` et `SegmentedControl` suivent le contrat natif d'`<input type=radio>` : le groupe est un
unique `role="radiogroup"` focalisable qui porte le nom du groupe, les flèches déplacent la sélection
et bouclent aux extrémités (Bas est le *suivant* dans un radiogroup : ordre de lecture, pas valeur de
slider), et chaque option est un `role="radio"` qui énonce `aria-checked`, hors de l'ordre de
tabulation, toujours pressable au pointeur. Le vocabulaire porte cela comme `PressableRole.Radio`, et
la forme a depuis été adoptée dans les composites : les éléments de `Tabs` sont `role="tab"` et
énoncent `aria-selected` (un onglet est choisi, pas coché) sous l'arrêt unique de la bande, et les
rangées de Menu/Select sont `menuitem`/`option` (voir plus bas).

### Les options d'un groupe radio prennent un builder

*Depuis **0.2.0-preview.73***  <!-- eq:since 0.2.0-preview.73 symbol="Func<int, VisualNode>? optionBuilder" src="src/eQuantic.UI.Components" -->

`optionBuilder` dessine ce qu'une option montre, par son index, à côté de l'anneau que le groupe garde :

```csharp
RadioGroup(plans, selected, onChanged,
    optionBuilder: i => Row(gap: Space.S2, children: [Text(plans[i]), Text(prices[i], TypeRole.Caption)]))
```

Le nom de l'option dans `options` reste son nom accessible, donc un lecteur annonce le forfait pendant que
l'écran le montre avec son prix, et le groupe garde son seul arrêt de tabulation, ses flèches et ses lignes.
Un texte auquel le builder ne donne pas de couleur prend celle de l'option, atténuée tant que le groupe est
désactivé.

### Les éléments d'un menu prennent un builder

*Depuis **0.2.0-preview.77***  <!-- eq:since 0.2.0-preview.77 symbol="Func<int, VisualNode>? itemBuilder" src="src/eQuantic.UI.Components" -->

`itemBuilder` dessine ce qu'un élément d'un `Menu` ou d'un `ContextMenu` montre, par son index, dans la ligne
que le menu garde :

```csharp
Menu(trigger, items, onSelect,
    itemBuilder: i => Row(gap: Space.S2, children: [Text(items[i].Label), Text(shortcuts[i], TypeRole.Caption)]))
```

Le `Label` de l'élément reste son nom accessible, donc un lecteur annonce la commande pendant que l'écran la
montre avec son raccourci, et le menu garde ses lignes, la surbrillance du clavier et ses appuis. Un texte
auquel le builder ne donne pas de couleur prend celle de l'élément, la destructive pour un élément destructif.

### Un bouton, un chip ou une case montre le contenu de l'app elle-même

*Depuis **0.2.0-preview.76***  <!-- eq:since 0.2.0-preview.76 symbol="public VisualNode? Avatar" src="src/eQuantic.UI.Components" -->

`Button`, `FormSubmit` et `Chip` prennent un `child`, et `Checkbox` et `RadioGroup` un `title`, chacun un nœud : une
chaîne comme avant, ou une ligne avec une icône, un badge ou un composant de l'app elle-même. Un texte qui n'indique
pas son propre aspect est dessiné comme l'étiquette du contrôle l'a toujours été, et une `Icon` à la taille des icônes
du contrôle lui-même.

```csharp
Button(Row(gap: Space.S2, children: [Icon(Icons.Plus), Text("New invoice")]), onPressed: Create)
Chip("Ana", onPressed: Toggle, avatar: Icon(Icons.Person))
RadioGroup(plans, selected, onPicked, title: Row(gap: Space.S1, children: [Icon(Icons.Info), Text("Plan")]))
```

Un contrôle est nommé par les mots de son contenu, sur le web et sur Photon, donc un enfant qui est un composant de
l'app elle-même nomme toujours le bouton. Un groupe radio est nommé par son titre, qui est la partie à côté de lui
(voir « Une partie nomme ou décrit ce qui est à côté d'elle » plus bas). Une case à cocher est nommée par son titre,
qui est la partie à l'intérieur d'elle, donc un en-tête à côté d'une liste de cases nomme le groupe autour d'elles. Un
groupe radio désactivé, ou sans options, n'est pas un groupe, et son titre est lu comme le texte qu'il est. L'`avatar` d'un chip est dessiné avant son
enfant, et un chip de filtre sélectionné dessine sa coche à la place de l'avatar, donc le chip garde sa largeur quand
il bascule.

### Une ligne, une section ou une action montre le contenu de l'app elle-même

*Depuis **0.2.0-preview.76***  <!-- eq:since 0.2.0-preview.76 symbol="public VisualNode ActionTitle" src="src/eQuantic.UI.Components" -->

Un `ListItem` reçoit son `title` et son `subtitle` comme nœuds, un `AccordionItem` son `Title`, et un `SwipeableRow`
l'`actionTitle` que montre son action révélée. Une string fonctionne comme avant, et un texte qui ne nomme pas
d'apparence propre est dessiné comme l'ont toujours été le titre de la ligne, sa légende, l'en-tête de la section ou
les mots de l'action.

```csharp
ListItem(Row(gap: Space.S1, children: [Text("Inbox"), Badge(3)]), "3 new", onPressed: Open)
new AccordionItem(Row(gap: Space.S2, children: [Icon(Icons.Info), Text("Shipping")])) { Content = details }
new SwipeableRow(row, actionTitle: "Archive", Icons.Check, onAction: Archive)
```

Une ligne qu'on appuie, l'en-tête d'une section et une action révélée sont nommés par les mots de leur contenu, sur le
web et sur Photon. Une ligne est lue par son titre et son sous-titre ensemble, comme le `ListTile` de Flutter les
réunit.

### Un dialogue, un avis, une infobulle ou un avatar montre le contenu de l'app elle-même

*Depuis **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="public VisualNode Message" src="src/eQuantic.UI.Components" -->

Ce que ces composants montrent est un nœud, une ligne avec une icône, un montant en gras ou un composant de l'app
elle-même, et une string fonctionne comme avant. Un `Dialog` reçoit `title`, `content` et `actions`, une
`DialogAction` son `Child`, un `Toast` son `content` et son `action`, un `Banner` son `title` et son `content`, une
`Tooltip` son `message`, un `EmptyState` son `icon`, `title` et `content`, et un `Avatar` son `child`. Chaque texte qui ne
nomme pas d'apparence propre est dessiné dans l'apparence que le composant lui a toujours donnée, et un nœud qui nomme
sa propre apparence la garde.

```csharp
Dialog(Row(gap: Space.S2, children: [Icon(Icons.Warning), "Delete card?"]),
    Row(children: ["Its ", Text("automatic payments", TypeRole.Label), " will stop."]),
    [new DialogAction("Keep", Close, Variant.Ghost), new DialogAction("Delete", Delete, Variant.Destructive)])
Toast(Row(children: ["Sent ", Text("€120.00", TypeRole.Label)]), action: "Undo", onAction: Undo)
Banner(Variant.Warning, "Offline", content: Row(children: ["Changes sync when ", Link("/status", "you reconnect")]))
EmptyState(Image("/empty-inbox.svg", 48, 48), "Inbox zero", "Nothing waits for you.")
Tooltip(IconButton(Icon(Icons.Search), "Search"), Row(gap: Space.S1, children: ["Search", Text("⌘K", TypeRole.Label)]))
Avatar("JD", name: "Jane Doe")
```

Un dialogue est nommé par son titre, quel qu'il soit : le titre est une `LabelPart` qui nomme seulement le dialogue
(`NamesContainer`, le `Semantics(namesRoute: true)` de Flutter), donc un titre qui est un composant de l'app elle-même
le nomme quand même, et un champ du contenu, étiqueté ou non, ne prend jamais le titre. Un dialogue dessiné avec
`InFlow` n'a pas de couche à nommer, et son titre est du texte là où il se trouve. L'action d'un dialogue, l'`action`
d'un toast et le `message` d'une infobulle peuvent être un composant de l'app elle-même : une action est nommée par les
mots qu'elle contient sur les deux cibles, et une infobulle est lue après le nom de son propre ancrage. Le web décrit
l'ancrage par les mots du panneau dessiné, donc deux infobulles dont les messages sont des composants décrivent chacune
son ancrage.

L'`icon` d'un état vide est n'importe quel nœud, une `Icon` d'un pack ou une `Image` de l'app elle-même. Il est centré
dans le cercle, et une `Icon` qui ne nomme ni taille ni couleur est dessinée avec celles du cercle, tandis qu'une qui
nomme les siennes les garde. Le `child` d'un avatar est dessiné entier sur une ligne, dans la couleur de la teinte, et
aucun dessine le glyphe de personne, donc passez les initiales à dessiner. La teinte vient de `name:`, puis des mots
d'un `child` string : un `child` qui est un autre nœud prend la première teinte de la palette, sauf si l'avatar reçoit
un `name`, ce que passe une app pour garder des teintes distinctes. `name` est aussi le nom accessible d'une photo
posée avec `ImageSource`.

### Les surfaces modales possèdent le clavier, et le rendent

*Depuis **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol="data-eq-trap" src="src/eQuantic.UI.Web" -->

Un `Overlay` modal et ouvert (ce sur quoi `Dialog`, `Drawer` et `BottomSheet` se construisent) est un
dialogue sur le web : `role="dialog"`, `aria-modal="true"` (la page derrière est inerte pour les
technologies d'assistance), et `tabindex="-1"` pour que la couche elle-même soit le repli du focus
initial (une feuille sans rien de focalisable focalise la feuille, selon la spécification). Pendant
qu'elle est ouverte, Tab et Maj+Tab tournent à l'intérieur et une garde `focusin` rattrape tout ce
qui s'échappe par une autre voie ; quand elle se ferme (retirée, fermée en restant montée via
`Overlay.Motion`, ou au milieu de l'animation de sortie) **le focus revient à l'élément qui l'a
ouverte, sur tous les chemins de fermeture**. Les dialogues s'empilent en dernier entré premier
sorti. `Toast` ne piège jamais (c'est la couche non modale), et `Popover` n'est délibérément pas
piégé : un popover est une surface non modale, donc Tab en sort.

Photon retient le même parcours. Tant qu'un `Overlay` modal et ouvert est affiché, Tab et Maj+Tab ne
visitent que les contrôles de celui du dessus et bouclent à l'intérieur : un menu ouvert dans le
dialogue fait partie du parcours, un toast non, et un dialogue sans contrôle garde le clavier sans rien
de focalisé derrière lui. Sur les deux cibles, le contrôle qui a le focus répond d'abord à Tab, donc un
éditeur de code dans un dialogue indente, et le dialogue ne fait circuler qu'un Tab que l'éditeur laisse.

Quand l'élément qui a ouvert la couche n'existe plus à sa fermeture (la boîte de confirmation a supprimé la ligne dont le bouton l'a ouverte), le focus va au contrôle qui occupe maintenant sa place parmi ceux que Tab atteint sous la couche : le même contrôle de la ligne suivante, ou le dernier quand c'était la dernière ligne, comme le motif de dialogue de WAI-ARIA demande un élément logique. Une ligne qui ne part qu'après la fermeture du dialogue, quand une server action répond, passe alors le focus à sa place, sauf si l'utilisateur l'a déplacé entre-temps, et de deux dialogues qui se ferment ensemble, celui qui a ouvert celui du dessous reçoit le focus. Photon fait tout cela comme le web : une couche modale qui s'ouvre prend le focus, sur le contrôle marqué `InitialFocus` ou sur le premier, et le rend à sa fermeture, l'anneau n'étant visible que si le clavier l'a ouverte (*Depuis 0.2.0-preview.72*). Une boîte de dialogue ouverte par un élément de menu rend le focus au déclencheur du menu : un élément laisse le clavier sur le déclencheur quand on l'active, comme les flèches l'y laissent pendant qu'elles parcourent les éléments, si bien que la boîte enregistre le déclencheur même si l'élément part avec son menu.

*Depuis **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="data-eq-initial-focus" src="src/eQuantic.UI.Web" -->

La couche énonce aussi son NOM (`Overlay.Label`, puisque le `Dialog` passe son titre comme
`aria-label`), une confirmation destructrice est un `role="alertdialog"` annoncé de façon assertive
(`Overlay.Alert`), et le focus initial préfère l'action SÛRE : le `Dialog` marque son bouton Ghost
(`Button.InitialFocus`), si bien qu'un Entrée pressé par réflexe annule au lieu de détruire.

### Les touches propres d'un composant répondent là où est le clavier

*Depuis **0.2.0-preview.59***  <!-- eq:since 0.2.0-preview.59 symbol="bool FocusScoped" src="src/eQuantic.UI.Primitives" -->

Un `Shortcut` répond où que soit le clavier pendant que son sous-arbre est monté, et le dernier monté
gagne un accord : ce dont le ⌘K d'une palette et l'Escape d'un dialogue ont besoin. Les touches
propres d'un composant sont de l'autre sorte, et `FocusScoped` est pour elles : l'accord ne répond
que pendant que le focus est dans le sous-arbre, et une touche qu'aucune portée ne détient est
laissée tranquille, au navigateur sur le web.

```csharp
Shortcut(form, KeyChord.Command("s"), Save, focusScoped: true)
```

Le ⌘F de l'éditeur de code et le F7 du diff sont déclarés ainsi. Avec deux éditeurs sur une page, ⌘F
ouvrait la recherche du dernier monté, où que soit le clavier. Il ouvre la recherche de celui dans
lequel on tape maintenant, et avec le clavier dans aucun des deux le navigateur garde sa propre
recherche. Les `Shortcuts` de Flutter répondent toujours au focus : celui-ci est de cette sorte, à
côté de celui qui vaut pour toute la page.

*Depuis **0.2.0-preview.60***  <!-- eq:since 0.2.0-preview.60 symbol="bool Enabled" src="src/eQuantic.UI.Primitives" -->

Un accord qui ne vaut que pendant que quelque chose est à l'écran reste dans l'arbre et dit s'il est
vivant avec `Enabled` : s'il ne l'est pas, il ne lie rien, donc la touche continue vers ce qui la
prendrait autrement, comme une `Action` non activée la laisse passer dans Flutter. Monté et démonté
autour de son sous-arbre à la place, il déplacerait ce sous-arbre dans l'arbre.

```csharp
Shortcut(layers, KeyChord.Escape, CloseFind, focusScoped: true, enabled: findOpen)
```

La barre de recherche de l'éditeur de code se ferme ainsi : Escape ferme la barre de l'éditeur dans
lequel se trouve le clavier, la barre ou le code, et pendant que la barre est fermée un dialogue
autour de l'éditeur garde son propre Escape. `Select`, `Menu`, `TimePicker` et `DatePicker` tiennent
les touches de leur panneau de la même façon, donc ouvrir un panneau ne déplace rien dans l'arbre et
le focus clavier reste où il était.

*Depuis **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="bool focusScoped = false" src="src/eQuantic.UI.Components" -->

La fabrique `Shortcut` prend les deux, `focusScoped:` et `enabled:`, comme son constructeur, donc un écran les
passe en arguments et ne les fixe jamais dans un initialiseur.

De deux raccourcis d'un même accord dont l'un enveloppe l'autre, c'est celui de l'intérieur qui
répond, sur le web et sur Photon, comme les raccourcis les plus proches du focus répondent d'abord
dans Flutter : dans un dialogue, l'Escape de la barre de recherche ferme la barre, et l'Escape
suivant ferme le dialogue.

Un raccourci d'Escape attend l'éditeur de code ou le tableur où se trouve le clavier, sur le web et
sur Photon, tant qu'il a quelque chose à lui à fermer : une liste de complétion, une carte, un snippet
que l'on parcourt, un second curseur, une cellule en cours d'édition. Dans un dialogue, l'Escape ferme
la liste ou annule l'édition et le dialogue reste ouvert ; l'Escape suivant ferme le dialogue. Tout
autre raccourci répond toujours avant l'éditeur, si bien que le ⌘K d'une palette reste celui de l'app
dans l'éditeur aussi, et le retour d'Android ferme le dialogue quoi que l'éditeur ait d'ouvert.

### Les champs disent aux technologies d'assistance leur nom, et leur erreur

*Depuis **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol=".eq-desc" src="src/eQuantic.UI.Web" -->

`TextInput` donne à la saisie son `title` comme nom accessible, son texte d'aide ou d'erreur comme
*description* accessible (associée via `aria-describedby`), et le caractère erroné comme
`aria-invalid`. La ligne du texte sous le champ est une région vivante sur chaque cible, présente
dès la première image, donc un message qui y apparaît est annoncé une fois, et qui parcourt la page
avec un lecteur la rencontre une fois. Ce qu'un lecteur d'écran entend est exactement la chaîne que
lit la personne qui voit. `SearchField` et la barre de recherche de l'éditeur de code promeuvent
leur placeholder en nom réel : un placeholder disparaît sous le texte, il ne se substitue donc
jamais à un nom.

Sur Photon, l'erreur est aussi l'état du champ (#1967) : AppKit la lit comme `AXInvalid`, ce que
WebKit rapporte pour `aria-invalid`, et Android comme l'indicateur de contenu invalide du nœud.
UIKit n'a pas cet état dans son API publique, donc sur iOS VoiceOver entend le message qu'annonce la
région vivante du texte, et non un état.

### Le titre, l'aide et l'erreur d'un champ sont du contenu

*Depuis **0.2.0-preview.76***  <!-- eq:since 0.2.0-preview.76 symbol="bool TitleHidden" src="src/eQuantic.UI.Components" -->

```csharp
TextInput(_email, v => SetState(() => _email = v),
    title: Row(gap: Space.S1, children: [Icon(Icons.Mail), Text("Email")]),
    helper: Row(children: [Icon(Icons.Info), Text("We never share it.")]),
    error: _error)
```

`TextInput`, `FormInput`, `NumberInput`, `MoneyInput` et `DatePicker` reçoivent `title:`, `helper:` et `error:` comme
un `VisualNode`, et une chaîne reste valable. Le titre est dessiné au-dessus du champ dans le rôle Label et la couleur
secondaire, sauf si le nœud dit son propre aspect. L'aide et l'erreur sont dessinées dans la ligne du texte. Le titre
nomme le champ et l'aide ou l'erreur le décrit, et un titre qui est un composant à vous (un `Row` avec un `Icon` et un
`Text`, par exemple) nomme le champ par les mots qu'il dessine. Un `Select` reçoit `hint:`, un nœud, pour ce que son
champ fermé montre avant un choix, et dessine le mot localisé du SDK quand il n'en a pas. C'était `placeholder:`.
Un `FileUpload` reçoit `title:` et `hint:` comme nœuds. Un `Select` reçoit `title:`, `semanticLabel:` et `titleHidden:` comme les champs.

### Un formulaire qui dessine ses propres libellés

*Depuis **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="bool LabelHidden" src="src/eQuantic.UI.Components" -->

```csharp
Text("Delivery day", TypeRole.Label),
DatePicker(day, d => SetState(() => day = d), semanticLabel: "Delivery day", titleHidden: true),
```

Un formulaire qui dispose lui-même ses libellés, dans une colonne à part ou à côté de chaque champ,
montrerait le titre d'un champ une seconde fois. `titleHidden:` sur `TextInput`, `DatePicker` et `DateTimePicker`
(les deux titres), ou `TitleHidden` sur le composant, ne dessine rien à la place du titre. `semanticLabel:` est le
nom qui n'est jamais dessiné, une chaîne, et il nomme le champ à la place du titre : un lecteur d'écran l'entend une
fois, comme un lecteur voyant voit le libellé une fois. `TextInput`, `FormInput`, `NumberInput`, `MoneyInput`,
`DatePicker` et `TimePicker` reçoivent `semanticLabel:`, et `DateTimePicker` reçoit `dateSemanticLabel:` et
`timeSemanticLabel:`. C'est le moyen de nommer un champ quand le formulaire dessine ses libellés dans une cellule à
part, comme une grille de libellés à côté d'une grille de champs, où un `LabelPart` à côté du champ atteindrait tous
les champs.

Un titre masqué ne dessine rien, donc le champ doit avoir un `semanticLabel` : le build refuse un titre masqué sans
lui, avec une `InvalidOperationException` qui nomme `semanticLabel`.

### Un sélecteur est nommé par son titre dessiné

*Depuis **0.2.0-preview.76***  <!-- eq:since 0.2.0-preview.76 symbol="bool TitleHidden" src="src/eQuantic.UI.Components" -->

```csharp
TimePicker(_at, t => SetState(() => _at = t), title: "Pickup time", semanticLabel: "Pickup time")
DateTimePicker(_when, w => SetState(() => _when = w), dateTitle: "Day", timeTitle: "Time",
    dateSemanticLabel: "Pickup day", timeSemanticLabel: "Pickup time")
```

`TimePicker` reçoit `title:`, dessiné au-dessus du sélecteur comme le titre d'un champ, et `semanticLabel:`, qui était
son `label:` et n'a jamais été dessiné. `DateTimePicker` reçoit `dateTitle:` et `timeTitle:`, dessinés au-dessus de
chaque moitié, et `dateSemanticLabel:` et `timeSemanticLabel:`. Un sélecteur est nommé par les mots que dessine son titre, un composant à vous compris, sur le web comme sur
Photon. `semanticLabel:` le nomme à la place du titre. Un sélecteur sans l'un ni l'autre est nommé par le « Choose a
time » du SDK, donc l'app ne répète pas les mots du titre dans `semanticLabel`.

### Un sélecteur montre la valeur qu'on lui remet

*Depuis **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="class DevelopmentNotices" src="src/eQuantic.UI.Primitives" -->

```csharp
DatePicker(_day, day => SetState(() => _day = day), title: "Day")   // handed back what it reported
```

Un `DatePicker`, un `TimePicker` ou un `DateTimePicker` montre la valeur qu'on lui remet et signale
un choix par `onChanged`, pour que la page le garde et le remette. Une page qui garde le jour et
remet `null` au sélecteur (`DatePicker(null, ChooseDay)`) voit le champ vide à chaque redessin alors
que le jour reste choisi en dessous. En développement le sélecteur le dit : la console du
navigateur, et le logger d'une app Photon en Development, reçoivent `A DatePicker reported 7/17/2026
through onChanged and was drawn again with no date…`, une fois pour chaque erreur, et un
`DateTimePicker` le dit pour l'instant, jamais de nouveau pour ses moitiés. Une page en production
ne dit rien, et ne paie rien pour cela. *Comment Flutter le résout-il ?* Un controller que la page
possède ; React dit la même chose d'un input qui passe de contrôlé à non contrôlé.

### Un calendrier commence la semaine là où l'application le dit

*Depuis **0.2.0-preview.75***  <!-- eq:since 0.2.0-preview.75 symbol="DayOfWeek? firstDayOfWeek" src="src/eQuantic.UI.Components" -->

```csharp
DatePicker(day, d => SetState(() => day = d), title: "Delivery day", firstDayOfWeek: DayOfWeek.Monday)
```

Un calendrier commence ses semaines le jour que nomme la culture, qui est celui du CLDR : le dimanche en pt-PT et aux
États-Unis, le lundi dans la plupart de l'Europe. Une application dont les lecteurs comptent leur semaine autrement nomme
le jour avec `firstDayOfWeek:` sur `Calendar`, `DatePicker` ou `DateTimePicker`, sans changer sa culture. Il commence les
semaines de la grille, coiffe sa première colonne et borne les touches Home et End. S'il est omis, c'est le jour de la
culture, comme avant.

### Sur un téléphone, le calendrier d'un sélecteur de date monte dans une sheet

*Depuis **0.2.0-preview.75***  <!-- eq:since 0.2.0-preview.75 symbol="SheetOpener" src="src/eQuantic.UI.Components" -->

Dans une fenêtre plus étroite que 600 dp, celle d'un téléphone, un `DatePicker` ouvre son calendrier dans un `BottomSheet`
qui monte du bord inférieur, là où le pouce l'atteint. À partir d'une fenêtre moyenne, il s'ouvre dans le panneau ancré
sous le champ, comme avant. Le SDK décide par la classe de taille de la fenêtre, sur le web et sur Photon, et l'application
n'écrit rien : le champ reste saisissable à toute largeur, le scrim, Échap et un jour choisi ferment la sheet, et le focus
revient au bouton du calendrier. Un lecteur d'écran entend la sheet comme « Choose date » : un `BottomSheet` prend
`label:`, son nom accessible, que toute sheet propre à une application peut aussi passer.

### L'état d'une case est un attribut, jamais son nom

*Depuis **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="SemanticCheck" src="src/eQuantic.UI.Native.Components" -->

`Checkbox` est un `role="checkbox"` et `Switch` un `role="switch"`, chacun énonçant son état comme
`aria-checked`, avec `"mixed"` pour la case indéterminée, et seulement là, la règle propre d'ARIA. Le
NOM accessible dit à quoi sert le contrôle, et il ne change jamais quand l'état change (un nom qui
bascule se lit comme un contrôle différent qui apparaît). En natif, l'arbre de sémantique porte la
même réponse (`SemanticCheck` Off/On/Mixed), que macOS fait correspondre à la valeur numérique
d'`AXCheckBox`, si bien que VoiceOver annonce l'état **dans la langue de l'utilisateur**, et c'est
pourquoi les anciennes chaînes "Checked"/"On" ont entièrement quitté le SDK.

### Un slider dit ce qu'il contient

*Depuis **0.2.0-preview.55***  <!-- eq:since 0.2.0-preview.55 symbol="record struct AdjustableValue" src="src/eQuantic.UI.Primitives" -->

Un `Slider` énonce sa VALEUR, pas seulement son nom : `aria-valuenow`, `aria-valuemin` et
`aria-valuemax` sur le web, et la valeur du nœud sémantique sur Photon, si bien que VoiceOver et
TalkBack annoncent la même chaîne. ARIA exige que `role="slider"` porte `aria-valuenow`, et chaque
slider antérieur à cette version annonçait son libellé et rien d'autre. Quand le nombre n'est pas ce
qu'une personne dirait, `valueText` le dit en mots, et un lecteur annonce ces mots À LA PLACE du
nombre :

```csharp
Slider(budget, onBudget, valueText: "R$ 400");
```

Sur le vocabulaire c'est `Adjustable.Value`, un `RangeValue(Now, Min, Max)` avec un `Text`
facultatif, et le rôle suit la valeur : un `Adjustable` à son rôle par défaut est un slider quand il
en a une et un `group` quand il n'en a pas, ce qui est exactement ce qu'est un conteneur focalisable
que les flèches ajustent. Une valeur sur `Tablist` ou `Radiogroup`, des rôles qui n'en portent
aucune, n'est pas émise.

### Une région vivante dit ce qui vient de changer

*Depuis **0.2.0-preview.56***  <!-- eq:since 0.2.0-preview.56 symbol="class LiveRegion" src="src/eQuantic.UI.Primitives" -->

Certains changements n'ont pas de focus pour les porter : un toast apparaît, une bannière change son
texte, un filtre laisse trois résultats là où il y en avait quarante. Un lecteur d'écran n'en dit
rien à moins que la région qui a changé ne s'annonce. `LiveRegion` enveloppe la partie qui change, et
les deux réalisateurs la parlent : `aria-live` sur le web (`polite`, ou `assertive` pour
`LiveRegionUrgency.Assertive`), et l'emplacement d'annonce de la sémantique native sur Photon, qui
est ce que lisent VoiceOver et TalkBack.

```csharp
LiveRegion(results, label: "Results");
```

`Banner` et `Toast` en portent déjà une, donc ce qu'ils disent est annoncé sans que l'appelant le
demande. L'annonce est calculée UNE FOIS PAR CHANGEMENT, depuis la frame dans laquelle le contenu est
dessiné plutôt que depuis le parcours de sémantique : ce parcours répond à un pont de plateforme dès
que la technologie d'assistance est curieuse, ce qui peut être jamais, une fois ou trois fois dans la
même frame, et une annonce accrochée à lui se répéterait un nombre de fois que personne n'a choisi.

### Un sous-arbre s'entend comme un seul, ou pas du tout

*Depuis **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="class MergeSemantics" src="src/eQuantic.UI.Primitives" -->

Une ligne qui dessine un interrupteur à côté de son libellé fait deux arrêts pour un lecteur d'écran : une ligne
de texte et un interrupteur sans nom. Et les initiales qu'un avatar dessine sont lues avant le nom que la ligne
dit déjà. Deux enveloppes disent ce que le lecteur doit entendre, et aucune ne dessine quoi que ce soit ni
n'ajoute de géométrie.

`MergeSemantics` fait de son sous-arbre UN arrêt, nommé par tout ce qu'il dit dans l'ordre de lecture. Quand un
contrôle s'y trouve, l'arrêt est le premier contrôle, avec son rôle, sa valeur et son état, et presser l'arrêt
le presse. Sans contrôle, l'arrêt est un groupe nommé de la même façon. Un second contrôle reste un arrêt à part
entière. `ExcludeSemantics` retire son sous-arbre de ce que le lecteur entend, sur le web et sur chaque pont
natif, et `excluding: false` le désactive sans changer l'arbre.

```csharp
MergeSemantics(Row(children: [Text("Wi-Fi"), Switch(_on, Toggle)]));   // one switch, named "Wi-Fi"
Row(children: [ExcludeSemantics(Avatar("JD")), Text("Jane Doe")]);      // the initials are not read
```

N'enveloppez aucun contrôle dans `ExcludeSemantics` : comme celui de Flutter, il cache tout ce qu'il contient,
donc un contrôle à l'intérieur reçoit toujours l'appui et le Tab sans qu'aucun lecteur puisse dire qu'il est là.
Sur le web, l'arrêt fusionné se nomme par les parties qu'il cache avec `aria-labelledby`, donc le navigateur
calcule le nom, et il change quand le texte change.

Un merge peut aussi être un titre. `MergeSemantics(child, headingLevel: 2)` fait de l'unique arrêt un titre de ce
niveau (de 1 à 6 ; toute autre valeur lève une exception), nommé par ce que contient son enfant, de sorte qu'un titre
qui est une ligne d'un glyphe et d'un mot, ou un logo avec libellé, est UN seul titre. Le web écrit un `h2` quand
l'enfant ne se réduit qu'à du contenu de texte courant (texte, ses segments, un glyphe ou une image en ligne) et un
`div` avec `role="heading"` et `aria-level` quand il contient une boîte ; Photon écrit un texte statique avec ce
niveau de titre.

### Une partie nomme ou décrit ce qui est à côté d'elle

*Depuis **0.2.0-preview.75***  <!-- eq:since 0.2.0-preview.75 symbol="class LabelPart" src="src/eQuantic.UI.Primitives" -->

Un dialogue dont le titre est une ligne avec une icône, ou un champ dont le libellé est un composant de l'app, n'a pas
de chaîne à donner comme nom. `LabelPart` marque la partie qui NOMME son nommable le plus proche, et `DescriptionPart`
la partie qui le DÉCRIT, ce qu'un lecteur entend après le nom et l'état. Aucune des deux ne dessine rien, n'ajoute de
géométrie ni n'est un arrêt à part entière, donc ce qu'elles contiennent est toujours lu là où il se trouve.

Les nommables sont une couche modale, un panneau de dialogue, un `Group`, une `LiveRegion`, un `TextEntry`, et une case
à cocher, un bouton radio ou un interrupteur. Une partie atteint le plus proche autour d'elle, ou le seul champ à côté
d'elle dans la même colonne, donc le libellé d'un champ nomme le champ et le titre d'un dialogue nomme le dialogue. Une
partie l'emporte sur la chaîne que porte le nommable, et la chaîne reste son nom quand la partie ne dit rien.

```csharp
Overlay(Column(children: [
    LabelPart(Row(children: [Icon(Icons.Warning), "Delete file?"])),   // names the dialog
    DescriptionPart("It cannot be undone."),                            // describes it
]));
Column(children: [LabelPart("Email"), TextEntry(_email, SetEmail), DescriptionPart("We never share it.")]);
```

Une colonne avec un libellé et deux champs est refusée quand elle est dessinée, sur toutes les cibles, plutôt que de
nommer le premier champ : donnez à chaque champ sa propre `Column` ou son propre `Group`. Un champ qui porte son propre
`Label` n'est réclamé que contre les parties de libellé, donc un titre à côté de lui nomme le dialogue qui les entoure tous deux, et jamais un contrôle plus loin. Une `DescriptionPart` le décrit encore quand il est le seul contrôle de son nœud et qu'aucune partie plus proche ne l'a atteint, donc la description d'un dialogue qui se tient dans le même nœud qu'un champ qui se nomme lui-même décrit le champ, pas le dialogue. Sur le web le
nommable pointe vers les parties avec `aria-labelledby` et `aria-describedby`, donc le navigateur calcule les mots et
ils changent quand le texte change ; sur Photon son arrêt est nommé et décrit par le texte sous les parties, et
VoiceOver et TalkBack lisent la description après le nom (TalkBack à partir d'Android 9 sur un contrôle qui n'est pas
un champ).

*Depuis **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="bool namesContainer = false" src="src/eQuantic.UI.Components" -->

`LabelPart(title, namesContainer: true)` ne nomme que le conteneur autour de la partie, jamais un contrôle à côté
d'elle : c'est ainsi que le titre d'un dialogue nomme le dialogue, quels que soient les champs de sa colonne, comme
le `Semantics(namesRoute: true)` de Flutter nomme la route. Le constructeur et la fabrique le prennent en argument.

### Une partie reçoit un nom à elle

*Depuis **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="class Semantics" src="src/eQuantic.UI.Primitives" -->

Un glyphe et une décoration qu'un builder dessine pour la miette courante, une note dessinée en étoiles, un état
dessiné comme une forme colorée : chacun est une partie sans mots à elle, et aucun des wrappers ci-dessus ne peut la
nommer. Un contrôle est nommé par son propre `Label`, un groupe par `Group`, et une partie qui a des mots est entendue
comme un seul arrêt par `MergeSemantics`.

`Semantics` la nomme. La partie est UN arrêt, une image nommée par le libellé, et rien de ce qu'elle dessine n'est
entendu en plus. Elle ne dessine rien et n'ajoute aucune géométrie, et un libellé vide ne nomme rien, donc la partie se
lit alors comme ce qu'elle contient.

```csharp
Semantics(Row(children: [Icon(Icons.Heart), Icon(Icons.Heart), Icon(Icons.Heart)]), "Rated 3 of 5");   // one picture
Semantics(Row(children: [Avatar("JD"), Icon(Icons.CheckCircle)]), "Jane Doe, online");                   // the initials are not read
```

Sur le web l'hôte de la partie prend `role="img"` avec le libellé, car un nom écrit sur un élément dont le rôle n'en
prend aucun n'est lu par personne. Sur Photon son arrêt est une image aux limites de la partie. Utilisez-la hors de
tout contrôle, et n'y enveloppez aucun contrôle : un contrôle à l'intérieur prendrait encore un appui et un Tab sans
qu'aucun lecteur puisse dire à quiconque qu'il est là. Dans un `MergeSemantics`, la partie est l'un des mots que le
merge réunit. Pour l'instant, gardez-la aussi hors d'un `LabelPart` et d'un `DescriptionPart` : Photon ne lit pas
encore une partie nommée parmi les mots qui nomment un dialogue, un groupe ou un champ, alors que le web la lit (#2096).

### Une navigation dit OÙ VOUS ÊTES

*Depuis **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="class DestinationSemanticsTests" src="tests/eQuantic.UI.Web.Tests" -->

Une barre annonçait ses trois destinations de façon identique, "Activity, button", "Search, button",
"Profile, button", parce que l'active était une pilule et une teinte, ce qui n'est absolument rien
pour un lecteur d'écran. C'est le seul morceau d'état qu'une navigation existe pour porter, et aucune
des trois orthographes que le vocabulaire avait ne pouvait le dire : une destination n'est pas
PRESSÉE (elle ne bascule pas), pas COCHÉE (rien n'est en train d'être choisi), et pas SÉLECTIONNÉE
(un onglet change un panneau ; une destination change où vous ÊTES).

Alors `PressableRole.Destination` a rejoint l'ensemble, et `Link.Current` à côté pour l'idiome de
navigation propre au web. `BottomNavigation`, `NavigationRail` et un `ListItem` marqué `Selected`
l'énoncent pour vous ; une barre latérale construite à la main avec des `Link` dit `Current = true`
sur celui qui correspond à la route.

- **Web** : `aria-current="page"`, et seulement sur l'actuel. `aria-current="false"` est légal,
  inutile, et lu à voix haute, donc neuf liens annonçant "pas actuel" est pire que le silence.
- **Natif** : l'arbre de sémantique porte le bit, et chaque pont le rapporte avec le mot le plus
  proche que sa plateforme possède : le trait `Selected` sur iOS, `accessibilitySelected` sur macOS,
  `Selected` sur l'info de nœud d'Android.
- **Ordre de tabulation** : une destination GARDE son arrêt de tabulation, contrairement à un onglet
  ou à un radio. Une navigation est une liste de liens, pas un composite avec un point d'entrée
  unique, et qui utilise le clavier et atteint une barre s'attend à la parcourir.

### Les infobulles atteignent le clavier, et Escape les écarte

*Depuis **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="DescribesAnchor" src="src/eQuantic.UI.Primitives" -->

Le focus clavier révèle un `Tooltip` exactement comme le survol (`:has(:focus-visible)`,
focus-visible et non focus-within, parce qu'une infobulle qui surgit à chaque clic de souris est
dans le chemin), la pilule est un vrai `role="tooltip"` que le déclencheur désigne avec
`aria-describedby` (un lecteur d'écran entend l'indication après le nom du contrôle sans que rien ne
soit révélé), et Escape masque une infobulle révélée SANS déplacer pointeur ni focus, ce qui est la
clause de rejet de la WCAG 1.4.13. Quitter le déclencheur efface la suppression, donc la visite
suivante révèle à nouveau : Échap est un "pas maintenant", jamais un "plus jamais". Au repos la
pilule est cachée au lecteur autant qu'à la vue, sur chaque cible, donc qui parcourt la page ne la
rencontre jamais comme une ligne à part.

### Un déclencheur dit s'il est ouvert

*Depuis **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="public bool? Expanded" src="src/eQuantic.UI.Primitives" -->

Un chevron pivoté est de la peinture, et la peinture ne dit rien aux technologies d'assistance.
`Pressable.Expanded` énonce le dépliement : `aria-expanded` sur le web, le bit déplié du nœud de
sémantique native (le "expanded"/"collapsed" de VoiceOver sur macOS). Et `null` trace la même ligne
que `Selected` : "ne contrôle aucun dépliement" est une réponse différente de "en contrôle un,
actuellement fermé". Les en-têtes de l'`Accordion`, le champ du `Select` et le déclencheur du `Menu`
l'énoncent tous.

### Les menus et les selects parlent tout leur motif

*Depuis **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="AnchorPanelRole" src="src/eQuantic.UI.Primitives" -->

Un `Menu` ouvert est un `role="menu"` de rangées `menuitem` (les commandes désactivées comprises,
annoncées grisées plutôt que cachées), son déclencheur portant
`aria-haspopup`/`aria-controls`. Un `Select` ouvert est le motif combobox complet : le CHAMP est le
`role="combobox"`, le panneau une `role="listbox"` de rangées `option` numérotées qui énoncent
`aria-selected`. Et dans les deux, la surbrillance clavier que les flèches déplacent, qui ne serait
sinon que de la peinture, est énoncée comme `aria-activedescendant` sur le déclencheur, si bien qu'un
lecteur d'écran qui suit le clavier entend chaque étape. Le focus lui-même ne quitte jamais le
déclencheur, ce qui est l'arrangement propre au motif combobox.

Un `Select` est nommé par son `title`, comme un `TextInput` : dessiné au-dessus du champ dans le rôle Label et la
couleur secondaire, un nœud à vous si vous voulez, et remis au combobox comme son nom, si bien qu'un lecteur entend le
titre, le rôle et le choix que le champ affiche, sur le web comme sur Photon. Un lecteur d'écran rencontre les mots du
titre là où ils se trouvent, puis la combobox nommée par eux. `semanticLabel:` est une chaîne qui n'est jamais dessinée,
et elle nomme la combobox à la place du titre. `TitleHidden` (`titleHidden:` sur la factory) laisse le titre hors du
dessin pour un formulaire qui dispose ses propres libellés, et le build refuse un titre masqué sans `semanticLabel`.
Un titre ou un `semanticLabel` fait d'espaces seulement est inexistant. Une combobox n'est jamais nommée par son
contenu : un `Select` sans l'un ni l'autre n'a donc pas de nom, donnez un titre à chacun.

Un `Select` regroupe ses options : `groups` reçoit des valeurs `OptionGroup(label, options)`, dessinées après
les `options` sans groupe et chacune sous son titre, qu'un lecteur annonce comme un `role="group"` nommé par
l'étiquette. `selectedIndex`, `onChanged` et les flèches comptent dans l'ordre de lecture à travers les
groupes, comme une seule liste, et ne s'arrêtent jamais sur un titre. Un groupe dont l'étiquette est vide ou qui n'a aucune option n'est pas dessiné comme un groupe : le `Select` n'en enveloppe aucun et ne dessine pas de titre, donc un lecteur ne rencontre que ses options. Le titre est un `Text` avec `ExcludeFromSemantics`, qu'un lecteur passe (sauf si le paragraphe contient un lien, qui est lu malgré tout), et le nom du groupe est entendu une seule fois, comme celui du groupe lui-même.

```csharp
Select(
    selectedIndex: i, onChanged: choose,
    groups:
    [
        new OptionGroup("Open", [.. open.Select(c => c.Name)]),
        new OptionGroup("Next", [.. next.Select(c => c.Name)]),
    ])
```

### Les chaînes intégrées vivent derrière une seule couture

*Depuis **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol="class SdkStrings" src="src/eQuantic.UI.Components" -->

Aucun composant ne code en dur une chaîne destinée à l'utilisateur : les affordances de fermeture, le
placeholder de recherche, les libellés de la barre de recherche lisent tous `SdkStrings`, la couture
adossée au resx que la [voie de localisation](Localization-fr) remplit par culture. L'ensemble a
RÉTRÉCI en preview.29 : les anciennes annonces de bascule ("Checked", "On") sont parties quand l'état
d'une case est passé dans `aria-checked`, parce que la plateforme annonce l'état dans la langue de
l'utilisateur, ce qu'aucun resx de notre part ne pourrait égaler.

## Valeurs typées : un champ pour chaque sorte de valeur

Une valeur qui a un type n'est jamais saisie dans une zone de texte libre. Le champ dit ce qu'il
reçoit, et chaque cible donne à la personne le clavier, le remplissage automatique et la lecture que
cette sorte demande.

### Une saisie de texte dit quelle sorte de valeur elle reçoit

*Depuis **0.2.0-preview.70***  <!-- eq:since 0.2.0-preview.70 symbol="enum TextEntryKind" src="src/eQuantic.UI.Primitives" -->

`TextEntry.Kind`, et le `kind:` de `TextInput` et de `FormInput`, est un `TextEntryKind` : `Text` (par
défaut), `Email`, `Phone`, `Url`, `Number`, `Decimal`, `SignedNumber` ou `SignedDecimal`.

```csharp
TextInput(email, v => SetState(() => email = v), "E-mail", kind: TextEntryKind.Email)
new FormInput(form, "phone", "Téléphone", kind: TextEntryKind.Phone)
```

| Sorte | Web | iOS | Android |
|---|---|---|---|
| `Email` | `inputmode="email"`, `autocomplete="email"` | clavier et type de contenu `EmailAddress` | `TextVariationEmailAddress` |
| `Phone` | `type="tel"`, `autocomplete="tel"` | `PhonePad`, `TelephoneNumber` | `ClassPhone` |
| `Url` | `inputmode="url"`, `autocomplete="url"` | clavier et type de contenu `Url` | `TextVariationUri` |
| `Number` | `inputmode="numeric"` | `NumberPad` | `ClassNumber` |
| `Decimal` | `inputmode="decimal"` | `DecimalPad` | `ClassNumber` avec `NumberFlagDecimal` |
| `SignedNumber` | `inputmode="text"` | `NumbersAndPunctuation` | `ClassNumber` avec `NumberFlagSigned` |
| `SignedDecimal` | `inputmode="text"` | `NumbersAndPunctuation` | `ClassNumber` avec `NumberFlagSigned` et `NumberFlagDecimal` |

Une valeur n'est pas de la prose : toute sorte sauf `Text` coupe l'orthographe, la correction
automatique et les majuscules automatiques. Le web n'utilise jamais `type="email"` ni
`type="number"` : tous deux refusent l'API de sélection avec laquelle le runtime place le curseur
d'un champ à focus automatique, et un champ numérique n'écrit que le point invariant. Un champ masqué
garde le clavier de sa sorte (un code PIN est un `Number` qui masque ce qui est saisi), et un champ
de plusieurs lignes est de la prose quelle que soit sa sorte. Le remplissage automatique qu'une sorte
n'implique pas, un nom ou un code postal, est le [#1762](https://github.com/eQuantic/equantic-ui/issues/1762).

### Un nombre qui peut être négatif

*Depuis **0.2.0-preview.78***  <!-- eq:since 0.2.0-preview.78 symbol="SignedDecimal = 7" src="src/eQuantic.UI.Primitives" -->

Les pavés numérique et décimal d'un téléphone n'ont pas de signe moins : un iPhone ne peut donc pas
saisir un `Number` ou un `Decimal` sous zéro. Un champ dont le nombre peut être négatif, un
ajustement, un solde, une température, un taux passé sous zéro, prend un signe : `SignedNumber` pour
un nombre entier et `SignedDecimal` pour un nombre à virgule, le
`TextInputType.numberWithOptions(signed: true)` de Flutter.

```csharp
TextInput(rate, v => SetState(() => rate = v), "Euribor (%)", kind: TextEntryKind.SignedDecimal)
```

iOS ouvre son clavier de chiffres et de ponctuation, qui a les chiffres, le moins et les deux
séparateurs décimaux, comme le fait l'embedder de Flutter, et Android ajoute le signe à ses chiffres.
Sur le web, aucun `inputmode` n'ouvre un pavé avec le moins sur un iPhone : le champ demande donc le
clavier de texte, dont la page de chiffres a le moins et les séparateurs, sur iOS comme sur Android.
`MoneyInput` et `NumberInput` prennent d'eux-mêmes la sorte signée, sauf si leur `min` est zéro ou
plus : sans `min`, ils acceptent une valeur négative, donc un champ qui n'est jamais négatif dit `min: 0`
(dans 0.2.0-preview.78, un champ sans `min` gardait le pavé).

### Un préfixe et un suffixe à côté du texte

`TextInput` et `FormInput` reçoivent un `prefix` et un `suffix`, dessinés dans la boîte du champ avant
et après le texte, dans la couleur atténuée, comme le `InputDecoration.prefixText` et le
`suffixText` de Flutter. À côté d'un titre, ils sont lus là où ils se trouvent, après le titre et avant la saisie. Après un `semanticLabel`,
ils le suivent entre parenthèses : un champ nommé `Poids` par son `semanticLabel`, avec le suffixe `g`, est annoncé
`Poids (g)`.

### L'argent : `MoneyInput` et `Currency`

*Depuis **0.2.0-preview.70***  <!-- eq:since 0.2.0-preview.70 symbol="class MoneyInput" src="src/eQuantic.UI.Components" -->

Un montant est un nombre entier des unités mineures de la devise, un `long` : des centimes pour
l'euro. `MoneyInput` en reçoit un et une `Currency`, avec son code ISO, son symbole et ses chiffres
mineurs. `Currency.Euro`, `UsDollar`, `PoundSterling`, `BrazilianReal`, `SwissFranc` et `Yen` sont
prêtes, et `new Currency("SEK", "kr", 2)` en crée une autre.

```csharp
MoneyInput(priceCents, v => SetState(() => priceCents = v), "Prix", Currency.Euro, min: 0)
```

- Il écrit le montant comme la culture de la page écrit un nombre avec les chiffres de la devise
  (`1 234,50`), et place le symbole du côté où la culture place le sien : `12,50 €` en pt-PT,
  `€ 12.50` en anglais. Ce qui est saisi reste tel quel jusqu'à ce qu'on quitte le champ, et prendre
  le focus ne réécrit rien, donc le curseur reste là où la personne a appuyé.
- Il ouvre le pavé décimal quand son `min` est zéro ou plus (un prix), et un clavier avec le moins
  dans les autres cas (un ajustement, un solde), et lit ce qui est saisi dans la culture, puis avec l'autre de `.` et `,`
  comme séparateur décimal, car le pavé d'un téléphone affiche le séparateur de l'appareil, qui n'est
  pas forcément celui de la page, puis avec les séparateurs de milliers de la culture. Une lecture
  avec plus de décimales que la devise n'en a ne compte pas : `1,234` en anglais fait mille deux cent
  trente-quatre euros, et en pt-PT ce n'est aucun montant.
- Il passe à `OnChanged` le montant en unités mineures dès que la saisie en est un dans `min` et
  `max`, et null quand le champ est vidé. Tout le reste n'est pas transmis, et le champ dit ce qu'il
  attend (`Enter an amount, such as 12,50`, dans les chaînes du SDK de la langue de la page). Une
  `error` de l'app s'affiche à la place.

`Currency.Format(amount)` écrit de l'argent comme le `C` de .NET l'écrit avec le symbole et les
chiffres de la devise, pour un prix affiché ailleurs sur la page, et `ToMajor` et `ToMinor`
convertissent entre les deux unités.

### Un nombre entier avec son unité : `NumberInput`

*Depuis **0.2.0-preview.70***  <!-- eq:since 0.2.0-preview.70 symbol="class NumberInput" src="src/eQuantic.UI.Components" -->

`NumberInput` reçoit un `int?` et l'unité à côté, sur le pavé numérique, avec `min` et `max` :

```csharp
NumberInput(days, v => SetState(() => days = v), "Délai", unit: "jours", min: 1, max: 30)
```

Là où un `Stepper` fait avancer un petit compte avec deux boutons, celui-ci reçoit le nombre saisi en
entier : 250 g est un mot ici et cinquante appuis là-bas. Il ne lit aucun séparateur de milliers, car
.NET en lit un où qu'il soit, et le `2,5` de l'anglais ferait vingt-cinq.

Sauf si son `min` est zéro ou plus, il accepte un nombre négatif, une température ou un écart, et
ouvre un clavier avec le moins au lieu du pavé numérique (`SignedNumber`).

## Un style à soi, et des builders pour ce qui se répète

*Depuis **0.2.0-preview.73***  <!-- eq:since 0.2.0-preview.73 symbol="InputTheme? style" src="src/eQuantic.UI.Components" -->

*Les champs et sélecteurs du catalogue reçoivent l'enregistrement de thème de leur famille comme `style`, comme les listes.*

Chaque composant ci-dessous reçoit le paramètre de constructeur `style:`, reflété par la fabrique `UI`. C'est
l'enregistrement de slot de la famille, posé sur le slot du thème avec le `Merge` de l'enregistrement : un membre
que l'instance définit l'emporte, et un membre qu'elle laisse nul reste celui du thème.

| Enregistrement de la famille | Composants |
|---|---|
| `InputTheme` | `TextInput`, `FormInput`, `NumberInput`, `MoneyInput`, `SearchField`, `Select`, `FileUpload`, `TimePicker`, `DatePicker`, `DateTimePicker` |
| `SegmentedTheme` | `SegmentedControl`, `Stepper`, `CultureSwitcher` |
| `CalendarTheme` | `Calendar` |

```csharp
TextInput(name, v => SetState(() => name = v), "Nom", style: new InputTheme { Radius = 2 })
Calendar(day, v => SetState(() => day = v), style: new CalendarTheme { CellSize = 44 })
```

- **Un calendrier à côté du champ.** `DatePicker` et `DateTimePicker` reçoivent aussi `calendarStyle:`, un
  `CalendarTheme` pour le panneau du calendrier qu'ils ouvrent. Leur `style` est celui du champ.
- **Transmis.** `FormInput`, `NumberInput` et `MoneyInput` transmettent leur `style` au `TextInput` qu'ils dessinent.
  `DateTimePicker` transmet `style` aux champs de date et d'heure et `calendarStyle` au calendrier du champ de date. `CultureSwitcher` compose un
  `SegmentedControl` ou un menu et transmet son `style` à ses segments.
- **Options et segments à soi.** `Select` reçoit `optionBuilder` et `SegmentedControl` reçoit `segmentBuilder`,
  chacun un `Func<int, VisualNode>`. Dans un `Select`, l'indice est l'indice à plat à travers les groupes. Ce que
  le builder répond est dessiné dans le chrome de la partie elle-même, et le texte de l'option ou du segment reste
  son nom accessible.

```csharp
Select(options: Names, selectedIndex: chosen, onChanged: i => SetState(() => chosen = i),
    optionBuilder: i => Text(Names[i]))
SegmentedControl(Modes, mode, i => SetState(() => mode = i), segmentBuilder: i => Text(Modes[i]))
```

## Un style à soi, et des builders pour la navigation

*Depuis **0.2.0-preview.74***  <!-- eq:since 0.2.0-preview.74 symbol="NavigationTheme? style" src="src/eQuantic.UI.Components" -->

*La famille de navigation reçoit son enregistrement de thème comme `style`, et des builders pour ce qu'elle répète.*

`Tabs`, `AppBar`, `BottomNavigation`, `NavigationRail`, `Breadcrumb`, `Pagination` et `PageIndicator` reçoivent
chacun le paramètre de constructeur `style:`, reflété par la fabrique `UI`. C'est un `NavigationTheme`, posé sur
celui du thème avec le `Merge` de l'enregistrement : un membre que l'instance définit l'emporte, et un membre
qu'elle laisse nul reste celui du thème. Un seul enregistrement style toute la famille. `Pagination` transmet le
slot fusionné aux cellules de page et aux points de suspension qu'elle dessine ; ses pas Précédent et Suivant
sont des `Button`s et gardent l'enregistrement du bouton lui-même.

- **Builders.** Ce que la famille répète est dessiné par un `Func<int, VisualNode>` sur l'indice de la partie :
  `Tabs` reçoit `tabBuilder` (l'indice dans `labels`), `BottomNavigation` et `NavigationRail` reçoivent
  `destinationBuilder` (l'indice dans `items`, dessiné sous la pilule qui garde le glyphe, le badge et la
  sélection) et `Breadcrumb` reçoit `crumbBuilder` (l'indice dans `crumbs`). Le composant garde son chrome
  (l'indicateur de l'onglet, la pilule de la destination, les séparateurs et les liens) et remet au contenu sa
  couleur et son type, si bien qu'un builder qui répond `Text(labels[i])` dessine comme l'onglet le faisait. Le
  texte de la partie reste son nom accessible : un élément réduit à une icône se nomme avec le `label` de
  l'icône. `AppBar`, `Pagination` et `PageIndicator` ne répètent rien de vous et ne reçoivent pas de builder.
- **Trois fabriques nouvelles.** `Breadcrumb`, `Pagination` et `PageIndicator` ne s'atteignaient qu'avec `new` ;
  chacun a maintenant la fabrique `UI` qui reflète son constructeur. Dans un fichier qui importe la surface
  déclarative, elles masquent le nom de leurs types : écrivez donc leurs statiques par l'espace de noms
  (`eQuantic.UI.Components.Pagination.Window`).

```csharp
Tabs(sections, chosen, i => SetState(() => chosen = i), style: new NavigationTheme { TabHeight = 56 })
Tabs(sections, chosen, i => SetState(() => chosen = i), tabBuilder: i => Text(sections[i]))
NavigationRail(destinations, page, Go, style: new NavigationTheme { RailBorderWidth = 0 },
    destinationBuilder: i => Text(destinations[i].Label, TypeRole.Label))
Breadcrumb(path, crumbBuilder: i => i == 0 ? Icon(Icons.Person, label: "Compte") : Text(path[i].Label))
```

## La navigation reçoit votre propre contenu

*Depuis **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="VisualNode? SelectedIcon" src="src/eQuantic.UI.Components" -->

Le titre, le slot `leading` et les actions d'un `AppBar` sont des nœuds, comme le `AppBar(leading:, title:, actions:)`
de Flutter les reçoit : un texte, une ligne d'un glyphe et d'un mot, un logo, un avatar ou un bouton. Une chaîne est un
nœud, donc `AppBar("Inbox")` compile toujours, et `AppBar(Text("Inbox"))` dit la même chose. La barre garde son chrome
et remet au titre sa couleur, son type et une seule ligne, et à tout ce qu'elle dessine son encre et la taille de
l'icône, de sorte qu'un nœud que vous passez se dessine comme la chaîne le faisait. Les actions sont des nœuds
quelconques et la barre ne plafonne rien : la recommandation de Material de trois, puis un menu de débordement, reste
dans le commentaire de documentation comme recommandation, et le constructeur ne lève plus d'exception à la quatrième.

Le titre reste le titre de niveau 1 de l'écran, quoi qu'il contienne : la barre l'enveloppe dans
`MergeSemantics(title, headingLevel: 1)`, si bien que le lecteur entend un titre nommé par ce que dit le titre, et
aucun texte qu'il contient n'est un titre à lui seul. Un `NavItem` est `NavItem(VisualNode Icon, string Label, VisualNode? SelectedIcon = null)` :
ses icônes sont des nœuds, donc le glyphe d'un pack, un avatar ou une image tient dans une destination.
`BottomNavigation` et `NavigationRail` dessinent le nœud dans la pastille et lui remettent la teinte et la taille
d'icône qu'ils donnaient au glyphe. Rien ne convertit une valeur de `Icons` en nœud : écrivez `Icon(Icons.Mail)`.
`NavigationRail` reçoit `leading` dans son constructeur, après `destinationBuilder`.

```csharp
AppBar(Text("Inbox"), actions: [
    IconButton(Icon(Icons.Search), "Search", onPressed: Search),
    Avatar("JD", name: "Jane Doe")])
AppBar(Row(gap: Space.S2, children: [Icon(Icons.Mail), Text("Inbox")]))   // one level-1 heading, named "Inbox"
new NavItem(Icon(Icons.Heart), "Saved", SelectedIcon: Icon(Icons.HeartFilled))
NavigationRail(items, page, Go, leading: Avatar("JD"))
```

## Un style à soi pour les listes, les cartes et les tableaux

*Depuis **0.2.0-preview.76***  <!-- eq:since 0.2.0-preview.76 symbol="TableTheme? style" src="src/eQuantic.UI.Components" -->

*Les listes, la carte et les tableaux reçoivent l'enregistrement de thème de leur famille comme `style`, et un
tableau des builders pour ses en-têtes et ses cellules.*

| Enregistrement de la famille | Composants |
|---|---|
| `ListTheme` | `ListItem`, `List`, `ListDetail`, `Divider`, `Accordion`, `SwipeableRow` |
| `CardTheme` | `Card` |
| `TableTheme` | `Table`, `DataTable` |

Chacun reçoit un paramètre de constructeur `style:`, posé sur le slot du thème avec le `Merge` de l'enregistrement :
un membre que l'instance définit l'emporte, et un qu'elle laisse nul reste celui du thème. Les factories `UI` de
`Card`, `Divider`, `ListItem` et `ListDetail` le reflètent, et les autres s'écrivent avec `new`.

- **Le style d'une liste atteint ses lignes.** Une `List` contient des lignes que vous avez construites, et un
  `ListDetail` des panneaux que vous avez construits, donc chacun pose son style sur le slot de liste du thème pour
  tout ce qu'il contient, par un `Theme` pour le sous-arbre : une ligne qui ne nomme pas de style reçoit celui de la
  liste, et le `style` propre d'une ligne l'emporte toujours. Un `Accordion` passe son style aux séparateurs entre
  ses sections.
- **Des en-têtes et des cellules à vous.** `Table` reçoit `headerBuilder`, un `Func<int, VisualNode>` sur l'index
  d'une colonne, et `cellBuilder`, un `Func<int, int, VisualNode>` sur celui d'une ligne et celui d'une colonne, et
  `DataTable` reçoit `headerBuilder`. Le tableau garde la grille, le remplissage et le survol, et dans un tableau de
  données l'appui qui trie avec son chevron, le déplacement de la colonne et sa poignée de redimensionnement. Le nom
  d'une colonne reste le nom par lequel son appui de tri est lu (« Sort by Amount »), et un contenu qui ne nomme pas
  de couleur reçoit celle de l'en-tête, celle de la colonne triée pour la colonne triée. Les majuscules dans
  lesquelles un tableau de données écrit ses en-têtes sont celles du nom de la colonne : le contenu d'un builder est
  dessiné comme vous l'avez écrit.
- **`TableView`** ne construit que les cellules visibles, chacune venant de votre builder de cellules, et n'a pas
  d'apparence propre à styliser.

```csharp
ListItem("Inbox", "3 new", style: new ListTheme { ItemHeight = 60 })
new List(rows, style: new ListTheme { DividerColor = brand })
Card(body, CardKind.Outlined, style: new CardTheme { BorderWidth = 2 })
new Table(columns, cells, cellBuilder: (r, c) => c == 1 ? Icon(Icons.Check) : Text(cells[r][c]))
new DataTable(columns, rows, headerBuilder: i => Row(gap: 4, children: [Icon(Icons.Info), Text(columns[i].Header)]))
```

## ListView : la liste à recyclage

Une liste qui ne CONSTRUIT que les rangées que vous pouvez voir : donnez-lui un compte, une étendue
fixe par élément et un constructeur par index, et elle matérialise la fenêtre visible plus une marge
d'overscan. Le reste de la liste, ce sont deux espaceurs, si bien que le layout (et la barre de
défilement) voient la vraie hauteur du contenu tandis que dix mille rangées coûtent ce que coûte un
écran. Write-once : le même C# tourne sur Photon et sur le web.

```csharp
new ListView(count: 10_000, itemExtent: 44, itemBuilder: i => RowFor(i))
{
    Width = SizeValue.Fill,
    Height = SizeValue.Fill,   // la liste est une FENÊTRE, donnez-lui en une
}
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
- `SliverContext(Theme)` est remis à tout `Layout` et `Build` avec les constraints, le même pour tous les slivers de la vue : le thème dans lequel la vue construit, dont l'étendue d'un sliver peut dépendre, comme la hauteur de la toolbar d'une barre est celle du thème. Un sliver qui en contient d'autres appelle les leurs avec le contexte qu'il a reçu.
- `SliverGeometry(ScrollExtent, PaintExtent, FirstBuilt, LastBuilt, MaxScrollObstructionExtent, Inner)` est ce que le sliver répond. `MaxScrollObstructionExtent` est la part du début du viewport que le sliver garde couverte, aussi loin que la vue défile (un en-tête épinglé répond son `minExtent`), et la vue l'ajoute à l'`Overlap` des slivers suivants. `Inner` est la géométrie des slivers qu'un groupe a disposés. Les trois derniers ont une valeur par défaut : un sliver qui n'en a aucun n'en dit rien.

La vue ne reconstruit que lorsque la plage construite d'un sliver bouge, celle d'un sliver dans un groupe comprise.

`ListView` est un `CustomScrollView` d'un seul `SliverList`. Elle s'utilise exactement comme avant.

La différence avec Flutter : le protocole s'exécute dans la passe de build de la vue de défilement, à partir du décalage et du viewport que rapporte le frame réalisé, pas dans le layout. Une liste dont les éléments se mesurent eux-mêmes n'est pas prise en charge. Les grilles et les boîtes viennent ensuite.


## SliverPersistentHeader, SliverMainAxisGroup et SliverAppBar : des en-têtes qui s'épinglent et se réduisent

*Depuis **0.2.0-preview.81***  <!-- eq:since 0.2.0-preview.81 symbol="class SliverAppBar" src="src/eQuantic.UI.Components" -->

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

**`SliverAppBar(title, leading, actions, flexibleSpace, expandedHeight, pinned, style)`** est une barre d'app qui se réduit. Elle occupe `expandedHeight`, ou la hauteur de sa toolbar quand celle-ci est plus grande, et se réduit jusqu'à la toolbar. La toolbar, l'emplacement `leading` et les actions, reste en haut de la vue pendant que la barre se réduit, et s'en va avec la fin de la barre quand celle-ci n'est pas épinglée. La hauteur de la toolbar, le fond de la barre, son élévation une fois réduite et l'apparence du titre viennent du slot de navigation du thème, comme ceux d'un `AppBar`, avec `style` par-dessus. Épinglée, la barre reste une fois réduite ; non épinglée, elle défile hors de la vue.

La barre a UN titre, `title`, et c'est l'unique titre de niveau 1 de l'écran à chaque étape de la réduction. Avec un espace flexible, il est dessiné au début du bas de la barre déployée, à `expandedTitleScale` fois sa taille, et rétrécit vers la toolbar à mesure que la barre se réduit. Sans espace flexible, il reste dans la toolbar. La toolbar est un en-tête épinglé imbriqué dans celui de la barre, donc elle reste en haut par la disposition et non par une apparence : ses boutons sont là où ils sont dessinés, pour un pointeur comme pour un lecteur d'écran.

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

Le sliver propre d'une app reçoit le `SliverContext` de la vue avec ses constraints, et le transmet aux slivers qu'il contient :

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

Le `AppBar` qui n'est pas un sliver ne prend plus `Scrolled` : il suit l'en-tête dans lequel il est ([Upgrading](Upgrading#to-020-preview81)).

## ContextTarget et ContextMenu : un menu demandé partout

*Depuis **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="class ContextTarget" src="src/eQuantic.UI.Primitives" -->

Un `ContextTarget` enveloppe n'importe quel nœud, une ligne, une carte, un paragraphe ou un graphique, et entend
la personne demander son menu : un clic droit (un Contrôle-clic sur Mac), un doigt immobile une demi-seconde, ou
la touche de menu ou Maj+F10 avec le focus à l'intérieur. `onRequested` reçoit une `ContextRequest` dont `At` est
l'endroit où le pointeur a demandé, dans la boîte de la cible, ou null quand c'était le clavier. Les cibles
s'imbriquent, et seule la plus intérieure répond ; une cible désactivée ne répond rien, et un champ de texte dans une cible garde son propre menu. Sur le web le menu
du navigateur reste dehors seulement là où une cible répond.

`ContextMenu` est la composition prête : le panneau, les touches et le choix du `Menu`, ouvert là où le pointeur a
demandé ou sous l'enfant quand c'était le clavier.

```csharp
ContextMenu(
    FileCard(file),
    [new MenuItem("Rename"), new MenuItem("Delete") { Destructive = true }],
    index => Run(file, index))
```

Pour un autre aspect, composez les blocs dont il est fait : un `ContextTarget` sous un `Anchored` dont `At` est le
point de la demande ouvre n'importe quel panneau à cet endroit.

Dans un composite qui garde le focus sur son unique arrêt et nomme son élément actif (un arbre, une grille), la
touche de menu et Maj+F10 atteignent la cible autour de cet élément : un `ContextTarget` par ligne donne à chaque
ligne d'un arbre son propre menu.

Portée : l'action « afficher le menu » d'un lecteur d'écran n'est pas encore offerte, et un panneau ne se retourne
pas au bord de la fenêtre.

## Listener : le pointeur brut sur n'importe quel sous-arbre

*Depuis **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="class Listener" src="src/eQuantic.UI.Primitives" -->

Un `Listener` enveloppe n'importe quel nœud et entend le pointeur au-dessus de lui, dans ses propres coordonnées :
`onPointerDown`, `onPointerMove`, `onPointerUp`, `onPointerCancel`, `onPointerHover` (une souris ou un stylet sans
rien d'enfoncé, jamais un doigt) et `onPointerScroll` (une molette ou un pavé tactile). Chacun reçoit un
`PointerEvent` avec la `Position` dans la boîte du listener, le `Kind` d'appareil, les `Buttons` enfoncés
(`PointerButtons`, les constantes de Flutter), les `Modifiers`, quel `Pointer` il est, et le `ScrollDelta` d'un
défilement. Un appui est suivi jusqu'à son relâchement ou son annulation, où qu'il aille, si bien qu'un glisser qui
sort de la boîte est encore entendu. Un listener ne fait qu'écouter : un bouton à l'intérieur s'enfonce toujours et
une vue défilante défile toujours.

`behavior` dit où il entend, comme le `HitTestBehavior` de Flutter. `DeferToChild`, la valeur par défaut, n'entend
que là où son enfant dessine ou répond (un texte, une icône, une image, une boîte avec un remplissage, une bordure
ou une ombre, un contrôle, un champ), si bien que l'espace entre les éléments d'une colonne n'est pas le sien.
`Opaque` entend partout dans sa boîte et cache les listeners derrière lui. `Translucent` entend partout dans sa
boîte et laisse aussi entendre les listeners derrière lui. Un interstice qui redimensionne un panneau est une boîte
vide, il est donc opaque :

```csharp
Listener(
    Box(new BoxStyle { Width = Space.S4, Height = 440, Cursor = PointerCursor.ColResize }),
    onPointerDown: e => _grabbedAt = e.Position.X,
    onPointerMove: e => SetState(() => _treeWidth += e.Position.X - _grabbedAt),
    behavior: HitTestBehavior.Opaque)
```

Portée : Photon rapporte un seul pointeur, comme ses shells en livrent un, et un clic secondaire comme sa descente
et sa remontée d'un coup. Un comportement décide quels listeners entendent, jamais qui prend un appui : un listener
opaque cache les listeners derrière lui, pas un bouton.

## RawGestureDetector : un geste propre à l'application

*Depuis **0.2.0-preview.73***  <!-- eq:since 0.2.0-preview.73 symbol="class RawGestureDetector" src="src/eQuantic.UI.Primitives" -->

Un geste que le catalogue ne fournit pas est une classe que l'application écrit en C#, dérivée de
`GestureRecognizer`, avec le protocole et les noms de Flutter. `IsPointerAllowed` dit quels pointeurs elle veut.
`AddAllowedPointer` commence à en suivre un, et peut appeler `StartDeadline`. `HandleEvent` entend chaque
déplacement, chaque relâchement et chaque annulation, dans la boîte du détecteur. `Resolve(GestureDisposition.Accepted)`
demande le pointeur et `Rejected` le lâche, et `DidExceedDeadline`, `AcceptGesture` et `RejectGesture` disent ce qui
s'est passé. Chaque `PointerEvent` porte son `TimeMs`, si bien qu'un reconnaisseur peut mesurer une vitesse.

Un `RawGestureDetector` enveloppe n'importe quel nœud et héberge des reconnaisseurs par leurs fabriques :

```csharp
RawGestureDetector(card, [
    new GestureRecognizerFactoryWithHandlers<HoldThenDrag>(() => new(), drag =>
    {
        drag.OnHeld = () => SetState(() => _lifted = true);
        drag.OnMoved = offset => SetState(() => _carried = offset.X);
    }),
])
```

Le reconnaisseur survit à une reconstruction : `create` s'exécute une fois pour la place du détecteur, et
`initialize` lui remet les callbacks de chaque build. Une fabrique d'un autre type à la même place en crée un nouveau,
comme le fait le `canUpdate` de Flutter.

Tout reconnaisseur sous un pointeur le dispute dans une seule arène aux gestes du SDK lui-même : l'appui d'un bouton,
un glisser, la prise d'une liste triable, un appui long de menu, le défilement d'une zone de défilement ou d'un
tableau. Chacun garde sa règle pour agir (un appui ne gagne qu'au relâchement, un glisser une fois sa marge dépassée),
et le premier qui demande gagne. Au relâchement sans rien de décidé, le plus intérieur gagne, si bien qu'un toucher
sur un bouton à l'intérieur d'un détecteur l'appuie toujours. Un écran sans détecteur se comporte comme il l'a
toujours fait.

Sur Photon l'arène est celle de Flutter tout entière : le défilement d'une zone de défilement attend, si bien qu'un
appui long qui a accepté empêche la liste de bouger. Dans le navigateur le défilement est celui du navigateur : il
défile selon sa propre marge et annule le pointeur, que tous les membres perdent alors. Un reconnaisseur ne lui prend
le pointeur qu'en acceptant avant qu'il défile, comme un appui long le peut toujours, puisque le doigt est immobile.
Une fois qu'un reconnaisseur a gagné, la page ne défile pas, ne sélectionne pas de texte et n'ouvre pas son menu sous
le glisser, et un appui qui a perdu n'appuie rien.

Portée : un pointeur à la fois. Une arène ne reste pas ouverte après le relâchement, il n'y a donc pas encore de
double toucher. Un champ de texte, un éditeur de code et une feuille de calcul prennent l'appui tout de suite et ne
sont pas membres.

L'écran `/gestures` du dashboard le montre : des cartes dans une liste défilante qu'un appui long soulève et qu'un
glisser emporte sur le côté.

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
`Role = NavigableRole.Tree`, dont les lignes contiennent des `Pressable` avec
`Role = PressableRole.TreeItem` et un `TreePlace` (`Level`, `PositionInSet` et `SizeOfSet`, tous à partir
de un, les noms de .NET lui-même), et `Navigable.OnTextSearch` pour la recherche à la frappe. Une touche tapée
dans un champ à l'intérieur d'un `Navigable` est celle du champ, et `Navigable.FocusVersion` rend le clavier au
composite après la fermeture d'un tel champ. `TextEntry.SelectOnFocus` sélectionne le texte d'un champ quand il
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

*Depuis **0.2.0-preview.81***  <!-- eq:since 0.2.0-preview.81 symbol="interface ISheetCalculator" src="src/eQuantic.UI.Sheet" -->

Jusqu'à cette version, chaque cellule était une chaîne. Une cellule garde maintenant ce qui a été saisi (la barre de
formule l'affiche toujours) et, à côté, la valeur que cela signifie : un nombre, un texte, un booléen, une date ou une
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

### Copier une formule

*Depuis **0.2.0-preview.81***  <!-- eq:since 0.2.0-preview.81 symbol="public bool MoveRange" src="src/eQuantic.UI.Sheet" -->

Une copie met dans le presse-papiers ce que les cellules copiées affichent : une cellule avec `=A1` et A1 à 7 y met `7`, et
une feuille sans calculateur copie exactement ce qu'elle a toujours copié. La feuille se souvient aussi de ce qu'elle a
copié, si bien qu'un collage dans la feuille écrit les formules avec leurs références relatives déplacées et les ancrées
conservées (`#REF!` hors de la grille), tandis que le texte collé depuis une autre application s'écrit tel qu'il a été
saisi. Voir [Formulas](Formulas-fr).

---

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
  ce que les autres laissent. Un lecteur d'écran entend la poignée comme un séparateur avec sa largeur, sur le web et
  sur Photon.

Portée : sur Photon un en-tête qui ne trie pas ne se déplace qu'avec un pointeur, faute de contrôle à lui
([#1599](https://github.com/eQuantic/equantic-ui/issues/1599)).

## Une pastille dans le coin, et le contrat qu'est `Positioned`

`Positioned` est un contrat avec le PARENT : comme un poids de flex, il ne signifie rien ailleurs. Il
doit être enfant d'un `Stack`, et jusqu'à la 0.2.0-preview.18 cela voulait dire enfant *direct* : un
composant dont le `Build` en renvoyait un n'était pas reconnu, dégradait vers son enfant et
rejoignait le flux. Un bouton de coin se rendait au-dessus de la dalle à laquelle il appartenait,
collé au bord gauche, sur les deux cibles et en silence.

Les deux réalisateurs résolvent désormais à travers le composant, donc ceci marche :

```csharp
Stack(children: [
    CodeSlab(code),
    CopyAction(code),      // son Build renvoie Positioned(top: 0, end: 0)
])
```

> Un enfant positionné ne participe toujours pas à la taille du CONTENU du stack, sinon une pastille
> de coin ferait grandir la dalle sur laquelle elle se pose.

Un enfant positionné qui REMPLIT occupe le stack entre ses ancres, même quand le stack se mesure à son
contenu : le flux donne d'abord sa taille au stack, puis `Positioned(action, top: 0, bottom: 0, end: 0)`
autour d'une boîte de hauteur `Fill` est exactement aussi haut que la ligne à côté. C'est ainsi que
l'action d'un `SwipeableRow` est aussi haute que sa ligne sur toutes les cibles, comme la boîte absolue
du web et l'enfant positionné de Flutter.

Une boîte qui ne remplit pas, ancrée au début et à la fin, prend la largeur entre les deux, comme un
bloc prend la largeur de son conteneur sur le web :
`Positioned(Box(new BoxStyle { Height = 1, Background = line }), top: 40, start: 0, end: 0)` est une ligne d'heure aussi large que son jour, sur
toutes les cibles. L'étirement est celui d'un bloc : un bouton ou un lien à l'intérieur garde sa propre
largeur, la hauteur n'est pas étirée entre une ancre en haut et une en bas, et un enfant décalé par
`ShiftX` ou `ShiftY` garde sa propre largeur, pour que le décalage reste une fraction de l'enfant.

### Placé par fraction, décalé par sa propre taille

*Depuis **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="public float? StartFraction" src="src/eQuantic.UI.Primitives" -->

Un bord est un décalage en points, une FRACTION du stack, ou les deux additionnés ; ensuite `ShiftX`
et `ShiftY` déplacent l'enfant de fractions de sa PROPRE taille (le `FractionalTranslation` de
Flutter). C'est ainsi que quelque chose se place sur une boîte dont l'application n'apprend jamais la
taille : une infobulle centrée 16 au-dessus du point à 50% / 25% d'une carte, quelle que soit la
largeur que la carte finit par avoir.

```csharp
Positioned(tooltip, top: -16, startFraction: 0.5f, topFraction: 0.25f, shiftX: -0.5f, shiftY: -1f)
```

Le web écrit `left: 50%; top: calc(25% - 16px); transform: translate(-50%, -100%)`. Photon place avec
la même arithmétique dans sa passe de layout, donc la région de clic est là où l'enfant est dessiné,
comme un transform CSS le laisse dans le navigateur.

## Une grille qui répète une piste autant de fois qu'il en tient

*Depuis **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="public static GridTrack AutoFill" src="src/eQuantic.UI.Primitives" -->

`GridTrack.AutoFill(min)` est autant de colonnes qu'il tient de pistes d'au moins `min` de large, le
gap de la grille entre elles, en partageant ce qui reste : la grille de cartes que chaque handoff
dessine en `repeat(auto-fill, minmax(210px, 1fr))`, que le web écrit en
`minmax(min(210px, 100%), 1fr)` pour qu'une grille plus étroite qu'une piste soit une colonne de sa
propre largeur plutôt qu'un débordement, comme Photon la dessine. Le minimum est d'au moins 1dp et le
poids d'au moins 1.

```csharp
Grid([GridTrack.AutoFill(210)], gap: 10, width: SizeValue.Fill, children: [.. cards])
```

C'est toute la liste de colonnes de la grille : à côté d'une autre piste, il faudrait un solveur pour
partager la largeur, et le constructeur la refuse avec la raison. Sur une largeur que la grille
dimensionne depuis son propre contenu il n'y a rien à diviser, c'est donc une colonne à son minimum,
ce que CSS répond là aussi.

## Savoir quand quelque chose est à l'écran

*Depuis **0.2.0-preview.20***  <!-- eq:since 0.2.0-preview.20 symbol="class InView" src="src/eQuantic.UI.Primitives" -->

```csharp
InView(Heading(section.Title), visible => SetState(() => _active = visible ? section.Id : _active))
```

La question qu'une table des matières pose réellement est *quel titre le lecteur regarde-t-il*, et la
seule façon d'y répondre était la position de défilement de la page, qui vit sur un `ScrollView`,
donc l'article devait être enveloppé dans un. Cela change le modèle de défilement de toute la page :
l'en-tête collant cesse de coller à la fenêtre, la restauration de défilement propre au navigateur
cesse de marcher, et la barre d'adresse cesse de se cacher sur un téléphone.

Un décalage brut n'aurait pas beaucoup aidé non plus. C'est un nombre dans les coordonnées de la
page, et répondre "ce titre est-il au-delà" demande la position de chaque titre, une mesure qu'un
composant write-once n'a pas à faire, et qu'il ne peut pas faire de la même façon sur les deux
cibles. La présence est la question, donc la présence est ce que ceci rapporte.

- Se déclenche sur les **transitions** seulement : true quand l'enfant entre dans la vue, false quand
  il en sort. Jamais une fois par frame pendant qu'il y reste.
- `Threshold` (0 à 1) demande plus qu'un filet : un titre à moitié sorti par le haut n'est pas celui
  que le lecteur regarde.
- Non visible est l'état supposé, donc un composant qui se monte avec son enfant hors écran n'entend
  rien. Trente titres n'annoncent pas trente absences.
- Transparent au layout : il ne prend pas de place et ne dessine rien.

Sur le web c'est un `IntersectionObserver` : aucun listener de défilement, donc aucun travail sur les
frames où rien ne franchit, et la mesure se fait hors du thread principal. Photon compare les bornes
avec la surface une fois par frame, dans un parcours qu'il fait déjà.

Les deux rognent. Une rangée défilée hors d'un `ScrollView`, ou hors d'une `Box` qui rogne, n'est pas
à l'écran. Sur Photon ce qui compte comme visible se resserre à travers chaque rognage, de la même
façon que la peinture et l'entrée se resserrent déjà ; sur le web l'observer rogne à chaque ancêtre de
lui-même. Ainsi une liste en fenêtre ne charge que ce que le lecteur peut voir, ce qui est le travail
que ceci rend bon marché. *Le rognage se resserre sur Photon depuis la 0.2.0-preview.21.*

Deux choses devaient être vraies sur le web avant que tout cela ne rapporte quoi que ce soit, et les
deux étaient fausses à la livraison (corrigé en **0.2.0-preview.21**) :

- **Le marqueur va sur l'ENFANT**, jamais sur l'enveloppe transparente au layout. `display: contents`
  ne génère aucune boîte, donc un observer pointé sur l'enveloppe surveille un rectangle de 0×0 à
  l'origine. Il rapporte fidèlement, à propos d'un endroit où le titre n'est jamais.
- **Les observers s'attachent après que la passe a été ÉCRITE.** Une passe produit un arbre ; le
  gestionnaire de rendu l'écrit une fois la passe revenue. Valider à l'intérieur de la passe
  cherchait des éléments qui n'existaient pas encore, n'en trouvait aucun et effaçait les
  déclarations, si bien qu'une page fraîchement hydratée portait chaque nœud marqué sans observer, et
  que seul un re-rendu ultérieur les attachait. Sur une page où rien d'autre ne change jamais, c'est
  jamais.

## Où un lien laisse le lecteur

*Depuis **0.2.0-preview.23***  <!-- eq:since 0.2.0-preview.23 symbol="bool KeepsPosition" src="src/eQuantic.UI.Primitives" -->

```csharp
new Link("/docs/Storage", Text("Storage")) { KeepsPosition = true }
```

Une navigation commence la nouvelle page en haut, ce qui est juste pour un lien qui vous emmène
ailleurs et faux pour un lien qui échange un panneau à côté d'une liste que vous aviez parcourue à
moitié. Une barre latérale de documentation est le cas qui le nomme : le shell est préservé et seuls
deux ou trois cents nœuds sont rapiécés, et puis tout saute en haut, ce qui se lit, pour la personne
qui regarde, exactement comme si la page s'était rechargée.

Le chrome qui garde son PROPRE défilement n'a jamais eu le problème et n'en a pas besoin. C'est pour
les layouts où la liste et le contenu partagent un seul défilement.

## Un lien qui s'ouvre à côté de la page

*Depuis **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="bool OpensBeside" src="src/eQuantic.UI.Primitives" -->

```csharp
Link("/terms", Text("terms of use"), opensBeside: true)
```

Un formulaire qui garde son brouillon dans l'état de la page le perd quand un lien à côté de sa case
de consentement emmène le lecteur ailleurs. `opensBeside:` ouvre la destination dans un nouvel
onglet, coupé de la page (`target="_blank" rel="noopener noreferrer"`, sur le serveur comme après
l'hydratation), et le routeur laisse le clic au navigateur. Sur Photon une destination `http` ou
`https` absolue va au navigateur du système et l'app reste où elle est ; une route propre à l'app
navigue sur place, puisqu'il n'y a pas de seconde page pour l'ouvrir.

## Ouvrir ce qu'une action a répondu

*Depuis **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="ValueTask<bool> OpenAsync" src="src/eQuantic.UI.Primitives" -->

```csharp
Button("See the PDF", onPressed: async () =>
{
    var address = await PrepareCatalogue();           // a [ServerAction]
    await Navigator.Of(context).OpenAsync(address);   // or DownloadAsync(address, "Catalogue.pdf")
})
```

Un handler qui a attendu une Server Action ouvre l'adresse qu'elle a répondue, sans un second appui
sur un lien. `OpenAsync` l'ouvre à côté de l'app (un nouvel onglet coupé de la page sur le web, le
navigateur du système sur Photon), et `DownloadAsync` remet le fichier sous un nom : le navigateur
télécharge sous ce nom un fichier de l'origine de la page elle-même, et ouvre dans un onglet celui
d'une autre origine, puisqu'il ignorerait le nom et ferait quitter la page. Les deux répondent si
cela a eu lieu : false quand le navigateur a bloqué l'onglet (un navigateur laisse une page en
ouvrir un pendant quelques secondes après l'appui d'une personne, et une action attendue reste dans
ce délai), là où la cible n'ouvre rien (le rendu d'un serveur), et pour tout schéma autre que `http`
et `https`, qui n'ouvre jamais. Une adresse relative à la page se résout contre elle sur le web ;
Photon n'a pas de page, donc il prend une adresse absolue et refuse le reste. Un fichier que l'app
tient en mémoire relève de `IFileSaver`. *Comment Flutter le résout-il ?* Le `launchUrl`
d'`url_launcher`, un plugin ; ici il est livré avec le navigateur.

## Les destinations qu'un lien porte

Un `Link`, un `TextRun` avec une `Destination` et un lien dans un `Markdown` écrivent leur destination
sur le web seulement quand c'est un chemin (relatif ou depuis la racine), une query, un fragment, une
adresse sans protocole (`//`) ou une URL `http`, `https`, `mailto` ou `tel`. Tout autre schéma est
écrit sans aucun `href` : le texte reste, et il ne mène nulle part. La raison est la destination
`javascript:`, que le navigateur exécute quand on suit le lien et que le Markdown d'un lecteur peut
apporter. Le schéma est lu comme le navigateur le lit, majuscules et caractères qu'il ignore compris.
Sur Photon, un lien pressé remet sa destination au `NavigationRequested` de l'app, et un
`IUrlLauncher` n'ouvre que ce que permet l'`OpenUrlPolicy` de l'app.

## Montrer un overlay que rien n'a ouvert

*Depuis **0.2.0-preview.16***  <!-- eq:since 0.2.0-preview.16 symbol="class InFlow" -->

```csharp
InFlow(Dialog("Delete this?", "It cannot be undone.", [new DialogAction("Delete")]))
InFlow(Drawer(content))          // pas besoin d'`open: true`, voir plus bas
InFlow(BottomSheet(content))
InFlow(Popover(trigger, panel))
```

Un dialogue, un panneau latéral, une feuille et un popover n'existent qu'une fois que quelque chose
les ouvre, et quand c'est le cas ils prennent tout le viewport : un scrim sur la page, la surface
centrée ou ancrée devant elle, une liaison d'Escape, une animation d'entrée. Une page qui veut en
MONTRER un (de la documentation, une revue de design, une suite de régression visuelle) veut la
surface et rien de tout cela. Cinq composants se rendaient vides.

`InFlow` énonce l'intention ; chaque overlay y répond en construisant son panneau et rien d'autre,
parce que le composant est la seule chose qui sait ce qu'est sa surface.

Dans le flux il n'y a **ni ouvert ni fermé** : le panneau est placé, donc il est là. `Open` gouverne
si la COUCHE existe, et il n'y a pas de couche. Un panneau latéral épouse son contenu au lieu de
remplir le viewport (la pleine hauteur appartient au bord auquel il est ancré, et il n'a pas de
bord) ; un popover dessine son panneau sans son déclencheur ; un `PullToRefresh` repose avec son
indicateur découvert, puisqu'il n'y a rien à tirer.

Ce n'est pas un mode aperçu : la surface est réelle, avec de vraies actions. Ce qui est abandonné,
c'est la présentation. Et l'intention s'arrête au nœud : un dialogue ouvert pour de vrai à côté d'un
dialogue en aperçu prend toujours le viewport.

## Montrer un état qui n'a pas eu lieu

*Depuis **0.2.0-preview.15***  <!-- eq:since 0.2.0-preview.15 symbol="class Simulated" -->

```csharp
Simulated(SimulatedState.Hovered, Button("Save"))
Simulated(SimulatedState.Pressed | SimulatedState.Focused, IconButton(Icons.Check, "Done"))
```

Un bouton pressé ne peut pas être remis à un constructeur : pressé est quelque chose que l'hôte
observe, pas quelque chose qu'un arbre énonce. Donc une galerie de documentation, une revue de design
et une suite de régression visuelle ne pouvaient jamais montrer que l'état de repos d'un contrôle, et
les trois états qu'un lecteur veut le plus comparer étaient les trois qu'aucune page ne pouvait
dessiner.

Un nœud plutôt qu'une propriété sur chaque composant interactif : il compose, il couvre les
composants qui n'existent pas encore, et il marche pour un contrôle imbriqué trois niveaux dans une
carte en aperçu. Les aperçus imbriqués se COMBINENT : une carte survolée contenant un bouton pressé,
ce sont deux nœuds, et celui de l'intérieur n'éteint pas le survol de celui de l'extérieur.

Il ne change que ce qui est DESSINÉ. Rien n'est invoqué, aucun état n'est entré, aucun gestionnaire ne
tourne, et l'état s'arrête au nœud : le contrôle à côté se comporte normalement.

Sur le web, `:hover` et `:focus-visible` ne peuvent pas être forcés depuis CSS (rien ne peut l'être,
c'est tout l'intérêt d'une pseudo-classe), donc les diffs que ces règles portent sont repliés dans la
règle de base. Les mêmes déclarations, donc l'aperçu est la chose réelle plutôt qu'une approximation.
Une pression simulée réutilise le corps de sélecteur même qu'une vraie pression utilise, et c'est ce
qui empêche les deux de dériver.

## Une page intégrée : `WebFrame`

`WebFrame` affiche un document qui n'est pas celui de l'app, par son adresse ou remis en entier,
isolé de l'arbre qui l'entoure : le checkout d'un prestataire de paiement, une carte, une vidéo,
l'aperçu du playground.

```csharp
WebFrame(WebContent.Url("https://checkout.example.com/pay"), "Payment",
    sandbox: WebSandbox.Scripts | WebSandbox.SameOrigin | WebSandbox.Forms | WebSandbox.Popups
        | WebSandbox.Payment)
```

Le titre est ce que les technologies d'assistance annoncent comme nom du frame, il n'est donc pas
facultatif. Le frame occupe ce que son parent lui offre, sauf si on lui donne une taille, car un
document n'a pas de taille propre à demander.

`WebSandbox` dit ce que le document peut faire, et rien de ce qui n'est pas nommé n'est permis. Il
commence avec `Scripts` seul. Quatre flags relâchent l'isolement du frame lui-même : `Scripts`,
`SameOrigin`, `Forms` et `Popups`. Les autres confient au document quelque chose que sa page peut
utiliser, et que le navigateur refuse à une page intégrée d'une autre origine tant que la page ne
le lui confie pas :

| Flag | Ce que le document peut faire |
| --- | --- |
| `Payment` | encaisser un paiement par le portefeuille de l'appareil (Apple Pay, Google Pay) |
| `Camera` | demander la caméra |
| `Microphone` | demander le micro |
| `Location` | demander où se trouve l'appareil |
| `Fullscreen` | occuper tout l'écran, comme le fait un lecteur vidéo |
| `CopyToClipboard` | copier dans le presse-papiers (le lire n'est pas confié) |
| `Passkeys` | se connecter avec une passkey, et en créer une |

Un checkout intégré d'un prestataire de paiement propose la carte sans `Payment`, et les
portefeuilles seulement avec. Une capacité confiée reste à la personne d'accorder : un document qui
a reçu la caméra la demande comme la page le ferait, et la personne peut refuser. Le portefeuille et la passkey demandent aussi `SameOrigin`, car un document privé de son origine se
voit refuser les deux, et une page ne confie que ce qu'elle a : un en-tête `Permissions-Policy` que
l'hôte, ou un proxy devant lui, envoie et qui refuse une capacité à la page la refuse à tous ses frames.

*Depuis **0.2.0-preview.67***  <!-- eq:since 0.2.0-preview.67 symbol="Payment = 16" src="src/eQuantic.UI.Primitives" -->

Sur le web, le serveur et le navigateur écrivent le frame de la même façon, l'isolement dans le
`sandbox` de l'iframe et ce que la page confie dans son `allow`, donc un portefeuille n'apparaît pas
seulement une fois la page chargée. Photon n'a pas encore de surface pour les documents web, et
quand il en aura une il lira les mêmes flags.

### Parler à la page encadrée

*Depuis **0.2.0-preview.76***  <!-- eq:since 0.2.0-preview.76 symbol="interface IFrameHost" src="src/eQuantic.UI.Primitives" -->

Un frame et le document qu'il contient peuvent se parler, et les deux côtés sont en C# : un éditeur
qui encadre le site qu'il édite entend quel texte y a été touché, et demande au frame de relire ses
textes après un enregistrement.

La page qui encadre écoute avec `onMessage` et envoie avec `post` :

```csharp
public sealed class SiteEditor : StatefulComponent
{
    private FramePost? _refresh;
    private string _editing = "";

    private void Selected(FrameMessage message)
    {
        if (message.Kind == "select") SetState(() => _editing = message.Data);   // "text:Home_Title"
    }

    private void Saved() => SetState(() =>
        _refresh = new FramePost((_refresh?.Version ?? 0) + 1, "refresh", _editing));

    public override VisualNode Build(ComponentContext context) =>
        WebFrame(WebContent.Url("https://site.example.com/?preview=ticket"), "The site",
            sandbox: WebSandbox.Scripts | WebSandbox.SameOrigin,
            onMessage: Selected, post: _refresh);
}
```

La page encadrée reçoit `IFrameHost`, et demande si elle est dans un frame dans `OnMount` :

```csharp
public sealed class EditableHome(IFrameHost host) : StatefulComponent
{
    private IDisposable? _messages;
    private bool _editing;
    private int _reads;

    protected override void OnMount()
    {
        _messages = host.Subscribe(message =>
        {
            if (message.Kind == "refresh") SetState(() => _reads++);
        });
        SetState(() => _editing = host.IsFramed);
    }

    protected override void OnUnmount() => _messages?.Dispose();

    private void Tapped(string key) => host.Post("select", $"text:{key}");
}
```

L'app dit quelles pages peuvent encadrer les siennes et leur parler, dans `Program.cs` ou dans la
configuration :

```csharp
ui.AllowFrameHostOrigins("https://backoffice.example.com")
```

```json
{ "EQuantic": { "FrameHost": { "AllowedOrigins": [ "https://backoffice.example.com" ] } } }
```

Un message, ce sont deux chaînes, un `Kind` que l'app nomme et un `Data` qu'elle écrit et lit, et
`FrameMessage.Origin` est l'origine que le navigateur y a apposée, jamais une que le message
prétend. Qui est entendu se décide avant qu'aucun callback ne s'exécute :

- Le frame n'entend que le document qu'il a chargé, depuis l'origine de son adresse. Un message de la
  fenêtre de la page elle-même, d'un autre frame, ou du frame après qu'il a navigué vers un autre site
  est écarté. Un envoi est adressé à cette même origine, donc le navigateur ne le remet à aucun autre
  document.
- La page encadrée n'entend que la page qui l'encadre, et seulement quand son origine est l'une de
  celles que l'app autorise. Elle envoie aux origines autorisées par leur nom, donc une page de toute
  autre origine qui l'encadre ne reçoit rien. Une valeur qui n'est pas une origine arrête l'app au
  démarrage.
- Seules les origines autorisées peuvent encadrer les pages de l'app, outre l'origine de l'app
  elle-même, que la Content-Security-Policy soit activée ou non. Quand elle est désactivée, chaque page
  porte `Content-Security-Policy: frame-ancestors 'self'` et les origines autorisées, et rien d'autre.
  Quand elle est activée, son propre `frame-ancestors` les porte, et `AllowFramingBy` laisse une page
  encadrer sans être entendue. Une page qui montre des contrôles d'édition quand elle est encadrée ne
  peut pas être encadrée par un autre site.
- Une origine `http` est refusée au démarrage hors de Development, puisque n'importe qui sur le réseau
  entre le navigateur et elle pourrait se faire passer pour elle, sauf si son hôte est le loopback
  (`localhost`, `127.0.0.1`, `[::1]`).

Un envoi est une donnée, comme une demande de défilement : le frame envoie chaque `Version` une fois,
après que la page a dessiné, au document qu'il contient à ce moment-là. Un document encore en
chargement le manque, donc une page encadrée qui a besoin d'être prévenue demande d'abord.

Un frame qui parle a besoin de `SameOrigin` et d'un document chargé par adresse. Sans `SameOrigin` le
navigateur donne au document une origine opaque, et un document remis en entier n'a pas d'origine
propre, donc aucun message ne pourrait être rattaché à l'un ou à l'autre. La page refuse un tel frame,
sur le serveur et dans le navigateur, avec un message qui dit comment le corriger. Elle n'ajoute
jamais `SameOrigin` à votre place, puisque cela relâcherait l'isolation que vous avez choisie.

Hors d'un frame, `IFrameHost` est inerte : `IsFramed` est faux, un envoi ne va nulle part et rien
n'arrive. Sur le serveur c'est pareil, donc la page y est rendue comme une page que personne
n'encadre, et lire `IsFramed` dans `OnMount` garde la première image du navigateur identique à celle
du serveur. Photon n'a pas encore de surface pour les documents web et n'enregistre pas
d'`IFrameHost`, donc une page partagée avec Photon reçoit `IFrameHost?`. Une web view native
répondra aux mêmes membres par ses gestionnaires de messages de script.

## Voir aussi

- [Composants write-once](WriteOnceComponents-fr) : l'architecture partagée sur laquelle roulent ces composants
- [Design System](DesignSystem-fr) : tokens, densité, theming, le moteur de styles atomique
- [Éditeur de code](CodeEditor-fr) : le modèle de l'éditeur, `CodeBlock` et `CodeEditor`
- [Intégration serveur](ServerIntegration-fr) : SSR, SEO et configuration serveur
