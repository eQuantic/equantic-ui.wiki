# Ecossistema de ícones

> 🌐 Esta página em: **[English](Icons)** · Português

O eQuantic.UI oferece um ecossistema de ícones abrangente e extensível. Ele suporta vários conjuntos de ícones populares prontos para uso, todos integrados por um modelo de componente unificado.

## 🚀 Começo rápido

Para usar ícones no seu projeto, instale o pacote do conjunto desejado e o pacote de componentes.

```bash
dotnet add package eQuantic.UI.Components
dotnet add package eQuantic.UI.Lucide
```

### Uso

Nada para registrar. Um pacote é um **catálogo de `IconGlyph`**: você nomeia o glifo que quer e o
compilador embute só aquele:

```csharp
using eQuantic.UI.Lucide;

Glyph(LucideIcons.Search)
Glyph(LucideIcons.Check, size: 20)
```

Os tamanhos são a lista branca do §07 (16 / 20 / 24 / 32). Para um tamanho fora dessa lista, o
`Vector(glyph, size)` desenha os mesmos caminhos sem o contrato de ícone — e o
`Vector(glyph, size, height: h)` dá a uma figura não quadrada o aspecto próprio dela (desde a
0.2.0-preview.28; o conector de um diagrama foi o caso). O `Icon(...)` é a fábrica
do enum `Icons` curado do próprio framework. Veja [DeclarativeSurface](DeclarativeSurface-pt-BR) para
entender por que os dois têm nomes diferentes.

Como você nomeia o glifo, nada resolve em tempo de execução e dois pacotes nunca podem discordar
sobre um nome: não há busca a se perder.

| Pacote                             | Descrição                                                       |
| ---------------------------------- | --------------------------------------------------------------- |
| `eQuantic.UI.Lucide`               | Ícones bonitos e consistentes (conjunto padrão).                |
| `eQuantic.UI.Heroicons`            | Ícones SVG feitos à mão pelos criadores do Tailwind CSS.        |
| `eQuantic.UI.RadixIcons`           | Um conjunto nítido de ícones 15×15 desenhado pelo time do Radix UI. |
| `eQuantic.UI.TablerIcons`          | Mais de 4200 ícones pixel-perfect para design web.              |
| `eQuantic.UI.FontAwesome6.Solid`   | O conjunto de ícones mais popular do mundo (variante Solid).    |
| `eQuantic.UI.FontAwesome6.Regular` | Ícones Font Awesome 6 Regular.                                  |
| `eQuantic.UI.FontAwesome6.Brands`  | Ícones de marcas do Font Awesome 6.                             |
| `eQuantic.UI.Phosphor`             | Uma família flexível de ícones para interfaces, diagramas e mais. |
| `eQuantic.UI.SimpleIcons`          | Mais de 3000 ícones SVG de marcas populares.                    |
| `eQuantic.UI.BootstrapIcons`       | Biblioteca livre, de alta qualidade e open source, com mais de 2.000 ícones. |
| `eQuantic.UI.Iconoir`              | Um conjunto de alta qualidade com mais de 1500 ícones open source. |
| `eQuantic.UI.MaterialSymbols`      | Os Material Symbols do Google: 16.284 glifos, o maior pacote aqui. |

## Glifos de pacote, write-once

Um pacote de ícones é um **catálogo de `IconGlyph`**: dados de caminho neutros em relação ao alvo,
então a mesma entrada serve o realizador web como SVG inline e o atlas nativo como geometria de
glifo. Desenhe um com `Glyph`:

```csharp
using eQuantic.UI.MaterialSymbols;

Glyph(MaterialSymbolsIcons.PlayArrowRounded)
Glyph(MaterialSymbolsIcons.ExpandMore, size: 20)
```

`Glyph`, não `Icon`: o `Icon` é a fábrica do enum `Icons` curado do próprio framework, e a superfície
declarativa não tem sobrecargas. Veja [DeclarativeSurface](DeclarativeSurface-pt-BR). Os tamanhos são
a lista branca do §07 (16 / 20 / 24 / 32); para qualquer coisa fora dela, o `Vector(glyph, size)`
desenha os mesmos caminhos sem o contrato de ícone, e um argumento `height:` liberta a caixa do
quadrado.

**Você paga pelo que nomeia.** O eqc embute apenas os glifos que uma página realmente referencia: uma
página que usa dois glifos do Material Symbols emite um módulo de 627 bytes, de um catálogo cuja
fonte tem ~8 MB. O tamanho do pacote é um custo de build, não de download.

*Desde **0.2.0-preview.7***

### Uma nota sobre o Material Symbols

O Google publica o Material Symbols como uma **fonte** variável com os eixos `FILL`, `wght`, `GRAD` e
`opsz`, e os três cortes (outlined, rounded, sharp) são o que aqueles eixos resolvem. Uma display
list de GPU não sabe desenhar uma fonte, então este pacote carrega os caminhos já resolvidos: o corte
vive no **nome** do ícone (`Home`, `HomeRounded`, `HomeSharp`) e não há eixo `FILL`, então `X` e
`XOutline` são duas entradas. Os nomes são os do Iconify em PascalCase, então
`material-symbols:play-arrow-rounded` é `PlayArrowRounded`.

Ele também é o pacote mais pesado que o framework publica (~13 MB de assembly contra os 8 do
Phosphor). Se você precisa de um punhado de ícones e tem escolha, um conjunto menor custa menos para
carregar.

## 🏗️ Arquitetura técnica

O sistema de ícones é construído sobre uma arquitetura baseada em provedores:

1. **`IIconProvider`**: interface em `eQuantic.UI.Core` para resolver SVGs.
2. **Componente `Icon`**: componente unificado em `eQuantic.UI.Components` que usa os provedores registrados.
3. **Gestão de assets**: os ícones são renderizados como SVGs leves diretamente no DOM, mantendo compatibilidade total com estilo CSS (cores, tamanhos, animações).

## 🔄 Conjuntos de ícones próprios

Você pode implementar o seu próprio provedor de ícones implementando `IIconProvider` e registrando-o na DI:

```csharp
public class MyIconProvider : IIconProvider
{
    public bool CanResolve(string name) => /* verifica se o ícone existe */;

    public IComponent? CreateIcon(string name, int size = 24, double strokeWidth = 2,
        string color = "currentColor", string? className = null)
    {
        // Retorna o componente SVG
    }
}

// Registre no Program.cs
builder.Services.AddSingleton<IIconProvider, MyIconProvider>();
```
