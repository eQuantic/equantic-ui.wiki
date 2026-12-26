# Uploads

> 🌐 Cette page en : [English](Uploads) · [Português](Uploads-pt-BR) · [Español](Uploads-es) · **Français** · [Deutsch](Uploads-de)

Des fichiers qu'une personne envoie au serveur de l'app elle-même : un modèle 3D à imprimer, un PDF à
joindre, un tableur à importer. L'app déclare **ce qu'elle accepte** une fois, en C# que la page et le
serveur lisent tous deux, pose un `FileUpload` sur la page et reçoit chaque fichier dans une **Server
Action** comme un `UploadedFile`, qu'elle lit comme un flux. Tout ce qui se passe entre les deux, les
parties, la progression, une connexion qui tombe, une page rechargée en cours de route, est l'affaire
du SDK.

*Depuis **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="class UploadPolicy" src="src/eQuantic.UI.Primitives" -->

## Ce que l'app accepte

```csharp
public static class Uploads
{
    public static readonly UploadPolicy Models = new("models",
        filters: [new FileFilter("3D models", "stl", "obj", "3mf")],
        maxSize: 250 * 1024 * 1024);
}
```

Une politique a un nom sous lequel le serveur la connaît, les formats qu'elle accepte (une liste vide
accepte n'importe quel fichier) et le plus gros fichier qu'elle prend. `requireSignedIn: true` la
réserve aux personnes connectées.

Le serveur accepte les politiques que l'app nomme dans `Program.cs`, et `MapUI()` mappe l'endpoint
vers lequel la page envoie :

```csharp
builder.Services.AddUI(ui => ui.UseUploads(uploads => uploads.Accept(Uploads.Models)));
```

**La politique est la règle des deux côtés.** La page demande `policy.RefusalOf(name, size)` avant
d'envoyer un octet, et le serveur pose à nouveau la même règle, avec les mêmes mots, quoi que la page
ait laissé passer : "Only .stl, .obj, .3mf files are accepted here.", "The file is larger than the
262144000 bytes accepted here." Un refus du serveur (une politique qu'il n'accepte pas, un visiteur sous
une politique qui exige une connexion, trop d'uploads inachevés) arrive à la page comme sa courte raison,
en anglais.

## Une page qui reçoit des fichiers

```csharp
[Page("/models")]
public sealed class ModelsScreen : StatefulComponent
{
    private string _saved = "";

    [ServerAction]
    public async Task<string> SaveModel(UploadedFile model)
    {
        await using var content = await model.OpenRead();
        // … store it where the app keeps its data …
        await model.Delete();
        return model.Name;
    }

    public override VisualNode Build(ComponentContext context) =>
        Column(gap: Space.S4, children: [
            FileUpload(Uploads.Models, onCompleted: model => _ = Save(model)),
            Text(_saved, TypeRole.BodyM),
        ]);

    private async Task Save(UploadedFile model)
    {
        var name = await SaveModel(model);
        SetState(() => _saved = $"Saved {name}");
    }
}
```

`FileUpload` dessine une zone où déposer des fichiers, un bouton qui les demande à la personne (le
chemin du clavier et du lecteur d'écran) et une ligne par fichier avec sa progression, son état,
**Pause**, **Reprendre**, **Annuler** et, en cas d'échec, pourquoi. Ce qui arrive ou échoue est annoncé.
Les mots sont ceux du SDK, dans chaque culture que le SDK fournit ; `title:` et `hint:` (des nœuds, une chaîne reste valable) remplacent
l'invitation et la ligne qui dit ce que la zone accepte. `multiple: false` prend un fichier à la fois.

`onCompleted` reçoit chaque fichier dès que son dernier octet est arrivé. La page le remet à sa propre
Server Action, et le serveur lie le paramètre par le seul id de l'upload : le nom, le type, la taille et
la politique sont ceux qu'il a enregistrés au début de l'upload, quoi que la page ait envoyé à côté de
l'id. Il ne lie le fichier que pour la personne qui l'a envoyé, et seulement une fois complet.

`OpenRead` lit le contenu là où le serveur le garde, et `Delete` le supprime. Les deux appartiennent au
serveur (`[ServerOnly]`) : du code client qui appelle l'un ou l'autre est refusé au build
([EQ2010](Diagnostics-fr)).

## Comment un fichier voyage

- **En parties de 8 Mo**, chacune répondue avant l'envoi de la suivante, si bien que la progression
  avance à l'intérieur d'une partie et qu'aucune requête n'approche les 30 Mo qu'un serveur accepte en
  une fois, par défaut.
- **Trois à la fois.** Une page envoie trois fichiers à la fois, et les autres attendent leur tour, en
  `Waiting`, dans l'ordre où ils ont été choisis. Sa première création part seule, car c'est la réponse
  du serveur à celle-ci qui nomme le navigateur d'un visiteur. Une création refusée parce que la personne
  a déjà autant d'uploads inachevés que `MaxUnfinished` le permet attend le temps que le serveur indique
  (`Retry-After`) et redemande, pendant dix minutes au plus.
- **Une partie qui échoue est renvoyée**, après une pause qui grandit (0, 1, 3, 5 et 10 secondes), depuis
  l'offset que le serveur dit détenir. Passée la dernière pause, l'upload échoue avec "The connection to
  the server was lost."
- **Une page rechargée continue.** L'adresse de l'upload est retenue dans le navigateur sous le nom, la
  taille, la date et la politique du fichier : choisir à nouveau le même fichier demande au serveur
  combien en est arrivé et envoie le reste. Un fichier dont la zone quitte l'écran se met en pause, et
  continue de la même manière.
- **Annuler le supprime**, sur le serveur aussi.

Le protocole est tus 1.0, parlé par le runtime du navigateur et par le serveur ; aucune page ne le
nomme.

## Où le serveur les garde

```json
{
  "Eq": {
    "Uploads": {
      "Folder": "uploads",
      "Expiry": "1.00:00:00",
      "MaxUnfinished": 5
    }
  }
}
```

Le dossier est une **zone de transit** : chaque upload, terminé ou non, est supprimé quand son
expiration passe, donc la Server Action range ce qu'elle a reçu là où l'app garde ses données. Sans
`Folder`, le serveur utilise un dossier à lui sous le dossier temporaire du système, et journalise
lequel.

Un upload appartient à qui l'a commencé : la personne connectée, ou le navigateur, par un cookie
HttpOnly (`eq-uploads`). Personne d'autre ne le continue, ne lit son offset, ne le supprime ni ne le
reçoit dans une action. Une page d'un autre site est refusée, par la même règle et le même
`Eq:ServerActions:AllowedOrigins` que les Server Actions.

### Qui peut lire le dossier

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="UnixFileMode OwnerOnly" src="src/eQuantic.UI.Server" -->

Seulement le compte qui exécute l'app. Une machine Linux n'a qu'un dossier temporaire pour tous ses comptes. Sans
`Folder`, le serveur y garde donc les uploads dans un dossier propre au compte et à l'app, fermé aux autres comptes. Si un
dossier de ce nom appartient à un autre compte, l'app s'arrête au démarrage et demande un `Folder`.

Un `Folder` que le serveur crée est fermé de la même façon. Un dossier déjà là garde les permissions que vous lui avez
données, donc un antivirus qui tourne sous un autre compte continue de le lire. Une app qui tourne en root doit nommer son
`Folder` : root écrit dans le dossier de n'importe quel compte, et le serveur ne peut pas savoir que ce n'est pas le sien.

### Les limites, et le type et le nom d'un fichier

*Depuis **0.2.0-preview.68***  <!-- eq:since 0.2.0-preview.68 symbol="long MaxTotalBytes { get; set; }" src="src/eQuantic.UI.Server" -->

```json
{
  "EQuantic": {
    "Uploads": {
      "MaxUploadsPerOwner": 100,
      "MaxBytesPerOwner": 1073741824,
      "MaxTotalUploads": 10000,
      "MaxTotalBytes": 10737418240
    }
  }
}
```

Ce que le serveur garde est borné, pour chaque personne et pour tous ensemble, un téléversement terminé
comptant jusqu'à son expiration : `MaxUploadsPerOwner` (100) et `MaxBytesPerOwner` (1 Gio) pour une
personne, `MaxTotalUploads` (10 000) et `MaxTotalBytes` (10 Gio) pour tout le magasin. Un navigateur qui
n'envoie pas de cookie est une nouvelle personne à chaque fois, donc seules les limites du magasin
arrêtent un script qui n'en garde jamais. Un téléversement au-delà d'une limite de téléversements est
refusé avec 429, au-delà d'une limite d'octets avec 413, chacun nommant la limite.

Le serveur dit ce qu'est chaque fichier : son type est celui que nomme son extension, comme les fichiers
statiques d'ASP.NET Core le lisent, jamais ce que l'appareil a envoyé, et son nom ne garde ni dossier, ni
caractère de contrôle, ni caractère qu'un système de fichiers refuse, ni aucun des noms que Windows réserve
à ses périphériques, et n'est jamais `.` ou `..`. Un `Folder` sous la racine web arrête l'application au
démarrage, car les fichiers statiques serviraient chaque téléversement. Le cookie `eq-uploads` est
`Secure` sauf en HTTP simple vers la machine elle-même ou en Development, si bien qu'une application derrière un proxy qui
termine le TLS l'écrit correctement sans en-têtes transférés.

### Plusieurs instances

*Depuis **0.2.0-preview.73***  <!-- eq:since 0.2.0-preview.73 symbol="interface IUploadStorage" src="src/eQuantic.UI.Server" -->

Le dossier appartient à l'instance qui l'écrit. Derrière un répartiteur, chaque partie d'un upload et la
Server Action qui le reçoit peuvent atteindre une autre instance : une app qui en exécute plusieurs donne
donc à ses uploads un stockage que toutes atteignent, une classe à elle sur son object store, son
conteneur de blobs, sa base de données ou un volume partagé.

```csharp
builder.Services.AddUI(ui => ui.UseUploads(uploads => uploads
    .Accept(Uploads.Models)
    .UseStorage<BucketUploadStorage>()));
```

`BucketUploadStorage` implémente `IUploadStorage` et est enregistrée comme singleton. Elle garde
l'enregistrement de chaque upload, un `StoredUpload` (son id, son propriétaire, sa politique, le nom du
fichier, son type, sa taille, son début et son expiration), et ses octets, au travers de sept membres :
`CreateAsync`, `FindAsync`, `LengthAsync`, `AppendAsync`, `OpenReadAsync`, `DeleteAsync` et `ListAsync`. Le
serveur y lit tout, à qui est un upload, jusqu'où il est arrivé, les limites et l'expiration, si bien que
chaque instance répond de même à chaque requête d'un upload.

Ce qu'un stockage doit garantir :

- `AppendAsync(id, offset, content)` ajoute le contenu seulement quand `offset` est la longueur qu'il
  garde, et sinon ne garde rien et répond 0 : deux instances peuvent chacune accepter une partie pour le
  même offset. Un object store écrit chaque partie comme un objet à part et les lit dans l'ordre ; une
  base de données ajoute une ligne.
- Une partie coupée peut laisser tous, certains ou aucun de ses octets, dans l'ordre, pourvu que
  `LengthAsync` réponde ce qui est gardé : la page le demande et envoie le reste.
- `ListAsync` est lu à chaque création, pour compter les limites, et toutes les dix minutes, pour retirer
  ce qui a expiré.

Le serveur ne remet à un stockage que les ids qu'il donne, 32 chiffres hexadécimaux en minuscules, et
répond à tout autre comme à un upload qui n'existe pas. Entre instances, des créations qui arrivent au même
instant sur des instances différentes peuvent chacune prendre la dernière place qu'une limite permet.

## Dessiner le vôtre

*Depuis **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="interface IUploads" src="src/eQuantic.UI.Primitives" -->

`FileUpload` est dessiné sur la [capability](Capabilities-fr) `IUploads`, qu'une page prend pour
dessiner autre chose : une photo comme avatar, une progression dans une barre d'outils.

```csharp
public sealed class ModelButton(IFilePicker? picker, IUploads? uploads) : StatefulComponent
{
    private Upload? _upload;
    private IDisposable? _changes;

    protected override void OnUnmount() => _changes?.Dispose();

    public override VisualNode Build(ComponentContext context) => _upload switch
    {
        null => Button("Send a model", onPressed: () => _ = Choose()),
        { State: UploadState.Failed } failed => Text(failed.Error ?? "", TypeRole.BodyM),
        { State: UploadState.Completed } => Text("Sent", TypeRole.BodyM),
        var sending => ProgressBar((float)sending.Sent / sending.Size, label: "Sending the model"),
    };

    private async Task Choose()
    {
        if (picker is null || uploads is null) return;
        if (await picker.PickFileAsync(Uploads.Models.Filters) is not { } file) return;
        var upload = uploads.Start(file, Uploads.Models);
        _changes?.Dispose();
        _changes = upload.Subscribe(_ => SetState(() => { }));
        SetState(() => _upload = upload);
    }
}
```

`Start` répond aussitôt avec l'`Upload`, qui continue tout seul. Son `State` vaut `Waiting`, `Sending`,
`Paused`, `Completed`, `Failed` ou `Cancelled` ; `Sent` et `Size` sont sa progression en octets, `Error`
la raison de l'échec et `Result` l'`UploadedFile` une fois terminé. `Subscribe` entend chaque changement
et répond un `IDisposable`, comme [`INetworkStatus`](Capabilities-fr), pour que le composant y mette fin
là où il finit lui-même.

**Là où il est absent.** Le rendu serveur n'a pas de navigateur d'où envoyer, et les shells natifs
n'ont pas encore de transport : là, `IsAvailable` est faux, `FileUpload` dessine la même zone désactivée
et `Start` répond un upload qui a déjà échoué, en le disant. Le navigateur active la zone quand la page
y tourne.

### Un refus dans la langue de la page

*Depuis **0.2.0-preview.78***  <!-- eq:since 0.2.0-preview.78 symbol="UploadRefusal" src="src/eQuantic.UI.Primitives" -->

`policy.RefusalOf(name, size)` répond par la règle que le fichier enfreint, un `UploadRefusal`
(`Format`, puis `Size`), et les deux côtés la disent avec les mots du SDK,
`SdkStrings.UploadRefused(policy, refusal)`, dans la culture de la page : la page indique sa culture
au serveur comme le fait l'appel d'une Server Action, si bien que la ligne et la réponse du serveur
disent la même chose. "Only STL, OBJ, 3MF files are accepted here." et "The file is larger than the
250 MB accepted here." sur une page en anglais, "Aqui só se aceitam ficheiros STL, OBJ, 3MF." sur
une page en portugais européen : le SDK dit ses mots en anglais, en portugais et en espagnol, et en
anglais dans toute autre langue. Tout autre refus du serveur (une politique qu'il n'accepte pas, un
visiteur sous une politique qui exige une connexion, trop d'uploads inachevés) arrive à la page
comme sa courte raison, en anglais.

Un `Upload` en échec garde cette règle dans `Refusal`, la règle de sa politique qui a refusé le
fichier avant l'envoi, si bien qu'une page qui dessine le sien la dit avec les mêmes mots :

```csharp
{ State: UploadState.Failed } failed => Text(failed.Refusal is { } refusal
    ? SdkStrings.UploadRefused(failed.Policy, refusal)
    : failed.Error ?? "", TypeRole.BodyM),
```

## Limites

- Derrière un répartiteur, les uploads ont besoin d'un stockage que toutes les instances atteignent
  (Plusieurs instances, plus haut) : le dossier sert une seule instance.
- Une page d'un autre domaine a aussi besoin que la politique CORS de l'app expose les en-têtes tus, ce
  que le SDK ne configure pas.
