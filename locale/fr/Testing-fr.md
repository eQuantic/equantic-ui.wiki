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
        TextInput(_email, email => SetState(() => _email = email), label: "Email"),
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

## Comment il dessine

Chaque frame est dessiné comme une app vivante en dessine un. Le testeur garde l'arbre dans le
`BuildOwner` du vocabulaire lui-même, donc un composant avec état placé dans une page garde son état
d'un frame à l'autre, `OnMount` s'exécute une fois quand le premier frame se termine, et un frame ne
construit que ce qu'un `SetState` a marqué. Le frame est abaissé par le même réalisateur web que celui
du serveur, donc `Html` est le markup que reçoit un navigateur, et `Semantics` est lu dans les
attributs d'accessibilité qu'il contient, comme le lecteur d'écran du navigateur les lit. Ce que la
page cache n'est pas annoncé : un sous-arbre marqué comme caché, et le bras d'un `AdaptiveNode` que la
largeur du viewport ne montre pas.

## Pas encore

- Ce que Photon met en page, la boîte d'un nœud et les lignes d'un texte, arrive dans une tranche
  suivante du même paquet.
- Un travail qu'un composant commence dans `OnMount` et termine après un `await` fixe son état sur le
  thread où l'`await` reprend. Les données serveur d'une page arrivent par `PumpPageAsync`, que le
  testeur mène jusqu'au bout.
- Le testeur ne navigue pas : un lien sans gestionnaire de toucher propre est suivi par le
  navigateur, donc `Tap` sur lui échoue, en disant que rien ne gère le toucher.

Les exemples de cette page sont les tests de `tests/eQuantic.UI.Testing.Tests/DocumentedShapesTests.cs`,
qui s'exécutent à chaque build : la page est copiée d'eux.
