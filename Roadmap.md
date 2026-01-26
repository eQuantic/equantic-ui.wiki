# Roadmap do Projeto

Este documento resume o progresso do **eQuantic.UI** e os próximos passos planejados para a framework.

## ✅ Concluído

### 🛡️ Segurança (Fase 1)

- [x] Autorização em Server Actions (`[Authorize]`, `[AllowAnonymous]`)
- [x] Validação de payloads e limites de tamanho de requisição.
- [x] Whitelist de tipos para desserialização segura.

### 🧪 Estabilização do Compilador

- [x] Suite de testes abrangente (37 testes unitários e de snapshot).
- [x] Suporte a `try-catch-finally` e outras construções complexas.
- [x] Implementação de heurísticas de identificadores (`this.`).

### ⚡ Performance (Runtime)

- [x] **Keyed Diffing**: Reconciliação inteligente baseada em chaves.
- [x] **WeakMap Event Tracking**: Otimização de memória para evitar leaks.
- [x] Build do Runtime otimizado com Vite.

---

## 🚀 Próximos Passos

### 🟠 Curto Prazo

- [ ] **True Keyed Diffing**: Implementar algoritmo de _Longest Increasing Subsequence_ (LIS) para movimentação eficiente de nós (Performance Crítica).
- [ ] **Testes E2E**: Implementar testes funcionais reais com Playwright no `TodoListApp`.
- [ ] **Linting & Formatting**: Padronização rigorosa do código TS no Runtime.

### 🟡 Médio Prazo

- [ ] **Hot Module Replacement (HMR)**: Implementar WebSocket server e prototype patching para feedback loop instantâneo.
- [ ] **eQuantic VS Code Extension**: Snippets, Intellisense e Debugger integration.
- [ ] **Suporte a Slots/Templates**: Permitir passagem de pedaços de UI como propriedades de componentes.
- [ ] **Melhoria no CSS-in-JS**: Sistema de temas mais robusto e performático.

### 🟢 Longo Prazo

- [ ] **Biblioteca de Componentes UI**: Criar `eQuantic.UI.Material` ou similar (Buttons, Grids, Dialogs).
- [ ] **eQuantic Playground**: Editor online via WASM.
- [ ] **Suporte Full SSR**: Renderização inicial completa no servidor para SEO e performance.
- [ ] **eQuantic DevTools**: Extensão de browser para inspecionar a árvore de componentes e estado.
