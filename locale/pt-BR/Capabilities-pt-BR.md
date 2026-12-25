# Capacidades de dispositivo

> 🌐 Esta página em: [English](Capabilities) · **Português** · [Español](Capabilities-es) · [Français](Capabilities-fr) · [Deutsch](Capabilities-de)

O que a máquina consegue fazer (câmera, localização, fotos, biometria, a rede) como **serviços
tomados por construtor**, realizados por host. Um componente pede uma capacidade e nunca aprende qual
alvo respondeu.

```csharp
public sealed class ScanShell(ICamera? camera, ILocation? location) : StatefulComponent
{
    private async void LocateAsync()
    {
        if (location is null) return;             // este host não tem
        var here = await location.GetCurrentAsync();
    }
}
```

**Anulável, sempre.** Um host que não consegue fazer algo não registra nada, então o serviço resolve
para `null` e o app mostra aquilo que ele já sabe mostrar. Essa é a resposta do framework em todo
lugar: reportar a ausência em vez de fingir com um stub que falha mais tarde, num momento pior.

| Capacidade | O que responde | Desde |
|---|---|---|
| `IPhotoLibrary` | `GetPermissionAsync()`, `PickImageAsync()`, uma foto que o usuário escolheu | 0.2.0-preview.1 |
| `ICamera` | `StartPreviewAsync()` para uma `ICameraSession`: uma textura ao vivo, e o `Capture()` dela para uma foto | 0.2.0-preview.1 |
| `ILocation` | `GetCurrentAsync()`, e `Subscribe(…)` para o fluxo de mudanças | 0.2.0-preview.1 |
| `IBiometrics` | `IsAvailable`, `AuthenticateAsync(reason)`: Face ID / Touch ID / o da plataforma | 0.2.0-preview.1 |
| `IMotionSensor` | `Subscribe(…)` para leituras de movimento do dispositivo | 0.2.0-preview.1 |
| `INetworkStatus` | `Current`, e `Subscribe(…)`: alcançabilidade e o que a transporta | 0.2.0-preview.1 |
| `ITextClipboard` | `ReadAsync()` / `Write(text)`, para o botão de copiar de uma página e para o que um campo nativo copia, recorta e cola. Todos os alvos, os telefones inclusive | 0.2.0-preview.1 |
| `IThemeController` | O interruptor claro/escuro. Veja [ServerIntegration](ServerIntegration-pt-BR) | 0.2.0-preview.1 |
| `IAppStorage` / `ISecretStore` | Preferências duráveis e segredos. Veja [Storage](Storage-pt-BR) | **0.2.0-preview.10** |
| `IClock` | `Every(intervalo, onTick)`: o tempo, como algo que um componente pode assinar | **0.2.0-preview.31** |
| `IFrameTicker` | `OnFrame(tick)`: um retorno antes de cada frame, com o tempo e o delta — para o que um estilo não consegue exprimir | **0.2.0-preview.46** |
| `IUiDispatcher` | `IsOnUiThread`, `Post(trabalho)`: a thread em que se pode tocar na UI, e o caminho até ela | **0.2.0-preview.46** |
| `IConsent` | `State`, `Grant()`, `Deny()`: a resposta do visitante ao rastreamento não essencial, o cookie que o instalador do GTM condiciona. Veja [Analytics](Analytics-pt-BR) | **0.2.0-preview.46** |
| `IDeepLinks` | `Launch`, `Subscribe(onOpened)`: os URLs com que esta app é aberta. Photon | **0.2.0-preview.47** |
| `IFileDialogs` | `PickFile`, `PickFiles`, `PickFolder`, `PickSavePath`: pedir um ficheiro a uma PESSOA. Desktop | **0.2.0-preview.47** |
| `IWorkspace` | `Reveal(caminho)`, `OpenFile(caminho)`: entregar um ARQUIVO ao sistema. Desktop | **0.2.0-preview.49** |
| `IUrlLauncher` | `OpenUrlAsync(url)`, `CanOpen(url)`: entregar um LINK ao sistema, pelos esquemas que o app abre. Photon, os telefones inclusive | **0.2.0-preview.64** |
| `IServerEvents` | `Subscribe(tópico, onEvent, onRefused)`, `Connection`, `OnConnectionChanged(…)`: o que o servidor publica num tópico tipado, por uma conexão por página. Web. Veja [Eventos do servidor](ServerEvents-pt-BR) | **0.2.0-preview.61** |
| `IPasskeys` | `IsAvailable`, `CreateAsync(options)`, `AuthenticateAsync(options)`: uma passkey criada e usada com o JSON de Web Authentication do relying party. Web. Veja [Passkeys](#passkeys) | **0.2.0-preview.65** |
| `IFilePicker` | `IsAvailable`, `PickFileAsync(filters)`, `PickFilesAsync(filters)`: pedir a uma PESSOA arquivos para ler ou enviar, respondidos como `PickedFile`. Web e Windows. Veja [Escolher arquivos](#escolher-arquivos) | **0.2.0-preview.66** |
| `IFileSaver` | `IsAvailable`, `SaveTextAsync(name, text)`, `SaveBytesAsync(name, content)`: oferecer a uma PESSOA um arquivo que a página fez, para guardar. Web e desktop. Veja [Salvar um arquivo que a página fez](#salvar-um-arquivo-que-a-página-fez) | **0.2.0-preview.68** |
| `IUploads` | `IsAvailable`, `Start(file, policy)`: enviar um `PickedFile` ao servidor do próprio app sob uma `UploadPolicy`, respondido como um `Upload` para acompanhar, pausar ou cancelar. Web. Veja [Uploads](Uploads-pt-BR) | **0.2.0-preview.66** |
| `IFrameHost` | `IsFramed`, `Post(kind, data)`, `Subscribe(onMessage)`: a página que emoldura esta, ouvida e avisada só a partir das origens que o app permite, as únicas que podem emoldurar as páginas do app, com a Content-Security-Policy ligada ou não (`http` só no loopback fora de Development). Web. Veja [Componentes](Components-pt-BR) | **0.2.0-preview.76** |
| `IAppLifecycle` | `Current`, `Subscribe(onChanged)`: se o app está à frente, à vista, fora de vista ou parado. Todos os alvos. Veja [Quando o app sai de vista](#quando-o-app-sai-de-vista) | **0.3.0-preview.1** |
| `IMaps` | `IsAvailable`, `SearchAsync(query)`, `ShowAsync(latitude, longitude, label)`: um lugar aberto no mapa da pessoa, com o link composto por cada shell. Photon. Veja [Um lugar no mapa da pessoa](#um-lugar-no-mapa-da-pessoa) | **0.3.0-preview.2** |

*Desde **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="interface IClock" src="src/eQuantic.UI.Primitives" -->

### A thread em que se pode tocar na UI

*Desde **0.2.0-preview.46***  <!-- eq:since 0.2.0-preview.46 symbol="interface IUiDispatcher" src="src/eQuantic.UI.Primitives" -->

Uma tela é construída, medida e desenhada numa ÚNICA thread — a principal da plataforma em todo alvo
nativo, e a única que existe num navegador. Todo o resto do que uma app faz acontece noutro lado: um
scanner a percorrer o disco, um download, uma leitura de base de dados. Quando isso termina, quer
mostrar o que encontrou, e o `SetState` é o caminho.

Os campos de um componente alterados a partir de outra thread, enquanto a thread de render lê essa
mesma árvore, são uma corrida de dados sem mensagem de erro: um frame desenhado a partir de metade
do estado velho, uma coleção percorrida enquanto cresce, um crash que aparece uma vez por semana.

**Não há nada para ligar.** O `SetState` pergunta ao `IUiDispatcher` antes de tocar em nada. Fora da
thread de UI, a mutação inteira é posta em fila e corre no topo do frame seguinte, antes de qualquer
coisa ser construída; nela, roda inline. Onde não há outra thread não há
nada a transferir, e a resposta honesta é a capacidade dizer que já está na thread de UI — o
navegador tem uma só, e um servidor renderiza o pedido na thread que o pediu.

**E a linha que ele não atravessa.** O dispatcher torna seguro o estado que atravessa o `SetState`.
Estado partilhado que uma thread de trabalho toca POR FORA continua a ser do app — um modelo que a
app poda numa thread de fundo, uma coleção a que uma task acrescenta. Uma app que lesse esta
capacidade como "threading está resolvido" e apagasse a sua própria guarda estaria a apagar a única
coisa entre o passe de render e uma árvore a ser modificada debaixo dele. O que o dispatcher dá a
essa guarda é uma garantia que vale a pena: o `SetState` que LEVANTA o flag corre inline quando vem
da thread de UI, portanto o flag já está de pé antes de o trabalho arrancar.

### O relógio de frames

*Desde **0.2.0-preview.46***  <!-- eq:since 0.2.0-preview.46 symbol="interface IFrameTicker" src="src/eQuantic.UI.Primitives" -->

O `IClock` é periódico de propósito — centenas de milissegundos para cima — e a cerca dele diz
porque a animação por frame não foi oferecida ali. O `IFrameTicker` é esse outro contrato: um retorno
antes de cada frame, com o tempo do frame e o delta desde o último que aquele assinante viu, na
thread de UI e ANTES de a árvore ser construída — então um `SetState` dentro do tick é o que esse
mesmo frame desenha.

```csharp
protected override void OnMount() =>
    _ticking = Ticker.OnFrame(tick => SetState(() => _phase += tick.DeltaMs / 1000f));

protected override void OnUnmount() => _ticking?.Dispose();
```

Uma assinatura MANTÉM OS FRAMES A CORRER, que é o objetivo e também o custo: descarte quando o
movimento parar. Num servidor não há frames, então assinar funciona e nunca dispara.

**A maior parte do movimento não precisa disto.** Uma mudança de estilo desliza sozinha (ver
[Photon](Photon-pt-BR)); o ticker é para o que um estilo não consegue exprimir — física, uma
simulação, geometria recalculada a cada frame a partir de dados que não param.

#### O tempo de um tick

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="record struct FrameTick(double TimeMs" src="src/eQuantic.UI.Primitives" -->

O `tick.TimeMs` é o relógio de frames do host, um `double` de milissegundos, tão preciso depois de dias quanto no
primeiro minuto. Cada host o começa num momento seu, então um componente lê a diferença entre dois ticks: guarde o tempo
como `double` e estreite a diferença.

### Quando o app sai de vista

*Desde **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="interface IAppLifecycle" src="src/eQuantic.UI.Primitives" -->

O `IAppLifecycle` diz onde o app está para a pessoa que o usa, e cada mudança disso. O seu
`Current` é um `AppLifecycleState`, os cinco estados do `WidgetsBindingObserver` do Flutter, na
ordem do Flutter:

- `Resumed`: à vista, à frente e recebendo a entrada.
- `Inactive`: à vista, sem o foco. Outra janela está com ele, ou um aviso está sobre o app.
- `Hidden`: fora de vista. A janela está minimizada ou a aba está em segundo plano.
- `Paused`: parado em segundo plano, onde um telefone pode encerrar o processo sem dizer mais nada.
- `Detached`: sem vista nenhuma, antes de a primeira aparecer e depois de a última fechar.

Uma mudança passa por cada estado entre onde o app estava e onde está: uma janela minimizada
enquanto tinha o foco é ouvida como `Inactive` e depois `Hidden`, e volta como `Inactive` e depois
`Resumed`. Assim um componente age no único estado que lhe importa. Um relógio que ninguém vê para
em `Hidden` e volta a andar à vista:

```csharp
public sealed class LiveCounter(IClock clock, IAppLifecycle lifecycle) : StatefulComponent
{
    private IDisposable? _tick;
    private IDisposable? _watch;
    private int _seconds;

    protected override void OnMount()
    {
        _watch = lifecycle.Subscribe(state =>
        {
            if (state == AppLifecycleState.Hidden) Stop();
            else if (InView(state) && _tick is null) Start();
        });
        if (InView(lifecycle.Current)) Start();
    }

    protected override void OnUnmount()
    {
        _watch?.Dispose();
        Stop();
    }

    private static bool InView(AppLifecycleState state) =>
        state is AppLifecycleState.Resumed or AppLifecycleState.Inactive;

    private void Start() => _tick = clock.Every(TimeSpan.FromSeconds(1), () => SetState(() => _seconds++));

    private void Stop()
    {
        _tick?.Dispose();
        _tick = null;
    }

    public override VisualNode Build(ComponentContext context) => Text($"{_seconds}s in view");
}
```

Cada alvo lê o estado dos próprios fatos. A web lê a visibilidade da página, o foco da janela, a
página congelada ou guardada no cache de voltar e avançar, e o seu descarregamento. O Windows lê a
janela sendo mostrada, minimizada, ativada e destruída. O Android lê a activity sendo iniciada,
retomada, pausada, parada e destruída. A renderização no servidor responde `Resumed` e não ouve
nada, porque a marcação é renderizada para ser vista.

Um passo além do Flutter: um app que começa fora de vista entra no estado em que está. O Flutter
sobe a partir de `detached` e diz `resumed` primeiro, e um componente que começa o seu trabalho em
`resumed` o começaria para uma tela que ninguém viu.

A tela `/clock` do exemplo do dashboard conta só os segundos em que a página esteve à vista.

### O Mac e o iPhone também o informam

*Desde **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="class AppleSceneLifecycle" src="src/eQuantic.UI.Native.Shell.Apple" -->

Nada a escrever: no Mac e no iPhone o `IAppLifecycle` resolve como em qualquer outro lugar, e o
`LiveCounter` acima para o relógio sob uma janela minimizada e no segundo plano de um telefone. Cada
shell lê o que a sua plataforma diz.

**No Mac**, quatro fatos lidos juntos: o aplicativo ativo ou não, oculto (⌘H) ou não, a janela
minimizada ou não, e a janela coberta por outra ou não. A janela é `Hidden` enquanto está minimizada,
o aplicativo oculto ou a janela coberta, mesmo com o aplicativo ativo, já que um relógio que ninguém
vê deve parar. É `Resumed` enquanto o aplicativo está ativo e a janela à vista, e `Inactive` à vista
sem o foco: outro aplicativo à frente, ou ao lado. Fechar a janela ou sair é `Detached`, e depois
disso nada mais é dito.

**No iPhone**, os callbacks da cena. Uma cena que fica ativa é `Resumed`. A que está prestes a perder
o foco (uma chamada, o seletor de apps, o caminho para a tela inicial) é `Inactive`, a que entra no
segundo plano é `Paused`, ouvida passando por `Hidden`, e a que volta é `Inactive` até estar ativa de
novo. Enviado para a tela inicial e aberto outra vez, o app é ouvido `Inactive`, `Hidden`, `Paused`, e
depois `Hidden`, `Inactive`, `Resumed`. O sistema pode encerrar uma cena no segundo plano e conectar
outra quando a pessoa volta, e só a cena mais nova fala: o fim da antiga nunca é ouvido como o app
parando sob uma tela que está à frente.

### Um link para dentro da app

*Desde **0.2.0-preview.47***  <!-- eq:since 0.2.0-preview.47 symbol="interface IDeepLinks" src="src/eQuantic.UI.Primitives" -->

O `acme://activate?key=…` de um e-mail de licença, um regresso de um login no navegador, um colega
a colar um link para um ecrã. Declarar o esquema é `builder.Bundle.UrlScheme("acme")` (veja
[Photon](Photon-pt-BR#dizer-o-que-o-sistema-lê-sobre-a-sua-app)); o `IDeepLinks` é a app a LER com
que foi aberta. Sem as duas metades, um deep link abre a app à porta da frente e deita fora o que
trazia, o que para quem clicou é igualzinho a um link partido.

```csharp
protected override void OnMount()
{
    if (Links.Launch is { } opened) Activate(opened);   // o que ARRANCOU esta app
    _link = Links.Subscribe(Activate);                  // e todos os seguintes
}

protected override void OnUnmount() => _link?.Dispose();
```

**Faça as duas, e eis porquê.** O `Launch` NÃO é legível num construtor no macOS — medido, não
deduzido. O URL de arranque chega como um AppleEvent, os AppleEvents são entregues PELO run loop, e
o run loop arranca depois de a primeira árvore ser construída: um arranque a frio chega ao
SUBSCRITOR e encontra a propriedade ainda nula um instante antes. A subscrição é o que apanha um
arranque a frio; a propriedade é para perguntar depois, num ecrã construído mais tarde. Uma app que
faz as duas está certa em todo o lado.

O `Launch` não é reproduzido para quem subscreve, portanto uma app que faz as duas age uma vez. Um
URL que a app não RECONHECE é entregue na mesma — decidir o que um host desconhecido significa é da
app, e engoli-lo seria decidir por ela sem deixar rasto. Uma string que não é um URL é descartada.

**Num telefone** (*Desde 0.2.0-preview.63*) as mesmas duas linhas funcionam, e o mesmo
`builder.Bundle.UrlScheme("acme")` é a declaração inteira: o build escreve o tipo de URL que um
iPhone lê e o filtro de links que o Android confere, e ninguém abre um `Info.plist` ou um manifesto.

- Um telefone entrega o link JUNTO com a partida, então ali o `Launch` já está preenchido quando a
  primeira árvore é construída, e é exato: uma app aberta pelo ícone responde `null`, e um link
  tocado uma hora depois é ouvido por quem subscreveu e não passa a ser ele.
- Um link aberto com a app em execução chega à app que está rodando. No Android uma app que declara
  um esquema é uma tarefa única, então o sistema entrega o link a ela em vez de abrir uma segunda
  cópia por cima, e só um link num esquema que a app declarou é entregue, venha de quem vier.
- Estes são os esquemas da própria app. Um link `https` que abre a app sem perguntar nada
  (Universal Links, App Links) precisa também da palavra do site, e
  [ainda não existe](https://github.com/eQuantic/equantic-ui/issues/873).

Só Photon: na web um deep link é a barra de endereço e o router já é dono dela.

### Escolher arquivos

*Desde **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="interface IFilePicker" src="src/eQuantic.UI.Primitives" -->

O `IFilePicker` pede a uma pessoa arquivos para ler ou enviar, e um `DropTarget` recebe os que são
soltos sobre uma área. Os dois respondem com `PickedFile`: um nome, um tipo MIME, um tamanho e o
conteúdo, **nunca um caminho**. Um navegador entrega à página o conteúdo e não onde ele está, e o
seletor de um celular responde com um endereço de escopo limitado, então um caminho é uma promessa
que só o desktop consegue cumprir. Quando o caminho É o objetivo, abrir um documento para editá-lo
no lugar, a porta é o [`IFileDialogs`](#pedir-um-ficheiro-a-uma-pessoa) do desktop.

```csharp
public sealed class ImportCard(IFilePicker? picker) : StatefulComponent
{
    private static readonly FileFilter[] Sheets = [new FileFilter("Spreadsheets", "csv")];
    private bool _over;
    private string _status = "Nothing imported yet";

    public override VisualNode Build(ComponentContext context) =>
        DropTarget(
            Column(gap: Space.S3, children: [
                Text(_over ? "Release to import" : _status, TypeRole.BodyM),
                Button("Choose a file", onPressed: Choose),
            ]),
            onDropped: files => _ = Import(files[0]),
            onDragOverChanged: over => SetState(() => _over = over));

    private async void Choose()
    {
        if (picker is not null && await picker.PickFileAsync(Sheets) is { } file)
            await Import(file);
    }

    private async Task Import(PickedFile file)
    {
        var text = await file.ReadAllTextAsync();
        SetState(() => _status = $"{file.Name}: {text.Split('\n').Length} rows");
    }
}
```

Peça a partir de um handler de toque. Um navegador só abre o seletor em resposta a um gesto da
pessoa, então uma chamada feita por um timer, ou depois de aguardar outra coisa, é recusada, e a
resposta é a mesma de um cancelamento: `null` do `PickFileAsync`, uma lista vazia do
`PickFilesAsync`.

Os filtros são o que o seletor oferece primeiro, e um navegador deixa a pessoa ampliá-los, então
confira o que chega onde ele é recebido. Escolher um arquivo não lê nada dele: `ReadAllBytesAsync` e
`ReadAllTextAsync` (UTF-8) leem o conteúdo inteiro, o que serve para um arquivo pequeno o bastante
para caber inteiro na memória, uma planilha a importar ou uma imagem a pré-visualizar.

Um `DropTarget` é transparente para o layout: o filho é a área e desenha tudo, e o
`onDragOverChanged` avisa quando há arquivos sendo arrastados sobre ela, para que a área convide a
soltá-los. Só arquivos contam, e uma área desativada (`enabled: false`) recusa o arquivo em vez de
deixá-lo cair no que está atrás. Depois que uma página mostrou uma área de soltar, um arquivo solto
fora de todas as áreas é recusado em vez de aberto por cima da página. Soltar é um gesto do
ponteiro, então mantenha um botão ao lado da área: é ele que o teclado e o leitor de tela alcançam.

Para enviar o que foi escolhido ao servidor do próprio app, em partes que ele retoma, veja
[Uploads](Uploads-pt-BR): o componente `FileUpload` é a área, o botão e o progresso num só.

Web e Windows (*Desde 0.2.0-preview.80*). O macOS vem na [#1216](https://github.com/eQuantic/equantic-ui/issues/1216) e os celulares na
[#782](https://github.com/eQuantic/equantic-ui/issues/782): até lá, o seletor resolve para `null` neles, e uma área de soltar desenha o filho e
não recebe nada.

### Salvar um arquivo que a página fez

*Desde **0.2.0-preview.68***  <!-- eq:since 0.2.0-preview.68 symbol="interface IFileSaver" src="src/eQuantic.UI.Primitives" -->

O `IFileSaver` é a direção contrária: um arquivo que a página FEZ, entregue à pessoa para guardar.
Códigos de recuperação mostrados uma vez, um relatório exportado de uma tabela, um desenho: o conteúdo
existe só na página, então nenhum endereço poderia servi-lo depois. A página dá um nome e o conteúdo,
como texto ou como bytes, e cada alvo faz o que salvar significa ali.

```csharp
public sealed class RecoveryCodes(IFileSaver? saver, ITextClipboard? clipboard) : StatefulComponent
{
    private const string Codes = "7KQ2-M9XD\nP4TN-8WCE\nH6JB-2RZF\n";
    private string _said = "";

    public override VisualNode Build(ComponentContext context) =>
        Column(gap: Space.S3, children: [
            Text(Codes, TypeRole.BodyL),
            Row(gap: Space.S3, children: [
                Button("Download .txt", onPressed: () => _ = Download()),
                Button("Copy all", Variant.Outline, onPressed: () => clipboard?.Write(Codes)),
            ]),
            Text(_said, TypeRole.BodyM),
        ]);

    private async Task Download()
    {
        if (saver is null) return;
        var outcome = await saver.SaveTextAsync("recovery-codes.txt", Codes);
        SetState(() => _said = outcome == FileSaveOutcome.Cancelled ? "Nothing was saved." : "Saved.");
    }
}
```

- **O navegador** baixa o arquivo: o conteúdo vira um arquivo com esse nome, salvo como o navegador
  salva todo download. Ofereça-o num handler de pressionar, antes de aguardar qualquer outra coisa:
  o navegador decide o que um clique pode fazer pelo gesto ainda em curso.
- **Um desktop** (macOS, Windows) abre o painel de salvar no nome, filtrado pela extensão, e grava o
  arquivo onde a pessoa escolheu.
- **O tipo de mídia** vem do nome: `codes.txt` é `text/plain`, `report.csv` é `text/csv`, e um tipo
  que o SDK não conhece é bytes. Passe `mimeType` só para dizer o que o nome não diz.

A resposta é um `FileSaveOutcome`, o que o alvo sabe de verdade: `Saved` quando o arquivo foi gravado
onde a pessoa escolheu, `Cancelled` quando a pessoa fechou o painel, e `Offered` vindo do navegador,
que não diz à página para onde foi um download nem se a pessoa o guardou.

Os telefones salvam pelo seletor de exportação, que a [#782](https://github.com/eQuantic/equantic-ui/issues/782) realiza. Até lá nenhum shell de telefone
registra um, então um componente que o exige falha com a frase que nomeia a capacidade, e um que
recebe `IFileSaver?` recebe `null`. Uma renderização no servidor não tem pessoa a quem oferecer um
arquivo, então ali uma chamada lança com esse motivo ([Renderizando no servidor](#renderizando-no-servidor)).

### Pedir um ficheiro a uma pessoa

*Desde **0.2.0-preview.47***  <!-- eq:since 0.2.0-preview.47 symbol="interface IFileDialogs" src="src/eQuantic.UI.Primitives" -->

A única forma de uma app em sandbox tocar no que não lhe foi dado, e a razão de existir o
`PhotonEntitlements.UserSelectedFiles`.

```csharp
var pasta = await Dialogs.PickFolder("Escolha uma pasta para varrer");
var relatorio = await Dialogs.PickSavePath("relatorio.csv",
    filters: [new FileFilter("Planilhas", "csv")]);
```

Null quer dizer que a pessoa CANCELOU, que é uma resposta ordinária e não uma exceção: quem fecha um
diálogo não falhou em nada, e uma app que tem de apanhar exceções para descobrir é uma app que se
vai esquecer. O `PickFiles` responde com uma lista vazia pela mesma razão — quem vai iterar não
devia ter de perguntar duas vezes.

Chame de onde quiser. Os painéis são modais e só da thread principal, e a realização marshala pelo
`IUiDispatcher` sozinha, porque um painel aberto de uma thread de trabalho não abre de todo — não
aparece, e não regista nada.

**Um caminho vale para ESTA execução.** Numa app em sandbox a permissão que a pessoa deu ao escolher
um ficheiro não sobrevive a um relançamento; isso precisa de um bookmark com escopo de segurança,
que é moeda diferente e ainda não é oferecida. Uma app que guarda o caminho e o lê no arranque
seguinte é recusada sem explicação. Só desktop: o seletor de um telemóvel responde com um URL com
escopo, não com um caminho.

### Entregar um arquivo ao sistema

*Desde **0.2.0-preview.49***  <!-- eq:since 0.2.0-preview.49 symbol="interface IWorkspace" src="src/eQuantic.UI.Primitives" -->

A outra metade do `IFileDialogs`: aquele pede um caminho a uma pessoa, este devolve um caminho ao
sistema. O que um scanner de disco faz depois de encontrar o culpado, o que um app faz com o
relatório que acabou de escrever e a pessoa quer na planilha dela.

```csharp
Workspace.Reveal(pasta);                     // mostrar onde ESTÁ, selecionado, sem abrir
Workspace.OpenFile(caminhoDoRelatorio);      // entregar a quem é dono desse tipo de arquivo
```

Cada um responde se o sistema aceitou. `false` é uma resposta ordinária e não uma exceção: um
caminho pode desaparecer entre a varredura e o clique. A linha é QUEM errou: o sistema recusando
algo que podia ter sido pedido é `false`; um caminho relativo, que nenhum sistema podia receber, é
erro de quem chamou e lança. O `Reveal` mostra um arquivo ou pasta selecionado no navegador de
arquivos sem abri-lo; o `OpenFile` recebe um ARQUIVO e entrega-o a quem é dono do tipo dele. Só
desktop, pela mesma razão dos diálogos: um telefone tem uma folha de compartilhamento e um provedor
de documentos, que não são estes.

### Abrir um link

*Desde **0.2.0-preview.64***  <!-- eq:since 0.2.0-preview.64 symbol="interface IUrlLauncher" src="src/eQuantic.UI.Primitives" -->

Um link é entregue ao sistema do mesmo jeito num desktop e num telefone: uma tela de configurações
com o link para a própria página de privacidade, um botão "Falar com o suporte", o endereço de uma
loja aberto no mapa da pessoa.

```csharp
await Links.OpenUrlAsync(new Uri("https://acme.example/privacy"));   // um navegador
await Links.OpenUrlAsync(new Uri("mailto:support@acme.example"));    // o app de e-mail, quando o Program.cs abre mailto
if (Links.CanOpen(linkAcme)) …                                       // uma PERGUNTA: sem diálogo, sem efeito
```

Cada um responde se o sistema aceitou, e `false` é uma resposta ordinária: um esquema pode não ter
nada por trás nesta máquina. Um URL relativo, que nenhum sistema podia receber, é erro de quem chamou
e lança. Abrir é assíncrono porque um iPhone diz se abriu o link num callback, depois; um desktop e o
Android respondem na hora, e a tarefa já vem concluída.

Todo shell do Photon o realiza. O navegador não registra nenhum: lá um link é uma âncora, e o
navegador já o encaminha. É um contrato próprio, separado do `IWorkspace`, porque um contrato que
também mostra um arquivo num navegador de arquivos é um que um telefone nunca poderia registrar.

#### Que links abre

*Desde **0.2.0-preview.50***  <!-- eq:since 0.2.0-preview.50 symbol="class OpenUrlPolicy" src="src/eQuantic.UI.Primitives" -->

**Um URL é entregue pelo esquema, e só pelos esquemas que a sua app abre.** Entregar um URL ao
sistema operativo é entregá-lo a quem quer que reclame o esquema: `https` chega a um navegador, que
é o que "abrir este link" quer dizer; `file` lança o que o caminho nomeia; outros esquemas abrem
sessões ou correm a app que os registou. Um link que chegou em conteúdo — um item de um feed, um
valor que um servidor respondeu — nunca pode escolher entre esses, por isso toda realização consulta
uma `OpenUrlPolicy` antes da plataforma. Por omissão entrega `http`, `https` e todo esquema que a
app declarou responder com `builder.Bundle.UrlScheme(…)` — o SDK já os conhece, ninguém os diz duas
vezes. Tudo o resto é uma linha no `Program.cs`:

```csharp
builder.Workspace.OpensMail();                          // mailto: — um botão "Contactar o suporte"
builder.Workspace.OpensPhone().OpensMessages();         // tel:, sms:
builder.Workspace.Opens("x-apple.systempreferences");   // o de outra app, ou do sistema, pelo nome
```

Um URL recusado responde `false`, exatamente como o sistema responde a um esquema que nada reclama,
e a realização regista no log o esquema e a linha que o abriria — não uma exceção, porque a política
existe para URLs que a app não escreveu, e um link hostil tem de ser algo que um handler de clique
entrega sem um `try/catch` à volta. O `CanOpen` aplica a mesma política, por isso um botão
condicionado por ele desaparece exatamente para os links que o `OpenUrlAsync` recusaria. `file` não se
abre por opt-in: um ficheiro tem portas tipadas, `OpenFile` e `Reveal`, que verificam que o caminho
existe e nunca lançam uma pasta. Uma app com regras próprias regista a sua própria `OpenUrlPolicy`
antes do `Build()`, e a do builder cede.

#### Num telefone

Um telefone responde `CanOpen` só para os esquemas que o manifesto do app diz que ele pode perguntar:
`LSApplicationQueriesSchemes` no iOS, e `queries` no Android 11 em diante, onde um app que não lista
nada ouve que nada abre nem um link `https`. O build escreve os dois a partir das mesmas linhas
`builder.Workspace.Opens…` de que a política é feita (com os dois esquemas da web no Android), então
a pergunta diz a verdade e ninguém abre um `Info.plist` ou um manifesto. É também por isso que um
esquema aberto ali é uma constante: um construído em runtime não alcança um manifesto escrito em
tempo de build, e o build para nessa linha ([`EQ3007`](Diagnostics-pt-BR)). Um app que registra a
própria `OpenUrlPolicy` tem as linhas `Allowing(…)` dela lidas do mesmo jeito.

O que cada um abre:

- `tel:` o discador do telefone, com o número nele. Quem faz a ligação é a pessoa.
- `sms:` o app de mensagens, e `mailto:` o app de e-mail.
- Um lugar, como link de mapa: `https://maps.apple.com/?q=…` abre o Mapas num iPhone, e
  `geo:0,0?q=…` (com `Opens("geo")`) o app de mapas no Android. Uma chamada abre um lugar em
  todo sistema: [um lugar no mapa da pessoa](#um-lugar-no-mapa-da-pessoa).

O simulador do iOS não tem o app Telefone nem o Mail, então lá `tel:` e `mailto:` respondem `false`.

#### Um lugar no mapa da pessoa

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="interface IMaps" src="src/eQuantic.UI.Primitives" -->

O endereço de uma loja ou um ponto de encontro abre no mapa da pessoa com uma chamada, e cada
shell compõe o link que o mapa do seu sistema atende: `maps.apple.com` num Mac e num iPhone, `geo:` no
Android, `bingmaps:` no Windows. O app diz o lugar e nunca aprende que link cada sistema quer.

```csharp
await Maps.SearchAsync("Praça do Comércio, Lisboa");        // o mapa procura por ele
await Maps.ShowAsync(38.7077, -9.1365, "Café da Baixa");    // um ponto, com nome
if (Maps.IsAvailable) …                                     // uma PERGUNTA: nada abre
```

Cada uma responde se o sistema aceitou. Onde falta o app de mapas do sistema, como num Windows sem
o Mapas ou num Android sem app de mapas, o mesmo lugar abre na página web de um mapa (Bing Maps no
Windows, Google Maps no Android), e `false` quer dizer que nada no aparelho abre nenhum dos dois. Uma
busca em branco e coordenadas que não são um ponto da Terra são erro de quem chama e lançam exceção.
As coordenadas são escritas com ponto nas casas decimais, seja qual for a cultura da pessoa.

Nada é declarado no `Program.cs`. A `OpenUrlPolicy` do app julga os links que o app entrega, que
podem vir de conteúdo, e estes o shell compõe a partir do lugar, então a política não é consultada. No
Android o build lista `geo` nas `queries` de todo app, para que `IsAvailable` diga a verdade.

Todo shell Photon registra `IMaps`. O navegador registra um indisponível, para que uma página que o recebe
seja construída ali e mostre o próprio link para a página web de um mapa.

### Passkeys

*Desde **0.2.0-preview.65***  <!-- eq:since 0.2.0-preview.65 symbol="interface IPasskeys" src="src/eQuantic.UI.Primitives" -->

Uma passkey é um par de chaves que o dispositivo guarda para um relying party: criado uma vez e depois
usado para assinar o desafio desse relying party, para que a pessoa entre com o bloqueio do próprio
dispositivo e sem senha. O `IPasskeys` cria uma e assina com ela. O relying party, o seu servidor,
escreve as opções e verifica a resposta.

```csharp
[Page("/sign-in")]
public sealed class SignInPage(IPasskeys? passkeys = null) : StatefulComponent
{
    private string? _options;
    private string _said = "";

    // Pedidas quando a tela abre, para que o toque comece a cerimônia na hora.
    protected override void OnMount() => _ = Prepare();

    [ServerAction]
    public Task<string> BeginSignIn() => RelyingParty.RequestOptionsAsync();   // a sua biblioteca de Web Authentication

    [ServerAction]
    public Task<bool> FinishSignIn(string credential) => RelyingParty.VerifyAsync(credential);

    private async Task Prepare()
    {
        if (passkeys is not { IsAvailable: true }) return;
        var options = await BeginSignIn();
        SetState(() => _options = options);
    }

    private async Task SignIn()
    {
        if (passkeys is null || _options is not { } options) return;
        var result = await passkeys.AuthenticateAsync(options);   // a primeira coisa que o toque faz
        var signedIn = result.Outcome == PasskeyOutcome.Succeeded && await FinishSignIn(result.Credential!);
        var next = await BeginSignIn();
        SetState(() =>
        {
            _said = signedIn ? "Welcome back." : "Not signed in.";
            _options = next;
        });
    }

    public override VisualNode Build(ComponentContext context) =>
        Column(gap: Space.S3, children: [
            Button("Sign in with a passkey", onPressed: () => _ = SignIn()),
            Text(_said, TypeRole.BodyM),
        ]);
}
```

**O JSON do relying party, na ida e na volta.** As opções são o JSON de Web Authentication do W3C
que a biblioteca do seu servidor escreve (fido2-net-lib no .NET, SimpleWebAuthn, py_webauthn),
sozinho ou dentro de um membro `publicKey`, e o `Credential` é o JSON que ela verifica
(`RegistrationResponseJSON` do `CreateAsync`, `AuthenticationResponseJSON` do `AuthenticateAsync`). O
componente só passa o texto nos dois sentidos, e nunca encontra um campo, uma string base64url nem um
`ArrayBuffer`.

**Peça as opções quando a tela abrir.** O Safari só roda uma cerimônia dentro do gesto da pessoa, e
uma server action aguardada entre o toque e a chamada pode gastá-lo. O Safari então recusa do mesmo
jeito que recusa uma pessoa que desistiu, e a página lê `Cancelled`. Peça quando a tela abrir, comece
a cerimônia logo no toque e peça de novo depois de cada cerimônia, porque um desafio vale para uma só.
E vale só por um tempo: uma tela que guarda as opções enquanto fica parada as renova num relógio
(`IClock`), dentro do tempo de vida que o relying party dá a um desafio, e não começa cerimônia com
opções mais velhas que isso, porque o servidor recusaria a resposta e uma passkey criada para ela
ficaria no dispositivo sem nada que a registre. A página `/passkeys` do sample do dashboard faz as duas
coisas.

| Desfecho | O que aconteceu |
|---|---|
| `Succeeded` | O `Credential` traz o JSON para o servidor verificar |
| `Cancelled` | A pessoa desistiu, ou a cerimônia expirou (o Web Authentication informa as duas coisas do mesmo jeito, de propósito), ou no Safari um gesto gasto |
| `AlreadyRegistered` | Uma criação que o dispositivo recusou porque guarda uma passkey que as opções excluíram: deixe a pessoa entrar com ela |
| `Failed` | Qualquer outra recusa: opções que não são o JSON, um relying party que não bate com o endereço da página |
| `Unavailable` | Este host não consegue rodar uma cerimônia. É o zero do desfecho, então um resultado que ninguém preencheu nunca vira um login |

Um cancellation token passado a qualquer das duas chamadas aborta a cerimônia, que então responde
`Cancelled`.

**Onde roda.** No navegador, num contexto seguro: uma página https, ou localhost durante o
desenvolvimento. Fora dele, `IsAvailable` é `false`. A renderização no servidor recebe uma ausente, e
os shells nativos ainda nenhuma: Apple, Android e Windows a realizam na
[#1018](https://github.com/eQuantic/equantic-ui/issues/1018),
[#1019](https://github.com/eQuantic/equantic-ui/issues/1019) e
[#1020](https://github.com/eQuantic/equantic-ui/issues/1020).

**Verificar é com o servidor.** O dispositivo cria e assina, e nada no SDK confere uma assinatura ou
uma atestação. A página `/passkeys` do sample do dashboard mostra a ida e a volta com um relying party
que só confere se o desafio dele voltou, e diz isso na própria página.

#### No Windows

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class WindowsPasskeys" src="src/eQuantic.UI.Native.Shell.Windows" -->

Um app Photon no Windows cria e usa um passkey pelo prompt que o sistema desenha, que alcança o
Windows Hello, uma chave de segurança e um telefone, como um navegador no mesmo PC alcança ([#1020](https://github.com/eQuantic/equantic-ui/issues/1020)).
A página é a mesma: o JSON do relying party entra, o JSON dele sai, e os desfechos são os mesmos.

- **As opções nomeiam o relying party**: o `rp.id` de uma criação e o `rpId` de uma entrada. Um
  navegador usa o domínio da página quando eles faltam; um app desktop não tem página, então opções
  sem eles terminam em `Failed`. A biblioteca do relying party escreve o id quando sabe o seu domínio.
- **A origem é a do próprio relying party.** O client data que o autenticador assina traz `https://`
  e o id do relying party como origem, que é o que a biblioteca do servidor deve esperar.
- **A janela continua desenhando.** A cerimônia roda numa thread própria, com o prompt pertencendo
  à janela do app.

## Respostas que não ficam paradas

`ILocation`, `IMotionSensor` e `INetworkStatus` são as que MUDAM de resposta, então devolvem um
`IDisposable` do `Subscribe` em vez de um valor. Descarte-o quando o componente sair, ou a assinatura
sobrevive àquilo que ela atualizava.

O `INetworkStatus` reporta **alcançabilidade como a plataforma a enxerga**, não uma promessa de que
um host específico vai responder. Um app mostrando um "online" velho é pior que um que não diz nada.

O `IClock` é aquele cuja resposta é SÓ mudança, e é do que uma tela que avança sozinha precisa:
um carrossel, um contador ao vivo, um status que faz polling. Todo o resto aqui reage a algo que uma
pessoa fez.

```csharp
public sealed class Carousel(IClock clock) : StatefulComponent
{
    private IDisposable? _tick;
    private int _slide;

    protected override void OnMount() =>
        _tick = clock.Every(TimeSpan.FromSeconds(4), () => SetState(() => _slide = (_slide + 1) % 3));

    protected override void OnUnmount() => _tick?.Dispose();
}
```

O par é o contrato: o `OnMount` assina, o `OnUnmount` descarta, e sem a segunda metade cada navegação
deixa um timer rodando contra um componente que ninguém mais vê. No SERVIDOR o relógio nunca dispara,
e essa é a resposta certa em vez de uma que falta: um servidor renderiza um frame, então o primeiro
paint é o estado com que o componente foi construído e o tique começa na hidratação. Um telefone que
passou dez minutos no bolso volta com UM tique, nunca com seiscentos.

É um relógio PERIÓDICO e não um relógio de frame, de propósito. O que se move a cada frame usa o
[relógio de frames](#o-relógio-de-frames), `IFrameTicker`, e a maior parte do movimento não usa
nenhum dos dois: o `Transition` de um estilo o anima.

## Permissões

`PermissionState` tem quatro respostas, e a terceira é a que os apps esquecem:

- `NotDetermined`: nunca perguntado. Perguntar mostra o prompt do sistema.
- `Granted`.
- `Denied`: recusado, e **perguntar de novo não faz nada**. Só os ajustes do sistema podem mudar
  isso, então um botão que repergunta é um botão que não faz nada; mande a pessoa para os ajustes.
- A plataforma também pode reportar uma restrição que o usuário não consegue levantar de jeito nenhum.

No nativo, os textos que o SO mostra no prompt vêm do builder, no `Program.cs`:

```csharp
builder.Capabilities.UseCamera("Escaneie um código de barras para adicionar um item.");
```

O build lê isso para o manifesto da plataforma (`Info.plist`, o manifesto do Android), então a razão
que o usuário lê é declarada uma vez, no app. Ela precisa ser uma constante.

> **Cruza por NOME, nunca por ordinal.** O manifesto casa pela string da capacidade. Por ordinal, um
> valor inserido no meio de um enum transformaria Location em Motion num manifesto publicado: o build
> verde, e o app pedindo a permissão errada.

### O estado da rede não pergunta a ninguém

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="AsksNobody" src="src/eQuantic.UI.Native.Generators" -->

O `INetworkStatus` precisa de uma permissão no Android, que a concede na instalação do app e não a mostra a ninguém. Por
isso o método não recebe motivo:

```csharp
builder.Capabilities.UseNetworkStatus();   // sem motivo: ninguém chega a ver um
```

Sem a linha, o Android recusa a primeira leitura do estado da rede. Um iPhone, um Mac e o Windows não pedem nada, e a
linha não muda nada neles.

### Uma capacidade espera a sua API

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="NoApiUsesIt" src="src/eQuantic.UI.Native.Generators" -->

Uma capacidade só é declarada quando uma API do SDK a usa. `Microphone`, `PhotoLibraryAdd`, `Contacts` e
`Notifications` ainda não têm nenhuma, então `builder.Capabilities.Use(DeviceCapability.Contacts, …)` faz o build
falhar com [`EQ3008`](Diagnostics-pt-BR), que nomeia a capacidade: a App Review e o Google Play rejeitam um app que
pede uma permissão que não usa. Cada uma volta com a sua API.

Um app cujo próprio código de plataforma usa uma delas declara a permissão de cada plataforma: a frase da Apple com
`builder.Bundle.Key("NSMicrophoneUsageDescription", "…")`, e a do Android com o atributo do .NET
for Android, `[assembly: Android.App.UsesPermission(Android.Manifest.Permission.RecordAudio)]`.

## Qual shell responde

Um componente nunca pergunta em que alvo está. Quem escolhe os alvos ainda precisa saber o que cada
um entrega, então esta é a resposta por contrato, para os shells nativos:

<!-- eq:shell-realizations -->
| Contrato | macOS | iOS | Android | Windows |
|---|---|---|---|---|
| `IPhotoLibrary` | ✓ | ✓ | ✓ | ✓ |
| `ICamera` | ✓ | ✓ | ✓ | indisponível |
| `ILocation` | ✓ | ✓ | ✓ | indisponível |
| `IBiometrics` | ✓ | ✓ | ✓ | indisponível |
| `IMotionSensor` | ✓ | ✓ | ✓ | indisponível |
| `INetworkStatus` | ✓ | ✓ | ✓ | ✓ |
| `ITextClipboard` | ✓ | ✓ | ✓ | ✓ |
| `IAppStorage` | ✓ | ✓ | ✓ | ✓ |
| `ISecretStore` | ✓ | ✓ | ✓ | ✓ |
| `IDeepLinks` | ✓ | ✓ | ✓ | ✓ |
| `IAppLifecycle` | ✓ | ✓ | ✓ | ✓ |
| `IFileDialogs` | ✓ | `null` | `null` | ✓ |
| `IFileSaver` | ✓ | `null` | `null` | ✓ |
| `IFilePicker` | `null` | `null` | `null` | ✓ |
| `IWorkspace` | ✓ | `null` | `null` | ✓ |
| `IUrlLauncher` | ✓ | ✓ | ✓ | ✓ |
| `IPasskeys` | `null` | `null` | `null` | ✓ |
| `IMaps` | ✓ | ✓ | ✓ | ✓ |

- **✓**: o shell tem uma realização. Se ESTA máquina tem o hardware continua sendo a resposta do
  próprio contrato: `IMotionSensor.IsAvailable` é `false` num Mac, que tem a API e não tem o sensor.
- **indisponível**: o shell registra um objeto cujo `IsAvailable` é sempre `false`, então uma página
  escrita para um telefone ainda se constrói ali e mostra o seu ramo "não neste dispositivo".
- **`null`**: o shell não registra nada, e o serviço resolve para `null`. `IFileDialogs` e
  `IWorkspace` são contratos de desktop, e esta é a resposta deles num telefone.

O `IPasskeys` não tem linha: nenhum shell nativo o realiza ainda, então ele resolve para `null` em
cada um até a [#1018](https://github.com/eQuantic/equantic-ui/issues/1018),
a [#1019](https://github.com/eQuantic/equantic-ui/issues/1019) e a
[#1020](https://github.com/eQuantic/equantic-ui/issues/1020). E o `IFileSaver` é `null` nos telefones até a [#782](https://github.com/eQuantic/equantic-ui/issues/782) realizar o seletor de exportação deles.

O navegador é [a próxima seção](#o-web).

### A câmera num telefone

`ICamera` responde no Android como responde no iOS (*Desde 0.2.0-preview.62*).

```csharp
public sealed class ScanPage(ICamera? camera) : StatefulComponent
{
    private ICameraSession? _session;

    private async void StartAsync()
    {
        if (camera is null) return;
        var session = await camera.StartPreviewAsync();   // pergunta enquanto o sistema ainda pergunta, null quando recusado
        SetState(() => _session = session);
    }

    public override VisualNode Build(ComponentContext context) =>
        CameraPreview(_session, 320, 320, cornerRadius: new CornerRadii(24), label: "Scanner");
}
```

- **A permissão está dentro de `StartPreviewAsync`.** Ele mostra o aviso do sistema sempre que o
  sistema ainda mostra um, e responde `null` quando a pessoa recusa. `Permission` lê `Denied` só
  quando perguntar de novo não mostraria nada, que é o que a palavra quer dizer em todo alvo: no iOS
  isso é a primeira recusa, e no Android 11 em diante é a segunda, então depois de uma recusa ali
  ele ainda lê `NotDetermined` e uma segunda pergunta mostra o aviso. O Android só diz "concedida"
  ou "não": o shell lembra a última resposta, e é isso que separa uma permissão nunca pedida de uma
  recusada de vez.
- **Os quadros chegam como pixels**, em pé para o jeito como o dispositivo está sendo segurado. O
  preview é um nó comum: ele recorta, aceita raio de canto e fica por baixo do que for desenhado
  sobre ele.
- **`Capture()`** devolve o quadro que está na tela como uma imagem codificada (`image/jpeg` no
  Android).
- **A câmera fecha quando a app sai da tela** e abre de novo quando ela volta, na mesma sessão. Uma
  app que está só pausada e ainda à vista, ao lado de outra janela ou debaixo de um aviso do
  sistema, mantém o preview.

## O web

O browser realiza o que honestamente consegue (fotos e [arquivos](#escolher-arquivos) por um file input; câmera, localização e rede
pelas APIs web deles; uma [passkey](#passkeys) pelo Web Authentication, num contexto seguro) e
registra o resto como **indisponível em vez de ausente**, para que uma página
que tome uma delas ainda receba um objeto e mostre o fallback, em vez de falhar ao construir.

Uma página toma o que precisa pelo construtor em todos os alvos:

```csharp
public sealed class ProfilePage(IPhotoLibrary photos) : StatefulComponent
{
    public override VisualNode Build(ComponentContext context) =>
        photos.IsAvailable ? Button(child: "Escolher uma foto", onPressed: Pick) : Text("Sem biblioteca aqui");
}
```

No nativo o `ActivatorUtilities` resolve. No browser o construtor transpilado resolve sozinho, pelo
NOME da interface: um tipo C# não existe em tempo de execução lá, mas `IPhotoLibrary` como string
existe, e os dois lados concordam nisso.

Seja qual for a forma do construtor: uma seção escrita com um primary constructor,
`PairLoop(IClock clock)`, resolve o seu relógio como uma escrita por extenso.

E ninguém passa mesmo. A dependência sai do construtor emitido, então sai também do LOCAL DA
CHAMADA e da factory gerada: `Quark(mood, size)` é a assinatura inteira que quem chama vê, e
`new Quark(clock, mood, size)` em C# descarta o relógio na saída em vez de empurrar cada argumento
seguinte uma casa adiante. A regra é perguntada ao modelo, não adivinhada de um nome:
um parâmetro de construtor cujo tipo é uma INTERFACE é uma dependência, todo o resto é dado que quem
chama passa. Um componente toma aquilo que desenha (um rótulo, uma variante, um callback) e nenhum
desses é jamais uma interface. (`IReadOnlyList<T>` e `IEnumerable<T>` são dado, explicitamente.)

### Uma interface que é um valor

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class NotAServiceAttribute" src="src/eQuantic.UI.Primitives" -->

Um componente também recebe valores escritos contra uma interface: a regra por onde passam as edições de um campo, a
forma como uma linha desenha a sua marca. Só a interface pode dizer que é um valor, e ela diz, com `[NotAService]`:

```csharp
[NotAService]
public interface IRowMark
{
    VisualNode Draw(string name);
}

public sealed class PersonRow(string name, IRowMark mark) : StatelessComponent
{
    public override VisualNode Build(ComponentContext context) => Row(gap: Space.S2, children: [mark.Draw(name), Text(name)]);
}
```

`PersonRow(name, new Initials())` entrega o valor, no C#, na factory e no navegador. As interfaces do SDK que um
componente recebe assim, `ITextInputFormatter` entre elas, já trazem a marca. Uma que estende uma interface marcada
diz isso de novo por si.

Uma página é construída pelo container, então ele lhe entrega o `IRowMark` que o app registra, como lhe entrega um
serviço. Um componente que desenha a página passa um a ela.

### Uma classe sua para uma capacidade

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class CapabilityRegistrations" src="src/eQuantic.UI.Compiler" -->

A classe que você registra para uma interface do SDK responde por ela em todo lugar: no servidor, no Photon e no navegador.

```csharp
builder.Services.AddSingleton<IAnalytics, LoggedAnalytics>();

public sealed class LoggedAnalytics : IAnalytics
{
    public void Track(string eventName, Dictionary<string, object?>? data = null) => Console.WriteLine(eventName);
}
```

Uma página que recebe `IAnalytics` ganha o `LoggedAnalytics`, e um componente da biblioteca que pede uma capacidade por conta
própria também: o `CookieConsent` lê o `IConsent` que você registra, o `FileUpload` o `IFilePicker` e o `IUploads`, o `Markdown`
o `ITextClipboard`. O tempo de vida é o que você escreve, e a ordem em relação ao `AddUI()` não importa com `AddSingleton`,
`AddScoped` ou `AddTransient`.

**Uma resposta só do servidor** é uma classe marcada com `[ServerOnly]`. O navegador responde então com a classe dele, como se você
não tivesse registrado nada:

```csharp
[ServerOnly]
public sealed class SessionStorage(IHttpContextAccessor requests) : IAppStorage { … }
```

Uma classe sem a marca vai para o navegador, então uma que lê um arquivo ou recebe a requisição falha o build, e a mensagem diz a
marca. O mesmo vale para um registro cuja classe o build não consegue saber,
[`EQ2116`](Diagnostics-pt-BR#eq2116--um-serviço-do-próprio-app-no-browser): duas classes para uma capacidade, a de um pacote ao lado de uma sua inclusive, ou uma classe entregue
por uma factory ou uma instância. Registre a própria classe.

O que o build lê é `AddSingleton`, `AddScoped`, `AddTransient` e as suas formas `TryAdd`, nos seus fontes. Um `TryAdd` conta onde o
build consegue saber que ele roda antes do `AddUI()`, e uma factory que só diz a interface deixa a classe do navegador respondendo.

## Um componente no meio de uma árvore

*Desde **0.2.0-preview.18***  <!-- eq:since 0.2.0-preview.18 symbol="class CapabilityScope" -->

```csharp
public sealed class CopyButton : StatelessComponent
{
    public override VisualNode Build(ComponentContext context) =>
        context.GetService<ITextClipboard>() is { } clipboard
            ? IconButton(Icons.Copy, "Copy", onPressed: () => clipboard.Write(_code))
            : new Box();   // sem área de transferência aqui: desenhe nada, não um botão morto
}
```

A injeção por construtor continua sendo a melhor resposta onde ela cabe: explícita, testável, legível
na assinatura. Mas ela só alcança a PÁGINA. Sem isto, tudo abaixo precisa receber a mesma coisa na
mão: um cartão com um botão de copiar precisa de um `ITextClipboard`, então o artigo acima dele
carrega um que nunca usa, e a seção acima daquela também carrega. Um componente que ganha uma
necessidade força uma edição em cada ancestral entre ele e a página.

O `context.GetService<T>()` responde nulo quando o alvo não tem a capacidade, que é a resposta que
quem chama qualquer capacidade tem que tratar de qualquer forma.

De ONDE ele resolve é assunto do host: o SSR usa o container da REQUISIÇÃO (então um registro scoped
funciona e os registros da própria página vencem), o browser usa o seu, que uma página só baixa
quando pede um, e um app Photon usa o do shell. O componente faz a mesma pergunta em todo lugar.

## Onde não há contexto

*Desde **0.2.0-preview.33***  <!-- eq:since 0.2.0-preview.33 symbol="protected T? GetService<T>()" src="src/eQuantic.UI.Primitives/Nodes/UiComponent.cs" -->

```csharp
public sealed class PairLoop : StatefulComponent
{
    private IDisposable? _tick;

    protected override void OnMount() =>
        _tick = GetService<IClock>()?.Every(Beat, () => SetState(() => _step++));

    protected override void OnUnmount() => _tick?.Dispose();
}
```

`OnMount` é onde uma inscrição pertence. Ele roda uma vez, na instância que o reconciler mantém, e
faz par com `OnUnmount`, que é o que impede uma página abandonada de seguir tiquetaqueando. Ele não
recebe `ComponentContext`, e é por isso que o componente tem um acessor próprio, e a inscrição fica
fora do `Build`, o único método que o framework chama repetidamente.

O acessor no componente responde exatamente o que `context.GetService<T>()` responde, de qualquer
lugar do componente: um hook de ciclo de vida, um handler de evento, o próprio `Build`.

## O que uma capability ausente faz

*Desde **0.2.0-preview.33***  <!-- eq:since 0.2.0-preview.33 symbol="public static T Require<T>" src="src/eQuantic.UI.Primitives/Nodes/CapabilityScope.cs" -->

O C# já diz, então o framework lê em vez de perguntar de novo:

| Escrito | Num alvo que tem | Num alvo que não tem |
|---|---|---|
| `IClock clock` | a capability | um erro nomeando a capability e o componente |
| `IClock? clock` | a capability | `null`, para o componente tratar |

Um parâmetro não anulável é o componente prometendo que não funciona sem, então um `null` entregue a
ele falha depois, dentro de código que nunca menciona capabilities, no único alvo em que a tela está
quebrada. A mensagem nomeia qual capability, qual componente, e as duas saídas: registrar no host, ou
declarar o parâmetro anulável. Os dois alvos dizem isso, senão o browser seria o permissivo e o bug
só existiria lá.

Um arquivo com nullable desligado não dá sinal nenhum, então uma capacidade que falta lá é `null`,
para o componente tratar.

## Entregando uma num teste

*Desde **0.2.0-preview.33***  <!-- eq:since 0.2.0-preview.33 symbol="public static IDisposable With<T>" src="src/eQuantic.UI.Primitives/Nodes/CapabilityScope.cs" -->

```csharp
using var _ = CapabilityScope.With<IClock>(fake);

var owner = new ComponentBoundary().Owner();
owner.Build(new PairLoop(), new ComponentContext(theme), WindowSizeClass.Compact, rebuildAll: true);
owner.EndFrame();
```

Uma capability, sobre o que já estiver em vigor, devolvida no dispose. Aninhar compõe. A seção
monta quando o frame que a construiu termina, então o `OnMount` dela pede o relógio dentro do escopo
(*Desde 0.2.0-preview.64*), e um teste nunca chama o `NotifyMounted`: só o dono da árvore chama. O
dono vem de `new ComponentBoundary().Owner()` (*Desde 0.2.0-preview.68*), que lhe entrega a fronteira de erro pela qual todo alvo constrói, então um build que lança é contido e reportado como no app.

## Renderizando no servidor

*Desde **0.2.0-preview.13***  <!-- eq:since 0.2.0-preview.13 symbol="class AbsentCapabilities" -->

A mesma página tem que ser **renderizável no servidor**, e o servidor não tem câmera. Toda capacidade
resolve lá para uma realização AUSENTE: ela se reporta indisponível e não devolve nada.

Sem isso a página não poderia nem ser construída: nenhum construtor que o container conseguisse
satisfazer, e a requisição terminaria em 500. A única página que faz algo seria a única página que
um crawler nunca vê, e o visitante esperaria o JavaScript só para ouvir que a página existe.

Ausente, deliberadamente, e não simulado. Não há câmera num datacenter e o `localStorage` do visitante
está na máquina do visitante, então um dublê no servidor seria pior que a falha: a página renderizaria
uma coisa, o browser hidrataria outra, e a divergência seria creditada ao reconciliador. A página toma
o ramo de disponibilidade que ela já precisa ter, e a capacidade real do boot do cliente substitui o
fallback no primeiro render do cliente.

Isso vale para tudo o que a página decide a partir da resposta, atributos e texto incluídos. Um
botão escrito `Disabled = saver is not { IsAvailable: true }` chega do servidor desabilitado, e a
hidratação mantém o elemento que o servidor escreveu enquanto lhe dá os atributos e o texto do
browser: assim que a página roda onde um arquivo pode ser salvo, o botão fica habilitado, sem
esperar um segundo render.

O `INetworkStatus` é a exceção, e a exceção é o ponto: reportar offline gravaria o banner de offline
no markup que todo crawler e todo primeiro paint veem, para visitantes que acabaram de provar que
estão online ao buscar a página. Ele responde online.

O `IFileSaver` é a exceção no sentido contrário: o saver ausente reporta `IsAvailable` como `false`
e LANÇA quando é chamado, com o motivo. Um seletor que não escolhe nada aparece como "nada escolhido
ainda", o que é verdade; um salvar que não fizesse nada diria à página que a pessoa tem um arquivo que
nunca recebeu. Uma página que recebe um ainda renderiza, já que só a chamada falha, e uma chamada
pertence a um handler de pressionar, que roda no navegador.

> Registrado com `TryAdd`, então um app com uma resposta genuína no servidor (um armazenamento
> respaldado pela sessão do usuário) registra o dele, marcado com `[ServerOnly]`, e vence.
