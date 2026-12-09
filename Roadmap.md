# Project Roadmap

> 🌐 This page in: **English** · [Português](Roadmap-pt-BR) · [Español](Roadmap-es) · [Français](Roadmap-fr) · [Deutsch](Roadmap-de)

Synchronized with `ROADMAP.md` in the main repo (the source of truth). This page lists what is
**ahead**; what the product already does is documented on the product pages.

## Next: 1.0

The first stable release is the web SDK, with the native track experimental
([#898](https://github.com/eQuantic/equantic-ui/issues/898)). What it promises is a contract: an app
written against 1.0 keeps compiling and keeps answering the same through the 1.x line, and what
changes does so through a deprecation window. Photon ships in it as experimental (see
[Photon](Photon#the-native-track-is-experimental-in-10)).

Part of the way there has shipped. The three decisions taken on 2026-10-14 are in the SDK (the
design is `docs/ELEMENT-TREE-PLAN.md` in the main repo): the Element tree, one instance per position
on Photon in 0.2.0-preview.64 and in the browser and on the server in 0.2.0-preview.69, which also
brought inherited components and a theme found per position; the spreadsheet's engine in an assembly
of its own, as the code editor's is, in 0.2.0-preview.64; and per-component theme slots on
`IAppTheme` in 0.2.0-preview.69. So is the bar for production-ready: a test harness an
app can use too, a security review and a CSP the SDK writes, in 0.2.0-preview.68; every shipped
component pinned at every variant and announcing the same on every target, and an edit reaching the
screen in under a second, measured, in 0.2.0-preview.69. What stands between today and that release:

- **No silent wrong answer from the transpiler**: no bug open where code compiles and answers
  differently, and the new ones a week falling.
- **The .NET it targets**, decided before the release candidate, and a release candidate the apps
  already on the SDK use for two weeks.

## Web track

- **Global state** (signals, context).
- **Hydration-time benchmarks and tree-shaking verification**, the rest of the performance pillar: the served runtime and the Photon frame already have budgets that fail in CI.
- **Server events, the next slices**: a Server Action that streams (`IAsyncEnumerable<T>`), presence, replay from the last event's id, a WebSocket transport, a Redis backplane package and the Photon realization. Typed topics over one stream per page are on [Server events](ServerEvents).
- **Typed programmatic `Navigator` API**: routes as types for client-side navigation (the router itself is complete, and `Navigator.Of(context).Go` navigates by a path string today).

## Native track (Photon)

- **Image decoding on the Android shell** (Apple decodes through `CoreGraphicsImageLoader` and Windows through WIC, into RGBA8 textures).

## Component track

- **ListView variable item extents** (incremental measurement); v1 is fixed-extent vertical.
- **Spreadsheet**: formula engine, per-cell formatting, merges, frozen panes, all outside v1 scope. The 2D scroll for wide sheets shipped in 0.2.0-preview.66.

Inline marked-text rendering in the code surfaces during IME composition shipped in 0.2.0-preview.58.

## Track D: a phone's capabilities in C#

A capability is a service: a contract in the vocabulary, a declaration such as
`builder.Capabilities.UseCamera("why")` that the SDK writes into the Info.plist and the Android
manifest, a realization per shell, and `null` where a host has none ([Capabilities](Capabilities)).
That model is in place; what is ahead is the rest of what a phone offers. Measured against what the
platforms offer a developer today (355 capabilities on iOS 26 and 27, and 323 on Android 16 and 17
with Jetpack and Play services, 129 of them AI), half of iOS and 60% of Android are already bound by
the .NET workloads and need only a contract.

- **The contracts that need no bridge**: an https link the app owns opening it on the phones,
  sharing, notifications, a document picker, device and power information, the full camera,
  barcodes, faces and text, saving to the library, contacts, sound, the other sensors and haptics.
  Four declarations that write a permission no API uses yet come back with the API that uses them.
  Shipped from this group: the camera on Android (0.2.0-preview.62), a link to the app's own scheme
  opening it on the phones (0.2.0-preview.63), and a phone opening a link (0.2.0-preview.64).
- **The bridge**: Swift connectors the SDK compiles into a framework, and Kotlin connectors into an
  `.aar`, both shipped inside the SDK's own packages. Your machine needs nothing new, and nothing comes
  from MAUI.
- **On-device AI and agents**: one contract over Apple's Foundation Models and Gemini Nano; speech,
  translation and text tools; App Intents and AppFunctions from one C# declaration; Home Screen and
  Lock Screen surfaces, Live Activities and Live Updates fed from C#.
- **Upkeep**: reaching Android 17's API 37 from .NET 10, every capability run on physical devices, and
  the platform catalog refreshed after each WWDC and Google I/O.
- **Fence, with the reason**: what the system draws in another process (WidgetKit, the Dynamic Island,
  Glance) and what exists only at compile time (App Intents, `@Generable`, KSP, Compose) cannot run C#;
  the plan names the route for each.

## Track F: form factors (tablet, watch, TV)

A form factor is not a second project here: the same C# already runs on macOS, iOS and Android from
one `equantic-native`. What differs is the SHELL at a given width, and what a device can do that a
phone cannot.

**Tablet already works.** `WindowSizeClass` (Compact <600dp, Medium 600-839, Expanded ≥840) and
`AdaptiveNode` are realized on both targets, and `NavigationRail` completed the vocabulary: one
`NavItem` list, a bar under a phone and a rail down the leading edge of a tablet; `ListDetail` is the
two-pane pattern as a component (the first adaptive one in the catalog).

- **Pre-built shells in the templates, shipped**: `dotnet new equantic-native --shell blank|tabs|drawer|
  list-detail` (and `--shell blank|topnav|dashboard` on the web template), a CHOICE parameter on the
  two existing templates rather than one template per shape; every shape is adaptive.
- **Wear OS**: round safe area, a size class below Compact (a watch is ~200dp), rotary input from the
  crown or bezel, swipe-to-dismiss. Fence: Tiles and Complications are not Activities, so write-once
  covers the watch app and not the tile.
- **Android TV**: the central piece, arrow-key focus navigation, exists since the keyboard pass; what
  is missing is the leanback manifest, an overscan-safe area, the 10-foot type scale and a focus ring
  readable from three metres.
- **Out of scope, with the reason**: Android Auto/AAOS makes the app assemble Google's approved
  templates instead of drawing what it wants, the opposite of this engine. XR sits on the same shelf.

## Track W: Photon on the desktop

The fences between Photon today and a shippable **desktop app** platform, each verified in code:
no arbitrary paths in the engine (SDF and texture commands only, `FillAnnularSector` among them since
0.2.0-preview.45), a desktop shell surface only begun (file dialogs, deep links and the workspace on
macOS; menus, tray and notifications ahead), and one window per process. Two fences of the first
sweep have closed: the periodic `IClock` has a frame clock beside it (`IFrameTicker`,
0.2.0-preview.46), and hit-testing is no longer rectangle-only (a drawing node takes the pointer in
its own coordinates since 0.2.0-preview.46, and a drawing's shapes are pressed where they are painted
since 0.2.0-preview.66).

What shrinks the work, found in the same sweep: a deterministic time channel already runs through
native layout (`TransitionClock`), the 120 Hz driver and two-stop radial gradients exist, and the
shader toolchain self-resolves, and the first engine shape, the annular sector, is DONE: an exact
SDF with Reference↔Metal↔Vulkan parity, consumer-proven on a real 5.38-million-file sunburst.

Seven workstreams: engine shapes (the sector shipped; the polygon-vs-texture decision waits on the
consumer's blob benchmark), frame clock + animation + a UI dispatcher (shipped in
0.2.0-preview.46), a custom drawing node with local-coordinate pointer events (shipped in
0.2.0-preview.46), the macOS shell surface, real packaging (delivered: a signing
identity, entitlements, notarization, bundles from the publish output and a DMG; owed: a notarized
bundle actually produced, which needs a Developer ID, and the minimal updater; see [Photon](Photon)),
the developer loop (one-command simulator/emulator runs, IDE profiles, redeploy-on-save), and the
shells beyond macOS: Windows has its first slice (a real window with per-monitor DPI, Vulkan or the
Reference backend, DirectWrite, Direct2D and WIC), and Linux stays post-M5. Born from a real app
migration (an Electron desktop product), and every piece is generic: the first consumer builds
against the SDK from LOCAL packages (see [Build Flow](BuildFlow)) and renders byte-identically from
packages and from source. Full plan: `docs/DESKTOP-PLAN.md` in the main repo.

## Track M: email rendering

Author an email in C# with the same components a page is written with, and get HTML an email client
will actually render. Email is a **third realizer** beside web and Photon: a target whose engine is
merely very restrictive, which is the same architectural shape as a target with no DOM.

**Shipped in 0.2.0-preview.45**: `eQuantic.UI.Email`, nested tables with spacer cells for gaps,
inline styles, literal colors, an absolute-URL guard, a 600px shell, a plain-text twin from the same
tree, and build-time refusals for everything an email cannot do. Ahead: the real-client matrix (a
generated sample against Gmail, Outlook and Apple Mail) and HTML pins once the output settles. The
design and the fences are on **[Email Rendering](EmailRealizer)**.

## Track I: editor intelligence (`CodeEditor`)

The framework ships a real code editor (document model, selection, history, highlighting, bracket
matching, find, squiggles), and the intelligence half it lacked has shipped, on the piece that made
it possible: Roslyn answers **semantic** completions over the same compilation the page builds
(proven in the [playground](https://ui.equantic.tech/playground), which compiles visitors' C# with
the real eqc) (`context.` offers `Theme`; `Col` offers `Column`, because the `using static` surface
is part of that compilation).

- **I1, the completion model, and I2, keys and the list**: shipped in 0.2.0-preview.61. The editor
  completes as a word is typed, and the arrows, Tab, Enter and Escape walk, accept and close the list.
- **I3, signature help**: shipped in 0.2.0-preview.66, the editor helping with the call being
  written.

Latency was the real problem, not completions, and the editor answers it: it asks its providers
once when a word starts, filters what they answered on every keystroke, and drops a late answer.
Live diagnostics, squiggles as you type, shipped in 0.2.0-preview.65.

## Track E: the "eQuantic UI" VS Code extension

A first-party visual editor on the SDK itself: live screen preview (the REAL web realizer in a webview), click-to-select in the viewer, a property panel that edits the C# source through Roslyn rewrites, up to full visual editing. Milestones E1 (live preview) → E4 (full editing).

**Correction (2026-08-14): the V3 source maps could not carry the selection.** The whole `Build` body was emitted through a single call then, so the finest position a map could name was the start of the method, and one shipped module had a 942-character line. The maps are statement-level now, and the decision stands: identity comes from a target-neutral `VisualNode.Origin` stamped by a design-mode emission, which is exact where a map is correlated, and which the native track inherits for free.

E1 (live preview of the **unsaved buffer**), E2 (click-to-select and jump-to-source), E3 (the property panel) and the structural half of E4 (insert, move, remove) have landed. See [Visual Editor](VisualEditor).

## Standing directives

- **Zero third-party dependencies** wherever the platform provides the capability (system frameworks, embedded toolchains, the Bun/slangc model).
- **Fail loudly**: anything the SDK cannot faithfully realize is a build error, never silent divergence.
- **Everything pinned**: conformance differentially, styles by byte-identical cross-pins, pixels by goldens, hydration by class identity (e2e).
