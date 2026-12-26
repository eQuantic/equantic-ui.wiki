# Interaktion und Barrierefreiheit

> 🌐 Diese Seite auf: [English](Interaction) · [Português](Interaction-pt-BR) · [Español](Interaction-es) · [Français](Interaction-fr) · **Deutsch**

Wie sich jede Komponente unter Tastatur, Zeiger und Screenreader verhält: der Vertrag, den jede
einhält, der Inhalt, den sie statt eines Strings nimmt, und der rohe Zeiger und die Gesten für eine
eigene Komponente der App. Der Katalog der Komponenten steht unter [Komponenten](Components-de).

## Der Interaktionskontrakt

Der Interaktionskontrakt des Design Systems wird von den Realisierern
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
Knoten: einen String oder eine Zeile mit einem Icon, einem Badge oder einer eigenen Komponente der App. Ein Text,
der kein eigenes Aussehen angibt, wird gezeichnet, wie das Label des Steuerelements gezeichnet wird, und ein `Icon` in der Größe der eigenen Icons des Steuerelements.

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
`SwipeableRow` den `actionTitle`, den ihre aufgedeckte Aktion zeigt. Ein String funktioniert ebenso, und ein Text,
der kein eigenes Aussehen nennt, wird gezeichnet, wie der Titel der Zeile, ihre Bildunterschrift, die Überschrift des
Abschnitts oder die Wörter der Aktion gezeichnet werden.

```csharp
ListItem(Row(gap: Space.S1, children: [Text("Inbox"), Badge(3)]), "3 new", onPressed: Open)
new AccordionItem(Row(gap: Space.S2, children: [Icon(Icons.Info), Text("Shipping")])) { Content = details }
new SwipeableRow(row, actionTitle: "Archive", Icon(Icons.Check), onAction: Archive)
```

Eine Zeile, die man drückt, die Überschrift eines Abschnitts und eine aufgedeckte Aktion werden durch die Wörter ihres
Inhalts benannt, im Web und auf Photon. Eine Zeile wird durch ihren Titel und ihren Untertitel zusammen gelesen, wie
Flutters `ListTile` sie zusammenführt.

### Ein Dialog, eine Meldung, ein Tooltip oder ein Avatar zeigt den eigenen Inhalt der App

*Seit **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="public VisualNode Message" src="src/eQuantic.UI.Components" -->

Was diese Komponenten zeigen, ist ein Knoten, eine Zeile mit einem Icon, ein fetter Betrag oder eine Komponente der App
selbst, und ein String funktioniert ebenso. Ein `Dialog` nimmt `title`, `content` und `actions`, eine `DialogAction`
ihr `Child`, ein `Toast` seinen `content` und seine `action`, ein `Banner` seinen `title` und `content`, ein `Tooltip`
seine `message`, ein `EmptyState` sein `icon`, `title` und `content`, und ein `Avatar` sein `child`. Jeder Text, der kein
eigenes Aussehen nennt, wird in dem Aussehen gezeichnet, das die Komponente ihm gibt, und ein Knoten, der sein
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

### Das Symbol eines Buttons, eines Felds oder einer Aktion ist ein Knoten der App

*Seit **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="public VisualNode? SelectedIcon" src="src/eQuantic.UI.Components" -->

Das `leading` eines `Button`, das `icon` und das `selectedIcon` eines `IconButton`, das `leading` eines `TextInput` und
eines `FormInput`, das `icon` eines `CultureSwitcher` und das `actionIcon` einer `SwipeableRow` nehmen je einen
Knoten: `Icon(Icons.Plus)`, ein Symbol eines Pakets oder eine Komponente der App. Ein `Icon`, das weder Größe noch Farbe
nennt, wird in der Größe und Farbe gezeichnet, die das Steuerelement seinem Glyph gab, und eines, das seine eigenen
nennt, behält sie.

```csharp
Button("New invoice", onPressed: Create, leading: Icon(Icons.Plus))
IconButton(Icon(Icons.Heart), "Favourite", onPressed: Toggle, selectedIcon: Icon(Icons.HeartFilled))
TextInput(phone, onChanged, "Phone", leading: Row(gap: 4, children: [Text("+55")]))
new SwipeableRow(row, actionTitle: "Archive", Icon(Icons.Check), onAction: Archive)
```

Ein Symbol-Button wird durch sein `label` benannt, ein Feld durch seinen Titel, und ein Button und eine Aktion durch
ihre Wörter, welches Symbol es auch ist. Ein ladender Button zeigt seinen Spinner anstelle des vorangestellten Knotens.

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

#### Ihr Name, und was den Fokus zuerst bekommt

*Seit **0.2.0-preview.29***  <!-- eq:since 0.2.0-preview.29 symbol="data-eq-initial-focus" src="src/eQuantic.UI.Web" -->

Die Ebene nennt auch ihren NAMEN (`Overlay.Label`, da der `Dialog` seinen Titel als `aria-label`
weitergibt), eine destruktive Bestätigung ist ein `role="alertdialog"`, bestimmt angekündigt
(`Overlay.Alert`), und der Anfangsfokus bevorzugt die SICHERE Aktion: Der `Dialog` markiert seinen
Ghost-Button (`Button.InitialFocus`), sodass ein aus Reflex gedrücktes Enter abbricht statt zu
zerstören.

#### Eine Ebene beginnt, wo `Focus` es sagt

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="public FocusMove? EnterLayer" src="src/eQuantic.UI.Primitives" -->

Eine Ebene beginnt bei dem ersten Steuerelement darin, das den Fokus mit `Focus(autofocus: true)` verlangt, um ein Steuerelement jeder Art: ein `Pressable`, ein `Link`, ein Feld, eine eigene Komponente. Ohne eines beginnt sie bei ihrem ersten Steuerelement, und ganz ohne Steuerelement bei der Ebene selbst. `Button.InitialFocus` und `Pressable.InitialFocus` gibt es nicht mehr, und der `Dialog` umschließt seinen Ghost-Button mit demselben `Focus`, den eine App schreibt. Ein Textfeld mit eigenem `autofocus: true` behält die Tastatur, die es nimmt, also beginnt ein Dialog mit einem Eingabefeld in diesem Feld und nicht beim Ghost-Button.

```csharp
public class RenameDialog(string name, Action<string> renamed, Action close) : StatelessComponent
{
    public override VisualNode Build(ComponentContext context) =>
        Overlay(label: "Rename the file", child: Column(gap: Space.S3, children:
        [
            Button("Close", Variant.Ghost, onPressed: close),
            Focus(autofocus: true, child: Button("Rename", onPressed: () => renamed(name))),
        ]));
}
```

Die Bitte der App geht vor. `RequestFocus()` auf einem Knoten der Ebene, aufgerufen in dem Handler, der sie öffnet, sagt, wo sie beginnt. Aufgerufen auf einem Knoten der Seite in dem Handler, der sie schließt, sagt es, wohin der Fokus geht, statt zu dem zurück, was sie geöffnet hat. Eine Bitte, die nirgends landen kann, ändert nichts.

Eine Ebene, die an die Stelle einer anderen tritt, der nächste Schritt eines Assistenten, gibt den Fokus an das zurück, was die erste geöffnet hat, und eine erneut geöffnete Ebene beginnt von vorn, nicht dort, wo sie verlassen wurde. Dieselben Regeln, einmal im `FocusManager` geschrieben, laufen im Web und auf Photon.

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

#### Ein Akkord, der nicht immer lebt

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

#### `focusScoped` und `enabled` über die Fabrik

*Seit **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="bool focusScoped = false" src="src/eQuantic.UI.Components" -->

Die Fabrik `Shortcut` nimmt beide, `focusScoped:` und `enabled:`, wie ihr Konstruktor, also übergibt ein
Bildschirm sie als Argumente und setzt sie nie in einem Initialisierer.

#### Ein Akkord, der auf einem Mac der eine und anderswo der andere ist

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="KeyboardConvention? convention = null" src="src/eQuantic.UI.Primitives" -->

Ein Befehl, dessen Akkord auf einem Mac der eine und überall sonst der andere ist, sind zwei Shortcuts, von denen
jeder seine Tradition mit `convention:` nennt. Auf einem Host der anderen bindet der Akkord nichts, und die Taste
geht weiter zu dem, was sie sonst nehmen würde, also nimmt Alt+C, ein Akkord unter Windows, nie das ç, das ein Mac
damit schreibt:

```csharp
Shortcut(
    Shortcut(form, new KeyChord("f", KeyModifiers.Alt | KeyModifiers.Command), Replace, convention: KeyboardConvention.Apple),
    new KeyChord("h", KeyModifiers.Command), Replace, convention: KeyboardConvention.Standard)
```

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

Auf Photon ist die Fehlerhaftigkeit auch der Zustand des Felds: AppKit liest sie als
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
zeichnet das lokalisierte Wort des SDK, wenn es keinen hat. Ein `FileUpload` nimmt `title:`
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

`TimePicker` nimmt `title:`, über dem Picker gezeichnet wie der Titel eines Feldes, und `semanticLabel:`, das nie
gezeichnet wird. `DateTimePicker` nimmt `dateTitle:` und `timeTitle:`, über jeder Hälfte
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
der Kultur.

### Auf einem Telefon steigt der Kalender einer Datumsauswahl in einem Sheet auf

*Seit **0.2.0-preview.75***  <!-- eq:since 0.2.0-preview.75 symbol="SheetOpener" src="src/eQuantic.UI.Components" -->

In einem Fenster, das schmaler als 600 dp ist, dem eines Telefons, öffnet ein `DatePicker` seinen Kalender in einem
`BottomSheet`, das vom unteren Rand aufsteigt, wo der Daumen es erreicht. Ab einem mittleren Fenster öffnet er sich im
Panel unter dem Feld. Das SDK entscheidet nach der Größenklasse des Fensters, im Web und auf Photon, und die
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
das SDK trägt keine eigenen "Checked"/"On"-Zeichenketten.

### Ein Slider sagt, was er hält

*Seit **0.2.0-preview.55***  <!-- eq:since 0.2.0-preview.55 symbol="record struct AdjustableValue" src="src/eQuantic.UI.Primitives" -->

Ein `Slider` nennt seinen WERT, nicht nur seinen Namen: `aria-valuenow`, `aria-valuemin` und
`aria-valuemax` im Web und den Wert des semantischen Knotens auf Photon, sodass VoiceOver und
TalkBack dieselbe Zeichenkette ankündigen. ARIA verlangt, dass `role="slider"` `aria-valuenow`
trägt. Wenn die Zahl nicht das ist, was ein Mensch sagen würde, sagt `valueText` es in Worten, und
ein Reader kündigt diese Worte ANSTELLE der Zahl an:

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

Ein Titel, der nichts sagt, ist auf keinem Ziel eine Überschrift: ein leerer, einer aus Leerzeichen oder einer, der nur
aus Bedienelementen besteht, etwa ein Kontowechsler. Setzen Sie einen solchen Titel in eine `Group` mit einem `Label`,
dann ist das Label die Überschrift, und die Bedienelemente bleiben eigene Halte danach. Ein Text mit einem Link darin
benennt die Überschrift mit all seinen Wörtern, und der Link bleibt ein eigener Halt danach.
*Seit 0.3.0-preview.3*.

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

#### Ein Titel, der nur seinen Container benennt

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
keinen annimmt, liest niemand. Auf Photon ist sein Halt ein Bild in den Grenzen des Teils. Umschließen Sie kein
Steuerelement damit: Ein Steuerelement darin bekäme weiterhin einen
Druck und einen Tab, ohne dass ein Leser jemandem sagen könnte, dass es da ist. In einem `MergeSemantics` ist der Teil
eines der Wörter, die der Merge verbindet.

#### Unter den Wörtern, die benennen

*Seit **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="? a part its author named gives that name among the words that name, a rule rather than a symbol" -->

Ein Steuerelement ohne eigenes `Label` wird nach dem benannt, was es enthält, und ein `LabelPart` und ein
`DescriptionPart` benennen und beschreiben mit den Wörtern, die sie enthalten. Unter diesen Wörtern gibt ein Teil, den
sein Autor benannt hat, diesen Namen und nichts von dem, was er enthält, im Web wie auf Photon, so wie ein Browser das
`aria-label` eines Kindes oder das `alt` eines Bildes nimmt: ein `Semantics` mit einer Beschriftung, und ein `Icon`, ein
`Image`, ein `Vector` oder ein `Drawing` mit einer. Eine Schaltfläche, die `Icon(Icons.Close, label: "Close")` enthält,
heißt „Close", und ein Dialog, dessen `LabelPart` `Semantics(Text("x"), "Rename")` enthält, heißt „Rename". Was ein
Leser übergeht, in einem `ExcludeSemantics`, gibt nichts.

### Eine Navigation sagt, WO SIE SIND

*Seit **0.2.0-preview.31***  <!-- eq:since 0.2.0-preview.31 symbol="class DestinationSemanticsTests" src="tests/eQuantic.UI.Web.Tests" -->

Als Pille und Farbton gezeichnet, ist das aktive Ziel für einen Screenreader überhaupt nichts: Eine
Leiste würde ihre drei Ziele identisch ankündigen, "Activity, button", "Search, button", "Profile,
button". Es ist das eine Stück Zustand, für dessen Tragen eine Navigation existiert, und keine der
drei anderen Schreibweisen des Vokabulars kann es sagen: Ein Ziel ist nicht GEDRÜCKT
(es schaltet nicht um), nicht ANGEHAKT (es wird nichts gewählt) und nicht AUSGEWÄHLT (ein Tab
wechselt ein Panel; ein Ziel wechselt, wo Sie SIND).

Also hat das Vokabular `PressableRole.Destination`, und `Link.Current` daneben für das eigene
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
die [Lokalisierungsspur](Localization-de) je Kultur füllt. Der Satz enthält keine
Umschaltankündigungen ("Checked", "On"): Der Zustand einer Checkbox ist `aria-checked`, und die
Plattform kündigt den Zustand in der Sprache des Nutzers an, was kein resx von uns erreichen
könnte.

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

Umfang: die eigene „Menü anzeigen“-Aktion eines Screenreaders wird noch nicht angeboten.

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

### Den Zeiger während eines Ziehens festhalten

*Seit **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="public bool HoldsPointer" src="src/eQuantic.UI.Primitives" -->

Jedes `PointerEvent` trägt außerdem sein `Delta`, Flutters `delta`: wie weit sich der Zeiger seit seinem vorigen
Ereignis bewegt hat, in dp. Es ist null bei einem Drücken, einem Loslassen, einem Abbruch und einem Scrollen.

Eine Ansicht, die orbitiert, oder ein seitlich gezogener Wert soll weiterlaufen, wenn der Cursor den Bildschirmrand
erreichen würde. Mit `holdsPointer: true` hält ein Mausdruck auf dem Listener den Zeiger fest, sobald er
`Touch.PressCancelSlop` überschreitet, bis der Druck endet. Solange der Zeiger festgehalten wird:

- verschwindet der Cursor;
- kommen die Bewegungen über den Rand hinaus weiter;
- ist jede `Position` dort, wo der Zeiger wäre, hätte der Bildschirm keinen Rand.

Endet das Festhalten, erscheint der Cursor wieder dort, wo es begann. Ein Klick wird nie festgehalten, ein Finger oder
ein Stift auch nicht.

```csharp
Listener(
    viewport,
    onPointerDown: _ => _orbitAtDown = _orbit,
    onPointerMove: e => SetState(() => _orbit += e.Delta.X * 0.4f),
    onPointerCancel: _ => SetState(() => _orbit = _orbitAtDown),
    behavior: HitTestBehavior.Opaque,
    holdsPointer: true)
```

Escape beendet das Festhalten als Abbruch. Jeder Listener, der dem Druck folgte, hört `onPointerCancel` und nichts
weiter davon, sodass ein Orbit dorthin zurückkehrt, wo er war, wie in Blender. Nimmt das System den Zeiger weg (das
Fenster verliert ihn), endet das Festhalten ebenso.

Jedes Ziel hält den Zeiger auf seine Weise fest:

- der Browser über seine Zeigersperre (Pointer Lock);
- Windows, indem es den versteckten Cursor in der Fenstermitte parkt und ihn nach jeder Bewegung dorthin zurückholt;
- macOS, indem es den Cursor von der Maus löst.

Ein Browser, der die Sperre verweigert, lässt das Ziehen ungehalten, mit seinen Deltas: ein Frame ohne Erlaubnis, sie
anzufordern, oder eine Anfrage direkt nachdem die Person eine verlassen hat. Ein Telefon lässt es ebenfalls ungehalten.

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
ihn weiterhin drückt. Einen Bildschirm ohne Detektor berührt nichts davon.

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

### Ein Link nimmt auch teil

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="? the tap of a link became a press of the arena, which is a behaviour and has no name" -->

Das Antippen eines `Link` und eines Textlaufs, der verlinkt, konkurriert in der Arena wie das Drücken eines Buttons.
Ein Antippen eines Links in einem Detektor folgt ihm weiterhin, und eine Geste, die gewinnt, folgt nichts, wo immer der
Zeiger losgelassen wird. Ein Steuerelement im Link behält sein eigenes Antippen, und ein deaktiviertes lässt es nicht
bis zum Link.

## Fokus: eine Komponente hält die Tastatur

*Seit **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class FocusNode" src="src/eQuantic.UI.Primitives" -->

Der Tastaturfokus ist ein Objekt, das die Komponente hält, mit den Namen von Flutter. Ein `FocusNode` lebt in einem
Feld, wie ein Controller, und überdauert jeden Neuaufbau. Einem `Focus` um ein beliebiges Kind übergeben, steht er für
den Fokus dieses Kinds im Web und auf Photon:

- `RequestFocus()` gibt die Tastatur an den ersten Halt des Kinds, und `Unfocus()` nimmt sie weg.
- `NextFocus()` und `PreviousFocus()` bewegen sie zu dem Halt, den Tab und Umschalt+Tab von dort aus erreichen würden,
  wo sie ist.
- `HasFocus` ist wahr, solange irgendein Halt unter dem `Focus` die Tastatur hat, und `HasPrimaryFocus`, solange ein
  Halt des Knotens selbst sie hat (die Halte, die kein innerer `Focus` besitzt).
- `Changed` wird ausgelöst, sobald sich eine der beiden Antworten ändert, und das `onFocusChange` des `Focus` wird mit
  `HasFocus` aufgerufen, von außen nach innen, was auch immer die Tastatur bewegt hat: Tab, ein Drücken, eine
  Anforderung, der Browser oder das Steuerelement, das den Baum verlässt.

```csharp
public sealed class FileSearch : StatefulComponent
{
    private readonly FocusNode _query = new();
    private readonly FocusNode _firstResult = new();
    private readonly FocusScopeNode _results = new();
    private string _text = "";
    private string _status = "";

    public override VisualNode Build(ComponentContext context) =>
        Column(gap: Space.S3, children:
        [
            Focus(focusNode: _query, child: TextInput(_text, value => SetState(() => _text = value), title: "Search")),
            Button("Show results", onPressed: () => _firstResult.RequestFocus()),
            FocusScope(node: _results, traversalEdgeBehavior: TraversalEdgeBehavior.ParentScope,
                child: Column(children:
                [
                    Focus(focusNode: _firstResult,
                        onFocusChange: hasFocus => SetState(() => _status = hasFocus ? "README.md" : ""),
                        child: Button("README.md", Variant.Ghost)),
                    Button("LICENSE", Variant.Ghost),
                ])),
            Text(_status),
        ]);
}
```
- **Eine Anforderung wartet auf das Schreiben.** `RequestFocus()` wirkt nach dem nächsten Schreiben des Baums, also
  ist ein Steuerelement, das dieselbe Zustandsänderung entfernt, weg, bevor sich die Tastatur bewegt: ein
  Umbenennungsfeld, das Enter schließt, und die Liste nimmt die Tastatur zurück. Von zwei Anforderungen vor einem
  Schreiben gewinnt die spätere, und eine Anforderung, die gestellt wird, bevor ein `Focus` den Knoten gezeigt hat,
  wird erfüllt, sobald einer ihn zum ersten Mal zeigt. Eine Anforderung scrollt nichts, wie die von Flutter: der Halt
  bekommt die Tastatur dort, wo er ist, und ein Textfeld bringt seinen Cursor in Sicht; Tab, `NextFocus()` und
  `PreviousFocus()` bringen den Halt, den sie erreichen, in Sicht. `Unfocus()` vor dem Schreiben bricht die
  Anforderung des Knotens selbst ab.
- **Die Einstellungen.** `Focus(canRequestFocus: false)` hält sein Kind aus Tab und aus jeder Anforderung heraus.
  `Focus(skipTraversal: true)` hält es nur aus Tab heraus: `RequestFocus()` erreicht es weiterhin. `autofocus: true`
  fordert die Tastatur einmal an, wenn die Position zum ersten Mal aufgebaut wird, und nicht, wenn ihr Bereich die
  Tastatur schon hat. Von mehreren, die zusammen aufgebaut werden, bekommt sie die erste in der Reihenfolge des Baums.
  Eine Einstellung mit Wert wird bei jedem Aufbau auf den Knoten geschrieben; bleibt sie null, gilt der Wert des
  Knotens selbst.
- **Ein `Focus` um kein Steuerelement** macht sein Kind zu einem eigenen Halt, den Tab erreicht und für den ein
  `FocusScoped`-Shortcut darin antwortet: ein Panel, das Entf annimmt. Ein `Focus` um mehrere Steuerelemente ist eine
  Gruppe, und ihre Anforderung landet auf ihrem ersten Steuerelement. Ein deaktiviertes Steuerelement zählt weiterhin
  als eines: Ein `Focus` um ein deaktiviertes Feld ist kein Halt, und Tab geht an beiden vorbei. Ein Knoten, der die
  Tastatur nicht nehmen darf, macht keinen Halt, und ein Klick fokussiert ihn nicht.

### Der Fokus eines Feldes ist ein Knoten

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="FocusNode FocusNode { get; }" src="src/eQuantic.UI.Primitives" -->

Auch das, worin eine Person tippt, bekommt seinen Fokus von einem `FocusNode`. `TextInput`, `FormInput`, `NumberInput`,
`MoneyInput`, `DatePicker`, `DateTimePicker` und `SearchField` nehmen `focusNode:` und `autofocus:`, ein `TextEntry` bekommt
seinen von dem `Focus` um ihn herum, und ein Code-Editor und ein Tabellenblatt halten einen
([Code-Editor](CodeEditor-de#der-fokus-des-editors-ist-ein-knoten), [Spreadsheet](ListsAndData-de#spreadsheet-das-editierbare-gitter)).
Ein `Focus` um ein Feld hört, wann es die Tastatur nimmt und wann es sie abgibt:

```csharp
public sealed class SignIn : StatefulComponent
{
    private readonly FocusNode _email = new();
    private string _address = "";
    private string _problem = "";

    public override VisualNode Build(ComponentContext context) =>
        Column(gap: Space.S3, children:
        [
            Focus(onFocusChange: hasFocus => { if (!hasFocus) Check(); },
                child: TextInput(_address, value => SetState(() => _address = value), "Email", focusNode: _email, autofocus: true)),
            Text(_problem),
            Button("Sign in", onPressed: Submit),
        ]);

    private void Submit()
    {
        Check();
        if (_problem != "") _email.RequestFocus();
    }

    private void Check() => SetState(() => _problem = _address.Contains('@') ? "" : "An email address has an @ in it.");
}
```

- **Ein Autofokus unterbricht nie das Tippen.** Ein Steuerelement, das mit `autofocus: true` erscheint, nimmt die Tastatur einem
  Button ab und lässt sie einem Feld, einem Code-Editor oder einem Tabellenblatt seines Bereichs, das sie hat. Eine App, die ein
  Feld zeigt, während die Person in einem anderen tippt, und die Tastatur dort haben will, ruft `RequestFocus()` des Feldes auf.
- **Der Cursor.** Tab in ein einzeiliges Feld wählt seinen Text aus, und ein Feld, das die Tastatur zum ersten Mal durch eine
  Anforderung oder einen Autofokus bekommt, hat den Cursor am Ende des Textes. Ein Feld, das beim Fokus auswählt, tut es in
  beiden Fällen.
- **Ein deaktiviertes Feld** kann die Tastatur nicht bekommen, und eines in `Focus(canRequestFocus: false)` auch nicht.
- **Solange ein anderes Fenster die Tastatur hat**, hat kein Knoten den Fokus: `HasFocus` ist falsch und `onFocusChange` hört es,
  und der Knoten hat ihn wieder, wenn das Fenster ihn wieder hat. Eine Telefon-App behält ihn, wie die von Flutter.

### Ein Durchlauf und seine Ränder

Tab, Umschalt+Tab, `NextFocus()` und `PreviousFocus()` bewegen die Tastatur nach einer Regel, einmal geschrieben und
von beiden Zielen ausgeführt: die Halte des innersten `FocusScope` um den fokussierten, in der Reihenfolge des Ziels
(die Zeichenreihenfolge von Photon, die Dokumentreihenfolge im Web). Nach dem letzten Halt eines Bereichs, oder vor dem
ersten, entscheidet sein `TraversalEdgeBehavior`:

- `ClosedLoop`, der Standard eines `FocusScope`, läuft innerhalb des Bereichs im Kreis.
- `ParentScope` geht im umgebenden Bereich weiter, ab der Stelle des Bereichs: Tab auf dem letzten Ergebnis erreicht,
  was nach den Ergebnissen kommt.
- `Stop` lässt die Tastatur, wo sie ist.

Ein `FocusScopeNode` hält das `TraversalEdgeBehavior` des Bereichs und sein `FocusedChild`; `RequestFocus()` darauf
fokussiert dieses Kind, oder den ersten Halt des Bereichs. Ein Bereich ohne Knoten bekommt einen, an seiner Stelle
aufbewahrt. Eine offene, modale Ebene (`Dialog`, `Drawer`, `BottomSheet`) ist ein geschlossener Bereich desselben
Durchlaufs, und so bleibt die Tastatur in ihr.

Der Rand der Wurzel gehört jedem Ziel selbst:

- **Auf Photon** läuft der Durchlauf im Kreis: Tab auf dem letzten Steuerelement des Fensters erreicht das erste.
- **Im Web** verlässt er die Seite: nach dem letzten Steuerelement bringt das Tab des Browsers selbst die Tastatur aus
  der Seite hinaus, wie auf jeder Seite. Ein Tab, das das fokussierte Steuerelement verbraucht, das Einrücken eines
  Code-Editors, bewegt nichts.
- **Im Web ist das erste Tab das des Browsers.** Ist nichts fokussiert und kein Dialog offen, geht Tab von dort aus,
  wo die Person ist (ein Klick in den Text der Seite, ein Link zu einem Abschnitt, die Rückkehr aus der Adressleiste),
  in der Reihenfolge der Seite, und überspringt die Steuerelemente, die der Durchlauf überspringt. Von dort an führt
  der Durchlauf, wie überall sonst.
- **Inhalt, der nicht dem SDK gehört**, bleibt im Web erreichbar, in der Reihenfolge des Browser-eigenen Tab: das rohe
  `input` oder der rohe Link eines `HtmlElement`, ein `iframe`, dessen Dokument das Tab des Browsers durchläuft, bevor
  es zurückkommt, und ein natives `select`.

### Bewegung nach Richtung

*Seit **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="bool FocusInDirection" src="src/eQuantic.UI.Primitives" -->

`FocusInDirection(TraversalDirection)` bringt die Tastatur zum nächsten Halt über, rechts von, unter oder links von dem,
der sie hat, unter den Halten seines Bereichs, nach dem nächsten Schreiben, wie es `NextFocus()` tut. Die Entscheidung
trifft auf beiden Zielen der eine Manager, ausgehend davon, wo jeder Halt gezeichnet ist, wie Flutters
Richtungsrichtlinie sie trifft:

- ein Halt zählt, wenn sein Mittelpunkt in dieser Richtung jenseits der Kante des fokussierten Halts liegt;
- die Halte in der Spalte des fokussierten (nach oben oder unten) oder in seiner Zeile (nach links oder rechts)
  gewinnen, der nächste zuerst;
- gibt es dort keinen, gewinnt der Halt, dessen nähere Kante quer zur Bewegung am nächsten liegt.

Nach unten von der 7 eines Ziffernblocks erreicht man die breite 0 darunter, was die Reihenfolge von Tab nie täte. Nach
oben direkt nach unten geht denselben Weg zurück, zur Taste, die die Bewegung nach unten verlassen hat, solange die
Tastatur dort bleibt, wo diese sie hingesetzt hat: ein Klick oder ein Tab dazwischen beginnt den Verlauf neu. Ist nichts
fokussiert, erhält der erste Halt in dieser Richtung die Tastatur, nach unten der oberste.

Nichts belegt die Pfeiltasten standardmäßig. Auf jedem Ziel gehören sie bereits dem, was die Tastatur hat (den Zeilen
einer Liste, einem Schieberegler, dem Cursor eines Felds), und im Web dem Scrollen der Seite. Eine Komponente belegt sie
dort, wo ihr Layout zwei Dimensionen hat:

```csharp
public sealed class Keypad : StatefulComponent
{
    private static readonly string[] Names = ["1", "2", "3", "4", "5", "6", "7", "8", "9", "0"];
    private readonly FocusNode[] _keys = [.. Names.Select(_ => new FocusNode())];
    private string _typed = "";

    public override VisualNode Build(ComponentContext context)
    {
        VisualNode keypad = Column(gap: Space.S2, children:
        [
            Row(gap: Space.S2, children: [KeyCap(0), KeyCap(1), KeyCap(2)]),
            Row(gap: Space.S2, children: [KeyCap(3), KeyCap(4), KeyCap(5)]),
            Row(gap: Space.S2, children: [KeyCap(6), KeyCap(7), KeyCap(8)]),
            KeyCap(9),
        ]);
        keypad = Shortcut(keypad, KeyChord.ArrowUp, () => Move(TraversalDirection.Up), focusScoped: true);
        keypad = Shortcut(keypad, KeyChord.ArrowRight, () => Move(TraversalDirection.Right), focusScoped: true);
        keypad = Shortcut(keypad, KeyChord.ArrowDown, () => Move(TraversalDirection.Down), focusScoped: true);
        keypad = Shortcut(keypad, KeyChord.ArrowLeft, () => Move(TraversalDirection.Left), focusScoped: true);
        return Column(gap: Space.S3, children:
        [
            FocusScope(keypad, traversalEdgeBehavior: TraversalEdgeBehavior.ParentScope),
            Text(_typed),
        ]);
    }

    private VisualNode KeyCap(int key) =>
        Focus(focusNode: _keys[key],
            child: Button(Names[key], Variant.Secondary, onPressed: () => SetState(() => _typed += Names[key])));

    private void Move(TraversalDirection direction)
    {
        foreach (var key in _keys)
        {
            if (!key.HasPrimaryFocus) continue;
            key.FocusInDirection(direction);
            return;
        }
    }
}
```

Der Bereich des Ziffernblocks gibt für Tab `ParentScope` an, also geht Tab nach der letzten Taste weiter. Der Standard
eines `FocusScope` lässt Tab innerhalb im Kreis laufen, wie es ein Dialog braucht, und hielte die Tastatur im
Ziffernblock fest.

Liegt kein Halt des Bereichs in dieser Richtung, entscheidet sein `DirectionalTraversalEdgeBehavior`:

- `Stop`, der Standard, wie bei Flutter, lässt die Tastatur, wo sie ist, und `FocusInDirection` antwortet false.
- `ClosedLoop` erreicht den entferntesten Halt in der anderen Richtung.
- `ParentScope` geht unter den Halten des umgebenden Bereichs weiter, wobei die Seite der Bereich um einen äußersten
  ist.

`FocusScope(directionalTraversalEdgeBehavior: …)` legt es fest, wie `traversalEdgeBehavior` das von Tab festlegt. Eine
modale Ebene hält die Bewegung in sich. Der Bildschirm `/focus` des Dashboards hat einen Ziffernblock, dessen
Pfeiltasten die Tastatur nach Richtung bewegen.
