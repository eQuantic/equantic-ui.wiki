# Rendimiento y optimización

> 🌐 Esta página en: [English](Performance) · [Português](Performance-pt-BR) · **Español** · [Français](Performance-fr) · [Deutsch](Performance-de)

El foco de **eQuantic.UI** es entregar una experiencia de Single Page Application (SPA) con un sobrecoste mínimo, aprovechando la potencia de C# para generar código de frontend muy optimizado.

## 🚀 Reconciliación y DOM virtual

El sistema de DOM virtual se diseñó para ser eficiente y anticipar los cambios de estado.

### Estrategia de diffing (algoritmo Keyed LIS)

El algoritmo de reconciliación usa una estrategia eficiente de **Keyed Diffing** basada en el algoritmo de la **subsecuencia creciente más larga (LIS)**.

- **La propiedad Key**: la propiedad `key` identifica elementos entre renders. Los elementos con la misma clave se reutilizan y se actualizan en su sitio.
- **Optimización por LIS**: cuando los elementos se reordenan, el algoritmo computa la subsecuencia creciente más larga para minimizar los movimientos de DOM. Solo hay que mover los elementos que quedan fuera de la LIS.
- **Optimización de prefijo y sufijo**: los prefijos y sufijos comunes se procesan primero sin diffing complejo, lo que mejora el rendimiento de las operaciones típicas de lista (añadir al final, añadir al principio).
- **Eficiencia de memoria**: los elementos que no se mueven conservan su estado de navegador (foco de un campo, posición de scroll, etc.).

## 🧠 Gestión de recursos (gestión de memoria)

Las fugas de memoria se mitigan mediante el uso inteligente de referencias débiles y de limpieza automática.

### Seguimiento de listeners de eventos

Los listeners de eventos se rastrean con `WeakMap<HTMLElement, Map<string, EventHandler>>`.

- **Referencias débiles**: `WeakMap` permite que el recolector de basura recoja los elementos del DOM cuando se retiran del árbol, incluso si el framework todavía tiene referencias internas a sus manejadores.
- **Limpieza automática**: al retirar un componente, el reconciliador intenta desconectar los listeners explícitamente, pero el `WeakMap` actúa como red de seguridad para evitar fugas en ciclos de vida complejos.

## 📦 Empaquetado y carga

### Estrategia híbrida con Bun

El SDK usa un binario **Bun** embebido para procesar la salida final.

- **Rendimiento del build**: Bun procesa archivos TS/JS hasta 10 veces más rápido que las herramientas basadas en Node.js.
- **Tree-shaking**: el código muerto se elimina automáticamente durante el build.
- **Minificación**: los scripts se entregan comprimidos.

### CSS atómico, con el mismo nombre en los dos lados

Un estilo es un valor abstracto de C# (`BoxStyle`, props de layout, roles), nunca CSS. El realizador
web convierte cada propiedad en una clase ATÓMICA deduplicada, nombrada por un hash del valor (la
misma regla FNV en el servidor (`StyleAtomizer`) y en el navegador (`style-atomizer.ts`)), así que el
marcado que escribió el SSR y el árbol que construye el cliente nombran una clase para un estilo, y
la hidratación no reescribe nada.

- **Una regla por valor distinto**: cien tarjetas con un estilo comparten sus clases en lugar de
  repetir cien cadenas de estilo en línea.
- **Ninguna hoja de estilos que descargar**: el servidor escribe las reglas que una página usa dentro
  de la página misma (`<style id="eq-atomic">`), y el navegador añade una regla a esa misma hoja la
  primera vez que su árbol necesita una clase que la página no tenía.
- **Ningún salto de layout por el estilo**: las clases que renderizó el servidor son las que conserva
  el cliente.

### División del código

- **Chunks por página**: cada página es su propio módulo, que el boot importa en la primera navegación hacia ella, y lo que dos o más páginas comparten es un chunk que bun separa una vez. Quien usa la aplicación descarga solo lo necesario para la ruta actual. El documento precarga los módulos que alcanza su página, así que una primera carga trae su grafo entero de una vez y no un import a la vez.
- **Carga diferida**: los componentes y las bibliotecas complejas se pueden cargar a demanda.

### Lo que descarga una página, medido

*Desde **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="runtime.modules.json" src="src/eQuantic.UI.Server" -->

Medido el 2026-12-12 en `main` en `b0bda507e`. El runtime que una página carga primero es su núcleo, `runtime.js` y
los chunks que importa estáticamente; cada archivo se mide solo y los tamaños se suman (crudo, `gzip -9`,
`brotli -q 11`):

| | Archivos | Crudo | gzip | Brotli |
|---|---:|---:|---:|---:|
| `runtime.js` como lo publicó 0.2.0-preview.80, con toda la biblioteca de componentes dentro | 1 | 1,735,683 | 425,369 | 336,697 |
| El núcleo en `main` | 7 | 574,475 | 179,689 | 155,027 |

Es un 58% menos en gzip. Dos cambios hicieron la mayor parte: todo local renombrado corto mientras toda clase y función
conserva su nombre (61,543 bytes en gzip), y la biblioteca de componentes saliendo del núcleo (185,792), de modo que un
componente es un módulo que la página descarga donde lo alcanza.

Lo que descarga cada página del sample del dashboard, construido en Release y servido en Production, medido con
`scripts/measure-page-downloads.py`, que sigue los imports estáticos que sigue un navegador y descarga cada módulo como
el servidor lo responde. Bytes en gzip, y entre paréntesis el número de módulos:

| Página | Primera carga antes | Primera carga en `main` | Llegando desde `/` antes | Llegando desde `/` en `main` |
|---|---:|---:|---:|---:|
| `/` | 551,102 (4) | 323,601 (65) | — | — |
| `/code` | 549,662 (4) | 402,433 (50) | 8,787 (1) | 129,260 (20) |
| `/sheet` | 542,112 (4) | 437,683 (52) | 1,237 (1) | 164,730 (23) |
| `/markdown` | 543,571 (4) | 316,956 (64) | 2,696 (1) | 40,880 (29) |
| `/azulejo` | 548,063 (6) | 279,171 (30) | 7,188 (3) | 6,218 (1) |

"Antes" es `main` en `147d61f9a`, antes de que la biblioteca saliera del núcleo. Una primera carga es de un 19% a un 49%
más ligera. Llegar a una página que construye un motor cuesta más que antes, porque la página de inicio no descarga
toda la biblioteca por adelantado, y una visita que abre `/` y luego `/sheet` aún descarga menos en total (488,331
bytes) que `/` sola antes. Cada paso desde 0.2.0-preview.80, los tamaños crudo y Brotli, y cómo repetir la medición
están en el [docs/SERVED-RUNTIME-GROWTH.md](https://github.com/eQuantic/equantic-ui/blob/main/docs/SERVED-RUNTIME-GROWTH.md#measured-again-after-2196-2240) del repositorio.

#### Comprimido una vez, cuando se construyó

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class PublishedCopies" src="src/eQuantic.UI.Server" -->

El runtime y los módulos de una app publicada salen en una copia comprimida cuando se construyeron, en Brotli o en gzip
al mejor nivel, y nada los vuelve a comprimir por cada petición. La app no escribe nada para ello. Los 23 módulos que
carga el `/` de la app del benchmark, publicada y servida en Production en Kestrel (bytes):

| El navegador acepta | Comprimido al responder | Comprimido una vez |
|---|---:|---:|
| Brotli | 212,569 | 180,830 |
| gzip | 292,793 | 210,259 |

Un módulo se responde con una copia solo después de que el servidor haya leído que la copia es de ese módulo. Uno
reemplazado en una carpeta publicada se comprime al responder, así que el navegador nunca ejecuta el código del archivo
que estaba allí antes.

### Lo que lleva el documento de una página

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class ShellResources" src="src/eQuantic.UI.Server" -->

El documento de una página responde a un visitante. Lleva lo que solo esa página tiene: su markup, las reglas atómicas que ese markup nombra, su estado
para la hidratación y sus textos. Los datos de un tema que el runtime todavía no trae son un
archivo que el navegador descarga una vez y guarda. La hoja de estilos del shell (el marco, las tipografías y
la hoja del tema) queda en el documento, así que la primera pintura no espera nada. Lo que toda caja y todo control declaran igual es una
clase de su tipo (`eq-box`, `eq-press`) en lugar de dos o siete atómicas en cada uno, y el nonce solo se escribe donde
una política lo lee.

Los documentos de la app del benchmark, servidos en Production (bytes, sin comprimir):

| Ruta | 0.3.0-preview.1 | 0.3.0-preview.2 | enlazada, páginas siguientes | Blazor Server |
|---|---:|---:|---:|---:|
| `/` | 138,492 | 112,857 | 97,292 | 29,937 |
| `/grid` | 1,609,146 | 1,312,925 | 1,297,360 | 333,822 |
| `/form` | 56,721 | 40,368 | 24,803 | 7,495 |

Cada documento lleva la hoja de estilos del shell (15,565 bytes aquí), así que la primera pintura no espera otra
petición: en el 4G débil del benchmark, una hoja enlazada dejaba la primera pintura de una página en frío cerca del
doble de tarde. Una app que llama a `UseLinkedShellStylesheet()` ahorra esos bytes en cada página después de la
primera, que enlaza el archivo desde la caché del navegador, a cambio de una cookie (ver [ServerIntegration](ServerIntegration-es#htmlshelloptions)).

Lo que queda es sobre todo las clases atómicas del markup: una caja nombra una clase por declaración, y
en `/grid` eso es tres cuartos del markup. Cada ruta del sample del dashboard tiene el tamaño de su
documento registrado en el repositorio, y la suite falla cuando uno crece por encima de él
(`DocumentBudgetTests`).

#### Comprimido cuando nada en él es del visitante

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class AnonymousAnswerCompression" src="src/eQuantic.UI.Server" -->

Un documento sale comprimido para una petición que no lleva ninguna credencial, la de un crawler o la de un visitante
que no inició sesión, y tal cual para una petición que lleva una ([ConfigureCompression](ServerIntegration-es#configurecompression)).
Los documentos de la app del benchmark en el cable, servidos en Production en Kestrel (bytes):

| Ruta | Tal cual | Brotli | gzip |
|---|---:|---:|---:|
| `/` | 111,514 | 10,866 | 15,762 |
| `/grid` | 1,311,582 | 57,444 | 99,608 |
| `/form` | 39,025 | 8,553 | 11,644 |

Un visitante con sesión sigue recibiendo la primera columna. Brotli se escribe en su calidad 4: en su calidad 1,
alimentado en los trozos de unos 4 KB que escribe la compresión de respuestas de ASP.NET Core, `/` salía en 21,147 bytes
y `/grid` en 209,987, más que en gzip, y todo navegador elige Brotli primero.
