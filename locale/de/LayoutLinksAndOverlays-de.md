# Layout, Links und Overlays

> 🌐 Diese Seite auf: [English](LayoutLinksAndOverlays) · [Português](LayoutLinksAndOverlays-pt-BR) · [Español](LayoutLinksAndOverlays-es) · [Français](LayoutLinksAndOverlays-fr) · **Deutsch**

Ein Badge über eine Ecke legen, ein Raster, das eine Spur so oft wiederholt, wie sie passt, wissen,
wann etwas auf dem Bildschirm ist, wohin ein Link den Leser führt, Overlays und Zustände, die
gezeigt werden, ohne dass etwas sie öffnet, und eine Seite, die in eine Seite eingebettet ist. Der
Katalog der Komponenten steht unter [Komponenten](Components-de).

## Ein Abzeichen in der Ecke, und der Kontrakt, der `Positioned` ist

`Positioned` ist ein Kontrakt mit dem ELTERNTEIL: wie ein Flex-Gewicht bedeutet es sonst nirgends
etwas. Es muss Kind eines `Stack` sein, direkt oder als das, was das `Build` einer Komponente zurückgibt.

Beide Realisierer lösen durch die Komponente auf, also funktioniert das hier:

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

### Eine flexible Spalte mit einer Mindestbreite

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="Flex(float weight = 1, float min = 0)" src="src/eQuantic.UI.Primitives" -->

`GridTrack.Flex(weight, min)` teilt sich, was die anderen Spalten lassen, und ist nie schmaler als `min`. Eine Spalte, deren
Anteil kleiner ist, nimmt ihr Minimum, und die anderen flexiblen teilen sich, was dann übrig bleibt, im Web und auf Photon
gleich:

```csharp
Grid([GridTrack.Fixed(240), GridTrack.Flex(1, min: 320)], gap: 16, width: SizeValue.Fill, children: [menu, page])
```

Ohne Minimum schrumpft eine flexible Spalte bis auf nichts. Wo die Minima nicht passen, laufen die Spalten über den Rand des
Gitters hinaus, stellen Sie ein solches Gitter also in ein `ScrollView`. Eine `DataTable` tut das für Sie.

### Ein Raster aus vielen Kacheln oder mit einer Höchstbreite der Kachel

*Seit **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class SliverGrid" src="src/eQuantic.UI.Components" -->

`AutoFill` bleibt das Minimum, das ein `Grid` nimmt, und ein `Grid` baut jede Kachel, die es hält. Für ein Raster aus vielen Kacheln oder eines, dessen Kacheln nicht breiter als ein Maximum sein dürfen, wie es Flutters `SliverGridDelegateWithMaxCrossAxisExtent` hat, nehmen Sie den Sliver: Ein `SliverGrid` in einem `CustomScrollView` zählt seine Spalten aus einer maximalen Breite und baut nur die Zeilen im Blick ([Listen und Daten](ListsAndData-de#slivergrid-ein-raster-das-nur-die-zeilen-im-blick-baut)).

## Wissen, wann etwas auf dem Bildschirm ist

*Seit **0.2.0-preview.20***  <!-- eq:since 0.2.0-preview.20 symbol="class InView" src="src/eQuantic.UI.Primitives" -->

```csharp
InView(Heading(section.Title), visible => SetState(() => _active = visible ? section.Id : _active))
```

Die Frage, die ein Inhaltsverzeichnis wirklich stellt, ist *welche Überschrift die Leserin ansieht*,
und ohne dies ist die einzige Art, sie zu beantworten, die Scrollposition der Seite, die auf einer
`ScrollView` lebt, der Artikel müsste also in eine gehüllt werden. Das ändert das Scrollmodell der ganzen Seite:
Der klebende Header klebt nicht mehr am Fenster, die eigene Scroll-Wiederherstellung des Browsers
funktioniert nicht mehr, und die Adressleiste versteckt sich auf einem Telefon nicht mehr.

Ein roher Versatz würde auch nicht viel helfen. Er ist eine Zahl in den Koordinaten der Seite, und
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

Im Web sorgen zwei Dinge dafür, dass irgendetwas davon überhaupt etwas meldet:

- **Der Marker gehört auf das KIND**, nie auf die layout-durchlässige Hülle. `display: contents`
  erzeugt keine Box, also beobachtet ein auf die Hülle gerichteter Observer ein 0×0-Rechteck am
  Ursprung. Er meldet treu, über einen Ort, an dem die Überschrift nie ist.
- **Die Observer hängen sich an, nachdem der Durchgang GESCHRIEBEN wurde.** Ein Durchgang erzeugt
  einen Baum; der Render-Manager schreibt ihn, sobald der Durchgang zurückkehrt. Innerhalb des
  Durchgangs existieren die Elemente noch nicht: Dort angehängte Observer fänden keine, und eine
  frisch hydrierte Seite trüge jeden markierten Knoten ohne Observer bis zu einem späteren
  Neurendern, was auf einer Seite, auf der sich sonst nie etwas ändert, nie ist.

## Wissen, wie groß etwas angeordnet wurde

*Seit **0.3.0-preview.4***  <!-- eq:since 0.3.0-preview.4 symbol="class Measured" src="src/eQuantic.UI.Primitives" -->

Eine Komponente baut, bevor irgendetwas angeordnet ist, also ist die Höhe eines umbrochenen Absatzes oder eines Formulars eine Zahl, die sie erfinden müsste. `Measured(child, onChanged)` sagt sie ihr: die `Size`, in der das Kind angeordnet wurde, sobald sie bekannt ist und erneut bei jeder Änderung seiner Breite oder Höhe.

```csharp
Column(gap: Space.S2, children:
[
    Text(_long ? "A long read" : "A short read", TypeRole.Label),
    Measured(Text(article.Body), size => SetState(() => _long = size.Height > 1200)),
])
```

- Die Größe ist die des Layouts, mit Nachkommastellen, und eine Transformation um das Kind ändert sie nicht.
- Nichts wird gemeldet, solange das Kind nicht angeordnet ist: auf einer Seite, die auf dem Server gerendert wird, oder in einem Teil der Seite, der nicht angezeigt wird.
- Layout-transparent: Es nimmt keinen Platz ein und zeichnet nichts.
- Eine Größe kommt nach dem Layout an, das sie erzeugt hat, also erscheint, was der Callback ändert, in einem späteren Frame, und er darf die gemeldete Größe nicht ändern, sonst verlangt jede Meldung eine weitere. Ein Layout, das im selben Frame stimmen muss, ist Sache eines eigenen Layouts.

In einem `CustomScrollView` misst [`SliverToBoxAdapter`](ListsAndData-de#slivertoboxadapter-eine-box-so-hoch-wie-ihr-inhalt) eine Box zwischen den Listen für Sie.

### Das Gelesene halten, während darüber etwas wächst

*Seit **0.3.0-preview.4***  <!-- eq:since 0.3.0-preview.4 symbol="eQuantic.UI.Primitives.ScrollView.OffsetCorrection.get -> float?" src="src/eQuantic.UI.Primitives" -->

Ein Chat, der ältere Nachrichten über den sichtbaren lädt, darf diese nicht nach unten schieben. `ScrollView` nimmt `offsetCorrection`, um wie viel der Inhalt darüber bisher gewachsen ist, als laufende Summe: Die Ansicht verschiebt ihren Versatz um jede Änderung dieser Summe, einmal, in dem Frame, der die Änderung zeichnet. Der erste Wert, den sie erhält, verschiebt nichts, beginnen Sie also bei 0, und ein laufendes Scrollen geht zum selben Inhalt weiter.

```csharp
// Ältere Nachrichten kommen darüber an: Der Versatz ändert sich um ihre Höhe, und was gelesen wird, bleibt, wo es ist.
ScrollView(
    Column(children:
    [
        Measured(Column(children: [.. older.Select(Bubble)]), size => SetState(() => _above = size.Height)),
        Column(children: [.. recent.Select(Bubble)]),
    ]),
    height: SizeValue.Fill,
    offsetCorrection: _above)
```

## Wo ein Link die Leserin zurücklässt

*Seit **0.2.0-preview.23***  <!-- eq:since 0.2.0-preview.23 symbol="bool KeepsPosition" src="src/eQuantic.UI.Primitives" -->

```csharp
Link("/docs/Storage", Text("Storage"), keepsPosition: true)
```

Eine Navigation beginnt die neue Seite oben, was für einen Link richtig ist, der Sie woandershin
bringt, und falsch für einen, der ein Panel neben einer Liste tauscht, in der Sie halb unten waren.
Eine Dokumentations-Seitenleiste ist der Fall, der ihm den Namen gibt: Die Shell wird bewahrt, und
nur ein paar hundert Knoten werden geflickt, und dann springt alles nach oben, was sich für die
Person, die hinsieht, genau so liest, als hätte die Seite neu geladen.

Chrome, das sein EIGENES Scrollen behält, hat das Problem nicht und braucht dies nicht. Es ist für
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

## Ein offenes Panel steht, wo Platz ist

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class PanelPlacement" src="src/eQuantic.UI.Primitives" -->

Ein Menü, die Liste eines Selects, ein Popover, das Panel eines Pickers, eine Vorschlagsliste und ein Hinweis öffnen neben
dem Bedienelement, zu dem sie gehören, und das SDK stellt jedes dorthin, wo das Fenster Platz dafür hat, im Browser und
auf Photon. Es gibt nichts zu deklarieren:

- Es öffnet auf der Seite, die sein `placement` nennt, wenn es dort passt, und auf der anderen Seite des Bedienelements,
  wenn es nur dort passt. Eine Liste unter einem Feld nahe am unteren Fensterrand öffnet über dem Feld.
- Passt es auf keine der beiden Seiten, nimmt es die mit mehr Platz und ist so hoch wie dieser Platz. Es behält Rahmen
  und Ecken und scrollt seinen Inhalt. Die letzte Option ist also immer erreichbar, und das Bedienelement bleibt zu
  sehen.
- Ein offenes Menü oder eine offene Liste zeigt die Option, auf der die Tastatur steht, beim Öffnen und mit jeder
  Pfeiltaste.
- Nichts von der Seite schneidet oder verdeckt es: in einer scrollenden Zeile, in einer Zelle, in einer Box mit `Clip` oder
  neben einer erhöhten Box geöffnet, wird es ganz über der Seite gezeichnet.
- Es folgt seinem Bedienelement, wenn die Seite scrollt, geht mit ihm, wenn das Bedienelement aus der Sicht scrollt, und
  bleibt 8 dp von den Fensterrändern entfernt.

`placement` ist also die Seite, die ein Panel nimmt, wenn auf beiden Platz ist. Eine Liste, die niedriger als ihr Platz
sein soll, sagt das in ihrer eigenen Box, mit `MaxHeight`.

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
beobachtet, nicht etwas, das ein Baum nennt. Ohne diesen Knoten könnten eine
Dokumentationsgalerie, eine Design-Durchsicht und eine Suite visueller Regression immer nur den
Ruhezustand eines Controls zeigen, und die drei Zustände, die eine Leserin am meisten vergleichen
will, wären die drei, die keine Seite zeichnen kann.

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

*Seit **0.2.0-preview.67***  <!-- eq:since 0.2.0-preview.67 symbol="Payment = 16" src="src/eQuantic.UI.Primitives" -->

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
{ "Eq": { "FrameHost": { "AllowedOrigins": [ "https://backoffice.example.com" ] } } }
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
