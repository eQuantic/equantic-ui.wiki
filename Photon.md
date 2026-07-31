# Photon — The Native GPU Engine (Track N)

**Photon** is eQuantic.UI's proprietary GPU rendering engine for mobile (and eventually desktop): a from-scratch, Impeller-inspired renderer that draws the component tree **pixel by pixel on the GPU** — Metal on iOS/macOS, Vulkan on Android — with **no Skia tier and no WebView**. It is the second realization target of the [write-once component architecture](WriteOnceComponents): the same C# components that lower to DOM+CSS on the web are rasterized by Photon natively.

> The living plan is `docs/NATIVE-GPU-ENGINE-PLAN.md` in the main repo — vision, decisions (D1–D12), workstreams (W1–W8), milestones (M0–M5) and a dated status log. This page is the overview.

## Why proprietary, why no Skia

The decision (2026-07): if the project was going to own a native tier at all, it would own the **whole** rendering stack — direct Metal/Vulkan backends with **precompiled shaders**, not a wrapper over Skia. That buys:

- **Predictable performance**: fixed pipeline-state registry, zero shader compilation at runtime (the jank source Impeller was built to kill).
- **A tiny surface**: UI rendering needs a handful of primitives, not a general 2D library.
- **One normative model**: the same math, testable to the pixel, across CPU reference and every GPU backend.

## Architecture at a glance

```
C# components (write-once, eQuantic.UI.Primitives vocabulary)
        │  Build(ComponentContext)          — pure, token-based, mode-free
        ▼
eQuantic.UI.Native.Framework                — C# flex layout engine (spec A2)
        ▼
eQuantic.UI.Native.Components               — PhotonRealizer: abstract tree → display list
        ▼
eQuantic.UI.Native.Engine                   — geometry, color model, Sdf.cs (NORMATIVE), DisplayList
        ▼
IRenderBackend
   ├── eQuantic.UI.Native.Engine.Reference  — scalar CPU rasterizer (golden ground truth, never shipped)
   ├── eQuantic.UI.Native.Engine.Metal      — Apple GPUs (offscreen spike landed)
   └── (Vulkan — planned)
```

## The normative core

- **`Sdf.cs` is a spec, not a library**: per-corner rounded-rect signed distance, centered stroke (`|d| − w/2`), 1-pixel anti-aliasing coverage ramp. Every rasterizer — the CPU reference and the GPU fragment shaders — implements exactly these formulas.
- **Color model**: sRGB authoring → **linear premultiplied blending** → sRGB store, mirroring GPU hardware behavior with sRGB render targets.
- **Display lists**: flat, heap-free `DrawCommand` records (Clear / FillRRect / StrokeRRect, solid or two-stop linear gradient paints, baked 2D transforms).

## Golden-image harness

Every scene renders through a backend into a surface, reads back sRGB pixels, and compares against committed PNG goldens (dependency-free codec, `EQ_UPDATE_GOLDENS=1` regeneration flow, ±2 tolerance, failure artifacts with amplified diffs). The scene catalog is shared: the Reference backend pins the goldens; GPU backends run the same catalog for parity.

## Metal spike result (2026-07-04)

The first GPU frames validated the whole model: an offscreen Metal backend driven by **~100 lines of typed `objc_msgSend` P/Invoke** (no binding framework, no C shims), one pipeline built at device init, runtime-compiled MSL that transliterates `Sdf.cs`. Measured against the CPU reference across all 14 golden scenes (fills, strokes, gradients, rotation/scale transforms, translucent blending, radius clamping):

> **Max channel difference: 1 (of 255). Zero pixels beyond ±2.**

The GPU passes the golden harness's own tolerance — Sdf-as-spec and the color model hold end-to-end on hardware. Production shaders move to an offline **Slang** toolchain (single shader source → SPIR-V for Vulkan + metallib for Metal, embedded like the Bun binaries).

## Component rendering today

The native realizer draws real component chrome (token-resolved fills, inside borders, per-corner radii) with documented placeholders where subsystems are pending:

| Subsystem | State (2026-07-31) |
|---|---|
| Shapes, borders, gradients, transforms, blending, clip | ✅ Full, golden-tested |
| Layout (flex + wrap, grid, stacks, adaptive, truncation) | ✅ C# engine |
| Shadows (elevation §05) | ✅ Analytic `ShadowCoverage`, both backends |
| **Text** | ✅ REAL — `Texture` primitive (A8 coverage × tint) + platform `ITextRasterizer`; macOS = **CoreText** (system frameworks only — no HarfBuzz/FreeType where the platform has a text engine). One engine measures AND rasters, so line breaks agree by construction |
| **Icons** | ✅ REAL — pure-C# SVG path parser (full command set, arcs via F.6.5) + CoreGraphics rasterizer, same Texture primitive |
| Group opacity / transforms (S1) | ✅ Engine layers (Reference exact; Metal per-command spike fence) |
| Scroll compositor | ✅ Path-keyed offsets, real Sticky pinning (vertical) |
| Motion | ✅ Loop motion, value transitions (B14), Presence enter/exit with command-snapshot replay |
| Gestures | ✅ Hover pipeline, press with slop-cancel, drag-to-dismiss (follow + glide) |
| Anchored overlays | ✅ Synthetic overlay layers positioned from absolute anchor bounds |
| Images | SurfaceSubtle box until decode/upload (the remaining Texture consumer, A11/M4) |

Interaction is wired: `PhotonHost` holds a retained root, `SetState` invalidates, taps dispatch to ≥48dp hit regions (topmost wins, disabled swallows) — the native Counter runs tap → SetState → rebuild end-to-end in tests.

## The macOS shell — Photon's first real window (W5, 2026-07-31)

`eQuantic.UI.Native.Shell.MacOS`: an NSWindow hosting a CAMetalLayer, **zero third-party packages** — slim typed `objc_msgSend` AppKit bindings, the Metal-spike pattern. The Metal backend encodes each frame straight into the layer's drawable (per-pixel-format pipeline cache, BGRA8_sRGB for windows); `PhotonHost.RenderScale` rasters at `backingScaleFactor` while layout/input stay in dp (retina). OS mouse/scroll events route into the ordinary pointer pipeline — press visuals, hover diffs and anchored menus behave exactly like the tests. Real San Francisco text and real pack icons render on screen. Try it: `dotnet run --project samples/PhotonDesktop` (`--self-test` presents 120 frames and exits; `--render-png` writes an offscreen Reference frame). Resize the window freely — the host adopts the viewport with all state intact.

## Shaders — ONE normative Slang source

`Sdf.slang` (transliterating `Sdf.cs`) compiles offline via the embedded slangc into committed MSL + SPIR-V — SDF fragment plus the W4b **textured fragment** (texel `Load`, nearest by definition — rasters are device-scale, exact Reference parity). GPU↔CPU parity holds at **17/17 scenes** within the golden tolerance.

## Status

Native suite: **301 tests, 74 goldens** (component pairs light+dark, mid-drag sheet states, texture coverage). The window runs the write-once showroom with real text, icons, menus and gestures. Next on this track: window resize (host viewport), image decode/upload, RHI extraction from the Metal spike's shape, Vulkan backend, iOS shell (NativeAOT gate).
