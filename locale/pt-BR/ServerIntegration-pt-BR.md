# Integração com o servidor

> 🌐 Esta página em: [English](ServerIntegration) · **Português** · [Español](ServerIntegration-es) · [Français](ServerIntegration-fr) · [Deutsch](ServerIntegration-de)

O eQuantic.UI se integra ao ASP.NET Core por uma API fluente para registro de serviços, configuração de middleware e personalização do shell HTML.

## Começo rápido

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddUI(options =>
{
    options.ScanAssembly(typeof(Program).Assembly)
           .UseTheme(PhotonTheme.Instance)  // Tema write-once
           .UseChartJs()               // Gráficos
           .UseApexCharts()            // Gráficos
           .ConfigureHtmlShell(shell =>
           {
               shell.Title = "My App";
               shell.HtmlClass = "dark";
               shell.AddHeadTag(HtmlTag.Meta("theme-color", "#3b82f6"));
           });
});

var app = builder.Build();

app.UseStaticFiles();
app.MapUI();                           // Roteamento SPA e endpoints dos pacotes

app.Run();
```

## AddUI

O `AddUI()` é o ponto de entrada principal, que registra todos os serviços centrais:

```csharp
builder.Services.AddUI(options => { ... });
```

**O que ele registra:**

- `UIOptions` (singleton) - a configuração
- `IServerActionRegistry` - varre os assemblies procurando métodos `[ServerAction]`
- `IServerActionAuthorizationService` - autorização dos server actions
- `IAppTheme` - o tema write-once selecionado (`UseTheme(...)`; PhotonTheme por padrão, veja [DesignSystem](DesignSystem-pt-BR))
- `IComponentAssetProvider<T>` - varrido automaticamente dos assemblies (veja [Assets](Assets-pt-BR))
- `IThemeController` - a mão do claro/escuro durante o SSR (`UseInitialThemeMode(...)`); a do browser assume na hidratação
- `IServerEvents` - uma capacidade que nunca conecta enquanto o servidor renderiza; o `UseServerEvents(...)` acrescenta os endpoints que a conexão de uma página usa (veja [Eventos do servidor](ServerEvents-pt-BR))

### O AddUI pode ser chamado mais de uma vez

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="RunServiceRegistrations" src="src/eQuantic.UI.Server" -->

Uma biblioteca pode chamar `AddUI` com uma lambda própria (para escanear os próprios assemblies, por exemplo), e o app também. Cada chamada encontra o `UIOptions` que uma chamada anterior registrou e roda a sua lambda nesse único objeto, então as páginas do app e de cada biblioteca, os tópicos, as origens e os ajustes são UMA configuração. Uma segunda chamada não registra um segundo registry, filtro de cabeçalho, política ou decorator, e os serviços registrados uma vez leem a configuração quando são resolvidos pela primeira vez, nunca quando a chamada que os registrou rodou.

O registro do próprio app vence: o que ele faz antes do `AddUI` permanece, e o que faz depois substitui o do SDK.

```csharp
builder.Services.AddUI(options => options.ScanAssembly(typeof(Program).Assembly));
builder.Services.AddPartnerPages();   // uma biblioteca que chama AddUI(o => o.ScanAssembly(o próprio assembly))
```

## UIOptions

A API fluente de configuração do framework de interface.

### Como cada opção se escreve

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class UISwitches" src="src/eQuantic.UI.Server" -->

A forma de uma opção diz o que ela é, então uma que você ainda não conhece está onde você a procuraria:

| O que você diz | Como se escreve |
| --- | --- |
| ligado ou desligado | uma propriedade: `options.PoweredByHeader = false` |
| um recurso, e como ele se comporta | `Use…`: `options.UseTheme(…)`, `options.UseUploads(…)` |
| mais um de uma lista | `Add…`, ou `Allow…` para uma permissão: `options.AllowServerActionOrigins(…)` |
| as configurações de uma coisa | `Configure…`: `options.ConfigureHtmlShell(shell => …)` |

Estes são os interruptores:

| Interruptor | Padrão | O que liga |
| --- | --- | --- |
| `ServerRendering` | `true` | o servidor renderiza cada página antes de enviá-la |
| `HotReload` | sem valor | salvar um arquivo reconstrói a página no navegador; sem valor, liga em Development e sob o `dotnet watch` |
| `PoweredByHeader` | `true` | o header `x-powered-by` |
| `LinkedShellStylesheet` | `false` | a folha de estilos é um link depois da primeira página |

O que varia por ambiente não precisa de código. Cada interruptor é lido da seção `Eq:UI` da configuração, então uma
implantação o diz no seu `appsettings`, ou numa variável de ambiente (`Eq__UI__PoweredByHeader=false`):

```json
"Eq": {
  "UI": {
    "PoweredByHeader": false,
    "LinkedShellStylesheet": true
  }
}
```

O que o `Program.cs` diz vale sobre a configuração. O cookie do tema (`Eq:ThemeCookie`), o Google Tag Manager
([`Eq:Gtm`](Analytics-pt-BR#configurações-por-ambiente)) e o otimizador de imagens
([`Eq:Images`](Image-pt-BR#configurações-por-ambiente)) têm uma seção cada, e um valor que uma configuração não pode
receber para o app na partida, com um erro que nomeia a chave.

### ScanAssembly

Varre um assembly procurando componentes `[Page]`, métodos `[ServerAction]` e implementações de `IComponentAssetProvider<T>`.

```csharp
options.ScanAssembly(typeof(Program).Assembly);
```

Vários assemblies podem ser varridos:

```csharp
options.ScanAssembly(typeof(Program).Assembly)
       .ScanAssembly(typeof(SharedComponents).Assembly);
```

### A renderização no servidor

*Desde **0.2.0-preview.1***  <!-- eq:since 0.2.0-preview.1 symbol="WithSsr" -->

O servidor renderiza cada página antes de enviá-la, então um visitante e um buscador recebem o texto e o markup da
própria página, e o navegador assume dali.

#### Deixar uma página para o navegador

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="bool ServerRendering" src="src/eQuantic.UI.Server" -->

Uma página, ou o app inteiro, pode ficar para o navegador:

```csharp
[Page("/interactive", ServerRendering = false)]   // esta página
public class InteractivePage : StatefulComponent { }
```

```csharp
options.ServerRendering = false;                  // todas as páginas
```

Até o seu módulo montar, uma página assim mostra o marcador de carregamento do SDK, centrado pela
folha de estilo do tema, e responde 200: a página `/500` do app só responde por uma página cuja
renderização no servidor quebrou.

### UseInitialThemeMode

*Desde **0.2.0-preview.11***  <!-- eq:since 0.2.0-preview.11 symbol="ThemeCookie.Resolve" -->

O modo claro/escuro em que uma página é servida, que é o que o browser pinta antes de qualquer
JavaScript rodar. Sem defini-lo, a página segue o sistema da pessoa.

```csharp
options.UseInitialThemeMode(ThemeMode.Dark);
```

Ele é um PADRÃO, não um valor fixo: um visitante que alternou o tema carrega um cookie (`eq-theme`),
e ele vence. O controller do próprio browser o escreve a partir do `document.cookie`, o que não custa
nada e não precisa de ida e volta por alternância, e o servidor o lê, que é a razão inteira de ser um
cookie e não `localStorage`: o requisito não é "lembrar" e sim **contar ao servidor**. Lembrar no
`localStorage` funciona perfeitamente e o servidor não enxerga uma palavra disso, então a página
chegaria no modo padrão e seria corrigida na hidratação, que é justamente o piscar que isto remove.

Um valor de cookie não reconhecido é ignorado em vez de confiado: ele é texto fornecido pelo usuário.

### Um modo para cada requisição

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="UseInitialThemeMode(Func<" src="src/eQuantic.UI.Server" -->

Um app que guarda o modo num lugar próprio, o perfil da pessoa que entrou ou um cabeçalho, responde-o
a cada requisição, e null segue o sistema:

```csharp
options.UseInitialThemeMode(http => http.User.FindFirst("theme")?.Value switch
{
    "dark" => ThemeMode.Dark,
    "light" => ThemeMode.Light,
    _ => null,
});
```

As cores da página e os seus componentes leem esta única resposta: um componente que
[mostra o modo](DesignSystem-pt-BR#um-componente-mostra-o-modo) a lê como `context.AppMode`.

Um visitante que devolve o modo ao seu sistema (`Apply(null)`) é lembrado no cookie como `system`, e isso vence
esta resposta como um modo escolhido vence.

**Aplicar um modo no servidor não faz nada.** Um componente que oferece um seletor toma o
`IThemeController` pelo construtor e recebe um no servidor também, onde `Apply` é inerte: não há página
na tela para mudar, e o controller é um **singleton**, então um modo guardado nele iria para o visitante
seguinte. O modo de uma requisição tem uma fonte só, o cookie do visitante e depois o
`UseInitialThemeMode`, e um componente o lê do seu contexto. No browser o controller define o
`color-scheme` da página, escreve o cookie, e o seletor é construído de novo onde quer que esteja.

### O cookie de tema é configurável, inclusive desligado

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="ConfigureThemeCookie(" src="src/eQuantic.UI.Server" -->

```csharp
options.ConfigureThemeCookie(cookie =>
{
    cookie.Name = "acme-theme";   // renomear
    cookie.Days = 30;             // encurtar
});

options.ConfigureThemeCookie(cookie => cookie.Enabled = false);   // nunca escrever um
```

Os mesmos três, `Enabled`, `Name` e `Days`, são lidos de `Eq:ThemeCookie`.

É UMA configuração porque as duas metades têm que concordar: o controller do browser escreve esse
cookie e o servidor o lê. Configure separadamente e eles se afastam, ponto em que o servidor lê um
nome que ninguém escreve: a persistência para de funcionar enquanto cada parte dela continua parecendo
correta. A configuração atravessa para o browser na configuração da própria página exatamente por isso.

Vale renomear quando dois apps eQuantic dividem um domínio e não deveriam herdar o tema um do outro,
ou quando um site já tem uma convenção de cookies.

**Desligado, e o consentimento.** Se um cookie de preferência precisa de consentimento
sob o GDPR ou a LGPD depende da sua jurisdição e da sua própria avaliação. O framework não decide isso
por você, ele te dá o interruptor. Com ele desligado nada é escrito e a alternância continua
funcionando: o modo se aplica à página na frente do visitante, ele simplesmente não sobrevive a ela,
então toda visita começa do `UseInitialThemeMode` ou do SO.

Note a cerca: o interruptor é do **app**, não do visitante. Um app que quer começar a persistir no
momento em que um visitante aceita um banner precisa da mão dele na escrita: o framework ainda não
expõe um gancho de consentimento em tempo de execução.

### AddAssetProvider\<T\>

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="AddAssetProvider<" src="src/eQuantic.UI.Server" -->

Registra explicitamente uma implementação de `IComponentAssetProvider<T>`. Útil para provedores de assemblies externos que o `ScanAssembly` não cobre.

```csharp
options.AddAssetProvider<ChartJsAssetProvider>();
```

Veja [Assets](Assets-pt-BR) para os detalhes do sistema de provedores de asset.

### ConfigureHtmlShell

Configura o template HTML que embrulha todas as páginas. A aparência do documento não fica aqui: ela
é do tema (veja [DesignSystem](DesignSystem-pt-BR#o-documento-é-do-tema)), e o viewport e os ícones
do app o template e o SDK escrevem sozinhos.

```csharp
options.ConfigureHtmlShell(shell =>
{
    shell.Title = "My App";
    shell.ConfigureMetadata(seo => seo.Description("O que o app é, para um buscador e para um link compartilhado"));
});
```

#### Com os serviços do app

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="Action<IServiceProvider, HtmlShellOptions" src="src/eQuantic.UI.Server" -->

O shell é configurado quando os serviços do app já existem. O que só um serviço sabe é lido deles, entregues primeiro:

```csharp
options.ConfigureHtmlShell((services, shell) =>
    shell.Title = services.GetRequiredService<IOptions<Brand>>().Value.Name);
```

### UseLayout: uma moldura em volta de cada página

*Desde **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="UseLayout" src="src/eQuantic.UI.Server" -->

A moldura de um app (uma barra lateral, uma barra de ferramentas) é declarada UMA vez, como um layout
dentro do qual cada página é renderizada. Ele continua montado enquanto o leitor passa de página em
página: o layout mantém a sua instância e o seu estado, e só a página é trocada debaixo dele, a antiga
saindo antes de a nova chegar. Uma barra lateral aberta numa página continua aberta na seguinte.

```csharp
builder.Services.AddUI(options => options
    .ScanAssembly(typeof(Program).Assembly)
    .UseLayout<ConsoleLayout>());

public sealed class ConsoleLayout(VisualNode body) : StatefulComponent
{
    private bool _navOpen;

    public override VisualNode Build(ComponentContext context) =>
        Column(children: [
            Button(_navOpen ? "Close menu" : "Menu", Variant.Secondary,
                onPressed: () => SetState(() => _navOpen = !_navOpen)),
            Text($"You are at {Navigator.Of(context).Location}", TypeRole.Label),
            body,
        ]);
}
```

Um layout é um componente com um construtor público que recebe a página, `VisualNode body`, e a põe
onde ela fica. `UseLayout` recusa um tipo sem esse construtor no momento da chamada, e diz qual é.
`Navigator.Of(context).Location` é o caminho da página mostrada, como o app o escreve (`/charts`, nunca
`/pt-BR/charts`), e é assim que o layout marca o destino ativo, comparando-o com os hrefs que escreveu.
O servidor renderiza cada página dentro do mesmo layout, então o primeiro carregamento chega inteiro.
*Como o Flutter resolve isso?* O `ShellRoute` do go_router, e no .NET, o `DefaultLayout` do Blazor.

### O header de proveniência

*Desde **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="class PoweredByHeader" src="src/eQuantic.UI.Server" -->

Toda resposta que o app envia (páginas, Server Actions, bundles estáticos, até o 404) carrega
`x-powered-by: eQuantic.UI`. Ele se instala sozinho: o `AddUI` registra um startup filter, então
nenhum Program.cs o menciona. O valor é só o nome (versão em header de resposta é presente para
scanner de vulnerabilidade), e ele nunca sobrescreve um `x-powered-by` que outra coisa já pôs.

#### Desligar

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="bool PoweredByHeader" src="src/eQuantic.UI.Server" -->

Um app cujo checklist de hardening reprova qualquer `x-powered-by` o desliga, aqui ou em `Eq:UI`:

```csharp
options.PoweredByHeader = false;
```

### UseContentSecurityPolicy

```csharp
options.UseContentSecurityPolicy(csp => csp
    .AllowConnectionsTo("https://api.example.com")      // a API do seu código em outro domínio
    .AllowFramingBy("https://partner.example.com"));    // um site que pode enquadrar suas páginas
```

Liga uma Content-Security-Policy estrita em toda página. Os scripts são admitidos pelo nonce do
pedido, que o shell carimba em todo script que escreve, e por `'strict-dynamic'`, que admite o que
esses scripts carregam, então você nunca lista um host de script. Plugins e uma URL base trocada são
recusados, e só a sua própria origem pode enquadrar uma página. As conexões vão para a sua própria
origem, para o que as suas integrações precisam (o `UseGtm` declara os hosts do Google sozinho) e
para o que você declara aqui. Nenhum método recebe uma string de política.

O que varia por ambiente é lido da configuração:

```json
"Eq": {
  "ContentSecurityPolicy": {
    "ReportOnly": true,
    "ReportUri": "/csp-reports",
    "ConnectSources": [ "wss://*.live.example.com" ]
  }
}
```

`ReportOnly` escreve `Content-Security-Policy-Report-Only`, que relata o que a política recusaria e
não recusa nada: o jeito de testá-la num app no ar. Uma fonte que não seja
`scheme://host[:port][/path]` (um host pode começar com `*.`) impede o app de subir. Sob
`dotnet watch`, cujo script próprio nenhum nonce admite, a política é escrita em report-only, e o
log de partida registra a política que escreve. Ela traz `X-Content-Type-Options: nosniff` e
`Referrer-Policy: strict-origin-when-cross-origin` em toda resposta. Os estilos são admitidos pelo mesmo nonce, nos elementos style e nos links de stylesheet do shell e
nos que o runtime cria, e um atributo `style` por `style-src-attr`, porque ele não consegue levar um
nonce e não consegue executar script.

### ConfigureCompression

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="ConfigureCompression(" src="src/eQuantic.UI.Server" -->

As respostas saem comprimidas, em Brotli ou Gzip conforme o navegador aceita, sem nenhuma linha no `Program.cs`,
exceto uma resposta que pode conter um segredo do visitante:

- o que todo visitante recebe igual (o runtime, os módulos, os estilos, SVG, wasm) é sempre comprimido;
- o que responde a um visitante (o HTML de uma página, o JSON de uma action, XML, texto puro) é comprimido quando a
  requisição não leva credencial nenhuma, e sai como está nos outros casos.

Uma requisição leva uma credencial quando tem um header `Authorization`, um certificado de cliente, um usuário autenticado,
ou um cookie que o SDK não sabe que não guarda segredo. É isso que um navegador anexa por conta própria, então é tudo o
que a página de outro site consegue fazer o navegador de um visitante enviar e não conseguiria enviar ela mesma. Uma
resposta comprimida que contém um segredo ao lado de um texto que esse site escolheu entrega o segredo pelo seu tamanho
(BREACH). A resposta a uma requisição sem credencial é o que qualquer um receberia, então o seu tamanho não entrega nada. Um
crawler e um visitante que não fez login recebem todas as páginas comprimidas, e um visitante com login as recebe como
antes.

Os cookies que se sabe que não guardam segredo são os do próprio SDK (o tema, a densidade, o consentimento, a folha de
estilo do shell, a cultura que o `CultureSwitcher` escreve, e o cookie de consentimento do ASP.NET Core) e os do
Google, que o `UseGtm` declara. Um cookie seu que não guarda segredo, como a variante de um teste A/B ou o id de outra
tag de analytics, é declarado numa linha:

```csharp
builder.Services.AddUI(options => options
    .ConfigureCompression(compression => compression.AllowCookies("ab-variant", "_hj*")));
```

Um nome que termina em `*` cobre todo cookie que começa com o resto dele. Um nome que poderia cobrir uma credencial (o
cookie de autenticação, a sessão, o antiforgery, ou uma família tão larga quanto `*`, como `_*` ou `__Host-*`) é recusado na inicialização. Um cookie que ninguém declarou
conta como credencial, então uma declaração que falta custa bytes, nunca um segredo.

Um app que admite visitantes pelo endereço de rede, como uma intranet sem login, responde por algo que nenhuma requisição
mostra, então mantém todas as respostas como estão:

```csharp
builder.Services.AddUI(options => options.ConfigureCompression(compression => compression.AssetsOnly()));
```

A regra vale seja o que for que o app faça com a compressão do ASP.NET Core: `AddResponseCompression` antes ou depois do
`AddUI`, `ResponseCompressionOptions.MimeTypes` ampliado, ou um provider próprio, nunca comprime a resposta de um visitante com login. Ela lê
a requisição, nunca o esquema, então é a mesma atrás de um proxy que termina o TLS.

## HtmlShellOptions

| Membro | Descrição |
| --- | --- |
| `Title` | O `<title>` da página |
| `HtmlClass` | Classe no elemento `<html>` |
| `ConfigureMetadata(seo => …)` | O que toda página diz de si enquanto não disser outra coisa, a descrição entre isso |
| `AddStyles(string)` | CSS do próprio app, depois da folha de estilo do tema (escape hatch) |
| `AddHeadTag(HtmlTag)` | Um elemento do head, como dado |

### O que o `<head>` contém

*Desde **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="AddStyles(string css)" src="src/eQuantic.UI.Server" -->

O `<head>` de uma página traz, nesta ordem:

1. **A folha de estilo do shell**, escrita no documento (veja abaixo), que traz:
   - **as invariantes do framework**, estruturais: `#app` é um quadro determinado (`height: 100dvh;
     display: grid`, o filho com `min-height: 100%`), o espelho web da janela nativa. Uma página de APP
     (raiz `Height = Fill`) recebe exatamente um viewport e rola internamente; uma página de DOCUMENTO
     (raiz de altura automática) transborda o quadro e o body rola como sempre rolou;
   - **a folha de estilo do tema**: os tokens, as classes que os componentes usam e o documento que ela
     desenha (superfície, texto, fontes, seleção, placeholder, barras de rolagem). Toda página é desenhada
     por ela, a do Photon quando o app não escolheu nenhum tema.
2. **O CSS do próprio app**, do `AddStyles`, na ordem em que foi acrescentado.
3. **As head tags do app.**

Quando o app liga a política (`UseContentSecurityPolicy`), todo `<script>` e todo `<style>` que o shell
escreve, no head e abaixo da página, leva o nonce do pedido: 128 bits aleatórios, feitos uma vez por
pedido, para que a política admita os elementos do próprio SDK e nada mais. É por isso que uma head tag
é um `HtmlTag` e nunca markup: o shell a renderiza a cada pedido e a carimba quando é um script ou um
style. Sem política, nada lê um nonce, e nenhum é escrito.

O `AddStyles` é o escape hatch para o que um tema ainda não sabe dizer. Cada chamada acrescenta, e o
CSS vem depois do SDK, então uma regra do app ganha todo empate e nunca apaga as do SDK sem querer.
Nada substitui o bloco do próprio SDK: as regras do documento são do tema, então não sobra nada para
um app substituir.

### Os dados de um tema são um arquivo próprio

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class ShellResources" src="src/eQuantic.UI.Server" -->

Os dados de um tema que o runtime ainda não traz não são escritos em cada documento. São um arquivo
nomeado pelo hash do seu texto, `/_equantic/shell/<hash>.js`, que o navegador busca uma vez,
comprimido, e guarda para toda página que visita, já que nunca muda sob esse nome. O tema do Photon,
que o runtime traz, não atravessa dado nenhum, tenha o app escolhido ele ou não. O documento em si
responde a um visitante, e sai comprimido só para uma requisição que não leva credencial nenhuma
([ConfigureCompression](#configurecompression)), então o que fica nele é o da própria página (o
markup, as classes atômicas, o estado e as strings) e a folha de estilo do shell. Uma folha linkada
seguraria a primeira pintura até chegar, uma ida e volta depois da do documento, então toda página a
leva e pinta sem esperar por nada.

### A folha de estilos como link, depois da primeira página

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="UseLinkedShellStylesheet()" src="src/eQuantic.UI.Server" -->

Um app cujos visitantes abrem muitos documentos pode, em vez disso, linkar a folha em toda página
depois da primeira.

A primeira página que um navegador abre continua levando a folha. Lida essa página, ele busca o
arquivo da folha, `/_equantic/shell/<hash>.css`, sem esperar por ele, e guarda um cookie `eq-shell`
que o nomeia. Toda página seguinte linka o arquivo, e o cache do navegador o responde. O que isso
compra e o que custa:

- poupa os bytes da folha, cerca de 15 KB com o tema do Photon, em todo documento depois do primeiro;
- escreve um cookie funcional, que nomeia o arquivo e nada sobre o visitante, e que um app pode ter de
  declarar no seu aviso de privacidade. Sob uma política de consentimento de cookies
  (`UseCookiePolicy`) sem consentimento dado, nada é escrito e toda página leva a folha;
- o documento varia por esse cookie, então uma CDN que guarda documentos em cache tem de variá-los
  por ele.

#### Ligar

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="bool LinkedShellStylesheet" src="src/eQuantic.UI.Server" -->

É um interruptor, aqui ou em `Eq:UI`:

```csharp
builder.Services.AddUI(options => options.LinkedShellStylesheet = true);
```

## MapPage: uma rota declarada ao lado de todo outro endpoint

*Desde **0.2.0-preview.13***  <!-- eq:since 0.2.0-preview.13 symbol="public static IEndpointRouteBuilder MapPage<TPage>" -->

```csharp
app.MapPage<HomePage>("/");
app.MapPage<DocPage>("/docs/{slug}", title: "Docs");
```

O atributo `[Page("/route")]` fica, e para uma página cuja rota faz parte do que ela É (um 404, um
login) ele continua sendo a melhor resposta. O `MapPage<T>` é para o resto: rotas que um app quer ler
num lugar só, rotas que diferem entre hosts, uma página montada num caminho que o arquivo dela não
tem por que conhecer. Ele também é o **único** jeito de rotear uma página de um assembly que não é seu.

Declare junto de onde todo outro endpoint é declarado, antes do `app.Run()`. A rota se registra nos
três lugares em que uma rota tem que existir (a tabela de endpoints, o índice de páginas do SSR, e a
tabela do cliente para a navegação SPA), então nada rio abaixo consegue distinguir os dois jeitos de
declarar uma rota. Uma rota que só se registra pela metade é pior que nenhuma: a página serve, e aí o
primeiro link no cliente para ela recarrega o documento inteiro sem razão visível.

Um tipo que não é componente lança no arranque se nomeando, em vez de na primeira requisição a uma
rota que ninguém consegue servir.

### Duas páginas com um mesmo nome

*Desde **0.2.0-preview.60***  <!-- eq:since 0.2.0-preview.60 symbol="Task<ServerRenderResult> RenderPageAsync(Type pageType" src="src/eQuantic.UI.Server" -->

Uma rota renderiza a sua página pelo TIPO da página, seja como for que a rota foi declarada, então
duas páginas com um mesmo nome em dois namespaces respondem cada uma na sua rota: o `Dashboard` do
app e um que uma biblioteca roteia, por exemplo. O servidor guardava as páginas pelo nome simples, e a
página registrada por último respondia nas duas rotas, sem erro. Dentro de um projeto o build ainda
recusa dois tipos de um mesmo nome (EQ1005), já que cada um vira um módulo com o nome dele.

## Uma página responde a HEAD como responde a GET

*Desde **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="MapGetAndHead" src="src/eQuantic.UI.Server" -->

Toda rota de página, um `[Page]` ou um `MapPage<T>`, e os módulos sob `/_equantic/` respondem a um
HEAD como respondem a um GET: o mesmo status e os mesmos headers, e nenhum corpo (RFC 9110, seção
9.3.2), então um monitor de disponibilidade, um verificador de links ou um crawler que pergunta com
HEAD lê uma página como ela é.

## Uma página é construída a partir dos serviços da REQUISIÇÃO

*Desde **0.2.0-preview.13***  <!-- eq:since 0.2.0-preview.13 symbol="CreateComponentInstance(Type componentType, IServiceProvider services)" -->

```csharp
builder.Services.AddScoped<IOrders, Orders>();   // um DbContext, uma unidade de trabalho, o tenant atual

public sealed class OrdersPage(IOrders orders) : StatelessComponent { … }
```

As páginas e os server actions são construídos a partir do `context.RequestServices`, nunca do
container raiz da aplicação: o .NET recusa entregar um serviço scoped a partir da raiz por design,
porque um serviço scoped resolvido ali sobrevive à requisição e passa a ser compartilhado por todas as
seguintes.

O caminho dos server actions é onde isso mais pesa, já que é exatamente ali que as coisas scoped
vivem.

> Invisível até se pedir ao container que confira: um container construído com as opções padrão
> entrega serviços scoped a partir da raiz muito alegremente, e o ASP.NET Core só valida em
> Development.

Uma página cujo próprio construtor lança diz isso, com a exceção que o explica.

## Middleware

### O endpoint dos Server Actions

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class ServerActionsEndpoint" src="src/eQuantic.UI.Server" -->

O `MapUI` mapeia o endpoint dos Server Actions, `POST /api/_equantic/actions`, que responde às chamadas RPC vindas do browser. O app não escreve outra chamada para ele.

```csharp
app.MapUI();
```

- **Anônimo para o middleware de autorização, decidido pela regra do SDK.** O endpoint leva `AllowAnonymous`, então o `UseAuthorization` do ASP.NET Core nunca decide uma action. O SDK decide, para cada uma, com a mesma regra de antes: o `[Authorize]` de um método fecha o `[AllowAnonymous]` do seu componente, e a fallback policy do app vale para a action que não nomeia nenhum requisito.
- **Roda depois de todo o pipeline do app.** `UseAuthentication`, `UseAuthorization`, `UseRequestLocalization` e todo outro middleware que o app escreveu rodam antes de uma action, onde quer que estejam, antes ou depois do `MapUI`: o endpoint roda depois de todo o pipeline.
- **Um `GET` para o endereço** é respondido pelo endpoint de fallback, já que o endpoint aceita só `POST`.

Server Actions são métodos marcados com `[ServerAction]` que executam no servidor e devolvem resultados ao cliente:

```csharp
[ServerAction]
public async Task<List<Todo>> LoadTodos()
{
    using var db = new AppDbContext();
    return await db.Todos.ToListAsync();
}
```

#### Validação antes de a action rodar

Antes de a action rodar, o endpoint valida cada argumento que desserializou com as DataAnnotations do .NET: os atributos do próprio parâmetro, cada atributo e `IValidatableObject` de um modelo e, recursivamente, cada propriedade que guarda um modelo e cada elemento de uma coleção. Um modelo é um tipo dos assemblies de onde uma action pode receber um (os assemblies escaneados e [os que o app nomeia](#um-tipo-de-outro-assembly)), e um ciclo no grafo encerra a caminhada.

```csharp
public sealed class Patient
{
    [Required] public string Name { get; set; } = "";
    public Address Address { get; set; } = new();
}

public sealed class Address
{
    [Required, RegularExpression(@"^\d{5}$")] public string PostalCode { get; set; } = "";
}

[ServerAction]
public Task Save(Patient patient, [Range(1, 100)] int page) => _patients.Save(patient);
```

Um erro leva como chave o seu caminho a partir do argumento, como o `Microsoft.Extensions.Validation` as escreve: `Name`, `Address.PostalCode`, `Items[0].Name`. Um argumento escalar, ou de coleção, leva o nome do parâmetro (`page`, `items[0].Name`), e um resultado de `IValidatableObject` que não nomeia membro leva o caminho do objeto, vazio na raiz.

Uma recusa é `400` com `application/problem+json`, o `HttpValidationProblemDetails` do próprio .NET, e a action não roda. Uma chamada válida é respondida como antes:

```json
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "One or more validation errors occurred.",
  "status": 400,
  "errors": {
    "Name": ["The Name field is required."],
    "Address.PostalCode": ["The field PostalCode must match the regular expression '^\\d{5}$'."],
    "page": ["The field page must be between 1 and 100."]
  }
}
```

- **Cultura.** Uma mensagem é escrita na cultura da requisição, que é a da página: o runtime a nomeia a cada chamada. O .NET traz as próprias mensagens das DataAnnotations só em inglês. O `ErrorMessageResourceType` e o `ErrorMessageResourceName` de um atributo, o resx do app, resolvem na cultura da página.
- **No navegador** a chamada lança `ServerValidationException` (namespace `eQuantic.UI.Primitives`): `Message` é o título do problema e `Errors` um `IReadOnlyList<FieldError>`, uma entrada por mensagem. Um `catch` em C# em volta da chamada a recebe, e qualquer outra falha lança como antes. Um formulário mostra a recusa nos seus campos sozinho: veja [Forms](Forms-pt-BR).
- **Não há como desligar.** Uma action que precisa aceitar um modelo inválido, um rascunho salvo pela metade, recebe um tipo sem os atributos.

```csharp
try { await Save(patient, page); }
catch (ServerValidationException refusal)
{
    foreach (var error in refusal.Errors) Console.WriteLine($"{error.Field}: {error.Message}");
}
```

#### Um tipo de outro assembly

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="AllowServerActionTypesFrom(" src="src/eQuantic.UI.Server" -->

Uma action recebe os tipos dos assemblies que o app varre. O assembly de qualquer outro tipo que uma action receba é
nomeado:

```csharp
options.AllowServerActionTypesFrom(typeof(OrderLine).Assembly);
```

### MapUI

Mapeia o roteamento SPA: toda rota `[Page]` ganha um endpoint, e um fallback serve o shell HTML para
todo o resto.

```csharp
app.MapUI();
```

No cliente, a navegação é um roteador SPA completo: navegação sem recarga, parâmetros de rota tipados,
layout persistente por reconciliação na navegação, guardas, prefetch e restauração de rolagem,
verificados de ponta a ponta pela suíte do Playwright.

O fallback responde a uma rota desconhecida com um **HTTP 404 de verdade**, nunca um 200 que só parece
um, para que crawlers e monitores aprendam a verdade. O que renderiza com esse status:

- **A página 404 do próprio app, quando declarada.** Roteie uma página write-once comum em `"/404"`
  e ela vira a página de não encontrado: renderizada no servidor e montada no cliente para toda URL
  desconhecida, com o tema do app, transpilada para o bundle do próprio app como qualquer página:

  ```csharp
  [Page("/404", Title = "Not found | My App")]
  public sealed class NotFoundScreen : StatelessComponent
  {
      public override VisualNode Build(ComponentContext context) => /* qualquer página */;
  }
  ```

  Uma página roteada em `"/500"` é registrada do mesmo jeito: em produção, quando o SSR da página
  pedida falha, aquela página renderiza com status 500. Uma página deixada para o navegador não falhou,
  e nunca é respondida com ela.

- **Uma embutida e estilizada, caso contrário.** O runtime pinta uma página de não encontrado mínima e
  ciente do tema (tokens via `var(--eq-color-*)`, fallback claro/escuro do SO quando o app não
  selecionou tema). O mesmo renderizador compartilhado dá suporte à página de erro de boot e à tela de
  boas-vindas sem páginas, e nenhuma delas depende de folha de estilo nenhuma existir.

Navegar direto para `/404` cai numa página mapeada e responde 200; só o fallback fala 404.

### RegisterServices / RegisterEndpoints

A costura pela qual um PACOTE estende o app, que é como o `UseChartJs()` e companhia são construídos,
em vez de algo que um app normalmente chama:

```csharp
options.RegisterServices(services => services.AddSingleton<IMyThing, MyThing>());
options.RegisterEndpoints(endpoints => endpoints.MapGet("/_mine/thing.js", …));
```

O primeiro roda dentro do `AddUI()`, o segundo dentro do `MapUI()`, então um pacote publica um método
de extensão e um app ganha os serviços e as rotas dele numa linha só.

### Estilo e ícones não precisam de registro

Não há `UseTailwind()` nem `UseLucideIcons()`, e a razão vale conhecer em vez de adivinhar:

- **O estilo** é um motor só: C# tipado rebaixado para classes atômicas deduplicadas, descrito em
  [Estilo](Styling-pt-BR). Nada é registrado e nenhuma folha de estilo utilitária é buscada. Qualquer
  CSS externo que você traga é assunto do build do seu app.
- **Os ícones** são catálogos, não provedores: você nomeia o glifo (`Icon(LucideIcons.Search)`) e o
  compilador embute aquele. Não há registro para acrescentar e nenhum nome para resolver em tempo de
  execução. Veja [Ícones](Icons-pt-BR).

### UseServerEvents

*Desde **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="UseServerEvents" src="src/eQuantic.UI.Server" -->

Deixa um componente ouvir o que o servidor publica num tópico tipado, por uma conexão por página, e
diz quem pode ouvir cada tópico. O `MapUI()` mapeia os endpoints. Veja
[Eventos do servidor](ServerEvents-pt-BR).

```csharp
builder.Services.AddUI(options =>
{
    options.UseServerEvents(events => events
        .Topic("prices", rule => rule.AllowAnonymous())
        .Topic("room:{roomId}", rule => rule.RequireAuthorization("RoomMember")));
});
```

### UseChartJs / UseApexCharts

Habilita os serviços e os endpoints de script de CDN das bibliotecas de gráfico.

```csharp
builder.Services.AddUI(options =>
{
    options.UseChartJs()
           .UseApexCharts();
});
```

## Hot reload (web)

Ligado em Development, e sob o `dotnet watch` em qualquer ambiente que não seja Production;
`options.HotReload` com `true` ou `false` decide no lugar. Rodar sob o `dotnet watch` sem perfil de
lançamento é rodar em Production, e Production só transmite as recompilações quando o app diz
`HotReload = true`: rode assim com `ASPNETCORE_ENVIRONMENT=Development`, ou diga isso. O
servidor observa os `*.cs` do app, entrega cada save a um eqc que mantém rodando, e manda todo
browser conectado atualizar por SSE (`/_equantic/hmr`). A página escuta exatamente quando o servidor
dela transmite: o servidor diz isso na configuração da página. O tempo de salvar até o frame que
desenha a edição é medido em todo pull request (`scripts/measure-edit-to-view.cs`).

O stream é a única fonte de reloads da página, e cada save recarrega a página uma vez. O `dotnet watch`
injeta um script de refresh próprio em toda página que serve, que recarregaria a página assim que o
servidor recebesse a edição, com os módulos de antes dela: enquanto o stream roda, a página diz a esse
script que já está tomada, e o script não se conecta.

Comportamentos que tornam o circuito confiável:

- Um reload disparado pelo hot reload **HIDRATA** a marcação do servidor quando o servidor tem a
  edição, o que o `dotnet watch` torna o caso comum: ele aplica cada save ao servidor em execução, e o
  rebuild se anuncia quando essa edição chegou, até cinco segundos depois do save. Quando nenhuma edição
  chega ao servidor (fora do `dotnet watch`, ou um save que não muda nada que o .NET compila), a página
  **MONTA** no lugar, renderizando no cliente com o código novo, já que adotar a marcação de antes da
  edição mostraria os pixels velhos.
- A página mantém o estado: os campos que o C# dela declara atravessam o reload e chegam à página
  nova, depois de ela hidratar, como uma mudança que o render seguinte desenha, ou antes de ela
  construir quando monta, cada um exatamente como o tipo que era em qualquer profundidade (um
  `long` numa lista, as chaves e os valores de um dicionário, um `Point`, os stores de um record),
  reconstruído como o estado que vem do servidor, e só num campo que a página nova ainda tipa do mesmo
  jeito. O payload do servidor para a página nunca sobrescreve um campo que o reload decidiu. Um campo
  que a edição removeu fica para trás, e um que ela adicionou mantém o inicializador. O mesmo vale para
  um campo que o reload não consegue devolver exatamente: um que guarda um NaN ou um zero negativo, um
  controlador ou um serviço, um dicionário ordenado, uma lista de records do próprio app, ou um tipo
  que a edição mudou. Uma página que faz prefetch declara ao browser os tipos dos seus campos; em
  qualquer outra página, um `long`, uma data, um dicionário ou um record só entra num campo cujo
  inicializador é vazio ou nulo onde a página o declara, já que nada mais diz que o código editado
  ainda o espera.
- O stream nomeia a execução do servidor em toda conexão, e uma página que se reconecta a outra
  execução recarrega: um restart, o que o `dotnet watch` faz depois de uma edição que o hot reload não
  consegue aplicar, chega a toda aba aberta.
- Um rebuild que não compila manda os seus erros, que o overlay de desenvolvimento mostra sobre a
  página. A página continua rodando o código que tem, e o próximo save que compila a recarrega.
- Uma mudança num arquivo do próprio `wwwroot` do app também recarrega a página, que a hidrata, como
  o script do `dotnet watch` faria. A saída do eqc é anunciada pelo rebuild que a escreveu.
- O canal SSE manda um comentário `: ping` a cada 20s para que proxies que derrubam conexões ociosas e
  o Kestrel mantenham a requisição estacionada viva; a reconexão do próprio `EventSource` do browser
  trata quedas transitórias.
- Nenhum MSBuild roda por save. O servidor pergunta uma vez ao MSBuild do projeto, enquanto o app
  arranca, como iniciar o eqc, com o arquivo de respostas que o build escreve, e mantém esse eqc
  rodando: cada save é uma compilação que ele responde numa linha, a partir da compilação do projeto
  que mantém entre saves, com os arquivos que o save mudou substituídos nela. Um arquivo adicionado ou
  removido, ou uma referência que mudou, carrega a compilação de novo. Um save que muda só código dentro dos corpos compila de novo apenas os
  arquivos que mudou e os arquivos cuja compilação os leu, e aproveita cada outro arquivo como o
  compilou: editar uma tela compila essa tela. Um save que muda uma declaração (uma assinatura, uma
  constante, um atributo) compila todos os arquivos. O servidor é dono do processo: o eqc termina com o servidor,
  uma compilação que passa do limite o para, e o save seguinte o inicia de novo, como faz depois que o
  eqc morre. Um save que não compila mostra os erros no overlay, e o próximo compila de novo sem nada
  reiniciado. O arquivo do projeto não está entre o que um save muda: o `dotnet watch` reinicia o app
  quando ele muda.
- A reconstrução loga a duração.
- O eqc escreve a saída no lugar, um módulo, um mapa ou um catálogo só quando o texto mudou, e remove
  ele mesmo o que deixou de produzir, só depois de escrever o resto e pelo que a compilação produziu,
  nunca pela hora de um arquivo, e
  `wwwroot/_equantic` é declarada como saída de build (`DefaultItemExcludes`), que o `dotnet watch`
  ignora: uma reconstrução nem deixa a página sem os módulos, nem adiciona um arquivo em que o
  `dotnet watch` pararia.
- Parar o app para uma reconstrução ainda em curso e encerra todo stream, então um reinício (o que o
  `dotnet watch` faz depois de uma edição que o hot reload não consegue aplicar) nem deixa o eqc
  escrevendo ao lado do build seguinte, nem espera por uma aba aberta.

Escopo: este pipeline atualiza o CLIENTE, enquanto o C# do próprio servidor (server actions, corpos de
SSR) roda o assembly carregado. Para edições no servidor, rode sob `dotnet watch run`: o hot reload do
.NET remenda o servidor em execução no processo, e este pipeline continua tratando a metade cliente.

## O overlay de erro: uma pilha em C#, porque quem desenvolveu escreveu C#

Um erro não capturado em desenvolvimento levanta o modal no estilo do Next.js (mensagem, quadro de
código, pilha de chamadas), exceto que a pilha que ele mostra é **C#**: `Screens/PaymentsPage.cs:441`,
com as linhas do arquivo C# que falharam renderizadas e realçadas. Uma pilha de JS minificado é ruído
de uma máquina que quem desenvolve nunca pediu para conhecer.

Como funciona: o `.js.map` do próprio bundle, que um build Debug escreve, cai no C#: arquivo, linha,
e o próprio texto do código, embutido no mapa. O Bun mapeia o JavaScript só até o intermediário TS,
então o eqc compõe esse mapa com o seu próprio `.ts.map` (do TypeScript ao C#) durante o build, em C#,
sem instalar nada. Um mapa que o eqc não conseguiu compor fica como o bun o escreveu, levando ao
intermediário, e o eqc o reporta no log do build; para esse caso o browser dá um segundo salto pelo
`.ts.map` ao lado do intermediário, servido em desenvolvimento em `/_equantic/src-map/{name}` e
respondendo 404 em produção. Um frame que não mapeia para lugar nenhum fica rotulado `(js)`, e um que
só chega ao intermediário fica com a resposta em TypeScript, porque uma afirmação verdadeira sobre
onde o mapeamento parou vence uma linha C# adivinhada.

A precisão é no nível de INSTRUÇÃO: o frame cai na instrução de C# que lançou ou que chamou, o bloco
de uma lambda incluído (a página [Depuração](Debug-pt-BR) diz o que ainda aponta para a instrução ao
redor).

## Renderização no servidor (SSR)

*Desde **0.2.0-preview.1***  <!-- eq:since 0.2.0-preview.1 symbol="interface IServerPrefetch" -->

Quando o SSR está ligado, o framework:

1. Encontra o componente `[Page]` que casa com a rota
2. Cria a instância do componente (com suporte a DI)
3. Coleta as dependências de asset (veja [Assets](Assets-pt-BR))
4. Coleta os metadados de SEO (veja abaixo)
5. Renderiza a árvore de componentes para HTML
6. Serializa o estado para a hidratação no cliente
7. Serve a página HTML completa

### Dados do servidor no primeiro render (`IServerPrefetch`)

Uma página declara os dados de que precisa, o pipeline de SSR **os aguarda antes de construir a
árvore**, e os valores viajam ao browser para que a hidratação veja exatamente o que o servidor
renderizou. O markup carrega números reais para os crawlers, e o cliente nunca pisca um estado vazio
virando um preenchido.

```csharp
public sealed class HomePage : StatelessComponent, IServerPrefetch
{
    private PackageStats _stats = PackageStats.Empty;

    [ServerOnly]
    public async Task PrefetchAsync(IServiceProvider services, CancellationToken cancellationToken)
        => _stats = await services.GetRequiredService<IPackageStats>().LoadAsync(cancellationToken);

    public override VisualNode Build(ComponentContext context) => new HeroSection(_stats);
}
```

Três coisas decidem se isso funciona:

- **O `[ServerOnly]`** mantém a implementação fora do bundle do cliente, seja qual for o tipo que
  declara o método, então ela pode usar a superfície inteira do servidor: `HttpClient`, EF, os serviços
  da própria requisição.
  Código do cliente que alcança um método assim através do membro de interface que ele implementa, ou
  do método que ele sobrescreve, é recusado (`EQ2010`): o navegador chamaria um membro que o gêmeo não
  tem. `PrefetchAsync` cumpre `IServerPrefetch`, que só o servidor chama, então compila.
  Numa **classe** diz o mesmo do tipo inteiro — um serviço de compilação Roslyn, um warm-up hospedado,
  um repositório que vive no projeto web: nenhum módulo é emitido para ela, então suas chamadas
  server-only nunca são lidas como código do cliente (0.2.0-preview.46). Um componente atravessa como
  quer que esteja marcado, e uma classe que o código do cliente nomeia não deve carregá-lo: o build
  recusa esse código (`EQ2010`), para a classe da própria app como para a de um projeto referenciado.
  Uma classe, um record ou uma classe estática que nenhum componente nomeia não precisa de marca
  nenhuma: o build escreve um módulo só para o que um componente alcança pelo que importa, então um
  middleware, um endpoint ou um leitor de configuração é código de servidor por inferência, e também um
  `[GeneratedRegex]` que o gerador de regex implementa ao lado. Um componente atravessa como
  quer que esteja marcado, e o que dele roda só no servidor é um membro `[ServerOnly]` ou uma Server Action.
- **Guarde o resultado onde a página o lê.** Um campo, uma auto-property e um parâmetro do construtor
  primário que o prefetch reescreve atravessam todos, cada um sob o nome pelo qual o código do browser
  o lê (abaixo).
- Ele roda **uma vez por requisição, antes do primeiro build**, que é o que o diferencia de carregar
  num handler e chamar `SetState`.
- **Uma seção stateful é desenhada com o que a página carregou.** A página é construída antes de o
  prefetch rodar e de novo depois, e uma posição mantém um `StatefulComponent` de um build ao outro.
  Enquanto o servidor carrega os dados da página, mantém só o componente que carrega dados ele mesmo:
  qualquer outro componente stateful que a página constrói, `new HeroSection(_stats)` escrito como
  `StatefulComponent`, é construído de novo com o que a página tem depois de carregar, como o browser o
  constrói.

Hosts nativos renderizam localmente e não fazem prefetch nenhum: um shell Photon carrega os mesmos
dados antes de construir a árvore, como uma chamada explícita.

#### Uma lista que a página muda

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="takeServerData" src="src/eQuantic.UI.Runtime" -->

O que o servidor carregou fica com o componente para o qual foi carregado. Quando a página acrescenta,
remove ou reordena componentes que carregam os próprios dados, dê uma `Key` a cada um:

```csharp
public sealed class StockRow(string item) : StatelessComponent, IServerPrefetch
{
    private int _inStock;

    [ServerOnly]
    public async Task PrefetchAsync(IServiceProvider services, CancellationToken cancellationToken)
        => _inStock = await services.GetRequiredService<IStock>().CountAsync(item, cancellationToken);

    public override VisualNode Build(ComponentContext context) => Text($"{item}: {_inStock} in stock");
}

public sealed class StockList : StatefulComponent
{
    private List<string> _items = ["Bolts", "Nuts", "Washers"];

    public override VisualNode Build(ComponentContext context) =>
        Column(gap: Space.S3, children: [
            Button("Remove the first", onPressed: () => SetState(() => _items = [.. _items.Skip(1)])),
            .. _items.Select(item => StockRow(item, key: item)),
        ]);
}
```

- **Uma key leva os dados junto com o componente.** Inverta a lista e cada linha mantém a sua
  contagem. Remova a primeira linha e a contagem dela sai junto.
- **Sem key, um componente stateless é reconhecido pelos argumentos.** As linhas acima ainda mostrariam
  as próprias contagens, mas uma linha que o servidor nunca viu mostraria a contagem que o lugar dela
  guardava. Um componente stateful fica no lugar com o que carregou, como um `State` do Flutter.
- **Dê uma key ao que o layout desenha para a página do endereço.** Uma navegação muda o endereço
  primeiro e traz os dados da próxima página depois. Com `key: item`, a barra do próximo item mostra os
  valores padrão até os dados dela chegarem. Sem key, uma barra stateless mostra os dados do item anterior
  ao lado do próximo item até lá.
- **Um argumento é sempre do pai.** Quando a página entrega um valor novo a um componente, ele mostra
  esse valor e mantém o resto do que carregou.
- **Um componente com uma key que o servidor nunca viu mostra os seus valores padrão**, porque o browser não
  consegue rodar o prefetch dele. Carregue os dados com uma Server Action e entregue-os como argumento.
- **Um componente que sai e volta** com a mesma key e os mesmos argumentos mostra o que o servidor
  carregou para ele.

#### De quem é a lista

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="ownCopy" src="src/eQuantic.UI.Runtime" -->

Uma lista, um dicionário ou um record que um componente guarda tem um só dono no browser, como no .NET:

```csharp
public sealed class Crate(List<string> packed, Action onPacked) : StatefulComponent, IServerPrefetch
{
    private string _destination = "";

    [ServerOnly]
    public async Task PrefetchAsync(IServiceProvider services, CancellationToken cancellationToken)
        => _destination = await services.GetRequiredService<IStock>().DestinationAsync(cancellationToken);

    public override VisualNode Build(ComponentContext context) =>
        Button($"Pack nuts for {_destination}", onPressed: () =>
        {
            packed.Add("Nuts");
            onPacked();
        });
}
```

- **O que a página entrega a um componente é o próprio objeto da página.** O `packed` acima é a lista que a
  página criou, então o que o componente acrescenta aparece também na lista da página, e `onPacked` deixa a
  página se construir de novo.
- **O que o servidor carregou é do próprio componente.** Cada instância que recebe esses dados ganha uma
  cópia nova, então um item riscado em uma continua na próxima que mostrar os mesmos dados.
- **Um prefetch que escreve em um argumento dá ao componente um objeto só dele.** O componente mostra o que o
  prefetch fez, e o da página fica como a página o criou, porque o browser nunca roda um prefetch. Carregue em
  um campo do componente, e o argumento continua compartilhado.

#### O que atravessa, e sob que nome

*Desde **0.2.0-preview.60***  <!-- eq:since 0.2.0-preview.60 symbol="HydratedMemberAttribute" src="src/eQuantic.UI.Primitives" -->

O build anota o que um componente com prefetch leva ao browser. Um source generator, que o SDK
adiciona a todo app, lê cada componente como o C# o declara e escreve um **manifesto de hidratação**
no próprio assembly do app: uma entrada por valor, com o membro nomeado como o C# o declara. O servidor
escreve a carga só a partir dessas entradas, e o eqc escreve a adoção do gêmeo a partir das mesmas,
então cada valor atravessa sob o nome com que o gêmeo o declara, e as duas metades não têm como
discordar.

```csharp
public sealed class StatsPage : StatelessComponent, IServerPrefetch
{
    public long Downloads { get; private set; }

    [ServerOnly]
    public async Task PrefetchAsync(IServiceProvider services, CancellationToken cancellationToken)
        => Downloads = await services.GetRequiredService<IPackageStats>().CountAsync(cancellationToken);

    public override VisualNode Build(ComponentContext context) =>
        Column(children: [Text($"{Downloads} downloads"), Quote("acme")]);
}

public sealed class Quote(string symbol) : StatelessComponent, IServerPrefetch
{
    [ServerOnly]
    public Task PrefetchAsync(IServiceProvider services, CancellationToken cancellationToken)
    {
        symbol = symbol.ToUpperInvariant();
        return Task.CompletedTask;
    }

    public override VisualNode Build(ComponentContext context) => Text(symbol);
}
```

`Downloads` atravessa como `downloads`, e `symbol` como `symbol`, para dentro de um `Quote` que o
browser constrói com `"acme"` exatamente como o servidor construiu: o que ele desenha depois da
hidratação é `ACME`, o valor que o prefetch deixou. Um delegate não atravessa, nem uma dependência que
o browser resolve sozinho (veja abaixo). Uma propriedade com corpo próprio não guarda nada, então o
browser a calcula de novo a partir dos valores que atravessaram.

#### Um membro tem o nome que o seu gêmeo tem

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class MemberNames" src="src/eQuantic.UI.Server" -->

Cada membro de um valor que chega ao browser, no estado de uma página, no que uma Server Action responde ou num tópico,
atravessa sob o nome pelo qual o código do browser o lê: o nome em C# com a primeira letra em minúscula, seja o que for que
venha depois dela.

```csharp
using System.Text.Json.Serialization;

public sealed record Product(long ID, string SKU, [property: JsonPropertyName("unit_price")] decimal Price);
```

Um `Product` atravessa como `{"iD":"1","sKU":"tea","price":"2.5"}`, e o seu `ID`, o seu `SKU` e o seu `Price` respondem no
browser o que respondem no servidor. `[JsonPropertyName]` dá nome a um membro no JSON de uma API sua, que continua a dizer
`unit_price`. Um dicionário marcado com `[JsonExtensionData]` atravessa inteiro, como um membro próprio, e volta um dicionário.

#### O que um valor calcula fica para trás

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="TwinWire" src="src/eQuantic.UI.Server" -->

Um record ou um struct do próprio app atravessa com os membros que recebeu, e sem os que calcula. O browser reconstrói o
valor no mesmo tipo, cuja propriedade os calcula de novo:

```csharp
public record OrderLine(string Name, int Quantity, decimal Price)
{
    public decimal Total => Quantity * Price;
}
```

Uma página que guarda uma `List<OrderLine>` escreve o nome, a quantidade e o preço de cada linha no HTML, e nenhum
total: `line.Total` responde no browser o que responde no servidor. O que uma Server Action responde e o que um tópico
publica são escritos do mesmo jeito.

- **O que o valor recebeu sempre atravessa:** um parâmetro posicional, uma propriedade com `set` ou `init`, uma que o
  tipo define ao ser construído (`public int Made { get; } = 7;`) e uma cujos acessores compartilham um `field`.
- **Em qualquer outro lugar, todo membro atravessa:** um valor guardado como `object`, um dentro de uma
  classe, um de um tipo que um pacote traz e um que um componente genérico declara com o próprio parâmetro de tipo (a
  `List<T>` de um `Feed<T>`).
- **Um programa seu que chama uma Server Action, ou lê o stream de um tópico, não recebe os membros calculados.** Dê a ele um
  endpoint próprio com `app.MapGet`, que escreve toda propriedade pública como o ASP.NET Core faz.

Um record que deriva de outro chega inteiro: um `long`, um `decimal`, uma data ou um record que a base declara é lido de
volta como esse tipo, como os membros do próprio record derivado.

#### Uma base numa biblioteca de classes

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class BundleHydration" src="src/eQuantic.UI.Server" -->

Um componente leva o que uma base dele carregou onde quer que essa base esteja declarada, no app ou numa biblioteca de
classes que o app referencia, e o build escreve a segunda ao lado do bundle, porque a biblioteca é outro assembly
([O que uma base dela carrega](BuildFlow-pt-BR#o-que-uma-base-dela-carrega)).

#### Todo campo é público

*Desde **0.2.0-preview.43***  <!-- eq:since 0.2.0-preview.43 symbol="IsDependency" src="src/eQuantic.UI.Server" -->

A carga é escrita dentro do HTML servido. Um valor que o prefetch guarda é legível por qualquer um
que veja a fonte da página — ele deixa de ser "dado do servidor" no instante em que cai num campo.

Carregue o que a página **mostra**, e nada mais. O token de acesso usado para buscar, a connection
string por trás da consulta, o id interno de que você só precisou enquanto carregava: nada disso
pertence a um campo.

Um segredo não pertence a nenhum dos dois lugares. Um `[ServerAction]` roda no servidor e pode
**usar** um — ler um token, abrir uma conexão, chamar uma API com ele — mas o valor de retorno dele
é serializado para o browser exatamente como um campo é, então devolva a **resposta** e nunca o
segredo que a produziu. A regra é a mesma dos dois lados: o que atravessa é o que a página pode
mostrar.

O que **não** viaja é uma **dependência**: um campo cujo tipo é uma interface de fora de `System`,
que o cliente resolve por conta própria — a mesma regra que o compilador aplica ao decidir que um
parâmetro de construtor é uma capacidade e não um valor. A exclusão de `System` é deliberada e não
é um detalhe: `IReadOnlyList<T>` é como um componente *recebe* seus itens, então pular toda
interface apagaria estado em vez de proteger qualquer coisa.

Todo o resto que **pode ser escrito** viaja, inclusive uma `string` que ninguém quis publicar, menos
um serviço que o container entrega a uma página, que atravessa como o que a página lê dele (abaixo).
Um delegate e um valor que falha ao serializar ficam de fora — mas leia isso pelo que é, uma regra de
robustez para que um campo ruim não esvazie a carga inteira. **Não** é proteção: nunca conte com um
valor ser inserializável para mantê-lo fora da página.

#### Um serviço atravessa como o que a página lê dele

*Desde **0.2.0-preview.60***  <!-- eq:since 0.2.0-preview.60 symbol="ServerValueEscapes" src="src/eQuantic.UI.Generators" -->

Uma página é construída com os serviços da requisição, e o browser a constrói sem nenhum: o router
constrói uma página sem argumentos. Então um serviço que o container entrega a uma página como uma
**classe** nunca atravessa inteiro. Ele atravessa como o que o código da página que roda no browser lê
dele: se é nulo, e os membros que lê, até chegar a um escalar (um número, um texto, uma data, um enum,
um GUID) ou a uma lista, um dicionário, um conjunto, um conjunto ordenado, uma fila, uma pilha ou uma
lista encadeada de escalares, que atravessam inteiros e chegam como as coleções do próprio browser. Um
struct e um par também são lidos membro a membro, porque o que o serializador do servidor escreve
deles não é o que o código do browser lê. Uma coleção ordenada chega na ordem do tipo do elemento,
como o comparador padrão do .NET a ordena: um texto na cultura atual, um decimal ou uma data pelo
valor. E um conjunto ou um dicionário que a cópia do browser responderia de outro jeito não atravessa:
um com um comparador próprio (um conjunto que ignora maiúsculas, lido também através de um
`ReadOnlyDictionary` ou de um `ImmutableHashSet`), um ordenado por qualquer comparador que não o
padrão do tipo do elemento, e um conjunto de uma classe sua, cuja igualdade nada consegue ler. O
servidor deixa essa leitura de fora, mantém o resto do valor e registra no log.

```csharp
[Page("/login")]
public sealed class LoginPage(SiteIdentity? identity) : StatelessComponent
{
    public override VisualNode Build(ComponentContext context) =>
        Link(identity is null ? "/signin" : "/account",
            Text(identity is null ? "Sign in" : $"Signed in as {identity.DisplayName}"));
}
```

`identity` atravessa como `{ "displayName": "Ada" }`, ou como `null`: o browser desenha o ramo que o
servidor desenhou, e a `Authority` da identidade, que a página nunca lê, não está em lugar nenhum do
HTML. O build segue o valor por um teste de nulo, uma leitura de membro, um pattern, uma variável
local, um campo onde a página o guarda, um membro que o devolve, e um componente ou um método do app
que o recebe, cujas leituras se juntam às da página. Ele lê só os membros que rodam no browser, então
um valor que só o `PrefetchAsync` ou outro membro `[ServerOnly]` lê não atravessa nada.

Qualquer outro uso falha o build com [EQ2114](Diagnostics-pt-BR), com o nome da página, do valor e da
expressão: um método chamado nele, o valor passado onde o build não tem o fonte, convertido em texto,
comparado, enumerado, guardado numa coleção, lido através de um membro que um tipo do .NET declara num
valor que não atravessa inteiro (o `Count` de uma lista ou de um conjunto de objetos, o `Value` de um
par, que o browser responde pela sua própria forma do tipo), lido através de um tipo cujo membro com esse nome o tipo do próprio valor esconde (`new`), ou
lido enquanto a página é construída, antes de o browser o ter. Decida no servidor, no `PrefetchAsync` ou num membro `[ServerOnly]`, e guarde o resultado num
campo; ou chame uma `[ServerAction]` quando o estado do browser é uma entrada.

O container também tem a última palavra. Um valor escrito inteiro que ele entrega como serviço,
registrado com o próprio tipo ou como uma interface ou um tipo base de que o tipo do valor deriva, fica
fora da página, e o log diz qual membro o guardava e como que serviço está registrado: um campo do tipo
`object` é o único lugar onde o build não consegue ver o que um valor é.

#### Um objeto que cada lado cria fica com ele

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="HostHandRule" src="src/Shared" -->

Parte do que uma página guarda num campo não é dado. O navegador de rotas move a página em que está, o controller de um
editor ou de um formulário guarda o que se digita deste lado, e um nó é o que a página constrói. O do servidor não diz
nada ao navegador, que tem o seu, então um campo assim não atravessa, e o navegador começa com o que o seu próprio
código cria:

```csharp
[Page("/profile")]
public sealed class ProfilePage : StatefulComponent, IServerPrefetch
{
    private readonly FormController _form = new();
    private Navigator? _navigator;
    private string? _name;

    [ServerOnly]
    public async Task PrefetchAsync(IServiceProvider services, CancellationToken cancellationToken)
        => _name = await services.GetRequiredService<IProfiles>().NameAsync(cancellationToken);

    public override VisualNode Build(ComponentContext context)
    {
        _navigator = Navigator.Of(context);
        if (_name is not null && _form.Fields.Count == 0) _form.Add("name", _name);
        return Column(children: [
            new FormInput(_form, "name", "Nome"),
            Button("Início", onPressed: () => _navigator.Go("/")),
        ]);
    }
}
```

`_name` atravessa. `_form` e `_navigator` não, e o botão navega. O servidor também executa o `Build` antes do prefetch,
quando `_name` ainda é nulo, então o formulário recebe o seu campo assim que há um nome.

A regra lê o que o tipo é e não pede atributo: uma classe do SDK que não pode ser refeita a partir do que responde em
público fica, e também uma classe sua que derive de uma, uma lista, um array ou uma tupla delas, e um record ou uma
classe sua que sempre recebe uma, como `record Entry(string Title, VisualNode Icon)`. Declarado `VisualNode?`, o ícone
pode faltar, e o record atravessa. Também atravessa um que o calcula, como uma propriedade `Badge` que responde
`new Text(Name)`: o navegador a calcula de novo. Todo outro record, struct e classe sua é dado, e atravessa.

O que o servidor escreveria num objeto assim nunca chega ao navegador, então um `PrefetchAsync` ou um membro
`[ServerOnly]` que preenche um faz o build falhar com [`EQ2117`](Diagnostics-pt-BR). Guarde o que foi carregado num campo
próprio, como `_name` acima, e entregue-o ao objeto no `Build`. Perguntar algo a um deles é aceito, como em
`_navigator?.Location`, exceto por um método do SDK que recebe algo: `Insert(text)` responde se inseriu, então um que
recebe um argumento é lido como quem preenche. O build segue o objeto pelos nomes que o código lhe dá, uma variável local,
um padrão, um laço ou o parâmetro de uma lambda, para dentro de uma lista ou de um objeto que ele guarda
(`_editor.KeyBindings`), e para dentro dos métodos privados que só o código do servidor chama. Não segue o que um método da
página devolve, o que você põe numa lista ou num objeto seu e lê de volta, uma variável local que recebe também outro
objeto, um método que recebe a própria página, nem um método que o código do navegador também chama, que preenche lá o do
próprio navegador.

#### Uma classe sua volta como era

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class ClassTwin" src="src/eQuantic.UI.Compiler" -->

Uma classe sua num campo é dado, e o que o navegador tem ali é um objeto dessa classe. O que o código da própria página
criou fica, e recebe o que a classe mostra. Onde o campo começa vazio, um é feito pelo construtor da classe, como o
System.Text.Json faz. Dos dois jeitos ele tem os seus métodos, e uma lista por trás de uma propriedade só de leitura
volta para a lista, então o que a página adiciona se junta ao que o servidor carregou:

```csharp
public sealed class Basket
{
    private readonly List<string> _lines = new();
    public IReadOnlyList<string> Lines => _lines;
    public void Add(string line) => _lines.Add(line);
}

[Page("/basket")]
public sealed class BasketPage : StatefulComponent, IServerPrefetch
{
    private Basket? _basket;

    [ServerOnly]
    public async Task PrefetchAsync(IServiceProvider services, CancellationToken cancellationToken)
        => _basket = await services.GetRequiredService<IBaskets>().OfTodayAsync(cancellationToken);

    public override VisualNode Build(ComponentContext context) => Column(children: [
        Text($"{_basket?.Lines.Count ?? 0} itens"),
        Button("Adicionar leite", onPressed: () => SetState(() => _basket?.Add("leite"))),
    ]);
}
```

O que uma classe guarda para si não é enviado: um contador que nenhuma propriedade pública responde, um ouvinte, um
parâmetro que só os métodos leem. O objeto do navegador tem o que o seu próprio construtor lhe deu. Onde o
`PrefetchAsync` mudou um deles e o código do navegador o lê, o build falha com [`EQ2021`](Diagnostics-pt-BR) naquela
linha, e nomeia o campo e o método que o lê. Mostre-o com uma propriedade pública, ou guarde num campo o que foi
carregado e faça o objeto a partir dele no `Build`. Uma entidade com um número de versão privado para o repositório,
numa página que desenha o que a entidade mostra, compila. Uma Server Action que responde com um objeto seu segue a mesma
regra. Onde o `PrefetchAsync` entrega a própria página a um código que o build não consegue ler, o `loader.Fill(this)`
de um pacote, o `EQ2021` é um aviso no membro que ele pode ter mudado.

Um objeto que o prefetch faz no lugar onde o entrega, `_counter = new Counter { Title = "a" }`, está como o construtor o
deixa dos dois lados, então um contador que só um clique aumenta compila. Um setter que marca o objeto além de guardar o
valor, com `_dirty = true`, é `EQ2021` onde o navegador lê a marca, porque é por esse setter que o navegador entrega o
valor ao objeto. Um membro que o `[JsonIgnore(Condition = …)]` omite por ser nulo ou o valor padrão atravessa do mesmo
jeito, ou o objeto do navegador ficaria com o que o construtor lhe deu.

Nada do que é enviado diz de qual classe é um objeto. Um membro declarado como uma interface sua começa no navegador
como o código da própria página o deixa, e um que o prefetch preenche e o navegador lê também é `EQ2021`, assim como um
declarado como uma classe da qual outras derivam, onde o que o navegador faz depende de qual delas é. Declare a classe.

#### Um serviço que um componente recebe por uma interface

Um componente que recebe um serviço do próprio app pelo construtor, como interface, o recebe em todo
alvo a partir de um registro em `Program.cs`:

```csharp
// Program.cs
builder.Services.AddSingleton<IWalletLedger, WalletLedger>();

// The component
public sealed class WalletApp(IWalletLedger ledger) : StatefulComponent { … }
```

O servidor e o Photon o resolvem pelo container. O build escreve o mesmo registro no browser: onde quer
que o código do browser resolva `IWalletLedger`, ele constrói `WalletLedger` como o container constrói,
pelo construtor público mais amplo, com cada serviço que ele recebe resolvido do mesmo jeito, e mantém
uma instância para um singleton (um serviço scoped vive o mesmo tanto, já que uma sessão do browser é um
escopo). Assim `WalletLedger` cruza para o browser como qualquer tipo que uma página alcança, e uma
classe que o browser não consegue rodar falha o build na fronteira do cliente, nunca na hidratação. Um
registro só cruza onde o browser resolve o seu serviço, então um serviço que só o servidor usa nunca é
compilado para o browser.

O build recusa com `EQ2116` um componente que não funciona sem um serviço que o browser não consegue
construir: um que `Program.cs` não registra, registra só como factory ou instância, ou registra mais de
uma vez. Declare o parâmetro como `IWalletLedger?` quando o componente funciona sem ele.

### …e numa NAVEGAÇÃO do cliente

*Desde **0.2.0-preview.21***  <!-- eq:since 0.2.0-preview.21 symbol="NavigationHeader" src="src/eQuantic.UI.Server" -->

Um link dentro de um app já iniciado não carrega um documento novo, mas a página que ele abre precisa
dos dados que o prefetch dela carrega, senão renderiza o estado vazio que foi escrita para mostrar
enquanto os dados carregam, sem nada carregando. O head dela também precisa do próprio título e do
próprio canônico: um head que mantivesse os do documento anterior seria, para um crawler, uma página
afirmando que duas URLs são o mesmo documento.

Por isso o roteador pede os dados da página à **própria rota de destino**, carregando um cabeçalho:

```
GET /docs/Photon        X-EQ-Navigate: 1
→ { "title": "Photon | …", "head": "<link rel=canonical …>", "state": { … } }
```

Ir à rota em vez de a um endpoint lateral é a parte que sustenta tudo: os parâmetros de rota, a query e
a resolução da página são os que uma carga completa teria, porque É a mesma rota. Um endpoint lateral
recebendo um caminho teria que reimplementar os três.

O estado chega pela mesma porta que a carga do SSR usa, então os valores que um `IServerPrefetch`
carregou já estão no lugar antes do primeiro build. O head é remendado **por identidade**, no atributo que nomeia uma
tag (`name`, `property`, `rel`), nunca acrescentando ao fim, ou o canônico da página anterior
sobreviveria ao lado do novo. Uma falha não é fatal: a página então renderiza exatamente o que
renderizava antes disto existir.

**Ele não desenha.** O `PreparePageAsync` roda o mesmo código que o shell roda menos o markup: uma
navegação de cliente já tem o componente e constrói a árvore sozinha, então HTML renderizado aqui seria
HTML jogado fora. Acessível uma vez por navegação, e nem um pouco uma vez por link sob o ponteiro,
que é sobre o que a próxima seção fala.

### O roteador e o servidor escolhem a mesma página

*Desde **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="routerDisagrees" src="src/eQuantic.UI.Runtime" -->

O servidor desenha a página que o seu roteamento resolve para uma requisição, depois de tudo o que o middleware do app fez com ela; o roteador do navegador resolve uma URL só pela tabela de rotas. Quando os dois escolhem diferente, uma navegação que o roteador atende mostra a sua página com os dados que o servidor carrega para a outra: um site que reescreveu `/` para o seu catálogo no servidor viu a página inicial desenhar textos vazios depois de uma troca de idioma, e nada dizia por quê.

Por isso o navegador os compara, no carregamento (a página que o documento diz que o servidor desenhou) e depois de cada navegação do cliente (o payload nomeia a página do servidor, `"page": "CataloguePage"`). Em desenvolvimento, uma página diferente é um erro no console:

```
[eQuantic.UI] the server drew CataloguePage, the router chose HomePage for /. …
```

A produção não diz nada. O `HydrationAssert` falha com isso em qualquer um dos ambientes (veja [Testing](Testing-pt-BR)).

Para servir uma página no caminho de outra, declare-a ali em vez de reescrever a requisição: dê à página a rota (`[Page("/")]`, ou `MapPage`), ou deixe a página que a rota declara desenhar o que aquele host deve mostrar. Uma reescrita esconde o caminho da tabela de rotas que o navegador lê.

### Um link sob o ponteiro chega quente

*Desde **0.2.0-preview.23***  <!-- eq:since 0.2.0-preview.23 symbol="data-prefetch" src="src/eQuantic.UI.Web" -->

Apontar para um link do app aquece as duas metades da navegação que ele sugere: o bundle da página, e a
carga acima. O clique que segue faz **nenhuma requisição**.

Medido no próprio site desta wiki, num documento grande: **172 ms → 28 ms** até o primeiro remendo no
DOM.

Três coisas têm que ser verdade:

- **Um link tem que convidar.** O roteador aquece uma rota no hover quando o link dela carrega
  `data-prefetch`, e o framework marca com ele todo destino interno ao app; uma URL absoluta é o
  servidor de outra pessoa e não o carrega.
- **A resposta aquecida tem que ser ENCONTRADA.** O hover guarda a carga sob a mesma chave com que o
  clique a procura. Um cache em que ninguém acerta é pior que nenhum cache, porque ele custa a requisição que estava lá para
  poupar, e parece estar funcionando.
- **O roteador pergunta uma vez por link** e engole as falhas, então o pior caso é trabalho que o
  clique ia fazer de qualquer forma, feito um pouco antes.

O que sobra é o build da própria página. Num documento grande isso é a maior parte do tempo, e nenhuma
alavanca do framework o encurta: o conteúdo decide.

### Uma página que não achou nada (`IHandleStatus`)

*Desde **0.2.0-preview.13***  <!-- eq:since 0.2.0-preview.13 symbol="interface IHandleStatus" -->

Uma rota como `/docs/{slug}` casa com todo slug, incluindo os que não nomeiam documento nenhum. A
página renderiza "não encontrado", e sem isto o servidor ainda responde **200 OK**, então o leitor vê a
coisa certa enquanto toda máquina ouve a errada. Um crawler indexa a página vazia, um verificador de
links chama o site de saudável, e uma sonda de disponibilidade nunca percebe. A falha é invisível
justamente para as coisas cujo trabalho é perceber.

```csharp
public sealed class DocPage : StatelessComponent, IServerPrefetch, IHandleStatus
{
    private Doc? _doc;

    [ServerOnly]
    public async Task PrefetchAsync(IServiceProvider services, CancellationToken cancellationToken)
        => _doc = await services.GetRequiredService<IDocs>().FindAsync(Slug, cancellationToken);

    public int StatusCode => _doc is null ? 404 : 200;
}
```

Lido **depois** do prefetch, porque "isto existe" é algo que uma página normalmente aprende
carregando. Uma página que não o implementa responde 200, então nada escrito antes disto muda. Hosts
nativos não têm status para responder e o ignoram; a árvore é a mesma de qualquer jeito.

### SEO e metadados

*Desde **0.2.0-preview.1***  <!-- eq:since 0.2.0-preview.1 symbol="interface IHandleMetadata" -->

Os componentes implementam `IHandleMetadata` para SEO dinâmico:

```csharp
public class BlogPost : StatelessComponent, IHandleMetadata
{
    public void ConfigureMetadata(SeoBuilder seo)
    {
        seo.Title("Blog Post Title")
           .Description("A summary of the post...")
           .Canonical("https://example.com/blog/post")
           .OpenGraph("type", "article")
           .Twitter("card", "summary_large_image");
    }
}
```

**Métodos do SeoBuilder:**

| Método                      | Descrição               |
| --------------------------- | ----------------------- |
| `Title(string)`             | Título da página        |
| `Description(string)`       | Meta description        |
| `Canonical(string)`         | URL canônica            |
| `Alternate(string, string)` | A URL de um idioma no grupo de tradução (`hreflang`). Escrever o mesmo idioma duas vezes o SUBSTITUI, então uma página sobrepõe a política global só para aquele idioma |
| `AlternateDefault(string)`  | A URL do `x-default`: onde cai o visitante cujo idioma não casou com nada |
| `Image(string, string?)`    | A imagem de compartilhamento. Escreve `og:image` E `twitter:image`, mais as duas variantes `:alt` quando você passa uma. Esquecer a metade do Twitter é por que um cartão aparece em branco em metade dos lugares em que é colado |
| `Keywords(string)`          | Meta keywords           |
| `Robots(bool, bool)`        | Diretivas de index/follow |
| `OpenGraph(string, string)` | Propriedade OG          |
| `Twitter(string, string)`   | Propriedade de card do Twitter |

#### O que só o servidor chama fica no servidor

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class ServerContract" src="src/Shared/ServerContract.cs" -->

`ConfigureMetadata`, `ConfigureAssets` e `PrefetchAsync` não precisam de marca nenhuma: a interface diz que só o servidor os
chama, então o browser não recebe nada do código deles. Um método seu que recebe o builder diz isso com `[ServerOnly]`:

```csharp
public class BlogPost(Post post) : StatelessComponent, IHandleMetadata
{
    public void ConfigureMetadata(SeoBuilder seo) => Share(seo.Title(post.Title));

    [ServerOnly]
    private static void Share(SeoBuilder seo) => seo.Twitter("card", "summary_large_image");
}
```

Uma interface sua diz o mesmo de quem a implementa: marque o método dela com `[ServerOnly]`.

#### Padrões para o app inteiro, e uma página sobrepondo-os

O shell declara o que toda página deve dizer a menos que ela diga o contrário; o `ConfigureMetadata` da
própria página o sobrepõe **por chave**, para que os dois nunca apareçam juntos.

```csharp
builder.Services.AddUI(options => options
    .ConfigureHtmlShell(shell =>
    {
        shell.Title = "Acme";
        shell.ConfigureMetadata(seo => seo
            .Image("https://acme.test/og-default.png", "Acme")
            .Twitter("card", "summary_large_image"));
    }));
```

Uma página então redeclara só o que difere, e o tipo de cartão e a imagem de fallback acima sobrevivem
intocados:

```csharp
public void ConfigureMetadata(SeoBuilder seo) =>
    seo.Title("Playground")
       .Description("Write a component in C#, press Run…")
       .Canonical("https://acme.test/playground")
       .Image("https://acme.test/og-playground.png");
```

Os metadados do shell semeiam a mesma coleção em que a página escreve, então um app com uma descrição
global e uma página com a dela publicam **uma** `<meta name="description">`, a da página.

O `AddHeadTag` continua sendo a saída de emergência para markup genuinamente cru (um `<link rel="icon">`,
um bloco JSON-LD). Qualquer coisa com uma chave de metadado pertence ao `ConfigureMetadata`, ou não
pode ser sobreposta.

#### O título e a descrição de uma rota

Uma rota declara o título e a descrição do documento onde ela é declarada, e uma página que sabe mais
diz isso no `ConfigureMetadata`. A ordem é: as palavras da própria página, depois as da rota, depois as
do app, a mesma num carregamento completo e numa navegação no cliente (*Desde 0.2.0-preview.60*):

```csharp
[Page("/orders", Title = "Orders | Acme", Description = "Every order, newest first")]
[Page("/orders/archive", Title = "Archive | Acme")]
public sealed class OrdersPage : StatelessComponent { … }

app.MapPage<ReportPage>("/report", title: "Report | Acme");
```

Cada rota dá o seu próprio título, então uma página declarada em duas rotas leva o título daquela por
onde foi alcançada.

Uma navegação no cliente substitui os metadados do head como um conjunto: toda tag que os metadados
escrevem é marcada, e o conjunto da próxima página toma o lugar do da anterior, o grupo de traduções
incluído, então uma descrição ou um canonical que a próxima página não tem não fica para trás. Uma
página que o servidor não renderiza continua respondendo o título e a descrição da rota numa navegação,
e o mesmo vale para uma página que responde com um status próprio (um 404 via `IHandleStatus` para um
conteúdo que não existe).

#### hreflang: uma política, todas as páginas

*Desde **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="UseAlternateLinks" src="src/eQuantic.UI.Server" -->

Um site localizado que nunca diz qual URL é qual idioma é um site que o buscador indexa como
páginas duplicadas umas das outras, e ele nunca reclama: as páginas competem entre si e a tradução
que ninguém pediu é a que aparece. A correção é `rel="alternate" hreflang`, e ela é um fato do APP
inteiro, não de cada página, então o app declara a política de URL uma vez:

```csharp
builder.Services.AddUI(options => options
    .UseAlternateLinks(AlternateUrls.PathPrefix(), "en", "pt-BR", "es"));
```

Toda página passa a carregar o grupo inteiro:

```html
<link rel="alternate" hreflang="en" href="https://acme.test/en/pricing">
<link rel="alternate" hreflang="pt-BR" href="https://acme.test/pt-BR/pricing">
<link rel="alternate" hreflang="es" href="https://acme.test/es/pricing">
<link rel="alternate" hreflang="x-default" href="https://acme.test/en/pricing">
```

As três regras que o padrão impõe são garantidas aqui, e não deixadas para o app, porque cada uma
delas falha em silêncio quando é quebrada:

- **O conjunto inclui a PRÓPRIA página.** Um grupo que omite a página atual é descartado por
  inteiro, então uma página sempre anuncia também o idioma dela, e toda tradução carrega o mesmo
  conjunto.
- **Toda URL é absoluta.** Um `hreflang` relativo parece certo no markup e é descartado por todo
  buscador, então uma política que responde `/es/pricing` recebe o esquema e o host do request.
- **O `x-default` diz onde cai quem não casou com nada.** Ele segue a cultura padrão do próprio app
  quando o middleware a compartilhou, e o primeiro idioma nomeado caso contrário.

Duas formas de URL vêm prontas, e qualquer uma pode virar um lambda quando o site escreve do jeito
dele (um subdomínio, ou um slug que é simplesmente outra página):

| Política                            | Forma                        |
| ----------------------------------- | ---------------------------- |
| `AlternateUrls.PathPrefix()`        | `/pt-BR/pricing` — a forma que o Google recomenda; um segmento que já nomeia uma cultura é SUBSTITUÍDO, não empilhado |
| `AlternateUrls.QueryString()`       | `/pricing?culture=pt-BR` — o resto da query sobrevive, só a chave da cultura é trocada |
| `r => …`                            | Qualquer coisa, a partir de `r.Culture` e `r.Request`; uma resposta relativa continua sendo tornada absoluta |

```csharp
options.UseAlternateLinks(r => $"https://{r.Culture.ToLowerInvariant()}.acme.test{r.Request.Path}");
```

**Nomeie os idiomas**, a menos que o app compartilhe as opções de localização pelo DI. A sobrecarga
que quase todo app usa, `app.UseRequestLocalization(o => …)`, monta as opções INLINE e não registra
nada, então perguntar ao contêiner devolve o padrão invariante e o head sai vazio. Um app que chama
`services.Configure<RequestLocalizationOptions>(…)` e depois o `app.UseRequestLocalization()` sem
argumento mantém uma lista só e pode omitir os nomes.

Uma página ainda pode sobrepor um idioma por conta própria: `seo.Alternate("pt-BR", "…/precos")`
substitui a resposta do app para aquele idioma e deixa o resto do grupo intacto, que é o que torna
uma política global segura de ligar num site com alguns poucos slugs traduzidos.

Nada é emitido quando o app não declarou política, ou quando ele tem um idioma só: um grupo de
tradução com um membro afirma que a página não existe em nenhum outro idioma, o que é uma
afirmação, não uma ausência.

O jeito recomendado de registrar recursos de interface é dentro do bloco fluente do `AddUI`:

```csharp
builder.Services.AddUI(options =>
{
    options
        .UseChartJs()
        .UseApexCharts()
        .ScanAssembly(typeof(Program).Assembly);
});
```

Ordem do middleware:

```csharp
app.UseStaticFiles();
app.UseRouting();
app.MapUI();               // Fallback SPA + endpoints dos pacotes (por último)
```
