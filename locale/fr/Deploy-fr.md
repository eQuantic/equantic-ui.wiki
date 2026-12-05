# Déploiement

> 🌐 Cette page en : [English](Deploy) · [Português](Deploy-pt-BR) · [Español](Deploy-es) · **Français** · [Deutsch](Deploy-de)

Une app web eQuantic.UI est une app ASP.NET Core, et `dotnet publish` la produit tout entière : le
serveur, les pages, et le JavaScript que le build a compilé pour le navigateur. Il n'y a pas de
front-end à construire à part, ni Node ni bundler à installer sur la machine de build : partout où
ASP.NET Core tourne, l'app tourne. Cette page publie une app, la met dans un conteneur, et passe en
revue ce qui change entre votre machine et un serveur.

## Publier

```bash
dotnet publish -c Release -o out
```

`out/` contient l'app, le code du navigateur compris : le build l'écrit dans `wwwroot/_equantic`, et
le serveur le sert depuis là. Lancez-la sur une machine qui a le runtime ASP.NET Core du .NET de
l'app :

```bash
dotnet out/MyApp.dll
```

## Dans un conteneur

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

À côté, un `.dockerignore` qui garde la sortie de build de votre machine hors de l'image :

```text
bin/
obj/
wwwroot/_equantic/
```

```bash
docker build -t myapp .
docker run -p 8080:8080 myapp
```

- **Deux étapes.** La première a le SDK .NET et construit ; la seconde n'a que le runtime ASP.NET
  Core et l'app publiée, si bien que l'image que vous livrez n'emporte aucun compilateur.
- **`global.json` entre avant la restauration.** Il nomme la version du SDK eQuantic.UI avec
  laquelle le projet se construit, et la restauration va chercher celle-là sur NuGet. Si le projet a
  un `nuget.config`, pour un feed privé, copiez-le dans la même ligne.
- **Le `.dockerignore` compte.** Copié dans l'image, `obj/` apporterait la restauration de votre
  machine, avec ses chemins, dans un build qui tourne ailleurs.
- **`USER app`** exécute l'app sous l'utilisateur non privilégié que les images .NET incluent.

## Configuration et secrets

L'app lit ses réglages comme n'importe quelle app ASP.NET Core : `appsettings.json`, puis
`appsettings.Production.json`, puis les variables d'environnement, qui l'emportent. Un réglage écrit
`ConnectionStrings:Default` en JSON est la variable `ConnectionStrings__Default` dans un conteneur.

Un secret se lit là où seul le serveur tourne : une Server Action, un prefetch, un service. Une
valeur qu'une page garde dans un champ est envoyée au navigateur, donc une page ne tient jamais une
clé, un mot de passe ou une chaîne de connexion. [Où tourne votre code](WhereCodeRuns-fr) trace
cette frontière.

L'environnement est `Production` sauf si `ASPNETCORE_ENVIRONMENT` dit autre chose. Gardez-le ainsi
sur un serveur : en `Development`, une Server Action qui échoue envoie le message de l'exception au
navigateur, et une page qui échoue montre sa pile d'appels C#.

## Les visiteurs restent connectés d'un déploiement à l'autre

ASP.NET Core chiffre le cookie de connexion ([Connexion](SignIn-fr)) avec des clés qu'il garde sur
disque. Dans un conteneur, ce disque disparaît avec le conteneur, donc après un déploiement chaque
visiteur est déconnecté, et le journal le dit au démarrage :

```text
warn: Microsoft.AspNetCore.DataProtection.Repositories.FileSystemXmlRepository[60]
      Storing keys in a directory '/home/app/.aspnet/DataProtection-Keys' that may not be persisted outside of the container.
```

Gardez les clés là où le prochain conteneur les trouve :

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

Le dossier est créé dans l'image pour que l'utilisateur `app` puisse y écrire. Plusieurs instances
partagent les clés de la même façon, par un volume qu'elles montent toutes, ou par un magasin de
clés comme Azure Blob Storage ou Redis.

## Derrière un proxy

Un proxy ou un répartiteur de charge termine d'habitude le HTTPS et transmet du HTTP simple à l'app,
qui n'a besoin de rien pour cela. Une chose demande pourtant de l'attention : une Server Action
compare l'origine de la page avec le `Host` de la requête et refuse un appel venant d'un autre site
([Sécurité](Security-fr)). Un proxy qui réécrit `Host` avec sa propre adresse fait répondre 403 à
chaque action :

```text
{"success":false,"error":"A request from another site cannot call a Server Action."}
```

Le proxy envoie alors l'hôte public comme `X-Forwarded-Host`. Lisez-le depuis les proxies auxquels
vous faites confiance, et seulement pour vos propres noms d'hôte :

```csharp
// Program.cs
using System.Net;
using Microsoft.AspNetCore.HttpOverrides;

builder.Services.Configure<ForwardedHeadersOptions>(options =>
{
    options.ForwardedHeaders = ForwardedHeaders.XForwardedFor | ForwardedHeaders.XForwardedProto | ForwardedHeaders.XForwardedHost;
    options.KnownProxies.Add(IPAddress.Parse("10.0.0.5"));   // l'adresse de votre proxy
    options.AllowedHosts = ["todos.example.com"];
});

var app = builder.Build();

app.UseForwardedHeaders();   // en premier, avant que quoi que ce soit ne lise la requête
```

Un proxy qui garde le `Host` qu'il a reçu n'a besoin de rien de tout cela.

## Plus d'une instance

Le framework ne garde rien d'une page ni d'une Server Action entre deux requêtes, donc un
répartiteur peut envoyer chaque requête à n'importe quelle instance. Trois choses sont partagées, et
chacune a sa propre place :

- les clés de connexion, comme plus haut ;
- les [événements serveur](ServerEvents-fr#plusieurs-instances), qui atteignent chaque instance par
  un backplane ;
- les [uploads](Uploads-fr#plusieurs-instances), qui ont besoin d'un stockage que chaque instance
  atteint.
