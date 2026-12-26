# Komponenten

> 🌐 Diese Seite auf: [English](Components) · [Português](Components-pt-BR) · [Español](Components-es) · [Français](Components-fr) · **Deutsch**

Die Komponentenbibliothek (`eQuantic.UI.Components`) ist **write-once**: Jede Komponente wird einmal
in C# gegen das abstrakte Vokabular in `eQuantic.UI.Primitives` geschrieben und je Ziel realisiert,
DOM + CSS im Web, GPU-Pixel über [Photon](Photon-de) auf Native. Nicht "zwei ähnliche APIs", sondern
buchstäblich dieselbe Klasse. Die Architektur (Schichten, Realisierer, Hydration-Parität) ist in
[Write-once-Komponenten](WriteOnceComponents-de) dokumentiert.

Diese Seite enthält das Komponentenmodell und den Katalog. Was die Komponenten gemeinsam haben, hat
eine eigene Seite:

- [Interaktion und Barrierefreiheit](Interaction-de): die Tastatur, der Fokus, was ein Screenreader
  hört, und der Inhalt, den eine Komponente nimmt.
- [Felder und Stile](FieldsAndStyles-de): ein Feld für jede Art von Wert, und ein eigener Stil.
- [Listen und Daten](ListsAndData-de): Listen, die ihre Zeilen wiederverwenden, Bäume, das
  Tabellenblatt, Sortieren, Ablegen und Tabellen.
- [Layout, Links und Overlays](LayoutLinksAndOverlays-de): über eine Ecke legen, Raster, die sich
  wiederholen, was auf dem Bildschirm ist, Links, Overlays und eingebettete Seiten.

## Das Komponentenmodell

| Typ | Beschreibung |
|------|-------------|
| `StatelessComponent` | Hängt nur von seinen Eigenschaften ab. Überschreiben Sie `Build(ComponentContext)`, um den Baum zurückzugeben. |
| `StatefulComponent` | Hält dauerhaften internen Zustand; `SetState` löst einen Neuaufbau aus. |

Ob die Person weniger Bewegung gewünscht hat, erreicht eine Komponente auf demselben Weg, als `context.ReducedMotion` ([Eine Komponente bittet um weniger Bewegung](DesignSystem-de#eine-komponente-bittet-um-weniger-bewegung)). Ebenso kommt der Modus an, in dem die App zeichnet, als `context.AppMode`, für die wenigen Komponenten, die ihn zeigen ([Eine Komponente zeigt den Modus](DesignSystem-de#eine-komponente-zeigt-den-modus)).

`ComponentContext` ist die Tür, durch die alles Zielabhängige kommt: das Theme, die
[Dichte](DesignSystem-de), die Textmessung (`MeasureText`/`MonoAdvance`) und die per Konstruktor
genommenen Fähigkeitsdienste (`IThemeController`, `ITextClipboard`, Gerätefähigkeiten). Komponenten
schreiben **Tokens, nie aufgelöste Farben**, sodass ein gebauter Baum sich hell oder dunkel
realisiert.

Events sind typisierte Eigenschaften (`OnPressed`, `OnChanged`, `OnSelectionChanged`, …), die
C#-Delegates tragen; derselbe Handler läuft auf beiden Zielen.

> Die Web-Schicht auf niedriger Ebene (`HtmlElement`, `ClassName`, `DynamicElement`) existiert
> weiterhin für reine Web-Notluken. Siehe [Styling](Styling-de).

### Eine Komponente liest die Textgröße der Person

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="record TypeScale" src="src/eQuantic.UI.Primitives" -->

`context.TypeScale` ist die Textgröße der Person, wie der Frame sie angibt, ein `TypeScale`. `context.TypeScale.Factor` ist der Faktor, um den der Fließtext wächst, 1 im Standard der Plattform. Eine Größe, die eine Komponente aus einem Stil berechnet, kommt aus `TypeStyle.ScaledSize` oder `ScaledLineHeight` bei diesem Wert und ist damit die Größe, in der der Text gezeichnet wird; mit dem Faktor zu multiplizieren verfehlt die Obergrenze einer Rolle, ihre Tabelle und die Kurve der Plattform.

```csharp
public override VisualNode Build(ComponentContext context)
{
    // The line box the text below is drawn in, at the person's text size.
    var row = context.Theme.Type(TypeRole.BodyM).ScaledLineHeight(context.TypeScale);
    return Box(new BoxStyle { Height = row * 3 }, Text(Summary, TypeRole.BodyM, maxLines: 3));
}
```

Auf Photon ist es die Antwort des Systems, auf dem Server und in einer E-Mail 1, und im Browser 1, während eine ausgelieferte Seite hydriert, danach die Antwort des Browsers, der gefolgt wird, solange die Seite offen ist. Die Schrift selbst braucht nichts davon: der Text wird in der Größe der Person gesetzt, ohne dass eine Komponente etwas liest.

## Eine Komponente darf über einer eigenen Basis geschrieben werden

Die Basis einer Komponente muss nicht direkt `StatelessComponent` oder `StatefulComponent` sein. Eine
eigene Basis (die einen gemeinsamen Rahmen, gemeinsames Padding, einen Prefetch hält, den mehrere
Seiten wiederholen) ist etwas Gewöhnliches zu schreiben, und alles, was die Unterklasse deklariert,
wandert in ihren Zwilling: Konstruktoren, Felder, Eigenschaften, Instanzmethoden, statische Methoden
und `[ServerAction]`-Stubs.

```csharp
public abstract class CardBase : StatelessComponent
{
    protected VisualNode Frame(VisualNode child) =>
        Box(new BoxStyle { Padding = EdgeInsets.All(Space.S4) }, child);
}

public sealed class Tile : CardBase
{
    public Tile(string caption) => Caption = caption;

    public string Caption { get; init; }

    public override VisualNode Build(ComponentContext context) => Frame(Text(Caption));
}
```

Zwei `Build`-Fälle, und eine Leserin trifft beide sofort:

- **Das Kind überschreibt `Build`.** Sein Zwilling trägt dieses `build` und jedes Mitglied, das der
  Körper erreicht, die geerbten eingeschlossen.
- **Das Kind tut es nicht und erbt das der Basis.** Sein Zwilling trägt überhaupt kein `build`, und
  die Prototypenkette antwortet: Das der Basis ist das, was läuft.

Eine abstrakte Basis, die Mitglieder und kein `Build` deklariert, wird mit diesen Mitgliedern
ausgegeben, sodass ein Kind, das in sie hineinruft, sie dort findet.

Eine Basis darf Argumente nehmen und Mitglieder deklarieren, die das Kind implementiert.
`: base(controller)` übergibt dem Konstruktor der Basis, womit das Kind gebaut wird, wie C# es
übergibt, und ein Mitglied, das die Basis `abstract` deklariert, ihr `Build` eingeschlossen, bleibt in
ihrem Zwilling abstrakt, damit das Kind es implementiert. Die Ansichten der Tabelle, das Raster und
seine Leisten, teilen ihren Lebenszyklus so, über `SheetView`. (*Seit 0.3.0-preview.2*)

Was eine Basis NICHT tragen darf, ist eine `[ServerAction]`. Der Server registriert eine Aktion unter
dem Namen der KONKRETEN Komponente (er überspringt abstrakte Typen und geht geerbte Methoden ab),
also würde eine auf der Basis deklarierte Aktion unter einer Id aufgerufen, die nichts bedient, und
die Seite bekäme "action not found", ohne Fehler auf einer der beiden Seiten. `EQ2012` verweigert die
Form: Deklarieren Sie die Aktion auf der konkreten Komponente. Auf der Komponente selbst ist eine
`[ServerAction]` in Ordnung, ob stateful oder stateless.

## Katalog

Jede Komponente hier ist eine Klasse von `eQuantic.UI.Components` und in jeder Datei einer App ohne
`using` verfügbar. Der Name führt zur Referenzseite der Komponente: ein Beispiel, jede Eigenschaft
mit Typ und Standardwert, ihre Zustände und was ein Screenreader ansagt. Eine Komponente ohne
Referenzseite führt zu dem Abschnitt, der sie erklärt.

### Aktionen und Eingaben

| Komponente | Wofür sie da ist |
|------------|------------------|
| [`Button`](https://ui.equantic.tech/docs/api-Button) | Eine Aktion, in zehn semantischen Varianten und vier Größen. |
| [`IconButton`](https://ui.equantic.tech/docs/api-IconButton) | Eine Aktion, die nur als Glyphe erscheint, mit dem Namen, den ein Screenreader ansagt. |
| [`TextInput`](https://ui.equantic.tech/docs/api-TextInput) | Eine Textzeile, mit einem Titel darüber und einer Zeile für Hilfe oder einen Fehler darunter. |
| [`SearchField`](https://ui.equantic.tech/docs/api-SearchField) | Eine Suche, mit Enter zum Absenden, getrennt von jedem Tastendruck. |
| [`Checkbox`](https://ui.equantic.tech/docs/api-Checkbox) | Ein Ja oder ein Nein, oder ein gemischter Zustand für eine Gruppe. |
| [`Switch`](https://ui.equantic.tech/docs/api-Switch) | Eine Einstellung, die gilt, sobald sie umschaltet. |
| [`RadioGroup`](https://ui.equantic.tech/docs/api-RadioGroup) | Eine von zwei bis fünf Optionen, alle sichtbar. |
| [`Select`](https://ui.equantic.tech/docs/api-Select) | Eine von vielen Optionen, in einer Liste, die sich unter dem Feld öffnet. |
| [`SegmentedControl`](https://ui.equantic.tech/docs/api-SegmentedControl) | Eine von zwei bis vier Wahlen in einem Streifen, die die aktuelle Ansicht filtert. |
| [`Slider`](https://ui.equantic.tech/docs/api-Slider) | Ein ungefährer Wert in einem Bereich, von 0 bis 1, wenn Sie nichts anderes angeben. |
| [`Stepper`](https://ui.equantic.tech/docs/api-Stepper) | Eine begrenzte ganze Zahl, Schritt für Schritt. |
| [`NumberInput`](FieldsAndStyles-de#eine-ganze-zahl-mit-ihrer-einheit-numberinput) | Eine ganze Zahl, mit ihrer Einheit eingegeben. |
| [`MoneyInput`](FieldsAndStyles-de#geld-moneyinput-und-currency) | Ein Geldbetrag in einer Währung. |

```csharp
Column(gap: Space.S4, children:
[
    new TextInput(_email, v => SetState(() => _email = v), title: "Work email", kind: TextEntryKind.Email),
    new Select(["Personal", "Business"], _account, i => SetState(() => _account = i), title: "Account"),
    new Checkbox(_accepted, () => SetState(() => _accepted = !_accepted), title: "I accept the terms"),
    new Button("Create account", onPressed: CreateAccount) { Disabled = !_accepted },
])
```

### Flächen und Darstellung

| Komponente | Wofür sie da ist |
|------------|------------------|
| [`Card`](https://ui.equantic.tech/docs/api-Card) | Eine Fläche, die ein Kind gruppiert: erhöht, umrandet oder gefüllt. |
| [`Divider`](https://ui.equantic.tech/docs/api-Divider) | Eine Haarlinie zwischen Inhaltsgruppen. |
| [`Badge`](https://ui.equantic.tech/docs/api-Badge) | Eine Anzahl, oder ein Punkt, der nur eine Anwesenheit markiert. |
| [`Chip`](https://ui.equantic.tech/docs/api-Chip) | Ein kurzes Element für einen Filter, ein Tag oder eine Entität, das man auswählen oder entfernen kann. |
| [`Avatar`](https://ui.equantic.tech/docs/api-Avatar) | Eine Person: ein Foto, die Initialen oder eine neutrale Glyphe, mit einem Anwesenheitspunkt. |
| [`Banner`](https://ui.equantic.tech/docs/api-Banner) | Eine Meldung über die Seite, die in ihrem Fluss bleibt, mit bis zu zwei Aktionen. |
| [`ProgressBar`](https://ui.equantic.tech/docs/api-ProgressBar) | Fortschritt entlang einer Spur, gemessen oder nicht. |
| [`EmptyState`](https://ui.equantic.tech/docs/api-EmptyState) | Was eine Sammlung zeigt, wenn sie leer ist, und die Aktion, die sie füllt. |
| [`Skeleton`](https://ui.equantic.tech/docs/api-EmptyState) | Die Form eines Inhalts, der noch lädt. |

```csharp
new Card(Column(gap: Space.S3, children:
[
    Row(gap: Space.S3, cross: CrossAlign.Center, children:
    [
        Avatar("AB", name: "Ana Beatriz", status: PresenceStatus.Online),
        Text("Ana Beatriz", TypeRole.Title),
        new Chip("Admin", ChipKind.Tag),
    ]),
    new ProgressBar(0.6f) { Label = "Profile complete" },
]), CardKind.Outlined)
```

### Navigation

| Komponente | Wofür sie da ist |
|------------|------------------|
| [`AppBar`](https://ui.equantic.tech/docs/api-AppBar) | Die Leiste oben auf einem Bildschirm: ein Titel, eine Aktion davor und weitere danach. |
| [`Tabs`](https://ui.equantic.tech/docs/api-Tabs) | Geschwisteransichten innerhalb eines Bildschirms. |
| [`BottomNavigation`](https://ui.equantic.tech/docs/api-BottomNavigation) | Drei bis fünf Hauptziele am unteren Rand eines Telefons. |
| [`NavigationRail`](#dieselben-ziele-für-jede-fensterbreite) | Dieselben Ziele am Anfangsrand eines Tablets. |
| [`Drawer`](https://ui.equantic.tech/docs/api-Drawer) | Ziele in einem Seitenpanel, für mehr, als eine Leiste oder eine Schiene fasst. |
| [`Menu`](https://ui.equantic.tech/docs/api-Menu) | Eine Liste von Aktionen, an einem Auslöser verankert. |
| [`Breadcrumb`](https://ui.equantic.tech/docs/api-Breadcrumb) | Der Weg zurück durch eine Hierarchie, auf einem breiten Bildschirm. |
| [`Pagination`](https://ui.equantic.tech/docs/api-Pagination) | Ein langes Ergebnis, Seite für Seite. |
| [`PageIndicator`](https://ui.equantic.tech/docs/api-PageIndicator) | Die Position in einem Karussell oder einem Onboarding. |
| [`ListDetail`](#listdetail-eine-liste-neben-einem-detail) | Eine Liste neben einem Detail, auf einem Telefon ein Bereich nach dem anderen. |

```csharp
NavItem[] destinations =
[
    new(Icon(Icons.Mail), "Inbox"),
    new(Icon(Icons.Calendar), "Agenda"),
    new(Icon(Icons.Person), "Profile"),
];
return new AdaptiveNode(
    Column(children: [Screen(), new BottomNavigation(destinations, _tab, i => SetState(() => _tab = i))]),
    expanded: Row(children: [new NavigationRail(destinations, _tab, i => SetState(() => _tab = i)), Screen()]));
```

#### Dieselben Ziele für jede Fensterbreite

*Seit **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="class NavigationRail" src="src/eQuantic.UI.Components" -->

Die Leiste und die Schiene sind dieselben Ziele für zwei Fensterbreiten: Geben Sie beiden eine
`NavItem`-Liste innerhalb eines `AdaptiveNode`, wie oben, und die Shell folgt dem Fenster, die Leiste
unten auf einem Telefon und die Schiene am Anfangsrand eines Tablets, ohne Listener und ohne zweiten
Zustand. Die Leiste nimmt 3 bis 5 Ziele und die Schiene 3 bis 7; darüber hinaus ist die Antwort bei
beiden ein `Drawer`. Titel, Anfangsplatz und Aktionen der App-Leiste sowie das Icon eines Ziels sind
Knoten Ihrer Wahl, keine Strings und keine Glyphen des Katalogs ([Die Navigation nimmt deinen
eigenen Inhalt](FieldsAndStyles-de#die-navigation-nimmt-deinen-eigenen-inhalt)).

#### Wo die Ziele der Schiene sitzen

*Seit **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="TheRailsDestinationsSitWhereTheAppSays" src="tests/eQuantic.UI.Web.Tests" -->

Die Ziele der Schiene sitzen dort, wo ihr `Alignment` es sagt: standardmäßig oben, wo Material sie
hinsetzt, oder in der Mitte unter einem Header.

#### ListDetail: eine Liste neben einem Detail

*Seit **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="class ListDetail" src="src/eQuantic.UI.Components" -->

`ListDetail` ist die dritte Form und die erste Komponente im Katalog, die selbst ADAPTIV ist: eine
Liste neben einem Detail auf einem breiten Fenster, ein Bereich auf einmal auf einem Telefon.

Die Anwendung besitzt die DATEN: einen Builder für die Liste und einen für das Detail, sobald etwas
gewählt ist. Die Komponente besitzt die REGEL, und das ist der Teil, den jede Anwendung gerade erneut
schreiben wollte und zweimal geschrieben hätte, weil die zwei Breiten wie zwei verschiedene
Bildschirme aussehen und keine sind:

```csharp
ListDetail(
    list: () => Inbox.List(_selected, index => SetState(() => _selected = index)),
    detail: _selected is { } chosen ? () => Inbox.Detail(context.Theme, chosen) : null,
    onBack: () => SetState(() => _selected = null),
    listTitle: () => "Inbox",
    title: () => _selected is { } open ? Inbox.Items[open].Title : null,
    placeholder: EmptyState(Icon(Icons.Mail), "Pick a message",
        "Choose one on the left and it opens here."))
```

Ein Feld antwortet auf beide Formen. Auf einem Telefon ist ein `Detail` von null ein ORT: Die Liste
ist der Bildschirm, und zurück wählt ab; jenseits von `TwoPaneFrom` (840dp, die Expanded-Klasse der
Spezifikation) ist es nur eine Abwesenheit, die `Placeholder` füllt. Die Zurück-Affordanz wird NUR
auf dem kompakten Bereich gezeichnet: In der Breite sind beide Bereiche sichtbar, und ein Control,
das Sie zu etwas zurückbringt, das Sie sehen können, ist die Art, wie ein adaptives Layout sich
kaputt liest. `dotnet new equantic-native --shell list-detail` erzeugt genau den Aufruf von oben.

Das kompakte Detail antwortet auf ZURÜCK: Es bindet Escape an `OnBack`, die Taste, mit der ein
Desktop eine Ebene schließt, und die, an die Photons Android-Shell ihre Zurück-Gestik schickt
([Photon](Photon-de#das-zurück-des-systems)), also verlässt zurück auf einem Telefon das Detail für die
Liste, und in einem schmalen Browserfenster tut Escape dasselbe. Nichts sonst bindet sie: In der
Breite sind beide Bereiche auf dem Bildschirm, und mit der Liste auf dem Bildschirm gehört zurück dem
System, das die Anwendung verlässt.

Ein ehrlicher Zaun, zum Tausch des kompakten Bereichs, der eine Navigation und nicht nur ein neues
Layout ist: Der Tastaturfokus bleibt, wo er war, statt in den angekommenen Bereich zu wandern (das
Vokabular hat noch kein zielneutrales "fokussiere diesen Teilbaum").

#### Die Titel von ListDetail nehmen Ihren eigenen Inhalt

*Seit **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="Func<VisualNode?>? listTitle" src="src/eQuantic.UI.Components" -->

Der Titel der Liste und der des Details sind Builder wie die Bereiche, `Func<VisualNode?>?`, weil jeder in beiden
Formen gezeichnet wird. Sie sind Argumente nach `onBack`.
Ein String wird über das Lambda gelesen, und jeder Knoten der Anwendung selbst, eine Glyphe neben den Wörtern oder ein
Zähler, ist der Titel der Leiste und ihre Überschrift:

```csharp
ListDetail(
    list: () => Inbox.List(_selected, index => SetState(() => _selected = index)),
    detail: _selected is { } chosen ? () => Inbox.Detail(context.Theme, chosen) : null,
    onBack: () => SetState(() => _selected = null),
    listTitle: () => Row(gap: Space.S2, children: [Icon(Icons.Mail), Text("Inbox")]),
    title: () => _selected is { } open ? Inbox.Items[open].Title : null,
    placeholder: EmptyState(Icon(Icons.Mail), "Pick a message",
        "Choose one on the left and it opens here."))
```

Der Builder des Details läuft auch, wenn nichts gewählt ist, für den breiten Bereich mit dem Placeholder, also
antwortet er auch für diesen Fall, und ein Builder, der nichts zurückgibt, zeichnet keine Leiste.

#### Ein Titel benennt den Bildschirm

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="int headingLevel = 1" src="src/eQuantic.UI.Components" -->

Ein Bildschirm hat genau eine Überschrift der Ebene 1, und ein breites Fenster zeigt beide Titel. Der Titel der Liste
ist diese Überschrift, und der des Details liegt eine Ebene darunter. Wer von Überschrift zu Überschrift springt, findet
also "Inbox" und darunter, was geöffnet ist. Auf einem Telefon hat der eine sichtbare Bereich die Überschrift der Ebene
1, und ebenso das Detail, wenn die Liste keinen Titel hat.

Unter einer eigenen Leiste, die den Bildschirm schon benennt, geben Sie an, auf welcher Ebene die Liste mit Detail
beginnt. Zwei Leisten nebeneinander nehmen dasselbe Argument:

```csharp
// unter AppBar("Mail"): Der Titel der Liste ist eine 2 und der des geöffneten Elements eine 3
ListDetail(list, detail, listTitle: () => "Inbox", title: () => open?.Title, headingLevel: 2)
// über einem zweiten Bereich, neben der Leiste, die den Bildschirm benennt
AppBar("Message", headingLevel: 2)
```

`headingLevel` geht von 1 bis 6 und wirft bei jeder anderen Zahl eine Ausnahme. Gezeichnet wird alles wie zuvor. Auch
`SliverAppBar` nimmt es.

### Overlays

| Komponente | Wofür sie da ist |
|------------|------------------|
| [`Dialog`](https://ui.equantic.tech/docs/api-Dialog) | Eine Entscheidung, die unterbricht, mit höchstens zwei Aktionen. |
| [`BottomSheet`](https://ui.equantic.tech/docs/api-BottomSheet) | Eine Fläche, die von unten aufsteigt und nach unten weggezogen wird. |
| [`Toast`](https://ui.equantic.tech/docs/api-Toast) | Eine kurze Bestätigung dessen, was geschah, mit höchstens einer Aktion. |
| [`Popover`](https://ui.equantic.tech/docs/api-Popover) | Eine kleine Fläche an ihrem Auslöser, für zweitrangigen Inhalt. |
| [`Tooltip`](https://ui.equantic.tech/docs/api-Tooltip) | Der Name eines Steuerelements, das nur aus einem Icon besteht, beim Überfahren oder langen Drücken, ohne JavaScript. |

Ein Overlay ist auf dem Bildschirm, solange die Seite es baut, und verschwindet, sobald sie es nicht
mehr baut: Es gibt kein `Show()` aufzurufen und nichts zu schließen.

```csharp
_confirming
    ? new Dialog("Delete card?", "Its automatic payments will stop.",
    [
        new DialogAction("Keep card", () => SetState(() => _confirming = false), Variant.Ghost),
        new DialogAction("Delete", DeleteCard, Variant.Destructive),
    ])
    : new Button("Delete card", Variant.Destructive, onPressed: () => SetState(() => _confirming = true))
```

### Listen und Daten

| Komponente | Wofür sie da ist |
|------------|------------------|
| [`List`](https://ui.equantic.tech/docs/api-List) und `ListItem` | Zeilen mit Titel, Untertitel und Plätzen davor und danach. |
| [`ListView`](https://ui.equantic.tech/docs/api-ListView) | Eine Liste, die nur die Zeilen auf dem Bildschirm baut, für Tausende davon. |
| [`Accordion`](https://ui.equantic.tech/docs/api-Accordion) | Zeilen, die sich öffnen, um mehr zu zeigen. |
| [`Table`](https://ui.equantic.tech/docs/api-Table) | Zeilen und Spalten einfacher Werte. |
| [`DataTable`](https://ui.equantic.tech/docs/api-Table) | Eine Tabelle, die eine Person sortiert, aus der sie auswählt und deren Spalten sie anpasst. |
| [`TableView`](TableView-de) | Ein Fenster auf ein Gitter mit zwei Achsen. |
| [`TreeView`](ListsAndData-de#treeview-ein-baum-den-die-tastatur-durchläuft) | Ein Baum, der beim Öffnen nachlädt. |
| [`Spreadsheet`](ListsAndData-de#spreadsheet-das-editierbare-gitter) | Ein editierbares Gitter aus Zellen, mit Formeln. |

```csharp
ListView(count: _messages.Count, itemExtent: 68, itemBuilder: i =>
    ListItem(_messages[i].From, _messages[i].Subject, onPressed: () => Open(i),
        leading: Avatar(_messages[i].From)),
    height: SizeValue.Fill)
```

Eine Grenze, benannt, weil sie eine Lücke ist und keine Entscheidung: Eine auswählbare Liste ist noch
eine Folge einzelner Tab-Stopps, kein einziger Stopp mit ↑/↓ und Leertaste. Darum erklärt
`ListItem.Selected` `aria-current="page"`, ein Navigationsziel, und nicht `aria-selected` in einer
`listbox`, die den einen Stopp bräuchte, den die `List` noch nicht gibt.

#### Die Höhe einer Zeile und ihr Trenner

*Seit **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="class ListHandoffFidelityTests" src="tests/eQuantic.UI.Web.Tests" -->

Eine Zeile ist 52, 68 oder 88 hoch für eine, zwei und drei Zeilen (`subtitleLines: 2` verlangt die
dritte, damit ein Einstellungs-Untertitel einen zweiten Satz fassen kann), und die `List` rückt jeden
Trenner bis dorthin ein, wo die Zeile darüber ihren Text beginnt, damit die Haarlinie nie ein Icon
schneidet. Sie liest das aus dem Platz: Ein `Icon` trägt seine Größe und ein `Avatar` seine Stufe, und
nur ein Platz, den die App selbst gebaut hat, gibt eine `LeadingWidth` an.

### Berührung

| Komponente | Wofür sie da ist |
|------------|------------------|
| [`PullToRefresh`](https://ui.equantic.tech/docs/api-PullToRefresh) | Eine Liste, die man aktualisiert, indem man sie über ihren Anfang hinauszieht. |
| [`SwipeableRow`](https://ui.equantic.tech/docs/api-SwipeableRow) | Eine Aktion, die beim Wischen über eine Zeile erscheint. |

```csharp
new PullToRefresh(Inbox(), onRefresh: () => _ = ReloadAsync()) { Refreshing = _loading }
```

### Code

| Komponente | Wofür sie da ist |
|------------|------------------|
| [`CodeBlock`](https://ui.equantic.tech/docs/api-CodeBlock) | Hervorgehobener Code, den ein Leser kopieren kann. |
| [`CodeEditor`](CodeEditor-de) | Code, den eine Person bearbeitet: Caret, Auswahl, Tastatur und Vervollständigung. |

```csharp
new CodeBlock(_source, "csharp") { Caption = "Program.cs", ShowLineNumbers = true }
```

## Siehe auch

- [Interaktion und Barrierefreiheit](Interaction-de)
- [Felder und Stile](FieldsAndStyles-de)
- [Listen und Daten](ListsAndData-de)
- [Layout, Links und Overlays](LayoutLinksAndOverlays-de)
- [Write-once-Komponenten](WriteOnceComponents-de): die gemeinsame Architektur, auf der diese Komponenten reiten
- [Design System](DesignSystem-de): Tokens, Dichte, Theming, die atomare Style-Engine
- [Code-Editor](CodeEditor-de): das Editor-Modell, `CodeBlock` und `CodeEditor`
- [Server-Integration](ServerIntegration-de): SSR, SEO und Serverkonfiguration
