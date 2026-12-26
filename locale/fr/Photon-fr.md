# Photon : le moteur GPU natif

> 🌐 Cette page en : [English](Photon) · [Português](Photon-pt-BR) · [Español](Photon-es) · **Français** · [Deutsch](Photon-de)

**Photon** fait tourner une app eQuantic.UI dans une fenêtre native. Les composants sont ceux que le
web dessine, et Photon les dessine pixel par pixel sur le GPU (Metal sur macOS et iOS, Vulkan sur
Android et Windows), sans WebView et sans Skia.

```bash
dotnet new equantic-native -n Notes
cd Notes
dotnet run
```

`dotnet run` ouvre une fenêtre sur cette machine. L'app du modèle tient en deux fichiers :
`Program.cs` déclare l'app, et `AppShell` est sa racine, le même genre de composant que ceux dont une
page web est faite.

```csharp
public partial class Program
{
    public static PhotonApplication CreateApp(string[] args)
    {
        var builder = PhotonApplication.CreateBuilder(args);
        builder.UseTheme(PhotonTheme.Instance);
        builder.Configure(photon =>
        {
            photon.Title = "Notes";
            photon.Width = 900;
            photon.Height = 620;
        });
        return builder.Build().UseRoot<AppShell>();
    }
}

public sealed class AppShell : StatefulComponent
{
    private int _count;

    public override VisualNode Build(ComponentContext context) =>
        Box(new BoxStyle { Width = SizeValue.Fill, Height = SizeValue.Fill, Background = context.Theme.Background },
            Column(gap: Space.S4, main: MainAlign.Center, cross: CrossAlign.Center, children:
            [
                Text("Notes", TypeRole.Heading),
                Text($"Pressed {_count} times"),
                Button("Count up", onPressed: () => SetState(() => _count++)),
            ]));
}
```

Sous `dotnet watch run`, une modification de `Build` redessine la fenêtre avec son état intact
([Rechargement à chaud](#rechargement-à-chaud--dotnet-watch-run-et-lapp-suit)).

Le reste de la page est ce qui est propre à une app native : [la fenêtre, et le retour et le clavier
d'un téléphone](#les-shells--photon-dans-une-vraie-fenêtre),
[tourner sur un simulateur](#tourner-sur-un-simulateur-ou-un-émulateur-aujourdhui),
[dessiner vos propres pixels](#dessiner-vos-propres-pixels--canvas),
[le mouvement](#un-mouvement-qui-veut-dire-ce-quil-dit),
[livrer une app macOS](#livrer-une-app-macos--le-bundle-app) et
[ce qu'entend un lecteur d'écran](#accessibilité--larbre-de-sémantique). La façon dont le moteur
dessine, de son architecture à ses shaders et aux nombres auxquels il est tenu, est dans
[Fonctionnement interne du moteur Photon](PhotonInternals-fr).

## La piste native est expérimentale en 1.0

1.0 promet la piste web : une app écrite contre elle continue de compiler et de répondre pareil tout
au long de la ligne 1.x. La piste native n'est pas encore promise (*Depuis 0.2.0-preview.64*). Ses
assemblages, chaque `eQuantic.UI.Native.*`, portent le `[Experimental("EQX0001")]` de .NET, et leur
API peut changer dans une version mineure.

Une app construite avec `eQuantic.UI.Sdk.Native` n'écrit rien pour cela. Choisir le SDK natif c'est
choisir la piste, donc le SDK supprime EQX0001, et une publication le dit une fois. Un projet qui
n'est pas une app Photon et utilise un assemblage natif casse sa compilation avec EQX0001 jusqu'à ce
qu'il dise, dans son propre projet, qu'il le veut :

```xml
<NoWarn>$(NoWarn);EQX0001</NoWarn>
```

Les composants qu'une app Photon place sont ceux du contrat, les mêmes que le web dessine. Ce que la
promesse ne couvre pas encore, c'est la façon dont la piste native les dessine, et l'API propre de la
piste.

## Les shells : Photon dans une vraie fenêtre

**macOS** (`eQuantic.UI.Native.Shell.MacOS`) : une NSWindow hébergeant une CAMetalLayer, **zéro paquet tiers**, juste des liaisons AppKit typées et minces par `objc_msgSend`. Le backend Metal encode chaque image directement dans le drawable de la couche (cache de pipeline par format de pixel, BGRA8Unorm pour les fenêtres) ; `PhotonHost.RenderScale` rastérise au `backingScaleFactor` tandis que la mise en page et l'entrée restent en dp (retina). Les événements souris, défilement et clavier de l'OS sont routés dans la chaîne d'entrée ordinaire, donc les visuels de pression, les diffs de survol et les menus ancrés se comportent exactement comme dans les tests. Du vrai texte San Francisco et de vraies icônes de pack se rendent à l'écran. Deux modes sans affichage n'ont besoin d'aucune fenêtre : `--Eq:Photon:MaxFrames 120` présente autant d'images et sort, et **`--Eq:Photon:ScreenshotPath out.png`** (avec `--Eq:Photon:Mode Dark` pour l'autre palette) rend UNE image stabilisée par le backend de référence avec les mêmes métriques CoreText. C'est l'étape de capture de la CI, et la façon de vérifier une passe de fidélité contre une remise de design. Appeler `Run()` hors du fil principal le dit en termes .NET au lieu de mourir dans AppKit. Redimensionnez la fenêtre librement : l'hôte adopte le viewport avec tout l'état intact.

**Aucun des deux modes sans affichage ne vous dit que l'app a fonctionné, et cela vaut d'être compris
avant de construire une vérification sur l'un des deux.** Un composant qui lève est CONTENU : son
sous-arbre est remplacé par une petite surface rouge et l'app continue, ce qu'une app livrée devrait
faire. Chaque signal automatique se range du côté de la contention : les images sont présentées, le
code de sortie est zéro, et le compte d'accessibilité MONTE, parce que la surface de contention a du
texte à elle.

Alors le résumé d'image nomme ce qui a été contenu :

    [photon] frames presented: 6 — CONTAINED: TitleBar

Des noms, pas un compte : un composant qui lève lève à chaque image, donc un compte rapporte la
fréquence d'images et enterre le seul fait qui valait. Il s'imprime dans les deux modes sans
affichage, et `--Eq:Photon:StrictRender true` fait sortir le processus avec un code non nul tant que
quelque chose est contenu : désactivé par défaut, parce que la contention est juste dans une app
livrée et qu'un code de sortie n'est pas là où un utilisateur l'apprend, et activé pour un auto-test
ou une barrière de CI, où c'est l'inverse qui est vrai.

**iOS** (`eQuantic.UI.Native.Shell.iOS`) : `PhotonApp.Run` est le point d'entrée ; le même moteur présente par Metal.

L'app tourne sous le cycle de vie des scènes, sans lequel une app construite avec le SDK iOS 27 ne
peut pas se lancer, et sur Xcode 27 chaque app est construite avec ce SDK, quel que soit le pack .NET
qui se résout. Le SDK déclare le manifeste de scènes dans l'Info.plist de l'app et le
`PhotonSceneDelegate` du shell possède la fenêtre, donc l'app n'écrit ni délégué ni clé de plist.
L'écran vit pour le processus plutôt que pour la scène : quand le système déconnecte une scène en
arrière-plan et en connecte une nouvelle, l'app revient sur la page qu'elle a quittée, avec son état.
En arrière-plan le shell ne dessine rien, et la première image au retour est neuve.

**Android** (`eQuantic.UI.Native.Shell.Android`) : l'app fournit `CreateApp` (pas de `Main`) ; la présentation passe par **Vulkan** (le backend de Référence est le repli).

L'hôte vit avec l'ACTIVITÉ, pas avec sa surface. Android détruit la surface chaque fois que l'app
quitte l'écran (Accueil, une autre app devant, l'écran qui s'éteint), et le shell ne libère alors que
ce qui lui présentait : la swapchain, la fenêtre, le backend. L'app revient sur l'écran où elle était,
avec son état. Une rotation, un passage en mode sombre, un clavier branché ou un changement de densité
ne recréent pas l'activité non plus : le lanceur généré les déclare comme les siennes, et l'hôte suit
la nouvelle taille, palette et échelle. La swapchain est rebâtie à la nouvelle taille de la fenêtre et
déclare ses images droites, donc le compositeur les tourne vers la dalle : un téléphone tourné avec
l'app devant montre le même écran, dessiné dans le bon sens et remplissant la fenêtre.

### Le retour du système

Le retour de la plateforme ferme ce qui est ouvert. Chaque couche qui s'écarte lie déjà Échap (un
`Dialog` écartable, un `BottomSheet`, un `Drawer`, un menu ou un sélecteur ouvert, le détail compact
d'un `ListDetail`). `PhotonHost.Back()` lance cette liaison, et `PhotonHost.CanGoBack` dit s'il y en a
une. Un champ dans une couche part avec elle. Une édition en cours ne prend aucun retour, ni un anneau
de focus seul, comme un `TextField` focalisé ne tient aucun retour dans Flutter : sur un téléphone le
clavier a déjà dépensé le premier retour en descendant, en gardant le caret, et un retour qui ne
prendrait alors que le caret ou un anneau se lirait comme une pression avalée.

Une app qui déclare le retour prédictif est interrogée AVANT la fin du geste : le système dessine
l'écran d'accueil sous le doigt quand l'app ne s'est pas enregistrée pour le retour. Donc le shell ne
s'enregistre que pendant que `CanGoBack` est vrai, en le relisant après chaque image ; avec rien
d'ouvert, le retour est celui du système et quitte l'app, comme dans chaque app Android. L'activité du
lanceur généré déclare le retour prédictif, donc l'app n'écrit rien pour cela, et Android 14 et plus
lisent cette déclaration. Android 12 et avant délivrent la TOUCHE retour à la place, et Android 13
aussi, qui ne lit la déclaration que depuis l'application, là où .NET pour Android n'a aucun attribut
pour l'écrire. Le shell route la touche vers le même `Back()`, donc une pression n'est jamais traitée
deux fois.

### Le clavier du téléphone

Toucher un `TextEntry` (un `TextInput`, un `SearchField`), une surface de code ou une feuille sur un
téléphone ouvre le clavier de la plateforme, et la fin de l'édition le ferme. L'app n'écrit rien pour
cela : le champ qu'elle a déjà est ce que le clavier édite.

Le clavier d'un téléphone édite un DOCUMENT plutôt que d'envoyer des touches : il lit le texte autour
du caret, remplace le mot qu'il a autocorrigé, marque le mot pour lequel il suggère, prend un balayage
ou une dictée. Donc les shells remettent à l'hôte l'état nouveau entier du champ, un
`TextEditingValue` (le texte, la sélection et la composition, les noms de Flutter), par
`PhotonHost.UpdateEditingValue`, et l'app entend le nouveau texte une fois, par `OnChanged`, comme
quand on tape. Le mot en cours de composition est DANS la valeur et dessiné souligné, donc une
recherche filtre pendant que le mot est tapé. Une app qui réécrit la valeur (un masque, un plafond de
longueur) termine la composition, et le clavier en est informé. `TextInputSession` garde les deux au
pas : après chaque image il dit si le clavier s'ouvre, repart sur un autre champ, se ferme, ou prend
une valeur que l'app a changée, et il ne renvoie jamais au clavier une édition que le clavier a faite.
Une surface de code et une feuille gardent leur texte pour elles et prennent les touches et le texte
validé du clavier, comme sur un bureau, donc le code n'est jamais autocorrigé.

La zone du clavier est `PhotonHost.ViewInsets`, le `MediaQuery.viewInsets` de Flutter. L'arbre se met
en page au-dessus d'elle, la zone sûre qu'elle couvre compte une fois, et une image mise en page plus
courte que la précédente (le clavier qui monte, une rotation, un écran partagé) fait défiler le champ
en cours d'édition dans ce qui reste. Là où rien ne défile (un formulaire qui ne tient pas dans ce que
le clavier laisse, un téléphone sur le côté), l'écran est soulevé jusqu'à ce que le champ se voie,
comme Android le fait pour une fenêtre sans rien à faire défiler, et redescend avec le clavier. Un
champ dans un `ScrollView` est à la vue de défilement de l'amener en vue, et un que la personne fait
défiler sous le clavier y reste, comme dans Flutter. Mettez un formulaire dans un `ScrollView` quand
son haut doit rester atteignable pendant qu'un champ est édité.

La touche d'action du clavier sur une seule ligne (Terminé) soumet le champ, comme Entrée le fait, puis
range le clavier avec l'édition.

- **Android** : la vue de surface répond au clavier avec une connexion d'entrée sur un miroir du
  champ, décrit pour lui : un champ qui cache ce qui est tapé n'est ni appris ni suggéré, une seule
  ligne finit sur la touche Terminé du clavier, et une surface de code ou une feuille n'est pas un
  document. Le premier retour cache le clavier et le champ garde son caret, et une touche dessus
  ramène le clavier. Le retour avec le clavier baissé ferme une couche ouverte ou quitte l'app, comme
  il le fait depuis un champ natif ([Le retour du système](#le-retour-du-système)).
- **iOS** : une vue de texte invisible au caret prend le clavier, donc UIKit fait tourner
  l'autocorrection, les suggestions, la dictée et la composition contre elle comme il le fait pour ses
  propres champs, et la barre de candidats apparaît au champ.
- Un clavier matériel branché à un téléphone ou une tablette atteint l'hôte comme sur un bureau : les
  flèches, Tab, Échap et les raccourcis de l'app, et l'accent d'une touche morte se combine avec la
  lettre suivante (´ puis a donne á), ce qu'Android laisse à l'éditeur et que le shell fait. Ses
  copier, couper et coller passent par le presse-papiers du système, le même `ITextClipboard` que
  demande le bouton Copier propre d'une page ([Capacités](Capabilities-fr)).

## Rechargement à chaud : `dotnet watch run`, et l'app suit

Lancez n'importe quelle app Photon sous `dotnet watch run`, modifiez un corps de `Build`,
enregistrez, et la fenêtre se redessine avec le nouveau code et TOUT l'état intact, en un tick. Aucune
commande de SDK, aucune configuration : la plomberie est livrée dans
`eQuantic.UI.Native.Components` et chaque hôte s'inscrit à sa construction.

L'architecture a la forme du rechargement à chaud par construction :

- un rechargement à chaud reconstruit tous les composants à l'image suivante, donc un corps de
  `Build` corrigé prend simplement effet là ;
- l'état du composant vit sur l'instance que sa position garde, pas dans les objets qu'une
  modification remplace, donc rien n'a à être migré. Trois clics d'état de compteur survivent à un rechargement
  parce que rien ne les a touchés.

`PhotonHotReload` (le `[MetadataUpdateHandler]`) fournit la pièce manquante, l'image suivante
elle-même, parce qu'une fenêtre inactive ne présente rien et qu'une mise à jour de métadonnées arrive
sans aucun événement d'entrée attaché. Il fait exactement deux choses :

1. il réveille chaque hôte vivant par un bool que les boucles de rendu consultent déjà (macOS en
   moins de 50 ms, les téléphones à leur prochaine vsync), et
2. il incrémente une GÉNÉRATION que l'hôte compare **sur son propre fil de rendu** pour lâcher les
   caches de contenu une fois (rasters de texte, icônes, images). Les clés sont le contenu, donc la
   plupart des modifications les manqueraient, mais un rastériseur corrigé ou un tracé d'icône modifié
   est exactement la modification qu'une personne fait en réglant des visuels. Rien n'est muté depuis
   le fil du gestionnaire.

Les modifications grossières (types nouveaux, signatures changées) sont au runtime de les refuser.
`dotnet watch` répond à celles-là par un redémarrage, ce qui est correct et ne demande rien au
framework.

Une app qui publie élaguée (trimming) ou compilée à l'avance (AOT) garde cela : une modification
atteint une app en cours d'exécution par le startup hook de .NET, que l'élagage coupe, et le SDK le
laisse allumé pour le build Debug que `dotnet watch` exécute, tandis qu'une publication sort élaguée
comme d'habitude. Chaque modification dit sur la console de l'app combien de temps elle a mis pour
atteindre la fenêtre : `[eQuantic.HotReload] drew the edit 12ms after it was applied`.

Mobile : le même registre sert les hôtes iOS et Android (leurs ticks de vsync consultent le même
bool), donc le rechargement à chaud fonctionne dans le SIMULATEUR. Un appareil physique demande que
`dotnet watch` atteigne le processus, ce qui est une question de canal de déploiement, pas de
framework.

### Tourner sur un simulateur ou un émulateur aujourd'hui

Seule la boucle de bureau est une commande aujourd'hui (`dotnet run`, `dotnet watch run`) ; les
téléphones sont une recette à la main. Ce qui marche, et les pièges à connaître :

- **La vérification de version de Xcode est désactivée par défaut.** .NET pour iOS refuse la
  compilation (E0191) à moins que le `MAJOR.MINOR` du Xcode installé n'égale celui que son pack de SDK
  recommande, une comparaison de versions, pas une vérification de capacité. Installer le « bon »
  Xcode ne règle pas la chose non plus : QUEL pack se résout est décidé par le manifeste de workload,
  pas par le Xcode que vous avez, donc une machine portant Xcode 27.0 et les packs 26.0, 26.5 et 27.0
  résout quand même 26.5 et se fait dire d'aller chercher Xcode 26.6. Le SDK met
  `ValidateXcodeVersion=false` pour le target framework iOS, et seulement quand vous ne l'avez pas
  fait : mettez `<ValidateXcodeVersion>true</ValidateXcodeVersion>` dans votre csproj pour récupérer
  la comparaison. Une chaîne d'outils qui ne peut vraiment pas compiler échoue quand même, avec
  l'erreur de ce qui a échoué.
- **Simulateur iOS** : `xcrun simctl boot <udid>`, puis
  `dotnet build -f net10.0-ios -r iossimulator-arm64 -c Release` (une compilation en Debug installe un
  `.app` sans assemblages et plante au lancement), `xcrun simctl install booted <path>.app`,
  `xcrun simctl launch booted <bundle id>`. `Console.WriteLine` ne va NULLE PART sur iOS : lisez le
  journal unifié (`xcrun simctl spawn booted log show --last 45s --predicate 'processImagePath
  CONTAINS "<App>"'`). Les arguments de lancement n'atteignent jamais `Main` ; la configuration voyage
  en environnement (`SIMCTL_CHILD_Eq__Photon__MaxFrames=90 xcrun simctl launch …`). Un plantage « AOT
  module … out of date » après avoir recompilé un shell signifie des `obj/` et `bin/` périmés pour le
  TFM iOS : supprimez-les.
- **Émulateur Android** : démarrez-le avec **`-gpu host`** : avec `swiftshader_indirect` il n'y a pas
  de Vulkan, Photon retombe sur le backend de Référence logiciel, le fil d'UI se cloue à 100 % et
  chaque requête d'accessibilité expire. Compilez `-c Debug -p:EmbedAssembliesIntoApk=true` (sinon
  l'APK ne porte aucun assemblage), puis `adb install -r` et `adb shell am start`. La configuration
  voyage par un fichier `@(AndroidEnvironment)` (`Eq__Photon__MaxFrames=90`) ; `setprop debug.mono.env`
  non. Ce que le clavier à l'écran et le shell se disent est journalisé après
  `adb shell setprop log.tag.PhotonInput DEBUG`, à partir de la modification suivante
  (`adb logcat -s PhotonInput`). Un champ qui cache ce qui est tapé montre seulement la longueur de son
  texte.

## Dessiner vos propres pixels : `Canvas`

*Depuis **0.2.0-preview.46***  <!-- eq:since 0.2.0-preview.46 symbol="class Canvas" src="src/eQuantic.UI.Primitives" -->

Tout le reste du vocabulaire est composé de nœuds, ce qui est juste pour une interface utilisateur et
faux pour une visualisation : un sunburst d'un million de fichiers, un ensemble de bulles mené par la
physique, un graphique dont la géométrie est recalculée depuis des données qui n'arrêtent pas. Ce sont
de l'ARITHMÉTIQUE sur une boîte, et les exprimer comme des milliers de nœuds retenus paie une passe de
réconciliateur pour dire ce qu'une boucle pourrait dire directement.

```csharp
Canvas(painter =>
{
    foreach (var slice in slices)
        painter.FillAnnularSector(cx, cy, slice.Inner, slice.Outer, slice.Start, slice.End, slice.Ink);
},
onPointerMove: p => Highlight(SliceAt(p.AngleFrom(cx, cy), p.DistanceFrom(cx, cy))),
label: "Disk usage by folder")
```

**Le pointeur arrive dans les coordonnées du CANEVAS**, et c'est ce qui fait que le test de contact est
celui de l'app : polaire pour un sunburst, par particule pour une simulation. Le moteur remet le point
et ne prétend pas savoir ce qui a été dessiné là. Une pression capture, donc un glisser qui quitte la
boîte appartient encore au canevas ; un canevas sans gestionnaires n'enregistre aucune région, donc sur
Photon l'ornement pur n'avale jamais la pression en dessous. Sur le web, cette pression reste sur le
dessin, comme sur toute image.

**Le vocabulaire du peintre est celui du MOTEUR**, rectangles arrondis, cercles, secteurs annulaires,
traits, et il n'y a pas de tracés arbitraires, parce que Photon est un rastériseur SDF et qu'un moteur
de tracés est une barrière de v2. Cette contrainte est ce qui achète une seconde cible gratuitement :
les mêmes appels deviennent du SVG en ligne sur le web, donc une visualisation s'écrit une fois. Une
entrée dégénérée ne dessine rien par les règles propres du moteur (un rayon extérieur non positif, un
angle de fin au début ou avant, un rayon intérieur qui rejoint l'extérieur), et les deux cibles sont
épinglées contre ces règles plutôt que l'une contre l'autre.

### Un glissement sur un écran tactile appartient au canevas

*Depuis **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="? a canvas whose handlers follow a drag claims the finger, a rule rather than a symbol" -->

Un canevas dont les handlers suivent
un glissement, un `onPointerDown` et un `onPointerMove`, réclame le doigt sur le web (`touch-action:
none`), donc un téléphone ne fait pas défiler la page sous le glissement et n'annule pas le flux de
pointeur que les handlers suivent. Un canevas qui ne fait que survoler (l'infobulle d'un graphique)
ou ne prend qu'un appui laisse le doigt à la page, donc un graphique aussi large que l'écran ne
piège jamais son défilement. Photon route déjà le toucher vers la région du canevas.

### Un appui qui finit sans relâchement est annulé

*Depuis **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="OnPointerCancel" src="src/eQuantic.UI.Primitives/Nodes/CanvasNode.cs" -->

Un appui que le canevas a pris peut finir sans relâchement : le
système lui retire le pointeur, un autre appui descend pendant que le premier est encore suivi, ou le navigateur
transforme un toucher en défilement, ou, sur le web, l'appui perd sa capture, entre autres quand l'élément du
canevas quitte la page. `onPointerCancel` est appelé une fois, à la place du relâchement, et aucun
relâchement ne suit, donc un glissement que le canevas dessine (une sélection, un trait, un curseur à lui) est
abandonné plutôt que laissé ouvert. Un canevas qui n'écoute que l'annulation prend l'appui, comme celui qui écoute
quoi que ce soit.

```csharp
Canvas(painter => DrawSelection(painter, selection),
    onPointerDown: p => selection = Selection.From(p),
    onPointerMove: p => selection = selection?.To(p),
    onPointerUp: _ => Commit(selection),
    onPointerCancel: () => selection = null)
```

## Ce qu'une app Photon suit du système

*Depuis **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="record SystemSettings" src="src/eQuantic.UI.Primitives" -->

Chaque shell déclare les quatre réglages de [`SystemSettings`](DesignSystem-fr#les-réglages-de-la-personne--mode-contraste-moins-de-mouvement-et-taille-du-texte) au démarrage de l'app, et suit chacun de ceux que sa plateforme annonce pendant que l'app tourne, sans redémarrage et sans perte d'état. L'app n'écrit rien. La seule chose qu'elle peut fixer est le mode (`PhotonOptions.Mode`), que celui du système ne remplace jamais, et un mode vers lequel l'app a basculé par `IThemeController` tient jusqu'à ce que l'app bascule de nouveau : ni le changement de mode du système lui-même ni celui d'un autre réglage ne le reprend, et `Apply(null)` suit de nouveau le système. Un composant qui montre le mode le lit comme `context.AppMode` ([Un composant montre le mode](DesignSystem-fr#un-composant-montre-le-mode)).

| | Mode | Contraste | Moins de mouvement | Taille du texte |
|---|---|---|---|---|
| **iOS** | le trait de l'écran | Augmenter le contraste, un trait | Réduire les animations, suivi par sa notification | Dynamic Type : la taille de Body à la taille de la personne sur celle de Body par défaut |
| **Android** | le mode nuit, un changement de configuration que l'activity gère seule | le niveau de contraste, depuis Android 14 : `Medium` à partir de 1/3 et `More` à partir de 2/3 | « Supprimer les animations », lu sur l'interrupteur propre des animateurs | l'échelle de police, un changement de configuration que l'activity gère seule |
| **Windows** | le réglage clair ou sombre des apps | la fonction de contraste élevé | les effets d'animation de la zone cliente désactivés | le réglage de taille du texte |
| **macOS** | l'apparence effective de la fenêtre | Augmenter le contraste | Réduire les animations | 1, macOS n'offrant à une app aucune lecture publique de la taille de texte de la personne |

- **iOS** suit le mode, le contraste et la taille du texte par un seul enregistrement pour les trois traits (le callback de changement de trait en dessous d'iOS 17).
- **Android** suit l'interrupteur des animateurs par le listener de l'échelle de durée depuis Android 13 et par un observateur du réglage en dessous, et relit les quatre chaque fois que l'activity reprend. Un changement de la taille de police reconstruisait l'activity, et avec elle l'écran et l'état de l'app, parce que le launcher généré ne le gérait pas ; il gère désormais `FontScale` lui-même, si bien que l'app reste sur l'onglet où elle était.
- **Windows** relit les quatre chaque fois que le système signale qu'un réglage ou le thème a changé, et la barre de titre suit le mode.
- **macOS** suit le mode, le contraste et la réduction des animations tant que la fenêtre est ouverte : AppKit avertit la content view de la fenêtre que son apparence effective a changé, et le workspace signale que ses options d'affichage d'accessibilité ont changé. L'échelle typographique reste à 1 : macOS a un réglage de taille du texte (Réglages Système > Accessibilité > Affichage > Taille du texte), qui s'applique aux apps que ce volet énumère, toutes d'Apple, et aux surfaces du système lui-même, et Apple ne donne à aucune autre app ni lecture publique de ce réglage ni annonce de son changement.
- **Le web** interroge le navigateur sur `prefers-reduced-motion` une seule fois et suit son événement de changement ([Un composant demande moins de mouvement](DesignSystem-fr#un-composant-demande-moins-de-mouvement)).

Chaque rôle de texte grandit comme son thème le déclare ([Comment un rôle grandit](DesignSystem-fr#comment-un-rôle-grandit-avec-la-taille-de-texte-de-la-personne)), si bien qu'un rôle plafonné ne dépasse jamais son plafond. Un composant lit le réglage dont il a besoin comme `context.ReducedMotion` et `context.TypeScale`.

### La fonction par laquelle la plateforme dimensionne le texte

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="record TypeScale" src="src/eQuantic.UI.Primitives" -->

La taille de texte qu'un shell remet à son hôte est un `TypeScale` : le facteur, et la taille que la plateforme elle-même donne à un texte d'une taille donnée (`SizeOf`). Un style qui grandit par `TypeScaling.Platform` est mis à cette réponse, c'est donc la courbe de la plateforme qui s'applique.

| Shell | Facteur | La taille d'un texte |
|---|---|---|
| **iOS** | la taille de Body aux traits de l'écran divisée par celle de Body à la taille par défaut | ce à quoi `UIFontMetrics.default` met la taille à l'échelle |
| **Android** | le font scale de la configuration | ce que `TypedValue.applyDimension` répond pour ce nombre de pixels mis à l'échelle |
| **Windows** | le réglage de taille du texte | la taille fois le facteur |
| **macOS** | 1 | la taille elle-même |

Android 14 a cessé de mettre le texte à l'échelle par un seul nombre : avec un font scale de 1,3, un texte de 14dp est mis à 18,8 et un de 45dp reste à 45. Sous Android 14 la réponse est la taille fois l'échelle. Un changement de la taille de texte atteint le frame suivant sous la forme d'un nouveau `TypeScale`, sans redémarrage. Un shell construit à la main déclare `TypeScale.Proportional(factor)` ou `TypeScale.OfPlatform(factor, size)`, en gardant `size` dans un champ pour que deux lectures à la même taille de texte soient égales.

## Un mouvement qui veut dire ce qu'il dit

*Depuis **0.2.0-preview.46***  <!-- eq:since 0.2.0-preview.46 symbol="static class CurveEvaluator" src="src/eQuantic.UI.Primitives" -->

Un `BoxStyle.Transition` glisse sur Photon comme il le fait sur le web. Les couleurs, l'opacité, les
composantes de la transformation, l'ombre d'élévation et une taille fixe interpolent toutes sous la
spécification propre de la boîte, sa durée, son délai, sa courbe, et un canal que l'auteur a laissé
hors de `Channels` saute, par le même appel.

```csharp
new Box(new BoxStyle
{
    Background = hovered ? theme.SurfaceSubtle : theme.Surface,
    Elevation = hovered ? 3 : 1,
    Transition = TransitionSpec.Of(StyleChannels.Colors | StyleChannels.Shadow, Motion.State),
})
```

Deux conséquences à énoncer, parce qu'aucune n'est évidente :

- **L'ombre grandit au lieu de se substituer.** Une carte qui se lève de l'élévation 1 à 3 interpole le
  décalage, le flou, l'étalement et la couleur ; une qui descend à 0 S'ESTOMPE, ce que
  `if (Elevation > 0)` ne pourrait jamais dessiner. Le niveau 0 est une vraie spécification, géométrie
  zéro, couleur transparente, donc il n'y a pas de cas particulier.
- **Une taille qui glisse est mise en page à la valeur interpolée**, donc tout ce qui est en aval
  suit : le retour à la ligne de l'enfant, la part des frères dans la rangée. C'est ce que fait
  `transition: width` dans un navigateur, et c'est pourquoi le canal Size vit dans la mise en page et
  non dans la peinture.

Une courbe nommée veut dire la même chose sur les deux cibles : le solveur fait ce que font les
navigateurs, donc `Motion.Press` est le `cubic-bezier(.2,0,0,1)` de CSS sur Photon aussi. Le solveur,
`CurveEvaluator`, est celui de l'hôte : sur le web une transition est une fonction de temps CSS, donc
le runtime n'en livre aucun jumeau, et un composant qui le nomme casse la compilation avec `EQ2010`
(*depuis 0.2.0-preview.61*).

## Livrer une app macOS : le bundle `.app`

*Depuis **0.2.0-preview.45***  <!-- eq:since 0.2.0-preview.45 symbol="_EqRuntimesPayload" src="src/eQuantic.UI.Sdk.Native" -->

Une tête de bureau construite avec `eQuantic.UI.Sdk.Native` sur macOS sort comme une APPLICATION, pas
comme un processus avec une fenêtre : après `Build`, le SDK écrit `<ApplicationTitle>.app` à côté de la
sortie de compilation, l'`Info.plist` depuis le projet (`ApplicationTitle`, `Version`, l'id de bundle
depuis `EqBundleId`, par défaut `com.equantic.<assemblyname>`), l'icône depuis le même
`Assets/AppIcon` qui alimente les téléphones, le manifeste de capacités lu de l'assemblage, et la signe
en ad hoc sous cet identifiant. Retirez-vous avec
`<EqMacAppBundle>false</EqMacAppBundle>`.

### Un seul id sur toutes les plateformes

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="_EqDefaultBundleId" src="src/eQuantic.UI.Sdk.Native" -->

`EqBundleId` est l'id de l'app partout où elle est livrée : l'identifiant de bundle du Mac et de l'iPhone, et le package
d'Android.

```xml
<PropertyGroup>
  <EqBundleId>com.acme.wallet</EqBundleId>
</PropertyGroup>
```

Le nom que lui donne .NET, `ApplicationId`, reçoit la même valeur, et une app qui ne déclare que celui-là a aussi le même id
partout. Deux ids différents arrêtent le build ([`EQ4014`](Diagnostics-fr)). Une app livrée sous un autre id sur une
plateforme donne à `EqBundleId` une `Condition` sur le `TargetFramework`.

Une app qui n'en déclare aucun est `com.equantic.` et le nom de son assemblage dans les lettres que les deux systèmes
acceptent : minuscules, chiffres et points, donc `My_App` est `com.equantic.myapp`. Un build pour un téléphone ou un Mac qui
n'est pas Debug en avertit ([`EQ4015`](Diagnostics-fr)) : définissez le vôtre avant que l'app n'arrive dans un store ou chez
un client, car un id ne change plus ensuite.

### Signer une app que vous pouvez vraiment livrer

*Depuis **0.2.0-preview.46***  <!-- eq:since 0.2.0-preview.46 symbol="class PhotonEntitlementAttribute" src="src/eQuantic.UI.Primitives" -->

L'ad hoc est juste pour le développement et honnête sur ce qu'il est : il ne prouve rien sur l'origine.
Une compilation PUBLIÉE dit qui elle est, et au moment où elle le fait, macOS applique le runtime
durci, qui interdit des choses par défaut et ne les refuse pas poliment. Le code qui a besoin de l'une
d'elles n'est pas refusé, le processus est tué.

```xml
<EqSigningIdentity>Developer ID Application: Your Org (TEAMID)</EqSigningIdentity>
```

Cette seule propriété est tout l'interrupteur : elle remplace la signature ad hoc et allume le runtime
durci avec elle (`EqHardenedRuntime` écrase ce défaut dans un sens comme dans l'autre).

Ce dont votre propre code a besoin, il le dit en C#, sur le builder, à côté de tout le reste qu'il
déclare :

```csharp
builder.Entitlements.RequireNetworkClient();
builder.Entitlements.RequireUserSelectedFiles();
```

**Ce dont le RUNTIME .NET a besoin, le SDK le déclare lui-même**, et c'est la partie qui vaut d'être
lue deux fois parce qu'elle est mesurée et non supposée : une app .NET dépendante du framework sous le
runtime durci **ne peut pas se lancer du tout**. La validation de bibliothèques refuse le propre
`libhostfxr.dylib` de Microsoft avant qu'une ligne de votre code ne tourne, *« mapping process and
mapped file (non-platform) have different Team IDs »*, et livrer le runtime dans le bundle n'aide pas,
ce qui est la supposition raisonnable et la mauvaise. Donc le SDK ajoute `disable-library-validation`
et `allow-jit` quand le durcissement est allumé et que l'app n'est pas entièrement AOT, journalise ce
qu'il a ajouté, et vous laisse déclarer seulement vos propres besoins.

`PhotonEntitlements` nomme les clés qui comptent, chacune disant QUAND vous en avez besoin, et
`Require(key)` prend n'importe quelle autre : la liste est celle d'Apple et elle grandit. `EQ3004`
refuse une clé construite à l'exécution, parce que les autorisations sont signées à la compilation.

**Si vous embarquez wasmtime, la clé que vous déclarez est `RequireUnsignedExecutableMemory()`, pas
`RequireJit()`.** Les noms trompent : `allow-jit` couvre les pages mappées à la façon d'Apple
(`MAP_JIT`), ce qu'utilise le propre JIT de .NET, et c'est pourquoi le SDK la met déjà dans un bundle
durci non AOT pour vous. wasmtime écrit de la mémoire exécutable ordinaire à la place, donc cette
seule clé est toute l'exigence, et déclarer `RequireJit()` à côté est une opération nulle inoffensive.
Ce qui décide, c'est la façon dont le moteur mappe ses pages, pas qu'il exécute du WebAssembly : un
autre runtime WASM peut très bien utiliser `MAP_JIT`, et alors le SDK l'a déjà couvert.

Mesuré avec un vrai certificat, les trois lignes : JIT seul est SIGKILLé au premier usage, avec
`"namespace":"CODESIGNING"` et `"indicator":"Invalid Page"` dans le rapport de plantage ; JIT plus
unsigned passe ; et unsigned SEUL passe aussi, ce qui a prouvé que la déclaration de JIT n'a jamais
été la variable. Sous `PublishAot` le SDK ne déclare rien pour vous, donc une app AOT trouve sa propre
recette : personne n'a mesuré celle-là.

À connaître parce que rien sans certificat de signature n'exerce le runtime durci du tout, donc ceci
survit à une suite entièrement verte et apparaît à votre première livraison notarisée.

Trois règles gardent la signature honnête :

- **Le bundle est la charge.** `Contents/MacOS` est rebâti depuis la sortie de compilation chaque fois,
  jamais accumulé : un fichier que la sortie a cessé de produire ne traîne pas dans l'app.
- **`runtimes/` est une liste blanche** (`osx*`, `unix*`). Seuls les RID qu'un processus macOS peut
  charger y entrent ; un paquet qui livre aussi des actifs natifs `browser-wasm` ou `linux-x64`
  (Microsoft.Data.Sqlite le fait) ne fait pas refuser tout le bundle par `codesign --deep`.
- **Un échec de signature casse la compilation**, plutôt que de laisser l'app avec sa signature
  précédente : une identité qui bascule entre compilations est la façon dont une autorisation d'Accès
  complet au disque s'évapore en silence, parce que TCC indexe ses autorisations sur l'identité de
  signature.

### L'app que vous livrez vient de `dotnet publish`

*Depuis **0.2.0-preview.47***  <!-- eq:since 0.2.0-preview.47 symbol="EQuanticMacAppPackage" src="src/eQuantic.UI.Sdk.Native" -->

Le bundle atterrit DANS le répertoire de publication, à côté des fichiers en vrac, là où MAUI met le
sien et donc là où l'outillage regarde déjà, et chaque décision de publication l'atteint : découpe,
autonome, fichier unique, AOT. Rien à configurer : `dotnet publish` le produit.

```bash
dotnet publish -c Release -r osx-arm64 --self-contained
# → bin/Release/net10.0/osx-arm64/publish/My App.app
```

**La découpe fonctionne.** Une app ne nomme jamais son shell dans le code, donc le SDK enracine ce
qu'il a ajouté, annote les coutures par lesquelles le conteneur atteint, et allume le générateur de
liaison de configuration dans l'assemblage qui lie ses réglages. Une app découpée se publie sans aucun
avertissement de découpe.

### Native AOT : la matrice, ligne par ligne

*Depuis **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="aot-windows" src=".github/workflows" -->

Une app Photon se publie en image native avec `PublishAot`, et la CI la tient. Le projet dit une ligne, et le SDK fait
le reste :

```xml
<PublishAot>true</PublishAot>
```

```bash
dotnet publish -c Release -r win-x64
```

Ce qui est tenu est une matrice, une ligne par plateforme que l'affirmation couvre, et une ligne n'existe que lorsqu'un
job de CI la publie, la compte et l'exécute :

| Plateforme | Shell | Backend | Avertissements de trimming et d'AOT | CI |
|---|---|---|---|---|
| Windows (`win-x64`) | Win32 | Vulkan là où il y a un pilote ; le backend Reference là où il n'y en a pas (le runner n'en a pas) | **0** `IL2xxx`/`IL3xxx` | `aot-windows` |

La ligne est l'app de bureau d'exemple (`samples/PhotonDesktop` : la galerie de composants, les graphiques, le tableur
et ses formules, l'éditeur de code), publiée par le même SDK qu'utilise l'app d'un développeur. Le job échoue sur un
avertissement de trimming ou d'AOT que la ligne de base commitée ne contient pas, et dit son code et son origine ; la
ligne de base ne peut que rétrécir, et n'a aucune entrée aujourd'hui. Puis il exécute l'image avec 120 frames et lit ce
qu'elle imprime, jamais seulement son code de sortie : l'image a présenté 120 frames par le backend Reference, a construit
ses 124 éléments d'accessibilité par UI Automation et s'est terminée seule avec le code 0. Un processus qui n'a jamais
démarré, ou jamais dessiné, est un échec.

**Pas encore couvert :** macOS (une image native de l'exemple se fabrique et dessine sur un Mac, mais la CI ne la tient
pas, et son bundle de développement a besoin de `UseAppHost` sous `PublishAot`), iOS, Android et Linux (Photon n'a pas
encore de shell Linux). Chacune est une ligne à part, et aucune n'est promise par celle-ci.

### Dire ce que le système lit de votre app

*Depuis **0.2.0-preview.47***  <!-- eq:since 0.2.0-preview.47 symbol="class PhotonBundleBuilder" src="src/eQuantic.UI.Native.Hosting" -->

L'Info.plist s'écrit en C#, sur le même builder que tout le reste :

```csharp
builder.Bundle
       .Copyright("© 2026 Acme")
       .Category(AppCategory.Utilities)
       .MinimumSystemVersion("13.0")
       .Agent()                       // une app de barre de menus : pas de tuile dans le Dock (Apple l'appelle LSUIElement)
       .UrlScheme("acme")             // acme://… ouvre cette app
       .Key("NSSomeNewAppleKey", "value");   // la sortie de secours, toujours en C#
```

Une déclaration GAGNE sur la valeur propre du framework pour la même clé, et aucune clé n'est écrite
deux fois. `Category` est un enum plutôt que `public.app-category.utilities`, parce que cette chaîne
est à une faute de frappe d'être ignorée en silence et que personne ne devrait avoir à la chercher.

Une chose que le SDK corrige sans demander : la version d'Apple fait un à trois entiers, et une version
de préversion .NET n'en fait pas, donc un bundle qui la porte est refusé par la notarisation.
`0.2.0-preview.46` devient `0.2.0`, et la compilation le dit une fois.

### Ce qu'un iPhone en lit

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="OnlyAMacReads" src="src/Shared" -->

Les mêmes faits atteignent l'Info.plist d'un iPhone, y compris ceux déclarés par leur nom :
`builder.Bundle.Flag("ITSAppUsesNonExemptEncryption", false)` répond à la question qu'Apple pose sur le chiffrement
d'une app. Ce que l'app déclare l'emporte là aussi, sur le nom et la version que .NET for iOS écrit de lui-même.

Trois restent dehors, parce que seul un Mac les lit : `Category`, `MinimumSystemVersion` et `Agent`. Le compilateur le
dit à la ligne même, avec l'avertissement de .NET pour une API sans usage sur une plateforme (`CA1416`). Un `Program.cs`
qui sert un Mac et un téléphone les déclare pour le Mac :

```csharp
builder.Bundle.UrlScheme("acme");
if (OperatingSystem.IsMacOS()) builder.Bundle.Agent().Key("CFBundleDisplayName", "Acme for Mac");
else builder.Bundle.Key("CFBundleDisplayName", "Acme");
```

Le build lit ce `if`, donc le manifeste de chaque système reçoit les lignes qui s'y exécutent : le nom du Mac ci-dessus
n'arrive jamais au téléphone, ni celui du téléphone au Mac. Il lit `!`, `&&`, `||` et `else`, et non un `return` placé
avant l'appel.

Trois clés viennent du fichier du projet et restent dehors quand elles sont déclarées par leur nom :
`CFBundleIdentifier` (`EqBundleId`), `MinimumOSVersion` (`SupportedOSPlatformVersion`) et `CFBundleExecutable`
(`AssemblyName`). Une ligne qui déclare par son nom l'une d'elles, ou une clé que seul un Mac lit, est un avertissement
dans le build d'un iPhone ([`EQ3009`](Diagnostics-fr)), que la même garde résout.

### Une app iPhone qui a son propre Info.plist

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class ManifestLists" src="src/eQuantic.UI.Native.Build" -->

Aucune app n'a besoin d'en avoir un. Là où il y en a un, pour un paquet de connexion qui demande son propre schéma par
exemple, il compte à côté de ce que l'app déclare en C# :

```csharp
builder.Bundle.UrlScheme("acme");          // acme:// opens the app, beside the scheme its file lists
builder.Workspace.OpensMail();             // asked about once, whichever side says it
```

- Les schémas auxquels l'app répond, ceux sur lesquels elle interroge le système et ce que l'appareil doit avoir
  réunissent ceux des deux côtés, chacun une fois.
- Les orientations que liste le fichier remplacent le portrait du SDK, car une telle liste dit de quel côté l'app ne tourne
  pas.
- Une clé à valeur unique a une seule réponse : un fait déclaré par son nom en C# l'emporte sur celui du fichier, et la
  phrase du fichier pour une permission l'emporte sur celle qui est en C#.

Ce que liste le manifeste partiel d'un paquet compte aussi. Là où le fichier de l'app remplit la même liste, .NET pour iOS
ne garde par défaut que celle du paquet, et ce que l'app déclare en C# s'y ajoute.

### La notarisation et une image disque

*Depuis **0.2.0-preview.47***  <!-- eq:since 0.2.0-preview.47 symbol="_EqNotaryArgs" src="src/eQuantic.UI.Sdk.Native" -->

Apple scannant l'app signée et émettant un ticket, sans lequel une app téléchargée est refusée avec
« impossible de l'ouvrir car le développeur ne peut pas être vérifié ». Ce sont toujours les trois
mêmes étapes, donc le SDK les fait : compresser comme `notarytool` l'attend, soumettre et ATTENDRE, puis
agrafer le ticket dans le bundle pour qu'il se vérifie sans aucun réseau.

```xml
<EqSigningIdentity>Developer ID Application: Acme (TEAMID)</EqSigningIdentity>
<EqNotaryProfile>acme-notary</EqNotaryProfile>
<EqPackageFormat>Dmg</EqPackageFormat>
```

Les identifiants ne vivent jamais dans le projet : soit un profil de porte-clés `notarytool`, soit
`EqNotaryAppleId` + `EqNotaryTeamId` + `EqNotaryPassword` depuis les secrets d'une
CI : un portable a un porte-clés et un agent de build n'en a pas. Chacun d'eux atteint `notarytool`
comme un argument à lui, sans aucun shell qui le lise, et la compilation ne répète pas la ligne de
commande qui porte le mot de passe (*Depuis 0.2.0-preview.62*). Un diagnostic ou un journal binaire
enregistre toujours les paramètres de chaque tâche, donc celui d'une publication notarisée n'est pas un
fichier à partager. L'image disque est bâtie depuis le bundle AGRAFÉ, donc le ticket voyage dedans et
l'app se vérifie hors ligne dès qu'elle en est tirée.

**Pas encore prouvé de bout en bout.** Les étapes tournent dans l'ordre et échouent haut et fort sur un
identifiant qui n'existe pas, et aucun bundle n'a réellement été notarisé par personne ici : personne
n'a encore de certificat *Developer ID Application*, et c'est ce dont la dernière ligne de ceci a
besoin plutôt que de plus de code. Dit clairement parce qu'une page décrivant une fonctionnalité que
personne n'a lancée est une page qui devrait le dire.

## Accessibilité : l'arbre de sémantique

*Depuis **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="class PhotonAccessibility" src="src/eQuantic.UI.Native.Shell.iOS" -->

Photon dessine ses propres pixels, donc l'OS voit une seule vue opaque, et sans arbre de sémantique
l'app est INVISIBLE pour un lecteur d'écran. L'arbre est un artefact d'image de première classe :

- **`SemanticsTree.Collect(frame)`** (partagé, neutre vis-à-vis de la cible) dérive la sémantique en
  ordre de lecture depuis la mise en page réalisée, la page ET les couches de surcouche les deux, donc
  les dialogues sont vus. Rôles : StaticText, Button, Link, TextField, CodeField, Slider (un
  Adjustable), Image (Icône étiquetée), Checkbox, Switch, GridCell, ProgressIndicator, Group, un pour
  chaque rôle pressable, et la barre d'onglets, le groupe de radios, le combobox et les dialogues (les
  deux plus bas). Le texte intérieur d'un contrôle est son nom accessible (la règle
  `<button>text</button>` du web) ; une `Icon` étiquetée annonce, une sans étiquette est décorative ;
  `TextEntry.Label` nomme un champ. L'identité est la POSITION du nœud, un id entier que son élément
  garde du montage au démontage (`SemanticNode.Id`), la même identité qu'utilisent les pressions, le
  focus et le défilement, parce qu'une reconstruction remplace les nœuds et que les références
  périment. Un lien dans un paragraphe a un id à lui, que la position du paragraphe garde.
- **Le contenu défilé hors vue est inclus**, exactement comme `FocusStop` et délibérément à l'inverse
  des régions de contact du pointeur : la navigation linéaire atteint sous le pli ; la découpe garde le
  pointeur, pas le lecteur.
- **`PhotonHost.Semantics()`** expose l'arbre ; **`PhotonHost.Activate(id)`** lance un contrôle
  comme une touche le fait (résolu depuis les régions de l'image courante, en refusant les désactivés) ;
  les éléments ajustables répondent aux actions d'incrément et de décrément par
  `Adjust(id, direction)`.
- **Pont macOS** (`PhotonAccessibility`) : la vue de contenu répond à `accessibilityChildren` avec des
  `EQAXElement` (un `NSAccessibilityElement` qui peut être pressé) : rôle et sous-rôle, étiquette,
  valeur, activé, `accessibilityFrameInParentSpace` inversé en y, l'id du nœud comme
  `accessibilityIdentifier`, et `accessibilityPerformPress` routé par `Activate`. Chaque nœud garde UN
  élément tant qu'il vit, informé de ce que le nœud dit maintenant à chaque requête, et relâché seulement
  quand le nœud quitte l'arbre, donc l'élément où se trouve VoiceOver ne meurt jamais sous lui. La vue
  de contenu est elle-même l'`AXGroup` que la fenêtre liste, le parent des éléments. Son élément
  focalisé est celui du nœud qui a le clavier, et VoiceOver est prévenu quand le clavier bouge
  (`NSAccessibilityFocusedUIElementChangedNotification`), une fois qu'une app d'assistance a lu l'arbre.
- **Pont iOS** (`PhotonAccessibility`) : la `PhotonView` est un CONTENEUR d'accessibilité dont les
  éléments sont bâtis depuis l'arbre en ordre de lecture : le rôle mappé en `UIAccessibilityTrait`s,
  les cadres convertis en espace écran, l'id du nœud comme `accessibilityIdentifier`, et le double
  tap et le balayage d'ajustement exportés en `accessibilityActivate` / `accessibilityIncrement` /
  `accessibilityDecrement`, routés par `Activate` et `Adjust`. Une case est un bouton dont la
  VALEUR est `"1"`/`"0"`, le contrat propre d'UIKit pour une bascule, et c'est pourquoi l'état est
  annoncé dans la langue de l'utilisateur sans que le framework ne livre aucun des deux mots. Le
  dépliage chevauche l'`accessibilityExpandedStatus` d'iOS 17. Les éléments sont rebâtis quand l'arbre
  CHANGE plutôt que par requête (VoiceOver demande la liste en la parcourant), et `LayoutChanged` n'est
  posté que pendant que VoiceOver tourne.
- **Pont Android** (`PhotonAccessibility`, un `AccessibilityNodeProvider`) : la `PhotonSurfaceView`
  répond pour une hiérarchie VIRTUELLE : un enfant par nœud de sémantique, le rôle comme nom de classe
  de la plateforme (`android.widget.Button`, `CheckBox`, `RadioButton`, `Switch`, `SeekBar`,
  `EditText`, `ImageView`, `TextView`), des limites en pixels écran, `ACTION_CLICK` par `Activate`,
  le défilement avant et arrière par `Adjust`, et l'exploration au toucher répondue depuis
  `dispatchHoverEvent`. Le dépliage est une ACTION là plutôt qu'un drapeau : offrir de déplier est la
  façon dont un nœud dit qu'il est fermé. La vue doit se déclarer
  `IMPORTANT_FOR_ACCESSIBILITY_YES`, puisqu'elle est la seule vue de la fenêtre, et sans cela la
  fenêtre n'a aucune racine accessible.
- **Pont Windows** (`UiaBridge`, UI Automation) : la fenêtre répond à `WM_GETOBJECT` par une racine de
  fragments, et chaque nœud est un élément à part entière sous elle, que Narrateur, NVDA et Inspect
  lisent (ci-dessous).
- **Deux barrières, une sur chaque téléphone** : aucune plateforme n'a de troisième état de case, donc
  une case `mixed` est annoncée sans état plutôt qu'en prétendant être décochée ; et Android n'a pas de
  classe de lien, donc un lien est annoncé comme ce qu'il fait.
- **Preuve** : `SemanticsTests` épingle l'ordre, le nommage, la visibilité des dialogues, l'affleurement
  des désactivés et l'action d'activation, plus la BARRIÈRE DE PARITÉ `SemanticsMatchFocusStops`, qui
  empêche la marche de sémantique et celle d'entrée de jamais diverger. L'auto-test de chaque shell
  interroge ensuite la PLATEFORME, pas l'arbre : la fenêtre macOS imprime ses `accessibilityChildren`
  vivants, le contrôleur iOS envoie les vrais sélecteurs Objective-C, et sur Android
  `uiautomator dump` lit l'app depuis l'extérieur par la même chaîne de service que TalkBack. Le même
  écran répond avec les mêmes 26 éléments sur les trois.
  Sous Windows, `UiaClientTests` demande à UI Automation lui-même, depuis un autre apartment, ce qu'il
  lit dans une vraie fenêtre.
- La parité web est native au réalisateur web (de vrais `<button>`/`aria-label`/placeholder), donc rien
  n'est dû là. L'arbre est neutre vis-à-vis de la cible et chaque shell a son pont.

### Windows : UI Automation

*Depuis **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="class UiaBridge" src="src/eQuantic.UI.Native.Shell.Windows" -->

Une fenêtre Photon sous Windows est lue par UI Automation, depuis le même arbre de sémantique que lisent
VoiceOver et TalkBack, et l'app n'écrit rien pour cela.

- **Un élément par nœud**, enfant direct de la racine de la fenêtre dans l'ordre de lecture, retrouvé
  par l'id du nœud (son `AutomationId`) tant que le nœud vit. Une position qui en vient à porter une
  autre SORTE de nœud, un autre rôle ou un état qui lui donne un autre motif, est un autre élément, comme
  sur le Mac : un lecteur garde le type de contrôle et les motifs qu'il a lus.
- **Le type de contrôle** est le rôle dans les mots que le fournisseur Windows de Chromium donne au même
  rôle ARIA (`NativeRole.Uia`) : un champ est un `Edit`, une case un `CheckBox`, un interrupteur un
  `Button`, un onglet un `TabItem` dans un `Tab`, un dialogue une `Window` dont `IsDialog` est vrai, une
  grille un `DataGrid` de `DataItem`, un séparateur un `Thumb`.
- **Les motifs suivent l'état**, comme Chromium les décide, donc un lecteur ne reçoit jamais deux façons
  de presser une même chose : une case ou un interrupteur est `Toggle` et jamais `Invoke` à côté ; un
  radio et un onglet, une option, une ligne d'arbre ou une cellule choisis sont `SelectionItem` ; un nœud
  qui s'ouvre est `ExpandCollapse` ; un champ et une combobox sont `Value` ; un slider et une barre de
  progression sont `RangeValue`, en lecture seule là où rien ne l'ajuste ; un tableau ou une grille est
  `Grid` et ses cellules `GridItem` ; `Invoke` est ce qui reste d'un pressable. Un onglet ne porte pas
  d'`Invoke`.
- **Les propriétés** : l'étiquette est le nom, la description le texte d'aide, un titre son niveau, une
  région vivante son réglage live, une ligne d'arbre son niveau et sa place, une valeur qui échoue à sa
  validation `IsDataValidForForm` faux, et la destination courante `current=page` dans ses propriétés
  ARIA.
- **Agir** : `Invoke`, `Toggle`, `Select`, `Expand` et `Collapse` exécutent le nœud par `Activate`, comme
  le fait un appui ; `RangeValue.SetValue` fait un pas vers la valeur par `Adjust` ; et `SetFocus` se pose
  sur un arrêt sans le presser, dans un champ, où un lecteur tape comme le fait une personne. Fixer le
  texte d'un champ par UI Automation n'est pas encore offert.
- **Ce qui change est dit après l'image qui l'a changé** : le clavier qui se déplace, le nouvel état de
  chaque motif, et les mots de chaque région vivante comme une notification, l'assertive comme la plus
  importante. Rien n'est levé avant qu'un lecteur ait demandé la fenêtre, ni tant qu'aucun n'écoute, donc
  une fenêtre que personne ne lit ne paie rien.
- **Un seul thread** : UI Automation appelle le pont sur le propre thread de la fenêtre, entre deux de
  ses messages, donc un lecteur ne lit jamais une image à moitié construite. Cela demande un
  single-threaded apartment, et le `Main` qu'écrit le SDK en déclare un (`[STAThread]`), comme tout thread
  d'interface Windows. Une fenêtre ouverte sur un thread qui n'en est pas un garde UI Automation éteint
  et imprime pourquoi.

#### Où se trouve le curseur d'un champ

*Depuis **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="class UiaTextRange" src="src/eQuantic.UI.Native.Shell.Windows" -->

Un champ et une code surface se lisent aussi par le motif `Text` d'UI Automation : Narrator entend où
se trouve le curseur et ce qui est sélectionné, et lit le caractère, le mot ou la ligne dont le curseur
s'est déplacé, comme dans n'importe quel contrôle d'édition de Windows ([#2180](https://github.com/eQuantic/equantic-ui/issues/2180)).

- Le texte du champ est sa plage de document. Sa sélection est une plage, la plage vide du curseur
  quand rien n'est sélectionné, et un champ que personne n'édite n'en a aucune.
- Une plage se déplace par caractère (un graphème entier, jamais la moitié d'un emoji), par mot, par
  ligne et paragraphe (aux sauts de ligne du texte lui-même) et par document.
- Le texte d'un champ de mot de passe, sur chaque shell, est fait des points qu'il dessine, un par caractère
  du secret : le lecteur ne reçoit jamais le secret, et le curseur compte dans les points.
- Sélectionner une plage déplace la sélection du champ, comme le fait un glissement sur le texte.
- Le curseur qui bouge déclenche `TextSelectionChanged`, et le texte qui change `TextChanged`.
- Les rectangles d'une plage ne sont pas fournis : le nœud sait où est le champ, pas où est chaque
  glyphe.

#### Un champ de mot de passe

*Depuis **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="bool Obscured" src="src/eQuantic.UI.Primitives" -->

Un `TextEntry` dont `Obscure` est activé est dit de mot de passe, comme le `type="password"` du web
([#2256](https://github.com/eQuantic/equantic-ui/issues/2256)) : l'`IsPassword` d'UI Automation est vrai pour lui, donc Narrator le nomme mot de passe et ne
répète pas ce qui est tapé, et sur Android l'état de mot de passe du nœud est activé, que TalkBack lit
de la même façon. Un champ dont les points sont montrés puis cachés de nouveau le signale au lecteur,
comme le même élément.

##### Sur le Mac et sur iOS

*Depuis **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="SecureTextFieldSubrole" src="src/eQuantic.UI.Native.Shell.MacOS" -->

Sur le Mac ce champ est le champ de texte sécurisé d'AppKit, le sous-rôle `AXSecureTextField` que
portent `NSSecureTextField` et le `type="password"` de WebKit, donc VoiceOver le nomme champ de texte
sécurisé et ne répète pas ce qui est tapé. Un champ dont les points sont montrés perd le sous-rôle, comme
le même élément. iOS n'a pas de mot public par lequel l'élément d'accessibilité propre à une app le
dise : les traits d'UIKit ne nomment aucun champ sécurisé, et son `secureTextEntry` est lu sur une
entrée de texte, ce que l'élément du champ n'est pas. Là VoiceOver le nomme champ de texte, et lit sa
valeur comme les points qu'il dessine, jamais le secret ([#2419](https://github.com/eQuantic/equantic-ui/issues/2419)).

### TalkBack entend le curseur et les modifications d'un champ

*Depuis **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="class FieldEdits" src="src/eQuantic.UI.Native.Components" -->

Sur Android un champ dit à TalkBack ce que lui dit le champ de saisie d'Android lui-même ([#2180](https://github.com/eQuantic/equantic-ui/issues/2180)) :
le nœud dit où se trouvent le curseur et la sélection, et un champ où l'on tape dit qu'il est
modifiable, ce qui permet à TalkBack de déplacer le curseur par caractère, mot et ligne. Après
chaque frame, un champ dont le texte a changé indique où le changement commence et combien est parti
et venu, donc TalkBack dit les caractères tapés ou effacés, et un champ dont le curseur a bougé
indique ses deux extrémités, donc TalkBack lit ce que le curseur a traversé. Un changement n'est
jamais dit comme la moitié d'un emoji. Une code surface donne au lecteur les lignes autour du curseur,
une fenêtre qui glisse quand le curseur change de ligne : là, un changement n'est dit comme une
modification que s'il se termine là où se trouve maintenant le curseur, comme taper, effacer et
coller.

### Un lecteur suit le curseur dans un code long

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class FieldReading" src="src/eQuantic.UI.Native.Components" -->

Un éditeur de code de n'importe quelle longueur est lu sur Android et sur Windows comme les éditeurs de
ces systèmes ([#2262](https://github.com/eQuantic/equantic-ui/issues/2262)) :
TalkBack et Narrator lisent la ligne, le mot ou le caractère que le curseur a traversé, où qu'il
soit, et une modification faite loin du curseur, comme un remplacement partout, est dite aussi.

- Les deux reçoivent le texte entier, et non les lignes autour du curseur, donc un passage qu'un lecteur
  garde conserve son texte pendant que le curseur bouge. Sur Windows, ce que le champ dit montrer est
  les lignes autour du curseur.
- Android reçoit jusqu'à 32 000 caractères d'un champ. D'un texte plus long il reçoit la partie autour
  du curseur, et le lecteur entend les mêmes déplacements et modifications.
- Un curseur qui passe par-dessus un passage replié est entendu sur les lignes dessinées, et non sur ce
  qui est caché.
- Un lecteur qui arrive dans l'éditeur sur le Mac, sur iOS et sur le web entend les lignes autour du
  curseur, dix de chaque côté, et non le fichier entier.
- Un modèle à vous derrière une `CodeSurface` donne son texte entier dans `ReadWhole()`, à côté des
  lignes de son `Reading`, et y dit quels passages aucune ligne ne dessine.

### Chaque rôle pressable, dans les mots de chaque plateforme

*Depuis **0.2.0-preview.60***  <!-- eq:since 0.2.0-preview.60 symbol="AppKitSubrole" src="src/eQuantic.UI.Native.Components" -->

Un radio, un onglet, un élément de menu, une option et une destination de navigation atteignent chacun
l'arbre comme leur propre rôle, avec leur état là où le web le met, et chaque pont le dit dans les mots
propres de la plateforme.

| `PressableRole` | macOS (AppKit) | Classe Android | iOS (UIKit) | Windows (UI Automation) | État |
|---|---|---|---|---|---|
| `Radio` | `AXRadioButton` | `RadioButton` | bouton, sélectionné quand choisi | `RadioButton` | checked, comme `aria-checked` |
| `Tab` | `AXRadioButton`, sous-rôle `AXTabButton` | `View` | bouton | `TabItem` | selected, comme `aria-selected` |
| `MenuItem` | `AXMenuItem` | `MenuItem` | bouton | `MenuItem` | aucun |
| `Option` | `AXMenuItem` | `View` | bouton | `ListItem` | selected, comme `aria-selected` |
| `Destination` | `AXButton` | `Button` | bouton | `Button` | current, comme `aria-current` |

Les mots d'AppKit, d'Android et d'UI Automation suivent le Core-AAM du W3C pour le même rôle ARIA, ce que Safari et
Chrome exposent pour la moitié web du même composant, avec deux écarts. Une option est `AXMenuItem`, le
mot pour un choix dans les popups propres de macOS, là où l'`AXStaticText` de Core-AAM la lirait comme
un paragraphe. Une destination garde les mots d'un bouton sur les trois, comme le fait le
`<button aria-current="page">` du web, parce qu'un `ListItem` n'est une destination que pendant qu'il
est la rangée courante. Android n'a pas de classe pour un seul onglet, une option ou un élément de
menu, donc TalkBack lit les mots de l'élément et son état, comme sonnent les menus propres d'Android.
UIKit n'a de rôle pour aucun des cinq, et dit un radio choisi comme le font ses contrôles segmentés,
avec le trait Selected, plutôt qu'avec le « 1 » ou le « 0 » d'une bascule.

Où on les entend : les éléments d'un menu, les options d'un select et d'un sélecteur d'heure, les
destinations d'une barre de navigation et d'un rail, la rangée courante d'une liste, et les onglets et
les radios d'un `Tabs`, d'un `RadioGroup` et d'un `SegmentedControl`, chacun lu pour lui-même dans son
groupe (plus bas). Aucun élément ne dit encore où il se situe dans son ensemble
([#502](https://github.com/eQuantic/equantic-ui/issues/502)).

### Barres d'onglets, groupes de radios, comboboxes et dialogues

*Depuis **0.2.0-preview.60***  <!-- eq:since 0.2.0-preview.60 symbol="TabBar" src="src/eQuantic.UI.Primitives" -->

Une bande d'onglets, un groupe de radios, le champ d'un select et un dialogue ouvert atteignent l'arbre
comme ce qu'ils sont, avec les mots que le web leur donne : `tablist`, `radiogroup`, `combobox`,
`dialog` et `alertdialog`.

| `SemanticRole` | macOS (AppKit) | Classe Android | iOS (UIKit) | Où |
|---|---|---|---|---|
| `TabBar` | `AXTabGroup` | `TabWidget` | un groupe | une bande de `Tabs` |
| `RadioGroup` | `AXRadioGroup` | `RadioGroup` | un groupe | un `RadioGroup`, un `SegmentedControl` |
| `ComboBox` | `AXPopUpButton` | `Spinner` | bouton, étendu ou replié | le champ d'un `Select`, celui d'un `TimePicker` |
| `EditableComboBox` | `AXComboBox` | `EditText` | champ de texte, étendu ou replié | un champ de texte auquel une listbox est accrochée : le champ aller à de l'éditeur de code |
| `Dialog` | `AXGroup`, sous-rôle `AXApplicationDialog` | `Dialog` | un groupe | un `Overlay` modal ouvert, le calendrier d'un `DatePicker` |
| `AlertDialog` | `AXGroup`, sous-rôle `AXApplicationAlertDialog` | `AlertDialog` | un groupe | un `Dialog` dont l'action est destructive |

- **Une barre d'onglets et un groupe de radios sont des conteneurs.** Un lecteur atterrit sur la barre
  ou sur le groupe, entend son nom quand l'auteur en a donné un (l'étiquette d'un `RadioGroup`), puis
  chaque onglet ou radio à son tour, avec s'il est choisi ou coché ; en activer un lance le
  gestionnaire qu'une touche lance. Le clavier reste intact : la barre est un seul arrêt de Tab, et
  ses flèches déplacent le choix. Le groupe lui-même ne prend aucun geste d'ajustement
  sur aucune plateforme, comme les groupes d'onglets de macOS et les groupes de radios d'Android n'en
  prennent aucun.
- **Le combobox est le champ depuis lequel une liste s'ouvre** : le pressable auquel un panneau de
  listbox est accroché, comme sur le web, en disant si sa liste est ouverte. Le déclencheur d'un menu
  reste un bouton. Le champ d'un select et celui d'un sélecteur d'heure sont en sélection seule, donc ils
  prennent les mots propres de chaque plateforme pour un déroulant, l'`AXPopUpButton` de NSPopUpButton et
  le `Spinner` d'Android, que TalkBack appelle une « liste déroulante ». Un champ de texte auquel une
  listbox est accrochée prend ceux du combo box éditable, plus bas.
- **Un dialogue est une couche modale ouverte**, nommée par son étiquette ; une confirmation destructive
  est un dialogue d'alerte. AppKit lui-même décrit l'`AXGroup` du dialogue comme « group », donc le
  sous-rôle est ce qui le marque comme dialogue. La couche qu'un menu, un select ou une infobulle
  ouverte ouvre sur Photon n'est ni un dialogue ni un arrêt : le web n'a pas de couche là. Le
  calendrier d'un sélecteur de date est un dialogue, comme il l'est sur le web.
- **UIKit n'a de trait pour aucun des quatre conteneurs.** Il dit une barre d'onglets et une vue modale
  avec une propriété d'un CONTENEUR qui n'est pas lui-même un élément, que le pont iOS ne bâtit pas,
  donc il les entend comme un groupe portant le nom.

#### Un champ de texte d'où s'ouvre une liste

*Depuis **0.2.0-preview.73***  <!-- eq:since 0.2.0-preview.73 symbol="EditableComboBox" src="src/eQuantic.UI.Primitives" -->

Un champ de texte auquel une listbox est accrochée est un **combobox éditable**, et le champ aller à de l'éditeur de code en est un. Il est
nommé par son étiquette, a son texte pour valeur et dit si sa liste est ouverte, dans les mots de Core-AAM
pour un combo box dans lequel la personne tape : l'`AXComboBox` de NSComboBox, que VoiceOver appelle
« combo box », et l'`EditText` d'Android. L'option sur laquelle est le clavier est annoncée depuis le champ à
mesure qu'elle bouge, comme un lecteur web suit l'`aria-activedescendant` du champ, et de nouveau quand la
liste s'ouvre. VoiceOver l'entend, sur macOS et sur iOS. TalkBack pas encore : Android ne lit un changement
que depuis le nœud d'une région vivante, et le nœud du champ porte son propre texte.

## État

La suite native épingle le comportement du moteur avec **120 images golden commitées** (paires de
composant clair+sombre, états de feuille à mi-glisser, couverture de texture) à côté des suites
d'unité et d'hôte. La fenêtre fait tourner le showroom à écriture unique avec du vrai texte, de vraies
icônes, de vrais menus et de vrais gestes sur les shells macOS, iOS et Android. Barrière de portée
actuelle : le shell Android ne décode pas encore les images, donc là `Image` rend sa surface de
remplacement.
