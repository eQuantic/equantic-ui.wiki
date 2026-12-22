# Signing In

> 🌐 This page in: **English** · [Português](SignIn-pt-BR) · [Español](SignIn-es) · [Français](SignIn-fr) · [Deutsch](SignIn-de)

An eQuantic.UI app signs its visitors in with ASP.NET Core's own authentication: the same schemes,
cookies, roles and policies any ASP.NET Core app uses. This page builds a sign-in with a cookie: a page
that asks for an email and a password, a Server Action that checks them and signs the visitor in,
pages only a signed-in visitor can open, and signing out. With an identity provider, such as Microsoft
Entra ID, Auth0 or Keycloak, the provider's own page replaces yours:
[the last section](#signing-in-with-an-identity-provider) shows how.

## Turn authentication on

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

`UseAuthentication` and `UseAuthorization` go anywhere before `MapUI` runs, so the pages and the
actions know who is asking. Under a fallback policy that requires a signed-in visitor, an action marked
`[AllowAnonymous]` stays open: the SDK's own rule decides it, not the policy's challenge. `LoginPath` is where a visitor who is not signed in is sent.
`Accounts` is the app's own list of users, shown [below](#checking-a-password).

## Pages for signed-in visitors

```csharp
[Page("/account")]
[Authorize]
public sealed class AccountPage : StatefulComponent
{
    public override VisualNode Build(ComponentContext context) => Text("Your account", TypeRole.Title);
}
```

A visitor who is not signed in and opens `/account` is sent to `/login?ReturnUrl=%2Faccount`, and the
page is never built for them: its data is not loaded, and nothing of it reaches the HTML.
`[Authorize(Roles = "Admin")]` or `[Authorize(Policy = "...")]` asks for more, and a signed-in visitor
without it gets 403. `[Authorize]` on a page guards its Server Actions as well, and an action can carry
its own: [Security](Security) has the rules.

## The sign-in page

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

    // Runs on the server: checks the password and writes the sign-in cookie.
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

        // Back to the page that asked for a sign-in, if it is one of this site's own.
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

- **`[AllowAnonymous]`** keeps the page open to everyone, even in an app whose authorization policy
  asks for a signed-in visitor everywhere else.
- **The form** is the framework's own: a `FormController` holds the fields and their rules, and
  `FormInput` and `FormSubmit` draw them. `Obscure = true` hides what is typed in the password field.
  [Forms](Forms) covers them.
- **`SignIn` runs on the server.** It checks the password and calls `SignInAsync`, which writes the
  sign-in cookie into the action's response. The browser keeps it and sends it with every request
  that follows. `GetService<IHttpContextAccessor>()` is how an action reaches its request; `AddUI`
  registers the accessor.
- **A wrong password** comes back as `false`, and `ApplyServerErrors` shows the message under the
  password field. Saying which of the two was wrong would tell a stranger which emails have accounts.
- **`ReturnUrl`** is where the visitor was going. The page goes back there only when it is a path of
  this site: a link to `/login?ReturnUrl=//another.site` must not send a visitor who just signed in to
  somebody else's page.

## Checking a password

The app keeps a hash of each password, never the password. ASP.NET Core's `PasswordHasher` writes and
checks one, with no package to add:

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

This one keeps its accounts in memory, which is enough to try the page. A real app keeps them in a
database, or uses ASP.NET Core Identity, which also handles confirming an email, resetting a password
and locking an account after failed attempts.

## Who is signed in

The browser has no request to ask, so a page learns who is signed in on the server, in its prefetch,
and keeps what it shows in a field:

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

Only `_name` reaches the browser. The cookie and the rest of the visitor's claims stay on the server.
A Server Action reads the visitor the same way, from `HttpContext.User`, to load or change only what
belongs to them.

## Signing out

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

`SignOutAsync` removes the cookie in the action's response, so the next page the visitor opens is
asked for as somebody who is not signed in.

## Signing in with an identity provider

With OpenID Connect, the provider shows the sign-in page and the app keeps only the cookie. Add the
package in the version of your .NET, `10.0.*` for an app on `net10.0` (the newest one targets a newer
.NET, and the restore refuses it):

```bash
dotnet add package Microsoft.AspNetCore.Authentication.OpenIdConnect --version "10.0.*"
```

Then register both schemes:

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

A visitor who opens an `[Authorize]` page is then sent to the provider, and comes back signed in.
The app needs no sign-in page and keeps no passwords. The pages, `[Authorize]`, the prefetch that
reads `HttpContext.User` and the Server Actions stay exactly as above.
