# Runtime (TypeScript)

> 🌐 Esta página en: [English](Runtime) · [Português](Runtime-pt-BR) · **Español** · [Français](Runtime-fr) · [Deutsch](Runtime-de)

El **Runtime de eQuantic.UI** es la biblioteca que da vida a la aplicación en el navegador. Es responsable de transformar el árbol virtual que genera el código compilado en elementos del DOM reales y de reaccionar a los cambios de estado.

## 📦 Distribución del runtime

El runtime es un conjunto de módulos, construido en un solo bundle y servido junto:

- **El núcleo**, `runtime.js` y los chunks que importa estáticamente, que toda página carga primero: el reconciliador de DOM virtual y el ciclo de vida de los componentes, el estado reactivo, el seguimiento de eventos con WeakMap, el puente de Server Actions (RPC entre cliente y servidor) y el service provider (inyección de dependencias).
- **La biblioteca de componentes**: cada componente, y cada motor detrás de uno (el del editor de código, el de la hoja de cálculo, el de las máscaras), es un módulo del mismo conjunto, que una página descarga donde su grafo de módulos lo alcanza, y nunca fuera de ahí.
- **Las herramientas de desarrollo**: el logger y la superposición de errores, en una segunda entrada, `runtime.dev.js`, que importa los mismos chunks del núcleo y que el import map del servidor nombra en Development y con hot reload, así que una página de producción no carga ninguna de ellas.

El tamaño del núcleo es un presupuesto que `ServedRuntimeBudgetTests` hace cumplir (vea [Flujo de build](BuildFlow-es)); lo que midió en cada paso desde 0.2.0-preview.80, y lo que descarga cada página, está en [Rendimiento](Performance-es).

### Empaquetado y despliegue

*Desde **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="runtime.modules.json" src="src/eQuantic.UI.Server" -->

El runtime viaja dentro del paquete que lo sirve, **eQuantic.UI.Server**: el Server incrusta el conjunto y lo responde
en `/_equantic/runtime/<set hash>/`, donde el import map de la página nombra el núcleo como `@equantic/runtime`, y lleva
los mismos archivos en `tools/runtime/`, con `runtime.modules.json`, el manifiesto que dice qué módulo exporta cada
nombre. El SDK copia esa carpeta al `wwwroot/_equantic/runtime/` de la app durante el build (el target MSBuild
`EqCopyRuntime`) para las herramientas que cargan los módulos de una app fuera de un servidor, como la vista previa
de VS Code; una app en ejecución siempre recibe el conjunto incrustado.

**Flujo de build:**

```text
Fuente TypeScript (src/eQuantic.UI.Runtime/src) + boot.ts y boot.dev.ts (src/eQuantic.UI.Sdk/Resources)
    ↓ target BundleRuntime de eQuantic.UI.Server: eqc runtime-set, un build del bun incrustado con --splitting, antes de cada build
src/eQuantic.UI.Server/wwwroot/runtime/ (el conjunto: runtime.js, runtime.dev.js, los módulos de los componentes, sus chunks, runtime.modules.json; su único escritor)
    ├─ incrustado en eQuantic.UI.Server.dll → servido en /_equantic/runtime/<set hash>/
    ↓ target CollectServedRuntime, al empaquetar
eQuantic.UI.Server.nupkg/tools/runtime/
    ↓ el SDK lo resuelve vía $(PkgeQuantic_UI_Server)
    ↓ target MSBuild EqCopyRuntime
wwwroot/_equantic/runtime/ del consumidor (los mismos archivos)
```

**Beneficios de la arquitectura:**

- ✅ **Un solo escritor**: el conjunto se escribe una vez, por el paquete que lo sirve; el SDK solo lo referencia
- ✅ **La copia es el runtime servido**: lo que una app encuentra en `wwwroot/_equantic/runtime/` es, byte a byte, lo que el servidor responde en `/_equantic/runtime/<set hash>/`
- ✅ **Sin duplicación**: una copia de cada módulo, así que cada módulo tiene un solo estado
- ✅ **Cero dependencias**: quien lo consume recibe el runtime automáticamente, sin Node.js ni npm

## ⏱️ Cuándo llega un cambio de estado a la pantalla

Un `SetState` marca lo que cambia y pide un render, y el render se ejecuta cuando termina la tarea que lo pidió, en el
punto de control de microtareas de esa tarea: después de que el manejador del evento haya vuelto y antes de que el
navegador calcule el diseño o pinte nada. Así el fotograma que sigue a un clic, una pulsación de tecla o la respuesta de
una server action ya muestra su resultado, como Flutter construye en el fotograma para el que se hizo la marca y Blazor
renderiza dentro del evento.

- **Un render por tarea.** Todos los `SetState` de un manejador, y de los manejadores que alcanza un evento, se dibujan
  con un solo render.
- **Un render pedido durante un render espera al siguiente fotograma.** Un `SetState` dentro de un `Build` se dibuja en
  el siguiente fotograma de animación. Una tarea ejecuta como mucho ocho renders, y el siguiente espera un fotograma,
  así que un build que vuelve a pedir después de cada escritura va al ritmo de los fotogramas y nunca bloquea la página.
- **Una pestaña oculta sigue renderizando.** Un render que espera un fotograma también espera un temporizador, porque
  una pestaña en segundo plano no recibe fotogramas, y lo que aún espera se dibuja en cuanto la pestaña vuelve a
  mostrarse.

## 🔄 El reconciliador

A diferencia de los frameworks que recrean el DOM entero, el `Reconciler` de eQuantic.UI compara la página actual con la nueva versión deseada y aplica solo los cambios mínimos necesarios.

### Algoritmo de diffing:

1. **Comparación de tipo**: si un nodo cambió de etiqueta (por ejemplo, de `div` a `span`), se reemplaza por completo.
2. **Actualización de atributos**: solo los atributos modificados se cambian en el DOM.
3. **Gestión de hijos**: el reconciliador recorre recursivamente la lista de hijos.

## 🗝️ Identidad por clave

El reconciliador soporta el **Keyed Diffing** a través de la propiedad `key`.

- Si dos nodos en posiciones distintas tienen la misma clave, el framework entiende que el elemento se movió, y preserva el estado interno del navegador (como la posición del cursor en un campo o el estado del scroll).

### Un elemento movido conserva el foco

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="function moveKept" src="src/eQuantic.UI.Runtime" -->

Un elemento que el reconciliador mueve conserva el foco: se mueve con `moveBefore` donde el navegador lo tiene y, en
los demás casos, el foco vuelve al elemento que lo tenía, sin desplazar. Un ítem con clave en el que estaba la persona
sigue enfocado cuando una reconstrucción reordena su lista. (#2500)

## 🧠 Gestión de eventos y de memoria

Para prevenir fugas de memoria, el runtime usa un sistema de seguimiento de eventos basado en **WeakMap**.

### Ventajas de WeakMap:

- Los listeners de eventos se mapean directamente al `HTMLElement`.
- Cuando un elemento se retira del DOM y no quedan más referencias a él, el recolector de basura del navegador puede limpiar automáticamente los metadatos del evento, lo que asegura que el consumo de memoria de la aplicación se mantenga estable incluso en sesiones largas.

## 🎯 Dos contratos de eventos que vale conocer

*Desde **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol="EVENT_NAME_EXCEPTIONS" src="src/eQuantic.UI.Runtime" -->

El espejo de `HtmlElement` baja las propiedades `on*` a nombres de eventos del DOM, con la grafía
propia del DOM allí donde pasarlo a minúsculas no basta: `OnDoubleClick` registra `dblclick` (la
única divergencia del `EventNameMap` de C#: un listener de `doubleclick` se engancha bien y no se
dispara nunca). Y fijar `OnSubmit` toma la PROPIEDAD del envío: el runtime llama a
`preventDefault()` antes de invocar, así que el envío con navegación propio del navegador nunca
corre, y el manejador valida y llama a una server action en su lugar. Un formulario que quiere el
envío nativo simplemente no fija ningún manejador. `click` conserva los valores por defecto del
navegador que siempre tuvo: un clic en una etiqueta debe seguir alternando su casilla.

## 🔒 Gestión del foco modal

*Desde **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol="commitFocusTraps" src="src/eQuantic.UI.Runtime" -->

Las capas de overlay modales llegan de los dos productores llevando `role="dialog"`, `aria-modal`,
`tabindex="-1"` y un marcador `data-eq-trap`. El controlador del cliente reconcilia las trampas
contra el DOM una vez que el render manager escribió lo que produjo una pasada del reconciliador, en la microtarea siguiente a la escritura: una capa que apareció registra a quien la invocó y toma el foco después del
siguiente frame (una capa que se desvanece desde `visibility:hidden` no es enfocable hasta que el
estilo aterriza); Tab y Shift+Tab circulan dentro, y una guarda de `focusin` recupera lo que se
escapa; una capa que dejó de estar marcada (retirada, cerrada manteniéndose montada, o reparentada
para su animación de salida) devuelve el foco a quien la invocó, o, cuando ese elemento ya no existe, al control que ahora ocupa su lugar entre los que Tab alcanza debajo de la capa (*Desde 0.2.0-preview.72*). Descubrir por marcador en lugar de
por ruta es lo que mantiene a los dos productores idénticos byte a byte.

Una capa dentro de un brazo adaptativo que la ventana oculta no retiene nada: el controlador pregunta a los gates
alrededor de una capa cuando llega el Tab o el foco, con las mismas condiciones de media que aplica el CSS de los
gates, y la capa más alta cuyos brazos están todos en pantalla se queda con el teclado. Un cajón dejado abierto en el
brazo compacto deja el teclado a la página cuando la ventana se ensancha, y lo recupera cuando su brazo vuelve a verse.

### El gestor de foco mueve el foco de una capa

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="takeEarlyOpener" src="src/eQuantic.UI.Runtime" -->

El controlador de arriba y su `commitFocusTraps` ya no existen. Después de cada escritura, el gestor de foco del navegador lee todas las capas `data-eq-trap` del documento, con si su brazo está en pantalla, y el `FocusManager` transpilado, el mismo que ejecuta Photon, dice qué control toma el foco y cuál lo recibe de vuelta. El foco entra en una capa en el frame siguiente a la escritura, para que la tecla que abrió un diálogo no pulse su primer control, y vuelve en la propia escritura. Una página que construye un `Overlay` tiene el módulo del gestor en su grafo precargado. Una capa en marcado que el lowering no escribió pide ese módulo al abrirse, y retiene el foco en sí misma hasta que llega.

## 💧 Hidratación (SSR)

El runtime soporta el proceso de "hidratación", en el que toma el control del HTML que el servidor ya renderizó (SSR). En lugar de destruir y recrear, el runtime solo engancha los listeners de eventos necesarios a los elementos existentes, lo que asegura una carga inicial instantánea.

## 🔧 Modo de desarrollo

El runtime detecta el entorno vía el flag `window.__EQ_DEV__` (que fija el servidor a partir de `IWebHostEnvironment.IsDevelopment()`).

### Funcionalidades solo de desarrollo

#### Sistema de logger (`utils/logger.ts`)

Sistema de logging profesional que solo emite en modo de desarrollo:

```typescript
import { logger } from './utils/logger';

logger.debug('Boot process started');  // Solo en desarrollo
logger.info('Component rendered');     // Solo en desarrollo
logger.warn('Deprecated API used');    // Siempre registra
logger.error('Failed to load data');   // Siempre registra
```

Todos los logs llevan el prefijo `[eQuantic.UI]` para filtrarlos con facilidad.

#### Overlay de errores (`dev/error-overlay.ts`)

Overlay de errores al estilo de Next.js que muestra los errores de runtime en una interfaz a pantalla completa (solo en desarrollo):

- **Captura automática**: errores no manejados y rechazos de promesas
- **Stack traces**: el contexto completo del error con información de la fuente
- **Soporte de teclado**: pulsa `Esc` para cerrar
- **UX limpia**: similar al overlay de errores de Next.js

El overlay de errores se importa y se activa automáticamente cuando `window.__EQ_DEV__ === true`.

### Modo de producción

En los builds de producción:

- `logger.debug()` y `logger.info()` quedan silenciados
- El overlay de errores nunca se carga
- Solo `logger.warn()` y `logger.error()` emiten a la consola
- Coste mínimo de runtime: un núcleo que toda página carga, cuyo tamaño gzip es un presupuesto que la suite hace cumplir, y solo los componentes que la página alcanza

## 🎨 Puente del tema

El tema de la aplicación es C# tipado en el servidor (`IAppTheme`, seleccionado vía `UseTheme`, vea
[DesignSystem](DesignSystem-es)). El servidor serializa el tema seleccionado en
`window.__EQ_THEME__`, un script que la página enlaza antes del boot (nada cruza para el tema de Photon,
que el runtime ya trae), y el puente de tema del runtime
(`shared/theme-bridge.ts`) lo adopta en el boot, así que los píxeles del SSR y el lowering del
cliente resuelven los mismos tokens, y un cambio claro/oscuro en tiempo de ejecución voltea una sola
declaración `color-scheme`.
