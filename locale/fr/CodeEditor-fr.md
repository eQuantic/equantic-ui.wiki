# Éditeur de code

> 🌐 Cette page en : [English](CodeEditor) · [Português](CodeEditor-pt-BR) · [Español](CodeEditor-es) · **Français** · [Deutsch](CodeEditor-de)

`CodeBlock` montre du code et `CodeEditor` l'édite, avec les touches, la barre de recherche et
l'annulation qu'une personne attend d'un éditeur de code. Les deux dessinent le même arbre sur le web
et sur Photon.

```csharp
[Page("/editor")]
public sealed class EditorPage : StatefulComponent
{
    private string _code = "var total = items.Sum(item => item.Price);";
    private string _position = "Ln 1, Col 1";

    public override VisualNode Build(ComponentContext context) => Column(gap: Space.S3, children:
    [
        new CodeEditor(_code, "csharp")
        {
            Height = 320,
            OnChanged = code => _code = code,
            OnSelectionChanged = range => SetState(() =>
                _position = $"Ln {range.Focus.Line + 1}, Col {range.Focus.Column + 1}"),
        },
        Text(_position, TypeRole.Caption),
    ]);
}
```

L'éditeur garde son propre document. `_code` est le texte avec lequel il s'ouvre, et `OnChanged` rend
le texte entier après chaque édition, pour un enregistrement ou un aperçu.

La page se présente en deux parties :

- **S'en servir dans une page :** [`CodeBlock`](#codeblock--la-surface-en-lecture-seule),
  [`CodeEditor`](#codeeditor--la-surface-éditable) et ses touches,
  [la recherche](#chercher-apparier-et-des-fichiers-trop-longs-à-bâtir) et [la vue de diff](#la-vue-de-diff).
- **Bâtir un IDE dessus :** le modèle sous les deux composants, depuis [les pièces](#les-pièces) et
  les commandes du contrôleur jusqu'aux contrats qu'un service de langage remplit,
  [la complétion](#complétion), [les problèmes](#les-problèmes-et-la-carte),
  [l'aide à la signature](#laide-à-la-signature) et [les replis](#replier-le-code).

Comment l'éditeur dessine et mesure, et pourquoi il atterrit sur la même cellule sur les deux cibles,
se trouve dans [Fonctionnement interne de l'éditeur de code](CodeEditorInternals-fr).

## `CodeBlock` : la surface en lecture seule

Le modèle se dessine par un seul composant. Chaque ligne devient une `Row` de suites de `Text`
colorées, et c'est pourquoi il n'a besoin d'aucun support du moteur au-delà de la police monospace : le
même arbre rend en pixels GPU et en DOM.

```csharp
new CodeBlock(source, "csharp")
{
    ShowLineNumbers = true,
    FirstLineNumber = 120,          // un extrait cité depuis la ligne 120 dit 120
    MaxHeight = 320,                // borne la hauteur et défile au-delà
    ActiveLines = [4],              // la ligne courante du débogueur
    GutterMarkers = [new CodeGutterMarker(4, CodeGutterKind.Breakpoint)],
    Decorations  = [new CodeDecoration(range, CodeDecorationKind.Search)],
    OnGutterPressed = line => ToggleBreakpoint(line),
    OnCopy = () => clipboard.Write(source),
    Caption = "Program.cs",
}
```

| Propriété | À quoi elle sert |
|---|---|
| `Inverse` | Une dalle sombre dans les DEUX modes : du code comme figure dans une documentation, pas comme contrôle. |
| `Highlighter` | Réutilisez-en un d'une image à l'autre pour que la coloration reste incrémentale (un éditeur le fait ; un extrait n'en a pas besoin). |
| `Size` | La taille propre du code ; la gouttière la suit. |
| `Standalone` | Si le bloc est le composant entier (sa propre dalle, son propre viewport) ou du contenu nu que quelque chose d'extérieur encadre et fait défiler. True par défaut ; `CodeEditor` le met à false. |
| `ViewportWidth` | La largeur qu'a finalement le viewport, rendue par la mise en page. Le contenu n'est jamais plus étroit que cela et jamais plus large qu'il n'en a besoin. |

Deux règles que le composant garde et qu'il est facile de rater :

- **La gouttière est MESURÉE, pas devinée** : `context.MeasureText(lastNumber + "0", style)`. Un
  fichier de 1000 lignes a besoin d'une colonne qu'un fichier de 10 n'a pas.
- **Les longues lignes défilent latéralement, elles ne reviennent jamais à la ligne.** Une ligne de
  code revenue à la ligne a perdu la seule chose que son indentation vous disait.

## `CodeEditor` : la surface éditable

Le même dessin, plus les trois choses qui en font un éditeur : un caret, une sélection et un clavier.

```csharp
new CodeEditor(source, "csharp")
{
    Height = SizeValue.Fill,        // aussi haut que sa place : le panneau d'un IDE
    OnChanged = text => _dirty = true,
    OnSelectionChanged = range => _status = $"Ln {range.Focus.Line + 1}, Col {range.Focus.Column + 1}",
    Autofocus = true,
    ReadOnly = false,
}
```

Le composant possède un `CodeEditorController` et le remet à un nœud `CodeSurface`. Un IDE atteint
`editor.Editor` pour lancer des commandes que personne n'a tapées (un formateur, un renommage,
l'édition d'un serveur de langage), et elles s'annulent comme tout le reste, parce qu'elles passent par
la même primitive.

`OnChanged` est levé pour une édition et `OnSelectionChanged` pour un déplacement, chacun seulement
quand sa propre chose a changé : une flèche n'est pas une édition, et une barre d'état écoute le
second.

### Une carte de touches, deux surfaces, deux traditions

*Depuis **0.2.0-preview.58***  <!-- eq:since 0.2.0-preview.58 symbol="enum KeyboardConvention" src="src/eQuantic.UI.Primitives" -->

`CodeKeymap.Handle(editor, key, modifiers, convention, clipboard)` est là où un NOM de touche devient
une commande. C'est du C# ordinaire, donc cela transpile avec tout le reste et les deux surfaces
appellent la même fonction : un hôte Photon depuis son événement de touche, le navigateur depuis son
`keydown`. Rien de ce que signifient ⌥← ou ⇧Tab n'est décidé dans un réalisateur.

Elle parle les deux traditions de clavier, parce qu'elles sont en désaccord exactement sur les touches
dont un éditeur vit : ⌘← est « début de ligne » sur un Mac et Ctrl+← est « un mot en arrière » partout
ailleurs. L'hôte dit dans laquelle ses utilisateurs vivent (`KeyboardConvention.Apple` sur macOS et
iPadOS, `Standard` partout ailleurs), et `KeyModifiers.Command` est ⌘ sur l'une et Ctrl sur l'autre.

| Touche | Apple | Standard |
|---|---|---|
| ← → | un caractère ; `⌥` un mot ; `⌘` le bord de la ligne | un caractère ; Ctrl un mot |
| ↑ ↓ | une ligne ; `⌘` le bord du document | une ligne (Ctrl+↑ et Ctrl+↓ font défiler une vue, et sont laissés à l'hôte) |
| Home / End | le bord de la ligne ; `⌘` celui du document | le bord de la ligne ; Ctrl celui du document |
| PageUp / PageDown | une page | une page |
| `⇧` + n'importe laquelle | étend depuis l'ancre | étend depuis l'ancre |
| Entrée | une nouvelle ligne, héritant de l'indentation (un niveau de plus après `{`) | la même |
| Tab / `⇧`Tab | indenter / désindenter : la sélection, ou jusqu'au prochain taquet ; dans un snippet, son taquet suivant ou précédent | la même |
| Backspace / Delete | un caractère ; `⌥` un mot ; `⌘`⌫ la ligne jusqu'au caret ; le blanc initial part d'un pas entier | un caractère ; Ctrl un mot |
| annuler / refaire | `⌘Z` / `⇧⌘Z`, et `⌘Y` | Ctrl+Z / Ctrl+Shift+Z, et Ctrl+Y |
| tout sélectionner, copier, couper, coller | `⌘A` `⌘C` `⌘X` `⌘V` ; une copie sans rien de sélectionné prend la ligne | Ctrl+A, C, X, V, la même |
| commenter | `⌘/` bascule les commentaires de ligne (rien dans un langage qui n'en a pas) | Ctrl+/ |
| lignes | `⌥↑` `⌥↓` les déplacent, `⇧⌥↑` `⇧⌥↓` les copient, `⇧⌘K` les supprime, `⌃J` les joint (`⌘J` aussi : un navigateur signale Ctrl comme la touche de commande) | Alt+↑ ↓, Shift+Alt+↑ ↓, Ctrl+Shift+K ; aucune touche pour joindre, comme dans VS Code |
| une nouvelle ligne, où que soit le caret | `⌘↩` sous sa ligne, `⇧⌘↩` au-dessus | Ctrl+Entrée, Ctrl+Shift+Entrée |
| carets | `⌥⌘↑` `⌥⌘↓` en ajoutent un au-dessus ou au-dessous de chaque caret, `⌘D` l'occurrence suivante, `⇧⌘L` toutes ; `⌥` et un appui en ajoute ou en retire un, `⇧⌥` et un glissement sélectionnent une colonne | Ctrl+Alt+↑ ↓, Ctrl+D, Ctrl+Shift+L ; Alt et un appui, Shift+Alt et un glissement |
| aller à, et revenir | `⌃G` une ligne, `⇧⌘O` un symbole ; `⌃-` et `⌃⇧-` parcourent la liste des sauts | Ctrl+G, Ctrl+Shift+O ; Alt+← et Alt+→ |
| définitions et références | `F12` la définition, `⌘F12` les implémentations, `⇧F12` les références, `F4` `⇧F4` à travers elles ; `⌘` et un clic sur un nom | F12, Ctrl+F12, Shift+F12, F4 et Shift+F4 ; Ctrl et un clic |
| Échap | quitte un snippet, puis retire les autres carets, puis relâche Tab (plus bas) | la même |

**Les touches sont des commandes, et la carte de touches est une donnée** (*Depuis 0.2.0-preview.66*).
Chaque touche exécute une `CodeCommand`, et `CodeKeymap.Defaults(convention)` est la table ci-dessus,
un `CodeKeyBinding` d'un `KeyChord` vers une commande, une table pour chaque tradition. Un accord nomme
ses modificateurs exactement : ⌥← saute un mot sur un Mac, et ⌃⌥⇧← n'est à personne, donc un accord que
la table ne nomme pas est à l'hôte. Un accord peut nommer plusieurs commandes, essayées dans l'ordre
jusqu'à ce que l'une s'exécute : ↓ est l'entrée suivante de la liste de complétion tant qu'une liste
s'affiche, puis la surcharge suivante du panneau de signature, puis une ligne plus bas.

**Les commandes, et des touches à soi.** `CodeEditorController.Execute(command)` exécute une commande
sans touche, comme le fait un menu ou une palette, et répond si elle a fait quelque chose, et
`CanExecute` dit si elle le ferait, pour qu'un menu puisse griser un élément. Une commande qui ne
trouve rien à faire répond false, et la commande suivante que nomme son accord s'exécute. Une app pose ses propres
raccourcis sur les défauts avec `CodeEditor.KeyBindings` (ou le `KeyBindings` du contrôleur) : un accord qu'elle lie est le sien, et en lier un à `CodeCommand.None` le rend à l'hôte, avec les accords par défaut qui commencent dessus. Ses
raccourcis passent avant tous les défauts, les premières moitiés de ses accords de deux touches aussi,
donc un accord de l'app qui commence sur ⌘A y commence bien que les défauts sélectionnent tout sur ⌘A.
Un raccourci de deux touches nomme l'accord qui vient d'abord, comme ⌘K ⌘I, n'attend sa seconde moitié
que tant que sa commande pourrait s'exécuter, et la touche qui le complète est à l'éditeur même quand
la commande ne trouve rien à faire.

```csharp
new CodeEditor(source, "csharp")
{
    KeyBindings =
    [
        new CodeKeyBinding(KeyChord.Command("d"), CodeCommand.SelectAll),
        new CodeKeyBinding(KeyChord.Command("a"), CodeCommand.None),   // ⌘A is the page's again
        new CodeKeyBinding(KeyChord.Command("u"), CodeCommand.ToggleLineComment) { First = KeyChord.Command("k") },
    ],
}
```

**Tab est à l'éditeur, et Échap le rend.** Un éditeur prend Tab, c'est le but, et un utilisateur de
clavier doit toujours pouvoir en sortir. Échap relâche le piège, donc le Tab suivant déplace le focus
au lieu d'indenter, et toute autre touche le remet. Échap lui-même est laissé non réclamé, donc il veut
toujours dire ce qu'il veut dire autour de l'éditeur (il ferme le dialogue dans lequel l'éditeur se
trouve), et sur Photon il sort aussi le clavier de l'éditeur. Un éditeur en lecture seule ne prend
jamais Tab du tout. À l'intérieur d'un dialogue c'est pareil : le dialogue ne fait cycler qu'un Tab que
l'éditeur n'a pas pris, donc un éditeur à l'un ou l'autre bout d'un dialogue indente toujours, et après
Échap le Tab suivant avance comme le dialogue cycle.

**Le texte vient de la plateforme, jamais d'une touche.** Ce qu'une frappe produit est l'affaire de la
plateforme (une touche morte, une méthode d'entrée, AltGr sur une disposition européenne, la dictée,
« á » depuis trois événements), donc le texte arrive comme une chaîne et va à `HandleText`, où vivent
les paires qui se referment et la règle d'enjambement de la fermante. La composition d'une méthode
d'entrée est DANS le document pendant qu'elle est bâtie, soulignée dans l'encre propre du code, et se
valide en une seule édition ; l'annuler laisse le document tel qu'il était. Le presse-papiers est
celui de la plateforme aussi : sur le web les touches de copie sont laissées aux propres événements de
copie, coupe et collage du navigateur, qui portent le texte, donc un collage venu d'une autre application atterrit. Copy et Cut écrivent par l'événement de copie du navigateur
lui-même, que la touche déclenche, sur quelque touche qu'ils soient liés, comme ceux de VS Code, et une
coupe n'efface que ce qui a atteint le presse-papiers. Un Paste sur une touche où le navigateur colle
attend son événement de collage, qui apporte le texte sans rien demander, et un Paste lié à toute autre
touche lit par la Clipboard API (`navigator.clipboard.readText()`), comme la version web de VS Code : le
navigateur peut d'abord demander la permission de la personne, et une lecture refusée ne colle rien.

### La gouttière reste où elle est

*Depuis **0.2.0-preview.25***  <!-- eq:since 0.2.0-preview.25 symbol="GutterCell" src="src/eQuantic.UI.Components" -->

Les numéros sont une colonne à eux, À CÔTÉ du défilement latéral et dans le vertical : ils descendent
le fichier avec le code et restent en place pendant qu'il glisse en travers.

Les deux autres dispositions sont fausses de la même façon. Dans le défilement, les numéros
partiraient avec le code et un lecteur perdrait le numéro de la ligne qu'il lit. Posés par-dessus,
le code glisserait SOUS une colonne opaque et de vrais caractères disparaîtraient : `using`
deviendrait `eQuantic.UI.Core;`, ce qui ressemble à un bug de rendu et est en réalité un bug de
couches.

À côté, les deux restent vrais et aucun ne compense l'autre. Le prix est énoncé dans les métriques :

```
ContentLeft  =  le padding gauche propre du code       ← où la colonne 0 commence
             ≠  gouttière + padding                     ← la gouttière n'y compte pas
```

La colonne zéro est là où le caret, la bande de sélection et chaque décoration commencent à compter,
donc son origine est une propriété et non trois, et la déplacer déplace les trois d'un coup. L'ÉCART
entre les numéros et le code appartient à la gouttière, pas au code : le padding dans le défilement
glisse au loin avec lui, et les chiffres finiraient par toucher le premier caractère.

## Chercher, apparier, et des fichiers trop longs à bâtir


### Chercher

`⌘F` (Ctrl+F) ouvre une barre par-dessus le coin supérieur droit, par-dessus et non au-dessus : du code
qui saute quand vous ouvrez la recherche a perdu la ligne que vous regardiez. Chaque correspondance est
lavée et la COURANTE est encadrée, parce qu'un « suivant » qui déplace quelque chose d'invisible ne vous
a rien dit.

Un IDE avec sa propre interface de recherche saute tout cela et pose `Search`
directement : ses correspondances sont marquées pendant que la barre propre de l'éditeur est fermée ou
son champ vide.

#### Le clavier dans la barre de recherche

*Depuis **0.2.0-preview.58***  <!-- eq:since 0.2.0-preview.58 symbol="CloseFind" src="src/eQuantic.UI.Components" -->

- **Le champ prend le clavier** quand la barre s'ouvre, et le garde : Entrée et les chevrons avancent
  dans les correspondances, et le compte lit `3/17`. Il compte ce que SON champ cherche, donc un champ
  vide n'affiche aucun compte.
- **Un pas sélectionne la correspondance**, ce qui la révèle, et l'app entend le déplacement sur
  `OnSelectionChanged`, comme elle le fait quand une touche déplace le caret.
- **Échap ferme la barre** où que soit le clavier, dans la barre ou dans le code, et rend le clavier au
  code.
- Le bouton de fermeture est nommé dans la langue de l'interface (`SdkStrings.CloseFind`).

### Chercher par motif, et remplacer

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="record CodeSearch" src="src/eQuantic.UI.Code" -->

Trois choix se tiennent à côté du champ, comme dans VS Code : respecter la casse, mot entier et expression
régulière. Un mot entier est une correspondance qui ne coupe aucun mot à ses extrémités, en texte simple comme
dans un motif. `⌥⌘F` (Ctrl+H) ouvre la barre avec un champ de remplacement sous le premier, et le chevron qui
précède le champ aussi.

| | Apple | Standard |
|---|---|---|
| chercher, et chercher avec le champ de remplacement | `⌘F`, `⌥⌘F` | Ctrl+F, Ctrl+H |
| la correspondance suivante, et la précédente | `⌘G` `⇧⌘G`, F3 `⇧`F3 | F3, Shift+F3 |
| casse, mot entier, expression régulière | `⌥⌘C`, `⌥⌘W`, `⌥⌘R` | Alt+C, Alt+W, Alt+R |
| remplacer une, remplacer toutes | `⇧⌘1`, `⌥⌘`Entrée | Ctrl+Shift+1, Ctrl+Alt+Entrée |
| sélectionner toutes, un caret sur chacune | `⌥`Entrée | Alt+Entrée |
| dans le champ de recherche | Entrée la suivante, `⇧`Entrée la précédente | pareil |
| dans le champ de remplacement | Entrée en remplace une, `⌘`Entrée toutes | Entrée en remplace une |

- **La recherche part de la sélection**, quand elle tient sur une ligne, échappée quand l'expression régulière
  est active. La recherche survit à la barre : F3 continue dans les correspondances, barre fermée.
- **Un motif est le `Regex` de .NET sur toutes les cibles.** Il parcourt chaque ligne à part, donc `^` et `$`
  sont les bouts d'une ligne, sauf s'il peut correspondre à un saut de ligne, comme `\n` ou `\W` : une
  correspondance peut alors couvrir plusieurs lignes. Un motif impossible à chercher dit pourquoi sous le champ
  et ne marque rien. Dans une page, une référence à un groupe (`\1`) en fait partie tant que la casse n'est pas
  respectée, parce qu'un navigateur la compare selon une autre règle.
- **Remplacer écrit sur la correspondance que vous voyez.** Le premier appui la sélectionne, le suivant écrit
  dessus et avance. Tout remplacer est une seule étape d'annulation. Avec l'expression régulière, le
  remplacement lit les substitutions de .NET (`$1`, `${nom}`, `$&`, `$$`) et `\n`, `\t` et `\\`. En texte
  simple, il est écrit tel quel.
- **La barre dit où vous êtes**, `3 sur 12` ou qu'il n'y a aucun résultat, dans la langue de l'interface, et un
  lecteur d'écran entend le changement. Un éditeur en lecture seule cherche et n'offre aucun remplacement.

`CodeEditorController.Find` est la session que la barre dessine, donc une app la conduit sans aucune touche :

```csharp
var editor = new CodeEditorController(text, CodeLanguages.CSharp);

editor.Find.Search = new CodeSearch(@"(\w+)\.Name", MatchCase: true, IsRegex: true);
editor.Find.Replacement = "Name($1)";
editor.Find.Next();         // sélectionne la première correspondance après le caret
editor.Find.Replace();      // écrit dessus et sélectionne la suivante
editor.Find.ReplaceAll();   // toutes celles qui restent, en une étape d'annulation
```

L'éditeur à l'écran montre chacun d'eux, et `OnChanged` et `OnSelectionChanged` en sont avertis comme par une
touche. Les touches qui ouvrent la barre ne répondent que là où elle est dessinée : dans les côtés d'un `CodeDiff`
et dans une cellule en cours d'édition, elles passent à la recherche du navigateur. Si vous dessinez votre propre
barre sur un controller, dites-le avec `editor.Find.HasBar = true`.

Ses commandes s'exécutent depuis un menu comme les autres (`Execute(CodeCommand.FindReplace)`), et une touche à
vous pour l'une d'elles répond dans le code et dans la barre. Un `CodeSearch` est aussi ce que prennent `FindAll`,
`FindNext` et le `Search` de l'éditeur, pour un IDE avec sa propre interface de recherche :

```csharp
new CodeEditor(source, "csharp") { Search = new CodeSearch("total", WholeWord: true) }
```

### Les accolades

`MatchBrackets` (actif par défaut) encadre l'accolade contre laquelle le caret est posé et celle avec
laquelle elle s'apparie. Un caret se tient ENTRE les caractères, donc il appartient à l'accolade de
chaque côté de lui, et celle DERRIÈRE gagne : venant de taper `)`, c'est celle que vous voulez dire.

Les deux marques sont `CodeDecorationKind.Outline`, pas un lavage : un lavage cacherait le caractère
que la marque désigne.

### Les décorations sont des plages

Une décoration est une PLAGE, et elle se dessine en un rectangle par ligne qu'elle couvre, la même
arithmétique que la bande de sélection utilise.

| Sorte | Ce qu'elle dessine |
|---|---|
| `Highlight` | un lavage de fond : une correspondance de recherche, un symbole sous le caret |
| `Outline` | une boîte autour de la plage : une accolade appariée |
| `Squiggle` | une onde dessous : un problème |
| `Dots` | trois points sous son début : un indice |
| `Strike` | un filet à travers : supprimé dans un diff, du code inatteignable |

Sur une dalle `Inverse` chacune d'elles prend la moitié SOMBRE de sa couleur, pour la même raison que
les tokens : un token de mode clair sur du code sombre se lit comme une faute de rendu.

### Virtualisation

Un `CodeEditor` BORNÉ ne bâtit que les lignes que le viewport peut montrer, plus une marge de chaque
côté pour qu'un défilement d'une ligne ne bâtisse rien. Au-dessus et en dessous de la fenêtre se tient
une entretoise chacune, donc le contenu est toujours aussi haut que le fichier et la barre de
défilement dit la vérité.

Tout le reste qu'une construction dessine est fenêtré avec les lignes : les bandes de la sélection, les
correspondances d'une recherche (trouvées une fois par recherche, pas par construction) et chaque autre
marque ne sont faites que pour les lignes en vue, et la plus longue ligne, qui fixe la largeur du code,
est mesurée une fois par document. Un pas de défilement sur 50 000 lignes avec tout sélectionné et une
recherche active prend environ 3 ms.

Les deux nombres viennent de la mise en page, par deux canaux sur `ScrollView` :

```csharp
new ScrollView(content)
{
    OnScrolled = offset => …,          // où il EST, dès que cela change
    OnViewportChanged = height => …,   // quelle hauteur il a finalement
}
```

Ils sont le canal de sortie du canal d'entrée d'`Offset`, et ils sont ce qui rend toute longue liste
possible : sans eux le décalage vit dans l'hôte et aucun composant ne peut demander. La première image
n'a ni l'un ni l'autre et bâtit tout, ce qui est juste pour un extrait ; la seconde connaît les deux et
réduit. Sur le web le viewport est mesuré une fois le rendu écrit, et de nouveau dès qu'il change de
taille sans aucun rendu (la fenêtre redimensionnée, un séparateur tiré), donc un éditeur `Fill` dans un
panneau qui a grandi bâtit les rangées que le panneau montre maintenant.

#### La hauteur de l'éditeur

*Depuis **0.2.0-preview.58***  <!-- eq:since 0.2.0-preview.58 symbol="public SizeValue Height" src="src/eQuantic.UI.Components/CodeEditor.cs" -->

`Height` dit quelle hauteur a l'éditeur. `Hug`, la valeur par défaut, c'est aussi haut que le code,
jusqu'à `MaxHeight` quand on en pose une ; `Fill` prend la hauteur que sa place lui donne, et c'est
ainsi que le panneau d'un IDE l'utilise ; et une hauteur fixe fait ce nombre de dp. Tout sauf un `Hug`
sans plafond est borné, et un éditeur borné avec un `MaxHeight` prend la hauteur de sa place jusqu'au
plafond. Sans borne il n'y a ni viewport ni fenêtre, et chaque frappe bâtit chaque ligne.

Le code d'un éditeur borné remplit son viewport, aussi court que soit le fichier : une pression sous la
dernière rangée met le caret à la fin du document, comme dans tout éditeur de code, et un glisser
depuis là sélectionne en arrière jusqu'où il s'arrête. Les remplissages d'un diff après sa dernière
ligne sont des rangées aussi, et une pression sur l'un atterrit sur cette ligne à sa colonne, comme sur
tout remplissage. *Depuis 0.2.0-preview.61*.

`Fill` suit la règle de la mise en page : dans un parent sans borne à lui, une page qui défile par
exemple, c'est aussi haut que le code, sur les deux cibles. Donnez-lui une place avec une hauteur.

#### Un fichier court remplit le viewport

*Depuis **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="public bool FillViewport" src="src/eQuantic.UI.Primitives" -->

Le code remplit son viewport par la MISE EN PAGE, dès la première image, et ne fait jamais défiler
l'éditeur de lui-même : un fichier court ne défile de rien, avec ou sans numéros de ligne, partout où une
barre de défilement prend de la place. Les deux vues de défilement remplissent leur viewport (voir
[Un seul espace de coordonnées](CodeEditorInternals-fr#un-seul-espace-de-coordonnées)), donc le code
est aussi haut que l'espace sous la barre latérale, que le navigateur laisse hors de la boîte de
contenu d'un défileur.

### Demander le clavier

*Depuis **0.2.0-preview.58***  <!-- eq:since 0.2.0-preview.58 symbol="FocusVersion" src="src/eQuantic.UI.Primitives" -->

Un IDE remet le clavier dans le code après qu'un panneau par-dessus se ferme, ou quand un fichier
s'ouvre :

```csharp
editor.Editor.RequestFocus();
```

La demande appartient au MODÈLE (`ICodeSurfaceModel.FocusVersion`), donc quel que soit l'hôte qui
dessine la surface, il l'honore, une fois : une demande faite avant la première image est honorée quand
la surface est dessinée, et une déjà honorée ne l'est pas de nouveau quand la surface est dessinée
ailleurs. La barre de recherche propre de l'éditeur s'en sert en se fermant.

`Autofocus` est honoré une fois par MONTAGE, comme un navigateur le fait : un champ ou un éditeur qui
apparaît prend le clavier à ce qui le tenait, parce qu'il est apparu parce que quelqu'un l'a ouvert, et
un qui part et revient le demande de nouveau.

## La vue de diff

*Depuis **0.2.0-preview.59***  <!-- eq:since 0.2.0-preview.59 symbol="class CodeDiff" src="src/eQuantic.UI.Components" -->

`CodeDiff` dessine deux versions d'un texte et ce qui diffère entre elles, comme une revue le fait.
C'est un composant à écriture unique : le même arbre sur le web et sur Photon.

```csharp
new CodeDiff(before, after, "csharp")
{
    OriginalCaption = "Invoice.cs (main)",
    ModifiedCaption = "Invoice.cs",
    MaxHeight = 460,
    OnChanged = text => Save(text),   // chaque édition du côté modifié, avec son texte entier
}

// Un changement tel que git l'écrit : un fichier d'un patch, qui ne fait que se lire.
CodeDiff.OfPatch(CodePatch.Parse(patchText)[0], "csharp")
```

- **Côte à côte**, les deux côtés sont de niveau à chaque changement : le côté avec moins de lignes est
  rempli, donc la ligne après un changement est sur la même rangée des deux côtés. **En ligne**
  (`Inline = true`, ou le commutateur de la barre d'outils), les lignes qu'un changement a retirées sont
  dessinées entre les lignes qui les ont remplacées, avec les numéros de l'original à côté de ceux du
  modifié.
- Une ligne changée est lavée sur toute sa rangée, et les mots qui ont changé dedans sont marqués, à
  partir des changements internes de `CodeDiffer`.
  Un mot changé est dessiné dans le texte primaire du thème, sur un fond assez faible pour qu'il se lise à 4,5:1
  ou plus dans tout thème, clair et sombre : les couleurs de syntaxe sont choisies pour la surface du code
  lui-même, et dans un mot changé, ce qu'il y a à lire est le changement. *Depuis 0.3.0-preview.2*.
- Une suite de lignes inchangées plus longue que `Context` (3 de chaque côté d'un changement) se replie
  en une rangée qui dit combien de lignes elle contient, et s'ouvre sur une pression. Un pas, une
  recherche ou un caret qui atterrit dans un repli l'ouvre.
  Un repli prend une pression mais aucun arrêt de Tab, pas plus que rien d'autre dessiné dans le texte d'un côté
  : le clavier atteint ce qu'un repli cache par le caret du côté. *Depuis 0.3.0-preview.2*.
- **F7** et **Maj+F7** avancent au changement suivant et au précédent (l'Alt+F5 de VS Code aussi), et
  les flèches de la barre d'outils aussi, en bouclant à chaque bout. Un pas déplace les deux carets, et
  c'est ce qui révèle le changement des deux côtés. Les touches sont celles du diff : de deux diffs sur
  une page, celui où est le clavier avance.
- Chaque côté est numéroté comme son fichier l'est. Les côtés d'un patch sont numérotés comme le patch
  le dit, et les lignes qu'un patch laisse de côté sont une rangée avec l'en-tête de son morceau à leur
  place.
- Le côté modifié ÉDITE quand le diff est de deux textes et non `ReadOnly`, et il est comparé de nouveau
  après chaque édition. Comme avec `CodeEditor.InitialCode`, `Modified` ouvre le document, et le
  document est celui du diff dès la première frappe. `Editor` est le contrôleur du côté modifié, qu'un
  IDE pilote comme celui de n'importe quel éditeur.
- Les deux côtés sont dans un seul défilement vertical, donc ils ne peuvent pas se désaligner, chacun
  avec son propre défilement latéral. `Height` est Hug (jusqu'à `MaxHeight`), Fill ou fixe, et seules
  les rangées en vue sont bâties.

En dessous, `CodeBlock` dessine des RANGÉES plutôt que des lignes quand on lui donne une carte
`CodeRows` (`Rows`) : une rangée de remplissage (`CodeFiller`), une ligne d'un autre document dessinée
entre deux des siennes (`FillerDocument`), et un repli (`CodeCollapse`). Un diff est un usage de cela,
et une vue propre d'une app qui a besoin de rangées que son document n'a pas en est un autre.

Ce qui l'épingle : le composant sur la mise en page de Photon (`CodeDiffComponentTests` : les côtés de
niveau, l'ordre en ligne, un repli qui s'ouvre sur une pression par la répartition propre de l'hôte,
les pas et leur bouclage, une édition comparée de nouveau, la vue d'un patch, les touches de deux
diffs), les rangées en dessous (`CodeBlockRowsTests`), et la page `/diff` du sample, parcourue dans un
navigateur.

## Comparer deux textes

*Depuis **0.2.0-preview.59***  <!-- eq:since 0.2.0-preview.59 symbol="class CodeDiffer" src="src/eQuantic.UI.Code" -->

`CodeDiffer` répond ce qui diffère entre deux textes : les lignes, et dans chaque région changée les
mots. C'est ce qu'une vue de diff dessine et ce qu'un IDE lit pour montrer un fichier face à son dernier
commit.

```csharp
var changes = CodeDiffer.Compare(original, modified);   // two CodeDocuments
foreach (var change in changes)
{
    // OriginalCount lignes depuis OriginalStart sont devenues ModifiedCount lignes depuis ModifiedStart.
    // Un compte de 0 est une insertion, ou une suppression, à cette ligne.
    foreach (var inner in change.Inner)
    {
        // inner.Original est devenu inner.Modified : les mots, dans les positions de chaque côté.
    }
}

CodeDiffer.CompareLines(originalLines, modifiedLines);   // or two lists of lines
```

Le diff de lignes est le plus court script d'édition de Myers, celui que git calcule avec
`--minimal` : aussi peu de lignes retirées et ajoutées que les deux textes le permettent. La tête et la
queue communes sont coupées d'abord, donc le coût suit la taille du changement plutôt que la taille du
fichier. Le diff de mots lance le même algorithme sur les tokens d'une région changée (suites de
caractères de mot, suites de blancs, tout autre caractère pour lui-même, et une paire de substitution
entière), avec un saut de ligne entre deux lignes, donc une ligne coupée en deux se lit comme la coupure
qu'elle est.

Deux plages trop éloignées pour être cherchées, passé 2 000 tours, sont marquées entières : un script
plus long que le plus court, et encore un bon. Un compte de tours et non une horloge, donc .NET et le
web s'arrêtent au même point et répondent pareil. Une région changée avec plus de 20 000 tokens d'un
côté est marquée entière aussi, sans mots, et cela se sait dès que la limite est passée : les tokens
au-delà ne sont jamais bâtis, donc une ligne d'un million de signes de ponctuation coûte ce que 20 000
coûtent.

Ce qui l'épingle : les formes qu'une vue de diff montre, à la main ; 500 paires aléatoires contre une
plus longue sous-séquence commune (le script reconstruit le texte modifié, et il est aussi court qu'il
peut l'être) ; les comptes propres de `--minimal` de git sur de vrais fichiers de l'histoire du dépôt ;
et le jumeau dans le runtime servi, comparé changement par changement, mots compris, avec le C#.

## Les pièces

Le SDK livre le **modèle d'un éditeur de code**, pas seulement une boîte à syntaxe colorée : un
document fait de lignes, un surligneur incrémental, un historique d'annulation qui pense en mots, et
un contrôleur dont les méthodes sont les commandes qu'un IDE met dans ses menus. Le modèle vit dans
`eQuantic.UI.Code`, un assemblage à lui entre Primitives et Components que le SDK amène avec eux : de
la logique pure **sans pixels**, et c'est ce qui laisse une app bâtie dessus tester unitairement ses
propres commandes d'édition sans écran, et ce qui laisse le même éditeur tourner en pixels GPU sur le
natif et en DOM sur le web. Primitives ne garde que le nœud `CodeSurface` et le protocole par lequel
un réalisateur parle à l'éditeur (`ICodeSurfaceModel`), donc un réalisateur ne sait rien du moteur et
le moteur rien d'aucun réalisateur.

> **Pourquoi une couche de modèle ?** Parce qu'« un éditeur » est à 90 % de l'arithmétique : sur
> quelle colonne un caret atterrit après ↓ à travers une ligne courte, ce que fait Backspace dans
> l'indentation, quelle accolade correspond à laquelle. Branchez cela dans un contrôle et cela ne
> peut se tester qu'en cliquant. Gardez-le ici et cela se teste en affirmant.

| Type | Ce que c'est |
|---|---|
| `CodeDocument` | Le texte, gardé en **lignes**. Immuable : chaque édition renvoie un nouveau document (c'est ce que l'annulation garde). |
| `CodePosition` / `CodeRange` | Une ligne+colonne, et une paire **dirigée** (ancre → focus) pour que maj+flèche sache quel bout elle tire. |
| `ICodeLanguage` | Un tokeniseur ligne par ligne avec un état qui se reporte, plus les `Rules` du langage. |
| `CodeHighlighter` | Les couleurs d'un document, tenues à jour **incrémentalement**. |
| `CodeHistory` | Annuler et refaire : une étape est l'ensemble des éditions qu'une commande a faites, et une suite de frappes fusionne en une. |
| `CodeEditorController` | Chaque commande d'édition, sur un document et une sélection : l'éditeur moins les pixels. |
| `CodeLineCells` | Où une ligne atterrit sur la grille : la cellule où commence chaque élément de texte, et la largeur de la ligne en cellules. |
| `ICodeSurfaceModel` | Ce qu'un réalisateur peut dire à l'éditeur (une touche, du texte, une composition, le pointeur, le presse-papiers, le focus) et lui demander (les carets à peindre, et ce qu'un lecteur d'écran entend qu'il contient, `Reading`). Dans Primitives, à côté de `CodeSurface`, qui dit si ce qu'il contient est invalide et pourquoi (`Invalid`, `Description`), comme le dit une entrée de texte. |

## Les documents sont des lignes

```csharp
var document = CodeDocument.FromText(File.ReadAllText(path));   // CRLF, CR and LF all accepted
document.LineCount;                    // 42
document.Line(7);                      // "    public void Run()"
document.OffsetOf(new CodePosition(7, 4));   // ↔ PositionOf(offset)
```

Des lignes plutôt qu'une seule chaîne parce que tout ce que fait un éditeur a la forme d'une ligne : la
gouttière les numérote, le tokeniseur les colore une par une, le caret se déplace entre elles, et une
frappe ne doit pas recopier un mégaoctet.

Une seule primitive d'édition, **remplacer une plage par du texte**, couvre l'insertion (plage vide),
la suppression (texte vide) et la frappe par-dessus une sélection (les deux) :

```csharp
var next = document.Replace(range, "renamed", out var caret);
```

`Clamp` fixe toute position dans le document, et c'est pourquoi aucune navigation n'a à penser aux
bords. `LineStart` met en œuvre le Home que tout éditeur a : le **premier caractère non blanc**, et la
colonne zéro seulement quand le caret y est déjà.

## Langages

Inclus : **C#**, **TypeScript/JavaScript**, **Python**, **JSON**, **XML** (et `.csproj`/`.plist` avec
lui), et le texte brut comme le repli qui rend toujours.

```csharp
var language = CodeLanguages.For("cs");          // by name or extension; PlainText when unknown
CodeLanguages.Register("sql", new SqlLanguage()); // an app brings its own dialect
```

Un tokeniseur lit **une ligne** et renvoie l'état dans lequel la suivante commence :

```csharp
int Tokenize(string line, int state, List<CodeToken> into);
```

Cette forme est ce qui rend la recoloration d'une frappe peu coûteuse, et c'est la seule façon pour
qu'une construction qui s'étend sur plusieurs lignes puisse fonctionner du tout : un commentaire de
bloc, une chaîne verbatim ou brute de C# (`@"…"`, `"""…"""`, interpolée ou non), un littéral de
gabarit JS, une docstring Python. Les sortes de token sont un petit ensemble fermé (`Keyword`, `Type`,
`String`, `Number`, `Comment`, `Operator`, `Punctuation`, `Function`, `Attribute`, `Property`,
`Constant`, `Plain`), parce qu'un système de design a une seule palette pour le code.

Chaque langage déclare aussi ses **règles**, et chaque comportement est bâti depuis elles :

```csharp
public CodeLanguageRules Rules { get; } = new()
{
    LineComment = "#",                       // ⌘/ ; null = la commande ne fait rien (JSON)
    IndentAfter = [':', '(', '[', '{'],      // ce qui ouvre un niveau (Python indente après un deux-points)
    OutdentOn  = [')', ']', '}'],
    IndentWidth = 4,
    InsertSpaces = true,
};
```

Et ses **mots**, `IReadOnlyList<string> Keywords` : les mots réservés, les types intégrés et les
constantes, qu'une complétion offre là où un mot commence. Un langage dérivé de `CurlyBraceLanguage`
les obtient des tables avec lesquelles il colore (`ReservedWords`, `TypeWords`, `ConstantWords`), donc
les couleurs et la complétion lisent une seule liste. *Depuis 0.2.0-preview.61*.

## Surlignage incrémental

```csharp
var highlighter = new CodeHighlighter(CodeLanguages.CSharp);
var tokens = highlighter.TokensFor(document, line);

// après une édition
int repaintThrough = highlighter.LineChanged(document, line);
```

`LineChanged` retokenise cette ligne et continue **seulement tant que l'état final continue de sortir
différent**, ce qui arrive quand un commentaire de bloc ou une chaîne multiligne ouvre ou ferme, et
dans aucun autre cas. Il renvoie jusqu'où les couleurs ont bougé, donc un appelant peut ne repeindre
que cela.

## Le contrôleur

`CodeEditorController` est le comportement de l'éditeur. Un IDE le pilote depuis sa propre carte de
touches, son propre menu ou son propre serveur de langage ; le composant n'est que ce qui le dessine.

```csharp
var editor = new CodeEditorController(text, CodeLanguages.CSharp);

editor.Type('(');                 // se referme, le caret atterrit dedans
editor.InsertNewLine();           // hérite de l'indentation, ouvre un bloc, pose l'accolade fermante
editor.Indent();                  // caret → prochain taquet ; sélection → chaque ligne
editor.ToggleLineComment();       // ⌘/ ajoute, ou retire quand toutes les lignes le sont déjà
editor.JoinLines();               // ⌃J : la ligne suivante se joint, sans son indentation
editor.MoveLines(CodeDirection.Backward);
editor.AddCursor(CodeDirection.Forward);  // ⌥⌘↓ : un caret sous chaque caret
editor.AddNextOccurrence();       // ⌘D : le mot, puis son occurrence suivante
editor.InsertSnippet(CodeSnippet.Parse("Log($1);$0"));  // Tab parcourt ses taquets
editor.Move(CodeMotion.Line, CodeDirection.Forward, extend: true);
editor.Undo();  editor.Redo();
editor.MatchingBracket(editor.Caret);
editor.Apply(range, "renamed");   // un refactor : s'annule comme tout ce qui est tapé
```

### Les comportements que vous obtenez gratuitement

- **Les paires** : une accolade ouvrante se ferme elle-même ; taper la moitié fermante par-dessus le
  jumeau auto-inséré l'enjambe au lieu de la doubler ; supprimer la moitié ouvrante emporte la
  fermante ; une apostrophe dans un mot reste une apostrophe (`don't`).
- **L'indentation** : une nouvelle ligne hérite de l'indentation courante et gagne un niveau après
  `{` ; Entrée entre `{}` ouvre le bloc et pose la fermante sur sa propre ligne ; une accolade
  fermante tapée là où seule l'indentation la précède recule d'un niveau, vers le bloc qu'elle
  ferme ; Backspace dans le blanc initial retire un pas entier ; Tab va au **prochain taquet**, pas à
  un nombre fixe d'espaces.
- **Une sélection survit à son édition** : Tab, `⇧`Tab et `⌘/` laissent sélectionnées les lignes
  qu'elles ont indentées ou commentées, donc appuyer de nouveau refait la même chose.
- **Les lignes** (*Depuis 0.2.0-preview.66*) : ⌥↑ et ⌥↓ déplacent les lignes que prend la sélection
  au-delà de la ligne voisine, la sélection avec elles et un problème qu'elles portent aussi, puisque la
  ligne dépassée est celle qui est réécrite ; ⇧⌥↑ et ⇧⌥↓ les copient au-dessus ou
  au-dessous d'elles-mêmes ; ⇧⌘K les supprime ; ⌘↩ et ⇧⌘↩ ouvrent une ligne au-dessous ou au-dessus
  de celle du caret, de n'importe où sur elle, indentée comme Entrée indente. ⌃J les joint, ou la
  ligne du caret avec la suivante, comme VS Code les joint : les espaces et tabulations au début de la
  ligne suivante s'en vont, et un espace joint les deux sauf si la première est vide ou finit déjà par
  un espace ou une tabulation, réduits à ce seul espace (une espace insécable est du texte). Les tris,
  `CodeCommand.SortLinesAscending` et `SortLinesDescending`, n'ont pas de touche, comme dans VS Code, et
  se lancent d'un menu ou d'une palette par `Execute` : ils ordonnent sans tenir compte de la casse,
  puis par unité de code, de la même façon sur les deux cibles, ce que la collation d'une culture ne
  serait pas. Chaque opération est une étape d'annulation, et annuler et
  refaire ramènent la sélection avec les lignes. Une sélection qui finit à la colonne 0 ne prend pas
  cette ligne, la règle que suivent Tab et ⌘/, et une jonction la prend, comme celle de VS Code.
- **Plusieurs carets** (*Depuis 0.2.0-preview.66*) : ⌥⌘↑ et ⌥⌘↓ ajoutent un caret au-dessus ou au-dessous
  de chaque caret, ⌘D sélectionne le mot au caret puis ajoute son occurrence entière suivante, ⇧⌘L
  sélectionne toutes les occurrences, ⌥ et un appui ajoute un caret ou en retire un, et ⇧⌥ et un
  glissement sélectionnent une colonne. Chaque commande agit alors à chaque caret en une seule étape
  d'annulation : taper, effacer, Entrée, Tab et ⌘/, les opérations sur les lignes (les carets sur des lignes
  qui se touchent se déplacent en un bloc), un collage (une ligne par caret va une ligne à chacun, tout autre
  texte entier à tous) et une complétion acceptée. Les carets qui se rencontrent n'en font plus qu'un, comme
  VS Code fusionne ses curseurs, et le primaire est le dernier placé, comme celui de Rider : celui qu'on
  ramène dans la vue et celui qu'Échap garde. `Selections` les lit et les place tous, le primaire d'abord.
  Une méthode de saisie compose au primaire, et ce qu'elle valide est tapé à chaque caret.
- **Le déplacement** : une suite de ↓ à travers des lignes inégales se souvient de la colonne d'où
  elle est partie ; les pas de mot s'arrêtent là où un lecteur s'arrêterait ; un → simple réduit une
  sélection à son bord.
- **Annuler** : une suite de frappes est **une** étape ; déplacer le caret termine la suite ; taper
  par-dessus une sélection est une étape avec ce qui l'a remplacée, et un collage est une étape à lui ;
  une nouvelle édition tue la branche de rétablissement.

### Événements

```csharp
editor.Changed += change => { /* dirty flag, language server, diff */ };
editor.SelectionChanged += range => { /* status bar: Ln 12, Col 4 */ };
```

`Changed` porte le `CodeChange` : les éditions qu'un changement a faites, dans l'ordre où il les a
faites, chacune un `CodeEdit` avec sa plage, le texte retiré, le texte inséré et la sélection de chaque
côté (*Depuis 0.2.0-preview.66*). Un IDE s'abonne aux
**éditions, pas aux frappes**, parce qu'un collage et un refactor sont des éditions que personne n'a
tapées. Annuler et rétablir déclenchent aussi les éditions qu'ils ont faites (*Depuis 0.2.0-preview.65*),
et un changement sans éditions, `Replaced`, ne veut dire qu'un document remplacé en entier ;
`edit.Carry(range)` dit où une plage se trouve après une édition, la règle par laquelle voyagent les
problèmes de l'éditeur lui-même. Une commande qui édite à plus d'un endroit, une ligne déplacée, est une
seule étape d'annulation faite de plusieurs remplacements, entendue comme un seul changement une fois
tous faits, chaque plage là où les précédents ont laissé le texte, comme les changements de contenu d'un
serveur de langage, et annuler et rétablir s'entendent de même. Le document est déjà le résultat du
changement quand on l'entend, donc un écouteur porte ses plages à travers chaque édition avant de lire le
texte, et une plage qu'il signale pendant qu'il entend le changement reste là où il l'a signalée. Un
changement qu'un écouteur fait pendant qu'il en entend un autre est fait sur le texte que celui-ci a
laissé, et chaque écouteur l'entend après lui. `CodeHistory.Record` reçoit un `CodeStep`, les éditions d'une étape et toutes les sélections de chaque côté, et `Undo` et `Redo` rendent les remplacements qu'ils ont faits et les sélections qu'ils ont remises (*Depuis 0.2.0-preview.66*). Le texte inséré est le texte que le document contient, ses lignes
coupées là où le document les coupe : un collage qui portait des CR ou des CRLF arrive avec des LF, et
l'annulation après restaure le document exactement.

## Points d'extension pour un IDE

Ce sont des contrats que l'**app** met en œuvre ; le travail de l'éditeur est de placer ce qu'ils
renvoient.

```csharp
public interface ICodeCompletionProvider
{
    IReadOnlyList<char> TriggerCharacters => [];
    Task<CodeCompletionList> CompleteAsync(CodeDocument document, CodePosition position,
        CodeCompletionContext context, CancellationToken cancellation);
    Task<CodeCompletionItem> ResolveAsync(CodeCompletionItem item, CancellationToken cancellation) =>
        Task.FromResult(item);
}

public interface ICodeDiagnosticProvider { Task<IReadOnlyList<CodeDiagnostic>> DiagnoseAsync(…); }
public interface ICodeHoverProvider   { Task<CodeHover?> HoverAsync(…); }
public interface ICodeSignatureProvider { Task<CodeSignatureHelp?> SignatureHelpAsync(…); }
public interface ICodeFoldProvider    { Task<IReadOnlyList<CodeFold>> FoldsAsync(…); }
```

Asynchrones parce que la réponse traverse d'ordinaire une frontière de processus, et un éditeur qui s'y
bloque est un éditeur qui bégaie. `IndentationFoldProvider` est le fournisseur de replis par défaut :
il marche pour chaque langage, y compris ceux pour lesquels personne n'a écrit d'analyseur.

Les données qu'une app remet par image :

| Type | Pour |
|---|---|
| `CodeDiagnostic` | L'onde sous le code, la marque dans la gouttière, le message de la carte **et** la ligne dans la liste des problèmes. Un seul record, `Range` + `Severity` + `Message` (+ `Code`, `Source`). Voir [Les problèmes et la carte](#les-problèmes-et-la-carte). |
| `CodeDecoration` | Toute marque supplémentaire sur une plage : les correspondances d'une recherche, le symbole sous le caret, une accolade appariée, un morceau de diff. `Highlight`/`Squiggle`/`Outline`/`Strike`. |
| `CodeGutterMarker` | Les points d'arrêt, l'état git, l'instruction sur laquelle un débogueur s'est arrêté. |

## Complétion

*Depuis **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="sealed class CodeCompletion" src="src/eQuantic.UI.Code" -->

`CodeEditorController.Completion` est la complétion de l'éditeur : les fournisseurs qu'il interroge,
et la liste pendant qu'une est ouverte, comme un modèle qu'un test pilote avec des frappes et que
n'importe quel hôte dessine. `CodeEditor` dessine la liste
([plus bas](#la-liste-que-codeeditor-dessine)) ; un IDE qui dessine la sienne lit `IsOpen`,
`IsLoading`, `Items`, `Selected` et `Start`, et écoute `Changed`.

```csharp
var editor = new CodeEditorController(source, CodeLanguages.CSharp);
editor.Completion.Providers.Add(languageService);                   // ce qu'un IDE sait
editor.Completion.Providers.Add(new CodeKeywordCompletionProvider()); // les mots du langage
editor.Completion.Providers.Add(new CodeWordCompletionProvider());    // les mots déjà dans le fichier
```

Un contrôleur démarre **sans** fournisseur, et sans aucun aucune liste ne s'ouvre et aucune touche n'y
va : une liste que rien ne dessine ne doit jamais prendre Entrée. `CodeEditor` remet à son contrôleur
les mots du langage et ceux du document sauf si on lui dit autrement (`Completions`).

`CodeWordCompletionProvider` répond avant que la frappe ne revienne, donc il lit d'abord les lignes les
plus proches du caret, et pas plus de 50 000 caractères d'entre elles, la ligne propre du caret autour
du caret : un mot commencé coûte la même chose dans un fichier de n'importe quelle longueur, et ce
qu'un long fichier (ou une ligne minifiée) laisse de côté est ce qui se trouve le plus loin du mot qui
est tapé.

### Quand elle demande

Une liste interroge ses fournisseurs **une fois**, quand un mot commence, et filtre ce qu'ils ont
répondu à chaque frappe ensuite, ici et aussitôt : un service de langage est interrogé par mot, jamais
par touche.

| Quoi | Interroge | Pour le mot qui commence |
|---|---|---|
| Un des `TriggerCharacters` d'un fournisseur (le `.` après un nom) | ce fournisseur seul | après le caractère |
| Un mot commencé en tapant, hors d'un commentaire ou d'une chaîne, et qui n'est pas un nombre | chaque fournisseur | au début du mot |
| ⌃Espace (Ctrl+Espace sur Windows et Linux) | chaque fournisseur | au mot avant le caret, ou au caret |

Un fournisseur qui répond `IsIncomplete` est interrogé de nouveau dès que le mot change, avec le
déclencheur `Incomplete` ; les autres gardent leurs réponses tant que le mot grandit. Une réponse complète vaut pour les
mots qui prolongent le mot demandé, et pour eux seuls : quand le curseur revient avant ce mot, le fournisseur
est interrogé de nouveau pour le mot tel qu'il est, avec le déclencheur avec lequel la liste s'est ouverte. Une réponse qui arrive après que son mot
a été quitté, ou après une requête plus récente, est jetée, et le jeton de sa requête est annulé. Une
réponse qui se termine sur un autre fil est appliquée sur le fil d'UI, comme `SetState` l'est.

Chaque fournisseur répond pour son compte (*Depuis 0.2.0-preview.66*). Chaque réponse s'affiche dès
qu'elle arrive, listée dans l'ordre de `Providers` quel que soit l'ordre d'arrivée des réponses, et
l'entrée sélectionnée reste sélectionnée. La liste ne se ferme faute d'entrées qu'une fois que chaque
fournisseur interrogé a répondu, et `IsLoading` est vrai tant qu'il en reste un en cours. Interroger
de nouveau un fournisseur, après une réponse `IsIncomplete`, annule sa propre requête et aucune autre,
de sorte que la réponse d'un fournisseur lent arrive quand même. Une réponse incomplète est demandée de nouveau dès que le mot n'est plus celui pour lequel son
fournisseur a été interrogé en dernier, donc une requête encore en cours pour une lettre effacée depuis
est remplacée elle aussi, et une réponse qui retire toutes les entrées que son fournisseur offrait
les enlève à son arrivée, même quand un autre fournisseur est encore en cours. `Changed` annonce une
liste qui s'ouvre une fois ses requêtes parties, donc `IsLoading` le dit déjà.

### Les touches, pendant qu'une liste s'affiche

| Touche | Fait |
|---|---|
| ↓ ↑ | Parcourent la liste, en boucle de la dernière entrée à la première. Avec une seule entrée affichée, elles déplacent le caret. |
| PageDown PageUp | Une page (`PageSize`), en s'arrêtant à chaque bout. |
| Tab | Accepte l'entrée sélectionnée. |
| Entrée | L'accepte quand cela change le texte ; un mot tapé en entier termine sa ligne à la place. |
| Échap | Ferme la liste, et seulement la liste : le piège sur Tab reste armé et un dialogue autour de l'éditeur reste ouvert. |
| Un caractère de validation (`CommitCharacters`) | Accepte, puis tape le caractère : `Console.` prend `Console` et continue vers ses membres. |

Chaque autre touche, ⌃Espace et celles de la liste comprises, réarme le piège sur Tab : après Échap,
⌃Espace et Échap, Tab indente toujours.

Accepter écrit par-dessus le mot tapé, ou par-dessus la plage propre du fournisseur (`Replacing`), dont
la fin garde sa distance par rapport à la fin de la ligne : ce qui est tapé ou supprimé au caret la
déplace, et un déplacement du caret non. Cela laisse le caret après le texte, et c'est une étape
d'annulation. La liste se ferme quand le caret quitte le mot (une autre ligne, avant son début, une
sélection, un caractère qui termine un mot), quand l'éditeur perd le clavier et quand son document est
remplacé.

### Le classement

`CodeFuzzyMatch` est le filtre, et il est public pour tout ce qui d'autre réduit pendant qu'une
personne tape : les caractères du motif dans l'ordre, la casse de côté, le premier là où une partie du
mot commence (`bc` trouve `BarChart`, `col` trouve `Column`, `lum` ne trouve rien), et la meilleure
façon de poser l'un sur l'autre, une suite au-dessus des mêmes caractères séparés. Les correspondances
égales passent par le `SortText` du fournisseur, puis par le libellé. Parmi les meilleures
correspondances, une entrée qu'un fournisseur marque `Preselect` est sélectionnée. Deux fournisseurs
qui offrent une entrée (un libellé, un texte inséré) la listent une fois, comme la copie du premier
fournisseur qui correspond au mot. Une entrée qui insère un snippet est une autre entrée que celle qui
insère du texte : le `for` du langage et un snippet nommé `for` apparaissent tous les deux.

### Écrire un fournisseur

```csharp
public sealed class ColumnNames(IReadOnlyList<string> columns) : ICodeCompletionProvider
{
    public Task<CodeCompletionList> CompleteAsync(CodeDocument document, CodePosition position,
        CodeCompletionContext context, CancellationToken cancellation) =>
        Task.FromResult(new CodeCompletionList(
            columns.Select(name => new CodeCompletionItem(name, CodeCompletionKind.Field)).ToList()));
}
```

Les contrats sont ceux du Language Server Protocol, typés, donc un client LSP est un adaptateur : le
déclencheur `Typing` du contexte est l'`Invoked` de LSP, `IsIncomplete` son `isIncomplete`, `Replacing`
sa plage d'édition, `ResolveAsync` son `completionItem/resolve`, et le jeton son `$/cancelRequest`.
`CodeCompletionKind` a chaque sorte que LSP a.

L'échec d'un fournisseur est le sien : un qui lève, dont la réponse échoue, ou dont le callback sur le
jeton lève quand la liste l'annule (une connexion qui a lâché) est signalé par `Failed`, et la liste
continue avec ce que les autres ont offert. Aucune frappe n'échoue pour lui. Une
`OperationCanceledException` est l'annulation propre de la requête seulement quand la liste l'a
annulée, et l'échec du fournisseur sinon.

### Snippets

*Depuis **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="class CodeSnippet" src="src/eQuantic.UI.Code" -->

Une entrée peut insérer un snippet : du texte avec des taquets, écrit dans la syntaxe de snippets du Language
Server Protocol, dans laquelle sont écrits les snippets de VS Code et les éléments de tout serveur de langage.
`CodeSnippet.Parse` la lit et n'échoue jamais : ce qui n'est pas de la syntaxe est du texte, comme VS Code la
lit.

| Syntaxe | Ce que c'est |
|---|---|
| `$1`, `${1}` | un taquet |
| `${1:nom}` | un espace réservé, sélectionné quand son taquet est atteint ; les espaces réservés s'imbriquent |
| `${1\|un,deux\|}` | un choix : ses options s'affichent en liste au taquet |
| `$0` | le taquet final ; sans lui, la fin du snippet |
| un taquet écrit deux fois | un miroir, tapé avec son taquet |
| `$TM_SELECTED_TEXT`, `$TM_CURRENT_LINE`, `$TM_CURRENT_WORD`, `$TM_LINE_INDEX`, `$TM_LINE_NUMBER` | les variables ; `${NOM:défaut}` en dote une d'une valeur par défaut, et une inconnue est un espace réservé qui porte son nom |

```csharp
// Une entrée qui en insère un, depuis le fournisseur de l'app ou l'adaptateur d'un serveur de langage :
new CodeCompletionItem("for", CodeCompletionKind.Snippet)
{
    Snippet = CodeSnippet.Parse("for (var ${1:i} = 0; $1 < ${2:count}; $1++)\n{\n\t$0\n}"),
};

// Des snippets nommés, comme les liste un fichier de snippets de VS Code :
editor.Completion.Providers.Add(new CodeSnippetCompletionProvider(
[
    new CodeSnippetDefinition("for", "for (var ${1:i} = 0; $1 < ${2:count}; $1++)\n{\n\t$0\n}", "A loop"),
]));

// Une commande de l'app, le bouton d'une barre d'outils :
editor.InsertSnippet(CodeSnippet.Parse("Console.WriteLine($1);$0"));
```

Une fois inséré, un snippet est une session, `editor.Snippet`, comme celle de VS Code :

- Tab va au taquet suivant et ⇧Tab au précédent, chaque endroit où le taquet est écrit sélectionné avec lui :
  un miroir est un caret, donc ce qui est tapé au taquet l'est à chacun. Atteindre le taquet final termine la
  session, tout comme Échap, une annulation et un caret qui quitte le snippet. ⇧Tab au premier taquet désindente.
- Le taquet où se trouvent les carets prend ce qui est tapé à ses bords, et les autres non : taper à la fin de
  `${1:a}` à côté de `$2` allonge le premier et laisse le second après la frappe.
- Un taquet imbriqué dans un espace réservé tapé par-dessus disparaît.
- Un choix affiche ses options en liste au taquet, toutes tant que l'espace réservé est sélectionné, et celle
  retenue est écrite à chaque endroit où le taquet est écrit.
- Avec plusieurs carets, une copie entre à chacun, et un taquet est tapé dans toutes les copies à la fois.
- Chaque ligne après la première prend l'indentation de la ligne où le snippet est inséré, et une tabulation
  en début de ligne est le pas d'indentation du langage.
- Les espaces réservés sont surlignés dans la teinte informative du thème, sur le web et sur Photon.

Un adaptateur LSP associe un élément dont l'`insertTextFormat` est `Snippet` à `Snippet = CodeSnippet.Parse(insertText)`.
Une transformation (`${1/(.*)/${1:/upcase}/}`) est lue puis abandonnée : son taquet entre comme il entrerait
sans elle.

### La liste que `CodeEditor` dessine

*Depuis **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="ICodeCompletionProvider>? Completions" src="src/eQuantic.UI.Components" -->

Pendant que sa complétion affiche une liste, `CodeEditor` la dessine au mot qu'elle complète, par la
surface de code et dans les coordonnées propres du code, donc la liste se déplace avec le code à
mesure que le code défile.

```csharp
new CodeEditor(source, "csharp")
{
    Height = SizeValue.Fill,
    // D'où elle complète, dans cet ordre. Null, la valeur par défaut, ce sont les mots du langage et
    // ceux du document ; une liste vide, c'est aucune complétion.
    Completions = [languageService, new CodeKeywordCompletionProvider(), new CodeWordCompletionProvider()],
}
```

Un éditeur en lecture seule ne complète rien, quoi qu'on lui donne, et rendre un éditeur en lecture
seule ferme la liste qu'il affiche et jette une réponse encore en chemin. L'éditeur remet les
fournisseurs à son contrôleur une fois, et de nouveau seulement quand la liste contient d'autres
fournisseurs (une liste que le parent a changée sur place comprise), donc un parent qui reconstruit
avec les mêmes ne change rien, et une liste déjà affichée continue avec les fournisseurs avec lesquels
elle a été demandée. Il ne retire que ce qu'il a mis : un fournisseur qu'une app a ajouté elle-même à
`Editor.Completion.Providers` reste à côté d'eux.

- **Où elle se tient.** Une ligne sous le mot, ses libellés alignés avec ce qui a été tapé. Quand une
  page de rangées ne tient pas en dessous à l'intérieur du viewport de l'éditeur et tient au-dessus,
  elle se tient par-dessus la ligne ; quand aucun côté ne tient une page, elle prend le plus large et
  montre autant de rangées qu'il en tient, jamais moins d'une. Son bord droit reste dans le viewport.
  Un éditeur qui épouse son code a la hauteur du code comme viewport, donc un éditeur de deux lignes
  montre une liste courte ; le code d'un éditeur borné remplit son viewport, donc un fichier court
  dans un panneau haut a la place du panneau.
- **Ce qu'une rangée dit.** Les rangées sont les lignes propres du code, la hauteur de ligne de
  l'éditeur dans sa police de code : la sorte de l'entrée en une lettre, dans la couleur que le code
  donne à ce qu'elle nomme, son libellé avec ce que le mot a fait correspondre dans la couleur
  d'accent, et son détail, atténué. L'entrée sélectionnée est lavée, et sa documentation s'affiche sous
  la liste (au-dessus, quand la liste se tient par-dessus la ligne) dès que son fournisseur l'a
  résolue, en jusqu'à quatre lignes de texte brut. Elle prend la place que les rangées laissent de ce
  côté et pas plus, autant de ses lignes qu'il en tient ou aucune : les rangées ne lui cèdent jamais,
  donc la liste ne saute pas à mesure que la sélection se déplace entre des entrées avec et sans
  documentation. Une rangée plus longue que la liste coupe d'abord son détail puis son libellé, chacun
  finissant par des points de suspension, en comptant les cellules que la grille du code donne à chaque
  caractère (un caractère large ou un emoji en prend deux) et sans jamais couper dans l'un, et son nom
  pour les technologies d'assistance garde les deux entiers.
- **Une page.** La liste affiche jusqu'à douze rangées et ne bâtit que celles-là, la première suivant
  la sélection au-delà de chaque bout. PageUp et PageDown avancent des rangées affichées, et une marque
  à droite dit où la page se situe dans l'ensemble.
- **Une pression** sur une rangée l'accepte, et le clavier reste dans le code
  (`Pressable.CanRequestFocus`). Une pression sur la liste qu'aucune rangée ne prend ne déplace aucun
  caret.
- **Technologies d'assistance.** Sur le web la liste est la listbox de l'input de code : pendant
  qu'elle s'affiche, l'input dit `aria-autocomplete="list"`, nomme la liste dans `aria-controls` et
  l'option sélectionnée dans `aria-activedescendant`. Sur Photon les rangées s'annoncent comme des
  options après le champ de code, la sélectionnée sélectionnée.

| Lettre | Sortes |
|---|---|
| `m` | méthode, fonction, constructeur |
| `v` | champ, variable |
| `p` | propriété |
| `e` | événement |
| `C` `S` `I` `E` `T` `N` | classe, struct, interface, enum, paramètre de type, module |
| `c` | constante, membre d'enum |
| `#` | valeur, unité, couleur |
| `k` | mot-clé |
| `s` | extrait |
| `o` | opérateur |
| `r` `f` `d` | référence, fichier, dossier |
| `a` | texte (un mot du document) |

Clôturé, exprès : une molette sur la liste fait défiler le code et non la liste, que les flèches et les
touches de page parcourent ; et la documentation est du texte brut jusqu'à ce que la carte de survol
rende du Markdown.

## Les problèmes et la carte

*Depuis **0.2.0-preview.65***  <!-- eq:since 0.2.0-preview.65 symbol="class CodeDiagnostics" src="src/eQuantic.UI.Code" -->

Un éditeur montre les problèmes de son code, et explique ce sur quoi le pointeur se pose. Deux
sessions du contrôleur les tiennent, comme la complétion en est une :
`CodeEditorController.Diagnostics` (`CodeDiagnostics`) et `CodeEditorController.Hover`
(`CodeHoverSession`), conduites par des touches, du texte et des pointeurs dans un test sans écran.
`CodeEditor` dessine les deux.

```csharp
new CodeEditor(source, "csharp")
{
    Height = SizeValue.Fill,
    Diagnostics = lastBuild.Problems,      // ce que l'app sait : la sortie d'un build, une analyse
    DiagnosticProviders = [_analyzer],     // interrogés pendant que le texte change
    HoverProviders = [_languageService],   // ce qui explique le code
}
```

### Les problèmes

- **Deux sources, une liste.** Les problèmes que l'app signale (`Diagnostics`, ou `Report` sur la
  session) et la dernière réponse de chaque fournisseur s'affichent ensemble, dans l'ordre du
  document, le pire d'abord parmi ceux qui commencent ensemble. Un signalement ne remplace que ce que
  l'app a signalé avant, et une réponse que ce que ce fournisseur a répondu avant. Un parent qui
  reconstruit avec d'autres problèmes les remet à l'éditeur que sa position garde ; les mêmes problèmes
  à nouveau ne changent rien.
- **Interrogés quand la frappe s'arrête.** Une édition relance une attente de `Delay` (500 ms) ; quand
  elle se termine, chaque fournisseur est interrogé sur le document tel qu'il est. Une seule requête
  part à la fois : l'édition suivante annule son jeton, et une réponse qui arrive après une édition plus
  récente est écartée, que son fournisseur ait respecté le jeton ou non. `Check()` interroge tout de
  suite, ce que fait l'éditeur quand on lui remet ses fournisseurs. Un fournisseur qui lève une
  exception déclenche `Failed`, et les problèmes des autres s'affichent toujours.
- **Un problème voyage avec le texte dont il parle.** Chaque édition emporte chaque problème à travers elle au moment où le document la reçoit, annuler et rétablir compris, jusqu'à ce que celui qui l'a signalé le signale de nouveau : le
  texte tapé avant lui le déplace, le texte tapé juste avant ou juste après lui n'en fait pas partie, et
  une réécriture de son texte reste couverte par lui. Un document remplacé en entier les écarte tous. Un problème signalé à tout moment décrit le texte tel qu'il est alors, y compris un problème qu'un écouteur signale pendant qu'il entend un changement (*Depuis 0.2.0-preview.66*). `CodeEdit.Carry(range)` est la même règle, publique, pour tout ce qu'un IDE garde d'autre sur le
  texte.
- **Dessiné dans sa gravité.** Une erreur, un avertissement et une information sont une onde sous leur
  plage, dans la couleur destructive, celle d'avertissement et celle d'information ; un indice est trois
  points sous ses premiers caractères, atténués (`CodeDecorationKind.Dots`). Un problème sans largeur
  est dessiné sous le caractère où il se trouve. La gouttière marque chaque ligne qui porte une erreur
  ou un avertissement, le pire décidant, sauf si le marqueur propre de l'app est sur cette ligne.
- **F8 et Shift+F8** placent le caret au début du problème suivant ou du précédent, en faisant le tour
  à chaque bout, et montrent sa carte. Elles ne sont à l'éditeur que tant qu'il porte un problème.
- **Seul un changement est annoncé.** `Changed` est déclenché quand les problèmes diffèrent de ceux
  qu'il y avait. Un fournisseur est connu par sa référence, comme un contrôleur, alors gardez-le dans un
  champ : un fournisseur créé dans `Build` est un nouveau à chaque build, et il est interrogé de nouveau
  tout de suite.

```csharp
public sealed class TodoFinder : ICodeDiagnosticProvider
{
    public Task<IReadOnlyList<CodeDiagnostic>> DiagnoseAsync(CodeDocument document,
        CancellationToken cancellation)
    {
        var found = new List<CodeDiagnostic>();
        for (var line = 0; line < document.LineCount; line++)
        {
            var at = document.Line(line).IndexOf("TODO", StringComparison.Ordinal);
            if (at < 0) continue;
            found.Add(new CodeDiagnostic(new CodeRange(new CodePosition(line, at), new CodePosition(line, at + 4)),
                "Something is left to do.", CodeDiagnosticSeverity.Information) { Source = "todo" });
        }
        return Task.FromResult<IReadOnlyList<CodeDiagnostic>>(found);
    }
}
```

### La carte

- **Un pointeur au repos.** Se poser sur un caractère pendant `Delay` (300 ms, le
  `editor.hover.delay` de VS Code) montre la carte du mot dessous, ou du problème dessous hors de tout
  mot. Un pointeur qui passe n'interroge rien, et un pointeur qui glisse non plus. Après la fin d'une
  ligne, dans la gouttière et sous la dernière ligne le pointeur n'est sur aucun caractère, et une
  carte qu'il a montrée se ferme.
- **Ce qu'elle contient.** Les problèmes signalés là où elle a été demandée, le pire d'abord, chacun
  avec la marque de sa gravité, son message et, atténués, sa source et sa règle ; puis ce que les
  fournisseurs ont répondu, une signature dans la police du code et son texte, dans l'ordre de
  `Providers`. Elle s'affiche dès qu'il y a quelque chose à montrer et grandit à mesure qu'arrivent les
  réponses suivantes ; une réponse pour un mot que le pointeur a quitté est écartée. Les problèmes sont
  ceux qui s'y trouvent maintenant : un problème signalé après l'apparition de la carte la rejoint, et un
  problème retiré la quitte, la carte se fermant quand il ne reste rien.
- **Où elle se place.** Au-dessus de la ligne qu'elle explique, son bord gauche sur celui du mot, et
  sous la ligne quand la vue n'a pas de place au-dessus ; dans la vue à l'horizontale, aussi loin que le
  code glisse. Elle est aussi large que sa ligne la plus longue, jusqu'à 80 colonnes et la vue, et
  chaque texte passe à la ligne sur huit lignes au plus.
- **Comment elle se ferme.** Elle reste tant que le pointeur est sur le mot ou sur la carte elle-même :
  un pointeur sur la carte est à la carte, et une pression là ne déplace aucun caret. Elle se ferme
  quand le pointeur se pose ailleurs ou quitte l'éditeur, avec Échap (que la carte prend avant tout ce
  qui entoure l'éditeur, emportant une liste demandée qui ne s'affiche pas encore), avec une pression dans le code, et quand la liste de complétion s'ouvre : une
  seule chose à la fois se tient sur le caret.
- **Le clavier.** ⌘K ⌘I (Ctrl+K Ctrl+I) montre tout de suite la carte du caret, et F8 la carte du
  problème où il est allé. Une carte que le clavier a demandée reste pendant que le pointeur passe, se
  ferme quand le caret bouge ou que le texte change, et est une live region polie sur les deux cibles,
  de sorte qu'un lecteur d'écran dit ce que la touche a fait venir ; une carte que le pointeur a demandée
  ne l'est pas, puisqu'un pointeur au repos ne demande à personne de parler.

```csharp
public sealed class Summaries(IReadOnlyDictionary<string, string> summaries) : ICodeHoverProvider
{
    public Task<CodeHover?> HoverAsync(CodeDocument document, CodePosition position,
        CancellationToken cancellation)
    {
        var word = document.WordAt(position);
        var name = document.TextIn(word);
        return Task.FromResult(summaries.TryGetValue(name, out var text)
            ? new CodeHover(word, text) { Signature = $"class {name}" }
            : null);
    }
}
```

La carte est une note de la surface de code (`CodeSurface.Notes`), dessinée sur le code et le caret
dans les coordonnées propres du code, comme la liste de complétion en est les options, si bien qu'elle
bouge avec le code. L'écran `/code` du sample du tableau de bord a les deux : un champ mal orthographié
est une erreur, et le corriger lui retire son onde.

Clôturé, exprès : la carte ne prend pas le clavier, donc une longue réponse est coupée plutôt que
défilée ; son texte est brut jusqu'à ce qu'elle rende du Markdown ; et le panneau des problèmes d'un IDE
appartient à l'app, sur `Diagnostics.Items` et `Diagnostics.Changed`.

## L'aide à la signature

*Depuis **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="class CodeSignatureHelpSession" src="src/eQuantic.UI.Code" -->

Pendant qu'un appel s'écrit, un panneau au-dessus de la ligne du caret montre la signature appelée
et marque l'argument où se trouve le caret, comme les indicateurs de paramètres de VS Code.
`CodeEditorController.SignatureHelp` (`CodeSignatureHelpSession`) le tient, piloté par des touches et
du texte dans un test sans écran, et `CodeEditor` le dessine.

```csharp
new CodeEditor(source, "csharp")
{
    Height = SizeValue.Fill,
    SignatureProviders = [_languageService],   // what explains the calls
}
```

- **Quand il s'ouvre.** Taper l'un des `TriggerCharacters` d'un fournisseur (`(` par défaut)
  interroge chaque fournisseur, comme le fait VS Code (le caractère dit quand interroger, et
  chaque fournisseur lit l'appel lui-même), et ⇧⌘Espace (Ctrl+Maj+Espace) interroge chaque
  fournisseur au caret. Un éditeur sans fournisseur ne prend aucune des deux touches et n'interroge
  rien.
- **Tant qu'il s'affiche.** Chaque modification et chaque déplacement du caret interrogent de nouveau
  après `Delay` (120 ms, celui de VS Code), et l'un des `RetriggerCharacters` d'un fournisseur (`,` par
  défaut) interroge tout de suite. Une seule requête est en cours à la fois, et une réponse qui arrive
  après une plus récente est jetée. Tous les fournisseurs sont interrogés à la fois, et le panneau
  montre la première réponse, dans l'ordre de `Providers`, qui contient une signature, de sorte qu'un
  fournisseur lent ne retient aucun autre. Un fournisseur qui lève une exception déclenche `Failed`.
- **Le fournisseur décide.** Sa réponse (`CodeSignatureHelp`) dit quelle signature s'applique
  (`ActiveSignature`) et sur quel argument se trouve le caret (`ActiveParameter`, ou celui d'une
  signature), un argument nommé compris ; l'éditeur ne compte aucune virgule. Une réponse sans
  signature ferme le panneau, et c'est ainsi qu'il se ferme quand le caret quitte l'appel.
  `CodeSignatureContext` dit pourquoi le fournisseur a été interrogé (`Trigger`, `Character`), si un
  panneau s'affiche (`IsRetrigger`) et ce qu'il montre (`Active`).
- **Les touches.** Avec plus d'une signature, ↓ et ↑ les parcourent, en faisant le tour aux extrémités,
  et ⌥↓ et ⌥↑ (Alt+↓, Alt+↑) font de même à côté d'une liste de complétion, qui garde les flèches seules tant qu'elle liste plus d'une
  entrée, comme celle de VS Code. Le choix tient tant que l'appel garde autant de signatures. Avec une seule signature, ou
  tant qu'une carte cache le panneau, les flèches déplacent le caret et ⌥↑ et ⌥↓ les lignes
  (*Depuis 0.2.0-preview.66*). Échap ferme le panneau, après
  une liste et une carte, qu'il ferme d'abord, emportant une liste demandée qui ne s'affiche pas encore,
  et Tab indente toujours. Le clavier qui s'en va, un autre document et les fournisseurs retirés le ferment aussi.
- **Où il se place.** Au-dessus de la ligne du caret, son bord gauche sur le caret, et sous la ligne
  quand la vue n'a pas de place au-dessus. Avec une liste de complétion affichée, il passe de l'autre
  côté de la ligne, pour que les deux s'affichent, et n'est pas dessiné quand ce côté n'a pas de
  place. Une carte de survol le cache sans le fermer.
- **Ce qu'il montre.** Le libellé de la signature dans la police du code, l'argument où se trouve le
  caret dans la couleur d'accent (le libellé de chaque paramètre trouvé dans celui de la signature,
  dans l'ordre et comme mot entier) et, avec des surcharges, laquelle s'affiche sur combien (`2/3`) ;
  puis le libellé et la documentation du paramètre ; puis la documentation de la signature. C'est une
  live region polie sur les deux cibles.

```csharp
/// <summary>The calls to Add, in miniature: a real app hands its language service.</summary>
public sealed class AddCalls : ICodeSignatureProvider
{
    private static readonly CodeSignature Add = new("void Add(decimal amount, string note)")
    {
        Documentation = "Adds an amount to the total.",
        Parameters =
        [
            new CodeSignatureParameter("decimal amount") { Documentation = "More than zero." },
            new CodeSignatureParameter("string note"),
        ],
    };

    public Task<CodeSignatureHelp?> SignatureHelpAsync(CodeDocument document, CodePosition position,
        CodeSignatureContext context, CancellationToken cancellation)
    {
        var text = document.Line(position.Line);
        var before = text[..Math.Min(position.Column, text.Length)];
        var open = before.LastIndexOf("Add(", StringComparison.Ordinal);
        // Outside a call to Add, or past its closing parenthesis: no signature, and the panel closes.
        if (open < 0 || before.IndexOf(')', open) >= 0) return Task.FromResult<CodeSignatureHelp?>(null);
        var argument = before[open..].Count(c => c == ',');
        return Task.FromResult<CodeSignatureHelp?>(new CodeSignatureHelp([Add]) { ActiveParameter = argument });
    }
}
```

Le panneau est une note de la surface du code, comme la carte, donc il bouge avec le code. L'écran
`/code` du sample du tableau de bord explique les appels du grand livre (`LedgerSignatures`), et lit une chaîne, un caractère ou un
commentaire par les jetons C# du SDK lui-même (`CodeHighlighter.TokensFor`), où une virgule ou une
parenthèse ne sépare rien : tapez-y `Add(`, ou `new Invoice(`.

Borné, exprès : la documentation est du texte brut jusqu'à ce que le panneau rende du Markdown ; un
paramètre est son libellé, trouvé dans celui de la signature, là où LSP admet aussi les décalages du
libellé, qu'un adaptateur transforme en texte qu'ils couvrent ; et les surcharges se parcourent au
clavier, le panneau ne dessinant aucune flèche à presser.

## Aller à une ligne, à un symbole, et revenir

*Depuis **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="class CodeGoTo" src="src/eQuantic.UI.Code" -->

`⌃G` (Ctrl+G) et `⇧⌘O` (Ctrl+Shift+O) ouvrent un champ au-dessus du haut du code, comme le quick input de VS
Code se tient au-dessus de son éditeur. `CodeEditorController.GoTo` (`CodeGoTo`) le tient, piloté par des
touches et du texte dans un test sans écran, et son texte garde les préfixes de VS Code : `:` va à une ligne
et `@` à un symbole, donc effacer l'un et taper l'autre passe de l'un à l'autre.

- **Une ligne** est lue comme VS Code la lit : `40`, `40:5`, `40,5` ou `40#5`, un nombre négatif comptant
  depuis la fin, un nombre au-delà de l'une ou l'autre extrémité la ligne la plus proche, et la colonne une
  colonne visible, où une tabulation prend les cellules jusqu'à son arrêt.
- **Un symbole** est ce que déclarent les fournisseurs de symboles de l'éditeur, aplati comme l'outline de VS
  Code l'aplatit, chacun avec le nom du symbole qui le contient. Ce qui est tapé les filtre : le premier mot
  contre le nom et les autres contre le conteneur (`@add ledger`), dans l'ordre du même comparateur que la
  complétion. Sans rien de tapé, le symbole où se trouve le caret est sélectionné, et ↑ ↓ et les touches de
  page parcourent la liste.
- **Le code suit ce qui est lu** : il est centré sur la ligne ou le symbole, dont les lignes sont surlignées,
  et le caret reste où il était. Entrée y va et rend le clavier au code, et Échap rend la vue exactement comme
  elle était. Un clic dans le code ferme le champ là où se tient la vue et tombe là où l'on a pointé, comme un
  clic dans l'éditeur de VS Code masque son quick input.

Les symboles viennent de `ICodeSymbolProvider`, sur le modèle du `textDocument/documentSymbol` de LSP, donc un
adaptateur fait correspondre `range`, `selectionRange`, `kind` et la marque d'obsolescence un pour un :

```csharp
public sealed class Outline : ICodeSymbolProvider
{
    public Task<IReadOnlyList<CodeSymbol>> SymbolsAsync(CodeDocument document, CancellationToken cancellation) =>
        Task.FromResult<IReadOnlyList<CodeSymbol>>(
        [
            new CodeSymbol("Ledger", CodeSymbolKind.Class, wholeClass, whereItsNameIs)
            {
                Children = [new CodeSymbol("Balance", CodeSymbolKind.Method, wholeMethod, whereItsNameIs)],
            },
        ]);
}

new CodeEditor(source, "csharp") { SymbolProviders = [_outline] };   // gardé dans un champ, comme tout fournisseur
```

**La liste des sauts.** Chaque mouvement du caret est entendu par `CodeEditorController.JumpList`, selon les
règles de l'historique de navigation de VS Code : un mouvement de dix lignes ou plus est un nouvel endroit, un
plus proche remplace l'endroit qu'il a quitté, et un saut, une ligne ou un symbole où l'on est allé, est
toujours un endroit à part. `⌃-` et `⌃⇧-` (Alt+← et Alt+→ sous Windows et Linux) la parcourent, un endroit
hors de la vue est centré, et cinquante endroits sont gardés. Les endroits sont portés à travers chaque
modification, comme ceux de Rider, donc une ligne insérée au-dessus de l'un n'envoie pas le retour à la ligne
qui était là.

**Révéler une position.** `RevealInCenter(position)` et `RevealInCenterIfOutsideView(position)` amènent une
position au milieu de la vue sans déplacer le caret, comme les méthodes du même nom de Monaco. L'éditeur
connaît la vue où il est dessiné (`View`) et lui demande de défiler (`VerticalScroll`, `HorizontalScroll`),
et `CodeEditor` remet les demandes à ses vues défilantes, qui vont où un `ScrollView.Request` le demande, une
fois par demande : le `ScrollController.jumpTo` de Flutter, comme donnée.

Écarté, exprès : les décalages `::` et le regroupement par sorte `@:`, ajouts ultérieurs de VS Code ; un
historique entre documents, qui appartient à un IDE qui en tient plusieurs, comme celui de VS Code vit dans son
workbench et non dans Monaco ; et le barré d'un symbole obsolète, dessiné dans l'encre atténuée jusqu'à ce que
le vocabulaire ait un barré pour le texte.

## Définitions et références

*Depuis **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="class CodeDefinitions" src="src/eQuantic.UI.Code" -->

`F12` va là où le nom sous le caret est défini, `⌘F12` (Ctrl+F12) là où il est implémenté, et `⇧F12` trouve
où il est utilisé, comme VS Code les associe. `GoToDeclaration` et `GoToTypeDefinition` sont aussi des
commandes, auxquelles VS Code ne donne pas de touche, que le menu d'une app exécute par `Execute`.

- **Une réponse est visitée** : le caret à son début, la ligne amenée près du haut de la vue quand elle est
  hors de la vue (un cinquième de la vue au-dessus, cinq lignes au moins, comme VS Code révèle là où il va), et
  le saut enregistré dans la liste des sauts, pour que `⌃-` revienne.
- **Plusieurs sont listées** dans le champ aller à, au-dessus du code : une rangée par endroit, le texte de sa
  ligne avec le nom marqué, et sa ligne et sa colonne. L'endroit le plus proche du caret est sélectionné, le
  code est centré sur celui qui est sélectionné et ses lignes surlignées, ce qui est tapé filtre les rangées
  par leur texte, Entrée y va et Échap rend la vue exactement.
- **Aucune est dite** dans une carte au caret, avec les mots de VS Code (« Aucune définition trouvée pour
  'amount' »), jusqu'à ce que le caret bouge, que le texte change ou qu'une touche soit pressée.
- **Sur la définition elle-même**, `F12` trouve ses références, la commande alternative de VS Code.
- **`F4` et `⇧F4` parcourent les endroits de la dernière liste**, le suivant et le précédent, la liste ouverte
  ou non, chacun un saut. Les endroits sont portés à travers chaque modification, comme ceux de la liste des
  sauts, si bien que corriger chaque usage d'un nom, l'un après l'autre, continue de parcourir les bons
  endroits.

**`⌘` sur un nom** (Ctrl sous Windows et Linux) demande où il est défini, et quand un fournisseur répond, le
nom est souligné et le pointeur devient une main ; un clic à cet endroit va à la définition. Presser `⌘` avec
le pointeur au repos montre aussi le lien, et le relâcher, une autre touche, un glissement, une modification
ou un défilement l'enlèvent. `⌥` et un clic ajoutent toujours un caret, sur toutes les cibles.

**Un endroit dans un autre document appartient à l'app.** L'éditeur tient un document, donc une définition
dans un autre fichier déclenche `OnOpenRequested` avec son `CodeLocation`, et l'app ouvre le fichier et y pose
le caret :

```csharp
new CodeEditor(source, "csharp")
{
    DefinitionProviders = [_names],   // kept in fields, as every provider is
    ReferenceProviders = [_names],
    OnOpenRequested = place => Open(place.Document!, place.Range.Start),
};
```

Les réponses viennent de `ICodeDefinitionProvider` et `ICodeReferenceProvider`, sur le modèle de
`textDocument/definition` de LSP (avec `declaration`, `typeDefinition` et `implementation`, les quatre demandés
par une méthode et distingués par `CodeDefinitionKind`) et de `textDocument/references`. Un `CodeLocation` est
une plage, et le document où elle se trouve, nul pour celui de l'éditeur :

```csharp
public sealed class Names : ICodeDefinitionProvider, ICodeReferenceProvider
{
    public Task<IReadOnlyList<CodeLocation>> DefinitionsAsync(CodeDocument document, CodePosition position,
        CodeDefinitionKind kind, CancellationToken cancellation) =>
        Task.FromResult<IReadOnlyList<CodeLocation>>(
            [new CodeLocation(whereItIsDeclared), new CodeLocation(range) { Document = "src/Ledger.cs" }]);

    public Task<IReadOnlyList<CodeLocation>> ReferencesAsync(CodeDocument document, CodePosition position,
        CancellationToken cancellation) => Task.FromResult(everyUse);
}
```

Tous les fournisseurs sont interrogés à la fois, leurs réponses sont réunies dans l'ordre du document, chaque
endroit une fois, et une réponse arrivée après que le caret a bougé ou que le texte a changé est écartée.
`RevealNearTopIfOutsideView(position)` est la révélation qu'utilise une définition, pour une commande de l'app.

Écarté, exprès : le peek de VS Code, un éditeur incrusté entre les lignes, là où la liste prévisualise dans
l'éditeur lui-même ; le code de la définition dans une carte tant que `⌘` est tenu ; l'ouverture sur le côté
(`⌘⌥` et un clic) ; et un historique entre documents, qui appartient à un IDE qui en tient plusieurs.

## Où se trouve un nom, et comment le renommer

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class CodeRename" src="src/eQuantic.UI.Code" -->

Laissez le caret sur un nom et tous les autres endroits où il se trouve dans le document sont surlignés, ceux qui
l'écrivent dans une autre couleur que ceux qui le lisent. `F2` le renomme : un champ s'ouvre sous le nom, avec le nom
sélectionné dedans, Entrée écrit le nouveau partout, et Échap laisse le texte comme il était.

- **Sans service de langage, c'est le texte qui répond** : le même mot, entier et dans la même casse, d'une seule
  couleur. `HighlightOccurrences = false` éteint les surlignages.
- **Écrire enlève les surlignages**, et ils reviennent quand le caret bouge à nouveau. Les correspondances de la
  recherche et les crochets sont dessinés par-dessus.
- **Renommer est une seule étape d'annulation**, et `OnChanged` l'entend comme il entend une touche. Un nom laissé
  tel quel, ou vide, ferme le champ et ne demande rien.
- **Ce qui ne peut pas être renommé dit pourquoi** dans une carte au caret, avec les mots du fournisseur lui-même, et
  rien n'est écrit.
- **`F2` n'est à l'éditeur que lorsqu'il peut renommer** : sans fournisseur, ou dans un éditeur en lecture seule, la
  touche continue vers votre app.

```csharp
new CodeEditor(source, "csharp")
{
    OccurrenceProviders = [_names],   // kept in fields, as every provider is
    RenameProviders = [_names],
    OnEditRequested = documents => Write(documents),
};
```

**Les modifications dans d'autres documents sont à l'app.** L'éditeur tient un document, il écrit donc les
modifications de celui-là et remet les autres à `OnEditRequested`, toutes en un appel. Sans lui ces modifications sont
perdues, et le nom n'est renommé que dans ce fichier.

Les deux réponses ont la forme du LSP (`textDocument/documentHighlight`, `prepareRename` et `rename`) :

```csharp
public sealed class Names : ICodeOccurrenceProvider, ICodeRenameProvider
{
    public Task<IReadOnlyList<CodeOccurrence>?> OccurrencesAsync(CodeDocument document, CodePosition position,
        CancellationToken cancellation) =>
        Task.FromResult<IReadOnlyList<CodeOccurrence>?>(
            [new CodeOccurrence(declaration, CodeOccurrenceKind.Write), new CodeOccurrence(use, CodeOccurrenceKind.Read)]);

    public Task<CodeRenameTarget?> PrepareAsync(CodeDocument document, CodePosition position,
        CancellationToken cancellation) =>
        Task.FromResult<CodeRenameTarget?>(isDeclaredHere
            ? new CodeRenameTarget(document.WordAt(position))
            : CodeRenameTarget.Refused("A name of the framework cannot be renamed."));

    public Task<CodeRenameEdits?> RenameAsync(CodeDocument document, CodePosition position, string newName,
        CancellationToken cancellation) =>
        Task.FromResult<CodeRenameEdits?>(new CodeRenameEdits(
        [
            new CodeDocumentEdit([new CodeTextEdit(declaration, newName), new CodeTextEdit(use, newName)]),
            new CodeDocumentEdit([new CodeTextEdit(elsewhere, newName)]) { Document = "src/Ledger.cs" },
        ]));
}
```

Les fournisseurs sont interrogés un par un, dans l'ordre où vous les avez donnés, et le premier qui répond est retenu.
Null dit « pas à moi » et laisse le nom au suivant. Une réponse qui arrive après que le caret a quitté le nom, ou que
le texte a changé, est abandonnée, et des modifications qui se chevauchent ou sortent du document n'écrivent rien.

Un éditeur à vous sur un `CodeEditorController` conduit les deux mêmes sessions. Il dit qu'il les dessine
(`editor.Occurrences.Enabled`, `editor.Rename.HasField`), lit `editor.Occurrences.Items`, et appelle
`editor.Rename.Start()`, `Accept()` et `Close()`.

## Ce que l'on peut faire au caret

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class CodeActions" src="src/eQuantic.UI.Code" -->

Une ampoule apparaît à côté de la ligne du caret quand votre service de langage a quelque chose à y proposer. Un appui
dessus, ou `⌘.` (Ctrl+. ailleurs), liste les actions, les corrections d'abord, et celle que vous choisissez est écrite en
une seule étape d'annulation.

- **Le clavier reste dans le code** : ↑ et ↓ parcourent la liste, Entrée exécute l'action et Échap ferme la liste. Toute
  autre touche la ferme aussi, et fait ce qu'elle fait toujours.
- **Une action qui ne peut pas être exécutée est estompée et dit pourquoi**, et les flèches passent par-dessus.
- **`⌘.` sans rien à proposer le dit**, dans une carte au caret.
- **L'ampoule ne couvre jamais le code.** Elle prend l'indentation de la ligne, ou la même place sur une ligne voisine où
  rien n'est écrit, ou la fin de la ligne. Quand aucune de ces places n'est en vue elle n'est pas dessinée, et `⌘.` répond
  toujours.
- **`⌘.` n'est à l'éditeur que lorsque quelqu'un peut répondre** : sans fournisseur, ou dans un éditeur en lecture seule,
  la touche continue vers votre app.

```csharp
new CodeEditor(source, "csharp")
{
    ActionProviders = [_fixes],       // kept in fields, as every provider is
    FormattingProviders = [_format],
    OnEditRequested = documents => Write(documents),
};
```

Un fournisseur répond par des `CodeAction`, qui ont la forme du LSP (`textDocument/codeAction` et
`codeAction/resolve`) :

```csharp
public sealed class Fixes : ICodeActionProvider
{
    public Task<IReadOnlyList<CodeAction>> ActionsAsync(CodeActionRequest request, CancellationToken cancellation)
    {
        var actions = new List<CodeAction>();
        foreach (var problem in request.Problems)   // what is reported under the caret or the selection
            if (problem.Code == "CS0103")
                actions.Add(new CodeAction("Change to '_amounts'")
                {
                    Kind = CodeActionKind.QuickFix,
                    IsPreferred = true,
                    Edits = [new CodeDocumentEdit([new CodeTextEdit(problem.Range, "_amounts")])],
                });
        actions.Add(new CodeAction("Extract method")
        {
            Kind = CodeActionKind.Extract,
            DisabledReason = request.Range.IsEmpty ? "Select the statements first" : null,
            Data = request.Range,                   // yours, handed back to ResolveAsync
        });
        return Task.FromResult<IReadOnlyList<CodeAction>>(actions);
    }

    public async Task<CodeAction> ResolveAsync(CodeAction action, CancellationToken cancellation) =>
        action with { Edits = await ExtractAsync((CodeRange)action.Data!, cancellation) };
}
```

Tous les fournisseurs sont interrogés à la fois, chaque fois que le caret s'arrête, et la liste réunit leurs réponses : les
corrections, puis les actions des autres genres, et dans un genre les préférées d'abord. Laissez donc ce qui coûte cher à
`ResolveAsync`, qui n'est appelé que pour une action choisie sans `Edits` et sans `Run`. `Trigger` dit si la personne l'a
demandé (`Invoked`) ou si le caret s'est seulement arrêté (`Automatic`), et une action qui ne mérite pas l'ampoule peut
donc attendre qu'on la demande.

`Run` est ce que fait votre app une fois les modifications écrites : créer un fichier, ou renvoyer une commande à votre
serveur. Les modifications dans d'autres documents vont à `OnEditRequested`, comme celles d'un renommage, et des
modifications qui se chevauchent ou sortent du document n'écrivent et n'exécutent rien.

Un éditeur à vous sur un `CodeEditorController` conduit la même session. Il dit qu'il la dessine
(`editor.Actions.Enabled`), lit `IsOffering`, `Items`, `IsOpen` et `Selected`, et appelle `Show()`, `Open()`, `Accept()`
et `Close()`.

## Formater le code

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class CodeFormatting" src="src/eQuantic.UI.Code" -->

`⇧⌥F` (Shift+Alt+F) formate le document, et `⌘K ⌘F` (Ctrl+K Ctrl+F) la sélection, ou la ligne du caret quand rien n'est
sélectionné. Chacun est une seule étape d'annulation, et les touches ne sont à l'éditeur que lorsqu'il a un formateur et
que l'on peut y écrire.

Le formateur est le vôtre : un serveur de langage, Roslyn, ou un outil en ligne de commande.

```csharp
public sealed class Format : ICodeFormattingProvider
{
    public async Task<IReadOnlyList<CodeTextEdit>?> FormatAsync(CodeFormattingRequest request,
        CancellationToken cancellation)
    {
        if (request.Range is not null) return null;   // this one formats whole documents only
        var document = request.Document;
        var text = await FormatterAsync(document.Text, request.IndentWidth, cancellation);
        var last = document.LineCount - 1;
        var whole = new CodeRange(new CodePosition(0, 0), new CodePosition(last, document.Line(last).Length));
        return [new CodeTextEdit(whole, text)];
    }
}
```

- **Répondez le texte entier formaté à nouveau, si c'est ce que donne votre formateur.** L'éditeur n'écrit que ce qui
  diffère : chaque caret reste sur son code, les replis restent repliés et la vue ne bouge pas.
- **Une liste vide dit que le texte est déjà formaté**, et ne laisse rien à annuler. Null dit que ce n'est pas à vous de le
  formater, et le fournisseur suivant est interrogé : ils le sont un par un, et le premier qui répond est retenu.
- **Une réponse sur un texte qui a changé depuis est abandonnée.**

Pour formater à l'enregistrement, appelez `editor.Formatting.Format()` sur un contrôleur à vous, et enregistrez quand son
`Changed` dit que `IsFormatting` est terminé.

## Un nom dans la couleur de ce qu'il est

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class CodeSemanticTokens" src="src/eQuantic.UI.Code" -->

La grammaire de l'éditeur colore un nom d'après son écriture : une majuscule est un type, et un nom avant une parenthèse
est une fonction. Un service de langage sait ce qu'est chaque nom. Donnez-lui le vôtre, et un type, une méthode, une
propriété et un paramètre se distinguent d'un coup d'œil, sur le web et sur Photon.

```csharp
new CodeEditor(source, "csharp")
{
    SemanticTokenProviders = [_meanings],   // kept in a field, as every provider is
};
```

Un fournisseur répond où se trouve chaque nom et ce qu'il est, comme le `textDocument/semanticTokens` de LSP :

```csharp
public sealed class Meanings : ICodeSemanticTokenProvider
{
    public async Task<IReadOnlyList<CodeSemanticToken>?> TokensAsync(CodeDocument document,
        CancellationToken cancellation)
    {
        var tokens = new List<CodeSemanticToken>();
        foreach (var name in await NamesAsync(document.Text, cancellation))   // what your language server answers
            tokens.Add(new CodeSemanticToken(
                new CodeRange(new CodePosition(name.Line, name.Start), new CodePosition(name.Line, name.End)),
                KindOf(name.Type)));
        return tokens;
    }

    private static CodeTokenKind KindOf(string type) => type switch
    {
        "class" or "struct" or "interface" or "enum" or "type" or "typeParameter" => CodeTokenKind.Type,
        "method" or "function" or "macro" => CodeTokenKind.Function,
        "property" or "event" => CodeTokenKind.Property,
        "enumMember" => CodeTokenKind.Constant,
        "parameter" => CodeTokenKind.Parameter,
        "decorator" => CodeTokenKind.Attribute,
        "keyword" or "modifier" => CodeTokenKind.Keyword,
        "string" or "regexp" => CodeTokenKind.String,
        "number" => CodeTokenKind.Number,
        "comment" => CodeTokenKind.Comment,
        "operator" => CodeTokenKind.Operator,
        _ => CodeTokenKind.Plain,   // a local variable, a namespace
    };
}
```

- **Ce dont vous ne dites rien garde la couleur de la grammaire** : répondez les noms et laissez le reste.
- **`Plain` est aussi une réponse.** Il dessine un nom dans la couleur du texte là où la grammaire l'a pris pour autre
  chose.
- **Les couleurs restent pendant la frappe.** Elles suivent le texte jusqu'à votre prochaine réponse, et un nom que l'on
  tape garde la sienne.
- **Vous êtes interrogé à l'ouverture d'un document et 300 ms après une modification**, une question à la fois. Une réponse
  sur un texte modifié depuis n'est pas perdue : elle passe par ces modifications et elle est dessinée, puis vous êtes
  interrogé de nouveau.
- **Le premier fournisseur qui répond est retenu.** Null dit que le document n'est pas le vôtre, et le suivant est
  interrogé. Une liste vide dit qu'il n'y a rien à colorer. Un fournisseur qui lève une exception laisse les couleurs
  telles quelles, et `editor.SemanticTokens.Failed` le signale.

Un éditeur à vous sur un `CodeEditorController` a les couleurs dans `Highlighter.TokensFor`, qu'il dessine déjà. Ajoutez vos
fournisseurs à `editor.SemanticTokens.Providers`, appelez `Check()`, et redessinez quand `Changed` est levé.

### La couleur d'un paramètre dans votre thème

`CodeTokenKind.Parameter` est la sorte qu'une grammaire ne trouve jamais. Un thème sans couleurs de code à lui la tire de sa
palette, sans rien à écrire. Un thème qui répond `Code` la donne comme il donne les autres :

```csharp
public ColorToken Code(CodeTokenKind kind) => kind switch
{
    CodeTokenKind.Parameter => _parameter,
    CodeTokenKind.Function => _function,
    // the kinds you already answer
    _ => TextPrimary,
};
```

## Ce que le code ne dit pas

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class CodeInlayHints" src="src/eQuantic.UI.Code" -->

`Add(1, true)` ne dit pas ce que sont le 1 et le true, et `var total = Sum(lines)` ne dit pas ce qu'est un total. Un
service de langage sait les deux. Donnez-lui le vôtre, et l'éditeur les dit dans la ligne, sur le web et sur Photon.

```csharp
new CodeEditor(source, "csharp")
{
    InlayHintProviders = [_hints],   // kept in a field, as every provider is
};
```

Un fournisseur répond quoi dire et où, pour les lignes sur lesquelles il est interrogé, comme le `textDocument/inlayHint`
de LSP :

```csharp
public sealed class Hints : ICodeInlayHintProvider
{
    public async Task<IReadOnlyList<CodeInlayHint>?> HintsAsync(CodeDocument document, CodeRange range,
        CancellationToken cancellation)
    {
        var hints = new List<CodeInlayHint>();
        foreach (var hint in await InlayHintsAsync(document.Text, range, cancellation))   // what your language server answers
            hints.Add(new CodeInlayHint(new CodePosition(hint.Line, hint.Character), hint.Label,
                hint.Kind == 1 ? CodeInlayHintKind.Type : CodeInlayHintKind.Parameter)
            {
                SpaceBefore = hint.PaddingLeft,
                SpaceAfter = hint.PaddingRight,
            });
        return hints;
    }
}
```

- **Une indication n'est pas du texte.** Les flèches passent par-dessus, un clic dessus place le curseur à côté, et ce que
  l'on copie, cherche et entend lu à voix haute est votre document seul.
- **Le curseur se tient près du texte dont parle l'indication.** Après le nom d'un paramètre, donc ce que vous y tapez est
  l'argument, et avant un type dit après un nom. Un type dit avant un nom, comme dans une lambda C#, a le curseur après lui.
- **Vous êtes interrogé sur les lignes visibles et une page de chaque côté** : à l'ouverture d'un document, quand un
  défilement quitte ces lignes et 300 ms après la dernière modification. Une indication hors des lignes demandées n'est pas
  dessinée.
- **Les indications suivent le texte pendant la frappe**, jusqu'à votre prochaine réponse.
- **Tous les fournisseurs sont interrogés, et leurs indications sont réunies**, dans l'ordre des fournisseurs quand deux se
  tiennent au même endroit. Un fournisseur qui lève une exception compte comme n'ayant rien à dire, et
  `editor.InlayHints.Failed` le signale.
- **Une étiquette est une ligne de 43 caractères au plus.** Une plus longue finit par des points de suspension.

`ShowInlayHints = false` les cache et n'interroge personne, pour qu'un réglage ou une touche de votre application les active
et les désactive.

Un éditeur à vous sur un `CodeEditorController` ajoute ses fournisseurs à `editor.InlayHints.Providers` et met
`editor.InlayHints.Enabled = true`. Un `CodeBlock` dessine les indications quand le contrôleur dit où tombent ses lignes :

```csharp
new CodeBlock("") { Document = editor.Document, LineCells = editor.CellsOf };
```

## Ce qui est dans quoi

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class CodeIndentGuides" src="src/eQuantic.UI.Code" -->

Un guide fin descend le long de chaque niveau d'indentation, et celui du bloc où se trouve le curseur est plus marqué.
Chaque paire de parenthèses, de crochets ou d'accolades a une couleur selon sa profondeur, une parmi trois qui se
répètent, et un signe qui ne ferme rien en a une quatrième. L'éditeur lit les deux dans le texte, dans tous les langages
qu'il connaît et dans un que vous enregistrez, sur le web et sur Photon : vous n'écrivez rien pour les avoir. Désactivez
ce dont vous ne voulez pas :

```csharp
new CodeEditor(source, "csharp")
{
    ShowIndentGuides = false,
    ColorBrackets = false,
};
```

- **Une ligne vide a les guides du bloc où elle se trouve**, quels que soient les blancs qu'elle contient.
- **Sur une ligne qui ouvre ou ferme un bloc**, le guide le plus marqué est celui de ce bloc.
- **Un guide se tient à chaque pas de l'`IndentWidth` du langage**, là où va la touche Tab. Une tabulation dans le texte
  compte jusqu'à son arrêt suivant.
- **Un crochet dans du texte n'a ni couleur ni profondeur** : dans une chaîne, un commentaire, une clé JSON entre
  guillemets ou une expression régulière de TypeScript. Un crochet fermant va avec le dernier ouvert de son espèce,
  donc une ligne à moitié tapée se trompe de couleur sans entraîner le reste du fichier.

Un langage dit quelles paires s'imbriquent, et si un bloc finit avec son indentation, comme ceux de Python. Il colore les
paires de `Brackets` quand il n'en dit aucune, et le balisage et le texte brut n'en colorent aucune :

```csharp
public CodeLanguageRules Rules { get; } = new()
{
    ColoredBrackets = [('(', ')'), ('<', '>')],   // les paires qui s'imbriquent
    BlocksEndByIndentation = true,                // aucune ligne ne ferme un bloc
};
```

### Les couleurs des crochets dans votre thème

Un thème sans couleurs à lui pour le code prend les quatre dans sa palette. Un thème qui répond à `Code` les dit comme les
autres :

```csharp
public ColorToken Code(CodeTokenKind kind) => kind switch
{
    CodeTokenKind.BracketFirst => _outer,
    CodeTokenKind.BracketSecond => _inner,
    CodeTokenKind.BracketThird => _innermost,
    CodeTokenKind.BracketUnpaired => _mistake,
    // les sortes auxquelles vous répondez déjà
    _ => TextPrimary,
};
```

### Dans un bloc, et dans un éditeur à vous

Un `CodeBlock` dessine les deux quand on le lui demande :

```csharp
new CodeBlock(source, "csharp") { ShowIndentGuides = true, ColorBrackets = true };
```

Dans un éditeur à vous, `editor.IndentGuides` a les guides du texte présent, et lit chaque ligne une fois jusqu'à ce que
le texte change : `LevelOf(line)` dit combien se tiennent sur une ligne, et `Around(line, first, last)` lequel est celui du
bloc où elle se trouve, sur les lignes que vous dessinez. `new CodeIndentGuides(document, rules)` lit ceux de n'importe
quel document.
`Highlighter.TokensFor(document, line, colorBrackets: true)` répond les couleurs d'une ligne avec celles de ses crochets.

## Où vous êtes dans un long fichier

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class CodePinnedScopes" src="src/eQuantic.UI.Code" -->

Pendant que le code défile, la ligne de la classe et celle de la méthode où commence la vue restent au-dessus de lui, comme
dans le sticky scroll de VS Code. Chacune garde son numéro, sa marque et ses couleurs, et la fin de sa portée la repousse.
Cliquez sur l'une d'elles pour y aller, et `⌃-` (Alt+←) vous ramène.

L'éditeur lit les portées dans ses `SymbolProviders`, ceux qu'interroge [Aller à un symbole](#aller-à-une-ligne-à-un-symbole-et-revenir), donc un éditeur qui en
a n'a besoin de rien de plus. Sans aucun, rien n'est épinglé. Désactivez-le avec :

```csharp
new CodeEditor(source, "csharp")
{
    SymbolProviders = [_outline],
    PinScopes = false,
};
```

- **Cinq lignes au plus, et jamais plus d'un quart de la vue.** Quand il y a plus de portées, celles de l'extérieur restent.
  `editor.Editor.PinnedScopes.Most` change les cinq.
- **Une portée est épinglée par la ligne où se trouve son nom**, son `SelectionRange`, et non par un attribut ou un
  commentaire au-dessus.
- **Une portée repliée n'est pas épinglée**, ni une qui n'a rien entre sa première ligne et sa dernière.
- **Rien de ce que l'éditeur amène dans la vue n'est derrière elles**, que ce soit le caret qui remonte, une occurrence ou
  une carte.
- **Les portées se déplacent avec le texte pendant que vous tapez**, et les fournisseurs sont interrogés de nouveau quand
  vous vous arrêtez.
- **Un éditeur qui grandit avec son code n'épingle rien**, puisque là c'est la page qui défile.

### Des lignes épinglées dans un éditeur à vous

Le contrôleur dit quelles lignes épingler et à quelle hauteur de la vue chacune se tient, et vous les dessinez. `Changed`
prévient quand une réponse les change, et `GoTo(line)` est ce que fait un clic. `ScrollPadding` est l'espace que la surface
garde autour du caret quand elle l'amène dans la vue :

```csharp
controller.PinnedScopes.Enabled = true;

// la plus extérieure d'abord
foreach (var line in controller.PinnedScopes.Lines)
    Pin(line.Line, line.Top);

// ainsi le caret n'est jamais amené derrière elles
var surface = CodeSurface(block, controller,
    scrollPadding: new EdgeInsets(0, controller.PinnedScopes.HeightOver(controller.Caret.Line), 0, 0));
```

## Replier le code

*Depuis **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="class CodeFolding" src="src/eQuantic.UI.Code" -->

Un chevron à côté des numéros marque chaque ligne où une région commence, pointé vers le bas tant qu'elle
est ouverte et vers la droite tant qu'elle est repliée, et un appui dessus replie ou déplie la région. Un
en-tête replié garde sa ligne et montre `⋯` après son texte, qui déplie la région quand on appuie dessus, et
les lignes sous lui ne prennent aucune rangée : le caret passe par-dessus, comme dans VS Code.
`CodeEditorController.Folding` (`CodeFolding`) le tient, conduit par des touches et des méthodes dans un
test sans écran.

| | Apple | Windows et Linux |
|---|---|---|
| Replier la région où est le caret | `⌥⌘[` | `Ctrl+Shift+[` |
| La déplier | `⌥⌘]` | `Ctrl+Shift+]` |
| La replier avec chaque région qu'elle contient | `⌘K ⌘[` | `Ctrl+K Ctrl+[` |
| La déplier avec chaque région qu'elle contient | `⌘K ⌘]` | `Ctrl+K Ctrl+]` |
| La replier ou la déplier | `⌘K ⌘L` | `Ctrl+K Ctrl+L` |
| Replier toutes les régions | `⌘K ⌘0` | `Ctrl+K Ctrl+0` |
| Déplier toutes les régions | `⌘K ⌘J` | `Ctrl+K Ctrl+J` |

Sans région sur laquelle agir, la touche ne réclame rien, et parvient à ce qui la lie par ailleurs.

- **Un repli ne cache jamais ce sur quoi on travaille.** Une modification qui change une ligne cachée déplie
  la région, et un caret posé sur l'une d'elles aussi : un saut, une recherche, une ligne ou un symbole où
  l'on est allé. Un repli qui cache un caret le pose à la fin de l'en-tête, et une réponse ne replie jamais
  une région par-dessus l'un d'eux. Copier ou couper à travers un repli emporte les lignes qu'il cache, qui
  sont celles du document.
- **Les régions suivent le texte.** Entre deux réponses elles sont portées à travers chaque modification, une
  région repliée le restant, et une région dont la ligne d'en-tête disparaît s'en va avec elle. Quand la
  réponse suivante arrive, une région qui commence sur une ligne repliée reste repliée, comme VS Code garde
  ses replis par leur ligne de début.

Les régions viennent de `ICodeFoldProvider`, calqué sur `textDocument/foldingRange` de LSP, interrogé une
fois que le texte s'est reposé (`Folding.Delay`, 200 ms). Sans aucun, `IndentationFoldProvider` répond, donc
tout langage se replie, y compris ceux pour lesquels personne n'a écrit de parser :

```csharp
public sealed class Regions : ICodeFoldProvider
{
    public Task<IReadOnlyList<CodeFold>> FoldsAsync(CodeDocument document, CancellationToken cancellation) =>
        Task.FromResult<IReadOnlyList<CodeFold>>([new CodeFold(4, 12) { Placeholder = "{ … }" }]);
}

new CodeEditor(source, "csharp") { FoldProviders = [_regions] };   // gardé dans un champ, comme tout fournisseur
```

Tous les fournisseurs sont interrogés à la fois, et leurs réponses sont réunies comme VS Code les réunit : une
région par ligne de début, celle qui va le plus loin, une région qui en croise une autre écartée, et une
réponse arrivée après que le texte a encore changé écartée, comme une où un fournisseur a échoué, pour qu'un
serveur de langage qui a tardé une fois n'ouvre rien de ce qui était replié. `Placeholder` est le
`collapsedText` de LSP, dessiné à la place de `⋯`.

`Folding.Enabled = false` coupe le repli dans un éditeur qui dessine lui-même toutes les lignes, comme la
saisie d'une cellule de la feuille : il n'a plus de région, n'interroge rien, et ses touches de repli ne
réclament rien.

Écarté, exprès : replier par genre (chaque commentaire, chaque `#region`) et par niveau (`⌘K ⌘1` à
`⌘7`), et tout replier sauf la région du caret, ajouts ultérieurs de VS Code ; des replis retenus d'un
document à l'autre, qui appartiennent à l'app qui tient les documents ; et des chevrons montrés seulement
tant que le pointeur survole la gouttière, le défaut de VS Code, puisque le vocabulaire n'a pas de survol
qui atteigne les enfants d'une colonne.

## Ce que l'éditeur comprend

| Couche | |
|---|---|
| Document, positions, plages | ✅ |
| Tokeniseurs (C#, TS/JS, Python, JSON, XML, texte) | ✅ |
| Surligneur incrémental | ✅ |
| Annuler et refaire avec fusion | ✅ |
| Contrôleur : frappe, paires, indentation, commentaire, déplacement, recherche, appariement d'accolades | ✅ |
| Contrats d'IDE : complétion, survol, aide à la signature, replis, diagnostics, décorations, gouttière | ✅ |
| Composant `CodeBlock` (pixels en lecture seule, gouttière, marqueurs, décorations) | ✅ |
| `MeasureText` / `MonoAdvance` sur le contexte (les deux cibles) | ✅ |
| Composant `CodeEditor` (caret, sélection, clavier, souris) | ✅ |
| `CodeKeymap`, une mise en correspondance des touches que les deux cibles appellent | ✅ |
| Les touches sont des commandes : `CodeCommand`, les tables des deux conventions, les raccourcis de l'app (`CodeEditor.KeyBindings`) | ✅ depuis 0.2.0-preview.66 |
| La surface web, pilotée par sa propre spec (`code-editor.spec.ts`) | ✅ |
| Recherche (⌘F), appariement d'accolades, décorations par plage | ✅ |
| Virtualisation : une fenêtre sur les lignes, les deux nombres depuis la mise en page | ✅ |
| Les deux traditions de clavier (`KeyboardConvention`), et Échap relâchant Tab | ✅ |
| Le texte depuis la plateforme : méthodes d'entrée, touches mortes, les propres événements du presse-papiers | ✅ |
| Colonnes mises en correspondance avec les cellules : tabulations, caractères larges, éléments de texte entiers (`CodeLineCells`) | ✅ |
| `Height` : Hug, Fill ou fixe, avec tout dessiné fenêtré sur les lignes en vue | ✅ |
| Demandes de focus (`RequestFocus`) et `Autofocus` une fois par montage | ✅ |
| Rendu par le serveur : la surface écrite par le serveur, redessinée là où il n'a pas pu mesurer | ✅ |
| Comparer deux textes : lignes et mots (`CodeDiffer`) | ✅ depuis 0.2.0-preview.59 |
| La vue de diff : côte à côte et en ligne, replis, pas, édition, patchs (`CodeDiff`) | ✅ depuis 0.2.0-preview.59 |
| Complétion : la session, son filtre, ses touches, les mots du langage et du document (`CodeCompletion`) | ✅ depuis 0.2.0-preview.61 |
| La liste de complétion, au mot qu'elle complète (`CodeEditor.Completions`) | ✅ depuis 0.2.0-preview.61 |
| Les problèmes : signalés et demandés, emportés par les éditions, ondes, points et marques dans la gouttière, F8 (`CodeDiagnostics`) | ✅ depuis 0.2.0-preview.65 |
| La carte qui explique le code : un pointeur au repos, ⌘K ⌘I, F8 (`CodeHoverSession`) | ✅ depuis 0.2.0-preview.65 |
| L'aide à la signature : le panneau au-dessus d'un appel, ses surcharges, l'argument où se trouve le caret (`CodeSignatureHelpSession`) | ✅ depuis 0.2.0-preview.66 |
| Les opérations sur les lignes : déplacer, copier, supprimer, joindre, trier, une nouvelle ligne au-dessus et au-dessous | ✅ depuis 0.2.0-preview.66 |
| Aller à une ligne et à un symbole, et la liste des sauts (`CodeGoTo`, `CodeJumpList`) | ✅ depuis 0.2.0-preview.66 |
| Définitions et références : F12, ⌘F12, ⇧F12, ⌘ et un clic, F4 (`CodeDefinitions`) | ✅ depuis 0.2.0-preview.66 |
| Replier le code : les chevrons, le `⋯`, sept touches, un repli qui ne cache jamais ce sur quoi on travaille (`CodeFolding`) | ✅ depuis 0.2.0-preview.66 |
| Chercher par motif, mot entier et casse, et remplacer une ou toutes (`CodeFind`, `CodeSearch`) | ✅ depuis 0.3.0-preview.3 |
| Où se trouve un nom, et comment le renommer : les surlignages, F2 (`CodeOccurrences`, `CodeRename`) | ✅ depuis 0.3.0-preview.3 |
| Ce que l'on peut faire au caret : l'ampoule, ⌘. et sa liste (`CodeActions`) | ✅ depuis 0.3.0-preview.3 |
| Formater le document et la sélection : ⇧⌥F, ⌘K ⌘F (`CodeFormatting`) | ✅ depuis 0.3.0-preview.3 |
| Ce que signifie un nom, dans sa couleur : un type, une méthode, une propriété, un paramètre (`CodeSemanticTokens`) | ✅ depuis 0.3.0-preview.3 |
| Ce que le code ne dit pas, dit dans la ligne : le nom d'un paramètre, un type (`CodeInlayHints`) | ✅ depuis 0.3.0-preview.3 |
| Ce qui est dans quoi : les guides d'indentation et la couleur de chaque paire de crochets (`CodeIndentGuides`) | ✅ depuis 0.3.0-preview.3 |
| Où vous êtes dans un long fichier : la classe et la méthode épinglées sur le code (`CodePinnedScopes`) | ✅ depuis 0.3.0-preview.3 |

Le modèle, la surface et les comportements de finition sont couverts dans
`eQuantic.UI.Native.Engine.Tests` (`CodeModelTests`, `CodeEditorControllerTests`,
`CodeEditorSurfaceTests`, `CodeEditorFinishTests`, `CodeViewModelTests`, `CodeEditorComponentTests`,
`CodeEditorPerfTests`, `CodeDiagnosticsTests`, `CodeHoverTests`, `CodeEditorProblemsTests`, `CodeSignatureHelpTests`, `CodeEditorSignatureTests`, `CodeKeymapBehaviourTests`, `CodeKeymapTableTests`, `CodeEditorKeyBindingsTests`, `CodeLinesTests`, `CodeNavigationTests`, `CodeGoToViewTests`, `CodeFoldingTests`, `CodeFindTests`, `CodeFindBarTests`, `CodeOccurrencesTests`, `CodeRenameTests`, `CodeRenameFieldTests`, `CodeActionsTests`, `CodeActionViewTests`, `CodeFormattingTests`, `CodeSemanticTokensTests`, `CodeSemanticTokensViewTests`, `CodeInlayHintsTests`, `CodeInlayHintsViewTests`, `CodeIndentGuidesTests`, `CodeBracketColoursTests`, `CodeStructureViewTests`, `CodePinnedScopesTests`, `CodePinnedScopesViewTests`), et la table des largeurs des deux côtés dans `CellWidthOracleTests`.
Chaque comportement ci-dessus y est affirmé, et c'est aussi le meilleur endroit pour lire ce que
l'éditeur promet.

## Lié

- [Fonctionnement interne de l'éditeur de code](CodeEditorInternals-fr) : comment l'éditeur dessine,
  mesure et fait correspondre une colonne à une cellule, sur les deux cibles.
- [Système de design](DesignSystem-fr) : l'échelle typographique (la police mono comprise) et la
  palette de tokens avec laquelle l'éditeur colore.
- [Composants à écriture unique](WriteOnceComponents-fr) : comment la couche de composants au-dessus de
  ce modèle atteint les deux cibles.
