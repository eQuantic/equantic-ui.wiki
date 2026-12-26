# C# no editor de código

> 🌐 Esta página em: [English](CodeEditorCSharp) · **Português** · [Español](CodeEditorCSharp-es) · [Français](CodeEditorCSharp-fr) · [Deutsch](CodeEditorCSharp-de)

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class CSharpProject" src="src/eQuantic.UI.Code.CSharp" -->

Um [editor de código](CodeEditor-pt-BR) colore C# e completa as suas palavras-chave sozinho. Para conhecer os tipos por
trás de um nome, o que vem depois de um ponto e o que um método recebe, ele precisa do compilador. O
`eQuantic.UI.Code.CSharp` põe o Roslyn, o compilador do próprio .NET, por trás do editor. É um pacote à parte, então um
app que não edita C# não traz nada dele.

## Como ativar

```xml
<PackageReference Include="eQuantic.UI.Code.CSharp" />
```

```csharp
using eQuantic.UI.Code.CSharp;

public sealed class ScriptScreen : StatefulComponent
{
    private readonly CSharpProject _project = new();
    private string _code = "var total = new[] { 1, 2, 3 }.Sum();";

    public override VisualNode Build(ComponentContext context) => new CodeEditor(_code, "csharp")
    {
        Height = SizeValue.Fill,
        OnChanged = code => _code = code,
        Completions = [_project.File("Script.cs")],
    };
}
```

Um `CSharpProject` é um projeto C# guardado em memória, e `File` é um arquivo dele, que é a quem o editor pergunta. Cada
pergunta leva o texto do próprio editor, então não há nada a manter em dia enquanto alguém digita.

Crie o projeto uma vez, com a tela ou no contêiner, e não no `Build`. Criá-lo inicia os serviços do compilador, e nomear
um arquivo começa a ler o projeto, então um editor aberto um instante depois não espera por nenhum dos dois.

## Os arquivos do projeto

`Add` põe um arquivo no projeto, e todos os outros veem os tipos dele.

```csharp
_project.Add("Shapes.cs", File.ReadAllText(path));
_project.Remove("Old.cs");
```

O caminho é o nome pelo qual o projeto conhece o arquivo. Nada é lido do disco: um app que edita arquivos entrega o texto
deles.

Dois editores sobre dois arquivos de um projeto o compartilham. Um arquivo é, para os outros, o texto com que foi
perguntado por último. Defina `Document` quando o texto de um editor muda, e o outro vê a mudança na sua próxima pergunta:

```csharp
OnChanged = code => _shapes.Document = CodeDocument.FromText(code),
```

## As configurações do projeto

`CSharpProjectSettings` diz o que um csproj diz, com as mesmas palavras. Cada uma tem o valor de um projeto novo.

```csharp
var project = new CSharpProject(new CSharpProjectSettings
{
    References = [.. CSharpProjectSettings.FrameworkReferences, typeof(Order).Assembly.Location],
    Usings = ["Shop.Orders"],
    DefineConstants = ["TRIAL"],
});
```

| Configuração | Sem ela |
|---|---|
| `AssemblyName` | `App` |
| `References`, os caminhos dos assemblies | o .NET em que o app roda |
| `ImplicitUsings` | ligado: `System`, `System.Linq` e os outros de um projeto novo |
| `Usings`, namespaces que todo arquivo também vê | nenhum |
| `LangVersion` | `latest` |
| `Nullable` | ligado |
| `AllowUnsafeBlocks` | desligado |
| `DefineConstants` | `TRACE` e `DEBUG` |

`FrameworkReferences` é o que tem um projeto que não nomeia nenhuma referência: o .NET para o qual o app é escrito, cujos
tipos têm a sua documentação. Com ele vêm os símbolos que um build define para essa versão, `NET10_0` e
`NET8_0_OR_GREATER` entre eles, diga `DefineConstants` o que disser. Um arquivo XML ao lado de um assembly seu, com o nome dele, é a sua documentação.

## O que ele completa

- **Membros, tipos, variáveis locais e palavras-chave** do lugar em que o cursor está, de todo o projeto e das suas
  referências.
- **Depois de um caractere que começa algo**: um ponto, o espaço depois de `new` ou `override`, `<` num comentário de
  documentação, `#` de uma diretiva. Um argumento, depois de um `(`, de um `[` ou de uma vírgula e do seu espaço, abre uma
  lista só onde se espera um valor que a lista pode nomear, como o de um enum, então Enter depois de qualquer outro começa
  uma linha.
- **Dentro de uma string que é um padrão**: as partes de uma expressão regular e do formato de uma data, escritas como a
  string precisa delas, com os seus escapes.
- **A entrada selecionada diz o que é**: a sua assinatura ao lado dela, a sua documentação embaixo da lista.
- **Uma entrada que é mais do que um nome escreve tudo.** `override ToS` oferece `ToString()`, e aceitá-la escreve o
  método inteiro no lugar da palavra-chave, com a indentação do arquivo e o cursor no corpo dele, como um só
  passo de desfazer. Um `await` digitado depois de uma chamada vai para antes dela.
- **Um caractere digitado em seguida aceita a entrada que a palavra abrevia**, como no Visual Studio: `Cons.` aceita
  `Console` e segue. Qualquer outra palavra fica como foi digitada, e também `items[start..]`, `new { Name = "a" }`, um
  descarte e um nome ainda não declarado. Sem nenhuma letra digitada, é aceita a entrada esperada, e aquela a que uma
  tecla ou o ponteiro foi. Onde a palavra pode ser um nome novo, o parâmetro de uma lambda, nenhum caractere aceita.

Um tipo cujo namespace o arquivo não importa não é oferecido. O `using` dele iria para o topo do arquivo, e uma entrada
escreve na sua própria linha. O nome dele, digitado inteiro, fica como foi digitado. Um método a sobrescrever é oferecido quaisquer que sejam os seus tipos, e é escrito sem o
`using`.

## O que ele diz do código

O mesmo arquivo responde às outras perguntas do editor. Passe-o a cada parâmetro que você quer respondido:

```csharp
public override VisualNode Build(ComponentContext context)
{
    var file = _project.File("Script.cs");
    return new CodeEditor(_code, "csharp")
    {
        Height = SizeValue.Fill,
        OnChanged = code => _code = code,
        Completions = [file],
        HoverProviders = [file],
        SignatureProviders = [file],
        DefinitionProviders = [file],
        ReferenceProviders = [file],
        SymbolProviders = [file],
        FoldProviders = [file],
        OnOpenRequested = place => Open(place.Document, place.Range),
    };
}
```

- **O cartão sobre um nome** diz a assinatura dele, a da sobrecarga que a chamada usa, e a documentação.
- **O painel sobre uma chamada** lista o que pode ser chamado ali, e marca o argumento que está sendo escrito. Um
  argumento passado pelo nome marca aquele parâmetro, onde quer que ele esteja.
- **Ir para a definição, para o tipo e para as implementações** atravessa os arquivos do projeto. Um lugar em outro
  arquivo chega a `OnOpenRequested` com o nome pelo qual o projeto o conhece. O tipo de um `List<Circle>` é `Circle`, e
  um tipo parcial tem tantos lugares quantas partes. Um membro de um assembly não tem texto para onde ir.
- **As referências** são as do projeto inteiro, com a declaração entre elas.
- **Ir para o símbolo** lista os tipos, os membros deles e as funções locais, cada um com o tipo e os parâmetros.
- **Um corpo recolhe para a linha que o nomeia**, com a linha da chave que o fecha. As linhas de `using`, os
  comentários, as regiões e os casos de um `switch` também recolhem.

Os símbolos e os trechos que recolhem vêm só do texto, então um arquivo que não compila tem os dois.

## Onde ele roda

Num app de desktop no [Photon](Photon-pt-BR), no processo do app. Nenhum pedido sai dele, e nenhum outro processo é
iniciado. Uma pergunta trabalha em outra thread que não a que desenha.

Num telefone ele não é suportado: o .NET que o pacote publica ao lado de um app de desktop fica fora do de um telefone.

Uma página não pode rodá-lo: o navegador não tem .NET. Um componente que nomeia um dos seus tipos na web falha o build com
[EQ2010](Diagnostics-pt-BR).

## Publicar o app

Não há nada a declarar. O app completa igual publicado e a partir do seu build, com a documentação: com trimming, em um único
arquivo, ou numa máquina sem .NET instalado. Compilado antes da execução (`PublishAot`) não é suportado.

`dotnet publish` escreve o .NET do qual o seu código é completado, 37 MB, na pasta `csharp-references` ao lado do app.
Ela vai aonde o app for. Um app que leva o seu .NET (`SelfContained`) tem a pasta ao lado do seu build também. O Roslyn
é mantido inteiro, por isso um app com trimming fica cerca de 40 MB maior com o pacote do que sem ele, e o seu build
nomeia os assemblies do Roslyn no aviso IL2104. É esperado.
