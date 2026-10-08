# Security & Server Actions

> 🌐 This page in: English · **[Português](Security-pt-BR)**

eQuantic.UI facilitates communication between the client and the server through **Server Actions**, while ensuring that this bridge is secure by default.

## ⚡ Server Actions

A Server Action is a C# method defined in a component that can be invoked directly from the browser. The compiler automatically generates the call bridge (Fetch API) and the server middleware resolves the execution.

### Example:

```csharp
[ServerAction]
[Authorize(Roles = "Admin")]
public async Task<bool> DeleteUser(Guid userId) {
    // Logic executed only on the server
}
```

## 🛡️ Protection Layers

### 1. Authorization (RBAC)

eQuantic.UI supports `[Authorize]` and `[AllowAnonymous]` attributes.

- The `ServerActionsMiddleware` checks if the current user has the necessary permissions before invoking the method.
- If authorization fails, the server returns a `403 Forbidden` or `401 Unauthorized` error, blocking the execution of the business logic.

### 2. Payload Validation

To prevent injection attacks and excess resource consumption:

- **Size Limit**: The middleware imposes strict limits on the size of the request body.
- **Type Whitelist**: Argument deserialization is restricted to known and secure types, preventing insecure deserialization attacks.

### 3. Action Registration

Only methods explicitly marked with `[ServerAction]` can be invoked. It is not possible to call any arbitrary public method via API, ensuring that the attack surface is controlled.

### 4. Where the Request Came From

*Since **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="AllowServerActionOrigins" src="src/eQuantic.UI.Server" -->

A Server Action refuses a request that another site's page sends, before anything of it is read. The browser says where a request came from, and the endpoint answers `403 Forbidden` when:

- the `Origin` is neither the app's own host nor an origin the app allows, the opaque `Origin: null` included;
- there is no `Origin`, and `Sec-Fetch-Site` says `cross-site` or `same-site`.

A request with neither header is not a browser's, and runs. The app's own host is the request's `Host`: behind a proxy that rewrites it, `app.UseForwardedHeaders()` restores it from the proxies the app trusts, and a raw `X-Forwarded-Host` is never read. Only the host and the port are compared, not the scheme, so an app behind a proxy that ends TLS needs no setting.

A page served from another domain than its actions lists that origin, in `appsettings.json`:

```json
{
  "EQuantic": {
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

## 📡 Communication Protocol

Communication is done via HTTP POST to the reserved endpoint `/api/_equantic/actions`.

- **Payload**: Contains the unique Action ID and the list of serialized arguments.
- **Response**: Returns the result object or a structured error.
