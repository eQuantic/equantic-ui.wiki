# Fórmulas

> 🌐 Esta página em: [English](Formulas) · **Português** · [Español](Formulas-es) · [Français](Formulas-fr) · [Deutsch](Formulas-de)

*Desde **0.2.0-preview.81***  <!-- eq:since 0.2.0-preview.81 symbol="class FormulaCalculator" src="src/eQuantic.UI.Sheet.Formulas" -->

A [Spreadsheet](Components-pt-BR#spreadsheet-a-grade-editável) calcula quando o app pede. O motor é um pacote à parte,
`eQuantic.UI.Sheet.Formulas`, de modo que um app que não calcula nada paga por ele, nem no bundle nem no build. Sem ele,
`=1+1` é o texto que foi digitado. Tudo é C#: o mesmo motor roda como .NET no Photon e, compilado com o seu app, no
navegador.

## Aderir

Dois passos, e mais nada: nenhuma propriedade, nenhum item, nenhum script.

```xml
<PackageReference Include="eQuantic.UI.Sheet.Formulas" />
```

```csharp
using eQuantic.UI.Sheet;
using eQuantic.UI.Sheet.Formulas;

var ledger = new SheetController(rows: 100_000, cols: 100, calculator: new FormulaCalculator());
```

Digitar `=1+1` em A1 agora mostra `2`, no navegador e numa janela do Photon. O calculador pertence ao controlador, então
uma página pode ter uma planilha que calcula ao lado de uma que não deve (uma grade de códigos de produto que começam
com `=`): a segunda é construída sem calculador.

Na web o pacote é uma *biblioteca de fontes* (veja [Package Architecture](PackageArchitecture-pt-BR#uma-biblioteca-de-fontes-um-pacote-de-c-write-once)): o seu
build compila o que as suas páginas alcançam dele em módulos do seu próprio bundle, e o `runtime.js` servido é o mesmo
com o pacote e sem ele.

## O que uma fórmula diz

Uma entrada que começa com `=` é lida pela gramática do Excel:

- referências `A1`, `$A$1`, `A$1` e `$A1`; intervalos `A1:B2` com cada ponta ancorada por conta própria; colunas inteiras
  `A:C` e linhas inteiras `1:3`. Uma coluna além de `XFD` ou uma linha além de 1 048 576 não é uma referência, então
  `=XFE1` é `#NAME?`;
- números (`1.5`, `.5`, `1E3`), texto entre aspas duplas com `""` para uma aspa, `TRUE` e `FALSE`, e os sete códigos de erro;
- chamadas de função, com argumento ausente permitido (`=IF(A1,,2)`), e parênteses;
- os operadores, do de maior precedência ao de menor: `:`, a interseção (um espaço), `-` e `+` unários, `%`, `^`, `*` e
  `/`, `+` e `-`, `&`, e então as comparações `=`, `<>`, `<`, `>`, `<=` e `>=`. Cada um associa à esquerda, como no
  Excel, então `=-2^2` é 4 e `=2^3^2` é 64.

Uma fórmula é lida uma vez, quando é escrita. Uma fórmula confirmada tem suas referências e nomes em maiúsculas e as
pontas do intervalo em ordem: `=sum(b2:a1)` fica como `=SUM(A1:B2)`. Uma fórmula digitada que não é lida não é
confirmada: a entrada fica aberta, marcada como inválida com as palavras da página para o motivo, até ser corrigida ou
o Escape cancelá-la. Escrita pelo seu próprio código de carga (`SetCell`), ela guarda `#NAME?`. Uma fórmula tem o limite
do Excel de 8 192 caracteres e 64 níveis de aninhamento.

### Valores

O valor de uma fórmula é o que o Excel calcula para ela.

- A aritmética é sobre números. Um resultado que não é um número finito é `#NUM!`, e uma divisão por zero é `#DIV/0!`.
- Um texto que a cultura lê como número ou data conta como esse número na aritmética (`="1"+1` é 2); outro texto é
  `#VALUE!`. `TRUE` é 1 e `FALSE` é 0. Uma célula vazia é 0, ou texto vazio onde se espera texto.
- Textos se comparam sem diferenciar maiúsculas, e entre tipos os números vêm antes do texto, o texto antes de `FALSE` e
  `FALSE` antes de `TRUE`.
- O primeiro erro que um operando ou um argumento guarda é o resultado. Erros viajam como valores, nunca como exceções.
- Uma data mais ou menos um número é uma data, e uma data menos uma data é um número. Uma função ou um nome desconhecido é
  `#NAME?`.
- Um valor é mostrado como o formato Geral do Excel o escreve, na cultura: `=0.1+0.2` mostra `0,3` em pt-BR.

## O primeiro nível

`FormulaCatalog.Standard` guarda 42 funções:

| categoria | funções |
|---|---|
| Matemática | `SUM`, `PRODUCT`, `ABS`, `ROUND`, `ROUNDUP`, `ROUNDDOWN`, `INT`, `TRUNC`, `MOD`, `POWER`, `SQRT`, `SIGN`, `PI` |
| Estatística | `AVERAGE`, `COUNT`, `COUNTA`, `COUNTBLANK`, `MIN`, `MAX` |
| Lógica | `IF`, `AND`, `OR`, `NOT`, `IFERROR`, `IFNA`, `TRUE`, `FALSE` |
| Texto | `LEN`, `LEFT`, `RIGHT`, `MID`, `UPPER`, `LOWER`, `TRIM`, `CONCAT`, `CONCATENATE` |
| Informação | `ISBLANK`, `ISNUMBER`, `ISTEXT`, `ISERROR`, `ISNA`, `NA` |

`ROUND`, `ROUNDUP`, `ROUNDDOWN` e `TRUNC` arredondam o número como o Excel o mostra, seus quinze dígitos significativos,
então `=ROUND(2.675,2)` é 2,68 e `=ROUND(1.005,2)` é 1,01. `MOD` toma o sinal do divisor (`=MOD(-3,2)` é 1). Uma função
cuja resposta é infinita dá `#NUM!`, e um zero negativo é 0. As funções que os níveis seguintes trazem (estatística com
condições, datas, buscas, os nomes em cada cultura) estão em [O que vem depois](#o-que-vem-depois).

## A função própria de um app

Uma função é um nome, seus parâmetros e um delegate dos argumentos a um valor. Acrescente-a ao catálogo e entregue o
catálogo ao calculador:

```csharp
var catalog = FormulaCatalog.Standard.With(new FormulaFunction(
    "COMMISSION",
    [new FormulaParameter("amount")],
    args => SheetValue.FromNumber(args.Number(0) * 0.05)));

var ledger = new SheetController(calculator: new FormulaCalculator(catalog));
```

`=COMMISSION(200)` agora é 10, no navegador e no Photon por igual, e `=COMMISSION("x")` é `#VALUE!`. O catálogo é imutável:
`With` responde um novo, `Without(name)` responde um sem uma função, e `With` lança uma `ArgumentException` que nomeia uma
função que já existe. A categoria de uma função é `Custom` salvo se você disser outra, e `Volatile: true` a recalcula em
todo passo.

Um delegate que lança uma exceção faz da célula `#VALUE!`, como faz no Excel uma função definida pelo usuário que falha. O resto do passo continua sendo calculado, e a edição pode ser desfeita. Uma função cujo nome também é uma célula da grade do Excel, como `TAX2026` ou o `LOG10` do Excel, é chamada quando um parêntese segue diretamente o seu nome, como o Excel lê.

`FormulaArguments` lê cada argumento como `Number(i)`, `Text(i)`, `Boolean(i)` ou `Value(i)`, e um intervalo como
`Numbers(i)` ou `Values(i)`, achatado. O primeiro erro que um argumento guarda é o resultado da função sem que o seu
delegate o leia. O seu delegate é C# write-once, então deve ficar dentro do que o navegador sabe rodar
([Supported C# Features](SupportedFeatures-pt-BR)).

## Guardada na forma do Excel, mostrada na da cultura

Uma célula guarda uma fórmula na forma própria do Excel: `.` como separador decimal, `,` entre argumentos, `TRUE` e
`FALSE`, nomes de função e códigos de erro em inglês. O editor de célula e a barra de fórmulas a mostram na forma da
cultura, e uma fórmula digitada nessa forma é guardada na do Excel:

| a cultura | digitada e mostrada | guardada |
|---|---|---|
| `en-US` | `=SUM(1.5,2)` | `=SUM(1.5,2)` |
| `pt-BR` | `=SUM(1,5;2)` | `=SUM(1.5,2)` |
| `de-DE` | `=IF(WAHR;1,5;0)` | `=IF(TRUE,1.5,0)` |
| `en-PT` | `=SUM(1,5;2)` | `=SUM(1.5,2)` |

O separador decimal e o separador entre argumentos são os da própria cultura (o separador de lista do seu `TextInfo`, que
chega ao navegador com o resto dos dados da cultura), e as palavras para verdadeiro e falso são as que a planilha já lê.
Assim uma planilha guarda as mesmas fórmulas e calcula os mesmos valores seja qual for a cultura que a lê, e um valor
nunca muda de sentido quando a cultura da página muda. Os nomes das funções ficam em inglês por enquanto.

Onde o separador de lista de uma cultura é o seu próprio separador decimal (o `en-PT` do .NET escreve uma vírgula para os dois), os argumentos são separados por ponto e vírgula, como o Excel faz onde os dois colidiriam: `=SUM(1,5;2)`. Quando as palavras da planilha para verdadeiro e falso mudam (o componente recebe o idioma do app quando é construído), toda fórmula é recalculada, pois uma fórmula escreve um booleano como texto, e lê um de texto, nessas palavras.

## Erros e ciclos

Um erro é um valor, um dos sete do Excel (`#NULL!`, `#DIV/0!`, `#VALUE!`, `#REF!`, `#NAME?`, `#NUM!`, `#N/A`), e viaja
pelas fórmulas que o leem.

Uma célula que lê a si mesma, direta ou por outras, guarda 0, como o Excel mostra, e as células do ciclo não são mais
avaliadas naquele passo. O controlador nomeia uma delas (`SheetController.Circular`), a barra de status escreve as
palavras da página para uma referência circular com o endereço, e a planilha a anuncia uma vez a um leitor de tela. As
células depois do ciclo calculam a partir desse 0. Dar a uma célula do ciclo um valor que o quebra as recalcula e limpa
o aviso.

Ao mover-se para uma célula que guarda uma fórmula, um leitor de tela ouve o valor que a célula mostra, como o narrador do Excel o lê, e a própria fórmula está na barra de fórmulas.

## Recálculo

Um passo (uma confirmação, uma colagem, um preenchimento, uma limpeza, Ctrl+Enter, um desfazer, um refazer, uma escrita do
app) recalcula, uma vez e depois de tudo o que cada célula lê, só as células que seguem o que ele mudou. Uma colagem de mil
números sob `=SUM(A1:A1000)` avalia a soma uma vez. Um intervalo é guardado como uma área, então uma referência a
`A1:A100000` não são 100 000 arestas, e o percurso não tem recursão, então a profundidade de uma cadeia não é limite: uma
cadeia de 100 000 células cuja cabeça muda recalcula em 62 ms no .NET e 215 ms no navegador, garantido por testes que
falham acima de 100 ms e 400 ms.

Uma fórmula que o seu código de carga escreve com o valor que recebe (`SetValue`, o resultado em cache de uma pasta de
trabalho) é seguida pelas mudanças posteriores como uma que foi calculada.

## O que vem depois

Esta página descreve o primeiro release do motor. O resto da fatia 7 do
[plano da planilha](https://github.com/eQuantic/equantic-ui/blob/main/docs/SPREADSHEET-PLAN.md) vem em releases
seguintes, e esta página cresce com cada um:

- **Referências que seguem a grade (7c):** inserções e exclusões movem e encolhem referências, uma célula excluída vira
  `#REF!`, um preenchimento, uma cópia e Ctrl+Enter deslocam as referências relativas e mantêm as ancoradas, e um
  intervalo movido leva consigo as referências a ele.
- **Editar uma fórmula (7d):** cada referência colorida no editor e contornada na grade com a mesma cor, o modo Apontar
  para escrever uma referência com uma seta ou um toque, F4 para alternar as âncoras, completar nomes de função e uma
  dica do argumento em que o cursor está.
- **Mais funções (7e e 7f):** estatística, lógica e texto com condições (`SUMIFS`, `COUNTIF`, `TEXTJOIN`), depois datas,
  buscas e referências (`VLOOKUP`, `EDATE`, `OFFSET`). Até lá, um nome que o catálogo não guarda é `#NAME?`, e as
  funções `DATE` estão entre eles.
- **Nomes na cultura (7g):** `=SOMA(1,5;2)` em pt-BR, guardada como `=SUM(1.5,2)`.

Várias planilhas, intervalos nomeados, formatos de número e o arquivo XLSX são outras fatias; as fórmulas de uma
planilha são o que esta página cobre.

## Relacionados

[Components: a Spreadsheet](Components-pt-BR#spreadsheet-a-grade-editável) · [Package Architecture](PackageArchitecture-pt-BR) ·
[Localization](Localization-pt-BR) · [Upgrading](Upgrading-pt-BR)
