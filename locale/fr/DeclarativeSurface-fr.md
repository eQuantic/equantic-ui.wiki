# La surface déclarative (écrire sans `new`)

> 🌐 Cette page en : [English](DeclarativeSurface) · [Português](DeclarativeSurface-pt-BR) · [Español](DeclarativeSurface-es) · **Français** · [Deutsch](DeclarativeSurface-de)

Un écran, ce sont de simples expressions C# : pas de langage de balisage, pas de cérémonie de
builder, et pas de `new` :

```csharp
public override VisualNode Build(ComponentContext context) =>
    Column(gap: Space.S4, children: [
        Text($"Count: {_count}", TypeRole.Display, context.Theme.TextPrimary),
        Row(gap: Space.S3, children: [
            Button("Up", onPressed: () => SetState(() => _count++)),
            Button("Reset", Variant.Outline, onPressed: () => SetState(() => _count = 0)),
        ]),
    ]);
```

Chaque nom là-dedans est une **méthode factory** nommée exactement comme le type qu'elle renvoie. Il
n'y a aucun import à écrire : le SDK met la surface du framework à portée dans chaque fichier de
votre projet, et vos propres composants la rejoignent automatiquement (voir plus bas).

Comme les styles sont des valeurs typées et non des chaînes CSS, le compilateur vérifie toute
l'interface, layout et styles compris, et la même classe se rend sur le web et en natif via
[Photon](Photon-fr).

## Le contrat

- Une factory est **nommée exactement comme son type**. `Column`, `Text`, `Button`.
- Elle **reflète un constructeur paramètre pour paramètre** (mêmes noms, même ordre, mêmes valeurs
  par défaut), si bien que les arguments nommés passent entre `new X(…)` et `X(…)` sans changement.
- Après les paramètres reflétés, une factory peut prendre une **queue sémantique** facultative : des
  paramètres qui correspondent chacun à une propriété publique *init-only* du nœud (même nom, même
  type) et qui sont appliqués via un initialiseur d'objet. C'est ainsi qu'un écran déclaratif énonce
  ce que les constructeurs ne portent délibérément pas :
  `Slider(value, onChanged, min:, max:, step:, label:)` et `LiveRegion(child, urgency:, label:)`.
- Un réglage passe de la queue au **constructeur**, que la fabrique reflète alors (#2122) : `TextEntry(value, onChanged, label:, placeholder:, disabled:, obscure:, description:, invalid:, onSubmit:, onFocusChanged:, kind:, formatter:, role:, autofocus:, selectOnFocus:, lines:)` prend ainsi chaque réglage d'un champ de texte, et `Pressable(child, onPressed, label:, selected:, disabled:, expanded:, role:, canRequestFocus:, mixed:, treePlace:)` et `Link(destination, child, label:, current:, opensBeside:, keepsPosition:)` prennent chacun des leurs. Un initialiseur qui en fixe un ne compile plus.
- Les nœuds conteneurs prennent un paramètre **`children`** final, écrit comme une expression de
  collection.
- **Il n'y a pas de surcharges.** La surface se transpile en un jumeau JavaScript, et les méthodes JS
  ne peuvent pas se surcharger, donc chaque type a UNE factory canonique.

### Chaque fabrique prend une clé

*Depuis **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="string? key = null, VisualNode[]? children = null" src="src/eQuantic.UI.Components" -->

La clé d'un nœud est son identité parmi ses frères, et chaque fabrique la prend comme sa dernière queue, avant les
`children` d'un conteneur : celles du SDK et celles que le générateur écrit pour vos propres composants. Une liste
munie de la clé de ce qu'elle montre garde l'élément de chaque item quand une reconstruction insère, retire ou
réordonne ses items, sur le web et sur Photon, avec le focus, le défilement et l'état que l'élément portait.

```csharp
Column(children: [.. orders.Select(order =>
    Pressable(Text(order.Title), () => Open(order), label: order.Title, key: order.Id))])
```

Sans clé, chaque élément reste à sa place et prend l'item qui s'y trouve désormais. Un composant dont le constructeur
prend une `key` à lui la garde comme celle que sa fabrique reflète. (#2500)

### Le layout, ce sont des paramètres, pas un initialiseur

*Depuis **0.2.0-preview.13***  <!-- eq:since 0.2.0-preview.13 symbol="public Row(float gap = 0, MainAlign main" -->

```csharp
Row(gap: Space.S3, main: MainAlign.SpaceBetween, cross: CrossAlign.Start, children: [ … ])
Column(gap: Space.S2, wrap: true, runGap: Space.S4, children: [ … ])
Text("42", TypeRole.Display, align: TextAlignment.Center, tabular: true)
```

### La sémantique aussi, ce sont des paramètres

*Depuis **0.2.0-preview.45***  <!-- eq:since 0.2.0-preview.45 symbol="bool? selected = null, bool disabled = false" -->

Un bouton à icône seule que VoiceOver peut nommer, un élément de navigation qui ÉNONCE qu'il est
sélectionné, le lien vers la page où se trouve le lecteur, tout cela est atteignable sans quitter la
forme factory :

```csharp
Pressable(Icon(Icons.Search), onPressed: Search, label: "Search", selected: true)
Link("/inbox", Icon(Icons.Mail), label: "Inbox", current: true)
TextEntry(_password, OnPassword, label: "Password", obscure: true)
```

#### Un appui qui laisse le focus où il était

*Depuis **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="PressableRole role = PressableRole.Button, bool canRequestFocus = true" src="src/eQuantic.UI.Components" -->

Un contrôle pressé pendant que le clavier reste où il est, le bouton d'une barre de mise en forme à
côté du texte qu'il met en forme ou une rangée de suggestions sous un champ, le dit avec
`canRequestFocus: false` : la pression s'exécute, et le focus reste où il était.

```csharp
Pressable(Icon(Icons.Check), onPressed: Apply, label: "Apply", canRequestFocus: false)
```

### Le layout aussi, ce sont des paramètres

*Depuis **0.2.0-preview.46***  <!-- eq:since 0.2.0-preview.46 symbol="SizeValue width = default, SizeValue height = default," src="src/eQuantic.UI.Components" -->

Un conteneur qui remplit son parent (le layout le plus courant qui soit) se passe lui aussi de `new` :
`Column`, `Row`, `Grid`, `Stack`, `ScrollView` et `ListView` prennent `width` et `height` avant
`children` (un `SizeValue` ; les omettre vaut Hug, exactement ce que signifie un initialiseur sans
eux), et `Pressable` prend son `role` composite.

```csharp
Row(gap: Space.S2, width: SizeValue.Fill, children: [ … ])
Column(height: SizeValue.Fill, children: [ ScrollView(list, height: SizeValue.Fill) ])
Pressable(Text("Overview"), Select, selected: true, role: PressableRole.Radio)
```

### Et les contrôles de réglages

*Depuis **0.2.0-preview.46***  <!-- eq:since 0.2.0-preview.46 symbol="new Switch(on, onChanged) { Label = label, Disabled = disabled }" src="src/eQuantic.UI.Components" -->

Trois autres, selon la même règle. Un `Switch` s'annonce et devient inerte pendant qu'un lot
s'applique ; une `Checkbox` devient inerte aussi ; et `SegmentedControl` a sa propre factory, si bien
qu'une bande d'onglets s'écrit sans `new`.

```csharp
Switch(on: item.Enabled, onChanged: Toggle, label: item.Name, disabled: applying)
Checkbox(includeSystem, onChanged: Flip, title: "Include system files", disabled: scanning)
SegmentedControl(["Apps", "Login items"], selected, onChanged: Pick, stretch: false)
```

Une liste d'interrupteurs sans noms est une liste de contrôles identiques pour une technologie
d'assistance, et c'est pourquoi `label` est le premier d'entre eux.

### Un lien a besoin d'un endroit où arriver

*Depuis **0.2.0-preview.46***  <!-- eq:since 0.2.0-preview.46 symbol="public string? Bookmark" src="src/eQuantic.UI.Primitives" -->

`Bookmark` nomme un endroit d'un écran qu'un lien peut atteindre : `Link("#features", …)` arrive au
nœud qui dit `Bookmark = "features"`.

```csharp
new Box(SectionStyle, Column(children: [ … ])) { Bookmark = "features" }
```

Ce n'est délibérément **pas** `Key`, et la confusion a coûté à un site toute la navigation de sa
landing plus le rail "Sur cette page" de ses docs : une Key est une identité de réconciliateur,
unique seulement entre VOISINS, et dans une liste elle vaut typiquement "1", "2", "3", et projeter
cela sur un nom valable pour tout l'écran entre en collision dès la première liste répétée. Un nœud
peut porter les deux.

Rien ne valide la valeur au-delà du vide, à dessein : les bookmarks sont fréquemment GÉNÉRÉS (un
rail de docs fabrique le slug des titres qu'il trouve), et refuser un doublon au build ferait échouer
une page parce que la source qu'elle rend a gagné un titre répété.

Sur le web il devient l'`id` de l'élément, et le réalisateur lui donne **de la place pour atterrir** :
un navigateur fait défiler une cible tout en haut, donc sous un en-tête collant elle arriverait
cachée. Le décalage est mesuré depuis le collant que l'application a déjà déclaré, jamais un nombre
répété dans la page : un site a une nav de 60dp sur sa landing et une topbar de 56dp dans ses docs et
n'en déclare aucune. Sur Photon c'est inerte aujourd'hui : un bookmark est un endroit où défiler, et
le défilement programmatique reste à venir.

### Ce qui est aussi un paramètre, et ce qui ne l'est pas

`Stack` prend deux boutons avant `children`, donc son children est nommé,
`Stack(Alignment.Center, children: [ … ])`, comme celui de tous les autres conteneurs.

`Row` et `Column` prennent `main`, `cross`, `wrap`, `runGap` et `padding` ; `Text` prend `align`,
`mono`, `tabular` et `styleOverride`. Ce sont des paramètres, pas des propriétés init-only, parce que
fixer une propriété veut dire un initialiseur d'objet, ce qui veut dire `new`, et `new` est
exactement ce que cette surface supprime : une rangée qui centre son contenu reste dans la surface.

Largeur, hauteur, fond et rayon de coin ne sont délibérément **pas** des paramètres d'un flex : un
flex qui les porte est une `Box` enveloppant un flex, et les propriétés le disent déjà.

`styleOverride` sur `Text` est la sortie d'une échelle typographique fermée. Les crans sont le bon
défaut et un design qui les dépasse partout a cessé d'avoir une échelle, mais une échelle fermée sans
sortie se contourne en imbriquant un `HtmlElement` brut, ce qui est pire, parce que cela ne marche
que sur une cible.

`children` est en dernier (le contrat des conteneurs), donc les boutons se placent entre lui et `gap`,
et un appel qui passe `gap` par position nomme son children : `Column(Space.S3, children: [ … ])`.

Les propriétés `init` plus rares gardent la forme constructeur + initialiseur ; les factories sont du
sucre au-dessus des mêmes types, jamais une seconde API :

```csharp
Box(new BoxStyle { Padding = EdgeInsets.All(Space.S4), Background = theme.Surface },
    Text("Still the same Box", TypeRole.BodyM))
```

Les records de valeur (`GridTrack`, `DialogAction`, `NavItem`) n'ont délibérément **aucune**
factory : ce sont des données, et un `new(…)` typé par la cible se lit déjà bien.

## Vos propres composants la rejoignent

Définissez un composant ; le build génère sa factory. Rien à enregistrer, rien à importer :

```csharp
// Components/StatTile.cs
public sealed class StatTile : StatelessComponent
{
    public StatTile(string label, string value) { Label = label; Value = value; }
    public string Label { get; init; }
    public string Value { get; init; }
    public override VisualNode Build(ComponentContext context) => /* … */;
}
```

```csharp
// Pages/HomePage.cs, pas de using, pas de new
Row(gap: Space.S3, children: [
    StatTile("Count", $"{_count}"),
    StatTile("Doubled", $"{_count * 2}"),
])
```

Un générateur de source lit la compilation, trouve les composants, et écrit une classe statique
`AppUI` plus le `global using static` qui la met à portée. Il reste au pas de vos composants parce
qu'il est généré à partir d'eux.

**Les pages n'ont pas de factory.** Une `[Page]` est atteinte par sa route, jamais composée à la
main.

### Les composants d'un projet référencé la rejoignent aussi

*Depuis **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="_EQuanticFactoryReferences" src="src/eQuantic.UI.Sdk" -->

```csharp
// SharedLibrary.Web/Pages/HomePage.cs : Wordmark est déclaré dans la bibliothèque de classes qu'elle référence
Column(gap: Space.S4, children: [
    Wordmark(),
    Text(Strings.Title, TypeRole.Heading),
])
```

Un composant déclaré dans une bibliothèque de classes que l'app référence avec un `ProjectReference`
reçoit sa factory comme ceux de l'app elle-même, sans réglage et sans attribut. Le build sait déjà
quelles références viennent de projets (celles qu'il compile depuis les sources pour le navigateur) et
remet cet ensemble au générateur, qui lit leurs composants publics avec les mêmes règles. Un composant
venu d'un paquet n'en reçoit aucune : le navigateur n'a pas de module de lui à construire. Quand l'app
et une bibliothèque déclarent un composant du même nom, celui de l'app garde la factory, et EQ3102
nomme l'autre. La surface reste dans le namespace de votre app.

### Dans une app Photon aussi

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="_EqFactoryReferences" src="src/eQuantic.UI.Sdk.Native" -->

```csharp
// Screens/HomeScreen.cs d'une app Photon : le StatTile ci-dessus, sans using, sans new
Row(gap: Space.S3, children: [
    StatTile("Count", $"{_count}"),
    StatTile("Doubled", $"{_count * 2}"),
])
```

Une app construite avec `eQuantic.UI.Sdk.Native` reçoit ses factories selon les mêmes règles : celles de ses propres
composants, et celles des composants publics des projets qu'elle référence. Un fichier compilé par une app web et
par une app Photon se lit donc de la même façon dans les deux. Une classe `[FormModel]` y reçoit aussi son
formulaire, comme l'explique [Formulaires](Forms-fr). Le réglage ci-dessous retire les factories, et les
formulaires restent.

### Un membre `required` se définit avec `new`

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="AFactoryCanCall" src="src/Shared" -->

```csharp
public sealed class Invoice : StatelessComponent
{
    public required string Number { get; init; }
    public override VisualNode Build(ComponentContext context) => Text(Number);
}

public static class Orders
{
    public static VisualNode First() => new Invoice { Number = "2026-041" };
}
```

Un composant qui a un membre `required` ne reçoit pas de factory, ni dans une app web ni dans une app Photon : la factory
prend les paramètres du constructeur, et ce membre revient à l'appelant, dans l'initialiseur. Faites du membre un paramètre
du constructeur pour avoir la factory, ou faites en sorte que [le constructeur que la factory
reflète](#quel-constructeur-est-reflété) le définisse et le dise avec `[SetsRequiredMembers]`.

Un constructeur qui prend un `ref` ou un `out` laisse aussi son composant sans factory, et un tel composant se compose
lui aussi avec `new`.

### Quel constructeur est reflété

Le **plus large**, la même règle que le transpileur applique quand il réduit les surcharges de
constructeur, pour que la factory et le constructeur émis ne se contredisent jamais. Quand le plus
large n'est pas celui que vous voulez offrir, élisez-en un autre :

```csharp
public sealed class Badge : StatelessComponent
{
    [UiFactory]
    public Badge(string label) { … }              // ← celui-ci reçoit la factory
    public Badge(string label, int count, bool dot) { … }
}
```

### Diagnostics

| Code | Sévérité | Signification |
|---|---|---|
| `EQ3101` | Erreur | Deux constructeurs d'un composant portent `[UiFactory]`. Une élection a besoin d'un seul vainqueur. |
| `EQ3102` | Avertissement | Deux composants partagent un nom, donc un seul peut posséder cette factory. Renommez-en un, ou construisez l'autre avec `new`. |

### Le désactiver

```xml
<PropertyGroup>
  <EqGenerateFactorySurface>false</EqGenerateFactorySurface>
</PropertyGroup>
```

Vos composants se composent alors avec `new`, exactement comme avant.

## Le seul angle vif : une factory masque son type

Une méthode nommée comme un type **masque ce type** dans tout fichier où la surface est à portée.
Cela ne mord que sur les types qui arrivent par un `using`, c'est-à-dire ceux du framework, pas les
vôtres :

```csharp
Spacer.Fixed(34)   // ✗ CS0119 : `Spacer` se lie à la méthode factory
Panel.Empty("x")   // ✓ votre propre type, déclaré dans votre propre namespace, gagne
```

C# résout les noms déclarés dans le **namespace courant** avant les imports `using static`, donc vos
propres composants ne sont jamais masqués par leurs propres factories, et vous n'avez jamais besoin
du contournement ci-dessous.

Cela vaut dans le namespace du composant lui-même. Depuis un autre, où un fichier fait venir le composant
par un `using` en tête, la fabrique et le type arrivent au même niveau et C# retiendrait la méthode,
ce qui ferait de `ProductEditor.Toggled(true)` un CS0119 là. Le générateur écrit donc un alias
`global using` pour chacun de vos composants qui déclare un membre statique, qui l'emporte sur les
deux, et la fabrique répond toujours à un appel du nom. Il n'en écrit aucun pour un composant nommé
comme un type qu'un de vos
fichiers importe d'ailleurs (`Timer`, à côté de `System.Threading`), où l'alias changerait le sens de ce
fichier.

Les statiques propres au framework qui se trouvent derrière un nom de factory reçoivent une factory
sous un nom à eux :

| Au lieu de | Écrivez |
|---|---|
| `Spacer.Fixed(34)` | `Gap(34)` |
| `Badge.AsDot(variant)` | `DotBadge(variant)` |

Un test de conformité parcourt chaque factory, cherche des statiques sur le type qu'elle masque, et
échoue en les nommant jusqu'à ce que chacun ait une factory nommée, si bien qu'un troisième ne peut
pas apparaître sans qu'on le remarque.

### Un glyphe de pack, par le même `Icon`

*Depuis **0.2.0-preview.57***  <!-- eq:since 0.2.0-preview.57 symbol="static Icon Icon(IconGlyph glyph" -->

Un glyphe de pack n'a pas besoin d'une factory à lui : `Icon` a **un** constructeur, qui prend
l'`IconGlyph` que distribue un paquet d'icônes, et l'enum `Icons` curé du framework se convertit en
`IconGlyph`, donc l'`Icon(...)` reflété dessine les deux : voir
[Icônes](Icons-fr#des-glyphes-de-pack-à-écriture-unique).

```csharp
using eQuantic.UI.MaterialSymbols;

Icon(MaterialSymbolsIcons.PlayArrowRounded)       // le catalogue de n'importe quel paquet d'icônes
Icon(Icons.Check)                                  // l'ensemble curé
```

## Comment cela atteint le navigateur

La surface générée est écrite sur le disque (`EmitCompilerGeneratedFiles`) parce qu'**eqc lit des
fichiers, pas la compilation C#** : une factory que votre page appelle doit faire partie de ce que
voit le transpileur, sinon l'appel ne résout rien et le JavaScript émis se dégrade en silence. Elle
est ensuite transpilée en modules comme une classe sans état, une fonction par factory, donc `AppUI$statTile(…)`
existe dans le bundle à côté de `UI$column(…)`, et une page importe les factories qu'elle appelle et aucune autre.

> **Les restes d'un générateur partent avec lui.** Le compilateur ne supprime aucun fichier généré,
> donc un composant que vous supprimez, ou un générateur que vous renommez ou retirez, laisserait sa
> dernière sortie derrière lui pour qu'eqc la lise : un type fantôme, ou une seconde copie d'un type
> vivant. Le SDK les retire lui-même : après une compilation qui tourne, un fichier généré que cette
> compilation n'a pas écrit est supprimé, et le log du build le nomme. Aucun `dotnet clean` n'est
> nécessaire.

## Voir aussi

- [Composants write-once](WriteOnceComponents-fr) : l'architecture sur laquelle repose la surface
- [Composants](Components-fr) : le catalogue auquel correspond chaque factory
- [Design System](DesignSystem-fr) : les tokens typés dont sont faits les arguments
