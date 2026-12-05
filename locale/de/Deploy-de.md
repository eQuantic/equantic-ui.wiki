# Deployment

> 🌐 Diese Seite auf: [English](Deploy) · [Português](Deploy-pt-BR) · [Español](Deploy-es) · [Français](Deploy-fr) · **Deutsch**

Eine eQuantic.UI-Web-App ist eine ASP.NET-Core-App, und `dotnet publish` erzeugt sie ganz: den
Server, die Seiten und das JavaScript, das der Build für den Browser kompiliert hat. Es gibt kein
Frontend, das getrennt zu bauen wäre, und weder Node noch einen Bundler, die auf der Build-Maschine
zu installieren wären: Wo ASP.NET Core läuft, läuft die App. Diese Seite veröffentlicht eine App,
packt sie in einen Container und geht durch, was sich zwischen Ihrem Rechner und einem Server ändert.

## Veröffentlichen

```bash
dotnet publish -c Release -o out
```

`out/` enthält die App, den Code des Browsers eingeschlossen: Der Build schreibt ihn nach
`wwwroot/_equantic`, und der Server liefert ihn von dort aus. Führen Sie sie auf einem Rechner mit
der ASP.NET-Core-Runtime in der .NET-Version der App aus:

```bash
dotnet out/MyApp.dll
```

## In einem Container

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

Daneben eine `.dockerignore`, die die Build-Ausgabe Ihres Rechners aus dem Image heraushält:

```text
bin/
obj/
wwwroot/_equantic/
```

```bash
docker build -t myapp .
docker run -p 8080:8080 myapp
```

- **Zwei Stufen.** Die erste hat das .NET-SDK und baut; die zweite hat nur die ASP.NET-Core-Runtime
  und die veröffentlichte App, sodass das Image, das Sie ausliefern, keinen Compiler mitträgt.
- **`global.json` kommt vor dem Restore hinein.** Die Datei nennt die Version des eQuantic.UI-SDK,
  mit der das Projekt baut, und das Restore holt genau diese von NuGet. Hat das Projekt eine
  `nuget.config`, für einen privaten Feed, kopieren Sie sie in derselben Zeile.
- **Auf die `.dockerignore` kommt es an.** In das Image kopiert, würde `obj/` das Restore Ihres
  Rechners, mit seinen Pfaden, in einen Build tragen, der woanders läuft.
- **`USER app`** führt die App als den unprivilegierten Benutzer aus, den die .NET-Images mitbringen.

## Konfiguration und Geheimnisse

Die App liest ihre Einstellungen wie jede ASP.NET-Core-App: `appsettings.json`, dann
`appsettings.Production.json`, dann Umgebungsvariablen, die Vorrang haben. Eine Einstellung, die in
JSON `ConnectionStrings:Default` geschrieben wird, ist in einem Container die Variable
`ConnectionStrings__Default`.

Ein Geheimnis wird dort gelesen, wo nur der Server läuft: in einer Server Action, einem Prefetch,
einem Dienst. Ein Wert, den eine Seite in einem Feld hält, wird an den Browser geschickt, also hält
eine Seite nie einen Schlüssel, ein Passwort oder eine Verbindungszeichenfolge.
[Wo Ihr Code läuft](WhereCodeRuns-de) zieht diese Grenze.

Die Umgebung ist `Production`, sofern `ASPNETCORE_ENVIRONMENT` nichts anderes sagt. Lassen Sie es auf
einem Server dabei: In `Development` schickt eine fehlgeschlagene Server Action die Meldung der
Ausnahme an den Browser, und eine Seite, die fehlschlägt, zeigt ihren C#-Stacktrace.

## Besucher bleiben über Deployments hinweg angemeldet

ASP.NET Core verschlüsselt das Anmelde-Cookie ([Anmeldung](SignIn-de)) mit Schlüsseln, die es auf
dem Datenträger aufbewahrt. In einem Container verschwindet dieser Datenträger mit dem Container,
also ist nach einem Deployment jeder Besucher abgemeldet, und das Protokoll sagt es beim Start:

```text
warn: Microsoft.AspNetCore.DataProtection.Repositories.FileSystemXmlRepository[60]
      Storing keys in a directory '/home/app/.aspnet/DataProtection-Keys' that may not be persisted outside of the container.
```

Bewahren Sie die Schlüssel dort auf, wo der nächste Container sie findet:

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

Der Ordner wird im Image angelegt, damit der Benutzer `app` hineinschreiben darf. Mehrere Instanzen
teilen die Schlüssel auf dieselbe Weise, über ein Volume, das sie alle einbinden, oder über einen
Schlüsselspeicher wie Azure Blob Storage oder Redis.

## Hinter einem Proxy

Ein Proxy oder ein Load Balancer beendet HTTPS meist und leitet einfaches HTTP an die App weiter,
die dafür nichts braucht. Eines verlangt doch Sorgfalt: Eine Server Action vergleicht die Origin der
Seite mit dem `Host` der Anfrage und lehnt einen Aufruf von einer anderen Website ab
([Sicherheit](Security-de)). Ein Proxy, der `Host` auf seine eigene Adresse umschreibt, lässt jede
Action mit 403 antworten:

```text
{"success":false,"error":"A request from another site cannot call a Server Action."}
```

Der Proxy schickt den öffentlichen Host dann als `X-Forwarded-Host`. Lesen Sie ihn von den Proxys,
denen Sie vertrauen, und nur für Ihre eigenen Hostnamen:

```csharp
// Program.cs
using System.Net;
using Microsoft.AspNetCore.HttpOverrides;

builder.Services.Configure<ForwardedHeadersOptions>(options =>
{
    options.ForwardedHeaders = ForwardedHeaders.XForwardedFor | ForwardedHeaders.XForwardedProto | ForwardedHeaders.XForwardedHost;
    options.KnownProxies.Add(IPAddress.Parse("10.0.0.5"));   // die Adresse Ihres Proxys
    options.AllowedHosts = ["todos.example.com"];
});

var app = builder.Build();

app.UseForwardedHeaders();   // zuerst, bevor irgendetwas die Anfrage liest
```

Ein Proxy, der den `Host` beibehält, den er empfangen hat, braucht nichts davon.

## Mehr als eine Instanz

Das Framework behält zwischen zwei Anfragen nichts von einer Seite oder von einer Server Action,
also darf ein Load Balancer jede Anfrage an jede beliebige Instanz schicken. Drei Dinge werden
geteilt, und jedes hat seinen eigenen Platz:

- die Anmeldeschlüssel, wie oben;
- [Server-Ereignisse](ServerEvents-de#mehrere-instanzen), die jede Instanz über eine Backplane
  erreichen;
- [Uploads](Uploads-de#mehrere-instanzen), die einen Speicher brauchen, den jede Instanz erreicht.
