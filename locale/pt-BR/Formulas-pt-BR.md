# Fórmulas

> 🌐 Esta página em: [English](Formulas) · **Português** · [Español](Formulas-es) · [Français](Formulas-fr) · [Deutsch](Formulas-de)

*Desde **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="class FormulaCalculator" src="src/eQuantic.UI.Sheet.Formulas" -->

A [Spreadsheet](ListsAndData-pt-BR#spreadsheet-a-grade-editável) calcula quando o app pede. O motor é um pacote à parte,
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
cuja resposta é infinita dá `#NUM!`, e um zero negativo é 0. A estatística com condições,
as datas e as buscas estão em [os outros níveis](#os-outros-níveis).

## Os outros níveis

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class SumIfsFunction" src="src/eQuantic.UI.Sheet.Formulas" -->

`FormulaCatalog.Standard` guarda 113 funções: as 42 do primeiro nível e estas 71. Um app não escreve nada para tê-las.

| grupo | funções |
|---|---|
| Condições | `SUMIF`, `SUMIFS`, `COUNTIF`, `COUNTIFS`, `AVERAGEIF`, `AVERAGEIFS`, `MAXIFS`, `MINIFS` |
| Estatística | `MEDIAN`, `MODE.SNGL`, `STDEV.S`, `STDEV.P`, `VAR.S`, `VAR.P`, `LARGE`, `SMALL`, `RANK.EQ` |
| Matemática | `SUMPRODUCT`, `CEILING.MATH`, `FLOOR.MATH`, `EXP`, `LN`, `LOG`, `LOG10`, `RAND`, `RANDBETWEEN` |
| Lógica | `IFS`, `SWITCH`, `XOR` |
| Texto | `FIND`, `SEARCH`, `SUBSTITUTE`, `REPLACE`, `REPT`, `EXACT`, `VALUE`, `TEXTJOIN`, `PROPER` |
| Datas | `DATE`, `TIME`, `YEAR`, `MONTH`, `DAY`, `HOUR`, `MINUTE`, `SECOND`, `TODAY`, `NOW`, `WEEKDAY`, `WEEKNUM`, `EDATE`, `EOMONTH`, `DATEDIF`, `DAYS`, `NETWORKDAYS`, `WORKDAY`, `DATEVALUE`, `TIMEVALUE` |
| Busca e referência | `VLOOKUP`, `HLOOKUP`, `XLOOKUP`, `MATCH`, `XMATCH`, `INDEX`, `CHOOSE`, `ROW`, `COLUMN`, `ROWS`, `COLUMNS`, `OFFSET`, `INDIRECT` |

Cada uma responde o que o Excel responde. Uma pasta de trabalho que o Excel para a web calculou e salvou é uma referência
dos testes do motor, e as poucas linhas em que o motor difere estão listadas ali com o motivo.

**Condições.** Um critério se escreve como no Excel: um valor (`"pending"`, `10`), uma comparação (`">=10"`, `"<>"&A1`) ou
um padrão, em que `?` é um caractere, `*` qualquer sequência deles e `~` toma o caractere seguinte como está. Textos se comparam sem
diferenciar maiúsculas.

**Datas.** Uma data é o serial do Excel, os dias desde o início de 1900, então `=DATE(2024,1,31)+1` é o dia seguinte e
`=DATE(2024,3,1)-DATE(2024,1,31)` é 30. O Excel conta um 29 de fevereiro de 1900 que nunca existiu, e a planilha também, o
que mantém todo serial igual ao da pasta de trabalho. Uma data anterior a 1900 é texto, como no Excel.

**Os dados e o relógio.** `TODAY`, `NOW`, `RAND`, `RANDBETWEEN`, `OFFSET` e `INDIRECT` são voláteis: todo passo recalcula as
células que as chamam, e o que segue essas células. A hora é lida uma vez por passo, então duas células com `=NOW()`
sempre concordam.

**Buscas e referências.** `OFFSET`, `INDEX` e `INDIRECT` respondem uma referência, então um intervalo pode terminar em uma:
`=SUM(C1:INDEX(C1:F1,3))` soma três células. `INDIRECT` lê o seu texto na forma própria do Excel, em toda língua. Uma célula
que calcula a referência que lê espera, dentro de um passo, pelas células dessa referência, então nenhuma célula guarda um
valor calculado de outro que o mesmo passo mudou depois.

**Muitos valores de uma vez.** Onde uma função lê muitos valores, um operador ou uma função de um valor sobre um intervalo é
calculado para cada célula dele, sem nenhuma tecla especial para confirmar:

| Com A1:A3 em `a`, `b`, `a` e B1:B3 em 1, 2, 3 | guarda |
|---|---|
| `=SUMPRODUCT((A1:A3="a")*B1:B3)` | 4 |
| `=SUM((A1:A3="a")*B1:B3)` | 4 |
| `=SUMPRODUCT(1/COUNTIF(A1:A3,A1:A3))`, quantos valores diferentes | 2 |

Nada transborda: uma fórmula escreve a sua própria célula e nenhuma outra. Em qualquer outro lugar um intervalo vale pela
célula dele na linha ou na coluna da própria fórmula, então `=LEN(A1:A3)` em D2 é o comprimento de A2.

**Limites.** Um texto maior que os 32 767 caracteres que uma célula guarda é cortado ali por `&` e `CONCATENATE`, e é `#VALUE!` em toda
outra função. Uma data que uma fórmula leva para além de 31 de dezembro de 9999, ou para antes do primeiro dia do calendário, aparece como `####`, como
no Excel. Um argumento calculado célula por célula sobre mais de 4 194 304 células é `#NUM!`, contadas as células até a última
linha e a última coluna que têm algo, então uma coluna inteira custa o que ela tem. `EXP`, `LN`, `LOG`, `LOG10` e `^` são a
aritmética da própria plataforma, então o último dígito de um deles pode diferir entre o servidor e um navegador.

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

### Uma função sobre intervalos, ou uma que responde uma referência

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="enum FormulaReading" src="src/eQuantic.UI.Sheet.Formulas" -->

Um parâmetro diz como o seu argumento é lido. `FormulaReading.Value`, o padrão, é um valor: `Number(i)`, `Text(i)`,
`Boolean(i)` e `Value(i)` leem de um intervalo a célula na linha ou na coluna da própria fórmula, e `Numbers(i)` e
`Values(i)` o leem inteiro. `Values` aceita também uma expressão sobre um intervalo, `=SPREAD(A1:A9*2)`, calculada célula a
célula. `Reference` é onde as células estão e nunca o que guardam.

```csharp
var catalog = FormulaCatalog.Standard
    .With(new FormulaFunction("SPREAD",
        [new FormulaParameter("numbers", Reading: FormulaReading.Values)],
        args =>
        {
            var numbers = args.Numbers(0);
            return SheetValue.FromNumber(numbers.Count == 0 ? 0 : numbers.Max() - numbers.Min());
        }))
    .With(new FormulaFunction("LASTOF",
        [new FormulaParameter("cells")],
        args => args.Reference(0) is { } cells
            ? FormulaOperand.FromReference(new SheetRange(new CellRef(cells.BottomRow, cells.RightCol)))
            : SheetValue.FromError(SheetError.Value)));
```

`=SPREAD(B2:B41)` é a distância entre o maior e o menor, `=SPREAD(B2:B41*2)` o dobro dela, e `=SUM(LASTOF(C1:E1),10)` lê E1 e
o segue. Uma função responde um `SheetValue`, que se converte, ou uma referência de `FormulaOperand.FromReference`. Uma
função que não é `Volatile` só pode responder células que um dos seus argumentos lê, e um lido como `Reference` nomeia
células sem lê-las, então não conta: nada recalcularia outra qualquer, então a célula guarda `#REF!`.

Vários parâmetros que se repetem no fim se repetem juntos, em turnos, como os pares de `SUMIFS`. Um argumento é avaliado
quando o seu delegate o lê pela primeira vez, e nunca quando não o lê, então uma função que escolhe, como `IF`, só calcula o
que escolheu. Onde uma fórmula lê muitos valores, uma chamada cujo argumento de um valor guarda muitos é calculada para cada
lugar, e ali todo argumento desses é avaliado. `args.Now` é o momento do passo e `args.NextRandom()` os dados do calculador, para uma função que você declara
`Volatile: true`.

## Guardada na forma do Excel, mostrada na da cultura

Uma célula guarda uma fórmula na forma própria do Excel: `.` como separador decimal, `,` entre argumentos, `TRUE` e
`FALSE`, nomes de função e códigos de erro em inglês. O editor de célula e a barra de fórmulas a mostram na forma da
cultura, e uma fórmula digitada nessa forma é guardada na do Excel:

| a cultura | digitada e mostrada | guardada |
|---|---|---|
| `en-US` | `=SUM(1.5,2)` | `=SUM(1.5,2)` |
| `pt-BR` | `=MOD(7,5;2)` | `=MOD(7.5,2)` |
| `de-DE` | `=MAX(WAHR;1,5)` | `=MAX(TRUE,1.5)` |
| `en-PT` | `=SUM(1,5;2)` | `=SUM(1.5,2)` |

O separador decimal e o separador entre argumentos são os da própria cultura (o separador de lista do seu `TextInfo`, que
chega ao navegador com o resto dos dados da cultura), e as palavras para verdadeiro e falso são as que a planilha já lê.
Assim uma planilha guarda as mesmas fórmulas e calcula os mesmos valores seja qual for a cultura que a lê, e um valor
nunca muda de sentido quando a cultura da página muda.

Onde o separador de lista de uma cultura é o seu próprio separador decimal (o `en-PT` do .NET escreve uma vírgula para os dois), os argumentos são separados por ponto e vírgula, como o Excel faz onde os dois colidiriam: `=SUM(1,5;2)`. Quando as palavras da planilha para verdadeiro e falso mudam (o componente recebe o idioma do app quando é construído), toda fórmula é recalculada, pois uma fórmula escreve um booleano como texto, e lê um de texto, nessas palavras.

### Os nomes das funções na língua da página

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class FormulaNames" src="src/eQuantic.UI.Sheet.Formulas" -->

As funções têm os nomes que o Excel lhes dá em português do Brasil, espanhol, francês e alemão, no editor da célula, na
barra de fórmulas, na lista de nomes e na dica dos argumentos. A célula guarda o nome em inglês.

| a língua da página | digitada e mostrada | guardada |
|---|---|---|
| `pt-BR` | `=SOMA(1,5;2)` | `=SUM(1.5,2)` |
| `es-ES` | `=SUMA(1,5;2)` | `=SUM(1.5,2)` |
| `fr-FR` | `=SOMME(1,5;2)` | `=SUM(1.5,2)` |
| `de-DE` | `=WENN(WAHR;1,5;0)` | `=IF(TRUE,1.5,0)` |
| `en-US`, e toda outra língua | `=SUM(1.5,2)` | `=SUM(1.5,2)` |

- Um nome em inglês é lido em toda língua e mostrado na da página, então uma fórmula copiada de uma página em inglês
  funciona: `=SUM(1;2)` digitada em pt-BR é mostrada como `=SOMA(1;2)`.
- A língua é a da página (`CurrentUICulture`), e os separadores são os do seu formato de números (`CurrentCulture`), como o
  .NET os mantém separados.
- A função própria de um app fica com o nome que você deu, em toda língua. Onde esse nome é o que uma língua dá a uma função
  do catálogo, a sua fica com ele: com um `SOMA` do app no catálogo, `=SUM(1,2)` é mostrada como `=SUM(1;2)` em pt-BR.
- O que o seu código escreve (`SetCell`) é a forma própria do Excel, nomes em inglês incluídos, em toda língua: `=SOMA(1,2)`
  escrita assim é `#NAME?`.
- Os códigos de erro ficam em inglês, e uma página em português europeu mostra os nomes em inglês.

## Erros e ciclos

Um erro é um valor, um dos sete do Excel (`#NULL!`, `#DIV/0!`, `#VALUE!`, `#REF!`, `#NAME?`, `#NUM!`, `#N/A`), e viaja
pelas fórmulas que o leem.

Uma célula que lê a si mesma, direta ou por outras, guarda 0, como o Excel mostra, e as células do ciclo não são mais
avaliadas naquele passo. O controlador nomeia uma delas (`SheetController.Circular`), a barra de status escreve as
palavras da página para uma referência circular com o endereço, e a planilha a anuncia uma vez a um leitor de tela. As
células depois do ciclo calculam a partir desse 0. Dar a uma célula do ciclo um valor que o quebra as recalcula e limpa
o aviso.

Ao mover-se para uma célula que guarda uma fórmula, um leitor de tela ouve o valor que a célula mostra, como o narrador do Excel o lê, e a própria fórmula está na barra de fórmulas.

### Só o que uma fórmula lê forma um ciclo

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class FormulaCycleGroup" src="src/eQuantic.UI.Sheet.Formulas" -->

Uma fórmula pode citar a própria célula num ramo que não toma, como no Excel: `=IF(C1="",0,B1+1)` em B1 é 0 enquanto C1 está
vazia, e nada é avisado. B1 é uma referência circular a partir do passo em que a fórmula a lê.

## Recálculo

Um passo (uma confirmação, uma colagem, um preenchimento, uma limpeza, Ctrl+Enter, um desfazer, um refazer, uma escrita do
app) recalcula, uma vez e depois de tudo o que cada célula lê, só as células que seguem o que ele mudou. Uma colagem de mil
números sob `=SUM(A1:A1000)` avalia a soma uma vez. Um intervalo é guardado como uma área, então uma referência a
`A1:A100000` não são 100 000 arestas, e o percurso não tem recursão, então a profundidade de uma cadeia não é limite: uma
cadeia de 100 000 células cuja cabeça muda recalcula em 35 ms no .NET e 274 ms no navegador, e um teste falha numa
execução dez vezes mais lenta que essas.

Uma busca e uma soma condicional leem o intervalo desde o início, sem índice por valor, então uma coluna de `n` delas
sobre `n` linhas lê `n` × `n` células, quando a planilha carrega e quando uma célula do intervalo muda. 5 000 `VLOOKUP`
(`PROCV`) e 5 000 `SUMIF` (`SOMASE`) sobre 5 000 linhas levam 3,1 s no .NET e 7,4 s no navegador. Com muito mais linhas,
calcule-as no servidor e escreva cada fórmula com o seu valor, como abaixo.

Uma fórmula que o seu código de carga escreve com o valor que recebe (`SetValue`, o resultado em cache de uma pasta de
trabalho) é seguida pelas mudanças posteriores como uma que foi calculada.

### O relógio e os dados da planilha

*Desde **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class SheetRecalculation" src="src/eQuantic.UI.Sheet" -->

`TODAY` e `NOW` leem o relógio do documento, o mesmo que o atalho que digita a data de hoje lê, e `RAND` e `RANDBETWEEN` os
dados do calculador. Os dois são seus para trocar, num teste ou numa planilha que deve mostrar um dia passado:

```csharp
var ledger = new SheetController(calculator: new FormulaCalculator(random: () => 0.5));
ledger.Document.Now = () => new DateTime(2024, 1, 31, 12, 0, 0);
```

## Referências que seguem a grade

*Desde **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="public bool MoveRange" src="src/eQuantic.UI.Sheet" -->

As referências de uma fórmula seguem o que acontece com as células que elas nomeiam, como as do Excel. O motor reescreve
a fórmula que a planilha já guarda e nunca a analisa de novo, e cada fórmula que mudou, ou que lê o que mudou, é
recalculada uma vez.

**Linhas e colunas inseridas e excluídas.** Uma inserção move toda referência depois da faixa pelo tamanho dela, ancorada
ou não, e alarga um intervalo em cujo interior a faixa cai. Uma exclusão traz de volta o que fica depois dela, encolhe um
intervalo que a atravessa e escreve `#REF!` no texto de uma referência inteira dentro da faixa.

| Antes | Passo | Depois |
|---|---|---|
| `=A5`, `=$A$5`, `=SUM(A2:A10)` | duas linhas inseridas na linha 3 | `=A7`, `=$A$7`, `=SUM(A2:A12)` |
| `=SUM(A2:A10)` | uma linha inserida na linha 2 | `=SUM(A3:A11)` |
| `=SUM(A2:A10)` | uma linha inserida na linha 11, logo depois do intervalo | `=SUM(A2:A10)` |
| `=A5+1` | linha 5 excluída | `=#REF!+1`, valor `#REF!` |
| `=SUM(A2:A10)` | linhas 4 e 5 excluídas | `=SUM(A2:A8)` |
| `=SUM(B2:B3)` | linhas 2 a 3 excluídas | `=SUM(#REF!)`, valor `#REF!` |

Uma fórmula numa linha que se move vai com ela: `=A5*2` em C5 vira `=A6*2` em C6 depois de uma linha inserida na linha 3.
Um desfazer devolve o texto e o valor de cada fórmula exatamente. Ele os restaura do que o passo gravou, nunca do `#REF!`
que a exclusão escreveu, então `=A5+1` volta a ser `=A5+1`, com o valor 5 quando A5 guarda 4.

**Preenchimentos, Ctrl+Enter e uma colagem do que a planilha copiou.** A alça de preenchimento, ⌘D, ⌘R, Ctrl+Enter sobre
uma seleção e a colagem de células que a própria planilha copiou escrevem cada fórmula com as referências relativas
movidas pela distância desde a origem. Uma linha ou coluna ancorada é mantida, e uma referência movida para antes da
primeira linha ou coluna vira `#REF!`. Uma linha de fórmulas nunca é continuada como série: a alça as copia.

| Origem | Escrita em | Resultado |
|---|---|---|
| B1 `=A1*2` preenchida para baixo | B2, B3 | `=A2*2`, `=A3*2` |
| C1 `=$A$1*A1+A$1+$A1` preenchida para a direita | D1 | `=$A$1*B1+B$1+$A1` |
| `=A1` digitada sobre B1:B3, depois Ctrl+Enter | B1, B2, B3 | `=A1`, `=A2`, `=A3` |
| B2 `=A1` copiada | A1 | `=#REF!` |

**A área de transferência.** Uma cópia põe na área de transferência o que as células mostram, como o Excel e o Sheets: C1
com `=A1` e A1 em 7 põe `7`. A planilha também lembra as células que copiou, então uma colagem dentro dela escreve as
fórmulas movidas (C5 guarda `=A5` depois de C1 colada ali), enquanto o texto de outro aplicativo é escrito como foi
digitado (`=A1` colada em C6 continua `=A1`). Uma planilha sem calculadora copia o texto das células como foi digitado, pois uma entrada que
nenhuma calculadora reivindica aparece como é. Recortar e colar escreve as fórmulas lembradas sem mover até que um gesto o
ligue a um movimento.

Uma cópia termina como o modo de cópia do Excel: no Escape, em qualquer edição das células da planilha (redimensionar uma linha ou coluna não é uma) (uma entrada confirmada ou cancelada, uma limpeza, um preenchimento, Ctrl+Enter, a colagem de outro texto, uma inserção, uma exclusão ou um movimento), num desfazer ou refazer, e numa nova cópia. Enquanto ela vive, duas colagens dela escrevem as fórmulas movidas, e um recorte termina na primeira colagem, depois da qual uma segunda colagem do seu texto não faz nada, pois o Excel esvazia sua área de transferência quando um recorte é colado (a área de transferência da plataforma ainda guarda o texto, então outro aplicativo pode colá-lo). Depois que uma cópia termina, a colagem do mesmo texto é texto como foi digitado.

**Mover um intervalo.** `SheetController.MoveRange(source, to)` move as entradas e os valores de um intervalo sem
alterá-los e faz toda referência a ele acompanhar, num único passo de desfazer. Responde `false` para um destino fora da
planilha ou igual à origem.

Um movimento sobrescreve o que atinge, como o recortar e colar do Excel. Uma referência a uma única célula sobrescrita pelo movimento vira `#REF!`, e também um intervalo cujas células foram todas sobrescritas; um intervalo sobrescrito só em parte mantém o texto e soma o que as células guardam agora.

Com D3:D5, G3:G5 e J3:J5 guardando 1, 2 e 3, `E1` em `=SUM(D3:D5)`, `F1` em `=D4`, `H1` em `=SUM(G3:G5)` e `K1` em `=SUM(J3:J5)`, A1 movida para D4, A2 para G3 e A5:A7 para J3:

| Célula | Antes | Depois |
|---|---|---|
| `F1` | `=D4` | `=#REF!` |
| `E1` | `=SUM(D3:D5)` | `=SUM(D3:D5)`, um canto ou o meio sobrescrito, mantém o texto |
| `H1` | `=SUM(G3:G5)` | `=SUM(G3:G5)`, mantida do mesmo modo |
| `K1` | `=SUM(J3:J5)` | `=SUM(#REF!)`, todas as células sobrescritas |

As referências a linhas e colunas inteiras (uma coluna selecionada pelo cabeçalho, seja qual for o tamanho da planilha) seguem a mesma regra dos intervalos: `=SUM(A:A)` acompanha a coluna A movida e vira `=SUM(D:D)`; uma coluna inteira totalmente sobrescrita vira `#REF!`, e uma sobrescrita em parte mantém o texto.

```csharp
// A1 holds 5, B1 holds =A1, C1 holds =A1*2
ledger.MoveRange(new SheetRange(new CellRef(0, 0)), new CellRef(3, 3)); // A1 to D4: B1 holds =D4 and 5
ledger.MoveRange(new SheetRange(new CellRef(0, 2)), new CellRef(4, 2)); // C1 to C5: C5 holds =D4*2 and 10
```

Nenhum gesto o chama ainda: ligar recortar e colar e o arrasto da borda a ele é uma issue posterior do plano da planilha
([#986](https://github.com/eQuantic/equantic-ui/issues/986)).

## Editar uma fórmula

*Desde **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="ReferencesOf" src="src/eQuantic.UI.Primitives" -->

Uma fórmula em edição é escrita com ajuda, no editor da célula e na barra de fórmulas, no navegador e numa janela
Photon. O app não escreve nada para isso: uma planilha criada com `new FormulaCalculator()` já a tem.

**Referências coloridas.** Cada referência da fórmula é desenhada num tom, e o intervalo que ela nomeia é contornado na
grade com o mesmo tom, como no Excel. O mesmo intervalo mantém o tom qualquer que seja a âncora (`A1` e `$A$1`
compartilham um), e as marcas acompanham o texto enquanto é digitado, antes de a fórmula estar inteira: `=SUM(A1,` já
desenha `A1`. O intervalo que está sendo apontado (abaixo) é contornado tracejado, os outros em linha contínua. Os tons
são `SheetTheme.References`, e um tema que não nomeia nenhum recebe tons derivados das suas séries de dados: cada um
mantém o matiz e é escurecido ou clareado até o texto atingir 4,5:1 contra a célula, no modo claro e no escuro. O
espaço da planilha no tema é o único lugar para mudá-los:

```csharp
public SheetTheme? Sheet => new()
{
    References = [Colors(Variant.Primary).Base, Colors(Variant.Destructive).Base,
                  Colors(Variant.Success).Base, Colors(Variant.Info).Base],
};
```

**Modo Apontar.** Onde um operando pode começar, ou seja, depois de `=`, de um operador, de `(` ou do separador de
lista da cultura, uma seta escreve a referência da célula vizinha, Shift a estende a um intervalo e Ctrl (⌘ no Mac) a
leva até a borda dos dados. Um clique escreve a referência de uma célula, um arrasto a de um intervalo, e o cabeçalho de
uma coluna ou de uma linha escreve a coluna (`F:F`) ou a linha (`3:3`) inteira, em vez de confirmar a entrada. Digitar
sai do modo Apontar para o modo Enter, e F2 passa para o modo Editar. Onde o cursor não está num lugar assim, a seta e o
clique fazem o que sempre fizeram.

**F4.** Alterna a referência sob o cursor entre `A1`, `$A$1`, `A$1` e `$A1`, e volta. Um intervalo digitado muda só a
ponta onde está o cursor, um intervalo apontado muda inteiro, e com texto selecionado cada referência segue o próximo
estado da primeira. As referências alteradas ficam selecionadas, e a mudança é um passo do desfazer da própria entrada.
No Mac, o atalho é ⌘T num app Photon. No navegador, ⌘T pertence ao navegador e nunca chega à página, então a tecla ali é
F4 (fn+F4 no teclado de um Mac). A planilha não reivindica nenhuma das duas enquanto nada está sendo editado.

**Completar.** Um nome digitado onde um operando pode começar abre uma lista dos nomes do catálogo que começam com ele,
as funções próprias registradas pelo app incluídas, na grafia da cultura. ↑ e ↓ andam pela lista, Tab escreve o nome e
`(` e abre a sua dica, Escape fecha só a lista, e um clique num nome o escreve como o Tab. A lista é uma listbox que um
leitor de tela ouve, nomeada pelo campo que tem o cursor. Quando a barra de fórmulas o tem, a lista e a dica ficam sob a
barra, sobre a grade.

**A dica de argumentos.** Dentro de uma chamada, uma dica mostra os parâmetros da função, o opcional entre colchetes e
separados pelo separador de lista da cultura, com o do argumento em que o cursor está marcado. Um parâmetro repetido se
expande conforme os argumentos são digitados: depois de `=SUM(1,2,3,` ela diz `SUM(..., [number4], [number5], ...)`.

Estas regras foram medidas no Excel para a web em 2026-12-12; o que ele não pôde mostrar (as teclas da própria lista, o
separador em outras culturas, F4 no modo Apontar seguido de uma seta) segue o comportamento documentado do Excel e está
marcado no design da mudança.

## O que vem depois

Um nome que o catálogo não guarda é `#NAME?`: arrays que transbordam sobre as células vizinhas (`FILTER`, `UNIQUE`) não são
calculados. Várias planilhas, intervalos nomeados, formatos de número e o arquivo XLSX são outras fatias do
[plano da planilha](https://github.com/eQuantic/equantic-ui/blob/main/docs/SPREADSHEET-PLAN.md). Esta página cobre as
fórmulas de uma planilha.

## Relacionados

[Components: a Spreadsheet](ListsAndData-pt-BR#spreadsheet-a-grade-editável) · [Package Architecture](PackageArchitecture-pt-BR) ·
[Localization](Localization-pt-BR) · [Upgrading](Upgrading-pt-BR)
