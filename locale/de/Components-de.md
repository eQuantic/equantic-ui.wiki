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
eine Leiste breit ist); darüber hinaus ist die Antwort bei beiden ein `Drawer`. Titel, `leading`-Slot und Aktionen der Leiste sowie das Icon eines Ziels sind Knoten, keine Strings und keine Glyphen des Katalogs ([Die Navigation nimmt deinen eigenen Inhalt](FieldsAndStyles-de#die-navigation-nimmt-deinen-eigenen-inhalt)).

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

## Siehe auch

- [Interaktion und Barrierefreiheit](Interaction-de)
- [Felder und Stile](FieldsAndStyles-de)
- [Listen und Daten](ListsAndData-de)
- [Layout, Links und Overlays](LayoutLinksAndOverlays-de)
- [Write-once-Komponenten](WriteOnceComponents-de): die gemeinsame Architektur, auf der diese Komponenten reiten
- [Design System](DesignSystem-de): Tokens, Dichte, Theming, die atomare Style-Engine
- [Code-Editor](CodeEditor-de): das Editor-Modell, `CodeBlock` und `CodeEditor`
- [Server-Integration](ServerIntegration-de): SSR, SEO und Serverkonfiguration
