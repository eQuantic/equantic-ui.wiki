# Mise en page, liens et overlays

> 🌐 Cette page en : [English](LayoutLinksAndOverlays) · [Português](LayoutLinksAndOverlays-pt-BR) · [Español](LayoutLinksAndOverlays-es) · **Français** · [Deutsch](LayoutLinksAndOverlays-de)

Placer un badge sur un coin, une grille qui répète une piste autant de fois qu'elle tient, savoir
quand quelque chose est à l'écran, où un lien emmène le lecteur, des overlays et des états montrés
sans que rien ne les ouvre, et une page intégrée dans une page. Le catalogue des composants est dans
[Composants](Components-fr).

## Une pastille dans le coin, et le contrat qu'est `Positioned`

`Positioned` est un contrat avec le PARENT : comme un poids de flex, il ne signifie rien ailleurs. Il
doit être enfant d'un `Stack`, directement ou comme ce que renvoie le `Build` d'un composant.

Les deux réalisateurs résolvent à travers le composant, donc ceci marche :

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

### Une colonne flexible qui garde une largeur minimale

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="Flex(float weight = 1, float min = 0)" src="src/eQuantic.UI.Primitives" -->

`GridTrack.Flex(weight, min)` partage ce que les autres colonnes laissent et n'est jamais plus étroite que `min`. Une colonne
dont la part est moindre prend son minimum, et les autres colonnes flexibles se partagent ce qui reste alors, sur le web et
sur Photon de la même façon :

```csharp
Grid([GridTrack.Fixed(240), GridTrack.Flex(1, min: 320)], gap: 16, width: SizeValue.Fill, children: [menu, page])
```

Sans minimum, une colonne flexible rétrécit jusqu'à rien. Là où les minimums ne tiennent pas, les colonnes dépassent le bord
de la grille : mettez donc une telle grille dans un `ScrollView`. Une `DataTable` le fait pour vous.

### Une grille de nombreux carreaux, ou d'une largeur maximale de carreau

*Depuis **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class SliverGrid" src="src/eQuantic.UI.Components" -->

`AutoFill` reste le minimum que prend un `Grid`, et un `Grid` construit chaque carreau qu'il garde. Pour une grille de nombreux carreaux, ou dont les carreaux ne doivent pas dépasser un maximum, comme l'a le `SliverGridDelegateWithMaxCrossAxisExtent` de Flutter, prenez le sliver : un `SliverGrid` dans un `CustomScrollView` compte ses colonnes à partir d'une largeur maximale et ne construit que les lignes en vue ([Listes et données](ListsAndData-fr#slivergrid--une-grille-qui-ne-construit-que-les-lignes-en-vue)).

## Savoir quand quelque chose est à l'écran

*Depuis **0.2.0-preview.20***  <!-- eq:since 0.2.0-preview.20 symbol="class InView" src="src/eQuantic.UI.Primitives" -->

```csharp
InView(Heading(section.Title), visible => SetState(() => _active = visible ? section.Id : _active))
```

La question qu'une table des matières pose réellement est *quel titre le lecteur regarde-t-il*, et, sans
ceci, la seule façon d'y répondre est la position de défilement de la page, qui vit sur un
`ScrollView`, donc l'article devrait être enveloppé dans un. Cela change le modèle de défilement de toute la page :
l'en-tête collant cesse de coller à la fenêtre, la restauration de défilement propre au navigateur
cesse de marcher, et la barre d'adresse cesse de se cacher sur un téléphone.

Un décalage brut n'aiderait pas beaucoup non plus. C'est un nombre dans les coordonnées de la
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

Sur le web, tout cela ne rapporte quelque chose que grâce à deux choses :

- **Le marqueur va sur l'ENFANT**, jamais sur l'enveloppe transparente au layout. `display: contents`
  ne génère aucune boîte, donc un observer pointé sur l'enveloppe surveille un rectangle de 0×0 à
  l'origine. Il rapporte fidèlement, à propos d'un endroit où le titre n'est jamais.
- **Les observers s'attachent après que la passe a été ÉCRITE.** Une passe produit un arbre ; le
  gestionnaire de rendu l'écrit une fois la passe revenue. À l'intérieur de la passe, les éléments
  n'existent pas encore : des observers attachés là n'en trouveraient aucun, et une page fraîchement
  hydratée porterait chaque nœud marqué sans observer jusqu'à un re-rendu ultérieur, ce qui, sur une
  page où rien d'autre ne change jamais, est jamais.

## Savoir à quelle taille quelque chose a été disposé

*Depuis **0.3.0-preview.4***  <!-- eq:since 0.3.0-preview.4 symbol="class Measured" src="src/eQuantic.UI.Primitives" -->

Un composant est construit avant tout layout, donc la hauteur d'un paragraphe réparti sur plusieurs lignes ou d'un formulaire est un nombre qu'il devrait inventer. `Measured(child, onChanged)` le lui dit : la `Size` à laquelle l'enfant a été disposé, dès qu'elle est connue et de nouveau à chaque changement de sa largeur ou de sa hauteur.

```csharp
Column(gap: Space.S2, children:
[
    Text(_long ? "A long read" : "A short read", TypeRole.Label),
    Measured(Text(article.Body), size => SetState(() => _long = size.Height > 1200)),
])
```

- La taille est celle du layout, fractions comprises, et une transformation autour de l'enfant ne la change pas.
- Rien n'est rapporté tant que l'enfant ne passe pas par le layout : dans une page rendue sur le serveur, ou dans une partie de la page qui n'est pas affichée.
- Transparent au layout : il ne prend pas de place et ne dessine rien.
- Une taille arrive après le layout qui l'a produite, donc ce que le callback change apparaît dans un frame ultérieur, et il ne doit pas changer la taille qu'on lui a dite, sinon chaque rapport en demande un autre. Un layout qui doit être juste dans le même frame relève d'un layout sur mesure.

Dans un `CustomScrollView`, [`SliverToBoxAdapter`](ListsAndData-fr#slivertoboxadapter--une-boîte-aussi-haute-que-son-contenu) mesure pour vous une boîte entre les listes.

### Garder en place ce qu'on lit pendant que quelque chose grandit au-dessus

*Depuis **0.3.0-preview.4***  <!-- eq:since 0.3.0-preview.4 symbol="eQuantic.UI.Primitives.ScrollView.OffsetCorrection.get -> float?" src="src/eQuantic.UI.Primitives" -->

Une messagerie qui charge d'anciens messages au-dessus de ceux en vue ne doit pas les pousser vers le bas. `ScrollView` reçoit `offsetCorrection`, de combien le contenu au-dessus a grandi jusqu'ici, sous forme de total cumulé : la vue déplace son décalage de chaque changement de ce total, une fois, dans le frame qui dessine le changement. La première valeur qu'elle reçoit ne déplace rien, commencez donc à 0, et un défilement en cours continue vers le même contenu.

```csharp
// D'anciens messages arrivent au-dessus : le décalage change de leur hauteur, et ce qu'on lit reste où il est.
ScrollView(
    Column(children:
    [
        Measured(Column(children: [.. older.Select(Bubble)]), size => SetState(() => _above = size.Height)),
        Column(children: [.. recent.Select(Bubble)]),
    ]),
    height: SizeValue.Fill,
    offsetCorrection: _above)
```

## Où un lien laisse le lecteur

*Depuis **0.2.0-preview.23***  <!-- eq:since 0.2.0-preview.23 symbol="bool KeepsPosition" src="src/eQuantic.UI.Primitives" -->

```csharp
Link("/docs/Storage", Text("Storage"), keepsPosition: true)
```

Une navigation commence la nouvelle page en haut, ce qui est juste pour un lien qui vous emmène
ailleurs et faux pour un lien qui échange un panneau à côté d'une liste que vous aviez parcourue à
moitié. Une barre latérale de documentation est le cas qui le nomme : le shell est préservé et seuls
deux ou trois cents nœuds sont rapiécés, et puis tout saute en haut, ce qui se lit, pour la personne
qui regarde, exactement comme si la page s'était rechargée.

Le chrome qui garde son PROPRE défilement n'a pas le problème et n'en a pas besoin. C'est pour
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

## Un panneau ouvert se place où il a de la place

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class PanelPlacement" src="src/eQuantic.UI.Primitives" -->

Un menu, la liste d'un select, un popover, le panneau d'un sélecteur, une liste de suggestions et une infobulle s'ouvrent
à côté du contrôle auquel ils appartiennent, et le SDK place chacun là où la fenêtre a de la place pour lui, dans le
navigateur et sur Photon. Il n'y a rien à déclarer :

- Il s'ouvre du côté que nomme son `placement` quand il y tient, et de l'autre côté du contrôle quand il ne tient que là.
  Une liste sous un champ proche du bas de la fenêtre s'ouvre au-dessus du champ.
- Celui qui ne tient d'aucun côté prend le côté qui a le plus de place, à la hauteur de cette place. Il garde sa bordure
  et ses coins et fait défiler ce qu'il contient : la dernière option reste donc accessible et le contrôle reste visible.
- Un menu ou une liste ouverte montre l'option où se trouve le clavier, à l'ouverture et au fil des flèches.
- Rien de la page ne le coupe ni ne le recouvre : ouvert dans une rangée qui défile, dans une cellule, dans une boîte avec
  `Clip` ou à côté d'une boîte surélevée, il est dessiné entier au-dessus de la page.
- Il suit son contrôle quand la page défile, part avec lui quand le contrôle sort de la vue, et reste à 8 dp des bords de la
  fenêtre.

Le `placement` est donc le côté que prend un panneau quand il y a de la place des deux côtés. Une liste qui doit être
plus courte que sa place le dit dans sa propre boîte, avec `MaxHeight`.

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
observe, pas quelque chose qu'un arbre énonce. Sans ce nœud, une galerie de documentation, une revue de design
et une suite de régression visuelle ne pourraient jamais montrer que l'état de repos d'un contrôle,
et les trois états qu'un lecteur veut le plus comparer seraient les trois qu'aucune page ne peut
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

*Depuis **0.2.0-preview.67***  <!-- eq:since 0.2.0-preview.67 symbol="Payment = 16" src="src/eQuantic.UI.Primitives" -->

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
{ "Eq": { "FrameHost": { "AllowedOrigins": [ "https://backoffice.example.com" ] } } }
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
