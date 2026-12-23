# Formules

> 🌐 Cette page en : [English](Formulas) · [Português](Formulas-pt-BR) · [Español](Formulas-es) · **Français** · [Deutsch](Formulas-de)

*Depuis **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="class FormulaCalculator" src="src/eQuantic.UI.Sheet.Formulas" -->

La [Spreadsheet](ListsAndData-fr#spreadsheet--la-grille-éditable) calcule quand l'app le demande. Le moteur est un paquet à
part, `eQuantic.UI.Sheet.Formulas`, si bien qu'une app qui ne calcule pas n'en paie rien, ni dans son bundle ni dans son
build. Sans lui, `=1+1` est le texte qui a été saisi. Tout est du C# : le même moteur tourne comme .NET sur Photon et,
compilé avec votre app, dans le navigateur.

## Y adhérer

Deux étapes, et rien d'autre : aucune propriété, aucun élément, aucun script.

```xml
<PackageReference Include="eQuantic.UI.Sheet.Formulas" />
```

```csharp
using eQuantic.UI.Sheet;
using eQuantic.UI.Sheet.Formulas;

var ledger = new SheetController(rows: 100_000, cols: 100, calculator: new FormulaCalculator());
```

Saisir `=1+1` en A1 affiche maintenant `2`, dans le navigateur et dans une fenêtre Photon. Le calculateur appartient au
contrôleur, donc une page peut tenir une feuille qui calcule à côté d'une qui ne le doit pas (une grille de codes
produit qui commencent par `=`) : la seconde est construite sans calculateur.

Sur le web le paquet est une *bibliothèque de sources* (voir [Package Architecture](PackageArchitecture-fr#une-bibliothèque-de-sources--un-paquet-de-c-write-once)) : votre build compile
ce que vos pages en atteignent en modules de votre propre bundle, et le `runtime.js` servi est le même avec le paquet et
sans lui.

## Ce que dit une formule

Une entrée qui commence par `=` est lue selon la grammaire d'Excel :

- références `A1`, `$A$1`, `A$1` et `$A1` ; plages `A1:B2` dont chaque extrémité est ancrée séparément ; colonnes entières
  `A:C` et lignes entières `1:3`. Une colonne au-delà de `XFD` ou une ligne au-delà de 1 048 576 n'est pas une référence,
  donc `=XFE1` est `#NAME?` ;
- nombres (`1.5`, `.5`, `1E3`), texte entre guillemets doubles avec `""` pour un guillemet, `TRUE` et `FALSE`, et les sept
  codes d'erreur ;
- appels de fonction, avec un argument omis permis (`=IF(A1,,2)`), et parenthèses ;
- les opérateurs, du plus prioritaire au moins prioritaire : `:`, l'intersection (une espace), `-` et `+` unaires, `%`,
  `^`, `*` et `/`, `+` et `-`, `&`, puis les comparaisons `=`, `<>`, `<`, `>`, `<=` et `>=`. Chacun est associatif à
  gauche, comme dans Excel, donc `=-2^2` vaut 4 et `=2^3^2` vaut 64.

Une formule est lue une fois, quand elle est écrite. Une formule validée a ses références et ses noms en majuscules et
les extrémités de la plage dans l'ordre : `=sum(b2:a1)` est gardée `=SUM(A1:B2)`. Une formule saisie qui ne se lit pas
n'est pas validée : l'entrée reste ouverte, marquée invalide avec les mots de la page pour la raison, jusqu'à ce qu'elle
soit corrigée ou qu'Échap l'annule. Écrite par votre propre code de chargement (`SetCell`), elle contient `#NAME?`. Une
formule est limitée, comme dans Excel, à 8 192 caractères et 64 niveaux d'imbrication.

### Valeurs

La valeur d'une formule est ce qu'Excel calcule pour elle.

- L'arithmétique porte sur des nombres. Un résultat qui n'est pas un nombre fini est `#NUM!`, et une division par zéro
  `#DIV/0!`.
- Un texte que la culture lit comme un nombre ou une date compte comme ce nombre en arithmétique (`="1"+1` vaut 2) ;
  un autre texte est `#VALUE!`. `TRUE` vaut 1 et `FALSE` vaut 0. Une cellule vide vaut 0, ou un texte vide là où l'on
  attend du texte.
- Le texte se compare sans tenir compte de la casse, et entre genres les nombres précèdent le texte, le texte précède
  `FALSE` et `FALSE` précède `TRUE`.
- La première erreur que tient un opérande ou un argument est le résultat. Les erreurs voyagent comme des valeurs, jamais
  comme des exceptions.
- Une date plus ou moins un nombre est une date, et une date moins une date est un nombre. Une fonction ou un nom
  inconnu est `#NAME?`.
- Une valeur s'affiche comme le format Standard d'Excel l'écrit, dans la culture : `=0.1+0.2` affiche `0,3` en pt-BR.

## Le premier niveau

`FormulaCatalog.Standard` contient 42 fonctions :

| catégorie | fonctions |
|---|---|
| Maths | `SUM`, `PRODUCT`, `ABS`, `ROUND`, `ROUNDUP`, `ROUNDDOWN`, `INT`, `TRUNC`, `MOD`, `POWER`, `SQRT`, `SIGN`, `PI` |
| Statistiques | `AVERAGE`, `COUNT`, `COUNTA`, `COUNTBLANK`, `MIN`, `MAX` |
| Logique | `IF`, `AND`, `OR`, `NOT`, `IFERROR`, `IFNA`, `TRUE`, `FALSE` |
| Texte | `LEN`, `LEFT`, `RIGHT`, `MID`, `UPPER`, `LOWER`, `TRIM`, `CONCAT`, `CONCATENATE` |
| Information | `ISBLANK`, `ISNUMBER`, `ISTEXT`, `ISERROR`, `ISNA`, `NA` |

`ROUND`, `ROUNDUP`, `ROUNDDOWN` et `TRUNC` arrondissent le nombre tel qu'Excel l'affiche, ses quinze chiffres
significatifs, donc `=ROUND(2.675,2)` vaut 2,68 et `=ROUND(1.005,2)` vaut 1,01. `MOD` prend le signe du diviseur
(`=MOD(-3,2)` vaut 1). Une fonction dont la réponse est infinie donne `#NUM!`, et un zéro négatif est 0. Les statistiques
avec conditions, les dates et les recherches sont dans [les autres niveaux](#les-autres-niveaux).

## Les autres niveaux

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class SumIfsFunction" src="src/eQuantic.UI.Sheet.Formulas" -->

`FormulaCatalog.Standard` contient 113 fonctions : les 42 du premier niveau et ces 71. Une app n'écrit rien pour les avoir.

| groupe | fonctions |
|---|---|
| Conditions | `SUMIF`, `SUMIFS`, `COUNTIF`, `COUNTIFS`, `AVERAGEIF`, `AVERAGEIFS`, `MAXIFS`, `MINIFS` |
| Statistiques | `MEDIAN`, `MODE.SNGL`, `STDEV.S`, `STDEV.P`, `VAR.S`, `VAR.P`, `LARGE`, `SMALL`, `RANK.EQ` |
| Mathématiques | `SUMPRODUCT`, `CEILING.MATH`, `FLOOR.MATH`, `EXP`, `LN`, `LOG`, `LOG10`, `RAND`, `RANDBETWEEN` |
| Logique | `IFS`, `SWITCH`, `XOR` |
| Texte | `FIND`, `SEARCH`, `SUBSTITUTE`, `REPLACE`, `REPT`, `EXACT`, `VALUE`, `TEXTJOIN`, `PROPER` |
| Dates | `DATE`, `TIME`, `YEAR`, `MONTH`, `DAY`, `HOUR`, `MINUTE`, `SECOND`, `TODAY`, `NOW`, `WEEKDAY`, `WEEKNUM`, `EDATE`, `EOMONTH`, `DATEDIF`, `DAYS`, `NETWORKDAYS`, `WORKDAY`, `DATEVALUE`, `TIMEVALUE` |
| Recherche et référence | `VLOOKUP`, `HLOOKUP`, `XLOOKUP`, `MATCH`, `XMATCH`, `INDEX`, `CHOOSE`, `ROW`, `COLUMN`, `ROWS`, `COLUMNS`, `OFFSET`, `INDIRECT` |

Chacune répond ce que répond Excel. Un classeur qu'Excel pour le web a calculé et enregistré est une référence des tests du
moteur, et les quelques lignes où le moteur diffère y sont notées avec la raison.

**Conditions.** Un critère s'écrit comme dans Excel : une valeur (`"pending"`, `10`), une comparaison (`">=10"`, `"<>"&A1`) ou
un motif, où `?` est un caractère, `*` n'importe quelle suite de caractères et `~` prend tel quel le caractère qui le suit. Les textes se
comparent sans tenir compte de la casse.

**Dates.** Une date est le numéro de série d'Excel, les jours depuis le début de 1900, donc `=DATE(2024,1,31)+1` est le
lendemain et `=DATE(2024,3,1)-DATE(2024,1,31)` vaut 30. Excel compte un 29 février 1900 qui n'a jamais existé, et la feuille
aussi, ce qui garde chaque numéro égal à celui du classeur. Une date antérieure à 1900 est du texte, comme dans Excel.

**Les dés et l'horloge.** `TODAY`, `NOW`, `RAND`, `RANDBETWEEN`, `OFFSET` et `INDIRECT` sont volatiles : chaque étape recalcule
les cellules qui les appellent, et ce qui suit ces cellules. L'heure est lue une fois par étape, donc deux cellules
contenant `=NOW()` s'accordent toujours.

**Recherches et références.** `OFFSET`, `INDEX` et `INDIRECT` répondent une référence, donc une plage peut finir par l'une
d'elles : `=SUM(C1:INDEX(C1:F1,3))` additionne trois cellules. `INDIRECT` lit son texte dans la forme propre d'Excel, dans
toutes les langues. Une cellule qui calcule la référence qu'elle lit attend, dans une étape, les cellules de cette référence,
donc aucune cellule ne garde une valeur calculée à partir d'une autre que la même étape a changée ensuite.

**Plusieurs valeurs à la fois.** Là où une fonction lit plusieurs valeurs, un opérateur ou une fonction d'une valeur sur une
plage est calculé pour chacune de ses cellules, sans touche spéciale pour valider :

| Avec A1:A3 à `a`, `b`, `a` et B1:B3 à 1, 2, 3 | contient |
|---|---|
| `=SUMPRODUCT((A1:A3="a")*B1:B3)` | 4 |
| `=SUM((A1:A3="a")*B1:B3)` | 4 |
| `=SUMPRODUCT(1/COUNTIF(A1:A3,A1:A3))`, combien de valeurs différentes | 2 |

Rien ne déborde : une formule écrit sa propre cellule et aucune autre. Partout ailleurs, une plage vaut pour sa cellule sur la
ligne ou la colonne de la formule elle-même, donc `=LEN(A1:A3)` en D2 est la longueur de A2.

**Limites.** `&` et `CONCATENATE` coupent là un texte plus long que les 32 767 caractères que contient une cellule, et toute autre
fonction répond `#VALUE!`. Une date qu'une formule mène au-delà du 31 décembre 9999, ou avant le premier jour du calendrier, s'affiche `####`, comme dans Excel.
Un argument calculé cellule par cellule sur plus de 4 194 304 cellules est `#NUM!`, les cellules étant comptées jusqu'à la dernière
ligne et la dernière colonne qui contiennent quelque chose, donc une colonne entière coûte ce qu'elle contient. `EXP`, `LN`, `LOG`,
`LOG10` et `^` sont l'arithmétique de la plateforme elle-même, donc le dernier chiffre de l'un d'eux peut différer entre le
serveur et un navigateur.

## La fonction propre d'une app

Une fonction est un nom, ses paramètres et un délégué des arguments vers une valeur. Ajoutez-la au catalogue et donnez le
catalogue au calculateur :

```csharp
var catalog = FormulaCatalog.Standard.With(new FormulaFunction(
    "COMMISSION",
    [new FormulaParameter("amount")],
    args => SheetValue.FromNumber(args.Number(0) * 0.05)));

var ledger = new SheetController(calculator: new FormulaCalculator(catalog));
```

`=COMMISSION(200)` vaut maintenant 10, dans le navigateur comme sur Photon, et `=COMMISSION("x")` est `#VALUE!`. Le
catalogue est immuable : `With` répond un nouveau, `Without(name)` répond un catalogue sans une fonction, et `With` lève
une `ArgumentException` qui nomme une fonction déjà présente. La catégorie d'une fonction est `Custom` sauf si vous en
dites une autre, et `Volatile: true` la recalcule à chaque étape.

Un délégué qui lève une exception donne `#VALUE!` à la cellule, comme le fait dans Excel une fonction définie par l'utilisateur qui échoue. Le reste de l'étape est tout de même calculé, et la modification peut être annulée. Une fonction dont le nom est aussi une cellule de la grille d'Excel, comme `TAX2026` ou le `LOG10` d'Excel, est appelée quand une parenthèse suit directement son nom, comme Excel le lit.

`FormulaArguments` lit chaque argument comme `Number(i)`, `Text(i)`, `Boolean(i)` ou `Value(i)`, et une plage comme
`Numbers(i)` ou `Values(i)`, aplatie. La première erreur que tient un argument est le résultat de la fonction sans que
votre délégué la lise. Votre délégué est du C# write-once, donc il doit rester dans ce que le navigateur sait exécuter
([Supported C# Features](SupportedFeatures-fr)).

### Une fonction sur des plages, ou une qui répond une référence

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="enum FormulaReading" src="src/eQuantic.UI.Sheet.Formulas" -->

Un paramètre dit comment son argument est lu. `FormulaReading.Value`, la valeur par défaut, est une seule valeur : `Number(i)`,
`Text(i)`, `Boolean(i)` et `Value(i)` lisent d'une plage la cellule sur la ligne ou la colonne de la formule elle-même, et
`Numbers(i)` et `Values(i)` la lisent entière. `Values` accepte aussi une expression sur une plage, `=SPREAD(A1:A9*2)`,
calculée cellule par cellule. `Reference` est l'endroit où sont les cellules et jamais ce qu'elles contiennent.

```csharp
var catalog = FormulaCatalog.Standard
    .With(new FormulaFunction("SPREAD",
        [new FormulaParameter("numbers", Reading: FormulaReading.Values)],
        args =>
        {
            var numbers = args.Numbers(0);
            return SheetValue.FromNumber(numbers.Count == 0 ? 0 : numbers.Max() - numbers.Min());
        }))
    .With(new FormulaFunction("LASTOF",
        [new FormulaParameter("cells")],
        args => args.Reference(0) is { } cells
            ? FormulaOperand.FromReference(new SheetRange(new CellRef(cells.BottomRow, cells.RightCol)))
            : SheetValue.FromError(SheetError.Value)));
```

`=SPREAD(B2:B41)` est l'écart entre la plus grande et la plus petite, `=SPREAD(B2:B41*2)` le double, et
`=SUM(LASTOF(C1:E1),10)` lit E1 et le suit. Une fonction répond un `SheetValue`, qui se convertit, ou une référence de
`FormulaOperand.FromReference`. Une fonction qui n'est pas `Volatile` ne peut répondre que des cellules qu'un de ses arguments
lit, et un argument lu comme `Reference` nomme des cellules sans les lire, donc il ne compte pas : rien n'en recalculerait
une autre, donc la cellule contient `#REF!`.

Plusieurs paramètres qui se répètent à la fin se répètent ensemble, à tour de rôle, comme les paires de `SUMIFS`. Un argument
est évalué quand votre delegate le lit pour la première fois, et jamais quand il ne le lit pas, donc une fonction qui choisit,
comme `IF`, ne calcule que ce qu'elle a choisi. Là où une formule lit plusieurs valeurs, un appel dont l'argument
d'une valeur en contient plusieurs est calculé pour chaque place, et chacun de ces arguments y est évalué. `args.Now` est le moment de l'étape et `args.NextRandom()` les dés du
calculateur, pour une fonction que vous déclarez `Volatile: true`.

## Gardée dans la forme d'Excel, affichée dans celle de la culture

Une cellule garde une formule dans la forme propre d'Excel : `.` comme séparateur décimal, `,` entre les arguments,
`TRUE` et `FALSE`, noms de fonction et codes d'erreur en anglais. L'éditeur de cellule et la barre de formule l'affichent
dans la forme de la culture, et une formule saisie dans cette forme est gardée dans celle d'Excel :

| la culture | saisie et affichée | gardée |
|---|---|---|
| `en-US` | `=SUM(1.5,2)` | `=SUM(1.5,2)` |
| `pt-BR` | `=MOD(7,5;2)` | `=MOD(7.5,2)` |
| `de-DE` | `=MAX(WAHR;1,5)` | `=MAX(TRUE,1.5)` |
| `en-PT` | `=SUM(1,5;2)` | `=SUM(1.5,2)` |

Le séparateur décimal et le séparateur entre arguments sont ceux de la culture elle-même (le séparateur de liste de son
`TextInfo`, qui arrive dans le navigateur avec le reste des données de la culture), et les mots pour vrai et faux sont
ceux que la feuille lit déjà. Ainsi une feuille garde les mêmes formules et calcule les mêmes valeurs quelle que soit la
culture qui la lit, et une valeur ne change jamais de sens quand la culture de la page change.

Là où le séparateur de liste d'une culture est son propre séparateur décimal (le `en-PT` de .NET écrit une virgule pour les deux), les arguments sont séparés par un point-virgule, comme Excel le fait là où les deux entreraient en collision : `=SUM(1,5;2)`. Quand les mots de la feuille pour vrai et faux changent (le composant reçoit la langue de l'app à sa construction), toutes les formules sont recalculées, car une formule écrit un booléen en texte, et en lit un depuis du texte, avec ces mots.

### Les noms des fonctions dans la langue de la page

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class FormulaNames" src="src/eQuantic.UI.Sheet.Formulas" -->

Les fonctions portent les noms qu'Excel leur donne en portugais du Brésil, en espagnol, en français et en allemand, dans
l'éditeur de la cellule, dans la barre de formule, dans la liste des noms et dans l'aide des arguments. La cellule garde le nom
anglais.

| la langue de la page | saisie et affichée | gardée |
|---|---|---|
| `pt-BR` | `=SOMA(1,5;2)` | `=SUM(1.5,2)` |
| `es-ES` | `=SUMA(1,5;2)` | `=SUM(1.5,2)` |
| `fr-FR` | `=SOMME(1,5;2)` | `=SUM(1.5,2)` |
| `de-DE` | `=WENN(WAHR;1,5;0)` | `=IF(TRUE,1.5,0)` |
| `en-US`, et toute autre langue | `=SUM(1.5,2)` | `=SUM(1.5,2)` |

- Un nom anglais est lu dans toutes les langues et affiché dans celle de la page, donc une formule copiée d'une page en
  anglais fonctionne : `=SUM(1;2)` saisie en pt-BR est affichée `=SOMA(1;2)`.
- La langue est celle de la page (`CurrentUICulture`), et les séparateurs sont ceux de son format de nombres
  (`CurrentCulture`), comme .NET les tient séparés.
- La fonction propre d'une app garde le nom que vous lui avez donné, dans toutes les langues. Là où ce nom est celui qu'une
  langue donne à une fonction du catalogue, la vôtre le garde : avec un `SOMA` de l'app dans le catalogue, `=SUM(1,2)` est
  affichée `=SUM(1;2)` en pt-BR.
- Ce que votre code écrit (`SetCell`) est la forme propre d'Excel, noms anglais compris, dans toutes les langues :
  `=SOMA(1,2)` écrite ainsi est `#NAME?`.
- Les codes d'erreur restent en anglais, et une page en portugais européen affiche les noms anglais.

## Erreurs et cycles

Une erreur est une valeur, l'une des sept d'Excel (`#NULL!`, `#DIV/0!`, `#VALUE!`, `#REF!`, `#NAME?`, `#NUM!`, `#N/A`), et
elle voyage dans les formules qui la lisent.

Une cellule qui se lit elle-même, directement ou par d'autres, vaut 0, comme Excel l'affiche, et les cellules du cycle ne
sont plus évaluées dans cette étape. Le contrôleur en nomme une (`SheetController.Circular`), la barre d'état écrit les
mots de la page pour une référence circulaire avec son adresse, et la feuille l'annonce une fois à un lecteur d'écran.
Les cellules après le cycle calculent à partir de ce 0. Donner à une cellule du cycle une valeur qui le rompt les
recalcule et efface le signalement.

En se déplaçant sur une cellule qui contient une formule, un lecteur d'écran entend la valeur que la cellule affiche, comme le narrateur d'Excel la lit, et la formule elle-même est dans la barre de formule.

### Seul ce qu'une formule lit forme un cycle

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class FormulaCycleGroup" src="src/eQuantic.UI.Sheet.Formulas" -->

Une formule peut nommer sa propre cellule dans une branche qu'elle ne prend pas, comme dans Excel : `=IF(C1="",0,B1+1)` en B1
vaut 0 tant que C1 est vide, et rien n'est signalé. B1 est une référence circulaire à partir de l'étape où la formule la lit.

## Recalcul

Une étape (une validation, un collage, une recopie, un effacement, Ctrl+Entrée, une annulation, un rétablissement, une
écriture de l'app) recalcule, une fois et après tout ce que chaque cellule lit, seulement les cellules qui suivent ce
qu'elle a changé. Le collage de mille nombres sous `=SUM(A1:A1000)` évalue la somme une fois. Une plage est tenue comme
une aire, donc une référence à `A1:A100000` ne fait pas 100 000 arêtes, et le parcours n'a pas de récursion, donc la
profondeur d'une chaîne n'est pas une limite : une chaîne de 100 000 cellules dont la tête change se recalcule en 35 ms
sous .NET et 274 ms dans le navigateur, et un test échoue sur une exécution dix fois plus lente que celles-là.

Une recherche et une somme conditionnelle lisent leur plage depuis son début, sans index par valeur : une colonne de `n`
d'entre elles sur `n` lignes lit donc `n` × `n` cellules, quand la feuille se charge et quand une cellule de la plage
change. 5 000 `VLOOKUP` (`RECHERCHEV`) et 5 000 `SUMIF` (`SOMME.SI`) sur 5 000 lignes prennent 3,1 s sous .NET et 7,4 s
dans le navigateur. Au-delà, sur bien plus de lignes, calculez-les sur le serveur et écrivez chaque formule avec sa
valeur, comme ci-dessous.

Une formule que votre code de chargement écrit avec la valeur qu'il reçoit (`SetValue`, le résultat en cache d'un
classeur) est suivie par les changements ultérieurs comme une formule qui a été calculée.

### L'horloge et les dés de la feuille

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class SheetRecalculation" src="src/eQuantic.UI.Sheet" -->

`TODAY` et `NOW` lisent l'horloge du document, celle que lit aussi le raccourci qui saisit la date du jour, et `RAND` et
`RANDBETWEEN` les dés du calculateur. Vous pouvez remplacer les deux, dans un test ou dans une feuille qui doit montrer un jour
passé :

```csharp
var ledger = new SheetController(calculator: new FormulaCalculator(random: () => 0.5));
ledger.Document.Now = () => new DateTime(2024, 1, 31, 12, 0, 0);
```

## Des références qui suivent la grille

*Depuis **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="public bool MoveRange" src="src/eQuantic.UI.Sheet" -->

Les références d'une formule suivent ce qui arrive aux cellules qu'elles nomment, comme celles d'Excel. Le moteur réécrit
la formule que la feuille détient déjà et ne l'analyse jamais de nouveau, et chaque formule qui a changé, ou qui lit ce
qui a changé, est recalculée une fois.

**Lignes et colonnes insérées et supprimées.** Une insertion déplace toute référence située après la bande de sa taille,
ancrée ou non, et élargit une plage dans laquelle la bande tombe. Une suppression ramène en arrière ce qui la suit,
réduit une plage qui la traverse et écrit `#REF!` dans le texte d'une référence entièrement dans la bande.

| Avant | Étape | Après |
|---|---|---|
| `=A5`, `=$A$5`, `=SUM(A2:A10)` | deux lignes insérées à la ligne 3 | `=A7`, `=$A$7`, `=SUM(A2:A12)` |
| `=SUM(A2:A10)` | une ligne insérée à la ligne 2 | `=SUM(A3:A11)` |
| `=SUM(A2:A10)` | une ligne insérée à la ligne 11, juste après la plage | `=SUM(A2:A10)` |
| `=A5+1` | ligne 5 supprimée | `=#REF!+1`, valeur `#REF!` |
| `=SUM(A2:A10)` | lignes 4 et 5 supprimées | `=SUM(A2:A8)` |
| `=SUM(B2:B3)` | lignes 2 à 3 supprimées | `=SUM(#REF!)`, valeur `#REF!` |

Une formule dans une ligne qui se déplace l'accompagne : `=A5*2` en C5 devient `=A6*2` en C6 après l'insertion d'une
ligne à la ligne 3. Une annulation rend exactement le texte et la valeur de chaque formule. Elle les restaure à partir de
ce que l'étape a enregistré, jamais à partir du `#REF!` que la suppression a écrit : `=A5+1` redevient `=A5+1`, avec la
valeur 5 quand A5 contient 4.

**Recopies, Ctrl+Entrée et un collage de ce que la feuille a copié.** La poignée de recopie, ⌘D, ⌘R, Ctrl+Entrée sur
une sélection et le collage de cellules que la feuille elle-même a copiées écrivent chaque formule avec ses références
relatives déplacées de la distance depuis sa source. Une ligne ou colonne ancrée est conservée, et une référence déplacée
avant la première ligne ou colonne devient `#REF!`. Une ligne de formules n'est jamais prolongée comme une série : la
poignée les copie.

| Source | Écrite en | Résultat |
|---|---|---|
| B1 `=A1*2` recopiée vers le bas | B2, B3 | `=A2*2`, `=A3*2` |
| C1 `=$A$1*A1+A$1+$A1` recopiée vers la droite | D1 | `=$A$1*B1+B$1+$A1` |
| `=A1` saisie sur B1:B3, puis Ctrl+Entrée | B1, B2, B3 | `=A1`, `=A2`, `=A3` |
| B2 `=A1` copiée | A1 | `=#REF!` |

**Le presse-papiers.** Une copie met dans le presse-papiers ce que les cellules affichent, comme Excel et Sheets : C1 avec
`=A1` et A1 à 7 y met `7`. La feuille se souvient aussi des cellules copiées, si bien qu'un collage dans la feuille écrit
leurs formules déplacées (C5 contient `=A5` après y avoir collé C1), tandis que le texte d'une autre application s'écrit
tel qu'il a été saisi (`=A1` collée en C6 reste `=A1`). Une feuille sans calculateur copie le texte des cellules tel qu'il a été saisi,
puisqu'une entrée qu'aucun calculateur ne revendique s'affiche telle quelle. Couper-coller écrit les formules mémorisées
sans les déplacer, jusqu'à ce qu'un geste le lie à un déplacement.

Une copie se termine comme le mode copie d'Excel : à Échap, à toute modification des cellules de la feuille (redimensionner une ligne ou une colonne n'en est pas une) (une saisie validée ou annulée, un effacement, une recopie, Ctrl+Entrée, le collage d'un autre texte, une insertion, une suppression ou un déplacement), à une annulation ou un rétablissement, et à une nouvelle copie. Tant qu'elle vit, deux collages de celle-ci écrivent ses formules déplacées, et un couper se termine à son premier collage, après lequel un second collage de son texte ne fait rien, puisqu'Excel vide son presse-papiers une fois un couper collé (le presse-papiers de la plateforme garde le texte, une autre application peut donc le coller). Une fois une copie terminée, le collage du même texte est du texte tel que saisi.

**Déplacer une plage.** `SheetController.MoveRange(source, to)` déplace les entrées et les valeurs d'une plage sans les
changer et fait suivre toute référence qui la vise, en une seule étape d'annulation. Elle répond `false` pour une
destination hors de la feuille ou égale à la source.

Un déplacement écrase ce qu'il atteint, comme le couper-coller d'Excel. Une référence à une seule cellule écrasée par le déplacement devient `#REF!`, de même qu'une plage dont toutes les cellules sont écrasées ; une plage écrasée en partie seulement garde son texte et additionne ce que les cellules contiennent maintenant.

Avec D3:D5, G3:G5 et J3:J5 contenant 1, 2 et 3, `E1` à `=SUM(D3:D5)`, `F1` à `=D4`, `H1` à `=SUM(G3:G5)` et `K1` à `=SUM(J3:J5)`, A1 déplacée en D4, A2 en G3 et A5:A7 en J3 :

| Cellule | Avant | Après |
|---|---|---|
| `F1` | `=D4` | `=#REF!` |
| `E1` | `=SUM(D3:D5)` | `=SUM(D3:D5)`, un coin ou le milieu écrasé, garde son texte |
| `H1` | `=SUM(G3:G5)` | `=SUM(G3:G5)`, gardée de même |
| `K1` | `=SUM(J3:J5)` | `=SUM(#REF!)`, toutes les cellules écrasées |

Les références à des lignes et colonnes entières (une colonne sélectionnée par son en-tête, quelle que soit la taille de la feuille) suivent la même règle que les plages : `=SUM(A:A)` suit la colonne A déplacée et devient `=SUM(D:D)` ; une colonne entière entièrement écrasée devient `#REF!`, et une colonne écrasée en partie garde son texte.

```csharp
// A1 holds 5, B1 holds =A1, C1 holds =A1*2
ledger.MoveRange(new SheetRange(new CellRef(0, 0)), new CellRef(3, 3)); // A1 to D4: B1 holds =D4 and 5
ledger.MoveRange(new SheetRange(new CellRef(0, 2)), new CellRef(4, 2)); // C1 to C5: C5 holds =D4*2 and 10
```

Aucun geste ne l'appelle encore : lier le couper-coller et le glissement de la bordure à cette méthode est une issue
ultérieure du plan de la feuille ([#986](https://github.com/eQuantic/equantic-ui/issues/986)).

## Modifier une formule

*Depuis **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="ReferencesOf" src="src/eQuantic.UI.Primitives" -->

Une formule en cours de modification s'écrit avec de l'aide, dans l'éditeur de la cellule comme dans la barre de
formule, dans le navigateur et dans une fenêtre Photon. L'app n'écrit rien pour cela : une feuille créée avec
`new FormulaCalculator()` l'a déjà.

**Références colorées.** Chaque référence de la formule est dessinée dans un ton, et la plage qu'elle nomme est entourée
sur la grille du même ton, comme dans Excel. La même plage garde son ton quelles que soient ses ancrages (`A1` et `$A$1`
en partagent un), et les marques suivent le texte pendant la frappe, avant que la formule soit complète : `=SUM(A1,`
dessine déjà `A1`. La plage désignée (ci-dessous) est entourée en pointillés, les autres d'un trait plein. Les tons
sont `SheetTheme.References`, et un thème qui n'en nomme aucun reçoit des tons dérivés de ses séries de données :
chacun garde sa teinte et est assombri ou éclairci jusqu'à ce que son texte atteigne 4,5:1 face à la cellule, en mode
clair et en mode sombre. L'emplacement de la feuille dans le thème est le seul endroit pour les changer :

```csharp
public SheetTheme? Sheet => new()
{
    References = [Colors(Variant.Primary).Base, Colors(Variant.Destructive).Base,
                  Colors(Variant.Success).Base, Colors(Variant.Info).Base],
};
```

**Mode Pointer.** Là où un opérande peut commencer, c'est-à-dire après `=`, un opérateur, `(` ou le séparateur de liste
de la culture, une flèche écrit la référence de la cellule voisine, Maj l'étend en plage et Ctrl (⌘ sur Mac) la porte
jusqu'au bord des données. Un clic écrit la référence d'une cellule, un glissement celle d'une plage, et l'en-tête d'une
colonne ou d'une ligne écrit la colonne (`F:F`) ou la ligne (`3:3`) entière, au lieu de valider la saisie. Taper quitte
le mode Pointer pour le mode Entrée, et F2 passe au mode Modifier. Là où le curseur n'est pas à un tel endroit, la flèche
et le clic font ce qu'ils ont toujours fait.

**F4.** Elle fait défiler la référence sous le curseur entre `A1`, `$A$1`, `A$1` et `$A1`, puis revient. Une plage
saisie ne change que l'extrémité où se trouve le curseur, une plage désignée change tout entière, et avec du texte
sélectionné chaque référence suit l'état suivant de la première. Les références changées restent sélectionnées, et le
changement est une étape de l'annulation propre à la saisie. Sur Mac, le raccourci est ⌘T dans une app Photon. Dans un
navigateur, ⌘T appartient au navigateur et n'atteint jamais la page, donc la touche y est F4 (fn+F4 sur un clavier de
Mac). La feuille ne réclame ni l'une ni l'autre tant que rien n'est modifié.

**Complétion.** Un nom tapé là où un opérande peut commencer ouvre une liste des noms du catalogue qui commencent par
lui, les fonctions propres enregistrées par l'app comprises, dans l'orthographe de la culture. ↑ et ↓ se déplacent dans
la liste, Tab écrit le nom et `(` et ouvre son aide, Échap ferme seulement la liste, et un clic sur un nom l'écrit comme
Tab. La liste est une listbox qu'un lecteur d'écran entend, nommée par le champ qui a le curseur. Quand la barre de
formule l'a, la liste et l'aide se placent sous la barre, au-dessus de la grille.

**L'aide des arguments.** À l'intérieur d'un appel, une aide montre les paramètres de la fonction, l'optionnel entre
crochets et séparés par le séparateur de liste de la culture, avec celui de l'argument où se trouve le curseur marqué.
Un paramètre répétable se déploie à mesure que les arguments sont tapés : après `=SUM(1,2,3,` elle dit
`SUM(..., [number4], [number5], ...)`.

Ces règles ont été mesurées dans Excel pour le web le 2026-12-12 ; ce qu'il n'a pas pu montrer (les touches de la liste
elle-même, le séparateur dans d'autres cultures, F4 en mode Pointer suivi d'une flèche) suit le comportement documenté
d'Excel et est marqué dans la conception du changement.

## La suite

Un nom que le catalogue ne contient pas est `#NAME?` : les tableaux qui débordent sur les cellules voisines (`FILTER`,
`UNIQUE`) ne sont pas calculés. Plusieurs feuilles, plages nommées, formats de nombre et fichier XLSX sont d'autres tranches du
[plan de la feuille](https://github.com/eQuantic/equantic-ui/blob/main/docs/SPREADSHEET-PLAN.md). Cette page couvre les
formules d'une feuille.

## Voir aussi

[Components : la Spreadsheet](ListsAndData-fr#spreadsheet--la-grille-éditable) · [Package Architecture](PackageArchitecture-fr) ·
[Localization](Localization-fr) · [Upgrading](Upgrading)
