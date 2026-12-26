# Interaction et accessibilité

> 🌐 Cette page en : [English](Interaction) · [Português](Interaction-pt-BR) · [Español](Interaction-es) · **Français** · [Deutsch](Interaction-de)

Comment chaque composant se comporte sous le clavier, le pointeur et un lecteur d'écran : le contrat
que chacun tient, le contenu qu'il reçoit à la place d'une chaîne, et le pointeur brut et les gestes
pour un composant propre à l'app. Le catalogue des composants est dans [Composants](Components-fr).

## Le contrat d'interaction

Le contrat d'interaction du design system est implémenté par les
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
chaîne, ou une ligne avec une icône, un badge ou un composant de l'app elle-même. Un texte qui n'indique pas son
propre aspect est dessiné comme l'étiquette du contrôle, et une `Icon` à la taille des icônes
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
l'`actionTitle` que montre son action révélée. Une string fonctionne aussi, et un texte qui ne nomme pas
d'apparence propre est dessiné comme le titre de la ligne, sa légende, l'en-tête de la section ou les mots de
l'action.

```csharp
ListItem(Row(gap: Space.S1, children: [Text("Inbox"), Badge(3)]), "3 new", onPressed: Open)
new AccordionItem(Row(gap: Space.S2, children: [Icon(Icons.Info), Text("Shipping")])) { Content = details }
new SwipeableRow(row, actionTitle: "Archive", Icon(Icons.Check), onAction: Archive)
```

Une ligne qu'on appuie, l'en-tête d'une section et une action révélée sont nommés par les mots de leur contenu, sur le
web et sur Photon. Une ligne est lue par son titre et son sous-titre ensemble, comme le `ListTile` de Flutter les
réunit.

### Un dialogue, un avis, une infobulle ou un avatar montre le contenu de l'app elle-même

*Depuis **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="public VisualNode Message" src="src/eQuantic.UI.Components" -->

Ce que ces composants montrent est un nœud, une ligne avec une icône, un montant en gras ou un composant de l'app
elle-même, et une string fonctionne aussi. Un `Dialog` reçoit `title`, `content` et `actions`, une
`DialogAction` son `Child`, un `Toast` son `content` et son `action`, un `Banner` son `title` et son `content`, une
`Tooltip` son `message`, un `EmptyState` son `icon`, `title` et `content`, et un `Avatar` son `child`. Chaque texte qui ne
nomme pas d'apparence propre est dessiné dans l'apparence que le composant lui donne, et un nœud qui nomme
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

### L'icône d'un bouton, d'un champ ou d'une action est un nœud de l'app

*Depuis **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="public VisualNode? SelectedIcon" src="src/eQuantic.UI.Components" -->

Le `leading` d'un `Button`, l'`icon` et le `selectedIcon` d'un `IconButton`, le `leading` d'un `TextInput` et d'un
`FormInput`, l'`icon` d'un `CultureSwitcher` et l'`actionIcon` d'une `SwipeableRow` prennent chacun un nœud :
`Icon(Icons.Plus)`, une icône d'un pack ou un composant de l'app. Une `Icon` qui ne nomme ni taille ni couleur est
dessinée à la taille et dans la couleur que le contrôle donnait à son glyphe, et une qui nomme les siennes les garde.

```csharp
Button("New invoice", onPressed: Create, leading: Icon(Icons.Plus))
IconButton(Icon(Icons.Heart), "Favourite", onPressed: Toggle, selectedIcon: Icon(Icons.HeartFilled))
TextInput(phone, onChanged, "Phone", leading: Row(gap: 4, children: [Text("+55")]))
new SwipeableRow(row, actionTitle: "Archive", Icon(Icons.Check), onAction: Archive)
```

Un bouton d'icône est nommé par son `label`, un champ par son titre, et un bouton et une action par leurs mots, quelle
que soit l'icône. Un bouton qui charge montre son spinner à la place du nœud de tête.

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

#### Son nom, et ce qui reçoit le focus en premier

*Depuis **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="data-eq-initial-focus" src="src/eQuantic.UI.Web" -->

La couche énonce aussi son NOM (`Overlay.Label`, puisque le `Dialog` passe son titre comme
`aria-label`), une confirmation destructrice est un `role="alertdialog"` annoncé de façon assertive
(`Overlay.Alert`), et le focus initial préfère l'action SÛRE : le `Dialog` marque son bouton Ghost
(`Button.InitialFocus`), si bien qu'un Entrée pressé par réflexe annule au lieu de détruire.

#### Une couche commence là où `Focus` le dit

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="public FocusMove? EnterLayer" src="src/eQuantic.UI.Primitives" -->

Une couche commence sur le premier contrôle qu'elle contient et qui demande le focus avec `Focus(autofocus: true)`, autour d'un contrôle de n'importe quel type : un `Pressable`, un `Link`, un champ, un composant à vous. Sans aucun, elle commence sur son premier contrôle, et sans contrôle, sur la couche elle-même. `Button.InitialFocus` et `Pressable.InitialFocus` ont disparu, et le `Dialog` enveloppe son bouton Ghost dans le même `Focus` qu'une app écrit. Un champ de texte avec son propre `autofocus: true` garde le clavier qu'il prend, donc une boîte de dialogue avec un champ à remplir commence dans ce champ, pas sur le bouton Ghost.

```csharp
public class RenameDialog(string name, Action<string> renamed, Action close) : StatelessComponent
{
    public override VisualNode Build(ComponentContext context) =>
        Overlay(label: "Rename the file", child: Column(gap: Space.S3, children:
        [
            Button("Close", Variant.Ghost, onPressed: close),
            Focus(autofocus: true, child: Button("Rename", onPressed: () => renamed(name))),
        ]));
}
```

La demande de l'app passe d'abord. `RequestFocus()` sur un nœud de la couche, appelé dans le handler qui l'ouvre, dit où elle commence. Appelé sur un nœud de la page dans le handler qui la ferme, il dit où va le focus au lieu de revenir à ce qui l'a ouverte. Une demande qui ne trouve où se poser ne change rien.

Une couche qui prend la place d'une autre, l'étape suivante d'un assistant, rend le focus à ce qui a ouvert la première, et une couche ouverte de nouveau commence au début, pas là où elle a été laissée. Les mêmes règles, écrites une fois dans `FocusManager`, tournent sur le web et sur Photon.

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

#### Un accord qui n'est pas toujours vivant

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

#### `focusScoped` et `enabled` par la fabrique

*Depuis **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="bool focusScoped = false" src="src/eQuantic.UI.Components" -->

La fabrique `Shortcut` prend les deux, `focusScoped:` et `enabled:`, comme son constructeur, donc un écran les
passe en arguments et ne les fixe jamais dans un initialiseur.

#### Un accord qui est l'un sur un Mac et l'autre ailleurs

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="KeyboardConvention? convention = null" src="src/eQuantic.UI.Primitives" -->

Une commande dont l'accord est l'un sur un Mac et l'autre partout ailleurs, ce sont deux raccourcis, chacun nommant
sa tradition avec `convention:`. Sur un hôte de l'autre, l'accord ne lie rien et la touche continue vers ce qui la
prendrait autrement, donc Alt+C, un accord sous Windows, ne prend jamais le ç qu'un Mac écrit avec lui :

```csharp
Shortcut(
    Shortcut(form, new KeyChord("f", KeyModifiers.Alt | KeyModifiers.Command), Replace, convention: KeyboardConvention.Apple),
    new KeyChord("h", KeyModifiers.Command), Replace, convention: KeyboardConvention.Standard)
```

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

Sur Photon, l'erreur est aussi l'état du champ : AppKit la lit comme `AXInvalid`, ce que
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
champ fermé montre avant un choix, et dessine le mot localisé du SDK quand il n'en a pas.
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

`TimePicker` reçoit `title:`, dessiné au-dessus du sélecteur comme le titre d'un champ, et `semanticLabel:`, qui n'est
jamais dessiné. `DateTimePicker` reçoit `dateTitle:` et `timeTitle:`, dessinés au-dessus de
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
culture.

### Sur un téléphone, le calendrier d'un sélecteur de date monte dans une sheet

*Depuis **0.2.0-preview.75***  <!-- eq:since 0.2.0-preview.75 symbol="SheetOpener" src="src/eQuantic.UI.Components" -->

Dans une fenêtre plus étroite que 600 dp, celle d'un téléphone, un `DatePicker` ouvre son calendrier dans un `BottomSheet`
qui monte du bord inférieur, là où le pouce l'atteint. À partir d'une fenêtre moyenne, il s'ouvre dans le panneau ancré
sous le champ. Le SDK décide par la classe de taille de la fenêtre, sur le web et sur Photon, et l'application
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
d'`AXCheckBox`, si bien que VoiceOver annonce l'état **dans la langue de l'utilisateur**, et le SDK
ne porte aucune chaîne "Checked"/"On" à lui.

### Un slider dit ce qu'il contient

*Depuis **0.2.0-preview.55***  <!-- eq:since 0.2.0-preview.55 symbol="record struct AdjustableValue" src="src/eQuantic.UI.Primitives" -->

Un `Slider` énonce sa VALEUR, pas seulement son nom : `aria-valuenow`, `aria-valuemin` et
`aria-valuemax` sur le web, et la valeur du nœud sémantique sur Photon, si bien que VoiceOver et
TalkBack annoncent la même chaîne. ARIA exige que `role="slider"` porte `aria-valuenow`. Quand le
nombre n'est pas ce qu'une personne dirait, `valueText` le dit en mots, et un lecteur annonce ces
mots À LA PLACE du nombre :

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

Un titre qui ne dit rien n'est un titre sur aucune cible : un titre vide, un titre d'espaces, ou un titre fait seulement
de contrôles, comme un sélecteur de compte. Placez un tel titre dans un `Group` avec un `Label`, et le libellé est le
titre, les contrôles restant des arrêts après lui. Un texte qui contient un lien nomme le titre par tous ses mots, et le
lien reste un arrêt après lui.
*Depuis 0.3.0-preview.3*.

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

#### Un titre qui ne nomme que son conteneur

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
prend aucun n'est lu par personne. Sur Photon son arrêt est une image aux limites de la partie. N'y enveloppez aucun
contrôle : un contrôle à l'intérieur prendrait encore un appui et un Tab sans
qu'aucun lecteur puisse dire à quiconque qu'il est là. Dans un `MergeSemantics`, la partie est l'un des mots que le
merge réunit.

#### Parmi les mots qui nomment

*Depuis **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="? a part its author named gives that name among the words that name, a rule rather than a symbol" -->

Un contrôle sans `Label` propre est nommé par ce qu'il contient, et un `LabelPart` et un `DescriptionPart` nomment et
décrivent par les mots qu'ils contiennent. Parmi ces mots, une partie que son auteur a nommée donne ce nom et rien de ce
qu'elle contient, sur le web comme sur Photon, comme un navigateur prend l'`aria-label` d'un enfant ou l'`alt` d'une
image : un `Semantics` avec un libellé, et un `Icon`, une `Image`, un `Vector` ou un `Drawing` qui en a un. Un bouton qui
contient `Icon(Icons.Close, label: "Close")` est « Close », et un dialogue dont le `LabelPart` contient
`Semantics(Text("x"), "Rename")` est « Rename ». Ce qu'un lecteur ignore, dans un `ExcludeSemantics`, ne donne rien.

### Une navigation dit OÙ VOUS ÊTES

*Depuis **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="class DestinationSemanticsTests" src="tests/eQuantic.UI.Web.Tests" -->

Dessinée comme une pilule et une teinte, la destination active n'est absolument rien pour un lecteur
d'écran : une barre annoncerait ses trois destinations de façon identique, "Activity, button",
"Search, button", "Profile, button". C'est le seul morceau d'état qu'une navigation existe pour
porter, et aucune des trois autres orthographes du vocabulaire ne peut le dire : une destination n'est pas
PRESSÉE (elle ne bascule pas), pas COCHÉE (rien n'est en train d'être choisi), et pas SÉLECTIONNÉE
(un onglet change un panneau ; une destination change où vous ÊTES).

Alors le vocabulaire a `PressableRole.Destination`, et `Link.Current` à côté pour l'idiome de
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
adossée au resx que la [voie de localisation](Localization-fr) remplit par culture. L'ensemble ne
contient aucune annonce de bascule ("Checked", "On") : l'état d'une case est `aria-checked`, et la
plateforme annonce l'état dans la langue de l'utilisateur, ce qu'aucun resx de notre part ne
pourrait égaler.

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

Portée : l'action « afficher le menu » d'un lecteur d'écran n'est pas encore offerte.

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

### Retenir le pointeur pendant un glisser

*Depuis **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="public bool HoldsPointer" src="src/eQuantic.UI.Primitives" -->

Chaque `PointerEvent` porte aussi son `Delta`, le `delta` de Flutter : la distance parcourue par le pointeur depuis son
événement précédent, en dp. Il vaut zéro sur un appui, un relâchement, une annulation et un défilement.

Une vue qui orbite, ou une valeur glissée de côté, doit continuer quand le curseur atteindrait le bord de l'écran. Avec
`holdsPointer: true`, un appui de la souris sur le listener retient le pointeur dès qu'il dépasse
`Touch.PressCancelSlop`, jusqu'à la fin de l'appui. Tant que le pointeur est retenu :

- le curseur disparaît ;
- les mouvements continuent d'arriver au-delà du bord ;
- chaque `Position` est là où serait le pointeur si l'écran n'avait pas de bord.

À la fin, le curseur réapparaît là où la retenue a commencé. Un clic n'est jamais retenu, ni un doigt ni un stylet.

```csharp
Listener(
    viewport,
    onPointerDown: _ => _orbitAtDown = _orbit,
    onPointerMove: e => SetState(() => _orbit += e.Delta.X * 0.4f),
    onPointerCancel: _ => SetState(() => _orbit = _orbitAtDown),
    behavior: HitTestBehavior.Opaque,
    holdsPointer: true)
```

Échap termine la retenue comme une annulation. Chaque listener qui suivait l'appui entend `onPointerCancel` et plus rien
de cet appui, si bien qu'une orbite revient où elle était, comme dans Blender. Le système qui reprend le pointeur (la
fenêtre qui le perd) termine la retenue de même.

Chaque cible retient le pointeur à sa façon :

- le navigateur, par son verrouillage du pointeur (pointer lock) ;
- Windows, en garant le curseur caché au centre de la fenêtre et en l'y ramenant après chaque mouvement ;
- macOS, en détachant le curseur de la souris.

Un navigateur qui refuse le verrouillage laisse le glisser non retenu, avec ses deltas : un cadre non autorisé à le
demander, ou une demande juste après que la personne en est sortie. Un téléphone le laisse aussi non retenu.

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
sur un bouton à l'intérieur d'un détecteur l'appuie toujours. Un écran sans détecteur n'est touché par rien de
tout cela.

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

### Un lien participe aussi

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="? the tap of a link became a press of the arena, which is a behaviour and has no name" -->

Le toucher d'un `Link`, et d'un passage de texte qui est un lien, concourt dans l'arène comme l'appui d'un bouton. Un
toucher sur un lien à l'intérieur d'un détecteur le suit toujours, et un geste qui gagne ne suit rien, où que le
pointeur se relâche. Un contrôle à l'intérieur du lien garde son propre toucher, et un contrôle désactivé ne le laisse
pas atteindre le lien.

## Focus : un composant tient le clavier

*Depuis **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class FocusNode" src="src/eQuantic.UI.Primitives" -->

Le focus du clavier est un objet que le composant tient, avec les noms de Flutter. Un `FocusNode` vit dans un champ,
comme un controller, et survit à chaque reconstruction. Remis à un `Focus` autour de n'importe quel enfant, il
représente le focus de cet enfant sur le web et sur Photon :

- `RequestFocus()` donne le clavier au premier arrêt de l'enfant, et `Unfocus()` le lui retire.
- `NextFocus()` et `PreviousFocus()` le déplacent vers l'arrêt que Tab et Maj+Tab atteindraient depuis l'endroit où il
  est.
- `HasFocus` est vrai tant qu'un arrêt sous le `Focus` a le clavier, et `HasPrimaryFocus` tant qu'un arrêt du nœud
  lui-même l'a (les arrêts qu'aucun `Focus` intérieur ne possède).
- `Changed` est déclenché chaque fois que l'une des deux réponses change, et le `onFocusChange` du `Focus` est appelé
  avec `HasFocus`, du plus extérieur vers l'intérieur, quoi qu'il ait déplacé le clavier : Tab, un appui, une demande,
  le navigateur, ou le contrôle qui quitte l'arbre.

```csharp
public sealed class FileSearch : StatefulComponent
{
    private readonly FocusNode _query = new();
    private readonly FocusNode _firstResult = new();
    private readonly FocusScopeNode _results = new();
    private string _text = "";
    private string _status = "";

    public override VisualNode Build(ComponentContext context) =>
        Column(gap: Space.S3, children:
        [
            Focus(focusNode: _query, child: TextInput(_text, value => SetState(() => _text = value), title: "Search")),
            Button("Show results", onPressed: () => _firstResult.RequestFocus()),
            FocusScope(node: _results, traversalEdgeBehavior: TraversalEdgeBehavior.ParentScope,
                child: Column(children:
                [
                    Focus(focusNode: _firstResult,
                        onFocusChange: hasFocus => SetState(() => _status = hasFocus ? "README.md" : ""),
                        child: Button("README.md", Variant.Ghost)),
                    Button("LICENSE", Variant.Ghost),
                ])),
            Text(_status),
        ]);
}
```
- **Une demande attend l'écriture.** `RequestFocus()` prend effet après la prochaine écriture de l'arbre, donc un
  contrôle que le même changement d'état retire est parti avant que le clavier ne bouge : un champ de renommage fermé
  par Entrée, puis la liste reprend le clavier. De deux demandes avant une écriture, la dernière l'emporte, et une
  demande faite avant qu'un `Focus` ait montré le nœud est honorée quand l'un le montre pour la première fois. Une
  demande ne fait rien défiler, comme celle de Flutter : l'arrêt reçoit le clavier là où il est, et un champ de texte
  amène son curseur à la vue ; Tab, `NextFocus()` et `PreviousFocus()` amènent à la vue l'arrêt qu'ils atteignent.
  `Unfocus()` avant l'écriture annule la demande du nœud lui-même.
- **Les réglages.** `Focus(canRequestFocus: false)` tient son enfant hors de Tab et de toute demande.
  `Focus(skipTraversal: true)` le tient hors de Tab seulement : `RequestFocus()` l'atteint encore. `autofocus: true`
  demande le clavier une fois, quand la position est construite pour la première fois, et pas quand sa portée a déjà
  le clavier. De plusieurs construites ensemble, la première dans l'ordre de l'arbre le prend. Un réglage doté d'une
  valeur est écrit sur le nœud à chaque construction ; laissé nul, la valeur du nœud lui-même tient.
- **Un `Focus` autour d'aucun contrôle** fait de son enfant un arrêt à part entière, que Tab atteint et auquel répond
  un raccourci `FocusScoped` placé dedans : un panneau qui prend Suppr. Un `Focus` autour de plusieurs contrôles est
  un groupe, et sa demande tombe sur son premier contrôle. Un contrôle désactivé compte toujours pour un contrôle : un
  `Focus` autour d'un champ désactivé n'est pas un arrêt, et Tab passe outre les deux. Un nœud qui ne peut pas prendre
  le clavier ne fait pas d'arrêt, et un clic ne le focalise pas.

### Le focus d'un champ est un nœud

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="FocusNode FocusNode { get; }" src="src/eQuantic.UI.Primitives" -->

Ce dans quoi une personne tape reçoit aussi son focus d'un `FocusNode`. `TextInput`, `FormInput`, `NumberInput`, `MoneyInput`,
`DatePicker`, `DateTimePicker` et `SearchField` prennent `focusNode:` et `autofocus:`, un `TextEntry` prend le sien du `Focus`
qui l'entoure, et un éditeur de code et une feuille en tiennent un
([Éditeur de code](CodeEditor-fr#le-focus-de-léditeur-est-un-nœud), [Spreadsheet](ListsAndData-fr#spreadsheet--la-grille-éditable)).
Un `Focus` autour d'un champ entend quand il prend le clavier et quand il le quitte :

```csharp
public sealed class SignIn : StatefulComponent
{
    private readonly FocusNode _email = new();
    private string _address = "";
    private string _problem = "";

    public override VisualNode Build(ComponentContext context) =>
        Column(gap: Space.S3, children:
        [
            Focus(onFocusChange: hasFocus => { if (!hasFocus) Check(); },
                child: TextInput(_address, value => SetState(() => _address = value), "Email", focusNode: _email, autofocus: true)),
            Text(_problem),
            Button("Sign in", onPressed: Submit),
        ]);

    private void Submit()
    {
        Check();
        if (_problem != "") _email.RequestFocus();
    }

    private void Check() => SetState(() => _problem = _address.Contains('@') ? "" : "An email address has an @ in it.");
}
```

- **Un autofocus n'interrompt jamais la frappe.** Un contrôle qui apparaît avec `autofocus: true` prend le clavier à un bouton,
  et le laisse à un champ, un éditeur de code ou une feuille de sa portée qui l'a. Une app qui montre un champ pendant que la
  personne tape dans un autre, et veut le clavier là, appelle le `RequestFocus()` du champ.
- **Le curseur.** Tab dans un champ d'une ligne sélectionne son texte, et un champ qui reçoit le clavier pour la première fois
  par une demande ou un autofocus a son curseur à la fin du texte. Un champ qui sélectionne au focus sélectionne dans les deux cas.
- **Un champ désactivé** ne peut pas recevoir le clavier, pas plus qu'un champ dans `Focus(canRequestFocus: false)`.
- **Pendant qu'une autre fenêtre a le clavier** aucun nœud n'a le focus : `HasFocus` est faux et `onFocusChange` l'entend, et le
  nœud le retrouve quand la fenêtre le retrouve. Une app de téléphone le garde, comme celle de Flutter.

### Un parcours, et ses bords

Tab, Maj+Tab, `NextFocus()` et `PreviousFocus()` déplacent le clavier selon une règle, écrite une fois et exécutée par
les deux cibles : les arrêts du `FocusScope` le plus intérieur autour de celui qui a le focus, dans l'ordre de la cible
(l'ordre de peinture de Photon, l'ordre du document sur le web). Après le dernier arrêt d'une portée, ou avant le
premier, son `TraversalEdgeBehavior` décide :

- `ClosedLoop`, la valeur par défaut d'un `FocusScope`, boucle à l'intérieur de la portée.
- `ParentScope` continue dans la portée qui l'entoure, depuis la place de la portée : Tab sur le dernier résultat
  atteint ce qui suit les résultats.
- `Stop` laisse le clavier où il est.

Un `FocusScopeNode` porte le `TraversalEdgeBehavior` de la portée et son `FocusedChild` ; `RequestFocus()` sur lui
donne le focus à cet enfant, ou au premier arrêt de la portée. Une portée sans nœud en reçoit un, gardé à sa place. Une
couche modale ouverte (`Dialog`, `Drawer`, `BottomSheet`) est une portée en boucle fermée du même parcours, et c'est
ainsi que le clavier reste dedans.

Le bord de la racine appartient à chaque cible :

- **Sur Photon** le parcours boucle : Tab sur le dernier contrôle de la fenêtre atteint le premier.
- **Sur le web** il quitte la page : après le dernier contrôle, le Tab du navigateur lui-même emmène le clavier hors de
  la page, comme sur n'importe quelle page. Un Tab que le contrôle focalisé consomme, l'indentation d'un éditeur de
  code, ne déplace rien.
- **Sur le web le premier Tab est celui du navigateur.** Sans rien de focalisé et sans dialogue ouvert, le Tab part
  de là où se trouve la personne (un clic dans le texte de la page, un lien vers une section, un retour depuis la barre
  du navigateur), dans l'ordre de la page, en sautant les contrôles que le parcours saute. À partir de là, le parcours
  mène, comme partout ailleurs.
- **Le contenu que le SDK ne possède pas** reste atteignable sur le web, dans l'ordre du Tab du navigateur lui-même :
  l'`input` ou le lien brut d'un `HtmlElement`, un `iframe`, dont le Tab du navigateur parcourt le document avant de
  revenir, et un `select` natif.

### Se déplacer par direction

*Depuis **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="bool FocusInDirection" src="src/eQuantic.UI.Primitives" -->

`FocusInDirection(TraversalDirection)` amène le clavier à l'arrêt le plus proche au-dessus, à droite, au-dessous ou à
gauche de celui qui l'a, parmi les arrêts de sa portée, après la prochaine écriture, comme le fait `NextFocus()`. La
décision revient à l'unique gestionnaire sur les deux cibles, prise d'après l'endroit où chaque arrêt est dessiné,
comme la prend la politique directionnelle de Flutter :

- un arrêt compte quand son centre se trouve au-delà du bord de l'arrêt focalisé dans ce sens ;
- les arrêts de la colonne de l'arrêt focalisé (vers le haut ou vers le bas) ou de sa ligne (vers la gauche ou vers la
  droite) l'emportent, le plus proche d'abord ;
- s'il n'y en a aucun, l'emporte l'arrêt dont le bord le plus proche est le moins éloigné en travers du mouvement.

Vers le bas depuis le 7 d'un pavé numérique, on atteint le 0 large qui est dessous, ce que l'ordre de Tab ne ferait
jamais. Vers le haut juste après vers le bas reprend le même chemin en sens inverse, jusqu'à la touche que le mouvement
vers le bas a quittée, tant que le clavier reste là où il l'a mis : un clic ou un Tab entre les deux recommence
l'historique. Sans rien de focalisé, le premier arrêt dans ce sens prend le clavier, le plus haut vers le bas.

Rien n'associe les flèches par défaut. Sur chaque cible elles appartiennent déjà à ce qui a le clavier (les lignes d'une
liste, un curseur, le point d'insertion d'un champ), et sur le web au défilement de la page. Un composant les associe là
où sa mise en page a deux dimensions :

```csharp
public sealed class Keypad : StatefulComponent
{
    private static readonly string[] Names = ["1", "2", "3", "4", "5", "6", "7", "8", "9", "0"];
    private readonly FocusNode[] _keys = [.. Names.Select(_ => new FocusNode())];
    private string _typed = "";

    public override VisualNode Build(ComponentContext context)
    {
        VisualNode keypad = Column(gap: Space.S2, children:
        [
            Row(gap: Space.S2, children: [KeyCap(0), KeyCap(1), KeyCap(2)]),
            Row(gap: Space.S2, children: [KeyCap(3), KeyCap(4), KeyCap(5)]),
            Row(gap: Space.S2, children: [KeyCap(6), KeyCap(7), KeyCap(8)]),
            KeyCap(9),
        ]);
        keypad = Shortcut(keypad, KeyChord.ArrowUp, () => Move(TraversalDirection.Up), focusScoped: true);
        keypad = Shortcut(keypad, KeyChord.ArrowRight, () => Move(TraversalDirection.Right), focusScoped: true);
        keypad = Shortcut(keypad, KeyChord.ArrowDown, () => Move(TraversalDirection.Down), focusScoped: true);
        keypad = Shortcut(keypad, KeyChord.ArrowLeft, () => Move(TraversalDirection.Left), focusScoped: true);
        return Column(gap: Space.S3, children:
        [
            FocusScope(keypad, traversalEdgeBehavior: TraversalEdgeBehavior.ParentScope),
            Text(_typed),
        ]);
    }

    private VisualNode KeyCap(int key) =>
        Focus(focusNode: _keys[key],
            child: Button(Names[key], Variant.Secondary, onPressed: () => SetState(() => _typed += Names[key])));

    private void Move(TraversalDirection direction)
    {
        foreach (var key in _keys)
        {
            if (!key.HasPrimaryFocus) continue;
            key.FocusInDirection(direction);
            return;
        }
    }
}
```

La portée du pavé déclare `ParentScope` pour Tab, donc Tab continue après la dernière touche. La valeur par défaut d'un
`FocusScope` fait boucler Tab à l'intérieur, comme le veut une boîte de dialogue, et retiendrait le clavier dans le
pavé.

Quand aucun arrêt de la portée ne se trouve dans ce sens, son `DirectionalTraversalEdgeBehavior` décide :

- `Stop`, la valeur par défaut, comme celle de Flutter, laisse le clavier où il est, et `FocusInDirection` répond false.
- `ClosedLoop` atteint l'arrêt le plus éloigné dans l'autre sens.
- `ParentScope` continue parmi les arrêts de la portée englobante, la page étant la portée qui englobe la plus
  extérieure.

`FocusScope(directionalTraversalEdgeBehavior: …)` le règle, comme `traversalEdgeBehavior` règle celui de Tab. Une couche
modale garde le mouvement en elle. L'écran `/focus` du dashboard a un pavé numérique dont les flèches déplacent le
clavier par direction.
