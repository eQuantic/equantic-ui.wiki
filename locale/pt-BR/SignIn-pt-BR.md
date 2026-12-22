# Login

> 🌐 Esta página em: [English](SignIn) · **Português** · [Español](SignIn-es) · [Français](SignIn-fr) · [Deutsch](SignIn-de)

Um app eQuantic.UI faz o login dos seus visitantes com a autenticação do próprio ASP.NET Core: os
mesmos esquemas, cookies, papéis e políticas que qualquer app ASP.NET Core usa. Esta página monta um
login com cookie: uma página que pede um email e uma senha, uma Server Action que os confere e faz o
login do visitante, páginas que só um visitante autenticado pode abrir, e o logout. Com um provedor
de identidade, como o Microsoft Entra ID, o Auth0 ou o Keycloak, a página do próprio provedor
substitui a sua: [a última seção](#entrando-com-um-provedor-de-identidade) mostra como.

## Ative a autenticação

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

O `UseAuthentication` e o `UseAuthorization` ficam em qualquer lugar antes de o `MapUI` rodar, para que as
páginas e as actions saibam quem está pedindo. Sob uma fallback policy que exige um visitante autenticado, uma
action marcada com `[AllowAnonymous]` continua aberta: a regra do próprio SDK a decide, não o desafio da política. O `LoginPath` é para onde vai um visitante que não
fez login. `Accounts` é a lista de usuários do próprio app, mostrada [abaixo](#conferindo-uma-senha).

## Páginas para visitantes autenticados

```csharp
[Page("/account")]
[Authorize]
public sealed class AccountPage : StatefulComponent
{
    public override VisualNode Build(ComponentContext context) => Text("Your account", TypeRole.Title);
}
```

Um visitante que não fez login e abre `/account` é mandado para `/login?ReturnUrl=%2Faccount`, e a
página nunca é construída para ele: os dados dela não são carregados, e nada dela chega ao HTML.
`[Authorize(Roles = "Admin")]` ou `[Authorize(Policy = "...")]` pede mais, e um visitante autenticado
sem isso recebe 403. Um `[Authorize]` numa página protege também as Server Actions dela, e uma action
pode carregar o seu próprio: [Segurança](Security-pt-BR) traz as regras.

## A página de login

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

    // Roda no servidor: confere a senha e escreve o cookie de login.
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

        // De volta à página que pediu o login, se ela for do próprio site.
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

- **`[AllowAnonymous]`** mantém a página aberta para todos, mesmo num app cuja política de
  autorização pede um visitante autenticado em todo o resto.
- **O formulário** é o do próprio framework: um `FormController` guarda os campos e as regras deles,
  e o `FormInput` e o `FormSubmit` os desenham. `Obscure = true` esconde o que é digitado no campo de
  senha. [Formulários](Forms-pt-BR) trata deles.
- **O `SignIn` roda no servidor.** Ele confere a senha e chama o `SignInAsync`, que escreve o cookie
  de login na resposta da action. O browser o guarda e o envia em toda requisição seguinte. O
  `GetService<IHttpContextAccessor>()` é como uma action alcança a sua requisição; o `AddUI` registra
  o accessor.
- **Uma senha errada** volta como `false`, e o `ApplyServerErrors` mostra a mensagem embaixo do campo
  de senha. Dizer qual dos dois estava errado contaria a um estranho quais emails têm conta.
- **O `ReturnUrl`** é para onde o visitante estava indo. A página volta para lá só quando ele é um
  caminho deste site: um link para `/login?ReturnUrl=//another.site` não pode mandar um visitante que
  acabou de entrar para a página de outra pessoa.

## Conferindo uma senha

O app guarda um hash de cada senha, nunca a senha. O `PasswordHasher` do ASP.NET Core gera e confere
esse hash, sem nenhum pacote a adicionar:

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

Este guarda as contas em memória, o que basta para experimentar a página. Um app de verdade as guarda
num banco de dados, ou usa o ASP.NET Core Identity, que também cuida de confirmar um email, redefinir
uma senha e bloquear uma conta depois de tentativas que falharam.

## Quem está autenticado

O browser não tem requisição para consultar, então uma página descobre no servidor, no prefetch
dela, quem está autenticado, e guarda num campo o que mostra:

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

Só o `_name` chega ao browser. O cookie e o resto das claims do visitante ficam no servidor. Uma
Server Action lê o visitante do mesmo jeito, pelo `HttpContext.User`, para carregar ou alterar só o
que pertence a ele.

## Fazendo logout

```csharp
[ServerAction]
public Task SignOut() => GetService<IHttpContextAccessor>()!.HttpContext!.SignOutAsync();

private async Task SignOutAndLeave(ComponentContext context)
{
    await SignOut();
    Navigator.Of(context).Go("/login");
}

// Dentro do Build:
Button("Sign out", Variant.Outline, onPressed: () => _ = SignOutAndLeave(context))
```

O `SignOutAsync` remove o cookie na resposta da action, então a próxima página que o visitante abre
é pedida como alguém que não está autenticado.

## Entrando com um provedor de identidade

Com OpenID Connect, o provedor mostra a página de login e o app fica só com o cookie. Adicione o
pacote na versão do seu .NET, `10.0.*` para um app em `net10.0` (a mais nova tem como alvo um .NET
mais novo, e o restore a recusa):

```bash
dotnet add package Microsoft.AspNetCore.Authentication.OpenIdConnect --version "10.0.*"
```

Depois registre os dois esquemas:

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

Um visitante que abre uma página `[Authorize]` é então mandado para o provedor, e volta
autenticado. O app não precisa de página de login e não guarda senha nenhuma. As páginas, o
`[Authorize]`, o prefetch que lê o `HttpContext.User` e as Server Actions ficam exatamente como
acima.
