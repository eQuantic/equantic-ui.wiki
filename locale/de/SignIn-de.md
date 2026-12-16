# Anmeldung

> 🌐 Diese Seite auf: [English](SignIn) · [Português](SignIn-pt-BR) · [Español](SignIn-es) · [Français](SignIn-fr) · **Deutsch**

Eine eQuantic.UI-App meldet ihre Besucher mit der eigenen Authentifizierung von ASP.NET Core an:
denselben Schemata, Cookies, Rollen und Richtlinien, die jede ASP.NET-Core-App verwendet. Diese Seite
baut eine Anmeldung mit einem Cookie: eine Seite, die nach einer E-Mail-Adresse und einem Passwort
fragt, eine Server Action, die beides prüft und den Besucher anmeldet, Seiten, die nur ein
angemeldeter Besucher öffnen kann, und das Abmelden. Mit einem Identitätsanbieter wie Microsoft
Entra ID, Auth0 oder Keycloak tritt die eigene Seite des Anbieters an die Stelle Ihrer Seite:
[Der letzte Abschnitt](#anmelden-über-einen-identitätsanbieter) zeigt, wie.

## Authentifizierung einschalten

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

`UseAuthentication` und `UseAuthorization` stehen irgendwo vor dem Lauf von `MapUI`, sodass die Seiten und
die Actions wissen, wer fragt. Unter einer Fallback-Policy, die einen angemeldeten Besucher verlangt, bleibt eine
mit `[AllowAnonymous]` markierte Action offen: die eigene Regel des SDK entscheidet sie, nicht die Herausforderung der Policy. `LoginPath` ist die Adresse, an die ein Besucher geschickt
wird, der nicht angemeldet ist. `Accounts` ist die eigene Benutzerliste der App, die
[unten](#ein-passwort-prüfen) gezeigt wird.

## Seiten für angemeldete Besucher

```csharp
[Page("/account")]
[Authorize]
public sealed class AccountPage : StatefulComponent
{
    public override VisualNode Build(ComponentContext context) => Text("Your account", TypeRole.Title);
}
```

Ein Besucher, der nicht angemeldet ist und `/account` öffnet, wird zu
`/login?ReturnUrl=%2Faccount` geschickt, und die Seite wird für ihn nie gebaut: Ihre Daten werden
nicht geladen, und nichts von ihr erreicht das HTML. `[Authorize(Roles = "Admin")]` oder
`[Authorize(Policy = "...")]` verlangt mehr, und ein angemeldeter Besucher, der es nicht hat,
bekommt 403. `[Authorize]` an einer Seite bewacht auch ihre Server Actions, und eine Action kann ein
eigenes tragen: [Sicherheit](Security-de) hat die Regeln.

## Die Anmeldeseite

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

    // Läuft auf dem Server: prüft das Passwort und schreibt das Anmelde-Cookie.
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

        // Zurück zu der Seite, die eine Anmeldung verlangt hat, wenn sie zu dieser Website gehört.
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

- **`[AllowAnonymous]`** hält die Seite für alle offen, selbst in einer App, deren
  Autorisierungsrichtlinie überall sonst einen angemeldeten Besucher verlangt.
- **Das Formular** stammt vom Framework selbst: Ein `FormController` hält die Felder und ihre Regeln,
  und `FormInput` und `FormSubmit` zeichnen sie. `Obscure = true` verbirgt, was in das Passwortfeld
  getippt wird. [Formulare](Forms-de) behandelt sie.
- **`SignIn` läuft auf dem Server.** Es prüft das Passwort und ruft `SignInAsync` auf, das das
  Anmelde-Cookie in die Antwort der Action schreibt. Der Browser behält es und sendet es mit jeder
  folgenden Anfrage. Über `GetService<IHttpContextAccessor>()` erreicht eine Action ihre Anfrage;
  `AddUI` registriert den Accessor.
- **Ein falsches Passwort** kommt als `false` zurück, und `ApplyServerErrors` zeigt die Meldung unter
  dem Passwortfeld. Zu sagen, welches der beiden falsch war, würde einem Fremden verraten, zu welchen
  E-Mail-Adressen es Konten gibt.
- **`ReturnUrl`** ist das Ziel, zu dem der Besucher unterwegs war. Die Seite kehrt nur dorthin
  zurück, wenn es ein Pfad dieser Website ist: Ein Link auf `/login?ReturnUrl=//another.site` darf
  einen Besucher, der sich gerade angemeldet hat, nicht auf die Seite eines anderen schicken.

## Ein Passwort prüfen

Die App speichert von jedem Passwort einen Hash, nie das Passwort. Der `PasswordHasher` von
ASP.NET Core schreibt und prüft einen, ohne dass ein Paket hinzuzufügen ist:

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

Diese hier hält ihre Konten im Speicher, was genügt, um die Seite auszuprobieren. Eine echte App hält
sie in einer Datenbank oder verwendet ASP.NET Core Identity, das außerdem das Bestätigen einer
E-Mail-Adresse, das Zurücksetzen eines Passworts und das Sperren eines Kontos nach fehlgeschlagenen
Versuchen übernimmt.

## Wer angemeldet ist

Der Browser hat keine Anfrage, die er fragen könnte, also erfährt eine Seite auf dem Server, in ihrem
Prefetch, wer angemeldet ist, und hält, was sie zeigt, in einem Feld:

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

Nur `_name` erreicht den Browser. Das Cookie und die übrigen Claims des Besuchers bleiben auf dem
Server. Eine Server Action liest den Besucher auf dieselbe Weise, aus `HttpContext.User`, um nur das
zu laden oder zu ändern, was ihm gehört.

## Abmelden

```csharp
[ServerAction]
public Task SignOut() => GetService<IHttpContextAccessor>()!.HttpContext!.SignOutAsync();

private async Task SignOutAndLeave(ComponentContext context)
{
    await SignOut();
    Navigator.Of(context).Go("/login");
}

// In Build:
Button("Sign out", Variant.Outline, onPressed: () => _ = SignOutAndLeave(context))
```

`SignOutAsync` entfernt das Cookie in der Antwort der Action, sodass der Besucher die nächste Seite,
die er öffnet, als jemand anfordert, der nicht angemeldet ist.

## Anmelden über einen Identitätsanbieter

Mit OpenID Connect zeigt der Anbieter die Anmeldeseite, und die App behält nur das Cookie. Fügen Sie
das Paket in der Version Ihres .NET hinzu, `10.0.*` für eine App auf `net10.0` (die neueste zielt
auf ein neueres .NET, und das Restore lehnt sie ab):

```bash
dotnet add package Microsoft.AspNetCore.Authentication.OpenIdConnect --version "10.0.*"
```

Registrieren Sie dann beide Schemata:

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

Ein Besucher, der eine `[Authorize]`-Seite öffnet, wird dann zum Anbieter geschickt und kommt
angemeldet zurück. Die App braucht keine Anmeldeseite und speichert keine Passwörter. Die Seiten,
`[Authorize]`, der Prefetch, der `HttpContext.User` liest, und die Server Actions bleiben genau wie
oben.
