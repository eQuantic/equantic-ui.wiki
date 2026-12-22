# Connexion

> 🌐 Cette page en : [English](SignIn) · [Português](SignIn-pt-BR) · [Español](SignIn-es) · **Français** · [Deutsch](SignIn-de)

Une app eQuantic.UI connecte ses visiteurs avec l'authentification propre d'ASP.NET Core : les mêmes
schémas, cookies, rôles et politiques que n'importe quelle app ASP.NET Core utilise. Cette page
construit une connexion par cookie : une page qui demande un e-mail et un mot de passe, une Server
Action qui les vérifie et connecte le visiteur, des pages que seul un visiteur connecté peut ouvrir,
et la déconnexion. Avec un fournisseur d'identité, comme Microsoft Entra ID, Auth0 ou Keycloak, la
page du fournisseur remplace la vôtre :
[la dernière section](#se-connecter-avec-un-fournisseur-didentité) montre comment.

## Activer l'authentification

```csharp
// Program.cs
using Microsoft.AspNetCore.Authentication.Cookies;

builder.Services
    .AddAuthentication(CookieAuthenticationDefaults.AuthenticationScheme)
    .AddCookie(options => options.LoginPath = "/login");
builder.Services.AddAuthorization();
builder.Services.AddSingleton<Accounts>();

var app = builder.Build();

app.UseStaticFiles();
app.UseAuthentication();
app.UseAuthorization();
app.MapUI();
```

`UseAuthentication` et `UseAuthorization` se placent n'importe où avant que `MapUI` ne s'exécute, si bien que
les pages et les actions savent qui demande. Sous une fallback policy qui exige un visiteur connecté, une action
marquée `[AllowAnonymous]` reste ouverte : la règle propre du SDK la décide, pas le défi de la politique. `LoginPath` est l'endroit où est envoyé un visiteur qui
n'est pas connecté. `Accounts` est la liste d'utilisateurs propre à l'app, montrée
[plus bas](#vérifier-un-mot-de-passe).

## Les pages pour visiteurs connectés

```csharp
[Page("/account")]
[Authorize]
public sealed class AccountPage : StatefulComponent
{
    public override VisualNode Build(ComponentContext context) => Text("Your account", TypeRole.Title);
}
```

Un visiteur qui n'est pas connecté et ouvre `/account` est envoyé vers `/login?ReturnUrl=%2Faccount`,
et la page n'est jamais construite pour lui : ses données ne sont pas chargées, et rien d'elle
n'atteint le HTML. `[Authorize(Roles = "Admin")]` ou `[Authorize(Policy = "...")]` en demande
davantage, et un visiteur connecté qui ne l'a pas reçoit un 403. `[Authorize]` sur une page garde
aussi ses Server Actions, et une action peut porter le sien : [Sécurité](Security-fr) donne les
règles.

## La page de connexion

```csharp
using System.Security.Claims;
using Microsoft.AspNetCore.Authentication;
using Microsoft.AspNetCore.Authentication.Cookies;

[Page("/login", Title = "Sign in")]
[AllowAnonymous]
public sealed class LoginPage : StatefulComponent
{
    private readonly FormController _form = new();

    public LoginPage()
    {
        _form.Add("email", rules: [Rules.Required(), Rules.Email()]);
        _form.Add("password", rules: [Rules.Required()]);
        _form.Changed += () => SetState(() => { });
    }

    // Tourne sur le serveur : vérifie le mot de passe et écrit le cookie de connexion.
    [ServerAction]
    public async Task<bool> SignIn(string email, string password)
    {
        var account = GetService<Accounts>()!.Check(email, password);
        if (account is null) return false;

        var identity = new ClaimsIdentity(
            [new Claim(ClaimTypes.Name, account.Name), new Claim(ClaimTypes.Email, account.Email)],
            CookieAuthenticationDefaults.AuthenticationScheme);
        var http = GetService<IHttpContextAccessor>()!.HttpContext!;
        await http.SignInAsync(new ClaimsPrincipal(identity));
        return true;
    }

    private async Task Submit(ComponentContext context)
    {
        var signedIn = await SignIn(_form.Field("email")!.Value, _form.Field("password")!.Value);
        if (!signedIn)
        {
            _form.ApplyServerErrors([new FieldError("password", "That email and password do not match.")]);
            return;
        }

        // Retour à la page qui a demandé une connexion, si elle appartient à ce site.
        var back = context.Route.Query("ReturnUrl");
        var local = back is not null && back.StartsWith('/') && !back.StartsWith("//", StringComparison.Ordinal);
        Navigator.Of(context).Go(local ? back! : "/todos");
    }

    public override VisualNode Build(ComponentContext context) =>
        Column(gap: Space.S3, children: [
            Text("Sign in", TypeRole.Title),
            new FormInput(_form, "email", "Email"),
            new FormInput(_form, "password", "Password") { Obscure = true },
            new FormSubmit(_form, "Sign in", () => Submit(context)),
        ]);
}
```

- **`[AllowAnonymous]`** garde la page ouverte à tous, même dans une app dont la politique
  d'autorisation demande un visiteur connecté partout ailleurs.
- **Le formulaire** est celui du framework : un `FormController` tient les champs et leurs règles, et
  `FormInput` et `FormSubmit` les dessinent. `Obscure = true` masque ce qui est tapé dans le champ du
  mot de passe. [Formulaires](Forms-fr) les couvre.
- **`SignIn` tourne sur le serveur.** Elle vérifie le mot de passe et appelle `SignInAsync`, qui
  écrit le cookie de connexion dans la réponse de l'action. Le navigateur le garde et l'envoie avec
  chaque requête qui suit. `GetService<IHttpContextAccessor>()` est la façon dont une action atteint
  sa requête ; `AddUI` enregistre l'accesseur.
- **Un mauvais mot de passe** revient sous forme de `false`, et `ApplyServerErrors` affiche le message
  sous le champ du mot de passe. Dire lequel des deux était faux apprendrait à un inconnu quels
  e-mails ont un compte.
- **`ReturnUrl`** est l'endroit où allait le visiteur. La page n'y retourne que lorsqu'il s'agit d'un
  chemin de ce site : un lien vers `/login?ReturnUrl=//another.site` ne doit pas envoyer un visiteur
  qui vient de se connecter vers la page de quelqu'un d'autre.

## Vérifier un mot de passe

L'app garde un hash de chaque mot de passe, jamais le mot de passe. Le `PasswordHasher`
d'ASP.NET Core en écrit et en vérifie un, sans paquet à ajouter :

```csharp
using Microsoft.AspNetCore.Identity;

public sealed record Account(string Email, string Name, string PasswordHash);

public sealed class Accounts
{
    private static readonly PasswordHasher<Account> Hasher = new();
    private readonly List<Account> _accounts = [];

    public void Register(string email, string name, string password)
    {
        var account = new Account(email, name, "");
        _accounts.Add(account with { PasswordHash = Hasher.HashPassword(account, password) });
    }

    public Account? Check(string email, string password)
    {
        var account = _accounts.FirstOrDefault(a => string.Equals(a.Email, email, StringComparison.OrdinalIgnoreCase));
        return account is not null
            && Hasher.VerifyHashedPassword(account, account.PasswordHash, password) != PasswordVerificationResult.Failed
            ? account
            : null;
    }
}
```

Celle-ci garde ses comptes en mémoire, ce qui suffit pour essayer la page. Une vraie app les garde
dans une base de données, ou utilise ASP.NET Core Identity, qui prend aussi en charge la confirmation
d'un e-mail, la réinitialisation d'un mot de passe et le verrouillage d'un compte après des tentatives
échouées.

## Qui est connecté

Le navigateur n'a aucune requête à interroger, donc une page apprend qui est connecté sur le serveur,
dans son prefetch, et garde ce qu'elle affiche dans un champ :

```csharp
[Page("/account")]
[Authorize]
public sealed class AccountPage : StatefulComponent, IServerPrefetch
{
    private string _name = "";

    [ServerOnly]
    public Task PrefetchAsync(IServiceProvider services, CancellationToken cancellationToken)
    {
        _name = services.GetRequiredService<IHttpContextAccessor>().HttpContext?.User.Identity?.Name ?? "";
        return Task.CompletedTask;
    }

    public override VisualNode Build(ComponentContext context) =>
        Text($"Signed in as {_name}", TypeRole.Title);
}
```

Seul `_name` atteint le navigateur. Le cookie et le reste des claims du visiteur restent sur le
serveur. Une Server Action lit le visiteur de la même façon, à partir de `HttpContext.User`, pour ne
charger ou ne modifier que ce qui lui appartient.

## Se déconnecter

```csharp
[ServerAction]
public Task SignOut() => GetService<IHttpContextAccessor>()!.HttpContext!.SignOutAsync();

private async Task SignOutAndLeave(ComponentContext context)
{
    await SignOut();
    Navigator.Of(context).Go("/login");
}

// Dans Build :
Button("Sign out", Variant.Outline, onPressed: () => _ = SignOutAndLeave(context))
```

`SignOutAsync` retire le cookie dans la réponse de l'action, si bien que la prochaine page que le
visiteur ouvre est demandée au nom de quelqu'un qui n'est pas connecté.

## Se connecter avec un fournisseur d'identité

Avec OpenID Connect, le fournisseur affiche la page de connexion et l'app ne garde que le cookie.
Ajoutez le paquet dans la version de votre .NET, `10.0.*` pour une app sur `net10.0` (la plus récente
cible un .NET plus récent, et la restauration la refuse) :

```bash
dotnet add package Microsoft.AspNetCore.Authentication.OpenIdConnect --version "10.0.*"
```

Enregistrez ensuite les deux schémas :

```csharp
// Program.cs
using Microsoft.AspNetCore.Authentication.Cookies;
using Microsoft.AspNetCore.Authentication.OpenIdConnect;

builder.Services
    .AddAuthentication(options =>
    {
        options.DefaultScheme = CookieAuthenticationDefaults.AuthenticationScheme;
        options.DefaultChallengeScheme = OpenIdConnectDefaults.AuthenticationScheme;
    })
    .AddCookie()
    .AddOpenIdConnect(options =>
    {
        options.Authority = builder.Configuration["Auth:Authority"];
        options.ClientId = builder.Configuration["Auth:ClientId"];
        options.ClientSecret = builder.Configuration["Auth:ClientSecret"];
        options.ResponseType = "code";
    });
```

Un visiteur qui ouvre une page `[Authorize]` est alors envoyé vers le fournisseur, et revient
connecté. L'app n'a besoin d'aucune page de connexion et ne garde aucun mot de passe. Les pages,
`[Authorize]`, le prefetch qui lit `HttpContext.User` et les Server Actions restent exactement comme
plus haut.
