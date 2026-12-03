# Deploy

> 🌐 Esta página em: [English](Deploy) · **Português** · [Español](Deploy-es) · [Français](Deploy-fr) · [Deutsch](Deploy-de)

Um app web eQuantic.UI é um app ASP.NET Core, e o `dotnet publish` gera tudo dele: o servidor, as
páginas e o JavaScript que o build compilou para o browser. Não há front end para construir à parte,
nem Node nem bundler para instalar na máquina de build: onde o ASP.NET Core roda, o app roda. Esta
página publica um app, o coloca num container e percorre o que muda entre a sua máquina e um
servidor.

## Publicar

```bash
dotnet publish -c Release -o out
```

O `out/` guarda o app, o código do browser incluído: o build o escreve em `wwwroot/_equantic`, e o
servidor o serve dali. Rode-o numa máquina com o runtime do ASP.NET Core do .NET do app:

```bash
dotnet out/MyApp.dll
```

## Num container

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

Ao lado dele, um `.dockerignore` que mantém a saída de build da sua máquina fora da imagem:

```text
bin/
obj/
wwwroot/_equantic/
```

```bash
docker build -t myapp .
docker run -p 8080:8080 myapp
```

- **Dois estágios.** O primeiro tem o SDK do .NET e faz o build; o segundo tem só o runtime do
  ASP.NET Core e o app publicado, então a imagem que você entrega não leva compilador nenhum.
- **O `global.json` entra antes do restore.** Ele nomeia a versão do SDK do eQuantic.UI com que o
  projeto faz o build, e o restore busca essa versão no NuGet. Se o projeto tem um `nuget.config`,
  para um feed privado, copie-o na mesma linha.
- **O `.dockerignore` importa.** Copiada para a imagem, a pasta `obj/` traria o restore da sua
  máquina, com os caminhos dele, para um build que roda em outro lugar.
- **O `USER app`** roda o app como o usuário sem privilégios que as imagens do .NET incluem.

## Configuração e segredos

O app lê as suas configurações como qualquer app ASP.NET Core: o `appsettings.json`, depois o
`appsettings.Production.json`, depois as variáveis de ambiente, que vencem. Uma configuração escrita
`ConnectionStrings:Default` no JSON é a variável `ConnectionStrings__Default` num container.

Um segredo é lido onde só o servidor roda: uma Server Action, um prefetch, um serviço. Um valor que
uma página guarda num campo é enviado ao browser, então uma página nunca guarda uma chave, uma senha
ou uma string de conexão. [Onde o seu código roda](WhereCodeRuns-pt-BR) traça essa linha.

O ambiente é `Production`, a não ser que o `ASPNETCORE_ENVIRONMENT` diga outra coisa. Mantenha assim
num servidor: em `Development`, uma Server Action que falha envia a mensagem da exceção ao browser, e
uma página que falha mostra a stack do C# dela.

## Visitantes continuam autenticados entre deploys

O ASP.NET Core criptografa o cookie de login ([Login](SignIn-pt-BR)) com chaves que guarda em disco.
Num container esse disco vai embora com o container, então depois de um deploy todo visitante deixa
de estar autenticado, e o log diz isso ao iniciar:

```text
warn: Microsoft.AspNetCore.DataProtection.Repositories.FileSystemXmlRepository[60]
      Storing keys in a directory '/home/app/.aspnet/DataProtection-Keys' that may not be persisted outside of the container.
```

Guarde as chaves onde o próximo container as encontra:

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

A pasta é criada na imagem para que o usuário `app` possa escrever nela. Várias instâncias
compartilham as chaves do mesmo jeito, por um volume que todas montam, ou por um armazenamento de
chaves como o Azure Blob Storage ou o Redis.

## Atrás de um proxy

Um proxy ou um load balancer costuma terminar o HTTPS e encaminhar HTTP puro ao app, que não precisa
de nada para isso. Uma coisa pede cuidado: uma Server Action compara a origem da página com o `Host`
da requisição e recusa uma chamada de outro site ([Segurança](Security-pt-BR)). Um proxy que
reescreve o `Host` para o seu próprio endereço faz toda action responder 403:

```text
{"success":false,"error":"A request from another site cannot call a Server Action."}
```

O proxy então envia o host público como `X-Forwarded-Host`. Leia-o dos proxies em que você confia, e
só para os seus próprios nomes de host:

```csharp
// Program.cs
using System.Net;
using Microsoft.AspNetCore.HttpOverrides;

builder.Services.Configure<ForwardedHeadersOptions>(options =>
{
    options.ForwardedHeaders = ForwardedHeaders.XForwardedFor | ForwardedHeaders.XForwardedProto | ForwardedHeaders.XForwardedHost;
    options.KnownProxies.Add(IPAddress.Parse("10.0.0.5"));   // o endereço do seu proxy
    options.AllowedHosts = ["todos.example.com"];
});

var app = builder.Build();

app.UseForwardedHeaders();   // primeiro, antes que qualquer coisa leia a requisição
```

Um proxy que mantém o `Host` que recebeu não precisa de nada disso.

## Mais de uma instância

O framework não guarda nada de uma página ou de uma Server Action entre duas requisições, então um
load balancer pode mandar cada requisição a qualquer instância. Três coisas são compartilhadas, e
cada uma tem o seu lugar:

- as chaves do login, como acima;
- os [eventos do servidor](ServerEvents-pt-BR#várias-instâncias), que chegam a toda instância por um
  backplane;
- os [uploads](Uploads-pt-BR#várias-instâncias), que precisam de um armazenamento que toda instância
  alcance.
