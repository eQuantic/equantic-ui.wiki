# Primeiros Passos

> 🌐 Esta página em: [English](GettingStarted) · **Português** · [Español](GettingStarted-es) · [Français](GettingStarted-fr) · [Deutsch](GettingStarted-de)

> Não quer instalar nada ainda? **[Experimente no playground](https://ui.equantic.tech/playground)**,
> o mesmo compilador, no seu browser.

Três comandos, sem Node, sem bundlers, sem JavaScript:

```bash
dotnet new install eQuantic.UI.Templates
```

```bash
dotnet new equantic-app -n MeuApp
```

```bash
cd MeuApp && dotnet run
```

Abra a URL impressa: uma página com tema, renderizada no servidor, com um contador. Aperte **Count** e
o número sobe sem nenhuma requisição ao servidor: o build compilou a página para JavaScript por você,
com uma toolchain que vem dentro do SDK.

## O código que você acabou de rodar

A página é `Pages/HomePage.cs`. Aqui está o coração dela; o arquivo completo também desenha um
título, uma caixa de fundo, o seletor de idioma e uma linha que conta quantas vezes o botão foi
apertado:

```csharp
[Page("/", Title = "MeuApp")]
public sealed class HomePage : StatefulComponent
{
    private int _count;

    public override VisualNode Build(ComponentContext context)
    {
        var theme = context.Theme;

        return Column(gap: Space.S4, children: [
            Text(Strings.Tagline, TypeRole.BodyM, theme.TextSecondary),
            Row(gap: Space.S3, children: [
                StatTile("Count", $"{_count}"),
                StatTile("Doubled", $"{_count * 2}"),
            ]),
            Row(gap: Space.S3, children: [
                Button("Count", onPressed: () => SetState(() => _count++)),
                Button("Reset", Variant.Outline, onPressed: () => SetState(() => _count = 0)),
            ]),
        ]);
    }
}
```

Cada parte dele é algo que você vai escrever de novo:

- **`[Page("/")]`** faz da classe uma página naquela rota. Outra classe com `[Page("/about")]` é
  outra página, e o roteador navega entre elas sem recarregar.
- **`StatefulComponent`**, porque a página guarda estado: o campo `_count`. Um componente sem estado
  próprio deriva de `StatelessComponent` em vez disso.
- **`Build`** devolve o que a página mostra, como uma árvore de nós. `Column`, `Row`, `Text` e
  `Button` são factories em escopo em todo arquivo, sem `new` e sem `using`
  ([Superfície declarativa](DeclarativeSurface-pt-BR)).
- **`SetState(() => _count++)`** muda o estado e constrói a página de novo. Só o que mudou é
  atualizado no browser.
- **`context.Theme`** é de onde vêm as cores e a tipografia. O tema é escolhido uma vez, no
  `Program.cs`.

O `StatTile` não é do framework. É um componente do próprio template, em `Components/StatTile.cs`:

```csharp
public sealed class StatTile : StatelessComponent
{
    public StatTile(string label, string value)
    {
        Label = label;
        Value = value;
    }

    public string Label { get; init; }
    public string Value { get; init; }

    public override VisualNode Build(ComponentContext context)
    {
        var theme = context.Theme;

        return Box(new BoxStyle
        {
            Padding = EdgeInsets.All(Space.S4),
            Background = theme.Surface,
            CornerRadius = new CornerRadii(theme.Shape(ShapeScale.Medium)),
        },
        Column(gap: Space.S1, children: [
            Text(Label, TypeRole.Caption, theme.TextMuted, maxLines: 1),
            Text(Value, TypeRole.Title, theme.TextPrimary, maxLines: 1),
        ]));
    }
}
```

Por ser um componente, o build gera uma factory `StatTile(...)` a partir do construtor dele, e a
página o compõe exatamente como compõe o `Button`. Escreva um componente e ele entra no vocabulário.

## Onde o seu código roda

A página roda em dois lugares. O servidor a renderiza em HTML na primeira requisição, então a página
já está na tela antes de qualquer script carregar. Depois o browser assume: `_count`, `Build` e os
handlers rodam lá, compilados a partir do seu C#, e é por isso que apertar **Count** nunca chama o
servidor.

Código que precisa rodar no servidor (um banco de dados, um arquivo, um segredo) vai num método
marcado com `[ServerAction]`. A página o chama com `await`, como qualquer método, e o build
transforma a chamada numa requisição:

```csharp
private DateTime? _serverTime;

[ServerAction]
public Task<DateTime> ServerTime() => Task.FromResult(DateTime.UtcNow);

private async Task ShowServerTime()
{
    var time = await ServerTime();
    SetState(() => _serverTime = time);
}

// Dentro do Build: Button("What time is it on the server?", onPressed: () => _ = ShowServerTime())
```

O corpo de uma Server Action nunca chega ao browser, então ela pode usar tudo o que o .NET oferece.
O resto da página fica restrito ao que o browser consegue rodar: ler um arquivo (`System.IO`), chamar
o `HttpClient` diretamente ou bloquear com `.Wait()` ali faz falhar o **build**, com um diagnóstico
que aponta a linha, nunca a página de um visitante. [Integração com o servidor](ServerIntegration-pt-BR)
cobre as actions a fundo, [Segurança](Security-pt-BR), quem pode chamá-las, e
[Recursos C# suportados](SupportedFeatures-pt-BR) e [Diagnósticos](Diagnostics-pt-BR), o que o
browser roda e o que cada erro de build significa.

[Onde o seu código roda](WhereCodeRuns-pt-BR) conta a história inteira, com um glossário das palavras
que a documentação usa para ela.

## O que o template te dá

```
MeuApp/
├─ MeuApp.csproj       # <Project Sdk="eQuantic.UI.Sdk">, essa linha É o pipeline de build
├─ global.json         # pina a versão do SDK (carimbada pelo template)
├─ Program.cs          # AddUI → UseTheme → MapUI, UseRequestLocalization para as culturas
├─ Components/
│  └─ StatTile.cs      # seu primeiro componente; a factory dele é gerada a partir dele
├─ Pages/
│  └─ HomePage.cs      # [Page("/")], um StatefulComponent write-once
└─ Resources/
   ├─ Strings.resx     # suas strings: resx .NET comum, o único artefato de localização
   └─ Strings.pt-BR.resx   # seus acessores (Strings.Tagline) são escritos pelo build
```

- **Páginas**: SSR, hidratação, navegação client-side e um 404 de verdade para rotas desconhecidas
  já vêm ligados. Declare `[Page("/404")]` para personalizar o 404.
- **Dois idiomas de nascença.** A página lê `Strings.Tagline` do resx e renderiza um
  `CultureSwitcher`: clique em Português e a página re-renderiza no lugar. Adicione um terceiro idioma
  criando `Strings.fr.resx` e listando `fr` no `UseRequestLocalization`. Veja
  [Localização](Localization-pt-BR).
- **Tema** é uma linha: troque `PhotonTheme.Instance` por `MaterialTheme.FromSeed(cor)` no
  `Program.cs` e todo componente se rebrandiza, servidor e cliente.
- **Hot reload**: rode com `dotnet watch`, salve um arquivo, e o browser atualiza com a sua página,
  com o estado dela mantido.
- O mesmo código de componente também pode rodar como app nativo no motor experimental Photon. Veja
  [Photon](Photon-pt-BR).

## Começar de uma forma, em vez de uma página em branco

*Desde **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="AppShell" src="src/eQuantic.UI.Templates" -->

O layout acima é o `--shell blank`, o padrão. Os dois templates aceitam o parâmetro, e toda forma se
adapta à janela sem nenhum código seu:

```bash
dotnet new equantic-app -n MeuApp --shell dashboard
```

```bash
dotnet new equantic-native -n MeuApp --shell tabs
```

| `equantic-app` | O que você recebe |
| --- | --- |
| `blank` | Uma página e um contador. |
| `topnav` | Um cabeçalho com links, e uma segunda rota para provar o roteador. |
| `dashboard` | Uma barra lateral acima de 840dp, as mesmas seções embaixo do cabeçalho abaixo disso. |

| `equantic-native` | O que você recebe |
| --- | --- |
| `blank` | Uma tela e um contador. |
| `tabs` | Destinos numa barra inferior, que ficam de pé como rail acima de 600dp. |
| `drawer` | Um painel deslizante no telefone, encaixado ao lado do conteúdo acima de 840dp. |
| `list-detail` | Um painel de cada vez no telefone, dois lado a lado no tablet. |

A forma vive em um arquivo, o `AppShell`, então trocá-la depois é mexer em um arquivo, nunca no ponto
de entrada. Como um shell se adapta, e como uma tela mantém o estado quando muda de lugar, está em
[Componentes write-once](WriteOnceComponents-pt-BR#shells-adaptativos).

## Feeds locais/preview

Enquanto os pacotes não estão no nuget.org, aponte um `nuget.config` para o feed que os carrega:

```xml
<configuration>
  <packageSources>
    <add key="equantic" value="CAMINHO-OU-URL-DO-FEED" />
  </packageSources>
</configuration>
```

## Próximos passos

Continue nesta ordem. Cada página parte da anterior:

1. [Superfície declarativa](DeclarativeSurface-pt-BR): como uma tela é escrita, e como os seus
   componentes entram nela.
2. [Componentes](Components-pt-BR): a biblioteca de componentes, de botões a listas e diálogos.
3. [Design System](DesignSystem-pt-BR) e [Estilo](Styling-pt-BR): aplique um tema ao app e estilize
   uma caixa.
4. [Formulários](Forms-pt-BR): campos, validação e envio.
5. [Onde o seu código roda](WhereCodeRuns-pt-BR): o que roda no browser, o que roda no servidor, e as
   palavras para os dois.
6. [Integração com o servidor](ServerIntegration-pt-BR): rotas, dados do servidor, configuração.

Prefere construir um app inteiro primeiro? O [Tutorial](Tutorial-pt-BR) escreve uma lista de tarefas
com login, passo a passo.
