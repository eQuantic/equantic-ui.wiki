# Inicio de sesión

> 🌐 Esta página en: [English](SignIn) · [Português](SignIn-pt-BR) · **Español** · [Français](SignIn-fr) · [Deutsch](SignIn-de)

Una app de eQuantic.UI inicia la sesión de sus visitantes con la autenticación propia de ASP.NET
Core: los mismos esquemas, cookies, roles y políticas que usa cualquier app de ASP.NET Core. Esta
página construye un inicio de sesión con una cookie: una página que pide un email y una contraseña,
una Server Action que los comprueba e inicia la sesión del visitante, páginas que solo puede abrir
un visitante con sesión iniciada, y el cierre de sesión. Con un proveedor de identidad, como
Microsoft Entra ID, Auth0 o Keycloak, la página propia del proveedor sustituye a la tuya:
[la última sección](#iniciar-sesión-con-un-proveedor-de-identidad) muestra cómo.

## Activar la autenticación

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

`UseAuthentication` y `UseAuthorization` van en cualquier lugar antes de que `MapUI` corra, así que las
páginas y las acciones saben quién pregunta. Bajo una fallback policy que exige un visitante con sesión, una
acción marcada con `[AllowAnonymous]` sigue abierta: la decide la regla propia del SDK, no el desafío de la política. `LoginPath` es adonde se envía a un visitante que no
ha iniciado sesión. `Accounts` es la lista de usuarios propia de la app, que se muestra
[más abajo](#comprobar-una-contraseña).

## Páginas para visitantes con sesión iniciada

```csharp
[Page("/account")]
[Authorize]
public sealed class AccountPage : StatefulComponent
{
    public override VisualNode Build(ComponentContext context) => Text("Your account", TypeRole.Title);
}
```

Un visitante que no ha iniciado sesión y abre `/account` es enviado a `/login?ReturnUrl=%2Faccount`,
y la página nunca se construye para él: sus datos no se cargan, y nada de ella llega al HTML.
`[Authorize(Roles = "Admin")]` o `[Authorize(Policy = "...")]` pide más, y un visitante con sesión
iniciada que no lo cumple recibe 403. `[Authorize]` en una página protege también sus Server
Actions, y una acción puede llevar el suyo propio: [Seguridad](Security-es) tiene las reglas.

## La página de inicio de sesión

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

    // Corre en el servidor: comprueba la contraseña y escribe la cookie de inicio de sesión.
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

        // De vuelta a la página que pidió iniciar sesión, si es una de este mismo sitio.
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

- **`[AllowAnonymous]`** mantiene la página abierta para todos, incluso en una app cuya política de
  autorización pide un visitante con sesión iniciada en todo lo demás.
- **El formulario** es el del propio framework: un `FormController` sostiene los campos y sus
  reglas, y `FormInput` y `FormSubmit` los dibujan. `Obscure = true` oculta lo que se escribe en el
  campo de la contraseña. [Formularios](Forms-es) los trata.
- **`SignIn` corre en el servidor.** Comprueba la contraseña y llama a `SignInAsync`, que escribe la
  cookie de inicio de sesión en la respuesta de la acción. El navegador la guarda y la envía con
  cada petición que sigue. `GetService<IHttpContextAccessor>()` es como una acción llega a su
  petición; `AddUI` registra el accessor.
- **Una contraseña equivocada** vuelve como `false`, y `ApplyServerErrors` muestra el mensaje bajo
  el campo de la contraseña. Decir cuál de los dos estaba mal le diría a un extraño qué emails
  tienen cuenta.
- **`ReturnUrl`** es adonde iba el visitante. La página vuelve ahí solo cuando es una ruta de este
  sitio: un enlace a `/login?ReturnUrl=//another.site` no debe enviar a la página de otro a un
  visitante que acaba de iniciar sesión.

## Comprobar una contraseña

La app guarda un hash de cada contraseña, nunca la contraseña. El `PasswordHasher` de ASP.NET Core
escribe y comprueba uno, sin ningún paquete que añadir:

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

Esta clase guarda sus cuentas en memoria, lo que basta para probar la página. Una app real las
guarda en una base de datos, o usa ASP.NET Core Identity, que además se encarga de confirmar un
email, restablecer una contraseña y bloquear una cuenta tras intentos fallidos.

## Quién ha iniciado sesión

El navegador no tiene una petición a la que preguntar, así que una página averigua quién ha iniciado
sesión en el servidor, en su prefetch, y guarda en un campo lo que muestra:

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

Solo `_name` llega al navegador. La cookie y el resto de los claims del visitante se quedan en el
servidor. Una Server Action lee al visitante de la misma forma, de `HttpContext.User`, para cargar o
cambiar solo lo que le pertenece.

## Cerrar sesión

```csharp
[ServerAction]
public Task SignOut() => GetService<IHttpContextAccessor>()!.HttpContext!.SignOutAsync();

private async Task SignOutAndLeave(ComponentContext context)
{
    await SignOut();
    Navigator.Of(context).Go("/login");
}

// En Build:
Button("Sign out", Variant.Outline, onPressed: () => _ = SignOutAndLeave(context))
```

`SignOutAsync` elimina la cookie en la respuesta de la acción, así que la siguiente página que abre
el visitante se pide como alguien que no ha iniciado sesión.

## Iniciar sesión con un proveedor de identidad

Con OpenID Connect, el proveedor muestra la página de inicio de sesión y la app guarda solo la
cookie. Añade el paquete en la versión de tu .NET, `10.0.*` para una app en `net10.0` (el más
reciente apunta a un .NET más nuevo, y el restore lo rechaza):

```bash
dotnet add package Microsoft.AspNetCore.Authentication.OpenIdConnect --version "10.0.*"
```

Después registra los dos esquemas:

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

Un visitante que abre una página `[Authorize]` es enviado entonces al proveedor, y vuelve con la
sesión iniciada. La app no necesita página de inicio de sesión y no guarda contraseñas. Las páginas,
`[Authorize]`, el prefetch que lee `HttpContext.User` y las Server Actions quedan exactamente como
arriba.
