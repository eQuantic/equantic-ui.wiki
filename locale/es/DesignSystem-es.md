# Sistema de diseño Photon

> 🌐 Esta página en: [English](DesignSystem) · [Português](DesignSystem-pt-BR) · **Español** · [Français](DesignSystem-fr) · [Deutsch](DesignSystem-de)

El sistema de diseño detrás de los [componentes de escritura única](WriteOnceComponents): una especificación completa de tokens y componentes (conservada en el repositorio en `docs/design/Photon-Design-System.dc.html`, la fuente de verdad) implementada como **tokens de C# tipados** en `eQuantic.UI.Primitives` y consumida por cada destino de realización.

## Capas de tokens

- **Colores**: todo color es un `ColorToken` emparejado claro/oscuro; los componentes nunca guardan colores crudos. Las variantes interactivas resuelven cinco subtokens (`Base`, `OnBase`, `Pressed`, un token real y no una superposición, `Subtle`, `OnSubtle`). Deshabilitado no es un color: es un grupo al 38 % de opacidad.
- **Colores de datos**: con qué dibuja datos un gráfico también vive en el tema, `IAppTheme.Data`, una `DataPalette` de ocho ranuras fijas de serie, una rampa secuencial, un par divergente, los pasos de estado y un gris de atenuación, auditada por `PaletteAudit` (ver [Estilos](Styling)).
- **Escala tipográfica**: guiada por el rol (`Display` … `BodyM`, `Caption`, `Label`) con límites de Dynamic Type por rol, más el **extremo denso** donde vive todo cromo de escritorio: `TitleSmall` (15/700, el peldaño entre `Label` 13 y `Title` 20), `LabelSmall` (11, para barras de estado, lecturas de inspector, leyendas de muestra) y `Overline` (10/800, con tracking, el antetítulo en mayúsculas sobre un grupo). Una escala que se detiene en 12dp es una escala táctil; una barra lateral, una barra de herramientas y una barra de estado viven todas por debajo, y sin estos peldaños cada una sale un quinto más grande. Un estilo también lleva su **tipo**: `TypeStyle.Mono` selecciona el monoespaciado (el del propio sistema, SF Mono en un Mac), y `TypeStyle.Italic` el corte inclinado (desde 0.2.0-preview.28 es un EJE, así que existen tanto la negrita cursiva como el código en cursiva), que el medidor, el rasterizador y la caché de rasterizado respetan porque ya se indexan por el estilo.
- **Las cajas de línea siguen al tamaño**: `TypeStyle.WithSize(size)` escala la altura de línea en la misma proporción (el `line-height` sin unidades de CSS), y `TypeStyle.OfSize(size, weight)` deriva una con el 1,25× tipográfico. Parchear solo el tamaño deja un glifo mayor en la caja antigua, que es como un descendente acaba fuera de su línea.
- **Un tamaño puede seguir a la ventana** (*desde 0.2.0-preview.61*): `TypeStyle.WithFluidSize(min, percentOfWindow, max)` es el `clamp(34px, 4.2vw, 54px)` de CSS, un titular que crece con la ventana entre un suelo y un techo en lugar de saltar en cada clase de ventana. La web escribe el clamp y una altura de línea sin unidades, Photon resuelve el tamaño desde la ventana contra la que maqueta (`TypeStyle.AtWindow`), y un destino que no conoce ventana (un correo) fija el techo, que es lo que guarda `Size`. Un tamaño dado con `WithSize` vuelve a ser un tamaño en dp. Es para un párrafo o un rol: un `TextRun` solo toma un tamaño de su anulación, así que una serie fluida se fija en su techo, y una serie que deba crecer con la ventana crece con su párrafo.

  ```csharp
  var display = context.Theme.Type(TypeRole.Display).WithSize(40).WithFluidSize(34, 4.2f, 54);
  Text("Escolha o seu distrito.", styleOverride: display, headingLevel: 1);
  ```
- **Espaciado** (`Space.S1`–`S16`, los pasos de la escala `Spacing` del tema, base de 4dp, propiedad del gap, no existe el margen), **radio** (`Radius.Xs`–`Full`, acotado por el motor), **tamaños de icono** (los cuatro de Photon, `IconSize`: 16/20/24/32), **toque** (contrato de área ≥48dp bajo un dedo, suelo de 24dp bajo un puntero), **elevación** (una sombra analítica por nodo), **movimiento** (duraciones, curvas y resorte).

## Densidad: el mismo botón, 32dp bajo un pulgar y 26dp bajo un ratón

`Density` (`Comfortable` | `Compact`) es una propiedad del **destino**, nunca del lugar de llamada: una app nunca pide un botón más pequeño en el Mac; el Mac pide una app más densa. Es la densidad de Material y el tamaño de control de Apple, y es lo que mantiene honesto UN árbol en un teléfono y en un escritorio.

`Sizing.Height`, `PaddingX`, `LabelSize` y `HitTarget` se resuelven por ella (Small 32→26, Medium 40→32, Large 48→40, XLarge 56→48), y también la escalera de selección (`SwitchWidth`/`SwitchHeight`/`SwitchThumb`/`SwitchTravel`, `SelectionBox`, `RadioDot`). Bajo un puntero el **área de acierto deja de inflarse**: el mínimo de 48dp es el contrato de un dedo, y en una barra de herramientas de botones de 26dp esos márgenes invisibles se solaparían entre sí. En su lugar mantiene un suelo, `Touch.MinPointerTarget` (24dp), el mínimo que la SC 2.5.8 de WCAG 2.2 pide de un objetivo: los peldaños Compact ya lo superan y no crecen nada, y un Checkbox o un Radio sin etiqueta, una caja de 20dp, es un objetivo de 24 × 24. En la web el holgura queda bajo el contenido propio del control, así que un botón conserva su hover y un control dentro de un Pressable conserva sus propios aciertos, también cuando el hijo del control no dibuja caja propia (un `InView`, un `Adaptive`, una `Image` clara y oscura): las primeras cosas bajo él que dibujan una se elevan por encima de la holgura (*desde 0.2.0-preview.61*).

Llega a los componentes por `ComponentContext.Density`, la misma puerta por la que entra el tema, así que ninguna firma de `Build` cambió. Quien decide es el destino: el shell de macOS dice `Compact`; el arranque web lee `(pointer: fine)`.

### El servidor renderiza a la densidad del navegador

*Desde **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="DENSITY_COOKIE" src="src/eQuantic.UI.Runtime" -->

El servidor no puede ver el puntero, así que el navegador se lo dice: el runtime deja la densidad que pide su puntero en una cookie de sesión (`eq-density`), y toda petición posterior de la sesión se construye con ella, desde su primer byte. La página dice a qué densidad fue construida, y la hidratación baja a esa misma, así que adopta el marcado servido tal cual. En la primera petición de una sesión el servidor aún no lo sabe y construye `Comfortable`; bajo un ratón la página entera cambia entonces a `Compact` de una vez, justo después de la hidratación.

La cookie guarda un hecho de presentación sobre el dispositivo y se va cuando el navegador se cierra; no hay nada que configurar.

> **La escalera vive en la capa de tokens, siempre.** Un componente nunca guarda una copia privada de su propia tabla de tamaños, porque una copia no puede seguir la densidad que pide el destino. `Sizing.Avatar(size)` y los peldaños de selección existen para que quien llama lea el mismo número que dibuja el componente.

## Los ajustes de la persona: modo, contraste, menos movimiento y tamaño del texto

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="record SystemSettings" src="src/eQuantic.UI.Primitives" -->

Una persona le dice cuatro cosas a su sistema que una app debe respetar, y el vocabulario las guarda como un solo registro, `SystemSettings`: `Mode` (claro u oscuro), `Contrast` (un `ContrastLevel`), `ReducedMotion` y `TypeScale` (el tamaño de texto de la persona: el factor por el que crece el texto de cuerpo de la plataforma, 1 por defecto, nunca 0 ni menos, y el tamaño que la propia plataforma da a un texto). Todo miembro es `required`, así que un shell o una herramienta que construye un host y deja uno fuera no compila, y no existe un registro por defecto. Los nombres son los del vocabulario, nunca los de una plataforma: `ReducedMotion` es Reducir movimiento en los sistemas de Apple, «Quitar animaciones» en Android, los efectos de animación en Windows y `prefers-reduced-motion` en un navegador.

Una app no escribe nada para ellos. Un token de color se resuelve con el modo y el contraste cuando se pinta el frame, todo rol de texto crece como declara su estilo ([Cómo crece un rol](#cómo-crece-un-rol-con-el-tamaño-de-texto-de-la-persona)), y las transiciones y los bucles del propio SDK descansan con menos movimiento. Lo que cada shell de Photon lee de su plataforma está en [Photon](Photon-es#lo-que-una-app-photon-sigue-del-sistema).

### Un componente pide menos movimiento

Un componente que avanza por sí solo (un reloj, un carrusel) lee `context.ReducedMotion` donde lee la densidad, y descansa cuando es verdadero:

```csharp
public override VisualNode Build(ComponentContext context)
{
    _resting = context.ReducedMotion;            // el tick no hace nada mientras el último build leyó true
    var step = _resting ? 0 : _step;             // y la pantalla dibuja su paso en reposo
    // ...
}
```

Es `false` en el servidor, que no puede saber el ajuste de la persona, la respuesta del navegador en la web una vez que la página se hidrató, y la del sistema en Photon. Una página se hidrata con el movimiento como lo escribió el servidor y luego se ajusta a la respuesta del navegador en un solo render, como hace con la densidad. Cuando la respuesta cambia, todo componente que la leyó se construye de nuevo (uno stateful oye `OnDependenciesChanged` primero) y uno que no leyó nada no. Un cambio del contraste no construye ningún componente, y un cambio del modo construye solo lo que [muestra el modo](#un-componente-muestra-el-modo): un color es un token, resuelto cuando se pinta el frame.

La web le pregunta al navegador una sola vez: el runtime guarda una única consulta y sigue su evento de cambio, así que quien activa el ajuste con una página abierta la ve descansar al instante.

### Cómo crece un rol con el tamaño de texto de la persona

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="struct TypeScaling" src="src/eQuantic.UI.Primitives" -->

Un `TypeStyle` declara cómo crece, en `Scaling`, así que un rol, el estilo de un slot de componente y un estilo escrito donde se usa crecen cada uno como dijo su autor. Ocupa el lugar del techo único, `TypeStyle.MaxScale`. Hay tres formas, y un cuarto nombre para el caso que no crece:

| `TypeScaling` | Cuál es el tamaño al tamaño de texto de la persona |
|---|---|
| `Platform` | El que la propia plataforma da a un texto de ese tamaño, con la caja de línea y el tracking en la proporción del estilo. Es lo que tiene un estilo cuando no declara nada. |
| `Linear(growth, ceiling)` | `size × min(ceiling, 1 + growth × (s − 1))`, donde `s` es el factor del tamaño de texto de la persona, nunca leído por debajo de 0,5. La caja de línea crece con él y el tracking no cambia. Sin techo, no hay ninguno. |
| `Stops(…)` | Un tamaño y una caja de línea en cada factor de una tabla, una recta entre dos, y los valores de los extremos fuera de ellos. El tracking mantiene su proporción. |
| `Fixed` | `Linear(0, 1)`: el tamaño propio del estilo con cualquier tamaño de texto. |

```csharp
// Grows a third as fast as the text size, and stops at 1.15 times its size.
var hero = new TypeStyle(34, 40, FontWeight.ExtraBold, -0.4f, TypeScaling.Linear(0.3f, 1.15f));
Text("R$ 1.240", styleOverride: hero);

// Set at 11dp at every text size.
var legal = new TypeStyle(11, 14, FontWeight.Regular, 0, TypeScaling.Fixed);
```

`PhotonTheme` declara un crecimiento y un techo para cada rol: Display 0,3 y 1,15, Heading 0,5 y 1,4, Title y TitleSmall 0,8 y 1,6, BodyL, BodyM, Label, Caption y LabelSmall 1 y 2, Overline 0,6 y 1,4. `MaterialTheme` declara `Platform` en todos los roles, porque Material declara su tipografía en píxeles escalados y cada plataforma los hace crecer a su manera.

**Una tabla de paradas** es como Apple declara un estilo: un tamaño y un interlineado en cada uno de doce tamaños de texto, y el interlineado no es la proporción del tamaño. Este es el Body de Apple como rol:

```csharp
public sealed class AppleBodyTheme(IAppTheme inner) : IAppTheme
{
    private static readonly TypeStyle Body = new TypeStyle(17, 22, FontWeight.Regular, 0, TypeScaling.Platform).WithStops(
        new(14f / 17, 14, 19), new(15f / 17, 15, 20), new(16f / 17, 16, 21), new(1, 17, 22),
        new(19f / 17, 19, 24), new(21f / 17, 21, 26), new(23f / 17, 23, 29), new(28f / 17, 28, 34),
        new(33f / 17, 33, 40), new(40f / 17, 40, 48), new(47f / 17, 47, 56), new(53f / 17, 53, 62));

    public TypeStyle Type(TypeRole role) => role == TypeRole.BodyL ? Body : inner.Type(role);
    // …the rest delegates to inner
}
```

`WithStops` toma el tamaño y la caja de línea del estilo de la parada en el factor 1, y una tabla sin esa parada se rechaza. También se rechaza una cuyos factores no suben estrictamente, o cuyos tamaños o cajas de línea disminuyen. `WithSize` es la forma de cambiar el tamaño de un estilo así: escala la tabla con el tamaño, mientras que `with { Size = … }` deja la tabla como estaba. `WithFluidSize` rechaza un estilo que crece por paradas. Un crecimiento es como máximo 2, y `TypeStyle.OfSize` recibe su `scaling` sin valor por defecto, así que cada llamada dice cómo crece su estilo. Un rol que tiene que ser el Body de Apple declara la tabla: en un iPhone al mayor tamaño de accesibilidad, `Platform` pone un texto de 17 en 48, donde el Body de Apple es 53.

`ScaledSize`, `ScaledLineHeight` y `ScaledTracking` reciben el `TypeScale` del frame y son la única resolución con la que todo destino dimensiona el texto. Calculan en precisión simple y no redondean a ningún paso. Un tamaño que sigue la ventana crece en sus dos extremos, cada uno como el scaling del estilo hace crecer un tamaño de esos dp, y su parte media sigue la ventana (`AtWindow(windowWidth, typeScale)`). Los servicios de texto de Photon todavía no dibujan el tracking (#2584).

### La página sigue el tamaño de texto del navegador

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="struct TypeCss" src="src/eQuantic.UI.Web" -->

La web escribe todo tamaño que fija un estilo como función de una sola longitud, `var(--eq-rem)`, que la hoja de estilos del tema declara como `1rem`: un producto para `Platform`, un `clamp()` para `Linear` y una suma de rampas para `Stops`. La caja de línea crece con ella, el navegador lo calcula sin script, y la app no escribe nada.

- **El tamaño de fuente del propio navegador** mueve todo texto, en cualquier navegador. Un CSS de la propia app que cambie el tamaño de la raíz, como `html { font-size: 62.5% }`, arrastra con él todo texto del SDK, así que deja el tamaño de la raíz como está.
- **El tamaño de texto del sistema** llega a la página donde el navegador lo ofrece. El documento servido lleva `<meta name="text-scale" content="scale">`, que Chrome lee desde la 146. Un Chrome más antiguo en Android lo ignora.
- **Safari en iOS** toma la unidad del estilo Body del sistema: bajo una regla que solo vale en iOS, el body usa `font: -apple-system-body` y la raíz se queda en 16px. Por eso, en un iPhone, un texto que no declara tamaño propio mide 17px al tamaño de texto por defecto, y `em` lo sigue, mientras `rem` no se mueve.
- **Firefox y Safari de escritorio** no ofrecen cómo leer el tamaño de texto del sistema, así que la página sigue solo el tamaño de fuente del navegador.

Un componente que calcula geometría a partir de un estilo (la fila de un bloque de código) lee el tamaño de texto en el navegador una vez que la página se hidrató: el servidor construyó la página a 1. Un email escribe cada tamaño en `px`, porque un mensaje no tiene tamaño de texto que leer. Un layout que no cabe con un tamaño de texto grande desborda hasta que las filas puedan apilarse (#2479).

### Un componente muestra el modo

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="ThemeMode AppMode" src="src/eQuantic.UI.Primitives" -->

Un selector de claro y oscuro muestra en cuál de los dos está la app. Lee `context.AppMode` y le pide otro a `IThemeController`:

```csharp
public sealed class ThemeSwitch(IThemeController? theme = null) : StatelessComponent
{
    public override VisualNode Build(ComponentContext context) =>
        SegmentedControl(["Light", "Dark"], context.AppMode == ThemeMode.Dark ? 1 : 0,
            picked => theme?.Apply(picked == 1 ? ThemeMode.Dark : ThemeMode.Light));
}
```

`AppMode` es la elección propia de la app mientras tiene una, y la del sistema cuando no. Cuando cambia, sea quien sea quien lo cambió (este selector, otra parte de la app, el sistema de la persona), los componentes que lo leyeron se construyen de nuevo y nada más. El selector no guarda ningún campo propio y no se suscribe a nada.

`theme.Apply(null)` termina la elección de la app y vuelve a seguir el sistema, que es lo que pide un tercer segmento, «Sistema». Un modo que la app aplicó vale hasta que la app aplique otro, en todos los destinos: que el sistema pase del día a la noche no lo retira.

El servidor dibuja una página que sigue el sistema con `AppMode` claro, pues no puede ver el sistema de la persona. La página se hidrata como se sirvió y se ajusta a la respuesta del navegador en un solo render.

**Nunca elijas un color por él.** Un `ColorToken` guarda los dos modos y cada destino lo resuelve donde pinta. En la web, un cambio del modo repinta la página sin ningún build, así que un color elegido en un build sería el del otro modo hasta que algo construyera el componente de nuevo. Ningún componente que el SDK entrega lee `AppMode`.

## La fidelidad a la especificación se prueba, no se aspira a ella

- Los valores de los tokens están fijados, y **el contraste se recalcula en las pruebas** para cada
  par declarado, dos veces: la razón de WCAG 2 y el contraste de luminosidad de APCA (Lc 75 para
  texto de cuerpo, 60 para texto atenuado, enlaces y etiquetas, 15 para el límite de un campo), en
  ambos temas. APCA es la razón de que los rellenos de la paleta oscura sean más claros, con texto
  oscuro encima.
- Las propias páginas del sistema de diseño se sujetan al SDK: una cifra que imprime una página se
  compara con su token, el estado de un bloque se deriva de la API pública, y todo token público se
  publica en `docs/design/tokens.json` o se declara exento.
- Las métricas de componente vienen de las tablas de la especificación (p. ej. la tabla de tamaños de Button: alturas 32/40/48/56) y se verifican en todos los ejes: fijaciones del realizador web en C#, imágenes golden nativas (claro y oscuro), ejecución de fixtures transpiladas en vitest.
- Las reglas del resolvedor de estilos viven en C# neutral al destino: los colores de cada variante, incluidos los Outline/Ghost/Link derivados, vienen de `IAppTheme.Colors(variant)`, y el `Button` de escritura única deriva de ellos sus rellenos de pulsado y hover (una variante rellena cambia Base por Pressed sobre la misma forma, Outline y Ghost toman `SurfaceSubtle`).

## La regla de «generado, nunca escrito a mano»

Los artefactos de cliente que llevan **valores** del sistema de diseño se generan desde la fuente única de C# y se fijan byte a byte en CI (una desviación rompe la compilación; los flujos por variable de entorno regeneran):

| Artefacto | Generador | Regenerar con |
|---|---|---|
| Hoja de estilos normativa (propiedades personalizadas, `.eq-type-*`, `.eq-elevation-*`, variables de movimiento) | `PhotonCssGenerator` | (función pura, probada por valor) |
| `design-system.generated.ts` (tokens, objeto de tema, tabla de tamaños de Button) | `DesignSystemTsGenerator` | `EQ_UPDATE_DESIGN_TS=1` |
| `icons.generated.ts` (datos de trazado de glifos) | `IconTsGenerator` | `EQ_UPDATE_ICONS_TS=1` |
| Módulos de componente transpilados e incrustados | salida viva de eqc | `EQ_UPDATE_TRANSPILED=1` |

La misma regla impulsa la hidratación: el SSR (realizador de C#) y el lowering de cliente (TS) se mantienen idénticos byte a byte mediante literales fijados cruzadamente en ambas suites de pruebas.

## Cadena de iconos

Un enum `Icons` curado (23 glifos y creciendo: `Menu`, el disparador de navegación del shell compacto, llegó en 0.2.0-preview.26) con los datos de trazado viviendo **una sola vez** en el `IconRegistry` de C# (máscaras alfa de trazado único 24×24): la web emite `<svg fill="currentColor">` en línea (el tinte viaja con el token de color exactamente como el texto), el lado TS consume el módulo generado, y el futuro atlas nativo de glifos rasteriza desde el mismo registro. Contorno y relleno son glifos distintos; los iconos ignoran Dynamic Type.

## Estilos sin CSS: el motor atómico

La autoría es 100 % C# tipado (`BoxStyle`, `StyleDiff`, tokens), y no hay plano de CSS. Tres leyes gobiernan la realización web:

1. **Una semántica**: el mismo vocabulario de estilo impulsa valores en dp en Photon y CSS en la web.
2. **Sin techo de expresividad**: Wrap, Grid, AspectRatio, AlignSelf, Opacity de grupo, Transform2D estático, diffs de estado Hover/Focus, adaptabilidad por clase de tamaño de ventana (`AdaptiveNode`), Pinned, Layer, scroll en ambos ejes.
3. **Sin reescritura por construcción**: toda declaración regular baja a UNA clase atómica deduplicada (`eq-` + hash FNV-1a de `prop:value`, tras un guion bajo cuando el hash empieza por `vc`, `vm` o `vx`, que nombran los brazos de un `AdaptiveNode`); los colores de tema referencian `var(--eq-color-*)`; el SSR recoge las reglas de la página en un único `<style id="eq-atomic">` que el cliente **adopta por identidad** (hidratación = igualdad de clases, impuesta de extremo a extremo por la prueba e2e de identidad). ~118 reglas / 4,8 KB cubrieron el showroom completo. Lo que todo nodo de un tipo declara igual es en cambio una clase del tipo, escrita una vez en la hoja de estilos del tema: `eq-box` en cada Box, Row y Column (border-box, y un objetivo del puntero), `eq-press` en cada pressable (el botón del navegador deshecho), así el markup de una página no las repite en cada elemento.

Los pseudoestados bajan a reglas atómicas de pseudovariante (`:hover`/`:focus-visible`, cero JS); las clases de tamaño a clases fijas de compuerta de medios. El `StyleAtomizer` de C# y el `style-atomizer.ts` de TS son gemelos idénticos byte a byte (fixture fijada cruzadamente).

## Tematizar = proveer un `IAppTheme`

Una interfaz (colores como pares `ColorToken` claro/oscuro, roles tipográficos, escala de forma, especificaciones de elevación, opacidad de deshabilitado, y el documento alrededor de los componentes: ver [El documento es del tema](#el-documento-es-del-tema)), seleccionada vía `AddUI(...).UseTheme(...)` y puenteada de SSR a cliente.

**Cambiar claro/oscuro en tiempo de ejecución es un SERVICIO**: `IThemeController` se toma por constructor como cualquier capacidad, y el componente nunca se entera de qué destino respondió. El ejecutor nativo repinta la ventana contra la otra paleta, el navegador invierte una sola declaración `color-scheme` (toda la paleta web está escrita como pares `light-dark()`, así que el cambio construye solo lo que [muestra el modo](#un-componente-muestra-el-modo)). `ITextClipboard` se ofrece del mismo modo para el botón Copiar de una página. Se entregan dos implementaciones: **PhotonTheme** (la predeterminada) y **MaterialTheme** (Material 3 real: línea base `MaterialTheme.Instance` o color dinámico `FromSeed(color)` mediante un port de CAM16/HCT validado contra los valores de Google). La forma la dirige el tema; el mismo árbol de componentes cambia de marca con una línea.

### Niveles de contraste

*Desde **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="enum ContrastLevel" src="src/eQuantic.UI.Primitives" -->

Quien sube el contraste de su sistema recibe una paleta un escalón más fuerte, y la app no escribe
nada para ello. La configuración del sistema es la entrada, como lo es para claro y oscuro: Aumentar
contraste en iOS y macOS, el nivel de contraste en Android 14 y posteriores, y
`prefers-contrast: more` en el navegador. Los temas de alto contraste de Windows reemplazan toda la
paleta por la del sistema, y son una petición aparte.

Cada `ColorToken` se resuelve en dos ejes, `token.Resolve(ThemeMode, ContrastLevel)`, y un tema dice
en qué se convierte un token en `ContrastLevel.More` con `WithMore`:

```csharp
public ColorToken TextMuted { get; } =
    new ColorToken(light, dark).WithMore(moreLight, moreDark);
```

Un token sin par More se resuelve a su par Standard, así que un tema que nunca oyó hablar de niveles
de contraste pinta igual en ambos. PhotonTheme trae la paleta More del handoff: un nivel APCA más
arriba (texto Muted 60 → 75, Secondary 75 → 90, etiquetas sobre rellenos y Subtles 60 → 75,
BorderStrong 15 → 30), nunca por debajo de los objetivos WCAG 2, y sus pruebas se ejecutan una vez
por nivel. En la web las variables de color del tema se declaran de nuevo bajo
`@media (prefers-contrast: more)`, así que toda clase atómica las sigue sin clase propia. Photon
resuelve cada token con el nivel al pintar.

Un token propio de la app sube igual, declare su tema un par More o no. La web escribe un
token con par More con los dos pares, cada uno detrás de un interruptor que la misma consulta
cambia, así que un texto, un borde o un mosaico teñido por él pinta sus colores More en la web como
en Photon.

#### Un nivel intermedio

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="WithMedium" src="src/eQuantic.UI.Primitives" -->

`ContrastLevel` tiene tres miembros: `Standard`, `Medium` y `More`. Un lenguaje que define un nivel
intermedio, el contraste medio de Material, declara un par para él con `WithMedium`, junto a `WithMore`:

```csharp
public ColorToken Outline { get; } =
    new ColorToken(light, dark)
        .WithMedium(mediumLight, mediumDark)
        .WithMore(moreLight, moreDark);
```

Cada llamada declara un nivel y deja el otro como estaba, así que las dos llamadas dan el mismo token
en cualquier orden. Un token guarda los pares como se declararon, una pierna igual a su pierna
Standard incluida: "igual en Medium que en Standard, y más fuerte en More" es un token que un tema
puede declarar.

Un nivel que un token no declara responde el más cercano que sí declara:

| Nivel leído | El token responde |
|---|---|
| `Medium` | su par Medium, si no su par More, si no su par Standard |
| `More` | su par More, si no su par Medium, si no su par Standard |

Así, un tema que declara solo More lo pinta en Medium, y un token que declara solo Medium lo mantiene
en More: quien pide el máximo contraste nunca recibe menos que en el nivel inferior. Dos tokens son
iguales cuando pintan igual, así que un par Medium declarado igual al par More no cambia nada, y
`WithOpacity`, `MidpointWith` y los tonos de referencia derivan los tres niveles. Los números de
`ContrastLevel` son el orden en que llegaron los niveles (`Medium` es 2), nunca un orden de
contraste: no compares niveles con `<` ni `>`.

Qué ajuste selecciona qué nivel:

| Destino | `Standard` | `Medium` | `More` |
|---|---|---|---|
| Android 14 en adelante | el nivel de contraste por debajo de 1/3 | desde 1/3 | desde 2/3 |
| iOS y macOS | Aumentar contraste desactivado | nunca: Apple define dos niveles | Aumentar contraste activado |
| Windows | sin tema de contraste | nunca | un tema de contraste |
| La web | `prefers-contrast` no es `more` | nunca: ningún navegador informa un nivel intermedio | `prefers-contrast: more` |

El número de Android va de -1 a 1, y sus ajustes escriben 0, 0,5 y 1, que seleccionan los tres
niveles. Android anterior a 14 es `Standard`. Los umbrales son los que aplica Material Components para
Android al elegir entre las tres paletas de un tema. Una página en un navegador de un teléfono
ajustado al nivel intermedio pinta `Standard`, donde una app Photon en el mismo teléfono pinta
`Medium`, porque ninguna API entrega el número a la página. PhotonTheme no declara par Medium: su
lenguaje define dos niveles, así que su Medium es su More. `MaterialTheme` aún no declara ninguno por
encima de Standard.

### Slots del tema

*Desde **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="record ControlsTheme" src="src/eQuantic.UI.Primitives" -->

Lo que hace que un control se vea como sí mismo lo dice el tema, mediante slots: un record por
familia de componentes, cada miembro opcional. `Controls` es la escalera que lee todo control con
tamaño (altura, padding horizontal y tamaño de la etiqueta por tamaño y densidad, y el espacio, el
icono y el radio por tamaño), y `Button` guarda la escalera del propio botón y los valores que lee en lugar de
constantes (su ancho mínimo, el peso y el espaciado de su etiqueta, el ancho y el color del contorno, el
padding de un enlace, y el
relleno de las variantes outline y ghost bajo el puntero o al pulsar).

Un control toma cada valor del slot de su familia, luego del `Controls` del tema y luego de su propio
valor por defecto, en la densidad del destino. Así, un tema que cambia la altura de un control
mediano cambia todos los controles medianos a la vez:

```csharp
builder.Services.AddUI(ui => ui.UseTheme(PhotonTheme.Instance.With(
    controls: new ControlsTheme
    {
        Height = new DensityLadder
        {
            Comfortable = new SizeLadder { Medium = 44 },
            Compact = new SizeLadder { Medium = 36 },
        },
    })));
```

Un peldaño que se omite conserva el del sistema de diseño: `With` superpone cada slot que recibe al
del propio tema, miembro a miembro, así que nombrar un valor conserva todos los demás que fijó el
sistema de diseño, las escaleras anidadas incluidas. Reenvía todos los demás miembros del tema, sus valores por defecto incluidos, mientras que un tema
envuelto a mano reenvía solo los miembros que declara. Los slots llegan al navegador con el resto del
tema, así que una página los conserva tras hidratarse. PhotonTheme los llena con los tamaños del
propio sistema de diseño, y el Button de MaterialTheme es el botón común de Material 3.

#### El estilo propio de un componente

*Desde **0.2.0-preview.75***  <!-- eq:since 0.2.0-preview.75 symbol="ButtonTheme? style = null" src="src/eQuantic.UI.Components" -->

Un componente también recibe el registro del slot de su familia como `style:`, superpuesto al slot del tema
miembro a miembro: lo que nombra gana, y lo que deja nulo es del slot, luego de la escala y del valor por
defecto. Es el primer paso del orden, para una instancia, donde `With` es para un tema entero:

```csharp
Button("Delete", Variant.Outline, style: new ButtonTheme { MinWidth = 120 })
Checkbox(accepted, onChanged, "I agree", style: new SelectionControlsTheme { Box = new DensityPair { Comfortable = 24 } })
Dialog("Delete the report?", "It goes for good.", actions, style: new ModalTheme { DialogMaxWidth = 480 })
```

Los botones (`Button` y `FormSubmit` con `ButtonTheme`, `IconButton` con `IconButtonTheme`), los chips
(`ChipTheme`), los controles de selección (`Checkbox`, `RadioGroup`, `Switch` y `Slider` con
`SelectionControlsTheme`) y el progreso (`ProgressBar`, `PullToRefresh` y `Skeleton` con `ProgressTheme`)
lo reciben, en la web y en Photon por igual.

Lo mismo vale para las insignias (`Avatar`, `Badge` y `EmptyState` con `BadgeTheme`), los avisos (`Banner`,
`Toast` y `CookieConsent` con `NoticeTheme`), las superficies (`Dialog`, `BottomSheet` y `Drawer` con
`ModalTheme`) y los menús (`Menu`, `ContextMenu`, `Popover` y `Tooltip` con `MenuTheme`). Un avatar dimensionado
por su propio estilo mueve el divisor de la fila de lista que encabeza.

#### Los slots de los controles de formulario

*Desde **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="record IconButtonTheme" src="src/eQuantic.UI.Primitives" -->

Los controles de formulario tienen un slot por familia, leído en el mismo orden:

| Slot | Estiliza |
|---|---|
| `IconButton` | IconButton: la escala del glifo, la forma, el contorno, y el relleno y el tinte de los tipos discretos |
| `Input` | TextInput, SearchField, Select, TimePicker: márgenes, el borde en reposo y con foco, las esquinas, los rellenos, el tipo de la etiqueta y de la ayuda, y el panel de un selector y sus filas |
| `SelectionControls` | Checkbox, RadioGroup, Switch, Slider: la caja, el punto, el carril y el botón del switch, el carril y el pulgar del slider |
| `Segmented` | SegmentedControl, Stepper: el borde interior, el carril y su contorno, el segmento elegido, el borde y los glifos del stepper |
| `Chip` | Chip: margen, etiqueta, esquina, relleno, el contorno de un chip de filtro sin elegir y el borde cuando está elegido |

Un control de selección varía solo con la densidad, así que sus tamaños son un `DensityPair`, con un
lado cómodo y uno compacto. El tamaño de un glifo también es del slot, en dp. Un
color que el control toma de su variante sigue siendo de la variante; el slot guarda los que el propio
control eligió.

```csharp
ui.UseTheme(PhotonTheme.Instance.With(
    selectionControls: new SelectionControlsTheme
    {
        Box = new DensityPair { Comfortable = 24, Compact = 20 },
    }));
```

MaterialTheme llena los cinco con las especificaciones de componente de Material 3: un campo de texto
de 56dp, un checkbox de 18dp, un switch de 52 por 32 y un chip de 32dp con esquina pequeña.

#### Los slots de las superficies

*Desde **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="record ModalTheme" src="src/eQuantic.UI.Primitives" -->

Las superficies, los menús, los avisos, el progreso y las tarjetas tienen slots propios: `Modal` (el
Dialog, el BottomSheet y el Drawer), `Menu` (el Popover, el Menu y el Tooltip), `Notice` (el Toast, el
Banner y la tarjeta de consentimiento de cookies), `Progress` (el ProgressBar, PullToRefresh y el
Skeleton) y `Card`. Cada uno guarda lo que sus componentes leen en lugar de constantes, el ancho máximo y
los márgenes de un diálogo, elevaciones, formas y colores, mientras que lo que es comportamiento (el
umbral de un tirón, una duración) sigue siendo del componente. PhotonTheme los llena con los tamaños
del propio sistema de diseño, y MaterialTheme con las especificaciones de componentes de Material 3.

Un color que ya da uno de los roles del tema, como el texto de un tooltip o de un toast, queda nulo en los
dos temas, así que un tema que cambia el color del rol cambia también el del componente.

```csharp
ui.UseTheme(PhotonTheme.Instance.With(modal: new ModalTheme { DialogMaxWidth = 560 }));
```

#### Los slots de la navegación y las colecciones

*Desde **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="record NavigationTheme" src="src/eQuantic.UI.Primitives" -->

La navegación y las colecciones leen los suyos de la misma manera. `Navigation` guarda el aspecto de
las pestañas, de la barra y el riel de navegación, de la barra de la app, del breadcrumb, de la
paginación y del indicador de página, `List` el del elemento de lista, el divisor, el acordeón y la
fila deslizable, `Table` el de las dos tablas, `Badge` el del badge, el avatar y el estado vacío, y
`Calendar` el del calendario y el selector de fecha: sus tamaños, paddings, espacios, bordes y el tipo
de la etiqueta, y los colores que cada uno elige. Un color que da una variante sigue siendo de la
variante. PhotonTheme deja nulo el color que es uno de sus roles, incluidos el contorno y el relleno
discreto del Button: el componente lee el rol él mismo, así que un tema que recolorea el rol recolorea
el componente. El estilo del documento renderizado también es un slot, `Markdown` (ver
[Markdown](Markdown-es)), y también el aspecto de un elemento que lleva una lista ordenable, `Sortable` (ver
[Components](Components-es)). MaterialTheme llena Navigation, List, Badge y Calendar con las
especificaciones de Material 3: una barra de navegación de 80dp con indicadores de 64 por 32, una
barra superior de 64dp, elementos de lista de 56dp, un badge pequeño de 6dp y días de 40dp.

### El aspecto entero de una parte y las recetas de un botón

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="record PartStyle" src="src/eQuantic.UI.Primitives" -->

Un `PartStyle` declara el aspecto entero de una parte de un componente en un solo valor. Todo miembro es opcional.

| Miembro | Lo que declara |
|---|---|
| `Padding`, `Background`, `Foreground`, `Border`, `CornerRadius`, `Elevation`, `Shadows`, `Opacity`, `Transition` | la caja de la parte, como `BoxStyle`, con cada color un `ThemeColor`, el relleno un `ThemeBrush` y el borde un `ThemeBorder` |
| `Shape` | un paso de la escala de formas del tema; `CornerRadius` gana |
| `Role`, `Type`, `IconSize` | el tipo y el tamaño de icono de lo que la parte contiene |
| `Hover`, `Focus`, `Pressed`, `Disabled` | un `PartDiff`: lo que ese estado cambia en el relleno, la tinta, el contorno, la elevación, las sombras y la opacidad |

`PartStyle.Merge(under, over)` pone un aspecto sobre otro miembro a miembro, cada diff también. Un aspecto que nombra
un `Role` y ningún `Type` descarta el `Type` que está debajo, y uno que nombra un `Shape` y ningún `CornerRadius`
descarta las esquinas que están debajo. `ApplyTo(box, theme, variant, disabled)` pone un aspecto
sobre un `BoxStyle`: lo que el aspecto declara gana, y lo que deja nulo sigue siendo lo de la caja. Un componente
propio dibuja una parte del mismo modo:

```csharp
var card = new PartStyle
{
    Background = ColorRole.Surface,
    Border = new ThemeBorder(1, ColorRole.Border),
    Shape = ShapeScale.Medium,
    Hover = new PartDiff { Border = new ThemeBorder(1, ColorRole.BorderStrong) },
};

return Box(card.ApplyTo(new BoxStyle { Padding = EdgeInsets.All(Space.S4) }, context.Theme), Text("Total"));
```

#### Un color que nombra un rol

Un `ThemeColor` es un color propio (un `ColorToken`), un rol del tema (`ColorRole`) o ningún color:

```csharp
ThemeColor fill = ColorRole.Base;                                    // the fill of the variant being drawn
ThemeColor outline = ColorRole.BorderStrong;                         // a role of the theme
ThemeColor primary = ThemeColor.Of(ColorRole.Base, Variant.Primary); // a role of a variant it names
ThemeColor tint = ColorRole.TextPrimary.WithOpacity(0.1f);           // a role at an opacity
ThemeColor hovered = ColorRole.OnBase.WithOpacity(0.08f).Over(ColorRole.Base); // a layer over a fill
ThemeColor brand = new ColorToken(Color.FromRgb(0x1B, 0x5E, 0x4B), Color.FromRgb(0x9C, 0xCB, 0xAB)); // a literal
ThemeColor none = ThemeColor.None;                                   // no colour
```

`ColorRole` tiene un miembro por cada color de `IAppTheme` y por cada miembro de los colores de una variante (`Base`,
`OnBase`, `Pressed`, `Subtle`, `OnSubtle`, `Hover`), con el mismo nombre. El color se lee del tema vigente donde se
construye el componente, así que un tema que cambia el color de un rol cambia todo aspecto que lo nombra, incluido un
`Theme` alrededor de parte de una pantalla. `ThemeColor.None` quita lo que un aspecto de debajo declara en reposo o deshabilitado,
y un lado de un `Border` cuyo color es `ThemeColor.None` no es un lado. Dentro del diff de un `Hover`, un `Focus` o un
`Pressed`, `None` deja el aspecto de reposo, salvo en un `Border`: el borde del diff reemplaza el borde entero, así que
uno sin color quita el contorno en ese estado.

#### Un relleno que es un pincel

El `Background` de un aspecto, en reposo y en un `PartDiff`, es un `ThemeBrush`: un [pincel](Styling-es#el-relleno-de-una-caja-es-un-pincel) cuyos
colores son `ThemeColor`s. Un `ThemeColor`, un `ColorRole` y un `ColorToken` se convierten en un relleno de un color,
y un `Brush` en un degradado o un arte con los tokens del propio tema. `ThemeBrush.Of(shape, colors…)` es un pincel
con los colores leídos del tema: un `ThemeColor` por cada color con que pinta la forma, en el orden en que los lista
`Brush.Colors`, y otra cantidad se rechaza. `ThemeBrush.None` declara que no hay relleno.

```csharp
var sheen = Brush.Linear(GradientDirection.ToRight, theme.Surface, theme.Surface);   // only its shape is used

var card = new PartStyle
{
    Background = ThemeBrush.Of(sheen, ColorRole.Surface, ColorRole.SurfaceSubtle),   // a gradient of two roles
};
```

Los colores se resuelven donde el componente se construye, así que el degradado sigue a un tema que recolorea un
rol. Un relleno que un aspecto declara reemplaza el relleno entero de la caja, capas incluidas.

#### Una sombra que nombra un rol

Los `Shadows` de un aspecto, en reposo y en un `PartDiff`, son `ThemeShadow`s: una sombra cuyo color es un `ThemeColor`, así que una receta nombra un rol y un tema que cambia el color del rol cambia el de la sombra. Un `ShadowSpec` se convierte en uno. Un aspecto que declara una lista reemplaza la lista de debajo, y una sombra cuyo color resuelve en ninguno queda fuera.

```csharp
var card = new PartStyle
{
    Background = ColorRole.Surface,
    Shadows = [new ThemeShadow(0, 0, 0, 1, ColorRole.BorderStrong) { Inner = true }],   // un anillo de 1dp por dentro, en un rol
};
```

#### Los tipos de un botón son recetas

`ButtonTheme` tiene `Controls`, `MinWidth` y `Container`. `Container` es un `VariantStyles`: un `PartStyle` por cada
`Variant`, y `All`, puesto debajo de cada uno. Un `Button` dibuja la receta de su variante y no decide nada por la
variante. `ButtonTheme.Default` declara los diez tipos del SDK en roles, y `PhotonTheme` lo responde:

| Variante | En reposo | Hover y pulsación |
|---|---|---|
| `Primary`, `Secondary`, `Destructive`, `Success`, `Warning`, `Info`, `Tertiary` | relleno con `Base`, tinta `OnBase` | `Hover`, `Pressed` |
| `Outline` | sin relleno, contorno de 1dp en `BorderStrong` | `SurfaceSubtle` |
| `Ghost` | sin relleno | `SurfaceSubtle` |
| `Link` | sin relleno, 6dp de padding a cada lado | ninguno |

El slot de un tema y el `style:` de un botón quedan sobre `ButtonTheme.Default`, miembro a miembro. Un tema que no
responde el slot `Button` dibuja estas recetas con sus propios colores. La escalera de controles da la altura, el
padding, la separación, el tamaño de icono y el radio, y una receta que declara un padding, un tamaño de icono o una forma gana a los de la escalera. La etiqueta se
escribe con el `Type` de la receta en el tamaño de la escalera. Una receta que declara un `Role` y ningún `Type` toma el peso y el espaciado entre letras del rol y el tamaño de la escalera.

Una capa más cercana gana a una más lejana, incluido su `All`. El orden es el `style:` del botón (el miembro de la
variante y luego su `All`), después el slot del tema (el miembro de la variante y luego `All`) y después
`ButtonTheme.Default` (el miembro de la variante y luego `All`). Así, `style: new ButtonTheme { Container = new() { All = new() { Background = brand } } }`
cambia el color de un botón relleno, y un tema puesto con `With(button: …)` sobre `MaterialTheme` que declara `All`
gana a las recetas de Material. Dentro de una misma tabla, el miembro propio de la variante gana al `All` de esa tabla:

```csharp
builder.Services.AddUI(ui => ui.UseTheme(PhotonTheme.Instance.With(button: new ButtonTheme
{
    Container = new()
    {
        All = new() { Type = TypeStyle.OfSize(13, FontWeight.Bold, 0.1f, TypeScaling.Linear(1, 1.3f)) },
        Outline = new() { Border = new ThemeBorder(2, ColorRole.BorderStrong) },
        Ghost = new() { Background = ColorRole.SurfaceSubtle },
    },
})));
```

Una receta que declara `Disabled` dibuja ese diff mientras el botón está deshabilitado o cargando. Una receta que no
declara ninguno dibuja su relleno, tinta y contorno con el `DisabledOpacity` del tema. Un botón deshabilitado no
tiene aspecto de hover, foco ni pulsación.

#### Un tipo propio

`VariantStyles.Every(look)` pone un aspecto en todas las variantes, así que un botón que lo recibe como `style:`
dibuja ese tipo nombre la variante que nombre. Un miembro que el aspecto deja nulo conserva lo que declara el tipo de
debajo, así que un tipo entero declara todo miembro que no debe heredar:

```csharp
var tinted = new ButtonTheme
{
    Container = VariantStyles.Every(new PartStyle
    {
        Background = ColorRole.Subtle,
        Foreground = ColorRole.OnSubtle,
        Padding = EdgeInsets.Symmetric(Space.S4, 0),
        Border = new ThemeBorder(0, ThemeColor.None),
        Hover = new PartDiff { Background = ColorRole.OnSubtle.WithOpacity(0.08f).Over(ColorRole.Subtle) },
        Pressed = new PartDiff { Background = ColorRole.OnSubtle.WithOpacity(0.1f).Over(ColorRole.Subtle) },
    }),
};

return Button("Save", style: tinted);
```

#### Los botones de Material

`MaterialTheme` (paquete `eQuantic.UI.Material`) declara sus botones como recetas, a partir de los archivos de tokens
de Compose Material 3 en la versión 41.1.19:

| Variante | Botón de Material | Aspecto |
|---|---|---|
| `Primary` | relleno | primary y on-primary; sube a la elevación 1 en hover |
| `Secondary` | relleno tonal | secondary container y on-secondary-container |
| `Outline` | contorneado | contorno de 1dp en outline-variant, etiqueta en on-surface-variant |
| `Ghost`, `Link` | de texto | etiqueta en primary, 12dp de padding a cada lado |
| `Destructive`, `Tertiary`, `Success`, `Warning`, `Info` | relleno, en los colores de la variante | Material no nombra un botón así: es elección del paquete |

El contorno del botón contorneado se pone sobre el botón (`Overlay`) y no ocupa espacio, así que su etiqueta queda donde
queda la de los demás botones.

Un hover, un foco y una pulsación ponen el color de la etiqueta sobre el contenedor a 0.08, 0.1 y 0.1. Un botón
relleno o tonal deshabilitado tiene el contenedor en on-surface a 0.1 y la etiqueta en on-surface-variant a 0.38. Un
botón nunca es más estrecho que 58dp. El botón elevado no es una variante, así que es un estilo que se entrega a un
botón, en el espacio de nombres `eQuantic.UI.Material`:

```csharp
Button("Save", style: MaterialButtons.Elevated)
```

El propio código de Compose se aparta de sus archivos de tokens en tres valores de deshabilitado. El
[README del paquete](https://github.com/eQuantic/equantic-ui/blob/main/src/eQuantic.UI.Material/README.md) los enumera; el paquete dibuja los valores de los archivos de tokens.

### Espaciado

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="record SpaceScale" src="src/eQuantic.UI.Primitives" -->

Un `Space` es una distancia que es un **paso** de la escala del tema o un número **literal**: `Gap(12)` es el literal 12dp, y un paso es un peldaño de los diez que nombra el tema, `S1` a `S16`, cada uno con su valor en dp. `IAppTheme.Spacing` devuelve esa `SpaceScale`; un tema que no declara ninguna recibe `SpaceScale.Default`, la cuadrícula de 4dp, y `SpaceScale.OnGrid(unit)` crea la escala de otra cuadrícula: cada peldaño es el número de su paso por la unidad. Las diez constantes `Space.S1` a `Space.S16` y `Space.Gutter` conservan nombres y valores, así que ninguna pantalla se mueve.

```csharp
// The app's scale on a 6dp grid: its S4 rung is 24dp and its S8 rung is 48dp.
builder.Services.AddUI(ui => ui.UseTheme(
    PhotonTheme.Instance.With(spacing: SpaceScale.OnGrid(6))));

// The scale of one section, under the app's own.
new Theme(PhotonTheme.Instance.With(spacing: SpaceScale.OnGrid(8)), child)
```

`With(spacing:)` coloca la escala sobre el tema que envuelve, como `With` hace con cada slot. Un paso se resuelve contra el tema **más cercano**: un subárbol bajo un `Theme` con otra escala se resuelve por esa escala, y el resto de la página conserva la de la app.

Lo que hace cada destino con una escala:

- **Web**: las diez variables `--eq-space-*` se declaran en `:root` a partir del tema de la app, y de nuevo en el elemento propio de la sección (la clase `eq-space-scope`) donde la escala de un `Theme` difiere de la vigente. Un paso se escribe como `var(--eq-space-s4)`, así que la cascada lo resuelve allí.
- **Photon**: la medición guarda la escala del tema vigente donde está el nodo, y tiene el resolvedor de un paso.
- **Correo**: el recorrido tiene también el resolvedor, en píxeles, porque un correo no tiene variables.

Ningún miembro toma un `Space`: `EdgeInsets`, los espacios entre elementos y los espaciados internos de los componentes son números, y `Space.S4` es la constante 16. Así que una escala declara sus variables y responde a `Resolve` donde se le pregunta, y nada de lo que dibuja una pantalla se mueve con ella.

### Los records propios de un tema

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="eQuantic.UI.Primitives.ThemeValues" src="src/eQuantic.UI.Primitives" -->

Los slots de arriba son lo que toda interfaz necesita. Un lenguaje de diseño tiene más, y una app tiene valores propios, y ninguna lista cerrada del vocabulario los contiene. Un tema los lleva como **records**: un record de datos que el lenguaje o la app declara y el tema responde desde `IAppTheme.Values`.

```csharp
public sealed record BrandInks
{
    public ColorToken Forest { get; init; } = new(Color.FromRgb(0x1B, 0x5E, 0x4B), Color.FromRgb(0x9C, 0xCB, 0xAB));
    public ColorToken Paper { get; init; } = new(Color.FromRgb(0xFF, 0xFF, 0xFF), Color.FromRgb(0x1C, 0x17, 0x15));
}

public sealed class BrandTheme : IAppTheme
{
    public ThemeValues Values { get; } = ThemeValues.Of(new BrandInks());
    // … the members every theme answers
}
```

Un componente lee uno como lee los miembros del propio tema, en el servidor, en el navegador y en Photon, y un subárbol lo sobrescribe como sobrescribe un slot:

```csharp
var forest = context.Theme.Value<BrandInks>().Forest;

// a subtree
Theme(context.Theme.With(values: [inks with { Paper = Color.FromRgb(0xF4, 0xEF, 0xE6) }]), child)
```

- **Un color sigue los modos.** Un `ColorToken` leído así sigue claro y oscuro y el nivel de contraste en ambos destinos, como cualquier otro token. En el código de una página, `token.MoreLight` de un token que no declara pierna de contraste elevado es su pierna clara, como en .NET, y `MediumLight`, `MediumDark`, `DiffersAtMore`, `DiffersAtMedium`, `WithMedium` y `Resolve` existen.
- **Un record ausente falla donde se lee.** `Value<T>()` sobre un tema que no lleva el record lanza una excepción que nombra el record y el tema. `theme.Values.Get<T>()` responde null a quien solo quiere preguntar.
- **Un record se reemplaza entero.** `With(values: …)` pone un record sobre el de su tipo; `inks with { Paper = … }` es la sobrescritura miembro a miembro que C# ya tiene. Un tema lleva un record de cada tipo.
- **Un record es dato.** Sus miembros son un `ColorToken`, un `VariantColors`, un `TypeStyle`, una `FontFamily`, un `Space`, un `EdgeInsets`, un `ShadowSpec`, un `MotionSpec`, una `Curve`, un número, un flag, una cadena, un enum, una lista de esto o un record de esto. Nunca un delegate ni un nodo. El build rechaza un record con un miembro sin forma en el cable, en el SDK web y en el nativo, así que un record escrito para un destino funciona en el otro: **EQ3108** lo reporta donde el tipo se entrega a `ThemeValues.Of` o se lee con `Value<T>()`, y **EQ2020** reporta una lectura que el navegador no podría responder, un record de un paquete que no lleva fuentes (véase [Arquitectura de paquetes](PackageArchitecture-es)).
- **Cómo cruza.** El servidor escribe cada record bajo el nombre completo de su tipo, en el JSON del tema, en el cable que usa el resultado de una Server Action, y el navegador lo revive con el gemelo del propio record en la primera lectura; una segunda lectura es la misma instancia. Una lectura guardada como grupo de métodos, `Func<BrandInks> read = context.Theme.Value<BrandInks>`, es la misma lectura.
- **El estilo de texto de un slot cruza entero.** El `TypeStyle` de un slot de componente llega al navegador con su cara, su inclinación, su flag mono y su tamaño fluido.

#### `MaterialColorRoles`

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="eQuantic.UI.Material.MaterialColorRoles" src="src/eQuantic.UI.Material" -->

`eQuantic.UI.Material` publica los roles de color que deriva con los nombres del propio Material, desde `MaterialTheme.Values`, para el baseline y para una semilla: `context.Theme.Value<MaterialColorRoles>().InverseSurface`. Lleva `Surface`, `OnSurface`, `SurfaceVariant`, `OnSurfaceVariant`, `Outline`, `OutlineVariant`, `InverseSurface`, `InverseOnSurface`, `SurfaceContainerLow`, `SurfaceContainerHighest`, y `Primary`, `OnPrimary`, `PrimaryContainer` y `OnPrimaryContainer` con los mismos cuatro para secondary, tertiary y error: los roles que el paquete deriva, no el esquema completo de Material 3. Los valores del baseline son el esquema baseline publicado por Google, sostenidos por una prueba. El paquete lleva sus fuentes, así que una página que lee un rol recibe el gemelo del record y una app que no lee ninguno no envía nada de Material.

## El documento es del tema

*Desde **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="ColorToken ScrollbarThumb" src="src/eQuantic.UI.Primitives" -->

El tema dibuja la página alrededor de los componentes además de los componentes: su superficie, su
texto, su tipografía, la selección, el placeholder de cada campo y las barras de desplazamiento. Una
app no escribe CSS para ninguno de ellos.

| Slot | Qué dibuja | Predeterminado |
| --- | --- | --- |
| `Background`, `TextPrimary` | la superficie del documento y su texto | los del propio tema |
| `TextFamily` | la tipografía de todo texto que no nombra ninguna | null: la de la plataforma |
| `Selection` | el velo detrás del texto seleccionado, el del editor de código incluido | `FocusRing` al 28% |
| `OnSelection` | el color del texto seleccionado, el del editor de código incluido | null: el texto conserva el suyo |
| `Placeholder` | el placeholder de un campo vacío | `TextMuted` |
| `ScrollbarThumb`, `ScrollbarTrack` | las barras de desplazamiento de la página, y las de una tabla | `TextMuted` al 55%, `SurfaceSubtle` |

Un tema que no define ninguno dibuja con estos valores predeterminados. Las barras de desplazamiento
de la propia página siguen siendo las del navegador hasta que un tema define sus dos slots:
`scrollbar-color` desactiva el CSS `::-webkit-scrollbar` de una app allí donde se aplica, y las del
navegador ya siguen el claro u oscuro del tema. Una marca define los que le importan:

```csharp
public sealed class BrandTheme(IAppTheme inner) : IAppTheme
{
    public FontFamily? TextFamily => new("Atkinson Hyperlegible Next");
    public ColorToken Selection => new(new Color(0x1B, 0x5E, 0x4B, 255));
    public ColorToken? OnSelection => new(Color.White);
    // …el resto delega en inner
}
```

En la web, toda página lleva la hoja de estilos del tema (la de Photon cuando la app no eligió
ninguno), y va antes del CSS propio de la app, así que una regla que la app añade con `AddStyles` gana
cualquier empate con las del SDK (ver [ServerIntegration](ServerIntegration-es#htmlshelloptions)).
Photon llena su ventana con `Background`, compone el texto en `TextFamily` y dibuja el placeholder de
un campo, las barras de una tabla y la selección del editor de código a partir de los mismos slots.

## Nombrar una tipografía

*Desde **0.2.0-preview.51***  <!-- eq:since 0.2.0-preview.51 symbol="string? Family" src="src/eQuantic.UI.Primitives" -->

Un tema nombra las tipografías en las que compone el texto.

Tres propiedades, porque responden preguntas distintas. `TypeStyle.Family` es por ROL, así que un tema
puede componer los titulares en una tipografía y el cuerpo en otra. `IAppTheme.TextFamily` es la
tipografía de todo texto cuyo rol no nombra ninguna, y la del documento en la web. `IAppTheme.MonoFamily` es la
tipografía de CÓDIGO, y tiene que ser aparte: `Mono` es una propiedad por NODO, el nombre de una rama
es monoespaciado y la palabra junto a él no, ambos `TypeRole.Caption`, así que un rol nunca puede
decirte qué texto quería la otra tipografía.

```csharp
public sealed class BrandTheme(IAppTheme inner) : IAppTheme
{
    public FontFamily? TextFamily => new("IBM Plex Sans");
    public FontFamily? MonoFamily => new("JetBrains Mono");
    public TypeStyle Type(TypeRole role) => role is TypeRole.Display or TypeRole.Heading
        ? inner.Type(role) with { Family = new("Newsreader") }
        : inner.Type(role);
    // …el resto delega en inner
}
```

Un `Text` también puede nombrar una para sí, y la especificidad gana como gana en todo lo demás aquí:
un estilo que NOMBRA una familia la conserva, y un estilo sin nombre toma la tipografía del tema: la
de código cuando es monoespaciado y la de texto en los demás casos. El texto de un campo la toma del
mismo modo.

```csharp
Text("git log", TypeRole.Caption, mono: true)                     // toma MonoFamily
Text("git log", TypeRole.Caption, styleOverride: style with { Family = new("Fira Code"), Mono = true })
```

### Una tipografía que no está se REPORTA

Todo motor de texto sustituye una familia desconocida en lugar de negarse, CoreText, DirectWrite y
Android lo hacen, así que una tipografía de marca que la máquina no tenga sería por lo demás una
diferencia silenciosa entre el diseño y la app en ejecución. Photon la nombra en la línea que el
resumen de fotograma ya usa, en los cuatro shells:

```
[photon] screenshot: out.png — FACE NOT FOUND: IBM Plex Sans
```

La web no necesita reporte y no lo recibe: el lowering cita la familia nombrada delante de la pila
que la página habría usado de todos modos, así que una familia no disponible cae en la tipografía
propia del documento y no en la conjetura del navegador. Nombrar HACIA QUÉ caer es lo único que CSS
hace mejor aquí.

**Una tipografía que la máquina no tiene la distribuye la app,** con sus archivos: ver
[Distribuir una tipografía](#distribuir-una-tipografía). Una familia nombrada sin archivos solo se
resuelve si está instalada.

### Con qué puede escribirse una familia

El nombre de una familia es el único texto de forma libre en la cadena de estilos, y aterriza dentro
de un elemento `<style>` y dentro de JSON en un elemento `<script>`. Las comillas no son defensa ahí,
ni una cadena de CSS ni una de JSON neutralizan `</style>` ni `</script>` para el parser de HTML, así
que una familia se COMPRUEBA en lugar de escaparse: letras y dígitos Unicode, espacio, y `-`, `_`,
`.`, `+`. Una familia CJK o cirílica pasa; cualquier cosa que signifique algo para CSS, JSON o HTML
no, y un nombre rechazado se reporta como una tipografía que esta ejecución pidió y no obtuvo, en vez
de descartarse en silencio.

## Distribuir una tipografía

*Desde **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="record FontFamily(" src="src/eQuantic.UI.Primitives" -->

Una tipografía que la máquina no tiene la distribuye la app. Pon sus archivos en `Assets/`, como
`.ttf` u `.otf` (el archivo OpenType que lee todo destino), y nombra la familia en el tema:

```csharp
public sealed class BrandTheme(IAppTheme inner) : IAppTheme
{
    public FontFamily? TextFamily => Fonts.AtkinsonHyperlegibleNext;
    // …el resto delega en inner
}
```

No se declara nada más. El SDK incrusta en el ensamblado de la app todo archivo de fuente bajo
`Assets`, lee la familia, los pesos y la itálica de cada uno en el propio archivo, y escribe `Fonts`,
una clase con un miembro por familia. Una fuente variable cubre todos los pesos de su eje. Un archivo
que el SDK no puede leer detiene el build con EQ4005 (una colección, una fuente web, un archivo que no
es una fuente), y dos archivos que reclaman la misma tipografía de una familia lo detienen con EQ4006.

Nombrar la familia es lo que la distribuye, en todos los destinos:

- **Web:** el servidor sirve cada archivo en una URL direccionada por su contenido, en caché como
  inmutable, y lo declara con una regla `@font-face` en la hoja de estilos del tema. Los archivos
  redondos de la tipografía de texto se precargan, y cualquier otra se carga cuando un texto la usa por
  primera vez. Las familias de `Fonts` de la app también se declaran, para que una página pueda
  nombrar una de ellas en un punto de llamada.
- **Photon:** cada shell registra los archivos en su propio motor de texto la primera vez que un texto
  pide la familia (CoreText en Apple, DirectWrite en Windows, las typefaces de la plataforma en
  Android), leídos del ensamblado de la app. No se añade nada al bundle de la app. El texto se escribe en el
  archivo de su peso y su inclinación, o en el que elegiría un navegador cuando la familia no trae ese peso.
  En Apple y en Windows, un archivo variable se escribe en el peso pedido, sobre su eje.

Una biblioteca que distribuye un tema declara sus tipografías ella misma, con los archivos incrustados
en su propio ensamblado bajo los nombres de recurso que les dé:

```csharp
public static FontFamily Roboto { get; } = new("Roboto",
    new FontFile("Acme.Theme", "Fonts/Roboto-Variable.ttf", 100, 900),
    new FontFile("Acme.Theme", "Fonts/Roboto-Italic-Variable.ttf", 100, 900, Italic: true));
```

Una familia que una página nombra en la llamada se carga venga de donde venga, hecha a mano o leída del
catálogo de una biblioteca: el servidor la declara en el head de una página que renderiza, y el runtime la
declara la primera vez que una página que construye el navegador escribe texto en ella. La web sirve una
tipografía que el tema nombra, o una que un build de eQuantic incrustó, un archivo de fuente bajo los
`Assets` de la app o de una biblioteca que referencia, igual en cada instancia de la app: una familia sobre
una fuente que una biblioteca incrustó de otra forma cae en el respaldo en la web, y el log del servidor
dice por qué. Una tipografía fuera de la hoja de estilos del tema se sirve por su identidad, la biblioteca
y el recurso con el hash de sus bytes al lado, y cualquier instancia la responde cargando la biblioteca por
su nombre, como la lee Photon: una biblioteca que la app nombra solo como texto, en una app publicada como
un único archivo, se sirve como cualquier otra. Una tipografía que no carga en el navegador retira su
familia entera, como en Photon.

### Una tipografía variable en Android

*Desde **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="SetFontVariationSettings" src="src/eQuantic.UI.Native.Shell.Android" -->

También en Android, un archivo variable se escribe en el peso pedido, sobre su eje: un título SemiBold en una
tipografía variable incluida con la app sale a 600 allí, como en Apple, en Windows y en la web.

### Una tipografía de Google Fonts

Una familia de Google Fonts se declara en C#, en cualquier lugar de la app, y se nombra en el tema como
una bajo `Assets`:

```csharp
[assembly: GoogleFont("Inter", FontWeight.Regular, FontWeight.Bold, Italic = true)]
```

El build descarga el archivo de cada peso, y de la cursiva de cada peso cuando `Italic` está activado,
antes de que la app compile. Guarda los archivos bajo `obj`, fuera del árbol de fuentes, y los incrusta en
el ensamblado de la app, así que `Fonts.Inter` está en el catálogo y cada destino carga la familia desde
la app. Ninguna página le pide nada a Google. Una familia, un peso o una cursiva que Google no tiene
detiene el build con EQ4008. La familia y los pesos se escriben completos en el atributo, porque el build
lo lee antes de que la app compile (EQ4007).

El primer build que descarga un archivo lo fija en `fonts.lock.json`, junto al proyecto, por su URL y el
hash de sus bytes. Haz commit de él, como del `packages.lock.json`: cada build posterior escribe el texto
en los mismos bytes, y un rebuild no descarga nada. Cuando Google cambia un archivo fijado, deja de
servirlo o ha reemplazado una familia a la que se añade un corte, el build se detiene con EQ4009 en vez de
cambiar el texto de la app. Para tomar los archivos actuales de Google, quita la familia de
`fonts.lock.json`, vuelve a hacer el build y haz commit de los nuevos pines.

`FontWeight` nombra los nueve pesos, de `Thin` (100) a `Black` (900), y `GoogleFont` acepta cualquiera de ellos.
