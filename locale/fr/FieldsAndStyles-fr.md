# Champs et styles

> 🌐 Cette page en : [English](FieldsAndStyles) · [Português](FieldsAndStyles-pt-BR) · [Español](FieldsAndStyles-es) · **Français** · [Deutsch](FieldsAndStyles-de)

Un champ pour chaque sorte de valeur qu'un formulaire demande, et comment un composant reçoit un
style propre à l'app et un builder pour les parties qu'il répète. Le catalogue des composants est
dans [Composants](Components-fr).

## Valeurs typées : un champ pour chaque sorte de valeur

Une valeur qui a un type n'est jamais saisie dans une zone de texte libre. Le champ dit ce qu'il
reçoit, et chaque cible donne à la personne le clavier, le remplissage automatique et la lecture que
cette sorte demande.

### Un champ de texte prend chaque réglage en argument

*Depuis **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="bool selectOnFocus = false" src="src/eQuantic.UI.Primitives" -->

`TextEntry`, `TextInput`, `NumberInput` et `MoneyInput` prennent chaque réglage en argument, comme leurs
constructeurs, donc un champ est un appel et jamais un initialiseur :

```csharp
TextEntry(name, Rename, label: "Name", onSubmit: Commit, autofocus: true, selectOnFocus: true)
TextInput(email, SetEmail, "Email", disabled: saving, onFocusChanged: Check)
NumberInput(quantity, SetQuantity, "Quantity", disabled: saving)
```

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
plus : sans `min`, ils acceptent une valeur négative, donc un champ qui n'est jamais négatif dit `min: 0`.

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

### Un état change la forme et la taille d'une boîte

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="public CornerRadii? CornerRadius { get; init; }" src="src/eQuantic.UI.Primitives/Nodes/StyleDiff.cs" -->

Un `StyleDiff` déclare les coins d'une boîte (`CornerRadius`) ainsi que le `Width` et le `Height` de la boîte elle-même :
un bouton peut changer de forme tant qu'il est pressé et la poignée d'un interrupteur peut grandir, à partir de boîtes,
sans code d'animation.

```csharp
var primary = context.Theme.Colors(Variant.Primary);
var handle = Box(new BoxStyle
{
    Width = 16,
    Height = 16,
    CornerRadius = new CornerRadii(Radius.Full),
    Background = primary.Base,
    Transition = TransitionSpec.Of(StyleChannels.Size, Motion.Press),
    Pressed = new StyleDiff { Width = 28, Height = 28 },
});

Pressable(Box(new BoxStyle { Width = 52, Height = 32, Padding = EdgeInsets.Symmetric(8, 0) },
    Row(cross: CrossAlign.Center, height: SizeValue.Fill, children: [handle])),
    onPressed: Toggle, label: "Sync")

Pressable(Box(new BoxStyle
{
    Height = 40,
    Padding = EdgeInsets.Symmetric(Space.S5, 0),
    CornerRadius = new CornerRadii(Radius.Full),
    Background = primary.Base,
    Foreground = primary.OnBase,
    Transition = TransitionSpec.Of(StyleChannels.Size, Motion.Press),
    Pressed = new StyleDiff { CornerRadius = new CornerRadii(8) },
}, Text("Save")), onPressed: Save)
```

- **La taille est le rectangle de la boîte, autour de son centre.** Le contenu de la boîte est disposé dans le nouveau
  rectangle et rien autour d'elle ne bouge : son parent la place à sa taille au repos. Un `Transform` dans le même diff
  s'applique au nouveau rectangle, si bien qu'une poignée qui s'élargit depuis le bord où elle repose s'écrit
  `new StyleDiff { Width = 34, Transform = Transform2D.Translate(3.5f, 0) }` sur une boîte de 27 de large.
- **La boîte déclare ses deux côtés.** Le `Width` ou le `Height` d'un état demande une boîte dont le `Width` et le
  `Height` propres sont des nombres, quel que soit le côté que l'état change. Toute autre boîte échoue là où elle est
  dessinée, avec une `InvalidOperationException` qui nomme le membre. Une apparence `Collapsed` et le `ScrolledStyle` d'un
  en-tête épinglé n'acceptent pas de taille.
- **Les deux glissent avec la transition de la boîte**, quand elle nomme `StyleChannels.Size`, que `All` comprend. Une
  boîte dont la transition ne le nomme pas change d'un coup, comme toute boîte pour qui a demandé moins de mouvement. Quand un état
  nomme des coins et que la boîte déclare sa largeur ou sa hauteur, un coin glisse tel qu'il est dessiné, d'abord limité à
  la moitié du plus petit côté de la boîte. Toute autre boîte fait glisser les rayons tels qu'écrits : un changement
  depuis un coin entièrement arrondi n'apparaît que vers la fin.
- **L'apparence d'une partie les déclare aussi.** `PartDiff` a `CornerRadius`, `Shape` (un palier de l'échelle de formes
  du thème, les coins l'emportant sur lui), `Width` et `Height`, et `PartStyle` a `Width` et `Height`, la taille qu'un
  état remplace. Une apparence plus proche qui nomme un `Shape` sans coins écarte les coins situés dessous. Les boutons de
  `MaterialTheme` prennent le petit palier du thème tant qu'ils sont pressés :

```csharp
theme.With(button: new ButtonTheme
{
    Container = new() { All = new() { Pressed = new() { Shape = ShapeScale.Small } } },
})
```

### L'icône d'un bouton a son propre aspect

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="public VariantStyles? Icon" src="src/eQuantic.UI.Primitives/Theme/ButtonTheme.cs" -->

`ButtonTheme.Icon` est une apparence par variante pour ce qui précède le libellé d'un bouton, le nœud de tête ou le
spinner de chargement : son encre, sa taille d'icône, et ce que le survol, le focus, la pression et la condition
désactivée du bouton y changent. L'icône suit les états du BOUTON, à part du libellé :

```csharp
var brand = ThemeColor.Of(ColorRole.Base, Variant.Primary);

Button("Save", Variant.Ghost, leading: Icon(Icons.Check), onPressed: Save, style: new ButtonTheme
{
    Icon = new() { Ghost = new() { Hover = new() { Foreground = brand }, Pressed = new() { Foreground = brand } } },
})
```

Un thème la déclare pour tous les boutons (`theme.With(button: …)`), et le `style` de l'instance l'emporte sur celui du
thème. Là où l'apparence ne déclare rien, ce qui précède le libellé est dessiné dans l'encre du conteneur.
`MaterialTheme` y déclare l'icône désactivée, on-surface à 0.38 à côté d'un libellé en on-surface-variant à 0.38. Une
icône placée dans le contenu du libellé suit le conteneur.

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
  couleur et son type, si bien qu'un builder qui répond `Text(labels[i])` dessine comme l'onglet sans builder. Le
  texte de la partie reste son nom accessible : un élément réduit à une icône se nomme avec le `label` de
  l'icône. `AppBar`, `Pagination` et `PageIndicator` ne répètent rien de vous et ne reçoivent pas de builder.
- **Trois fabriques.** `Breadcrumb`, `Pagination` et `PageIndicator` ont chacun la fabrique `UI` qui reflète son
  constructeur. Dans un fichier qui importe la surface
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
nœud, donc `AppBar("Inbox")` compile, et `AppBar(Text("Inbox"))` dit la même chose. La barre garde son chrome
et remet au titre sa couleur, son type et une seule ligne, et à tout ce qu'elle dessine son encre et la taille de
l'icône, de sorte qu'un nœud que vous passez se dessine comme une chaîne. Les actions sont des nœuds
quelconques et la barre ne plafonne rien : la recommandation de Material de trois, puis un menu de débordement, reste
dans le commentaire de documentation comme recommandation, et le constructeur en accepte une quatrième.

Le titre reste le titre de niveau 1 de l'écran, quoi qu'il contienne, sauf si la barre
[dit un autre niveau](Components-fr#un-titre-nomme-lécran) : la barre l'enveloppe dans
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
