# Die Styling-Architektur von eQuantic.UI

> 🌐 Diese Seite auf: [English](Styling) · [Português](Styling-pt-BR) · [Español](Styling-es) · [Français](Styling-fr) · **Deutsch**

## Grundphilosophie

**eQuantic.UI** bietet eine **von Flutter inspirierte** Entwicklungserfahrung (DX) und nutzt dabei
die volle Kraft jedes Render-Ziels. Die Styling-Architektur steht auf drei Säulen:

1.  **Abstraktion**: Komponenten schreiben, _was_ gestylt wird, als typisierte C#-Werte, nie als
    CSS-Strings.
2.  **Eine Semantik, zwei Ziele**: Dasselbe Style-Vokabular treibt dp-Werte auf Native (Photon) und
    CSS im Web.
3.  **Performance**: Klassenerzeugung und Deduplizierung zur Build-Zeit, ohne den Mehraufwand einer
    CSS-in-JS-Runtime.

---

## 1. Komponenten stylen: typisiertes C#, keine CSS-Ebene

Das Styling von Komponenten wird vollständig in typisiertem C# geschrieben (`BoxStyle`, `StyleDiff`,
Design-Tokens) und von der **atomaren Style-Engine** abgesenkt: Jede gewöhnliche Deklaration wird zu
EINER deduplizierten atomaren Klasse, byte-identisch zwischen SSR (C#) und Hydration (TS);
Theme-Farben verweisen auf `var(--eq-color-*)`-Custom-Properties. Hover- und Focus-Zustände, die
Adaptivität nach Fenstergrößenklasse, klebende Positionierung und Transforms sind alle Teil des
Vokabulars, ohne jedes JavaScript.

### Eine Klasse zeichnet eine Deklaration

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="uint HashState(" src="src/eQuantic.UI.Web" -->

Eine atomare Klasse wird nach einem Hash ihrer Deklaration benannt, und ein Hash ist kurz, also kann zwei
Deklarationen derselbe Name angeboten werden. Die Seite hält fest, welcher Deklaration jeder Name gegeben wurde,
und ein vergebener Name wird nie geteilt: Die zweite Deklaration nimmt einen anderen. Was eine App aus ihren
Daten zeichnet, die Adresse eines Avatars oder eine berechnete Breite, wird daher nie von der Regel eines
anderen Elements gezeichnet und ändert nie das Aussehen eines anderen. Die id eines Verlaufs in einer
Vektorzeichnung folgt derselben Regel.

Der Browser liest die Namen, die der Server vergeben hat, aus den Styles der Seite, bevor er selbst etwas benennt,
sodass die Seite mit den Klassen hydratisiert, mit denen sie ausgeliefert wurde. An dem, was eine App schreibt,
ändert sich nichts.

### Hover ist abgeleitet, und er gilt nur für den Zeiger

*Seit **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol="MidpointWith" src="src/eQuantic.UI.Primitives" -->

Die Variantenpalette bleibt bei fünf Sub-Tokens; der Hover löst sich durch ABLEITUNG auf:
`VariantColors.Hover` ist die Kanalmitte von `Base` → `Pressed` (`ColorToken.MidpointWith`, dieselbe
Farbe, auf der `color-mix(in srgb, Base 50%, Pressed)` landet), und stille Varianten hovern auf
`SurfaceSubtle`. Komponenten schreiben ihn als gewöhnlichen `BoxStyle.Hover`-Diff, beide Realisierer
wussten also schon, wie man ihn malt: das Web als atomare `:hover`-Regel, Photon über die
Zeiger-Pipeline.

Zwei Regeln reiten in der Ausgabe selbst mit. Jede atomare `:hover`-Regel wird in
`@media (hover: hover)` gehüllt, sodass der klebende, emulierte Hover eines Touch-Browsers keine
Regel findet, und das Gate hüllt die Regel, nie den Hash, sodass SSR und Hydration weiterhin
identische Klassenstrings vergleichen. Und auf Photon wird der Hover nach der POSITION des Knotens als KETTE
alles dessen verfolgt, was unter dem Zeiger liegt, denn CSS' `:hover` trifft jeden Vorfahren: Den
Auslöser eines Tooltips zu hovern hovert auch den Tooltip, und ein Komponenten-Neuaufbau, der jede
Knoteninstanz ersetzt, behält den Hover, den er neu gemalt hat.

### Eine Farbe, die eine Komponente ableitet, läuft im Browser

*Seit **0.2.0-preview.60***  <!-- eq:since 0.2.0-preview.60 symbol="TwinIsDataAttribute" src="src/eQuantic.UI.Primitives" -->

Der Browser hält eine `Color` als reine Daten, `{ r, g, b, a }`, weil die Styles der Runtime, das
generierte Design System und ein Hydration-Payload alle eine ohne Konstruktor erzeugen. Der
browserseitige Code einer Komponente schreibt sie weiterhin als C#: `Brand.WithOpacity(0.8f)`,
`a.MidpointWith(b)`, `new Color(…)`, `default(Color)`, `$"{color}"` und eine Methodengruppe wie
`Func<float, Color> fade = Brand.WithOpacity`. eqc senkt jede davon auf die `Color` der Runtime ab,
und der Text ist der Record-Text, den .NET schreibt,
`Color { R = 248, G = 113, B = 113, A = 204 }`. Ein ausgerichtetes Interpolationsloch, eines mit Format und `string.Format` schreiben denselben Text, ausgerichtet, und ein `Curve` ebenso (*Seit 0.2.0-preview.64*).

Ein eigener Typ der Anwendung mit dem Namen `Color` wird als der der Anwendung gebaut, nicht als der
des Vokabulars.

### Eine Kurve, die eine Komponente baut, läuft im Browser

*Seit **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="[TwinIsData(" src="src/eQuantic.UI.Primitives/Theme/Tokens.cs" -->

Eine `Curve` ist im Browser ebenfalls reine Daten, `{ x1, y1, x2, y2 }`, wo auch immer der Browser
einer begegnet: ein Preset, die Kurve einer Bewegungsrolle, das Easing einer Transition, eine Kurve,
die eine Komponente baut, eine Kurve im Zustand einer Seite. Der browserseitige Code einer Komponente
liest und baut eine Kurve also so, wie C# es tut: `Curve.Standard.X1`, `Motion.Press.Curve`,
`new Curve(0.2f, 0.9f, 0.3f, 1.25f)` als `Easing` eines `TransitionSpec`, `==`, `with`, eine
Dekonstruktion und `$"{curve}"`, was `Curve { X1 = 0.2, Y1 = 0, X2 = 0, Y2 = 1 }` druckt, wie .NET es
tut.

```csharp
var easing = new Curve(0.2f, 0.9f, 0.3f, 1.25f);
var style = new BoxStyle
{
    Transition = new TransitionSpec(StyleChannels.Colors, 150) { Easing = easing },
};
```

Der Evaluator bleibt auf dem Server und in den nativen Shells. Eine Web-Transition ist eine
CSS-Timing-Funktion, der Browser wertet die Kurve also selbst aus, und eine Komponente, die
`curve.Ease(t)` oder `CurveEvaluator.Ease(curve, t)` aufruft, lässt den Build mit `EQ2010`
scheitern. Geben Sie die Kurve einem `TransitionSpec`, oder rufen Sie den Evaluator aus Servercode
auf.

### Ein Zustand ändert jedes Mitglied des Styles

*Seit **0.2.0-preview.60***  <!-- eq:since 0.2.0-preview.60 symbol="sealed record StyleDiff" src="src/eQuantic.UI.Primitives" -->

Ein `StyleDiff` ist, wie eine Box aussieht, während ein Zustand aktiv ist: `BoxStyle.Hover` unter dem
Zeiger und `BoxStyle.Focus` und `BoxStyle.Pressed`, während ihr Control fokussiert oder gedrückt ist
(siehe unten). Jedes Mitglied, das er setzt, gilt, im Web und auf Photon, und jedes Mitglied, das er
ungesetzt lässt, behält den Wert der Basis.

```csharp
Box(new BoxStyle
{
    Background = theme.Surface,
    Elevation = 1,
    Shadows = [new ShadowSpec(0, 12, 30, -12, glow)],
    Transition = new TransitionSpec(StyleChannels.Transform | StyleChannels.Shadow),
    Hover = new StyleDiff
    {
        Transform = Transform2D.Translate(0, -2),
        Elevation = 3,
        Shadows = [new ShadowSpec(0, 16, 36, -12, glow)],
    },
}, content)
```

Diese Karte hebt sich unter dem Zeiger um 2dp und vertieft ihr Glühen, und gleitet in beide
Richtungen. Was jedes Mitglied tut, während der Zustand aktiv ist:

- `Background`, `Border`, `Opacity` und `BackdropBlur` ersetzen die der Basis.
- `Transform` ersetzt das `Transform` der Basis, so wie eine CSS-Regel `transform` ersetzt: Eine
  Karte, die im Ruhezustand gedreht ist und beim Hover angehoben wird, nennt beide in ihrem Hover,
  `Transform2D.Rotate(2).WithTranslate(0, -2)`, und `Transform2D.Scale(1)` macht das des
  Ruhezustands rückgängig.
- `Elevation` und `Shadows` ändern ihren Teil EINER Schattenliste, und der Rest der Liste bleibt: die `Shadows` des
  Zustands ersetzen die der Box, und die Schatten der Elevation bleiben
  ([Die Schatten einer Box](#die-schatten-einer-box)). Ein Zustand, der nichts zu zeichnen lässt, schreibt eine Liste,
  die nichts zeichnet.
- Ein `Background` ist die ganze Füllung der Box: siehe [Ein Zustand, der eine Füllung setzt](#ein-zustand-der-eine-füllung-setzt).

Ein Schatten ohne Versatz, Weichzeichnung oder Spreizung zeichnet nichts, er bleibt also auf beiden
Zielen aus der Liste. Unter einer `Transition` gleiten beide Ziele die Deckkraft, das Transform, die
Farben und jeden Schatten, die eigenen eingeschlossen, und ein Schatten, den ein Zustand hinzufügt
oder wegnimmt, blendet ein oder aus (Photon seit 0.2.0-preview.61). Eine angehobene Box nimmt auch
ihre Trefferfläche mit, im Web wie jedes CSS-Transform und auf Photon ebenso, sodass ein Zeiger, der
auf dem Rand ruht, von dem sich die Box wegbewegt, sie anheben und wieder fallen lassen kann. Halten
Sie eine Hebung klein, oder legen Sie den Hover auf eine Box, die sich nicht bewegt.

`StyleDiff` ist eine Klasse: Ein Mitglied eines Zustands liest sich als `Hover!.Background`, und
eine Box, die keinen Zustand deklariert, trägt an seiner Stelle ein null.

#### Ein Zustand ändert auch Ecken und Größe

*Seit **0.3.0-preview.4***  <!-- eq:since 0.3.0-preview.4 symbol="public CornerRadii? CornerRadius { get; init; }" src="src/eQuantic.UI.Primitives/Nodes/StyleDiff.cs" -->

`CornerRadius`, `Width` und `Height` sind ebenfalls Mitglieder eines `StyleDiff`. Was jedes tut und wie es gleitet, steht
unter [Ein Zustand ändert Form und Größe einer Box](FieldsAndStyles-de#ein-zustand-ändert-form-und-größe-einer-box).

### Druck und Fokus eines Controls

*Seit **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="public StyleDiff? Pressed" src="src/eQuantic.UI.Primitives" -->

Ein Hover, ein Druck und ein Tastaturfokus geschehen einem CONTROL, dem `Pressable`, also gelten `Hover`,
`Pressed` und `Focus` für jede Box innerhalb des Controls, bis zu einem darin verschachtelten Control,
während es gehovert, gedrückt oder fokussiert ist: die Fläche und alles darin, was sagt, wie es dann
aussieht, wie ein Pfeil, der sich bewegt, während der Button gehovert ist und der Zeiger auf seiner
Beschriftung liegt. Eine Box außerhalb jedes Controls hovert selbst.

```csharp
Pressable(Box(new BoxStyle
{
    Background = theme.Surface,
    Elevation = 2,
    Transition = new TransitionSpec(StyleChannels.Transform, Motion.BaseMs),
    Pressed = new StyleDiff { Transform = Transform2D.Scale(0.985f) },
    Focus = new StyleDiff { Background = theme.SurfaceSubtle },
}, label), onPressed: save)
```

Dieses Control drückt auf 98,5% ein und zurück und nimmt unter dem Fokus der Tastatur eine ruhigere Füllung an, auf beiden
Zielen. Die Regeln:

- Wenn Zustände zusammentreffen, schlägt ein Druck einen Fokus und ein Fokus einen Hover, Mitglied
  für Mitglied, in der Reihenfolge, die der Interaktionsvertrag des Design Systems gibt. Eine
  gedrückte Füllung ist der `Background` des `Pressed`-Diffs der Box, die sie füllt, und folgt darum
  derselben Reihenfolge wie der Rest des Diffs.
- Der Fokusring wird neben den Schatten der Box gezeichnet: Ein angehobenes oder glühendes Control
  behält seine Elevation und sein Glühen, während es den Fokus hat.
- Ein `Simulated`-Druck oder -Fokus zeichnet, was ein echter zeichnet, den Ring eingeschlossen.
- Druck und Fokus eines Controls enden an einem darin verschachtelten Control: Eine gedrückte Zeile
  lässt den Button darin, wie er ist, ein gedrückter Button lässt die Zeile, wie sie ist, und ein
  `Simulated`-Bild der Zeile zeigt nur die Zeile.
- In einem Control ist der Hover der des Controls. Eine Box in einem deaktivierten Control hovert
  weiterhin selbst.
- Ein Control, dessen Boxen keine gedrückte Füllung deklarieren, behält seine eigene Füllung,
  während es gedrückt ist.
- Eine Transition, die die Fläche deklariert, ist ihre eigene: Das Einblenden der gedrückten Füllung
  ist eine Voreinstellung, die eine `Transition` an der Box überschreibt, sodass ein Druck, der
  skaliert, gleitet.
- Ein deaktiviertes Control zeigt keinen Druck und keinen Fokus, auf beiden Zielen: nicht, wenn es
  deaktiviert wurde, während es gehalten war, nicht in einem `Simulated`-Bild und nicht, wenn ein
  aktiviertes Control um es herum gedrückt ist.

Wo die Ziele sich unterscheiden: Photon hat keine gehaltene Taste, eine Taste aktiviert ihr Control
beim Hinuntergehen, ein `Pressed`-Diff zeigt sich für eine gehaltene Taste also nur im Web.

`Focus` folgt dem Fokus des Controls, nicht dem eigenen `:focus-visible` der Box, das eine Box nie
hat.

#### Ein deaktiviertes Control, und ein Control aus mehreren Knoten

*Seit **0.3.0-preview.4***  <!-- eq:since 0.3.0-preview.4 symbol="public bool Disabled { get; init; }" src="src/eQuantic.UI.Primitives/Nodes/Control.cs" -->

Auch eine Box in einem deaktivierten Control zeigt keinen Hover. Ein Control aus mehreren Knoten, etwa Beschriftung und
Box eines Feldes, sagt mit `Control`, dass es eines ist ([Ein Control aus mehreren Knoten](Interaction-de#ein-control-aus-mehreren-knoten)).

### Eine Farbe, die der Text darin erbt

*Seit **0.2.0-preview.69***  <!-- eq:since 0.2.0-preview.69 symbol="public ColorToken? Foreground" src="src/eQuantic.UI.Primitives" -->

`BoxStyle.Foreground` ist die Farbe, die Text, Icons, Vektoren und Spinner in einer Box annehmen, wenn sie keine
eigene nennen, Flutters `DefaultTextStyle` und `IconTheme`. Der Diff eines Zustands kann sie ändern, also
werden eine Beschriftung und ihr Pfeil zusammen heller:

```csharp
Pressable(Box(new BoxStyle
{
    Background = theme.Surface,
    Foreground = theme.TextSecondary,
    Hover = new StyleDiff { Foreground = theme.TextPrimary },
}, Row(gap: Space.S2, children: [
    Text("Read the docs", TypeRole.Label),
    Icon(Icons.ChevronRight, 16),
])), onPressed: open)
```

Es entscheidet die nächste Box darüber, die eine angibt, und ohne eine ist der Text das `TextPrimary` des
Themes. Eine `Color`, die der Text oder das Icon nennt, ist seine eigene und bleibt. Im Web
schreibt ein Text ohne Farbe keine und erbt sie, wie es ein Icon tut.

`Transform2D.FractionalTranslate(x, y)` verschiebt eine Box um Bruchteile ihrer eigenen Größe, Flutters
`FractionalTranslation`: `-1.3` sind 130 % ihrer Breite nach links, wie breit sie auch ist, also kann ein
Streifen außerhalb des Buttons beginnen, den er beim Hover überquert. Es addiert sich zur Verschiebung in
Einheiten.

### Das Aussehen, das der Inhalt erbt

*Seit **0.2.0-preview.73***  <!-- eq:since 0.2.0-preview.73 symbol="public ContentStyle? Content" src="src/eQuantic.UI.Primitives" -->

`BoxStyle.Content` ist ein `ContentStyle` (`Role`, `Type`, `MaxLines`, `Align`, `IconSize`): was ein `Text` und ein `Icon`
in einer Box annehmen, wenn sie nichts Eigenes nennen, neben `Foreground`, Flutters `DefaultTextStyle` und `IconTheme`.
Zwei `ContentStyle`-Werte werden Member für Member zusammengeführt (`ContentStyle.Merge(under, over)`), eine Box, die
nur `MaxLines` angibt, behält also das `Role` der Box darum herum.

```csharp
Box(new BoxStyle
{
    Content = new ContentStyle { Role = TypeRole.Label, MaxLines = 1, IconSize = 16 },
}, Row(gap: Space.S2, children: [
    "Read the docs",                       // a string is a node: a Text naming nothing
    Icon(Icons.ChevronRight),
]))
```

Es entscheidet die nächste Box, die einen Member angibt, und ohne eine ist ein Text `BodyL`, ohne Zeilenlimit, am
Anfang ausgerichtet, und ein Icon ist 24 dp groß. Ein Text, der
sein eigenes `Role` nennt, behält den Typ dieser Rolle ganz. Deshalb sind `Text.Role`, `Text.MaxLines`, `Text.Align`
und `Icon.Size` optional.

Ein `string` wird implizit zu einem Knoten, einem `Text`, der nichts nennt, daher funktioniert `Column(children: ["Title"])`
und eine Komponente, die ihren Inhalt als Knoten nimmt, liest weiterhin `Button("Save")` mit dem Aussehen der Box, in der sie steht.

### Ein Header, unter dem der Inhalt scrollt

*Seit **0.2.0-preview.61***  <!-- eq:since 0.2.0-preview.61 symbol="ScrolledThreshold" src="src/eQuantic.UI.Primitives" -->

```csharp
new Pinned(header)
{
    Float = true,
    ScrolledStyle = new StyleDiff
    {
        Background = theme.Surface,
        Elevation = 2,                  // Flutters scrolledUnderElevation
        BackdropBlur = 24,
    },
    Transition = new TransitionSpec(StyleChannels.Colors | StyleChannels.Shadow),
}
```

Jedes Mitglied von `ScrolledStyle` gilt, im Web und auf Photon, solange die Fläche, an die sich der
Header heftet, über `Pinned.ScrolledThreshold` (8dp) hinaus gescrollt ist. Ein Header zeichnet nichts Eigenes, der Diff gibt also alles an, was er zeigt. Unter der `Transition` des Headers
gleitet er auf beiden Zielen ein und aus.

Die Fläche ist die, an die sich `position: sticky` heftet: die nächste `ScrollView` um den Header,
oder die Seite, wenn er in keiner ist. Ein Header in einem scrollenden Panel folgt dem Panel, nicht
dem Fenster. Auf Photon scrollt die Seite selbst nie, ein Header außerhalb jeder `ScrollView` ist dort
also nie gescrollt.

#### Die Haarlinie unter einem gescrollten Header

*Seit **0.3.0-preview.4***  <!-- eq:since 0.3.0-preview.4 symbol="public static Border Only(BorderSides sides" src="src/eQuantic.UI.Primitives/Nodes/Border.cs" -->

Die Haarlinie eines Headers ist ein `Border` an seiner Unterseite, der Kante, unter der der Inhalt scrollt, angegeben im
`ScrolledStyle`:

```csharp
ScrolledStyle = new StyleDiff
{
    Background = theme.Surface,
    Border = Border.Only(BorderSides.Bottom, 1, theme.Border),
}
```

### Was in einem Header liegt, der scrollt

*Seit **0.2.0-preview.70***  <!-- eq:since 0.2.0-preview.70 symbol="StyleDiff? Scrolled { get; init; }" src="src/eQuantic.UI.Primitives" -->

`BoxStyle.Scrolled` ist das Aussehen einer Box in einem `Pinned`-Header, solange dieser Header gescrollt
ist, ab dem Moment, in dem sein eigener `ScrolledStyle` gälte. So tauscht ein Header aus, was er zeigt,
während die Seite scrollt, gleitend und ohne etwas neu zu bauen. Ein Website-Header mit einem großen
Abzeichen oben auf der Seite, das einem kleinen Zeichen mit dem Markennamen Platz macht, sobald die
Seite gescrollt ist:

```csharp
var glide = new TransitionSpec(StyleChannels.Opacity | StyleChannels.Transform, Motion.BaseMs);

Pinned(Link("/", Stack(Alignment.CenterStart, children: [
    Box(new BoxStyle
    {
        Transition = glide,
        Scrolled = new StyleDiff { Opacity = 0, Transform = Transform2D.Scale(0.6f) },
    }, badge),
    Box(new BoxStyle
    {
        Opacity = 0,
        Transition = glide,
        Scrolled = new StyleDiff { Opacity = 1 },
    }, markAndName),
]), label: "Home"))
```

Beide Ebenen werden gezeichnet, übereinander, und jede sagt, wie sie gescrollt aussieht; die eigene
`Transition` der Box lässt den Tausch in beide Richtungen gleiten, im Web und auf Photon. Die Regeln:

- Es entscheidet der NÄCHSTE Header um die Box. Eine Liste mit eigenem angehefteten Gruppen-Header in
  einer angehefteten Leiste folgt der Liste und nicht der Seite. Im Web gilt das für einen Header, der
  in einem anderen steckt; eine dritte Ebene, die noch einmal wechselt, geht über das hinaus, was eine
  CSS-Regel sagen kann, und Photon folgt dem nächsten Header in jeder Tiefe.
- Eine Box außerhalb jedes Headers zeigt ihr `Scrolled`-Diff nie. Ein Header, der nichts an sich selbst
  gestaltet, wird trotzdem verfolgt.
- Die Zustände eines Steuerelements liegen darüber: der Stil der Box selbst, dann `Scrolled`, dann `Collapsed`
  (der nächste Abschnitt), dann `Hover`, `Focus` und `Pressed`, Mitglied für Mitglied. Ein Link in einem Header, der beim Scrollen
  dunkler wird, leuchtet unter dem Zeiger trotzdem auf.
- Eine auf `Opacity = 0` ausgeblendete Ebene ist weiter da, um gedrückt zu werden, und wird weiter
  vorgelesen: Legen Sie beide Ebenen in denselben Link, wie oben, damit jede an denselben Ort führt,
  unter einem Namen.

### Eine Box, die dem Einklappen ihres Headers folgt

*Seit **0.3.0-preview.2***  <!-- eq:since 0.3.0-preview.2 symbol="StyleDiff? Collapsed" src="src/eQuantic.UI.Primitives" -->

`BoxStyle.Collapsed` ist das Aussehen einer Box, wenn der Header um sie eingeklappt ist, und die Box blendet in dem
Maß dorthin über, wie weit der Header eingeklappt ist. Ein Header klappt ein, wenn sein `Pinned.CollapseExtent`
über null liegt: Er scrollt um so viele Punkte weg und heftet sich dann an, und sein Anteil läuft von 0 in Ruhe
bis 1, sobald er angeheftet ist. Eine `SliverPersistentHeader` und eine `SliverAppBar` schreiben dieses `Pinned`
für dich ([Listen und Daten](ListsAndData-de#sliverpersistentheader-slivermainaxisgroup-und-sliverappbar-header-die-sich-anheften-und-einklappen)), und ein eigener Header wird so geschrieben, ein 200 hoher Header, der seine
letzten 56 Punkte anheftet:

```csharp
Pinned(
    Box(new BoxStyle
    {
        Height = SizeValue.Fixed(200),
        Background = theme.Surface,
        Collapsed = new StyleDiff { Elevation = 2 },                    // gains its shadow as it collapses
    }, Box(new BoxStyle
    {
        Collapsed = new StyleDiff { Opacity = 0, Transform = Transform2D.Translate(0, 108) },   // the cover fades and drops
    }, cover)),
    offset: 0,
    collapseExtent: 144)
```

Die Überblendung folgt dem Scrollen Frame für Frame im Web und auf Photon, ohne dass etwas neu gebaut wird. Die Regeln:

- **Die Reihenfolge** ist der Stil der Box selbst, dann `Scrolled`, dann `Collapsed`, dann `Hover`, `Focus` und
  `Pressed`, Mitglied für Mitglied. Eine Leiste, die beim Einklappen einen Schatten bekommt, leuchtet unter dem
  Zeiger trotzdem auf.
- **Sie geht vom eigenen Wert der Box aus**, für jedes Mitglied, das sie nennt, nicht vom gescrollten. Ein Mitglied,
  das `Scrolled` und `Collapsed` nennen, erhält die Überblendung des Einklappens.
- **Sie verweigert ein `Background`, das keine einfache Farbe ist, und einen Rand in anderer Form als den der Box**,
  dort, wo der `BoxStyle` geschrieben wird, mit einer `ArgumentException`, die das Mitglied nennt: Ein Verlauf, ein
  Muster oder Schichten blenden nicht zwischen zwei Aussehen über, und die Breite eines Rands verschiebt das Layout,
  wo ein Einklappen nur das Zeichnen verschiebt.
- **Der NÄCHSTE einklappende Header entscheidet.** Ein Header, der nichts einklappt, reicht den ihn umgebenden
  durch, die in eine einklappende Leiste angeheftete Toolbar folgt also weiter der Leiste. (`Scrolled` folgt dem
  nächsten Header, was er auch einklappt.) Eine Box in keinem einklappenden Header zeigt ihr `Collapsed`-Diff nie.
- **Ein Mitglied, das `Collapsed` nennt, gleitet nicht.** Die `Transition` der Box lässt es aus, sonst hinge der
  Wert jedes Frames dem Scrollen hinterher; ein Hover auf demselben Mitglied springt aus demselben Grund.
- **Eine auf `Opacity = 0` ausgeblendete Ebene ist weiter da, um gedrückt zu werden, und wird weiter gelesen**, wie die von `Scrolled`.
- Eine auf dem Server gerenderte Seite zeigt das Aussehen in Ruhe, und der Browser korrigiert es auf das
  wiederhergestellte Scrollen vor dem ersten Zeichnen.

Flutter baut einen einklappenden Header bei jedem Scroll-Frame aus seinem `shrinkOffset` neu. Hier wird das
Aussehen deklariert und nichts neu gebaut. Eine Kurve, die nicht linear ist, oder ein anderes Kind bei einer
Schrumpfung wird nicht angeboten: Zwei Ebenen mit gegenläufiger Deckkraft leisten das Zweite, wie das
`Scrolled`-Beispiel oben.

### Was obenauf liegt

*Seit **0.2.0-preview.23***  <!-- eq:since 0.2.0-preview.23 symbol="ChromeLayer" src="src/eQuantic.UI.Web" -->

Photon malt in KINDREIHENFOLGE: Ein späteres Geschwister liegt obenauf, und es muss nichts gesagt
werden. CSS hört in dem Moment auf, so zu arbeiten, in dem Boxen Stapelkontexte erwerben, also
buchstabiert der Web-Realisierer aus, was Native umsonst gibt, in den eigenen Worten des Design
Systems, nie in denen von CSS.

**`Elevation` entscheidet, was darüber liegt, nicht nur, wie tief der Schatten ist.** Ein Schatten
und sonst nichts wäre ein halber Satz: Eine erhobene Fläche, die alles
überdeckt, was nach ihr gemalt wird, ist nicht erhoben. Die Stufen 1 bis 5 sind die INHALTSEBENE, und
sie sind die einzigen Zahlen, die eine Autorin schreibt.

**Chrome ist eine Ebene, keine erhobene Karte.** Alles Angeheftete (ein `Pinned`-Header, schwebend
oder im Fluss) sitzt über jeder Inhaltselevation, nie auf einer eigenen Stufe, denn das wäre eine
Zahl, die mit anderen Zahlen konkurriert: Geben Sie der Elevation den Bereich 1 bis 5, und eine
bloß erhobene Karte würde den Header im Stapel überbieten und geradewegs darüber scrollen.

Darum hat `Pinned` kein `Layer` und wird nie eines haben. Ein z-index ist CSS-Vokabular, und von
einer Autorin, die eines wählen muss, wird verlangt zu wissen, welche Zahlen alles andere gewählt
hat. Die Elevation sagt *wie hoch*, der Realisierer entscheidet *wie das geschrieben wird*, und
Chrome liegt nicht auf derselben Skala wie der Inhalt.

Eine Ausnahme von *eine Deklaration, eine Klasse*, und es ist überhaupt keine, sobald sie benannt ist:
Ein **Herstellerpräfix ist keine eigene Deklaration**, es ist dieselbe, für eine andere Engine
geschrieben. Das Paar teilt eine Klasse, deren Regel beide nennt, die Standardeigenschaft zuletzt.
Allein in einer Regel wird `-webkit-backdrop-filter` ganz von einer Engine verworfen, die nur den
Standardnamen nimmt (`insertRule` lässt in Chromium eine LEERE Regel zurück, gemessen), also würde
die Klasse berechnet, gehasht, ausgegeben, auf das Element gesetzt und täte nichts. *Seit
0.2.0-preview.21.*

**Eine atomare Klasse ist der schwächste Selektor, den es gibt.** Eine Klasse ist Spezifität (0,1,0),
also überbietet jede Regel des generierten Stylesheets, die ein Element nennt (`.eq-spinner rect` ist
(0,1,1)), die Klasse, die ein Knoten trägt. Das macht die Einschränkung einseitig: Das generierte
Stylesheet darf nie eine Eigenschaft deklarieren, die ein Knoten atomar tragen kann, und eine
**Kurzschreibweise zählt**, weil sie jede Langform schreibt, die sie auslässt.

Der Spinner ist der gemessene Fall. Seine acht Balken tragen je ihr eigenes negatives
`animation-delay`, und diese Phase IST die Drehung; ein Einblenden daneben, geschrieben als
`animation: eq-spinner-fade 800ms linear infinite`, würde stillschweigend
`animation-delay: 0s` über alle acht schreiben, und der serverseitig gerenderte Ring würde an seinem
Platz pulsieren, statt sich zu drehen. Darum steht diese Regel in Langformen, und eine Wache
behauptet, dass nichts außer Reduce Motion den Verzug eines Balkens deklariert. Dieselbe Form wie das
Herstellerpräfix oben: Die Klasse wird berechnet, gehasht, ausgegeben, auf das Element gesetzt, und
etwas anderes gewinnt.

#### Eine angeheftete Kopfzeile unter Photon

*Seit **0.2.0-preview.80***  <!-- eq:since 0.2.0-preview.80 symbol="ReturnToDocument" src="src/eQuantic.UI.Native.Components" -->

Unter Photon wird eine angeheftete Kopfzeile nach den übrigen Kindern ihres Elternelements gemalt, und
eine schwebende nach diesen: Sie liegt über den Zeilen, die darunter scrollen, und nimmt die Drücke auf ihr
an. Ihre Bedienelemente behalten ihren Platz für Tab, ihre Tastenkürzel den ihren für eine
Tastenkombination und ihre Live-Regionen den ihren für alle, die zuhören.

### Die Code-Schrift

*Seit **0.2.0-preview.7***  <!-- eq:since 0.2.0-preview.7 symbol="eq-font-mono" -->

Ein nicht proportionaler Lauf (ein `Text` mit `Mono`, ein reicher Lauf, ein `CodeBlock`) zeichnet in der
`MonoFamily` des Themes, in dem er steht, und im Monospace-Stapel der Plattform, wenn dieses Theme keine
nennt. Ihre eigene Code-Schrift nennen Sie im Theme, in C#, und Sie schreiben dafür kein CSS:

```csharp
public FontFamily? MonoFamily => new("JetBrains Mono");   // in Ihrem IAppTheme
```

Ein Abschnitt, der in ein eigenes Theme gehüllt ist, `new Theme(value, child)`, setzt seinen Code in der
`MonoFamily` dieses Themes; [Write-once-Komponenten](WriteOnceComponents-de) zeigt es. Eine Familie, die
Dateien mitbringt, wird von der Seite deklariert, die sie benutzt.

Der **Messer liest dieselbe Schrift**, und das ist kein Implementierungsdetail, das Sie ignorieren
können, wenn Sie einen Code-Editor ausliefern: `CodeEditor` setzt seinen Caret aus einem gemessenen
Spaltenvorschub, in einer Schrift zu messen und in einer anderen zu zeichnen setzt den Caret also neben
das Zeichen, auf dem er steht, statt darunter. Er misst in der Schrift des nächsten Themes über dem
Editor.


Die vollständige Engine (Gesetze, Pseudozustände, Größenklassen, das generierte Stylesheet) ist in
[DesignSystem](DesignSystem-de) dokumentiert. Das abstrakte Vokabular selbst (`Box`, `Row`/`Column`,
`Grid`, `Stack`, …) ist in [Write-once-Komponenten](WriteOnceComponents-de) dokumentiert.

### Theming = ein `IAppTheme` bereitstellen

Themes sind ebenfalls typisiertes C# (Farben als Hell-/Dunkel-Paare von `ColorToken`, Typo-Rollen,
Formskala, Elevation), in einer Zeile gewählt und von SSR zum Client gebrückt:

```csharp
builder.Services.AddUI(options =>
{
    options.ScanAssembly(typeof(Program).Assembly)
           .UseTheme(PhotonTheme.Instance);          // oder MaterialTheme.FromSeed(color)
});
```

Zwei Implementierungen werden ausgeliefert: **PhotonTheme** (die Voreinstellung) und
**MaterialTheme** (echtes Material 3, dynamische Farbe aus einem Saatwert eingeschlossen). Tauschen
Sie das Theme, und jede Komponente trägt die neue Marke, Server und Client, Web und Native. Das
Umschalten zwischen hell und dunkel zur Laufzeit ist ein Dienst (`IThemeController`); siehe
[DesignSystem](DesignSystem-de).

Ein Theme beantwortet auch, womit ein **Diagramm** Daten zeichnet: `IAppTheme.Data` ist eine
`DataPalette`: acht Serienfarben in fester Reihenfolge (Identität), eine sequenzielle Rampe eines
einzigen Farbtons (Größe), ein divergierendes Paar auf neutraler Mitte (Polarität), vier
reservierte Statusstufen (Zustand) und ein Grau zum Zurücknehmen. Sie ist auf eine validierte
Referenzpalette voreingestellt, sodass ein Theme, das nie an Diagramme gedacht hat, dennoch eine
korrekt bereitstellt; ein Theme mit Markenrampen überschreibt `Data` und hält das Ergebnis an dasselbe
Audit, `PaletteAudit` (OKLab-Helligkeit und -Chroma, Trennung für Farbsehen, Kontrast), und das ist,
was eine Palette sicher änderbar macht. Eine neunte Serie wird mit Namen abgelehnt, nie mit einem
generierten Farbton versehen. Der Plan dahinter ist `docs/CHARTS-PLAN.md` im Repository.

#### Und wann man NICHT nach einem Token greift

Ein Token INVERTIERT mit dem Modus, und das ist sein ganzer Sinn, und darum sollte fast alles eines
sein. Die Ausnahme ist also alles, dessen Bedeutung nicht invertiert.

Der Fall, der das gefunden hat: ein Glanzlicht auf einer Blase, mit `TextInverse` gemalt, weil das im
hellen Modus weiß ist und ein Glanzlicht weiß ist. Im dunklen Modus ist dasselbe Token marineblau,
also zeichnete die Anwendung genau dort einen dunklen Fleck, wo eine Spiegelung hingehört. **Licht
ist ein ausdrückliches Weiß, nie ein Token**: Eine Spiegelung ist Licht und nicht Vordergrund, und
Licht wird nicht dunkel, wenn die Oberfläche es wird. Dieselbe Begründung deckt einen Schatten, der
dunkel bleiben muss, und eine Markenfarbe, die ein Unternehmen nach Sonnenuntergang nicht umstylt.

---

### Ein Rand an einigen Kanten

*Seit **0.2.0-preview.13***  <!-- eq:since 0.2.0-preview.13 symbol="enum BorderSides" -->

Ein Rand liegt innerhalb der Box, und das Kind auch: Die Box hält ihr Kind innerhalb ihres Paddings
und ihres Randes an den Seiten, an denen der Rand gezeichnet wird, und eine Box, die ihr Kind
umschließt, zählt beides in ihre Größe, auf beiden Zielen.

Keines davon ist ein `Divider`. Ein `Divider` ist ein Geschwister **zwischen** zwei Dingen; diese
gehören der Box selbst, und einen als `Row` zu zeichnen, die eine Ein-dp-`Box` umhüllt, ist eine
Layout-Lüge über das, was das Design meinte.

`Start` und `End` statt `Left` und `Right`, wie bei `EdgeInsets`: Sie spiegeln in einer
Rechts-nach-links-Lesung, und ein Akzentbalken, der links bleibt, wenn der Text in die andere
Richtung fließt, ist auf der falschen Seite davon.

#### Der Rand ist ein einziger Wert

*Seit **0.3.0-preview.4***  <!-- eq:since 0.3.0-preview.4 symbol="public static Border Only(BorderSides sides" src="src/eQuantic.UI.Primitives/Nodes/Border.cs" -->

`BoxStyle.Border` ist ein `Border`: vier Seiten, Anfang, oben, Ende und unten, jede ein `BorderSide(Width, Color, Line)`
mit ihrer Breite in dp. Eine Seite der Breite 0 ist keine Seite.

```csharp
new BoxStyle { Border = new Border(1, theme.Border) }                                    // alle Seiten, durchgezogen
new BoxStyle { Border = new Border(1, theme.BorderStrong, BorderLine.Dashed) }           // eine Ablagefläche
new BoxStyle { Border = Border.Only(BorderSides.Top, 1, theme.Border) }                  // eine Linie über einem Abschnitt
new BoxStyle { Border = Border.Only(BorderSides.Start, 3, theme.Colors(Variant.Primary).Base) }   // ein Akzentbalken an einem Hinweiskasten

var line = new BorderSide(1, theme.Border);
new BoxStyle { Border = new Border(line, line, line, new BorderSide(2, theme.BorderStrong)) }   // Anfang, oben, Ende, unten
```

- **Wo sich die Seiten treffen.** Jede Ecke der inneren Kante ist der Radius der Box abzüglich der Breiten, die sich dort
  treffen. Eine Seite, die keine andere trifft, läuft also um die Ecke herum aus, und zwei Farben treffen sich auf der
  Linie von der Ecke der Box zur inneren Ecke. Web und Photon zeichnen dieselbe Form.
- **Die Linie** ist `BorderLine.Solid`, `Dashed` oder `Dotted`. Im Web stammen Striche und Punkte vom Browser, und Photon
  zeichnet die von Chrome: unter 3 Breite Striche von drei Breiten und Lücken von zwei; ab 3 Striche von zwei Breiten und
  Lücken von einer; Punkte von einer Breite, bis 3 eckig und darüber rund, eine Breite auseinander. Die Breite, die die
  Regel wählt, zählt in Gerätepixeln.
- **`Align`** legt den Rand innerhalb der Kante der Box (`Inside`, die Voreinstellung), auf sie (`Center`) oder außerhalb
  (`Outside`). **`Overlay = true`** zeichnet ihn über die Box und ihren Inhalt. Beide verlangen vier gleiche Seiten und
  lehnen anderes mit einer `ArgumentException` ab, die das Mitglied nennt.
- **Platz.** Die Box hält ihren Inhalt aus einem inneren Rand heraus, aus der Hälfte eines zentrierten, und reserviert
  nichts für einen äußeren oder überlagerten.
- **Eine negative Breite** wird mit einer `ArgumentOutOfRangeException` abgelehnt, die `Width` nennt.

**Der `Border` eines Zustands ersetzt den ganzen Rand und verschiebt den Inhalt nie.** Er wird von der Kante der Box aus
in dem Platz gezeichnet, den der Ruherand hält, und über dem Padding, wo er breiter ist. `WithColor` färbt einen Rand um:

```csharp
var rest = new Border(1, theme.Border);

new BoxStyle
{
    Border = rest,
    Hover = new StyleDiff { Border = rest.WithColor(theme.BorderStrong) },
    Focus = new StyleDiff { Border = new Border(2, theme.FocusRing) },
}
```

Ein eingeklapptes Aussehen blendet nur die Farben des Rands über: Breiten, Linien, `Align` und `Overlay` sind die der
Box, und eine andere Form wird abgelehnt. Eine E-Mail schreibt Breite, Linie und Farbe jeder Seite, aber weder `Align`
noch `Overlay`.

## Die Schatten einer Box

*Seit **0.3.0-preview.4***  <!-- eq:since 0.3.0-preview.4 symbol="public bool Inner { get; init; }" src="src/eQuantic.UI.Primitives/Theme/ShadowSpec.cs" -->

`BoxStyle.Shadows` ist eine Liste von `ShadowSpec`, der erste liegt oben, jeder so, wie sein Autor ihn angibt:
`ShadowSpec(OffsetX, OffsetY, Blur, Spread, Color)`, in dp, und `Inner` für einen Schatten innerhalb der Box. Im Web und
in Photon bedeutet er dasselbe.

```csharp
var ink = new ColorToken(Color.FromRgba(0, 0, 0, 40), Color.FromRgba(0, 0, 0, 120));
var shine = new ColorToken(Color.FromRgb(255, 255, 255), Color.FromRgb(255, 255, 255));

Box(new BoxStyle
{
    Background = theme.Surface,
    Elevation = 2,
    Shadows =
    [
        new ShadowSpec(0, 0, 0, 1, theme.BorderStrong),            // ein Ring von 1dp, oben
        new ShadowSpec(-6, 0, 16, 0, ink),                         // nach links geworfen
        new ShadowSpec(0, 1, 0, 0, shine) { Inner = true },        // ein Glanz innen an der oberen Kante
    ],
}, content)
```

- **Die Versätze** werfen den Schatten nach rechts auf dem Bildschirm und nach unten. Sie sind physisch und spiegeln sich
  beim Lesen von rechts nach links nicht, eine Komponente auf der anderen Seite wählt also den anderen Schatten.
- **Die Weichzeichnung** ist eine Gaußfunktion, deren Standardabweichung die Hälfte davon ist, und null ergibt eine scharfe
  Kante. Eine negative Weichzeichnung wird mit einer `ArgumentOutOfRangeException` abgelehnt, die `Shadows` nennt.
- **Die Ausbreitung** (Spread) vergrößert die Form eines äußeren Schattens und verkleinert die eines inneren, Ecken
  inbegriffen. Eine eckige Ecke bleibt eckig, und eine Ecke, die enger ist als die Ausbreitung, wächst weniger.
- **Ein äußerer Schatten** wird nur außerhalb der Box gemalt, unter ihrer Füllung, er scheint also nicht durch eine
  durchscheinende Füllung.
- **Ein innerer Schatten** (`Inner = true`) wird nur innerhalb des Rahmens der Box (der Padding-Box) gemalt, über der
  Füllung und unter dem Rahmen.
- Ein Schatten ohne Versatz, Weichzeichnung und Ausbreitung zeichnet nichts.

**Eine Liste.** Die eigenen `Shadows` der Box werden über die Schatten ihrer `Elevation` gemalt, und der Fokusring über
beide. `IAppTheme.Elevation(stufe)` antwortet ebenfalls mit einer Liste, `IReadOnlyList<ShadowSpec>`, auf Stufe 0 leer:
`PhotonTheme` gibt je Stufe einen Schatten an und `MaterialTheme` zwei, die von Material.

**Ein Zustand** ersetzt die `Shadows` der Box durch seine eigenen. Die Schatten der Elevation, die des Zustands oder die
der Box, bleiben darunter. Unter einer `Transition` gleitet eine Änderung Schicht für Schicht: die äußeren Schatten
untereinander und die inneren untereinander, und ein Schatten ohne Gegenstück erscheint aus dem Nichts oder verschwindet.

Eine E-Mail zeichnet keinen Schatten.

## Die Füllung einer Box ist ein Brush

*Seit **0.3.0-preview.4***  <!-- eq:since 0.3.0-preview.4 symbol="abstract record Brush" src="src/eQuantic.UI.Primitives" -->

`BoxStyle.Background`, `StyleDiff.Background` und das `Background` einer `Row` oder `Column` nehmen einen `Brush`:
womit die Box gefüllt wird, eine Farbe, ein Verlauf, sich wiederholende Grafik oder mehrere davon übereinander. Ein
`ColorToken` wird zu einem Brush konvertiert, daher ist `Background = theme.Surface` eine Füllung in einer Farbe.
Die Menge der Arten ist geschlossen:

| Art | So wird sie geschrieben |
| --- | --- |
| `SolidBrush` | Ein `ColorToken` oder `Brush.Solid(color)` |
| `LinearGradient` | `Brush.Linear(line, stops…)` |
| `RadialGradient` | `Brush.Radial(stops…)` oder `Brush.Radial(center, extent, stops…)` |
| `GridPattern`, `DrawingPattern`, `ImagePattern` | Ihre Konstruktoren |
| `LayeredBrush` | `Brush.Layered(brushes…)` |

Die Kacheln aus [Gekachelte Grafik hinter einer Fläche](#gekachelte-grafik-hinter-einer-fläche) sind Brushes: Jede ist ein `Background` oder eine Schicht davon. Dasselbe gilt
für das gekachelte Feld aus [Einen Teilbaum ausblenden](#einen-teilbaum-ausblenden).

### Verläufe

Ein Verlauf nimmt beliebig viele Stopps. Eine Farbe wird zu einem Stopp ohne Position konvertiert, und
`new GradientStop(color, 0.2f)` setzt eine. Die Positionen werden so aufgelöst, wie CSS sie auflöst: Der erste Stopp
ohne Position steht bei 0 und der letzte bei 1, ein Stopp unter einem früheren rückt zu ihm auf, eine Folge von
Stopps ohne Position wird gleichmäßig verteilt, und zwei Stopps an derselben Position ergeben eine harte Stufe. Eine
Position darf außerhalb von 0 bis 1 liegen. Ein Verlauf ohne Stopp oder mit einer Position, die keine endliche Zahl
ist oder in einer Richtung über eine Million hinausgeht, wird beim Erzeugen abgelehnt. Farben mischen sich in sRGB,
jede mit ihrem Alpha gewichtet, wie in CSS, sodass ein Ausblenden ins Transparente den Farbton behält.

```csharp
var brand = theme.Colors(Variant.Primary).Base;
var soft = theme.Colors(Variant.Primary).Subtle;

new BoxStyle { Background = Brush.Linear(GradientDirection.ToRight, brand, soft) }
new BoxStyle { Background = Brush.Linear(GradientLine.Angle(30), brand, new GradientStop(soft, 0.2f), theme.Surface) }
new BoxStyle { Background = Brush.Linear(GradientLine.Between(new Point(0, 0), new Point(1, 1)), brand, soft) }
new BoxStyle { Background = Brush.Radial(brand, brand.WithOpacity(0)) }
new BoxStyle
{
    Background = Brush.Radial(new Point(0.5f, 0), RadialExtent.Dp(400, 300), brand, brand.WithOpacity(0)),
}
```

Die Linie eines linearen Verlaufs hat eine von drei Formen: eine `GradientDirection` (die vier Seiten und die vier
Ecken, wobei eine Ecke das `to bottom right` von CSS und seine Geschwister ist), `GradientLine.Angle(degrees)`, im
Uhrzeigersinn ab „nach oben“, oder `GradientLine.Between(start, end)`, zwei Punkte als Bruchteile der Box. Die Mitte
eines radialen Verlaufs ist ein Bruchteil der Box, standardmäßig die Mitte, und sein `RadialExtent` ist eine der
Ausdehnungen aus [Die Ausdehnungen](#die-ausdehnungen) oder ein Kreis in einer der vier benannten Größen (`ClosestSideCircle`,
`FarthestSideCircle`, `ClosestCornerCircle`, `FarthestCornerCircle`). Standard ist die Ellipse bis zur entferntesten
Ecke.

Ein `Text` nimmt für seine Glyphen einen linearen oder radialen Verlauf und ignoriert dann seine `color`:

```csharp
Text("Aurora", gradient: Brush.Linear(GradientDirection.ToRight, brand, soft))
```

### Mehrere Schichten in einer Füllung

`Brush.Layered` malt seine Brushes in der angegebenen Reihenfolge, der letzte oben, so wie ein `Stack` seine
Kinder ordnet. Ein geschichteter Brush, der als Schicht übergeben wird, wird in die Liste aufgelöst, und keine
Schicht oder eine `null`-Schicht wird abgelehnt.

```csharp
new BoxStyle
{
    Background = Brush.Layered(
        theme.Surface,                                                        // painted first
        new GridPattern(56, theme.Border),
        Brush.Radial(new Point(0.5f, 0), RadialExtent.Dp(400, 300), brand, brand.WithOpacity(0)),
        Brush.Linear(GradientDirection.ToBottom, soft.WithOpacity(0), soft)),  // on top
}
```

Jeder Brush hat ein `Area`, wo er angelegt wird (Linie und Mitte eines Verlaufs, Ursprung einer Kachel), und ein
`ClipTo`, wo er endet, jeweils `BoxArea.Border`, `Padding` oder `Content`. Eine Farbe und ein Verlauf werden auf der
Rahmenbox angelegt, ein Muster auf der Padding-Box, und jeder Brush läuft standardmäßig unter dem Rahmen durch.
`Area` oder `ClipTo` auf einem geschichteten Brush gilt für jede Schicht. `WithOpacity` skaliert das Alpha jeder
Farbe eines Brushes und die eigene Deckkraft einer Vektorkachel; eine Rasterkachel bleibt, wie sie ist.

```csharp
new BoxStyle
{
    Border = new Border(4, theme.Border),
    Background = Brush.Solid(brand) with { ClipTo = BoxArea.Padding },   // stops inside the border
}
```

### Ein Zustand, der eine Füllung setzt

Ein `Background` in `Hover`, `Focus`, `Pressed` oder `Scrolled` ersetzt die ganze Füllung der Box, solange der
Zustand aktiv ist, im Web und auf Photon: Eine Farbe über einem Verlauf zeigt nur die Farbe. Eine Schicht, die
bleiben soll, wird im Brush des Zustands erneut geschrieben.

```csharp
var grid = new GridPattern(56, theme.Border);

new BoxStyle
{
    Background = Brush.Layered(theme.Surface, grid),
    Hover = new StyleDiff
    {
        // The state's fill is the whole fill, so the grid is written again to stay under the sheen.
        Background = Brush.Layered(theme.Surface, grid,
            Brush.Linear(GradientDirection.ToBottom, brand.WithOpacity(0), brand.WithOpacity(0.2f))),
    },
}
```

### Wie sich eine Füllung ändert

Mit einem `Transition` über `StyleChannels.Colors` gleitet eine Farbe in eine andere. Jeder andere Wechsel der
Füllung gilt sofort, auf beiden Zielen. Im Web wendet eine Box, die im Ruhezustand oder in einem Zustand eine
Füllung zeigen kann, die nicht eine einzelne Farbe ist (Verlauf, Muster oder Schichten), jeden Wechsel der Füllung
sofort an, auch von Farbe zu Farbe, wo Photon diesen gleiten lässt. Ein Render, der eine solche Füllung durch eine
einzelne Farbe ersetzt, blendet die Farbe im Web noch über.

### Ein eingeklapptes Aussehen und eine Nachricht

`Collapsed` nimmt als `Background` eine einfache Farbe, angelegt und beschnitten an der Rahmenbox. Ein Verlauf,
ein Muster, Schichten oder eine andere Fläche werden mit einer `ArgumentException` abgelehnt, die `Background`
nennt, dort, wo der `BoxStyle` geschrieben wird.

Eine [E-Mail](EmailRealizer-de) zeichnet eine Farbe als `background-color` der Zelle. Ein Verlauf wird zweimal
geschrieben: der Mittelwert seiner Stopps als Farbe und darüber der Verlauf als `background-image`, das ein Client,
der es nicht lesen kann, weglässt. Eine geschichtete Füllung schreibt ihre unterste Farbe und ihren obersten
Verlauf, und ein Muster schreibt nichts. Flächen werden nicht angewendet.

## Gekachelte Grafik hinter einer Fläche

*Seit **0.2.0-preview.74***  <!-- eq:since 0.2.0-preview.74 symbol="record DrawingPattern" src="src/eQuantic.UI.Primitives" -->

Eine Box malt hinter ihrem Inhalt Schichten aus sich wiederholender Grafik. Jede Schicht ist ein `Pattern`, und
das ist ein Brush ([Die Füllung einer Box ist ein Brush](#die-füllung-einer-box-ist-ein-brush)): Es ist das
`Background` der Box oder eine Schicht davon. Es gibt drei Arten, und die Menge ist geschlossen: `GridPattern` (das
Haarlinien-Raster), `DrawingPattern` (eine Vektorkachel) und `ImagePattern` (eine Rasterkachel).
Alles ist C#: Die Grafik ist ein
`Vectors.<Name>`, das das SDK aus Ihren `Assets/*.svg` geschrieben hat (siehe [Icons](Icons-de)), oder ein
Bildpfad, den Sie schon mit `Image` verwenden, und es kommt kein CSS vor.

Der Schreibtisch eines Back Office trägt das Muster der Marke, eine Vektorkachel von 675 x 518, 330 dp breit
wiederholt, dezent hinter den Blättern:

```csharp
// Assets/pattern-tile.svg  ->  Vectors.PatternTile  (675 x 518)
new BoxStyle
{
    Background = Brush.Layered(
        cream,                                            // die Farbe, zuerst gemalt
        new DrawingPattern(Vectors.PatternTile, 330) { Opacity = 0.09f }),
}
```

Nur die Breite ist angegeben, die Höhe folgt also dem Seitenverhältnis der Grafik (hier etwa 253 dp). Ohne `tint`
nehmen die Formen, die die Grafik als `currentColor` lässt, das `TextPrimary` des Themes.

### Die Mitglieder

Jede Art hat diese:

| Mitglied | Typ | Was es tut |
| --- | --- | --- |
| `Area` | `BoxArea` | Wo das Muster platziert wird: wovon sich Ursprung, Bruchteile und Einpassung bemessen. `Border` (die ganze Box), `Padding` (innerhalb des Rahmens, der Standard) oder `Content` (auch innerhalb des Paddings). |
| `ClipTo` | `BoxArea` | Wo es beschnitten wird, abgerundete Ecken eingeschlossen. Standard ist `Border`, das Muster läuft also unter dem Rahmen. |
| `Attachment` | `TileAttachment` | `Box` (der Standard: es bewegt sich mit der Box) oder `Window` (es bleibt still, während der Inhalt darüber läuft). |

`DrawingPattern` und `ImagePattern` teilen außerdem:

| Mitglied | Typ | Was es tut |
| --- | --- | --- |
| `Width`, `Height` | `TileLength` | Die Größe der Kachel: eine Zahl in dp, `TileLength.Fraction(0.5f)` für einen Teil der Platzierungsfläche (über 0, höchstens 1) oder weggelassen. Die weggelassene Seite folgt der anderen und dem Seitenverhältnis der Grafik. Eine Kachel wird nie nach ihren eigenen Pixeln bemessen, deshalb wird eine ohne Länge und ohne `Fit` abgelehnt. |
| `Fit` | `ImageFit?` | Die Grafik, in die Platzierungsfläche eingepasst (`Contain`, `Cover`, `Stretch`), statt über Breite und Höhe. Neben einer Breite oder Höhe abgelehnt. |
| `HorizontalRepeat`, `VerticalRepeat` | `TileRepeat` | Eine je Achse. `Repeat` (der Standard) füllt die Beschnittfläche, `Once` setzt eine Kachel an den Ursprung, `Spaced` setzt ganze Kacheln und verteilt den Restplatz zwischen ihnen, `Fitted` skaliert die Kachel, sodass eine ganze Zahl davon die Fläche füllt. |
| `Anchor` | `Point` | Wo die erste Kachel steht, als Bruchteile der Platzierungsfläche von 0 bis 1 je Achse, nach der Regel von `Image.FocalPoint`. Standard ist die obere linke Ecke. |
| `Offset` | `Point` | Eine Verschiebung in dp, addiert, nachdem der Anker die Kachel gesetzt hat. |

`DrawingPattern` ergänzt `tint` (ein `ColorToken`) und `Opacity` (0 bis 1, als EIN Bild gemalt, überlappende Formen
in der Kachel mischen sich also nicht doppelt). `ImagePattern` ergänzt `DarkSource`. `GridPattern(cell, color,
lineWidth)` nimmt die drei Mitglieder der ersten Tabelle, und seine Linien beginnen am Ursprung der
Platzierungsfläche und laufen über die ganze Beschnittfläche weiter. Auf beiden Zielen wird ein Raster in der
Padding-Fläche platziert und an den abgerundeten Ecken beschnitten.

### Mehrere Schichten in einer Box

Eine Kachel ist eine Schicht einer Füllung, und `Brush.Layered` malt seine Schichten in der angegebenen
Reihenfolge, die letzte oben ([Mehrere Schichten in einer Füllung](#mehrere-schichten-in-einer-füllung)).

```csharp
new BoxStyle
{
    Background = Brush.Layered(
        cream,
        new ImagePattern("/textures/linen.png", 128),                       // darunter
        new DrawingPattern(Vectors.PatternTile, 330) { Opacity = 0.09f }),  // über dem Leinen
}
```

### Eine Bildkachel

Ein `ImagePattern` nimmt die Quelle, die ein `Image` nimmt, und dasselbe dunkle Paar (`DarkSource`), die App nennt
ihre Grafik also nur einmal. Seine Größe ist in dp wie bei jeder Kachel, die Dichte bleibt Ihnen überlassen:
liefern Sie ein Bild von mindestens den dp der Kachel mal dem höchsten Maßstab, den die App bedient (eine Kachel
von 128 dp auf einem 3x-Bildschirm braucht 384 Pixel), sonst wird sie weich gezeichnet.

```csharp
new ImagePattern("/textures/linen.png", 128) { DarkSource = "/textures/linen-dark.png" }
```

Ein `ImagePattern` hat keine Deckkraft. Kein Ziel kann eine Rasterschicht ausblenden, und das Bild trägt seine
eigene Transparenz: Für eine dezentere Kachel exportieren Sie das Bild mit dem Alpha, das es haben soll.

### An das Fenster geheftet

```csharp
new DrawingPattern(Vectors.PatternTile, 330) { Attachment = TileAttachment.Window }
```

Ein `Window`-Muster wird gegen das Fenster platziert und bleibt auf seine Box beschnitten, die Kachel bleibt also
still, während der Inhalt darüber scrollt. Photon heftet es auf jeder Shell ans Fenster. Im Web behält Safari auf
iOS und iPadOS das eigene Verhalten von WebKit: gemessen auf iOS 27.0 ist die Kachel am Dokument verankert, ihre
Phase beginnt am Ursprung des Dokuments, und sie bewegt sich mit der Seite. Unter einer Transformation platziert
eine Box, die eine hat oder unter einer liegt, das Muster gegen ihre eigene Fläche, wie es ein `Box`-`Attachment`
tut, auf beiden Zielen.

> **Sperre.** `centerSlice` (Nine-Slice) wird nicht angeboten, wie auch `Image` es nicht hat. Ein ganzes Bild zu
> wiederholen und es in neun Bereiche zu schneiden sind zwei verschiedene Modelle, und das zweite braucht auf jedem
> Ziel eine eigene Zeichnung. Es kommt mit dem Nine-Slice von `Image`, in gleicher Form für beide.

## Einen Teilbaum ausblenden

*Seit **0.2.0-preview.75***  <!-- eq:since 0.2.0-preview.75 symbol="class OpacityMask" src="src/eQuantic.UI.Primitives" -->

`OpacityMask(gradient, child)` blendet aus, was es umschließt, entlang eines Verlaufs von Deckkraftwerten. Das Kind kann
alles sein: eine Box, eine Textzeile, ein Bild, der Inhalt eines Scrollbereichs. Es wird als EINE Gruppe gezeichnet und an
jedem Punkt mit der Deckkraft multipliziert, die der Verlauf dort behält, sodass sich überlappende Kinder nie doppelt
mischen. Es ist Flutters `ShaderMask` mit `BlendMode.dstIn`, als Knoten um ein beliebiges Kind. Ein Feed blendet zu
seinem unteren Rand hin aus:

```csharp
OpacityMask(new LinearOpacityGradient(180, [new(0.6f, 1), new(1, 0)]), feed)
```

Eine radiale Maske blendet ein Kachelfeld von einem Punkt aus. Der Mittelpunkt ist ein Bruchteil der Box auf jeder
Achse, die Regel, der `Pattern.Anchor` und `Image.FocalPoint` folgen:

```csharp
OpacityMask(
    new RadialOpacityGradient(new(0.7f, 0.35f), RadialExtent.Fraction(0.7f, 0.7f), [new(0.35f, 1), new(0.76f, 0)]),
    Box(new BoxStyle { Background = Brush.Layered(field, azulejo) }))
```

`LinearOpacityGradient(angle, stops)` nimmt den Winkel in Grad im Uhrzeigersinn ab „nach oben“: 0 läuft von unten nach
oben, 90 von links nach rechts, 180 von oben nach unten. Seine Linie geht durch die Mitte der Box und ist so lang, dass
ihre Enden die Ecken berühren, wie CSS und jedes Designwerkzeug es definieren. `RadialOpacityGradient(center, extent,
stops)` läuft entlang einer Ellipse nach außen, und der Offset eines Stopps ist der Bruchteil ihres Radius: 0 ist der
Mittelpunkt, 1 der Rand.

### Die Stopps

`OpacityStop(offset, opacity)` ist eine Deckkraft von 0 (nichts ist zu sehen) bis 1 (alles ist zu sehen) bei einem
Bruchteil des Strahls des Verlaufs. Eine Maske nimmt einen oder mehrere und löst sie so auf, wie CSS Farbstopps auflöst:

- ein Stopp ist eine feste Deckkraft;
- ein Stopp, dessen Offset unter dem eines früheren liegt, rückt zu diesem hinauf, sodass Offsets nie sinken;
- zwei Stopps beim selben Offset ergeben eine harte Stufe, und die Deckkraft des zweiten gilt von dort an;
- ein Offset außerhalb von 0 bis 1 bleibt, wo er geschrieben wurde, und vor dem ersten und nach dem letzten Stopp gilt die
  Deckkraft des benachbarten Stopps.

Eine Maske ohne Stopp, mit einer Deckkraft außerhalb von 0 bis 1 oder mit einem Offset, der keine endliche Zahl ist, wird
beim Erzeugen abgelehnt.

### Die Ausdehnungen

Die Ellipse einer radialen Maske wird durch ein `RadialExtent` bemessen:

| Ausdehnung | Die Radien der Ellipse |
| --- | --- |
| `RadialExtent.Fraction(x, y)` | Bruchteile von Breite und Höhe der Box. Jeder ist größer als 0. |
| `RadialExtent.Dp(x, y)` | dp auf jeder Achse. Jeder ist größer als 0. |
| `RadialExtent.ClosestSide` | Reicht auf jeder Achse bis zur dem Mittelpunkt nächsten Seite. |
| `RadialExtent.FarthestSide` | Reicht auf jeder Achse bis zur vom Mittelpunkt entferntesten Seite. |
| `RadialExtent.ClosestCorner` | Reicht bis zur nächsten Ecke, im Verhältnis von `ClosestSide`. |
| `RadialExtent.FarthestCorner` | Reicht bis zur entferntesten Ecke, im Verhältnis von `FarthestSide`. Das ist der Standard, wie in CSS. |

Liegt der Mittelpunkt auf einer Seite, die `ClosestSide` erreicht, ist ein Radius 0, und es gilt CSS' entartete Ellipse:
abseits der Mittellinie ist die Deckkraft die des letzten Stopps.

### Was sich nicht ändert

Eine Maske ist layout-transparent: ihr Elternknoten bemisst, begrenzt und verkleinert sie, wie er es mit ihrem Kind täte.
Sie ändert keinen Treffertest, ein Punkt, den die Maske verbirgt, nimmt also weiterhin den Druck an, den er vorher
annahm. Was das Kind außerhalb der Grenzen der Maske selbst zeichnet, wird abgeschnitten.

### Wie jedes Ziel sie zeichnet

Im Web ist der Knoten ein Hüllelement mit einem `mask-image`, seine Stopps so geschrieben, wie CSS einen Verlauf
schreibt, vom Server wie vom Browser. Auf Photon wird das Kind in eine Ebene gezeichnet, die einmal zusammengesetzt wird,
und die Stopps werden exakt gelesen, Texel für Texel, sodass eine harte Stufe so hart ist, wie der Browser sie zeichnet.

> **Sperre.** Die Maske blendet über die Deckkraft aus, nie über die Farbe: Flutters andere Mischmodi und ein Shader,
> der kein Verlauf ist, werden nicht angeboten. Der E-Mail-Renderer zeichnet das Kind ohne Maske, da ein Mailprogramm
> keine Maske kennt.

## Die Unschärfe der Box selbst

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="record BlurredLayer" src="src/eQuantic.UI.Native.Engine" -->

`BoxStyle.Blur` zeichnet unscharf, was die Box selbst zeichnet: ihren Schatten, ihren Hintergrund, ihren Rahmen und ihre
Kinder. Das Gegenstück ist `BackdropBlur`, das unscharf zeichnet, was dahinter liegt. Web und Photon zeichnen dieselben
Pixel, also sieht der Schein eines Heros, eine in den Hintergrund verlaufende Scheibe in der Markenfarbe, im Browser und
in einem nativen Fenster gleich aus:

```csharp
Stack(children: [
    Positioned(Box(new BoxStyle
    {
        Width = 320, Height = 320, CornerRadius = new(160), Background = brand, Opacity = 0.2f, Blur = 64,
    }), top: -128, end: -128),
    content,
])
```

- **Die Zahl ist die Standardabweichung einer Gauß-Kurve in dp**, wie in `filter: blur()` von CSS und im Sigma von
  Flutters `ImageFilter.blur`. Das Gezeichnete breitet sich etwa dreimal so weit aus.
- **Der Schein läuft über die Grenzen der Box hinaus** und nimmt nicht am Layout teil. Die `Opacity` der Box blendet ihn
  ab, und eine Fläche darum mit `Clip = true` beschneidet ihn.
- **Die Transformation der Box skaliert ihn**, mit allem anderen, was die Box zeichnet.
- **Er gleitet** mit einer `Transition`, die `StyleChannels.Filters` nennt.

> **Grenze.** Photon zeichnet eine Abweichung bis 375 Gerätepixel und eine größere wie diese. Ein `BackdropBlur` auf
> einer Box in einer unscharfen zeichnet dort nichts, wie in einer Box mit `Opacity`.

## Eine Dekoration über ihre Fläche hinaus

Ein `Positioned` mit negativen Versätzen oder mit Bruchteilen platziert, die es über den Stack hinaus tragen, nimmt nicht
am Layout des `Stack` teil und zeichnet über dessen Ränder hinaus. Als ERSTES Kind des Stacks gesetzt, zeichnet es hinter
allen späteren Kindern und über dem Hintergrund der Box, in der der Stack sitzt, im Web wie auf Photon. Eine Fläche mit
`Clip = true` beschneidet es auf ihr abgerundetes Rechteck.

So ragt ein Kachelfeld über die Ecke einer Karte hinaus und blendet innen aus: Das Feld ist das erste Kind des Stacks,
der Text das zweite, und die Karte beschneidet, was über den Rand läuft.

```csharp
Box(new BoxStyle { Background = surface, CornerRadius = new(20), Clip = true },
    Stack(children: [
        Positioned(OpacityMask(fade, field), top: -60, end: -60),   // hinter dem Text, über die Ecke hinaus
        text,
    ]))
```

> **Bekannter Unterschied (#1954).** Ohne `Clip` zeichnet das Web einen Überhang über die Nachbarn des Stacks und lässt ihn deren
> Zeiger annehmen, während Photon in der Reihenfolge des Baums zeichnet, die Nachbarn also oben bleiben. Beschneiden Sie
> die Fläche, oder geben Sie dem Überhang eigenen Platz, bis das Web Photon folgt.

## 2. Die HTML-Notluke

Die Web-Schicht auf niedriger Ebene (`eQuantic.UI.Web`) spiegelt das DOM eins zu eins. Jedes
`HtmlElement` legt die Attribute offen, die der Browser hat:

```csharp
public abstract class HtmlElement : IComponent {
    /// <summary>Raw CSS classes (space-separated).</summary>
    public string? ClassName { get; set; }

    /// <summary>Inline styles for dynamic values (e.g., coordinates, colors from DB).</summary>
    public HtmlStyle? Style { get; set; }
}
```

Ein String in einem `HtmlStyle` wird geschrieben, wie er kam. Das Einzige, was der Server ändert, ist ein
`</` in einem style-Element, das er als `\3c /` schreibt, damit ein Wert das Element, in dem er steht, nie
beendet. CSS liest es innerhalb eines Strings oder einer `url()` als dieselben zwei Zeichen.

Dieser Kontrakt bedeutet, dass die Web-Schicht **kein CSS-Framework erzwingt**, sie rendert
HTML-Attribute. `DynamicElement` geht weiter und rendert jedes Tag mit jedem Attribut. Gewöhnliche
CSS-Klassen aus jedem Stylesheet funktionieren nativ:

```csharp
new DynamicElement("aside") { ClassName = "my-sidebar" }
```

### Was ein Feld zeigt

Ein `input` oder eine `textarea`, die über die Notluke geschrieben ist, zeigt ihren `Value` nach einer von
zwei Regeln, und der Handler entscheidet, nach welcher:

- **Mit einem `input`-Handler** (`OnInput` oder `"input"` in `CustomEvents`) und einem `Value` zeigt das
  Feld nach jedem Rendern den `Value`, den die Seite geschrieben hat, ob sich dieser Wert seit dem letzten
  Rendern geändert hat oder nicht: Was getippt und von der Seite nicht gespeichert wurde, wird ersetzt. Eine
  Seite, die ein Feld im selben Rendern leert wie die Eingabe, die es gefüllt hat, sieht es leer. Eine
  `textarea` liest ihren `Value` aus ihrem Text. Das ist die Regel, der ein `TextEntry` mit `onChanged`
  folgt.
- **Ohne `input`-Handler** behält das Feld, was getippt wurde. Ein `Value`, der sich zwischen zwei Rendern
  ändert, wird in das Feld geschrieben, und einer, der gleich bleibt, lässt das Getippte, wo es ist, denn das
  Attribut des DOM ist nur ein Vorgabewert.

Ein Feld mit Handler und ohne `Value` behält ebenfalls, was getippt wurde: Es gibt keinen Wert der Seite,
den es zeigen könnte.

---

## 3. Externes CSS mitbringen

Das Framework liefert genau **eine** Style-Engine aus, die typisierte C#-Pipeline von oben. Es gibt
kein mitgeliefertes CSS-Framework und keine Adapterschicht: Eine Seite, die handgeschriebenes Markup
braucht, nutzt die Notluke (`HtmlElement`/`DynamicElement` + `ClassName`), und jedes Stylesheet, das
die Anwendung mitbringt (ihre eigene CSS-Datei, ein Utility-Framework, das sie selbst baut), wird
referenziert wie in jedem Webprojekt:

```csharp
builder.Services.AddUI(options =>
{
    options.ConfigureHtmlShell(shell => shell.AddStylesheet("/css/app.css"));
});
```

Das Framework erzeugt dieses CSS nicht und verarbeitet es nicht; es ist Sache des eigenen Builds der
Anwendung.

## 4. Rollen der Pakete

| Paket                    | Zweck                                                                          |
| :----------------------- | :----------------------------------------------------------------------------- |
| **eQuantic.UI.Primitives** | Typisierte Styles, Design-Tokens, das abstrakte Vokabular: die Quelle der Wahrheit für das Styling. |
| **eQuantic.UI.Web**      | Der Web-Realisierer + die atomare Style-Engine (`StyleAtomizer`) + das generierte Stylesheet, und die DOM-spiegelnde Notluke: `HtmlElement`, `ClassName`, `HtmlStyle`, `DynamicElement`. |
