# Performance and Optimization

> 🌐 This page in: **English** · [Português](Performance-pt-BR) · [Español](Performance-es) · [Français](Performance-fr) · [Deutsch](Performance-de)

The focus of **eQuantic.UI** is to deliver a Single Page Application (SPA) experience with minimal overhead, leveraging the power of C# to generate highly optimized frontend code.

## 🚀 Reconciliation and Virtual DOM

The Virtual DOM system was designed to be efficient and anticipate state changes.

### Diffing Strategy (Keyed LIS Algorithm)

The reconciliation algorithm uses an efficient **Keyed Diffing** strategy based on the **Longest Increasing Subsequence (LIS)** algorithm.

- **Key Property**: The `key` property identifies elements across renders. Elements with the same key are reused and updated in place.
- **LIS Optimization**: When elements are reordered, the algorithm computes the longest increasing subsequence to minimize DOM movements. Only elements outside the LIS need to be moved.
- **Prefix/Suffix Optimization**: Common prefixes and suffixes are processed first without complex diffing, improving performance for typical list operations (append, prepend).
- **Memory Efficiency**: Unmoved elements preserve their browser state (input focus, scroll position, etc.).

## 🧠 Resource Management (Memory Management)

Memory leaks are mitigated through the intelligent use of weak references and automatic cleanup.

### Event Listener Tracking

Event listeners are tracked using `WeakMap<HTMLElement, Map<string, EventHandler>>`.

- **Weak References**: `WeakMap` allows DOM elements to be collected by the Garbage Collector when removed from the tree, even if the framework still has internal references to their handlers.
- **Automatic Cleanup**: When removing a component, the reconciler attempts to explicitly disconnect listeners, but the `WeakMap` acts as a safety net to prevent leaks in complex lifecycles.

## 📦 Bundling and Loading

### Hybrid Strategy with Bun

The SDK uses an embedded **Bun** binary to process the final output.

- **Build Performance**: Bun processes TS/JS files up to 10x faster than Node.js-based tools.
- **Tree-shaking**: Dead code is automatically removed during build.
- **Minification**: Scripts are delivered compressed.

### Atomic CSS, named the same on both sides

A style is an abstract C# value (`BoxStyle`, layout props, roles), never CSS. The web realizer turns
each property into a deduplicated ATOMIC class, named by a hash of the value (the same FNV rule on
the server (`StyleAtomizer`) and in the browser (`style-atomizer.ts`)), so the markup SSR wrote and
the tree the client builds name one class for one style, and hydration rewrites nothing.

- **One rule per distinct value**: a hundred cards with one style share its classes instead of
  repeating a hundred inline style strings.
- **No stylesheet to fetch**: the server writes the rules a page uses into the page itself
  (`<style id="eq-atomic">`), and the browser adds a rule to that same sheet the first time its tree
  needs a class the page did not have.
- **No layout shift from styling**: the classes the server rendered are the ones the client keeps.

### Code Splitting

- **Chunks per Page**: Each page is its own module, which the boot imports on the first navigation to it, and what two or more pages share is a chunk bun splits out once. The user downloads only what is necessary for the current route. The document preloads the modules its page reaches, so a first load fetches its whole graph at once rather than one import at a time.
- **Lazy Loading**: Complex components and libraries can be loaded on demand.

### What a page downloads, measured

*Since **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="runtime.modules.json" src="src/eQuantic.UI.Server" -->

Measured on 2026-12-12 on `main` at `b0bda507e`. The runtime a page loads first is its core, `runtime.js` and the
chunks it imports statically; each file is measured alone and the sizes added up (raw, `gzip -9`, `brotli -q 11`):

| | Files | Raw | gzip | Brotli |
|---|---:|---:|---:|---:|
| `runtime.js` as 0.2.0-preview.80 published it, the whole component library inside | 1 | 1,735,683 | 425,369 | 336,697 |
| The core on `main` | 7 | 574,475 | 179,689 | 155,027 |

That is 58% less gzipped. Two changes made most of it: every local renamed short while every class and function keeps
its name (61,543 bytes gzip), and the component library leaving the core (185,792), so that a component is a module a
page downloads where it reaches it.

What each page of the dashboard sample downloads, built in Release and served in Production, measured with
`scripts/measure-page-downloads.py`, which follows the static imports a browser follows and fetches each module as the
server answers it. Bytes gzip, and in brackets the number of modules:

| Page | First load before | First load on `main` | Arriving from `/` before | Arriving from `/` on `main` |
|---|---:|---:|---:|---:|
| `/` | 551,102 (4) | 323,601 (65) | — | — |
| `/code` | 549,662 (4) | 402,433 (50) | 8,787 (1) | 129,260 (20) |
| `/sheet` | 542,112 (4) | 437,683 (52) | 1,237 (1) | 164,730 (23) |
| `/markdown` | 543,571 (4) | 316,956 (64) | 2,696 (1) | 40,880 (29) |
| `/azulejo` | 548,063 (6) | 279,171 (30) | 7,188 (3) | 6,218 (1) |

"Before" is `main` at `147d61f9a`, before the library left the core. A first load is 19% to 49% lighter. Arriving at a
page that builds an engine costs more than it did, since the home page does not download the whole library ahead of
it, and a visit that opens `/` and then `/sheet` still downloads less in all (488,331 bytes) than `/` alone did before.
Every step since 0.2.0-preview.80, the raw and Brotli sizes, and how to repeat the measurement are in the repository's
[docs/SERVED-RUNTIME-GROWTH.md](https://github.com/eQuantic/equantic-ui/blob/main/docs/SERVED-RUNTIME-GROWTH.md#measured-again-after-2196-2240).

#### Compressed once, when it was built

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class PublishedCopies" src="src/eQuantic.UI.Server" -->

The runtime and a published app's modules leave in a copy that was compressed when they were built, in Brotli or in
gzip at the best level, and nothing compresses them again for a request. An app writes nothing for it. The 23 modules
the benchmark app's `/` loads, published and served in Production on Kestrel (bytes):

| The browser takes | Compressed as it is answered | Compressed once |
|---|---:|---:|
| Brotli | 212,569 | 180,830 |
| gzip | 292,793 | 210,259 |

A module is answered with a copy only once the server has read that the copy is that module's. One replaced in a
published folder is compressed as it is answered, so a browser never runs the code of the file that was there before.

### What a page's document carries

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class ShellResources" src="src/eQuantic.UI.Server" -->

A page's document answers one visitor. It carries
what only that page has: its markup, the atomic rules that markup names, its state for hydration and its strings.
The data of a theme the runtime does not already carry is a file the browser fetches once and keeps. The shell's
stylesheet (the frame, the faces and the theme's sheet) stays in the document, so the first paint waits for nothing. What every box and every control
declares alike is one class of its kind (`eq-box`, `eq-press`) rather than two or seven atomic ones on each, and the
nonce is written only where a policy reads it.

The benchmark app's documents, served in Production (bytes, uncompressed):

| Route | 0.3.0-preview.1 | 0.3.0-preview.2 | linked, later pages | Blazor Server |
|---|---:|---:|---:|---:|
| `/` | 138,492 | 112,857 | 97,292 | 29,937 |
| `/grid` | 1,609,146 | 1,312,925 | 1,297,360 | 333,822 |
| `/form` | 56,721 | 40,368 | 24,803 | 7,495 |

Every document carries the shell's stylesheet (15,565 bytes here), so the first paint waits for no other
request: on the benchmark's weak 4G a linked sheet made a cold page's first paint about twice as late. An app
that calls `UseLinkedShellStylesheet()` saves those bytes on every page after the first, which links the file from
the browser's cache, at the cost of a cookie (see [ServerIntegration](ServerIntegration#htmlshelloptions)).

What is left is mostly the markup's atomic classes: a box names one class per declaration, and on `/grid` that is
three quarters of the markup. Every route of the dashboard sample has its document's size recorded in the repository,
and the suite fails when one grows past it (`DocumentBudgetTests`).

#### Compressed when nothing in it is the visitor's

*Since **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class AnonymousAnswerCompression" src="src/eQuantic.UI.Server" -->

A document leaves compressed for a request that carries no credential, a crawler's or that of a visitor who is not
signed in, and as it is for a request that carries one ([ConfigureCompression](ServerIntegration#configurecompression)).
The benchmark app's documents on the wire, served in Production on Kestrel (bytes):

| Route | As it is | Brotli | gzip |
|---|---:|---:|---:|
| `/` | 111,514 | 10,866 | 15,762 |
| `/grid` | 1,311,582 | 57,444 | 99,608 |
| `/form` | 39,025 | 8,553 | 11,644 |

A signed-in visitor still receives the first column. Brotli is written at its quality 4: at its quality 1, fed in the
pieces of about 4 KB that ASP.NET Core's response compression writes, `/` left in 21,147 bytes and `/grid` in 209,987,
larger than gzip, and every browser takes Brotli first.
