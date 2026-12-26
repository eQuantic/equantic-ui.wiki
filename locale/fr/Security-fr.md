# Sécurité et Server Actions

> 🌐 Cette page en : [English](Security) · [Português](Security-pt-BR) · [Español](Security-es) · **Français** · [Deutsch](Security-de)

eQuantic.UI facilite la communication entre le client et le serveur par les **Server Actions**, tout en garantissant que ce pont est sûr par défaut.

## ⚡ Server Actions

Une Server Action est une méthode C# définie dans un composant, qui peut être invoquée directement depuis le navigateur. Le compilateur génère automatiquement le pont d'appel (Fetch API) et le middleware du serveur résout l'exécution.

### Exemple :

```csharp
[ServerAction]
[Authorize(Roles = "Admin")]
public async Task<bool> DeleteUser(Guid userId) {
    // Logique exécutée seulement sur le serveur
    return await _users.Delete(userId);
}
```

### Combien de temps le navigateur attend

Le navigateur attend une action 30 secondes, puis abandonne l'appel : l'`await` de la page lève
« Server action timed out », alors que le serveur continue et termine le travail, sauf si l'action prend un
`CancellationToken`, que le serveur annule alors ([Arrêter une action](WhereCodeRuns-fr#arrêter-une-action)). Une action lente mais
bornée indique sa propre attente, en secondes (*depuis 0.2.0-preview.73*) :

```csharp
[ServerAction(TimeoutSeconds = 120)]
public async Task<Report> BuildReport(int year) {
    // Un rapport qui prend une ou deux minutes
    return await _reports.Build(year);
}
```

Le build lit la valeur comme une constante (`2 * 60` et une `const` comprises) et l'appel la transmet au
navigateur. 0, ou aucune valeur, garde les 30 secondes, et une valeur inférieure à 0 ou supérieure à 600
fait échouer le build avec [`EQ2017`](Diagnostics-fr). Le serveur du SDK ne limite aucune action, mais
les délais de l'application elle-même (`UseRequestTimeouts`) et un proxy inverse devant elle peuvent couper la requête plus
tôt (beaucoup la coupent à 60 ou 100 secondes). Un travail sans borne doit répondre tout de suite et envoyer son résultat plus tard, par un
[`ServerTopic<T>`](ServerEvents-fr).

## 🔒 Une page qui exige une autorisation

*Depuis **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="WithPageAuthorization" src="src/eQuantic.UI.Server" -->

```csharp
[Page("/backoffice/queue")]
[Authorize(Policy = "Backoffice")]
public sealed class VerificationQueuePage : StatefulComponent, IServerPrefetch { … }
```

Les mêmes `[Authorize]` et `[AllowAnonymous]` qu'une Server Action accepte gardent une page. Sa route
les porte comme métadonnées d'endpoint, comme le ferait `RequireAuthorization`, donc l'autorisation
d'ASP.NET Core décide avec les schémas et les politiques que l'application a configurés
(`AddAuthentication`, `AddAuthorization`) :

- un chargement complet anonyme est challengé par le schéma par défaut, la redirection OpenID Connect
  vers la connexion, par exemple ;
- une visiteuse connectée sans la politique reçoit un 403 ;
- une navigation client vers la page reçoit un 401 ou un 403 au lieu de la page, et le routeur charge
  alors la route en entier, si bien que le challenge ou le 403 se produit comme à n'importe quelle
  visite ;
- une requête refusée n'atteint jamais la page : son `IServerPrefetch` ne tourne pas, et aucun de ses
  champs n'est écrit dans le HTML.

`[Authorize]` sans politique demande seulement une visiteuse connectée. Sous une `FallbackPolicy`
applicable à toute l'application, une page marquée `[AllowAnonymous]` (la page de connexion) se sert
toujours, ainsi que le runtime et les modules de page dont elle a besoin. Un `[Authorize]` au niveau de
la classe garde la page en plus de ses Server Actions.

Aux pages 404 et 500 qu'une application enregistre on pose la même question avant de les dessiner à la
place d'une route, comme le font leurs propres routes : une page qui ne nomme aucune exigence est sous
la `FallbackPolicy`, la requête est la ressource de la politique, et une page que la visiteuse n'a pas
le droit de voir n'est pas dessinée, et son `IServerPrefetch` ne tourne pas non plus.

## 🛡️ Couches de protection

### 1. Autorisation (RBAC)

*Depuis **0.2.0-preview.68***  <!-- eq:since 0.2.0-preview.68 symbol="long MaxRequestBodySize { get; set; }" src="src/eQuantic.UI.Server" -->

Une Server Action est autorisée par la même règle qu'une page : le `[Authorize]` et le `[AllowAnonymous]` du SDK et ceux d'ASP.NET Core, combinés en une seule politique et décidés par l'autorisation de l'application elle-même, avec les schémas et les politiques qu'elle a configurés.

- Une action lit les attributs de son composant puis ceux de sa méthode, et le plus proche l'emporte : un `[AllowAnonymous]` sur la méthode l'ouvre, quoi qu'exige son composant, et un `[Authorize]` sur la méthode la ferme, quel que soit le `[AllowAnonymous]` que porte son composant. Deux `[Authorize]` sur une méthode sont exigés tous les deux.
- Les `AuthenticationSchemes` de la politique sont authentifiés : l'action d'une page qui exige le schéma `Staff` ne s'exécute pas pour un utilisateur que le schéma par défaut a authentifié.
- Une action qui ne déclare aucune exigence relève de la `FallbackPolicy` de l'application, comme un endpoint : une application qui en définit une protège toute action qu'elle n'ouvre pas avec `[AllowAnonymous]`.
- La politique est évaluée avec la requête comme ressource, comme celle d'une page.
- Un appelant non authentifié reçoit `401 Unauthorized`, un appelant qui ne satisfait pas la politique `403 Forbidden`, et l'action ne s'exécute pas. La réponse dit seulement « Access denied. » : les rôles et les politiques non satisfaits restent dans le journal du serveur.

La page dans laquelle un composant est dessiné n'est pas une chose qu'une requête puisse prouver, donc une action n'est pas autorisée par elle : un composant qui sert une page protégée porte lui-même le `[Authorize]` de la page, ou la `FallbackPolicy` de l'application le couvre. `AddUI` enregistre les services d'autorisation d'ASP.NET Core dont cela a besoin, et ne change rien de ce que l'application a enregistré.

### 2. Validation du payload

Pour prévenir les attaques par injection et la consommation excessive de ressources :

- **JSON seulement** : un corps d'un autre content type est refusé avec `415`, avant d'en lire quoi que ce soit.
- **Limite de taille** : tout corps est lu à travers un plafond, 1 Mo sauf si l'application en dit un autre, et celui qui le dépasse est refusé avec `413`, même lorsqu'un middleware antérieur a déjà commencé à lire la requête :

```json
{
  "Eq": {
    "ServerActions": {
      "MaxRequestBodySize": 4194304
    }
  }
}
```

- **Liste blanche de types** : la désérialisation des arguments est restreinte à des types connus et sûrs, ce qui prévient les attaques par désérialisation non sûre. Des arguments mal formés sont la faute de l'appelant : ils répondent `400` et laissent un avertissement dans le journal, pas une erreur.
- **DataAnnotations** : les attributs des arguments sont validés avant l'exécution de l'action, et une violation répond `400` avec les chemins et les messages des champs, sans exécuter. La forme est dans [Server Integration](ServerIntegration-fr). Il n'y a pas moyen de le désactiver : une action qui doit accepter un modèle invalide prend un type sans les attributs.
- **Fichiers** : un `UploadedFile` est lié à l'enregistrement du téléversement sur le serveur seulement lorsqu'il est un paramètre propre de l'action. Un fichier dans une autre valeur (un DTO, une liste) est refusé, car il serait ce que l'appelant a écrit : recevez le fichier comme un paramètre à part.
- **Le résultat** est écrit comme le type que l'action déclare : une entité renvoyée là où un résumé est déclaré envoie les champs du résumé.

### 3. Enregistrement des actions

Seules les méthodes marquées explicitement `[ServerAction]` peuvent être invoquées. Il n'est pas possible d'appeler n'importe quelle méthode publique arbitraire via l'API, ce qui garantit que la surface d'attaque est maîtrisée.

L'id d'une action est le nom complet de son composant et le nom de l'action (`MyApp.Pages.Orders/Export`), écrit par le compilateur et enregistré par le serveur à partir de la même déclaration, si bien que deux composants du même nom ne partagent jamais un id. Deux méthodes sous un même id (deux surcharges, ou deux `Name` identiques) arrêtent l'application au démarrage, en les nommant toutes deux. L'id d'un appelant arrive au journal sur une seule ligne, et un id inconnu répond « Action not found. » sans être répété.

### 4. D'où venait la requête

*Depuis **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="AllowServerActionOrigins" src="src/eQuantic.UI.Server" -->

Une Server Action refuse une requête que la page d'un autre site envoie, avant d'en lire quoi que ce soit. Le navigateur dit d'où une requête est venue, et l'endpoint répond `403 Forbidden` quand :

- l'`Origin` n'est ni l'hôte propre de l'application ni une origine que l'application autorise, l'`Origin: null` opaque compris ;
- il n'y a pas d'`Origin`, et `Sec-Fetch-Site` dit `cross-site` ou `same-site`.

Une requête sans aucun des deux en-têtes n'est pas celle d'un navigateur, et elle tourne. L'hôte propre de l'application est le `Host` de la requête : derrière un proxy qui le réécrit, `app.UseForwardedHeaders()` le restaure depuis les proxies auxquels l'application fait confiance, et un `X-Forwarded-Host` brut n'est jamais lu. L'hôte et le port sont comparés, pas le schéma, et un `Host` sans port représente le port par défaut de l'origine, donc une application derrière un proxy qui termine TLS n'a besoin d'aucun réglage.

Une page servie depuis un autre domaine que ses actions liste cette origine, dans `appsettings.json` :

```json
{
  "Eq": {
    "ServerActions": {
      "AllowedOrigins": [ "https://admin.example.com" ]
    }
  }
}
```

ou dans `Program.cs` :

```csharp
builder.Services.AddUI(options => options.AllowServerActionOrigins("https://admin.example.com"));
```

Chaque origine est `scheme://host[:port]`, sans chemin ni query. Une qui ne l'est pas arrête l'application au démarrage, en nommant la valeur.

### 5. Le document de la page

Le document que le serveur envoie pour une page porte ce que les cookies du visiteur ont choisi (thème, densité, culture) et, quand la page est rendue sur le serveur, l'état de la page elle-même. Trois règles valent pour lui, et l'app n'écrit rien pour aucune d'elles :

- **Chaque valeur est écrite une fois.** Le markup rendu sur le serveur, l'état et la configuration du client remplissent le modèle du document en une seule passe, donc le texte qu'un visiteur a saisi est écrit tel qu'il est arrivé, même quand il ressemble à l'un des marqueurs du modèle.
- **Il n'est jamais conservé.** Toute réponse de la route d'une page, le document et l'état qu'une navigation demande, est envoyée avec `Cache-Control: no-store`, donc aucun cache du navigateur, proxy ou CDN ne garde la page d'un visiteur pour le suivant.
- **Il ne part compressé que quand rien en lui n'est au visiteur** (*depuis 0.3.0-preview.2*). Une réponse compressée qui contient un secret à côté d'un texte choisi par un autre site livre le secret par sa taille (BREACH). Le document d'une page et le JSON d'une action ne sont compressés que pour une requête qui ne porte rien de ce qu'un navigateur joint de lui-même (un cookie que le SDK ne connaît pas, un en-tête `Authorization`, un certificat client, un utilisateur connecté), c'est-à-dire une requête que n'importe qui pourrait envoyer et dont il pourrait lire la réponse. [ConfigureCompression](ServerIntegration-fr#configurecompression) donne les cookies que le SDK connaît et la façon dont une app déclare les siens.

### 6. Ce que la page peut exécuter

*Depuis **0.2.0-preview.68***  <!-- eq:since 0.2.0-preview.68 symbol="UseContentSecurityPolicy" src="src/eQuantic.UI.Server" -->

Une Content-Security-Policy indique au navigateur quels scripts, styles et connexions une page peut utiliser, de sorte qu'un script glissé dans la page ne s'exécute pas. Une ligne dans `Program.cs` en active une stricte :

```csharp
builder.Services.AddUI(options => options.UseContentSecurityPolicy());
```

L'app n'écrit ni politique, ni nonce, ni hôte de script. Le SDK les dérive :

- **Un nonce par requête.** Chaque script et chaque style que le shell écrit le porte, comme chaque style que le runtime crée, et `'strict-dynamic'` admet ce que ces scripts chargent. Un attribut `style` est admis à part, puisqu'il ne peut pas exécuter de script. Une app sans la politique ne reçoit aucun nonce, puisque rien ne le lirait.
- **Ce dont les intégrations ont besoin.** `UseGtm` déclare lui-même les hôtes de Google.
- **Ce dont une boucle de développement a besoin.** Sous `dotnet watch`, dont le propre script n'est admis par aucun nonce, la politique signale et ne refuse rien, et le journal de démarrage la nomme.
- **Ce que le navigateur refuserait de toute façon.** Un handler inline écrit par l'échappatoire (`OnClientClick`, `OnLoad` ou une clé `on…` de `CustomAttributes`) fait échouer le build avec [EQ2115](Diagnostics-fr), dans l'app et dans chaque projet qu'elle référence.

L'app déclare seulement ce dont son propre code a besoin, comme une autre origine que son code appelle ou un site qui peut encadrer ses pages, et ce qui varie selon l'environnement, comme le mode rapport seul sur une app en production d'abord : [UseContentSecurityPolicy](ServerIntegration-fr#usecontentsecuritypolicy) couvre les deux.

La suite de bout en bout du dépôt (`tests/e2e/tests/content-security.spec.ts`) charge chaque page du sample du tableau de bord sous la politique appliquée dans Chromium, par adresse et par navigation, et échoue à la première violation, en nommant la directive et ce qu'elle a refusé.

## 📡 Protocole de communication

La communication se fait par HTTP POST vers l'endpoint réservé `/api/_equantic/actions`.

- **Payload** : contient l'ID unique de l'Action et la liste des arguments sérialisés.
- **Réponse** : renvoie l'objet résultat ou une erreur structurée.
