# Formules

> 🌐 Cette page en : [English](Formulas) · [Português](Formulas-pt-BR) · [Español](Formulas-es) · **Français** · [Deutsch](Formulas-de)

*Depuis **0.2.0-preview.81***  <!-- eq:since 0.2.0-preview.81 symbol="class FormulaCalculator" src="src/eQuantic.UI.Sheet.Formulas" -->

La [Spreadsheet](Components-fr#spreadsheet--la-grille-éditable) calcule quand l'app le demande. Le moteur est un paquet à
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
(`=MOD(-3,2)` vaut 1). Une fonction dont la réponse est infinie donne `#NUM!`, et un zéro négatif est 0. Les fonctions
qu'apportent les niveaux suivants (statistiques avec conditions, dates, recherches, les noms dans chaque culture) sont
listées dans [La suite](#la-suite).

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

## Gardée dans la forme d'Excel, affichée dans celle de la culture

Une cellule garde une formule dans la forme propre d'Excel : `.` comme séparateur décimal, `,` entre les arguments,
`TRUE` et `FALSE`, noms de fonction et codes d'erreur en anglais. L'éditeur de cellule et la barre de formule l'affichent
dans la forme de la culture, et une formule saisie dans cette forme est gardée dans celle d'Excel :

| la culture | saisie et affichée | gardée |
|---|---|---|
| `en-US` | `=SUM(1.5,2)` | `=SUM(1.5,2)` |
| `pt-BR` | `=SUM(1,5;2)` | `=SUM(1.5,2)` |
| `de-DE` | `=IF(WAHR;1,5;0)` | `=IF(TRUE,1.5,0)` |
| `en-PT` | `=SUM(1,5;2)` | `=SUM(1.5,2)` |

Le séparateur décimal et le séparateur entre arguments sont ceux de la culture elle-même (le séparateur de liste de son
`TextInfo`, qui arrive dans le navigateur avec le reste des données de la culture), et les mots pour vrai et faux sont
ceux que la feuille lit déjà. Ainsi une feuille garde les mêmes formules et calcule les mêmes valeurs quelle que soit la
culture qui la lit, et une valeur ne change jamais de sens quand la culture de la page change. Les noms de fonction
restent en anglais pour l'instant.

Là où le séparateur de liste d'une culture est son propre séparateur décimal (le `en-PT` de .NET écrit une virgule pour les deux), les arguments sont séparés par un point-virgule, comme Excel le fait là où les deux entreraient en collision : `=SUM(1,5;2)`. Quand les mots de la feuille pour vrai et faux changent (le composant reçoit la langue de l'app à sa construction), toutes les formules sont recalculées, car une formule écrit un booléen en texte, et en lit un depuis du texte, avec ces mots.

## Erreurs et cycles

Une erreur est une valeur, l'une des sept d'Excel (`#NULL!`, `#DIV/0!`, `#VALUE!`, `#REF!`, `#NAME?`, `#NUM!`, `#N/A`), et
elle voyage dans les formules qui la lisent.

Une cellule qui se lit elle-même, directement ou par d'autres, vaut 0, comme Excel l'affiche, et les cellules du cycle ne
sont plus évaluées dans cette étape. Le contrôleur en nomme une (`SheetController.Circular`), la barre d'état écrit les
mots de la page pour une référence circulaire avec son adresse, et la feuille l'annonce une fois à un lecteur d'écran.
Les cellules après le cycle calculent à partir de ce 0. Donner à une cellule du cycle une valeur qui le rompt les
recalcule et efface le signalement.

En se déplaçant sur une cellule qui contient une formule, un lecteur d'écran entend la valeur que la cellule affiche, comme le narrateur d'Excel la lit, et la formule elle-même est dans la barre de formule.

## Recalcul

Une étape (une validation, un collage, une recopie, un effacement, Ctrl+Entrée, une annulation, un rétablissement, une
écriture de l'app) recalcule, une fois et après tout ce que chaque cellule lit, seulement les cellules qui suivent ce
qu'elle a changé. Le collage de mille nombres sous `=SUM(A1:A1000)` évalue la somme une fois. Une plage est tenue comme
une aire, donc une référence à `A1:A100000` ne fait pas 100 000 arêtes, et le parcours n'a pas de récursion, donc la
profondeur d'une chaîne n'est pas une limite : une chaîne de 100 000 cellules dont la tête change se recalcule en 62 ms
sous .NET et 215 ms dans le navigateur, garanti par des tests qui échouent au-delà de 100 ms et 400 ms.

Une formule que votre code de chargement écrit avec la valeur qu'il reçoit (`SetValue`, le résultat en cache d'un
classeur) est suivie par les changements ultérieurs comme une formule qui a été calculée.

## La suite

Cette page décrit la première version du moteur. Le reste de la tranche 7 du
[plan de la feuille](https://github.com/eQuantic/equantic-ui/blob/main/docs/SPREADSHEET-PLAN.md) arrive dans des versions
ultérieures, et cette page grandit avec chacune :

- **Des références qui suivent la grille (7c) :** les insertions et suppressions déplacent et réduisent les références,
  une cellule supprimée devient `#REF!`, une recopie, une copie et Ctrl+Entrée décalent les références relatives et
  gardent les ancrées, et une plage déplacée emporte avec elle les références qui la visent.
- **Modifier une formule (7d) :** chaque référence colorée dans l'éditeur et entourée sur la grille de la même couleur, le
  mode Pointer pour écrire une référence avec une flèche ou un appui, F4 pour faire tourner les ancrages, la complétion
  des noms de fonction et une aide sur l'argument où se trouve le curseur.
- **Plus de fonctions (7e et 7f) :** statistiques, logique et texte avec conditions (`SUMIFS`, `COUNTIF`, `TEXTJOIN`),
  puis dates, recherches et références (`VLOOKUP`, `EDATE`, `OFFSET`). D'ici là, un nom que le catalogue ne contient pas
  est `#NAME?`, et les fonctions `DATE` en font partie.
- **Les noms dans la culture (7g) :** `=SOMA(1,5;2)` en pt-BR, gardée `=SUM(1.5,2)`.

Plusieurs feuilles, plages nommées, formats de nombre et fichier XLSX sont d'autres tranches ; les formules d'une feuille
sont ce que couvre cette page.

## Voir aussi

[Components : la Spreadsheet](Components-fr#spreadsheet--la-grille-éditable) · [Package Architecture](PackageArchitecture-fr) ·
[Localization](Localization-fr) · [Upgrading](Upgrading)
