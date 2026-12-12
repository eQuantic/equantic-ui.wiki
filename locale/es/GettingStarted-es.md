# Primeros pasos

> 🌐 Esta página en: [English](GettingStarted) · [Português](GettingStarted-pt-BR) · **Español** · [Français](GettingStarted-fr) · [Deutsch](GettingStarted-de)

> ¿No quieres instalar nada todavía? **[Pruébalo en el playground](https://ui.equantic.tech/playground)**,
> el mismo compilador, en tu navegador.

Tres comandos, sin Node, sin bundlers, sin JavaScript:

```bash
dotnet new install eQuantic.UI.Templates
```

```bash
dotnet new equantic-app -n MiApp
```

```bash
cd MiApp && dotnet run
```

Abre la URL que aparece: una página con tema, renderizada en el servidor, con un contador. Pulsa
**Count** y el número sube sin ninguna petición al servidor: el build compiló la página a JavaScript
por ti, con una cadena de herramientas que viene dentro del SDK.

## El código que acabas de ejecutar

La página es `Pages/HomePage.cs`. Este es su núcleo; el archivo completo dibuja además un título, una
caja de fondo, el selector de idioma y una línea que cuenta las pulsaciones:

```csharp
[Page("/", Title = "MiApp")]
public sealed class HomePage : StatefulComponent
{
    private int _count;

    public override VisualNode Build(ComponentContext context)
    {
        var theme = context.Theme;

        return Column(gap: Space.S4, children: [
            Text(Strings.Tagline, TypeRole.BodyM, theme.TextSecondary),
            Row(gap: Space.S3, children: [
                StatTile("Count", $"{_count}"),
                StatTile("Doubled", $"{_count * 2}"),
            ]),
            Row(gap: Space.S3, children: [
                Button("Count", onPressed: () => SetState(() => _count++)),
                Button("Reset", Variant.Outline, onPressed: () => SetState(() => _count = 0)),
            ]),
        ]);
    }
}
```

Cada parte es algo que volverás a escribir:

- **`[Page("/")]`** convierte la clase en una página en esa ruta. Otra clase con `[Page("/about")]` es
  otra página, y el router pasa de una a otra sin recargar.
- **`StatefulComponent`**, porque la página guarda estado: el campo `_count`. Un componente sin estado
  propio deriva en cambio de `StatelessComponent`.
- **`Build`** devuelve lo que la página muestra, como un árbol de nodos. `Column`, `Row`, `Text` y
  `Button` son factories que están en ámbito en cada archivo, sin `new` y sin `using`
  ([Superficie declarativa](DeclarativeSurface-es)).
- **`SetState(() => _count++)`** cambia el estado y vuelve a construir la página. En el navegador solo
  se actualiza lo que cambió.
- **`context.Theme`** es de donde salen los colores y la tipografía. El tema se elige una vez, en
  `Program.cs`.

`StatTile` no es del framework. Es un componente propio de la plantilla, en `Components/StatTile.cs`:

```csharp
public sealed class StatTile : StatelessComponent
{
    public StatTile(string label, string value)
    {
        Label = label;
        Value = value;
    }

    public string Label { get; init; }
    public string Value { get; init; }

    public override VisualNode Build(ComponentContext context)
    {
        var theme = context.Theme;

        return Box(new BoxStyle
        {
            Padding = EdgeInsets.All(Space.S4),
            Background = theme.Surface,
            CornerRadius = new CornerRadii(theme.Shape(ShapeScale.Medium)),
        },
        Column(gap: Space.S1, children: [
            Text(Label, TypeRole.Caption, theme.TextMuted, maxLines: 1),
            Text(Value, TypeRole.Title, theme.TextPrimary, maxLines: 1),
        ]));
    }
}
```

Como es un componente, el build genera una factory `StatTile(...)` a partir de su constructor, y la
página lo compone exactamente igual que compone `Button`. Escribe un componente y se suma al
vocabulario.

## Dónde corre tu código

La página corre en dos lugares. El servidor la renderiza a HTML en la primera petición, así que la
página está en pantalla antes de que cargue cualquier script. Después el navegador toma el relevo:
`_count`, `Build` y los manejadores corren allí, compilados a partir de tu C#, y por eso pulsar
**Count** nunca llama al servidor.

El código que tiene que correr en el servidor (una base de datos, un archivo, un secreto) va en un
método marcado con `[ServerAction]`. La página lo llama con `await`, como a cualquier método, y el
build convierte la llamada en una petición:

```csharp
private DateTime? _serverTime;

[ServerAction]
public Task<DateTime> ServerTime() => Task.FromResult(DateTime.UtcNow);

private async Task ShowServerTime()
{
    var time = await ServerTime();
    SetState(() => _serverTime = time);
}

// En Build: Button("¿Qué hora es en el servidor?", onPressed: () => _ = ShowServerTime())
```

El cuerpo de una Server Action nunca llega al navegador, así que puede usar todo lo que ofrece .NET.
El resto de la página se limita a lo que el navegador puede ejecutar: leer un archivo (`System.IO`),
llamar a `HttpClient` directamente o bloquear con `.Wait()` ahí rompe el **build**, con un diagnóstico
que señala la línea, y nunca la página de un visitante.
[Integración con el servidor](ServerIntegration-es) trata las acciones a fondo, [Seguridad](Security-es)
quién puede llamarlas, y [Funciones de C# compatibles](SupportedFeatures-es) y
[Diagnósticos](Diagnostics-es) qué ejecuta el navegador y qué significa cada error de build.

[Dónde corre tu código](WhereCodeRuns-es) lo cuenta entero, con un glosario de las palabras que la
documentación usa para ello.

## Lo que te da la plantilla

```
MiApp/
├─ MiApp.csproj        # <Project Sdk="eQuantic.UI.Sdk">, esa línea ES el pipeline de build
├─ global.json         # fija la versión del SDK (sellada por la plantilla)
├─ Program.cs          # AddUI → UseTheme → MapUI, UseRequestLocalization para las culturas
├─ Components/
│  └─ StatTile.cs      # tu primer componente; su factory se genera a partir de él
├─ Pages/
│  └─ HomePage.cs      # [Page("/")], un StatefulComponent write-once
└─ Resources/
   ├─ Strings.resx     # tus cadenas: resx .NET corriente, el único artefacto de localización
   └─ Strings.pt-BR.resx   # sus accesores (Strings.Tagline) los escribe el build
```

- **Páginas**: SSR, hidratación, navegación en el cliente y un 404 de verdad para rutas desconocidas,
  todo conectado. Declara `[Page("/404")]` para personalizar el 404.
- **Dos idiomas de nacimiento.** La página lee `Strings.Tagline` del resx y renderiza un
  `CultureSwitcher`: pulsa Português y la página se vuelve a renderizar en su sitio. Añade un tercer
  idioma creando `Strings.fr.resx` y listando `fr` en `UseRequestLocalization`. Mira
  [Localización](Localization-es).
- **El tema** es una línea: cambia `PhotonTheme.Instance` por `MaterialTheme.FromSeed(color)` en
  `Program.cs` y cada componente cambia de marca, en servidor y en cliente.
- **Hot reload**: ejecuta con `dotnet watch`, guarda un archivo y el navegador se actualiza con tu
  página, conservando su estado.
- El mismo código de componente también puede correr como aplicación nativa sobre el motor
  experimental Photon. Mira [Photon](Photon-es).

## Empezar desde una forma en vez de una página en blanco

*Desde **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="AppShell" src="src/eQuantic.UI.Templates" -->

La estructura de arriba es `--shell blank`, la opción por defecto. Las dos plantillas aceptan el
parámetro, y cada forma se adapta a la ventana sin código tuyo:

```bash
dotnet new equantic-app -n MiApp --shell dashboard
```

```bash
dotnet new equantic-native -n MiApp --shell tabs
```

| `equantic-app` | Lo que obtienes |
| --- | --- |
| `blank` | Una página y un contador. |
| `topnav` | Una cabecera con enlaces, y una segunda ruta que demuestra el router. |
| `dashboard` | Una barra lateral a partir de 840dp, las mismas secciones envueltas bajo la cabecera por debajo de ese ancho. |

| `equantic-native` | Lo que obtienes |
| --- | --- |
| `blank` | Una pantalla y un contador. |
| `tabs` | Destinos en una barra inferior, que se enderezan como raíl de navegación a partir de 600dp. |
| `drawer` | Un panel deslizante en el móvil, acoplado junto al contenido a partir de 840dp. |
| `list-detail` | Un panel a la vez en el móvil, dos en paralelo en una tableta. |

La forma vive en un solo archivo, `AppShell`, así que cambiarla más adelante es un archivo y nunca el
punto de entrada. Cómo se adapta un shell, y cómo una pantalla conserva su estado cuando se mueve,
está en [Componentes write-once](WriteOnceComponents-es#shells-adaptativos).

## Feeds locales o de preview

Hasta que los paquetes estén en nuget.org, apunta un `nuget.config` al feed que los lleva:

```xml
<configuration>
  <packageSources>
    <add key="equantic" value="PATH-OR-URL-TO-FEED" />
  </packageSources>
</configuration>
```

## Próximos pasos

Sigue leyendo en este orden. Cada página parte de la anterior:

1. [Superficie declarativa](DeclarativeSurface-es): cómo se escribe una pantalla, y cómo se suman tus
   componentes.
2. [Componentes](Components-es): la biblioteca de componentes, de los botones a las listas y los
   diálogos.
3. [Design System](DesignSystem-es) y [Estilos](Styling-es): aplica un tema a la aplicación y da estilo
   a una caja.
4. [Formularios](Forms-es): campos, validación y envío.
5. [Dónde corre tu código](WhereCodeRuns-es): qué corre en el navegador, qué en el servidor, y las
   palabras para ambos.
6. [Integración con el servidor](ServerIntegration-es): rutas, datos del servidor, configuración.

¿Prefieres construir primero una aplicación entera? El [Tutorial](Tutorial-es) escribe una lista de
tareas con inicio de sesión, paso a paso.
