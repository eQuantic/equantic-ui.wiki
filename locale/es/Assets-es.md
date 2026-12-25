# Sistema de gestión de assets

> 🌐 Esta página en: [English](Assets) · [Português](Assets-pt-BR) · **Español** · [Français](Assets-fr) · [Deutsch](Assets-de)

eQuantic.UI provee un sistema declarativo de dependencias de assets que permite a los componentes declarar los scripts y las hojas de estilos que necesitan. Los assets se recogen automáticamente durante el SSR, se deduplican y se inyectan en el `<head>` de la página.

## Panorama

El sistema resuelve un problema común: los componentes que dependen de bibliotecas externas (Prism.js, Chart.js, etc.) necesitan que sus scripts y su CSS se carguen, pero no deberían incrustar etiquetas `<script>` en línea en el HTML que renderizan. En lugar de eso, **declaran** sus dependencias, y el framework se encarga de la inyección.

```
Recorrido del árbol de componentes → Recoger IRequireAssets → Recoger IComponentAssetProvider<T> → Deduplicar → Inyectar en <head>
```

## Tipos centrales

Todos los tipos están en `eQuantic.UI.Server.Assets`.

### IAsset

La interfaz base de todos los tipos de asset.

```csharp
public interface IAsset
{
    string Key { get; }      // Clave única para la deduplicación
    string? Id { get; }      // Id HTML opcional, para manipular desde el cliente
    string Render();         // Se renderiza como etiqueta HTML
}
```

### Implementaciones de asset

| Tipo | Salida | Formato de la clave |
|------|--------|-----------|
| `ScriptAsset` | `<script src="..." defer></script>` | `script:{Src}` |
| `InlineScriptAsset` | `<script>...</script>` | `inline-script:{hash}` |
| `StylesheetAsset` | `<link rel="stylesheet" href="...">` | `stylesheet:{Href}` |
| `InlineStyleAsset` | `<style>...</style>` | `inline-style:{hash}` |

Todos los tipos admiten un parámetro `Id` opcional para manipular el DOM desde el cliente:

```csharp
new StylesheetAsset("https://cdn.example.com/theme.css", Id: "theme-css")
// Renderiza: <link rel="stylesheet" href="https://cdn.example.com/theme.css" id="theme-css">
```

### AssetBuilder

El builder fluido que se pasa a los componentes para declarar dependencias:

```csharp
public class AssetBuilder
{
    AssetBuilder AddScript(string src, bool defer = true, string? id = null);
    AssetBuilder AddInlineScript(string content, string? id = null);
    AssetBuilder AddStylesheet(string href, string? id = null);
    AssetBuilder AddInlineStyle(string content, string? id = null);
}
```

### AssetCollection

Recoge y deduplica los assets. El orden de renderizado está optimizado: **primero el CSS, luego el JS** (el orden correcto de bloqueo del render).

```
StylesheetAsset → InlineStyleAsset → ScriptAsset → InlineScriptAsset
```

La deduplicación usa `TryAdd` con la `Key` del asset, así que gana el primer registro.

## Dos patrones

### Patrón 1: IRequireAssets (autodeclarativo)

Para los componentes que son **dueños** de sus dependencias. El componente mismo declara lo que necesita.

```csharp
public class CodeBlock : StatelessComponent, IRequireAssets
{
    public void ConfigureAssets(AssetBuilder assets)
    {
        assets.AddStylesheet(
            "https://cdn.jsdelivr.net/npm/prismjs@1.29.0/themes/prism-tomorrow.min.css",
            id: "prism-theme");
        assets.AddScript("https://cdn.jsdelivr.net/npm/prismjs@1.29.0/prism.min.js");
    }
}
```

**Cuándo usarlo:**
- Componentes del framework (CodeBlock, gráficos, etc.)
- Componentes cuyas dependencias son intrínsecas
- Cuando quien usa el componente no necesita saber de las bibliotecas subyacentes

### Patrón 2: IComponentAssetProvider\<T\> (proveedor externo)

Para asociar assets a componentes **desde fuera**, típicamente componentes de terceros que no implementan `IRequireAssets`.

```csharp
public class ChartJsAssetProvider : IComponentAssetProvider<ChartCanvas>
{
    public void ConfigureAssets(AssetBuilder assets)
    {
        assets.AddScript("https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js");
    }
}
```

**Registro** (elige uno):

```csharp
// Opción 1: escaneo automático (se descubren solos en los ensamblados escaneados)
options.ScanAssembly(typeof(Program).Assembly);

// Opción 2: registro manual en la DI
services.AddSingleton<IComponentAssetProvider<ChartCanvas>, ChartJsAssetProvider>();
```

**Cuándo usarlo:**
- Componentes de terceros que no puedes modificar
- Sobrescrituras a nivel de aplicación de los assets de un componente del framework
- Componentes que vienen de paquetes externos

#### Nombrado en UIOptions

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="AddAssetProvider<" src="src/eQuantic.UI.Server" -->

Un proveedor de un ensamblado que la app no escanea se nombra, y prevalece sobre el que encuentra un escaneo:

```csharp
options.AddAssetProvider<ChartJsAssetProvider>();
```

### Prioridad

Cuando existen los dos patrones para el mismo tipo de componente:

1. `IRequireAssets` se ejecuta primero (el valor por defecto del componente)
2. `IComponentAssetProvider<T>` se ejecuta después (el proveedor externo)

La deduplicación es por `Key` con semántica de **gana el primero**. Si necesitas que el proveedor sobrescriba el asset por defecto de un componente, usa una `Key` distinta (por ejemplo, otra URL).

## Cómo funciona (la pipeline del SSR)

Durante el renderizado en el servidor, el servidor recorre el árbol de componentes:

```
RenderPageAsync()
    ├── Crea el AssetCollection
    ├── CollectAssets(rootComponent, assets, services, visited)
    │     ├── Comprueba IRequireAssets → ConfigureAssets()
    │     ├── Comprueba la DI por IComponentAssetProvider<T> → ConfigureAssets()
    │     ├── Recurre en component.Children
    │     └── Para un StatelessComponent → Build() → recurre en el resultado
    ├── Renderiza el HTML
    └── Devuelve la página con sus Assets
```

Los assets se fusionan luego en `HtmlShellOptions.HeadTags` antes de servir la página.

**Comportamientos clave:**
- **Deduplicación por tipo**: cada tipo de componente se procesa una vez (vía `HashSet<Type>`)
- **Deduplicación por asset**: cada clave de asset se registra una vez (vía `Dictionary.TryAdd`)
- **Cero sobrecoste**: las páginas sin componentes que pidan assets no reciben etiquetas extra
- **Degradación elegante**: si `Build()` falla (por ejemplo, por una DI que falta), el componente se salta

## Registro automático

Las implementaciones de `IComponentAssetProvider<T>` se descubren solas durante `AddUI()`:

```csharp
builder.Services.AddUI(options =>
{
    options.ScanAssembly(typeof(Program).Assembly);  // Encuentra aquí los proveedores
});
```

El escaneo busca todas las clases no abstractas que implementan `IComponentAssetProvider<T>` en los ensamblados escaneados y las registra como singletons vía `TryAddSingleton`.

Los registros explícitos vía `AddAssetProvider<T>()` tienen prioridad sobre los escaneados automáticamente (se registran primero).

## Ejemplo del mundo real: CodeBlock

*Desde **0.2.0-preview.1***  <!-- eq:since 0.2.0-preview.1 symbol="record ScriptAsset" -->

El componente `CodeBlock` demuestra el patrón completo:

```csharp
public class CodeBlock : StatelessComponent, IRequireAssets
{
    public void ConfigureAssets(AssetBuilder assets)
    {
        // Hoja de estilos con id, para cambiar el tema dinámicamente
        assets.AddStylesheet(
            "https://cdn.jsdelivr.net/npm/prismjs@1.29.0/themes/prism-tomorrow.min.css",
            id: "prism-theme");

        // Los scripts centrales de Prism.js
        assets.AddScript("https://cdn.jsdelivr.net/npm/prismjs@1.29.0/prism.min.js");
        assets.AddScript("https://cdn.jsdelivr.net/npm/prismjs@1.29.0/plugins/autoloader/prism-autoloader.min.js");

        // Funciones de utilidad + cambio automático entre tema claro y oscuro
        assets.AddInlineScript(
            "function copyToClipboard(id){...}" +
            "function toggleCodeBlock(id){...}" +
            "(function(){" +
                "function updateTheme(){...}" +    // Alterna entre prism.css y prism-tomorrow.css
                "updateTheme();" +
                "new MutationObserver(function(){updateTheme()})" +
                    ".observe(document.documentElement,{attributes:true,attributeFilter:['class']});" +
            "})();"
        );
    }
}
```

Quien programa solo usa `new CodeBlock(code, "csharp")`, y los scripts de Prism.js, el CSS, el cambio de tema y las funciones de utilidad se manejan todos automáticamente.

## El icono de la aplicación, dibujado en C# (`IAppIcon`)

*Desde **0.2.0-preview.68***  <!-- eq:since 0.2.0-preview.68 symbol="enum AppIconUse" src="src/eQuantic.UI.Primitives" -->

El icono es un componente como cualquier otro, en el mismo vocabulario, así que no se aparta de la
marca que la aplicación ya dibuja. Vive en `Assets/AppIcon.cs` y se escribe como cualquier otro
archivo de la aplicación: los usings con los que compila la aplicación le llegan, y el catálogo de los
SVG de la propia aplicación también, en la web y en cada dispositivo, así que una marca que existe como
arte se dibuja a partir de ella en lugar de redibujarse con formas:

```csharp
using eQuantic.UI.Primitives;

public sealed class AppIcon : IAppIcon
{
    public VisualNode Build(ComponentContext context, AppIconUse use) =>
        Drawing(use == AppIconUse.Small ? Vectors.Favicon : Vectors.Launcher, SizeValue.Fill, label: "Acme");
}
```

`use` dice dónde se dibuja el icono. `AppIconUse.Launcher` es lo que muestra una pantalla de inicio,
un dock, una barra de tareas o una invitación a instalar. `AppIconUse.Small` es la pestaña de un
navegador, donde un segundo corte de la marca, transparente y con trazos más anchos, todavía se lee
donde el cuadrado entero del launcher sería un borrón. Una aplicación con un solo arte no lee nada de
`use` y lo dibuja para ambos. Un PNG de diseñador, `Assets/AppIcon.png` de 1024 por 1024, también
sirve para ambos.

Dos límites para el del launcher, ambos del medio y no del framework:

- **Llena el cuadrado entero, opaco.** Un icono transparente se compone sobre lo que el launcher esté
  mostrando, que nunca es aquello contra lo que lo diseñaste.
- **Sin estado, sin interacción.** Se construye una vez; un manejador de pulsación en un icono es un
  manejador que nadie alcanza. Quédate en formas, degradados y como mucho una o dos letras, porque al
  tamaño que de verdad muestra una pantalla de inicio, cualquier cosa más fina es un borrón.

El build lo rasteriza en cada tamaño que quiere cada plataforma, y enlaza los de la web en cada página
sin ninguna etiqueta escrita por la aplicación: los iconos de instalación y su manifiesto, el 180 que
iOS fija en una pantalla de inicio, y `favicon.ico`, los 16, 32 y 48 de la pestaña, a partir del corte
pequeño con su transparencia intacta. El servidor responde `/favicon.ico` en la raíz a partir de él,
que todo navegador y todo crawler piden enlace lo que enlace la página, y un `wwwroot/favicon.ico` de
la propia aplicación sigue ganando. El arte se dibuja igual en cualquier máquina, Linux incluido, así
que el icono con el que se construye una imagen de contenedor es el mismo que se dibuja en un portátil.
