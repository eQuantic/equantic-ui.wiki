# Roadmap del proyecto

> 🌐 Esta página en: [English](Roadmap) · [Português](Roadmap-pt-BR) · **Español** · [Français](Roadmap-fr) · [Deutsch](Roadmap-de)

Sincronizado con `ROADMAP.md` en el repositorio principal (la fuente de verdad). Esta página lista lo
que está **por delante**; lo que el producto ya hace está documentado en las páginas de producto.

## Lo siguiente: la 1.0

La primera versión estable es el SDK web, con la vía nativa experimental
([#898](https://github.com/eQuantic/equantic-ui/issues/898)). Lo que promete es un contrato: una
aplicación escrita contra la 1.0 sigue compilando y respondiendo igual durante toda la línea 1.x, y lo
que cambie lo hará a través de una ventana de deprecación. Photon entra en ella como experimental
(vea [Photon](Photon-es#la-pista-nativa-es-experimental-en-10)).

Parte del camino ya salió. Las tres decisiones tomadas el 2026-10-14 están en el SDK (el diseño está
en `docs/ELEMENT-TREE-PLAN.md` en el repositorio principal): el árbol de Elements, una instancia por
posición en Photon en la 0.2.0-preview.64 y en el navegador y en el servidor en la 0.2.0-preview.69,
que trajo también los componentes heredados y un tema encontrado por la posición; el motor de la hoja
de cálculo en un assembly propio, como el del editor de código, en la 0.2.0-preview.64; y los slots de
tema por componente en `IAppTheme` en la 0.2.0-preview.69. También el listón de listo para
producción: un harness de pruebas que una aplicación también puede usar, una revisión de seguridad y
una CSP que escribe el SDK, en la 0.2.0-preview.68; cada componente entregado fijado en cada variante
y anunciando lo mismo en todos los destinos, y una edición que llega a la pantalla en menos de un
segundo, medida, en la 0.2.0-preview.69. Lo que separa el hoy de esa versión:

- **Ninguna respuesta errónea silenciosa del transpilador**: ningún bug abierto en el que el código
  compila y responde distinto, y los nuevos por semana bajando.
- **El .NET al que apunta**, decidido antes de la release candidate, y una release candidate que las
  aplicaciones que ya están en el SDK usan durante dos semanas.

## Vía web

- **Estado global** (señales, contexto).
- **Benchmarks en el momento de la hidratación y verificación del tree-shaking**, el resto del pilar de rendimiento: el runtime servido y el frame de Photon ya tienen presupuestos que fallan en CI.
- **Eventos de servidor, las siguientes porciones**: una Server Action que hace streaming (`IAsyncEnumerable<T>`), la presencia, el replay desde el id del último evento, un transporte por WebSocket, un paquete de backplane con Redis y la realización en Photon. Los topics tipados sobre un solo stream por página están en [Eventos del servidor](ServerEvents-es).
- **API `Navigator` programática y tipada**: rutas como tipos para la navegación en el cliente (el router mismo está completo, y `Navigator.Of(context).Go` navega hoy por una cadena de ruta).

## Vía nativa (Photon)

- **Decodificación de imágenes en el shell de Android** (Apple decodifica a través de `CoreGraphicsImageLoader` y Windows a través de WIC, hacia texturas RGBA8).

## Vía de componentes

- **Extensiones de elemento variables en el ListView** (medición incremental); la v1 es vertical con extensión fija.
- **Spreadsheet**: motor de fórmulas, formato por celda, combinaciones, paneles congelados, todo fuera del alcance de la v1. El scroll en 2D para hojas anchas salió en la 0.2.0-preview.66.

El renderizado de texto marcado en línea en las superficies de código durante la composición con IME salió en la 0.2.0-preview.58.

## Track D: las capacidades de un teléfono en C#

Una capacidad es un servicio: un contrato en el vocabulario, una declaración como
`builder.Capabilities.UseCamera("why")` que el SDK escribe en el Info.plist y en el manifest de
Android, una realización por shell, y `null` donde un host no la tiene
([Capacidades](Capabilities-es)). Ese modelo está en su sitio; lo que queda por delante es el resto de
lo que ofrece un teléfono. Medido contra lo que las plataformas ofrecen hoy a quien programa (355
capacidades en iOS 26 y 27, y 323 en Android 16 y 17 con Jetpack y los servicios de Play, 129 de
ellas de IA), la mitad de iOS y el 60% de Android ya están enlazados por los workloads de .NET y solo
necesitan un contrato.

- **Los contratos que no necesitan puente**: un enlace https de la propia aplicación que la abre en
  los teléfonos, compartir, las notificaciones, un selector de documentos, la información de
  dispositivo y de energía, la cámara completa, los códigos de barras, las caras y el texto, guardar
  en la galería, los contactos, el sonido, los otros sensores y la háptica. Cuatro declaraciones que
  escriben un permiso que todavía ninguna API usa vuelven con la API que las usa. Ya salieron de este
  grupo: la cámara en Android (0.2.0-preview.62), un enlace al esquema propio de la aplicación que la
  abre en los teléfonos (0.2.0-preview.63), y un teléfono que abre un enlace (0.2.0-preview.64).
- **El puente**: conectores en Swift que el SDK compila en un framework, y conectores en Kotlin en un
  `.aar`, los dos entregados dentro de los propios paquetes del SDK. Tu máquina no necesita nada
  nuevo, y nada viene de MAUI.
- **IA y agentes en el dispositivo**: un contrato sobre los Foundation Models de Apple y Gemini Nano;
  habla, traducción y herramientas de texto; App Intents y AppFunctions desde una declaración en C#;
  superficies de pantalla de inicio y de bloqueo, Live Activities y Live Updates alimentadas desde C#.
- **Mantenimiento**: llegar a la API 37 de Android 17 desde .NET 10, cada capacidad ejecutada en
  dispositivos físicos, y el catálogo de la plataforma refrescado después de cada WWDC y Google I/O.
- **Valla, con la razón**: lo que el sistema dibuja en otro proceso (WidgetKit, la Dynamic Island,
  Glance) y lo que existe solo en tiempo de compilación (App Intents, `@Generable`, KSP, Compose) no
  puede ejecutar C#; el plan nombra la ruta de cada uno.

## Track F: factores de forma (tableta, reloj, TV)

Un factor de forma no es un segundo proyecto aquí: el mismo C# ya corre en macOS, iOS y Android desde
un solo `equantic-native`. Lo que difiere es el SHELL a un ancho dado, y lo que un dispositivo puede
hacer y un teléfono no.

**La tableta ya funciona.** `WindowSizeClass` (Compact <600dp, Medium 600-839, Expanded ≥840) y
`AdaptiveNode` están realizados en los dos destinos, y `NavigationRail` completó el vocabulario: una
lista de `NavItem`, una barra bajo un teléfono y un raíl por el borde inicial de una tableta;
`ListDetail` es el patrón de dos paneles como componente (el primero adaptativo del catálogo).

- **Shells prefabricados en las plantillas, entregados**: `dotnet new equantic-native --shell blank|tabs|drawer|
  list-detail` (y `--shell blank|topnav|dashboard` en la plantilla web), un parámetro de ELECCIÓN en
  las dos plantillas existentes en lugar de una plantilla por forma; cada forma es adaptativa.
- **Wear OS**: área segura redonda, una clase de tamaño por debajo de Compact (un reloj tiene unos
  200dp), entrada rotatoria desde la corona o el bisel, swipe para descartar. Valla: los Tiles y las
  Complications no son Activities, así que el write-once cubre la aplicación del reloj y no el tile.
- **Android TV**: la pieza central, la navegación de foco con las flechas, existe desde la pasada del
  teclado; lo que falta es el manifest de leanback, un área segura contra el overscan, la escala
  tipográfica de 10 pies y un anillo de foco legible a tres metros.
- **Fuera de alcance, con la razón**: Android Auto y AAOS hacen que la aplicación ensamble las
  plantillas aprobadas de Google en lugar de dibujar lo que quiere, lo contrario de este motor. La XR
  está en el mismo estante.

## Track W: Photon en el escritorio

Las vallas entre el Photon de hoy y una plataforma de **aplicaciones de escritorio** entregable, cada
una verificada en el código: ningún path arbitrario en el motor (solo comandos SDF y de textura,
`FillAnnularSector` entre ellos desde la 0.2.0-preview.45), una superficie de shell de escritorio
apenas empezada (diálogos de archivo, deep links y el workspace en macOS; menús, bandeja y
notificaciones por delante), y una ventana por proceso. Dos vallas del primer barrido ya cayeron: el
`IClock` periódico tiene un reloj de frames al lado (`IFrameTicker`, 0.2.0-preview.46), y el
hit-testing ya no es solo rectangular (un nodo de dibujo recibe el puntero en sus propias coordenadas
desde la 0.2.0-preview.46, y las formas de un dibujo se pulsan donde se pintan desde la
0.2.0-preview.66).

Lo que encoge el trabajo, encontrado en el mismo barrido: un canal de tiempo determinista ya corre a
través del layout nativo (`TransitionClock`), el driver de 120 Hz y los degradados radiales de dos
paradas existen, y la toolchain de shaders se resuelve sola, y la primera forma del motor, el sector
anular, está HECHA: un SDF exacto con paridad Reference↔Metal↔Vulkan, probada con un consumidor en un
sunburst real de 5,38 millones de archivos.

Siete workstreams: las formas del motor (el sector salió; la decisión entre polígono y textura espera
el benchmark de blobs del consumidor), el reloj de frames + la animación + un dispatcher de UI (salió
en la 0.2.0-preview.46), un nodo de dibujo personalizado con eventos de puntero en coordenadas locales
(salió en la 0.2.0-preview.46), la superficie de shell de macOS, el empaquetado real (entregado: una identidad de firma, entitlements, notarización, bundles a
partir del publish y un DMG; pendiente: un bundle notarizado producido de verdad, que necesita un
Developer ID, y el updater mínimo; vea [Photon](Photon-es)), el ciclo de desarrollo (ejecuciones en
simulador y emulador con un comando, perfiles de IDE, redespliegue al guardar), y los shells más allá
de macOS: Windows tiene su primera porción (una ventana real con DPI por monitor, Vulkan o el backend
Reference, DirectWrite, Direct2D y WIC), y Linux queda después de M5. Nacido de una migración de
aplicación real (un producto de escritorio en Electron), y cada pieza es genérica: el primer
consumidor compila contra el SDK desde paquetes LOCALES (vea [Flujo de build](BuildFlow-es)) y renderiza
byte a byte igual desde los paquetes y desde el código.

Plan completo: `docs/DESKTOP-PLAN.md` en el repositorio principal.

## Track M: renderizado de email

Escribe un email en C# con los mismos componentes con los que se escribe una página, y recibe HTML
que un cliente de email va a renderizar de verdad. El email es un **tercer realizador** al lado de la
web y de Photon: un destino cuyo motor es simplemente muy restrictivo, lo que tiene la misma forma
arquitectónica que un destino sin DOM.

**Entregado en la 0.2.0-preview.45**: `eQuantic.UI.Email`, con tablas anidadas y celdas espaciadoras
para los gaps, estilos inline, colores literales, una guarda de URL absoluta, una casca de 600px, un
gemelo en texto puro desde el mismo árbol, y rechazos en tiempo de build para todo lo que un email no
puede hacer. Por delante: la matriz de clientes reales (un ejemplo generado contra Gmail, Outlook y
Apple Mail) y los pins de HTML una vez que la salida se asiente. El diseño y las vallas están en
**[Renderizado de email](EmailRealizer-es)**.

## Track I: inteligencia del editor (`CodeEditor`)

El framework entrega un editor de código de verdad (modelo de documento, selección, historial,
resaltado, emparejado de llaves, buscar, subrayados ondulados), y la mitad de inteligencia que le
faltaba ya salió, sobre la pieza que la hizo posible: Roslyn responde completados **semánticos**
sobre la misma compilación que construye la página (probado en el
[playground](https://ui.equantic.tech/playground), que compila el C# de quien lo visita con el eqc de
verdad) (`context.` ofrece `Theme`; `Col` ofrece `Column`, porque la superficie de `using static` es
parte de esa compilación).

- **I1, el modelo de completado, e I2, las teclas y la lista**: salieron en la 0.2.0-preview.61. El
  editor completa mientras se escribe una palabra, y las flechas, Tab, Enter y Escape recorren,
  aceptan y cierran la lista.
- **I3, ayuda de firma**: salió en la 0.2.0-preview.66, el editor ayudando con la llamada que se está
  escribiendo.

El problema real era la latencia, no los completados, y el editor la resuelve: pregunta a sus
proveedores una vez cuando empieza una palabra, filtra lo que respondieron en cada pulsación y
descarta una respuesta tardía. Los diagnósticos en vivo, los subrayados mientras escribes, salieron
en la 0.2.0-preview.65.

## Track E: la extensión "eQuantic UI" de VS Code

Un editor visual de primera parte sobre el propio SDK: vista previa de la pantalla en vivo (el
realizador web DE VERDAD en un webview), clic para seleccionar en el visor, un panel de propiedades
que edita el código C# a través de rewrites de Roslyn, hasta la edición visual completa. Hitos de E1
(vista previa en vivo) a E4 (edición completa).

**Corrección (2026-08-14): los source maps V3 no podían llevar la selección.** Todo el cuerpo de
`Build` se emitía entonces a través de una única llamada, así que la posición más fina que un mapa
podía nombrar era el inicio del método, y un módulo ya entregado tenía una línea de 942 caracteres.
Los mapas ahora son por instrucción, y la decisión se mantiene: la identidad viene de un
`VisualNode.Origin` neutral respecto al destino, estampado por una emisión en modo diseño, que es
exacta donde un mapa es correlacionado, y que la vía nativa hereda gratis.

E1 (vista previa en vivo del **buffer sin guardar**), E2 (clic para seleccionar y salto al código), E3
(el panel de propiedades) y la mitad estructural de E4 (insertar, mover, quitar) ya aterrizaron. Vea
[Editor visual](VisualEditor-es).

## Directivas permanentes

- **Cero dependencias de terceros** siempre que la plataforma provea la capacidad (frameworks del sistema, toolchains embebidas, el modelo de Bun y slangc).
- **Fallar ruidosamente**: todo lo que el SDK no puede realizar fielmente es un error de build, nunca una divergencia silenciosa.
- **Todo fijado**: la conformidad de forma diferencial, los estilos por cross-pins idénticos byte a byte, los píxeles por goldens, la hidratación por identidad de clase (e2e).
