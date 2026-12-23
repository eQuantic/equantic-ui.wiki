# Write-once-Komponenten (gemeinsame Architektur)

> 🌐 Diese Seite auf: [English](WriteOnceComponents) · [Português](WriteOnceComponents-pt-BR) · [Español](WriteOnceComponents-es) · [Français](WriteOnceComponents-fr) · **Deutsch**

Das zentrale Versprechen der Multi-Target-Geschichte von eQuantic.UI: **Komponenten werden einmal geschrieben, in C#, gegen ein abstraktes Vokabular, und je Ziel realisiert**: DOM + CSS im Web, GPU-Pixel über [Photon](Photon-de) auf Native. Nicht "zwei ähnliche APIs", sondern buchstäblich dieselbe Klasse.

> Diese Seite ist der Architekturüberblick; der Komponentenkatalog lebt auf der Seite
> [Komponenten](Components-de), und wie man einen Baum SCHREIBT (Factories statt `new`, auch für
> Ihre eigenen Komponenten) auf [Deklarative Oberfläche](DeclarativeSurface-de).

## Die Schichten

| Paket | Rolle | Hängt ab von |
|---|---|---|
| `eQuantic.UI.Primitives` | Die gemeinsame Grundlage: Farben, Design-Tokens, typisierte Styles, **abstrakte Knoten**, Komponentenmodell | nichts (null) |
| `eQuantic.UI.Components` | Die Write-once-Komponentenbibliothek | Primitives, Code (die Engine des Code-Editors) |
| `eQuantic.UI.Web` | Web-Realisierer: abstrakter Baum → `HtmlElement`/DOM + CSS (SSR) + generiertes Stylesheet | nur Primitives |
| `eQuantic.UI.Native.Components` | Native-Realisierer: abstrakter Baum → Photon-Display-List | Primitives, Engine, Framework |
| TS-Runtime (`@equantic/runtime`) | Lowering im Client (Hydration) + eingebettete Bibliotheksmodule | nichts |

## Das abstrakte Vokabular

Struktur: `Box` (+`BoxStyle`: Farbe, Deckkraft, Transform, Aspect-Ratio, Hover-/Focus-Diffs), `Row`/`Column` (Flex, dem der Gap gehört, + `Wrap`/`RunGap`), `Grid` (+`GridTrack`, der CSS-Grid-Zwilling), `Stack`/`Positioned` (z-Reihenfolge + `Layer`), `AdaptiveNode` (Fenstergrößenklassen, null Listener), `LayoutBuilder` (ein Kind, gegen die eigene Box gebaut), `CustomMultiChildLayout`/`CustomSingleChildLayout` (Ihr eigenes Layout, in C# geschrieben), `ScrollView` (+`Pinned`), `Overlay` (Viewport-Ebene, `Modal`-Flag), `Anchored` (schwebende Panels: Platzierungen, Scrim beim Tippen außerhalb, `MatchAnchorWidth`, `OpenOnHover`).
Inhalt: `Text` (Typo-Rollen), `TextEntry`, `Icon` (kuratierte + jede Glyphe aus einem Pack), `Image`, `Spinner`, [`Markdown`](Markdown-de) (ein Dokument, gerendert als das Design System), [`Mermaid`](Mermaid-de) (Diagramme, die es selbst zeichnet).
Interaktion und Bewegung: `Pressable` (Trefferkontrakt ≥48dp unter einem Finger, 24dp unter einem Zeiger), `Link` (echte Anker im Web, die Navigationsnaht des Hosts auf Native), `DragDismiss` (die Sheet-Gestik), `LoopMotion`, `Presence` (Ein-/Ausgangsbewegung), `AnimatedBuilder` (ein Kind, aus einem sich bewegenden Wert gebaut), `Hero` (ein Element, das zwischen zwei Bildschirmen fliegt).
Dazu die Wertetypen (`EdgeInsets`, `SizeValue` Hug/Fill/Fixed/WindowMinus, `CornerRadii`, `ColorToken` als Hell-/Dunkel-Paare, `StyleDiff`, `Transform2D`) und das Komponentenmodell (`StatelessComponent`, `StatefulComponent` + `SetState`, moduslose `ComponentContext`).

**Styling hat keine CSS-Ebene.** Siehe die atomare Style-Engine in [DesignSystem](DesignSystem-de): Jede Style-Deklaration wird zu einer deduplizierten atomaren Klasse, byte-identisch zwischen SSR (C#) und Hydration (TS).

### Layout-Parität

*Seit **0.2.0-preview.6***  <!-- eq:since 0.2.0-preview.6 symbol="?" note="layout parity predates the first tag; no single symbol pins it" -->

Layout-Parität ist ein Kontrakt: Die Flex-Engine in C# (Native) und das CSS-Flex (Web) implementieren dieselbe Spezifikation: `Flexible` verteilt den Rest nach Gewicht, der Abschneidekontrakt (Text schrumpft bis zur Ellipse, bevor er Geschwister schiebt), Stretch füllt nur Automatisches.

### Responsive Bereiche: `Flexible` mit einer Basis

`Flexible(child, flex, basis, shrink)` ist das CSS-Tripel `flex: grow shrink basis`. Die **Basis** ist
die Größe, gegen die ein umbrechendes Elternteil Zeilen bricht, und sie ist es, die ein responsives
Layout überhaupt ausdrückbar macht:

```csharp
var panes = Row(gap: Space.S4, wrap: true, width: SizeValue.Fill, children: [
    Flexible(EditorPane(), flex: 1, basis: 440),
    Flexible(PreviewPane(), flex: 1, basis: 380),
]);
```

Breit genug für beide Basen teilen sich die Bereiche eine Zeile und den Rest nach Gewicht. Zu
schmal, nimmt jeder eine eigene Zeile **und wächst, um sie zu füllen**, statt bei 440 zu bleiben,
während der Rest der Zeile leer liegt. Dieser zweite Teil ist ein echter Durchgang, kein Nebeneffekt
des Zeilenumbruchs: Der Rest geht nach Gewicht an die Wachsenden, von einer überlaufenden Zeile wird
den Schrumpfenden nach Basis gewichtet Platz zurückgenommen (so, wie CSS das skaliert). Die
Mindestbreite eines Flexible ist null, wie es das `min-width: 0` des Webs macht, also geht ein
schrumpfendes unter das, was sein Kind braucht, und das Kind läuft darüber hinaus, im Web und auf
Photon.

Eine Basis von `0`, die Voreinstellung, ist keine Basis: Ein gewichtetes Kind bringt nichts Eigenes
mit und wird rein aus seinem Gewicht dimensioniert, das historische Verhalten. `shrink: 0` weigert sich, Platz
zurückzugeben, also bricht eine Zeile, die nicht passt, um, statt sich zu quetschen.

#### Ein Gewicht von null nimmt keinen Anteil

*Seit **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="A flex weight is zero or more" src="src/eQuantic.UI.Primitives" -->

`flex: 0` ist ein Gewicht wie jedes andere, und es nimmt keinen Anteil am Rest: Das Kind behält
seine Basis, oder seine eigene Größe, wenn es keine hat. Es ist Flutters `flex: 0` und CSS'
`flex-grow: 0`, im Web und auf Photon gleich. Ein Bild, das bei 540 beginnt und nie wächst, steht
neben einem Text, der den Rest nimmt:

```csharp
var story = Row(gap: Space.S6, wrap: true, width: SizeValue.Fill, children: [
    Flexible(Picture(), flex: 0, basis: 540),
    Flexible(Story(), flex: 1, basis: 380),
]);
```

Ein negatives Gewicht, eine negative Basis oder ein negatives Shrink wird dort abgelehnt, wo es
geschrieben wird, mit einer `ArgumentOutOfRangeException`, statt auf eine Zahl gebracht zu werden, die
niemand geschrieben hat.

Ein `Spacer` hat kein Kind, dessen Größe er behalten könnte, also ist sein Gewicht 1 oder mehr, wie in
Flutter: `Spacer(0)` wird genauso abgelehnt, und ein starrer Abstand ist `Gap(dp)`.

### Ein Kind gegen die eigene Box bauen: `LayoutBuilder`, `BoxConstraints` und `ConstrainedBox`

*Seit **0.2.0-preview.73***  <!-- eq:since 0.2.0-preview.73 symbol="class LayoutBuilder" src="src/eQuantic.UI.Primitives" -->

`AdaptiveNode` antwortet mit der Größenklasse des FENSTERS. Eine Karte, die in einem breiten Fenster drei Spalten breit ist, ist so schmal wie ein Telefon, und das Fenster kann das nicht sagen. `LayoutBuilder(builder)` ist der Knoten, dessen Kind das ist, was `builder` für die `BoxConstraints` der eigenen Box antwortet:

```csharp
LayoutBuilder(constraints => constraints.MaxWidth >= 480
    ? Row(gap: Space.S4, children: [Flexible(Amount()), Flexible(Category())])
    : Column(gap: Space.S3, children: [Amount(), Category()]))
```

`BoxConstraints` ist der Platz, den eine Box einnehmen darf, der Wert von Flutter in Name und Form: `MinWidth`, `MaxWidth`, `MinHeight` und `MaxHeight`, wobei ein unbegrenztes Maximum `float.PositiveInfinity` ist. `new BoxConstraints()` ist `BoxConstraints.Unbounded` (es ist eine Klasse, weil der Standardwert eines Structs bei 0×0 fest wäre). Sie bietet `Tight(size)`, `Loose(size)`, `IsTight`, `HasBoundedWidth`, `HasBoundedHeight`, `Biggest`, `Smallest`, `Constrain(size)`, `Enforce(parent)`, `Loosen()` und `Deflate(insets)` und weist ein negatives, unendliches oder NaN-Minimum sowie ein Minimum über dem Maximum mit einer `ArgumentOutOfRangeException` zurück.

Die Box füllt beide Achsen, wie eine `Box` mit `Width` und `Height` auf `Fill`. Der Builder bekommt als Maximum die Größe, die das Elternelement auf jeder Achse bestimmt, und ein unbegrenztes Maximum dort, wo die Größe der Box dem überlassen bleibt, was sie enthält (eine Spalte, die ihre Höhe aus ihren Kindern bestimmt, die Achse eines Scrollers). Die Minima sind null, der Builder kann also immer einen schmaleren Platz bekommen als das Kind, das er zuletzt gebaut hat.

Auf Photon läuft der Builder im Layout-Durchgang, wie der von Flutter, und erneut nur, wenn sich der Platz oder der Knoten ändert; er läuft auch erneut, sooft die Komponente, die ihn hält, neu baut. Im Web schreibt der Server die Box LEER, weil er keine Box zum Messen hat. Nach der Hydratisierung misst der Browser den Platz, den die Box bekommt, als wäre sie leer, baut das Kind und baut neu, wenn sich der Platz ändert. Komponenten unter einem Builder erhalten daher keine Serverdaten, und der Server zeichnet darunter nichts. Eine Entscheidung, die auf dem Server gerendert werden muss, gehört zur Fenster-Größenklasse, die `AdaptiveNode` bedient. E-Mail weist einen `LayoutBuilder` zurück.

`ConstrainedBox(constraints, child)` ist die andere Richtung: Er WENDET `BoxConstraints` an, die ein Autor hält. Das Kind bekommt den Platz des Elternelements, höchstens die Maxima, und die Box ist mindestens so groß wie die Minima. Er baut eine `Box` mit diesen Grenzen, die CSS folgen, wo ein genanntes Maximum das Strecken des Elternelements schlägt: In einem Slot, der breiter streckt als das Maximum, ist die Box so breit wie das Maximum (das `enforce` von Flutter würde die Breite des Slots behalten).

```csharp
ConstrainedBox(BoxConstraints.Loose(new Size(320, 480)), child: Preview())
```

Verwenden Sie `LayoutBuilder`, wenn sich das Kind mit dem Platz ÄNDERN muss, den es bekommt. Verwenden Sie `ConstrainedBox`, wenn der Platz bekannt ist und nur begrenzt werden muss. Verwenden Sie `AdaptiveNode`, wenn die Wahl auf der Seite stehen muss, die der Server sendet.

### Ein Wert, der sich bewegt: `AnimatedBuilder`

*Seit **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="class AnimatedBuilder" src="src/eQuantic.UI.Primitives" -->

Ein Fortschrittsring, dessen Bogen dem Fortschritt folgt, ein Zähler, der bis zu seiner Summe hochrollt: Die Zeichnung selbst liest einen Wert, der sich mit der Zeit ändert. `AnimatedBuilder(value, builder)` ist der Knoten, dessen Kind das ist, was `builder` für diesen Wert antwortet, Bild für Bild, auf dem Weg zu `value`:

```csharp
AnimatedBuilder(_progress, shown => Row(gap: Space.S3, cross: CrossAlign.Center, children: [
    Canvas(painter => DrawRing(painter, shown), width: 96, height: 96),
    Text($"{(int)(shown * 100)}%", TypeRole.Title),
]), motion: Motion.Enter, from: 0)
```

Der Builder bekommt den Wert in Bewegung auf `value` zu, auf der Kurve und für die Dauer einer `MotionSpec` (`motion:`, standardmäßig `Motion.State`). `from:` ist der Wert, mit dem der Knoten ankommt; ohne ihn kommt der Knoten bei `value` an und bewegt sich erst, wenn ein späterer Build einen anderen übergibt. `repeat:` nimmt `AnimationRepeat.None`, `Restart` oder `Reverse`, für einen Wert, der von `from` nach `value` wiederholt läuft, wie ein Spinner. `onEnd:` wird einmal benachrichtigt, wenn ein Lauf zur Ruhe kommt, nach dem Bild, das ihn gezeichnet hat; ein sich wiederholender Lauf endet nie.

Ein Build, der ein anderes `value` übergibt, startet dort, wo der Wert gerade ist, über die volle Dauer der Bewegung, sodass ein zweimal gedrückter Ring nie springt. Ein Build, der dasselbe `value` übergibt, ändert nichts, und die Komponente um den Knoten kann daher frei neu bauen, während sich der Wert bewegt. Ein Bild baut nur das Kind des Builders neu, nie die Komponente, die den Knoten hält. Der Server zeichnet das Kind für den Ankunftswert, und der Browser übernimmt es und bewegt sich von dort weiter. Bei aktivierter Bewegungsreduzierung ist der Wert sofort bei `value`, `from` wird ignoriert, ein sich wiederholender Lauf bleibt dort stehen und `onEnd` wird in diesem Bild benachrichtigt.

Ein Wert ist eine Zahl. Alles andere bewegt sich über einen Fortschritt von 0 bis 1, den der Builder in das verwandelt, was er zeichnet: die Farbe, den Winkel oder den Pfad.

Es ist Flutters `TweenAnimationBuilder` unter dem Namen, den ein Flutter-Entwickler sucht. Es gibt keinen Controller, der erzeugt, getrieben oder entsorgt werden müsste: Der Knoten hält das Ziel und die Bewegung, und der Host führt den Lauf, einmal für das Web und für Photon geschrieben. Einen `child:`-Parameter gibt es ebenfalls nicht. Flutter reicht einen durch, damit der unveränderte Teil nicht bei jedem Bild neu gebaut wird, doch hier schließt der Builder über die Knoten, die die Komponente schon gebaut hat, und ein Bild baut die Komponente nie.

`Simulation` (`X`, `Dx` und `IsDone` zu einem Zeitpunkt in Sekunden) und `CurveSimulation` (eine Dauer auf einer `Curve`, mit ihrer Wiederholung) sind öffentlich, einmal in C# geschrieben und auf beiden Zielen gleich, sodass eine App selbst eine ausführen kann.

### Ein Kind in einer Schleife bewegen: `LoopMotion`

*Seit **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="float phase = 0" src="src/eQuantic.UI.Primitives" -->

Ein Live-Punkt, der pulsiert, die Punkte einer Tipp-Anzeige, ein Schimmer: Das Kind bewegt sich, solange es auf dem Bildschirm ist, und nichts muss es starten oder anhalten. `LoopMotion(child, effect, from, to, durationMs)` lässt sein Kind mit einem `LoopEffect` in einer Schleife laufen: `SlideX` verschiebt es um einen Bruchteil seiner eigenen Breite, `Scale` skaliert es um seine Mitte, und `Fade` setzt die Deckkraft des ganzen Teilbaums, als eine Gruppe zusammengesetzt. `from` und `to` sind in der Einheit des Effekts: `-0.35f` sind 35 % der Breite nach links, `1` ist das Kind in seiner Größe, `0` ist durchsichtig.

```csharp
// Ein Ring, der um einen Live-Punkt wächst und verblasst: zwei Effekte sind zwei Schleifen, eine in der anderen.
Stack(align: Alignment.Center, children: [
    LoopMotion(LoopMotion(Ring(), LoopEffect.Scale, 1, 2.2f, 1600, Curve.Decelerate, hideAtRest: true),
        LoopEffect.Fade, 0.6f, 0, 1600, Curve.Decelerate, hideAtRest: true),
    Dot(),
])

// Drei Punkte, die nacheinander verblassen, eine Drittelperiode auseinander.
Row(gap: Space.S1, children: [
    LoopMotion(Dot(), LoopEffect.Fade, 0.3f, 1, 900, repeat: AnimationRepeat.Reverse),
    LoopMotion(Dot(), LoopEffect.Fade, 0.3f, 1, 900, repeat: AnimationRepeat.Reverse, phase: 1f / 3),
    LoopMotion(Dot(), LoopEffect.Fade, 0.3f, 1, 900, repeat: AnimationRepeat.Reverse, phase: 2f / 3),
])
```

`curve:` ist die `Curve`, auf der sich jede Periode bewegt, linear, wenn keine angegeben ist. `repeat:` ist `AnimationRepeat.Restart`, das jede Periode wieder bei `from` beginnt, oder `Reverse`, das zurückläuft; eine Schleife hört nie auf, daher wird `None` abgelehnt. `phase:` lässt Geschwister nacheinander laufen: Es ist der Vorsprung einer Schleife in ihrer Periode, mindestens 0 und unter 1. Zwei Effekte zugleich sind zwei Schleifen, eine in der anderen.

Mit aktivierter Option „Bewegung reduzieren“ zeichnet eine Schleife ihr Kind unverschoben, unskaliert und deckend, oder gar nicht, wo `hideAtRest: true` gesetzt ist, sodass der Ring oben verschwindet und der Punkt bleibt.

Photon liest den Wert der Schleife aus der `CurveSimulation`, die ein `AnimatedBuilder` ausführt, zur Zeit des Frames. Das Web übersetzt sie in CSS-Keyframes, die der Browser außerhalb des Haupt-Threads ausführt, mit den Kontrollpunkten der Kurve als `cubic-bezier()`, der Phase als negativer Verzögerung und `Reverse` als `alternate`, sodass beide Ziele dieselbe Kurve zeichnen. Schleifen, die in einem Durchgang gezeichnet werden, beginnen im Web zusammen, und eine später hinzugefügte startet dort ihre eigene Uhr, wie jede CSS-Animation, während Photon alle Schleifen auf einer Uhr laufen lässt.

Es ist das, was Flutter aus `ScaleTransition` und `FadeTransition` auf einem sich wiederholenden `AnimationController` baut, mit einem `Interval` für die Staffelung, und es gibt keinen Controller, der erzeugt oder freigegeben werden muss.

### Ein Element, das zwischen zwei Bildschirmen fliegt: `Hero`

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="class Hero" src="src/eQuantic.UI.Primitives" -->

Ein in einer Liste gedrücktes Foto öffnet eine Seite, deren Kopf dasselbe Foto ist. Umschließen Sie beide mit einem `Hero` mit demselben Tag, und das Bild fliegt von der Box, die es verlassen hat, zu der Box, an der es ankommt, über allem anderen auf dem Bildschirm:

```csharp
// die Liste, unter /gallery
Link($"/gallery/{piece.Id}", Hero($"photo-{piece.Id}", Thumbnail(piece)))

// die Seite, die sie öffnet, unter /gallery/7
Hero($"photo-{piece.Id}", Photograph(piece), path: FlightPath.Arc)
```

Die beiden Bildschirme müssen einander nicht kennen. Eine Seitennavigation im Browser lässt es fliegen, vorwärts und zurück, und ebenso jeder Build, der einen anderen Bildschirm an der Stelle dieses zeigt, im Web und auf Photon. Der Tag ist ein eigener Text, je Bildschirm ein Hero pro Tag. Ein Tag auf nur einer Seite fliegt nicht, und zwei Heroes eines Bildschirms mit demselben Tag auch nicht, mit einem Hinweis in der Entwicklung, der den Tag nennt.

- `motion:` ist die Dauer und die Kurve eines Flugs zu diesem Hero. Ohne sie gilt die des Themes: [`IAppTheme.MotionRoles`](DesignSystem-de#die-bewegung-eines-themes).
- `path:` ist der Weg der Box. `FlightPath.Straight` ist der Standard und `FlightPath.Arc` ist Materials Bogen. Schreiben Sie einen eigenen mit `new FlightPath((begin, end, t) => …)`, der ein `Rect` antwortet und im Browser als das C# läuft, das Sie geschrieben haben.
- `shuttle:` baut, was fliegt, in jedem Frame. Er bekommt den `Progress`, die `Size` der fliegenden Box und die beiden Bilder, `From` und `To`. Ohne ihn fliegt das Bild des ankommenden Hero, auf beiden Achsen gleich skaliert, sodass es die Box bedeckt, und an ihren Rändern abgeschnitten.
- `placeholder:` baut, was am Platz des Hero steht, bis der Flug landet. Er bekommt die `Size` dieses Platzes und das Bild des Kindes. Ohne ihn bleibt der Raum leer.

Eine Überblendung, über einem ruhigen Grund:

```csharp
Hero(tag, Photograph(piece),
    shuttle: flight => Stack(width: SizeValue.Fill, height: SizeValue.Fill, children: [
        Positioned(flight.From, top: 0, end: 0, bottom: 0, start: 0),
        Positioned(Box(new BoxStyle { Width = SizeValue.Fill, Height = SizeValue.Fill, Opacity = (float)flight.Progress },
            flight.To), top: 0, end: 0, bottom: 0, start: 0),
    ]),
    placeholder: _ => Box(new BoxStyle { Width = SizeValue.Fill, Height = SizeValue.Fill, Background = context.Theme.SurfaceSubtle }))
```

Während eines Flugs bleibt das ankommende Kind, wo es ist, mit seinem Zustand, seiner Größe, seinem Platz in der Lesereihenfolge und seinen Drücken: Nur sein Bild ist unterwegs. Eine Seite, die scrollt oder sich bewegt, nimmt den Flug mit, denn das Ziel wird in jedem Frame gelesen. Eine neue Navigation mitten im Flug lässt das Bild von dort umkehren, wo es ist, sodass ein sofort gedrücktes Zurück es ohne Sprung heimbringt. Ein Hero in einem anderen fliegt im Bild des äußeren, und allein, wenn der äußere kein Gegenstück hat.

Ein Hero, der an derselben Position im Baum bleibt, ist derselbe Hero und fliegt nicht, wohin seine Box auch geht. Wenn eine Komponente den einen oder den anderen Bildschirm an derselben Stelle zeigt, geben Sie jedem Bildschirm einen `key`.

Mit Bewegung reduzieren fliegt nichts: Der ankommende Hero wird an seinem Platz eingeblendet, und keiner der beiden Builder wird aufgerufen. Ein Builder, der wirft, wird gemeldet wie jede Komponente, die scheitert, und das Bild fliegt ohne ihn.

Es ist Flutters `Hero`, mit `path` für `createRectTween`, `shuttle` für `flightShuttleBuilder` und `placeholder` für `placeholderBuilder`. Flutter fliegt zwischen zwei Routen seines `Navigator`. Hier gibt es keinen Navigator zu fragen: Jeder Build, der zwei Bildschirme tauscht, fliegt.

### Kinder mit dem eigenen Layout anordnen: `CustomMultiChildLayout` und `CustomSingleChildLayout`

Ein Layout, das die anderen Knoten nicht haben, ein Masonry-Raster, ein Radialmenü, eine Zeitleiste, deren Karten einander ausweichen, ist ein `CustomMultiChildLayout`. Jedes Kind ist ein `LayoutId(id, child)`, und das Layout ist ein `MultiChildLayoutDelegate`, den Sie in C# schreiben, mit den Schritten und Namen von Flutter:

```csharp
sealed class Radial(float radius) : MultiChildLayoutDelegate
{
    public override void PerformLayout(Size size)
    {
        var count = 0;
        while (HasChild(count)) count++;
        var centre = new Point(size.Width / 2, size.Height / 2);
        for (var i = 0; i < count; i++)
        {
            var child = LayoutChild(i, BoxConstraints.Loose(size));
            var angle = 2 * MathF.PI * i / count - MathF.PI / 2;
            PositionChild(i, new Point(centre.X + radius * MathF.Cos(angle) - child.Width / 2,
                centre.Y + radius * MathF.Sin(angle) - child.Height / 2));
        }
    }
}

Box(new BoxStyle { Width = 240, Height = 240 }, CustomMultiChildLayout(new Radial(88),
    children: [.. actions.Select((action, i) => LayoutId(i, ActionButton(action)))]))
```

- `GetSize(constraints)` ist die Größe des Knotens, bevor ein Kind angeordnet wird, standardmäßig die größte, die der Platz erlaubt. `PerformLayout(size)` ordnet die Kinder darin an.
- `LayoutChild(id, constraints)` misst ein Kind als Inhalt einer Box mit diesen Grenzen und antwortet seine Größe: Ein Kind, das sich seinem Inhalt anpasst, hat seine eigene Größe darin, und eine enge Einschränkung ist seine genaue Größe. `PositionChild(id, offset)` platziert es, von der linken oberen Ecke des Knotens aus.
- Jedes Kind wird genau einmal angeordnet. Ein zweimal angeordnetes Kind, eine id, die kein Kind trägt, zwei Kinder mit derselben id und ein ausgelassenes Kind werden zurückgewiesen, jeweils mit einer Meldung, die die id des Kindes nennt, im Web und auf Photon gleich, und ein Kind, das kein `LayoutId` ist, wird beim Hinzufügen zurückgewiesen. Mit `HasChild(id)` behandelt ein Delegate ein Kind, das nicht immer da ist.
- `Layout(constraints)` führt die beiden Schritte aus und antwortet die Größe. Überschreiben Sie stattdessen diese Methode, wenn die Größe den Kindern folgt, was der Delegate von Flutter nicht kann: Ein Masonry-Raster ordnet seine Kacheln an und antwortet dann die Höhe seiner höchsten Spalte.

```csharp
public override Size Layout(BoxConstraints constraints)
{
    var width = (constraints.MaxWidth - gap * (columns - 1)) / columns;
    var heights = new float[columns];
    for (var i = 0; HasChild(i); i++)
    {
        var into = Shortest(heights);
        var child = LayoutChild(i, new BoxConstraints(width, width, 0, float.PositiveInfinity));
        PositionChild(i, new Point(into * (width + gap), heights[into]));
        heights[into] += child.Height + gap;
    }
    return new Size(constraints.MaxWidth, MathF.Max(0, heights.Max() - gap));
}
```

Der Knoten nimmt seinen Platz wie ein `LayoutBuilder`. Der Delegate erfährt die Größe, die der Elternknoten auf jeder Achse entscheidet, die er entscheidet, und ein unbegrenztes Maximum, wo die Größe dem überlassen ist, was der Knoten enthält. Der Knoten hat die Größe des Platzes auf einer Achse, die der Elternknoten entscheidet, und die Größe, die Ihr Delegate geantwortet hat, auf einer Achse, die sich nach dem Inhalt richtet, wo sie dann endlich sein muss. Setzen Sie ein Radialmenü in eine Box seiner Größe. Ein Masonry-Raster in einer Spalte nimmt die Breite der Spalte und seine eigene Höhe.

`CustomSingleChildLayout(delegate, child)` ist die Form mit einem Kind, mit einem `SingleChildLayoutDelegate`: `GetSize`, `GetConstraintsForChild` und `GetPositionForChild(size, childSize)`, mit den Standardwerten von Flutter (die größte, die der Platz erlaubt, der Platz selbst, der Ursprung).

Auf Photon läuft der Delegate im Layout-Durchgang, wie der von Flutter. Im Browser läuft Ihr Delegate als transpiliertes C#, direkt nach dem Layout des Browsers selbst. Der Server schreibt die Kinder, sodass ihr Inhalt und ihre Serverdaten in der Seite stehen, und die Box bleibt verborgen, bis der Browser sie platziert. Der Browser ordnet sie neu an, sooft sich der Platz oder die Größe eines Kindes ändert. Ein Screenreader erreicht die Kinder in ihrer Reihenfolge in `children`, wo immer der Delegate sie platziert. E-Mail weist beide Knoten zurück.

## Wie dieselbe Klasse beide Ziele erreicht

**Native**: `PhotonHost` entfaltet `Build()` während des Layouts inline, und der Realisierer gibt Zeichenbefehle aus.

**Web, Server (SSR)**: Der `WebRealizer` senkt den Baum zu `HtmlElement`s ab. Farben werden zu `light-dark(#l, #d)`, damit das DOM moduslos bleibt (Theme-Wechsel = `color-scheme`). Eine Seite, die mit der DOM-Notluke (`HtmlElement`, in `eQuantic.UI.Web`) gezeichnet ist, kann Write-once-Teilbäume über die `VisualNodeComponent`-Brücke einbetten, und eine `StatefulComponent` aus Primitives mit `[Page]` ist eine **vollständige Seite** (der Server überbrückt das automatisch).

**Web, Client**: eqc (der C#-nach-JS-Compiler) transpiliert dieselben Quellen; das Lowering der Runtime (`lowerVisualNode`) spiegelt den WebRealizer **Regel für Regel**, und die Hydration-Parität wird durch byte-exakte Style-Strings erzwungen, die kreuzweise gepinnt und sowohl in der C#- als auch in der TS-Suite behauptet werden.

## Ein Fehler, ein Teilbaum

Jedes Ziel entfaltet eine Komponente durch DIESELBE Naht, und diese Naht ist eine Grenze: Wirft
`Build`, wird der Teilbaum der fehlerhaften Komponente durch eine eingefasste Fläche ersetzt, und
alles ringsum rendert weiter. Eine Seite, die kein Elternteil hat, das sie einfassen könnte, trägt
dieselbe Grenze an ihrer eigenen Rendernaht, also ist eine kaputte Seite ein Panel, nie ein leeres
Dokument.

|                  | ein Throw ohne Grenze                       | mit der Grenze                             |
| ---------------- | ------------------------------------------- | ------------------------------------------ |
| Server (SSR)     | 500 für die ganze Anfrage                   | 200, Panel anstelle des Teilbaums          |
| Browser          | der Mount wirft, die Wurzel nie geschrieben | Panel, die Geschwister interaktiv          |
| Fenster (Photon) | kein Frame kommt an                         | Panel, die App präsentiert weiter          |

Das Panel ist aus dem **Vokabular** gebaut, also ist es auf einer Seite und in einem Fenster
dieselbe Fläche. In der Entwicklung nennt es die Komponente und zitiert den Wurf; in der Produktion
sagt es nur, dass ein Abschnitt nicht angezeigt werden konnte, denn eine Ausnahmemeldung ist für den
geschrieben, der den Code geschrieben hat, und kann eine Id, einen Pfad oder eine Query nennen. In
beiden Fällen erreicht der Fehler das Log des Hosts über den `Report` der `ComponentBoundary` des
Baums, eine pro Baum: Der Server hält eine pro Anfrage, ein Photon-Host eine für sein Fenster
(`PhotonHost.Boundary`). Eine Grenze, die nur verschluckt, tauscht einen lauten Absturz gegen einen
stillen. Seit 0.2.0-preview.49 meldet jedes Photon-Fenster standardmäßig (Ihr Logger, wenn Sie einen
haben, sonst stderr), und `PhotonApplication.ContainedReport`, vor `Run` gesetzt, schickt ihn
anderswohin.

Nichts wird erinnert. Eine Komponente, die aufhört zu werfen (ein erneuter Versuch, neue Props, ein
Hot Reload), baut im nächsten Durchgang einfach wieder.

Der eigene KONTRAKT einer Komponente ist kein Fehler zur Renderzeit und gehört nicht hierher:
Formulieren Sie ihn dort, wo der Fehler geschrieben wird (`init => field = value.Count > 3 ? throw …
: value`), damit die Autorin eine Ausnahme an der Zeile bekommt, die falsch war, statt einmal pro
Frame ein rotes Panel.

### Eine Komponente, die sich selbst baut

*Seit **0.2.0-preview.55***  <!-- eq:since 0.2.0-preview.55 symbol="ExpandContained" src="src/eQuantic.UI.Primitives/Contracts/ComponentBoundary.cs" -->

Eine Komponente, deren `Build` sie selbst zurückgibt, oder zwei, die einander zurückgeben, wird
genauso eingefasst. Jeder Realisierer entfaltet, was `Build` zurückgab, also liefe ein Zyklus zurück
in `Build`, bis der Stack überläuft, und .NET lässt niemanden eine `StackOverflowException` fangen:
Die Anfrage, der Frame oder das Fenster würden mit ihr gehen. Darum zählt die Naht, wie tief
Komponenten schachteln, und jenseits von 64 behandelt sie den Gang als einen, der nie endet: dasselbe
Panel, derselbe Eintrag in `Contained` der Grenze, derselbe Report. Ein endlicher Baum, der tiefer
geschachtelt ist, sieht von innen identisch aus, also nennt das Panel, was es beobachtet hat (eine
Komponente, die nach 64 Entfaltungen noch Komponenten baut), statt es einen Zyklus zu nennen.

Das gilt auch dort, wo ein Host den Baum baut, bevor er ihn zeichnet, wie der Server für jede Seite und
der Browser für jedes Rendern: Eine Komponente, die sich selbst baut oder eine Box um sich selbst,
kostet auch dort nur ihren eigenen Teilbaum und wird einmal gemeldet: das Zeichnen folgt den
Positionen, die der Baum gebaut hat, auf dem Server und im Browser wie in einem Fenster, also reißt
eine solche Seite weder den Prozess des Servers mit, noch lässt sie den Tab des Browsers einfrieren.

## Die Bibliothek wird von der Runtime bereitgestellt

Die transpilierten Module von `eQuantic.UI.Components` werden **mit der Runtime ausgeliefert, als Module ihres Satzes**, in der CI byte-gepinnt gegen die lebende eqc-Ausgabe. `runtime.js` ist nur der Kern: Eine Seite importiert eine Komponente aus dem Eintrag des Satzes, den das Manifest der Runtime nennt (`@equantic/runtime/<Entry>.js`), und lädt das Modul einer Komponente also herunter, wenn ihr Modulgraph die Komponente erreicht, und sonst nie. Selbst geschriebene Write-once-Komponenten brauchen keine Verdrahtung: Sie leben in der Anwendung und fließen durch den normalen Seiten-Scan (eqc erkennt die Komponentenformen von Primitives, einschließlich der mit direktem `SetState`).

## Generiert, nie handgeschrieben

Jeder Design-System-Wert auf dem Client wird **aus der einzigen C#-Quelle generiert** und byte-gepinnt:

- `PhotonCssGenerator` → das normative Stylesheet (Custom Properties, Typo-Rollen-Klassen, Elevation, Bewegung).
- `DesignSystemTsGenerator` → `design-system.generated.ts` (Tokens, Theme, Button-Größentabelle).
- `IconTsGenerator` → `icons.generated.ts` (Glyphen-Pfaddaten aus der `IconRegistry` in C#).

Siehe [DesignSystem](DesignSystem-de).

## Die Bibliothek: eine Bibliothek, einmal geschrieben

Es gibt genau EINE Komponentenbibliothek. Buttons, Karten, Eingaben, Navigation, Overlays, Listen,
die recycelnde `ListView`, das `Spreadsheet`-Gitter, der Code-Editor. Der vollständige Katalog,
gruppiert und beschrieben, steht auf der Seite [Komponenten](Components-de).

Jede Komponente wird mit Pins des Web-Realisierers, nativen Goldens (hell+dunkel), gepinnten transpilierten Fixtures, die in vitest laufen, und dem lebenden Showroom ausgeliefert (`/` und `/shared` im DefaultUIDashboard: SSR + Hydration-Identität + Interaktion, Ende zu Ende von der Playwright-Suite verifiziert). Systeme, die neben der Bibliothek ausgeliefert werden: das Bewegungssystem für Zustandsübergänge (Presence Ein-/Ausgang), die Zeiger-Pipeline (Hover, Ziehen zum Verwerfen mit Slop/Cancel/Glide), der Scroll-Compositor (echtes Anheften, über `Pinned`) und verankerte Overlays.

## Ein Link mitten im Satz

*Seit **0.2.0-preview.13***  <!-- eq:since 0.2.0-preview.13 symbol="string? Destination { get; init; }" src="src/eQuantic.UI.Primitives" -->

`TextRun.Destination`, denn ein Link mitten in einem Absatz hat sonst nirgends Platz:

```csharp
new Text("", TypeRole.BodyM)
{
    Spans =
    [
        new TextRun("Read the "),
        new TextRun("getting started") { Destination = "/docs/start", Weight = FontWeight.SemiBold },
        new TextRun(" guide."),
    ],
}
```

Ein `Link` um den ganzen `Text` macht den gesamten Absatz zu einem Link. Eine `Row` aus `Text`s
bricht zwischen **Runs** statt zwischen Wörtern, also bricht ein Satz mit drei Code-Spans an den
Spans um, und genau darum muss gemischte Betonung von Anfang an ein `Text` mit `Spans` sein.
Zwischen diesen beiden wäre ein Link mitten im Satz nicht ausdrückbar, und bei Prosa sind das die
meisten Absätze.

Ein Run kann auch eine andere GRÖSSE haben als die Prosa um ihn herum: `StyleOverride` am Run,
dieselbe Notluke, die `Text.StyleOverride` ist. Inline-Code mit 13.5 in einem Absatz mit 16 ist der
Fall, und der Run behält die Zeilenbox des Absatzes: Eine eigene line-height würde darüber und
darunter eine Lücke öffnen, und das ist eine Zeile, kein Run. *Seit 0.2.0-preview.15.*

Ein `Text` ist selbst nie inline: Im Web ist er ein Block, wo auch immer er sitzt, mit seiner eigenen
Zeilenbox in der Höhe, die sein Typo-Stil nennt (*seit 0.2.0-preview.61*). Als Inline-Span in einer
`Box` mit Padding saß er auf der Zeile der Box, deren Strut die Textschrift der Seite ist, und ein
10/15-Label in einer Pille kam 26.5px hoch heraus, wo seine Teile 21 ergeben. Als Block nimmt er die
Breite, die sein Elternteil ihm gibt, wie der `Text` von Flutter unter einer engen Breite, also
liest sich seine Ausrichtung über diese Breite. Ein Satz ist ein `Text` mit `Spans`: mehrere `Text`s
in einem `HtmlElement` nehmen je eine Zeile.

Die FORM ist universell: Ein `NSAttributedString` von Apple trägt ein `.link`-Attribut auf einem
Bereich, ein `Spannable` von Android trägt einen `URLSpan`. Ein Inline-Link ist überall ein Run mit
einem Attribut und kann kein eigener Knoten sein, denn ein eigener Knoten ist gerade das, was die
Zeile bricht.

Der NAME folgt derselben Regel. Apple sagt `link`, Android sagt `URLSpan`, HTML sagt `href`, also ist
`href` das Wort eines Ziels, und die abstrakte Schicht spricht die Sprache keines Ziels
(`Pressable`, nicht "Button"). Es heißt `Destination`, auf `Link` wie auf `TextRun`: was der Wert
IST, nämlich eine Route oder eine URL, in einem Wort, das keinem der drei Ziele gehört.

> **`Spans` wird heute im Web realisiert.** Photon realisiert `Link` (es sammelt Link-Regionen und
> testet sie auf Treffer, wobei es das Ziel an die Navigationsnaht der Shell übergibt), aber nicht
> das Ziel je RUN, also zeichnet ein Absatz mit Inline-Links dort als sein Text, ohne Verlinkung.
> Was fehlt, ist das Hit-Testing je Run, nicht die Bedeutung.

## Die Route, auf der eine Seite liegt

*Seit **0.2.0-preview.13***  <!-- eq:since 0.2.0-preview.13 symbol="class RouteValues" -->

Eine Seite auf `/docs/{slug}` liest den Slug aus ihrem eigenen Kontext:

```csharp
[Page("/docs/{slug}")]
public sealed class DocPage : StatelessComponent, IServerPrefetch
{
    private Doc? _doc;

    [ServerOnly]
    public async Task PrefetchAsync(IServiceProvider services, CancellationToken cancellationToken)
        => _doc = await services.GetRequiredService<IDocs>()
            .FindAsync(services.GetRequiredService<RouteValues>().Param("slug"), cancellationToken);

    public override VisualNode Build(ComponentContext context) =>
        Text(_doc?.Title ?? "Not found", TypeRole.Heading);
}
```

- `context.Route.Param("slug")` in `Build`, `services.GetRequiredService<RouteValues>().Param("slug")`
  in einem Prefetch (der läuft, bevor es einen Kontext gibt, und die Dienste der Anfrage erhält).
- Eine Navigation, die den Seitentyp behält, baut die Komponenten neu, die die Route gelesen haben, und keine andere.
- `context.Route.Query("page")` für den Query-String.
- Nie null; ein Name ohne Treffer antwortet `null`.

`IHttpContextAccessor` funktioniert auch, und es kostet die Seite genau das, was sie write-once macht:
Eine Komponente, die von ASP.NET weiß, ist eine Komponente, die nicht auf Photon laufen kann. Einen
Routenparameter zu lesen ist das Gewöhnlichste, was eine Seite tut, und wenn der Weg dazu
webspezifisch ist, dann gilt "write-once" für das Visuelle und nicht für die Seite.

Die Route wird **vor** dem Prefetch armiert, und das ist der Teil, auf den es ankommt: Eine Seite auf
`/docs/{slug}` lädt *anhand* des Slugs, also kommt eine Route, die nach dem Prefetch ankommt, nach
der einzigen Frage, für die sie da war.

Pro Anfrage, auf einem `AsyncLocal` wie jeder andere Wert pro Anfrage, denn SSR rendert gleichzeitige
Anfragen auf gemeinsam genutzten Instanzen, und ein Slug in einem Feld würde das Dokument eines
Besuchers einem anderen aushändigen.

## In den Baum eintreten und ihn verlassen

*Seit **0.2.0-preview.13***  <!-- eq:since 0.2.0-preview.13 symbol="protected virtual void OnMount()" src="src/eQuantic.UI.Primitives" -->

```csharp
public sealed class LiveRates : StatefulComponent
{
    private IDisposable? _subscription;
    private NetworkState _network;

    protected override void OnMount() =>
        _subscription = _status.Subscribe(state => SetState(() => _network = state));

    protected override void OnUnmount() => _subscription?.Dispose();

    public override VisualNode Build(ComponentContext context) => …;
}
```

Ein Konstruktor kann nicht die Stelle sein, an der gespeicherter Zustand geladen, ein Gerät
abonniert oder eine Anfrage gestartet wird: Der Build eines Elternteils macht jedes Mal **frische**
Instanzen und die Position der Komponente behält die aufbewahrte, also wird alles, was ein Konstruktor startet, erneut für eine
Instanz gestartet, die dann weggeworfen wird. `OnMount` läuft einmal, auf der Instanz, die bleibt.

`OnUnmount` kommt mit ihm statt nach ihm, denn ohne das Zweite ist jeder Mount ein Leck.

Vier Dinge, die man wissen sollte:

- **Geliefert, wenn das Bild endet**, nicht mitten im Build. Ein Hook, der im Build
  liefe, liefe, während sein eigenes Elternteil noch baut, also würde ein `SetState` von dort einen
  halb fertigen Baum mutieren.
- **Das Abgehende unmountet, bevor das Eingehende mountet**: die Reihenfolge, die zwei Komponenten
  erlaubt, eine exklusive Ressource über einen Tausch hinweg zu teilen.
- **Es bedeutet nicht "die Pixel existieren".** Photon hat kein DOM, aus dem Geometrie gelesen werden
  könnte, also könnte ein Hook, der das verspricht, nicht write-once sein. Es bedeutet: Diese
  Komponente ist im Baum, ihr Build ist kurz davor gezeigt zu werden, und ein `SetState` von hier
  plant das nächste Bild, statt mit dem aktuellen zu kämpfen.
- **Ein Bild zeigt, was ein `SetState` gesagt hat.** Ein Bild baut die Komponenten, die ein
  `SetState` markiert hat, also erscheint ein ohne es geändertes Feld erst, wenn etwas anderes seine
  Komponente neu baut, auf jedem Ziel (*Seit 0.2.0-preview.64* auf Photon).

Eine Seiten-WURZEL hat kein Elternteil, das sie mountet: auf Photon ist sie eine Position wie die
anderen und wird gemountet, wenn das erste Bild endet, und im Web mountet die Basis sie bei
Mount/Hydrate.

## Adaptive Shells

Die Shells der Vorlagen ([Erste Schritte](GettingStarted-de#mit-einer-form-anfangen-statt-mit-einer-leeren-seite)) ändern ihr Layout mit dem Fenster, und das ist die Write-once-These, angewandt auf die erste Datei, die eine Anwendung hat.

Eine Vorlage pro Formfaktor würde die Write-once-These in der ersten Datei verleugnen, die eine
Entwicklerin öffnet, also ist dies stattdessen eine `dotnet new`-WAHL auf den beiden Vorlagen. Die
Form lebt in EINER Datei, `AppShell`, und nichts sonst benennt sie: Nativ sagt `Program.cs`
`UseRoot<AppShell>()`, was Sie auch gewählt haben; im Web ist eine Shell eine gewöhnliche
Komponente, die jede Seite komponiert, hat also wie jede andere eine generierte Factory, und eine
Seite schreibt `AppShell("/", …)`. Die Form später zu tauschen ist eine Datei, nie der
Einstiegspunkt.

Die adaptiven Hälften tragen keinen Listener: `AdaptiveNode` hält beide Bäume, der Server schreibt
beide hinter Media Queries (die richtige steht beim ersten Paint auf dem Bildschirm, bevor irgendein
JavaScript läuft), und sobald die Seite hydratisiert ist, behält der Browser die, die ins Fenster
passt, so wie Photon nur diese layoutet: Ein Control steht einmal im Dokument, und die Hälfte, die
das Fenster verbirgt, läuft nicht (*Seit 0.2.0-preview.71*). Ein Fenster, das die Schwelle
überschreitet, zeichnet die andere Hälfte. Weil eine ausgelieferte Seite beim Hydratisieren noch
beide Hälften MOUNTET, läuft alles, was in beiden steht, zweimal, eine Komponenteninstanz an zwei
Stellen. Deshalb baut jede Hälfte ihre eigenen Knoten, und eine Shell hält die Seite und den Header
aus den Hälften heraus und adaptiert nur die Navigation darum herum. Die Seite steht dann einmal im
Baum, an derselben Stelle bei jeder Breite. Ein Screen, der in beiden Hälften stehen muss, behält
seinen Zustand über sie hinweg mit einem `GlobalKey`, wie es die nativen Shells `tabs` und `drawer`
tun (siehe [Write-once-Komponenten](WriteOnceComponents-de#eine-position-die-wandert-globalkey)).

## Eine Position, die wandert: `GlobalKey`

*Seit **0.2.0-preview.71***  <!-- eq:since 0.2.0-preview.71 symbol="class GlobalKey" src="src/eQuantic.UI.Primitives" -->

```csharp
public sealed class AppShell : StatefulComponent
{
    private readonly GlobalKey _screen = new("screen");

    public override VisualNode Build(ComponentContext context)
    {
        var phone = Column(children: [new ActivityScreen { GlobalKey = _screen }]);
        var wide = Row(children: [NavigationRail(Destinations, 0), new ActivityScreen { GlobalKey = _screen }]);
        return AdaptiveNode(phone, expanded: wide);
    }
}
```

Eine Komponente behält ihren Zustand, solange derselbe Typ an derselben Position steht. Ein Screen, der in beiden
Hälften eines `AdaptiveNode` gebaut wird, steht an zwei Positionen, daher fängt ihn ein Fenster, das die Schwelle
überschreitet (ein Telefon, das ins Querformat dreht), neu an. Ein `GlobalKey` macht daraus eine Position:
unter einen anderen Parent im selben Frame gesetzt, wandert die Position mit, samt jeder zustandsbehafteten
Komponente darunter, und für den Umzug wird nichts ab- oder angemeldet. Es ist Flutters `GlobalKey` und
funktioniert auf Photon und im Browser gleich.

- **Die Identität ist die Instanz.** Erzeugen Sie den Schlüssel einmal, in einem Feld der Komponente, die den
  Baum baut, und geben Sie bei jedem Build dieselbe Instanz an den Knoten. Ein in `Build` erzeugter Schlüssel
  ist in jedem Frame ein neuer.
- **Eine Position auf einmal.** Ein Schlüssel an zwei Positionen im selben Frame füllt beide, startet eine davon
  neu und sagt es in der Entwicklung. Eine ausgelieferte Seite, die beim Hydratisieren alle Hälften eines
  adaptiven Knotens hält, ist die Ausnahme: die Position jeder Hälfte gehört ihr allein, bis der Browser eine
  behält.
- **Was wandert, liest dort, wo es landet.** Eine Komponente unter dem Schlüssel liest den Wert der
  `InheritedComponent` über ihrem neuen Platz und hört `OnDependenciesChanged`.
- **Zwischen zwei Hälften desselben Typs braucht es keinen Schlüssel.** Sind beide Hälften dieselbe Komponente,
  behält die auf dem Bildschirm ihre Position über die Schwelle hinweg von selbst.

## Ein Wert für einen Teilbaum

*Seit **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="abstract class InheritedComponent" src="src/eQuantic.UI.Primitives" -->

```csharp
public sealed class Basket(int count, VisualNode child) : InheritedComponent(child)
{
    public int Count { get; } = count;

    protected override bool UpdateShouldNotify(InheritedComponent old) => ((Basket)old).Count != Count;
}

public sealed class BasketBadge : StatelessComponent
{
    public override VisualNode Build(ComponentContext context) =>
        Text($"{context.DependOn<Basket>()?.Count ?? 0}", TypeRole.BodyM);
}
```

Eine Seite, die einen Wert hält, den ihr ganzer Teilbaum liest, reicht ihn nicht durch jeden
Konstruktor auf dem Weg: Sie setzt eine `InheritedComponent` über den Teilbaum, und eine Komponente
irgendwo darunter liest die nächste mit `context.DependOn<T>()`. Wenn die Seite erneut baut und einen
Wert setzt, dessen `UpdateShouldNotify` true antwortet, bauen die Komponenten, die ihn gelesen haben,
im selben Frame erneut, und der Teilbaum dazwischen nicht. `context.Find<T>()` liest einen Wert einmal
und baut nicht erneut, wenn er sich ändert. Eine `StatefulComponent` hört die Änderung in
`OnDependenciesChanged()`, bevor sie baut.

- Bauen Sie das Kind des Werts einmal und behalten Sie es (ein Feld des Zustands der Seite): ein Kind,
  das in jedem Build neu gebaut wird, ist ein neuer Teilbaum und baut alles, was es enthält.
- Auf Photon liest eine Komponente das Theme, die Dichte und die Textskalierung auf dieselbe Weise, so
  dass ein Wechsel der Dichte baut, was die Dichte liest, und nichts sonst.
- Im Web und auf dem Server liest eine Komponente sie auf dieselbe Weise, auch im Browser, und eine
  Navigation, die den Seitentyp behält, baut, was die Route gelesen hat (`context.Route`), und nichts
  sonst. Eine E-Mail wird ohne Baum gebaut, und ihre Suchen antworten null.
- `new Theme(value, child)` gibt seinem Teilbaum ein anderes Theme: eine Komponente darunter liest es aus
  `context.Theme`, eine Komponente daneben liest das der App, und ein neues Theme baut, was es gelesen
  hat. Die Schriften des Texts darunter folgen auf jedem Ziel dem Theme des Teilbaums, wie der nächste
  Abschnitt sagt. Die Größe einer Rolle, die Standardfarbe eines Texts und eine Farbe, die ein Ziel
  selbst für einen Knoten wählt (der Text eines Felds, ein Cursor, der Schatten einer Erhebung), folgen
  weiterhin dem Theme der App.

### Ein Abschnitt mit eigenen Schriften

*Seit **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="EffectiveTypeStyle.Resolve(this eQuantic.UI.Primitives.TextEntry! entry, eQuantic.UI.Primitives.IAppTheme! theme, eQuantic.UI.Primitives.IAppTheme! faces)" src="src/eQuantic.UI.Primitives" -->

Ein Teil des Bildschirms, der in anderer Typografie gelesen wird, hüllt sich in ein Theme, das seine
Schriften nennt, `TextFamily` für Text und `MonoFamily` für Code. Jeder Text darunter, sein Code und die
Komponenten, die darin gebaut werden (ein `CodeBlock`, ein `Spreadsheet`, die Zeilen einer Liste), lesen
sich im Web, auf Photon und in einer E-Mail in diesen Schriften, und keiner Komponente wird eine Schrift
als Argument übergeben. Eine Komponente, die Text misst, ein Code-Editor, der seinen Caret setzt, misst
in der Schrift, in der sie zeichnet.

```csharp
public sealed class PricingTheme(IAppTheme inner) : IAppTheme
{
    public FontFamily? TextFamily => new("Fraunces");
    public FontFamily? MonoFamily => new("Victor Mono");
    // …the rest delegates to inner
}

// in a component's Build
new Theme(new PricingTheme(context.Theme),
    Column(gap: Space.S3, children: [
        Text("Pricing", TypeRole.Heading),
        Text("dotnet add package eQuantic.UI", TypeRole.Caption, mono: true)]))
```

- Ein Text oder eine Rolle, die eine eigene Familie nennt, behält sie.
- Eine Familie, die Dateien mitbringt, wird von der Seite deklariert, die sie benutzt: sie im Theme des
  Abschnitts zu nennen genügt, und eine Seite, die den Abschnitt nicht erreicht, deklariert nichts.
- Das nächste Theme gewinnt, ein Abschnitt in einem Abschnitt liest also in dem inneren. Ein Theme, das
  keine `TextFamily` nennt, setzt die Schrift der Plattform.
- Nichts ändert sich dort, wo ein Abschnitt die Schriften der App selbst nennt: seine Ausgabe ist die,
  die er ohne das `Theme` hatte.
- Eine Brücke, die in einem eigenen Theme gezeichnet wird (`new VisualNodeComponent(node, brand)`), ist im Web ein
  solcher Abschnitt, wie auf Photon: Wo die Schriften ihres Themes von denen der Seite abweichen, trägt ihre Wurzel
  sie, und ihr Text wird in ihnen gesetzt und gemessen. Eine Brücke ohne eigenes Theme wird im Theme der Seite
  gezeichnet.

## Einen Baum ohne Server testen

Eine Komponente ist ein Wert, also kostet es ein Assert und keinen Prozess, über das zu urteilen,
was sie rendert. Der Web-Realisierer ist öffentlich, und die eigenen Tests des Frameworks nutzen
genau dies:

```csharp
using eQuantic.UI.Primitives;
using eQuantic.UI.Web;

var html = HtmlRenderer.RenderNode(
    WebRealizer.Lower(new PriceTag(1999), PhotonTheme.Instance).Render());

html.Should().Contain("R$ 19,99");
```

Drei Schritte, weil jeder eines tut: `Lower(node, theme)` realisiert den Baum, `.Render()` macht aus
dem realisierten Element einen `HtmlNode`, und `HtmlRenderer.RenderNode(...)` schreibt diesen Knoten
als Markup. Bei `.Render()` zu stoppen gibt Ihnen den Knoten, was nützlich ist, wenn die Behauptung
die Struktur betrifft (`.Tag`, `.Attributes`) und nicht den Text, und das wollen die meisten Tests
des Frameworks selbst. Ohne Style-Senke bleiben die Styles inline, und das ist, was man in einem Test
will: Die atomare Klassenform ist für die Seite, und über einen Inhaltshash zu urteilen heißt, über
ein Build-Artefakt zu urteilen.

Zwei Dinge, die das über Geschwindigkeit hinaus bringt. Ein Test kann DENSELBEN Knoten für beide
Realisierer rendern und vergleichen, was jeder mit ihm gemacht hat, und so wird der
Layout-Paritätskontrakt gehalten. Und eine Komponente, die wirft, wird von der Grenze gefangen, also
lässt ein kaputter Teilbaum sein eigenes Assert scheitern, statt die Suite mitzunehmen.
