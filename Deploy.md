# Deploying

> 🌐 This page in: **English** · [Português](Deploy-pt-BR) · [Español](Deploy-es) · [Français](Deploy-fr) · [Deutsch](Deploy-de)

An eQuantic.UI web app is an ASP.NET Core app, and `dotnet publish` produces all of it: the server,
the pages, and the JavaScript the build compiled for the browser. There is no front end to build
apart, no Node and no bundler to install on the build machine: wherever ASP.NET Core runs, the app
runs. This page publishes an app, puts it in a container, and goes through what changes between your
machine and a server.

## Publish

```bash
dotnet publish -c Release -o out
```

`out/` holds the app, the browser's code included: the build writes it into `wwwroot/_equantic`, and
the server serves it from there. Run it on a machine with the ASP.NET Core runtime of the app's .NET:

```bash
dotnet out/MyApp.dll
```

## In a container

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src
COPY global.json MyApp.csproj ./
RUN dotnet restore
COPY . .
RUN dotnet publish -c Release -o /app --no-restore

FROM mcr.microsoft.com/dotnet/aspnet:10.0
WORKDIR /app
COPY --from=build /app ./
ENV ASPNETCORE_HTTP_PORTS=8080
EXPOSE 8080
USER app
ENTRYPOINT ["dotnet", "MyApp.dll"]
```

Beside it, a `.dockerignore` that keeps your machine's build output out of the image:

```text
bin/
obj/
wwwroot/_equantic/
```

```bash
docker build -t myapp .
docker run -p 8080:8080 myapp
```

- **Two stages.** The first has the .NET SDK and builds; the second has only the ASP.NET Core runtime
  and the published app, so the image you ship carries no compiler.
- **`global.json` comes in before the restore.** It names the version of the eQuantic.UI SDK the
  project builds with, and the restore fetches that one from NuGet. If the project has a
  `nuget.config`, for a private feed, copy it in the same line.
- **The `.dockerignore` matters.** Copied into the image, `obj/` would bring your machine's restore,
  with its paths, into a build that runs somewhere else.
- **`USER app`** runs the app as the unprivileged user the .NET images include.

## Configuration and secrets

The app reads its settings as any ASP.NET Core app does: `appsettings.json`, then
`appsettings.Production.json`, then environment variables, which win. A setting written
`ConnectionStrings:Default` in JSON is the variable `ConnectionStrings__Default` in a container.

A secret is read where only the server runs: a Server Action, a prefetch, a service. A value a page
keeps in a field is sent to the browser, so a page never holds a key, a password or a connection
string. [Where Your Code Runs](WhereCodeRuns) draws that line.

The environment is `Production` unless `ASPNETCORE_ENVIRONMENT` says otherwise. Keep it that way on a
server: in `Development`, a failed Server Action sends the exception's message to the browser, and a
page that fails shows its C# stack.

## Visitors stay signed in across deploys

ASP.NET Core encrypts the sign-in cookie ([Signing In](SignIn)) with keys it keeps on disk. In a
container that disk goes away with the container, so after a deploy every visitor is signed out, and
the log says so at start:

```text
warn: Microsoft.AspNetCore.DataProtection.Repositories.FileSystemXmlRepository[60]
      Storing keys in a directory '/home/app/.aspnet/DataProtection-Keys' that may not be persisted outside of the container.
```

Keep the keys where the next container finds them:

```csharp
// Program.cs
using Microsoft.AspNetCore.DataProtection;

builder.Services.AddDataProtection()
    .PersistKeysToFileSystem(new DirectoryInfo(builder.Configuration["DataProtection:Keys"] ?? "keys"));
```

```dockerfile
RUN mkdir /keys && chown app /keys
ENV DataProtection__Keys=/keys
```

```bash
docker run -p 8080:8080 -v myapp-keys:/keys myapp
```

The folder is created in the image so that the `app` user may write to it. Several instances share the
keys the same way, through a volume they all mount, or through a key store such as Azure Blob Storage
or Redis.

## Behind a proxy

A proxy or a load balancer usually ends HTTPS and forwards plain HTTP to the app, which needs nothing
for it. One thing does need care: a Server Action compares the page's origin with the request's
`Host` and refuses a call from another site ([Security](Security)). A proxy that rewrites `Host` to its
own address makes every action answer 403:

```text
{"success":false,"error":"A request from another site cannot call a Server Action."}
```

The proxy then sends the public host as `X-Forwarded-Host`. Read it from the proxies you trust, and
only for your own host names:

```csharp
// Program.cs
using System.Net;
using Microsoft.AspNetCore.HttpOverrides;

builder.Services.Configure<ForwardedHeadersOptions>(options =>
{
    options.ForwardedHeaders = ForwardedHeaders.XForwardedFor | ForwardedHeaders.XForwardedProto | ForwardedHeaders.XForwardedHost;
    options.KnownProxies.Add(IPAddress.Parse("10.0.0.5"));   // your proxy's address
    options.AllowedHosts = ["todos.example.com"];
});

var app = builder.Build();

app.UseForwardedHeaders();   // first, before anything reads the request
```

A proxy that keeps the `Host` it received needs none of this.

## More than one instance

The framework keeps nothing of a page or of a Server Action between two requests, so a balancer may
send each request to any instance. Three things are shared, and each has its own place:

- the sign-in keys, as above;
- [server events](ServerEvents#several-instances), which reach every instance through a backplane;
- [uploads](Uploads#several-instances), which need storage every instance reaches.
