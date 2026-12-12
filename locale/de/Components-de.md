# Komponenten

> 🌐 Diese Seite auf: [English](Components) · [Português](Components-pt-BR) · [Español](Components-es) · [Français](Components-fr) · **Deutsch**

Die Komponentenbibliothek (`eQuantic.UI.Components`) ist **write-once**: Jede Komponente wird einmal
in C# gegen das abstrakte Vokabular in `eQuantic.UI.Primitives` geschrieben und je Ziel realisiert,
DOM + CSS im Web, GPU-Pixel über [Photon](Photon-de) auf Native. Nicht "zwei ähnliche APIs", sondern
buchstäblich dieselbe Klasse. Die Architektur (Schichten, Realisierer, Hydration-Parität) ist in
[Write-once-Komponenten](WriteOnceComponents-de) dokumentiert.

## Das Komponentenmodell

| Typ | Beschreibung |
|------|-------------|
| `StatelessComponent` | Hängt nur von seinen Eigenschaften ab. Überschreiben Sie `Build(ComponentContext)`, um den Baum zurückzugeben. |
| `StatefulComponent` | Hält dauerhaften internen Zustand; `SetState` löst einen Neuaufbau aus. |

`ComponentContext` ist die moduslose Tür, durch die alles Zielabhängige kommt: das Theme, die
[Dichte](DesignSystem-de), die Textmessung (`MeasureText`/`MonoAdvance`) und die per Konstruktor
genommenen Fähigkeitsdienste (`IThemeController`, `ITextClipboard`, Gerätefähigkeiten). Komponenten
schreiben **Tokens, nie aufgelöste Farben**, sodass ein gebauter Baum sich hell oder dunkel
realisiert.

Events sind typisierte Eigenschaften (`OnPressed`, `OnChanged`, `OnSelectionChanged`, …), die
C#-Delegates tragen; derselbe Handler läuft auf beiden Zielen.

> Die Web-Schicht auf niedriger Ebene (`HtmlElement`, `ClassName`, `DynamicElement`) existiert
> weiterhin für reine Web-Notluken. Siehe [Styling](Styling-de).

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

Was eine Basis NICHT tragen darf, ist eine `[ServerAction]`. Der Server registriert eine Aktion unter
dem Namen der KONKRETEN Komponente (er überspringt abstrakte Typen und geht geerbte Methoden ab),
also würde eine auf der Basis deklarierte Aktion unter einer Id aufgerufen, die nichts bedient, und
die Seite bekäme "action not found", ohne Fehler auf einer der beiden Seiten. `EQ2012` verweigert die
Form: Deklarieren Sie die Aktion auf der konkreten Komponente. Auf der Komponente selbst ist eine
`[ServerAction]` in Ordnung, ob stateful oder stateless.

## Katalog

**Aktionen und Eingaben**: `Button`, `IconButton`, `TextInput`, `SearchField`, `Checkbox`, `Switch`,
`RadioGroup`, `Select`, `Slider`, `Stepper`, `NumberInput`, `MoneyInput`, `SegmentedControl`.

**Flächen und Darstellung**: `Card`, `Divider`, `Badge`, `Chip`, `Avatar`, `Banner`, `ProgressBar`,
`EmptyState`, `Skeleton`.

**Navigation**: `Tabs`, `AppBar`, `BottomNavigation`, `NavigationRail`, `Breadcrumb`, `Pagination`,
`PageIndicator`, `Menu`, `Drawer`. Die Leiste und die Schiene sind DIESELBEN Ziele für zwei
Fensterbreiten: Geben Sie eine `NavItem`-Liste beiden innerhalb eines `AdaptiveNode`, und die Shell
folgt dem Fenster, Leiste unter einem Telefon und Schiene am Anfangsrand eines Tablets, ohne Listener
und ohne zweiten Zustand. Die Leiste nimmt 3 bis 5 Ziele, die Schiene 3 bis 7 (sie ist höher, als
eine Leiste breit ist); darüber hinaus ist die Antwort bei beiden ein `Drawer`. Titel, `leading`-Slot und Aktionen der Leiste sowie das Icon eines Ziels sind Knoten, keine Strings und keine Glyphen des Katalogs ([Die Navigation nimmt deinen eigenen Inhalt](#die-navigation-nimmt-deinen-eigenen-inhalt)).

*Seit **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="class NavigationRail" src="src/eQuantic.UI.Components" -->

Die Leiste und die Schiene teilen das Ziel-MODELL und nicht ihre Metriken: Das Handoff gibt jeder die
eigenen (B4: eine Pille 56×26, eine Md-24-Glyphe, ein Label 11/700; C16: eine Pille 52×30 in einer
Zelle 80×56, Dense 20, ein Caption 12, das auf 700 geht, wenn es ausgewählt ist, und eine 1dp-Linie
am Endrand). Die Schiene war aus der Leiste gebaut worden, war also die Leiste auf die Seite gestellt,
und drei Shells zeichneten den Rand, den sie nun selbst malt.

*Seit **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="class NavigationHandoffFidelityTests" src="tests/eQuantic.UI.Web.Tests" -->

Die Ziele der Schiene sitzen dort, wo `Alignment` es sagt (standardmäßig oben, wie bei Material,
zentriert unter einem Header). Sie nimmt das `MainAlign` des Vokabulars selbst statt eines
schienenförmigen Enums, und sie wartete auf eine Scheibe des Transpilers, nicht auf eine des
Designs: Eine Komponente, die ihre Enum-Eigenschaft in einen Platz des Vokabulars weiterleitet,
brauchte, dass diese Eigenschaft den Zwilling als UNION erreicht und nicht als nackten String.

*Seit **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="TheRailsDestinationsSitWhereTheAppSays" src="tests/eQuantic.UI.Web.Tests" -->

`ListDetail` ist die dritte Form und die erste Komponente im Katalog, die selbst ADAPTIV ist: eine
Liste neben einem Detail auf einem breiten Fenster, ein Bereich auf einmal auf einem Telefon.

*Seit **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="class ListDetail" src="src/eQuantic.UI.Components" -->

Die Anwendung besitzt die DATEN: einen Builder für die Liste und einen für das Detail, sobald etwas
gewählt ist. Die Komponente besitzt die REGEL, und das ist der Teil, den jede Anwendung gerade erneut
schreiben wollte und zweimal geschrieben hätte, weil die zwei Breiten wie zwei verschiedene
Bildschirme aussehen und keine sind:

```csharp
new ListDetail(
    list: () => Inbox.List(_selected, index => SetState(() => _selected = index)),
    detail: _selected is { } chosen ? () => Inbox.Detail(context.Theme, chosen) : null,
    onBack: () => SetState(() => _selected = null))
{
    ListTitle = "Inbox",
    Title = _selected is { } open ? Inbox.Items[open].Title : null,
    Placeholder = EmptyState(Icon(Icons.Mail), "Pick a message",
        "Choose one on the left and it opens here."),
}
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

**Overlays**: `Dialog`, `Toast`, `BottomSheet` (ziehen zum Verwerfen), `Popover`, `Tooltip` (durch
Hover enthüllt, nur Zeiger, null JS).

**Listen und Daten**: `List`/`ListItem`, `ListView` (recycelnd, siehe unten), `Accordion`, `Table`,
`DataTable`, [`TableView`](TableView-de) (ein Fenster auf ein Gitter auf zwei Achsen), `Spreadsheet`
(siehe unten), `TreeView` (ein Baum, der beim Öffnen lädt, siehe unten).

Eine Reihe ist 52 / 68 / 88 hoch für eine, zwei und drei Zeilen (`SubtitleLines = 2` bittet um die
dritte, die existiert, damit ein Untertitel einer Einstellung einen zweiten Satz nehmen kann), und
die `List` rückt jeden Trenner bis dorthin ein, wo die Reihe DARÜBER ihren Text beginnt,
16 + Leading + Gap, sodass eine Haarlinie nie quer über ein Icon schneidet. Sie leitet das aus dem
Platz ab: Ein `Icon` trägt seine Größe und ein `Avatar` seine Stufe, und nur ein Platz, den die
Anwendung selbst gebaut hat, muss eine `LeadingWidth` nennen.

*Seit **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="class ListHandoffFidelityTests" src="tests/eQuantic.UI.Web.Tests" -->

Ein Zaun, benannt, weil er eine Lücke und keine Vorliebe ist: Eine AUSWÄHLBARE Liste ist weiterhin
eine Reihe einzelner Tab-Stopps, nicht ein Stopp mit ↑/↓ und Leertaste. `ListItem.Selected` nennt
deshalb `aria-current="page"` (ein Navigationsziel) und nicht `aria-selected` auf einer `listbox`:
Der wandernde Stopp gehört dem Container, und bis `List` ihn komponiert, würde eine `option`-Reihe
die Tab-Reihenfolge verlassen, ohne dass etwas sie zurückbringt.

**Berührungsinteraktion**: `PullToRefresh`, `SwipeableRow`. Eine Reihe, die offen ruht, behält das
Transform, das ihre eigene Box zeichnet, das ihres Hovers eingeschlossen: Der Versatz ist das
einzelne `translate`, das der Browser zusammen mit `transform` anwendet, so wie Photon die beiden
komponiert, und ein Wischen, das vor dem Öffnen endet, gleitet zurück (*seit 0.2.0-preview.61*).

**Code**: `CodeBlock` (nur lesen) und `CodeEditor` (Caret, Auswahl, Tastatur). Das vollständige Modell
und beide Flächen sind auf der Seite [Code-Editor](CodeEditor-de) dokumentiert.

Jede Komponente wird mit Pins des Web-Realisierers, nativen Golden-Bildern (hell + dunkel), gepinnten
transpilierten Fixtures, die in vitest laufen, und dem lebenden Showroom ausgeliefert (`/` und
`/shared` im DefaultUIDashboard: SSR + Hydration-Identität + Interaktion, Ende zu Ende von der
Playwright-Suite verifiziert). Systeme, die neben der Bibliothek ausgeliefert werden: das
Bewegungssystem für Zustandsübergänge (Presence Ein-/Ausgang), die Zeiger-Pipeline (Hover, Ziehen zum
Verwerfen mit Slop/Cancel/Glide), der Scroll-Compositor (echtes Anheften mit `Pinned`), verankerte
Overlays und die modale Fokusverwaltung (siehe unten).

## Der Interaktionskontrakt

Der Interaktionskontrakt des Design Systems (§10 der Spezifikation) wird von den Realisierern
umgesetzt, also erbt ihn jede Komponente, statt dass jede improvisiert. Was folgt, ist das
ausgelieferte Verhalten.

### Hover ist abgeleitet und feuert auf Berührung nie

*Seit **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol="MidpointWith" src="src/eQuantic.UI.Primitives" -->

Es gibt keinen sechsten Farbplatz: Die Hover-Füllung eines gefüllten Controls ist **abgeleitet** (die
Kanalmitte von `Base` → `Pressed`, als `VariantColors.Hover` offengelegt), und die stillen Varianten
(Outline, Ghost, `IconButton` Standard) hovern auf `SurfaceSubtle`, der Füllung, die ihr
Pressed-Zustand schon nutzt. `Button` und `IconButton` schreiben sie; im Web lebt jede `:hover`-Regel,
die die atomare Engine ausgibt, hinter `@media (hover: hover)`, sodass der klebende Tap-Hover eines
Touch-Browsers überhaupt keine Regel findet, und auf Photon überspringt eine als Berührung
etikettierte Bewegung den Hover ganz. Gedrückt schlägt immer Hover, und Hover hinein und hinaus
nehmen dieselbe 100-ms-Stufe wie die Druckrückmeldung.

### Zusammengesetzte Auswahl-Controls sind EIN Tab-Stopp

*Seit **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol="PressableRole" src="src/eQuantic.UI.Primitives" -->

`RadioGroup` und `SegmentedControl` folgen dem nativen Kontrakt von `<input type=radio>`: Die Gruppe
ist ein einzelnes fokussierbares `role="radiogroup"`, das den Namen der Gruppe trägt, die Pfeiltasten
bewegen die Auswahl und laufen an den Enden um (Ab ist das *Nächste* in einer Radiogroup:
Leserichtung, nicht Slider-Wert), und jede Option ist ein `role="radio"`, das `aria-checked` nennt,
außerhalb der Tab-Reihenfolge, per Zeiger weiterhin drückbar. Das Vokabular trägt dies als
`PressableRole.Radio`, und die Form ist seither über die Komposita übernommen worden: Die Elemente von
`Tabs` sind `role="tab"` und nennen `aria-selected` (ein Tab wird gewählt, nicht angehakt) unter dem
einzelnen Stopp der Leiste, und die Reihen von Menu/Select sind `menuitem`/`option` (siehe unten).

### Die Optionen einer Radiogruppe nehmen einen Builder

*Seit **0.2.0-preview.73***  <!-- eq:since 0.2.0-preview.73 symbol="Func<int, VisualNode>? optionBuilder" src="src/eQuantic.UI.Components" -->

`optionBuilder` zeichnet, was eine Option zeigt, nach ihrem Index, neben dem Ring, den die Gruppe behält:

```csharp
RadioGroup(plans, selected, onChanged,
    optionBuilder: i => Row(gap: Space.S2, children: [Text(plans[i]), Text(prices[i], TypeRole.Caption)]))
```

Der Name der Option in `options` bleibt ihr zugänglicher Name, sodass ein Screenreader den Tarif ansagt,
während der Bildschirm ihn mit seinem Preis zeigt, und die Gruppe behält ihren einzigen Tab-Stopp, ihre
Pfeile und ihre Zeilen. Ein Text, dem der Builder keine Farbe gibt, nimmt die der Option, gedämpft, solange
die Gruppe deaktiviert ist.

### Die Einträge eines Menüs nehmen einen Builder

*Seit **0.2.0-preview.77***  <!-- eq:since 0.2.0-preview.77 symbol="Func<int, VisualNode>? itemBuilder" src="src/eQuantic.UI.Components" -->

`itemBuilder` zeichnet, was ein Eintrag eines `Menu` oder eines `ContextMenu` zeigt, nach seinem Index, in der
Zeile, die das Menü behält:

```csharp
Menu(trigger, items, onSelect,
    itemBuilder: i => Row(gap: Space.S2, children: [Text(items[i].Label), Text(shortcuts[i], TypeRole.Caption)]))
```

Das `Label` des Eintrags bleibt sein zugänglicher Name, sodass ein Screenreader den Befehl ansagt, während der
Bildschirm ihn mit seinem Tastenkürzel zeigt, und das Menü behält seine Zeilen, die Tastaturmarkierung und
seine Klicks. Ein Text, dem der Builder keine Farbe gibt, nimmt die des Eintrags, die destruktive für einen
destruktiven Eintrag.

### Ein Button, ein Chip oder ein Häkchen zeigt den eigenen Inhalt der App

*Seit **0.2.0-preview.76***  <!-- eq:since 0.2.0-preview.76 symbol="public VisualNode? Avatar" src="src/eQuantic.UI.Components" -->

`Button`, `FormSubmit` und `Chip` nehmen ein `child`, und `Checkbox` und `RadioGroup` einen `title`, jeweils einen
Knoten: einen String wie bisher, oder eine Zeile mit einem Icon, einem Badge oder einer eigenen Komponente der App.
Ein Text, der kein eigenes Aussehen angibt, wird gezeichnet, wie das Label des Steuerelements immer gezeichnet wurde,
und ein `Icon` in der Größe der eigenen Icons des Steuerelements.

```csharp
Button(Row(gap: Space.S2, children: [Icon(Icons.Plus), Text("New invoice")]), onPressed: Create)
Chip("Ana", onPressed: Toggle, avatar: Icon(Icons.Person))
RadioGroup(plans, selected, onPicked, title: Row(gap: Space.S1, children: [Icon(Icons.Info), Text("Plan")]))
```

Ein Steuerelement wird durch die Wörter seines Inhalts benannt, im Web und auf Photon, sodass ein Kind, das eine
eigene Komponente der App ist, den Button weiterhin benennt. Eine Radiogruppe wird durch ihren Titel benannt, der
der Teil neben ihr ist (siehe „Ein Teil benennt oder beschreibt, was neben ihm steht“ weiter unten). Eine Checkbox
wird durch ihren Titel benannt, der der Teil in ihr ist, sodass eine Überschrift neben einer Liste von Checkboxen die
Gruppe um sie herum benennt. Eine deaktivierte Radiogruppe, oder eine ohne Optionen, ist keine Gruppe, und ihr Titel
wird als der Text gelesen, der er ist. Der `avatar`
eines Chips wird vor seinem Kind gezeichnet, und ein ausgewählter Filter-Chip zeichnet sein Häkchen an der Stelle
des Avatars, sodass der Chip seine Breite behält, wenn er umschaltet.

### Eine Zeile, ein Abschnitt oder eine Aktion zeigt den eigenen Inhalt der App

*Seit **0.2.0-preview.76***  <!-- eq:since 0.2.0-preview.76 symbol="public VisualNode ActionTitle" src="src/eQuantic.UI.Components" -->

Ein `ListItem` nimmt seinen `title` und seinen `subtitle` als Knoten, ein `AccordionItem` seinen `Title`, und eine
`SwipeableRow` den `actionTitle`, den ihre aufgedeckte Aktion zeigt. Ein String funktioniert wie zuvor, und ein Text,
der kein eigenes Aussehen nennt, wird gezeichnet, wie der Titel der Zeile, ihre Bildunterschrift, die Überschrift des
Abschnitts oder die Wörter der Aktion immer gezeichnet wurden.

```csharp
ListItem(Row(gap: Space.S1, children: [Text("Inbox"), Badge(3)]), "3 new", onPressed: Open)
new AccordionItem(Row(gap: Space.S2, children: [Icon(Icons.Info), Text("Shipping")])) { Content = details }
new SwipeableRow(row, actionTitle: "Archive", Icons.Check, onAction: Archive)
```

Eine Zeile, die man drückt, die Überschrift eines Abschnitts und eine aufgedeckte Aktion werden durch die Wörter ihres
Inhalts benannt, im Web und auf Photon. Eine Zeile wird durch ihren Titel und ihren Untertitel zusammen gelesen, wie
Flutters `ListTile` sie zusammenführt.

### Ein Dialog, eine Meldung, ein Tooltip oder ein Avatar zeigt den eigenen Inhalt der App

*Seit **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="public VisualNode Message" src="src/eQuantic.UI.Components" -->

Was diese Komponenten zeigen, ist ein Knoten, eine Zeile mit einem Icon, ein fetter Betrag oder eine Komponente der App
selbst, und ein String funktioniert wie zuvor. Ein `Dialog` nimmt `title`, `content` und `actions`, eine `DialogAction`
ihr `Child`, ein `Toast` seinen `content` und seine `action`, ein `Banner` seinen `title` und `content`, ein `Tooltip`
seine `message`, ein `EmptyState` sein `icon`, `title` und `content`, und ein `Avatar` sein `child`. Jeder Text, der kein
eigenes Aussehen nennt, wird in dem Aussehen gezeichnet, das die Komponente ihm immer gab, und ein Knoten, der sein
eigenes Aussehen nennt, behält es.

```csharp
Dialog(Row(gap: Space.S2, children: [Icon(Icons.Warning), "Delete card?"]),
    Row(children: ["Its ", Text("automatic payments", TypeRole.Label), " will stop."]),
    [new DialogAction("Keep", Close, Variant.Ghost), new DialogAction("Delete", Delete, Variant.Destructive)])
Toast(Row(children: ["Sent ", Text("€120.00", TypeRole.Label)]), action: "Undo", onAction: Undo)
Banner(Variant.Warning, "Offline", content: Row(children: ["Changes sync when ", Link("/status", "you reconnect")]))
EmptyState(Image("/empty-inbox.svg", 48, 48), "Inbox zero", "Nothing waits for you.")
Tooltip(IconButton(Icon(Icons.Search), "Search"), Row(gap: Space.S1, children: ["Search", Text("⌘K", TypeRole.Label)]))
Avatar("JD", name: "Jane Doe")
```

Ein Dialog wird durch seinen Titel benannt, was der Titel auch ist: Der Titel ist eine `LabelPart`, die nur den Dialog
benennt (`NamesContainer`, Flutters `Semantics(namesRoute: true)`), also benennt ein Titel, der eine Komponente der App
selbst ist, ihn trotzdem, und ein Feld im Inhalt, mit Beschriftung oder ohne, nimmt nie den Titel. Ein mit `InFlow`
gezeichneter Dialog hat keine Ebene zu benennen, und sein Titel ist Text, wo er steht. Die Aktion eines Dialogs, die
`action` eines Toasts und die `message` eines Tooltips können eine Komponente der App selbst sein: Eine Aktion wird auf
beiden Zielen durch die Wörter in ihr benannt, und ein Tooltip wird nach dem eigenen Namen seines Ankers gelesen. Das
Web beschreibt den Anker durch die Wörter des gezeichneten Panels, also beschreiben zwei Tooltips, deren Nachrichten
Komponenten sind, jeweils ihren eigenen Anker.

Das `icon` eines leeren Zustands ist ein beliebiger Knoten, ein `Icon` eines Pakets oder ein `Image` der App selbst. Es
wird im Kreis zentriert, und ein `Icon`, das weder Größe noch Farbe nennt, wird mit denen des Kreises gezeichnet,
während eines, das eigene nennt, sie behält. Das `child` eines Avatars wird ganz in einer Zeile in der Farbe des Tons
gezeichnet, und keines zeichnet das Personenglyph, also übergeben Sie die Initialen, die gezeichnet werden sollen. Der
Ton stammt aus `name:`, dann aus den Wörtern eines String-`child`: Ein `child`, das ein anderer Knoten ist, nimmt den
ersten Ton der Palette, außer der Avatar bekommt einen `name`, den eine App übergibt, um verschiedene Töne zu behalten.
`name` ist auch der zugängliche Name eines Fotos, das mit `ImageSource` gesetzt wird.

### Modale Flächen besitzen die Tastatur und geben sie zurück

*Seit **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol="data-eq-trap" src="src/eQuantic.UI.Web" -->

Ein offenes, modales `Overlay` (worauf `Dialog`, `Drawer` und `BottomSheet` aufbauen) ist im Web ein
Dialog: `role="dialog"`, `aria-modal="true"` (die Seite dahinter ist für assistive Technik untätig)
und `tabindex="-1"`, damit die Ebene selbst der Rückfall für den Anfangsfokus ist (ein Sheet ohne
etwas Fokussierbares fokussiert das Sheet, wie die Spezifikation sagt). Während es offen ist,
kreisen Tab und Umschalt+Tab darin, und eine `focusin`-Wache holt alles zurück, was auf anderem Weg
entkommt; wenn es schließt (entfernt, über `Overlay.Motion` geschlossen und montiert geblieben, oder
mitten in der Ausgangsanimation) **kehrt der Fokus zu dem Element zurück, das es geöffnet hat, auf
jedem Schließweg**. Dialoge stapeln sich zuletzt hinein, zuerst hinaus. `Toast` fängt nie (es ist die
nicht modale Ebene), und `Popover` wird absichtlich nicht gefangen: Ein Popover ist eine nicht modale
Fläche, also läuft Tab aus ihm hinaus.

Photon hält denselben Weg fest. Solange ein modales, offenes `Overlay` angezeigt wird, besuchen Tab und
Umschalt+Tab nur die Bedienelemente des obersten und laufen darin im Kreis: Ein im Dialog geöffnetes
Menü gehört zum Weg, ein Toast nicht, und ein Dialog ohne Bedienelement behält die Tastatur, ohne dass
dahinter etwas fokussiert wird. Auf beiden Zielen antwortet zuerst das Bedienelement mit dem Fokus auf
Tab, also rückt ein Code-Editor in einem Dialog ein, und der Dialog lässt nur ein Tab kreisen, das der
Editor durchlässt.

Gibt es das Element, das die Ebene geöffnet hat, beim Schließen nicht mehr (der Bestätigungsdialog hat die Zeile gelöscht, deren Schaltfläche ihn geöffnet hat), geht der Fokus an das Steuerelement, das jetzt an seiner Stelle unter denen steht, die Tab unterhalb der Ebene erreicht: dasselbe Steuerelement der nächsten Zeile, oder das letzte, wenn es die letzte Zeile war, wie das Dialogmuster von WAI-ARIA ein logisches Element verlangt. Eine Zeile, die erst nach dem Schließen des Dialogs geht, wenn eine Server Action antwortet, gibt den Fokus dann an ihre Stelle weiter, außer der Nutzer hat ihn inzwischen bewegt, und von zwei Dialogen, die sich zusammen schließen, erhält der Öffner des unteren den Fokus. Photon macht all das wie das Web: Eine modale Ebene, die sich öffnet, nimmt den Fokus, auf dem mit `InitialFocus` markierten Steuerelement oder dem ersten, und gibt ihn beim Schließen zurück, der Ring nur sichtbar, wenn die Tastatur sie geöffnet hat (*Seit 0.2.0-preview.72*). Ein Dialog, den ein Menüeintrag öffnet, gibt den Fokus an den Auslöser des Menüs zurück: Ein Eintrag lässt die Tastatur beim Drücken auf dem Auslöser, wie die Pfeiltasten sie dort lassen, während sie die Einträge durchlaufen, sodass der Dialog den Auslöser notiert, auch wenn der Eintrag mit seinem Menü verschwindet.

*Seit **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="data-eq-initial-focus" src="src/eQuantic.UI.Web" -->

Die Ebene nennt auch ihren NAMEN (`Overlay.Label`, da der `Dialog` seinen Titel als `aria-label`
weitergibt), eine destruktive Bestätigung ist ein `role="alertdialog"`, bestimmt angekündigt
(`Overlay.Alert`), und der Anfangsfokus bevorzugt die SICHERE Aktion: Der `Dialog` markiert seinen
Ghost-Button (`Button.InitialFocus`), sodass ein aus Reflex gedrücktes Enter abbricht statt zu
zerstören.

### Die eigenen Tasten einer Komponente antworten dort, wo die Tastatur ist

*Seit **0.2.0-preview.59***  <!-- eq:since 0.2.0-preview.59 symbol="bool FocusScoped" src="src/eQuantic.UI.Primitives" -->

Ein `Shortcut` antwortet, wo auch immer die Tastatur ist, solange sein Teilbaum montiert ist, und der
zuletzt montierte gewinnt einen Akkord: Was das ⌘K einer Palette und das Escape eines Dialogs
brauchen. Die eigenen Tasten einer Komponente sind die andere Sorte, und `FocusScoped` ist für sie:
Der Akkord antwortet nur, solange der Fokus innerhalb des Teilbaums ist, und eine Taste, die kein
Bereich hält, wird in Ruhe gelassen, im Web dem Browser.

```csharp
Shortcut(form, KeyChord.Command("s"), Save, focusScoped: true)
```

Das ⌘F des Code-Editors und das F7 des Diffs werden so deklariert. Mit zwei Editoren auf einer Seite
öffnete ⌘F die Suche des zuletzt montierten, wo auch immer die Tastatur war. Es öffnet die Suche
dessen, in den jetzt getippt wird, und mit der Tastatur in keinem von beiden behält der Browser seine
eigene Suche. Flutters `Shortcuts` antworten immer für den Fokus: Dieser ist von jener Sorte, neben
dem seitenweiten.

*Seit **0.2.0-preview.60***  <!-- eq:since 0.2.0-preview.60 symbol="bool Enabled" src="src/eQuantic.UI.Primitives" -->

Ein Akkord, der nur gilt, solange etwas auf dem Bildschirm ist, bleibt im Baum und sagt mit `Enabled`,
ob er lebt: Ist er es nicht, bindet er nichts, also geht die Taste weiter zu dem, was sie sonst
nehmen würde, so wie eine `Action`, die nicht aktiviert ist, sie in Flutter durchlässt. Stattdessen um
seinen Teilbaum herum montiert und abmontiert, würde er diesen Teilbaum im Baum verschieben.

```csharp
Shortcut(layers, KeyChord.Escape, CloseFind, focusScoped: true, enabled: findOpen)
```

Die Suchleiste des Code-Editors schließt so: Escape schließt die Leiste des Editors, in dem die
Tastatur ist, die Leiste oder den Code, und während die Leiste geschlossen ist, behält ein Dialog um
den Editor sein eigenes Escape. `Select`, `Menu`, `TimePicker` und `DatePicker` halten die Tasten
ihres Panels genauso, also verschiebt das Öffnen eines Panels nichts im Baum, und der Tastaturfokus
bleibt, wo er war.

*Seit **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="bool focusScoped = false" src="src/eQuantic.UI.Components" -->

Die Fabrik `Shortcut` nimmt beide, `focusScoped:` und `enabled:`, wie ihr Konstruktor, also übergibt ein
Bildschirm sie als Argumente und setzt sie nie in einem Initialisierer.

Von zwei Shortcuts eines Akkords, bei denen einer den anderen umhüllt, antwortet der innere, im Web
und auf Photon, so wie in Flutter die Shortcuts dem Fokus am nächsten zuerst antworten: In einem
Dialog schließt das Escape der Suchleiste die Leiste, und das nächste Escape schließt den Dialog.

Ein Shortcut für Escape wartet auf den Code-Editor oder die Tabelle, in der die Tastatur ist, im Web
und auf Photon, solange er etwas Eigenes zu schließen hat: eine Vervollständigungsliste, eine Karte,
ein Snippet, das durchlaufen wird, einen zweiten Cursor, eine Zelle in Bearbeitung. In einem Dialog
schließt Escape die Liste oder bricht die Bearbeitung ab, und der Dialog bleibt offen; das nächste
Escape schließt den Dialog. Jeder andere Akkord antwortet weiterhin vor dem Editor, sodass das ⌘K
einer Palette auch darin der App gehört, und das Zurück von Android schließt den Dialog, was der
Editor auch offen hat.

### Felder nennen assistiver Technik ihren Namen und ihren Fehler

*Seit **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol=".eq-desc" src="src/eQuantic.UI.Web" -->

`TextInput` gibt der Eingabe seinen `title` als zugänglichen Namen, seinen Hilfe- oder
Fehlertext als zugängliche *Beschreibung* (über `aria-describedby` verknüpft), und die
Fehlerhaftigkeit als `aria-invalid`. Die Textzeile unter dem Feld ist auf jedem Ziel eine
Live-Region, vom ersten Frame an da, also wird eine Meldung, die darin erscheint, einmal
angekündigt, und wer die Seite mit einem Screenreader durchgeht, trifft sie einmal. Was ein
Screenreader hört, ist genau die Zeichenkette, die die sehende Person liest. `SearchField` und die
Suchleiste des Code-Editors erheben ihren Platzhalter zu einem echten Namen: Ein Platzhalter
verschwindet unter dem Text, er tritt also nie an die Stelle eines Namens.

Auf Photon ist die Fehlerhaftigkeit auch der Zustand des Felds (#1967): AppKit liest sie als
`AXInvalid`, was WebKit für `aria-invalid` meldet, und Android als das Inhalt-ungültig-Kennzeichen
des Knotens. UIKit hat diesen Zustand in seiner öffentlichen API nicht, also hört VoiceOver auf iOS
die Meldung, die die Live-Region der Textzeile ankündigt, und keinen Zustand.

### Titel, Hilfetext und Fehler eines Feldes sind Inhalt

*Seit **0.2.0-preview.76***  <!-- eq:since 0.2.0-preview.76 symbol="bool TitleHidden" src="src/eQuantic.UI.Components" -->

```csharp
TextInput(_email, v => SetState(() => _email = v),
    title: Row(gap: Space.S1, children: [Icon(Icons.Mail), Text("Email")]),
    helper: Row(children: [Icon(Icons.Info), Text("We never share it.")]),
    error: _error)
```

`TextInput`, `FormInput`, `NumberInput`, `MoneyInput` und `DatePicker` nehmen `title:`, `helper:` und `error:` als
`VisualNode`, und ein String gilt weiterhin. Der Titel wird über dem Feld in der Rolle Label und in der
Sekundärfarbe gezeichnet, es sei denn, der Knoten nennt sein eigenes Aussehen. Hilfetext und Fehler werden in der
Textzeile gezeichnet. Der Titel benennt das Feld, und Hilfetext oder Fehler beschreibt es, und ein Titel, der eine
eigene Komponente ist (etwa eine `Row` mit einem `Icon` und einem `Text`), benennt das Feld mit den Wörtern, die er
zeichnet. Ein `Select` nimmt `hint:`, einen Knoten, für das, was sein geschlossenes Feld vor einer Wahl zeigt, und
zeichnet das lokalisierte Wort des SDK, wenn es keinen hat. Es hieß `placeholder:`. Ein `FileUpload` nimmt `title:`
und `hint:` als Knoten. Ein `Select` nimmt `title:`, `semanticLabel:` und `titleHidden:` wie die Felder.

### Ein Formular, das seine eigenen Beschriftungen zeichnet

*Seit **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="bool LabelHidden" src="src/eQuantic.UI.Components" -->

```csharp
Text("Delivery day", TypeRole.Label),
DatePicker(day, d => SetState(() => day = d), semanticLabel: "Delivery day", titleHidden: true),
```

Ein Formular, das seine Beschriftungen selbst anordnet, in einer eigenen Spalte oder neben jedem
Feld, würde den Titel eines Feldes ein zweites Mal zeigen. `titleHidden:` bei `TextInput`, `DatePicker` und
`DateTimePicker` (beide Titel) oder `TitleHidden` an der Komponente zeichnet nichts an der Stelle des Titels.
`semanticLabel:` ist der Name, der nie gezeichnet wird, ein String, und er benennt das Feld anstelle des Titels: Ein
Screenreader hört ihn einmal, so wie ein sehender Leser die Beschriftung einmal sieht. `TextInput`, `FormInput`,
`NumberInput`, `MoneyInput`, `DatePicker` und `TimePicker` nehmen `semanticLabel:`, und `DateTimePicker` nimmt
`dateSemanticLabel:` und `timeSemanticLabel:`. Es ist der Weg, ein Feld zu benennen, wenn ein Formular seine
Beschriftungen in einer eigenen Zelle zeichnet, etwa ein Raster aus Beschriftungen neben einem Raster aus Feldern, wo
ein `LabelPart` neben dem Feld jedes Feld erreichen würde.

Ein verborgener Titel zeichnet nichts, also braucht das Feld ein `semanticLabel`: Der Build lehnt einen verborgenen
Titel ohne eines ab, mit einer `InvalidOperationException`, die `semanticLabel` nennt.

### Ein Picker wird von seinem gezeichneten Titel benannt

*Seit **0.2.0-preview.76***  <!-- eq:since 0.2.0-preview.76 symbol="bool TitleHidden" src="src/eQuantic.UI.Components" -->

```csharp
TimePicker(_at, t => SetState(() => _at = t), title: "Pickup time", semanticLabel: "Pickup time")
DateTimePicker(_when, w => SetState(() => _when = w), dateTitle: "Day", timeTitle: "Time",
    dateSemanticLabel: "Pickup day", timeSemanticLabel: "Pickup time")
```

`TimePicker` nimmt `title:`, über dem Picker gezeichnet wie der Titel eines Feldes, und `semanticLabel:`, das sein
`label:` war und nie gezeichnet wurde. `DateTimePicker` nimmt `dateTitle:` und `timeTitle:`, über jeder Hälfte
gezeichnet, sowie `dateSemanticLabel:` und `timeSemanticLabel:`. Ein Picker wird von den Wörtern benannt, die sein Titel zeichnet, eine eigene Komponente eingeschlossen, im Web wie
auf Photon. `semanticLabel:` benennt ihn über dem Titel. Ein Picker mit keinem von beiden wird vom "Choose a time" des
SDK benannt, also wiederholt die App die Wörter des Titels nicht in `semanticLabel`.

### Ein Picker zeigt den Wert, der ihm übergeben wird

*Seit **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="class DevelopmentNotices" src="src/eQuantic.UI.Primitives" -->

```csharp
DatePicker(_day, day => SetState(() => _day = day), title: "Day")   // handed back what it reported
```

Ein `DatePicker`, ein `TimePicker` oder ein `DateTimePicker` zeigt den Wert, der ihm übergeben wird,
und meldet eine Wahl über `onChanged`, damit die Seite sie behält und zurückgibt. Eine Seite, die
den Tag behält und dem Picker `null` übergibt (`DatePicker(null, ChooseDay)`), sieht das Feld bei
jedem Neuzeichnen leer, während der Tag darunter gewählt bleibt. In der Entwicklung sagt der Picker
es: Die Konsole des Browsers und der Logger einer Photon-App in Development erhalten `A DatePicker
reported 7/17/2026 through onChanged and was drawn again with no date…`, einmal für jeden Fehler,
und ein `DateTimePicker` sagt es für den Zeitpunkt, nie wieder für seine Hälften. Eine
Produktionsseite sagt nichts und zahlt nichts dafür. *Wie löst Flutter das?* Ein Controller, den die
Seite besitzt; React sagt dasselbe von einem Input, das von kontrolliert zu unkontrolliert wechselt.

### Ein Kalender beginnt die Woche dort, wo die Anwendung es sagt

*Seit **0.2.0-preview.75***  <!-- eq:since 0.2.0-preview.75 symbol="DayOfWeek? firstDayOfWeek" src="src/eQuantic.UI.Components" -->

```csharp
DatePicker(day, d => SetState(() => day = d), title: "Delivery day", firstDayOfWeek: DayOfWeek.Monday)
```

Ein Kalender beginnt seine Wochen an dem Tag, den die Kultur nennt, und das ist der des CLDR: Sonntag in pt-PT und in den
Vereinigten Staaten, Montag in den meisten Ländern Europas. Eine Anwendung, deren Leser die Woche anders zählen, nennt den
Tag mit `firstDayOfWeek:` an `Calendar`, `DatePicker` oder `DateTimePicker`, ohne ihre Kultur zu ändern. Er beginnt die
Wochen des Gitters, überschreibt seine erste Spalte und begrenzt die Tasten Pos1 und Ende. Wird er weggelassen, gilt der Tag
der Kultur, wie zuvor.

### Auf einem Telefon steigt der Kalender einer Datumsauswahl in einem Sheet auf

*Seit **0.2.0-preview.75***  <!-- eq:since 0.2.0-preview.75 symbol="SheetOpener" src="src/eQuantic.UI.Components" -->

In einem Fenster, das schmaler als 600 dp ist, dem eines Telefons, öffnet ein `DatePicker` seinen Kalender in einem
`BottomSheet`, das vom unteren Rand aufsteigt, wo der Daumen es erreicht. Ab einem mittleren Fenster öffnet er sich im
Panel unter dem Feld, wie zuvor. Das SDK entscheidet nach der Größenklasse des Fensters, im Web und auf Photon, und die
Anwendung schreibt nichts: Das Feld bleibt bei jeder Breite tippbar, der Scrim, Esc und ein gewählter Tag schließen das
Sheet, und der Fokus kehrt zur Kalender-Schaltfläche zurück. Ein Screenreader liest das Sheet als „Choose date“: Ein
`BottomSheet` nimmt `label:` entgegen, seinen zugänglichen Namen, den auch jedes Sheet einer eigenen Anwendung übergeben kann.

### Der Zustand einer Checkbox ist ein Attribut, nie ihr Name

*Seit **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="SemanticCheck" src="src/eQuantic.UI.Native.Components" -->

`Checkbox` ist ein `role="checkbox"` und `Switch` ein `role="switch"`, jedes nennt seinen Zustand als
`aria-checked`, mit `"mixed"` für die unbestimmte Checkbox, und nur dort, ARIAs eigene Regel. Der
zugängliche NAME sagt, wofür das Control da ist, und er ändert sich nie, wenn der Zustand sich
ändert (ein Name, der umschaltet, liest sich wie ein anderes Control, das auftaucht). Nativ trägt der
Semantikbaum dieselbe Antwort (`SemanticCheck` Off/On/Mixed), die macOS auf den numerischen Wert von
`AXCheckBox` abbildet, sodass VoiceOver den Zustand **in der Sprache des Nutzers** ankündigt, und
darum haben die alten "Checked"/"On"-Zeichenketten das SDK ganz verlassen.

### Ein Slider sagt, was er hält

*Seit **0.2.0-preview.55***  <!-- eq:since 0.2.0-preview.55 symbol="record struct AdjustableValue" src="src/eQuantic.UI.Primitives" -->

Ein `Slider` nennt seinen WERT, nicht nur seinen Namen: `aria-valuenow`, `aria-valuemin` und
`aria-valuemax` im Web und den Wert des semantischen Knotens auf Photon, sodass VoiceOver und
TalkBack dieselbe Zeichenkette ankündigen. ARIA verlangt, dass `role="slider"` `aria-valuenow`
trägt, und jeder Slider vor dieser Version kündigte sein Label und nichts weiter an. Wenn die Zahl
nicht das ist, was ein Mensch sagen würde, sagt `valueText` es in Worten, und ein Reader kündigt
diese Worte ANSTELLE der Zahl an:

```csharp
Slider(budget, onBudget, valueText: "R$ 400");
```

Im Vokabular ist es `Adjustable.Value`, ein `RangeValue(Now, Min, Max)` mit einem optionalen `Text`,
und die Rolle folgt dem Wert: Ein `Adjustable` in seiner Standardrolle ist ein Slider, wenn es einen
hat, und eine `group`, wenn es keinen hat, und genau das ist ein fokussierbarer Container, den die
Pfeiltasten verstellen. Ein Wert auf `Tablist` oder `Radiogroup`, Rollen, die keinen tragen, wird
nicht ausgegeben.

### Eine Live-Region sagt, was sich gerade geändert hat

*Seit **0.2.0-preview.56***  <!-- eq:since 0.2.0-preview.56 symbol="class LiveRegion" src="src/eQuantic.UI.Primitives" -->

Manche Änderungen haben keinen Fokus, der sie trägt: Ein Toast erscheint, ein Banner tauscht seinen
Text, ein Filter lässt drei Ergebnisse, wo es vierzig waren. Ein Screenreader sagt zu all dem
nichts, es sei denn, die Region, die sich geändert hat, kündigt sich selbst an. `LiveRegion` umhüllt
den Teil, der sich ändert, und beide Realisierer sprechen sie: `aria-live` im Web (`polite`, oder
`assertive` für `LiveRegionUrgency.Assertive`) und der Ankündigungsplatz der nativen Semantik auf
Photon, und das ist, was VoiceOver und TalkBack lesen.

```csharp
LiveRegion(results, label: "Results");
```

`Banner` und `Toast` tragen schon eine, also wird, was sie sagen, angekündigt, ohne dass der Aufrufer
darum bittet. Die Ankündigung wird EINMAL JE ÄNDERUNG berechnet, aus dem Frame, in dem der Inhalt
gezeichnet wird, und nicht aus dem Semantik-Gang: Dieser Gang antwortet einer Plattformbrücke, wann
immer assistive Technik neugierig ist, was nie, einmal oder dreimal im selben Frame sein kann, und
eine Ankündigung, die daran hängt, würde sich eine Anzahl von Malen wiederholen, die niemand gewählt
hat.

### Ein Teilbaum wird als einer gehört, oder gar nicht

*Seit **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="class MergeSemantics" src="src/eQuantic.UI.Primitives" -->

Eine Zeile, die einen Schalter neben seine Beschriftung zeichnet, ist für einen Screenreader zwei Stopps: eine
Textzeile und ein Schalter ohne Namen. Und die Initialen, die ein Avatar zeichnet, werden vor dem Namen gelesen,
den die Zeile schon sagt. Zwei Hüllen sagen, was ein Leser hören soll, und keine zeichnet etwas oder fügt
Geometrie hinzu.

`MergeSemantics` macht seinen Teilbaum zu EINEM Stopp, benannt durch alles, was er in Lesereihenfolge sagt.
Steht ein Bedienelement darin, ist der Stopp das erste Bedienelement, mit seiner Rolle, seinem Wert und seinem
Zustand, und den Stopp zu drücken drückt es. Ohne Bedienelement ist der Stopp eine Gruppe, gleich benannt. Ein
zweites Bedienelement bleibt ein eigener Stopp. `ExcludeSemantics` nimmt seinen Teilbaum aus dem, was ein Leser
hört, im Web und auf jeder nativen Brücke, und `excluding: false` schaltet das ab, ohne den Baum zu ändern.

```csharp
MergeSemantics(Row(children: [Text("Wi-Fi"), Switch(_on, Toggle)]));   // one switch, named "Wi-Fi"
Row(children: [ExcludeSemantics(Avatar("JD")), Text("Jane Doe")]);      // the initials are not read
```

Hülle kein Bedienelement in `ExcludeSemantics`: wie das von Flutter verbirgt es alles, was es enthält, also
nimmt ein Bedienelement darin weiter Druck und Tab an, während kein Leser sagen kann, dass es da ist. Im Web
benennt sich der zusammengeführte Stopp mit `aria-labelledby` nach den Teilen, die er verbirgt, also berechnet
der Browser den Namen, und er ändert sich, wenn sich der Text ändert.

Ein Merge kann auch eine Überschrift sein. `MergeSemantics(child, headingLevel: 2)` macht den einen Halt zu einer
Überschrift dieser Ebene (1 bis 6, alles andere wirft), benannt nach dem, was sein Kind enthält, sodass ein Titel aus
einer Zeile mit Glyphe und Wort oder ein Logo mit Beschriftung EINE Überschrift ist. Das Web schreibt ein `h2`, wenn
das Kind nur zu Fließtext-Inhalt wird (Text, seine Läufe, eine Inline-Glyphe oder ein Inline-Bild), und ein `div` mit
`role="heading"` und `aria-level`, wenn es eine Box enthält; Photon schreibt einen statischen Text mit dieser
Überschriftenebene.

### Ein Teil benennt oder beschreibt, was neben ihm steht

*Seit **0.2.0-preview.75***  <!-- eq:since 0.2.0-preview.75 symbol="class LabelPart" src="src/eQuantic.UI.Primitives" -->

Ein Dialog, dessen Titel eine Zeile mit einem Symbol ist, oder ein Feld, dessen Beschriftung eine Komponente der App
ist, hat keinen String, den es als Namen geben könnte. `LabelPart` markiert den Teil, der sein nächstes Benennbares
BENENNT, und `DescriptionPart` den Teil, der es BESCHREIBT, was ein Leser nach dem Namen und dem Zustand hört. Keiner
von beiden zeichnet etwas, fügt Geometrie hinzu oder ist ein eigener Halt, also wird das, was sie enthalten, weiterhin
dort gelesen, wo es steht.

Die Benennbaren sind eine modale Ebene, ein Dialogpanel, eine `Group`, eine `LiveRegion`, ein `TextEntry` und ein
Kontrollkästchen, ein Optionsfeld oder ein Schalter. Ein Teil erreicht das nächste um sich herum, oder das einzige Feld
neben sich in derselben Spalte, also benennt die Beschriftung eines Felds das Feld und der Titel eines Dialogs den
Dialog. Ein Teil hat Vorrang vor dem String, den das Benennbare trägt, und der String bleibt sein Name, wenn der Teil
nichts sagt.

```csharp
Overlay(Column(children: [
    LabelPart(Row(children: [Icon(Icons.Warning), "Delete file?"])),   // names the dialog
    DescriptionPart("It cannot be undone."),                            // describes it
]));
Column(children: [LabelPart("Email"), TextEntry(_email, SetEmail), DescriptionPart("We never share it.")]);
```

Eine Spalte mit einer Beschriftung und zwei Feldern wird beim Zeichnen abgelehnt, auf jedem Ziel, statt das erste Feld
zu benennen: Geben Sie jedem Feld seine eigene `Column` oder `Group`. Ein Feld, das sein eigenes `Label` trägt, wird nur gegen Label-Teile beansprucht,
also benennt ein Titel daneben den Dialog um beide und nie ein Steuerelement weiter hinten. Ein `DescriptionPart` beschreibt es weiterhin, wenn es das einzige Steuerelement seines Knotens ist und kein näherer Teil es erreicht hat, also beschreibt die Beschreibung eines Dialogs, die im selben Knoten steht wie ein Feld, das sich selbst benennt, das Feld und nicht den Dialog. Im Web verweist das Benennbare mit `aria-labelledby`
und `aria-describedby` auf die Teile, also berechnet der Browser die Wörter und sie ändern sich mit dem Text; auf
Photon wird sein Halt durch den Text unter den Teilen benannt und beschrieben, und VoiceOver und TalkBack lesen die
Beschreibung nach dem Namen (TalkBack ab Android 9 bei einem Steuerelement, das kein Feld ist).

*Seit **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="bool namesContainer = false" src="src/eQuantic.UI.Components" -->

`LabelPart(title, namesContainer: true)` benennt nur den Container um den Teil, nie ein Steuerelement daneben: So
benennt der Titel eines Dialogs den Dialog, welche Felder auch in seiner Spalte stehen, wie Flutters
`Semantics(namesRoute: true)` die Route benennt. Der Konstruktor und die Fabrik nehmen es als Argument.

### Ein Teil bekommt einen eigenen Namen

*Seit **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="class Semantics" src="src/eQuantic.UI.Primitives" -->

Ein Glyph und eine Verzierung, die ein Builder für den aktuellen Krümel zeichnet, eine Bewertung als Sterne, ein
Status als farbige Form: Jedes davon ist ein Teil ohne eigene Wörter, und keiner der Wrapper oben kann es benennen. Ein
Steuerelement wird durch sein eigenes `Label` benannt, eine Gruppe durch `Group`, und ein Teil mit Wörtern wird durch
`MergeSemantics` als ein Halt gehört.

`Semantics` benennt es. Der Teil ist EIN Halt, ein Bild, das durch die Beschriftung benannt ist, und nichts, was er
zeichnet, wird darüber hinaus gehört. Er zeichnet nichts und fügt keine Geometrie hinzu, und eine leere Beschriftung
benennt nichts, also wird der Teil dann als das gelesen, was er enthält.

```csharp
Semantics(Row(children: [Icon(Icons.Heart), Icon(Icons.Heart), Icon(Icons.Heart)]), "Rated 3 of 5");   // one picture
Semantics(Row(children: [Avatar("JD"), Icon(Icons.CheckCircle)]), "Jane Doe, online");                   // the initials are not read
```

Im Web bekommt der Host des Teils `role="img"` mit der Beschriftung, denn einen Namen auf einem Element, dessen Rolle
keinen annimmt, liest niemand. Auf Photon ist sein Halt ein Bild in den Grenzen des Teils. Verwenden Sie ihn außerhalb
jedes Steuerelements, und umschließen Sie kein Steuerelement damit: Ein Steuerelement darin bekäme weiterhin einen
Druck und einen Tab, ohne dass ein Leser jemandem sagen könnte, dass es da ist. In einem `MergeSemantics` ist der Teil
eines der Wörter, die der Merge verbindet. Halten Sie ihn vorerst auch aus einem `LabelPart` und einem
`DescriptionPart` heraus: Photon liest einen benannten Teil unter den Wörtern, die einen Dialog, eine Gruppe oder ein
Feld benennen, noch nicht, das Web schon (#2096).

### Eine Navigation sagt, WO SIE SIND

*Seit **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="class DestinationSemanticsTests" src="tests/eQuantic.UI.Web.Tests" -->

Eine Leiste kündigte ihre drei Ziele identisch an, "Activity, button", "Search, button",
"Profile, button", weil das aktive eine Pille und ein Farbton war, was für einen Screenreader
überhaupt nichts ist. Es ist das eine Stück Zustand, für dessen Tragen eine Navigation existiert, und
keine der drei Schreibweisen, die das Vokabular hatte, konnte es sagen: Ein Ziel ist nicht GEDRÜCKT
(es schaltet nicht um), nicht ANGEHAKT (es wird nichts gewählt) und nicht AUSGEWÄHLT (ein Tab
wechselt ein Panel; ein Ziel wechselt, wo Sie SIND).

Also trat `PressableRole.Destination` dem Satz bei, und `Link.Current` daneben für das eigene
Navigationsidiom des Webs. `BottomNavigation`, `NavigationRail` und ein als `Selected` markiertes
`ListItem` nennen es für Sie; eine handgebaute Seitenleiste aus `Link`s sagt `Current = true` an
jenem, der zur Route passt.

- **Web**: `aria-current="page"`, und nur am aktuellen. `aria-current="false"` ist erlaubt, nutzlos
  und wird vorgelesen, also sind neun Links, die "nicht aktuell" ankündigen, schlimmer als Schweigen.
- **Native**: Der Semantikbaum trägt das Bit, und jede Brücke meldet es mit dem nächstliegenden Wort,
  das ihre Plattform hat: das `Selected`-Trait auf iOS, `accessibilitySelected` auf macOS, `Selected`
  in Androids Node-Info.
- **Tab-Reihenfolge**: Ein Ziel BEHÄLT seinen Tab-Stopp, anders als ein Tab oder ein Radio. Eine
  Navigation ist eine Liste von Links, kein Kompositum mit einem Einstiegspunkt, und wer die Tastatur
  nutzt und eine Leiste erreicht, erwartet, sie abzugehen.

### Tooltips erreichen die Tastatur, und Escape verwirft sie

*Seit **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="DescribesAnchor" src="src/eQuantic.UI.Primitives" -->

Tastaturfokus enthüllt einen `Tooltip` genau wie Hover (`:has(:focus-visible)`, focus-visible und
nicht focus-within, weil ein Tooltip, der bei jedem Mausklick aufspringt, im Weg ist), die Pille ist
eine echte `role="tooltip"`, auf die der Auslöser mit `aria-describedby` zeigt (ein Screenreader
hört den Hinweis nach dem Namen des Controls, ohne dass etwas enthüllt wird), und Escape verbirgt
einen enthüllten Tooltip, OHNE Zeiger oder Fokus zu bewegen, und das ist die Verwerfbarkeitsklausel
von WCAG 1.4.13. Den Auslöser zu verlassen hebt die Unterdrückung auf, der nächste Besuch enthüllt
also wieder: Esc ist ein "nicht jetzt", nie ein "nie wieder". Im Ruhezustand ist die Pille vor dem
Screenreader so verborgen wie vor dem Auge, auf jedem Ziel, sodass beim Durchgehen der Seite nie
eine eigene Zeile für sie kommt.

### Ein Auslöser sagt, ob er offen ist

*Seit **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="public bool? Expanded" src="src/eQuantic.UI.Primitives" -->

Ein gedrehter Chevron ist Farbe, und Farbe sagt assistiver Technik nichts. `Pressable.Expanded` nennt
die Aufklappung: `aria-expanded` im Web, das Aufgeklappt-Bit des nativen Semantikknotens (VoiceOvers
"expanded"/"collapsed" auf macOS). Und `null` zieht dieselbe Linie, die `Selected` zieht: "steuert
überhaupt keine Aufklappung" ist eine andere Antwort als "steuert eine, derzeit geschlossen". Die
Header des `Accordion`, das Feld des `Select` und der Auslöser des `Menu` nennen es alle.

### Menüs und Selects sprechen ihr ganzes Muster

*Seit **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="AnchorPanelRole" src="src/eQuantic.UI.Primitives" -->

Ein offenes `Menu` ist ein `role="menu"` aus `menuitem`-Reihen (deaktivierte Befehle eingeschlossen,
abgeblendet angekündigt statt verborgen), sein Auslöser trägt `aria-haspopup`/`aria-controls`. Ein
offenes `Select` ist das vollständige Combobox-Muster: Das FELD ist die `role="combobox"`, das Panel
eine `role="listbox"` aus numerierten `option`-Reihen, die `aria-selected` nennen. Und in beiden wird
die Tastaturhervorhebung, die die Pfeile bewegen und die sonst nur Farbe wäre, als
`aria-activedescendant` am Auslöser genannt, sodass ein Screenreader, der der Tastatur folgt, jeden
Schritt hört. Der Fokus selbst verlässt den Auslöser nie, und das ist die eigene Anordnung des
Combobox-Musters.

Ein `Select` wird durch sein `title` benannt, wie ein `TextInput`: über dem Feld in der Label-Rolle und der
Sekundärfarbe gezeichnet, auf Wunsch ein eigener Knoten, und der Combobox als ihr Name übergeben, sodass ein
Screenreader den Titel, die Rolle und die Auswahl hört, die das Feld zeigt, im Web wie auf Photon. Ein Screenreader
trifft die Wörter des Titels dort an, wo sie stehen, und dann die Combobox, die von ihnen benannt wird.
`semanticLabel:` ist ein String, der nie gezeichnet wird, und er benennt die Combobox über dem Titel. `TitleHidden`
(`titleHidden:` an der Factory) lässt den Titel für ein Formular, das seine Beschriftungen selbst anordnet, aus der
Zeichnung weg, und der Build verweigert einen versteckten Titel ohne `semanticLabel`. Ein Titel oder ein
`semanticLabel` nur aus Leerzeichen ist keiner. Eine Combobox wird nie aus ihrem Inhalt benannt, also hat ein
`Select` mit keinem von beiden keinen Namen: Geben Sie jedem einen Titel.

Ein `Select` gruppiert seine Optionen: `groups` nimmt `OptionGroup(label, options)`-Werte, gezeichnet nach den
ungruppierten `options` und jeweils unter ihrer Überschrift, die ein Screenreader als `role="group"` mit dem
Label als Namen ansagt. `selectedIndex`, `onChanged` und die Pfeile zählen in Lesereihenfolge über die Gruppen
hinweg, als eine einzige Liste, und halten nie an einer Überschrift an. Eine Gruppe mit leerem Label oder ohne Optionen wird nicht als Gruppe gezeichnet: Das `Select` umschließt keine und zeichnet keine Überschrift, sodass ein Screenreader nur ihre Optionen trifft. Die Überschrift ist ein `Text` mit `ExcludeFromSemantics`, den ein Screenreader übergeht (außer der Absatz enthält einen Link, der trotzdem gelesen wird), und der Name der Gruppe wird nur einmal gehört, als der der Gruppe selbst.

```csharp
Select(
    selectedIndex: i, onChanged: choose,
    groups:
    [
        new OptionGroup("Open", [.. open.Select(c => c.Name)]),
        new OptionGroup("Next", [.. next.Select(c => c.Name)]),
    ])
```

### Eingebaute Zeichenketten leben hinter einer Naht

*Seit **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol="class SdkStrings" src="src/eQuantic.UI.Components" -->

Keine Komponente verdrahtet eine an den Nutzer gerichtete Zeichenkette fest: die Verwerfen-Affordanzen,
der Suchplatzhalter, die Labels der Suchleiste lesen alle `SdkStrings`, die resx-gestützte Naht, die
die [Lokalisierungsspur](Localization-de) je Kultur füllt. Der Satz SCHRUMPFTE in preview.29: Die
alten Umschaltankündigungen ("Checked", "On") gingen, als der Zustand einer Checkbox in
`aria-checked` wanderte, weil die Plattform den Zustand in der Sprache des Nutzers ankündigt, was kein
resx von uns erreichen könnte.

## Typisierte Werte: ein Feld für jede Art von Wert

Ein Wert, der einen Typ hat, wird nie in ein freies Textfeld getippt. Das Feld sagt, was es annimmt,
und jedes Ziel gibt der Person die Tastatur, das automatische Ausfüllen und das Lesen, das diese Art
braucht.

### Ein Texteingabefeld sagt, welche Art von Wert es annimmt

*Seit **0.2.0-preview.70***  <!-- eq:since 0.2.0-preview.70 symbol="enum TextEntryKind" src="src/eQuantic.UI.Primitives" -->

`TextEntry.Kind` und das `kind:` von `TextInput` und `FormInput` ist ein `TextEntryKind`: `Text` (der
Standard), `Email`, `Phone`, `Url`, `Number`, `Decimal`, `SignedNumber` oder `SignedDecimal`.

```csharp
TextInput(email, v => SetState(() => email = v), "E-Mail", kind: TextEntryKind.Email)
new FormInput(form, "phone", "Telefon", kind: TextEntryKind.Phone)
```

| Art | Web | iOS | Android |
|---|---|---|---|
| `Email` | `inputmode="email"`, `autocomplete="email"` | Tastatur und Inhaltstyp `EmailAddress` | `TextVariationEmailAddress` |
| `Phone` | `type="tel"`, `autocomplete="tel"` | `PhonePad`, `TelephoneNumber` | `ClassPhone` |
| `Url` | `inputmode="url"`, `autocomplete="url"` | Tastatur und Inhaltstyp `Url` | `TextVariationUri` |
| `Number` | `inputmode="numeric"` | `NumberPad` | `ClassNumber` |
| `Decimal` | `inputmode="decimal"` | `DecimalPad` | `ClassNumber` mit `NumberFlagDecimal` |
| `SignedNumber` | `inputmode="text"` | `NumbersAndPunctuation` | `ClassNumber` mit `NumberFlagSigned` |
| `SignedDecimal` | `inputmode="text"` | `NumbersAndPunctuation` | `ClassNumber` mit `NumberFlagSigned` und `NumberFlagDecimal` |

Ein Wert ist keine Prosa: Jede Art außer `Text` schaltet Rechtschreibprüfung, Autokorrektur und
automatische Großschreibung ab. Das Web nimmt nie `type="email"` oder `type="number"`: Beide
verweigern die Auswahl-API, mit der die Laufzeit den Cursor eines automatisch fokussierten Feldes
setzt, und ein Zahlenfeld schreibt nur den invarianten Punkt. Ein verdecktes Feld behält die Tastatur
seiner Art (eine PIN ist eine `Number`, die verbirgt, was getippt wird), und ein mehrzeiliges Feld ist
Prosa, welche Art es auch hat. Das automatische Ausfüllen, das eine Art nicht mitbringt, ein Name oder
eine Postleitzahl, ist [#1762](https://github.com/eQuantic/equantic-ui/issues/1762).

### Eine Zahl, die unter null liegen kann

*Seit **0.2.0-preview.78***  <!-- eq:since 0.2.0-preview.78 symbol="SignedDecimal = 7" src="src/eQuantic.UI.Primitives" -->

Die Ziffern- und die Dezimaltastatur eines Telefons haben kein Minus, also kann ein iPhone eine
`Number` oder ein `Decimal` nicht unter null eingeben. Ein Feld, dessen Zahl negativ sein kann, eine
Korrektur, ein Saldo, eine Temperatur, ein Zinssatz, der unter null gefallen ist, nimmt ein
Vorzeichen: `SignedNumber` für eine ganze Zahl und `SignedDecimal` für eine mit Nachkommastellen,
Flutters `TextInputType.numberWithOptions(signed: true)`.

```csharp
TextInput(rate, v => SetState(() => rate = v), "Euribor (%)", kind: TextEntryKind.SignedDecimal)
```

iOS öffnet seine Tastatur für Ziffern und Satzzeichen, die die Ziffern, das Minus und beide
Dezimaltrennzeichen hat, wie es Flutters Embedder tut, und Android fügt seinen Ziffern das Vorzeichen
hinzu. Im Web öffnet kein `inputmode` auf einem iPhone eine Zifferntastatur mit Minus, also verlangt
das Feld die Texttastatur, deren Ziffernseite das Minus und die Trennzeichen hat, auf iOS wie auf
Android. `MoneyInput` und `NumberInput` nehmen die Art mit Vorzeichen von selbst, außer ihr `min` ist
null oder mehr: ohne `min` nehmen sie einen negativen Wert, also sagt ein Feld, das nie negativ ist,
`min: 0` (in 0.2.0-preview.78 behielt ein Feld ohne `min` die Zifferntastatur).

### Ein Präfix und ein Suffix neben dem Text

`TextInput` und `FormInput` nehmen ein `prefix` und ein `suffix`, im Kasten des Feldes vor und nach
dem Text gezeichnet, in der gedämpften Farbe, wie Flutters `InputDecoration.prefixText` und
`suffixText`. Neben einem Titel werden sie dort gelesen, wo sie stehen, nach dem Titel und vor der Eingabe. Nach einem `semanticLabel`
folgen sie ihm in Klammern: Ein Feld, das sein `semanticLabel` `Gewicht` nennt, mit dem Suffix `g`, wird als
`Gewicht (g)` angesagt.

### Geld: `MoneyInput` und `Currency`

*Seit **0.2.0-preview.70***  <!-- eq:since 0.2.0-preview.70 symbol="class MoneyInput" src="src/eQuantic.UI.Components" -->

Ein Geldbetrag ist eine ganze Zahl der kleineren Einheiten der Währung, ein `long`: Cent für den Euro.
`MoneyInput` nimmt einen solchen und eine `Currency`, mit ISO-Code, Symbol und Nachkommastellen.
`Currency.Euro`, `UsDollar`, `PoundSterling`, `BrazilianReal`, `SwissFranc` und `Yen` sind fertig, und
`new Currency("SEK", "kr", 2)` erzeugt eine weitere.

```csharp
MoneyInput(priceCents, v => SetState(() => priceCents = v), "Preis", Currency.Euro, min: 0)
```

- Es schreibt den Betrag so, wie die Kultur der Seite eine Zahl mit den Stellen der Währung schreibt
  (`1.234,50`), und setzt das Symbol auf die Seite, auf die die Kultur ihr eigenes setzt: `12,50 €` in
  pt-PT, `€ 12.50` auf Englisch. Das Getippte bleibt, wie es getippt wurde, bis das Feld verlassen
  wird, und der Fokus schreibt nichts um, also bleibt der Cursor, wo die Person getippt hat.
- Es öffnet die Dezimaltastatur, wenn sein `min` null oder mehr ist (ein Preis), und sonst eine
  Tastatur mit Minus (eine Korrektur, ein Saldo), und liest das Getippte in der Kultur, dann mit dem jeweils anderen
  von `.` und `,` als Dezimaltrennzeichen, weil die Tastatur eines Telefons das Trennzeichen des
  Geräts zeigt, das nicht das der Seite sein muss, dann mit den Tausendertrennzeichen der Kultur.
  Eine Lesung mit mehr Nachkommastellen, als die Währung hat, zählt nicht: `1,234` sind auf Englisch
  eintausendzweihundertvierunddreißig Euro, und in pt-PT ist es gar kein Betrag.
- Es gibt `OnChanged` den Betrag in kleineren Einheiten, sobald das Getippte einer innerhalb von
  `min` und `max` ist, und null, wenn das Feld geleert wird. Alles andere wird nicht weitergegeben,
  und das Feld sagt, was es erwartet, in den Zeichenketten des SDK. Ein `error` der App wird
  stattdessen gezeigt.

`Currency.Format(amount)` schreibt Geld, wie .NETs `C` es mit Symbol und Stellen der Währung schreibt,
für einen Preis, der anderswo auf der Seite steht, und `ToMajor` und `ToMinor` rechnen zwischen den
beiden Einheiten um.

### Eine ganze Zahl mit ihrer Einheit: `NumberInput`

*Seit **0.2.0-preview.70***  <!-- eq:since 0.2.0-preview.70 symbol="class NumberInput" src="src/eQuantic.UI.Components" -->

`NumberInput` nimmt ein `int?` und die Einheit daneben, auf der Zifferntastatur, mit `min` und `max`:

```csharp
NumberInput(days, v => SetState(() => days = v), "Lieferzeit", unit: "Tage", min: 1, max: 30)
```

Wo ein `Stepper` eine kleine Anzahl mit zwei Knöpfen weiterzählt, nimmt dieses die ganz getippte
Zahl: 250 g sind hier ein Wort und dort fünfzig Tipper. Es liest kein Tausendertrennzeichen, weil .NET
eines liest, wo es auch steht, und Englisch `2,5` wäre sonst fünfundzwanzig.

Außer sein `min` ist null oder mehr, nimmt es eine negative Zahl, eine Temperatur oder eine
Abweichung, und öffnet statt der Zifferntastatur eine Tastatur mit Minus (`SignedNumber`).

## Ein eigener Stil, und Builder für das, was sich wiederholt

*Seit **0.2.0-preview.73***  <!-- eq:since 0.2.0-preview.73 symbol="InputTheme? style" src="src/eQuantic.UI.Components" -->

*Die Eingaben und Auswahlen des Katalogs nehmen den Theme-Record ihrer Familie als `style`, wie die Listen.*

Jede Komponente unten nimmt den Konstruktorparameter `style:`, den die `UI`-Factory spiegelt. Er ist der
Slot-Record der Familie, mit dem `Merge` des Records über den Slot des Themes gelegt: Ein Member, das die Instanz
setzt, gewinnt, und eines, das sie null lässt, bleibt das des Themes.

| Record der Familie | Komponenten |
|---|---|
| `InputTheme` | `TextInput`, `FormInput`, `NumberInput`, `MoneyInput`, `SearchField`, `Select`, `FileUpload`, `TimePicker`, `DatePicker`, `DateTimePicker` |
| `SegmentedTheme` | `SegmentedControl`, `Stepper`, `CultureSwitcher` |
| `CalendarTheme` | `Calendar` |

```csharp
TextInput(name, v => SetState(() => name = v), "Name", style: new InputTheme { Radius = 2 })
Calendar(day, v => SetState(() => day = v), style: new CalendarTheme { CellSize = 44 })
```

- **Ein Kalender neben dem Feld.** `DatePicker` und `DateTimePicker` nehmen außerdem `calendarStyle:`, ein
  `CalendarTheme` für das Kalenderpanel, das sie öffnen. Ihr `style` ist der des Feldes.
- **Weitergereicht.** `FormInput`, `NumberInput` und `MoneyInput` reichen ihren `style` an das `TextInput` weiter,
  das sie zeichnen.
  `DateTimePicker` reicht `style` an seine Datums- und Zeitfelder weiter und `calendarStyle` an den Kalender des
  Datumsfelds. `CultureSwitcher` setzt ein `SegmentedControl` oder ein Menü zusammen und reicht seinen `style` an
  seine Segmente weiter.
- **Eigene Optionen und Segmente.** `Select` nimmt `optionBuilder` und `SegmentedControl` nimmt `segmentBuilder`,
  jeweils ein `Func<int, VisualNode>`. Bei einem `Select` ist der Index der flache Index über die Gruppen. Was der
  Builder zurückgibt, wird im Chrome des Teils selbst gezeichnet, und der Text der Option oder des Segments bleibt
  sein zugänglicher Name.

```csharp
Select(options: Names, selectedIndex: chosen, onChanged: i => SetState(() => chosen = i),
    optionBuilder: i => Text(Names[i]))
SegmentedControl(Modes, mode, i => SetState(() => mode = i), segmentBuilder: i => Text(Modes[i]))
```

## Ein eigener Stil, und Builder für die Navigation

*Seit **0.2.0-preview.74***  <!-- eq:since 0.2.0-preview.74 symbol="NavigationTheme? style" src="src/eQuantic.UI.Components" -->

*Die Navigationsfamilie nimmt ihren Theme-Record als `style` und Builder für das, was sie wiederholt.*

`Tabs`, `AppBar`, `BottomNavigation`, `NavigationRail`, `Breadcrumb`, `Pagination` und `PageIndicator` nehmen
jeweils den Konstruktorparameter `style:`, den die `UI`-Factory spiegelt. Er ist ein `NavigationTheme`, mit dem
`Merge` des Records über das des Themes gelegt: Ein Member, das die Instanz setzt, gewinnt, und eines, das sie
null lässt, bleibt das des Themes. Ein einziger Record gestaltet die ganze Familie. `Pagination` reicht den
zusammengeführten Slot an die Seitenzellen und die Auslassungspunkte weiter, die es zeichnet; seine Schritte
Zurück und Weiter sind `Button`s und behalten den Record des Buttons selbst.

- **Builder.** Was die Familie wiederholt, zeichnet ein `Func<int, VisualNode>` über den Index des Teils: `Tabs`
  nimmt `tabBuilder` (der Index in `labels`), `BottomNavigation` und `NavigationRail` nehmen
  `destinationBuilder` (der Index in `items`, gezeichnet unter der Pille, die Glyphe, Badge und Auswahl hält)
  und `Breadcrumb` nimmt `crumbBuilder` (der Index in `crumbs`). Die Komponente behält ihr Chrome (den Indikator
  des Tabs, die Pille des Ziels, die Trenner und Links) und reicht dem Inhalt ihre Farbe und ihre Schrift, sodass
  ein Builder, der `Text(labels[i])` zurückgibt, wie der Tab zeichnet. Der Text des Teils bleibt sein
  zugänglicher Name, ein reines Icon-Element benennt sich also mit dem `label` des Icons. `AppBar`,
  `Pagination` und `PageIndicator` wiederholen nichts von Ihnen und nehmen keinen Builder.
- **Drei neue Factories.** `Breadcrumb`, `Pagination` und `PageIndicator` waren nur mit `new` erreichbar; jedes
  hat nun die `UI`-Factory, die seinen Konstruktor spiegelt. In einer Datei, die die deklarative Oberfläche
  importiert, verdecken sie den Namen ihrer Typen: Schreiben Sie ihre Statics über den Namensraum
  (`eQuantic.UI.Components.Pagination.Window`).

```csharp
Tabs(sections, chosen, i => SetState(() => chosen = i), style: new NavigationTheme { TabHeight = 56 })
Tabs(sections, chosen, i => SetState(() => chosen = i), tabBuilder: i => Text(sections[i]))
NavigationRail(destinations, page, Go, style: new NavigationTheme { RailBorderWidth = 0 },
    destinationBuilder: i => Text(destinations[i].Label, TypeRole.Label))
Breadcrumb(path, crumbBuilder: i => i == 0 ? Icon(Icons.Person, label: "Konto") : Text(path[i].Label))
```

## Die Navigation nimmt deinen eigenen Inhalt

*Seit **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="VisualNode? SelectedIcon" src="src/eQuantic.UI.Components" -->

Titel, `leading`-Slot und Aktionen eines `AppBar` sind Knoten, wie Flutters `AppBar(leading:, title:, actions:)` sie
nimmt: ein Text, eine Zeile aus Glyphe und Wort, ein Logo, ein Avatar oder eine Schaltfläche. Ein String ist ein Knoten,
also kompiliert `AppBar("Inbox")` weiterhin, und `AppBar(Text("Inbox"))` sagt dasselbe. Die Leiste behält ihr Chrome und
gibt dem Titel ihre Farbe, ihren Typ und eine einzige Zeile, und allem, was sie zeichnet, ihre Tinte und die Icongröße,
sodass ein übergebener Knoten so gezeichnet wird, wie es der String wurde. Aktionen sind beliebige Knoten, und die Leiste
begrenzt nichts: Materials Empfehlung von drei, dann ein Überlaufmenü, bleibt als Empfehlung im Dokumentationskommentar,
und der Konstruktor wirft bei einer vierten nicht mehr.

Der Titel bleibt die Überschrift der Ebene 1 des Bildschirms, was auch immer er enthält: Die Leiste hüllt ihn in
`MergeSemantics(title, headingLevel: 1)`, sodass ein Leser eine Überschrift hört, die nach dem benannt ist, was der
Titel sagt, und kein Text darin eine eigene Überschrift ist. Ein `NavItem` ist `NavItem(VisualNode Icon, string Label, VisualNode? SelectedIcon = null)`:
Seine Icons sind Knoten, also passt die Glyphe eines Pakets, ein Avatar oder ein Bild in ein Ziel. `BottomNavigation`
und `NavigationRail` zeichnen den Knoten in die Pille und geben ihm den Farbton und die Icongröße, die sie der Glyphe
gaben. Nichts wandelt einen `Icons`-Wert in einen Knoten um: Schreibe `Icon(Icons.Mail)`. `NavigationRail` nimmt
`leading` im Konstruktor, nach `destinationBuilder`.

```csharp
AppBar(Text("Inbox"), actions: [
    IconButton(Icon(Icons.Search), "Search", onPressed: Search),
    Avatar("JD", name: "Jane Doe")])
AppBar(Row(gap: Space.S2, children: [Icon(Icons.Mail), Text("Inbox")]))   // one level-1 heading, named "Inbox"
new NavItem(Icon(Icons.Heart), "Saved", SelectedIcon: Icon(Icons.HeartFilled))
NavigationRail(items, page, Go, leading: Avatar("JD"))
```

## Ein eigener Stil für Listen, Karten und Tabellen

*Seit **0.2.0-preview.76***  <!-- eq:since 0.2.0-preview.76 symbol="TableTheme? style" src="src/eQuantic.UI.Components" -->

*Die Listen, die Karte und die Tabellen nehmen den Theme-Datensatz ihrer Familie als `style`, und eine Tabelle
Builder für ihre Überschriften und ihre Zellen.*

| Datensatz der Familie | Komponenten |
|---|---|
| `ListTheme` | `ListItem`, `List`, `ListDetail`, `Divider`, `Accordion`, `SwipeableRow` |
| `CardTheme` | `Card` |
| `TableTheme` | `Table`, `DataTable` |

Jede nimmt einen Konstruktorparameter `style:`, mit dem `Merge` des Datensatzes über den Slot des Themes gelegt: ein
Mitglied, das die Instanz setzt, gewinnt, und eines, das sie null lässt, bleibt das des Themes. Die `UI`-Factories
von `Card`, `Divider`, `ListItem` und `ListDetail` spiegeln ihn, und die anderen werden mit `new` geschrieben.

- **Der Stil einer Liste erreicht ihre Zeilen.** Eine `List` hält Zeilen, die Sie gebaut haben, und ein
  `ListDetail` Bereiche, die Sie gebaut haben, also legt jede ihren Stil über den Listen-Slot des Themes für alles,
  was sie enthält, durch ein `Theme` für den Teilbaum: eine Zeile, die keinen Stil nennt, nimmt den der Liste, und
  der eigene `style` einer Zeile gewinnt weiterhin. Ein `Accordion` gibt seinen Stil an die Trennlinien zwischen
  seinen Abschnitten weiter.
- **Eigene Überschriften und Zellen.** `Table` nimmt `headerBuilder`, ein `Func<int, VisualNode>` über den Index
  einer Spalte, und `cellBuilder`, ein `Func<int, int, VisualNode>` über den einer Zeile und den einer Spalte, und
  `DataTable` nimmt `headerBuilder`. Die Tabelle behält das Raster, den Innenabstand und das Hover, und in einer
  Datentabelle den Druck, der sortiert, mit seinem Chevron, das Verschieben der Spalte und ihren Griff zum Ändern der
  Breite. Der Name einer Spalte bleibt der Name, unter dem ihr Sortierdruck gelesen wird („Sort by Amount“), und ein
  Inhalt, der keine Farbe nennt, nimmt die der Überschrift, die der sortierten Spalte für die sortierte Spalte. Die
  Großschreibung, in der eine Datentabelle ihre Überschriften schreibt, gehört dem Spaltennamen: der Inhalt eines
  Builders wird gezeichnet, wie Sie ihn geschrieben haben.
- **`TableView`** baut nur die sichtbaren Zellen, jede aus Ihrem Zellen-Builder, und hat kein eigenes Aussehen zum
  Gestalten.

```csharp
ListItem("Inbox", "3 new", style: new ListTheme { ItemHeight = 60 })
new List(rows, style: new ListTheme { DividerColor = brand })
Card(body, CardKind.Outlined, style: new CardTheme { BorderWidth = 2 })
new Table(columns, cells, cellBuilder: (r, c) => c == 1 ? Icon(Icons.Check) : Text(cells[r][c]))
new DataTable(columns, rows, headerBuilder: i => Row(gap: 4, children: [Icon(Icons.Info), Text(columns[i].Header)]))
```

## ListView: die recycelnde Liste

Eine Liste, die nur die Reihen BAUT, die Sie sehen können: Geben Sie ihr eine Anzahl, eine feste
Ausdehnung je Element und einen Builder je Index, und sie materialisiert das sichtbare Fenster plus
einen Overscan-Rand. Der Rest der Liste sind zwei Abstandshalter, sodass das Layout (und die
Scrollleiste) die wahre Inhaltshöhe sehen, während zehntausend Reihen kosten, was ein Bildschirm
kostet. Write-once: Dasselbe C# läuft auf Photon und im Web.

```csharp
new ListView(count: 10_000, itemExtent: 44, itemBuilder: i => RowFor(i))
{
    Width = SizeValue.Fill,
    Height = SizeValue.Fill,   // die Liste ist ein FENSTER, geben Sie ihr eines
}
```

Das Fenster konvergiert statt zu blockieren: Der erste Frame baut gegen eine Viewport-Vermutung, der
realisierte Frame meldet den wahren Viewport und Versatz über die Ausgangskanäle der ScrollView
(`OnScrolled` / `OnViewportChanged`, auf beiden Zielen verdrahtet), und der nächste Frame baut das
korrigierte Fenster. Pixel scrollen ohne Neuaufbau; der Zustand ändert sich nur, wenn eine Reihe den
Overscan-Rand überschreitet. Umfang (v1): vertikale Listen mit festem `ItemExtent`; variable
Ausdehnungen sind nicht enthalten.

Layout-Regeln, die Fenster überall funktionieren lassen (SDK-Invarianten, keine Pflichten der
Anwendung):

- Der `#app`-Rahmen der Anwendungs-Shell hat EXAKTE Viewport-Höhe (`height: 100dvh`, grid, Kinder
  mit `min-height: 0`): Eine APP-Seite (Wurzel mit `Height = Fill`) löst sich zu genau einem Viewport
  auf und scrollt intern; eine DOKUMENT-Seite (Wurzel mit automatischer Höhe) läuft über den Rahmen
  hinaus, und der Body scrollt, wie ein Dokument es immer tut.
- Eine `ScrollView` ohne ausdrückliche `Height` ist im Web standardmäßig `height: 100%`, weil eine
  Scroll-Ansicht das Fenster IST, das ihr Elternteil ihr gibt, nie ihr Inhalt (native Parität: Der
  Realisierer gibt ihr Layout-Grenzen und beschneidet immer). Auf Photon nimmt eine Scroll-Ansicht, die
  sich auf einer Achse an ihren Inhalt anschmiegt, die ihr Elternteil streckt, die gestreckte Größe an,
  wie dieses `height: 100%` es tut.
- Eine `ScrollView` mit `FillViewport` streckt ihren Inhalt auf beiden Achsen bis zu ihrem Viewport, und
  der Inhalt scrollt nur dort, wo er länger ist; eine Größe, die der Inhalt nennt, eine feste oder die des
  Fensters, bleibt. Entschieden wird das im Layout, das den Viewport bemisst, nie zurückgemeldet: Das Web macht den
  Scroller zu einer Flex-Zeile auf seiner Achse und sein Kind zu einem wachsenden Element, über seiner
  Inhaltsbox, sodass eine Scrollleiste, die Platz einnimmt, nie als freier Raum zählt, und Photon misst
  das Kind erneut in der Größe des Viewports. Flutter schreibt dasselbe mit einem `LayoutBuilder` und
  einem `ConstrainedBox(minHeight:)`. Ein begrenzter `CodeEditor` nutzt es auf seinen beiden
  Scroll-Ansichten. *Seit 0.2.0-preview.66*.
- Die Hydration übernimmt die `data-eq-*`-Marker des Frameworks aus dem Client-Baum, weil SSR
  clientseitige Identitäten nicht kennen kann, und die späteren Durchgänge finden ihre Elemente
  daran.

## CustomScrollView und SliverList: eine Scrollansicht aus Listen

*Seit **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="class CustomScrollView" src="src/eQuantic.UI.Components" -->

Eine Scrollansicht, die aus Slivers entlang einer Achse besteht. Sie ordnet sie der Reihe nach an, jeden nach den Ausdehnungen der vorherigen. Jeder Sliver baut nur, was er zeigt, plus `cacheExtent` Punkte jenseits jedes Rands (standardmäßig 250). Der Inhalt behält die ganze Ausdehnung jedes Slivers, die Bildlaufleiste stimmt also.

`SliverList(count, itemBuilder, itemExtent: …)` oder `SliverList(count, itemBuilder, itemExtentBuilder: i => …)`: genau eine der beiden Ausdehnungen, sonst wird eine Ausnahme geworfen. Sie baut nur die sichtbaren Elemente und den Cache darum und findet sie durch Arithmetik über die Ausdehnungen, die die App angibt. Sie misst nie ein Element.

Slivers haben keine Factory. Sie werden mit `new` geschrieben, als Teile eines Protokolls, wie die Layout-Delegates.

```csharp
// Two lists in one scroll view: a fixed extent, then an extent that depends on the item.
CustomScrollView(
    slivers:
    [
        new SliverList(count: 5_000, itemBuilder: i => RowFor(i), itemExtent: 44),
        new SliverList(count: 800, itemBuilder: i => SectionFor(i),
            itemExtentBuilder: i => i % 10 == 0 ? 64 : 40),
    ],
    width: SizeValue.Fill,
    height: SizeValue.Fill,
    cacheExtent: 250)
```

Der eigene Sliver einer App leitet von `Sliver` ab und setzt das Protokoll um:

```csharp
// An app's own sliver: it states its geometry, then builds what that geometry says is shown.
public sealed class Banner : Sliver
{
    private const float Extent = 120;

    public override SliverGeometry Layout(SliverConstraints constraints, SliverContext context) =>
        new(ScrollExtent: Extent,
            PaintExtent: Math.Clamp(Extent - constraints.ScrollOffset, 0, constraints.RemainingPaintExtent),
            FirstBuilt: 0, LastBuilt: 0);

    public override VisualNode Build(SliverConstraints constraints, SliverContext context) =>
        Box(new BoxStyle { Width = SizeValue.Fill, Height = SizeValue.Fixed(Extent), Background = context.Theme.Surface },
            Text("Welcome"));
}
```

- `SliverGeometry Layout(SliverConstraints, SliverContext)` gibt die Ausdehnung des Slivers an und was er baut.
- `VisualNode Build(SliverConstraints, SliverContext)` baut ihn.
- `SliverConstraints(ScrollOffset, Overlap, RemainingPaintExtent, RemainingCacheExtent, ViewportExtent, CacheExtent)` ist, was die Ansicht übergibt. `Overlap` ist, wie viel vom Anfang des Viewports die angehefteten Header vor dem Sliver bedeckt halten: Ein eigener Header, der sich anheftet, bleibt unter ihnen, indem er sich dort anheftet.
- `SliverContext(Theme)` wird zusammen mit den Constraints an jedes `Layout` und `Build` übergeben, für alle Sliver der Ansicht derselbe: das Theme, in dem die Ansicht baut, von dem die Ausdehnung eines Slivers abhängen darf, wie die Toolbar-Höhe einer Leiste die des Themes ist. Ein Sliver, der andere hält, ruft ihre mit dem Kontext auf, den er erhalten hat.
- `SliverGeometry(ScrollExtent, PaintExtent, FirstBuilt, LastBuilt, MaxScrollObstructionExtent, Inner)` ist, was der Sliver antwortet. `MaxScrollObstructionExtent` ist, wie viel vom Anfang des Viewports der Sliver bedeckt hält, so weit die Ansicht auch scrollt (ein angehefteter Header antwortet sein `minExtent`), und die Ansicht addiert es zum `Overlap` der folgenden Sliver. `Inner` sind die Geometrien der Sliver, die eine Gruppe ausgelegt hat. Die letzten drei haben Standardwerte, ein Sliver ohne sie sagt also nichts.

Die Ansicht baut nur neu, wenn sich der gebaute Bereich eines Slivers verschiebt, auch der eines Slivers in einer Gruppe.

`ListView` ist ein `CustomScrollView` aus einer einzigen `SliverList`. Sie wird genau wie vorher benutzt.

Der Unterschied zu Flutter: Das Protokoll läuft im Build-Durchlauf der Scrollansicht, aus dem Versatz und dem Viewport, die der realisierte Frame meldet, nicht im Layout. Eine Liste, deren Elemente sich selbst messen, wird nicht unterstützt. Raster und Boxen folgen.


## SliverPersistentHeader, SliverMainAxisGroup und SliverAppBar: Header, die sich anheften und einklappen

*Seit **0.2.0-preview.81***  <!-- eq:since 0.2.0-preview.81 symbol="class SliverAppBar" src="src/eQuantic.UI.Components" -->

Drei Sliver eines `CustomScrollView` für die zwei Dinge, die jeder Detailbildschirm und jede gruppierte Liste verlangt: eine App-Leiste, die sich zu einer angehefteten Toolbar einklappt, und ein Abschnitts-Header, der über seinem eigenen Abschnitt bleibt und an dessen Ende hinausgeschoben wird. Sie laufen im Web und auf Photon und werden mit `new` geschrieben, wie `SliverList`.

```csharp
CustomScrollView(slivers:
[
    new SliverAppBar(
        title: "Field guide",
        actions: [IconButton(Icon(Icons.Search), "Search")],
        flexibleSpace: new FlexibleSpaceBar(background: Image("/guide/cover.jpg", width: 1200, height: 400)),
        expandedHeight: 200,
        pinned: true),
    .. families.Select(family => new SliverMainAxisGroup(
    [
        new SliverPersistentHeader(SectionTitle(family.Name), maxExtent: 40, pinned: true),
        new SliverList(family.Species.Count, i => SpeciesRow(family.Species[i]), itemExtent: 56),
    ])),
])
```

**`SliverPersistentHeader(child, maxExtent, minExtent, pinned)`** belegt `maxExtent` entlang der Achse. Angeheftet klappt er beim Scrollen auf `minExtent` ein und bleibt am Anfang des Viewports, unter den Headern davor. Nicht angeheftet klappt er ein und scrollt dann mit dem Inhalt weg. `minExtent` ist standardmäßig `maxExtent`, ein Header, der nicht einklappt. Die Ausdehnungen gibst du an, wie die einer `SliverList`: Der Sliver misst sein Kind nie. Eine Ausdehnung unter null oder ein `minExtent` über `maxExtent` wirft dort, wo es geschrieben wird.

**`SliverMainAxisGroup(slivers)`** ist ein Abschnitt: seine Sliver nacheinander ab seinem Anfang ausgelegt. Ein darin angehefteter Header bleibt über den eigenen Slivern der Gruppe und wird losgelassen, wenn die Gruppe endet, sodass der Header des nächsten Abschnitts seinen Platz einnimmt. Eine Gruppe, die ganz vor oder hinter Ansicht und Cache liegt, baut nichts, eine lange Liste von Abschnitten kostet also nur die in Reichweite.

**Ein Abschnitts-Header heftet sich unter der Leiste an**, ohne dass du ein Argument angibst. Jeder Sliver erhält das `Overlap` der Header, die vor ihm angeheftet sind, und ein Header heftet sich dort an: Im Beispiel hält der Header der Familie unter der Toolbar der Leiste, nicht dahinter.

**`SliverAppBar(title, leading, actions, flexibleSpace, expandedHeight, pinned, style)`** ist eine App-Leiste, die einklappt. Sie belegt `expandedHeight` oder die Höhe ihrer Toolbar, wenn diese größer ist, und klappt auf die Toolbar ein. Die Toolbar, der `leading`-Platz und die Aktionen, bleibt oben in der Ansicht, während die Leiste einklappt, und geht mit dem Ende der Leiste, wenn sie nicht angeheftet ist. Die Höhe der Toolbar, die Füllung der Leiste, ihre Erhöhung nach dem Einklappen und das Aussehen des Titels kommen vom Navigations-Slot des Themes, wie bei einer `AppBar`, mit `style` darüber. Angeheftet bleibt die Leiste nach dem Einklappen; nicht angeheftet scrollt sie weg.

Die Leiste hat EINEN Titel, `title`, und er ist in jeder Phase des Einklappens die einzige Überschrift der Ebene 1 des Bildschirms. Mit einem flexiblen Bereich wird er am unteren Anfang der ausgeklappten Leiste gezeichnet, `expandedTitleScale`-mal so groß, und schrumpft in die Toolbar, während die Leiste einklappt. Ohne einen bleibt er in der Toolbar. Die Toolbar ist ein angehefteter Header, der in dem der Leiste verschachtelt ist, sie bleibt also durch Layout oben und nicht durch ein Aussehen: Ihre Schaltflächen sind dort, wo sie gezeichnet werden, für einen Zeiger und für einen Screenreader gleichermaßen.

**`FlexibleSpaceBar(background, collapseMode, expandedTitleScale)`** sagt, was die Leiste hinter der Toolbar füllt und wie es sich bewegt. Der Hintergrund blendet aus, während die Leiste einklappt, und `collapseMode` ist, wie er dabei wandert:

| `CollapseMode` | Der Hintergrund |
|---|---|
| `Parallax` (Standard) | folgt dem Scrollen mit einem Viertel der Geschwindigkeit |
| `Pin` | scrollt mit der Leiste weg |
| `None` | bleibt dort, wo die Ansicht beginnt, während die Leiste darüber einklappt |

`expandedTitleScale` ist standardmäßig 1.5 und nie kleiner als 1: Ein ausgeklappt kleiner als eingeklappt gezeichneter Titel würde beim Einklappen wachsen, eine kleinere Skalierung wirft daher. Eine `FlexibleSpaceBar` ist ein Objekt, das die Leiste liest, und kein Knoten, und sie nimmt keinen eigenen Titel.

Das Aussehen eines Einklappens ist `BoxStyle.Collapsed`, ein Diff, in den die Box überblendet, je weiter ihr Header eingeklappt ist, ohne dass etwas neu gebaut wird ([Styling](Styling-de#eine-box-die-dem-einklappen-ihres-headers-folgt)). Die Leiste nutzt es für ihren Titel, ihren Hintergrund und ihren Schatten, und ein Header, den du schreibst, nutzt es für das, was du darin zeichnest:

```csharp
new SliverPersistentHeader(
    Box(new BoxStyle { Background = theme.Surface, Collapsed = new StyleDiff { Elevation = 2 } }, SectionTitle("Herons")),
    maxExtent: 96, minExtent: 48, pinned: true)
```

Der eigene Sliver einer App erhält den `SliverContext` der Ansicht neben seinen Constraints und gibt ihn an die Sliver weiter, die er hält:

```csharp
// A sliver that wraps another: the context it was given goes down with the constraints.
public sealed class Framed(Sliver inner) : Sliver
{
    public override SliverGeometry Layout(SliverConstraints constraints, SliverContext context) =>
        inner.Layout(constraints, context);

    public override VisualNode Build(SliverConstraints constraints, SliverContext context) =>
        Box(new BoxStyle { Padding = EdgeInsets.All(8) }, inner.Build(constraints, context));
}
```

Die Unterschiede zu Flutter. Es gibt keinen `SliverPersistentHeaderDelegate` und keinen Builder des Schrumpf-Versatzes: Flutter baut den Header bei jedem Scroll-Frame neu, was hier alle Sliver der Ansicht neu bauen würde, daher wird das Aussehen deklariert und verfolgt. Was ein Builder könnte und ein Diff nicht, ein anderes Kind bei einer Schrumpfung wählen oder entlang einer Kurve ausblenden, wird nicht angeboten: Zwei Ebenen mit gegenläufiger Deckkraft leisten das Erste. Der Hintergrund blendet linear über das ganze Einklappen aus, wo Flutter ihn über die letzte Toolbar-Höhe ausblendet. `floating` und `snap`, eine Leiste, die bei jedem Scrollen zum Anfang hin zurückkehrt, kommen in eigenen Releases (#2158, #2159).

Die `AppBar`, die kein Sliver ist, nimmt `Scrolled` nicht mehr: Sie folgt dem Header, in dem sie steht ([Upgrading](Upgrading#to-020-preview81)).

## ContextTarget und ContextMenu: ein Menü, überall angefragt

*Seit **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="class ContextTarget" src="src/eQuantic.UI.Primitives" -->

Ein `ContextTarget` umschließt jeden Knoten, eine Zeile, eine Karte, einen Absatz oder ein Diagramm, und hört,
wenn eine Person sein Menü verlangt: ein Rechtsklick (ein Control-Klick auf dem Mac), ein Finger, der eine halbe
Sekunde stillhält, oder die Menütaste oder Umschalt+F10 mit dem Fokus darin. `onRequested` erhält eine
`ContextRequest`, deren `At` angibt, wo der Zeiger verlangt hat, in der eigenen Box des Ziels, oder null, wenn es
die Tastatur war. Ziele verschachteln sich, und nur das innerste antwortet; ein deaktiviertes antwortet nichts, und ein Textfeld in einem Ziel behält sein eigenes Menü. Im Web bleibt das
eigene Menü des Browsers nur dort aus, wo ein Ziel antwortet.

`ContextMenu` ist die fertige Komposition: das Panel, die Tasten und die Auswahl des `Menu`, geöffnet dort, wo der
Zeiger verlangt hat, oder unter dem Kind, wenn es die Tastatur war.

```csharp
ContextMenu(
    FileCard(file),
    [new MenuItem("Rename"), new MenuItem("Delete") { Destructive = true }],
    index => Run(file, index))
```

Für ein anderes Aussehen setzen Sie die Bausteine zusammen, aus denen es besteht: ein `ContextTarget` unter einem
`Anchored`, dessen `At` der Punkt der Anfrage ist, öffnet dort jedes Panel.

In einem Komposit, das den Fokus auf seinem einen Halt hält und sein aktives Element benennt (ein Baum, ein Raster),
erreichen die Menütaste und Umschalt+F10 das Ziel um dieses Element: ein `ContextTarget` je Zeile gibt jeder Zeile
eines Baums ihr eigenes Menü.

Umfang: die eigene „Menü anzeigen“-Aktion eines Screenreaders wird noch nicht angeboten, und ein Panel klappt am
Fensterrand nicht um.

## Listener: der rohe Zeiger über jedem Teilbaum

*Seit **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="class Listener" src="src/eQuantic.UI.Primitives" -->

Ein `Listener` umschließt einen beliebigen Knoten und hört den Zeiger über ihm, in seinen eigenen Koordinaten:
`onPointerDown`, `onPointerMove`, `onPointerUp`, `onPointerCancel`, `onPointerHover` (eine Maus oder ein Stift ohne
gedrückte Taste, nie ein Finger) und `onPointerScroll` (ein Mausrad oder ein Trackpad). Jeder bekommt ein
`PointerEvent` mit der `Position` in der Box des Listeners, der `Kind` des Geräts, den gedrückten `Buttons`
(`PointerButtons`, die Konstanten von Flutter), den `Modifiers`, welcher `Pointer` es ist, und dem `ScrollDelta`
eines Bildlaufs. Ein Druck wird bis zum Loslassen oder Abbrechen verfolgt, wohin er auch geht, sodass ein Ziehen,
das die Box verlässt, weiter gehört wird. Ein Listener hört nur zu: ein Button darin lässt sich weiter drücken, und
eine scrollbare Ansicht scrollt weiter.

`behavior` sagt, wo er hört, wie Flutters `HitTestBehavior`. `DeferToChild`, der Standard, hört nur dort, wo sein
Kind zeichnet oder antwortet (ein Text, ein Icon, ein Bild, eine Box mit Füllung, Rahmen oder Schatten, ein
Steuerelement, ein Feld), sodass der Abstand zwischen den Elementen einer Spalte nicht seiner ist. `Opaque` hört
überall in seiner Box und verdeckt die Listener dahinter. `Translucent` hört überall in seiner Box und lässt die
Listener dahinter ebenfalls hören. Ein Spalt, der ein Panel in der Größe ändert, ist eine leere Box, also ist er
opak:

```csharp
Listener(
    Box(new BoxStyle { Width = Space.S4, Height = 440, Cursor = PointerCursor.ColResize }),
    onPointerDown: e => _grabbedAt = e.Position.X,
    onPointerMove: e => SetState(() => _treeWidth += e.Position.X - _grabbedAt),
    behavior: HitTestBehavior.Opaque)
```

Umfang: Photon meldet einen Zeiger, wie seine Shells einen liefern, und einen Sekundärklick als sein Drücken und
Loslassen auf einmal. Ein Verhalten entscheidet, welche Listener hören, nie wer einen Druck bekommt: ein opaker
Listener verdeckt die Listener dahinter, keinen Button.

## RawGestureDetector: eine eigene Geste der App

*Seit **0.2.0-preview.73***  <!-- eq:since 0.2.0-preview.73 symbol="class RawGestureDetector" src="src/eQuantic.UI.Primitives" -->

Eine Geste, die der Katalog nicht mitbringt, ist eine Klasse, die die App in C# schreibt, abgeleitet von
`GestureRecognizer`, mit dem Protokoll und den Namen von Flutter. `IsPointerAllowed` sagt, welche Zeiger sie will.
`AddAllowedPointer` beginnt, einem zu folgen, und kann `StartDeadline` aufrufen. `HandleEvent` hört jede Bewegung,
jedes Loslassen und jeden Abbruch, in der Box des Detektors. `Resolve(GestureDisposition.Accepted)` fordert den
Zeiger an und `Rejected` gibt ihn frei, und `DidExceedDeadline`, `AcceptGesture` und `RejectGesture` sagen, was
geschehen ist. Jedes `PointerEvent` trägt seine `TimeMs`, sodass ein Erkenner eine Geschwindigkeit messen kann.

Ein `RawGestureDetector` umschließt einen beliebigen Knoten und beherbergt Erkenner über ihre Fabriken:

```csharp
RawGestureDetector(card, [
    new GestureRecognizerFactoryWithHandlers<HoldThenDrag>(() => new(), drag =>
    {
        drag.OnHeld = () => SetState(() => _lifted = true);
        drag.OnMoved = offset => SetState(() => _carried = offset.X);
    }),
])
```

Der Erkenner überdauert einen Neuaufbau: `create` läuft einmal für den Platz des Detektors, und `initialize` gibt
ihm die Callbacks jedes Builds. Eine Fabrik eines anderen Typs am selben Platz erzeugt einen neuen, wie es Flutters
`canUpdate` tut.

Jeder Erkenner unter einem Zeiger konkurriert um ihn in einer einzigen Arena mit den eigenen Gesten des SDK: dem
Drücken eines Buttons, einem Ziehen, dem Aufnehmen einer sortierbaren Liste, einem langen Druck für ein Menü, dem
Bildlauf eines Bildlaufbereichs oder einer Tabelle. Jede behält ihre eigene Regel, wann sie handelt (ein Drücken
gewinnt erst beim Loslassen, ein Ziehen, sobald es seinen Spielraum überschreitet), und wer zuerst anfordert,
gewinnt. Beim Loslassen ohne Entscheidung gewinnt der innerste, sodass ein Tippen auf einen Button in einem Detektor
ihn weiterhin drückt. Ein Bildschirm ohne Detektor verhält sich wie immer.

Auf Photon ist die Arena die von Flutter, vollständig: der Bildlauf eines Bildlaufbereichs wartet, sodass ein langer
Druck, der angenommen hat, die Liste stillhält. Im Browser gehört der Bildlauf dem Browser: er scrollt nach seinem
eigenen Spielraum und bricht den Zeiger ab, den dann alle Mitglieder verlieren. Ein Erkenner nimmt ihm den Zeiger nur
ab, indem er annimmt, bevor er scrollt, wie es ein langer Druck immer kann, da der Finger stillsteht. Sobald ein
Erkenner gewonnen hat, scrollt die Seite nicht, wählt keinen Text aus und öffnet kein Menü unter dem Ziehen, und ein
Drücken, das verloren hat, drückt nichts.

Umfang: ein Zeiger zur Zeit. Eine Arena bleibt nach dem Loslassen nicht offen, einen Doppeltipp gibt es also noch
nicht. Ein Textfeld, ein Code-Editor und ein Tabellenblatt übernehmen das Drücken sofort und sind keine Mitglieder.

Der Bildschirm `/gestures` des Dashboards zeigt es: Karten in einer scrollenden Liste, die ein langer Druck anhebt
und ein Ziehen zur Seite trägt.

## TreeView: ein Baum, den die Tastatur durchläuft

*Seit **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="class TreeView" src="src/eQuantic.UI.Components" -->

Eine Hierarchie, die die App hat oder lädt, während die Person sie öffnet: die Ordner eines Workspace,
die Dateien eines Repositorys. Jeder `TreeNode` hat einen `Key`, eindeutig im Baum, und ein `Label`; er
trägt seine `Children`, wenn die App sie hat, und `IsLeaf`, wenn er nie welche hat. Ein Knoten, dessen
Kinder nicht gegeben sind, wird beim ersten Öffnen über `loadChildren` geladen.

```csharp
TreeView(
    roots: Top.Select(entry => new TreeNode(entry.Path, entry.Name)
    {
        Icon = entry.IsDirectory ? LucideIcons.Folder : LucideIcons.File,
        IsLeaf = !entry.IsDirectory,
    }).ToList(),
    selectedKey: _open,
    onPressed: node => SetState(() => _open = node.Key),
    loadChildren: async folder => (await ListFolder(folder.Key)).Select(Node).ToList(),
    label: "Repository",
    height: SizeValue.Fill)
```

- **Was wem gehört.** Die Knoten und der aktuelle (`selectedKey`, das einzige als ausgewählt gelesene
  Element) gehören der App. Welche Knoten offen sind (ausgehend von `expandedKeys`), was geladen wurde
  und wo die Tastatur steht, gehört dem Baum. Ein Druck oder Enter meldet den Knoten über `onPressed`,
  und ein Knoten, der Kinder haben kann, öffnet oder schließt sich zudem, gemeldet über `onToggled`.
- **Laden.** Während ein Ordner lädt, steht ein Lade-Element darunter; schlägt das Laden fehl, sagt ein
  Element das, und ein Druck darauf lädt erneut. Geladenes wird unter dem Schlüssel des Knotens
  behalten, und Kinder, die die App gibt, haben Vorrang: so zeigt eine App, die ihren Baum nach einer
  Änderung neu liest, die Änderung.
- **Die Tastatur** folgt dem Baum-Muster von WAI-ARIA, auf einem einzigen Tab-Stopp: Unten und Oben
  durchlaufen die sichtbaren Elemente, Rechts öffnet einen Knoten und betritt ihn dann, Links schließt
  ihn und geht dann zum Elternknoten, Pos1 und Ende, Bild auf und Bild ab, Enter drückt, und die ersten
  Buchstaben einer Beschriftung (mit weniger als 700 ms Abstand getippt) springen dorthin. Bewegen
  ändert nichts an der App, und ein Druck lässt die Tastatur im Baum.
- **Ein Screenreader** hört einen Baum, dessen Elemente ihre Ebene, ihren Platz unter den Geschwistern
  und ob sie offen und ausgewählt sind, nennen: `role="tree"` und `treeitem`s mit `aria-level`,
  `aria-posinset` und `aria-setsize` im Web, eine Gliederung (Outline) auf dem Mac, und dieselben
  Elemente auf den mobilen Brücken.
- `revealPath` öffnet die Vorfahren eines Knotens, lädt sie unterwegs und setzt die Tastatur auf ihn:
  Geben Sie ihm den Pfad der aktuellen Route. Mit einer `height` scrollt der Baum und hält das Element
  der Tastatur im Blick.

### Bearbeiten an Ort und Stelle, ein Menü je Knoten, und eine eigene Zeile

```csharp
TreeView(
    roots: Roots,
    loadChildren: Load,
    label: "Repository",
    onRenamed: async (node, name) => await Files.RenameAsync(node.Key, name),
    onCreated: async (folder, name) => await Files.CreateAsync(folder.Key, name),
    edit: _edit,
    reload: _reload,
    busyKeys: _busy,
    menuBuilder: node => [new MenuItem("New file"), new MenuItem("Rename"), new MenuItem("Delete") { Destructive = true }],
    onMenuSelect: Choose)
```

- **Umbenennen** mit F2 auf dem Knoten der Tastatur, oder indem `edit` einen `TreeEditRequest(version, key)`
  bekommt (das „Umbenennen“ eines Menüs). Ein Feld steht, wo die Beschriftung war, sein Text markiert. Enter, oder
  das Feld zu verlassen, übergibt den Namen (ohne die Leerzeichen drumherum) an `onRenamed`. Escape, ein leerer Name
  oder derselbe Name brechen ab. Enter und Escape geben die Tastatur an den Baum zurück.
- **Anlegen** mit einer Anfrage, deren `Creates` wahr ist: der Knoten öffnet sich, lädt, wenn er muss, und ein Feld
  steht als erstes darunter, mit dem `Icon` der Anfrage. Der Name geht an `onCreated`.
- **Die Aufgabe der App.** Beide Callbacks geben eine Aufgabe zurück. Solange sie läuft, ist der Knoten beschäftigt.
  Wenn sie endet, liest der Baum den geänderten Ordner über `loadChildren` neu, und die Änderung erscheint von
  selbst. Eine Aufgabe, die scheitert, lässt den Baum, wie er war, und die App sagt, warum.
- **Ein Menü je Knoten.** `menuBuilder` gibt die Einträge eines Knotens, wenn sein Menü aufgeht: ein Sekundärklick,
  ein ruhig gehaltener Finger, oder die Menütaste oder Umschalt+F10 auf dem Knoten der Tastatur. Die Wahl kommt bei
  `onMenuSelect` an, mit dem Knoten und dem Index des Eintrags. Was sie tut, gehört der App. Nach einer eigenen
  Änderung (einem Löschen) bekommt `reload` einen `TreeReloadRequest(version, keys)`, und der Baum liest diese
  Ordner neu.
- **Beschäftigt.** Ein Knoten in `busyKeys` ist abgeblendet und nimmt keinen Druck, kein Menü und keine Bearbeitung
  an. Die Tastatur läuft weiter über ihn.
- **Eine eigene Zeile.** `rowBuilder` baut, was eine Zeile nach ihrem Pfeil zeigt, aus einem `TreeRowState` (der
  Knoten, seine Ebene, ob er offen, ausgewählt und beschäftigt ist). Der Baum behält die Zeile selbst: ihren Einzug,
  ihren Pfeil, ihre Füllung, ihren Fokusring und was ein Screenreader hört. `style` nimmt das `ListTheme` der
  Listenfamilie, über das des Themes gelegt: `TreeRowHeight`, `TreeIndent`, `TreePaddingX`, `TreeGap`,
  `TreeRowShape` und `TreeIconColor`, mit dem `QuietFill`, dem `ChevronColor` und dem `TitleColor` der Familie.

Eine Anfrage wird einmal je `Version` erfüllt, wie ein `ScrollRequest`: erhöhen Sie die Version für jede neue
Bearbeitung oder jedes neue Lesen.

### Einen Knoten verschieben

```csharp
TreeView(
    roots: Roots,
    loadChildren: Load,
    label: "Repository",
    onMoved: async move => await Files.MoveAsync(move.Node.Key, move.Parent?.Key, move.After?.Key),
    canMove: move => move.Parent?.Key != "archive")
```

- **Mit dem Zeiger.** Drücken Sie einen Knoten und ziehen Sie ihn. Über der mittleren Hälfte einer Zeile landet er
  in diesem Knoten, als sein erstes Kind; über dem Rest landet er davor oder dahinter. Eine Linie am Einzug der
  Zeile, oder ein Ring an der Zeile, in der er landet, zeigt wo (`TreeDropColor` im `ListTheme` der Listenfamilie,
  standardmäßig der Fokusring des Themes). Halten Sie ihn einen Moment in einem geschlossenen Ordner, und der
  Ordner öffnet sich.
- **Mit der Tastatur.** Leertaste auf dem Knoten des Baums nimmt ihn auf, die Pfeile nach oben und unten führen ihn
  durch jeden Platz (vor, in und nach jeder Zeile), Leertaste oder Enter legen ihn ab, und Escape legt ihn zurück.
  Jeder Schritt wird einem Screenreader angesagt.
- **Die Ebene.** Zwischen dem Ende eines offenen Ordners und der Zeile danach kann der Knoten auf mehr als einer
  Ebene landen. Um einen Einzug nach rechts gezogen, wird er das letzte Kind des Ordners, zurückgezogen landet er
  zwischen den flacheren Zeilen; die Linie wandert zum Einzug dieser Ebene. Mit der Tastatur wählen Rechts und
  Links dort die Ebene, und ein Screenreader hört, wo der Knoten unter seinen Geschwistern steht: „README.md is at
  position 4 of 4 in src.“
- **Wo er landet.** `onMoved` erhält einen `TreeMove`: den Knoten, seinen neuen Elternknoten (null auf der obersten
  Ebene) und das Geschwister, nach dem er landet (null, wenn er als erster landet). Ihn in Ihren Daten zu
  verschieben ist Sache der App. Während die Aufgabe läuft, ist der Knoten beschäftigt, und danach liest der Baum
  beide Ordner neu.
- **Was abgelehnt wird.** Der Baum bietet nie einen Platz in einer Datei an, noch im Knoten selbst oder einem seiner
  Nachkommen. `canMove` lehnt mehr ab: ein Platz, den es ablehnt, wird weder gezeigt noch angenommen, und die
  Tastatur überspringt ihn.

Das Vokabular darunter steht für ein eigenes Komposit bereit: ein `Navigable` mit
`Role = NavigableRole.Tree`, dessen Zeilen `Pressable`s mit `Role = PressableRole.TreeItem` und einem
`TreePlace` enthalten (`Level`, `PositionInSet` und `SizeOfSet`, alle ab eins, die Namen von .NET selbst),
und `Navigable.OnTextSearch` für die Tippsuche. Eine Taste, die in ein Feld innerhalb eines `Navigable` getippt
wird, gehört dem Feld, und `Navigable.FocusVersion` gibt die Tastatur an das Komposit zurück, wenn ein solches Feld
schließt. `TextEntry.SelectOnFocus` markiert den Text eines Felds, wenn es die Tastatur bekommt. Ein `Sortable` um ein
`Navigable` beginnt das Sortieren per Tastatur beim aktiven Element des Komposits, und in einer verschachtelnden
Liste durchlaufen die Pfeile auch die Plätze innerhalb seiner Elemente (`SortPlacement.KeyStep`).

Umfang (v1): ein einziger ausgewählter Knoten, keine Virtualisierung, und keine Prüfung eines Namens beim Tippen.

## Spreadsheet: das editierbare Gitter

Eine Tabellenkalkulation mit Excel-Bedienbarkeit, auf demselben Prinzip gebaut wie der
[Code-Editor](CodeEditor-de): **der Controller trägt alles, die Pixel sind Arithmetik**. Ein
C#-Modell + eine C#-Komponente rendern auf Photon und im DOM; der Browser-Build transpiliert genau
dieselben Quellen.

**Die Engine** (`eQuantic.UI.Sheet`, eine eigene Assembly, die das SDK hinzufügt, wörtlich geteilt;
eine Datei, die ihre Typen nennt, schreibt `using eQuantic.UI.Sheet;`):

- `SheetDocument`: spärliche Zellen (leer ist abwesend), Größen je Zeile und Spalte, logische
  Ausdehnung. `SetCell`/`SetRowHeight`/`SetColWidth` sind der Lade- und Vorschauweg, absichtlich
  nicht rückgängig machbar.
- `CellRef`/`SheetRange`: A1-Adressierung; Anker-/Fokus-Auswahl in 2D. Zellen werden über einen
  gepackten long (`row × 16384 + col`) geschlüsselt, weil ein Record-Struct ein nutzloser Schlüssel
  für eine JS-Map ist, und ein long, weil Excels letzte Zelle, `XFD1048576`, über einen int hinaus
  packt.
- `SheetController`: Excels Semantik als Methoden. Pfeile/Umschalt erweitern, Strg+Pfeil springt an
  den Rand der Daten, Tab/Enter wandern (und laufen herum) innerhalb einer Auswahl, während das
  Rechteck stehen bleibt (aktive Zelle ≠ Fokus der Auswahl, mit Absicht), mehrere Bereiche zugleich
  (`Ranges`, der aktive zuletzt, der `Selection` ist), Kopfbänder (`SelectRows` und `SelectCols` nehmen
  einen Anker, einen Fokus und `add`), der aktuelle Bereich und die letzte benutzte Zelle, die
  Zusammenfassung der Statusleiste (`Summary`), Zeile/Spalte einfügen/löschen/in der Größe ändern mit sparsamem, auf Inversen beruhendem
  Rückgängig/Wiederholen, TSV-Kopieren/Einfügen, das Excels Quoting spricht, und die **Eingabe**:
  `SheetController.Entry` ist die Engine des [Code-Editors](CodeEditor-de) über dem Text der Zelle, die
  editiert wird, in einer Sprache, die keine Paare schließt (`SheetEntryLanguage`), sodass die Eingabe
  einen Caret überall, eine Auswahl, Wortsprünge, eine Komposition und ein eigenes Rückgängig hat, und
  ein Bestätigen (`CommitEdit`) ist ein Schritt im Rückgängig des Blatts. `BeginEdit(seed, mode)` öffnet
  sie in Excels Eingabemodus (ein Pfeil bestätigt und bewegt) oder Bearbeitungsmodus (die Pfeile bewegen
  den Caret); `EditMode` sagt welchen, und F2 wechselt. `FillSelectionWithEntry` schreibt sie in jede
  Zelle der Auswahl, und `GoTo("B7:D9")` wählt eine Zelle, einen Bereich, Zeilen oder Spalten
  (`SheetReference`).
- `SheetKeymap`: DIE eine Tastatur. Tippen ersetzt (Excels Schnelleingabe), F2 editiert an Ort und
  Stelle, Enter/Tab bestätigen und rücken weiter, Escape verwirft, ein Pfeil bestätigt und bewegt im
  Eingabemodus, Alt+Enter (⌥↩) bricht die Zeile um, Strg+Enter (⌘↩) füllt die Auswahl, Strg+; und
  Strg+Umschalt+; (⌃; und ⌘; auf einem Mac) tippen das Datum und die Uhrzeit in der Kultur der Seite,
  Rücktaste leert die aktive Zelle und editiert sie, während Entf die Auswahl leert, Strg+G (⌃G) und auf
  Photon F5 bringen die Tastatur in ein Namenfeld, ⌘Z und ⌘⇧Z. In Ruhe hat sie Excels Auswahlkürzel in
  beiden Traditionen: Umschalt+Leertaste wählt die Zeilen des aktiven Bereichs und Strg+Leertaste
  (⌃Leertaste auf einem Mac) seine Spalten, Strg+A (⌘A) den aktuellen Bereich und dann das Blatt,
  Strg+Ende (⌘Ende) geht zur letzten benutzten Zelle und Strg+Umschalt+Ende streckt bis zu ihr,
  Alt+Bild↓ und Alt+Bild↑ (⌥) bewegen um einen Bildschirm Spalten, Strg+Rücktaste (⌃Entf) holt die
  aktive Zelle zurück in den Blick, Strg+. (⌃.) geht die Ecken des Bereichs durch, Strg+Y (⌘Y)
  wiederholt, und Umschalt+F8 schaltet den Hinzufügemodus ein, in dem ein Druck einen Bereich hinzufügt,
  bis Umschalt+F8 oder Escape; Enter nach einer Folge von Tabs geht hinunter in die Spalte, in der die
  Folge begann. Jede andere Taste einer Eingabe gehört der Code-Engine, in der Tradition der Tastatur. Escape in Ruhe gibt Tab frei, sodass der nächste Tab das
  Raster verlässt, und jede andere Taste nimmt es zurück. Kein Host ruft sie auf: Jeder reicht die Taste
  an den Controller, der über diese Keymap antwortet, sodass sich der Dialekt nicht aufspalten kann.
  ⌘C/⌘X/⌘V beansprucht nur ein Host, der eine Zwischenablage übergibt (Photon); im Browser bleiben sie
  seinen eigenen Kopieren-, Ausschneiden- und Einfügen-Events, die dasselbe TSV tragen, oder den
  ausgewählten Text der Eingabe, während eine Zelle editiert wird.
- `ISheetSurfaceModel` (in `Primitives`, implementiert von `SheetController`): alles, was ein Host
  der Engine sagen darf, eine Taste mit der Konvention der Tastatur, getippten Text, eine Komposition,
  einen Zeiger an einem Punkt in den eigenen Koordinaten der Fläche mit seiner Art (eine Maus, ein
  Finger, ein Stift), den Fokus und die Events der Zwischenablage, und was er zurückfragt: die Carets der
  Eingabe, die der Host malt und blinken lässt, wo die Texteingabe der Plattform steht (`InputBounds`:
  die aktive Zelle, dann der Caret, wo eine Eingabemethode ihr Fenster öffnet), eine Bitte um die
  Tastatur (`FocusVersion`), und das Aussehen des Zeigers an einem Punkt (`CursorAt`: ein Fadenkreuz, wo
  ein Druck den Füllgriff fassen würde, ein Textcursor über dem Editor). Auch die Geometrie gehört
  der Engine: Die Komponente übergibt `SheetController.Grid` (ein `SheetGrid`, die Scrollposition des
  Viewports und die Ausdehnungen der Köpfe), während sie baut, und die Engine liest die
  Scrollposition, wie sie im Moment des Drucks steht, über die Achsen des Dokuments als `TableSpans`
  (`SheetDocument.RowSpans`, `ColumnSpans`), sodass ein Druck auf beiden Zielen bei jedem Versatz zu
  derselben Zelle, derselben Streckung, derselben Bearbeitung oder demselben Füllen wird.

**Die Komponente** (`eQuantic.UI.Spreadsheets`, die Assembly der Familie über
`eQuantic.UI.Components`, die das SDK hinzufügt wie die Diagramme; eine Seite schreibt
`Spreadsheet(controller)`, die überall verfügbare Factory, oder nennt den Typ mit
`using eQuantic.UI.Spreadsheets;`):

```csharp
var ledger = new SheetController(rows: 100_000, cols: 100);
ledger.Document.SetCell(new CellRef(0, 0), "Ledger");

Spreadsheet(ledger, height: SizeValue.Fill)
```

- **Ein Gitter auf zwei Achsen.** Die Tabellenkalkulation ist eine `SheetSurface` über einem
  [`TableView`](TableView-de): Die Spaltenköpfe sind seine angeheftete erste Zeile, die Zeilennummern
  seine angeheftete erste Spalte, und die Zelle (r, c) des Blatts ist seine Zelle (r + 1, c + 1).
  Köpfe und Zellen teilen ein Layout und ein Scrollen, sodass eine Zelle bei jeder Breite und jedem
  Versatz unter dem Kopf ihrer Spalte beginnt, von Bauart, und nur die Zellen in Sicht gebaut werden,
  auf beiden Achsen, bis zu Excels 1 048 576 Zeilen mal 16 384 Spalten. Das Mausrad, ein Trackpad,
  ein Finger und die Scrollleisten scrollen sie; in einer Seite, die scrollt, nimmt sie den Raum ein,
  den die Seite zeigt, und scrollt darin. Die Spalte der Zeilennummern ist so breit wie die breiteste
  Nummer, die sie zeigt, gemessen in der Schrift des Kopfes, sodass sie nach Zeile 9 999 breiter wird.
- **Die aktive Zelle bleibt in Sicht.** Eine Taste, die sie bewegt, ein Einfügen, ein Füllen, ein
  Undo und ein Redo erhöhen die Reveal-Version der Engine, und die Komponente übergibt dem Viewport
  eine Anfrage, die aktive Zelle frei von den Köpfen in Sicht zu bringen; ein Druck bringt nichts in
  Sicht, die Zelle liegt unter dem Zeiger. Bild ab und Bild auf bewegen sie um die Zeilen, die das
  Gitter unter seinen Köpfen zeigt.
- **Ein gehaltenes Ziehen scrollt.** Eine Auswahl oder ein Füllen, über einen Rand der Zellen hinaus
  gezogen, gibt seine Position an das Scrollen des Viewports, das umso schneller scrollt, je weiter
  jenseits des Randes es gehalten wird, und die Engine folgt dem Gitter, während es sich bewegt
  (`SheetController.Follow`), sodass die Auswahl weiter die Zellen erreicht, die in Sicht kommen. Das
  Loslassen oder ein Abbruch beendet es.
- **Die Marken.** Jeder Bereich ist ein Rechteck, eine durchscheinende Füllung unter einem Umriss,
  wobei die aktive Zelle im aktiven Bereich ungefüllt bleibt; der Ring der aktiven Zelle, die Vorschau
  des Füllens und der Füllgriff sind ebenfalls Marken, alle von der Tabelle über den Zellen gezeichnet,
  aus den Rechtecken der Engine, und beschnitten, wo sie unter einem angehefteten Kopf hindurchgehen.
  Solange das Raster die Tastatur nicht hat, werden die Bereiche und der Ring gedämpft gezeichnet. Eine
  Zelle wird allein aus ihrem
  Wert gebaut, ihre Zeilen von oben, wenn der Wert einen Zeilenumbruch enthält, sodass eine
  Auswahländerung keine Zelle neu stylt.
- **Der Cursor gleitet.** Der Ring der aktiven Zelle ist eine Marke mit Schlüssel und Gleiten
  (`TableViewCell.Key` und `Glide`, Flutters `AnimatedPositioned` für eine Marke): Eine Taste oder ein
  Druck, der ihn bewegt, führt ihn in der Zustandsdauer des Themes dorthin, und bei reduzierter Bewegung
  steht er sofort, wo er ankommt.
- **Vorgelesen.** Für einen Screenreader ist das Raster ein Raster mit dem Namen des Blatts: Die
  Buchstaben führen die Spalten an, die Zahlen die Zeilen, eine Zelle wird mit dem gelesen, was sie
  enthält, die Zellen jedes ausgewählten Bereichs sind ausgewählt und die aktive Zelle ist die aktuelle.
  Jede Bewegung wird höflich mit der Adresse der Zelle und ihrem Inhalt angesagt, und Umschalt+Pfeile
  sagen den Bereich und seine Größe an, in der Sprache der Seite, wenn das SDK sie spricht (Englisch,
  Portugiesisch und Spanisch; sonst „B3:C5, 3 rows by 2 columns"), wo auch immer der Screenreader steht.
  Eine Zelle über den Screenreader zu aktivieren macht sie aktiv, und eine Kopfzelle zu aktivieren wählt
  ihre Spalte oder Zeile aus.
- **Der Editor der Zelle** ist ebenfalls eine Marke, über den Zellen, die er laut der Engine bedeckt:
  die aktive Zelle, nach rechts um ganze Spalten gewachsen, solange die breiteste Zeile der Eingabe Platz
  braucht, und nach unten um ganze Zeilen, solange ihre Zeilen es brauchen, nie über die Ränder der
  Ansicht hinaus, wo sein Text gleitet, um den Caret im Blick zu halten. Er zeichnet die Eingabe in der
  Schrift der Zellen selbst, die Auswahl unter dem Text und eine Komposition unterstrichen; ein Druck
  darin setzt den Caret, ein Ziehen wählt aus und ein Doppelklick wählt ein Wort, und ein Doppelklick
  auf eine ruhende Zelle öffnet sie mit dem Caret dort, wo er landete.
- **Jedes Zeichen, das eine Tastatur tippt.** Das Blatt liest Text durch die eigene Texttür der
  Plattform, die der Code-Editor hat, und behält sie sein ganzes Leben, weil eine Komposition stirbt,
  wenn die Tastatur wandert: eine Tottaste, die Kandidaten einer Eingabemethode, AltGr und die
  Emoji-Auswahl erreichen die Zelle, und die Komposition erscheint darin, während sie entsteht.
- **Die Bearbeitungsleiste und das Namenfeld** sind eigene Komponenten, von der App platziert, Ansichten
  desselben Controllers:

  ```csharp
  var bars = Row(gap: Space.S2);
  bars.Add(NameBox(ledger));
  bars.Add(new Flexible(FormulaBar(ledger), 1));
  page.Add(bars);
  page.Add(new Flexible(Spreadsheet(ledger, height: SizeValue.Fill), 1));
  page.Add(StatusBar(ledger));
  ```

  Die Leiste zeigt in Ruhe den Wert der aktiven Zelle und während des Editierens die Eingabe, dasselbe
  Dokument, das der Editor der Zelle zeigt, sodass beide Tastendruck für Tastendruck übereinstimmen; ein
  Druck darauf editiert die Zelle von dort, und Enter, Tab und Escape geben die Tastatur dem Raster
  zurück. Das Feld zeigt die Adresse der aktiven Zelle oder die Größe eines Ziehens (`5Z x 3S`, in der
  Sprache der App); Enter geht dorthin, wohin es geschickt wird, ein Text, der nichts benennt, bleibt
  stehen und wird als ungültig markiert, und eine Sprechblase unter dem Feld sagt, dass der Bezug nicht
  gültig ist, in der Sprache der App: ein Screenreader hört das Feld als ungültig, beschrieben durch
  diese Worte, und hört sie einmal, wenn sie erscheinen. Erneutes Tippen oder Escape nimmt die Sprechblase
  weg, und Escape stellt die Adresse wieder her. Die Statusleiste
  schreibt, solange die Auswahl zwei oder mehr benutzte Zellen hält, deren Anzahl und, wenn einige eine
  Zahl halten, deren Summe und Mittelwert, jede Zelle einmal gezählt, wie viele Bereiche sie auch
  bedecken, in der Sprache und Kultur der App (`7,01` ist auf einer pt-BR-Seite eine Zahl), und sagt es,
  solange der Hinzufügemodus an ist. Jede Ansicht hört auf den Controller (`Refreshed`), und eine App, die den Controller selbst ändert, ruft `controller.Refresh()`.
- **Excels Auswahl**: Ein Druck auf einen Kopf wählt seine ganze Zeile oder Spalte, ein Ziehen über
  die Köpfe streckt das Band, Umschalt+Klick streckt es vom Band des Ankers und ⌘/Strg+Klick fügt es als
  Bereich hinzu; die Ecke wählt alles; ein Kopf wird hervorgehoben, solange ein Bereich sein Band
  kreuzt, und stark, solange einer seine ganze Zeile oder Spalte bedeckt. Die Engine liest die Köpfe,
  mit ihren Modifikatoren, und sie lassen die Tastatur auf dem Blatt, seinem einzigen Halt in der
  Tab-Reihenfolge. Auf den Zellen streckt Umschalt+Klick vom Anker, ohne die aktive Zelle zu bewegen,
  ein einfaches Ziehen streicht einen Bereich, ⌘/Strg+Klick fügt eine Zelle hinzu und ein Ziehen mit
  ⌘/Strg einen Bereich. Der letzte Bereich ist der aktive und hält die aktive Zelle: Kopieren,
  Ausschneiden, Einfügen, ⌘D/⌘R und der Füllgriff wirken auf ihn, Entf und Strg+Enter auf alle
  Bereiche.
- **Ein Finger** tippt oder schwenkt, wie auf jeder Touch-Plattform: Sein Druck wählt nichts, bis er
  abhebt, sein Loslassen wählt die Zelle, auf der er begann, und ein Schwenken, das das Gitter
  übernimmt, wählt nichts (der Host sagt der Engine, dass ihr der Druck weggenommen wurde). Das
  Ziehen des Füllgriffs per Touch kommt mit dem langen Druck.
- **Der Füllgriff**, Excels kleines Quadrat an der unteren rechten Ecke der Auswahl, zieht eine
  Vorschau entlang der DOMINANTEN Achse und gießt den Quellblock beim Loslassen darüber, phasenweise
  mit Umlauf in alle vier Richtungen gefliest, als EIN Undo-Schritt. ⌘D/⌘R gießen nach unten und nach
  rechts durch dieselbe Maschine in der gemeinsamen Keymap. Die Semantik der Gestik
  (`BeginFill`/`UpdateFill`/`CommitFill`, `Fill`, `FillDown`, `FillRight`, `SelectTo`) lebt im
  Controller, sodass beide Ziele identisch füllen.
- **Skalieren durch Ziehen**: Der Endrand jedes Kopfes trägt einen unsichtbaren 6dp-`Draggable`-Griff
  (`Stack` + `Positioned`, `Follows = false`). Bewegungen zeigen direkt im Dokument eine Vorschau
  (`SetColWidth`/`SetRowHeight`); das Loslassen spult die Vorschau zurück und setzt die ganze Gestik
  als EIN rückgängig machbares `Controller.Resize`. Die Böden (`MinColWidth` 24, `MinRowHeight` 14)
  halten einen Splitter greifbar, in der Komponente begrenzt und nicht im `Min`/`Max` des Knotens
  (die bauen mitten im Ziehen neu).
- **Die Farben kommen aus dem Sheet-Platz des Themes.** `IAppTheme.Sheet` antwortet mit einem
  `SheetTheme`, dessen Mitglieder alle optional sind (die Gitterlinien, Hintergrund und Text der
  Köpfe, ihre Auswahlschattierung und die Hervorhebung des ganzen Bands, Hintergrund und Text der
  Zellen, Füllung und Umriss des Bereichs, der aktive Umriss, die gedämpfte Füllung und der gedämpfte
  Umriss eines Rasters ohne Tastatur, die Vorschau des Füllens und der Griff); ein Mitglied, das der Platz auslässt, wird
  aus den Grundfarben des Themes genommen, sodass ein Theme, das nie an Tabellen gedacht hat, eine
  zeichnet, und der Platz erreicht den Browser im JSON des Themes:

  ```csharp
  public SheetTheme? Sheet => new() { Gridline = BorderStrong, RangeFill = FocusRing.WithOpacity(0.12f) };
  ```
- Verdrahtung der Interaktion: Beide Hosts geben die Events der Plattform an das Modell und
  entscheiden nichts. Der native Host übergibt Drücke, Bewegungen, Tasten, Text, den markierten Text
  einer Komposition und seine Zwischenablage, malt die Carets der Eingabe und verankert das Fenster
  einer Eingabemethode, wo das Modell es sagt; das Web-Lowering (`lowerSheetSurface`), ein Div mit
  `role="grid"` und `user-select: none` (ein Auswahlziehen malt das Band, nicht den blauen Schwung des
  Browsers), hält die Texttür der Code-Fläche, ein Textarea, das der Halt des Blatts in der Tab-Reihenfolge
  ist und `beforeinput`, die Kompositions-Events und die eigenen Kopieren-, Ausschneiden- und
  Einfügen-Events des Browsers liest, nimmt vom `keydown` nur, was die Keymap beansprucht (nie die
  Neu-Laden-Tasten des Browsers), und übergibt dem Modell die Zeiger-Events mit ihrer Art und der
  Klickzahl der Plattform, gefangen, bis der Druck sich hebt.
- **Zeigercursor**: Die Skaliergriffe sagen col-resize/row-resize über `BoxStyle.Cursor`, den
  Spiegel des CSS-`cursor`, den das Web ausgibt und Photon als `CursorRegion` registriert; der
  Füllgriff sagt crosshair, weil die Engine es sagt (`CursorAt`), auf beiden Zielen.

### Eine Zelle hält den Wert, den sie bedeutet

*Seit **0.2.0-preview.81***  <!-- eq:since 0.2.0-preview.81 symbol="interface ISheetCalculator" src="src/eQuantic.UI.Sheet" -->

Bis zu dieser Version war jede Zelle ein String. Eine Zelle behält jetzt, was getippt wurde (die Bearbeitungsleiste
zeigt es weiter), und daneben den Wert, den es bedeutet: eine Zahl, einen Text, einen Booleschen Wert, ein Datum oder
einen Fehler. Der Wert wird EINMAL gelesen, wenn die Eingabe geschrieben wird, in der Kultur, in der die App läuft, nach
den Regeln von .NET selbst und so, wie Excel ihn liest, und er bleibt, was gelesen wurde, wenn sich die Kultur später
ändert. Der Browser liest jede Eingabe genau wie der Server.

```csharp
var ledger = new SheetController(rows: 100_000, cols: 100);
ledger.Document.SetCell(new CellRef(0, 0), "1,000");

SheetValue amount = ledger.Document.GetValue(new CellRef(0, 0)); // the number 1000 in en-US
string shown = ledger.Document.Shown(new CellRef(0, 0));          // what the cell draws: "1,000"
```

- **Was eine Eingabe bedeutet.** `1,000` ist in `en-US` eintausend und `7,01` ist dort Text, weil ein Tausendertrenner
  nur zählt, wo er ganze Gruppen trennt, wie die Kultur sie schreibt; in `pt-BR` ist `7,01` eine Zahl und `7.01` Text.
  Ein abschließendes `%` teilt durch hundert (`50%` ist 0,5). Ein Datum oder eine Uhrzeit, die die Kultur liest, ist ein
  Datum (eine Uhrzeit allein ist ein Bruchteil eines Tages). Die Wörter der Kultur für wahr und falsch, in jeder
  Schreibweise, sind Boolesche Werte: die Komponente gibt der Engine die Wörter aus den Strings des SDK, in jeder Sprache,
  die es hat. Die sieben Fehlercodes von Excel (`#NULL!`, `#DIV/0!`, `#VALUE!`, `#REF!`, `#NAME?`, `#NUM!`, `#N/A`) sind
  Fehler. Alles andere ist Text, und eine leere Eingabe hält keinen Wert.
- **Das Dokument.** `SheetDocument.GetValue(cell)` antwortet mit dem Wert und `GetCell(cell)` weiter mit der Eingabe.
  `SetValue(cell, input, value)` ist der Ladeweg eines Imports, der seine Werte schon kennt, etwa die zwischengespeicherten
  Ergebnisse einer Arbeitsmappe; wie `SetCell` ist er nicht rückgängig zu machen, eine Änderung über den Controller
  dagegen schon, und ihr Rückgängig stellt den Wert wieder her, der gelesen wurde, nicht einen neu gelesenen. `Reader`
  ist der `SheetValueReader`, der die Eingaben liest, und `Shown(cell)` ist, was die Zelle zeichnet.
- **Ein Rechner wird eingesteckt.** `ISheetCalculator` ist die Naht, die eine Formel-Engine nutzt, und das optionale
  Paket [`eQuantic.UI.Sheet.Formulas`](Formulas-de) implementiert sie. `Claims(input)` sagt, ob eine Eingabe eine ist,
  die er berechnet, `Bind(cell, input)` hört jede Eingabe, die das Dokument hält, `Evaluate(cell, document)` antwortet
  mit dem Wert dessen, was er gebunden hat, und `Dependents(changed)` nennt, je einmal und in der Reihenfolge der
  Auswertung, die Zellen, deren Werte einer der geänderten folgen. Geben Sie ihn dem Controller,
  `new SheetController(calculator: new FormulaCalculator())`, oder setzen Sie ihn als `SheetDocument.Calculator`: das
  Dokument bindet jeden Schreibvorgang, rechnet einmal je Schritt neu, und eine beanspruchte Zelle zeigt ihren Wert, wie
  Excels Standardformat ihn schreibt, während ihre Eingabe in der Bearbeitungsleiste bleibt. Verweise, Reihenfolge und
  Zyklen gehören dem Rechner; die Engine hält nur die Werte. Ohne Rechner ist `=7*6` der Text, der getippt wurde.
- **Eine Zelle zeichnet die Art ihres Werts.** Zahlen und Daten stehen am Ende der Zelle, Text am Anfang, Boolesche Werte
  und Fehler in der Mitte. Ein Text, der breiter ist als seine Zelle, läuft über die leeren Zellen dahinter in seiner
  Zeile, ohne Gitterlinie darüber, und wird an der ersten abgeschnitten, die etwas enthält; die überdeckten Zellen liest
  ein Screenreader weiter als leer. Eine Zahl oder ein Datum, breiter als die Spalte, zeigt `#` über die Spaltenbreite
  wiederholt, und die Spalte zu verbreitern zeigt die Zahl wieder.
- **Der Ausfüllgriff setzt eine Reihe fort.** Zahlen folgen der Schrittweite ihres linearen Trends, eine einzelne Zahl
  wird kopiert, ein Datum geht um einen Tag weiter (zwei oder mehr nach ihrer Schrittweite), ein Wochentag oder Monat geht
  mit den Namen der Kultur weiter, ausgeschrieben oder kurz, und ein Text, der auf eine Zahl endet, zählt weiter
  (`Item 1`, `Item 2`); als Prozent geschriebene Zahlen bleiben Prozente (`10%`, `20%`, dann `30%`), und alles andere wird
  kopiert. Wer beim Loslassen Strg (⌥ auf einem Mac) hält, tauscht Reihe und Kopie. Ein Ausfüllen nach oben oder links
  zählt zurück, während Strg+D und Strg+R weiter kopieren. Den Griff zurück in die Auswahl zu ziehen schattiert die
  Zellen, die er verlässt, und leert sie beim Loslassen, in einem Schritt des Rückgängigmachens. Ein Doppelklick auf den
  Griff füllt nach unten bis zur letzten Zeile der Daten in der Spalte neben der Auswahl (der linken, oder der rechten,
  wenn die linke dort leer ist): `SheetController.FillToData()` ist dieselbe Bewegung für einen Host ohne Maus.
- **AutoComplete.** In einer Eingabe zeigt das Tippen des Anfangs eines Texts, den die Spalte in den Zellen darüber und
  darunter ohne Lücke schon hält, den Rest nach dem Cursor markiert, wenn es der einzige Treffer ist; weiterzutippen
  ersetzt ihn, Rücktaste nimmt ihn weg, und Enter oder Tab schreibt den ganzen Text. Ein Anfang, der auf mehrere Texte
  passt, und eine Zahl bieten nichts an.
- **Die Statusleiste liest Werte.** Eine Zelle zählt als Zahl, wenn ihr Wert eine Zahl oder ein Datum ist, also addiert
  `1,000` auf einer `en-US`-Seite eintausend und `7,01` ist dort Text.

Die Darstellung einer Zahl (ein Format, eine Währung) gehört nicht zu dieser Version: `R$ 10` und `$10` bleiben Text, bis
die Formate von [#988](https://github.com/eQuantic/equantic-ui/issues/988) kommen.

Umfang: Formeln nur über das optionale Paket [Formulas](Formulas-de), keine Formatierung je Zelle, keine Verbünde, keine fixierten Bereiche;
der Editor bricht eine Zeile am Rand der Ansicht nicht um, bis umbrechende Zeilen kommen.
Die Suiten für Controller, Editieren und Komponente treiben das Gitter durch den Host; der
transpilierte Zwilling spielt dieselben Züge unter vitest, dazu Web-Flächen-Spezifikationen mit
echten DOM-Events.

### Eine Formel kopieren

*Seit **0.2.0-preview.81***  <!-- eq:since 0.2.0-preview.81 symbol="public bool MoveRange" src="src/eQuantic.UI.Sheet" -->

Ein Kopieren legt in die Zwischenablage, was die kopierten Zellen anzeigen: eine Zelle mit `=A1` und A1 bei 7 legt `7`
dorthin, und ein Blatt ohne Rechner kopiert genau das, was es immer kopiert hat. Das Blatt merkt sich auch, was es
kopiert hat, sodass ein Einfügen im Blatt die Formeln mit verschobenen relativen und gehaltenen verankerten Verweisen
schreibt (`#REF!` außerhalb des Gitters), während aus einer anderen Anwendung eingefügter Text so geschrieben wird, wie
er getippt wurde. Siehe [Formulas](Formulas-de).

---

## Sortable: Listen, die ein Zeiger ordnet

*Seit **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="class Sortable" src="src/eQuantic.UI.Primitives" -->

Ein `Sortable` ist eine Liste, deren `SortableItem`s ein Zeiger entlang ihrer `axis` ordnet, und Listen, die
eine `group` teilen, nehmen einander die Elemente ab, eine leere eingeschlossen: die Spalten eines Boards.
Beide Knoten markieren ihr Kind und fügen keine eigene Box hinzu, die Liste wird also so angeordnet, wie Sie
sie geschrieben haben.

```csharp
Sortable(
    Column(gap: Space.S2, children: [.. cards.Select(card => SortableItem(Card(card), card.Id))]),
    id: "todo",
    onDropped: drop => SetState(() => Move(drop.Item, drop.To, drop.Index)),
    group: "board",
    onHovered: drop => SetState(() => _landing = drop),
    accepts: drop => !drop.Item.StartsWith("locked", StringComparison.Ordinal))
```

- **Das Ablegen gehört Ihnen.** `onDropped` übergibt einen `SortDrop`: die Id des Elements, die Liste, die es
  verlassen hat (`From`), die, in der es landet (`To`), und seine Position dort, gezählt in dieser Liste ohne
  es, Verschieben heißt also „herausnehmen, bei `Index` einfügen“. Nichts wird hinter Ihrem Rücken
  umsortiert; der nächste Build zeigt, wohin es ging.
- **Wo es landen würde**, wird gemeldet, während ein Element getragen wird (`onHovered`, `null`, sobald es
  die Liste verlässt), Sie zeichnen also Ihre eigene Linie oder Lücke aus dem Theme. Zuerst wird `accepts`
  gefragt, und ein Platz, den es ablehnt, wird weder angeboten noch angenommen. Eine Liste mit `nests: true`
  nimmt ein Element auch IN ein anderes auf (die mittlere Hälfte seiner Box), das `SortDrop.Into` nennt.
- **Im Web und auf Photon** hebt eine Maus ein Element nach 5 px an, ein Druck ohne Bewegung drückt es also weiterhin, und
  ein Finger, nachdem er es 250 ms stillgehalten hat, ein Wischen scrollt also weiterhin. Eine Kopie folgt dem
  Zeiger und neigt sich mit seiner seitlichen Geschwindigkeit (bis 12°, nie, wenn das System weniger Bewegung wünscht), das Element wird an seinem Platz abgeblendet, der Scrollbereich unter dem Zeiger scrollt nahe seinem
  Rand, Escape legt es zurück, und der Klick, mit dem ein Ziehen endet, erreicht das Element nie.

- **Die Tastatur** sortiert ebenso, vom Fokus des Elements aus (eine Box ohne eigenen Fokus wird zum
  Tab-Stopp): Leertaste hebt es an, die Pfeile entlang der Liste bewegen es, die Querpfeile tragen es in die
  benachbarte Liste seiner Gruppe, Leertaste oder Enter legen es ab, und Escape, Tab oder ein Druck legen es
  zurück. Jeder Schritt wird in einer höflichen Live-Region gesagt, die Liste mit `label` benannt, im Web und
  auf Photon, und nach dem Ablegen folgt die Tastatur dem Element.
- **Die Worte gehören der Liste.** Was ein Leser hört, sind die `announcements` der Liste: die des SDK in der
  Sprache des Lesers, es sei denn, Sie geben Ihre eigenen. Der Text jedes Schritts hat nummerierte Lücken, `{0}`
  den Namen des Elements, dann `{1}` seine Position, `{2}` die Anzahl und `{3}` den Namen der Liste, oder `{1}`
  das Element, in das es fällt, und ein Text darf jede davon auslassen. Ein Tragen spricht in den Worten der
  Liste, aus der das Element genommen wurde. Ein Element wird darin bei seinem `name` genannt, wenn es eines hat,
  und sonst bei dem, was es enthält: eine Überschrift mit einer Schaltfläche „Sort by Amount“ ist `name: "Amount"`.
  Die `Instructions` beschreiben jedes Steuerelement eines Elements, nach dem, was es schon beschreibt, also hört die
  lesende Person die Tasten nach dem Namen des Steuerelements, im Web und auf Photon; ein Feld in einem Element behält
  seine eigenen Tasten und wird nicht damit beschrieben.

```csharp
Sortable(
    Column(gap: Space.S2, children: [.. cards.Select(card => SortableItem(Card(card), card.Id))]),
    id: "todo",
    onDropped: drop => SetState(() => Move(drop.Item, drop.To, drop.Index)),
    label: "To do",
    announcements: new SortAnnouncements(
        Instructions: "Space picks the card up, the arrows move it, Space drops it.",
        PickedUp: "{0} lifted from {3}.",
        Moved: "{0}: slot {1} of {2}.",
        MovedInto: "{0} on top of {1}.",
        Refused: "{0} cannot go there.",
        Dropped: "{0} placed in {3}, slot {1}.",
        DroppedInto: "{0} placed on {1}.",
        PutBack: "{0} is back where it was."))
```

- **Das Aussehen gehört dem Theme.** Ein getragenes Element wird an seinem Platz abgeblendet, und seine Kopie folgt
  dem Zeiger unter einem Schatten und neigt sich mit seiner Geschwindigkeit. Ein Theme legt dieses Aussehen für alle
  Listen fest (`With(sortable: new SortableTheme { … })`), und eine Liste legt ihren eigenen `style` darüber, Member für
  Member: `LiftedOpacity` (0.4), `CopyOpacity` (0.92), `CopyElevation`, eine Stufe der Höhenskala des Themes (4), und
  `MaxLean`, wie weit sich die Kopie höchstens neigt, in Grad (12; 0 hält sie aufrecht). Ein getragenes Element behält
  das Aussehen der Liste, aus der es genommen wurde, im Web und auf Photon.

```csharp
ui.UseTheme(PhotonTheme.Instance.With(sortable: new SortableTheme { CopyElevation = 5, MaxLean = 6 }));

Sortable(
    Column(gap: Space.S2, children: [.. cards.Select(card => SortableItem(Card(card), card.Id))]),
    id: "done",
    onDropped: drop => SetState(() => Move(drop.Item, drop.To, drop.Index)),
    style: new SortableTheme { LiftedOpacity = 0.25f, MaxLean = 0 })
```

- **Tiefen.** Eine Liste, deren Elemente die Zeilen eines Baums sind, sagt, wie tief jedes liegt: `indent` an der
  Liste, der Abstand quer zu ihrer Achse zwischen zwei Ebenen, und `depth` an jedem Element, 0 ganz oben. Ein Element
  trägt dann die tieferen Elemente direkt nach ihm mit, seinen Teilbaum, und ein Platz zwischen zwei Elementen sagt in
  `SortDrop.Depth`, wie tief es landet, von der Tiefe des Elements nach dem Platz bis eine tiefer als das Element
  davor. Der Zeiger wählt sie über seinen Weg quer zur Achse, eine Ebene je `indent` ab der eigenen, und die
  Querpfeile schrittweise, wobei sie erst zur Nachbarliste wechseln, wenn der Platz keine andere Tiefe mehr bietet.
  Eine Tiefe, die `accepts` ablehnt, weicht der nächsten, die der Platz erlaubt, und ein Screenreader hört die
  Position unter den Elementen dieser Tiefe und den Namen des Elements, das sie enthält. `TreeView` ist so gebaut.

```csharp
Sortable(
    Column(children: [.. rows.Select(row => SortableItem(Line(row), row.Id, depth: row.Depth))]),
    id: "outline",
    onDropped: drop => SetState(() => Move(drop.Item, drop.Index, drop.Depth)),
    nests: true,
    indent: 24)
```

Umfang: Auf Photon erreicht die Tastatur ein Element über ein eigenes Steuerelement (eine Box ohne eines ist dort
kein Tab-Stopp) ([#1599](https://github.com/eQuantic/equantic-ui/issues/1599)).

## DropZone: Ein Block landet dort, wo er losgelassen wird

*Seit **0.2.0-preview.79***  <!-- eq:since 0.2.0-preview.79 symbol="class DropZone" src="src/eQuantic.UI.Primitives" -->

Eine `DropZone` ist eine Fläche, über die ein `DragItem` getragen und dort losgelassen wird, wo die Person es
loslässt: die Woche eines Kalenders, in der ein Termin auf eine andere Uhrzeit und einen anderen Tag wandert. Zonen,
die eine `group` teilen, nehmen die Elemente der anderen an, eine Woche mit einer Zone pro Tag. Beide Knoten markieren
ihr Kind und fügen keine Box hinzu, das Raster wird also so angeordnet, wie Sie es geschrieben haben, ein `Stack`, der
seine Blöcke in `Positioned`s hält.

```csharp
DropZone(
    Stack(height: 480, children: [.. day.Events.Select(e => Positioned(DragItem(EventCard(e), e.Id, name: e.Title), top: e.Top, start: 0))]),
    id: day.Id,
    onDropped: drop => SetState(() => Move(drop.Item, drop.To, drop.Position.Y)),
    group: "week",
    step: new Size(0, 24),
    onHovered: drop => SetState(() => _landing = drop),
    accepts: drop => drop.To != "sunday",
    describes: drop => $"{drop.To}, {TimeAt(drop.Position.Y)}",
    label: day.Name)
```

- **Das Ablegen gehört Ihnen.** `onDropped` übergibt ein `ZoneDrop`: die Id des Elements, die Zone, die es verlassen
  hat (`From`), die, in der es landet (`To`), und wo darin (`Position`): die obere Anfangsecke des Blocks, gemessen
  vom oberen Rand der Zone und vom Leseanfang, ein in der Mitte gefasster Block landet also mit seiner Oberkante dort,
  wohin seine Oberkante getragen wurde. Nichts bewegt sich hinter Ihrem Rücken; der nächste Build zeigt, wohin er
  ging. `Pointer` ist die Stelle des Zeigers in denselben Koordinaten, für eine Zone mit mehreren Spalten, die die
  Spalte nach dem Finger wählt.
- **Die Schritte gehören Ihnen.** `step` ist die Größe eines Schritts quer und nach unten: Ein Platz wird auf jeder
  Achse, deren Schritt größer als 0 ist, darauf eingerastet und innerhalb der Zone gehalten, auf dem letzten Schritt,
  bei dem der Block noch passt. Eine Meldung erfolgt jedes Mal, wenn sich der eingerastete Platz ändert, eine halbe
  Stunde statt eines Pixels.
- **Wo er landen würde**, wird gemeldet, während ein Block getragen wird (`onHovered`, `null`, sobald er sie
  verlässt), Sie malen den Platz also aus dem Theme. `accepts` wird zuerst gefragt, und ein Platz, den es ablehnt,
  wird weder angeboten noch nimmt er das Ablegen an: ein geschlossener Tag.
- **Im Web und auf Photon** nimmt eine Maus einen Block nach 5 px auf, ein Klick ohne Bewegung öffnet also weiterhin
  einen Block, der ein Link ist, und ein Finger, nachdem er ihn 250 ms still gehalten hat, ein Wischen scrollt also
  weiterhin. Eine Kopie folgt dem Zeiger, der Block wird an seinem Platz abgeblendet, der Scroller unter dem Zeiger
  scrollt nahe seinem Rand, Escape legt ihn zurück, und der Klick, mit dem ein Tragen endet, erreicht den Block nie.
  Das Aussehen ist das `SortableTheme` des Themes, wie das eines Elements einer sortierbaren Liste.
- **Die Tastatur** trägt einen Block von seinem Fokus aus (eine Box ohne eigenen Fokus wird zu einem Tab-Halt):
  Leertaste nimmt ihn auf, die Pfeile bewegen ihn um einen Schritt und, auf einer Achse mit Schritt 0 oder über den
  Rand der Zone hinaus, zur nächsten Zone seiner Gruppe in dieser Richtung, wobei die Plätze übersprungen werden, die
  `accepts` ablehnt; Enter oder Leertaste legt ihn ab, und Escape, Tab oder ein Druck legen ihn zurück.
- **Die Worte sind die der App.** Jeder Schritt wird über eine höfliche Live-Region in den `announcements` der Zone
  gesagt, denen des SDK in der Sprache der lesenden Person, sofern Sie nicht Ihre eigenen übergeben: `{0}` ist der
  Name des Blocks, sein `name` oder was er enthält, und `{1}` der Platz, in Ihren Worten aus `describes`, oder ohne
  es das `label` der Zone. Die `Instructions` beschreiben jedes Steuerelement eines Blocks, wie die eines sortierbaren
  Elements, im Web und auf Photon.

Setzen Sie den Scroller um die Zone, nie hinein: Ein Platz wird in der Box der Zone selbst gemessen, die sich mit dem
Scrollen darum bewegt.

Umfang: Auf Photon erreicht die Tastatur einen Block über ein eigenes Steuerelement (eine Box ohne eines ist dort
kein Tab-Halt), wie ein Element einer sortierbaren Liste ([#1599](https://github.com/eQuantic/equantic-ui/issues/1599)).

## DataTable: Spalten, die eine Person ordnet und bemisst

*Seit **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="OnColumnsReordered" src="src/eQuantic.UI.Components" -->

Eine `DataTable` lässt eine Person ihre Spalten in die gewünschte Reihenfolge bringen und einer Spalte die gewünschte
Breite geben, und sagt es Ihnen, so wie sie Ihnen sagt, welche Überschrift zum Sortieren gedrückt wurde. Sie behalten
beides, und der nächste Build zeichnet es.

```csharp
new DataTable(_columns, rows)
{
    ColumnOrder = _order,
    OnColumnsReordered = order => SetState(() => _order = order),
    OnColumnResized = (column, width) => SetState(() =>
        _columns[column] = _columns[column] with { Track = GridTrack.Fixed(width) }),
}
```

- **Die Reihenfolge ist eine Liste von Positionen** in `Columns`, in der Reihenfolge, in der sie gezeichnet werden;
  null zeichnet sie wie deklariert. Die Zellen einer Zeile bleiben in der deklarierten Reihenfolge und folgen ihrer
  Spalte, und `SortColumn`, `OnSort` und `OnColumnResized` benennen eine Spalte weiter nach ihrer deklarierten
  Position. Eine Reihenfolge, die eine Spalte auslässt oder eine doppelt nennt, zeichnet trotzdem jede Spalte einmal.
- **Eine Spalte verschieben.** Solange `OnColumnsReordered` gesetzt ist, wird eine Überschrift mit einem Zeiger an
  eine andere Stelle gezogen oder mit der Tastatur verschoben: Leertaste nimmt sie auf, die Pfeile bewegen sie,
  Leertaste legt sie ab, und jeder Schritt wird einem Screenreader gesagt. Eine Linie zeigt, wo sie landet, in der
  `TableTheme.ColumnDropColor` des Themes. Eine Überschrift, die sortiert, sortiert weiter bei einem Klick ohne
  Bewegung und bei Enter. Die Tabelle übergibt Ihnen die ganze neue Reihenfolge.
- **Eine Spalte in der Breite ändern.** Solange `OnColumnResized` gesetzt ist, hat jede Spalte, deren Spur eine
  Breite ist (`GridTrack.Fixed`), einen Griff am Rand ihrer Überschrift: Ziehen Sie ihn und die Breite folgt dem
  Zeiger, oder fokussieren Sie ihn und die Pfeile ändern sie in Schritten von 16 dp. Eine Spalte bleibt zwischen
  ihrer `MinWidth` (64 dp) und ihrer `MaxWidth` (1024 dp). Eine Spalte, deren Breite das Layout bestimmt (`Flex`,
  `Auto`), hat keinen Griff und nimmt, was die anderen lassen. Ein Screenreader hört den Griff als Trenner mit seiner
  Breite, im Web und auf Photon.

Umfang: Auf Photon wird eine Überschrift, die nicht sortiert, nur mit einem Zeiger verschoben, da sie kein eigenes
Steuerelement hat ([#1599](https://github.com/eQuantic/equantic-ui/issues/1599)).

## Ein Abzeichen in der Ecke, und der Kontrakt, der `Positioned` ist

`Positioned` ist ein Kontrakt mit dem ELTERNTEIL: wie ein Flex-Gewicht bedeutet es sonst nirgends
etwas. Es muss Kind eines `Stack` sein, und bis 0.2.0-preview.18 hieß das *direktes* Kind: Eine
Komponente, deren `Build` eines zurückgab, wurde nicht erkannt, fiel auf ihr Kind zurück und trat dem
Fluss bei. Ein Eckenbutton rendete über der Platte, zu der er gehörte, hart am linken Rand, auf beiden
Zielen und stillschweigend.

Beide Realisierer lösen nun durch die Komponente auf, also funktioniert das hier:

```csharp
Stack(children: [
    CodeSlab(code),
    CopyAction(code),      // sein Build gibt Positioned(top: 0, end: 0) zurück
])
```

> Ein positioniertes Kind nimmt weiterhin nicht an der INHALTSGRÖSSE des Stacks teil, sonst würde ein
> Eckenabzeichen die Platte wachsen lassen, auf der es sitzt.

Ein positioniertes Kind, das FÜLLT, spannt den Stack zwischen seinen Ankern auf, auch wenn der Stack
sich nach seinem Inhalt misst: Der Fluss gibt dem Stack zuerst seine Größe, und dann ist
`Positioned(action, top: 0, bottom: 0, end: 0)` um eine Box der Höhe `Fill` genau so hoch wie die Zeile
daneben. So ist die Aktion einer `SwipeableRow` auf jedem Ziel so hoch wie ihre Zeile, wie die absolute
Box des Webs und das positionierte Kind von Flutter.

Eine Box, die nicht füllt und am Anfang und am Ende verankert ist, nimmt die Breite dazwischen ein, wie
ein Block im Web die Breite seines Containers einnimmt:
`Positioned(Box(new BoxStyle { Height = 1, Background = line }), top: 40, start: 0, end: 0)` ist eine Stundenlinie so breit wie ihr Tag, auf
jedem Ziel. Die Dehnung ist die eines Blocks: Ein Button oder ein Link darin behält seine eigene
Breite, die Höhe wird zwischen einem Anker oben und einem unten nicht gedehnt, und ein mit `ShiftX`
oder `ShiftY` verschobenes Kind behält seine eigene Breite, damit die Verschiebung ein Bruchteil des
Kindes bleibt.

### Nach Bruchteil platziert, um die eigene Größe verschoben

*Seit **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="public float? StartFraction" src="src/eQuantic.UI.Primitives" -->

Ein Rand ist ein Punktversatz, ein BRUCHTEIL des Stacks, oder beides addiert; dann verschieben
`ShiftX` und `ShiftY` das Kind um Bruchteile seiner EIGENEN Größe (Flutters
`FractionalTranslation`). So wird etwas auf einer Box platziert, deren Größe die Anwendung nie
erfährt: ein Tooltip, 16 über dem Punkt bei 50% / 25% einer Karte zentriert, welche Breite die Karte
am Ende auch hat.

```csharp
Positioned(tooltip, top: -16, startFraction: 0.5f, topFraction: 0.25f, shiftX: -0.5f, shiftY: -1f)
```

Das Web schreibt `left: 50%; top: calc(25% - 16px); transform: translate(-50%, -100%)`. Photon
platziert mit derselben Arithmetik in seinem Layout-Durchgang, also liegt die Trefferregion dort, wo
das Kind gezeichnet wird, so wie ein CSS-Transform es im Browser lässt.

## Ein Gitter, das eine Spur so oft wiederholt, wie sie passt

*Seit **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="public static GridTrack AutoFill" src="src/eQuantic.UI.Primitives" -->

`GridTrack.AutoFill(min)` ist so viele Spalten, wie Spuren von mindestens `min` Breite passen, der
Gap des Gitters zwischen ihnen, und sie teilen sich, was übrig bleibt: das Kartengitter, das jedes
Handoff als `repeat(auto-fill, minmax(210px, 1fr))` zeichnet, was das Web als
`minmax(min(210px, 100%), 1fr)` schreibt, damit ein Gitter, das schmaler als eine Spur ist, eine
Spalte eigener Breite ist statt eines Überlaufs, so wie Photon es zeichnet. Das Minimum ist
mindestens 1dp und das Gewicht mindestens 1.

```csharp
Grid([GridTrack.AutoFill(210)], gap: 10, width: SizeValue.Fill, children: [.. cards])
```

Es ist die ganze Spaltenliste des Gitters: Neben einer anderen Spur bräuchte es einen Löser, um die
Breite zu teilen, und der Konstruktor verweigert sie mit dem Grund. Auf einer Breite, die das Gitter
aus seinem eigenen Inhalt bemisst, gibt es nichts zu teilen, es ist also eine Spalte an ihrem
Minimum, was CSS dort auch antwortet.

## Wissen, wann etwas auf dem Bildschirm ist

*Seit **0.2.0-preview.20***  <!-- eq:since 0.2.0-preview.20 symbol="class InView" src="src/eQuantic.UI.Primitives" -->

```csharp
InView(Heading(section.Title), visible => SetState(() => _active = visible ? section.Id : _active))
```

Die Frage, die ein Inhaltsverzeichnis wirklich stellt, ist *welche Überschrift die Leserin ansieht*,
und die einzige Art, sie zu beantworten, war die Scrollposition der Seite, die auf einer `ScrollView`
lebt, der Artikel musste also in eine gehüllt werden. Das ändert das Scrollmodell der ganzen Seite:
Der klebende Header klebt nicht mehr am Fenster, die eigene Scroll-Wiederherstellung des Browsers
funktioniert nicht mehr, und die Adressleiste versteckt sich auf einem Telefon nicht mehr.

Ein roher Versatz hätte auch nicht viel geholfen. Er ist eine Zahl in den Koordinaten der Seite, und
"ist diese Überschrift darüber hinaus" zu beantworten braucht die Position jeder Überschrift, eine
Messung, die eine Write-once-Komponente nichts angeht und die sie auf beiden Zielen nicht gleich
machen kann. Anwesenheit ist die Frage, also ist Anwesenheit, was dies meldet.

- Feuert nur auf den **Übergängen**: true, wenn das Kind ins Blickfeld kommt, false, wenn es es
  verlässt. Nie einmal je Frame, während es dort sitzt.
- `Threshold` (0 bis 1) verlangt mehr als einen Splitter: eine Überschrift, halb oben heraus, ist
  nicht die, auf der die Leserin ist.
- Nicht sichtbar ist der angenommene Zustand, eine Komponente, die mit ihrem Kind außerhalb des
  Bildschirms montiert, hört also nichts. Dreißig Überschriften kündigen keine dreißig Abwesenheiten
  an.
- Layout-durchlässig: Es nimmt keinen Platz und zeichnet nichts.

Im Web ist es ein `IntersectionObserver`: kein Scroll-Listener, also keine Arbeit in den Frames, in
denen nichts überschreitet, und die Messung passiert außerhalb des Haupt-Threads. Photon vergleicht
Grenzen mit der Fläche einmal je Frame, auf einem Gang, den es schon macht.

Beide beschneiden. Eine Reihe, die aus einer `ScrollView` oder aus einer beschneidenden `Box`
herausgescrollt ist, ist nicht auf dem Bildschirm. Auf Photon verengt sich, was als sichtbar gilt,
durch jeden Schnitt, so wie Malen und Eingabe sich schon verengen; im Web beschneidet der Observer
selbst an jedem Vorfahren. So lädt eine gefensterte Liste nur, was die Leserin sehen kann, und das
ist die Arbeit, die dies billig macht. *Das Beschneiden verengt sich auf Photon seit
0.2.0-preview.21.*

Zwei Dinge mussten im Web wahr sein, bevor irgendetwas davon etwas meldete, und beide waren falsch,
als dies ausgeliefert wurde (behoben in **0.2.0-preview.21**):

- **Der Marker gehört auf das KIND**, nie auf die layout-durchlässige Hülle. `display: contents`
  erzeugt keine Box, also beobachtet ein auf die Hülle gerichteter Observer ein 0×0-Rechteck am
  Ursprung. Er meldet treu, über einen Ort, an dem die Überschrift nie ist.
- **Die Observer hängen sich an, nachdem der Durchgang GESCHRIEBEN wurde.** Ein Durchgang erzeugt
  einen Baum; der Render-Manager schreibt ihn, sobald der Durchgang zurückkehrt. Das Festschreiben
  innerhalb des Durchgangs suchte Elemente, die noch nicht existierten, fand keine und löschte die
  Deklarationen, sodass eine frisch hydrierte Seite jeden markierten Knoten ohne Observer trug und
  erst ein spätes Neurendern sie anhängte. Auf einer Seite, auf der sich sonst nie etwas ändert, ist
  das nie.

## Wo ein Link die Leserin zurücklässt

*Seit **0.2.0-preview.23***  <!-- eq:since 0.2.0-preview.23 symbol="bool KeepsPosition" src="src/eQuantic.UI.Primitives" -->

```csharp
new Link("/docs/Storage", Text("Storage")) { KeepsPosition = true }
```

Eine Navigation beginnt die neue Seite oben, was für einen Link richtig ist, der Sie woandershin
bringt, und falsch für einen, der ein Panel neben einer Liste tauscht, in der Sie halb unten waren.
Eine Dokumentations-Seitenleiste ist der Fall, der ihm den Namen gibt: Die Shell wird bewahrt, und
nur ein paar hundert Knoten werden geflickt, und dann springt alles nach oben, was sich für die
Person, die hinsieht, genau so liest, als hätte die Seite neu geladen.

Chrome, das sein EIGENES Scrollen behält, hatte das Problem nie und braucht dies nicht. Es ist für
die Layouts, in denen Liste und Inhalt ein Scrollen teilen.

## Ein Link, der neben der Seite öffnet

*Seit **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="bool OpensBeside" src="src/eQuantic.UI.Primitives" -->

```csharp
Link("/terms", Text("terms of use"), opensBeside: true)
```

Ein Formular, das seinen Entwurf im Zustand der Seite hält, verliert ihn, wenn ein Link neben seinem
Einwilligungsfeld den Leser wegführt. `opensBeside:` öffnet das Ziel in einem neuen Tab, von der
Seite getrennt (`target="_blank" rel="noopener noreferrer"`, auf dem Server und nach der Hydration
gleichermaßen), und der Router überlässt den Klick dem Browser. Auf Photon geht ein absolutes
`http`- oder `https`-Ziel an den Browser des Systems, und die App bleibt, wo sie ist; eine Route der
App selbst navigiert an Ort und Stelle, da es keine zweite Seite gibt, in der sie sich öffnen ließe.

## Öffnen, womit eine Aktion geantwortet hat

*Seit **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="ValueTask<bool> OpenAsync" src="src/eQuantic.UI.Primitives" -->

```csharp
Button("See the PDF", onPressed: async () =>
{
    var address = await PrepareCatalogue();           // a [ServerAction]
    await Navigator.Of(context).OpenAsync(address);   // or DownloadAsync(address, "Catalogue.pdf")
})
```

Ein Handler, der eine Server Action abgewartet hat, öffnet die Adresse, mit der sie geantwortet hat,
ohne einen zweiten Druck auf einen Link. `OpenAsync` öffnet sie neben der App (im Web ein neuer, von
der Seite getrennter Tab, auf Photon der Browser des Systems), und `DownloadAsync` übergibt die
Datei unter einem Namen: Der Browser lädt eine Datei vom Origin der Seite selbst unter diesem Namen
herunter und öffnet die eines anderen Origins in einem Tab, da er den Namen ignorieren und die Seite
wegnavigieren würde. Beide antworten, ob es geschehen ist: false, wenn der Browser den Tab blockiert
hat (ein Browser lässt eine Seite einige Sekunden nach dem Druck einer Person einen öffnen, und eine
abgewartete Aktion bleibt innerhalb davon), wo das Ziel nichts öffnet (das Rendern eines Servers)
und für jedes Schema außer `http` und `https`, das nie öffnet. Eine zur Seite relative Adresse wird
im Web gegen sie aufgelöst; Photon hat keine Seite, also nimmt es eine absolute Adresse und lehnt
den Rest ab. Eine Datei, die die App im Speicher hält, ist `IFileSaver`s. *Wie löst Flutter das?*
`launchUrl` aus `url_launcher`, einem Plugin; hier wird es mit dem Navigator geliefert.

## Welche Ziele ein Link trägt

Ein `Link`, ein `TextRun` mit `Destination` und ein Link in einem `Markdown` schreiben ihr Ziel im Web
nur, wenn es ein Pfad (relativ oder ab der Wurzel), eine Query, ein Fragment, eine Adresse ohne
Protokoll (`//`) oder eine `http`-, `https`-, `mailto`- oder `tel`-URL ist. Jedes andere Schema wird
ganz ohne `href` geschrieben: Der Text bleibt und führt nirgendwohin. Der Grund ist ein
`javascript:`-Ziel, das der Browser ausführt, wenn man dem Link folgt, und das das Markdown eines
Lesers mitbringen kann. Das Schema wird gelesen, wie der Browser es liest, mit Groß- und Kleinschreibung und den Zeichen, die er
ignoriert. Auf Photon übergibt ein gedrückter Link sein Ziel an das
`NavigationRequested` der App, und ein `IUrlLauncher` öffnet nur, was die `OpenUrlPolicy` der App
erlaubt.

## Ein Overlay zeigen, das nichts geöffnet hat

*Seit **0.2.0-preview.16***  <!-- eq:since 0.2.0-preview.16 symbol="class InFlow" -->

```csharp
InFlow(Dialog("Delete this?", "It cannot be undone.", [new DialogAction("Delete")]))
InFlow(Drawer(content))          // kein `open: true` nötig, siehe unten
InFlow(BottomSheet(content))
InFlow(Popover(trigger, panel))
```

Ein Dialog, ein Drawer, ein Sheet und ein Popover existieren erst, sobald etwas sie öffnet, und wenn
es das tut, nehmen sie den ganzen Viewport: ein Scrim über der Seite, die Fläche davor zentriert oder
angeheftet, eine Escape-Bindung, eine Eingangsanimation. Eine Seite, die eines ZEIGEN will
(Dokumentation, eine Design-Durchsicht, eine Suite visueller Regression), will die Fläche und nichts
davon. Fünf Komponenten rendeten leer.

`InFlow` nennt die Absicht; jedes Overlay antwortet darauf, indem es sein Panel baut und nichts
weiter, weil die Komponente das Einzige ist, das weiß, was ihre Fläche ist.

Im Fluss gibt es **kein offen oder geschlossen**: Das Panel ist platziert, also ist es da. `Open`
bestimmt, ob die EBENE existiert, und es gibt keine Ebene. Ein Drawer umschließt seinen Inhalt, statt
den Viewport zu füllen (die volle Höhe gehört dem Rand, an dem er angeheftet ist, und er hat keinen
Rand); ein Popover zeichnet sein Panel ohne seinen Auslöser; ein `PullToRefresh` ruht mit
unbedecktem Indikator, da nichts gezogen werden kann.

Es ist kein Vorschaumodus: Die Fläche ist echt, mit echten Aktionen. Was wegfällt, ist die
Darstellung. Und die Absicht endet mit dem Knoten: Ein wirklich geöffneter Dialog neben einem in der
Vorschau nimmt weiterhin den Viewport.

## Einen Zustand zeigen, der nicht eingetreten ist

*Seit **0.2.0-preview.15***  <!-- eq:since 0.2.0-preview.15 symbol="class Simulated" -->

```csharp
Simulated(SimulatedState.Hovered, Button("Save"))
Simulated(SimulatedState.Pressed | SimulatedState.Focused, IconButton(Icons.Check, "Done"))
```

Ein gedrückter Button kann einem Konstruktor nicht übergeben werden: gedrückt ist etwas, das der Host
beobachtet, nicht etwas, das ein Baum nennt. Also konnten eine Dokumentationsgalerie, eine
Design-Durchsicht und eine Suite visueller Regression immer nur den Ruhezustand eines Controls
zeigen, und die drei Zustände, die eine Leserin am meisten vergleichen will, waren die drei, die
keine Seite zeichnen konnte.

Ein Knoten statt einer Eigenschaft an jeder interaktiven Komponente: Er komponiert, er deckt die
Komponenten ab, die noch nicht existieren, und er funktioniert für ein Control, das drei Ebenen tief
in einer Karte in der Vorschau steckt. Geschachtelte Vorschauen KOMBINIEREN sich: eine gehoverte
Karte, die einen gedrückten Button hält, sind zwei Knoten, und der innere schaltet den Hover des
äußeren nicht ab.

Es ändert nur, was GEZEICHNET wird. Nichts wird aufgerufen, kein Zustand wird betreten, kein Handler
läuft, und der Zustand endet mit dem Knoten: Das Control daneben verhält sich normal.

Im Web können `:hover` und `:focus-visible` nicht aus CSS erzwungen werden (nichts kann es, und das
ist der Sinn einer Pseudoklasse), die Diffs, die jene Regeln tragen, werden also in die Basisregel
eingefaltet. Dieselben Deklarationen, die Vorschau ist also die echte Sache und nicht eine Annäherung
an sie. Ein simulierter Druck nutzt genau denselben Selektorkörper, den ein echter Druck nutzt, und
das ist, was die beiden am Abdriften hindert.

## Eine eingebettete Seite: `WebFrame`

`WebFrame` zeigt ein Dokument, das nicht der App gehört, über seine Adresse oder als Ganzes
übergeben, isoliert vom Baum um es herum: den Checkout eines Zahlungsanbieters, eine Karte, ein
Video, die Vorschau des Playgrounds.

```csharp
WebFrame(WebContent.Url("https://checkout.example.com/pay"), "Payment",
    sandbox: WebSandbox.Scripts | WebSandbox.SameOrigin | WebSandbox.Forms | WebSandbox.Popups
        | WebSandbox.Payment)
```

Der Titel ist das, was Hilfstechnologien als Namen des Frames ansagen, deshalb ist er nicht
optional. Der Frame füllt, was sein Elternelement ihm anbietet, sofern er keine Größe bekommt, denn
ein Dokument hat keine eigene Größe, nach der man fragen könnte.

`WebSandbox` sagt, was das Dokument tun darf, und nichts, was nicht genannt ist, ist erlaubt. Es
beginnt mit `Scripts` allein. Vier Flags lockern die Isolation des Frames selbst: `Scripts`,
`SameOrigin`, `Forms` und `Popups`. Die übrigen geben dem Dokument etwas, das seine Seite nutzen
darf und das der Browser einer eingebetteten Seite einer anderen Origin verweigert, bis die Seite es
weitergibt:

| Flag | Was das Dokument tun darf |
| --- | --- |
| `Payment` | eine Zahlung über die Wallet des Geräts annehmen (Apple Pay, Google Pay) |
| `Camera` | nach der Kamera fragen |
| `Microphone` | nach dem Mikrofon fragen |
| `Location` | fragen, wo das Gerät ist |
| `Fullscreen` | den ganzen Bildschirm füllen, wie es ein Videoplayer tut |
| `CopyToClipboard` | in die Zwischenablage kopieren (sie zu lesen wird nicht weitergegeben) |
| `Passkeys` | sich mit einem Passkey anmelden und einen erstellen |

Ein eingebetteter Checkout eines Zahlungsanbieters bietet die Karte ohne `Payment` an und die
Wallets nur damit. Eine weitergegebene Fähigkeit bleibt Sache der Person: Ein Dokument, das die
Kamera bekommen hat, fragt danach, wie die Seite es täte, und die Person kann ablehnen. Wallet und Passkey brauchen außerdem `SameOrigin`, denn einem Dokument ohne seine Origin wird beides
verweigert, und eine Seite gibt nur weiter, was sie hat: Ein `Permissions-Policy`-Header, den der
Host oder ein Proxy davor sendet und der der Seite eine Fähigkeit verweigert, verweigert sie jedem
Frame auf der Seite.

*Seit **0.2.0-preview.67***  <!-- eq:since 0.2.0-preview.67 symbol="Payment = 16" src="src/eQuantic.UI.Primitives" -->

Im Web schreiben Server und Browser den Frame auf dieselbe Weise, die Isolation in das `sandbox`
des iframes und das, was die Seite weitergibt, in sein `allow`, sodass eine Wallet nicht erst
erscheint, wenn die Seite fertig geladen ist. Photon hat noch keine Fläche für Webdokumente, und
sobald es eine hat, liest es dieselben Flags.

### Mit der eingebetteten Seite sprechen

*Seit **0.2.0-preview.76***  <!-- eq:since 0.2.0-preview.76 symbol="interface IFrameHost" src="src/eQuantic.UI.Primitives" -->

Ein Frame und das Dokument darin können miteinander sprechen, und beide Seiten sind C#: Ein Editor,
der die Website einbettet, die er bearbeitet, hört, welcher Text dort angetippt wurde, und bittet den
Frame nach dem Speichern, seine Texte neu zu lesen.

Die einbettende Seite hört mit `onMessage` und sendet mit `post`:

```csharp
public sealed class SiteEditor : StatefulComponent
{
    private FramePost? _refresh;
    private string _editing = "";

    private void Selected(FrameMessage message)
    {
        if (message.Kind == "select") SetState(() => _editing = message.Data);   // "text:Home_Title"
    }

    private void Saved() => SetState(() =>
        _refresh = new FramePost((_refresh?.Version ?? 0) + 1, "refresh", _editing));

    public override VisualNode Build(ComponentContext context) =>
        WebFrame(WebContent.Url("https://site.example.com/?preview=ticket"), "The site",
            sandbox: WebSandbox.Scripts | WebSandbox.SameOrigin,
            onMessage: Selected, post: _refresh);
}
```

Die eingebettete Seite nimmt `IFrameHost` entgegen und fragt in `OnMount`, ob sie eingebettet ist:

```csharp
public sealed class EditableHome(IFrameHost host) : StatefulComponent
{
    private IDisposable? _messages;
    private bool _editing;
    private int _reads;

    protected override void OnMount()
    {
        _messages = host.Subscribe(message =>
        {
            if (message.Kind == "refresh") SetState(() => _reads++);
        });
        SetState(() => _editing = host.IsFramed);
    }

    protected override void OnUnmount() => _messages?.Dispose();

    private void Tapped(string key) => host.Post("select", $"text:{key}");
}
```

Die App sagt, welche Seiten ihre Seiten einbetten und mit ihnen sprechen dürfen, in `Program.cs`
oder in der Konfiguration:

```csharp
ui.AllowFrameHostOrigins("https://backoffice.example.com")
```

```json
{ "EQuantic": { "FrameHost": { "AllowedOrigins": [ "https://backoffice.example.com" ] } } }
```

Eine Nachricht sind zwei Strings, ein `Kind`, das die App benennt, und `Data`, das sie schreibt und
liest, und `FrameMessage.Origin` ist der Ursprung, den der Browser ihr aufgestempelt hat, nie einer,
den die Nachricht behauptet. Wer gehört wird, entscheidet sich, bevor ein Callback läuft:

- Der Frame hört nur das Dokument, das er geladen hat, vom Ursprung seiner Adresse. Eine Nachricht
  aus dem eigenen Fenster der Seite, aus einem anderen Frame oder aus dem Frame, nachdem er zu einer
  anderen Website navigiert ist, wird verworfen. Ein Senden ist an genau diesen Ursprung adressiert,
  sodass der Browser es keinem anderen Dokument zustellt.
- Die eingebettete Seite hört nur die Seite, die sie einbettet, und nur, wenn deren Ursprung einer
  ist, den die App erlaubt. Sie sendet an die erlaubten Ursprünge mit Namen, sodass eine Seite eines
  anderen Ursprungs, die sie einbettet, nichts erhält. Ein Wert, der kein Ursprung ist, hält die App
  beim Start an.
- Nur die erlaubten Ursprünge dürfen die Seiten der App einbetten, neben dem eigenen Ursprung der
  App, ob die Content-Security-Policy an ist oder nicht. Ist sie aus, trägt jede Seite
  `Content-Security-Policy: frame-ancestors 'self'` mit den erlaubten Ursprüngen, und nichts weiter.
  Ist sie an, trägt ihre eigene `frame-ancestors` sie, und `AllowFramingBy` lässt eine Seite
  einbetten, ohne gehört zu werden. Eine Seite, die eingebettet Bearbeitungselemente zeigt, kann von
  keiner anderen Website eingebettet werden.
- Ein `http`-Ursprung wird außerhalb von Development beim Start abgelehnt, da sich jeder im Netz
  zwischen dem Browser und ihm als er ausgeben könnte, es sei denn, sein Host ist das Loopback
  (`localhost`, `127.0.0.1`, `[::1]`).

Ein Senden sind Daten, wie eine Scroll-Anfrage: Der Frame sendet jede `Version` einmal, nachdem die
Seite gezeichnet hat, an das Dokument, das er in diesem Moment enthält. Ein Dokument, das noch lädt,
verpasst es, also fragt eine eingebettete Seite, die etwas erfahren muss, zuerst.

Ein Frame, der spricht, braucht `SameOrigin` und ein per Adresse geladenes Dokument. Ohne
`SameOrigin` gibt der Browser dem Dokument einen opaken Ursprung, und ein als Ganzes übergebenes
Dokument hat keinen eigenen, also könnte keinem von beiden eine Nachricht zugeordnet werden. Die
Seite lehnt einen solchen Frame ab, auf dem Server und im Browser, mit einer Meldung, die die
Korrektur nennt. Sie fügt `SameOrigin` nie selbst hinzu, da das die gewählte Isolation lockern würde.

Außerhalb eines Frames ist `IFrameHost` untätig: `IsFramed` ist falsch, ein Senden geht nirgendwohin
und nichts kommt an. Auf dem Server ist es genauso, also wird die Seite dort als eine Seite
gerendert, die niemand einbettet, und `IsFramed` in `OnMount` zu lesen hält das erste Bild des
Browsers gleich dem des Servers. Photon hat noch keine Fläche für Webdokumente und registriert kein
`IFrameHost`, also nimmt eine mit Photon geteilte Seite `IFrameHost?`. Eine native Web View wird
dieselben Member über ihre Skript-Nachrichten-Handler beantworten.

## Siehe auch

- [Write-once-Komponenten](WriteOnceComponents-de): die gemeinsame Architektur, auf der diese Komponenten reiten
- [Design System](DesignSystem-de): Tokens, Dichte, Theming, die atomare Style-Engine
- [Code-Editor](CodeEditor-de): das Editor-Modell, `CodeBlock` und `CodeEditor`
- [Server-Integration](ServerIntegration-de): SSR, SEO und Serverkonfiguration
