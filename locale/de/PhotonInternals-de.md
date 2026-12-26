# Interna der Photon-Engine

> 🌐 Diese Seite auf: [English](PhotonInternals) · [Português](PhotonInternals-pt-BR) · [Español](PhotonInternals-es) · [Français](PhotonInternals-fr) · **Deutsch**

Wie Photon zeichnet: warum es seinen ganzen Stapel besitzt, seine Architektur, der Kern, dem jeder
Rasterisierer folgt, und die Golden-Images, die ihn halten, wie Text und Layout dem Browser gleichen,
was ein Bild baut, das Caret, die Shader, die Zahlen, an denen es gemessen wird, und wie eine
Eingabemethode komponiert. Eine App braucht nichts davon, und [Photon](Photon-de) ist der Ort, an dem
du beginnst. Diese Seite ist für Mitwirkende, und für eine App, die auf Photon etwas zeichnet, das sie
im Web nicht zeichnet.

## Warum eigen, warum kein Skia

Eine native Schicht zu besitzen heißt, den **ganzen** Rendering-Stapel zu besitzen: direkte Metal- und
Vulkan-Backends mit **vorkompilierten Shadern**, keine Hülle über Skia. Das kauft:

- **Vorhersagbare Leistung**: festes Register von Pipeline-Zuständen, null Shader-Kompilierung zur Laufzeit (die Ruckelquelle, die Impeller töten sollte). Pipeline-Caches bleiben über Starts hinweg auf beiden Backends erhalten.
- **Eine winzige Fläche**: eine Benutzeroberfläche zu rendern braucht eine Handvoll Primitiven, keine allgemeine 2D-Bibliothek.
- **Ein normatives Modell**: dieselbe Mathematik, auf das Pixel prüfbar, auf der CPU-Referenz und auf jedem GPU-Backend.

## Die Architektur auf einen Blick

```
C# components (write-once, eQuantic.UI.Primitives vocabulary)
        │  Build(ComponentContext)          // pure, token-based, mode-free
        ▼
eQuantic.UI.Native.Framework                // C# flex layout engine (spec A2)
        ▼
eQuantic.UI.Native.Components               // PhotonRealizer: abstract tree → display list
        ▼
eQuantic.UI.Native.Engine                   // geometry, color model, Sdf.cs (NORMATIVE), DisplayList
        ▼
IRenderBackend
   ├── eQuantic.UI.Native.Engine.Reference  // scalar CPU rasterizer (golden ground truth, never shipped)
   ├── eQuantic.UI.Native.Engine.Metal      // Apple GPUs (macOS, iOS)
   └── eQuantic.UI.Native.Engine.Vulkan     // Android

eQuantic.UI.Native.Shell.MacOS / .iOS / .Android / .Windows   // the window/host per platform
```

## Der normative Kern

- **`Sdf.cs` ist eine Spezifikation, keine Bibliothek**: vorzeichenbehafteter Abstand eines abgerundeten Rechtecks je Ecke, zentrierter Strich (`|d| − w/2`), Deckungsrampe für ein Pixel Antialiasing. Jeder Rasterisierer, die CPU-Referenz und die Fragment-Shader der GPU gleichermaßen, setzt genau diese Formeln um.
- **Farbmodell**: Autorenschaft in sRGB → **vormultipliziertes Mischen der sRGB-kodierten Werte** → Speicherung in sRGB, so wie Browser, Flutter und Skia mischen, sodass eine durchscheinende Farbe auf Photon liest, was sie im Web liest: Weiß mit halbem Alpha über Schwarz ergibt 128. Ein Bild wird weiterhin in linearem Licht gefiltert, und der Rand einer Glyphe erhält eine Deckungskorrektur (Skias Mask-Gamma), damit Text sein Gewicht behält (*Seit 0.2.0-preview.80*).
- **Displaylisten**: flache, haldenfreie `DrawCommand`-Records, neun Arten: Clear, FillRRect, StrokeRRect, ShadowRRect (der analytische Schatten der Elevation), BeginLayer/EndLayer (Gruppendeckkraft), Texture (A8-Deckung oder RGBA8-Bilder), BackdropBlur (Milchglas) und FillAnnularSector (das Ringstück, seit 0.2.0-preview.45); einfarbige, lineare Farben mit zwei Stopps und elliptisch radiale Farben; eingebackene 2D-Transformationen und Zuschnitte im Geräteraum.

## Das Golden-Image-Gerüst

Jede Szene rendert über ein Backend in eine Oberfläche, liest die sRGB-Pixel zurück und vergleicht sie mit committeten Golden-PNGs (abhängigkeitsfreier Codec, Regenerierungsfluss mit `EQ_UPDATE_GOLDENS=1`, Toleranz von ±2, Fehlerartefakte mit verstärkten Differenzen). Der Szenenkatalog ist gemeinsam: das Referenz-Backend nagelt die Golden fest, die GPU-Backends laufen denselben Katalog für die Parität, und **die Parität GPU↔CPU hält über den ganzen gemeinsamen Katalog innerhalb der Golden-Toleranz**, auf Metal und auf Vulkan.

Die GPU-Backends werden über **schlanke, typisierte `objc_msgSend`- und P-Invoke-Bindungen angesteuert: kein Bindungsframework, kein C-Shim, null Pakete von Dritten**.

## Komponenten-Rendering

Der native Realisierer zeichnet echtes Komponenten-Chrom (über Tokens aufgelöste Füllungen, Ränder innen, Radien je Ecke):

| Teilsystem | Stand |
|---|---|
| Formen, Ränder, Gradienten, Transformationen, Mischen, Zuschnitt | ✅ Vollständig, mit Golden geprüft |
| Layout (Flex + Wrap, Grid, Stapel, adaptiv, Abschneiden) | ✅ Engine in C# |
| Schatten (Elevation) | ✅ Analytische `ShadowCoverage`, beide Backends |
| **Text** | ✅ ECHT. `Texture`-Primitive (A8-Deckung × Tönung) + `ITextRasterizer` der Plattform; macOS = **CoreText** (nur Systemframeworks, kein HarfBuzz und kein FreeType, wo die Plattform eine Text-Engine hat). Eine Engine misst UND rasterisiert, also stimmen die Zeilenumbrüche durch Konstruktion überein. Zwei Schnitte: der proportionale des Systems und sein **nichtproportionaler** (`TypeStyle.Mono`). **Keine Glyphe wird je abgeschnitten**: die Bitmap wird aus dem TINTEN-Kasten der Zeile bemessen (`CTLineGetImageBounds`, nicht aus den deklarierten Metriken der Schrift, da die Unterlänge eines tiefen `g` darüber hinausgeht) und meldet, wie weit über den Zeilenkasten sie reichen musste, also hebt der Realisierer die Zeichnung um genau das und der Zeilenkasten landet dennoch dort, wo das Layout ihn hingelegt hat |
| **Icons** | ✅ ECHT. SVG-Pfadparser in reinem C# (vollständiger Befehlssatz, Bögen nach F.6.5) + CoreGraphics-Rasterisierer, dieselbe Texture-Primitive. Das Raster besteht aus den Gerätepixeln, die die Kurve bedeckt: ganze Pixel, wenn nur die Skalierung des Geräts sie umgibt, wie bei einer Füllung, und dort, wo die Transformation sie unter einer Skalierung hinstellt, sodass ein Texel immer ein Pixel ist |
| Gruppendeckkraft / Transformationen | ✅ Schichten der Engine |
| Scroll-Compositor | ✅ Der Versatz jeder View an ihrer Position gehalten, echtes `Pinned`-Anheften (vertikal) |
| Bewegung | ✅ Schleifenbewegung, Eintritt und Austritt von Presence mit Wiedergabe eines Befehls-Schnappschusses, und **jeder Stilkanal gleitet**, siehe unten |
| Eigenes Zeichnen | ✅ `Canvas`: die App malt die eigenen Formen der Engine in ihren Kasten, und der Zeiger kommt in ihren Koordinaten an |
| Gesten | ✅ Hover-Kette, Druck mit Abbruch durch Spiel, Ziehen zum Verwerfen (folgen + gleiten) |
| Verankerte Überlagerungen | ✅ Synthetische Überlagerungsschichten, positioniert aus absoluten Ankergrenzen |
| Bilder | ✅ ECHT auf Apple und Windows. Von der Plattform dekodiert (`CoreGraphicsImageLoader` auf den Apple-Shells, `WicImageLoader` unter Windows) in RGBA8-Texturen in direktem sRGB, über dieselbe Texture-Primitive gezeichnet wie Text und Icons. Die Android-Shell hat noch keinen Decoder, dort zeichnet ein `Image` also seinen `SurfaceSubtle`-Platzhalter |

### Ein Satz zeichnet sich Lauf für Lauf

*Seit **0.2.0-preview.28***  <!-- eq:since 0.2.0-preview.28 symbol="TextFragment" src="src/eQuantic.UI.Native.Framework" -->

Ein reicher Absatz (`Text.Spans`) zeichnet Lauf für Lauf, so wie das Web je Lauf einen Span ausgibt.
Die Einheit ist ein FRAGMENT, ein Lauf auf einer Zeile, denn das ist das einzige Stück mit einem
Rechteck und beide Hälften brauchen eines: jedes Fragment rasterisiert in seinem eigenen Stil
(Gewicht, Mono, Kursiv, eigene Größe), und das Rechteck eines verlinkten Fragments ist eine
Trefferregion, von der aus die Shell navigiert, also sind Inline-Links auf Photon drückbar.

#### Ein Absatz richtet seine Zeilen aus

`Text.Align` richtet die Zeilen eines Absatzes auf Photon so aus wie im Web: ein zweizeiliger
zentrierter Absatz zentriert jede Zeile, nicht nur den Block, was EINE Zeile ohnehin von ihrem
Container bekommt.

Es ist kein Durchreichen, denn jeder Textdienst schneidet seinen Raster knapp an der längsten Zeile und
es gibt keinen Kasten, in dem auszurichten wäre. Den fertigen Raster um (Kasten − Raster) / 2 zu
versetzen zentriert den BLOCK, und für einen Absatz, dessen längste Zeile seinen Kasten schon füllt,
ist das eine Verschiebung von etwa null, während die kurzen Zeilen links bleiben, genau der Fall, der
wehtut. **Die Ausrichtung gilt je ZEILE.** Der Rasterisierer nimmt sie, die drei Dienste platzieren
jede Zeile danach, und die kopflosen Platzhalterbalken platzieren ihre Rechtecke mit derselben
Arithmetik, und das ist es, was es ohne einen Plattform-Textdienst in der Schleife prüfbar macht.

Zwei Folgen, die man kennen sollte, wenn man es verwendet:

- **Ein Photon-`Text` nimmt die Breite, die sein Elternteil entscheidet**, wie ein Block es im Web tut
  und wie Flutters es unter einer engen Beschränkung tut: eine `Box` mit einer Breite, eine `Row` oder
  eine `Column`, die ihre Kinder streckt, die Seite selbst. Seine Zeilen richten sich über diese Breite
  aus, die längste eingeschlossen. Wo nichts eine entscheidet (entlang einer `Row`, innerhalb eines
  Buttons), ist der Text die Breite seines Inhalts, also ist der Block, in dem eine Zeile zentriert,
  die längste Zeile des Absatzes, und der Absatz als Ganzes wird von seinem Container platziert. Den
  Block zu zentrieren und seine Zeilen zu zentrieren sind zwei verschiedene Aufgaben, und eine
  zweizeilige Beschriftung in einer Form (die Knoten von `Mermaid`, zum Beispiel) will beide.
- **Ein reicher Absatz richtet sich auch aus**, und seine Stücke bewegen sich mit der Zeile statt mit
  dem Raster, also bleibt ein verlinkter Lauf drückbar, wo er gezeichnet ist. Das sind zwei getrennte
  Berechnungen im Code und sie gehen absichtlich durch eine Funktion: ein Link, der sich auf dem
  Bildschirm bewegt und nicht im Treffertest, ist ein Link, der aufhört zu funktionieren.

Die Interaktion ist verdrahtet: `PhotonHost` behält seinen Baum zwischen den Bildern, `SetState` markiert seine Komponente für das nächste Bild, Berührungen werden an Trefferregionen verteilt: der unter dem Punkt gezeichnete Kasten gewinnt, und das Ziel, das ein Steuerelement über seinen Kasten hinaus behält (≥48dp unter einem Finger, mindestens 24dp unter einem Zeiger, siehe [Dichte](DesignSystem-de)), antwortet nur dort, wo kein Kasten daneben gezeichnet ist, oder vor dem Kasten, in dem es steht, also gibt eine Liste kurzer Zeilen jeder Zeile ihre eigenen Drücke; ein deaktiviertes Steuerelement verschluckt sie. Ein transformierter Kasten nimmt den Zeiger dort, wo er gezeichnet ist, ein gedrehter in seiner Form, und ein Druck auf ein Feld, eine Code-Oberfläche, ein Blatt oder ein skaliert oder gedreht gezeichnetes Canvas landet auf dem Caret, der Zelle oder dem Punkt darunter; eine skaliert oder gedreht gezeichnete Scroll-Ansicht holt ein fokussiertes Steuerelement und ein Caret so weit hervor, wie sie es untransformiert täte. Ein Textfeld, eine Code-Oberfläche oder ein Blatt nimmt Drücke nur dort, wo es innerhalb der es zeigenden Scroll-Ansicht auf dem Bildschirm ist. Der native Counter läuft in den Tests Berührung → SetState → Neubau von Ende zu Ende. `PhotonHost.FocusedId` meldet, was die Tastatur hält, über die Id seiner Position, **einschließlich eines Feldes, das bearbeitet wird** (das Caret ist der eigene Fokusanzeiger dieses Feldes), denn eine Plattform-Accessibility-Brücke braucht eine ehrliche Antwort, nicht die Hälfte des Rings.

#### Finger schweben nie, und der Hover überlebt den Neubau

*Seit **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol="enum PointerKind" src="src/eQuantic.UI.Native.Components" -->

Zeigerereignisse tragen ein `PointerKind`, je EREIGNIS und nicht je Host, denn die Fähigkeit zu
schweben gehört dem Gerät in der Hand (ein iPad gewinnt ein Trackpad, ein Android gewinnt eine Maus).
Ein mit `Touch` beschriftetes `PointerMove` treibt Ziehen, Schwenken und Auswahlen genau wie eine Maus
und überspringt nur die Hover-Auflösung; ein Touch-`PressUp`/`PointerCancel` löscht jeden Hover, den
eine Sitzung mit gemischter Eingabe hinterlassen hat, während eine Maus ihren Hover über einen Klick
hinweg behält. Die macOS-Shell installiert eine `NSTrackingArea` und routet `MouseExited` zu
`PointerLeave()`, also löscht das Überqueren des Fensterrands den Hover, statt ihn einzurasten.

Die Identität des Hovers ist die POSITION des Knotens, nicht die Knotenreferenz, wie die eines Drucks: ein
Komponenten-Neubau ersetzt jede Instanz, und ein Hover, der nur die alte Referenz kannte, würde genau
ein Bild malen. Es ist außerdem eine KETTE jeder Region unter dem Zeiger (CSS' `:hover` passt auf
jeden Vorfahren, und der native Realisierer antwortet auf dieselbe Frage, die der Web-Zwilling
beantwortet), und das lässt ein per Hover geöffnetes Anchored offen bleiben, während man den Auslöser
darin überfährt. Gedrückt gewinnt weiterhin über Hover auf dem Kasten, der den Tausch verbraucht hat.

### Das Fenster lernt die Sprache der Maschine

*Seit **0.2.0-preview.24***  <!-- eq:since 0.2.0-preview.24 symbol="class PhotonCultureController" src="src/eQuantic.UI.Native.Hosting" -->

Ein außerhalb eines Terminals gestarteter GUI-Prozess hat kein `LANG` und kein `LC_*`, also startet
.NET selbst auf einer pt-BR-Maschine invariant. Die Shells lösen die Locale-Wahrheit der Plattform
auf und wenden sie vor dem ersten Bild an: `AppleLocale` liest `NSLocale`, wo
`preferredLanguages[0]` die UI-Kultur (Ressourcen) und `currentLocale` die Formatkultur (Daten,
Trennzeichen) ist, von Natur aus dasselbe Paar, das .NET als `CurrentUICulture`/`CurrentCulture`
modelliert, und `AndroidLocale` versorgt beide Statics aus `Locale.getDefault()`.
`PhotonCultureController` besitzt das Schreiben der Statics (Standard-Thread UND aktueller Thread,
damit jeder spätere Thread übereinstimmt) und malt bei `Apply` neu, die Gestalt des Theme-Controllers;
mit TryAdd registriert, also gewinnt eine App, die eine Kultur erzwingt. Zu beobachten, dass die
Locale des Betriebssystems sich zur Laufzeit *ändert*, ist eine Grenze je Shell.

### Die Unschärfe der Box selbst

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="record struct BlurKernel" src="src/eQuantic.UI.Native.Engine" -->

`BoxStyle.Blur` zeichnet ein `BeginLayer` auf, das die Unschärfe trägt, in der Transformation, unter der es aufgezeichnet
wird. Ein Renderer verlangt von der Displayliste einen `BlurredLayer`: die Befehle der Ebene, verschoben in ein eigenes
Ziel, so groß wie das, was die Ebene von der Oberfläche bemalt, und eine Streuung darum herum: Die Pyramide wiederholt, was
am Rand ihres Ziels liegt, also darf dort nichts liegen. Er zeichnet sie, durchläuft die Dual-Kawase-Pyramide, die
`BackdropBlur` nutzt, und setzt das Ergebnis einmal ein, mit dem Alpha der Ebene und durch ihren Beschnitt.

Der Durchlauf ist ein `BlurKernel`: wie oft die Pyramide halbiert und wie weit von seiner Mitte jeder Durchgang auf jeder
Achse liest. Die Tiefe allein ergibt acht Unschärfen, jede etwa doppelt so groß wie die vorige, also ergibt die Reichweite
die Abweichungen dazwischen, berechnet aus der Varianz der Abtastungen und des Samplers. Die gezeichnete Kante liegt
weniger als 2,5 % neben der der Gauß-Kurve. Ein Backdrop behält seine vier Tiefen, mit einer Reichweite von 1.

## Layout: die CSS-Regeln, die die Engine dir schuldet

Die native Engine wird am Browser gemessen, denn der Web-Zwilling rendert dort denselben Baum:

- **Fill erbt die Unbestimmtheit**: auf einer Achse, auf der das Elternteil sich aus dem Inhalt bemisst, hat ein `Fill`-Kind nichts zu füllen und gibt die Frage weiter; auf einer solchen Achse wird kein Rest verteilt.
- **Blocksemantik auf der Breite, und eine ENTSCHIEDENE Höhe gibt sich weiter**: ein Kasten, dessen Breite entschieden ist, streckt ein automatisch bemessenes CONTAINER-Kind über sie (das Kind-div eines div ist volle Breite), während ein **Button, ein Link oder ein Input dort umschließt**: sie sind inline-block, und nur ein FLEX-Strecken reicht durch sie hindurch (`StretchKind`). Die Höhen-Hälfte steht unten.
- **flex-shrink mit einem min-content-Boden**: eine Zeile, die nicht passt, schrumpft ihre Elemente statt überzulaufen, und nie unter das min-content jedes Elements (das längste Wort eines Textes, die Summe der Kinder einer Zeile), außer ein `Flexible`, dessen Minimum null ist, wie es das `min-width: 0` des Webs (`min-height: 0` in einer Spalte) macht: Es gibt Platz über das min-content seines Kindes hinaus zurück, und ein Kind mit fester Größe läuft darüber hinaus. In einer einzeiligen Spalte schrumpfen eine Box oder ein Flex-Container, der die Spalte ohne feste Höhe füllt, und ein Scroller oder ein Table-Viewport ohne feste Höhe bis zu dem Minimum, das das Web für sie schreibt, und jedes andere Element behält die Höhe seines min-content, sodass ein Text nie abgeschnitten wird. Der Boden zählt doppelt, weil der Zuschnitt die Pixel UND den Zeiger bewacht: eine zugeschnittene Druckregion kann nicht gedrückt werden.
- **Umfluss durch Min/Max**: wenn eine Grenze die Ausdehnung eines Kastens ändert, vermisst sich sein Kind gegen die endgültige Größe neu.

### Eine entschiedene Höhe gibt sich weiter

*Seit **0.2.0-preview.28***  <!-- eq:since 0.2.0-preview.28 symbol="hands that height to its child" src="src/eQuantic.UI.Native.Framework" -->

Ein Kasten, dessen Höhe ENTSCHIEDEN ist (fest, gefüllt oder begrenzt), gibt sie an sein einziges Kind
weiter, auf beiden Zielen, sodass eine Row in einer 64dp-Box den Boden ihrer eigenen Leiste ohne ein
eigenes `Height = Fill` erreicht.

## Das Caret, und was eine Auswahl zeigen muss

Eine Auswahl hat zwei Enden und nur eines davon bewegt sich. Welches, ist nichts, was ein Mensch aus
dem Band ableiten kann, also wird das Caret MIT der Auswahl gezeichnet, nicht an ihrer Stelle: das Band
sagt, welche Zeichen gehalten sind, das Caret sagt, welches ENDE du hältst, das, das ⇧-Pfeil bewegen
wird, das, von dem aus das nächste Zeichen ersetzt.

Zwei Regeln gehören dazu, und beide drehen sich darum, sichtbar zu sein, wenn es zählt:

- **Die Phase des Blinkens beginnt bei der letzten BEWEGUNG des Carets**, nicht bei der Epoche. Bei
  einer frei laufenden Phase kann ein Caret, das eben irgendwo angekommen ist, eine halbe Sekunde in
  seiner AUS-Hälfte sein: du drückst ⇧→ und schaust auf nichts. Jedes Schreiben an das Caret startet
  den Zyklus neu, und darum routet der Host sie alle über eine Eigenschaft.
- **Während ein Ziehen eine Auswahl zeichnet, blinkt das Caret überhaupt nicht.** Das Ende, das deinem
  Zeiger folgt, ist das Einzige, was du ansiehst.

Im Web ist das Feld ein echtes `<input>` und der Browser besitzt sein Caret; was hier beschrieben wird,
ist, was Photon malt, und was die Editor-Oberfläche tut (die beide Ziele selbst malen).

### Das Blinken ist GETAKTET, nicht angenagelt

Ein Caret ist 2-Hz-Bewegung, keine vsync-Bewegung, also PLANT ein Caret in Bearbeitung seine Bilder,
statt die Renderschleife heiß zu halten:

- `RenderFrame` lässt `NeedsRender` falsch, wenn das Caret der einzige Grund für ein nächstes Bild ist,
  und notiert, wann der nächste ÜBERGANG des Blinkens fällig ist;
- die Leerlauf-Ticks der Shells (der 120-Hz-Timer von macOS, die vsync-Callbacks der Telefone) fragen
  `host.IsFrameDue(nowMs)` neben `NeedsRender`: eine Präsentation je halber Periode, auf dem Übergang
  landend, ~2 pro Sekunde statt der Bildwiederholrate des Displays.

Echte Bewegung (ein Spinner, ein Gleiten, eine Transition) hält die Schleife weiterhin heiß, und der
Plan existiert nur für das Caret. Während ein Ziehen eine Auswahl zeichnet, wird überhaupt nichts
geplant: das Caret wird solide erzwungen und die Bewegung des Zeigers selbst treibt die Bilder. Zehn
simulierte Sekunden eines fokussierten Feldes: 20 Präsentationen, jede das Blinken umkehrend, in
`CaretPacingTests` behauptet, die Zahl eingeschlossen.

Das Web braucht nichts davon: der Browser besitzt das Caret des `<input>`, und das Caret-div der
Editor-Oberfläche kann auf dem Compositor blinken.

## Was ein Bild baut

Ein Photon-Host behält zwischen den Bildern ein Element pro Knoten seines Baums, den mittleren Baum,
den Flutter Elementbaum nennt (der Plan ist `docs/ELEMENT-TREE-PLAN.md`). Ein Bild BAUT zuerst und
legt dann das Gebaute aus und malt es, also misst ein Container, der ein Kind zweimal misst, einen
einmal gebauten Teilbaum (*Seit 0.2.0-preview.64*):

- ein `SetState` baut seine eigene Komponente, und was sie baut, im nächsten Bild, und sonst nichts;
- ein Bild, das nur gezeichnet wird, um etwas zu bewegen (eine Schleife, ein Gleiten, ein Übergang,
  eine Präsenz, ein Abonnent des Bild-Tickers), baut nichts;
- ein Bild nach einer Eingabe baut, was ihre Handler mit `SetState` markiert haben. Eine in ein
  Feld getippte Taste baut nichts darüber hinaus: das Feld behält, was getippt wurde, und zeigt es,
  bis die Seite es wieder baut, und zeigt dann, was die Seite hält, ob sich dieser Wert geändert hat
  oder nicht, wie ein Feld es im Web nach einem Rendern tut. Ein Handler einer Code-Oberfläche oder
  eines Blatts, der kein `SetState` aufruft, bekommt ein Bild, das jede Komponente neu baut, weil der
  Host nicht sieht, welche Komponente zeigt, was das Modell der Oberfläche hält;
- Arbeit, die an den zeichnenden Thread gesendet wird, baut, was sie markiert;
- `PhotonHost.Invalidate()`, eine Größenänderung, eine Dichteänderung und ein Hot Reload bauen jede
  Komponente neu, weil jedes davon ändert, was jeder Build liest.

Eine Komponente ändert also, was sie zeigt, über `SetState`, wie im Web. Ein Modell, das außerhalb
des Baums lebt, ein Controller, den eine App von einem Timer oder aus dem Netz steuert, wird von der
Komponente beobachtet, die es zeigt und `SetState` aufruft, oder dem Host mit `Invalidate()` gemeldet.

Eine zustandsbehaftete Instanz gehört zu ihrer POSITION: derselbe Typ und derselbe Schlüssel an
derselben Stelle behalten sie, die Mitglieder einer Liste mit Schlüssel behalten sie, wohin sie sich
auch bewegen, und die anderen behalten sie nach Index. Das Kind eines Overlays und das Panel eines
Anchored werden gebaut, wenn ihre Ebene gezeigt wird, und verlassen den Baum, wenn sie sich schließt.

Was ein Knoten von einem Frame zum nächsten behält, gehört ebenfalls zu seiner Position: der Versatz
einer Scroll-View, ein Ziehen, was ein `InView` zuletzt gemeldet hat, der Auftritt einer `Presence` und
der Fortschritt einer Transition. Ein Knoten, der an der Stelle eines anderen gezeichnet wird, weil
eine Seite eine andere ersetzt oder sich ein Key geändert hat, beginnt mit seinem eigenen: seine Liste
bei ihrem eigenen Versatz, seine Box in ihrer eigenen Größe, sein `InView` meldet, was es sieht, und
seine `Presence` tritt auf, während die alte ausblendet, wie im Web.

Auch ein Steuerelement findet der Host über seine Position. Ein Druck, der Tastaturfokus, das Feld in
Bearbeitung und der Hover folgen dem Element des Steuerelements über Neubauten hinweg, und keines geht
auf einen Knoten über, der an seiner Stelle gezeichnet wird: Eine Seite, die eine andere unter dem
Fokus ersetzt, gibt ihn nicht an den Button der neuen Seite weiter, ein Druck, dessen Steuerelement
ersetzt wird, bevor sich der Finger hebt, führt nichts aus, und ein Fokus, dessen Steuerelement den
Baum verlässt, wird losgelassen, wie der eines Browsers. Jede Position trägt eine ganzzahlige Id, von
ihrem Einhängen an und solange sie lebt (`Element.Id`), und über diese Id benennen
`PhotonHost.FocusedId` und die Accessibility-Brücken einen Knoten.

## Die Textgröße der Person ist ein Wert

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="record TypeScale" src="src/eQuantic.UI.Primitives" -->

Der Host legt aus und zeichnet bei einem einzigen `TypeScale`, den seine `SystemSettings` tragen. `LayoutContext`, `ITextMeasurer.Measure`, `ITextRasterizer.Rasterize` und der Schlüssel des Raster-Caches nehmen ihn, wo sie eine Zahl nahmen, sodass kein Aufruf einen Text bemessen und die Funktion der Plattform vergessen kann: sie steckt in dem Wert, den der Aufruf ohnehin übergibt.

- `TypeStyle.ScaledSize`, `ScaledLineHeight` und `ScaledTracking` sind die eine Auflösung. Ein Textdienst ruft sie auf und hält keine eigene Regel.
- Eine Größe, die dem Fenster folgt, wird zuerst aufgelöst, durch `TypeStyle.AtWindow(windowWidth, typeScale)`, das einen Stil mit dem Scaling `Fixed` liefert, sodass der Dienst ihn nicht ein zweites Mal wachsen lässt.
- Ein Run wird nach dem Scaling seines Absatzes bemessen.
- Keine Größe wird auf eine Stufe gerundet: es gibt keinen Glyphen-Atlas nach Größen zu begrenzen, und eine Stufe von einem halben dp würde Androids 18,8 als 19 zeichnen.
- Zwei Textskalen sind gleich, wenn Faktor und Funktion es sind, also hält eine Shell ihre Funktion in einem Feld, und eine Lesung, die nichts ändert, verlangt keinen Frame.

## Shader: EINE normative Slang-Quelle

`Sdf.slang` (eine Transliteration von `Sdf.cs`) kompiliert offline über die festgenagelte
slangc-Toolchain zu committetem MSL + SPIR-V: das SDF-Fragment plus das **texturierte Fragment**
(Texel-`Load`, per Definition nearest, weil Raster in Geräteskalierung vorliegen, exakte Parität mit
der Referenz). App-Entwickler führen die Shader-Toolchain nie aus; sie verbrauchen die committeten
Artefakte.

## Leistung: die Versprechen bekommen Zahlen

`PerfHarnessTests` misst, was die Definition von fertig verspricht („120 Hz, null Allokationen im
Dauerzustand, Budgets gehalten“), statt es anzunehmen. Auf einer Dashboard-förmigen Szene (24 Karten +
ein Streifen Schleifenbewegung), je Bild im Dauerzustand (M-Serie als Basis): **146 Zeichenbefehle**,
**realize p50 0,23 ms / p95 0,32 ms** gegen das Budget von 8,33 ms, und **Allokation im Dauerzustand
unter 39 KB je Bild mit eingeschaltetem Bildrecycling**.

Was die Zahl niedrig hält:

- **keine Identitätszeichenketten**: der Host findet einen Knoten über sein Element, also bildet ein
  Bild keinen Pfad, um ihn zu finden, und hält keinen Cache davon;
- ein **wiederverwendeter `DisplayListBuilder`**: `Reset()` behält die Pufferkapazität; die Shells
  betreiben einen Builder je Schleife;
- **Bildrecycling** (`PhotonHost.RecycleFrames`, auf Wunsch, standardmäßig aus): `RealizeResult` trägt
  eine ausdrückliche Besitzgeschichte. Mit eingeschaltetem Recycling BESITZT der Host jedes Bild, das
  er ersetzt, der ersetzte Baum versorgt einen `LayoutNodePool`, und das nächste Bild wird daraus
  gebaut. Die Produktions-Shells (macOS, iOS, Android) schalten es ein, weil nichts ihre Bilder
  zurückbehält; Tests und Werkzeuge, die `RealizeResult`s halten, lassen es aus und behalten
  unveränderliche Bäume.

Die Obergrenzen sind als Regressions-SPERRKLINKEN eine Spanne über den gemessenen Zahlen festgenagelt
(100 KB im Standardprofil / 39 KB mit Pool, 200 Befehle, Alarm bei 33 ms, die Zeit absichtlich lose,
damit eine gemeinsame CI nie flackert). Die GPU-Hälfte des Bildes bleibt von Paritäts-Golden gedeckt,
nicht von CI-Zeiten.

Ein Bildschirm mit offenen Schichten hat ein eigenes Maß. Die dichte Szene hat keine Überlagerung, also
sagt ihre Obergrenze mit Pool nichts über ein offenes Menü, ein offenes Blatt und einen offenen
Tooltip; das Maß ist, was EINE Schicht hinzufügt, der Unterschied zwischen einer Szene mit 24 Schichten
und einer mit 32, über die acht dazwischen. Der dichte Teil sind in beiden dieselben Bytes, und
zwischen 24 und 32 behalten die Listen des Realisierers je Bild eine Kapazität, also bleibt der Preis
einer Schicht und nicht der einer Liste. Die Obergrenze liegt bei 352 Byte je Schicht, was weniger
Luft lässt als das kleinste Objekt, das .NET alloziert: ein Objekt mehr je Schicht scheitert. Das
Gerüst läuft allein (`PerfHarnessCollection`, Parallelisierung aus), denn ein Maß von Bytes je Bild,
neben dem Rest der Suite gemessen, misst einen Teil davon mit.

Jedes Maß mit Pool liest ein Bild im Dauerzustand, den kleinsten Wert aus mehreren Runden. Die ersten
Bilder einer Szene allozieren mehr: Ein wiederverwendeter Knoten behält seine Kinderliste in der größten
Länge, die sie je hatte, und mit 24 offenen Schichten wächst die letzte Liste in Bild 332. Und was der
Host für ein Bild von der Eingabe des Menschen sagt (der Druck, der Fokus, der Zeiger, die Einfügemarke,
die Komposition), wird einmal für alle seine Schichten gehalten, also wächst das, was eine Schicht
hinzufügt, damit nicht.

## IME: die Komposition ist der Text der Plattform

Während ein Feld das Caret hält, übergibt die macOS-Shell Tastenereignisse an den Eingabekontext der
PLATTFORM (`NSTextInputClient`: die Ansicht entspricht ihm, zur Laufzeit registriert wie jede andere
Überschreibung):

- Eine Tottaste oder eine CJK-Methode komponiert über mehrere Anschläge als **markierten Text**: vom
  Host gehalten (`SetMarkedText`), INLINE am Caret mit einer Unterstreichung gerendert, während der
  WERT des Feldes unberührt bleibt. Die Bestätigung (`CommitText`) betritt das Feld durch dieselbe Tür,
  die jeder Anschlag nutzt; Abbrechen lässt das Feld genau so, wie es war. Über eine Auswahl zu
  komponieren ersetzt sie, dieselbe Regel, die das Tippen hat. Ein verdecktes Feld komponiert blind
  (die Komposition zu spiegeln würde das Geheimnis spiegeln).
- Bearbeitungstasten kommen AUS dem Eingabekontext als Selektoren (`doCommandBySelector:`) zurück und
  treten durch dieselbe `OnKey`-Tür wieder ein, auf DOM-Namen umgeschrieben: Backspace, Pfeile (mit
  Shift- und Alt-Varianten), Home/End, Escape. Command- und Control-Akkorde betreten den Kontext nie:
  ⌘A/⌘C/⌘Z gehören der App.
- `firstRectForCharacterRange` verankert das Kandidatenfenster am CARET (`CaretRect()` des Hosts →
  y-Spiegelung → Ansicht → Fenster → Bildschirm), also erscheint der CJK-Auswähler unter der
  Komposition.
- Beweis: `ImeCompositionTests` am Host (Tottasten-Folge, Abbruch, Komposition über Auswahl, dem Caret
  folgen, Bereiche, Fokusverlust lässt die Komposition fallen), und der Fenster-Selbsttest treibt die
  ECHTEN registrierten Selektoren (`setMarkedText:` → `insertText:`) gegen ein lebendes Feld. Tippe
  `option+e e` in ein beliebiges Feld, um `é` komponiert zu sehen.
- Umfang: Code-Oberflächen komponieren blind. Die Bestätigung funktioniert, aber das Gesicht des
  Editors rendert keinen inline markierten Lauf.

Auf einem Telefon wird die Komposition nicht getrennt gehalten: die Tastatur behält sie im Text des
Feldes, und der Host markiert sie nur
([Die Tastatur des Telefons](Photon-de#die-tastatur-des-telefons)).
