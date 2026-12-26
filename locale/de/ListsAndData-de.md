# Listen und Daten

> 🌐 Diese Seite auf: [English](ListsAndData) · [Português](ListsAndData-pt-BR) · [Español](ListsAndData-es) · [Français](ListsAndData-fr) · **Deutsch**

Die Komponenten, die viele Elemente halten: eine Liste, die ihre Zeilen wiederverwendet, eine
Scroll-Ansicht aus Listen, ein Baum, das bearbeitbare Tabellenblatt, Listen, die ein Zeiger ordnet,
Blöcke, die dort landen, wo sie abgelegt werden, und eine Tabelle, deren Spalten eine Person ordnet
und in der Breite anpasst. Der Katalog der Komponenten steht unter [Komponenten](Components-de).

## ListView: die recycelnde Liste

Eine Liste, die nur die Reihen BAUT, die Sie sehen können: Geben Sie ihr eine Anzahl, eine feste
Ausdehnung je Element und einen Builder je Index, und sie materialisiert das sichtbare Fenster plus
einen Overscan-Rand. Der Rest der Liste sind zwei Abstandshalter, sodass das Layout (und die
Scrollleiste) die wahre Inhaltshöhe sehen, während zehntausend Reihen kosten, was ein Bildschirm
kostet. Write-once: Dasselbe C# läuft auf Photon und im Web.

```csharp
ListView(count: 10_000, itemExtent: 44, itemBuilder: i => RowFor(i),
    width: SizeValue.Fill,
    height: SizeValue.Fill)   // die Liste ist ein FENSTER, geben Sie ihr eines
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
- Eine `ScrollView`, deren Inhalt nichts enthält, das die Tastatur nimmt, eine Seite Text, ist selbst ein
  Tab-Stopp, damit eine Person ohne Zeiger sie scrollen kann: die Pfeile ihrer Achse bewegen eine Zeile, Page
  Up, Page Down und die Leertaste eine Seite (Shift geht zurück), und Home und End gehen an ihre Enden. Eine,
  die ein Steuerelement enthält, wird über das Steuerelement erreicht und hat keinen eigenen Stopp. Der Stopp
  wird aus dem Baum entschieden, vor dem Layout, wie das Web ihn entscheiden muss, wenn es die Seite schreibt,
  also ist auch eine Ansicht, deren Inhalt passt, ein Stopp, auf beiden Zielen gleich. *Seit 0.3.0-preview.2*.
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
- `SliverContext(Theme)` wird zusammen mit den Constraints an jedes `Layout` und `Build` übergeben, für alle Sliver der Ansicht derselbe: das Theme, in dem die Ansicht baut, von dem die Ausdehnung eines Slivers abhängen darf, wie die Toolbar-Höhe einer Leiste die des Themes ist. Ein Sliver, der einen anderen hält, ruft dessen mit dem Kontext auf, den er erhalten hat, und einer, der mehrere hält, gibt jedem einen eigenen Kontext ([weiter unten](#ein-eigener-sliver-der-mehrere-hält)).
- `SliverGeometry(ScrollExtent, PaintExtent, FirstBuilt, LastBuilt, MaxScrollObstructionExtent, Inner)` ist, was der Sliver antwortet. `MaxScrollObstructionExtent` ist, wie viel vom Anfang des Viewports der Sliver bedeckt hält, so weit die Ansicht auch scrollt (ein angehefteter Header antwortet sein `minExtent`), und die Ansicht addiert es zum `Overlap` der folgenden Sliver. `Inner` sind die Geometrien der Sliver, die eine Gruppe ausgelegt hat. Die letzten drei haben Standardwerte, ein Sliver ohne sie sagt also nichts.

Die Ansicht baut nur neu, wenn sich der gebaute Bereich eines Slivers verschiebt, auch der eines Slivers in einer Gruppe.

`ListView` ist ein `CustomScrollView` aus einer einzigen `SliverList`.

Der Unterschied zu Flutter: Das Protokoll läuft im Build-Durchlauf der Scrollansicht, aus dem Versatz und dem Viewport, die der realisierte Frame meldet, nicht im Layout. Eine Liste, deren Elemente sich selbst messen, wird nicht unterstützt. Eine Box, die sich selbst misst, einzeln zwischen den Listen, ist ein [`SliverToBoxAdapter`](#slivertoboxadapter-eine-box-so-hoch-wie-ihr-inhalt).

### Die Breite, die ein Sliver erhält

*Seit **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="eQuantic.UI.Components.SliverConstraints.CrossAxisExtent.get -> float" src="src/eQuantic.UI.Components" -->

`SliverConstraints` trägt `CrossAxisExtent` als letztes Mitglied: die Breite quer zur Scrollachse, in der die Ansicht Inhalt anordnet, also der Platz im Scroller, ohne die Bildlaufleiste, die Platz einnimmt. Ein Sliver, der andere enthält, reicht ihnen seine weiter, `constraints.CrossAxisExtent`.

## SliverGrid: ein Raster, das nur die Zeilen im Blick baut

*Seit **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class SliverGrid" src="src/eQuantic.UI.Components" -->

`SliverGrid(count, gridDelegate, itemBuilder)` ist ein Raster aus `count` Kacheln einer einzigen Größe in einem `CustomScrollView`, neben anderen Slivern. Es baut nur die Zeilen im Blick und im Cache um sie herum, sodass zehntausend Kacheln die Zeilen kosten, die ein Mensch sehen kann, wo ein `Grid` für jede Kachel, die es erhält, einen Knoten hält. Der Delegate sagt, wie viele Spalten es gibt und wie groß eine Kachel ist. Der Builder erzeugt die Kachel eines Index und wird nur nach den Indizes der Zeilen gefragt, die gebaut werden. Es wird mit `new` geschrieben, wie die anderen Sliver.

```csharp
// A list, then a grid of photos: each builds only what is in view.
CustomScrollView(
    slivers:
    [
        new SliverList(count: recent.Count, itemBuilder: i => RecentRow(recent[i]), itemExtent: 56),
        new SliverGrid(photos.Count,
            new SliverGridDelegateWithMaxCrossAxisExtent(maxCrossAxisExtent: 200, mainAxisSpacing: 8,
                crossAxisSpacing: 8, childAspectRatio: 4f / 3),
            i => PhotoTile(photos[i])),
    ],
    width: SizeValue.Fill,
    height: SizeValue.Fill)
```

Zwei Delegates, so benannt wie die von Flutter, beantworten die Spalten:

| Delegate | Spalten |
|---|---|
| `SliverGridDelegateWithFixedCrossAxisCount(crossAxisCount, …)` | so viele, die sich die Breite teilen |
| `SliverGridDelegateWithMaxCrossAxisExtent(maxCrossAxisExtent, …)` | die wenigsten, bei denen jede Kachel nicht breiter als das Maximum ist, und mindestens eine |

```csharp
// Three columns sharing the width, square tiles, 8 points between them.
new SliverGrid(icons.Count,
    new SliverGridDelegateWithFixedCrossAxisCount(crossAxisCount: 3, mainAxisSpacing: 8, crossAxisSpacing: 8),
    i => IconTile(icons[i]))
```

Beide nehmen nach dem ersten Argument `mainAxisSpacing` und `crossAxisSpacing` (die Punkte zwischen zwei Zeilen und zwischen zwei Spalten, standardmäßig 0), `childAspectRatio` (die Breite einer Kachel über ihrer Höhe, standardmäßig 1) und `mainAxisExtent` (die Höhe einer Kachel, die das Seitenverhältnis schlägt, wenn sie angegeben ist, standardmäßig `null`). Eine Anzahl unter eins, ein Abstand, der negativ oder nicht endlich ist, ein Seitenverhältnis bei oder unter null, eine negative Ausdehnung und ein Maximum bei oder unter null werfen dort eine Ausnahme, wo sie geschrieben stehen, und ein negatives `count` ebenso.

**Die Kachel.** Die Spalten teilen sich, was die Abstände von der Breite übrig lassen. Bei `n` Spalten, `W` Punkten Breite und `s` Punkten zwischen zwei Spalten ist eine Kachel `(W − (n − 1)s) / n` breit und so hoch wie `mainAxisExtent` oder wie ihre Breite über `childAspectRatio`. Der Delegate mit maximaler Ausdehnung nimmt `n = max(1, ceil((W + s) / (M + s)))`, mit `M` als Maximum, die wenigsten Spalten, deren Kachel nicht breiter als `M` ist: Über 630 Punkte, mit einem Maximum von 200 und 10 Punkten zwischen zwei Spalten, zeichnet er vier Spalten zu 150. Jede Kachel hat genau diese Größe, was auch immer der Builder liefert.

**Das Fenster.** Ein Fenster besteht aus ganzen Zeilen, von der ersten Kachel der ersten Zeile in Reichweite bis zur letzten der letzten, sodass ein Scrollen nie eine Kachel in eine andere Spalte verschiebt. Die Scrollausdehnung des Rasters ist die aller Zeilen, die Bildlaufleiste misst also das ganze Raster, und die Ansicht baut nur neu, wenn sich die Zeilen ändern, die sie baut.

**Die Breite.** Spalten zu zählen braucht die Breite, in der die Ansicht sie anordnet, `SliverConstraints.CrossAxisExtent`. Die Ansicht meldet die Größe ihres Viewports, sobald sie bekannt ist, und bis dahin ist die Ausdehnung die feste `Width` der Ansicht, sonst 800 Punkte: Das erste Fenster wird dagegen gebaut, auch auf einer Seite, die ausgeliefert wurde, bevor der Browser etwas gemessen hat, und der Client korrigiert die Anzahl in seinem ersten Frame.

**Ein eigener Delegate.** Leiten Sie von `SliverGridDelegate` ab und antworten Sie mit einem `SliverGridLayout` aus den Constraints und dem Kontext. Er wird bei jedem Layout des Rasters gefragt und läuft auf jedem Ziel wie die beiden oben. Ein Layout ohne Spalte oder mit einem Schritt kürzer als die Kachel wird mit der Antwort des Delegates abgelehnt, also zählen Sie mindestens eine Spalte, so schmal die Ansicht auch ist:

```csharp
// A delegate of its own: two columns on a narrow view, four on a wide one.
public sealed class ByBreakpoint : SliverGridDelegate
{
    public override SliverGridLayout GetLayout(SliverConstraints constraints, SliverContext context)
    {
        var columns = constraints.CrossAxisExtent < 600 ? 2 : 4;
        var tile = Math.Max(0, constraints.CrossAxisExtent - 8 * (columns - 1)) / columns;
        return new SliverGridLayout(columns, MainAxisStride: tile + 8, CrossAxisStride: tile + 8,
            ChildMainAxisExtent: tile, ChildCrossAxisExtent: tile);
    }
}
```

**Von rechts nach links.** Das Web beginnt eine Zeile am Leseanfang. Photon zeichnet jede Zeile von links, wie sein gesamtes Layout bis [#197](https://github.com/eQuantic/equantic-ui/issues/197).

Die Unterschiede zu Flutter. Der Delegate mit maximaler Ausdehnung zählt `ceil((W + s) / (M + s))` Spalten, wo Flutter 3.50.3 `ceil(W / (M + s))` zählt und nichts begrenzt: Im letzten Abstand unter jedem Vielfachen von `M + s`, das Vielfache eingeschlossen, zeichnet Flutter Kacheln, die breiter sind als das Maximum, das sein Name nennt, und im 630-Punkte-Fall oben drei Spalten zu 203,33. Ohne Abstand sind die beiden Zählungen eins. Und wie bei jedem Sliver wird das Fenster im Build-Durchlauf der Scrollansicht gefunden, nicht im Layout.

## SliverToBoxAdapter: eine Box so hoch wie ihr Inhalt

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class SliverToBoxAdapter" src="src/eQuantic.UI.Components" -->

`SliverToBoxAdapter(child)` setzt eine beliebige Box zwischen die Sliver eines `CustomScrollView`: ein Suchfeld, eine Notiz, ein Bild mit seiner Bildunterschrift. Die Box liegt über die ganze Breite der Ansicht und ist so hoch wie ihr Inhalt, und Sie geben keine Höhe an. Die Sliver danach beginnen, wo sie endet, und folgen ihr, wenn sie ihre Größe ändert: ein Bild, das lädt, ein Abschnitt, der sich öffnet, ein schmaleres Fenster.

```csharp
// Eine Notiz zwischen zwei Listen. Niemand sagt, wie hoch sie ist.
CustomScrollView(
    slivers:
    [
        new SliverList(count: waypoints.Count, itemBuilder: i => WaypointRow(waypoints[i]), itemExtent: 56),
        new SliverToBoxAdapter(Column(gap: Space.S3, children: [Text(note.Title, TypeRole.Title), Text(note.Body)])),
        new SliverList(count: sightings.Count, itemBuilder: i => SightingRow(sightings[i]), itemExtent: 40),
    ],
    width: SizeValue.Fill,
    height: SizeValue.Fill)
```

**Was gelesen wird, bleibt stehen.** Ändert eine Box, die ganz über dem Versatz der Ansicht liegt, ihre Größe, so ändert sich der Versatz mit, und die Zeile am oberen Rand der Ansicht bleibt dort. Ist die Box im Blick, bleibt der Versatz, wo er ist, und was gedrückt wurde, bleibt unter dem Zeiger. Im Web zeigt kein Frame den Inhalt verschoben. Photon zeichnet einen Frame mit verschobenem Inhalt und setzt ihn im nächsten zurück.

**Sie bleibt gebaut.** Die Box wird immer gebaut, wenn ihr Elternteil gebaut wird, wohin auch immer gescrollt wurde, also ist das darin Getippte bei der Rückkehr noch da. Ein `SliverMainAxisGroup` außerhalb der Ansicht und ihres Caches baut nichts, auch seine Boxen nicht, und zählt weiter deren letzte Höhe. Für viele Elemente nehmen Sie einen `SliverList`, der nur die im Blick baut.

**Der erste Build.** Eine Höhe ist bekannt, sobald die Box das Layout durchlaufen hat, und bis dahin zählt sie als 0. Eine Seite, die ausgeliefert wurde, bevor der Browser etwas gemessen hat, enthält die ganze Box und baut die Sliver danach, als wäre sie nicht da, also einige Zeilen mehr als zu sehen sind und nie weniger, und der Client korrigiert das in seinem ersten Frame.

**Ihr key.** Wo vor einer Box Sliver eingefügt oder entfernt werden, geben Sie der Box einen `key`. Ihre Höhe und ihr Zustand folgen dem key, und ohne key folgen sie der Position der Box unter den Slivern.

### Ein eigener Sliver, der mehrere hält

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="eQuantic.UI.Components.SliverContext.At(int index" src="src/eQuantic.UI.Components" -->

Ein eigener Sliver der App, der mehr als einen hält, gibt jedem seinen eigenen Kontext, `context.At(index, sliver)`, in `Layout` und in `Build`. Dort bewahrt die Ansicht die Höhe einer Box auf, also würden sich zwei Boxen mit demselben Kontext eine Zahl teilen, und die Ansicht lehnt das mit einer Ausnahme ab, die den Aufruf nennt. `SliverMainAxisGroup` macht das bereits.

```csharp
// Ein Sliver, der einen der beiden zeigt, die er hält: jeder an einem eigenen Platz, also behält jede Box ihre Höhe.
public sealed class Either(bool first, Sliver one, Sliver other) : Sliver
{
    private Sliver Shown => first ? one : other;
    private int Index => first ? 0 : 1;

    public override SliverGeometry Layout(SliverConstraints constraints, SliverContext context) =>
        Shown.Layout(constraints, context.At(Index, Shown));

    public override VisualNode Build(SliverConstraints constraints, SliverContext context) =>
        Shown.Build(constraints, context.At(Index, Shown));
}
```

Die Unterschiede zu Flutter. Ändert eine Box über dem Versatz ihre Größe, lässt der Adapter von Flutter das Gelesene um die Differenz springen, hier bleibt es stehen. Eine Breite, die die Box angibt, gilt, wo Flutter die Box darüber hinweg streckt. Und da das Fenster jedes Slivers im Build-Durchlauf der Scrollansicht gefunden wird, kommt eine Höhe einen Build nach dem ersten Layout der Box an.

## SliverPersistentHeader, SliverMainAxisGroup und SliverAppBar: Header, die sich anheften und einklappen

*Seit **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class SliverAppBar" src="src/eQuantic.UI.Components" -->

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

**`SliverAppBar(title, leading, actions, flexibleSpace, expandedHeight, pinned, style, headingLevel)`** ist eine App-Leiste, die einklappt. Sie belegt `expandedHeight` oder die Höhe ihrer Toolbar, wenn diese größer ist, und klappt auf die Toolbar ein. Die Toolbar, der `leading`-Platz und die Aktionen, bleibt oben in der Ansicht, während die Leiste einklappt, und geht mit dem Ende der Leiste, wenn sie nicht angeheftet ist. Die Höhe der Toolbar, die Füllung der Leiste, ihre Erhöhung nach dem Einklappen und das Aussehen des Titels kommen vom Navigations-Slot des Themes, wie bei einer `AppBar`, mit `style` darüber. Angeheftet bleibt die Leiste nach dem Einklappen; nicht angeheftet scrollt sie weg.

Die Leiste hat EINEN Titel, `title`, und er ist in jeder Phase des Einklappens eine einzige Überschrift, die der Ebene 1 des Bildschirms, sofern `headingLevel` keine andere nennt. Mit einem flexiblen Bereich wird er am unteren Anfang der ausgeklappten Leiste gezeichnet, `expandedTitleScale`-mal so groß, und schrumpft in die Toolbar, während die Leiste einklappt. Ohne einen bleibt er in der Toolbar. Die Toolbar ist ein angehefteter Header, der in dem der Leiste verschachtelt ist, sie bleibt also durch Layout oben und nicht durch ein Aussehen: Ihre Schaltflächen sind dort, wo sie gezeichnet werden, für einen Zeiger und für einen Screenreader gleichermaßen.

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

Der eigene Sliver einer App erhält den `SliverContext` der Ansicht neben seinen Constraints und gibt ihn an den Sliver weiter, den er hält, oder an [mehrere](#ein-eigener-sliver-der-mehrere-hält) mit einem Platz für jeden:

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

Die `AppBar`, die kein Sliver ist, nimmt `Scrolled` nicht mehr: Sie folgt dem Header, in dem sie steht ([Upgrading](Upgrading#to-030-preview2)).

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
`role: NavigableRole.Tree`, dessen Zeilen `Pressable`s mit `Role = PressableRole.TreeItem` und einem
`TreePlace` enthalten (`Level`, `PositionInSet` und `SizeOfSet`, alle ab eins, die Namen von .NET selbst),
und `Navigable.OnTextSearch` für die Tippsuche. Eine Taste, die in ein Feld innerhalb eines `Navigable` getippt
wird, gehört dem Feld, und ein `FocusNode`, den die Komponente hält und einem `Focus` um das Komposit übergibt, gibt
ihm die Tastatur mit `RequestFocus()` zurück, wenn ein solches Feld schließt (siehe [Fokus: eine Komponente hält die Tastatur](Interaction-de#fokus-eine-komponente-hält-die-tastatur)). `TextEntry.SelectOnFocus` markiert den Text eines Felds, wenn es die Tastatur bekommt. Ein `Sortable` um ein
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

  Ein Blatt, das rechnet, nennt auch `References`, die Töne, in denen die Verweise einer Formel beim Bearbeiten
  gezeichnet werden (ein Theme, das keine nennt, erhält Töne, die aus seinen Datenreihen abgeleitet sind). Die Modi der
  Eingabe sind Eingabe, Bearbeiten und, seit 0.3.0-preview.2, Zeigen, in dem ein Pfeil oder ein Klick einen Verweis
  schreibt; F2 verlässt ihn und F4 schaltet die Anker eines Verweises durch. Siehe [Formulas](Formulas-de).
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

*Seit **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="interface ISheetCalculator" src="src/eQuantic.UI.Sheet" -->

Eine Zelle behält, was getippt wurde (die Bearbeitungsleiste zeigt es), und
daneben den Wert, den es bedeutet: eine Zahl, einen Text, einen Booleschen Wert, ein Datum oder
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

### Ein eigener Rechner berechnet einen Schritt

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="void Recalculate(SheetRecalculation step)" src="src/eQuantic.UI.Sheet" -->

`Evaluate` und `Dependents` sind jetzt ein einziges Mitglied, `Recalculate(step)`. Das Dokument ruft es einmal je Schritt auf,
und der Rechner übergibt jeden Wert mit `step.Hold(cell, value)`: den der Zellen, die der Schritt noch ohne Wert geschrieben
hat (`step.Written`, `step.Owed(cell)`), und den jeder Zelle, deren Wert einer davon folgt, jede nach den Zellen, die sie
liest. `step.Now` ist der Moment des Schritts. Was es ersetzt, steht Seite an Seite auf
[Upgrading](Upgrading#a-calculator-of-your-own-computes-a-step-in-recalculate).

### Ein Datum oder eine Uhrzeit in den Formen, die Excel liest

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class SheetMomentReader" src="src/eQuantic.UI.Sheet" -->

Eine Zelle, ein Kriterium und eine Funktion, die einen Text nimmt, lesen ein Datum oder eine Uhrzeit wie Excel, in der
Reihenfolge der Kultur, mit den Namen ihrer Monate und ihren Wörtern für Vormittag und Nachmittag:

| getippt in `en-US` | hält |
|---|---|
| `1/31/2024`, `2024-01-31`, `31 Jan 2024`, `January 31, 2024` | den 31. Januar 2024 |
| `1/31/29`, `1/31/30` | den 31. Januar 2029, den 31. Januar 1930 |
| `Jan 2024`, `1/2024` | den 1. Januar 2024 |
| `1:30 PM`, `13:30` | halb zwei am Nachmittag |
| `25:00`, `0:90` | fünfundzwanzig Stunden, eineinhalb Stunden |
| `January 31 2024`, `1:30PM`, `Wednesday, January 31, 2024` | den getippten Text: ohne Komma, ohne Leerzeichen, mit dem Wochentag |

Was die Kultur der Seite selbst schreibt, wird in ihr auch gelesen, mit ihren Zeichen, ihren Trennzeichen und ihrer Uhr:
`2024年1月31日` auf Japanisch, `31.1.2024 13.30` auf Finnisch. Ein Code, der kein Datum ist, `A10-12`, ist Text.

Ein Monat und eine Zahl sind ein Jahr, wo die Kultur den Tag vor dem Monat und den Monat vor dem Jahr schreibt, `Jan 24` in
`de-DE`, und in jeder anderen ein Tag, `Jan 24` in `en-US`. Ein Datum, das ohne Jahr getippt wird, liegt im laufenden Jahr der Uhr der Maschine.

### Eine Formel kopieren

*Seit **0.3.0-preview.1***  <!-- eq:since 0.3.0-preview.1 symbol="public bool MoveRange" src="src/eQuantic.UI.Sheet" -->

Ein Kopieren legt in die Zwischenablage, was die kopierten Zellen anzeigen: eine Zelle mit `=A1` und A1 bei 7 legt `7`
dorthin, und ein Blatt ohne Rechner kopiert den Text der Zellen, wie er getippt wurde. Das Blatt merkt sich auch, was es
kopiert hat, sodass ein Einfügen im Blatt die Formeln mit verschobenen relativen und gehaltenen verankerten Verweisen
schreibt (`#REF!` außerhalb des Gitters), während aus einer anderen Anwendung eingefügter Text so geschrieben wird, wie
er getippt wurde. Siehe [Formulas](Formulas-de).

### Einfügen, Löschen und Kopieren in Excels Größe

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="public bool Insert(SheetAxis axis" src="src/eQuantic.UI.Sheet" -->

`SheetController.Insert` und `Delete` antworten, ob sie etwas getan haben. Ein Einfügen, das eine gefüllte Zelle über die
letzte Zeile oder Spalte des Blatts hinausschieben würde, ändert nichts und antwortet `false`, wie Excel es ablehnt, und die
App sagt es mit eigenen Worten:

```csharp
var sheet = new SheetController(rows: 1_048_576, cols: 16_384);
var inserted = sheet.Insert(SheetAxis.Cols, at: 0); // false, wenn XFD etwas enthält
```

Ein Löschen nimmt die Zeilen oder Spalten, die das Blatt hat, sodass ein Band, das über die letzte hinausreicht, dort endet.
Das Rückgängigmachen von beidem gibt die Zellen, die Zeilen und Spalten und deren Größen zurück. Ein Blatt ist nie größer
als das von Excel, 1.048.576 Zeilen mal 16.384 Spalten.

Ein Kopieren kostet, was die Auswahl enthält, wie groß das Blatt auch ist. Eine Auswahl, die die letzte Zeile oder Spalte
erreicht, eine ganze Spalte oder ⌘A, wird bis zu ihrer letzten benutzten Zelle in die Zwischenablage geschrieben, wie Excel
sie schreibt, und ein Einfügen im selben Blatt deckt weiterhin die ganze Auswahl ab und leert, worauf ihre leeren Zellen
fallen. Eine leere Zelle wird als leere Zeile kopiert, sodass ihr Einfügen eine Zelle leert. Ein Ausschneiden ist mit dem
ersten Einfügen verbraucht, auch in einem Blatt ohne Rechner.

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
  `Auto`), hat keinen Griff und nimmt, was die anderen lassen, eine flexible mindestens ihre `MinWidth`. Ein
  Screenreader hört den Griff als Trenner mit seiner Breite, im Web und auf Photon.

Eine Tabelle, die auswählt, benennt die Kontrollkästchen ihrer Auswahlspalte für einen Screenreader, in der
Kultur der App: "Select all rows" das der Kopfzeile, und "Select row 2" das einer Zeile, nach ihrem Platz unter
den Zeilen (auf Englisch, solange die App diese Wörter nicht auf Deutsch hat). Sie zeichnen keine Wörter neben
sich, also werden sie benannt wie jede `Checkbox`, die keine zeichnet, durch ihr `label`:
`Checkbox(value, onChanged, label: "Ich akzeptiere die Bedingungen")`. *Seit 0.3.0-preview.2*.

Umfang: Auf Photon wird eine Überschrift, die nicht sortiert, nur mit einem Zeiger verschoben, da sie kein eigenes
Steuerelement hat ([#1599](https://github.com/eQuantic/equantic-ui/issues/1599)).

### Was nicht in seine Spalte passt, wird abgeschnitten

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="bool cut = true" src="src/eQuantic.UI.Components/DataTable.cs" -->

Eine Spalte behält die Breite, die sie bekommen hat, was auch immer ihre Zellen enthalten, und eine flexible
(`GridTrack.Flex`) nimmt, was die anderen lassen, bis hinunter zu ihrer `MinWidth`. Was eine Zelle über den Rand ihrer
Spalte hinaus zeichnet, wird dort abgeschnitten, eine Überschrift eingeschlossen, im Web und auf Photon: Kein Text läuft
über die nächste Spalte. Ein Betrag, der breiter ist als eine am Ende ausgerichtete Spalte, wird am Ende abgeschnitten,
seine ersten Ziffern bleiben also zu sehen.

Was eine Zelle öffnet, wird nicht mit ihr abgeschnitten: Ein Menü, eine Liste oder ein Tooltip steht ganz über den Zeilen,
und der Fokusring eines Steuerelements ebenso. Die Kontrollkästchen der Auswahlspalte behalten die 48 dp, die ein Finger
bekommt, und das der Überschrift 44, wo die Oberkante der Tabelle sie beendet. Ein eigenes Steuerelement in einer Zelle
wird innerhalb seiner Zelle gedrückt.

Ein Name liest sich besser, wenn er mit Auslassungspunkten endet, als wenn er mitten in einem Buchstaben abgeschnitten
ist. Geben Sie der Zelle einen einzeiligen Text, der sich auf seine Spalte kürzt:

```csharp
new DataRow(id, [Text(customer, TypeRole.BodyM, maxLines: 1), Text(total)])
```

### Eine Tabelle, die breiter ist als ihr Platz, scrollt seitwärts

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="LeastWidth" src="src/eQuantic.UI.Components/DataTable.cs" -->

Eine Tabelle ist nie schmaler, als ihre Spalten es brauchen: die Breite jeder festen Spalte, die `MinWidth` jeder anderen
(64 dp, wenn Sie nichts anderes sagen), die Auswahlspalte und der Rahmen. Auf einem mindestens so breiten Platz füllt sie
ihn. Auf einem schmaleren, dem eines Telefons oder einer Seitenleiste, scrollt sie seitwärts, Überschriften und Zeilen
gemeinsam, im Web und auf Photon. Sie schreiben dafür nichts außer der kleinsten Breite, bei der sich eine Spalte gut liest:

```csharp
new DataTable(
[
    new DataColumn("Customer", GridTrack.Flex(), MinWidth: 200),
    new DataColumn("Date", GridTrack.Fixed(120)),
    new DataColumn("Amount", GridTrack.Fixed(140), TextAlignment.End),
], rows)
```

Ein Finger, ein Trackpad und die Tastatur scrollen sie, und ein Steuerelement hinter dem Rand kommt ins Bild, wenn Tab es
erreicht. Was die Tabelle zeigt, wenn sie keine Zeilen hat (`Empty`), behält die Breite des Platzes. Eine flexible Spalte,
die bis auf nichts schrumpfen darf, sagt `MinWidth: 0`.

Umfang: Keine Spalte bleibt stehen, während die anderen scrollen, auch die Auswahlspalte nicht. Eine `TableView` heftet
Spalten an ([TableView](TableView-de)).
