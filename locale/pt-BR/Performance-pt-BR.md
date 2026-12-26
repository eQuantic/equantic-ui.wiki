# Performance e Otimização

> 🌐 Esta página em: [English](Performance) · **Português** · [Español](Performance-es) · [Français](Performance-fr) · [Deutsch](Performance-de)

O foco do **eQuantic.UI** é entregar uma experiência de Single Page Application (SPA) com overhead
mínimo, aproveitando o poder do C# para gerar código de frontend altamente otimizado.

## 🚀 Reconciliação e Virtual DOM

O sistema de Virtual DOM foi desenhado para ser eficiente e antecipar mudanças de estado.

### Estratégia de diffing (algoritmo Keyed LIS)

O algoritmo de reconciliação usa uma estratégia eficiente de **Keyed Diffing** baseada no algoritmo
da **maior subsequência crescente** (Longest Increasing Subsequence, LIS).

- **Propriedade Key**: a propriedade `key` identifica elementos entre renders. Elementos com a mesma
  key são reaproveitados e atualizados no lugar.
- **Otimização por LIS**: quando elementos são reordenados, o algoritmo calcula a maior subsequência
  crescente para minimizar movimentos no DOM. Só os elementos fora da LIS precisam se mover.
- **Otimização de prefixo/sufixo**: prefixos e sufixos comuns são processados primeiro, sem diffing
  complexo, melhorando a performance das operações típicas de lista (append, prepend).
- **Eficiência de memória**: elementos que não se movem preservam o estado do browser (foco de
  input, posição de scroll etc.).

## 🧠 Gestão de recursos (memória)

Vazamentos de memória são mitigados pelo uso inteligente de referências fracas e limpeza automática.

### Rastreamento de event listeners

Os listeners são rastreados com `WeakMap<HTMLElement, Map<string, EventHandler>>`.

- **Referências fracas**: o `WeakMap` permite que elementos do DOM sejam coletados pelo Garbage
  Collector quando removidos da árvore, mesmo que o framework ainda tenha referências internas aos
  handlers deles.
- **Limpeza automática**: ao remover um componente, o reconciliador tenta desconectar os listeners
  explicitamente, mas o `WeakMap` funciona como rede de segurança contra vazamentos em ciclos de
  vida complexos.

## 📦 Bundling e carregamento

### Estratégia híbrida com Bun

O SDK usa um binário **Bun** embarcado para processar a saída final.

- **Performance de build**: o Bun processa arquivos TS/JS até 10× mais rápido que ferramentas
  baseadas em Node.js.
- **Tree-shaking**: código morto é removido automaticamente durante o build.
- **Minificação**: os scripts são entregues comprimidos.

### CSS atômico, com o mesmo nome dos dois lados

Um estilo é um valor abstrato em C# (`BoxStyle`, props de layout, papéis), nunca CSS. O realizador web
transforma cada propriedade numa classe ATÔMICA deduplicada, nomeada por um hash do valor (a mesma
regra FNV no servidor (`StyleAtomizer`) e no browser (`style-atomizer.ts`)), então a marcação que o
SSR escreveu e a árvore que o cliente monta nomeiam uma classe para um estilo, e a hidratação não
reescreve nada.

- **Uma regra por valor distinto**: cem cards com um estilo compartilham as classes dele em vez de
  repetir cem strings de estilo inline.
- **Nenhuma folha para buscar**: o servidor escreve as regras que a página usa na própria página
  (`<style id="eq-atomic">`), e o browser acrescenta uma regra a essa mesma folha na primeira vez que a
  árvore precisa de uma classe que a página não tinha.
- **Sem layout shift vindo do estilo**: as classes que o servidor renderizou são as que o cliente mantém.

### Code splitting

- **Chunks por página**: cada página é o próprio módulo, que o boot importa na primeira navegação até
  ela, e o que duas ou mais páginas compartilham é um chunk que o bun separa uma vez. O usuário baixa
  apenas o necessário para a rota atual. O documento pré-carrega os módulos que sua página alcança, então um primeiro carregamento busca o grafo
  inteiro de uma vez, e não um import por vez.
- **Lazy loading**: componentes e bibliotecas complexos podem ser carregados sob demanda.

### O que uma página baixa, medido

*Desde **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="runtime.modules.json" src="src/eQuantic.UI.Server" -->

Medido em 2026-12-12 na `main` em `b0bda507e`. O runtime que uma página carrega primeiro é o núcleo dele, o
`runtime.js` e os chunks que ele importa estaticamente; cada arquivo é medido sozinho e os tamanhos somados (cru,
`gzip -9`, `brotli -q 11`):

| | Arquivos | Cru | gzip | Brotli |
|---|---:|---:|---:|---:|
| `runtime.js` como a 0.2.0-preview.80 o publicou, com toda a biblioteca de componentes dentro | 1 | 1,735,683 | 425,369 | 336,697 |
| O núcleo na `main` | 7 | 574,475 | 179,689 | 155,027 |

São 58% a menos em gzip. Duas mudanças fizeram a maior parte: todo local renomeado curto enquanto toda classe e função
mantém o nome (61,543 bytes em gzip), e a biblioteca de componentes saindo do núcleo (185,792), de modo que um
componente é um módulo que a página baixa onde o alcança.

O que cada página do sample do dashboard baixa, construído em Release e servido em Production, medido com o
`scripts/measure-page-downloads.py`, que segue os imports estáticos que um navegador segue e busca cada módulo como o
servidor o responde. Bytes em gzip, e entre parênteses o número de módulos:

| Página | Primeira carga antes | Primeira carga na `main` | Chegando de `/` antes | Chegando de `/` na `main` |
|---|---:|---:|---:|---:|
| `/` | 551,102 (4) | 323,601 (65) | — | — |
| `/code` | 549,662 (4) | 402,433 (50) | 8,787 (1) | 129,260 (20) |
| `/sheet` | 542,112 (4) | 437,683 (52) | 1,237 (1) | 164,730 (23) |
| `/markdown` | 543,571 (4) | 316,956 (64) | 2,696 (1) | 40,880 (29) |
| `/azulejo` | 548,063 (6) | 279,171 (30) | 7,188 (3) | 6,218 (1) |

"Antes" é a `main` em `147d61f9a`, antes de a biblioteca sair do núcleo. Uma primeira carga fica de 19% a 49% mais leve.
Chegar a uma página que constrói um motor custa mais do que custava, porque a página inicial não baixa a biblioteca
inteira antes dela, e uma visita que abre `/` e depois `/sheet` ainda baixa menos no total (488,331 bytes) do que `/`
sozinha baixava antes. Cada passo desde a 0.2.0-preview.80, os tamanhos cru e Brotli, e como repetir a medição estão no
[docs/SERVED-RUNTIME-GROWTH.md](https://github.com/eQuantic/equantic-ui/blob/main/docs/SERVED-RUNTIME-GROWTH.md#measured-again-after-2196-2240) do repositório.

#### Comprimido uma vez, quando foi construído

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class PublishedCopies" src="src/eQuantic.UI.Server" -->

O runtime e os módulos de um app publicado saem em uma cópia comprimida quando foram construídos, em Brotli ou em gzip
no melhor nível, e nada os comprime de novo por requisição. O app não escreve nada para isso. Os 23 módulos que o `/`
do app do benchmark carrega, publicado e servido em Production no Kestrel (bytes):

| O navegador aceita | Comprimido ao responder | Comprimido uma vez |
|---|---:|---:|
| Brotli | 212,569 | 180,830 |
| gzip | 292,793 | 210,259 |

Um módulo só é respondido com uma cópia depois de o servidor ler que a cópia é daquele módulo. Um módulo trocado em uma
pasta publicada é comprimido ao responder, então o navegador nunca roda o código do arquivo que estava ali antes.

### O que o documento de uma página leva

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class ShellResources" src="src/eQuantic.UI.Server" -->

O documento de uma página responde a um visitante. Ele leva o que só aquela página tem: o markup, as regras atômicas que esse markup usa, o estado
para a hidratação e as strings. Os dados de um tema que o runtime ainda não traz são um arquivo que o
navegador busca uma vez e guarda. A folha de estilo do shell (o quadro, as fontes e a folha do tema) fica no
documento, então a primeira pintura não espera nada. O que toda caixa e todo controle declaram igual é uma classe do seu tipo (`eq-box`,
`eq-press`) em vez de duas ou sete atômicas em cada um, e o nonce só é escrito onde uma política o lê.

Os documentos do app do benchmark, servidos em Production (bytes, sem compressão):

| Rota | 0.3.0-preview.1 | 0.3.0-preview.2 | linkada, páginas seguintes | Blazor Server |
|---|---:|---:|---:|---:|
| `/` | 138,492 | 112,857 | 97,292 | 29,937 |
| `/grid` | 1,609,146 | 1,312,925 | 1,297,360 | 333,822 |
| `/form` | 56,721 | 40,368 | 24,803 | 7,495 |

Todo documento leva a folha de estilo do shell (15,565 bytes aqui), então a primeira pintura não espera outra
requisição: no 4G fraco do benchmark, uma folha linkada deixava a primeira pintura de uma página fria cerca de duas
vezes mais tarde. Um app que chama `UseLinkedShellStylesheet()` poupa esses bytes em toda página depois da primeira,
que linka o arquivo do cache do navegador, ao custo de um cookie (veja [ServerIntegration](ServerIntegration-pt-BR#htmlshelloptions)).

O que sobra é sobretudo as classes atômicas do markup: uma caixa usa uma classe por declaração, e em
`/grid` isso é três quartos do markup. Toda rota do sample do dashboard tem o tamanho do seu documento
registrado no repositório, e a suíte falha quando um cresce além dele (`DocumentBudgetTests`).

#### Comprimido quando nada nele é do visitante

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class AnonymousAnswerCompression" src="src/eQuantic.UI.Server" -->

Um documento sai comprimido para uma requisição que não leva credencial nenhuma, a de um crawler ou a de um visitante
que não fez login, e como está para uma requisição que leva uma ([ConfigureCompression](ServerIntegration-pt-BR#configurecompression)).
Os documentos do app do benchmark no fio, servidos em Production no Kestrel (bytes):

| Rota | Como está | Brotli | gzip |
|---|---:|---:|---:|
| `/` | 111,514 | 10,866 | 15,762 |
| `/grid` | 1,311,582 | 57,444 | 99,608 |
| `/form` | 39,025 | 8,553 | 11,644 |

Um visitante com login continua recebendo a primeira coluna. O Brotli é escrito na qualidade 4: na qualidade 1,
alimentado nos pedaços de cerca de 4 KB que a compressão de respostas do ASP.NET Core escreve, `/` saía com 21,147 bytes
e `/grid` com 209,987, maiores que em gzip, e todo navegador escolhe o Brotli primeiro.
