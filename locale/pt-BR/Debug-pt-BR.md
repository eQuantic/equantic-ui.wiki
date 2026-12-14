# Depuração e ferramentas de desenvolvimento

> 🌐 Esta página em: [English](Debug) · **Português** · [Español](Debug-es) · [Français](Debug-fr) · [Deutsch](Debug-de)

O eQuantic.UI oferece ferramentas de depuração profissionais parecidas com as do Next.js, com recursos exclusivos de desenvolvimento que ajudam a identificar e corrigir problemas rapidamente.

## 🔍 Detecção do modo de desenvolvimento

O framework detecta o ambiente automaticamente usando o `IWebHostEnvironment.IsDevelopment()` e o expõe ao browser por:

```javascript
window.__EQ_DEV__; // true em desenvolvimento, false em produção
```

Todas as ferramentas de desenvolvimento são carregadas condicionalmente com base nessa flag.

## 📝 Sistema de logging

O logger fornece logs consistentes e com prefixo, que só saem em modo de desenvolvimento. Ele é do próprio runtime (`src/utils/logger.ts`): o runtime não o exporta, então ele serve ao código de dentro do runtime, não a um app.

### Uso

```typescript
import { logger } from "./utils/logger";   // dentro do código do próprio runtime

// Só em desenvolvimento (silenciado em produção)
logger.debug("Component state:", state);
logger.info("API call completed");

// Sempre loga (mesmo em produção)
logger.warn("Deprecated API used");
logger.error("Failed to load data:", error);
```

### Níveis de log

| Método    | Saída         | Produção    | Prefixo         |
| --------- | ------------- | ----------- | --------------- |
| `debug()` | Console debug | ❌ Silenciado | `[eQuantic.UI]` |
| `info()`  | Console info  | ❌ Silenciado | `[eQuantic.UI]` |
| `warn()`  | Console warn  | ✅ Sempre   | `[eQuantic.UI]` |
| `error()` | Console error | ✅ Sempre   | `[eQuantic.UI]` |

### Filtrando os logs

No DevTools do browser, você pode filtrar pelo prefixo:

```
[eQuantic.UI]
```

### Implementação

O logger está implementado em `src/eQuantic.UI.Runtime/src/utils/logger.ts`:

```typescript
const isDev = typeof window !== "undefined" && window.__EQ_DEV__;

export const logger = {
  debug(...args: any[]) {
    if (isDev) console.debug("[eQuantic.UI]", ...args);
  },

  info(...args: any[]) {
    if (isDev) console.info("[eQuantic.UI]", ...args);
  },

  warn(...args: any[]) {
    console.warn("[eQuantic.UI]", ...args);
  },

  error(...args: any[]) {
    console.error("[eQuantic.UI]", ...args);
  },
};
```

## 🚨 Overlay de erro

Em Development, uma exceção que nada captura abre um overlay em tela cheia no browser, na única
linguagem em que a app foi escrita: cada frame da pilha de chamadas é C#, ou é nomeado como do SDK
(*Desde 0.2.0-preview.66*).

### O que ele mostra

- **O título diz o que foi lançado**: uma exceção que nada capturou é um **Unhandled Runtime Error**,
  e uma que um método assíncrono lançou sem que nada a aguardasse diz isso abaixo da mensagem.
- **Um frame da sua app é o C# dela**: o arquivo e a linha a que o mapa do módulo leva, com o C# em
  volta do primeiro como contexto do código. Um módulo construído sem mapa (uma configuração que não
  é Debug, ou `EQuanticSourceMaps` igual a `none`) é nomeado pelo tipo C#, sem linha.
- **Um frame dentro do SDK é nomeado como do SDK**: pelo arquivo e pela linha do C# do próprio SDK
  onde o C# do SDK foi transpilado para o runtime (`eQuantic.UI.Sheet/Editing/SheetController.cs:412`),
  e pelo módulo do runtime no resto (`eQuantic.UI runtime › shared/lowering`). Esses frames aparecem
  esmaecidos e com a etiqueta `eQuantic.UI`.
- **Um frame de um script que a página não escreveu** (uma extensão do browser, um gerenciador de
  tags) é nomeado pelo host e leva a etiqueta *outside the app*.
- **Nenhum frame aparece como JavaScript**: a pilha de chamadas aparece quando os frames já têm nome,
  e um mapa que não pode ser lido deixa o frame nomeado pelo dono, nunca numa posição de um script.

### Quando a falha é do SDK

Quando o frame que lançou o erro é do SDK, o overlay diz isso acima da pilha de chamadas:

- Sem nenhum frame da sua app na pilha, a falha é do SDK, não da sua app.
- Com um, o overlay o nomeia (`your code at Pages/Home.cs:12`) como a chamada a conferir primeiro: um
  membro do SDK que recebe algo que não pode receber lança dentro do SDK. Se essa chamada estiver
  certa, a falha é do SDK.

Nos dois casos ele oferece **Copy report** e **Open an issue**. O relatório traz a mensagem, a versão
do SDK, o caminho da página (sem a query), o browser e cada frame como o overlay o nomeia: cole-o na
issue.

### Quando ele abre

- Só em Development (`ASPNETCORE_ENVIRONMENT=Development`): uma página servida em qualquer outro
  ambiente nunca o instala.
- Para uma exceção que nada capturou, e para uma que um método assíncrono lançou sem que nada a
  aguardasse.
- Não para o aviso `ResizeObserver loop completed with undelivered notifications` do browser, que um
  redimensionamento da janela pode lançar e que não é falha nem da app nem do SDK.

`Esc` ou **Dismiss** o fecham, e o próximo erro o abre de novo.

### O que torna isso possível

O runtime do SDK carrega um mapa próprio, escrito quando o runtime é empacotado: o que o SDK
transpilou do seu C# leva a esse C#, e o resto ao módulo do runtime. Ele nomeia os arquivos do SDK
pelo lugar deles na árvore de fontes do SDK, não carrega o texto de nenhum, e o servidor o responde em
`/_equantic/runtime.js.map` só em Development. Os módulos da sua app são mapeados pelo seu próprio
build, como descreve [Source maps](#source-maps) abaixo.

## 🛠️ Depurando componentes

### DevTools do browser

Um build Debug escreve um source map ao lado de cada módulo, linkado a partir dele e com o C# de onde
o módulo veio, então o depurador do browser mostra o próprio C#.

**Chrome DevTools:**

1. Abra o DevTools (F12)
2. Vá para a aba **Sources**
3. Encontre o arquivo C# na árvore, nomeado pelo caminho dele dentro do projeto (`Pages/Home.cs`), nunca pelo da máquina de build
4. Ponha breakpoints direto no código C#
5. Inspecione estado, props e variáveis locais

### Source maps

O que o mapa de um módulo carrega é a propriedade `EQuanticSourceMaps`, e o padrão dela segue a
configuração:

| `EQuanticSourceMaps` | Padrão em | O que o build escreve |
| --- | --- | --- |
| `full` | Debug | um mapa ao lado de cada módulo, linkado a partir dele, com o C# dentro, para o depurador do browser |
| `external` | (opcional) | um mapa sem o C# e sem o link, para um serviço de erros que envia os mapas por conta própria; o `debugId` do bun é mantido |
| `none` | todas as outras configurações | nenhum mapa, e nenhum link |

Um mapa com o C# dentro é o código do componente, o corpo de um `[ServerAction]` incluído, e a pasta
de saída é uma raiz web: é por isso que só o Debug escreve um. Diga a propriedade o que disser, um
publish não leva mapa nenhum da saída do compilador. Para guardar mapas de um build publicado,
escreva-os sem o C#:

```xml
<PropertyGroup Condition="'$(Configuration)' == 'Release'">
  <EQuanticSourceMaps>external</EQuanticSourceMaps>
</PropertyGroup>
```

O eqc compõe cada mapa ele mesmo, em C#, sem instalar nada: o bun mapeia o JavaScript para o
TypeScript que o eqc escreveu, o mapa V3 do próprio eqc leva desse TypeScript ao C#, e os dois viram
um mapa só, do JavaScript que o browser roda até o C#. As fontes dele são nomeadas relativas ao mapa e
dentro do projeto, então um depurador mostra o caminho do próprio projeto; um arquivo de fora do
projeto (as fontes de um pacote no cache do NuGet) é nomeado só pelo nome do arquivo. Um módulo
escrito a partir de mais de um arquivo nomeia cada um, com o seu próprio C#: uma classe que adota o
padrão que uma interface fornece leva as linhas desse padrão ao arquivo da interface, onde o depurador
as mostra (*Desde 0.2.0-preview.60*). Um mapa é JSON seja o que for que o C# tenha, um form feed ou
qualquer outro caractere de controle num comentário inclusive (*Desde 0.2.0-preview.60*). Um mapa
`full`, resumido:

```json
{
  "version": 3,
  "sources": ["../../Pages/Home.cs"],
  "sourcesContent": ["…o C# de Pages/Home.cs…"],
  "mappings": "AAAA;AACA;..."
}
```

Cada instrução tem um segmento próprio (*Desde 0.2.0-preview.58*): um frame ou um breakpoint cai na
instrução de C# que lançou ou em que foi posto, não na primeira linha do seu método. Uma linha que o
compilador escreve por conta própria pertence à instrução que a produziu: o `else if` de um switch
com padrões aponta para o seu `case`, o dispose de um `using` para o `using`, a condição de um `do`
para ela mesma, e as instruções de uma função local e a expressão de um membro com corpo de
expressão para as suas próprias linhas. O bloco de uma lambda também mapeia instrução por instrução
(*Desde 0.2.0-preview.60*), e o que vem depois do bloco na linha em que ele fecha volta a apontar
para a instrução. Isso vale para uma lambda passada a um método de instância ou estático do próprio
app, a um método da própria lista (`ForEach`, `Find`, `Exists`…) ou a `Where`, `Select`, `Any`,
`All`, `Aggregate` e os outros operadores LINQ escritos como uma forma só, para uma lambda numa
expressão de coleção (`children: [ … ]`), e para uma guardada numa variável local, numa função
local ou num `delegate`; e, desde a mesma versão, para uma dentro de um membro com corpo de
expressão, de uma criação de objeto, de um inicializador de objeto ou de coleção ou de um objeto
anônimo. Cada instrução de um corpo que tem um parâmetro `out` ou `ref` também aponta para a sua
própria linha. Esse corpo roda dentro de uma arrow que o compilador acrescenta, então uma pilha lida
no browser tem um frame a mais que a do .NET entre o lançamento e quem chamou. Nos outros casos, o
bloco de uma lambda aponta, por enquanto, para a instrução que a contém: passada a um método de
extensão, a um delegate ou por `?.`, dada a `First`, `Count`, `Sum`, `OrderBy`, `GroupBy` e os
outros operadores com tradução própria.

Isso permite:

- Pôr breakpoints em código C#
- Percorrer a lógica C# passo a passo
- Inspecionar os nomes de variáveis do C#
- Ver os números de linha originais nos stack traces

### Inspeção de componentes

Em Development, o app shell põe três helpers em `window.__EQ_DEBUG`; uma página servida em qualquer
outro ambiente não tem nenhum:

```typescript
// No console do browser
window.__EQ_DEBUG.getState();  // window.__INITIAL_STATE__: os campos que o servidor preencheu, um mapa por componente
window.__EQ_DEBUG.getConfig(); // window.__EQ_CONFIG: a configuração que o servidor entregou à página
window.__EQ_DEBUG.reload();    // recarrega a página
```

`getState()` responde `undefined` numa página para a qual o servidor não preencheu nada. Nenhum elemento
leva de volta ao seu componente, então o estado e as props vivos de um componente são lidos onde o
depurador para: ponha um breakpoint no C# dele, como descreve [DevTools do browser](#devtools-do-browser) acima.

### O que a primeira carga fez com o HTML do servidor

*Desde **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="__EQ_HYDRATION__" src="src/eQuantic.UI.Sdk/Resources" -->

Quando uma página está na tela, o runtime escreve em `window.__EQ_HYDRATION__` o que a primeira
carga fez com o HTML que o servidor mandou. Leia no console do navegador quando uma página aparece
certa ao ser servida e errada um instante depois:

```js
window.__EQ_HYDRATION__
// { page: "Catalogue", routed: "Catalogue", hydrated: false,
//   drewOver: ["the client's tree did not match the server's markup"], warnings: [],
//   differences: [{ kind: "text", where: "main > p:nth-child(2)", server: "3 items", client: "4 items" }] }
```

- `page` é a página que o servidor desenhou, e `routed` a que o roteador escolheu para a URL. Dois
  nomes diferentes querem dizer que o servidor e o navegador discordam da rota.
- `hydrated` é true quando o navegador adotou o HTML do servidor, e false quando desenhou a página
  por cima dele. `drewOver` diz por quê.
- `differences` aponta cada lugar em que a árvore do cliente e o HTML do servidor disseram coisas
  diferentes: um texto, um atributo, ou um elemento que só o servidor escreveu, com o caminho até ele.

Nada no runtime lê o registro de volta. O [`HydrationAssert`](Testing-pt-BR#uma-página-que-hidrata) o lê no teste de uma página,
e falha com as mesmas diferenças.

## 🧪 Testes e depuração

### Testes de integração com o Playwright

Para depurar problemas de renderização entre SSR e CSR:

```typescript
test("SSR matches CSR", async ({ page }) => {
  // Pega o HTML do SSR
  const ssrResponse = await page.goto("http://localhost:5000");
  const ssrHtml = await ssrResponse.text();

  // Espera a hidratação do CSR
  await page.waitForLoadState("networkidle");
  const csrHtml = await page.content();

  // Compara
  expect(normalizeHtml(ssrHtml)).toBe(normalizeHtml(csrHtml));
});
```

### Depuração no servidor

Depure o código C# normalmente com o Visual Studio ou o VS Code:

1. Ponha breakpoints nos arquivos `.cs`
2. Rode com o depurador anexado: `dotnet run`
3. Os breakpoints são atingidos durante:
   - A renderização no servidor (SSR)
   - As invocações de Server Action
   - A compilação dos componentes

### Depuração de rede

Monitore os Server Actions no DevTools do browser:

1. Abra a aba **Network**
2. Filtre por `_equantic/actions`
3. Inspecione:
   - A carga da requisição (nome do método, argumentos)
   - Os dados da resposta
   - As informações de tempo
   - Os erros (com stack traces)

### Depuração de provedores de asset

Ao usar `IRequireAssets`, verifique se as dependências estão sendo injetadas corretamente:

1.  **Inspecione a fonte**: abra o "Ver código-fonte da página" no browser e procure pelas tags de script/estilo.
2.  **Aba Network**: confira se as URLs externas (por exemplo, CDNs) estão carregando com sucesso (Status 200).
3.  **Deduplicação**: verifique se vários componentes não injetaram o mesmo script duas vezes.
4.  **Ordem**: as folhas de estilo devem aparecer antes dos scripts para a renderização correta.

### Assets na renderização no servidor (SSR)

Se os assets estiverem faltando no HTML inicial:

1.  Verifique se o componente implementa `IRequireAssets`.
2.  Garanta que o `AddUI()` é chamado no `Program.cs`.
3.  Confira se a `AssetCollection` está reunindo os assets corretamente durante a passada de render.

## 📊 Depuração de performance

### Performance em tempo de execução

O runtime não registra métricas de performance próprias, nem em Development nem em qualquer outro
ambiente: não há chave para ligar nem tabela para ler. Faça o profiling de uma página com as ferramentas
do próprio browser, como o painel **Performance** do Chrome DevTools.

### Performance de build

Monitore os tempos de compilação:

```bash
dotnet build -v:detailed
```

Procure por:

- A duração do target `CompileEQuanticUI`
- O número de componentes compilados
- O tempo de geração do TypeScript
- O tempo de empacotamento do Bun

## 🔧 Problemas comuns

### O runtime.js não carrega

**Sintoma**: o `boot()` nunca executa, `GET /_equantic/runtime.js` devolve 404

**Solução**: quem responde o browser é o Server, não o arquivo em `wwwroot/_equantic/`: o `app.MapUI()` mapeia `/_equantic/runtime.js` para o bundle que o assembly **eQuantic.UI.Server** embarca. Um 404 vem ou desse endpoint, e aí a resposta lista os recursos que o assembly carrega, ou de endpoint nenhum, então confira que o `app.MapUI()` roda. A cópia do próprio build, `wwwroot/_equantic/runtime.js`, tem os mesmos bytes, para as ferramentas que carregam os módulos fora de um servidor; o target `CopyEQuanticRuntime` a tira do pacote Server, e o build falha com "the served runtime was not found" quando não consegue (veja [Arquitetura de pacotes](PackageArchitecture-pt-BR))

```bash
# A cópia vem do pacote Server (não do SDK)
ls ~/.nuget/packages/equantic.ui.server/<version>/tools/runtime/

# Force a reconstrução
dotnet clean
dotnet build -v:n
```

### Tokens de tema faltando no CSR

**Sintoma**: o HTML renderizado no servidor está tematizado, mas a renderização no cliente não

**Causa raiz**: o blob da ponte de tema não foi adotado no boot

**Solução**:

1. Verifique se o runtime.js carrega antes dos scripts dos componentes
2. Procure no console do browser por `[eQuantic.UI] Boot process started`
3. Inspecione `window.__EQ_THEME__` no console - deve conter o tema serializado

### Source maps não funcionam

**Sintoma**: não dá para depurar o código C# original no DevTools do browser

**Solução**:

1. Construa em Debug, ou defina `EQuanticSourceMaps` como `full`: um build em qualquer outra configuração não escreve mapa, e um mapa `external` não é linkado a partir do módulo, então o browser não o encontra sozinho
2. Confira se os arquivos `.map` existem em `wwwroot/_equantic/`
3. Ligue os source maps nas configurações do DevTools do browser
4. Limpe o cache do browser e reconstrua
5. Um frame que para no intermediário TypeScript (`obj/eQuantic/ts/…`) vem de um mapa que o eqc não conseguiu compor, e o eqc reporta cada um no log do build ("… leads to the TypeScript only")

### O overlay de erro não aparece

**Sintoma**: uma exceção chega ao console do browser, mas nenhum overlay abre

**Verificações**:

1. A app está rodando em Development? A página registra `[eQuantic.UI] Running in DEVELOPMENT mode` no console quando está.
2. É o aviso `ResizeObserver loop` do browser? O overlay o ignora de propósito: não é erro da app nem do SDK.
3. A pilha de chamadas nomeia seus módulos mas nenhuma linha de C#: construa em Debug, ou defina `EQuanticSourceMaps` como `full`.

## 🎯 Boas práticas

### Fluxo de desenvolvimento

1. **Use o logger à vontade**: adicione logs de depuração durante o desenvolvimento, eles são de graça em produção
2. **Teste os dois modos**: sempre teste com o ambiente `Development` e `Production`
3. **Monitore a rede**: deixe a aba Network do DevTools aberta para pegar Server Actions que falharam
4. **Os source maps vêm com o Debug**: um build Debug os escreve (lá o `EQuanticSourceMaps` é `full`), então não há nada para ligar
5. **Use o overlay de erro**: não suprima os erros, deixe o overlay mostrá-los

### Depuração em produção

Para problemas em produção:

1. **Logs do servidor**: confira os logs do ASP.NET Core para erros de Server Action
2. **Console do browser**: só os logs de `warn` e `error` aparecem
3. **Sentry/AppInsights**: integre serviços de rastreamento de erros
4. **Source maps**: um publish não leva nenhum. Construa com `EQuanticSourceMaps=external` e envie os mapas que ele escreve em `wwwroot/_equantic/` para o seu serviço de rastreamento de erros; nunca sirva um mapa `full` a partir de uma raiz web, porque ele é o código do componente

### Checklist de depuração

Antes de reportar problemas:

- [ ] Conferir o console do browser por erros
- [ ] Verificar se `window.__EQ_DEV__` é verdadeiro (dev) ou falso (prod)
- [ ] Confirmar que o runtime.js carrega (aba Network)
- [ ] Conferir o blob da ponte de tema (`window.__EQ_THEME__`)
- [ ] Testar com o cache do browser desligado
- [ ] Tentar em modo anônimo/privado
- [ ] Comparar o HTML do SSR com o do CSR
- [ ] Conferir a saída do MSBuild por avisos
- [ ] Verificar se os pacotes NuGet estão nas versões corretas

## 📚 Documentação relacionada

- [Arquitetura do runtime](Runtime-pt-BR) - entendendo o sistema de runtime
- [Fluxo de build](BuildFlow-pt-BR) - como a compilação e o empacotamento funcionam
- [Performance](Performance-pt-BR) - técnicas de otimização
