# Integración con el servidor

> 🌐 Esta página en: [English](ServerIntegration) · [Português](ServerIntegration-pt-BR) · **Español** · [Français](ServerIntegration-fr) · [Deutsch](ServerIntegration-de)

eQuantic.UI se integra con ASP.NET Core por una API fluida para el registro de servicios, la configuración de middleware y la personalización del shell de HTML.

## Inicio rápido

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddUI(options =>
{
    options.ScanAssembly(typeof(Program).Assembly)
           .UseTheme(PhotonTheme.Instance)  // Tema de escritura única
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
app.MapUI();                           // Rutas SPA y endpoints de paquetes

app.Run();
```

## AddUI

`AddUI()` es el punto de entrada principal que registra todos los servicios base:

```csharp
builder.Services.AddUI(options => { ... });
```

**Lo que registra:**

- `UIOptions` (singleton) - La configuración
- `IServerActionRegistry` - Escanea ensamblados buscando métodos `[ServerAction]`
- `IServerActionAuthorizationService` - Autorización para las server actions
- `IAppTheme` - El tema de escritura única seleccionado (`UseTheme(...)`; PhotonTheme por defecto, ver [DesignSystem](DesignSystem-es))
- `IComponentAssetProvider<T>` - Autoescaneado de los ensamblados (ver [Activos](Assets-es))
- `IThemeController` - La mano de claro/oscuro durante el SSR (`UseInitialThemeMode(...)`); la propia del navegador toma el relevo en la hidratación
- `IServerEvents` - Una capacidad que nunca conecta mientras el servidor renderiza; `UseServerEvents(...)` agrega los endpoints que usa la conexión de una página (ver [Eventos de servidor](ServerEvents-es))

### AddUI puede llamarse más de una vez

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="RunServiceRegistrations" src="src/eQuantic.UI.Server" -->

Una biblioteca puede llamar a `AddUI` con una lambda propia (para escanear sus propios assemblies, por ejemplo), y la app también. Cada llamada encuentra el `UIOptions` que registró una llamada anterior y corre su lambda sobre ese único objeto, así que las páginas de la app y de cada biblioteca, los temas, los orígenes y los ajustes son UNA configuración. Una segunda llamada no registra un segundo registry, filtro de cabeceras, política ni decorator, y los servicios registrados una vez leen la configuración cuando se resuelven por primera vez, nunca cuando corrió la llamada que los registró.

El registro propio de la app gana: el que hace antes de `AddUI` se mantiene, y el que hace después reemplaza al del SDK.

```csharp
builder.Services.AddUI(options => options.ScanAssembly(typeof(Program).Assembly));
builder.Services.AddPartnerPages();   // una biblioteca que llama a AddUI(o => o.ScanAssembly(su propio assembly))
```

## UIOptions

API de configuración fluida para el framework de UI.

### Cómo se escribe cada opción

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class UISwitches" src="src/eQuantic.UI.Server" -->

La forma de una opción dice lo que es, así que una que aún no conoces está donde la buscarías:

| Lo que dices | Cómo se escribe |
| --- | --- |
| encendido o apagado | una propiedad: `options.PoweredByHeader = false` |
| una función, y cómo se comporta | `Use…`: `options.UseTheme(…)`, `options.UseUploads(…)` |
| uno más de una lista | `Add…`, o `Allow…` para un permiso: `options.AllowServerActionOrigins(…)` |
| los ajustes de una cosa | `Configure…`: `options.ConfigureHtmlShell(shell => …)` |

Estos son los interruptores:

| Interruptor | Por defecto | Lo que enciende |
| --- | --- | --- |
| `ServerRendering` | `true` | el servidor renderiza cada página antes de enviarla |
| `HotReload` | sin valor | guardar un archivo reconstruye la página en el navegador; sin valor, está encendido en Development y bajo `dotnet watch` |
| `PoweredByHeader` | `true` | el encabezado `x-powered-by` |
| `LinkedShellStylesheet` | `false` | la hoja de estilos es un enlace después de la primera página |

Lo que varía por entorno no necesita código. Cada interruptor se lee de la sección `Eq:UI` de la configuración, así que
un despliegue lo dice en su `appsettings`, o en una variable de entorno (`Eq__UI__PoweredByHeader=false`):

```json
"Eq": {
  "UI": {
    "PoweredByHeader": false,
    "LinkedShellStylesheet": true
  }
}
```

Lo que dice `Program.cs` prevalece sobre la configuración. La cookie del tema (`Eq:ThemeCookie`), Google Tag Manager
([`Eq:Gtm`](Analytics-es#ajustes-por-entorno)) y el optimizador de imágenes
([`Eq:Images`](Image-es#ajustes-por-entorno)) tienen una sección cada uno, y un valor que un ajuste no puede recibir
detiene la app al arrancar, con un error que nombra su clave.

### ScanAssembly

Escanea un ensamblado buscando componentes `[Page]`, métodos `[ServerAction]` e implementaciones de `IComponentAssetProvider<T>`.

```csharp
options.ScanAssembly(typeof(Program).Assembly);
```

Se pueden escanear varios ensamblados:

```csharp
options.ScanAssembly(typeof(Program).Assembly)
       .ScanAssembly(typeof(SharedComponents).Assembly);
```

### El renderizado en el servidor

*Desde **0.2.0-preview.1***  <!-- eq:since 0.2.0-preview.1 symbol="WithSsr" -->

El servidor renderiza cada página antes de enviarla, así que un visitante y un buscador reciben el texto y el marcado de
la propia página, y el navegador sigue desde ahí.

#### Dejar una página para el navegador

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="bool ServerRendering" src="src/eQuantic.UI.Server" -->

Una página, o la app entera, puede quedar para el navegador:

```csharp
[Page("/interactive", ServerRendering = false)]   // esta página
public class InteractivePage : StatefulComponent { }
```

```csharp
options.ServerRendering = false;                  // todas las páginas
```

Hasta que su módulo se monta, una página así muestra el marcador de carga del SDK, centrado por la
hoja de estilos del tema, y responde 200: la página `/500` de la app solo responde por una página
cuyo renderizado en el servidor falló.

### UseInitialThemeMode

*Desde **0.2.0-preview.11***  <!-- eq:since 0.2.0-preview.11 symbol="ThemeCookie.Resolve" -->

El modo claro u oscuro en el que se sirve una página, que es lo que el navegador pinta antes de que
corra cualquier JavaScript. Sin fijarlo, la página sigue el sistema de la persona.

```csharp
options.UseInitialThemeMode(ThemeMode.Dark);
```

Es un VALOR POR DEFECTO, no un valor fijo: un visitante que ha cambiado el tema lleva una cookie
(`eq-theme`), y esa gana. El controlador propio del navegador la escribe desde `document.cookie`, lo
cual no cuesta nada y no necesita ida y vuelta por cada cambio, y el servidor la lee, que es toda la
razón de que sea una cookie y no `localStorage`: el requisito no es «recordar» sino **decírselo al
servidor**. Recordar en `localStorage` funciona perfectamente y el servidor no puede ver una palabra
de ello, así que la página llegaría en el modo por defecto y se corregiría en la hidratación, que es
el destello que esto quita.

Un valor de cookie no reconocido se ignora en vez de confiarse: es texto provisto por el usuario.

### Un modo para cada petición

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="UseInitialThemeMode(Func<" src="src/eQuantic.UI.Server" -->

Una app que guarda el modo en un lugar propio, el perfil de quien inició sesión o un encabezado, lo
responde en cada petición, y null sigue el sistema:

```csharp
options.UseInitialThemeMode(http => http.User.FindFirst("theme")?.Value switch
{
    "dark" => ThemeMode.Dark,
    "light" => ThemeMode.Light,
    _ => null,
});
```

Los colores de la página y sus componentes leen esta única respuesta: un componente que
[muestra el modo](DesignSystem-es#un-componente-muestra-el-modo) la lee como `context.AppMode`.

Un visitante que devuelve el modo a su sistema (`Apply(null)`) se recuerda en la cookie como `system`, y eso gana a
esta respuesta como gana un modo elegido.

**Aplicar un modo en el servidor no hace nada.** Un componente que ofrece un selector toma
`IThemeController` por su constructor y recibe uno también en el servidor, donde `Apply` es inerte: no
hay página en pantalla que cambiar, y el controlador es un **singleton**, así que un modo guardado en él
pasaría al siguiente visitante. El modo de una petición tiene una sola fuente, la cookie del visitante y
después `UseInitialThemeMode`, y un componente lo lee de su contexto. En el navegador el controlador fija
el `color-scheme` de la página, escribe la cookie, y el selector se construye de nuevo esté donde esté.

### La cookie de tema es configurable, incluido apagarla

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="ConfigureThemeCookie(" src="src/eQuantic.UI.Server" -->

```csharp
options.ConfigureThemeCookie(cookie =>
{
    cookie.Name = "acme-theme";   // renombrar
    cookie.Days = 30;             // acortar
});

options.ConfigureThemeCookie(cookie => cookie.Enabled = false);   // no escribir ninguna
```

Los mismos tres, `Enabled`, `Name` y `Days`, se leen de `Eq:ThemeCookie`.

Es UN solo ajuste porque las dos mitades deben coincidir: el controlador del navegador escribe esta
cookie y el servidor la lee. Configúralos por separado y se separan, momento en el que el servidor lee
un nombre que nadie escribe: la persistencia deja de funcionar mientras cada parte de ella sigue
pareciendo correcta. El ajuste cruza al navegador en la configuración propia de la página
precisamente por eso.

Vale la pena renombrarla cuando dos apps de eQuantic comparten un dominio y no deberían heredar el
tema de la otra, o cuando un sitio ya tiene una convención de cookies.

**Apagada, y el consentimiento.** Si una cookie de preferencia necesita consentimiento
bajo el RGPD o la LGPD depende de tu jurisdicción y de tu propia evaluación. El framework no toma esa
decisión por ti, te da el interruptor. Con él apagado no se escribe nada y el cambio sigue
funcionando: el modo se aplica a la página que está delante del visitante, simplemente no la
sobrevive, así que cada visita empieza desde `UseInitialThemeMode` o desde el SO.

Nota la cerca: el interruptor es de la **app**, no del visitante. Una app que quiera empezar a
persistir en el momento en que un visitante acepta un banner necesita su propia mano en la escritura:
el framework todavía no expone un gancho de consentimiento en tiempo de ejecución.

### AddAssetProvider\<T\>

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="AddAssetProvider<" src="src/eQuantic.UI.Server" -->

Registra explícitamente una implementación de `IComponentAssetProvider<T>`. Útil para proveedores de ensamblados externos no cubiertos por `ScanAssembly`.

```csharp
options.AddAssetProvider<ChartJsAssetProvider>();
```

Ver [Activos](Assets-es) para los detalles del sistema de proveedores de activos.

### ConfigureHtmlShell

Configura la plantilla de HTML que envuelve todas las páginas. El aspecto del documento no está aquí:
es del tema (ver [DesignSystem](DesignSystem-es#el-documento-es-del-tema)), y el viewport y los iconos
de la app los escriben la plantilla y el SDK por sí solos.

```csharp
options.ConfigureHtmlShell(shell =>
{
    shell.Title = "My App";
    shell.ConfigureMetadata(seo => seo.Description("Qué es la app, para un buscador y para un enlace compartido"));
});
```

#### Con los servicios de la app

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="Action<IServiceProvider, HtmlShellOptions" src="src/eQuantic.UI.Server" -->

El shell se configura cuando los servicios de la app ya existen. Lo que solo un servicio sabe se lee de ellos, que llegan
primero:

```csharp
options.ConfigureHtmlShell((services, shell) =>
    shell.Title = services.GetRequiredService<IOptions<Brand>>().Value.Name);
```

### UseLayout: un marco alrededor de cada página

*Desde **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="UseLayout" src="src/eQuantic.UI.Server" -->

El marco de una app (una barra lateral, una barra de herramientas) se declara UNA vez, como un layout
dentro del cual se renderiza cada página. Sigue montado mientras el lector pasa de una página a otra:
el layout conserva su instancia y su estado, y solo la página se reemplaza debajo de él, la anterior
saliendo antes de que llegue la nueva. Una barra lateral abierta en una página sigue abierta en la
siguiente.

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

Un layout es un componente con un constructor público que recibe la página, `VisualNode body`, y la
coloca donde va. `UseLayout` rechaza un tipo sin ese constructor en el momento de la llamada, y lo
nombra. `Navigator.Of(context).Location` es la ruta de la página mostrada, tal como la escribe la app
(`/charts`, nunca `/pt-BR/charts`), y así el layout marca su destino activo, comparándola con los
hrefs que escribió. El servidor renderiza cada página dentro del mismo layout, así que la primera
carga llega entera. *¿Cómo lo resuelve Flutter?* El `ShellRoute` de go_router, y en .NET, el
`DefaultLayout` de Blazor.

### El encabezado de procedencia

*Desde **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="class PoweredByHeader" src="src/eQuantic.UI.Server" -->

Toda respuesta que la app envía (páginas, Server Actions, bundles estáticos, incluso el 404) lleva
`x-powered-by: eQuantic.UI`. Se instala solo: `AddUI` registra un filtro de arranque, así que ningún
Program.cs lo menciona. El valor es el nombre y nada más (una versión en un encabezado de respuesta es
un regalo para los escáneres de vulnerabilidades), y nunca sobrescribe un `x-powered-by` que algo más
ya haya puesto.

#### Apagarlo

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="bool PoweredByHeader" src="src/eQuantic.UI.Server" -->

Una app cuya lista de endurecimiento marca cualquier `x-powered-by` lo apaga, aquí o en `Eq:UI`:

```csharp
options.PoweredByHeader = false;
```

### UseContentSecurityPolicy

```csharp
options.UseContentSecurityPolicy(csp => csp
    .AllowConnectionsTo("https://api.example.com")      // la API de su código en otro dominio
    .AllowFramingBy("https://partner.example.com"));    // un sitio que puede enmarcar sus páginas
```

Activa una Content-Security-Policy estricta en cada página. Los scripts se admiten por el nonce de la
petición, que el shell sella en cada script que escribe, y por `'strict-dynamic'`, que admite lo que
esos scripts cargan, así que nunca lista un host de script. Los plugins y una URL base cambiada se
rechazan, y solo su propio origen puede enmarcar una página. Las conexiones van a su propio origen, a
lo que necesitan sus integraciones (`UseGtm` declara él mismo los hosts de Google) y a lo que usted
declara aquí. Ningún método recibe una cadena de política.

Lo que varía por entorno se lee de la configuración:

```json
"Eq": {
  "ContentSecurityPolicy": {
    "ReportOnly": true,
    "ReportUri": "/csp-reports",
    "ConnectSources": [ "wss://*.live.example.com" ]
  }
}
```

`ReportOnly` escribe `Content-Security-Policy-Report-Only`, que informa lo que la política rechazaría y
no rechaza nada: la manera de probarla en una app en producción. Una fuente que no sea
`scheme://host[:port][/path]` (un host puede empezar por `*.`) impide que la app arranque. Bajo
`dotnet watch`, cuyo propio script ningún nonce admite, la política se escribe en report-only, y el
log de arranque registra la política que escribe. Trae `X-Content-Type-Options: nosniff` y
`Referrer-Policy: strict-origin-when-cross-origin` en cada respuesta. Los estilos se admiten por el mismo nonce, en los elementos style y los enlaces de stylesheet del
shell y en los que crea el runtime, y un atributo `style` por `style-src-attr`, porque no puede llevar
un nonce y no puede ejecutar script.

### ConfigureCompression

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="ConfigureCompression(" src="src/eQuantic.UI.Server" -->

Las respuestas salen comprimidas, en Brotli o Gzip según acepte el navegador, sin ninguna línea en `Program.cs`,
salvo una respuesta que puede contener un secreto del visitante:

- lo que todo visitante recibe igual (el runtime, los módulos, los estilos, SVG, wasm) se comprime siempre;
- lo que responde a un visitante (el HTML de una página, el JSON de una action, XML, texto plano) se comprime cuando la
  petición no lleva ninguna credencial, y sale tal cual en los demás casos.

Una petición lleva una credencial cuando tiene una cabecera `Authorization`, un certificado de cliente, un usuario que
inició sesión, o una cookie que el SDK no sabe que no guarda ningún secreto. Eso es lo que un navegador adjunta por su
cuenta, así que es todo lo que la página de otro sitio puede hacer que el navegador de un visitante envíe y no podría
enviar ella misma. Una respuesta comprimida que contiene un secreto junto a un texto que ese sitio eligió entrega el
secreto por su tamaño (BREACH). La respuesta a una petición sin credencial es lo que cualquiera recibiría, así que su
tamaño no entrega nada. Un crawler y un visitante que no inició sesión reciben todas las páginas comprimidas, y un
visitante con sesión las recibe como antes.

Las cookies que se sabe que no guardan ningún secreto son las del propio SDK (el tema, la densidad, el consentimiento,
la hoja de estilos del shell, la cultura que escribe `CultureSwitcher`, y la cookie de consentimiento de ASP.NET Core) y
las de Google, que declara `UseGtm`. Una cookie propia que no guarda ningún secreto, como la variante de una prueba A/B o
el id de otra etiqueta de analítica, se declara en una línea:

```csharp
builder.Services.AddUI(options => options
    .ConfigureCompression(compression => compression.AllowCookies("ab-variant", "_hj*")));
```

Un nombre que termina en `*` cubre toda cookie que empieza con el resto del nombre. Un nombre que podría cubrir una
credencial (la cookie de autenticación, la sesión, el antiforgery, o una familia tan amplia como `*`, como `_*` o `__Host-*`) se rechaza al arrancar. Una cookie que
nadie declaró cuenta como credencial, así que una declaración que falta cuesta bytes, nunca un secreto.

Una app que admite visitantes por su dirección de red, como una intranet sin inicio de sesión, responde según algo que
ninguna petición muestra, así que deja todas las respuestas tal cual:

```csharp
builder.Services.AddUI(options => options.ConfigureCompression(compression => compression.AssetsOnly()));
```

La regla se cumple haga lo que haga la app con la compresión de ASP.NET Core: `AddResponseCompression` antes o después
de `AddUI`, `ResponseCompressionOptions.MimeTypes` ampliado, o un proveedor propio, nunca comprime la respuesta de un visitante con sesión.
Lee la petición, nunca su esquema, así que es la misma detrás de un proxy que termina el TLS.

## HtmlShellOptions

| Miembro | Descripción |
| --- | --- |
| `Title` | El `<title>` de la página |
| `HtmlClass` | Clase en el elemento `<html>` |
| `ConfigureMetadata(seo => …)` | Lo que cada página dice de sí misma mientras no diga otra cosa, la descripción incluida |
| `AddStyles(string)` | CSS propio de la app, después de la hoja de estilos del tema (escape hatch) |
| `AddHeadTag(HtmlTag)` | Un elemento del head, como dato |

### Lo que contiene el `<head>`

*Desde **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="AddStyles(string css)" src="src/eQuantic.UI.Server" -->

El `<head>` de una página contiene, en este orden:

1. **La hoja de estilos del shell**, escrita en el documento (ver más abajo), que contiene:
   - **los invariantes del framework**, estructurales: `#app` es un marco determinado (`height: 100dvh;
     display: grid`, su hijo con `min-height: 100%`), el espejo web de la ventana nativa. Una página de
     APP (raíz con `Height = Fill`) obtiene exactamente un viewport y hace scroll internamente; una
     página de DOCUMENTO (raíz de altura automática) desborda el marco y el body hace scroll como siempre
     lo hizo;
   - **la hoja de estilos del tema**: sus tokens, las clases que nombran los componentes y el documento
     que dibuja (superficie, texto, tipografías, selección, placeholder, barras de desplazamiento). Toda
     página se dibuja con ella, la de Photon cuando la app no eligió ningún tema.
2. **El CSS propio de la app**, de `AddStyles`, en el orden en que se añadió.
3. **Las etiquetas del head de la app.**

Cuando la app activa la política (`UseContentSecurityPolicy`), cada `<script>` y cada `<style>` que
escribe el shell, en el head y debajo de la página, lleva el nonce de la petición: 128 bits aleatorios,
hechos una vez por petición, para que la política admita los elementos del propio SDK y nada más. Por
eso una etiqueta del head es un `HtmlTag` y nunca markup: el shell la renderiza en cada petición y la
sella cuando es un script o un style. Sin política, nada lee un nonce, y no se escribe ninguno.

`AddStyles` es el escape hatch para lo que un tema todavía no sabe decir. Cada llamada añade, y el CSS
va después del SDK, así que una regla de la app gana cualquier empate y nunca borra las del SDK por
accidente. Nada reemplaza el bloque del propio SDK: las reglas del documento son del tema, así que no
queda nada que una app tenga que reemplazar.

### Los datos de un tema son un archivo propio

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class ShellResources" src="src/eQuantic.UI.Server" -->

Los datos de un tema que el runtime todavía no trae no se escriben en cada documento. Son un archivo
nombrado por el hash de su texto, `/_equantic/shell/<hash>.js`, que el navegador descarga una vez,
comprimido, y guarda para cada página que visita, ya que nunca cambia bajo ese nombre. El tema de
Photon, que el runtime trae, no cruza ningún dato, lo haya elegido la app o no. El documento en sí
responde a un visitante, y sale comprimido solo para una petición que no lleva ninguna credencial
([ConfigureCompression](#configurecompression)), así que lo que queda en él es lo de la propia página (su
markup, sus clases atómicas, su estado y sus textos) y la hoja de estilos del shell. Una hoja
enlazada retendría la primera pintura hasta llegar, un viaje de ida y vuelta después del del
documento, así que cada página la lleva y pinta sin esperar nada.

### La hoja de estilos como enlace, después de la primera página

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="UseLinkedShellStylesheet()" src="src/eQuantic.UI.Server" -->

Una app cuyos visitantes abren muchos documentos puede, en cambio, enlazar la hoja en cada página
después de la primera.

La primera página que abre un navegador sigue llevando la hoja. Leída esa página, descarga el archivo
de la hoja, `/_equantic/shell/<hash>.css`, sin esperarlo, y guarda una cookie `eq-shell` que lo
nombra. Cada página siguiente enlaza el archivo, y la caché del navegador lo responde. Lo que eso
compra y lo que cuesta:

- ahorra los bytes de la hoja, unos 15 KB con el tema de Photon, en cada documento después del
  primero;
- escribe una cookie funcional, que nombra el archivo y nada del visitante, y que una app puede tener
  que declarar en su aviso de privacidad. Bajo una política de consentimiento de cookies
  (`UseCookiePolicy`) sin consentimiento dado, no se escribe nada y cada página lleva la hoja;
- el documento varía según esa cookie, así que una CDN que guarda documentos en caché tiene que
  variarlos según ella.

#### Encenderlo

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="bool LinkedShellStylesheet" src="src/eQuantic.UI.Server" -->

Es un interruptor, aquí o en `Eq:UI`:

```csharp
builder.Services.AddUI(options => options.LinkedShellStylesheet = true);
```

## MapPage: una ruta declarada al lado de cualquier otro endpoint

*Desde **0.2.0-preview.13***  <!-- eq:since 0.2.0-preview.13 symbol="public static IEndpointRouteBuilder MapPage<TPage>" -->

```csharp
app.MapPage<HomePage>("/");
app.MapPage<DocPage>("/docs/{slug}", title: "Docs");
```

El atributo `[Page("/route")]` se queda, y para una página cuya ruta es parte de lo que ES (un 404, un
login) sigue siendo la mejor respuesta. `MapPage<T>` es para el resto: rutas que una app quiere leer
en un solo lugar, rutas que difieren entre hosts, una página montada en una ruta que su propio archivo
no tiene por qué conocer. Es además la **única** manera de enrutar una página de un ensamblado que no
es tuyo.

Declárala donde se declara cualquier otro endpoint, antes de `app.Run()`. La ruta se registra en los
tres lugares en los que una ruta tiene que existir (la tabla de endpoints, el índice de páginas del
SSR y la tabla del cliente para la navegación SPA) así que nada más abajo puede distinguir las dos
maneras de declarar una ruta. Una ruta que solo se registra a medias es peor que ninguna: la página
sirve, y luego el primer enlace del lado del cliente hacia ella recarga el documento entero sin razón
visible.

Un tipo que no es un componente lanza al arrancar nombrándose a sí mismo, en vez de en la primera
petición a una ruta que nadie puede servir.

### Dos páginas con un mismo nombre

*Desde **0.2.0-preview.60***  <!-- eq:since 0.2.0-preview.60 symbol="Task<ServerRenderResult> RenderPageAsync(Type pageType" src="src/eQuantic.UI.Server" -->

Una ruta renderiza su página por el TIPO de la página, como sea que la ruta se declarara, así que dos
páginas con un mismo nombre en dos namespaces responden cada una en su propia ruta: el `Dashboard` de
la app y uno que enruta una biblioteca, digamos. El servidor guardaba sus páginas por su nombre
simple, y la página registrada en último lugar respondía en las dos rutas, sin error. Dentro de un
proyecto la compilación sigue rechazando dos tipos de un nombre (EQ1005), ya que cada uno se vuelve un
módulo nombrado por él.

## Una página responde a HEAD como responde a GET

*Desde **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="MapGetAndHead" src="src/eQuantic.UI.Server" -->

Toda ruta de página, un `[Page]` o un `MapPage<T>`, y los módulos bajo `/_equantic/` responden a un
HEAD como responden a un GET: el mismo estado y los mismos encabezados, y sin cuerpo (RFC 9110,
sección 9.3.2), así que un monitor de disponibilidad, un verificador de enlaces o un rastreador que
pregunta con HEAD lee una página tal como es.

## Una página se construye con los servicios de la PETICIÓN

*Desde **0.2.0-preview.13***  <!-- eq:since 0.2.0-preview.13 symbol="CreateComponentInstance(Type componentType, IServiceProvider services)" -->

```csharp
builder.Services.AddScoped<IOrders, Orders>();   // un DbContext, una unidad de trabajo, el tenant actual

public sealed class OrdersPage(IOrders orders) : StatelessComponent { … }
```

Las páginas y las server actions se construyen desde `context.RequestServices`, nunca desde el
contenedor raíz de la aplicación: .NET se niega a entregar un servicio con ámbito desde la raíz por
diseño, porque un servicio con ámbito resuelto allí sobrevive a la petición y queda compartido por
todas las siguientes.

El camino de las server actions es donde más importa, ya que es precisamente donde viven las cosas con
ámbito.

> Invisible hasta que se le pide al contenedor que compruebe: un contenedor construido con las
> opciones por defecto entrega servicios con ámbito desde la raíz con toda tranquilidad, y ASP.NET
> Core solo valida en Development.

Una página cuyo propio constructor lanza lo dice, con la excepción que lo explica.

## Middleware

### El endpoint de las Server Actions

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class ServerActionsEndpoint" src="src/eQuantic.UI.Server" -->

`MapUI` mapea el endpoint de las Server Actions, `POST /api/_equantic/actions`, que responde a las llamadas RPC del navegador. La app no escribe otra llamada para él.

```csharp
app.MapUI();
```

- **Anónimo para el middleware de autorización, decidido por la regla del SDK.** El endpoint lleva `AllowAnonymous`, así que el `UseAuthorization` de ASP.NET Core nunca decide una acción. Lo decide el SDK, para cada una, con la misma regla de antes: el `[Authorize]` de un método cierra el `[AllowAnonymous]` de su componente, y la fallback policy de la app vale para la acción que no nombra ningún requisito.
- **Corre después de todo el pipeline de la app.** `UseAuthentication`, `UseAuthorization`, `UseRequestLocalization` y todo otro middleware que la app escribió corren antes de una acción, estén donde estén, antes o después de `MapUI`: el endpoint corre después de todo el pipeline.
- **Un `GET` a la dirección** lo responde el endpoint de fallback, ya que el endpoint acepta solo `POST`.

Las Server Actions son métodos marcados con `[ServerAction]` que se ejecutan en el servidor y devuelven resultados al cliente:

```csharp
[ServerAction]
public async Task<List<Todo>> LoadTodos()
{
    using var db = new AppDbContext();
    return await db.Todos.ToListAsync();
}
```

#### Validación antes de que la acción se ejecute

Antes de que la acción se ejecute, el endpoint valida cada argumento que deserializó con las DataAnnotations de .NET: los atributos del propio parámetro, cada atributo e `IValidatableObject` de un modelo y, de forma recursiva, cada propiedad que guarda un modelo y cada elemento de una colección. Un modelo es un tipo de los assemblies de los que una acción puede recibir uno (los assemblies escaneados y [los que la app nombra](#un-tipo-de-otro-ensamblado)), y un ciclo en el grafo termina el recorrido.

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

Un error lleva por clave su ruta desde el argumento, como las escribe `Microsoft.Extensions.Validation`: `Name`, `Address.PostalCode`, `Items[0].Name`. Un argumento escalar, o de colección, lleva el nombre del parámetro (`page`, `items[0].Name`), y un resultado de `IValidatableObject` que no nombra ningún miembro lleva la ruta del objeto, vacía en la raíz.

Una negativa es `400` con `application/problem+json`, el `HttpValidationProblemDetails` del propio .NET, y la acción no se ejecuta. Una llamada válida se responde como antes:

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

- **Cultura.** Un mensaje se escribe en la cultura de la petición, que es la de la página: el runtime la nombra en cada llamada. .NET trae sus propios mensajes de DataAnnotations solo en inglés. El `ErrorMessageResourceType` y el `ErrorMessageResourceName` de un atributo, el resx de la app, se resuelven en la cultura de la página.
- **En el navegador** la llamada lanza `ServerValidationException` (namespace `eQuantic.UI.Primitives`): `Message` es el título del problema y `Errors` un `IReadOnlyList<FieldError>`, una entrada por mensaje. Un `catch` de C# alrededor de la llamada la recibe, y cualquier otro fallo lanza como antes. Un formulario muestra la negativa en sus campos por sí solo: véase [Forms](Forms-es).
- **No hay forma de desactivarlo.** Una acción que debe aceptar un modelo inválido, un borrador guardado a medias, recibe un tipo sin los atributos.

```csharp
try { await Save(patient, page); }
catch (ServerValidationException refusal)
{
    foreach (var error in refusal.Errors) Console.WriteLine($"{error.Field}: {error.Message}");
}
```

#### Un tipo de otro ensamblado

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="AllowServerActionTypesFrom(" src="src/eQuantic.UI.Server" -->

Una acción recibe los tipos de los ensamblados que la app escanea. El ensamblado de cualquier otro tipo que una acción
reciba se nombra:

```csharp
options.AllowServerActionTypesFrom(typeof(OrderLine).Assembly);
```

### MapUI

Mapea el enrutamiento SPA: toda ruta `[Page]` obtiene un endpoint, y un camino de reserva sirve el
shell de HTML para todo lo demás.

```csharp
app.MapUI();
```

En el cliente, la navegación es un router SPA completo: navegación sin recarga, parámetros de ruta
tipados, layout persistente por reconciliación al navegar, guardas, prefetch y restauración del
scroll, verificado de extremo a extremo por la suite de Playwright.

El camino de reserva responde a una ruta desconocida con un **HTTP 404 de verdad**, nunca con un 200
que solo lo parezca, así que los rastreadores y los monitores se enteran de la verdad. Lo que se
renderiza con ese estado:

- **La página 404 propia de la app, cuando se declara una.** Enruta una página ordinaria de escritura
  única en `"/404"` y se vuelve la página de no encontrado: con SSR y montada en el cliente para toda
  URL desconocida, con el tema de la app, transpilada al bundle propio de la app como cualquier
  página:

  ```csharp
  [Page("/404", Title = "Not found | My App")]
  public sealed class NotFoundScreen : StatelessComponent
  {
      public override VisualNode Build(ComponentContext context) => /* cualquier página */;
  }
  ```

  Una página enrutada en `"/500"` se registra del mismo modo: en producción, cuando el SSR de la
  página pedida falla, esa página se renderiza con estado 500. Una página dejada para el navegador no ha
  fallado, y nunca se responde con ella.

- **Una incorporada con estilo, si no.** El runtime pinta una página de no encontrado mínima y
  consciente del tema (tokens por `var(--eq-color-*)`, reserva de claro u oscuro del SO cuando la app
  no seleccionó tema). El mismo renderizador compartido respalda la página de error de arranque y la
  pantalla de bienvenida sin páginas, y ninguna de ellas depende de que exista ninguna hoja de
  estilos.

Navegar directo a `/404` da con una página mapeada y responde 200; solo el camino de reserva habla
404.

### RegisterServices / RegisterEndpoints

La costura por la que un PAQUETE extiende la app, que es cómo están hechos `UseChartJs()` y
compañía, en vez de algo que una app llame normalmente:

```csharp
options.RegisterServices(services => services.AddSingleton<IMyThing, MyThing>());
options.RegisterEndpoints(endpoints => endpoints.MapGet("/_mine/thing.js", …));
```

El primero corre dentro de `AddUI()`, el segundo dentro de `MapUI()`, así que un paquete entrega un
método de extensión y una app gana tanto sus servicios como sus rutas de una sola línea.

### Los estilos y los iconos no necesitan registro

No hay `UseTailwind()` ni `UseLucideIcons()`, y la razón vale conocerla en vez de adivinarla:

- **Los estilos** son un solo motor: C# tipado bajado a clases atómicas deduplicadas, descrito
  en [Estilos](Styling-es). No se registra nada y no se trae ninguna hoja de estilos de utilidades.
  Cualquier CSS externo que traigas es asunto de tu propia compilación.
- **Los iconos** son catálogos, no proveedores: nombras el glifo (`Icon(LucideIcons.Search)`) y el
  compilador incorpora ese. No hay registro al que agregar ni nombre que resolver en tiempo de
  ejecución. Ver [Iconos](Icons-es).

### UseServerEvents

*Desde **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="UseServerEvents" src="src/eQuantic.UI.Server" -->

Deja que un componente oiga lo que el servidor publica en un topic tipado, por una conexión por
página, y dice quién puede oír cada topic. `MapUI()` mapea los endpoints. Ver
[Eventos de servidor](ServerEvents-es).

```csharp
builder.Services.AddUI(options =>
{
    options.UseServerEvents(events => events
        .Topic("prices", rule => rule.AllowAnonymous())
        .Topic("room:{roomId}", rule => rule.RequireAuthorization("RoomMember")));
});
```

### UseChartJs / UseApexCharts

Activa los servicios y los endpoints de scripts de CDN para las bibliotecas de gráficos.

```csharp
builder.Services.AddUI(options =>
{
    options.UseChartJs()
           .UseApexCharts();
});
```

## Recarga en caliente (web)

Activa en Development, y bajo `dotnet watch` en cualquier entorno que no sea Production;
`options.HotReload` puesto en `true` o `false` decide en su lugar. Ejecutar bajo `dotnet watch` sin
perfil de lanzamiento es ejecutar en Production, y Production solo transmite las recompilaciones cuando
la app dice `HotReload = true`: ejecútala así con `ASPNETCORE_ENVIRONMENT=Development`, o dilo.
El servidor vigila los `*.cs` de la app, entrega cada guardado a un eqc que mantiene en marcha,
y le dice a todo navegador conectado que refresque por SSE (`/_equantic/hmr`). Una página escucha
exactamente cuando su servidor transmite: el servidor lo dice en la configuración de la página. El
tiempo de guardar al frame que dibuja la edición se mide en cada pull request
(`scripts/measure-edit-to-view.cs`).

El stream es la única fuente de recargas de la página, y cada guardado recarga la página una vez.
`dotnet watch` inyecta un script de refresco propio en cada página que sirve, que recargaría la página
en cuanto el servidor recibiera la edición, con los módulos de antes de ella: mientras el stream corre, la
página le dice a ese script que ya está tomada, y el script no se conecta.

Comportamientos que hacen fiable el circuito:

- Una recarga disparada por la recarga en caliente **HIDRATA** el marcado del servidor cuando el
  servidor tiene la edición, lo que `dotnet watch` vuelve el caso común: aplica cada guardado al
  servidor en marcha, y la reconstrucción se anuncia cuando esa edición llegó, hasta cinco segundos
  después del guardado. Cuando ninguna edición llega al servidor (fuera de `dotnet watch`, o un
  guardado que no cambia nada que .NET compile), la página **MONTA** en su lugar, renderizando del lado
  del cliente con el código nuevo, ya que adoptar el marcado de antes de la edición mostraría los
  píxeles viejos.
- La página conserva su estado: los campos que su C# declara cruzan la recarga y alcanzan la página
  nueva, después de que hidrata, como un cambio que su siguiente render dibuja, o antes de que
  construya cuando monta, cada uno exactamente como el tipo que era a toda profundidad (un
  `long` en una lista, las claves y los valores de un diccionario, un `Point`, los almacenes propios
  de un record), reconstruido como se reconstruye el estado del servidor, y solo en un campo que la
  página nueva sigue tipando igual. La carga del servidor para la página nunca escribe sobre un campo
  que la recarga decidió. Un campo que la edición quitó se deja atrás, y uno que agregó conserva su
  inicializador. Lo mismo un campo que la recarga no puede devolver exacto: uno que guarda un NaN o un
  cero negativo, un controlador o un servicio, un diccionario ordenado, una lista de records propios
  de la app, o un tipo que la edición cambió. Una página que hace prefetch declara los tipos de sus
  campos al navegador; en cualquier otra página un `long`, una fecha, un diccionario o un record cruza
  a un campo cuyo inicializador está vacío o es nulo solo donde la página lo declara, ya que nada más
  dice que el código editado todavía lo espera.
- El stream nombra la ejecución del servidor en cada conexión, y una página que se reconecta a otra
  ejecución recarga: un reinicio, el que `dotnet watch` hace tras una edición que la recarga en caliente
  no puede aplicar, llega a cada pestaña abierta.
- Una reconstrucción que no compila envía sus errores, que el overlay de desarrollo muestra sobre la
  página. La página sigue ejecutando el código que tiene, y el siguiente guardado que compila la
  recarga.
- Un cambio en un archivo del propio `wwwroot` de la app también recarga la página, que lo hidrata,
  como lo haría el script de `dotnet watch`. La salida de eqc la anuncia la reconstrucción que la escribió.
- El canal SSE envía un comentario `: ping` cada 20 s para que los proxies que cortan por inactividad
  y Kestrel mantengan viva la petición aparcada; la propia reconexión del `EventSource` del navegador
  se encarga de las caídas pasajeras.
- Ningún MSBuild corre por guardado. El servidor le pregunta una vez al MSBuild del proyecto, mientras
  la app arranca, cómo iniciar eqc, con el archivo de respuestas que escribe la compilación, y mantiene
  ese eqc en marcha: cada guardado es una compilación que responde en una línea, desde la compilación
  del proyecto que mantiene entre guardados, con los archivos que el guardado cambió reemplazados en
  ella. Un archivo añadido o quitado, o una referencia que cambió, carga la compilación de nuevo. Un guardado que solo cambia código dentro de los cuerpos compila de
  nuevo solo los archivos que cambió y los archivos cuya compilación los leyó, y toma cada otro archivo
  tal como lo compiló: editar una pantalla compila esa pantalla. Un guardado que cambia una declaración
  (una firma, una constante, un atributo) compila todos los archivos. El servidor es dueño del proceso: eqc
  termina con el servidor, una compilación que pasa su límite lo detiene, y el guardado siguiente lo
  inicia de nuevo, como hace después de que eqc muere. Un guardado que no compila muestra sus errores
  en el overlay, y el siguiente compila de nuevo sin reiniciar nada. El archivo del proyecto no está
  entre lo que cambia un guardado: `dotnet watch` reinicia la app cuando cambia.
- La recompilación registra su duración.
- eqc escribe su salida en el sitio, un módulo, un mapa o un catálogo solo cuando su texto cambió, y
  quita él mismo lo que dejó de producir, solo después de escribir el resto y por lo que la compilación
  produjo, nunca por la hora de un archivo, y `wwwroot/_equantic` se declara como salida de compilación (`DefaultItemExcludes`), lo cual
  `dotnet watch` ignora: una recompilación ni deja a la página sin sus módulos ni agrega un archivo en
  el que `dotnet watch` se detendría.
- Detener la app detiene una recompilación todavía en curso y termina todo flujo, así que un reinicio
  (el que `dotnet watch` hace después de una edición que la recarga en caliente no puede aplicar) ni
  deja a eqc escribiendo al lado de la siguiente compilación ni espera a una pestaña abierta.

Alcance: esta cadena refresca el CLIENTE, mientras que el C# propio del servidor (server actions,
cuerpos de SSR) ejecuta el ensamblado cargado. Para las ediciones del lado del servidor, ejecuta bajo
`dotnet watch run`: la recarga en caliente de .NET parchea el servidor en ejecución en proceso, y esta
cadena sigue manejando la mitad del cliente.

## La superposición de errores: una pila de C#, porque el desarrollador escribió C#

Un error no atrapado en desarrollo levanta el modal al estilo de Next.js (mensaje, marco de código,
pila de llamadas), excepto que la pila que muestra es **C#**: `Screens/PaymentsPage.cs:441`, con las
líneas que fallan del archivo de C# renderizadas y resaltadas. Una pila de JS minificado es ruido de
una máquina que el desarrollador nunca pidió conocer.

Cómo funciona: el propio `.js.map` del bundle, que una compilación en Debug escribe, aterriza en el
C#: archivo, línea, y el texto de la fuente mismo, incrustado en el mapa. Bun mapea el JavaScript solo
hasta el intermedio de TS, así que eqc compone ese mapa con su propio `.ts.map` (de TypeScript a C#)
mientras compila, en C#, sin nada instalado. Un mapa que eqc no pudo componer se queda como bun lo
escribió, llevando al intermedio, y eqc lo reporta en el registro de la compilación; para ese caso el
navegador da un segundo salto por el `.ts.map` que está al lado del intermedio, servido en desarrollo
en `/_equantic/src-map/{name}` y devolviendo 404 en producción. Un marco que no mapea a ninguna parte
se queda etiquetado `(js)`, y uno que alcanza solo el intermedio conserva su respuesta de TypeScript,
porque una afirmación verdadera sobre dónde se detuvo el mapeo le gana a una línea de C# adivinada.

La precisión es a nivel de SENTENCIA: el marco aterriza en la sentencia de C# que lanzó o que llamó,
el bloque de una lambda incluido (ver [Depuración](Debug-es) para lo que todavía mapea a la sentencia
que lo rodea).

## Renderizado del lado del servidor (SSR)

*Desde **0.2.0-preview.1***  <!-- eq:since 0.2.0-preview.1 symbol="interface IServerPrefetch" -->

Cuando el SSR está activo, el framework:

1. Encuentra el componente `[Page]` que coincide con la ruta
2. Crea la instancia del componente (con soporte de DI)
3. Reúne las dependencias de activos (ver [Activos](Assets-es))
4. Reúne los metadatos de SEO (ver abajo)
5. Renderiza el árbol de componentes a HTML
6. Serializa el estado para la hidratación del lado del cliente
7. Sirve la página de HTML completa

### Datos del servidor en el primer renderizado (`IServerPrefetch`)

Una página declara los datos que necesita, la cadena de SSR **los espera antes de construir el
árbol**, y los valores viajan al navegador para que la hidratación vea exactamente lo que el servidor
renderizó. El marcado lleva números reales para los rastreadores, y el cliente nunca destella un
estado vacío hacia uno lleno.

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

Tres cosas deciden si esto funciona:

- **`[ServerOnly]`** mantiene la implementación fuera del bundle del cliente, sea cual sea el tipo que
  declara el método, así que puede usar toda la superficie del servidor: `HttpClient`, EF, los servicios
  propios de la petición.
  El código de cliente que llega a tal método a través del miembro de interfaz que implementa, o del
  método que sobrescribe, se rechaza (`EQ2010`): el navegador llamaría a un miembro que el gemelo no
  tiene. `PrefetchAsync` cumple `IServerPrefetch`, que solo el servidor llama, así que compila.
  En una **clase** dice lo mismo del tipo entero, un servicio de compilación de Roslyn, un calentado
  hospedado, un repositorio que vive en el proyecto web: no se emite módulo para él, así que sus
  llamadas de solo servidor nunca se leen como código de cliente (0.2.0-preview.46). Un componente cruza
  como sea que esté marcado, y una clase que el código del cliente nombra no debe llevarlo: el build
  rechaza ese código (`EQ2010`), para la clase de la propia app como para la de un proyecto referenciado.
  Una clase, un record o una clase estática que ningún componente nombra no necesita marca alguna: el
  build escribe un módulo solo para lo que un componente alcanza por lo que importa, así que un
  middleware, un endpoint o un lector de configuración es código de servidor por inferencia, y también un
  `[GeneratedRegex]` que el generador de regex implementa a su lado. Un componente cruza como
  sea que esté marcado, y lo que de él corre solo en el servidor es un miembro `[ServerOnly]` o una Server Action.
- **Guarda un resultado donde la página lo lea.** Un campo, una propiedad automática y un parámetro de
  constructor primario que el prefetch reescribe cruzan todos, cada uno bajo el nombre por el que lo
  lee el código del navegador (abajo).
- Corre **una vez por petición, antes del primer build**, que es lo que lo hace distinto de cargar en
  un manejador y llamar a `SetState`.
- **Una sección stateful se dibuja con lo que su página cargó.** La página se construye antes de que
  corra su prefetch y otra vez después, y una posición conserva un `StatefulComponent` de un build al
  siguiente. Mientras el servidor carga los datos de una página, conserva solo el componente que carga
  datos él mismo: cualquier otro componente stateful que la página construye, `new HeroSection(_stats)`
  escrito como `StatefulComponent`, se construye de nuevo con lo que la página tiene una vez cargado,
  como lo construye el navegador.

Los hosts nativos renderizan localmente y no hacen prefetch de nada: un shell de Photon carga los
mismos datos antes de construir el árbol, como una llamada explícita.

#### Una lista que la página cambia

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="takeServerData" src="src/eQuantic.UI.Runtime" -->

Lo que el servidor cargó se queda con el componente para el que se cargó. Cuando la página añade, quita
o reordena componentes que cargan sus propios datos, da una `Key` a cada uno:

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

- **Una key lleva los datos con su componente.** Invierte la lista y cada fila conserva su propia
  cuenta. Quita la primera fila y su cuenta se va con ella.
- **Sin key, un componente stateless se reconoce por sus argumentos.** Las filas de arriba seguirían
  mostrando sus propias cuentas, pero una fila que el servidor nunca vio mostraría la cuenta que guardaba
  su sitio. Un componente stateful se queda en su sitio con lo que cargó, como un `State` de Flutter.
- **Da una key a lo que el layout dibuja para la página de la dirección.** Una navegación cambia primero
  la dirección y trae después los datos de la página siguiente. Con `key: item`, la barra del elemento
  siguiente muestra sus valores por defecto hasta que llegan sus propios datos. Sin key, una barra
  stateless muestra hasta entonces los datos del elemento anterior junto al siguiente.
- **Un argumento es siempre del padre.** Cuando la página entrega un valor nuevo a un componente, este
  lo muestra y conserva el resto de lo que cargó.
- **Un componente con una key que el servidor nunca vio muestra sus valores por defecto**, porque el navegador no
  puede ejecutar su prefetch. Carga sus datos con una Server Action y entrégalos como argumento.
- **Un componente que sale y vuelve** con la misma key y los mismos argumentos muestra lo que el
  servidor cargó para él.

#### De quién es la lista

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="ownCopy" src="src/eQuantic.UI.Runtime" -->

Una lista, un diccionario o un record que guarda un componente tiene un solo dueño en el navegador, como en .NET:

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

- **Lo que la página entrega a un componente es el propio objeto de la página.** El `packed` de arriba es la
  lista que creó la página, así que lo que el componente añade está también en la lista de la página, y
  `onPacked` deja que la página se construya de nuevo.
- **Lo que el servidor cargó es del propio componente.** Cada instancia que lo recibe obtiene una copia nueva,
  así que un elemento tachado en una sigue en la siguiente que muestre los mismos datos.
- **Un prefetch que escribe en un argumento da al componente un objeto propio.** El componente muestra lo que el
  prefetch hizo de él, y el de la página queda como la página lo creó, porque el navegador nunca ejecuta un
  prefetch. Carga en un campo del componente, y el argumento sigue compartido.

#### Qué cruza, y bajo qué nombre

*Desde **0.2.0-preview.60***  <!-- eq:since 0.2.0-preview.60 symbol="HydratedMemberAttribute" src="src/eQuantic.UI.Primitives" -->

La compilación anota lo que un componente que hace prefetch lleva al navegador. Un generador de código
fuente, que el SDK agrega a toda app, lee cada componente como el C# lo declara y escribe un
**manifiesto de hidratación** en el ensamblado propio de la app: una entrada por valor, nombrando el
miembro como el C# lo declara. El servidor escribe la carga solo desde esas entradas, y eqc escribe la
adopción del gemelo desde esas mismas, así que cada valor cruza bajo el nombre con el que el gemelo lo
declara, y las dos mitades no pueden discrepar.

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

`Downloads` cruza como `downloads`, y `symbol` como `symbol`, a un `Quote` que el navegador construye
con `"acme"` exactamente como lo hizo el servidor: lo que dibuja después de la hidratación es `ACME`,
el valor que dejó el prefetch. Un delegado no cruza, y tampoco una dependencia que el navegador
resuelve por sí mismo (ver abajo). Una propiedad con un cuerpo propio no guarda nada, así que el
navegador la computa otra vez desde los valores que sí cruzaron.

#### Un miembro tiene el nombre que tiene su gemelo

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class MemberNames" src="src/eQuantic.UI.Server" -->

Cada miembro de un valor que llega al navegador, en el estado de una página, en lo que responde una Server Action o en un
tema, cruza bajo el nombre por el que lo lee el código del navegador: el nombre en C# con la primera letra en minúscula, venga
lo que venga después.

```csharp
using System.Text.Json.Serialization;

public sealed record Product(long ID, string SKU, [property: JsonPropertyName("unit_price")] decimal Price);
```

Un `Product` cruza como `{"iD":"1","sKU":"tea","price":"2.5"}`, y su `ID`, su `SKU` y su `Price` responden en el navegador
lo que responden en el servidor. `[JsonPropertyName]` da nombre a un miembro en el JSON de una API tuya, que sigue diciendo
`unit_price`. Un diccionario marcado con `[JsonExtensionData]` cruza entero, como un miembro propio, y vuelve un diccionario.

#### Lo que un valor calcula se queda atrás

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="TwinWire" src="src/eQuantic.UI.Server" -->

Un record o un struct de la propia app cruza con los miembros que recibió, y sin los que calcula. El navegador reconstruye
el valor en el mismo tipo, cuya propiedad los calcula otra vez:

```csharp
public record OrderLine(string Name, int Quantity, decimal Price)
{
    public decimal Total => Quantity * Price;
}
```

Una página que guarda una `List<OrderLine>` escribe el nombre, la cantidad y el precio de cada línea en su HTML, y ningún
total: `line.Total` responde en el navegador lo que responde en el servidor. Lo que responde una Server Action y lo que
publica un topic se escriben de la misma manera.

- **Lo que el valor recibió siempre cruza:** un parámetro posicional, una propiedad con `set` o `init`, una que el tipo
  fija al construirse (`public int Made { get; } = 7;`) y una cuyos accesores comparten un `field`.
- **En cualquier otro lugar, todo miembro cruza:** un valor guardado como `object`, uno dentro de
  una clase, uno de un tipo que trae un paquete y uno que un componente genérico declara con su propio parámetro de tipo (la
  `List<T>` de un `Feed<T>`).
- **Un programa tuyo que llama a una Server Action, o lee el flujo de un topic, no recibe los miembros calculados.** Dale un
  endpoint propio con `app.MapGet`, que escribe toda propiedad pública como lo hace ASP.NET Core.

Un record que deriva de otro llega entero: un `long`, un `decimal`, una fecha o un record que declara su base se lee de
vuelta como ese tipo, igual que los miembros del propio record derivado.

#### Una base en una biblioteca de clases

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class BundleHydration" src="src/eQuantic.UI.Server" -->

Un componente lleva lo que cargó una base suya esté donde esté declarada, en la app o en una biblioteca de clases que la
app referencia, y la compilación escribe la segunda junto al bundle, porque la biblioteca es otro ensamblado
([Lo que carga una base suya](BuildFlow-es#lo-que-carga-una-base-suya)).

#### Todo campo es público

*Desde **0.2.0-preview.43***  <!-- eq:since 0.2.0-preview.43 symbol="IsDependency" src="src/eQuantic.UI.Server" -->

La carga se escribe en el HTML servido. Un valor que un prefetch guarda es legible por cualquiera que
vea el código fuente de la página: deja de ser «datos del servidor» en el momento en que aterriza en
un campo.

Carga lo que la página **muestra**, y nada más. El token de acceso usado para traer, la cadena de
conexión detrás de la consulta, el id interno que solo necesitabas mientras cargabas: ninguno de esos
pertenece a un campo.

Un secreto no pertenece a ninguno de los dos lugares. Un `[ServerAction]` corre en el servidor y puede
**usar** uno, leer un token, abrir una conexión, llamar a una API con él, pero su valor de retorno se
serializa al navegador exactamente como un campo, así que devuelve la **respuesta** y nunca el secreto
que la produjo. La regla es la misma en los dos lados: lo que cruza es lo que la página puede mostrar.

Lo que **no** viaja es una **dependencia**: un campo cuyo tipo es una interfaz de fuera de `System`,
que el cliente resuelve por sí mismo, la misma regla que el compilador aplica cuando decide que un
parámetro de constructor es una capacidad y no un valor. La exclusión de `System` es deliberada y no un
detalle: `IReadOnlyList<T>` es cómo un componente *recibe* sus elementos, así que saltarse toda interfaz
borraría estado en vez de proteger nada.

Todo lo demás que **se puede escribir** viaja, incluida una `string` que nadie quiso publicar, salvo un
servicio que el contenedor entrega a una página, que cruza como lo que la página lee de él (abajo). Un
delegado y un valor que no logra serializarse se dejan fuera, pero lee eso como lo que es, una regla de
robustez para que un campo malo no pueda vaciar la carga entera. **No** es una protección: nunca
confíes en que un valor no sea serializable para mantenerlo fuera de la página.

#### Un servicio cruza como lo que la página lee de él

*Desde **0.2.0-preview.60***  <!-- eq:since 0.2.0-preview.60 symbol="ServerValueEscapes" src="src/eQuantic.UI.Generators" -->

Una página se construye con los servicios de la petición, y el navegador la construye sin ninguno: el
router construye una página sin argumentos. Así que un servicio que el contenedor entrega a una página
como **clase** nunca cruza entero. Cruza como lo que lee de él el código del lado del navegador de la
página: si es nulo, y los miembros que lee, hasta un escalar (un número, una cadena, una fecha, un
enum, un GUID) o hasta una lista, un diccionario, un conjunto, un conjunto ordenado, una cola, una
pila o una lista enlazada de escalares, que cruzan enteros y llegan como las colecciones propias del
navegador. Un struct y un par se leen miembro por miembro también, ya que lo que el serializador del
servidor escribe de uno no es lo que lee el código del navegador. Uno ordenado llega en el orden de su
tipo de elemento, como lo ordena el comparador por defecto de .NET: una cadena en la cultura actual, un
decimal o una fecha por su valor. Y un conjunto o un diccionario que la copia del navegador respondería
distinto no cruza: uno que lleva un comparador propio (un conjunto que ignora mayúsculas, leído por un
`ReadOnlyDictionary` o desde un `ImmutableHashSet` también), uno ordenado por cualquier comparador que
no sea el por defecto de su tipo de elemento, y un conjunto de una clase propia tuya, cuya igualdad
nada puede leer. El servidor deja esa lectura fuera, conserva el resto del valor, y lo registra.

```csharp
[Page("/login")]
public sealed class LoginPage(SiteIdentity? identity) : StatelessComponent
{
    public override VisualNode Build(ComponentContext context) =>
        Link(identity is null ? "/signin" : "/account",
            Text(identity is null ? "Sign in" : $"Signed in as {identity.DisplayName}"));
}
```

`identity` cruza como `{ "displayName": "Ada" }`, o como `null`: el navegador dibuja la rama que
dibujó el servidor, y el `Authority` de la identidad, que la página nunca lee, no está en ninguna
parte del HTML. La compilación sigue el valor por una prueba de nulidad, una lectura de miembro, un
patrón, una variable local, un campo en el que la página lo guarda, un miembro que lo devuelve, y un
componente o un método de la app que lo recibe, cuyas lecturas se suman a las de la página. Lee solo
los miembros que el navegador ejecuta, así que un valor que solo `PrefetchAsync` u otro miembro
`[ServerOnly]` lee no cruza en absoluto.

Cualquier otro uso rompe la compilación con [EQ2114](Diagnostics-es), nombrando la página, el valor y
la expresión: un método llamado sobre él, el valor pasado donde la compilación no tiene fuente,
convertido a texto, comparado, enumerado, guardado en una colección, leído por un miembro que un tipo
de .NET declara sobre un valor que no cruza entero (el `Count` de una lista o de un conjunto de
objetos, el `Value` de un par, que el navegador responde desde su propia forma del tipo), leído por un
tipo cuyo miembro de ese nombre el propio tipo del valor oculta (`new`), o leído mientras la página se
construye, antes de que el navegador lo tenga. Decide en el servidor, en `PrefetchAsync` o en un
miembro `[ServerOnly]`, y guarda el resultado en un campo; o llama a un `[ServerAction]` cuando el
estado del navegador es una entrada.

El contenedor tiene la última palabra también. Un valor escrito entero que él entrega como servicio,
registrado como su propio tipo o como una interfaz o un tipo base del que el tipo del valor deriva, se
deja fuera de la página, y el registro nombra el miembro que lo guardaba y el servicio con el que está
registrado: un campo tipado `object` es el único lugar donde la compilación no puede ver qué es un
valor.

#### Un objeto que cada lado crea se queda en él

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="HostHandRule" src="src/Shared" -->

Parte de lo que una página guarda en un campo no es un dato. El navegador de rutas mueve la página en la que está, el
controlador de un editor o de un formulario guarda lo que se escribe en este lado, y un nodo es lo que la página
construye. El del servidor no le dice nada al navegador, que tiene el suyo, así que un campo así no cruza, y el
navegador empieza con el que crea su propio código:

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
            new FormInput(_form, "name", "Nombre"),
            Button("Inicio", onPressed: () => _navigator.Go("/")),
        ]);
    }
}
```

`_name` cruza. `_form` y `_navigator` no, y el botón navega. El servidor también ejecuta `Build` antes del prefetch,
cuando `_name` aún es nulo, así que el formulario recibe su campo en cuanto hay un nombre.

La regla lee lo que el tipo es y no pide ningún atributo: una clase del SDK que no se puede rehacer a partir de lo que
responde en público se queda, y también una clase tuya que derive de una, una lista, un array o una tupla de ellas, y un
record o una clase tuya que siempre recibe una, como `record Entry(string Title, VisualNode Icon)`. Declarado
`VisualNode?`, el icono puede faltar, y el record cruza. También cruza uno que lo calcula, como una propiedad `Badge` que
responde `new Text(Name)`: el navegador la calcula de nuevo. Cualquier otro record, struct o clase tuya es un dato, y cruza.

Lo que el servidor escribiría en un objeto así nunca llega al navegador, por lo que un `PrefetchAsync` o un miembro
`[ServerOnly]` que rellena uno hace fallar el build con [`EQ2117`](Diagnostics-es). Guarda lo que se cargó en un campo
propio, como `_name` arriba, y entrégaselo al objeto en `Build`. Preguntarle algo a uno se acepta, como en
`_navigator?.Location`, salvo por un método del SDK que recibe algo: `Insert(text)` responde si insertó, así que uno que
recibe un argumento se lee como que rellena. El build sigue el objeto por los nombres que el código le da, una variable
local, un patrón, un bucle o el parámetro de una lambda, dentro de una lista o de un objeto que guarda
(`_editor.KeyBindings`), y dentro de los métodos privados que solo llama el código del servidor. No sigue lo que un método
de la página devuelve, lo que pones en una lista o en un objeto tuyo y lees de vuelta, una variable local que recibe también
otro objeto, un método que recibe la propia página, ni un método que el código del navegador también llama, que rellena allí
el del propio navegador.

#### Una clase tuya vuelve como era

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class ClassTwin" src="src/eQuantic.UI.Compiler" -->

Una clase tuya en un campo es un dato, y lo que el navegador tiene ahí es un objeto de esa clase. El que creó el código
de la propia página se queda, y recibe lo que la clase muestra. Donde el campo empieza vacío, uno se hace con el
constructor de la clase, como lo hace System.Text.Json. De las dos formas tiene sus métodos, y una lista detrás de una
propiedad de solo lectura vuelve a la lista, así que lo que la página añade se suma a lo que el servidor cargó:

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
        Text($"{_basket?.Lines.Count ?? 0} artículos"),
        Button("Añadir leche", onPressed: () => SetState(() => _basket?.Add("leche"))),
    ]);
}
```

Lo que una clase guarda para sí no se envía: un contador que ninguna propiedad pública responde, un oyente, un parámetro
que solo leen sus métodos. El objeto del navegador tiene lo que le dio su propio constructor. Donde `PrefetchAsync`
cambió uno de ellos y el código del navegador lo lee, el build falla con [`EQ2021`](Diagnostics-es) en esa línea, y
nombra el campo y el método que lo lee. Muéstralo con una propiedad pública, o guarda en un campo lo que se cargó y haz
el objeto a partir de él en `Build`. Una entidad con un número de versión privado para su repositorio, en una página que
dibuja lo que la entidad muestra, compila. Una Server Action que responde con un objeto tuyo sigue la misma regla. Donde
`PrefetchAsync` entrega la propia página a un código que el build no puede leer, el `loader.Fill(this)` de un paquete,
`EQ2021` es un aviso en el miembro que puede haber cambiado.

Un objeto que el prefetch crea en el mismo lugar donde lo asigna, `_counter = new Counter { Title = "a" }`, está como lo
deja su constructor en los dos lados, así que un contador que solo aumenta con un clic compila. Un setter que marca el
objeto además de guardar el valor, con `_dirty = true`, es `EQ2021` donde el navegador lee la marca, porque el navegador
le da el valor al objeto por ese setter. Un miembro que `[JsonIgnore(Condition = …)]` omite por ser nulo o el valor
predeterminado cruza igualmente, o el objeto del navegador se quedaría con lo que le dio su constructor.

Nada de lo que se envía dice de qué clase es un objeto. Un miembro declarado como una interfaz tuya empieza en el
navegador como lo deja el código de la propia página, y uno que el prefetch rellena y el navegador lee también es
`EQ2021`, igual que uno declarado como una clase de la que derivan otras, donde lo que hace el navegador depende de cuál
es. Declara la clase.

#### Un servicio que un componente recibe por una interfaz

Un componente que recibe un servicio propio de la app por su constructor, como interfaz, lo recibe en
cada destino a partir de un registro en `Program.cs`:

```csharp
// Program.cs
builder.Services.AddSingleton<IWalletLedger, WalletLedger>();

// The component
public sealed class WalletApp(IWalletLedger ledger) : StatefulComponent { … }
```

El servidor y Photon lo resuelven desde el contenedor. El build escribe el mismo registro en el
navegador: dondequiera que el código del navegador resuelva `IWalletLedger`, construye `WalletLedger`
como lo hace el contenedor, por su constructor público más amplio, con cada servicio que recibe resuelto
de la misma forma, y mantiene una instancia para un singleton (un servicio scoped vive lo mismo, ya que
una sesión del navegador es un ámbito). Así `WalletLedger` cruza al navegador como cualquier tipo que
alcanza una página, y una clase que el navegador no puede ejecutar falla el build en la frontera del
cliente, nunca en la hidratación. Un registro solo cruza donde el navegador resuelve su servicio, así que
un servicio que solo usa el servidor nunca se compila para el navegador.

El build rechaza con `EQ2116` un componente que no puede funcionar sin un servicio que el navegador no
puede construir: uno que `Program.cs` no registra, registra solo como factory o instancia, o registra más
de una vez. Declare el parámetro como `IWalletLedger?` cuando el componente puede funcionar sin él.

### …y en una NAVEGACIÓN del cliente

*Desde **0.2.0-preview.21***  <!-- eq:since 0.2.0-preview.21 symbol="NavigationHeader" src="src/eQuantic.UI.Server" -->

Un enlace dentro de una app arrancada no carga un documento nuevo, pero la página que abre necesita
los datos que carga su prefetch, o renderiza el estado vacío que está escrita para mostrar mientras los
datos cargan, sin nada cargándolos. Su head también necesita su propio título y su propio canónico: un
head que conservara los del documento anterior sería, para un rastreador, una página afirmando que dos
URL son el mismo documento.

Por eso el router le pide a la **ruta de destino misma** los datos de la página, llevando un encabezado:

```
GET /docs/Photon        X-EQ-Navigate: 1
→ { "title": "Photon | …", "head": "<link rel=canonical …>", "state": { … } }
```

Ir a la ruta en vez de a un endpoint aparte es la parte que carga el peso: los parámetros de ruta, la
consulta y la resolución de la página son los que una carga completa habría tenido, porque ES la misma
ruta. Un endpoint aparte que tomara una ruta habría tenido que reimplementar los tres.

El estado llega por la misma puerta que usa la carga del SSR, así que los valores que un
`IServerPrefetch` cargó están en su lugar antes del primer build. El head se parchea **por
identidad**, en el atributo que nombra una etiqueta (`name`, `property`, `rel`), nunca añadiendo, o el
canónico de la página anterior sobreviviría al lado del nuevo. Un fallo no es fatal: la página
entonces renderiza exactamente lo que renderizaba antes de que esto existiera.

**No dibuja.** `PreparePageAsync` corre el mismo código que corre el shell menos el marcado: una
navegación del cliente ya tiene el componente y construye el árbol ella misma, así que el HTML
renderizado aquí sería HTML tirado. Asumible una vez por navegación, y nada por cada enlace señalado,
que es de lo que trata la sección siguiente.

### El enrutador y el servidor eligen la misma página

*Desde **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="routerDisagrees" src="src/eQuantic.UI.Runtime" -->

El servidor dibuja la página que su enrutamiento resuelve para una petición, después de todo lo que el middleware de la app hizo con ella; el enrutador del navegador resuelve una URL solo con la tabla de rutas. Cuando los dos eligen distinto, una navegación que atiende el enrutador muestra su página con los datos que el servidor carga para la otra: un sitio que reescribió `/` a su catálogo en el servidor vio que su página de inicio dibujaba textos vacíos tras un cambio de idioma, y nada decía por qué.

Por eso el navegador los compara, al cargar (la página que el documento dice que dibujó el servidor) y después de cada navegación del cliente (el payload nombra la página del servidor, `"page": "CataloguePage"`). En desarrollo, una página distinta es un error en la consola:

```
[eQuantic.UI] the server drew CataloguePage, the router chose HomePage for /. …
```

Producción no dice nada. `HydrationAssert` falla con ello en cualquiera de los dos entornos (véase [Testing](Testing-es)).

Para servir una página en la ruta de otra, declárela allí en lugar de reescribir la petición: dele a la página la ruta (`[Page("/")]`, o `MapPage`), o deje que la página que la ruta declara dibuje lo que ese host debe mostrar. Una reescritura oculta la ruta de la tabla de rutas que lee el navegador.

### Un enlace señalado llega caliente

*Desde **0.2.0-preview.23***  <!-- eq:since 0.2.0-preview.23 symbol="data-prefetch" src="src/eQuantic.UI.Web" -->

Apuntar a un enlace de la app calienta las dos mitades de la navegación que sugiere: el bundle de la
página, y la carga de arriba. El clic que sigue no hace **ninguna petición**.

Medido en el sitio propio de este wiki, en un documento grande: **172 ms → 28 ms** al primer parche de
DOM.

Tres cosas tienen que ser verdad:

- **Un enlace tiene que invitarlo.** El router calienta una ruta al pasar por encima cuando su enlace
  lleva `data-prefetch`, y el framework lo pone en todo destino interno de la app; una URL absoluta es
  el servidor de alguien más y no lo lleva.
- **La respuesta calentada tiene que ser ENCONTRADA.** El paso por encima guarda la carga bajo la misma
  clave con la que el clic la busca. Una caché a la que nadie acierta es peor que ninguna caché, porque cuesta la
  petición que estaba ahí para ahorrar, y parece estar funcionando.
- **El router pregunta una vez por enlace** y se traga los fallos, así que el peor caso es trabajo que
  el clic estaba a punto de hacer de todos modos, hecho un poco antes.

Lo que queda es el build propio de la página. En un documento grande eso es la mayor parte del tiempo,
y ninguna palanca del framework lo acorta: lo decide el contenido.

### Una página que no encontró nada (`IHandleStatus`)

*Desde **0.2.0-preview.13***  <!-- eq:since 0.2.0-preview.13 symbol="interface IHandleStatus" -->

Una ruta como `/docs/{slug}` coincide con todo slug, incluidos los que no nombran documento. La página
renderiza «no encontrado», y sin esto el servidor todavía responde **200 OK**, así que el lector ve lo
correcto mientras a toda máquina se le dice lo incorrecto. Un rastreador indexa la página vacía, un
verificador de enlaces llama al sitio sano, y una sonda de disponibilidad nunca lo nota. El fallo es
invisible exactamente para las cosas cuyo trabajo es notarlo.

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

Se lee **después** del prefetch, porque «existe esto» es algo que una página normalmente aprende
cargándolo. Una página que no lo implementa responde 200, así que nada escrito antes de esto cambia.
Los hosts nativos no tienen estado con el que responder y lo ignoran; el árbol es el mismo de
cualquier manera.

### SEO y metadatos

*Desde **0.2.0-preview.1***  <!-- eq:since 0.2.0-preview.1 symbol="interface IHandleMetadata" -->

Los componentes implementan `IHandleMetadata` para SEO dinámico:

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

**Métodos de SeoBuilder:**

| Método                      | Descripción             |
| --------------------------- | ----------------------- |
| `Title(string)`             | Título de la página     |
| `Description(string)`       | Meta descripción        |
| `Canonical(string)`         | URL canónica            |
| `Alternate(string, string)` | La URL de un idioma en el grupo de traducción (`hreflang`). Escribir el mismo idioma dos veces lo REEMPLAZA, así que una página sobrescribe la política de toda la app solo para ese idioma |
| `AlternateDefault(string)`  | La URL `x-default`: dónde aterriza un visitante cuyo idioma no coincidió con nada |
| `Image(string, string?)`    | La imagen para compartir. Escribe `og:image` Y `twitter:image`, más las dos variantes `:alt` cuando pasas una. Olvidar la mitad de Twitter es por lo que una tarjeta sale en blanco en la mitad de los lugares donde se pega |
| `Keywords(string)`          | Meta palabras clave     |
| `Robots(bool, bool)`        | Directivas de indexar y seguir |
| `OpenGraph(string, string)` | Propiedad de OG         |
| `Twitter(string, string)`   | Propiedad de tarjeta de Twitter |

#### Lo que solo llama el servidor se queda en el servidor

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class ServerContract" src="src/Shared/ServerContract.cs" -->

`ConfigureMetadata`, `ConfigureAssets` y `PrefetchAsync` no necesitan ninguna marca: la interfaz dice que solo el servidor los
llama, así que el navegador no recibe nada de su código. Un método propio que recibe el builder lo dice con `[ServerOnly]`:

```csharp
public class BlogPost(Post post) : StatelessComponent, IHandleMetadata
{
    public void ConfigureMetadata(SeoBuilder seo) => Share(seo.Title(post.Title));

    [ServerOnly]
    private static void Share(SeoBuilder seo) => seo.Twitter("card", "summary_large_image");
}
```

Una interfaz propia dice lo mismo de quien la implemente: marca su método con `[ServerOnly]`.

#### Valores por defecto de toda la app, y una página sobrescribiéndolos

El shell declara lo que toda página debería decir salvo que diga otra cosa; el `ConfigureMetadata`
propio de una página lo sobrescribe **por clave**, así que los dos nunca aparecen juntos.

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

Una página entonces vuelve a declarar solo lo que difiere, y el tipo de tarjeta y la imagen de reserva
de arriba sobreviven intactos:

```csharp
public void ConfigureMetadata(SeoBuilder seo) =>
    seo.Title("Playground")
       .Description("Write a component in C#, press Run…")
       .Canonical("https://acme.test/playground")
       .Image("https://acme.test/og-playground.png");
```

Los metadatos del shell siembran la misma colección en la que escribe la página, así que una app con
una descripción global y una página con la suya entregan **una** `<meta name="description">`, la de la
página.

`AddHeadTag` sigue siendo la salida de emergencia para marcado genuinamente crudo (un
`<link rel="icon">`, un bloque de JSON-LD). Cualquier cosa con una clave de metadatos pertenece a
`ConfigureMetadata`, o no se puede sobrescribir.

#### El título y la descripción de una ruta

Una ruta declara el título y la descripción de su documento donde se declara, y una página que sabe
más lo dice en `ConfigureMetadata`. El orden es las palabras propias de la página, luego las de su
ruta, luego las de la app, lo mismo en una carga completa y en una navegación del cliente (*Desde
0.2.0-preview.60*):

```csharp
[Page("/orders", Title = "Orders | Acme", Description = "Every order, newest first")]
[Page("/orders/archive", Title = "Archive | Acme")]
public sealed class OrdersPage : StatelessComponent { … }

app.MapPage<ReportPage>("/report", title: "Report | Acme");
```

Cada ruta da su propio título, así que una página declarada en dos rutas se titula por la por la que
se alcanzó.

Una navegación del cliente reemplaza los metadatos del head como conjunto: toda etiqueta que los
metadatos escriben queda marcada, y el conjunto de la página siguiente toma el lugar del de la
anterior, su grupo de traducción incluido, así que una descripción o un canónico que la página
siguiente no tiene no se queda atrás. Una página que el servidor no renderiza todavía responde el
título y la descripción de su ruta en una navegación, y lo mismo una página que responde con un estado
propio (un 404 por `IHandleStatus` para contenido que no existe).

#### hreflang: una política, toda página

*Desde **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="UseAlternateLinks" src="src/eQuantic.UI.Server" -->

Un sitio localizado que nunca dice qué URL es qué idioma es un sitio que un rastreador indexa como
duplicados unos de otros, y nunca se queja: las páginas compiten entre sí y la traducción que nadie
pidió es la que aparece. El arreglo es `rel="alternate" hreflang`, y es un hecho de TODA LA APP, no uno
por página, así que la app declara la política de URL una vez:

```csharp
builder.Services.AddUI(options => options
    .UseAlternateLinks(AlternateUrls.PathPrefix(), "en", "pt-BR", "es"));
```

Toda página entonces lleva el grupo entero:

```html
<link rel="alternate" hreflang="en" href="https://acme.test/en/pricing">
<link rel="alternate" hreflang="pt-BR" href="https://acme.test/pt-BR/pricing">
<link rel="alternate" hreflang="es" href="https://acme.test/es/pricing">
<link rel="alternate" hreflang="x-default" href="https://acme.test/en/pricing">
```

Las tres reglas que el estándar impone se hacen cumplir aquí en vez de dejarse a la app, porque cada
una falla en silencio cuando se rompe:

- **El conjunto incluye la página MISMA.** Un grupo que omite la página actual se descarta entero, así
  que una página siempre anuncia también su propio idioma, y toda traducción lleva el conjunto
  idéntico.
- **Toda URL es absoluta.** Un `hreflang` relativo parece correcto en el marcado y lo descarta todo
  rastreador, así que una política que responde `/es/pricing` recibe el esquema y el host de la
  petición.
- **`x-default` nombra dónde aterriza un visitante que no coincidió con nada.** Sigue la cultura por
  defecto propia de la app cuando el middleware compartió una, y si no el primer idioma nombrado.

Dos formas de URL vienen listas, y cualquiera puede cambiarse por una lambda cuando un sitio lo
escribe a su manera (un subdominio, o un slug que es simplemente otra página):

| Política                            | Forma                        |
| ----------------------------------- | ---------------------------- |
| `AlternateUrls.PathPrefix()`        | `/pt-BR/pricing`, la forma que Google recomienda; un segmento que ya nombra una cultura se REEMPLAZA, no se apila |
| `AlternateUrls.QueryString()`       | `/pricing?culture=pt-BR`, el resto de la consulta sobrevive, solo la clave de cultura se reemplaza |
| `r => …`                            | Cualquier cosa, desde `r.Culture` y `r.Request`; una respuesta relativa igual se vuelve absoluta |

```csharp
options.UseAlternateLinks(r => $"https://{r.Culture.ToLowerInvariant()}.acme.test{r.Request.Path}");
```

**Nombra los idiomas** salvo que la app comparta sus opciones de localización por DI. La sobrecarga
que casi toda app usa, `app.UseRequestLocalization(o => …)`, construye sus opciones en línea y no
registra nada, así que preguntar al contenedor responde con el valor invariante por defecto y el head
sale vacío. Una app que llama a `services.Configure<RequestLocalizationOptions>(…)` y luego al
`app.UseRequestLocalization()` sin argumentos conserva una sola lista y puede dejar los nombres
fuera.

Una página todavía puede sobrescribir un idioma por su cuenta: `seo.Alternate("pt-BR", "…/precos")`
reemplaza la respuesta de la app para ese idioma y deja el resto del grupo intacto, que es lo que hace
que una política de toda la app sea segura de activar para un sitio con un puñado de slugs
traducidos.

No se emite nada cuando la app no declaró política, o cuando tiene un solo idioma: un grupo de
traducción de uno afirma que la página no existe en ningún otro idioma, lo cual es una afirmación, no
una ausencia.

La manera recomendada de registrar funciones de UI es dentro del bloque fluido de `AddUI`:

```csharp
builder.Services.AddUI(options =>
{
    options
        .UseChartJs()
        .UseApexCharts()
        .ScanAssembly(typeof(Program).Assembly);
});
```

Orden del middleware:

```csharp
app.UseStaticFiles();
app.UseRouting();
app.MapUI();               // Reserva de SPA + endpoints de paquetes (al final)
```
