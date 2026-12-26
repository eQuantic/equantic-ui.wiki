# Photon: o motor GPU nativo

> 🌐 Esta página em: [English](Photon) · **Português** · [Español](Photon-es) · [Français](Photon-fr) · [Deutsch](Photon-de)

O **Photon** roda um app eQuantic.UI numa janela nativa. Os componentes são os que a web desenha, e o
Photon os desenha pixel a pixel na GPU (Metal no macOS e no iOS, Vulkan no Android e no Windows), sem
WebView e sem Skia.

```bash
dotnet new equantic-native -n Notes
cd Notes
dotnet run
```

O `dotnet run` abre uma janela nesta máquina. O app do template são dois arquivos: o `Program.cs`
declara o app, e o `AppShell` é a raiz dele, o mesmo tipo de componente de que uma página web é feita.

```csharp
public partial class Program
{
    public static PhotonApplication CreateApp(string[] args)
    {
        var builder = PhotonApplication.CreateBuilder(args);
        builder.UseTheme(PhotonTheme.Instance);
        builder.Configure(photon =>
        {
            photon.Title = "Notes";
            photon.Width = 900;
            photon.Height = 620;
        });
        return builder.Build().UseRoot<AppShell>();
    }
}

public sealed class AppShell : StatefulComponent
{
    private int _count;

    public override VisualNode Build(ComponentContext context) =>
        Box(new BoxStyle { Width = SizeValue.Fill, Height = SizeValue.Fill, Background = context.Theme.Background },
            Column(gap: Space.S4, main: MainAlign.Center, cross: CrossAlign.Center, children:
            [
                Text("Notes", TypeRole.Heading),
                Text($"Pressed {_count} times"),
                Button("Count up", onPressed: () => SetState(() => _count++)),
            ]));
}
```

Sob `dotnet watch run`, uma edição no `Build` redesenha a janela com o estado intacto
([Hot reload](#hot-reload-dotnet-watch-run-e-o-app-acompanha)).

O resto da página é o que é próprio de um app nativo: [a janela, e o voltar e o teclado de um
telefone](#os-shells-o-photon-numa-janela-de-verdade), [rodar num simulador](#correr-num-simulador-ou-emulador-hoje),
[desenhar os próprios pixels](#desenhar-os-próprios-pixels-canvas), [movimento](#movimento-que-quer-dizer-o-que-diz),
[publicar um app macOS](#publicar-um-app-macos-o-bundle-app) e
[o que um leitor de tela ouve](#acessibilidade-a-árvore-de-semântica). Como o motor desenha, da
arquitetura aos shaders e aos números a que ele se prende, está em
[Detalhes internos do motor Photon](PhotonInternals-pt-BR).

## A trilha nativa é experimental na 1.0

A 1.0 promete a trilha web: uma app escrita contra ela continua compilando e respondendo igual por
toda a linha 1.x. A trilha nativa ainda não é prometida (*Desde 0.2.0-preview.64*). Os assemblies
dela, todo `eQuantic.UI.Native.*`, levam o `[Experimental("EQX0001")]` do .NET, e a API deles pode
mudar numa versão minor.

Uma app construída com o `eQuantic.UI.Sdk.Native` não escreve nada por isso. Escolher o SDK nativo é
escolher a trilha, então o SDK suprime o EQX0001, e um publish avisa uma vez. Um projeto que não é
uma app Photon e usa um assembly nativo falha o build com EQX0001 até dizer, no próprio projeto, que
é isso mesmo:

```xml
<NoWarn>$(NoWarn);EQX0001</NoWarn>
```

Os componentes que uma app Photon coloca são os do contrato, os mesmos que a web desenha. O que a
promessa ainda não cobre é como a trilha nativa os desenha, e a API própria da trilha.

## Os shells: o Photon numa janela de verdade

**macOS** (`eQuantic.UI.Native.Shell.MacOS`): uma NSWindow hospedando uma CAMetalLayer, **zero pacotes de terceiros**, apenas bindings finos e tipados de `objc_msgSend` para o AppKit. O backend Metal codifica cada frame direto no drawable da camada (cache de pipeline por formato de pixel, BGRA8Unorm para janelas); o `PhotonHost.RenderScale` rasteriza em `backingScaleFactor` enquanto layout/entrada ficam em dp (retina). Eventos de mouse/rolagem/teclado do SO entram no pipeline de entrada comum, então os visuais de toque, os diffs de hover e os menus ancorados se comportam exatamente como nos testes. Texto San Francisco de verdade e ícones de pacote de verdade renderizam na tela. Dois modos sem tela não precisam de janela nenhuma: `--Eq:Photon:MaxFrames 120` apresenta essa quantidade de frames e sai, e **`--Eq:Photon:ScreenshotPath out.png`** (com `--Eq:Photon:Mode Dark` para a outra paleta) renderiza UM frame assentado pelo backend de referência com as mesmas métricas do CoreText. Esse é o passo de screenshot do CI, e o jeito de conferir uma passada de fidelidade contra um handoff de design. Chamar `Run()` fora da thread principal diz isso em termos de .NET, em vez de morrer dentro do AppKit. Redimensione a janela à vontade: o host adota o viewport com todo o estado intacto.

**Nenhum dos dois modos sem tela diz que a app funcionou, e vale entender isso antes de montar uma
verificação em cima de um deles.** Um componente que rebenta é CONTIDO — a subárvore dele é
substituída por uma superfície vermelha pequena e a app segue, que é o que uma app publicada deve
fazer. Todo sinal automatizado fica do lado da contenção: os frames são apresentados, o código de
saída é zero, e a contagem de acessibilidade SOBE, porque a superfície de contenção tem texto
próprio.

Por isso o resumo de frames nomeia o que foi contido:

    [photon] frames presented: 6 — CONTAINED: TitleBar

Nomes, não contagem: um componente que rebenta rebenta em todo frame, portanto uma contagem reporta a
taxa de frames e enterra o único facto que interessa. Sai nos dois modos sem tela, e o
`--Eq:Photon:StrictRender true` faz o processo sair diferente de zero enquanto algo estiver contido —
desligado por omissão, porque conter é o certo numa app publicada e o código de saída não é onde um
utilizador fica a saber disso, e ligado para um self-test ou um portão de CI, onde é o contrário.

**iOS** (`eQuantic.UI.Native.Shell.iOS`): o `PhotonApp.Run` é o ponto de entrada; o mesmo motor apresenta pelo Metal.

O app roda sob o ciclo de vida de cenas, sem o qual um app compilado com o SDK do iOS 27 não abre, e no
Xcode 27 todo app é compilado com esse SDK, seja qual for o pack do .NET resolvido. O SDK declara o
manifesto de cenas no Info.plist do app e o `PhotonSceneDelegate` do shell é dono da janela, então o
app não escreve delegate nem chave de plist. A tela vive com o processo, não com a cena: quando o
sistema desconecta uma cena em segundo plano e conecta outra, o app volta na página em que estava, com
o seu estado. Em segundo plano o shell não desenha nada, e o primeiro quadro na volta é novo.

**Android** (`eQuantic.UI.Native.Shell.Android`): o app fornece o `CreateApp` (sem `Main`); a apresentação vai pelo **Vulkan** (o backend Reference é o fallback).

O host vive com a ACTIVITY, não com a superfície dela. O Android destrói a superfície toda vez que o
app sai da tela (Home, outro app na frente, a tela apagando), e o shell então libera só o que
apresentava nela: a swapchain, a janela, o backend. O app volta na tela em que estava, com o seu
estado. Uma rotação, uma troca para o modo escuro, um teclado conectado ou uma mudança de densidade
também não recriam a activity: o launcher gerado as declara como suas, e o host segue o novo tamanho,
a nova paleta e a nova escala. A swapchain é refeita no novo tamanho da janela e declara as suas
imagens em pé, para que o compositor as gire até o painel: um telefone girado com o app na frente
mostra a mesma tela, desenhada do lado certo e preenchendo a janela.

### O voltar do sistema

O voltar da plataforma fecha o que está aberto. Toda camada que se dispensa já liga o Escape (um
`Dialog` dispensável, um `BottomSheet`, um `Drawer`, um menu ou seletor aberto, o detalhe compacto
de um `ListDetail`). O `PhotonHost.Back()` executa essa ligação, e o `PhotonHost.CanGoBack` diz se
existe uma. Um campo dentro de uma camada sai junto com ela. Uma edição em andamento não toma o
voltar, e um anel de foco sozinho também não, como um `TextField` focado não segura o voltar no
Flutter: num telefone o teclado já gastou o primeiro voltar para descer, mantendo o cursor, e um
voltar que depois só tirasse o cursor ou o anel pareceria um toque engolido.

Um app que declara o voltar preditivo é consultado ANTES de o gesto terminar: o sistema desenha a
tela inicial sob o dedo quando o app não se registrou para o voltar. Por isso o shell se registra só
enquanto o `CanGoBack` é verdadeiro, relendo-o depois de cada quadro; sem nada aberto, o voltar é do
sistema e sai do app, como em todo app Android. A activity de launcher gerada declara o voltar
preditivo, então o app não escreve nada para isso, e o Android 14 em diante lê essa declaração. O
Android 12 e anteriores entregam a TECLA de voltar, e o Android 13 também, porque só lê a declaração
na application, onde o .NET for Android não tem atributo para escrevê-la. O shell leva a tecla ao
mesmo `Back()`, de modo que um toque nunca é tratado duas vezes.

### O teclado do telefone

Tocar num `TextEntry` (um `TextInput`, um `SearchField`), numa superfície de código ou numa planilha
num telefone abre o teclado da plataforma, e o fim da edição o fecha. O app não escreve nada para isso:
o campo que ele já tem é o que o teclado edita.

O teclado de um telefone edita um DOCUMENTO em vez de mandar teclas: ele lê o texto em volta do cursor,
troca a palavra que autocorrigiu, marca a palavra para a qual está sugerindo, recebe um deslize ou um
ditado. Por isso os shells entregam ao host o novo estado inteiro do campo, um `TextEditingValue` (o
texto, a seleção e a composição, com os nomes do Flutter), pelo `PhotonHost.UpdateEditingValue`, e o
app ouve o texto novo uma vez, pelo `OnChanged`, como na digitação. A palavra sendo composta está NO
valor e é desenhada sublinhada, então uma busca filtra enquanto a palavra é digitada. Um app que
reescreve o valor (uma máscara, um limite de tamanho) encerra a composição, e o teclado é avisado. O
`TextInputSession` mantém os dois em sincronia: depois de cada quadro ele diz se o teclado abre,
recomeça em outro campo, fecha ou recebe um valor que o app mudou, e nunca devolve ao teclado uma
edição que o próprio teclado fez. Uma superfície de código e uma planilha guardam o texto para si e
recebem as teclas e o texto confirmado do teclado, como num desktop, então código nunca é
autocorrigido.

A área do teclado é o `PhotonHost.ViewInsets`, o `MediaQuery.viewInsets` do Flutter. A árvore é
disposta acima dela, a área segura que ela cobre conta uma vez só, e um quadro disposto mais baixo que
o anterior (o teclado subindo, uma rotação, uma tela dividida) rola o campo sendo editado para o que
sobrou. Onde nada rola (um formulário que não cabe no que o teclado deixa, um telefone deitado), a tela
sobe até o campo aparecer, como o Android faz com uma janela sem nada para rolar, e volta quando o
teclado desce. Um campo dentro de um `ScrollView` é o `ScrollView` que traz à vista, e um campo que a
pessoa rola para baixo do teclado fica lá, como no Flutter. Coloque um formulário num `ScrollView`
quando o topo dele precisar continuar ao alcance durante a edição de um campo.

A tecla de ação do teclado numa linha única (Concluído) envia o campo, como o Enter, e depois guarda o
teclado junto com a edição.

- **Android**: a surface view responde ao teclado com uma conexão de entrada sobre um espelho do campo,
  descrito a ele: um campo que esconde o que é digitado não é aprendido nem sugerido, uma linha única
  termina na tecla Concluído do teclado, e uma superfície de código ou uma planilha não é um documento.
  O primeiro voltar esconde o teclado e o campo mantém o cursor, e um toque nele traz o teclado de
  volta. O voltar com o teclado abaixado fecha uma camada aberta ou sai do app, como faz a partir de um
  campo nativo ([O voltar do sistema](#o-voltar-do-sistema)).
- **iOS**: uma text view invisível no cursor recebe o teclado, então o UIKit roda a autocorreção, as
  sugestões, o ditado e a composição sobre ela como faz com os próprios campos, e a barra de candidatos
  aparece no campo.
- Um teclado físico ligado a um telefone ou a um tablet chega ao host como num desktop: setas, Tab,
  Escape e os atalhos do app, e o acento de uma tecla morta se junta à letra seguinte (´ e depois a
  dá á), o que o Android deixa para o editor e o shell faz. Copiar, recortar e colar dele passam pela
  área de transferência do sistema, o mesmo `ITextClipboard` que o botão de copiar de uma página pede
  ([Capacidades](Capabilities-pt-BR)).

## Hot reload: `dotnet watch run`, e o app acompanha

Rode qualquer app Photon sob `dotnet watch run`, edite um corpo de `Build`, salve, e a janela redesenha
com o novo código e TODO o estado intacto, num tique. Sem comando de SDK, sem configuração: o
encanamento vem em `eQuantic.UI.Native.Components` e todo host se inscreve na construção.

A arquitetura tem formato de hot reload por construção:

- um hot reload reconstrói todo componente no frame seguinte, então um corpo de `Build` remendado
  simplesmente passa a valer ali;
- o estado do componente vive na instância que a posição dele guarda, não nos objetos que uma edição
  substitui, então nada precisa ser migrado. Três cliques de estado de contador sobrevivem a um reload
  porque nada os tocou.

O `PhotonHotReload` (o `[MetadataUpdateHandler]`) fornece a peça que falta, o próprio frame seguinte,
porque uma janela ociosa não apresenta nada e uma atualização de metadados chega sem nenhum evento de
entrada anexado. Ele faz exatamente duas coisas:

1. acorda todo host vivo por um bool que os laços de render já consultam (macOS em até 50ms, os
   telefones no próximo vsync deles), e
2. incrementa uma GERAÇÃO que o host compara **na própria thread de render dele** para descartar os
   caches de conteúdo uma vez (rasterizações de texto, ícones, imagens). As chaves são conteúdo, então
   a maioria das edições passaria longe delas, mas um rasterizador remendado ou um caminho de ícone
   editado é exatamente a edição que uma pessoa faz enquanto ajusta o visual. Nada é mutado pela thread
   do handler.

Edições grosseiras (tipos novos, assinaturas mudadas) cabem ao runtime recusar. O `dotnet watch`
responde a essas com um reinício, o que é correto e não precisa de nada do framework.

Um app que publica com trimming ou ahead of time mantém isso: uma edição chega a um app em execução
pelo startup hook do .NET, que o trimming desliga, e o SDK o deixa ligado no build de Debug que o
`dotnet watch` roda, enquanto a publicação sai com trimming como de costume. Cada edição diz no
console do app quanto tempo levou para chegar à janela:
`[eQuantic.HotReload] drew the edit 12ms after it was applied`.

Mobile: o mesmo registro serve os hosts de iOS e Android (os ticks de vsync deles consultam o mesmo
bool), então o hot reload funciona no SIMULADOR. Um dispositivo físico precisa que o `dotnet watch`
alcance o processo, o que é uma questão de canal de deploy, não de framework.

### Correr num simulador ou emulador hoje

Só o loop de desktop é um comando hoje (`dotnet run`, `dotnet watch run`); os telefones são uma
receita feita à mão. O que funciona, e as armadilhas a conhecer:

- **A verificação de versão do Xcode vem desligada.** O .NET para iOS recusa o build (E0191) a menos
  que o `MAJOR.MINOR` do Xcode instalado seja igual ao que o pack do seu SDK recomenda — uma
  comparação de versão, não uma verificação de capacidade. Instalar o Xcode "certo" também não
  resolve: QUAL pack resolve é decidido pelo manifesto do workload, não pelo Xcode que você tem, e
  uma máquina com o Xcode 27.0 e os packs 26.0, 26.5 e 27.0 ainda resolve o 26.5 e é mandada buscar
  o Xcode 26.6. O SDK define `ValidateXcodeVersion=false` para o TFM iOS, e só quando você não
  definiu: ponha `<ValidateXcodeVersion>true</ValidateXcodeVersion>` no seu csproj para ter a
  comparação de volta. Uma toolchain que genuinamente não consegue construir continua a falhar, com
  o erro da coisa que falhou.
- **Simulador iOS**: `xcrun simctl boot <udid>`, depois
  `dotnet build -f net10.0-ios -r iossimulator-arm64 -c Release` (um build Debug instala um `.app`
  sem assemblies e crasha ao abrir), `xcrun simctl install booted <caminho>.app`,
  `xcrun simctl launch booted <bundle id>`. `Console.WriteLine` NÃO VAI A LADO NENHUM no iOS — leia
  o log unificado (`xcrun simctl spawn booted log show --last 45s --predicate 'processImagePath
  CONTAINS "<App>"'`). Argumentos de launch nunca chegam ao `Main`; a configuração viaja por
  ambiente (`SIMCTL_CHILD_Eq__Photon__MaxFrames=90 xcrun simctl launch …`). Um crash "AOT module … out
  of date" depois de reconstruir um shell é `obj/` e `bin/` velhos do TFM iOS — apague-os.
- **Emulador Android**: arranque com **`-gpu host`** — com `swiftshader_indirect` não há Vulkan, o
  Photon cai no backend Reference (software), a thread de UI fica a 100% e todo pedido de
  acessibilidade expira. Construa `-c Debug -p:EmbedAssembliesIntoApk=true` (senão o APK não leva
  assemblies), depois `adb install -r` e `adb shell am start`. A configuração viaja por um ficheiro
  `@(AndroidEnvironment)` (`Eq__Photon__MaxFrames=90`); `setprop debug.mono.env` não funciona.
  O que o teclado da tela e o shell dizem um ao outro vai para o log depois de
  `adb shell setprop log.tag.PhotonInput DEBUG`, a partir da próxima edição (`adb logcat -s PhotonInput`).
  Um campo que esconde o que se digita mostra ali só o tamanho do texto.

## Desenhar os próprios pixels: `Canvas`

*Desde **0.2.0-preview.46***  <!-- eq:since 0.2.0-preview.46 symbol="class Canvas" src="src/eQuantic.UI.Primitives" -->

Todo o resto do vocabulário compõe-se de nós, o que está certo para uma interface e errado para uma
visualização: um sunburst de um milhão de ficheiros, um conjunto de bolhas movidas por física, um
gráfico cuja geometria é recalculada a partir de dados que não param. Isso é ARITMÉTICA sobre uma
caixa, e exprimi-lo como milhares de nós retidos paga uma passagem do reconciliador para dizer o que
um laço diria diretamente.

```csharp
Canvas(painter =>
{
    foreach (var slice in slices)
        painter.FillAnnularSector(cx, cy, slice.Inner, slice.Outer, slice.Start, slice.End, slice.Ink);
},
onPointerMove: p => Highlight(SliceAt(p.AngleFrom(cx, cy), p.DistanceFrom(cx, cy))),
label: "Uso de disco por pasta")
```

**O ponteiro chega nas coordenadas do CANVAS**, que é o que torna o hit test da app: polar para um
sunburst, por partícula para uma simulação. O engine entrega o ponto e não finge saber o que foi
desenhado ali. Uma pressão captura, então um arrasto que sai da caixa continua a pertencer à tela; e
uma tela sem handlers não regista região nenhuma, então no Photon ornamento puro nunca engole a
pressão do que está por baixo. Na web essa pressão fica no desenho, como em qualquer imagem.

**O vocabulário do painter é o do ENGINE** — retângulos arredondados, círculos, setores anulares,
traços — e não há caminhos arbitrários, porque o Photon é um rasterizador SDF e um motor de caminhos
é cerca de v2. Essa restrição é o que compra um segundo alvo de graça: as mesmas chamadas viram SVG
inline na web, então uma visualização escreve-se uma vez. Entrada degenerada não desenha nada, pelas
regras do próprio engine (raio externo não positivo, ângulo final igual ou anterior ao inicial, raio
interno a alcançar o externo), e os dois alvos são fixados contra essas regras e não um contra o outro.

### Um arrasto numa tela de toque é do canvas

*Desde **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="? a canvas whose handlers follow a drag claims the finger, a rule rather than a symbol" -->

Um canvas cujos handlers acompanham um arrasto, um
`onPointerDown` e um `onPointerMove`, reivindica o dedo na web (`touch-action: none`), então um
telefone não rola a página sob o arrasto e cancela o fluxo de ponteiro que os handlers acompanham.
Um que só passa o ponteiro por cima (o tooltip de um gráfico) ou só recebe uma pressão deixa o dedo
para a página, então um gráfico tão largo quanto a tela nunca prende a rolagem dela. O Photon já
roteia o toque para a região do canvas.

### Uma pressão que termina sem soltar é cancelada

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="OnPointerCancel" src="src/eQuantic.UI.Primitives/Nodes/CanvasNode.cs" -->

Uma pressão que o canvas recebeu pode terminar sem soltar: o
sistema tira o ponteiro, outra pressão desce enquanto a primeira ainda é acompanhada, ou o navegador transforma um
toque numa rolagem, ou,
na web, a pressão perde a captura, entre outros quando o elemento do canvas sai da página. `onPointerCancel` é chamado uma vez, no lugar do soltar, e nenhum soltar vem depois, então um
arrasto que o canvas desenha (uma seleção, um traço, um controle deslizante próprio) é descartado em vez de ficar
aberto. Um canvas que só ouve o cancelamento recebe a pressão, como um que ouve qualquer coisa.

```csharp
Canvas(painter => DrawSelection(painter, selection),
    onPointerDown: p => selection = Selection.From(p),
    onPointerMove: p => selection = selection?.To(p),
    onPointerUp: _ => Commit(selection),
    onPointerCancel: () => selection = null)
```

## O que um app Photon segue do sistema

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="record SystemSettings" src="src/eQuantic.UI.Primitives" -->

Todo shell declara as quatro configurações de [`SystemSettings`](DesignSystem-pt-BR#as-configurações-da-pessoa-modo-contraste-menos-movimento-e-tamanho-do-texto) quando o app inicia, e segue cada uma que a sua plataforma anuncia enquanto o app roda, sem reiniciar e sem perder estado. O app não escreve nada. A única coisa que ele pode fixar é o modo (`PhotonOptions.Mode`), que o do sistema nunca substitui, e um modo para o qual o app mudou pelo `IThemeController` vale até o app mudar de novo: nem a mudança de modo do próprio sistema nem a de qualquer outra configuração o retira, e `Apply(null)` volta a seguir o sistema. Um componente que mostra o modo o lê como `context.AppMode` ([Um componente mostra o modo](DesignSystem-pt-BR#um-componente-mostra-o-modo)).

| | Modo | Contraste | Menos movimento | Tamanho do texto |
|---|---|---|---|---|
| **iOS** | o trait da tela | Aumentar Contraste, um trait | Reduzir Movimento, seguido pela sua notificação | Dynamic Type: o tamanho do Body no tamanho da pessoa sobre o do Body no padrão |
| **Android** | o modo noturno, uma mudança de configuração que a activity trata sozinha | o nível de contraste, a partir do Android 14: `Medium` a partir de 1/3 e `More` a partir de 2/3 | "Remover animações", lido da chave própria dos animadores | a escala da fonte, uma mudança de configuração que a activity trata sozinha |
| **Windows** | a configuração clara ou escura dos apps | o recurso de alto contraste | os efeitos de animação da área do cliente desligados | a configuração de tamanho do texto |
| **macOS** | a aparência efetiva da janela | Aumentar Contraste | Reduzir Movimento | 1, pois o macOS não oferece a um app nenhuma leitura pública do tamanho de texto da pessoa |

- O **iOS** segue o modo, o contraste e o tamanho do texto por um único registro para os três traits (o callback de mudança de trait abaixo do iOS 17).
- O **Android** segue a chave dos animadores pelo listener da escala de duração a partir do Android 13 e por um observador da configuração abaixo dele, e lê as quatro de novo sempre que a activity retoma. Uma mudança do tamanho da fonte reconstruía a activity, e a tela e o estado do app com ela, porque o launcher gerado não a tratava; o launcher agora trata `FontScale` sozinho, então o app permanece na aba em que estava.
- O **Windows** lê as quatro de novo sempre que o sistema avisa que uma configuração ou o tema mudou, e a barra de título segue o modo.
- O **macOS** segue o modo, o contraste e o menos movimento enquanto a janela está aberta: o AppKit avisa a content view da janela de que a aparência efetiva dela mudou, e o workspace notifica que as opções de exibição de acessibilidade mudaram. A escala de tipo continua 1: o macOS tem uma configuração de tamanho de texto (Ajustes do Sistema > Acessibilidade > Tela > Tamanho do texto), que vale para os apps que esse painel lista, todos da Apple, e para as superfícies do próprio sistema, e a Apple não dá a nenhum outro app uma leitura pública dela nem um aviso da sua mudança.
- A **web** pergunta ao navegador por `prefers-reduced-motion` uma vez e segue o seu evento de mudança ([Um componente pede menos movimento](DesignSystem-pt-BR#um-componente-pede-menos-movimento)).

Todo papel de texto cresce como o seu tema declara ([Como um papel cresce](DesignSystem-pt-BR#como-um-papel-cresce-com-o-tamanho-de-texto-da-pessoa)), então um papel com teto nunca passa dele. Um componente lê a configuração de que precisa como `context.ReducedMotion` e `context.TypeScale`.

### A função pela qual a plataforma dimensiona o texto

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="record TypeScale" src="src/eQuantic.UI.Primitives" -->

O tamanho de texto que um shell entrega ao seu host é um `TypeScale`: o fator, e o tamanho que a própria plataforma dá a um texto de um tamanho dado (`SizeOf`). Um estilo que cresce por `TypeScaling.Platform` é posto nessa resposta, então a curva da própria plataforma é a que vale.

| Shell | Fator | O tamanho de um texto |
|---|---|---|
| **iOS** | o tamanho do Body nos traits da tela sobre o do Body no tamanho padrão | o que o `UIFontMetrics.default` faz desse tamanho |
| **Android** | o font scale da configuração | o que o `TypedValue.applyDimension` responde para essa quantidade de pixels escalados |
| **Windows** | a configuração de tamanho de texto | o tamanho vezes o fator |
| **macOS** | 1 | o próprio tamanho |

O Android 14 deixou de escalar o texto por um único número: com font scale 1,3 um texto de 14dp fica em 18,8 e um de 45dp continua em 45. Abaixo do Android 14 a resposta é o tamanho vezes a escala. Uma mudança do tamanho de texto chega ao frame seguinte como um novo `TypeScale`, sem reiniciar. Um shell montado à mão declara `TypeScale.Proportional(factor)` ou `TypeScale.OfPlatform(factor, size)`, guardando `size` num campo para que duas leituras no mesmo tamanho de texto sejam iguais.

## Movimento que quer dizer o que diz

*Desde **0.2.0-preview.46***  <!-- eq:since 0.2.0-preview.46 symbol="static class CurveEvaluator" src="src/eQuantic.UI.Primitives" -->

Um `BoxStyle.Transition` desliza no Photon como desliza na web. Cores, opacidade, os componentes do
transform, a sombra da elevação e um tamanho fixo interpolam sob a spec da própria caixa — a duração
dela, o atraso dela, a curva dela — e um canal que o autor deixou de fora de `Channels` salta, pela
mesma chamada.

```csharp
new Box(new BoxStyle
{
    Background = hovered ? theme.SurfaceSubtle : theme.Surface,
    Elevation = hovered ? 3 : 1,
    Transition = TransitionSpec.Of(StyleChannels.Colors | StyleChannels.Shadow, Motion.State),
})
```

Duas consequências que vale enunciar, porque nenhuma é óbvia:

- **A sombra CRESCE em vez de trocar.** Um cartão que sobe da elevação 1 para 3 interpola o
  deslocamento, o blur, o spread e a cor; um que cai para 0 DESVANECE, o que um `if (Elevation > 0)`
  nunca conseguiria desenhar. O nível 0 é uma spec real — geometria zero, cor transparente — então
  não há caso especial nenhum.
- **Um tamanho a deslizar é MEDIDO no valor interpolado**, então tudo o que depende dele segue: a
  quebra de linha do filho, a fatia dos irmãos na linha. É o que o `transition: width` faz num
  navegador, e é por isso que o canal Size vive no layout e não na pintura.

Uma curva nomeada significa o mesmo nos dois alvos: o solucionador faz o que os navegadores fazem,
então o `Motion.Press` é o `cubic-bezier(.2,0,0,1)` do CSS também no Photon. O solucionador, o
`CurveEvaluator`, é do host: na web uma transição é uma timing function do CSS, então o runtime não
traz gêmeo dele, e um componente que o nomeie falha o build com `EQ2010` (*desde 0.2.0-preview.61*).

## Publicar um app macOS: o bundle `.app`

*Desde **0.2.0-preview.45***  <!-- eq:since 0.2.0-preview.45 symbol="_EqRuntimesPayload" src="src/eQuantic.UI.Sdk.Native" -->

Um head desktop construído com `eQuantic.UI.Sdk.Native` no macOS sai como APLICAÇÃO, não como um
processo com uma janela: depois do `Build`, o SDK escreve `<ApplicationTitle>.app` ao lado da saída
do build — `Info.plist` a partir do projeto (`ApplicationTitle`, `Version`, o bundle id de
`EqBundleId`, padrão `com.equantic.<assemblyname>`), o ícone do mesmo `Assets/AppIcon` que
alimenta os telefones, o manifesto de capacidades lido do assembly — e assina ad hoc sob esse
identificador. Desligue com `<EqMacAppBundle>false</EqMacAppBundle>`.

### Um id só em toda plataforma

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="_EqDefaultBundleId" src="src/eQuantic.UI.Sdk.Native" -->

`EqBundleId` é o id do app onde quer que ele saia: o bundle identifier do Mac e do iPhone, e o package do Android.

```xml
<PropertyGroup>
  <EqBundleId>com.acme.wallet</EqBundleId>
</PropertyGroup>
```

O nome do próprio .NET para ele, `ApplicationId`, recebe o mesmo valor, e um app que declara só esse também tem o mesmo id
em todo lugar. Dois ids diferentes param o build ([`EQ4014`](Diagnostics-pt-BR)). Um app que sai com outro id numa
plataforma dá ao `EqBundleId` uma `Condition` sobre o `TargetFramework`.

Um app que não declara nenhum é `com.equantic.` e o nome do seu assembly nas letras que os dois sistemas aceitam: letras
minúsculas, dígitos e pontos, então `My_App` é `com.equantic.myapp`. Um build para um telefone ou um Mac que não é Debug
avisa disso ([`EQ4015`](Diagnostics-pt-BR)): defina o seu antes de o app chegar a uma loja ou a um cliente, pois depois
disso um id não muda mais.

### Assinar um app que dá para publicar

*Desde **0.2.0-preview.46***  <!-- eq:since 0.2.0-preview.46 symbol="class PhotonEntitlementAttribute" src="src/eQuantic.UI.Primitives" -->

Ad hoc está certo para desenvolvimento e é honesto sobre o que é: não prova nada sobre a origem. Um
build PUBLICADO diz quem é, e no momento em que diz, o macOS aplica o hardened runtime — que proíbe
coisas por omissão e não as recusa com educação. Código que precisa de uma delas não é negado, o
processo é morto.

```xml
<EqSigningIdentity>Developer ID Application: Sua Org (TEAMID)</EqSigningIdentity>
```

Essa propriedade é o interruptor inteiro: substitui a assinatura ad hoc e liga o hardened runtime
junto (o `EqHardenedRuntime` sobrepõe-se a esse padrão nos dois sentidos).

O que o SEU código precisa, ele diz em C#, no builder, ao lado de tudo o mais que declara:

```csharp
builder.Entitlements.RequireNetworkClient();
builder.Entitlements.RequireUserSelectedFiles();
```

**O que o RUNTIME .NET precisa, o SDK declara sozinho**, e esta parte vale ler duas vezes porque foi
medida e não suposta: um app .NET framework-dependent com hardened runtime **não arranca de todo**. A
validação de bibliotecas recusa o próprio `libhostfxr.dylib` da Microsoft antes de uma linha do seu
código correr — *"mapping process and mapped file (non-platform) have different Team IDs"* — e enviar
o runtime dentro do bundle não ajuda, o que é a suposição razoável e a errada. Então o SDK acrescenta
`disable-library-validation` e `allow-jit` quando o endurecimento está ligado e o app não é AOT
completo, regista no log o que acrescentou, e deixa você a declarar só o que é seu.

O `PhotonEntitlements` nomeia as chaves que interessam, cada uma dizendo QUANDO se precisa dela, e o
`Require(chave)` aceita qualquer outra — a lista é da Apple e cresce. O `EQ3004` recusa uma chave
construída em runtime, porque entitlements são assinados no build.

**Se você embute o wasmtime, a chave que declara é o `RequireUnsignedExecutableMemory()`, não o
`RequireJit()`.** Os nomes enganam: o `allow-jit` cobre páginas mapeadas à maneira da Apple
(`MAP_JIT`), que é o que o JIT do próprio .NET usa — e é por isso que o SDK já a põe num bundle
endurecido não-AOT por você. O wasmtime escreve memória executável simples, portanto aquela chave é
o requisito inteiro, e declarar o `RequireJit()` ao lado é um no-op inofensivo. O que decide é como o
motor mapeia as suas páginas, e não o facto de correr WebAssembly: outro runtime WASM pode bem usar
`MAP_JIT`, e aí o SDK já o cobriu.

Medido com um certificado real, as três linhas: só com JIT o processo leva SIGKILL no primeiro uso,
com `"namespace":"CODESIGNING"` e `"indicator":"Invalid Page"` no relatório de falha; JIT mais
unsigned passa; e unsigned SOZINHO também passa, que foi o que provou que a declaração do JIT nunca
foi a variável. Sob `PublishAot` o SDK não declara nada por você, portanto uma app AOT resolve a sua
própria receita — essa ninguém mediu.

Vale a pena saber porque nada sem certificado de assinatura exercita o hardened runtime, portanto
isto sobrevive a uma suite inteiramente verde e aparece no seu primeiro release notarizado.

Três regras mantêm a assinatura honesta:

- **O bundle é o payload.** `Contents/MacOS` é reconstruído a partir da saída do build a cada vez,
  nunca acumulado — um arquivo que a saída deixou de produzir não fica esquecido dentro do app.
- **`runtimes/` é uma allowlist** (`osx*`, `unix*`). Só entram RIDs que um processo macOS consegue
  carregar; um pacote que também traz assets nativos `browser-wasm` ou `linux-x64` (o
  Microsoft.Data.Sqlite traz) não faz o `codesign --deep` recusar o bundle inteiro.
- **Falha de assinatura falha o build**, em vez de deixar o app com a assinatura anterior: uma
  identidade que muda entre builds é como um grant de Acesso Completo ao Disco evapora em silêncio,
  porque o TCC amarra os grants à identidade de assinatura.

### A app que você entrega vem do `dotnet publish`

*Desde **0.2.0-preview.47***  <!-- eq:since 0.2.0-preview.47 symbol="EQuanticMacAppPackage" src="src/eQuantic.UI.Sdk.Native" -->

O bundle aterra DENTRO do diretório de publish, ao lado dos ficheiros soltos, que é onde o MAUI põe o
dele e portanto onde as ferramentas já procuram, e toda decisão de publish chega até ele: trimming,
self-contained, single-file, AOT. Nada para configurar: o `dotnet publish` produz-o.

```bash
dotnet publish -c Release -r osx-arm64 --self-contained
# → bin/Release/net10.0/osx-arm64/publish/A Minha App.app
```

**O trimming funciona.** Uma app nunca nomeia o seu shell em código, então o SDK enraíza o que
acrescentou, anota as costuras por onde o contentor alcança, e liga o gerador de binding de
configuração no assembly que faz o bind das suas settings. Uma app com trimming publica sem avisos de
trim.

### Native AOT: a matriz, linha a linha

*Desde **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="aot-windows" src=".github/workflows" -->

Uma app Photon publica-se para uma imagem nativa com `PublishAot`, e o CI segura-a. O projeto diz uma linha, e o
SDK faz o resto:

```xml
<PublishAot>true</PublishAot>
```

```bash
dotnet publish -c Release -r win-x64
```

O que se segura é uma matriz, uma linha por plataforma que a afirmação cobre, e uma linha só existe quando um job de
CI a publica, a conta e a corre:

| Plataforma | Shell | Backend | Avisos de trimming e de AOT | CI |
|---|---|---|---|---|
| Windows (`win-x64`) | Win32 | Vulkan onde há driver; o backend Reference onde não há (o runner não tem) | **0** `IL2xxx`/`IL3xxx` | `aot-windows` |

A linha é a app de desktop de exemplo (`samples/PhotonDesktop`: a galeria de componentes, os gráficos, a folha de
cálculo com as suas fórmulas, o editor de código), publicada pelo mesmo SDK que a app de um programador usa. O job
falha num aviso de trimming ou de AOT que a linha de base commitada não tenha, e diz o seu código e a sua origem; a
linha de base só pode encolher, e hoje não tem nenhuma entrada. Depois corre a imagem com 120 frames e lê o que ela
imprime, nunca só o código de saída: a imagem apresentou 120 frames pelo backend Reference, construiu os seus 124
elementos de acessibilidade pelo UI Automation e saiu sozinha com código 0. Um processo que nunca arrancou, ou nunca
desenhou, é uma falha.

**Ainda não coberto:** macOS (uma imagem nativa do exemplo faz-se e desenha num Mac, mas o CI não a segura, e o seu
bundle de desenvolvimento precisa de `UseAppHost` com `PublishAot`), iOS, Android e Linux (o Photon ainda não tem shell
de Linux). Cada uma é uma linha própria, e nenhuma é prometida por esta.

### Dizer o que o sistema lê sobre a sua app

*Desde **0.2.0-preview.47***  <!-- eq:since 0.2.0-preview.47 symbol="class PhotonBundleBuilder" src="src/eQuantic.UI.Native.Hosting" -->

O Info.plist é escrito a partir de C#, no mesmo builder de tudo o resto:

```csharp
builder.Bundle
       .Copyright("© 2026 Acme")
       .Category(AppCategory.Utilities)
       .MinimumSystemVersion("13.0")
       .Agent()                       // app de barra de menus: sem ícone no Dock (a Apple chama-lhe LSUIElement)
       .UrlScheme("acme")             // acme://… abre esta app
       .Key("NSAlgumaChaveNovaDaApple", "valor");   // a escotilha, ainda em C#
```

Uma declaração GANHA à do framework para a mesma chave, e nenhuma chave é escrita duas vezes. O
`Category` é um enum e não `public.app-category.utilities`, porque essa string está a um erro de
digitação de ser ignorada em silêncio e ninguém devia ter de a procurar.

Uma coisa que o SDK corrige sem perguntar: a versão da Apple são um a três inteiros, e uma versão de
pré-lançamento do .NET não é, então um bundle que a leve é recusado pela notarização. O
`0.2.0-preview.46` passa a `0.2.0`, e o build diz isso uma vez.

### O que um iPhone lê disso

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="OnlyAMacReads" src="src/Shared" -->

Os mesmos fatos chegam ao Info.plist de um iPhone, inclusive os declarados pelo nome:
`builder.Bundle.Flag("ITSAppUsesNonExemptEncryption", false)` responde à pergunta que a Apple faz sobre a
criptografia de um app. O que o app declara vence ali também, sobre o nome e a versão que o .NET for iOS escreve por
conta própria.

Três ficam de fora, porque só um Mac os lê: `Category`, `MinimumSystemVersion` e `Agent`. O compilador avisa na própria
linha, com o aviso do .NET para uma API sem uso numa plataforma (`CA1416`). Um `Program.cs` que serve um Mac e um
telefone declara-os para o Mac:

```csharp
builder.Bundle.UrlScheme("acme");
if (OperatingSystem.IsMacOS()) builder.Bundle.Agent().Key("CFBundleDisplayName", "Acme for Mac");
else builder.Bundle.Key("CFBundleDisplayName", "Acme");
```

O build lê esse `if`, então o manifesto de cada sistema recebe as linhas que rodam nele: o nome do Mac acima nunca chega
ao telefone, nem o do telefone ao Mac. Ele lê `!`, `&&`, `||` e `else`, e não um `return` acima da chamada.

Três chaves vêm do arquivo do projeto e ficam de fora quando declaradas pelo nome: `CFBundleIdentifier`
(`EqBundleId`), `MinimumOSVersion` (`SupportedOSPlatformVersion`) e `CFBundleExecutable` (`AssemblyName`). Uma linha
que declara pelo nome uma delas, ou uma chave que só um Mac lê, é um aviso no build de um iPhone
([`EQ3009`](Diagnostics-pt-BR)), que a mesma guarda resolve.

### Um app de iPhone que tem um Info.plist próprio

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class ManifestLists" src="src/eQuantic.UI.Native.Build" -->

Nenhum app precisa de um. Onde ele existe, para um pacote de login que pede o seu próprio esquema, por exemplo, ele conta
ao lado do que o app declara em C#:

```csharp
builder.Bundle.UrlScheme("acme");          // acme:// opens the app, beside the scheme its file lists
builder.Workspace.OpensMail();             // asked about once, whichever side says it
```

- Os esquemas a que o app responde, os esquemas sobre os quais ele pergunta e o que o aparelho precisa ter reúnem os dos
  dois lados, cada um uma vez.
- As orientações que o arquivo lista substituem o retrato do SDK, porque uma lista dessas diz para que lado o app não vira.
- Uma chave de um só valor tem uma só resposta: um fato declarado pelo nome em C# vence o do arquivo, e a frase do arquivo
  para uma permissão vence a que está em C#.

O que o manifesto parcial de um pacote lista também conta. Onde o arquivo do app preenche a mesma lista, o .NET para iOS
fica só com a do pacote por padrão, e o que o app declara em C# se junta a ela.

### Notarização e uma imagem de disco

*Desde **0.2.0-preview.47***  <!-- eq:since 0.2.0-preview.47 symbol="_EqNotaryArgs" src="src/eQuantic.UI.Sdk.Native" -->

A Apple a examinar a app assinada e a emitir um bilhete, sem o qual uma app descarregada é recusada
com "não pode ser aberta porque o programador não pode ser verificado". São sempre os mesmos três
passos, portanto o SDK fá-los: zipar como o `notarytool` espera, submeter e ESPERAR, e depois grampear
o bilhete dentro do bundle para que ele verifique sem rede nenhuma.

```xml
<EqSigningIdentity>Developer ID Application: Acme (TEAMID)</EqSigningIdentity>
<EqNotaryProfile>acme-notary</EqNotaryProfile>
<EqPackageFormat>Dmg</EqPackageFormat>
```

As credenciais nunca vivem no projeto: ou um perfil de keychain do `notarytool`, ou
`EqNotaryAppleId` + `EqNotaryTeamId` + `EqNotaryPassword` vindos dos segredos de um
CI — um portátil tem keychain e um agente de build não tem. Cada um deles chega ao `notarytool` como um
argumento à parte, sem nenhum shell a lê-lo, e o build não ecoa a linha de comando que carrega a senha
(*Desde 0.2.0-preview.62*). Um log de diagnóstico ou um log binário ainda regista os parâmetros de toda
task, por isso o de uma publicação notarizada não é ficheiro para partilhar. A imagem de disco é construída a partir
do bundle JÁ GRAMPEADO, portanto o bilhete viaja lá dentro e a app verifica offline no momento em que
é arrastada para fora.

**Ainda não provado de ponta a ponta.** Os passos correm pela ordem certa e falham alto perante uma
credencial que não existe, e nenhum bundle foi de facto notarizado por ninguém aqui — falta um
certificado *Developer ID Application*, que é o que a última linha disto precisa e não mais código.
Dito assim porque uma página que descreve uma funcionalidade que ninguém correu é uma página que o
devia dizer.

## Acessibilidade: a árvore de semântica

*Desde **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="class PhotonAccessibility" src="src/eQuantic.UI.Native.Shell.iOS" -->

O Photon desenha os próprios pixels, então o SO vê uma view opaca, e sem uma árvore de semântica o app
é INVISÍVEL para um leitor de tela. A árvore é um artefato de primeira classe do frame:

- **`SemanticsTree.Collect(frame)`** (compartilhado, neutro em relação ao alvo) deriva a semântica em
  ordem de leitura a partir do layout realizado, tanto da página QUANTO das camadas de overlay, então
  diálogos são vistos. Papéis: StaticText, Button, Link, TextField, CodeField, Slider (um Adjustable),
  Image (Icon rotulado), Checkbox, Switch, GridCell, ProgressIndicator, Group, um para cada papel de
  pressionável, e a barra de abas, o grupo de radios, o combobox e os diálogos (ambos abaixo). O texto
  interno de um controle é o nome acessível dele (a regra
  `<button>texto</button>` do web); um `Icon` rotulado anuncia, um sem rótulo é decoração; o
  `TextEntry.Label` nomeia um campo. A identidade é a POSIÇÃO do nó, um id inteiro que o elemento dele
  guarda da montagem à desmontagem (`SemanticNode.Id`), a mesma identidade que toques, foco e rolagem
  usam, porque uma reconstrução substitui os nós e referências envelhecem. Um link dentro de um
  parágrafo tem um id próprio, que a posição do parágrafo guarda.
- **Conteúdo rolado para fora é incluído**, exatamente como o `FocusStop` e deliberadamente ao
  contrário das regiões de hit de ponteiro: a navegação linear alcança abaixo da dobra; o corte guarda o
  ponteiro, não o leitor.
- **`PhotonHost.Semantics()`** expõe a árvore; **`PhotonHost.Activate(id)`** aciona um controle do
  jeito que um toque aciona (resolvido a partir das regiões do frame atual, recusando desabilitados);
  elementos ajustáveis respondem a ações de incremento/decremento por `Adjust(id, direction)`.
- **Ponte do macOS** (`PhotonAccessibility`): a view de conteúdo responde `accessibilityChildren` com
  `EQAXElement`s (um `NSAccessibilityElement` que pode ser pressionado): papel e subrole, rótulo, valor,
  habilitação, `accessibilityFrameInParentSpace` com y invertido, o id do nó como
  `accessibilityIdentifier`, e o `accessibilityPerformPress` roteado por `Activate`. Cada nó tem UM
  elemento enquanto vive, informado do que o nó diz agora a cada consulta, e liberado só quando o nó sai
  da árvore, então o elemento em que o VoiceOver está nunca morre debaixo dele.
  A view de conteúdo é ela mesma o `AXGroup` que a janela lista, o pai dos elementos. O elemento focado
  dela é o do nó que tem o teclado, e o VoiceOver é avisado quando o teclado muda
  (`NSAccessibilityFocusedUIElementChangedNotification`), depois que um app assistivo leu a árvore.
- **Ponte do iOS** (`PhotonAccessibility`): a `PhotonView` é um CONTÊINER de acessibilidade cujos
  elementos são construídos da árvore em ordem de leitura: papel mapeado em `UIAccessibilityTrait`s,
  frames convertidos para o espaço da tela, o id do nó como `accessibilityIdentifier`, e o toque duplo
  e o gesto de ajuste exportados como `accessibilityActivate` / `accessibilityIncrement` /
  `accessibilityDecrement`, roteados por `Activate` e `Adjust`. Uma marcação é um botão cujo
  VALOR é `"1"`/`"0"`, o contrato do próprio UIKit para um alternador, e por isso o estado é anunciado
  no idioma do usuário sem o framework publicar nenhuma dessas palavras. A divulgação anda no
  `accessibilityExpandedStatus` do iOS 17. Os elementos são reconstruídos quando a árvore MUDA, e não a
  cada consulta (o VoiceOver pede a lista enquanto caminha por ela), e o `LayoutChanged` só é postado
  enquanto o VoiceOver está ligado.
- **Ponte do Android** (`PhotonAccessibility`, um `AccessibilityNodeProvider`): a `PhotonSurfaceView`
  responde por uma hierarquia VIRTUAL: um filho por nó de semântica, o papel como o nome de classe da
  plataforma (`android.widget.Button`, `CheckBox`, `RadioButton`, `Switch`, `SeekBar`, `EditText`,
  `ImageView`, `TextView`), limites em pixels de tela, `ACTION_CLICK` por `Activate`, rolagem para frente/trás
  por `Adjust`, e a exploração por toque respondida no `dispatchHoverEvent`. Lá a divulgação é uma
  AÇÃO em vez de um sinalizador: oferecer expandir é como um nó diz que está fechado. A view precisa se
  declarar `IMPORTANT_FOR_ACCESSIBILITY_YES`, já que ela é a única view da janela, e sem isso a janela
  fica sem raiz acessível nenhuma.
- **Ponte do Windows** (`UiaBridge`, UI Automation): a janela responde ao `WM_GETOBJECT` com uma raiz
  de fragmentos, e cada nó é um elemento próprio abaixo dela, que o Narrator, o NVDA e o Inspect leem
  (abaixo).
- **Duas cercas, uma em cada telefone**: nenhuma das plataformas tem um terceiro estado de marcação,
  então um checkbox `mixed` é anunciado sem estado em vez de alegar que está desmarcado; e o Android não
  tem classe de link, então um link é anunciado como aquilo que ele faz.
- **Prova**: os `SemanticsTests` pinam ordem, nomeação, visibilidade de diálogo, exposição de
  desabilitados e a ação de ativar, mais a PORTEIRA DE PARIDADE `SemanticsMatchFocusStops`, que impede o
  percurso de semântica e o percurso de entrada de se afastarem um do outro. O autoteste de cada shell
  então pergunta à PLATAFORMA, não à árvore: a janela do macOS imprime seus `accessibilityChildren`
  vivos, o controlador do iOS envia os seletores Objective-C de verdade, e no Android o
  `uiautomator dump` lê o app de fora pelo mesmo caminho de serviço que o TalkBack usa. A mesma tela
  responde com os mesmos 26 elementos nos três.
  No Windows, o `UiaClientTests` pergunta ao próprio UI Automation, de outro apartment, o que ele lê
  numa janela de verdade.
- A paridade no web é nativa do realizador web (`<button>`/`aria-label`/placeholder de verdade), então
  nada é devido lá. A árvore é neutra em relação ao alvo e todo shell tem a sua ponte.

### Windows: UI Automation

*Desde **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="class UiaBridge" src="src/eQuantic.UI.Native.Shell.Windows" -->

Uma janela Photon no Windows é lida pelo UI Automation, a partir da mesma árvore de semântica que o
VoiceOver e o TalkBack leem, e o app não escreve nada para isso.

- **Um elemento por nó**, filho direto da raiz da janela em ordem de leitura, achado pelo id do nó (o
  seu `AutomationId`) enquanto o nó viver. Uma posição que passa a guardar outro TIPO de nó, outro papel
  ou um estado que lhe dá outro padrão, é outro elemento, como no Mac: um leitor guarda o tipo de
  controle e os padrões que leu.
- **O tipo de controle** é o papel nas palavras que o provedor Windows do Chromium dá ao mesmo papel
  ARIA (`NativeRole.Uia`): um campo é um `Edit`, uma marcação um `CheckBox`, um switch um `Button`, uma
  aba um `TabItem` dentro de um `Tab`, um diálogo uma `Window` cujo `IsDialog` é verdadeiro, uma grade
  um `DataGrid` de `DataItem`s, um divisor um `Thumb`.
- **Os padrões seguem o estado**, como o Chromium os decide, então um leitor nunca recebe dois jeitos de
  pressionar a mesma coisa: uma marcação ou um switch é `Toggle` e nunca `Invoke` ao lado; um radio e
  uma aba, opção, linha de árvore ou célula escolhida são `SelectionItem`; um nó que abre é
  `ExpandCollapse`; um campo e um combobox são `Value`; um slider e uma barra de progresso são
  `RangeValue`, somente leitura onde nada o ajusta; uma tabela ou uma grade é `Grid` e as células dela
  `GridItem`; `Invoke` é o que sobra de um pressionável. Uma aba não tem `Invoke`.
- **As propriedades**: o rótulo é o nome, a descrição o texto de ajuda, um título o seu nível, uma região
  viva a sua configuração de live, uma linha de árvore o seu nível e lugar, um valor que falha na
  validação `IsDataValidForForm` falso, e o destino atual `current=page` nas suas propriedades ARIA.
- **Agir**: `Invoke`, `Toggle`, `Select`, `Expand` e `Collapse` executam o nó por `Activate`, como um
  toque faz; `RangeValue.SetValue` dá um passo em direção ao valor por `Adjust`; e `SetFocus` pousa numa
  parada sem pressioná-la, dentro de um campo, onde um leitor digita como uma pessoa digita. Definir o
  texto de um campo pelo UI Automation ainda não é oferecido.
- **O que muda é dito depois do frame que o mudou**: o teclado se movendo, o novo estado de cada padrão,
  e as palavras de cada região viva como uma notificação, a assertiva como a mais importante. Nada é
  disparado antes de um leitor ter pedido a janela, nem enquanto nenhum escuta, então uma janela que
  ninguém lê não paga nada.
- **Uma thread**: o UI Automation chama a ponte na própria thread da janela, entre duas mensagens dela,
  então um leitor nunca lê um frame pela metade. Isso pede um single-threaded apartment, e o `Main` que
  o SDK escreve declara um (`[STAThread]`), como toda thread de UI do Windows. Uma janela aberta numa
  thread que não é um mantém o UI Automation desligado e imprime o porquê.

#### Onde está o cursor de um campo

*Desde **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="class UiaTextRange" src="src/eQuantic.UI.Native.Shell.Windows" -->

Um campo e uma code surface também são lidos pelo padrão `Text` do UI Automation, então o Narrator
ouve onde está o cursor e o que está selecionado, e lê o caractere, a palavra ou a linha que o cursor
andou, como em qualquer controle de edição do Windows ([#2180](https://github.com/eQuantic/equantic-ui/issues/2180)).

- O texto do campo é o seu intervalo de documento. A sua seleção é um intervalo, o intervalo vazio do
  cursor quando nada está selecionado, e um campo que ninguém está editando não tem nenhum.
- Um intervalo anda por caractere (um grafema inteiro, nunca meio emoji), por palavra, por linha e
  parágrafo (nas quebras de linha do próprio texto) e por documento.
- O texto de um campo de senha, em todo shell, são os pontos que ele desenha, um para cada caractere do
  segredo: o leitor nunca recebe o segredo, e o cursor conta nos pontos.
- Selecionar um intervalo muda a seleção do campo, como arrastar sobre o texto muda.
- O cursor andando dispara `TextSelectionChanged`, e o texto mudando dispara `TextChanged`.
- Os retângulos de um intervalo não são informados: o nó sabe onde está o campo, não onde está cada
  glifo.

#### Um campo de senha

*Desde **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="bool Obscured" src="src/eQuantic.UI.Primitives" -->

Um `TextEntry` com `Obscure` ligado é dito de senha, como o `type="password"` da web ([#2256](https://github.com/eQuantic/equantic-ui/issues/2256)): o
`IsPassword` do UI Automation é verdadeiro para ele, então o Narrator o chama de senha e não repete o
que é digitado, e no Android o estado de senha do nó é ligado, que o TalkBack lê do mesmo jeito. Um
campo cujos pontos são mostrados e escondidos de novo avisa o leitor, como o mesmo elemento.

##### No Mac e no iOS

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="SecureTextFieldSubrole" src="src/eQuantic.UI.Native.Shell.MacOS" -->

No Mac esse campo é o campo de texto seguro do AppKit, o subrole `AXSecureTextField` que o
`NSSecureTextField` e o `type="password"` do WebKit carregam, então o VoiceOver o chama de campo de texto
seguro e não repete o que é digitado. Um campo cujos pontos são mostrados perde o subrole, como o mesmo
elemento. O iOS não tem uma palavra pública com que o elemento de acessibilidade do próprio app o diga:
os traits do UIKit não nomeiam campo seguro, e o seu `secureTextEntry` é lido de uma entrada de texto,
que o elemento do campo não é. Lá o VoiceOver o chama de campo de texto, e lê o seu valor como os pontos
que ele desenha, nunca o segredo ([#2419](https://github.com/eQuantic/equantic-ui/issues/2419)).

### O TalkBack ouve o cursor e as edições de um campo

*Desde **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="class FieldEdits" src="src/eQuantic.UI.Native.Components" -->

No Android um campo diz ao TalkBack o que o campo de edição do próprio Android diz ([#2180](https://github.com/eQuantic/equantic-ui/issues/2180)): o nó
diz onde estão o cursor e a seleção, e um campo em que se digita diz que é editável, que é onde o
TalkBack move o cursor por caractere, palavra e linha. Depois de cada frame, um campo cujo texto
mudou informa onde a mudança começa e quanto saiu e entrou, então o TalkBack fala os caracteres
digitados ou apagados, e um campo cujo cursor andou informa as suas duas pontas, então o TalkBack lê
o que o cursor atravessou. Uma mudança nunca é contada como meio emoji. Uma code surface entrega ao
leitor as linhas em volta do cursor, uma janela que desliza quando o cursor muda de linha, então ali
uma mudança só é contada como edição quando termina onde o cursor agora está, como digitar, apagar e
colar fazem.

### Um leitor acompanha o cursor por um código longo

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class FieldReading" src="src/eQuantic.UI.Native.Components" -->

Um editor de código de qualquer tamanho é lido no Android e no Windows como os editores desses
sistemas ([#2262](https://github.com/eQuantic/equantic-ui/issues/2262)):
o TalkBack e o Narrator leem a linha, a palavra ou o caractere que o cursor atravessou, onde quer que
ele esteja, e uma edição feita longe do cursor, como a de substituir tudo, também é contada.

- Os dois recebem o texto inteiro, e não as linhas em volta do cursor, então um trecho que um leitor
  guarda mantém o seu texto enquanto o cursor anda. No Windows, o que o campo diz mostrar são as linhas
  em volta do cursor.
- O Android recebe até 32.000 caracteres de um campo. De um texto maior ele recebe a parte em volta do
  cursor, e o leitor ouve os mesmos movimentos e edições.
- Um cursor que passa por cima de um trecho dobrado é ouvido sobre as linhas desenhadas, e não sobre o
  que está escondido.
- Um leitor que chega ao editor no Mac, no iOS e na web ouve as linhas em volta do cursor, dez de cada
  lado, e não o arquivo inteiro.
- Um modelo seu por trás de uma `CodeSurface` responde o texto inteiro em `ReadWhole()`, ao lado das
  linhas do seu `Reading`, e diz ali que trechos dele nenhuma linha desenha.

### Cada papel de pressionável, nas palavras de cada plataforma

*Desde **0.2.0-preview.60***  <!-- eq:since 0.2.0-preview.60 symbol="AppKitSubrole" src="src/eQuantic.UI.Native.Components" -->

Um radio, uma aba, um item de menu, uma opção e um destino de navegação chegam à árvore cada um com o
seu próprio papel, com o estado onde o web o coloca, e cada ponte o diz nas palavras da própria
plataforma.

| `PressableRole` | macOS (AppKit) | Classe no Android | iOS (UIKit) | Windows (UI Automation) | Estado |
|---|---|---|---|---|---|
| `Radio` | `AXRadioButton` | `RadioButton` | botão, selecionado quando escolhido | `RadioButton` | marcado, como `aria-checked` |
| `Tab` | `AXRadioButton`, subrole `AXTabButton` | `View` | botão | `TabItem` | selecionado, como `aria-selected` |
| `MenuItem` | `AXMenuItem` | `MenuItem` | botão | `MenuItem` | nenhum |
| `Option` | `AXMenuItem` | `View` | botão | `ListItem` | selecionado, como `aria-selected` |
| `Destination` | `AXButton` | `Button` | botão | `Button` | atual, como `aria-current` |

As palavras do AppKit, do Android e do UI Automation seguem o Core-AAM do W3C para o mesmo papel ARIA, que é o que o
Safari e o Chrome expõem para a metade web do mesmo componente, com dois desvios. Uma opção é
`AXMenuItem`, a palavra de uma escolha nos popups do próprio macOS, onde o `AXStaticText` do Core-AAM a
leria como um parágrafo. Um destino mantém as palavras de um botão nas três, como o
`<button aria-current="page">` do web, porque um `ListItem` só é destino enquanto é a linha atual. O
Android não tem classe para uma aba, uma opção ou um item de menu sozinhos, então o TalkBack lê as
palavras do item e o estado dele, do jeito que soam os menus do próprio Android. O UIKit não tem
papel para nenhum dos cinco, e diz um radio escolhido do jeito que os segmented controls dele dizem,
com o trait Selected, em vez do "1" ou "0" de um alternador.

Onde são ouvidos: os itens de um menu, as opções de um select e de um seletor de horário, os destinos
de uma barra de navegação e de um rail, a linha atual de uma lista, e as abas e os radios de um
`Tabs`, de um `RadioGroup` e de um `SegmentedControl`, cada um lido sozinho dentro do seu grupo
(abaixo). Nenhum item diz ainda onde fica no seu conjunto
([#502](https://github.com/eQuantic/equantic-ui/issues/502)).

### Barras de abas, grupos de radios, comboboxes e diálogos

*Desde **0.2.0-preview.60***  <!-- eq:since 0.2.0-preview.60 symbol="TabBar" src="src/eQuantic.UI.Primitives" -->

Uma faixa de abas, um grupo de radios, o campo de um select e um diálogo aberto chegam à árvore como
o que são, com as palavras que o web dá a eles: `tablist`, `radiogroup`, `combobox`, `dialog` e
`alertdialog`.

| `SemanticRole` | macOS (AppKit) | Classe no Android | iOS (UIKit) | Onde |
|---|---|---|---|---|
| `TabBar` | `AXTabGroup` | `TabWidget` | um grupo | a faixa de um `Tabs` |
| `RadioGroup` | `AXRadioGroup` | `RadioGroup` | um grupo | um `RadioGroup`, um `SegmentedControl` |
| `ComboBox` | `AXPopUpButton` | `Spinner` | botão, expandido ou recolhido | o campo de um `Select`, o de um `TimePicker` |
| `EditableComboBox` | `AXComboBox` | `EditText` | campo de texto, expandido ou recolhido | um campo de texto de onde pende um listbox: o campo de ir para do editor de código |
| `Dialog` | `AXGroup`, subrole `AXApplicationDialog` | `Dialog` | um grupo | um `Overlay` modal aberto, o calendário de um `DatePicker` |
| `AlertDialog` | `AXGroup`, subrole `AXApplicationAlertDialog` | `AlertDialog` | um grupo | um `Dialog` cuja ação é destrutiva |

- **Uma barra de abas e um grupo de radios são contêineres.** Um leitor para na barra ou no grupo, ouve
  o nome dele quando o autor deu um (o rótulo de um `RadioGroup`), e depois cada aba ou radio por vez,
  com o fato de estar escolhido ou marcado; ativar um deles roda o mesmo handler que um toque roda. O
  teclado fica intocado: a barra é uma única parada de Tab, e as setas dela mudam a escolha. O grupo em si não aceita o gesto de ajuste em nenhuma plataforma, assim como os grupos de
  abas do macOS e os grupos de radios do Android não aceitam.
- **O combobox é o campo de onde uma lista abre**: o pressionável de onde pende um painel de listbox,
  como no web, dizendo se a lista está aberta. O gatilho de um menu continua sendo um botão. O campo de
  um select e o de um seletor de hora são só de seleção, então usam as palavras do dropdown de cada
  plataforma, o `AXPopUpButton` do NSPopUpButton e o `Spinner` do Android, que o TalkBack chama de
  "lista suspensa". Um campo de texto de onde pende um listbox usa as do combobox editável, abaixo.
- **Um diálogo é uma camada modal aberta**, nomeada pelo seu rótulo; uma confirmação destrutiva é um
  diálogo de alerta. O próprio AppKit descreve o `AXGroup` do diálogo como "group", então é o subrole
  que o marca como diálogo. A camada que um menu, um select ou um tooltip abertos abrem no Photon não é
  diálogo nem parada: o web não tem camada ali. O calendário de um seletor de data é um diálogo, como
  é no web.
- **O UIKit não tem trait para nenhum dos quatro contêineres.** Ele diz uma barra de abas e uma view
  modal com uma propriedade de um CONTÊINER que não é ele mesmo um elemento, que a ponte do iOS não
  constrói, então ele os ouve como um grupo que carrega o nome.

#### Um campo de texto de onde uma lista abre

*Desde **0.2.0-preview.73***  <!-- eq:since 0.2.0-preview.73 symbol="EditableComboBox" src="src/eQuantic.UI.Primitives" -->

Um campo de texto de onde pende um listbox é um **combobox editável**, e o campo de ir para do editor de código é um deles. Ele é
nomeado pelo rótulo, tem o texto como valor e diz se a lista está aberta, nas palavras do Core-AAM para um
combo box em que a pessoa digita: o `AXComboBox` do NSComboBox, que o VoiceOver chama de "combo box", e o
`EditText` do Android. A opção em que o teclado está é anunciada a partir do campo conforme anda, como um
leitor web segue o `aria-activedescendant` do campo, e de novo quando a lista abre. O VoiceOver a ouve, no macOS e
no iOS. O TalkBack ainda não: o Android lê uma mudança só do nó de uma região viva, e o nó do campo
carrega o próprio texto.

## Status

A suíte nativa pina o comportamento do motor com **120 imagens golden comitadas** (pares de componentes
claro+escuro, estados de folha no meio do arrasto, cobertura de textura) ao lado das suítes de unidade e
de host. A janela roda o showroom write-once com texto, ícones, menus e gestos de verdade nos shells de
macOS, iOS e Android. Cerca de escopo atual: o shell Android ainda não decodifica imagens, então lá o
`Image` renderiza a superfície de placeholder dele.
