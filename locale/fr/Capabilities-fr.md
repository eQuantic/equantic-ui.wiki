# Capacités de l'appareil

> 🌐 Cette page en : [English](Capabilities) · [Português](Capabilities-pt-BR) · [Español](Capabilities-es) · **Français** · [Deutsch](Capabilities-de)

Ce que la machine sait faire (caméra, localisation, photos, biométrie, le réseau) sous forme de
**services pris par constructeur**, réalisés par hôte. Un composant demande une capacité et
n'apprend jamais quelle cible a répondu.

```csharp
public sealed class ScanShell(ICamera? camera, ILocation? location) : StatefulComponent
{
    private async void LocateAsync()
    {
        if (location is null) return;             // cet hôte n'en a pas
        var here = await location.GetCurrentAsync();
    }
}
```

**Nullable, toujours.** Un hôte qui ne sait pas faire quelque chose n'enregistre rien, donc le
service se résout à `null` et l'application montre ce qu'elle sait déjà montrer. C'est la réponse du
framework partout : rapporter l'absence plutôt que de faire semblant avec un stub qui échoue plus
tard, à un pire moment.

| Capacité | Ce qu'elle répond | Depuis |
|---|---|---|
| `IPhotoLibrary` | `GetPermissionAsync()`, `PickImageAsync()`, une image que la personne a choisie | 0.2.0-preview.1 |
| `ICamera` | `StartPreviewAsync()` pour une `ICameraSession` : une texture en direct, et son `Capture()` pour une image fixe | 0.2.0-preview.1 |
| `ILocation` | `GetCurrentAsync()`, et `Subscribe(…)` pour le flux des changements | 0.2.0-preview.1 |
| `IBiometrics` | `IsAvailable`, `AuthenticateAsync(reason)` : Face ID / Touch ID / celui de la plateforme | 0.2.0-preview.1 |
| `IMotionSensor` | `Subscribe(…)` pour les relevés de mouvement de l'appareil | 0.2.0-preview.1 |
| `INetworkStatus` | `Current`, et `Subscribe(…)` : la joignabilité et ce qui la porte | 0.2.0-preview.1 |
| `ITextClipboard` | `ReadAsync()` / `Write(text)`, pour le bouton Copier propre à une page et ce par quoi un champ natif copie, coupe et colle. Chaque cible, téléphones compris | 0.2.0-preview.1 |
| `IThemeController` | La bascule clair/sombre. Voir [ServerIntegration](ServerIntegration-fr) | 0.2.0-preview.1 |
| `IAppStorage` / `ISecretStore` | Préférences et secrets durables. Voir [Stockage](Storage-fr) | **0.2.0-preview.10** |
| `IClock` | `Every(interval, onTick)` : le temps lui-même, comme quelque chose à quoi un composant peut s'abonner | **0.2.0-preview.31** |
| `IFrameTicker` | `OnFrame(tick)` : un callback avant chaque frame, avec son temps et le delta, pour ce qu'un style ne peut pas exprimer | **0.2.0-preview.46** |
| `IUiDispatcher` | `IsOnUiThread`, `Post(work)` : le thread depuis lequel on peut toucher à une UI, et le chemin pour y arriver | **0.2.0-preview.46** |
| `IConsent` | `State`, `Grant()`, `Deny()` : la réponse de la visiteuse au suivi non essentiel, le cookie dont dépend l'installeur GTM. Voir [Analytics](Analytics-fr) | **0.2.0-preview.46** |
| `IDeepLinks` | `Launch`, `Subscribe(onOpened)` : les URL AVEC lesquelles cette application est ouverte. Photon | **0.2.0-preview.47** |
| `IFileDialogs` | `PickFile`, `PickFiles`, `PickFolder`, `PickSavePath` : demander un fichier à une PERSONNE. Bureau | **0.2.0-preview.47** |
| `IWorkspace` | `Reveal(path)`, `OpenFile(path)` : remettre un FICHIER au système. Bureau | **0.2.0-preview.49** |
| `IUrlLauncher` | `OpenUrlAsync(url)`, `CanOpen(url)` : remettre un LIEN au système, selon les schémas que l'application ouvre. Photon, téléphones compris | **0.2.0-preview.64** |
| `IServerEvents` | `Subscribe(topic, onEvent, onRefused)`, `Connection`, `OnConnectionChanged(…)` : ce que le serveur publie sur un sujet typé, sur une connexion par page. Web. Voir [Événements serveur](ServerEvents-fr) | **0.2.0-preview.61** |
| `IPasskeys` | `IsAvailable`, `CreateAsync(options)`, `AuthenticateAsync(options)` : une passkey créée et utilisée avec le JSON Web Authentication de la relying party. Web. Voir [Passkeys](#passkeys) | **0.2.0-preview.65** |
| `IFilePicker` | `IsAvailable`, `PickFileAsync(filters)`, `PickFilesAsync(filters)` : demander à une PERSONNE des fichiers à lire ou à envoyer, rendus comme des `PickedFile`. Web et Windows. Voir [Choisir des fichiers](#choisir-des-fichiers) | **0.2.0-preview.66** |
| `IFileSaver` | `IsAvailable`, `SaveTextAsync(name, text)`, `SaveBytesAsync(name, content)` : offrir à une PERSONNE un fichier que la page a créé, pour qu'elle le garde. Web et bureau. Voir [Enregistrer un fichier que la page a créé](#enregistrer-un-fichier-que-la-page-a-créé) | **0.2.0-preview.68** |
| `IUploads` | `IsAvailable`, `Start(file, policy)` : envoyer un `PickedFile` au serveur de l'app elle-même sous une `UploadPolicy`, rendu comme un `Upload` à suivre, mettre en pause ou annuler. Web. Voir [Uploads](Uploads-fr) | **0.2.0-preview.66** |
| `IFrameHost` | `IsFramed`, `Post(kind, data)`, `Subscribe(onMessage)` : la page qui encadre celle-ci, entendue et prévenue seulement depuis les origines que l'app autorise, les seules qui peuvent encadrer les pages de l'app, avec ou sans Content-Security-Policy (`http` seulement sur le loopback hors de Development). Web. Voir [Composants](Components-fr) | **0.2.0-preview.76** |
| `IAppLifecycle` | `Current`, `Subscribe(onChanged)` : si l'application est au premier plan, en vue, hors de vue ou arrêtée. Toutes les cibles. Voir [Quand l'application quitte la vue](#quand-lapplication-quitte-la-vue) | **0.3.0-preview.1** |
| `IMaps` | `IsAvailable`, `SearchAsync(query)`, `ShowAsync(latitude, longitude, label)` : un lieu ouvert dans la carte de la personne, le lien composé par chaque shell. Photon. Voir [Un lieu dans la carte de la personne](#un-lieu-dans-la-carte-de-la-personne) | **0.3.0-preview.2** |

*Depuis **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="interface IClock" src="src/eQuantic.UI.Primitives" -->

### Le thread depuis lequel on peut toucher à une UI

*Depuis **0.2.0-preview.46***  <!-- eq:since 0.2.0-preview.46 symbol="interface IUiDispatcher" src="src/eQuantic.UI.Primitives" -->

Un écran est construit, mis en page et dessiné sur UN seul thread : le thread principal de la
plateforme sur chaque cible native, et le seul thread qui existe dans un navigateur. Tout le reste
de ce que fait une application se passe ailleurs : un scanner qui parcourt un disque, un
téléchargement, une lecture en base de données. Quand l'un d'eux se termine il veut montrer ce qu'il
a trouvé, et `SetState` est le moyen.

Les champs d'un composant modifiés depuis un autre thread, pendant que le thread de rendu lit ce
même arbre, sont une course de données sans message d'erreur : une frame dessinée à partir d'un état
à moitié ancien, une collection énumérée pendant qu'elle grandit, un plantage qui se reproduit une
fois par semaine.

**Rien à activer.** `SetState` demande d'abord à `IUiDispatcher`. Hors du thread d'UI, la mutation
entière est mise en file et s'exécute au début de la frame suivante, avant que quoi que ce soit ne
soit construit ; sur lui, en ligne. Là où il n'y a pas d'autre thread il n'y
a rien à transférer, et la réponse honnête est que la capacité se déclare déjà sur le thread d'UI :
le navigateur a un seul thread, et un serveur rend une requête sur le thread qui l'a demandée.

**Et la ligne qu'il ne franchit pas.** Le dispatcher rend sûr l'état qui voyage à travers
`SetState`. L'état partagé qu'un thread de travail touche EN DEHORS de lui reste à l'application de
le protéger : un modèle que l'application élague sur un thread d'arrière-plan, une collection à
laquelle une tâche ajoute. Une application qui lirait cette capacité comme "le threading est réglé
maintenant" et supprimerait sa propre garde supprimerait la seule chose qui se tient entre la passe
de rendu et un arbre qu'on modifie sous elle. Ce que le dispatcher donne bien à cette garde, c'est
une garantie qui vaut la peine : le `SetState` qui LÈVE un drapeau s'exécute en ligne quand il vient
du thread d'UI, donc le drapeau est déjà levé avant que le travail ne commence.

### L'horloge des frames

*Depuis **0.2.0-preview.46***  <!-- eq:since 0.2.0-preview.46 symbol="interface IFrameTicker" src="src/eQuantic.UI.Primitives" -->

`IClock` est délibérément périodique (des centaines de millisecondes et plus), et sa propre limite
dit pourquoi l'animation par frame n'a pas été offerte à travers lui. `IFrameTicker` est cet autre
contrat : un callback avant chaque frame, qui porte le temps de la frame et le delta depuis la
dernière de l'abonné, sur le thread d'UI et avant que l'arbre ne soit construit, si bien qu'un
`SetState` dans un tick est ce que cette frame même dessine.

```csharp
protected override void OnMount() =>
    _ticking = Ticker.OnFrame(tick => SetState(() => _phase += tick.DeltaMs / 1000f));

protected override void OnUnmount() => _ticking?.Dispose();
```

Un abonnement MAINTIENT LE FLUX DES FRAMES, ce qui est le but et aussi le coût : libérez-le quand le
mouvement s'arrête. Sur un serveur il n'y a pas de frames, donc s'abonner réussit et ne se déclenche
jamais.

**La plupart des mouvements n'ont besoin de rien de tout cela.** Un changement de style glisse tout
seul (voir [Photon](Photon-fr#un-mouvement-qui-veut-dire-ce-quil-dit)) ; le ticker est pour ce
qu'un style ne peut pas exprimer : de la physique, une simulation, une géométrie recalculée à chaque
frame à partir de données qui ne s'arrêtent jamais.

#### Le temps d'un tick

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="record struct FrameTick(double TimeMs" src="src/eQuantic.UI.Primitives" -->

`tick.TimeMs` est l'horloge des frames de l'hôte, un `double` de millisecondes, aussi précise après des jours que dans la
première minute. Chaque hôte la démarre à un moment qui lui est propre, un composant lit donc la différence entre deux
ticks : gardez le temps en `double` et réduisez la différence.

### Quand l'application quitte la vue

*Depuis **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="interface IAppLifecycle" src="src/eQuantic.UI.Primitives" -->

`IAppLifecycle` dit où en est l'application pour la personne qui l'utilise, et chacun de ses
changements. Son `Current` est un `AppLifecycleState`, les cinq états du `WidgetsBindingObserver` de
Flutter, dans l'ordre de Flutter :

- `Resumed` : en vue, au premier plan et recevant la saisie.
- `Inactive` : en vue, sans le focus. Une autre fenêtre l'a, ou une invite est au-dessus de
  l'application.
- `Hidden` : hors de vue. La fenêtre est réduite ou l'onglet est en arrière-plan.
- `Paused` : arrêtée en arrière-plan, où un téléphone peut terminer le processus sans autre avis.
- `Detached` : aucune vue, avant que la première s'affiche et après que la dernière se ferme.

Un changement passe par chaque état entre celui où était l'application et celui où elle est : une
fenêtre réduite alors qu'elle avait le focus est entendue comme `Inactive`, puis `Hidden`, et revient
comme `Inactive`, puis `Resumed`. Un composant agit donc sur le seul état qui l'intéresse. Une
horloge que personne ne voit s'arrête à `Hidden` et repart en vue :

```csharp
public sealed class LiveCounter(IClock clock, IAppLifecycle lifecycle) : StatefulComponent
{
    private IDisposable? _tick;
    private IDisposable? _watch;
    private int _seconds;

    protected override void OnMount()
    {
        _watch = lifecycle.Subscribe(state =>
        {
            if (state == AppLifecycleState.Hidden) Stop();
            else if (InView(state) && _tick is null) Start();
        });
        if (InView(lifecycle.Current)) Start();
    }

    protected override void OnUnmount()
    {
        _watch?.Dispose();
        Stop();
    }

    private static bool InView(AppLifecycleState state) =>
        state is AppLifecycleState.Resumed or AppLifecycleState.Inactive;

    private void Start() => _tick = clock.Every(TimeSpan.FromSeconds(1), () => SetState(() => _seconds++));

    private void Stop()
    {
        _tick?.Dispose();
        _tick = null;
    }

    public override VisualNode Build(ComponentContext context) => Text($"{_seconds}s in view");
}
```

Chaque cible lit l'état à partir de ses propres faits. Le web lit la visibilité de la page, le focus
de la fenêtre, la page gelée ou gardée dans le cache de navigation, et son déchargement. Windows lit
la fenêtre affichée, réduite, activée et détruite. Android lit l'activité démarrée, reprise, mise en
pause, arrêtée et détruite. Le rendu serveur répond `Resumed` et n'entend rien, car le balisage est
rendu pour être vu.

Un pas au-delà de Flutter : une application qui démarre hors de vue entre dans l'état où elle est.
Flutter monte depuis `detached` et dit `resumed` d'abord, et un composant qui commence son travail à
`resumed` le commencerait pour un écran que personne n'a vu.

L'écran `/clock` de l'exemple du dashboard ne compte que les secondes où la page était en vue.

### Le Mac et l'iPhone le signalent aussi

*Depuis **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="class AppleSceneLifecycle" src="src/eQuantic.UI.Native.Shell.Apple" -->

Rien à écrire : sur un Mac et sur un iPhone, `IAppLifecycle` se résout comme partout ailleurs, et le
`LiveCounter` ci-dessus arrête son horloge sous une fenêtre réduite et dans l'arrière-plan d'un
téléphone. Chaque shell lit ce que dit sa plateforme.

**Sur le Mac**, quatre faits lus ensemble : l'application active ou non, masquée (⌘H) ou non, la fenêtre
réduite ou non, et la fenêtre recouverte par une autre ou non. La fenêtre est `Hidden` tant qu'elle est
réduite, que l'application est masquée ou que la fenêtre est recouverte, même avec l'application
active, puisqu'une horloge que personne ne voit doit s'arrêter. Elle est `Resumed` tant que
l'application est active et la fenêtre en vue, et `Inactive` en vue sans le focus : une autre
application au premier plan, ou à côté. Fermer la fenêtre ou quitter est `Detached`, et rien n'est dit
ensuite.

**Sur l'iPhone**, les callbacks de la scène. Une scène qui devient active est `Resumed`. Celle qui est
sur le point de perdre le focus (un appel, le sélecteur d'apps, le chemin vers l'écran d'accueil) est
`Inactive`, celle qui passe à l'arrière-plan est `Paused`, entendue en passant par `Hidden`, et celle
qui revient est `Inactive` jusqu'à ce qu'elle soit de nouveau active. Renvoyée à l'écran d'accueil puis
rouverte, l'application est entendue `Inactive`, `Hidden`, `Paused`, puis `Hidden`, `Inactive`,
`Resumed`. Le système peut mettre fin à une scène à l'arrière-plan et en connecter une autre quand la
personne revient, et seule la scène la plus récente parle : la fin de l'ancienne n'est jamais entendue
comme l'application qui s'arrête sous un écran au premier plan.

### Un lien vers l'intérieur de l'application

*Depuis **0.2.0-preview.47***  <!-- eq:since 0.2.0-preview.47 symbol="interface IDeepLinks" src="src/eQuantic.UI.Primitives" -->

Le `acme://activate?key=…` d'un e-mail de licence, un lien de retour depuis une connexion dans le
navigateur, une collègue qui colle un lien vers un écran. Déclarer le schéma, c'est
`builder.Bundle.UrlScheme("acme")` (voir
[Photon](Photon-fr#dire-ce-que-le-système-lit-de-votre-app)) ; `IDeepLinks`, c'est l'application
qui LIT ce avec quoi elle a été ouverte. Sans les deux moitiés un lien profond ouvre l'application à
sa porte d'entrée et laisse tomber ce qu'il portait, ce qui pour la personne qui a cliqué ressemble
exactement à un lien cassé.

```csharp
protected override void OnMount()
{
    if (Links.Launch is { } opened) Activate(opened);   // ce qui a DÉMARRÉ cette application
    _link = Links.Subscribe(Activate);                  // et chacun à partir de maintenant
}

protected override void OnUnmount() => _link?.Dispose();
```

**Faites les deux, et voici pourquoi.** `Launch` n'est pas lisible dans un constructeur sur macOS,
mesuré plutôt que supposé. L'URL de lancement arrive comme un AppleEvent, les AppleEvents sont
livrés PAR la run loop, et la run loop démarre après la construction du premier arbre, donc un
lancement à froid atteint un ABONNÉ et trouve la propriété encore nulle un instant plus tôt.
L'abonnement est ce qui attrape un lancement à froid ; la propriété sert à demander plus tard, sur
un écran construit après. Une application qui fait les deux a raison partout.

`Launch` n'est pas rejoué à un abonné, donc une application qui fait les deux agit une seule fois.
Une URL que l'application ne RECONNAÎT pas est livrée quand même : décider de ce que signifie un
hôte inconnu revient à l'application, et l'avaler reviendrait à décider à sa place sans laisser de
trace. Une chaîne qui n'est pas une URL est écartée.

**Sur un téléphone** (*Depuis 0.2.0-preview.63*) les deux mêmes lignes fonctionnent, et le même
`builder.Bundle.UrlScheme("acme")` est toute la déclaration : le build écrit le type d'URL qu'un
iPhone lit et le filtre de liens qu'Android compare, et personne n'ouvre un `Info.plist` ni un
manifeste.

- Un téléphone remet le lien AVEC le lancement, donc là `Launch` est déjà renseigné quand le premier
  arbre est construit, et il est exact : une application ouverte depuis son icône répond `null`, et
  un lien touché une heure plus tard est entendu par un abonné et ne devient pas cette valeur.
- Un lien ouvert pendant que l'application tourne atteint l'application en cours d'exécution. Sur
  Android une application qui déclare un schéma est une tâche unique, donc le système lui remet le
  lien au lieu de démarrer une seconde copie par-dessus, et seul un lien sur un schéma que
  l'application a déclaré est livré, quel que soit celui qui l'a envoyé.
- Ce sont les schémas propres à l'application. Un lien `https` qui ouvre l'application sans poser de
  question (Universal Links, App Links) a aussi besoin de la parole du site, et
  [n'est pas encore là](https://github.com/eQuantic/equantic-ui/issues/873).

Photon seulement : sur le web un lien profond est la barre d'adresse, et le routeur en est déjà le
propriétaire.

### Choisir des fichiers

*Depuis **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="interface IFilePicker" src="src/eQuantic.UI.Primitives" -->

`IFilePicker` demande à une personne des fichiers à lire ou à envoyer, et un `DropTarget` reçoit
ceux qu'on dépose sur une zone. Les deux répondent avec `PickedFile` : un nom, un type MIME, une
taille et le contenu, **jamais un chemin**. Un navigateur remet à la page le contenu et non
l'endroit où il se trouve, et le sélecteur d'un téléphone répond avec une adresse à portée limitée,
donc un chemin est une promesse que seul un ordinateur de bureau peut tenir. Quand le chemin EST ce
qui compte, ouvrir un document pour le modifier sur place, la porte est
l'[`IFileDialogs`](#demander-un-fichier-à-une-personne) du bureau.

```csharp
public sealed class ImportCard(IFilePicker? picker) : StatefulComponent
{
    private static readonly FileFilter[] Sheets = [new FileFilter("Spreadsheets", "csv")];
    private bool _over;
    private string _status = "Nothing imported yet";

    public override VisualNode Build(ComponentContext context) =>
        DropTarget(
            Column(gap: Space.S3, children: [
                Text(_over ? "Release to import" : _status, TypeRole.BodyM),
                Button("Choose a file", onPressed: Choose),
            ]),
            onDropped: files => _ = Import(files[0]),
            onDragOverChanged: over => SetState(() => _over = over));

    private async void Choose()
    {
        if (picker is not null && await picker.PickFileAsync(Sheets) is { } file)
            await Import(file);
    }

    private async Task Import(PickedFile file)
    {
        var text = await file.ReadAllTextAsync();
        SetState(() => _status = $"{file.Name}: {text.Split('\n').Length} rows");
    }
}
```

Demandez depuis un gestionnaire d'appui. Un navigateur n'ouvre son sélecteur qu'en réponse à un
geste de la personne, donc un appel depuis un minuteur, ou après avoir attendu autre chose, est
refusé, et la réponse est la même qu'une annulation : `null` de `PickFileAsync`, une liste vide de
`PickFilesAsync`.

Les filtres sont ce que le sélecteur propose d'abord, et un navigateur laisse la personne les
élargir, donc vérifiez ce qui arrive là où c'est reçu. Choisir un fichier n'en lit rien :
`ReadAllBytesAsync` et `ReadAllTextAsync` (UTF-8) lisent tout le contenu, ce qui convient à un
fichier assez petit pour être tenu en entier, un tableur à importer ou une image à prévisualiser.

Un `DropTarget` est transparent pour la mise en page : l'enfant est la zone et dessine tout, et
`onDragOverChanged` indique quand des fichiers sont portés au-dessus d'elle, pour que la zone invite
au dépôt. Seuls les fichiers comptent, et une zone désactivée (`enabled: false`) refuse le dépôt au
lieu de le laisser tomber sur ce qui est derrière. Dès qu'une page a montré une zone de dépôt, un
fichier lâché hors de toute zone est refusé au lieu d'être ouvert par-dessus la page. Déposer est un
geste du pointeur, alors gardez un bouton à côté de la zone : c'est lui qu'atteignent un clavier et
un lecteur d'écran.

Pour envoyer ce qui a été choisi au serveur de l'app elle-même, en parties qu'il peut reprendre, voir
[Uploads](Uploads-fr) : le composant `FileUpload` est la zone, le bouton et la progression en un.

Web et Windows (*Depuis 0.2.0-preview.80*). macOS suit dans [#1216](https://github.com/eQuantic/equantic-ui/issues/1216) et les téléphones dans
[#782](https://github.com/eQuantic/equantic-ui/issues/782) : d'ici là le sélecteur s'y résout en `null`, et une zone de dépôt dessine son enfant
et ne reçoit rien.

### Enregistrer un fichier que la page a créé

*Depuis **0.2.0-preview.68***  <!-- eq:since 0.2.0-preview.68 symbol="interface IFileSaver" src="src/eQuantic.UI.Primitives" -->

`IFileSaver` est l'autre sens : un fichier que la page a CRÉÉ, remis à la personne pour qu'elle le
garde. Des codes de récupération montrés une fois, un rapport exporté d'un tableau, un dessin : le
contenu n'existe que dans la page, donc aucune adresse ne pourrait le servir ensuite. La page donne un
nom et le contenu, en texte ou en octets, et chaque cible fait ce qu'enregistrer veut dire chez elle.

```csharp
public sealed class RecoveryCodes(IFileSaver? saver, ITextClipboard? clipboard) : StatefulComponent
{
    private const string Codes = "7KQ2-M9XD\nP4TN-8WCE\nH6JB-2RZF\n";
    private string _said = "";

    public override VisualNode Build(ComponentContext context) =>
        Column(gap: Space.S3, children: [
            Text(Codes, TypeRole.BodyL),
            Row(gap: Space.S3, children: [
                Button("Download .txt", onPressed: () => _ = Download()),
                Button("Copy all", Variant.Outline, onPressed: () => clipboard?.Write(Codes)),
            ]),
            Text(_said, TypeRole.BodyM),
        ]);

    private async Task Download()
    {
        if (saver is null) return;
        var outcome = await saver.SaveTextAsync("recovery-codes.txt", Codes);
        SetState(() => _said = outcome == FileSaveOutcome.Cancelled ? "Nothing was saved." : "Saved.");
    }
}
```

- **Le navigateur** le télécharge : le contenu devient un fichier de ce nom, enregistré comme le
  navigateur enregistre chaque téléchargement. Offrez-le depuis un handler de pression, avant
  d'attendre quoi que ce soit d'autre : un navigateur décide de ce qu'un clic peut faire d'après le
  geste encore en cours.
- **Un bureau** (macOS, Windows) ouvre son panneau d'enregistrement sur le nom, filtré sur son
  extension, et écrit le fichier là où la personne a choisi.
- **Le type de média** vient du nom : `codes.txt` est `text/plain`, `report.csv` est `text/csv`, et
  un type que le SDK ne connaît pas est des octets. Passez `mimeType` seulement pour dire ce que le
  nom ne dit pas.

La réponse est un `FileSaveOutcome`, ce que la cible sait vraiment : `Saved` quand le fichier a été
écrit là où la personne a choisi, `Cancelled` quand la personne a fermé le panneau, et `Offered` de la
part du navigateur, qui ne dit pas à la page où est allé un téléchargement ni si la personne l'a gardé.

Les téléphones enregistrent par leur sélecteur d'export, que réalise [#782](https://github.com/eQuantic/equantic-ui/issues/782). D'ici là aucun shell de
téléphone n'en enregistre, donc un composant qui l'exige échoue avec la phrase qui nomme la capacité,
et celui qui prend `IFileSaver?` reçoit `null`. Un rendu sur le serveur n'a personne à qui offrir un
fichier, donc un appel y lève une exception avec cette raison
([Le rendu sur le serveur](#le-rendu-sur-le-serveur)).

### Demander un fichier à une personne

*Depuis **0.2.0-preview.47***  <!-- eq:since 0.2.0-preview.47 symbol="interface IFileDialogs" src="src/eQuantic.UI.Primitives" -->

La seule façon dont une application en bac à sable touche à quoi que ce soit qu'on ne lui a pas
donné, et la raison pour laquelle `PhotonEntitlements.UserSelectedFiles` existe.

```csharp
var folder = await Dialogs.PickFolder("Choose a folder to scan");
var report = await Dialogs.PickSavePath("report.csv",
    filters: [new FileFilter("Spreadsheets", "csv")]);
```

Null signifie que la personne a ANNULÉ, ce qui est une réponse ordinaire et non une exception :
quelqu'un qui ferme un dialogue n'a échoué à rien, et une application qui doit intercepter pour le
savoir est une application qui oubliera de le faire. `PickFiles` répond par une liste vide pour la
même raison : un appelant sur le point de boucler ne devrait pas avoir à demander deux fois.

Appelez depuis n'importe où. Les panneaux sont modaux et réservés au thread principal, et la
réalisation passe elle-même par `IUiDispatcher`, parce qu'un panneau ouvert depuis un thread de
travail ne s'ouvre pas du tout : il n'apparaît tout simplement jamais, sans rien dans le journal.

**Un chemin vaut pour CETTE EXÉCUTION.** Dans une application en bac à sable, l'autorisation qu'une
personne a accordée en choisissant un fichier ne survit pas à une relance ; il faut pour cela un
signet à portée de sécurité (security-scoped bookmark), qui est une autre monnaie et n'est pas
encore offert. Une application qui stocke le chemin et le lit au lancement suivant est refusée sans
explication. Bureau seulement : le sélecteur d'un téléphone répond par une URL à portée et non par
un chemin.

### Remettre un fichier au système

*Depuis **0.2.0-preview.49***  <!-- eq:since 0.2.0-preview.49 symbol="interface IWorkspace" src="src/eQuantic.UI.Primitives" -->

L'autre moitié de `IFileDialogs` : celui-là demande un chemin à une personne, celui-ci remet un
chemin au système. Ce que fait un scanner de disque après avoir trouvé le coupable, ce que fait une
application avec le rapport qu'elle vient d'écrire et que la personne veut dans son tableur.

```csharp
Workspace.Reveal(folder);                    // montrer où il EST, sélectionné, sans l'ouvrir
Workspace.OpenFile(reportPath);              // le remettre à ce qui possède ce genre de fichier
```

Chacun répond si le système l'a pris. `false` est une réponse ordinaire et non une exception : un
chemin peut disparaître entre un scan et un clic. La ligne, c'est QUI s'est trompé : le système qui
décline quelque chose qu'on aurait pu lui demander, c'est `false` ; un chemin relatif, qu'on n'aurait
pu remettre à aucun système, c'est l'erreur de l'appelant et cela lève. `Reveal` montre un fichier ou
un dossier sélectionné dans l'explorateur de fichiers sans l'ouvrir ; `OpenFile` prend un FICHIER et
le remet à ce qui possède son genre. Bureau seulement, pour la même raison que les dialogues : un
téléphone a une feuille de partage et un fournisseur de documents, qui ne sont pas cela.

### Ouvrir un lien

*Depuis **0.2.0-preview.64***  <!-- eq:since 0.2.0-preview.64 symbol="interface IUrlLauncher" src="src/eQuantic.UI.Primitives" -->

Un lien est remis au système de la même façon sur un bureau et sur un téléphone : un écran de
réglages avec un lien vers sa propre page de confidentialité, un bouton "Contacter le support",
l'adresse d'une boutique ouverte dans la carte de la personne.

```csharp
await Links.OpenUrlAsync(new Uri("https://acme.example/privacy"));   // un navigateur
await Links.OpenUrlAsync(new Uri("mailto:support@acme.example"));    // l'app de messagerie, une fois que Program.cs ouvre mailto
if (Links.CanOpen(acmeLink)) …                                       // une QUESTION : pas de dialogue, pas d'effet de bord
```

Chacun répond si le système l'a pris, et `false` est une réponse ordinaire : un schéma peut n'avoir
rien derrière lui sur cette machine. Une URL relative, qu'on n'aurait pu remettre à aucun système,
c'est l'erreur de l'appelant et cela lève. Ouvrir est asynchrone parce qu'un iPhone dit s'il a ouvert
le lien dans un callback, plus tard ; un bureau et Android répondent tout de suite, et la tâche est
déjà terminée.

Chaque shell de Photon le réalise. Le navigateur n'en enregistre aucun : là, un lien est une ancre,
et le navigateur l'achemine déjà. C'est un contrat à part, distinct d'`IWorkspace`, parce qu'un
contrat qui montre aussi un fichier dans un explorateur de fichiers est un contrat qu'un téléphone ne
pourrait jamais enregistrer.

#### Quels liens il ouvre

*Depuis **0.2.0-preview.50***  <!-- eq:since 0.2.0-preview.50 symbol="class OpenUrlPolicy" src="src/eQuantic.UI.Primitives" -->

**Une URL est remise par schéma, et seulement par les schémas que votre application ouvre.**
Remettre une URL au système d'exploitation la remet à ce qui revendique son schéma : `https` atteint
un navigateur, ce que veut dire "ouvrir ce lien" ; `file` lance ce que le chemin nomme ; d'autres
schémas ouvrent des sessions ou exécutent l'application qui les a enregistrés. Un lien arrivé dans
du contenu (un élément de flux, une valeur renvoyée par un serveur) ne doit jamais pouvoir choisir
parmi ceux-là, donc chaque réalisation consulte une `OpenUrlPolicy` avant la plateforme. Par défaut
elle remet `http`, `https` et chaque schéma auquel l'application a déclaré répondre avec
`builder.Bundle.UrlScheme(…)` : le SDK les connaît, donc personne ne les dit deux fois. Tout le
reste est une ligne dans `Program.cs` :

```csharp
builder.Workspace.OpensMail();                          // mailto:, un bouton "Contacter le support"
builder.Workspace.OpensPhone().OpensMessages();         // tel:, sms:
builder.Workspace.Opens("x-apple.systempreferences");   // celui d'une autre application, ou du système, par son nom
```

Une URL refusée répond `false`, exactement comme le fait le système pour un schéma que rien ne
revendique, et la réalisation journalise le schéma et la seule ligne qui l'ouvrirait. Ce n'est pas
une exception, parce que la politique existe pour les URL que l'application n'a pas écrites, et un
lien hostile doit être quelque chose qu'un gestionnaire de clic peut remettre sans `try/catch`.
`CanOpen` applique la même politique, donc un bouton qui en dépend disparaît exactement pour les
liens que `OpenUrlAsync` refuserait. `file` ne peut pas être activé : un fichier a des portes typées,
`OpenFile` et `Reveal`, qui vérifient que le chemin existe et ne lancent jamais un dossier. Une
application qui a ses propres règles enregistre sa propre `OpenUrlPolicy` avant `Build()`, et celle
du builder s'efface.

#### Sur un téléphone

Un téléphone ne répond `CanOpen` que pour les schémas sur lesquels le manifeste de l'application dit
qu'elle peut l'interroger : `LSApplicationQueriesSchemes` sur iOS, et `queries` à partir d'Android 11,
où une application qui n'en liste aucun s'entend dire que rien n'ouvre même un lien `https`. Le build
écrit les deux à partir des mêmes lignes `builder.Workspace.Opens…` dont la politique est faite (avec
les deux schémas du web sur Android), donc la question dit la vérité et personne n'ouvre un
`Info.plist` ni un manifeste. C'est aussi pourquoi un schéma ouvert là est une constante : un schéma
construit à l'exécution n'atteint pas un manifeste écrit au moment du build, et le build s'arrête à
cette ligne ([`EQ3007`](Diagnostics)). Une application qui enregistre sa propre `OpenUrlPolicy`
voit ses lignes `Allowing(…)` lues de la même façon.

Ce que chacun ouvre :

- `tel:` le composeur du téléphone, avec le numéro dedans. C'est la personne qui passe l'appel.
- `sms:` l'app de messages, et `mailto:` l'app de messagerie.
- Un lieu, comme lien de carte : `https://maps.apple.com/?q=…` ouvre Plans sur un iPhone, et
  `geo:0,0?q=…` (avec `Opens("geo")`) l'app de cartes sur Android. Un appel ouvre un lieu sur
  tous les systèmes : [un lieu dans la carte de la personne](#un-lieu-dans-la-carte-de-la-personne).

Le simulateur iOS n'a ni l'app Téléphone ni Mail, donc là `tel:` et `mailto:` répondent `false`.

#### Un lieu dans la carte de la personne

*Depuis **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="interface IMaps" src="src/eQuantic.UI.Primitives" -->

L'adresse d'une boutique ou un point de rendez-vous s'ouvre dans la carte de la personne en un
appel, et chaque shell compose le lien auquel répond la carte de son système : `maps.apple.com` sur un
Mac et un iPhone, `geo:` sur Android, `bingmaps:` sur Windows. L'application dit le lieu et n'apprend
jamais quel lien veut chaque système.

```csharp
await Maps.SearchAsync("Praça do Comércio, Lisboa");        // la carte le cherche
await Maps.ShowAsync(38.7077, -9.1365, "Café da Baixa");    // un point, nommé
if (Maps.IsAvailable) …                                     // une QUESTION : rien ne s'ouvre
```

Chacun répond si le système l'a pris. Là où l'application de cartes du système manque, comme sur un
Windows sans Cartes ou un Android sans application de cartes, le même lieu s'ouvre sur la page web d'une
carte (Bing Maps sous Windows, Google Maps sous Android), et `false` signifie que rien sur l'appareil
n'ouvre ni l'un ni l'autre. Une recherche vide et des coordonnées qui ne sont pas un point de la Terre
sont l'erreur de l'appelant et lèvent une exception. Les coordonnées s'écrivent avec un point pour les
décimales, quelle que soit la culture de la personne.

Rien n'est déclaré dans `Program.cs`. L'`OpenUrlPolicy` de l'application juge les liens que
l'application remet, qui peuvent venir du contenu, et ceux-ci, le shell les compose à partir du lieu :
la politique n'est donc pas consultée. Sur Android le build inscrit `geo` dans les `queries` de toute
application, pour que `IsAvailable` dise vrai.

Chaque shell Photon enregistre `IMaps`. Le navigateur en enregistre un indisponible, pour qu'une page qui le reçoit
s'y construise et montre son propre lien vers la page web d'une carte.

### Passkeys

*Depuis **0.2.0-preview.65***  <!-- eq:since 0.2.0-preview.65 symbol="interface IPasskeys" src="src/eQuantic.UI.Primitives" -->

Une passkey est une paire de clés que l'appareil garde pour une relying party : créée une fois, puis
utilisée pour signer le défi de cette relying party, afin qu'une personne se connecte avec le verrou
de l'appareil lui-même et sans mot de passe. `IPasskeys` en crée une et signe avec. La relying party,
votre serveur, écrit les options et vérifie la réponse.

```csharp
[Page("/sign-in")]
public sealed class SignInPage(IPasskeys? passkeys = null) : StatefulComponent
{
    private string? _options;
    private string _said = "";

    // Demandées à l'ouverture de l'écran, pour que l'appui lance la cérémonie aussitôt.
    protected override void OnMount() => _ = Prepare();

    [ServerAction]
    public Task<string> BeginSignIn() => RelyingParty.RequestOptionsAsync();   // votre bibliothèque Web Authentication

    [ServerAction]
    public Task<bool> FinishSignIn(string credential) => RelyingParty.VerifyAsync(credential);

    private async Task Prepare()
    {
        if (passkeys is not { IsAvailable: true }) return;
        var options = await BeginSignIn();
        SetState(() => _options = options);
    }

    private async Task SignIn()
    {
        if (passkeys is null || _options is not { } options) return;
        var result = await passkeys.AuthenticateAsync(options);   // la première chose que fait l'appui
        var signedIn = result.Outcome == PasskeyOutcome.Succeeded && await FinishSignIn(result.Credential!);
        var next = await BeginSignIn();
        SetState(() =>
        {
            _said = signedIn ? "Welcome back." : "Not signed in.";
            _options = next;
        });
    }

    public override VisualNode Build(ComponentContext context) =>
        Column(gap: Space.S3, children: [
            Button("Sign in with a passkey", onPressed: () => _ = SignIn()),
            Text(_said, TypeRole.BodyM),
        ]);
}
```

**Le JSON de la relying party, à l'aller et au retour.** Les options sont le JSON Web Authentication
du W3C qu'écrit la bibliothèque de votre serveur (fido2-net-lib en .NET, SimpleWebAuthn, py_webauthn),
seul ou sous un membre `publicKey`, et `Credential` est le JSON qu'elle vérifie
(`RegistrationResponseJSON` pour `CreateAsync`, `AuthenticationResponseJSON` pour `AuthenticateAsync`).
Le composant ne fait que passer le texte dans les deux sens, et ne croise jamais un champ, une chaîne
base64url ni un `ArrayBuffer`.

**Demandez les options à l'ouverture de l'écran.** Safari n'exécute une cérémonie que dans le geste de
la personne, et une server action attendue entre l'appui et l'appel peut l'épuiser. Safari refuse
alors comme il refuse une personne qui a renoncé, et la page lit `Cancelled`. Demandez-les à
l'ouverture de l'écran, lancez la cérémonie en premier dans l'appui, et redemandez-les après chaque
cérémonie, car un défi ne vaut que pour une seule. Et il ne vaut qu'un temps : un écran qui garde ses
options pendant qu'il reste inactif les renouvelle sur une horloge (`IClock`), dans la durée de vie que
sa relying party donne à un défi, et ne lance aucune cérémonie avec des options plus anciennes, car le
serveur refuserait la réponse et une passkey créée pour elle resterait sur l'appareil sans que rien ne
l'enregistre. La page `/passkeys` du sample du dashboard fait les deux.

| Issue | Ce qui s'est passé |
|---|---|
| `Succeeded` | `Credential` porte le JSON que le serveur vérifie |
| `Cancelled` | La personne a renoncé, ou la cérémonie a expiré (Web Authentication signale les deux de la même façon, exprès), ou dans Safari un geste épuisé |
| `AlreadyRegistered` | Une création que l'appareil a refusée parce qu'il garde une passkey que les options excluaient : laissez la personne se connecter avec |
| `Failed` | Tout autre refus : des options qui ne sont pas le JSON, une relying party qui ne correspond pas à l'adresse de la page |
| `Unavailable` | Cet hôte ne peut pas exécuter de cérémonie. C'est le zéro de l'issue, donc un résultat que personne n'a rempli ne se lit jamais comme une connexion |

Un cancellation token passé à l'un ou l'autre appel interrompt la cérémonie, qui répond alors
`Cancelled`.

**Où cela s'exécute.** Dans le navigateur, dans un contexte sécurisé : une page https, ou localhost
pendant le développement. En dehors, `IsAvailable` vaut `false`. Le rendu sur le serveur en reçoit une
absente, et les shells natifs aucune pour l'instant : Apple, Android et Windows la réalisent dans
[#1018](https://github.com/eQuantic/equantic-ui/issues/1018),
[#1019](https://github.com/eQuantic/equantic-ui/issues/1019) et
[#1020](https://github.com/eQuantic/equantic-ui/issues/1020).

**Vérifier revient au serveur.** L'appareil crée et signe, et rien dans le SDK ne contrôle une
signature ni une attestation. La page `/passkeys` du sample du dashboard montre l'aller et le retour
avec une relying party qui vérifie seulement que son défi est revenu, et le dit sur la page même.

#### Sous Windows

*Depuis **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class WindowsPasskeys" src="src/eQuantic.UI.Native.Shell.Windows" -->

Une app Photon sous Windows crée et utilise une passkey à travers l'invite que dessine le système,
qui atteint Windows Hello, une clé de sécurité et un téléphone, comme le fait un navigateur sur le
même PC ([#1020](https://github.com/eQuantic/equantic-ui/issues/1020)). La page est la même : le JSON du relying party entre, son JSON sort, et les issues
sont les mêmes.

- **Les options nomment leur relying party** : le `rp.id` d'une création et le `rpId` d'une
  connexion. Un navigateur prend le domaine de la page quand ils manquent ; une app de bureau n'a pas
  de page, donc des options sans lui finissent en `Failed`. La bibliothèque du relying party l'écrit
  quand elle connaît son domaine.
- **L'origine est celle du relying party lui-même.** Le client data que signe l'authentificateur
  porte `https://` et l'id du relying party comme origine, ce que la bibliothèque du serveur doit
  attendre.
- **La fenêtre continue de dessiner.** La cérémonie s'exécute sur un fil à elle, son invite
  appartenant à la fenêtre de l'app.

## Des réponses qui ne tiennent pas en place

`ILocation`, `IMotionSensor` et `INetworkStatus` sont celles dont la réponse CHANGE, donc elles
rendent un `IDisposable` depuis `Subscribe` plutôt qu'une valeur. Libérez-le quand le composant s'en
va, sinon l'abonnement survit à ce qu'il mettait à jour.

`IClock` est celle dont la réponse n'est RIEN D'AUTRE que du changement, et c'est ce dont a besoin
un écran qui avance tout seul : un carrousel, un compteur en direct, un statut interrogé à
intervalles réguliers. Tout le reste ici réagit à quelque chose qu'une personne a fait.

```csharp
public sealed class Carousel(IClock clock) : StatefulComponent
{
    private IDisposable? _tick;
    private int _slide;

    protected override void OnMount() =>
        _tick = clock.Every(TimeSpan.FromSeconds(4), () => SetState(() => _slide = (_slide + 1) % 3));

    protected override void OnUnmount() => _tick?.Dispose();
}
```

La paire est le contrat : `OnMount` s'abonne, `OnUnmount` libère, et sans la seconde moitié chaque
navigation laisse un minuteur tourner contre un composant que personne ne peut voir. Sur un SERVEUR
l'horloge ne bat jamais, ce qui est la bonne réponse et non une réponse manquante : un serveur rend
une seule frame, donc le premier affichage est l'état avec lequel le composant a été construit et
les battements commencent à l'hydratation. Un téléphone qui a passé dix minutes dans une poche
revient à UN tick, jamais à six cents.

C'est une horloge PÉRIODIQUE et non une horloge de frames, délibérément. Ce qui bouge à chaque frame
prend [l'horloge des frames](#lhorloge-des-frames), `IFrameTicker`, et la plupart des mouvements ne
prennent ni l'une ni l'autre : le `Transition` d'un style les anime.

`INetworkStatus` rapporte **la joignabilité telle que la plateforme la voit**, pas la promesse qu'un
hôte précis répondra. Une application qui affiche un "en ligne" périmé est pire qu'une application
qui ne dit rien.

## Autorisations

`PermissionState` a quatre réponses, et la troisième est celle que les applications oublient :

- `NotDetermined` : jamais demandé. Demander affiche l'invite du système.
- `Granted`.
- `Denied` : refusé, et **redemander ne fait rien**. Seuls les réglages du système peuvent le
  changer, donc un bouton qui redemande est un bouton qui ne fait rien ; envoyez plutôt la personne
  vers les réglages.
- La plateforme peut aussi rapporter une restriction que l'utilisateur ne peut pas lever du tout.

En natif, les textes que l'OS affiche dans l'invite viennent du builder, dans `Program.cs` :

```csharp
builder.Capabilities.UseCamera("Scan a barcode to add an item.");
```

Le build les lit vers le manifeste de la plateforme (`Info.plist`, le manifeste Android), donc la
raison qu'un utilisateur lit est énoncée une seule fois, dans l'application. Elle doit être une
constante.

> **Traverse par NOM, jamais par ordinal.** Le manifeste compare la chaîne de la capacité. Par
> ordinal, une valeur insérée au milieu d'un enum transformerait Location en Motion dans un manifeste
> livré : le build vert, et l'application demandant la mauvaise autorisation.

### L'état du réseau ne demande rien à personne

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="AsksNobody" src="src/eQuantic.UI.Native.Generators" -->

`INetworkStatus` a besoin d'une autorisation sur Android, qui l'accorde à l'installation de l'app et ne la montre à
personne. Sa méthode ne prend donc aucune raison :

```csharp
builder.Capabilities.UseNetworkStatus();   // aucune raison : personne n'en voit jamais
```

Sans cette ligne, Android refuse la première lecture de l'état du réseau. Un iPhone, un Mac et Windows ne demandent rien,
et la ligne n'y change rien.

### Une capacité attend son API

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="NoApiUsesIt" src="src/eQuantic.UI.Native.Generators" -->

Une capacité n'est déclarée que lorsqu'une API du SDK l'utilise. `Microphone`, `PhotoLibraryAdd`, `Contacts` et
`Notifications` n'en ont pas encore, donc `builder.Capabilities.Use(DeviceCapability.Contacts, …)` fait échouer le
build avec [`EQ3008`](Diagnostics-fr), qui nomme la capacité : App Review et Google Play rejettent une app qui demande
une autorisation qu'elle n'utilise pas. Chacune revient avec son API.

Une app dont le propre code de plateforme en utilise une déclare l'autorisation de chaque plateforme : la phrase
d'Apple avec `builder.Bundle.Key("NSMicrophoneUsageDescription", "…")`, et celle d'Android avec
l'attribut de .NET for Android, `[assembly: Android.App.UsesPermission(Android.Manifest.Permission.RecordAudio)]`.

## Quel shell répond

Un composant ne demande jamais sur quelle cible il se trouve. Quelqu'un qui choisit des cibles a
quand même besoin de savoir ce que chacune remet, donc voici la réponse par contrat, pour les shells
natifs :

<!-- eq:shell-realizations -->
| Contrat | macOS | iOS | Android | Windows |
|---|---|---|---|---|
| `IPhotoLibrary` | ✓ | ✓ | ✓ | ✓ |
| `ICamera` | ✓ | ✓ | ✓ | indisponible |
| `ILocation` | ✓ | ✓ | ✓ | indisponible |
| `IBiometrics` | ✓ | ✓ | ✓ | indisponible |
| `IMotionSensor` | ✓ | ✓ | ✓ | indisponible |
| `INetworkStatus` | ✓ | ✓ | ✓ | ✓ |
| `ITextClipboard` | ✓ | ✓ | ✓ | ✓ |
| `IAppStorage` | ✓ | ✓ | ✓ | ✓ |
| `ISecretStore` | ✓ | ✓ | ✓ | ✓ |
| `IDeepLinks` | ✓ | ✓ | ✓ | ✓ |
| `IAppLifecycle` | ✓ | ✓ | ✓ | ✓ |
| `IFileDialogs` | ✓ | `null` | `null` | ✓ |
| `IFileSaver` | ✓ | `null` | `null` | ✓ |
| `IFilePicker` | `null` | `null` | `null` | ✓ |
| `IWorkspace` | ✓ | `null` | `null` | ✓ |
| `IUrlLauncher` | ✓ | ✓ | ✓ | ✓ |
| `IPasskeys` | `null` | `null` | `null` | ✓ |
| `IMaps` | ✓ | ✓ | ✓ | ✓ |

- **✓** : le shell a une réalisation. Savoir si CETTE machine a le matériel reste la réponse propre
  au contrat : `IMotionSensor.IsAvailable` vaut `false` sur un Mac, qui a l'API et aucun capteur.
- **indisponible** : le shell enregistre un objet dont `IsAvailable` vaut toujours `false`, donc une
  page écrite pour un téléphone se construit quand même là et montre sa branche "pas sur cet
  appareil".
- **`null`** : le shell n'enregistre rien, et le service se résout à `null`. `IFileDialogs` et
  `IWorkspace` sont des contrats de bureau, et c'est leur réponse sur un téléphone.

`IPasskeys` n'a pas de ligne : aucun shell natif ne le réalise encore, donc il se résout en `null`
sur chacun jusqu'à [#1018](https://github.com/eQuantic/equantic-ui/issues/1018),
[#1019](https://github.com/eQuantic/equantic-ui/issues/1019) et
[#1020](https://github.com/eQuantic/equantic-ui/issues/1020). Et `IFileSaver` est `null` sur les téléphones jusqu'à ce que [#782](https://github.com/eQuantic/equantic-ui/issues/782) réalise leur sélecteur d'export.

Le navigateur est [la section suivante](#le-web).

### La caméra sur un téléphone

`ICamera` répond sur Android comme sur iOS (*Depuis 0.2.0-preview.62*).

```csharp
public sealed class ScanPage(ICamera? camera) : StatefulComponent
{
    private ICameraSession? _session;

    private async void StartAsync()
    {
        if (camera is null) return;
        var session = await camera.StartPreviewAsync();   // demande tant que le système le fait encore, null en cas de refus
        SetState(() => _session = session);
    }

    public override VisualNode Build(ComponentContext context) =>
        CameraPreview(_session, 320, 320, cornerRadius: new CornerRadii(24), label: "Scanner");
}
```

- **L'autorisation est à l'intérieur de `StartPreviewAsync`.** Il affiche l'invite du système chaque
  fois que le système en affiche encore une, et répond `null` quand la personne refuse. `Permission`
  lit `Denied` seulement quand redemander n'afficherait rien, ce que le mot veut dire sur chaque
  cible : sur iOS c'est le premier refus, et sur Android 11 et suivants c'est le second, donc après
  un refus il y lit encore `NotDetermined` et une seconde demande affiche l'invite. Android lui-même
  dit seulement "accordé" ou "non" : le shell se souvient de la dernière réponse, et c'est ce qui
  distingue une autorisation jamais demandée d'une autorisation refusée pour de bon.
- **Les frames arrivent sous forme de pixels**, à l'endroit pour la façon dont l'appareil est tenu.
  L'aperçu est un nœud ordinaire : il rogne, prend un rayon de coin et se place sous ce qui est
  dessiné par-dessus.
- **`Capture()`** renvoie la frame à l'écran sous forme d'image fixe encodée (`image/jpeg` sur
  Android).
- **La caméra se ferme quand l'application quitte l'écran** et se rouvre quand elle revient, dans la
  même session. Une application seulement en pause et encore visible, à côté d'une autre fenêtre ou
  sous une invite du système, garde son aperçu.

## Le web

Le navigateur réalise ce qu'il peut honnêtement (les photos et les [fichiers](#choisir-des-fichiers) par un champ de fichier, la caméra, la
localisation et le réseau par leurs API web, une [passkey](#passkeys) par Web Authentication dans un
contexte sécurisé) et enregistre le reste comme **indisponible plutôt
qu'absent**, donc une page qui prend une capacité reçoit quand même un objet et montre son repli au
lieu d'échouer à se construire.

Une page prend ce dont elle a besoin par son constructeur sur chaque cible :

```csharp
public sealed class ProfilePage(IPhotoLibrary photos) : StatefulComponent
{
    public override VisualNode Build(ComponentContext context) =>
        photos.IsAvailable ? Button(child: "Choose a picture", onPressed: Pick) : Text("No library here");
}
```

En natif, `ActivatorUtilities` la résout. Dans le navigateur le constructeur transpilé la résout
lui-même, par le NOM de l'interface : un type C# n'existe pas là à l'exécution, mais `IPhotoLibrary`
en tant que chaîne si, et les deux côtés s'accordent dessus.

Quelle que soit la forme de constructeur qui la déclare : une section écrite avec un constructeur
primaire, `PairLoop(IClock clock)`, résout son horloge comme une section écrite en entier.

Personne ne la passe non plus. La dépendance quitte le constructeur émis, donc elle quitte aussi le
SITE D'APPEL et la factory générée : `Quark(mood, size)` est toute la signature que voit un
appelant, et `new Quark(clock, mood, size)` en C# laisse tomber l'horloge en sortant plutôt que de
décaler d'un cran chaque argument qui la suit. La règle est demandée au modèle, pas devinée à partir
d'un nom : un paramètre de constructeur dont le type est une INTERFACE est une dépendance, tout le
reste est une donnée que l'appelant passe. Un composant prend ce qu'il dessine (un libellé, une
variante, un callback) et aucun de ceux-là n'est jamais une interface. (`IReadOnlyList<T>` et
`IEnumerable<T>` sont des données, explicitement.)

### Une interface qui est une valeur

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class NotAServiceAttribute" src="src/eQuantic.UI.Primitives" -->

Un composant reçoit aussi des valeurs écrites contre une interface : la règle par laquelle passent les modifications
d'un champ, la façon dont une ligne dessine sa marque. Seule l'interface peut dire qu'elle en est une, et elle le dit,
avec `[NotAService]` :

```csharp
[NotAService]
public interface IRowMark
{
    VisualNode Draw(string name);
}

public sealed class PersonRow(string name, IRowMark mark) : StatelessComponent
{
    public override VisualNode Build(ComponentContext context) => Row(gap: Space.S2, children: [mark.Draw(name), Text(name)]);
}
```

`PersonRow(name, new Initials())` la remet, en C#, dans la factory et dans le navigateur. Les interfaces du SDK qu'un
composant reçoit ainsi, `ITextInputFormatter` parmi elles, portent déjà la marque. Une interface qui en étend une
marquée le dit à nouveau pour elle-même.

Une page est construite par le conteneur : il lui remet donc le `IRowMark` que l'application enregistre, comme il lui
remet un service. Un composant qui dessine la page lui en passe un lui-même.

### Une classe à vous pour une capacité

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class CapabilityRegistrations" src="src/eQuantic.UI.Compiler" -->

La classe que vous enregistrez pour une interface du SDK y répond partout : sur le serveur, sur Photon et dans le navigateur.

```csharp
builder.Services.AddSingleton<IAnalytics, LoggedAnalytics>();

public sealed class LoggedAnalytics : IAnalytics
{
    public void Track(string eventName, Dictionary<string, object?>? data = null) => Console.WriteLine(eventName);
}
```

Une page qui prend `IAnalytics` reçoit `LoggedAnalytics`, et un composant de la bibliothèque qui demande une capacité de lui-même
aussi : `CookieConsent` lit le `IConsent` que vous enregistrez, `FileUpload` le `IFilePicker` et le `IUploads`, `Markdown` le
`ITextClipboard`. La durée de vie est celle que vous écrivez, et l'ordre par rapport à `AddUI()` ne compte pas avec `AddSingleton`,
`AddScoped` ou `AddTransient`.

**Une réponse pour le serveur seul** est une classe marquée `[ServerOnly]`. Le navigateur répond alors avec sa propre classe, comme si
vous n'aviez rien enregistré :

```csharp
[ServerOnly]
public sealed class SessionStorage(IHttpContextAccessor requests) : IAppStorage { … }
```

Une classe sans la marque passe dans le navigateur : une classe qui lit un fichier ou prend la requête fait donc échouer le build, et
le message nomme la marque. De même pour un enregistrement dont le build ne peut pas connaître la classe,
[`EQ2116`](Diagnostics-fr#eq2116--un-service-propre-à-lapp-dans-le-navigateur) : deux classes pour une capacité, y compris celle d'un paquet à côté d'une des vôtres, ou une classe
remise par une factory ou une instance. Enregistrez la classe elle-même.

Ce que le build lit, ce sont `AddSingleton`, `AddScoped`, `AddTransient` et leurs formes `TryAdd`, dans vos sources. Un `TryAdd` compte
là où le build peut savoir qu'il s'exécute avant `AddUI()`, et une factory qui ne dit que l'interface laisse répondre la classe du
navigateur.

## Un composant au milieu d'un arbre

*Depuis **0.2.0-preview.18***  <!-- eq:since 0.2.0-preview.18 symbol="class CapabilityScope" -->

```csharp
public sealed class CopyButton : StatelessComponent
{
    public override VisualNode Build(ComponentContext context) =>
        context.GetService<ITextClipboard>() is { } clipboard
            ? IconButton(Icons.Copy, "Copy", onPressed: () => clipboard.Write(_code))
            : new Box();   // pas de presse-papiers ici, donc ne rien dessiner plutôt qu'un bouton mort
}
```

L'injection par constructeur reste la meilleure réponse là où elle convient : explicite, testable,
lisible dans la signature. Mais elle n'atteint que la PAGE. Sans ceci, tout ce qui est en dessous
doit recevoir la même chose à la main : une carte avec un bouton Copier a besoin d'un
`ITextClipboard`, donc l'article au-dessus en porte un qu'il n'utilise jamais, et la section
au-dessus de lui le porte aussi. Un composant qui gagne un besoin force une modification dans chaque
ancêtre entre lui et la page.

`context.GetService<T>()` répond null quand la cible n'a pas la capacité, ce qui est la réponse que
l'appelant de toute capacité doit gérer de toute façon.

D'OÙ elle se résout est l'affaire de l'hôte : le SSR utilise le conteneur de la REQUÊTE (donc un
enregistrement scoped fonctionne et les enregistrements propres à une page gagnent), le navigateur
utilise la sienne, qu'une page ne télécharge que lorsqu'elle en demande une, et une application
Photon utilise celle du shell. Le composant pose la même question partout.

## Là où il n'y a pas de contexte

*Depuis **0.2.0-preview.33***  <!-- eq:since 0.2.0-preview.33 symbol="protected T? GetService<T>()" src="src/eQuantic.UI.Primitives/Nodes/UiComponent.cs" -->

```csharp
public sealed class PairLoop : StatefulComponent
{
    private IDisposable? _tick;

    protected override void OnMount() =>
        _tick = GetService<IClock>()?.Every(Beat, () => SetState(() => _step++));

    protected override void OnUnmount() => _tick?.Dispose();
}
```

`OnMount` est l'endroit où un abonnement a sa place. Il s'exécute une fois, sur l'instance que le
réconciliateur garde, et il fait la paire avec `OnUnmount`, ce qui empêche une page qu'on a quittée
de battre pour toujours. Il ne reçoit aucun `ComponentContext`, c'est pourquoi le composant a
son propre accesseur, et l'abonnement reste hors de `Build`, la seule méthode que le framework
appelle à répétition.

L'accesseur sur le composant répond exactement ce que répond `context.GetService<T>()`, depuis
n'importe où dans le composant : un hook de cycle de vie, un gestionnaire d'événement, `Build`
lui-même.

## Ce que fait une capacité manquante

*Depuis **0.2.0-preview.33***  <!-- eq:since 0.2.0-preview.33 symbol="public static T Require<T>" src="src/eQuantic.UI.Primitives/Nodes/CapabilityScope.cs" -->

Le C# le dit déjà, donc le framework le lit plutôt que de redemander :

| Écrit | Sur une cible qui l'a | Sur une cible qui ne l'a pas |
|---|---|---|
| `IClock clock` | la capacité | une erreur qui nomme la capacité et le composant |
| `IClock? clock` | la capacité | `null`, que le composant gère |

Un paramètre non nullable est le composant qui promet qu'il ne peut pas fonctionner sans lui, donc
un `null` qu'on lui remet échoue plus tard, dans du code qui ne mentionne jamais les capacités, sur
la seule cible où l'écran est cassé. Le message nomme quelle capacité, quel composant et les deux
issues : l'enregistrer auprès de l'hôte, ou déclarer le paramètre nullable. Les deux cibles le
disent, sinon le navigateur serait l'indulgent et le bug n'existerait que là.

Un fichier où nullable est désactivé ne donne aucun signal dans un sens ou dans l'autre, donc une
capacité absente y vaut `null`, que le composant gère.

## En remettre une dans un test

*Depuis **0.2.0-preview.33***  <!-- eq:since 0.2.0-preview.33 symbol="public static IDisposable With<T>" src="src/eQuantic.UI.Primitives/Nodes/CapabilityScope.cs" -->

```csharp
using var _ = CapabilityScope.With<IClock>(fake);

var owner = new ComponentBoundary().Owner();
owner.Build(new PairLoop(), new ComponentContext(theme), WindowSizeClass.Compact, rebuildAll: true);
owner.EndFrame();
```

Une capacité, par-dessus ce qui est déjà en vigueur, remise en place à la libération. L'imbrication
se compose. La section se monte quand l'image qui l'a construite se termine, donc son `OnMount` demande
l'horloge dans la portée (*Depuis 0.2.0-preview.64*), et un test n'appelle jamais `NotifyMounted` :
seul le propriétaire de l'arbre l'appelle. Le propriétaire vient de `new ComponentBoundary().Owner()` (*Depuis 0.2.0-preview.68*), qui lui confie la frontière d'erreurs par laquelle chaque cible construit, si bien qu'un build qui lève est contenu et signalé comme dans l'application.

## Le rendu sur le serveur

*Depuis **0.2.0-preview.13***  <!-- eq:since 0.2.0-preview.13 symbol="class AbsentCapabilities" -->

La même page doit pouvoir être **rendue sur le serveur**, et le serveur n'a pas de caméra. Chaque
capacité s'y résout à une réalisation ABSENTE : elle se déclare indisponible et ne rend rien.

Sans elle la page ne pourrait pas être construite du tout : aucun constructeur que le conteneur
puisse satisfaire, et la requête finirait en 500. La seule page qui fait quelque chose serait la
seule page qu'un robot d'indexation ne voit jamais, et la visiteuse attendrait le JavaScript juste
pour apprendre que la page existe.

Absente, délibérément, et non simulée. Il n'y a pas de caméra dans un centre de données et le
`localStorage` de la visiteuse est sur la machine de la visiteuse, donc un faux côté serveur serait
pire que l'échec : la page rendrait une chose, le navigateur en hydraterait une autre, et l'écart
serait imputé au réconciliateur. La page prend la branche de disponibilité qu'elle doit déjà avoir,
et la vraie capacité du boot client remplace le repli au premier rendu du client.

Cela vaut pour tout ce que la page décide à partir de la réponse, attributs et texte compris. Un
bouton écrit `Disabled = saver is not { IsAvailable: true }` arrive du serveur désactivé, et
l'hydratation garde l'élément que le serveur a écrit tout en lui donnant les attributs et le texte
du navigateur : dès que la page tourne là où un fichier peut être enregistré, le bouton est activé,
sans attendre un second rendu.

`INetworkStatus` est l'exception, et l'exception est tout l'intérêt : rapporter hors ligne
incrusterait la bannière hors ligne dans le balisage que voient chaque robot d'indexation et chaque
premier affichage, pour des visiteurs qui viennent de prouver qu'ils sont en ligne en récupérant la
page. Elle répond en ligne.

`IFileSaver` est l'exception dans l'autre sens : son saver absent rapporte `IsAvailable` à `false` et
LÈVE une exception quand on l'appelle, avec la raison. Un sélecteur qui ne choisit rien s'affiche comme
« rien de choisi pour l'instant », ce qui est vrai ; un enregistrement qui ne ferait rien dirait à la
page que la personne a un fichier qu'elle n'a jamais reçu. Une page qui en prend un se rend quand même,
puisque seul l'appel échoue, et un appel a sa place dans un handler de pression, qui s'exécute dans le
navigateur.

> Enregistrée avec `TryAdd`, donc une application qui a une vraie réponse côté serveur (un stockage
> adossé à la session de l'utilisateur) enregistre la sienne, marquée `[ServerOnly]`, et gagne.
