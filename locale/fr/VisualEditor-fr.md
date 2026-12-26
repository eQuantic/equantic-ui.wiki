# Éditeur visuel (VS Code)

> 🌐 Cette page en : [English](VisualEditor) · [Português](VisualEditor-pt-BR) · [Español](VisualEditor-es) · **Français** · [Deutsch](VisualEditor-de)

Une extension VS Code de première main qui transforme le SDK en environnement de développement
**visuel** : un écran se rend à côté du fichier qui le produit, depuis le tampon dans lequel vous
tapez, chaque élément rendu sait quelle expression C# l'a construit, et en sélectionner un montre, et
modifie, cette expression.

L'aperçu est le **vrai** réalisateur web exécutant le **vrai** module compilé. Ce n'est pas un
sosie, et c'est là tout le point : un aperçu qui se rend est la preuve que la page se rend. Rien de
nouveau ne dessine de pixels.

> **Statut.** L'aperçu, le mécanisme d'identité, la sélection, l'inspecteur de propriétés et les
> gestes structurels (insérer, déplacer, dupliquer, retirer, et glisser entre conteneurs) sont en
> place et couverts, par des tests unitaires contre une compilation de projet réelle, et par une suite
> d'intégration qui tourne dans un vrai VS Code. Cela s'empaquette en un `.vsix` installable ; ce
> n'est pas encore sur la Marketplace. La piste E de la [Feuille de route](Roadmap) a les jalons.

## L'hôte de conception

*Depuis **0.2.0-preview.30***  <!-- eq:since 0.2.0-preview.30 symbol="class DesignSession" src="src/eQuantic.UI.Design" -->

`eqdesign` est un processus de longue vie qui tient la compilation Roslyn du projet et compile le
**tampon de l'éditeur**, pas le fichier sur le disque. Cette distinction est toute la raison de son
existence : `eqc` lit des fichiers et le service de rechargement à chaud surveille le système de
fichiers, donc aucun des deux ne peut vous montrer le texte que vous regardez en ce moment, seulement
le texte que vous avez enregistré la dernière fois.

Il parle du JSON délimité par des sauts de ligne sur stdio. Aucun port à choisir, rien à autoriser,
rien qui reste à l'écoute si la fenêtre meurt, et cela fonctionne sans changement sur Remote-SSH
parce que l'hôte de l'extension tourne de toute façon sur la machine distante.

Mesuré sur `samples/DefaultUIDashboard` (16 fichiers source, 316 références) :

| Étape | Temps |
|---|---|
| Construire la compilation, une fois à l'activation | 271 ms |
| Compiler une modification (`PaymentsPage` de 662 lignes, à chaud) | p50 293 ms |
| Diagnostics seuls (lier, sans transpiler) | 36 ms |

D'où deux cadences : les erreurs sont revérifiées après une pause de 150 ms dans la frappe, l'aperçu
recompile après 400 ms. Une erreur C# arrête la compilation avant que rien ne soit émis, Roslyn
analyse avec indulgence, donc une accolade manquante donne encore un arbre que le transpileur
parcourrait, produisant un module qui se monte et lève, ce qui arrive à l'écran comme une image
blanche sans rien pour l'expliquer.

L'hôte refuse de démarrer si la liste de références est vide, plutôt que de compiler contre un modèle
incomplet. Cet échec est invisible autrement : sans le modèle sémantique, les arguments nommés sont
émis dans l'ordre syntaxique, et l'écran se rend avec ses valeurs dans les mauvaises cases et aucune
erreur nulle part.

**Un écran est rarement un fichier.** Un shell, une rangée, une aide de données, donc l'extension
envoie chaque tampon C# que l'éditeur tient à cet instant, pas seulement l'actif, et l'hôte les
superpose tous sur la compilation avant de compiler. Sinon l'aperçu vous montrerait la dernière
version enregistrée de tout sauf du fichier dans lequel il se trouve que vous tapez.

### Le moteur est une bibliothèque

*Depuis **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class DesignEngine" src="src/eQuantic.UI.Design" -->

`eqdesign` n'est plus que l'hôte stdio du moteur. Le moteur lui-même est `eQuantic.UI.Design`, une bibliothèque
publiée comme paquet à part entière, pour qu'un éditeur autre que VS Code, ou un serveur, puisse le garder dans son
propre processus :

```csharp
builder.Services.AddDesignEngine(options => options.Roots.Add(workspace)); // les répertoires qu'une requête peut nommer
var engine = app.Services.GetRequiredService<DesignEngine>(); // un par projet
var response = engine.Handle(request);                        // la requête du protocole, et sa réponse
```

Un hôte nomme dans `Roots` les répertoires qu'une requête peut atteindre. Une requête qui nomme un fichier ou un
répertoire hors de ceux-ci (le projet, la liste de références, le fichier en cours d'édition, un buffer ouvert, le
fichier que nomme une origine) est refusée avant que le moteur ne lise quoi que ce soit. Un moteur sans racines n'est
pas construit, sauf si l'hôte définit `AllowAnyPath`, ce que seul l'hôte stdio fait : son appelant est l'utilisateur
de la machine lui-même.

`Roots` borne les chemins que nomme une requête, pas le code qu'elle apporte : qui peut demander une image native envoie le
C# qui la dessine, et ce code s'exécute avec le compte du serveur. Une opération ajoutée par l'hôte ne reçoit pas non plus
de chemin hors des racines, et interroge `session.Allows(path)` pour un chemin venu dans ses propres arguments.

Les assemblies qu'une liste de références nomme sont lus là où ils sont, car ceux d'un paquet se trouvent dans le cache de
NuGet, hors de tout projet : c'est la liste qui doit se trouver dans une racine. Ce qu'une requête peut porter est la limite
que le serveur donne lui-même à un corps.

Chaque méthode du protocole est un `IDesignOperation`, trouvé par son nom. Un hôte ajoute les siennes à côté de celles
du moteur par un enregistrement ordinaire, et le moteur refuse de démarrer quand deux répondent à la même méthode. Un
`IPaletteSource` ajoute des composants à la palette, et un `IPropertyOptions` propose les valeurs d'un type que le
moteur ne connaît pas.

Le moteur exécute le code du projet lui-même. Le `Build()` d'une page s'exécute dans un processus enfant par image,
si bien qu'une page qui ne rend jamais la main ne fait pas tomber le moteur. Cet enfant isole les **plantages**, pas
les attaques : un serveur qui édite des projets auxquels il ne fait pas confiance exécute le moteur dans un
environnement isolé propre à chacun.

Le paquet est destiné aux éditeurs et aux serveurs. Aucun des deux SDK ne l'apporte jamais dans une app.

## Mode conception : un nœud se souvient du C# qui l'a construit

*Depuis **0.2.0-preview.30***  <!-- eq:since 0.2.0-preview.30 symbol="string? Origin" src="src/eQuantic.UI.Primitives" -->

`VisualNode` porte un `Origin`, l'étendue source de l'expression qui l'a construit, ou `null`, ce
qu'est chaque build livré. Une compilation en mode conception le remplit :

```csharp
var compiler = new ComponentCompiler { DesignMode = true };
// Chaque construction de nœud est émise enveloppée, pour que le nœud construit se souvienne d'où il vient :
//   $eq.origin(UI$text(…), "…/PaymentsPage.cs|28:12|28:73")
```

Les deux réalisateurs le portent dans le DOM comme `data-eq-origin`, attaché à leur unique
distribution :

```html
<div data-eq-origin="/src/Screens/PaymentsPage.cs|27:8|34:10">
  <span data-eq-origin="/src/Screens/PaymentsPage.cs|28:12|28:73">Count: 0</span>
</div>
```

Le format est `path|startLine:startColumn|endLine:endColumn`, à base zéro, les coordonnées propres de
l'éditeur.

**Pourquoi pas des source maps.** La réponse évidente ne marche pas. Tout le corps de `Build` est
converti en une seule chaîne plate et émis par un seul appel, donc la position la plus fine qu'une
carte V3 peut nommer est *le début de la méthode* : un module livré a une ligne de 942 caractères. Une
origine est exacte à la place, et comme c'est une simple chaîne sur le nœud abstrait, la piste native
(Photon) hérite du même mécanisme le jour où elle le voudra.

Seules les **constructions** sont estampillées, jamais les références. Estampiller une variable là où
elle est simplement mentionnée écraserait l'origine de la construction avec l'étendue d'un usage, et
sélectionnerait la mauvaise ligne. Un nœud construit dans un `foreach` porte l'étendue de l'unique
expression qui le construit, qui est de toute façon la seule chose modifiable là.

Le mode conception est **désactivé** par défaut et jamais activé dans un build du SDK : l'enveloppe
est du vrai code émis, et la livrer mettrait la préoccupation d'un outil de conception dans le bundle
de chaque utilisateur. Un rendu de production ne contient aucun `data-eq-origin`, et le test
d'empreinte SSR et hydratation l'épingle.

## Ce qu'un nœud *est*, avant ce qu'on peut lui faire

*Depuis **0.2.0-preview.30***  <!-- eq:since 0.2.0-preview.30 symbol="record OriginTier" src="src/eQuantic.UI.Design" -->

Une origine dit d'où un nœud vient. Elle ne dit pas si cet endroit peut être modifié, et traiter les
deux comme une seule question est la façon dont un éditeur visuel corrompt un fichier. Une rangée
construite cinq cents fois dans un `foreach` a un seul site source et aucune existence séparée ; un
nœud retourné par une méthode d'aide est écrit entièrement ailleurs. « Supprime cette rangée » est
faux pour les deux.

Donc chaque nœud sélectionné est classé, en parcourant les ancêtres de Roslyn depuis la position de
l'origine :

| Niveau | Où il est écrit | Ce que la toile offre |
|---|---|---|
| `literal` | Sans condition, dans le `Build` dont on fait l'aperçu | tout, y compris les modifications structurelles |
| `derived` | Dans une boucle, une conditionnelle ou un callback | sélectionner, inspecter, modifier les propriétés |
| `foreign` | Un autre membre, une fonction locale, ou un autre fichier | sélectionner, inspecter, et sauter là où il est écrit |

Une fonction locale compte ici comme son propre membre, parce qu'un nœud construit là est écrit une
fois et atteint par un appel, exactement comme une méthode d'aide.

**Chaque refus s'explique avant que l'affordance ne soit dessinée**, jamais après qu'on a cliqué :

> Construit dans une boucle : chaque répétition vient de cette unique expression, donc il n'y a pas
> une seule rangée à déplacer ou à supprimer.

> Construit par `PaymentRow()`, pas par `Build()`.

La distinction qui compte en pratique : **la compréhension n'est pas clôturée, seule l'écriture
l'est.** L'éditeur ouvre du code qui existe déjà, et le vrai code se répartit entre des méthodes
d'aide et des fichiers. Sélectionner, inspecter et modifier une propriété marchent partout où le nœud
a été écrit, y compris dans un autre fichier, et c'est pourquoi on envoie à l'hôte chaque tampon
ouvert. L'insertion structurelle est ce qui reste à l'intérieur de la forme déclarative.

## L'inspecteur

*Depuis **0.2.0-preview.30***  <!-- eq:since 0.2.0-preview.30 symbol="record NodeProperty" src="src/eQuantic.UI.Design" -->

Sélectionner un élément ouvre un panneau ancré, dans l'habillage propre de l'éditeur, listant ce que
le composant prend : le type de chaque propriété, le commentaire de documentation lu sur le symbole
source, et comment elle est écrite en ce moment, comme argument, dans un initialiseur d'objet, ou pas
du tout.

Les modifications sont réécrites comme de la **source C#**, parce que le fichier est du C#. Un enum
offre ses membres comme une liste plutôt qu'une zone de texte ; tout le reste est une valeur que vous
tapez, et `12`, `"Save"` et `Variant.Secondary` sont tous simplement des expressions.

Trois choses gardent cela honnête :

- **C'est compilé avant d'être offert.** Une modification candidate est analysée et liée, et un refus
  cite le compilateur : *Cela ne compilerait pas : CS0117 …*.
- **Cela passe par `WorkspaceEdit`,** jamais par une écriture de fichier. Le changement atterrit dans
  la pile d'annulation propre du document, donc un seul Ctrl+Z renverse tout le geste et un tampon non
  enregistré reste non enregistré.
- **Cela ne réécrit jamais la forme dans laquelle le fichier est écrit.** Les membres init-only d'un
  composant, le `Loading` de `Button`, le `Width` de `FlexNode`, ne sont joignables que par un
  initialiseur d'objet. Sur un appel de **fabrique** la réponse honnête est « pas d'ici, et voici
  pourquoi » : la surface de fabrique existe précisément pour que personne n'écrive
  `new Button("Save") { … }`, et transformer l'une en l'autre dans le dos de l'auteur n'est pas une
  modification qu'il a demandée. Une construction déjà écrite avec `new` a choisi cette forme, donc
  ses accolades sont simplement ajoutées quand quelque chose doit y aller.

Un ensemble fermé est offert comme **liste**, et le type n'est pas la seule chose qui décide ce qui
est fermé. La moitié des tokens du framework ne sont pas des enums : `Space` est une classe statique
de `const float`, donc un `float gap` se lit comme un nombre. Ce qui est *écrit* là dit autre chose :
`Space.S3` nomme un membre d'une classe statique, et chaque frère du même type appartient à cette
case, donc la rangée s'ouvre comme l'échelle d'où elle vient. Un simple `gap: 7` reste un nombre,
parce que rien là ne nomme une échelle.

**Une valeur n'est pas une chaîne.** Un `BoxStyle` arriverait sinon comme une longue ligne de C# dans
une seule cellule, la chose qu'un auteur veut le plus changer, au seul endroit où il ne peut pas la
changer. Une valeur écrite comme `new T { … }` déclare ses membres comme des propriétés ordinaires, et
le panneau les rend comme une petite feuille sous la rangée qui les porte :

```text
style      BoxStyle    2 of 9 set
  │ Padding      EdgeInsets    EdgeInsets.All(Space.S4)   ×
  │ Background   ColorToken    context.Theme.Surface      ×
  │ [ BorderWidth ▾ ]  float                              + set
```

Les clés à gauche, les valeurs dans l'entrée propre de l'éditeur, et une dernière rangée dont la clé
est un **select** de tout ce qui n'est pas encore posé. Retirer un membre est le `×` d'une rangée :
une feuille à laquelle on ne peut qu'ajouter des rangées fuit. Tout ici est la même machinerie de
propriétés un niveau plus bas, les mêmes listes d'enum, la même garde de compilation, le même refus
quand la valeur est écrite sans initialiseur où la poser.

### Un contenu écrit comme une chaîne

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="ITypeSymbol? EditedAs" src="src/eQuantic.UI.Design" -->

Les contenus d'un composant sont des nœuds, pour qu'une application puisse y mettre n'importe quoi, et la
plupart s'écrivent comme une chaîne : `Button("Add")`, le titre d'un dialogue. Un contenu écrit ainsi est
une propriété comme les autres, au nom du paramètre et modifiée comme du texte, où qu'il soit écrit : un
argument, un initialiseur ou une valeur que l'appel porte. Il en va de même d'une interpolation, d'une
constante ou d'un choix entre deux chaînes.

Ce qui construit un nœud, comme `Button(Text("Add"))`, se parcourt toujours sur la toile et ne se saisit
jamais. Un contenu qui n'est pas écrit non plus : rien n'y dit si vous y mettriez un mot ou un sous-arbre.

### Chaque liste, pas seulement les enfants

Le `columns` d'une `Grid` est une expression de collection dont les éléments ont de vraies étendues,
exactement comme un `children`, et de même les `items` d'un menu et les `actions` d'un dialogue. Tous
reçoivent ce que les enfants ont reçu : le panneau les liste, et insérer ou retirer prend le nom de la
liste.

Ce qui diffère est ce qui va **dedans**. Un `GridTrack` est une donnée : il ne se rend jamais, donc
rien sur la toile ne porte son étendue et il n'y a rien à cliquer. Ces listes sont donc adressées par
position depuis le panneau, et leur palette est les façons propres du type d'élément d'être écrit,
`GridTrack.Flex()`, `GridTrack.Auto`, et `new(…)` typé par la cible, puisque le framework ne donne
exprès aucune fabrique aux records de valeur. Les deux faits sont lus sur la signature plutôt
qu'écrits comme une règle sur les grilles.

## Agencer : insérer, déplacer, retirer

*Depuis **0.2.0-preview.30***  <!-- eq:since 0.2.0-preview.30 symbol="public EditResult InsertChild" src="src/eQuantic.UI.Design" -->

Les gestes structurels sont clôturés à la forme **déclarative**, une expression de collection
`children: [ … ]` :

```csharp
Column(gap: Space.S4, children: [
    Text("Total", TypeRole.Label, context.Theme.TextSecondary),
    Text(total, TypeRole.Title, context.Theme.TextPrimary),
])
```

Cette liste est la seule forme dans laquelle une insertion peut être greffée sans risque : ses
éléments ont de vraies étendues, donc un nouveau va entre deux d'entre eux sans toucher à rien
d'autre. Un conteneur construit avec des instructions
(`var column = new Column(); column.Add(…);`) est un flux de données, pas une liste, et le réagencer
est un autre problème. Le panneau demande d'abord et le dit, plutôt que d'offrir un contrôle qui
refuse.

- **Insérer** vient d'une palette dérivée des surfaces de fabrique elles-mêmes, donc un nouveau
  composant y apparaît sans que personne n'entretienne une liste. Cela inclut **les composants propres
  de l'app** : le générateur leur écrit une surface `AppUI` exactement comme celle du framework, et ils
  sont offerts en premier, sous leur propre titre. Chaque entrée est prouvée comme compilant là où elle
  atterrit : un test insère chacune dans une vraie liste et échoue sur toute qui ne le ferait pas.
- **Déplacer** échange deux éléments et laisse tout ce qui est *entre* eux exactement où c'est : la
  virgule, le saut de ligne, l'indentation. Réécrire la liste depuis les textes de ses éléments serait
  plus simple et jetterait en silence un commentaire que quelqu'un a laissé entre deux enfants. Une
  imperfection reste, et elle est nommée plutôt que cachée : un commentaire écrit *au-dessus* d'un
  enfant reste avec la position, pas avec l'enfant.
- **Retirer** prend l'élément et exactement **un** séparateur. L'élément seul laisse une virgule
  égarée ; les deux laissent un trou.

Ni déplacer ni retirer n'est offert là où cela ne signifie rien : un nœud qui n'est pas élément d'une
liste n'a aucun ordre dans lequel être déplacé, donc les contrôles sont cachés plutôt que désactivés,
il n'y a rien à expliquer sur un agencement qui n'existe pas.

- **Dupliquer** copie le texte d'un nœud et pose la copie juste après, et c'est la copie qui reste
  sélectionnée, parce que c'est la chose que vous venez de faire.

Chaque geste est un seul `WorkspaceEdit`, donc chacun est une seule annulation.

### Un commentaire suit son élément

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class WrittenList" src="src/eQuantic.UI.Design" -->

Un élément se déplace et se retire avec les commentaires qui le décrivent : les lignes juste au-dessus de
lui, un commentaire à côté de lui et celui qui termine sa ligne. Un commentaire au-dessus d'un enfant ne
reste plus avec la position.

```csharp
Column(gap: Space.S4, children: [
    // Ce que le mois a donné.
    Text(total, TypeRole.Title, context.Theme.TextPrimary), // dans la devise du lecteur
    // Sous le montant, une fois.
    Text("Tax included", TypeRole.Label, context.Theme.TextSecondary),
])
```

Retirer le total emporte ses deux commentaires et laisse le sien à l'élément suivant. Le déplacer, par
une touche, en le glissant ou vers un autre conteneur, emmène les deux, indentés là où il atterrit.

Un commentaire qui pourrait décrire autre chose reste où il est : un qu'une ligne vide sépare, un au-dessus
ou à la fin d'une ligne que plusieurs éléments partagent, et un sur la ligne du crochet ouvrant. La copie
est celle de l'élément seul, donc rien n'est dit deux fois. Il en va de même pour une liste nommée, comme
`columns`, et pour un membre retiré d'un initialiseur.

Une liste écrite sur une seule ligne reste sur une seule ligne, sauf si l'élément qu'elle reçoit a un
commentaire qui demande une ligne à lui.

### Un conteneur de la palette accepte des enfants

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="bool TakesACollectionExpression" src="src/eQuantic.UI.Design" -->

Une entrée de la palette dont la fabrique prend une liste de composants écrit cette liste, vide : ce que vous
venez d'ajouter accepte donc un enfant. Insérez-y un élément, ou faites-en glisser un depuis l'écran.

```csharp
Column(gap: Space.S4, children: [
    Row(children: []),          // tel que la palette l'ajoute
])
```

Cela vaut pour tout composant de ce genre, lu dans la signature de la fabrique : `AppBar` arrive avec
`actions: []`, et un composant de l'application avec le nom que portent ses listes. Une liste que le
constructeur exige est écrite aussi : un composant qui en demande une est donc maintenant dans la palette.

Un conteneur que quelqu'un a écrit sans liste garde sa réponse, qu'il a été appelé sans elle : y ajouter la
liste changerait la façon dont le fichier est écrit.

### Depuis la liste

L'écran entier est aussi un arbre, dans l'Explorateur à côté du Plan. Chaque rangée dit où elle est
écrite, `PaymentsPage.cs:28`, qui est la seule chose qu'une liste peut dire et qu'une image ne peut
pas, et elle atteint ce que la toile ne peut pas : un conteneur rempli bord à bord par ses propres
enfants n'a aucun pixel à lui.

Choisir une rangée la sélectionne sur la toile, par le même chemin qu'emprunte un clic, donc le plan,
le panneau et le curseur de l'éditeur suivent tous. Sélectionner sur la toile marque la rangée.

### Depuis le clavier

Chaque geste ci-dessus est aussi une touche, et c'est le même geste plutôt qu'une seconde
implémentation de celui-ci :

| | |
|---|---|
| Flèches | parcourir l'arbre : en haut vers le parent, en bas vers le premier enfant, à gauche et à droite le long des frères |
| Alt+Flèches | déplacer le nœud au lieu de la sélection |
| Delete | le retirer |
| Cmd/Ctrl+D | le dupliquer |
| Esc | lâcher : d'abord la sélection, ensuite le mode inspection |

Elles respectent les mêmes gardes que le pointeur : rien de structurel pendant que l'arbre se pose, et
rien du tout pendant que le pointeur est sur le panneau, où ces touches sont quelqu'un qui tape.

### Depuis la toile

Les mêmes trois gestes sont sur le pointeur, là où l'arbre est lisible :

- **Glissez un enfant** pour le réordonner. Un caret marque l'espace où il atterrirait, et le badge dit
  où il va, *Text → 3 of 5*. Aussi loin qu'il voyage, c'est une modification et une annulation.
- **Survolez un enfant** et un `+` apparaît à chacune de ses extrémités, avant celui-ci, après
  celui-ci, le long de l'axe propre du conteneur. Quel axe est lu sur le résultat rendu plutôt que sur
  le CSS : une `Row` est flex, une `Grid` est grid et un `Stack` est absolu, et à l'écran les trois
  répondent « ceux-ci sont-ils côte à côte ? » de la même façon. (Avec moins de deux enfants il n'y a
  pas de résultat à lire, et c'est le seul endroit où la toile interroge la mise en page elle-même.)
- **Survolez l'espace propre d'un conteneur**, y compris un vide, et l'espace le plus proche du
  pointeur est marqué d'une ligne pointillée et d'un seul `+`. Cette marque est la réponse à *où
  quelque chose pourrait aller*, qui est une question qu'une toile ne devrait jamais faire deviner à
  personne. Le pointillé est délibéré : le caret marque un engagement, le pointillé marque une
  possibilité.

**Un empilement n'est pas une rangée.** Les enfants d'un `Stack` se superposent, et l'ordre de peinture
est l'ordre des enfants, donc sa liste est signifiante et sa géométrie ne l'est pas. La toile ne peut
pas le savoir (deux enfants qui se superposent ressemblent exactement à deux que personne n'a mis en
page), donc l'hôte dit quelles listes sont en couches. Là, la marque de dépôt devient une *couverture*
par-dessus l'enfant devant lequel le nœud viendrait se poser, le badge lit *in front of Card* plutôt
que *3 of 5*, et les flèches du panneau gardent leur geste tout en laissant tomber le mauvais nom pour
lui : **Envoyer derrière** et **Amener devant**.

Un glisser n'est pas confiné à la liste où il a commencé : la cible de dépôt est recalculée depuis le
pointeur à chaque mouvement, donc le caret suit dans n'importe quel conteneur qu'il survole. Quitter sa
propre liste est un retrait **et** une insertion, que l'hôte écrit comme un seul remplacement couvrant
les deux, une modification, un Ctrl+Z. Le texte déplacé est réindenté à sa nouvelle profondeur et
porté sinon verbatim, ce qui fait du **compilateur la clôture** : un nœud écrit contre une variable
locale de la méthode d'où il venait ne compile pas dans son nouveau foyer, et le refus cite `CS0103`
plutôt que d'inventer une règle sur ce qui est portable.

Les refus sont dessinés *avant* le geste plutôt qu'après. L'écran et la liste C# doivent s'aligner
enfant pour enfant : un enfant qui se rend comme plusieurs éléments, ou comme aucun, casse cette
correspondance, et un index calculé depuis les pixels nommerait alors un autre élément dans le fichier,
donc l'affordance est retirée plutôt que devinée. Un nœud ne peut pas être déposé dans son propre
sous-arbre, dans un conteneur qui ne prend pas de liste, ni dans une liste d'un autre fichier, cela
modifierait deux documents à la fois.

Un déplacement invalide l'étendue que le panneau tenait, donc l'hôte répond avec l'endroit où le nœud a
**atterri** et la sélection l'y suit. Sans cela, interroger les anciennes coordonnées décrit le frère
avec lequel il venait d'être échangé.

## Un projet natif a aussi son aperçu

L'aperçu ne se soucie pas du SDK par lequel le projet est livré. Un projet **natif (Photon)**, qui n'a
pas de `wwwroot` et ne lance jamais eqc, a son aperçu tout pareil : le SDK natif écrit la liste de
références pour l'outillage, l'extension porte le runtime navigateur que le projet n'a légitimement
pas, et le même arbre abstrait de composants se rend par le réalisateur web. La barre d'outils le dit
exactement, *native project · web realizer*, et ouvre dans le shell de téléphone, parce que c'est la
forme dans laquelle l'app est livrée. Un défaut, pas une cage : dès qu'une main touche le sélecteur de
format, le projet cesse d'avoir un avis.

## L'état survit à la recompilation

Un compteur cliqué jusqu'à 7 reste à 7 à travers la frappe suivante. Avant chaque remontage les champs
propres de la page sont capturés, distingués de ceux du framework en sondant la *classe de base
propre* de la page, pas une liste écrite à la main, et rendus par la même porte `__INITIAL_STATE__`
que le passage de relais du SSR utilise. Gardé par nom de classe, donc une page renommée repart de
zéro au lieu d'hériter des champs d'un inconnu.

## Une image Photon, depuis le moteur lui-même

Le bouton cube de la barre d'outils rend le tampon courant par le **moteur natif** et montre l'image,
de vrais glyphes, un vrai thème, au format que le sélecteur a choisi. Ce sont les pixels contre
lesquels les backends GPU sont épinglés : l'image vient du rastériseur de Référence, la source
normative de pixels du moteur, et un test de parité permanent prouve que Metal dessine la même liste
d'affichage vers les mêmes pixels.

Cela tourne dans un **processus enfant jetable**, parce que le `Build()` d'une page est le code de
l'auteur : un qui ne retourne jamais est tué après dix secondes et revient sous forme de phrase, avec
l'aperçu toujours vivant derrière. Les services que le constructeur d'une page demande sont satisfaits
comme le conteneur de DI le ferait, moins le conteneur, une implémentation de l'assemblage propre de
l'app quand il y en a une, un bouchon bénin sinon, et une page qui lève quand même rend la surface de
diagnostic propre du framework, en nommant le composant et l'exception.

Une image fixe, délibérément, mais une **cliquable**. Avant que l'image ne soit émise, chaque
expression qui construit un nœud est réécrite pour estampiller l'étendue C# qui l'a construit (une
passe de C# vers C# sur la compilation de conception, jamais sur quoi que ce soit qu'un utilisateur
livre), et le renderer rend une carte de contacts à côté du PNG : l'origine de chaque nœud et ses
limites mises en page, dans l'ordre de peinture. Un clic sur l'image trouve le composant le plus haut
sous le curseur, la *dernière* entrée contenant le point, le marque sur l'image, ouvre l'inspecteur et
révèle la ligne exacte. C'est la même chaîne d'origine avec laquelle la toile web sélectionne, donc
l'image et la page vivante répondent identiquement à un clic ; les méthodes d'aide sont estampillées à
leur site d'appel, et l'étendue propre d'une construction l'emporte toujours sur l'appel qui l'a
simplement retournée.

Les interactions au-delà de la sélection restent sur l'aperçu vivant, et une recompilation écarte une
image de la page qu'elle a remplacée.

## Le lancer aujourd'hui

Empaquetez-le une fois et installez le `.vsix` :

```bash
cd extensions/vscode && npm install && npm run package
```

Cela compile l'extension, publie l'hôte de conception **dedans** et écrit `equantic-ui.vsix`
(10,7 Mo), l'hôte voyage avec l'extension, donc une installation n'a besoin d'aucun checkout. C'est
dépendant du framework : une publication autonome ferait ~70 Mo par plateforme et trois d'entre elles,
et la seule dépendance que cela suppose est le runtime .NET contre lequel vous compilez déjà.

En travaillant SUR l'extension à la place, `npm run compile` suffit : en développement la compilation
propre du dépôt de l'hôte l'emporte sur une empaquetée, donc un `.vsix` compilé hier ne peut pas
répondre en silence pour la source d'aujourd'hui.

Puis ouvrez une page ou un composant C# et lancez **eQuantic UI: Open Preview**. Le projet doit avoir
été compilé une fois, l'aperçu se tient sur la sortie d'une compilation ordinaire (la liste de
références que le SDK écrit, et `wwwroot/_equantic/runtime.js`), donc « compilez le projet une fois »
est l'instruction honnête quand une pièce manque.

Les contrôles propres de l'aperçu vivent dans la barre de titre de l'éditeur, apportés comme des
commandes ordinaires, donc ils héritent du thème et du jeu d'icônes comme toute autre action de
l'éditeur : le pointeur démarre et arrête l'inspection, et un redémarrage est là pour quand l'hôte
doit être ramené.

## Ce qu'il ne fait pas encore

- **Aucun glisser entre fichiers.** Un nœud peut être glissé dans n'importe quelle liste du fichier en
  cours d'édition, mais un conteneur écrit dans un autre est refusé : cette modification toucherait
  deux documents à la fois.
- **`Grid` et `Stack` ont besoin de leur propre geste.** Les colonnes d'une Grid sont des pistes dont
  l'ajout refait couler chaque enfant, et l'ordre de liste d'un Stack est l'ordre de peinture, aucun
  des deux n'est le geste « insérer un frère » que les autres conteneurs partagent.
- **Aucun aperçu natif.** L'identité est déjà résolue sur Photon (`LayoutNode` porte le nœud, les
  limites absolues et un chemin stable) ; il ne manque que de faire entrer les images dans un webview.
- **Aucun appel de `[ServerAction]`.** Les ids d'action viennent d'un balayage d'assemblage au
  démarrage, donc une classe d'aperçu ad-hoc n'est jamais dans le registre.
- **Le thème de base.** Une app sélectionne son thème au démarrage, et relire cela veut dire exécuter
  la racine de composition de l'app. Les formes et la mise en page sont exactes ; une palette d'une
  autre marque n'est pas encore reflétée.

## Voir aussi

- [Débogage et outils de développement](Debug) : le logger et la surcouche d'erreurs que l'aperçu
  réutilise.
- [Compilateur](Compiler) : comment le C# devient le module que l'aperçu exécute.
- [Feuille de route](Roadmap) : la piste E et ce qui est avant elle.
