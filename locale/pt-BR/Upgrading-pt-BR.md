# Atualizar de versão

> 🌐 Esta página em: [English](Upgrading) · **Português**

O que cada release MUDOU debaixo de você, versão a versão — os erros de compilação que vai
encontrar e a resposta de uma linha para cada um.

Cada entrada aqui foi encontrada por uma app real ao atualizar, não derivada de um changelog. Uma
quebra que custou uma hora a alguém e nunca foi escrita custa a mesma hora à próxima pessoa.

Cada entrada abre com **o que ficou mais simples**, porque uma página que só lista quebras nunca diz
se valeu a pena atualizar.

---

## Para 0.3.0-preview.4

**O que ficou mais simples.**
- **O foco de um campo é o mesmo objeto que o de um botão:** os campos de texto, número, dinheiro, data e busca recebem `focusNode:` e `autofocus:`, um editor de código e uma planilha guardam um `FocusNode`, e um só gerente decide todos eles na web e no Photon, então um formulário devolve o teclado ao campo que recusou com `_email.RequestFocus()` ([O foco de um campo é um nó](Interaction-pt-BR#o-foco-de-um-campo-é-um-nó)). (#1900)

### O foco de um campo e o de um editor são um `FocusNode`

*Desde **0.3.0-preview.4***  <!-- eq:since 0.3.0-preview.4 symbol="FocusNode FocusNode { get; }" src="src/eQuantic.UI.Primitives" -->

O que mandava um campo tomar o teclado, o que ouvia isso e com o que se pedia a um editor são agora do nó:

| Antes | Agora |
|---|---|
| `TextEntry(…, autofocus: true)` | `Focus(autofocus: true, child: TextEntry(…))` |
| `TextEntry(…, onFocusChanged: F)`, `TextInput(…, onFocusChanged: F)` | `Focus(onFocusChange: F, child: TextEntry(…))`, e o mesmo em volta de um `TextInput` |
| `CodeSurface(…, autofocus: true)` | `Focus(autofocus: true, child: CodeSurface(…))` |
| `editor.RequestFocus()`, e o de uma planilha, da barra de fórmulas e da caixa de nome dela | `editor.FocusNode.RequestFocus()` |
| `sheet.HasKeyboard` | `sheet.FocusNode.HasFocus` |

O `TextInput`, o `CodeEditor` e os outros que tinham um `autofocus` o mantêm. Um modelo do próprio app que implementa
`ICodeSurfaceModel` ou `ISheetSurfaceModel` guarda um `FocusNode` no lugar de `FocusVersion` e `FocusChanged`, e ouve o
`Changed` dele.

**O que muda para o app sem erro nenhum:**

- Um autofocus deixa o teclado com quem está digitando. Um campo mostrado enquanto a pessoa digita em outro o tomava, e agora
  o app pede, com o `RequestFocus()` do nó do campo. Ele o toma de um botão, seja qual for o controle que pede, onde o
  `Focus(autofocus: true)` o deixava com um do mesmo escopo.
- O `onFocusChange` ouve a janela perder o teclado e recebê-lo de volta, em volta de qualquer controle.

## Para 0.3.0-preview.3

**O que ficou mais simples.**
- **Um seletor de claro e escuro fica certo em todo alvo:** um componente lê o modo em que o app desenha como `context.AppMode` e é construído de novo quando ele muda, seja o app, outra parte dele ou o sistema da pessoa quem o mudou, então um seletor não guarda campo e não adivinha nada ([Um componente mostra o modo](DesignSystem-pt-BR#um-componente-mostra-o-modo)). Um modo que o app aplicou vale até o app aplicar outro, `Apply(null)` volta a seguir o sistema, e um app no iOS ou no Android passa a obedecer ao seu próprio seletor. (#2613, #2614)
- **O editor de código busca por padrão e substitui:** a barra de busca aceita diferenciar maiúsculas, palavra inteira
  e uma expressão regular na sintaxe do .NET, o ⌥⌘F (Ctrl+H) a abre com um campo de substituição, e substituir todos é
  um passo só de desfazer, na web e no Photon ([Editor de código](CodeEditor-pt-BR#buscar-por-padrão-e-substituir)). Um
  app que desenha um `CodeEditor` não escreve nada para isso. (#1120)
- **O texto segue o tamanho da pessoa como cada linguagem de design declara:** um papel diz como cresce (`TypeScaling`: a curva da própria plataforma, um crescimento com teto ou uma tabela de tamanhos), e a web segue o tamanho de texto do browser sem script ([Como um papel cresce](DesignSystem-pt-BR#como-um-papel-cresce-com-o-tamanho-de-texto-da-pessoa)). Um app sem estilos próprios não escreve nada. (#343)
- **Um toque fica onde você o põe na web:** um `Pressable` dentro de um `Positioned` está no deslocamento que você deu, em
  cada borda, e um `Box` em volta de um tem a altura do que o toque contém, como no Photon. (#2763)
- **Um cartão é agarrado por qualquer parte dele:** na web, um `Sortable`, um `DragItem`, um `Draggable` ou um reconhecedor do
  próprio app segue um mouse que começa numa imagem ou num link. Antes o navegador tomava esse toque para um arrasto
  dele. (#2757)
- **Uma página nunca nomeia o que o browser não tem:** o build recusa um tipo de um pacote do SDK de que o browser não
  tem nada, na linha que o nomeia, onde a página era desenhada pelo servidor e parava no browser. (#2552)
- **Um array retangular funciona numa página:** `int[,]` e toda dimensão acima guardam cada elemento, leem e gravam
  pelos índices e respondem `Length`, `Rank` e `GetLength` como o .NET. (#2651)
- **Um app Photon compõe os próprios componentes sem `new`**, como um app web, e os dos projetos que ele referencia, então um arquivo que os dois apps partilham lê-se igual em cada um. Uma classe `[FormModel]` também ganha ali o formulário dela ([Num app Photon também](DeclarativeSurface-pt-BR#num-app-photon-também)). (#2744)
- **Um diálogo seu começa e termina onde deve, com uma palavra:** `Focus(autofocus: true)` em volta de qualquer controle diz onde uma camada começa, e a web e o Photon devolvem o foco pelas mesmas regras, inclusive ao botão que ficou no lugar do que o diálogo apagou ou desabilitou ([Uma camada começa onde o `Focus` diz](Interaction-pt-BR#uma-camada-começa-onde-o-focus-diz)). (#1899)
- **Uma planilha calcula 113 funções, com os nomes na língua da página:** o `FormulaCatalog.Standard` soma às 42 primeiras
  as estatísticas com condições (`SUMIFS`, `COUNTIF`), texto, datas (`EDATE`, `NETWORKDAYS`) e buscas (`VLOOKUP`,
  `XLOOKUP`, `INDEX`), e quem está no Brasil digita e lê `=SOMA(1,5;2)` onde a célula guarda `=SUM(1.5,2)`, na web e no
  Photon ([Fórmulas](Formulas-pt-BR#os-outros-níveis)). Uma planilha com `new FormulaCalculator()` não escreve nada para
  isso. (#989)
- **Uma lista, uma árvore ou uma célula de tabela é uma chamada de fábrica:** `ListItem(name, address, leading: Avatar(name))`,
  `ListView(count, 44, RowFor, overscan: 5)` e `TreeView(roots, width: SizeValue.Fixed(240))`, onde uma tela escrevia um
  inicializador. (#2145)
- **Um valor atrás de uma interface chega ao componente:** uma interface marcada com `[NotAService]` é um argumento como qualquer outro, na factory e no navegador, onde antes se perguntava ao container ([Uma interface que é um valor](Capabilities-pt-BR#uma-interface-que-é-um-valor)). (#2070)
- **O texto de uma tabela fica na sua coluna:** o que uma célula ou um título de uma `DataTable` desenha para além da sua
  coluna é cortado na borda dela, na web e no Photon, onde antes passava por cima da coluna seguinte numa janela estreita.
  Um menu, uma lista ou uma dica aberta numa célula continua a aparecer inteira
  ([O que não cabe na coluna é cortado](ListsAndData-pt-BR#o-que-não-cabe-na-coluna-é-cortado)). Um app não escreve nada
  para isso. (#2681)
- **Uma tabela lê-se inteira num telefone:** uma `DataTable` mais larga do que o seu espaço rola de lado, os títulos e as
  linhas juntos, na web e no Photon, e uma coluna flexível mantém uma largura mínima em vez de encolher até nada
  ([Uma tabela mais larga do que o seu espaço rola de lado](ListsAndData-pt-BR#uma-tabela-mais-larga-do-que-o-seu-espaço-rola-de-lado)).
  Um app não escreve nada para isso. (#2722)
- **Uma coluna flexível de grade com largura mínima:** `GridTrack.Flex(1, min: 320)`
  ([Uma coluna flexível que mantém uma largura mínima](LayoutLinksAndOverlays-pt-BR#uma-coluna-flexível-que-mantém-uma-largura-mínima)).
  (#2722)
- **Um leitor acompanha o cursor por um código longo:** o TalkBack e o Narrator recebem o texto inteiro de um editor de código e leem a linha, a palavra ou o caractere que o cursor atravessou, onde quer que ele esteja ([Um leitor acompanha o cursor por um código longo](Photon-pt-BR#um-leitor-acompanha-o-cursor-por-um-código-longo)), e no Android um slider, um combobox e um campo que ninguém está editando voltam a dizer o seu valor ao lado do nome.
- **Um iPhone lê o que o app declara sobre si:** um fato em `builder.Bundle` chega ao Info.plist do telefone como chega
  ao de um Mac, sobre o nome e a versão que o .NET for iOS escreve por conta própria, e o compilador nomeia a linha que
  declara um que só um Mac lê ([Photon](Photon-pt-BR#o-que-um-iphone-lê-disso)). (#878)
- **Um app nativo declara o id uma vez:** `EqBundleId` chega ao Mac, ao iPhone e ao Android, e um app que não declara
  nenhum constrói em cada um deles ([Um id só em toda plataforma](Photon-pt-BR#um-id-só-em-toda-plataforma)). (#2798)
- **Uma página guarda o seu navegador de rotas, ou o controller de um editor, num campo:** um objeto que cada lado cria
  para si fica com o lado que o criou, onde atravessava com o que a página carregou e impedia a página de começar
  ([Um objeto que cada lado cria fica com ele](ServerIntegration-pt-BR#um-objeto-que-cada-lado-cria-fica-com-ele)). (#2771)
- **Uma classe sua numa página que carrega dados:** o objeto do navegador mantém os métodos e o que o construtor lhe deu, com
  as listas que guarda, e recebe o que o servidor carregou, onde o primeiro método que lia uma delas lançava
  ([Uma classe sua volta como era](ServerIntegration-pt-BR#uma-classe-sua-volta-como-era)). (#2922)
- **Um app de iPhone que tem um Info.plist próprio fica com os dois lados de uma lista:** os esquemas a que ele responde, os
  que ele consulta e o que o aparelho precisa ter são os do arquivo e os que o app declara em C#, que antes tomavam o lugar
  dos do arquivo ([Photon](Photon-pt-BR#um-app-de-iphone-que-tem-um-infoplist-próprio)). (#2658)
- **`UseNetworkStatus()` funciona no Android:** o app tem a permissão, e inicia
  ([Capacidades](Capabilities-pt-BR#o-estado-da-rede-não-pergunta-a-ninguém)). (#2689)
- **Um teste lê se um botão está ligado:** `Announcement.Selected` responde por um botão que alterna, um chip de filtro
  ou um `Pressable` cujo `selected` é declarado, onde era sempre null, e `PhotonTester.Semantics` lista o que o Photon
  anuncia, onde o VoiceOver, o TalkBack e o Narrator agora também ouvem esse estado
  ([Testes](Testing-pt-BR#se-um-botão-está-ligado)). (#2624)
- **Um quadro do Photon custa o que ele pinta:** cada desenho sombreia só os pixels que o seu comando alcança, onde antes sombreava a superfície inteira, no Metal e no Vulkan. O app não escreve nada para isso. (#2608)
- **Os tipos de um botão são o tema que declara:** `ButtonTheme.Container` tem o visual inteiro de cada variante, em repouso, no hover, com foco, pressionado e desabilitado, com cores que nomeiam os papéis do tema, e o `MaterialTheme` desenha os botões preenchido, tonal, contornado, de texto e elevado do Material ([O visual inteiro de uma parte](DesignSystem-pt-BR#o-visual-inteiro-de-uma-parte-e-as-receitas-de-um-botão)). (#2568)
- **Uma classe desenha uma declaração:** um valor que vem de dados, o endereço de uma imagem acima de tudo, não desenha mais com a regra de outro estilo nem lhe empresta a sua, no servidor e no navegador ([Uma classe desenha uma declaração](Styling-pt-BR#uma-classe-desenha-uma-declaração)). O app não escreve nada para isso. (#1947)
- **Um botão, um checkbox, um chip, um pressable ou um link é uma chamada:** `Button("Save", onPressed: Save, disabled: !valid)`,
  `Checkbox(any, ToggleAll, "Select all", indeterminate: some)` e `Link("/docs", title, keepsPosition: true)`, onde uma
  tela escrevia um inicializador. (#2143)
- **Um desenho em escala mantém todas as linhas:** um `Icon`, um `Vector`, um `Drawing` e o texto de um campo são rasterizados nos pixels do dispositivo em que são desenhados, onde uma escala em volta deles, ou uma caixa de tamanho fracionário, repetia ou perdia uma linha e toda borda dava um degrau na mesma altura. Num Mac e num iPhone as palavras de um campo também sobem até um ponto, para a linha em que ficam as de um `Text`. Um app não escreve nada para isso. (#2430)
- **O desfoque da própria caixa é desenhado em todos os alvos:** `BoxStyle.Blur` só era desenhado no navegador, e uma janela nativa mostrava a mesma caixa nítida. O Photon agora o desenha, com o raio que o navegador desenha ([O desfoque da própria caixa](Styling-pt-BR#o-desfoque-da-própria-caixa)). Um app não escreve nada para isso. (#2914)
- **Uma área de rolagem abre onde lhe dizem e fica onde está em todo alvo:** `ScrollView.Offset` é onde ela começa, e uma
  construída de novo com outro offset fica onde está, tenha a pessoa rolado ou não. (#2641)
- **Um `ref` e um `out` são a variável de quem chama no navegador:** um construtor, uma lambda, um delegate e uma extensão
  sobre `ref` a escrevem como um método escreve, na hora e por todos os nomes que ela tem
  ([Recursos suportados](SupportedFeatures-pt-BR)). Um `in` também lê essa variável, e não mais o valor que ela tinha
  quando a chamada foi feita. O app não escreve nada para isso. Uma chamada agora para o build (EQ2008), onde respondia
  outro valor que o do .NET: o método de uma struct que recebe a variável de que essa struct é membro,
  `box.Cell.Both(ref box)`. Entregue uma variável local e atribua de volta. (#2652, #2960)
- **Um teste desenha o que a página carregou depois de um toque também:** `ComponentTester` guarda os dados do servidor de
  uma página nos quadros seguintes, pela regra que o navegador segue, onde um componente sem estado voltava aos seus
  valores padrão. Um teste que afirmava esses valores padrão depois de um toque agora lê os dados
  ([Testing](Testing-pt-BR#um-toque-muda-a-página)). (#2726)
- **O que a base de uma biblioteca de classes carrega chega ao navegador:** um componente do app pode derivar de uma classe
  de uma biblioteca que carrega no servidor, ou colocar um, onde o navegador desenhava os valores padrão da base por cima
  do que o servidor tinha desenhado, e o build não dizia nada
  ([O que uma base dela carrega](BuildFlow-pt-BR#o-que-uma-base-dela-carrega)). O app não escreve nada para isso. (#2958)
- **Uma imagem desenhada sem janela tem o layout da janela:** `--Eq:Photon:ScreenshotPath` deixa o espaço que uma janela
  de desktop deixa para os seus controles, então uma barra sob `WindowChrome.Unified` fica na imagem onde fica na
  janela. (#2733)
- **Um app Photon aberto há dias se move como quando abriu:** o tempo de um frame mantém a precisão, então um
  deslizar, um laço e uma rolagem que assenta são tão regulares depois de uma semana quanto no primeiro minuto
  ([o tempo de um tick](Capabilities-pt-BR#o-tempo-de-um-tick)). (#2674)
- **Um atalho com Option responde no Mac:** `Shortcut(child, new KeyChord("c", KeyModifiers.Command | KeyModifiers.Alt), Copy)`
  responde a ⌥⌘C na web e no Photon, seja o que for que o Option faça a tecla escrever, onde ela era comparada por esse
  caractere, `ç` ou `©`. Um segundo `Shortcut` escrito para esse caractere pode sair. Na web, um atalho com
  uma tecla de pontuação responde num teclado americano, e em outro onde o Option escreve esse caractere. (#2629)
- **Um menu, uma lista ou uma dica aparece inteira onde quer que abra:** fica do lado do controle em que a janela tem
  espaço, e rola o que contém onde nenhum dos lados tem o bastante, na web e no Photon. Na web é desenhada sobre a página
  inteira, então uma linha que rola, uma caixa que corta e um cartão elevado já não a cortam nem a cobrem
  ([Um painel aberto fica onde há espaço](LayoutLinksAndOverlays-pt-BR#um-painel-aberto-fica-onde-há-espaço)). Um app não
  escreve nada para isso, e uma lista que precisa ser baixa diz isso com `MaxHeight`. (#2696, #2738, #2806)
- **Uma lista que a página entrega a um componente que carrega é uma só também no browser:** o que um componente com
  prefetch no servidor acrescenta à lista que a página lhe entregou está na lista da página, como já estava em um
  componente que não carrega nada, e dois componentes que mostram a mesma lista carregada guardam cada um a sua
  ([De quem é a lista](ServerIntegration-pt-BR#de-quem-é-a-lista)). O código que acrescentava o item de novo
  à lista da página, em um callback, agora o acrescenta duas vezes: tire essa linha. (#2942, #2943)
- **Um valor traz o que recebeu, e calcula o resto:** o estado de uma página, a resposta de uma Server Action e a carga de
  um tópico deixam de fora os membros que um record ou um struct do próprio app calcula, então uma lista de mil linhas com
  um `Total` não escreve mais mil totais na página
  ([O que um valor calcula fica para trás](ServerIntegration-pt-BR#o-que-um-valor-calcula-fica-para-trás)). Um app não
  escreve nada para isso. (#2357)
- **Um record derivado chega inteiro:** um `long`, um `decimal`, uma data ou um record declarado na base chegava ao
  navegador como o texto que o servidor tinha escrito, e somar a ele juntava dois textos. (#2980)
- **Uma planilha do tamanho do Excel não perde célula e copia na hora:** `SheetController.Insert` responde `false` onde
  empurraria uma célula para fora da última linha ou coluna, como o Excel recusa, e copiar a planilha inteira custa o que
  ela guarda, não o que ela abrange
  ([os comandos da planilha](ListsAndData-pt-BR#inserir-apagar-e-copiar-no-tamanho-do-excel)). (#2268, #2269)
- **Um editor de código completa C# a partir do seu projeto:** o pacote `eQuantic.UI.Code.CSharp` põe o Roslyn por trás de
  um `CodeEditor`, com os tipos dos outros arquivos do projeto, assinaturas e documentação, também num app publicado com
  trimming ou em um único arquivo ([C# no editor](CodeEditorCSharp-pt-BR)). (#2933)
- **O mesmo arquivo explica o código e leva a onde ele está escrito:** entregue aos outros parâmetros do editor, um
  `CSharpFile` responde o cartão, a ajuda de assinatura, as definições, as referências, os símbolos e as dobras, por todos
  os arquivos do projeto ([O que ele diz do código](CodeEditorCSharp-pt-BR#o-que-ele-diz-do-código)). (#2934)
- **Uma opção que você não conhece está onde você a procuraria:** no `AddUI` um interruptor é uma propriedade, um recurso é
  `Use…`, uma lista é `Add…` ou `Allow…`, e as configurações de uma coisa são `Configure…`, com um jeito só de dizer cada
  uma ([Como cada opção se escreve](ServerIntegration-pt-BR#como-cada-opção-se-escreve)). (#2367)
- **Uma implantação se configura, não se compila:** os interruptores, o cookie do tema, o ambiente de um contêiner do Tag
  Manager e o otimizador de imagens são lidos de `Eq:UI`, `Eq:ThemeCookie`, `Eq:Gtm` e `Eq:Images`, então staging e
  produção rodam o mesmo build, e um valor que uma configuração não pode receber para o app na partida com o nome da
  chave. (#2367)
- **Um ícone é desenhado no tamanho que o seu design declara:** `Icon(Icons.Search, 18)` desenha 18dp em todos os alvos,
  onde qualquer tamanho que não fosse 16, 20, 24 ou 32 falhava o build ou lançava, e um `Spinner` também. O
  `MaterialTheme` desenha os ícones de um botão, de um chip e de um stepper nos 18dp do Material, onde desenhava
  20 ([Um ícone no tamanho que o seu design declara](Icons-pt-BR#um-ícone-no-tamanho-que-o-seu-design-declara)). Um
  `Vector` escrito só para fugir dos quatro tamanhos pode ser um `Icon`. (#2571)
- **Um valor responde no browser seja qual for o nome dos seus membros:** `ID`, `SKU` e um membro com `[JsonPropertyName]`
  chegavam do servidor como `undefined`, e o que `[JsonExtensionData]` marca como um texto que nenhum browser conseguia ler
  ([Um membro tem o nome que o seu gêmeo tem](ServerIntegration-pt-BR#um-membro-tem-o-nome-que-o-seu-gêmeo-tem)). (#2988, #2990)
- **Uma página interrompe o trabalho que pediu ao servidor:** uma Server Action recebe um `CancellationToken`, como o código .NET
  assíncrono, e cancelar o que a página passa a interrompe no servidor
  ([Interromper uma action](WhereCodeRuns-pt-BR#interromper-uma-action)). Uma action assim respondia a cada chamada com um erro, e uma
  sobrecarga sem o token escrita por causa disso pode sair. (#3013)
- **O parâmetro opcional de uma action mantém o seu padrão:** `Find("tea")` sobre `Find(string word, int page = 1)` envia 1,
  onde enviava null. Uma requisição escrita à mão envia cada argumento que não tem um padrão: sem um deles a resposta é
  400, onde a action rodava com null. (#3015)
- **O que as pessoas enviam fica fechado para outras contas:** só a conta que roda o app lê a pasta em que o servidor
  guarda os uploads, onde qualquer conta de uma máquina Linux conseguia ler, e duas contas podem rodar apps que recebem
  uploads na mesma máquina ([Quem consegue ler a pasta](Uploads-pt-BR#quem-consegue-ler-a-pasta)). (#3009)

### O modo é lido do contexto, e o `IThemeController` só aplica um

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="void Apply(ThemeMode? mode)" src="src/eQuantic.UI.Primitives" -->

`IThemeController.Mode` sai, e um componente que o lia encontra CS1061. Ele respondia claro no Photon antes de a
janela abrir, e nada avisava um componente quando ele mudava. Leia `context.AppMode` no `Build`, e tire o campo que
guardava o modo e o `SetState` que o movia:

```csharp
// era: private bool _dark = theme.Mode == ThemeMode.Dark;
//      …  SetState(() => _dark = !_dark);  theme.Apply(_dark ? ThemeMode.Dark : ThemeMode.Light);
var dark = context.AppMode == ThemeMode.Dark;
Button(dark ? "Light" : "Dark", onPressed: () => theme.Apply(dark ? ThemeMode.Light : ThemeMode.Dark));
```

- `Apply` recebe um `ThemeMode?`: null encerra a escolha do app e volta a seguir o sistema. Uma classe do próprio app
  que implementa `IThemeController` encontra CS0535 até o seu `Apply` receber o anulável, e perde o seu `Mode`.
- Um `IThemeController` registrado no servidor para responder um modo a cada requisição vira uma linha,
  `options.UseInitialThemeMode(http => …)` ([Um modo para cada requisição](ServerIntegration-pt-BR#um-modo-para-cada-requisição)). As
  cores da página nunca perguntaram àquele controller, e seguem esta.
- **O que um app vê mudar sem erro algum:** no Windows um modo que o app aplicou era substituído na próxima vez que o
  sistema mudava o dele, e agora vale. No iOS e no Android ele não mudava nada na tela, e agora é desenhado. Um app que
  quer o do sistema de volta diz `Apply(null)`.
- `ThemeCookie.Resolve` pede o nome do cookie, e o construtor de `SsrThemeController` não recebe nada.

Nunca escolha uma cor por `AppMode`: um `ColorToken` guarda os dois modos.

### O `Search` do editor de código é um `CodeSearch`

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="record CodeSearch" src="src/eQuantic.UI.Code" -->

O que um app procura num `CodeEditor` diz como deve ser lido, então é um valor só: o texto, `MatchCase`, `WholeWord` e
`IsRegex`. O `CodeEditor.Search` é um `CodeSearch?`, o `SearchMatchCase` saiu, e o `FindAll` e o `FindNext` do
controlador recebem um `CodeSearch` onde recebiam o texto e as maiúsculas:

```csharp
new CodeEditor(source, "csharp") { Search = new CodeSearch("total", MatchCase: true) }
// era: new CodeEditor(source, "csharp") { Search = "total", SearchMatchCase = true }

editor.FindAll(new CodeSearch("total", MatchCase: true));
// era: editor.FindAll("total", matchCase: true)

editor.FindNext(new CodeSearch("total"), backward: true);
// era: editor.FindNext("total", backward: true)
```

O ⌘F, o ⌥⌘F e as outras combinações da busca agora são comandos do mapa de teclas, então um app que guardava uma delas
para si dentro do editor a liga a `CodeCommand.None` em `KeyBindings`. (#1120)

### Um estilo de texto declara como cresce, e a escala de texto é um valor

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="struct TypeScaling" src="src/eQuantic.UI.Primitives" -->

`TypeStyle.MaxScale` não existe mais, e `context.TypeScale` e `SystemSettings.TypeScale` são um `TypeScale`, não mais um número. Você encontra CS0117, CS1061 ou CS1739 para `MaxScale`, CS7036 para um `TypeStyle.OfSize` que não declara `scaling`, e CS1503, CS0029 ou CS0019 onde um número está no lugar de uma escala de texto.

```csharp
new TypeStyle(13, 18, FontWeight.SemiBold, 0, TypeScaling.Linear(1, 1.3f))   // was …, 0, 1.3f)
TypeStyle.OfSize(13, FontWeight.SemiBold, tracking: 0, scaling: TypeScaling.Linear(1, 1.3f)) // was maxScale: 1.3f, or left out
style.Scaling.Ceiling                                  // was style.MaxScale; a float?, null for none

context.TypeScale.Factor * x                           // was context.TypeScale * x
style.ScaledSize(context.TypeScale)                    // the size the text is drawn at
style.ScaledSize(TypeScale.Proportional(1.3f))         // was style.ScaledSize(1.3f)
style.AtWindow(width, TypeScale.None)                  // was style.AtWindow(width)

new SystemSettings { …, TypeScale = TypeScale.Proportional(1.3f) }   // was TypeScale = 1.3f
new ComponentContext(theme, TypeScale.Proportional(1.3f))            // was (theme, 1.3f)
new MarkupHost(theme, TypeScale.Proportional(1.3f))                  // was (theme, 1.3f)
WebRealizer.Lower(node, theme, TypeScale.Proportional(1.3f))         // was (node, theme, 1.3f)
MarkupHost.ForPage(theme, TypeScale.Proportional(1.3f))              // was (theme, 1.3f)
MarkupHost.Structural(theme, TypeScale.Proportional(1.3f))           // was (theme, 1.3f)
new VisualNodeComponent(node, theme, TypeScale.Proportional(1.3f))   // was (node, theme, 1.3f)
```

Num host montado à mão, o padrão da plataforma é `TypeScale.None`, então o `TypeScale = 1` das configurações acima é `TypeScale = TypeScale.None`. O argumento `typeScale:` do `PhotonTester` continua um número; a sua propriedade `TypeScale` é um `TypeScale`. Um serviço de texto da trilha nativa recebe um `TypeScale` em `Measure` e `Rasterize`.

**O que responde diferente.** O texto na web agora cresce com o tamanho de fonte do browser, e com o do sistema no Chrome a partir do 146 e no Safari do iOS. `TypeStyle.OfSize` parava em 1,3 quando a chamada não dizia nada, e agora recebe o `scaling` sem valor padrão: escreva `TypeScaling.Linear(1, 1.3f)` para manter isso. Os papéis do `MaterialTheme` não têm teto. Os papéis do `PhotonTheme` crescem pelo par do handoff, então um Display agora cresce 0,3 do fator até 1,15. Nenhum tamanho é arredondado a meio dp. No iOS o body assume o estilo Body da Apple, então um texto sem tamanho próprio tem 17px lá. Um layout que não cabe num tamanho de texto grande transborda até o #2479.

**Não mude o tamanho de fonte da raiz.** A web escreve o texto em `rem`, então um app cujo CSS próprio define `html { font-size: 62.5% }`, ou qualquer tamanho diferente do do browser, tem todo o texto do SDK seguindo esse valor (em todo browser menos o Safari do iOS, que tira a unidade do body). Remova essa regra, e dimensione o CSS escrito à mão do app em `rem` sobre o tamanho do browser.

### Uma caixa em volta de um toque perde até 4 px na web

Lá, um `Pressable` ficava numa linha de texto, então um `Box` sem altura em volta de um tinha a altura dessa linha, até 4 px a
mais que o toque (#2763). Agora tem a altura do toque, que é o que o Photon desenha. Um app que empurrava um toque de volta para
o lugar, com um deslocamento menor ou uma margem abaixo de zero, tira esse ajuste.

Na marcação que um app escreve à mão com `HtmlElement`, um toque ao lado de um texto ou de outro toque fica numa linha só sua.
Um `Row` em volta deles os põe lado a lado:

```csharp
Row(gap: Space.S2, children: [ Pressable(first, OpenFirst), Pressable(second, OpenSecond) ])
```

### Uma página que nomeia um tipo que o browser não tem é recusada

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="HasARuntimeTwin" src="src/eQuantic.UI.Compiler" -->

`ApexChart`, `ChartJs` e `LottiePlayer` no código de uma página falham o build com `EQ2004`, e assim todo outro tipo de um
pacote do SDK que só o servidor tem. Uma página dessas compilava antes, e parava no browser na primeira renderização.
Desenhe um gráfico com os [gráficos nativos](Charts-pt-BR), e leia ou construa o resto desses pacotes num `[ServerAction]`
ou num membro `[ServerOnly]`. Os dois wrappers de gráficos e o player voltam às páginas com
[#2378](https://github.com/eQuantic/equantic-ui/issues/2378) e [#2379](https://github.com/eQuantic/equantic-ui/issues/2379).

- Um tipo do vocabulário que só um host usa também é recusado, com `EQ2010`: `AbsentMotionSensor`, `DeepLinkRelay`,
  `OpenUrlPolicy`, `SystemSettings`, `SvgDocument`, `VectorPath`, `VectorSegment`, e um teste de tipo de uma base de que o
  browser não tem classe (`node is FlexNode`). Teste pelo próprio nó, `node is Row or Column`.
- Uma classe do app sobre um desses tipos é recusada onde diz isso (`class Player : LottiePlayer`). Uma que só o servidor
  desenha é marcada com `[ServerOnly]`.
- Um teste de tipo que estreita para um deles também é recusado, `o is LottiePlayer` sobre um `object`, e assim é um para
  `HtmlNode` ou `RenderContext`, que o browser guarda como objetos simples: qualquer valor passava nele.
- `ConfigureMetadata`, `ConfigureAssets` e `PrefetchAsync` ficam no servidor por si. Um método do app que recebe um
  `SeoBuilder` ou um `AssetBuilder` é recusado até ser marcado com `[ServerOnly]`. Um campo que guarda um deles, ou um asset
  como `static readonly StylesheetAsset Sheet = new("/a.css")`, passa para dentro do método que o lê: um campo não leva marca.
- `CapabilityScope.Require`, `With` e `Current` são do host, e o código de uma página que nomeia um deles é recusado com
  `EQ2010`. Uma página pede `context.GetService<T>()`.

### `Array.Clear` de um valor do tipo `Array` falha o build

`Array.Clear(held)` sobre um `Array held` não compila mais. A chamada tirava todos os elementos do array, onde o .NET
mantém o comprimento e deixa cada elemento no valor padrão do seu tipo, e o tipo `Array` não diz quantas dimensões o array
tem nem qual é esse valor.

```csharp
Array held = numbers;
Array.Clear(held);
// error EQ2004: 'Array.Clear' of 'held', a value of the type 'System.Array', has no JavaScript translation
```

**Migração:** limpe por uma variável do próprio tipo do array, `Array.Clear(numbers)`. (#2651)

### `Array.Clear` mantém o comprimento do array, e `Array.Resize` deixa o array antigo como estava

`Array.Clear(numbers)` esvaziava o array, e agora mantém o comprimento, com cada elemento no valor padrão do seu tipo,
como o .NET faz. `Array.Resize(ref numbers, 5)` mudava o comprimento do próprio array, para todos os outros nomes dele, e
agora dá a `numbers` outro array, com o valor padrão do tipo nos elementos novos.

**Migração:** código que lia `numbers.Length` como 0 depois de limpar lê o comprimento que ele tinha. Esvazie uma
`List<T>` com o `Clear()` dela, ou atribua `numbers = []`. (#2666, #2693)

### Uma escrita além do fim de um array lança exceção

`scores[scores.Length] = 3` fazia o array crescer no navegador, onde o .NET lança `IndexOutOfRangeException`. Agora lança
lá também, e deixa o array como estava, seja qual for a escrita: `=`, `+=`, `++`, `??=`, um `out`, um `ref` ou um membro do
elemento. A escrita de uma lista atrás de `?.`, `list?[5] = 3`, lança `ArgumentOutOfRangeException` como `list[5] = 3` já
lançava.

**Migração:** uma página que fazia o array crescer assim guarda uma `List<T>` e chama `Add`, ou dá à variável um array
maior com `Array.Resize`. (#2886)

### Um app Photon tem fábricas dos próprios componentes

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="_EqFactoryReferences" src="src/eQuantic.UI.Sdk.Native" -->

Nada precisa mudar: `new SettingRow(…)` continua a compilar, e pode virar `SettingRow(…)`. O que um app pode encontrar:

- **Um componente com o nome de um do SDK**, um `Card` do próprio app, tem uma fábrica ao lado da do SDK. Uma chamada que serve
  às duas é CS0121, e uma que serve melhor à do app agora fica com ela. Diga qual com `UI.Card(…)` ou `AppUI.Card(…)`, como num
  app web.
- **`<EqGenerateFactorySurface>false</EqGenerateFactorySurface>`** deixa as fábricas de fora de um app Photon também. Num app web
  ele tirava junto as verificações `EQ3106` a `EQ3108`, e agora as mantém, então um app que o tem pode encontrar um erro que
  sempre esteve ali.
- **Um app web cujos componentes não partilham namespace** não tinha fábrica nenhuma, e agora tem uma de cada, sob o nome do
  assembly dele, então pode encontrar o que o primeiro ponto diz.
- **Um componente com um membro `required` que quem chama define** não tem fábrica em nenhum dos dois tipos de app, e é
  composto com `new` e o inicializador dele. Uma era escrita para ele e não compilava, CS9035
  ([Um membro `required` se define com `new`](DeclarativeSurface-pt-BR#um-membro-required-se-define-com-new)).
- **Um construtor que termina numa coleção `params`** tem uma fábrica que pode ser chamada sem ela, como o construtor pode. O
  parâmetro dela agora é opcional, e uma chamada que passa a coleção lê-se como antes.
- **Um componente marcado `[Obsolete]` ou `[Experimental]`** tem uma fábrica com a mesma marca, nos dois tipos de app. A marca
  não era levada, então um app que trata avisos como erros parava no arquivo gerado.

### Uma camada começa em `Focus(autofocus: true)`, e o `InitialFocus` sai

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="public FocusMove? EnterLayer" src="src/eQuantic.UI.Primitives" -->

`Button.InitialFocus` e `Pressable.InitialFocus` saem, e o código que definia um deles encontra CS0117. Envolva o
controle em `Focus(autofocus: true)`, que vale para qualquer controle, um link ou um componente seu inclusive:

```csharp
// antes: new Button("Rename", onPressed: rename) { InitialFocus = true }
Focus(autofocus: true, child: Button("Rename", onPressed: rename))
```

- Um `Dialog` continua começando na ação segura, e não pede nada de você.
- **O que muda para o app sem erro nenhum:** no Photon, uma camada que fecha com o foco em um controle fora dela deixa o
  foco ali, como a web já fazia. Um diálogo que abre quando outro fecha, o passo seguinte de um assistente, devolve o
  foco a quem abriu o primeiro. Um `Dialog` desenhado no fluxo (`InFlow`) não toma foco nenhum.

### Um calculador seu computa um passo em `Recalculate`

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="void Recalculate(SheetRecalculation step)" src="src/eQuantic.UI.Sheet" -->

`ISheetCalculator.Dependents` e `ISheetCalculator.Evaluate` saíram, e `Recalculate(SheetRecalculation step)` toma o lugar
dos dois: o calculador percorre o que o passo escreveu e entrega cada valor conforme o computa, então uma célula cujas
referências são computadas pode esperar pelas células que lê. Um app que passa `new FormulaCalculator()` não muda nada.

```csharp
public void Recalculate(SheetRecalculation step)
{
    var follows = Following(step.Written);             // antes: Dependents(changed), que também define Circular
    foreach (var cell in Circular) step.Hold(cell, SheetValue.FromNumber(0));
    foreach (var cell in step.Written)
        if (step.Owed(cell) && !follows.Contains(cell) && !Circular.Contains(cell))
            step.Hold(cell, Compute(cell, step.Document));
    foreach (var cell in follows)
        step.Hold(cell, Compute(cell, step.Document)); // antes: Evaluate(cell, document) => …
}
```

Dois deveres eram do documento e agora são do calculador: uma célula de um ciclo guarda 0, e uma célula que o passo
escreveu e que não segue nenhuma outra, um `=1+1` recém-digitado, também é calculada. `step.Owed(cell)` diz que uma célula
escrita ainda não tem valor, e `step.Now` é o momento do passo. (#2212)

### O relógio da planilha é o do documento

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="SheetDocument.Now.set" src="src/eQuantic.UI.Sheet" -->

`SheetController.Now` saiu, e um relógio só responde ao atalho que digita a data e às fórmulas `TODAY` e `NOW`:

```csharp
sheet.Document.Now = () => moment; // antes: sheet.Now = () => moment
```

(#2212)

### Uma função sua responde um `FormulaOperand`

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="public sealed class FormulaOperand" src="src/eQuantic.UI.Sheet.Formulas" -->

`FormulaFunction.Evaluate` responde um `FormulaOperand`, um valor ou uma referência. Um lambda que responde um `SheetValue`
fica como está, já que um valor se converte. Um método entregue pelo nome muda o seu tipo de retorno (CS0407):

```csharp
static FormulaOperand Commission(FormulaArguments args) => SheetValue.FromNumber(args.Number(0) * 0.05);
// antes: static SheetValue Commission(FormulaArguments args) => …
```

Um intervalo continua sendo lido inteiro por `Numbers(i)` e `Values(i)`. Um parâmetro que deve aceitar também uma expressão
sobre intervalos, `=SPREAD(A1:A9*2)`, diz isso: `new FormulaParameter("numbers", Reading: FormulaReading.Values)`. Uma variável
que guarda o delegate de uma função é um `Func<FormulaArguments, FormulaOperand>`, e `FormulaFunction` e `FormulaParameter`
têm mais membros, então uma desconstrução de um deles nomeia todos. (#2212)

### Uma função sua que o catálogo agora tem

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class VLookupFunction" src="src/eQuantic.UI.Sheet.Formulas" -->

`FormulaCatalog.Standard.With(function)` lança uma `ArgumentException` quando o catálogo já tem o nome, e ele tem mais 71,
`VLOOKUP`, `SUMIFS` e `TODAY` entre eles. Tire a sua, ou mantenha-a no lugar da do catálogo:

```csharp
var catalog = FormulaCatalog.Standard.Without("VLOOKUP").With(mine); // antes: FormulaCatalog.Standard.With(mine)
```

(#2211, #2212)

### Uma data anterior a 1º de março de 1900 guarda o serial do Excel

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="March1900" src="src/eQuantic.UI.Sheet" -->

A data de uma célula é o serial do Excel em todo o calendário dele, em que 1º de janeiro de 1900 é 1, então uma data de
janeiro ou fevereiro de 1900 guarda um a menos do que guardava, e toda data posterior guarda o que guardava. Uma data
anterior a 1900, para a qual o Excel não tem serial, continua sendo o texto digitado. (#2212)

### Uma data ou uma hora é digitada nas formas que o Excel lê

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class SheetMomentReader" src="src/eQuantic.UI.Sheet" -->

Uma célula lia o que o `DateTime.TryParse` do .NET lê, e agora lê o que o Excel lê. Um ano de dois dígitos fica entre 1930 e
2029, então `1/31/30` está em 1930 onde estava em 2030, e `25:00` é uma hora onde era texto. `1:30PM`, `January 31 2024` e
`Wednesday, January 31, 2024`, que o .NET aceita e o Excel não, são texto: escreva `1:30 PM` e `January 31, 2024`. O código que
carrega uma planilha e já tem a data a escreve com `SetValue(cell, input, SheetValue.FromDate(date))`, que não lê nada
([as formas](ListsAndData-pt-BR#uma-data-ou-uma-hora-nas-formas-que-o-excel-lê)). (#2212)

### Uma fórmula que cita a própria célula sem a ler é calculada

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class FormulaCycleGroup" src="src/eQuantic.UI.Sheet.Formulas" -->

`=IF(TRUE,1,B1)` em B1 guarda 1, como no Excel, onde guardava 0 e era avisada como referência circular
([Fórmulas](Formulas-pt-BR#só-o-que-uma-fórmula-lê-forma-um-ciclo)). Um app não escreve nada por isso. (#2212)

### Os ajustes de uma lista, de uma árvore e de uma célula de tabela são argumentos

```csharp
ListItem(name, address, onPressed: Open, leading: Avatar(name), trailing: Badge(3), selected: isOpen)
// era: new ListItem(name, address, onPressed: Open) { Leading = Avatar(name), Trailing = Badge(3), Selected = isOpen }
ListView(count, 44, RowFor, height: SizeValue.Fill, overscan: 5)
// era: new ListView(count, 44, RowFor) { Height = SizeValue.Fill, Overscan = 5 }
ListDetail(list, detail, onBack: Back, placeholder: nothing, listWidth: 320)
// era: new ListDetail(list, detail, Back) { Placeholder = nothing, ListWidth = 320 }
TreeView(roots, openKey, Open, loadChildren: Load, label: "Files", width: SizeValue.Fixed(240))
// era: new TreeView(roots, openKey, Open) { LoadChildren = Load, Label = "Files", Width = SizeValue.Fixed(240) }
```

Os seis ajustes de `ListItem` (`Leading`, `Trailing`, `LeadingWidth`, `SubtitleLines`, `Selected` e `Disabled`), o
`Width`, o `Height` e o `Overscan` de `ListView`, o `Placeholder`, o `ListWidth` e o `TwoPaneFrom` de `ListDetail`, o
`Label`, o `Role`, o `HasHeaderRow`, o `ActiveCell` e o `OnTextSearch` de `Navigable`, o `Rows`, o `Columns`, o `Role`,
o `Selected`, o `Current` e o `Glide` de `TableViewCell`, e tudo o que `TreeView` recebia depois do seu estilo são
somente leitura. Cada construtor os recebe como parâmetros opcionais depois dos que já tinha, e a sua fábrica os
espelha, então uma chamada posicional compila sem mudança. As propriedades que já eram parâmetros do construtor,
`ListItem.OnPressed` ou `Navigable.Rows`, também são somente leitura. Um inicializador que definia uma delas não compila
mais, com CS0200 para cinco deles e CS0272 para `TreeView`, cujos setters continuam privados: passe-a pelo nome. (#2145)

### Numa janela larga, o item aberto de uma lista com detalhe é um cabeçalho de nível 2

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="int headingLevel = 1" src="src/eQuantic.UI.Components" -->

Um `ListDetail` numa janela larga tinha dois cabeçalhos de nível 1, um para cada painel. O título da lista passa a ser o
único, e o título do item aberto é um `h2` na web e um cabeçalho de nível 2 no Photon. Nada é desenhado de outro jeito e
nada deixa de compilar. Um teste seu que procura no nível 1 o título do item aberto, ao lado de uma lista com título,
passa a procurá-lo no nível 2. Num telefone, e quando a lista não tem título, ele continua no nível 1.

Uma lista com detalhe sob uma barra sua que nomeia a tela diz isso: `ListDetail(…, headingLevel: 2)`
([Um título nomeia a tela](Components-pt-BR#um-título-nomeia-a-tela)). (#2675)

### O formatador de um campo é um argumento

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class NotAServiceAttribute" src="src/eQuantic.UI.Primitives" -->

`TextInput.Formatter` e `FormInput.Formatter` são só de leitura, e uma tela que definia um deles num inicializador
encontra CS0200. Passe-o: `TextInput(cpf, Changed, "CPF", formatter: _mask)`, como a factory já recebia.

Um componente do próprio app que recebe uma das interfaces do SDK que são valores, `IAppTheme` ou
`ITextInputFormatter`, agora a recebe de quem o desenha, e a factory dele pede por ela. O servidor e o Photon a
preenchiam pelo container quando o app registrava uma. Um parâmetro obrigatório não compila na chamada da factory até
ser passado, e um com valor padrão (`Editor(IAppTheme? theme = null)`) fica nulo ali sem aviso, então procure por esses.
Um componente lê o tema em que é desenhado de `context.Theme`. Uma página continua recebendo o que o app registra.

Uma página escrita como DOM agora recebe os serviços que o código dela lê no navegador, onde recebia `undefined`. Um
método que só o servidor executa conta como código do navegador até dizer o contrário: uma página cujo método auxiliar
lê um repositório que só o servidor consegue construir falha com EQ2116. Marque o método com `[ServerOnly]`, ou leia o
serviço em `PrefetchAsync` ou numa `[ServerAction]`.

### Uma célula que desenhava para além da coluna de propósito é cortada

Uma marca ou uma imagem que um app punha para além da borda da célula, por cima da coluna seguinte, já não é desenhada ali.
Ponha-a na coluna que ela cobre, ou dê a largura à própria coluna. A área de toque de um controle também acaba com a sua
célula. Uma caixa sua com `Clip = true` já não corta, na web, um menu ou uma dica abertos dentro dela, como nunca cortou no
Photon. (#2681)

### Um modelo por trás de uma `CodeSurface` responde o seu texto inteiro

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="WholeReading ReadWhole()" src="src/eQuantic.UI.Primitives" -->

Uma classe do próprio app que implementa `ICodeSurfaceModel` encontra o CS0535 até responder `ReadWhole()`: o seu texto
inteiro, onde a seleção está nele e que trechos dele nenhuma linha desenha. Uma cujo `Reading` já é o texto inteiro
responde com ele:

```csharp
public WholeReading ReadWhole() => WholeReading.Of(Reading);
```

- O `SemanticNode` o leva como `Whole` quando o valor de um nó é só uma parte dele. Código que desmonta um nó por posição
  encontra um a mais.
- `FieldEdits.Edited` sai. `FieldReading.Between` diz o que o texto e o cursor de um campo fizeram entre dois frames,
  sobre o texto inteiro.

### Quatro capacidades esperam as suas APIs

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="NoApiUsesIt" src="src/eQuantic.UI.Native.Generators" -->

`UseMicrophone`, `UsePhotoLibraryAdd`, `UseContacts` e `UseNotifications` saíram de `builder.Capabilities`, e
`Use(DeviceCapability.X, …)` para essas quatro faz o build falhar com `EQ3008`. Elas escreviam uma permissão que
nenhuma API do SDK usava, o que a App Review e o Google Play rejeitam. Remova a linha: a declaração volta com a sua
API. Um app cujo próprio código de plataforma usa uma delas declara a permissão ele mesmo, como diz
[Capacidades](Capabilities-pt-BR#uma-capacidade-espera-a-sua-api). (#779)

### Um fato que só um Mac lê é nomeado num app de telefone

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="OnlyAMacReads" src="src/Shared" -->

`Category`, `MinimumSystemVersion` e `Agent` de `builder.Bundle` passam a trazer o `CA1416` do .NET num build de iOS ou
Android, que nunca os leu. Onde um só `Program.cs` serve também um Mac, ponha a chamada sob
`if (OperatingSystem.IsMacOS())`: o Info.plist do Mac continua a tê-la, e o manifesto do telefone não. Uma chave declarada
pelo nome que um iPhone deixa de fora, uma do Mac ou uma que o arquivo do projeto define, traz o
[`EQ3009`](Diagnostics-pt-BR) no build de um iPhone, e a mesma guarda o resolve. Um build que trata avisos como erros
falha na linha até então.

O build passa a ler essa guarda para todo fato de `builder.Bundle`, inclusive os esquemas de URL. Uma linha sob
`if (OperatingSystem.IsIOS())` também estava no Info.plist do Mac, e deixa de estar: tire-a do `if` quando os dois
precisam dela. (#878)

### Um app nativo tem um id só

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="_EqDefaultBundleId" src="src/eQuantic.UI.Sdk.Native" -->

- **`EqBundleId` e `ApplicationId` com valores diferentes**, mesmo que só numa letra maiúscula, param o build com
  [`EQ4014`](Diagnostics-pt-BR). Fique com o que o app tem na loja. Um app conhecido por um id no Mac e
  por outro num telefone declara só o `EqBundleId`, uma vez para cada, o do telefone com uma `Condition`:
  `Condition="$(TargetFramework.Contains('-ios'))"`, ou `'-android'`. O do Mac não tem nenhuma e vem primeiro.
- **Um app que declarava só `ApplicationId`** agora tem esse id no Mac também, onde tinha o padrão. Se o app do Mac já foi
  entregue a alguém com o padrão, declare os dois ids como acima, sendo o padrão o do Mac.
- **Um app que não declara nenhum** pode ter outro padrão. O do Android era o nome do assembly (`Gate` era o package
  `Gate.Gate`) e é `com.equantic.gate`. O do Mac fica só com letras minúsculas, dígitos e pontos, então `com.equantic.my_app`
  agora é `com.equantic.myapp`, e o mesmo vale para um `-`, um espaço ou uma letra com acento, e uma parte que começa com um
  dígito ou é uma palavra do Java ganha `app` na frente. Defina `EqBundleId` com o antigo se o app já foi entregue a alguém:
  com outro id ele é outro app, sem as configurações, os itens do keychain e as permissões do primeiro.
- **Um build que não é Debug, para um telefone ou um Mac, avisa quando o app não declara id**
  ([`EQ4015`](Diagnostics-pt-BR)). Defina `EqBundleId`. Um build iniciado com
  `-warnaserror` para até lá.

### Uma página não preenche no servidor um objeto do navegador

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="HostHandUse" src="src/Shared" -->

Uma página com `PrefetchAsync` que guarda num campo um nó, o navegador de rotas, o controller de um formulário ou de um
editor, ou outro objeto assim do SDK, deixa de enviá-lo com os seus dados: o navegador começa com o que o seu próprio
código cria. Onde um `PrefetchAsync` ou um membro `[ServerOnly]` escreve num deles, o build falha com
[`EQ2117`](Diagnostics-pt-BR), já que o navegador nunca o veria. Carregue num campo próprio, e entregue-o ao objeto no
`Build`:

```csharp
// era: _form.Set("name", await LoadNameAsync());               no PrefetchAsync
_name = await LoadNameAsync();                                // no PrefetchAsync: um campo string?, que atravessa
if (_name is not null && _form.Fields.Count == 0) _form.Add("name", _name);  // no Build, nos dois lados
```

O servidor também executa o `Build` antes do prefetch, com `_name` ainda nulo. Um record do próprio app que sempre recebe
um, `record Entry(string Title, VisualNode Icon)`, também fica para trás. Guarde os dados num record que não recebe nó, e
desenhe o nó no `Build`. (#2771)

### Uma base numa biblioteca de classes segue as regras do app

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class BundleHydration" src="src/eQuantic.UI.Server" -->

O que o componente de uma biblioteca leva agora é lido como o do app, então um build pode apontar, no arquivo da própria
biblioteca, o que antes calava: um valor do servidor que ele não consegue seguir ([`EQ2114`](Diagnostics-pt-BR)), ou um
objeto que cada lado cria para si e que o `PrefetchAsync` preenche ([`EQ2117`](Diagnostics-pt-BR)). O erro aponta uma linha
da página do app onde ela perde um valor do servidor que um membro da biblioteca respondeu. A mudança é a mesma que uma
página do app pede.

Um componente ou um record que deriva de um tipo de um pacote sem código-fonte falha o build com
[`EQ2004`](Diagnostics-pt-BR), e o código do navegador também, onde nomeia qualquer outra classe que deriva de um. O módulo
citava uma base que nada escreveu, e a página parava ao carregar: referencie o projeto em que a base está escrita, ou use a
classe só no servidor, onde ela compila como antes.

Uma implantação que copia arquivos escolhidos de `wwwroot/_equantic` leva o `hydration.json` com os módulos. O
`dotnet publish` já leva. (#2958)

### Um prefetch não carrega um objeto que esconde do navegador o que ele lê (EQ2021)

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class HeldObjects" src="src/eQuantic.UI.Compiler" -->

Erro de compilação `EQ2021`, na linha do `PrefetchAsync` que dá à página um objeto seu cuja classe guarda algo que nenhuma
propriedade pública mostra, onde o código que o navegador executa o lê. Uma página assim desenhava o certo a partir do
servidor e o perdia, ou lançava, quando o navegador assumia. Uma propriedade pública que o mostre basta:

```csharp
public sealed class Basket
{
    private int _seen;
    public int Seen => _seen;                        // novo: o que Said() lê agora atravessa
    public void See() => _seen++;
    public string Said() => $"visto {_seen} vezes";
}
```

Onde a classe deve guardá-lo para si, carregue num campo aquilo de que ela é feita, e faça o objeto no `Build`. Um campo
do tipo de uma interface sua que o prefetch preenche, e o navegador lê, também é recusado: declare a classe. Uma Server
Action que responde com um objeto assim também é: responda com um record do que a página precisa, e faça o objeto a
partir dele no navegador.

Um nulo ou um valor padrão que o `[JsonIgnore(Condition = …)]` omitia dos dados de uma página, ou da resposta de uma Server
Action, agora é enviado, e o objeto do navegador o recebe. Para omitir um membro sempre, use só `[JsonIgnore]`. O mesmo vale para o
JSON que a sua própria API escreve com `EqJson.Configure` ou `EqJson.Create`, que também deixa de levar o que um valor do SDK
calcula a partir dos próprios membros, `Rect.Right`, por exemplo. (#2922)

### Uma capacidade que o build não consegue ler falha o build

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="AsksNobody" src="src/eQuantic.UI.Native.Generators" -->

Uma capacidade escolhida em tempo de execução, `Use(byMap ? DeviceCapability.Location : DeviceCapability.Camera, …)`, ou
uma cujo motivo está em branco, agora falha o build com [`EQ3003`](Diagnostics-pt-BR). A primeira não escrevia permissão
nenhuma e não avisava, e a segunda parava o app ao iniciar. Declare cada capacidade que o app pode usar, com um motivo
constante. Uma guardada numa constante do próprio app agora é lida pelo seu valor, e a sua permissão é pedida. (#2708)

### O que o Info.plist próprio de um app de iPhone lista é o que ele leva

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class ManifestLists" src="src/eQuantic.UI.Native.Build" -->

Um app cujo `Info.plist` lista orientações gira como a lista dele diz. O retrato do SDK tomava o lugar da lista: tire dela
as orientações para as quais o app não é desenhado. O que o arquivo lista em `UIRequiredDeviceCapabilities` agora também
conta, ao lado do Metal, que antes tomava o seu lugar: tire o que o app não precisa, ou um aparelho sem aquilo não recebe
a oferta do app. (#2658)

### Um botão que alterna responde `Selected` num teste

O `ComponentTester.Find` respondia null para o `Selected` de um botão que alterna, qualquer que fosse o estado. Agora ele
responde o estado (#2624), então um teste que esperava null falha, e passa a esperar o que o botão mostra:

```csharp
Assert.True(tester.Find("Income").Selected);   // antes: Assert.Null(…)
```

Um botão que não alterna nada continua respondendo null.

No Windows, um botão desses oferece o Toggle do UI Automation no lugar do Invoke, como um botão de alternância do sistema. Um
script de UI Automation que invoca um chip de filtro ou uma página de um `Pagination` passa a usar o Toggle. O VoiceOver e o
TalkBack ouvem que um botão está selecionado, e nada dizem de um que está desligado.

### Um desenho do RHI recebe o seu scissor

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="record struct RhiScissor" src="src/eQuantic.UI.Native.Engine" -->

Para um backend do próprio app. `IRhiCommandList.Draw` recebe um `RhiScissor` ao lado dos uniforms: os pixels que o
desenho pode colorir, então um frame custa o que ele pinta, e não a superfície inteira a cada comando. Uma
implementação o define como o scissor da passada antes de desenhar. O retângulo sempre tem algum pixel e fica dentro
do alvo da passada, porque o renderizador não desenha nada para um comando que não alcança nenhum. (#2608)

```csharp
public void Draw(in DrawUniforms uniforms, in RhiScissor scissor)
{
    SetScissor(scissor.X, scissor.Y, scissor.Width, scissor.Height);   // o scissor da própria API, em pixels do alvo
    DrawFullscreenTriangle(in uniforms);
}
```

### `ButtonTheme` declara cada tipo como uma receita

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="VariantStyles? Container" src="src/eQuantic.UI.Primitives" -->

`LabelWeight`, `LabelTracking`, `OutlineWidth`, `OutlineColor`, `QuietFill` e `LinkPaddingX` deixaram de existir,
então o código que define um deles encontra CS0117. Cada um é um membro de um visual de parte em `Container`, e
vários vão em um só `Container`:

```csharp
// OutlineWidth = 2
Container = new() { Outline = new() { BorderWidth = 2 } }

// OutlineColor = color
Container = new() { Outline = new() { BorderColor = color } }

// QuietFill = color
Container = new()
{
    Outline = new() { Hover = new() { Background = color }, Pressed = new() { Background = color } },
    Ghost = new() { Hover = new() { Background = color }, Pressed = new() { Background = color } },
}

// LinkPaddingX = 12
Container = new() { Link = new() { Padding = EdgeInsets.Symmetric(12, 0) } }

// LabelWeight = weight, LabelTracking = tracking (the label's size is the ladder's)
Container = new() { All = new() { Type = TypeStyle.OfSize(13, weight, tracking, TypeScaling.Linear(1, 1.3f)) } }
```

Um app que não definia nenhum dos seis não escreve nada. Sob o `PhotonTheme`, ou sob um tema próprio que não responde
o slot `Button`, os seus botões têm o visual de antes.

Um app no `MaterialTheme` vê estas mudanças na tela:

- Um botão `Secondary` é o preenchido tonal.
- Um hover, um foco e uma pressão são uma camada da cor do rótulo sobre o botão. Um botão preenchido ou tonal também
  sobe para a elevação 1 no hover.
- O rótulo de um botão `Outline` é on-surface-variant e o contorno é outline-variant.
- Um botão `Ghost` é o botão de texto do Material: rótulo em primary e 12dp de padding em cada lado.
- Um botão `Link` ganha a camada de estado no hover, no foco e na pressão.
- Um botão preenchido ou tonal desabilitado tem o container em on-surface a 0.1 e o rótulo em on-surface-variant a
  0.38. Um botão contornado ou de texto desabilitado esmaece o rótulo e não desenha container, e o contornado mantém o contorno.
- Um botão nunca é mais estreito que 58dp, onde eram 64.

Veja [O visual inteiro de uma parte](DesignSystem-pt-BR#o-visual-inteiro-de-uma-parte-e-as-receitas-de-um-botão).

### `GradientSink.Add` responde o id com que um gradiente é declarado

*Since **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="public string Add(VectorPaint paint)" src="src/eQuantic.UI.Web" -->

Para um realizador do próprio app. `GradientSink.Add` recebe a pintura e responde o id, onde antes recebia um id feito
por quem chamava. `WebRealizer.GradientId` não é mais público: o sink da página é dono dos ids, então um id nomeia
sempre um único gradiente. (#1947)

```csharp
var id = gradients.Add(paint);   // antes: var id = WebRealizer.GradientId(run); gradients.Add(id, paint);
```

### Os ajustes de um botão, de uma alternância, de um pressable e de um link são argumentos

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="bool keepsPosition = false" src="src/eQuantic.UI.Primitives" -->

```csharp
Button("Save", onPressed: Save, disabled: !valid, loading: saving)      // era: new Button("Save", onPressed: Save) { Disabled = !valid, Loading = saving }
IconButton(Icon(Icons.Heart), "Like", onPressed: Like, selected: liked)  // era: new IconButton(…) { Selected = liked }
Checkbox(any, ToggleAll, "Select all", indeterminate: some)              // era: new Checkbox(any, ToggleAll, "Select all") { Indeterminate = some }
Chip("Paid", ChipKind.Tag, variant: Variant.Success)                     // era: new Chip("Paid", ChipKind.Tag) { Variant = Variant.Success }
SegmentedControl(ranges, range, Pick, stretch: false, size: SizeVariant.Small)
// era: new SegmentedControl(ranges, range, Pick) { Stretch = false, Size = SizeVariant.Small }
Pressable(row, Open, label: "Open", canRequestFocus: false)              // era: new Pressable(row, Open) { Label = "Open", CanRequestFocus = false }
Link("/docs/Storage", title, keepsPosition: true)                        // era: new Link("/docs/Storage", title) { KeepsPosition = true }
```

`Disabled`, `Expand` e `Loading` de `Button`, `Disabled` e `Selected` de `IconButton`, `Disabled`,
`Label`, `Error` e `Indeterminate` de `Checkbox`, `Chip.Variant`, `Stretch`, `Size` e `Disabled` de `SegmentedControl`,
os oito ajustes de `Pressable` (`Label`, `Selected`, `Disabled`, `Expanded`, `Role`, `CanRequestFocus`,
`Mixed` e `TreePlace`) e os quatro de `Link` (`Label`, `Current`, `OpensBeside` e `KeepsPosition`) são somente leitura.
Cada construtor os recebe como parâmetros opcionais depois dos que já tinha, e a sua fábrica os espelha, então uma
chamada posicional compila sem mudança. `Pressable.OnPressed` e `Link.Destination`, que já eram parâmetros do
construtor, também são somente leitura. Um inicializador que definia um deles não compila mais (CS0200): passe-o pelo
nome. (#2143)

### O raster de uma curva é só do realizador

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="record struct CurvePixels" src="src/eQuantic.UI.Native.Components" -->

`IconRasterCache.Get` sai. Ele recebia um tamanho em dp e uma escala, que não dizem em que pixels uma curva fica. O
realizador pede sozinho o raster de um nó, então um app mostra uma curva com `Icon`, `Vector` ou `Drawing`, e um
`IIconRasterizer` do próprio app é chamado como antes. (#2430)

### Uma pirâmide é percorrida por um kernel

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="record struct BlurKernel" src="src/eQuantic.UI.Native.Engine" -->

Para código que desenha com o próprio motor: `Blur.Apply` recebe um `BlurKernel` onde recebia um raio.
`Blur.Apply(image, BlurKernel.Backdrop(radius))` desenha o que desenhava, e `BlurKernel.Gaussian(x, y)` é o desvio que
`BoxStyle.Blur` nomeia.

### O `Offset` de uma área de rolagem é o seu começo, e o `Request` a move

`ScrollView.Offset` é onde uma área começa, lido quando ela é desenhada pela primeira vez, em todos os alvos. No Photon
uma área que ninguém tinha rolado ainda também seguia um `Offset` com que era construída depois, e na web uma área
desenhada em 0 seguia o primeiro, mesmo depois de a pessoa a ter rolado. Peça com um `Request` de uma versão nova, que
move a área em todos os alvos:

```csharp
new ScrollView(rows) { Request = new ScrollRequest(version) { Offset = 500 } }
// antes: new ScrollView(rows) { Offset = 500 }, construída de novo sobre uma área que estava em 0
```

Uma área aberta além do fim do que ela contém fica nesse fim, e continua lá quando chega mais conteúdo. Então uma página
que carrega as suas linhas depois de desenhada e põe a pessoa de volta onde estava pede com um `Request` quando as linhas
já chegaram. Duas áreas que se revezam no mesmo lugar são uma só para a árvore, e a segunda fica onde a primeira estava:
dê a cada uma um `Key`, e cada uma começa no seu próprio `Offset`. Uma área que passa ao outro `Axis` começa de novo, no
`Offset` com que é construída então.

Na web uma navegação começa as áreas de rolagem da página seguinte nos seus próprios offsets. Uma barra lateral que cada
página construía para si ficava onde estava de uma página à outra: ponha-a no
[layout](ServerIntegration-pt-BR#uselayout-uma-moldura-em-volta-de-cada-página) que o app nomeia com `UseLayout`, e que
fica enquanto as páginas mudam.

Para um shell seu, `ScrollRegion.Fallback` e o `fallback` de `ScrollClock.ScrollBy` deixaram de existir: a
posição da área guarda o seu offset desde o primeiro frame. `ScrollClock.Settle` recebe o `LayoutNode` da área. (#2641)

### A imagem sem janela de um app com `Unified` se desloca

Um app com `WindowChrome.Unified` que tira as suas imagens com `--Eq:Photon:ScreenshotPath` passa a recebê-las com as margens da
janela (#2733). No Mac, o conteúdo de `SafeArea(…, SafeEdges.WindowControls)` começa 74 mais para dentro, e um `SafeArea` simples
começa 28 mais abaixo. No Windows, o primeiro termina 138 antes e o segundo começa 32 mais abaixo. Um build que compara essas
imagens as tira de novo. Uma janela com a barra de título do próprio sistema é desenhada como era, exceto num app que
aplica uma cultura ao iniciar: a imagem agora sai nessa cultura, com qualquer uma das duas barras.

### `FrameTick.TimeMs` é um `double`

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="? FrameTick.TimeMs is a double" -->

O tempo de um frame era um `float` de milissegundos, cujos passos chegam a 2 ms depois de 4 horas e 40 minutos, então o movimento ficava irregular num app que continuava aberto. Agora ele é um `double`, e código que o guarda num `float` encontra o CS0266. Guarde o tempo como `double` e estreite a diferença:

```csharp
private double _startedAtMs;                          // era: private float _startedAtMs;
var elapsed = (float)(tick.TimeMs - _startedAtMs);    // era: tick.TimeMs - _startedAtMs
```

O `DeltaMs` continua um `float`. O `LayoutContext.TimeMs` também é um `double`, e os métodos do Photon que recebem o tempo de um frame recebem um `double`, ao qual um `float` ainda chega. (#2674)

### O `HandleKey` de uma superfície de código recebe a tecla que o Option mudou

Um tipo do próprio app que implementa `ICodeSurfaceModel` recebe mais um argumento em `HandleKey`, a tecla pressionada
quando o Option mudou o caractere que ela escreve, ou null (#2629). Um que não tem atalho de Option com uma letra o ignora:

```csharp
public bool HandleKey(string key, KeyModifiers modifiers, KeyboardConvention convention, ITextClipboard? clipboard,
    string? unmodified = null)
// antes: HandleKey(string key, KeyModifiers modifiers, KeyboardConvention convention, ITextClipboard? clipboard)
```

Código que chama `CodeEditorController.HandleKey` ou `CodeKeymap.Handle` compila como está.

### O JSON de uma Server Action dá a um membro o nome do seu gêmeo

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class MemberNames" src="src/eQuantic.UI.Server" -->

Uma página não precisa de mudança. Um cliente que você escreveu à mão e que chama uma Server Action lê `iD` onde lia `id`, e lê
e envia um membro pelo nome dele onde usava o de um `[JsonPropertyName]`, que uma action já não conhece. Um membro para o qual o
modelo não tem propriedade fica de fora, onde um `[JsonExtensionData]` o recolhia: envie-o no dicionário, sob o nome desse membro.
O JSON seu que você escreve ou lê com `EqJson.Options` também passa a ter esses nomes, letra por letra: `{"Name":"a"}` já não
preenche `Name`. Dê-lhe opções feitas para ele, `EqJson.Create`, onde o `[JsonPropertyName]` vale e um nome é lido em qualquer
caixa.

```csharp
// era: JsonSerializer.Serialize(product, EqJson.Options)
JsonSerializer.Serialize(product, EqJson.Create(JsonNamingPolicy.CamelCase));
```

Nessas, as entradas de um dicionário marcado com `[JsonExtensionData]` são escritas entre os membros, como o .NET as escreve,
onde eram um array que nenhum leitor conseguia ler. (#2988, #2990)

### Um programa que chama uma action lê os membros que o valor recebeu

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="TwinWire" src="src/eQuantic.UI.Server" -->

Nada muda numa página. Um programa seu que chama uma Server Action ou lê o stream de um tópico por HTTP não encontra mais no
JSON os membros calculados dos records do app. Responda a ele de um endpoint próprio com `app.MapGet`, que escreve toda
propriedade pública. (#2357)

### Os uploads ficam numa pasta nova quando o app não declara nenhuma

Um app sem `Eq:Uploads:Folder` começa com a pasta vazia depois da atualização, então um arquivo enviado pela metade, ou que
nenhuma Server Action tinha recebido, é enviado de novo. Nada mais lê a pasta antiga nem remove o que expirou nela: apague
`equantic-uploads` na pasta temporária do sistema (#3009).

Uma pasta que você declara é criada fechada para outras contas. Se outra conta precisa lê-la, crie-a com as permissões
antes de o app iniciar.

### Uma coluna flexível de uma tabela tem pelo menos 64 dp

`DataColumn.MinWidth` passa a ser também a menor largura de uma coluna flexível, e é de 64 dp a menos que você diga outra.
Uma tabela cujas colunas fixas ocupavam o espaço todo espremia essa coluna até nada, e agora rola de lado. Dê à coluna a
menor largura em que o seu texto se lê bem, ou deixe-a encolher como antes:

```csharp
new DataColumn("Cliente", GridTrack.Flex(), MinWidth: 200)   // a tabela rola onde 200 dp não cabem
new DataColumn("Nota", GridTrack.Flex(), MinWidth: 0)        // encolhe até nada, como antes
```

Um `ScrollView` que você tenha posto em volta de uma tabela para a rolar de lado já não é preciso. Deixá-lo não muda nada
do que uma pessoa vê. (#2722)

### Uma inserção ou exclusão da planilha responde se fez alguma coisa

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="public bool Insert(SheetAxis axis" src="src/eQuantic.UI.Sheet" -->

`SheetController.Insert` e `SheetController.Delete` respondem um `bool`, e uma chamada que o ignora compila como antes. Uma
inserção que empurraria uma célula para fora da última linha ou coluna da planilha escrevia por cima de outra célula, e
agora não muda nada, então um app que insere a pedido de uma pessoa lê a resposta:

```csharp
if (!sheet.Insert(SheetAxis.Rows, at: 0)) ShowNotice(); // era: sheet.Insert(SheetAxis.Rows, at: 0);
```

**O que um app vê mudar sem erro algum:** a cópia de uma célula vazia põe uma linha vazia na área de transferência, onde não
punha nada, e um recorte numa planilha sem calculadora se gasta na primeira colagem, como já era numa com calculadora
([os comandos da planilha](ListsAndData-pt-BR#inserir-apagar-e-copiar-no-tamanho-do-excel)). (#2268, #2269)

### Um caractere de commit espera por uma palavra que abrevia a sua entrada

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="_moved || item.Preselect" src="src/eQuantic.UI.Code" -->

Um provedor do próprio app cujas entradas têm `CommitCharacters` vê um deles ser digitado sozinho onde antes ele aceitava o
que a lista tivesse selecionado: sem nenhuma palavra digitada, depois de um caractere só, e depois de uma palavra que não
começa a entrada nem as suas partes ([o que um caractere de commit aceita](CodeEditor-pt-BR#o-que-um-caractere-de-commit-aceita)).
Uma palavra digitada inteira também fica acima de toda entrada mais longa, em todo uso de `CodeFuzzyMatch`. Nada deixa de
compilar (#2933).

Enter faz o mesmo numa lista que um espaço abriu (`' '` em `TriggerCharacters`): ele termina a linha enquanto nenhuma letra
da palavra foi digitada. Tab aceita a primeira entrada como antes.

Marque com `Preselect = true` a entrada que deve ser aceita ali. Uma entrada a que uma tecla ou o ponteiro foi é aceita também.

### Os caracteres de um provedor de assinaturas levam o nome dele

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="SignatureTriggerCharacters" src="src/eQuantic.UI.Code" -->

`ICodeSignatureProvider.TriggerCharacters` e `RetriggerCharacters` são agora `SignatureTriggerCharacters` e
`SignatureRetriggerCharacters`. Um provedor de completar também tem um `TriggerCharacters`, então uma classe que respondia aos
dois dava uma lista só para ambos: com `['.']` as assinaturas deixavam de abrir em `(`, e numa página a forma de as separar
não compilava.

```csharp
// Before
public IReadOnlyList<char> TriggerCharacters => ['(', '['];
public IReadOnlyList<char> RetriggerCharacters => [',', ')'];

// After
public IReadOnlyList<char> SignatureTriggerCharacters => ['(', '['];
public IReadOnlyList<char> SignatureRetriggerCharacters => [',', ')'];
```

Uma classe que implementa os dois e declara só `TriggerCharacters` continua a compilar. As assinaturas dela agora abrem em
`(`, o do próprio contrato, então declare os caracteres delas se precisarem de outros. (#3016)

### As opções de um app seguem uma regra

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class UISwitches" src="src/eQuantic.UI.Server" -->

Três configurações tinham dois jeitos de ser ditas, e desligar algo tinha cinco. Cada uma tem um agora, e o compilador
nomeia cada linha a mudar, com CS1061 ou CS0117 (#2367):

| era | escreva |
| --- | --- |
| `options.WithSsr(false)`, `options.EnableSsr = false` | `options.ServerRendering = false` |
| `[Page("/x", DisableSsr = true)]` | `[Page("/x", ServerRendering = false)]` |
| `options.WithoutPoweredByHeader()`, `options.DisablePoweredByHeader = true` | `options.PoweredByHeader = false` |
| `options.UseLinkedShellStylesheet()` | `options.LinkedShellStylesheet = true` |
| `options.UseThemeCookie("acme-theme", 30)` | `options.ConfigureThemeCookie(cookie => { cookie.Name = "acme-theme"; cookie.Days = 30; })` |
| `options.WithoutThemeCookie()` | `options.ConfigureThemeCookie(cookie => cookie.Enabled = false)` |
| `options.WithAssetProvider<T>()` | `options.AddAssetProvider<T>()` |
| `options.AllowedDeserializationAssemblies.Add(assembly)` | `options.AllowServerActionTypesFrom(assembly)` |
| `options.HtmlShell.…` | `options.ConfigureHtmlShell(shell => shell.…)` |
| `options.ContentSecurity.…` | `options.ConfigureContentSecurityPolicy(csp => csp.…)` |
| `shell.SetTitle("Acme")`, `shell.SetHtmlClass("dark")` | `shell.Title = "Acme"`, `shell.HtmlClass = "dark"` |
| `shell.AddDescription("…")` | `shell.ConfigureMetadata(seo => seo.Description("…"))` |
| `shell.AddScript(new Uri("https://…"))`, `AddStylesheet`, `AddPreconnect` | os mesmos, com o endereço: `shell.AddScript("https://…")`, ou um arquivo do app a partir da raiz, `"/js/app.js"` |
| `gtm.WithoutConsent()` | `gtm.RequireConsent = false` |
| `gtm.WithConsentGrants(grants)` | `gtm.ConsentGrants = grants` |
| `gtm.WithDataLayerName("eqData")` | `gtm.DataLayerName = "eqData"` |
| `gtm.WithoutSpaPageViews()` | `gtm.TrackSpaPageViews = false` |
| `gtm.WithEnvironment(auth, preview)` | `gtm.EnvironmentAuth = auth; gtm.EnvironmentPreview = preview;` |

Uma propriedade não encadeia, então um shell escrito como uma corrente só abre um bloco:

```csharp
.ConfigureHtmlShell(shell =>
{
    shell.Title = "Acme";
    shell.ConfigureMetadata(seo => seo.Description("O que o app é"));
    shell.AddHeadTag(HtmlTag.Meta("theme-color", "#3b82f6"));
})
```

A lambda entregue ao `ConfigureHtmlShell` roda quando os serviços do app já existem, e antes rodava dentro do `AddUI`. Uma
linha depois do `AddUI` que lia o que a lambda tinha posto agora lê cedo demais.

### O cache de imagens sai da pasta do projeto

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class ImageOptimizationOptionsValidator" src="src/eQuantic.UI.Images" -->

As cópias otimizadas ficavam em `obj/eQuantic/image-cache`, uma pasta que um app publicado não tem. Sem `CacheDirectory`
elas vão para uma pasta do próprio app sob a pasta temporária do sistema, que o servidor nomeia no log, então o primeiro
pedido de cada tamanho é otimizado mais uma vez depois da atualização. Um app cuja máquina esvazia essa pasta entre
implantações nomeia uma própria, no código ou em `Eq:Images:CacheDirectory`. O `ImageOptimizationOptions.Validate()` e o
`AllowedWidths` saíram: as opções são conferidas na partida do app. (#2367)

### Os tipos do servidor são dele

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="internal class ServerRenderingService" src="src/eQuantic.UI.Server" -->

`HtmlTemplateEngine`, `TemplateContext`, `HotReloadService`, `ServerRenderingService` com a sua interface e o seu resultado,
as capacidades que uma renderização entrega a uma página (`SsrConsent`, `SsrThemeController`, `SsrCultureController`,
`SsrUiDispatcher`), a classe `ServerActionRegistry`, `ThemeCookie`, `CultureRouteMap` e a sua constraint, as tags dos
metadados (`MetaTag`, `NameMetaTag`, `PropertyMetaTag`, `LinkTag`) e as dos assets (`ScriptAsset`, `InlineScriptAsset`,
`StylesheetAsset`, `InlineStyleAsset`) são internos, e código que nomeia um deles encontra CS0122. Nada que um app escreve
precisava deles: ele recebe a interface da capacidade, uma página declara os seus metadados no `SeoBuilder`, um componente
declara os seus scripts e estilos no `AssetBuilder`, e `IServerActionRegistry` continua sendo o registro que um app substitui. O `Set` não é mais oferecido em todo
`Dictionary<string, string>` de um arquivo que importa `eQuantic.UI.Server`: escreva `headers["x"] = "y"`. (#2374)

### Um arquivo cujo nome um catálogo não consegue guardar não tem membro

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class WrittenPath" src="src/eQuantic.UI.Native.Build" -->

Um arquivo em `Assets`, ou uma fonte que o app leva, cujo nome tem um caractere de controle, um separador de linha ou
de parágrafo (U+2028, U+2029) ou, no macOS e no Linux, uma barra invertida não tem membro em `Vectors` nem em `Fonts`.
O build nomeia o arquivo numa linha. Renomeie o arquivo, e o membro volta com o nome novo (#3036).

---

### `ServerActionDescriptor.ParameterTypes` foi embora

Um app que registra uma Server Action por conta própria, com `IServerActionRegistry.RegisterAction`, tira a linha que o
definia. O endpoint lê os parâmetros de `Method`, com os seus padrões e o seu token de cancelamento, e o código que lia os
tipos faz o mesmo (#3013):

```csharp
var types = descriptor.Method.GetParameters().Select(parameter => parameter.ParameterType);   // era: descriptor.ParameterTypes
```

## Para 0.3.0-preview.2

**O que ficou mais simples.**
- **As configurações da pessoa chegam a todo frame:** um app Photon segue o tamanho do texto, o menos movimento e o contraste do sistema no iOS, no Android e no Windows, e um componente lê `context.ReducedMotion` onde lê a densidade, na web e no Photon ([as configurações da pessoa](DesignSystem-pt-BR#as-configurações-da-pessoa-modo-contraste-menos-movimento-e-tamanho-do-texto)). Um app feito com o SDK não escreve nada para isso. (#499)
- **Um app no Mac acompanha o sistema enquanto roda:** a janela do macOS aplica uma mudança de claro ou escuro, de Aumentar Contraste ou de Reduzir Movimento no momento em que a pessoa a faz, sem reiniciar. Um app feito com o SDK não escreve nada para isso. (#1382)
- **Uma seção com a sua própria tipografia:** um `Theme` em volta de parte de uma tela, cujo `TextFamily` ou `MonoFamily` difere do app, define as fontes de todo texto abaixo dele, o código e os componentes montados lá dentro incluídos, na web, no Photon e num email; uma família que traz arquivos é declarada pela página que a usa ([Uma seção com as suas próprias fontes](WriteOnceComponents-pt-BR#uma-seção-com-as-suas-próprias-fontes)). Nada muda onde a seção nomeia as fontes do próprio app. (#2300)
- **O ícone de um botão, de um campo ou de uma ação:** o ícone à frente de um botão, o ícone de um botão de ícone, o
  ícone à frente de um campo, o ícone do seletor de cultura e o ícone de uma ação revelada são cada um um nó, um ícone
  de um pacote ou um componente do próprio app
  ([Interação e acessibilidade](Interaction-pt-BR#o-ícone-de-um-botão-de-um-campo-ou-de-uma-ação-é-um-nó-do-próprio-app)).
- **Uma fórmula é escrita com ajuda:** cada referência de uma fórmula ganha um tom, no texto e como contorno na grade,
  uma seta ou um clique aponta uma referência para dentro da fórmula, F4 percorre as suas âncoras, e as funções que um
  calculador conhece se completam enquanto são digitadas, com a dica do argumento sendo escrito, na célula e na barra
  de fórmulas, na web e no Photon ([Fórmulas](Formulas-pt-BR#editar-uma-fórmula)). Uma planilha com
  `new FormulaCalculator()` não escreve nada para isso. (#2210)
- **Um cabeçalho se fixa ou se recolhe sobre a sua área de rolagem:** o `SliverAppBar` se recolhe numa toolbar que fica no topo, o `SliverPersistentHeader` se fixa ou se recolhe, e um `SliverMainAxisGroup` solta o cabeçalho da seção no fim dela, na web e no Photon por igual, com o visual do recolhimento declarado como `BoxStyle.Collapsed` e nada reconstruído ([Listas e Dados](ListsAndData-pt-BR#sliverpersistentheader-slivermainaxisgroup-e-sliverappbar-cabeçalhos-que-se-fixam-e-se-recolhem), [Estilo](Styling-pt-BR#uma-caixa-que-acompanha-o-recolhimento-do-seu-cabeçalho)).
- **Foco:** um componente segura o foco do teclado como um `FocusNode`, envolve qualquer filho em `Focus` e chama `RequestFocus()`, `Unfocus()`, `NextFocus()` ou `PreviousFocus()` de um handler, e um `FocusScope` decide com o `TraversalEdgeBehavior` do Flutter para onde o Tab vai na sua borda, na web e no Photon igualmente ([Foco: um componente segura o teclado](Interaction-pt-BR#foco-um-componente-segura-o-teclado)). (#1897)
- **Um painel, uma camada ou um banner é uma chamada da fábrica:** `Anchored(anchor, panel, open: isOpen, onDismiss: Close)`,
  `Overlay(sheet, modal: false)` e `Banner(Variant.Warning, title, primaryAction: retry)`, onde uma tela escrevia um
  inicializador.
- **Um texto, uma imagem ou um componente de estado é uma chamada da fábrica:** `Text(content, italic: true)`,
  `Image(src, w, h, focalPoint: new Point(0.3f, 0.7f))` e `Badge(dot: true)`, onde uma tela escrevia um inicializador.
- **Um campo de texto é uma chamada:** `TextEntry(name, Rename, label: "Name", autofocus: true, selectOnFocus: true)`, e `TextInput`, `NumberInput` e `MoneyInput` recebem `disabled:` do mesmo jeito ([Campos e estilos](FieldsAndStyles-pt-BR#um-campo-de-texto-recebe-cada-ajuste-como-argumento)).
- **Um valor que se anima:** `AnimatedBuilder(value, shown => …)` entrega ao seu builder um número a caminho de
  `value`, no movimento que recebe, e desenha o que o builder devolve a cada frame, o arco de um anel ou os dígitos de
  um contador, na web e no Photon, sem controller a criar nem a descartar
  ([Um valor que se anima](WriteOnceComponents-pt-BR#um-valor-que-se-anima-animatedbuilder)). (#1559)
- **Um loop que pulsa, se apaga ou corre à vez:** `LoopMotion` escala e apaga além de deslizar, numa curva, para lá e
  para cá e com uma fase à frente dos irmãos, então o pulso de um ponto ao vivo e um indicador de digitação são poucos
  nós sem controller, iguais na web e no Photon
  ([Dar vida a um filho em loop](WriteOnceComponents-pt-BR#dar-vida-a-um-filho-em-loop-loopmotion)). (#713)
- **Um pacote opcional dispensa a versão:** `<PackageReference Include="eQuantic.UI.Lucide" />` restaura na versão do
  próprio SDK, e todo nome que um app define é `Eq…`, com uma raiz só no `appsettings` (`Eq:ServerActions`, `Eq:Photon`)
  ([Arquitetura de pacotes](PackageArchitecture-pt-BR#o-sdk-fixa-os-irmãos-na-própria-versão)).
- **Um arrastável, um ajustável, um stepper ou um seletor é uma chamada:** `Draggable(sheet, axis: DragAxis.Horizontal, min: -96)`,
  `Stepper(count, Set, min: 1, max: 9)` e `DatePicker(day, Pick, disabled: true)`, onde uma tela escrevia um
  inicializador. (#2144, #2149)
- **Uma grade constrói só as linhas à vista:** `SliverGrid(count, gridDelegate, itemBuilder)` dispõe ladrilhos de um só tamanho num `CustomScrollView` ao lado de outros slivers, com os dois delegates do Flutter, uma quantidade fixa de colunas e uma largura máxima de ladrilho, e constrói só as linhas à vista e no cache em volta delas, na web e no Photon ([Listas e dados](ListsAndData-pt-BR#slivergrid-uma-grade-que-constrói-só-as-linhas-à-vista)). (#2066)
- **Um nó com chave sem `new`:** toda fábrica recebe a `key` do nó como a sua última cauda, as do SDK e as geradas
  para os seus componentes, e uma lista com a chave do que mostra mantém o elemento de cada item, o seu foco e o seu
  estado quando uma reconstrução a reordena, na web e no Photon ([Toda fábrica recebe uma chave](DeclarativeSurface-pt-BR#toda-fábrica-recebe-uma-chave)). (#2500)
- **O servidor precisa de uma chamada:** o `app.MapUI()` responde também aos Server Actions, onde quer que o app tenha posto o seu próprio middleware, e o `AddUI` pode ser chamado por uma biblioteca além do app, com uma configuração só para os dois ([O endpoint dos Server Actions](ServerIntegration-pt-BR#o-endpoint-dos-server-actions), [O AddUI pode ser chamado mais de uma vez](ServerIntegration-pt-BR#o-addui-pode-ser-chamado-mais-de-uma-vez)).
- **Um tema carrega records próprios:** uma linguagem de design ou um app declara um record, o responde a partir de `IAppTheme.Values` e um componente o lê com `context.Theme.Value<T>()`, na web e no Photon, uma subárvore o sobrescreve com `With(values:)`, e o `eQuantic.UI.Material` publica os papéis que deriva como `MaterialColorRoles` ([Os records próprios de um tema](DesignSystem-pt-BR#os-records-próprios-de-um-tema)). (#2464)
- **Uma linha centrada mantém o começo ao alcance:** um `Row` ou um `Column` com `MainAlign.Center` ou `MainAlign.End`
  cujos filhos são maiores do que ele passa a começá-los no seu início também na web, como no Photon, e um scroller em
  volta alcança todos eles. O que cabe fica onde estava, e um invólucro escrito para contornar isso pode sair. (#2596)
- **Uma expressão regular responde como a do .NET:** `Regex`, seus matches, grupos, substituições e `Split` atravessam
  para o navegador, onde um padrão era recusado pelo build ou, em `Regex.IsMatch(texto, padrão)`, lido como o JavaScript
  o lê: `\w` aceita `é` e `$` para só no line feed em todos os alvos. Um padrão que o navegador não consegue casar como
  o .NET lança `NotSupportedException` quando é construído
  ([Recursos suportados](SupportedFeatures-pt-BR)). (#1131)
- **Os títulos de um list-detail recebem o seu próprio conteúdo:** `ListDetail(list, detail, listTitle: () => "Inbox")` recebe os títulos como builders, como os seus painéis, então um glifo ao lado das palavras ou uma contagem também é um título ([Os títulos do ListDetail](Components-pt-BR#os-títulos-do-listdetail-recebem-o-seu-próprio-conteúdo)). (#2086)
- **O foco se move por direção:** `FocusInDirection(TraversalDirection.Down)` leva o teclado à parada mais próxima abaixo da que o tem, decidida a partir de onde cada parada é desenhada, e mover para cima logo depois refaz o mesmo caminho, na web e no Photon igualmente; o `directionalTraversalEdgeBehavior` de um `FocusScope` diz o que esse movimento faz na sua borda ([Mover por direção](Interaction-pt-BR#mover-por-direção)). (#1898)

### Os `children` de um contêiner passados por posição chegam a `key`

Toda fábrica agora recebe `key` antes dos `children` finais de um contêiner, então uma chamada que passava `children`
por posição, depois de todos os outros argumentos, entrega a coleção a `key`, e o compilador a recusa (CS1503, uma
coleção não é uma `string`). Dê-lhe o nome, como toda chamada documentada faz:

```csharp
Column(Space.S3, MainAlign.Start, CrossAlign.Stretch, false, null, null, default, default, children: [ … ])
// antes: Column(Space.S3, MainAlign.Start, CrossAlign.Stretch, false, null, null, default, default, [ … ])
```

Uma fábrica gerada para um componente do próprio app recebe `key` da mesma forma, antes de `children` finais que têm
um valor por omissão. Um componente cujo construtor recebe um parâmetro chamado `key` o mantém como o que a sua
fábrica espelha. (#2500)

### Uma fábrica entregue pelo nome é escrita como lambda

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="string? key = null, VisualNode[]? children = null" src="src/eQuantic.UI.Components" -->

Uma fábrica só com parâmetros obrigatórios podia ser entregue pelo nome, como em `Select(Mermaid)`. Agora ela tem um
`key` opcional, e o C# não faz um delegate de um método cujos parâmetros opcionais o delegate deixa de fora: CS0411, ou
CS0123 onde o tipo do delegate está escrito. Chame-a numa lambda. Vale para as fábricas do SDK e para as geradas para os
componentes do próprio app:

```csharp
Column(children: [.. sources.Select(source => Mermaid(source))])
// antes: Column(children: [.. sources.Select(Mermaid)])
```

Um componente entregue assim guarda o seu lugar na lista, não o seu item: aproveite e dê-lhe um `key`. (#2500)

### Um host montado à mão declara as configurações da pessoa

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="record SystemSettings" src="src/eQuantic.UI.Primitives" -->

Um app feito com o SDK não muda nada: o seu shell monta o host. Código que monta um `PhotonHost` por conta própria (uma ferramenta, um teste, um host de design) declara as quatro configurações com que o seu frame desenha, num único registro com todo membro `required`, e encontra CS7036 ou CS1503 onde não o fez.

```csharp
new PhotonHost(root, theme, new SystemSettings { Mode = ThemeMode.Light, Contrast = ContrastLevel.Standard, ReducedMotion = false, TypeScale = 1 }, width, height)
// era new PhotonHost(root, theme, ThemeMode.Light, width, height)

host.Settings = host.Settings with { Mode = mode };   // era host.Mode = mode;
```

- `PhotonHost.Settings` substitui `Mode`, `Contrast` e `ReducedMotion`, e o `typeScale` do construtor some: é o `TypeScale` do registro. Atribuir um registro igual não pede nada; outro pede um frame, e constrói de novo só os componentes que leem o que mudou.
- `PhotonRealizer.Realize` recebe um único `SystemSettings settings` onde recebia `mode`, `contrast`, `typeScale` e `reducedMotion`.
- O construtor de `MarkupHost` ganha `reducedMotion`, e o de `ComponentContext` um último `reducedMotion`, ambos false quando omitidos.
- No Windows, `PhotonWindow.Run` recebe um `ThemeMode?` onde recebia um `ThemeMode` e `followSystemTheme`: null segue o modo do sistema, um modo o fixa.
- `LayoutContext` recebe o menos movimento no construtor (`reducedMotion`), e o seu `ReducedMotion` init-only some: um valor posto por um inicializador chegava depois de o `ComponentContext` do frame ser criado. Escreva `new LayoutContext(…, reducedMotion: true)` onde escrevia `new LayoutContext(…) { ReducedMotion = true }`.
- No Windows, `WindowsTheme.SystemMode()` e `WindowsTheme.IsColorSetChange(nint)` somem: a única leitura do sistema que o shell faz agora é o seu registro de configurações, que uma janela construída à mão recebe pelo modo null de `PhotonWindow.Run`. `WindowsTheme` mantém a barra de título.

```csharp
window.Run(root, theme, null)             // era window.Run(root, theme, mode, followSystemTheme: true)
window.Run(root, theme, ThemeMode.Dark)   // inalterado
```

`PhotonTester` e `ComponentTester` ganham `reducedMotion` (e `PhotonTester` `contrast`), de modo que um teste declara a configuração que um componente sob teste lê ([Testes](Testing-pt-BR)).

### Uma janela Photon num Mac declara se segue o modo do sistema

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="ThemeMode? mode, int maxFrames = 0" src="src/eQuantic.UI.Native.Shell.MacOS" -->

Um app feito com o SDK não muda nada: é o runner dele que chama a janela. No macOS, `PhotonWindow.Run` recebe um `ThemeMode?` sem valor padrão onde recebia `ThemeMode mode = ThemeMode.Light`: null segue o claro ou escuro do sistema enquanto a janela está aberta, um modo o fixa. Código que roda a janela por conta própria e não passava um modo encontra CS7036.

```csharp
window.Run(root, theme, ThemeMode.Light)   // era window.Run(root, theme): a janela continua clara
window.Run(root, theme, mode: null)        // segue o claro ou escuro do sistema
window.Run(root, theme, ThemeMode.Dark)    // inalterado
```

Aumentar Contraste e Reduzir Movimento são seguidos qualquer que seja o modo. (#1382)

### `RenderChannels` recebe o tema com que a página é renderizada

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="eQuantic.UI.Web.RenderChannels.Theme.get" src="src/eQuantic.UI.Web" -->

Código que monta um `RenderChannels` por conta própria (um teste que renderiza um componente, um host próprio)
encontra CS7036: o tema com que a página é renderizada é agora o primeiro argumento, para que uma ponte desenhada
num tema próprio saiba se as fontes dela diferem das da página.

```csharp
new RenderChannels(theme, density: Density.Compact)   // era new RenderChannels(density: Density.Compact)
```

O `ComponentTester` e o servidor já passam o seu tema; um app que só serve páginas não muda nada.

### `EffectiveTypeStyle.Resolve` recebe as fontes em vigor

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="static eQuantic.UI.Primitives.EffectiveTypeStyle.Resolve(this eQuantic.UI.Primitives.TextEntry! entry, eQuantic.UI.Primitives.IAppTheme! theme, eQuantic.UI.Primitives.IAppTheme! faces)" src="src/eQuantic.UI.Primitives" -->

Quem lê a árvore e resolve sozinho a aparência de um texto (um realizer, um teste) encontra CS1501 onde chama
`Resolve`: a fusão de um papel, um nó e um tema agora recebe o tema cujas FONTES estão em vigor, à parte do tema
que define o papel.

```csharp
text.Resolve(theme, faces, content)   // era text.Resolve(theme, content)
entry.Resolve(theme, faces)           // era entry.Resolve(theme)
```

Passe o tema do app como `faces` onde nenhuma seção está acima do texto, e o `Theme` mais próximo acima dele onde
houver um. Uma árvore que só monta nós não muda nada.

### O ícone de um botão, de um campo e de uma ação revelada recebem o nó do desenvolvedor

```csharp
Button("New", onPressed: Create, leading: Icon(Icons.Plus))                      // was Button("New", onPressed: Create) { Leading = Icons.Plus }
IconButton(Icon(Icons.Heart), "Like", selectedIcon: Icon(Icons.HeartFilled))     // was IconButton(Icon(Icons.Heart), "Like") { SelectedGlyph = Icon(Icons.HeartFilled) }
TextInput(value, onChanged, "Email", leading: Icon(Icons.Mail))                  // was leading: Icons.Mail
new FormInput(form, "email", leading: Icon(Icons.Mail))                          // was leading: Icons.Mail
CultureSwitcher(languages, icon: Icon(LucideIcons.Globe))                        // was CultureSwitcher(languages) { Icon = LucideIcons.Globe }
new SwipeableRow(row, "Archive", Icon(Icons.Check))                              // was new SwipeableRow(row, "Archive", Icons.Check)
iconButton.Icon            // was iconButton.Glyph
iconButton.SelectedIcon    // was iconButton.SelectedGlyph
```

Um glifo não se converte em nó, então uma chamada que passava um escreve `Icon(...)` em volta dele, como o Flutter pede
`Icon(...)` em cada um desses lugares. O `Leading` de um botão, o `Icon` de um seletor de cultura e o `SelectedGlyph` de
um botão de ícone eram membros `init` e passam para o construtor, então um inicializador de objeto que definia um
encontra CS0200 e o passa pelo nome. O `glyph:` de um botão de ícone é `icon:`, e o código que lia `Glyph` ou
`SelectedGlyph` lê `Icon` ou `SelectedIcon`, um nó. `IconButton(Icon(Icons.Close), "Close")` compila sem mudança.

O nó é desenhado inteiro, numa caixa que declara o tamanho e a cor que o glifo tinha: um `Icon` que não nomeia nenhum
dos dois fica como era, e um que nomeia os seus os mantém, onde um botão de ícone jogava fora o tamanho e a cor do seu
nó. Na web essa caixa leva a cor do ícone, então o `svg` do ícone não carrega classe de cor própria.

### O assistente de entrada próprio de um calculador lê as posições da entrada

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="eQuantic.UI.Sheet.ISheetEntryAssist.CallStart" src="src/eQuantic.UI.Sheet" -->

Um app que passa `new FormulaCalculator()` não muda nada. Um `ISheetCalculator` do próprio app cujo `Assist` responde um
`ISheetEntryAssist` próprio encontra CS0535: `Language` sai, já que nada o lia, `References` não recebe mais a célula, o
cursor e a seleção são o `CodePosition` e o `CodeRange` da entrada, e `CallStart`, onde a dica fica, é novo.

```csharp
IReadOnlyList<SheetReferenceMark> References(string text)                         // era References(string text, CellRef cell)
CodeRange? ReferenceSlot(string text, CodePosition caret)                           // era ReferenceSlot(string text, int offset)
CodePosition? CallStart(string text, CodePosition caret)                            // novo
(string Text, CodeRange Selection) CycleAnchor(string text, CodeRange selection)    // era (string Text, int Caret) CycleAnchor(string text, int offset)
```

### Uma região de planilha do Photon diz onde a sua lista e a sua dica são desenhadas

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="SheetRegion.Notes" src="src/eQuantic.UI.Native.Components" -->

```csharp
var (bounds, surface, element, visible) = region;                    // não compila mais
var (bounds, surface, element, visible, offered, notes) = region;
```

Para um teste que lê o que `PhotonRealizer.Realize` devolve. `SheetRegion` ganha `Offered`, a caixa da lista de
completação, e `Notes`, as caixas da dica, no fim, então uma desconstrução posicional os nomeia, e a construção compila
como antes.

### As factories de uma superfície de planilha e de código recebem a sua lista e a sua dica

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="int highlightedOption = -1, System.Collections.Generic.IReadOnlyList<eQuantic.UI.Primitives.Positioned!>? notes = null, string? key = null) -> eQuantic.UI.Primitives.SheetSurface!" src="src/eQuantic.UI.Components" -->

`SheetSurface(...)` e `CodeSurface(...)` recebem `options`, `optionsOrigin`, `highlightedOption` e `notes` no fim, os
knobs que um inicializador definia. Uma chamada compila como antes; código compilado contra as factories antigas é
compilado de novo.

```csharp
SheetSurface(grid, sheet, options: list, optionsOrigin: at, highlightedOption: 0)   // era new SheetSurface(grid, sheet) { Options = list, … }
```

### `AppBar.Scrolled` foi embora

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class SliverAppBar" src="src/eQuantic.UI.Components" -->

Um `AppBar` não recebe mais `Scrolled`, e nada é mantido ao lado dele. A caixa da barra declara sozinha o visual dela rolada, a partir do slot de navegação do tema, como `BoxStyle.Scrolled` ([Estilo](Styling-pt-BR#o-que-fica-dentro-de-um-cabeçalho-que-rola)), então uma barra dentro de qualquer cabeçalho acompanha a rolagem desse cabeçalho. Um inicializador que o definia deixa de compilar (CS0117):

```csharp
Pinned(AppBar(Text("Inbox")))                       // was new AppBar(Text("Inbox")) { Scrolled = scrolled }
new SliverAppBar(title: Text("Inbox"), pinned: true)  // a bar that collapses, in a CustomScrollView
```

**Migração:** apague `Scrolled = …` do `AppBar`. Ponha a barra num `Pinned` para que ela acompanhe a rolagem, ou escreva um `SliverAppBar`. Uma barra fora de qualquer cabeçalho nunca mostra o visual rolado. (#1558)

### O protocolo de sliver recebe um `SliverContext`

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="record SliverContext" src="src/eQuantic.UI.Components" -->

`Sliver.Layout` e `Sliver.Build` recebem o `SliverContext` da área junto das constraints, e as constraints e a geometria se alargam. Um sliver que um app escreveu encontra erros de compilação onde os sobrescreve (CS0534, CS0115), e onde monta as constraints (CS7036):

```csharp
public override SliverGeometry Layout(SliverConstraints constraints, SliverContext context)   // was Layout(SliverConstraints constraints)
public override VisualNode Build(SliverConstraints constraints, SliverContext context)        // was Build(SliverConstraints constraints)
inner.Layout(constraints, context)                    // a sliver that holds another passes the context down
new SliverConstraints(offset, overlap, paint, remainingCache, viewport, cacheExtent)   // was without overlap, the second argument
```

O `SliverContext` carrega o tema em que a área constrói (`context.Theme`). `SliverConstraints` ganhou `Overlap`, o segundo parâmetro, e `SliverGeometry` ganhou `MaxScrollObstructionExtent` e `Inner`, que têm valor padrão, então `new SliverGeometry(extent, paint, first, last)` continua compilando. Um `Deconstruct` de qualquer um dos dois lista os membros novos. **Migração:** acrescente o parâmetro às duas sobrescritas e repasse-o a todo sliver que o sliver guarda; um sliver que fixa um cabeçalho próprio o fixa em `constraints.Overlap`. (#1558)

### `Navigable.FocusVersion` saiu

```csharp
private readonly FocusNode _focus = new();
// no Build:   Focus(focusNode: _focus, child: navigable)   // era new Navigable(...) { FocusVersion = _version }
// num handler: _focus.RequestFocus();                      // era _version++
```

Um composto retomava o teclado por uma versão que incrementava. Agora faz isso por um `FocusNode` que o componente
segura: envolva o `Navigable` em `Focus` com esse nó, e chame `RequestFocus()` onde a versão era incrementada. O pedido
vale depois da escrita que o segue, como a versão valia, então um campo que a mesma mudança remove já saiu antes.
O `TreeView` faz isso sozinho, então um app que só o usa não escreve nada.

### `Focus` e `FocusScope` estão no escopo de todo arquivo

`UI.Focus(child, …)` e `UI.FocusScope(child, …)` entram nas factories que todo arquivo tem no escopo, então um app
que declara o seu próprio componente `Focus` ou `FocusScope` encontra uma ambiguidade (CS0121) onde o chama depois de
atualizar: renomeie o componente do app, ou chame-o como `MyApp.Focus(...)`. O `IVisualNodeVisitor` ganha um membro
para cada nó novo; um app que implementa o visitor os acrescenta. (#1897)

### Os ajustes de um painel ancorado, de uma camada e de um banner são argumentos

```csharp
Anchored(anchor, panel, open: isOpen, onDismiss: Close, placement: AnchorPlacement.BottomEnd)
// era: new Anchored(anchor, panel) { Open = isOpen, OnDismiss = Close, Placement = AnchorPlacement.BottomEnd }
Overlay(sheet, modal: false, label: "Filters")                     // era: new Overlay(sheet) { Modal = false, Label = "Filters" }
Popover(trigger, content, open, placement: AnchorPlacement.TopCenter)    // era: new Popover(…) { Placement = … }
Tooltip(child, message, placement: AnchorPlacement.BottomCenter)         // era: new Tooltip(…) { Placement = … }
Banner(Variant.Warning, title, primaryAction: retry, onDismiss: Hide)    // era: new Banner(…) { PrimaryAction = retry, OnDismiss = Hide }
Drawer(content, open, edge: DrawerEdge.End, width: 280)                  // era: new Drawer(…) { Edge = DrawerEdge.End, Width = 280 }
```

Os doze ajustes de `Anchored` (`Placement`, `At`, `Gap`, `Open`, `OnDismiss`, `MatchAnchorWidth`, `OpenOnHover`,
`PanelRole`, `ActiveIndex`, `DescribesAnchor`, `ScrimStyle` e `Motion`), os cinco de `Overlay` (`Modal`, `Label`,
`Alert`, `Open` e `Motion`), `Popover.Placement`, `Tooltip.Placement`, o `PrimaryAction`, o `SecondaryAction` e o
`OnDismiss` de `Banner`, e o `Edge` e o `Width` de `Drawer` são somente leitura. Cada construtor os recebe como
parâmetros opcionais depois dos que já tinha, e a sua fábrica os espelha, então uma chamada posicional compila sem
mudança. Um inicializador que definia um deles não compila mais (CS0200): passe-o pelo nome. (#2140, #2141)

### Os ajustes de um texto, de uma imagem e dos componentes de estado são argumentos

```csharp
Text("Draft", italic: true, transition: fade)                  // era: new Text("Draft") { Italic = true, Transition = fade }
Text("", TypeRole.BodyM, spans: [new TextRun("Read "), link])  // era: new Text("", TypeRole.BodyM) { Spans = [...] }
Image(src, 220, 220, focalPoint: new Point(0.3f, 0.7f), zoom: 1.5f)  // era: new Image(src, 220, 220) { FocalPoint = …, Zoom = … }
Avatar("AB", name: "Ana", status: PresenceStatus.Online)       // era: new Avatar("AB", name: "Ana") { Status = … }
Badge(dot: true)                                               // era: new Badge { Dot = true }
EmptyState(icon, title, action: retry, secondaryAction: back)  // era: new EmptyState(icon, title) { Action = retry, … }
Markdown(source, style: theme)                                 // era: new Markdown(source) { Style = theme }
PageIndicator(5, page, variant: Variant.Secondary)             // era: new PageIndicator(5, page) { Variant = … }
```

O `Italic`, o `ExcludeFromSemantics`, o `Spans`, o `Gradient` e o `Transition` de `Text`, o `DarkSource`, o
`CornerRadius`, o `FocalPoint` e o `Zoom` de `Image`, o `ImageSource` e o `Status` de `Avatar`, o `Neutral`, o `Dot` e
o `Ring` de `Badge`, o `Action` e o `SecondaryAction` de `EmptyState`, `Markdown.Style` e `PageIndicator.Variant` são
somente leitura. Cada construtor os recebe como parâmetros opcionais depois dos que já tinha, e a sua fábrica os
espelha, então uma chamada posicional compila sem mudança. Um inicializador que definia um deles não compila mais
(CS0200): passe-o pelo nome. Uma imagem confere o ponto focal e o zoom quando é construída, e a
`ArgumentOutOfRangeException` nomeia `focalPoint` ou `zoom`, onde nomeava a propriedade. (#2147)

### Os ajustes de um campo de texto são argumentos

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="bool selectOnFocus = false" src="src/eQuantic.UI.Primitives" -->

```csharp
TextEntry(name, Rename, label: "Name", onSubmit: Commit, selectOnFocus: true);
// era: new TextEntry(name, Rename) { Label = "Name", OnSubmit = Commit, SelectOnFocus = true }
TextInput(email, SetEmail, "Email", disabled: saving, onFocusChanged: Check);
// era: new TextInput(email, SetEmail, "Email") { Disabled = saving, OnFocusChanged = Check }
```

Todo ajuste de `TextEntry` é só de leitura, e o seu construtor e a sua fábrica recebem todos: `label`, `placeholder`,
`disabled` e `obscure` onde a fábrica já os tinha, depois `description`, `invalid`, `onSubmit`, `onFocusChanged`,
`kind`, `formatter`, `role`, `autofocus`, `selectOnFocus` e `lines`. `TextInput` recebe `disabled`, `autofocus`,
`obscure` e `onFocusChanged`, e `NumberInput` e `MoneyInput` recebem `disabled`, do mesmo jeito. Um initializer que
definia um deles não compila mais, com CS0200 em `TextEntry` e CS0272 nos três componentes, cujos setters
continuam privados: passe-o como argumento. (#2142)

### O modelo de uma superfície de planilha ouve um clique antes de o teclado mudar

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="eQuantic.UI.Primitives.ISheetSurfaceModel.PressBegins" src="src/eQuantic.UI.Primitives" -->

Um modelo do próprio app por trás de um `SheetSurface` (um `ISheetSurfaceModel` que não o `SheetController`) encontra
CS0535: `PressBegins()` é novo, chamado por cada alvo quando um clique na grade começa, antes de levar o teclado à
planilha. O `SheetController` o usa para manter a dica da barra de fórmulas num clique que aponta; um modelo sem nada
a fazer ali o deixa vazio.

```csharp
public void PressBegins() { }   // novo: um clique na grade começa
```

### `AnimatedBuilder` está em escopo em todo arquivo

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class AnimatedBuilder" src="src/eQuantic.UI.Primitives" -->

`UI.AnimatedBuilder(value, builder, …)` junta-se às factories que todo arquivo tem em escopo, então um app que declara
o seu próprio componente `AnimatedBuilder` encontra uma ambiguidade (CS0121) onde o chama depois de atualizar: renomeie
o componente do app, ou chame-o como `MyApp.AnimatedBuilder(...)`. `IVisualNodeVisitor` ganha um membro para o novo
nó; um app que implementa o visitor o adiciona. (#1559)

### Os extremos de um loop são `from` e `to`

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="float phase = 0" src="src/eQuantic.UI.Primitives" -->

```csharp
LoopMotion(bar, LoopEffect.SlideX, from: -0.35f, to: 1.05f, durationMs: 1200, hideAtRest: true);
// era: new LoopMotion(bar, LoopEffect.SlideX, fromX: -0.35f, toX: 1.05f, durationMs: 1200) { HideAtRest = true }
```

Os extremos de um loop estão agora na unidade do seu efeito, uma fração da largura, um fator ou uma opacidade, então
`fromX` e `toX` passam a `from` e `to`: uma chamada que os nomeava encontra CS1739, e um código que lia `FromX` ou `ToX`
encontra CS1061. Todo ajuste do `LoopMotion` é só de leitura e o construtor recebe todos, então um inicializador que
definia `HideAtRest`, `Effect` ou `DurationMs` encontra CS0200: passe `hideAtRest:` como argumento. Um loop criado com
`repeat: AnimationRepeat.None`, ou com uma `phase` fora de 0 até 1, lança uma exceção ao ser criado. (#713)

Um loop toma as medidas do seu filho nos dois alvos. O navegador lhe dava a largura da coluna, então um filho com largura
própria deslizava por uma fração da coluna: agora desliza por uma fração de si mesmo, e um filho mais largo, ou um
extremo mais distante, traz de volta a distância antiga. Um texto ou uma linha que se ajusta ao conteúdo dentro de um
`OpacityMask` toma agora a largura da sua coluna no navegador, como faz sozinho e como o Photon o desenha, então o
gradiente corre por essa largura: dê ao filho uma largura própria para manter o gradiente sobre as palavras. (#713)

### Uma passada do RHI é `IDisposable`

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="interface IRhiCommandList : IDisposable" src="src/eQuantic.UI.Native.Engine" -->

Para um backend do próprio app. `IRhiCommandList` é `IDisposable`, e o renderizador descarta toda passada que começa,
então um frame que lança no meio de uma passada deixa o dispositivo pronto para o próximo. Uma implementação ganha um
`Dispose` que larga uma passada nunca submetida, e não faz nada depois de `Submit`.

```csharp
public void Dispose() { if (!_submitted) Abandon(); }   // uma passada que lançou é largada, nunca deixada aberta
```

### Os nomes do SDK são `Eq…`, e um pacote opcional leva a versão do SDK

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="EQ4011" src="src/eQuantic.UI.Sdk/Sdk" -->

Tudo o que um app escreve fora do C# passa de `EQuantic…` para `Eq…`, e um build ou uma partida que ainda usa um
nome antigo para, dizendo o que escrever no lugar: o SDK lê um nome antigo só para recusá-lo, nunca como configuração.

- **Propriedades.** Renomeie cada propriedade `EQuantic…` do seu csproj, do seu `Directory.Build.props`, da sua linha
  de comando e do ambiente do seu CI para `Eq…` (`EQuanticSourceMaps` vira `EqSourceMaps`, `EQuanticSigningIdentity`
  vira `EqSigningIdentity`, `EQuanticBundleId` vira `EqBundleId`, `EnableEQuanticUICompilation` vira
  `EqEnableCompilation`), e o metadado `EQuanticFont="true"` num `EmbeddedResource` para `EqFont="true"`. Apague
  `IsEQuanticDevMode`, que agora é do próprio SDK. `EQuanticUIVersion` não tem nome novo: o SDK não a lê mais, e todo
  pacote `eQuantic.UI` leva a versão do SDK. Um projeto fora do SDK que a lê (um `Directory.Build.props` que alimenta um
  `PackageVersion` central, por exemplo) precisa de uma propriedade com um nome seu. Um build que ainda nomeia uma delas
  falha com [EQ4011](Diagnostics-pt-BR), listando cada nome antigo com o novo. Um pacote de ícones seu declarado com
  `EQuanticIconPack.marker` agora é `EqIconPack.marker`, e a referência a um pacote feito com o antigo falha com EQ4011
  nomeando o pacote.
- **Targets.** `CompileEQuanticUI` vira `EqCompile` e `CopyEQuanticRuntime` vira `EqCopyRuntime`; todo outro target
  `EQuantic…` vira `Eq…`. **Aja sobre este:** o MSBuild aceita um gancho num target que não existe, então
  um target seu ordenado com `BeforeTargets` ou `AfterTargets` `CompileEQuanticUI`, `CopyEQuanticRuntime` ou
  `EQuanticVectors` deixa de rodar sem erro nenhum. Procure os nomes antigos nos seus projetos e escreva `EqCompile`,
  `EqCopyRuntime` e `EqVectors`.
- **Configuração.** Uma raiz só, `Eq`: mova a seção `"EQuantic"` do `appsettings.json` para `"Eq"`
  (`EQuantic:ServerActions` vira `Eq:ServerActions`, e assim `Eq:ContentSecurityPolicy`, `Eq:FrameHost`,
  `Eq:ServerEvents` e `Eq:Uploads`), e a seção `"Photon"` para dentro dela como `Eq:Photon`. No ambiente
  `EQuantic__X` vira `Eq__X` e `Photon__X` vira `Eq__Photon__X`; numa linha de comando `--Photon:MaxFrames 120` vira
  `--Eq:Photon:MaxFrames 120`. Um app que ainda tem uma seção que o SDK lia sob a raiz antiga não parte: o
  servidor para na partida e um app Photon antes de abrir a janela, cada um nomeando a chave antiga e a nova. Uma seção
  sua sob `EQuantic` ou `Photon` (um `"Photon": { "AppId": … }` de uma biblioteca de rede, por exemplo) nunca foi do SDK
  e fica como está.
- **Versões.** Tire o `Version` de toda referência `eQuantic.UI.*`, com ou sem Central Package Management:
  `<PackageReference Include="eQuantic.UI.Lucide" />` leva a versão do SDK, e `Version="$(EQuanticUIVersion)"` continua
  funcionando até você tirá-lo, desde que nada defina a propriedade: sem valor ela é vazia, e a referência fica sem versão. Uma versão de outro número, num `Version`, num `VersionOverride` ou num `PackageVersion`
  central, falha com [EQ4010](Diagnostics-pt-BR). Ao lado da árvore de código-fonte do próprio repositório um pacote é
  um projeto: uma referência sem versão falha com [EQ4012](Diagnostics-pt-BR), que manda escrever o `ProjectReference`.

Os nomes antigos são recusados nas linhas 0.x e 1.x e saem no primeiro preview do 2.0.

### Os ajustes de um arrastável, de um ajustável, de um stepper e de um seletor são argumentos

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="DragAxis axis = DragAxis.Vertical" src="src/eQuantic.UI.Primitives" -->

```csharp
Draggable(sheet, Settle, axis: DragAxis.Horizontal, min: -96, max: 0)
// era: new Draggable(sheet, Settle) { Axis = DragAxis.Horizontal, Min = -96, Max = 0 }
Adjustable(handle, Resize, role: AdjustableRole.Separator, label: "Panel width")
// era: new Adjustable(handle, Resize) { Role = AdjustableRole.Separator, Label = "Panel width" }
Stepper(count, Set, min: 1, max: 9, suffix: " guests")   // era: new Stepper(count, Set) { Min = 1, Max = 9, Suffix = " guests" }
Calendar(day, Pick, label: "Check-in")                    // era: new Calendar(day, Pick) { Label = "Check-in" }
DatePicker(day, Pick, disabled: saving)                   // era: new DatePicker(day, Pick) { Disabled = saving }
```

Os sete ajustes de `Draggable` (`Axis`, `Min`, `Max`, `RestOffset`, `OnMoved`, `Normalized` e `Follows`), os cinco de
`Adjustable` (`Value`, `Role`, `ValueText`, `Axis` e `Label`), os sete de `Stepper` (`Min`, `Max`, `Step`, `Size`,
`Disabled`, `Suffix` e `Label`), `Calendar.Label`, o `Disabled` de `DatePicker`, `DateTimePicker`, `TimePicker` e
`Select`, e o `TitleHidden` de `DatePicker`, `DateTimePicker` e `Select` são somente leitura. Cada construtor os
recebe como parâmetros opcionais depois dos que já tinha, e a sua fábrica os espelha, então uma chamada posicional
compila sem mudança. `Draggable.OnReleased` e `Adjustable.OnAdjust`, que já eram parâmetros do construtor, também são
somente leitura. Um inicializador que definia um deles não compila mais, com CS0200 para `Draggable`, `Adjustable` e
`Stepper` e CS0272 para o calendário e os seletores, cujos setters continuam privados: passe-o pelo nome.
(#2144, #2149)

### `ScrollView.OnViewportChanged` informa o `Size` da viewport

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="eQuantic.UI.Primitives.ScrollView.OnViewportChanged.get -> System.Action<eQuantic.UI.Primitives.Size>?" src="src/eQuantic.UI.Primitives" -->

Uma área de rolagem informa o tamanho da sua viewport, as duas extensões do espaço dentro do rolador, onde informava um só número, a extensão ao longo do seu eixo. `ScrollView.OnViewportChanged` é `Action<Size>?`, e a forma `Action<float>?` saiu, sem nada mantido ao lado. Um handler que um app escreveu encontra erro de compilação onde usa o número (CS0029 onde o guarda, CS0123 onde é um grupo de métodos):

```csharp
OnViewportChanged = viewport => _height = viewport.Height   // was h => _height = h
```

**Migração:** leia `viewport.Height` onde o handler lia o número numa área vertical, e `viewport.Width` numa horizontal. `viewport.Width` numa área vertical é a extensão através do eixo, de onde um `SliverGrid` conta as suas colunas. O `OnViewportChanged` próprio de um `CodeBlock` mantém o seu `Action<float>?`. (#2066)

### `SliverConstraints` recebe `CrossAxisExtent`

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="eQuantic.UI.Components.SliverConstraints.CrossAxisExtent.get -> float" src="src/eQuantic.UI.Components" -->

`SliverConstraints` ganhou `CrossAxisExtent`, o `crossAxisExtent` do Flutter, como último parâmetro do construtor, sem valor padrão, então um sliver que monta as constraints de outros (um grupo próprio) não consegue esquecer de repassá-lo. Onde um app monta uma, encontra CS7036:

```csharp
new SliverConstraints(offset, overlap, paint, remainingCache, viewport, cacheExtent, crossAxisExtent)   // was without crossAxisExtent, the last argument
```

**Migração:** repasse a extensão que o seu sliver recebeu (`constraints.CrossAxisExtent`) aos slivers que ele guarda. O construtor da entrada do protocolo de slivers acima também a recebe, depois dos seis argumentos que ela mostra. Um `Deconstruct` das constraints lista o membro novo por último. (#2066)

### O `app.UseServerActions()` acabou: o `MapUI` mapeia as actions

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class ServerActionsEndpoint" src="src/eQuantic.UI.Server" -->

Um app que chama `UseServerActions` encontra CS1061 (`UseServerActions` e o `ServerActionsMiddleware` público foram removidos): apague a linha. O `MapUI` mapeia `POST /api/_equantic/actions`, anônimo para o middleware de autorização do ASP.NET Core e decidido pela regra do próprio SDK, e o endpoint roda depois de todo o pipeline do app.

```csharp
app.UseAuthentication();
app.UseAuthorization();
// app.UseServerActions();   // apague
app.MapUI();
```

O que responde diferente:

- **O middleware escrito depois da chamada antiga agora roda antes de toda action.** Uma checagem em todo pedido `/api/*` ou uma página de código de status que estava depois do `UseServerActions` roda agora antes de uma action.
- **Sob uma fallback policy, uma action `[AllowAnonymous]` está aberta.** Ela era respondida com 401 pela ordem documentada, porque o middleware do ASP.NET Core desafiava o endpoint de fallback do shell antes de o middleware das actions rodar. Uma action que não nomeia nenhum requisito continua respondida com 401, pela regra do SDK.
- **Um chamador autenticado é lido onde quer que o app tenha escrito o `UseAuthentication`.** Um app que escrevia o `UseServerActions` antes dele respondia 401 a um chamador autenticado de uma action `[Authorize]`.
- **A categoria de log é `eQuantic.UI.Server.ServerActionsEndpoint`.** Uma entrada `Logging:LogLevel` para `eQuantic.UI.Server.ServerActionsMiddleware` é ignorada sem aviso: renomeie.
- **Todo app agora responde `POST /api/_equantic/actions`: leia isto.** Um app que deixou de fora o `UseServerActions` de propósito, ou cujas actions nunca eram alcançáveis, agora expõe toda `[ServerAction]` dos assemblies que escaneia, inclusive uma biblioteca escaneada só pelas páginas. Ponha o `[Authorize]` da própria action em toda action que não deve ficar aberta, ou defina uma fallback policy (`SetFallbackPolicy(...RequireAuthenticatedUser())`), sob a qual uma action que não nomeia requisito é respondida 401.
- **O caminho é do SDK.** Uma rota do app em `/api/_equantic/actions` agora é ambígua com ele. E o `MapUI` em um `RouteGroupBuilder` pega o prefixo do grupo para as páginas, enquanto o navegador continua postando no caminho fixo: chame o `MapUI` no aplicativo, não em um grupo.
- **Um `IAuthorizationHandler` que tem sucesso quando o endpoint é anônimo agora libera toda action `[Authorize(Policy = …)]`: confira o seu.** O endpoint carrega `AllowAnonymous`, como os de uploads e de eventos do servidor, e uma policy é avaliada com o `HttpContext` como recurso. Um handler escrito como contorno de um requisito global, que tem sucesso para um endpoint com `IAllowAnonymous`, responde também pelas actions; faça-o checar o requisito da própria action, ou deixe as actions de fora.
- **Um container ou o otimizador de imagens nomeado por duas chamadas de `AddUI` diz o mesmo nas duas.** `UseGtm("GTM-X")` e `UseImageOptimization(...)` chamados por uma biblioteca e pelo app valem uma vez quando as configurações são iguais, e são recusados na partida, nomeando a configuração, quando diferem: o gate de consentimento ou a qualidade da primeira chamada nunca vence em silêncio.
- **O result handler de autorização do próprio app deixa de ver as actions.** Uma action recusada é respondida com o 401 ou 403 JSON do SDK, que o runtime lê; páginas e navegações continuam passando pelo handler.

### `SsrCacheDuration`, `MapScriptJs` e `MapPages` acabaram

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class ServerActionsEndpoint" src="src/eQuantic.UI.Server" -->

Três membros que nada lia saem, e cada um encontra um erro de compilação onde era chamado.

```csharp
[Page("/pricing")]                                  // era [Page("/pricing", SsrCacheDuration = 60)]
app.MapGet("/theme.js", () => Results.Text(js, "text/javascript"));   // era app.MapScriptJs("/theme.js", () => js)
app.MapUI();                                        // era app.MapPages(); app.MapUI();
```

- `PageAttribute.SsrCacheDuration`: apague o argumento nomeado. Toda página é respondida com `Cache-Control: no-store`, e o documento de uma página leva um nonce e estado por usuário, então nunca foi guardado em cache.
- `ScriptEndpointExtensions` e as duas sobrecargas de `MapScriptJs`: escreva `MapGet` com o mesmo caminho, que é tudo o que o método fazia.
- `UIExtensions.MapPages`: apague a chamada. O `MapUI` mapeia toda página, e um app que chamava os dois mapeava cada página duas vezes.

Os membros removidos, para quem procura nos erros do build: `ScriptEndpointExtensions` e as duas `MapScriptJs`, `UIExtensions.MapPages`, `ServerActionsMiddleware` (o construtor e o `InvokeAsync`), `ServerActionRequest`, `UIExtensions.UseServerActions` e `PageAttribute.SsrCacheDuration`.

### `With` recebe os records a pôr sobre o tema

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="System.Collections.Generic.IReadOnlyList<object!>? values = null) -> eQuantic.UI.Primitives.IAppTheme!" src="src/eQuantic.UI.Primitives" -->

O `AppThemeExtensions.With` ganha `IReadOnlyList<object>? values = null` como último parâmetro, e a assinatura sem ele saiu. Uma chamada compila como estava escrita, e um projeto compilado contra a antiga é compilado de novo.

```csharp
theme.With(values: [inks with { Paper = paper }])
```

### `ThemeBridge.SerializeJson` recebe o escritor de um record

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="System.Func<object!, string!>? writeRecord = null) -> string!" src="src/eQuantic.UI.Web" -->

Código que escreve o JSON de um tema por conta própria passa a função que escreve um record, `ThemeBridge.SerializeJson(theme, record => …)`: o servidor entrega o escritor do resultado de uma Server Action. Um tema que carrega records e é escrito sem a função lança uma exceção que nomeia o tema; um tema sem records escreve o JSON de sempre, e a chamada não precisa do segundo argumento.

### Os papéis claros on-container do Material são o tom 30

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="eQuantic.UI.Material.MaterialColorRoles" src="src/eQuantic.UI.Material" -->

Um app no `MaterialTheme` vê quatro cores claras mudarem: `on-primary-container`, `on-secondary-container`, `on-tertiary-container` e `on-error-container` passam do tom 10 para o tom 30, como o esquema atual do Google os declara (`#4F378B`, `#4A4458`, `#633B48` e `#8C1D18` no baseline, onde o pacote tinha `#21005D`, `#1D192B`, `#31111D` e `#410E0B`). O Success, o Warning e o Info do SDK seguem o mesmo tom no texto sobre um container. Uma captura de tela que contém uma dessas cores é tirada de novo.

### Um token de cor que o servidor escreve leva as pernas de contraste elevado só quando sobe

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="? EqJson writes a ColorToken as its twin holds it" -->

O `EqJson` escrevia todo `ColorToken` com `MoreLight` e `MoreDark`, iguais às pernas Standard quando o token não declarava nenhuma, e o navegador lia a presença delas como um token que muda no nível de contraste elevado, então um token que uma Server Action devolvia se hidratava numa classe que o servidor nunca escreveu. Um token agora cruza com essas pernas só quando `DiffersAtMore`; código que comparava o JSON de um token com as pernas presentes compara o novo formato.

### Os títulos de `ListDetail` são builders, no seu construtor

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="Func<VisualNode?>? listTitle" src="src/eQuantic.UI.Components" -->

```csharp
ListDetail(list, detail, back, listTitle: () => "Inbox", title: () => open?.Title)   // era ListDetail(list, detail, back) { ListTitle = "Inbox", Title = open?.Title }
```

**Migração:** `ListTitle` e `Title` são `Func<VisualNode?>?`, chamados uma vez por formato que mostra o painel, e o
construtor e a fábrica os recebem depois de `onBack`, então um `style` passado por posição passa a ser passado pelo
nome. O formato largo mostra o painel do detalhe também sem nada escolhido, então o builder do detalhe roda nesse caso
e responde por ele: `() => open?.Title`. Um builder que não devolve nada não desenha barra, como um título nulo.
(#2086)

### `PointerEvent` leva o seu `Delta`

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="Point Delta" src="src/eQuantic.UI.Primitives" -->

`PointerEvent` ganhou `Delta`, quanto o ponteiro andou desde o evento anterior, como o terceiro parâmetro do construtor.
Um app que só escuta não escreve nada. O código que constrói um evento ele mesmo, em geral o de um teste, passava `Kind`
nesse lugar e encontra CS1503 e CS7036, e um `Deconstruct` lista o membro novo em terceiro:

```csharp
new PointerEvent(PointerPhase.Down, at, Point.Zero, PointerKind.Mouse, buttons, modifiers, 1, Point.Zero, 0)
// era: new PointerEvent(PointerPhase.Down, at, PointerKind.Mouse, buttons, modifiers, 1, Point.Zero, 0)
```

**Migração:** passe `Point.Zero` num down, num up, num cancel e num scroll, e o caminho desde o último evento num move
([os eventos do ponteiro](Interaction-pt-BR#listener-o-ponteiro-bruto-sobre-qualquer-subárvore)). (#1664)

### Os links de um shell são um `SystemLinks`, e `UrlLauncher` o recebe

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="abstract class SystemLinks" src="src/eQuantic.UI.Native.Hosting" -->

Um app construído com o SDK não escreve nada: injeta `IUrlLauncher` como antes. O código da trilha Photon que derivava
de `UrlLauncher`, ou construía ele mesmo um `MacUrlLauncher` ou um `WindowsUrlLauncher`, encontra CS0509 ou CS0246: a
classe é sealed, as duas saíram, e o que um shell sabe dos links do seu sistema é um `SystemLinks`, cujos `Hand` e
`Claimed` são os dois membros que o launcher pedia à sua subclasse. Os mapas leem o mesmo.

```csharp
new UrlLauncher(policy, new MyLinks(), logger)   // era: new MyLauncher(policy, logger), um UrlLauncher
```

(#916)

---

## Para 0.3.0-preview.1

**O que ficou mais simples.**
- **Uma planilha calcula, e o app adere com um pacote e um argumento:** `<PackageReference Include="eQuantic.UI.Sheet.Formulas" />` e `new SheetController(calculator: new FormulaCalculator())` dão à planilha as fórmulas do Excel, no navegador e no Photon por igual ([Formulas](Formulas-pt-BR)). Um app que não referencia o pacote não tem nada disso no bundle nem no build.
- **Um pacote de C# write-once chega ao navegador:** um pacote que empacota seus fontes com um `EqSourceLibrary.marker` é compilado junto de cada app, como um projeto que o app referencia, e o `runtime.js` servido não muda ([Package Architecture](PackageArchitecture-pt-BR#uma-biblioteca-de-fontes-um-pacote-de-c-write-once)).
- **Uma página baixa os componentes que alcança, e nada mais:** o runtime que uma página carrega primeiro é um núcleo de 179.689 bytes em gzip, contra 425.369 na 0.2.0-preview.80, e o documento pré-carrega os módulos que a página importa, então uma primeira carga os busca numa só rodada ([Performance](Performance-pt-BR)). Nada do que um app escreve muda. (#2196: #2199, #2242, #2260, #2270, #2271)
- **Um componente ouve o app ser mostrado, escondido, pausado e retomado,** por `IAppLifecycle`, na web, no Windows, no Android, no Mac e no iPhone ([Capabilities](Capabilities-pt-BR)). (#2187, #2232)
- **Um leitor de tela ouve onde o cursor de um campo está e o que foi digitado, e que um campo é de senha,** no Windows e no Android, e uma superfície de código diz que está inválida. (#2259, #2261, #2263, #2183)

### `ISheetCalculator` se alarga, e `SheetController` o recebe

*Desde **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="interface ISheetCalculator" src="src/eQuantic.UI.Sheet" -->

`ISheetCalculator` é nova nesta versão, e `SheetController` a recebe como terceiro argumento opcional, então
`new SheetController(rows, cols)` compila como antes. Um app na 0.2.0-preview.80 não encontra nada do resto: só um
calculador escrito contra a `main` entre as duas versões, onde a costura veio primeiro com os valores tipados de uma
célula (#2206), encontra erros de compilação onde implementa a interface:

```csharp
calculator.Bind(cell, input);                       // NOVO: o input que o documento agora guarda em cell, reclamado ou não
SheetValue v = calculator.Evaluate(cell, document); // era Evaluate(cell, input, document)
calculator.Dependents(changedCells);                // era Dependents(cell); agora sobre um conjunto, cada resposta uma vez, em ordem
calculator.Circular;                                // NOVO: as células de um ciclo
calculator.Store(typed);                            // NOVO: como uma entrada digitada é guardada
calculator.Display(input);                          // NOVO: o input guardado como a cultura o mostra
calculator.Holder;                                  // NOVO: o documento que guarda o calculador
new SheetController(rows: 1000, cols: 26, calculator: calc)   // era new SheetController(rows, cols)
```

`Shift`, `Relocate`, `Move` e `Assist` também são declarados, para os releases seguintes: referências que seguem
inserções, exclusões, preenchimentos e movimentos, e a edição de uma fórmula. **Migração:** um calculador faz o bind de
um input quando é escrito e avalia o que fez o bind; implemente os membros novos, ou use `FormulaCalculator`, que os
implementa todos. Um documento guarda um calculador e um calculador é guardado por um documento: dar a mesma instância
a um segundo documento lança `InvalidOperationException`. Sem calculador nada muda: `=1+1` continua sendo o texto
digitado. (#989, #2208)

### Uma célula guarda o valor que significa, ao lado do que foi digitado

Uma célula de planilha é um número, um texto, um booleano, uma data ou um dos erros do Excel, lido uma vez na
cultura do app quando seu input é escrito. O snapshot carrega os dois, então um código que lia o texto de `Value`
encontra CS0029, uma desconstrução em dois encontra CS8129, e uma chamada que nomeia o parâmetro de `SetCell`
encontra CS1739:

```csharp
SheetCellSnapshot cell = document.Snapshot(at);
string typed = cell.Input;                 // era cell.Value
SheetValue meant = cell.Value;             // NOVO: o número, texto, booleano, data ou erro que significa
var (at2, input, value) = cell;            // era var (at2, value) = cell
document.SetCell(at, input: "1,000");      // o parâmetro era value
```

`SheetController.Fill` e `CommitFill` recebem se um preenchimento é uma série e se o Ctrl o trocou, os dois
opcionais. **Migração:** leia `Input` onde o código queria o texto que uma pessoa digitou, e `Value` onde queria o
que a célula guarda: uma soma, uma ordenação ou uma comparação. (#987, #2206)

### `SemanticNode` carrega o cursor de um campo e a marca de senha

`SemanticNode`, o que o leitor de tela de cada alvo lê, ganha `Selection` (onde o cursor está, ou o que está
selecionado) e `Obscured` (o campo é de senha), cada um no fim do construtor e do `Deconstruct`. Uma chamada por
posição compila sem mudança; uma desconstrução em dezoito encontra CS8129:

```csharp
var (role, id, bounds, label, value, disabled, @checked, expanded, current, selected, heading,
     live, range, place, extent, tree, invalid, description, selection, obscured) = node;   // mais duas
```

**Migração:** acrescente as duas saídas, ou leia os membros pelo nome (`node.Label`). (#2259, #2261)

### Uma chamada compila sem mudança, contra uma biblioteca recompilada

`UI.CodeSurface` recebe `description` e `invalid` (#2183), e o construtor de `SheetController`, `Fill` e
`CommitFill` recebem os argumentos opcionais acima. Uma chamada compila como antes; uma biblioteca compilada contra a
0.2.0-preview.80 que chama um deles é recompilada contra esta versão, ou encontra `MissingMethodException`.

### O que responde diferente

- **Um número agrupado de dezoito dígitos ou mais é um número** (`999,999,999,999,999,999` em en-US), e `1, Jan 2026`
  é uma data ali: uma letra em qualquer ponto deixa o leitor do próprio .NET decidir. Uma escrita vazia sobre uma
  célula vazia não muda nada, e uma série decrescente de horas continua sendo uma hora do dia. (#2214)
- **Um tipo simples como `case` de um `switch` testa o tipo**, como o C# faz. Era compilado para uma igualdade com a
  classe, sem diagnóstico. A sobrecarga de cinco argumentos de `string.CompareOrdinal` compila. (#2222, #2223)
- **O runtime é um conjunto de módulos.** A página servida carrega um núcleo e importa o módulo de cada componente
  onde o alcança, de `/_equantic/runtime/<hash>/`, com um `<link rel="modulepreload">` por módulo do seu grafo. Uma
  classe estática que não guarda estado, `UI` incluída, atravessa como uma função por método. Nada do que um app
  escreve muda. (#2242, #2260, #2270, #2271)

---

## Para 0.2.0-preview.80

**O que ficou mais simples.**
- **Uma área de rolagem compõe listas que constroem só o que está visível:** `CustomScrollView` posiciona slivers ao longo de um eixo e `SliverList` constrói só os itens à vista e o cache em volta, encontrando-os por aritmética sobre as extensões que o app declara. `ListView` agora é um `SliverList` em um `CustomScrollView` e se usa como antes ([Components](Components-pt-BR)).
- **Um diálogo, um aviso, um tooltip ou um avatar:** o que um diálogo, um toast, um banner, um estado vazio, um tooltip,
  um avatar e o cartão de consentimento mostram é um nó, uma linha com um ícone ou um componente do próprio app, e um
  diálogo é nomeado pelo seu título, seja qual for ([Components](Interaction-pt-BR#um-diálogo-um-aviso-um-tooltip-ou-um-avatar-mostra-o-conteúdo-do-próprio-app)).
- **Um atalho do foco é uma chamada da fábrica:** `Shortcut(child, chord, onPressed, focusScoped: true, enabled: open)`, onde uma tela escrevia `new Shortcut(…) { FocusScoped = true }` ([Componentes](Components-pt-BR)).
- **A navegação recebe o seu próprio conteúdo:** o título, o slot inicial e as ações de um `AppBar` são nós, então um logotipo ou uma linha com um glifo e uma palavra é o título e continua sendo o único título de nível 1 da tela, e o ícone de um destino é um nó escrito `Icon(Icons.Mail)`, um glifo de pacote ou um avatar ([Componentes](FieldsAndStyles-pt-BR#a-navegação-recebe-o-seu-próprio-conteúdo)).
- **Um acessor chega ao navegador como o C# o escreve:** o evento padrão de uma interface funciona lá como no
  .NET, uma base abstrata de componente ou um componente primitivo mantém o seu indexador, os seus estáticos e as
  suas propriedades calculadas, e uma marca que não pode significar nada num acessor é apontada na build em vez
  de ser ignorada.
- **Uma parte recebe um nome próprio:** `Semantics(child, label)` nomeia um composto que não desenha palavras, uma
  fileira de estrelas ou um glifo ao lado de um avatar, como uma imagem só ([Components](Interaction-pt-BR#uma-parte-recebe-um-nome-próprio)).
- **Photon no Windows:** o Narrator lê uma janela por UI Automation, uma janela recebe os arquivos que uma pessoa
  solta sobre ela ou escolhe, uma fonte variável embarcada é ajustada no seu peso, e uma linha cortada termina em
  reticências dentro da sua largura ([Photon](Photon-pt-BR)).

### Um diálogo, um toast, um banner, um estado vazio, um tooltip, um avatar e o cartão de consentimento recebem o conteúdo do próprio app

```csharp
Dialog(title, content: "It goes for good.", actions)          // era Dialog(title, body: "It goes for good.", actions)
new DialogAction(Child: "Delete", Delete)                      // era new DialogAction(Label: "Delete", Delete)
Toast(content: "Sent", action: "Undo", onAction: Undo)         // era Toast(message: "Sent", actionLabel: "Undo", onAction: Undo)
Banner(Variant.Info, "Offline", content: "Syncing later")      // era Banner(Variant.Info, "Offline", body: "Syncing later")
EmptyState(icon, "Inbox zero", content: "Nothing waits")      // era EmptyState(icon, "Inbox zero", body: "Nothing waits")
Tooltip(anchor, message: "Search")                             // era Tooltip(anchor, text: "Search")
Avatar(child: "JD", name: "Jane Doe")                          // era Avatar(initials: "JD", name: "Jane Doe")
CookieConsent("/privacy", title: "Cookies", content: "We count visits.", accept: "Allow", reject: "Refuse", policy: "Policy")
// era new CookieConsent("/privacy") { Title = "Cookies", Body = "We count visits.", AcceptLabel = "Allow",
//                                     RejectLabel = "Refuse", PolicyLabel = "Policy" }
dialog.Content    // era dialog.Body
action.Child      // era action.Label
toast.Content     // era toast.Message
toast.Action      // era toast.ActionLabel
banner.Content    // era banner.Body
emptyState.Content    // era emptyState.Body
tooltip.Message   // era tooltip.Text
avatar.Child      // era avatar.Initials
```

Cada texto é um nó onde era uma string, e uma chamada que passa as palavras por posição compila sem mudança, já que uma
string converte em nó. Uma que nomeia um parâmetro renomeado encontra CS1739 e nomeia o novo, e o código que lia um
membro renomeado lê o novo nome: o `body` de um diálogo, de um banner e de um estado vazio é `content` (o `AlertDialog.content` e o
`MaterialBanner.content` do Flutter), o `Label` de uma ação de diálogo é `Child`, o `message` de um toast é `content` e o
seu `actionLabel` é `action` (`SnackBar.content`), o `text` de um tooltip é `message` (`Tooltip.message`), e o `initials`
de um avatar é `child` (`CircleAvatar.child`). Os cinco textos do cartão de consentimento saem dos membros `init` para o
construtor, e, deixado nulo, cada um continua sendo o padrão localizado do SDK.

Um avatar desenha o seu `child` inteiro, nunca os dois primeiros caracteres, então passe as iniciais a desenhar.
`Avatar("")`, uma pessoa sem iniciais, continua desenhando o glifo de pessoa, como `Avatar()`. Ele mantém o seu tom quando tem um `name` ou um `child` string; um cujo `child` é outro nó toma
o primeiro tom da paleta, então um app que quer tons distintos passa `name:` (`name` é a semente do tom e o nome
acessível da foto). Um `Icon` entregue a um estado vazio, cujo `icon` agora é qualquer nó, mantém o seu tamanho e a sua
cor quando os nomeia, e é desenhado com os do círculo quando não nomeia nenhum.

Um diálogo é nomeado pelo seu título por meio de uma `LabelPart` que nomeia só o diálogo, então o seu elemento traz
`aria-labelledby` onde trazia `aria-label`; a ação de um toast é nomeada pelas suas palavras e não traz mais um
`aria-label` próprio; e a descrição de um tooltip segue as palavras do seu painel desenhado, então um tooltip de texto
simples mantém o id que tinha.

### O `FocusScoped` e o `Enabled` de um atalho são argumentos

```csharp
Shortcut(form, KeyChord.Command("s"), Save, focusScoped: true, enabled: canSave);
// era: new Shortcut(form, KeyChord.Command("s"), Save) { FocusScoped = true, Enabled = canSave }
```

`Shortcut.FocusScoped` e `Shortcut.Enabled` são somente leitura: o construtor os recebe como `focusScoped:` e
`enabled:`, e a fábrica `Shortcut` também. Um inicializador que definia um deles não compila mais (CS0200). (#2074)

### `AppBar` e `NavItem` recebem nós

`AppBar`, `NavItem` e `MergeSemantics` mudam de forma, e nada é mantido ao lado da antiga ([Components](FieldsAndStyles-pt-BR#a-navegação-recebe-o-seu-próprio-conteúdo)).

```csharp
AppBar(Text("Inbox"), actions: [search, filter, sort, more])   // era new AppBar("Inbox") { Actions = [search, filter, sort] }
new NavItem(Icon(Icons.Mail), "Inbox")                          // era new NavItem(Icons.Mail, "Inbox")
MergeSemantics(row, headingLevel: 1)                            // um título, nível 1 a 6
NavigationRail(items, page, Go, leading: logo)                  // era new NavigationRail(items, page, Go) { Leading = logo }
```

- **`AppBar` recebe nós.** O construtor é `AppBar(VisualNode title, VisualNode? leading = null, IReadOnlyList<VisualNode>? actions = null, NavigationTheme? style = null)`, e `Leading` e `Actions` deixam de ser propriedades `init`, então `new AppBar("T") { Leading = l, Actions = [a] }` vira `AppBar(Text("T"), leading: l, actions: [a])`. Uma string ainda converte, então `AppBar("Inbox")` compila sem mudança e `AppBar(Text("Inbox"))` é a mesma chamada escrita por extenso.
- **As ações são quaisquer nós, sem limite.** `AppBar.Actions` é `IReadOnlyList<VisualNode>?`: o código que lia uma ação como `IconButton` faz o cast, e o que dependia da `ArgumentException` na quarta ação confere a própria contagem.
- **`AppBar.Title` é um `VisualNode`.** O código que lia `bar.Title` como `string` fica com a string que passou.
- **O título é um título pela sua caixa.** Um título de texto continua sendo um `h1`, agora em volta do `span` do título; um título que contém uma `Row` ou outra caixa é uma `div` com `role="heading"` e `aria-level="1"`.
- **Os ícones de `NavItem` são nós.** `NavItem(VisualNode Icon, string Label, VisualNode? SelectedIcon = null)`: `new NavItem(Icons.Mail, "Inbox")` vira `new NavItem(Icon(Icons.Mail), "Inbox")`, e `Deconstruct` entrega nós. Nada converte um valor de `Icons` em nó. O código que desenhava `Icon(item.Icon, …)` desenha `item.Icon`, ao qual a barra e o rail entregam a cor e o tamanho de ícone.
- **`MergeSemantics` recebe `headingLevel`.** `MergeSemantics(child, headingLevel: 1)` é um título desse nível, de 1 a 6 (qualquer outro valor lança); a factory o espelha.
- **O `leading` do `NavigationRail` é parâmetro do construtor**, depois de `destinationBuilder`: `new NavigationRail(items, s) { Leading = l }` vira `NavigationRail(items, s, leading: l)`.

### Um `[ServerAction]` ou `[ServerOnly]` em um acessor é recusado (EQ2019)

Erro de compilação `EQ2019`, na palavra-chave do acessor. Um `[ServerAction]` em um getter, um setter, um acessor de indexador ou o `add`/`remove` de um evento (os padrões de uma interface e `[method: ServerAction]` num evento field-like incluídos) era aceito e não significava nada: nenhum stub era escrito, o servidor registrava o acessor como ação, e o navegador recebia o corpo do acessor, ou o perdia, em silêncio. Um `[ServerOnly]` em um acessor de propriedade ou de indexador, os padrões de uma interface incluídos, atravessava com o seu código de servidor. Mova o código para um método `[ServerAction]` e chame-o, ou para um método `[ServerOnly]` chamado do código do servidor, ou tire a marca. `[ServerOnly]` no `add` ou `remove` de um evento continua sendo como esse acessor fica no servidor.

Ao lado disso, um evento padrão de interface agora atravessa (era descartado em silêncio), uma inscrição por uma interface ou por um evento virtual cujo acessor fica no servidor é recusada com EQ2010, e um indexador, um estático ordenado ou uma propriedade calculada de uma base abstrata de componente ou de um componente primitivo passa a ser escrito no seu gêmeo.

### O escopo de foco e o enabled de um atalho são argumentos da factory

```csharp
Shortcut(child, chord, Save, focusScoped: true, enabled: canSave)   // era new Shortcut(child, chord, Save) { FocusScoped = true, Enabled = canSave }
```

`FocusScoped` e `Enabled` de `Shortcut` são somente leitura, definidos pelo seu construtor e por `UI.Shortcut`, que o
espelha, então um inicializador que os definia encontra CS0200: passe-os como argumentos. `LabelPart` recebe
`namesContainer` do mesmo jeito, falso por padrão, então uma chamada que não o nomeia compila sem mudança. (#2155)

### `Semantics` e `CustomScrollView` estão no escopo de todo arquivo

`UI.Semantics(child, label)` e `UI.CustomScrollView(slivers, …)` entram nas factories que todo arquivo tem no escopo,
então um app que declara o seu próprio componente `Semantics` ou `CustomScrollView` encontra uma ambiguidade (CS0121)
onde chama um deles depois de atualizar: renomeie o componente do app, ou chame-o como `MyApp.Semantics(...)`.
`IVisualNodeVisitor` ganha uma visita para `Semantics`; um app que implementa o visitor a adiciona. (#2162, #2154)

### O que responde diferente

- **`ListView` é um componente sem estado** que compõe um `CustomScrollView` de uma `SliverList`. Sua sobrescrita de
  `AdoptConfig` saiu, e uma árvore lida por tipo encontra o `CustomScrollView` entre o `ListView` e seu `ScrollView`.
  Sua janela é a da região de cache, como a do Flutter: a borda distante constrói uma linha a menos, uma linha que nunca
  estava à vista.
- **Um calendário num servidor que roda no Windows encabeça as colunas com os nomes curtos de dia**, a largura curta
  do CLDR, como no macOS e no Linux: "Su Mo Tu" em en-US e "dom. seg. ter." em pt-PT, onde lia letras simples, "S M T"
  e "D S T". O SDK carrega a tabela, então o host não decide mais, e `CalendarNames.DayNamesShortFor(culture)` a
  responde para qualquer cultura. Um teste que fixava as letras de um cabeçalho no Windows passa a fixar os nomes curtos.

## Para 0.2.0-preview.79

**O que ficou mais simples.**
- **Um bloco movido sobre uma grade:** `DropZone` e `DragItem` carregam um bloco sobre uma área com o ponteiro, o dedo e o teclado e o deixam onde é solto, encaixado nos passos da zona, então um evento da semana vai para outro horário e outro dia, na web e no Photon ([DropZone](ListsAndData-pt-BR#dropzone-um-bloco-cai-onde-é-solto)).
- **Um campo que aceita um valor negativo deixa digitá-lo:** um `NumberInput` ou um `MoneyInput` só mantém o teclado sem sinal quando o seu `min` é zero ou mais, então todo campo que repassa um valor negativo abre um teclado com o sinal de menos.
- **Uma linha de ponta a ponta de um stack no Photon:** uma caixa ancorada no início e no fim de um stack ocupa a largura entre eles, como no navegador ([Components](Components-pt-BR)).

### Um campo de número sem `min` abre o sinal de menos

```csharp
NumberInput(count, onChanged, title, min: 0)   // uma contagem ou um preço que nunca é negativo mantém o seu teclado
```

Um `NumberInput` ou um `MoneyInput` sem `min`, ou só com um `max` negativo, repassa um valor negativo, e agora abre um
teclado com o sinal de menos: `NumbersAndPunctuation` no iOS, um teclado com sinal no Android, o teclado de texto na
web. Um campo que nunca é negativo diz `min: 0` para manter o seu teclado de dígitos ou decimal. (#2115)

### `DropZone` e `DragItem` estão no escopo de todo arquivo

`UI.DropZone(child, id, onDropped, …)` e `UI.DragItem(child, id)` entram nas factories que todo arquivo tem no escopo,
então uma app que declara o seu próprio componente `DropZone` ou `DragItem` encontra uma ambiguidade (CS0121) onde
chama um deles depois de atualizar: renomeie o componente da app, ou chame-o como `MyApp.DropZone(...)`.
`IVisualNodeVisitor` ganha um membro para cada nó novo; uma app que implementa o visitor os acrescenta. (#2117)

### O que responde diferente

- **Um campo de valor nunca é autocorrigido na web:** toda entrada de uma linha de um tipo que não `Text` escreve
  `autocorrect="off"` ao lado de `spellcheck` e `autocapitalize`, então o Safari para de autocorrigir um valor e de
  oferecer palavras sobre o teclado, como o Photon já fazia. (#2115)
- **A carga pelo teclado de uma lista ordenável deixa o próximo Espaço para o seu botão:** depois de uma carga solta
  com Enter ou devolvida, o próximo Espaço em qualquer ponto da página não apertava nada uma vez; agora aperta o seu
  botão. Um item carregado, também o de uma lista ordenável, continua esmaecido enquanto a app reconstrói a cada lugar
  que lhe é informado. (#2117)
- **No Photon, uma caixa ancorada no início e no fim de um stack ocupa o espaço entre eles:** uma caixa sem largura
  própria ocupa a largura entre as suas âncoras, onde mantinha a do seu conteúdo, o que não desenhava nada para uma
  linha. Um botão ou um link dentro dela ainda mantém a própria largura, como na web. (#2125)

## Para 0.2.0-preview.78

**O que ficou mais simples.**
- **Uma página desenhada para um cookie é testada como é desenhada:** `HydrationOptions.Cookies` nomeia os cookies que o navegador guarda, e `HydrationAssert` mantém os que cada redirecionamento define, então a página e as suas server actions os veem ([Testing](Testing-pt-BR)).
- **Um valor abaixo de zero num celular:** um `NumberInput` ou um `MoneyInput` cujo `min` fica abaixo de zero abre um teclado com o sinal de menos em todo celular, e `TextEntryKind.SignedNumber` e `SignedDecimal` pedem esse teclado em qualquer entrada de texto.
- **A recusa de um upload no idioma da página:** a linha de um arquivo recusado e a resposta do servidor dizem o porquê na cultura da página, com os formatos e o tamanho nomeados como a dica da área os nomeia ([Uploads](Uploads-pt-BR)).

### `UploadPolicy.RefusalOf` responde a regra, não uma frase

```csharp
UploadRefusal? refusal = policy.RefusalOf(name, size);   // era um string?
string? words = refusal is { } rule ? SdkStrings.UploadRefused(policy, rule) : null;
```

`RefusalOf` responde a regra que o arquivo quebra, `UploadRefusal.Format` ou `UploadRefusal.Size`, e
`SdkStrings.UploadRefused(policy, refusal)` a diz na cultura atual. Um `Upload` que falhou nomeia a regra em
`Refusal`, e o seu `Error` é nulo quando a política recusou o arquivo, então uma linha que mostrava `Error` mostra as
palavras da recusa quando `Refusal` está definido ([Uploads](Uploads-pt-BR)). (#2026)

### O que responde diferente

- **Um upload recusado é lido na cultura da página,** na página e a partir do servidor: "Only STL, OBJ, 3MF files are
  accepted here." e "The file is larger than the 250 MB accepted here." numa página em inglês, onde nomeava as
  extensões com os seus pontos e o tamanho em bytes, em inglês em toda página. O protocolo não recusa mais um arquivo
  maior que o tamanho da maior política antes de a política ser consultada. (#2026)
- **Um campo de número ou de dinheiro cujo `min` fica abaixo de zero abre outro teclado:** `NumbersAndPunctuation`
  no iOS, um teclado numérico com sinal no Android, e `inputmode="text"` na web, onde era `numeric` ou `decimal`. Um
  que não aceita sinal mantém o seu teclado. (#2077)
- **`HydrationAssert` segue os redirecionamentos de uma página por conta própria,** e a página, a sua janela e as suas
  server actions levam os cookies que cada resposta definiu. (#2102)

## Para 0.2.0-preview.77

**O que ficou mais simples.**
- **Diálogos, menus e avisos:** um diálogo, um toast ou um menu recebe um estilo próprio, sobreposto ao do tema só para aquela instância, e um menu desenha os seus itens como o app quiser, enquanto um leitor continua ouvindo os seus rótulos.
- **Uma página que emoldura outra é testada:** `HydrationAssert` hidrata uma página que desenha um `WebFrame`, e o frame fica vazio: nada é buscado no seu endereço ([Testing](Testing-pt-BR)).

### Diálogos, menus e avisos recebem um estilo próprio

```csharp
ContextMenu(child, items, onSelect, enabled: false)   // era ContextMenu(child, items, onSelect, false)
```

Treze componentes recebem o registro do slot da sua família como `style:` ([O estilo próprio de um componente](DesignSystem-pt-BR#o-estilo-próprio-de-um-componente)):
`Avatar`, `Badge`, `EmptyState`, `Banner`, `Toast`, `CookieConsent`, `Dialog`, `BottomSheet`, `Drawer`, `Menu`,
`ContextMenu`, `Popover` e `Tooltip`. Cada construtor o ganha como um parâmetro final opcional, e cada factory o
recebe no lugar do construtor. `UI.ContextMenu` também recebe `itemBuilder`, os dois antes do seu `enabled`
final, então uma chamada que passa `enabled` por posição encontra um erro de tipo, e nomeá-lo é a correção.
`Menu` e `ContextMenu` recebem um `itemBuilder` ([os itens de um menu recebem um builder](Interaction-pt-BR#os-itens-de-um-menu-recebem-um-builder)),
e `UI.Menu`, `UI.Popover` e `UI.BottomSheet` são novos.

### O que responde diferente

- **Um `WebFrame` é servido no seu tamanho.** Um frame de largura ou altura fixa, ou tão alto ou tão largo quanto a
  janela menos uma margem (`SizeValue.WindowMinus`), é escrito pelo servidor com esse tamanho, e um fixo com
  `flex-shrink: 0`, como o navegador o escreve. Antes, o servidor os deixava de fora e o frame só tomava o seu
  tamanho quando a página hidratava, então um teste da página apontava a `class` do frame como desenhada de outro
  jeito. (#2097)

## Para 0.2.0-preview.76

**O que ficou mais simples.**
- **O título, a ajuda e o erro de um campo são conteúdo:** `TextInput`, `FormInput`, `NumberInput`, `MoneyInput` e `DatePicker` recebem um `title:` que é um nó, então um `Row` com um `Icon` e um `Text` é o título, e o campo é nomeado pelas palavras que desenha. `helper:` e `error:` também recebem um nó, e uma string continua valendo nos três ([Components](Interaction-pt-BR#o-título-a-ajuda-e-o-erro-de-um-campo-são-conteúdo)).
- **Um nome que não é desenhado:** `semanticLabel:` nomeia um campo com uma string que a tela nunca mostra, para um formulário que posiciona os rótulos em uma célula própria.
- **Um `Select` e um `FileUpload` recebem um nó** para o que o campo fechado e a área de soltar mostram: `hint:` e `title:`.
- **`NumberInput` e `MoneyInput` recebem `style:`,** um `InputTheme` entregue ao `TextInput` que desenham.
- **As edições de um campo podem passar por uma regra:** `TextInput` e `FormInput` recebem um `formatter:`, um `ITextInputFormatter`, e o `MaskFormatter` é o do SDK, uma máscara na própria linguagem do `MaskedTextProvider` do .NET que responde o que o .NET responde. A web e o Photon passam a consultá-lo nos próximos pull requests da #1966.
- **Um botão, um chip ou uma marcação:** o que mostra é um nó, uma linha com um ícone ou um componente do
  próprio app, desenhado no visual do controle e nomeando-o nos dois alvos ([Components](Components-pt-BR)).
- **Listas, cards e tabelas recebem um estilo próprio:** uma linha mais alta, um card com uma borda mais grossa,
  uma tabela com linhas mais folgadas, e o estilo de uma lista chega às linhas dentro dela. Uma tabela desenha os
  seus cabeçalhos e as suas células com builders seus
  ([Components](FieldsAndStyles-pt-BR#um-estilo-próprio-para-listas-cards-e-tabelas)).
- **Uma linha, uma seção ou uma ação:** o título e o subtítulo de uma linha, o cabeçalho de uma seção de accordion e a
  ação revelada de uma linha deslizável são nós, desenhados no visual do seu componente e nomeando-o nos dois alvos
  ([Components](Interaction-pt-BR#uma-linha-uma-seção-ou-uma-ação-mostra-o-conteúdo-do-próprio-app)).
- **Uma página emoldurada conversa com a página à sua volta:** `WebFrame` recebe `onMessage:` e `post:`, a página
  emoldurada recebe `IFrameHost`, e `AllowFrameHostOrigins` (ou `EQuantic:FrameHost:AllowedOrigins`) nomeia as páginas
  que podem emoldurar as do app e ser ouvidas
  ([Conversando com a página emoldurada](LayoutLinksAndOverlays-pt-BR#conversando-com-a-página-emoldurada)).

O `label:` de um campo agora é `title:` (um nó) para o que é desenhado, e `semanticLabel:` para um nome que não é desenhado.

### O `label:` de um campo é `title:`

```csharp
TextInput(email, SetEmail, title: "Email")                         // was label: "Email"
NumberInput(count, SetCount, title: "Seats", unit: "pcs")          // was label: "Seats"
MoneyInput(amount, SetAmount, title: "Price", currency: usd)       // was label: "Price"
DatePicker(day, ChooseDay, title: "Delivery day")                  // was label: "Delivery day"
TextInput(email, SetEmail, title: Row(children: [Icon(Icons.Mail), Text("Email")]))
```

`TextInput`, `FormInput`, `NumberInput`, `MoneyInput` e `DatePicker`. Uma chamada que nomeava `label:` encontra um erro
de compilação que aponta para `title:`, e a palavra saiu desses campos de propósito: `Label` é o nome acessível neste
vocabulário, e as palavras que o campo desenha são conteúdo. Uma chamada que passava o rótulo por posição compila sem
mudança. O título é desenhado acima do campo no papel Label e na cor secundária, a menos que o nó diga o próprio visual.

### `labelHidden:` é `titleHidden:`

```csharp
DatePicker(day, ChooseDay, semanticLabel: "Delivery day", titleHidden: true)   // was label: "Delivery day", labelHidden: true
```

No `TextInput`, no `DatePicker` e no `DateTimePicker`, e `LabelHidden` é `TitleHidden` no componente. Um título oculto
não desenha nada, então o campo precisa de um `semanticLabel`: um título oculto sem ele é recusado no build com uma
`InvalidOperationException` que cita `semanticLabel`. Um prefixo ou um sufixo segue o `semanticLabel` entre parênteses
(`Price (€)`), e ao lado de um título é lido onde está.

### O `label:` de um `TimePicker` é `semanticLabel:`

```csharp
TimePicker(at, ChooseTime, title: "Pickup time", semanticLabel: "Pickup time")   // was label: "Pickup time"
```

O `label:` de um `TimePicker` nunca foi desenhado, então agora é `semanticLabel:`, e o seletor ganha `title:`,
desenhado acima dele como o título de um campo. O título desenhado de um seletor o nomeia, um componente seu inclusive,
então o app não repete as palavras do título no `semanticLabel`. O `semanticLabel` nomeia o seletor no lugar do título,
e um seletor sem nenhum dos dois é nomeado pelo "Choose a time" do SDK.

### O `dateLabel:` de um `DateTimePicker` é `dateTitle:`, e o `timeLabel:` é `timeSemanticLabel:`

```csharp
DateTimePicker(when, ChooseMoment, dateTitle: "Day", timeTitle: "Time",
    dateSemanticLabel: "Pickup day", timeSemanticLabel: "Pickup time")
// was dateLabel: "Day", timeLabel: "Time"
```

O `dateLabel:` era desenhado e vira `dateTitle:`. O `timeLabel:` nunca foi desenhado e vira `timeSemanticLabel:`, e
`timeTitle:` é novo e desenhado acima da hora. Vale o mesmo que para o `TimePicker`: os títulos nomeiam os dois
seletores, e `dateSemanticLabel` e `timeSemanticLabel` os nomeiam no lugar dos títulos.

### O `placeholder:` de um `Select` é `hint:`

```csharp
Select(options: Names, selectedIndex: chosen, onChanged: Choose, hint: Text("Pick a plan"))   // was placeholder: "Pick a plan"
```

`hint:` é um nó, o que o campo fechado mostra antes de uma escolha. O padrão é a palavra localizada do SDK.

### O `label:` de um `Select` é `title:`, e `LabelHidden` é `TitleHidden`

```csharp
Select(options: Names, selectedIndex: chosen, onChanged: Choose, title: Row(children: [Icon(Icons.Map), "City"]))   // was label: "City"
Select(options: Names, selectedIndex: chosen, onChanged: Choose, semanticLabel: "City", titleHidden: true)   // was label: "City", LabelHidden = true
```

`title:` é um nó, desenhado acima do campo no papel Label e na cor secundária, e nomeia o combobox pelas palavras que
desenha. `semanticLabel:` é uma string que nunca é desenhada, e nomeia o combobox no lugar do título. Uma chamada que
nomeava `label:` encontra um erro de compilação que aponta para `title:`, e uma que passava o rótulo por posição
compila sem mudança. `LabelHidden` é `TitleHidden` (`titleHidden:` na factory), e um título oculto sem `semanticLabel`
é recusado no build. Um título ou um `semanticLabel` só de espaços é nenhum.

### O `label:` de um `FileUpload` é `title:`

```csharp
FileUpload(policy, Save, title: "Drop the model here", hint: Text("STEP or STL, up to 50 MB"))   // was label: "Drop the model here"
```

`title:` e `hint:` são nós, e uma string continua valendo.

### `TextEditingValue` está em `eQuantic.UI.Primitives`

```csharp
using eQuantic.UI.Primitives;                     // was using eQuantic.UI.Native.Components;
host.UpdateEditingValue(TextEditingValue.Collapsed("hello", 5));
```

`eQuantic.UI.Native.Components.TextEditingValue` foi para `eQuantic.UI.Primitives` com os mesmos membros, já que o
formatter de uma entrada de texto responde um em todos os alvos agora. Só um shell ou um teste o nomeia: nomeie-o a
partir de `eQuantic.UI.Primitives`.

### Botões, chips, caixas de seleção e grupos de rádio recebem o conteúdo do desenvolvedor

```csharp
Button(child: "Pay")                                  // era Button(label: "Pay")
Chip(child: "Income")                                 // era Chip(label: "Income")
Checkbox(on, onChanged, title: "Remember me")         // era Checkbox(on, onChanged, label: "Remember me")
RadioGroup(plans, selected, onPicked, title: "Plan")  // era RadioGroup(plans, selected, onPicked, label: "Plan")
```

`Button`, `FormSubmit` e `Chip` recebem `child:` e `Checkbox` e `RadioGroup` recebem `title:`, cada um um nó, onde
recebiam `label:`, e os membros são `Child` e `Title`. Uma chamada que passa as palavras por posição compila sem
mudança, pois uma string se converte em nó. Uma que nomeia `label:` encontra o CS1739 e passa a nomear `child:` ou
`title:`, e o código que lia `.Label` de um deles lê `.Child` ou `.Title`. Um grupo de rádio é nomeado pelo seu título
através da parte ao seu lado, então o seu elemento traz `aria-labelledby` onde trazia `aria-label`, e assim também
uma caixa de seleção com título, nomeada pelo seu título, que é a parte dentro dela.

### Listas e tabelas recebem um estilo próprio

```csharp
ListItem("Inbox", "3 new", style: new ListTheme { ItemHeight = 60 })
new DataTable(columns, rows, headerBuilder: i => Text(columns[i].Header))
```

`Accordion`, `Divider`, `List`, `ListDetail`, `ListItem`, `SwipeableRow`, `Card`, `Table` e `DataTable` ganham
`style:`, e as tabelas os seus builders, cada um um parâmetro opcional depois dos que já tinham, assim como as
factories de `Card`, `Divider`, `ListItem` e `ListDetail`. Uma chamada compila sem mudança.

### Uma linha, uma seção e uma ação recebem o conteúdo do desenvolvedor

```csharp
new SwipeableRow(row, actionTitle: "Archive", Icons.Check, onAction: Archive)   // era actionLabel: "Archive"
```

O `title` e o `subtitle` de `ListItem`, o `Title` de `AccordionItem` e o `actionTitle` de `SwipeableRow` são nós. Uma
chamada que passa as palavras por posição compila sem mudança, pois uma string se converte em nó. Uma que nomeia
`actionLabel:` passa a nomear `actionTitle:`, e o código que lia `ListItem.Title`, `ListItem.Subtitle` ou
`AccordionItem.Title` como string, ou `SwipeableRow.ActionLabel`, lê um nó (`ActionTitle`). Uma linha que se toca é
nomeada pelo seu título e pelo seu subtítulo juntos, então o seu nome acessível ganha as palavras do subtítulo.

### A fábrica `WebFrame` recebe `onMessage:` e `post:`

`UI.WebFrame` ganha `onMessage:` e `post:` depois de `cornerRadius:`, os dois opcionais. Uma chamada compila sem
mudança, e só um assembly compilado contra a 0.2.0-preview.75 que chama a fábrica encontra a assinatura nova, o que
uma recompilação resolve.

### O que responde diferente

- **Um controle com rótulo próprio é reivindicado só contra as partes de rótulo.** Uma `DescriptionPart` ainda o
  descreve quando ele é o único controle do seu nó e nenhuma parte mais próxima o alcançou. Então a `DescriptionPart`
  de um diálogo que está no mesmo nó de um `TextEntry` que se nomeia agora descreve o campo, e não mais o diálogo. Uma
  descrição ao lado do nó do próprio campo continua sendo a do diálogo, e também a ao lado de dois campos que se nomeiam.
- **O nome de um campo vem do `semanticLabel` quando ele tem um,** e senão das palavras que o título desenha.
- **O título de um `Select` é lido onde está,** como o título de um campo. Antes, o rótulo desenhado ficava fora da
  leitura e o combobox carregava as palavras sozinho. Agora um leitor de tela encontra as palavras do título, e depois o
  combobox nomeado por elas.
- **Um `WebFrame` é pressionado.** Um frame numa linha ou numa coluna que não pinta nada herdava o
  `pointer-events: none` dela, e um toque dentro da página emoldurada ia para a página por trás. Agora ele recebe o
  ponteiro, como uma scroll view, na marcação do servidor e no navegador.

## Para 0.2.0-preview.75

**O que ficou mais simples.**
- **Botões, controles de seleção e progresso:** um botão, uma caixa de seleção ou uma barra recebe um estilo próprio, sobreposto ao do tema só para aquela instância, e um grupo de rádio desenha as suas opções como o app quiser, enquanto um leitor continua ouvindo os seus nomes.
- **Esmaecer:** qualquer subárvore esmaece ao longo de um gradiente de opacidades, linear ou radial, com qualquer número de paradas resolvidas como o CSS as resolve, na web e no Photon igualmente: `OpacityMask(new RadialOpacityGradient(new(0.7f, 0.35f), RadialExtent.Fraction(0.7f, 0.7f), [new(0.35f, 1), new(0.76f, 0)]), child)`, sem CSS ([Esmaecendo uma subárvore](Styling-pt-BR#esmaecendo-uma-subárvore)).
- **Uma decoração além da sua superfície:** um `Positioned` com deslocamentos negativos, como primeiro filho de um `Stack`, pinta atrás do conteúdo e além das bordas da pilha, e `Clip` na superfície o corta nos cantos arredondados ([Uma decoração além da sua superfície](Styling-pt-BR#uma-decoração-além-da-sua-superfície)).

- **Seletores num telefone:** um `DatePicker` abre o calendário numa sheet a partir da borda inferior numa janela compacta, e no painel ancorado de uma janela média para cima, sem nada a escrever ([Components](Components-pt-BR)).
- **O primeiro dia da semana:** `Calendar`, `DatePicker` e `DateTimePicker` recebem `firstDayOfWeek:`, então um app pt-PT pode começar as semanas na segunda-feira sem mudar a cultura.
- **Validação de Server Action:** um Server Action confere as DataAnnotations dos seus argumentos antes de rodar e recusa uma chamada inválida com `400`, e um formulário mostra a recusa nos seus campos sem uma linha da página ([Validação antes de a action rodar](ServerIntegration-pt-BR)).

### Botões, controles de seleção e progresso recebem um estilo próprio

```csharp
Switch(on, onChanged, label: "Dark mode")               // was Switch(on, onChanged, "Dark mode")
Slider(value, onChanged, min: 0, max: 10)                // was Slider(value, onChanged, 0, 10)
ProgressBar(value, Variant.Primary, label: "Uploading")  // was ProgressBar(value, Variant.Primary, "Uploading")
Checkbox(on, onChanged, "Remember me", disabled: true)   // was Checkbox(on, onChanged, "Remember me", true)
```

Onze componentes recebem o registro do slot da sua família como `style:` ([O estilo próprio de um componente](DesignSystem-pt-BR#o-estilo-próprio-de-um-componente)):
`Button`, `FormSubmit`, `IconButton`, `Chip`, `Checkbox`, `RadioGroup`, `Switch`, `Slider`, `ProgressBar`,
`PullToRefresh` e `Skeleton`. Cada construtor o ganha como parâmetro opcional no fim, e cada factory o recebe
no lugar do construtor, que fica antes da cauda que quatro factories tinham para o inicializador (o `label` do
`Switch`, o `min` do `Slider`, o `label` do `ProgressBar`, o `disabled` do `Checkbox`). Uma chamada que nomeia
esses argumentos, como a maioria, compila sem mudança. Uma que os passa por posição encontra um erro de tipo
no primeiro, e nomeá-lo é a correção. O `RadioGroup` também recebe um `optionBuilder`
([as suas opções recebem um builder](Interaction-pt-BR#as-opções-de-um-grupo-de-rádio-recebem-um-builder)).

### `SemanticNode` carrega `Description`

`SemanticNode` ganha um `Description` no fim, as palavras da parte que descreve um diálogo, um grupo ou um campo, que também carrega a descrição própria de uma entrada de texto (#1916). Uma chamada que passa os argumentos por posição não se move. Uma desconstrução de um `SemanticNode` em variáveis recebe mais uma, `description`, depois de `invalid`.

### Na trilha nativa, experimental: `PhotonRealizer.Realize` recebe um cache de paradas e o quadro a reciclar

`Realize` ganha um parâmetro `opacityStopCache`, depois de `patternCache`: o cache que um host mantém entre quadros para que as paradas de cada máscara sejam enviadas uma vez. Um host que o chama diretamente passa um `OpacityStopCache` pela vida da sua janela. Uma chamada que passava por posição os argumentos depois de `patternCache` passa a nomeá-los.

Ele também ganha `discarded`, depois de `sizedLike`: o penúltimo quadro, que um host que recicla os seus quadros devolve para que o quadro seguinte preencha as listas de regiões daquele quadro em vez de alocar novas (#2008). Um host que guarda os seus quadros não passa nada. Uma chamada que passava por posição os argumentos depois de `sizedLike` passa a nomeá-los.

Todo o resto que o esmaecer trouxe (#1938) só acrescenta: `OpacityMask`, os dois gradientes, `OpacityStop`, `RadialExtent`, e o tipo que cada máscara e cada padrão nomeia (`GradientKind`, `PatternKind`), que é como um deles guardado no estado de uma página volta como o tipo que era.

### Para quem hospeda o compilador

`HydrationSpec.Of` e `HydrationSpec.Members` recebem um callback `wrote` opcional no fim, avisado de cada tipo cujo gêmeo a spec nomeia (#830). O compilador é uma ferramenta, e a sua superfície nunca é prometida.

### `Calendar`, `DatePicker`, `DateTimePicker` e `BottomSheet` recebem mais um parâmetro

```csharp
DatePicker(day, ChooseDay, calendarStyle: style, firstDayOfWeek: DayOfWeek.Monday, semanticLabel: "Day", titleHidden: true)
```

Cada construtor ganha o seu parâmetro no fim, `firstDayOfWeek` (`DayOfWeek?`) e, no `BottomSheet`, `label` (`string?`), então nenhuma chamada que passava argumentos por posição se move. As factories de `DatePicker` e `DateTimePicker` recebem `firstDayOfWeek` antes de `titleHidden`: uma chamada que passava `titleHidden` por posição passa a nomeá-lo.

### Um Server Action recusa um argumento inválido antes de rodar

Uma action cujos argumentos carregam DataAnnotations agora recusa uma chamada inválida com `400` antes de rodar, e o corpo dela nunca vê o valor. Apague a validação escrita à mão das mesmas regras. Onde uma action precisa aceitar um modelo inválido, um rascunho salvo pela metade, receba um tipo sem os atributos.

### Uma validação que falha lança `ServerValidationException`

Uma página que capturava o erro simples de uma chamada de action que falhou agora encontra `ServerValidationException` (`eQuantic.UI.Primitives`) quando é uma recusa de validação: `Message` é o título do problema e `Errors` as mensagens, cada uma com o caminho do seu campo. Qualquer outra falha lança como antes.

```csharp
try { await Save(patient); }
catch (ServerValidationException refusal) { /* refusal.Errors */ }
```

### `ApplyServerErrors` guarda um erro que não nomeia campo

Um erro do servidor cujo caminho não nomeia nenhum campo agora chega ao `SubmitError`; ele era descartado, e o formulário recusava o envio sem dizer por quê. O `FormController.ApplyServerErrors` o põe ali, depois do `formError` quando um é passado, unidos por um espaço, e o `SubmitAsync` faz o mesmo com a recusa de uma Server Action. Uma página que chamava `ApplyServerErrors` com erros de campos que ela não desenha agora os mostra como o erro do formulário: tire esses erros, ou desenhe os campos.

### O que responde diferente

- **O cabeçalho de um calendário lê os nomes curtos de dia da cultura**, os `ShortestDayNames` do .NET, onde lia os abreviados: "Su Mo Tu" em en-US, "di lu ma" em fr-FR, "So. Mo. Di." em de-DE e "dom. seg. ter." em pt-PT, cujos nomes abreviados eram palavras inteiras cortadas em "domi…". Um teste que fixava os nomes de um cabeçalho passa a fixar os curtos.
- **Uma cultura trocada no navegador enquanto os seus dados não puderam ser buscados** encabeça um calendário com os nomes abreviados do `Intl` até a próxima requisição trazer os dados, já que o `Intl` não tem largura curta ([Localization](Localization-pt-BR)).
- **Um `ColorToken` próprio do app com um par More sobe de nível na web** sob o contraste alto do sistema, como já subia no Photon, declare o tema uma paleta More própria ou não (#1951).
- **Uma imagem numa janela escura do Photon desenha o seu `DarkSource`**, como a web a mostra, onde desenhava `Source` (#1945).

## Para 0.2.0-preview.74

**O que ficou mais simples.**
- **Textura:** uma caixa pinta uma lista de padrões atrás do conteúdo, uma grade, um ladrilho vetorial ou um ladrilho raster, cada um repetido por eixo, posicionado e recortado como o design pede, e preso à caixa ou à janela. A mesa da marca é `Patterns = [new DrawingPattern(Vectors.PatternTile, 330) { Opacity = 0.09f }]`, sem CSS ([Arte em ladrilhos atrás de uma superfície](Styling-pt-BR#arte-em-ladrilhos-atrás-de-uma-superfície)).
- **Navegação:** `Tabs`, `AppBar`, `BottomNavigation`, `NavigationRail`, `Breadcrumb`, `Pagination` e `PageIndicator` recebem um `style:` próprio, e a barra de abas, a barra inferior, o trilho e o breadcrumb recebem um builder para o que repetem ([Components](Components-pt-BR)).
- **Direção do texto:** na web, um ícone, um arrasto e uma tecla seguem a direção em que a página lê, sem nada a escrever:
  - `Icons.ChevronLeft` e `Icons.ChevronRight` se viram onde a página lê da direita para a esquerda;
  - um arrasto horizontal (um `Switch`, um `SwipeableRow`, um `Slider`, a borda de redimensionar de uma coluna) e uma lista ordenável horizontal contam em direção ao fim;
  - as setas Esquerda e Direita de `Tabs`, `RadioGroup`, `SegmentedControl`, `Slider`, `Calendar` e `TreeView` significam anterior e próximo na ordem de leitura.

### `BoxStyle.Pattern` é `BoxStyle.Patterns`, uma lista

```csharp
new BoxStyle { Patterns = [new GridPattern(24, theme.Border)] }   // era Pattern = new GridPattern(24, theme.Border)
```

`BoxStyle.Pattern`, um único `GridPattern?`, saiu. `Patterns` é um `IReadOnlyList<Pattern>?` pintado em ordem, o
último por cima, acima da cor de fundo e abaixo do brilho e do gradiente. Um `GridPattern` agora é um tipo de
`Pattern` ao lado de `DrawingPattern` e `ImagePattern`, e carrega os membros que eles partilham (`Area`, `ClipTo`,
`Attachment`). Quem lia `style.Pattern` passa a testar os itens da lista:

```csharp
if (style.Patterns?.OfType<GridPattern>().FirstOrDefault() is { } grid) { /* grid.Cell, grid.Color */ }
// ou, para um item:  pattern is GridPattern grid
```

### `TokenCss.GridPattern` e `GridPatternSize` saíram

A web escrevia uma grade por esses dois auxiliares. Agora todo tipo de padrão é escrito pela lista de camadas do próprio realizador, e nenhum dos dois tem mais quem o chame. Quem montava o CSS de uma grade com eles passa a usar `BoxStyle.Patterns`.

### Na trilha nativa, experimental: `PhotonRealizer.Realize` recebe um cache de ladrilhos

`Realize` ganha o parâmetro `patternCache`, o cache que um host mantém entre quadros para que cada ladrilho seja composto uma vez só. Um host que o chama diretamente passa um `PatternTileCache` por toda a vida da janela.

### `IconGlyph` ganha `MatchTextDirection`

O construtor posicional de `IconGlyph` e o seu `Deconstruct` ganham um `MatchTextDirection` no fim. Ele vem depois de `EvenOdd`, que a 0.2.0-preview.73 trouxe. Uma chamada com seis argumentos ainda compila. Uma desconstrução em seis variáveis não compila, e pede uma sétima:

```csharp
var (name, path, style, box, width, evenOdd, _) = glyph;
```

### `NavigableKeys.Move` recebe a direção

`NavigableKeys.Move(key, shift)` saiu. Só um app que mapeia teclas por conta própria o chama. Passe a direção em que o elemento lê:

```csharp
var move = NavigableKeys.Move(key, shift, TextDirection.LeftToRight);
```

### `AdjustableKeys.Step` recebe a direção

`AdjustableKeys.Step(key, role)`, que a 0.2.0-preview.73 trouxe, saiu. Só um app que mapeia teclas por conta própria o chama. Passe a direção em que o elemento lê:

```csharp
var step = AdjustableKeys.Step(key, role, TextDirection.LeftToRight);
```

### `Breadcrumb`, `Pagination` e `PageIndicator` têm factories

```csharp
var pages = eQuantic.UI.Components.Pagination.Pages(pageCount, current);   // era Pagination.Pages(pageCount, current)
```

Os três agora têm uma factory em `UI`, como todo outro componente, então onde a superfície declarativa é importada o nome da factory responde pelo do tipo. Um estático do tipo passa a ser alcançado pelo namespace: `Pagination.Pages`, `Pagination.Window`, `Pagination.AlwaysShow` e `PageIndicator.MaxDots`. O compilador avisa (CS0119) onde um deles é lido pelo nome simples. `new Pagination(…)` e a factory continuam compilando, e os construtores alargados só acrescentam os parâmetros novos no fim, então nenhuma chamada que passava argumentos por posição muda.

### `Select` recebe seu `label`, e `SemanticNode` carrega `Invalid`

O construtor do `Select` e a sua factory ganham um `label` no fim, o nome que o leitor de tela dá ao campo (#1936). O `SemanticNode` ganha um `Invalid` no fim, que um campo cujo valor falha a validação liga (#2004). Uma chamada que passa os argumentos por posição não muda. Uma desconstrução de um `SemanticNode` em variáveis recebe mais uma, `invalid`, depois de `treePlace`.

### Na trilha nativa, experimental: uma entrada única da janela, e um gradiente diz como mistura

- `RhiRenderer.Encode(displayList, commands)` saiu. Um backend próprio chama `RhiRenderer.Render(displayList, frame)` com um `IRhiFrameTarget`, pelo qual passam agora as duas janelas e o caminho offscreen, camadas incluídas (#1965). `RhiRenderer.Blur` deixou de ser público.
- `Paint.Linear` e `Paint.Radial` recebem um `GradientInterpolation`: `Premultiplied`, como o navegador mistura as paradas de um gradiente, ou `Straight` (#1996).

### O que responde diferente

- **Uma grade no Photon é posicionada na área de padding e recortada nos cantos arredondados da caixa**, como a web
  já fazia. Ela ignorava a borda e os cantos.
- **Um link de voltar que escolhia `Icons.ChevronRight` a partir de `context.TextDirection` vira duas vezes.** A página Localization ensinava essa escolha. Desenhe `Icons.ChevronLeft` e deixe que ele se vire.
- **`Offset`, `ScrollRequest` e `OnScrolled` de um `ScrollView` horizontal contam a partir do início** da direita para a esquerda na web, onde contavam a partir da esquerda. Nada muda da esquerda para a direita.

## Para 0.2.0-preview.73

**O que ficou mais simples.**
- **Conteúdo e layout:** um texto e um ícone dentro de uma caixa tomam o visual que a caixa declara, então um componente pode receber o conteúdo como nó e uma `string` passada ainda se desenha como o texto dele se desenhava. Um `LayoutBuilder` monta o filho conforme o espaço que o pai lhe dá, e `ConstrainedBox` aplica restrições suas.
- **Direção do texto:** uma app numa cultura da direita para a esquerda lê da direita para a esquerda na web, e a página escreve o seu `dir` ao lado do `lang`.
- **Gestos:** um gesto seu é um `GestureRecognizer` hospedado por um `RawGestureDetector`, e disputa o ponteiro com os do SDK numa só arena.
- **Inputs e pickers:** doze deles recebem um `style:` próprio, e `Select` e `SegmentedControl` recebem um builder para o que repetem.
- **Uploads e Server Actions:** um `FileUpload` envia muitos arquivos de uma vez, e uma app em várias instâncias guarda os uploads onde `UseStorage<T>()` disser. Uma Server Action declara quanto tempo o navegador espera por ela (`[ServerAction(TimeoutSeconds = 120)]`).

### `Text` e `Icon` nomeiam o visual de forma opcional, e uma `string` é um nó

```csharp
text.Under(content)        // o visual em vigor, um membro só do servidor; era text.Role / text.MaxLines / text.Align
icon.SizeUnder(content)    // era icon.Size
EffectiveTypeStyle.Resolve(...)   // recebe o visual em vigor
```

`Text.Role` agora é `TypeRole?`, `Text.MaxLines` é `int?`, `Text.Align` é `TextAlignment?` e `Icon.Size` é `float?`:
nulo significa que o nó não nomeia nada e toma o `BoxStyle.Content` da caixa mais próxima, senão `BodyL`, sem
limite, início e 24. A assinatura antiga do construtor de `Text` foi substituída. Quem lê a árvore (um realizer, um
teste) e lia a propriedade agora lê `text.Under(content)` ou `icon.SizeUnder(content)`, e `EffectiveTypeStyle.Resolve`
recebe o visual em vigor. O alvo Email recusa um limite de linhas que uma caixa declara, como recusa o que um texto
declara. Nada a mudar no código-fonte de uma árvore que só monta nós: ela se desenha como antes
([O visual que o conteúdo herda](Styling-pt-BR#o-visual-que-o-conteúdo-herda)).

### As factories dos inputs e pickers recebem `style` antes de `labelHidden`

```csharp
UI.TextInput(value, onChanged, "Nome", labelHidden: true)   // um labelHidden posicional agora é nomeado
UI.SegmentedControl(segments, index, onChanged, stretch: false)
```

Todo input e picker ganhou `style:` (um `InputTheme`, um `SegmentedTheme` ou um `CalendarTheme`), e `DatePicker` e
`DateTimePicker` ganharam `calendarStyle:`. Nas factories de `TextInput`, `DatePicker` e `DateTimePicker` os
parâmetros novos ficam antes de `labelHidden`, e na de `SegmentedControl` `style` e `segmentBuilder` ficam antes de
`stretch`, então uma chamada que passava um desses por posição não compila mais (CS1503): nomeie-o. Uma chamada que
nomeia os argumentos, ou para antes deles, não muda nada.

### `IconGlyph` carrega a regra de preenchimento

```csharp
var (name, path, style, viewBox, strokeWidth, _) = glyph;   // eram cinco saídas
```

`IconGlyph` ganha um sexto membro, `EvenOdd`, pelo qual o Photon agora preenche como a web. O construtor o recebe
como último argumento opcional, então um glifo que você monta não muda nada. Uma desconstrução em cinco variáveis
ganha uma sexta.

### `PointerEvent` carrega o seu tempo

```csharp
new PointerEvent(phase, position, kind, buttons, modifiers, pointer, scrollDelta, timeMs)
```

Cada evento de ponteiro agora diz quando aconteceu, `TimeMs`, de onde um reconhecedor de gestos conta os seus
prazos. Só o código que monta um `PointerEvent` ele mesmo, em geral um teste, passa o tempo.

### Um teste de tipo contra um parâmetro de tipo é um erro de build (EQ2016)

`x is T`, `x as T`, um padrão de tipo `T t` e um `catch (T e)` eram respondidos como `x != null` no navegador,
verdadeiro para qualquer valor. O build agora os recusa, como recusa uma classe genérica estática alcançada por um
argumento de tipo conhecido só em tempo de execução (EQ2018). Passe o teste para dentro (um `Func<object, bool>`, ou
o `Type` a comparar), ou teste uma classe que o valor é ([Diagnósticos](Diagnostics-pt-BR)).

### O que responde diferente

- **Uma cultura da direita para a esquerda espelha na web.** Em árabe, hebraico ou persa a página é `dir="rtl"`, e
  padding, posições, alinhamento e um deslocamento para o fim espelham. Uma tela que definia uma cultura dessas e era
  disposta da esquerda para a direita agora lê da direita para a esquerda. O Photon lê a direção e ainda dispõe da
  esquerda para a direita.
- **`Math.Clamp` recusa um mínimo acima do máximo** para todo número, com a `ArgumentException` do .NET, onde o
  navegador respondia o máximo.
- **Um decimal convertido para inteiro mantém os seus dígitos**, e é conferido contra o intervalo do tipo nas
  palavras do .NET. `Math.Abs`, `Max`, `Min`, `Sign` e `Clamp` sobre um decimal respondem, onde davam NaN.
- **Uma data é lida como o .NET a lê.** Uma data ISO que não existe, como `2024-02-30T10:00`, é recusada com uma
  `FormatException`, e uma forma ISO depois de um designador, de um relógio ou de um fuso é lida.
- **Uma classe genérica estática mantém os seus estáticos por tipo fechado**, como no C#, onde todos os tipos
  fechados partilhavam um só conjunto.
- **Um `FileUpload` envia três arquivos de cada vez** e espera o `429` do servidor com `Retry-After`, onde começava
  todos os arquivos de uma vez e perdia os que passavam do limite do servidor.
- **`TokenCss.Padding` responde `string?`.** É nulo sem padding, e para um padding cujo início e fim diferem, que
  `PaddingInline` e `PaddingBlock` escrevem no lugar, para que espelhe sob `rtl`.

## Para 0.2.0-preview.72

**O que ficou mais simples.** A aritmética no navegador responde o que responde no servidor:
- um `int` e um `long` dão a volta onde o .NET dá, sem `unchecked` escrito;
- `Enumerable.Sum`, `Abs` e `CopySign` lançam exceção onde o .NET lança.

Assim, uma regra trazida do servidor, como um hash, um total ou um checksum, dá o mesmo número dos dois lados.

Um diálogo devolve o foco ao controle que o abriu, na web e no Photon. Quando esse controle já não existe, o foco vai para o controle no lugar dele, e quem apagou uma linha pelo teclado cai na seguinte. Os diálogos do Photon tomam o foco ao abrir e mantêm o Tab dentro deles.

Todo projeto que um app referencia agora recebe as factories dos seus componentes, e o escape de `Uri` é o do .NET.

### `ICodeSurfaceModel` e `ISheetSurfaceModel` ganham `ClaimsEscape`

Só um app que escreve um motor de código ou de planilha próprio implementa essas interfaces. Ele ganha um membro, que responde se o Escape é da superfície neste momento: alguma coisa dela está aberta, como uma lista de completação ou uma célula em edição. Um diálogo em volta da superfície então deixa o Escape para ela.

```csharp
public bool ClaimsEscape(KeyboardConvention convention) => _completionOpen;
```

Ele responde sem fazer nada. O próprio mapa de teclas da superfície trata o Escape.

### O que responde diferente

- **Um `int` ou um `long` que estoura dá a volta** no navegador como no .NET, com `unchecked` escrito ou não. Um código que contava com o comportamento antigo, que só existia no navegador, em que `int.MaxValue + 1` continuava contando até 2147483648, agora encontra o `int.MinValue` do .NET. Use `long`, ou `checked` para o estouro lançar exceção.
- **`Enumerable.Sum` sobre `int` ou `long` lança `OverflowException`** além do limite do tipo, como no .NET, mesmo dentro de `unchecked`. Some como `long` (`xs.Sum(x => (long)x)`) onde os totais podem ser grandes.
- **`Math.Abs` e `CopySign` do `MinValue` de um inteiro com sinal lançam exceção**, como no .NET.
- **`Uri.EscapeDataString`, `EscapeUriString` e `UnescapeDataString` são os do .NET.** Um link montado com eles fica igual depois que a página hidrata, e um escape malformado não lança mais exceção no navegador.

## Para 0.2.0-preview.71

**O que ficou mais simples.** O SDK escreve o que uma app mantinha à mão. Um `.resx` neutro sem `Designer.cs` ao
lado recebe a sua classe de acesso do build, então um catálogo é só o `.resx`; a versão do SDK é escrita uma vez,
no `global.json`; e os componentes de um projeto que a app referencia ganham factories como os da própria app,
então `Wordmark()` compõe o componente de uma biblioteca como compõe o de uma página. Uma página carrega só as
strings que lê e, depois de hidratada, só o braço de um nó adaptativo que a janela resolve, e uma `GlobalKey`
guarda o estado de um componente com estado quando um redimensionamento o move para outro pai.
`HydrationAssert.PageAsync(factory, "/catalogo")` reprova um teste onde uma página só quebraria ao hidratar. Um
middleware ou um leitor de configuração que nenhum componente nomeia não precisa mais de `[ServerOnly]`. Um campo
pode deixar o rótulo fora do desenho (`labelHidden`), uma `Image` enquadra uma fotografia (`FocalPoint`, `Zoom`),
um `Link` abre ao lado da página (`opensBeside`), `Navigator.OpenAsync` e `DownloadAsync` abrem o que uma ação
respondeu, e uma data é escrita e lida no calendário da sua cultura.

### `EQuanticUIVersion` é do próprio SDK (EQ4010)

```xml
<!-- Directory.Build.props: apague a linha -->
<EQuanticUIVersion>0.2.0-preview.70</EQuanticUIVersion>
```

```json
// global.json: o único lugar onde a versão é escrita
{ "msbuild-sdks": { "eQuantic.UI.Sdk": "0.2.0-preview.71" } }
```

O SDK fixa os seus pacotes na própria versão, a que o `global.json` nomeia. Um projeto que define
`EQuanticUIVersion` com outra versão agora falha com EQ4010 antes do restore, nomeando as duas, onde antes
restaurava pacotes de uma versão sob um SDK da outra e falhava depois de formas que não nomeavam nenhuma. Remova a
propriedade e mude a versão só no `global.json`. Um projeto que a define com a versão do próprio SDK continua a
compilar.

### O build recusa três coisas que só quebravam no navegador

- **EQ3106**, um erro: uma constante fora dos valores que o seu parâmetro aceita. `Icon(Icons.Star, 22)` é uma:
  um ícone aceita `IconSize.Sm` (16), `Dense` (20), `Md` (24) ou `Lg` (32), e lançava uma exceção ao rodar com
  qualquer outro.
- **EQ1005**, um erro: um tipo da app com o nome de um do SDK, num módulo que usa os dois. Um módulo importa um
  nome uma vez, então o código que usava um deles recebia o outro no navegador. Renomeie o tipo da app.
- **EQ2011**, um erro: um membro de componente chamado `GlobalKey`, recusado como `Key` já era, porque esconderia
  o campo do runtime. Renomeie o membro.

E um aviso, **EQ3107**: uma string localizada lida uma vez para um `static`, que guarda a cultura da primeira
leitura. Leia-a onde o componente a desenha.

### Um componente de projeto referenciado com o nome de um da app (EQ3102)

Os componentes de um projeto referenciado agora ganham factories. Quando um deles tem o nome de um componente da
própria app, o da app fica com o nome e a factory, e o referenciado é reportado com um aviso (EQ3102) e não ganha
nenhuma: componha-o com `new`, ou renomeie um dos dois.

### Quatro factories se alargam

`UI.TextInput`, `UI.DatePicker` e `UI.DateTimePicker` ganham `labelHidden`, e `UI.Link` ganha `opensBeside`,
cada um no fim e opcional. Nada a mudar no código: uma chamada compila como antes, e uma app recompila contra os
pacotes novos.

### O `LinkRegion` do Photon carrega `OpensBeside`

O record `LinkRegion` da trilha nativa ganha um quarto membro, então uma desconstrução posicional de três nomes
passa a levar um quarto: `var (bounds, destination, id, opensBeside) = region;`. Só o código que lê as regiões de
link por conta própria o encontra, e a trilha nativa é experimental (EQX0001).

---

## Para 0.2.0-preview.70

**O que ficou mais simples.** Um campo diz o que recebe, e todo alvo abre o teclado e o preenchimento
automático feitos para isso: `TextInput(email, setEmail, "E-mail", kind: TextEntryKind.Email)` é tudo, na
web, no iOS e no Android. `MoneyInput(centavos, setCentavos, "Preço", Currency.BrazilianReal)` recebe um
valor nas unidades menores da moeda e o escreve e lê na cultura, e `NumberInput(quantos, setQuantos,
"Convidados", unit: "pessoas")` recebe um número inteiro com a sua unidade. Um item carregado tem a aparência
que o tema diz (`SortableTheme`, ou o `style` da própria lista), um `TreeView` solta um nó na profundidade
que o ponteiro escolhe, e uma caixa dentro de um cabeçalho `Pinned` diz como fica enquanto o cabeçalho está
rolado (`BoxStyle.Scrolled`).

### `UI.Sortable` recebe `style` antes de `group`

```csharp
Sortable(child, "todo", onDropped, announcements, group: "board")   // por nome: compila como antes
Sortable(child, "todo", onDropped, announcements, "board")           // por posição: "board" agora é o style
```

A factory ganha `style`, a aparência da própria lista posta sobre o `SortableTheme` do tema, logo depois de
`announcements`, e `indent` no fim. Uma chamada que nomeia `group` e o que vem depois compila como antes.
Uma que passa `group` por posição encontra um erro de conversão (CS1503) na string: nomeie-o.

### A sombra da cópia é a do tema

`SortPlacement.CopyShadowAlpha`, `CopyShadowBlur` e `CopyShadowOffsetY` saíram, e
`SortPlacement.Tilt(across, milliseconds)` recebe como terceiro argumento o máximo que a cópia inclina. A
cópia que uma lista ordenável levanta projeta o nível de elevação do tema `SortPlacement.CopyElevation` (4),
na cor do próprio tema, onde projetava uma sombra fixa, e inclina no máximo `SortableTheme.MaxLean`. Só o
código que desenhava a sua própria cópia lia esses valores: leia a aparência com
`SortPlacement.Look(theme.Sortable, own)`.

### `MoneyInput` e `NumberInput` estão no escopo de todo arquivo

`UI.MoneyInput(amount, onChanged, label, currency)` e `UI.NumberInput(value, onChanged, label)` entram nas
factories que todo arquivo tem no escopo, então um app que declara o seu próprio componente `MoneyInput` ou
`NumberInput` encontra uma ambiguidade (CS0121) onde o chama depois de atualizar: renomeie o componente do
app, ou chame-o como `MyApp.MoneyInput(...)`.

### Seis assinaturas se alargam

`TextInput`, `FormInput` e `UI.TextInput` ganham `kind`, `prefix` e `suffix`, o construtor de `Sortable`
ganha `style`, `UI.SortableItem` ganha `depth`, e o `With` de um tema ganha `sortable`, cada um no fim e
opcional. Nada a mudar no código: uma chamada compila como compilava, e o app recompila contra os pacotes
novos. Uma chamada por um method group ou uma busca por reflexão da assinatura antiga é a que percebe.

---

## Para 0.2.0-preview.69

**O que ficou mais simples.** Consentimento antes do analytics é o que uma página faz, a não ser que o app
diga outra coisa, e quem aumenta o contraste do sistema recebe uma paleta mais forte, na web e no Photon,
sem a app escrever nada para isso ([Níveis de contraste](DesignSystem-pt-BR#níveis-de-contraste)). Um valor
lido por uma subárvore inteira é colocado sobre ela uma vez, como um `InheritedComponent`, e lido onde for
preciso, e uma mudança nele constrói o que o leu e nada mais. No Photon uma troca de densidade constrói o
que lê a densidade, onde antes construía todos os componentes. Na web e no servidor também, uma navegação
que mantém o tipo de página constrói o que leu a rota, e um componente abaixo de `new Theme(value, child)`
lê esse tema. Um slot de tema pode levar um estilo de texto: o host do Photon não entrega mais ao binder de
configuração nada que um tema contenha. Um Paste que o app liga a uma tecla própria num `CodeEditor` cola
na web.

### Um nó adaptativo troca de braço nos próprios limites em todos os alvos

```csharp
new AdaptiveNode(stacked, expanded: grid) { ExpandedFrom = 1024 }   // a grade a partir de 1024 dp, em todo lugar
node.ResolveWidth(windowWidth)                                      // era node.Resolve(sizeClass)
owner.Build(root, context, windowWidth, rebuildAll)                 // era owner.Build(root, context, sizeClass, rebuildAll)
```

O Photon e a árvore de elementos resolviam um `AdaptiveNode` pelas classes de tamanho da spec, 600 e 840
dp, enquanto a web trocava nos `MediumFrom` e `ExpandedFrom` do próprio nó. Um nó com `ExpandedFrom = 1024`
desenhava o braço expandido no Photon a partir de 840 dp, onde a web ainda mostrava o compacto. Agora todo
alvo resolve o braço pela largura da janela, nos limites do próprio nó. O `AdaptiveNode.Resolve(WindowSizeClass)`
saiu, porque nada respeitava os limites de um nó por ele, e o `BuildOwner.Build` recebe a largura da janela em
vez da classe de tamanho: um código que hospeda a árvore de elementos por conta própria passa a largura em que
faz o layout.

### Um `Select` recebe `groups`, e seu construtor se alarga

```csharp
Select(IReadOnlyList<string> options, int selectedIndex = -1, Action<int>? onChanged = null, string? placeholder = null)
// agora é
Select(IReadOnlyList<string>? options = null, int selectedIndex = -1, Action<int>? onChanged = null,
       string? placeholder = null, IReadOnlyList<OptionGroup>? groups = null)
```

O construtor de `Select` e a fábrica `UI.Select` ganham um `groups` final opcional, e `options` passa a ser
opcional, de modo que as duas assinaturas anteriores são substituídas por estas. Nada a mudar no código-fonte:
uma chamada que passa as opções, o índice e `onChanged` compila como antes, e o app só recompila contra os novos
pacotes. Quem nota é uma chamada por grupo de métodos ou uma busca por reflexão da assinatura antiga.
Um `Select` agrupado escreve `Select(groups: [new OptionGroup(label, names)], selectedIndex: i, onChanged: f)`;
o índice conta através dos grupos, na ordem de leitura.

### `Group` está no escopo de todo arquivo, e `Text` ganha um membro

`UI.Group(child, label)` entra nas fábricas que todo arquivo tem no escopo, então um app que declara um
componente próprio `Group` encontra uma ambiguidade (CS0121) onde chama `Group(...)` depois de atualizar:
renomeie o componente do app, ou chame-o como `MyApp.Group(...)`. `Text` ganha `ExcludeFromSemantics`, uma
propriedade que o percurso de um leitor respeita ignorando o parágrafo (um parágrafo com um link é lido de qualquer modo); nada muda numa chamada existente.

### `ContextTarget` e `ContextMenu` estão no escopo de todo arquivo

`UI.ContextTarget(child, onRequested)` e `UI.ContextMenu(child, items)` entram nas factories que todo arquivo tem
no escopo, então um app que declara o seu próprio componente `ContextTarget` ou `ContextMenu` encontra uma
ambiguidade (CS0121) onde chama um deles depois de atualizar: renomeie o componente do app, ou chame-o como
`MyApp.ContextMenu(...)`. `Anchored` ganha `At`, e `IVisualNodeVisitor` um membro para o nó novo; um app que
implementa o visitor o acrescenta.

### `Sortable` e `SortableItem` estão no escopo de todo arquivo

`UI.Sortable(child, id, onDropped, …)` e `UI.SortableItem(child, id)` entram nas factories que todo arquivo
tem no escopo, então um app que declara o seu próprio componente `Sortable` ou `SortableItem` encontra uma
ambiguidade (CS0121) onde o chama depois de atualizar: renomeie o componente do app, ou chame-o como
`MyApp.Sortable(...)`.

### `TreeView` está no escopo de todo arquivo, e `SemanticNode` carrega o lugar de um item de árvore

`UI.TreeView(roots, …)` entra nas factories que todo arquivo tem no escopo, então um app que declara o seu
próprio componente `TreeView` encontra uma ambiguidade (CS0121) onde chama `TreeView(...)` depois de
atualizar: renomeie o componente do app, ou chame-o como `MyApp.TreeView(...)`. `SemanticNode`, o nó que o
percurso de semântica do Photon entrega às suas pontes, ganha um `TreePlace` opcional no fim, então o seu
construtor e o seu `Deconstruct` mudam de forma. Nenhum app constrói um; um shell ou um teste que constrói
recompila, e nada no seu código muda.

### O modelo de uma superfície de código diz o que um leitor ouve que ela contém

```csharp
public TextReading Reading => new(text, anchor, focus);   // um membro novo de ICodeSurfaceModel
```

Um leitor de tela agora ouve uma superfície de código como um campo com o seu texto, na web e no Photon, e
não um campo vazio ao lado das linhas que ela desenha. O texto vem do modelo, então o `ICodeSurfaceModel` tem
um membro a mais: um app que implementa a interface por conta própria (o editor de código e a planilha do SDK
já implementam) responde o texto que um leitor ouve e a seleção dentro dele, em unidades UTF-16 desse texto.

### O `UseGtm` espera o consentimento

```csharp
.UseGtm("GTM-XXXXXXX")                                            // espera o consentimento do visitante
.UseGtm("GTM-XXXXXXX", gtm => gtm.WithoutConsent())               // carrega sem perguntar, como antes
.UseGtm("GTM-XXXXXXX", gtm => gtm.WithConsentGrants(GtmConsentSignals.All)) // um aceite cobre publicidade também
```

Um `UseGtm` simples agora só carrega o contêiner quando o visitante consente, com todos os sinais do
Google Consent Mode em `denied` até lá: use-o junto com o `CookieConsent` e uma página de política. Um app
cujos visitantes nenhuma regra de consentimento cobre escreve `WithoutConsent()`. Um aceite liga só o
`analytics_storage`; os três sinais de publicidade só são concedidos quando o app os nomeia com
`WithConsentGrants(…)`, para que o card dele peça por eles. O `WithConsent()` saiu: o consentimento é o
padrão. Em HTTPS a resposta fica em `__Host-eq-consent`, então um visitante que respondeu antes da
atualização é perguntado mais uma vez.

### Um token de cor resolve num nível de contraste

```csharp
token.Resolve(ThemeMode.Dark);                          // CS7036 desde 0.2.0-preview.69
token.Resolve(ThemeMode.Dark, ContrastLevel.Standard);  // a cor que respondia antes
```

`ColorToken.Resolve` recebe o nível de contraste ao lado do modo. Código que resolve um token por
conta própria, um realizer próprio, um teste ou um renderizador seu, passa `ContrastLevel.Standard`
para a cor que pintava antes, ou o nível que leu do sistema. O `PhotonRealizer.Realize` do Photon
recebe o nível depois do modo do mesmo jeito, e as shells definem `PhotonHost.Contrast`.

### `MarkdownStyle` é `MarkdownTheme`

```csharp
Style = new MarkdownStyle { BlockGap = 18 }   // CS0246 desde 0.2.0-preview.69
Style = new MarkdownTheme { BlockGap = 18 }   // o mesmo estilo, e agora também o slot Markdown do tema
```

O estilo de um documento é o record que o slot `Markdown` do tema guarda, então um tema pode estilizar
todos os documentos de uma vez. Os membros são anuláveis: um que o documento deixa nulo é do tema,
depois o padrão, então um estilo que nomeava os seus membros desenha como antes. `SwipeableRow.ActionWidth`
e `DataTable.RowHeight` saíram junto com as outras constantes que os componentes de navegação e coleções
escreviam: são `ListTheme.SwipeActionWidth` e `TableTheme.DataRowHeight`, e um código que os lia lê os do
seu tema (`PhotonTheme.Instance.List!.SwipeActionWidth`).

### Um prefetch lê a rota da requisição dos seus serviços

```csharp
RouteValues.Current.Param("slug")                          // antes, num prefetch
services.GetRequiredService<RouteValues>().Param("slug")   // agora
```

A rota não é mais um canal ambiente. Um componente a lê do seu contexto como antes (`context.Route`), que
responde a rota para a qual a sua árvore é desenhada; um prefetch recebe os serviços da requisição e resolve
`RouteValues` a partir deles. `RouteValues.Current` e `RouteValues.ClearCurrent` saíram, e o
`InFlow.Current` também: um componente lê `context.InFlow`. Um host próprio que constrói uma árvore entrega a
rota ao `ComponentContext`, ao `MarkupHost` ou ao `RenderChannels` (`route:`).

### Um componente navega pelo seu contexto

```csharp
Navigator.Go("/orders");                      // antes
Navigator.Of(context).Go("/orders");          // agora
```

`Navigator.Of(context)` encontra o host da árvore em que o componente está, então duas janelas num
processo navegam cada uma a sua. O `Navigator.Go` e o `Navigator.Handler` estáticos saíram: o último
host a iniciar ficava com todos os pedidos. Um handler que guarda o contexto que o seu `Build` recebeu
navega com ele. Um visitor do vocabulário escrito fora do SDK responde `Visit(InheritedComponent, TState)`.

### Os canais de uma renderização são entregues a ela

```csharp
var channels = new RenderChannels(density: Density.Compact);   // os coletores, o escopo, a densidade e a política de links de uma renderização
var html = markupHost.Lower(channels);                         // era markupHost.Lower(styles)
using (RenderChannels.BridgeWith(channels))                    // uma página da escotilha de escape desenhada à mão
    page.Render();
var css = channels.Styles.Css;                                 // era o StyleSink armado em StyleSink.Ambient
```

Só o código que renderiza páginas por conta própria encontra esta mudança, um host próprio ou um teste:
as páginas e os componentes de uma app não mudam nada. `StyleSink.Ambient`, `GradientSink.Ambient`,
`FaceSink.Ambient`, `ComponentExpansionScope.Ambient`, `VisualNodeComponent.AmbientDensity` e
`RenderContext.SetLinkPolicy` saíram, com `RenderContext.LinkPolicy` e `RenderContext.ResolveDestination`.
Uma renderização recebe tudo isso agora como um `RenderChannels`, entregue a `MarkupHost.Lower`, ou armado
com `RenderChannels.BridgeWith` em volta de uma página da escotilha de escape, cujas pontes write-once o
leem ali. O que `RenderContext.ResolveDestination` respondia, `RenderChannels.ResolveDestination` responde.

### A área de transferência é lida de forma assíncrona

```csharp
var text = await clipboard.ReadAsync();                     // era clipboard.Read()

public Task<string?> ReadAsync() => Task.FromResult(Read()); // uma área de transferência do próprio app que responde na hora
```

O `ITextClipboard.Read()` agora é `ReadAsync()`, como o `Clipboard.getData` do Flutter: a web só lê a área
de transferência depois, no evento de colar do browser ou pelo `navigator.clipboard.readText()`, que pode
antes pedir a permissão da pessoa. Use `await` onde uma página lê a área de transferência, e dê a uma área
de transferência que o próprio app implementa um `ReadAsync` que responde com `Task.FromResult`. O `Write`
fica como estava.

### Um valor guardado como `object` mantém o seu tipo

```csharp
object o = Tone.Warm;   // uma caixa que leva Tone, onde era a string "warm"
object f = 0.1f;        // uma caixa que leva float, onde era o número 0.10000000149011612
```

Não é erro de compilação. Código TypeScript escrito à mão que lê uma `List<object>`, um
`Dictionary<string, object>` ou qualquer valor tipado como `object` encontra uma caixa para um membro de
enum e para um float: `typeof x` é `'object'`, o valor é `x.value`, e `String(x)` é o texto do .NET
(`Warm`, `0.1`). O JSON não mudou, então o que atravessa a rede é lido como antes. Um valor que chega do
servidor num `object` é o valor simples, e um cast de desencaixotamento para um enum recusa uma string,
como o .NET: desencaixote-o onde o seu tipo é conhecido, ou declare o membro com o tipo do enum.

### Uma edição de planilha registra a seleção inteira

```csharp
SheetSelection before = edit.SelectionBefore;   // era um SheetRange
SheetRange active = before.Range;               // o intervalo ativo, o último de before.Ranges
CellRef cell = before.Active;                   // a célula ativa, onde estava
```

`SheetEdit.SelectionBefore` e `SelectionAfter` são `SheetSelection`s: todos os intervalos, o ativo por
último, e a célula ativa, de modo que desfazer e refazer um passo dado sobre vários intervalos devolvem
todos eles. O código que os lia como `SheetRange` lê `.Range`. `SheetController.Fill` recebe uma
`SheetSelection` como `selectionBefore`, e nada mais muda numa app.

### O tema de um app Photon é escolhido com `UseTheme`

```csharp
builder.Configure(photon => photon.Theme = MaterialTheme.FromSeed(seed));   // antes
builder.UseTheme(MaterialTheme.FromSeed(seed));                              // agora
```

O `PhotonOptions.Theme` saiu, e o `PhotonApplication.Theme` carrega o tema que o `UseTheme` escolheu, o do
Photon quando o app não escolhe nenhum. A configuração nunca chegava nele, e o binder o percorria assim
mesmo.

### A fronteira de erro de uma árvore é dela

```csharp
host.Boundary.Contained                        // era ComponentBoundary.Contained, a do processo
host.Boundary.Report = (component, error) => …; // era ComponentBoundary.Report = …
var owner = new ComponentBoundary().Owner();    // era ComponentBoundary.Owner()
```

Só o código que hospeda uma árvore por conta própria encontra esta mudança, um host próprio, uma
ferramenta ou um teste: as páginas e os componentes de uma app não mudam nada, e toda janela Photon
continua reportando ao logger da app, ou ao stderr quando ela não tem um. O `ComponentBoundary`
agora é uma instância, uma por árvore, e os seus `Diagnostics`, `Report`, `Contained`,
`ClearContained()`, `Owner()`, `StructuralOwner()`, `BuildAtDepth`, `BuildContained` e
`ExpandContained` são dela. Um `PhotonHost` guarda a da sua janela em `Boundary` (ou recebe uma no
construtor), um `MarkupHost`, um `RenderChannels` e o `WebRealizer.Lower` recebem uma, e `PhotonApplication.ArmBoundary`
arma uma com o report da app, que `PhotonApplication.ContainedReport` substitui quando é definido
antes de `Run`. Um teste lê o que foi contido no `Boundary` do seu tester (`ComponentTester`,
`PhotonTester`). `component.BuildContained(context)` passa a ser `boundary.BuildContained(component,
context)`.

### Uma consulta roda quando é percorrida, e uma lista alterada durante o percurso lança exceção

```csharp
var big = orders.Where(o => o.Total > 100);   // roda quando big é percorrida, um pedido por vez, como no .NET
orders.Add(order);                            // big agora lê também o pedido adicionado
foreach (var o in orders) orders.Remove(o);   // InvalidOperationException também no navegador, como no .NET
```

Não é um erro de compilação. No navegador, um operador LINQ lia toda a sua fonte quando era chamado, e uma
lista alterada dentro de um `foreach` continuava sendo percorrida, então um laço que adicionava à própria
lista nunca terminava (#685, #863). As duas coisas agora respondem como no .NET: os callbacks rodam na ordem
do .NET, `Any`, `First` e `Take` param onde respondem, e um `foreach`, uma consulta ou um `List.ForEach` sobre
uma lista alterada durante o percurso lança a exceção do .NET. Um código que dependia do comportamento antigo
do navegador já lançava a exceção quando o mesmo C# rodava no .NET, então a correção é a que o .NET pede:
percorrer uma cópia (`orders.ToList()`) ou juntar as alterações e aplicá-las depois do laço.

### Quatro assinaturas se alargam, e uma entrada provisória sai

```csharp
new DataColumn("Name", GridTrack.Flex(), MinWidth: 96)         // MinWidth e MaxWidth são novos, 64 e 1024 por padrão
var (header, track, align, sortable, min, max) = column;      // eram quatro saídas
var (x, y, turn, sx, sy, fx, fy) = transform;                 // Transform2D: TranslateFractionX e Y são novos
Adjustable(child, onAdjust, axis: DragAxis.Vertical)          // axis é novo, horizontal por padrão
new MarkupHost(…)                                             // era WebRealizer.LowerFrame(…)
```

Uma chamada que nomeia os argumentos, ou os passa em ordem, compila como antes: cada parâmetro novo é opcional
e mantém o comportamento de hoje. O que falha é uma desconstrução posicional de um `DataColumn` (#1601, os
limites de redimensionamento de uma coluna) ou de um `Transform2D` (#1391, uma translação por uma fração da
caixa), que agora recebe todas as saídas. `WebRealizer.LowerFrame`, a renderização provisória de um frame na
web, saiu: um host que renderizava um frame por conta própria o constrói pelo `MarkupHost` (`Build`, `Lower`,
`EndFrame`), que também escreve a marca de não medido da hidratação (#1450). As páginas e os componentes de
um app não encontram nada disso.

---

## Para 0.2.0-preview.68

**O que ficou mais simples.** Esta versão traz duas correções de segurança, e todo app numa preview
anterior deve atualizar: o shell HTML do servidor escreve uma vez cada valor que insere
([GHSA-222h-8rr5-gfrx](https://github.com/eQuantic/equantic-ui/security/advisories/GHSA-222h-8rr5-gfrx)),
e uma Server Action é autorizada pela regra da sua página
([GHSA-f5p8-xvhw-4j43](https://github.com/eQuantic/equantic-ui/security/advisories/GHSA-f5p8-xvhw-4j43)).
Um app declara o seu ícone uma vez e o SDK escreve todos os favicons, o `favicon.ico` da aba incluído;
um componente é testado sem browser pelo `eQuantic.UI.Testing`; e uma busca em string que responderia de
um jeito no servidor e de outro no browser não compila mais em silêncio.

### Uma busca em string diz a sua comparação

```csharp
name.StartsWith("ab");                             // EQ1004 em código que chega ao browser
name.StartsWith("ab", StringComparison.Ordinal);   // o que o browser sempre executou
```

`StartsWith`, `EndsWith`, `IndexOf` e `LastIndexOf` de uma string, sem `StringComparison`, buscam pela
cultura atual no .NET, e o browser não tem essa busca: lá elas rodavam em ordinal, então
`"\u00ADab".StartsWith("ab")` respondia true no servidor e false no browser. Passe
`StringComparison.Ordinal` ou `OrdinalIgnoreCase`, o que o próprio CA1310 do .NET pede de uma biblioteca.
Um grupo de métodos de uma delas falha do mesmo jeito. A busca de um char e `Contains` são ordinais no
.NET e continuam como estão, e o código que fica no servidor não é tocado.

### O ícone do app sabe para que é desenhado

```csharp
public VisualNode Build(ComponentContext context, AppIconUse use) =>
    Drawing(use == AppIconUse.Small ? Vectors.Mark : Vectors.Launcher, SizeValue.Fill, label: "Acme");
```

`IAppIcon.Build` recebe o `AppIconUse` para que é desenhado: `Launcher`, para a tela inicial e as lojas,
e `Small`, para a aba do browser, desenhado sobre fundo transparente. Um ícone com uma arte só ignora o
argumento. O build web passa a escrever o `favicon.ico` (16, 32 e 48) ao lado do ícone de toque e do
manifest, o servidor responde `/favicon.ico` a partir dele e toda página o liga: um app que escrevia o
link do favicon com `AddHeadTag` apaga essa linha. O `wwwroot/favicon.ico` do próprio app continua valendo.

### O preenchimento pressionado é o diff `Pressed` da própria caixa

```csharp
Pressable(box, onPressed, pressedBackground: theme.Surface);   // antes
Pressable(box, onPressed);   // agora, com o BoxStyle de box dizendo Pressed = new StyleDiff { Background = theme.Surface }
```

`Pressable.PressedBackground` e o `pressedBackground:` da factory saíram: o preenchimento pressionado se
diz uma vez, na caixa que o controle desenha, como o diff `Pressed` do seu estilo, e `PressedBackground = x`
muda do mesmo jeito. A pressão e o foco de um controle agora param no controle aninhado nele, nos dois
alvos: pressionar uma linha não preenche mais os botões dentro dela, e na web um botão pressionado não
pressiona mais a sua linha.

### O dono de uma árvore de elementos é criado pela fronteira que constrói os seus componentes

```csharp
var owner = new BuildOwner();                    // já não compila
var owner = ComponentBoundary.Owner();           // um dono vivo, como o que um host ou um teste mantém
var once  = ComponentBoundary.StructuralOwner(); // era BuildOwner.Structural()
```

O motor de elementos agora corre também no browser, por isso recebe a forma como um componente se constrói
em vez de nomear a fronteira do servidor: o `BuildOwner` recebe esse delegate, e
`ComponentBoundary.Owner()` e `ComponentBoundary.StructuralOwner()` devolvem um dono já ligado a ela. Só
encontra isto o código que conduz uma árvore de elementos à mão, um host próprio ou um teste. Um teste de
componente escrito com o `eQuantic.UI.Testing` cria o seu dono sozinho e não muda nada.

### Uma head tag é um `HtmlTag`

```csharp
shell.AddHeadTag("<meta name=\"theme-color\" content=\"#3b82f6\">");   // não compila mais
shell.AddHeadTag(HtmlTag.Meta("theme-color", "#3b82f6"));             // o mesmo elemento, como dado
shell.AddHeadTag(new HtmlTag("meta").Attr("name", "robots").Attr("content", "noindex"));   // qualquer elemento
```

Todo script e todo style que o shell escreve agora leva o nonce do pedido, para que uma
Content-Security-Policy admita os elementos do próprio SDK e nada mais, e markup entregue ao shell como
texto é markup que ele não consegue carimbar: o `AddHeadTag(string)` saiu, e `HtmlShellOptions.HeadTags`
é uma lista de `HtmlTag`. Um favicon não precisa de head tag nenhuma: declare o ícone do app uma vez,
como um `IAppIcon`, e o SDK escreve todos os links de favicon (#1240). Um `IAsset` seu renderiza com
`Render(string? nonce)` e escreve o nonce num script ou num style.

### Um link escreve um href só para um esquema que pode levar

Um `Link`, um `TextRun` e um link de Markdown agora escrevem o destino só quando ele não tem esquema (um
caminho, uma query, um fragmento, um endereço relativo ao protocolo) ou o esquema é `http`, `https`,
`mailto` ou `tel`. Qualquer outro, `javascript:` e `data:` entre eles, escreve a âncora sem `href`, no
servidor e no browser, e o esquema é lido como o analisador de URL de um browser o lê, sem diferença de
maiúsculas e sem os caracteres que ele ignora. Para quem chamava o auxiliar do realizador web:
`RenderContext.ResolveDestination` responde `string?`, nulo para um destino que nenhum href leva, onde antes
respondia o destino sem mudança.

### Uma Server Action é autorizada como a sua página, e chamada pelo nome completo

```csharp
[Microsoft.AspNetCore.Authorization.Authorize(Roles = "Admin")]   // agora protege as ações também
public sealed class OrdersPage : StatefulComponent { [ServerAction] public Task Export() … }
```

Uma ação é decidida pela regra de uma página: o `[Authorize]` e o `[AllowAnonymous]` do ASP.NET Core
contam ao lado dos do SDK, os esquemas da política são autenticados, e uma ação que não declara requisito
fica sob a `FallbackPolicy` do app. Um app que define uma passa a proteger toda ação que não abrir com
`[AllowAnonymous]`: marque as ações que um visitante sem login chama (um login, uma cerimônia de
passkey). Um componente desenhado dentro de uma página protegida carrega ele mesmo o `[Authorize]` da
página. Uma recusa responde só "Access denied.", e os papéis que faltaram ficam no log do servidor.

No fio, o id de uma ação é o nome completo do seu componente (`MyApp.Pages.Orders/Export`, era
`Orders/Export`) e o corpo tem de ser JSON. Um app recompilado neste SDK não encontra nenhum dos dois,
porque o compilador e o servidor mudam juntos; quem chama escrito à mão (um teste, um script, uma rota
casada num teste end-to-end) nomeia o id completo e manda `Content-Type: application/json`. Duas ações sob
um mesmo id agora param o app na partida, nomeando as duas: dê a uma delas o seu próprio
`[ServerAction(Name = "...")]`.

Para quem substituiu o serviço de autorização: `ServerActionAuthorizationService` recebe só o logger, e
`ServerActionAuthorizationResult.PolicyFailed` e `RolesFailed` saíram (`Forbidden(reason)` vale pelos
dois). O arquivo de uma ação é um parâmetro próprio: um `UploadedFile` dentro de outro valor é recusado.

### A qualidade de uma imagem otimizada é uma de um conjunto, e o cache tem teto

`ImageOptimizationOptions.Qualities` (`50, 75, 90, 100`) são as qualidades em que o otimizador codifica: o
`q` de uma requisição é arredondado para a mais próxima, e o `DefaultQuality` tem de ser uma delas, ou o
app para na partida. Um app que definiu `DefaultQuality = 80` a acrescenta: `opts.Qualities = [50, 80, 100]`.
O cache guarda uma cópia por arquivo, seja qual for a grafia da url, e no máximo `MaxCacheSize` (512 MiB)
em disco, saindo primeiro as mais antigas. As cópias de antes são refeitas uma vez. Para quem chama o
`ImageCache` diretamente: o primeiro parâmetro de `GetAsync`, `GetOrCreateAsync` e `SetAsync` é `source`, não
`url`, então um argumento nomeado `url:` passa a `source:`.

### O tipo de um upload é o do servidor, e os uploads que um servidor guarda têm limite

`UploadedFile.MimeType` é o tipo que a extensão do arquivo nomeia, como os arquivos estáticos do ASP.NET
Core o leem (`application/octet-stream` para uma que ele não conhece), onde era o que o dispositivo
mandava: um app que decidia pela palavra do dispositivo lê agora a do servidor. `Name` perde os caracteres
de controle e os caracteres que um sistema de arquivos recusa, e um nome que o Windows reserva para um
dispositivo ganha um `_` na frente.

Os uploads que um servidor guarda têm limite, e um terminado conta até a sua validade: 100 e 1 GiB por
pessoa, 10.000 e 10 GiB para a área inteira, lidos de `EQuantic:Uploads` (`MaxUploadsPerOwner`,
`MaxBytesPerOwner`, `MaxTotalUploads`, `MaxTotalBytes`). Um app que recebe mais os aumenta lá. Uma
`Folder` dentro do web root agora para o app na partida: mova-a para fora. O mesmo vale para uma política
que aceita arquivos maiores que um limite de bytes, que recusaria todo upload: aumente o limite, ou diminua
a política.

---

## Para 0.2.0-preview.67

**O que ficou mais simples.** Um `WebFrame` entrega ao documento embutido o que a página dele pode
usar, por nome: `WebSandbox.Payment`, `Camera`, `Microphone`, `Location`, `Fullscreen`,
`CopyToClipboard` e `Passkeys`, então o checkout de um provedor de pagamento embutido numa página
oferece Apple Pay e Google Pay, sem iframe escrito à mão
([Componentes](LayoutLinksAndOverlays-pt-BR#uma-página-embutida-webframe)). E uma app em português europeu lê os
componentes do SDK em português: `pt-PT`, `pt-AO`, `pt-MZ` e toda cultura portuguesa menos a do
Brasil recaem no novo catálogo `pt`, onde liam inglês ([Localização](Localization-pt-BR)).

**Nada quebra.** Nenhuma API mudou de lugar ou saiu: sete membros foram acrescentados ao `WebSandbox`.

### O que passa a ler diferente

Não é erro de compilação, e não há nada a mudar a não ser que uma página contasse com o inglês:

- Uma app cuja cultura é portuguesa mas não a do Brasil lê os textos embutidos do SDK em português
  europeu: "Escolher ficheiros" onde lia "Choose files". A saída dela leva mais uma pasta de satélite,
  `pt/`, que o `<SatelliteResourceLanguages>` remove como as outras.

---

## Para 0.2.0-preview.66

**O que ficou mais simples.** Uma página recebe arquivos sem JavaScript: o `FileUpload` deixa a pessoa
escolher ou soltar os arquivos e os envia em partes que sobrevivem a uma conexão que caiu, e uma
Server Action recebe cada um como um `UploadedFile` que lê como stream, sob uma `UploadPolicy` que a
página e o servidor leem ([Uploads](Uploads-pt-BR)). Um tema traz as suas fontes, em qualquer um dos
nove pesos, e uma fonte do Google Fonts é baixada pelo build e servida pela app
([Design System](DesignSystem-pt-BR)). A planilha rola nos dois eixos, seleciona como o Excel, edita
uma célula com qualquer caractere que um teclado digita e é lida em voz alta como uma grade. O editor
de código dobra regiões, vai a uma definição, às suas referências, a uma linha ou a um símbolo, insere
snippets, edita em todos os cursores e move, copia, junta e ordena linhas
([Editor de código](CodeEditor-pt-BR)). As formas de um desenho são entradas.

### O `Spreadsheet` é uma família própria

```csharp
using eQuantic.UI.Spreadsheets;           // onde a página nomeia o tipo
Spreadsheet(controller)                   // a factory não precisa de using
CellRef.ColumnName(col)                   // era Spreadsheet.ColumnName(col)
```

A planilha saiu do `eQuantic.UI.Components` para o `eQuantic.UI.Spreadsheets`, que os dois SDKs
acrescentam sozinhos, como acrescentam os gráficos. As constantes de medida dela (`HeaderHeight`,
`MinColWidth`…) foram junto.

### Uma fonte é uma `FontFamily`, não um nome

```csharp
new TypeStyle(16, 24, FontWeight.Regular, 0, 1.3f, Family: new FontFamily("Inter"));  // era Family: "Inter"
public FontFamily? MonoFamily => new("JetBrains Mono");    // num IAppTheme seu; era string?
style.WithThemeFace(theme)                                 // era WithCodeFace
```

`TypeStyle.Family` e `IAppTheme.MonoFamily` levam a família e os arquivos dela, e assim todo alvo
carrega a mesma fonte.

### O documento é do tema

`HtmlShellOptions.SetBaseStyles` e `BaseStyles` saíram: eles substituíam a folha de estilos do SDK, e
o documento agora é escrito a partir do tema. O `AddStyles` continua acrescentando CSS seu, para o
que um tema ainda não sabe dizer. O `PhotonCssGenerator` é o `ThemeStylesheet`.

### O `CodeBlock` e o motor do editor de código

```csharp
new CodeBlock(code, "csharp") { ActiveLines = [line] }   // era ActiveLine = line
controller.Changed = change => Use(change.Edits);  // era Action<CodeEdit?>
public Task<IReadOnlyList<CodeFold>> FoldsAsync(CodeDocument document, CancellationToken cancellation)
                                                    // num ICodeFoldProvider seu; era FoldsFor(document)
```

O editor tem um cursor por seleção, então uma mudança é uma lista de edições, `CodeHistory.Undo` e
`Redo` respondem por todas as seleções, e `CodeHistory.Record` recebe um `CodeStep`. O
`CodeBlock.MinHeight` e o `SelectionAlpha` saíram: um editor com limite preenche o seu viewport pelo
layout. O `CodeGrid` ganhou `Measure`, então uma desconstrução posicional dele recebe um membro a
mais.

### O motor da planilha

```csharp
sheet.HandleKey(key, modifiers, KeyboardConvention.Standard, clipboard);   // a convenção é nova
sheet.HandlePointer(phase, position, modifiers, clicks, PointerKind.Mouse); // o tipo é novo
sheet.BeginEdit(seed, SheetEditMode.Enter);                                // o modo é novo
sheet.SelectRows(anchor, focus, add: false);                               // era SelectRows(from, to)
```

Um modelo seu que implementa `ISheetSurfaceModel` acrescenta os mesmos dois parâmetros. O editor da
célula agora é um campo de texto de verdade, então `SheetController.Draft`, `TypeIntoDraft`,
`EraseFromDraft` e `SheetKeymap.Type` saíram. O `SheetGrid` é `(Scroll, HeaderWidth, HeaderHeight)`.

### O código-fonte compila igual, e um assembly compilado contra as assinaturas antigas é recompilado

`UI.TableView`, `UI.TableViewport` e `UI.TableViewCell` ganharam parâmetros opcionais no fim (o
`role` de uma célula), e o `SemanticNode` ganhou `Place` e `Extent`, então uma desconstrução posicional
dele recebe dois membros a mais.

### Para quem hospeda o compilador ou o Photon

`SourceMapComposer.Compose` recebe mais três parâmetros opcionais, `PatternConverter.BuildCondition` e
`CollectBindings` perderam o argumento de tipo, o `LookupIndexerStrategy` saiu e o
`IndexFromEndStrategy` responde no IR: o compilador é uma ferramenta, e a superfície dele nunca é
prometida. `PhotonHost.PointerMove` recebe as teclas pressionadas, `PhotonHost.Focus` um id e
`PhotonRealizer.Realize` a parte sob o ponteiro, cada um como último parâmetro opcional. A trilha
nativa é experimental, e uma app feita com `eQuantic.UI.Sdk.Native` não nomeia nada disso.

### Configurações novas

`EQuantic:Uploads` no appsettings (`Folder`, `MaxUnfinished`, `Expiry`), e `EQuanticFontsFile` e
`EQuanticFontsNamespace` no csproj: onde o build escreve o catálogo das fontes que baixou, e em qual
namespace. Cada uma tem um padrão, e nada que uma app configurou deixa de ser lido.

## Para 0.2.0-preview.65

**O que ficou mais simples.** Uma passkey não pede JavaScript: uma página cria uma e entra com ela
pelo `IPasskeys`, repassando o JSON de Web Authentication do relying party
([Capacidades](Capabilities-pt-BR#passkeys)). Uma tabela rola uma grade maior que qualquer tela nos
dois eixos, com linhas e colunas fixadas ([Table View](TableView-pt-BR)). E o editor de código
mostra os problemas do código e explica o que está sob o ponteiro
([Editor de código](CodeEditor-pt-BR)).

### `CellRef.Key` é um `long`

```csharp
long key = cell.Key;                  // era um int
var same = CellRef.FromKey(key);      // recebe um long
```

A última célula do Excel, `XFD1048576`, tem uma chave só nos dois alvos, e o `SheetDocument.Cells`
também é indexado por `long`.

### O `Task.Delay` responde como o .NET

Não é erro de compilação. No browser, o `Task.Delay` espera por um `TimeSpan` como por milissegundos,
é cancelado pelo token e recusa o que o .NET recusa, com a mensagem do .NET. O desfazer e o refazer
de um editor de código levantam a edição que fizeram, onde levantavam null.

### Para quem hospeda o Photon

O `PointerKind` foi para `eQuantic.UI.Primitives` e ganhou `Stylus`. O `PhotonHost.ScrollBy` recebe os
dois eixos da roda e se ela andou em degraus, e o `PressDown` recebe o tipo do ponteiro. O
`RealizeResult` e o `FocusStop` levam a tabela, o `CodeRegion` as notas do código e o
`PhotonRealizer.Realize` um log de desenvolvimento, cada um como último parâmetro opcional: o código
fonte compila sem mudança, um assembly compilado contra as assinaturas antigas é recompilado, e uma
desconstrução posicional de um `CodeRegion` ou de um `FocusStop` ganha um membro. A trilha nativa é
experimental, e um app feito com `eQuantic.UI.Sdk.Native` não nomeia nada disso.

## Para 0.2.0-preview.64

**O que ficou mais simples.** O Photon constrói o que mudou: um frame depois de um toque constrói os
componentes cujos handlers chamaram `SetState`, e um toque num cartão de um dashboard passou de 94.190
para 31.246 bytes por frame. Uma Server Action que lê um arquivo compila, porque a fronteira do
cliente lê só o código que cruza para o browser. Um telefone abre um link, `tel`, `sms`, `mailto`,
`geo` e `https`, pelo `IUrlLauncher`. Um method group de um membro do .NET é o delegate que a chamada
dele é, `items.Select(DateTime.Parse)` incluído. E um e-mail diz em que idioma está
([Realizador de e-mail](EmailRealizer-pt-BR)).

### `using eQuantic.UI.Sheet;`: o motor da planilha tem um assembly próprio

```csharp
using eQuantic.UI.Sheet;            // SheetController, o documento, o keymap

sheet.CopyText();                   // era CopyTsv()
sheet.Paste(text);                  // era PasteTsv(text)
var first = sheet.Grid.FirstRow;    // era o FirstRow da superfície
```

O `SheetController` e o resto do motor saíram de `eQuantic.UI.Primitives`, e os dois SDKs acrescentam
o assembly a uma app. Um `SheetSurface` montado à mão recebe o motor como o seu `ISheetSurfaceModel`,
que o `SheetController` é.

### `IWorkspace.OpenUrl` é `IUrlLauncher.OpenUrlAsync`

```csharp
await launcher.OpenUrlAsync(new Uri("https://equantic.tech"));   // IUrlLauncher, injetado
```

O `IWorkspace` fica com as portas de um arquivo, `Reveal` e `OpenFile`, e cada shell do Photon
registra o `IUrlLauncher`.

### `NotifyMounted`, `NotifyUnmounted`, `StateInvalidated` e `ComponentInstanceStore` saíram

Um host guarda a sua árvore em elementos, e um `SetState` marca o seu elemento. Código que mudava o
estado de um componente fora do `SetState` passa a chamá-lo, ou o `Invalidate()` do host para um
modelo fora da árvore. Um `SemanticNode` nomeia o seu nó por `Id`, um inteiro, onde nomeava um `Path`.

### `EQ2004` e `EQ2010` onde o browser não tinha resposta

```csharp
var name = CultureInfo.CurrentCulture.Name;   // EQ2004: uma leitura do .NET que nada carrega
var label = Status.Label;                     // EQ2004: o estático de um pacote
var type = value.GetType().Name;              // EQ2004
var key = Vault.Key();                        // EQ2010: o tipo [ServerOnly] da própria app
```

Cada um compilava antes e lançava no browser. Chame-o numa `[ServerAction]` e entregue ao browser o
que ele responde. [Diagnósticos](Diagnostics-pt-BR) lista todas as formas.

### Para quem hospeda o compilador

`Binary`, `Unary` e `Conversion` do `UserDefinedOperators` recebem operandos `JsExpr` e se o C# lifta
a chamada, `StructuralEqualsStrategy.Convert` é `ConvertIr`, `RuntimeProvidedTypeScanner.Collect`
recebe `asComponent`, e o `SemanticValidator` saiu. O `EmailRenderer.Render` ganhou uma cultura
opcional, então um assembly compilado contra a assinatura antiga é recompilado.

### O browser responde como o .NET

```csharp
object.Equals(a, b);                     // o Equals do próprio a, onde era um ReferenceError
var text = $"{(1, 2)}";                  // (1, 2), onde era 1,2
var sum = decimal.MaxValue + decimal.MaxValue;   // OverflowException, onde imprimia um número
var same = left == right;                // dois record structs anuláveis, comparados por valor
```

Não é um erro de compilação. `Equals` e `ToString` através de null lançam `NullReferenceException`,
o `Equals` e o `GetHashCode` de um enum leem o valor dele, um join, um `Distinct` e um `GroupBy` do
LINQ comparam uma chave tupla, record ou anônima por valor, as `Keys` de um dicionário ordenado são
uma vista viva, um span multiplicado por `2.5` arredonda para o tick par, e o operador próprio de um
struct sobre um null responde como o lift do C#.

## Para 0.2.0-preview.63

**O que ficou mais simples.** Um link abre a app num telefone a partir da linha que já fazia isso
num Mac: `builder.Bundle.UrlScheme("acme")` escreve o tipo de URL que um iPhone lê e o filtro de
links que o Android casa, e o `IDeepLinks` responde nos dois telefones
([Capacidades](Capabilities-pt-BR#um-link-para-dentro-da-app)). O que uma app de iPhone declara em
C# chega ao `Info.plist` dela, as descrições de uso incluídas. O código de uma biblioteca lê os
projetos que ela referencia, uma constante inclusive, o que a 0.2.0-preview.62 recusava com `EQ2006`
([Fluxo de build](BuildFlow-pt-BR#uma-biblioteca-de-classes-compartilhada-pelos-projetos-de-uma-solução)).
Uma classe com o nome que o .NET dá a um dos seus tipos, um `Type` ou um `Math` seu, é um módulo que
a página importa. Uma fila e uma pilha esvaziam-se com `TryDequeue` e `TryPop`. E o readme de cada
pacote mostra os samples rodando.

### `EQ2004`: um membro de fila, pilha, lista ligada ou conjunto ordenado que o runtime não carrega

```csharp
var slice = scores.GetViewBetween(10, 20);      // EQ2004
```

Um membro de `Queue<T>`, `Stack<T>`, `LinkedList<T>`, `LinkedListNode<T>` ou `SortedSet<T>` que o
runtime não carrega para o build, nomeando o membro. Antes compilava, saía com o nome em camelCase e
era um `TypeError` no browser. O que o runtime carrega dos cinco cresceu nesta versão, e as vistas de
um conjunto ordenado são a [#865](https://github.com/eQuantic/equantic-ui/issues/865).

### No Android, uma app que declara um esquema é uma tarefa única

Não é erro de compilação. Um link aberto com a app rodando chega à app que está rodando, onde o
sistema podia iniciar uma segunda cópia por cima dela, e só é entregue um link num esquema que a app
declarou, venha de quem vier.

### Para quem hospeda o compilador

O `QueueStackStrategy` escreve a IR: o `Convert` dele, que respondia texto, é o `ConvertIr`, que
responde um `JsExpr`. Um `AppBuild` que recebe projetos referenciados recebe também o
`project.assets.json` da app, em `AppBuildOptions.ProjectAssetsFile` (`--project-assets` na linha de
comando do eqc), e para com `EQ0001` sem ele. O SDK entrega o arquivo sozinho.

### O browser responde como o .NET

```csharp
list.Remove(node);                       // remove esse nó, onde não removia nada
var node = new LinkedListNode<int>(1);   // um nó, onde era uma lista ligada
items.ForEach(queue.Enqueue);            // enfileira, onde a chamada perdia a fila
```

Não é erro de compilação. Uma lista ligada liga pelos seus nós: um nó pertence a uma lista de cada
vez e um nó removido a nenhuma, e um nó nulo, de outra lista ou já ligado é recusado como o .NET
recusa. O `TryDequeue`, o `TryPop` e o `TryPeek` escrevem o elemento, ou o default do tipo, no
argumento `out`. Um conjunto ordenado responde ao `TryGetValue`, uma fila e uma pilha guardam a
capacidade do .NET, e uma lista ligada responde a `Find`, `FindLast`, `AddAfter`, `AddBefore` e
`CopyTo`. Cada um compilava e era um `TypeError` no browser.

## Para 0.2.0-preview.62

**O que ficou mais simples.** Uma biblioteca de classes compartilhada pelos projetos de uma solução
é um `ProjectReference` e mais nada: o que uma página usa dela chega ao browser, uma classe
estática, um record, um componente e as strings dele
([Fluxo de build](BuildFlow-pt-BR#uma-biblioteca-de-classes-compartilhada-pelos-projetos-de-uma-solução)).
Um campo num telefone abre o teclado da plataforma sem código seu, e a tela abre espaço para ele
([Photon](Photon-pt-BR#o-teclado-do-telefone)). O `ICamera` responde no Android como responde no
iOS, pelo `UseCamera(reason)` e pelo `CameraPreview` que a app já escreveu
([Capacidades](Capabilities-pt-BR#a-câmera-num-telefone)). Uma app Android mantém a tela quando
volta, gira sem cair, e o voltar fecha o que está aberto. Uma app iOS abre quando é compilada com o
SDK do iOS 27, sem delegate e sem chave de plist sua. Uma app compila o que quer que as pastas, o
nome do assembly e o título dela tenham, um `$`, uma crase ou uma aspa incluídos, e todo
`BunPackage` que ela declara é instalado. E mais do C# que uma página roda no browser responde o
que o .NET responde: uma data e um intervalo de tempo lidos e escritos na cultura da página, a
caixa de um texto, o `Split`, as sobrecargas do LINQ, as codificações do `Convert`, e uma fila, uma
pilha e um conjunto ordenado.

### `EQ2010`: um componente chama o seu próprio membro `[ServerOnly]`

```csharp
[ServerOnly]
private string Secret() => _vault.Read();

public override VisualNode Build(ComponentContext context) =>
    Text(Secret());                          // EQ2010
```

Um membro marcado `[ServerOnly]` é recusado no código do seu próprio tipo também. Compilava antes,
e o módulo da página chamava um membro que o gêmeo não tem. Chame-o de uma `[ServerAction]`, cujo
corpo não atravessa.

### Uma cultura que a chamada nomeia é a da página ou a invariante

```csharp
DateTime.Parse(text, new CultureInfo("pt-BR"));     // EQ2108
name.ToUpper(new CultureInfo("tr-TR"));             // EQ2108

DateTime.Parse(text);                               // a cultura da página
DateTime.Parse(text, CultureInfo.InvariantCulture);
```

Uma cultura entregue ao `Parse` ou ao `TryParse` de uma data, de uma hora ou de um intervalo de
tempo, ou ao `ToUpper` ou ao `ToLower`, atravessa como `CultureInfo.CurrentCulture`, uma nula ou
`CultureInfo.InvariantCulture`. Cada uma compilava antes: o leitor falhava a página, e a mudança de
caixa largava a cultura que recebia. A cultura da página é a que o servidor instalou, então uma
página tr-TR põe `i` em maiúscula como `İ` sem nomear cultura nenhuma.

### Uma data é lida na cultura da página

```csharp
DateTime.Parse("01/02/2024");                                 // 1º de fevereiro numa página pt-BR
DateTime.Parse("01/02/2024", CultureInfo.InvariantCulture);   // 2 de janeiro em toda página
```

Não é erro de compilação. O `Parse` e o `TryParse` dos cinco tipos de tempo liam as formas
invariantes qualquer que fosse a página, então um valor escrito com `ToString()` não era lido de
volta. Nomeie `CultureInfo.InvariantCulture` onde um texto está na forma invariante qualquer que
seja a página: um valor de uma API, uma query string, um arquivo.

### Um record de um projeto referenciado atravessa inteiro

Um record de outro projeto que uma Server Action responde tem um gêmeo agora, o record inteiro, como
tem um record da própria app. Um método dele que um browser não consegue rodar para o build nesse
método, mesmo que nenhuma página o chame. Deixe esse método fora do tipo que a página lê: um método
de extensão numa classe própria é chamado do mesmo jeito
([#826](https://github.com/eQuantic/equantic-ui/issues/826)).

### Mais formas que param o build

Formas que compilavam e depois respondiam errado no browser, ou falhavam lá, agora param o build:

- `EQ1004`: um construtor de `DateOnly` que recebe um `Calendar`, como o de um `DateTime` já era,
  os estilos de um leitor que não sejam os de espaço em branco, um span entregue ao `Parse` ou ao
  `TryParse`, e um entregue ao `Convert.ToBase64String` ou ao `Convert.ToHexString` que não seja uma
  expressão de coleção.
- `EQ2004`: `ParseExact`, `TryParseExact` e `GetDateTimeFormats`, que compilavam e falhavam a página.

### Para quem hospeda o compilador ou escreve contra um shell

Uma app que escreve páginas não encontra nenhuma destas.

- O `ModuleBundler.Bundle` recebe a pasta em que o bun roda, depois do caminho do bun.
- O `Eq.SplitOnWhiteSpace` deixou de existir: um `Split` é `Eq.StringSplit` ou `Eq.StringSplitAny`.
- O `PhotonRealizer.Realize` recebe `composing` depois de `markedText`, então uma chamada que passa
  `pathCache` ou um argumento posterior por posição passa a nomeá-lo.
- Um `ObjCBlock` é construído sobre um ponto de entrada estático `[UnmanagedCallersOnly]` e um
  contexto, lido de volta com `ObjCBlock.Context<T>(block)`, onde recebia um delegate.
- No iOS a janela é do `PhotonSceneDelegate`, e o `PhotonAppDelegate` não a guarda mais.

### O browser responde como o .NET

Não são erros de compilação. Uma página que dependia da resposta antiga recebe a do .NET agora:

- `TimeOnly.Parse("9:30 PM")` é 21:30, onde eram nove e meia da manhã, e o
  `TryParse(text, out value)` dos cinco tipos de tempo responde true ou false.
- Um `TimeSpan` escreve o formato que recebe (`ToString(@"hh\:mm")` é `01:02`, onde todo formato
  escrevia `01:02:00`) e é lido como o .NET lê um: `10` são dez dias, `24:00:00` vinte e quatro, e
  `00:60:00` lança.
- O `ToUpper` e o `ToLower` mudam cada unidade de código para exatamente uma outra: `ß` continua
  `ß`, onde o browser escrevia `SS`.
- O `Split` responde como a sobrecarga que o C# liga: um array de separadores divide em qualquer um
  deles, um separador vazio não divide nada, e a contagem e as opções valem. O `LastIndexOf` de uma
  string lê o início como o último char que uma ocorrência pode cobrir.
- `FirstOrDefault`, `LastOrDefault` e `SingleOrDefault` com um valor padrão respondem esse valor,
  onde ele era chamado como predicado. `Zip(second, third)` responde triplas, o `Average` calcula no
  tipo do elemento, e o `SequenceEqual` com um comparador compara.
- Um `foreach` sobre uma fila, uma pilha, uma lista ligada ou um conjunto ordenado que muda debaixo
  dele termina com a `InvalidOperationException` do .NET, onde
  `foreach (var x in set) set.Add(x + 10);` nunca terminava. O `CopyTo` deles e as operações de
  conjunto de um conjunto ordenado respondem, onde cada um era um `TypeError`, e uma origem nula
  entregue ao construtor de uma coleção lança a `ArgumentNullException` do .NET.
- O `Convert.ToBase64String` e o `ToHexString` escrevem a codificação do .NET, onde cada um
  escrevia `1,2,255`.
- O alinhamento de um buraco de interpolação preenche: `{name,Widths.Name}` nomeava um membro que o
  gêmeo não tem.
- No Android, o voltar fecha um diálogo, uma folha, uma gaveta ou um menu aberto antes de sair da
  app.

## Para 0.2.0-preview.61

**O que ficou mais simples.** Um componente ouve o servidor: ele assina um tópico tipado, qualquer
código no servidor publica no mesmo `ServerTopic<T>`, e o payload chega como o tipo C# que era, por
uma conexão por página ([Eventos do servidor](ServerEvents-pt-BR)). Uma página exige a sua
autorização com o `[Authorize]` que uma Server Action recebe, e uma Server Action recusa um pedido
que a página de outro site envia. Um layout segue a caixa onde cai: um `Drawing` preenche a coluna
com `SizeValue.Fill`, um filho `Positioned` é posicionado por frações da pilha e deslocado por
frações de si mesmo, e `GridTrack.AutoFill(min)` repete uma trilha quantas vezes couber. A
tipografia segue a janela (`TypeStyle.WithFluidSize`), um controle mostra o seu pressionar e o seu
foco em todos os alvos (`BoxStyle.Pressed`), e um alvo sob um ponteiro mantém um piso de 24dp. O
editor de código completa enquanto uma palavra é digitada. Uma edição sob `dotnet watch` chega ao
browser, e a página mantém o seu estado. Um número e uma data são impressos na cultura da página, a
partir dos dados de formato que o próprio .NET guarda. E mais do C# que uma página roda no browser
responde o que o .NET responde: uma classe, um record e uma struct são construídos e copiados como
o C# os constrói e copia, uma classe aninhada e uma classe de exceção do app atravessam, e uma
lista, um set, um indexador e um argumento nulo respondem como os do .NET.

### `Drawing.Width` é um `SizeValue`

```csharp
float w = drawing.Width;          // não compila mais
float w = drawing.Width.Value;    // a largura em dp; confira Width.Kind para um fill
```

A largura de um desenho agora pode ser um fill. `drawing.Height` é a altura que você deu, 0 quando o
aspecto da arte a decide, e `drawing.HeightAt(width)` responde a altura numa largura. A construção não
muda: `new Drawing(art, 240)` converte.

### Um filho que preenche, ancorado de um lado, preenche até o outro, no Photon também

Um filho `Positioned` que preenche um eixo e está ancorado de um lado de uma pilha de tamanho
conhecido agora preenche dessa borda até a oposta no Photon, como a web sempre desenhou (`left: 100px;
right: 0`): numa pilha de 400dp, `Start = 100` com uma caixa `SizeValue.Fill` dá uma caixa de 300 de
largura em x 100, onde o Photon a punha com 400 e a deixava transbordar. Nada a mudar, a não ser que um
layout nativo dependesse do transbordo.

### O `ServerActionHub` deixou de existir

```csharp
public sealed class Notifier(IHubContext<ServerActionHub> hub)     // não compila mais
public sealed class Notifier(IServerEventPublisher events)
```

O hub, a sua rota `/_equantic/hub` e a chamada `AddSignalR()` que o `AddUI` fazia deixaram de
existir. Aquilo para que se recorria ao hub agora é uma capacidade: declare um `ServerTopic<T>`,
diga quem pode ouvi-lo em `UseServerEvents`, e publique com
`await events.PublishAsync(topic, payload)` ([Eventos do servidor](ServerEvents-pt-BR)). Um app que
mapeia hubs SignalR próprios chama `builder.Services.AddSignalR()` ele mesmo.

### Uma Server Action recusa um pedido de outra origem

Não é erro de compilação: é um `403 Forbidden` onde a action rodava. Uma página servida de outro
domínio que não o das suas actions lista essa origem, no `Program.cs` ou em
`EQuantic:ServerActions:AllowedOrigins` no `appsettings.json`:

```csharp
builder.Services.AddUI(options => options.AllowServerActionOrigins("https://admin.example.com"));
```

O host do próprio app é o `Host` do pedido, então um app atrás de um proxy que o reescreve chama
`app.UseForwardedHeaders()` com os proxies em que confia, ou lista a sua origem pública. Um proxy
que só termina o TLS não precisa de configuração, porque o esquema não é comparado. Um pedido sem
`Origin` e sem `Sec-Fetch-Site` não é de um browser, e roda como antes
([Segurança](Security-pt-BR)).

### Um `[Authorize]` na classe protege a página também

```csharp
[Page("/orders")]
[Authorize]                 // protegia as Server Actions da página, e agora protege a página também
public sealed class OrdersPage : StatefulComponent { … }
```

Um visitante anônimo é desafiado pelo esquema padrão do app onde a página era renderizada, e um
autenticado sem a política recebe 403. Uma página que continua pública com as actions protegidas
leva o atributo em cada action ([Segurança](Security-pt-BR)).

### `EQ1009`: dois construtores que recebem o mesmo número de argumentos

```csharp
public sealed class Coded
{
    public Coded(int code) { … }
    public Coded(string text) { … }       // EQ1009
}
```

Uma classe JavaScript tem um construtor, então um gêmeo tem um ramo por construtor C#, escolhido
por quantos argumentos chegaram, e dois que recebem a mesma contagem não se distinguem. Até aqui o
gêmeo guardava um construtor, e um `new` que queria outro rodava esse. Dê a um deles uma contagem de
argumentos própria, ou diga o mesmo com uma factory estática:
`static Coded FromText(string text) => new(text.Length)`. Vale para toda classe, record e struct
que chega ao browser. O construtor de cópia de um record não conta, nem o
`(SerializationInfo, StreamingContext)` que o template de exceção do Visual Studio escreve.

### Mais formas que param o build

Formas que compilavam e depois respondiam errado no browser, ou falhavam lá, agora param o build:

- `EQ2014`: uma exceção construída ou testada onde um argumento de tipo que ela carrega é um
  parâmetro de tipo (`new Failed<T>()` num método genérico, `catch (Failed<T>)`, uma classe de
  exceção declarada dentro de uma classe genérica). Construa e teste a exceção onde os seus
  argumentos de tipo são concretos.
- `EQ2010`: um método de extensão de uma classe `[ServerOnly]` chamado num valor que atravessa
  (`curve.Ease(t)` é `CurveEvaluator.Ease(curve, t)`), e um tipo declarado dentro de uma classe
  `[ServerOnly]` ou de um atributo, seja como for que a página o nomeie.
- `EQ2007`: um comparador que muda a igualdade entregue a `ToDictionary`, `ToLookup`, `GroupBy` ou
  `Distinct`. Tire-o, ou normalize as chaves na entrada. Um que pede o padrão passa.
- `EQ2004`: um `System.Range` guardado numa variável ou entregue a um indexador que recebe o
  próprio `Range`, um method group sobre uma extensão do .NET (`list.Any`), e o `GetEnumerator()`
  de uma coleção do .NET devolvido pelo seu (devolva os itens com `yield`).
- `EQ1007`: um segundo indexador num tipo, um membro em `Item` ou `SetItem` ao lado de um, e um tipo
  que implementa `IEnumerable<T>` sobre dois tipos.
- Uma classe de exceção do app é transpilada como qualquer classe, então um `catch` tipado a
  encontra e os seus membros respondem no browser. Uma cujos membros alcançam o que o browser não
  roda falha o build com o diagnóstico desse membro: marque a classe com `[ServerOnly]`.

E formas que falhavam o build agora passam: um dicionário construído com `StringComparer.Ordinal`
(a regressão da `.60`), uma chamada, um elemento ou uma propriedade à frente de `?.`, um membro do
.NET alcançado sem qualificação por `using static` onde a forma qualificada traduz, e um número
escrito como texto sem cultura nomeada (o `EQ2110` agora trata só de ler um, e o `EQ2109` foi
aposentado).

### Um provedor de completion recebe um contexto e responde uma lista

```csharp
Task<IReadOnlyList<CodeCompletionItem>> CompleteAsync(
    CodeDocument document, CodePosition position, CancellationToken cancellation)   // não compila mais

Task<CodeCompletionList> CompleteAsync(
    CodeDocument document, CodePosition position, CodeCompletionContext context, CancellationToken cancellation)
```

Embrulhe os itens: `new CodeCompletionList(items)`. O contexto diz o que perguntou (`Trigger`, e o
`Character` que abriu a lista) e em qual `Language`, e uma lista marcada `IsIncomplete` é
perguntada de novo sempre que a palavra muda. Uma linguagem derivada de `CurlyBraceLanguage`
renomeia o seu override de `Keywords` para `ReservedWords`: `Keywords` agora é pública, as palavras
reservadas, os tipos embutidos e as constantes numa lista só, que um completion oferece
([Editor de código](CodeEditor-pt-BR)).

### O otimizador de imagens recebe os formatos que codifica

```csharp
options.UseImageOptimization(images => images.Formats = ["image/avif", "image/webp"]);   // para o app na inicialização
options.UseImageOptimization(images => images.Formats = ["image/webp"]);
```

`Formats` recebe `image/webp`, `image/png` e `image/jpeg`, os formatos que um codificador daqui
escreve. O AVIF nunca foi um deles: listado primeiro, era negociado com todo browser que o aceita e
respondido com JPEG. O otimizador agora roda em SkiaSharp, com os nativos dentro do pacote: uma
fonte `.tiff` é recusada, um GIF ou WebP animado é servido como está, e uma fonte acima de
`MaxSourceSize` é recusada seja quem for que a entregue. `new ImageOptimizer()` e
`new BlurPlaceholderGenerator()` recebem as `ImageOptimizationOptions`: resolva os dois pelos
serviços, onde o `UseImageOptimization` os registra ([Imagem](Image-pt-BR)).

### Uma região de toque do Photon diz onde o controle é desenhado

```csharp
var (bounds, node, path) = hit;             // não compila mais
var (bounds, drawn, node, path) = hit;
```

Para um teste que lê o que o `PhotonRealizer.Realize` devolve. O `HitRegion` ganha `Drawn`, a
caixa do próprio controle sem a folga que aumenta o seu alvo, depois de `Bounds`, no construtor
também. `TextRegion`, `SheetRegion` e `CodeRegion` ganham membros no fim (`Visible`, e `Offered`
numa região de código), então uma desconstrução posicional de uma os nomeia, e a construção
compila como antes.

### Um peso de flex é recusado onde é escrito

```csharp
Spacer(flex: 0)      // lança ArgumentOutOfRangeException: o peso de um spacer é 1 ou mais
Gap(12)              // o espaço rígido
```

Não é erro de compilação. Um `Flexible` de peso zero não leva parte da sobra e mantém a sua base,
ou o tamanho do seu conteúdo, onde o construtor elevava um zero a 1 e o item crescia. Um peso, uma
base ou um shrink negativo lança onde é escrito, no servidor e no browser.

### O que se desenha diferente

Não é erro de compilação, e não há nada a mudar, a não ser que um layout se apoiasse no desenho
antigo:

- Na web um `Text` é um bloco onde quer que esteja, com uma caixa de linha própria, e ocupa a
  largura que o pai dá. Como span inline numa pílula com padding, um rótulo 10/15 tinha 26,5px de
  altura onde as suas partes somam 21.
- No Photon um `Text` ocupa a largura que o pai decide (um `Box` com largura, um `Row` ou um
  `Column` que o estica), então uma linha centralizada fica centralizada nessa largura, como na
  web. Um rótulo que deve abraçar o texto fica num `Row`, ou nomeia a sua largura.
- `BoxStyle.Focus` é o foco do controle em que a caixa está, nos dois alvos. Na web não casava com
  nada, porque uma caixa nunca recebe foco, e o Photon nunca o desenhava.
- O `ScrolledStyle` de um cabeçalho fixado aplica todos os membros em todos os alvos, um
  `Elevation` incluído.
- No Photon um toque dentro da caixa do próprio controle é desse controle, antes da folga de
  qualquer vizinho, e uma caixa transformada recebe o ponteiro onde é desenhada.
- Um `Checkbox` ou um `Radio` sem rótulo recebe um ponteiro em 24dp, onde o seu alvo era a própria
  caixa de 20dp.

### O browser responde como o .NET

Não é erro de compilação. O código que se apoiava na resposta do JavaScript recebe a do .NET:

- Um número e uma data são impressos na cultura em que a página foi renderizada, a partir do
  `NumberFormatInfo` e do `DateTimeFormatInfo` do próprio .NET, onde o `Intl` os montava pelas suas
  tabelas. Uma página sem cultura instalada formata na cultura invariante, nunca no locale do
  browser.
- Um `DateTime` carrega o seu `Kind`: `Now` é local e a hora local é o fuso do browser,
  `DateTimeOffset.Now` carrega o offset do browser, um valor UTC atravessa o fio com o seu `Z`, e
  um componente fora do intervalo lança como o construtor do .NET.
- Uma leitura null-conditional é `null` onde o seu valor é usado, nunca o `undefined` do
  JavaScript.
- Um null entregue à sequência de um operador LINQ, a `new Guid(text)` ou ao `Register` de um token
  é pego por `catch (ArgumentNullException e)`, e `e.ParamName` é o do .NET. `CompareTo(null)`
  responde 1.
- Uma lista e um array ordenam pela ordenação do .NET, instável como a do .NET, `BinarySearch`
  responde o complemento do ponto de inserção numa falta, `IndexOf`, `Contains` e `Remove` comparam
  pela igualdade do tipo do elemento (um NaN encontra um NaN, um record encontra o seu igual), e
  `List<int> copy = new(source)` é uma cópia, onde era uma lista vazia.
- Um `HashSet<T>` é a classe do runtime, pela igualdade do tipo do elemento, e um elemento
  acrescentado enquanto um `foreach` o percorre lança `InvalidOperationException`.
- O `IndexOf` e o `LastIndexOf` de um char com um início e uma contagem buscam nesse intervalo, e
  um fora da string lança `ArgumentOutOfRangeException`.
- `strip[1..3]` sobre um tipo do app chama `Slice(1, 2)`, como o C#, onde chamava o `slice(1, 3)`
  do gêmeo.
- A `Message` de uma exceção do framework é o texto que o .NET escreve, um construtor sem mensagem
  incluído.
- Um record, uma struct e uma tupla comparam cada membro pelo comparador padrão do seu tipo, como o
  .NET: um array ou um `List<int>` guardado num deles compara por referência.
- Um record genérico só é igual a um valor do seu próprio tipo fechado: `new Box<int>(1)` deixa de
  ser igual a `new Box<double>(1)`.
- `with` copia um record pelo seu próprio construtor de cópia quando ele declara um, e uma struct
  mutável ou uma tupla de valor é copiada onde o C# a copia, então uma escrita numa cópia deixa de
  aparecer na outra.
- O gêmeo de uma classe roda o construtor que o `new` nomeia, com os seus inicializadores na ordem
  de declaração e os argumentos do seu `: base(…)`, onde guardava o construtor mais largo e chamava
  o da base sem nenhum.
- Um método declarado com `new` e chamado pelo tipo da base alcança o método da base.
- Um dicionário chega ao browser enumerando na ordem em que o servidor o guardava (`3, 1` onde
  chegava como `1, 3`). No fio do SDK ele são os seus pares `[chave, valor]`, então um cliente fora
  do SDK que chama uma Server Action à mão lê e envia um dicionário como `[[chave, valor], …]`.
- Uma `Queue`, uma `Stack`, uma `LinkedList` e um `SortedSet` atravessam como arrays na ordem em
  que cada um enumera, então um enviado a uma Server Action chega como a coleção.
- Uma página responde `HEAD` como responde `GET`, onde um `HEAD` caía no fallback e respondia 404.
- JavaScript escrito à mão que lê um valor transpilado encontra a sua forma C#: uma classe
  declarada dentro de outra é um módulo próprio chamado `Owner$Inner`, e um `HashSet` é o set do
  runtime.

---

## Para 0.2.0-preview.60

**O que ficou mais simples.** Os dados de servidor de uma página chegam ao browser sozinhos: um
campo, uma auto-property e um parâmetro capturado de um construtor primário hidratam, e um serviço
que a página só lê atravessa como aquilo que ela lê, nunca inteiro. Um hover pode mover uma caixa e
mudar a sua sombra, na web e no Photon. O título de uma rota chega à aba do browser, e duas páginas
com o mesmo nome servem cada uma a sua rota. No Photon um leitor de tela ouve um radio, uma aba, um
item de menu, uma opção e um destino de navegação como o que eles são, onde cada um era um botão. E
mais do C# que uma página roda no browser responde o que o .NET responde: a ordem e o `Add` de um
dicionário, o LINQ sobre qualquer sequência, os chars de uma string, o texto e os casts de um enum,
um `catch` pelo seu tipo e pelo seu filtro, o `GetHashCode`, o texto de um Guid, uma data impressa
pelo seu especificador, uma busca numa string pela sua comparação, e uma constante no seu próprio
tipo. Um breakpoint dentro de uma lambda, de um inicializador ou de um corpo com parâmetro `out`
para na sua própria linha.

### O `IServerRenderingService` recebe o `Type` da página

```csharp
await rendering.RenderPageAsync("HomePage", context);          // deixa de compilar
await rendering.RenderPageAsync(typeof(HomePage), context);
```

O `PreparePageAsync` e o `IsSsrEnabled` mudam da mesma forma. O servidor guarda uma página pelo seu
tipo, por isso duas páginas com o mesmo nome em dois namespaces respondem cada uma na sua rota.

### O `StyleDiff` é uma classe

```csharp
var background = style.Hover!.Value.Background;   // deixa de compilar
var background = style.Hover!.Background;
```

`BoxStyle.Hover`, `BoxStyle.Focus` e `Pinned.ScrolledStyle` eram structs anuláveis e agora são
referências anuláveis, então `.HasValue` vira `is not null`. Construir um com
`new StyleDiff { … }` compila como antes.

### `EQ2114`: um serviço que o código de browser da página usa de um jeito que o build não segue

Uma página cujo código de browser usa um serviço que o contêiner lhe entrega, de um jeito que o
build não consegue seguir, falha o build com `EQ2114`, que nomeia a página, o valor e a expressão:
um método chamado nele, o valor convertido em texto, comparado, enumerado ou guardado numa coleção,
um membro que um tipo do .NET declara (o `Count` de uma lista), ou uma leitura enquanto a página é
construída. Até aqui o serviço inteiro ia para o HTML da página. Decida no servidor, no
`PrefetchAsync` ou num membro `[ServerOnly]`, e guarde o resultado num campo, ou chame uma
`[ServerAction]` quando o estado do browser é uma entrada.

A checagem de null num construtor é o caso comum:

```csharp
_options = options ?? throw new ArgumentNullException(nameof(options));   // EQ2114
_options = options;
```

O browser constrói a página sem o valor, então a checagem lançava ali, e o contêiner já se recusa a
construir uma página sem um serviço que ela exige.

### Uma busca por uma comparação de cultura falha o build

```csharp
name.Contains(term, StringComparison.CurrentCultureIgnoreCase)   // EQ1004
name.Contains(term, StringComparison.OrdinalIgnoreCase)
```

O mesmo vale para `StartsWith`, `EndsWith`, `IndexOf`, `LastIndexOf` e `Replace` com uma
comparação de cultura ou um `CultureInfo`. O browser não tem busca sensível à cultura, e a resposta
que dava era a ordinal. Uma comparação guardada numa variável passa no build, e uma de cultura lança
`NotSupportedException` quando a chamada roda. `Equals` e `string.Compare` por uma cultura comparam
strings inteiras e continuam funcionando.

Mais duas formas que compilavam e quebravam no browser agora param o build: um literal UTF-8
(`"ab"u8`, `EQ1004`), e um membro do .NET alcançado sem qualificação por um `using static` que não
tem tradução (`EQ2004`). Escreva o membro qualificado onde essa forma traduz, ou deixe-o no
servidor.

### Um dicionário construído com `StringComparer.Ordinal` falha o build

```csharp
Dictionary<string, Job> jobs = new(StringComparer.Ordinal) { ["a"] = a };   // EQ1004 na .60
Dictionary<string, Job> jobs = new() { ["a"] = a };
```

Uma regressão desta release ([#577](https://github.com/eQuantic/equantic-ui/issues/577)), corrigida
na próxima. Uma chave string compara de forma ordinal por padrão, no .NET e no browser, então tirar
o comparador não muda nada. Um comparador que muda a igualdade, como
`StringComparer.OrdinalIgnoreCase`, já era recusado e continua sendo, com `EQ2007`.

### O browser responde como o .NET

Não é erro de compilação. O código que se apoiava na resposta do JavaScript recebe a do .NET:

- O `Dictionary.Add` de uma chave que já existe lança `ArgumentException`, como no servidor.
  `d[key] = value` continua substituindo.
- Um dicionário enumera na ordem do .NET, a de inserção enquanto nada é removido
  (`d[3] = 30; d[1] = 10;` lista `3, 1` onde listava `1, 3`), e acrescentar uma chave enquanto um
  `foreach` o percorre lança `InvalidOperationException`.
- O `name` de uma exceção é o seu tipo .NET, então o console e um componente contido imprimem
  `InvalidOperationException: …` onde imprimiam `Error: …`.
- O `foreach` e o `ToCharArray` de uma string dão unidades de código UTF-16, então um emoji são
  dois chars.
- `o is int` sobre um `object` com `2.5` é falso.
- O `CompareTo(string)`, e uma coleção ordenada de strings montada no browser, ordenam pela cultura
  atual (`a, A, b, B`), onde ordenavam por unidade de código.
- `IndexOf` e `LastIndexOf` com um `StringComparison` checam um início e uma contagem como o .NET
  checa, e um que passa do fim lança `ArgumentOutOfRangeException`, onde o browser o limitava e
  respondia.
- Um Guid lido de texto fica em minúsculas, como o .NET o escreve.
- Um valor de enum que nenhum membro nomeia, enviado a uma Server Action, é recusado com um erro de
  JSON, onde era lido como o primeiro membro do enum.
- O título de uma rota, `[Page(Title = …)]` ou `MapPage<T>(route, title)`, dá título ao documento,
  onde o `SetTitle` do app sempre ganhava.
- Um set ou um dicionário que o browser responderia de outro jeito fica fora da página: um com
  comparador próprio, um ordenado em ordem ordinal, ou um que guarda uma classe cuja igualdade nada
  consegue ler. Decida no servidor e guarde o resultado.
- JavaScript escrito à mão que lê um valor transpilado encontra o seu tipo C#: um dicionário é a
  classe do runtime (`get`, `keys()`, `for...of`), uma constante `long` é um BigInt, e as chaves do
  payload de hidratação são os nomes que o gêmeo declara (`downloads`, não `Downloads`).

---

## Para 0.2.0-preview.59

**O que ficou mais simples.** O editor de código compara dois textos: o `CodeDiffer` acha o que
mudou, por linhas e por palavras, e a vista de diff mostra isso lado a lado ou em linha, sobre dois
textos ou sobre um arquivo de um patch. Um atalho pode responder só enquanto o foco está
dentro do seu componente, então dois do mesmo componente numa tela deixam de responder às mesmas
teclas. E mais do C# que uma página roda no browser responde o que o .NET responde: um
número impresso pelo seu especificador de formato, o `Add*` fracionário de uma data, um `bool` lido
de texto, o `List.Remove`, o valor inicial de um membro de record, os membros de interface
padrão de uma classe, e o escopo de uma variável que um padrão ou um `out` declara.

### Uma desconstrução posicional de `CodeGrid` ou de `ShortcutBinding` pede três variáveis

```csharp
var (origin, cell) = grid;              // deixa de compilar
var (origin, cell, _) = grid;           // o CodeGrid ganhou Rows
var (chord, onPressed, _) = binding;    // o ShortcutBinding ganhou Scope
```

Cada um ganhou um membro opcional no fim, por isso construir com dois argumentos compila como antes.

### A busca do editor de código responde dentro do editor

Não é erro de compilação. Cmd/Ctrl+F abre a busca de um `CodeEditor` só enquanto o teclado está
nesse editor. Em qualquer outro ponto da página abre a busca do próprio browser, onde antes o último
editor montado pegava as teclas onde quer que estivesse o foco.

### A paleta escura ficou mais clara

Não é erro de compilação. O `PhotonTheme`, o tema de onde os templates partem, recalculou as cores
escuras para que texto e controles passem no contraste APCA: o azul primário vai de `#5CA2E8` para
`#76BAFF`, o texto discreto de `#8B95A3` para `#ACB7C5`, e uma borda forte de `#3D4754` para
`#4C5664`, com as cores de perigo, sucesso e informação levantadas da mesma forma. Um app que fixa
screenshots do modo escuro vai vê-los mudar. Um app com um tema próprio, ou com o `MaterialTheme`,
não é afetado.

---

## Para 0.2.0-preview.58

**O que ficou mais simples.** O C# que uma página roda no browser responde o que o .NET responde: o
texto de um número nos dois sentidos, uma divisão por zero, os operadores de um nullable, a precisão
de um float, o default de um valor, uma chave ausente num dicionário. O editor de código ganha um motor próprio e recebe a
entrada do jeito que cada plataforma a entrega, e um app publicado deixa de levar o C# dentro dos
source maps.

### Os tipos do editor de código foram para `eQuantic.UI.Code`

```csharp
using eQuantic.UI.Primitives;   // CodeDocument, CodeEditorController, CSharpLanguage… não estão mais aqui
using eQuantic.UI.Code;         // acrescente este
```

Trinta e cinco tipos: o documento, o controlador, posições e intervalos, o realçador, o histórico e o
keymap, as linguagens e as interfaces de provedor. A assembly chega junto com
`eQuantic.UI.Components`, então o csproj não muda. `CodeSurface` recebe um `ICodeSurfaceModel` onde
recebia um `CodeEditorController`, o que só afeta um host que monta a superfície ele mesmo.

### `ListDetail` recebe builders

```csharp
ListDetail(list: Inbox(), detail: Message())               // não compila mais
ListDetail(list: () => Inbox(), detail: () => Message())
```

Cada forma constrói a sua própria cópia dos painéis, então nenhum é montado duas vezes.

### `StyleClass` e o resto de `eQuantic.UI.Web.Styling` não existem mais

`StyleClass`, `Spacing`, `Breakpoint` e `[CompileTimeEvaluate]`, junto com `StyleClass` e
`StyleClasses` em `HtmlElement` e `IComponent`. Um `StyleClass` acrescentava um nome de classe que
nenhuma folha de estilo definia, então nada do que ele fazia se perde: estilize um elemento da saída
de escape com `HtmlStyle` ou `ClassBuilder`.

### Treze ícones adotaram o nome do upstream

| era | é |
|---|---|
| `LucideIcons.Trash2` | `LucideIcons.Trash` |
| `LucideIcons.Building2` | `LucideIcons.BuildingComplex` |
| `LucideIcons.History` | `LucideIcons.RotateCcwClock` |
| `TablerIcons.BrandKakoTalk` | `TablerIcons.BrandKakaoTalk` |
| `TablerIcons.CurrencyRubel` | `TablerIcons.CurrencyRuble` |
| `TablerIcons.Foodsteps` | `TablerIcons.Footsteps` |
| `TablerIcons.GenderTrasvesti` | `TablerIcons.GenderTravesti` |
| `TablerIcons.Ikosaedr` | `TablerIcons.Icosahedron` |
| `TablerIcons.MoodConfuzed`, `MoodConfuzedFilled` | `TablerIcons.MoodConfused`, `MoodConfusedFilled` |
| `TablerIcons.SportBillard` | `TablerIcons.SportBilliard` |
| `TablerIcons.BrandAdobeAfterEffect` | `TablerIcons.BrandAdobeAfterEffects` |
| `TablerIcons.Physotherapist` | `TablerIcons.Physiotherapist` |

Cada um é o mesmo desenho. O próprio `LucideIcons.Trash` agora desenha o que o `Trash2` desenhava, o
cesto com duas linhas, e nenhum erro de compilação avisa.

### Um app publicado não escreve source maps

Não é erro de compilação. Um build Release não escreve nenhum e um publish nunca leva um. Um build
Debug os escreve com o C#, para o depurador do browser. Um relator de erros que envia os mapas ele
mesmo define `<EQuanticSourceMaps>external</EQuanticSourceMaps>`, que os escreve sem o C#. Até aqui
todo app publicado levava o C# dos seus componentes nos mapas, corpos de `[ServerAction]` incluídos.

### `equantic.css` não é mais escrito

Um app que ligava `/_equantic/equantic.css` pelo `ConfigureHtmlShell` remove o link: a folha gerada
já vai inline.

### O browser responde como o .NET, exceções incluídas

Não é erro de compilação, e é o que mais provavelmente aparece numa página rodando: código que se
apoiava na resposta do JavaScript recebe a do .NET.

- `int.Parse("12abc")` lança `FormatException` onde respondia 12, e um `TryParse` que falha deixa 0,
  não `NaN`.
- Uma divisão inteira ou um resto por zero lança `DivideByZeroException` onde a página mostrava
  `Infinity` ou `NaN`.
- `x += 1` num `int?` nulo continua nulo onde virava 1.
- Uma chave ausente num `SortedDictionary`, num `SortedList` ou num `Dictionary` com chave de valor
  lança `KeyNotFoundException`, e um `TryGetValue` que não acha escreve `default`.
- `true.ToString()` é `True`.
- `int x = default` é 0 e `new long[3]` guarda longs, onde eram `undefined` e números comuns, e um
  filtro escrito `o.Status != default(OrderStatus)` compara com o zero do enum, onde todo item
  passava.

---

## Para 0.2.0-preview.57

**O que ficou mais simples.** Um componente pode ser escrito sobre uma base sua, e um componente que
a página compõe pode carregar os próprios dados de servidor. As duas coisas eram prometidas e
nenhuma valia: a subclasse de uma base do app só levava o `Build` e morria no browser, e um
`IServerPrefetch` abaixo da página nunca era chamado. O runtime também passa a ter uma cópia
committed de cada módulo transpilado, em vez de duas.

### As declarações nativas foram para `eQuantic.UI.Native.Hosting`

```csharp
using eQuantic.UI.Primitives;       // PhotonEntitlements, AppCategory… não estão mais aqui
using eQuantic.UI.Native.Hosting;   // acrescente este
```

`PhotonCapabilityAttribute`, `PhotonEntitlementAttribute`, `PhotonEntitlements`,
`PhotonBundleKeyAttribute`, `PhotonBundleValueKind` e `AppCategory`. Um app Photon já referencia a
assembly de hosting — é de lá que vem o `CreateApp` —, então é um `using` só. Um app web nunca
conseguiria usá-los de verdade e não é afetado.

### `RangeValue` carrega só números

```csharp
Progress(child, value: new RangeValue(0.45f, 0, 1) { Text = "Estimando" })   // não compila mais
Progress(child, value: new RangeValue(0.45f, 0, 1), valueText: "Estimando")
```

As palavras foram para o nó — `Progress.ValueText` e `Adjustable.ValueText` —, porque uma barra
indeterminada não tem número e perdia as palavras junto com ele. **Vindo da .55**, é a segunda
mudança no tipo: a `.56` renomeou `AdjustableValue` para `RangeValue`, e a `.57` tira o `Text` dele.

### `SemanticNode` se desconstrói em treze partes

```csharp
var (role, path, bounds, label, value, disabled, isChecked, expanded,
     current, selected, heading, live) = node;          // não compila mais
var (role, path, bounds, label, value, disabled, isChecked, expanded,
     current, selected, heading, live, range) = node;
```

Construir não muda: `Range` é um parâmetro com valor padrão.

### `ImageOptimizationState` não existe mais

Ele era escrito pelo `UseImageOptimization` e lido por nada. Leia `ImageOptimizationOptions` do DI
em vez disso, que é o que o endpoint `/_equantic/image` faz a cada requisição.

### Quatro overloads viraram um cada, e a maioria das chamadas continua compilando

- `UI.Glyph(glyph)` vira `UI.Icon(glyph)`. `UI.Icon` e `new Icon` recebem um `IconGlyph`, com uma
  conversão implícita a partir de `Icons`, então `UI.Icon(Icons.Check)` fica igual.
- `EmailRenderer.Render(component, theme)` liga na forma de `VisualNode`, que um componente já é,
  com os mesmos parâmetros.
- `WebRealizer.Lower(node, theme, scale, styles)` é um método só, com `StyleSink? styles = null`.
- `CodeWriter.BeginScope(line, opener, closer)` saiu; a forma de abertura e fechamento fica.

### `EQ2012`: um `[ServerAction]` num componente abstrato

```csharp
public abstract class CardBase : StatelessComponent
{
    [ServerAction] public Task<string> Load() => …;   // EQ2012
}
```

O servidor registra uma ação sob o nome do componente CONCRETO, então um stub na base invocava um id
que nada servia. Declare a ação no componente concreto.

### Um `IServerPrefetch` composto agora roda

Não é erro de compilação, mas muda o que acontece: um componente que implementa `IServerPrefetch`
abaixo da página era pulado, e agora o `PrefetchAsync` dele roda e os campos chegam ao payload de
hidratação. Um componente que implementava esperando que nada acontecesse vai descobrir que algo
acontece.

---

## Para 0.2.0-preview.56

**O que ficou mais simples.** Nenhum membro sobrevive para manter viva uma forma antiga. O
`TypeStyle` e o `SemanticNode` carregavam um construtor e um `Deconstruct` acrescentados para que um
assembly compilado contra um pacote mais velho ainda ligasse, e os dois saíram junto com o parágrafo
que os explicava. Uma extensão sobre o vocabulário agora é transpilada como qualquer outra, então
`node.Centered()` vira `VisualNodeExtensions.centered(node)`, e os dois espelhos mais a costura que
aquela exceção exigia foram junto. Isso também fecha um buraco que nenhum autor em C# conseguia ver:
um parâmetro de componente com o nome de um membro do runtime sobrescrevia esse membro e derrubava a
página no browser com `centered is not a function`.

### O `AdjustableValue` virou `RangeValue`

```csharp
Value = new AdjustableValue(now, min, max)   // não compila mais
Value = new RangeValue(now, min, max)
```

Os mesmos três números e o mesmo `Text` opcional. O nome mudou porque um segundo nó passou a carregar
o trio: o `Progress.Value` também é um `RangeValue`, e uma barra de progresso não é ajustável.

### O `WebFrame` recebe o conteúdo como um valor só

```csharp
new WebFrame { Source = "https://example.com", Title = "Docs" }   // não compila mais
new WebFrame { Document = "<p>hello</p>" }                        // não compila mais
WebFrame(WebContent.Url("https://example.com"), "Docs")
WebFrame(WebContent.Document("<p>hello</p>"), "Note")
```

Um frame mostra uma URL ou marcação embutida, nunca as duas, e duas propriedades `init` não conseguiam
dizer isso. O título é argumento do construtor pela razão de ele existir: um frame que ninguém
consegue nomear é um que o leitor de tela não consegue anunciar.

### O `Navigable` recebe o manipulador primeiro

```csharp
new Navigable(rows, onMove)   // não compila mais
new Navigable(onMove, rows)
```

Os filhos vão por último, como em todo contêiner do vocabulário.

### As factories de gráficos espelham os seus records

```csharp
ChartSeries(name: "2026", values: [15, 21])   // não compila mais
ChartSeries(Name: "2026", Values: [15, 21])
```

Os parâmetros de um record posicional SÃO as propriedades dele, então `new ChartSeries(Name: …)` e a
factory passam a ter uma grafia só entre as duas. Só quebra quem usa argumento NOMEADO, e o
`CategoryAxis` e o `ValueAxis` mudaram do mesmo jeito.

### O `TypeStyle` e o `SemanticNode` se desmontam na forma real

```csharp
var (size, line, weight, tracking, maxScale, mono, italic) = style;            // não compila mais
var (size, line, weight, tracking, maxScale, mono, italic, family) = style;
```

Os dois carregavam um `Deconstruct` mais curto (e o `TypeStyle` um construtor a condizer) para que
código compilado contra um pacote mais velho ainda ligasse. Construir não muda, porque os parâmetros
novos têm valor padrão. Só a desmontagem muda, e o compilador diz a aridade que ele quer.

### O `LinkRegion` e o `RealizeResult` carregam mais

```csharp
var (bounds, destination) = region;          // não compila mais
var (bounds, destination, path) = region;
```

Uma região de link agora sabe o caminho de layout de onde veio, e é isso que permite chegar nela pelo
Tab e ativá-la no Photon. Só afeta um host que leia as regiões realizadas, e o construtor do
`RealizeResult` cresceu pela mesma passada.

## Para 0.2.0-preview.55

**O que ficou mais simples.** Todo despacho sobre o vocabulário agora é um visitor: o motor de
layout, a passada de pintura do Photon, o realizador web, o DOM do servidor, a passada de semântica
e as duas alternativas do email. Um nó que um realizador esqueceu vira erro de compilação em vez de
cair num braço `default`, e foi assim que `Navigable` e `WebFrame` apareceram, medidos em silêncio
como uma caixa de tamanho zero. Os vinte wrappers que envolvem um único filho compartilham uma base,
`SingleChildNode`, onde antes quatro listas mantidas à mão discordavam em oito lugares. Isso aparece
numa tela nativa: um `Text` dentro de um `Pressable`, um `Link` ou um `Hoverable`, numa `Row`
estreita demais para ele, agora trunca como um `Text` solto em vez de passar 128dp da borda da
linha. E um slider diz o valor que tem, na web e para o VoiceOver e o TalkBack.

### `ButtonStyles` saiu

Era só uma visão sobre o `Sizing`, e a escada agora é a única declaração das métricas de um
controle. Cada campo de `Metrics(size, density)` já era produzido pelo degrau que ele agora nomeia,
então nenhum número muda:

```csharp
ButtonStyles.MinWidth                          // → Sizing.ButtonMinWidth
ButtonStyles.Metrics(size, density).Height     // → Sizing.Height(size, density)
ButtonStyles.Metrics(size, density).PadX       // → Sizing.PaddingX(size, density)
ButtonStyles.Metrics(size, density).Gap        // → Sizing.Gap(size)
ButtonStyles.Metrics(size, density).LabelSize  // → Sizing.LabelSize(size, density)
ButtonStyles.Metrics(size, density).IconSize   // → Sizing.Icon(size)
ButtonStyles.Metrics(size, density).Radius     // → Sizing.Radius(size)
ButtonStyles.Metrics(size, density).Hit        // → Sizing.HitTarget(size, density)
```

### `FlexNode` é só do host

```csharp
FlexNode container = row;      // EQ2010 num componente
```

O runtime nunca exportou um gêmeo do `FlexNode`, então um componente cliente que o nomeava
compilava e depois morria na hidratação com "does not provide an export named". Agora o eqc avisa no
ponto da chamada. Nomeie o nó concreto, `Row` ou `Column`. `Row(...).With(child)` continua
compilando, porque a cerca pergunta por onde o membro foi alcançado. O código do servidor e a track
nativa não mudam.

### EQ2111 quando uma busca de serviço não tem por onde chavear

Uma chamada `GetService` sem argumento de tipo e sem argumento emitia `getService()`, que o runtime
não consegue responder, porque o registro dele é indexado pelo NOME da interface. Nada avisava.
Agora é EQ2111, o mesmo erro que o outro caminho até essa situação já dava. Se o seu build parar
aqui, essa chamada já não devolvia nada no browser na `.54`: passe o tipo.

### Um `Adjustable` sem valor se anuncia como `group`

O ARIA exige que `role="slider"` traga `aria-valuenow`, e todo slider que o SDK entregou trazia o
papel sem o valor. Agora o papel é derivado do valor. Um `Adjustable` no papel padrão é um slider
quando tem um `Value` e um `group` quando não tem, que é o que um contêiner focável ajustado pelas
setas é. Um valor em `Tablist` ou `Radiogroup`, papéis que não carregam valor, não é emitido.

```csharp
Adjustable(track, onAdjust, value: new AdjustableValue(now, 0, 1000) { Text = "R$ 400" });
Slider(budget, onBudget, valueText: "R$ 400");
```

O `Slider` do SDK já entrega o valor a partir do qual o thumb é desenhado, e `valueText` troca o
número por palavras, porque só o app sabe o que os números dele significam.

## Para 0.2.0-preview.54

**O que ficou mais simples.** A geometria tem uma casa só. `Rect`, `Point` e `Size` eram declarados
no motor nativo e copiados quatro vezes para chegar aos sítios que precisavam deles; agora vivem em
`eQuantic.UI.Primitives`, ao lado do resto do vocabulário, portanto um componente, um gráfico e um
realizador nomeiam o mesmo tipo. Um pintor recebe essa caixa em vez de quatro floats soltos. E a
hierarquia de nós é fechada, o que significa que um realizador a quem falta um caso é um erro de
compilação em vez de um nó que silenciosamente não desenha.

**Primeiro uma correção à `.53`, porque saiu errada.** A entrada da `.53` dizia que um rótulo nativo
truncado "agora acaba em `…`". A marca estava certa e o SÍTIO não: passámos ao CoreText a constante
`2` a acreditar que significava truncar-no-fim, e `2` é `kCTLineTruncationMiddle`. Ou seja, no macOS
a `.53` cortava os rótulos ao MEIO — "Documentos e Definições" ficava "Docum…nições". A `.54` põe as
reticências no fim, onde a entrada sempre afirmou que estavam. Encontrado por um consumidor, não por
nós.

### A geometria mudou para Primitives

`Rect`, `Point`, `Size`, `RRect` e `Matrix2D` mudaram de `eQuantic.UI.Native.Engine` para
`eQuantic.UI.Primitives`. Recompilar a partir do source é a migração toda — os dois assemblies saem
no mesmo SDK e na mesma versão — e só um consumidor que segure uma referência compilada é que
religa. Sem type forwarders: em preview uma quebra é de graça, e um forwarder é um segundo nome para
o tipo de que acabámos de remover quatro cópias.

A mesma mudança, pela mesma razão, para `SemanticRole`, `SemanticCheck` e `SemanticNode`, que saem
de `eQuantic.UI.Native.Components`.

### Os operadores do `Point` são só-do-host, e o `RRect` e o `Matrix2D` também

```csharp
var meio = a + b;            // EQ2010 num componente
```

O JavaScript não sobrecarrega operadores, portanto `a + b` em dois `Point` emitia o `+` do próprio
JavaScript e concatenava dois objetos em `"[object Object][object Object]"`; `a * 2` dava `NaN`.
Fazia isto **em silêncio**, que é a razão de agora ser um erro de compilação em vez de uma página a
mostrar o número errado. No servidor e na track nativa funcionam como antes. Num componente, escreva
a aritmética:

```csharp
var meio = new Point(a.X + b.X, a.Y + b.Y);
```

`RRect` e `Matrix2D` estão cercados inteiros — são o que um rasterizador consome, e uma página que
nomeasse `Matrix2D` estava a emitir um import para um símbolo que o runtime não exporta.

### O `ICanvasPainter` recebe uma caixa e um ponto

```csharp
void FillRect(Rect box, ColorToken color, float cornerRadius = 0);
void FillCircle(Point center, float radius, ColorToken color);
void Line(Point from, Point to, ColorToken color, float strokeWidth);
Size Size { get; }
```

Só quem escreveu um pintor PRÓPRIO é que muda alguma coisa. Código que desenha no pintor que nós
entregamos fica igual. Os quatro floats eram sempre os quatro que um `Rect` é, soletrados em cada
chamada.

### A superfície de rotas do runtime

`routeData()` e o tipo `RouteData` desapareceram. `RouteValues.from(params, query)` e `RouteValues`
substituem-nos, e o `getCurrentRoute()` continua a existir e responde um `RouteValues` — um rename e
um import. Dois comportamentos mudaram com isso:

- `param` e `query` respondem `null` onde o TypeScript respondia `undefined`, porque o `Param` do C#
  devolve `string?`. O `??` não é afetado; uma comparação `=== undefined` é.
- Uma chave de query repetida responde o PRIMEIRO valor dos dois lados. `?tag=a&tag=b` chegava a uma
  página como `"a,b"` vindo do servidor e `"a"` no browser; agora ambos dizem `"a"`.

### A superfície de serviços do `RenderContext` é um método só

Foram-se cinco membros, não um: `ServiceProvider`, `SetGlobalServiceProvider`,
`SetScopedServiceProvider`, `RegisterService<T>` e `TryGetService<T>`. Fica o `GetService<T>()`, e
devolve `T?` onde devolvia `T`.

```csharp
context.RegisterService(new Clock());        // desapareceu — registe no container da própria app
var clock = context.TryGetService<IClock>(); // desapareceu
var clock = context.GetService<IClock>();    // agora T?, portanto a verificação de nulo é sua
```

O `TryGetService` nunca teve gémeo nenhum — o transpilador emitia `context.tryGetService(...)`, um
método que o runtime nunca teve, portanto qualquer componente que o chamasse já estava partido no
browser.

### O parâmetro do `Navigator.Go` é `destination`

```csharp
Navigator.Go(href: "/relatorios");   // deixa de compilar
Navigator.Go("/relatorios");         // continua bem
Navigator.Go(destination: "/relatorios");
```

Uma chamada posicional fica intacta. Só quebra com argumento NOMEADO, que é o tipo de quebra que o
compilador reporta com clareza e que ninguém espera encontrar nas notas de versão.

### O `BarRect` leva um `Rect`

```csharp
public sealed record BarRect(int Category, int Series, Rect Box, bool Negative, bool DataEnd);
```

Eram oito parâmetros posicionais com `X`, `Y`, `Width` e `Height` soletrados. O construtor gerado, o
`Deconstruct` e essas quatro propriedades foram com a mudança: leia `bar.Box.X` em vez de `bar.X`, e
construa com um `Rect`. Só afeta código que lê diretamente a geometria resolvida do gráfico — o
`BarChart` em si fica intacto.

## Para 0.2.0-preview.53

**O que ficou mais simples.** Uma face de código de marca funciona para o tema que a tem — o
`IAppTheme.MonoFamily` saiu na `.51` e era inerte precisamente para os temas para que foi feito, por
isso se nomeava a face em cada chamada para contornar isso, pode parar. Um link de marcador aterra no
mesmo sítio a frio e a quente. Uma folha de cálculo existe no HTML do servidor. E o motor de layout
nativo deixou de ter estado mutável, o que não muda nada do que você escreve e muda bastante do que
quem o lê tem de segurar na cabeça.

**Nada quebra.** Nenhuma API se mexeu, nada foi renomeado, e a única mudança de código é dentro do
track de layout nativo, cujo único chamador é o próprio SDK.

### A face de um papel é um valor por omissão, não uma escolha

O `MonoFamily` não fazia nada para a forma normal de marcar tipografia:

```csharp
public TypeStyle Type(TypeRole role) => Base.Type(role) with { Family = "IBM Plex Sans" };
```

Todos os papéis nomeiam uma face, portanto a face de código do tema encontrava sempre a `Family` já
preenchida e afastava-se, pela regra de que um estilo que NOMEIA uma família fica com ela. Só que
nada naquela família tinha sido escolhido para aquele texto — veio do PAPEL. Logo a feature
funcionava para um tema que deixa a `Family` nula e era inerte para um que não deixa, que é ao
contrário.

**O que muda para si:** se nomeou a face de código em cada chamada para contornar isto, essas linhas
ficam redundantes, não erradas.

### Um carregamento a frio com fragmento aterra onde um quente aterra

A `.52` corrigiu isto e a correção não funcionou. A medição que o explica vale a pena guardar:

```
frio,  loadEventEnd 1310 ms  →  certo
quente, loadEventEnd   36 ms  →  errado
```

**Quanto mais rápida a página, mais fiável a falha.** A correção da `.52` gastava a única
oportunidade no `load`, e o `load` pode disparar ANTES de o browser fazer o salto do fragmento. Um
visitante que volta é quase toda a gente, e estava sempre na coluna partida.

Agora vigia frames, com limite de orçamento depois de o documento completar e um relógio de parede
faça a página o que fizer — e reforma-se quando o leitor navega, para não o seguir para outra
página.

**Nada a mudar no seu código.** Um empurrão de scroll que tenha acrescentado para contornar isto
fica redundante.

### Uma folha de cálculo existe no HTML do servidor

O `SheetSurface` não tinha braço no realizador web, portanto o SSR escrevia um `<span>` vazio onde o
browser desenha uma grelha. Desde o dia em que saiu: um crawler nunca via os dados, um leitor sem
scripts via um buraco. O servidor escreve agora a grelha, o filho, o `role="grid"`, o nome e um
`tabindex`.

O `CodeSurface` fica deliberadamente de fora por agora — o cliente acrescenta um caret a cada editor,
portanto uma árvore de servidor só com o filho fica com um elemento a menos do que a hidratação
espera, e essa forma é uma decisão ainda por tomar.

### Uma linha cortada acaba de uma só maneira

O `ITextMeasurer` promete reticências desde que foi escrito, e uma linha cortada acabava de quatro
maneiras diferentes. O CoreText passa a truncar no próprio layout, portanto a largura reportada
inclui a marca e os glifos desenhados são essa mesma linha.

**Como encontrar:** uma etiqueta truncada no macOS acaba em `…` e mede um pouco mais que antes,
porque uma truncagem vai até ao caráter onde uma quebra pára na última palavra inteira. Se guarda
goldens de píxeis próprios sobre texto nativo truncado, eles mexem-se uma vez. O DirectWrite continua
a cortar sem marca.

> **Correção, e é a `0.2.0-preview.53` que está errada.** Essa versão corta o MEIO de uma etiqueta
> truncada no macOS — `Replace hardco…with IAppTheme` — e não o fim. Passámos a constante de
> truncagem do CoreText `2` com um comentário a chamar-lhe `kCTLineTruncationEnd`, e o `CTLine.h`
> diz que 2 é `kCTLineTruncationMiddle`. Portanto a marca lá está, no sítio errado, e o realizador
> web ao lado corta no fim como o design system pede. Corrigido depois da `.53`, com a afirmação que
> faltava: duas strings com a mesma cabeça têm de cortar à mesma largura. Só o texto nativo é
> afetado — a web sempre esteve certa.

### `LayoutConstraints`, se hospeda o motor de layout

Só layout nativo. O `LayoutContext` deixou de carregar `IndeterminateWidth`, `IndeterminateHeight`,
`StretchWidth` e `StretchHeight` — são factos sobre o que um pai ofereceu a um filho, portanto viajam
na constraint do filho. O `LayoutEngine.Layout` ganhou um `rootStretch` opcional.

Neutro em comportamento e medido assim: os goldens de píxeis intactos e a alocação oito bytes por
frame MAIS BAIXA nos dois caminhos, porque o objeto de contexto tem menos quatro campos.

## Para 0.2.0-preview.52

**O que ficou mais simples.** Uma coisa que pode deixar de contornar: um link de marcador aterra no
mesmo sítio quer o leitor o tenha seguido dentro da sua app, quer o tenha colado num separador novo.
Se tinha um empurrãozinho de scroll próprio à frente disso, pode sair.

**Nada quebra.** Nenhuma API se mexeu, nada foi renomeado, e não há aqui comportamento nenhum que
tenha de ir procurar — a única mudança é uma correcção que teria notado como leitor.

### Um carregamento a frio com fragmento aterra onde um quente aterra

Abrir um link como `/privacy#rights` num separador novo deixava o alvo DEBAIXO do cabeçalho fixo,
enquanto navegar para o mesmo fragmento de dentro da app o punha no sítio certo. Esse par é o
diagnóstico inteiro: o `scroll-margin-top` a ler a altura medida da barra estava certo, e só a ORDEM
estava errada.

A barra é medida depois de um passe de render, portanto num carregamento a frio o browser já saltou
com a altura ainda por saber. Existia uma correcção exatamente para isso, com uma oportunidade só,
que era gasta na MEDIÇÃO e não na correcção — e como o browser volta a correr o salto à medida que
conteúdo tardio assenta o layout, essa medição aterrava muitas vezes com o alvo ainda lá em baixo.
Nada a corrigir, oportunidade perdida.

Agora gasta a oportunidade na correcção, e marca uma segunda no próprio `load` do documento, medindo
a barra aí em vez de confiar no número que marcou a segunda volta — uma barra que quebra de linha, ou
que cresce com uma webfont tardia, é mais alta no `load` do que na primeira pintura.

**Como encontrar:** abra um link de marcador para uma página longa num separador novo, com cabeçalho
fixo nessa página. O título da secção ficava atrás do cabeçalho; agora fica por baixo dele.

**Nada a mudar no seu código.** Se acrescentou um empurrão de scroll para contornar isto, fica
redundante, não errado.

## Para 0.2.0-preview.51

**O que ficou mais simples.** Um tipo de letra de marca é uma propriedade no seu tema
(`TypeStyle.Family` por papel, `IAppTheme.MonoFamily` para código) em vez de um `StyleOverride` em
cada chamada, e uma face que a máquina não tem é NOMEADA na linha da execução em vez de substituída
em silêncio. O `Text.Align` funciona no Photon, logo texto centrado deixa de precisar de uma caixa
à volta. Um nó disposto conhece o seu `Parent`, logo "onde estou" deixa de ser uma string de caminho
a ser interpretada. E dois mistérios passam a erros de build com remédio: um que só aparecia na
hidratação (`EQ2010`) e um que nomeava um ficheiro gerado que você nunca tinha visto (`EQ3006`, uma
app a adotar o SDK que manteve o seu próprio `Main`).

Nada foi renomeado. Um membro mudou de forma. Cinco comportamentos mudaram debaixo de código que
continua a compilar, e o compilador não ajuda em nenhum deles — por isso cada um diz como o
encontrar.

### `LayoutNode.Children` é só de leitura — a única quebra de código

```csharp
public IReadOnlyList<LayoutNode> Children { get; }   // era List<LayoutNode>
```

`node.Children.Add(child)` deixa de compilar. Todo nó disposto carrega agora `Parent`, recursivamente
até à raiz, e anexar é trabalho do motor para que a ligação não possa ser esquecida. Ler não mudou, e
`foreach (var child in node)` — iterar o NÓ, não a lista — não aloca nada nos caminhos por frame.

### `EQ2010` — um símbolo de host nomeado num componente

Um componente que chamasse `FaceName.Usable(...)` ou lesse `FaceResolution.Unresolved` compilava,
emitia, e morria na hidratação com "does not provide an export named" enquanto o SSR continuava a
responder 200. Agora é erro de build. Mova a chamada para um `[ServerAction]`, uma classe
`[ServerOnly]` ou um realizer. A cerca é por SÍMBOLO, portanto `FaceName.IsWellFormed` continua a
atravessar e `Usable` não.

### Um Mac em modo escuro abre a app em modo escuro

`PhotonOptions.Mode = null` documenta "segue o sistema" desde que existe, e o shell do macOS
respondia Light incondicionalmente — o único alvo de quatro que não honrava isso.

**Como encontrar:** abra a sua app num Mac com modo escuro ligado. Se dependia do comportamento
antigo, diga-o com `Mode = ThemeMode.Light` em vez de depender de um defeito.

### O Photon honra o `Text.Align`

Os três serviços de texto cortavam o raster justo à linha mais longa e desenhavam cada linha em x=0,
portanto o `Text.Align` não tinha para onde ir e era descartado.

**Como encontrar:** qualquer `Text` que definia `Align` e parecia alinhado à esquerda no Photon
move-se agora. Um Row ou uma caixa posicionada à mão que tenha acrescentado para contornar isto
passa a centrar duas vezes.

### Uma cultura regional cai pelo PAI

O catálogo plano de strings do cliente era dobrado apenas a partir da cultura NEUTRA, logo `pt-BR`
saltava o `pt`: uma chave traduzida uma vez em `Strings.pt.resx` voltava em INGLÊS no cliente
enquanto o servidor a renderizava em português.

**Como encontrar:** uma cultura regional cujo pai carrega traduções mostra mais delas agora. As
chaves que copiou para o `.resx` regional para contornar isto ficam redundantes, não erradas.

### `Variant.Link` carrega a tinta em `Base` e `Pressed`

O tema tinha ambos transparentes com a tinta em `OnBase`, e a tinta de pressionado não existia de
todo — portanto a troca de texto pressionado que o `Button` delega não tinha para onde trocar. Um
tema ou realizer próprio que leia `Colors(Variant.Link).Base` recebe agora uma cor. Nada PREENCHE um
Link, logo a tinta fica ali sem pintar retângulo nenhum — o que um Link nunca tem é preenchimento, e
esse é o slot `Subtle`.

### Estilo web: o papel estiliza a classe, o nó estiliza o elemento

A face, a inclinação, a pilha monoespaçada e o white-space de um papel de código saíram dos estilos
inline para a classe `.eq-type-*`. O lowering do cliente não consegue ler a escala tipográfica do
tema, portanto uma propriedade de papel emitida inline pelo SSR era descartada no primeiro
re-render — uma discrepância de hidratação, não um detalhe cosmético.

**Como encontrar:** CSS escrito à mão que sobrepunha um `font-family`, `font-style` ou `white-space`
inline no nosso texto compete agora com uma classe em vez de um estilo inline, portanto ganha onde
antes perdia. Os controlos de entrada recebem a face por `.eq-entry.eq-type-*` em vez de um
`font-family: inherit` inline.

## Para 0.2.0-preview.50

**Nada foi renomeado e nada foi removido.** O que esta release mudou foram quatro comportamentos por
baixo de código que continua a compilar, e um pacote que passou a ser outra coisa. O compilador só o
ajuda no último, portanto cada um dos outros diz como o encontrar.

### O `IWorkspace.OpenUrl` só entrega os esquemas que a sua app abre

Entregar um URL ao sistema operativo é entregá-lo a quem quer que reclame o esquema: `https` chega a
um navegador, `file:` lança o que o caminho nomeia, e qualquer esquema que outra app tenha registado
corre essa app. Um link que chegou em conteúdo não pode escolher entre esses, por isso o `OpenUrl`
consulta agora uma política primeiro. Ela entrega `http`, `https` e todo o esquema que você já
declarou com `builder.Bundle.UrlScheme(…)`. Tudo o resto é uma linha no `Program.cs`:

```csharp
builder.Workspace.OpensMail();                          // mailto:
builder.Workspace.OpensPhone().OpensMessages();         // tel:, sms:
builder.Workspace.Opens("x-apple.systempreferences");   // o esquema de outra app, ou do sistema
```

**Como o encontra:** a chamada devolve `false` e a realização regista um aviso com o esquema e a
linha exata que o abriria, portanto o primeiro clique diz-lhe. Não lança exceção, porque a política
existe para URLs que a sua app não escreveu. O `CanOpen` aplica a mesma política, por isso um botão
condicionado por ele desaparece exatamente para os links que o `OpenUrl` recusa.

`file:` não se abre por opt-in. Use o `OpenFile` ou o `Reveal`, que recebem um caminho, verificam que
existe e nunca lançam uma pasta. E o `builder.Bundle.UrlScheme("acme://")` passa a lançar na própria
linha, em vez de escrever uma entrada de manifesto que nada casa.

### O `VisualNode.Key` passa a fazer o que sempre disse que fazia

O `Key` está documentado como identidade do reconciliador desde que o vocabulário existe, e nenhum
dos dois realizers o lia. Agora ambos leem, o que é uma correção: uma lista virtualizada que desliza
a janela deixa de renumerar os filhos, portanto o anel de foco deixa de sair da linha onde estava.

**Como o encontra:** torna real um contrato que ninguém verificava. Chaves duplicadas entre irmãos
eram inofensivas porque ninguém as lia. Se você constrói a chave a partir dos seus próprios dados,
sendo o `row.Key` de um `DataTable` a forma a procurar, confirme que é única dentro da lista.

### O scroll do foco salta em vez de deslizar

Mover o foco encaixa o alvo à vista. Um deslize não tinha chegado no frame que desenha o anel de
foco, portanto um percurso de teclado podia ler o anel como fora do ecrã. A roda e o arrasto
continuam a deslizar.

### Duas correções de layout que podem mexer em algo

Um stack passa a medir os filhos contra a sua própria caixa, onde antes lhes oferecia as restrições
de entrada, portanto um filho `Fill` num stack de altura fixa media zero dentro de um scroll. Se você
fixou uma altura para contornar isso, o remendo pode sair. E um canvas com handlers fica com o
ponteiro, onde as camadas de um `Stack` desligavam o `pointer-events` e todo o hover caía por baixo.

### O `eQuantic.UI.Charts` é outro pacote

O único erro de compilação aqui, e o que ninguém deve encontrar: nenhuma das três apps que seguem
este SDK referenciava esse pacote. Era um pequeno assembly partilhado pelos dois wrappers só-web;
passou a ser a biblioteca de gráficos write-once, e os três tipos mudaram-se para os wrappers que os
usam.

| Se você usava | Agora é |
|---|---|
| `eQuantic.UI.Charts.IChart` com o wrapper do Chart.js | `eQuantic.UI.Charts.ChartJs.IChart` — troque o `using` |
| `eQuantic.UI.Charts.IChart` com o wrapper do ApexCharts | `eQuantic.UI.Charts.ApexCharts.IChart` — troque o `using` |
| `ChartData<T>`, `Dataset` | Mesmo nome, mesmo namespace; passam a vir dentro do `eQuantic.UI.Charts.ChartJs`, que você já referencia |

Se você usa os wrappers pelos pacotes deles, não tem nada a fazer. Só um projeto que referenciava o
`eQuantic.UI.Charts` diretamente por causa desses tipos tem de se mudar.

## Para 0.2.0-preview.49

**O `eQuantic.UI.Core` deixou de existir.** Nunca foi um assembly: eram quatro coisas sem relação a
partilhar um nome, e toda app web instalava as quatro para usar algumas. Cada parte mudou-se para o
seu único consumidor.

| O quê | Onde vive agora |
|---|---|
| `[Page]`, `[ServerAction]`, `[ServerOnly]`, `[Authorize]`, `[AllowAnonymous]` | `eQuantic.UI.Primitives`, ao lado dos outros atributos de contrato |
| `HtmlElement`, `HtmlNode`, `HtmlStyle`, `DynamicElement`, `IComponent`, `RenderContext`, `ClassBuilder` | `eQuantic.UI.Web`, onde o DOM é realizado |
| `SeoBuilder`, `MetadataCollection`, `AssetCollection`, `IRequireAssets` | `eQuantic.UI.Server.Metadata` / `eQuantic.UI.Server.Assets` |
| `ImageOptimizationState` | `eQuantic.UI.Images` |

**Comece por assumir que a linha está morta.** Num site, 31 de 36 ficheiros que importavam o Core não
usavam nada dele. O instinto é procurar para onde cada nome foi; para a maioria dos ficheiros a
resposta é lado nenhum. Apague o `using`, compile, e deixe o compilador nomear os poucos que precisam
de algo.

Para esses, é um de quatro casos:

- O ficheiro **também importa `eQuantic.UI.Primitives`** → apague a linha. Foram 45 de 51 ficheiros
  num site, e 18 de 18 nos samples do próprio SDK.
- O ficheiro **usa só um atributo de contrato** e não importa Primitives → troque a linha por
  `using eQuantic.UI.Primitives;`.
- O ficheiro **usa um tipo do DOM** → troque a linha por `using eQuantic.UI.Web;`.
- O ficheiro **importa um sub-namespace** como `eQuantic.UI.Core.Metadata` → a tabela acima diz para
  onde foi. Estes são os fáceis de falhar, porque não se parecem com a linha que você procurou.

**Um namespace também pode viver numa string.** Se a sua app gera, faz template ou compila C# dela
própria, sendo um playground ou um exemplo de código o caso habitual, o compilador não os vê. Procure
também nos literais de string.

**Três correções que você pode ter contornado.** Uma regressão do offset de âncora da .48 está
corrigida, portanto remeça quaisquer offsets que tenha afinado contra ela. O `[ServerOnly]` numa
declaração deixa de calar a partial inteira. E um `AssemblyName` terminado em `.App` deixa de perder
o executável.

## Para 0.2.0-preview.48

**O modelo de componentes pré-write-once desapareceu.** É a maior remoção que o projeto já fez, e a
primeira release em que "quebra" quer dizer alguma coisa. Se a sua app está escrita contra o
vocabulário write-once — `StatelessComponent`/`StatefulComponent` do `eQuantic.UI.Primitives`,
`VisualNode`, as factories — **nada muda para si**. Os três samples constroem sem tocar em nada.

O que foi removido, tudo do `eQuantic.UI.Core`:

| Desapareceu | Se você usava |
|---|---|
| `StatelessComponent` / `StatefulComponent` sobre `HtmlElement`, `ComponentState`, `ComponentState<T>`, `InputComponent<T>` | Passe ao modelo write-once: o estado e o ciclo de vida vivem no COMPONENTE, portanto uma classe de estado separada vira campos mais `OnMount` — veja a forma em [Architecture](Architecture-pt-BR#4-server-actions) |
| `IIconProvider` | Já não há provedor. Um `.svg` em `Assets/` vira um `Vectors.Mark`, e um glifo escrito à mão é uma propriedade `IconGlyph` — veja [Ícones](Icons-pt-BR#os-seus-próprios-ícones) |
| `SvgElement` | `HtmlElement("svg", …)` na web, ou um `Vectors.Mark` para algo que tenha de funcionar nos três alvos |
| `ComponentAttribute` | Não marcava nada que o compilador lesse. Apague |
| `Styling/Colors`, `Styling/Animations`, `Styling/EQ` | Valores CSS como string, que o princípio do produto proíbe. Use `ColorToken`, `Space`, `TypeRole` e os canais de transição — veja [Styling](Styling-pt-BR) |

A metade TypeScript foi junto: 260 linhas de `core/component.ts`, e o export do `ComponentState`.
Um bundle do runtime que você tenha copiado à mão precisa de ser substituído, não remendado.

Também removidas: as três árvores de template não empacotadas em `Templates/content/`. Ninguém as
conseguia scaffoldar (o `dotnet new equantic-app` sempre usou as write-once), mas estavam no
repositório a ensinar o modelo errado a quem abrisse a pasta.

**Porquê agora.** O SDK está em preview e todos os consumidores são projetos nossos. Fazer isto
depois da 1.0 significaria carregar dois modelos de componentes e um compilador que lê os dois, por
causa de código que ninguém fora deste repositório alguma vez escreveu.

### E três renomeações, porque o vocabulário deixou de falar a língua da web

Estas mordem uma app write-once qualquer, ao contrário de tudo o que está acima. A regra por trás
delas é uma que o projeto já tinha e não tinha acabado de aplicar: a camada abstrata nomeia o que
uma coisa É, não o que um alvo lhe chama.

| Era | É | Porquê |
|---|---|---|
| `Sticky` | `Pinned` | "Sticky" é a palavra do CSS. Um nó que fica no sítio enquanto o contentor rola está fixado em todos os alvos |
| `ZIndex` (no `Positioned`) | `Layer` | Um z-index é uma coordenada do CSS. O que o nó declara é em que camada está |
| `Alt` (na `Image`) | `Label` | "Alt text" é o nome do HTML para um nome acessível. A mesma string vira `accessibilityLabel` nos telemóveis e um label de semântica no Photon |

O compilador não ajuda aqui: são renomeações, portanto os nomes antigos simplesmente não resolvem.
O `Sticky` é o primeiro a procurar, porque um cabeçalho fixo é a forma que quase toda app tem.

## Para 0.2.0-preview.47

**Nada quebra.** Dito assim porque a release anterior quebrou quatro coisas e a pergunta passou a
ser razoável. Tudo abaixo é superfície nova, e o código existente compila sem mudar.

O único comportamento que MUDA sem dar erro de compilação: o bundle `.app` de uma app macOS passa a
vir do `dotnet publish` em vez da saída do build, e aterra dentro do diretório de publish. Um script
que copiava o bundle de `bin/<config>/<tfm>/` depois de um publish continua a copiar o de
desenvolvimento — aponte-o para `bin/<config>/<tfm>/<rid>/publish/`.

Se for aqui que liga o `PublishTrimmed` pela primeira vez, saiba que agora é suportado e antes não
era: uma app Photon com trimming abria a janela e ignorava todas as settings, em silêncio. Os avisos
de trim são zero no sample; se vir algum do seu próprio código, é seu.

## Para 0.2.0-preview.46

Quatro coisas deixam de compilar. As quatro têm correção de uma linha, e nenhuma delas é uma
mudança de comportamento no seu próprio código.

### Um ícone é um glifo; um filho é um nó

`Icons.Heart` já não converte sozinho para nó, então um componente que quer um FILHO quer
`Icon(...)` à volta dele:

```csharp
// antes
new IconButton(Icons.Heart, onPressed: Curtir)
new EmptyState(Icons.Search, "Nada aqui")
SelectedGlyph = Icons.HeartFilled

// depois
IconButton(Icon(Icons.Heart), onPressed: Curtir)
EmptyState(Icon(Icons.Search), "Nada aqui")
SelectedGlyph = Icon(Icons.HeartFilled)
```

Os erros são `CS1503` e `CS0029`, e um site relatou dez deles.

A conversão foi removida em vez de corrigida porque não dava para fazer funcionar: uma conversão
implícita num tipo do framework é DESCARTADA em silêncio quando o componente atravessa para
JavaScript — o gêmeo declarava o tipo do glifo e o sítio da chamada emitia a string crua — então a
mesma fonte construía uma coisa no Photon e outra na web. Um nó é o mesmo nó nos dois.

### A factory gerada resolve capacidades sozinha

Um componente que recebe uma capacidade pelo construtor já não a recebe pela factory: a factory
pergunta ao contêiner. Então a aridade cai, e o erro lê-se como se a sua própria superfície gerada
tivesse perdido uma sobrecarga:

```text
No overload for method 'ThemeToggle' takes 1 arguments
```

```csharp
ThemeToggle(controller)   →   ThemeToggle()
```

É esse exatamente o objetivo da mudança — um site estava a passar um `IThemeController` por dois
construtores para chegar a um botão — mas o primeiro erro que você encontra não diz isso.

### Tipos só-de-servidor precisam de dizê-lo

O compilador caminha mais longe do que caminhava, então um tipo que só corre no servidor e por
acaso vive no projeto web passa a falhar com `EQ2004` em coisas como `CSharpCompilation.Create`,
`Stopwatch.StartNew` ou `LoggerExtensions.LogInformation`. Marque o TIPO:

```csharp
[ServerOnly]
public sealed class PlaygroundCompilation { … }
```

### O pin do Roslyn passou para 5.9.0

O `eQuantic.UI.Compiler` fixa `Microsoft.CodeAnalysis.CSharp` 5.9.0. Um projeto que referencia
`Microsoft.CodeAnalysis.CSharp.Features` para as suas próprias ferramentas tem de passar para 5.9.0
no mesmo commit, ou o restore falha com `NU1107` — nomeando o seu projeto de testes e não o SDK.

---

## Antes disso

Releases anteriores não estão cobertas aqui: esta página começa onde começa, em vez de fingir uma
história que ninguém registou na altura.
