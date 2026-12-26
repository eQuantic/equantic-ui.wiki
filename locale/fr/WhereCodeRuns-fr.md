# Où tourne votre code

> 🌐 Cette page en : [English](WhereCodeRuns) · [Português](WhereCodeRuns-pt-BR) · [Español](WhereCodeRuns-es) · **Français** · [Deutsch](WhereCodeRuns-de)

Une page est une seule classe C#, et elle tourne à deux endroits. Le serveur l'exécute pour écrire le
premier HTML, et le navigateur l'exécute à partir de là, sous forme du JavaScript que le build a
compilé à partir de votre C#. La plupart de ce que vous écrivez tourne dans le navigateur, et c'est
pourquoi appuyer sur un bouton ne demande aucun aller-retour. Ce qui doit rester sur le serveur (une
base de données, un fichier, un secret, un appel à un autre service) va dans une méthode que vous
marquez, et le build vérifie pour vous la frontière entre les deux.

Cette page dit ce qui tourne où, ce que le navigateur ne peut pas exécuter, et comment le navigateur
atteint le serveur. Le [glossaire](#glossaire) à la fin définit les mots que le reste de la
documentation emploie pour cela.

## Les deux moitiés d'une page

```mermaid
sequenceDiagram
  participant B as Navigateur
  participant S as Serveur
  B->>S: GET /notes
  S->>S: rend la page
  S-->>B: HTML et état
  B->>B: hydrate
  B->>B: exécute la page
  B->>S: une Server Action
  S-->>B: son résultat
```

1. **Le serveur rend.** À la première requête, le serveur construit la page et l'écrit en HTML. La
   page est à l'écran avant que le moindre script ne se charge, et un moteur de recherche la lit
   telle qu'elle est.
2. **Le navigateur hydrate.** Le JavaScript de la page construit le même arbre à partir du même état
   et attache les gestionnaires au HTML déjà présent. Rien n'est dessiné deux fois.
3. **Le navigateur exécute la page.** À partir de là, un gestionnaire tourne dans le navigateur,
   `SetState` y construit la page à nouveau, et le routeur y passe d'une page à l'autre. Le serveur
   n'a de nouvelles de la page que lorsque la page appelle une Server Action.

## Ce que le navigateur exécute

La plus grande partie du C# tourne dans le navigateur : classes, records, structs, génériques,
filtrage par motif, LINQ, `async`/`await`, collections, interpolation de chaînes, dates, et
`decimal`, exactement. [Fonctionnalités C# prises en charge](SupportedFeatures-fr) en donne la liste
construction par construction.

Ce qui ne tourne pas, c'est ce pour quoi un navigateur n'a pas d'équivalent. Le build s'arrête à la
ligne qui l'utilise, avec un diagnostic qui nomme le code :

| Dans du code qui tourne dans le navigateur | Le build dit | Faites plutôt |
|---|---|---|
| `File`, `Directory` (`System.IO`) | `EQ2112` | lisez le fichier dans une Server Action |
| `HttpClient` (`System.Net.Http`) | `EQ2103` | appelez l'autre service depuis une Server Action |
| Entity Framework, `System.Data` | `EQ2102` | faites la requête dans une Server Action |
| `Thread`, `Monitor`, `Mutex` | `EQ2104` | attendez une `Task` avec `await` |
| `.Result` ou `.Wait()` sur une tâche | `EQ2004` | attendez-la avec `await` |
| `typeof(Note).Name` et toute autre réflexion | `EQ2004` | `nameof(Note)`, ou faites-le sur le serveur |

Un gestionnaire de clic qui lit un fichier :

```csharp
private void Open() => SetState(() => _text = File.ReadAllText("draft.txt"));
```

arrête le build ici :

```text
Pages/DraftPage.cs(9,51): error EQ2112: 'System.IO.File' (file-system access) is not available in a client component. Move this to a [ServerAction].
```

La vérification appartient au build, donc l'erreur apparaît sur votre machine, avec un numéro de
ligne, plutôt que sur l'écran d'un visiteur. [Diagnostics](Diagnostics-fr) explique chaque code.

## Le code serveur : `[ServerAction]`

Une méthode marquée `[ServerAction]` tourne sur le serveur, et la page l'appelle comme n'importe
quelle autre méthode :

```csharp
[Page("/notes")]
public sealed class NotesPage(NoteStore store) : StatefulComponent
{
    private List<Note> _notes = [];

    // Tourne sur le serveur. Le navigateur reçoit un appel, jamais le corps.
    [ServerAction]
    public Task<List<Note>> LoadNotes() => store.ListAsync();

    private async Task Reload()
    {
        var notes = await LoadNotes();
        SetState(() => _notes = notes);
    }

    public override VisualNode Build(ComponentContext context) =>
        Column(gap: Space.S2, children: [
            Button("Reload", onPressed: () => _ = Reload()),
            .. _notes.Select(note => Text(note.Title)),
        ]);
}
```

- **L'appel est une requête.** Dans le navigateur, le build remplace le corps de la méthode par une
  requête au serveur, qui exécute la vraie méthode et renvoie le résultat en JSON. Ce qu'une action
  reçoit et renvoie doit donc être des données : records, listes, chaînes, nombres, dates.
- **Le corps n'atteint jamais le navigateur**, il peut donc utiliser tout .NET : une base de données,
  des fichiers, `HttpClient`, la configuration, des secrets.
- **Seul ce que vous marquez peut être appelé.** Le serveur répond à une méthode marquée
  `[ServerAction]` et à rien d'autre, et un `[Authorize]` sur l'action ou sur sa page est vérifié
  avant qu'elle ne s'exécute ([Sécurité](Security-fr)). C'est `app.MapUI()` dans `Program.cs` qui répond aux appels, et le modèle n'a pas d'autre ligne pour eux.
- **Chaque appel est un aller-retour**, donc une action sert à ce qui a besoin du serveur. Trier une
  liste que la page a déjà, ou vérifier qu'un champ est rempli, a sa place dans le navigateur.

### Quand une action échoue

Une action qui lève une exception, ou que le serveur refuse parce que le visiteur n'a pas le droit de
l'appeler, lève dans la page, au niveau de l'`await`. Attrapez-la là et affichez quelque chose de
votre cru :

```csharp
private string? _error;

private async Task Reload()
{
    try
    {
        var notes = await LoadNotes();
        SetState(() => { _notes = notes; _error = null; });
    }
    catch (Exception)
    {
        SetState(() => _error = "The notes could not be loaded. Try again.");
    }
}
```

Le message propre de l'exception reste dans le journal du serveur. Hors de l'environnement
`Development`, le navigateur apprend seulement que la requête a échoué, donc une pile d'appels
n'atteint jamais un visiteur.

### Arrêter une action

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="cancellationTokens" src="src/eQuantic.UI.Compiler" -->

Une action qui prend un `CancellationToken` reçoit celui de la requête, comme un contrôleur ou une API minimale. Annulez
celui que la page passe : l'appel se termine dans le navigateur et le travail s'arrête sur le serveur. Une recherche qui
interroge à chaque touche arrête la question précédente :

```csharp
private CancellationTokenSource? _asking;

[ServerAction]
public Task<List<Customer>> Find(string name, CancellationToken cancellationToken) =>
    _customers.FindAsync(name, cancellationToken);

private async Task Search(string name)
{
    _asking?.Cancel();
    var asking = _asking = new CancellationTokenSource();
    try
    {
        var found = await Find(name, asking.Token);
        SetState(() => _found = found);
    }
    catch (OperationCanceledException)
    {
        // Une recherche plus récente a pris la place de celle-ci.
    }
}
```

- L'`await` lève une `OperationCanceledException`, comme un appel annulé en .NET : attrapez-la avant toute autre
  exception.
- Le serveur annule aussi le jeton de l'action quand le visiteur ferme ou recharge la page, ou que le navigateur cesse d'attendre
  ([Combien de temps le navigateur attend](Security-fr#combien-de-temps-le-navigateur-attend)). Transmettez le jeton à ce que l'action appelle : une requête
  qui ne le voit jamais va jusqu'au bout.
- Une action qui se termine ainsi par une `OperationCanceledException` n'est pas journalisée comme un échec, ni celle dont la
  lecture ou l'écriture sur la connexion fermée lève une `IOException`. Celle qui lève une autre exception l'est.

### Les services dans une action

Une page est construite sur le serveur à partir des services de la requête, comme l'est un
contrôleur. Un service que le navigateur ne doit jamais voir, comme un service qui tient une base de
données ou lit des fichiers, atteint une action de l'une de deux façons :

```csharp
// Program.cs
builder.Services.AddScoped<NoteStore>();

// La page reçoit la classe par son constructeur, et seules ses actions l'utilisent.
public sealed class NotesPage(NoteStore store) : StatefulComponent
{
    [ServerAction]
    public Task<List<Note>> LoadNotes() => store.ListAsync();

    public override VisualNode Build(ComponentContext context) => Text("Notes");
}
```

```csharp
// Ou l'action la demande là où elle en a besoin, par sa classe ou par son interface.
[ServerAction]
public Task<List<Note>> LoadNotes() => GetService<INoteStore>()!.ListAsync();
```

Dans le navigateur, la page est construite sans les arguments de son constructeur, donc `store` n'est
là que pour les actions et pour `PrefetchAsync` (plus bas). L'appeler depuis un gestionnaire ou depuis
`Build` fait échouer le build avec `EQ2114`, qui dit quoi faire à la place.

Évitez de recevoir un service côté serveur par le constructeur **sous forme d'interface**. Un composant
qui reçoit une interface la reçoit sur chaque cible, le navigateur compris : c'est ainsi qu'une
[capacité](Capabilities-fr), ou un service à vous écrit pour tourner dans le navigateur, atteint une
page. Le build compile alors aussi pour le navigateur l'implémentation de l'interface, et un store qui
lit des fichiers fait échouer le build avec `EQ2112`, dans le fichier du store plutôt que dans celui
de la page.

## Les données au premier rendu : `IServerPrefetch`

Une page qui affiche des données dès son ouverture les charge sur le serveur, avant le premier
rendu :

```csharp
[Page("/notes")]
public sealed class NotesPage(NoteStore store) : StatefulComponent, IServerPrefetch
{
    private List<Note> _notes = [];

    [ServerOnly]
    public async Task PrefetchAsync(IServiceProvider services, CancellationToken cancellationToken)
        => _notes = await store.ListAsync();

    public override VisualNode Build(ComponentContext context) =>
        Column(gap: Space.S2, children: [.. _notes.Select(note => Text(note.Title))]);
}
```

Le serveur attend `PrefetchAsync`, écrit le HTML avec les notes dedans, et envoie `_notes` avec la
page. Le navigateur part de la même liste : pas d'état vide, pas d'indicateur de chargement, pas de
seconde requête.

Ce qui traverse, c'est ce que le prefetch a écrit dans les champs et les propriétés de la page, chacun
sous son nom. Gardez l'état d'une page dans des champs : une valeur calculée dans `Build` est calculée
à nouveau dans le navigateur, à partir des champs.
[Intégration serveur](ServerIntegration-fr#les-données-du-serveur-au-premier-rendu-iserverprefetch)
donne les détails, y compris ce qui traverse d'un service que la page détient.

## Le code que seul le serveur appelle : `[ServerOnly]`

`PrefetchAsync`, plus haut, est marqué `[ServerOnly]`. Le build le laisse hors du JavaScript du
navigateur, il peut donc utiliser tout ce que .NET offre. La règle pratique :

- la **page** l'appelle : `[ServerAction]` ;
- le **serveur** l'appelle (un prefetch, un travail fait pendant le rendu de la requête) :
  `[ServerOnly]`.

Un membre `[ServerOnly]` appelé depuis le code propre de la page fait échouer le build avec `EQ2010`,
puisque le navigateur n'en a aucune copie. Sur une classe, `[ServerOnly]` dit la même chose du type
entier. Une classe qu'aucune page n'utilise n'a besoin d'aucune marque : le build ne compile pour le
navigateur que ce qu'une page atteint.

## Glossaire

Les mots que la documentation emploie pour tout cela :

- **Composant** : une classe C# qui dérive de `StatelessComponent` ou de `StatefulComponent` et
  renvoie ce qu'elle affiche depuis `Build`.
- **Page** : un composant avec une route, `[Page("/notes")]`.
- **Code client**, **composant client** : le code qui tourne dans le navigateur. Les diagnostics
  disent « client component ».
- **Server Action** : une méthode marquée `[ServerAction]`, qui tourne sur le serveur et est appelée
  depuis le navigateur.
- **`[ServerOnly]`** : un membre ou une classe que le build laisse hors du navigateur.
- **SSR**, rendu côté serveur : le serveur qui écrit le premier HTML d'une page.
- **Hydratation** : le navigateur qui reprend ce HTML : construire le même arbre à partir du même
  état et attacher les gestionnaires, sans le dessiner à nouveau.
- **Prefetch** : les données qu'une page charge sur le serveur avant son premier rendu
  (`IServerPrefetch`).
- **Twin** (jumeau) : le JavaScript que le build écrit pour l'une de vos classes C#. Le jumeau de la
  page est la page telle que le navigateur l'exécute.
- **eqc** : le compilateur qui écrit les jumeaux. Il lit votre C# avec Roslyn, le moteur du compilateur
  C# lui-même, écrit du TypeScript, et le SDK en fait un bundle JavaScript pendant `dotnet build`.
  Les diagnostics `EQ` sont les siens.
- **Vocabulaire** : les nœuds, les styles et les tokens à partir desquels chaque composant est
  construit (`Box`, `Row`, `Text`, `BoxStyle`, `Space`), les mêmes sur chaque cible.
- **Realizer** (réalisateur) : ce qui transforme l'arbre d'un composant en ce qu'une cible affiche.
  Le réalisateur web écrit du HTML et du CSS, celui de [Photon](Photon-fr) dessine des pixels, et le
  réalisateur d'[e-mail](EmailRealizer-fr) écrit un e-mail.
- **Lowering** (abaissement) : l'étape du réalisateur qui transforme un nœud de l'arbre, un `Box` ou un
  `Text`, en un nœud propre à la cible : un élément HTML et ses classes CSS, sur le web.
- **CSS atomique** : le CSS que le réalisateur web écrit, une petite classe par valeur de style, partagée
  par chaque élément qui l'utilise.
- **Capacité** : une fonctionnalité de l'appareil (la caméra, la localisation, le réseau) sous forme
  d'interface qu'un composant reçoit par son constructeur. Chaque hôte y répond, ou répond `null`
  ([Capacités](Capabilities-fr)).
- **Photon** : le moteur expérimental qui dessine les mêmes composants comme une application native.
- **Shell** : l'hôte de Photon sur une plateforme (macOS, iOS, Android, Windows) : la fenêtre, la
  saisie, le texte et l'accessibilité.
- **Hot reload** (rechargement à chaud) : `dotnet watch` qui applique une modification à l'app en
  cours d'exécution sans la redémarrer ([Débogage](Debug-fr)).
