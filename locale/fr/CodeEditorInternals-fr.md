# Fonctionnement interne de l'éditeur de code

> 🌐 Cette page en : [English](CodeEditorInternals) · [Português](CodeEditorInternals-pt-BR) · [Español](CodeEditorInternals-es) · **Français** · [Deutsch](CodeEditorInternals-de)

Comment `CodeBlock` et `CodeEditor` dessinent : la grille sur laquelle se pose chaque marque, comment
une colonne devient une cellule, l'unique espace de coordonnées que partagent le code et ses marques,
et ce que fait la moitié navigateur de l'éditeur. Se servir de l'éditeur n'en demande rien, et c'est
par [Éditeur de code](CodeEditor-fr) qu'il faut commencer. Cette page est pour le contributeur, et
pour une app dont l'éditeur dessine quelque chose qu'il ne devrait pas.

## Une seule grille, et un caret que vous pouvez voir

Le caret et la bande de sélection sont placés par arithmétique (`contentTop + line × lineHeight`,
`contentLeft + cell × columnWidth`), ce qui ne marche que pendant que CHAQUE partie de l'éditeur
s'accorde sur ces nombres. Quatre règles les gardent d'accord :

- **Une seule mesure.** `CodeEditor` mesure la grille et la remet à `CodeBlock` (`Metrics`), qui ne
  mesure jamais la sienne. Deux mesures divergent dès que les deux moitiés sont bâties avec des
  contextes qui diffèrent, et un caret se pose alors entre deux lignes.
- **L'encre des marques voyage sur le nœud** (`CaretColor` / `SelectionColor`), pas sur le
  réalisateur. Un éditeur sur une dalle inverse écrit avec une encre à lui ; peint depuis le thème de
  la page, un caret est invisible exactement sur la surface dans laquelle les gens tapent. Seuls le
  clignotement et la porte de focus sont de la mécanique de feuille de styles : 500 ms par phase, la
  même que l'hôte natif fait clignoter depuis sa propre horloge.
- **Mesurez avec une police que CSS peut analyser.** `FontWeight` s'abaisse en nom de membre ; un
  canevas auquel on donne `regular 11.5px …` garde `10px sans-serif` et répond avec une avance
  proportionnelle, en silence.
- **Une seule carte d'une colonne vers sa cellule** (`CodeLineCells`). Une colonne de document compte
  des unités UTF-16 et la grille compte des cellules, et les deux se séparent à une tabulation, un
  caractère large ou un emoji. Le caret, la sélection, le clic, les flèches, Backspace et le dessin
  lisent tous la même carte : voir
  [Les colonnes ne sont pas des cellules](#les-colonnes-ne-sont-pas-des-cellules).

## Mesurer fait partie du contexte

`ComponentContext.MeasureText(text, style)` et `MonoAdvance(style)` répondent quelle largeur une chaîne
AURAIT, en dp, avant qu'elle ne soit mise en page. Le natif interroge le service de texte de la
plateforme ; le web interroge le navigateur par un contexte 2D de canevas en utilisant les mêmes piles
de polices que le CSS, donc les deux répondent avec les mêmes nombres avec lesquels chaque cible mettra
le texte en page, et c'est de cela que dépend la mise en correspondance d'un clic avec une colonne.

## La géométrie est de l'arithmétique

La police est monospace, donc une (ligne, cellule) EST
`(contentTop + line × lineHeight, contentLeft + cell × columnWidth)`, et un caret se repeint à chaque
frappe sans rien mesurer ni remettre en page. Les deux réalisateurs utilisent les mêmes nombres, et
`CodeBlock.MetricsFor` est le seul endroit d'où ils viennent ; deux calculs indépendants divergeraient
d'un pixel puis d'un caractère. Le moteur fait l'arithmétique (`editor.Grid` tient les métriques), donc
un réalisateur peint des rectangles qu'on lui remet et ne transforme jamais une colonne en pixels.

Une sélection est une BANDE PAR LIGNE, jamais un rectangle sur la plage : un rectangle unique
couvrirait l'indentation de lignes que la plage n'a jamais touchées. Le composant dessine les bandes
sous le texte, dans les couches propres du code, donc elles se ressemblent sur chaque cible ; un
réalisateur ne peint que les carets, qui doivent clignoter.

## Les colonnes ne sont pas des cellules

*Depuis **0.2.0-preview.58***  <!-- eq:since 0.2.0-preview.58 symbol="class CodeLineCells" src="src/eQuantic.UI.Code" -->

Une COLONNE de document est un décalage dans le texte UTF-16 de la ligne, et une CELLULE est une avance
de la police mono à l'écran. Ce sont le même nombre seulement tant que chaque caractère fait une unité
de long et une cellule de large, et trois choses ne le font pas :

- **Une tabulation** court jusqu'au prochain taquet, un multiple de la largeur d'indentation du
  langage : avec des taquets de 4, `\tx` met `x` dans la cellule 4.
- **Un caractère large** (large ou pleine largeur d'Asie orientale, et un emoji) prend deux cellules.
- **Un élément de texte** (un groupe de graphèmes étendu : 👍🏽, un drapeau, `e` avec un accent
  combinant) n'est jamais coupé : ses marques, jointures, modificateurs et la seconde moitié d'une
  paire de substitution ne prennent aucune cellule à eux, et aucun caret ne s'arrête dedans.

`CodeLineCells` est la seule carte de l'un vers l'autre, et tout la lit : le caret et la sélection sont
placés par elle, le bloc dessine les cellules qu'elle nomme, un clic est son inverse (un point dans la
moitié gauche d'une tabulation atterrit avant elle, dans la moitié droite après), les flèches et
Backspace avancent par élément, et les pas de mot et les doubles clics sélectionnent des éléments
entiers. Sur le web les éléments viennent d'`Intl.Segmenter`, qui découpe le texte comme le
`StringInfo` de .NET. Quels caractères sont larges est une table que le moteur garde, et elle est
comparée, des deux côtés et pour chaque point de code, avec la convention de terminal que suit le Bun
embarqué du SDK (`CellWidthOracleTests`).

La table suit l'Unicode que suit Bun, qui est 17 puisque le SDK embarque Bun 1.4.3 (*Depuis
0.2.0-preview.62*). Les symboles du Yijing et du Tai Xuan Jing, les bâtons de comptage et les emoji
qu'Unicode 16 et 17 ont ajoutés prennent deux cellules, et une incorporation, un remplacement ou un
isolat directionnel n'en prend aucune. Une syllabe hangul écrite en jamo conjoints prend les deux
cellules de sa consonne : la voyelle et la finale font partie de son élément. Une voyelle ou une finale
sans consonne devant garde une cellule, puisqu'une police la dessine seule.

## Un seul espace de coordonnées

*Depuis **0.2.0-preview.21***  <!-- eq:since 0.2.0-preview.21 symbol="bool Standalone" src="src/eQuantic.UI.Components" -->

Les marques sont dessinées contre la SURFACE qui les contient, donc rien ne peut défiler dedans. Le
viewport vit À L'EXTÉRIEUR de `CodeSurface` (l'éditeur le bâtit), et la surface voyage avec le code :

```
Stack (les couches, toujours là)
 ├ Box (la dalle, découpée)
 │  └ ScrollView (vertical, quand l'éditeur est borné ; remplit son viewport)
 │     └ Row                ← présente avec ou sans la gouttière, et étire ce qu'elle tient
 │        ├ la gouttière    ← à côté du défilement latéral, dans le vertical
 │        └ ScrollView (horizontal ; remplit son viewport)
 │           └ CodeSurface  ← bouge avec le code, donc les marques aussi
 │              └ CodeBlock ← Standalone = false : contenu nu, pas de dalle, pas de viewport
 ├ le coin (le titre)
 └ la barre de recherche, pendant qu'elle est ouverte
```

Le code est la PREMIÈRE couche, qu'il y ait quelque chose au-dessus ou non, la barre de recherche
comprise. Une surface qui bouge dans l'arbre est une nouvelle surface pour chaque hôte : son
défilement repart du haut, et sur Photon le clavier pointe vers un chemin que rien n'a plus.

Se tromper là-dessus n'est pas subtil dès qu'on le cherche, et c'est invisible tant qu'on ne le fait
pas : un bloc qui défile À L'INTÉRIEUR de la surface met le code dans un espace et le caret dans un
autre. Faites défiler une longue ligne latéralement et le texte voyage tandis que le caret reste
derrière ; cliquez, et la colonne est lue comme si rien n'avait défilé. Mettre le viewport à
l'extérieur rend chacune de ces sommes vraie par construction : il ne reste rien à garder synchronisé.

Trois conséquences en découlent :

- **Le contenu fait la largeur du VIEWPORT, jamais moins que la plus longue ligne.** Remplir seul est
  la raison pour laquelle le défilement latéral ne défilait jamais : une vue de défilement dont le
  contenu fait exactement sa propre taille n'a rien à déplacer. Dimensionner au code seul est l'erreur
  inverse : un clic dans l'espace vide à droite d'une ligne courte atterrirait sur rien.
- **La largeur revient DE la mise en page** (`ViewportWidth`), comme la hauteur le faisait déjà. Les
  deux cibles sont en désaccord sur ce que remplir veut dire dans une vue de défilement latérale (une
  page résout 100 % contre le défileur, Photon mesure le contenu sans borne sur l'axe de défilement),
  et un nombre rapporté est la seule arithmétique sur laquelle les deux réalisateurs s'accordent.
- **La hauteur appartient à la MISE EN PAGE, jamais à un nombre.** La largeur garde son nombre parce
  que les marques peignent d'un bord à l'autre sur elle. Un nombre pour la hauteur s'est trompé deux
  fois : la hauteur rapportée par le viewport vertical comptait l'espace sous la barre de défilement
  latérale, que le code n'a pas, et elle arrivait une image en retard. Les deux vues de défilement
  remplissent leur viewport (`ScrollView.FillViewport`), et la rangée étire la latérale jusqu'au viewport
  vertical, donc le code est aussi haut que l'espace sous la barre latérale, décidé dans la mise en page
  qui dimensionne le viewport, sur les deux cibles.

## La liste et les notes se placent dans la fenêtre

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="struct SurfaceRoom" src="src/eQuantic.UI.Primitives" -->

Ce qu'un éditeur propose et explique appartient à la surface, dans ses coordonnées, et se dessine par-dessus la page. Trois
parties se partagent le travail :

- **Le realizer dit la place.** `CodeSurface.OnRoomChanged` reçoit un `SurfaceRoom` : la fenêtre moins la distance qu'un
  panneau `Anchored` garde de ses bords, et la partie de la surface en vue à l'intérieur de chaque défilement et de chaque
  boîte qui coupe autour d'elle. Photon le dit à chaque image qui dessine la surface. Le web mesure dès qu'une passe est
  écrite, avant que le navigateur ne peigne, à chaque image tant que quelque chose s'affiche, et après un défilement ou un
  redimensionnement tant que rien ne s'affiche : une liste dont la ligne a quitté la vue revient avec elle.
- **`CodeOffers` place, une fois pour les deux cibles** : le côté de la ligne, les rangées qui tiennent, la largeur et la
  documentation. L'éditeur garde la place et ne se reconstruit pour elle que tant que quelque chose s'affiche. Une surface à
  qui aucune place n'a encore été dite, sur une page écrite par le serveur ou à la première construction, est placée dans la
  vue de l'éditeur lui-même.
- **Le realizer dessine par-dessus.** Sur Photon, la liste et les notes passent par la mise en page avec la surface et sont
  émises dans la passe des couches, sans découpe, sous une couche ouverte ensuite. Dans le navigateur, chacune reste où elle
  est dans le document, donc le champ nomme toujours sa liste et un lecteur d'écran trouve toujours les rangées après le
  champ, et elle monte dans le top layer du navigateur, où elle suit la surface. Le web garde l'échelle à laquelle la surface
  est dessinée. Photon garde toute la transformation.

Leurs arrêts de focus, leurs raccourcis et leurs régions vives gardent la place de la surface dans le document, quoi qu'on
dessine par-dessus. Ce qui n'est pas dessiné, parce que sa ligne est hors de vue ou parce qu'aucun côté n'a la place, le dit à
sa session, qui ne prend alors aucune touche.

## Le caret revient dans la vue

*Depuis **0.2.0-preview.22***  <!-- eq:since 0.2.0-preview.22 symbol="revealCaret" src="src/eQuantic.UI.Runtime" -->

Sortir aux flèches du bord d'une longue ligne, ou descendre au-delà de la dernière visible, ramène le
caret dans la vue en faisant défiler. Deux choses doivent être justes, et chacune est facile à rater
d'une façon qui a l'air implémentée :

- **Quel élément.** Chaque frappe reconstruit l'arbre, donc la surface sur laquelle le gestionnaire a
  tourné est détachée le temps que quoi que ce soit tourne après, et `scrollIntoView` sur un caret
  détaché réussit en silence. La surface porte son chemin (`data-eq-code`), et la révélation se résout
  par lui.
- **Quand.** Le rendu d'une frappe s'exécute à la fin de sa tâche, mais un rendu que celui-ci demande à
  son tour attend l'image suivante ([Runtime](Runtime-fr)), donc la révélation attend l'image d'après,
  la première où le caret est sûrement là où la frappe l'a mis, et AUSSI un délai, la même paire que
  garde l'ordonnanceur de rendu pour un tel rendu, parce qu'un onglet caché ou bridé cesse de livrer des
  images et le rendu arrive quand même.

## Sur une page rendue par le serveur

*Depuis **0.2.0-preview.58***  <!-- eq:since 0.2.0-preview.58 symbol="UNMEASURED_MARK" src="src/eQuantic.UI.Runtime" -->

Le serveur écrit la surface (le code, ses carets et son input), mais il n'a pas de polices : il mesure
chaque chaîne comme large de 0. Un composant dont le propre `Build` a mesuré du texte sur le serveur est
marqué (`data-eq-unmeasured`), et l'hydratation dessine ce sous-arbre de nouveau sur le client au lieu
d'adopter un balisage bâti sur des largeurs que personne n'a mesurées. La gouttière d'un bloc de code
sur une page rendue par le serveur est aussi large que ses numéros grâce à cela.

## La moitié web

`CodeSurface` s'abaisse en un `div` avec les carets comme enfants positionnés absolument et un TEXTAREA
au caret principal. Chaque comportement est celui du moteur, appelé par `ICodeSurfaceModel` : le
contrôleur, le document, les tokeniseurs et l'historique d'annulation sont de la sortie d'eqc du même
C#, et rien dans le chemin du navigateur ne réimplémente un comportement d'éditeur, et c'est la seule
façon pour que les deux cibles ne puissent pas diverger.

- **`keydown`** ne porte que ce que la carte de touches RÉCLAME comme commande. Une touche que le
  `Shortcut` d'une app a réclamée n'atteint le gestionnaire propre d'aucun élément, comme sur Photon.
- **Le texte arrive comme input**, jamais depuis `keydown` : `beforeinput` pour la frappe, les touches
  mortes, AltGr et la dictée ; les événements de composition pour une méthode d'entrée, dont le texte
  est dessiné dans le document pendant qu'il est bâti et se valide une fois ; et les propres événements
  `copy`, `cut` et `paste` du presse-papiers. Une surface qui lisait des caractères sur `keydown`
  perdait chacun de ceux-là.
- **Le pointeur** est mis en correspondance par le moteur : une pression, un glisser qui étend la
  sélection, Maj+clic, les doubles et triples clics (le compte vient de la pression, que Chrome
  rapporte comme 0 sur `pointerdown` et ne compte que sur `mousedown`).
- **Un pointeur au repos**, un mouvement sans bouton enfoncé, parvient au modèle comme un survol, et
  quitter la surface comme une sortie ; une note dessinée sur le code, la carte, prend le pointeur, si
  bien que le code dessous n'entend rien et qu'une pression là est à la note.
- **La surface est trouvée par son chemin** (`data-eq-code`) dès que quelque chose doit arriver après
  le rendu (une révélation, une demande de focus), parce que l'élément sur lequel un gestionnaire a
  tourné est remplacé par lui.

`code-editor.spec.ts` pilote la surface comme un navigateur le fait : un keydown avec des drapeaux de
modificateur, un événement d'input, un pointerdown avec des coordonnées client. C'est la preuve à
écriture unique de l'éditeur : chaque comportement que l'hôte natif affirme est exercé sur le chemin web
aussi.
