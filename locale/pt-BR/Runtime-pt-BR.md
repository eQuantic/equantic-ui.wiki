# Runtime (TypeScript)

> 🌐 Esta página em: [English](Runtime) · **Português** · [Español](Runtime-es) · [Français](Runtime-fr) · [Deutsch](Runtime-de)

O **runtime do eQuantic.UI** é a biblioteca que dá vida à aplicação no browser. Ele é responsável por transformar a árvore virtual gerada pelo código compilado em elementos DOM reais e por reagir a mudanças de estado.

## 📦 Distribuição do runtime

O runtime é um conjunto de módulos, construído num único bundle e servido junto:

- **O núcleo**, o `runtime.js` e os chunks que ele importa estaticamente, que toda página carrega primeiro: o reconciliador de DOM virtual e o ciclo de vida dos componentes, o estado reativo, o rastreamento de eventos com WeakMap, a ponte de Server Actions (RPC entre cliente e servidor) e o service provider (injeção de dependências).
- **A biblioteca de componentes**: cada componente, e cada motor por trás de um (o do editor de código, o da planilha, o das máscaras), é um módulo do mesmo conjunto, que uma página baixa onde o grafo de módulos dela o alcança, e nunca fora disso.
- **As ferramentas de desenvolvimento**: o logger e o overlay de erro, numa segunda entrada, `runtime.dev.js`, que importa os mesmos chunks do núcleo e que o import map do servidor indica em Development e com hot reload, então uma página de produção não carrega nenhuma delas.

O tamanho do núcleo é um orçamento que o `ServedRuntimeBudgetTests` impõe (veja [Fluxo de build](BuildFlow-pt-BR)); o que ele mediu a cada passo desde a 0.2.0-preview.80, e o que cada página baixa, está em [Performance](Performance-pt-BR).

### Empacotamento e entrega

*Desde **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="runtime.modules.json" src="src/eQuantic.UI.Server" -->

O runtime vai dentro do pacote que o serve, **eQuantic.UI.Server**: o Server embarca o conjunto e o responde em
`/_equantic/runtime/<set hash>/`, onde o import map da página indica o núcleo como `@equantic/runtime`, e carrega os
mesmos arquivos em `tools/runtime/`, com o `runtime.modules.json`, o manifesto que diz qual módulo exporta cada nome. O
SDK copia essa pasta para o `wwwroot/_equantic/runtime/` do app durante o build (o target MSBuild
`EqCopyRuntime`) para as ferramentas que carregam os módulos de um app fora de um servidor, como o preview do VS
Code; um app rodando é sempre respondido com o conjunto embarcado.

**Fluxo de build:**

```text
Fonte TypeScript (src/eQuantic.UI.Runtime/src) + boot.ts e boot.dev.ts (src/eQuantic.UI.Sdk/Resources)
    ↓ target BundleRuntime do eQuantic.UI.Server: eqc runtime-set, um build do bun embarcado com --splitting, antes de todo build
src/eQuantic.UI.Server/wwwroot/runtime/ (o conjunto: runtime.js, runtime.dev.js, os módulos dos componentes, os chunks deles, runtime.modules.json; o único escritor dele)
    ├─ embarcado no eQuantic.UI.Server.dll → servido em /_equantic/runtime/<set hash>/
    ↓ target CollectServedRuntime, na hora do pack
eQuantic.UI.Server.nupkg/tools/runtime/
    ↓ o SDK resolve via $(PkgeQuantic_UI_Server)
    ↓ target MSBuild EqCopyRuntime
wwwroot/_equantic/runtime/ do consumidor (os mesmos arquivos)
```

**Benefícios da arquitetura:**

- ✅ **Um escritor**: o conjunto é escrito uma vez, pelo pacote que o serve; o SDK apenas o referencia
- ✅ **A cópia é o runtime servido**: o que um app encontra em `wwwroot/_equantic/runtime/` é, byte a byte, o que o servidor responde em `/_equantic/runtime/<set hash>/`
- ✅ **Sem duplicação**: uma cópia de cada módulo, então cada módulo tem um só estado
- ✅ **Zero dependências**: os consumidores recebem o runtime automaticamente, sem Node.js/npm

## ⏱️ Quando uma mudança de estado chega à tela

Um `SetState` marca o que muda e pede um render, e o render roda quando termina a tarefa que o pediu, no ponto de
verificação de microtasks dessa tarefa: depois que o handler do evento retornou e antes que o navegador faça o layout
ou pinte qualquer coisa. Assim o frame que segue um clique, uma tecla ou a resposta de uma server action já mostra o
resultado, como o Flutter constrói no frame para o qual a marca foi feita e o Blazor renderiza dentro do evento.

- **Um render por tarefa.** Todos os `SetState` de um handler, e dos handlers que um evento alcança, são desenhados por
  um único render.
- **Um render pedido durante um render espera o próximo frame.** Um `SetState` dentro de um `Build` é desenhado no
  próximo frame de animação. Uma tarefa roda no máximo oito renders, e o seguinte espera um frame, então um build que
  pede de novo depois de cada escrita é compassado pelos frames e nunca trava a página.
- **Uma aba escondida continua renderizando.** Um render que espera um frame também espera um timer, porque uma aba em
  segundo plano não recebe frames, e o que ainda espera é desenhado no instante em que a aba volta a ser mostrada.

## 🔄 O reconciliador

Diferente de frameworks que recriam o DOM inteiro, o `Reconciler` do eQuantic.UI compara a página atual com a nova versão desejada e aplica só as mudanças mínimas necessárias.

### Algoritmo de diffing:

1. **Comparação de tipo**: se um nó mudou de tag (ex.: `div` para `span`), ele é substituído inteiro.
2. **Atualização de atributos**: só os atributos modificados são alterados no DOM.
3. **Gestão de filhos**: o reconciliador percorre a lista de filhos recursivamente.

## 🗝️ Identidade por chave

O reconciliador suporta **diffing por chave** pela propriedade `key`.

- Se dois nós em posições diferentes têm a mesma chave, o framework entende que o elemento foi movido, preservando o estado interno do browser (como a posição do cursor num input ou o estado de rolagem).

### Um elemento movido mantém o foco

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="function moveKept" src="src/eQuantic.UI.Runtime" -->

Um elemento que o reconciliador move mantém o foco: ele é movido com `moveBefore` onde o navegador o tem e, nos
outros casos, o foco é devolvido ao elemento que o tinha, sem rolar. Um item com chave em que a pessoa estava continua
focado quando uma reconstrução reordena a sua lista. (#2500)

## 🧠 Gestão de eventos e memória

Para evitar vazamentos de memória, o runtime usa um sistema de rastreamento de eventos baseado em **WeakMap**.

### Vantagens do WeakMap:

- Os listeners de evento são mapeados diretamente ao `HTMLElement`.
- Quando um elemento é removido do DOM e não há mais referências a ele, o coletor de lixo do browser pode limpar os metadados de evento automaticamente, garantindo que o consumo de memória da aplicação fique estável mesmo em sessões longas.

## 🎯 Dois contratos de evento que vale conhecer

*Desde **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol="EVENT_NAME_EXCEPTIONS" src="src/eQuantic.UI.Runtime" -->

O espelho do `HtmlElement` rebaixa propriedades `on*` para nomes de evento do DOM, com a grafia do
próprio DOM onde só passar para minúsculas está errado: `OnDoubleClick` registra `dblclick` (a única
divergência do `EventNameMap` em C#: um listener de `doubleclick` anexa direitinho e nunca dispara).
E definir `OnSubmit` toma POSSE da submissão: o runtime chama `preventDefault()` antes de invocar,
então a submissão do browser que navega para fora nunca roda, então o handler valida e chama um server
action em vez disso. Um formulário que quer a submissão nativa simplesmente não define handler
nenhum. O `click` mantém os padrões do browser que ele sempre teve: um clique num label ainda tem que
alternar o checkbox dele.

## 🔒 Gestão de foco em modais

*Desde **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol="commitFocusTraps" src="src/eQuantic.UI.Runtime" -->

As camadas de overlay modal chegam dos dois produtores carregando `role="dialog"`, `aria-modal`,
`tabindex="-1"` e um marcador `data-eq-trap`. O controller do cliente reconcilia as armadilhas contra
o DOM depois que o render manager escreve o que uma passada do reconciliador produziu, no microtask seguinte à escrita: uma camada que apareceu registra quem a invocou e toma o foco depois do próximo frame
(uma camada saindo de `visibility:hidden` não é focável até o estilo assentar); Tab/Shift+Tab
circulam dentro dela, uma guarda de `focusin` puxa de volta o que escapa; uma camada que deixou de
estar marcada (removida, fechada mantendo a montagem, ou reparentada para a animação de saída)
devolve o foco a quem a invocou, ou, quando esse elemento já não existe, ao controle que agora está no lugar dele entre os que o Tab alcança abaixo da camada (*Desde 0.2.0-preview.72*). Descobrir por marcador em vez de por caminho é o que mantém os dois
produtores idênticos byte a byte.

Uma camada dentro de um braço adaptativo que a janela esconde não segura nada: o controller pergunta aos gates em
volta de uma camada quando o Tab ou o foco chega, pelas mesmas condições de media que o CSS dos gates aplica, e a
camada mais acima cujos braços estão todos na tela fica com o teclado. Uma gaveta deixada aberta no braço compacto
deixa o teclado com a página quando a janela alarga, e o toma de volta quando o braço dela volta a aparecer.

### O gerenciador de foco move o foco de uma camada

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="takeEarlyOpener" src="src/eQuantic.UI.Runtime" -->

O controller acima e o `commitFocusTraps` dele saíram. Depois de cada escrita, o gerenciador de foco do navegador lê toda camada `data-eq-trap` do documento, com a informação de o braço dela estar ou não na tela, e o `FocusManager` transpilado, o mesmo que o Photon roda, diz qual controle toma o foco e qual o recebe de volta. O foco entra numa camada no frame seguinte à escrita, para que a tecla que abriu um diálogo não aperte o primeiro controle dele, e volta na própria escrita. Uma página que constrói um `Overlay` tem o módulo do gerenciador no grafo pré-carregado dela. Uma camada em marcação que o lowering não escreveu pede esse módulo quando abre, e segura o foco em si mesma até ele chegar.

## 💧 Hidratação (SSR)

O runtime suporta o processo de "hidratação", em que ele assume o controle de HTML já renderizado pelo servidor (SSR). Em vez de destruir e recriar, o runtime apenas anexa os listeners de evento necessários aos elementos existentes, garantindo um carregamento inicial instantâneo.

## 🔧 Modo de desenvolvimento

O runtime detecta o ambiente pela flag `window.__EQ_DEV__` (definida pelo servidor com base no `IWebHostEnvironment.IsDevelopment()`).

### Recursos exclusivos de desenvolvimento

#### Sistema de logging (`utils/logger.ts`)

Sistema de logging profissional que só imprime em modo de desenvolvimento:

```typescript
import { logger } from './utils/logger';

logger.debug('Boot process started');  // Só em dev
logger.info('Component rendered');     // Só em dev
logger.warn('Deprecated API used');    // Sempre loga
logger.error('Failed to load data');   // Sempre loga
```

Todos os logs recebem o prefixo `[eQuantic.UI]` para facilitar a filtragem.

#### Overlay de erro (`dev/error-overlay.ts`)

Overlay de erro no estilo Next.js que mostra os erros de runtime numa interface em tela cheia (só em desenvolvimento):

- **Captura automática**: erros não tratados e rejeições de promise
- **Stack traces**: contexto completo do erro com informação de origem
- **Suporte a teclado**: aperte `Esc` para fechar
- **UX limpa**: parecido com o overlay de erro do Next.js

O overlay de erro é importado e ativado automaticamente quando `window.__EQ_DEV__ === true`.

### Modo de produção

Em builds de produção:

- `logger.debug()` e `logger.info()` ficam em silêncio
- O overlay de erro nunca é carregado
- Só `logger.warn()` e `logger.error()` escrevem no console
- Custo mínimo de runtime: um núcleo que toda página carrega, cujo tamanho gzip é um orçamento que a suíte de testes impõe, e só os componentes que a página alcança

## 🎨 Ponte de tema

O tema do app é C# tipado no servidor (`IAppTheme`, selecionado via `UseTheme`, veja
[DesignSystem](DesignSystem-pt-BR)). O servidor serializa o tema selecionado em
`window.__EQ_THEME__`, um script que a página liga antes do boot (nada atravessa para o tema do Photon,
que o runtime já traz), e a ponte de tema do runtime
(`shared/theme-bridge.ts`) o adota no boot, para que os pixels do SSR e o rebaixamento do cliente
resolvam os mesmos tokens, e uma troca claro/escuro em tempo de execução vire uma única declaração
`color-scheme`.
