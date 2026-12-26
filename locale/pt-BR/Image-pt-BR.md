# Image

> 🌐 Esta página em: [English](Image) · **Português** · [Español](Image-es) · [Français](Image-fr) · [Deutsch](Image-de)

Um bitmap num **slot de tamanho explícito**. O tamanho é argumento do construtor e não sugestão,
porque o layout nunca consegue inferir extensão de uma fonte que ele não decodificou, e um slot que
espera a rede é uma página que se reorganiza na frente do leitor.

```csharp
Image("/images/hero.jpg", 640, 360, label: "O time no offsite de 2026")
```

Escrito com a factory, como o resto do vocabulário. A mesma chamada realiza na web e no Photon, e
nada nela nomeia um alvo.

## O slot

| Parâmetro | Tipo | Significado |
| --- | --- | --- |
| `source` | `string` | Onde está a arte. Um caminho que o alvo consiga buscar. |
| `width` | `float` | A largura do slot, em pixels independentes de densidade. |
| `height` | `float` | A altura do slot. |
| `fit` | `ImageFit` | Como a arte preenche o slot. `Cover` por padrão. |
| `label` | `string` | O que um leitor de tela fala. **Vazio significa decorativa**, que é a regra do HTML e vale nos dois alvos. |
| `darkSource` | `string?` | A arte do modo ESCURO, quando uma imagem só não serve aos dois. |
| `cornerRadius` | `CornerRadii` | Raio por canto; a arte é recortada nele. |
| `focalPoint` | `Point?` | O ponto da imagem que o slot segura; o centro quando omitido. |
| `zoom` | `float` | Quanto mais perto do que o fit a imagem é desenhada; 1, o fit, por padrão. |

```csharp
Image("/brand/wordmark.svg", 180, 40,
    label: "",            // decorativa: o nome ao lado já diz
    darkSource: "/brand/wordmark-white.svg",
    cornerRadius: new CornerRadii(8))
```

## Dimensionada pelo layout

*Desde **0.3.0-preview.4***  <!-- eq:since 0.3.0-preview.4 symbol="public sealed record ImageSource" src="src/eQuantic.UI.Primitives" -->

`width` e `height` são cada um um `SizeValue`: um número de dp, `SizeValue.Fill`, a janela menos um recuo
(`SizeValue.WindowMinus`), ou omitido. `source` é um `ImageSource`, que guarda onde a imagem está e, quando se
sabe, o tamanho que o arquivo dela declara. Uma `string` continua convertendo para um que não declara
tamanho, então nesta release as linhas `source`, `width` e `height` da tabela acima se leem com estes tipos.

```csharp
Image(Images.Hero, SizeValue.Fill, aspectRatio: 4f / 5)   // a largura da coluna em 4:5, com a fotografia a cobrindo
Image(Images.BrandLogo, height: 28, label: "Acme")        // a largura segue o aspecto do próprio arquivo
Image(photoUrl, SizeValue.Fill, aspectRatio: 4f / 3)      // um endereço que só se conhece quando o código roda
```

A caixa vem dos dois tamanhos e de um aspecto, a largura sobre a altura, e nunca do arquivo decodificado. O
aspecto é o `aspectRatio` quando você o declara, e o da própria fonte nos outros casos.

| O que você dá | A caixa |
| --- | --- |
| Os dois tamanhos | Esses. `fit`, `focalPoint` e `zoom` desenham a imagem dentro dela. |
| Um tamanho | O outro é esse tamanho dividido, ou multiplicado, pelo aspecto. |
| Nenhum | O tamanho da própria fonte, em dp. |

Um `Fill` num eixo que o pai não limita é derivado como um eixo omitido, e vale 0 quando não há aspecto.
`image.HeightAt(width)` e `image.WidthAt(height)` respondem o outro lado, e o `imageSource` do `Avatar` também
recebe um `ImageSource`.

Uma `string` não declara tamanho, então dê os dois tamanhos, ou um e um `aspectRatio`, ou use uma fonte que
declara o tamanho: um membro de [`Images`](#o-catálogo-images), ou `new ImageSource(location, width, height)`.
Uma caixa que precisa de um aspecto ou de um tamanho que ninguém declara é recusada onde a imagem é
construída, com uma `ArgumentException` que nomeia a fonte, no servidor e no browser. Quando a fonte é uma
constante string, o build avisa antes ([`EQ3109`](Diagnostics-pt-BR)).

A caixa é posta no layout antes de o arquivo chegar, então a página não se mexe quando ele chega. Um caso
ainda se mexe: uma largura que preenche dentro de um pai que tira a própria largura do conteúdo, como uma
linha ajustada ao conteúdo dentro de uma coluna ajustada ao conteúdo. No browser ela fica em 0 até o arquivo
chegar.

Toda imagem é um bloco. Uma de tamanho fixo o mantém numa linha ou coluna que transborda, e uma que preenche
devolve espaço. Um `darkSource` é desenhado na caixa da arte clara: quando um lado é derivado dos arquivos e
os dois formatos diferem, a imagem é recusada, e declarar `aspectRatio` ou os dois tamanhos resolve.

## O catálogo Images

*Desde **0.3.0-preview.4***  <!-- eq:since 0.3.0-preview.4 symbol="public static class ImageCatalog" src="src/eQuantic.UI.Native.Build" -->

O build de um app web (`eQuantic.UI.Sdk`) lê o cabeçalho de todo PNG, JPEG, GIF, WebP, AVIF e SVG sob
`wwwroot` e escreve uma classe, `Images`, com um `ImageSource` por arquivo: o endereço em que ele é servido e o
tamanho que ele declara, girado como o browser o mostra. Uma tela nomeia um membro e não escreve `using`:

```csharp
Image(Images.Hero, SizeValue.Fill)   // wwwroot/images/hero.jpg
```

Um membro leva o nome do caminho do arquivo sob `wwwroot`, sem a extensão, e uma primeira pasta chamada
`images` fica de fora: `images/hero.jpg` é `Images.Hero`, `brand/logo-dark.svg` é `Images.BrandLogoDark`.
De dois arquivos que tomariam um mesmo nome, o segundo não ganha membro.

Um arquivo que fica sem membro, porque o tamanho não pode ser lido ou o nome não pode ser usado, gera um aviso
que diz o motivo ([`EQ4016`](Diagnostics-pt-BR)), e um link simbólico não ganha nem um nem outro.
Tampouco uma imagem que o projeto tira do seu conteúdo (`<Content Remove="wwwroot/drafts/**" />`), que o app publicado não tem. Uma imagem apagada leva o membro junto, então uma tela que ainda a nomeia
deixa de compilar. O catálogo fica no namespace raiz do app, e `EqImagesNamespace` o move.
O SDK do Photon não escreve catálogo: um app nativo declara o tamanho com
`new ImageSource(location, width, height)`.

Uma página que nomeia um membro leva a classe inteira para o navegador, então o endereço de cada imagem sob
`wwwroot` pode ser lido lá. Uma imagem que ninguém deve encontrar ainda não tem lugar nessa pasta.

## Fit

| `ImageFit` | O que faz |
| --- | --- |
| `Cover` | Preenche recortando pelo centro. O padrão, e o que uma fotografia quer. |
| `Contain` | Cabe inteira dentro do slot, com barras. A fonte toda fica visível. |
| `Stretch` | Preenche distorcendo. Reservado para arte que aguenta. |

## Enquadramento: um ponto focal e um zoom

*Desde **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="Point FocalPoint" src="src/eQuantic.UI.Primitives" -->

```csharp
Image("/photos/ana.jpg", 220, 220, ImageFit.Cover, "Ana at the counter",
    cornerRadius: new CornerRadii(110),
    focalPoint: new Point(0.3f, 0.7f),
    zoom: 1.5f)
```

Uma fotografia recortada em um círculo só mantém o assunto se algo disser onde ele está.
`FocalPoint` é esse ponto, em frações da imagem a partir do canto superior esquerdo (0 a 1 em cada
eixo): o ponto da imagem nessa fração fica na mesma fração do slot, então `(0.3, 0.7)` mantém um
rosto que está embaixo e à esquerda no quadro, não importa o que o fit corte. O centro, o padrão, é
o recorte que o fit faz por conta própria. `Zoom` desenha a imagem mais perto do que o fit, em volta
do mesmo ponto: 1, o padrão, é o fit, e 1.5 a desenha uma vez e meia maior. O ponto focal mantém o
lugar dele, então uma imagem com zoom ainda preenche o slot e nunca mostra além da própria borda. Um
ponto focal fora de 0 a 1, ou um zoom abaixo de 1, lança uma exceção quando a imagem é construída, nomeando
`focalPoint` ou `zoom`.

Na web o ponto focal é `object-position`, e um zoom é um `scale` em volta de um `transform-origin`
no mesmo ponto, dentro de um quadro do tamanho do slot que recorta a imagem e carrega o raio. O
servidor escreve tudo isso, então a hidratação não muda nada, e uma imagem que não define nenhum dos
dois não escreve nada disso. O Photon posiciona e dá zoom na imagem pelas mesmas duas regras.
*Como o Flutter resolve isso?* `Image.alignment` com um `FractionalOffset`, e um `Transform.scale`
em volta dele.

## Arte escura é um PAR, não um desvio

Um wordmark desenhado em tinta para superfícies claras e em branco para escuras não cabe num
arquivo só. Para cores isso se resolve com um par de [`ColorToken`](DesignSystem-pt-BR); para arte
não, então o par mora no nó e o realizador resolve do mesmo jeito: **sem desvio no código do app e
sem ninguém perguntar o modo na hora de pintar**.

Na web as duas fontes são entregues e o CSS mostra uma, seguindo a preferência do sistema **e** o
modo forçado pelo próprio app, que o controlador de tema carimba como `data-theme`. O Photon desenha a arte do modo da janela, e um modo trocado com a janela aberta desenha a outra; cada arte é decodificada uma só vez (*Desde 0.2.0-preview.75*).

## O que cada alvo desenha

**Web**: um `<img>` com a largura e a altura do slot, `object-fit` vindo do `Fit`, `border-radius`
vindo do `CornerRadius`, `src` do `Source` e `alt` do `Label`.

**Photon**: o decodificador da própria plataforma lê a fonte (ImageIO e CoreGraphics na Apple, WIC no Windows), e o engine a desenha com o mesmo fit, o mesmo raio, o mesmo ponto focal e o mesmo zoom. Uma fonte que ele não consegue ler desenha uma caixa de placeholder `SurfaceSubtle` sob o mesmo raio, para a forma da página ser a mesma nos dois alvos mesmo enquanto os pixels não são. Uma imagem cujos pixels um array não comporta, mais de 2 GiB de RGBA (cerca de 23.170 por 23.170 pixels), é recusada antes de qualquer alocação, com uma `NotSupportedException` que nomeia o seu tamanho, em vez de ser decodificada pela metade (*Desde 0.2.0-preview.75*).

Cercas do v1, iguais nos dois: nine-slice, os estados de carregamento e de erro, e o crossfade de
decodificação entram junto com os sistemas de asset e de animação, em vez de chegarem neste nó.

---

# Otimização de imagem no servidor

O `eQuantic.UI.Images` acrescenta um **endpoint**: um serviço autônomo que redimensiona, recodifica
e guarda imagens em cache sob demanda.

**Leia isto primeiro, porque a forma do recurso não é a que parece.** O endpoint não está ligado ao
nó `Image`. Nada no vocabulário pede uma variante redimensionada a ele, e o nó não tem propriedade
de qualidade, de srcset nem de opt-in. O que existe é o serviço; apontar alguma coisa para ele é
jogada de quem chama, hoje.

## Ligando

```csharp
builder.Services.AddUI(options =>
{
    options.UseImageOptimization(opts =>
    {
        opts.DefaultQuality = 90;              // uma das Qualities, padrão 75
        opts.Formats = ["image/webp"];         // formatos de saída preferidos
        opts.CacheTtlSeconds = 14400;          // padrão 4 horas
        opts.MaxSourceSize = 10 * 1024 * 1024; // padrão 10 MB
    });
});

app.UseStaticFiles();
app.MapUI();   // mapeia /_equantic/image
```

## O contrato

```text
GET /_equantic/image?url=<caminho>&w=<largura>&q=<qualidade>
```

| Parâmetro | Regra |
| --- | --- |
| `url` | Obrigatório. Precisa começar com `/` e não pode conter `..`, então não sai da raiz de conteúdo. |
| `w` | Obrigatório. Precisa ser um dos `DeviceSizes` ou `ImageSizes`, senão a resposta é **400** nomeando os valores aceitos. |
| `q` | Opcional, 1–100, arredondado para a mais próxima das `Qualities` (*Desde 0.2.0-preview.68*). Cai para o `DefaultQuality`. |

O formato da resposta é negociado a partir do cabeçalho `Accept` contra os `Formats`, com um
fallback que o browser sempre consegue ler. Um miss redimensiona, converte e grava o resultado em
`CacheDirectory`; um hit serve os bytes do cache com `Cache-Control: public, max-age=<CacheTtlSeconds>`.
Uma fonte maior que `MaxSourceSize` é recusada em vez de decodificada, venha de onde vier: o
otimizador e o gerador de placeholder param de ler no limite, então um stream aberto por quem chama
segue o mesmo limite de um arquivo em `wwwroot`.

### O que ele lê, e o que volta

Uma fonte é lida quando os seus bytes são um JPEG, PNG, GIF, WebP ou BMP, diga o nome o que disser.
Um `.tiff` é recusado antes de ser aberto, e um arquivo que o otimizador não consegue ler, ou cujo
cabeçalho pede mais de 16.383 × 16.383 pixels, recebe **400** sem nenhum pixel decodificado. O
otimizador roda sobre o SkiaSharp, e os nativos dele para Linux, macOS e Windows vêm com o pacote,
então não há nada para instalar nem chave de licença para configurar.

- **Orientação.** A orientação que a câmera gravou é aplicada aos pixels, então `w` é a largura
  como exibida, e `ImageOptimizer.GetDimensionsAsync` responde o tamanho como exibido.
- **Animação.** Um GIF ou WebP animado é servido como está, com o próprio content type, como o
  otimizador do Next.js serve: nenhum encoder aqui escreve quadros.
- **A resposta.** Ela vem num dos formatos que um encoder daqui escreve, então `Formats` aceita
  `image/webp`, `image/png` e `image/jpeg`, e qualquer outro, `image/avif` inclusive, para o app na
  inicialização. Os pixels são sRGB e não levam perfil de cor, o que o browser lê como sRGB.

## Opções

| Opção | Padrão | Significado |
| --- | --- | --- |
| `DefaultQuality` | `75` | Qualidade quando a requisição não diz. |
| `Qualities` | `50, 75, 90, 100` | As qualidades em que ele codifica; o `q` de uma requisição é arredondado para a mais próxima, então um arquivo não vira uma cópia por `q` (*Desde 0.2.0-preview.68*). O `DefaultQuality` é uma delas. |
| `DeviceSizes` | `640, 750, 828, 1080, 1200, 1920, 2048, 3840` | Larguras para imagens de largura total. |
| `ImageSizes` | `32, 48, 64, 96, 128, 256, 384` | Larguras para imagens menores que a viewport. |
| `Formats` | `image/webp` | Formatos de saída, melhor primeiro: `image/webp`, `image/png`, `image/jpeg`. |
| `CacheTtlSeconds` | `14400` | O que a resposta diz ao browser. |
| `CacheDirectory` | `<temp>/equantic-images-<user>/<app>` (*Desde 0.3.0-preview.3*) | Onde os resultados codificados ficam. |
| `MaxCacheSize` | `512 MiB` | O máximo que o cache guarda em disco; passando dele, saem as cópias mais antigas (*Desde 0.2.0-preview.68*). Há uma cópia por arquivo, seja qual for a grafia da url. |
| `MaxSourceSize` | `10 MB` | Acima disso a fonte é recusada, lida pelo endpoint ou entregue por quem chama. |

### Configurações por ambiente

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class ImageOptimizationOptionsValidator" src="src/eQuantic.UI.Images" -->

Cada opção também é lida da configuração do app, e o que o `UseImageOptimization` diz vale sobre ela:

```json
"Eq": {
  "Images": {
    "Qualities": [ 60, 80 ],
    "DefaultQuality": 80,
    "CacheDirectory": "/var/cache/acme/images"
  }
}
```

Uma lista que a seção nomeia toma o lugar da padrão. Um `CacheDirectory` relativo fica sob a raiz de conteúdo do app, e
sem nenhum as cópias vão para uma pasta do próprio app sob a pasta temporária do sistema, que nenhum outro usuário da
máquina consegue abrir, então um app publicado não precisa de configuração para guardá-las. O servidor registra no log a
pasta que usa, e uma pasta em que ele não pode escrever custa só as cópias: cada imagem é então otimizada para a
requisição que a pede. Um valor que o otimizador não pode
receber para o app na partida, com um erro que nomeia a chave.

## Placeholders desfocados

O `BlurPlaceholderGenerator` transforma um stream ou um arquivo numa data URL base64 minúscula.
Obtido dos serviços que o `UseImageOptimization` registra, ou injetado, ele não lê nenhuma fonte
além do `MaxSourceSize` do app:

```csharp
var placeholders = app.Services.GetRequiredService<BlurPlaceholderGenerator>();
var placeholder = await placeholders.GenerateFromFileAsync("wwwroot/images/hero.jpg");
```

É um utilitário autônomo pelo mesmo motivo que o endpoint é: o vocabulário não tem propriedade de
placeholder para receber o resultado.

## Veja também

- [Componentes](Components-pt-BR): o resto do vocabulário
- [Design System](DesignSystem-pt-BR): tokens, incluindo o par de `ColorToken` que o `DarkSource` espelha
- [Estilo](Styling-pt-BR): o `HtmlElement` e a saída de emergência só-web
