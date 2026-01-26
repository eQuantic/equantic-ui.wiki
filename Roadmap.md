# Project Roadmap

This document summarizes the progress of **eQuantic.UI** and the next steps planned for the framework.

## ✅ Completed

### 🛡️ Security (Phase 1)

- [x] Authorization in Server Actions (`[Authorize]`, `[AllowAnonymous]`)
- [x] Payload validation and request size limits.
- [x] Type whitelist for secure deserialization.

### 🧪 Compiler & Language Support (Phase 2)

- [x] **Source Maps**: Integrated native C# debugging in the browser.
- [x] **Modern C# Support**: Recursive patterns, `using var`, and advanced `switch` expressions.
- [x] Comprehensive test suite (37+ unit and snapshot tests).
- [x] Implementation of identifier heuristics (`this.`).

### ⚡ Performance - Runtime (Phase 3)

- [x] **Keyed Diffing**: Intelligent reconciliation based on keys.
- [x] **WeakMap Event Tracking**: Memory optimization to prevent leaks.
- [x] Optimized Runtime build with Vite.

### 🛠️ Developer Experience - DX (Phase 4)

- [x] **Hot Module Replacement (HMR)**: Kestrel server in the CLI with WebSockets for instant feedback.
- [x] **VS Code Extension**: Snippets for pages, components, and styles.
- [x] **Debugging**: Integrated Source Maps for TS/JS debugging.

### 📦 Ecosystem & Styling (Phase 5)

- [x] **Tailwind Components**: New Badge and Alert components.
- [x] **Zero-runtime CSS Extraction**: Static extraction of styles during build time.
- [x] **100% Theme Extension**: Full theme coverage for **Switch, Select, Table, Modal, Tabs, Avatar** via `IAppTheme`.
- [x] **Core Refactoring**: Removal of hardcoded classes in favor of `AppTheme`.
- [x] **DX**: Added `IsNative` property for choosing between standard and rich HTML rendering.

### 🎨 Phase 6: Theme and Component Maturity

- [x] Standardization of `Variant` and `Size` enums.
- [x] Implementation of `StyleBuilder` (CVA pattern).
- [x] Decoupling of semantic colors via `IColorTheme`.
- [x] Component refactoring (`Button`, `Alert`, `Badge`, `Avatar`, `Input`).
- [x] Duplicate cleanup and folder reorganization.

---

## 🚀 Next Steps

### 🟠 Short Term

- [ ] **True Keyed Diffing**: Implement _Longest Increasing Subsequence_ (LIS) algorithm for efficient node movement (Critical Performance).
- [ ] **E2E Testing**: Implement real functional tests with Playwright in `TodoListApp`.
- [ ] **Linting & Formatting**: Rigorous standardization of TS code in the Runtime.

### 🚀 Phase 7: Documentation and Enterprise Readiness (In Progress)

- [x] Update Wiki with new styling patterns and Source Map details.
- [ ] Create interactive Showcase with all components ("Playground").
- [ ] **DataGrid Pro**: Enterprise-grade data grid with remote pagination and editing.
- [ ] **Enterprise Monetization Plan**: Define licensing and premium support structures.
- [ ] CLI improvements for component scaffolding.
- [ ] Dynamic Theme support (Dark Mode switcher).

### 🟢 Long Term

- [ ] **UI Component Library**: Create `eQuantic.UI.Material` or similar (Buttons, Grids, Dialogs).
- [ ] **eQuantic Playground**: Online editor via WASM.
- [ ] **Full SSR Support**: Complete initial server-side rendering for SEO and performance.
- [ ] **eQuantic DevTools**: Browser extension to inspect component tree and state.
