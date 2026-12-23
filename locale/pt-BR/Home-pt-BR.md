# Wiki de Documentação do eQuantic.UI

> 🌐 Esta página em: [English](Home) · **Português** · [Español](Home-es) · [Français](Home-fr) · [Deutsch](Home-de)

O **eQuantic.UI** constrói apps web só com C#. Você escreve um componente uma vez, como uma classe
C#: o servidor o renderiza em HTML, o build compila a mesma classe em JavaScript para o browser, e um
motor experimental, o [Photon](Photon-pt-BR), consegue desenhá-lo como app nativo no desktop e no
celular. Não há JavaScript, CSS nem linguagem de marcação para escrever, e nada para instalar além
do .NET SDK.

Uma página é uma classe C#:

```csharp
[Page("/")]
public sealed class HomePage : StatefulComponent
{
    private int _count;

    public override VisualNode Build(ComponentContext context) =>
        Column(gap: Space.S4, children: [
            Text($"Pressed {_count} times", TypeRole.Title),
            Button("Press me", onPressed: () => SetState(() => _count++)),
        ]);
}
```

`_count` é o estado da página, `Build` descreve o que a página mostra, e `SetState` muda o estado e
mostra a página de novo. O resto desta documentação parte daí.

## Experimente primeiro

**[ui.equantic.tech/playground](https://ui.equantic.tech/playground)**: escreva um componente em
C#, aperte Run e veja renderizar. Quem o compila é o mesmo compilador que o seu build usa, então o
que você vê é o que o framework faz. Nada para instalar.

O próprio site, **[ui.equantic.tech](https://ui.equantic.tech)**, é um app eQuantic.UI construído a
partir dos pacotes do nuget.org.

## Por onde começar

Na primeira vez, leia estas páginas em ordem. Cada uma parte da anterior:

1. [Primeiros passos](GettingStarted-pt-BR): crie um app, rode-o e leia o código que o template te dá.
2. [Tutorial](Tutorial-pt-BR): construa uma lista de tarefas com login, passo a passo.
3. [Superfície declarativa](DeclarativeSurface-pt-BR): como uma tela é escrita, com `Column`, `Row`,
   `Text`, `Button` e os seus próprios componentes.
4. [Componentes](Components-pt-BR): a biblioteca de componentes.
5. [Design System](DesignSystem-pt-BR) e [Estilo](Styling-pt-BR): aplique um tema ao app e estilize
   uma caixa.
6. [Formulários](Forms-pt-BR): campos, validação e envio.
7. [Onde o seu código roda](WhereCodeRuns-pt-BR): o que roda no browser, e o que roda no servidor.
8. [Rotas e navegação](Routing-pt-BR): páginas, links, e como ir de uma para outra.
9. [Integração com o servidor](ServerIntegration-pt-BR): dados do servidor com Server Actions, e
   configuração.
10. [Segurança](Security-pt-BR) e [Login](SignIn-pt-BR): quem pode abrir uma página e chamar uma
   action, e a página onde se faz login.
11. [Testes](Testing-pt-BR): teste um componente sem browser.
12. [Deploy](Deploy-pt-BR): publique o app e rode-o num servidor.

A barra lateral mantém essa ordem e depois traz as seções para abrir quando você precisar delas:
**Como funciona** (a arquitetura, e o que significa escrever uma vez), **Referência** (o C# que o
browser roda, cada diagnóstico de build e os componentes especializados), **Outros destinos** (apps
nativos com o Photon, e email), **Detalhes internos** (como o compilador e o runtime são
construídos) e **Versões** (o que cada release trouxe, o que ele pede do seu código e o que vem a
seguir).

## Onde o seu código roda

Vale saber desde a primeira página: os campos de uma página, o `Build` dela e os handlers rodam no
**browser**, compilados a partir do seu C#. Código que precisa ficar no servidor (um banco de dados,
um arquivo, um segredo) vai num método marcado com `[ServerAction]`, que a página chama com `await`
como se fosse local. [Primeiros passos](GettingStarted-pt-BR#onde-o-seu-código-roda) mostra um, e
[Recursos C# suportados](SupportedFeatures-pt-BR) e [Diagnósticos](Diagnostics-pt-BR) dizem o que o
browser consegue rodar e o que faz o build falhar.

[Onde o seu código roda](WhereCodeRuns-pt-BR) conta a história inteira, com um glossário das palavras
que a documentação usa para ela.

## Marcas de versão

Uma feature que chegou num release recente diz isso sob o título, como *Desde **0.2.0-preview.7***.
Uma seção sem marca é anterior às marcas, não à feature.

No site da documentação, o menu de versão no topo fixa todas as páginas no release que você
escolher. Nada some: cada seção que veio depois daquele release diz qual release a traz, então uma
leitura mostra o que a sua versão tem e o que atualizar acrescentaria. O [Changelog](Changelog)
lista todos os releases, e [Atualizar de versão](Upgrading-pt-BR), o que cada um pede para você mudar.

## Para quem contribui

As marcas de versão são derivadas do git, nunca escritas de memória:

```bash
c=$(git log --diff-filter=A --format=%h -- path/to/File.cs | tail -1)   # o commit que adicionou
git tag --contains $c --sort=v:refname | head -1                        # o primeiro release com ele
```

Cada marca é escrita **duas vezes**, e isso é deliberado. A linha em itálico é para quem lê no
GitHub; o comentário HTML ao lado é o mesmo fato numa forma que uma máquina consegue filtrar, e é
invisível aqui:

```markdown
*Desde **0.2.0-preview.20***  <!-- eq:since 0.2.0-preview.20 symbol="class InView" src="src/eQuantic.UI.Primitives" -->
```

`symbol` é de onde a versão foi DERIVADA, para que a próxima pessoa possa reexecutar os dois
comandos acima contra a mesma coisa em vez de confiar no número. `src` estreita a busca quando o
nome não é único, e `note` substitui `symbol` quando nenhum símbolo sozinho responde.

Onde a marca fica é o que ela cobre:

- **Sob um título**, cobre aquela seção, até o próximo título do mesmo nível ou superior.
  É a primeira coisa sob o título, e a única marca ali.
- **Antes de qualquer título**, cobre a página inteira: é assim que uma página que não existia
  num release antigo diz isso. `Storage`, `Analytics`, `Markdown` e `Mermaid` fazem isso hoje.
- **`<!-- eq:releases -->` antes de qualquer título** faz de cada título `## <versão>` a marca da
  própria seção, sem linha em itálico, já que o título já nomeia o release. Só o
  [Changelog](Changelog) usa isso, e um teste falha o build quando o Changelog não tem entrada para o
  release a partir do qual o site é construído.

O que um release posterior acrescenta a uma seção é uma subseção própria, com o próprio título e a
própria marca, e o texto antigo continua acima dela como estava. O site dá a seção inteira à última
marca que há nela, onde quer que essa marca esteja, então uma marca no meio da seção diz a um leitor
de um release antigo que o texto acima dela não está no dele. Um teste lê cada página em cada idioma,
e falha o build nomeando cada marca que está em qualquer outro lugar.

O site lê essas marcas; um teste falha o build quando o comentário e a linha em itálico discordam.
Marcas escritas dentro de uma frase ou numa célula de tabela são só prosa, e nada filtra por elas
ainda.

O índice [`docs/`](https://github.com/eQuantic/equantic-ui/blob/main/docs/README.md) do repositório guarda as auditorias de arquitetura e os planos em curso.
