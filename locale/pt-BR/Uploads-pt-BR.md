# Uploads

> 🌐 Esta página em: [English](Uploads) · **Português** · [Español](Uploads-es) · [Français](Uploads-fr) · [Deutsch](Uploads-de)

Arquivos que uma pessoa envia ao servidor do próprio app: um modelo 3D para imprimir, um PDF para
anexar, uma planilha para importar. O app declara **o que aceita** uma vez, em C# que a página e o
servidor leem, coloca um `FileUpload` na página e recebe cada arquivo numa **Server Action** como um
`UploadedFile`, que lê como um stream. Tudo o que fica no meio, as partes, o progresso, uma conexão que
cai, uma página recarregada no meio do caminho, é do SDK.

*Desde **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="class UploadPolicy" src="src/eQuantic.UI.Primitives" -->

## O que o app aceita

```csharp
public static class Uploads
{
    public static readonly UploadPolicy Models = new("models",
        filters: [new FileFilter("3D models", "stl", "obj", "3mf")],
        maxSize: 250 * 1024 * 1024);
}
```

Uma política tem um nome pelo qual o servidor a conhece, os formatos que aceita (uma lista vazia aceita
qualquer arquivo) e o maior arquivo que recebe. `requireSignedIn: true` a reserva para quem entrou na
conta.

O servidor aceita as políticas que o app nomeia no `Program.cs`, e `MapUI()` mapeia o endpoint para
onde a página envia:

```csharp
builder.Services.AddUI(ui => ui.UseUploads(uploads => uploads.Accept(Uploads.Models)));
```

**A política é a regra dos dois lados.** A página pergunta `policy.RefusalOf(name, size)` antes de
enviar um byte, e o servidor pergunta a mesma regra de novo, com as mesmas palavras, seja o que for que
a página deixou passar: "Only .stl, .obj, .3mf files are accepted here.", "The file is larger than the
262144000 bytes accepted here." Uma recusa do servidor (uma política que ele não aceita, um visitante
sob uma política que exige conta, uploads inacabados demais) chega à página como o seu motivo curto, em
inglês.

## Uma página que recebe arquivos

```csharp
[Page("/models")]
public sealed class ModelsScreen : StatefulComponent
{
    private string _saved = "";

    [ServerAction]
    public async Task<string> SaveModel(UploadedFile model)
    {
        await using var content = await model.OpenRead();
        // … store it where the app keeps its data …
        await model.Delete();
        return model.Name;
    }

    public override VisualNode Build(ComponentContext context) =>
        Column(gap: Space.S4, children: [
            FileUpload(Uploads.Models, onCompleted: model => _ = Save(model)),
            Text(_saved, TypeRole.BodyM),
        ]);

    private async Task Save(UploadedFile model)
    {
        var name = await SaveModel(model);
        SetState(() => _saved = $"Saved {name}");
    }
}
```

`FileUpload` desenha uma área onde se soltam arquivos, um botão que os pede à pessoa (o caminho do
teclado e do leitor de tela) e uma linha para cada arquivo com o seu progresso, o seu estado,
**Pausar**, **Continuar**, **Cancelar** e, quando falhou, o porquê. O que chega ou falha é anunciado.
As palavras são as do SDK, em todas as culturas que o SDK traz; `title:` e `hint:` (nós, uma string continua valendo) substituem o convite
e a linha que diz o que a área aceita. `multiple: false` recebe um arquivo de cada vez.

`onCompleted` recebe cada arquivo assim que o último byte chegou. A página o entrega à sua própria
Server Action, e o servidor liga o parâmetro só pelo id do upload: o nome, o tipo, o tamanho e a
política são os que ele registrou quando o upload começou, seja o que for que a página mandou ao lado do
id. Ele liga o arquivo só para quem o enviou, e só quando está inteiro.

`OpenRead` lê o conteúdo de onde o servidor o guarda, e `Delete` o remove. Os dois são do servidor
(`[ServerOnly]`): código de cliente que chame qualquer um deles é recusado no build
([EQ2010](Diagnostics-pt-BR)).

## Como um arquivo viaja

- **Em partes de 8 MB**, cada uma respondida antes de a próxima sair, então o progresso anda dentro de
  uma parte e nenhum pedido chega perto dos 30 MB que um servidor aceita num só, por padrão.
- **Três de cada vez.** Uma página envia três arquivos ao mesmo tempo, e os outros esperam a vez, em
  `Waiting`, na ordem em que foram escolhidos. A primeira criação vai sozinha, porque é a resposta do
  servidor a ela que dá nome ao navegador de um visitante. Uma criação recusada porque a pessoa já tem
  tantos uploads por terminar quanto `MaxUnfinished` permite espera o que o servidor disser
  (`Retry-After`) e pede de novo, por até dez minutos.
- **Uma parte que falha é enviada de novo**, depois de uma pausa que cresce (0, 1, 3, 5 e 10 segundos),
  a partir do offset que o servidor diz ter. Passada a última pausa, o upload falha com "The connection
  to the server was lost."
- **Uma página recarregada continua.** O endereço do upload fica guardado no navegador sob o nome, o
  tamanho, a data e a política do arquivo: escolher o mesmo arquivo de novo pergunta ao servidor quanto
  dele chegou e envia o resto. Um arquivo cuja área sai da tela pausa, e continua do mesmo jeito.
- **Cancelar o remove**, no servidor também.

O protocolo é o tus 1.0, falado pelo runtime do navegador e pelo servidor; nenhuma página o nomeia.

## Onde o servidor os guarda

```json
{
  "Eq": {
    "Uploads": {
      "Folder": "uploads",
      "Expiry": "1.00:00:00",
      "MaxUnfinished": 5
    }
  }
}
```

A pasta é uma **área de passagem**: todo upload, terminado ou não, é removido quando passa a sua
validade, então a Server Action guarda o que recebeu onde o app mantém os seus dados. Sem `Folder`, o
servidor usa uma pasta sua dentro da pasta temporária do sistema, e registra qual no log.

Um upload pertence a quem o começou: a pessoa que entrou na conta, ou o navegador, por um cookie
HttpOnly (`eq-uploads`). Ninguém mais o continua, lê o seu offset, o apaga ou o recebe numa action. Uma
página de outro site é recusada, pela mesma regra e pelo mesmo `Eq:ServerActions:AllowedOrigins`
das Server Actions.

### Quem consegue ler a pasta

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="UnixFileMode OwnerOnly" src="src/eQuantic.UI.Server" -->

Só a conta que roda o app. Uma máquina Linux tem uma única pasta temporária para todas as contas, então sem `Folder` o
servidor guarda os uploads numa pasta da conta e do app ali dentro, fechada para as outras contas. Se uma pasta com esse
nome for de outra conta, o app para ao iniciar e pede um `Folder`.

Um `Folder` que o servidor cria fica fechado do mesmo jeito. Um que já existe mantém as permissões que você deu, então um
antivírus que roda em outra conta continua lendo a pasta. Um app que roda como root deve declarar o seu `Folder`: o root
escreve na pasta de qualquer conta, e o servidor não tem como saber que ela não é sua.

### Os limites, e o tipo e o nome de um arquivo

*Desde **0.2.0-preview.68***  <!-- eq:since 0.2.0-preview.68 symbol="long MaxTotalBytes { get; set; }" src="src/eQuantic.UI.Server" -->

```json
{
  "EQuantic": {
    "Uploads": {
      "MaxUploadsPerOwner": 100,
      "MaxBytesPerOwner": 1073741824,
      "MaxTotalUploads": 10000,
      "MaxTotalBytes": 10737418240
    }
  }
}
```

O que o servidor guarda tem limite, o de cada pessoa e o de todos juntos, e um upload terminado conta até a
sua validade: `MaxUploadsPerOwner` (100) e `MaxBytesPerOwner` (1 GiB) para uma pessoa, `MaxTotalUploads`
(10.000) e `MaxTotalBytes` (10 GiB) para a área inteira. Um navegador que não manda cookie é uma pessoa
nova a cada vez, então só os limites da área param um script que nunca guarda um. Um upload que passa de
um limite de uploads é recusado com 429, e um que passa de um limite de bytes com 413, cada um nomeando o
limite.

O servidor diz o que cada arquivo é: o tipo é o que a extensão nomeia, como os arquivos estáticos do
ASP.NET Core o leem, nunca o que o dispositivo mandou, e o nome não guarda pasta, caractere de controle,
caractere que um sistema de arquivos recusa, nenhum dos nomes que o Windows reserva para os seus
dispositivos, e nunca é `.` ou `..`. Uma `Folder` dentro do web root para o app na partida, porque os
arquivos estáticos serviriam todo upload. O cookie `eq-uploads` é `Secure`, salvo em HTTP puro para a
própria máquina ou em Development, então um app atrás de um proxy que termina o TLS o escreve certo sem forwarded headers.

### Várias instâncias

*Desde **0.2.0-preview.73***  <!-- eq:since 0.2.0-preview.73 symbol="interface IUploadStorage" src="src/eQuantic.UI.Server" -->

A pasta pertence à instância que a escreve. Atrás de um balanceador, cada parte de um upload e a Server
Action que o recebe podem chegar a outra instância, então um app que roda várias dá aos uploads um
armazenamento que todas alcançam: uma classe sua sobre o seu object store, container de blobs, banco de
dados ou volume compartilhado.

```csharp
builder.Services.AddUI(ui => ui.UseUploads(uploads => uploads
    .Accept(Uploads.Models)
    .UseStorage<BucketUploadStorage>()));
```

`BucketUploadStorage` implementa `IUploadStorage` e é registrada como singleton. Guarda o registro de cada
upload, um `StoredUpload` (o id, o dono, a política, o nome do arquivo, o tipo, o tamanho, o início e a
expiração), e os bytes dele, por sete membros: `CreateAsync`, `FindAsync`, `LengthAsync`, `AppendAsync`,
`OpenReadAsync`, `DeleteAsync` e `ListAsync`. O servidor lê tudo dele, de quem é um upload, até onde
chegou, os limites e a expiração, então toda instância responde igual a todo pedido de um upload.

O que um armazenamento tem de garantir:

- `AppendAsync(id, offset, content)` acrescenta o conteúdo só quando `offset` é o tamanho que guarda, e
  senão não guarda nada e responde 0: duas instâncias podem aceitar cada uma uma parte para o mesmo
  offset. Um object store grava cada parte como um objeto próprio e as lê em ordem; um banco acrescenta
  uma linha.
- Uma parte cortada pode deixar todos, alguns ou nenhum dos seus bytes, em ordem, desde que `LengthAsync`
  responda o que ficou guardado: a página pergunta e envia o resto.
- `ListAsync` é lido a cada criação, para contar os limites, e a cada dez minutos, para remover o que
  expirou.

O servidor só entrega a um armazenamento os ids que ele mesmo dá, 32 dígitos hexadecimais minúsculos, e
responde qualquer outro como um upload que não existe. Entre instâncias, criações que chegam no mesmo
instante a instâncias diferentes podem cada uma ocupar o último lugar que um limite permite.

## Desenhar o seu

*Desde **0.2.0-preview.66***  <!-- eq:since 0.2.0-preview.66 symbol="interface IUploads" src="src/eQuantic.UI.Primitives" -->

`FileUpload` é desenhado sobre a [capability](Capabilities-pt-BR) `IUploads`, que uma página recebe
para desenhar outra coisa: uma foto como avatar, um progresso numa barra de ferramentas.

```csharp
public sealed class ModelButton(IFilePicker? picker, IUploads? uploads) : StatefulComponent
{
    private Upload? _upload;
    private IDisposable? _changes;

    protected override void OnUnmount() => _changes?.Dispose();

    public override VisualNode Build(ComponentContext context) => _upload switch
    {
        null => Button("Send a model", onPressed: () => _ = Choose()),
        { State: UploadState.Failed } failed => Text(failed.Error ?? "", TypeRole.BodyM),
        { State: UploadState.Completed } => Text("Sent", TypeRole.BodyM),
        var sending => ProgressBar((float)sending.Sent / sending.Size, label: "Sending the model"),
    };

    private async Task Choose()
    {
        if (picker is null || uploads is null) return;
        if (await picker.PickFileAsync(Uploads.Models.Filters) is not { } file) return;
        var upload = uploads.Start(file, Uploads.Models);
        _changes?.Dispose();
        _changes = upload.Subscribe(_ => SetState(() => { }));
        SetState(() => _upload = upload);
    }
}
```

`Start` responde na hora com o `Upload`, que segue sozinho. O seu `State` é `Waiting`, `Sending`,
`Paused`, `Completed`, `Failed` ou `Cancelled`; `Sent` e `Size` são o progresso em bytes, `Error` o
porquê da falha e `Result` o `UploadedFile` quando terminou. `Subscribe` ouve cada mudança e responde
um `IDisposable`, como o [`INetworkStatus`](Capabilities-pt-BR), para que o componente a encerre onde
ele mesmo termina.

**Onde ele não existe.** A renderização no servidor não tem navegador de onde enviar, e os shells
nativos ainda não têm transporte: lá `IsAvailable` é falso, `FileUpload` desenha a mesma área
desabilitada e `Start` responde um upload que já falhou, dizendo isso. O navegador habilita a área
quando a página roda nele.

### Uma recusa no idioma da página

*Desde **0.2.0-preview.78***  <!-- eq:since 0.2.0-preview.78 symbol="UploadRefusal" src="src/eQuantic.UI.Primitives" -->

`policy.RefusalOf(name, size)` responde a regra que o arquivo quebra, um `UploadRefusal` (`Format`,
depois `Size`), e os dois lados a dizem com as palavras do SDK, `SdkStrings.UploadRefused(policy,
refusal)`, na cultura da página: a página diz a sua cultura ao servidor como a chamada de uma Server
Action diz, então a linha e a resposta do servidor dizem o mesmo. "Aqui só são aceitos arquivos STL,
OBJ, 3MF." e "O arquivo tem mais de 250 MB, o máximo aceito aqui." numa página em português do
Brasil, "Only STL, OBJ, 3MF files are accepted here." numa em inglês. Qualquer outra recusa do
servidor (uma política que ele não aceita, um visitante sob uma política que exige conta, uploads
inacabados demais) chega à página como o seu motivo curto, em inglês.

Um `Upload` que falhou guarda essa regra em `Refusal`, a regra da política que recusou o arquivo
antes do envio, então uma página que desenha o seu próprio a diz com as mesmas palavras:

```csharp
{ State: UploadState.Failed } failed => Text(failed.Refusal is { } refusal
    ? SdkStrings.UploadRefused(failed.Policy, refusal)
    : failed.Error ?? "", TypeRole.BodyM),
```

## Limites

- Atrás de um balanceador, os uploads precisam de um armazenamento que todas as instâncias alcancem
  (Várias instâncias, acima): a pasta serve uma instância.
- Uma página de outro domínio também precisa que a política de CORS do app exponha os cabeçalhos do
  tus, o que o SDK não configura.
