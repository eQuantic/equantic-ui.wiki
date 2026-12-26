# Intégration serveur

> 🌐 Cette page en : [English](ServerIntegration) · [Português](ServerIntegration-pt-BR) · [Español](ServerIntegration-es) · **Français** · [Deutsch](ServerIntegration-de)

eQuantic.UI s'intègre à ASP.NET Core par une API fluide pour l'enregistrement des services, la configuration des middlewares et la personnalisation du shell HTML.

## Démarrage rapide

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddUI(options =>
{
    options.ScanAssembly(typeof(Program).Assembly)
           .UseTheme(PhotonTheme.Instance)  // Thème à écriture unique
           .UseChartJs()               // Graphiques
           .UseApexCharts()            // Graphiques
           .ConfigureHtmlShell(shell =>
           {
               shell.Title = "My App";
               shell.HtmlClass = "dark";
               shell.AddHeadTag(HtmlTag.Meta("theme-color", "#3b82f6"));
           });
});

var app = builder.Build();

app.UseStaticFiles();
app.MapUI();                           // Routes SPA et points de terminaison des paquets

app.Run();
```

## AddUI

`AddUI()` est le point d'entrée principal qui enregistre tous les services de base :

```csharp
builder.Services.AddUI(options => { ... });
```

**Ce qu'il enregistre :**

- `UIOptions` (singleton) - La configuration
- `IServerActionRegistry` - Balaye les assemblages à la recherche de méthodes `[ServerAction]`
- `IServerActionAuthorizationService` - L'autorisation pour les server actions
- `IAppTheme` - Le thème à écriture unique sélectionné (`UseTheme(...)` ; PhotonTheme par défaut, voir [DesignSystem](DesignSystem-fr))
- `IComponentAssetProvider<T>` - Balayé automatiquement depuis les assemblages (voir [Actifs](Assets-fr))
- `IThemeController` - La main du clair/sombre pendant le SSR (`UseInitialThemeMode(...)`) ; celle du navigateur prend le relais à l'hydratation
- `IServerEvents` - Une capacité qui ne se connecte jamais pendant que le serveur rend ; `UseServerEvents(...)` ajoute les points de terminaison que la connexion d'une page utilise (voir [Événements serveur](ServerEvents-fr))

### AddUI peut être appelé plus d'une fois

*Depuis **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="RunServiceRegistrations" src="src/eQuantic.UI.Server" -->

Une bibliothèque peut appeler `AddUI` avec une lambda à elle (pour scanner ses propres assemblies, par exemple), et l'app aussi. Chaque appel retrouve le `UIOptions` qu'un appel précédent a enregistré et exécute sa lambda sur cet unique objet, donc les pages de l'app et de chaque bibliothèque, les topics, les origines et les réglages forment UNE configuration. Un second appel n'enregistre ni second registry, ni second filtre d'en-têtes, ni seconde politique, ni second decorator, et les services enregistrés une fois lisent la configuration quand ils sont résolus pour la première fois, jamais quand l'appel qui les a enregistrés s'est exécuté.

L'enregistrement propre de l'app l'emporte : celui qu'elle fait avant `AddUI` reste, et celui qu'elle fait après remplace celui du SDK.

```csharp
builder.Services.AddUI(options => options.ScanAssembly(typeof(Program).Assembly));
builder.Services.AddPartnerPages();   // une bibliothèque qui appelle AddUI(o => o.ScanAssembly(son propre assembly))
```

## UIOptions

API de configuration fluide pour le framework d'UI.

### Comment s'écrit chaque option

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class UISwitches" src="src/eQuantic.UI.Server" -->

La forme d'une option dit ce qu'elle est, donc celle que vous ne connaissez pas encore est là où vous la chercheriez :

| Ce que vous dites | Comment cela s'écrit |
| --- | --- |
| activé ou désactivé | une propriété : `options.PoweredByHeader = false` |
| une fonctionnalité, et son comportement | `Use…` : `options.UseTheme(…)`, `options.UseUploads(…)` |
| un élément de plus dans une liste | `Add…`, ou `Allow…` pour une permission : `options.AllowServerActionOrigins(…)` |
| les réglages d'une chose | `Configure…` : `options.ConfigureHtmlShell(shell => …)` |

Voici les interrupteurs :

| Interrupteur | Défaut | Ce qu'il active |
| --- | --- | --- |
| `ServerRendering` | `true` | le serveur rend chaque page avant de l'envoyer |
| `HotReload` | sans valeur | enregistrer un fichier reconstruit la page dans le navigateur ; sans valeur, il est actif en Development et sous `dotnet watch` |
| `PoweredByHeader` | `true` | l'en-tête `x-powered-by` |
| `LinkedShellStylesheet` | `false` | la feuille de style est un lien après la première page |

Ce qui varie selon l'environnement ne demande pas de code. Chaque interrupteur est lu dans la section `Eq:UI` de la
configuration, donc un déploiement le dit dans son `appsettings`, ou dans une variable d'environnement
(`Eq__UI__PoweredByHeader=false`) :

```json
"Eq": {
  "UI": {
    "PoweredByHeader": false,
    "LinkedShellStylesheet": true
  }
}
```

Ce que dit `Program.cs` l'emporte sur la configuration. Le cookie du thème (`Eq:ThemeCookie`), Google Tag Manager
([`Eq:Gtm`](Analytics-fr#réglages-par-environnement)) et l'optimiseur d'images
([`Eq:Images`](Image-fr#réglages-par-environnement)) ont chacun une section, et une valeur qu'un réglage ne peut pas
recevoir arrête l'app au démarrage, avec une erreur qui nomme sa clé.

### ScanAssembly

Balaye un assemblage à la recherche de composants `[Page]`, de méthodes `[ServerAction]` et d'implémentations d'`IComponentAssetProvider<T>`.

```csharp
options.ScanAssembly(typeof(Program).Assembly);
```

Plusieurs assemblages peuvent être balayés :

```csharp
options.ScanAssembly(typeof(Program).Assembly)
       .ScanAssembly(typeof(SharedComponents).Assembly);
```

### Le rendu sur le serveur

*Depuis **0.2.0-preview.1***  <!-- eq:since 0.2.0-preview.1 symbol="WithSsr" -->

Le serveur rend chaque page avant de l'envoyer, donc un visiteur et un moteur de recherche reçoivent le texte et le
balisage de la page elle-même, et le navigateur prend la suite.

#### Laisser une page au navigateur

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="bool ServerRendering" src="src/eQuantic.UI.Server" -->

Une page, ou toute l'app, peut être laissée au navigateur :

```csharp
[Page("/interactive", ServerRendering = false)]   // cette page
public class InteractivePage : StatefulComponent { }
```

```csharp
options.ServerRendering = false;                  // toutes les pages
```

Jusqu'à ce que son module soit monté, une telle page affiche l'indicateur de chargement du SDK,
centré par la feuille de style du thème, et répond 200 : la page `/500` de l'app ne répond que pour
une page dont le rendu serveur a échoué.

### UseInitialThemeMode

*Depuis **0.2.0-preview.11***  <!-- eq:since 0.2.0-preview.11 symbol="ThemeCookie.Resolve" -->

Le mode clair ou sombre dans lequel une page est servie, et c'est ce que le navigateur peint avant
qu'aucun JavaScript ne tourne. Sans le poser, la page suit le système de la personne.

```csharp
options.UseInitialThemeMode(ThemeMode.Dark);
```

C'est un DÉFAUT, pas une valeur fixe : un visiteur qui a basculé le thème porte un cookie
(`eq-theme`), et celui-là gagne. Le contrôleur propre du navigateur l'écrit depuis `document.cookie`,
ce qui ne coûte rien et ne demande aucun aller-retour par bascule, et le serveur le lit, ce qui est
toute la raison pour laquelle c'est un cookie et non `localStorage` : l'exigence n'est pas
« se souvenir » mais **le dire au serveur**. Se souvenir dans `localStorage` marche parfaitement et le
serveur n'en voit pas un mot, donc la page arriverait dans le mode par défaut et serait corrigée à
l'hydratation, ce qui est le scintillement que ceci enlève.

Une valeur de cookie non reconnue est ignorée plutôt que crue : c'est du texte fourni par l'utilisateur.

### Un mode pour chaque requête

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="UseInitialThemeMode(Func<" src="src/eQuantic.UI.Server" -->

Une app qui garde le mode dans un endroit à elle, le profil de la personne connectée ou un en-tête, le
répond à chaque requête, et null suit le système :

```csharp
options.UseInitialThemeMode(http => http.User.FindFirst("theme")?.Value switch
{
    "dark" => ThemeMode.Dark,
    "light" => ThemeMode.Light,
    _ => null,
});
```

Les couleurs de la page et ses composants lisent cette unique réponse : un composant qui
[montre le mode](DesignSystem-fr#un-composant-montre-le-mode) la lit comme `context.AppMode`.

Un visiteur qui rend le mode à son système (`Apply(null)`) est retenu dans le cookie comme `system`, et cela
l'emporte sur cette réponse comme le fait un mode choisi.

**Appliquer un mode sur le serveur ne fait rien.** Un composant qui offre un sélecteur prend
`IThemeController` par son constructeur et en reçoit un sur le serveur aussi, où `Apply` est inerte : il
n'y a pas de page à l'écran à basculer, et le contrôleur est un **singleton**, donc un mode gardé en lui
passerait au visiteur suivant. Le mode d'une requête a une seule source, le cookie du visiteur puis
`UseInitialThemeMode`, et un composant le lit dans son contexte. Dans le navigateur, le contrôleur pose le
`color-scheme` de la page, écrit le cookie, et le sélecteur est construit de nouveau où qu'il se trouve.

### Le cookie de thème est configurable, y compris coupé

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="ConfigureThemeCookie(" src="src/eQuantic.UI.Server" -->

```csharp
options.ConfigureThemeCookie(cookie =>
{
    cookie.Name = "acme-theme";   // renommer
    cookie.Days = 30;             // raccourcir
});

options.ConfigureThemeCookie(cookie => cookie.Enabled = false);   // n'en écrire aucun
```

Les trois mêmes, `Enabled`, `Name` et `Days`, sont lus dans `Eq:ThemeCookie`.

C'est UN seul réglage parce que les deux moitiés doivent s'accorder : le contrôleur du navigateur
écrit ce cookie et le serveur le lit. Configurez-les séparément et ils divergent, moment où le serveur
lit un nom que personne n'écrit : la persistance cesse de fonctionner tandis que chaque partie en a
toujours l'air correcte. Le réglage traverse vers le navigateur dans la configuration propre de la
page exactement pour cela.

Vaut la peine d'être renommé quand deux apps eQuantic partagent un domaine et ne devraient pas
hériter du thème de l'autre, ou quand un site a déjà une convention de cookies.

**Désactivé, et le consentement.** Qu'un cookie de préférence demande un consentement sous
le RGPD ou la LGPD dépend de votre juridiction et de votre propre appréciation. Le framework ne tranche
pas pour vous, il vous donne l'interrupteur. Coupé, rien n'est écrit et la bascule marche encore : le
mode s'applique à la page devant le visiteur, il ne lui survit simplement pas, donc chaque visite part
d'`UseInitialThemeMode` ou de l'OS.

Notez la barrière : l'interrupteur est celui de l'**app**, pas du visiteur. Une app qui veut commencer à persister
au moment où un visiteur accepte une bannière a besoin de sa propre main sur l'écriture : le framework
n'expose pas encore de crochet de consentement à l'exécution.

### AddAssetProvider\<T\>

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="AddAssetProvider<" src="src/eQuantic.UI.Server" -->

Enregistre explicitement une implémentation d'`IComponentAssetProvider<T>`. Utile pour les fournisseurs d'assemblages externes que `ScanAssembly` ne couvre pas.

```csharp
options.AddAssetProvider<ChartJsAssetProvider>();
```

Voir [Actifs](Assets-fr) pour les détails du système de fournisseurs d'actifs.

### ConfigureHtmlShell

Configure le modèle HTML qui enveloppe toutes les pages. L'apparence du document n'est pas ici : elle
est au thème (voir [DesignSystem](DesignSystem-fr#le-document-est-au-thème)), et le viewport et les
icônes de l'app, le modèle et le SDK les écrivent eux-mêmes.

```csharp
options.ConfigureHtmlShell(shell =>
{
    shell.Title = "My App";
    shell.ConfigureMetadata(seo => seo.Description("Ce qu'est l'app, pour un moteur de recherche et un lien partagé"));
});
```

#### Avec les services de l'app

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="Action<IServiceProvider, HtmlShellOptions" src="src/eQuantic.UI.Server" -->

Le shell est configuré une fois que les services de l'app existent. Ce que seul un service sait est lu chez eux, remis en
premier :

```csharp
options.ConfigureHtmlShell((services, shell) =>
    shell.Title = services.GetRequiredService<IOptions<Brand>>().Value.Name);
```

### UseLayout : un cadre autour de chaque page

*Depuis **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="UseLayout" src="src/eQuantic.UI.Server" -->

Le cadre d'une app (une barre latérale, une barre d'outils) se déclare UNE fois, comme un layout dans
lequel chaque page est rendue. Il reste monté pendant que le lecteur passe d'une page à l'autre : le
layout garde son instance et son état, et seule la page est remplacée sous lui, l'ancienne partant
avant que la nouvelle n'arrive. Une barre latérale ouverte sur une page reste ouverte sur la suivante.

```csharp
builder.Services.AddUI(options => options
    .ScanAssembly(typeof(Program).Assembly)
    .UseLayout<ConsoleLayout>());

public sealed class ConsoleLayout(VisualNode body) : StatefulComponent
{
    private bool _navOpen;

    public override VisualNode Build(ComponentContext context) =>
        Column(children: [
            Button(_navOpen ? "Close menu" : "Menu", Variant.Secondary,
                onPressed: () => SetState(() => _navOpen = !_navOpen)),
            Text($"You are at {Navigator.Of(context).Location}", TypeRole.Label),
            body,
        ]);
}
```

Un layout est un composant avec un constructeur public qui reçoit la page, `VisualNode body`, et la
place là où elle va. `UseLayout` refuse un type sans ce constructeur au moment de l'appel, et le nomme.
`Navigator.Of(context).Location` est le chemin de la page affichée, tel que l'app l'écrit (`/charts`,
jamais `/pt-BR/charts`), et c'est ainsi que le layout marque sa destination active, en le comparant
aux hrefs qu'il a écrits. Le serveur rend chaque page dans le même layout, si bien que le premier
chargement arrive entier. *Comment Flutter le résout-il ?* Le `ShellRoute` de go_router, et en .NET,
le `DefaultLayout` de Blazor.

### L'en-tête de provenance

*Depuis **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="class PoweredByHeader" src="src/eQuantic.UI.Server" -->

Chaque réponse que l'app envoie (pages, Server Actions, bundles statiques, même le 404) porte
`x-powered-by: eQuantic.UI`. Il s'installe lui-même : `AddUI` enregistre un filtre de démarrage, donc
aucun Program.cs ne le mentionne. La valeur est le nom seul (une version dans un en-tête de réponse
est un cadeau pour les scanners de vulnérabilités), et il n'écrase jamais un `x-powered-by` que quelque
chose d'autre a déjà posé.

#### Le désactiver

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="bool PoweredByHeader" src="src/eQuantic.UI.Server" -->

Une app dont la liste de durcissement signale tout `x-powered-by` le désactive, ici ou dans `Eq:UI` :

```csharp
options.PoweredByHeader = false;
```

### UseContentSecurityPolicy

```csharp
options.UseContentSecurityPolicy(csp => csp
    .AllowConnectionsTo("https://api.example.com")      // l'API de votre code sur un autre domaine
    .AllowFramingBy("https://partner.example.com"));    // un site qui peut encadrer vos pages
```

Active une Content-Security-Policy stricte sur chaque page. Les scripts sont admis par le nonce de la
requête, que le shell appose sur chaque script qu'il écrit, et par `'strict-dynamic'`, qui admet ce que
ces scripts chargent : vous ne listez jamais un hôte de script. Les plugins et une URL de base modifiée
sont refusés, et seule votre propre origine peut encadrer une page. Les connexions vont vers votre
propre origine, vers ce dont vos intégrations ont besoin (`UseGtm` déclare lui-même les hôtes de
Google) et vers ce que vous déclarez ici. Aucune méthode ne prend une chaîne de politique.

Ce qui varie selon l'environnement est lu dans la configuration :

```json
"Eq": {
  "ContentSecurityPolicy": {
    "ReportOnly": true,
    "ReportUri": "/csp-reports",
    "ConnectSources": [ "wss://*.live.example.com" ]
  }
}
```

`ReportOnly` écrit `Content-Security-Policy-Report-Only`, qui signale ce que la politique refuserait et
ne refuse rien : le moyen de l'essayer sur une app en production. Une source qui n'est pas
`scheme://host[:port][/path]` (un hôte peut commencer par `*.`) empêche l'app de démarrer. Sous
`dotnet watch`, dont le script propre n'est admis par aucun nonce, la politique est écrite en
report-only, et le log de démarrage consigne la politique qu'elle écrit. Elle apporte
`X-Content-Type-Options: nosniff` et `Referrer-Policy: strict-origin-when-cross-origin` sur chaque
réponse. Les styles sont admis par le même nonce, sur les éléments style et les liens de feuille de style du
shell et sur ceux que crée le runtime, et un attribut `style` par `style-src-attr`, puisqu'il ne peut
porter de nonce ni exécuter de script.

### ConfigureCompression

*Depuis **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="ConfigureCompression(" src="src/eQuantic.UI.Server" -->

Les réponses partent compressées, en Brotli ou en Gzip selon ce que le navigateur accepte, sans aucune ligne dans
`Program.cs`, sauf une réponse qui peut contenir un secret du visiteur :

- ce que chaque visiteur reçoit à l'identique (le runtime, les modules, les styles, SVG, wasm) est toujours compressé ;
- ce qui répond à un visiteur (le HTML d'une page, le JSON d'une action, XML, texte brut) est compressé quand la requête
  ne porte aucun identifiant, et part tel quel dans les autres cas.

Une requête porte un identifiant quand elle a un en-tête `Authorization`, un certificat client, un utilisateur connecté,
ou un cookie dont le SDK ne sait pas qu'il ne contient aucun secret. C'est ce qu'un navigateur joint de lui-même, donc
c'est tout ce que la page d'un autre site peut faire envoyer au navigateur d'un visiteur sans pouvoir l'envoyer
elle-même. Une réponse compressée qui contient un secret à côté d'un texte choisi par ce site livre le secret par sa
taille (BREACH). La réponse à une requête sans identifiant est ce que n'importe qui recevrait, donc sa taille ne livre
rien. Un crawler et un visiteur non connecté reçoivent toutes les pages compressées, et un visiteur connecté les reçoit
comme avant.

Les cookies dont on sait qu'ils ne contiennent aucun secret sont ceux du SDK lui-même (le thème, la densité, le
consentement, la feuille de style du shell, la culture qu'écrit `CultureSwitcher`, et le cookie de consentement
d'ASP.NET Core) et ceux de Google, que `UseGtm` déclare. Un cookie à vous qui ne contient aucun secret, comme la variante
d'un test A/B ou l'id d'une autre balise d'analytics, se déclare en une ligne :

```csharp
builder.Services.AddUI(options => options
    .ConfigureCompression(compression => compression.AllowCookies("ab-variant", "_hj*")));
```

Un nom qui se termine par `*` couvre tout cookie qui commence par le reste du nom. Un nom qui pourrait couvrir un
identifiant (le cookie d'authentification, la session, l'antiforgery, ou une famille aussi large que `*`, comme `_*` ou `__Host-*`) est refusé au démarrage. Un cookie
que personne n'a déclaré compte comme un identifiant, donc une déclaration manquante coûte des octets, jamais un secret.

Une app qui admet ses visiteurs par leur adresse réseau, comme un intranet sans connexion, répond selon quelque chose
qu'aucune requête ne montre, donc elle laisse toutes les réponses telles quelles :

```csharp
builder.Services.AddUI(options => options.ConfigureCompression(compression => compression.AssetsOnly()));
```

La règle tient quoi que l'app fasse de la compression d'ASP.NET Core : `AddResponseCompression` avant ou après `AddUI`,
`ResponseCompressionOptions.MimeTypes` élargi, ou un fournisseur à elle, ne compresse jamais la réponse d'un visiteur connecté. Elle lit la
requête, jamais son schéma, donc elle est la même derrière un proxy qui termine le TLS.

## HtmlShellOptions

| Membre | Description |
| --- | --- |
| `Title` | Le `<title>` de la page |
| `HtmlClass` | Classe sur l'élément `<html>` |
| `ConfigureMetadata(seo => …)` | Ce que chaque page dit d'elle-même tant qu'elle ne dit pas autre chose, sa description comprise |
| `AddStyles(string)` | Le CSS propre de l'app, après la feuille de style du thème (escape hatch) |
| `AddHeadTag(HtmlTag)` | Un élément du head, en tant que donnée |

### Ce que contient le `<head>`

*Depuis **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="AddStyles(string css)" src="src/eQuantic.UI.Server" -->

Le `<head>` d'une page contient, dans cet ordre :

1. **La feuille de style du shell**, écrite dans le document (voir plus bas), qui contient :
   - **les invariants du framework**, structurels : `#app` est un cadre déterminé (`height: 100dvh;
     display: grid`, son enfant en `min-height: 100%`), le miroir web de la fenêtre native. Une page
     d'APP (racine en `Height = Fill`) obtient exactement un viewport et défile en interne ; une page de
     DOCUMENT (racine à hauteur automatique) déborde du cadre et le body défile comme il l'a toujours fait ;
   - **la feuille de style du thème** : ses tokens, les classes que nomment les composants et le
     document qu'elle dessine (surface, texte, polices, sélection, placeholder, barres de défilement).
     Chaque page est dessinée par elle, celle de Photon quand l'app n'a choisi aucun thème.
2. **Le CSS propre de l'app**, issu d'`AddStyles`, dans l'ordre où il a été ajouté.
3. **Les balises du head de l'app.**

Quand l'app active la politique (`UseContentSecurityPolicy`), chaque `<script>` et chaque `<style>` que
le shell écrit, dans le head et sous la page, porte le nonce de la requête : 128 bits aléatoires, faits
une fois par requête, pour que la politique admette les éléments du SDK lui-même et rien d'autre. C'est
pourquoi une balise du head est un `HtmlTag` et jamais du markup : le shell la rend à chaque requête et
la marque quand c'est un script ou un style. Sans politique, rien ne lit de nonce, et aucun n'est écrit.

`AddStyles` est l'escape hatch pour ce qu'un thème ne sait pas encore dire. Chaque appel ajoute, et le
CSS vient après celui du SDK, donc une règle de l'app l'emporte à chaque égalité et ne peut jamais
effacer celles du SDK par accident. Rien ne remplace le bloc du SDK : les règles du document sont au
thème, il ne reste donc rien qu'une app doive remplacer.

### Les données d'un thème sont un fichier à part

*Depuis **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class ShellResources" src="src/eQuantic.UI.Server" -->

Les données d'un thème que le runtime ne porte pas déjà ne sont pas écrites dans chaque document. Ce
sont un fichier nommé par le hash de son texte, `/_equantic/shell/<hash>.js`, que le navigateur
télécharge une fois, compressé, et garde pour chaque page qu'il visite, puisqu'il ne change jamais
sous ce nom. Le thème de Photon, que le runtime porte, ne transmet aucune donnée, que l'app l'ait
choisi ou non. Le document lui-même répond à un visiteur, et ne part compressé que pour une requête qui
ne porte aucun identifiant ([ConfigureCompression](#configurecompression)), donc ce qui y
reste est propre à la page (son markup, ses classes atomiques, son état et ses textes), plus la
feuille de style du shell. Une feuille liée retiendrait le premier rendu jusqu'à son arrivée, un
aller-retour après celui du document, donc chaque page la porte et s'affiche sans rien attendre.

### La feuille de style en lien, après la première page

*Depuis **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="UseLinkedShellStylesheet()" src="src/eQuantic.UI.Server" -->

Une app dont les visiteurs ouvrent beaucoup de documents peut plutôt lier la feuille sur chaque page
après la première.

La première page qu'ouvre un navigateur porte toujours la feuille. Une fois cette page lue, il
télécharge le fichier de la feuille, `/_equantic/shell/<hash>.css`, sans l'attendre, et garde un
cookie `eq-shell` qui le nomme. Chaque page suivante lie le fichier, et le cache du navigateur y
répond. Ce que cela apporte et ce que cela coûte :

- cela économise les octets de la feuille, environ 15 Ko avec le thème de Photon, sur chaque
  document après le premier ;
- cela écrit un cookie fonctionnel, qui nomme le fichier et rien du visiteur, et qu'une app peut
  devoir déclarer dans sa politique de confidentialité. Sous une politique de consentement aux
  cookies (`UseCookiePolicy`) sans consentement donné, rien n'est écrit et chaque page porte la
  feuille ;
- le document varie selon ce cookie, donc un CDN qui met des documents en cache doit les faire varier
  selon lui.

#### L'activer

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="bool LinkedShellStylesheet" src="src/eQuantic.UI.Server" -->

C'est un interrupteur, ici ou dans `Eq:UI` :

```csharp
builder.Services.AddUI(options => options.LinkedShellStylesheet = true);
```

## MapPage : une route déclarée à côté de tout autre point de terminaison

*Depuis **0.2.0-preview.13***  <!-- eq:since 0.2.0-preview.13 symbol="public static IEndpointRouteBuilder MapPage<TPage>" -->

```csharp
app.MapPage<HomePage>("/");
app.MapPage<DocPage>("/docs/{slug}", title: "Docs");
```

L'attribut `[Page("/route")]` reste, et pour une page dont la route fait partie de ce qu'elle EST (un
404, une connexion) il demeure la meilleure réponse. `MapPage<T>` est pour le reste : des routes qu'une
app veut lire en un seul endroit, des routes qui diffèrent entre hôtes, une page montée à un chemin que
son propre fichier n'a aucune raison de connaître. C'est aussi la **seule** façon de router une page
d'un assemblage qui n'est pas le vôtre.

Déclarez-la là où tout autre point de terminaison est déclaré, avant `app.Run()`. La route s'enregistre
aux trois endroits où une route doit exister (la table des points de terminaison, l'index des pages du
SSR et la table du client pour la navigation SPA) donc rien en aval ne peut distinguer les deux façons
de déclarer une route. Une route qui ne s'enregistre qu'à moitié est pire qu'aucune : la page sert, puis
le premier lien côté client vers elle recharge le document entier sans raison visible.

Un type qui n'est pas un composant lève au démarrage en se nommant, plutôt qu'à la première requête
vers une route que personne ne peut servir.

### Deux pages d'un même nom

*Depuis **0.2.0-preview.60***  <!-- eq:since 0.2.0-preview.60 symbol="Task<ServerRenderResult> RenderPageAsync(Type pageType" src="src/eQuantic.UI.Server" -->

Une route rend sa page par le TYPE de la page, quelle que soit la façon dont la route a été déclarée,
donc deux pages d'un même nom dans deux espaces de noms répondent chacune à sa propre route : le
`Dashboard` de l'app et un qu'une bibliothèque route, disons. Le serveur tenait ses pages par leur nom
simple, et la page enregistrée en dernier répondait aux deux routes, sans erreur. Dans un seul projet
la compilation refuse toujours deux types d'un même nom (EQ1005), puisque chacun devient un module
nommé d'après lui.

## Une page répond à HEAD comme elle répond à GET

*Depuis **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="MapGetAndHead" src="src/eQuantic.UI.Server" -->

Chaque route de page, un `[Page]` ou un `MapPage<T>`, et les modules sous `/_equantic/` répondent à un
HEAD comme ils répondent à un GET : le même statut et les mêmes en-têtes, et aucun corps (RFC 9110,
section 9.3.2), donc un moniteur de disponibilité, un vérificateur de liens ou un robot qui demande
avec HEAD lit une page telle qu'elle est.

## Une page est construite avec les services de la REQUÊTE

*Depuis **0.2.0-preview.13***  <!-- eq:since 0.2.0-preview.13 symbol="CreateComponentInstance(Type componentType, IServiceProvider services)" -->

```csharp
builder.Services.AddScoped<IOrders, Orders>();   // un DbContext, une unité de travail, le tenant courant

public sealed class OrdersPage(IOrders orders) : StatelessComponent { … }
```

Les pages et les server actions sont construites depuis `context.RequestServices`, jamais depuis le
conteneur racine de l'application : .NET refuse par conception de sortir un service à portée de la
racine, parce qu'un service à portée résolu là survit à la requête et est ensuite partagé par toutes
les suivantes.

Le chemin des server actions est là où cela compte le plus, puisque c'est précisément là que vivent
les choses à portée.

> Invisible jusqu'à ce qu'on demande au conteneur de vérifier : un conteneur construit avec les options
> par défaut sort des services à portée de la racine sans broncher, et ASP.NET Core ne valide qu'en
> Development.

Une page dont le constructeur lève le dit, avec l'exception qui l'explique.

## Middlewares

### Le point de terminaison des Server Actions

*Depuis **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class ServerActionsEndpoint" src="src/eQuantic.UI.Server" -->

`MapUI` mappe le point de terminaison des Server Actions, `POST /api/_equantic/actions`, qui répond aux appels RPC venus du navigateur. L'app n'écrit aucun autre appel pour lui.

```csharp
app.MapUI();
```

- **Anonyme pour le middleware d'autorisation, décidé par la règle du SDK.** Le point de terminaison porte `AllowAnonymous`, donc le `UseAuthorization` d'ASP.NET Core ne décide jamais une action. C'est le SDK qui la décide, pour chacune, avec la même règle qu'avant : le `[Authorize]` d'une méthode ferme le `[AllowAnonymous]` de son composant, et la fallback policy de l'app tient lieu de règle pour l'action qui ne nomme aucune exigence.
- **Il s'exécute après tout le pipeline de l'app.** `UseAuthentication`, `UseAuthorization`, `UseRequestLocalization` et tout autre middleware écrit par l'app s'exécutent avant une action, où qu'ils soient, avant ou après `MapUI` : l'endpoint s'exécute après tout le pipeline.
- **Un `GET` vers l'adresse** reçoit la réponse du point de terminaison de repli, puisque le point de terminaison n'accepte que `POST`.

Les Server Actions sont des méthodes marquées `[ServerAction]` qui s'exécutent côté serveur et renvoient des résultats au client :

```csharp
[ServerAction]
public async Task<List<Todo>> LoadTodos()
{
    using var db = new AppDbContext();
    return await db.Todos.ToListAsync();
}
```

#### Validation avant l'exécution d'une action

Avant l'exécution de l'action, le point de terminaison valide chaque argument qu'il a désérialisé avec les DataAnnotations de .NET : les attributs du paramètre lui-même, chaque attribut et `IValidatableObject` d'un modèle et, récursivement, chaque propriété qui contient un modèle et chaque élément d'une collection. Un modèle est un type des assemblies dont une action peut en recevoir un (les assemblies analysés et [ceux que l'app nomme](#un-type-dun-autre-assemblage)), et un cycle dans le graphe met fin au parcours.

```csharp
public sealed class Patient
{
    [Required] public string Name { get; set; } = "";
    public Address Address { get; set; } = new();
}

public sealed class Address
{
    [Required, RegularExpression(@"^\d{5}$")] public string PostalCode { get; set; } = "";
}

[ServerAction]
public Task Save(Patient patient, [Range(1, 100)] int page) => _patients.Save(patient);
```

Une erreur a pour clé son chemin depuis l'argument, comme `Microsoft.Extensions.Validation` les écrit : `Name`, `Address.PostalCode`, `Items[0].Name`. Un argument scalaire, ou de collection, a pour clé le nom du paramètre (`page`, `items[0].Name`), et un résultat d'`IValidatableObject` qui ne nomme aucun membre a pour clé le chemin de l'objet, vide à la racine.

Un refus est un `400` en `application/problem+json`, le `HttpValidationProblemDetails` de .NET lui-même, et l'action ne s'exécute pas. Un appel valide est traité comme avant :

```json
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "One or more validation errors occurred.",
  "status": 400,
  "errors": {
    "Name": ["The Name field is required."],
    "Address.PostalCode": ["The field PostalCode must match the regular expression '^\\d{5}$'."],
    "page": ["The field page must be between 1 and 100."]
  }
}
```

- **Culture.** Un message est écrit dans la culture de la requête, qui est celle de la page : le runtime la nomme à chaque appel. .NET fournit ses propres messages de DataAnnotations en anglais seulement. L'`ErrorMessageResourceType` et l'`ErrorMessageResourceName` d'un attribut, le resx de l'app, se résolvent dans la culture de la page.
- **Dans le navigateur**, l'appel lève `ServerValidationException` (espace de noms `eQuantic.UI.Primitives`) : `Message` est le titre du problème et `Errors` un `IReadOnlyList<FieldError>`, une entrée par message. Un `catch` C# autour de l'appel l'attrape, et tout autre échec lève comme avant. Un formulaire montre le refus sur ses champs tout seul : voir [Forms](Forms-fr).
- **Il n'y a pas moyen de le désactiver.** Une action qui doit accepter un modèle invalide, un brouillon enregistré à moitié rempli, prend un type sans les attributs.

```csharp
try { await Save(patient, page); }
catch (ServerValidationException refusal)
{
    foreach (var error in refusal.Errors) Console.WriteLine($"{error.Field}: {error.Message}");
}
```

#### Un type d'un autre assemblage

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="AllowServerActionTypesFrom(" src="src/eQuantic.UI.Server" -->

Une action reçoit les types des assemblages que l'app balaye. L'assemblage de tout autre type qu'une action reçoit est
nommé :

```csharp
options.AllowServerActionTypesFrom(typeof(OrderLine).Assembly);
```

### MapUI

Mappe le routage SPA : chaque route `[Page]` obtient un point de terminaison, et un repli sert le
shell HTML pour tout le reste.

```csharp
app.MapUI();
```

Côté client, la navigation est un routeur SPA complet : navigation sans rechargement, paramètres de
route typés, mise en page persistante par réconciliation à la navigation, gardes, prefetch et
restauration du défilement, vérifié de bout en bout par la suite Playwright.

Le repli répond à une route inconnue par un **vrai HTTP 404**, jamais par un 200 qui en a seulement
l'air, donc les robots et les moniteurs apprennent la vérité. Ce qui se rend avec ce statut :

- **La page 404 propre de l'app, quand il y en a une déclarée.** Routez une page ordinaire à écriture
  unique sur `"/404"` et elle devient la page de non-trouvé : rendue en SSR et montée côté client pour
  chaque URL inconnue, avec le thème de l'app, transpilée dans le bundle propre de l'app comme
  n'importe quelle page :

  ```csharp
  [Page("/404", Title = "Not found | My App")]
  public sealed class NotFoundScreen : StatelessComponent
  {
      public override VisualNode Build(ComponentContext context) => /* n'importe quelle page */;
  }
  ```

  Une page routée sur `"/500"` s'enregistre de la même façon : en production, quand le SSR de la page
  demandée échoue, cette page se rend avec le statut 500. Une page laissée au navigateur n'a pas
  échoué, et elle ne répond jamais à sa place.

- **Une page intégrée et stylée, sinon.** Le runtime peint une page de non-trouvé minimale et
  consciente du thème (tokens par `var(--eq-color-*)`, repli clair/sombre de l'OS quand l'app n'a
  choisi aucun thème). Le même renderer partagé soutient la page d'erreur de démarrage et l'écran
  d'accueil sans page, et aucune d'elles ne dépend de l'existence d'une feuille de styles.

Naviguer directement vers `/404` atteint une page mappée et répond 200 ; seul le repli parle 404.

### RegisterServices / RegisterEndpoints

La couture par laquelle un PAQUET étend l'app, et c'est ainsi que `UseChartJs()` et compagnie sont
faits, plutôt que quelque chose qu'une app appelle normalement :

```csharp
options.RegisterServices(services => services.AddSingleton<IMyThing, MyThing>());
options.RegisterEndpoints(endpoints => endpoints.MapGet("/_mine/thing.js", …));
```

Le premier tourne dans `AddUI()`, le second dans `MapUI()`, donc un paquet livre une méthode
d'extension et une app gagne à la fois ses services et ses routes d'une seule ligne.

### Les styles et les icônes n'ont besoin d'aucun enregistrement

Il n'y a pas d'`UseTailwind()` ni d'`UseLucideIcons()`, et la raison vaut d'être connue plutôt que
devinée :

- **Les styles** sont un seul moteur : du C# typé abaissé en classes atomiques dédupliquées,
  décrit dans [Styles](Styling-fr). Rien n'est enregistré et aucune feuille de styles d'utilitaires
  n'est récupérée. Tout CSS externe que vous apportez est l'affaire de votre propre compilation.
- **Les icônes** sont des catalogues, pas des fournisseurs : vous nommez le glyphe
  (`Icon(LucideIcons.Search)`) et le compilateur intègre celui-là. Il n'y a aucun registre où ajouter
  et aucun nom à résoudre à l'exécution. Voir [Icônes](Icons-fr).

### UseServerEvents

*Depuis **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="UseServerEvents" src="src/eQuantic.UI.Server" -->

Laisse un composant entendre ce que le serveur publie vers un topic typé, sur une connexion par page,
et dit qui peut entendre chaque topic. `MapUI()` mappe les points de terminaison. Voir
[Événements serveur](ServerEvents-fr).

```csharp
builder.Services.AddUI(options =>
{
    options.UseServerEvents(events => events
        .Topic("prices", rule => rule.AllowAnonymous())
        .Topic("room:{roomId}", rule => rule.RequireAuthorization("RoomMember")));
});
```

### UseChartJs / UseApexCharts

Active les services et les points de terminaison de scripts CDN pour les bibliothèques de graphiques.

```csharp
builder.Services.AddUI(options =>
{
    options.UseChartJs()
           .UseApexCharts();
});
```

## Rechargement à chaud (web)

Actif en Development, et sous `dotnet watch` dans tout environnement autre que Production ;
`options.HotReload` posé à `true` ou `false` décide à la place. Lancer sous `dotnet watch` sans profil de
lancement, c'est lancer en Production, et Production ne diffuse les recompilations que quand l'app dit
`HotReload = true` : lancez ainsi avec `ASPNETCORE_ENVIRONMENT=Development`, ou dites-le. Le serveur
surveille les `*.cs` de l'app, confie chaque enregistrement à un eqc qu'il garde en marche,
et dit à chaque navigateur connecté de rafraîchir par SSE (`/_equantic/hmr`). Une page écoute
exactement quand son serveur diffuse : le serveur le dit dans la configuration de la page. Le temps
de l'enregistrement à la frame qui dessine la modification est mesuré sur chaque pull request
(`scripts/measure-edit-to-view.cs`).

Le flux est la seule source de rechargements de la page, et chaque enregistrement recharge la page une
fois. `dotnet watch` injecte son propre script de rafraîchissement dans chaque page qu'il sert, qui
rechargerait la page dès que le serveur recevrait la modification, avec les modules d'avant elle : tant
que le flux tourne, la page dit à ce script qu'elle est déjà prise, et le script ne se connecte pas.

Les comportements qui rendent le circuit fiable :

- Un rechargement déclenché par le rechargement à chaud **HYDRATE** le balisage du serveur quand le
  serveur tient la modification, ce dont `dotnet watch` fait le cas ordinaire : il applique chaque
  enregistrement au serveur en marche, et la reconstruction s'annonce une fois cette modification
  arrivée, jusqu'à cinq secondes après l'enregistrement. Quand aucune modification n'atteint le serveur
  (hors de `dotnet watch`, ou un enregistrement qui ne change rien que .NET compile), la page **MONTE**
  à la place, en rendant côté client avec le nouveau code, puisqu'adopter le balisage d'avant la
  modification montrerait les anciens pixels.
- La page garde son état : les champs que son C# déclare traversent le rechargement et atteignent la
  nouvelle page, après qu'elle a hydraté, comme un changement que son rendu suivant dessine, ou avant
  qu'elle ne construise quand elle monte, chacun exactement comme le type qu'il était à chaque
  profondeur (un `long` dans une liste, les clés et les valeurs d'un dictionnaire, un `Point`, les
  stockages propres d'un record), reconstruit comme l'est l'état du serveur, et seulement dans un champ
  que la nouvelle page type encore pareil. La charge du serveur pour la page n'écrit jamais par-dessus
  un champ que le rechargement a décidé. Un champ que la modification a retiré est laissé derrière, et
  un qu'elle a ajouté garde son initialiseur. De même un champ que le rechargement ne peut pas rendre
  exactement : un tenant un NaN ou un zéro négatif, un contrôleur ou un service, un dictionnaire
  trié, une liste de records propres à l'app, ou un type que la modification a changé. Une page qui
  fait du prefetch déclare les types de ses champs au navigateur ; sur toute autre page un `long`, une
  date, un dictionnaire ou un record traverse vers un champ dont l'initialiseur est vide ou nul
  seulement là où la page le déclare, puisque rien d'autre ne dit que le code modifié l'attend encore.
- Le flux nomme l'exécution du serveur à chaque connexion, et une page qui se reconnecte à une autre
  exécution recharge : un redémarrage, celui que `dotnet watch` fait après une modification que le
  rechargement à chaud ne peut pas appliquer, atteint chaque onglet ouvert.
- Une reconstruction qui ne compile pas envoie ses erreurs, que l'overlay de développement affiche
  par-dessus la page. La page continue d'exécuter le code qu'elle a, et le prochain enregistrement qui
  compile la recharge.
- Un changement dans un fichier du propre `wwwroot` de l'app recharge aussi la page, qui l'hydrate,
  comme le ferait le script de `dotnet watch`. La sortie d'eqc est annoncée par la reconstruction qui l'a écrite.
- Le canal SSE envoie un commentaire `: ping` toutes les 20 s pour que les proxys qui coupent sur
  inactivité et Kestrel gardent la requête garée en vie ; la reconnexion propre de l'`EventSource` du
  navigateur gère les coupures passagères.
- Aucun MSBuild ne tourne pour un enregistrement. Le serveur demande une fois au MSBuild du projet,
  pendant que l'app démarre, comment lancer eqc, avec le fichier de réponses que le build écrit, et
  garde cet eqc en marche : chaque enregistrement est une compilation à laquelle il répond en une
  ligne, depuis la compilation du projet qu'il garde entre les enregistrements, avec les fichiers
  qu'un enregistrement a changés remplacés dedans. Un fichier ajouté ou retiré, ou une référence qui
  a changé, recharge la compilation. Un enregistrement qui ne change que du code à l'intérieur des
  corps ne recompile que les fichiers qu'il a changés et ceux dont la compilation les a lus, et reprend
  chaque autre fichier tel qu'il l'a compilé : modifier un écran compile cet écran. Un enregistrement
  qui change une déclaration (une signature, une constante, un attribut) compile chaque fichier. Le serveur
  possède le processus : eqc s'arrête avec le serveur, une compilation qui dépasse sa limite l'arrête,
  et l'enregistrement suivant le relance, comme après la mort d'eqc. Un enregistrement qui ne compile
  pas montre ses erreurs dans l'overlay, et le suivant compile à nouveau sans rien redémarrer. Le
  fichier du projet n'est pas de ce qu'un enregistrement change : `dotnet watch` redémarre l'app quand
  il change.
- La recompilation journalise sa durée.
- eqc écrit sa sortie sur place, un module, une carte ou un catalogue seulement quand son texte a
  changé, et retire lui-même ce qu'il a cessé de produire, seulement après avoir écrit le reste et
  d'après ce que la compilation a produit, jamais d'après l'heure d'un fichier, et `wwwroot/_equantic` est déclaré en sortie de compilation (`DefaultItemExcludes`), ce que
  `dotnet watch` ignore : une recompilation ne laisse ni la page sans ses modules, ni n'ajoute un
  fichier sur lequel `dotnet watch` s'arrêterait.
- Arrêter l'app arrête une recompilation encore en cours et termine chaque flux, donc un redémarrage
  (celui que `dotnet watch` fait après une modification que le rechargement à chaud ne peut pas
  appliquer) ne laisse ni eqc en train d'écrire à côté de la compilation suivante, ni n'attend un
  onglet ouvert.

Portée : cette chaîne rafraîchit le CLIENT, tandis que le C# propre du serveur (server actions, corps
de SSR) exécute l'assemblage chargé. Pour les modifications côté serveur, lancez sous
`dotnet watch run` : le rechargement à chaud de .NET corrige le serveur en cours d'exécution dans le
processus, et cette chaîne continue de gérer la moitié cliente.

## La surcouche d'erreurs : une pile C#, parce que le développeur a écrit du C#

Une erreur non attrapée en développement lève la fenêtre à la manière de Next.js (message, cadre de
code, pile d'appels), sauf que la pile qu'elle montre est du **C#** :
`Screens/PaymentsPage.cs:441`, avec les lignes en défaut du fichier C# rendues et surlignées. Une pile
JS minifiée est du bruit venu d'une machine que le développeur n'a jamais demandé à rencontrer.

Comment cela marche : le `.js.map` propre du bundle, qu'une compilation en Debug écrit, atterrit dans
le C# : fichier, ligne, et le texte de la source lui-même, embarqué dans la carte. Bun ne mappe le
JavaScript que jusqu'à l'intermédiaire TS, donc eqc compose cette carte avec sa propre `.ts.map` (de
TypeScript vers C#) pendant qu'il compile, en C#, sans rien d'installé. Une carte qu'eqc n'a pas pu
composer reste telle que bun l'a écrite, menant à l'intermédiaire, et eqc le signale dans le journal
de compilation ; pour ce cas le navigateur fait un second saut par la `.ts.map` à côté de
l'intermédiaire, servie en développement à `/_equantic/src-map/{name}` et répondant 404 en production.
Un cadre qui ne mappe nulle part reste étiqueté `(js)`, et un qui n'atteint que l'intermédiaire garde
sa réponse TypeScript, parce qu'une affirmation vraie sur l'endroit où le mappage s'est arrêté vaut
mieux qu'une ligne C# devinée.

La précision est au niveau de l'INSTRUCTION : le cadre atterrit sur l'instruction C# qui a levé ou qui
a appelé, le bloc d'une lambda compris (voir [Débogage](Debug-fr) pour ce qui mappe encore vers
l'instruction autour).

## Rendu côté serveur (SSR)

*Depuis **0.2.0-preview.1***  <!-- eq:since 0.2.0-preview.1 symbol="interface IServerPrefetch" -->

Quand le SSR est actif, le framework :

1. Trouve le composant `[Page]` qui correspond à la route
2. Crée l'instance du composant (avec la prise en charge de l'injection de dépendances)
3. Rassemble les dépendances d'actifs (voir [Actifs](Assets-fr))
4. Rassemble les métadonnées de SEO (voir plus bas)
5. Rend l'arbre de composants en HTML
6. Sérialise l'état pour l'hydratation côté client
7. Sert la page HTML complète

### Les données du serveur au premier rendu (`IServerPrefetch`)

Une page déclare les données dont elle a besoin, la chaîne du SSR **les attend avant de construire
l'arbre**, et les valeurs voyagent vers le navigateur pour que l'hydratation voie exactement ce que le
serveur a rendu. Le balisage porte de vrais nombres pour les robots, et le client ne fait jamais
clignoter un état vide vers un état rempli.

```csharp
public sealed class HomePage : StatelessComponent, IServerPrefetch
{
    private PackageStats _stats = PackageStats.Empty;

    [ServerOnly]
    public async Task PrefetchAsync(IServiceProvider services, CancellationToken cancellationToken)
        => _stats = await services.GetRequiredService<IPackageStats>().LoadAsync(cancellationToken);

    public override VisualNode Build(ComponentContext context) => new HeroSection(_stats);
}
```

Trois choses décident si cela marche :

- **`[ServerOnly]`** garde l'implémentation hors du bundle client, quel que soit le type qui déclare la
  méthode, donc elle peut utiliser toute la surface du serveur : `HttpClient`, EF, les services propres de
  la requête.
  Le code client qui atteint une telle méthode à travers le membre d'interface qu'elle implémente, ou la
  méthode qu'elle redéfinit, est refusé (`EQ2010`) : le navigateur appellerait un membre que le jumeau
  n'a pas. `PrefetchAsync` remplit `IServerPrefetch`, que seul le serveur appelle, donc il compile.
  Sur une **classe** cela dit la même chose du type entier, un service de compilation Roslyn, un
  préchauffage hébergé, un dépôt vivant dans le projet web : aucun module n'est émis pour lui, donc ses
  appels réservés au serveur ne sont jamais lus comme du code client (0.2.0-preview.46). Un composant passe
  au navigateur quel que soit son marquage, et une classe que le code du client nomme ne doit pas le
  porter : le build refuse ce code (`EQ2010`), pour la classe de l'application elle-même comme pour celle
  d'un projet référencé.
  Une classe, un record ou une classe statique qu'aucun composant ne nomme n'a besoin d'aucune marque :
  le build n'écrit un module que pour ce qu'un composant atteint par ce qu'il importe, donc un
  middleware, un endpoint ou un lecteur de configuration est du code serveur par inférence, et un
  `[GeneratedRegex]` que le générateur de regex implémente à côté aussi. Un composant passe au
  navigateur quel que soit son marquage, et ce qui de lui ne tourne que sur le serveur est un membre `[ServerOnly]` ou une Server Action.
- **Gardez un résultat là où la page le lit.** Un champ, une propriété automatique et un paramètre de
  constructeur primaire que le prefetch réécrit traversent tous, chacun sous le nom par lequel le code
  du navigateur le lit (plus bas).
- Cela tourne **une fois par requête, avant le premier build**, et c'est ce qui le distingue d'un
  chargement dans un gestionnaire suivi d'un `SetState`.
- **Une section stateful est dessinée avec ce que sa page a chargé.** La page est construite avant que
  son prefetch ne tourne et à nouveau après, et une position garde un `StatefulComponent` d'un build à
  l'autre. Pendant que le serveur charge les données d'une page, il ne garde que le composant qui charge
  lui-même des données : tout autre composant stateful que la page construit, `new HeroSection(_stats)`
  écrit comme un `StatefulComponent`, est construit à nouveau avec ce que la page tient une fois chargée,
  comme le navigateur le construit.

Les hôtes natifs rendent localement et ne préchargent rien : un shell Photon charge les mêmes données
avant de construire l'arbre, comme un appel explicite.

#### Une liste que la page modifie

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="takeServerData" src="src/eQuantic.UI.Runtime" -->

Ce que le serveur a chargé reste avec le composant pour lequel il l'a chargé. Quand la page ajoute,
retire ou réordonne des composants qui chargent leurs propres données, donnez une `Key` à chacun :

```csharp
public sealed class StockRow(string item) : StatelessComponent, IServerPrefetch
{
    private int _inStock;

    [ServerOnly]
    public async Task PrefetchAsync(IServiceProvider services, CancellationToken cancellationToken)
        => _inStock = await services.GetRequiredService<IStock>().CountAsync(item, cancellationToken);

    public override VisualNode Build(ComponentContext context) => Text($"{item}: {_inStock} in stock");
}

public sealed class StockList : StatefulComponent
{
    private List<string> _items = ["Bolts", "Nuts", "Washers"];

    public override VisualNode Build(ComponentContext context) =>
        Column(gap: Space.S3, children: [
            Button("Remove the first", onPressed: () => SetState(() => _items = [.. _items.Skip(1)])),
            .. _items.Select(item => StockRow(item, key: item)),
        ]);
}
```

- **Une key déplace les données avec leur composant.** Inversez la liste et chaque ligne garde son
  propre compte. Retirez la première ligne et son compte part avec elle.
- **Sans key, un composant stateless est reconnu à ses arguments.** Les lignes ci-dessus montreraient
  encore leurs propres comptes, mais une ligne que le serveur n'a jamais vue montrerait le compte que
  gardait sa place. Un composant stateful reste à sa place avec ce qu'il a chargé, comme un `State` de
  Flutter.
- **Donnez une key à ce que le layout dessine pour la page de l'adresse.** Une navigation change d'abord
  l'adresse et apporte ensuite les données de la page suivante. Avec `key: item`, la barre de l'élément
  suivant montre ses valeurs par défaut jusqu'à l'arrivée de ses propres données. Sans key, une barre
  stateless montre jusque-là les données de l'élément précédent à côté du suivant.
- **Un argument appartient toujours au parent.** Quand la page passe une nouvelle valeur à un composant,
  il la montre et garde le reste de ce qu'il a chargé.
- **Un composant dont le serveur n'a jamais vu la key montre ses valeurs par défaut**, car le navigateur ne
  peut pas exécuter son prefetch. Chargez ses données avec une Server Action et passez-les en argument.
- **Un composant qui part et revient** avec la même key et les mêmes arguments montre ce que le serveur a
  chargé pour lui.

#### À qui appartient la liste

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="ownCopy" src="src/eQuantic.UI.Runtime" -->

Une liste, un dictionnaire ou un record que garde un composant a un seul propriétaire dans le navigateur, comme en .NET :

```csharp
public sealed class Crate(List<string> packed, Action onPacked) : StatefulComponent, IServerPrefetch
{
    private string _destination = "";

    [ServerOnly]
    public async Task PrefetchAsync(IServiceProvider services, CancellationToken cancellationToken)
        => _destination = await services.GetRequiredService<IStock>().DestinationAsync(cancellationToken);

    public override VisualNode Build(ComponentContext context) =>
        Button($"Pack nuts for {_destination}", onPressed: () =>
        {
            packed.Add("Nuts");
            onPacked();
        });
}
```

- **Ce que la page passe à un composant est l'objet même de la page.** Le `packed` ci-dessus est la liste que la
  page a créée : ce que le composant y ajoute est donc aussi dans la liste de la page, et `onPacked` laisse la
  page se reconstruire.
- **Ce que le serveur a chargé est propre au composant.** Chaque instance qui le reçoit en obtient une copie
  neuve : un élément barré dans l'une est donc encore là dans la suivante qui montre les mêmes données.
- **Un prefetch qui écrit dans un argument donne au composant un objet à lui.** Le composant montre ce que le
  prefetch en a fait, et celui de la page reste tel que la page l'a créé, car le navigateur n'exécute jamais un
  prefetch. Chargez dans un champ du composant, et l'argument reste partagé.

#### Ce qui traverse, et sous quel nom

*Depuis **0.2.0-preview.60***  <!-- eq:since 0.2.0-preview.60 symbol="HydratedMemberAttribute" src="src/eQuantic.UI.Primitives" -->

La compilation note ce qu'un composant qui précharge porte vers le navigateur. Un générateur de source,
que le SDK ajoute à chaque app, lit chaque composant tel que le C# le déclare et écrit un **manifeste
d'hydratation** dans l'assemblage propre de l'app : une entrée par valeur, nommant le membre tel que le
C# le déclare. Le serveur écrit la charge depuis ces seules entrées, et eqc écrit l'adoption du jumeau
depuis les mêmes, donc chaque valeur traverse sous le nom sous lequel le jumeau la déclare, et les deux
moitiés ne peuvent pas être en désaccord.

```csharp
public sealed class StatsPage : StatelessComponent, IServerPrefetch
{
    public long Downloads { get; private set; }

    [ServerOnly]
    public async Task PrefetchAsync(IServiceProvider services, CancellationToken cancellationToken)
        => Downloads = await services.GetRequiredService<IPackageStats>().CountAsync(cancellationToken);

    public override VisualNode Build(ComponentContext context) =>
        Column(children: [Text($"{Downloads} downloads"), Quote("acme")]);
}

public sealed class Quote(string symbol) : StatelessComponent, IServerPrefetch
{
    [ServerOnly]
    public Task PrefetchAsync(IServiceProvider services, CancellationToken cancellationToken)
    {
        symbol = symbol.ToUpperInvariant();
        return Task.CompletedTask;
    }

    public override VisualNode Build(ComponentContext context) => Text(symbol);
}
```

`Downloads` traverse en `downloads`, et `symbol` en `symbol`, vers un `Quote` que le navigateur
construit avec `"acme"` exactement comme le serveur l'a fait : ce qu'il dessine après l'hydratation est
`ACME`, la valeur que le prefetch a laissée. Un délégué ne traverse pas, ni une dépendance que le
navigateur résout lui-même (voir plus bas). Une propriété avec un corps à elle ne stocke rien, donc le
navigateur la recalcule depuis les valeurs qui ont traversé.

#### Un membre a le nom de son jumeau

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class MemberNames" src="src/eQuantic.UI.Server" -->

Chaque membre d'une valeur qui atteint le navigateur, dans l'état d'une page, dans ce que répond une Server Action ou sur un
sujet, traverse sous le nom par lequel le code du navigateur le lit : le nom en C# avec sa première lettre en minuscule, quoi
qu'il y ait ensuite.

```csharp
using System.Text.Json.Serialization;

public sealed record Product(long ID, string SKU, [property: JsonPropertyName("unit_price")] decimal Price);
```

Un `Product` traverse en `{"iD":"1","sKU":"tea","price":"2.5"}`, et son `ID`, son `SKU` et son `Price` répondent dans le
navigateur ce qu'ils répondent sur le serveur. `[JsonPropertyName]` nomme un membre dans le JSON d'une API à vous, qui dit
toujours `unit_price`. Un dictionnaire marqué `[JsonExtensionData]` traverse entier, comme un membre à part entière, et revient
en dictionnaire.

#### Ce qu'une valeur calcule reste derrière

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="TwinWire" src="src/eQuantic.UI.Server" -->

Un record ou un struct de l'app traverse avec les membres qu'il a reçus, et sans ceux qu'il calcule. Le navigateur
reconstruit la valeur sur le même type, dont la propriété les calcule à nouveau :

```csharp
public record OrderLine(string Name, int Quantity, decimal Price)
{
    public decimal Total => Quantity * Price;
}
```

Une page qui tient une `List<OrderLine>` écrit le nom, la quantité et le prix de chaque ligne dans son HTML, et aucun
total : `line.Total` répond dans le navigateur ce qu'il répond sur le serveur. Ce que répond une Server Action et ce que
publie un topic sont écrits de la même façon.

- **Ce que la valeur a reçu traverse toujours :** un paramètre positionnel, une propriété avec un `set` ou un `init`, une
  que le type fixe à sa construction (`public int Made { get; } = 7;`) et une dont les accesseurs partagent un `field`.
- **Partout ailleurs, chaque membre traverse :** une valeur tenue comme `object`, une
  dans une classe, une d'un type qu'un paquet apporte et une qu'un composant générique déclare par son propre paramètre de
  type (la `List<T>` d'un `Feed<T>`).
- **Un programme à vous qui appelle une Server Action, ou lit le flux d'un topic, ne reçoit pas les membres calculés.**
  Donnez-lui un endpoint à lui avec `app.MapGet`, qui écrit chaque propriété publique comme le fait ASP.NET Core.

Un record qui dérive d'un autre arrive entier : un `long`, un `decimal`, une date ou un record que sa base déclare est
relu comme ce type, comme les membres du record dérivé lui-même.

#### Une base dans une bibliothèque de classes

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class BundleHydration" src="src/eQuantic.UI.Server" -->

Un composant porte ce qu'une de ses bases a chargé où que cette base soit déclarée, dans l'app ou dans une bibliothèque de
classes que l'app référence, et le build écrit la seconde à côté du bundle, car la bibliothèque est un autre assembly
([Ce que charge une de ses bases](BuildFlow-fr#ce-que-charge-une-de-ses-bases)).

#### Chaque champ est public

*Depuis **0.2.0-preview.43***  <!-- eq:since 0.2.0-preview.43 symbol="IsDependency" src="src/eQuantic.UI.Server" -->

La charge est écrite dans le HTML servi. Une valeur qu'un prefetch stocke est lisible par quiconque
affiche le source de la page : elle cesse d'être une « donnée du serveur » au moment où elle atterrit
dans un champ.

Chargez ce que la page **affiche**, et rien d'autre. Le jeton d'accès utilisé pour récupérer, la chaîne
de connexion derrière la requête, l'id interne dont vous n'aviez besoin que pendant le chargement :
aucun de ceux-là n'appartient à un champ.

Un secret n'appartient à aucun des deux endroits. Un `[ServerAction]` tourne sur le serveur et peut en
**utiliser** un, lire un jeton, ouvrir une connexion, appeler une API avec lui, mais sa valeur de
retour est sérialisée vers le navigateur exactement comme un champ, donc renvoyez la **réponse** et
jamais le secret qui l'a produite. La règle est la même des deux côtés : ce qui traverse est ce que la
page peut montrer.

Ce qui ne voyage **pas** est une **dépendance** : un champ dont le type est une interface hors de
`System`, que le client résout lui-même, la même règle que le compilateur applique quand il décide
qu'un paramètre de constructeur est une capacité et non une valeur. L'exclusion de `System` est
délibérée et n'est pas un détail : `IReadOnlyList<T>` est la façon dont un composant *reçoit* ses
éléments, donc sauter chaque interface supprimerait de l'état au lieu de protéger quoi que ce soit.

Tout le reste qui **peut être écrit** voyage, y compris une `string` que personne ne voulait publier,
sauf un service que le conteneur remet à une page, qui traverse comme ce que la page en lit (plus bas).
Un délégué et une valeur qui échoue à se sérialiser sont laissés dehors, mais lisez cela pour ce que
c'est, une règle de robustesse pour qu'un mauvais champ ne puisse pas vider toute la charge. Ce n'est
**pas** une protection : ne comptez jamais sur le fait qu'une valeur n'est pas sérialisable pour la
garder hors de la page.

#### Un service traverse comme ce que la page en lit

*Depuis **0.2.0-preview.60***  <!-- eq:since 0.2.0-preview.60 symbol="ServerValueEscapes" src="src/eQuantic.UI.Generators" -->

Une page est construite avec les services de la requête, et le navigateur la construit sans aucun : le
routeur construit une page sans arguments. Donc un service que le conteneur remet à une page comme
**classe** ne traverse jamais entier. Il traverse comme ce que le code côté navigateur de la page en
lit : s'il est nul, et les membres qu'il lit, jusqu'à un scalaire (un nombre, une chaîne, une date, un
enum, un GUID) ou jusqu'à une liste, un dictionnaire, un ensemble, un ensemble trié, une file, une pile
ou une liste chaînée de scalaires, qui traversent entiers et arrivent comme les collections propres du
navigateur. Un struct et une paire sont lus membre par membre aussi, puisque ce que le sérialiseur du
serveur en écrit n'est pas ce que le code du navigateur en lit. Un trié arrive dans l'ordre de son type
d'élément, comme le comparateur par défaut de .NET l'ordonne : une chaîne dans la culture courante, un
decimal ou une date par sa valeur. Et un ensemble ou un dictionnaire auquel la copie du navigateur
répondrait autrement ne traverse pas : un portant un comparateur à lui (un ensemble insensible à la
casse, lu par un `ReadOnlyDictionary` ou depuis un `ImmutableHashSet` aussi), un trié ordonné par tout
comparateur autre que celui par défaut de son type d'élément, et un ensemble d'une classe à vous, dont
rien ne peut lire l'égalité. Le serveur laisse cette lecture dehors, garde le reste de la valeur, et
le journalise.

```csharp
[Page("/login")]
public sealed class LoginPage(SiteIdentity? identity) : StatelessComponent
{
    public override VisualNode Build(ComponentContext context) =>
        Link(identity is null ? "/signin" : "/account",
            Text(identity is null ? "Sign in" : $"Signed in as {identity.DisplayName}"));
}
```

`identity` traverse en `{ "displayName": "Ada" }`, ou en `null` : le navigateur dessine la branche que
le serveur a dessinée, et l'`Authority` de l'identité, que la page ne lit jamais, n'est nulle part dans
le HTML. La compilation suit la valeur à travers un test de nullité, une lecture de membre, un motif,
une locale, un champ où la page la garde, un membre qui la renvoie, et un composant ou une méthode de
l'app qui la reçoit, dont les lectures rejoignent celles de la page. Elle ne lit que les membres que le
navigateur exécute, donc une valeur que seul `PrefetchAsync` ou un autre membre `[ServerOnly]` lit ne
traverse pas du tout.

Tout autre usage casse la compilation avec [EQ2114](Diagnostics-fr), en nommant la page, la valeur et
l'expression : une méthode appelée sur elle, la valeur passée là où la compilation n'a pas de source,
convertie en texte, comparée, énumérée, stockée dans une collection, lue par un membre qu'un type .NET
déclare sur une valeur qui ne traverse pas entière (le `Count` d'une liste ou d'un ensemble d'objets, le
`Value` d'une paire, auquel le navigateur répond depuis sa propre forme du type), lue par un type dont
le membre de ce nom est masqué par le type propre de la valeur (`new`), ou lue pendant la construction
de la page, avant que le navigateur ne l'ait. Décidez sur le serveur, dans `PrefetchAsync` ou un membre
`[ServerOnly]`, et gardez le résultat dans un champ ; ou appelez un `[ServerAction]` quand l'état du
navigateur est une entrée.

Le conteneur a le dernier mot aussi. Une valeur écrite entière qu'il remet comme service, enregistrée
comme son propre type ou comme une interface ou un type de base dont le type de la valeur dérive, est
laissée hors de la page, et le journal nomme le membre qui la tenait et le service sous lequel elle est
enregistrée : un champ typé `object` est le seul endroit où la compilation ne peut pas voir ce qu'une
valeur est.

#### Un objet que chaque côté crée y reste

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="HostHandRule" src="src/Shared" -->

Une partie de ce qu'une page garde dans un champ n'est pas une donnée. Le navigateur de routes déplace la page où il se
trouve, le contrôleur d'un éditeur ou d'un formulaire garde ce qui est saisi de ce côté, et un nœud est ce que la page
construit. Celui du serveur ne dit rien au navigateur, qui a le sien, donc un tel champ ne traverse pas, et le navigateur
commence avec celui que crée son propre code :

```csharp
[Page("/profile")]
public sealed class ProfilePage : StatefulComponent, IServerPrefetch
{
    private readonly FormController _form = new();
    private Navigator? _navigator;
    private string? _name;

    [ServerOnly]
    public async Task PrefetchAsync(IServiceProvider services, CancellationToken cancellationToken)
        => _name = await services.GetRequiredService<IProfiles>().NameAsync(cancellationToken);

    public override VisualNode Build(ComponentContext context)
    {
        _navigator = Navigator.Of(context);
        if (_name is not null && _form.Fields.Count == 0) _form.Add("name", _name);
        return Column(children: [
            new FormInput(_form, "name", "Nom"),
            Button("Accueil", onPressed: () => _navigator.Go("/")),
        ]);
    }
}
```

`_name` traverse. `_form` et `_navigator` non, et le bouton navigue. Le serveur exécute aussi `Build` avant le prefetch,
quand `_name` est encore nul, donc le formulaire reçoit son champ dès qu'il y a un nom.

La règle lit ce qu'est le type et ne demande aucun attribut : une classe du SDK qui ne peut pas être refaite à partir de
ce qu'elle répond en public reste, de même qu'une classe à vous qui en dérive, une liste, un tableau ou un tuple de ces
objets, et un record ou une classe à vous qui en reçoit toujours un, comme `record Entry(string Title, VisualNode Icon)`.
Déclarée `VisualNode?`, l'icône peut manquer, et le record traverse. Un record qui la calcule traverse aussi, comme une
propriété `Badge` qui répond `new Text(Name)` : le navigateur la calcule de nouveau. Tout autre record, struct ou classe à
vous est une donnée, et traverse.

Ce que le serveur écrirait dans un tel objet n'atteint jamais le navigateur, donc un `PrefetchAsync` ou un membre
`[ServerOnly]` qui en remplit un fait échouer le build avec [`EQ2117`](Diagnostics-fr). Gardez ce qui a été chargé dans
un champ à part, comme `_name` ci-dessus, et donnez-le à l'objet dans `Build`. Lui demander quelque chose est accepté,
comme `_navigator?.Location`, sauf par une méthode du SDK qui prend quelque chose : `Insert(text)` répond si elle a inséré,
donc une méthode qui prend un argument est lue comme un remplissage. Le build suit l'objet par les noms que le code lui
donne, une variable locale, un motif, une boucle ou le paramètre d'une lambda, dans une liste ou un objet qu'il garde
(`_editor.KeyBindings`), et dans les méthodes privées que seul le code du serveur appelle. Il ne suit pas ce qu'une méthode
de la page renvoie, ni ce que vous mettez dans une liste ou un objet à vous et relisez ensuite, ni une variable locale qui
reçoit aussi un autre objet, ni une méthode qui reçoit la page elle-même, ni une méthode que le code du navigateur appelle
aussi, qui y remplit celui du navigateur.

#### Une classe à vous revient telle quelle

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class ClassTwin" src="src/eQuantic.UI.Compiler" -->

Une classe à vous dans un champ est une donnée, et ce que le navigateur y tient est un objet de cette classe. Celui que
le code de la page a créé reste, et reçoit ce que la classe montre. Là où le champ commence vide, un objet est fait par
le constructeur de la classe, comme le fait System.Text.Json. Dans les deux cas il a ses méthodes, et une liste derrière
une propriété en lecture seule retourne dans la liste, donc ce que la page ajoute rejoint ce que le serveur a chargé :

```csharp
public sealed class Basket
{
    private readonly List<string> _lines = new();
    public IReadOnlyList<string> Lines => _lines;
    public void Add(string line) => _lines.Add(line);
}

[Page("/basket")]
public sealed class BasketPage : StatefulComponent, IServerPrefetch
{
    private Basket? _basket;

    [ServerOnly]
    public async Task PrefetchAsync(IServiceProvider services, CancellationToken cancellationToken)
        => _basket = await services.GetRequiredService<IBaskets>().OfTodayAsync(cancellationToken);

    public override VisualNode Build(ComponentContext context) => Column(children: [
        Text($"{_basket?.Lines.Count ?? 0} articles"),
        Button("Ajouter du lait", onPressed: () => SetState(() => _basket?.Add("lait"))),
    ]);
}
```

Ce qu'une classe garde pour elle n'est pas envoyé : un compteur qu'aucune propriété publique ne répond, un écouteur, un
paramètre que seules ses méthodes lisent. L'objet du navigateur a ce que son propre constructeur lui a donné. Là où
`PrefetchAsync` a changé l'un d'eux et où le code du navigateur le lit, le build échoue avec [`EQ2021`](Diagnostics-fr)
à cette ligne, et nomme le champ et la méthode qui le lit. Montrez-le par une propriété publique, ou gardez dans un
champ ce qui a été chargé et faites l'objet à partir de lui dans `Build`. Une entité avec un numéro de version privé
pour son dépôt, sur une page qui dessine ce que l'entité montre, compile. Une Server Action qui répond par un objet à
vous suit la même règle. Là où `PrefetchAsync` remet la page elle-même à du code que le build ne peut pas lire, le
`loader.Fill(this)` d'un paquet, `EQ2021` est un avertissement sur le membre qu'il a pu changer.

Un objet que le prefetch crée là où il le donne, `_counter = new Counter { Title = "a" }`, est tel que son constructeur le
laisse des deux côtés, donc un compteur que seul un clic augmente compile. Un setter qui marque l'objet en plus de garder
sa valeur, avec `_dirty = true`, est `EQ2021` là où le navigateur lit la marque, car c'est par ce setter que le navigateur
donne sa valeur à l'objet. Un membre que `[JsonIgnore(Condition = …)]` omet parce qu'il est nul ou à sa valeur par défaut
traverse quand même, sinon l'objet du navigateur garderait ce que son constructeur lui a donné.

Rien de ce qui est envoyé ne dit de quelle classe est un objet. Un membre déclaré comme une interface à vous commence
dans le navigateur tel que le code de la page le laisse, et un membre que le prefetch remplit et que le navigateur lit
est `EQ2021` aussi, comme l'est un membre déclaré comme une classe dont d'autres dérivent, là où ce que fait le
navigateur dépend de laquelle il s'agit. Déclarez la classe.

#### Un service qu'un composant reçoit par une interface

Un composant qui reçoit un service propre à l'app par son constructeur, comme interface, le reçoit sur
chaque cible à partir d'un enregistrement dans `Program.cs` :

```csharp
// Program.cs
builder.Services.AddSingleton<IWalletLedger, WalletLedger>();

// The component
public sealed class WalletApp(IWalletLedger ledger) : StatefulComponent { … }
```

Le serveur et Photon le résolvent depuis le conteneur. Le build écrit le même enregistrement dans le
navigateur : partout où le code du navigateur résout `IWalletLedger`, il construit `WalletLedger` comme
le fait le conteneur, par son constructeur public le plus large, chaque service qu'il reçoit résolu de la
même manière, et garde une instance pour un singleton (un service scoped vit aussi longtemps, puisqu'une
session du navigateur est une portée). Ainsi `WalletLedger` passe au navigateur comme tout type qu'une
page atteint, et une classe que le navigateur ne peut pas exécuter fait échouer le build à la frontière
du client, jamais à l'hydratation. Un enregistrement ne passe que là où le navigateur résout son service,
donc un service que seul le serveur utilise n'est jamais compilé pour le navigateur.

Le build refuse avec `EQ2116` un composant qui ne peut pas fonctionner sans un service que le navigateur
ne peut pas construire : un que `Program.cs` n'enregistre pas, enregistre seulement comme factory ou
instance, ou enregistre plus d'une fois. Déclarez le paramètre comme `IWalletLedger?` quand le composant
peut fonctionner sans lui.

### …et lors d'une NAVIGATION client

*Depuis **0.2.0-preview.21***  <!-- eq:since 0.2.0-preview.21 symbol="NavigationHeader" src="src/eQuantic.UI.Server" -->

Un lien à l'intérieur d'une app démarrée ne charge pas de nouveau document, mais la page qu'il ouvre a
besoin des données que charge son prefetch, sinon elle rend l'état vide qu'elle est écrite pour montrer
pendant que les données chargent, sans rien pour les charger. Son head a aussi besoin de son propre
titre et de son propre canonique : un head qui garderait ceux du document précédent serait, pour un
robot, une page affirmant que deux URL sont le même document.

Le routeur demande donc à la **route cible elle-même** les données de la page, en portant un
en-tête :

```
GET /docs/Photon        X-EQ-Navigate: 1
→ { "title": "Photon | …", "head": "<link rel=canonical …>", "state": { … } }
```

Aller à la route plutôt qu'à un point de terminaison à part est la partie porteuse : les paramètres de
route, la requête et la résolution de la page sont ceux qu'un chargement complet aurait eus, parce que
c'EST la même route. Un point de terminaison à part prenant un chemin aurait dû réimplémenter les
trois.

L'état arrive par la même porte que la charge du SSR, donc les valeurs qu'un `IServerPrefetch` a
chargées sont en place avant le premier build. Le head est corrigé **par identité**, sur l'attribut qui
nomme une balise (`name`, `property`, `rel`), jamais par ajout, sinon le canonique de la page
précédente survivrait à côté du nouveau. Un échec n'est pas fatal : la page rend alors exactement ce
qu'elle rendait avant que ceci existe.

**Cela ne dessine pas.** `PreparePageAsync` exécute le même code que le shell exécute moins le
balisage : une navigation client a déjà le composant et construit l'arbre elle-même, donc du HTML rendu
ici serait du HTML jeté. Abordable une fois par navigation, et pas du tout une fois par lien survolé,
ce dont parle la section suivante.

### Le routeur et le serveur choisissent la même page

*Depuis **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="routerDisagrees" src="src/eQuantic.UI.Runtime" -->

Le serveur dessine la page que son routage résout pour une requête, après tout ce que le middleware de l'application en a fait ; le routeur du navigateur résout une URL à partir de la seule table de routes. Quand les deux choisissent différemment, une navigation que le routeur prend en charge affiche sa page avec les données que le serveur charge pour l'autre : un site qui réécrivait `/` vers son catalogue côté serveur a vu sa page d'accueil dessiner des textes vides après un changement de langue, sans que rien n'explique pourquoi.

Le navigateur les compare donc, au chargement (la page que le document dit avoir été dessinée par le serveur) et après chaque navigation du client (le payload nomme la page du serveur, `"page": "CataloguePage"`). En développement, une page différente est une erreur dans la console :

```
[eQuantic.UI] the server drew CataloguePage, the router chose HomePage for /. …
```

La production ne dit rien. `HydrationAssert` échoue dessus dans l'un comme l'autre environnement (voir [Testing](Testing-fr)).

Pour servir une page au chemin d'une autre, déclarez-la là plutôt que de réécrire la requête : donnez à la page la route (`[Page("/")]`, ou `MapPage`), ou laissez la page que la route déclare dessiner ce que cet hôte doit montrer. Une réécriture cache le chemin à la table de routes que lit le navigateur.

### Un lien survolé arrive chaud

*Depuis **0.2.0-preview.23***  <!-- eq:since 0.2.0-preview.23 symbol="data-prefetch" src="src/eQuantic.UI.Web" -->

Pointer un lien de l'app réchauffe les deux moitiés de la navigation qu'il suggère : le bundle de la
page, et la charge ci-dessus. Le clic qui suit ne fait **aucune requête**.

Mesuré sur le site propre de ce wiki, sur un grand document : **172 ms → 28 ms** jusqu'au premier
correctif du DOM.

Trois choses doivent être vraies :

- **Un lien doit y inviter.** Le routeur réchauffe une route au survol quand son lien porte
  `data-prefetch`, et le framework en marque chaque destination interne de l'app ; une URL absolue est
  le serveur de quelqu'un d'autre et ne le porte pas.
- **La réponse réchauffée doit être TROUVÉE.** Le survol stocke la charge sous la clé même avec
  laquelle le clic la cherche. Un cache que personne n'atteint est pire que pas de cache, parce qu'il coûte la requête
  qu'il était là pour épargner, et il a l'air de fonctionner.
- **Le routeur demande une fois par lien** et avale les échecs, donc le pire cas est du travail que le
  clic allait faire de toute façon, fait un peu plus tôt.

Ce qui reste est le build propre de la page. Sur un grand document c'est l'essentiel du temps, et aucun
levier du framework ne le raccourcit : le contenu décide.

### Une page qui n'a rien trouvé (`IHandleStatus`)

*Depuis **0.2.0-preview.13***  <!-- eq:since 0.2.0-preview.13 symbol="interface IHandleStatus" -->

Une route comme `/docs/{slug}` correspond à tout slug, y compris ceux qui ne nomment aucun document. La
page rend « non trouvé », et sans ceci le serveur répond encore **200 OK**, donc le lecteur voit la
bonne chose tandis qu'on dit la mauvaise à chaque machine. Un robot indexe la page vide, un vérificateur
de liens déclare le site en bonne santé, et une sonde de disponibilité ne le remarque jamais. L'échec
est invisible exactement pour les choses dont le travail est de remarquer.

```csharp
public sealed class DocPage : StatelessComponent, IServerPrefetch, IHandleStatus
{
    private Doc? _doc;

    [ServerOnly]
    public async Task PrefetchAsync(IServiceProvider services, CancellationToken cancellationToken)
        => _doc = await services.GetRequiredService<IDocs>().FindAsync(Slug, cancellationToken);

    public int StatusCode => _doc is null ? 404 : 200;
}
```

Lu **après** le prefetch, parce que « est-ce que ceci existe » est quelque chose qu'une page apprend
d'ordinaire en le chargeant. Une page qui ne l'implémente pas répond 200, donc rien d'écrit avant ceci
ne change. Les hôtes natifs n'ont aucun statut avec lequel répondre et l'ignorent ; l'arbre est le même
dans les deux cas.

### SEO et métadonnées

*Depuis **0.2.0-preview.1***  <!-- eq:since 0.2.0-preview.1 symbol="interface IHandleMetadata" -->

Les composants implémentent `IHandleMetadata` pour du SEO dynamique :

```csharp
public class BlogPost : StatelessComponent, IHandleMetadata
{
    public void ConfigureMetadata(SeoBuilder seo)
    {
        seo.Title("Blog Post Title")
           .Description("A summary of the post...")
           .Canonical("https://example.com/blog/post")
           .OpenGraph("type", "article")
           .Twitter("card", "summary_large_image");
    }
}
```

**Méthodes de SeoBuilder :**

| Méthode                     | Description             |
| --------------------------- | ----------------------- |
| `Title(string)`             | Titre de la page        |
| `Description(string)`       | Méta description        |
| `Canonical(string)`         | URL canonique           |
| `Alternate(string, string)` | L'URL d'une langue dans le groupe de traduction (`hreflang`). Écrire la même langue deux fois la REMPLACE, donc une page écrase la politique de toute l'app pour cette langue seule |
| `AlternateDefault(string)`  | L'URL `x-default` : où atterrit un visiteur dont la langue n'a rien trouvé |
| `Image(string, string?)`    | L'image de partage. Écrit `og:image` ET `twitter:image`, plus les deux variantes `:alt` quand vous en passez une. Oublier la moitié Twitter est la raison pour laquelle une carte sort blanche dans la moitié des endroits où on la colle |
| `Keywords(string)`          | Méta mots-clés          |
| `Robots(bool, bool)`        | Directives d'indexation et de suivi |
| `OpenGraph(string, string)` | Propriété OG            |
| `Twitter(string, string)`   | Propriété de carte Twitter |

#### Ce que seul le serveur appelle reste sur le serveur

*Depuis **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class ServerContract" src="src/Shared/ServerContract.cs" -->

`ConfigureMetadata`, `ConfigureAssets` et `PrefetchAsync` n'ont besoin d'aucune marque : l'interface dit que seul le serveur
les appelle, donc le navigateur ne reçoit rien de leur code. Une méthode à vous qui prend le builder le dit avec
`[ServerOnly]` :

```csharp
public class BlogPost(Post post) : StatelessComponent, IHandleMetadata
{
    public void ConfigureMetadata(SeoBuilder seo) => Share(seo.Title(post.Title));

    [ServerOnly]
    private static void Share(SeoBuilder seo) => seo.Twitter("card", "summary_large_image");
}
```

Une interface à vous dit la même chose de tous ceux qui l'implémentent : marquez sa méthode `[ServerOnly]`.

#### Les défauts de toute l'app, et une page qui les écrase

Le shell déclare ce que chaque page devrait dire sauf si elle dit autrement ; le `ConfigureMetadata`
propre d'une page l'écrase **par clé**, donc les deux n'apparaissent jamais ensemble.

```csharp
builder.Services.AddUI(options => options
    .ConfigureHtmlShell(shell =>
    {
        shell.Title = "Acme";
        shell.ConfigureMetadata(seo => seo
            .Image("https://acme.test/og-default.png", "Acme")
            .Twitter("card", "summary_large_image"));
    }));
```

Une page redéclare alors seulement ce qui diffère, et le type de carte et l'image de repli ci-dessus
survivent intacts :

```csharp
public void ConfigureMetadata(SeoBuilder seo) =>
    seo.Title("Playground")
       .Description("Write a component in C#, press Run…")
       .Canonical("https://acme.test/playground")
       .Image("https://acme.test/og-playground.png");
```

Les métadonnées du shell amorcent la même collection dans laquelle la page écrit, donc une app avec
une description globale et une page avec la sienne livrent **une** `<meta name="description">`, celle
de la page.

`AddHeadTag` reste la sortie de secours pour du balisage vraiment brut (un `<link rel="icon">`, un bloc
JSON-LD). Tout ce qui a une clé de métadonnée appartient à `ConfigureMetadata`, sinon cela ne peut pas
être écrasé.

#### Le titre et la description d'une route

Une route déclare le titre et la description de son document là où elle est déclarée, et une page qui
sait mieux le dit dans `ConfigureMetadata`. L'ordre est les mots propres de la page, puis ceux de sa
route, puis ceux de l'app, pareil sur un chargement complet et sur une navigation client (*Depuis
0.2.0-preview.60*) :

```csharp
[Page("/orders", Title = "Orders | Acme", Description = "Every order, newest first")]
[Page("/orders/archive", Title = "Archive | Acme")]
public sealed class OrdersPage : StatelessComponent { … }

app.MapPage<ReportPage>("/report", title: "Report | Acme");
```

Chaque route donne son propre titre, donc une page déclarée à deux routes est titrée par celle par
laquelle on l'a atteinte.

Une navigation client remplace les métadonnées du head comme un ensemble : chaque balise que les
métadonnées écrivent est marquée, et l'ensemble de la page suivante prend la place de celui de la
précédente, son groupe de traduction compris, donc une description ou un canonique que la page suivante
n'a pas ne reste pas derrière. Une page que le serveur ne rend pas répond quand même au titre et à la
description de sa route sur une navigation, et de même une page qui répond avec un statut à elle (un
404 par `IHandleStatus` pour du contenu qui n'existe pas).

#### hreflang, une politique pour chaque page

*Depuis **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="UseAlternateLinks" src="src/eQuantic.UI.Server" -->

Un site localisé qui ne dit jamais quelle URL est quelle langue est un site qu'un robot indexe comme
des doublons l'un de l'autre, et il ne se plaint jamais : les pages se classent l'une contre l'autre et
la traduction que personne n'a demandée est celle qui apparaît. Le correctif est
`rel="alternate" hreflang`, et c'est un fait de TOUTE L'APP, pas un fait par page, donc l'app déclare
la politique d'URL une fois :

```csharp
builder.Services.AddUI(options => options
    .UseAlternateLinks(AlternateUrls.PathPrefix(), "en", "pt-BR", "es"));
```

Chaque page porte alors le groupe entier :

```html
<link rel="alternate" hreflang="en" href="https://acme.test/en/pricing">
<link rel="alternate" hreflang="pt-BR" href="https://acme.test/pt-BR/pricing">
<link rel="alternate" hreflang="es" href="https://acme.test/es/pricing">
<link rel="alternate" hreflang="x-default" href="https://acme.test/en/pricing">
```

Les trois règles que la norme impose sont appliquées ici plutôt que laissées à l'app, parce que chacune
échoue en silence quand elle est cassée :

- **L'ensemble inclut la page ELLE-MÊME.** Un groupe qui omet la page courante est jeté entier, donc
  une page annonce toujours sa propre langue aussi, et chaque traduction porte l'ensemble identique.
- **Chaque URL est absolue.** Un `hreflang` relatif a l'air correct dans le balisage et est jeté par
  tous les robots, donc une politique qui répond `/es/pricing` reçoit le schéma et l'hôte de la
  requête.
- **`x-default` nomme où atterrit un visiteur qui n'a rien trouvé.** Il suit la culture par défaut
  propre de l'app quand le middleware en a partagé une, et sinon la première langue nommée.

Deux formes d'URL viennent prêtes, et l'une ou l'autre peut être échangée contre une lambda quand un
site l'écrit à sa façon (un sous-domaine, ou un slug qui est simplement une autre page) :

| Politique                           | Forme                        |
| ----------------------------------- | ---------------------------- |
| `AlternateUrls.PathPrefix()`        | `/pt-BR/pricing`, la forme que Google recommande ; un segment qui nomme déjà une culture est REMPLACÉ, pas empilé |
| `AlternateUrls.QueryString()`       | `/pricing?culture=pt-BR`, le reste de la requête survit, seule la clé de culture est remplacée |
| `r => …`                            | N'importe quoi, depuis `r.Culture` et `r.Request` ; une réponse relative est quand même rendue absolue |

```csharp
options.UseAlternateLinks(r => $"https://{r.Culture.ToLowerInvariant()}.acme.test{r.Request.Path}");
```

**Nommez les langues** sauf si l'app partage ses options de localisation par l'injection de
dépendances. La surcharge que presque toute app utilise, `app.UseRequestLocalization(o => …)`,
construit ses options en ligne et n'enregistre rien, donc demander au conteneur répond avec le défaut
invariant et le head sort vide. Une app qui appelle `services.Configure<RequestLocalizationOptions>(…)`
puis l'`app.UseRequestLocalization()` sans argument garde une seule liste et peut laisser les noms
dehors.

Une page peut encore écraser une langue de son côté : `seo.Alternate("pt-BR", "…/precos")` remplace la
réponse de l'app pour cette langue et laisse le reste du groupe intact, et c'est ce qui rend une
politique de toute l'app sûre à activer pour un site avec une poignée de slugs traduits.

Rien n'est émis quand l'app n'a déclaré aucune politique, ou quand elle a une seule langue : un groupe
de traduction d'un seul affirme que la page n'existe dans aucune autre langue, ce qui est une
affirmation, pas une absence.

La façon recommandée d'enregistrer les fonctionnalités d'UI est dans le bloc fluide d'`AddUI` :

```csharp
builder.Services.AddUI(options =>
{
    options
        .UseChartJs()
        .UseApexCharts()
        .ScanAssembly(typeof(Program).Assembly);
});
```

Ordre des middlewares :

```csharp
app.UseStaticFiles();
app.UseRouting();
app.MapUI();               // Repli SPA + points de terminaison des paquets (en dernier)
```
