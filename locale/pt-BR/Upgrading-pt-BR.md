# Atualizar de versão

> 🌐 Esta página em: **[English](Upgrading)** · Português

O que cada release MUDOU debaixo de você, versão a versão — os erros de compilação que vai
encontrar e a resposta de uma linha para cada um.

Cada entrada aqui foi encontrada por uma app real ao atualizar, não derivada de um changelog. Uma
quebra que custou uma hora a alguém e nunca foi escrita custa a mesma hora à próxima pessoa.

---

## Para 0.2.0-preview.47

**Nada quebra.** Dito assim porque a release anterior quebrou quatro coisas e a pergunta passou a
ser razoável. Tudo abaixo é superfície nova, e o código existente compila sem mudar.

O único comportamento que MUDA sem dar erro de compilação: o bundle `.app` de uma app macOS passa a
vir do `dotnet publish` em vez da saída do build, e aterra dentro do diretório de publish. Um script
que copiava o bundle de `bin/<config>/<tfm>/` depois de um publish continua a copiar o de
desenvolvimento — aponte-o para `bin/<config>/<tfm>/<rid>/publish/`.

Se for aqui que liga o `PublishTrimmed` pela primeira vez, saiba que agora é suportado e antes não
era: uma app Photon com trimming abria a janela e ignorava todas as settings, em silêncio. Os avisos
de trim são zero no sample; se vir algum do seu próprio código, é seu.

## Para 0.2.0-preview.46

Quatro coisas deixam de compilar. As quatro têm correção de uma linha, e nenhuma delas é uma
mudança de comportamento no seu próprio código.

### Um ícone é um glifo; um filho é um nó

`Icons.Heart` já não converte sozinho para nó, então um componente que quer um FILHO quer
`Icon(...)` à volta dele:

```csharp
// antes
new IconButton(Icons.Heart, onPressed: Curtir)
new EmptyState(Icons.Search, "Nada aqui")
SelectedGlyph = Icons.HeartFilled

// depois
IconButton(Icon(Icons.Heart), onPressed: Curtir)
EmptyState(Icon(Icons.Search), "Nada aqui")
SelectedGlyph = Icon(Icons.HeartFilled)
```

Os erros são `CS1503` e `CS0029`, e um site relatou dez deles.

A conversão foi removida em vez de corrigida porque não dava para fazer funcionar: uma conversão
implícita num tipo do framework é DESCARTADA em silêncio quando o componente atravessa para
JavaScript — o gêmeo declarava o tipo do glifo e o sítio da chamada emitia a string crua — então a
mesma fonte construía uma coisa no Photon e outra na web. Um nó é o mesmo nó nos dois.

### A factory gerada resolve capacidades sozinha

Um componente que recebe uma capacidade pelo construtor já não a recebe pela factory: a factory
pergunta ao contêiner. Então a aridade cai, e o erro lê-se como se a sua própria superfície gerada
tivesse perdido uma sobrecarga:

```text
No overload for method 'ThemeToggle' takes 1 arguments
```

```csharp
ThemeToggle(controller)   →   ThemeToggle()
```

É esse exatamente o objetivo da mudança — um site estava a passar um `IThemeController` por dois
construtores para chegar a um botão — mas o primeiro erro que você encontra não diz isso.

### Tipos só-de-servidor precisam de dizê-lo

O compilador caminha mais longe do que caminhava, então um tipo que só corre no servidor e por
acaso vive no projeto web passa a falhar com `EQ2004` em coisas como `CSharpCompilation.Create`,
`Stopwatch.StartNew` ou `LoggerExtensions.LogInformation`. Marque o TIPO:

```csharp
[ServerOnly]
public sealed class PlaygroundCompilation { … }
```

### O pin do Roslyn passou para 5.9.0

O `eQuantic.UI.Compiler` fixa `Microsoft.CodeAnalysis.CSharp` 5.9.0. Um projeto que referencia
`Microsoft.CodeAnalysis.CSharp.Features` para as suas próprias ferramentas tem de passar para 5.9.0
no mesmo commit, ou o restore falha com `NU1107` — nomeando o seu projeto de testes e não o SDK.

---

## Antes disso

Releases anteriores não estão cobertas aqui: esta página começa onde começa, em vez de fingir uma
história que ninguém registou na altura.
