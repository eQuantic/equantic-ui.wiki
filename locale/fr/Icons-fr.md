# Écosystème d'icônes

> 🌐 Cette page en : [English](Icons) · [Português](Icons-pt-BR) · [Español](Icons-es) · **Français** · [Deutsch](Icons-de)

eQuantic.UI fournit un écosystème d'icônes complet et extensible. Il prend en charge d'emblée plusieurs jeux d'icônes populaires, tous intégrés par un modèle de composants unifié.

## 🚀 Démarrage rapide

Pour utiliser des icônes dans votre projet, installez le paquet du jeu d'icônes voulu et le paquet des composants de base.

```bash
dotnet add package eQuantic.UI.Components
dotnet add package eQuantic.UI.Lucide
```

### Utilisation

Rien à enregistrer. Un pack est un **catalogue d'`IconGlyph`** : vous nommez le glyphe que vous
voulez et le compilateur intègre celui-là seulement :

```csharp
using eQuantic.UI.Lucide;

Icon(LucideIcons.Search)
Icon(LucideIcons.Check, size: 20)
```

Les tailles sont l'échelle de tailles d'icône (16 / 20 / 24 / 32). Pour une taille hors de cette liste,
`Vector(glyph, size)` dessine les mêmes tracés sans le contrat d'icône, et
`Vector(glyph, size, height: h)` donne à une figure non carrée sa propre proportion (depuis 0.2.0-preview.28 ; le connecteur d'un diagramme en fut le cas). Le même `Icon(...)` prend l'enum
`Icons` curaté du framework lui-même : un membre curaté se convertit en `IconGlyph`, donc
`Icon(Icons.Check)` et `Icon(LucideIcons.Check)` arrivent à une seule fabrique.

Comme vous nommez le glyphe, rien ne se résout à l'exécution et deux packs ne peuvent jamais être en
désaccord sur un nom : il n'y a aucune recherche à perdre.

| Paquet                             | Description                                                     |
| ---------------------------------- | --------------------------------------------------------------- |
| `eQuantic.UI.Lucide`               | Des icônes belles et cohérentes (jeu par défaut).               |
| `eQuantic.UI.Heroicons`            | De belles icônes SVG faites main par les créateurs de Tailwind CSS. |
| `eQuantic.UI.RadixIcons`           | Un jeu net d'icônes 15×15 conçu par l'équipe de Radix UI.       |
| `eQuantic.UI.TablerIcons`          | Plus de 4200 icônes parfaites au pixel pour le design web.      |
| `eQuantic.UI.FontAwesome6.Solid`   | Le jeu d'icônes le plus populaire au monde (variante Solid).    |
| `eQuantic.UI.FontAwesome6.Regular` | Les icônes Font Awesome 6 Regular.                              |
| `eQuantic.UI.FontAwesome6.Brands`  | Les icônes de marques de Font Awesome 6.                        |
| `eQuantic.UI.Phosphor`             | Une famille d'icônes souple pour les interfaces, les diagrammes et plus. |
| `eQuantic.UI.SimpleIcons`          | Plus de 3000 icônes SVG de marques populaires.                  |
| `eQuantic.UI.BootstrapIcons`       | Bibliothèque d'icônes libre, de haute qualité et open source, avec plus de 2000 icônes. |
| `eQuantic.UI.Iconoir`              | Un jeu de haute qualité de plus de 1500 icônes open source.     |
| `eQuantic.UI.MaterialSymbols`      | Les Material Symbols de Google : 16 284 glyphes, le plus gros pack d'ici. |

## Des glyphes de pack, à écriture unique

*Depuis **0.2.0-preview.7***  <!-- eq:since 0.2.0-preview.7 symbol="MaterialSymbols" -->

Un paquet d'icônes est un **catalogue d'`IconGlyph`** : des données de tracé neutres vis-à-vis de la
cible, donc la même entrée sert au réalisateur web comme SVG en ligne et à l'atlas natif comme
géométrie de glyphe. Dessinez-en un avec `Icon` :

```csharp
using eQuantic.UI.MaterialSymbols;

Icon(MaterialSymbolsIcons.PlayArrowRounded)
Icon(MaterialSymbolsIcons.ExpandMore, size: 20)
```

Une seule fabrique pour tout glyphe : `Icon` prend un `IconGlyph`, et un membre curaté d'`Icons` se
convertit en un, donc la surface déclarative garde sa règle sans surcharges avec un seul nom.
Les tailles sont l'échelle de tailles d'icône (16 / 20 / 24 / 32) ; pour tout ce qui en sort,
`Vector(glyph, size)` dessine les mêmes tracés sans le contrat d'icône, et un argument `height:`
libère la boîte du carré.

**Vous payez ce que vous nommez.** eqc n'intègre que les glyphes qu'une page référence vraiment : une
page qui utilise deux glyphes de Material Symbols émet un module de 627 octets, dans un catalogue
dont la source fait ~8 Mo. La taille du pack est un coût de compilation, pas de téléchargement.

### Une note sur Material Symbols

Google livre Material Symbols comme une **police** variable avec les axes `FILL`, `wght`, `GRAD` et
`opsz`, et les trois coupes (outlined, rounded, sharp) sont ce à quoi ces axes se résolvent. Une
liste d'affichage GPU ne peut pas dessiner une police, donc ce paquet porte à la place les tracés
déjà résolus : la coupe vit dans le **nom** de l'icône (`Home`, `HomeRounded`, `HomeSharp`) et il n'y
a pas d'axe `FILL`, donc `X` et `XOutline` sont deux entrées. Les noms sont ceux d'Iconify en
PascalCase, donc `material-symbols:play-arrow-rounded` est `PlayArrowRounded`.

C'est aussi le pack le plus lourd que le framework publie (~13 Mo d'assemblage contre les 8 de
Phosphor), et une app découpée ne porte pas ce poids. Voir plus bas.

## Un pack livre les glyphes que votre app nomme

*Depuis **0.2.0-preview.47***  <!-- eq:since 0.2.0-preview.47 symbol="public static IconGlyph AArrowDown => new(" src="src/eQuantic.UI.Lucide" -->

Une app publiée porte les icônes qu'elle UTILISE, pas le pack qu'elle a référencé. Mesuré sur le plus
gros : l'assemblage du pack passe de **14 558 720 octets à 7680**, et une publication qui le portait,
de 35 256 Ko à 20 952 Ko, soit 41 % de moins, pour une app qui dessine une poignée de glyphes sur
16 284.

Rien à configurer et rien à nommer. Cela vient de la FORME dans laquelle les packs sont
générés : un initialiseur de champ compile en un constructeur statique pour toute la classe, et un
constructeur statique n'est pas supprimable, donc un pack de champs se livre entier, tout entier,
pour dessiner cinq glyphes. Une propriété à corps d'expression est un corps de méthode à part, et le
découpeur d'IL jette ceux que rien n'appelle :

```csharp
// un champ : un constructeur statique, 16 284 glyphes, non supprimable
public static readonly IconGlyph Camera = new("camera", "M14.5 4h-5L7 7", …);

// une propriété : un corps de méthode par glyphe, et le découpeur garde ceux que vous nommez
public static IconGlyph Camera => new("camera", "M14.5 4h-5L7 7", …);
```

**Cela a besoin de `PublishTrimmed`,** qui est ce qui fait tourner le découpeur du tout. Sans lui le
pack se livre entier, donc « choisissez un pack plus petit » est le conseil pour une publication
sans découpe. Avec lui, la taille d'un pack cesse d'être une raison de choisir un jeu
plutôt qu'un autre : prenez les icônes qui vont bien.

## Un dessin depuis un fichier `.svg`

*Depuis **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="class Drawing" src="src/eQuantic.UI.Primitives" -->

Une icône est un tracé dans une teinte. Un LOGO, c'est plusieurs formes, chacune dans la couleur que
son créateur a choisie, c'est `Drawing`, et c'est le nœud que vous pointez vers un fichier.

Mettez le fichier dans le dossier `Assets` de l'app et il devient un membre typé, sur le web comme sur un appareil :

```csharp
// Assets/mark.svg  →  Vectors.Mark
column.Add(new Drawing(Vectors.Mark, width: 240, label: "eQuantic"));
```

La lecture se fait à la **compilation** : rien ne lit un fichier à l'exécution sur l'une ou l'autre
cible, parce qu'un navigateur ne peut pas et qu'une app native porterait son dessin deux fois. Un
membre typé plutôt qu'une chaîne de chemin, pour la même raison que le reste de ce SDK génère des
surfaces : `Vectors.Mark` est une erreur de compilation quand il est faux, et `Drawing("mark.svg")`
est un espace blanc à l'exécution.

Un seul nombre garde la **proportion propre du dessin** (une icône est carrée par défaut parce que
c'est ce qu'une icône est ; un logo écrasé est un logo faux). Donnez les deux pour encadrer ou
étirer délibérément.

**La teinte.** Une forme que le fichier a laissée en `currentColor` est le dessin qui demande à être
teinté, donc passez `tint:` et elle suit, tandis que chaque forme qui a choisi sa propre couleur
l'ignore. Sur le web le mot `currentColor` atteint le balisage et la teinte est posée comme `color`
CSS, donc la cascade peut y répondre ; sur Photon chaque forme est rastérisée et peinte dans sa
propre couleur.

```csharp
new Drawing(Vectors.Mark, 240, tint: theme.TextPrimary)   // la moitié monochrome suit le thème
```

**Le sous-ensemble**, nommé comme celui du Markdown l'est. Compris : `viewBox`, `path`, `rect` (avec
`rx`/`ry`), `circle`, `ellipse`, `line`, `polyline`, `polygon`, `g` imbriqué, `transform`
(translate / scale / rotate / skew / matrix, **cuit dans les données du tracé** plutôt que porté à
côté), `fill`, `stroke`, `stroke-width`, `fill-rule`, les trois opacités, les mêmes propriétés
écrites dans un attribut `style`, et les couleurs en `#rgb` / `#rrggbb` / `#rrggbbaa` / `rgb()` /
`rgba()` / `none` / `currentColor` / les noms de base. Écartés, délibérément : les motifs,
`clipPath`, `mask`, `filter`, `use`, `image` et `text` : chacun a besoin d'un serveur de peinture
pour lequel ce modèle n'a pas de place, ou d'une police. Ces formes arrivent MANQUANTES plutôt que
remplies d'une couleur que personne n'a choisie, et la compilation dit quel fichier elle a sauté.

### À la largeur de sa colonne

*Depuis **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="public Drawing(VectorDrawing artwork, SizeValue width" src="src/eQuantic.UI.Primitives" -->

La largeur est un `SizeValue`, donc `SizeValue.Fill` prend la largeur
que le parent offre et la proportion du dessin décide la hauteur : une carte dans une colonne
adaptative, ce qu'aucun nombre ne dit pour chaque fenêtre. Le web écrit `width: 100%` et
`aspect-ratio` ; Photon résout la largeur comme il résout celle d'un canevas et peint dans la boîte
qu'il a mise en page. Une hauteur que vous donnez gagne toujours. Un fill sur une largeur que le
parent dimensionne depuis son propre contenu n'a rien à remplir et est de largeur zéro, comme l'est
un canevas, et un dessin refuse `SizeValue.Hug`, puisqu'il n'a pas de contenu à épouser.

```csharp
column.Add(new Drawing(Vectors.Mark, SizeValue.Fill, label: "eQuantic"));
```

### Une suite de couleurs

*Depuis **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="VectorGradient" src="src/eQuantic.UI.Primitives" -->

`linearGradient` et `radialGradient` sont compris, avec leurs arrêts, dans l'une ou l'autre unité
(`objectBoundingBox`, celle par défaut, est une FRACTION de la boîte propre de la forme ;
`userSpaceOnUse` mesure sur la grille du viewBox), et `href` est suivi pour une palette que deux
dégradés partagent. Les defs sont lues dans une passe à elles, donc un remplissage peut nommer un
dégradé que le fichier déclare après lui, ce qu'écrit la moitié des exportateurs du monde.

Chaque cible peint la suite comme elle le peut nativement. Sur le web le dessin porte ses propres
`defs` et chaque forme en nomme un avec `url(#…)`, donc le navigateur interpole à la taille où la
boîte finit ; l'id est un hachage du dégradé lui-même, donc une suite utilisée par deux formes est
déclarée une fois et le serveur et le jumeau du client atterrissent sur la même chaîne. Sur Photon le
masque alpha que fait le rastériseur est rempli avec la peinture de dégradé propre au moteur, celle
du dégradé qu'utilise le TEXTE : aucune commande de dessin et aucun point d'entrée de shader à
lui.

Deux barrières : une suite traverse avec **deux arrêts** sur Photon (le premier et le dernier, parce
que la peinture du moteur interpole entre une paire ; le multi-arrêt est sa propre tranche), et
`gradientTransform`, `spreadMethod` et le point focal d'un radial sont écartés. Un serveur de
peinture que le lecteur ne comprend pas ne peint RIEN.

### Des formes qui sont des entrées

*Depuis **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="public bool IsInput => OnPressed" src="src/eQuantic.UI.Primitives" -->

Une forme peut être une entrée autant qu'une peinture : un concelho sur une carte, une place sur un
plan. Donnez à une `VectorShape` un `OnPressed` et elle est pressée là où son path est peint, selon sa
propre règle de remplissage, jamais selon la boîte qui l'entoure, si bien qu'un appui près d'une
frontière va à la région où se trouve le doigt. Tab atteint chaque forme d'entrée dans l'ordre du
dessin, Entrée et Espace la pressent, et le focus du clavier trace son contour dans la couleur de focus
du thème. Elle est annoncée comme un bouton nommé par son `Label`, avec `Selected` comme état, et le
dessin qui la contient est un groupe dans lequel un lecteur d'écran peut entrer, qu'il ait un libellé
ou non.

```csharp
var shapes = concelhos.Select(concelho => new VectorShape(concelho.Path, VectorPaint.Solid(concelho.Fill))
{
    Label = concelho.Name,
    OnPressed = () => Choose(concelho.Id),
    Selected = concelho.Id == chosen,
    Hover = new StyleDiff { Background = theme.SurfaceSubtle },
}).ToList();

column.Add(new Drawing(new VectorDrawing(0, 0, 300, 200, shapes), SizeValue.Fill, label: "Porto district"));
```

`Hover` pose un `StyleDiff` sur la peinture de la forme tant que le pointeur est au-dessus, par les
membres qu'un path possède : `Background` est son remplissage, `Border` (quatre côtés identiques, plein, sans alignement ni superposition) son
trait, et `Opacity` son opacité. Un diff qui fixe autre chose (une élévation, un dégradé, un flou, une
transformation, des ombres) est refusé à la construction de la forme, car un path n'a nulle part où le
dessiner. `Selected` est ce qu'entend un lecteur ; ce que voit l'œil, c'est le remplissage que vous
donnez à la forme choisie.

Sur le web chaque forme d'entrée est un `path` avec le rôle de bouton, un arrêt de Tab et des
événements de pointeur pris à l'intérieur de son remplissage. Sur Photon l'hôte teste l'appui contre le
path et donne à chaque forme une identité propre, pour que l'appui, le focus, l'activation d'un lecteur
et la sémantique nomment la même région. Le sample du dashboard en montre une sur `/map`.

## Comment une icône atteint l'écran

Une icône est une VALEUR, pas un service. `Icons.Heart` se convertit en un `IconGlyph`, un nom, un tracé, et le
fait qu'elle soit au trait ou pleine, et le nœud `Icon` la dessine. Le réalisateur web écrit un
`<svg>` en ligne ; le réalisateur Photon rastérise le tracé une fois et le met en cache. Il n'y a
aucun registre à consulter et rien à enregistrer.

Il n'y a pas d'interface de fournisseur : un fournisseur ne peut répondre que sur la cible pour
laquelle il a été écrit, et une icône doit être la même icône sur trois.

## Une icône à la taille que son design énonce

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="static void Require(float size, string parameter)" src="src/eQuantic.UI.Primitives" -->

Un `Icon` et un `Spinner` se dessinent à toute taille au-dessus de zéro, en dp, et de même les icônes d'une boîte qui
énonce `ContentStyle.IconSize`. Les tailles appartiennent à un design system, donc un thème énonce les siennes : les
quatre de Photon sont `IconSize.Sm`, `Dense`, `Md` et `Lg` (16, 20, 24 et 32), et `MaterialTheme` dessine les icônes d'un
bouton, d'une puce et d'un stepper aux 18dp de Material.

```csharp
Row(gap: Space.S2, children: [
    Icon(Icons.Search, size: 18),
    Icon(Icons.Search, size: IconSize.Lg),
    Spinner(size: 40),
])
```

Une icône qui ne nomme pas de taille prend celle qu'énonce la boîte qui l'entoure, et 24 là où aucune n'en énonce.
Photon rastérise le glyphe sur les pixels de l'appareil qu'il couvre, donc 18 est aussi net que 24. Zéro, un nombre
négatif et un nombre sans fin sont refusés à la construction de l'icône, sur le serveur comme dans le navigateur, avec une
`ArgumentOutOfRangeException`.

## Vos propres icônes

Deux façons, toutes les deux sans fournisseur :

- **Un fichier `.svg`** dans `Assets/` devient un `Vectors.Mark` à la compilation, voir
  [Un dessin depuis un fichier `.svg`](#un-dessin-depuis-un-fichier-svg) plus haut.
- **Un `IconGlyph` que vous construisez**, quand vous avez déjà les données du tracé :

```csharp
public static class MyIcons
{
    // Une propriété et non un champ, délibérément : un pack de champs compile en un
    // constructeur statique et se livre entier, ce dont parle la note sur la découpe plus haut.
    public static IconGlyph Logo => new("logo", "M12 2L2 7l10 5 10-5-10-5z", IconGlyphStyle.Fill);
}

Icon(MyIcons.Logo, size: IconSize.Lg)
```
