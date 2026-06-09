# Project Roadmap

This document summarizes the progress of **eQuantic.UI** and the next steps planned for the framework.

## ✅ Completed

### 🛡️ Security (Phase 1)

- [x] Authorization in Server Actions (`[Authorize]`, `[AllowAnonymous]`)
- [x] Payload validation and request size limits.
- [x] Type whitelist for secure deserialization.

### 🧪 Compiler & Language Support (Phase 2)

- [x] **Source Maps**: Integrated native C# debugging in the browser (`SourceMapGenerator`, `TypeScriptCodeBuilder`).
- [x] **Modern C# Support**: Recursive patterns, `using var`, and advanced `switch` expressions.
- [x] Comprehensive test suite (37+ unit and snapshot tests).
- [x] Implementation of identifier heuristics (`this.`).

### ⚡ Performance - Runtime (Phase 3)

- [x] **Keyed Diffing**: Intelligent reconciliation based on keys (basic implementation in `reconciler.ts`).
- [x] **True Keyed Diffing (LIS)**: Longest Increasing Subsequence algorithm for efficient node movement (`reconciler.ts` lines 343-573).
- [x] **WeakMap Event Tracking**: Memory optimization to prevent leaks (`reconciler.ts` line 23).
- [x] Optimized Runtime build with Bun bundler.

### 🛠️ Developer Experience - DX (Phase 4)

- [x] **CLI Tool** (`eqx`): Commands for `build`, `dev` (with HTTP server + file watcher), and `create` (project scaffolding with `counter`/`blank` templates).
- [x] **VS Code Extension**: Snippets for pages, components, and styles (`extensions/vscode/`).
- [x] **Debugging**: Integrated Source Maps for TS/JS debugging.

### 📦 Ecosystem & Styling (Phase 5)

- [x] **Tailwind Components**: New Badge and Alert components.
- [x] **Zero-runtime CSS Extraction**: Static extraction of styles during build time (`TailwindStyleExtractor`).
- [x] **100% Theme Extension**: Full theme coverage for **Switch, Select, Table, Modal, Tabs, Avatar** via `IAppTheme`.
- [x] **Core Refactoring**: Removal of hardcoded classes in favor of `AppTheme`.
- [x] **DX**: Added `IsNative` property for choosing between standard and rich HTML rendering.

### 🎨 Phase 6: Theme and Component Maturity

- [x] Standardization of `Variant` and `Size` enums.
- [x] Implementation of `StyleBuilder` (CVA pattern) in `Core/Theme/StyleBuilder.cs`.
- [x] Decoupling of semantic colors via `IColorTheme`.
- [x] Component refactoring (`Button`, `Alert`, `Badge`, `Avatar`, `Input`).
- [x] Duplicate cleanup and folder reorganization.

### 🏗️ Phase 6.5: Component Robustness (Feb 2026)

- [x] **Compound Components Pattern**: Card with semantic sub-components (CardHeader, CardTitle, CardDescription, CardBody, CardFooter).
- [x] **Granular Variants**: CardVariant enum with 5 options (Default, Outline, Elevated, Subtle, Ghost).
- [x] **Controlled/Uncontrolled Components**: DefaultValue/DefaultChecked props for TextInput, Select, Checkbox.
- [x] **Loading States**: Button.Loading prop with automatic spinner and disabled state.
- [x] **Error States & Validation**: FormField component with label, error messages, and helper text.
- [x] **Input Groups**: InputGroup and InputAddon for composite inputs (URLs, currency, etc.).
- [x] **Data & ARIA Attributes**: Native support via HtmlElement.DataAttributes and AriaAttributes.
- [x] **XML Documentation**: Complete IntelliSense support for all component props.
- [x] **Tailwind Package Updates**: ButtonTheme, CardTheme, InputTheme with variant support.
- [x] **Wiki Documentation**: ComponentRobustness.md and TailwindUpdates.md added.

**Result**: Components now match shadcn/ui robustness with additional C# type safety advantages.

### 🔧 Phase 6.6: Infrastructure & Maintenance (Mar 2026)

- [x] **Migration to .NET 10**: All 39 projects updated to `net10.0` (SDK, CI, NuGet dependencies).
- [x] **Runtime Meta-package Cleanup**: Removed broken MSBuild OS conditions from `eQuantic.UI.Runtime.csproj`; platform resolution now handled exclusively by `Sdk.props`.
- [x] **Program.cs Refactoring**: Extracted `EnableTailwindDarkMode()` extension method to reduce inline JavaScript in consumer apps.
- [x] **Centralized Versioning**: Removed hardcoded `<Version>` from Runtime platform packages; all packages now inherit from `Directory.Build.props`.
- [x] **Dynamic Theme (Dark Mode)**: `EnableTailwindDarkMode()` in `TailwindExtensions.cs` + embedded `dark-mode.js`.
- [x] **UI Component Library**: `eQuantic.UI.Lucide`, `eQuantic.UI.Heroicons`, `eQuantic.UI.Charts.ChartJs`, `eQuantic.UI.Charts.ApexCharts` ecosystem.

---

## 🚀 In Progress

### 🟠 Phase 7: Documentation & Enterprise Readiness

- [x] Update Wiki with new styling patterns and Source Map details.
- [x] E2E Testing with Playwright: 4 test suites implemented (701 LOC):
  - `todolist.spec.ts` — Functional tests for TodoList app
  - `ssr-hydration.spec.ts` — SSR hydration validation
  - `ssr-csr-diff.spec.ts` — SSR vs CSR output comparison
  - `debug-html-diff.spec.ts` — HTML diff debugging
- [ ] **E2E CI Integration**: Integrate Playwright tests into GitHub Actions CI pipeline.
- [ ] **Interactive Component Showcase**: Evolve existing `Showcase.cs` (in Material/Default samples) into a standalone, interactive "Playground" with live props editing.
- [ ] **CLI Component Scaffolding**: Extend CLI `create` command to scaffold individual components (e.g., `eqx create component MyCard`).
- [ ] **Linting & Formatting**: Add ESLint/Prettier configuration for TypeScript code in the Runtime.

---

## 🔮 Next Steps

### 🟡 Medium Term

- [ ] **DataGrid Pro**: Enterprise-grade data grid with remote pagination, sorting, filtering, and inline editing.
- [ ] **Enterprise Monetization Plan**: Define licensing and premium support structures.
- [ ] **Full SSR Support**: Complete initial server-side rendering for SEO and performance. SSR hydration exists (`WithSsr()`, `boot.ts` hydration logic) but needs expanded coverage.

### 🟢 Long Term

- [ ] **eQuantic Playground**: Online editor via WASM for live component editing in the browser.
- [ ] **eQuantic DevTools**: Browser extension to inspect component tree, state, and events in real-time.
