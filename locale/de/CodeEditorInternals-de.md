# Interna des Code-Editors

> 🌐 Diese Seite auf: [English](CodeEditorInternals) · [Português](CodeEditorInternals-pt-BR) · [Español](CodeEditorInternals-es) · [Français](CodeEditorInternals-fr) · **Deutsch**

Wie `CodeBlock` und `CodeEditor` zeichnen: das Gitter, auf dem jede Marke sitzt, wie eine Spalte zu
einer Zelle wird, der eine Koordinatenraum, den sich der Code und seine Marken teilen, und was die
Hälfte des Editors im Browser tut. Um den Editor zu verwenden, braucht es nichts davon, und
[Code-Editor](CodeEditor-de) ist der Ort, an dem du beginnst. Diese Seite ist für Mitwirkende, und für
eine App, deren Editor etwas zeichnet, das er nicht sollte.

## Ein Gitter, und ein Caret, das du sehen kannst

Das Caret und das Auswahlband werden durch Arithmetik platziert (`contentTop + line × lineHeight`,
`contentLeft + cell × columnWidth`), was nur funktioniert, solange JEDER Teil des Editors sich über
diese Zahlen einig ist. Vier Regeln halten sie einig:

- **Eine Messung.** `CodeEditor` misst das Gitter und übergibt es an `CodeBlock` (`Metrics`), der nie
  sein eigenes misst. Zwei Messungen laufen auseinander, sobald die beiden Hälften mit Kontexten
  gebaut werden, die sich unterscheiden, und ein Caret sitzt dann zwischen Zeilen.
- **Die Tinte der Marken fährt am Knoten mit** (`CaretColor` / `SelectionColor`), nicht am
  Realisierer. Ein Editor auf einer inversen Platte schreibt mit eigener Tinte; aus dem Theme der
  Seite gemalt, ist ein Caret genau auf der Oberfläche unsichtbar, in die Leute tippen. Nur das
  Blinken und das Fokus-Tor sind Stylesheet-Mechanik: 500 ms je Phase, dieselbe, mit der der native
  Host aus seiner eigenen Uhr blinkt.
- **Miss mit einer Schrift, die CSS parsen kann.** `FontWeight` senkt sich auf einen Mitgliedsnamen;
  ein Canvas, dem `regular 11.5px …` gegeben wird, behält `10px sans-serif` und antwortet mit einer
  proportionalen Vorschubbreite, im Stillen.
- **Eine Karte von einer Spalte zu ihrer Zelle** (`CodeLineCells`). Eine Dokumentspalte zählt
  UTF-16-Einheiten und das Gitter zählt Zellen, und die beiden trennen sich an einem Tabulator, einem
  breiten Zeichen oder einem Emoji. Das Caret, die Auswahl, der Klick, die Pfeile, Backspace und das
  Zeichnen lesen alle dieselbe Karte: siehe [Spalten sind keine Zellen](#spalten-sind-keine-zellen).

## Messen ist Teil des Kontexts

`ComponentContext.MeasureText(text, style)` und `MonoAdvance(style)` antworten, wie breit eine
Zeichenkette WÄRE, in dp, bevor sie gelayoutet wird. Das Native fragt den Textdienst der Plattform;
das Web fragt den Browser über einen 2D-Canvas-Kontext mit denselben Schriftstapeln, die das CSS
verwendet, also antworten beide mit denselben Zahlen, mit denen jedes Ziel den Text layouten wird, und
davon hängt es ab, einen Klick auf eine Spalte abzubilden.

## Geometrie ist Arithmetik

Die Schrift ist nichtproportional, also IST eine (Zeile, Zelle)
`(contentTop + line × lineHeight, contentLeft + cell × columnWidth)`, und ein Caret malt sich bei
jedem Tastendruck neu, ohne irgendetwas zu messen oder neu zu layouten. Beide Realisierer verwenden
dieselben Zahlen, und `CodeBlock.MetricsFor` ist die eine Stelle, von der sie kommen; zwei
unabhängige Berechnungen würden um ein Pixel und dann um ein Zeichen auseinanderlaufen. Die Engine
macht die Arithmetik (`editor.Grid` hält die Metriken), also malt ein Realisierer Rechtecke, die ihm
übergeben werden, und verwandelt nie eine Spalte in Pixel.

Eine Auswahl ist ein BAND JE ZEILE, nie ein Rechteck über den Bereich: ein einzelnes Rechteck würde
die Einrückung von Zeilen bedecken, die der Bereich nie berührt hat. Die Komponente zeichnet die
Bänder unter den Text, in den eigenen Schichten des Codes, also sehen sie auf jedem Ziel gleich aus;
ein Realisierer malt nur die Carets, die blinken müssen.

## Spalten sind keine Zellen

*Seit **0.2.0-preview.58***  <!-- eq:since 0.2.0-preview.58 symbol="class CodeLineCells" src="src/eQuantic.UI.Code" -->

Eine Dokument-SPALTE ist ein Versatz im UTF-16-Text der Zeile, und eine ZELLE ist ein Vorschub der
Mono-Schrift auf dem Bildschirm. Sie sind dieselbe Zahl nur, solange jedes Zeichen eine Einheit lang
und eine Zelle breit ist, und drei Dinge sind das nicht:

- **Ein Tabulator** läuft bis zum nächsten Stopp, einem Vielfachen der Einrückbreite der Sprache: mit
  Stopps von 4 setzt `\tx` das `x` in Zelle 4.
- **Ein breites Zeichen** (ostasiatisch breit oder vollbreit, und ein Emoji) nimmt zwei Zellen.
- **Ein Textelement** (ein erweiterter Graphemcluster: 👍🏽, eine Flagge, `e` mit einem kombinierenden
  Akzent) wird nie geteilt: seine Marken, Verbinder, Modifikatoren und die zweite Hälfte eines
  Surrogatpaares nehmen keine eigene Zelle, und kein Caret hält darin.

`CodeLineCells` ist die eine Karte von jedem zum anderen, und alles liest sie: das Caret und die
Auswahl werden über sie platziert, der Block zeichnet die Zellen, die sie benennt, ein Klick ist ihr
Umkehrbild (ein Punkt in der linken Hälfte eines Tabulators landet davor, in der rechten Hälfte
dahinter), die Pfeile und Backspace schreiten je Element, und Wortschritte und Doppelklicks wählen
ganze Elemente. Im Web kommen die Elemente von `Intl.Segmenter`, der Text so zerteilt, wie .NETs
`StringInfo` es tut. Welche Zeichen breit sind, ist eine Tabelle, die die Engine hält, und sie wird,
auf beiden Seiten und für jeden Codepunkt, mit der Terminal-Konvention verglichen, der das
eingebettete Bun des SDK folgt (`CellWidthOracleTests`).

Die Tabelle folgt dem Unicode, dem Bun folgt, und das ist 17, da das SDK Bun 1.4.3 einbettet (*Seit
0.2.0-preview.62*). Die Yijing- und Tai-Xuan-Jing-Symbole, die Zählstäbe und die Emoji, die Unicode 16
und 17 hinzugefügt haben, nehmen zwei Zellen, und eine Richtungseinbettung, -überschreibung oder
-isolierung nimmt keine. Eine in verbindenden Jamo geschriebene Hangul-Silbe nimmt die zwei Zellen
ihres Konsonanten: der Vokal und der Schlusskonsonant sind Teil ihres Elements. Ein Vokal oder ein
Schlusskonsonant ohne Konsonanten davor behält eine Zelle, da eine Schrift ihn allein stehend
zeichnet.

## Ein Koordinatenraum

*Seit **0.2.0-preview.21***  <!-- eq:since 0.2.0-preview.21 symbol="bool Standalone" src="src/eQuantic.UI.Components" -->

Die Marken werden gegen die OBERFLÄCHE gezeichnet, die sie hält, also darf darin nichts scrollen. Der
Viewport lebt AUSSERHALB von `CodeSurface` (der Editor baut ihn), und die Oberfläche reist mit dem
Code:

```
Stack (die Schichten, immer da)
 ├ Box (die Platte, beschnitten)
 │  └ ScrollView (vertikal, wenn der Editor begrenzt ist; füllt seinen Viewport)
 │     └ Row                ← da mit oder ohne Randspalte, und streckt, was sie hält
 │        ├ die Randspalte  ← neben dem seitlichen Scrollen, innerhalb des vertikalen
 │        └ ScrollView (horizontal; füllt seinen Viewport)
 │           └ CodeSurface  ← bewegt sich mit dem Code, also die Marken auch
 │              └ CodeBlock ← Standalone = false: nackter Inhalt, keine Platte, kein Viewport
 ├ die Ecke (der Titel)
 └ die Suchleiste, während sie offen ist
```

Der Code ist die ERSTE Schicht, ob etwas darüber liegt oder nicht, die Suchleiste eingeschlossen.
Eine Oberfläche, die sich im Baum bewegt, ist für jeden Host eine neue Oberfläche: ihr Scrollen
beginnt wieder oben, und auf Photon zeigt die Tastatur auf einen Pfad, den nichts mehr hat.

Das falsch zu machen ist nicht subtil, sobald man danach sucht, und unsichtbar, bis man es tut: ein
Block, der INNERHALB der Oberfläche scrollt, legt den Code in einen Raum und das Caret in einen
anderen. Scrolle eine lange Zeile seitlich und der Text reist, während das Caret dahinter bleibt;
klicke, und die Spalte wird gelesen, als wäre nichts gescrollt. Den Viewport nach außen zu legen macht
jede dieser Summen durch Konstruktion wahr: es bleibt nichts mehr, das synchron zu halten wäre.

Daraus ergeben sich drei Folgen:

- **Der Inhalt hat die Breite des VIEWPORTS, nie weniger als die längste Zeile.** Füllen allein ist
  der Grund, warum das seitliche Scrollen nie scrollte: eine Scroll-Ansicht, deren Inhalt genau ihre
  eigene Größe hat, hat nichts zu bewegen. Nur auf den Code zu bemessen ist der umgekehrte Fehler: ein
  Klick in den leeren Raum rechts einer kurzen Zeile würde auf nichts landen.
- **Die Breite kommt AUS dem Layout zurück** (`ViewportWidth`), wie die Höhe es schon tat. Die beiden
  Ziele sind sich uneinig, was Füllen innerhalb einer seitlichen Scroll-Ansicht bedeutet (eine Seite
  löst 100 % gegen den Scroller auf, Photon misst den Inhalt auf der Scroll-Achse unbegrenzt), und
  eine gemeldete Zahl ist die eine Arithmetik, auf die sich beide Realisierer einigen.
- **Die Höhe gehört dem LAYOUT, nie einer Zahl.** Die Breite behält ihre Zahl, weil die Markierungen
  über sie hinweg malen. Eine Zahl für die Höhe lag zweimal falsch: Die gemeldete Höhe des vertikalen
  Viewports zählte den Raum unter der seitlichen Scrollleiste mit, den der Code nicht hat, und sie kam
  einen Frame zu spät. Beide Scroll-Ansichten füllen ihren Viewport (`ScrollView.FillViewport`), und die
  Zeile streckt die seitliche bis zum vertikalen Viewport, also ist der Code so hoch wie der Raum unter
  der seitlichen Leiste, entschieden im Layout, das den Viewport bemisst, auf beiden Zielen.

## Die Liste und die Notizen stehen im Fenster

*Seit **0.3.0-preview.3***  <!-- eq:since 0.3.0-preview.3 symbol="struct SurfaceRoom" src="src/eQuantic.UI.Primitives" -->

Was ein Editor anbietet und erklärt, gehört zur Oberfläche, in ihren Koordinaten, und wird über die Seite gezeichnet. Drei
Teile teilen sich die Arbeit:

- **Der Realizer sagt den Platz.** `CodeSurface.OnRoomChanged` bekommt einen `SurfaceRoom`: das Fenster abzüglich des
  Abstands, den ein `Anchored`-Panel von seinen Rändern hält, und den Teil der Oberfläche, der in jedem Scrollbereich und in
  jeder beschneidenden Box um sie herum zu sehen ist. Photon sagt es in jedem Frame, der die Oberfläche zeichnet. Das Web
  misst, sobald ein Durchlauf geschrieben ist, bevor der Browser malt, in jedem Frame, solange etwas zu sehen ist, und nach
  einem Scrollen oder einer Größenänderung, solange nichts zu sehen ist: Eine Liste, deren Zeile aus der Sicht geriet, kommt
  mit ihr zurück.
- **`CodeOffers` platziert, einmal für beide Ziele**: die Seite der Zeile, die Reihen, die passen, die Breite und die
  Dokumentation. Der Editor behält den Platz und baut seinetwegen nur neu, solange etwas zu sehen ist. Eine Oberfläche, der
  noch kein Platz gesagt wurde, auf einer vom Server geschriebenen Seite oder beim ersten Bauen, wird in der Ansicht des
  Editors selbst platziert.
- **Der Realizer zeichnet sie obenauf.** Auf Photon durchlaufen die Liste und die Notizen das Layout mit der Oberfläche und
  werden im Durchlauf der Ebenen ausgegeben, ohne Beschnitt, unter einer später geöffneten Ebene. Im Browser bleibt jede an
  ihrem Platz im Dokument, also nennt das Feld weiterhin seine Liste und ein Screenreader findet die Reihen weiterhin nach dem
  Feld, und sie steigt in den Top Layer des Browsers, wo sie der Oberfläche folgt. Das Web behält den Maßstab, in dem die
  Oberfläche gezeichnet wird. Photon behält die ganze Transformation.

Ihre Fokusstopps, ihre Kurzbefehle und ihre Live-Regionen behalten den Platz der Oberfläche im Dokument, was auch immer
darüber gezeichnet wird. Was nicht gezeichnet wird, weil seine Zeile nicht zu sehen ist oder weil keine Seite Platz hat, sagt
es seiner Sitzung, die dann keine Taste nimmt.

## Das Caret kommt zurück in den Blick

*Seit **0.2.0-preview.22***  <!-- eq:since 0.2.0-preview.22 symbol="revealCaret" src="src/eQuantic.UI.Runtime" -->

Mit den Pfeilen über den Rand einer langen Zeile hinaus oder nach unten über die letzte sichtbare
hinaus zu gehen, scrollt das Caret zurück in den Blick. Zwei Dinge müssen stimmen, und jedes ist leicht so falsch zu machen, dass es umgesetzt aussieht:

- **Welches Element.** Jeder Tastendruck baut den Baum neu, also ist die Oberfläche, auf der der
  Handler lief, abgelöst, bis danach überhaupt etwas läuft, und `scrollIntoView` auf einem abgelösten
  Caret gelingt im Stillen. Die Oberfläche trägt ihren Pfad (`data-eq-code`), und die Enthüllung löst
  sich darüber auf.
- **Wann.** Das Rendern eines Tastendrucks läuft am Ende seiner Aufgabe, aber ein Rendern, das dieses
  seinerseits anfordert, wartet auf das nächste Bild ([Runtime](Runtime-de)), also wartet das Einblenden
  auf das übernächste Bild, das erste, in dem das Caret sicher dort ist, wo der Tastendruck es hinsetzte,
  und AUSSERDEM auf eine Zeitüberschreitung, dasselbe Paar, das der Render-Planer für ein solches Rendern
  hält, denn ein verborgener oder gebremster Tab liefert keine Bilder mehr und das Rendern geschieht
  dennoch.

## Auf einer vom Server gerenderten Seite

*Seit **0.2.0-preview.58***  <!-- eq:since 0.2.0-preview.58 symbol="UNMEASURED_MARK" src="src/eQuantic.UI.Runtime" -->

Der Server schreibt die Oberfläche (den Code, seine Carets und seinen Input), aber er hat keine
Schriften: er misst jede Zeichenkette als 0 breit. Eine Komponente, deren eigenes `Build` auf dem
Server Text gemessen hat, wird markiert (`data-eq-unmeasured`), und die Hydration zeichnet diesen
Teilbaum auf dem Client neu, statt Markup zu übernehmen, das auf Breiten gebaut ist, die niemand
gemessen hat. Die Randspalte eines Codeblocks auf einer vom Server gerenderten Seite ist deswegen so
breit wie ihre Zahlen.

## Die Web-Hälfte

`CodeSurface` senkt sich auf ein `div` mit den Carets als absolut positionierten Kindern und einem
TEXTAREA am primären Caret. Jedes Verhalten ist das der Engine, über `ICodeSurfaceModel` aufgerufen:
der Controller, das Dokument, die Tokenisierer und die Rückgängig-Geschichte sind eqc-Ausgabe aus
demselben C#, und nichts im Browser-Pfad setzt ein Editorverhalten neu um, und das ist der einzige
Weg, auf dem die beiden Ziele nicht auseinanderlaufen können.

- **`keydown`** trägt nur das, was die Tastenkarte als Befehl BEANSPRUCHT. Eine Taste, die der
  `Shortcut` einer App beansprucht hat, erreicht den eigenen Handler keines Elements, wie auf Photon.
- **Text kommt als Input an**, nie aus `keydown`: `beforeinput` für das Tippen, Tottasten, AltGr und
  Diktat; die Kompositionsereignisse für eine Eingabemethode, deren Text im Dokument gezeichnet wird,
  während er gebaut wird, und die einmal bestätigt; und die eigenen `copy`-, `cut`- und
  `paste`-Ereignisse der Zwischenablage. Eine Oberfläche, die Zeichen von `keydown` las, verlor jedes
  davon.
- **Der Zeiger** wird von der Engine abgebildet: ein Druck, ein Ziehen, das die Auswahl erweitert,
  Umschalt+Klick, Doppel- und Dreifachklick (die Zahl kommt vom Druck, die Chrome auf `pointerdown`
  als 0 meldet und erst auf `mousedown` zählt).
- **Ein ruhender Zeiger**, eine Bewegung ohne gedrückte Taste, erreicht das Modell als Hover, und das
  Verlassen der Oberfläche als Exit; eine Notiz über dem Code, die Karte, nimmt den Zeiger, sodass der
  Code darunter nichts hört und ein Druck dort der Notiz gehört.
- **Die Oberfläche wird über ihren Pfad gefunden** (`data-eq-code`), wann immer nach dem Rendern etwas
  geschehen muss (eine Enthüllung, eine Fokusanforderung), denn das Element, auf dem ein Handler lief,
  wird dadurch ersetzt.

`code-editor.spec.ts` treibt die Oberfläche so, wie ein Browser es tut: ein keydown mit
Modifikator-Flags, ein Input-Ereignis, ein pointerdown mit Client-Koordinaten. Es ist der
Write-once-Beweis für den Editor: jedes Verhalten, das der native Host behauptet, wird auch auf dem
Web-Pfad ausgeübt.
