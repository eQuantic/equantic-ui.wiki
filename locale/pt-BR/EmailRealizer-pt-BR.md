# Renderização de Email (Track M)

> 🌐 Esta página em: [English](EmailRealizer) · **Português** · [Español](EmailRealizer-es) · [Français](EmailRealizer-fr) · [Deutsch](EmailRealizer-de)

*Desde **0.2.0-preview.45***  <!-- eq:since 0.2.0-preview.45 symbol="public static class EmailRealizer" -->

> **Estado: o núcleo SAIU na 0.2.0-preview.45** (merge em 2026-08-25).
> `EmailRealizer` e `EmailRenderer` existem em `eQuantic.UI.Email` com o vocabulário abaixo. Ainda
> à frente: a matriz de clientes reais (um sample gerado contra Gmail/Outlook/Apple Mail) e os pins
> de HTML quando a saída assentar.

Escrever o email em C# com os mesmos componentes com que se escreve uma página, e receber de volta
um HTML que um cliente de email realmente renderiza.

## Por que isso encaixa na arquitetura em vez de brigar com ela

Um componente aqui é uma árvore de `VisualNode` que não sabe nada sobre seu alvo. O realizador web a
transforma em DOM e CSS; o Photon a transforma em pintura na GPU. **Email é um terceiro realizador**
: um alvo cujo motor de render é muito restritivo, o que é arquiteturalmente a mesma forma de um
alvo sem DOM nenhum.

Nada na camada de autoria muda. Os mesmos `Column`, `Text`, `Image` e tokens de tema, o mesmo
`Build(context)`.

## O que já existe

Duas peças estão na árvore hoje, verificadas lendo o código:

- **`WebRealizer.Lower(node, theme, typeScale, styles: null)`**: sem o sink de estilos, os estilos
  ficam **inline** no elemento em vez de virarem classes atômicas deduplicadas. Estilo inline é a
  restrição mais dura do email, e esse caminho já o produz.
- **`HtmlRenderer.RenderNode(...)`** transforma a árvore rebaixada numa string de HTML.

Ou seja, *"componente C# → HTML com estilos inline"* são duas chamadas que já existem. O que falta é
tudo o que diz respeito ao meio.

## O que o email realmente exige

| Exigência | Por quê | Onde o realizador web difere |
|---|---|---|
| Layout em `<table>` aninhada | O Outlook no Windows renderiza com o motor do **Word**: sem flexbox, sem grid | `Row`/`Column` descem para `FlexDirection` |
| Só `style=""` inline | Blocos `<style>` e CSS externo são removidos ou ignorados por vários clientes | Classes atômicas + folha de estilo (o caminho do sink) |
| Cores literais | Custom properties do CSS não são resolvidas | Tokens emitem `var(--eq-color-…, fallback)` |
| URL absoluta de imagem ou CID | URIs `data:` são descartadas pelo Gmail | Assets assumem uma origem servida |
| Largura restrita | ~600px é a convenção que todo cliente tolera | Páginas são fluidas |
| Nenhuma interação | Sem JS, sem hover na maioria dos clientes, sem contêiner rolável | `Pressable`, `ScrollView` e estados de hover existem |

## Desenho

Um pacote novo, `eQuantic.UI.Email`, dependendo apenas de **Primitives** e **Core**, nunca de
`eQuantic.UI.Web`, para que os dois realizadores não possam derivar um para dentro do outro.

```csharp
// Escrito exatamente como uma página.
public sealed class WelcomeEmail(string name) : StatelessComponent
{
    public override VisualNode Build(ComponentContext context) =>
        Column(gap: Space.S4, children: [
            Image(Assets.Logo, width: 132, height: 26),
            Text($"Bem-vindo, {name}", TypeRole.Heading),
            // O botão à prova de balas: um Link em volta de um Box pintado. Um Button é um
            // Pressable, que nenhum email consegue realizar.
            Link("https://…", Box(new BoxStyle
            {
                Background = context.Theme.Colors(Variant.Primary).Base,
                Padding = EdgeInsets.Symmetric(Space.S4, Space.S2),
            }, Text("Confirme seu endereço", TypeRole.Label, context.Theme.Colors(Variant.Primary).OnBase))),
        ]);
}

// Renderizado onde é enviado.
EmailMessage message = EmailRenderer.Render(new WelcomeEmail("Edgar"), theme);
// message.Html          rebaixado para tabelas, totalmente inline
// message.PlainText     gerado da MESMA árvore, não escrito duas vezes
```

`EmailMessage` carrega as duas partes porque uma mensagem multipart precisa das duas, e gerar a
alternativa em texto a partir da árvore é o único jeito de ela ficar em dia com o HTML.

Uma mensagem diz o seu idioma. Passe a cultura dela,
`EmailRenderer.Render(new WelcomeEmail("Edgar"), theme, culture: CultureInfo.GetCultureInfo("pt-BR"))`,
e o documento diz `<html lang="pt-BR">`, que os leitores de tela e os clientes que hifenizam ou
traduzem leem. A árvore é renderizada nessa cultura, então um número, uma data ou um texto
localizado que um componente escreve no `Build` sai no mesmo idioma, enquanto o markup é o mesmo em
qualquer cultura. Sem cultura, a mensagem diz inglês, como sempre disse (*Desde 0.2.0-preview.64*).

## Fatias

**M0: medir antes de construir.** *Feita, e mudou o plano.* Além dos dois achados esperados
(layout flex, cores `light-dark()`), um terceiro que o plano não tinha: **a tipografia vive nas
classes `eq-type-*`**, e um email não tem folha de estilos, então todo texto saía num tamanho só. A
M2 cresceu para inlinar a rampa do tema em cada texto. A metade restante da M0 é humana: o sample
gerado contra caixas de correio reais.

**M1: rebaixar para tabelas.** *Feita.* `Box`, `Row`, `Column` e `Gap` viram `<table>`/`<tr>`/`<td>`
aninhados, com padding de célula e linhas espaçadoras. Alinhamento mapeia para `align`/`valign`. É o
grosso do track.

**M2: estilos inline e tema literal.** *Feita (mais a rampa de tipo inlinada).* Reusar o caminho sem sink; resolver todo token para uma cor e
um comprimento literais, para nada depender de custom properties. Densidade e escala de tipo
resolvem uma vez, na renderização.

**M3: casca do documento.** *Feita.* `EmailDocument`: doctype, o conjunto de `<meta>`, o contêiner de 600px,
a linha invisível de preheader, e o meta de modo escuro que os clientes honram.

**M4: cerca do vocabulário.** *Feita.* Diagnósticos nomeando o que um email não faz: `ScrollView`,
`Pressable`, `Draggable`, estilo de hover e foco, `position: absolute`. Um `Link` vira `<a>`: em
volta de um `Text`, um sublinhado, e em volta de um `Box` pintado, o botão à prova de balas, uma
âncora do tamanho da própria caixa e sem sublinhado. Um `Button` é um `Pressable`, então é recusado
como um. Uma `Image` sem URL absoluta é um erro, não uma figura quebrada na caixa de entrada de
alguém.

**M5: alternativa em texto puro.** *Feita.* Percorrer a mesma árvore para a parte `text/plain`.

## O que a revisão ensinou ao contrato

A fatia passou por cinco rondas de revisão (32 achados) e o que sobreviveu são regras que valem ser
ditas:

- **Propriedade que o meio não expressa é cercada, não aproximada**: tinta em gradiente e `MaxLines`
  atiram nomeando a saída, porque um sólido no lugar é outra tinta que ninguém escolheu, e mostrar mais
  texto do que o autor limitou é divergência de conteúdo.
- **Propriedade que o meio expressa diferente é honrada**: padding de contêiner (tabela-envelope de
  uma célula), `Cross` e `AlignSelf` por filho (alinhamento da célula), raios por canto, bordas,
  elementos de heading, `aria-label` do `Link.Label`.
- **`MainAlign` é vácuo aqui, documentado em vez de cercado**: uma tabela de email dimensiona-se ao
  conteúdo, então não há espaço livre a distribuir, então todo valor renderiza igual, o que é fiel.
- **Um componente quebrado falha o ENVIO.** Componentes expandem via `Build`, não o
  `BuildContained` do web: uma caixa de erro é certa numa página viva que um developer está olhando
  e errada numa mensagem prestes a chegar à caixa de entrada de um leitor vestida de conteúdo.
  Desde a 0.2.0-preview.55 um ciclo falha o envio do mesmo jeito: o percurso compartilha a contagem
  de profundidade da costura através de `ComponentBoundary.Enter`, e depois do limite lança
  `InvalidOperationException` em vez de conter. Antes, um componente que construía a si mesmo era um
  `StackOverflowException`, que nada consegue capturar, e o processo que enviava morria sem relatar
  nada.
- **Endereços são parseados, não checados por prefixo**; valores de atributo são codificados; um
  `Link` em volta de runs com link recusa aninhar âncoras, nomeando a escolha.

## Cercas

- **Nunca um bloco `<style>`**, mesmo onde um cliente o suporte. Uma regra vence uma matriz de
  exceções.
- **Sem interatividade.** Um email é uma página impressa que por acaso tem links.
- **Sem gambiarra por cliente dentro dos componentes.** O que o Outlook precisa mora no realizador,
  nunca em algo que um autor escreve.
- **Anexos e envio não são nossos.** A saída é HTML mais texto; enviar é trabalho da app (MailKit,
  SES, o que ela já usa).

### Uma imagem tem tamanho em pixels

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="private static (float Width, float Height) EmailBox" src="src/eQuantic.UI.Email" -->

Um e-mail escreve `width` e `height` de uma imagem em pixels, como atributos e como estilo inline. Um lado que a
imagem omite é derivado do outro e do aspecto dela, arredondado para um pixel inteiro, e `ImageFit.Contain`
continua deixando a altura com o cliente.

```csharp
var logo = new ImageSource("https://example.com/logo.png", 264, 70);
Image(logo, width: 132, label: "Example")   // width="132" height="35"
```

Uma imagem cuja largura ou altura é `SizeValue.Fill` ou `SizeValue.WindowMinus` é recusada com uma
`NotSupportedException`: dê a ela uma largura em dp.

## Como se testa

As mesmas duas redes que o resto do framework usa:

- **Pins de HTML**, regenerados de propósito como as fixtures transpiladas, para que uma mudança de
  layout apareça como diff e não como surpresa.
- **Uma matriz de clientes como conformidade**, rodada contra clientes reais e registrada: a regra
  do "o browser é o árbitro" vale aqui ainda mais forte, porque clientes de email estão mais longe de
  uma especificação do que browsers estão.
