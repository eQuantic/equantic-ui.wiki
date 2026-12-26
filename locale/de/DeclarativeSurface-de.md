# Die deklarative Oberfläche (schreiben ohne `new`)

> 🌐 Diese Seite auf: [English](DeclarativeSurface) · [Português](DeclarativeSurface-pt-BR) · [Español](DeclarativeSurface-es) · [Français](DeclarativeSurface-fr) · **Deutsch**

Ein Bildschirm besteht aus gewöhnlichen C#-Ausdrücken: keine Markup-Sprache, keine
Builder-Zeremonie und kein `new`:

```csharp
public override VisualNode Build(ComponentContext context) =>
    Column(gap: Space.S4, children: [
        Text($"Count: {_count}", TypeRole.Display, context.Theme.TextPrimary),
        Row(gap: Space.S3, children: [
            Button("Up", onPressed: () => SetState(() => _count++)),
            Button("Reset", Variant.Outline, onPressed: () => SetState(() => _count = 0)),
        ]),
    ]);
```

Jeder Name dort ist eine **Factory-Methode**, benannt genau wie der Typ, den sie zurückgibt. Es gibt
keinen Import zu schreiben: Das SDK bringt die Oberfläche des Frameworks in jeder Datei Ihres
Projekts in Reichweite, und Ihre eigenen Komponenten treten ihr automatisch bei (siehe unten).

Weil Styles typisierte Werte sind und keine CSS-Strings, prüft der Compiler die ganze
Benutzeroberfläche, Layout und Styling eingeschlossen, und dieselbe Klasse rendert im Web und nativ
über [Photon](Photon-de).

## Der Kontrakt

- Eine Factory ist **genau wie ihr Typ benannt**. `Column`, `Text`, `Button`.
- Sie **spiegelt einen Konstruktor Parameter für Parameter** (gleiche Namen, gleiche Reihenfolge,
  gleiche Standardwerte), sodass benannte Argumente unverändert zwischen `new X(…)` und `X(…)`
  übertragen werden.
- Nach den gespiegelten Parametern darf eine Factory einen optionalen **semantischen Schwanz**
  nehmen: Parameter, die je einer öffentlichen *init-only*-Eigenschaft des Knotens entsprechen
  (gleicher Name, gleicher Typ) und über einen Objektinitialisierer angewandt werden. So sagt ein
  deklarativer Bildschirm, was Konstruktoren absichtlich nicht mitführen:
  `Slider(value, onChanged, min:, max:, step:, label:)` und `LiveRegion(child, urgency:, label:)`.
- Eine Einstellung wandert aus dem Schwanz in den **Konstruktor**, den die Fabrik dann spiegelt (#2122): `TextEntry(value, onChanged, label:, placeholder:, disabled:, obscure:, description:, invalid:, onSubmit:, onFocusChanged:, kind:, formatter:, role:, autofocus:, selectOnFocus:, lines:)` nimmt so jede Einstellung eines Textfelds, und `Pressable(child, onPressed, label:, selected:, disabled:, expanded:, role:, canRequestFocus:, mixed:, treePlace:)` und `Link(destination, child, label:, current:, opensBeside:, keepsPosition:)` nehmen jede ihrer eigenen. Ein Initialisierer, der eine setzt, kompiliert nicht mehr.
- Container-Knoten nehmen einen abschließenden **`children`**-Parameter, geschrieben als
  Collection-Ausdruck.
- **Es gibt keine Überladungen.** Die Oberfläche transpiliert zu einem JavaScript-Zwilling, und
  JS-Methoden können nicht überladen, also hat jeder Typ EINE kanonische Factory.

### Jede Fabrik nimmt einen Schlüssel

*Seit **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="string? key = null, VisualNode[]? children = null" src="src/eQuantic.UI.Components" -->

Der Schlüssel eines Knotens ist seine Identität unter seinen Geschwistern, und jede Fabrik nimmt ihn als ihren
letzten Schwanzparameter, vor den `children` eines Containers: die des SDK und die, die der Generator für Ihre eigenen
Komponenten schreibt. Eine Liste mit dem Schlüssel dessen, was sie zeigt, behält das Element jedes Eintrags, wenn ein
Neuaufbau Einträge einfügt, entfernt oder umordnet, im Web und auf Photon, mit dem Fokus, der Scrollposition und dem
Zustand, den das Element hielt.

```csharp
Column(children: [.. orders.Select(order =>
    Pressable(Text(order.Title), () => Open(order), label: order.Title, key: order.Id))])
```

Ohne Schlüssel bleibt jedes Element an seinem Platz und nimmt den Eintrag, der jetzt dort steht. Eine Komponente,
deren Konstruktor einen eigenen `key` nimmt, behält ihn als den, den ihre Fabrik spiegelt. (#2500)

### Layout sind Parameter, kein Initialisierer

*Seit **0.2.0-preview.13***  <!-- eq:since 0.2.0-preview.13 symbol="public Row(float gap = 0, MainAlign main" -->

```csharp
Row(gap: Space.S3, main: MainAlign.SpaceBetween, cross: CrossAlign.Start, children: [ … ])
Column(gap: Space.S2, wrap: true, runGap: Space.S4, children: [ … ])
Text("42", TypeRole.Display, align: TextAlignment.Center, tabular: true)
```

### Semantik sind auch Parameter

*Seit **0.2.0-preview.45***  <!-- eq:since 0.2.0-preview.45 symbol="bool? selected = null, bool disabled = false" -->

Ein Button nur mit Icon, den VoiceOver benennen kann, ein Navigationseintrag, der SAGT, dass er
ausgewählt ist, der Link auf die Seite, auf der die Leserin ist: alles erreichbar, ohne die
Factory-Form zu verlassen:

```csharp
Pressable(Icon(Icons.Search), onPressed: Search, label: "Search", selected: true)
Link("/inbox", Icon(Icons.Mail), label: "Inbox", current: true)
TextEntry(_password, OnPassword, label: "Password", obscure: true)
```

#### Ein Druck, der den Fokus lässt, wo er war

*Seit **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="PressableRole role = PressableRole.Button, bool canRequestFocus = true" src="src/eQuantic.UI.Components" -->

Ein Control, das gedrückt wird, während die Tastatur bleibt, wo sie ist, der Button einer
Formatierungsleiste neben dem Text, den er formatiert, oder eine Reihe Vorschläge unter einem Feld,
sagt das mit `canRequestFocus: false`: Der Druck läuft, und der Fokus bleibt, wo er war.

```csharp
Pressable(Icon(Icons.Check), onPressed: Apply, label: "Apply", canRequestFocus: false)
```

### Layout sind auch Parameter

*Seit **0.2.0-preview.46***  <!-- eq:since 0.2.0-preview.46 symbol="SizeValue width = default, SizeValue height = default," src="src/eQuantic.UI.Components" -->

Ein Container, der sein Elternteil füllt (das häufigste Layout überhaupt), braucht ebenfalls kein `new`:
`Column`, `Row`, `Grid`, `Stack`, `ScrollView` und `ListView` nehmen `width` und `height` vor
`children` (ein `SizeValue`; sie auszulassen heißt Hug, genau das, was ein Initialisierer ohne sie
bedeutet), und `Pressable` nimmt seine zusammengesetzte `role`.

```csharp
Row(gap: Space.S2, width: SizeValue.Fill, children: [ … ])
Column(height: SizeValue.Fill, children: [ ScrollView(list, height: SizeValue.Fill) ])
Pressable(Text("Overview"), Select, selected: true, role: PressableRole.Radio)
```

### Und die Einstellungs-Controls

*Seit **0.2.0-preview.46***  <!-- eq:since 0.2.0-preview.46 symbol="new Switch(on, onChanged) { Label = label, Disabled = disabled }" src="src/eQuantic.UI.Components" -->

Drei weitere, nach derselben Regel. Ein `Switch` kündigt sich an und wird untätig, während ein
Stapel angewandt wird; eine `Checkbox` wird ebenfalls untätig; und `SegmentedControl` hat eine eigene
Factory, also wird eine Tab-Leiste ohne `new` geschrieben.

```csharp
Switch(on: item.Enabled, onChanged: Toggle, label: item.Name, disabled: applying)
Checkbox(includeSystem, onChanged: Flip, title: "Include system files", disabled: scanning)
SegmentedControl(["Apps", "Login items"], selected, onChanged: Pick, stretch: false)
```

Eine Liste von Schaltern ohne Namen ist für assistive Technik eine Liste identischer Controls, und
darum ist `label` der erste von ihnen.

### Ein Link braucht einen Ort zum Ankommen

*Seit **0.2.0-preview.46***  <!-- eq:since 0.2.0-preview.46 symbol="public string? Bookmark" src="src/eQuantic.UI.Primitives" -->

`Bookmark` benennt eine Stelle in einem Bildschirm, die ein Link erreichen kann:
`Link("#features", …)` kommt an dem Knoten an, der `Bookmark = "features"` sagt.

```csharp
new Box(SectionStyle, Column(children: [ … ])) { Bookmark = "features" }
```

Es ist absichtlich **nicht** `Key`, und die Verwechslung kostete eine Website ihre ganze
Landing-Navigation plus die "Auf dieser Seite"-Schiene ihrer Docs: Ein Key ist Reconciler-Identität,
eindeutig nur unter GESCHWISTERN, und in einer Liste ist er typischerweise "1", "2", "3", und das
auf einen bildschirmweiten Namen zu projizieren kollidiert bei der ersten wiederholten Liste. Ein
Knoten kann beides tragen.

Nichts validiert den Wert über die Leerheit hinaus, mit Absicht: Bookmarks werden häufig GENERIERT
(eine Docs-Schiene bildet Slugs aus den Überschriften, die sie findet), und ein Duplikat zur
Build-Zeit abzulehnen würde eine Seite scheitern lassen, weil die Quelle, die sie rendert, eine
wiederholte Überschrift bekam.

Im Web wird es zur `id` des Elements, und der Realisierer gibt ihm **Platz zum Landen**: Ein Browser
scrollt ein Ziel ganz nach oben, also käme es unter einem klebenden Header verdeckt an. Der Versatz
wird aus dem Klebenden gemessen, das die Anwendung schon deklariert hat, nie aus einer Zahl, die in
der Seite wiederholt wird: Eine Website hat eine 60dp-Navigation auf ihrer Landing und eine
56dp-Topbar in ihren Docs und nennt keine von beiden. Auf Photon ist es heute untätig: Ein Bookmark
ist ein Ort, zu dem gescrollt wird, und programmatisches Scrollen liegt noch voraus.

### Was sonst noch ein Parameter ist, und was nicht

`Stack` nimmt zwei Knöpfe vor `children`, also wird sein children benannt,
`Stack(Alignment.Center, children: [ … ])`, wie das jedes anderen Containers.

`Row` und `Column` nehmen `main`, `cross`, `wrap`, `runGap` und `padding`; `Text` nimmt `align`,
`mono`, `tabular` und `styleOverride`. Es sind Parameter, keine init-only-Eigenschaften, weil eine
Eigenschaft zu setzen einen Objektinitialisierer heißt, was `new` heißt, und `new` ist genau das, was
diese Oberfläche entfernt: Eine Reihe, die ihren Inhalt zentriert, bleibt in der Oberfläche.

Breite, Höhe, Hintergrund und Eckenradius sind absichtlich **keine** Parameter an einem Flex: Ein
Flex, das sie trägt, ist eine `Box`, die ein Flex umhüllt, und die Eigenschaften sagen das schon.

`styleOverride` an `Text` ist der Ausweg aus einer geschlossenen Typskala. Die Stufen sind die
richtige Voreinstellung, und ein Design, das überall über sie hinausgreift, hat aufgehört, eine Skala
zu haben, aber eine geschlossene Skala ohne Ausweg wird umgangen, indem ein rohes `HtmlElement`
geschachtelt wird, was schlimmer ist, weil es nur auf einem Ziel funktioniert.

`children` steht am Ende (der Container-Kontrakt), die Knöpfe sitzen also zwischen ihm und `gap`, und
ein Aufruf, der `gap` nach Position übergibt, benennt sein children: `Column(Space.S3, children: [ … ])`.

Seltenere `init`-Eigenschaften behalten die Form Konstruktor + Initialisierer; die Factories sind
Zucker über denselben Typen, nie eine zweite API:

```csharp
Box(new BoxStyle { Padding = EdgeInsets.All(Space.S4), Background = theme.Surface },
    Text("Still the same Box", TypeRole.BodyM))
```

Wert-Records (`GridTrack`, `DialogAction`, `NavItem`) haben absichtlich **keine** Factories: Sie sind
Daten, und ein zielgetyptes `new(…)` liest sich schon gut.

## Ihre eigenen Komponenten treten ihr bei

Definieren Sie eine Komponente; der Build generiert ihre Factory. Nichts zu registrieren, nichts zu
importieren:

```csharp
// Components/StatTile.cs
public sealed class StatTile : StatelessComponent
{
    public StatTile(string label, string value) { Label = label; Value = value; }
    public string Label { get; init; }
    public string Value { get; init; }
    public override VisualNode Build(ComponentContext context) => /* … */;
}
```

```csharp
// Pages/HomePage.cs, kein using, kein new
Row(gap: Space.S3, children: [
    StatTile("Count", $"{_count}"),
    StatTile("Doubled", $"{_count * 2}"),
])
```

Ein Source-Generator liest die Kompilierung, findet die Komponenten und schreibt eine statische
Klasse `AppUI` plus das `global using static`, das sie in Reichweite bringt. Er bleibt im Takt mit
Ihren Komponenten, weil er aus ihnen generiert wird.

**Seiten bekommen keine Factory.** Eine `[Page]` wird über ihre Route erreicht, nie von Hand
komponiert.

### Auch die Komponenten eines referenzierten Projekts gehören dazu

*Seit **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="_EQuanticFactoryReferences" src="src/eQuantic.UI.Sdk" -->

```csharp
// SharedLibrary.Web/Pages/HomePage.cs: Wordmark ist in der Klassenbibliothek deklariert, die sie referenziert
Column(gap: Space.S4, children: [
    Wordmark(),
    Text(Strings.Title, TypeRole.Heading),
])
```

Eine Komponente, die in einer Klassenbibliothek deklariert ist, die die App mit einem `ProjectReference`
referenziert, bekommt ihre Factory wie die der App selbst, ohne Einstellung und ohne Attribut. Der
Build weiß bereits, welche Referenzen aus Projekten stammen (die er für den Browser aus dem Quelltext
kompiliert), und übergibt diese Menge dem Generator, der ihre öffentlichen Komponenten nach denselben
Regeln liest. Eine Komponente aus einem Paket bekommt keine: Der Browser hat kein Modul von ihr zu
bauen. Deklarieren die App und eine Bibliothek eine Komponente gleichen Namens, behält die der App die
Factory, und EQ3102 nennt die andere. Die Oberfläche bleibt im Namespace Ihrer App.

### Auch in einer Photon-App

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="_EqFactoryReferences" src="src/eQuantic.UI.Sdk.Native" -->

```csharp
// Screens/HomeScreen.cs einer Photon-App: das StatTile von oben, ohne using, ohne new
Row(gap: Space.S3, children: [
    StatTile("Count", $"{_count}"),
    StatTile("Doubled", $"{_count * 2}"),
])
```

Eine App, die mit `eQuantic.UI.Sdk.Native` gebaut wird, bekommt ihre Factorys nach denselben Regeln: für ihre eigenen
Komponenten und für die öffentlichen der Projekte, die sie referenziert. Eine Datei, die eine Web-App und eine
Photon-App kompilieren, liest sich also in beiden gleich. Eine `[FormModel]`-Klasse bekommt dort auch ihr Formular,
wie [Formulare](Forms-de) beschreibt. Der Schalter unten lässt die Factorys weg, und die Formulare bleiben.

### Ein `required`-Member wird mit `new` gesetzt

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="AFactoryCanCall" src="src/Shared" -->

```csharp
public sealed class Invoice : StatelessComponent
{
    public required string Number { get; init; }
    public override VisualNode Build(ComponentContext context) => Text(Number);
}

public static class Orders
{
    public static VisualNode First() => new Invoice { Number = "2026-041" };
}
```

Eine Komponente mit einem `required`-Member bekommt keine Factory, weder in einer Web-App noch in einer Photon-App: Die
Factory nimmt die Parameter des Konstruktors, und dieses Member setzt der Aufrufer, im Initialisierer. Machen Sie das
Member zu einem Konstruktorparameter, um die Factory zu haben, oder lassen Sie [den Konstruktor, den die Factory
spiegelt](#welcher-konstruktor-gespiegelt-wird), es setzen und mit `[SetsRequiredMembers]` sagen, dass er es tut.

Ein Konstruktor, der ein `ref` oder ein `out` entgegennimmt, lässt seine Komponente ebenfalls ohne Factory, und auch eine
solche Komponente wird mit `new` zusammengesetzt.

### Welcher Konstruktor gespiegelt wird

Der **breiteste**, dieselbe Regel, die der Transpiler anwendet, wenn er Konstruktor-Überladungen
zusammenfasst, damit Factory und ausgegebener Konstruktor sich nie widersprechen. Wenn der breiteste
nicht der ist, den Sie anbieten wollen, wählen Sie einen anderen:

```csharp
public sealed class Badge : StatelessComponent
{
    [UiFactory]
    public Badge(string label) { … }              // ← dieser bekommt die Factory
    public Badge(string label, int count, bool dot) { … }
}
```

### Diagnosen

| Code | Schwere | Bedeutung |
|---|---|---|
| `EQ3101` | Fehler | Zwei Konstruktoren einer Komponente sind mit `[UiFactory]` markiert. Eine Wahl braucht einen einzigen Sieger. |
| `EQ3102` | Warnung | Zwei Komponenten teilen einen Namen, also kann nur eine diese Factory besitzen. Benennen Sie eine um, oder bauen Sie die andere mit `new`. |

### Es abschalten

```xml
<PropertyGroup>
  <EqGenerateFactorySurface>false</EqGenerateFactorySurface>
</PropertyGroup>
```

Ihre Komponenten komponieren dann mit `new`, genau wie vorher.

## Die eine scharfe Kante: Eine Factory verdeckt ihren Typ

Eine Methode, die wie ein Typ benannt ist, **verdeckt diesen Typ** in jeder Datei, in der die
Oberfläche in Reichweite ist. Das beißt nur bei Typen, die über ein `using` ankommen, also bei denen
des Frameworks, nicht bei Ihren:

```csharp
Spacer.Fixed(34)   // ✗ CS0119: `Spacer` bindet an die Factory-Methode
Panel.Empty("x")   // ✓ Ihr eigener Typ, in Ihrem eigenen Namespace deklariert, gewinnt
```

C# löst Namen, die im **aktuellen Namespace** deklariert sind, vor `using static`-Importen auf, Ihre
eigenen Komponenten werden also nie von ihren eigenen Factories verdeckt, und Sie brauchen den
Umweg unten nie.

Das gilt im Namespace der Komponente selbst. Aus einem anderen, in dem eine Datei die Komponente mit einem
`using` am Anfang hereinholt, kommen die Fabrik und der Typ auf einer Ebene an, und C# würde die Methode nehmen,
womit `ProductEditor.Toggled(true)` dort CS0119 wäre. Deshalb schreibt der Generator einen `global using`-Alias
für jede Ihrer Komponenten, die ein statisches Member deklariert, der beide schlägt, und die Fabrik antwortet
weiter auf einen Aufruf des Namens. Er schreibt keinen für eine Komponente, die wie ein Typ heißt,
den eine Ihrer Dateien von anderswo importiert (`Timer`, neben `System.Threading`), wo der Alias ändern
würde, was diese Datei bedeutet.

Die eigenen Statics des Frameworks, die hinter einem Factory-Namen liegen, bekommen eine Factory
unter einem eigenen Namen:

| Statt | Schreiben Sie |
|---|---|
| `Spacer.Fixed(34)` | `Gap(34)` |
| `Badge.AsDot(variant)` | `DotBadge(variant)` |

Ein Konformitätstest geht jede Factory ab, sucht nach Statics auf dem Typ, den sie verdeckt, und
scheitert, indem er sie benennt, bis jeder eine benannte Factory hat, sodass ein dritter nicht
unbemerkt auftauchen kann.

### Eine Pack-Glyphe, über dasselbe `Icon`

*Seit **0.2.0-preview.57***  <!-- eq:since 0.2.0-preview.57 symbol="static Icon Icon(IconGlyph glyph" -->

Eine Pack-Glyphe braucht keine eigene Factory: `Icon` hat **einen** Konstruktor, der das `IconGlyph`
nimmt, das ein Icon-Paket herausgibt, und das kuratierte `Icons`-Enum des Frameworks wandelt sich in
ein `IconGlyph`, also zeichnet das gespiegelte `Icon(...)` beide: siehe
[Icons](Icons-de#pack-glyphen-write-once).

```csharp
using eQuantic.UI.MaterialSymbols;

Icon(MaterialSymbolsIcons.PlayArrowRounded)       // der Katalog jedes Icon-Pakets
Icon(Icons.Check)                                  // der kuratierte Satz
```

## Wie das den Browser erreicht

Die generierte Oberfläche wird auf die Platte geschrieben (`EmitCompilerGeneratedFiles`), weil **eqc
Dateien liest, nicht die C#-Kompilierung**: Eine Factory, die Ihre Seite aufruft, muss Teil dessen
sein, was der Transpiler sieht, sonst löst der Aufruf sich zu nichts auf und das ausgegebene
JavaScript verfällt stillschweigend. Sie wird dann wie jede andere Klasse zu einem Modul
transpiliert, wie eine Klasse ohne Zustand, eine Funktion je Factory, also existiert `AppUI$statTile(…)` im Bundle neben `UI$column(…)`, und eine Seite importiert die Factories, die sie aufruft, und keine andere.

> **Die Reste eines Generators gehen mit ihm.** Der Compiler entfernt keine generierte Datei, also
> würde eine Komponente, die Sie löschen, oder ein Generator, den Sie umbenennen oder entfernen,
> seine letzte Ausgabe für eqc zum Lesen zurücklassen: ein Phantomtyp oder eine zweite Kopie eines
> lebenden. Das SDK entfernt sie selbst: Nach einer Kompilierung, die läuft, wird eine generierte
> Datei gelöscht, die diese Kompilierung nicht geschrieben hat, und das Build-Log benennt sie. Ein
> `dotnet clean` ist nicht nötig.

## Siehe auch

- [Write-once-Komponenten](WriteOnceComponents-de): die Architektur, auf der die Oberfläche sitzt
- [Komponenten](Components-de): der Katalog, dem jede Factory entspricht
- [Design System](DesignSystem-de): die typisierten Tokens, aus denen die Argumente gemacht sind
