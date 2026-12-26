# eQuantic.UI.Lottie

> 🌐 Esta página em: [English](Lottie) · **Português** · [Español](Lottie-es) · [Français](Lottie-fr) · [Deutsch](Lottie-de)

O pacote `eQuantic.UI.Lottie` oferece suporte a animações de alta performance usando os formatos `.lottie` e `.json` através do web component **@dotlottie/player-component**.

## Instalação

Adicione o pacote ao seu projeto e registre o serviço:

```csharp
builder.Services.AddUI(options =>
{
    options.UseLottie();
});
```

## Uso básico

O componente `LottiePlayer` cuida do carregamento dos assets automaticamente via `IRequireAssets`.

```csharp
new LottiePlayer
{
    Src = "https://assets.lottiefiles.com/animation.json",
    Autoplay = true,
    Loop = true,
    Width = "300px"
}
```

## Suporte a dotLottie

Recomenda-se usar o formato `.dotlottie` para arquivos menores e melhor performance.

```csharp
new LottiePlayer
{
    Src = "https://example.com/animation.lottie",
    Height = "400px",
    Controls = true
}
```

## Propriedades

| Propriedade    | Tipo      | Descrição                                             |
| :------------- | :-------- | :--------------------------------------------------- |
| **Src**        | `string`  | URL do arquivo de animação (`.json` ou `.dotlottie`). |
| **Autoplay**   | `bool`    | Inicia a animação automaticamente. Padrão: `true`.    |
| **Loop**       | `bool`    | Repete a animação em loop. Padrão: `true`.            |
| **Speed**      | `double`  | Multiplicador da velocidade de reprodução. Padrão: `1`. |
| **Background** | `string`  | Cor de fundo. Padrão: `transparent`.                  |
| **Width**      | `string?` | Propriedade CSS de largura.                           |
| **Height**     | `string?` | Propriedade CSS de altura.                            |
| **Controls**   | `bool`    | Mostra a interface nativa de controles do player.     |

## Uma página que nomeia o player ainda não compila

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="HasARuntimeTwin" src="src/eQuantic.UI.Compiler" -->

O runtime do browser não tem nada deste pacote. Uma página que nomeia `LottiePlayer` no seu código falha o build com
`EQ2004` ([Diagnósticos](Diagnostics-pt-BR)), que diz a linha. Antes ela compilava: o servidor desenhava a página, e ela
parava no browser. O player volta às páginas quando tiver a sua parte no browser ([#2378](https://github.com/eQuantic/equantic-ui/issues/2378)).
