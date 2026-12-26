# Tests de composants

> 🌐 Cette page en : [English](Testing) · [Português](Testing-pt-BR) · [Español](Testing-es) · **Français** · [Deutsch](Testing-de)

*Depuis **0.2.0-preview.68***  <!-- eq:since 0.2.0-preview.68 symbol="class ComponentTester" src="src/eQuantic.UI.Testing" -->

`eQuantic.UI.Testing` dessine un composant tel qu'un navigateur le reçoit, sans navigateur, pour que
vos tests puissent le piloter et lire ce qu'il affiche. Il fonctionne dans un projet xUnit, NUnit ou
MSTest ordinaire : aucun fixture à copier, et il ne dépend d'aucun framework de test, donc vous
faites vos assertions avec le vôtre.

Un test trouve un contrôle par le **nom qu'annonce un lecteur d'écran**, comme le trouve une personne
qui ne voit pas la page, et jamais par une classe ou une position dans le markup. Un test écrit ainsi
continue de passer quand la mise en page change, et échoue quand le libellé change.

## Mise en place

Un projet de test référence votre app et le paquet :

```bash
dotnet new xunit -n MyApp.Tests
dotnet add MyApp.Tests package eQuantic.UI.Testing
dotnet add MyApp.Tests reference MyApp
```

## Une carte sans état

Le composant, dans votre app :

```csharp
public sealed class ProfileCard(string name, string role) : StatelessComponent
{
    public override VisualNode Build(ComponentContext context) => Card(Column(gap: Space.S2, children:
    [
        Text(name, TypeRole.Title, headingLevel: 2),
        Text(role, TypeRole.BodyM),
    ]));
}
```

Le test :

```csharp
[Fact]
public void AStatelessCard()
{
    using var tester = new ComponentTester();

    tester.Pump(new ProfileCard("Ana Lima", "Engineer"));

    var name = tester.Find("Ana Lima");
    Assert.Equal(SemanticRole.StaticText, name.Role);
    Assert.Equal(2, name.HeadingLevel);
    Assert.Equal(["Ana Lima", "Engineer"], tester.Semantics.Select(stop => stop.Name));
}
```

## Un formulaire avec état

```csharp
public sealed class SignupForm : StatefulComponent
{
    private string _email = "";
    private string? _welcome;

    public override VisualNode Build(ComponentContext context) => Column(gap: Space.S3, children:
    [
        TextInput(_email, email => SetState(() => _email = email), title: "Email"),
        Button("Sign up", onPressed: () => SetState(() => _welcome = $"Welcome, {_email}")),
        Text(_welcome ?? ""),
    ]);
}
```

```csharp
[Fact]
public void AStatefulForm()
{
    using var tester = new ComponentTester();
    tester.Pump(new SignupForm());

    tester.EnterText("Email", "ana@example.com");
    tester.Tap("Sign up");
    tester.Pump();

    Assert.Equal("ana@example.com", tester.Find(SemanticRole.TextField, "Email").Value);
    Assert.Equal(SemanticRole.StaticText, tester.Find("Welcome, ana@example.com").Role);
}
```

`Tap` et `EnterText` ne dessinent rien : comme un navigateur, le testeur dessine le frame suivant
quand vous le demandez, avec `Pump()`. `HasScheduledFrame` vous dit si un `SetState` en a demandé un.

## Une page qui charge des données du serveur

```csharp
public interface IDownloads
{
    Task<long> CountAsync(CancellationToken cancellationToken);
}

[Page("/downloads")]
public sealed class DownloadsPage : StatelessComponent, IServerPrefetch
{
    private long _downloads;

    [ServerOnly]
    public async Task PrefetchAsync(IServiceProvider services, CancellationToken cancellationToken) =>
        _downloads = await services.GetRequiredService<IDownloads>().CountAsync(cancellationToken);

    public override VisualNode Build(ComponentContext context) => Text($"Downloads: {_downloads:N0}");
}
```

```csharp
private sealed class FakeDownloads(long count) : IDownloads
{
    public Task<long> CountAsync(CancellationToken cancellationToken) => Task.FromResult(count);
}

[Fact]
public async Task APageThatLoadsServerData()
{
    var services = new ServiceCollection()
        .AddSingleton<IDownloads>(new FakeDownloads(675_617))
        .BuildServiceProvider();
    using var tester = new ComponentTester(culture: new CultureInfo("pt-BR"), services: services);

    await tester.PumpPageAsync(new DownloadsPage());

    Assert.Equal(SemanticRole.StaticText, tester.Find("Downloads: 675.617").Role);
}
```

`PumpPageAsync` demande ses données à chaque composant `IServerPrefetch` que la page atteint, un à la
fois et avec les services que vous lui avez donnés, avant de dessiner, et fait de même pour un
composant que les données apportent (une carte par ligne d'une liste que la page a chargée). Une page
qui demande encore des données après cinq tours fait échouer le test, en nommant qui les a
demandées : le serveur aurait dessiné les valeurs par défaut.

### Un appui change la page

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class LoadedData" src="src/eQuantic.UI.Web" -->

Ce qu'une page a chargé reste avec elle dans les images suivantes, comme dans le navigateur, si bien qu'un test
continue à partir de là :

```csharp
await tester.PumpPageAsync(new CatalogPage());

tester.Tap("Les plus récents");
tester.Pump();

Assert.Equal(SemanticRole.StaticText, tester.Find("beta: 20").Role);
```

Un composant qui charge garde ses données tant que la page lui passe les mêmes arguments, où que sa `Key` le déplace.
Sans `Key`, un composant qui reçoit ce avec quoi un autre de la page a chargé montre les données de cet autre. Un
argument que la page change est celui de la page.

Le navigateur ne peut pas exécuter de prefetch : rien n'est donc chargé pour un composant qu'un appui ajoute. Avec une
`Key` à lui, il dessine ses valeurs par défaut, et c'est le cas à tester. Sans `Key`, il montre les données du composant
dont il prend la place.

Un composant que déclare votre projet de tests, une doublure, n'est pas compilé par le SDK : rien ne dit lesquels de ses
membres la page lui passe, et tous comptent. Quand une doublure crée pour elle-même une heure ou un identifiant, chaque
nouvelle instance a l'air d'un autre composant, et elle ne garde ses données qu'à sa place : donnez-lui une `Key`, pour
que sa place la suive.

## Ce que répond un testeur

| Membre | Ce que c'est |
|---|---|
| `Pump(root)` | Monte un composant et dessine son premier frame. |
| `Pump()` | Dessine le frame suivant : construit ce qu'un `SetState` a marqué. |
| `PumpPageAsync(page)` | Charge les données serveur d'une page, puis dessine son premier frame. |
| `Tap(name)`, `Tap(role, name)` | Touche le contrôle annoncé sous ce nom. |
| `EnterText(name, text)` | Tape dans le champ de texte annoncé sous ce nom, en remplaçant son texte. |
| `Find(name)`, `Find(role, name)` | L'unique `Announcement` de ce nom. |
| `Semantics` | Tout ce qu'annonce un lecteur d'écran, dans l'ordre de lecture. |
| `Html` | Le markup du frame courant, tel que le serveur l'écrit. |
| `Css` | La feuille de style atomique avec laquelle le markup du frame est écrit : la règle de chaque classe qu'il nomme, pour qu'un test lise l'apparence d'un composant. Depuis 0.2.0-preview.69. |
| `HasScheduledFrame` | Si un `SetState` a demandé un frame pas encore dessiné. |
| `Dispose()` | Démonte l'arbre, pour que chaque `OnUnmount` s'exécute. |

Un `Announcement` parle avec les mots du vocabulaire : un `SemanticRole`, un nom, une valeur, et s'il
est désactivé, coché, sélectionné, déplié ou courant, et son niveau de titre. Il ne nomme jamais un
attribut ARIA, donc votre test lit la même chose quoi que le web écrive pour lui.

Quand rien n'annonce un nom, ou plus d'un arrêt l'annonce, l'appel échoue et liste tout ce qui **est**
annoncé, c'est-à-dire le nom à écrire.

Un testeur se construit avec ce qui varie, chaque élément étant optionnel :

```csharp
new ComponentTester(
    theme: MaterialTheme.FromSeed(Color.FromRgb(0x67, 0x50, 0xA4)),  // eQuantic.UI.Material; the SDK's theme when omitted
    culture: new CultureInfo("pt-BR"),                   // the invariant culture when omitted
    width: 400,                                          // dp; 1280 when omitted
    density: Density.Compact,
    services: services);                                 // what a page's prefetch resolves
```

Sans culture, un test lit la même chose sur toutes les machines.

### Les réglages qu'un composant lit

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="ThemeMode mode = ThemeMode.Light" src="src/eQuantic.UI.Testing/ComponentTester.cs" -->

Un composant qui lit dans son contexte les réglages de la personne ou le mode de l'app se teste à chacun :

```csharp
new ComponentTester(
    reducedMotion: true,      // context.ReducedMotion ; false si omis
    mode: ThemeMode.Dark);    // context.AppMode ; clair si omis
```

### Si un bouton est activé

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="aria-pressed" src="src/eQuantic.UI.Testing" -->

Un bouton à bascule, une puce de filtre ou un `Pressable` dont vous déclarez `selected`, le dit par le
même `Selected` qu'un onglet ou une option : `true` quand il est activé, `false` quand il est désactivé,
et `null` pour un bouton qui ne bascule rien, donc un test ne lit jamais « désactivé » sur un bouton
ordinaire.

```csharp
public sealed class Filters : StatefulComponent
{
    private bool _income = true;

    public override VisualNode Build(ComponentContext context) => Row(gap: Space.S2, children:
    [
        Pressable(Text("Income"), () => SetState(() => _income = !_income), selected: _income),
        Button("Apply", onPressed: () => { }),
    ]);
}

[Fact]
public void AFilterThatIsOn()
{
    using var tester = new ComponentTester();
    tester.Pump(new Filters());
    Assert.True(tester.Find("Income").Selected);

    tester.Tap("Income");
    tester.Pump();

    Assert.False(tester.Find("Income").Selected);
    Assert.Null(tester.Find("Apply").Selected);
}
```

## Comment il dessine

Chaque frame est dessiné comme une app vivante en dessine un. Le testeur garde l'arbre dans le
`BuildOwner` du vocabulaire lui-même, donc un composant avec état placé dans une page garde son état
d'un frame à l'autre, `OnMount` s'exécute une fois quand le premier frame se termine, et un frame ne
construit que ce qu'un `SetState` a marqué. Le frame est abaissé par le même réalisateur web que celui
du serveur, donc `Html` est le markup que reçoit un navigateur, et `Semantics` est lu dans les
attributs d'accessibilité qu'il contient, comme le lecteur d'écran du navigateur les lit. Ce que la
page cache n'est pas annoncé : un sous-arbre marqué comme caché, et le bras d'un `AdaptiveNode` que la
largeur du viewport ne montre pas.

## Ce que Photon met en page

*Depuis **0.2.0-preview.68***  <!-- eq:since 0.2.0-preview.68 symbol="class PhotonTester" src="src/eQuantic.UI.Native.Testing" -->

Quand votre application passe aussi par Photon, `eQuantic.UI.Native.Testing` répond à l'autre question
à laquelle un composant répond deux fois : où tombe chaque nœud et comment son texte se coupe, tel
qu'un shell natif le met en page, sans fenêtre et sans GPU. C'est un paquet à part, pour que le projet
de tests d'une application uniquement web ne restaure jamais le moteur natif.

```bash
dotnet add MyApp.Tests package eQuantic.UI.Native.Testing
```

Le paquet est expérimental, comme l'est [la piste native](Photon-fr#la-piste-native-est-expérimentale-en-10),
donc le projet de tests dit qu'il compte l'utiliser, dans son propre fichier de projet :

```xml
<NoWarn>$(NoWarn);EQX0001</NoWarn>
```

La même carte, mesurée à la largeur d'un bureau et à celle d'un téléphone :

```csharp
[Theory]
[InlineData(1280f, 1)]
[InlineData(360f, 2)]
public void ACardOnPhoton(float width, int lines)
{
    using var tester = new PhotonTester(width: width, height: 640);

    tester.Pump(new ProfileCard("Ana Lima", "Principal Engineer, Platform Reliability and Developer Experience"));

    var role = tester.Find("Principal Engineer, Platform Reliability and Developer Experience");
    Assert.Equal(lines, role.Text!.Lines.Count);
    Assert.True(role.Bounds.Right <= tester.Root.Bounds.Right);
}
```

`Find` prend le nom qu'annonce un lecteur d'écran, celui par lequel `ComponentTester` trouve le
contrôle sur le web, et répond un `MeasuredNode` : le nœud mis en page, ses `Bounds` en dp depuis le
coin supérieur gauche du viewport, les `Lines` de son `Text` quand c'est du texte, et ses `Children`.
`Root` est la page entière et `Layers` chaque dialogue, menu ou feuille ouvert. Une mesure que vous
gardez reste ce que son frame a mesuré après le `Pump()` suivant.

Un `PhotonTester` prend le thème, la culture, la `width` et la `height` en dp, la densité, le mode du
thème et l'échelle du texte, chacun facultatif. Le texte est mesuré par les métriques de substitution
du moteur lui-même et dessiné comme une barre par ligne, comme les tests de Flutter dessinent chaque
glyphe comme une boîte, donc une boîte que vous figez sur un Mac est la boîte que la CI mesure sous
Linux. `ReadPixelsSrgb()` peint le frame sur le CPU, par le backend de référence auquel les goldens du
SDK lui-même sont tenus.

Un `PhotonTester` déclare aussi ce que la personne a dit à son système : `contrast` (un `ContrastLevel` : `Standard` si omis, ou `Medium` ou `More` pour dessiner la paire d'un token à ce niveau) et `reducedMotion` (false si omis) à côté de `mode` et `typeScale`, chacun avec une propriété du même nom, et un composant testé lit le dernier comme `context.ReducedMotion`. Un `ComponentTester` prend aussi `reducedMotion`, et le markup qu'il dessine est celui que la page du serveur porterait pour cette réponse.

Photon a un thread d'interface par processus, comme une application, donc exécutez un par un les
tests qui mesurent dessus. Dans xUnit, c'est une ligne dans le projet de tests :

```csharp
[assembly: CollectionBehavior(DisableTestParallelization = true)]
```

Un testeur pompé depuis un second thread pendant qu'un autre est monté échoue, et dit pourquoi.

### Une taille de texte que la plateforme fixe par sa propre fonction

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="platformTypeSize" src="src/eQuantic.UI.Native.Testing" -->

```csharp
// Android's answers at a font scale of 1.3, for Material's 14 and 45.
var tester = new PhotonTester(MaterialTheme.Instance, typeScale: 1.3f,
    platformTypeSize: size => size switch { 14 => 18.8f, 45 => 45, _ => size * 1.3f });
```

`typeScale` seul fait grandir toute taille de ce facteur. `platformTypeSize` déclare la taille que la plateforme elle-même donne à un texte d'une taille donnée, un test exécute ainsi la courbe d'une plateforme sur n'importe quelle machine : un style qui grandit par `TypeScaling.Platform` est mis à cette réponse, et un style `Linear` ou `Stops` lit le facteur. La propriété `TypeScale` du tester est le `TypeScale` construit à partir des deux.

### Ce que Photon annonce

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="IReadOnlyList<SemanticNode> Semantics" src="src/eQuantic.UI.Native.Testing" -->

`Semantics` liste ce qu'un shell Photon remet à VoiceOver, à TalkBack ou au Narrateur dans la dernière
image, dans l'ordre de lecture. Chaque arrêt est un `SemanticNode` : son rôle, son nom dans `Label`, sa
valeur et les mêmes états qu'un `Announcement`, donc la question que vous posez au web est celle que vous
posez ici.

```csharp
using var tester = new PhotonTester(width: 360, height: 640);
tester.Pump(new Filters());

Assert.True(tester.Semantics.Single(stop => stop.Label == "Income").Selected);
```

## Une page qui s'hydrate

*Depuis **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="class HydrationAssert" src="src/eQuantic.UI.Testing" -->

```csharp
public sealed class SiteFactory : WebApplicationFactory<Program>;

public class CataloguePageTests(SiteFactory site) : IClassFixture<SiteFactory>
{
    [Fact]
    public Task TheCatalogueHydratesAsTheServerDrewIt() => HydrationAssert.PageAsync(site, "/catalogue");
}
```

Le testeur ci-dessus dessine un composant comme le serveur le dessine. Une page doit aussi survivre à la reprise en main par le navigateur, et c'est là que les pages d'un vrai site se sont cassées alors que tous les tests du HTML du serveur passaient : une étiquette que le navigateur a dessinée vide, une taille d'icône que le navigateur a refusée, un texte qu'un champ statique a gardé dans la langue de la première requête, un chemin que le serveur a réécrit vers une autre page que celle choisie par le routeur du navigateur.
`HydrationAssert.PageAsync` sert l'application sur un port de la machine, charge la page comme le fait un navigateur, exécute ses propres scripts sur le balisage du serveur et lève une `HydrationException` qui nomme, le plus révélateur d'abord :

- une erreur que la page a signalée (un composant qui a levé dans le navigateur, une taille d'icône qu'il a refusée) ;
- le routeur du navigateur choisissant pour le chemin une autre page que celle dessinée par le serveur ;
- une page que le navigateur a redessinée au lieu de l'adopter, et pourquoi ;
- un texte que la page a lu et qu'aucun catalogue ne contient ;
- chaque texte, attribut ou élément que le navigateur a dessiné différemment du serveur, avec son emplacement et les deux valeurs : `the text of div#app > section > p was 'Our cakes' on the server and '' in the browser`.

Une page qui s'hydrate comme le serveur l'a dessinée renvoie son `HydrationReport`. La page s'exécute dans happy-dom, le DOM dans lequel s'exécutent les tests du runtime lui-même, sous le bun embarqué avec lequel l'application a été compilée : le projet de test référence le projet de l'application et `eQuantic.UI.Testing`, et n'installe rien d'autre, ni Node, ni npm, ni navigateur. Le build du paquet trouve le bun à partir de l'application que le projet de test référence.

- **La factory est servie par Kestrel**, puisque les scripts d'une page sont récupérés par un socket. Remettez-la à `HydrationAssert` avant que quoi que ce soit ne la démarre en mémoire (un client qu'elle a créé), ou appelez d'abord `UseKestrel()` dessus, comme la factory ci-dessus peut le faire dans son constructeur.
- **La fenêtre fait 1280 pixels de large** sauf si `HydrationOptions.Width` dit autre chose, ce qui décide de la branche de chaque nœud adaptatif, et la page a trente secondes pour charger (`HydrationOptions.Timeout`).
- **Des classes dans un autre ordre, et les marqueurs `data-eq-*` du runtime lui-même, ne sont pas une différence.**
- **Un frame reste vide.** Un `WebFrame` que la page dessine a une fenêtre à son adresse, comme dans un
  navigateur, avec un document vide : rien n'est demandé à l'adresse, et ce que la page lui envoie parvient à un
  document qui n'entend rien. Le frame lui-même est comparé comme tout autre élément, son adresse et sa taille
  comprises.
- **Le navigateur peut garder des cookies.** `HydrationOptions.Cookies` nomme les cookies que le navigateur garde
  pour l'origine de la page avant de la demander : ils partent avec sa requête et avec chaque requête que la page
  fait une fois dessinée, ses server actions comprises. Une redirection en chemin est suivie comme un navigateur la
  suit, et un cookie qu'elle définit parvient à la page vers laquelle elle mène, avec son `HttpOnly`, si bien
  qu'aucun script de la page ne le lit : une page dessinée pour un éditeur derrière un lien d'aperçu se teste par ce
  lien. Un cookie Secure parvient à la page à l'adresse de la machine elle-même, où le test la sert et où un navigateur
  l'envoie aussi. Un nom qui n'est pas un nom de cookie, ou une valeur avec une espace, une virgule, un point-virgule,
  une barre oblique inverse ou un caractère de contrôle, nue ou entre guillemets, est refusé avant que rien ne soit
  servi.

Les cas sont dans `tests/eQuantic.UI.Testing.Tests/HydrationAssertTests.cs`, sur les pages de `tests/HydrationSite`.

### Les réglages du navigateur lui-même

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="SystemMode" src="src/eQuantic.UI.Testing/HydrationOptions.cs" -->

- **Le navigateur peut demander moins de mouvement.** `HydrationOptions.ReducedMotion` est ce que le navigateur rapporte du réglage de la personne, false si rien n'est dit. La page s'hydrate avec le mouvement tel que le serveur l'a écrit, puisque le serveur ne peut pas le savoir, et se règle aussitôt après sur ce que rapporte le navigateur ; `HydrationReport.Html` est le corps de la page une fois réglée, de sorte qu'un test lit ce que voit la personne.
- **Le système du navigateur peut être sombre.** `HydrationOptions.SystemMode` est le mode que le navigateur rapporte du système de la personne, clair si rien n'est dit. Une page pour laquelle personne n'a choisi de mode est servie claire, s'hydrate telle qu'elle a été servie et se règle : ce qui [montre le mode](DesignSystem-fr#un-composant-montre-le-mode) dit sombre dans `HydrationReport.Html`.

## Pas encore

- Un travail qu'un composant commence dans `OnMount` et termine après un `await` fixe son état sur le
  thread où l'`await` reprend. Les données serveur d'une page arrivent par `PumpPageAsync`, que le
  testeur mène jusqu'au bout.
- Le testeur ne navigue pas : un lien sans gestionnaire de toucher propre est suivi par le
  navigateur, donc `Tap` sur lui échoue, en disant que rien ne gère le toucher.

Les exemples de cette page sont les tests de `tests/eQuantic.UI.Testing.Tests/DocumentedShapesTests.cs`
et de `tests/eQuantic.UI.Native.Testing.Tests/DocumentedMeasurementTests.cs`, qui s'exécutent à chaque
build : la page est copiée d'eux.
