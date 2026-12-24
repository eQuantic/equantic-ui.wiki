# Localisation

> 🌐 Cette page en : [English](Localization) · [Português](Localization-pt-BR) · [Español](Localization-es) · **Français** · [Deutsch](Localization-de)

Le multilingue dans eQuantic.UI suit une seule loi : qui développe localise avec **ce que .NET
lui-même offre** : `.resx`, l'accesseur fortement typé, `CultureInfo`. Il ne voit jamais un
catalogue JavaScript ni un DSL du framework. La conception complète (Track L : comment `eqc` ponte
`ResourceManager` vers le navigateur, les catalogues par culture, le sous-ensemble de formatage, les
limites honnêtes) vit dans le dépôt, dans `docs/I18N-PLAN.md`. Cette page documente ce qui est
**livré aujourd'hui** et ce qui reste de la conception.

## Livré

### Les chaînes propres au SDK vivent derrière une seule couture

*Depuis **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol="class SdkStrings" src="src/eQuantic.UI.Components" -->

Les composants ne codent jamais en dur une chaîne destinée à l'utilisateur. Chaque libellé intégré
(les annonces de bascule qu'entend un lecteur d'écran ("Checked", "On"), les affordances de
fermeture, le placeholder de recherche, la barre de recherche de l'éditeur de code) lit
`SdkStrings`, une classe statique de propriétés (jamais de constantes : une constante traverse les
assemblys par VALEUR, et des sites d'appel inlinés continueraient d'annoncer la langue de la machine
de build après que la couture a appris les cultures). Cette couture est adossée au resx aujourd'hui
: chaque propriété lit `SdkResources`, un accesseur Designer ordinaire. Sur le web, `eqc` réécrit
l'accesseur en une recherche dans le catalogue de culture que le shell inline, si bien que la même
propriété répond depuis un assembly satellite sur le serveur et depuis du JSON dans le navigateur.

Une application avec **zéro** resx à elle est déjà localisée par cela : les clés du SDK rejoignent le
catalogue de chaque culture que l'application émet, donc un lecteur d'écran entend "Marcado" sur une
page pt-BR que personne n'a traduite.

**Quelles langues sont livrées, et comment en livrer moins.** Les chaînes du SDK sont traduites en
`es`, en `pt-BR` et en `pt` aujourd'hui, `pt` étant le portugais européen, auquel se replie toute
culture portugaise sauf celle du Brésil (`pt-PT`, `pt-AO`, `pt-MZ`…), comme .NET remonte une culture
jusqu'à son parent (*depuis 0.2.0-preview.67*). Elles voyagent DANS le paquet sous forme d'assemblys satellites
(`lib/net10.0/<culture>/eQuantic.UI.Components.resources.dll`, environ 8 Ko chacun) : un paquet qui
porte ses langues, comme Roslyn et la plateforme de test livrent les leurs, plutôt qu'un paquet par
langue. Une application qui n'en veut que certaines n'a pas besoin d'un paquet différent, parce que
.NET possède déjà cette décision :

```xml
<SatelliteResourceLanguages>en</SatelliteResourceLanguages>
```

Mesuré sur un consommateur du paquet publié : sans elle, la sortie de l'application porte `es/` et
`pt-BR/`, et aussi `pt/` depuis 0.2.0-preview.67 ; avec elle, aucun. Le seul endroit où cela ne s'applique pas est une référence de
PROJET : les exemples de ce dépôt gardent les satellites dans les deux cas, parce que la propriété
filtre ce qui arrive par un paquet.

### Les fenêtres Photon adoptent la locale de la machine au lancement

*Depuis **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol="class PhotonCultureController" src="src/eQuantic.UI.Native.Hosting" -->

Un processus graphique lancé depuis le Finder ne porte pas `LANG`/`LC_*`, donc .NET démarre invariant
même sur une machine pt-BR. Les shells résolvent la vérité de la locale de la plateforme avant la
première frame : `NSLocale.preferredLanguages[0]` comme culture d'interface et `currentLocale` comme
culture de format chez Apple (la même séparation que .NET modélise entre `CurrentUICulture` et
`CurrentCulture`), `Locale.getDefault()` alimentant les deux sur Android, et
`PhotonCultureController` copie la paire sur les statiques du processus, en repeignant lors d'un
`Apply` ultérieur exactement comme le contrôleur de thème repeint lors d'un changement de mode.
Comme Photon exécute du vrai .NET sans transpilation, `ResourceManager` et les assemblys satellites y
fonctionnent déjà : une application native se localise aujourd'hui avec du resx ordinaire.

### Le build écrit les accesseurs

*Depuis **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="EQuanticResourceAccessors" src="src/eQuantic.UI.Sdk" -->

Un `Strings.resx` est tout ce qu'une app écrit : le build écrit `Strings.Hero_Title` et ses sœurs, la
classe que le concepteur de Visual Studio écrirait, donc aucun `Strings.Designer.cs` n'est conservé,
commité ni comparé en CI. C'est le générateur de MSBuild lui-même, dans le namespace racine suivi du
dossier du fichier (`MyApp.Resources.Strings`), avec une propriété par clé : dans une clé qui n'est
pas un identifiant, ce qu'elle ne peut pas contenir devient `_` (`Hero.Title` devient `Hero_Title`).
Le fichier d'une culture (`Strings.pt-BR.resx`) ne porte aucune clé propre et ne reçoit rien. Le
navigateur lit les mêmes catalogues, que la classe ait été écrite par le build ou tenue à la main,
donc supprimer un Designer ne change aucune page. Un `.resx` avec un `Strings.Designer.cs` à côté le
garde, et de même un projet sur l'un ou l'autre SDK, web ou natif.

### Une page ne porte que les chaînes qu'elle lit

*Depuis **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="PageIndexFile" src="src/eQuantic.UI.Compiler" -->

Le document d'une page intègre les chaînes que lisent ses propres modules, et celles de son layout, pas le
catalogue entier : les pages de la boutique ne portent aucun mot du back office, et un test peut dire qu'un
mot est absent d'une page. eqc écrit, à côté des catalogues, les chaînes que lit chaque page à travers les
modules qu'elle atteint (`page-strings.json`), et la charge d'une navigation côté client apporte celles de la
page suivante. Un catalogue ne contient que ce que lit le code que le navigateur exécute, donc une chaîne que
seul du code serveur lit (l'objet d'un e-mail) n'est jamais livrée. Le catalogue du SDK lui-même accompagne
chaque page en entier, puisque les composants que porte le runtime le lisent. Rien ne change pour ce qu'écrit
une app : une page que le build n'a pas indexée reçoit le catalogue entier, et une clé que le navigateur n'a pas
reçue est récupérée avec le reste de son catalogue avant d'être déclarée manquante.

### Une page parle resx sur le web, de bout en bout

*Depuis **0.2.0-preview.26***  <!-- eq:since 0.2.0-preview.26 symbol="ResourceAccessorStrategy" -->

Le M0 du Track L : une application écrit la localisation exactement comme le fait toute application
.NET : un `Resources/Strings.resx` plus `Strings.pt-BR.resx`, les accesseurs ordinaires (que le build écrit),
`string.Format(Strings.Greeting, name)`, et la page répond dans la culture de la requête sur LES DEUX
moitiés de la cible web.

```mermaid
sequenceDiagram
  participant B as Navigateur
  participant S as Serveur
  participant R as Runtime
  B->>S: GET /page + Accept-Language
  S->>S: choisit le catalogue (exact, parent, neutre)
  S-->>B: shell + window.__EQ_CULTURE__
  B->>R: le boot installe la culture
  R->>R: hydrate avec les MÊMES chaînes
```

Les pièces, reflétant la forme du pont de thème trait pour trait :

- **`eqc` réécrit les accesseurs, il ne les inline jamais.** `Strings.Hero_Title` compile en
  `$eq.str("Strings", "Hero.Title")`, parce qu'inliner cuirait la culture de la machine de build dans
  le bundle. La détection se fait par FORME (les propriétés statiques `ResourceManager` + `Culture` du
  Designer), donc n'importe quel resx n'importe où dans le projet fonctionne, quel que soit le nom que
  lui a donné qui développe.
- **Le build émet des catalogues à partir des clés que l'application utilise vraiment.**
  `wwwroot/_equantic/strings/neutral.json` plus un `{culture}.json` par variante écrite, chacun
  APLATI contre la chaîne de repli de .NET au moment de l'émission : le serveur choisit un fichier, il
  ne fusionne jamais.
- **Le serveur inline la réponse.** `UseRequestLocalization` (l'APPLICATION câble la négociation, le
  SDK ne lit que ce que le middleware a posé) conduit `<html lang>` et un emplacement de shell
  `window.__EQ_CULTURE__ = { name, formatName, format, strings }` ; le boot l'installe AVANT
  l'hydratation, donc le client résout exactement les chaînes que le serveur a rendues. `format` est
  le `NumberFormatInfo` et le `DateTimeFormatInfo` propres à la culture de format, écrits depuis .NET
  sur chaque page, que l'application ait ou non une chaîne à traduire : le navigateur écrit chaque
  nombre et chaque date, et nomme chaque mois d'un calendrier, à partir de cela
  (*Depuis 0.2.0-preview.61*). Le `format` d'une culture nommée n'est pas écrit dans le document : il voyage
  dans un fichier que le shell lie, `/_equantic/shell/culture.<name>.<hash>.js`, le même pour chaque page de cette
  culture, donc le navigateur le télécharge une fois et le garde en cache (*Depuis 0.3.0-preview.2*). Il porte le calendrier dans lequel se comptent les nombres d'une date,
  mesuré sur celui de .NET, donc th-TH écrit et lit les années bouddhistes thaïes, fa-IR celles du
  calendrier persan et ar-SA celles de l'Umm al-Qura comme .NET (*Depuis 0.2.0-preview.69*). La grille du mois compte aussi
  dans ce calendrier : `Calendar` et `DatePicker` affichent, titrent et paginent le mois du calendrier de
  la culture, et `CultureCalendar` donne l'année, le mois et le jour d'une date dans celui-ci
  (*Depuis 0.2.0-preview.73*). La colonne d'un jour est coiffée des noms COURTS de jour de la culture, la largeur courte de CLDR, tirée de la table que porte le SDK (« dom. » en pt-PT, « Su » en en-US, « So. » en de-DE), la même sur tout hôte, Windows compris (*Depuis 0.2.0-preview.80*), que les données de format portent aussi : les abrégés sont des mots entiers en pt-PT et ne tiennent pas (*Depuis 0.2.0-preview.75*). `Intl` n'a pas de largeur courte, donc une culture changée dans le navigateur alors que ses données n'ont pu être récupérées (pas de réseau, un serveur en panne) coiffe les colonnes des noms abrégés d'`Intl` jusqu'à ce que la requête suivante apporte les données.
- **`string.Format` sur un accesseur est validé au build.** EQ2100 rejette les arguments qui ne sont
  pas des chaînes, les spécificateurs de format et les écarts d'arité face au resx neutre, le
  sous-ensemble M0 du D7 du plan.

### Une page en arabe ou en hébreu se lit de droite à gauche

*Depuis **0.2.0-preview.73***  <!-- eq:since 0.2.0-preview.73 symbol="class Directionality" src="src/eQuantic.UI.Primitives" -->

Le vocabulaire de mise en page parle déjà de début et de fin, jamais de gauche et de droite : `EdgeInsets(Start,
Top, End, Bottom)`, `Positioned.Start`, `TextAlignment.End`, `MainAlign.Start`. Le même écran se lit donc
correctement dans une langue qui va de droite à gauche, sans rien écrire. Le serveur écrit `dir` à côté de `lang`
d'après la culture d'interface de la requête, dont .NET dit si elle va de droite à gauche, et un changement de
culture dans le navigateur le remet sans recharger. Le web écrit chaque début et chaque fin en CSS logique, donc le
padding, les positions et l'alignement se reflètent avec ce seul attribut.

```csharp
// The page reads the way its culture does: nothing to write. A subtree that must read the other way:
Directionality(TextDirection.LeftToRight, new CodeBlock(snippet, "csharp"));

// A back link draws the glyph as it points in English: it turns where the page reads right to left.
var back = Icons.ChevronLeft;

// A glyph of the app's own that points somewhere says so, and turns the same way:
var own = new IconGlyph("back", "M15 6l-6 6 6 6", IconGlyphStyle.Stroke, MatchTextDirection: true);
```

Un glyphe qui définit `MatchTextDirection` (le `IconData.matchTextDirection` de Flutter) est dessiné en miroir là où son élément se lit de droite à gauche, sur le web. `Icons.ChevronLeft` et `Icons.ChevronRight` le définissent, donc un lien de retour dessine `ChevronLeft` et il se retourne, sans tester la direction dans le composant. Dans une surface de gauche à droite (code, une feuille, un tableau) il reste tel que dessiné, et Photon le dessine sans miroir. Un glyphe d'un pack d'icônes ne le définit pas encore (#1875) : l'app marque le sien avec `MatchTextDirection: true`.

Les gestes et les touches suivent la direction de la même façon, sans rien à écrire sur le web. Un glissement horizontal (un `Switch`, un `SwipeableRow`, un `Slider`, le bord de redimensionnement d'une colonne) et une liste triable horizontale comptent « vers la fin ». Les flèches Gauche et Droite de `Tabs`, `RadioGroup`, `SegmentedControl`, `Slider`, `Calendar` et `TreeView` signifient précédent et suivant dans l'ordre de lecture. Le décalage d'un `ScrollView` horizontal se compte depuis le début. Un composant ne choisit jamais un glyphe ni un signe à partir de `context.TextDirection` : le web lie la direction là où l'élément se trouve.

`Directionality` fixe la direction d'un sous-arbre, et `context.TextDirection` la lit : le `Directionality` le plus
proche, ou celle de la culture quand il n'y en a aucun. L'éditeur de code, le bloc de code, les diagrammes et les
tableurs se lisent de gauche à droite dans toutes les langues, et un tableau garde ses colonnes de gauche à droite
pour l'instant. Photon lit la direction et dispose de gauche à droite : le texte de droite à gauche sur la piste
native viendra après la 1.0.

### Changer de langue re-rend, cela ne recharge jamais

*Depuis **0.2.0-preview.27***  <!-- eq:since 0.2.0-preview.27 symbol="ICultureController" -->

`ICultureController` est la main de l'application sur la LANGUE, un service comme `IThemeController`,
résolu par nom d'interface, si bien qu'un composant qui offre un sélecteur n'apprend jamais quelle
cible a répondu. Il parle des **noms** BCP-47, jamais `CultureInfo` : le contrat traverse vers un
navigateur où ce type n'existe pas, et un nom est la seule monnaie que .NET, le web et les deux
plateformes mobiles partagent.

- **Web** : `setCulture` télécharge le catalogue de la culture seulement quand il n'est pas déjà en
  mémoire, en choisissant le fichier comme le SERVEUR le choisit (exact → parents → neutre ; la
  chaîne a été aplatie au build, la recherche reste donc plate), et les données de la culture de
  format depuis `/_equantic/culture/{name}.json` (*Depuis 0.2.0-preview.61*), les échange, et re-rend
  par le même ordonnanceur qu'utilise `SetState`. L'état survit ; seul le texte qui a changé est
  touché. Le changement survit aussi à la page : le contrôleur écrit le cookie de culture **propre** à
  ASP.NET, dans le format propre à ASP.NET, donc la requête suivante arrive déjà traduite.
- **Catalogues** : la page nomme les catalogues que le build a écrits, donc le passage à une langue
  sans catalogue propre va directement à son parent ou à `neutral.json`, sans aucune requête vouée à l'échec.
- **Server Actions** : chaque appel nomme la culture de sa page, dans les clés de query `culture` et
  `ui-culture` que lit le `QueryStringRequestCultureProvider` d'ASP.NET lui-même, avant le cookie et
  `Accept-Language`. Ainsi un handler répond en portugais à une page en `/pt-BR/pricing`, quelle que soit
  la préférence du navigateur, le `UseRequestLocalization` de l'app l'applique, et une culture que l'app
  ne prend pas en charge y est refusée, comme toute autre.
- **Natif** : `PhotonCultureController` réalise la même interface : les statiques du processus
  changent et la fenêtre se repeint.
- **`CultureSwitcher`** est la surface intégrée : un contrôle segmenté pour deux ou trois langues, un
  menu au-delà, qui allume l'option active par nom exact puis par la part de langue (une page servie
  en `pt-BR` doit allumer une entrée `pt`).

```csharp
new CultureSwitcher([
    new("en", "English"),
    new("pt-BR", "Português"),
    new("es", "Español"),
])
```

### Un spécificateur de format survit au voyage

*Depuis **0.2.0-preview.27***  <!-- eq:since 0.2.0-preview.27 symbol="FormatSubset" -->

`{0:C2}` écrit une fois en C# imprime **R$ 1.234,50** sur une page pt-BR et **1234,50 €** sur une page
es, le SSR et le client s'accordant caractère pour caractère, et un changement de culture reformate en
direct avec les chaînes. Le sous-ensemble D7 : `N`/`F`/`P`/`C`/`D`/`E` avec précision, les lettres
standard de date et d'heure, les gabarits personnalisés de chiffres et de date, et le `{0}` nu (qui
n'est PAS invariant en .NET, et qui ne l'est pas dans le navigateur non plus).

La preuve est la méthode : la fixture épinglée est **générée depuis du vrai .NET**
(`value.ToString(spec, culture)`, sept cultures choisies pour se contredire) et le runtime transpilé
doit la reproduire octet pour octet, une espace insécable comprise. Cette direction attrape chaque
divergence au build. `Intl` et .NET lisent des builds d'ICU différents et disposent un nombre selon
des tables différentes : `Intl` écrit les chiffres propres à ar-EG là où .NET écrit les ASCII, une
espace insécable là où le motif monétaire de .NET en a une normale, et deux chiffres pour `N` là où
.NET en lit trois sur ICU. Donc le navigateur dessine chaque nombre et chaque date depuis les
`NumberFormatInfo` et `DateTimeFormatInfo` propres à la culture, que le serveur envoie avec la page,
et `Intl` ne dispose qu'une culture vers laquelle on a basculé sans serveur à interroger
(*Depuis 0.2.0-preview.61*).

Ce qui ne peut pas s'accorder est refusé au build, jamais approché : **EQ2100** rejette l'alignement
et les spécificateurs hors sous-ensemble dans un gabarit resx ; **EQ2101** tient les placeholders de
chaque traduction face au resx neutre, donc une chaîne pt-BR qui demande `{2}` là où le neutre a
`{0}`/`{1}` fait échouer le build au lieu de lever pour les lectrices brésiliennes seules.

La portée, dite simplement : la promesse d'accord exact pour les CHAÎNES couvre les cultures que
l'application livre, et une culture négociée à l'exécution sans catalogue écrit dégrade vers les
chaînes neutres. Ses FORMATS sont ceux de la culture de la requête, quels que soient les catalogues
existants, écrits depuis les données que le serveur envoie, déterministes et jamais dépendants du
navigateur ; une page sans culture installée formate dans la culture invariante
(*Depuis 0.2.0-preview.61*).

### Deux cultures dans une fenêtre

*Depuis **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="class WindowCultureTests" src="tests/eQuantic.UI.Native.Engine.Tests" -->

La moitié web de cette histoire est une requête : une culture entre, le SSR et l'hydratation
s'accordent. Une fenêtre n'a pas de requête, donc un changement là-bas a trois articulations que le
web n'a jamais : la plateforme décide de la locale initiale, quelqu'un la copie sur les statiques de
.NET, et l'arbre doit se RECONSTRUIRE pour que le changement atteigne les pixels.

Un composant ne dit rien de tout cela. La section Language de l'exemple Studio est un
`CultureSwitcher` ordinaire, qui résout `ICultureController` depuis le contexte et ne nomme aucune
plateforme... la même classe que rend le navigateur. Appliquer une culture écrit les deux statiques
(la paire du D13 : les ressources et les formats sont des décisions séparées) et repeint la fenêtre,
donc le changement atterrit à la frame suivante avec chaque bit d'état de page intact.

Le chemin de capture d'écran le rend des deux façons, et c'est ce qui a clos le jalon : sans argument
la fenêtre montre la paire de la MACHINE (une interface en anglais avec des formats portugais, sur un
Mac réglé ainsi), et avec `--culture pt-BR` elle montre Marcado, Ativado, Planilha à côté de
R$ 1.234,50.

> Écrire l'exemple a trouvé le bug que les tests ne pouvaient pas : l'hôte n'enregistrait que le
> contrôleur concret, donc un composant demandant l'INTERFACE résolvait null et le sélecteur ne
> changeait rien. Deux enregistrements, une instance. Une capacité que personne ne résout dans une
> vraie fenêtre est une capacité qui ne fonctionne pas.

### Une nouvelle application naît localisée

*Depuis **0.2.0-preview.28***  <!-- eq:since 0.2.0-preview.28 symbol="CountedTimes" src="src/eQuantic.UI.Templates" -->

`dotnet new equantic-app` génère ce que cette page prêche : un `Resources/Strings.resx`
avec son satellite `pt-BR` et l'accesseur Designer ordinaire, un `CultureSwitcher` sur la page
d'accueil, et toute l'histoire en une ligne, `string.Format(Strings.CountedTimes, _count)`. Le
premier projet de qui développe répond en deux langues avant d'avoir écrit du code, et c'est le
moment le moins cher pour apprendre que les chaînes d'interface ne se codent jamais en dur. Voir
[Premiers pas](GettingStarted-fr) pour le scaffold complet.

### On dit à un crawler quelle URL est quelle langue

*Depuis **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="UseAlternateLinks" src="src/eQuantic.UI.Server" -->

Traduire un site et ne jamais déclarer le groupe de traduction, c'est ainsi qu'un site localisé se
classe en silence contre lui-même. Une seule politique pour toute l'application,
`options.UseAlternateLinks(AlternateUrls.PathPrefix(), "en", "pt-BR", "es")`, met tout l'ensemble
`rel="alternate" hreflang` plus `x-default` dans le head de chaque page, avec les règles de
réciprocité et d'URL absolue appliquées plutôt que laissées à l'application. Voir
[Intégration serveur](ServerIntegration-fr#hreflang-une-politique-pour-chaque-page).

### La langue voyage dans l'URL

*Depuis **0.2.0-preview.36***  <!-- eq:since 0.2.0-preview.36 symbol="UseCultureRoutes" src="src/eQuantic.UI.Server" -->

Un site public veut chaque traduction à sa propre adresse (`/pt-BR/pricing`) parce que c'est la seule
forme qu'un crawler indexe comme une traduction et qu'un lecteur peut partager. Une déclaration le
fait :

```csharp
builder.Services.AddUI(options => options
    .ScanAssembly(typeof(Program).Assembly)
    .UseCultureRoutes("en", "pt-BR", "es"));   // la première est servie sans préfixe
…
app.UseRequestLocalization();                  // le middleware propre à ASP.NET, déjà configuré
app.MapUI();
```

Rien là-dedans n'est de la machinerie propre au SDK. `UseCultureRoutes` remplit les
`RequestLocalizationOptions` de la plateforme depuis cette liste (culture par défaut, cultures prises
en charge, et le `RouteDataRequestCultureProvider` d'ASP.NET placé en premier), et enregistre une
contrainte de route `culture`, si bien que chaque page (une `[Page]` ou un `MapPage<T>`) est aussi
mappée à `/{culture:culture}/…`. À partir de là :

- **`/pt-BR/pricing` se rend en pt-BR**, et le segment bat le cookie et `Accept-Language` : une URL
  qui nomme une langue est une promesse sur ce que dit la page.
- **Chaque href interne porte la langue** : l'auteur écrit `/about` une fois et le serveur comme le
  navigateur émettent `/pt-BR/about` pendant que le lecteur est en portugais. Un `Link`, un `TextRun`
  qui lie et un lien Markdown de même (un run et un lien Markdown *depuis la 0.2.0-preview.60* : ils
  gardaient la destination telle qu'écrite), et chacun des internes est préchauffé au survol. Les URL
  absolues, celles relatives au protocole (`//cdn…`), les ancres et `mailto:` sont laissées
  tranquilles.
- **`/fr/pricing` est un 404**, pas de l'anglais sous une adresse française : la contrainte admet
  exactement les préfixes que vous avez nommés.
- **Un `/pricing` nu demandé en portugais** (le cookie qu'écrit `CultureSwitcher`, ou
  `Accept-Language`) est redirigé (302) vers `/pt-BR/pricing`, donc ce qui est vu, partagé et mis en
  favori nomme toujours sa langue. La culture par défaut garde ses URL nues.
- **Changer de langue est une navigation** : `CultureSwitcher` va à la même page à son autre adresse,
  par le routeur, sans rechargement.
- **`hreflang` et `x-default`** viennent de la même carte sans seconde déclaration, et un `canonical`
  qu'une page a écrit à la main est localisé en sortie, donc il ne pointe jamais un crawler vers la
  mauvaise traduction.

Une application qui configure le middleware avec la surcharge lambda
(`app.UseRequestLocalization(o => …)`) construit ses options en ligne et ne voit rien de la DI,
donnez-lui donc la même liste là avec `o.UseCultureRoutes("en", "pt-BR", "es")`.

## Encore de la conception (Track L, `docs/I18N-PLAN.md`)

Les satellites sous NativeAOT sont réglés : un harnais exécutable
(`scripts/verify-aot-satellites.sh`) publie un binaire natif contre la bibliothèque de composants et
refuse de passer à moins que en, pt-BR et es répondent tous avec la TRADUCTION, parce qu'un satellite
perdu ne plante pas, il répond silencieusement en anglais, donc la vérification compare aux
traductions attendues.

Encore devant nous : la découpe des catalogues par page, les formes plurielles au-delà de deux, et
`IHandleMetadata` qui se rejoue lors d'un changement de culture. Le RTL et la couverture de police
par écriture sont explicitement d'autres voies.
