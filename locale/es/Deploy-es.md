# Despliegue

> 🌐 Esta página en: [English](Deploy) · [Português](Deploy-pt-BR) · **Español** · [Français](Deploy-fr) · [Deutsch](Deploy-de)

Una app web de eQuantic.UI es una app de ASP.NET Core, y `dotnet publish` la produce entera: el
servidor, las páginas y el JavaScript que el build compiló para el navegador. No hay un front end
que construir aparte, ni Node ni bundler que instalar en la máquina de compilación: donde corre
ASP.NET Core, corre la app. Esta página publica una app, la pone en un contenedor y recorre lo que
cambia entre tu máquina y un servidor.

## Publicar

```bash
dotnet publish -c Release -o out
```

`out/` contiene la app, el código del navegador incluido: el build lo escribe en
`wwwroot/_equantic`, y el servidor lo sirve desde ahí. Ejecútala en una máquina con el runtime de
ASP.NET Core del .NET de la app:

```bash
dotnet out/MyApp.dll
```

## En un contenedor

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

Junto a él, un `.dockerignore` que deja fuera de la imagen la salida del build de tu máquina:

```text
bin/
obj/
wwwroot/_equantic/
```

```bash
docker build -t myapp .
docker run -p 8080:8080 myapp
```

- **Dos etapas.** La primera tiene el SDK de .NET y compila; la segunda tiene solo el runtime de
  ASP.NET Core y la app publicada, así que la imagen que despliegas no lleva compilador.
- **`global.json` entra antes del restore.** Nombra la versión del SDK de eQuantic.UI con la que
  compila el proyecto, y el restore trae esa de NuGet. Si el proyecto tiene un `nuget.config`, para
  un feed privado, cópialo en la misma línea.
- **El `.dockerignore` importa.** Copiado a la imagen, `obj/` llevaría el restore de tu máquina, con
  sus rutas, a un build que corre en otro lugar.
- **`USER app`** ejecuta la app como el usuario sin privilegios que incluyen las imágenes de .NET.

## Configuración y secretos

La app lee su configuración como cualquier app de ASP.NET Core: `appsettings.json`, después
`appsettings.Production.json`, después las variables de entorno, que prevalecen. Un ajuste escrito
`ConnectionStrings:Default` en JSON es la variable `ConnectionStrings__Default` en un contenedor.

Un secreto se lee donde solo corre el servidor: una Server Action, un prefetch, un servicio. Un
valor que una página guarda en un campo se envía al navegador, así que una página nunca contiene una
clave, una contraseña ni una cadena de conexión. [Dónde corre tu código](WhereCodeRuns-es) traza esa
línea.

El entorno es `Production` salvo que `ASPNETCORE_ENVIRONMENT` diga otra cosa. Déjalo así en un
servidor: en `Development`, una Server Action que falla envía el mensaje de la excepción al
navegador, y una página que falla muestra su traza de pila de C#.

## Los visitantes conservan la sesión iniciada entre despliegues

ASP.NET Core cifra la cookie de inicio de sesión ([Inicio de sesión](SignIn-es)) con claves que
guarda en disco. En un contenedor ese disco desaparece con el contenedor, así que después de un
despliegue se cierra la sesión de cada visitante, y el log lo dice al arrancar:

```text
warn: Microsoft.AspNetCore.DataProtection.Repositories.FileSystemXmlRepository[60]
      Storing keys in a directory '/home/app/.aspnet/DataProtection-Keys' that may not be persisted outside of the container.
```

Guarda las claves donde el siguiente contenedor las encuentre:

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

La carpeta se crea en la imagen para que el usuario `app` pueda escribir en ella. Varias instancias
comparten las claves del mismo modo, a través de un volumen que todas montan, o a través de un
almacén de claves como Azure Blob Storage o Redis.

## Detrás de un proxy

Un proxy o un balanceador de carga suele terminar el HTTPS y reenviar HTTP plano a la app, que no
necesita nada para ello. Una cosa sí pide cuidado: una Server Action compara el origen de la página
con el `Host` de la petición y rechaza una llamada desde otro sitio ([Seguridad](Security-es)). Un
proxy que reescribe `Host` con su propia dirección hace que cada acción responda 403:

```text
{"success":false,"error":"A request from another site cannot call a Server Action."}
```

El proxy envía entonces el host público como `X-Forwarded-Host`. Léelo de los proxies en los que
confías, y solo para tus propios nombres de host:

```csharp
// Program.cs
using System.Net;
using Microsoft.AspNetCore.HttpOverrides;

builder.Services.Configure<ForwardedHeadersOptions>(options =>
{
    options.ForwardedHeaders = ForwardedHeaders.XForwardedFor | ForwardedHeaders.XForwardedProto | ForwardedHeaders.XForwardedHost;
    options.KnownProxies.Add(IPAddress.Parse("10.0.0.5"));   // la dirección de tu proxy
    options.AllowedHosts = ["todos.example.com"];
});

var app = builder.Build();

app.UseForwardedHeaders();   // primero, antes de que nada lea la petición
```

Un proxy que conserva el `Host` que recibió no necesita nada de esto.

## Más de una instancia

El framework no guarda nada de una página ni de una Server Action entre dos peticiones, así que un
balanceador puede enviar cada petición a cualquier instancia. Tres cosas se comparten, y cada una
tiene su propio lugar:

- las claves del inicio de sesión, como arriba;
- los [eventos de servidor](ServerEvents-es#varias-instancias), que llegan a toda instancia a través
  de un backplane;
- los [uploads](Uploads-es#varias-instancias), que necesitan un almacenamiento que toda instancia
  alcance.
