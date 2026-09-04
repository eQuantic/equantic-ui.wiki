# Atualizar de versão

> 🌐 Esta página em: **[English](Upgrading)** · Português

O que cada release MUDOU debaixo de você, versão a versão — os erros de compilação que vai
encontrar e a resposta de uma linha para cada um.

Cada entrada aqui foi encontrada por uma app real ao atualizar, não derivada de um changelog. Uma
quebra que custou uma hora a alguém e nunca foi escrita custa a mesma hora à próxima pessoa.

---

## Para 0.2.0-preview.48

**O modelo de componentes pré-write-once desapareceu.** É a maior remoção que o projeto já fez, e a
primeira release em que "quebra" quer dizer alguma coisa. Se a sua app está escrita contra o
vocabulário write-once — `StatelessComponent`/`StatefulComponent` do `eQuantic.UI.Primitives`,
`VisualNode`, as factories — **nada muda para si**. Os três samples constroem sem tocar em nada.

O que foi removido, tudo do `eQuantic.UI.Core`:

| Desapareceu | Se você usava |
|---|---|
| `StatelessComponent` / `StatefulComponent` sobre `HtmlElement`, `ComponentState`, `ComponentState<T>`, `InputComponent<T>` | Passe ao modelo write-once: o estado e o ciclo de vida vivem no COMPONENTE, portanto uma classe de estado separada vira campos mais `OnMount` — veja a forma em [Architecture](Architecture-pt-BR#server-actions) |
| `IIconProvider` | Já não há provedor. Um `.svg` em `Assets/` vira um `Vectors.Mark`, e um glifo escrito à mão é uma propriedade `IconGlyph` — veja [Ícones](Icons-pt-BR#os-seus-próprios-ícones) |
| `SvgElement` | `HtmlElement("svg", …)` na web, ou um `Vectors.Mark` para algo que tenha de funcionar nos três alvos |
| `ComponentAttribute` | Não marcava nada que o compilador lesse. Apague |
| `Styling/Colors`, `Styling/Animations`, `Styling/EQ` | Valores CSS como string, que o princípio do produto proíbe. Use `ColorToken`, `Space`, `TypeRole` e os canais de transição — veja [Styling](Styling-pt-BR) |

A metade TypeScript foi junto: 260 linhas de `core/component.ts`, e o export do `ComponentState`.
Um bundle do runtime que você tenha copiado à mão precisa de ser substituído, não remendado.

Também removidas: as três árvores de template não empacotadas em `Templates/content/`. Ninguém as
conseguia scaffoldar (o `dotnet new equantic-app` sempre usou as write-once), mas estavam no
repositório a ensinar o modelo errado a quem abrisse a pasta.

**Porquê agora.** O SDK está em preview e todos os consumidores são projetos nossos. Fazer isto
depois da 1.0 significaria carregar dois modelos de componentes e um compilador que lê os dois, por
causa de código que ninguém fora deste repositório alguma vez escreveu.

### E três renomeações, porque o vocabulário deixou de falar a língua da web

Estas mordem uma app write-once qualquer, ao contrário de tudo o que está acima. A regra por trás
delas é uma que o projeto já tinha e não tinha acabado de aplicar: a camada abstrata nomeia o que
uma coisa É, não o que um alvo lhe chama.

| Era | É | Porquê |
|---|---|---|
| `Sticky` | `Pinned` | "Sticky" é a palavra do CSS. Um nó que fica no sítio enquanto o contentor rola está fixado em todos os alvos |
| `ZIndex` (no `Positioned`) | `Layer` | Um z-index é uma coordenada do CSS. O que o nó declara é em que camada está |
| `Alt` (na `Image`) | `Label` | "Alt text" é o nome do HTML para um nome acessível. A mesma string vira `accessibilityLabel` nos telemóveis e um label de semântica no Photon |

O compilador não ajuda aqui: são renomeações, portanto os nomes antigos simplesmente não resolvem.
O `Sticky` é o primeiro a procurar, porque um cabeçalho fixo é a forma que quase toda app tem.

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
