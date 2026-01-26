# Project Roadmap

This document summarizes the progress of **eQuantic.UI** and the next steps planned for the framework.

## ✅ Completed

### 🛡️ Security (Phase 1)

- [x] Authorization in Server Actions (`[Authorize]`, `[AllowAnonymous]`)
- [x] Payload validation and request size limits.
- [x] Type whitelist for secure deserialization.

### 🧪 Compiler Stabilization

- [x] Comprehensive test suite (37 unit and snapshot tests).
- [x] Support for `try-catch-finally` and other complex constructs.
- [x] Implementation of identifier heuristics (`this.`).

### ⚡ Performance (Runtime)

- [x] **Keyed Diffing**: Intelligent reconciliation based on keys.
- [x] **WeakMap Event Tracking**: Memory optimization to prevent leaks.
- [x] Optimized Runtime build with Vite.

### 🛠️ Developer Experience (DX)

- [x] **Hot Module Replacement (HMR)**: Kestrel server in the CLI with WebSockets for instant feedback.
- [x] **VS Code Extension**: Snippets for pages, components, and styles.
- [x] **Debugging**: Integrated Source Maps for TS/JS debugging.

### 📦 Ecosystem

- [x] **Tailwind Components**: New Badge and Alert components.
- [x] **100% Theme Extension**: Full theme coverage for **Switch, Select, Table, Modal, Tabs, Avatar** via `IAppTheme`.
- [x] **Core Refactoring**: Removal of hardcoded classes in favor of `AppTheme`.
- [x] **DX**: Added `IsNative` property for choosing between standard and rich HTML rendering (Select, Switch, Checkbox).

---

## 🚀 Next Steps

### 🟠 Short Term

- [ ] **True Keyed Diffing**: Implement _Longest Increasing Subsequence_ (LIS) algorithm for efficient node movement (Critical Performance).
- [ ] **E2E Testing**: Implement real functional tests with Playwright in `TodoListApp`.
- [ ] **Linting & Formatting**: Rigorous standardization of TS code in the Runtime.

### 🎨 Phase 5: Theme and Component Maturity (Completed)

- [x] Standardization of `Variant` and `Size` enums.
- [x] Implementation of `StyleBuilder` (CVA pattern).
- [x] Decoupling of semantic colors via `IColorTheme`.
- [x] Component refactoring (`Button`, `Alert`, `Badge`, `Avatar`, `Input`).
- [x] Duplicate cleanup and folder reorganization.

### 🚀 Phase 6: Documentation and Interactive Demo (In Progress)

- [ ] Update Wiki with new styling patterns.
- [ ] Create interactive Showcase with all components.
- [ ] CLI improvements for component scaffolding.
- [ ] Dynamic Theme support (Dark Mode switcher).

### 🟢 Long Term

- [ ] **UI Component Library**: Create `eQuantic.UI.Material` or similar (Buttons, Grids, Dialogs).
- [ ] **eQuantic Playground**: Online editor via WASM.
- [ ] **Full SSR Support**: Complete initial server-side rendering for SEO and performance.
- [ ] **eQuantic DevTools**: Browser extension to inspect component tree and state.
