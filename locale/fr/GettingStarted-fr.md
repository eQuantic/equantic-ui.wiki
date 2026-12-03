# Premiers pas

> 🌐 Cette page en : [English](GettingStarted) · [Português](GettingStarted-pt-BR) · [Español](GettingStarted-es) · **Français** · [Deutsch](GettingStarted-de)

> Pas envie d'installer quoi que ce soit ? **[Essayez-le dans le playground](https://ui.equantic.tech/playground)**,
> le même compilateur, dans votre navigateur.

Trois commandes, sans Node, sans bundlers, sans JavaScript :

```bash
dotnet new install eQuantic.UI.Templates
```

```bash
dotnet new equantic-app -n MonApp
```

```bash
cd MonApp && dotnet run
```

Ouvrez l'URL affichée : une page thémée, rendue côté serveur, avec un compteur. Appuyez sur **Count**
et le nombre augmente sans aucune requête au serveur : le build a compilé la page en JavaScript pour
vous, avec une chaîne d'outils livrée dans le SDK.

## Le code que vous venez de lancer

La page est `Pages/HomePage.cs`. En voici le cœur ; le fichier complet dessine aussi un titre, une
boîte de fond, le sélecteur de langue et une ligne qui compte les appuis :

```csharp
[Page("/", Title = "MonApp")]
public sealed class HomePage : StatefulComponent
{
    private int _count;

    public override VisualNode Build(ComponentContext context)
    {
        var theme = context.Theme;

        return Column(gap: Space.S4, children: [
            Text(Strings.Tagline, TypeRole.BodyM, theme.TextSecondary),
            Row(gap: Space.S3, children: [
                StatTile("Count", $"{_count}"),
                StatTile("Doubled", $"{_count * 2}"),
            ]),
            Row(gap: Space.S3, children: [
                Button("Count", onPressed: () => SetState(() => _count++)),
                Button("Reset", Variant.Outline, onPressed: () => SetState(() => _count = 0)),
            ]),
        ]);
    }
}
```

Vous réécrirez chacune de ses parties :

- **`[Page("/")]`** fait de la classe une page à cette route. Une autre classe avec `[Page("/about")]`
  est une autre page, et le routeur passe de l'une à l'autre sans recharger.
- **`StatefulComponent`**, parce que la page détient un état : le champ `_count`. Un composant sans
  état propre dérive plutôt de `StatelessComponent`.
- **`Build`** renvoie ce que la page affiche, sous forme d'arbre de nœuds. `Column`, `Row`, `Text` et
  `Button` sont des factories disponibles dans chaque fichier, sans `new` ni `using`
  ([Surface déclarative](DeclarativeSurface-fr)).
- **`SetState(() => _count++)`** change l'état et reconstruit la page. Seul ce qui a changé est mis à
  jour dans le navigateur.
- **`context.Theme`** est la source des couleurs et de la typographie. Le thème est choisi une seule
  fois, dans `Program.cs`.

`StatTile` ne vient pas du framework. C'est un composant propre au modèle, dans
`Components/StatTile.cs` :

```csharp
public sealed class StatTile : StatelessComponent
{
    public StatTile(string label, string value)
    {
        Label = label;
        Value = value;
    }

    public string Label { get; init; }
    public string Value { get; init; }

    public override VisualNode Build(ComponentContext context)
    {
        var theme = context.Theme;

        return Box(new BoxStyle
        {
            Padding = EdgeInsets.All(Space.S4),
            Background = theme.Surface,
            CornerRadius = new CornerRadii(theme.Shape(ShapeScale.Medium)),
        },
        Column(gap: Space.S1, children: [
            Text(Label, TypeRole.Caption, theme.TextMuted, maxLines: 1),
            Text(Value, TypeRole.Title, theme.TextPrimary, maxLines: 1),
        ]));
    }
}
```

Comme c'est un composant, le build génère une factory `StatTile(...)` à partir de son constructeur, et
la page le compose exactement comme elle compose `Button`. Écrivez un composant et il rejoint le
vocabulaire.

## Où tourne votre code

La page tourne à deux endroits. Le serveur la rend en HTML pour la première requête, donc la page est
à l'écran avant que le moindre script ne se charge. Ensuite le navigateur prend le relais : `_count`,
`Build` et les gestionnaires y tournent, compilés à partir de votre C#, et c'est pourquoi appuyer sur
**Count** n'appelle jamais le serveur.

Le code qui doit tourner sur le serveur (une base de données, un fichier, un secret) va dans une
méthode marquée `[ServerAction]`. La page l'appelle avec `await`, comme n'importe quelle méthode, et
le build transforme l'appel en requête :

```csharp
private DateTime? _serverTime;

[ServerAction]
public Task<DateTime> ServerTime() => Task.FromResult(DateTime.UtcNow);

private async Task ShowServerTime()
{
    var time = await ServerTime();
    SetState(() => _serverTime = time);
}

// Dans Build : Button("What time is it on the server?", onPressed: () => _ = ShowServerTime())
```

Le corps d'une Server Action n'atteint jamais le navigateur, il peut donc utiliser tout ce que .NET
offre. Le reste de la page est limité à ce que le navigateur sait exécuter : là, lire un fichier
(`System.IO`), appeler `HttpClient` directement ou bloquer sur `.Wait()` fait échouer le **build**,
avec un diagnostic qui nomme la ligne, et jamais la page d'un visiteur.
[Intégration serveur](ServerIntegration-fr) couvre les actions en profondeur, [Sécurité](Security-fr)
qui peut les appeler, et [Fonctionnalités C# prises en charge](SupportedFeatures-fr) et
[Diagnostics](Diagnostics-fr) ce que le navigateur exécute et ce que signifie chaque erreur de build.

[Où tourne votre code](WhereCodeRuns-fr) raconte tout, avec un glossaire des mots que la documentation
emploie pour cela.

## Ce que le modèle vous donne

```
MonApp/
├─ MonApp.csproj       # <Project Sdk="eQuantic.UI.Sdk">, cette ligne EST le pipeline de build
├─ global.json         # fige la version du SDK (estampillée par le modèle)
├─ Program.cs          # AddUI → UseTheme → MapUI, UseRequestLocalization pour les cultures
├─ Components/
│  └─ StatTile.cs      # votre premier composant ; sa factory est générée à partir de lui
├─ Pages/
│  └─ HomePage.cs      # [Page("/")], un StatefulComponent write-once
└─ Resources/
   ├─ Strings.resx     # vos chaînes : du resx .NET ordinaire, le seul artefact de localisation
   └─ Strings.pt-BR.resx   # ses accesseurs (Strings.Tagline) sont écrits par le build
```

- **Les pages** : SSR, hydratation, navigation côté client et un vrai 404 pour les routes inconnues
  sont câblés. Déclarez `[Page("/404")]` pour personnaliser le 404.
- **Deux langues dès la naissance.** La page lit `Strings.Tagline` dans le resx et affiche un
  `CultureSwitcher` : cliquez sur Português et la page se réaffiche sur place. Ajoutez une troisième
  langue en créant `Strings.fr.resx` et en listant `fr` dans `UseRequestLocalization`. Voir
  [Localisation](Localization-fr).
- **Le thème** tient en une ligne : remplacez `PhotonTheme.Instance` par
  `MaterialTheme.FromSeed(color)` dans `Program.cs` et chaque composant change de marque, serveur et
  client compris.
- **Hot reload** : lancez avec `dotnet watch`, enregistrez un fichier, et le navigateur se met à jour
  avec votre page, son état conservé.
- Le même code source de composant peut aussi tourner comme application native sur le moteur
  expérimental Photon. Voir [Photon](Photon-fr).

## Partir d'une forme plutôt que d'une page blanche

*Depuis **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="AppShell" src="src/eQuantic.UI.Templates" -->

La structure ci-dessus est `--shell blank`, celle par défaut. Les deux modèles acceptent le
paramètre, et chaque forme s'adapte à la fenêtre sans aucun code de votre part :

```bash
dotnet new equantic-app -n MonApp --shell dashboard
```

```bash
dotnet new equantic-native -n MonApp --shell tabs
```

| `equantic-app` | Ce que vous obtenez |
| --- | --- |
| `blank` | Une page et un compteur. |
| `topnav` | Un en-tête avec des liens, et une seconde route qui prouve le routeur. |
| `dashboard` | Une barre latérale au-delà de 840dp, les mêmes sections repliées sous l'en-tête en dessous. |

| `equantic-native` | Ce que vous obtenez |
| --- | --- |
| `blank` | Un écran et un compteur. |
| `tabs` | Des destinations dans une barre basse, qui se redressent en rail de navigation au-delà de 600dp. |
| `drawer` | Un panneau coulissant sur téléphone, ancré à côté du contenu au-delà de 840dp. |
| `list-detail` | Un volet à la fois sur téléphone, deux côte à côte sur tablette. |

La forme vit dans un seul fichier, `AppShell`, donc la changer plus tard, c'est un fichier, jamais le
point d'entrée. Comment un shell s'adapte, et comment un écran garde son état quand il se déplace, est
expliqué dans [Composants write-once](WriteOnceComponents-fr#shells-adaptatifs).

## Feeds locaux ou de preview

Tant que les paquets ne sont pas sur nuget.org, pointez un `nuget.config` vers le feed qui les
porte :

```xml
<configuration>
  <packageSources>
    <add key="equantic" value="PATH-OR-URL-TO-FEED" />
  </packageSources>
</configuration>
```

## Prochaines étapes

Continuez dans cet ordre. Chaque page s'appuie sur la précédente :

1. [Surface déclarative](DeclarativeSurface-fr) : comment s'écrit un écran, et comment vos composants
   s'y joignent.
2. [Composants](Components-fr) : la bibliothèque de composants, des boutons aux listes et aux
   dialogues.
3. [Design System](DesignSystem-fr) et [Styles](Styling-fr) : thémer l'application et styler une
   boîte.
4. [Formulaires](Forms-fr) : champs, validation et soumission.
5. [Où tourne votre code](WhereCodeRuns-fr) : ce qui tourne dans le navigateur, ce qui tourne sur le
   serveur, et les mots pour les deux.
6. [Intégration serveur](ServerIntegration-fr) : routes, données du serveur, configuration.

Vous préférez construire d'abord une application entière ? Le [Tutoriel](Tutorial-fr) écrit une liste
de tâches avec connexion, pas à pas.
