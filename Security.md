# Security & Server Actions

> 🌐 This page in: **English** · [Português](Security-pt-BR) · [Español](Security-es) · [Français](Security-fr) · [Deutsch](Security-de)

eQuantic.UI facilitates communication between the client and the server through **Server Actions**, while ensuring that this bridge is secure by default.

## ⚡ Server Actions

A Server Action is a C# method defined in a component that can be invoked directly from the browser. The compiler automatically generates the call bridge (Fetch API) and the server middleware resolves the execution.

### Example:

```csharp
[ServerAction]
[Authorize(Roles = "Admin")]
public async Task<bool> DeleteUser(Guid userId) {
    // Logic executed only on the server
    return await _users.Delete(userId);
}
```

### How long the browser waits

The browser waits 30 seconds for an action and then abandons the call: the page's `await` throws
"Server action timed out", even though the server goes on and finishes the work, unless the action takes a
`CancellationToken`, which the server then cancels ([Stopping an action](WhereCodeRuns#stopping-an-action)). A slow but bounded action
states its own wait, in seconds (*since 0.2.0-preview.73*):

```csharp
[ServerAction(TimeoutSeconds = 120)]
public async Task<Report> BuildReport(int year) {
    // A report that takes a minute or two
    return await _reports.Build(year);
}
```

The build reads the value as a constant (`2 * 60` and a `const` included) and the call hands it to the
browser. 0, or no value, keeps the 30 seconds, and a value below 0 or above 600 fails the build with
[`EQ2017`](Diagnostics). The SDK's server limits no action, but the app's own request timeouts
(`UseRequestTimeouts`) and a reverse proxy in front of the app may end the request sooner (many end one at 60 or 100
seconds). Work with no bound should return at once
and send its result later over a [`ServerTopic<T>`](ServerEvents).

## 🔒 A page that requires authorization

*Since **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="WithPageAuthorization" src="src/eQuantic.UI.Server" -->

```csharp
[Page("/backoffice/queue")]
[Authorize(Policy = "Backoffice")]
public sealed class VerificationQueuePage : StatefulComponent, IServerPrefetch { … }
```

The same `[Authorize]` and `[AllowAnonymous]` a Server Action takes guard a page. Its route carries
them as endpoint metadata, as `RequireAuthorization` would, so ASP.NET Core's authorization decides
with the schemes and policies the app configured (`AddAuthentication`, `AddAuthorization`):

- an anonymous full load is challenged by the default scheme, the OpenID Connect redirect to sign in,
  for example;
- a signed-in visitor without the policy gets 403;
- a client navigation into the page gets a 401 or a 403 instead of the page, and the router then
  loads the route in full, so the challenge or the 403 happens as it would on any visit;
- a refused request never reaches the page: its `IServerPrefetch` does not run, and none of its fields
  are written into the HTML.

`[Authorize]` with no policy asks only for a signed-in visitor. Under an app-wide `FallbackPolicy`, a
page marked `[AllowAnonymous]` (the sign-in page) still serves, and so do the runtime and the page
modules it needs. A class-level `[Authorize]` guards the page as well as its Server Actions.

The 404 and 500 pages an app registers are asked the same question before they are drawn in place of
a route, as their own routes ask it: a page that names no requirement is under the `FallbackPolicy`,
the request is the policy's resource, and a page the visitor may not see is not drawn, nor does its
`IServerPrefetch` run.

## 🛡️ Protection Layers

### 1. Authorization (RBAC)

*Since **0.2.0-preview.68***  <!-- eq:since 0.2.0-preview.68 symbol="long MaxRequestBodySize { get; set; }" src="src/eQuantic.UI.Server" -->

A Server Action is authorized by the rule a page is: the SDK's `[Authorize]` and `[AllowAnonymous]` and ASP.NET Core's alike, combined into one policy and decided by the app's own authorization, with the schemes and policies the app configured.

- An action reads its component's attributes and then its method's, and the closest one wins: a method's `[AllowAnonymous]` opens it whatever its component requires, and a method's `[Authorize]` closes it whatever `[AllowAnonymous]` its component carries. Two `[Authorize]` on one method are both met.
- The policy's `AuthenticationSchemes` are authenticated: an action of a page that requires the `Staff` scheme does not run for a user the default scheme signed in.
- An action that names no requirement is under the app's `FallbackPolicy`, as an endpoint is: an app that sets one protects every action it does not open with `[AllowAnonymous]`.
- A policy is asked with the request as its resource, as a page's is.
- An anonymous caller gets `401 Unauthorized`, one without the policy `403 Forbidden`, and the action does not run. The response says only "Access denied.": the roles and policies it failed stay in the server's log.

The page a component is drawn in is not something a request can prove, so an action is not authorized by it: a component that serves a protected page carries the page's `[Authorize]` itself, or the app's `FallbackPolicy` covers it. `AddUI` registers ASP.NET Core's authorization services this needs, and changes nothing the app registered.

### 2. Payload Validation

To prevent injection attacks and excess resource consumption:

- **JSON only**: a body of another content type is refused with `415`, before anything of it is read.
- **Size Limit**: every body is read through a cap, 1 MB unless the app says otherwise, and one past it is refused with `413`, even where an earlier middleware already started reading the request:

```json
{
  "Eq": {
    "ServerActions": {
      "MaxRequestBodySize": 4194304
    }
  }
}
```

- **Type Whitelist**: Argument deserialization is restricted to known and secure types, preventing insecure deserialization attacks. Malformed arguments are the caller's fault: they answer `400` and leave a warning, not an error, in the log.
- **DataAnnotations**: the arguments' attributes are validated before the action runs, and a violation answers `400` with the fields' paths and messages and no run. [Server Integration](ServerIntegration) has the shape. There is no opt-out: an action that must accept an invalid model takes a type without the attributes.
- **Files**: an `UploadedFile` is bound from the server's record of the upload only as an action's own parameter. One inside another value (a DTO, a list) is refused, as it would be whatever the caller wrote: take the file as a parameter of its own.
- **The result** is written as the type the action declares: an entity returned where a summary is declared sends the summary's fields.

### 3. Action Registration

Only methods explicitly marked with `[ServerAction]` can be invoked. It is not possible to call any arbitrary public method via API, ensuring that the attack surface is controlled.

An action's id is its component's full name and the action's name (`MyApp.Pages.Orders/Export`), written by the compiler and registered by the server from the same declaration, so two components of one name never share one. Two methods under one id (two overloads, or two `Name`s alike) stop the app at start, naming both. A caller's id reaches the log on one line, and an unknown one answers "Action not found." without being echoed.

### 4. Where the Request Came From

*Since **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="AllowServerActionOrigins" src="src/eQuantic.UI.Server" -->

A Server Action refuses a request that another site's page sends, before anything of it is read. The browser says where a request came from, and the endpoint answers `403 Forbidden` when:

- the `Origin` is neither the app's own host nor an origin the app allows, the opaque `Origin: null` included;
- there is no `Origin`, and `Sec-Fetch-Site` says `cross-site` or `same-site`.

A request with neither header is not a browser's, and runs. The app's own host is the request's `Host`: behind a proxy that rewrites it, `app.UseForwardedHeaders()` restores it from the proxies the app trusts, and a raw `X-Forwarded-Host` is never read. The host and the port are compared, not the scheme, and a `Host` without a port stands for the origin's default one, so an app behind a proxy that ends TLS needs no setting.

A page served from another domain than its actions lists that origin, in `appsettings.json`:

```json
{
  "Eq": {
    "ServerActions": {
      "AllowedOrigins": [ "https://admin.example.com" ]
    }
  }
}
```

or in `Program.cs`:

```csharp
builder.Services.AddUI(options => options.AllowServerActionOrigins("https://admin.example.com"));
```

Each origin is `scheme://host[:port]`, with no path or query. One that is not stops the app at start, naming the value.

### 5. The Page's Document

The document the server sends for a page carries what the visitor's cookies chose (theme, density, culture) and, when the page is rendered on the server, the page's own state. Three rules hold for it, and the app writes nothing for any of them:

- **Each value is written once.** The server-rendered markup, the state and the client's configuration fill the document's template in one pass, so text a visitor typed is written as it came, even when it reads like one of the template's placeholders.
- **It is never stored.** Every answer of a page's route, the document and the state a navigation asks for, is sent with `Cache-Control: no-store`, so no browser cache, proxy or CDN keeps one visitor's page for the next.
- **It leaves compressed only when nothing in it is the visitor's** (*since 0.3.0-preview.2*). A compressed answer that holds a secret beside text another site chose gives the secret away through its length (BREACH). A page's document and an action's JSON are compressed only for a request that carries none of what a browser attaches on its own (a cookie the SDK does not know, an `Authorization` header, a client certificate, a signed-in user), which is a request anyone could send and read the answer of. [ConfigureCompression](ServerIntegration#configurecompression) has the cookies the SDK knows and how an app declares its own.

### 6. What the Page May Run

*Since **0.2.0-preview.68***  <!-- eq:since 0.2.0-preview.68 symbol="UseContentSecurityPolicy" src="src/eQuantic.UI.Server" -->

A Content-Security-Policy tells the browser which scripts, styles and connections a page may use, so a script someone slipped into the page does not run. One line in `Program.cs` turns on a strict one:

```csharp
builder.Services.AddUI(options => options.UseContentSecurityPolicy());
```

The app writes no policy, no nonce and no script host. The SDK derives them:

- **A nonce per request.** Every script and style the shell writes carries it, and so does every style the runtime creates, and `'strict-dynamic'` admits what those scripts load. A `style` attribute is admitted on its own, since it cannot run script. An app without the policy is served no nonce, since nothing would read it.
- **What the integrations need.** `UseGtm` declares Google's hosts itself.
- **What a development loop needs.** Under `dotnet watch`, whose own script no nonce admits, the policy reports and refuses nothing, and the start-up log names it.
- **What the browser would refuse anyway.** An inline handler written through the escape hatch (`OnClientClick`, `OnLoad`, or an `on…` key of `CustomAttributes`) fails the build with [EQ2115](Diagnostics), in the app and in every project it references.

The app states only what its own code needs, such as another origin its code calls or a site that may frame its pages, and what varies per environment, such as report-only on a live app first: [UseContentSecurityPolicy](ServerIntegration#usecontentsecuritypolicy) has both.

The repository's end-to-end suite (`tests/e2e/tests/content-security.spec.ts`) loads every page of the dashboard sample under the enforced policy in Chromium, by address and by navigation, and fails on the first violation, naming the directive and what it refused.

## 📡 Communication Protocol

Communication is done via HTTP POST to the reserved endpoint `/api/_equantic/actions`.

- **Payload**: Contains the unique Action ID and the list of serialized arguments.
- **Response**: Returns the result object or a structured error.
