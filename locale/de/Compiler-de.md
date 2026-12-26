# Der Compiler (CSharpToJs)

> 🌐 Diese Seite auf: [English](Compiler) · [Português](Compiler-pt-BR) · [Español](Compiler-es) · [Français](Compiler-fr) · **Deutsch**

Der Compiler ist die zentrale Komponente, die den Zauber von **eQuantic.UI** möglich macht. Er verwandelt die Semantik von C# in effizienten und lesbaren TypeScript-Code.

Die Richtigkeit wird von einer **differenziellen Konformitätssuite** gehalten: dasselbe C# wird in .NET und im eingebetteten Bun ausgewertet, und die beiden Antworten müssen übereinstimmen. Alles, was der Compiler nicht treu übersetzen kann, ist ein **Build-Fehler mit einem Ort** (die `EQ2xxx`-Diagnosen), nie eine stille Falschheit.

## 🛡️ Grenzen (Server gegen Client)

Um den Browser-Code ehrlich zu halten, setzt der Compiler strenge Grenzen durch, inspiriert von **Next.js** (der Server-Client-Trennung) und **Flutter** (den Beschränkungen), und lehnt ab, was sie verletzt, dort wo er den Code schreibt, der in den Browser gelangt, bevor er irgendein JS des Moduls schreibt:

- **Client-Code** ist, was in den Browser gelangt: jedes Mitglied einer Komponente, das ihr Modul enthält (`StatefulComponent` und `StatelessComponent` gleichermaßen), und jede Klasse, jeder Record und jede statische Klasse, die eine Seite erreicht. Er enthält UI-Logik, Zustandsverwaltung, `System.Linq`, Grundtypen (`string`, `int`, `DateTime`).
- **Auf dem Client verboten**: `System.IO`, direktes `System.Net.Http`, ein blockierendes `.Wait()`. `File.ReadAllText()` im `Build` einer Komponente, im Initialisierer eines Felds oder in einer Klasse, die eine Seite erreicht, ist ein Build-Fehler (`EQ2112`), und ein dort benannter Typ der App, der mit `[ServerOnly]` markiert ist, ebenfalls, wie auch eine `[ServerOnly]`-Methode, die über das Schnittstellenmitglied, das sie implementiert, oder über die Methode, die sie überschreibt, erreicht wird (`EQ2010`).
- **Die Brücke**: das Holen von Daten geht über Methoden, die mit `[ServerAction]` versehen sind (im RPC-Stil). Der Rumpf einer Server Action und ein `[ServerOnly]`-Mitglied gelangen nie in den Browser und dürfen daher eine Datei, eine Datenbank oder das Netzwerk lesen. Siehe [Sicherheit und Server Actions](Security).

## 🛠️ Bestandteile des Compilers

### 1. TypeScriptEmitter

Der `TypeScriptEmitter` ist der Einstiegspunkt für das Erzeugen von `.ts`-Dateien. Er ordnet die Imports, definiert die Klassen und verwendet den `CSharpToJsConverter`, um Methodenkörper zu übersetzen.

### 2. CSharpToJsConverter

Er verteilt jeden Roslyn-Knoten an eine Strategie, eine je Konstrukt (`BinaryExpressionStrategy`,
`IfStatementStrategy`, …), und gibt **IR** zurück, keinen Text. Anweisungen bauen immer ein
`JsStatement`. Eine Ausdrucksstrategie, die schon hinüber ist, baut ein `JsExpr`
(`IExpressionIrStrategy`); eine, die noch Text zurückgibt, wird als *opaker* Knoten eingespleißt,
byteidentisch mit dem, was sie immer erzeugt hat. Diese Grenze ist es, die die Migration eine
Strategie auf einmal vorangehen lässt, und
`tests/eQuantic.UI.Compiler.Tests/Coverage/ir-migration.baseline.txt` ist die Liste der
Text-Strategien: sie schrumpft nur, und eine neue Strategie wird auf dem IR geboren.

### 3. SourceMapGenerator und SourceMapComposer

`SourceMapGenerator` schreibt eine standardmäßige V3-Karte (Base64-VLQ) von jedem TypeScript-Modul,
das eqc ausgibt, zurück zu den `.cs`-Zeilen, aus denen es kam, und benennt jede Datei, aus der das
Modul geschrieben wurde (eine Klasse, die den Default einer Schnittstelle nimmt, führt diesen Default
zur Datei der Schnittstelle), jede innerhalb des Projekts, und mit dem C# selbst darin nur dann, wenn
die Karte `full` ist. Bun bildet dann das JavaScript auf dieses TypeScript ab, und
`SourceMapComposer` setzt die beiden zusammen, in C# und ohne npm-Paket, zu EINER Karte vom
JavaScript, das der Browser ausführt, bis zum C#, wobei buns `debugId` erhalten bleibt. Beide Karten
gehen durch einen Kartenschreiber, und dieser Schreiber, wie jede JSON-Datei, die der Build schreibt,
durch einen JSON-Schreiber, dessen Maskierung die von System.Text.Json ist, also hat eine C#-Datei,
die ein Steuerzeichen enthält, dennoch eine Karte. Was eine Karte trägt (`EqSourceMaps`: `full`
in Debug, `none` sonst, `external` auf Wunsch) steht auf [Debugging](Debug-de).

### 4. Zuerst die Symbole, Namen nur dort, wo es ehrlich ist

Der Konverter fragt das semantische Modell, bevor er rät. Ein Mitglied, eine lokale Variable, ein
Parameter, ein Statisches: jedes gibt aus seinem Symbol aus (`this.name`, `Counter.name`, ein nackter
Name), und `Console.WriteLine` ist `console.log`, weil das Symbol `System.Console` sagt.
Namensheuristiken (ein führender Unterstrich, eine großgeschriebene Eigenschaft) sind nur dort legal,
wo das Modell nicht gefragt werden kann: ein Ausschnitt ohne Modell, ein Knoten, den eine Strategie
umgeschrieben hat. Unter einem maßgeblichen Modell ist ein Name aus dem Baum, der nicht bindet, ein
Build-Fehler (EQ2006), nie eine geratene Übersetzung.

### 5. Das IR und seine Schreiber

*Seit **0.2.0-preview.36***  <!-- eq:since 0.2.0-preview.36 symbol="JsExprWriter" src="src/eQuantic.UI.Compiler" -->

`CodeGen/Ir/` ist ein kleiner Baum mit einem Schreiber je Ebene, `JsExpr` → `JsStatement` →
`JsClassMember` → `JsClass` → `JsModule`, und die Schreiber besitzen alles, was eine Strategie nie von
Hand schreiben darf:

- **Klammern** kommen aus Vorrang und Assoziativität, nie aus einer Vorlage: C# braucht in
  `f ?? g && g` keine, JavaScript lehnt diese nackte Mischung ab, und der Schreiber klammert sie.
- **Eine einzige Auswertung**: ein `JsTemplate` benennt, was es berechnet (`{0} === {0}.normalize()`),
  und der Schreiber bindet einen mehr als einmal verwendeten Teil genau einmal: ein einfacher Name
  oder ein Literal wird inline gesetzt, ein Mitgliedslesen nicht (ein Getter darf zählen). Ein Teil
  innerhalb einer Funktion, die die Vorlage definiert, wird ebenfalls gebunden, ein einfacher Name
  eingeschlossen, denn diese Funktion läuft einmal je Element: nur ein Literal, `this` und eine an
  Ort und Stelle geschriebene Lambda bleiben darin, und ebenso ein Teil, der einen Namen liest, den
  die Funktion deklariert.
- **Die Anordnung**: eine Anweisung je Zeile, Blöcke eingerückt (`JsLayout.Pretty`); `Compact` gibt
  die frühere Zeichenkettenwelt Byte für Byte wieder, und so wird jeder Migrationsschritt bewiesen.
  Eine Klasse hat eine Anordnungsregel, eine Leerzeile vor einem Mitglied mit Körper, die Felder
  zusammenhängend, und ein Modul ist seine Imports als `JsImport`-Records, eine Leerzeile, sein
  Körper.
- **Der Emitter** (`TypeScriptEmitter`) entscheidet, *was* ein Modul enthält, und übergibt Knoten an
  den Builder; er setzt keinen Text zusammen.

Zwei Netze halten das alles: die Komponenten-Festlegungen (das generierte Modul jeder gemeinsamen
Komponente, Byte für Byte: eine Änderung der Anordnung muss gegen sie reiner Weißraum sein) und die
Konformitätssuite, die jede übersetzte Gestalt auf beiden Seiten ausführt und die Antworten
vergleicht. Die generierten Zwillinge unter `src/eQuantic.UI.Runtime/src/shared/components` sind
festgenagelt, typgeprüft und getestet, nicht gelintet: generierter Code antwortet seinem Schreiber,
nicht einem Styleguide.

## 🔄 Unterstützte Strategien

Derzeit unterstützt der Compiler eine breite Spanne von C#-Konstrukten:

- **Ausdrücke**: arithmetische, logische, ternäre, Zeichenketteninterpolation, Null-Zusammenführung (`??`), bedingter Zugriff (`?.`, `?[]`). Ein Argument, das hinter `?.` wartet, wird dort gewartet, wo es geschrieben steht, nur wenn der Empfänger nicht null ist (*Seit 0.2.0-preview.60*), was der Empfänger auch ist: ein Aufruf, ein Element oder eine Eigenschaft vor `?.` wird einmal in eine Variable der Methode gelesen, in der sie geschrieben steht (*Seit 0.2.0-preview.61*). Ein bedingtes Null-Lesen antwortet `null`, wo sein Wert verwendet wird, wie C# es tut, nie JavaScripts `undefined` (*Seit 0.2.0-preview.61*). Eine Methodengruppe ist der Delegat, den C# macht: ihr Empfänger wird einmal gelesen, wenn der Delegat gemacht wird, `base.M` ruft die Methode der Basis auf diesem Objekt auf, und die Gruppe einer Erweiterungsmethode wird auf der Klasse gebunden, die sie deklariert, wohin ihr Aufruf geht (*Seit 0.2.0-preview.61*). Die Gruppe eines Mitglieds, das kein Zwilling trägt, eines .NET-Typs oder eines Pakets, ist der Delegat, der ihr Aufruf ist: ein Pfeil über die eigenen Parameter der Methode, dessen Rumpf dieser Aufruf ist, übersetzt wie der Aufruf, also antwortet `list.Any`, was `list.Any()` antwortet, und `items.Select(DateTime.Parse)` liest jeden Text in der Kultur der Seite; ihr Empfänger wird einmal gelesen und ein null-Empfänger dort abgelehnt, wo der Delegat gemacht wird, wie .NET ihn ablehnt, und eine Gruppe, deren Aufruf keine Übersetzung hat, bricht den Build mit der Ablehnung des Aufrufs selbst (*Seit 0.2.0-preview.64*)
- **Kontrollfluss**: `if`, `switch`, `for`, `foreach`, `while`, `do-while`, `break`, `continue`, `throw`
- **Moderne Muster**: vollständige Unterstützung rekursiver, Eigenschafts-, positioneller, relationaler und logischer Muster (C# 9.0 bis 12.0)
- **Ressourcenverwaltung**: Unterstützung von `using`-Anweisungen und `using var`-Deklarationen
- **Ausnahmen**: vollständige Unterstützung von `try-catch-finally` und `throw`-Anweisungen (Exception → Error)
- **Indizes und Bereiche**: Unterstützung des Index-vom-Ende-Operators (`array[^1]` → `array[array.length - 1]`), der Empfänger einmal ausgewertet, was auch immer ihn schreibt (`Get()[^1] += 5` ruft `Get` einmal auf), und der Versatz ein einziger Wert, wie C# sie auswertet (*Seit 0.2.0-preview.66*). Ein `out`- oder `ref`-Ziel vom Ende wird genommen, wenn es an der Reihe ist, nach dem, was davor steht (*Seit 0.3.0-preview.3*)
- **Zeichenketten-Methoden**: Instanzmethoden (`Split`, `Replace`, `StartsWith`, `EndsWith`, `Contains`, `Substring`, `IndexOf`, `LastIndexOf`, `PadLeft`, `PadRight`, `Trim`, `TrimStart`, `TrimEnd`, `ToUpper`, `ToLower`, `ToUpperInvariant`, `ToLowerInvariant`, `Insert`, `Remove`, `ToCharArray`) und statische Methoden (`IsNullOrEmpty`, `IsNullOrWhiteSpace`, `Join`, `Concat`, `Compare`, `Equals`, `Format`). Eine Methode, der ein `StringComparison` gegeben wird, antwortet danach, über die Laufzeit, und eine Suche mit einem Kulturvergleich bricht den Build (EQ1004): der Browser hat keine kulturbewusste Suche (*Seit 0.2.0-preview.60*)
- **Zahlenmethoden**: `Parse` und `TryParse` auf jedem numerischen Typ (`int`, `uint`, `long`, `ulong`, `short`, `ushort`, `byte`, `sbyte`, `float`, `double`, `decimal`), von der Laufzeit mit .NETs Grammatik gelesen
- **List-Methoden**: `Add`, `AddRange`, `Insert`, `InsertRange`, `Remove`, `RemoveAt`, `RemoveRange`, `RemoveAll`, `Clear`, `IndexOf`, `LastIndexOf`, `Find`, `FindIndex`, `FindLast`, `FindLastIndex`, `FindAll`, `Exists`, `TrueForAll`, `Sort`, `ForEach`, `GetRange`, `CopyTo`, `BinarySearch`. `AddRange` und `InsertRange` nehmen einen Bereich jeder Größe an, ein Element nach dem anderen, über die Grenze hinaus, die eine Engine den Argumenten eines Aufrufs setzt (etwa 124.000 in V8), und lehnen eine Sammlung, die null ist, und einen Index außerhalb der Liste ab wie .NET (*Seit 0.2.0-preview.66*). `Insert`, `RemoveAt`, `RemoveRange` und `GetRange` nehmen jedes Argument an der Stelle seines Parameters, ein benanntes eingeschlossen, und lehnen eine Position außerhalb der Liste mit der Ausnahme von .NET in deren Worten ab (*Seit 0.2.0-preview.66*)
- **List-Gesichter**: ein Element, das über `IList<T>`, `IReadOnlyList<T>` oder `IList` gelesen oder geschrieben wird → `$eq.collections.item(list, i)` und `$eq.collections.setItem(list, i, value)`, sein `Count` → `$eq.collections.count(list)`, und das eigene `Add` und `Clear` von `ICollection<T>` → `$eq.collections.add(collection, item)` und `$eq.collections.clear(collection)`. Jedes antwortet für die Sammlung, die das Gesicht hält, wenn es läuft: ein Array über seinen Index, die Menge, verkettete Liste oder das Wörterbuch der Laufzeit über ihre eigenen Mitglieder, und ein eigener Typ von dir über seinen Indexer, sein `Count`, sein `Add` und sein `Clear` (*Seit 0.2.0-preview.61*)
- **Statische Methoden von Array**: vollständige Unterstützung der statischen Methoden von Array
  - `Array.Sort(array)` → `$eq.collections.arraySort(array, order)` - Sortiert das Array an Ort und Stelle mit .NETs introspektiver Sortierung, instabil wie die von .NET, wobei `order` der Standardvergleicher des Elementtyps oder der übergebene Vergleicher ist (*Seit 0.2.0-preview.61*)
  - `Array.Sort(array, comparison)` → `$eq.collections.arraySortBy(array, comparison, name)` - Sortiert mit einem eigenen Vergleicher, mit derselben Sortierung (*Seit 0.2.0-preview.61*)
  - `Array.Reverse(array)` → `$eq.collections.arrayReverse(array)` - Dreht das Array an Ort und Stelle um, weist ein null-Array ab, und `Reverse(array, index, length)` dreht nur diesen Bereich um (*Seit 0.2.0-preview.66*)
  - `Array.Find(array, predicate)` → `$eq.collections.arrayFind(array, predicate, fallback)` - Findet das erste passende Element, oder den Standardwert des Elementtyps, wo keines passt (*Seit 0.2.0-preview.61*)
  - `Array.FindIndex(array, predicate)` → `$eq.collections.arrayFindIndex(array, predicate)` - Findet den Index des ersten Treffers, einen Bereich so geprüft, wie .NET ihn prüft (*Seit 0.2.0-preview.61*)
  - `Array.FindAll(array, predicate)` → `array.filter(predicate)` - Findet alle passenden Elemente
  - `Array.IndexOf(array, value)` → `$eq.collections.arrayIndexOf(array, value)` - Findet den Index eines Wertes, verglichen wie `EqualityComparer<T>.Default` ihn vergleicht (ein NaN, ein Record und ein Tupel nach Wert) (*Seit 0.2.0-preview.61*)
  - `Array.LastIndexOf(array, value)` → `$eq.collections.arrayLastIndexOf(array, value)` - Findet den letzten Index eines Wertes, ebenso verglichen (*Seit 0.2.0-preview.61*)
  - `Array.Exists(array, predicate)` → `array.some(predicate)` - Prüft, ob ein Element passt
  - `Array.TrueForAll(array, predicate)` → `array.every(predicate)` - Prüft, ob alle Elemente passen
  - `Array.Clear(array)` → `$eq.collections.arrayClear(array, () => 0)` - Jedes Element, oder jedes eines Bereichs (`Array.Clear(array, index, length)`), erhält wieder den Standardwert seines Typs, und das Array behält seine Länge (*Seit 0.3.0-preview.3*)
  - `Array.Resize(ref array, size)` → `array = $eq.collections.arrayResize(size, array, () => 0)` - Ein anderes Array der neuen Größe für die Variable, und das bisherige bleibt, wie es war (*Seit 0.3.0-preview.3*)
- **Enum-Methoden**: ein Enum hat im Browser kein eigenes Objekt, also rufen die Statics von `Enum`
  die Enum-Funktionen der Laufzeit auf, `$eq.enums`, mit der Gestalt des Enums am Aufruf geschrieben:
  seine Namen, die camelCase-Namen, die der Browser hält, seine Werte und ob es ein
  `[Flags]`-Enum ist (*Seit 0.2.0-preview.60*)
  - `Enum.Parse<T>(text)` und `Enum.Parse(typeof(T), text)` → `$eq.enums.parse(text, shape)`: ein
    Name, Namen durch Kommas verbunden oder eine Zahl, die Schreibung behalten, sofern `ignoreCase`
    nicht true ist, und ein Fehler dort, wo .NET einen wirft
  - `Enum.TryParse<T>(text, out var result)` → true mit dem Wert, oder false mit der Vorgabe des Enums
    in `result`, und null für die Überladung, die einen `Type` nimmt
  - `Enum.GetName(value)` → der Name des Mitglieds mit diesem Wert, oder null, wo keines ihn hat
  - `Enum.GetNames<T>()` und `Enum.GetValues<T>()` → die Namen und die Werte, in der Reihenfolge der Werte
  - `Enum.IsDefined(typeof(T), value)` → ob ein Mitglied diesen Wert hat, gegeben als das Enum, eine
    Zahl, ein deklarierter Name, oder ein `object`, das eines davon hält
  - `value.ToString()`, eine Interpolation und eine Verkettung schreiben den Namen des Mitglieds, die
    gesetzten Flags einer Flags-Kombination (`Read, Write`), die Ziffern eines Wertes, den kein
    Mitglied benennt, und nichts für ein nullables Enum, das null ist. `ToString("D")`, `"X"`, `"F"`
    und `"G"`, und das Format einer Interpolation, schreiben, was .NET schreibt, und eine Ausrichtung
    füllt diesen Text auf
  - Ein Cast aus einem `object`, das das Enum hält, behält es
    (`(Status)Enum.Parse(typeof(Status), text)`), ein Cast zwischen zwei Enums geht über ihre Werte,
    und ein Wert, den kein Mitglied benennt, wird als seine Zahl gehalten
- **Dictionary-Methoden**: jedes Dictionary, IDictionary und IReadOnlyDictionary, und die sortierten,
  ist eine Laufzeitklasse unter `$eq.collections.*`, mit `has`/`get` gefragt (*Seit 0.2.0-preview.60*)
  - `new Dictionary<K, V>()` → `$eq.collections.dictionary()`, oder
    `$eq.collections.dictionary(null, true)`, wo der Schlüsseltyp nach Wert vergleicht (ein Record,
    ein Struct, ein Tupel, ein decimal, ein Datum, eine Klasse, die `Equals` überschreibt); eine Kopie
    sät es mit ihrer Quelle, und ein Initialisierer mit `[key, value]`-Paaren
  - `dict[key]` → `$eq.mapGet(dict, key)` - wirft für einen fehlenden Schlüssel, wie .NET es tut;
    `dict[key] = value` → `$eq.mapSet(dict, key, value)`, das den geschriebenen Wert antwortet
  - `ContainsKey(key)` → `dict.has(key)` - antwortet nie für ein Mitglied des Prototyps
  - `TryGetValue(key, out var value)` → `(dict.has(key) ? ((value = dict.get(key)), true) : ((value = 0), false))` - ein Fehlschlag schreibt `default(TValue)` (hier `0`, für ein `int`)
  - `GetValueOrDefault(key[, defaultValue])` → `(dict.has(key) ? dict.get(key) : 0)` - eine ausdrückliche Vorgabe wird einmal ausgewertet, ob sie gebraucht wird oder nicht
  - Ein Empfänger oder Schlüssel, der über ein Mitglied oder einen Aufruf gelesen wird, wird einmal gebunden: `this.cache.TryGetValue(Next(), out var v)` → `(($0, $1) => …)(this.cache, next())`
  - `Add(key, value)` → `dict.add(key, value)` - wirft .NETs `ArgumentException` für einen schon vorhandenen Schlüssel, wie .NETs es tut, wo das Schreiben über den Indexer ersetzt
  - `Remove(key)` → `dict.delete(key)`, und `Remove(key, out var value)` bewegt den Wert in das out
  - `TryAdd(key, value)` → `dict.tryAdd(key, value)`, `ContainsValue(value)` → `dict.containsValue(value)`
  - `Clear()` → `dict.clear()`
  - `Keys` / `Values` (Eigenschaften) → `dict.keys()` / `dict.values()`, Arrays in der Reihenfolge des
    Wörterbuchs; `Count`, `Keys.Count` und `Values.Count` → `dict.size`, und `Keys.Contains(key)` → `dict.has(key)`
- **LINQ**: direkte Übersetzung der LINQ-Methoden in ihre JS-Entsprechungen:
  - **Projektion**: `Select` → `map`, `SelectMany` → `flatMap`
  - **Filtern**: `Where` → `filter`, `Distinct` → `[...new Set()]`
  - **Ordnen**: `OrderBy/OrderByDescending` → `sort`, `Reverse` → `[...arr].reverse()`
  - **Aufteilen**: `Skip` → `slice(n)`, `Take` → `slice(0, n)`
  - **Element**: über einem Array oder einer Liste `First/FirstOrDefault` → `find/[0]` und `Last/LastOrDefault` → `arr[arr.length-1]`, sodass ein `First` oder ein `Last`, das nichts findet, dort `undefined` antwortet, wo .NET wirft; über einer Abfrage (dem Ergebnis eines anderen Operators, oder einem Wert, der als `IEnumerable<T>` gehalten wird) `First`, `FirstOrDefault`, `Last` und `LastOrDefault` → `$eq.query.first`, `$eq.query.firstOrDefault` und `$eq.query.last`, die beim Element anhalten, das antwortet, und ohne Vorgabewert .NETs `InvalidOperationException` werfen, wo keines antwortet (*Seit 0.2.0-preview.69*); `Single/SingleOrDefault` → `find/[0]`; mit einem Vorgabewert `FirstOrDefault`, `LastOrDefault` und `SingleOrDefault` → `$eq.linq.firstOrDefault`, `$eq.linq.lastOrDefault` und `$eq.linq.singleOrDefault`, die ihn antworten, wo nichts passt (*Seit 0.2.0-preview.62*)
  - **Quantoren**: `Any` → `some/length > 0`, `All` → `every`, `Contains` → `includes`
  - **Aggregation**: `Count` → `length/filter().length`, `Sum` → `reduce(($a, $b) => $a + $b, 0)`, `Average` → `$eq.linq.average`, das den Mittelwert im Typ des Elements berechnet, einem long, einem float, einem decimal oder einem nullablen (*Seit 0.2.0-preview.62*), `Min` und `Max` → `$eq.linq.min` und `$eq.linq.max`, geordnet, wie der Typ geordnet ist, den sie liefern
  - **Mengenoperationen**:
    - `Concat(other)` → `[...source, ...other]` - Verkettet zwei Folgen
    - `Union(other)` → `[...new Set([...source, ...other])]` - Eindeutige Elemente aus beiden Folgen
    - `Intersect(other)` → `[...new Set(source)].filter(($x) => other.includes($x))` - Gemeinsame Elemente
    - `Except(other)` → `[...new Set(source)].filter(($x) => !other.includes($x))` - Elemente in der Quelle, aber nicht in der anderen
    - `other` wird, wie jedes Argument eines LINQ-Aufrufs, das keine an Ort und Stelle geschriebene Lambda ist, einmal ausgewertet, in C#s Reihenfolge, bevor das Lowering läuft (*Seit 0.2.0-preview.61*)
  - **Paare**: `Zip(second)` und `Zip(second, third)` → `$eq.linq.zipTuples`, das die Paare und Tripel antwortet, die .NET antwortet (*Seit 0.2.0-preview.62*)
  - **Gleichheit**: `SequenceEqual` → `$eq.linq.sequenceEqual`, das nach der Standardgleichheit des Elementtyps vergleicht (*Seit 0.2.0-preview.62*)
  - **Vergleicher**: ein Vergleicher, der `ToDictionary`, `ToLookup`, `GroupBy`, `Distinct`, `ToHashSet` oder `SequenceEqual` übergeben wird und der nach dem Standard fragt (`EqualityComparer<T>.Default`, `null`, `StringComparer.Ordinal`), wird weggelassen, da das Lowering seine Schlüssel schon so findet, und jeder andere bricht den Build mit EQ2007 (*Seit 0.2.0-preview.61*)
  - **Typfilterung**:
    - `Cast<T>()` → Durchlass (JavaScript ist dynamisch typisiert)
    - `OfType<T>()` → `filter(($x) => typeof $x === 'type')` für Primitive, `filter(($x) => $x instanceof Type)` für Objekte
      - seit 0.3.0-preview.3 ist der Test der, den `x is T` schreibt, und `Cast<T>()` konvertiert, was ein Cast konvertiert (siehe `OfType<T>()` fragt, was `is T` fragt, weiter unten)
- **Async/Await**: Abbildung von `Task` auf `Promise` und native Unterstützung von `await`.
- **Moderne C#-Operatoren**: Unterstützung moderner Operatoren und Schlüsselwörter von C#
  - **Zuweisung mit Null-Zusammenführung**: `x ??= value` → `x ?? (x = value)` - Weist nur zu, wenn null oder undefined
  - **nameof-Operator**: `nameof(variable)` → `'variable'` - Holt den Namen zur Kompilierzeit als Zeichenkette. Es ist der Name, nicht seine Schreibweise: `nameof(@class)` → `'class'` (*Seit 0.2.0-preview.60*)
  - **default-Schlüsselwort**: `default(T)` und das Literal `default` sind die Vorgabe des Typs, wobei der Typ des Literals der ist, in den C# es konvertiert: `default(int)` → `0`, `default(long)` → `0n`, `default(int?)` → `null`, `int x = default` → `0` (*Seit 0.2.0-preview.58*)

---

## Was C# dir umsonst gibt und JavaScript nicht

Zwei Vorgaben sind in C# implizit und in JavaScript abwesend, und der Compiler schreibt beide:
weggelassen, scheitert jede SPÄT, nicht zur Build-Zeit, und nicht dort, wo die Ursache liegt.

### Ein nicht gesetzter Werttyp ist NULL

*Seit **0.2.0-preview.22***  <!-- eq:since 0.2.0-preview.22 symbol="ImplicitValueDefaultJs" src="src/eQuantic.UI.Compiler" -->

Ein Feld eines Werttyps ist null, ob jemand `= 0` geschrieben hat oder nicht, auch auf dem Client.
JavaScript ließe es `undefined`, und das ist nicht derselbe Wert: Lesevorgänge würden aus Glück
überleben, solange sie PRÜFUNGEN sind (`undefined > 0` ist falsch, was 0 auch gesagt hätte), und die
erste ARITHMETIK würde es in NaN verwandeln, sodass `Math.max(width, undefined)` das Stylesheet als
`width:NaNpx` erreichen würde, eine Regel, die der CSS-Parser ganz verwirft.

Jeder nicht nullable Werttyp trägt seine Vorgabe (`0`, `false`, das Null-Mitglied eines Enums). Die
nullablen nicht, denn dort IST `null` die Antwort von C#, und eine Null zu erfinden wäre eine
Abweichung zwischen den Zielen in die andere Richtung.

### Ein Parameter eines primären Konstruktors ist Instanz-ZUSTAND

*Seit **0.2.0-preview.21***  <!-- eq:since 0.2.0-preview.21 symbol="IsPrimaryConstructorParameter" src="src/eQuantic.UI.Compiler" -->

```csharp
public sealed class TocEntry(Action<string, bool> onSeen, string id) : StatelessComponent
{
    public override VisualNode Build(ComponentContext context) =>
        new InView(Heading(id), visible => onSeen(id, visible));   // this.onSeen, this.id
}
```

Roslyn modelliert die Erfassung als ein `IParameterSymbol`, also antwortet jede Stelle, die fragt
„ist das ein Parameter?“, mit ja über etwas, das sich wie ein Feld verhält. Nackt ausgegeben
kompiliert es, die Seite rendert, und der `ReferenceError` kommt, wenn der Callback endlich feuert,
und taucht aus dem Inneren des Reconcilers als ein `TypeError` über etwas ganz anderes auf.

## Gewöhnliche Modelle gehen auch hinüber

Eine Komponente ist nicht das einzige C#, das eine Seite braucht. Das Dokumentmodell hinter einem
Editor, eine kleine Zustandsmaschine, ein Parser: keines davon ist eine Komponente, und alle müssen
auf beiden Zielen laufen. Sie transpilieren genauso, als eigene Module, und die Regeln unten sind es,
was die Ausgabe GEPRÜFT macht statt bloß vorhanden.

### Bereiche sind Scheiben

```csharp
line[start..end]   →  line.slice(start, end)
line[2..]          →  line.slice(2)
line[..^1]         →  line.slice(0, -1)
line[..^n]         →  $eq.slice(line, 0, false, n, true)
```

Die letzte Gestalt ist die, die JavaScript nicht direkt sagen kann: `^0` bedeutet das ENDE, während
`slice(0, -0)` `slice(0, 0)` ist, was leer ist. Alles außer einem positiven Literal nach `^` wird
daher gegen die Länge aufgelöst, wie `Index.GetOffset` es tut. Ein `Range`, der als WERT gehalten
wird, wird gemeldet (EQ2004): nichts auf der anderen Seite empfängt einen, und an der Stelle der
Verwendung zu indizieren ist, wofür er da ist.

Ein Bereich über einen eigenen Typ mit einem `Length` (oder einem `Count`) und einem
`Slice(int start, int length)` ist nicht die Scheibe eines Arrays: C# senkt ihn auf dieses `Slice`,
das einen Start und eine LÄNGE nimmt, wo JavaScripts `slice` ein Ende nimmt, und der Zwilling tut es
auch (*Seit 0.2.0-preview.61*):

```csharp
strip[1..3]    →  strip.slice(1, 3 - 1)
```

Der Empfänger wird einmal gelesen, dann die Endpunkte in der Reihenfolge, in der sie geschrieben sind,
dann das `Length` oder `Count`, nur dort gelesen, wo ein Endpunkt vom Ende zählt oder das Ende offen
gelassen ist, wie .NET sie liest. Ein Bereich, der einem Indexer übergeben wird, der den `Range`
selbst nimmt, würde ihm einen `Range`-Wert übergeben und bricht den Build (EQ2004) aus demselben
Grund wie ein gehaltener.

### `out` und `ref`

JavaScript hat keines von beidem. Eine Methode, die sie deklariert, gibt ein OBJEKT zurück (ihren
eigenen Wert unter `$`, jedes out und ref unter seinem Namen), und ihr Körper zieht in eine Closure,
damit jedes `return` darin weiter bedeutet, was es bedeutete. Die Aufrufstelle packt mit einer
Pfeilfunktion aus, was in jeder Ausdrucksposition funktioniert, auch innerhalb eines `if`:

```csharp
var next = document.Replace(range, text, out var caret);
```
```js
let caret: any;
let next = ($o => (caret = $o.caret, $o.$))(document.replace(range, text));
```

`out` verlässt die JS-Parameterliste (es wird nicht HINEIN gegeben); `ref` bleibt, weil es gelesen
wird, bevor es geschrieben wird. `out _` weist nichts zu.

#### Die Stelle, die ein Argument nennt, wird einmal genommen

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class TakenArguments" src="src/eQuantic.UI.Compiler" -->

C# nimmt die Stelle, die ein `ref`- oder `out`-Argument nennt, dort, wo das Argument steht, und liest und schreibt diese
eine Stelle, was auch immer die Methode mit den Namen macht, mit denen sie geschrieben ist. Der Aufruf hält also den
Empfänger und die Position fest, bevor er läuft, samt dem, was davor steht und den Unterschied sähe, und nichts wird
zweimal ausgewertet:

```csharp
Step(ref Line[N]);          // Step moves N: the element N named before the call is written
Add(Next(), ref Line[N]);   // Next moves N: the element N names after it is
```
```js
($n0 = [this.line, $eq.collections.arrayIndex(this.line, this.n)], ($o => ($n0[0][$n0[1]] = $o.cell, $o.$))(this.step($n0[0][$n0[1]])));
```

Ein Element wird immer festgehalten, an einer Position, die das Array hat: eine hinter dem Ende wirft
`IndexOutOfRangeException` vor dem Aufruf. Eine Stelle, die nichts verschieben kann, `Swap(ref i, ref j)` über lokale
Variablen, die kein Lambda, keine Abfrage und kein anderes Argument schreibt, wird nach dem Aufruf noch einmal genannt, wie
oben. (#2672)

#### Die `out`-Parameter einer SDK-Methode und das `Deconstruct` eines Records

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="IsTheCompilers" src="src/eQuantic.UI.Compiler" -->

Eine Methode des SDK selbst, die sie hat, `SheetReference.TryParse(text, rows, cols, out var range)`, wird dort, wo eine
App sie aufruft, genauso ausgepackt. Das `Deconstruct` eines Records schreibt der C#-Compiler, und sein Zwilling hat keine
Methode dafür: Ein ausdrücklicher Aufruf, `pair.Deconstruct(out var a, out var b)`, liest deshalb die Member des Records,
wie `var (a, b) = pair` es tut. Seine Methodengruppe hat keine Funktion, die sie sein könnte, und lässt den Build
fehlschlagen (EQ2004).

### Ausdrucksvariablen werden dort deklariert, wo C# sie deklariert

Die Bindung eines Musters (`x is T t`), ein `out var` und das Element einer Dekonstruktion
(`(var c, var d) = …`) werden innerhalb des Ausdrucks zugewiesen, der sie deklariert, also deklariert
die Anweisung, die diesen Ausdruck hält, sie, mit dem Geltungsbereich, den Roslyn ihnen gibt (*Seit
0.2.0-preview.59*):

- eine Ausdrucksanweisung, ein `if`, ein `return`, ein `throw`, ein `yield return`, eine Deklaration,
  der steuernde Ausdruck eines `switch` und ein `lock` deklarieren sie vor sich selbst, wo der Code
  nach ihnen sie lesen kann (`if (!int.TryParse(s, out var n)) return;` und dann `n`). Stehen sie
  direkt in einem Switch-Abschnitt, lassen sie sie dem Switch, der sie einmal für seinen ganzen Block
  deklariert, wie C# sie fasst, sodass ein anderer Abschnitt sie zuweisen kann;
- ein `while`, ein `do` und ein `for` deklarieren sie im eigenen Kopf der Schleife, `for (let n; …)`,
  was JavaScript für jede Iteration kopiert, wie .NET der Bedingung einer Schleife eine frische
  Variable gibt: eine in einer Iteration gemachte Closure behält den Wert dieser Iteration;
- ein `foreach` und ein `using` deklarieren sie in einem Block um die Anweisung, was in C# ihr
  Geltungsbereich ist;
- eine Lambda, eine lokale Funktion, die Klausel einer Abfrage und der Arm eines Switch-Ausdrucks
  deklarieren ihre eigenen, einmal je Aufruf;
- der Initialisierer eines Feldes oder einer Eigenschaft deklariert sie in einer eigenen
  Pfeilfunktion.

Ein Name, den JavaScript ablehnt und den C#s wörtliche Maskierung erlaubt (`@class`, `@new`,
`@default`), wird an seiner Deklaration und an jeder Referenz zu einem legalen Namen, wie auch immer
er gebunden wurde: `class$`, mit einem `$`, das kein C#-Name halten kann. Eine Beschriftung und ein
Typparameter einer Methode, die so geschrieben sind, nehmen denselben Namen, und ein Mitglied oder ein
`with`-Schlüssel ist der Name selbst: `r.class`, `{ class: 5 }` (*Seit 0.2.0-preview.61*).

Eine lokale Variable, die wie ein Global benannt ist, das der ausgegebene Code liest (`crypto`,
`undefined`, `Math`, `Number`, `console`), nimmt dasselbe `$`, also bleibt das Global für den Code
daneben sichtbar, und jeder Name, den der ausgegebene Code für sich selbst deklariert, beginnt mit
einem `$`, also trifft er nie eine lokale Variable, die der Code um ihn herum liest (*Seit
0.2.0-preview.61*).

### Sammlungen: Kapazität ist nicht Inhalt

`new List<T>(x)` bedeutet zwei entgegengesetzte Dinge, je nachdem, was `x` ist, und nur der
aufgelöste Konstruktor kann sagen, welches: `new List<string>(other.Count)` ist eine leere Liste, die
vorab bemessen ist, `new List<string>(other)` ist eine Kopie. Die erste gibt ein leeres Array aus, die
zweite `[...other]`. Mit einem Sammlungsinitialisierer ist die Liste das, was ihr Konstruktor in sie
gelegt hat, und dann jedes Element in Reihenfolge: `new List<string>(other) { "x" }` ist
`[...other, "x"]` und `new List<string>(8) { "x" }` ist `["x"]`, ausgeschrieben oder zielgetypt. Eine
Kapazität, die keine Konstante ist, die die Liste nimmt, wird dennoch ausgewertet, vor den Elementen,
und eine negative wird abgelehnt, wie der Konstruktor von `List<T>` sie ablehnt:
`new List<string>(Size()) { "x" }` ist `($eq.collections.listCapacity(this.size()), ["x"])` (*Seit
0.2.0-preview.61*).

### Char-Arithmetik rechnet auf Codeeinheiten

Ein C#-`char` in `+ - * / %` wird zu int befördert und rechnet auf der Codeeinheit, während ein
transpilierter char eine Zeichenkette der Länge 1 ist. Wenn der ERGEBNIS-Typ numerisch ist, senken
sich char-Operanden auf Codeeinheiten (konstante Literale falten sich zur Zahl; Ausdrücke lesen
`charCodeAt(0)`), also ist `text[i] - '0'` die Ziffer und `'A' + col` eine Zahl, genau wie in .NET.
`(char)numeric` senkt sich auf `String.fromCharCode`. `char + string` bleibt Verkettung: sein
Ergebnistyp ist string, also sieht der numerische Zweig es nie.

### Ein Wert vom Server überschreitet eine TYPISIERTE Grenze

JavaScript hat kein `decimal` und keine 64-Bit-Ganzzahl, also schickt die Leitung diese als
Zeichenketten, ein `long` als "9007199254740993", ein `decimal` als "0.1", die Datumsfamilie als
ISO-Text. Der Compiler kennt den C#-Typ jedes Zustandsfeldes und jedes Rückgabewerts einer Server
Action, also schreibt er dieses Wissen als statische `$hydration`-Karte in den Zwilling, und die
Laufzeit wandelt EINMAL um, dort, wo der Wert ankommt, statt dass jede Verwendungsstelle vorsorglich
umwandelt. Ein Record benennt seine eigene Karte, eine Liste ist `[spec]`, die Werte eines Wörterbuchs
sind `{ dict: spec }`, und ein Tupel ist positionell (`{ tuple: [...] }`), weil es als Array
hinübergeht. Nichts wird ausgegeben, wo die Hydration die Identität wäre, und das sind die meisten
Felder.

### Eine Vorgabe entscheidet der TYP, und sie ist für einen Werttyp nie null

`new int[0].SingleOrDefault()` ist in .NET 0, nicht null, und dasselbe gilt für `FirstOrDefault`,
`LastOrDefault`, `ElementAtOrDefault` und `DefaultIfEmpty`. Ein ohne Initialisierer deklariertes Feld
nimmt dieselbe Vorgabe: ein `int` ist 0, ein `bool` false, ein `long` 0n, und ein ENUM sein Mitglied
mit dem Wert null, was auf dieser Seite eine Zeichenkette mit dem NAMEN des Mitglieds ist, sodass ein
nicht gesetztes Feld sonst überhaupt nichts rendern würde. Eine Tabelle antwortet für beides, nach
Symbol, also ist ein über einen Alias erreichter Typ (`using Amount = decimal;`) keine andere Antwort
als der Typ selbst.

Dieselbe Tabelle füllt ein bemessenes Array, `new T[n]`, und antwortet `default(T)` und das
Literal `default`, dessen Typ der ist, in den C# es konvertiert: der einer lokalen Variable, eines
Parameters, des anderen Arms einer Bedingung. Ein Struct-Element ist eine eigene Null-Instanz, da
`fill` ein Objekt über jeden Platz teilen würde, und die Zeit- und Identitätszwillinge (`DateTime`,
`TimeSpan`, `DateOnly`, `TimeOnly`, `DateTimeOffset`, `Guid`) beginnen bei ihrem `MinValue`, `Zero`
oder `Empty`. Ein Struct, dessen handgeschriebener Zwilling seine Null nicht bauen kann, behält die
eigene Vorgabe des Zwillings in einem `default`-Literal: `undefined`, das der Konstruktor des
Zwillings in seine Vorgabe verwandelt, wo `null` sie umgehen würde. *Seit 0.2.0-preview.58*.

#### Die Null und der Text eines Werts des Vokabulars

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="BuildsTheZero" src="src/eQuantic.UI.Compiler" -->

Jedes Struct des Vokabulars hat im Browser seine Null, `default` und das Element eines Arrays eingeschlossen, und jeder
Record schreibt den Text, den .NET schreibt, auch in einem eigenen Record:

```csharp
default(TypeStyle).Size              // 0
new Transform2D().ScaleX             // 0: C#'s zero, not the identity
default(BoxStyle).BorderSides        // None, where new BoxStyle() has All
$"{new Point(1, 2.5f)}"              // Point { X = 1, Y = 2.5 }
```

Eine Liste in einem Record schreibt den Namen eines Array-Typs, `eQuantic.UI.Primitives.ColorToken[]`, gleich in welchem Typ
.NET sie hält.

### Ein zweites OrderBy beginnt die Ordnung neu

`xs.OrderBy(a).OrderBy(b)` sortiert nach `b`. Die frühere Ordnung bleibt nicht der primäre Schlüssel:
sie überlebt nur als der Gleichstandsbrecher, den eine stabile Sortierung ihr gibt, also ist es ein
anderes Ergebnis als `xs.OrderBy(a).ThenBy(b)`, sobald `b` Gleichstände hat, die `a` brechen würde.
Beide gehen treu hinüber: ein verkettetes `OrderBy` sortiert erst seine Quelle und sortiert das, und
`ThenBy` setzt seinen Schlüssel in denselben Vergleich hinein.

### Eine Hälfte rundet zum GERADEN Nachbarn, wie .NET

`Math.round(32.5)` ist in JavaScript 33 und in .NET 32, das eine Hälfte zum Geraden rundet. Überall,
wo die Laufzeit ein `MathF.Round` spiegelt, verwendet sie die Regel von .NET, also ist ein im Browser
berechneter Wert der Wert, den der Server berechnet hat: das ist es, was die Zeilenhöhe einer
typografischen Skala, und jedes daraus abgeleitete Layout, über die Hydration hinweg identisch hält
statt um einen Bruchteil daneben.

Es ist die Arithmetik von .NET, keine Annäherung an sie. Der Mittelpunkt ist EXAKT:
`Math.Round(0.5015, 3)` ist 0,501, weil `0.5015 * 1000` 501,49999999999994 ist: ein Wert nahe einer
Hälfte ist keine Hälfte. Jeder `MidpointRounding`-Modus wird beachtet, eine Ziffernzahl über 15 (6 für
ein `float`) wirft, wie .NETs es tut, und `MathF.Round(x, digits)` skaliert und teilt in einfacher
Genauigkeit.

### Die LINQ-Fläche ist eine Tabelle, und die numerische BCL eine andere

Die meisten LINQ-Operatoren sind je eine Gestalt (`Where` ist `filter`, `Aggregate` ist `reduce` mit
getauschten Argumenten), also leben sie als Einträge in einer Tabelle, die nach Operator und
Argumentzahl geschlüsselt ist, einmal bewacht, wobei der IR-Schreiber interpunktiert und jeden
zweimal verwendeten Empfänger bindet. Ein Operator, der ÜBERLEGEN muss, behält eine eigene Strategie:
die OrDefault-Familie liest den Elementtyp, `Sum` wählt danach einen Startwert, `Cast` und `OfType`
prüfen Typen, `Contains` wählt zwischen Identitäts- und struktureller Gleichheit. Dieselbe Gestalt
gilt für die numerische BCL, wo die moderne Fläche (`Double.AcosPi` und ihre Familie) eine Tabelle
von Vorlagen ist statt je einer Methode.

Wo diese Tabellen keinen Eintrag haben, ist der Aufruf ein Build-FEHLER, der das Mitglied benennt, nie
eine Vermutung: ein Name, der ohne etwas dahinter ausgegeben wird, ist beim Laden ein
`ReferenceError`, und eine Seite, die nie rendert.

### Ganzzahlen fester Breite setzen sich nach ihrem Typ

Ein C#-`byte` über 255 läuft um; eine JavaScript-Zahl zählt weiter. Der Compiler liest den
ERGEBNIS-Typ jedes `+ - * <<` (und von `++`, `--` und den zusammengesetzten Formen) und setzt den Wert
dort, wo C# es täte: `byte`, `sbyte`, `short`, `ushort` und `uint` laufen IMMER um (`& 0xFF`,
`<< 16 >> 16`, `>>> 0`: gepackte Werte und Hashes bauen darauf, also ist `h *= 16777619` auf einem
`uint` der FNV-Schritt, der es in .NET ist, über `Math.imul`). `int` und `long` laufen genauso um, im Standardkontext wie in
`unchecked` (`a * a` ist 0 für 65536, über `Math.imul`, und ein `long` läuft über `BigInt.asIntN` um),
sodass eine vom Server übernommene Regel, die darauf baut, ein ohne `unchecked` geschriebener Hash
eingeschlossen, im Browser antwortet, was sie dort antwortet (*Seit 0.2.0-preview.72*). Eine Konstante,
die der C#-Compiler gefaltet hat, bleibt wie geschrieben, denn sie passt in den Typ oder der Build ist
gescheitert (CS0220). Ein `checked`-Kontext (der Block, der Ausdruck oder
die projektweite Einstellung, aus dem `IsChecked` des gebundenen Baums gelesen statt aus der Syntax)
wirft einen Überlauf genau dort, wo C# ihn wirft. Ein `float` ist ein Einfaches überall, wo es
ERZEUGT wird, jedes `+ - * /`, jedes Inkrement und jede zusammengesetzte Zuweisung auf ein
`float`-Ziel (ein `float?`-Ziel wird noch nicht gerundet), ein `int` über 2^24 auf seinem Weg
hinein, eine `float`-Konstante, ein vom Server hydrierter Wert, denn RyuJIT rundet jede
Float-Operation, und so antwortet `a*x - b*x` auch im Browser das letzte Bit des Servers. Es druckt
als die kürzeste Dezimalzahl, die als dasselbe Einfache zurückgelesen wird, also ist `0.1f + 0.2f`
auf beiden Seiten "0.3". `char++` schreitet das Zeichen; ein Enum in einer Arithmetik (`day + 1`,
`a.CompareTo(b)`) rechnet auf dem Wert hinter dem Mitgliedsnamen.

Einige .NET-Member prüfen den Überlauf unabhängig vom Kontext, in dem sie aufgerufen werden, und im Browser
ebenso (*Seit 0.2.0-preview.72*). `Enumerable.Sum` über einem `int` oder einem `long` wirft
`OverflowException` bei der Addition, die den Bereich des Typs verlässt, auch innerhalb von `unchecked`, selbst
wenn die folgenden Elemente die Summe zurückbrächten, und die Summe eines Nullable übergeht ein null.
`Math.Abs` und `CopySign` des `MinValue` einer vorzeichenbehafteten Ganzzahl werfen, weil sein Betrag kein Wert
des Typs ist. Eine Summe reeller Zahlen addiert, ohne etwas zu prüfen.

### Implizite Konvertierungen setzt der gebundene Baum

Die Syntax zeigt eine implizite Konvertierung nie (`int i = c` mit einem char, `Twice(c)`, `a[c]`,
`long l = n`), und eine gegen die Syntax geschriebene Regel deckt nur die Gestalten ab, an die ihr
Autor sich erinnerte. Der Compiler liest sie stattdessen aus Roslyns gebundenem Baum: nachdem jeder
Ausdruck übersetzt ist, wird die Konvertierung angewandt, in die der gebundene Baum ihn hüllt
(`ValueFlow`), an jeder Stelle, an der C# sie anwendet: Initialisierer, Argumente, Indizes,
Rückgaben, Vergleiche. Ein zu einer Zahl beförderter char wird seine Codeeinheit (eine Konstante
faltet sich: `'A' + col` ist `65 + col`); ein int, der in ein `long` fließt, wird ein BigInt (`1` →
`1n`, und darum gibt `TimeSpan.FromSeconds(90)` auch `90n` aus: die Überladung von .NET 9 nimmt ein
long). Zwei verglichene chars bleiben Zeichen: JavaScript ordnet Zeichenketten der Länge 1 nach
denselben Codeeinheiten. Eine benutzerdefinierte Konvertierung geht als Aufruf des Statischen
hinüber, das ihr Zwilling trägt, ein eigener Typ einer App als `Money.fromInt(5)`, ein Vokabulartyp
als `IconGlyph.fromIcons('search')` für `Icon(Icons.Search)`, und ein Typ von außerhalb des SDK
(`Index`) gibt sein Primitiv durch. `SizeValue` aus einer Zahl sagt, dass die Zwillinge des
Vokabulars selbst den Operanden nehmen, wie er ist, also bleibt eine Zahl, die der Konstruktion eines
Knotens übergeben wird, `new BoxStyle { Width = 120 }`, ein schlichtes `120`, und der Knoten macht
daraus eine Größe. Überall sonst, in einer lokalen Variablen, einem Parameter, einem
zurückgegebenen Wert oder einer Komponente, die der Compiler transpiliert, `CodeEditor(height: 300)`
darunter, wird die Zahl zu der Größe, die .NET hält, `SizeValue.fromFloat(300)`
(*Seit 0.3.0-preview.2*).
Ein Wert auf seinem Weg in TEXT wird genauso gesetzt: in eine Verkettung geboxt, ein
Zeichenketten-Operand einer solchen, oder ein schlichtes Interpolationsloch, druckt er, wie C# ihn
druckt, ein Null als nichts, ein bool als "True", ein Enum nach seinem Mitgliedsnamen, `s += flag`
eingeschlossen, was keine Syntaxregel sähe.

#### Ein Text, der an einen Null-Text angehängt wird

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="bool AddsText" src="src/eQuantic.UI.Compiler" -->

Ein `+=` auf einen Text, der null ist, beginnt beim leeren Text, wie in .NET, was auch immer das Ziel ist: eine Variable, ein
Feld, eine Eigenschaft, ein Element, ein Wörterbucheintrag, ein `ref`-Parameter, ein Mitglied hinter `?.` oder ein `object`.
Das Ziel wird einmal gelesen und einmal geschrieben:

```csharp
string? line = null;
line += "a";                  // "a"
var parts = new string[2];
parts[0] += 1;                // "1"
```
```js
line = (line ?? '') + 'a';
parts[0] = (parts[0] ?? '') + 1;
```

Ein Ziel, von dem bekannt ist, dass es einen Text hält, behält JavaScripts eigenes `line += 'a'`. Von einem Array-Element
ist das nie bekannt: Ein neues `string[]` hält Nullwerte, wie sein Typ auch annotiert ist, und ein `+` oder ein
Interpolationsloch liest es ebenfalls als nichts. Auch von einem Feld oder einer Eigenschaft vom Typ `string?`, die noch
einmal geschrieben werden können, ist es nicht bekannt, was der Code direkt darüber auch geschrieben hat: Eine andere
Methode kann inzwischen null gesetzt haben, was die Analyse von C# selbst nicht sieht. (#2665)

### Die eigenen Operatoren eines Typs gehen hinüber

JavaScript kann `+` nicht überladen, also trägt ein Record oder Struct, den du mit Operatoren
deklarierst, jeden davon in seinem Zwilling als statische Methode, und jede Stelle, an der der
gebundene Baum einen Operator zeigt, ruft sie auf: `a + b` ist `Money.opAdd(a, b)`, `-m` ist
`Money.opNegate(m)` (das unäre und das binäre `-` werden nach Arität benannt, also stoßen sie nie
zusammen), `m += other` ist `m = Money.opAdd(m, other)`. Die Konvertierungen auch:
`implicit operator Money(int v)` wird `Money.fromInt`, überall aufgerufen, wo C# konvertiert, eine
Deklaration, ein Argument, der Operand eines Zusammengesetzten, und `explicit operator int(Money m)`
wird `Money.toInt`, vom Cast aufgerufen. Nur für Typen in deiner Quelle, und für die Konvertierung
eines Vokabulartyps wie oben: ein Typ von außerhalb des SDK wie `Index` ist auf dieser Seite sein
Primitiv, und seine Operatoren geben den Wert durch.

Auf nullbare Werte angewendet wird jeder gehoben, wie C# ihn hebt: die statische Methode läuft nur
über Werte, und ein fehlender Wert antwortet ohne sie, `==` findet zwei fehlende Werte gleich und einen
fehlenden ungleich jedem Wert, ein Vergleich ist false, und jeder andere Operator null, ein
Zusammengesetzter, ein Schritt, ein unärer Operator und eine Konvertierung zwischen zwei nullbaren
Typen eingeschlossen (`Money? a = null; a + b` ist null). Ein
Operator, der über den nullbaren Werten selbst deklariert ist,
`operator ==(Money? a, Money? b)`, wird aufgerufen, wie er geschrieben ist, ein null eingeschlossen.
Das `==` und das `!=` eines Record Structs, die C# schreibt, und die eines Werts des Vokabulars, eines
`Color?`, vergleichen zwei nullbare Werte nach Wert, sodass zwei gleiche, getrennt gebaute Werte gleich
sind (*Seit 0.2.0-preview.64*). Eine Konvertierung eines
nullbaren Werts in einen Struct über einen Operator, der über dem Wert deklariert ist (`(Money)n` mit
`int? n` und `explicit operator Money(int v)`), wird nicht gehoben: C# liest zuerst den Wert, also
wirft ein leerer Wert `InvalidOperationException`, bevor der Operator läuft, im Browser wie in .NET
(*Seit 0.2.0-preview.64*).

Das ELEMENT eines `foreach` konvertiert genauso, eines auf einmal:
`foreach (long l in ints)` macht aus jedem int ein BigInt, `foreach (int code in chars)` aus jedem
char seine Codeeinheit, `foreach (Money m in ints)` ruft die Konvertierung des Typs auf: die Schleife
bindet ein rohes `$l` und deklariert `l` daraus.
Eine `using`-DEKLARATION (`using var r = …;`) besitzt den Rest ihres Blocks: was folgt, läuft in einem
try, dessen finally `r` freigibt, nachdem ein Rückgabewert genommen ist, wenn der Körper wirft, in
umgekehrter Reihenfolge, wenn mehrere einen Block teilen, und `await using` wartet auf
`disposeAsync`.

### Wörterbücher zählen auf wie die von .NET

Ein Wörterbuch ist die Wörterbuchklasse der Laufzeit, die ihre Einträge nach Platz hält, wie .NETs
`Dictionary` es tut: es zählt in Einfügereihenfolge auf, solange nichts entfernt wird, und ein nach
einer Entfernung hinzugefügter Eintrag nimmt den Platz des entfernten, der letzte freigegebene
zuerst. `foreach` über eines (und `new List<KeyValuePair<,>>(dict)`, das es ausbreitet) liefert
Paare, die sich als `[key, value]` dekonstruieren UND `.key`/`.value` antworten (beide
Verbrauchsgestalten von C#), jeden Schlüssel in seinem eigenen Typ, sodass das nächste `key + 1`
addiert. Ein sortiertes Wörterbuch liefert dieselben Paare, in Schlüsselreihenfolge. *Seit
0.2.0-preview.60*.

### Generische Elementannotationen weichen der Inferenz

`new List<KeyValuePair<int,float>>(…)` kann sein `let` nicht mit dem nackten C#-Namen annotieren
(`KeyValuePair[]` benennt in TS nichts); generische Elemente lassen die Annotation der Inferenz.

### Statics initialisieren sich als TYP, beim ersten Gebrauch

C# initialisiert die Statics eines Typs zusammen: jedes beginnt bei seiner Null, dann laufen die
Initialisierer in Deklarationsreihenfolge, dann der statische Konstruktor, einmal, beim ersten
Gebrauch. Ein Typ, dessen Statics einander beobachten können (ein Initialisierer, der keine Konstante
ist, oder ein statischer Konstruktor), hält sie alle in einem `$slots`-Objekt, das `$init()` beim
ersten Lesen oder Schreiben eines von ihnen baut, und jedes Static ist ein Accessor-Paar über seinem
Platz, sodass `static int A = B + 1;` über `static int B = 2;` die Null von B liest und 1 antwortet,
wie .NET es tut, und zwei Typen, deren Statics einander lesen, die Null sehen, die .NET sieht.
Derselbe Mechanismus dient einem Record, einem Struct, einer Klasse, einer statischen Klasse und
einer Komponente. Da er faul ist, übersteht er auch die Import-Zyklen der gemeinsamen Bibliothek (ihre
Module importieren einander, Datei für Datei und über den Aggregator der Laufzeit, und welches zuerst lädt, sieht die Klasse des anderen als
`undefined`). Ein Typ, dessen
Initialisierer Konstanten sind, behält schlichte Felder, jedes als der WERT geschrieben, zu dem C# es
faltet (`static readonly int Max = Default * 2;` über `const int Default = 50;` ist `100`, nie der
Ausdruck, der `Default` läse, bevor seine Deklaration es definiert), und ein Static, dessen Null einen
Zwilling baut, wird auch beim ersten Gebrauch gebaut, nie während sein Modul ausgewertet wird. Ein
Typ, der einen statischen Konstruktor deklariert, startet die Initialisierung außerdem zuerst in
seinem Instanzkonstruktor und in jeder statischen Methode, jedem statischen Accessor und Operator, da
C# diesen Konstruktor vor der ersten Instanz und dem ersten Gebrauch jedes statischen Mitglieds
ausführt. Die Statics initialisieren sich in Deklarationsreihenfolge über Felder, Eigenschaften und
feldartige Ereignisse hinweg; `$slots` existiert, bevor irgendetwas läuft, sodass ein
wiedereintretendes Lesen die Null sieht, die C# sieht; der Körper des statischen Konstruktors läuft
nach den Initialisierern in einer eigenen Funktion, sodass ein `return` darin ihn allein beendet; und
ein Fehlschlag wird behalten, und jeder Gebrauch des Typs wirft dann eine
TypeInitializationException, deren innere Ausnahme die ursprüngliche ist, wie .NET es tut. *Seit
0.2.0-preview.61*.

Eine statische generische Klasse hält einen Satz Statics pro geschlossenem Typ, wie C#: `Cache<int>` und
`Cache<string>` haben ihre eigenen Felder, und jeder führt seine Initialisierer und seinen statischen
Konstruktor beim eigenen ersten Gebrauch aus. Der Zwilling ist eine einzige Klasse für jedes Typargument,
also ist jeder geschlossene Typ ein Objekt, das beim ersten Gebrauch aus der Klasse angelegt wird
(`$eq.statics(Cache, 'int')`), und die statischen Mitglieder der Klasse, darauf erreicht, lesen ihre
Statics über `this`. Der Zwilling deklariert keine Typparameter, die TypeScript einem statischen Mitglied zu
lesen verbietet, und nennt sie `any`. Ein Typargument, das erst zur Laufzeit bekannt ist (`Cache<U>` in
generischem Code), nennt keinen geschlossenen Typ und wird abgelehnt (EQ2018). *Seit 0.2.0-preview.73*.

### Ein Static ist eines, welche Klasse es auch benennt

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class StaticsAClassHides" src="src/eQuantic.UI.Compiler" -->

C# findet das Static einer Basisklasse über den Namen einer abgeleiteten, und es gibt nur eines: bei
`class Kid : Bag` zählt `Kid.Count++` in `Bag.Count`. Eine Klasse oder ein Record, von dem man ableiten
kann, hält seine Statics deshalb in `$slots`, jedes ein Accessor-Paar, das der abgeleitete Zwilling zum
Schreiben und nicht nur zum Lesen erbt, sobald C# eines davon über einen anderen Namen schreiben kann: ein
Feld, das nicht `readonly` ist, eine Eigenschaft mit Setter oder mit einem Wert, den ihre Accessoren
hüten, ein feldartiges Ereignis. Die Initialisierer dürfen alle Konstanten sein. Eine versiegelte oder
statische Klasse, ein Struct und ein Static, das nur die Initialisierung schreibt, behalten ihre
schlichten Felder.

Ein Static, das die abgeleitete Klasse mit `new` neu deklariert, ist ihr eigenes, und sein Wert liegt von
Anfang an auf dieser Klasse. Jede JavaScript-Klasse hat schon ein `name` und ein `length`, also reicht der
Zwilling jeder abgeleiteten Klasse das Static der Basis namens `Name` oder `Length` weiter. Eine generische
Klasse, die nicht statisch ist, hat einen Zwilling für alle ihre geschlossenen Typen, deren Statics .NET
getrennt hält, also bleibt ein Schreiben über den Namen einer abgeleiteten Klasse auf dieser Klasse.

### Was eine Typ-ANNOTATION benennen darf

Das ausgegebene `.ts` wird typgeprüft (das ist die zweite der beiden Schichten), also darf eine
Signatur nie einen Namen einführen, den das Modul nicht auflösen kann:

| C# | TypeScript |
|---|---|
| ein Enum | `string`, da seine Laufzeitdarstellung der Mitgliedsname ist |
| eine Schnittstelle ohne ausgegebenen Zwilling | `any` |
| `IReadOnlyList<(char, char)>` | `[string, string][]` |
| `Action<T>?` | `((t: T) => void) \| null`, geklammert, sonst bindet die Union an die Rückgabe |
| `char` | `string` |
| ein Name, den nichts überprüfen kann | `any`, denn ein falscher Typ ist schlimmer als ein offener |

Records tragen dieselben Regeln, dazu ihre statischen Felder und ihre berechneten Eigenschaften (ein
Record ist ein Wert mit VERHALTEN, nicht nur seine Positionsmitglieder).

### Die Bibliothek IST ihr Verzeichnis

Sowohl die transpilierte Menge als auch das Manifest ihrer Module (`modules.generated.json`) werden aus dem Quellverzeichnis
erzeugt, nie aus einer handgepflegten Liste, also kann die eingebettete Bibliothek nie von dem Code
abweichen, aus dem sie gebaut ist.

## 📝 Beispiel einer Umwandlung

**C#-Quelle:**

```csharp
private void Increment() {
    Count++;
    if (Count > 10) Console.WriteLine("Max reached");
}
```

**TypeScript-Ausgabe:**

```typescript
increment() {
    this.count++;
    if (this.count > 10) console.log("Max reached");
}
```

## 🎯 Beispiele für fortgeschrittene Funktionen

### Operationen mit Enums

**C#-Quelle:**
```csharp
public enum OrderStatus { Pending, Processing, Shipped, Delivered }

private void HandleStatusChange(string input)
{
    // Parse enum from string (case-insensitive)
    if (Enum.TryParse<OrderStatus>(input, ignoreCase: true, out var status))
    {
        Console.WriteLine($"Status changed to: {status}");
    }

    // Get all enum values for dropdown
    var allStatuses = Enum.GetValues<OrderStatus>();
    foreach (var s in allStatuses)
    {
        Console.WriteLine($"Available status: {s}");
    }

    // Validate enum value
    if (Enum.IsDefined(typeof(OrderStatus), "Shipped"))
    {
        Console.WriteLine("Valid status");
    }
}
```

**TypeScript-Ausgabe** (`shape` steht für die Gestalt des Enums, die eqc an jedem Aufruf schreibt:
`{ names: ['Pending', 'Processing', 'Shipped', 'Delivered'], keys: ['pending', 'processing', 'shipped', 'delivered'], values: [0, 1, 2, 3], flags: false, digits: 8 }`):
```typescript
handleStatusChange(input: string) {
    let status: any;
    // Parse with TryParse: the enum's default when it fails, as .NET leaves it
    if (((status = $eq.enums.tryParse(input, shape, true)) !== undefined || ((status = $eq.enums.zero(shape)), false))) {
        console.log(`Status changed to: ${$eq.enums.text(status, shape)}`);
    }

    // Get all values, in the order of the values
    let allStatuses = $eq.enums.values(shape);
    for (const s of allStatuses) {
        console.log(`Available status: ${$eq.enums.text(s, shape)}`);
    }

    // Validate a declared name
    if ($eq.enums.isDefined('Shipped', shape, 'name')) {
        console.log('Valid status');
    }
}
```

### Operationen mit Wörterbüchern

**C#-Quelle:**
```csharp
private Dictionary<string, int> _settings = new();

private void ManageSettings()
{
    // Add entries
    _settings.Add("timeout", 5000);
    _settings.Add("retries", 3);

    // Check existence
    if (_settings.ContainsKey("timeout"))
    {
        var timeout = _settings["timeout"];
        Console.WriteLine($"Timeout: {timeout}");
    }

    // Safe retrieval
    if (_settings.TryGetValue("maxItems", out var max))
    {
        Console.WriteLine($"Max: {max}");
    }

    // Iterate keys
    foreach (var key in _settings.Keys)
    {
        Console.WriteLine($"{key} = {_settings[key]}");
    }

    // Clear all
    _settings.Clear();
}
```

**TypeScript-Ausgabe:**
```typescript
constructor() {
    this._settings = $eq.collections.dictionary();
}

declare _settings: any;

manageSettings() {
    let max: any;
    this._settings.add('timeout', 5000);
    this._settings.add('retries', 3);
    if (this._settings.has('timeout')) {
        let timeout = $eq.mapGet(this._settings, 'timeout');
        console.log(`Timeout: ${timeout}`);
    }
    if ((($0: any) => ($0.has('maxItems') ? ((max = $0.get('maxItems')), true) : ((max = 0), false)))(this._settings)) {
        console.log(`Max: ${max}`);
    }
    for (const key of this._settings.keys()) {
        console.log(`${key ?? ''} = ${$eq.mapGet(this._settings, key)}`);
    }
    this._settings.clear();
}
```

### LINQ-Mengenoperationen

**C#-Quelle:**
```csharp
private void ProcessCollections()
{
    var list1 = new[] { 1, 2, 3, 4 };
    var list2 = new[] { 3, 4, 5, 6 };

    // Concatenate two lists
    var combined = list1.Concat(list2);
    // Result: [1, 2, 3, 4, 3, 4, 5, 6]

    // Union - unique elements from both
    var union = list1.Union(list2);
    // Result: [1, 2, 3, 4, 5, 6]

    // Intersect - common elements
    var common = list1.Intersect(list2);
    // Result: [3, 4]

    // Except - elements in list1 but not in list2
    var difference = list1.Except(list2);
    // Result: [1, 2]

    // Complex filtering with set operations
    var activeUsers = GetActiveUsers();
    var premiumUsers = GetPremiumUsers();

    // Users that are both active AND premium
    var activePremium = activeUsers.Intersect(premiumUsers);

    // Users that are active but NOT premium
    var activeFree = activeUsers.Except(premiumUsers);
}
```

**TypeScript-Ausgabe:**
```typescript
processCollections() {
    const list1 = [1, 2, 3, 4];
    const list2 = [3, 4, 5, 6];

    // Concatenate
    const combined = [...list1, ...list2];

    // Union (with Set to remove duplicates)
    const union = [...new Set([...list1, ...list2])];

    // Intersect (common elements)
    const common = [...new Set(list1)].filter(x => list2.includes(x));

    // Except (difference)
    const difference = [...new Set(list1)].filter(x => !list2.includes(x));

    // Complex filtering
    const activeUsers = this.getActiveUsers();
    const premiumUsers = this.getPremiumUsers();

    const activePremium = [...new Set(activeUsers)].filter(x => premiumUsers.includes(x));
    const activeFree = [...new Set(activeUsers)].filter(x => !premiumUsers.includes(x));
}
```

### Statische Methoden von Array

**C#-Quelle:**
```csharp
private void ProcessArrayOperations()
{
    var numbers = new[] { 5, 2, 8, 1, 9 };
    var items = new[] { "apple", "banana", "cherry" };

    // Sort array in place
    Array.Sort(numbers);
    // Result: [1, 2, 5, 8, 9]

    // Sort with custom comparison
    Array.Sort(items, (a, b) => b.Length - a.Length);
    // Result: ["banana", "cherry", "apple"]

    // Reverse array
    Array.Reverse(numbers);
    // Result: [9, 8, 5, 2, 1]

    // Find operations
    var firstEven = Array.Find(numbers, n => n % 2 == 0);
    var firstEvenIndex = Array.FindIndex(numbers, n => n % 2 == 0);
    var allEvens = Array.FindAll(numbers, n => n % 2 == 0);

    // Search operations
    var index = Array.IndexOf(numbers, 5);
    var lastIndex = Array.LastIndexOf(numbers, 5);

    // Check operations
    var hasEven = Array.Exists(numbers, n => n % 2 == 0);
    var allPositive = Array.TrueForAll(numbers, n => n > 0);

    // Clear and resize
    Array.Clear(numbers);
    Array.Resize(ref items, 5);  // Expand to 5 elements
}
```

**TypeScript-Ausgabe:**
```typescript
processArrayOperations() {
    const numbers = [5, 2, 8, 1, 9];
    const items = ["apple", "banana", "cherry"];

    // Sort
    $eq.collections.arraySort(numbers, $eq.collections.order('value', 'comparable'));

    // Sort with comparison
    $eq.collections.arraySortBy(items, (a, b) => b.length - a.length | 0, 'System.Comparison`1[System.String]');

    // Reverse
    $eq.collections.arrayReverse(numbers);

    // Find operations
    const firstEven = $eq.collections.arrayFind(numbers, n => n % 2 === 0, 0);
    const firstEvenIndex = $eq.collections.arrayFindIndex(numbers, n => n % 2 === 0);
    const allEvens = numbers.filter(n => n % 2 === 0);

    // Search operations
    const index = $eq.collections.arrayIndexOf(numbers, 5);
    const lastIndex = $eq.collections.arrayLastIndexOf(numbers, 5);

    // Check operations
    const hasEven = numbers.some(n => n % 2 === 0);
    const allPositive = numbers.every(n => n > 0);

    // Clear and resize
    numbers.splice(0);
    items.length = 5;
}
```

### LINQ-Typfilterung (Cast und OfType)

**C#-Quelle:**

```csharp
private void FilterByType()
{
    // Mixed type collection
    object[] mixed = new object[] { 1, "hello", 2, "world", 3.14, true };

    // Cast<T>() - assumes all elements are of type T (passthrough in JS)
    var assumedStrings = mixed.Cast<string>();

    // OfType<T>() - filters to only elements of type T
    var onlyStrings = mixed.OfType<string>();
    // Result: ["hello", "world"]

    var onlyNumbers = mixed.OfType<int>();
    // Result: [1, 2]

    // Works with custom classes too
    var shapes = new object[] { new Circle(), new Square(), new Circle() };
    var circles = shapes.OfType<Circle>();
    // Result: [Circle, Circle]

    // Primitive type filtering
    var primitives = new object[] { 1, "text", 2.5, true, null };
    var strings = primitives.OfType<string>();  // ["text"]
    var numbers = primitives.OfType<double>();  // [1, 2.5]
    var booleans = primitives.OfType<bool>();   // [true]
}
```

**TypeScript-Ausgabe:**
```typescript
filterByType() {
    // Mixed type collection
    const mixed = [1, "hello", 2, "world", 3.14, true];

    // Cast - passthrough (JS is dynamically typed)
    const assumedStrings = mixed;

    // OfType - filter by typeof for primitives
    const onlyStrings = mixed.filter(x => typeof x === 'string');
    // Result: ["hello", "world"]

    const onlyNumbers = mixed.filter(x => typeof x === 'number');
    // Result: [1, 2, 3.14]

    // OfType - filter by instanceof for objects
    const shapes = [new Circle(), new Square(), new Circle()];
    const circles = shapes.filter(x => x instanceof Circle);
    // Result: [Circle, Circle]

    // Primitive filtering
    const primitives = [1, "text", 2.5, true, null];
    const strings = primitives.filter(x => typeof x === 'string');  // ["text"]
    const numbers = primitives.filter(x => typeof x === 'number');  // [1, 2.5]
    const booleans = primitives.filter(x => typeof x === 'boolean'); // [true]
}
```

#### `OfType<T>()` fragt, was `is T` fragt

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="TypeCheck(ExpressionSyntax typeSyntax, ITypeSymbol? input" src="src/eQuantic.UI.Compiler" -->

`OfType<T>()` behält die Elemente, die `x is T` akzeptiert, über denselben Typtest, was auch immer `T` ist: ein `long`,
ein `decimal`, ein `char`, ein Enum, eine Ausnahme, ein Interface oder ein Nullable-Typ. `Cast<T>()` liest jedes Element
so, wie es der Cast `(T)(object)x` liest, und lehnt es mit einer `InvalidCastException` ab, wo dieser Cast es ablehnt.
Beide laufen, wenn die Abfrage durchlaufen wird, ein Element nach dem anderen.

```csharp
public enum Tone { Warm, Cool }

private void ReadByType()
{
    object[] mixed = { 1L, 2, "x", Tone.Cool, new InvalidOperationException("late") };

    var longs = mixed.OfType<long>().ToList();                      // 1
    var tones = mixed.OfType<Tone>().ToList();                      // Cool
    var late = mixed.OfType<InvalidOperationException>().ToList();  // the exception
    var numbers = Enum.GetValues<Tone>().Cast<int>().ToList();      // 0, 1
}
```

```typescript
const longs = $eq.linq.toArray($eq.query.where(mixed, ($x) => typeof $x === 'bigint'));
```

Ein `int` und ein `double` mit demselben ganzzahligen Wert sind im Browser eine einzige Zahl. Über einem `object[]`, das
beide enthält, behält `OfType<double>()` deshalb auch die Ints, wie `is double`. Über einer `List<int>` ist das Ergebnis
leer, weil die Liste sagt, was sie enthält. `OfType` eines Enums oder eines `float` über einer Sequenz ohne Elementtyp
wie `IEnumerable` oder `Array` ist ein Build-Fehler (EQ1004): Verwenden Sie eine typisierte, etwa
`Enum.GetValues<Tone>()`. Ebenso ist `OfType` eines Typs, für den der Browser keinen Test hat, etwa eines `Guid` oder eines
Delegaten, über einem `object[]` ein Build-Fehler.

Ein Array von Ganzzahlen wird so gelesen, wie .NET es liest: `new[] { 1, 0 }.OfType<Tone>()` ergibt `Cool` und `Warm`, und
`OfType<uint>()` ergibt die Zahlen als uint, während dasselbe über einer `List<int>` leer ist. Ein `IEnumerable<int>` kann
beides sein, deshalb ist dieser Aufruf darüber ein Build-Fehler, ebenso wie die Frage nach den `uint[]` oder den
`IEnumerable<uint>` einer `List<int[]>`. Ein als `object` gehaltenes Werttupel ist wie eine Liste ein JavaScript-Array, also
nehmen `OfType<List<int>>()` und `is List<int>` es ebenfalls an, und auch eine Liste jedes anderen Typs.

Kein Array im Browser sagt, was es enthält, deshalb wird ein Typtest auf ein Array dort beantwortet, wo der Typ des Werts es
sagt: `numbers is int[]` lässt sich über einem `IEnumerable<int>` bauen, und über einem `object` ist es ein Build-Fehler (EQ2004).

### Moderne C#-Operatoren

**C#-Quelle:**

```csharp
private void DemonstrateModernOperators()
{
    // Null-coalescing assignment (??=)
    string? cachedData = null;
    cachedData ??= LoadDataFromDatabase();  // Only loads if null
    cachedData ??= "Default";               // Won't execute, already assigned

    // Property null-coalescing assignment
    user.Settings ??= new Settings();       // Only creates settings if missing

    // nameof operator (useful for property binding, validation)
    var propertyName = nameof(user.Email);
    Console.WriteLine($"Validating {propertyName}");  // "Validating Email"

    var methodName = nameof(ProcessOrder);
    LogAction(methodName);  // "ProcessOrder"

    // default keyword - type-safe default values
    int count = default(int);           // 0
    string? text = default(string);     // null
    bool flag = default(bool);          // false
    DateTime date = default(DateTime);  // 1/1/0001 12:00:00 AM

    // default literal (contextual)
    int number = default;               // 0 (inferred from type)
    ProcessData(default);               // passes default value for parameter type
}

private void ProcessData(int value = default)
{
    // value defaults to 0 if not provided
}
```

**TypeScript-Ausgabe:**
```typescript
demonstrateModernOperators() {
    // Null-coalescing assignment
    let cachedData = null;
    cachedData ?? (cachedData = this.loadDataFromDatabase());
    cachedData ?? (cachedData = 'Default');

    // Property assignment
    this.user.settings ?? (this.user.settings = new Settings());

    // nameof operator
    const propertyName = 'Email';
    console.log(`Validating ${propertyName}`);

    const methodName = 'ProcessOrder';
    this.logAction(methodName);

    // default keyword
    let count = 0;
    let text = null;
    let flag = false;
    let date = $eq.time.dateTime.minValue();

    // default literal
    let number = 0;
    this.processData(0);
}

processData(value = 0) {
    // value defaults to 0
}
```

### Zeichenketten-Methoden, weitere Beispiele

**C#-Quelle:**

```csharp
private void StringManipulation()
{
    var text = "  Hello World  ";

    // Trimming
    var trimmed = text.Trim();              // "Hello World"
    var leftTrim = text.TrimStart();        // "Hello World  "
    var rightTrim = text.TrimEnd();         // "  Hello World"

    // Case conversion
    var upper = text.ToUpper();             // "  HELLO WORLD  "
    var lower = text.ToLower();             // "  hello world  "
    var upperInv = text.ToUpperInvariant(); // "  HELLO WORLD  "
    var lowerInv = text.ToLowerInvariant(); // "  hello world  "

    // Chaining methods
    var clean = text.Trim().ToLower().Replace("world", "everyone");
    // Result: "hello everyone"
}
```

**TypeScript-Ausgabe:**

```typescript
stringManipulation() {
    const text = "  Hello World  ";

    // Trimming
    const trimmed = $eq.text.trim(text);
    const leftTrim = $eq.text.trimStart(text);
    const rightTrim = $eq.text.trimEnd(text);

    // Case conversion
    const upper = text.toUpperCase();
    const lower = text.toLowerCase();
    const upperInv = text.toUpperCase();
    const lowerInv = text.toLowerCase();

    // Chaining
    const clean = $eq.text.trim(text).toLowerCase().replaceAll("world", "everyone");
}
```

Das Trimmen geht über die Laufzeit, weil JavaScripts `trim` eine andere Menge ist als .NETs: es lässt U+0085 NEXT LINE stehen, das .NET trimmt, und nimmt U+FEFF, das .NET behält. `char.IsWhiteSpace`, `string.IsNullOrWhiteSpace` und ein nacktes `Split()` lesen dieselbe Liste, also wird ein Text auf beiden Seiten gleich getrimmt, geteilt und tokenisiert (*Seit 0.2.0-preview.58*).
