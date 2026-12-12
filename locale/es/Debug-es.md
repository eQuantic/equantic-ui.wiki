# Depuración y herramientas de desarrollo

> 🌐 Esta página en: [English](Debug) · [Português](Debug-pt-BR) · **Español** · [Français](Debug-fr) · [Deutsch](Debug-de)

eQuantic.UI provee herramientas de depuración profesionales similares a las de Next.js, con funciones solo de desarrollo que te ayudan a identificar y arreglar problemas rápido.

## 🔍 Detección del modo de desarrollo

El framework detecta el entorno automáticamente usando `IWebHostEnvironment.IsDevelopment()` y lo expone al navegador por:

```javascript
window.__EQ_DEV__; // true in development, false in production
```

Todas las herramientas de desarrollo se cargan condicionalmente según esa bandera.

## 📝 Sistema de logger

El logger provee un registro consistente y con prefijo que solo sale en modo de desarrollo. Es del propio runtime (`src/utils/logger.ts`): el runtime no lo exporta, así que sirve al código dentro del runtime, no a una aplicación.

### Uso

```typescript
import { logger } from "./utils/logger";   // dentro del código del propio runtime

// Solo en desarrollo (silenciado en producción)
logger.debug("Component state:", state);
logger.info("API call completed");

// Siempre registra (incluso en producción)
logger.warn("Deprecated API used");
logger.error("Failed to load data:", error);
```

### Niveles de registro

| Método    | Salida        | Producción  | Prefijo         |
| --------- | ------------- | ----------- | --------------- |
| `debug()` | Console debug | ❌ Silenciado | `[eQuantic.UI]` |
| `info()`  | Console info  | ❌ Silenciado | `[eQuantic.UI]` |
| `warn()`  | Console warn  | ✅ Siempre   | `[eQuantic.UI]` |
| `error()` | Console error | ✅ Siempre   | `[eQuantic.UI]` |

### Filtrar los registros

En las DevTools del navegador, puedes filtrar por el prefijo:

```
[eQuantic.UI]
```

### Implementación

El logger está implementado en `src/eQuantic.UI.Runtime/src/utils/logger.ts`:

```typescript
const isDev = typeof window !== "undefined" && window.__EQ_DEV__;

export const logger = {
  debug(...args: any[]) {
    if (isDev) console.debug("[eQuantic.UI]", ...args);
  },

  info(...args: any[]) {
    if (isDev) console.info("[eQuantic.UI]", ...args);
  },

  warn(...args: any[]) {
    console.warn("[eQuantic.UI]", ...args);
  },

  error(...args: any[]) {
    console.error("[eQuantic.UI]", ...args);
  },
};
```

## 🚨 Superposición de errores

En Development, una excepción que nada captura abre una superposición a pantalla completa en el
navegador, en el único lenguaje en que se escribió la app: cada frame de su pila de llamadas es C#, o
se nombra como del SDK (*Desde 0.2.0-preview.66*).

### Qué muestra

- **El título dice qué se lanzó**: una excepción que nada capturó es un **Unhandled Runtime Error**,
  y una que un método asíncrono lanzó sin que nada la esperara lo dice bajo el mensaje.
- **Un frame de tu app es su C#**: el archivo y la línea a los que lleva el mapa de su módulo, con el
  C# alrededor del primero como contexto del código. Un módulo construido sin mapa (una configuración
  que no es Debug, o `EQuanticSourceMaps` en `none`) se nombra por su tipo C#, sin línea.
- **Un frame dentro del SDK se nombra como del SDK**: por el archivo y la línea del C# del propio SDK
  donde el C# del SDK se transpiló a su runtime (`eQuantic.UI.Sheet/Editing/SheetController.cs:412`),
  y por el módulo del runtime en lo demás (`eQuantic.UI runtime › shared/lowering`). Esos frames se
  ven atenuados y llevan la etiqueta `eQuantic.UI`.
- **Un frame de un script que la página no escribió** (una extensión del navegador, un gestor de
  etiquetas) se nombra por su host y lleva la etiqueta *outside the app*.
- **Ningún frame se muestra como JavaScript**: la pila de llamadas aparece cuando sus frames ya tienen
  nombre, y un mapa que no se puede leer deja el frame nombrado por su dueño, nunca en una posición de
  un script.

### Cuando la falla es del SDK

Cuando el frame que lanzó el error es del SDK, la superposición lo dice sobre la pila de llamadas:

- Sin ningún frame de tu app en la pila, la falla es del SDK, no de tu app.
- Con uno, la superposición lo nombra (`your code at Pages/Home.cs:12`) como la llamada que revisar
  primero: un miembro del SDK que recibe algo que no puede aceptar lanza dentro del SDK. Si esa llamada
  es correcta, la falla es del SDK.

En ambos casos ofrece **Copy report** y **Open an issue**. El informe contiene el mensaje, la versión
del SDK, la ruta de la página (sin su query), el navegador y cada frame como la superposición lo
nombra: pégalo en la issue.

### Cuándo se abre

- Solo en Development (`ASPNETCORE_ENVIRONMENT=Development`): una página servida en cualquier otro
  entorno nunca la instala.
- Para una excepción que nada capturó, y para una que un método asíncrono lanzó sin que nada la
  esperara.
- No para el aviso `ResizeObserver loop completed with undelivered notifications` del navegador, que
  un cambio de tamaño de la ventana puede lanzar y que no es falla de la app ni del SDK.

`Esc` o **Dismiss** la cierran, y el siguiente error la abre de nuevo.

### Qué lo hace posible

El runtime del SDK lleva un mapa propio, escrito cuando se empaqueta el runtime: lo que el SDK
transpiló de su C# lleva a ese C#, y el resto al módulo del runtime. Nombra los archivos del SDK por su
lugar en el árbol de fuentes del SDK, no lleva el texto de ninguno, y el servidor lo responde en
`/_equantic/runtime.js.map` solo en Development. Los módulos de tu app los mapea tu propio build, como
describe [Mapas de fuente](#mapas-de-fuente) más abajo.

## 🛠️ Depurar componentes

### DevTools del navegador

Una compilación en Debug escribe un mapa de fuente al lado de cada módulo, enlazado desde él y
llevando el C# del que el módulo vino, así que el depurador del navegador muestra el C# mismo.

**Chrome DevTools:**

1. Abre las DevTools (F12)
2. Ve a la pestaña **Sources**
3. Encuentra el archivo de C# en el árbol, nombrado por su ruta dentro del proyecto (`Pages/Home.cs`), nunca por la de la máquina de compilación
4. Pon puntos de ruptura directamente en la fuente de C#
5. Inspecciona el estado, las props y las variables locales

### Mapas de fuente

Lo que lleva el mapa de un módulo es la propiedad `EQuanticSourceMaps`, y su valor por defecto sigue
a la configuración:

| `EQuanticSourceMaps` | Por defecto en | Qué escribe la compilación |
| --- | --- | --- |
| `full` | Debug | un mapa al lado de cada módulo, enlazado desde él, con el C# dentro, para el depurador del navegador |
| `external` | (hay que pedirlo) | un mapa sin el C# y sin el enlace, para un reportador de errores que sube los mapas él mismo; se conserva el `debugId` de bun |
| `none` | toda otra configuración | ningún mapa, y ningún enlace |

Un mapa con el C# dentro es la fuente del componente, el cuerpo de un `[ServerAction]` incluido, y la
carpeta de salida es una raíz web: por eso solo Debug escribe uno. Lo que sea que diga la propiedad,
una publicación no toma ningún mapa de la salida del compilador. Para conservar mapas en una
compilación desplegada, escríbelos sin el C#:

```xml
<PropertyGroup Condition="'$(Configuration)' == 'Release'">
  <EQuanticSourceMaps>external</EQuanticSourceMaps>
</PropertyGroup>
```

eqc compone cada mapa él mismo, en C#, sin nada instalado: bun mapea el JavaScript al TypeScript que
eqc escribió, el propio mapa V3 de eqc lleva de ese TypeScript al C#, y los dos se vuelven un mapa
desde el JavaScript que el navegador ejecuta hasta el C#. Sus fuentes se nombran relativas al mapa y
dentro del proyecto, así que un depurador muestra la ruta propia del proyecto; un archivo de fuera del
proyecto (las fuentes de un paquete en la caché de NuGet) se nombra solo por su nombre de archivo. Un
módulo escrito desde más de un archivo nombra cada uno, con su propio C#: una clase que toma el
default que una interfaz provee lleva las líneas del default al archivo de la interfaz, donde el
depurador las muestra (*Desde 0.2.0-preview.60*). Un mapa es JSON sea lo que sea que el C# contenga,
un avance de página o cualquier otro control en un comentario incluido (*Desde 0.2.0-preview.60*). Un
mapa `full`, acortado:

```json
{
  "version": 3,
  "sources": ["../../Pages/Home.cs"],
  "sourcesContent": ["…the C# of Pages/Home.cs…"],
  "mappings": "AAAA;AACA;..."
}
```

Cada sentencia tiene un segmento propio (*Desde 0.2.0-preview.58*): un marco o un punto de ruptura
aterriza en la sentencia de C# que lanzó o en la que se puso, no en la primera línea de su método. Una
línea que el compilador escribe por sí mismo pertenece a la sentencia que la produjo: el `else if` de
un switch de patrones mapea a su `case`, el dispose de un `using` al `using`, la condición de un `do` a
sí misma, y las sentencias de una función local y la expresión de un miembro con cuerpo de expresión a
sus propias líneas. El bloque de una lambda mapea sentencia por sentencia también (*Desde
0.2.0-preview.60*), y lo que sigue al bloque en su línea de cierre mapea otra vez a la sentencia. Eso
vale para una lambda pasada a un método de instancia o estático propio de la app, a un método propio
de una lista (`ForEach`, `Find`, `Exists`…) o a `Where`, `Select`, `Any`, `All`, `Aggregate` y los
demás operadores de LINQ escritos como una sola forma, para una en una expresión de colección
(`children: [ … ]`), y para una guardada por una variable local, una función local o un `delegate`; y,
desde la misma versión, para una dentro de un miembro con cuerpo de expresión, una creación de objeto,
un inicializador de objeto o de colección o un objeto anónimo. Toda sentencia de un cuerpo con un
parámetro `out` o `ref` mapea también a su propia línea. Ese cuerpo corre dentro de una flecha que el
compilador añade, así que una pila leída en el navegador tiene un marco más que la de .NET entre el
lanzamiento y quien llamó. En otros lugares el bloque de una lambda mapea, por ahora, a la sentencia
que lo contiene: pasada a un método de extensión, a un delegado o por `?.`, dada a `First`, `Count`,
`Sum`, `OrderBy`, `GroupBy` y los demás operadores con traducción propia.

Esto te permite:

- Poner puntos de ruptura en el código de C#
- Recorrer paso a paso la lógica de C#
- Inspeccionar los nombres de variables de C#
- Ver los números de línea originales en las trazas de pila

### Inspección de componentes

En Development, el app shell pone tres helpers en `window.__EQ_DEBUG`; una página servida en
cualquier otro entorno no tiene ninguno:

```typescript
// En la consola del navegador
window.__EQ_DEBUG.getState();  // window.__INITIAL_STATE__: los campos que rellenó el servidor, un mapa por componente
window.__EQ_DEBUG.getConfig(); // window.__EQ_CONFIG: la configuración que el servidor entregó a la página
window.__EQ_DEBUG.reload();    // recarga la página
```

`getState()` responde `undefined` en una página para la que el servidor no rellenó nada. Ningún elemento
lleva de vuelta a su componente, así que el estado y las props vivos de un componente se leen donde se
detiene el depurador: pon un punto de ruptura en su C#, como describe [DevTools del navegador](#devtools-del-navegador) más arriba.

### Lo que hizo la primera carga con el HTML del servidor

*Desde **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="__EQ_HYDRATION__" src="src/eQuantic.UI.Sdk/Resources" -->

Cuando una página está en pantalla, el runtime escribe en `window.__EQ_HYDRATION__` lo que hizo su
primera carga con el HTML que envió el servidor. Léelo en la consola del navegador cuando una página
se ve bien al servirse y mal un instante después:

```js
window.__EQ_HYDRATION__
// { page: "Catalogue", routed: "Catalogue", hydrated: false,
//   drewOver: ["the client's tree did not match the server's markup"], warnings: [],
//   differences: [{ kind: "text", where: "main > p:nth-child(2)", server: "3 items", client: "4 items" }] }
```

- `page` es la página que dibujó el servidor, y `routed` la que eligió el router para la URL. Dos
  nombres distintos significan que el servidor y el navegador no coinciden en la ruta.
- `hydrated` es true cuando el navegador adoptó el HTML del servidor, y false cuando dibujó la página
  encima. `drewOver` dice por qué.
- `differences` señala cada lugar donde el árbol del cliente y el HTML del servidor dijeron cosas
  distintas: un texto, un atributo, o un elemento que solo escribió el servidor, con la ruta hasta él.

Nada en el runtime vuelve a leer el registro. [`HydrationAssert`](Testing-es#una-página-que-se-hidrata) lo lee en la prueba de una
página, y falla con las mismas diferencias.

## 🧪 Pruebas y depuración

### Pruebas de integración con Playwright

Para depurar problemas de renderizado de SSR frente a CSR:

```typescript
test("SSR matches CSR", async ({ page }) => {
  // Obtener el HTML del SSR
  const ssrResponse = await page.goto("http://localhost:5000");
  const ssrHtml = await ssrResponse.text();

  // Esperar la hidratación del CSR
  await page.waitForLoadState("networkidle");
  const csrHtml = await page.content();

  // Comparar
  expect(normalizeHtml(ssrHtml)).toBe(normalizeHtml(csrHtml));
});
```

### Depuración del lado del servidor

Depura el código de C# normalmente con Visual Studio o VS Code:

1. Pon puntos de ruptura en los archivos `.cs`
2. Ejecuta con el depurador adjunto: `dotnet run`
3. Los puntos de ruptura se alcanzan durante:
   - El renderizado del lado del servidor (SSR)
   - Las invocaciones de Server Actions
   - La compilación de componentes

### Depuración de red

Monitorea las Server Actions en las DevTools del navegador:

1. Abre la pestaña **Network**
2. Filtra por `_equantic/actions`
3. Inspecciona:
   - La carga de la petición (nombre del método, argumentos)
   - Los datos de la respuesta
   - La información de tiempos
   - Los errores (con trazas de pila)

### Depuración del proveedor de activos

Al usar `IRequireAssets`, verifica que las dependencias se inyectan correctamente:

1.  **Inspecciona la fuente**: abre «Ver código fuente de la página» en el navegador y busca las etiquetas de script y de estilo.
2.  **Pestaña Network**: comprueba si las URL externas (p. ej. las CDN) se cargan bien (Status 200).
3.  **Deduplicación**: verifica que varios componentes no inyectaron el mismo script dos veces.
4.  **Orden**: las hojas de estilo deben aparecer antes de los scripts para un renderizado correcto.

### Activos del renderizado del lado del servidor (SSR)

Si faltan activos en el HTML inicial:

1.  Verifica que el componente implementa `IRequireAssets`.
2.  Asegúrate de que `AddUI()` se llama en `Program.cs`.
3.  Comprueba si el `AssetCollection` está reuniendo correctamente los activos durante la pasada de renderizado.

## 📊 Depuración de rendimiento

### Rendimiento en tiempo de ejecución

El runtime no registra métricas de rendimiento propias, ni en Development ni en ningún otro entorno:
no hay interruptor que activar ni tabla que leer. Perfila una página con las herramientas del propio
navegador, como el panel **Performance** de Chrome DevTools.

### Rendimiento de la compilación

Monitorea los tiempos de compilación:

```bash
dotnet build -v:detailed
```

Busca:

- La duración del target `CompileEQuanticUI`
- El número de componentes compilados
- El tiempo de generación de TypeScript
- El tiempo de empaquetado de Bun

## 🔧 Problemas comunes

### runtime.js no se carga

**Síntoma**: `boot()` nunca se ejecuta, `GET /_equantic/runtime.js` devuelve 404

**Solución**: al navegador le responde el Server, no el archivo en `wwwroot/_equantic/`: `app.MapUI()` mapea `/_equantic/runtime.js` al bundle que el ensamblado **eQuantic.UI.Server** incrusta. Un 404 viene o de ese endpoint, cuya respuesta nombra entonces los recursos que el ensamblado sí lleva, o de ningún endpoint en absoluto, así que comprueba que `app.MapUI()` se ejecuta. La copia propia de la compilación, `wwwroot/_equantic/runtime.js`, son los mismos bytes para las herramientas que cargan los módulos fuera de un servidor; el target `CopyEQuanticRuntime` la toma del paquete Server, y la compilación falla con «the served runtime was not found» cuando no puede (ver [Arquitectura de paquetes](PackageArchitecture))

```bash
# The copy comes from the Server package (not the SDK's)
ls ~/.nuget/packages/equantic.ui.server/<version>/tools/runtime/

# Force rebuild
dotnet clean
dotnet build -v:n
```

### Faltan los tokens del tema en el CSR

**Síntoma**: el HTML renderizado en el servidor tiene tema, pero el renderizado del lado del cliente no

**Causa raíz**: el blob del puente de tema no se adoptó al arrancar

**Solución**:

1. Verifica que runtime.js se carga antes de los scripts de los componentes
2. Busca en la consola del navegador `[eQuantic.UI] Boot process started`
3. Inspecciona `window.__EQ_THEME__` en la consola, debería contener el tema serializado

### Los mapas de fuente no funcionan

**Síntoma**: no se puede depurar el código de C# original en las DevTools del navegador

**Solución**:

1. Compila en Debug, o pon `EQuanticSourceMaps` en `full`: una compilación en cualquier otra configuración no escribe mapa, y un mapa `external` no está enlazado desde su módulo, así que el navegador no lo encuentra por sí solo
2. Comprueba que los archivos `.map` existen en `wwwroot/_equantic/`
3. Activa los mapas de fuente en los ajustes de las DevTools del navegador
4. Limpia la caché del navegador y recompila
5. Un marco que se detiene en el intermedio de TypeScript (`obj/eQuantic/ts/…`) viene de un mapa que eqc no pudo componer, y eqc reporta cada uno en el registro de la compilación («… leads to the TypeScript only»)

### La superposición de errores no aparece

**Síntoma**: una excepción llega a la consola del navegador, pero no se abre ninguna superposición

**Comprobaciones**:

1. ¿La app corre en Development? La página registra `[eQuantic.UI] Running in DEVELOPMENT mode` en la consola cuando es así.
2. ¿Es el aviso `ResizeObserver loop` del navegador? La superposición lo ignora a propósito: no es un error de la app ni del SDK.
3. La pila de llamadas nombra tus módulos pero ninguna línea de C#: construye en Debug, o pon `EQuanticSourceMaps` en `full`.

## 🎯 Buenas prácticas

### Flujo de trabajo de desarrollo

1. **Usa el logger con generosidad**: añade registros de depuración durante el desarrollo, son gratis en producción
2. **Prueba los dos modos**: prueba siempre con los entornos `Development` y `Production`
3. **Monitorea la red**: mantén abierta la pestaña Network de las DevTools para atrapar Server Actions que fallan
4. **Los mapas de fuente vienen con Debug**: una compilación en Debug los escribe (`EQuanticSourceMaps` es `full` ahí), así que no hay nada que activar
5. **Usa la superposición de errores**: no suprimas los errores, deja que la superposición los muestre

### Depuración en producción

Para problemas en producción:

1. **Registros del servidor**: revisa los registros de ASP.NET Core en busca de errores de Server Actions
2. **Consola del navegador**: solo aparecen los registros `warn` y `error`
3. **Sentry/AppInsights**: integra servicios de seguimiento de errores
4. **Mapas de fuente**: una publicación no entrega ninguno. Compila con `EQuanticSourceMaps=external` y sube los mapas que escribe en `wwwroot/_equantic/` a tu rastreador de errores; nunca sirvas un mapa `full` desde una raíz web, ya que es la fuente del componente

### Lista de comprobación de depuración

Antes de reportar problemas:

- [ ] Revisa la consola del navegador en busca de errores
- [ ] Verifica que `window.__EQ_DEV__` es true (desarrollo) o false (producción)
- [ ] Confirma que runtime.js se carga (pestaña Network)
- [ ] Revisa el blob del puente de tema (`window.__EQ_THEME__`)
- [ ] Prueba con la caché del navegador desactivada
- [ ] Prueba en modo incógnito o privado
- [ ] Compara el HTML del SSR con el del CSR
- [ ] Revisa la salida de MSBuild en busca de advertencias
- [ ] Verifica que los paquetes de NuGet están en las versiones correctas

## 📚 Documentación relacionada

- [Arquitectura del runtime](Runtime): entender el sistema del runtime
- [Flujo de compilación](BuildFlow): cómo funcionan la compilación y el empaquetado
- [Rendimiento](Performance): técnicas de optimización
